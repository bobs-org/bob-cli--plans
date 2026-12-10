---
tier: tale
title: Fix -- / -1 for the Track Card Outline cabinet
goal:
  On a Track Card, `--` and `-1` really open and close the Outline cabinet, just as
  clicking its header does.
size: small
decisions:
  live_key_check:
    ask:
      Should the fix also add a real-Obsidian `--` / `-1` key check on a Track Card to
      the track acceptance suite?
    choices:
      add:
        A real Live Preview dash-pick probe guards Track Cards; acceptance runs a few
        seconds longer
      skip:
        Unit regression tests only; no real key coverage of the track Outline cabinet
    default: add
    why: The bug shipped because every track e2e opens Outline by clicking its header
    answer: add
proposed_by: bbugyi200.athena.1lw
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-10 07:48:02
status: wip
---

# Plan: Fix `--` / `-1` for the Track Card Outline cabinet

## Problem

Bob task `^fix-outline-track-cabinet` in `~/bob/bob.md`: on a Track Card (screen
recording `vid/20261210_073709.mp4`, track "Prompt language (macros)"), `-` arms the
cabinet pick and previews `- open Outline` with `1 Outline ▸ · 2 Tracks ▸`. Pressing `-`
(or `1`) then shows an "Outline opened" notice, but the Outline cabinet stays closed.
Both keys fail the same way.

## Root cause

All of this lives in the `bob-plugins` linked repo (open it with
`sase repo open bob-plugins`), plugin `bob-ledger-tools`.

- `--` and `-1` both end in `propertyCardCabinetPickToggleKind(view, kind)`
  (`src/240wm-plugin-cabinet-pick.js`), which calls the cabinet router
  `propertyCardCabinetToggle(view, kind)` (`src/240we-plugin-cabinet-toggle.js`).
- The router looks up the cabinet kind in `PROPERTY_CARD_CABINET_FOLD_KINDS`
  (`src/240wa-plugin-cabinet-model.js`: `album → schema`, `bank → setup`,
  `prose → outline`). Because `outline` maps back to the `prose` fold, the router sends
  **every** `outline` toggle to the prose fold registration
  (`propertyCardFoldKinds.get("prose").toggle`). Commit `9350c152` added that routing
  when the only Outline was the prose card's fold-owned one.
- Commit `7e0f311c` ("show the track Outline cabinet under Tracks") then registered the
  Track Card's Outline as a **content provider** under the same `outline` kind
  (`src/241tb-plugin-cabinet-records.js`, `src/241te-plugin-cabinet-track-records.js`).
  Its disclosure button carries `data-card-fold="outline"` (built by
  `propertyCardCabinetBuildProviderPanel` in `src/240wl-plugin-cabinet-stack.js`). The
  prose card's Outline button carries `data-card-fold="prose"`.
- So on a Track Card the router calls the prose fold's toggle with the track path. That
  only flips `proseNoteCardExpanded` for a path no prose card shows, then returns
  `true`. The pick reports "Outline opened", records a ladder step, and nothing
  repaints. Clicking the header works because the click goes straight to the provider's
  `onToggle`, which is why the e2e suites (which click the header) never caught it.

## Change

### 1. Route by the mounted control, not by the kind alone

In `propertyCardCabinetToggle` (`src/240we-plugin-cabinet-toggle.js`), a cabinet takes
the delegated-fold branch only if its mounted disclosure control (`extra.element`) names
a fold kind that `propertyCardCabinetKindForFold` maps to this cabinet kind. Concretely:

```js
const mountedFold = extra.element?.getAttribute?.("data-card-fold") || "";
const foldKind =
  mountedFold && propertyCardCabinetKindForFold(mountedFold) === kind
    ? mountedFold
    : null;
if (foldKind) {
  /* existing registration.toggle branch, unchanged */
}
```

Everything else falls through to the existing content-provider branch. That branch
clicks the mounted control and checks that `aria-expanded` actually flipped, so the
track Outline opens and closes through the same lifecycle as a header click. This keeps
the prose card's Outline (`data-card-fold="prose"`), album Schema (`album`), and bank
Setup (`bank`) on their fold registrations, unchanged. Update the comment above the
branch to say a fold is chosen by the mounted control, and why. The whole fix is this
function; do not change `PROPERTY_CARD_CABINET_FOLD_KINDS`, the kind table, or the
provider kind (the shared `outline` kind keeps the `cabinets.*.outline` config and the
`-1` numbering).

### 2. Unit regression tests

In `scripts/test-ledger-tools-cabinets-kit.cjs` (already in `test:unit`), add a test
beside "toggle router uses the provider state and the matching view mount". Use the
existing `cabinetRow(kind, foldKind)` / `cabinetView` fakes:

- **Track-shaped Outline** (`cabinetRow("outline", "outline")`, an `outline` provider
  registered with `H.propertyCardRegisterCabinetProvider`, and a spy `prose` fold
  registered with `H.propertyCardRegisterFoldKind`):
  `H.propertyCardCabinetToggle(view, "outline")` returns `true`, clicks the control
  once, flips `aria-expanded`, and never calls the prose fold spy.
