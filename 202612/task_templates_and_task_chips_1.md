---
tier: epic
title: Task templates, and a task chip that adds their tasks
goal: 'One key adds a named set of tasks from Obsidian or the capture panel, with real
  dates, agent tags, recipes and "starts after" links already filled in. A pink task
  chip does the same from inside a task. Adding twice never makes a duplicate. The seven
  agent-prompt copy chips in gtd_daily become task chips.

  '
decisions:
  keys:
    ask: Which keys should add a chip's tasks and finish the chore it sits on?
    choices:
      cmd_enter:
        ⌘↵ anywhere on the row adds; Ctrl+Enter then finishes the chore, as today
      cmd_enter_finish: ⌘↵ adds and also finishes the chore, in one press
      ctrl_enter:
        Ctrl+Enter adds while the cursor is in the chip; elsewhere it finishes the chore
    default: cmd_enter
    why:
      Each key keeps one meaning, and ⌘↵ already runs command chips from anywhere on the
      row
    answer: cmd_enter
  gtd_project:
    ask: Create a private `gtd` SASE project so tasks in gtd_daily can start agents?
    default: true
    why: No project covers gtd_daily today, so its seven chores can't move without one
    answer: true
  forever_tasks:
    ask: Keep the "forever tasks" task open, but only for counts and red badges?
    default: true
    why: Templates add tasks on demand; they don't count repeats or show what is overdue
    answer: true
  record:
    ask: Record that a task chip names a template and never holds task text?
    default: false
    memory:
      - decisions:task-chips-name-a-template
    answer: true
  command_chip_note:
    ask: Correct the Command Chip glossary entry, since ⌘↵ will also count task chips?
    default: true
    memory:
      - glossary:command-chip
    corrects:
      "`⌘↵` (Meta+Enter) when the chip is under the cursor, is the cursor line's only"
    answer: true
phases:
  - id: route
    title: Prove one gtd_daily agent task by hand
    depends_on: []
    size: small
    description:
      "route: create the private gtd project through a gate, mark gtd_daily as a private
      source, and have Bryan add one summary task by hand to see whether its worker
      saves the draft."
  - id: core
    title: Template config, dates, and bob templates list, show and check
    depends_on: []
    size: medium
    description:
      "core: read task_templates from Bob's config, turn date names into real dates,
      find which tasks already exist, and ship the read-only bob templates commands with
      their JSON."
  - id: add
    title: bob templates add
    depends_on:
      - core
    size: medium
    description:
      "add: capture only the missing tasks in one write, make a second press harmless,
      and finish the catalog, completion, docs and host probe."
  - id: panel
    title: Named templates in the capture panel
    depends_on:
      - core
    size: medium
    description:
      "panel: put named templates above the recent ones on the Control-T shelf of Bob
      Mac Capture, each with its own letter."
  - id: card
    title: Ctrl+T in Obsidian
    depends_on:
      - add
    size: medium
    description:
      "card: give Bob Chips a cached template store and a small Ctrl+T card that
      previews a template and adds it with Return."
  - id: chip
    title: The task chip
    depends_on:
      - card
    size: medium
    description:
      "chip: draw add: spans as pink chips that know whether their tasks exist, and add
      or open those tasks with ⌘↵ or a click."
  - id: author
    title: Making chips, docs, and a look review
    depends_on:
      - chip
    size: medium
    description:
      "author: teach the make-or-edit card to write task chips, finish the docs, and
      review every chip state in real Obsidian in both themes."
  - id: chores
    title: Move the gtd_daily chores
    depends_on:
      - route
      - author
    size: small
    description:
      "chores: ship Bryan's four templates in chezmoi, bring each computer up to date,
      and move the seven chores through a gate that shows the exact diff."
proposed_by: bbugyi200.apollo.research.bob-cli-18s.plan
proposed_with: claude/opus
parent_bead: bob-cli-18s
decided_by: reviewer
decided_via: tui
create_time: 2026-12-27 09:11:32
status: wip
---

- **PROMPT:**
  [prompts/202612/task_templates_and_task_chips_1.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/task_templates_and_task_chips_1.md)

# Task templates, and a task chip that adds their tasks

