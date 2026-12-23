---
tier: tale
title: Give Control-F back to the caret and open Go To over a draft with Control-Shift-F
goal:
  Control-F moves the caret in a non-empty capture draft, opens Go To only from an empty
  one, and Control-Shift-F opens Go To over any draft.
size: small
decisions:
  memory_capture_panel:
    ask: Correct the Capture Panel glossary strand so it names the new Go To keys?
    memory:
      - glossary:capture-panel
    default: true
    corrects: Go To (`/` tasks, `//` notes)
    answer: true
proposed_by: bbugyi200.apollo.bob-cli-14h--review
proposed_with: codex/gpt-6.3-astra
bead: bob-cli-14h
decided_by: reviewer
decided_via: tui
create_time: 2026-12-23 09:27:26
status: wip
---

- **BEAD:**
  [bob-cli-14h](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-14h/README.md)

# Give Control-F back to the caret and open Go To over a draft with Control-Shift-F

Task bead: `bob-cli-14h`. All code and most docs are in the linked `bob-mac-capture`
repository. Open it with `/sase_repo` and follow its `AGENTS.md`.

## What Bryan gets

| Where the key is pressed                       | Control-F                            | Control-Shift-F                  |
| ---------------------------------------------- | ------------------------------------ | -------------------------------- |
| Empty draft                                    | Opens Go To · Tasks (as today)       | Opens Go To · Tasks              |
| Non-empty draft                                | **Moves the caret one character**    | **Opens Go To · Tasks**          |
| Non-empty draft, completion list open          | **Moves the caret one character**    | **Closes the list, opens Go To** |
| Focused similar row                            | **Unfocuses it and moves the caret** | **Opens Go To**                  |
| Go To card open                                | Switches Tasks ⇄ Notes (as today)    | Switches Tasks ⇄ Notes           |
| Other pickers, cards, prompts, IME composition | Unchanged                            | Unchanged                        |

Holding Control-F over a draft keeps moving the caret. A key repeat that would open or
switch Go To is still consumed.

## Why it broke

Mac commit `1171adc6` (epic `bob-cli-12c.1`) maps exact Control-F to `.openOrSwitchGoto`
for every draft. Its plan accepted losing the caret move. The router runs that check
before anything can fall through to AppKit, whose own key binding is `moveForward:`.

## Design

1. **Return the key to AppKit; do not reimplement the move.** Over a non-empty draft the
   router returns `nil` for Control-F, as it does for Right Arrow. That keeps selection
   collapse, emoji and key repeat native, and the existing caret-change handling runs.
2. **"Empty" means no characters.** A draft of only spaces or newlines has places for
   the caret to go, so Control-F moves there. Do not reuse `draftIsBlank`: it trims
   whitespace.
3. **Judge emptiness on the live text view.** SwiftUI can deliver the last keystroke
   after the next key-down, so `model.plainDraft` may still be empty right after the
   first letter is typed, or still full right after the last one is deleted.
4. **Control-Shift-F is today's Control-F, everywhere today's works.** It opens from any
   draft, including an empty one, and also switches scopes in the open card. One chord
   that always works needs no exceptions. It replaces AppKit's native
   extend-selection-right on that chord; Shift-Right still does that.
5. **The app only routes a key.** Bob, the capture grammar and the Go To session do not
   change (`decisions:mac-capture-is-a-thin-client`).
6. **Lane cost** (`decisions:capture-keystrokes-have-latency-budgets`). Control-F over a
   draft uses the existing selection-change path and starts no Go To fetch.
   Control-Shift-F inherits the old Control-F cost on `completion-goto` and the
   background Notes refresh. On the same Mac with the same draft and warm pools, compare
   p95 for opening Tasks (old Control-F vs new Control-Shift-F) and for moving the caret
   (old Right Arrow vs new Control-F). Report the before/after cost in the commit
   message and flag any unavailable measurements.

No existing decision fixes the Go To keys. The Go To session rules from `bob-cli-12c.1`
all stay: it never edits, sends or submits the draft, and Escape restores the selection.

## Code

**`Sources/BobMacCapture/CaptureKeyCommandRouter.swift`**

