---
tier: tale
title: Set and unset walk_by from the album card editor
goal:
  In the album card editor, pressing `w` on a single-value choices field row previews
  and applies `walk_by.set` through bob (and unsets it on the current walk field), with
  a visible pill, hint, All actions entry, Undo, docs, and tests.
size: medium
proposed_by: bbugyi200.apollo.gn
proposed_with: claude/opus
create_time: 2026-11-30 10:55:05
status: wip
---

# Album card editor: set and unset `walk_by` with `w`

## Problem

The album card editor (opened with `=` on an album note, **⊞ Schema**, or **Edit album
schema**) has no way to change the album's top-level `walk_by` key. Every op the editor
emits today is `album.set`, `field.*`, or `choice.*`. The only ways to regroup a record
walk are hand-editing YAML (`y` from the editor) or piping a JSON envelope to
`bob albums update`.

bob already does the hard part. `bob albums update` accepts
`{ "op": "walk_by.set", "field": "<key>" | null }`. It checks that the field is a
declared single-value `choices` field and re-plans only the walk lines that differ, in
the same transaction and the same commit. It also returns a `walk_by.set` inverse that
puts the original YAML line back in its old place. The op shipped in bob v0.6.0 in the
same release as the `record_walk_groups_v1` capability in `bob albums list -f json`. The
installed bob is 0.6.0. **No bob-cli change is needed.** All work is in the
`bob-plugins` linked repo (open it with `/sase_repo`), plugin `bob-ledger-tools`.

## Governing decisions

- `decisions:bob-cli-releases-ride-a-daily-train`: this plan changes nothing in bob-cli.
  It relies on the already-released `walk_by.set` op and does not touch `Cargo.toml` or
  `CHANGELOG.md`.
- `decisions:q-and-ctrl-bracket-mirror-esc`: the new gesture must not change the
  editor's Esc / `q` / Ctrl+`[` back-out order. It only adds a row toggle that previews
  like `!` and `s`.

## Design

### Gesture

In plain browsing (no stage open, no pending arrangement, no Move-to hint mode, no
modifier keys, focus not in an input/select/textarea, not composing), pressing `w` with
a **field** row selected:

- **Eligible field** (`kind === "choices"` and `list !== true`) that is not the current
  walk field: queue exactly `[{ op: "walk_by.set", field: <field.key> }]`.
- **Current walk field** (`field.key === model.walkBy`): queue exactly
  `[{ op: "walk_by.set", field: null }]`. This is a toggle, the same idiom as `!` and
  `s` (`schemaToggleSelected`).
- **Ineligible field**: queue nothing and spawn nothing. Use the field-jump bump and
  announcement (`schemaFieldJumpMiss` style) with the teaching line "Record walks group
  only by a single-value choices field."
- **Non-field rows** (stats, choice chips, `+ choice`, issues, `+ field`): `w` is inert.

Queue through the existing `this.schemaQueueOp(op, target.key)`. That way the gesture
gets the editor's whole guarded pipeline for free: debounced dry-run preview, bob's
consequence and walk-line `changes[]` in the status rule, Enter-only apply of the exact
previewed envelope, Enter latch, lock wait, stale-fingerprint repaint, sync-only retry,
and `u` Undo replaying bob's `inverse_ops` byte-for-byte. Do not build envelopes or
check eligibility anywhere else. bob stays the validator, and a refusal paints like any
other typed refusal.

Use the same gating as `!` and `s`: the session must be fresh and not busy. Also gate on
capability. In `albumHeaderModel` (`src/241u-plugin-album-header-model.js`), expose
`walkEditable: true` only when the list report's top-level `capabilities` includes
`record_walk_groups_v1`. `albumIndexReport` keeps `capabilities` through its spread.
When `walkEditable` is false, `w` is inert and is hidden from the hint strip and All
actions. Add `walkEditable` to `albumHeaderSignature` so a bob upgrade repaints.

### Presentation

- `albumHeaderPresentField` (`src/241w-plugin-album-schema-model.js`) adds
  `walksRecords: Boolean(key) && key === model.walkBy`. Ineligible fields can't match,
  because bob reports `walk_by` as null when it's unset or invalid.
- The editor's field pills (`albumSchemaCardPaintFieldPills`,
  `src/241yc-plugin-album-schema-card-regions.js`) paint a `walks records` pill with
  class `is-walk`, next to `groups index`. Style it like `is-index` in the plugin's CSS.
- The Schema cabinet body (`src/241x-plugin-album-schema-dom.js`, beside the
  `groups the index` note) adds a `walks records` note so the two surfaces agree.
