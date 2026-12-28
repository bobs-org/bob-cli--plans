---
tier: epic
title: A closed after link that finishes the waiting task
goal: 'When a task is finished through Bob, every open task linked to it with a "closed
  after" label finishes with it, or says why it stays open. Reports made by agents for
  Bob tasks get that label by default.

  '
decisions:
  canceled_target:
    ask:
      When the other task is cancelled with no replacement, what should happen to the
      tasks waiting on it?
    choices:
      open: They stay open, and the notice names them
      cancel: They are cancelled too, which marks an unread report as abandoned
    default: open
    why: Cancelled work can still leave a report worth reading, and only Bryan can tell
    answer: open
  question_reports:
    ask:
      Should a report that answers a question task keep a plain link instead of the
      closing label?
    choices:
      plain: Closing the question leaves its report open to read
      closing: Every report closes with the task that asked for it, questions included
    default: plain
    why: 6 of the 11 reports made for questions outlived the question
    answer: plain
  closed_after_record:
    ask: Add a decision record for the closed after rule and its limits?
    memory:
      - decisions:closed-after-links-close-the-waiting-task
    default: false
    answer: true
phases:
  - id: rule
    title: The label setting, the rule, and its shared test vectors
    depends_on: []
    size: medium
    description:
      "rule: add relations.close_after_labels, the shared replacement follower, a pure
      planner that decides which waiting tasks close or stay open and why, the
      close_after vectors, and docs section 25. Nothing calls the planner yet, and
      nothing changes for a vault without the setting."
  - id: close
    title: Capture and bob task close-after finish waiting tasks
    depends_on:
      - rule
    size: medium
    description:
      "close: run the planner once at the end of every capture batch and in bob task
      relate, add the bob task close-after command with a dry run and JSON, and show
      closed and held tasks in the preview, with before-and-after bench numbers."
  - id: agents
    title: Accept closes waiting tasks, and reports get the label
    depends_on:
      - rule
    size: medium
    description:
      "agents: make bob agents accept finish waiting tasks in its own locked change, and
      add highlights.report_task_relation so bob ref create -R labels a report's reading
      task, with a plain link for question tasks and bad settings."
  - id: words
    title: Say what the label does before it is added
    depends_on:
      - rule
    size: small
    description:
      "words: send the completes-later badge and the before-you-add sentences through
      capture-complete, relation_updates, and bob relations list, so every picker can
      show them without its own copy of the rule."
  - id: obsidian
    title: Obsidian closes finish waiting tasks and can undo it
    depends_on:
      - close
    size: medium
    description:
      "obsidian: add closeAfter to Bob Ledger Tools and call it from Task Status Cycler
      after a close has settled, with an in-memory check that skips ordinary closes, one
      calm notice, undo, and the three copies of the label policy brought up to date."
  - id: labels
    title: Obsidian pickers, chips, and the Agent Card show the effect
    depends_on:
      - obsidian
      - words
      - agents
    size: medium
    description:
      'labels: show the badge and sentences in the Obsidian label stage, read the link
      as "closes" on the other task, and tell Bryan on the Agent Card what accepting
      will also close.'
  - id: mac
    title: The Mac panel shows the badge and what closed
    depends_on:
      - close
      - words
    size: small
    description:
      "mac: add the completes-later badge to the relation card and show bob's closed and
      held lines in the capture preview, using bob's text as sent."
  - id: turn_on
    title: Turn the label on and check every route
    depends_on:
      - agents
      - labels
      - mac
    size: small
    description:
      "turn_on: once every machine runs the new bob and plugins, commit the closed after
      settings to the chezmoi config, describe the label, and check each closing route
      from end to end."
proposed_by: bbugyi200.apollo.bob-cli-195.plan
proposed_with: claude/opus
parent_bead: bob-cli-195
decided_by: reviewer
decided_via: tui
create_time: 2026-12-27 23:03:53
status: wip
---

