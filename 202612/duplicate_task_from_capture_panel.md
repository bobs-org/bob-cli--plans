---
tier: epic
title: Duplicate a task into the capture draft
goal: 'Command-D in the Mac capture panel copies a selected task''s words, notes,
  drawers and requirements into the draft in one undoable step, and nothing already
  typed changes.

  '
phases:
- id: bob
  title: Bob copies a saved task and places it in a draft
  depends_on: []
  size: medium
  description: 'bob: let capture-draft read a saved task by picker ref, place the
    copy in a draft and prove nothing else changed; let capture-related leave out
    copied tasks. Tests, docs, timings.'
- id: mac
  title: The Duplicate card in Mac Capture
  depends_on:
  - bob
  size: medium
  description: 'mac: add Command-D and Edit > Duplicate Task to bob-mac-capture as
    a second verb on the Go To task list, with recorded fixtures, tests, docs and
    macOS CI. Update the decision record if approved.'
decisions:
  picker_scope_record:
    ask: Record the Duplicate card's rules and mark the older picker-scope decision
      as partly replaced?
    default: true
    memory:
    - decisions:task-pickers-toggle-closed-with-cmd-x
    - decisions:duplicate-inserts-a-checked-copy
    corrects: 'Every other task picker is open-only: Mac `&`, `*`, `:`, `^`, `!`,
      and `+`'
    answer: true
proposed_by: bbugyi200.apollo.bob-cli-1au--review
proposed_with: codex/gpt-6.3-astra
parent_bead: bob-cli-1au
decided_by: reviewer
decided_via: tui
create_time: 2026-12-29 21:56:20
status: done
bead_id: bob-cli-1au.1
---

- **PROMPT:** [prompts/202612/duplicate_task_from_capture_panel.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/duplicate_task_from_capture_panel.md)
- **BEAD:** [bob-cli-1au.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-1au/bob-cli-1au.1.md)

# Duplicate a task into the capture draft

Task `bob-cli-1au`. It builds the recommendation in
`research:202612/duplicate_task_from_capture_panel.md`.

Press `⌘D` in the capture panel, pick a task, press Return. The task's words, notes,
drawers and requirements appear in the draft as ordinary text, with the caret at the end
of the title. Edit it, or capture it as it is. Nothing reaches the vault until then.

## What Bryan sees

```text
┌──────────────────────────────────────────────────────────┐
│  ⌘D  Duplicate   parser▏                                 │
│                                                          │
│ ▸ Fix the parser                                     bob │
│   Parser drops CRLF                                  bob │
│                                                          │
│  ⧉ Inserts a copy into your draft                        │
│  ↑↓ Move   ↩ Insert Copy   ⌘X Closed   ⌃F Go To   esc    │
└──────────────────────────────────────────────────────────┘

  Fix the parser▏
  - [ ] Handle CRLF
  - **Test ideas**
    - Try an empty file

  Left out 1 subtask
```

The card is the Go To task list with a different verb. Rows, order, filter, row badges
and `⌘X` for closed tasks are the same, so there is nothing new to learn.

| Situation                              | What happens                                                                                  |
| -------------------------------------- | --------------------------------------------------------------------------------------------- |
| `⌘D` in the draft, empty or not        | The card opens over the draft                                                                 |
| `⌘D` in Go To, Tasks or Notes          | The card turns into Duplicate and keeps the filter. From Tasks it also keeps the selected row |
| `⌃F` or `⌃⇧F` in Duplicate             | It turns back into Go To · Tasks                                                              |
| Return, Tab or click                   | Inserts the copy and closes the card                                                          |
| `⌘↩`, `⌃↩`, any other Return         | Does nothing. It never captures from here                                                     |
| Caret on an empty line outside a block | The copy goes there                                                                           |
| Caret inside an item or list           | The copy becomes the next item, below the whole block                                         |
| Text is selected                       | It is not replaced. The end of the selection counts as the caret                              |
| `⌘Z` after inserting                   | The whole copy goes and the caret returns to where it was                                     |
| Something was left out or moved        | One quiet line under the draft says so until the next edit                                    |
| Everything was copied                  | No message. The text and caret are the receipt. VoiceOver says “Copy added”                   |
| Bob cannot copy it exactly             | The card stays open, the detail strip under the list says why, and the draft is untouched     |
| Bob can no longer match the task line  | The list reloads, the filter stays, and the strip says “That task changed. Pick it again.”    |
| `bob` is too old                       | The strip says “Update bob to duplicate tasks”                                                |

- **What is copied** is what the Copy card's **Capture draft** row copies
  (`plan:202612/copy_capture_draft.md`). Personal tags and dates in prose stay. Route,
  type, Bob-managed tags, date fields and IDs stay behind. The copy goes to the inbox
  unless Bryan types a home or the draft has an `@@` line.
