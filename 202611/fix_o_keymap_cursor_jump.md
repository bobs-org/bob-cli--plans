---
tier: tale
title: Fix the o keymap cursor jump on Esc
goal:
  Esc after an untouched o/O/Ctrl+Shift+O scaffold restores the note without moving the
  cursor or viewport away from the task.
size: small
decisions:
  esc_cursor_target:
    ask:
      When Esc removes an untouched `o`/`O` scaffold, should the cursor go back to where
      the key was pressed?
    choices:
      origin:
        Cursor returns to the pressed line and column, as if `o` never ran (Vim's
        `o<Esc>u`)
      neighbor: Cursor lands on the line above the removed scaffold, at column 0
    default: origin
    why:
      The prune restores the pre-o bytes, so the pre-o cursor is exact for every
      scaffold
    answer: origin
proposed_by: bbugyi200.athena.1hv.2
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-11-29 10:54:40
status: wip
---

# Fix the `o` keymap cursor jump (`^fix-o-keymap`)

## Problem

Vault task `bob.md#^fix-o-keymap` ("Fix `o` keymap cursor jump!") links a 12 s screen
recording, `vid/20261129_094646.mp4`. Its key log is `o`, `Ctrl+[`, then `k`/`j`
navigation:

1. The cursor is on headline 156, `- [/] #task Fix bank note completion!`. The task has
   a LINKED FROM line, a loose image-embed note bullet, and a `🛠️ WORK LOG` drawer, and
   no reqs.
2. `o` works as designed. It opens the task's first requirement and scoops the loose
   note into `Notes`, with the notice `◇ First requirement · filed 1 note under NOTES`.
   The cursor lands on the new req (line 158). The view also scrolls so that the
   headline goes off the top of the screen.
3. `Ctrl+[` (Esc) with nothing typed correctly restores the original bytes. The word and
   character counts return to 6,474 and 47,586. **But the cursor jumps to line 11 at the
   top of the note**, the first line after `bob.md`'s 10-line frontmatter.

## Root cause

All of this is in the linked repo **bob-plugins**, plugin `task-status-cycler`. Both
full-document writes are in `plugins/task-status-cycler/src/141-plugin-open-line.js`:

- **The Esc jump (the bug).** `flushOpenLineScaffold()` runs on `vim-mode-change` →
  normal, on `blur`, on `active-leaf-change`, and on `file-open`. It writes the pruned
  text back with one `cm.replaceRange(pruned, {0,0}, {last, lastLen})` over the **whole
  document** and never sets the cursor afterwards. CodeMirror 6 maps a cursor inside a
  replaced range to the start of the replacement. Every scaffold prune therefore sends
  the cursor to offset 0. Obsidian's atomic Properties widget then pushes the cursor to
  the first line after the frontmatter, which is line 11 in the video. Both kinds of
  prune do this: the scoop revert (`scaffold.expectedEmptyText` → `originalText`) and
  the single-line splice.
- **The `o` scroll (same cause, smaller symptom).** `applyOpenLinePlanToCodeMirror()`
  handles the `kind: "replace"` plan (the first-req scoop) with the same whole-document
  `replaceRange`. It does then call `setCursor(plan.cursorLine, plan.cursorCh)`, so the
  cursor is correct. But replacing the whole document resets the viewport anchor, and
  the scroll-into-view puts the new req at the very top of the screen. That is why the
  headline disappears in step 2. Replacing the whole document also drops every
  CodeMirror fold and decoration in the note.

The unit harness never caught this. `createTextEditor()` in
`scripts/task-status-cycler-harness.cjs` does not map the cursor through `replaceRange`,
and every open-line test puts the task on line 0. On line 0, "jumped to offset 0" looks
the same as "stayed on the headline".

