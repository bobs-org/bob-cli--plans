---
tier: tale
title: Close the last gaps in question tasks and land the epic
goal: "A question keeps its type when it moves, a merge into a question adopts the
  answer, agents can answer on a server while its claim is still queued, both test
  suites pass on every machine, and epic bob-cli-13r.1 is closed.

  "
size: medium
decisions:
  memory_sase_block_zone:
    ask: Correct the zone number in the SASE Block glossary entry?
    default: true
    memory:
      - glossary:sase-block
    corrects:
      "`#task` in Zone 3 (after managed links, before any [[task-requirement]])."
    answer: true
proposed_by: bbugyi200.athena.bob-cli-13r.1.land
proposed_with: claude/opus
bead: bob-cli-13r.1
decided_by: auto
status: done
---

- **PARENT:**
  [202612/question_tasks.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/question_tasks.md)
- **BEAD:**
  [bob-cli-13r.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-13r/bob-cli-13r.1.md)
- **AGENTS:**
  - [bbugyi200.athena.bob-cli-13r.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-13r.1.land.md)
- **COMMITS:**
  - [bc37a7d](https://github.com/bobs-org/bob-plugins/commit/bc37a7d06d551bc41bea772a89bb8d1f44ee6579)
    — test: keep the user's bob config out of unit and perf tests

# Plan: Close the last gaps in question tasks and land the epic

All 15 phases of epic `bob-cli-13r.1` landed, and question tasks are on for athena,
apollo and the Mac. The land agent read every bead note and commit and ran the whole
flow in a scratch vault. This plan covers what it found missing. The coder also closes
the epic, because nothing resumes the landing afterwards.

## What was checked, and what is wrong

The main flow works with the installed `bob` built from `0ad02d157`: an unanswered close
is refused, an agent's answer is signed, an agent cannot file, one draft files and
closes, and `bob questions check` is clean on the live vault. These gaps remain:

| Gap                                                                                                                                                                | Evidence                                                                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **A moved question escapes the rule.** A question typed only by its note loses the type in `bob task move` and in capture moves                                    | In a scratch vault, `@asks+next > @home` and then `!home:next` finished it with no answer                                                                                                     |
| **A merge never adopts an answer.** `target_is_question` is `false` at all three production call sites                                                             | `bob task merge --into dev:port dev:other --dry-run` reports `1 note copied` for a question with no answer                                                                                    |
| **An agent on a server cannot answer while the Mac sleeps.** `bob questions` reads the plain files, but a queued claim keeps the task's block ID in the note queue | Read in `src/native/questions/vault.rs`: it resolves against the file, and `sase bob answer` passes the queued ID. The queue is not switched on yet; epic `bob-cli-13q.1` is about to do that |
| **The macOS test `question_filing::check_lists_what_filing_can_repair` always fails**                                                                              | Note 3 on `bob-cli-13r.1`. It blocks the release train                                                                                                                                        |
| **Six bob-plugins unit tests fail**                                                                                                                                | Note 2 on `bob-cli-13r.1`. The tests read the real `~/.config/bob/config.yml`, which now turns questions on. With an empty `XDG_CONFIG_HOME` the whole suite passes: 14,203 tests, 0 failures |
| **Two texts are out of date, and `-t` skips the archive**                                                                                                          | Notes 3 and 4 on `bob-cli-13r.1.12`                                                                                                                                                           |

Note 1 on the epic, the SASE startup import budget, is already fixed by sase
`1c129621e7`: the footprint is 11,365,599 bytes against a cap of 11,366,949.

## Rules

- `docs/questions.md` is the contract. Change it in the same commit as the behavior.
- Without a `questions:` block every command must behave as it does today. Each behavior
  change below needs a test for that.
- Use scratch vaults and fixtures, never the live vault.
- Never edit versions or `CHANGELOG.md`
  (`decisions:bob-cli-releases-ride-a-daily-train`).
- Open bob-plugins with `/sase_repo`.

Governing decisions: `decisions:questions-file-before-done`,
`decisions:servers-queue-note-writes`, `decisions:sync-merges-task-blocks`,
`decisions:machine-owns-agent-request` and
`decisions:capture-keystrokes-have-latency-budgets`.

## 1. Keep the type when a question moves (bob-cli)

`plan_task_move` in `src/native/task_move/plan.rs` is the one planner behind
`bob task move`, capture moves, inbox routes, restores, project notes, Gmail and
reference moves. Put the rule there, so that every caller gets it.

- For each `#task` line in a moved block, nested subtasks included: when it is a
  question where it is, would not be one in the destination, and has no type of its own,
  write `[type:: QUESTION]` with `set_task_theme`. Use the shared predicate in
  `src/native/questions.rs`.
- Leave every other line byte for byte as it is.
- `compute_move_relocation` in `src/native/task_move/command.rs` looks at the old line,
  so it would still treat the task as untyped. Make it see the written type: a question
  that keeps its type keeps its place in today's Pomodoros.
- `bob task archive` uses another path and needs no change: `bob questions check`
  already lists an archived question whose type came from its note.
- Obsidian already does this (`docs/question-tasks.md` in bob-plugins), so both sides
  must write the same bytes.

Remove the sentence in `docs/questions.md` that says a move in an earlier run frees a
question, and update `docs/task-move.md`.

**Tests:** in `tests/cli/question_closing.rs`, move with `bob task move` and with a
capture move, then close in a second run: refused before filing, accepted after. Cover a
subtask, a task with its own type, and a destination that already makes it a question.

## 2. Let a question adopt an answer in a merge (bob-cli)

- Set `target_is_question` from the shared predicate in
  `src/native/task_merge/command.rs`, `src/native/capture/relations_merge.rs` and
  `src/native/capture/transfer.rs`. The capture sites must use the target's staged line,
  so that a target typed or created in the same draft counts. Drawers and sections never
  adopt.
- Load the config at most once per run, and only when a source holds an answer, so
  ordinary merges cost nothing extra while typing.
- In `src/native/capture_complete/transfer_assist.rs`, leave the adopted answer out of
  the moved-note count when the draft already names a question as its target. Before a
  target is named, the count stays as it is.
- Drop "No merge gesture recognizes question tasks yet, so today every answer is copied
  as a note" from `docs/task-merge.md`.

**Tests:** one CLI test for each of the three sites, plus a target that has its own
answer and an ordinary target.

## 3. Answer on a server while its claim is queued (bob-cli)

On a host in `notes.servers`, a claim and its new block ID wait in the note queue until
the enrolled Mac syncs. Answers stay direct writes there, as
`decisions:servers-queue-note-writes` says; only finding the task changes.

- Open the vault for `bob questions` the way `src/native/agents/cli.rs` does. Readers
  settle an unfinished write and read with the queue. Writers take the lock, finish what
  a crash left behind, and then read with the queue.
- Resolve the locator against the notes with everything queued in them. Then map the
  task to its own line in the file with `Notes::file_line`, and plan and write from the
  file's bytes. **Never write the projected text to a note.**
- `answer` and `list -t` then work with the queued ID. After the Mac has synced, the
  same `answer` call reports `unchanged`.
- `file` gives a task without an ID a new one, which would collide with the queued ID.
  When the file's task has no ID but the queue gives it one, refuse with the existing
  `note_queue_pending` code (exit 1).
- A held change must report `note_queue_pending` too, not `task_not_found`.

Update `docs/questions.md` (Writing an answer and the refusal tables) and the queued
section of `docs/agents.md`.

**Tests:** next to `tests/cli/agents_queue.rs`, using its `Fleet`. Anchor and claim a
question on athena, answer it there as an agent, and check that the file holds the
answer and no ID. Then sync athena, the Mac and athena again. The Mac's note must hold
the ID, the agent link, the pickup log and the answer in its zone, with no open
conflict. Cover two equal tasks where only the second is claimed.

## 4. Small fixes (bob-cli)

- **macOS test:** in `tests/cli/question_filing.rs`, build the expected editor path from
  `bob.path("asks.md")` without `fs::canonicalize`. `bob` prints the path it was given,
  and on a Mac the canonical one starts with `/private`.
- **`bob questions list -t`:** use `resolve_question_anywhere`, so that it finds
  archived questions as `file` and `check` do. Remove the sentence in
  `docs/questions.md` that says it does not, and add a test.
- **`bob capture --help`:** the `!note:block-id` text in `src/native/capture/cli.rs`
  says the item takes no children. Add the exception for answer, topic, title and detail
  bullets under a question.
- **Writers list:** add `bob conflicts` to the second table under "Every command that
  finishes tasks" in `docs/questions.md`. It only puts back a version that was already
  saved on another device, as `bob vault-sync` does, and `bob questions check` finds a
  close that was never filed.
- Run `just docs-gen` afterwards.

## 5. Keep the real config out of plugin tests (bob-plugins)

- In `scripts/hermetic-bob-env.cjs`, point `XDG_CONFIG_HOME` at an empty temporary
  folder, next to the state folder it already makes.
- Extend `scripts/test-hermetic-bob-env.cjs` to check it, including when the shell
  exports another value.
- Tests that need a config already set their own. Fix any that relied on the real one.
- Run `npm ci` first in a fresh checkout. Run `bob plugins sync` afterwards, as that
  repository's `AGENTS.md` asks, and never pass `-F`.

## 6. Memory

> [!decision] memory_sase_block_zone Change "Zone 3" to "Zone 4" in the SASE Block
> glossary entry, and nothing else in it. Follow `/sase_memory_write` and republish with
> `sase memory init`.

No other memory note changes. The `bob-cli-13r.1.12` proposal to mark
`decisions:open-pomodoro-names-follow-task-links` partly superseded is declined: that
record already says MEET entries never rename, and the new record names the exception
and links to it.

## 7. Verify

- bob-cli: `just check` and `just docs-check`. Do not run `just check-full`.
- bob-plugins: `npm run test:unit`, `npm run validate` and `npm run docs:check`, without
  setting `XDG_CONFIG_HOME` by hand.
- Benchmark a capture move and a merge preview before and after with
  `scripts/dev/bench_capture`. State the result in the commit message, and add it to
  `docs/develop/capture-performance.md` if a lane moved.
- In a scratch vault with the new build, ask, answer as an agent, move, close, reopen,
  close again, archive and check. One record must remain and the check must be clean.
- Run `bob questions check` on the live vault. It is read-only.

## 8. Close the epic

Do this in the same turn as the code. Do not wait for this work's own commit, push or CI
result. The follow-ups are already sorted and recorded on `bob-cli-13r.1`; file nothing
for them again.

1. `sase bead epic-symbols bob-cli-13r.1` listed nothing on 2026-12-23. If it lists an
   entry now, resolve the symbol, or re-key its line to an open bead that still needs
   it.
2. Record the return on the sponsoring task:

   ```sh
   sase bead return bob-cli-13r -o done \
     -s "Question tasks: one answer bullet, filed as a linked record before Done; agents use sase bob answer" \
     -v "Add a #question task, press Ctrl+Enter, answer it and pick a topic; the task closes and links to its new record in the question album" \
     -e plan:202612/question_tasks.md \
     -e research:202612/question_tasks_answer_then_file/question_tasks_answer_then_file__final.md
   ```

3. `sase bead close bob-cli-13r.1 --note "<what sections 1 to 7 verified>"`. Never use
   `--force` to make it succeed.
4. Run `just symvision` if the recipe exists. bob-cli's justfile had none on 2026-12-23;
   say so in the final response in that case.
5. Set `status: done` in the frontmatter of the epic's plan file, the PLAN path that
   `sase bead read bob-cli-13r.1` prints (`plan:202612/question_tasks.md`).
6. Read the parent task `bob-cli-13r`. It has `close_on_delegated_child`, so step 3
   normally closes it once the return exists. If it is still open, check its three
   requirements against what landed and close it with
   `sase bead close bob-cli-13r --note "<what you verified>"`. It has no parent, so the
   landing ends there.
