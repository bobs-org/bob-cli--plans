---
tier: tale
title: Finish and land the live updates for Bob tasks
goal:
  Archived tasks with files no longer keep live updates busy, the tests that the epic
  broke pass again, the Mac runs the new plugin or the open point is recorded, and
  bob-cli-16u.1 is closed.
size: medium
proposed_by: bbugyi200.athena.bob-cli-16u.1.land
proposed_with: claude/opus
bead: bob-cli-16u.1
status: done
---

- **PARENT:**
  [202612/bob_task_live_updates.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/bob_task_live_updates.md)
- **BEAD:**
  [bob-cli-16u.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-16u/bob-cli-16u.1.md)
- **AGENTS:**
  - [bbugyi200.athena.bob-cli-16u.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-16u.1.land.md)
- **COMMITS:**
  - [392f904](https://github.com/bobs-org/sase-bob/commit/392f904d1fabcc05802df010cd3b45201eeb8617)
    — fix(dispatch): keep fresh grants, and let archived tasks with files rest

# Finish and land the live updates for Bob tasks

**bob-cli-16u.1** · All 14 phases are closed, and both servers run live updates and the
short lane without errors. The land agent read every phase note, the commits in five
repositories, and the CI runs, and found six things that this epic still has to fix.
None needs a new design. The last step closes the epic.

| #   | Repository | What is left                                                             | Found in       |
| --- | ---------- | ------------------------------------------------------------------------ | -------------- |
| 1   | sase-bob   | An archived task with a file is tried again every minute, for good       | `.14` note 6   |
| 2   | sase-bob   | 8 tests broke when SASE's admission pass began to ask for the job's name | landing        |
| 3   | sase-bob   | A test helper can open the real dispatch ledger                          | landing, `.11` |
| 4   | bob-cli    | The Conflict Card can show a held claim as if it undid an edit           | `.5` note 1    |
| 5   | sase       | The pinned sase-core does not know the `mutable` mark                    | `.4` note 4    |
| 6   | the Mac    | Nobody confirmed that it has the new Bob Ledger Tools                    | `.12`, `.13`   |

This follows `decisions:task-text-stays-live-on-its-bead`,
`decisions:queued-claims-land-on-edited-tasks`, `decisions:machine-owns-agent-request`
and `decisions:bob-cli-releases-ride-a-daily-train`. It changes none of them, and no
memory note.

## Rules

- Open sase-bob, sase, sase-core and bob-plugins with `/sase_repo`, and read each
  `AGENTS.md` that it names.
- Never write to `~/.sase/bob_sase` or the vault. Put every new test file **inside**
  sase-bob's `tests/`. Only `tests/conftest.py` keeps a test away from the real ledger.
  A scratch test of the land agent ran from another folder and wrote a fake request
  there (see the epic's note 1).
- Give sase-bob a source-built `.venv`, as its README says (`SASE_PYTHON_PATH`,
  `SASE_RUST_CORE_PATH`, then `just install-venv`). Never run `just install` or
  `just install-dev`.
- Work test first: see each new test fail before you fix the code.

## 1. Archived tasks with files (sase-bob)

`UpdateDesk._news` in `src/bob_sase/live_updates.py` calls `project_task` before it
looks at the lane. That reads every picture and file of the task. Bob refuses such a
read for a task in `done/` (`task_not_found`), `_draft_rules` turns the refusal into
`_Later`, and the next tick starts over. The land agent reproduced both results:

- while the run goes on, every tick counts one `deferred`, without end;
- after the run returned, `unsent()` answers `None` each time, so the number of missed
  changes is never decided.

A done task sends nothing anyway. So decide that from the lane, before anything is
rendered or read. Keep what `_follow` does when `writing_digest` is set: a write that
was interrupted still has to finish, and it uses the text that the bead has.

Tests in `tests/test_live_reach.py`, each for a run that goes on and for one that
returned: a task with an image, marked done and moved with `vault.archive`, whose agent
note link follows (`world.vault.claims[BEAD]["task"] = moved`), and a fake Bob that
refuses files for a `done/` locator. No tick may count `deferred`, the done note goes
out once, and a returned run gets `missed == 0`. Keep the tests for reopened tasks
green.

## 2. Tests that SASE changes broke (sase-bob)

- `run_approved_launch_admission` reads `runtime.name` since sase 51d4d8e8c5, which is
  this epic's `admit` phase. Give the stand-ins a name: the `SimpleNamespace` in
  `_Triage.run` in `tests/test_grant_harvest.py`, and `_AdmissionRuntime` in
  `tests/e2e/real_sase_authority.py`, which `real_sase_research.py` uses too.
- `test_real_bindings_approved_plan_incident_replay` patches
  `default_agent_artifact_index_path` and `projects_root` on
  `sase.agent.host_completion`. Since sase d8810836ff the index query lives in
  `sase.agent._host_completion_history`. Patch the names where they are used now, as
  sase's own `tests/_host_completion_real.py` does.

`tests/test_grant_harvest.py` then passes completely. Run
`tests/e2e/test_real_sase_authority.py` and `tests/e2e/test_real_sase_live.py` as
`tests/e2e/README.md` describes, with the installed `bob` as `BOB_E2E_BIN`. If an
authority test fails for another reason, compare it with sase-bob 20bbfc9 before you
call it known.

## 3. Keep the test world out of the real ledger (sase-bob)

`World` in `tests/fakes/tick_world.py` runs whole ticks on whatever ledger `SASE_HOME`
names. Without the fixture in `tests/conftest.py` that is the real one, and this has
gone wrong twice in two days. Let `World.__init__` raise when `ledger_path()` lies under
`~/.sase` of the real home, before anything is opened. Test it with `SASE_HOME` unset,
and make sure that this test itself opens nothing.

## 4. The preview of a held claim (bob-cli)

`held()` in `src/native/conflicts/report.rs` shows the change as a diff between the task
now and the text that the claim was queued with. A version 2 claim keeps edits. When it
is held for another reason, for example because another agent was linked, and the task
was edited too, the diff reads as if the claim would undo the edit.

For a claim that takes edits and cannot be made now, show what the claim itself does:
the difference between its own `before` and `after`. A claim that can be made, version 1
claims, and every other kind of change stay as they are. Add a case to
`tests/cli/agents_queue.rs`, beside the one that expects "The task got another agent
before athena's change arrived": an edited task, a held version 2 claim, and no removed
line with the edited words. If `docs/vault-git-sync.md` describes this preview, correct
it.

## 5. The core pin (sase)

Run `just ratchet-core-revision`. The pin has to be 094cbc3d or later. The open ratchet
pull request 319 proposes the same step. Its one test failure is
`test_jk_navigation_does_not_stat_or_parse_config`, which has nothing to do with the
core. Leave that pull request alone; its job updates it.

## 6. The Mac

`bob plugins sync` was never run on the Mac for this epic, because the Mac was asleep.
Both servers write a quiet agent's heartbeat only every 10 minutes now, so with the old
plugin Obsidian on the Mac shows such agents as "Checking", and an edit there waits for
the regular sync. Read `tailnet.md` with `/sase_memory_read` first.

1. Try `ssh -o ConnectTimeout=10 mac true`. If it answers, run `bob plugins sync` there
   without `-F`, and confirm that
   `~/bob/.obsidian/plugins/bob-ledger-tools/manifest.json` says 1.217.0 or later.
   Obsidian needs a reload after that; tell Bryan so.
2. If it does not answer, do not wait for it. Try once more right before the closeout.
   If it is still away, take the `partial` branch below.

## Checks

- sase-bob: `sase tool run check`. Its main is red for reasons that other beads track
  (bob-cli-126, bob-cli-132, bob-cli-11a, bob-cli-11q). On athena, 1fd077a with sase
  d8810836ff had 75 failures and errors in `test_harvest.py`, 10 in `test_reactions.py`,
  2 in `test_draft.py`, 6 in `test_macro_workflow.py`, and 3 in `test_grant_harvest.py`.
  CI has one more in `test_handoff.py` and none in `test_macro_workflow.py`. The 3 in
  `test_grant_harvest.py` must be gone, and nothing new may fail.
- bob-cli: `sase tool run check`, and `just docs-check` if a page changed.
- sase: `sase tool run check`.
- Do not run `just check-full`.

## Close the epic

Do this in the same turn as the last code. It must not wait for a commit, a push, or CI.

1. Run `sase bob dispatch status` and `sase bob doctor` on athena and on apollo. Read
   only. If gate `custom-788ff14a-4d43-429d-bb3e-9c83607e22cf` was approved, athena no
   longer shows `held 1`. If nobody has answered it, leave it and say so. If there are
   starts from a tag by now, report their times against the target (half within 90
   seconds, nine in ten within 2 minutes).
2. The follow-ups are filed already; the epic's notes list them. File only what you find
   yourself.
3. `sase bead epic-symbols bob-cli-16u.1` was empty at the landing. If it lists anything
   now, resolve it.
4. Record the return of the sponsoring task. When the Mac has the plugin:

   ```bash
   sase bead return bob-cli-16u -o done \
     -s 'Task edits update the bead and remind its agent once; tagged tasks start in minutes; claims land on edited tasks' \
     -v 'Edit a running task: the chip shows a pencil until the agent reads it. sase bob dispatch status shows start times; bob conflicts stays empty' \
     -e plan:202612/bob_task_live_updates.md \
     -e research:202612/bob_task_live_updates/bob_task_live_updates__final.md
   ```

   When it does not, use `-o partial` with the same evidence, and let the summary say
   that the Mac still needs `bob plugins sync` and an Obsidian reload.

5. Close the epic, and never use `--force`:
   `sase bead close bob-cli-16u.1 --note "<what the land agent and you verified>"`. Name
   in the note what has not been seen live yet: a real edit that reaches an agent, start
   times from real tags, and a lane run woken by a vault sync.
6. Run `just symvision` if bob-cli has that recipe.
7. Set `status: done` in the frontmatter of the epic's plan,
   `plan:202612/bob_task_live_updates.md` (`sase bead read bob-cli-16u.1` prints its
   path).
8. Read bob-cli-16u again. After a `done` return it may have closed together with the
   epic. If not, close it with
   `sase bead close bob-cli-16u --note "<what was verified>"`. After a `partial` return
   leave it open, with a note that names the two steps left on the Mac.

Tell Bryan at the end: what was fixed, the state of each machine, whether the gate about
the fake request still waits, and that the fixes in sase-bob reach the servers with
their next `sase update`.