Task bead: `bob-cli-18s`. Research:
`research:202612/task_templates_and_task_chips/task_templates_and_task_chips__final.md`.
Its verdict is to build this. Its design is the baseline here. Bryan has not reviewed
the report, so its changes to the requirements are repeated below.

## What changes from the request

| Bryan asked for                         | This plan does                                           | Why                                                                                   |
| --------------------------------------- | -------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| `Ctrl+Enter` activates the chip         | `⌘↵` (see `keys`)                                        | On these rows `Ctrl+Enter` means "this chore is done"                                 |
| A `sase` block that is probably empty   | A one-line recipe                                        | Bob refuses an empty block, and the worker may only take instructions from the recipe |
| Chips add tasks, perhaps from templates | Always from a template                                   | The prompt lives in one place, and a synced note can't change what an agent is told   |
| The current file, or any target         | The draft's own `@route`; with none, the note you are in | Capture already works this way                                                        |
| Migrate the chips that benefit          | Seven of the eight copy chips                            | `bob gcal ack -n 7` needs a terminal                                                  |
| Obsoletes "forever tasks"               | Only its first half (see `forever_tasks`)                | Templates don't count repeats                                                         |

## The design

- **A task template is a named capture draft** in `~/.config/bob/config.yml`. There is
  no second task language.
- **A task chip names a template:** `` `add: week-review` ``. It never holds task text.
- **A block ID with a date in it means "once".** `^day-{yesterday}` exists once per day,
  so a second press adds nothing and opens the task you already have.

`%t` stays exactly as it is: one shape filled from rows you type, kept per machine. The
two share a shelf in the capture panel and nothing else. On that shelf, saved `%t`
drafts are called **Recent templates**.

### The template

```yaml
task_templates:
  - id: week-review
    name: Week review
    key: w
    draft: |
      Summarize {last-week.sunday} ^day-{last-week.sunday} %o:agent %o:hide %sase: Run `bob periods brief {last-week.sunday}` and follow it. …

      Draft the {last-week} review ^week-{last-week} %o:agent %o:hide ~^day-{last-week.sunday}|"starts after" %sase: Run `bob periods brief {last-week}` and follow it. …

      @@gtd_daily
```

| Name in braces                                                    | Becomes                             |
| ----------------------------------------------------------------- | ----------------------------------- |
| `{today}`, `{yesterday}`, `{tomorrow}`                            | `2026-12-28`                        |
| `{this-week}`, `{last-week}`, then `.monday` … `.sunday`          | `2026-W52`, `2026-12-27`            |
| `{this-quarter}`, `{last-quarter}`, then `.last-week`, then a day | `2026-Q4`, `2026-W53`, `2027-01-03` |
| `{this-year}`, `{last-year}`                                      | `2026`                              |

- Dates are filled in when the template is used, with `bob periods`' own calendar
  (`src/native/periods/calendar.rs`) and Bob's day.
- Only these names are replaced. `{{ bead_id }}` and any other double brace survive byte
  for byte. Any other single-brace name made of letters, dots and hyphens is an error,
  in the recipe too.
- `key` is one letter and unique. It is never `q`, which
  `decisions:q-and-ctrl-bracket-mirror-esc` reserves for closing, or `e`, which edits
  the config in the Obsidian card. A template without a key is still reachable with the
  arrows.
- `id` is lowercase letters, digits and hyphens. A broken entry warns and is skipped;
  the others keep working.

### The command

```text
bob templates                     list them (default, read-only)
bob templates show week-review    print the draft as it would be added now
bob templates check               find mistakes in every template
bob templates add week-review     add what is missing
```

`show` fills in the dates, removes the tasks that exist, and points links at them. `add`
captures that same draft in one write, so all of it lands or none does. The panel, the
card and the chip all go through these.

For each task with an ID, Bob looks in the destination note and its `done_tasks`
archive. IDs compare without case, as Obsidian does.

| Bob finds                             | It does                                                                |
| ------------------------------------- | ---------------------------------------------------------------------- |
| Nothing                               | Adds the task                                                          |
| An open task                          | Skips it, and rewrites `~^id` to `~note:id` so later tasks wait for it |
| A closed or archived task             | Skips it, and drops the link                                           |
| The ID on something that isn't a task | Refuses, and names the line                                            |

