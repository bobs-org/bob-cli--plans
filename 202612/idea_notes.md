---
tier: epic
title: Idea notes for parked tasks
goal: "A large area or project note can name an idea note that holds its parked tasks. A
  background pass moves tasks in and out by what they are now, every Bob tool still
  treats them as the owner's tasks, and the owner's card links to the note with a count
  for each priority.

  "
research:
  - ref: research:202612/idea_notes_for_parked_tasks/idea_notes_for_parked_tasks__final.md
    why:
      Sets the placement rule, the background mover and its safety limits, the note's
      type and frontmatter key, the card row, and the rollout order
decisions:
  due_tasks:
    ask:
      May a task whose date arrives wait in the idea note until you answer it or the day
      ends?
    choices:
      wait:
        Stays under Due today until answered; about 116 moves in the replayed history
      go_home:
        Goes home as soon as it is due; about 611 moves, and most park again within 3
        days
    default: wait
    why: 256 of 288 trips home ended with the task parked again within three days
    answer: wait
  no_gain:
    ask: If the first phase shows no speed gain you could feel, should the work go on?
    choices:
      carry_on: Continue, because the main note is easier to read either way
      ask_first: The first phase asks you before any other phase starts
    default: carry_on
    why: The main note drops to about half its size, and archiving saves far less
    answer: carry_on
  old_notebook:
    ask:
      May the old sase_ideas notebook be renamed so the new idea note can use that name?
    choices:
      rename: You rename it in Obsidian before turning sase on, and its links follow
      other_name: The notebook stays, and the sase idea note becomes sase_parked
    default: rename
    why: sase_ideas is the name you asked for, and a notebook can never hold tasks
    answer: rename
  idea_note_strand:
    ask:
      Add the "idea note" glossary strand that requirement 2 asks for (off until you
      turn it on)?
    memory:
      - glossary:idea-note
    default: false
    answer: true
  related_memory:
    ask:
      Also update three related glossary strands and record the one-home rule as a
      decision?
    memory:
      - glossary:area-note
      - glossary:area-card
      - glossary:project-card
      - decisions:idea-notes-share-one-home
    default: false
    answer: true
