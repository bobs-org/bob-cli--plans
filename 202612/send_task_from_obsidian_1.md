---
tier: epic
title: File a task as a note with Ctrl+Shift+M
goal:
  Ctrl+Shift+M in Obsidian still moves a task instantly, and can now also file it as a
  note bullet under any H2 in this note or another one, creating the heading when it is
  missing. The original is cancelled with a link to its new home, the cursor lands on
  the new bullet, and Undo restores every file that changed.
phases:
  - id: repair
    title: Fix what `bob task merge` gets wrong for sections
    depends_on: []
    size: medium
    description:
      "repair: bob-cli fix(task-merge) so a task filed into a section leaves Today in
      the same write, quoted headings keep their exact spelling in every note type,
      bullets land above the first subheading, repeats name the real heading, and custom
      merge labels work. Ships on its own."
  - id: rows
    title: Work out what each picker row says and does
    depends_on: []
    size: medium
    description:
      "rows: bob-plugins feat(navigation) adding the pure, fully tested model behind the
      picker: reading the box, ranking and grouping rows, the create and near-miss rows,
      and when Enter must ask twice. No visible change yet."
  - id: contract
    title: Let bob file tasks with no ID and report exactly what it wrote
    depends_on:
      - repair
    size: medium
    description:
      "contract: bob-cli feat(task-merge) accepting `note@hex8` sources for note
      destinations, and adding planned paths, before and after hashes, final line
      numbers, and a one-line summary to the JSON."
  - id: bridge
    title: Give the plugins every merge destination and a complete Undo
    depends_on:
      - contract
    size: medium
    description:
      "bridge: bob-plugins feat(ledger-tools) extending `api.taskMerge` to sections,
      notes, and tasks with no ID, adding a reader for the places inside a note, and
      fixing the Undo on Ctrl+Shift+L merges so it restores every changed file."
  - id: picker
    title: Send task to… files tasks as notes
    depends_on:
      - rows
      - bridge
    size: medium
    description:
      "picker: bob-plugins feat(navigation) turning the Ctrl+Shift+M picker into Send
      task to…, with `#` and Tab for sections, filing into sections, notebooks, prose
      notes and records, landing on the bullet, review parking, and Undo."
  - id: preview
    title: Show the real result before Enter
    depends_on:
      - picker
    size: small
    description:
      "preview: bob-plugins feat(navigation) adding the strip that shows the dry run's
      heading, bullets, effects, and refusals without slowing typing, plus a test of the
      whole gesture in real Obsidian."
  - id: tasks
    title: Merge into tasks and drawers from the same box
    depends_on:
      - preview
    size: medium
    description:
      "tasks: bob-plugins feat(navigation) adding `+` for tasks and drawers, the
      pre-filled ID prompt, Today successor offers, and filing from a project's own
      `^prj` task. Cut first if it needs special cases."
  - id: guide
    title: Document the new key
    depends_on:
      - tasks
    size: small
    description:
      "guide: bob-cli docs adding a short how-to for sending a task from Obsidian and
      correcting every page that says Ctrl+Shift+M only moves tasks."
decisions:
  other_notes:
    ask: Which other notes may a task be filed into?
    choices:
      current:
        Areas, projects, notebooks, prose notes and records, the same as `>` today
      named_sections:
        Also a named section of a reference or untyped note, here and in `>`; daily
        notes stay refused
    default: current
    why:
      Nearly every open task lives in an area or project, and the rest can be added
      later
    answer: current
  enter:
    ask: What should Enter do when you file a single, ordinary task?
    choices:
      file_and_follow: One Enter files it, and the cursor goes to the new bullet
      file_and_stay: One Enter files it, and the cursor stays on the cancelled task
      confirm_and_follow:
        Every filing asks for a second Enter, then the cursor goes to the new bullet
    default: file_and_follow
    why:
      The row names the outcome, Undo is one click away, and moves already follow the
      task
    answer: file_and_follow
  keep_without_id:
    ask: Should a task with no block ID be filed without getting one?
    default: true
    why: 262 of about 700 open tasks have no ID, and nothing links back to the original
    answer: true
  speed_up_bob:
    ask: Should this epic also make `bob task merge` faster before the picker ships?
    default: false
    why: About 1.7 s behind a clear "Filing…" is fine for an occasional action
    answer: false
  memory_send_task_record:
    ask:
      Add a decision record saying moves stay in the plugin and everything else on this
      key goes through `bob task merge`?
    memory:
      - decisions
    default: false
    answer: true
