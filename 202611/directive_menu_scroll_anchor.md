---
tier: tale
title: Keep the whole % menu in view when the preview error lands
goal:
  Typing a bare % in Bob Mac Capture shows the entire CAPTURE AS menu from its top
  (title, ITEM rows, TASK rows, footer), even though bob's incomplete-directive preview
  error appears below it at the same moment.
size: medium
proposed_by: bbugyi200.apollo.gk.2.f0
proposed_with: claude/opus
create_time: 2026-11-30 10:48:09
status: wip
---

# Plan: Keep the whole `%` menu in view when the preview error lands

Follow-up to the approved plan `plan:202611/show_all_directives.md` (task
`^show-all-directives` in `~/bob/bob.md`). Its Mac change, bob-mac-capture commit
`5a4ccdea` ("fix(capture): size the directive menu to fit every row"), grew the menu,
but Bryan's screencast `~/tmp/screencasts/20261130_103023.mp4` shows that the `%` menu
still does not show every directive. It now loses the **top** of the menu instead of the
TASK rows.

## What the screencast shows

The keystrokes are `foo bar %`, then `c`, Ctrl-N, two Backspaces, `%`, `c`, and
Backspace. Each time the draft ends in a bare `%` (at 0:04, 0:09, and 0:12–0:13):

- The CAPTURE AS menu starts part-way through the `%t` Template row. The CAPTURE AS
  title, the ITEM header, `%c` Clip, and `%n` Note are above the visible area. The TASK
  group (`%f %s %z %p %o`) and the footer are fully visible.
- Below the menu are the red `` `%` is incomplete: add a directive (…) `` error with
  **Retry** and **Copy Diagnostic**, and then a failed preview pane with the same text.
  The footer status says "Preview failed".
- The panel fills the screen. A vertical scroller sits on the panel's right edge, beside
  the region between the editor and the footer. Its thumb is at the bottom, so that
  region has been scrolled to its end.
- The menu's top edge has no rounded corners. The cut is where the auxiliary region
  starts, not where the menu itself starts.

## Verified root cause

1. **The menu shares a scroll view with the error and the preview.** In
   `Sources/BobMacCapture/CapturePanelView.swift`, `auxiliaryScrollRegion` wraps
   `auxiliaryContent` in an outer `ScrollView(.vertical)`. That content holds the
   `CompletionList` (`AuxiliarySection.completion`), the destination summary, the red
   `model.errorMessage` block (`AuxiliarySection.error`), the `PreviewPane`, and the
   notices.
2. **A bare `%` always fails the live preview.** The draft is an incomplete directive,
   so bob's live dry run refuses with code `incomplete_directive`. The live-preview
   failure path in `CapturePanelModel.swift` (the `case .failure(let failure)` branch
   that ends in `refuseStatus("Preview failed")`) sets
   `previewState = .failed(failure.error)` and `errorMessage = failure.error`. So the
   error and the failed preview show up at almost the same moment as the `%` menu.
3. **The error steals the scroll position.** `auxiliaryScrollRegion` has
   `.onChange(of: model.errorMessage) { proxy.scrollTo(AuxiliarySection.error, anchor: .center) }`.
   When the `%` refusal arrives, the outer region scrolls toward the error. The error is
   near the end of the content, so centering it clamps to the end, and the top of the
   menu scrolls out of view.
4. **`5a4ccdea` made the content overflow.** Before that commit, the menu was capped at
   252 pt. Menu plus error plus preview fit on screen, the outer region had no scroll
   range, and the `scrollTo` did nothing. (The bug then was clipping inside the menu.)
   `5a4ccdea` made the menu as tall as `CaptureDirectiveMenuHeightPolicy.ceilingHeight`,
   which is screen − margins − chrome − editor. That is the whole auxiliary viewport.
   The ceiling leaves out the error and preview sections that sit in the same scroll
   view. On Bryan's screen, the menu is about 570 pt, and the error plus the failed
   preview add about 200 pt more. The region overflows, and step 3 hides the top.
5. **Why the earlier tests passed.** The new `CaptureDirectiveMenuLayoutTests` check
   only the pure height math. No test hosted the panel with a live-preview error under
   the menu. The earlier implementation also never ran `Scripts/macos-ci-check`, so its
   Swift tests never ran before it landed.

Rejected fixes:

- **Subtracting the error and preview from the menu ceiling.** This would shrink the
  menu back below its natural height and clip the TASK rows again.