phases:
  - id: profile
    title: Measure big notes in real Obsidian
    depends_on: []
    size: medium
    description:
      "profile: in bob-plugins, add a big-note mode to the Obsidian profiler, record
      typing, saving and priority-roll times for sase and bob whole and split, and speed
      up the note-settle pass."
  - id: pair
    title: The idea note type and its owner
    depends_on:
      - profile
    size: medium
    description:
      "pair: in bob-cli, recognise the idea_note type and key, add one shared owner
      lookup with test vectors, read per-note settings from the owner, and write the
      contract doc."
  - id: blocking
    title: Project blocking reaches the idea note
    depends_on:
      - pair
    size: medium
    description:
      "blocking: in bob-cli, treat tasks in a project's idea note as residents for
      blocking, unblocking, close recovery, and successor offers."
  - id: locate
    title: Find a task in either note
    depends_on:
      - pair
    size: large
    description:
      "locate: in bob-cli, make @owner+id and owner:id find a task in either note on
      every capture and task command, and refuse the idea note as a capture route."
  - id: gates
    title: One ID space, and the right gates
    depends_on:
      - pair
    size: medium
    description:
      "gates: in bob-cli, keep block IDs unique across the pair, teach merge, split,
      sync-merge and agent notes about idea notes, and refuse hand moves into one."
  - id: plugin_projects
    title: Project rules in the plugins
    depends_on:
      - pair
    size: medium
    description:
      "plugin_projects: in bob-plugins, add the owner lookup twin and use it for project
      blocking, recovery, keep-moving offers, and link checks."
  - id: lifecycle
    title: Project cancel, reopen, and counts
    depends_on:
      - blocking
    size: medium
    description:
      "lifecycle: in bob-cli, include idea-note tasks when a project is canceled or
      reopened, in its open-task count, and when deciding that a project is empty."
  - id: pickers
    title: Capture pickers and completion
    depends_on:
      - locate
    size: medium
    description:
      "pickers: in bob-cli, list parked tasks under their owner in every capture picker
      and completion, and prove the capture speed budgets still hold."
  - id: plugin_labels
    title: Labels, pickers, and a tolerant settings reader
    depends_on:
      - plugin_projects
    size: medium
    description:
      "plugin_labels: in bob-plugins, show owner › ideas in walk chips and pickers, read
      owner settings, and accept a settings report with or without the new idea_note
      row."
  - id: mover
    title: The mover and bob ideas sync, list, check
    depends_on:
      - gates
    size: large
    description:
      "mover: in bob-cli, build the placement rule and the two-way mover with replay,
      quiet check, brake and one-machine guard, behind bob ideas sync, list and check."
  - id: enable
    title: Turning a pair on and off, and the tick step
    depends_on:
      - lifecycle
      - pickers
      - plugin_labels
      - mover
    size: medium
    description:
      "enable: in bob-cli, add bob ideas enable and disable with previews, and run the
      sync as a bob tick step between tasks and tidy."
  - id: card
    title: The card row and the idea note's own card
    depends_on:
      - plugin_labels
    size: medium
    description:
      "card: in bob-plugins, add the Ideas row with P1 to P4 counts to Area and Project
      Cards, and a small card for the idea note."
  - id: settings
    title: The idea note setting
    depends_on:
      - enable
      - plugin_labels
    size: medium
    description:
      "settings: in both repos, add an Idea note row to the = settings editor that
      previews the moves, then turns the pair on or off through bob ideas."
  - id: drill
    title: End-to-end drills and the guide
    depends_on:
      - card
      - settings
    size: medium
    description:
      "drill: test interrupted, repeated and two-machine runs, rehearse sase and bob on
      a scratch vault copy, and write the user guide with the turn-on steps."
  - id: memory
    title: Glossary strand
    depends_on:
      - drill
    size: small
    description:
      "memory: add the idea-note glossary strand and the related memory notes, each only
      if its own memory decision was accepted."
proposed_by: bbugyi200.apollo.bob-cli-1bq.plan
proposed_with: claude/opus
parent_bead: bob-cli-1bq
decided_by: reviewer
decided_via: tui
create_time: 2026-12-31 13:25:21
status: wip
---

- **PROMPT:**
  [prompts/202612/idea_notes.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/idea_notes.md)

# Idea notes for parked tasks

A **parked** task is Blocked and has a priority, P1 to P4. Today `sase.md` has 88 of
them and `bob.md` has 73. This plan lets such a note name a second note, its **idea
note**, to hold them. The main note then shows live work and is about half the size.

The feature ships turned off. Bryan turns it on for one note at a time.

**One switch needs a look before approving.** Requirement 2 asks for the glossary
strand, but `idea_note_strand` starts off. SASE lets a memory change start on only when
it finds the request in a prompt that was typed by hand, and this run was started from
the bead. Turn it on to get the strand.

## What Bryan will see

- `sase.md` names its idea note with one key: `idea_note: "[[sase_ideas]]"`. The idea
  note says `type: "[[idea_note]]"` and `parent: "[[sase]]"`.
- Give a task in `sase.md` a priority in any way. After the note has been quiet for 10
  minutes, the next background run moves the task to `sase_ideas.md`, usually within 15
  to 25 minutes. `bob ideas sync` runs the pass by hand.
- When the task is unblocked in any way, it goes back to `sase.md` the same way. The one
  exception is the day its own date arrives (see `due_tasks`).
- `@sase` stays the only capture route. `@sase+some-id` finds the task in either note.
- The Area or Project Card gets one row. The name opens the note, and a count opens that
  group. A level with no tasks is left out.

```text
💡 sase ideas    P1 11   P2 14   P3 55   ·  5 due
```

## Changes to the request

