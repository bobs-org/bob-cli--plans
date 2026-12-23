---
tier: tale
title: Paint task TODOs in the capture panel's agenda the way Obsidian does
goal:
  "A TODO in a task on the capture panel's idle agenda reads as it does in Obsidian: a
  bold navy-on-gold header, warm italic text after it, and a `TODO 1` pill on the task's
  title row, all from Bob's own detector."
size: medium
decisions:
  pill:
    ask: Should a task's title row also show Obsidian's `TODO 1` count pill?
    choices:
      show: The pill follows the title, so a folded task still says it has a TODO
      marks_only: Only the TODO text is painted; folding a task hides its TODOs
    default: show
    why: The agenda folds notes away first, and Obsidian's pill exists for that case
    answer: show
  previews:
    ask: Should a follow-up task cover TODO marks in the live preview and the draft?
    choices:
      file: File one task for both; they need new spans on the per-keystroke commands
      skip: File nothing; previews and the draft stay plain source text
    default: file
    why: They are the same panel, but your screenshot shows the agenda
    answer: file
proposed_by: bbugyi200.athena.bob-cli-15e
proposed_with: claude/opus
bead: bob-cli-15e
decided_by: reviewer
decided_via: telegram
create_time: 2026-12-23 18:31:45
status: wip
---

- **BEAD:**
  [bob-cli-15e](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-15e/README.md)

# Paint task TODOs in the capture panel's agenda the way Obsidian does

Task bead: `bob-cli-15e`. Repositories: `bob-cli` first, then `bob-mac-capture`.
`bob-plugins` is read only here, as the source of the colors.

## The problem

The agenda row in the screenshot reads
`2026-12-23 17:12 — TODO: athena + apollo configured` in plain gray. In Obsidian the
same note has a gold `TODO:` with warm italic text after it, and its task line ends in a
`TODO 1` pill.

Nothing is broken in the drawing code. `bob capture-pomodoros --tasks` sends that note
as bare text, so the app has never been told that it holds a TODO.

## What you will see

| Where in the agenda                                                 | Look                                                     |
| ------------------------------------------------------------------- | -------------------------------------------------------- |
| The header: `TODO:`, `TODO(bryan):`, or a row that says only `TODO` | Bold navy `#00005F` on gold `#FFD700`, in light and dark |
| The text after it, up to the next header or the end of the line     | Italic, `#8A5200` in light and `#E8B765` in dark         |
| Code, links, tags, and fields inside that text                      | Their own style, unchanged                               |
| The task's title row                                                | A small gold `TODO 1` pill right after the title         |
| The same pill on an open task tagged `#agent`                       | `⚠ TODO 1`, with an orange ring                          |
| A TODO in a closed task                                             | Faded: a 24% gold wash, muted text, no pill              |

These are the values in `plugins/bob-ledger-tools/styles.css`. The marks cover task
titles, notes, requirements, checklist rows, and recipe lines, and the titles under
**Later today**.

The agenda marks exactly what Obsidian marks. `TODO in the capture panel` has no colon,
so it stays plain, and so does `` `TODO: x` `` in backticks. A note written under a
Pomodoro in the daily note belongs to no `#task`, so Obsidian does not mark it and
neither will the agenda.

## Design

Bob finds the TODOs and the app paints them (`decisions:mac-capture-is-a-thin-client`,
`decisions:idle-capture-shows-ledger-agenda`). There is no Swift detector: a third copy
of the marker rules would drift. What counts as a TODO does not change
(`decisions:task-todos-ask-but-never-block`).

### New fields

All three are optional and are left out when there is nothing to mark, so the output for
a day without TODOs stays byte-identical. `schema_version` stays 1.

- `todo_marks` on every agenda display line (`lines[]`, `notes[]`, `ledger_notes[]`)
  points into that line's `text`.
- `todo_marks` on `items[]` points into `text`; on `snoozed.rows[]` it points into
  `title`.
- `todo` on `items[]` and `snoozed.rows[]` carries the pill: `count` and `armed`.

```json
{
  "text": "*2026-12-23 17:12* — TODO: athena + apollo configured",
  "todo_marks": [{ "header_range": [23, 28], "body_ranges": [[29, 55]] }]
}
```

```json
{ "todo": { "count": 1, "armed": false } }
```

Ranges are half-open UTF-8 byte pairs, like the existing `matched_ranges`. A mark in a
closed task adds `"faded": true`. `count` covers the whole task, including rows past the
150-line cut.

## Part 1: bob-cli

1. **Read each note's TODOs once.** In `src/native/capture_pomodoros_agenda.rs`, give
   `AgendaNotes` a per-note cache of the detector's records, keyed by line. Expose
   `note_todos_in` from `src/native/task_todos.rs` to fill it. A note without the word
   `TODO` costs one substring check.
   - Always use the vault's real task filter. An embedded `![[…]]` link clears the
     filter to resolve its target, and Obsidian never marks a checkbox that is not a
     `#task`.
   - Every line builder looks its line up in that cache. Session and ledger notes then
     come out unmarked with no special case.
2. **Move the spans onto the shown text.** Put this in a small module under
   `src/native/task_todos/`, because the detector's spans point into the raw line:
   - When the shown text is the tail of the raw line (notes, recipe lines, continuation
     lines), subtract the length of what was cut off the front.
   - When the text was cleaned (titles, nested tasks, requirements), read the shown text
     again with the same `MaskedLine` rules. Keep the marks only if the headers match
     the raw line's headers in order. On a mismatch, send none: a missing mark is better
     than one on the wrong words.
