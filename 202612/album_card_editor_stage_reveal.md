---
tier: tale
title: Album card editor reveals the edit panel on field and choice edits
goal:
  Opening a field or choice edit scrolls the whole edit panel into view; closing it
  brings the edited row back.
size: medium
decisions:
  sticky_actions:
    ask:
      Should Save / Cancel stay pinned to the bottom of the edit panel while its inputs
      scroll?
    choices:
      sticky:
        Save and Cancel stay visible at the panel's bottom edge as long panels scroll
        beneath
      inline:
        Save and Cancel stay after the last input; long panels hide them until scrolled
    default: sticky
    why:
      The field edit panel now has a Description and overflows its box, hiding Save on
      open
    answer: sticky
proposed_by: bbugyi200.athena.1kj
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-06 08:59:07
status: wip
---

# Plan: Album card editor reveals the edit panel when a field or choice edit opens

Bob task `^fix-field-choice-edits` in `~/bob/bob.md`: "Fix field/choice edits (the edit
panel does not scroll down properly) in property card editor!" The attached recording
(`~/bob/vid/20261206_083822.mp4`) shows the album card editor (formerly the Schema Card;
the modal that `=`/**⊞ Schema** opens on an album) on an album with a long field list.
Pressing `1` selects the Status field and Enter opens the **Edit Status** panel, but the
modal does not move: only the panel's title peeks in at the bottom edge. Typing one
character then makes the browser nudge the modal just far enough to show the focused
**Field label** input's top border. The rest of the panel (defaults, bounds,
Description, Save/Cancel), the status rule, and the hint strip all stay below the fold.

All code lives in the **bob-plugins** linked repo (open it with your `/sase_repo` skill:
`sase repo open bob-plugins -r "<why>"`), plugin `plugins/bob-ledger-tools`. Read that
repo's `AGENTS.md` first: edit `src/` fragments only, run `npm run build` (never
hand-edit `main.js`), keep every hand-edited fragment at or below 1000 lines, and run
`bob plugins sync` after the change. No bob-cli changes are needed.

## Root cause

- The card is built as stacked regions in
  `src/241ycb-plugin-album-schema-card-status.js` (`albumSchemaCardBuildEl`): `header`,
  `lint`, `body`, `stage`, `status`, `hints`. The edit panel
  (`section.bob-album-schema-stage[data-schema-stage]`, built by
  `albumSchemaStageBuildEl` in `src/242c-plugin-album-schema-edit.js`) is appended to
  the `stage` region **after** the whole field/choice body, so on any album whose body
  fills the modal it opens below the fold.
- Every stage open goes through `schemaStage()` → `paintSchemaCard("stage")`
  (`src/241y-plugin-album-schema-card.js` →
  `src/241yd-plugin-album-schema-card-paint.js`), which repaints the stage region and
  calls `schemaFocusAfterPaint(true)`. That focuses the panel's first (or
  `stageDraft.focusName`) input with `{ preventScroll: true }` and nothing ever scrolls
  the panel into view. The only `scrollIntoView` in the paint path is the `"select"`
  branch, which reveals the selected target row, not the stage.
- The panel is also its own bounded scroller
  (`.bob-album-schema-stage { max-height: min(50vh, 28em); overflow: auto; }` in
  `plugins/bob-ledger-tools/styles.css`). The field edit panel (label, default, min,
  max, three Unset buttons, and the Description added by bob-plugins `e71130c0`)
  overflows that box. With `preventScroll`, a focus target deep in the panel stays
  hidden inside the inner scroller too. This bites the `N undescribed` chip and
  `albumSchemaOpenFieldDescription` (`src/241yi-plugin-album-schema-descriptions.js`),
  which open the stage with **Description** focused at the panel's bottom. It also hides
  the Save/Cancel row at the end of the panel.
- Same class: `schemaStageAddInitialChoice` / `schemaStageRemoveInitialChoice` (same
  `241yi` fragment) append or rebuild an initial-choice row inside the field-add panel
  and focus its label with `preventScroll: true`, so **Add initial choice** can land
  focus out of sight.
- On close (Esc / `schemaCancelStage`, a successful Save via `schemaApply` → `"body"`
  paint, or `schemaQueueOp` → `"stage"` paint) the stage region empties, the modal's
  scroll height shrinks, and the selected row regains focus with `preventScroll`. If the
  edited field sits near the top (Status in the recording), it stays off-screen.

## Governing decisions

- `decisions:album-fields-carry-descriptions` and
  `decisions:album-choices-carry-descriptions`: the Description inputs are required
  parts of the add stages and the Description-focused open paths. The reveal must keep
  them reachable and must not change what they validate or send.
- `decisions:q-and-ctrl-bracket-mirror-esc`: unaffected. Esc/`q`/Ctrl+`[` handling must
  not change; the close reveal rides the existing close paths.

## Changes

### 1. Reveal the stage on open, the selected row on close (`src/241yd-plugin-album-schema-card-paint.js`)

Add the reveal logic to the paint fragment (currently 210 lines, plenty of budget):

- Make `paintSchemaCard(reason)` detect **stage-key transitions** in one place. Capture
  `const before = this.schemaStagePaintKey || ""` on entry. After the reason branch has
  run and updated `this.schemaStagePaintKey`, compare. The simplest shape is to move the
  current body into a private `schemaPaintRegions(reason)` and make `paintSchemaCard` a
  thin wrapper (nothing else overrides `paintSchemaCard`; the parent-picker wiring in
  `241yh` wraps other prototype methods only). Any equivalent that covers every return
  path is fine. Covering the `"full"`, `"stage"`, `"session"`, and default (`"body"`)
  branches matters because stages open via `"stage"` but close via `"stage"`,
  `"session"`, or `"body"`. The IME-composing early return paints no stage, so it must
  not trigger a reveal.
- **Opened or switched stage** (`after !== "" && after !== before`): call a new
  `schemaRevealStage()` that, all inside `try`/optional chaining (the unit-test fake DOM
  may lack `scrollIntoView`):
  1. `hints` region `.scrollIntoView({ block: "nearest" })`. This scrolls the modal down
     so the bottom of the card (stage + status rule + hint strip) is in view.
  2. stage panel (`[data-schema-stage]` inside the `stage` region)
     `.scrollIntoView({ block: "nearest" })`. This is a no-op when step 1 already shows
     the whole panel, and pulls the panel's top back into view if panel + status + hints
     are taller than the modal. The panel itself fits because it is bounded to
     `min(50vh, 28em)`.
  3. the focused stage input (the document's `activeElement` when it is a
     `[data-schema-input]` inside the panel, else the `stageDraft.focusName` input)
     `.scrollIntoView({ block: "nearest" })`. Because step 2 already shows the whole
     panel in the modal, this only scrolls the panel's inner scroller, e.g. down to
     **Description** when the `N undescribed` chip opens a field with Description
     focused. Use `block: "nearest"` everywhere, never `"start"`/`"center"` or smooth
     behavior, to match the existing `"select"` reveal. The order matters; keep it.
- **Closed stage** (`before !== "" && after === ""`): scroll the selected target
  (`[data-target-key="<selectedKey>"]`, falling back the way `schemaFocusAfterPaint`
  already does) into view with `{ block: "nearest" }` so the edited field or choice row
  comes back after Esc, Save, or an empty-stage save.
- Do **not** reveal on same-key repaints: session/preview paints while typing,
  Enter-latch repaints, lock-wait repaints, `stageForce` status repaints, and
  digit-prefix repaints in the parent picker. A user who scrolls up to look at the field
  list while the stage is open must not be yanked back on every preview.
- Expose a small helper method (e.g. `schemaRevealStageNode(node)`: the node, then the
  panel, each `nearest`) for step 2 below to reuse.

### 2. Reveal added/rebuilt initial-choice rows (`src/241yi-plugin-album-schema-descriptions.js`)

In `schemaStageAddInitialChoice` and `schemaStageRemoveInitialChoice`, after the
existing `input?.focus?.({ preventScroll: true })`, reveal the focused row (the new
`[data-choice-index]` row for add, the refocused label input for remove) with the helper
from step 1. Keep the fragment at or below 1000 lines (it is at 894). These are one or
two lines per call site.

### 3. Stage CSS (`plugins/bob-ledger-tools/styles.css`, `.bob-album-schema-stage` block near the Schema Card rules)

> [!decision] sticky_actions = sticky Make
> `.bob-album-schema-stage .bob-album-schema-stage-actions`
> `position: sticky; bottom: 0` inside the stage scroller. Give it the stage's
> background (`var(--background-secondary)`), a small top padding, and a hairline top
> border so inputs scrolling beneath read cleanly. Check that the stage's own padding
> does not leave a gap under the stuck row (if it does, offset with a negative
> `bottom`/margin equal to the stage padding). Add `scroll-padding-bottom` on
> `.bob-album-schema-stage` roughly equal to the action row's height so step 1.3's
> `nearest` reveal never parks the focused input under the stuck row.

> [!decision] sticky_actions = inline Leave the action row's CSS unchanged; only steps
> 1–2 ship.

Keep the bounded `max-height: min(50vh, 28em); overflow: auto` either way. It lets the
panel, the one-line status rule (the dry-run consequence that must be visible before
Enter applies), and the hint strip share the modal's view after the reveal. Do not
flatten the stage into the modal's scroller.

### 4. Tests (`scripts/test-ledger-tools-album-schema-field-jump.cjs`, or a new `scripts/test-ledger-tools-album-schema-stage-reveal.cjs` added to `test:unit` in `package.json`)

The field-jump suite already has an `openCard()` helper and the scroll-stub pattern
(`node.scrollIntoView = (options) => seen.push(...)` and a `FakeNode.prototype` patch in
"a missing scroller never throws"). Add cases that record `scrollIntoView` calls (node
identity + options) and assert:

1. Selecting a field (`1`) and pressing Enter opens the field stage and reveals, in
   order: the `hints` region, the `[data-schema-stage]` panel, then the focused
   `fieldLabel` input. Each call uses `{ block: "nearest" }`.
2. The same holds for a choice chip edit (`choice` stage), `+ choice` (`choice-add`),
   `a` (`field-add`), and album details (`album`). One parametrized test is fine.
3. Opening a field through the Description path
   (`schemaStage("field", key, "fieldDescription")`, as the `N undescribed` chip does)
   reveals the `fieldDescription` input last.
4. Typing in the open stage (input events → session/preview paints) and a same-key
   `paintSchemaCard("stage")` do not reveal the panel again.
5. Esc (cancel) and a successful apply (stub session as the shell suite does) reveal the
   selected target row (`[data-target-key="field:status"]`) with `{ block: "nearest" }`.
6. **Add initial choice** in a `field-add` stage reveals the new row/label input.
7. With `scrollIntoView` absent from the fake DOM, opening and closing stages never
   throws.

Keep the existing shell/descriptions/field-jump assertions green. In particular, focus
still lands on the same input, and selection/session paints still keep body and stage
input nodes (shell suite: "selection and session paints keep body and stage input
nodes").

### 5. Real-Obsidian geometry check (`scripts/obsidian-album-ui-e2e.cjs`)

The fake DOM cannot prove layout. The real-Obsidian album e2e already opens a Schema
Card stage with Enter and cancels it with Escape (the `keyState` probe near the
`[data-schema-stage]` checks). Add one record, e.g. `schema-stage-revealed`, at a
viewport short enough that the card body overflows the modal (assert that precondition:
the stage's nearest scrolling ancestor has `scrollHeight > clientHeight`, and the stage
top started below that scroller's visible rect before Enter). After Enter, assert the
panel's `getBoundingClientRect()` lies within the scroller's visible rect. After Escape,
assert the selected target row is within it. Restore the viewport afterwards like the
neighbouring probes do. Run it per `docs/albums.md`
(`BOB_BIN=… xvfb-run -a node scripts/obsidian-album-ui-e2e.cjs -e /snap/bin/obsidian -r <report> -o <shots>`),
plus its offline wrapper `scripts/test-obsidian-album-ui-e2e.cjs` if that wrapper checks
the record list. Hand any long run to your `/sase_monitor` skill. If the real-Obsidian
run cannot execute on this host, say so plainly in the final report with the error. Do
not claim layout verification you did not observe.

### 6. Docs and version

- `docs/albums.md`, album card editor paragraph (around "Stage buttons are **Save ⏎** …
  **Cancel esc**"): add one or two sentences. Opening an edit stage (Enter on a field,
  choice, `+ choice`, `+ field`/`a`, album details, or the `N undescribed` chip) scrolls
  the editor so the whole stage, the status rule, and the hint strip are in view, with
  the focused input visible inside the stage. With `sticky_actions = sticky`, **Save ⏎**
  / **Cancel esc** stay pinned at the stage's bottom edge. Closing the stage scrolls the
  edited row back into view.
- Bump `plugins/bob-ledger-tools/manifest.json` by one patch version (currently
  `1.187.9`; use whatever is current at implementation time + 1 patch). Run
  `npm run docs:gen` so `docs/index.md` and `docs/bob-ledger-tools.md` carry the new
  version, matching recent fix commits such as `5ef736e7`.

## Validation

In the bob-plugins checkout:

1. `npm ci` if `node_modules` is missing or stale (the preflight reports it).
2. `npm run build`, then `npm run build:check`.
3. `node --test --require ./scripts/hermetic-bob-env.cjs` on the touched/new suites
   (`scripts/test-ledger-tools-album-schema-field-jump.cjs`,
   `scripts/test-ledger-tools-album-schema-card-shell.cjs`,
   `scripts/test-ledger-tools-album-schema-descriptions.cjs`, and the new file if
   added).
4. `npm test` (full unit + perf) and `npm run validate`, plus `npm run docs:check`.
5. The real-Obsidian probe from step 5.
6. `bob plugins sync`. If it refuses to overwrite another checkout's deploy, follow the
   repo `AGENTS.md` procedure exactly. Never pass `-F` on your own.

## Out of scope

- Moving the stage inline under its field or turning it into a separate overlay.
- Reveal behavior of the Record Card, Bank setup card, or other card editors.
- Any bob-cli, `bob albums update`, or schema/validation change.
