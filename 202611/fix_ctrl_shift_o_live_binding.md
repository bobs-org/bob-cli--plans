---
tier: tale
title: Route the live Ctrl+Shift+O binding through the note planner
goal:
  Ctrl+Shift+O on a task opens a note below its link lines, or in Notes when it has
  reqs.
size: small
decisions:
  vault_binding:
    ask: Should the fix also move the vault's Ctrl+Shift+O hotkey to open-task-note?
    choices:
      keep:
        Vault hotkeys.json untouched; the plugin alias alone fixes every host on its
        next sync
      rebind:
        Vault binds open-task-note and empties the legacy entry; the edit syncs to every
        host
    default: keep
    why: The alias fixes it on its own, with no vault config edit.
    answer: keep
proposed_by: bbugyi200.athena.1hv.1
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-11-29 10:55:28
status: wip
---

# Fix `Ctrl+Shift+O` again: route the live vault binding through the note planner

Bob task: `^fix-ctrl-shift-o-again` in the vault's `bob.md` (it supersedes the cancelled
`^fix-ctrl-shift-o`). Spec from the task: `Ctrl+Shift+O` on a task must open a new
bullet **under** the task's link bullets (never above them), or inside a `Notes` drawer
when the task has reqs.

Governing decisions: `decisions:task-reqs-are-met-with-their-task` (a req-owning task
keeps its notes in a Notes drawer, born with the first note) and
`decisions:drawers-keep-their-names` (the drawer is written as `**Notes**`). Neither
changes here. The planner already follows both. This plan only makes the live key run
that planner.

## Root cause (verified)

The planner is correct. The live key never reaches it.

- Two earlier fixes (`7e1ab27a` "open notes at task note homes" and `d3e748a6` "open
  reqs with o and notes with Ctrl+Shift+O") changed only the pure planner
  (`planOpenNoteKey` in `plugins/task-status-cycler/src/199d-open-note-key-plan.js`) and
  the new `open-task-note` command, whose default hotkey is Ctrl+Shift+O.
- The vault's `.obsidian/hotkeys.json`, synced to every host, binds Ctrl+Shift+O to the
  **legacy** command `task-status-cycler:open-child-bullet-line-below`. That command
  (`handleOpenChildBulletLineCommand` → `handleVimOpenChildBulletLineBelow` in
  `src/140-plugin-vim.js`) inserts `getChildBulletOpenLinePrefix` directly under the
  cursor line and enters insert mode. Obsidian's hotkey dispatch runs it first. The
  plugin's capture-phase fallback (`handleChildBulletPhysicalKeydown`) then sees insert
  mode and bails.
- Evidence:
  - Screencast `vid/20261129_094745.mp4` (keys `⌃⇧O ⌃[ dd`) shows the new bullet
    directly under `Fix bank note completion!`, above its `🪢 LINKED FROM` line.
  - At recording time the Mac's bob-plugins checkout was at `32ad9141`, which already
    contains `d3e748a6`.
  - Running `planOpenNoteKey` on the vault's `bob.md` from that minute (vault commit
    `30bcad0ce`, task at line 158) gives the correct slot: after the image embed, before
    `🛠️ **WORK LOG**`.
  - Real Obsidian repro: `scripts/obsidian-task-reqs-e2e.cjs` case "vim Ctrl+Shift+O on
    a screencast block files inside Notes", run with HOTKEYS mutated to add
    `"task-status-cycler:open-child-bullet-line-below": [Ctrl+Shift+O]` (and
    `switcher:open` removed from that chord), **fails**. It yields
    `- [ ] #task Snoozed tasks…\n\t- \n\t- 🧱 **BLOCKS:**…` with the caret at [1,3]. The
    same build passes with the fixture's stock HOTKEYS.
  - The e2e fixture never mirrored the live binding, so both earlier fixes passed CI
    without ever reaching Bryan.
- A scan of plugin default hotkeys against the live `hotkeys.json` found this to be the
  only default chord shadowed by a different command id.

