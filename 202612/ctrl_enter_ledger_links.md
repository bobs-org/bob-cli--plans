---
tier: tale
title: Ctrl+Enter takes a closed task's link out of today's plan
goal:
  Closing a task with Ctrl+Enter leaves no live link to it under today's open Pomodoro
  placeholders.
size: medium
decisions:
  link_destination:
    ask:
      Where should a placeholder's task link go when an open timed session can take it?
    choices:
      join_session:
        Move it to the open session and strike it, as Mac Capture and reconcile do
      remove: Drop the planned link and keep its notes under plain task text
    default: join_session
    why:
      Joining the session matches the accepted Took decision and the 18:47 capture
      replay
    answer: join_session
proposed_by: bbugyi200.athena.1pk--review
proposed_with: codex/gpt-6.3-astra
decided_by: reviewer
decided_via: telegram
create_time: 2026-12-21 19:06:45
status: wip
---

# Ctrl+Enter takes a closed task's link out of today's plan

## Goal

Fix `^fix-ctrl-enter` in `~/bob/bob.md`: "Fix `<ctrl+enter>` keymap so corresponding
task links are always removed from daily files!"

After `Ctrl+Enter` closes a task, no live link to it stays under one of today's open
`()` placeholders. This holds whether the key was pressed on the task's own line or on
its link, and whether today's note is open or not.

## What happened

The vault history around the screenshot shows the failure:

- At 18:47 on 2026-12-21, `^fix-false-positive` was closed on its line in `sase.md`.
- `2026/20261221.md` did not change. `[[sase#^fix-false-positive]]` stayed live under
  `- [ ] () — FIX`.
- `- [ ] (**1810-1835** [t:: 25m]) — READ` was still open, 12 minutes overdue.

Two facts in `task-status-cycler` combine to cause it:

1. **The Took card steps aside.** `checkTookEligibility` returns `running_session` when
   any timed row is open, even an overdue one. `duplicate_link`, `recurring`, mobile and
   an unavailable `bob` bypass the card too. This is intended.
2. **The fallback only handles embeds.** `finalizeClosedTasks` calls
   `retireClosedTaskReferencesNow`, which scans for `![[`. Today's planned links are
   plain `[[…]]`. Only the selected link gets a separate strike.

Both were reproduced:

| Gesture, with a timed row open  | Ledger today                            | What bob writes for the same close     |
| ------------------------------- | --------------------------------------- | -------------------------------------- |
| `Ctrl+Enter` on the task's line | Unchanged                               | Struck and moved into the open session |
| `Ctrl+Enter` on the link        | Struck, but still under the placeholder | Struck and moved into the open session |

The right column is the result of replaying the 18:47 close with
`bob capture '!sase:fix-false-positive'` in a throwaway vault copy. A
`bob task reconcile` dry run plans the same move.

## Approach

Apply bob's existing retirement rules to today's ledger inside the `Ctrl+Enter` gesture,
in the plugin. Reconcile stays the authority for later repairs.

