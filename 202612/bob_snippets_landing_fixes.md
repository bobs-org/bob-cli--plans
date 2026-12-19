---
tier: tale
title: Fix bob-snippets landing defects and close epic bob-cli-114
goal:
  Fix the Snippet Picker Scope keydown/close-key/scrolling bugs, Settings refresh,
  real-Obsidian E2E gaps, API doc drift, and generated decisions.md drift, then deploy
  and close epic bob-cli-114.
size: medium
proposed_by: bbugyi200.athena.bob-cli-114.land
proposed_with: agy/gemini-4-neon-xhigh
bead: bob-cli-114
status: done
---

- **PARENT:**
  [202612/bob_snippets_obsidian.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/bob_snippets_obsidian.md)
- **BEAD:**
  [bob-cli-114](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-114/README.md)
- **AGENTS:**
  - [bbugyi200.athena.bob-cli-114.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-114.land.md)
- **COMMITS:**
  - [89167da](https://github.com/bobs-org/bob-plugins/commit/89167da4fa8884ddab2fb6d22ba1f5a141fa64b0)
    — fix(bob-snippets): restore picker typing, full navigation and live settings
    updates

# Plan: Fix `bob-snippets` landing defects and close epic `bob-cli-114`

## Context & Verified Findings

Land verification of epic `bob-cli-114` (`plan:202612/bob_snippets_obsidian.md`)
confirmed that all five phases (`bob-cli-114.1`–`bob-cli-114.5`) closed, `chezmoi`
commit `3e3ceda9` landed and was applied via `chezmoi update -a --force`, and the CM6
`Prec.high` expansion/tabstop/Vim two-stage `Esc`/Undo engine works in real Obsidian.

However, source review and a live headless-Obsidian CDP probe uncovered five remaining
epic defects that must be fixed before `bob-cli-114` can close:

1. **Snippet Picker search input is untypable in real Obsidian, plus
   `decisions:q-and-ctrl-bracket-mirror-esc` and scrolling gaps (`bob-plugins`):**
   - `plugins/bob-snippets/src/080-picker-modal.js` registers
     `this.scope.register(null, null, (event) => { this.handleScopeKey(event); return false; })`.
     Returning `false` unconditionally tells Obsidian's `Keymap` to `preventDefault()`
     every keydown event, so typing real keys (`f`, `e`, `q`, `Backspace`) into
     `.bob-snippets-picker-search` produces an empty string `""` in live Obsidian. The
     Phase 4 E2E missed this because it mutated `input.value = "Fe"` directly via
     `client.evaluate()` instead of dispatching keyboard events.
   - `snippetsPickerIsTextControl(event.target)` does not check
     `panelEl.contains(target)`, so when focus is in the CM6 editor behind the modal
     (`[contenteditable="true"]`), pressing `q` fails to close the modal (violating
     `decisions:q-and-ctrl-bracket-mirror-esc`).
   - `snippetsPickerIsCtrlBracket(event)` does not enforce Ctrl-alone
     (`!event.altKey && !event.metaKey && !event.shiftKey`) or
     `event.code === "BracketLeft"`, and `snippetsPickerClassifyKey` matches `q`/`Q`
     even with modifier keys held and does not ignore IME composition
     (`event.isComposing || event.keyCode === 229`).
   - `SnippetsPickerModal` attaches keydown handlers to `this.scope`,
     `this.searchInput`, and `wrap` without deduplicating the same `KeyboardEvent`,
     risking double-dispatch on navigation/insert keys.
   - `SnippetsPickerModal.moveSelection()` wraps modulo
     `Math.min(SNIPPETS_PICKER_VISIBLE_ROWS, this.rows.length)` (5), making row 6+
     unreachable by `ArrowDown`/`Ctrl+N` when more than 5 snippets match.
   - `SnippetsPickerModal.onClose()` does not restore editor focus when dismissed via
     `Esc`, `Ctrl+[`, or `q`.
2. **Settings refresh, `Ctrl+G` pending-Vim guard, and store hardening
   (`bob-plugins`):**
   - `BobSnippetsPlugin.updateSnippetSettings()`
     (`plugins/bob-snippets/src/100-plugin.js`) updates `this.store.settings` and calls
     `saveData`, but never calls `this.store.startWatch()` +
     `await this.reloadCatalog()` when `executablePath` or `configPath` changes, and
     never repaints active editor decorations / status pill when `showTabstopHints`
     changes (contradicting `docs/bob-snippets.md` and Phase 3).
   - `SnippetsSettingTab` (`plugins/bob-snippets/src/090-settings.js`) Reload button
     calls `await plugin.reloadCatalog()` without re-rendering (`this.display()`),
     leaving the status banner stale.
   - Interactive catalog reload (`Ctrl+G R` and `Bob Snippets: Reload snippet catalog`)
     does not show a quiet redacted status `Notice` (counts/revision/status only, never
     snippet bodies).
   - `snippetsHandleCtrlGKeydown()` (`100-plugin.js`) does not check
     `snippetsHasPendingVimInput(vimState)` (and `leader.arm(doc)` does not pass
     `vimState` to `snippetsShouldArmCtrlGLeader`).
   - `050-store.js` `pairOnce()` does not reject `!exported.ok` before parsing
     `exported.stdout`.
3. **Real-Obsidian E2E gaps (`bob-plugins/scripts/obsidian-snippets-e2e.cjs`):**
   - Missing real CDP keyboard typing into the Picker search box (which hid bug #1),
     missing `q`-with-editor-focus close check, missing `Shift-Tab` retreat and stop-1
     no-outdent check, missing two-stage Vim `Esc` (Insert `Esc` pause with 1-char
     stepback grace at `outer.start` → Normal `Esc` clear), missing single-step Undo
     (`u` in Vim Normal / `Ctrl+Z` in non-Vim), missing real keydown +
     `vimState === "insert"` check on ranged `${1:default}` in Vim Insert mode, and
     `makeFixture(scratch.dir)` does not pass `findSnipstop()` into `makeFixture`.
4. **Inaccurate `bob-plugins` API documentation (`docs/develop/plugin-apis.md`):**
   - States `bob-snippets:api-changed` fires "on load, on catalog refresh, and on
     unload" (it fires on load and unload; catalog refresh notifies `onChange`
     listeners).
   - States `status` reports `ready` instead of `ok` (`store.status.kind` is `"ok"`,
     `"stale"`, or `"fallback"`).
5. **Stale generated decisions page in `bob-cli` (`docs/develop/decisions.md`):**
   - `bob-cli-114.5` added
     `sase/memory/decisions/obsidian-snippets-use-warm-snipstop-snapshots.md` and
     updated the generated instruction indexes, but did not run
     `uv run --project tools/docs bob-docs gen`. `just docs-check` currently fails at
     `generated drift`: `out of date: docs/develop/decisions.md (run just docs-gen)`.

### Governing Decisions

- `decisions:obsidian-snippets-use-warm-snipstop-snapshots` — Preserve the warm
  strict-validated `--scope obsidian` snapshot, zero keystroke subprocesses, `Prec.high`
  Tab boundary below `bob-ledger-tools`, last-good retention on reload error, and
  built-in `--` fallback.
- `decisions:q-and-ctrl-bracket-mirror-esc` — Snippet Picker modal must close on `Esc`,
  `Ctrl+[` (Ctrl alone, never typing in fields), and bare `q` through `Esc`'s own
  dispatch; `q` types only in text controls inside the modal, while focus outside the
  modal (including the editor behind it) is not a text context so `q` closes and is
  consumed; `q` is never bound to another action.
- `decisions:mac-capture-is-a-thin-client` — Keep all snippet compilation in `snipstop`
  out-of-process; never parse YAML in `bob-snippets`.
- `decisions:capture-keystrokes-have-latency-budgets` — Preserve `O(1)` idle
  `StateField.update` (`null` / `Decoration.none`) and zero vault/process I/O per
  keystroke.
- `decisions:decision-rules-are-read-at-planning-time` — Decisions roster was read prior
  to authoring this plan and all governing decisions are cited above.

### Already Completed by Land Agent

- Follow-up triage for all four `PROPOSED FOLLOW-UP:` child notes is complete and
  recorded on `bob-cli-114`:
  - `bob-cli-114.4` note #1 (nav-groups 8,000-file tree-index 30 ms CPU gate flake) →
    corroborated semantic duplicate `bob-cli-vi` (`+1`).
  - `bob-cli-114.3` note #2, `bob-cli-114.5` note #1, and `bob-cli-114.5` note #2
    (`sase-rustc-wrapper`/`sccache` `SUN_LEN` socket-path error) → filed new ready
    `task(bug)` `bob-cli-116` (`size: large`), linked `related` to `bob-cli-10f` and
    `bob-cli-np`.
- `chezmoi update -a --force` has already been run after `chezmoi` commit `3e3ceda9`
  landed (`chezmoi status` clean; `~/.config/bob/config.yml` includes `- bob-snippets`).
- No `sase/memory/` edits are needed in this tale.

---

## Implementation Steps

### 1. Prepare Repositories & Reference Context

1. Read `sase/memory/docs.md` and `sase/memory/sase_beads.md` via `/sase_memory_read`.
2. Open `bob-plugins` via `/sase_repo`
   (`sase repo open bob-plugins -r "Fix bob-snippets Picker, Settings, E2E, and API docs for bob-cli-114 landing"`)
   and read its `AGENTS.md`. Run `npm ci` inside the opened `bob-plugins` checkout if
   `node_modules/` is absent or stale.
3. Keep every source fragment under `plugins/bob-snippets/src/` at or below **1,000
   lines**. Never hand-edit `plugins/bob-snippets/main.js`; rebuild with
   `npm run build`.

### 2. Fix Snippet Picker Modal, Close-Key Parity, and Scrolling (`bob-plugins`)

Edit `plugins/bob-snippets/src/080-picker-modal.js`:

1. **Fix `Scope` return value and prevent double-dispatch:**
   - Track handled events in a `WeakSet` on the modal instance (matching
     `bob-navigation-hotkeys`'s `handledEvents` pattern) so an event handled by
     `this.scope` is never re-dispatched by `searchInput` or `wrap` `keydown` listeners.
   - Make `handleScopeKey(event)` return a boolean indicating whether the Picker
     consumed the event (`true` when consumed, `false` when `"ignore"` or `"type"`).
   - Register
     `this.scope.register(null, null, (event) => (this.handleScopeKey(event) ? false : true))`
     so Obsidian calls `preventDefault()` **only** when the Picker actually handles the
     key, and lets normal typing (`a`–`z`, `A`–`Z`, `q` inside search input,
     `Backspace`, etc.) reach `.bob-snippets-picker-search` cleanly.
   - Store the scope registration ref and unregister it cleanly in `onClose()`.
2. **Enforce `decisions:q-and-ctrl-bracket-mirror-esc`:**
   - Update `snippetsPickerIsTextControl(el, panelEl)` so if `panelEl` is provided and
     `typeof panelEl.contains === "function"` and `!panelEl.contains(el)`, it returns
     `false` (so focus in the editor behind the modal is never treated as a text
     control, and `q` closes and consumes the event).
   - Update `snippetsPickerIsCtrlBracket(event)` to require Ctrl alone:
     `event.ctrlKey === true && !event.altKey && !event.metaKey && !event.shiftKey && (event.code === "BracketLeft" || event.key === "[" || event.key === "\u001b")`,
     plus keep synthetic `"Ctrl-["` / `"ctrl-["` test compatibility.
   - Update `snippetsPickerClassifyKey(event, isTextControl)` to return `"ignore"` when
     `event.isComposing === true || event.keyCode === 229`, and to match `q` / `Q` only
     when `!event.ctrlKey && !event.metaKey && !event.altKey`.
   - Pass `this.modalEl || this.containerEl || this.contentEl` as `panelEl` from both
     `handleScopeKey` and `handleContentKey`, resolving the candidate element from
     `event.target` (falling back to `ownerDocument.activeElement`).
3. **Sliding 5-row window over all ranked rows:**
   - Keep `SNIPPETS_PICKER_VISIBLE_ROWS = 5` so the modal viewport height never jitters.
   - Store `this.windowStart = 0` on `SnippetsPickerModal`. In `renderRows()`, render
     all ranked rows (`this.rows = ranked.map(...)`) without truncating to 64 or 5 for
     navigation; clamp `this.selectedIndex` to `[0, this.rows.length - 1]`, adjust
     `this.windowStart` so `this.selectedIndex` stays inside
     `[this.windowStart, this.windowStart + SNIPPETS_PICKER_VISIBLE_ROWS - 1]`, render
     `this.rows.slice(this.windowStart, this.windowStart + SNIPPETS_PICKER_VISIBLE_ROWS)`,
     and set `data-snippets-row` to the absolute row index `this.windowStart + i`.
   - In `moveSelection(delta)`, wrap across `this.rows.length` so `ArrowDown`/`ArrowUp`
     and `Ctrl+N`/`Ctrl+P` can reach every snippet in the catalog. Reset `selectedIndex`
     and `windowStart` to `0` on query input.
4. **Restore editor focus on cancel/close:**
   - Track `this.inserted = false` (set `true` on successful insert before
     `this.close()`).
   - In `onClose()`, when `!this.inserted`, restore focus to the originating editor
     (`this.origin?.view?.editor?.cm?.focus?.()` else
     `this.origin?.view?.editor?.focus?.()`).

### 3. Fix Settings Refresh, `Ctrl+G` Guard, and Store Hardening (`bob-plugins`)

1. **`plugins/bob-snippets/src/050-store.js`:**
   - In `pairOnce()`, check `if (!exported.ok)` right after the `ENOENT` check and call
     `retainOrFallback("export-failed")` so a non-zero `snipstop export` exit never
     parses partial stdout.
2. **`plugins/bob-snippets/src/060-cm6-extension.js` & `070-status-pill.js`:**
   - Add a lightweight `refreshSettingsEffect = StateEffect.define()` in
     `060-cm6-extension.js` (keep file `<= 1000` lines): in
     `snippetSessionField.update`, preserve the `O(1)` idle fast path
     (`if (value === null && !sawSessionEffect) return null;`), and when active and
     `refreshSettingsEffect` is seen, return a shallow copy of `value` so
     `EditorView.decorations.from(...)` recomputes immediately when `showTabstopHints`
     toggles. Expose `refreshView(view)` on the returned extension object.
   - Honor `settings.showTabstopHints === false` when updating the status pill (hide
     pill when hints are disabled) so the pill matches its Settings description.
3. **`plugins/bob-snippets/src/100-plugin.js` & `090-settings.js`:**
   - In `BobSnippetsPlugin.updateSnippetSettings(patch)`:
     - Detect whether `executablePath` or `configPath` changed compared to previous
       `this.settings`.
     - After `saveData`, if either path changed, call `this.store.startWatch()` and
       `await this.reloadCatalog()`.
     - If `showTabstopHints` changed, refresh active/open Markdown CM6 views via
       `this.cm6Extension.refreshView(cmView)` and call
       `this.syncStatusPillFromActiveView()`.
   - In `BobSnippetsPlugin.reloadCatalog(options = {})`:
     - When called with `{ notify: true }` (from `Ctrl+G R` and the `reload-catalog`
       palette command), emit a quiet `SnippetsNotice` with
       `snippetsSettingsStatusText(this.snapshot, this.status)` (counts, scope, short
       revision, or `Stale`/`Fallback` only — never snippet bodies).
   - In `SnippetsSettingTab.display()` (`090-settings.js`):
     - Re-render `this.display()` after clicking the **Reload** button completes and
       after `executablePath`/`configPath` changes trigger a reload so the read-only
       health banner updates immediately.
   - In `BobSnippetsPlugin.snippetsHandleCtrlGKeydown(event)` (`100-plugin.js`) and
     `snippetsCreateCtrlGLeader.arm(doc, meta)` (`080-picker-modal.js`):
     - Pass `vimState` into `arm(doc, { vimState })` (and reject when
       `snippetsHasPendingVimInput(vimState)` is true) so `Ctrl+G` never arms during a
       pending Vim operator or count.

### 4. Fix API Docs (`bob-plugins`) & Regenerate Decisions Page (`bob-cli`)

1. In `bob-plugins/docs/develop/plugin-apis.md` (`## Bob Snippets`):
   - Correct the workspace event sentence to state that `bob-snippets:api-changed` fires
     on load and on unload (and that catalog refreshes notify `onChange` listeners).
   - Correct the `status` bullet from `ready` to `ok` (`ok`, `stale` after a failed
     reload, `fallback` when only the built-in `word--` entry is live).
2. In `bob-cli`:
   - Run `uv run --project tools/docs bob-docs gen` to regenerate
     `docs/develop/decisions.md` with
     `decisions:obsidian-snippets-use-warm-snipstop-snapshots`.

### 5. Expand Unit Tests & Real-Obsidian E2E (`bob-plugins`)

1. **`scripts/test-bob-snippets-picker.cjs`:**
   - Assert `SnippetsPickerModal` scope handler returns `true` for normal typing keys
     (`f`, `e`, `q` inside input) and `false` for handled keys (`ArrowDown`, `Enter`,
     `Escape`, `Ctrl+[`, `q` outside text controls).
   - Assert a single `ArrowDown` dispatched through both scope and input listener moves
     selection by 1 (no double-dispatch), and that navigation reaches row 6+ across a
     > 5-entry catalog while rendering at most 5 visible rows.
   - Assert `snippetsPickerIsTextControl(outsideEditable, modalEl)` returns `false` so
     `q` closes when focus is outside the modal; assert `Ctrl+Shift+[`, `Alt+Ctrl+[`,
     `Ctrl+Q`, and IME-composing events are not misclassified as close keys.
   - Assert `onClose()` restores editor focus on dismiss (and does not interfere on
     insert).
   - Assert `Ctrl+G` refuses to arm when `vimState` has a pending operator/count.
2. **`scripts/test-bob-snippets-settings-api.cjs`:**
   - Assert `updateSnippetSettings({ configPath: ... })` and `{ executablePath: ... }`
     restart watching and trigger `store.reload()`.
   - Assert toggling `showTabstopHints` refreshes decorations / hides status pill.
   - Assert `SnippetsSettingTab` Reload button re-renders the status banner and
     interactive reload notice contains no snippet bodies.
3. **`scripts/test-bob-snippets-store.cjs`:**
   - Assert non-zero `snipstop export` exit (`!exported.ok`) retains the last-good
     snapshot as `stale` even if stdout contains parseable JSON.
4. **`scripts/obsidian-snippets-e2e.cjs`:**
   - Pass `findSnipstop()` into `makeFixture(scratch.dir, findSnipstop())`.
   - Add `left0: "$1tail"` plus enough fixture entries (>5 total canonical rows) to
     verify 5-row sliding navigation.
   - Replace the `input.value = "Fe"` hack with real CDP keydown typing (`press`) into
     `.bob-snippets-picker-search`, asserting:
     - Typing `q` inside the search input appends `"q"` without closing the Picker, then
       clearing and typing `"Fe"` sets `.value === "Fe"` and flips the top row to `Fe`.
     - `ArrowDown` moves selection by exactly 1 row (no double-fire) and scrolls past
       row 5 when unfiltered.
     - Focusing the CM6 editor behind the modal (`editor.focus()`) and pressing `q`
       closes the Picker.
     - Dismissing with `Esc`, `Ctrl+[`, and non-input `q` restores focus to the editor.
   - Add real-Obsidian assertions in both `source` and `live` × `vim-off` and `vim-on`:
     - `nest<Tab>` in `vim-on`: assert `vimState === "insert"` immediately after `Tab`,
       and replace `${1:first}` via real keydown `press` (not only `Input.insertText`),
       then `Shift-Tab` retreats from stop 2 to stop 1 and `Shift-Tab` at stop 1 stays
       on stop 1 without outdenting.
     - Two-stage Vim `Esc` (when `vim === true`): expand `hello left0<Tab>` (caret at
       `outer.start`), press `Escape` in Insert mode and assert session stays active &
       paused across the 1-char stepback with dimmed pill (`data-state="paused"`), then
       press `Escape` in Normal mode and assert session clears and pill hides.
     - Single-step Undo: expand `fe<Tab>` → `for example`, undo via `Escape`+`u` (Vim)
       or `Ctrl+Z` (non-Vim), and assert document reverts to `fe` in one step.

### 6. Build, Verify, and Deploy

1. In the opened `bob-plugins` checkout:
   - Run `npm run build`.
   - Update `scripts/plugin-bundle-budgets.json` for `bob-snippets` (`bytes`,
     `ceiling: ceil(bytes * 1.05)`, and `sha`).
   - Run `npm run docs:gen`, `npm run validate`, `npm test`,
     `xvfb-run -a node scripts/obsidian-snippets-e2e.cjs`, and
     `xvfb-run -a npm run smoke:obsidian`.
   - Run `BOB_CLI_DIR=<bob-cli checkout> npm run docs:check` (confirming links,
     fragments, edit-links, search, generated drift, and tutorial all pass).
   - Deploy built `bob-snippets` to `~/bob` with
     `bob plugins sync -n -p bob-snippets -r <opened bob-plugins checkout>` and confirm
     zero `vault_ignore` and zero `disabled_warning` entries in
     `bob plugins sync -n -d -p bob-snippets -r <opened bob-plugins checkout> -f json`.
2. In `bob-cli`:
   - Run `BOB_DOCS_BOB_PLUGINS_DIR=<opened bob-plugins checkout> just docs-check`.
   - Run `just check` (do **not** run `just check-full`).

### 7. Final Step: Close Epic `bob-cli-114`

Perform epic closeout directly in this same turn after step 6 passes (do not wait for
this turn's own commit SHA, push, or CI):

1. Run `sase bead epic-symbols bob-cli-114`. If any entries are listed, resolve or
   re-key them per Symvision policy before closing (currently none exist).
2. Close `bob-cli-114` normally — **never** pass `--force`:
   ```bash
   sase bead close bob-cli-114 --note "Verified all 5 phases, fixed Snippet Picker Scope keydown/q-close/scrolling/focus, Settings path-override reload/banner/hints refresh, Ctrl+G pending-Vim guard, store !exported.ok guard, plugin-apis.md status/event docs, bob-cli docs/develop/decisions.md drift, and expanded real-Obsidian CDP E2E (typing, q-outside-modal, Shift-Tab, Vim two-stage Esc, Undo). All bob-plugins unit/perf/validate/E2E/smoke/docs:check gates and bob-cli just check + just docs-check passed; bob plugins sync and chezmoi update applied. Follow-up triage recorded on bob-cli-114: bob-cli-114.4 #1 corroborated bob-cli-vi (+1); bob-cli-114.3 #2 and bob-cli-114.5 #1-#2 consolidated into ready task(bug) bob-cli-116."
   ```
3. Check `just --list` in `bob-cli`; if a `symvision` recipe exists, run
   `just symvision` to confirm the whitelist is clean.
4. Open the `plans` sidecar via `/sase_repo`
   (`sase repo open plans -r "Mark bob_snippets_obsidian.md status: done on bob-cli-114 closeout"`)
   and set `status: done` in the YAML frontmatter of `202612/bob_snippets_obsidian.md`.
5. `bob-cli-114` has no `parent_bead`, so no parent bead rollup is needed.
6. Finish through `/sase_final`, declaring a `commit` decision for every modified
   repository (`bob-cli`, `bob-plugins`, and `plans` if dirty).