A task without an ID is new every time, which suits a walk or a glass of water.

`check` refuses a template when:

- an item does anything other than create a new task (closing or editing one, `%t`,
  `%c`, a Pomodoro action, a note, a record or a project);
- the parsed title still holds a token that starts with `^`, `~`, `&`, `@` or `%`;
- a link uses `-` ("the previous task"), because skipping a task changes which one that
  is;
- an `#agent` task has no home or no ID;
- a name in braces is unknown.

It warns when an ID has no date in it, because that task could be added only once, ever.
`show` and `add` apply the same rules to the one template they use.

### Adding from the keyboard

| Where                            | Keys               |
| -------------------------------- | ------------------ |
| Capture panel                    | `Ctrl-T`, `w`, `⏎` |
| Obsidian, anywhere               | `Ctrl+T`, `w`, `⏎` |
| Obsidian, on a chore with a chip | `⌘↵`               |

The same three keys work when everything exists already. Then `⏎` opens the template's
last task.

### The chip

| State                      | Looks like                     | `⌘↵` or click                             |
| -------------------------- | ------------------------------ | ----------------------------------------- |
| Ready                      | `[＋┃ Week review · 2 ]`       | Adds both                                 |
| Partly there               | `[＋┃ Week review · 1 of 2 ]`  | Adds the missing one                      |
| Adding                     | A spinner in place of the `＋` | Nothing                                   |
| All there                  | `[✓┃ Week review ]`, quieter   | Opens the last task, here the week's      |
| Can't add                  | `[⊘┃ Week review ]`, dashed    | Says why                                  |
| In a done or canceled task | `[＋┃ Week review ]`, muted    | Says the chore is done and names `Ctrl+T` |

- **Look.** The same two-part capsule as the other chips, in `var(--color-pink)`. A
  snippet can change it with `--bob-add-chip-hue`. No state changes the size of the
  line.
- **The key hint says what will happen:** `⌘↵ Add 2 · starts agents`, or `⌘↵ Open`.
- **Hover** lists each task, whether it exists, and what it waits for. `⇧Click` opens
  the `Ctrl+T` card on that template. `⌥Click` edits the chip.
- **The ✓ means the tasks exist, not that the draft is good.** Opening the task shows
  whether its agent failed.
- **State is read, never stored.** Bob lists each template's IDs for today, and the
  plugin looks for them in Obsidian's index. Drawing a chip runs no command.
- **Same safety rules as command chips.** Nothing is added on mobile or from `mail/`,
  `ref/`, `ref_history/`, `.bob/` or `_conflicts/`. A row with two action chips, of
  either kind, asks you to move onto one.

> [!decision] keys = cmd_enter Adding never completes the chore. The routine is `⌘↵`,
> then `Ctrl+Enter`.

> [!decision] keys = cmd_enter_finish When every task exists after the press, the chip
> completes its own chore through the same managed path as `Ctrl+Enter`, so the walk
> advances as usual. A failed or refused add leaves the chore alone. A press on `✓`
> still only opens.

> [!decision] keys = ctrl_enter `task-status-cycler` asks Bob Chips first, and only when
> the cursor is inside the chip's source span. `⌘↵` works as well. The hint shows the
> key that applies at the cursor.

## What I checked in the code

These add to or correct the report. Follow them.

- **The full draft works.** The report never tested `%o:agent` and `%sase:` together. In
  a scratch vault with its own config, the week draft wrote both tasks, both recipes,
  the link, and two links in today's Pomodoro plan. A second press was refused, which
  `add` has to turn into a skip. `~gtd_daily:day-…|"starts after"` linked to the
  existing task.
- **A bad link passes silently.** `~gtd^day-x|"starts after"` parses with no diagnostic,
  and the ID and link become title text. The title rule in `check` exists for this.
- **The shelf's letters are taken.** `A–C` and `E–Z` already pick recent templates by
  position. Named templates take their letters first, and recent ones share the rest.
- **The quarter needs three tasks, not two.** With two, pressing the quarter chip before
  the week chip adds a week draft that does not wait for Sunday's summary. All three
  together are safe in any order, because existing tasks are skipped.
- **The period brief tells its worker to commit the note.** Vault sync already does
  that, so the recipes say not to.
