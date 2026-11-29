---
tier: tale
title: Ctrl+] lifts drawer notes into requirements
goal:
  Ctrl+] on a task-drawer entry makes it a requirement and removes the drawer's header
  if that entry was its last line.
size: medium
decisions:
  drawer_scope:
    ask: Should Ctrl+] also lift entries out of named drawers other than Notes?
    choices:
      any:
        An entry in any task drawer becomes a requirement, and a drawer it empties loses
        its header
      notes:
        Only Notes-drawer entries lift; other drawers keep refusing with req_in_drawer
    default: any
    why: One rule covers every drawer, and Bob-written drawers stay nonempty
    answer: any
proposed_by: bbugyi200.athena.1hy
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-11-29 11:14:46
status: wip
---

# Ctrl+] lifts a drawer note into a requirement

Vault task: `^fix-ctrl-bracket-key` in `bob.md`, "Fix `<ctrl+]>` keymap on notes
bullets!"

## Problem

Bryan pressed Ctrl+] on the only entry of a task's `**Notes**` drawer. The task had a 🧱
BLOCKS line, then the `**Notes**` drawer with one entry, then a 🥀 ROTTEN LOG, and no
requirements. Obsidian showed
`Drawers hold notes — put the requirement directly under the task` and wrote nothing. He
expected the entry to become a requirement directly under the task, and the `**Notes**`
header to go away because it no longer had any entries.

The refusal is in the contract on purpose:

- bob-cli `src/native/task_block_layout/writers.rs` → `note_to_req` refuses
  `req_in_drawer` when the note's parent is a drawer header.
- Its byte-identical JS twin `taskReqWriteNoteToReq` in bob-plugins
  `plugins/task-status-cycler/src/198-task-reqs-writers-twin.js` does the same. That
  file is copied into
  `plugins/bob-navigation-hotkeys/src/698-task-reqs-writers-twin.js`.
- Shared vector `RW35` ("toggle refuses a note inside a drawer") in
  `tests/fixtures/task_reqs/writes.json` locks the refusal in place.
- `docs/task-requirements.md` §3.3 and the refusal table list `req_in_drawer` as a
  toggle refusal.

This is the inverse of the existing req→note direction. A depth-1 req that Ctrl+] turns
into a note is filed into `NOTES`, so Ctrl+] on that note now refuses to turn it back.
The plugin routing already sends a drawer entry to the toggle: `cyclerReqToggleKind`
returns `"note"` because the entry's parent chain reaches the task. So the fix lives
entirely in the writer and its twin, plus vectors, docs, and tests.

## Governing decisions

- `decisions:task-reqs-are-met-with-their-task`: drawers hold notes and reqs are
  checkbox children of the task. A req-owning task keeps its notes in a `NOTES` drawer
  that is born only when a note lands there. This fix keeps both rules: the lifted line
  leaves the drawer before it becomes a checkbox, and a Notes drawer the gesture empties
  goes away. That matches "a req-owning task with no notes has no Notes header".
- `decisions:drawers-keep-their-names`: a drawer is a direct, non-checkbox, whole-bold
  child bullet of a task, identified by its case-folded key. Recognition must use the
  existing drawer recognizers: Rust `capture_drawers::drawers` and JS
  `recognize_drawer_header`. Do not add a third test for what counts as a drawer.
- `decisions:bob-cli-releases-ride-a-daily-train`: never edit `Cargo.toml` versions or
  `CHANGELOG.md`. This change does not break any CLI or JSON contract, so it gets no
  `!`.

## New behavior (the contract)

`toggle_note_req` / `taskReqToggle` on a line L that is a plain authored note, whose
structural parent H is a drawer header recognized for the task T that owns H.
"Recognized" means H's parent line is T's `#task` line (T may be a nested subtask) and
the shared recognizer accepts H for T. Reserved and structural keys are never drawers.

> [!decision] drawer_scope = any Every recognized drawer lifts, whatever its key.

