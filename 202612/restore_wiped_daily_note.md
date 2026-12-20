---
tier: tale
title:
  Restore the wiped 2026-12-20 daily note and guard vault-sync against emptied notes
goal:
  Today's daily note has its morning ledger back on every host, and vault-sync restores
  a tracked note emptied to 0 bytes from HEAD instead of committing it.
size: medium
decisions:
  guard_scope:
    ask:
      Should the emptied-file guard also cover tracked `.obsidian/**/*.json` config and
      plugin data files?
    choices:
      markdown:
        Notes only; zeroed plugin data.json files keep committing and heal on the
        plugin's next save
      with_obsidian_json:
        Also restore zeroed .obsidian JSON from HEAD, risking a race with a live
        plugin's save
    default: markdown
    why:
      Both lasting losses were notes; the zeroed linter data.json commits healed within
      90 s
    answer: markdown
proposed_by: bbugyi200.athena.1p9
proposed_with: claude/opus
bead: bob-cli-11e
decided_by: reviewer
decided_via: tui
create_time: 2026-12-20 12:37:01
status: wip
---

- **BEAD:**
  [bob-cli-11e](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-11e/README.md)

# Restore the wiped 2026-12-20 daily note and stop vault-sync from committing emptied notes

Bob task: `bob.md` `^restore-bob-2026` — "Restore the ~/bob/2026/20261220.md file (it
got wiped somehow)!" (`[type:: FIX]`). The planning run attached tracking bead
`bob-cli-11e` with `sase bob claim`; it links to this tale automatically. Do not edit or
close the `^restore-bob-2026` task line yourself.

This tale has two parts, done in order by one agent:

1. **Restore** today's daily note in the live vault (urgent — Bryan is using it today;
   no repo commit).
2. **Harden** `bob vault-sync` so a tracked note truncated to 0 bytes is restored from
   `HEAD` instead of being committed and pushed to every host (one bob-cli commit).

## Findings (evidence gathered while planning)

### What happened

All times are 2026-12-20, America/New_York, on the MacBook (`kellys-macbook-pro-local`).

| Time              | Event                                                                                                                                                                                                  |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 11:40:09          | Daily note inode created by an atomic (temp + rename) Bob write, which added `[[bob#^links-closed-tasks]]`. Vault commit `ffac4ee34` at 11:40:32 is the **last good version** (73 lines).              |
| 11:44:04          | Review walk answer `tier: new, outcome: done` for `dev.md#ref-devz-vs-bob-cli-11d` (plugin `bob-navigation-hotkeys@2.118.0`).                                                                          |
| 11:44:05          | `dev.md` written in place (the close).                                                                                                                                                                 |
| 11:44:08          | `2026/20261220.md` **truncated in place to 0 bytes** (same inode, never rewritten).                                                                                                                    |
| 11:44:09–11:44:22 | Obsidian rewrote `.obsidian/app.json`, `appearance.json`, `core-plugins.json`, `community-plugins.json`, `types.json`, then `bob-ledger-tools` and `obsidian-linter` `data.json` (contents unchanged). |
| 11:44:25          | Mac vault-sync commit `c2c398076` committed the 0-byte note together with the `dev.md` close and a review stats row, then pushed it to every host.                                                     |

The 11:44:09–11:44:22 config rewrites look like Obsidian reloading its vault window.
There was no app restart: the process has run since 2026-12-19 16:58, and `obsidian.log`
holds only updater lines. No bob plugin calls `app:reload`.

Obsidian's desktop adapter writes in place (`fsPromises.writeFile`: truncate, then
write). A reload that cuts off an in-flight write leaves the file at 0 bytes. Nothing
recorded what triggered the reload, and the macOS unified log for that window is gone.
Treat the trigger as unknown. The fix below does not depend on it.

### Prior incidents with the same signature

These are vault commits whose new blob is the empty blob:

- `fe37799c0` (2026-11-23 11:49:12, Mac): `2026/20261123.md` committed at 0 bytes right
  after a review answer. The next write restored it 19 s later (`baa820675`).
- `73642774a` (11-23) and `2993ada3a` (12-17):
  `.obsidian/plugins/obsidian-linter/data.json` committed empty. Each was refilled 20–90
  s later.

