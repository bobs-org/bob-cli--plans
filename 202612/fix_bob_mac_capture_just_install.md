---
tier: tale
title: Fix just install build and Took submission test regressions in bob-mac-capture
goal:
  Restore bob-mac-capture Swift compilation, Took submission tests, and green macOS CI
  including install/reinstall.
size: small
proposed_by: bbugyi200.athena.1ns
proposed_with: agy/gemini-4-neon-xhigh
create_time: 2026-12-17 12:35:44
status: wip
---

# Fix `just install` build and Took submission test regressions in `bob-mac-capture`

Restore `just install` (and the full macOS CI Build/Test/Bundle/Install pipeline) in the
linked `bob-mac-capture` repository. Commit `04bcfa73`
(`feat(capture): preserve Took answer through every capture choice`, from in-progress
epic phase `bob-cli-109.6.1.3` / `plan:202612/mac_took_step.md`) landed on
`bob-mac-capture`'s `master` while GitHub Actions macOS runner capacity cancelled its
precommit gate, leaving `Sources/BobMacCapture` uncompiled and
`Tests/BobMacCaptureTests` unexecuted. Both `just install-all` on the Mac and exact-SHA
macOS CI run `50110835712` fail in `Build` with 5 Swift compilation errors across 3 root
causes, and two latent bugs in `04bcfa73`'s new Took submission tests will also trigger
once `Build` succeeds and `Test` runs.

## Governing decisions and scope

- Follow `decisions:mac-capture-is-a-thin-client`: keep all capture grammar, Took offer
  evaluation, and vault mutation in `bob`; only fix Swift call-site wiring, access
  level, stale-answer fail-closed gating, and the test fixture envelope.
- Follow `decisions:capture-keystrokes-have-latency-budgets`: this fix touches only
  submit dispatch (`dispatchCapture`), mail-close confirmation (`confirmMailClose`),
  `CaptureCore` access visibility (`acceptDirect`), stale Took intent refusal
  (`acceptTookIntent`), and test fixtures. It adds zero keystroke-lane work, zero
  subprocesses, and zero per-keystroke allocations (keystroke lane cost delta: none).
- Work strictly inside the linked `bob-mac-capture` repository opened through
  `/sase_repo` (`sase repo open bob-mac-capture -r "<reason>"`) and read its `AGENTS.md`
  before editing. All file paths below are relative to that opened `bob-mac-capture`
  checkout.
- Leave `bob-cli`, `bob-plugins`, release files, memory notes, `~/bob/bob.md`, and epic
  beads (`bob-cli-109.6.1.3` and ancestors) untouched — do not close `bob-cli-109.6.1.3`
  (its epic phase/land owners handle epic-symbol checks and phase closure).
- Do not modify unrelated preexisting Swift compiler warnings in
  `CapturePanelModel.swift` (such as `armEscDiscard()` at line ~8637 or `var current` at
  line ~20186).

## Changes

### 1. Fix the 3 Swift compilation root causes (5 errors)

1. **`Sources/BobMacCapture/CapturePanelModel.swift` — `dispatchCapture` argument order
   (line ~7280):** `BobProcessClient.capture(...)`
   (`Sources/CaptureCore/BobProcessClient.swift:2121-2126`) declares parameters in the
   order: `expectPastWindows`, `tookAnswer`, `tookCapabilityProof`, `expectClipSHA256`,
   `mailCloseDigest`, `copyTaskText`. In `dispatchCapture`, move
   `tookAnswer: tookAnswer,` and `tookCapabilityProof: tookCapabilityProof,` ahead of
   `expectClipSHA256: expectClipSHA256,` (immediately after
   `expectPastWindows: expectPastWindows,`) to resolve
   `error: argument 'tookAnswer' must precede argument 'expectClipSHA256'`.

2. **`Sources/BobMacCapture/CapturePanelModel.swift` — `confirmMailClose` non-optional
   `processClient` (line ~7686):** Line ~7661 already unwraps `let processClient` to a
   non-optional `BobProcessClient`, so
   `processClient.flatMap { currentPullInPreview(for: context.draft, processClient: $0) }`
   fails with `error: value of type 'BobProcessClient' has no member 'flatMap'`. Replace
   that argument with
   `preview: currentPullInPreview(for: context.draft, processClient: processClient)`.
   Keep the `processClient.flatMap` calls in `submitInboxRouteAnswers` and
   `commitPullInChoice` unchanged because `self.processClient` is `BobProcessClient?`
   there.

3. **`Sources/CaptureCore/CaptureTookSubmission.swift` — `acceptDirect` visibility (line
   ~173):** Change `static func acceptDirect(` to `public static func acceptDirect(` so
   cross-module revalidation calls from `Sources/BobMacCapture/CapturePanelModel.swift`
   (`stagedTookForSubmit` at ~24217, `revalidateDetachedTook` at ~24287, and
   `rebindTookForRefreshedSnapshot` at ~24330) compile cleanly. Every parameter type
   (`String`, `CapturePastRecord`) and return type (`CaptureTookAcceptResult`) is
   already `public`, matching the rest of `CaptureTookSubmission`'s `public static` API.