> [!decision] drawer_scope = notes Only a drawer whose key is `NOTES` lifts. An entry of
> any other recognized drawer keeps refusing `req_in_drawer` with today's copy, and
> `RW62` and `RW63` below expect `{"refused": "req_in_drawer"}`.

The write is one pure function over the whole note, which means one undo step in
Obsidian:

1. **Lift.** Pull L and its nested subtree. Trailing blank lines are excluded, the same
   way the depth-1 path uses `content_end`. Rewrite L's head to `- [ ] body`, keeping
   the existing `converted` prefix rule. Rebase the subtree from the drawer entry's
   indent to T's child indent, so nested lines keep their relative depth. Insert it at
   the end of T's reqs zone through `insertion_offset(…, ChildKind::Req, …)`, exactly
   like today's depth-1 note→req.
2. **First-req scoop.** If T owned no req before the gesture, run `scoop_loose_notes` as
   today. Run it _before_ checking whether the source drawer is empty. That way, when
   the source is `NOTES`, loose notes are filed into the existing header with its
   spelling and position kept, instead of being deleted and recreated.
3. **Remove the emptied source drawer.** Re-read T's drawers in the result and find the
   source drawer by key. If no nonblank line remains under its header, delete that
   header line only. Blank lines are never deleted. A drawer that still holds anything
   stays, including a remaining entry, a managed log, or a scooped note. This applies
   only to the drawer this gesture emptied. A drawer that was already empty before the
   gesture is never touched, which follows the task-drawers rule that explicitly
   authored empty drawers are preserved.
4. **Result.** Return `direction: note-to-req`, `depth: 1`, `scooped`, and
   `notes_created` (true only when the scoop created `NOTES`). `line_index` is the
   lifted req's head line in the final text: recompute it with `last_depth_one_req`
   _after_ the header removal. JS `firstReq` is `!hadReqs` as today. Do not add any new
   result field. The `lines` in the vectors pin header removal, and the vector runners
   stay the same shape.

These cases are unchanged:

- An entry nested under a drawer entry (drawer → entry → sub-entry) still refuses
  `req_parent`.
- The drawer header line itself still refuses `not_a_note` (RW39).
- A checkbox in a drawer (`- [ ] x` under `**Notes**`) is still no req. It still refuses
  `req_parent` (RW37 shape).
- Req→note is unchanged.
- Capture's `req_in_drawer` refusal is unchanged: `task_reqs::copy::REQ_IN_DRAWER` and
  the capture-grammar code stay.

This fixes one parity gap along the way. Today Rust says `req_in_drawer` when the parent
is merely _drawer-shaped_: a bold bullet that is not a task's drawer, such as one under
a note. JS says `req_parent` in that case. After the fix, both twins send anything that
is not a recognized task drawer to `req_parent` (vector `RW66`).

## Implementation

### 1. bob-cli (the authority, lands first)

- `src/native/task_block_layout/writers.rs`:
  - In `note_to_req`'s `else` branch (parent is neither a task nor a req), look for the
    grandparent task. Use `nearest_shallower_list_item_parent` on the parent, then
    `find_task`. Then match the parent line against
    `capture_drawers::drawers(contents, &task)`.
  - On a match that `drawer_scope` admits, call a new private helper, for example
    `lift_drawer_note(...)`, that performs steps 1–4. Reuse `pull_ranges`, `rebased`,
    `insert_lines`, `insertion_offset`, `scoop_loose_notes`, and `last_depth_one_req`.
    Header removal can be a small local helper that drops one physical line and keeps
    every other line's own ending (see `edit::physical_lines` and
    `restore_final_newline`).
  - Everything else falls back to `req_parent`.
  - Under `drawer_scope = notes`, a recognized non-`NOTES` drawer still returns
    `req_in_drawer`.
  - Update the `toggle_note_req` doc comment.