Today is the first time the 0-byte state persisted.

### Why no guard fired

- **Clobber detector** (`src/native/vault_clobber.rs`; docs "Clobbered notes"). It
  explicitly skips canonical daily notes (`YYYY/YYYYMMDD*.md`) and requires a "foreign
  identity". An empty file has none.
- **Task-loss guard** (`src/native/vault_task_loss.rs`, `detect_candidates`). It treats
  a block ID that appears on any task line anywhere in the worktree as "moved". Daily
  notes reuse IDs across days: `^gtd`, and event slugs such as `^yestercades`, which
  also appear in `2026/20261219.md` and `2026/20261129.md`. So the wiped open tasks
  looked moved, and no loss was reported.

### State since the wipe (checked at about 12:20)

- No commit has touched `2026/20261220.md` since `c2c398076`, and the file is still 0
  bytes on athena and on the Mac. `git -C ~/bob status` was clean.
- The Mac's `bob tick` has gated its `snooze` and `gcal` steps with `pomodoros_missing`
  since 11:44. `bob task reconcile` refuses to run without a `## Pomodoros` section, so
  nothing was mutated from the empty ledger.
- `sase_bob.md#^fix-issue-bob-claim` was closed at 12:08. It is still linked unstruck as
  `🍅 [[sase_bob#^fix-issue-bob-claim]]` under the closed `0915-0935` FIX entry in the
  restored ledger. Its close could not retire that link because the note was empty.
- `dev.md#^ref-devz-vs-bob-cli-11d` (closed at 11:43) is not linked from the ledger, so
  nothing needs retiring for it.

## Governing decisions

- `decisions:bob-cli-releases-ride-a-daily-train`: do not edit the `Cargo.toml` version
  or `CHANGELOG.md`. The status JSON change below only adds a new `action` value, so the
  commit subject takes no `!`.
- `decisions:task-lanes-are-sticky` and `decisions:today-is-read-from-the-ledger`:
  - The restored ledger is the source of Today.
  - Let `bob task reconcile` retire links and settle statuses; never hand-edit
    checkboxes or ledger lines.
  - Sticky lanes mean the empty-ledger window lowered no lane. Verify that; do not
    "repair" lanes.

## Part 1 — Restore the daily note (do this first)

Follow `docs/vault-git-sync.md` → "Clobbered notes" → "If a clobber was already
committed". Never `git revert` the mixed commit `c2c398076`: it also carries the
`dev.md` close and a stats row. Keep the window between sync, edit and sync short,
because the Mac edits the vault live.

1. **Preflight on athena.**
   - `wc -c ~/bob/2026/20261220.md` should print `0`.
   - `git -C ~/bob log --oneline c2c398076..HEAD -- 2026/20261220.md` should print
     nothing.
   - `git -C ~/bob status --short` should be clean.
   - `bob vault-sync status --json` should show no `last_error`.
   - Best effort on the Mac:
     `ssh -o ConnectTimeout=8 mac 'wc -c ~/bob/2026/20261220.md'`.

   If the note is no longer empty, or gained commits, do not restore blindly. Diff its
   current content against `git -C ~/bob show c2c398076^:2026/20261220.md`. Rebuild from
   that base, then re-apply only the lines added after the wipe, per "Lost content after
   a conflict".

2. **Pull, then restore.**
   - `bob vault-sync`
   - Immediately after:
     `git -C ~/bob show c2c398076^:2026/20261220.md > ~/bob/2026/20261220.md`
   - Confirm the file has 73 lines and contains `## Pomodoros`.
3. **Reconcile.**
   - Run `bob task reconcile --dry-run`. Expect it to retire
     `🍅 [[sase_bob#^fix-issue-bob-claim]]` as a struck link.
   - Check any other proposed change against the restored ledger, then run
     `bob task reconcile` live.
   - A second dry run must report no further changes.
   - If reconcile does not retire that link, report it. Do not hand-edit the ledger.
4. **Check refs and sync.**
   - `bob ref scan --dry-run` should show no changes.
   - Run `bob vault-sync`.
   - `bob vault-sync status --json` should show `local_sha == remote_sha`, an empty
     `clobbers` list and no `last_error`.
