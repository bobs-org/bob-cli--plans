---
tier: tale
title:
  Keep text that sync rescued from an unfinished merge lit, and land the conflict epic
goal: "Text that somebody typed into a note while a merge was unfinished stays red until
  Bryan has answered it, the Mac is enrolled to make queued changes, and epic
  bob-cli-13q.1 and its task bob-cli-13q are closed.

  "
size: medium
decisions:
  enroll_mac:
    ask: Enroll your Mac now as the machine that makes queued note changes?
    default: true
    why:
      It changes nothing until the servers are named, and it proves the real round trip
      now.
    answer: true
proposed_by: bbugyi200.athena.bob-cli-13q.1.land
proposed_with: claude/opus
bead: bob-cli-13q.1
decided_by: auto
status: done
---

- **PARENT:**
  [202612/conflict_recovery.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/conflict_recovery.md)
- **BEAD:**
  [bob-cli-13q.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-13q/bob-cli-13q.1.md)
- **AGENTS:**
  - [bbugyi200.athena.bob-cli-13q.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-13q.1.land.md)
- **COMMITS:**
  - [13b4cd9](https://github.com/bobs-org/bob-cli/commit/13b4cd9f40c55849d66fd4d20080394ee9164d35)
    — fix(vault-sync): keep text typed into an unfinished merge listed as a conflict

# Keep text that sync rescued from an unfinished merge lit, and land the conflict epic

**bob-cli-13q.1** · All twelve phases are closed. The land agent read their notes, their
code and what landed since. One rule of the epic does not hold yet: _anything sync still
sets aside stays red until answered._

## What the landing review found

| Finding                                                                                                                                                             | Evidence                                                                                                               |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| **Rescued text is never listed.** Two paths copy a note's text to `_conflicts/` and notify once. They write no journal event, so no chip, badge or reminder follows | `keep_marked_copy` in `src/native/vault_sync/merge.rs`, `preserve_worktree_before_abort` in `src/native/vault_sync.rs` |
| **Some of those copies are noise.** After a crash in the middle of a merge, every unmerged note is copied, although its text is only what Git wrote                 | `preserve_worktree_before_abort` copies each unmerged path                                                             |
| **No machine is enrolled.** `bob vault-sync status` says so on athena, apollo and the Mac. All three run builds that can queue                                      | bob 0.10.0+207 on the Mac, +210 on the servers                                                                         |

Everything else is verified on `0ad02d157`: `just check` step by step and
`just docs-check` pass, the client fixtures match, and the open follow-ups are filed.

Out of scope: naming the servers in `notes.servers`. `bob-cli-15a` owns that. It waits
for `bob-cli-13r.1`, which teaches `bob questions` to find a task whose ID is still
queued.

## 1. Make rescued text a conflict

Governed by `decisions:conflicts-stay-lit-until-answered` and
`decisions:sync-merges-task-blocks`. Read both, and `docs.md`, first.

**What opens one.** On both paths, compare the bytes on disk with everything Git can
have put there: its merged text with markers (`AUTO_MERGE`, as `left_by_git` does in
`merge.rs`), each index stage of the path, and `HEAD`.

- Equal to one of them: nobody typed anything. Write no copy and no event.
- Different, or `AUTO_MERGE` cannot be read: write the copy, then the event, and only
  then abort or go on. A crash in between must leave the text on disk or on record. The
  next cycle finds the same event and the same copy. `Clobbers::save` in
  `src/native/vault_sync/records.rs` already works that way, so share its code.

**The event** is an ordinary `opened` line for a whole file:

| Field            | Value                                                                            |
| ---------------- | -------------------------------------------------------------------------------- |
| `cause`          | `interrupted`, a new value. The plugin shows it as "set aside"; the Mac skips it |
| `change`, `unit` | `file`, null                                                                     |
| `from`, `kept`   | `local`, `remote`, as for a clobber                                              |
| `base`           | The common version (stage 1), else `HEAD`'s                                      |
| `local`          | The rescued text: a stored blob and a null `commit`                              |
| `remote`         | `HEAD`'s version                                                                 |
| `copy`           | The copy under `_conflicts/`                                                     |

`git add -f` the journal and the copy, so that they are in the merge commit, or in the
next commit after an abort. A merge that is taken back because of another save keeps
both.

**What it offers.** Only `keep`, which is also the default, with the label "Text saved
during a merge" and the reason that Bob cannot tell which lines were typed, so compare
the two and copy what is wanted. Never offer to replace the note: the text can hold
conflict markers, and the finished merge has newer work from the other machine. `e` in
the card already compares the note with the copy.

**When it closes by itself.** When the note has the same bytes, or when merging the text
into the note against `base` adds nothing. That is `is_file_settled` in
`src/native/conflicts/evidence.rs`, which today does the second check only for the cause
`merge`. Text with markers never settles, so it waits for `keep`. A planned note that
sync itself had written before a crash settles in the same cycle and must never notify.

**Notify once.** The conflict notification now names these notes. Remove the "Sync
replaced … on disk" sentence and `StatusRecord::quarantined`, which nothing else reads.

**Docs.** In `docs/conflicts.md`, add the row to "What counts" and the closing rule. In
`docs/vault-git-sync.md`, correct "Saving during a sync is safe", add `interrupted` to
the journal's `cause`, and say under "Halted sync" what happens to text typed by hand.
This is additive, so no `!`, and no version or changelog edit
(`decisions:bob-cli-releases-ride-a-daily-train`).

**Tests**, with real syncs in `tests/cli/vault_merge.rs` and `tests/cli/conflicts.rs`:

- Extend `vault_sync_saves_text_typed_between_conflict_markers`. The text is listed as
  one file with only `keep`, on both clones, also when Git ignores `_conflicts/`. `keep`
  closes it and `bob conflicts undo` opens it again.
- A sync that died during a merge, with nothing typed, leaves no copy, no event and no
  notification.
- A note fixed by hand during an unfinished merge opens a conflict when it says
  something the finished merge lacks, and none when it does not.
- The same for an unfinished rebase and cherry-pick.
- A crash after the copy, and one after the event, end in one conflict and one copy.
- One notification at first, then the two-hour reminder.
- The two `abort_preservation_*` unit tests in `vault_sync.rs` follow the new rule.

## 2. Enroll the Mac

> [!decision] enroll_mac = yes Follow steps 1 to 3 of "Turning it on" in
> `docs/vault-git-sync.md`. Read `tailnet.md` for access. The builds that are installed
> now are enough, so this does not wait for part 1.
>
> 1. `ssh mac zsh -lc 'bob vault-sync status'` must show a sync that succeeded and no
>    halt.
> 2. On the Mac run `bob vault-sync enroll`, then `bob vault-sync` twice. Change nothing
>    else in the vault.
> 3. Sync athena and apollo. On all three, `bob vault-sync status` must name the Mac as
>    the enrolled machine with `anchor_task`, `claim_task`, `refuse_task` and
>    `insert_reading`, `pending` 0 and no warning.
>
> If the Mac is asleep or a step fails, stop there. Record it on `bob-cli-15a`, whose
> step 2 covers it, and go on with part 3. Do not touch `notes.servers`.

> [!decision] enroll_mac = no Skip this part. Note on `bob-cli-15a` that the Mac still
> has to be enrolled.

## 3. Verify and close

1. Run `just check` and `just docs-check`. Run formatting, docs and tests side by side,
   and use a long timeout or `/sase_monitor` for the tests. Do not run
   `just check-full`.
2. `sase bead epic-symbols bob-cli-13q.1` listed nothing at the review. If it lists an
   entry now, wire the symbol up, make it private or delete it. Re-key it only to a bead
   that is open and needs it.
3. Record the return of the sponsoring task. The commits below are already on master:

   ```bash
   sase bead return bob-cli-13q -o done \
     -s 'Sync merges notes by task block, and what it still sets aside stays red until answered with ]c. The server queue is built and off (bob-cli-15a)' \
     -v 'Press ]c when the red chip appears and restore with Enter; bob conflicts lists the same items. bob vault-sync status shows the note queue' \
     -e 0fc71094b -e d9e410f80 -e d7aec417e
   ```

4. Close the epic. Say in the note what part 1 changed, what part 2 did, and that the
   landing review is in the notes of the bead:

   ```bash
   sase bead close bob-cli-13q.1 --note "<what you verified>"
   ```

   Never use `--force`. If the close is refused, fix what it names.

5. Run `just symvision` if the recipe exists. There was none in the `justfile` at the
   review.
6. Set `status: done` in the frontmatter of the epic's plan file,
   `202612/conflict_recovery.md` in the plans sidecar. `sase bead read bob-cli-13q.1`
   prints its path.
7. Read `bob-cli-13q`. If the epic's close did not close it too, run
   `sase bead close bob-cli-13q --note "<what you verified>"`. It has no parent.

None of this waits for this work's own commit, push or CI run.

Tell Bryan in the final response: whether the Mac is enrolled, that queueing stays off
until `bob-cli-15a`, and that Bob Conflicts is already enabled on the Mac.