| Asked                                        | This plan                                               | Why                                                                                                                                                   |
| -------------------------------------------- | ------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| Setting or rolling a priority moves the task | A background pass moves any task that _is_ parked       | It covers every key, capture, hand edit, sync, and future writer. A move during the keypress would also read the whole vault and slow the review walk |
| Unblocked by any method: move it back        | Same, except on the day its own date arrives            | See `due_tasks`                                                                                                                                       |
| Every prioritized task                       | `^prj`, recurring, `#agent`, and `#ref` tasks stay home | Other rules depend on where they live. Today only reading tasks are affected, about 10                                                                |
| Maybe configure it in frontmatter            | Yes, per note, off by default                           | Only a few notes are big enough                                                                                                                       |

"That file being moved" in requirement 1 is read as "that task being moved".

## Where a task lives

One pure function decides, and the first match wins:

1. `^prj`, recurring, `#agent`, or `#ref`: **main note**.
2. Blocked, with exactly one valid priority: **idea note**. This holds even if its date
   has passed, because something else still blocks it.
3. Already in the idea note, Ready, scheduled for today, and not stamped fresh today:
   **stays**, under `Due today`.
4. Anything else, closed tasks included: **main note**. The nightly archive then handles
   closed tasks as usual.

Only top-level tasks are placed. Each moves whole, with its notes, logs, and subtasks.
"Today" is the day in Bob's time zone.

> [!decision] due_tasks = go_home Leave out step 3, the `Due today` group, and the `due`
> count on the card.

A task is left where it is, and reported, when Bob cannot be sure: two priorities, a
broken pair, or a block ID that both notes use.

The idea note has these groups under `## Tasks`, each a `###` heading: `Due today`,
`P1`, `P2`, `P3`, `P4`. Each is sorted soonest first, with undated tasks last. Empty
groups are left out. Only the mover sorts, so rows never jump while Bryan reads.

## Who owns what

Two separate rules keep a half-broken pair harmless:

- **Reading** follows the idea note's own `type` and `parent:`. Its tasks count as the
  owner's even if somebody deletes the owner's key.
- **Moving** needs both links to agree. Deleting `idea_note:` by hand moves nothing, and
  `bob ideas check` reports it.

`@sase+id` follows the owner's key straight to the second file. It never scans the
vault.

## Where the code differs from the report

- **`@sase_ideas` is not refused today.** Bob accepts a capture to any untyped note
  (`bob capture --dry-run "@work_ideas …"` writes a task), so `locate` adds the refusal.
- **A new settings row would break typed settings in the installed plugins.** They
  accept the base rows alone or with every added row, and nothing else (`298w`,
  `propertyEditorSettingsContractShape`). So `plugin_labels` lands a tolerant reader
  before `settings` adds the row to `bob`.
- **"Both copies match exactly" needs care.** A move rewrites the task's `[id::]` field,
  because that field contains the note name. The replay check must compare the existing
  copy with _what the move would write_, not with the old text.
- **Many parked tasks have no block ID:** 27 in `sase.md` and 18 in `bob.md`. The mover
  selects tasks by position in the guarded text, not by ID, and adds no IDs.
- **The shared move engine refuses closed tasks and closed projects.** The mover needs
  both, for example after a project is canceled.

## Phases

Every bob-cli phase runs `sase tool run check`. Every bob-plugins phase runs `npm test`
and then `bob plugins sync`. No phase edits a vault note. Each phase updates the docs
its change makes wrong, and `docs/idea-notes.md` is the contract.

### `profile`: measure first (bob-plugins)

- Add a big-note mode to `scripts/obsidian-perf.cjs`. In the scratch vault it opens a
  named note and times typing, saving, and one Alt+P roll. It does this with the note as
  it is, and again with its parked tasks moved to a second note.
- Run it on athena for `sase` and `bob`. Put the numbers in
  `docs/develop/editor-performance.md` and on the phase bead.
- Speed up `taskSettleNote` and `taskAnatomyNoteModel` where the profile points.
  Together they took 29 ms on `sase.md`. Output must not change, and the shared settle
  vectors must still pass.

> [!decision] no_gain = ask_first If typing, saving, and rolling are all no faster on
> the split note, this phase shows Bryan the numbers and asks through `/sase_questions`
> before it closes.

### `pair`: the type and its owner (bob-cli)