- **No block ID is needed or added.** 261 of 729 open tasks have none.
- **The original does not come back as a warning.** Similar tasks leaves out a task that
  was just duplicated. Otherwise every copy would show **Same title**.
- **Edit → Duplicate Task…** shows the key and does the same thing.

Left out on purpose: a version that keeps the note or type, saved templates, a typed
marker, and writing a copy straight to the vault.

## Rules for both phases

- Bob decides what the copy says and where it goes. The app chooses the task, sends the
  caret's line and applies the edit (`decisions:mac-capture-is-a-thin-client`).
- Keep `GRAMMAR_REVISION`, existing JSON fields and exit codes for existing valid calls.
  New fields and options are additive.
- No new work per keystroke (`decisions:capture-keystrokes-have-latency-budgets`).
  Return starts one `bob capture-draft`. The number of `capture-related` calls stays the
  same.
- Scope toggling follows `decisions:task-pickers-toggle-closed-with-cmd-x`. Copied
  content follows `decisions:task-block-anatomy`,
  `decisions:capture-bullets-mirror-the-task-block`,
  `decisions:drawers-keep-their-names` and
  `decisions:task-reqs-are-met-with-their-task`. The Similar tasks band stays a heads-up
  under `decisions:similar-tasks-are-a-settled-heads-up`.
- Never write to Bryan's vault. Test with fixture vaults.

## Phase `bob`: copy a saved task and place it

### Read a saved task

`bob capture-draft` gains a second way to name the source. Give exactly one:

- `-l, --line LINE` reads the note from stdin, as today.
- `-t, --task-ref REF` reads the saved note named by `-n, --note`, which becomes
  required. `REF` is the task pickers' `<line>:<digest>`. Reuse `TaskRef::parse` and
  `NoteTaskScan::by_ref` in `src/native/note_tasks.rs`, as `capture-task-id` does, so a
  task that only moved is still found. Stdin is not read.

Read the note once. Resolve and copy from those same bytes. The digest covers only the
task line, so child edits come through as saved. Return the resolved one-based `line`,
even if it moved. Pass the same note path to the existing renderer for links.

Closed tasks, `done/` notes and tasks without an ID all work. Accept only a
vault-relative note path that stays inside the vault. A stale or ambiguous ref, or a
missing note, refuses with `task_changed`. Other read errors keep `read_failed`.

### Place it in a draft

`-a, --at LINE` takes the caret's one-based draft line, with the draft after `--`:

```bash
bob capture-draft -f json -n projects/parser.md -t 12:1a2b3c4d -a 2 -- "$draft"
```

`-a` and the draft require each other, work with either source, and accept an empty
draft. Success adds one object:

```json
{
  "text": "Fix the parser\n- [ ] Handle CRLF",
  "insert": {
    "after_line": 2,
    "text": "\n\nFix the parser\n- [ ] Handle CRLF",
    "caret_line": 4
  },
  "notices": ["Left out 1 subtask", "1 bullet moved up"]
}
```

- Insert `insert.text` at the end of draft line `after_line`, before its line break. The
  caret goes to the end of line `caret_line` in the result. Both sides count LF, CRLF
  and lone CR as one break each, like `split_physical_lines`. Also count the empty
  editor line in an empty draft or after a final break. Lines start at 1.
- It is always one insertion. Bob never rewrites or returns the typed text. Line numbers
  are used because macOS can change the bytes of an accented letter in an argument, so
  byte offsets could land in the wrong place.
- `notices` holds the lines human mode already prints to stderr, so a client needs no
  wording table. Send it in every successful JSON reply, empty when nothing was left
  out. Obsidian ignores extra keys.
- Without `-a`, `insert` is absent. With `-a`, human mode prints the whole resulting
  draft.

Placement:

1. Inside an item, use the end of its block. Take block edges from the editor parser. A
   list under one `@route` header is one block. Even a blank line inside a `sase` fence
   belongs to its block.
2. Outside a block, use an empty line or start after the caret's line. Preserve spaces.
3. Add only the newlines needed to leave one blank line on each side.

### Prove the result

Load `EditorPolicies` for each full draft, before and after. Compare editor parses. When
the original passes the strict parser, require the same proof there too. Existing errors
may stay. Refuse if the proof is uncertain.

- The inserted lines create exactly one more plain task. Its title, bullet roles,
  nesting and text match the proven copy. It adds no action, need or error.
- The only destination it may inherit is the draft's `@@` home. A notebook would turn it
  into a note (`decisions:notebook-routes-write-notes`). Reuse the task home checks in
  `capture/plan.rs` for albums, the bank hub, the vault root and prose notes.
