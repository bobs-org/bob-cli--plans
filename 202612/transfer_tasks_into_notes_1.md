---
tier: epic
title: Send tasks into records, notebooks, and prose with `>`
goal:
  "`>` and `bob task merge` accept records, notebooks, and prose sections. The task
  becomes a note, written where plain capture at that address would write one, and the
  original is cancelled with a link to its new home. A reading task is linked and stays
  open. A `>` line that names a record can no longer create a stray record note."
phases:
  - id: guard
    title: A `>` line is always a transfer
    depends_on: []
    size: small
    description:
      "guard: bob-cli fix(capture)! so a `>` line claims its item before notebooks and
      records do, with teaching refusals for destinations not built yet, grammar 59, and
      new `>` bench lanes. Lands and ships on its own."
  - id: readings
    title: Merging a reading task into a section links it
    depends_on: []
    size: medium
    description:
      "readings: bob-cli feat(task-merge)! adding the `linked` outcome, so a reading
      task sent to a note section leaves one link bullet and stays open; gated by
      readings."
  - id: records
    title: Merge tasks into records and prose sections
    depends_on:
      - readings
    size: medium
    description:
      "records: bob-cli feat(task-merge) teaching the merge engine and `bob task merge
      -i` to write into album records and prose sections, with checkbox conversion,
      provenance, and album index staging."
  - id: notebooks
    title: Merge tasks into notebooks
    depends_on:
      - records
    size: medium
    description:
      "notebooks: bob-cli feat(task-merge) adding notebook top-level, section, and
      note-bullet containers to the merge engine and `bob task merge -i`."
  - id: capture
    title: Accept the new destinations after `>`
    depends_on:
      - guard
      - notebooks
    size: medium
    description:
      "capture: bob-cli feat(capture) parsing `@album/record`, notebook, and prose
      destinations after `>`, previewing and committing them through the merge engine,
      with Bob-authored card copy, grammar 60, and docs."
  - id: menu
    title: Completion rows that say what will happen
    depends_on:
      - capture
    size: medium
    description:
      "menu: bob-cli feat(capture) making every row in the `>` slot name its outcome,
      and making album rows pick an existing record instead of starting a new one."
  - id: mac
    title: Mac cards and pickers for note destinations
    depends_on:
      - capture
      - menu
    size: medium
    description:
      "mac: bob-mac-capture renders note destinations with their emoji, shows Link and
      `stays Ready` for readings, picks records without field entry, and places the new
      section cards."
decisions:
  readings:
    ask:
      What should happen to a reading task sent to a note section, including today's `>
      @dev#section`?
    choices:
      link:
        The note gets one link to the reference and the reading task stays open,
        unchanged
      merge:
        The reading task is cancelled like any other task, which marks the reference
        abandoned
    default: link
    why: Filing a reading next to a question should not end the reading
    answer: link
  checkboxes:
    ask:
      What should happen to checkboxes in notes copied into a record, notebook, or prose
      section?
    choices:
      convert:
        They become plain bullets, the preview counts them, and the cancelled original
        keeps the exact text
      refuse: The merge is refused until you remove the checkboxes yourself
    default: convert
    why: Records and notebooks fail their checks when they hold a checkbox
    answer: convert
  extras:
    ask: Should this epic also take on either extra that the research deferred?
    choices:
      none:
        Neither; other note types are refused by name, and a missing record must be
        created first
      other_notes: Also accept a named section in reference and untyped notes
      new_record: Also let `> @question/^new_name` create the record and merge into it
      both: Take on both extras
    default: none
    why: Other types belong with `^better-ctrl-shift-m`; new records often need fields
    answer: none
  memory_task_merge_glossary:
    ask: Correct the Task Merge glossary entry, which says every source is cancelled?
    memory:
      - glossary
      - glossary:task-merge
    default: true
    corrects: Each source is retired as a cancelled tombstone that keeps them.
    answer: true
  memory_destination_rule_record:
    ask:
      Add a decision record stating which notes receive the task and which receive a
      note?
    memory:
      - decisions
    default: false
    answer: false
proposed_by: bbugyi200.apollo.research.bob-cli-152.plan
proposed_with: claude/opus
parent_bead: bob-cli-152
decided_by: reviewer
decided_via: tui
create_time: 2026-12-23 14:47:44
status: wip
---

