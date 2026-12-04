---
tier: tale
title: Make j/k wrap in the property editor
goal:
  In the + property editor, j/k (and arrows, Ctrl+N/P) cycle past the last and first
  rows instead of stopping.
size: small
decisions:
  range_wraps:
    ask: Should j/k also wrap while a visual (V) or Shift+↑/↓ range is being extended?
    choices:
      clamp:
        Range moves stop at the first and last row, so a range never jumps from the
        bottom to the top
      wrap:
        Range moves wrap too, and the marked range snaps to anchor-through-first-row
        after the wrap
    default: clamp
    why:
      Vim visual mode never wraps; a wrapped range would silently re-mark the other half
    answer: clamp
proposed_by: bbugyi200.athena.1jx.1
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-04 07:57:11
status: wip
---

# Make `j`/`k` wrap in the property editor (`^fix-j-k-in-prop-editor`)

## Problem

The `+` keymap opens the Bob property editor modal (`PropertyEditorModal` in the
`bob-ledger-tools` plugin of the **bob-plugins** linked repo). In browse mode, `j`/`k`
(also ↓/↑ and Ctrl+N/Ctrl+P) move the selected row. Bryan's screen recording
(`~/bob/vid/20261204_070510.mp4`, linked from the task in `~/bob/bob.md`) shows the bug.
With `type` (the last row) selected, repeated `j` stays on `type`. After moving up,
repeated `k` stays on `title` (the first row). The selection stops at both ends instead
of cycling.

Root cause: `propertyEditorSelectionFilterMove` in
`plugins/bob-ledger-tools/src/298p-plugin-property-editor-selection-filter.js` (about
line 120) clamps the index:

```js
const next = Math.max(0, Math.min(visible.length - 1, index + delta));
```

Every browse move goes through this function. Fragment 298p replaces
`PropertyEditorModal.prototype.propertyEditorMove` with it, and `propertyEditorPerform`
plus `propertyEditorSelectionFilterPerform` route `up`, `down`, `range-up`, and
`range-down` to it. The base `propertyEditorMove` in
`src/298f-plugin-property-editor-modal.js` (about line 353) uses the same clamp. 298p
overrides it, so it never runs today, but it still documents the wrong behavior.

Other Bob row lists already cycle. The Record Card uses `recordCardNavigate`
(`src/242n-plugin-record-card-model.js`), the Task Card uses
`plugins/bob-navigation-hotkeys/src/350-picker-task-card.js`, and the command sheet uses
`plugins/bob-navigation-hotkeys/src/170-sheet.js`. Each one wraps with
`(index + delta + n) % n`, so the property editor is the only one that clamps.