proposed_by: bbugyi200.apollo.research.bob-cli-16l.plan
proposed_with: claude/opus
parent_bead: bob-cli-16l
decided_by: reviewer
decided_via: tui
create_time: 2026-12-25 09:39:55
status: wip
---

- **PROMPT:**
  [prompts/202612/send_task_from_obsidian_1.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/send_task_from_obsidian_1.md)

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                                                     | Why                                                                  |
| ------------ | ---------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| derives-from | [research:202612/ctrl_shift_m_send_task/ctrl_shift_m_send_task__final.md][1] | The swarm's final report; this plan builds the design it recommends. |

[1]:
  https://github.com/bobs-org/bob-cli--research/blob/HEAD/202612/ctrl_shift_m_send_task/ctrl_shift_m_send_task__final.md

<!-- sase:links:end -->

# File a task as a note with Ctrl+Shift+M

## Why

This is Bob task `bob.md#^better-ctrl-shift-m` (bead `bob-cli-16l`): give Ctrl+Shift+M
everything the `>` capture syntax can do, above all turning a task into a note bullet
under an H2 in this note or another, creating the heading if needed.

The report `research:202612/ctrl_shift_m_send_task/ctrl_shift_m_send_task__final.md`
recommends building it, and this plan adopts its design. `bob task merge` already
reaches every destination `>` does, so most of the work is a picker. Two things come
first: the merge has bugs this key would expose, and it refuses the 37% of open tasks
that have no block ID.

## What it does

The command is renamed **Send task to…**. Its ID (`move-tasks-to-note`) and hotkey stay.

| You type        | Enter does this                        |
| --------------- | -------------------------------------- |
| `sase`          | Moves the task there, exactly as today |
| `#ideas`        | Files it under `## Ideas` in this note |
| `sase#ideas`    | Files it under `## Ideas` in `sase`    |
| `dev_ideas`     | Adds a note to that notebook           |
| `question/disk` | Adds a note to that record             |
| `sase+upg`      | Merges it into that task               |

- **Enter does what the highlighted row says.** Every row names its outcome.
- **`#` or Tab looks inside the highlighted note.** In an empty box, `#` means this
  note. An exact name beats the highlight, so `dev#` always means `dev`.
- **Esc, or Backspace in an empty box, goes back one step.** Esc on the first screen
  closes the picker. `Ctrl+[` and `q` do whatever Esc does.

```text
+--------------------------------------------------------------+
|  Send task to…                                               |
|  Try the noodle place · 2 notes                              |
|  > dev                  type # for a section in this note    |
+--------------------------------------------------------------+
|  STAYS A TASK                                                |
|  [dev_plex_hack_patch   WIP                          move ]  |
|  BECOMES A NOTE                                              |
|   dev                   this note          pick a section >  |
|   dev_ideas             Notebook                     note    |
+--------------------------------------------------------------+
|  Enter move     # sections     Esc close                     |
+--------------------------------------------------------------+
```

After `#ideas`:

```text
+--------------------------------------------------------------+
|  Send task to…                                               |
|  Try the noodle place · 2 notes                              |
|  [ dev > section ]  ideas                                    |
+--------------------------------------------------------------+
|  [+ Ideas                                    new section  ]  |
+--------------------------------------------------------------+
|  ## Ideas                                                    |
|  - Try the noodle place                                      |
|      - 2 notes copied                                        |
|  The task here is cancelled and links to the note.           |
+--------------------------------------------------------------+
|  Enter file it     Backspace back     Esc back               |
+--------------------------------------------------------------+
```

## Changes to the original request

1. **The original task stays, cancelled**, with a link to its new home. That is what `>`
   does, and old links keep working.
2. **Reading tasks are linked and stay open**, also as `>` does.
3. **"Another file" means areas, projects, notebooks, prose notes, and records.** Bob
   refuses the rest. This is the change most worth a veto: the epic that taught `>`
   about records and notebooks left other note types for this task. See `other_notes`.
4. **The key matches the destinations of `>`, not its typing.** The source is the task
   under the cursor, plus a count.
5. **`<` stays out.** It creates a task; this key sends one that exists.
6. **Filing needs the desktop app**, because it runs `bob`. Moves still work on mobile.

## Governing decisions

- `decisions:task-move-never-advances-the-walk`: filing follows the task and parks the
  `]s` review, like a move.
- `decisions:reference-parent-is-projected-eagerly`: moves stay in the plugin and never
  spawn bob.
