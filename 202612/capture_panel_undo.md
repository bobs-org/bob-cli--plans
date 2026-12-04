---
tier: tale
title: Fix Command-Z undo in the capture panel
goal:
  Command-Z and Shift-Command-Z in the Bob Mac Capture panel undo and redo real text
  edits in one press each, because highlight repaints never enter the editor's undo
  history.
size: medium
proposed_by: bbugyi200.athena.1jx.2
proposed_with: claude/opus
create_time: 2026-12-04 07:56:54
status: wip
---

# Plan: Fix ⌘Z undo in the capture panel (`^fix-cmd-z`)

Bryan's vault task `^fix-cmd-z` in `bob.md` ("Fix undo (`<cmd+z>`) in capture panel!",
recording `vid/20261204_070441.mp4`). All code changes land in the **bob-mac-capture**
linked repo. Open it with `/sase_repo` (`sase repo open bob-mac-capture -r "<why>"`) and
read its `AGENTS.md` before editing. bob-cli is not touched: no grammar, JSON contract,
version, or changelog change.

Governing decisions: `decisions:mac-capture-is-a-thin-client` (this is an editor-only
fix inside the Mac app; Bob's spans and grammar stay untouched) and
`decisions:capture-keystrokes-have-latency-budgets` (the change states its lane cost
below and adds a counter guard).

## The bug as recorded

The draft has a first line `#fix Fix undo (…) in capture panel! @bob:fix-cmd-z`. Bryan
types `- foo` on line 2, presses ⌃U (the line clears), then presses ⌘Z four times.
Expected: the first ⌘Z restores `- foo`. Actual: the first ⌘Z only selects line 1 (its
highlight paint is "undone"), and none of the later presses ever restores `- foo`.

## Root cause (verified on the Mac, macOS 26.5)

The capture editor is SwiftUI's
`TextEditor(text: $editor.attributedDraft, selection: $editor.editorSelection)` in
`CapturePanelView.swift`. Its backing view is SwiftUI's private
`AttributedPlatformTextView`, and it uses the **window's** `undoManager`. The app paints
Bob's highlight spans by mutating that binding: `CaptureEditorState.transformAttributes`
is called from `applyHighlighting`, the picker marker wash and its clear, the
whitespace-draft clear in `editorTextDidChange`, and route-concealment refreshes.

SwiftUI pushes every model→view binding change into the text view with this stack:

`AppKitRichTextEditorAdaptor.Coordinator.update` → `AttributedTextStorage.commit` →
`PlatformTextViewEditorStorage.shouldChangeText(in:to:)` →
`-[NSTextView shouldChangeTextInRange:replacementString:]`

That path registers `_undoRedoTextOperation:` with an `NSUndoReplaceCharacters` object
on the window undo manager. It does this for **attribute-only** paints too, the same way
it does for real edits. So every highlight repaint becomes an undo step. The commit is
deferred to SwiftUI's own run-loop observer transaction
(`NSHostingView.beginTransaction` from `NSRunLoop.flushObservers`), not to the moment
`transformAttributes` runs. That means calling `disableUndoRegistration()` around the
model mutation cannot cover it.

A throwaway reproduction (SwiftUI `TextEditor` + `AttributedString` binding in an
`NSWindow`) showed three things:

- **No paints:** ⌘Z after ⌃U restores `- foo`.
- **A paint after each edit:** the first ⌘Z undoes only the paint (characters
  unchanged).
- **A repaint after each undo** (what the app does on parse and selection changes):
  every ⌘Z undoes the latest paint, and the repaint registers a new one and clears the
  redo stack. The text is never restored. This matches the recording.

Existing undo tests never caught this. Even the "hosted" suites (for example
`CaptureTypeExpansionHostedTests.makeHostedEditor`) replace the panel's content view
with a plain `NSTextView` that is not bound to SwiftUI, so no SwiftUI commit ever
registers.

## Fix

The capture draft is plain text. Its attributes are presentation derived from Bob's
parse, and the app exposes no user gesture that changes only attributes: paste is plain
text, and there is no Format menu. So **an undo step whose edit leaves the text
storage's characters unchanged is never a user edit**, and the capture panel's undo
history should not record it. Character-changing programmatic writes (`setPlainDraft`,
`restoreDraftUndoably`, stash restore, and the rest) stay undoable exactly as today.

### 1. `CaptureDraftUndoManager` (new file `Sources/BobMacCapture/CaptureDraftUndoManager.swift`)

Create a `final class CaptureDraftUndoManager: UndoManager` with this behavior:

- Override `registerUndo(withTarget:selector:object:)`.
  - If the target is an `NSTextStorage`, registration is enabled, and the manager is
    neither undoing nor redoing:
    - First forward any already-held registration.
    - Then **hold** this registration (target, selector, object) together with an
      immutable snapshot of the storage's characters. Do not forward it yet.
  - Otherwise forward to `super` unchanged. Registrations made while undoing or redoing
    are the redo and undo records themselves and must always pass through.
- Resolve the held registration when its storage posts
  `NSTextStorage.didProcessEditingNotification`:
  - forward it to `super` if the characters changed;
  - drop it if they did not.
  - Use one observer (`object: nil`) that returns at once when nothing is held or the
    notification's object is not the held target.
  - The notification is delivered synchronously on the main thread. Under Swift 6
    isolation, use `MainActor.assumeIsolated` (or mark the class `@MainActor` if the SDK
    allows).
- Forward a held registration before `undo()`, `redo()`, `undoNestedGroup()`, and
  `endUndoGrouping()`, so a registration whose edit never posted (a refused or aborted
  edit) still lands in its own group and is never lost.
- `removeAllActions()` drops a held registration. `removeAllActions(withTarget:)` drops
  it when the target matches.
- Preserve action names: after typing, `undoActionName` must still read `Typing`. The
  prototype kept this. If a name ever lands while a registration is held, apply it after
  forwarding.
- Expose read-only counters for tests: `heldRegistrations`, `forwardedRegistrations`,
  `droppedRegistrations`, and `characterSnapshots`.
- The doc comment states the rule and why (SwiftUI's binding commits register undo for
  attribute-only paints). It also notes that a no-character-change step can never be a
  user edit in this plain-text editor.

The filter applies to every `NSTextStorage` registration on the capture panel window
(the capture editor plus any field editors), not only to the cached editor view. The
rule is true for all of them, and it stays correct if SwiftUI rebuilds the `TextEditor`.
The event-note editor (`GcalNoteNSTextView`) keeps its own `noteUndoManager` and is
unaffected.

A prototype of exactly this design ran on the Mac against a real SwiftUI `TextEditor`.
⌃U then ⌘Z restored `- foo` in one press, a second ⌘Z removed the typing, and two redos
re-applied both edits, with a repaint after every step. A programmatic
character-changing binding write stayed undoable. Typing `- foo` produced one held
registration (NSTextView coalesces typing), so it took one snapshot.

### 2. Install it on the panel window

In `CapturePanelController.swift`, have the private `CapturePanelWindow: NSPanel`
override `undoManager` and return one `CaptureDraftUndoManager` it owns. This covers the
product path and every test that obtains its panel from
`CapturePanelController.makePanelIfNeeded()`. Do not change `groupsByEvent`,
`levelsOfUndo`, `closeUndoGroupForNextEdit`, `breakUndoCoalescing` use, or any existing
native-rewrite undo grouping.

### 3. Tests (`Tests/BobMacCaptureTests/`)

**`CaptureDraftUndoManagerTests.swift`** (unit tests: a plain `NSTextView` in a window
whose `undoManager` is a `CaptureDraftUndoManager`, or the panel from
`makePanelIfNeeded()`):

- A SwiftUI-shaped attribute-only commit is dropped:
  `shouldChangeText(in: replacementString:)` with identical characters, then
  `textStorage.replaceCharacters` with an attributed copy carrying new attributes, then
  `didChangeText()`. `canUndo`, the undo name, and the counters show it dropped.
- A character edit (`insertText`) is recorded. `undo()` restores the text and `redo()`
  re-applies it.
- After `undo()`, a dropped no-op commit leaves `canRedo == true` and `redo()` still
  works, so a repaint no longer clears redo.
- `removeAllActions()` drops a held registration. Registrations while undoing or redoing
  pass through.
- Counter guard for the latency decision: typing 20 characters in one coalesced run
  takes exactly one `characterSnapshots`, not one per keystroke.

**`CaptureUndoHostedTests.swift`** (the regression test for the recording, on the real
SwiftUI path):

- Build `CapturePanelController(model:)` with a model whose `BobProcessClient` points at
  `Tests/Fixtures/fake-bob`, as `CaptureTypeExpansionHostedTests.makeHostedEditor` does,
  so no real `bob` spawns.
- Call `makePanelIfNeeded()` and order the panel front. Find the editable capture
  `NSTextView` inside the hosted `CapturePanelView`; exclude the event-note editor by
  `gcalNoteEditorAccessibilityIdentifier`. Assert
  `textView.undoManager is CaptureDraftUndoManager`.
- Replay the recording:
  1. Seed the first line.
  2. Type `- foo` through the text view.
  3. Paint via `model.editor.transformAttributes`, or let the fake-bob parse paint, and
     settle the run loop until the paint is in the text storage.
  4. Press ⌃U through
     `CapturePanelController.deleteToBeginningOfLineInEditableTextView`.
  5. Paint again and settle.
  6. Send `undo:` down the responder chain
     (`NSApp.sendAction(Selector(("undo:")), to: nil, from: nil)` with the panel key, or
     `textView.undoManager?.undo()`).
- Assertions:
  - One undo restores `- foo`, and `model.plainDraft` mirrors it.
  - Repaint; a second undo removes the typing.
  - Two redos re-apply both edits, with a repaint between steps.
- Settle every step with polling `waitUntil` / `settle` helpers. Never use untimed waits
  (AGENTS.md: a Test step that dies at the watchdog is a hang).

All existing hosted undo suites now run under the new manager, because they use
`makePanelIfNeeded()`. That makes them regression coverage for type-lead groups, drawer
newline undo, alias tips, the separator toggle, relation flips, lists, and similar. They
must stay green unchanged. If one fails, fix the manager, not the test, unless the test
asserted a no-character-change undo step.

### 4. Docs

In `docs/capture-panel.md` § Editor, add one bullet:

- ⌘Z and ⇧⌘Z undo and redo text edits only.
- Highlight repaints (parse spans, caret tints, picker washes, route concealment) never
  add an undo step.
- The panel's undo manager drops any editor undo step whose edit leaves the draft's
  characters unchanged.

Run `just docs-check`.

## Lane cost (`decisions:capture-keystrokes-have-latency-budgets`)

- **Lane:** the Mac editor keystroke→paint path (`keystroke-to-paint` signpost) and the
  paint commits on it. No bob lane, subprocess, cache, or vault read changes, so the
  bob-cli `scripts/dev/bench_capture` numbers are unaffected by construction.
- **Added work:**
  - one draft-length character snapshot and compare per undo registration (once per
    coalesced typing run, per native rewrite, and per SwiftUI commit);
  - one identity check per text-storage `didProcessEditing` notification.
  - Nothing scales with the vault or with keystrokes inside a typing run; the counter
    guard test above pins that.
- **Measurement:** take `Scripts/capture-perf-report keystroke-to-paint` before and
  after from an in-app session if one is available, and report both. Otherwise state in
  the final report that the in-app measurement is owed, as the decision already records
  for in-app spans.

## Verification (bob-mac-capture `AGENTS.md`)

1. Run `just portable-check`. Use athena if the local host lacks `swift`.
2. **Typecheck on the Mac (best effort).** Rsync a scratch copy to the Mac without
   `.build`/`.git`, then run `Scripts/bundle.sh` and `just typecheck-tests`, then delete
   the copy. Never use Bryan's checkout or `just install` there. If the Mac is offline,
   say so: the macOS targets are then unverified.
3. **Run the new tests on the Mac (optional, best effort).** Command Line Tools ship no
   XCTest. A throwaway `swiftc` harness under `/tmp` that hosts a SwiftUI `TextEditor`
   in an `NSWindow` can confirm the manager end to end. Delete it afterwards.
4. Format only changed lines (`.swift-format`: 4 spaces, 100 columns).
5. Run `Scripts/macos-ci-check` before landing. After the push, watch the exact-SHA
   macOS GitHub Actions run to green with `/sase_monitor`. Do not report done while the
   macOS Build or Test is red or unverified.

## Out of scope

- `^fix-highlighting-text` (⇧← text selection) and `^fix-j-k-in-prop-editor`: different
  bugs.
- Replacing SwiftUI's `TextEditor` with an app-owned `NSTextView`, or moving highlight
  paint to TextKit rendering attributes. The paint sets `font` and
  `inlinePresentationIntent`, which rendering attributes cannot carry, and either change
  is a large refactor.

Rejected alternatives:

- `disableUndoRegistration()` around `transformAttributes`: SwiftUI commits later, in
  its own run-loop observer, so the guard never covers the commit (verified).
- Skipping no-op groups at `undo()` time: every repaint registration would still clear
  the redo stack.
- Filtering by undo object class: SwiftUI paints register the same
  `NSUndoReplaceCharacters` class as real edits.