- `tests/fixtures/task_reqs/writes.json`:
  - Rewrite `RW35` in place. New title: "a lone Notes entry becomes a req and its
    emptied drawer goes". The new expectation is listed below.
  - Append `RW58`–`RW67`.
  - Update the `RW1`–`RW57` range in `tests/fixtures/task_reqs/README.md` and add one
    sentence naming `RW35` and `RW58`–`RW67` as the drawer-lift cases.
- The Rust runner in `src/native/task_block_layout/tests.rs` already executes every
  `toggle` case. Add no new runner fields. If useful, add one focused unit test that a
  gesture never deletes an already-empty drawer. For example, an untouched empty
  `**Future Work**` sibling survives a lift from `**Notes**`.
- Docs (behavior contract):
  - `docs/task-requirements.md` §3.3 `toggle_note_req` bullet: describe the drawer lift
    and the emptied-header removal.
  - Refusal table: under `any`, remove the `req_in_drawer` toggle row. Under `notes`,
    narrow it to "Toggle on an entry of a drawer other than Notes".
  - Obsidian gesture table, Ctrl+] row: add "a drawer note lifts into the reqs zone; an
    emptied drawer header goes".
  - Do not touch the capture `req_in_drawer` rows (§5 / `docs/capture.md`).
  - Run `just docs-check`.
- Gate: `just check` (or at least `just fmt lint test`).
- Commit: `fix(reqs): Ctrl+] lifts drawer notes into requirements`.

### 2. bob-plugins (the twin; open the linked repo with `/sase_repo`)

Read its `AGENTS.md` first. The fragments are a source build: edit `src/`, never
`main.js`.

- `plugins/task-status-cycler/src/198-task-reqs-writers-twin.js`: port the same change
  to `taskReqWriteNoteToReq`. Use `recognize_drawer_header` and `taskBlockFindTask` for
  recognition. Use the twin's existing `taskBlockPullRanges`, `taskBlockRebased`,
  `taskBlockInsertLines`, `taskBlockInsertionSlot`, `taskBlockScoopLooseNotes`, and
  `taskReqWriteLastDepthOneReq` for the write. Every untouched line must keep its own
  ending and the note's final-newline state. Update the header comment block above
  `taskReqToggle`. The fragment must stay ≤ 1000 lines.
- Copy that file byte-for-byte to
  `plugins/bob-navigation-hotkeys/src/698-task-reqs-writers-twin.js`.
- Copy bob-cli's updated `tests/fixtures/task_reqs/writes.json` and `README.md`
  byte-for-byte into `plugins/task-status-cycler/scripts/fixtures/task_reqs/` and
  `plugins/bob-navigation-hotkeys/scripts/fixtures/task_reqs/`. Also copy `README.md`
  into `plugins/block-id-prompt/scripts/fixtures/task_reqs/`. Those three copies are
  byte-identical today. `bob-ledger-tools`' README copy already differs and is out of
  scope. `scripts/test-task-reqs-twin-copies.cjs` checks the copies against bob-cli's
  canonical fixtures when run from the linked checkout.
- `scripts/test-task-status-cycler-req-toggle.cjs`: the "note in a drawer" case
  (currently a refusal expecting the `Drawers hold notes…` copy) becomes a success case.
  Assert:
  - the whole-note result
  - the cursor landing on the lifted req at the same text offset
  - the `◇ First requirement` notice, since that task owns no reqs
  - a single undo step

  Keep "the drawer title itself" as a refusal.

- If `scripts/obsidian-task-reqs-e2e.cjs` has a drawer-refusal probe, update it the same
  way.
- `docs/task-status-cycler.md`, the "Ctrl+] note and requirement toggle" section:
  - Drop "note inside a drawer" from the refusal list.
  - Add: "On an entry of a task drawer (under `notes`: of the task's Notes drawer)
    Ctrl+] makes it a requirement at the end of the reqs zone, and removes the drawer's
    header when that entry was its last line."
- Run `npm run build`, bump the manifest version of `task-status-cycler` and
  `bob-navigation-hotkeys` (patch), and regenerate the docs inventory. Then run
  `npm test`, `npm run validate`, and `npm run docs:check`.