- Add `draftIsEmpty = false` to `CaptureKeyRoutingContext`, with a comment that it means
  no characters at all, unlike `draftIsBlank`.
- Make `isGotoChord` accept exact Control-Shift-F always, and exact Control-F only when
  the caller says it counts. Share the exact Control-F check with the controller. Ignore
  Caps Lock and reject any other added modifier.
- In the editor branch, Control-F counts only when `context.draftIsEmpty`. Leave the
  check where it is, ahead of the similar-row branch, so Control-Shift-F works from a
  focused row. Control-F over a draft then falls through to the existing `nil` returns.
- In `pickerCommand`, both chords count for the two Go To sources. Every other picker
  keeps both chords native.
- Update the comments on `openOrSwitchGoto` and `isGotoChord`.

**`Sources/BobMacCapture/CapturePanelController.swift`**

- Pass `draftIsEmpty` in the main `routeCaptureKeyDown` context. Only check
  `(liveDraftEditor?.string ?? model.plainDraft).isEmpty` for exact Control-F (ignoring
  Caps Lock) with no picker open. This avoids looking up the draft editor when typing a
  plain `f` or switching scopes.
- Update the comment on `openOrSwitchGoto()`. The body does not change.

**On-screen text in `Sources/CaptureCore/CapturePickerPresentation.swift`**

Every new session starts in Tasks, including a retry after closing Go To. Escape clears
a non-empty filter first, so tell the user to close the card before retrying.

| Text                                                                                                 | Change                                                                                                                      |
| ---------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| `CapturePickerNeed` status for `.taskGoto` and `.noteGoto` (a leading `/` or `//` with an older bob) | `Press ⌃⇧F to search tasks` / `Press ⌃⇧F then ⌃F to search notes`                                                           |
| `gotoUnavailable` message                                                                            | `…press Escape until Go To closes, then Control-Shift-F to try again.` For Notes, add `Press Control-F to switch to notes.` |
| `gotoUnsupported` message                                                                            | `This bob is too old for Go To search. Your draft is safe.`                                                                 |
| `chipHelp` for Tasks / Notes                                                                         | `(Control-Shift-F)` / `(Control-Shift-F then Control-F)`                                                                    |

Keep the card's `⌃F` capsule, its `⌃F Notes` / `⌃F Tasks` hints and its accessibility
hints: Control-F still switches scopes there. Correct code comments that say Control-F
opens Go To from any draft.

## Tests

**Router** (`CaptureNoteGotoPanelTests`, `CaptureTaskGotoPanelTests`)

- Control-F opens only with `draftIsEmpty`, and switches in both Go To cards. It returns
  `nil` over a draft, with a completion list and from a focused similar row, on both a
  first press and a repeat.
- Control-Shift-F opens in all of those contexts and switches in both cards; its repeat
  is consumed.
- With `draftIsEmpty`, a Control-F repeat is consumed.
- For both chords: Caps Lock is ignored, adding Option or Command never matches,
  composition stays with the input method, an in-flight Go To dispatch consumes, and
  other pickers, cards and prompts never return `.openOrSwitchGoto`.

**Hosted** (`CaptureGotoHostedTests`)

- Add a `pressControlShiftF` helper and use it wherever a test opens Go To over a draft.
  Keep Control-F for scope switches and the empty draft.
- With the draft editor as first responder, route a Control-F event for
  `panel.windowNumber` and send the returned event through the panel as
  `SnippetCardHarness.press` does. The existing `HostedPanel.press` discards it. Check
  that the caret advances in `Buy milk`, advances again on repeat and stays put at the
  end. Place it immediately before `🏦` in the multi-item draft and check it crosses the
  emoji in one press (two UTF-16 units). The text stays unchanged and no card opens.
- With a similar row focused, verify Control-F clears focus and advances the caret
  without applying a row action. See `SimilarTasksActionsTests` for fixture setup.
- A whitespace-only draft gives Control-F to the caret. Use `HostedCaptureEditor` or
  skip the `latestParse` wait in `place` for blank input. `editorTextDidChange` resets
  analysis for whitespace and returns without requesting a parse.