- `decisions:notebook-routes-write-notes`, `decisions:prose-notes-are-owned-prose`,
  `decisions:record-section-bullets-select-record-h2s`: where a bullet goes in each note
  type. The plugin never works this out itself.
- `decisions:q-and-ctrl-bracket-mirror-esc` and
  `decisions:task-pickers-toggle-closed-with-cmd-x`: closing keys.
- `decisions:capture-keystrokes-have-latency-budgets`: at most one `capture-complete`
  process at a time, latest text wins, rows never blank.
- `decisions:task-log-entries-are-stamped-at-write`: the Cancel Log entry on the
  original.
- `decisions:bob-cli-releases-ride-a-daily-train`: the plugin may arrive before the bob
  it needs, so it checks for fields, not versions.

## Where the code differs from the report

- **Unquoted capitals are not kept.** `#iOS-ideas` becomes `Ios Ideas`, so the picker
  must quote any text that has a capital or special character.
- **`docs/task-merge.md` promises that `-s` creates a heading "as typed".** The code
  title-cases it, as capture does. Keep one rule everywhere: quotes mean exact, no
  quotes means Title Case. Correct the sentence.
- **An unclosed quote does return rows.** The picker still sends the closed form.
- **Filing into a note never re-points a waiting task or offers a Today successor.** Bob
  refuses the first and produces the second only for task destinations. Those two
  reasons to ask twice arrive with `tasks`.
- **A cold Enter takes longer than 1.7 s.** Undo needs to know which files will change
  before the write, so a dry run always comes first. If its result is not ready, expect
  about 2.7 s.
- **The insertion helper behind the subheading bug is shared** (`h2_insert_position`,
  also used by drawers, sub-bullets, and tidy). Change only the merge's section path.

## Shared contract

`contract` builds this and `bridge` reads it. Everything is additive to schema 1, and
absent fields are omitted, as today.

| Field                  | Meaning                                                                                                           |
| ---------------------- | ----------------------------------------------------------------------------------------------------------------- |
| `planned_paths[]`      | Every file the run writes, on dry and live runs                                                                   |
| `write_images[]`       | `{path, before_sha256, after_sha256}`, the shape `bob task relate` already emits                                  |
| `summary`              | One Bob-written sentence for the strip and the notice, for every destination                                      |
| `merges[].source.key`  | `path@hex8` or `path@hex8~N`, the key `bob agents` already accepts. For a task with no ID, `block_id` is omitted. |
| `merges[].landing`     | `{path, line, text}` of the new bullet in the final text                                                          |
| `merges[].retired`     | `{path, line}` of the original in the final text                                                                  |
| `merges[].target.line` | Unchanged meaning, but now correct after bob settles the file                                                     |

`rows` and `bridge` share the `capture-complete` row shape that exists today. The draft
is `@<source note>+x > @<destination>#<text>`; the source need not exist. Use `title`,
`replacement`, `creates`, `consequence`, `kind`, `group`, and `place_menu`.

## Phases

### `repair`

In `src/native/task_merge/`:

1. **Today link.** In `retirement.rs`, `apply_retirement` stages the Cancel Log entry
   first, which already cancels the line, so `cancel_source` sees a closed task and
   skips the daily note. Cancel first, then add the entry. `>` in capture shares this
   path and is fixed too.
2. **Exact headings.** `merge_container` in `command.rs` checks the note argument for
   quotes instead of the section. Check the section and strip one outer pair, for every
   note type.
3. **Placement.** `section_container` in `containers.rs` puts the bullet above the first
   subheading, where plain capture puts it.
4. **Repeats.** `target_descriptor` in `plan.rs` names the real heading when nothing is
   written. This is bug `bob-cli-161`.
5. **Labels.** Use the configured `merge_labels` instead of the fixed "merged into".

Each fix gets a test that fails without it. Add a test that `bob task reconcile` changes
nothing after a filing, for a section, a notebook, and a record, from a source linked in
Today. Update `docs/task-merge.md` in the same commit.

### `rows`

A new fragment in `bob-navigation-hotkeys` with pure functions and no wiring:

- **Reading the box:** split the text into note, `#` section, and `+` task parts using
  the three rules above.
- **Groups and ranking:** "STAYS A TASK" holds today's rows in today's order. "BECOMES A
  NOTE" follows: this note first, then areas, projects, notebooks, prose notes, and
  records. Records match on `album/record` and are not listed for an empty box.
- **Sections:** text made of lowercase letters, digits, spaces, and hyphens is sent
  plain, with spaces as hyphens. Anything else is sent quoted. For a near miss, a second
  quoted request supplies the exact row, so `futur` shows **Future Work** first and
  `futur` below. A note with no sections suggests Future Work and Notes.