- Run `bob plugins sync`. If it refuses an overwrite, follow `AGENTS.md`'s sync-refusal
  procedure. Never pass `-F` on your own. Another agent is changing `task-status-cycler`
  right now (Ctrl+Shift+O / open-line work), so fetch and rebase before bumping
  versions.
- Commit: `fix(task-status-cycler): Ctrl+] lifts drawer notes into requirements`.

## Vectors

Notation: one source line per bullet, `\t` = tab. `line` is 1-based. Each success expect
is `{lines, direction: "note-to-req", line, depth: 1, scooped, notes_created}`. The
stated rules above are the authority: if a vector below disagrees with them
byte-for-byte, fix the vector and say so in the commit.

**RW35 (rewritten): a lone Notes entry becomes a req and its emptied drawer goes.**
Toggle line 3.

Source:

- `- [ ] #task A ^a`
- `\t- **Notes**`
- `\t\t- an entry`

Expected lines:

- `- [ ] #task A ^a`
- `\t- [ ] an entry`

Result: line 2, scooped 0, notes_created false.

**RW58: the reported shape.** A managed link, a Notes drawer with one entry, a log, and
no reqs. Toggle line 4.

Source:

- `- [ ] #task Add support for intention rollovers ^rollovers`
- `\t- 🧱 **BLOCKS:** [[#^next]]`
- `\t- **Notes**`
- `\t\t- Every intention should be marked completed or rolled!`
- `\t- 🥀 **ROTTEN LOG**`
- `\t\t- *2026-11-27* — 🤷 no reason given · kept 1× in Next`

Expected lines:

- `- [ ] #task Add support for intention rollovers ^rollovers`
- `\t- 🧱 **BLOCKS:** [[#^next]]`
- `\t- [ ] Every intention should be marked completed or rolled!`
- `\t- 🥀 **ROTTEN LOG**`
- `\t\t- *2026-11-27* — 🤷 no reason given · kept 1× in Next`

Result: line 3, scooped 0, notes_created false.

**RW59: Notes keeps its other entries, and the req lands after the existing reqs.**
Toggle line 5.

Source:

- `- [ ] #task A ^a`
- `\t- [ ] first req`
- `\t- **Notes**`
- `\t\t- keep me`
- `\t\t- lift me`
- `\t- 🛠️ **WORK LOG**`

Expected lines:

- `- [ ] #task A ^a`
- `\t- [ ] first req`
- `\t- [ ] lift me`
- `\t- **Notes**`
- `\t\t- keep me`
- `\t- 🛠️ **WORK LOG**`

Result: line 3, scooped 0, notes_created false.

**RW60: nested lines travel and are re-indented.** Toggle line 3.

Source:

- `- [ ] #task A ^a`
- `\t- **Notes**`
- `\t\t- lift me`
- `\t\t\t- detail`
- `\t\t\t\t- deeper`
- `\t\t- stay`

Expected lines:

- `- [ ] #task A ^a`
- `\t- [ ] lift me`
- `\t\t- detail`
- `\t\t\t- deeper`
- `\t- **Notes**`
- `\t\t- stay`

Result: line 2, scooped 0, notes_created false.

**RW61: the first-req scoop reuses the Notes header instead of removing it.** Toggle
line 4.

Source:

- `- [ ] #task A ^a`
- `\t- loose note`
- `\t- **Notes**`
- `\t\t- lift me`

Expected lines:

- `- [ ] #task A ^a`
- `\t- [ ] lift me`
- `\t- **Notes**`
- `\t\t- loose note`

Result: line 2, scooped 1, notes_created false.

**RW62: a named drawer's last entry lifts and its header goes.** Toggle line 4.

Source:

- `- [ ] #task A ^a`
- `\t- [ ] first req`
- `\t- **Future Work**`
- `\t\t- later`
- `\t- 🛠️ **WORK LOG**`

