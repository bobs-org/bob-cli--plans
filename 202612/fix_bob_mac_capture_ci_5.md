---
tier: tale
title: Fix failing GitHub Actions tests in bob-mac-capture
goal:
  Fix the two deterministic BobMacCaptureTests regressions and one flaky closed-history
  wait race in bob-mac-capture, then verify the full macOS CI gate passes on HEAD.
size: small
proposed_by: bbugyi200.athena.1o3
proposed_with: agy/gemini-4-neon-xhigh
create_time: 2026-12-17 19:27:50
status: wip
---

# Fix Failing GitHub Actions Tests in `bob-mac-capture`

## Diagnosis

Running `actstat --repo bobs-org/bob-mac-capture -n 15` and inspecting the GitHub
Actions run logs shows that `bob-mac-capture` CI turned red starting at commit `f9e0fe5`
(`fix(capture): restore caret after peeling type leads`; last green commit `5248f31`).
Failures across recent runs fall into two distinct categories:

1. **Two deterministic XCTest regressions** failing in every run that acquires a runner
   (`49858548429`, `50093556611`, `50119161365`, `50137324501`, `50154275781`,
   `50165344379`, and precommit `50165444589`), plus **one intermittent test race**
   observed in `50093556611`:
   - **`CaptureHashAliasTests.testItemStartBackslashPreservesSeparatedTitleSuffix`**
     (`Tests/BobMacCaptureTests/CaptureHashAliasTests.swift:315-333`, failing at lines
     327, 329, 330, 332):
     - The test initializes `textView` with `" stranded"` and places the caret at
       `{0, 0}`, then calls `typeBackslash(model:controller:textView:)`.
     - `controller.routeKeyDown(backslashEvent())` records
       `pendingSeparatorToggleIntent` with `expectedDraft == "\\ stranded"` and
       `expectedCursorUTF8 == 1`.
     - `textView.insertText("\\", replacementRange: textView.selectedRange())` updates
       `textView.string` to `"\\ stranded"` and `textView.selectedRange()` to `{1, 0}`.
     - However, `typeBackslash` (lines 98-110) ignores `textView.selectedRange()` and
       hardcodes
       `model.editorSelection = AttributedTextSelection(insertionPoint: model.attributedDraft.endIndex)`
       and `model.editorTextDidChange(cursorUTF8Offset: textView.string.utf8.count)`
       (UTF-8 offset `10`, not `1`).
     - `CapturePanelModel.consumeSeparatorToggleIntent(draft:cursorUTF8Offset:)` rejects
       offset `10 != 1`, so `startCaptureRewrite` never runs; the draft stays
       `"\\ stranded"`, `hashItemStartRestoreArm` stays `nil`, and
       `waitUntil { model.completionResponse?.context == "task_type" }` times out.
     - In the real app (`Sources/BobMacCapture/CapturePanelView.swift:2341`),
       `editorTextDidChange` passes `model.collapsedSelectionUTF8Offset()`, and
       `Tests/Fixtures/fake-bob` already returns
       `capture-rewrite-backslash-alias-item-start-separated-suffix.json` for
       `capture-rewrite -c 1 -- "\ stranded"` and a `task_type` completion for
       `capture-complete -c 1 -- "# stranded"` under `FAKE_BOB_TASK_TYPE_CHOOSER=1`.
   - **`CaptureTypeExpansionHostedTests.testSeparatedSuffixBackspaceRestoresParkedMarkerCaret`**
     (`Tests/BobMacCaptureTests/CaptureTypeExpansionHostedTests.swift:296-318`, failing
     at lines 316-317):
     - Starting from `"# stranded"` at caret `{1, 0}`, typing `"f"` expands via
       `Tests/Fixtures/task-type-complete-auto-apply-leading-fix-suffix.json` (generated
       by real `bob` in `Scripts/generate-task-type-fixtures.sh`) to
       `"#fix Fix stranded"` at `{9, 0}`, with parked marker state `"#fix stranded"` at
       `{4, 0}` and `auto_apply.peel = {"text": "#", "cursor_after": 1}`.
     - The first Backspace peels `"Fix "` and restores the caret to `{4, 0}` (lines
       305-313 pass).
     - The second Backspace invokes `consumeTypeExpansionBackspace`, which applies Bob's
       `peel` (`"#"`, `cursor_after: 1`) over `"#fix"`, producing `"# stranded"` with
       caret `{1, 0}`.
     - Lines 316-317 mistakenly assert `"#f stranded"` and `{2, 0}` (the pre-expansion
       literal that Command-Z restores, not Bob's `auto_apply.peel` result; compare
       `testLeadBackspaceThenExpansionBackspaceReopensWithoutReexpanding` on lines
       285-286, where `#w` -> `#write Write ` -> Backspace -> `#write ` -> Backspace ->
       `#`).
   - **`CaptureWikilinkTaskPanelTests.testIDPromptEscapeReturnsToTheCompletedRows`**
     (`Tests/BobMacCaptureTests/CaptureWikilinkTaskPanelTests.swift:716-742`, timed out
     at line 740 in run `50093556611`):
     - After escaping the ID prompt with `filterText == "oven"`, line 739 toggles back
       to open scope (`model.togglePickerClosedTasks()`).
     - None of the 10 open candidates in
       `Tests/Fixtures/wikilink-task-complete-open-first.json` match `"oven"`, and the
       fixture carries `"omitted_closed_tasks": 7`.
     - As soon as `applyClosedTaskScopeSnapshot` presents the open snapshot
       (`candidates.count == Self.openCount`, `includesClosedTasks == false`),
       `loadClosedTaskHistoryIfNeeded` runs because `orderedRowIDs` is empty and merges
       the 7 closed tasks into `picker.candidates` (`Self.openCount + Self.closedCount`,
       `closedHistoryLoaded == true`, still `includesClosedTasks == false`).
     - Line 740 calls `waitForScope(model, closed: false)`, which polls every 20 ms for
       `candidates.count == Self.openCount`. Whenever the background history load
       finishes before the next 20 ms poll, `candidates.count` is already
       `Self.openCount + Self.closedCount` and never returns to `Self.openCount`,
       causing a 5-second timeout.
