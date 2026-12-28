---
tier: tale
title: Center the new note when Ctrl+Shift+O opens it
goal:
  Ctrl+Shift+O scrolls its new note to the middle of the screen, like Vim's zz, so the
  note never opens behind the status bar.
size: small
proposed_by: bbugyi200.apollo.bob-cli-192--review
proposed_with: codex/gpt-6.3-astra
bead: bob-cli-192
create_time: 2026-12-27 21:27:51
status: wip
---

- **BEAD:**
  [bob-cli-192](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-192/README.md)

# Center the new note when `Ctrl+Shift+O` opens it

Task bead: `bob-cli-192`. The Bob task asks that `Ctrl+Shift+O` "run `zz` (or something
like that) before going into insert-mode".

## Problem

The attached recording shows the bug. The cursor is on a `#task` headline whose Notes
drawer ends far below the screen. `Ctrl+Shift+O` files the new note in the right place,
but the view scrolls only far enough to reach it. The note opens on the last screen row,
where Obsidian's status bar covers it, so the typed `foobar` shows only as `foo`.

## Cause

Everything is in the linked repo `bob-plugins`, plugin `task-status-cycler`.

- `applyOpenNoteKey` in `src/141-plugin-open-line.js` inserts the note, moves the
  cursor, and enters insert mode. It never asks for a scroll position, so CodeMirror's
  default "nearest edge" scroll puts the note at the bottom.
- The plugin already has a `zz` helper, `scheduleCenterEditorLineInView` in
  `src/180-plugin-editor-edits.js`. Pomodoro completion uses it. It queues the scroll
  for the next frame. The request can precede the insert-mode switch even though the
  scroll runs afterward. Verify in Obsidian that no later scroll overrides it for
  `Ctrl+Shift+O`.

## Behavior after the fix

- Every `Ctrl+Shift+O` that opens a note centers the new note line, as `zz` does, even
  when the note was already on screen. At document edges, center as far as the editor's
  scroll range allows.
- This holds for Vim normal mode, insert mode, and non-Vim, on tasks, requirements,
  drawers, notes, `^prj` rows, and lines outside a task.
- Note placement, the inserted text, stamps, Undo, and the removal of an empty note do
  not change. When the empty note is removed, a cursor on it returns to where the key
  was pressed. A cursor moved elsewhere keeps its line. The old scroll position is not
  restored.
- `o` and `O` keep their current scrolling. The task names only `Ctrl+Shift+O`.

No decision record covers editor scrolling here. `decisions:task-block-anatomy` governs
where notes are filed, and this plan leaves that alone.

## Changes in `bob-plugins`

Open the repo with `/sase_repo` and read its `AGENTS.md` first. Edit `src/` fragments
only, then run `npm run build`. Never hand-edit `main.js`.

1. **`plugins/task-status-cycler/src/141-plugin-open-line.js`**: in `applyOpenNoteKey`,
   after the scaffold is armed and before the insert-mode switch, call
   `this.scheduleCenterEditorLineInView(cm, plan.cursorLine, plan.cursorCh)`.
   - All three entry points (the keydown listener and both commands) go through this
     method, so one call covers them.
   - Pass `cm`, the editor that received the cursor. The helper resolves both the Vim
     adapter and a plain Obsidian editor. Do not pass a Markdown view: its fallback
     could scroll a different pane.
   - Add a short comment saying why: the nearest-edge scroll leaves the note under the
     status bar.
2. **`plugins/task-status-cycler/src/110-plugin-lifecycle.js`**: the comment on
   `pendingPomodoroCenterDeferred` says it is only for Pomodoro placeholders. Say that
   `Ctrl+Shift+O` notes share it. Keep the field name.
3. **`plugins/task-status-cycler/manifest.json`**: bump the patch version (`1.76.1` →
   `1.76.2`, or the next patch if master has moved).
4. **`docs/task-status-cycler.md`**, section "Ctrl+Shift+O notes": add that the view
   centers on the new note, like Vim's `zz`, so it does not open under the status bar.
   Run `npm run docs:gen` for the generated version rows.