- **`⌘↵` needs no change in Bob Navigation Hotkeys.** It already asks Bob Chips through
  `api.commandChips.targetAt` and `runAtCursor`.
- **Dispatch runs on athena**, so the `gtd` project must be registered there too.

## Rules for every phase

- Governing decisions: `decisions:mac-capture-is-a-thin-client`,
  `decisions:capture-keystrokes-have-latency-budgets`,
  `decisions:same-capture-dependencies`, `decisions:agents-wait-on-their-tag`,
  `decisions:agent-tasks-land-in-today`, `decisions:task-owned-sase-blocks`,
  `decisions:answering-advances-the-walk`, `decisions:ctrl-enter-leaves-pre`,
  `decisions:q-and-ctrl-bracket-mirror-esc`,
  `decisions:bob-owns-recurring-occurrence-spawn`,
  `decisions:mac-bob-comes-from-ci-builds` and
  `decisions:walk-landings-take-half-a-second`.
- **No keystroke lane changes.** Nothing new runs while Bryan types in the capture
  panel, and the capture grammar gains no syntax.
- Never edit vault files. The one exception is the command Bryan approves in `chores`.
  Tests use scratch vaults with their own `BOB_CONFIG_FILE`.
- Agents cannot request agents. Never work around that guard on the real vault. Bryan
  adds the trial task.
- JSON grows only by adding fields. An older `bob` hides the new parts and says to
  update.
- Open other repositories with `/sase_repo` and read their `AGENTS.md` first.
- Checks: `sase tool run check` and `just docs-check` in bob-cli; `npm run build`,
  `npm test`, `npm run validate`, `npm run docs:check` and then `bob plugins sync` in
  bob-plugins; `Scripts/macos-ci-check` before landing and `--landed` after pushing in
  bob-mac-capture, both through `/sase_monitor`.

## Phase route

No product code. Nothing but `chores` waits for this phase.

1. **Project.** Run `sase project create bbugyi200/gtd -v private --check`, then offer
   the real command through `/sase_gate`. Its name matches the `gtd` note above
   `gtd_daily`, so tasks route there with no other setting. Register it on athena as
   well with `sase project add gh:bbugyi200/gtd`, checking first with `--check`.
2. **Privacy.** Confirm with `gh repo view` that the project and every sidecar that
   holds beads, agents, plans, research or attachments is private. Stop if one is not.
3. **Private source.** In chezmoi, add `gtd_daily` to `bob_sase.private_sources` in
   `home/dot_config/sase/sase.yml`. Leave `gtd` out, because that would also block GTD
   tasks meant for a public project. After it lands, run `chezmoi update -a --force` on
   athena and apollo.
4. **Trial.** Give Bryan, through `/sase_gate`, one ready-to-paste capture draft: the
   `day-summary` template below with real dates, for a closed day that has no summary
   yet. Bryan adds it in place of that morning's copy chip and answers the gate.
5. **Read the result.** Use `sase bob preview`, `bob agents list` and the day's
   `summary_drafted` to check that the task routed to `gtd`, ran, and saved its draft.

If the worker declines because it was told never to edit vault files, add one narrow
exception in sase-bob, worded like the one for question tasks: a `bob periods draft`
command that the task's own recipe names. Both `src/bob_sase/draft.py` and
`src/bob_sase/prompt.py` carry the rule. Test it, deploy it on athena, and repeat the
trial.

One side effect to tell Bryan in the gate: the inbox notes also sit under `gtd`, so a
tagged task there will now route to this private project instead of being refused for
having none.

> [!decision] gtd_project = no Skip this phase with a `NO_COMMIT_REASON`. In `chores`,
> ship only templates without agents and leave the seven copy chips alone.

**Done when:** a summary added by hand was drafted by its agent, or the bead says
exactly why that can't work.

## Phase core

In bob-cli:

- `src/native/config/task_templates.rs`: the config block and its warnings.
- `src/native/task_templates/`: date names, the item model, the lookup, the draft
  rewrite, `check`, and the `list`, `show` and `check` commands. Take facts from the
  internal capture parser and its spans. Never write a second parser. Find the archive
  through the note's existing `done_tasks` setting.
- `bob templates` sits under "Tasks and projects" in `bob --help`. Bare `bob templates`
  lists.