- **PROMPT:**
  [prompts/202612/transfer_tasks_into_notes_1.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/transfer_tasks_into_notes_1.md)

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                                                           | Why                                                                  |
| ------------ | ---------------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| derives-from | [research:202612/transfer_tasks_into_notes/transfer_tasks_into_notes__final.md][1] | The swarm's final report; this plan builds the design it recommends. |

[1]:
  https://github.com/bobs-org/bob-cli--research/blob/HEAD/202612/transfer_tasks_into_notes/transfer_tasks_into_notes__final.md

<!-- sase:links:end -->

# Send tasks into records, notebooks, and prose with `>`

## Why

`>` can send a task only to an area or project note. The request behind this plan is Bob
task `bob.md#^move-to-all-types` (bead `bob-cli-152`): support the other note types too.
The research report
`research:202612/transfer_tasks_into_notes/transfer_tasks_into_notes__final.md`
recommends building it, and this plan adopts its design.

There is also a live bug. A `>` line whose destination is a record is not refused today.
Bob reads the whole line as a new note for that record:

```text
@dev+noodle > @question/disk_life     → adds the text "@dev+noodle >" to the record
@dev+no_such_task > @question/…       → same, with no error about the missing task
```

A dry run on a scratch vault confirmed both. `guard` fixes this first and ships alone.

## The rule

> A note that holds tasks receives the task. Any other note receives a note, in the same
> place plain capture with that address would write one.

| After `@dev+idea >`                            | What happens                                                          | Status                                    |
| ---------------------------------------------- | --------------------------------------------------------------------- | ----------------------------------------- |
| `@work`                                        | The task moves there                                                  | unchanged                                 |
| `@work+id`, `@work+id#drawer`, `@work#section` | The task merges there                                                 | unchanged, except readings into a section |
| `@question/disk_life`                          | A note in the record's `## Notes`, dated and signed as the album asks | new                                       |
| `@question/disk_life#evidence`                 | A note in that section, created if missing                            | new                                       |
| `@question/`                                   | Pick an existing record                                               | new                                       |
| `@lab`                                         | A top-level notebook note, stamped `[created::…]`                     | new                                       |
| `@lab#ideas`                                   | A note in that notebook section, created if missing                   | new                                       |
| `@lab+note`                                    | A note beneath that notebook note                                     | new                                       |
| `@essay#drafts`                                | A note in that prose section, created if missing                      | new                                       |

An **ordinary task** merges as it does today. Its title and notes are copied, the
original is cancelled in place with a link to its new home, and running the same line
again reports `unchanged`. Existing refusals (dependents, recurring, open subtasks,
closed sources) still apply.

A **reading task** is linked instead. The destination gets one bullet and nothing else
in the vault changes:

```text
- *2026-12-23 13:10* — [[ref/chat/athena_root_disk_failure_forecast|How long until athena's root disk fails?]]
```

### Changes to the original request

1. A task sent to a record, notebook, or prose note **becomes a note**. These notes hold
   no tasks, so nothing is ever written there as a checkbox.
2. "Other note types" means **records, notebooks, and prose sections**. Every other type
   is refused with a message that names the nearest valid home.
3. **Reading tasks stay open** and the note links the reference. This also changes
   today's `> @dev#section`, which cancels the reading.
4. `> @question/` **picks an existing record** and never creates one.
5. **Checkboxes in copied notes become plain bullets**, and the preview says how many.
6. **`bob task merge` gets the same destinations**, so Obsidian can use them later.

### Refusals

| Destination                                                         | Message                                                     |
| ------------------------------------------------------------------- | ----------------------------------------------------------- |
| `@question`                                                         | `question is an album; pick a record: @question/…`          |
| `@question/^new`                                                    | `> adds to an existing record; create it first, then merge` |
| a record that does not exist                                        | names the record and offers the nearest match               |
| `@essay`                                                            | `a prose note holds no tasks; name a section: @essay#…`     |
| reference, daily, bank, root, mail, archive, track, or untyped note | names the note's type and the nearest valid home            |

Every refusal happens before any write.

## Governing decisions

- `decisions:notebook-routes-write-notes`, `decisions:prose-notes-are-owned-prose`, and
  `decisions:record-section-bullets-select-record-h2s` fix where plain capture writes in
  each note type. Merges reuse those placements.
- `decisions:capture-sigils-say-where-what-how`: the glued `/`, `#`, and `+` keep their
  meanings after `>`.
