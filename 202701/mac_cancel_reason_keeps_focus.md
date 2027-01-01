---
tier: tale
size: small
title: Typing a cancel reason no longer stages it after one letter
goal:
  In Bob Mac Capture's Pull in card, the "Why cancel?" field stays open while a reason
  is typed, and stages it only on Return or a click away.
proposed_by: bbugyi200.apollo.bob-cli-1bx--review
proposed_with: codex/gpt-6.3-astra
bead: bob-cli-1bx
create_time: 2027-01-01 17:40:04
status: wip
---

- **BEAD:**
  [bob-cli-1bx](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-1bx/README.md)

# Typing a cancel reason no longer stages it after one letter

## What is wrong

Bryan's video starts with Cancel staged on the first **Pull in** row in Bob Mac Capture.
Control-Shift-X clears it. A second Control-Shift-X opens `Why cancel? (optional)`.
Typing `I` immediately stages Cancel with the reason “I”, closes the field, and moves to
the next row. The card is still waiting for submission. No vault write is shown.

The task calls this the Obsidian successor panel, but the panel in the video is Mac
Capture's, floating over Obsidian. Obsidian's own successor picker does not have this
fault: typing in its reason field redraws only the hint band under it, and its blur
handler ignores focus that stays in the field. No `bob-plugins` or `bob-cli` change is
needed.

## Likely cause

All paths are in the `bob-mac-capture` linked repo, under `Sources/BobMacCapture/`.

1. AppKit sends `controlTextDidBeginEditing` on the first keystroke, not when the field
   gets the keyboard. `CapturePickerFilterField.swift` reports it as
   `onFocusChange(true)`.
2. The reason field answers with `focusPullInReasonField()`, which makes a new focus
   request (`CapturePanelModel.swift`).
