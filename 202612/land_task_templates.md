---
tier: tale
title: Finish and close the task template epic
goal:
  A template whose tasks have named rows can be used twice, the epic's three shaky tests
  hold, the glossary terms Bryan asked for are decided, and bob-cli-18s.1 and
  bob-cli-18s are closed.
size: medium
decisions:
  task_template_term:
    ask: Add a "Task Template" entry to the glossary?
    default: false
    memory:
      - glossary:task-template
    answer: false
  task_chip_term:
    ask: Add a "Task Chip" entry to the glossary?
    default: false
    memory:
      - glossary:task-chip
    answer: false
proposed_by: bbugyi200.apollo.bob-cli-18s.1.land
proposed_with: claude/opus
bead: bob-cli-18s.1
decided_by: auto
create_time: 2026-12-28 10:15:59
status: wip
---

- **PARENT:**
  [202612/task_templates_and_task_chips_1.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_templates_and_task_chips_1.md)
- **BEAD:**
  [bob-cli-18s.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-18s/bob-cli-18s.1.md)

# Finish and close the task template epic

Epic `bob-cli-18s.1` works. Its landing checks found one bug from later changes, three
shaky tests of its own, and one requirement that Bryan added after the plan was
approved. This tale fixes those and closes the epic.

## What the landing already checked

Don't repeat these. Use them in the close note.

- **Scratch vaults, with Bryan's four real templates and `bob` built from `dfed65d12`.**
  All gave one task per ID: press twice; day then week; week then day; week on a
  Tuesday; after archiving; across midnight; week 53. A typo in a link is refused by
  `check` and `add`, and writes nothing.
- **Real Obsidian on athena, bob-plugins `c03be146`.** The Ctrl+T suite, the chip editor
  suite and the chip suite pass. The chip suite covers a chip in last week's completed
  chore.
- **Live, read-only.** `bob templates check` is clean on apollo, athena and the Mac, and
  `bob-host-currency` passes. All seven chores in `gtd_daily` have their chips.
- **Memory and symbols.** The approved decision and the Command Chip correction are in.
  `sase bead epic-symbols bob-cli-18s.1` lists nothing.
- **Follow-ups are filed.** The epic's notes list each one. Don't file them again.

## 1. A template with a named row works only once (bob-cli)

`f227f5576` landed after the template parser. It lets a requirement or note under a new
task end in its own `^id`, and it reports `block_id_in_use` when the note has that ID
already. `Grammar::mistakes` in `src/native/task_templates/grammar.rs` runs that check
on the whole template, before the tasks that exist are cut out. So the task's own row
refuses the second press:

```yaml
draft: |
  Take a walk ^walk-{today}
  - [ ] Stretch first ^stretch-{today}

  @@gtd_daily
```

```text
bob templates add walk   # adds it
bob templates add walk   # Walk can't be added: line 2: ^stretch-2026-12-28 is already used …
```

`list`, the Ctrl+T card and the chip then show ⊘. A second template that shares the task
is refused too. With a plain `^stretch`, `check` says nothing today and refuses the
template tomorrow. Bryan's four templates have no named rows.

**Change:**

- Read a template without asking which IDs its notes use. Two rows of one draft with the
  same ID stay an error, and so does everything else the editor parse reports, such as a
  route to a prose note. That is why passing no vault at all is wrong. Give
  `parse_draft_protocol` a way to skip only the note lookup. `bob capture-parse` and its
  output must not change.
- Keep each row's ID and draft line on `Item`. After the tasks are looked up, check only
  the rows of tasks that will be added, through the cached `Notes` in `lookup.rs`, so
  each note is still read once. Report a clash as `block_id_in_use`, with the row's
  draft line and the note's line. Don't suggest a name with a date already filled in,
  because the text goes into a config. Suggest a date name, such as `^stretch-{today}`.
