---
tier: tale
title: Fix disappearing note drawer on Ctrl+] drawer lift
goal:
  Bound drawer_entry_content_end to its drawer block and nonblank indentation boundary
  in bob-cli and its Obsidian twins so lifting a drawer entry with Ctrl+] never pulls
  following headings or prose above the drawer.
size: small
proposed_by: bbugyi200.apollo.jv
proposed_with: agy/gemini-4-neon-xhigh
create_time: 2026-12-18 15:36:25
status: wip
---

# Fix Disappearing Note Drawer When Lifting a Drawer Entry with Ctrl+]

## Problem & Root Cause

In `~/bob/bob.md` (`^fix-disappearing-note-drawer`, recording
`vid/20261218_145251.mp4`), pressing `Ctrl+]` (`toggle_note_req` / `taskReqToggle`) on
the last bullet inside a task's `- **Notes**` drawer — when that task sits directly
above a blank line and a section heading (`### Next & In Progress`) — appears to make
the `- **Notes**` drawer disappear from the task and reappear detached below
`### Next & In Progress` rendered as an indented code block.

The root cause is in `drawer_entry_content_end`
(`src/native/task_block_layout/writers.rs`) and its JavaScript twins
(`plugins/task-status-cycler/src/198-task-reqs-writers-twin.js` and
`plugins/bob-navigation-hotkeys/src/698-task-reqs-writers-twin.js`):

```rust
fn drawer_entry_content_end(
    lines: &[super::super::capture::LineSpan<'_>],
    start: usize,
) -> usize {
    let indent = leading_spaces_or_tabs_len(lines[start].text);
    let mut end = start;
    for index in start + 1..lines.len() {
        let text = lines[index].text;
        if list_item_body(text).is_some()
            && leading_spaces_or_tabs_len(text) <= indent
        {
            break;
        }
        end = index;
    }
    while end > start && lines[end].text.trim().is_empty() {
        end -= 1;
    }
    end
}
```

The loop only breaks when it sees a **list item** (`list_item_body(text).is_some()`) at
`indent <= start_indent`, and it is not bounded by `drawer.block_end`. Because a heading
(`### Next & In Progress`), prose paragraph, horizontal rule, blockquote, or non-list
line is not a list item, the scan walks right past the end of the drawer and task block
until it hits a later list item (such as the first task under `### Next & In Progress`)
or EOF.

`lift_drawer_note` then cuts `(target.line_index, entry_end)` — pulling the lifted note
**plus** the blank line and `### Next & In Progress` — and inserts all of them at the
end of the task's requirements zone, directly **above** `- **Notes**`. That moves
`### Next & In Progress` above `- **Notes**`, leaving the indented `- **Notes**` drawer
and its remaining bullets stranded beneath the heading (where Markdown parses the
tab-indented lines as an indented code block).

Depth-1 loose notes (`note_to_req`) and reqs (`req_to_note`) are unaffected because
`BlockChild::content_end` and `ReqNode::subtree_end` are already bounded by
`task.block_end` (`task_block_extent` stops on any nonblank line with
`indent <= task_indentation`).

## Governing Decisions

- `decisions:task-block-anatomy` — One Rust authority (`bob-cli`) defines task-block
  anatomy and shared vectors; every Obsidian plugin twin mirrors them byte for byte,
  with requirements in zone 3 and drawers in zone 5.
- `decisions:task-reqs-are-met-with-their-task` — Governs `Ctrl+]` note/req toggling,
  drawer lifting, and `NOTES` drawer creation/emptying rules.
- `decisions:drawers-keep-their-names` — Drawer headers stay verbatim in bold and are
  matched case-folded.
- `decisions:requirements-carry-their-birth-minute` — `Ctrl+]` note-to-req birth-minute
  translation through drawer lifts stays unchanged.
- `decisions:bob-cli-releases-ride-a-daily-train` — Do not edit `Cargo.toml` versions or
  `CHANGELOG.md`; this is a bug fix with no CLI or JSON contract break.

## Scope & Design

### 1. Fix `drawer_entry_content_end` in `bob-cli`

Update `src/native/task_block_layout/writers.rs`:

1. Pass `&capture_drawers::Drawer` into `lift_drawer_note` (instead of separate
   `source_key: &str` and `source_empty_before: bool` arguments), reading
   `drawer.key.as_str()`, `drawer.entry_count == 0`, and `drawer.block_end` inside
   `lift_drawer_note`.