- **Asking twice:** a function of the dry run, listed under `picker`.

Test with rows recorded from `bob capture-complete` in a scratch vault. Before changing
anything, record the top row for every name prefix in a fixture set of notes, and assert
that none changes.

### `contract`

- **Tasks with no ID.** Accept `note@hex8[~N]` for note destinations, sharing the parser
  in `src/native/agents/requests.rs`. The planner tracks sources by block ID in about
  126 places, so do not rewrite it. Give each such source a temporary ID in the
  in-memory snapshot, plan as usual, and strip it from every output before settling and
  writing. A test asserts that no output, link, log, or JSON field contains it.
- For a task or drawer destination, refuse with `merge_source_needs_id`. A stale key is
  refused. Running the same key twice reports `unchanged` or refuses, and never files
  twice.
- **JSON.** Add the fields in the shared contract. Compute lines after `task_settle`,
  using its `line_map`. Build `summary` from `transfer_copy` in `summary.rs`.
- Update CLI help, `docs/task-merge.md`, and `docs/reference/json-outputs.md`. Capture
  shares `MergeRecord`, so confirm the Mac app's decoder ignores the new fields.

> [!decision] keep_without_id = no Skip the first two bullets. The picker shows the
> pre-filled ID prompt before filing, and `picker` takes on that prompt instead of
> `tasks`. If the temporary ID proves unworkable, fall back to this too and say so on
> the bead.

> [!decision] other_notes = named_sections Also accept `-s` in reference and untyped
> notes, using the area section rules. Allow the same destinations after `>` and in its
> completion rows. Daily, bank, mail, archive, and track notes stay refused. `rows`
> lists the new types last.

> [!decision] speed_up_bob Profile a section filing on a full-size vault copy, remove
> the largest avoidable cost, and put before and after times in the commit. Do not add a
> second engine or a cache that needs its own invalidation.

### `bridge`

In `bob-ledger-tools`, extend `174-plugin-task-merge-api.js`:

- `preview` and `apply` accept a note, section, or drawer as the destination and a
  stable key as a source. Existing calls keep working unchanged.
- Pass `-r 10`. The plugin gives up after 20 s, but bob retries for up to 60 s and could
  write after the plugin reported failure.
- Add a places reader over `bob capture-complete` for the rows inside one note.
- Report whether bob supports filing by looking for the new fields. An older bob gives
  "Update bob to file tasks as notes".

In `bob-navigation-hotkeys`, build one helper that saves open editors, snapshots every
path in `planned_paths`, and offers Undo through the existing `showGuardedUndoNotice`.
Undo restores all files or none, and names any file that changed since. If the live run
wrote a file the dry run did not list, offer no Undo and say why. Move Ctrl+Shift+L
merges onto the helper: today their Undo forgets the daily note.

### `picker`

Extend `TaskMoveDestinationPickerModal`, opened from
`640-plugin-notes-and-task-move.js`. Put new code in new fragments; both files are near
the 1,000-line limit. Leave `collectTaskMoveDestinations`, Pomodoro moves, reference
embeds, and inbox routing alone.

- **Look.** Reuse the current picker styling, and the purple that merges use for
  "becomes a note". Check light and dark themes and a narrow window.
- **Moves** commit exactly as today, instantly, on desktop and mobile.
- **Filing** keeps the picker open. Enter saves open editors, runs a dry run
  ("Checking…"), then files ("Filing…"). A refusal stays in the picker with bob's own
  message and nothing is written. A second Enter during either step does nothing. If bob
  times out, say the result is unknown and to check the note, not that filing failed.
- **Enter asks once more** when two or more tasks are filed, when filing stops an agent
  (`agentStopsForTasks`), when bob reports a warning, or when the task is a project's
  `^prj`. The prompt names the reason. A link removed from Today or a checkbox made
  plain is not a reason.
- **After filing**, move the cursor to `landing`, record the `Ctrl+O` jump, and park the
  review with `parkReviewWalkAfterMove`. A linked reading is still due, so the review
  comes back to it. The notice shows `summary` and **Undo**. An agent that was stopped
  stays stopped, and the notice says so.
- **A count** such as `3 Ctrl+Shift+M` files all four tasks or none.
- On mobile or with an older bob, note rows stay visible, disabled, and say what is
  missing.

> [!decision] enter = file_and_stay This departs from
> `decisions:task-move-never-advances-the-walk`, for filings only. Skip the cursor move
> and the `Ctrl+O` jump for them. The review still parks, and the notice links to the
> new bullet.