## Changes (all in the `bob-plugins` linked repo; open it with `/sase_repo`)

`bob-plugins` is a linked repo. Read its `AGENTS.md` first. `task-status-cycler` uses
the committed source build: edit `src/` fragments, run `npm run build`, and never
hand-edit `main.js`. Keep every hand-edited fragment at 1000 lines or fewer. No bob-cli
files change. bob-cli's `docs/reference/plugins/` is generated from bob-plugins and
untracked.

### 1. Make the legacy command id an alias of the note planner

- `plugins/task-status-cycler/src/110-plugin-lifecycle.js`: the
  `open-child-bullet-line-below` command keeps its **id** so the vault binding keeps
  working on every host. Its `editorCheckCallback` now delegates to
  `this.handleOpenTaskNoteCommand(checking, editor, view)` inside the same
  `runTaskSettleAwareCommand` wrapper, exactly like `open-task-note`. Rename its display
  name so the palette is honest, for example
  `Open note in task (legacy Ctrl+Shift+O id)`. Keep `open-task-note` and its
  Ctrl+Shift+O default hotkey unchanged.
- Remove the now-unused "below" path:
  - `handleVimOpenChildBulletLineBelow` in `src/140-plugin-vim.js`, once nothing calls
    it (grep `src/` and `scripts/` first).
  - The `"below"` branch of `handleOpenChildBulletLineCommand` in
    `src/150-plugin-commands.js`. Narrow it to the `above` command, or inline it.
- Leave `open-child-bullet-line-above` and its behavior unchanged. The vault binds it to
  `[]`.
- Do not change `planOpenNoteKey` / `openLineNoteSlotPlan` placement. It already appends
  after the last loose note (below every managed link line, before drawers and logs) for
  zero-req tasks, and uses or creates `**Notes**` for req owners.
- Effect: whichever Ctrl+Shift+O command Obsidian dispatches (the vault's custom legacy
  binding or `open-task-note`'s default), the same planner runs. The capture-phase
  fallback still bails once insert mode is entered, so there is no double insert. The
  e2e below must prove exactly one inserted line.

> [!decision] vault_binding = rebind Also edit the vault's `.obsidian/hotkeys.json` (in
> the live vault, not bob-plugins). Set `"task-status-cycler:open-task-note"` to
> `[{"modifiers":["Ctrl","Shift"],"key":"O"}]` and
> `"task-status-cycler:open-child-bullet-line-below"` to `[]`. Change nothing else in
> the file, and keep its existing key order and 2-space JSON formatting. Leave the alias
> from step 1 in place so a host that has not synced the vault yet still works. Under
> `keep`, do not touch `hotkeys.json` at all.

### 2. Unit tests: `scripts/test-task-status-cycler-open-line.cjs`

Add tests that drive the **registered command**, not just the planner:

- Capture `addCommand` specs from `plugin.onload()` using the stubbing pattern in
  `scripts/test-task-status-cycler-complete-vectors.cjs`: stub `addCommand` to record
  specs, plus `registerEvent`, `registerChildBulletInputListeners`,
  `registerPomodoroBulletToggleInputListeners`,
  `registerCountedTaskCycleInputListeners`, and a minimal `app`. Then invoke the
  `open-child-bullet-line-below` spec's `editorCheckCallback(false, editor, view)` with
  the existing `wrapEditor` / `MarkdownView` helpers.
- Use the bug's exact shape: a `[/]` headline with
  `\t- 🪢 **LINKED FROM:** [[#^b]] (verified by)`, `\t- ![[img/x.png|400]]`, and
  `\t- 🛠️ **WORK LOG**` with one stamped entry. With the cursor on the headline, the new
  `\t- ` lands after the embed and before WORK LOG, and the caret sits at its end.