5. **Check the Mac** (best effort; the Mac may be asleep).
   - `ssh mac zsh -lc 'bob vault-sync'`, then compare `shasum ~/bob/2026/20261220.md`
     with athena.
   - After the next 5-minute tick, `~/.local/state/bob-cli/tick/last.json` on the Mac
     should no longer show `pomodoros_missing` for `snooze` or `gcal`.
   - If the Mac is unreachable, say so in the final report rather than waiting.
6. **Check for conflicts.**
   - Look in `_conflicts/sync_conflicts.md` for a new `2026/20261220` entry. One appears
     if the Mac wrote the empty note while the restore was in flight.
   - If there is one, diff the conflict copy against the note and re-apply only the
     local-only lines, then sync again.

## Part 2 — Emptied-note guard in `bob vault-sync` (bob-cli)

### Behavior

1. **What gets flagged.** A tracked path that meets all of these:
   - It is a Markdown note (`*.md`).
   - It is outside `_conflicts/`. Canonical daily notes, `done/` and every other
     directory are in scope.
   - Its porcelain status is modified (` M`, `M `, `MM`).
   - Its `HEAD` blob is non-empty.
   - Its working-tree file is **exactly 0 bytes**.

   Deleted, renamed and untracked paths stay out of scope (deleting a note remains
   legitimate). So does whitespace-only content.

2. **Settle.** If the file's mtime is younger than a short grace constant (about 3 s),
   poll about every 250 ms until the grace has passed. A note that refills during the
   grace is treated as a normal change.
3. **Restore.** For a note that stays empty:
   - Re-check that it is still 0 bytes immediately before acting, and skip it if not.
   - Restore the `HEAD` bytes in place with the existing atomic `restore_head_bytes`
     (`src/native/vault_sync.rs`).
   - Append a line to `_conflicts/sync_conflicts.md`, for example
     `- <ts> <path> emptied to 0 bytes -> restored from HEAD <short-sha> (<N> lines)`.
     There is no conflict copy, because there is nothing to keep. Force-add the log.
   - Record a `ClobberRecord` with `action: "restored_emptied"` in `clobbers` and the
     capped `recent_clobbers`. Leave `matched_note` empty or self-describing, and make
     the human status panel read sensibly for it.
   - Print a red stderr warning even under `-q`.
   - Send the best-effort desktop notification, respecting `BOB_VAULT_SYNC_NOTIFY=0`.
4. **Order.** Run this check before `handle_clobbers` and `handle_task_losses` in
   `run_cycle_inner`, so they see the restored note.
5. **Backstop for torn reads** (the 11-23 case).
   - After staging, inspect the index (`git diff --cached --raw -z`) for a Markdown path
     whose staged blob is the empty blob while its `HEAD` blob is not.
   - Apply the same settle step. If the note has refilled, re-stage it.
   - If it is still empty, restore it and `git add` the path, which puts the index back
     at `HEAD`. Log and record it as in step 3.
6. **Dry run.** Print `would restore emptied <path>` from the working tree vs `HEAD`,
   and write nothing.
7. **Escape hatch.** To blank a note on purpose, delete it, or establish the empty blob
   with a scoped commit under `bob_sync.lock`. Adapt the existing clobber acceptance
   block in the runbook for this.

> [!decision] guard_scope = with_obsidian_json Extend the signature in step 1 to tracked
> `.obsidian/**/*.json` files. Never extend it to `.bob/` JSON/JSONL logs and queues:
> those can legitimately drain to empty. Add one integration test for a zeroed
> `.obsidian/plugins/<p>/data.json`, and document the wider scope.

### Implementation pointers

- Put the signature predicate and settle logic in a new module next to
  `src/native/vault_clobber.rs`, for example `src/native/vault_emptied.rs`. Register it
  the same way.
- Wire it into `run_cycle_inner` and its staging block in `src/native/vault_sync.rs`.
- Reuse these helpers: `restore_head_bytes`, `append_conflict_log`, `record_clobbers`,
  `notify_clobbers` (or a sibling), `print_clobber_status_lines`, and the git blob
  helpers (`git_head_blob` in `vault_clobber.rs`).