- **PROMPT:**
  [prompts/202612/closed_after_links.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/closed_after_links.md)

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                                             | Why                                                                                         |
| ------------ | -------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| derives-from | [research:202612/closed_after_links/closed_after_links__final.md][1] | The lead report recommends this rule, its requirement changes, its wording, and its limits. |

[1]:
  https://github.com/bobs-org/bob-cli--research/blob/HEAD/202612/closed_after_links/closed_after_links__final.md

<!-- sase:links:end -->

# Plan: A closed after link that finishes the waiting task

## Goal

Bryan asked for a relation label that closes one task when another is closed, and for
reports made by agents to use it by default. The rule this epic builds is:

> When you finish a task in Bob, Bob also finishes each open task whose `closed after`
> links have now all been met.

Two names are used throughout. The **waiting task** carries the label on its LINKS line.
The **other task** is the one it links to. In "_Some report_ `closed after` _Build it_",
_Some report_ waits and _Build it_ is the other task.

The need is real: 38 of the 39 reports checked were closed _before_ the work they were
for, usually about a day earlier, because today every label that closes a task closes it
at once, when the link is added.

Source report: `research:202612/closed_after_links/closed_after_links__final.md`. It
recommends building this, and its design is the baseline here. It was written after this
work was launched, so Bryan has not necessarily read it. The changes he should know
about are repeated below.

## Changes to what was asked

| Asked for                                 | This plan                                                                              | Why                                                                                   |
| ----------------------------------------- | -------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| Close the source when the other is closed | Only when it is **done**. If it is cancelled, the waiting task stays open and is named | Cancelled work can leave a report worth reading (`canceled_target`)                   |
| —                                         | If the other task was replaced or merged, wait for its replacement                     | The work moved; it is not finished. Agent waits already follow replacements this way  |
| —                                         | With several `closed after` links, wait for all of them                                | Closing on the first would drop the others silently                                   |
| —                                         | Stay open, with a reason, when closing would need Bryan                                | A question needs an answer, a repeating task needs its next date, today's plan is his |
| —                                         | Adding the link never closes anything, even when the other task is already done        | A label that sometimes closes at once would be a second `implemented by`              |
| Label every report by default             | Reports for **question** tasks keep a plain link                                       | 6 of 11 question reports outlived the question (`question_reports`)                   |

## Where the code changes the report's design

These were checked against the current code. Follow this plan where the two differ.

1. **One pass at the end of a capture, not a hook beside `!`.** The report places the
   capture hook next to the successor pass in `capture/task_complete.rs`. That covers
   only `!`. A capture can also finish a task by closing a Pomodoro
   (`pomodoro_close.rs`), by a complete label (`relations_close.rs`), and by an offer's
   verdict. The hook goes at the end of batch planning in `capture/plan.rs`, after every
   write is staged and before mail detection and the question check. It finds newly
   finished tasks the way `capture/agent_waits.rs::completed_tasks` does.
2. **The current note filter would miss second steps.** `relation_sources.rs` keeps only
   notes that name the closed task, and stops early when no successor label is set or
   `link_unblocked` is off. A chain or a replacement needs notes that name the _next_
   task. Close-after picks its notes by label, in the same pass over the bytes, and
   depends on neither setting.
3. **In Obsidian it must run last.** `finalizeClosedTasks` also runs for cancels, and
   the Took settle runs `bob capture -T` after the close. Close-after runs after both,
   and after a walk landing is released, so it can never slow the walk.
4. **Three plugins check label settings separately.** Bob Navigation Hotkeys, Task
   Status Cycler, and Bob Ledger Tools each have a copy of the rule that one label may
   have only one effect. All three must learn the new list, or one label could get two
   effects.
5. **The shared code goes in Bob Ledger Tools.** Bob Navigation Hotkeys has about 14 KB
   left in its bundle budget. Bob Ledger Tools has about 330 KB.