- **Hiding bob's `incomplete_directive` error while the menu is open.** This is a
  presentation change nobody asked for, and the error is bob's to report. It is out of
  scope.

### Governing decisions

- `decisions:mac-capture-is-a-thin-client`: bob authors every directive row and every
  preview error. This fix changes only where the Mac's auxiliary region is scrolled. It
  must not add, drop, reorder, reword, or suppress any bob row or error.
- `decisions:capture-task-directives-are-line-owned`: one `%` menu teaches every "how"
  answer, so all of its rows must be visible: the ITEM group as well as the TASK group.
- `decisions:bob-cli-releases-ride-a-daily-train`: bob-cli does not change in this plan.
  Do not edit `Cargo.toml` versions or `CHANGELOG.md`. No commit breaks a contract, so
  none takes `!`.

## Acceptance

1. With the screencast's draft `foo bar %` on a task line, the live preview fails with
   bob's `incomplete_directive` error, and the menu opens with its top in view. On a
   screen where the menu's natural height fits the auxiliary viewport, that includes the
   CAPTURE AS title, the ITEM header, `%c %n %t`, the TASK header, `%f %s %z %p %o`, and
   the footer, all at once. The red error and the failed preview stay below the menu.
   The user can scroll the region down to read them.
2. The order in which the completion and the preview error arrive does not matter. The
   result is the same if the error arrives first, if the menu arrives first, or if the
   user retypes `%` after `%c` and Backspace (the screencast's second and third repros).
3. Moving the selection with Ctrl-N, Ctrl-P, or the arrow keys down to `%o` and back
   leaves the menu's top in place. If the screen caps the menu, its inner list scrolls
   the selected row into view and the outer region stays at the menu's top.
4. Error reveal still works when no menu is open. A new or changed `errorMessage`
   scrolls into view at `.center`, as it does today. Closing a completion menu while an
   error is still showing reveals that error.
5. Menu heights do not change, except that a directive menu with an alias tip now stays
   within the ceiling (step 3 below). The generic, `task_type`, place-menu,
   record-fallback, and other contexts keep the heights they have today.
6. `docs/capture-panel.md` describes the new scroll ownership.

## Changes (bob-mac-capture only)

Open the linked repo with `/sase_repo` (`sase repo open bob-mac-capture -r "<reason>"`)
and read its `AGENTS.md` before you edit. bob-cli needs no change.

### 1. Add a pure reveal policy

In `CapturePanelView.swift`, next to `CaptureDirectiveMenuHeightPolicy`, add a small
pure type, for example `CaptureAuxiliaryRevealPolicy`. Given the auxiliary region's
state, it returns which section to reveal, or `nil`:

- A completion menu is showing **inside the auxiliary scroll region** → reveal the
  completion with anchor `.top`. A completion shows inside the region when
  `model.completionVisible` is true and none of the task-ID, relation-label, or
  Pomodoro-name prompts is showing in its place. This matches the branches of
  `auxiliaryContent`.
- Otherwise, if an error is present → reveal the error with anchor `.center`. This is
  today's behavior.
- Otherwise → `nil`.

The type needs no SwiftUI dependency, so plain unit tests can pin it.

### 2. Route every reveal through the policy

In `auxiliaryScrollRegion`:

- Replace the body of the `errorMessage` `onChange` with a call to one helper. The
  helper asks the policy what to reveal and calls `proxy.scrollTo(…)` with that section
  and anchor.
- Call the same helper when any of these changes:
  - whether the completion is showing in the region;
  - `model.completionResponse?.context`;
  - `measuredDirectiveMenuContentHeight`, so a menu that grows after its first frame
    still starts at its top.
- When the menu closes and the policy returns `.error`, the error is revealed
  (acceptance 4).
- Do not add a reveal trigger for preview-pane height changes. A pane growing below an
  offset of 0 does not move the menu.
- The completion may not be laid out yet in the transaction that shows it. If the hosted
  test shows that a same-transaction `scrollTo` does not land, defer the reveal by one
  main-actor turn (for example `Task { @MainActor in … }`). Do not use timers or sleeps.
- `CompletionList` has its own inner `scrollTo(index, anchor: .center)` for keyboard
  selection. Keep it. The hosted test in step 4 checks that it does not move the outer
  region when the whole menu fits (acceptance 3).

### 3. Keep a directive menu with an alias tip inside the ceiling

Today `completionViewportHeight` adds `CapturePanelLayout.aliasTipHostHeight` after the
directive policy has already capped the list at the ceiling. A tip beside a capped menu
can therefore make the menu taller than the auxiliary viewport. For the `directive`
context, include the tip height in the policy so that
`viewportHeight = min(natural + tip, ceiling)`. One way is a `tipHeight` input on
`CaptureDirectiveMenuHeightPolicy`. Then do not add the tip a second time. Every other
context keeps today's `base + aliasTipHostHeight`.

### 4. Tests (Swift, `Tests/BobMacCaptureTests/`)

- **Policy unit tests.** Add these to `CaptureDirectiveMenuLayoutTests.swift`:
  - completion showing, with or without an error → completion top;
  - no completion with an error → error center;
  - neither → `nil`;
  - a prompt showing in place of the completion, with an error → error center;
  - a directive policy with a tip input: on a tall screen the viewport equals natural +
    tip, and on a short screen it equals the ceiling and never exceeds it.
- **Hosted regression test.** Add a new file, for example
  `CaptureDirectiveMenuScrollHostedTests.swift`, that reproduces the screencast:
  - Host `CapturePanelView(model:)` in an `NSWindow` (or `NSPanel`) with a fixed content
    size that is too short for menu, error, and preview together, for example about 760
    × 600 pt.
  - Set `model.availableScreenHeight` so that the panel's screen budget matches the
    window. Then the directive ceiling equals the window's real auxiliary viewport.
  - Install the eight-row menu from `Tests/Fixtures/directive-complete-task-groups.json`
    (draft `Fix sink %`). Set `errorMessage` and `previewState = .failed(…)` to bob's
    refusal text from `Tests/Fixtures/directive-capture-bare-percent-refused.json`. Set
    them directly the same way the live-preview failure path does, or extend
    `Tests/Fixtures/fake-bob` so it answers the `Fix sink %` dry run with that fixture
    and drive the real path.
  - Cover both arrival orders: error then menu, and menu then error.
  - Settle the layout with the same run-loop and `layoutSubtreeIfNeeded` loop pattern
    used in `RefsListScrollHostedTests`. Find the outer auxiliary `NSScrollView` (the
    ancestor of the completion list's inner scroll view).
  - Assert that its `documentVisibleRect.minY` is about 0. Also assert that the inner
    directive list's document fits its clip, so no row is clipped.
  - Then move the selection to the last row (`selectNextCompletion()` repeatedly) and
    assert that the outer offset is still about 0.
  - Add a third case: with the completion dismissed and an error present, the outer
    region reveals the error.
  - Include clip bounds, document height, and offset in the assertion messages, the way
    `listDiagnostics` does, so a CI failure explains itself.
- Keep every existing directive, layout, and alias-tip test passing. Update
  `testAliasTipBudgetUsesDirectiveHeight` only if step 3 changes what it asserts.

### 5. Docs

In `docs/capture-panel.md`, find the paragraph that starts "Completion, destination,
preview, and error details live in the auxiliary overflow region". Add that while a
completion menu is open it owns that region's scroll position. The region stays at the
menu's top even when a preview error or a preview lands below it. A new error scrolls
into view only when no menu is open, and closing a menu reveals an error that is still
showing. Keep the directive-menu sentence that 5a4ccdea added, and keep both changes
short. Run `just docs-check`.

## Verification (do not skip any step)

- Follow the repo's `AGENTS.md`. Run `just portable-check`. If `swift` is missing on
  this host, run it on athena.
- On the Mac, compile a scratch copy: rsync without `.build` and `.git`, run
  `Scripts/bundle.sh` and `just typecheck-tests`, then delete the copy. Never use
  Bryan's checkout or `just install`. If the Mac is offline, say in the final report
  that the macOS targets are unverified.
- Run `swift-format lint` on the files you changed. Format only the lines you change.
- Run `Scripts/macos-ci-check` from the bob-mac-capture checkout before finishing. It
  pushes a throwaway snapshot and waits for the exact-SHA macOS run, which is the only
  place the new hosted test actually executes. The run is long, so start it through
  `/sase_monitor` and do not end the turn early. It must report every macOS step green,
  including the new hosted test. If a step fails, fix the cause and rerun it. Do not
  report the work done while macOS CI is red or unverified.
- In the final report, ask Bryan to reinstall the app and retype `foo bar %` to confirm
  the result on his own screen.