- Assert the legacy and `open-task-note` callbacks produce byte-identical documents for
  the bug shape, a req owner without Notes (creates `**Notes**` with the note), and a
  plain bullet outside any task (today's child bullet on the next line).
- Assert `checking === true` returns true on a headline in both Vim normal and insert
  modes. This matches the documented "same planner in Vim normal, insert, and non-Vim".

### 3. Real-Obsidian e2e: `scripts/obsidian-task-reqs-e2e.cjs`

- Mirror the live vault's chord in `HOTKEYS`:
  - `"task-status-cycler:open-child-bullet-line-below": [{ modifiers: ["Ctrl", "Shift"], key: "O" }]`
  - `"task-status-cycler:open-child-bullet-line-above": []`
  - Move `switcher:open` off Ctrl+Shift+O. The live vault never binds it there. Use `[]`
    unless another case needs it; grep first. Update the comment to say why the fixture
    mirrors the live binding.
- Add VIM_CASES:
  - The bug shape from step 2, cursor on the headline in normal mode:
    `["Escape", { key: "O", modifiers: CTRL | SHIFT }]`. Expect the note after the
    embed, before WORK LOG, exactly one inserted line, caret at its end.
  - A req owner without Notes. Expect `\t- **Notes**` plus `\t\t- ` after the reqs and
    before logs.
  - The bug shape with Ctrl+Shift+O pressed from insert mode. Expect the same single
    insert.
- Extend `selfTest()` to assert that the HOTKEYS mirror holds: the legacy id is bound to
  Ctrl+Shift+O, and no other command shares that chord. This stops the fixture from
  drifting again.
- Before the fix, the new normal-mode case must fail against the unfixed build with the
  live-mirrored HOTKEYS. After the fix, every `--only vim` case passes, including the
  existing "screencast block files inside Notes" and "empty note prunes on Escape".
- If the e2e shows a double insert in any mode, add a same-keydown guard so the capture
  fallback skips when a command already applied the note. Do not weaken the assertions.

### 4. Docs, version, build

- Bump `plugins/task-status-cycler/manifest.json` from `1.65.0` to `1.65.1`. The
  manifest description needs no change.
- `docs/task-status-cycler.md` → "Ctrl+Shift+O notes": add one sentence saying the
  legacy `open-child-bullet-line-below` id runs the same planner, so existing vault
  bindings of Ctrl+Shift+O land at the note home. Regenerate the command table with
  `npm run docs:gen`; it is generated from `addCommand` names.
- If `docs/develop/validation.md` describes the task-reqs e2e hotkey fixture, add that
  it mirrors the live Ctrl+Shift+O binding.
- Run `npm run build`.

## Validation (all in bob-plugins)

1. `npm run build:check`, then `npm test`. Equivalently, `npm run test:unit` plus
   `npm run test:perf`, and fix anything this change breaks.
2. `npm run docs:check`.
3. `node scripts/obsidian-task-reqs-e2e.cjs --self-test`, then
   `node scripts/obsidian-task-reqs-e2e.cjs --only vim`. This runs a real Obsidian under
   xvfb on athena and takes a few minutes; give it a generous timeout. Record the
   pass/fail report.
4. Deploy with `bob plugins sync` on athena, as bob-plugins `AGENTS.md` requires. If it
   refuses an overwrite, follow the AGENTS.md procedure; never pass `-F` on your own. Do
   **not** run `ssh mac 'bob plugins sync'`: on macOS it quits and relaunches Obsidian
   while Bryan may be using it. The Mac picks the fix up on its next sync. Say so in the
   final report.

## Acceptance

- In the live vault, Ctrl+Shift+O on a headline such as `^fix-bank-note-cmpl` (LINKED
  FROM + image + WORK LOG) inserts one empty note after the image and before WORK LOG,
  in insert mode. Esc on the empty note prunes it.
- On a req owner, the note goes into the task's `**Notes**` drawer, creating it if
  missing.
- Behavior outside task blocks is unchanged.
- The e2e fixture now uses the live vault's chord binding, and its self-test fails if
  the two drift apart.

## Out of scope

- Planner placement changes. Loose-note append order stays as `d3e748a6` defined it.
- The `o` cursor-jump bug (`^fix-o-keymap`) and other open FIX tasks.
- Marking the bob task done. Bryan closes it.