- `undated_ids` also warns `id_without_date` for a row's ID.
- Capture still refuses a real clash when `add` writes.
- In `docs/task-templates.md`, say in "What exists already" that rows go with their task
  and need a date in their ID too. Add `block_id_in_use` to the code table.

**Tests** in `src/native/task_templates/tests.rs` and `tests/cli/templates_add.rs`: a
second press; two templates that share a task with a named row, in both orders; the task
closed and archived; an ID that another task's row has, refused with both lines and
nothing written; an undated row ID, which warns; the same ID on two rows of one draft.

Governing decisions: `decisions:nested-ids-are-obsidian-block-ids`,
`decisions:task-chips-name-a-template` and
`decisions:capture-keystrokes-have-latency-budgets`.

## 2. Three tests of this epic (bob-plugins)

Open the repository with `/sase_repo`. All three edits are in `scripts/`.

- **`test-task-templates-store.cjs`, "a config that an editor replaces is noticed".** It
  is cancelled on every run on athena, because the watch is `persistent: false` and
  nothing else keeps Node running. Hold the wait with a 5-second timer that fails the
  test. Clear the timer and stop the watch in `t.after`. The landing tried this on
  athena: 5 of 5 runs cancelled before, 8 of 8 passed after. Leave the plugin's watch as
  it is.
- **`test-editor-update-cpu-performance.cjs`.** Its fake `addCommand` returns nothing,
  so `templateSetup` fails with a `TypeError` and the template store never starts.
  Return the command, as Obsidian does. The landing saw five error lines become none,
  with all tests passing. Change no budget.
- **`obsidian-task-chips-e2e.cjs`.** After `⌘↵` follows the link, the next `open(NOTE)`
  sometimes finds `home.md` active again, because the link is still opening. It failed 1
  of 7 runs. Wait until the link's note has settled before opening the next one. Prove
  it with 12 runs on athena, three at a time, all passing.

Apollo has no Obsidian. Copy the checkout with `rsync` to a new folder under `~/.cache`
on athena, not `/tmp`, run `xvfb-run -a node --experimental-websocket <script>` there
with `BOB_BIN` set, and delete the folder afterwards.

## 3. The red Mac test (bob-mac-capture)

`CaptureNamedTemplateShelfTests.testLetterFillsInTheDraftAsTextAndReturnCapturesIt`
failed on master in runs 52197769381 and 52299630108. The app is right. After each
capture it refreshes its menu lists in the background
(`captureCompletionSnapshotsRefreshIfNeeded(force: true)`), and those probes also write
`argv=capture-complete` to the log that the test reads. The test only means "no menu for
this draft". Assert that no `capture-complete` line ends in the draft's first line,
`-- Summarize 2026-12-27 ^day-2026-12-27`. Change nothing under `Sources/`.

## 4. Glossary

**Bryan asked for both terms, so please switch both decisions on.** Requirement 4 of
`bob-cli-18s` says: "As a part of this change, we should add an excellent new glossary
term for "task chip" and "task template"!" It arrived after the epic was approved. The
decisions default to off only because the plan checker can't confirm a quote that lives
in a bead.

For each term that is on, use `/sase_memory_write`, then run `sase memory init` and
`just docs-gen`. Edit no other note.

> [!decision] task_template_term Add the strand `glossary:task-template`:

```markdown
---
keyword: Task Template
aliases:
  - named template
---

A named [[capture]] draft under `task_templates` in Bob's config. It stands for tasks
you create again and again, such as a week review and the day summary it starts after.
Date names such as `{yesterday}` and `{last-week.sunday}` are filled in when the
template is used.

A block ID with a date in it means "once". `^day-{yesterday}` exists once per day, so
using the template again adds only what is missing. A task without a block ID is new
every time. The tasks can carry `#agent`, a [[sase-block]] and [[task-relation]]s like
any captured task.

Use one with `bob templates add <id>`, Ctrl+T in Obsidian, the Control-T shelf of the
[[capture-panel]], or a [[task-chip]]. `bob templates check` finds mistakes.