- Add `frontmatter_is_idea_note` beside `frontmatter_is_notebook` in `projects/scan.rs`.
- Add a small `idea_notes` module with three answers: the owner of an idea note, the
  idea note of an owner (one link lookup), and whether the pair is sound. An unsound
  pair gets a stable reason code, such as a missing note, the wrong type, a one-way
  link, or two owners.
- Put the cases in `tests/fixtures/idea_notes/vectors.json`. Both repositories test
  against it.
- Read per-note settings such as `task_refresh` from the owner.
- Prove with tests what already works through `parent:`: home, root parent, clock, task
  type, and Stats.
- Write `docs/idea-notes.md`.

### `blocking`: project blocking (bob-cli)

- Give `ProjectContext` and `ProjectTree` (`project_dependencies/`) a view that includes
  the idea note, and use it in reconcile, capture-time checks, and close recovery. Today
  each looks only in the file that holds `^prj`.
- Residents in the idea note get and lose `#prj_is_blocked` with the rest, recover when
  the project does, and appear in successor and keep-moving offers.
- A `^prj` that depends on one of its own parked tasks must not block its own project.

### `locate`: find a task in either note (bob-cli)

This is the widest change, about 50 places, so it gets its own plan first.

- Add one resolver from (route, block ID) to a file and task. It looks in the owner,
  then in the owner's idea note. Do not change `relative_target`, which has no block ID
  to work with.
- Use it for `@route+id` and its forms, `&note:id`, and the `owner:id` locators of
  `bob task` commands. A hit in both notes is refused and names both.
- `sase_ideas:id` and existing links to `[[sase_ideas#^id]]` keep working.
- Refuse `@sase_ideas` as a route: `sase_ideas holds parked tasks; use @sase`. Follow
  the notebook refusal in `capture_notebooks.rs`.
- Show capture bench results before and after.

### `gates`: IDs and eligibility (bob-cli)

- New block IDs avoid every ID in both notes. `BlockIdReservations` in `collect_done/`
  is the closest model. Route the per-note checks through `block_ids_in_use.rs`.
- The four copies of the "area or project" test each decide on purpose. Task merge and
  the vault-sync block merge accept an idea note as a place that holds tasks. Lane
  grouping and the archive keep skipping it.
- `bob task move` and `bob ref reparent` refuse it as a destination and name the owner.
- An agent note's `parent:` stays on the owner. Only its `task:` link follows the block.

### `plugin_projects`: project rules (bob-plugins)

- Add an owner lookup as a shared twin file, tested against the `pair` vectors.
- Use it in the cycler (`projectDependencyInfo`, recovery, offers, keep-moving),
  navigation (`collectProjectNoteTaskRows`, schedule and depends-on cascades), and
  block-id-prompt (the link check). The result must match `blocking`.
- New block IDs made in the plugins avoid the partner note's IDs.

### `lifecycle`: cancel, reopen, counts (bob-cli)

- Canceling a project also cancels its parked tasks, with the same Cancel Log entry.
  Reopening restores them wherever they are by then.
- `open_task_count`, `open_unhidden_count`, and the "empty project" rule include the
  idea note. A project whose remaining tasks are all parked is not empty.
- The Ready cap does not change. It still counts the main note only.

### `pickers`: capture lists (bob-cli)

- The `:` and `&` pickers, the Go To list, drawers, task IDs, and completion list a
  parked task under its owner, shown as `sase › ideas`, and insert `@sase+id`.
- `sase_ideas` never appears as a destination.
- Keep the capture budgets: one extra file read at most, warm caches only, and no lane
  more than 20% slower.
- Mac Capture should need no Swift change. If it does, record that on the phase bead.

### `plugin_labels`: labels and settings reader (bob-plugins)

- Walk chips, task search, and link pickers show `sase › ideas`. "This note" ranking
  covers both notes.
- Per-note settings such as `task_refresh` come from the owner.
- Add `idea_note` to the known note types, so nothing calls it a record.
- Accept a settings report with none, some, or all of the added rows, in order. Test
  this plugin against today's `bob` output and against output with the new row.

### `mover`: the background pass (bob-cli)

This phase moves real tasks, so it gets its own plan first.

