---
tier: tale
title: Restack the capture preview card after the last-good hold
goal:
  Multi-part capture previews (close card plus Pomodoro blocks, batches, task blocks)
  stack vertically again in both the ready and held states, with a hosted regression
  test that fails on any overlap.
size: small
proposed_by: bbugyi200.athena.1j7
proposed_with: claude/opus
create_time: 2026-12-02 14:26:29
status: wip
---

# Plan: Restack the capture preview card after the last-good hold

## Problem

Since bob-mac-capture `eb6d9ef4` ("feat(capture): hold the last-good preview card across
keystrokes", epic `bob-cli-t1`, phase `bob-cli-t1.10` / mac-hold), any capture preview
made of more than one part draws every part on top of the others. Bryan's screenshot
shows the `x` close preview: the "Close BUILD" card (picker rows, the `x*` hint line,
"Next: BUILD new · carries 2 links") is painted over the Pomodoro blocks ("Completed ·
line 60", "Queued · line 63" and their `+` diff rows). All the text is correct; only the
layout is wrong.

## Root cause (confirmed)

Bryan suspected `bob-cli-t1`. That is right, but the cause is in the Mac view code from
that epic, not in bob-cli's Rust.

- In `Sources/BobMacCapture/CapturePanelView.swift`, `PreviewPane.body` (about lines
  4696–4730) used to put `previewContent(response)` straight into the pane's
  `VStack(alignment: .leading, spacing: 6)`.
- `previewContent(_:)` (about line 4830) is a `@ViewBuilder` with no container of its
  own. It returns many sibling views: the batch header, global destination, mail-close
  banner, plan-budget meter, theme warnings, the `ForEach` of item cards with dividers,
  the task/section-block `VStack`, and the Pomodoro-block `VStack`. The outer `VStack`
  is what stacked them vertically.
- `eb6d9ef4` changed the `.ready` and `.updating` cases to
  `ZStack(alignment: .topTrailing) { previewContent(response).opacity(…); if cue { ProgressView() } }`,
  so they could dim and float the "Updating preview" glyph. A `ZStack` stacks its
  children on the z-axis, and the `.opacity` modifier is applied to each sibling of the
  tuple. So every top-level part of the preview is laid on top of the others.
- This is a static layout bug, not a race. It happens in `.ready` too, not only while a
  card is held, for any preview with two or more top-level parts. Close previews with
  `pomodoro_blocks` hit it, and the fixture `Tests/Fixtures/pomodoro-close-blocks.json`
  (one close plus "completed" and "queued" blocks) has the same shape as the screenshot.
  Multi-capture batches, template chips, budget meters, and task blocks hit it too.
- Tests did not catch it. The t1.10 tests check model state only. The one hosted
  `PreviewPane` height test (`testPreviewPaneHoldsHeightWhileReloading`) uses
  `pomodoro-close-worked.json`, which has no blocks and so only one top-level part.
- The bob-cli commits from the epic (`5b575c3d`, `cbf6980a`, `4c25ad6d`, `c8974a5f`,
  `4bba3521`, `d6bbf9bd`) do not touch the `pomodoro_close` or `pomodoro_blocks` JSON.
  No other bob-mac-capture commit from the epic changes view layout.

## Governing decisions

- `decisions:mac-capture-is-a-thin-client`: the fix stays purely in rendering. The Mac
  still renders Bob's dry-run payload as-is and computes nothing new.
- The epic's reviewer decision `updating_cue = dim` stays as it is. A held card still
  dims to `CapturePreviewHold.dimmedOpacity` after the grace, and the small progress
  glyph still sits at the card's top-trailing corner. The model, `CapturePreviewHold`,
  `previewAuthorizesActions`, and the stale-submit guards do not change. This is not a
  revert of mac-hold.

## Changes (bob-mac-capture only; open it with `/sase_repo`)

### 1. `PreviewPane.body`: stack the preview parts again

Replace the `ZStack` in the `.ready(let response), .updating(let response)` case with a
leading `VStack` that has the pane's spacing (6). Put the glyph in an overlay:

```swift
case .ready(let response), .updating(let response):
    // `previewContent` emits sibling views; stack them like the pane's
    // VStack always did. A ZStack would paint every part on top of the others.
    VStack(alignment: .leading, spacing: 6) {
        previewContent(response)
    }
    .frame(maxWidth: .infinity, alignment: .leading)
    .opacity(model.previewUpdatingCueVisible ? CapturePreviewHold.dimmedOpacity : 1)
    .overlay(alignment: .topTrailing) {
        if model.previewUpdatingCueVisible {
            ProgressView()
                .controlSize(.mini)
                .accessibilityLabel("Updating preview")
        }
    }
    .animation(previewHoldDimAnimation, value: model.previewUpdatingCueVisible)
```

- With `spacing: 6`, `alignment: .leading`, and the full-width frame, the layout comes
  back pixel-for-pixel as it was before `eb6d9ef4`: same spacing, same width proposal to
  each child.
- `.opacity` now dims the whole stack as one group. The overlay comes after it, so the
  glyph is not dimmed, the same as before.
- Add a one-line doc comment on `previewContent(_:)`: it emits sibling views with no
  container of its own, so callers must host it in a vertical stack, never a `ZStack`.
  That warns the next editor.

### 2. Regression test that fails on the overlap

Add the test to `Tests/BobMacCaptureTests/CapturePreviewFullHeightTests.swift`. It
already has `closeSuccessFixture`, `hostedPreviewHeight(for:width:)`,
`readyModel(for:)`, and a JSON-mutating fixture helper
(`closeSuccessLengtheningTaskText`) to copy from. Add a matching held-model helper that
sets `previewResult`, `previewResults`, and `previewState = .updating(success)`.

Name it something like
`testPreviewPaneStacksCloseCardAndPomodoroBlocksWhenReadyAndHeld`. Use
`pomodoro-close-blocks.json` to build three payloads by mutating `pomodoro_blocks`
before decoding:

- S0: no blocks (`pomodoro_blocks` removed or `[]`)
- S1: the fixture as-is (completed, queued)
- S2: the blocks doubled (completed, queued, completed, queued)

For widths 620 and 760, and for both `.ready` and `.updating`, measure the hosted
heights h0, h1, h2. Then assert:

- `h1 - h0 > 40`
- `h2 - h1 > 40`
- `abs((h1 - h0) - (h2 - h1)) <= 2`

Why the third assertion works:

- In a vertical stack both differences come to `h_completed + h_queued + 20`: the outer
  spacing 6 plus the blocks' top padding 4 plus the inner spacing 10 for S1, and two
  inner spacings of 10 for S2.
- Under the `ZStack` bug, either h1 equals h0 (the card is taller than the blocks) or
  the two differences differ by about the card's height. So the assertions catch the
  overlap whichever part is taller.
- Also assert the `.updating` heights equal the `.ready` heights (accuracy 1). That
  shows the held card does not change layout.

Mark the test `@MainActor @available(macOS 26.0, *)` like its neighbours. Keep the
existing tests unchanged.

### 3. Docs

None. `docs/capture-panel.md` already describes the intended behaviour: the card stays,
then dims with a header glyph after about 120 ms. If you do touch docs, run
`just docs-check`.

## Verification (follow bob-mac-capture `AGENTS.md`; never land uncompiled Swift)

1. On athena, run `just portable-check` in bob-mac-capture.
2. Compile a scratch copy on the mac (best effort). Rsync the repo to a temporary
   directory, leaving out `.build` and `.git`. Run `bundle.sh` and then
   `just typecheck-tests`, then delete the copy. Never use Bryan's checkout or
   `just install` there. If the mac is offline, say in the final report that the macOS
   targets are unverified.
3. Run swift-format on the changed lines only: 4-space indent, 100-column limit, no
   re-indenting of whole files.
4. Before landing, run `Scripts/macos-ci-check`. After the push, watch the exact-SHA
   macOS CI run to green with `/sase_monitor`. That run executes the new hosted test.
5. Add a short note to epic bead `bob-cli-t1`: the mac-hold `ZStack` regression and the
   fixing commit. That way the open Mac acceptance phase (`bob-cli-t1.14`) re-checks a
   multi-part close preview by typing `x` with a running Pomodoro.

## Coordination and non-goals

- Phase `bob-cli-t1.11` (narrowing the main-actor keystroke surface in
  `CapturePanelModel`) is in progress. This fix touches only `PreviewPane` in
  `CapturePanelView.swift` and one test file, and leaves `CapturePanelModel` alone, so a
  rebase conflict is unlikely. If one happens, keep the other phase's model changes.
- No bob-cli changes. No `Cargo.toml` or `CHANGELOG.md` edits.
- The glyph stays where it is (the top-trailing corner), and the hold timing and
  semantics stay as they are.