> [!decision] enter = confirm_and_follow Every filing asks once more. When another
> reason applies, the same prompt names it, so Enter is never needed three times.

Update `docs/bob-navigation-hotkeys.md` and `docs/notebook-gestures.md`, which says a
task move never offers a notebook.

### `preview`

The strip shows the dry run for the highlighted row: heading, bullets, effects, or the
refusal. Run one dry run at a time, after typing settles, and only while the notes
involved are already saved, so that moving through rows never writes a file. Keep the
last strip dimmed until the next is ready. Enter reuses a result that matches the row
and the current files; otherwise it checks again.

Add an end-to-end test in real Obsidian, modelled on
`scripts/obsidian-relation-move-e2e.cjs`, with a scratch vault and profile. It covers a
move, `#` with a new heading in this note, a task with no ID, a refusal, and Undo.

### `tasks`

`+` lists the destination note's tasks and drawers, read from `capture-complete`. An end
with no ID gets the existing pre-filled ID prompt before any write. Enter also asks
twice when a waiting task is re-pointed, and Today offers use the existing successor
picker. Allow filing a `^prj` task; bob already refuses while its project has open work.

Ctrl+Shift+L already merges into tasks, so if part of this needs its own engine code or
a second write path, drop that part and record it on the phase bead.

### `guide`

Add a how-to under `docs/guides/` with the table and three rules above. Correct
`docs/getting-started.md`, `docs/guides/run-morning-review.md`, `docs/freshness.md`, and
`docs/task-move.md` where they describe the key. Describe only what shipped.

> [!decision] memory_send_task_record Also add the record to the decisions web: moves
> stay in the plugin, every other destination goes through `bob task merge`, filing
> parks the review, and new destinations rank after moves.

### Rules for every phase

- **bob-cli:** run `sase tool run check`. Docs changes also need `just docs-gen` and
  `just docs-check`.
- **bob-plugins:** edit `src/` fragments, then run `npm run build`, `npm test`,
  `npm run validate`, and `npm run docs:check`. Commit the built files. Finish with
  `bob plugins sync`, never with `-F`.
- Test only in scratch vaults. Never file, move, or edit a task in the live vault.

## Landing

The land agent checks these in a scratch vault, never the live one:

1. For every fixture prefix that matched before, the top row and Enter's result are
   unchanged.
2. `#`, a new name, Enter creates the heading in this note and leaves the cursor on the
   bullet. A task with no ID gains none.
3. A filed task that was linked in Today leaves it, and `bob task reconcile` changes
   nothing.
4. Undo restores every changed file exactly, or refuses and names the one that changed
   since.
5. A refused task leaves the picker open, says why, and writes nothing.
6. A second Enter during "Filing…" does nothing.
7. With an older bob, or on mobile, moves work and note rows say what is missing.

Close `bob-cli-161`, citing the `repair` commit. Then, before closing the child epic,
record this bead's return:

```bash
sase bead return bob-cli-16l -o done \
  -s 'Ctrl+Shift+M still moves tasks, and now files them as notes under any H2, new or existing, with Undo' \
  -v 'In Obsidian, put the cursor on a task, press Ctrl+Shift+M, type #ideas, press Enter. The bullet appears under ## Ideas in this note and the task is cancelled with a link. Undo puts it back.' \
  -e <this plan's ref or URL> \
  -e research:202612/ctrl_shift_m_send_task/ctrl_shift_m_send_task__final.md
```

If the store rejects the `research:` label, cite
`file:explicit:128b3abd5a30ef467fbb6411`, the same report's registered snapshot. Then
close the child epic, and close `bob-cli-16l` if it is still open. Closing the child
epic does not replace this return. If a decision or a dropped part changed what shipped,
adjust the summary and checks to match.

## Risks

- **Nobody has filed a task with no ID yet.** The temporary ID keeps the planner
  unchanged, and the ID prompt is the fallback.
- **A slow or killed bob could write after the plugin gives up.** The shorter retry
  limit covers lock waits, and the timeout message covers the rest.
- **Undo runs after bob has committed.** It restores the files, and the next vault
  commit records that.
- **Filing speed on the Mac is unmeasured.** All times come from apollo. `preview`
  records Mac times if a Mac run is available, and says so if not.

## Not in this epic

- `<`, creating a record from the picker, and choosing extra source tasks inside it.
- Filing into daily, bank, mail, archive, or track notes.
- The glossary gap already tracked by `bob-cli-16c`.
