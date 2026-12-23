---
tier: tale
size: medium
title: Close the last gaps in the task TODO epic and land it
goal:
  "Every Bob command that can make a live #agent request asks about the task's TODOs
  first, an agent that claims a task is told about them, and epic bob-cli-13p is closed."
proposed_by: bbugyi200.apollo.bob-cli-13p.land
proposed_with: claude/opus
bead: bob-cli-13p
status: done
---

- **PARENT:**
  [202612/task_todos_2.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_todos_2.md)
- **BEAD:**
  [bob-cli-13p](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-13p/README.md)
- **AGENTS:**
  - [bbugyi200.apollo.bob-cli-13p.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-13p.land.md)
- **COMMITS:**
  - [f43c487](https://github.com/bobs-org/bob-plugins/commit/f43c487ba4b66e446bde39ce0c2c4edab02d278d)
    — feat(bank): ask on the Bank Flag Card before arming a task with TODOs

# Close The Last Gaps In The Task TODO Epic And Land It

Epic `bob-cli-13p` ("Show and guard unfinished TODOs in Bob tasks") is built: all 11
phases are closed and verified. The landing review found four gaps. This tale fixes them
and then closes the epic. Do only what is written here. The follow-up triage is finished
and recorded on the epic.

The contract is `docs/task-todos.md`. Read it first. The rules that govern this work:

- `decisions:task-todos-ask-but-never-block`: a deliberate Bob write that newly arms a
  task with a TODO asks once, before it writes. The answer covers exactly the tasks and
  markers shown. A TODO changes nothing else.
- `decisions:machine-owns-agent-request`: a signed agent may not add `#agent` itself.
- `decisions:flagged-bank-rows-link-to-flag-tasks`: what `bob bank flag` and the Bank
  Flag Card do today. Rows, links, defaults and overlap rules stay as they are.
- `decisions:q-and-ctrl-bracket-mirror-esc`: close keys of the card.
- `decisions:bob-cli-releases-ride-a-daily-train`: no version or changelog edits; a
  contract break is marked with `!`.

No memory note changes. The decision and glossary notes for this epic already cover the
new command, because they speak of every command that can arm a task.

Open the other repositories (`bob-plugins`, `gh:bobs-org/sase-bob`, the `plans` sidecar)
with `/sase_repo`, and work only in the paths it prints.

## 1. Let `just check` pass

`src/native/vault_block_merge/mod.rs` re-exports `Neighbors`, which nothing uses, so
clippy fails on master. If it is still there, drop that one name from the
`pub(super) use find::{…}` list. It came from `d9e410f80` (epic `bob-cli-13q.1`), not
from this epic.

## 2. `bob bank flag` asks before it arms a task

Today `bob bank flag ROW -t 'Call the bank #agent TODO: which card?'` writes a live
request with no question. An append can do it too: when the task still has its generated
title, a new note rewrites that title, and the note can contain `#agent`. The command
also lacks the signed-agent refusal that every other writer has.

### Command

In `src/native/bank/cli.rs` (`build_cli_flag`, `execute_flag`, `flag_error`) and
`src/native/bank/flag.rs` (`FlagPlan`, `to_json`), using
`src/native/task_split/command.rs` and `src/native/projects/gesture.rs` as models:

1. After `flag::plan` succeeds, for dry runs and real runs alike, call
   `agent_tags::refuse_added_for_agent_with_settings` over every planned file's before
   and after text. Report it as `agent_tags::AGENT_REQUEST_REFUSED`, with exit code 2
   like the command's other refusals. It comes before the TODO question.
2. Build the report with `confirm::landed_report`, gesture `ArmGesture::Arm`, for the
   one task the plan creates or appends to (`task_path`, `task_line`; note that
   `task_line` is 1-based and `Landed::line_index` is 0-based).
   - A created task is `TaskOrigin::New { name: None }`. Its `flag-…` ID is random, so
     it must not reach the digest: a dry run and the real run must agree.
   - An append uses `confirm::existing_task` on the note as it was before the write, so
     a task that was already armed never asks.
3. Add `-A, --agent-todos DIGEST` with `confirm::digest_arg()`, sorted into the options.
4. A dry run adds `agent_todo` to its JSON, and prints the card with
   `confirm::print_block` in human output. It still exits 0.
5. A real run without the matching digest writes nothing and exits 1 with
   `agent_todo_confirmation_required` or `agent_todo_confirmation_mismatch`. In JSON,
   `agent_todo` sits beside `error`. A matching digest writes. A digest that is not
   needed is ignored, as in the other commands.
6. The `confirm` line comes from `RerunLine`: vault, append, note, route, title, format,
   then the selectors. For `-i FILE` it names the file by absolute path. For `-i -` it
   prints `--input -`, and the docs say to pipe the same JSON in again.

The plan is computed once and `execute_apply` writes exactly that plan, so checking the
digest against the plan is enough. Do not add a second check inside the lock.

Add the option to `src/native/completion/kinds.rs`, and say in the command's long help
and examples when it asks.

### Tests

In `tests/cli/bank.rs`, or beside `tests/cli/task_writes_agent_todos.rs` if that is the
better fit:

- a new task with `#agent` and a TODO: the dry run shows the card, the real run refuses
  and leaves every file byte-identical, and the printed `confirm` line then works;
- two dry runs give the same digest although the task ID differs;
- a changed marker is a mismatch;
- `#agent` without a TODO, and a TODO without `#agent`, do not ask;
- an append that rewrites the generated title to include `#agent` asks; an append to a
  task that is already armed does not, even when the note adds a TODO;
- a request through `-i -` and through `-i FILE`;
- a signed agent is refused first, in a dry run too.

### Bank Flag Card

In `bob-plugins`, plugin `bob-ledger-tools`:

- `bankFlagDecodeResponse` (`src/241oa-plugin-bank-flag-model.js`) drops everything but
  the error. Pass a well-formed `agent_todo` through as `agentTodo`.
- `bankFlagCommit` (`src/241oc-plugin-bank-flag-mixin.js`) runs without a digest first.
  When the answer carries `agentTodo`, ask through the navigation plugin's
  `api.agentTodoGuard.confirmReport(report, { gesture, openingKeys })`, then rerun with
  `-A <digest>`. A mismatch asks again with the new report. Copy the loop of
  `reopenThroughBob` in `task-status-cycler/src/144b-plugin-agent-todo-reopen.js`,
  including its notice when the guard is missing.
- Declining leaves the Bank Flag Card open with everything typed still in it, and writes
  nothing. The keys that opened the question must not answer it.
- Send the same envelope on the rerun, with its original `expect` hash. If the note
  changed meanwhile, bob's own stale refusal shows.
- An older bob never sends `agent_todo`, so nothing changes there.

Extend `scripts/test-ledger-tools-bank-flag.cjs` (or a sibling file) for ask, approve,
decline, mismatch and a missing guard. Rebuild with `npm run build`; never edit a built
`main.js` by hand.

### Docs

`docs/bank.md` (synopsis, the `flag` section, exit codes, JSON), the JSON reference page
that covers `bank flag`, and one row in the "Asking from a command" table of
`docs/task-todos.md`. Run `just docs-gen` for `docs/reference/cli/bank.md`. In
`bob-plugins`, one sentence in the ledger tools page about the question.

## 3. `sase bob claim` tells the agent about the TODOs

A dispatched worker's prompt says how many TODOs the task has. An agent that runs
`sase bob claim` itself gets the delivery instructions without that line.

In `sase-bob`, give `_delivery_instructions` in `src/bob_sase/claim.py` the request's
`todo_count`, and have it include `todo_instructions(count, question=question)` from
`prompt.py`. Both callers have the request. `render_prompt_part` already adds the same
line whenever it is handed delivery instructions, so limit that branch to `ask_return`.
A prompt must contain the line exactly once, for macro claims and dispatches alike. An
agent that does not own the delivery still gets nothing, and zero TODOs still print
nothing.

Test in `tests/test_claim.py`, `tests/test_prompt_and_journal.py` and
`tests/test_macro_steps.py`: one TODO, several, none, a question task, a non-owner, and
exactly one line in a macro prompt. Update `docs/dispatch.md` and whichever of
`docs/macro.md` and `docs/commands.md` describes claim output.

Run its check against a source checkout of sase (`SASE_PYTHON_PATH` and
`SASE_RUST_CORE_PATH`, then `just install-venv`; see its README), because the default
environment is red (`bob-cli-11m`). Its main branch also has older failures, tracked by
`bob-cli-11a`, `bob-cli-11q`, `bob-cli-126`, `bob-cli-127` and `bob-cli-132`. Compare
the failing test names with an unmodified tree and add none.

## 4. `bob conflicts` mentions the TODOs

`bob conflicts` landed while the epic was under way. Putting back a set-aside `#agent`
task is a deliberate choice that already warns "Asks an agent to do it again" or "Asks
an agent to do it". It stays a warning: the task was already a live request, so no new
question.

In `src/native/conflicts/report.rs`, add the number of TODOs in the tasks that ask for
an agent: `Asks an agent to do it again, with 2 TODOs` (`1 TODO` for one). Use the
shared detector, not a new one. Without TODOs, or when they cannot be counted, the text
stays exactly as it is.

Extend the test near "Asks an agent to do it again" in `tests/cli/conflict_answers.rs`.
Add "putting back a change that sync set aside" to the "No" row for sync in the "When
Bob asks" table of `docs/task-todos.md`, and mention the count where `docs/conflicts.md`
explains `warning`.

## 5. Keep the acceptance test

The end-to-end test that phase 11 ran is only an attachment. Read it with
`sase artifact read file:explicit:46e3e4c341966a02387d07c4 "<reason>"`.

Commit it to `bob-plugins` as `scripts/obsidian-agent-todos-e2e.cjs`, with the groups
`gestures`, `flow`, `bob` and `prj`. Leave out the `probe` and `trace` groups and the
debug logging. It builds on `scripts/obsidian-task-reqs-e2e.cjs`; replace
machine-specific paths with options or environment variables, like the scripts beside
it. Add one case to it: the Bank Flag Card asks, and declining keeps the card open.

Describe it in `docs/develop/validation.md` next to "Task TODO marks e2e". It needs
Obsidian and `xvfb-run`, which `athena` has and `apollo` does not. Run it there once
against a scratch vault, never the live one. If athena cannot be reached, commit the
script anyway and say in the close note that this version was not run.

## 6. Check everything

Run independent checks side by side, and long ones through `/sase_monitor`.

- bob-cli: `just check` and `just docs-check`. Do not run `just check-full`.
- bob-plugins: `npm run build`, `npm run test:unit`, `npm run test:perf`,
  `npm run validate`, `npm run docs:check`. The fixture test that shells out to cargo
  can time out while bob compiles (`bob-cli-10f`); rerun it alone.
- sase-bob: `sase tool run check`, judged as described in section 3.
- When the plugin checks pass, run `bob plugins sync`. If it refuses, report why. Never
  pass `-F`.

Mark the bob-cli commit as breaking with `!`: `bob bank flag` can now refuse a write
that it used to make. Name `bob-cli-13p` in the commit messages.

## 7. Close the epic

Do this in the same turn as the final code. Do not wait for a commit SHA, a push or CI.

1. `sase bead epic-symbols bob-cli-13p`. It listed nothing at review. If an entry has
   appeared, wire the symbol up, make it private or delete it. Re-key it only to a bead
   that is still open and needs it.
2. `sase bead close bob-cli-13p --note "<verification>"`. Say what sections 1 to 6
   changed, which checks ran and their results, which did not run, and that the
   follow-up triage is in the epic's landing review note. Never use `--force`. If the
   close is refused, fix the reason it gives and close again.
3. Run `just symvision` if the justfile has that recipe. It had none at review.
4. Set `status: done` in the frontmatter of the epic's plan file,
   `202612/task_todos_2.md` in the `plans` sidecar (the PLAN path that
   `sase bead read bob-cli-13p` shows).
5. The epic has no parent bead, so nothing else needs closing.

In the final report, tell Bryan what still needs installing before the feature works
everywhere: `just install` for bob on apollo, athena and the Mac, `bob plugins sync` on
athena and the Mac, a new Bob Mac Capture build, and `git pull` for sase-bob on apollo.
Check each one before saying it, because some may have been done by then.
