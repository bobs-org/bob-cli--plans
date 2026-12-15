---
tier: tale
title: Show the CROWDED badge in daily bob-plan blocks only while it is red
goal:
  Daily notes paint the dash's red CROWDED chip right after READY whenever a note is
  over its Ready cap, and nothing otherwise.
size: small
proposed_by: bbugyi200.athena.1mw
proposed_with: claude/opus
create_time: 2026-12-15 09:26:39
status: wip
---

# Plan: Show the CROWDED badge in daily `bob-plan` blocks only while it is red

## Goal

Bob vault task `bob#^render-crowded-in-daily`: "Start rendering the CROWDED badge in
daily files iff it is red!" Bryan's screenshot marks an empty slot at the end of the
daily note's chip row, right after `READY 12/34`. The badge he wants is the CROWDED chip
that `dash.md` shows in its Review row (`CROWDED 0 ✓ ↗`).

After this change, the live `bob-plan` block on a daily note paints the CROWDED chip
directly after READY when the chip would be red. Red means the noteReady snapshot is
available and at least one area/project note is strictly over its Ready cap. In every
other state the daily block paints nothing for CROWDED: zero (`0 ✓`), unavailable (`–`),
or any error. The dash keeps its always-on CROWDED chip exactly as it is today.

## Governing decisions

- `decisions:note-ready-cap-counts-the-lane`: CROWDED is its own chip, never folded into
  READY. "Crowded" means strictly over the cap; full stays neutral; nothing is written
  or stored. The daily chip reuses that read-time snapshot and red rule unchanged.
- `decisions:ready-is-freshness-gated`: the dash/daily chip family. Daily
  READY/PENDING/NEXT are live counts that also appear on older daily notes. CROWDED
  follows the same live rule; this change alters no lane semantics or caps.
- `decisions:bob-cli-releases-ride-a-daily-train`: the bob-cli side of this change is
  docs only. Never edit `Cargo.toml` versions or `CHANGELOG.md`. Nothing here breaks a
  CLI/JSON contract, so no `!`.

## Where the code lives (read first)

All behavior lives in the **bob-plugins** linked repo, plugin
`plugins/bob-ledger-tools`. Open it with the `/sase_repo` skill
(`sase repo open bob-plugins -r "..."`) and read its `AGENTS.md`. This plugin uses the
fragment build: edit `src/` fragments, run `npm run build`, never hand-edit `main.js`,
and keep each fragment at or below 1000 lines.

- `src/290-plugin-today-and-location.js`, `paintPlanBlock()`: paints the daily
  `.bob-plan` container in this order: TODAY chip, `paintSnoozedPlanChip(...)`, PENDING,
  NEXT, `paintReadyElement(...)`, then the ★ theme pills, the Today roots line, and
  lints. The container's `aria-label` is set before the chips are painted. **This
  fragment is at 999/1000 lines**, so it has room for only a one-line call. Put all new
  logic in a new fragment.
- `src/290c-snoozed-plan-chip.js` (`BobLedgerToolsSnoozedPlanChipMixin`) is the
  precedent for a conditional plan-block chip in its own fragment. It is registered in
  `src/fragments.json` and installed in `src/310-install-methods.js`
  (`installBobLedgerToolsMixins` list).
- `src/210-plugin-ready-notes.js`:
  - `paintCrowdedChipElement(host, model, { sourcePath })` builds the shared CROWDED
    anchor: classes, label/value spans, the `↗` arrow, aria, click, Enter/Space,
    Ctrl/Cmd new-leaf, and the hover preview that opens `crowded`.
  - `renderCrowdedChip` wraps that anchor and registers it in `this.crowdedWidgets` for
    in-place dash refreshes. The daily block must **not** go through `renderCrowdedChip`
    or `crowdedWidgets`.
- `src/340-dashboard-views-and-plan-block.js`: `noteReadyCrowdedChipModel(snapshot)`
  returns
  `{ available, crowded, over, calm, placeholder, valueText, tooltip, aria, ... }`. Here
  `over` is `crowded > 0` on an available snapshot. That is the dash's red rule (bob-cli
  `docs/dashboard.md`: Review chips are red for every positive count).
- `src/190-plugin-note-ready.js`: `noteReadyEnsureSnapshot(now)` is memoized on the
  Tasks cache, date, frontmatter generation, caps, and the freshness memo, so calling it
  on every plan paint is cheap.
