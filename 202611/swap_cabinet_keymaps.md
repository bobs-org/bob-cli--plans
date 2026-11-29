---
tier: tale
title: Swap the - and _ cabinet keys and add the -- close-or-open gesture
goal:
  On every Bob property card, `_` toggles Properties and `-` routes the cabinets above
  it. In the armed pick, `--` closes the topmost open cabinet, or opens cabinet 1 when
  none is open. Code, tests, keycaps, docs, and glossary all agree.
size: medium
decisions:
  double_dash_properties:
    ask:
      Should `--` leave Properties alone, so with only Properties open it opens cabinet
      1?
    choices:
      skip:
        "`--` only sees cabinets above Properties; with only Properties open it opens
        cabinet 1"
      count:
        "`--` closes Properties when it is the only open cabinet; the next `--` opens
        cabinet 1"
    default: skip
    why: Properties moves to `_`, so the `-` family stays about the cabinets above it
    answer: skip
  lone_cabinet_guard:
    ask:
      Should `--` toggle a lone cabinet or details fold exactly once instead of twice?
    choices:
      guard:
        "`-` still acts at once; a fast second `-` within 350 ms is swallowed once, like
        `==`"
      arm:
        One cabinet also arms the pick; a lone `-` does nothing until `-`, `1`, or Esc
      plain:
        Keep today's instant toggle; `--` on a one-cabinet card toggles twice and ends
        unchanged
    default: guard
    why: Keeps the one-press toggle and makes the `--` habit right on every card
    answer: guard
  memory_glossary_keys:
    ask:
      Should the glossary card and cabinet strands describe the swapped `-`/`_` keys and
      the new `--`?
    memory:
      - glossary:cabinet
      - glossary:property-card
      - glossary:prose-card
      - glossary:area-card
      - glossary:project-card
      - glossary:bank-card
      - glossary:notebook-card
      - glossary:record-card
      - glossary:ref-card
    default: true
    corrects: digit toggles that cabinet, `_` again picks `1`, `-` picks Properties, and
    answer: true
proposed_by: bbugyi200.athena.1i0
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-11-29 11:21:42
status: wip
---

# Plan: Swap the `-` and `_` cabinet keys and add `--`

