---
tier: tale
title: Fix task anatomy for loose note bullets above non-Notes drawers
goal:
  Ensure loose note bullets (not filed into the Notes drawer) always sit above non-Notes
  drawers across task block layout, capture, tidy, and Obsidian plugin twins.
size: medium
proposed_by: bbugyi200.apollo.js--review
proposed_with: codex/gpt-6.3-astra
create_time: 2026-12-18 12:35:19
status: wip
---

# Fix Task Anatomy for Loose Note Bullets Above Non-Notes Drawers

## Problem and expected result

In `~/bob/bob.md`, `^fix-task-anatomy-notes` asks for loose notes above other drawers
while preserving which notes go into `Notes`. In the recording
`~/bob/vid/20261218_115557.mp4` the new note landed below `Required Fields`. The
corrected order for the abbreviated example is

```markdown
- [*] #task Create [[question]] album! ... ^create-questions-album
  - _2026-12-18 11:55_ — The album should be walked by its "topic" choice field.
  - **Required Fields**
    - ask (the question)
```

Three paths currently permit the wrong order on a task with no requirements.

1. `slot_line` sends `ChildKind::Authored` to `tail()`, which reaches the first trailing
   log or the block end, past a preceding drawer. Existing-task capture and the Obsidian
   note shortcut share this behavior.
2. `sort_key` gives drawers and authored children rank 3 and ignores the `Notes`
   sub-rank. Thus `layout_violations` accepts the drift and `plan_tidy` leaves it.
3. `canonicalize_new_req_block` returns `None`, leaving a new task's loose notes or
   parent `%c` rows below any drawers that came first in the draft.

## Governing decisions and boundaries

- `decisions:task-block-anatomy` sets the writer and tidy order. Cancel Log comes first,
  followed by managed links, requirements, authored children, drawers (`Notes` first),
  and trailing logs. Keep whole subtrees and stable order within each group. Gmail wires
  remain direct children pinned during tidy and excluded from violation checks.
  Handwritten drift remains valid.
- `decisions:task-reqs-are-met-with-their-task` and `decisions:drawers-keep-their-names`
  preserve note homes, whole-bold titles and case-insensitive drawer identity. Keep the
  first-requirement scoop and `NoteOutsideNotes` limited to owners of requirements.
  Create `**Notes**` only when a note lands there. On `^prj`, keep using the project's
  `## Notes` section.
- For an ordinary task without requirements, implicit CLI notes stay loose even if
  `**Notes**` already exists. An explicit `#notes` still selects it. The Obsidian
  headline/managed-line shortcut still prefers an existing `Notes` drawer. Preserve
  other explicit drawer targets and child gestures.
- `decisions:capture-bullets-mirror-the-task-block` and
  `decisions:existing-task-links-carry-notes` govern new tasks, `@route+id` and
  non-close `@route:id` / `^route:id` links. `decisions:capture-clip-is-line-owned`
  keeps each clip with its anchor. Preserve draft-order reporting, stamps, spelling,
  indentation, line endings, and nested checklist ownership.
- `decisions:mac-capture-is-a-thin-client` leaves preview and writing in Bob. No Swift,
  grammar or JSON schema change is needed.
- `decisions:capture-keystrokes-have-latency-budgets` applies to `capture --dry-run`.
  Compare the preview benchmarks before and after the change as described below.
- Follow `decisions:bob-cli-releases-ride-a-daily-train`. Leave `Cargo.toml` versions
  and `CHANGELOG.md` alone.

## Implementation steps

### 1. Fix the shared Rust layout

In `src/native/task_block_layout.rs` update `slot_line` for `ChildKind::Authored`
regardless of requirement ownership. Scan the **leading** children while
`child.zone <= Zone::Authored`. Use `after(last)` for the last such child (its
`content_end` plus one, before trailing blank lines). For an empty prefix use
`block.children.first().map_or(block.last_line + 1, |child| child.line)`. A reverse
`last_in` search could cross a drawer to reach a drifted note or a pinned Gmail wire.
Stop at the first drawer or trailing log even in that case. Inserting a new note leaves
old drift in place for tidy. Keep `ChildKind::Drawer` at `tail()` and leave
`NotesDrawer`, other slots and `note_home` routing alone.

Remove `owns_reqs` from `sort_key`. Always rank authored children 3 and drawers 4, with
`u8::from(child.zone == Zone::Drawers && !child.is_notes_drawer())` as the sub-rank.
Update `desired_order` and `layout_violations`, retaining `owns_reqs` in the latter for
`NoteOutsideNotes`. Keep wire pinning and stable sorting. Update the module,
`ChildKind`, `NoteHome` and sort comments.