This repo already has a rule against writing the whole document:
`plugins/bob-ledger-tools/src/139f-task-settle-editor-diff.js` ("touches only changed
hunks and never replaces the whole document") and
`plugins/bob-navigation-hotkeys/src/181-editor-line-diff.js`. Plugins do not share code,
so task-status-cycler gets its own small single-hunk helper. The open-line change is
always one contiguous region, so it does not need Myers.

## Governing decisions

- `decisions:task-reqs-are-met-with-their-task`: a req-owning task keeps its notes in a
  `NOTES` drawer, born with the first note. The bytes of the `o` scoop, and of the
  unscoop on an untouched Esc, stay exactly as they are today. This fix changes only
  _how_ those bytes reach the editor and where the cursor ends up.
- `decisions:drawers-keep-their-names`: nothing about drawer titles changes.

## Changes (bob-plugins; open it with `/sase_repo` first)

Read the repo's `AGENTS.md` first. `task-status-cycler` builds from
`src/fragments.json`. Edit only the `src/` fragments, run `npm run build`, and never
hand-edit `main.js`. Each fragment must stay at or below 1000 lines: `199b` is at 661
and `141` is at 299.

### 1. Pure helpers: `plugins/task-status-cycler/src/199b-open-line-plan.js`

Add these at the end of the file, next to `pruneOpenLineScaffold`. They must not use
Obsidian, `this`, or the clock.

- `openLineTextHunk(before, after)` finds the single line hunk that turns `before` into
  `after`:
  - Split both texts on `/\r?\n/`. Keep the line ending from
    `taskBlockDocumentLineEnding(before)`.
  - Pair off the common leading lines (`prefix`). Then pair off the common trailing
    lines (`suffix`), capped so they never overlap the prefix.
  - Return `null` when the texts are equal. Otherwise return
    `{ fromLine, oldEndLine, newEndLine, oldLines, newLines, lineEnding }`, with
    exclusive ends.
- `openLineHunkReplacement(before, after)` returns `null` or one `{ text, from, to }`
  (CodeMirror `{line, ch}` positions) such that one `replaceRange(text, from, to)` turns
  `before` into exactly `after`. It must handle each of these:
  - replacing a middle run of lines;
  - pure insertion (the old middle is empty);
  - pure deletion (the new middle is empty);
  - hunks that touch the end of the document, with and without a final newline,
    including the `^prj` `## Notes` section appended at the end;
  - CRLF.
- `openLinePrunedCursor(before, after, cursor, origin)` returns the cursor position in
  `after` coordinates. Here `before` is the live text and `after` is the pruned text:
  - live cursor above the hunk: unchanged;
  - live cursor below the hunk: line shifted by `newEndLine - oldEndLine`, same `ch`;
  - live cursor inside the hunk (the normal case: still on the empty scaffold line or
    the scoop region): **`origin`** (see decision `esc_cursor_target`). Clamp `line` to
    the last line of `after` and `ch` to that line's length. If there is no usable
    `origin`, use `{ line: min(fromLine, last), ch: 0 }`.

  > [!decision] esc_cursor_target = neighbor The inside-hunk case returns
  > `{ line: max(fromLine - 1, 0), ch: 0 }` in `after` coordinates, and `origin` is not
  > stored at all. Section 2 then leaves out the `origin` plumbing, and test 3 asserts
  > the line above the scaffold instead of the pressed position.

Export all three from `src/210-exports.js` alongside `pruneOpenLineScaffold`.

### 2. Editor wiring: `plugins/task-status-cycler/src/141-plugin-open-line.js`

- Add `replaceCodeMirrorTextMinimally(cm, nextText)`. It reads
  `this.getCodeMirrorContents(cm)`, asks `openLineHunkReplacement` for the edit, and
  makes **at most one** `cm.replaceRange`. It returns whether a write happened.
- `applyOpenLinePlanToCodeMirror`, `replace` branch: use
  `replaceCodeMirrorTextMinimally(cm, plan.updated)` instead of the whole-document
  range, and keep the explicit `setCursor(plan.cursorLine, plan.cursorCh)`. The scoop
  must stay one CodeMirror transaction: the existing test "first-req scoop apply is one
  CodeMirror transaction" must still count exactly one `replaceRange`.
- `armOpenLineScaffold(cm, plan, path, editor, origin)`: store `origin`, the cursor
  `{line, ch}` from _before_ the plan was applied, on `this.openLineScaffold`. Pass it
  from `applyVimOpenLine` and from `applyOpenNoteKey` (the `Ctrl+Shift+O` path, both the
  Vim and the non-Vim command). Both already read `cm.getCursor()` before applying.
- `flushOpenLineScaffold`, prune branch:
  1. Read the live `cm.getCursor()` before writing.
  2. Write with `replaceCodeMirrorTextMinimally(cm, pruned)`.
  3. Set the cursor to
     `openLinePrunedCursor(contents, pruned, liveCursor, pending.origin)` through the
     existing `this.setCodeMirrorCursor(cm, line, ch)` helper (from
     `140-plugin-vim.js`), clamping `ch` with `this.getCodeMirrorLineClampedCh`.
  4. Return `true`, as today.

  Keep the existing safety checks unchanged: disarm first, and refuse when the stored
  path and the live path disagree. Do not touch the nonempty-scaffold branch
  (`applyTaskSettleToEditor`); Bob Ledger Tools' settle already applies minimal hunks.

`Ctrl+Shift+O` shares this path and gets the same fix. Do **not** change where
`Ctrl+Shift+O` places notes; vault task `^fix-ctrl-shift-o-again` covers that
separately.

### 3. Tests: `scripts/test-task-status-cycler-open-line.cjs`

Add an opt-in editor wrapper that **maps the cursor like CodeMirror 6** on every
`replaceRange`, for example `wrapMappingEditor(text, cursor)` built on the existing
`wrapEditor`. Convert the cursor to an offset and apply `ChangeDesc.mapPos(pos, -1)`
semantics:

- `pos < from`: unchanged;
- `from <= pos < to`, or a pure insertion at `pos == from`: maps to `from`;
- `pos >= to` (with `to > from`): shifted by `insert.length - (to - from)`.

Leave the existing tests on the plain wrapper. Then add:

1. **Screencast regression (scoop `o` + Esc).** Build a note with frontmatter,
   `## Tasks`, one earlier task, and then the video's task: headline
   `- [/] #task Fix bank note completion! ^fix-bank-note-cmpl`, a `🪢 **LINKED FROM:**`
   line, a `\t- ![[img/shot.png|400]]` note bullet, and a `🛠️ **WORK LOG**` drawer with
   one entry. Put the cursor on the headline at `ch` 8, which is well below line 0.
   - `o` must produce the scoop notice. It must make exactly one `replaceRange`, whose
     `from.line` is after the headline and whose `to` ends before the last line (not the
     whole document). The cursor must be on the new req.
   - `emit("vim-mode-change", {mode: "normal"})` must restore the original bytes exactly
     and leave the cursor at `{line: headline, ch: 8}`.
   - Run the same test against the **unfixed** code to confirm it fails. With the
     mapping wrapper, the cursor would land at `{0, 0}`.
2. **Insert-path prune keeps a minimal range.** Use `o` on a headline that already has
   reqs, and `O` on a root headline (the empty `#task` scaffold), both well below
   line 0. Esc must make one `replaceRange` that covers only the scaffold line, and the
   cursor must return to the pressed line and column.
3. **Cursor moved off the scaffold.** After `o`, `setCursor` to a line below the task
   block, with nothing typed, then `emit("blur")`. The scaffold must be pruned, and the
   cursor must move up by the removed line count with the same `ch`. A cursor above the
   hunk must stay unchanged.
4. **`Ctrl+Shift+O` created-drawer prune.** Use the reuse fixture of the "Ctrl+Shift+O
   creates a req owner's Notes drawer with its first note" test, moved below line 0.
   `applyOpenNoteKey` followed by a flush must restore the bytes and return the cursor
   to the pressed position.
5. **Pure helper vectors.** `openLineHunkReplacement` must round-trip `before` → `after`
   for: middle replace, pure insert, pure delete, an edit at the end of the document
   with and without a final newline, CRLF, and equal texts (`null`).
   `openLinePrunedCursor` must cover the above, inside (with and without `origin`), and
   below cases, plus clamping.

### 4. Docs: `docs/task-status-cycler.md` (owned by bob-plugins and mounted into the Bob site)

Make these two edits:

- In "o and O continuation", extend the paragraph "Leaving insert, blurring, or
  switching leaf while the scaffold still holds no typed text removes it…". Say that the
  removal rewrites only the changed lines and puts the cursor back where `o`/`O` was
  pressed. A cursor moved elsewhere keeps its line.
- In "Ctrl+Shift+O notes", extend "Leaving the new note empty removes the scaffold…" in
  the same way.

Do not touch any other docs. No CLI, JSON, or capture contract changes, and no bob-cli
changes.

## Validation (in the bob-plugins checkout)

```bash
npm run build
npm run build:check
node --test --require ./scripts/hermetic-bob-env.cjs scripts/test-task-status-cycler-open-line.cjs
npm test
npm run validate
npm run docs:inventory:check
BOB_CLI_DIR=<path to a bob-cli checkout> npm run docs:check
bob plugins sync
```

`bob plugins sync` is required by bob-plugins `AGENTS.md`. If it refuses to overwrite
another checkout's deploy, follow that file's procedure: never pass `-F` on your own.

## Hand-check for Bryan (after sync; not automatable here)

Open `bob.md` in Obsidian, below the frontmatter:

- On a task with a loose note and no reqs: `o` shows the scoop notice, and the headline
  stays on screen. `Esc` restores the note, and the cursor sits on the headline at the
  column where `o` was pressed. The view does not jump.
- On a task that already has reqs: `o` then `Esc` puts the cursor back on the headline.
- `O` on a grouped headline jumps to the `## Tasks` intake. `Esc` returns the cursor to
  the grouped headline.

## Out of scope

- Where `Ctrl+Shift+O` places notes (`^fix-ctrl-shift-o-again`), the `Ctrl+Shift+]`
  keymap (`^fix-ctrl-shift-bracket`), and every other keymap-fix task in `bob.md`.
- Changing which bytes the `o`/`O`/`Ctrl+Shift+O` scaffold or its prune writes.
- Closing or logging on the vault task. Bryan closes `^fix-o-keymap` himself.