This plan implements the vault task `^swap-cabinet-keymaps` ("Swap `-` and `_` cabinet
keymaps!") in `~/bob/bob.md` and its requirement: "`--` should close the top open
cabinet or (if no cabinets are open) open the bottom non-properties cabinet!"

Do not tick the requirement or close the task in the vault. Under
`decisions:task-reqs-are-met-with-their-task`, a req is met with its task and never
written as completed. Bryan closes the task himself.

## Repositories

- **bob-plugins** (linked repo; open it with `/sase_repo`:
  `sase repo open bob-plugins -r "<why>"`). Read its `AGENTS.md` first. Edit only
  `plugins/bob-ledger-tools/src/` fragments, run `npm run build`, and never hand-edit
  `main.js`. Every hand-edited fragment must stay at or below 1000 lines. After the
  change lands in the repo, run `bob plugins sync`. Follow `AGENTS.md` exactly if sync
  refuses: never pass `-F` on your own.
- **bob-cli** (this project): glossary memory strands and the generated
  `docs/reference/glossary.md` only. `docs/reference/plugins/*` and
  `docs/develop/plugins/*` are gitignored mounts of bob-plugins `docs/`. Edit those
  files in bob-plugins, never here. Do not touch `Cargo.toml` versions or
  `CHANGELOG.md`.

## Governing decisions

- `decisions:cabinets-absorb-catalogs-at-render-time`: toggling stays render-time,
  session-only view state. No vault write, no bob spawn, and stored callouts are
  untouched.
- `decisions:q-and-ctrl-bracket-mirror-esc`: the armed pick keeps cancelling on Esc,
  `q`, and Ctrl+`[` through the same path. Neither swapped key is a cancel key.

No decision record governs which key does what, and keymaps are out of scope for
decision records, so this plan writes none.

## Today's behavior

All of this lives in `plugins/bob-ledger-tools/src/`.

- `248m-plugin-schema-double-equals.js` → `handleSchemaDoubleEqualsKeydown`:
  - `-` builds the `properties-toggle` bare arm (`propertyCardCanToggleProperties` /
    `propertyCardToggleProperties`).
  - `_` builds the `details-toggle` arm (`propertyCardCabinetCanUnderscore` /
    `propertyCardCabinetUnderscore`).
  - Both pass through `propertyCardBareKeyGate`, which accepts Live Preview Vim normal
    mode only: no count, register, or operator, and an empty key buffer.
  - While a pick is armed, both keys `return` early so the pick's capture listener
    handles them.
  - The same file holds the `==` habit guard (`propertyCardEqualsGuardUntil`, 350 ms).
    Use it as the model for the new `-` guard.
- `240wm-plugin-cabinet-pick.js`:
  - `propertyCardCabinetUnderscore` toggles the details fold when there are 0 extras,
    toggles the one extra at once, and arms the numbered pick with 2 or more
    (`propertyCardCabinetPickArm`).
  - In `propertyCardCabinetPickOnCaptureKey`: a digit toggles that cabinet, `_` toggles
    cabinet `1`, `-` toggles Properties, and any other key disarms and passes through.
  - The footer text is `▤ Cabinets   <chips>   - Properties   esc`.
  - The notices read "Cabinets changed — press _ again".
- Numbering (`240wa` `propertyCardCabinetNumbering`) counts up from `1` just above
  Properties, so a higher number sits higher on screen.
  `propertyCardCabinetsInView(view)` (`240wd`) returns fresh
  `{ kind, number, open, element }` extras.
- Keycap and tooltip labels:
  - `240wk-plugin-cabinet-chrome.js`:
    - The Properties head has `restKey: "-"` and the tooltip `Toggle properties (-)`.
    - `propertyCardCabinetPaintPick` paints `"-"` on Properties while armed.
    - `propertyCardCabinetPaintRestKeys` paints `_` or `_<n>`.
    - The `aria-keyshortcuts` fallback is `"_"`.
  - `240wl-plugin-cabinet-stack.js`:
    - Provider panels have `restKey: "_"` and the tooltip `… cabinet (_)`.
    - The compact-fold title strip uses the regex `/\s*\(_\)\s*$/`.
  - `240s-plugin-property-card-fold.js`:
    - Keycap default `"_"`, `aria-keyshortcuts` `"_"`, default title
      `Toggle card details (_)`, and `restKey: "_"`.
  - `(_)` tooltips also appear in:
    - `249c-plugin-home-card-dom.js`
    - `249h-plugin-notebook-card-dom.js`
    - `249m-plugin-prose-note-card-dom.js`
    - `249r-plugin-ref-note-card-dom.js`
    - `241x-plugin-album-schema-dom.js`
    - `248b-plugin-bank-setup-dom.js`
    - `242j-plugin-record-sheet-dom.js`
  - `122-walker-footer-host.js` → `walkerFooterCabinetOverlayParts` parses the literal
    `- Properties` and returns `properties: { key: "-" }`.
- The palette commands `toggle-card-properties` and `toggle-card-details` carry no key
  in their IDs or names. Keep both unchanged.

## Target behavior

All of this applies in Live Preview Vim normal mode on a mounted card. The gate rules
stay identical, just moved between the two keys.

| Input                             | New behavior                                                                                        |
| --------------------------------- | --------------------------------------------------------------------------------------------------- |
| `_`                               | Toggle Properties: today's `-` arm, including its gate, its `canAct`, and disarming any armed pick. |
| `-`, no cabinet above Properties  | Toggle the card's details fold. Without one, Vim keeps `-`.                                         |
| `-`, one cabinet above Properties | Toggle that cabinet at once.                                                                        |
| `-`, two or more                  | Arm the numbered pick. Nothing toggles yet.                                                         |
| armed, digit `n`                  | Toggle cabinet `n`, unchanged. Out-of-range digits nudge `Choose 1–N`.                              |
| armed, `-` (that is, `--`)        | Run the close-or-open rule below.                                                                   |
| armed, `_`                        | Toggle Properties (today's armed `-`).                                                              |
| armed, Esc / `q` / Ctrl+`[`       | Cancel, unchanged.                                                                                  |
| armed, any other key              | Disarm and pass through, unchanged.                                                                 |

**The `--` rule.** Read fresh `propertyCardCabinetsInView(view)` state on the second
press. Bail out with today's disarm if the path no longer matches the pick's path.

1. If any numbered cabinet above Properties is open, close the open one with the highest
   number. That is the topmost open cabinet on screen.
2. Otherwise, open cabinet `1`, the bottom cabinet above Properties.

Route both cases through `propertyCardCabinetPickToggleKind`, so the "X closed/opened"
notice, scroll-into-view, and close-focus behavior all match digit picks. If the target
kind is gone, disarm and show "Cabinets changed — press - again". Repeated `--` closes
cabinets one at a time from the top down. Once every cabinet is closed, `--` opens
cabinet `1`.

> [!decision] double_dash_properties = skip Properties never counts as "the top open
> cabinet". With only Properties open, `--` opens cabinet `1` and leaves Properties
> open.

> [!decision] double_dash_properties = count When Properties is the only open cabinet,
> `--` closes Properties. When any cabinet above Properties is open, step 1 runs as
> written. When nothing is open, step 2 runs.

> [!decision] lone_cabinet_guard = guard When `-` acts at once (one cabinet above
> Properties, or the details fold), set a `-` guard deadline of 350 ms, using the same
> clock helper as `propertyCardEqualsNow`. A second unmodified, non-composing `-` before
> the deadline is consumed once and does nothing, so `--` toggles exactly once. Any
> other keydown clears the guard without being consumed. Arming the pick never sets the
> guard, because the pick owns the second `-`. Teardown resets the guard, as it does for
> the `=` guard.

> [!decision] lone_cabinet_guard = arm `-` arms the pick whenever at least one cabinet
> sits above Properties. With one cabinet, `--` and `-1` both toggle it. Update every
> "one extra toggles at once" comment, test, and doc line. The details fold (no cabinets
> above Properties) still toggles at once.

> [!decision] lone_cabinet_guard = plain No guard. Keep the immediate toggle. Document
> that on a one-cabinet card a single `-` already does what `--` does.

## Implementation (bob-plugins `plugins/bob-ledger-tools/src/`)

1. **Key routing (`248m`).**
   - Swap the two arms: `_` → `properties-toggle`, `-` → the cabinet route (keep the
     `details-toggle` reason string, or rename it to `cabinet-route`, and update the
     tests to match).
   - Keep the early return for both keys while a pick is armed.
   - Update the comment above the arms.
   - Add the `-` guard per `lone_cabinet_guard`. The plain `-` handler needs to know
     whether the route acted immediately or armed, so have the router return or expose
     that.
2. **Router and pick (`240wm`).**
   - Rename `propertyCardCabinetUnderscore` / `propertyCardCabinetCanUnderscore` to
     key-neutral `propertyCardCabinetRoute` / `propertyCardCabinetCanRoute`. The only
     callers are `248m`, the test-only exports in `374k-exports-cabinets.js`, and the
     unit tests named below. Update all of them.
   - In `propertyCardCabinetPickOnCaptureKey`, add the `--` rule for `-` and move the
     Properties toggle to `_`.
   - Fix both "press _ again" notices and the header comments.
   - Change the footer text to `▤ Cabinets   <chips>   _ Properties   esc`.
3. **Labels.**
   - Properties: keycap/rest key `_`, tooltip `Toggle properties (_)`, and the
     armed-pick keycap `_`.
   - Cabinets and details folds: rest keys `-` / `-<n>`, keycap default `-`, and
     `aria-keyshortcuts` `-`.
   - Change every `(_)` tooltip listed above to `(-)`, and update the compact-fold title
     strip regex to `/\s*\(-\)\s*$/`.
   - Change the walker-footer overlay parser and its returned Properties key to `_`.
   - Grep `src/` for any remaining cabinet- or Properties-key literal and comment. Leave
     unrelated `-`/`_` uses alone: bank category `-`, image zoom, prose-task IDs, and
     freshness/cancel marks.
4. Run `npm run build`. Check that every edited fragment is ≤ 1000 lines.

## Tests (bob-plugins `scripts/`)

- Update the unit tests that pin keys or labels:
  - `test-ledger-tools-cabinets-keys.cjs`
  - `test-ledger-tools-schema-double-equals.cjs`
  - `test-ledger-tools-property-card-fold.cjs`
  - `test-ledger-tools-walker-footer.cjs`
  - `test-ledger-tools-cabinets-chrome.cjs`
  - `test-ledger-tools-cabinets-prose.cjs`
  - `test-ledger-tools-property-card-passive-rendering.cjs`
  - `test-ledger-tools-album-schema-card-shell.cjs`
  - any other test the grep finds
- Add cases for:
  - `_` routes to Properties and `-` to the cabinet route, through the real keydown
    handler and gate.
  - Armed `--` with nothing open opens `1`.
  - With `1` and `3` open, `--` closes `3`, then `1`. The next `--` opens `1`.
  - Only Properties open, per the chosen `double_dash_properties` branch.
  - Armed `_` toggles Properties.
  - A stale target disarms with the new notice.
  - The chosen `lone_cabinet_guard` behavior: a fast second `-` swallowed once, an
    expired or other-key guard not swallowing, and arming never guarding (or the `arm`
    and `plain` equivalents).
  - Keycaps `_` (Properties), `-`, and `-<n>`, plus the armed Properties keycap.
- Update the real-Obsidian scripts that send these keys:
  - `obsidian-cabinets-e2e.cjs`, including the Prose/Outline pick. Replace the
    `double-underscore-toggles-number-one` and `armed-minus-toggles-properties` checks
    with `--` open-1, `--` close-top, and armed-`_`-Properties checks.
  - `obsidian-home-cards-e2e.cjs`
  - `obsidian-ref-card-acceptance-e2e-flows.cjs`
  - `obsidian-bank-ui-e2e-setup.cjs`
  - `obsidian-record-card-e2e.cjs`
  - `obsidian-card-foot-e2e.cjs`
  - `obsidian-album-ui-e2e.cjs`
  - any probe or helper (for example `obsidian-cabinets-e2e-lib.cjs`) that asserts
    keycap text or the footer string
  - Also grep for `sendKey`, `key: "_"`, and `key: "-"`. Leave `.acceptance/` history
    untouched.
- Update the `preview-*.cjs` fixtures that show keycaps.

## Docs

- **bob-plugins `docs/`.** Rewrite every cabinet and Properties key mention in
  `cabinets.md`:
  - Rename the `## The _ pick` section to fit `-` (no inbound anchor links exist).
  - Describe `--` and the chosen decision branches.
- Rewrite the same mentions in:
  - `area-and-project-cards.md`
  - `prose-card.md`: `--` replaces "`__` still toggling Outline". With Prose and
    Outline, `-1` toggles Outline and `--` follows the rule.
  - `notebook-card.md`
  - `ref-card.md`
  - `record-card.md`, including the key table and tooltips
  - `albums.md`
  - `intention-card.md`
  - `property-editor.md`
  - `bob-ledger-tools.md`: Setup is toggled by `-`
  - `bob-navigation-hotkeys.md`: "`-` toggles the drawer" becomes `_`
  - `develop/architecture.md`
  - `develop/validation.md`, to match the edited E2E steps
- Leave unrelated `-`/`_` docs alone: bank categories, image zoom, list markers, and
  block IDs.
- **bob-cli glossary.** Per `memory_glossary_keys`, use `/sase_memory_write`. Edit the
  listed `glossary:` strands (the selectors in that decision) so each states `_` for
  Properties, `-` for the cabinets above it (details fold when none), and the armed
  pick's digits, `--` rule, and `_`. Prose Card drops "`__` still toggles Outline", and
  Ref Card's `-` compacts while `_` opens the drawer. Then run `sase memory init` and
  `just docs-gen` (or `uv run --project tools/docs bob-docs gen`) to regenerate
  `docs/reference/glossary.md`.

> [!decision] memory_glossary_keys = no Leave the strands unchanged and file one
> `memory` task bead through `/sase_new_task` naming each strand and the stale key
> claims.

## Verification

1. In bob-plugins:
   - `npm run build:check`, `npm test`, `npm run validate`, and `npm run docs:check` all
     pass.
   - `node scripts/test-obsidian-cabinets-e2e.cjs` (offline fixture/probe check) passes.
2. Real-Obsidian cabinet acceptance on athena, per `docs/develop/validation.md`:

   ```bash
   xvfb-run -a node scripts/obsidian-cabinets-e2e.cjs \
     -e /snap/obsidian/current/app/obsidian \
     -r /tmp/cabinets-e2e.json -o /tmp/cabinets-e2e-shots
   ```

   - Every check passes.
   - Inspect the screenshots: header keycaps read `_` on Properties and `-` / `-<n>`
     above it, and the armed footer reads `_ Properties`.
   - This is a long run, so hand it to `/sase_monitor` if it may outlive the turn.
   - Also run `obsidian-card-foot-e2e.cjs` the same way, since it covers the Properties
     toggle.

3. Run `bob plugins sync` and confirm the vault reports `sync: synced` for
   bob-ledger-tools.
4. In bob-cli: `just docs-check` passes. `git status` shows only the glossary strands,
   the regenerated glossary page, and any `sase memory init` output.
5. Spot-check in the real vault (after sync) on an Area note with several cabinets:
   - `_` toggles Properties.
   - `-` arms the pick. `--` opens cabinet `1`. Opening `3` with `-3`, then `--`, closes
     `3`.
   - On a one-cabinet card, `--` follows the chosen `lone_cabinet_guard` branch.