Not a `%t` template, which fills one shape from rows you type and is listed under Recent
templates on each machine. Not a Copy card template (`copy.templates`) and not a
[[recipe]]. See `docs/task-templates.md`.
```

> [!decision] task_chip_term Add the strand `glossary:task-chip`:

```markdown
---
keyword: Task Chip
aliases:
  - add chip
---

An inline code span in an Obsidian note that starts with `add:` (or `add[LABEL]:`) and
names one [[task-template]], such as `add: week-review`. It never holds task text
([[decisions:task-chips-name-a-template]]).

The `bob-chips` plugin draws it as a pink ＋ capsule with the number of tasks that are
missing. `⌘↵` or a click adds them. When every task exists the chip shows ✓, and the
same press opens the last one. ✓ means the tasks exist, not that their work is done.
Using a chip never completes the task it sits on.

Tasks go to the note the template names, or else to the chip's own note. `⌘↵` counts
task chips and [[command-chip]]s together. Shift+Click previews the template, and
`Mod+Shift+Y` makes or edits a chip. On mobile and in `mail/`, `ref/`, `ref_history/`,
`.bob/` and `_conflicts/` notes it adds nothing.

Not a [[copy-chip]], and not a [[task-link]], which points at one task that exists. See
[Bob Chips](https://bobs-org.github.io/reference/plugins/bob-chips/).
```

Check each sentence against `docs/task-templates.md` and `docs/bob-chips.md` before you
publish, and fix the entry if they disagree.

## 5. Checks

- bob-cli: `sase tool run check` and `just docs-check`.
- bob-plugins: `npm ci`, `npm run build:check`, `npm test`, `npm run validate`,
  `npm run docs:check`, then `bob plugins sync`. These known failures are not yours:
  `bob-cli-18x`, `bob-cli-10f`, `bob-cli-pg`, `bob-cli-w5`, `bob-cli-vi`.
- bob-mac-capture: `Scripts/macos-ci-check` through `/sase_monitor`, when everything
  else is finished. `bob-cli-16x` is a known flake there. If only that one fails, run
  the check again. This passing run on the same files is the gate for closing.
  `Scripts/macos-ci-check --landed` needs the pushed commit, so the close doesn't wait
  for it.

## 6. Close the epic

Do this in the same turn as the final code. Never use `--force`.

1. `sase bead epic-symbols bob-cli-18s.1`. It lists nothing today. Resolve or re-key any
   entry that appears.
2. Record the return for the task behind the epic:

   ```sh
   sase bead return bob-cli-18s -o done \
     -s "Task templates and pink task chips add dated agent tasks; the gtd_daily chores use them" \
     -v "On a gtd_daily chore press ⌘↵: its tasks appear and the chip turns to ✓. Press again: it opens the task. Ctrl+T, w, ⏎ does the same anywhere" \
     -e plan:202612/task_templates_and_task_chips_1.md \
     -e research:202612/task_templates_and_task_chips/task_templates_and_task_chips__final.md
   ```

3. `sase bead close bob-cli-18s.1 --note "<verification>"`, with the results at the top
   of this plan, what sections 1 to 4 changed, and the follow-up outcomes from the
   epic's notes.
4. `just symvision` if that recipe exists. It didn't at planning time, so say it was
   skipped.
5. Open the plans sidecar with `/sase_repo` and set `status: done` in the frontmatter of
   `202612/task_templates_and_task_chips_1.md`.
6. Read `bob-cli-18s`. It may have closed with the epic. If it is still open, check its
   four requirements against this work and close it with
   `sase bead close bob-cli-18s --note "<what you verified>"`. It has no parent, so stop
   there.

If a glossary decision is off, requirement 4 is only partly met. Say so in the close
notes and use `-o partial` in step 2. If the plan's decisions say that no human reviewed
it, also file the skipped terms as one `memory` task through `/sase_new_task`, with the
texts from section 4.