- Keep the same global declaration and all other items in order, with unchanged mode,
  route, body, bullets, recipe, spans, needs and diagnostics. Allow shifted offsets and
  item numbers. Each `&`, `*`, `~` and `~~` draft reference must keep its target task or
  project bullet, or stay unresolved (`decisions:same-capture-dependencies`).

If the first position fails, try the end of the draft once. This covers `&-`, which
would otherwise point at the copy. If that fails too, refuse with `draft_would_change`
and one short sentence that names the cause:

- a `%t` template draft: “This draft is a template, so the copy would become a row.”
- a lone `@route` or `@route^id` whose meaning would change, or any other change: name
  the line, for example “Adding a copy would change line 1 of this draft.”
- an `@@` home that holds no tasks: “This draft's `@@` home does not hold tasks.”

### Leave the original out of Similar tasks

- Let `bob capture-related -e, --exclude` work with a draft as well as with `--query`,
  and let it repeat.
- Keep `NOTE:LINE`. Resolve `NOTE:LINE:DIGEST` like `by_ref` in the existing note scan,
  before identical ID-less rows collapse. A stale or ambiguous ref excludes nothing.
- Exclude matches before ranking and capping, so `+N` never counts them. Preserve
  explicit `linked` entries and record results.
- Results without `-e` stay byte-for-byte the same.

### Tests, docs and timing

- In `tests/cli/capture/draft.rs` cover source conflicts, moved, stale and ambiguous
  refs, path and symlink escapes, closed and `done/` tasks and tasks without an ID.
  Compare saved and stdin copies of the same note, including local links and notices.
- Test empty drafts, empty and spaces-only lines, first, middle and last lines, one
  blank line between items, all three line endings, trailing breaks, lists, a blank line
  inside a `sase` fence, accented text in both forms, `%t`, lone `@route` and
  `@route^id`. Try `@@` with a task note, a notebook and a taskless home. Check fallback
  for `&-`, `*-`, `~-` and `~~-`, and a named reference across the insert.
- Removing `insert.text` must recover the exact draft. For valid captures, compare
  `capture --dry-run` results. Only the copy should be new. Also test an unchanged error
  in an unfinished draft.
- Replace the draft exclusion rejection in `tests/cli/capture/related.rs`. Test repeated
  excludes, moved, stale and ambiguous refs, an all-digit digest, `linked`, the cap and
  unchanged output without `-e`. Keep the query calibration tests.
- Follow `cli_rules.md` and `docs.md`. Update command help, completion, help fixtures
  and generated CLI pages, plus `docs/capture.md` and `docs/reference/json-capture.md`.
- Run `sase tool run check` and `just docs-check`. A/B `scripts/dev/bench_capture` for
  `capture-related` against the previous build. Also time it with repeated `-e` on the
  new build. Time the saved-note and placement form on a real-sized vault. The stdin
  form had a 16.3 ms median, and this one should stay under 50 ms at p95. Record the
  numbers in `docs/develop/capture-performance.md`.
- Land all of it in one commit, so a `bob` with `-t` always has the new `-e`.

## Phase `mac`: the Duplicate card

Work in the linked `bob-mac-capture` repo and read its `AGENTS.md` first. Start only
when phase `bob` is on master, and record fixtures from that build.

### The card

- Add a duplicate verb to the existing Go To session instead of a second picker:
  `CapturePickerSource.taskDuplicate`, which counts as Go To with the Tasks scope, and a
  matching `TaskLinkPickerMode`. Both verbs share rows, warm cache, ranking, retained
  scope, selection and panel height. Keep the `.taskGoto` snapshot key and `task_goto`
  wire context. Use the session's current verb for presentation, including placeholders,
  Closed rows and late refreshes. Key both verbs' rows by note path and ref.
- Go To itself still never edits a draft. Only the duplicate source reaches the insert
  path.
- The scope capsule reads `⌘D` **Duplicate**, or **Duplicate · Closed** with the closed
  look Go To uses, and an exhaustive set of its own nouns, empty states and
  announcements. Flipping uses the capsule morph and row behavior Go To already has,
  including Reduce Motion. The strip uses `plus.square.on.square`.
- Add `⌘D Duplicate` to Go To's Tasks hints as the first hint to drop when space is
  tight.
- `⌘D` opens the card from the editor, a completion menu, a focused Similar tasks row
  and an empty draft. Auto-repeat and `⌘D` while Duplicate is open do nothing. Other
  pickers and prompts swallow it. Text being composed by an input method keeps it. Use
  Go To's `captureSubmitIsPending` guard and say “Wait for the capture to finish”.
- Add **Edit → Duplicate Task…** next to Insert Snippet. Use its availability rules
  except that both the menu and key can flip an idle Go To card.

### Return

1. Save the live draft and full editor selection at open and keep them across flips.
   Take the line at the end of that selection, even when the filter has focus.