- `list -f json` (`schema_version: 1`) has `today`, `warnings[]` and `templates[]`. Each
  has `id`, `name`, `key`, `agents` (does it start any), `problems[]`, and `tasks[]`
  with `title`, `block_id`, `route`, `path`, `archive`, `state` (`missing`, `open`,
  `closed`, `archived`, `always`) and `waits_for[]`. `route` and `path` are null when
  the draft names no note.
- `show -f json` adds `draft`, `missing`, `spans` and `open` (`path` and `block_id` of
  the last existing task, or null). With nothing missing, the draft is empty.
- `-i, --into NOTE` on `show` says where tasks without a route go. The default is
  capture's own.

Human output is colored and shows each template's letter, name, state and tasks.

**Tests:** every date name, including Monday and Tuesday for `{last-week.sunday}`, week
53, New Year, and just before and after midnight; double braces inside a recipe; each
`check` rule with a good and a bad template; each row of the lookup table; a note
without an archive; the exact `~note:id` rewrite; a config with one broken entry among
good ones.

**Done when:** `show` prints a draft that `bob capture --dry-run` accepts unchanged for
all four templates below, and `list` reads each destination note only once.

## Phase add

- `bob templates add ID [-f human|json] [-i NOTE] [-n]`. Plan and commit in process with
  the capture planner, so it links agents into today and checks everything a normal
  capture does. Refactor a small internal entry point out of `src/native/capture/mod.rs`
  instead of spawning `bob`.
- Nothing to add is a success: `✓ Week review · already added`, exit 0, with `open` in
  JSON.
- If a note changed between planning and writing, plan once more. Two presses at the
  same moment add one set.
- JSON lists `added[]`, `existing[]`, `dropped_links[]` and `open`.
- Add the commands to the Command Mode catalog. `add` runs directly, writes, and has a
  dry-run preview. Complete template IDs in the shell, showing their names.
- Write `docs/task-templates.md`: what a template is, setting one up, date names, the
  "once" rule, `check`, how it differs from `%t`, and the JSON. Link it from
  `docs/capture.md`.
- Add a `task-templates` probe to `scripts/dev/bob-host-currency`.

**Tests:** press twice; day then week; week then day; week on a Tuesday; after the task
is closed, canceled and archived; a missing daily note; a note edited during the write;
an agent run, which must be refused with nothing written; a draft with no route, with
and without `-i`.

**Done when:** all of those leave exactly one task per ID, and a failed add leaves every
file byte-identical.

## Phase panel

In bob-mac-capture, on the shelf that `Ctrl-T` already opens:

- Two groups: **Templates** (named) above **Recent templates**. Hide a group that is
  empty.
- A named row shows its letter, name, tasks and state: `＋ 2`, `＋ 1 of 2` or `✓`.
- Named templates claim their letters. Recent ones keep `1–9` and `0` and take the
  letters that are left, in the same order as today.
- A letter selects the row and asks `bob templates show ID -f json` afresh. The draft
  goes in as ordinary text, as one undoable edit, with the usual preview. `⏎` captures
  it.
- With nothing missing, no text goes in. The panel says
  `Week review · already added · ⏎ opens it`, and `⏎` opens that task in Obsidian.
- Named rows can't be deleted or checked out from the panel. `Ctrl-T`, `Esc` and
  `Ctrl-[` keep their meaning.
- Refresh the list when the recent templates refresh, never on the show path or while
  typing. An older `bob` shows only the recent ones.
- Update `docs/saved-templates.md`, `docs/keyboard.md` and `docs/protocol.md`.

**Done when:** `Ctrl-T`, `w`, `⏎` adds the tasks, the same keys open the last one
afterwards, and `Scripts/capture-perf-report` shows no lane slower than before.

## Phase card

In bob-plugins, inside `bob-chips`, so that one plugin owns templates in Obsidian:

- **A template store.** It runs `bob templates list -f json` after layout is ready, when
  the config file changes, when a run that writes tasks finishes, and when the day
  changes. It keeps the last good list and marks it old when a refresh fails. Before
  adding, it refreshes if `today` is no longer today.
- **State** comes from Obsidian's index of the task's note and archive, so a change
  shows at once without running `bob`.
