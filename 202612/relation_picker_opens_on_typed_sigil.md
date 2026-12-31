---
tier: tale
title: Open the ~ picker only when ~ is typed
goal:
  Typing beside an existing ~, ~~, & or * link never opens its picker; typing the sigil
  or its alias still does.
size: small
proposed_by: bbugyi200.apollo.bob-cli-1b9
proposed_with: claude/opus
bead: bob-cli-1b9
create_time: 2026-12-30 20:28:08
status: wip
---

- **BEAD:**
  [bob-cli-1b9](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-1b9/README.md)

# Open the `~` picker only when `~` is typed

## Problem

In the capture panel, the Links To picker opens while Bryan types ordinary words. It
should open only when he types `~`, or `=` where `=` stands for `~`.

It happens whenever an edit leaves the caret touching a `~` link that is already in the
draft:

- **Typing in front of a link.** With `~tasks:foo` in the draft and the caret before it,
  typing `Fix the bug ` opens the picker three times, once per space. Escape does not
  help: the next word moves the link, so the app treats it as a new one.
- **Backspace after a link.** Accepting a task leaves a space after the link. Deleting
  that space opens the picker again.
- **Editing inside a link.** Any key typed inside `~tasks:foo` opens it.

Cause: `bob capture-complete` correctly reports `relation_to` for a caret anywhere on
the link, both edges included (checked against the installed `bob`).
`CapturePanelModel.handleDependencyCompletion` then opens the picker on every edit. The
`:` / `^` pickers and `((` had the same problem and now also require that the edit wrote
the trigger (`ca1b19ab`, `902f0bec`, `031f100f` in `bob-mac-capture`). `~` never got
that check. `~~`, `&` and `*` share the handler and have the same bug.

## Outcome

For `~`, `~~`, `&` and `*`:

| Edit                                                                              | Result                                              |
| --------------------------------------------------------------------------------- | --------------------------------------------------- |
| Types the sigil, or an alias for it (`=`, `.`, `;`)                               | Picker opens, as today                              |
| Types the sigil and more before Bob answers (`~ta`), or pastes an unfinished link | Picker opens with that text in the filter, as today |
| Leaves the caret just before the sigil                                            | Nothing: no picker and no reopen chip               |
| Backspaces to the end of a link, or edits inside it                               | Reopen chip only; Tab opens the picker              |
| Pastes a finished link to an open task                                            | Reopen chip only                                    |

No chip appears just before the sigil because the chip takes Tab, Down and Ctrl-N. It
would flicker once per word, and Down would open the picker instead of moving the caret.

## Changes

All code is in the linked repo `bob-mac-capture`. Open it with `/sase_repo` and read its
`AGENTS.md` first. bob-cli does not change.

1. **`Sources/CaptureCore/CaptureEditWrite.swift`**: add
   `captureEditWroteSigil(_ written: CaptureRange?, at start: Int, byteCount: Int) -> Bool`.
   It is true when the written window overlaps `start ..< start + byteCount`, and false
   for nil. Any overlap counts, because typing the second `~` of `~~` writes only one of
   the two bytes.
2. **`CapturePanelModel.handleDependencyCompletion`**: take the `writtenRange` that
   `handleCompletionResponse` already has. Open the picker only when auto-open is not
   suppressed for this token and one of these holds:
   - `openedBySigilAlias` or `openedByRelationFlipAlias`, exactly as today. `~~=` → `~`
     only deletes a byte, so it needs the second one.
   - The trigger is `.edit`, the edit wrote the sigil, and the token's text is not
     already the `replacement` of one of Bob's candidates. Check the candidates last, so
     the scan runs only when the picker is about to open.

   Otherwise, if the caret is at or before `replacement.start`, call
   `clearPickerInterruption(trigger:)` and show nothing. This covers caret-only moves
   too. In every other case show the reopen chip, as today.

3. **Comments**: update the doc comment on `handleDependencyCompletion`, which says it
   opens on any `.edit`.