3. `updateNSView` sees the new sequence and calls `requestFirstResponder()`. The field's
   editor already has the keyboard. Calling
   [`makeFirstResponder`](https://developer.apple.com/documentation/appkit/nswindow/makefirstresponder%28_%3A%29)
   with the field can make the editor resign and end the edit.
4. The end of the edit arrives as a blur, and `pullInReasonFieldDidBlur()` confirms the
   cancel with the text so far: one letter.

Two sibling classes already refuse to claim the keyboard twice
(`CaptureCaretAtEndNSTextField` and `CaptureFocusReportingFilterField`). The base class,
which the reason field uses, does not. Walking `USED BEFORE` or the `LINK` band can
repeat that request. The **Pull in**, inbox route and File under filters also use the
base class and ask for focus when editing begins. They ignore the blur, but if the
request selects the first letter, the second replaces it.

The video shows the result. Step 1 tests whether the extra request ends the edit.

## The fix

### 1. Write the tests first and watch them fail

Add `Tests/BobMacCaptureTests/CapturePullInReasonFieldHostedTests.swift`. It drives the
real panel with `fake-bob`, following `PickerFilterFocusTests` (real panel, field editor
`insertText`) and `CapturePullInChoiceModelTests.openOfferCloseChoice` (the
`capture-offer-close-preview.json` fixture). Send shortcuts and Return through the
controller as in `SnippetCardHarness.press`. Wait for the reason field's own editor
using `pullInReasonFieldAccessibilityIdentifier`. Type one character at a time using the
live selection. Let SwiftUI update and the queued focus retry run before each check. Use
bounded waits throughout.

- Start as in the video with Alpha highlighted and Cancel staged on it, and Beta marked.
  Clear and reopen with the two shortcuts. Type `It moved` in `Why cancel?`. After each
  character the editor and `activeReasonText` show the full text so far, the reason
  still has focus, Alpha has no verdict and stays highlighted, and Beta stays marked.
  Return stages `It moved` once and moves to Beta.
- Repeat the typing and Return checks for `Why drop it?` with
  `capture-req-close-preview.json`. Check the requirement's Drop choice.
- Type `du`, wait for the recall rows, then press Control-N. The field stays open and
  the next character appends to `duplicate of planning`.
- In separate tests click a visible `USED BEFORE` row after typing `no` and a `LINK` row
  after typing `fix [[sas`. Send mouse down and up to the panel so the tests cover focus
  changes around the tap. Check the inserted text, focus and absence of a verdict. Then
  move focus away in AppKit and check the full reason is staged exactly once. Calling
  the model's row and blur handlers skips this path.
- Type `Superseded by ((api do` to match `pull-in-links-tasks.json`. Enter NAME on the
  row without an ID and wait for its ID field to take focus. Esc returns to the reason
  with the caret at the end and nothing selected.
- Two letters typed in **Filter offers** give a two-letter filter.

Add one test to `PickerFilterFocusTests` for the base `CapturePickerFilterNSTextField`.
Type into its editor and move the caret into the text. Watch that field for
`NSControl.textDidEndEditingNotification` while requesting focus again. Expect none,
with the caret unmoved and nothing selected. Checking focus alone misses a lost and
regained edit.

Run `Scripts/macos-ci-check` through `/sase_monitor` with only the tests in place.
Require the typing test to fail because the first `I` ends the edit and stages “I”
before Return. If direct `insertText` misses it, replay the key through the controller
and panel too. If the test still passes, fails differently, or the base test shows no
end of editing, stop and trace the focus requests and editing notifications. Establish
the cause and reproduce the failure before changing production code.

### 2. Never claim the keyboard twice

In `CapturePickerFilterField.swift`, make the base `requestFirstResponder()` return at
once when `holdsFirstResponder` is true. Then delete the two subclass overrides that
only repeat that guard. `CaptureCaretAtEndNSTextField` keeps its caret placement and
`CaptureFocusReportingFilterField` keeps its focus report.

This also covers the Refs panel's fields, which share the base class. `RefsPanel` places
the caret itself after asking, so Command-F behaves as before.

### 3. Put the caret at the end of the reason

In `CapturePullInReasonField` (`CapturePullInChoiceView.swift`), pass
`makeField: { CaptureCaretAtEndNSTextField() }`, as the task picker does. Coming back
from the NAME stage re-focuses a field that already has text, and AppKit would select
all of it, so the next letter would erase the reason.

This only sets the caret when taking focus. If the Control-N test finds that replacing
the text while focused leaves the caret behind, place it at the end on that fill only.
Preserve manual caret moves and the position Bob returns for a link.

### 4. Remove the two blur tokens

`pullInRecallSuppressBlur` and `pullInLinkSuppressBlur` each swallow one blur after a
row is picked. Both rows use tap gestures. If a tap keeps focus, its token stays set and
can swallow the next real blur, even in the same edit.

Delete both, their branches in `pullInReasonFieldDidBlur()`, and the comments that
describe them (`CapturePanelModel.swift`, `CapturePullInRecallBand.swift`,
`CapturePullInLinkBand.swift`). Keep the `isNaming` check, because that focus move is
real. Replace `testRowClickFillsAndBlurDoesNotConfirm`, which tests the token, with the
hosted row tests above.

If either click still ends the edit, trace whether that happens before the tap handler
or during the fill. Prevent the focus change or suppress only the blur caused by that
operation. A token set in the tap handler is too late for a mouse-down blur. Any
suppression must expire when the operation finishes, even if no blur arrived. Both click
tests must pass, including the first real blur afterwards.

## What stays the same

- Return confirms, Esc and Control-[ go back one layer, and clicking away still confirms
  what was typed (`decisions:q-and-ctrl-bracket-mirror-esc`).
- This is focus handling only. Nothing about grammar, previews, or writes moves into
  Swift (`decisions:mac-capture-is-a-thin-client`).
- The focus guard removes a repeat claim and adds no subprocess. Compare the local
  picker filter before and after in the two macOS CI runs. Record the filter timing from
  `testCardOpensAndFiltersWithinBudget` and check the hosted field for repeat focus
  claims. The model timing alone cannot establish the 16 ms Mac p95 for the UI
  (`decisions:capture-keystrokes-have-latency-budgets`).

## Checks

1. `just portable-check` on a tailnet host with Swift (athena), not on the Mac.
2. `Scripts/macos-ci-check` through `/sase_monitor`, green on the final files, before
   landing. The macOS code is unverified until its **Build** and both test steps pass.
3. `Scripts/macos-ci-check --landed` through `/sase_monitor` after the push.

Then record the return and close the bead:

- `sase bead return bob-cli-1bx -o done` with the landed `bob-mac-capture` commit as
  evidence. The check line for Bryan: run `just install` on the Mac, press
  Control-Shift-X on a **Pull in** row, type a full sentence, and see that it is staged
  only on Return.
- `sase bead close bob-cli-1bx --note "<what was verified>"`.
