---
tier: tale
title: "`--` opens Properties on a card with no other cabinet"
goal:
  On a property card with no rungs, `--` toggles the Properties cabinet, so `----` opens
  then closes it.
size: small
decisions:
  memory_glossary:
    ask:
      Should glossary:cabinet and glossary:property-card say `--` toggles Properties on
      a card with no rung?
    memory:
      - glossary:cabinet
      - glossary:property-card
    default: true
    corrects: a card with no rung consumes `--` without changing anything.
    answer: true
proposed_by: bbugyi200.athena.1ij
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-01 09:56:20
status: wip
---

# `--` opens Properties on a card with no other cabinet

## Goal

On a property card with no rungs, `--` now opens a closed Properties cabinet. A rung is
a numbered cabinet or the details fold. Today `--` already closes an open Properties
cabinet, so on these cards `--` becomes a Properties toggle and `----` is exactly open,
then close.

The screencast (`~/tmp/screencasts/20261201_092041.mp4`) shows the bug. On today's day
card (`Tue, Dec 1, 2026`), Properties is the only cabinet and it is closed. Typing `--`
does nothing. Only hovering the row reveals that `-0` is the working key.

## Root cause

The `--` ladder resolver is `propertyCardCabinetLadderPlan` in
`plugins/bob-ledger-tools/src/240wo-plugin-cabinet-ladder.js`, in the `bob-plugins`
linked repo. Open that repo with `/sase_repo`; it is not this checkout. The resolver has
five rules. Rule 2, "No rungs → nothing", returns
`{ action: "none", reason: "no-rungs", signature: "none:none" }` whenever Properties is
closed and the snapshot has no rungs. Day, week, quarter, and year cards never have
rungs (`docs/cabinets.md`: "Day through year cards have no rungs"). Neither does any
other card whose only cabinet is Properties. So on all of these cards, `--` is a
deliberate no-op. That rule came from the closed epic `bob-cli-sa`
(`plan:202611/cabinet_minus_zero_dash_ladder.md`, rule 1: "`--` never opens Properties;
`-0` does that"). This plan narrows that rule. `--` still never opens Properties while
any rung exists.

The pick preview, the `--` executor, and the **Step card cabinets** command all call
this one resolver, so one rule change moves all three together.

## Governing decisions

- `decisions:bob-cli-releases-ride-a-daily-train`: the bob-cli side of this plan changes
  only memory strands and regenerated docs. Do not edit the `Cargo.toml` version or
  `CHANGELOG.md`.
- No decision record governs the `--` ladder rules. They live in bob-plugins
  `docs/cabinets.md` and the `bob-cli-sa` epic plan, which this plan amends.
  `decisions:cabinets-absorb-catalogs-at-render-time` is unaffected: nothing here
  touches absorption, writes the vault, or spawns bob.

## New ladder rule 2

Replace rule 2 in `propertyCardCabinetLadderPlan`. Rules 1, 3, 4, and 5 stay
byte-identical.

1. **Properties open → close Properties.** Unchanged.
2. **No rungs → open Properties.** This rule applies when Properties is closed, the
   snapshot has no rungs, and `snapshot.properties` is non-null (the Properties foot is
   toggleable). Return:

   ```js
   { action: "open", kind: "properties", number: null, noun: "Properties",
     heading, reason: "no-rungs", signature: "open:properties" }
   ```

   `heading` is the incoming heading, passed through unchanged, just as rule 1 passes it
   through. Properties never steers the heading. If `snapshot.properties` is null and
   there are no rungs, keep today's `action: "none"` / `signature: "none:none"` result.
   That defensive case cannot arm a pick, because `propertyCardCabinetCanRoute` refuses
   it. Only the palette Step command can reach it.

3. through 5. Unchanged. A details-fold card still has exactly one rung, so details-only
   cards (notebook, record, ref, and similar) keep stepping their fold. They never reach
   Properties through `--`.

Also update the resolver's header comment and the comment above the rules. They still
say "five rules", which stays true, but the rule 2 wording changes.

### What falls out with no further code

Check each of these in tests. Change code only where a check fails:

- **Footer overlay.** `propertyCardCabinetPickFooterPayload` already handles a
  Properties target. The lead becomes `[-] open Properties` (not muted), and the
  `0 Properties` chip gets `target: "open"`. The aria-live text becomes
  `Cabinets. Minus opens Properties. 0 Properties, closed. Escape cancels.`
- **On-card paint.** The Properties foot is a `.bob-cabinet-panel` with
  `data-cabinet-kind="properties"`, and `propertyCardCabinetPickPaintRoots` includes it
  as a paint root. So `propertyCardCabinetPaintPick` sets `data-cabinet-next="open"` and
  inserts the `-` **open** verb tag. The existing CSS gives it the dashed accent ring.
- **Executor.** `propertyCardCabinetPickExecuteStep` takes the
  `plan.kind === "properties"` branch: it requires `effective.properties.open` to be
  false, then toggles through `propertyCardCabinetToggle(view, "properties")`. The
  intent check and promise check behave as they already do for `close:properties`.
- **Ladder memory.** `propertyCardCabinetLadderRecord` already records nothing for
  `properties`, and `Observe` ignores Properties. No settle overlay is needed:
  Properties open state lives in the synchronous per-path map that
  `propertyCardFootIsOpen` reads, so a fast `----` reads the new state at once. Prove
  this with the `----` test below. Do not assume it.

### Step card cabinets notice

`propertyCardCabinetStep` (in
`plugins/bob-ledger-tools/src/240wm-plugin-cabinet-pick.js`) now opens Properties on a
card with no rungs, and `propertyCardCabinetPickAfterToggle` already shows
`Properties opened` for it. The no-op branch is now reachable only on a card with
neither a Properties foot nor a rung. There its Notice,
`No other cabinets — -0 toggles Properties`, points at a key that cannot work. Change
that Notice to `No cabinets to step`.

The muted `[-] no other cabinets` lead in `propertyCardCabinetPickFooterPayload` stays
as the defensive rendering for a `none` plan. Leave the walker-footer renderer fixtures
that exercise muted leads unchanged: `scripts/test-ledger-tools-walker-footer.cjs`
`TODAY_CABINETS_*` and `scripts/preview-walker-footer.*` `noopLead`. They test the
generic overlay renderer, not the resolver.

Update the comment above `propertyCardCabinetRoute`: "`--` is the single ladder step;
`-0` owns the Properties toggle." It should say that `--` also toggles Properties on a
card with no rungs.

## Tests (bob-plugins)

Edit `src/` fragments only. Run `npm run build` to regenerate
`plugins/bob-ledger-tools/main.js`, and never hand-edit `main.js`. Keep each hand-edited
fragment at or under 1000 lines.

- `scripts/test-ledger-tools-cabinets-ladder.cjs`
  - Rewrite `details rung alternates; no rungs gives none or closes Properties`. It
    should assert that, with no rungs and Properties closed, the plan is
    `open`/`properties`/`no-rungs`/`open:properties` with heading null, `up`, and `down`
    each passed through unchanged. With Properties open, the plan still closes it. With
    no rungs and `properties: null`, the plan is `none`/`none:none`. Rename the test to
    match. Keep the details-rung assertions.
  - Extend the exhaustive sweep to include N=0 (Properties open or closed × every
    heading), and assert the new rule 2. Update the sweep's title.
- `scripts/test-ledger-tools-cabinets-keys.cjs`
  - Rewrite
    `a details-only card exposes -- as its rung, while a property-only step is a no-op notice`.
    Keep the details-only half. For a properties-only `fixture([])`, assert:
    - Arming pushes lead `{ key: "-", verb: "open", noun: "Properties", muted: false }`,
      and the `0` chip has `target: "open"`.
    - The Properties foot panel has `data-cabinet-next="open"`.
    - `--` opens Properties (`propertyCardFootIsOpen(path) === true`) and disarms.
    - A second `--` closes it again, so four dashes are exactly two steps.
    - `propertyCardCabinetLadderGetEntry(path)?.heading` is still null.
    - `propertyCardCabinetStep` opens Properties with the Notice `Properties opened`.
  - Add a properties-less, rungless case, `fixture([], { properties: false })`.
    `propertyCardCabinetRoute` returns false, and `propertyCardCabinetStep` shows
    `No cabinets to step`.
- `scripts/obsidian-cabinets-e2e.cjs` and `scripts/obsidian-cabinets-e2e-lib.cjs`
  - The live family loop is already generic. Add an explicit assertion for the rungless
    families (day, week, quarter, and year; mark them in `FAMILY_LADDER_SPECS`). The
    armed target must be `{ kind: "properties", verb: "open" }`. The first `--` must
    leave `propertyExpanded === true`, and the four-dash second step must close it.
  - `previewAgrees` reads `target` from panels inside `.bob-property-card-cabinets`. If
    a temporal card's Properties foot sits outside that stack, the probe's `target` must
    fall back to the `[data-cabinet-kind='properties']` element's `data-cabinet-next`
    and `.bob-cabinet-next` tag. Otherwise the new preview reads as a mismatch.
  - Keep the offline self-test (`scripts/test-obsidian-cabinets-e2e.cjs`) passing.

## Docs (bob-plugins)

- `docs/cabinets.md`
  - Rule 1: drop "`--` never opens Properties; `-0` does that." Say instead that `--`
    opens Properties only on a card with no rungs.
  - Rule 2: rewrite it as **No rungs → open Properties**, and say that on such a card
    `--` toggles Properties and `----` is open, then close.
  - Footer bullet: replace "On a card with nothing to step it reads
    `[-] no other cabinets`…" with the `[-] open Properties` lead and the ring on the
    `0 Properties` chip.
  - Reliability item 4: drop "and the no-op".
  - Commands: change the **Step card cabinets** no-op Notice text to
    `No cabinets to step`.
  - Add a two-row day-card trace (`--` → Properties opens; `--` → Properties closes)
    after the area-card worked trace.
- `docs/intention-card.md` (around line 106): replace "`--` is a no-op while Properties
  is closed, because day and period cards have no extras". The new text: `--` toggles
  Properties too, because day and period cards have no other rungs.
- `docs/develop/validation.md` (the `--` ladder sentence near line 968): note that
  rungless temporal cards step Properties.
- Run `npm run docs:check`.

## Memory and generated docs (bob-cli, this checkout)

> [!decision] memory_glossary In `sase/memory/glossary/cabinet.md`, replace "a card with
> no rung consumes `--` without changing anything." with: "a card with no rung uses `--`
> to toggle Properties." In `sase/memory/glossary/property-card.md`, replace "with no
> rung, `--` does nothing." with: "with no rung, `--` toggles Properties." Keep the rest
> of both strands.

When the decision is accepted, edit both strands through `/sase_memory_write`, then run
`sase memory init` and `just docs-gen`. Confirm that the only generated change is
`docs/reference/glossary.md`, then run `just docs-check`. Its known pre-existing
`json-outputs.md` budget failure is not caused by this change. A declined decision
leaves its strand alone. When no human reviewed the plan, record the skipped change with
`/sase_new_task` as a `memory` task bead.

## Verification

In bob-plugins:

1. `npm run build`, then `npm run build:check`.
2. Run the focused suites with `node --test --require ./scripts/hermetic-bob-env.cjs`:
   - `scripts/test-ledger-tools-cabinets-ladder.cjs`
   - `scripts/test-ledger-tools-cabinets-keys.cjs`
   - `scripts/test-ledger-tools-cabinets-chrome.cjs`
   - `scripts/test-ledger-tools-walker-footer.cjs`
   - `scripts/test-obsidian-cabinets-e2e.cjs`
3. `npm test`.
4. `npm run docs:check`.
5. If this host can run it, `npm run test:e2e:cabinets` (live Obsidian under
   `xvfb-run`). Confirm the new day, week, quarter, and year assertions pass. If it
   cannot run here, say so explicitly in the final report.
6. `bob plugins sync`. Follow bob-plugins `AGENTS.md` if the sync refuses an overwrite.

In bob-cli: `sase memory init`, `just docs-gen`, `just docs-check`.

Manual acceptance (Bryan, Live Preview Vim normal mode, on today's daily note with
Properties closed):

- `-` previews `[-] open Properties` and rings the Properties row.
- `--` opens Properties.
- `--` again closes it.
- `-0` still toggles Properties.
- On an area card with cabinets, `--` still opens rung 1 and never Properties.