2. Accept only a current, selectable row. Run `capture-draft` once with its `note_path`
   and `ref` in a separate lane with a timeout of about 3 seconds. Show the busy row.
   Ignore further accepts. Swallow repeats of the accepting key even after the card
   closes, so holding Return cannot capture.
3. Let Escape cancel even while busy, before the router swallows dispatch keys. Keep its
   aliases (`decisions:q-and-ctrl-bracket-mirror-esc`). Accept a reply only for the same
   live request, session, verb, row, client and executable. Cancel on hide.
4. Decode v1 refusals even on exit 1. For success require exit 0, `ok: true`, valid line
   numbers and an insert containing the nonempty copy padded only by line breaks. Check
   that `caret_line` points to its title.
5. Target the draft editor directly. Its live text must still match byte for byte, even
   when Swift considers two spellings equal. Insert at a zero-length UTF-16 range in one
   `CaptureNativeRewriteEdit` with `restoresCaretOnUndo` and the saved selection. Close
   the card only on success, without Go To's old caret restore. Leave the caret at the
   end of the title, open no completion menu and schedule the normal preview.
6. Any refusal, timeout, bad reply or failed edit leaves the draft untouched and the
   card open. Show and announce the reason in the strip until the row or filter changes.
   On `task_changed`, force a fresh fetch of the visible scope, even Closed or already
   revalidated. Keep the filter and require a new choice.

Cache only an unsupported command or option against the executable that was called.

### After the insert

- Show `notices` joined with `·` in the footer, where the spelling notice goes, until
  the next edit. Do not use `statusText`, which the next preview overwrites.
- Send `-e NOTE:LINE:DIGEST` for each copy with this draft's `capture-related` calls.
  Use the resolved line. Undo removes that copy's exclusion and redo restores it, even
  from an empty draft. Clear active exclusions when the draft empties, is captured,
  stashed or discarded.

### Tests, docs and checks

- Add `Scripts/generate-task-duplicate-fixtures.sh`, recorded from the real `bob`, and
  list it in the `docs-test` syntax check. Teach `Tests/Fixtures/fake-bob` the new
  calls.
- Portable tests cover refusals, malformed inserts, unknown keys, the old-`bob` cache
  and line offsets with accents, emoji, empty lines, LF, CRLF and CR.
- Panel tests cover every table row, both flips with filter, selection and `⌘X` state
  kept, a stale Closed row, cancellation, late replies and marked text. No Return chord
  or held Return submits. Test a failed edit, identical filter and draft text, a
  selection across lines and one-step undo and redo. Check exclusions through multiple
  copies, undo to empty, redo and stash. No test waits on an untimed gate.
- Design tests render Duplicate, Duplicate · Closed, a refusal, and the footer line, in
  light and dark at wide and narrow widths. Look at the CI images before landing, and
  attach the main ones to the task.
- Update `docs/task-pickers.md`, `keyboard.md`, `pickers.md`, `go-to-notes.md`,
  `protocol.md`, `capture-panel.md`, `capture-previews.md` and `diagnostics.md`.
- Run `just portable-check` on a tailnet host with Swift and `just docs-check`. Use
  `swift-format` on changed lines. Follow `AGENTS.md` for the scratch Mac typecheck. Run
  `Scripts/macos-ci-check` before landing and `Scripts/macos-ci-check --landed` after
  every push, both through `/sase_monitor`.

### Finish in bob-cli

Add the Duplicate card to the eligible pickers in the “Task picker scope” section of
`docs/capture.md`.

> [!decision] picker_scope_record Write `decisions:duplicate-inserts-a-checked-copy`. It
> says that Duplicate uses the Go To task list with `⌘X` for closed tasks, inserts one
> copy that Bob has checked, never changes the rest of the draft, and hides its original
> from Similar tasks. Link `decisions:similar-tasks-are-a-settled-heads-up`. Mark
> `decisions:task-pickers-toggle-closed-with-cmd-x` as superseded in part with a
> back-link, and leave the rest of its text alone. Run `sase memory init` and
> `just docs-gen`.

## Risks

- **A copy changes something already typed.** The before-and-after parse in Bob is the
  guard, and it refuses when unsure.
- **Swift cannot be compiled on every agent host.** Nothing lands without a passing
  macOS CI check on the same files.
- **Go To regresses.** Its existing panel and hosted tests must pass without changed
  expectations, apart from the new hint.

## Done when

- Both repos are landed with their checks green and the timings are recorded.
- The land agent records the epic's return before closing it, and `bob-cli-1au` gets its
  own. Both tell Bryan how to try it: update `bob` and the app on the Mac, open the
  capture panel, press `⌘D`, pick a task with notes, press Return, then `⌘Z`.