Expected lines:

- `- [ ] #task A ^a`
- `\t- [ ] first req`
- `\t- [ ] later`
- `\t- 🛠️ **WORK LOG**`

Result: line 3, scooped 0, notes_created false. Under `drawer_scope = notes`, this case
expects `{"refused": "req_in_drawer"}`.

**RW63: emptying a named drawer on a zero-req task scoops loose notes into a created
Notes drawer.** Toggle line 4.

Source:

- `- [ ] #task A ^a`
- `\t- loose note`
- `\t- **Future Work**`
- `\t\t- later`

Expected lines:

- `- [ ] #task A ^a`
- `\t- [ ] later`
- `\t- **Notes**`
- `\t\t- loose note`

Result: line 2, scooped 1, notes_created true. Under `drawer_scope = notes`, this case
expects `{"refused": "req_in_drawer"}`.

**RW64: a drawer that still holds a managed log keeps its header.** Toggle line 3.

Source:

- `- [ ] #task A ^a`
- `\t- **Notes**`
- `\t\t- lift me`
- `\t\t- 🛠️ **WORK LOG**`
- `\t\t\t- *2026-11-20* — worked`

Expected lines:

- `- [ ] #task A ^a`
- `\t- [ ] lift me`
- `\t- **Notes**`
- `\t\t- 🛠️ **WORK LOG**`
- `\t\t\t- *2026-11-20* — worked`

Result: line 2, scooped 0, notes_created false.

**RW65: a sub-entry under a drawer entry still refuses.** Toggle line 4.

Source:

- `- [ ] #task A ^a`
- `\t- **Notes**`
- `\t\t- entry`
- `\t\t\t- sub-entry`

Expected: `{"refused": "req_parent"}`.

**RW66: a bold bullet under a note is not a drawer.** Toggle line 4. This pins Rust/JS
parity.

Source:

- `- [ ] #task A ^a`
- `\t- a note`
- `\t\t- **Looks Like A Drawer**`
- `\t\t\t- entry`

Expected: `{"refused": "req_parent"}`.

**RW67: CRLF.** RW35's source with `"eol": "crlf"`. The expected lines are the same as
RW35's, and the runner checks that the note stays CRLF.

Optional: add **RW68**, a nested subtask's drawer. Source: `- [ ] #task Outer ^o` /
`\t- [ ] #task Inner ^i` / `\t\t- **Notes**` / `\t\t\t- lift me`. Toggle line 4.
Expected: `- [ ] #task Outer ^o` / `\t- [ ] #task Inner ^i` / `\t\t- [ ] lift me`, line
3, scooped 0, notes_created false. The req belongs to Inner. If you add RW68, widen the
README range to match.

## Verification

- bob-cli: `just check` passes, including the RW runner over every new case.
  `just docs-check` passes.
- bob-plugins: `npm test`, `npm run validate`, and `npm run docs:check` pass. The
  twin-copy and fixture-copy drift tests pass against bob-cli's canonical fixtures.
- Real vault, after `bob plugins sync`: in `bob.md`, put the cursor on a `**Notes**`
  entry of an open task with no reqs and press Ctrl+]. The entry becomes `- [ ]`
  directly under the task's managed links, the empty `**Notes**` header disappears,
  `◇ First requirement` shows, and one Undo restores the original bytes. Pressing Ctrl+]
  again on the new req files it back into a re-created `**Notes**` drawer (the round
  trip).

## Non-goals

- A `^prj` project note's `## Notes` H2 section. Its column-zero bullets have no list
  parent, so they keep refusing `req_parent`. Lifting them, and deciding whether an
  emptied `## Notes` heading should go, is separate work.
- Ctrl+Shift+] (the task toggle) and its own Notes-drawer handling, tracked by the vault
  task `^fix-ctrl-shift-bracket`.
- Any new CLI surface, Mac Capture change, or capture-grammar change. Capture keeps
  `req_in_drawer`.