6. **The Agent Card needs a preview of a close that has not happened.** So the dry run
   of the new command accepts an open task and plans as if it were finished now.
7. **Accept leaves freeing dependents to `reconcile` today.** Tasks blocked by a waiting
   task that Accept closes are freed the same way. This epic does not change that.

## Governing decisions

- `decisions:project-cancel-takes-its-work`: the model. One Rust planner owns the rule,
  plugins call it through Bob Ledger Tools, and it fires once.
- `decisions:agents-wait-on-their-tag`: how a replaced task is followed.
- `decisions:questions-file-before-done`: a command that can finish a task calls the
  shared question check. A waiting question is held, so it can never slip past.
- `decisions:closing-a-planned-task-asks-how-long-it-took`: why a task in today's plan
  is held.
- `decisions:task-reqs-are-met-with-their-task`: an open requirement holds a task.
- `decisions:unblocked-tasks-are-offered`: a task that closes here is never also offered
  as next; tasks it was blocking are freed and offered as usual.
- `decisions:bob-owns-recurring-occurrence-spawn`: repeating tasks are held, never
  closed without their next occurrence.
- `decisions:task-lines-carry-birth-and-close-minutes`: both tasks get the same close
  minute.
- `decisions:relation-labels-carry-descriptions`,
  `decisions:relation-label-hide-is-suggestions-only`, and
  `decisions:relation-label-rename-rewrites-history`: the label is an ordinary label
  with a sentence. Hiding it changes suggestions only. Renaming it warns about its
  effect.
- `decisions:walk-landings-take-half-a-second` and
  `decisions:answering-advances-the-walk`: no `bob` process runs between a walk's write
  and its landing.
- `decisions:capture-keystrokes-have-latency-budgets`: touched lanes are benched before
  and after.
- `decisions:mac-capture-is-a-thin-client`: the Mac shows bob's flag and bob's sentence.
- `decisions:servers-queue-note-writes`: a queued report carries its finished LINKS line
  as text, so the queue format does not change.
- `decisions:bob-cli-releases-ride-a-daily-train`: no version or changelog edits. Every
  change here only adds fields, so no commit needs `!`.

## The contract

### When a link is met

A `closed after` link is **met** when the other task is Done. If that task was replaced,
the link is met when its replacement is Done. "Replaced" means the same thing it means
for agent waits (`docs/task-relations.md` §24.2): a cancel or complete label with
`dependents: move`, or a merge. A replaced task is followed even when its own status is
Done. So when _Build it_ is closed with `implemented by` _Plan it_, the report now waits
for _Plan it_. A closing label with `dependents: free` is not followed: the closed task
speaks for itself.

A waiting task closes when all of these hold:

1. A task was finished, or closed by being replaced, **in this step**, and it settles
   one of the waiting task's `closed after` links.
2. All of its `closed after` links are met.
3. Nothing on the held list below applies.

Then:

- It gets a normal finish: status, `[completion::]`, and the same `closed_at` minute as
  the other task. Tasks it was blocking are freed.
- It counts as finished in this step too, so chains are followed. Each task is visited
  once, so a loop ends by itself.
- It is never offered as a next task in the same step.
- It happens once. A waiting task that Bryan reopens stays open. `reconcile` and
  scheduled jobs never close tasks because of this label.
- An unknown status, an ambiguous link, or an unreadable note never closes anything.
- A waiting task with no block ID is still found by its LINKS line and closed by its
  line. No block ID is added just to close it.

### What holds a waiting task open

| Code               | It stays open because                                      |
| ------------------ | ---------------------------------------------------------- |
| `blocked`          | it depends on another open task                            |
| `open_requirement` | it has an open requirement                                 |
| `open_subtask`     | it has an open subtask                                     |
| `planned_today`    | it is in today's plan (a live link in an unfinished entry) |
| `repeats`          | it repeats                                                 |
| `question`         | it is a question                                           |
| `email`            | it is an email task                                        |
| `event`            | it is a calendar event                                     |
| `project`          | it is a project                                            |
| `agent`            | an agent is asked for, running, or waiting for review      |
| `canceled`         | the other task was cancelled                               |