- Hint strip (`albumSchemaCardHintItems` in 241yc): on an eligible field row, add
  `{ keys: "w", label: field is current ? "stop walk" : "walk by", action: "toggle-walk" }`.
  Put it after `s suggest` and use the same `enabled: !gated` rule. Leave it off
  ineligible rows.
- All actions (`albumSchemaCardAllActions` in 241yc): add
  `{ action: "toggle-walk", text: current ? "Stop walking records by this field" : "Walk records by this field", enabled: !gated && !arrangeGated && eligibleField && walkEditable }`,
  placed after Toggle suggest.
- Leave the album card's Records summary (`· walks by Section`) as it is. It repaints
  from the refreshed report after apply.

### Code placement (fragment line caps)

`src/241y-plugin-album-schema-card.js` is at 989 of 1000 lines, so it must not grow. Put
the gesture in a new fragment, `src/241yg-plugin-album-schema-walk-by.js`, and list it
in `src/fragments.json` right after `241yf-plugin-album-schema-field-jump.js`. Use the
241yf pattern (`Object.assign(AlbumSchemaCardModal.prototype, { … })`) and the 241yb
pattern for wrapping prototype methods (`const origKeyDown = proto.schemaOnKeyDown`):

- `schemaWalkEligible(field)`, `schemaToggleWalkSelected(event)`.
- Wrap `schemaAction` so `"toggle-walk"` routes to `schemaToggleWalkSelected` and every
  other action goes to the original.
- Wrap `schemaOnKeyDown` so it **calls the original first**. Handle `w` only if the
  original did not `preventDefault` and all the plain-browsing conditions above hold.
  This ordering lets Move-to hint mode keep `w` as a gap badge and keeps `w` typing
  normally inside inputs and the Emoji Slot.

241yc is at 963 lines. The hint, action, and pill additions must keep it at or
below 1000. If they don't fit, move the new helpers into 241yg.

### Docs

Edit `docs/albums.md` in bob-plugins; the bob-cli mount copy is gitignored and
regenerated, so don't edit it there. Specifically:

- Add `w` to the keyboard-first gesture list ("`w` stages walking records by the
  selected single-value choices field, or unsets it on the current walk field").
- Mention the `walks records` pill next to the grouping pills.
- Add the new All actions entry.
- In the existing `walk_by` paragraph, say the editor can now set it, and that the
  preview lists the re-planned walk lines before Enter.

Keep the `index_group_by` guidance: there is still no update op for it, so pairing an
outline album's index with its walk stays a YAML edit. Run `npm run docs:check`.

## Tests

1. Create `scripts/test-ledger-tools-album-schema-walk-by.cjs` and register it in
   `package.json` `test:unit` right after
   `scripts/test-ledger-tools-album-schema-field-jump.cjs`. Reuse that test's harness
   (the shell test is at 932 lines, so don't grow it). Cover:
   - `w` on an eligible field with `walkBy` null calls `setDraft` with exactly
     `[{ op: "walk_by.set", field: "section" }]`. The fake runner's dry run then enables
     Enter, and apply sends that same envelope.
   - `w` on the current walk field queues `field: null`.
   - `w` on a text field and on a `list: true` choices field: no `setDraft`, no spawn,
     teaching announcement.
   - `w` is inert in an input, with a stage open, with a modifier, while stale or busy,
     and when the report lacks `record_walk_groups_v1`. In Move-to hint mode `w` still
     drops at its gap badge.
   - The `walks records` pill paints only on the walk field, in both the editor and the
     Schema cabinet. The hint strip and All actions show the entry only on eligible
     rows, with the correct walk-by / stop-walk labels.
   - Undo after a successful apply previews the fake report's `inverse_ops` unchanged.
2. Add a set → Undo round trip to `scripts/obsidian-album-schema-writer-e2e.cjs` (runs
   with `BOB_BIN`; skipped without it). It should prove one commit per gesture, walk
   lines re-planned in the record files, and Undo restoring the original `walk_by` YAML
   slot.

## Validation

From the bob-plugins checkout: `npm run build`, `npm run build:check`, then `npm test`
(or at least the new and touched `node --test` files plus `npm run docs:check`). Then
run `bob plugins sync` as that repo's AGENTS.md requires, following its no-`-F` rules if
sync refuses. If a desktop Obsidian check is feasible, open an album with a choices
field, press `=` then `w` on that field, confirm the preview lists walk-line changes,
press Enter, and check that the album card's Records summary reads `· walks by <Field>`.

## Non-goals

- No bob-cli changes, and no new `index_group_by` update op.
- No walk picker inside the **Album details** stage. The row toggle covers set, change,
  and unset in one key, and a second editing surface for the same key would only drift.
- Repairing an invalid authored `walk_by` (for example, one that names a deleted field)
  stays a YAML edit (`y`), though `w` on any eligible field also overwrites it.