- Keep the fast precheck path correct. A 0-byte modified note makes the worktree dirty,
  which already forces the locked full cycle. Confirm that with a test or assertion
  rather than adding a new precheck branch.

### Tests

- **Unit tests** for the predicate:
  - Markdown is flagged; non-Markdown is not.
  - `_conflicts/` is excluded.
  - A canonical daily-note path is included.
  - An empty `HEAD` blob produces no hit.
  - Whitespace-only content produces no hit.
- **Integration tests** in `tests/cli/vault_sync.rs`, using its existing harness:
  1. A committed `2026/20261220.md` truncated to 0 bytes with an old mtime. After
     `bob vault-sync`:
     - The file bytes equal `HEAD`.
     - No commit holds the empty blob for that path.
     - The conflict log line is committed.
     - `status --json` shows `clobbers[0].action == "restored_emptied"`, also present in
       `recent_clobbers`.
  2. The same setup with `--dry-run` prints the would-restore line and changes nothing.
  3. A zeroed tracked non-Markdown file commits as before (under the default
     `guard_scope`).
  4. A deleted note commits as a deletion.
  5. A freshly truncated note that a background thread refills within the grace commits
     the refilled content and records nothing.

### Docs

Before editing `docs/`, read the `docs.md` reference memory with `/sase_memory_read`.
Then update `docs/vault-git-sync.md`:

- The "Sync cycle" step 3 summary.
- A new "Emptied notes" section covering:
  - the signature and settle step;
  - the restore, log, status record and notification;
  - why canonical daily notes are covered here even though the clobber detector skips
    them;
  - the escape hatch.
- The status-record paragraph that describes `clobbers` and `recent_clobbers`, so it
  names the `restored_emptied` action.

No CLI options are added. No SASE memory note becomes false: `obsidian.md` stays
accurate, so no memory edit is planned.

### Verification and commit

- Run `just fmt` and `just lint`.
- Run the targeted tests: the new unit module, and `cargo test --test <the cli harness>`
  filtered to `vault_sync`.
- Run `just check`.
- Land one commit, for example
  `fix(vault-sync): restore notes emptied to zero bytes instead of committing them`.
  Leave the `Cargo.toml` version and `CHANGELOG.md` alone.
- Do not install or deploy the new binary. Bryan's hosts pick master up through their
  normal update path.

## Follow-ups to file (use `/sase_new_task`; do not fix in this tale)

1. **Bug: the vault task-loss guard misses daily-note losses.**
   - Root cause: in `vault_task_loss::detect_candidates`, an ID present on any task line
     anywhere counts as "moved". Daily-note IDs (`^gtd`, recurring event slugs) recur in
     other daily notes, so a wiped daily note never reports a loss.
   - Use the default size (`large`): telling a move apart from a reused ID needs design.
2. **Bug (bob-plugins), file only if confirmed after a quick read.**
   - Location: `plugins/task-status-cycler/src`. Around `137-*.js:677-680`, a throw from
     `planSuccessorInsertions` sets `insertion.text = null`, while `splices: []` still
     passes the check near `135-*.js:547`.
   - Effect: the `vault.process` callback near `135-*.js:647` could return `null` for
     today's daily note.
   - Separately: none of the shared write helpers refuse a postimage that would empty a
     non-empty note.

## Non-goals

- Changing Obsidian's write path or the plugins' write helpers. Those are follow-up 2.
- Changing the clobber detector's daily-note exclusion or the task-loss semantics. Those
  are follow-up 1.
- Editing any vault file by hand beyond the documented `git show` restore in Part 1.

## How Bryan checks the result

- `2026/20261220.md` shows the morning ledger again, with the `fix-issue-bob-claim` link
  struck.
- The Mac's tick runs `snooze` and `gcal` again.
- `bob vault-sync status` is clean.
- After the fix lands: truncating a scratch note to 0 bytes in a test vault and running
  `bob vault-sync` restores it, with a red `restored_emptied` row in the status panel
  and a line in `_conflicts/sync_conflicts.md`.
