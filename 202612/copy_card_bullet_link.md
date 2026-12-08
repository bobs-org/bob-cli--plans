---
tier: epic
title: 'Copy card: copy the bullet''s link with B'
goal: 'Cmd+Y then B copies the canonical block link of the list item under the cursor
  (bank rows, notebook notes, note bullets under tasks), and a note bullet with no
  ID is named through the pre-filled Block ID prompt and copied in one gesture, without
  disturbing any existing Copy card key, row, or invariant.

  '
phases:
- id: bullet-link-row
  title: The B Bullet link row (read-only)
  depends_on: []
  size: medium
  description: 'bullet-link-row: add the BULLET group and reserved B row to the nav
    Copy card with ready, duplicate, and no-id states, a conservative note-bullet
    predicate, tests, real-Obsidian e2e, docs, and deploy.'
- id: block-id-naming-api
  title: block-id-prompt api.blockIdNaming v1
  depends_on: []
  size: small
  description: 'block-id-naming-api: expose a never-rejecting nameLine API that opens
    the existing Block ID prompt for a given line and settles named, cancelled, or
    refused, with tests and API docs.'
- id: bullet-name-and-copy
  title: B names a bare note bullet, then copies
  depends_on:
  - bullet-link-row
  - block-id-naming-api
  size: small
  description: 'bullet-name-and-copy: make the no-id bullet row actionable when api.blockIdNaming
    v1 exists, closing the card, naming through the prompt, and copying the resulting
    link, with fallback, tests, e2e, and docs.'
proposed_by: bbugyi200.athena.1l6
proposed_with: claude/opus
create_time: 2026-12-08 06:53:29
status: done
bead_id: bob-cli-vt
---

- **PROMPT:** [prompts/202612/copy_card_bullet_link.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/copy_card_bullet_link.md)
- **BEAD:** [bob-cli-vt](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-vt/README.md)

# Copy card: copy the bullet's link with `B`

## Why

