---
tier: tale
title: Remove the Obsidian ! transclusion keymap
goal:
  Vim normal-mode ! and N! in Obsidian no longer toggle line transclusions, and the docs
  stop promising they do.
size: medium
decisions:
  command:
    ask:
      Should the whole transclusion toggle be retired, including its "Toggle line
      transclusions" palette command?
    choices:
      keep: Only ! and N! go away; the palette command still toggles one line's embeds
      retire:
        Also delete the command, its helpers, and tests; Bob never toggles embed markers
        again
    default: keep
    why:
      The request names the keymap; the palette command has no hotkey and costs nothing
    answer: retire
proposed_by: bbugyi200.athena.1lh
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-09 09:50:45
status: wip
---

# Plan: Remove the Obsidian `!` keymap (line transclusion toggle)

## Goal

In an Obsidian Markdown editor, Vim normal-mode `!` (and counted `N!`) should no longer
do anything Bob-specific. Today two layers both own the key, and both must go:

1. **Vault vimrc** (`~/bob/obsidian_vimrc.md`, read by obsidian-vimrc-support):
   - `exmap bob_toggle_transclusions obcommand bob-navigation-hotkeys:toggle-line-transclusions`
   - `nnoremap ! :bob_toggle_transclusions<CR>`
2. **bob-navigation-hotkeys physical listener**: a capture-phase `window`/`document`
   keydown handler in `src/610-plugin-jumps-and-counted-keys.js`. It claims bare `!` and
   counted `N!` in Vim normal mode whenever the cursor line has a toggle target, calls
   `stopImmediatePropagation`, and runs the toggle directly. So the vimrc map alone only
   fires on lines without targets.

After this change `!` in normal mode reaches CodeMirror Vim unmapped. Stock CodeMirror
Vim has no normal-mode `!` action, so the key does nothing; confirm this during
verification.

## Governing decisions

