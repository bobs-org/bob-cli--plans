---
tier: tale
title: Avoid unnecessary Notes drawers on Ctrl+]
goal:
  Ctrl+] turns the last requirement into a loose note in place when an ordinary task has
  no Notes drawer, preserving its child bullets and cursor position.
size: small
proposed_by: bbugyi200.athena.1nb
proposed_with: codex/gpt-6.3-astra
create_time: 2026-12-16 19:01:36
status: wip
---

# Keep the last requirement in place when Ctrl+] turns it into a note

## Goal

Fix `bob.md#^fix-ctrl-right-bracket`. In the attached recording
(`vid/20261216_185331.mp4`), the task has a Linked From row and one requirement with a
child bullet. Ctrl+] adds a Notes header and indents both lines. The next press lifts
the requirement out and removes the header. The desired first press changes just the
requirement line, and the next press restores it.

### Before pressing Ctrl+] on “Explain the difference”

```markdown
- [ ] #task Add a record ^add
  - 🪢 **LINKED FROM:** [[#^src|Source]]
  - [ ] Explain the difference
    - A supporting detail
```

### After pressing Ctrl+]

```markdown
- [ ] #task Add a record ^add
  - 🪢 **LINKED FROM:** [[#^src|Source]]
  - Explain the difference
    - A supporting detail
```

The Obsidian command and Vim binding already reach it via `199-req-toggle.js`. Keep both
bindings and the single editor transaction. Leave vault contents, capture, tidy and
unrelated gestures alone.

## Placement rules

After the existing refusal checks, use the following order for a requirement becoming a
note.

| Situation                                                 | Result                                                                                                                                                          |
| --------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Leaf nested under another requirement                     | Keep the existing in-place conversion.                                                                                                                          |
| Direct child of the project's own `^prj` task             | Keep filing in the project's `## Notes` section, even for the last requirement.                                                                                 |
| Another requirement belongs to this task                  | File the whole subtree into Notes as today. Create `- **Notes**` first among drawers if missing.                                                                |
| Last requirement, recognized Notes drawer already present | Keep appending to that drawer, preserving its spelling and contents. The current Vim round-trip test covers this case.                                          |
| Last requirement, no Notes drawer                         | Convert the head in place. Keep its line, list marker, indentation, descendants, blank lines and surrounding rows. An unrelated drawer does not count as Notes. |

The task asks to limit drawer creation. Do not flatten or remove existing drawers. This
follows the ownership and note placement rules in `decisions:task-block-anatomy` and
`decisions:task-reqs-are-met-with-their-task`. Use the bold header and case-folded
identity from `decisions:drawers-keep-their-names`. Preserve the timestamp and anchor
rules in `decisions:requirements-carry-their-birth-minute`.

## Implementation

1. Start with `tests/fixtures/task_reqs/writes.json` in bob-cli. RW31 currently requires
   the bug even though its only sibling is Future Work. Change it to expect the direct
   note on line 2 and `notes_created: false`. Retain coverage of Notes appearing before
   Future Work with a separate case where another requirement remains. Add consecutive
   cases after RW85 for the examples below. Run
   `cargo test --lib task_block_layout::tests::req_writers_match_vectors` to confirm the
   failure.
2. In `src/native/task_block_layout/writers.rs`, `req_to_note` currently pulls every
   depth-one subtree and unconditionally calls `file_into_notes`. Decide before pulling.
   Use the existing forest to look for a different line with the same `owner_line` (JS
   `ownerIndex`), regardless of state. Dropped and carried siblings count. Requirements
   of a nested subtask or another task, and ordinary checklists, do not. For the last
   direct requirement, resolve its owner with `find_task`, preserving the missing-owner
   refusal. Use `capture_drawers::is_prj_parent` and `notes_drawer` for the exceptions
   above.
3. Reuse the existing nested leaf's physical-line replacement for the new in-place case,
   after checkbox removal and birth-minute translation. Return the original head index,
   depth 1, direction `req-to-note`, zero scooped, `notes_created: false` and JS
   `firstReq: false`. Preserve CRLF and the final newline state. Before writing a new
   loose direct child, confirm the translated line classifies as
   `TaskChildKind::Authored` with the existing filter and Gmail folder. A bare
   `**Important**` or `[[mail/example]]` would become a drawer or Gmail wire. In this
   narrow case use `not_a_note` with an explanatory notice and leave the source
   untouched. Keep the existing filing path for all section and drawer destinations.
   Keep stale, dropped, carried and nested-requirement refusals, note-to-requirement
   conversion, first-requirement filing and notices unchanged.
4. Use `/sase_repo` to open `bob-plugins` and follow its `AGENTS.md`. Mirror the Rust
   branch in `taskReqWriteReqToNote` in
   `plugins/task-status-cycler/src/198-task-reqs-writers-twin.js` using
   `taskBlockFindTask`, `taskBlockIsPrjParent`, `taskBlockNotesDrawer` and
   `taskBlockClassifyChild`. Copy the fragment byte-for-byte to
   `plugins/bob-navigation-hotkeys/src/698-task-reqs-writers-twin.js`. Copy
   `writes.json` into both plugins' `scripts/fixtures/task_reqs/` directories. Update
   the canonical fixture README and copy it to those two directories and to the
   corresponding block-id-prompt and bob-ledger-tools directories. Run `npm ci` and
   regenerate both bundles with `npm run build`. Never edit generated `main.js` files
   directly.
5. Align the writer comments, `docs/task-requirements.md` (§3.3 including refusals, the
   Ctrl+] row and §10) and the linked repo's `docs/task-status-cycler.md` toggle
   section. Distinguish an in-place edit from inserting a new note at the tail. Document
   the existing drawer and project exceptions.

## Verification and delivery

- In shared vectors assert exact lines, 1-based landing and result fields. Cover the
  recording with an unrelated task or subtask owning a requirement, a remaining dropped
  sibling, reuse of an existing mixed-case Notes drawer on the last conversion, a sole
  `^prj` requirement, a timestamped and anchored last requirement with CRLF, and a
  structural collision. Retain RW29, RW30, RW56 and RW81–RW84 as controls.
- In `scripts/test-task-status-cycler-req-toggle.cjs` exercise command and Vim on the
  recording shape without a final newline. Assert one replacement, cursor at the same
  offset into the text, no new notice, and a second press restoring the original bytes
  and normal first-requirement notice. Check a collision gives a notice and zero
  replacements. In `scripts/obsidian-task-reqs-e2e.cjs` add the last-requirement case
  with caret and one Undo, and correct the toggle group's obsolete bare `- NOTES`
  expectations to `- **Notes**` where a drawer is still required.
- In bob-cli run `cargo test --lib task_block_layout`, `just check` and
  `just docs-check`. In bob-plugins test the rebuilt bundles with
  `node --test --require ./scripts/hermetic-bob-env.cjs scripts/test-task-status-cycler-req-toggle.cjs scripts/test-task-status-cycler-task-reqs-vectors.cjs scripts/test-task-reqs-twin-copies.cjs`.
  Run `npm test`, `npm run validate`, `npm run docs:check` and the isolated
  `node scripts/obsidian-task-reqs-e2e.cjs --only toggle`. Report any unavailable live
  test separately from unit results. Use the SASE monitor workflow for long gates.
- Check both diffs, including generated entrypoints and fixture parity. Deploy from the
  linked checkout with `bob plugins sync` following its overwrite protections. Report
  verification and deployment results for both repos. No vault migration or live task
  edits are needed.
