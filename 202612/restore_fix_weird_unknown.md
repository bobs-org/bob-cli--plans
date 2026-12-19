---
tier: tale
title: Restore the missing fix-weird-unknown task in the Bob vault
goal:
  Recover the original task and screenshot link in sase.md so the December 19 ledger and
  SASE resolve it once, preserving later edits.
size: small
proposed_by: bbugyi200.athena.1ou
proposed_with: codex/gpt-6.3-astra
create_time: 2026-12-19 15:39:02
status: wip
---

# Restore the missing `^fix-weird-unknown` task in the Bob vault

Recover the original task and its screenshot child in `sase.md` so the existing daily
link resolves and SASE can find the task. One agent can do this in one vault commit.
Leave bob-cli, SASE code, the running agents and all bindings alone. The TUI bug itself
belongs to the separate `1ot` effort.

## What happened

The vault logged a both-modified conflict at 15:09:08 EST on December 19, 2026. The
`1ot` run started at 15:09:17 and reported `task_not_found` in
`sase chat show --agent 1ot` (chat `gh_sase_org__sase-ace_run-1ot-261219_150917`). The
conflict predates that run.

- Compare merge `971401c84`'s parents against their base `fedd5862a` for `sase.md`. The
  Mac (`b972cdcf7`) added a Next task with an image and raised next/wip. A reference
  import (`5ecf7b0f6`) added a reading task and raised open. Replaying with
  `git merge-file -p --diff3` shows one conflict on the existing count row. Bob only
  unions pure insertions, so it kept the entire remote note and saved the Mac version as
  `_conflicts/sase.kellys-macbook-pro-local-2026-12-19T150908-0500.md`. Sync succeeded.
  There is no pending merge to abort.
- The link `[[sase#^fix-weird-unknown]]` survived under FIX in `2026/20261219.md`, as
  did `img/20261219_150822.png` and its origin journal entry. Reconcile's dry run
  reported that the link had no matching task. Later commit `b22bc0215` closed
  `^ref-main-deck-fast-plans-and-decisions` and linked it to `^fix-main-deck`. Restoring
  the whole Mac note or even its count row would undo later work.

## Recovery

1. Read `obsidian.md` through `/sase_memory_read` and follow **Lost content after a
   conflict** in `docs/vault-git-sync.md`. Use `/sase_repo` to open
   `V=$(sase repo open gh:bobs-org/bob -r "Restore the quarantined fix-weird-unknown task")`.
   Read its `AGENTS.md`. Use only the returned checkout for file and Git operations.
   Check `git -C "$V" status --short --branch`, origin and history. Require a clean
   master with no local-only commits, staged work or unfinished Git operation before
   syncing. Never sweep unrelated changes into the repair.
2. Check the host's `bob vault-sync status --json`. In a subshell, run
   `export BOB_DIR="$V"` and
   `export BOB_VAULT_SYNC_STATE_FILE="$(git -C "$V" rev-parse --absolute-git-dir)/recovery-sync.json"`
   so the checkout's sync status stays separate. Run `bob vault-sync` there and verify
   it caught up cleanly with origin/master. Record HEAD and the current `sase.md` blob.
   Recheck the log entry, compare the copy with `971401c84^1:sase.md`, and diff both
   parents against the base and the current note. Check later history, live tasks and
   archives for the ID or a renamed/moved equivalent. If already restored, verify
   without duplicating. If subsequently removed on purpose or identity is ambiguous,
   preserve the newer state and report the evidence.
3. Verify the current note still matches the recorded blob before writing. Apply just
   the missing block from the Mac copy (original lines 110–111, locate by trailing ID).
   Insert it at root depth under `## Tasks` → `### Next & In Progress` immediately
   before `^sigla` as in the source, preserving newer entries. Keep the original mixed
   quotes, `[*]`, `[type:: FIX]`, birth minute and date, ID and tab-indented
   `- ![[img/20261219_150822.png|400]]` byte for byte. Do not recapture, retimestamp,
   claim, close or tag it. Respect `decisions:task-block-anatomy`,
   `decisions:task-lines-carry-birth-and-close-minutes` and
   `decisions:task-lanes-are-sticky`.
4. Recount root tasks in this container per `docs/task-status-hooks.md`. Only the
   next/wip count should increase by one. At inspection the four counts were 2/10/89/20
   and become 2/11/89/20. Use the current counts and preserve the links and formatting.
   Leave the closed reference and both directions of its implemented-by relation intact
   (`decisions:references-are-ingested-at-birth`). Preserve the existing FIX ledger
   entry, its other children and the attachment without re-adding or moving them
   (`decisions:today-is-read-from-the-ledger`,
   `decisions:open-pomodoro-names-follow-task-links`). Leave the conflict copy and
   `_conflicts/sync_conflicts.md` as history.

## Verify and publish

- Check `git -C "$V" diff --check`, status and the full diff. Expect only `sase.md`, one
  two-line addition and one number change, with no conflict markers. Assert that
  removing this addition and reversing that count change reproduces the pre-edit bytes.
  A second recovery pass should find no work.
- Confirm one target with `bob capture-tasks -r sase -f json`, status symbol `*`, depth
  0, section `Next & In Progress` and one child. Check the image against its journal
  SHA-256. Use `bob task reconcile --dry-run -f json` and confirm the unresolved-link
  warning is gone and no further correction is proposed for the restored task or counts.
  If the day has rolled over, check the December 19 link directly against the restored
  block. Never apply vault-wide reconciliation for this repair.
- Recheck the remote tip before publishing. If it moved, undo only the verified,
  still-unchanged local patch, sync and repeat against the latest note. If the diff
  contains anyone else's edits, preserve them and reassess before syncing. Run
  `bob vault-sync run -m "fix(vault): restore the quarantined fix-weird-unknown task"`
  in the scoped environment promptly after verification. Inspect the actual commit,
  clean status, matching local/remote SHAs and `bob vault-sync status --json`. Check the
  resulting tip still contains the task and later edits even if sync succeeded. A new
  quarantine or unexpected diff requires fresh inspection. If rollback is necessary,
  reverse only the verified repair on the latest note after checking for subsequent
  edits and sync again. Never force-push, reset hard or revert a mixed commit.
- Outside the subshell, verify the host has picked up the repair through normal sync.
  Repeat the task lookup and run
  `sase bob preview --task sase:fix-weird-unknown -f json` read-only. Expect `ok: true`
  and the `sase` route. Report the vault commit, task location, link and screenshot
  checks and any outstanding host propagation. Do not bind or relaunch `1ot`.
