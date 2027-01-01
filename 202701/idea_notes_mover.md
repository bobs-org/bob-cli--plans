---
tier: tale
size: medium
title: The mover and bob ideas sync, list, check
goal:
  "`bob ideas sync` puts every task of a sound idea-note pair where it belongs, in one
  guarded commit, and a second run changes nothing. `bob ideas list` and `bob ideas
  check` show the pairs and what is wrong with them. No vault note uses a pair yet."
research:
  - ref: research:202612/idea_notes_for_parked_tasks/idea_notes_for_parked_tasks__final.md
    why:
      Sets the placement rule, the due-day exception, and the seven safety limits of the
      mover
proposed_by: bbugyi200.apollo.bob-cli-1bq.1.10
proposed_with: claude/opus
bead: bob-cli-1bq.1.10
status: done
---

- **PARENT:**
  [202612/idea_notes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/idea_notes.md)
- **BEAD:**
  [bob-cli-1bq.1.10](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-1bq/bob-cli-1bq.1.10.md)
- **AGENTS:**
  - [bbugyi200.apollo.bob-cli-1bq.1.10](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1bq.1.10.md)
- **COMMITS:**
  - [5bdc7df](https://github.com/bobs-org/bob-cli/commit/5bdc7df5e88ffd3d1598a3a0195562feddb88c28)
    — feat(idea-notes): move parked tasks with bob ideas sync, list, and check

# The mover and `bob ideas sync`, `list`, `check`

Phase `mover` (`bob-cli-1bq.1.10`) of `plan:202612/idea_notes.md`, with its decision
`due_tasks = wait`. All work is in bob-cli. No vault note and no memory note changes.
`enable`, `disable` and the `bob tick` step belong to the next phase.

## What changes for Bryan

- `bob ideas sync` moves parked tasks to the idea note and the others home. `-n`
  previews.
- `bob ideas` lists the pairs and the notes that are big enough to want one.
- `bob ideas check` says what is broken.
- Until a note has an `idea_note:` key, `sync` finds nothing to do.

## Two places where the code changes the design

- **Write order alone cannot protect a two-way run.** With tasks going both ways, each
  note is a source and a destination. Writing "new copies first, old copies last" would
  then lose a homebound task if the run died between the two notes.
  `vault_rewrite::commit_locked` solves this: it records every before-image first, and
  the next sync or rewrite puts all files back after a crash. It keeps one commit for
  both directions. The write order stays as the epic says, for anyone who reads the
  files in between.
- **Copies in both notes can still appear,** for example when a sync merge keeps a task
  that another machine edited while it moved. So the exact-copy rule is still built
  (section 4).

## 1. Placement

`src/native/idea_notes/place.rs`, pure: a task line, the note it is in, today, and the
config's priority levels give `MainNote`, `IdeaNote(level)`, `DueToday`, or
`Unsure(reason)`.

First match wins:

1. `^prj`, recurring, `#agent` (any request tag), or `#ref`: main note.
2. More than one priority field: unsure, `two_priorities`.
3. Blocked with one known priority: idea note, even when its date has passed.
4. In the idea note, Ready, scheduled for today, and `[fresh::]` is not today: due
   today.
5. Anything else, closed tasks included: main note.

- Use the existing readers: `is_recurring_task_line`, `agent_tags::line_tags`,
  `is_ref_task_kind`, `PriorityProperty::level_for_value`, and `read_freshness`. Text in
  inline code never counts.
- "Today" is the date `SettleContext` uses, so the mover and reconcile always agree.
- Judge each note **after** the local schedule settle. Otherwise a Ready task with a
  future date would go home, become Blocked in the same write, and come back on the next
  run.
- Only top-level tasks are placed, in any section. A task moves as a whole block.

## 2. Groups in the idea note

`src/native/idea_notes/groups.rs`, pure: text in, text out.

- Under `## Tasks`: `### Due today`, then `### P1` to `### P4`, named by the level
  labels. Empty groups are left out. A missing `## Tasks` is added at the end.
- Sort by scheduled date, undated last. Equal dates keep their present order, so a
  second pass is a no-op.
- Tasks Bob is unsure about sit above the first group, in their present order.
- Nothing a person wrote is lost. Prose inside a group stays in that group and keeps its
  heading alive. Other headings and their tasks stay as they are.
- Before using the result, check that it has the same non-blank lines as the input,
  apart from the group headings. If not, leave the note alone and warn.

The main note keeps its lane groups through `settle_plan_notes`, in the same write.

## 3. The move engine

Reuse `plan_task_move_with`. Add `MovePlacement::WithinPair`, which only the mover uses:

- It proves that source and destination are the two notes of a **sound** pair.
- It accepts an idea note, a closed project, and a blocked project as the destination,
  and a task that depends on that project's `^prj`. None of these facts changes inside a
  pair.
- It appends `## Tasks` to either kind of note when it is missing.
- `bob task move` and every other caller keep today's refusals.

Requests use `MoveSelector::Line`, `allow_closed`, and `IdCollisionPolicy::Refuse`. So
the 27 parked tasks without a block ID work, and no ID is ever added or renamed. Link,
`[id::]`, `[dependsOn::]`, agent-note and reference repair come with the engine.

## 4. One plan for the whole run

`src/native/idea_notes/plan.rs` takes a snapshot of every note and returns final texts,
moves, tasks left alone, and repaired files.

1. Find the pairs with `idea_notes::pairs`. Skip the unsound ones and report them. Drop
   the `allow(dead_code)` marks there.
2. For each sound pair, place the tasks of both notes.
3. Plan the two directions one after the other on the staged texts, as
   `plan_many_from_scan` does. Homebound tasks go first.
4. Regroup the idea note and settle the main note.
5. A task the engine refuses is left alone with the engine's reason, and the pair is
   planned again without it. One odd task never stops the rest.

**Copies in both notes.** If the destination already has the block:

- Work out what the move would write, with its new `[id::]` and repaired links. If the
  existing copy is exactly that, remove the old one and repair the links. This counts as
  a move and is reported as `finished`.
- Anything else stays in both notes, as `in_both_notes`. IDs are compared without regard
  to case, and a nested ID counts too.
- Tasks without an ID follow the same exact rule. One existing copy accounts for one old
  copy only.

The placement function is passed in, so `disable` can later ask for "everything home".
The planner also takes an optional single owner, for `enable`.

## 5. `bob ideas sync`

Options: `-b/--bob-dir`, `-f/--format`, `-m/--max N` (default 25), `-n/--dry-run`,
`-s/--settle DURATION`. Share the duration parser with `bob task tidy`.

1. **Right machine.** See below. A preview skips this step.
2. **Cheap look.** Read the vault once, parse only notes that mention `idea_note`, and
   place the tasks of sound pairs. If nothing would change, stop: no lock, no Git, no
   write. Reading all 8,394 notes on apollo took 0.25 s.
3. **Quiet.** With `--settle`, skip a pair when either note is younger than that. A date
   in the future counts as young.
4. **Lock and pre-sync** through `TaskCommandShell`, then `recover_pending`. A failed or
   conflicted sync stops the run.
5. **Plan again** on fresh text. Repeat steps 1 and 3, because the sync may have brought
   an edit or a new enrollment.
6. **Brake.** More than `--max` moves stops here, with nothing written.
7. **Other notes.** If a note to be written is under 2 seconds old (`QUIET_PERIOD`),
   wait that long and plan once more.
8. **Write.** Check that every note read is unchanged (`ReadDependencies`). Then call
   `commit_locked` with the idea notes first, repaired notes next, and owners last. One
   commit: `bob ideas sync (3 tasks in 2 pairs)`.
9. **Post-sync,** only after a commit.

A note that changes during the run gives `stale_note`. Plan once more, then leave it for
the next run.

**Which machine** (`may_move`, which `enable` and `settings` reuse):

| Note queue                 | Answer                                    |
| -------------------------- | ----------------------------------------- |
| This machine is enrolled   | Moves                                     |
| Another one is             | Refuses and names it                      |
| Several compete            | Refuses                                   |
| None is                    | Refuses only on a host in `notes.servers` |
| Queue or config unreadable | Refuses                                   |

**Result.** Exit 0 when the run worked, also when tasks were left alone or pairs were
too fresh. Exit 1 on a failure. Error codes: `not_the_moving_machine`, `too_many_moves`,
`stale_note`, `lock_busy`, `sync_failed`, `not_a_worktree`, and those of
`commit_locked`.

Human output has one line per task, grouped by pair: `→ P2 Title` or `← home Title`,
then tasks left alone with the reason, then the commit. JSON (`schema_version: 1`) has
`pairs[]` with `owner`, `idea_note`, `state`, `moves[]`, `left[]` and `regrouped`, plus
`counts`, `repaired_files`, `commit`, `sync`, `warnings` and `error`.

## 6. `bob ideas list` and `bob ideas check`

Both read only, run anywhere, and take `-b` and `-f`.

- **`list`** (also plain `bob ideas`): each pair with a count per level, the tasks due
  today, and how many wait to move. Below, notes without a pair that hold 20 or more
  parked tasks. A level counts every open task of that priority in the file, nested and
  due ones too, because the card will count the same way.
- **`check`**: errors are an unsound pair (its `PairProblem` code) and `in_both_notes`.
  Warnings are `two_priorities`, a task the engine refuses, and a task in the wrong
  note. The last one is normal until the next run. Exit 1 only on errors.

Register the group like `bob areas`: `runner.rs` under Vault, `native.rs`,
`completion/tree.rs`, and `catalog/table.rs`, where `sync` previews first.

## 7. Tests

- **Placement:** a table with each rule, each lane, both notes, unknown and double
  priorities, priority in code, fresh today or yesterday, and the day after the date.
- **Groups:** order, ties, empty groups, a missing `## Tasks`, prose in a group, an
  authored heading, CRLF, and no final newline.
- **Property test:** for random pairs, no line is lost or doubled, and a second plan is
  empty.
- **Engine:** `WithinPair` in both directions, with a closed project, a blocked project,
  a child `sase` block, subtasks, and links from `done/`, a daily note and a reference
  note. `bob task move` into an idea note is still refused.
- **Copies:** an exact copy is finished. A copy with one changed character, or with only
  the ID in common, stays and is listed.
- **Command** (`tests/cli/ideas.rs`, scratch Git vaults):
  - both directions at once give one commit, and a second run gives none;
  - `bob task reconcile` after a sync has nothing to change;
  - a run killed after each write (`BOB_VAULT_REWRITE_TEST_DIE_AFTER`) leaves the next
    run with every task exactly once;
  - a run with nothing to do takes no lock and writes nothing;
  - `--settle`, the brake at 25 and 26, `--max`, each row of the machine table, and a
    preview on a server;
  - a pair without the owner's key moves nothing, and `check` names it.
- **Scale:** on a scratch copy of the live vault, give `bob` and `sase` a pair by hand.
  Run `sync -n`, `sync -m 200`, and `sync` again. Record the times and counts on the
  bead, and check that every task still exists once. About 70 and 78 should move. Delete
  the copy.

## 8. Docs

- `docs/idea-notes.md`: make "Where a task lives" current, add groups, `bob ideas`, the
  safety rules and the reason codes, and correct "What works today".
- `docs/reference/json-outputs.md`: three rows. `docs/reference/cli/ideas.md` comes from
  `just docs-gen`; add it to `mkdocs.yml`.
- `docs/task-move.md`: one line saying that `bob ideas sync` is the only way in.

## Order of work

1. Placement and groups with their tests.
2. `WithinPair` and the planner.
3. `sync`, then `list` and `check`.
4. Docs, the scale run, and the full check.

## Finish

Run `sase tool run check` and `just docs-check` through `/sase_monitor`. Run
`sase bead epic-symbols bob-cli-1bq.1.10` and resolve anything it lists. Then close only
`bob-cli-1bq.1.10`, with a note of what was verified. Record follow-ups as
`PROPOSED FOLLOW-UP:` notes. The commit is `feat(idea-notes)`, with no `!`.

## Risks

- **An edit between a crash and the next sync.** If a written note changes in that gap,
  Bob refuses to roll back (`recovery_pending`) and vault sync stops until someone
  looks. That is today's rule for every rewrite, and no copy is lost.
- **A topic is not remembered.** A task from an authored heading in the main note comes
  home to `## Tasks`. The docs say so.
- **`lifecycle` and `pickers` are being built now.** They touch projects and capture,
  not these files, apart from the command tables. Rebase before the final check.

## Governing decisions

- `decisions:task-status-is-derived` and `decisions:task-lanes-are-sticky`: the mover
  reads status. Only the shared local settle may set one, as in every task move.
- `decisions:servers-queue-note-writes`: the enrolled machine is the one that moves.
- `decisions:sync-merges-task-blocks`: edits made elsewhere during a move merge by task,
  and a doubled task is reported, not guessed about.
- `decisions:lane-sections-follow-the-lanes`: lane groups stay in the main note.
- `decisions:walk-landings-take-half-a-second`: nothing here runs during an answer.