- `decisions:reference-parent-is-projected-eagerly` and
  `decisions:questions-file-before-done`: linking a reading writes neither the reference
  nor its task, and a question task merges without needing an answer.
- `decisions:task-log-entries-are-stamped-at-write` and
  `decisions:task-lines-carry-birth-and-close-minutes`: every stamp uses the run's one
  clock.
- `decisions:mac-capture-is-a-thin-client`: Bob writes the wording, JSON changes are
  additive, and the Mac decodes them tolerantly.
- `decisions:capture-keystrokes-have-latency-budgets`: see [Latency](#latency).
- `decisions:bob-cli-releases-ride-a-daily-train`: no version or changelog edits;
  contract breaks carry `!`.

## Where the code differs from the report

1. The report wants readings recognised by their managed link. The code
   (`src/native/ref_residence.rs`, `parse_reading_task_line`) requires three things: a
   `#ref` tag, a trailing `^ref-…` ID, and a first wikilink that resolves under `ref/`.
   Reuse that rule. The `src/native/ref_tasks/` index also covers older `^ref` trackers
   and a book project's `^prj` task. The test for any of them is: would reference sync
   read this task's cancellation as abandoning the reference?
2. Plain capture creates a missing prose section, so a merge does too.
3. After `> @lab+`, today's menu row wrongly says the source's notes are copied "under
   this task". `menu` corrects it.
4. `scripts/dev/bench_capture` has no `>` lanes, so `guard` adds them.
5. The two readers of the `📥 merged into [[…]]` marker (`gmail/sync/archive_scan.rs`,
   `log_history/classify.rs`) match the text before the link, so links without a heading
   such as `[[lab]]` work unchanged.

## Shared contract

**Engine JSON** (`bob task merge` and capture share it). Everything is additive, and
output for area, project, task, and drawer targets stays byte-identical, except for
readings into a section.

- `target.note_kind`: `record`, `notebook`, or `prose`. Omitted for areas and projects.
- `target.kind`: stays `section` for every section, including a bare record, which
  reports `section: "Notes"`. New kinds: `notebook` (top level) and `note_bullet`.
- `target.title`: the note's display title with its emoji, as pickers show it. Set only
  with `note_kind`.
- `outcome: "linked"`: a reading was linked. `previous_status` and `status_symbol` are
  equal.
- `transfer_copy: {action, preview, committed, unchanged}` on the capture item: the
  card's button label and headlines. Present when the target has a `note_kind` or any
  source is a reading. Example: `Link`, `Link 1 reading in ❓ How much longer… › Notes`,
  `Linked 1 reading in …`, `Already linked in …`. A mixed line reads
  `Merge 1 task and link 1 reading into …` with action `Merge`.

**Parse JSON.** The item mode is `task_merge` for every new destination, including bare
`@lab`; it must not report `task_move`. A bare record's destination reports
`kind: "section"`.

**Provenance.** The cancelled source's Cancel Log links the real destination:
`[[question/disk_life#Notes]]`, `[[lab#Ideas]]`, `[[lab]]`, or `[[lab#^note]]`. The
retry check must resolve the destination exactly as the first run did.

**Preview.**

```text
⤵ Merge 1 task into 📓 Lab › Ideas                                    lab.md
   Try the noodle place             dev.md:8 · Ready → Cancelled · 2 notes copied
   ℹ 1 checkbox becomes a plain bullet

⤵ Link 1 reading in ❓ How much longer do you predict… › Notes        question/how_much….md
   How long until athena's root disk fails?         dev.md:56 · stays Ready
```

## Phases

Every bob-cli phase runs its checks through `sase tool run check`, reads
`sase/memory/docs.md` with `/sase_memory_read` before editing `docs/`, reads
`sase/memory/cli_rules.md` before changing CLI options, and runs `just docs-gen` and
`just docs-check`. `docs/task-merge.md` is the merge contract: update it in the same
commit as the behaviour, with new entries in its vector index.

### guard

`fix(capture)!`. A line that scans as a transfer is a transfer, whatever its
destination.

- **Claim order.** In `src/native/capture_language/draft.rs`, try the transfer claim
  before the notebook and record claims at both sites: the single-item loop and
  `parse_capture_item_members_inner`. Do the same in `editor_parse.rs`
  (`parse_editor_item_top_core`) and correct the comment there that says records claim
  first.
- **Keep record prose safe.** The lexer already claims a line only when every token
  before a standalone `>` looks like a source, so these must still parse as records:
  `Rating > 5 @eat/`, `called Bob > 3 times @eat/hanoi_house`, and record field values
  that hold `>` or `<`.
- **Escape.** `@dev+noodle \> look @question/disk_life` must reach the record as text
  with the backslash removed. Today the backslash is kept.
- **Refusals for now.** Record, album, notebook, and prose destinations each get their
  own message and code. Use the final messages from [Refusals](#refusals) where they
  already apply; otherwise say that `>` cannot add to that note yet and name plain
  capture as the way to write there. A missing source must be reported as missing.
- **Grammar.** Raise `GRAMMAR_REVISION` to 59, or the next free number, with its doc
  comment and `docs/reference/compatibility.md`.
- **Bench.** Add lanes `parse-transfer`, `complete-transfer-route`,
  `complete-transfer-section`, and `dry-run-transfer-section`. Record their numbers as
  the epic's baseline in the commit body.
- **Tests.** The strict and editor parsers must agree on every case above, for single
  items, bulk drafts, and items with child bullets. Prove that a missing record, a
  missing source, and trailing text after the destination each write nothing.

### readings

`feat(task-merge)!`. Merging a reading task into a note section links it.

- In `src/native/task_merge/`, recognise a reading source when the container is a note
  section. Write one bullet holding the reading's own reference link with its alias,
  shaped as that section's bullets are shaped.
- Nothing else changes. The source line stays byte-identical: no cancel, no Cancel Log
  entry, no Pomodoro link pruning, and no repointed dependents. Refusals that only
  protect a cancelled source therefore do not apply to a reading.
- If a bullet in that section already links the reference, report `unchanged` and write
  nothing.
- When the reading has notes of its own, add an info line saying that they stay with the
  task.
- Add `MergeOutcome::Linked` and handle it everywhere outcomes are matched, including
  `capture/task_blocks.rs` (the section card must still appear) and human output.
- Merges into tasks and drawers, `<`, relation labels, and moves do not change.
- Mixed lines work: one line may merge ordinary tasks and link readings, in typed order.
- Update `docs/task-merge.md` (rule, fate table, outcomes, canonical copy) and the `>`
  section of `docs/capture.md`.

> [!decision] readings = merge Make no code change and close this phase. Later phases
> drop `linked`, the Link wording, and the reading tests, and treat a reading as an
> ordinary task.

> [!decision] memory_task_merge_glossary When on, use `/sase_memory_write` to correct
> `glossary:task-merge`: an ordinary source is cancelled and keeps its notes, while a
> reading sent to a note section stays open and is only linked. Then run
> `sase memory init`. When off, follow that skill's rules for declined changes.

### records

`feat(task-merge)`. The engine and `bob task merge` accept records and prose sections.

- **Containers.** Extend `task_merge/types.rs` and `containers.rs`. Resolve sections
  with each note type's own rules, not the strict area/project resolver. A bare record
  means `## Notes`, placed where `append_notes_to_body` in `records/render.rs` places
  it.
- **Shape.** Match plain capture byte for byte for the title bullet: dated and signed in
  `## Notes` when the album asks, unstamped in other record sections, plain in prose.
  Add the signer to `MergeContext`. Copied notes nest beneath with the destination's
  indent, which is two spaces in records.
- **Checkboxes.** Convert copied rows with the same test the checks use,
  `is_checkbox_line` in `notebooks/rules.rs`. `- [ ] x` and `- [x] x` become `- x`;
  `- [-] x` becomes `- ~~x~~`. A finished `#task` row keeps only its cleaned title.
  Numbered rows keep their number, and code blocks are untouched. Report the count as an
  info line. Area and project sections and drawers keep checkboxes as they do today.
- **Album index.** Stage it with the record, as a plain record capture does.
- **Write order.** Destination first, source last, all or nothing, as now.
- **CLI.** `-i question/disk_life` works with or without `-s`. `-i essay` without `-s`
  is refused with the prose message. Update the help text.
- **Docs and tests.** Cover first run, second run (`unchanged`), a missing record, a
  created section, a dated and an undated album, an agent signer, a source with every
  checkbox form, a reading, and a source that is a question. After each write, run
  `bob records check`, `bob prose check`, and `bob task reconcile` and expect no
  findings and no edits.

> [!decision] checkboxes = refuse Skip the conversion. Refuse with code
> `merge_note_holds_checkboxes`, naming the first offending line. The `notebooks` phase
> does the same.

> [!decision] extras = other_notes or both Also accept a named section in reference and
> untyped notes, with the prose rules and `note_kind` values `reference` and `untyped`.
> A bare note is still refused.

### notebooks

`feat(task-merge)`. The engine and `bob task merge` accept notebooks.

- **Top level and sections.** Reuse the placement and blank-line rules of
  `plan_notebook_note` in `capture/notebook_note.rs`, including the `[created::]` stamp
  and `resolve_notebook_section`'s near-miss messages. Extract shared helpers instead of
  copying them.
- **Beneath a note.** Reuse `find_notebook_parent`. These notes are unstamped, as in
  plain capture.
- **CLI.** `-i lab`, `-i lab -s Ideas`, and `-i lab:note`. `-i dev` without `-s` keeps
  its current refusal, because an area holds tasks.
- **Sources** that live in a notebook are still refused; notebooks hold no tasks.
- **Docs and tests.** The same matrix as `records`, with `bob notebooks check`.

If this phase runs long, `@lab+note` is the first thing to cut. Leave its refusal from
`guard` in place and record a `PROPOSED FOLLOW-UP:` note on the phase bead.

### capture

`feat(capture)`. The new destinations work after `>`.

- **Lexer** (`capture_language/transfer.rs`). Accept `@album/record`,
  `@album/record#section`, notebook, and prose destinations. `@album/` is incomplete
  with a new need, `record`. A `/` after a note that is not an album stays refused.
  `is_single_destination_token` is shared with `<`'s "Use >" rewrite, so check both.
- **Both parsers** report the shapes in [Shared contract](#shared-contract). Replace
  `guard`'s temporary refusals with the final table.
- **Planner** (`capture/transfer.rs`). Decide move or merge from the note's type, not
  from the token's shape, then call the engine. Emit section cards, `open_notes`, the
  item route, and `transfer_copy` for the new destinations.
- **Unfinished lines** (`capture/transfer_pending.rs`). Add the forms `@album/record`
  and `@notebook` to the forms list, and handle the `record` need.
- **Rewrites and completion fields** (`rewrite.rs`, `completion.rs`). Caret roles and
  rewrites must understand `/` after `>`.
- **Human output** (`capture/output.rs`) prints the preview above.
- **Grammar** 60, or the next free number.
- **Docs.** The `>` section of `docs/capture.md`, `docs/reference/capture-syntax.md`,
  `docs/reference/compatibility.md`, and a short pointer in `docs/records.md`,
  `docs/notebooks.md`, and `docs/prose.md`.
- **Tests.** Every row of the rule table and the refusal table, live and dry run, alone
  and in bulk drafts where an earlier item changes the same note.

> [!decision] extras = new_record or both When the record does not exist, plan its
> creation as plain capture would, titled from the first source, then merge into it in
> the same all-or-nothing write. If the album requires a field, refuse and name the
> field.

> [!decision] memory_destination_rule_record When on, use `/sase_memory_write` to add a
> `decisions` strand stating the rule in [The rule](#the-rule), why a task never becomes
> a checkbox in these notes, why readings stay open, and what would reopen it. Cite this
> plan, the report, and the commits. Then run `sase memory init`. When off, follow that
> skill's rules for declined changes.

### menu

`feat(capture)`. In the `>` slot, each row says what choosing it will do.

```text
🏠 home                    ↪ move
📓 lab                     ⤵ becomes a note
❓ Questions               pick a record ›
```

- **Album rows** stop saying "New question". They insert `question/` with no trailing
  space, carry no `next_missing_field`, and open the record menu.
- **Record rows** insert the finished address, end the slot, and never start field
  entry. There is no create row.
- **Sections.** `#` after a record lists that record's sections; `#` after a prose note
  lists its sections and leaves out the H1 title.
- **Notebook rows** say the task becomes a note. After `@lab+`, the row says it is filed
  beneath that note.
- **Readings.** When every source is a reading, rows say `🔗 link` instead.
- Outside the `>` slot, album, record, and notebook rows stay byte-identical. Pin that
  with tests.
- The code lives in `capture_complete/engine.rs`, `records.rs`, and
  `transfer_assist.rs`.
- Add a `complete-transfer-record` bench lane.

### mac

bob-mac-capture. Open it with `/sase_repo` and read its `AGENTS.md` first. It requires
`Scripts/macos-ci-check` before landing Swift and `Scripts/macos-ci-check --landed`
after every push, both through `/sase_monitor`.

- **Decode** `note_kind`, `transfer_copy`, the new target kinds, and `linked` with
  `decodeIfPresent`.
- **Card** (`CaptureTransferPresentation.swift`, `CaptureTransferCardView.swift`). When
  `transfer_copy` is present, use its text for the headline, button, status line,
  notification, and VoiceOver; keep today's composed text as the fallback for older Bob
  builds. Show the note's emoji where an untitled destination now draws a dashed circle.
  A linked reading shows `stays Ready`, not a status change.
- **Unchanged** links read `Already linked in …` and `Nothing to write`.
- **Section cards** (`CaptureLandingBlockOrdering`). Place cards for the new target
  kinds too. A linked reading has no source card, so its section card comes first.
- **Pickers** (`CapturePanelModel.swift`). After `>`, choosing a record completes the
  address and does not open field entry. Follow Bob's continuation; do not decide the
  syntax in Swift.
- **Refusals** show as `Can't merge` with Bob's message.
- **Tests and docs.** Extend `Scripts/generate-transfer-preview-fixtures.sh` with
  fixtures from a real Bob build, including an older response without the new fields.
  Update `docs/capture-transfers.md`.

## Latency

Affected lanes: `parse-*`, `complete-*` in the `>` slot, and `dry-run-*`. Each bob-cli
phase that touches them runs `scripts/dev/bench_capture` before and after and puts the
numbers in its commit body. A regression over 20% blocks landing.

As a rough guide, the current build was timed on a full-size vault copy, with process
start included: `>` parse about 14 ms, record and section menus about 15 ms, the `> @`
menu about 650 ms, and a section-merge dry run about 870 ms. These are not Mac figures.
The merge dry run already reads the whole vault, record folders included, so records
should add little to it.

## Landing

The land agent checks these in a scratch vault, never in the live one:

1. `@dev+<reading> > @question/<record>` previews as a link. Committing adds one bullet,
   the reading's line is byte-identical, and a second run says `unchanged`.
2. The same line with an ordinary task cancels it with a link to the record. Repeat for
   `@lab`, `@lab#ideas`, `@lab+note`, and `@essay#drafts`.
3. After a source with every checkbox form, `bob records check`, `bob notebooks check`,
   and `bob prose check` are clean and `bob task reconcile` changes nothing.
4. A missing record, a missing source, and trailing text each write nothing.
5. The record lines with `>` listed under `guard` still parse as records.
6. No bench lane regressed past its budget, and macOS CI is green on the landed commit.

Before closing the child epic, the land agent records this bead's return:

```bash
sase bead return bob-cli-152 -o done \
  -s '`>` and `bob task merge` add tasks to records, notebooks, and prose sections as notes; reading tasks are linked and stay open' \
  -v 'In Mac Capture type `@dev+<id> > @question/`, pick a record, and check the card. Return adds one note; the same line again says nothing to write. `bob records check` stays clean.' \
  -e <this plan's ref or URL> \
  -e research:202612/transfer_tasks_into_notes/transfer_tasks_into_notes__final.md
```

If the store rejects the `research:` label, cite
`file:explicit:d0596f1969ca2d53061cdef3`, the same report's registered snapshot. Then
close the child epic, and close `bob-cli-152` if it is still open. Closing the child
epic does not replace this return.

If an accepted decision removed a destination or the reading behaviour, adjust the
summary and the checks to match what shipped.

## Risks

- **A breaking parse change.** A line such as `@dev+x > some text @question/disk_life`
  creates a record note today and will be refused. That is the bug being fixed; `\>` is
  the escape, and the commit carries `!`.
- **Two parsers drifting.** The strict and editor parsers claim lines separately, so
  every grammar test runs through both.
- **A retry writing twice.** Record, notebook, and prose sections resolve differently
  from area sections. The retry check must use the same resolver as the write, and each
  container has a second-run test.
- **Older Mac builds.** They still render the new results, but call a link a merge.
  `mac` fixes the wording.

## Not in this epic

- The Obsidian gesture in `^better-ctrl-shift-m`, which can call `bob task merge` once
  this lands. bob-plugins needs no change here: its callers merge only into tasks.
- Digit scopes such as `@1q` after `>`.
- Reference and untyped destinations, and creating a record in one step, unless accepted
  above.