- `planned_today` is judged on the day note as it will be _after_ this step. Being In
  Progress, or having a later scheduled date, does not hold a task.
- Links to a finished `email`, `event`, or `project` task still work normally. Only a
  _waiting_ task of that kind is held.
- A held task is left byte for byte as it was.

> [!decision] canceled_target = open The other task's cancel reports each waiting task
> as held with `canceled`. Nothing is written to them.

> [!decision] canceled_target = cancel The planner cancels them through the shared
> cancel code instead, under the same held list and with the same close minute. The rule
> applies only when the other task was cancelled without a replacement. A report's
> reading task then marks its reference `abandoned`. The `canceled` code is dropped, the
> vectors and docs say so, and the notice reads
> `⊘ Build it · also cancelled “Some report”`.

### Settings

```yaml
relations:
  # Finishing T also finishes every open S with "S closed after T".
  # Adding the link closes nothing.
  close_after_labels: [closed after]
highlights:
  # The label a report's reading task gets for the task that asked for it.
  # A question's report keeps a plain link. Leave unset to keep every link plain.
  report_task_relation: closed after
```

- `close_after_labels` is a plain list, matched like every other label list. Empty or
  missing means the feature is off.
- A label may have one effect. A label already in the cancel, complete, merge, or
  successor list is dropped from this one with the usual single warning.
- Older versions of bob ignore both keys, so the config is safe to share. It is still
  turned on last.

### The command

`bob task close-after TASK...` finishes the tasks waiting on each `TASK`. Obsidian calls
it, and it repairs a missed close by hand.

| Option                | Meaning                                       |
| --------------------- | --------------------------------------------- |
| `-d, --dry-run`       | Show what would close; write nothing          |
| `-f, --format`        | `human` or `json`                             |
| `-o, --offline`       | Skip both sync cycles; commit locally only    |
| `-r, --retry-timeout` | Seconds to wait for the lock and re-plan (60) |

These are the options `bob task relate` already has, with the same meanings. Obsidian
calls it with `-o -f json`, as it does for `relate`.

- A Done task closes what it can. A cancelled task closes nothing and reports who was
  waiting. A replaced task is judged by its replacement.
- An open task is refused with `task_not_done`. With `--dry-run` it is planned as if it
  were being finished now.
- Running it twice changes nothing the second time.

JSON (`schema_version: 1`) has `tasks[]`, `closed[]`, `held[]`, `waiting[]`, `message`,
`planned_paths`, `write_images`, `applied`, `warnings`, and the commit result.

- `closed[]`: path, block ID, title, line number, and the exact line before and after.
  Obsidian's undo needs both lines.
- `held[]`: the same task fields, a reason code, and bob's sentence.
- `waiting[]`: tasks with another `closed after` link still unmet. No notice mentions
  them.
- `message`: the finished notice text, written by bob.

`bob capture`, its dry run, and `bob agents accept` add one `close_after` object with
`closed`, `held`, and `message`. It is left out when there is nothing to say.

### Words

Bob writes every sentence. Plugins and the Mac show the text they are given, except for
the label badge, which each app draws in its own style.

| Where                       | Text                                                                            |
| --------------------------- | ------------------------------------------------------------------------------- |
| Label list                  | `closed after   ✓ completes later   ⇄ closes`                                   |
| Before adding               | `✓ Completes “Some report” when “Build it” is done`                             |
| Before adding, replaced     | `✓ Completes “Some report” when “Build it v2” is done · it replaced “Build it”` |
| Before adding, already done | `“Build it” is already closed · “Some report” won't close by itself`            |
| After closing               | `✓ Build it · also closed “Some report”`                                        |
| After closing, held         | `✓ Build it · “Some report” stays open: it is in today's plan`                  |
| After cancelling            | `“Some report” was waiting for this · still open`                               |
| Agent Card, above Accept    | `Accepting also closes “Some report”`                                           |
| On the other task           | `🪢 linked from   closes (○ Some report)`                                       |