- Refresh needs no new wiring. A full plan-block repaint is already scheduled in two
  places: by `scheduleLiveWidgetRefresh()` (the fan-out in
  `src/220-plugin-heading-and-review.js` that also calls `scheduleCrowdedRefresh`), and
  on every `metadataCache` "changed" event in `src/170-plugin-lifecycle.js`, which also
  bumps the noteReady frontmatter generation. Painting the chip inside `paintPlanBlock`
  keeps it current with the dash chip. Like the daily lane badges (see the
  `dashboardLaneWidgets.size === 0` assertion in
  `scripts/test-ledger-tools-dashboard-parity.cjs`), the daily CROWDED chip is
  repaint-driven and never registered as a live widget.

## Implementation

1. **New fragment `src/290d-crowded-plan-chip.js`** with
   `class BobLedgerToolsCrowdedPlanChipMixin` and one method,
   `paintCrowdedPlanChip(container, sourcePath, now)`. The method never throws; wrap
   everything in try/catch and return `null` on any failure:
   - `snapshot = this.noteReadyEnsureSnapshot(now)`; a throw or missing method means
     paint nothing.
   - `model = noteReadyCrowdedChipModel(snapshot)`.
   - Paint only when
     `model.available === true && model.over === true && model.placeholder !== true`
     (equivalently `crowded > 0`). Otherwise return `null` with no DOM changes.
   - `anchor = this.paintCrowdedChipElement(container, model, { sourcePath })`. Reuse
     the shared element as-is (same tooltip, aria, `↗`, navigation to Crowded Notes) so
     the daily and dash chips cannot drift.
   - Append `, ${model.label} ${model.valueText}` (for example `, CROWDED 2`) to the
     container's existing `aria-label`. Read it with `getAttribute` when available and
     degrade silently otherwise, so the block's status summary names the red chip.
   - Return the anchor.
2. **Register the fragment.** Add `"290d-crowded-plan-chip.js"` to `src/fragments.json`
   directly after `"290c-snoozed-plan-chip.js"`, and add
   `BobLedgerToolsCrowdedPlanChipMixin` to the `installBobLedgerToolsMixins` list in
   `src/310-install-methods.js`, next to `BobLedgerToolsSnoozedPlanChipMixin`.
3. **One call line in `paintPlanBlock`** (`src/290-...`), placed immediately after the
   READY `try { this.paintReadyElement(...) } catch {}` block and before the theme
   pills: `this.paintCrowdedPlanChip(container, paintSource, paintDay);`. The method
   never throws, so no try is needed. This brings the fragment to exactly 1000 lines. If
   you need more than one line there, first move an independent method (for example
   `paintPlanThemePills`) into the new fragment instead of exceeding the limit.
4. **Daily single-tone CSS** (`plugins/bob-ledger-tools/styles.css`). Inside
   `.bob-plan`, the shared split chips (READY/PENDING/NEXT/review) speak the block's
   single-tone language: label and value inherit the chip's dark small-caps text, a
   no-break-space `::before` replaces the flex gap, and the accent only tints the border
   and background (see the "Daily `bob-plan` block" rules near the top of the file).
   Extend that language to CROWDED:
   - Add `.bob-plan .bob-plan-crowded` to the `gap: 0; transition: none` group, the
     label/value `inherit` group, and the value `::before` nbsp group.
   - The generic crowded rules
     (`.bob-plan-chip.bob-plan-crowded.bob-plan-over .bob-plan-ready-value`, specificity
     0,4,0, colors the value red) outrank a plain `.bob-plan …` rule. Add a daily
     override with at least equal specificity, placed later in the file (for example
     `.bob-plan .bob-plan-chip.bob-plan-crowded.bob-plan-over .bob-plan-ready-value { color: inherit; }`).
     The result: inside the daily block, the chip reads `CROWDED 2 ↗` in the neighbors'
     text color, with the red accent on the border and background only. The
     `.bob-plan-over` crowded rule keeps the red accent and wins over the
     `bob-work-tone-magenta` class that `setReadyAnchorContent` derives from
     `count === cap`. The muted `↗` arrow stays.
   - Do not change any dash-scoped (non-`.bob-plan`) crowded styling; the dash keeps its
     two-tone CROWDED chip.
5. **Manifest.** Bump `plugins/bob-ledger-tools/manifest.json` by one patch version, as
   recent ledger-tools feature commits do (check the current value first; another agent
   may have bumped it).

## Tests (bob-plugins)

Add the tests to files that `npm run test:unit` already lists, so `package.json` needs
no edits:

- `scripts/test-ledger-tools-note-ready-views.cjs`: it already has
  `makePlugin(snapshot)`, `makeSnapshot()`, and `stubHost()`. Cover
  `paintCrowdedPlanChip` directly:
  - A crowded snapshot paints one anchor with `bob-plan-chip`, `bob-plan-crowded`, and
    `bob-plan-over`; label `CROWDED`; the crowded count as value; the `↗` arrow with
    `aria-hidden`; the same title/aria-label as `renderCrowdedChip` for that snapshot;
    and the click/keydown/mouseover listeners. The host's `aria-label` gains
    `, CROWDED <n>`.
  - A calm snapshot (`totals.crowded: 0`), an unavailable snapshot (`available: false`),
    `noteReadyEnsureSnapshot` throwing, and a missing container each paint nothing,
    return `null`, and leave the host's `aria-label` unchanged.
  - Painting never adds to `plugin.crowdedWidgets`.