`bob ideas sync` works in this order:

1. Read only the paired notes. If every task is where it belongs, stop: no lock, no
   write.
2. With `--settle 10m`, skip a pair edited in the last 10 minutes. `bob tick` passes it,
   as it does for `tidy`. A sync that Bryan runs by hand does not wait.
3. Take the vault lock, sync, and plan again on fresh text.
4. Make one plan for all moves, using the transplant and link repair in `task_move/`.
   Group and sort both notes in the same write, so reconcile has nothing left to change.
5. Write the new copies first, repaired links next, and the old copies last. Commit
   once.

Safety rules:

- **One machine.** If a machine is enrolled for the note queue, only that one moves
  tasks. With no enrollment, any host listed in `notes.servers` refuses. Read-only
  commands and previews run anywhere.
- **It finishes what it started.** If a run stops halfway, the next one removes the old
  copy only when the new copy is exactly what the move would write. Otherwise both stay
  and `check` names them.
- **A brake.** More than 25 moves in one run stops before writing anything. `--max N`
  overrides it.
- **A collision is never renamed.** The task stays and is reported.
- **A second run changes nothing.**

`bob ideas list` shows each pair, its counts per level, tasks due today, and other notes
with 20 or more parked tasks. Plain `bob ideas` runs `list`. `bob ideas check` reports
broken pairs, tasks in the wrong note, duplicates, and IDs that both notes use. All
commands support `-f json`, and every long option gets a short alias.

### `enable`: on, off, and every 15 minutes (bob-cli)

- `bob ideas enable <note>` creates the idea note, adds the key, and moves the first
  batch without the brake. `-n` previews it. `--name` picks another file name. It
  refuses a closed project and a file name already in use, and says what the existing
  note is. Running it again finishes an interrupted start.
- `bob ideas disable <note>` brings every task home and removes the key. It deletes the
  idea note only if nothing else is written in it.
- Add an `ideas` step to `bob tick`, after `tasks` and before `tidy`, every 15 minutes.
  It runs `bob ideas sync --settle 10m`, and is skipped when there are no pairs or this
  is not the moving machine. A task it had to leave alone does not fail the step. The
  brake does.
- Do not add the step to the shared config. An older Bob stops on a step name it does
  not know.
- This phase waits for the readers, so nobody can turn on a pair that other parts
  misread.

### `card`: the row and the small card (bob-plugins)

- Add the Ideas row under the chips on Area and Project Cards, in a new source fragment,
  because the card files are near the 1,000-line limit. It folds with the rest of the
  card.
- Reuse the signal-bar priority marks (`135-priority-marks.js`) in their quiet style.
- Counts come from the Tasks data Obsidian already holds. Each level counts every open
  task of that priority in the file, due ones included. If the data is missing, show
  only the link, never zeros. Painting never starts `bob`.
- Clicking a count opens the idea note at that heading. Clicking `due` opens
  `Due today`.
- The idea note gets a small card: a link to its owner, the total, the same counts, and
  the next date. Use the notebook card as the model.
- The project card's `N open` includes parked tasks, because `lifecycle` changed that
  count.
- Check the look in light and dark themes, in a narrow pane, and with one, four, and no
  levels.

### `settings`: the control (both repositories)

- Add an `idea_note` row to the area and project settings contract in
  `props/contract/settings.rs`, after `agent_instructions`. The generic setter refuses
  it and points to `bob ideas enable`.
- In the `=` editor, the row shows the idea note's name or `Off`. Choosing it runs the
  preview and says how many tasks and notes would change. Enter then runs `enable` or
  `disable`.
- On a machine that may not move tasks, the row is read-only and says why.
- Update the coverage test in `props/editor_coverage.rs` and the plugin's settings
  tests.

### `drill`: prove it and explain it (both repositories)

- **Interrupted:** stop the mover after each write. The next run must finish with no
  task lost or doubled.
- **Repeated:** a second run makes no change and no commit.
- **Two machines:** in the style of `tests/cli/conflict_drill.rs`, a server adds a note
  to a parked task while the Mac moves it. Nothing is lost, and anything Bob cannot
  merge is an open conflict.