4. **Docs**: in `docs/relationship-pickers.md`, state the rule once under Relation
   Picker, in the words `docs/task-pickers.md` uses for Block ID, and point to it from
   Dependency and Blocks. The existing "Auto-open is never suppressed" is about flipping
   direction; reword it so the two do not contradict each other.

## Leave these as they are

- **The relation label card.** It belongs to `|` and opens only with the caret in the
  label, so typing in front of a link never reaches it.
- **`!`, `+`, whole-item `:` and `- ^`.** They have their own handlers and were not
  reported.
- **Flipping direction in an open picker.** It returns before this handler runs.
- **A pasted link to a closed task** still opens the picker. The app asks Bob for open
  tasks first, so a closed target is not among the candidates. `:` and `^` use the same
  exact-match rule.

## Tests

`Tests/CaptureCoreTests/CaptureEditWriteTests.swift`, for the new helper: a typed `~`;
the second `~` of `~~`; a burst `~ta`; a space typed just before the sigil (false); a
deletion (false); text typed after the sigil (false).

`Tests/BobMacCaptureTests`, using `HostedCaptureEditor` over `fake-bob`. Add the draft
and caret replies `fake-bob` lacks, taken from real `bob` output like its neighbours.
`|` is the caret:

- `Fix|~tasks:target`, type a space, then `the `: no picker and no chip after each
  space. Repeat with `~~`, `&` and `*`.
- `New task ~tasks:target |`, Backspace: a chip and no picker. Tab then opens the
  picker.
- A key typed inside the target: a chip and no picker.
- A finished link to an open task, pasted: a chip and no picker.
- Still opens: `~` typed, the second `~` typed with no picker open, and a `~ta` burst
  with `ta` in the filter. Existing tests cover `=`, `~=`, `~~=`, `.` and `;`; they must
  pass unchanged.

For each "no picker" case, wait until `analysisBaselineForTesting` equals the new draft,
and check that `fake-bob` was asked and gave the relation or dependency context.
Otherwise the test passes without testing anything. Confirm that these tests fail when
the new condition is removed. Every wait needs a timeout, as that repo's `AGENTS.md`
asks.

## Verification

Follow that repo's `AGENTS.md`. The first three do not depend on each other, so run them
at the same time:

- `just portable-check` on athena, which has Swift 6.0.3.
- A scratch-copy build and `just typecheck-tests` on the Mac (`hypnos`, reachable while
  planning).
- `just docs-check`.

Then run `Scripts/macos-ci-check` before landing and `Scripts/macos-ci-check --landed`
after the push, both through `/sase_monitor`. The panel tests run only there.

The approved plan for `bob-cli-1b7` (`plan:202612/picker_filter_keeps_typed_text.md`)
edits other parts of `CapturePanelModel.swift` and the docs. Neither plan needs the
other; rebase if it lands first.

## Governing decisions

- `decisions:mac-capture-is-a-thin-client`: Bob still decides where a link is and what
  can replace it. The app only checks whether the edit wrote bytes in Bob's range.
- `decisions:capture-keystrokes-have-latency-budgets`: the lane is picker first open. No
  `bob` call is added or changed, so `bench_capture` has nothing to compare. Each edit
  adds one range comparison, and an opening adds one scan of the candidates already in
  memory.
- `decisions:relation-equals-alias-and-flips`: `=`, both flips, fast `==`, and the Space
  and Escape restores keep working as recorded.
- `decisions:task-pickers-toggle-closed-with-cmd-x`: picker scope does not change.

## Finish the bead

After the change is landed and `--landed` is green, record the return on `bob-cli-1b9`
with the commit SHA as evidence, then close it:

```bash
sase bead return bob-cli-1b9 -o done -s '<one line>' -v '<how Bryan checks it>' -e <commit SHA>
sase bead close bob-cli-1b9 --note "<what you verified>"
```

Bryan's check, once the new app build is installed: type `~`, pick a task, move the
caret to the start of the draft, and type a title. The picker stays closed. Then type a
space and `~` at the end of a draft, and again with `=`. The picker opens both times.