3. **Fill the pill.** Take `count` from the task's record and `armed` from
   `task_todos::is_armed`. Omit `todo` at zero.
4. **Tests.**
   - Run the cases in `tests/fixtures/task_todos/vectors.json` through the agenda,
     linking every task that has a unique block ID. Each `header_range` must slice to
     exactly the vector's `header`, and each count must match. List any case the agenda
     cannot reach by ID, so none is skipped silently.
   - Add focused cases: the screenshot's line; this bead's own title (no mark, no pill);
     an owner header after multi-byte text; two headers on one line; a title with
     fields, tags, and an agent link; a requirement with a birth minute and one that
     says only `TODO`; a closed nested task; an embedded non-task checkbox; a ledger
     note; a recipe line; a Later today title; an armed task; more than 150 lines.
   - Existing agenda goldens must not change.
5. **Docs.** Read `docs.md` with `sase memory read` first. Then update the agenda
   contract in `docs/capture.md`, the `capture-pomodoros` row in
   `docs/reference/json-capture.md`, and "What you see" in `docs/task-todos.md`.

This command runs when the panel opens and when the vault changes, not on a keystroke,
so no budget in `decisions:capture-keystrokes-have-latency-budgets` applies. Still
record its time on the real vault before and after; it is about 0.15 s on athena today.

## Part 2: bob-mac-capture

1. **Decode.** Add the mark and pill types to `CaptureAgendaModels.swift`. Decode them
   leniently, as `req` is: an older bob or a malformed value means no marks, never a
   lost agenda.
2. **Carry the marks through the parser.** `CaptureAgendaInlineText` drops delimiters
   such as `*` and `[[`, so raw offsets do not match the drawn text. Give it an optional
   list of marks, and have its scanners append source ranges instead of strings. Every
   display piece is already one contiguous slice of the source, so each segment can keep
   its kind and also say whether it is a TODO header or body.
   - Without marks the output must be identical to today's. Segments must still tile the
     text exactly.
   - A range that is out of bounds or splits a character is dropped.
   - Two steps cut text from the front: the `[c] ` lead of a requirement, and the bold
     time span of a meeting. Shift the marks by the same number of bytes there.
3. **Paint.** In `CaptureAgendaRowInlineText`, a header takes the gold background, navy
   ink, and strong weight. A body takes the warm ink and italics, except on tags and
   fields. Keep the colors as named constants beside `KeepMarkTone` in `CaptureCore`,
   with a comment naming the plugin stylesheet, and resolve light and dark with a
   dynamic color as `taskTagColor` does. Pass marks at every task-text call site:
   headline, child, ledger, session, duplicate, struck, and Later today rows.
4. **Draw the pill.** Place it right after the title on headline, one-line, duplicate,
   and Later today rows, never on a closed task.
   - It keeps its full width; a long title wraps or truncates before the pill does.
   - The armed ring is an overlay, so it does not change the row's height. Use the text
     form of `⚠`, not the emoji.
   - VoiceOver appends `1 TODO`, or `#agent task with 2 TODOs` when armed. The word is
     always there, so nothing depends on color.
5. **Keep heights right.** Add the marks and the pill to `CaptureAgendaRowKey`. Bold and
   italic text can wrap differently, and the height cache would otherwise serve a stale
   height.
6. **Tests.**
   - Parser and decoding tests in `CaptureCoreTests`, which also run on Linux.
   - A fixture made by the real `bob` from a synthetic vault, with a generator script
     beside `Scripts/generate-agent-todo-fixtures.sh`, listed in the justfile's
     `docs-test`.
   - Light and dark renders in `CaptureAgendaDesignTests`: full, folded to one line,
     armed, faded, inside the red Now card, and a wrapping title. Add the fixture to the
     height-consistency test.
7. **Docs.** Add a short "TODOs" section to `docs/idle-agenda.md`.

> [!decision] pill = marks_only Leave the `todo` object, step 3 of Part 1, and step 4 of
> Part 2 out entirely. The marks are unchanged.

> [!decision] previews = file File one task with `/sase_new_task`, naming `bob-cli-15e`.
> It covers the live preview cards and the draft editor. A new-task preview has no
> `task_blocks`, and the draft is colored from `capture-parse`, so both need new spans
> and a before-and-after bench of their keystroke lanes.

## Checks and landing

1. bob-cli: `sase tool run check`, plus `just docs-check`. Commit as an additive
   `feat(capture)`, with no `!`.
2. bob-mac-capture: follow its `AGENTS.md`. Run `just portable-check` on athena, compile
   a scratch copy on the Mac, and run `Scripts/macos-ci-check` before landing and
   `Scripts/macos-ci-check --landed` after the push, both through `/sase_monitor`.
3. Look at the rendered PNGs from that CI run next to the Obsidian colors before calling
   the look done. Check the gold on the red Now card and in dark mode in particular.
4. Land bob-cli first. Either order is safe: the old app ignores the new fields, and the
   new app draws plain text with an old bob.

The marks appear once both builds are installed on the Mac. The agent does not run
`just install` there and never edits vault files.

Before closing the bead, record the return:

```bash
sase bead return bob-cli-15e -o done \
  -s '<one line: what the agenda now shows>' \
  -v '<one line: update bob and the app, open an empty capture panel on a day with a TODO>' \
  -e <commit SHA>
```

## Not in this plan

- The live preview cards and the draft editor (see the `previews` decision).
- Obsidian's hover list of TODO excerpts and its click-to-jump on the pill.
- Any change to what counts as a TODO, or to the Obsidian plugins.