- **Every way in and out:** Alt+P, reroll, capture `%p` and `%s`, a decay step, a hand
  edit, and a synced edit. Then a date arriving, a closed prerequisite, an unblocked
  project, release, close, and cancel. Also cover midnight for a due task nobody
  answered.
- **Rehearsal:** on a scratch copy of the vault, enable `bob` and `sase`, sync, and
  disable. The same tasks must exist afterwards, and every link to them must open. About
  70 and 78 tasks should move. Record how long a sync takes, the capture bench, and the
  `profile` numbers again.
- Check that the card counts match `bob ideas list`.
- Write the guide "Keep parked tasks in an idea note", with the turn-on steps below.

### `memory`: glossary (bob-cli)

> [!decision] idea_note_strand Add the `idea-note` strand from the report's draft,
> corrected to match what shipped. Keep these points: what "parked" means, the two
> links, that it is storage and never a home, what moves a task each way, what never
> moves, the card row, and how it differs from a notebook and from `done/`.

> [!decision] related_memory Also update three strands and add one record. `area-note`
> lists the only places a task may live outside an area or project, so it needs this
> exception. `area-card` and `project-card` should mention the row. The record says that
> a pair of notes counts as one home, and extends
> `decisions:projects-block-from-prj-line`,
> `decisions:subprojects-inherit-project-blocking`, and
> `decisions:project-cancel-takes-its-work`.

`related_memory` is off by default because the report proposed it and the request did
not. If it stays off, `area-note` will be out of date once a pair is turned on.

If both decisions stay off, this phase changes nothing and says so when it closes.

## Turning it on (Bryan, after landing)

1. Update Bob and the plugins on the Mac, athena, and apollo.
2. On the Mac, run `bob ideas enable bob -n`, read the preview, then run it without
   `-n`. The `=` settings row does the same.
3. Use it for a week. Expect about three moves a day for both notes together, and no new
   entries in `bob conflicts`.
4. Rename the old `sase_ideas` notebook in Obsidian, for example to `sase_zorg_ideas`.
   Then enable `sase`.

To go back, run `bob ideas disable <note>`.

> [!decision] old_notebook = other_name Skip the rename in step 4 and run
> `bob ideas enable sase --name sase_parked`.

## Governing decisions

- `decisions:task-status-is-derived` and `decisions:task-lanes-are-sticky`: the mover
  reads status and never sets it.
- `decisions:servers-queue-note-writes` and `decisions:sync-merges-task-blocks`: one
  enrolled machine writes, and concurrent edits merge by task.
- `decisions:lane-sections-follow-the-lanes`: lane groups stay in the main note only.
- `decisions:note-ready-cap-counts-the-lane`: the cap still counts by file.
- `decisions:walk-landings-take-half-a-second`: nothing here runs during an answer.
- `decisions:capture-keystrokes-have-latency-budgets` and
  `decisions:mac-capture-is-a-thin-client`: capture changes stay in Bob and are
  benchmarked.
- `decisions:card-editors-cover-authored-type-fields`: the new key ships with its editor
  row.
- `decisions:notebook-routes-write-notes` and
  `decisions:reference-parent-is-projected-eagerly`: unchanged, which is why notebooks
  and reading tasks stay as they are.

## Not in this plan

- Moving reading tasks (`#ref`). A reference's `parent:` must match its reading task's
  note.
- Commands that scan the whole vault, such as `bob plan`. The report measured no real
  gain there.
- Renaming `dev_ideas` and `gtd_ideas`, or turning on any other note.

## Landing

The land agent checks that the drills pass and that no vault note was changed. Before it
closes this epic, it records the return for the sponsoring bead:

```bash
sase bead return bob-cli-1bq -o done \
  -s "Idea notes: parked tasks move to a second note, with card counts; off until enabled" \
  -v "On the Mac run bob ideas enable bob -n, then without -n; check the bob card row and bob ideas list" \
  -e <this plan's ref> \
  -e research:202612/idea_notes_for_parked_tasks/idea_notes_for_parked_tasks__final.md
```
