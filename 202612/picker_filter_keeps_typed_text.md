---
tier: tale
title: Keep already typed text when a capture picker opens
goal:
  The block ID picker and the other pickers that share its filter bar open with the
  typed text unselected and the caret after it.
size: small
proposed_by: bbugyi200.apollo.bob-cli-1b7--review
proposed_with: codex/gpt-6.3-astra
bead: bob-cli-1b7
create_time: 2026-12-30 20:08:34
status: wip
---

- **BEAD:**
  [bob-cli-1b7](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-1b7/README.md)

# Keep already typed text when a capture picker opens

## Problem

In the capture panel, typing `@sase:q-` or `@sase^q-` opens the Block ID picker in the
middle of the word. The picker's filter opens with the typed `q-` in it, but selected,
so the next key replaces it. In the video on bead `bob-cli-1b7`, `q-` then `foo` gives
`foo` where `q-foo` was meant.

Cause: AppKit selects a text field's whole text when the field takes the keyboard.
`CapturePickerFilterField`'s coordinator does move the caret to the end, but in
`controlTextDidBeginEditing`, which runs on the first edit. By then that edit is already
replacing the selection.

`:` and `^` use the same field, and so does every other picker drawn by
`CapturePickerCard` (`+`, `&`, `*`, `!`, `~`, `((`, Go To). One change fixes them all.

## Outcome

- A picker opens with the typed text unselected and the caret after it. The next key
  adds to it, Backspace removes one character, and Space after a new ID commits that ID.
- A picker that already has the keyboard keeps its caret when it is asked to take it
  again. Command-X (Open / Closed) in `((` goes through that path, and
  `docs/wikilink-completion.md` already promises that it "keeps the typed filter and
  caret".

## Changes

All code is in the linked repo `bob-mac-capture`. Open it with `/sase_repo` and read its
`AGENTS.md` first. bob-cli itself does not change.

1. **Share the field that already does this.** `CaptureSnippetNSTextField` in
   `Sources/BobMacCapture/CaptureSnippetCardFields.swift` puts the caret after the text
   right after it claims first responder. Move it to
   `Sources/BobMacCapture/CapturePickerFilterField.swift`, next to its superclass
   `CapturePickerFilterNSTextField`, and rename it `CaptureCaretAtEndNSTextField`, since
   it is no longer only for snippets.
2. **Do not claim focus twice.** Give that class the `requestFirstResponder()` override
   that `CaptureSnippetTriggerNSTextField` has today (`guard !holdsFirstResponder`), and
   delete the override from the trigger field, which inherits it.
3. **Use it in the picker card.** In `Sources/BobMacCapture/CapturePickerView.swift`,
   pass `makeField: { CaptureCaretAtEndNSTextField() }` to the filter bar's
   `CapturePickerFilterField`. Update the snippet picker
   (`CaptureSnippetPickerView.swift`) to the new name.
4. **Fix one comment.** In `CapturePanelModel.presentPicker`, the comment above
   `if !(source.isGoto && pickerWasVisible)` says that focusing again would select the
   filter's text. That stops being true. Reword it and keep the condition.
5. **Docs.** In `docs/task-pickers.md`, under "Block ID Picker", add one sentence: the
   filter opens with what you already typed and the caret after it, so you can keep
   typing.

## Leave these as they are

The rule is that text you typed keeps the caret after it, and text Bob suggested opens
selected so that typing replaces it.

- **Add block ID prompt** (`BlockIDField`). It opens with Bob's suggested ID, and the
  docs say it is "fully selected". It opens only after a row is accepted, never while
  typing.
- **Took card's raw answer.** It opens with Bob's answer, often a number. With the caret
  at the end, typing `45` over `5` would give `545`. This is why the fix is not in the
  superclass `CapturePickerFilterNSTextField`, which this field uses too.
- **Relation rename** (selects the old name on purpose), **Name Pomodoro**, the other
  capture cards, and the Refs panel.
- The caret line in `CapturePickerFilterField.Coordinator.controlTextDidBeginEditing`.
  The picker filter and Took answer share this coordinator.

## Tests

In `Tests/BobMacCaptureTests`:

- **The field alone**, in the style of `BlockIDFieldFocusTests`, for a
  `CaptureCaretAtEndNSTextField` holding `q-`:
  - the selection is `{2, 0}` after a claim, both when it is already in a window and
    when it was asked before entering one.
  - with the caret moved to 1, asking again leaves it at 1.
  - from the initial selection, Backspace as the first edit leaves `q`.
- **`BlockIDNSTextField` holding a suggestion** still opens with all of it selected.
- **`:` through the real panel.** Use a real `CapturePanelController` panel over
  `fake-bob`, as `CaptureGotoHostedTests` does. Insert `@file:rea` in the draft editor,
  which `fake-bob` already answers. When the picker's field has the keyboard, check that
  it holds `rea` with selection `{3, 0}`. Insert `d` through its field editor and check
  that `model.picker?.filterText` is `read`.
- **`^` through the real panel.** Insert `idea @mac_inbox^new-id` in the draft editor.
  `fake-bob` already answers this with New ID rules, as in
  `testTaskBlockIDAuthoredIDSideOpensNewIDComposerWithLivePreview`. Check that the
  focused filter holds `new-id` with selection `{6, 0}`. Insert `x`, check that the
  filter is `new-idx`, then insert a space and check that the draft is
  `idea @mac_inbox^new-idx ` and the picker is closed.

In both panel tests, insert the draft in one edit so it includes the separator. Let the
picker take focus on its own. Type through the field editor using its live
`selectedRange()` as the replacement range. Both tests must fail with only the picker
bar's `makeField` argument removed. Every wait needs a timeout, as that repo's
`AGENTS.md` asks.

## Verification

Follow that repo's `AGENTS.md`:

- `just portable-check` on a host with Swift (athena).
- A scratch-copy build and `just typecheck-tests` on the Mac, if it is online.
- Compare Mac picker first-open p95 before and after with the same seeded draft, through
  the filter taking focus. Report the timings or state what was unmeasured if
  unavailable. The budget is 100 ms. A budget miss or a regression over 20% blocks
  landing under the latency decision.
- `just docs-check`.
- `Scripts/macos-ci-check` before landing and `Scripts/macos-ci-check --landed` after
  the push, both through `/sase_monitor`. The new tests run only there.

## Governing decisions

- `decisions:mac-capture-is-a-thin-client`: this is focus handling only. The app parses
  no grammar and calls `bob` no differently.
- `decisions:capture-keystrokes-have-latency-budgets`: the lane is picker first open.
  The added cost is setting one selection when the field takes the keyboard. Nothing is
  added per keystroke and no `bob` lane changes, so `bench_capture` has nothing to
  compare.
- `decisions:task-pickers-toggle-closed-with-cmd-x` applies to Go To Tasks, `((`, `~`
  and `~~` in this card. A selection keeps native Cut. With no selection, Command-X can
  toggle the scope. The Block ID picker keeps native Cut.

## Finish the bead

After the change is landed and `--landed` is green, record the return on `bob-cli-1b7`
with the commit SHA as evidence, then close it:

```bash
sase bead return bob-cli-1b7 -o done -s '<one line>' -v '<how Bryan checks it>' -e <commit SHA>
sase bead close bob-cli-1b7 --note "<what you verified>"
```

Bryan's check, once the new app build is installed: type `@sase:q-`, wait for the
picker, then type `foo`. The filter should read `q-foo`. Repeat with `^` after some
text.
