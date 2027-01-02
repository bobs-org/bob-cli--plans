---
tier: tale
title: Delete a recent template with Ctrl-D in the capture panel
goal:
  On the capture panel's Control-T shelf, Ctrl-D pressed twice deletes the selected
  recent template, the footer shows that key legibly, and the old Backspace key no
  longer deletes anything.
size: small
proposed_by: bbugyi200.athena.bob-cli-1c0--review
proposed_with: codex/gpt-6.3-astra
bead: bob-cli-1c0
create_time: 2027-01-01 19:54:56
status: wip
---

- **BEAD:**
  [bob-cli-1c0](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-1c0/README.md)

# Plan: Delete a recent template with Ctrl-D in the capture panel

## Why it doesn't work today

`@` was never bound to delete. The shelf uses Backspace twice, and its tiny `⌫` looks
like `@`. In Bryan's recording, row 3 is selected and the keystrokes show `⇧@`. The
shelf consumes that character without acting. The Backspace binding also accepts
repeats, so a hold can count as both presses.

`bob capture-templates delete <id> --format json` worked in a scratch store. Existing
tests check routing and model deletion separately, including rollback. We haven't
verified Backspace on a Mac. Add a test from panel key events through to `fake-bob`.

## What Bryan will see

Selecting a recent template shows the delete key next to Use.

```text
 ↩ use   ⌃D delete   ⌃S stash   esc close                     7 of 36 recent
```

After the first Ctrl-D, the row turns red and shows `Delete?`, as it does now. The
footer shows two keycaps, with `⌃D` in the same red as the stash's `Shift-D`.

```text
 ⌃D again to delete   esc keep                                7 of 36 recent
```