2. **Transient GitHub hosted macOS arm64 runner capacity timeouts** (not a code defect):
   - Runs `50165434041` (`17e4914`), `50146193145` (`cc180b8`), `50101124939`
     (`04bcfa7`), `50069127473` (`67e35cf`), `49920178475` (`ba2a663`), and precommit
     runs `50167013156` and `50173347175` exited after ~15m02s with
     `The job was not acquired by Runner of type hosted even after multiple attempts`
     and GitHub's macOS arm64 capacity-constraints notice (also observed on `bob-cli`
     and `sase-listen` macOS jobs).
   - `.github/workflows/ci.yml` must remain on `macos-26` (the `Show toolchain` step
     enforces `sdk_version >= 26`) and should not be modified for this infrastructure
     issue.
   - Because HEAD commit `17e4914`
     (`feat(mac-capture): connect Took preview to guarded submit`) has not yet completed
     a macOS CI run due to runner acquisition failure, the verification step below must
     verify the full macOS suite on top of `17e4914` and fix any newly surfaced issue if
     one appears.

## Governing Decisions

- `decisions:mac-capture-is-a-thin-client`: Bob authors `capture-rewrite` edits/cursors
  and `auto_apply.peel` bytes; Bob Mac Capture applies them verbatim.
- `decisions:capture-expands-unique-type-prefixes`: Backspace peels an armed expansion
  to Bob's `peel` and suppresses re-expansion, whereas Command-Z restores the literal
  typed draft.
- `decisions:capture-type-expansion-types-the-lead`: On a lead-bearing expansion,
  Backspace removes the lead first and then peels the type marker as a separate edit.
- `decisions:type-accelerators-claim-one-letter`: Single-letter type accelerator `f`
  expands `#f` to `#fix` with `peel: "#"`.

## Implementation Steps

Open the linked `bob-mac-capture` repository using `/sase_repo`
(`sase repo open bob-mac-capture -r "Fix failing macOS CI tests"`), read its
`AGENTS.md`, and make all edits exclusively inside the printed checkout path. Format
only changed lines to match `.swift-format` (4-space indentation, 100-column lines);
never re-indent whole files. No changes are needed in `bob-cli`.

### 1. Fix caret synchronization in `CaptureHashAliasTests`

File: `Tests/BobMacCaptureTests/CaptureHashAliasTests.swift`

- Add a small private helper (e.g., `syncEditorAfterInsert(model:textView:)`) that
  mirrors `textView.string` and `textView.selectedRange().location` into `model`:
  - Compute `let text = textView.string` and
    `let caretUTF8 = utf8Offset(in: text, utf16Offset: textView.selectedRange().location) ?? text.utf8.count`
    (both `utf8Offset(in:utf16Offset:)` and `attributedStringIndex(in:utf8Offset:)` are
    already public from `CaptureCore`).
  - Set `model.plainDraft = text`.
  - Set `model.editorSelection` to `AttributedTextSelection(insertionPoint: index)`
    using `attributedStringIndex(in: model.attributedDraft, utf8Offset: caretUTF8)`
    (falling back to `model.attributedDraft.endIndex`).
  - Call `model.editorTextDidChange(cursorUTF8Offset: caretUTF8)`.