Style rules for every surface:

- Green only when something just closed. A task that is waiting is grey, never amber.
- Name at most two tasks, then `and 3 more`.
- No new confirmation step, no new key, and no change to what any existing key does.
- An ordinary close, with nothing waiting, looks exactly as it does today.

## Phases

### `rule`

- **Setting.** Add `close_after_labels` to `RelationsConfig` in
  `src/native/config/relations.rs` and one `LabelEffect` for it. `close_effect()`
  returns `None` for it, because adding the link closes nothing. Include it in
  `overlapping_effect_keys`.
- **Other readers of label effects.** Go through every caller of `label_effect` and
  `has_effect`: the relations list and describe text, the rename warning, completion
  candidates, capture dependencies, and `highlights_ref/meeting_birth.rs`, which must
  refuse this label as a meeting label.
- **Inverse.** Add `("closed after", "closes")` to `NAMED_PAIRS` in
  `task_relations/inverse.rs`.
- **Replacement follower.** `agents/waits.rs` has a private one. Move it to a shared
  module and make agent waits use it, with no change to the `agent_waits` vectors.
- **Planner.** A pure function: note texts, the tasks that closed in this step, the day
  text, today's agents, and the close minute go in; closed tasks with their new lines,
  held tasks with codes, waiting tasks, and `message` come out. Reuse the existing
  checks for repeating, question, email, event, project, agent, and live-link tasks. Do
  not write second versions of them.
- **Vectors.** `tests/fixtures/close_after/vectors.json` covers the setting and its
  overlaps, met and unmet links, replacements, chains, loops, every held code, cancels,
  and every sentence in the words table. The plugins copy this file byte for byte.
- **Docs.** Add §25 "Close-after labels" to `docs/task-relations.md`. Correct §2 and
  §14, which say that closing a task never acts on a relation line, and update the
  tables in §8, §9, §10, and §16. Read the `docs.md` memory first.

Done when the vectors pass, the `agent_waits` vectors are unchanged, and a vault without
the setting gives the same output as before on every command.

### `close`

- **Capture.** Run the planner once at the end of batch planning, as described in point
  1 above. Its writes join the same all-or-nothing change. Offers for a task it closed
  are dropped by the existing last pass. The dry run shows the same result, so the
  preview is right before Bryan presses Enter.
- **Note selection.** Widen the relation snapshot as described in point 2 above, in one
  pass over the bytes. When the setting is empty, read nothing extra.
- **`bob task relate`.** It shares capture's planner. Test a complete label added there:
  with `dependents: move`, tasks waiting on the source now wait for the replacement, and
  close in the same step only if it is already done. With `dependents: free`, they close
  with the source.
- **`bob task close-after`.** Follow `src/native/task_relate.rs` for the lock, retry,
  guarded write, single commit, and JSON. Read the `cli_rules.md` memory. Add help text,
  shell completion, the `tests/fixtures/help/task.txt` fixture,
  `docs/reference/cli/task.md`, and `docs/reference/json-outputs.md`.
- **Speed.** Run `scripts/dev/bench_capture` before and after, on lanes with and without
  a close in the draft. Put the numbers in the commit message and
  `docs/develop/capture-performance.md`. A keystroke that closes nothing must not get
  slower.

Done when each way a capture can finish a task closes a waiting task once, with the same
minute; when a failed write rolls back both; and when the command's second run writes
nothing.

### `agents`

- **Accept.** `src/native/agents/accept.rs` holds a lock and writes files one at a time.
  Add the waiting tasks to that change and write the other task **first**. If the
  process dies between files, the waiting task is still open and `bob task close-after`
  finishes the job. Test this with the existing fault point. Report `close_after` in
  human and JSON output.