`docs/task-status-hooks.md` already describes this pattern for cancelled tasks ("the
immediate prune is the gesture's feedback"), and `decisions:task-status-is-derived`
allows keymaps to apply the hooks' rules at once.

Do not spawn `bob` for this step. `bob capture '!note:id'` does nothing on a task that
is already Done, and it would _close_ the task if the file on disk still showed it open.
A plugin-side pass also works on mobile, without a `bob` binary, and on unsaved buffers.

Governing decisions:

- `decisions:closing-a-planned-task-asks-how-long-it-took`: with a timed row open, no
  card opens and the link joins the running session. Obsidian does not do this yet.
- `decisions:took-record-carries-only-closed-task-links`: an accepted Took identity
  belongs to `bob capture -T` alone.
- `decisions:consumption-keeps-notes-and-recorded-time`: match by resolved path and
  block ID, keep child notes, and remove only entries this operation emptied.
- `decisions:open-pomodoro-names-follow-task-links`: writers agree the entries they
  touch.
- `decisions:unblocked-tasks-are-offered`: picked successors land in the closed task's
  slot before that slot can be emptied.
- `decisions:successor-jump-parks-the-walk` requires all writes to finish before
  landing.
- `decisions:bob-owns-recurring-occurrence-spawn` keeps recurring writes on `taskRecur`.

## Work in `bob-plugins`

Open the linked repo with `/sase_repo` and read its `AGENTS.md` first. Edit `src/`
fragments only, then build. `130-plugin-references.js` and `160-plugin-completion.js`
are at 999 of 1000 lines, so new code goes in new fragments registered in
`fragments.json`. Install the new mixin in `200-install-methods.js`.

### 1. Pure planner (new fragment after `080-dependencies.js`)

`planTodayTaskLinkRetirement(text, dailyPath, closed, resolveLinkPath)` returns the new
text, whether it changed, the surviving entries it touched, and enough line information
to place the cursor. It reads only the `## Pomodoros` section and skips fenced lines.

Scan the full indented blocks, including nested bullets and continuations after blanks.
Match by resolved path and block ID, including same-note links. Retire only matches on
list lines under **open** entries, struck or not. Skip managed dependency, moved and
relation lines. Leave cancelled entries and existing completed history alone. A
completed destination can receive new bullets.

**Destination**, mirroring `plan_structural_changes_with_override` in bob-cli's
`src/native/task_status_hooks/structure.rs`:

1. The first open timed entry with a direct, unfenced list child (even plain prose).
2. Otherwise, the last completed entry with such a child.
3. Otherwise none.

**Per bullet:**

| Bullet                                                          | Result                                                                                  |
| --------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| Already in the destination, or no destination                   | Strike in place                                                                         |
| Dedicated link, destination already links the task, no children | Delete the bullet                                                                       |
| Dedicated link otherwise                                        | Move the whole block to the end of the destination, reindented to its child indentation |
| Prose or several links on the line                              | Strike only the closed link, in place                                                   |

- Use `getPomodoroWorkLogTaskLinkTarget` for dedicated bullets, including a trailing
  `#`. Check for duplicates against all resolved links in the **original** destination,
  including strikes and mentions. Two copies moving there together both move.
- Drop `!` on retirement. Open entries and mentions get no `🍅`. In a completed
  destination, give a dedicated plain link one `🍅` if it was live or already marked.
  Embeds and unmarked strikes stay unmarked.
- Apply token edits before moving blocks in file order. Move a nested block only once
  when its parent also moves. Delete an entry's whole block only if this pass removed
  its last direct list child.
- Preserve CRLF, aliases, and a missing final newline.

The prose row is deliberately narrower than bob, which may move such a line. Reconcile
handles that rare case later.

> [!decision] link_destination = remove When the destination is an open timed session,
> delete a dedicated placeholder bullet instead of moving it. If it has children,
> replace the link with the task's clean text and keep them. Links inside the open timed
> session still strike in place. Test and document this difference from bob. It
> contradicts one sentence of `decisions:closing-a-planned-task-asks-how-long-it-took`,
> so file a `memory` task bead with `/sase_new_task`; do not edit the record.

### 2. Applying it (new fragment beside `164b-…-took-lifecycle.js`)

`retireTodayTaskLinksNow(closed, context)` follows `pruneClosedSnoozedRowsNow` in
`163-plugin-snoozed-completion.js`. Pin `todayDailyPath` for the gesture. Prefer the
live editor, otherwise use `vault.process`. Stop on a day change or divergent panes.

- Exclude the accepted Took identity via `closedTaskRetirementIdentities` with the daily
  path. Leave its dedicated bullet and notes together for `-T`.
- Check for a unique Done task by path and block ID in the live buffer or a fresh
  `vault.read`. Skip missing, ambiguous or reopened tasks. No completion date is
  required.
- Call ledger-tools `themes.agreeLedgerEntries` on surviving touched **open** entries
  using their 1-based lines after moves and deletions, as in
  `161-pomodoro-cleanup-agreement.js`. Keep the planned text if unavailable or it fails.
- **Write once.** Recheck Done after async name agreement. Verify the editor's path and
  exact text immediately before writing. Inside the synchronous `vault.process`
  callback, verify the file still has no editor and matches the planned input. Check
  same-note tasks against that input. On mismatch, leave the text untouched and retry
  once from fresh inputs, including task checks and name agreement. Stop on a second
  mismatch.
- Use one guarded editor transaction limited to the ledger, with a single `replaceRange`
  fallback. `applyTaskSettleToEditor` can also change unrelated scheduled tasks. Only
  join undo history if the gesture made the immediately preceding edit in that editor.
- If the cursor's bullet moved or disappeared, prefer the next surviving sibling link,
  then the previous one, then the section heading. A second press on a Pomodoro row or
  plain child can close the session. Otherwise keep the cursor on its line's text.
- Never throw. On failure, log to the console and leave the rest to reconcile. Success
  shows no notice.

### 3. Wiring

Run the pass once **inside** `finalizeClosedTasks` in `130`, after successor picks,
Snoozed cleanup and embed retirement, before notices and `landSuccessorJump`. It already
holds the reference queue, so call the helper directly. Waiting for
`finishCtrlEnterTaskGesture` is too late for an ordinary task-line jump.

- Opt in only from Ctrl+Enter. Pass a flag through `addTookFinalizationContext` in
  `164b` before its accepted-choice guard, through `cyclerFinalizeRecurringClose` in
  `181` for Ctrl+Enter, and through `finalizeTaskLinkCloseForJump` in `161`. Use the
  actual closed set, including transcluded targets and children even if the root failed.
- Closing from a dependency, relation or Snoozed row still retires the target's separate
  planned link. Keep the existing guards on the selected row itself.
- In `161`, skip `strikeActiveSelectedTaskBlockLink` for a selection covered by this
  pass, including a refused write. Reusing its old line after a move or deletion can
  strike a different occurrence. Preserve the existing strike elsewhere and the Took
  handoff. Keep Took settlement before walk continuation or the deferred jump.

### 4. Reopening

For a successful single-identity write, remember the exact `## Pomodoros` section before
and after that write in memory, keyed by day, daily path and task identity. Use the
successful attempt's text after successor picks and include any name changes. Discard
old receipts on day change, another close of that identity or the first reopen attempt.

On a same-day Ctrl+Enter reopen, restore only that section if it still matches exactly
and the task is now open. Run inside the reference queue before the usual unstrike and
successor cleanup. Preserve the rest of the live note, including a task reopened in the
daily note itself. If the guarded write fails, skip the restore and unstrike in place.

Keep this separate from Took receipts. Cover both gestures and the recurring reopen in
`181`. `takeBackCtrlEnterTookReceipt` alone misses recurring rows and selected daily
links without a Took snapshot (`ctrlEnterLink` can be false).

### 5. Out of scope

- `Alt+[` / `Alt+]`. They pass through Done while cycling, so moving links there would
  be wrong.
- Closing a Pomodoro, checkbox clicks, successor-card closes, and PRE/POST checklist
  rows that the review walk completes itself.
- Opening the Took card while a timed row is open. The decision defers that.
- Links in other days' notes.

These keep today's behavior, with reconcile as the cleanup.

## Shared parity fixture in `bob-cli`

The plugin now mirrors a Rust rule, so pin both to one set of cases, following the
`tests/fixtures/took/eligibility.json` convention.

- Add `tests/fixtures/ledger_retire/vectors.json`. Each case has a name, the day text,
  the closed identities, link statuses, the expected text, and an optional `rust_only`
  flag with a reason.
- Add a Rust test in `src/native/task_complete/tests/retirement_tests.rs` that runs
  every case through `retire_completed_links`.
- Copy the file byte for byte to
  `plugins/task-status-cycler/scripts/fixtures/ledger_retire/` with a README naming the
  source. Export the planner through `210-exports.js` and run every shared case against
  it before name agreement. Keep Rust expectations for intentional differences and test
  the plugin result separately.

Cases:

- the 18:47 ledger, reduced
- a link already in the open session
- the last-completed fallback, and no destination at all
- an open timed row with no children
- the same task under two placeholders moving to a third entry
- a destination already linking the task (already struck if completed), with and without
  child notes on the source
- a bullet with nested notes, a blank line and a closed child, with tabs and spaces
- a marked strike moving to an open session, and an embed moving to a completed one
- an emptied placeholder, and an already empty one that must stay
- an alias, CRLF, and no final newline
- prose with a second live link (`rust_only` where bob moves the line)

No Rust production code changes. Match `retire_completed_links` within the scope above.
Reconcile also removes duplicates across open entries before retirement. Leave that
extra pass to reconcile.

## Plugin tests

Add `scripts/test-task-status-cycler-today-links.cjs` and register it in the `test:unit`
list in `package.json`. Use the existing harness and `installTasksCloseCommand`. Pin the
local date used by `todayDailyPath` as well as the Took snapshot.

1. The reported case: close on the task line in `sase.md` with an overdue timed row
   open. Cover today's note closed, and open in another pane.
2. The same close from the link. Check the cursor and that a matching line outside the
   ledger stays untouched after the selected bullet disappears.
3. Each other bypass that can close a task: `duplicate_link`, recurring, mobile, and no
   `bob`.
4. An accepted Took identity stays with Took. A separately linked closed child still
   retires. Also cover a failed root with a successful child.
5. A picked successor keeps the placeholder. Check both gestures finish writing before a
   pinned jump or walk continuation, including a task-line close without Took.
6. Close then reopen restores the ledger. Cover a same-note task and no Took API. An
   edited ledger gets only the usual unstrike, and a stale receipt cannot replay.
7. Edit during name agreement or before `vault.process`. One retry keeps the edit. A
   second conflict or divergent panes cause no overwrite.
8. Reopen during agreement. Neither the pass nor the selected strike retires the link.
9. `Alt+]` into Done leaves the plain planned link in place.
10. Close from a managed link or Snoozed row with a separate planned link. Only the
    planned link gets the new treatment.

Update only expectations for today's links with a destination. Keep the other-day and
no-destination cases. Say which tests changed in the final report.

## Docs

- `bob-plugins` `docs/task-status-cycler.md`: under "Selecting a Task Link", say where
  the link goes after a close and when a same-day reopen returns it. Under the Took
  section, say what happens when an open timer suppresses the card. Adjust the manifest
  description, bump the patch version, and run `npm run docs:gen`.
- `bob-cli` `docs/task-status-hooks.md`, "Plugin keymap cleanup": add that a
  `Ctrl+Enter` close applies completed-link retirement to today's open entries at once,
  and reconcile remains the authority. Name the shared fixture.

No SASE memory changes: with the default choice, the recorded decision becomes true in
Obsidian as written.

## Verification

In `bob-plugins`, run `npm ci`, then `npm run build`, `npm test`, `npm run validate` and
`npm run docs:check`. In `bob-cli`, run the retirement tests, `just check` and
`just docs-check`.

Then replay the bug end to end. In a throwaway vault copy, never the live vault:

1. Write the ledger the plugin produces for the 18:47 close, with the task Done.
2. Run `bob task reconcile --dry-run` with `BOB_DIR` and `BOB_DAY_FILE` pointing into
   that copy and `BOB_NOW=2026-12-21T18:47:00`.
3. Confirm it plans no strike, move or removal for `^fix-false-positive`.

Finally run `bob plugins sync` from `bob-plugins`. If it refuses, follow that repo's
`AGENTS.md` and never pass `-F`. The sync updates only the vault on the machine it runs
on, so tell Bryan that the MacBook needs its own sync and an Obsidian reload before the
fix shows there.

Leave the `^fix-ctrl-enter` task open for Bryan to close.