- **Prose-shaped Outline** (`cabinetRow("outline", "prose")`, same spy): the toggle
  calls the prose fold spy once with the card path and never clicks the control.
- **Track Outline whose control does not flip**: the router returns `false`, so the pick
  can never claim "Outline opened" without repainting.

Clean up registrations and state the way the neighbouring tests do
(`propertyCardCabinetProvidersReleasePlugin`, the returned unregister functions,
`propertyCardCabinetStateResetForTests`).

If `scripts/test-ledger-tools-cabinets-keys.cjs` has a fixture that can mount a
provider-owned `outline` rung cheaply, also add a key-level case there: `-`, `-` and
`-`, `1` on a track-shaped stack open the Outline. Skip it if that needs new fixture
plumbing, because the kit test covers the router.

> [!decision] live_key_check = add In `scripts/obsidian-track-ui-e2e-acceptance.cjs`,
> add a dash-pick probe on `NESTED_ROOT` (which mounts both Outline and Tracks) in
> **Live Preview** (`owned(NESTED_ROOT, "live", …)`), the mode in the recording. In Live
> Preview, `-` arms only in Vim normal mode, so turn Vim on for this probe the way
> `scripts/obsidian-track-ui-e2e-ownership.cjs` does
> (`app.vault.setConfig("vimMode", true)`, waiting for the editor's Vim state), and
> restore the prior value afterward. Start from a closed Outline (click its header
> closed if a previous probe left it open). Dispatch real key events with the cabinets
> e2e `sendKey` shape (focus `view.editor.cm.contentDOM`; key `-`, code `Minus`, virtual
> key 189, text `-`). Assert: `acceptance-dash-pick-opens-outline-${theme}`: after `-`,
> `-`, the Outline panel's `button[aria-expanded]` is `"true"` and its
> `.bob-cabinet-drawer` has `data-open="true"`, and Tracks stays closed.
> `acceptance-dash-one-toggles-outline-${theme}`: after `-`, `1`, Outline is closed
> again (button and drawer agree). Wait about 1.1 s between the two gestures so the
> ladder's 1000 ms settle overlay cannot steer the second press. Record both probes in
> `report.probes`. Keep the suite's final vault-unchanged check passing (the pick never
> writes). Add one phrase about the dash pick to the `acceptance` bullet in
> `docs/track-card.md`.
>
> With `skip`, leave the e2e suite and that doc bullet alone.

### 3. Docs

In `docs/cabinets.md`, the "Rungs" paragraph says rungs include "delegated Schema,
Setup, and Outline". Make it say the prose card's Outline is the delegated fold, while
the Track Card's Outline is a content cabinet toggled through its own header. Keep the
edit to one sentence. Run `npm run docs:check`.

## Out of scope

- Do not edit `~/bob/bob.md` or the task. Bryan closes it.
- Make no `bob-cli` code changes. Do not touch `Cargo.toml` or `CHANGELOG.md`
  (`decisions:bob-cli-releases-ride-a-daily-train`). Fix-only bob-plugins commits leave
  the plugin manifest version alone (see recent `fix(...)` commits).
- Do not restyle the Outline, change ladder rules, or change cabinet numbering.

## Governing decisions

- `decisions:cabinets-absorb-catalogs-at-render-time`: cabinets are render-time,
  session-only view state. The fix changes only which toggle path a keyboard pick takes,
  and it writes nothing to the vault.
- `decisions:album-tracks-are-stored-projections`: track pages stay Bob-owned
  projections. The fix only reads them, and the acceptance suite's byte-unchanged check
  must keep passing.

## Verification

From the opened `bob-plugins` checkout:

1. `npm ci` if `node_modules` is missing or stale, then `npm run build` (never hand-edit
   `plugins/bob-ledger-tools/main.js`) and `npm run build:check`.
2. `node --test --require ./scripts/hermetic-bob-env.cjs scripts/test-ledger-tools-cabinets-kit.cjs scripts/test-ledger-tools-cabinets-keys.cjs scripts/test-ledger-tools-cabinets-ladder.cjs scripts/test-ledger-tools-cabinets-prose.cjs`
   passes, then the full `npm test`.
3. `npm run docs:check` passes.
4. Regression for the prose Outline: `npm run test:e2e:cabinets` still passes, including
   `threshold-sase-blog-contents-double-dash-opens-outline`.
5. With `live_key_check = add`:
   `BOB_BIN="$(command -v bob)" xvfb-run -a node --experimental-websocket scripts/obsidian-track-ui-e2e.cjs -e /snap/obsidian/current/app/obsidian --suite acceptance -r /tmp/track-outline-keys-report.json -o /tmp/track-outline-keys-shots`
   passes, including the two new checks. Confirm the new checks **fail** on the unfixed
   router: stash the `240we` change, rebuild, rerun, then restore.
6. `bob plugins sync` to deploy to the vault, following the AGENTS.md rules if sync
   refuses an overwrite. Then check the deployed
   `~/bob/.obsidian/plugins/bob-ledger-tools/main.js` contains the new router guard.

Done when `--` and `-1` on a Track Card open and close the Outline cabinet the way a
header click does, the prose card's `--` still opens its Outline, and all of the above
pass.