- **The card**, on `Ctrl+T` (Ctrl on every system, also available as the command **Add
  tasks from a template**):

```text
╭─ ＋ Add tasks ──────────────────────────────────────────╮
│   d  Day summary       ✓ already added                  │
│ ❯ w  Week review       ＋ 1 of 2                        │
│   r  Quarter review    ＋ 3                             │
│                                                         │
│   ✓ Summarize 2026-12-27              gtd_daily         │
│   ＋ Draft the 2026-W52 review   🤖   gtd_daily         │
│      starts after Summarize 2026-12-27                  │
╰─ ⏎ add 1 · starts an agent · e edit config · Esc ───────╯
```

- A letter or the arrows select, and only `⏎` adds. When all is there, `⏎` reads
  **open**.
- A template without a route adds to the open note when that is an area or project note,
  and otherwise to the inbox. The preview always names the note.
- `e` opens the config file. With no templates yet, the card shows a three-line example
  and the same key. A template with a problem shows ⊘ and the reason.
- `Esc`, `q` and `Ctrl+[` close it. Adding goes through Command Mode's `run`, which
  saves open editors first and shows the result.

**Done when:** `Ctrl+T`, `w`, `⏎` works from any note and from none, pressing `⏎` twice
fast adds one set, and typing or scrolling never starts a process.

## Phase chip

- **Grammar:** `add [ "[" LABEL "]" ] ":" [ " " ] ID`, with the same prefix, label,
  escape and table rules as `copy:` and `run:`. An unlabeled chip shows the template's
  name. There is no fence form. With the plugin off, it reads as inline code.
- Render in Live Preview, Reading view, embeds, hover previews, and Tasks and Dataview
  results. Reuse the command chip's source-note and stale-span checks. Where the source
  note is unknown, the chip can't add.
- **One target rule.** Extend the existing `⌘↵` rule so command chips and task chips
  count together. Its result says which kind it found. `gy` still sees only copy chips.
- **Activation** uses the store from `card`, passes the chip's own note as `-i`, and
  never starts a second add while one is running.
- Style every state in the table above, plus focus, pressed, reduced motion, print and
  high contrast.

**Tests:** unit tests for the grammar, the target rule and each state; real Obsidian on
a scratch vault for `⌘↵` from anywhere on the row, a link on the same row, two chips, a
chip in a blocked chore, in last week's completed chore, in `mail/`, with a template
that doesn't exist, with an older `bob`, and across midnight.

**Done when:** one press adds the tasks and the chip turns to ✓ without a reload, and
scrolling a note of 50 chips starts no process.

## Phase author

- **Make or edit chip** (`Mod+Shift+Y`, `⌥Click`) gains a third kind, **Add**. Its text
  field becomes **Template** and completes from the store. A row lists the tasks it
  would add, and an unknown template blocks Save.
- Review all states in real Obsidian, in light and dark, on white rows and on the light
  red Blocked rows. Put them beside copy and command chips and attach the screenshots to
  the bead. Fix what looks wrong. Pink on a Blocked row is the weakest pairing.
- Document task chips in `docs/bob-chips.md`. In `docs/copy-card.md`, stop calling copy
  formats "task templates".
- Deploy with `bob plugins sync`.

> [!decision] command_chip_note In `glossary:command-chip`, say that `⌘↵` counts task
> chips on the line and in the task too. Use `/sase_memory_write`.

> [!decision] record Add `decisions:task-chips-name-a-template`. It says a chip holds a
> template ID and never task text, so that the prompt has one home and a synced note
> can't change an agent's instructions. Use `/sase_memory_write`.

**Done when:** a chip can be made, edited and changed to another kind without typing its
syntax.

## Phase chores

**1. Ship the templates.** In chezmoi, add this to `home/dot_config/bob/config.yml`,
with a comment that explains each key and says older builds ignore the block:

```yaml
task_templates:
  - id: day-summary
    name: Day summary
    key: d
    draft: |
      Summarize {yesterday} ^day-{yesterday} %o:agent %o:hide %sase: Run `bob periods brief {yesterday}` and follow it. Save only with `bob periods draft`, the one vault write this task allows. Never commit; vault sync does. Return only the word count.

      @@gtd_daily
```