- **Report label.** Add `highlights.report_task_relation`, beside
  `annotation_task_relation`. `bob ref create -R` uses it for the reading task's LINKS
  entry.
- **When the link stays plain.** The setting is unset, or the asking task is a question
  (`questions::is_question_task`). It also stays plain, with one warning, when the label
  is invalid or would close the report as soon as it is added. A label problem never
  holds a report back.
- **Asking task already closed.** The link still gets the label and does nothing. The
  report arrives open and stays open.
- **Output.** `-R`'s printed `linked:` line and its JSON preview show the label. Add no
  new option. The chezmoi research hook does not change; run its bash test to prove it.
- **Docs.** `docs/highlights-create.md`, `docs/agents.md`, the §8 writers table, and the
  `-R` help text, which now says "without a label".

> [!decision] question_reports = plain Check the asking task and leave a question's
> report unlabelled.

> [!decision] question_reports = closing Skip the question check, and drop the sentence
> about questions from the config comment, the help, and the docs.

Done when a report for a work task is created with `closed after` in both the direct and
queued paths, and a question's report is not.

### `words`

- Add one flag to label rows and spans, for example `closes_after`, and one sentence to
  `relation_updates[]` and to the label verdicts in `capture-complete`. The sentence is
  one of the three "before adding" lines in the words table.
- Show `✓ completes later` in `bob relations list` and count it in the header.
- Only add fields. Capture grammar does not change. Document them in
  `docs/reference/json-outputs.md`, and bench the completion lane before and after.

Done when the three sentences appear for the right states and every existing label's
output is unchanged.

### `obsidian`

Work in `bob-plugins`, in the `src/` fragments. Build, test, and check the docs with
that repository's own commands, then run `bob plugins sync`.

- **API.** Add `api.closeAfter` to Bob Ledger Tools, with a version, `mayClose(tasks)`,
  `preview(task)`, and `apply(tasks)`. Follow `174b-plugin-task-relate-api.js` and
  `177-plugin-project-lifecycle-api.js`: save open notes first, probe that bob has the
  command, run it, and check the written files.
- **The check that skips ordinary closes.** `mayClose` reads only the relation index in
  memory. It is true when a `closed after` link points at the closed task or at any task
  that one replaced. If the index is not ready it is true, and bob decides. An ordinary
  close never starts `bob`.
- **The call.** Task Status Cycler calls it once per close, after the close, the
  successor work, and the Took settle, and after any walk landing is released. It passes
  cancelled tasks too, so bob can name who was waiting. Cover every path into
  `finalizeClosedTasks`: Ctrl+Enter, Alt+], recurring closes, Pomodoro closes, complete
  labels, and successor jumps.
- **Notice.** One notice with bob's `message`. In a walk it appears after the landing
  and never takes focus.
- **When bob fails or is missing.** The other task stays closed, the waiting task stays
  open, and the notice says so and names the command to run.
- **Undo.** Pressing Ctrl+Enter again on the other task brings back the tasks that
  closed with it, through the existing reopen receipts in
  `136-plugin-successor-receipt.js`. A task whose line was edited since is left alone
  and named. Receipts last for the session; after a restart, the notice names the tasks
  that stay closed.
- **Label policy.** Teach all three copies the new list, and copy the `close_after`
  vectors.
- **Docs.** `docs/task-relations.md`, `docs/task-status-cycler.md`, and
  `docs/develop/plugin-apis.md`. The passage saying status changes happen only when a
  link is added is no longer true.

Done when tests show each path closing the waiting task once, a replaced task holding
until its replacement is done, a cancel naming the waiting task, and an ordinary close
starting no process.

### `labels`

Also in `bob-plugins`.

- **Label stage.** Show `✓ completes later` on the row and one of the three "before
  adding" sentences under the picker. Keep the additions in Bob Navigation Hotkeys small
  and take the logic and text from Bob Ledger Tools.