- `scripts/test-ledger-tools-dashboard-parity.cjs`: through `withParityPlugin` and
  `plugin.paintPlanBlock(...)` (await `setImmediate`, as the neighboring tests do), stub
  `plugin.noteReadyEnsureSnapshot` and check two things:
  - A crowded snapshot puts the `bob-plan-crowded` anchor as the `.bob-plan` child
    immediately after the `bob-plan-ready` anchor, and the container `aria-label` ends
    with the CROWDED text.
  - A calm or unavailable snapshot leaves no `bob-plan-crowded` child.
  - Optionally, repaint after swapping the stub from crowded to calm and assert that the
    chip disappears.
- `scripts/test-ledger-tools-ready-badge.cjs`: next to the existing "READY speaks each
  host's chip language" CSS test, add assertions that the daily single-tone rules cover
  `.bob-plan .bob-plan-crowded` label/value (`color: inherit` and friends, plus the nbsp
  `::before`). Also assert that a `.bob-plan`-scoped rule resets the over-cap crowded
  value color to `inherit`.

## Docs

The behavior contract lives in both repos; update the sentences that list the daily
chips:

- **bob-plugins** `docs/bob-ledger-tools.md`: in the "The live `bob-plan` block shows …"
  paragraph, add that a red CROWDED chip (`CROWDED n ↗`, the dash's chip, opening
  Crowded Notes) follows READY only while at least one note is over its Ready cap, and
  that zero or unavailable shows nothing there. Mention CROWDED in the later "The plugin
  renders live TODAY/PENDING/NEXT/READY badges, CROWDED, …" sentence only if it reads
  wrong. Run `npm run docs:check` (and `npm run docs:inventory:check` if inventory
  changes).
- **bob-cli** (this repo):
  - `docs/plan.md`: in the Obsidian surfaces table, the row "Daily note with a
    `bob-plan` code block" lists "TODAY, PENDING, NEXT, READY chips". Add the red-only
    CROWDED chip after READY (live like READY, so it also shows on older daily notes,
    via `noteReady` and the shared crowded chip). In the per-note Ready cap section, the
    sentence "in `bob ready`, a dash CROWDED chip, and a live chip on each note's
    `## Tasks` heading" also gains "and, while red, the daily `bob-plan` block".
  - `docs/dashboard.md`: after the paragraph "NEW, ROTTEN, and CROWDED share one Review
    count rule …", add one sentence: daily `bob-plan` blocks show CROWDED after READY
    only while it is red; zero and unavailable render nothing there, and the dash keeps
    the always-on chip.
  - Run `just docs-check`. Do not touch `docs/reference/plugins/` (it is mounted from
    bob-plugins and not tracked here), `Cargo.toml`, or `CHANGELOG.md`.

## Verification and deploy

1. In bob-plugins: `npm ci` if `node_modules` is missing or stale, then `npm run build`,
   `npm run build:check`, `npm test` (unit plus perf), and `npm run validate`. If
   `scripts/test-plugin-bundle-budgets.cjs` fails only because the Bob Ledger Tools
   bundle grew, re-baseline `scripts/plugin-bundle-budgets.json` in the same change and
   say why in the commit message (precedent: commit `0e1378b8`).
2. Run `bob plugins sync` to deploy to the vault (required after any bob-plugins
   change). If it refuses an overwrite, follow the bob-plugins `AGENTS.md` procedure;
   never pass `-F` on your own.
3. In bob-cli: `just docs-check`.
4. Do not edit Bryan's vault notes: leave `~/bob/bob.md` and the task line alone. Bryan
   closes the task.

## Acceptance

- When some note is over its Ready cap, today's daily note shows a red `CROWDED n ↗`
  chip right after READY. It uses the daily block's single-tone text, opens Crowded
  Notes on click, Enter, or Space (new leaf with Ctrl/Cmd), shows the hover preview, and
  has the same tooltip as the dash.
- With no crowded notes, or while the noteReady snapshot is unavailable, the daily chip
  row is unchanged from today (no CROWDED chip and no placeholder).
- The chip appears and disappears as the dash chip changes, through the existing
  plan-block repaints, with no new timers or widget registries.
- The dash CROWDED chip is visually and behaviorally unchanged.
- All bob-plugins gates pass, `bob plugins sync` succeeds, and bob-cli `just docs-check`
  passes.