2. Update `drawer_entry_content_end` to accept `drawer_block_end: usize` and stop on
   **either**:
   - crossing the drawer boundary (`lines[index - 1].end >= drawer_block_end`, the same
     boundary check already used in `lift_drawer_note`'s empty-drawer check), or
   - any nonblank line indented at or shallower than the entry's own indent
     (`leading_spaces_or_tabs_len(text) <= indent`), regardless of whether it is a list
     item.
3. Advance `end = index` only on nonblank lines deeper than `indent` (matching
   `child_block_end_line` in `src/native/capture_task_toggle/text.rs`), which naturally
   keeps internal blank lines between nested children while excluding trailing blank
   lines without needing a post-pass trim loop:

```rust
fn drawer_entry_content_end(
    lines: &[super::super::capture::LineSpan<'_>],
    start: usize,
    drawer_block_end: usize,
) -> usize {
    let indent = leading_spaces_or_tabs_len(lines[start].text);
    let mut end = start;
    for index in start + 1..lines.len() {
        if lines[index - 1].end >= drawer_block_end {
            break;
        }
        let text = lines[index].text;
        if text.trim().is_empty() {
            continue;
        }
        if leading_spaces_or_tabs_len(text) <= indent {
            break;
        }
        end = index;
    }
    end
}
```

Why this handles every boundary case:

- Blank line + heading (`### Next & In Progress`), prose paragraph, rule (`---`), fence,
  or quote after the drawer: stops at `drawer_block_end` and at
  `indent <= entry_indent`.
- Nested children of the lifted entry (including internal blank lines and
  deeper-indented continuation lines): all have `indent > entry_indent` inside
  `drawer_block_end`, so the whole subtree travels and rebases cleanly.
- Non-list line at `indent <= entry_indent` inside the drawer: stops before that line,
  leaves it under the drawer header, and the empty-drawer check sees the remaining
  nonblank line and keeps the header.
- Sole entry of a drawer followed by a heading: pulls only the entry, then the
  empty-drawer check deletes only the emptied header and preserves the blank line and
  heading.
- Zero-req task with loose notes + drawer entry followed by a heading: lifts the entry,
  runs the first-req scoop into `**Notes**`, and leaves the heading untouched.

### 2. Add Shared RW Vectors & Unit Tests in `bob-cli`

1. Append six sequential vectors (`RW94`–`RW99`) to
   `tests/fixtures/task_reqs/writes.json`:
   - `RW94`: Exact reported recording shape — lifting the last bullet of `- **Notes**`
     (with remaining sibling entries) directly above a blank line,
     `### Next & In Progress`, and a following task keeps `- **Notes**` under the task
     and leaves the heading and following task untouched.
   - `RW95`: Lifting the sole entry of `- **Notes**` before a blank line and heading
     removes only the emptied `- **Notes**` header and preserves the blank line and
     heading.
   - `RW96`: Lifting the last entry of `- **Notes**` with a nested subtree (including an
     internal blank line and deeper-indented continuation line) before a blank line and
     heading moves and rebases the full nested subtree while leaving the trailing blank
     line and heading untouched.
   - `RW97`: Lifting the last entry of a named drawer (`- **Future Work**`) followed
     directly (no blank line, no later list item in file) by column-0 prose and `---` at
     EOF stops before the prose.
   - `RW98`: Lifting a drawer entry followed by a non-list line at the entry's own
     indent inside the drawer stops before that line and keeps the non-empty drawer
     header.
   - `RW99`: CRLF zero-req task with a loose note and a `- **Notes**` entry followed by
     a blank line and heading lifts the entry, scoops the loose note into the existing
     `- **Notes**` drawer (`scooped: 1`, `notes_created: false`), keeps CRLF endings,
     and leaves the heading untouched.
2. Update `tests/fixtures/task_reqs/README.md` to update the `writes.json` range
   (`RW1`–`RW99`) and document `RW94`–`RW99`.
3. Update `docs/task-requirements.md` §10 (`RW` vector inventory) to include
   `RW94`–`RW99` (keeping docs in lockstep with `tests/fixtures/task_reqs/README.md`).
4. Add a Rust unit test in `src/native/task_block_layout/tests.rs` covering lifting the
   last drawer entry before a heading at EOF **without** a trailing final newline (since
   `writes.json` vectors always include a trailing newline), verifying the
   no-final-newline state is preserved and `- **Notes**` stays attached to its task.

### 3. Mirror the Fix & Vectors in `bob-plugins`

Open the linked `bob-plugins` repository via `/sase_repo`
(`sase repo open bob-plugins -r ...`) and read its `AGENTS.md` before editing:

1. Update `plugins/task-status-cycler/src/198-task-reqs-writers-twin.js`:
   - Update `taskReqWriteDrawerEntryContentEnd(doc, start, drawerBlockEnd)` to mirror
     Rust exactly:
     ```js
     function taskReqWriteDrawerEntryContentEnd(doc, start, drawerBlockEnd) {
       const indent = doc.indents[start];
       let end = start;
       for (let index = start + 1; index < doc.texts.length; index += 1) {
         if (doc.spans[index - 1].end >= drawerBlockEnd) break;
         if (doc.blank[index]) continue;
         if (doc.indents[index] <= indent) break;
         end = index;
       }
       return end;
     }
     ```
   - Update its call site in `taskReqWriteLiftDrawerNote` to pass `drawer.blockEnd`.
2. Copy `plugins/task-status-cycler/src/198-task-reqs-writers-twin.js` byte for byte to
   `plugins/bob-navigation-hotkeys/src/698-task-reqs-writers-twin.js`.
3. Copy the updated `writes.json` from `bob-cli` byte for byte into:
   - `plugins/task-status-cycler/scripts/fixtures/task_reqs/writes.json`
   - `plugins/bob-navigation-hotkeys/scripts/fixtures/task_reqs/writes.json`
4. Copy the updated `README.md` from `bob-cli` byte for byte into all four plugin
   fixture copies:
   - `plugins/task-status-cycler/scripts/fixtures/task_reqs/README.md`
   - `plugins/bob-navigation-hotkeys/scripts/fixtures/task_reqs/README.md`
   - `plugins/block-id-prompt/scripts/fixtures/task_reqs/README.md`
   - `plugins/bob-ledger-tools/scripts/fixtures/task_reqs/README.md`
5. Add a regression test in `scripts/test-task-status-cycler-req-toggle.cjs` exercising
   both the Obsidian `Ctrl+]` command (`handleToggleCheckboxMarkerCommand`) and the Vim
   handler (`handleVimToggleCheckboxMarker`) on the exact `Choice-Field Rules` +
   `- **Notes**` + blank line + `### Next & In Progress` shape (confirming single
   `replaceRange` call, cursor landing on the lifted requirement, `- **Notes**`
   remaining intact above `### Next & In Progress`, and sole-entry emptying before a
   heading).
6. Rebuild generated bundles with `npm run build` (updates
   `plugins/task-status-cycler/main.js` and `plugins/bob-navigation-hotkeys/main.js`;
   never hand-edit `main.js`).
7. Deploy updated plugins to `~/bob/` with `bob plugins sync` (following the
   overwrite-refusal rules in `bob-plugins/AGENTS.md` if sync refuses).

### 4. Non-Goals

- Do not modify `~/bob/bob.md` or close the vault task.
- Do not modify `Cargo.toml` versions or `CHANGELOG.md`.
- Do not touch unrelated block-end helpers outside `task_block_layout` /
  `task-reqs-writers-twin` (the unrelated `taskRecurBlockEnd` defect in
  `bob-ledger-tools` is tracked separately in `bob-cli-10u`).

## Verification

1. In `bob-cli`:
   - `cargo test task_block_layout` (verifies `RW1`–`RW99`, sequential IDs, and the new
     no-final-newline unit test).
   - `just docs-check` (verifies `docs/task-requirements.md` and site docs checks).
   - `just check` (formatting, clippy gate, and full workspace test suite).
2. In `bob-plugins`:
   - `npm run build` and `npm run validate` (`build:check`, `docs:inventory:check`,
     `validate-manifests`).
   - Targeted unit tests first:
     - `node --test --require ./scripts/hermetic-bob-env.cjs scripts/test-task-status-cycler-task-reqs-vectors.cjs scripts/test-task-reqs-twin-copies.cjs scripts/test-task-status-cycler-req-toggle.cjs`
   - Full plugin suite: `npm test` and `npm run docs:check`.
   - `bob plugins sync` succeeds cleanly.