- **Chips.** On the other task, the link reads `closes`. Update both copies of the
  inverse phrase.
- **Agent Card.** Above Accept, show `Accepting also closes “Some report”` from
  `preview(task)`. Ask for it only when `mayClose` is true, and never delay drawing the
  card. After accepting, show what closed.
- **Docs.** `docs/task-relations.md` and `docs/agent-chips.md`.

Done when the label stage, chips, and Agent Card match the words table in light and dark
themes, and all three plugins are inside their bundle budgets.

### `mac`

Work in `bob-mac-capture`.

- Add one effect to `RelationSourceEffect` for `✓ completes later`, in a neutral colour,
  and decode the new flag as optional so an older bob still works.
- Show bob's closed and held lines in the preview as sent. The app has no copy of the
  rule.
- Run `Scripts/macos-ci-check` before landing and `Scripts/macos-ci-check --landed`
  after the push, both through `/sase_monitor`.

Done when decoding tests cover both old and new JSON, and the landed check passes.

### `turn_on`

1. Run `scripts/dev/bob-host-currency` with the landed bob-cli commits and one marker
   for each changed plugin. Go on only when every machine is current.
2. Add the two settings, with their comments, to the chezmoi `bob/config.yml`. Commit,
   push, and apply on every machine.
3. Run `bob relations describe "closed after" "It is finished once the other task is."`.
   This is the only write to live vault data in this phase.
4. Check that `bob relations list` shows the label, its badge, and its sentence.
5. Check every route in a **throwaway vault** with the real settings: capture `!`, a
   Pomodoro close, `bob agents accept`, and `bob task close-after`. Also close a task
   with `implemented by` and check that its waiting task holds until the replacement is
   done. Check the Obsidian and Mac parts through their tests and the synced bundles.
   Never create, close, or edit tasks in Bryan's vault for a test.
6. Leave old reports as they are. Relabelling them is Bryan's choice, one at a time.
7. Apply `closed_after_record` only if it was accepted, through `/sase_memory_write`.

Done when the settings are live on every machine and the throwaway-vault check passes.

## Tests that matter most

1. Every route closes the waiting task once, with the other task's close minute.
2. A reopened waiting task stays open after `reconcile`.
3. A replaced task holds the waiting task until the replacement is done, in bob and in
   Obsidian.
4. Every held code leaves the waiting task byte for byte the same.
5. A work report is created with `closed after`; a question's report has a plain link.
6. Cancelling the other task leaves the waiting task open and names it.
7. An ordinary close in Obsidian never starts `bob`.

Run bob-cli's checks through `sase tool run check`. It is slow, so hand it to
`/sase_monitor`.

## Limits to state in the docs

- Clicking a checkbox directly, ticking a task on the phone, and calendar settling do
  not close waiting tasks. `bob task close-after` does it by hand.
- A report that is still queued when its task closes arrives open and stays open.
- A pair of tasks has one label. Changing `closed after` to `implemented by` closes the
  waiting task at once, as that label does today.
- A report closed this way shows as read in the reference library, just as it does when
  its reading task is ticked by hand.

## Landing

This epic delivers `bob-cli-195`, and closing the epic does not close or return that
bead. Before closing the epic, the land agent checks the goal against `turn_on`'s
results and runs:

```bash
sase bead return bob-cli-195 -o done \
  -s "<what now closes waiting tasks, at most 160 characters>" \
  -v "<how Bryan checks it, at most 240 characters>" \
  -e <this plan's ref or URL> \
  -e research:202612/closed_after_links/closed_after_links__final.md
```

A good check for Bryan is one he can do himself: link a spare task `closed after`
another, finish the other with Ctrl+Enter, read the notice, then press Ctrl+Enter again
to undo both.

## Not in this epic

- Closing waiting tasks from a raw checkbox click, the phone, or a scheduled job.
- Relabelling existing reports.
- An option on `bob ref create` to choose the label for one report.