- `decisions:task-deps-are-depends-on-links` already rejected `!` as the dependency
  gesture ("the transclusion toggle stays a pure toggle; dependency edits go through
  Ctrl+Shift+P"). Removing the key leaves dependency editing unchanged and does not
  reopen that decision. Decision records are immutable, so its historical `!` wording
  stays as written.
- `decisions:task-status-is-derived` mentions an older `!` behaviour only as history, so
  it is untouched too.
- No new decision record is written. No source records why the key is being removed, and
  the decisions web asks Bryan rather than inferring a reason.

## Repositories

- **bob-plugins** (linked repo; open it with `/sase_repo` and follow its `AGENTS.md`):
  plugin source, tests, plugin docs, deploy.
- **Bob vault** (`~/bob/`): the vimrc note only. It is a vault file synced by
  `bob vault-sync`, not a plugin file, so editing it in place is correct.
- **bob-cli** (this repo): behaviour-contract docs that still name `!`.

## Steps

### 1. Vault vimrc

In `~/bob/obsidian_vimrc.md`, delete exactly the two lines quoted in the Goal
(`exmap bob_toggle_transclusions …` and `nnoremap ! :bob_toggle_transclusions<CR>`).
Leave every other mapping and comment byte-for-byte unchanged. Then run `bob vault-sync`
once, so the edit is committed and reaches apollo and the Mac. If sync reports a
conflict, stop and report it; do not hand-resolve.

The exmap goes in both decision branches. With `keep`, the command stays reachable from
the palette and from Bob Command Mode (`:`), so no ex alias is needed.

### 2. bob-navigation-hotkeys: remove the key path (both branches)

Edit `src/` fragments only, then `npm run build`; never hand-edit `main.js`.

- `src/610-plugin-jumps-and-counted-keys.js`: delete
  `registerCountedTransclusionToggleInputListeners`,
  `handleCountedTransclusionTogglePhysicalKeydown`, and
  `isCountedTransclusionToggleKeydown`.
- `src/490-plugin-lifecycle.js`: delete the
  `this.registerCountedTransclusionToggleInputListeners();` setup call.
- `src/181a-nav-task-settle.js`: delete the
  `"handleCountedTransclusionTogglePhysicalKeydown"` entry from
  `NAV_TASK_SETTLE_FLUSH_ROUTES.physical`. The list is an inventory only, and nothing
  wraps methods by name from it.
- The counted range toggle only ever served `N!`, so delete it:
  - `toggleCountedLineTransclusions` in
    `src/500-plugin-transclusion-and-link-picker.js`.
  - `toggleLineRangeTransclusions` and `getTransclusionToggleChanges` in
    `src/180-editor-transactions.js`.
  - Their entries in `src/700-exports.js`.
- Do **not** touch `parseTransclusionToggleTargetAt`, `parseTransclusionWikiLinkAt`,
  `parseTransclusionMarkdownLinkAt`, `findNonWikiBracketGroupEnd`, or
  `hasMarkdownDestination`. Image Zoom (`Z`, `src/679-plugin-image-zoom.js`) uses them
  to find references.

> [!decision] command = keep Keep the `toggle-line-transclusions` command (no default
> hotkey) and the single-line path it uses: `toggleCurrentLineTransclusions`,
> `applyDependencyAwareTransclusionChanges`, `toggleLineTransclusions`,
> `findTransclusionToggleTargets`, `applyTransclusionChanges`,
> `adjustCursorChForTransclusionChanges`, `normalizeTransclusionCommitCursorOptions`,
> and `getTransclusionCommitFinalCursor`. Its refusals on Depends-On, BLOCKS, MOVED, and
> relation lines stay exactly as they are. Reword the comments that name the key so they
> name the command instead: the header comment of
> `applyDependencyAwareTransclusionChanges`, the `findTransclusionToggleTargets` comment
> ("`!` is refused there"), and the `N!` comment that goes away with
> `toggleCountedLineTransclusions`.

> [!decision] command = retire Also delete:
>
> - The `toggle-line-transclusions` `addCommand` block in `src/490-plugin-lifecycle.js`.
> - `toggleCurrentLineTransclusions` and `applyDependencyAwareTransclusionChanges` in
>   `src/500-plugin-transclusion-and-link-picker.js`. Rename the mixin/file only if the
>   build manifest makes that trivial; otherwise leave the names.
> - `findTransclusionToggleTargets`, `toggleLineTransclusions`,
>   `applyTransclusionChanges`, and `adjustCursorChForTransclusionChanges` in
>   `src/180-editor-transactions.js`.
> - `normalizeTransclusionCommitCursorOptions` and `getTransclusionCommitFinalCursor` in
>   `src/170-open-task-jump.js`.
> - Every matching `src/700-exports.js` entry.
>
> Before deleting each helper, grep all of `plugins/*/src` and `scripts/` to confirm it
> has no other caller. Keep the parsers listed above for Image Zoom.

### 3. bob-plugins tests

Both branches:

- `scripts/test-navigation-hotkeys-task-move.cjs`: delete the test "physical
  transclusion toggle owns bare and counted Vim normal input".
- `scripts/test-navigation-task-settle-commands.cjs`: change `routes.physical.length`
  from 8 to 7.
- Remove the now-dead
  `plugin.registerCountedTransclusionToggleInputListeners = () => {};` stubs. Find them
  with `grep -rln registerCountedTransclusionToggleInputListeners scripts`: 15 files,
  four of which (bracket-mode-indicator, bracket-repeat, freshness, parent-change) have
  two stubs each.
- Delete the counted-path tests:
  - `test-navigation-hotkeys-dependency-mirror.cjs`: "counted N! refuses Depends-On
    lines…" and "counted N! on only a Depends-On line…".
  - `test-navigation-hotkeys-runtime-schedule.cjs`: "counted runtime transclusion toggle
    preserves viewport and caret".
  - `test-navigation-hotkeys-dependencies.cjs`: "counted transclusion toggle evaluates
    each line independently", plus the `toggleCountedLineTransclusions` assertion inside
    the BLOCKS refusal test.
  - `test-navigation-hotkeys-schedule-writes.cjs`: in "retired dependency bullets are
    excluded from single and counted toggles", drop the `toggleLineRangeTransclusions`
    half (keep the single-line half under `keep`) and rename the test to match.

> [!decision] command = retire Also delete every remaining test of the deleted helpers:
>
> - The single-toggle tests in `test-navigation-hotkeys-runtime-schedule.cjs` ("single
>   runtime transclusion toggle…", "same-file runtime toggle…", "pure toggle leaves a
>   cursor…").
> - The transclusion-toggle tests in `test-navigation-hotkeys-dependencies.cjs` (roughly
>   lines 347–585: cross-file toggle, write failure, line-local fallback, line-count
>   invariant, pure toggle refusal, Depends-On refusal, BLOCKS refusal, task child
>   links).
> - The `findTransclusionToggleTargets` assertions in
>   `test-navigation-blocks-guards.cjs` (MC5), `test-navigation-relation-lines.cjs` (MC5
>   relation embeds), `test-dependent-moves-vectors.cjs`, and
>   `test-navigation-hotkeys-schedule-writes.cjs`.
>
> Where removing an assertion leaves a test that still checks something else (for
> example MC7 or MC16), keep the test and trim its title.

### 4. Version, docs, build, deploy (bob-plugins)

- Bump `plugins/bob-navigation-hotkeys/manifest.json` with a minor version bump (2.113.x
  → 2.114.0), since a user-facing gesture is removed.
- `npm run build`, then `npm run docs:gen`. This regenerates the `docs/index.md` version
  row and, under `retire`, drops the "Toggle line transclusions" row from
  `docs/bob-navigation-hotkeys.md`.
- Gates: `npm test`, `npm run validate`, `npm run docs:check`. All must pass.
- Commit, for example `feat(nav)!: retire the ! transclusion keymap`, then run
  `bob plugins sync` as the repo's `AGENTS.md` requires. If sync refuses an overwrite,
  follow that `AGENTS.md` procedure; never pass `-F` on your own.

### 5. bob-cli contract docs

These rows and sentences name the Obsidian `!` / `N!` gesture.

- `docs/task-dependencies.md`:
  - §8 "Other gestures": the `` `!` / `N!` `` row.
  - The paragraph after the §8 table: "refused `!` / Ctrl+Shift+Enter".
  - The §11.8 MC (managed child lines) vector table: rows MC5, MC13, and MC25.
  - The §14.8 Gestures table: the `` `!` / `N!`, Ctrl+Shift+Enter `` row.
  - The §14.17 Moved lines table: the `` `!` / `N!`, Ctrl+Shift+Enter `` row.
- `docs/task-relations.md`:
  - The §9 "Gestures on relation lines" row `` `!` / `N!`, Ctrl+Shift+Enter ``.
  - The MD5 "The MOVED record" bullet: "`!` or Ctrl+Shift+Enter on it is refused".
  - The MD6 "Indication" copy table row: "`!` / Ctrl+Shift+Enter on a MOVED line".

> [!decision] command = keep Replace `!` / `N!` with "the Toggle line transclusions
> command". The §8 row becomes that command; the refusal notices are unchanged.

> [!decision] command = retire Drop `!` / `N!` from those cells, leaving
> Ctrl+Shift+Enter where it shares the cell, and delete the §8 row outright.

Do **not** touch any other `!` in these docs:

- Capture grammar: `bob capture` / Mac Capture `!` closes, `x!`, `!note:id`, and the
  capture `!` toggle in `docs/capture.md`.
- `!`-embedded link syntax (task-dependencies §1/§2 grammar).
- `docs/develop/decisions.md`, which is generated from the immutable decision records.

`docs/reference/plugins/` is mounted from bob-plugins, so do not edit it here. Run
`just docs-check`. Do not edit `Cargo.toml` or `CHANGELOG.md`; this is a docs-only
commit (`docs(dependencies): …`).

## Verification

- `grep -rn "bob_toggle_transclusions\|nnoremap !" ~/bob/obsidian_vimrc.md` returns
  nothing, and `bob vault-sync status --json` shows the last run succeeded.
- In bob-plugins,
  `grep -rn "CountedTransclusionToggle\|toggleCountedLineTransclusions\|toggleLineRangeTransclusions" plugins/*/src scripts`
  returns nothing. Under `retire`, grepping for `toggle-line-transclusions` and
  `toggleCurrentLineTransclusions` returns nothing too.
- `npm test`, `npm run validate`, `npm run docs:check`, and bob-cli's `just docs-check`
  all pass, and `bob plugins sync` reports the new nav version as synced.
- Manual check for Bryan after reloading Obsidian (vimrc-support reads the vimrc at
  plugin load): on a line like `- [[note#^id]]`, normal-mode `!` and `2!` leave the text
  unchanged and show no notice. Under `keep`, the palette command "Toggle line
  transclusions" still embeds or unembeds that line in one undo. `Z` (Image Zoom) still
  opens an image on a `![[pic.png]]` line.

## Out of scope

- Ctrl+Shift+Enter, and every other gesture that shares the refused-on-managed-line
  notices.
- The Album Schema Card's in-card `!` (required) key, and the window-keys pinned-tab `!`
  glyph.
- Rebinding `!` to anything else.