## Tests

### Unit: `scripts/test-task-status-cycler-open-line.cjs`

The harness has a stub `EditorView`, so unit tests check the request to center. The
real-Obsidian test below checks the scroll itself.

- In `makePlugin` and `registeredOpenNoteCommands`, replace
  `scheduleCenterEditorLineInView` with a recorder.
- Through both the keydown path and the command path, assert exactly one request, with
  the edited editor and the new note's line and column, made before
  `enterVimInsertMode`. Cover a note added to an existing drawer, a `**Notes**` drawer
  created with its first note, and a `^prj` note that creates `## Notes`.
- Exercise insert mode through the command with `cm.state.vim.insertMode` set to `true`.
  Emitting `vim-mode-change` alone does not set the state read by `getCurrentVimMode`.
  Assert one request and no call to `enterVimInsertMode`.
- Assert no request when the command runs with `checking === true`, and none for `o` or
  `O`.

### Real Obsidian: `scripts/obsidian-task-reqs-e2e.cjs`

Add an optional `expect.centered` to `runCase`. Other scripts import `runCase`, so cases
without the field must behave as they do now. For a case with the field:

- After `setDoc`, set the editor's `scrollDOM.scrollTop` to 0. Otherwise a view left
  centered by the previous case could make the next one pass.
- Check the caret with `cm.coordsAtPos(cm.state.selection.main.head)` after the deferred
  scroll has had a frame to render, before typing, and again after the existing post-key
  wait. Collect both results alongside the document and caret assertions. Fail if either
  measurement has no coordinates, if the caret's middle is more than two line heights
  from the middle of `scrollDOM`, or if its bottom is below the top of a visible
  `.status-bar`.

Add three cases to `VIM_CASES`: Vim normal, Vim insert, and non-Vim. Each uses a few
lines of prose, then a task whose `**Notes**` drawer has about 60 notes, then about 60
lines of prose. The caret starts on the headline. Set `vim: true` for the Vim cases and
send `Escape` for normal or `Escape` then `i` for insert. For non-Vim, omit `vim` and
avoid the `vim ` name prefix, which also enables Vim in `runCase`. Then send
`Ctrl+Shift+O` followed by the individual keys `f`, `o`, `o`. Expect the exact document,
the caret after `foo`, and `centered`.

## Validation

1. In `bob-plugins`: `npm ci`, `npm run build`, `npm run docs:gen`, `npm run validate`,
   `npm run docs:check`, then `npm test`. Set `BOB_CLI_DIR` to the current `bob-cli`
   checkout for `docs:check` so it skips the separate cache clone. Let `npm test` run
   without other heavy work on the same machine, because it includes timing tests.
2. The real-Obsidian test needs athena; apollo has no Obsidian. It can run while
   `npm test` runs on apollo. Copy the working tree to two new directories on athena's
   disk, not its in-memory `/tmp`, and put the old `main.js` (from the base commit) in
   one of them. Run both copies at the same time:

   ```bash
   node --experimental-websocket scripts/obsidian-task-reqs-e2e.cjs --only vim --report <file>
   ```

   - Old `main.js`: the three new cases must fail on `centered`, and only on that.
   - New `main.js`: every `vim` case must pass, including the ones that check an empty
     note is removed on Escape.
   - If a new case fails because a later scroll moves the view, fix the timing in the
     plugin. Do not loosen the check.
   - Remove the two directories afterwards.

3. Deploy from this checkout with
   `bob plugins sync --repo "$PWD" --no-pull -p task-status-cycler`. If it refuses,
   follow "When sync refuses an overwrite" in `docs/develop/deployment.md`. Never pass
   `-F`.

No `bob-cli` files change, and vault notes are never edited.

## Finish

Record the return on `bob-cli-192` before closing it. For Bryan's check, use: on the
Mac, run `bob plugins sync`, reload Obsidian, and press `Ctrl+Shift+O` on a task whose
notes run past the bottom of the screen; the new note opens mid-screen. Then close the
bead with a note that says what was verified.