Source task: `^option-copy-note` in `~/bob/bob.md` ("Add option to copy note bullet link
to clipboard!"). Its screen recording (`~/bob/vid/20261208_063733.mp4`) shows Bryan on
`- [ ] $20.00 Google Cloud 4l2t4 ^bank-8b06d52a` in `bank/2026-12.md`. He presses
`Cmd+Y` and gets only Path / File name / Note name / Note link, then closes the card
with `Ctrl+[`. That line has a block ID, but the Copy card can link only to the whole
note (`L`) or to a `#task` (`K`). A bank row, a notebook note, an Event Task description
bullet, or a note under a task cannot be linked without typing
`[[2026-12#^bank-8b06d52a]]` by hand.

## The design

**One new key, one new group, and the bullet the cursor is on.** The Copy card gains a
`BULLET` group with a single row, `B  Bullet link`. It copies the canonical block link
of the list item under the cursor, for example `[[2026-12#^bank-8b06d52a]]`. The rest of
the card is unchanged.

```
 ┌──────────────────────────────────────────────────────────┐
 │ ⧉  Copy                                                  │
 │    bank/2026-12.md                                       │
 │  P  Path         ~/bob/bank/2026-12.md                ↵  │
 │  F  File name    2026-12.md                              │
 │  N  Note name    2026-12                                 │
 │  L  Note link    [[2026-12]]                             │
 │  ─── BULLET  $20.00 Google Cloud 4l2t4 ───────────────   │
 │  B  Bullet link  [[2026-12#^bank-8b06d52a]]              │
 │  ↵ copy path   ↑↓ select   esc q close                   │
 └──────────────────────────────────────────────────────────┘
```

Principles the phases must keep:

1. **Narrowing order.** Groups read from widest to narrowest scope: file rows, file
   templates, diagnostic, `TASK` / `LINKED TASK`, then **`BULLET`**, then `CHIP`. On a
   note bullet under a task, both the task and the bullet appear, and `K` and `B` are
   each one key away.
2. **A key never changes meaning.** `B` joins `P F N L I K C` as a reserved builtin key.
   The reservation holds even when its row is hidden, and a template that claims `b`
   gets the collision reason `key b is Bullet link's`. `P` stays the `↵` default, so
   `Cmd+Y Cmd+Y` keeps copying the path.
3. **Preview and clipboard never disagree.** The row shows exactly what `B` copies. It
   uses the same canonical link-note rule as the Task link row (`copyCardLinkNote` →
   `canonicalDependencyLink`): the basename, or the vault path without `.md` when the
   basename is ambiguous or the note is under `done/`.
4. **Quiet where a link would be wrong.** A duplicated `^id` (two lines in the buffer
   carry it) gets a dimmed row with a reason rather than a link that could resolve to
   the other line. Managed lines without an ID (Depends-On, BLOCKS, LINKS, LINKED FROM,
   MOVED, logs and their rows, drawer headers, Gmail wires) never grow a group.
5. **Naming is explicit, never minted.** A note bullet with no ID is offered _naming_
   through the same Block ID prompt `Ctrl+6` opens, with its suggestion pre-filled.
   Nothing is auto-minted. This follows Bryan's note on `^fix-id-auto-ctrl-shift-b`: "I
   should always be prompted for an ID … The ID that was auto-added should be
   pre-filled". After the prompt's Save lands, the link is on the clipboard. Two keys
   (`B`, `↵`) take a bare note bullet to a copied link. Merely copying still never
   writes the vault.

### Which line is "the bullet"

The cursor line qualifies when all of the following hold:

- There is exactly one selection, with head and anchor on that same line.
- The line is outside frontmatter and fences. Reuse `copyCardLineIsInFence` so
  list-nested backtick/tilde fences and four-space fences behave like the task resolver.
- The line is a Markdown list item (`PROJECT_LIST_ITEM_RE`), not a `#task` line; the
  `TASK` group owns those.

The line then resolves to one of four states, mirroring the task resolver's vocabulary:

| State       | When                                                                   | Row                                                                                     |
| ----------- | ---------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `none`      | not a qualifying bullet, or no ID and not a note bullet (see below)    | no group                                                                                |
| `ready`     | trailing `^id` (`getTrailingBlockId`) found exactly once in the buffer | `B Bullet link [[note#^id]]`, copyable                                                  |
| `duplicate` | the same trailing `^id` sits on 2+ unfenced lines                      | dimmed: `^id is on N lines in this note`                                                |
| `no-id`     | no trailing ID, and the line is a **note bullet**                      | dimmed: `none yet · Ctrl+6 names one` (phase 1); actionable name-and-copy row (phase 3) |

`ready` and `duplicate` apply to any qualifying list item, checkboxes included, because
copying is read-only. Bank rows are the motivating case.

`no-id` applies only to a **note bullet**, following [[decisions:task-block-anatomy]]
and the glossary's Note Bullet. Naming writes the line, so the classification is
deliberately conservative:

- **Outside any task block** (`findOwningTaskLine` is `null`): a plain list item with no
  checkbox that is not a dedicated Task Link bullet (`parseLinkPickerTaskLink`). This
  covers notebook bodies, project `## Notes` sections, and plain lists in any note.
  (Event Task description bullets and other notes under a `#task` take the inside-a-task
  rule below.)
- **Inside a task block:** walk `findNearestParentListItem` up to the owning task and
  classify the owner's direct child on that chain with nav's byte-copied Rust twin
  `taskBlockClassifyChild` (`696-task-block-layout-twin.js`, `nestedTaskOpen` `null`).
  - `managed-link`, `managed-log`, and `wire` children disqualify the line, and so do
    rows beneath them (log rows).
  - If the line is that direct child itself, it qualifies only as `authored`, so a
    drawer header or requirement does not.
  - If the line sits deeper, under an authored note, a drawer, or a req, it qualifies
    unless it is a checkbox.
- Anything uncertain answers `none`. The fallback is always "no group", never "offer to
  write".

A Task Link bullet keeps its `LINKED TASK` group exactly as today. It gains a `BULLET`
group only if it carries its own trailing `^id`.

### The divider

`BULLET` uses the existing divider anatomy (rule · faint caps label · muted ellipsized
title · rule; `.bob-copy-card-divider*` in `styles.css`) so it sits naturally under
`TASK`. The title is the bullet's clean text:

- strip the list marker, an optional `[.]` checkbox, the trailing `^id`, inline fields
  (`[created:: …]`), and Tasks emoji dates;
- collapse whitespace;
- fall back to `(empty bullet)`.

The full text goes in the title attribute. It is not the glossary label "NOTE": the row
also serves bank rows and checklists, and `Note link` already means the whole note.

## Phases

### Phase 1 — `bullet-link-row`: the `B` Bullet link row (read-only)

Size: medium. No dependencies.

Open `bob-plugins` with `/sase_repo` (`sase repo open bob-plugins`) and read its
`AGENTS.md`. All work is in `plugins/bob-navigation-hotkeys/src/` (committed source
build: edit fragments, run `npm run build`, never hand-edit `main.js`; each hand-edited
fragment ≤ 1000 lines).

1. **New fragment `101e-copy-card-bullet.js`**, listed right after
   `101d-copy-card-links.js` in `fragments.json`. It contains only function declarations
   (fragments share one scope):
   - `resolveCopyCardBullet(lines, selections)` → frozen
     `{ state: "none"|"ready"|"duplicate"|"no-id", line, blockId, title, occurrences, nameable }`.
     Pure, with one pass over the lines for contexts and the duplicate count; never
     throws, and answers `none` on bad input.
   - `copyCardBulletIsNoteBullet(lines, line, contexts)`: the predicate from "Which line
     is the bullet".
   - `copyCardBulletDisplayText(line)`.
   - `buildCopyCardBulletLinkRow(spec, relativePath, bullet, markdownPaths)` → a
     `group: "bullet"` row in the `ready` or `unavailable` state, built from
     `copyCardLinkNote(relative, blockId, markdownPaths)`.
2. **Builtin row.** In `101-copy-card-model.js`, add
   `{ id: "bullet-link", key: "b", label: "Bullet link", needs: [] }` to
   `COPY_CARD_BUILTIN_ROWS` between `task-link` and `chip`. Reservation and collision
   copy then follow automatically. In `101d`, `buildCopyCardBuiltinRowLists` routes
   `bullet-link` into a new `bulletBuiltins` list. `buildCopyCardModel` accepts an
   optional `bullet` input, orders rows file → templates → diagnostic → task →
   **bullet** → chip, and exposes `model.bullet = { state, title }`.
   - `101` is at 981 lines. If the additions would push it past 1000, move
     self-contained helpers (the nested-fence helpers or the Levenshtein hint) into
     `101e` or another fragment instead of compressing code.
3. **Mixin** (`641-plugin-copy-card.js`). In `openCopyCardSnapshot`, resolve the bullet
   from the same `lines` / single selection already gathered, then pass it to
   `buildCopyCardModel`. `copyCardRow` needs no change: the row carries its value and
   the existing Notice prints `Copied [[…]]`.
4. **Modal** (`103-copy-card-modal.js`). Render the `BULLET` divider before the first
   `group === "bullet"` row, with the clean title and the full text as its `title`
   attribute. The footer already reads `↵ copy bullet link` from the label; the aria
   label reads `Bullet link: [[…]]`.
5. **Exports** (`717-copy-card-exports.js`). Export the new functions for tests.
6. **Tests.**
   - `scripts/test-navigation-copy-card-model.cjs`:
     - a bank row (`- [ ] $… ^bank-…`, no `#task`) gives a ready link, as in the video;
     - a notebook note with an ID;
     - a note under a task with an ID gives both groups, in order;
     - a duplicate ID gives a dimmed row with the count;
     - a no-ID note bullet (outside a task, under a task, inside a drawer, under a req)
       gives `no-id`;
     - no group for: no-ID Depends-On / BLOCKS / LINKS / LINKED FROM / log header / log
       row / drawer header / wire / requirement checkbox, the `#task` line, a Task Link
       bullet, frontmatter, a fence, or a multi-line selection;
     - the `[[path#^id]]` form for an ambiguous basename and for `done/`;
     - display-text cleaning;
     - `key b is Bullet link's`;
     - with no bullet, `b` is consumed and never copies.
   - `scripts/test-navigation-copy-card-view.cjs`: the divider label and title, row
     order with TASK + BULLET + CHIP together, a dimmed `no-id` row with the nudge +
     announce on `B`, and the footer label.
   - `scripts/test-navigation-copy-card-task-scope-performance.cjs` (or a sibling):
     bullet resolution on the existing 400-line task note stays within the file's 50 ms
     CPU budget.
   - Real Obsidian: extend `scripts/obsidian-copy-card-e2e-lib.cjs` and
     `scripts/obsidian-copy-card-e2e.cjs` with a bank-style row, an ID'd note bullet
     under a task, and a no-ID note bullet. Drive `Cmd+Y`, `B`, read the clipboard, and
     capture a screenshot of the card with the BULLET group. Run
     `xvfb-run -a node scripts/obsidian-copy-card-e2e.cjs --out <tmp dir>` and **look at
     the screenshots**: the divider, alignment, and ellipsis must match the TASK group
     in light and dark if the harness supports both.
7. **Docs.**
   - `docs/copy-card.md`:
     - the intro;
     - a Keys-table row for `B` · Bullet link (BULLET group), with an example such as
       `[[2026-12#^bank-8b06d52a]]` on a bank row;
     - the reserved-key sentence `P F N L I K B C`;
     - the row-order sentence;
     - a new "Which bullet" section with the state table and the note-bullet rule;
     - the collision list gains `key b is Bullet link's`.
   - `docs/bob-navigation-hotkeys.md`: lines 6, 32, and 752 read "path, link, block ID,
     or template" and must mention bullet links.
   - Run `npm run docs:check`.
8. **Gate and deploy.** Run `npm ci` (if needed), `npm run build`, `npm test` (includes
   `build:check`), and `npm run docs:check`, then `bob plugins sync` (follow `AGENTS.md`
   if sync refuses; never `-F` on your own).

### Phase 2 — `block-id-naming-api`: `block-id-prompt` `api.blockIdNaming` v1

Size: small. No dependencies (runs in parallel with phase 1).

This is a reusable, promise-returning way for other plugins to ask the user to name a
line's block ID through the existing Block ID prompt (`Ctrl+6`'s modal, title "Block
ID", same suggestion pre-fill and validation, same write and undo).
`^fix-id-auto-ctrl-shift-b` will likely want it too. Work in
`plugins/block-id-prompt/src/` (committed source build).

1. **Contract**: `app.plugins.plugins["block-id-prompt"].api.blockIdNaming`, frozen,
   `version: 1`, one method `nameLine({ editor, file, line, expectedText })`. It returns
   a Promise that **never rejects** and resolves exactly once:
   - `{ state: "named", id }` after the write landed (`submitBlockId` accepted);
   - `{ state: "cancelled" }` when the prompt closes without a write (Esc, Cancel, or a
     failed submit followed by close);
   - `{ state: "refused", reason }` with a short, human reason, without opening a
     prompt, when any of these holds:
     - a prompt is already open (`promptOpen`);
     - no Markdown file or editor;
     - the line is out of range;
     - the line's current text `!== expectedText` (`the bullet changed`);
     - the line is in a fence or frontmatter;
     - the line is not a list item;
     - the line already ends in `^id` (`already named ^id`).
2. **Source.** Build the same `direct-add` source that `discoverSelectedBlockIdSource`
   builds for a single-line list block (append mode, `insertionCh` after trimming
   trailing whitespace), but for the **given line**, independent of the current
   selection. List items are single-line blocks (`findContentBlockRange`), so the ID
   must land on that line even when it has nested children. Open `BlockIdPromptModal`
   directly. Bypass the `lastPromptKey` dedupe, but set and clear `promptOpen` exactly
   as `openBlockIdPrompt` and `onClose` do.
3. **Settle hook.** Give the modal an optional settle callback (e.g.
   `source.onSettled`). Call it with `named` + the final ID after an accepted submit and
   with `cancelled` from `onClose` when not completed. Guard it so it fires once; the
   existing `cancelBlockIdPrompt` behavior is unchanged. Existing `Ctrl+6`, marker,
   `((`, and Pomodoro flows must behave byte-identically. They pass no callback.
4. Register the namespace in `100-plugin-lifecycle.js` beside `pomodoroLinkPicker`,
   `taskLinks`, and `snoozePlanning`, in a new fragment (for example
   `133-plugin-block-id-naming-api.js`, placed in `fragments.json` after `132a`). Export
   the factory in `170-exports.js`.
5. **Tests**: a new `scripts/test-block-id-prompt-naming-api.cjs`, added to the
   `test:unit` list in `package.json`. It covers:
   - `named` with the ID appended to the bullet's own line when it has children;
   - pre-fill matches what `Ctrl+6` suggests for the same note bullet (ignoring
     `[created::]`);
   - `cancelled` on close;
   - each `refused` reason;
   - exactly-once settlement on a double submit / close race;
   - `promptOpen` is false after every outcome;
   - existing `Ctrl+6` tests stay green.
6. **Docs.**
   - `docs/develop/plugin-apis.md` gains a `block-id-prompt.api.blockIdNaming` v1
     section (contract, outcomes, feature-detect with
     `Number(api?.blockIdNaming?.version) >= 1`).
   - `docs/block-id-prompt.md` gets one paragraph.
   - The manifest description gets one sentence.
   - Run `npm run docs:check`.
7. **Gate and deploy** as in phase 1 (`npm run build`, `npm test`, `npm run docs:check`,
   `bob plugins sync`).

### Phase 3 — `bullet-name-and-copy`: `B` names a bare note bullet, then copies

Size: small. Depends on `bullet-link-row` and `block-id-naming-api`.

This upgrades the phase 1 `no-id` row when `api.blockIdNaming` v1 is available.
Feature-detect it at card open the way `getCopyCardCopyChipsApi` detects `bob-chips`.
Without it, the row stays the phase 1 dimmed `none yet · Ctrl+6 names one` row.

1. **Row.** The `no-id` bullet row becomes actionable: highlightable by `↑↓`, and
   triggered by `B`, `↵`, click, or `Cmd+Y` twice. Model it explicitly, for example
   `action: "name-then-copy"` with `value: null`, rather than overloading `ready`.
   `isCopyableCopyCardRow` / `stepCopyCardHighlight` / `resolveCopyCardCopyAction` treat
   it as reachable, and the key resolver returns a distinct `{ type: "name", rowId }`.
   - **Value cell:** `[[note#^…]]` in the normal monospace, with the `^…` segment in
     `--text-faint`, plus a caption line in the faint interface italic used by
     `.bob-copy-card-reason`, reading `names a block ID first`. Use a neutral style, not
     the collision warning color. Add a small class, e.g. `.bob-copy-card-pending`, in
     `styles.css`.
   - **Footer:** `↵ name & copy bullet link`.
   - **Aria label:** `Bullet link: names a block ID first, then copies`.
   - The preview never guesses the suggested ID, so the card never shows a link the
     clipboard might not get.
2. **Flow** (mixin + modal):
   1. On `name`, settle and close the card first; two stacked modals would fight for
      focus.
   2. Call `api.blockIdNaming.nameLine({ editor, file, line, expectedText })` with the
      line text captured at open.
   3. On `named`, build the link with the same
      `copyCardLinkNote(relative, id, markdownPaths)` and write the clipboard through
      `copyCardRow`'s path. Show one Notice: `Named ^id · copied [[note#^id]]`,
      middle-truncated like `formatCopiedNotice`.
   4. On `cancelled`, do nothing (no Notice; clipboard untouched).
   5. On `refused`, or a clipboard failure after the name landed, show a Notice with the
      reason. If the ID was written but the copy failed, say so:
      `Named ^id · couldn't copy: <reason>`.
   6. Guard against a second `Cmd+Y` while naming is in flight with the existing
      `copyCardOpenToken`.
3. **Tests.**
   - Model/view: the actionable row with the API present and the dimmed fallback without
     it (and with `version < 1`). Key and `↵` dispatch `name`. Footer and aria copy.
   - Mixin: `named` copies the right link and Notice; `cancelled` is silent; `refused`
     shows a notice; a clipboard failure after `named` is reported. Use a fake API.
   - Real Obsidian: install `block-id-prompt` in the copy-card e2e vault. Then `Cmd+Y`,
     `B` on a no-ID note bullet: the Block ID prompt appears pre-filled, `↵` writes
     `^id` on that line (children untouched), and the clipboard holds
     `[[Copy card e2e#^id]]`. Also check Esc cancels with no write. Screenshot the
     actionable row and inspect it.
4. **Docs.** `docs/copy-card.md` explains name-and-copy and amends "copying never writes
   the vault" to "copying never writes the vault; only a name you save in the Block ID
   prompt does". Update the `docs/bob-navigation-hotkeys.md` description sentence. Run
   `npm run docs:check`.
5. **Gate and deploy** (`npm run build`, `npm test`, `npm run docs:check`,
   `bob plugins sync`).

## Governing decisions

- [[decisions:task-block-anatomy]]: the note-bullet predicate that gates naming is the
  anatomy's "note" role, read through nav's byte-copied Rust twin. It stays
  conservative: never offer to write a managed line, log row, wire, drawer header, or
  req.
- [[decisions:q-and-ctrl-bracket-mirror-esc]]: the card keeps `Esc`, `q`, and `Ctrl+[`
  as closers. `b` is a row key, not a closer, so nothing changes there.
- [[decisions:notebook-routes-write-notes]]: notebook bodies are note bullets, so their
  `^id` notes are first-class `B` targets.

## Out of scope

- Following a block link on the cursor line to a non-task bullet in another note (a
  "LINKED BULLET" group).
- A template variable for the bullet's ID, or a bare "bullet block ID" row. Bryan can
  ask for these once `B` is in use.
- A palette command for the bullet link (the card is the surface; `yank-block-id` stays
  task-only).
- Paragraph or heading links; the feature is about bullets.
- Changing `^fix-id-auto-ctrl-shift-b` behavior (phase 2's API is built to be reusable
  for it).
- Closing `^option-copy-note` in the vault; that is Bryan's gesture.