In `src/native/task_block_layout/tidy.rs` preserve the open-task guard and the
requirement-only scoop in `plan_tidy`. The command still skips `done/` and closed
owners. An open subtask remains independently eligible. Existing open tasks can be
repaired by `bob task tidy` or tick's settled-note tidy step. Exercise repairs only in
test vaults.

### 2. Canonicalize new blocks without reporting nonexistent requirements

Generalize `canonicalize_new_req_block` in `tidy.rs` to a single
`canonicalize_new_task_block` entry point and update the exports in
`task_block_layout.rs`. Separate the updated text from optional requirement metadata.
For example, return `Option<CanonicalTaskBlock>` with `updated: String` and
`requirements: Option<CanonicalReqBlock>`, moving `updated` out of `CanonicalReqBlock`.
This keeps the existing metadata consumers intact.

- Reuse the initial line-zero task lookup and `TaskBlock::read`. A non-task or an
  unchanged zero-requirement block needs no result. For an open block without
  requirements, reuse the stable reorder on the already classified children (factor
  `reorder` to take `&TaskBlock`). Skip work when fewer than two children can move.
  Preserve `restore_final_newline` on reordered text, especially a capture assembled
  with `join("\n")`. Avoid a second scan on every ordinary draft, a requirement forest
  for zero-requirement rows, or new vault I/O.
- For requirement owners keep the existing `plan_tidy`, post-placement count and summary
  behavior. A closed owner retains its exact text and still reports any real
  requirements. A closed zero-requirement block stays untouched.
- In `src/native/capture/plan.rs` use the generalized result in the existing `Task`,
  `TaskWithBlockId` and `Pomodoro { close: None, .. }` branch. Use the available
  `task_settings`. Apply the returned text and push
  `RequirementWriteJson::from_canonical` only for present metadata. Keep
  `preview_rows_after_reorder` working from the original roles and final block.
  `sub_bullets` stays in draft order.
- In `src/native/capture_project_note.rs` take updated lines for newly rendered
  `## Tasks` rows, retaining `raw_lines` when unchanged. Push only actual requirement
  metadata to `req_writes`. Update the module and settings comments. Leave section,
  moved-block and `^prj` handling intact. In
  `src/native/highlights_ref/overwrite/book.rs` adapt `promote_req_or_subtask` to take
  the updated text or the original block. Update both imports.
- Existing-task notes already use `note_home` in `src/native/capture/sub_bullet.rs` and
  the read-only `--no-clip` branch of `src/native/capture/plan.rs`. Update their
  placement comments, including the separate drawer-header anchor. Keep multi-note
  filing against staged contents in draft order.

### 3. Update the shared layout vectors

In `tests/fixtures/task_reqs/layout.json` revise the titles of `RL11`, `RL29`, `RL35`
and `RL48`. Change only these existing expectations.

- `RL11` moves the authored slot from line 5 to 3, between `a note` and
  `**Future Work**`.
- `RL29` reports `[{"kind":"out-of-zone","line":4}]`.
- `RL35` moves `a note after the drawer` above the whole `**Future Work**` subtree,
  leaving the Work Log last. Expect one move, zero notes filed and no drawer created.
- Keep `RL48` loose on line 3 with a tab. Only its reference to the tail changes.

Append these cases to their respective arrays. Use an open task on line 1, tab
indentation, and one nested entry per drawer. Lines are one-based. For tidy cases
include the full output lines, `notes_filed: 0` and `notes_created: false`. The runners
check a second tidy is a no-op.

| ID   | Array        | Children in source order                                                                 | Expected result                                                                 |
| ---- | ------------ | ---------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| RL66 | `slots`      | `**Required Fields**` as in the recording                                                | `authored` at line 2                                                            |
| RL67 | `slots`      | One BLOCKS line, Required Fields, Work Log                                               | `authored` at line 3                                                            |
| RL68 | `slots`      | Required Fields, drifted loose note                                                      | `authored` at line 2                                                            |
| RL69 | `slots`      | Required Fields, direct Gmail wire as in RL65                                            | `authored` at line 2                                                            |
| RL70 | `note_homes` | Same as RL66                                                                             | `{"home":"loose","line":2,"indent":"\t"}`                                       |
| RL71 | `violations` | Future Work, Notes                                                                       | `[{"kind":"notes-not-first","line":4}]`                                         |
| RL72 | `tidy`       | Same as RL71                                                                             | Notes subtree first, one move                                                   |
| RL73 | `slots`      | Notes, Future Work                                                                       | `authored` at line 2 above both drawers                                         |
| RL74 | `slots`      | Loose note with one nested bullet, blank line, Required Fields                           | `authored` at line 4 before the blank                                           |
| RL75 | `tidy`       | Required Fields, direct wire, loose note with child, nested `#task` with child, Work Log | Note, wire, subtask, drawer, log. Two moves, wire stays second, subtrees intact |

