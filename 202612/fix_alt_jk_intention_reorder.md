---
tier: tale
title: Fix Alt+J/K intention reorder on macOS
goal:
  Alt+J/K in the Edit Intentions modal reorders the selected intention on macOS, matched
  by physical key.
size: small
decisions:
  property_editor:
    ask:
      Should the Property Editor's identical Alt+J/K move keys get the same macOS fix in
      this change?
    choices:
      fix:
        Also fix Property Editor Alt+J/K source moves; one more resolver line pair and
        two test asserts
      skip:
        Fix only the Intention Card editor; Property Editor Alt+J/K stays dead on macOS
    default: fix
    why: Same root cause, same plugin, same one-line fix; Bryan would hit it next
    answer: fix
proposed_by: bbugyi200.athena.1kd
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-06 07:32:38
status: wip
---

# Fix Alt+J/K intention reorder on macOS (`^fix-alt-j`)

## Problem

Bob vault task `^fix-alt-j` in `bob.md`: "Fix `<alt+j/k>` keymaps for moving
intentions!" The attached recording (`vid/20261206_072648.mp4`) shows the Day Card's
**Edit Intentions** modal on the Mac: Alt+J pressed three times on intention 1 does
nothing, plain `j` moves the selection to intention 2, then Alt+K does nothing. The
modal's own footer advertises `Alt+J/K reorder`.

## Root cause (confirmed by reading the code)

All work is in the linked **`bob-plugins`** repo (open it with `/sase_repo`; read its
`AGENTS.md`). Plugin: `plugins/bob-ledger-tools` (fragment build).

`intentionCardEditorKeyAction` in
`plugins/bob-ledger-tools/src/297c-plugin-intention-card-editor.js` resolves reorder
keys from `event.key` only:

```js
if (alt && (key === "j" || key === "J" || key === "ArrowDown")) return "reorder-down";
if (alt && (key === "K" || key === "k" || key === "ArrowUp")) return "reorder-up";
```

On macOS, Option rewrites `event.key` to the layout's Option character (Option+J →
`"∆"`, Option+K → `"˚"`; with Shift, `"Ô"` / U+F8FF), so neither branch matches and the
key falls through to `null`. On Linux `event.key` stays `"j"`, which is why the unit
test (`browse("j", { altKey: true })`) passes.

Every other Alt+J/K surface in the repo already matches the physical key via
`event.code` (e.g. `241y-plugin-album-schema-card.js:821`,
`248k-plugin-bank-setup-card.js:782`, `248ka-plugin-bank-setup-card-arrange.js:724`,
`241ye-plugin-album-schema-place.js:520`; `docs/albums.md` notes "matched by
`event.code` so nothing is typed"). The intention editor simply missed that pattern.
Nothing upstream swallows the event: `intentionOnKeyDown` and the navigation wrapper in
`297e-plugin-intention-card-navigation.js` pass Alt events through to the resolver.

The same defect exists in the Property Editor resolver, `propertyEditorKeyAction` in
`src/298g-plugin-property-editor-keys.js` lines 42–43 (`move-down` / `move-up`), which
is documented as Alt+J/K in `docs/property-editor.md`.

No accepted decision record governs these modal keymaps (roster checked); no bob-cli
code or contract changes.

## Changes

### 1. Intention Card editor resolver

In `src/297c-plugin-intention-card-editor.js`, inside `intentionCardEditorKeyAction`,
make the two reorder lines also accept the physical key, following the repo's existing
pattern:

```js
const code = event && event.code;
...
if (alt && (key === "j" || key === "J" || code === "KeyJ" || key === "ArrowDown")) return "reorder-down";
if (alt && (key === "k" || key === "K" || code === "KeyK" || key === "ArrowUp")) return "reorder-up";
```

Keep every other branch unchanged (plain `j`/`k` movement stays `event.key` based and
still requires `!alt`, so it cannot collide). Do not introduce a new shared helper;
inline `event.code` checks are the established convention.

### 2. Property Editor resolver

> [!decision] property_editor = fix

In `src/298g-plugin-property-editor-keys.js`, `propertyEditorKeyAction`, add
`|| event.code === "KeyJ"` / `|| event.code === "KeyK"` to the `move-down` / `move-up`
lines (42–43), leaving their `!ctrl && !meta` guards as they are.

(If `property_editor = skip`, leave this file and its test untouched.)

### 3. Tests (macOS-shaped events)

- `scripts/test-ledger-tools-intention-card-editor.cjs`, test "browse key dispatch
  follows the approved field-key table": add asserts that macOS Option events resolve,
  e.g. `browse("∆", { altKey: true, code: "KeyJ" }) === "reorder-down"`,
  `browse("˚", { altKey: true, code: "KeyK" }) === "reorder-up"`, plus a shifted pair
  (`"Ô"` / U+F8FF `""` with `shiftKey: true`). Also assert a plain
  `{ key: "j", code: "KeyJ" }` (no Alt) still resolves to `move-next`, so the code check
  cannot leak into unmodified keys.
- (`property_editor = fix`)
  `scripts/test-ledger-tools-property-editor-rename-reorder.cjs`, test "r and
  Alt+J/K/arrows map to rename and source moves…": add the same `"∆"`/`KeyJ` →
  `move-down` and `"˚"`/`KeyK` → `move-up` asserts.

### 4. Build, version, docs inventory

- `npm run build` to regenerate `plugins/bob-ledger-tools/main.js` (never hand-edit it).
- Bump `plugins/bob-ledger-tools/manifest.json` patch version (repo convention for
  fixes, e.g. commit `62a19581`), then run `node scripts/docs-inventory.mjs` to refresh
  the generated version rows in `docs/index.md` and `docs/bob-ledger-tools.md`.
- No keymap doc text changes are needed: `docs/intention-card.md` and
  `docs/property-editor.md` already document Alt+J/K; the fix makes them true on macOS.

## Verification

1. `npm ci` if `node_modules` is missing or stale.
2. Targeted:
   `node --test --require ./scripts/hermetic-bob-env.cjs scripts/test-ledger-tools-intention-card-editor.cjs scripts/test-ledger-tools-property-editor-rename-reorder.cjs`
   — confirm the new `∆`/`˚` asserts fail before the source change and pass after.
3. Full gate: `npm test` and `npm run docs:check` pass.
4. Deploy: run `bob plugins sync` (required after any bob-plugins change). If it refuses
   to overwrite another checkout's deploy, follow the bob-plugins `AGENTS.md` procedure
   (never pass `-F` on your own).
5. Confirm the deployed `~/bob/.obsidian/plugins/bob-ledger-tools/main.js` contains the
   `code === "KeyJ"` reorder check.

Bryan verifies interactively on the Mac (open the Day Card's Edit Intentions modal,
select intention 1, Alt+J moves it below intention 2, Alt+K moves it back); leave the
vault task `^fix-alt-j` open for him to close.