- New: an empty draft opens with either chord.
- New, for the SwiftUI lag: with the live text view ahead of `model.plainDraft`,
  Control-F right after the first letter does not open Go To, and Control-F right after
  deleting the last letter does. Edit `HostedCaptureEditor.textView` directly without
  calling `sync()` and assert the mismatch before routing. Even `type` with
  `mirroringEachKey: false` syncs on return.

**Existing tests that open Go To over a draft** move to Control-Shift-F:
`SaseCompletionHostedTests` (the opener and `typeThenGoTo`, keeping `.ctrlF` for the
in-card switch), `SaseMachineHostedTests` (`pressControlF`) and the `go to` case in
`CaptureClipExpansionHostedTests`. Update the status strings in
`NoteGotoPickerPresentationTests`, `TaskGotoPickerPresentationTests` and
`CaptureTaskGotoPanelTests`. Check the retry text for each scope too.

## Docs (`bob-mac-capture/docs`)

- `keyboard.md`: split the Ctrl-F row into a Ctrl-F and a Ctrl-Shift-F row; name both
  chords in the Go To Picker table; in "Going to a task from any app", say Control-F
  works when no draft is retained and Control-Shift-F always works. Keep the
  `going-to-a-task-from-any-app` anchor.
- `settings.md` (the `Command-\` row), `capture-panel.md`, `go-to-notes.md`,
  `task-pickers.md`, `pickers.md`, `protocol.md`, `diagnostics.md` and `typing-tips.md`:
  correct each sentence that says Control-F opens Go To over a draft. Leave sentences
  about switching scopes. `develop/ci.md` names a past commit; leave it.

## Overlap with the open Control-F epic

Phase `bob-cli-12c.1.3` is still in progress. It edits alias tests, `keyboard.md`,
`capture-panel.md`, `typing-tips.md`, bob-cli docs and the same glossary strand. Neither
task blocks the other.

- Start from the latest `origin/master` in both repositories and rebase before landing.
- Before landing, search both repositories for `Control-F`, `Ctrl-F` and `⌃F`, and fix
  any new sentence that says Control-F opens Go To over a draft.
- If that phase is still open when this lands, add a note to its bead naming the two
  keys, so its docs and glossary text match.

## Memory

The strand still says `/` and `//` open Go To, which the app dropped this morning. The
open epic phase is approved to replace that with "Ctrl-F over the retained draft", which
this work makes false.

> [!decision] memory_capture_panel Use `/sase_memory_write`. In
> `sase/memory/glossary/capture-panel.md`, correct only the Go To clause: Control-F
> opens it on an empty draft, Control-Shift-F over any draft, and pressing again
> switches between tasks and notes. If `bob-cli-12c.1.3` already reworded the clause,
> correct its wording instead. Then run `sase memory init`.

## Checks and landing

1. These do not depend on each other, so run them at the same time:
   `just portable-check` (on athena if the host has no Swift), the scratch `bundle.sh`
   and `just typecheck-tests` on the Mac as `AGENTS.md` describes, and `just docs-check`
   in the Mac repo with `BOB_CLI_DIR` set to the bob-cli checkout so the gate checks
   both working trees. If the Mac is offline, say so in the final report.
2. Run `Scripts/macos-ci-check` through `/sase_monitor` before landing.
3. Land as `fix(capture)!:`, matching the `!` on the commit that took the key.
4. Run `Scripts/macos-ci-check --landed` through `/sase_monitor` after the push. Do not
   close the bead before it passes.
5. Record the return, then close the bead:

```bash
sase bead return bob-cli-14h -o done -s '<one line>' -v '<how Bryan checks it>' -e <Mac commit SHA>
sase bead close bob-cli-14h --note '<what you verified>'
```

**Bryan's check, after installing the new app:** type `Buy milk`, move to the start and
hold Control-F: the caret walks right and no card opens. Press Control-Shift-F: Go To ·
Tasks opens; Control-F switches to Notes and back; Escape returns the draft and caret.
Clear the draft and press Control-F: Go To · Tasks opens.

## Out of scope

Control-F in Bob Refs, Obsidian and the other capture pickers, and any change to Go To
rows, ranking or `bob capture-complete --goto`.