Update `tests/fixtures/task_reqs/README.md` to cover `RL1`–`RL75` and explain the new
cases. Leave `writes.json` unchanged. The task-anatomy classification fixtures can still
describe interleaved input.

### 4. Cover the affected writers, previews and docs

- In `src/native/task_block_layout/tests.rs` adapt both existing
  `canonicalize_new_req_block_*` tests to the new result. Keep coverage for unchanged
  plain blocks, scoops and closed-owner reporting. Add a drawer-before-note block
  without a final newline, check its reordered bytes and absent metadata, then run the
  helper again. Check that a closed block with the same drift is intact.
- In `src/native/capture/tests/clip_sites.rs` move `- note` above `- **Future Work**` in
  both affected expectations. For `drawer_sites_become_drawer_entries` expect preview
  roles `[parent, authored, managed, authored, clip]`. In
  `a_repeated_drawer_headers_site_follows_the_merged_entries` retain both entries `a`
  and `b` before the clip, giving
  `[parent, authored, managed, authored, authored, clip]`. Retain the batch to assert
  roles there too. Add a parent `%c` with a drawer and a loose note. The clip follows
  the loose note above the drawer. Check joined preview text equals the written block
  and drawer-owned clips stay nested.
- In `tests/cli/capture/reqs_new.rs` keep the already ordered zero-requirement example
  and add an out-of-order new task. Compare dry run and commit, including ordered
  `preview_rows`, original `sub_bullets` and omitted `requirements`. Exercise the same
  reorder in a rendered project task row using `src/native/capture_project_note.rs`
  renderer tests, with no `req_writes` for that row. Cover a promoted open subtask with
  this shape alongside `classic_promotion_maps_owner_anatomy_one_level_out` in
  `book.rs`.
- In `tests/cli/capture/note_bullets.rs` update
  `worked_example_files_notes_drawers_json_and_human`. Both Ping Alice and Benchmarks
  (with its p99 child) precede Requirements and FUTURE WORK on disk. Keep the JSON
  `notes` and human summary in draft order. In `tests/cli/capture/multi_target.rs`
  update `note_less_bullets_and_drawers_are_filed_to_each_member` so Ping Alice precedes
  Requirements on Alpha as it already does on Beta.
- Reproduce the recording in a temporary vault in `note_bullets.rs`. Capture a single
  note on `^create-questions-album` with a populated `**Required Fields**` drawer at
  EOF. Check `--dry-run -f json` leaves the file unchanged, `task_blocks[0].lines` marks
  the inserted row above the unchanged drawer and entry, and the write matches. Follow
  with multiple notes, checking append order within the authored zone and zero
  subsequent tidy repairs. Include the CLI distinction between implicit loose and
  explicit `#notes` on a zero-requirement owner with an existing `**Notes**` drawer.
  Keep requirement-owner and project routing tests green.
- In `tests/cli/capture/task_link_notes.rs` extend
  `caret_and_at_links_file_identical_note_blocks` with a loose note after the drawer in
  the draft and verify both spellings put it above the drawer on disk. In
  `tests/cli/capture/clip_notes.rs` cover `@route+id %c` on a drawer at EOF, including
  `--dry-run --no-clip` reporting insertion without a write.
- In `tests/cli/task_tidy.rs` test dry run, apply and a clean second pass for an open
  task with one loose note below a populated drawer. Expect `moves: 1`,
  `notes_filed: 0`, `notes_created: false` and unchanged closed and archived controls.
- Update `docs/task-requirements.md` sections 3, 3.1, 3.2 and 3.4 and
  `docs/task-anatomy.md` (Zones and note homes). Distinguish ordering new blocks at
  creation, inserting into existing blocks, and repairing existing drift with tidy. Keep
  the Gmail exception explicit.
- In `docs/capture.md` fix the no-requirements and clipboard ordering language near the
  end of “Requirement bullets”, the single-note placement rule, “Several notes at once”
  (including the worked output with bold drawer headers) and “Clipboard notes”.
  Distinguish the loose slot from new drawer placement. Include Reopen among trailing
  logs and keep Cancel Log first.