### 2. Fix the 2 latent Took submission test / staleness defects from `04bcfa73`

Because `04bcfa73` failed before `BobMacCaptureTests` compiled or ran, audit and fix
these two defects uncovered during code review so CI's `Test` step passes:

1. **`Sources/BobMacCapture/CapturePanelModel.swift` — keep stale accepted Took context
   fail-closed in `acceptTookIntent(_:)` (line ~24392):** In the stale `else` branch of
   `acceptTookIntent(_:)`, unconditionally assigning `tookSubmitContext = nil` erases a
   previously accepted Took answer when the executable identity changes (`bob-first` →
   `bob-replaced`). A subsequent `submit(openAfterCapture:)` then sees both
   `preview == nil` and `tookSubmitContext == nil` and falls through to an unguarded
   plain write (breaking both fail-closed safety and
   `CaptureTookSubmissionTests.testExecutableReplacementWritesNothing`, which calls
   `acceptTookIntent(.skip)` after replacing `identity` and then calls `submit`
   expecting zero writes). Change the stale `else` branch to clear `tookSubmitContext`
   only when no accepted answer was staged:

   ```swift
   if tookSubmitContext?.accepted == nil {
       tookSubmitContext = nil
   }
   tookValidationMessage = CaptureTookSubmission.staleMessage
   return false
   ```

   `refuseStaleTook(_:draft:)`, `cancelTook()`, and `invalidateTookStaging()` still
   clear `tookSubmitContext` unconditionally once the refusal, cancel, or dismissal is
   handled.

2. **`Tests/Fixtures/took-validate-refused.json` and
   `Tests/BobMacCaptureTests/CaptureTookSubmissionTests.swift` — valid failure JSON
   envelope:** `CaptureCommandResponse.init(from:)` requires an `"ok"` boolean
   discriminator. `Tests/Fixtures/took-validate-refused.json` currently omits
   `"ok":false`, causing `BobProcessClient.decodeCaptureResult` to throw
   `BobClientError.malformedJSON` instead of returning
   `.failure(CaptureCommandFailure)`.
   - Update `Tests/Fixtures/took-validate-refused.json` to:
     `{"ok":false,"code":"took_not_applicable","error":"Bob refused that duration."}`
   - In `CaptureTookSubmissionTests.testRawValidationFailureKeepsDraftWithoutWrite`,
     after `try await waitUntil(timeout: 5) { model.tookValidationMessage != nil }`,
     assert `XCTAssertEqual(model.tookValidationMessage, "Bob refused that duration.")`
     so the test proves Bob's refusal decoded cleanly rather than falling into the
     generic error `catch`.

3. **Resolve any additional `04bcfa73`-induced test/typecheck issues if discovered:**
   When `just typecheck-tests` and macOS CI `Test` run against `BobMacCaptureTests` for
   the first time on `04bcfa73`, fix any remaining compilation or test failure in the
   Took submission tests before landing.

## Verification

Follow `bob-mac-capture`'s `AGENTS.md` strictly:

1. **Formatting and diff hygiene:** Format only touched lines with `swift-format`
   (`.swift-format`: 4-space indentation, 100-column lines) and run `git diff --check`.
2. **Portable Swift gate:** Run `just portable-check` in `bob-mac-capture` (locally if
   `swift` is available, or on an `athena` scratch copy after reading `tailnet.md`).
   Confirm `swift-format lint`, `swift build --build-tests`, and `swift test` all pass.
3. **Best-effort Mac scratch build & test typecheck:** Read `tailnet.md` via
   `/sase_memory_read` and check `ssh mac zsh -lc 'roost status --json'`. If `mac` is
   reachable, rsync a disposable scratch copy excluding `.git` and `.build`, run
   `./Scripts/bundle.sh --identity "-"` and `just typecheck-tests`, verify both exit 0,
   and delete the scratch copy immediately. Never touch Bryan's checkout or run
   `just install` on the Mac. If `mac` is offline, report that explicitly in the final
   summary (this never waives `Scripts/macos-ci-check`).
4. **Mandatory macOS CI precommit gate:** Before landing, run `./Scripts/macos-ci-check`
   from the opened `bob-mac-capture` checkout via `/sase_monitor` and wait for
   completion. Verify all 7 required steps pass on `macOS 26 SwiftPM`:
   `Lint Swift formatting`, `Build`, `Test`, `Bundle`, `Verify plist and signature`,
   `Launch smoke test`, and `Install and reinstall`. Record the snapshot SHA and CI run
   URL in the final summary.
5. **Commit via `/sase_final`:** Leave `bob-cli` clean and declare the `bob-mac-capture`
   commit through `/sase_final`.