- Use this helper in `typeBackslash`, `typeDot`, and `typeText` (lines 98-141).
  - For all existing end-of-text tests, `textView.selectedRange().location` equals
    `(text as NSString).length`, so behavior is identical.
  - For `testItemStartBackslashPreservesSeparatedTitleSuffix`, typing `\` at `{0, 0}`
    before `" stranded"` now reports `cursorUTF8Offset == 1`, matching
    `pendingSeparatorToggleIntent.expectedCursorUTF8 == 1`, allowing `capture-rewrite`
    to rewrite `"\\ stranded"` to `"# stranded"`, arm `hashItemStartRestoreArm`, and
    open the `task_type` completion menu at caret `{1, 0}`.

### 2. Fix peel assertions in `CaptureTypeExpansionHostedTests`

File: `Tests/BobMacCaptureTests/CaptureTypeExpansionHostedTests.swift`

- In `testSeparatedSuffixBackspaceRestoresParkedMarkerCaret` (lines 315-318):
  - After the second `XCTAssertTrue(hosted.controller.perform(.deleteBackward))`, assert
    Bob's `auto_apply.peel` outcome:
    - `XCTAssertEqual(hosted.textView.string, "# stranded")`
    - `XCTAssertEqual(hosted.textView.selectedRange(), NSRange(location: 1, length: 0))`
  - Call `sync(hosted)` and assert
    `XCTAssertNil(hosted.model.typeExpansionArmForTests())` and
    `XCTAssertEqual(hosted.model.typeExpansionSuppressedDraftForTesting, "# stranded")`,
    matching `testLeadBackspaceThenExpansionBackspaceReopensWithoutReexpanding` directly
    above it.

### 3. Eliminate the open-filter history-load race in `CaptureWikilinkTaskPanelTests`

File: `Tests/BobMacCaptureTests/CaptureWikilinkTaskPanelTests.swift`

- In `testIDPromptEscapeReturnsToTheCompletedRows` (lines 739-742):
  - After `model.togglePickerClosedTasks()`, wait for the deterministic settled
    open-scope state where `"oven"` has missed the open rows and auto-loaded completed
    history:
    - `await waitUntil { model.picker?.includesClosedTasks == false && model.picker?.candidates.count == Self.openCount + Self.closedCount }`
    - `await model.waitForPickerPresentationForTests()`
  - Assert `XCTAssertEqual(model.picker?.filterText, "oven")` and
    `XCTAssertEqual(model.picker?.closedHistoryLoaded, true)` (confirming the open
    toggle completed, kept the `"oven"` filter, and settled cleanly without racing the
    transient `Self.openCount` snapshot).
  - Leave `waitForScope(model, closed:)` unchanged for all other tests whose filters
    match open rows or are empty.

## Verification

Follow `bob-mac-capture/AGENTS.md` strictly (never land uncompiled Swift and never skip
the macOS CI gate):

1. **Local portable check and script tests** (in the `bob-mac-capture` checkout):
   - Run `just portable-check` (runs `swift format lint`, `swift build --build-tests`,
     and `swift test` for `CaptureCoreTests` / `RefsCoreTests`).
   - Run `just check-scripts`.
2. **Best-effort Mac scratch compilation & test typecheck** (because `portable-check`
   cannot compile `Tests/BobMacCaptureTests`):
   - Rsync the `bob-mac-capture` checkout (excluding `.build` and `.git`) to a temporary
     scratch directory on `mac`, run `./Scripts/bundle.sh` and `just typecheck-tests`,
     and delete the scratch directory afterward (never touch Bryan's checkout or run
     `just install`). If `mac` is offline, note that in the final report and proceed to
     step 3.
3. **Pre-land macOS CI verification**:
   - Run `./Scripts/macos-ci-check` from the `bob-mac-capture` checkout (using
     `/sase_monitor` since the macOS job takes ~25-35 minutes).
   - Confirm every required step (`Lint Swift formatting`, `Build`, `Test`, `Bundle`,
     `Verify plist and signature`, `Launch smoke test`, `Install and reinstall`) passes
     — specifically verifying that all 3 fixed tests in `BobMacCaptureTests` and the
     previously unverified `17e4914` Took tests pass cleanly.
   - If `Scripts/macos-ci-check` exits `2` solely because GitHub failed to acquire a
     `macos-26` hosted runner after 15 minutes
     (`The job was not acquired by Runner of type hosted even after multiple attempts`),
     inspect the run annotation to confirm it was a capacity timeout and retry
     `Scripts/macos-ci-check` rather than skipping the gate.
   - If `Scripts/macos-ci-check` reveals any previously unseen test failure from HEAD
     `17e4914`, diagnose and fix it before completing the turn.
4. **Post-push exact-SHA watch**:
   - Follow `bob-mac-capture/AGENTS.md` and `/sase_final` to commit cleanly and watch
     the pushed exact-SHA macOS CI run to green if applicable.