- Fix the clap help in `src/native/task_tidy/command.rs` and
  `src/native/capture/cli.rs`. The latter promises EOF placement without a Schedule or
  Work Log and describes all authored children preceding clips. Update the exact old
  wording asserted by `capture_help_lists_options_alphabetically` in
  `tests/cli/help_options.rs` to check the new placement rule.

### 5. Mirror the Rust rules in bob-plugins

Use `/sase_repo` and
`sase repo open bob-plugins -r "Mirror task note placement and fixtures"`. Read
`AGENTS.md` and work only in the printed checkout.

- In `plugins/task-status-cycler/src/196-task-block-layout-twin.js` mirror the authored
  prefix scan in `taskBlockSlotLine`. Compare numeric
  `taskBlockZoneRank(child.zone) <= taskBlockZoneRank("authored")`, since zone names
  sort differently as strings. Use `after(last)`, otherwise the first child's
  `lineIndex` or `block.lastLineIndex + 1`. Leave `drawer` at `tail()`.
- Implement `taskBlockSortKey(child)` with `taskBlockZoneRank(child.zone)` and
  `child.zone === "drawers" && !taskBlockIsNotesDrawer(child) ? 1 : 0`. Update
  `taskBlockDesiredOrder` and `taskBlockLayoutViolations`, retaining `ownsReqs` for
  `note-outside-notes`. Update the comments. The tidy twin already calls
  `taskBlockDesiredOrder`.
- Copy that layout fragment byte-for-byte to
  `plugins/bob-navigation-hotkeys/src/696-task-block-layout-twin.js`. Copy the canonical
  `tests/fixtures/task_reqs/layout.json` and `README.md` byte-for-byte into
  `plugins/<id>/scripts/fixtures/task_reqs/` for both `task-status-cycler` and
  `bob-navigation-hotkeys`. Also copy the README to the matching directories for
  `block-id-prompt` and `bob-ledger-tools`.
- `planOpenNoteKey` in `199d-open-note-key-plan.js` delegates headline and managed-line
  requests to `openLineNoteSlotPlan` in `199b-open-line-plan.js`. Managed-line `o`/`O`
  use it too. Preserve its explicit existing-Notes preference, normal headline `o`/`O`
  behavior and nested-note gestures.
- In `scripts/test-task-status-cycler-open-line.cjs` update `otherDrawers` in the
  note-home matrix to insert before `**The Goal**`. Test a loose note with a nested
  child before a non-Notes drawer. Check `Ctrl+Shift+O` on the headline and managed
  lines, plus `o`/`O` on a trailing log, insert after the entire note subtree and above
  the drawer. Verify the shifted origin for the log and keep existing Notes and project
  cases passing.
- Update item 4 of “Ctrl+Shift+O notes” in `docs/task-status-cycler.md`. Rebuild the
  committed bundles from fragments. Never hand-edit `main.js`.

## Verification

1. **Measure capture preview.** Before implementation retain a baseline release binary
   from the unchanged checkout. Compare it with the updated release on the same host and
   vault following `docs/develop/capture-performance.md`. Run
   `scripts/dev/bench_capture --json -b "$before" -b "$after" --only dry-run-plain,dry-run-routed,dry-run-typed,dry-run-link`
   with `BOB_DIR` set. Include paired dry runs for the drawer example and a drawer-first
   new draft in a scratch vault, since the standard lanes do not exercise that reorder.
   Report before/after p95 and host. The added work is local to the task block, with no
   additional subprocess or vault scan. Investigate and resolve regressions over 20% or
   missed budgets before landing. Keep CLI timings distinct from the Mac's 150 ms
   settled-preview budget.
2. **Check bob-cli.** Run `cargo fmt --all` and `just docs-gen`. Inspect the generated
   `docs/reference/cli/capture.md` and `docs/reference/cli/task.md`. Run
   `just docs-check` and `just check` (format, Clippy and workspace tests, including
   RL1–RL75, RW1–RW93, capture and tidy).
3. **Check bob-plugins.** Run `npm ci` after checkout, then `npm run build`,
   `npm run build:check`, `npm run docs:check` and `npm test`. Include
   `test-task-reqs-twin-copies.cjs`, `test-task-status-cycler-task-reqs-vectors.cjs` and
   `test-task-status-cycler-open-line.cjs`. Compare the copied files directly with the
   CLI originals, including the ledger README, which the copy test does not compare.
4. Deploy the verified plugins with `bob plugins sync`. Follow the linked `AGENTS.md`
   overwrite-refusal procedure if needed. Commit both repositories through `/sase_final`
   with Conventional Commit `fix` messages. The CLI and JSON contracts keep their
   existing shape.
