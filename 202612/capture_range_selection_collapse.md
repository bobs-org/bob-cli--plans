---
tier: tale
title: Keep Shift-extended selections alive in the capture draft editor
goal:
  Shift-arrow, Shift-click, and other range selections in the Bob Mac Capture draft
  editor grow and persist like any macOS text field instead of collapsing to a caret
  after each analysis repaint.
size: medium
proposed_by: bbugyi200.athena.1jx.3
proposed_with: claude/opus
create_time: 2026-12-04 07:57:26
status: wip
---

# Plan: Keep Shift-extended selections alive in the capture draft editor

Vault task `^fix-highlighting-text` in `~/bob/bob.md` ("Fix highlighting text in capture
panel!", clip `vid/20261204_062221.mp4`). Do not edit the vault task; Bryan closes it.

All code changes are in the linked **bob-mac-capture** repository. Open it with
`/sase_repo` (`sase repo open bob-mac-capture -r "<why>"`) and read its `AGENTS.md`
first. No bob-cli change is needed.

Governing decisions: `decisions:mac-capture-is-a-thin-client` (the fix is pure
presentation; no grammar or span logic moves into Swift) and
`decisions:capture-keystrokes-have-latency-budgets` (lane cost statement below).

## Symptom (from the clip)

The 5-second recording has a keystroke track of seven `⇧←` presses, then one `→`. The
caret starts at the end of the word `arsinel` on the last draft line. Each `⇧←` briefly
highlights exactly **one** character. About 100–250 ms later the highlight collapses to
a caret at the **left edge of the highlighted character**. The selection never grows
past one character; the caret just walks left one step per press. The final `→` moves
the caret right by one. Shift-selecting text in the draft editor is therefore
impossible.

## Root cause (hypothesis to confirm with a red test first)

1. `AutosizingCaptureEditor` in `Sources/BobMacCapture/CapturePanelView.swift` is a
   SwiftUI
   `TextEditor(text: $editor.attributedDraft, selection: $editor.editorSelection)`.
   Every selection change reaches `.onReceive(editor.$editorSelection.dropFirst())`,
   which calls `CapturePanelModel.editorSelectionDidChange(to:)`.
2. `editorSelectionDidChange(cursorUTF8Offset:)` (in `CapturePanelModel.swift`) always
   ends with `scheduleAnalysis(cursorUTF8Offset:requestCompletion:trigger: .selection)`.
   For a range selection the cursor is `nil` (`collapsedSelectionUTF8Offset(of:)`
   returns nil for `.ranges`).
3. When that parse lands, `applyParse` calls
   `applyHighlighting(parse:draft:cursorUTF8:)`. That calls
   `editor.transformAttributes { … }`, which runs
   `attributedDraft.transform(updating: &editorSelection, …)` in `CaptureEditorState`.
   It republishes **both** bindings, even though the draft and spans are unchanged.
4. When the SwiftUI `TextEditor` re-applies the attributed value, it collapses a
   non-empty range to its lower bound. A caret survives the same write unchanged. That
   is why typing and plain caret moves look fine and only ranges break.

The invariant comment that commit `8b57693` added to `editorSelectionDidChange`
("selection callbacks never write attributedDraft or editorSelection") is honored inside
the callback. The **async paint the callback schedules** still writes. The collapse
point (the lower bound) and the delay (debounce plus parse round trip) both match the
clip.

## Fix

In `CapturePanelModel.applyHighlighting(parse:draft:cursorUTF8:)`:

- Keep the existing `plainDraft == draft` guard. Keep the `paintedSpanRanges` update and
  the "Ignored malformed parse spans" status exactly as they are.
- Then add a check: if the live `editorSelection` is a **non-empty range**, return
  without calling `editor.transformAttributes` or `applyPickerMarkerHighlight()`. While
  a range is selected, the analysis paint does not write the editor; it is deferred.
- Add a small helper, for example `private var editorSelectionIsNonEmptyRange: Bool`. It
  checks
  `case .ranges(let set) = editor.editorSelection.indices(in: editor.attributedDraft)`
  and returns true when any range in `set.ranges` is non-empty. It does no UTF-8 offset
  conversion, so the check stays O(ranges) on the edit lane.
- The deferral never loses a paint, because every way out of a range already schedules
  an analysis with a caret:
  - Collapsing the range (click, plain arrow, `→`) fires `editorSelectionDidChange` with
    a caret, which schedules a `.selection` analysis, which paints.
  - Typing over the range or cutting it is an edit, which runs `editorTextDidChange`,
    which schedules a `.edit` analysis, which paints.
  - Programmatic draft writes go through `setPlainDraft`, which replaces the draft
    wholesale and restores a caret.
  - Write the rule into the doc comment on `applyHighlighting`.
- Extend the invariant comment in `editorSelectionDidChange`: the analysis that a
  selection change schedules also never writes the editor while a non-empty range is
  live.
- Leave `CaptureEditorState.transformAttributes`, the picker marker wash and clear
  paths, and the whitespace-only clear in `editorTextDidChange` unchanged. Those run in
  picker or edit flows that hold a caret.
- Do **not** re-assert the native `NSTextView` selection after a write, and do not write
  `editorSelection` from the paint. Either would bring back the echo loop that `8b57693`
  removed.

If the red test (below) shows that the selection still collapses after this guard, the
hypothesis is incomplete. In that case, find the other writer on the `.selection`
analysis path before landing: `applyParse`, `updateRecordPresentation`, the live preview
start, `applyQuietCaretGoto`, or any `restoreSelection` or `setSelectedRange` it
reaches. Guard that writer with the same rule: a non-empty range is never rewritten by
analysis-driven presentation.

## Tests

### Model tests (deterministic, no subprocess)

Add these to `Tests/BobMacCaptureTests/CaptureEditorHighlightTests.swift`, next to
`testRequirementSelectionCallbacksNeverWriteAttributedDraft`, and reuse its helpers
(`Self.parse(draft:spans:)`, `applyEditorHighlightingForTests`, `applyParseForTests`):

1. **A range selection blocks the paint write.** Paint a draft with spans at a caret.
   Set `model.editorSelection = AttributedTextSelection(range:)` over a non-empty span.
   Then subscribe sinks to `model.editor.$attributedDraft.dropFirst()` and
   `$editorSelection.dropFirst()`. Call `applyParseForTests(parse, draft:)` with a `nil`
   cursor. Assert:
   - neither publisher fired;
   - the attributed draft is unchanged;
   - `utf8SelectionRange(of: model.editorSelection)` still equals the range you set.
2. **The deferred paint resolves on collapse.** Start from an unpainted
   `replacePlainText` draft with a range selected. Call `applyParseForTests`, then
   assert the text is still unpainted (no span foreground or background). Collapse to a
   caret with `AttributedTextSelection(insertionPoint:)` and call `applyParseForTests`
   with that `cursorUTF8`. Assert the span paint is now present.
3. **The caret path is unchanged.** With a caret selection, `applyParseForTests` still
   paints, and `$attributedDraft` fires exactly once.

### Hosted regression test (real `NSTextView`)

Add a new file `Tests/BobMacCaptureTests/CaptureRangeSelectionHostedTests.swift`,
modeled on `CaptureUnconfiguredThemeHostedTests.swift`:
`CapturePanelModel(debounceNanoseconds: 0)`, `BobProcessClient` on
`Tests/Fixtures/fake-bob`, and `CapturePanelController.makePanelIfNeeded()` / `show()` /
`waitForEditor`.

- Use a parse response with at least one span over the draft, so the unfixed path really
  writes attributes. Use the fake-bob default `capture-parse` output if it has spans;
  otherwise pick an existing `capture-parse-*.json` fixture through
  `FAKE_BOB_PARSE_FIXTURE`. Do not add a new fixture unless no existing one has spans.
- Set `FAKE_BOB_RECORD_PATH` to a temp file. To know when each analysis has landed,
  count `^argv=capture-parse` lines in that file; fake-bob's caret-goto refresh already
  uses this pattern. After the count increments, wait a short bounded settle.
- Steps:
  1. Insert the draft and wait for its parse paint.
  2. Put the caret at the end with `editor.setSelectedRange`.
  3. Three times: call `editor.moveLeftAndModifySelection(nil)`, wait for one more
     parse, then assert
     `editor.selectedRange() == NSRange(location: end - k, length: k)`.
  4. Call `editor.moveRight(nil)` and assert the caret lands at the range end.
- Use only timed `waitUntil` loops. Never await an untimed continuation, because
  AGENTS.md treats a watchdog death as a hang.

### Red first

1. Before applying the fix, run `Scripts/macos-ci-check` on a working tree that has only
   the new tests. The script snapshots the working tree, so no commit is needed. Confirm
   the hosted test fails on its `selectedRange` assertion. Model test 1 should fail too.
2. If the hosted test passes on the unfixed tree, the harness is not reproducing the
   bug. Try real key events: an `NSEvent.keyEvent` keyDown with `.shift`, keyCode 123,
   and `NSLeftArrowFunctionKey` characters, sent with `panel.sendEvent`. Then apply the
   "hypothesis is incomplete" step above.
3. If the hosted test still cannot reproduce the bug, keep the model tests as the
   regression guard and say so in the final report.

## Lane cost (`decisions:capture-keystrokes-have-latency-budgets`)

- **Lane:** the Mac parse-apply paint step (`applyParse` → `applyHighlighting`, inside
  the `applyParseUI` signpost) on the `.selection` and `.edit` analyses.
- **Unchanged:** no bob-cli lane, subprocess count, payload, or debounce changes.
- **Caret paints:** one selection-shape check is added, with no UTF-8 conversion.
- **Range-selection paints:** the attributed write and the picker re-wash are skipped,
  which is strictly less work.
- **Bench:** `scripts/dev/bench_capture` measures only bob wall time, RSS, and bytes, so
  its before and after results are identical by construction. Put this statement in the
  commit body instead of running a bench that cannot observe the change. The in-app
  signpost report stays owed, as recorded in the runbook.

## Verification (follow the bob-mac-capture `AGENTS.md`)

- Run `just portable-check`, on athena if this host lacks `swift`.
- Best effort: compile a scratch copy on the Mac. Rsync it without `.build` and `.git`,
  run `bundle.sh` and `just typecheck-tests`, then delete the copy. Never use Bryan's
  checkout or `just install`. If the Mac is offline, say that the macOS targets are
  unverified there.
- `Scripts/macos-ci-check` must be green on the final tree: Lint, Build, Test (including
  the new model and hosted tests), and Bundle.
- Use `.swift-format` on changed lines only.
- After the push, watch the exact-SHA macOS run to green with `/sase_monitor`.
- Manual check for Bryan's report:
  - `⇧←` ×N grows the selection, and `⇧→` shrinks it.
  - `⇧⌥←` extends by word.
  - Shift-click extends the selection.
  - `⌘C` copies the whole range.
  - Typing over the range replaces it.
  - After `→`, the highlight colors repaint.

## Out of scope

- Every Shift-arrow still re-runs `capture-parse` plus the live preview, and the Capture
  button can grey out briefly. This is the existing `.selection` analysis cost, not this
  bug. If the implementer judges it worth fixing, file a follow-up task bead with
  `/sase_new_task` instead of widening this change.
- The sibling vault tasks `^fix-cmd-z` (undo) and `^fix-j-k-in-prop-editor`.
- Docs: none needed. The fix restores standard macOS text-selection behavior, and no doc
  describes the broken behavior.