| Key on the shelf           | Result                                                                                        |
| -------------------------- | --------------------------------------------------------------------------------------------- |
| Ctrl-D                     | Arms the selected recent template. The status line says `Press ⌃D again to delete template 3` |
| Ctrl-D again               | Deletes the same template by ID. Selects a neighbour or closes an empty shelf                 |
| Hold either press          | Repeats have no effect, even after the shelf closes                                           |
| Esc or Ctrl-[ while armed  | Cancels with `Template kept` and leaves the shelf open. A second press closes it              |
| Backspace or `@`           | Cancels a pending delete. Otherwise does nothing. The draft stays untouched                   |
| Ctrl-D on a named template | Deletes nothing and says the template lives in Bob's config, as now                           |

Keep two presses because deletion has no undo. Navigation, using a template and
switching to the stash still do their usual jobs and cancel the pending delete.

## Changes

Only `bob-mac-capture` changes, including its mounted docs. Open it with `/sase_repo`
and read its `AGENTS.md` view first. Bob still owns storage
(`decisions:mac-capture-is-a-thin-client`). Before and after, arming and canceling are
local. Confirmation makes one `template-delete` call plus the usual refresh. No live
typing lane changes (`decisions:capture-keystrokes-have-latency-budgets`).

### Keys

In `CaptureKeyCommandRouter.templateShelfCommand`, use `isControlD` for exact Ctrl-D
with or without Caps Lock. Return `.armOrConfirmTemplateDelete` for a fresh press and
`.consumeKey` for `context.keyIsRepeat || event.isARepeat`. Consume Backspace (key
code 51) with any modifiers. Today Ctrl-D and modified Backspace can reach the editor
behind the shelf. Keep other Ctrl-D bindings unchanged.

In `CapturePanelController`, set `heldKeyToSwallow` on **both** presses before dispatch.
That stops repeats before `.consumeKey` can disarm the row or AppKit can delete forward
after the last row goes away.

### Feedback

In `CapturePanelModel`, show `Press ⌃D again to delete template N`. Have
`disarmTemplateDeleteIfNeeded()` announce `Template kept` only on cancellation. Use it
in `escapeTemplateShelf()` and `dismissTemplateShelf()` too. Keep Esc and Ctrl-[ on the
same path (`decisions:q-and-ctrl-bracket-mirror-esc`). Preserve the stash's own notices
and the existing confirmation and rollback paths.

In `clampTemplateSelection`, a refresh can remove the armed ID or change its number.
Clear or update the prompt if it still shows the old instruction. Never transfer
confirmation to the replacement row or announce `Template kept` for a vanished row.

### Footer and VoiceOver

- In `CapturePanelView.swift`, show `⌃D` only for recent templates. Use the two armed
  keycaps above. Keep the footer height and right-hand `capacityCaption` (count or
  `saving off`) in both states.
- Give `TemplateShelfHintKeycap` a destructive style with `.red` text, fill at 0.12
  (0.24 with increased contrast, like the armed row) and border at 0.35.
- Say "Control-D" in the keycap labels and `spokenStatus`. Use "Press Control-D twice"
  for the idle shelf and row hints (`CaptureSavedTemplates.swift`). When armed, the
  hints must say only one press remains. Label the two actions "Control-D again deletes
  this template" and "Escape keeps it".

### Docs

- In `docs/keyboard.md`, replace `Backspace twice` with `Ctrl-D twice` and explain that
  a hold counts once.
- In `docs/saved-templates.md`, cover both presses and cancellation. A failure restores
  the entry and shows Bob's reason. Reopen with Ctrl-T if the shelf emptied. Include the
  delete command under "Required bob commands".

## Tests

- **Router** — Replace the Backspace assertion in `BobMacCaptureTests.swift`. Check
  Ctrl-D with and without Caps Lock, both repeat flags, plain and modified Backspace,
  Shift-2 (`@`), plain `d` with a named D and Ctrl-D outside the shelf.
- **Model** — Check the visible and spoken arm messages. Only cancellation shows
  `Template kept` (Esc, navigation, closing while armed). Refresh while armed, first
  reordering and then removing the target. The next Ctrl-D must only arm its neighbour.
  Keep named-row, success and failure coverage.
- **Hosted** — Use `HostedCaptureEditor` with a mid-word caret. Refresh the shelf, wait
  for rows and open it with Ctrl-T. Build events as in `CaptureQuestionPanelTests`.
  Assert `routeKeyDown` returns nil for each shelf key and check draft and caret.
  - Arm, repeat several times and verify the same ID stays armed without a delete. Try
    Backspace and Shift-2 separately while armed. Each cancels.
  - Two fresh presses send exactly one `capture-templates delete <id> --format json`.
    Count delete lines in `record` (`calls` filters for "Fix "). Use
    `FAKE_BOB_TEMPLATES_LIST_AFTER_DELETE_FIXTURE` as in
    `CaptureTemplateShelfModelTests` and wait with a timeout for `lastRefreshedAt` to
    advance. Verify the ID stays gone.
  - Delete the only row and repeat the confirming key after the shelf closes. A fresh
    Ctrl-D must then reach the editor again.
- **VoiceOver** — Update the three row-hint assertions in
  `CaptureSavedTemplatesTests.swift` and check the armed hint asks for one more press.
- **Images** — Inspect `capture-template-shelf-armed` and
  `capture-template-shelf-slot-dots` in CI's `render-fixtures`, light and dark. Check
  legibility and stable footer placement.

## Verify and land

1. Request a worker slot before `just portable-check` and `just docs-check` on athena.
   Point `BOB_CLI_DIR` at the host checkout for the docs check.
2. Run `Scripts/macos-ci-check` through `/sase_monitor`. Linux can't compile the app
   target. Require a green macOS Build and full CI pass before landing.
3. Commit as `fix(capture): delete recent templates with Control-D`. After the push, run
   `Scripts/macos-ci-check --landed` through `/sase_monitor` and require it to pass.
4. Record the return, then close the bead. To verify in the updated app, press Ctrl-T,
   select a recent template and press Ctrl-D twice. Check that it stays gone the next
   time the shelf opens.

   ```bash
   sase bead return bob-cli-1c0 -o done -s '<summary>' -v '<how to check>' -e <commit SHA>
   sase bead close bob-cli-1c0 --note "<what you verified>"
   ```

## Out of scope

- The Similar tasks strip also shows `⌫` for "Discard mine". Keep that follow-up
  separate via `/sase_new_task`.
- The existing `Q` shortcut on long shelves conflicts with the Esc alias rule. Resolving
  that would change row shortcuts independently of Ctrl-D.
- The stash's `Shift-D` Delete All and the named templates' letters don't change.
