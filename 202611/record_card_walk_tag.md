---
tier: tale
title: Record card walk tag — mark the field the album walks by
goal:
  On a record card whose album sets walk_by, the walk field is unmistakable at a glance
  (a WALK tag on its label, its chip ringed in the rail's accent), always agrees with
  the rail, and never disturbs the layout of any card.
size: medium
decisions:
  surfaces:
    ask:
      Should the walk tag also mark the walk field in the Record Card editor (=) and the
      album's Schema rows?
    choices:
      family:
        Mark it on the card, the = editor, and album Schema rows; one mark means one
        thing everywhere
      card:
        Mark it on the record card only; smaller change, editor and album schema stay as
        today
    default: family
    why: A mark only teaches if it means the same thing everywhere a field is listed
    answer: family
proposed_by: bbugyi200.apollo.go
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-11-30 11:11:51
status: wip
---

# Record card: mark the field the album walks by

## Problem

When an album sets `walk_by` (for example `adventures.md` has `walk_by: category`, and
`sase_blog_zettel.md` has `walk_by: section`), the record card's rail grows a group row:
`⏮ 🦁 Animals & nature   ▮■▮▮   🧋 Treats & eats ⏭`. By design, the rail never names
the current group. Its centre is only the member ticks, because "the field's chip
already names it" (`docs/record-card.md`, Record walk rail). But nothing says _which_
chip that is. Status, Category, Slot, and Setting all paint as identical choice chips,
so the reader has to guess from the neighbour names that ⏮/⏭ step through
**Category**. Bryan's screenshot of `adventures/cranford_public_library` shows exactly
this: the `📚 Libraries & bookstores` chip looks like every other chip.

Goal: make the walk field obvious at a glance. The mark must stay small enough that the
card's layout never breaks, it must never disagree with the rail, and it must look like
it belongs on the card.

## Design: the walk tag

One mark, in the card's own ink, ties the walk field to the rail.

```text
RECORD · ADVENTURES · ADVENTURE
Cranford Public Library
Status          🔖 To try
Category WALK   ⟦📚 Libraries & bookstores⟧      ← tag after the label; chip ringed in walk ink
Slot            🌙 Evening
Setting         🏢 Indoor
…
‹ Barnes & Noble        🧭 Adventures · 16 of 28        Hanson Park storytime ›
⏮ 🦁 Animals & nature            ▮■▮▮                  🧋 Treats & eats ⏭
```

1. **Label tag (names the role).** The walk field's label gets a micro-tag right after
   its text. The tag's text is `walk`, and CSS uppercases it to `WALK`. Its type matches
   the card's kicker: weight 650, about 0.68em, 0.08em tracking, uppercase. Its ink is
   `--bob-property-card-ink`, the same ink as the `RECORD` species word, which is
   already tuned to reach 4.5:1 on the tinted card. It sits in a soft pill:
   `color-mix(in srgb, var(--bob-property-card-accent) 12%, transparent)`, radius 999px,
   `padding: 0.08em 0.4em`, `margin-inline-start: 0.45em`, `white-space: nowrap`, and
   `vertical-align` set so it centres on the label's x-height. Four letters fit beside
   any ordinary label inside the label column (`minmax(6.5em, 9em)`). A long label wraps
   and the tag moves with it as one unit, so the grid never reflows. The tag is
   `aria-hidden="true"`. Its `title` reuses the album card's existing tooltip wording:
   `Record walk: grouped by <Label>, then title`.
2. **Walk chip (names the group and pairs with the rail).** The walk field's valid value
   chip gets the class `is-walk-group`. It keeps its text and adds a 1px inset ring,
   `box-shadow: inset 0 0 0 1px color-mix(in srgb, var(--bob-record-accent) 55%, transparent)`,
   over a faint accent wash,
   `color-mix(in srgb, var(--bob-record-accent) 10%, var(--background-modifier-hover))`.
   That accent is the same hue as the rail's current tick, so the chip and the lit tick
   read as one thing: the ticks count this chip's group. Chip `title`:
   `Walk group · [N / ]N jump between <Label> groups`. Invalid chips (`is-invalid`,
   which the walk files under `⚠️ Needs <key>`) never get the ring.
3. **Every state of the field follows one rule: the tag follows the field's label
   wherever the card paints it.**
   - Value present: label tag plus ringed chip.
   - Required and missing: the label tag stays, and the amber `missing` pill stays as it
     is, with no ring.
   - Optional and empty (ghost): the ghost reads `＋ Category WALK`, with the same tag
     inside the ghost chip. The ghost's own faint styling is unchanged.
   - Collapsed card: the summary has no labels, so the walk chip carries its ring there
     too. Chip order does not change; the group field stays first.
4. **Hover echo (CSS only).** Hovering the rail's group row brightens the walk chip's
   wash to about 22% and its tag's pill to about 22%. Use `:has()` on the element that
   contains both the card and its docked rail: `.bob-record-sheet` and/or
   `.bob-record-walk-dock`, whichever actually contains both in Live Preview slot mode,
   dock mode, and Reading view. Verify each mode. Where the rail is not inside the card
   (a walk line that is not first is replaced in place), there is simply no echo. Add no
   transition when `prefers-reduced-motion: reduce` is set.
5. **Accessibility.** The walk row's accessible name becomes
   `<Label> (walk): <value>. Change <Label>`, and
   `<Label> (walk): missing. Change <Label>` when the value is missing. Extend
   `recordSheetAccessName`'s callers; do not change other rows. The ghost's name becomes
   `Add <Label> (walk)`. Forced colors: the tag gets `border: 1px solid CanvasText`, and
   the walk chip gets `border: 1px solid CanvasText` with
   `padding-inline: calc(0.4em - 1px)` so it does not shift. No state depends on color
   alone, because the word `WALK` carries the meaning.
6. **Narrow.** At the `max-width: 375px` media rule (label stacked above value), the tag
   stays inline after the label. Nothing changes under the 28rem container rules.

### What deliberately does not change

- The rail stays quiet: no new visible text in the group row's centre. That is where
  long group labels such as `🔁 Turn < Session < Clan < Tribe` would crowd the arms. The
  rail rhymes with the tagged chip through the shared accent and the hover echo instead.
- Albums without `walk_by`, single-choice albums, and every other card render
  byte-for-byte as today. Grep the DOM tests for any snapshot that would shift.
- No bob-cli change. bob already reports the effective `walk_by` (null when invalid) and
  the `record_walk_groups_v1` capability. Painting stays read-only: no spawn, no vault
  write, no new report request.

## Reliability: one answer

The tag uses exactly the answer the rail's group row, the links footer, and `[N` / `]N`
use: the card's own walk model, `model.walk.walkBy` from `recordWalkModel` in
`src/242t-plugin-record-walk-model.js`. That value is set only when the album's
effective `walk_by` names a single-valued choices field **and** the report carries
`record_walk_groups_v1`. It is null for ungrouped albums, grouping-unavailable states
(old bob, invalid field, list field), and records outside the album folder. The
consequences:

- The tag can never disagree with the rail. It does not flicker when the walk line is
  merely syncing (`neighbors_mismatch` keeps `walkBy`). It disappears exactly when
  grouping is unavailable.
- A single-group album still shows the tag. That is true, because the walk is still
  ordered by that field, even though the rail keeps its line instead of a group row.

## Implementation (linked repo `bob-plugins`, plugin `bob-ledger-tools`)

Open the repo with `/sase_repo` (`sase repo open bob-plugins -r "<why>"`) and read its
`AGENTS.md` first. Edit `src/` fragments only, run `npm run build`, and never hand-edit
`main.js`. `styles.css` is hand-edited. Keep each fragment at or below 1000 lines
(`241yc-plugin-album-schema-card-regions.js` is at 963, so add only a few lines there).

1. **Model: `src/242i-plugin-record-sheet-model.js` (`recordSheetModel`).**
   - Compute `walk` (the existing `recordWalkModel(...)` call) **before** the field
     loop. It does not depend on rows.
   - Add a pure helper `recordSheetWalkByKey(walk, fields)`. It returns
     `walk.walkBy.trim()` when that is a nonempty string matching a schema field whose
     `recordSheetIsChoiceField(field)` is true and whose `list !== true`, and `null`
     otherwise.
   - Set `walkBy: true` on that field's row model and on its ghost entry. On its
     `choiceChips` group, set `walkBy: true` on each chip copy, so the flattened
     collapsed `choiceChips` keep the flag. Keep the existing group-field-first sort.
   - Return `walkByKey` (string or null) and `walkByLabel` (the field label, else the
     key) on the model. Rows and ghosts are already in `recordSheetSignature`, so the
     Live Preview widget repaints when `walk_by` changes. Confirm that, and add
     `walkByKey` to the signature explicitly if a collapsed card would otherwise miss a
     change.
2. **DOM: `src/242j-plugin-record-sheet-dom.js`.**
   - Add `recordSheetWalkTagEl(doc, label)`, which returns
     `span.bob-record-walk-tag[aria-hidden=true][title=…]` with text `walk`. Write text
     only through text nodes.
   - `recordSheetRenderRow`: when `row.walkBy`, add class `is-walk-field` to the row and
     append the tag to the `dt` after the label text. Use the `(walk)` accessible name.
     Pass a flag to `recordSheetRenderChips` so each valid chip gets `is-walk-group` and
     the chip title. Invalid chips get neither.
   - `recordSheetRenderGhosts`: when `ghost.walkBy`, append the tag inside the ghost and
     use the `Add <Label> (walk)` name.
   - Collapsed summary: `recordSheetRenderChips` ringing reads `chip.walkBy`.
     > [!decision] surfaces = family Steps 3 and 4 below, their tests, and their docs
     > apply only to `family`. Under `card`, skip them entirely and leave the editor and
     > album schema untouched.

3. **Editor: `src/242n-plugin-record-card-model.js` and
   `src/242o-plugin-record-card-dom.js`.**
   - `recordCardTargets` sets `walkBy: sheetModel.walkByKey === field.key`.
   - `recordCardPaintRow` appends the same `recordSheetWalkTagEl` after the label (and
     after the required `*`).
   - The row's `aria-label` gains `, walk field` after the label, ahead of `, required`.
   - The modal has no record hue, so the tag's ink falls back through
     `var(--bob-property-card-ink, var(--interactive-accent))`.
   - Ghost rows in the editor get the tag as well.
4. **Album schema.**
   - `albumHeaderPresentField` in `src/241w-plugin-album-schema-model.js` adds
     `groupsWalk: Boolean(key) && key === String(model?.walkBy || "")`. The model's
     `walkBy` is bob's effective key from `241u`.
   - `src/241x-plugin-album-schema-dom.js` appends `span.bob-album-schema-group`
     `groups the walk`, mirroring `groups the index`, with class `is-walk`.
   - `albumSchemaCardPaintFieldPills` in `src/241yc-plugin-album-schema-card-regions.js`
     appends the pill `groups walk` with class `is-walk`, beside `groups index`.
   - Style both `is-walk` marks in the same accent ink as the record tag, so "walk"
     reads in one color across the family.
   - Include it in the schema card's field aria label (`albumSchemaCardFieldAriaLabel`).
5. **CSS: `plugins/bob-ledger-tools/styles.css`.**
   - Put the new block, with a start/end comment like its neighbours, just after the
     record-sheet rules.
   - It covers `.bob-record-walk-tag` (card and editor),
     `.bob-record-sheet-chip.is-walk-group`, the ghost variant, the `:has()` hover echo,
     forced-colors, reduced-motion, and the album `is-walk` marks.
   - Use no new palette values: only `--bob-property-card-ink`,
     `--bob-property-card-accent`, `--bob-record-accent`, and
     `--background-modifier-hover` mixes.
   - Make sure the chip ring does not collide with `.is-changed` (which shades the `dd`,
     not the chip) or with the `:focus-visible` outline.

## Tests

- `scripts/test-ledger-tools-record-sheet.cjs`, model:
  - The walk flags land on exactly the walk field's row, ghost, and collapsed chips.
  - There are no flags when the album has no `walk_by`, when the report lacks
    `record_walk_groups_v1`, when `walk_by` names a list or non-choice field, and for a
    single record outside the folder.
  - The flags stay while the walk is `syncing` with `neighbors_mismatch`.
  - `walkByKey` and `walkByLabel` are correct.
  - The signature changes when `walk_by` changes.
  - The fixture helpers in `scripts/test-ledger-tools-record-walk-group-rail.cjs`
    already build a `walk_by: section` album; reuse that shape.
- Record sheet DOM:
  - The tag is only in the walk row's `dt`, with `aria-hidden` and the exact title.
  - The chip has `is-walk-group` and its title. An invalid chip has neither.
  - The `missing` pill is unringed but the row is still tagged.
  - The ghost shows `＋ <Label>` plus the tag.
  - The collapsed summary chip is ringed.
  - The accessible names match the strings above.
  - An ungrouped album's DOM is unchanged: no `is-walk-*` class and no tag anywhere.
- `scripts/test-ledger-tools-record-card.cjs` (family): editor targets carry `walkBy`,
  and the label tag and aria text appear only on that row.
- `scripts/test-ledger-tools-album-header.cjs` and the schema-card tests (family):
  `groups the walk` and `groups walk` appear on the walk field only, and never when
  `walkBy` is null.

## Visual verification (required, because beauty is a requirement)

- Extend `scripts/preview-property-cards.cjs`, or `scripts/preview-group-rail.cjs` if it
  fits better, with a grouped record variant. Feed the real `recordSheetModel` an album
  with `walk_by` and the capability. The harness currently overwrites `model.walk` after
  building, so make sure the flags come through.
- Capture light and dark, wide and narrow (below 28rem and at 375px), and collapsed,
  with a long label and a long group label.
- Run the isolated editor walkthrough as well:
  `xvfb-run -a node scripts/obsidian-record-walk-e2e.cjs -e /snap/obsidian/current/app/obsidian -r /tmp/record-walk.json`.
  Confirm Live Preview slot and dock modes plus Reading view show the tag, the ring, and
  the hover echo, and that the card height does not change versus `main` for an
  ungrouped album.
- Attach the screenshots with `/sase_artifact`.
- Check the result against the goal: one glance at the card should say "the walk groups
  by Category, and this record is in 📚 Libraries & bookstores". If the tag or ring
  looks heavier than the kicker, tune the tint percentages down, not up.

## Docs

- `docs/record-card.md`:
  - In "What the record card shows", describe the walk tag and the walk chip, including
    ghost, missing, collapsed, hover echo, and accessible names.
  - In "Record walk rail", change "which the field's chip already names" to point at the
    walk-tagged chip.
  - If `surfaces = family`, add the editor row tag to the editor section.
- `docs/albums.md` (family): add `groups the walk` and `groups walk` next to the
  existing `walks by Section` paragraph and the Schema body description.
- Run `npm run docs:check` and keep the inventory generated.

## Done when

- `npm run build`, `npm run build:check`, `npm test`, and `npm run docs:check` pass in
  `bob-plugins`.
- The screenshots above are attached.
- `bob plugins sync` has deployed the build. Follow the repo's AGENTS.md rules if sync
  refuses; never pass `-F` on your own.
- On `adventures/cranford_public_library`, the Category row reads `Category WALK` with a
  ringed `📚 Libraries & bookstores` chip, and a non-walk album's record card is
  pixel-identical to before.

## Governing decisions

The decisions roster has no record that governs record-card field presentation or
record-walk grouping. This plan keeps the property-card invariants stated in the
glossary: painting reads cached metadata, never spawns bob, and never writes the vault.
It leaves the rail as the card's floor, consistent with
`decisions:tree-notes-walk-sibling-rings`.