No decision record governs property-editor browse movement. The decisions roster was
checked, and `q-and-ctrl-bracket-mirror-esc` covers only Esc/q/Ctrl+[, which this plan
leaves alone.

## Scope

All edits are in the **bob-plugins** linked repo. Open it with your `/sase_repo` skill
(`sase repo open bob-plugins -r "..."`) and work only under the path it prints. Read
that repo's `AGENTS.md` first. `bob-ledger-tools` builds from `src/fragments.json`: edit
`src/` fragments only, then regenerate `main.js` with `npm run build`. Never hand-edit
`main.js`. Run `npm ci` first if `node_modules` is missing or stale.

Out of scope (leave unchanged):

- Stage and add-name suggestion lists (`propertyEditorMoveStageSuggestion` in
  `298i-…-modal-stages.js` and `suggestionIndex` in `298l-…-modal-add.js`). They are
  typing-context completion lists, and the documented Bob convention for completion
  bands is "never wraps" (`docs/bob-navigation-hotkeys.md`, LINK band).
- Alt+J/Alt+K source-order reorder (`propertyEditorMoveFocused`). It moves the property
  itself, not the selection.
- `g`/`G`/Home/End edges, filter-input ArrowDown/Enter hand-off, and the footer hint
  text (`j/k move …`).
- bob-cli: no Rust, CLI, or JSON contract change.

## Implementation

1. **`src/298p-plugin-property-editor-selection-filter.js`,
   `propertyEditorSelectionFilterMove(modal, delta, extend = false)`.**
   - Keep the empty-visible early return and the `index < 0 → 0` fallback.
   - Decide whether this move is a range move _before_ the existing
     `if (extend && !modal.propertyEditorRangeActive)` block flips range state:
     `const ranging = extend || modal.propertyEditorRangeActive === true;`.
   - Ordinary moves (`!ranging`) wrap:
     `next = ((index + delta) % visible.length + visible.length) % visible.length;`.
   - > [!decision] range_wraps = clamp Range moves (`ranging`) keep today's clamp,
     > `Math.max(0, Math.min(visible.length - 1, index + delta))`. That covers `V`
     > visual-range `j`/`k` and Shift+↑/↓ `range-up`/`range-down`.
   - > [!decision] range_wraps = wrap Use the wrapping formula for every move. The
     > existing `propertyEditorSelectionFilterRangeTo` then re-marks the contiguous
     > slice between the anchor and the wrapped target.
   - Leave everything else unchanged: the range-anchor setup, `selectedId`, clearing
     `propertyEditorFilterInputFocused` and `announce`, range re-marking, and the
     repaint.
   - Wrapping applies to the _visible_ entries only. When a `/` filter is active,
     `j`/`k` cycle within the matches. When a settings-capable report (area, project, or
     reference) is shown, the settings-rows override of
     `propertyEditorSelectionFilterEntries` (298w) already supplies the synthetic
     settings entries, so they join the cycle with no extra code.
   - Add a short comment that ordinary browse movement cycles like the Record and Task
     Cards, while range extension stops at the ends (per the decision).
2. **`src/298f-plugin-property-editor-modal.js`, base `propertyEditorMove(delta)`.**
   Switch it to the same wrapping formula so the base and the 298p override agree. The
   base has no range concept, so it always wraps.
3. **Build:** run `npm run build` (from the bob-plugins root) to regenerate
   `plugins/bob-ledger-tools/main.js`. `npm run build:check` must then pass. Both edited
   fragments stay well under the 1000-line limit (298p is about 606 lines, 298f about
   978). Check that 298f stays ≤ 1000 after the edit. No manifest version bump is
   needed.

## Tests

Edit `scripts/test-ledger-tools-property-editor-selection-filter.cjs`. Use its existing
`row()` and `modalFor()` helpers and `modal.propertyEditorPerform(action)`, as the other
tests in that file do.

1. **Fix the misleading assertion.** In "visual range follows grouped visible order…",
   the final `up` moves from `visible[1]` to `visible[0]`, which is not a boundary.
   Change its message to say it moves to the first visible row. Then add one more
   `propertyEditorPerform("up")` and assert it wraps to `visible[3]`. Add a following
   `down` and assert it wraps back to `visible[0]`.
2. **New test: "ordinary j/k movement wraps at both ends of the visible rows".**
   - Use four rows across groups, matching the grouped order
     `["loose-a", "loose-b", "card", "type"]`. Select the last row; `down` lands on the
     first. Select the first row; `up` lands on the last.
   - With a filter query matching a subset (set it via
     `H.propertyEditorSelectionFilterSetQuery`), `down` from the last match wraps to the
     first match and never selects a hidden row.
   - With one visible row, `down` and `up` keep that row selected.
   - Neither wrap creates marks (`H.propertyEditorSelectionFilterMarkedIds(modal).size`
     stays 0).
3. **New test: "range extension stops at the ends instead of wrapping"** (default
   `clamp`). With `V` active on the last row, `down` keeps the last row selected and the
   range marks unchanged. Starting on the first row, `range-up` keeps the first row
   selected; starting on the last row, `range-down` keeps the last row selected. If the
   reviewer picks `range_wraps = wrap`, write the inverse assertions instead: the
   selection wraps, and the marks equal the contiguous anchor-to-target slice.
4. Keep the existing key-mapping assertions in
   `test-ledger-tools-property-editor-shell.cjs` unchanged. Its `propertyEditorMove(1)`
   focus test moves from row 0 to row 1 and is unaffected.

The real-Obsidian e2e runners (`scripts/obsidian-property-editor-e2e*.cjs`) never send
`j`/`k` at a boundary in a way that asserts the clamp. The screenshot loop's `j` then
`k` only settles focus. No e2e change or real-Obsidian run is required. The offline e2e
wrapper still runs inside `npm test`.

## Docs

Edit `docs/property-editor.md`, section "Browse keys":

- Change the `j` / `k`, ↑ / ↓, Ctrl+N / Ctrl+P row to "Move to the next or previous row;
  wraps from the last row to the first and back".
- For the default `clamp` choice, append to the `V` row and to the Shift+↑ / Shift+↓ row
  that range extension stops at the first and last row. Add the same clause to the
  marks-gutter paragraph below the table ("`V` marks a visual range … and `j` / `k`
  extend it"). Under `wrap`, say instead that range extension also wraps.
- Mention that a `/` filter cycles within the matching rows, next to the existing
  sentence "Keyboard movement, range selection, and filtering follow the visible grouped
  rows."

Then run `npm run docs:check` (and `npm run docs:inventory:check` if `npm test` asks for
it).

## Validation (all from the bob-plugins root)

1. `node --test --require ./scripts/hermetic-bob-env.cjs scripts/test-ledger-tools-property-editor-selection-filter.cjs scripts/test-ledger-tools-property-editor-shell.cjs scripts/test-ledger-tools-property-editor-settings-rows.cjs`
   passes.
2. `npm run build:check` passes, and `npm run docs:check` passes.
3. `npm test` passes. It is long, so hand it to `/sase_monitor` if it might exceed your
   foreground timeout. Report any failure you did not cause, with output, rather than
   hiding it.
4. Run `bob plugins sync` to deploy to the vault, as the bob-plugins `AGENTS.md`
   requires. If sync refuses to overwrite another checkout's deploy, follow that
   `AGENTS.md` procedure exactly: never pass `-F` on your own.

## Done when

- In the property editor opened with `+`, `j` on the last visible row selects the first
  row and `k` on the first row selects the last. The same holds for ↓/↑ and
  Ctrl+N/Ctrl+P.
- Range extension behaves per `range_wraps`, and filtered views cycle within the
  matches.
- Tests, build check, and docs check pass, the plugin is synced to the vault, and the
  bob-plugins changes are committed through the normal SASE finalizer flow.
- Do not edit `~/bob/bob.md` or close the vault task. Bryan closes it.