The other three have the same recipe for each task, with that task's own period:

| Template                         | Key | Tasks, in order                                                                                               |
| -------------------------------- | --- | ------------------------------------------------------------------------------------------------------------- |
| `week-review`, Week review       | `w` | `^day-{last-week.sunday}`, then `^week-{last-week}`                                                           |
| `quarter-review`, Quarter review | `r` | `^day-{last-quarter.last-week.sunday}`, then `^week-{last-quarter.last-week}`, then `^quarter-{last-quarter}` |
| `year-review`, Year review       | `y` | `^year-{last-year}`                                                                                           |

Each "then" is `~^…|"starts after"`. The week uses its own Sunday, not "yesterday", so
it is still right on a Tuesday. The year has no link, because Bryan corrects the quarter
review first. `%m:@xlarge` goes, because it is already the default for dispatched tasks.
After it lands, run `chezmoi update -a --force` on athena, apollo and the Mac, then
`bob templates check`.

**2. Bring the computers up to date.** Require `bob-host-currency` to pass with the new
probe and a Bob Chips marker for the Mac, athena and apollo. Never install the Mac app
or `bob` there yourself. If one is behind, ask through `/sase_gate`.

**3. Move the chores.** Offer one `/sase_gate` with the exact diff and a no-write
choice. The approved command takes the vault lock, replaces only the spans below in the
open occurrences, stops if a span is missing or appears twice, and restores the file if
a check fails. Match the spans and not whole lines, because the dates change daily.

| Chore                             | The prompt becomes                                                                                |
| --------------------------------- | ------------------------------------------------------------------------------------------------- |
| Summarize yesterday               | `` `add: day-summary` ``                                                                          |
| Start last week's review draft    | `` `add: week-review` ``, dropping "after **Summarize yesterday** …", which the template now does |
| Weekly review                     | ``(still empty? `add: week-review`)``                                                             |
| Start last quarter's review draft | `` `add: quarter-review` ``, dropping "one agent can do both, week first"                         |
| Quarterly review                  | ``(still empty? `add: quarter-review`)``                                                          |
| Start last year's review draft    | finish the Quarterly review first, then `` `add: year-review` ``                                  |
| Yearly review                     | ``(still empty? `add: year-review`)``                                                             |

Each keeps its "done once the agent runs, or when …" text, dates and repeat rule. **Ack
external events** does not change. If Bryan declines, put the seven lines in the reply,
ready to paste.

> [!decision] forever_tasks Change nothing on that task. Tell Bryan which half is now
> covered, so its text can be narrowed to counts and badges.

> [!decision] forever_tasks = no The same gate also offers to cancel it as
> `obsoleted by` this task.

If `route` ended without a working agent, skip step 3, ship no agent templates, and say
so.

**Done when:** the seven chores show pink chips, `bob templates check` is clean on all
three computers, and Bryan has added at least the day summary with `⌘↵`.

## Landing this epic

The land agent repeats these in a scratch vault, against the landed code: press twice;
day then week; week on a Tuesday; after archiving; across midnight; week 53; a template
with a typo in its link; a chip in last week's completed chore. It then checks the live
chores, read-only.

Before it closes this epic, it records the sponsoring bead's return, and then closes
that bead if it is still open:

```sh
sase bead return bob-cli-18s -o done \
  -s "Task templates and pink task chips add dated agent tasks; the gtd_daily chores use them" \
  -v "On a gtd_daily chore press ⌘↵: its tasks appear and the chip turns to ✓. Press again: it opens the task. Ctrl+T, w, ⏎ does the same anywhere" \
  -e <this plan's plan: ref> \
  -e research:202612/task_templates_and_task_chips/task_templates_and_task_chips__final.md
```

Adjust the summary, and use `partial`, if the chores did not move.

## Later, not in this epic

- **`bob tick` on the Mac adds the day summary each morning and the week review on
  Mondays.** Two chores would then disappear. Wait until the chips have earned trust.
  Offer it as a task bead through `/sase_new_task` at landing.
- Saving a template from the capture panel.

**A cost to accept:** each of these agent tasks comes back for review, which a pasted
prompt never did. `%o:hide` keeps them out of the REVIEW lane, but `]a` still counts
them.
