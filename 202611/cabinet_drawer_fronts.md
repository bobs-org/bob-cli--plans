---
tier: tale
title: Cabinets as drawers with clear, quiet separation
goal:
  Every property-card cabinet reads as its own compartment, with tinted drawer fronts,
  joined trays, spacing instead of rules, and a whole-front click target, in light and
  dark.
size: medium
proposed_by: bbugyi200.athena.1ia
proposed_with: claude/opus
create_time: 2026-11-30 10:22:14
status: wip
---

# Cabinets as drawers: clear, quiet separation in the property-card stack

## Why

Bryan's Area Card screenshot (abby, 2026-11-30) shows the cabinet stack (Projects,
Notebooks, Albums, Properties) reading as one run-on list:

1. **The dividers are almost invisible.** Each content cabinet is separated by a 1px
   `border-block-end` at 60% of `--background-modifier-border`. On the accent-tinted
   card fill it nearly disappears (`plugins/bob-ledger-tools/styles.css`, the "Cabinets
   (bob-cli-qq chrome)" block near the end of the file).
2. **The rule weights are inverted.** The strongest lines sit _around_ Properties, not
   between content cabinets. The Properties panel is also a `.bob-property-card-foot`,
   so it inherits the legacy foot rule
   `border-top: 1px solid var(--bob-walk-ink, var(--text-muted))` (the "Shared
   property-card foot row" block). Stacked under the previous panel's hairline, that
   paints a **double rule** above Properties. The link-walk floor's hairline sits right
   under it.
3. **Headers do not look like headers.** Header rows and body rows start at the same
   left edge with similar weight and size. The notebook title "About Abby" (bold) reads
   as a peer of "Notebooks". Nothing shows where an open cabinet's contents end and the
   next cabinet begins, apart from the near-invisible hairline.

## Design: drawer fronts and trays

The stack is a chest of drawers. The design uses fill and spacing, not rules. Common
region is a far stronger grouping cue than a line, and it holds up on every species'
tint.

- **Drawer front (every cabinet head).** Each `.bob-cabinet-head` becomes a full-width
  rounded band filled with the card accent at a fixed step over the card's own fill:
  `color-mix(in srgb, var(--bob-property-card-accent) var(--bob-cabinet-front-mix), transparent)`.
  That step matches the card-vs-page tint step already proven visible. It stays visible
  on every species: tints run from 0% to 12%, and the neutral card's accent is
  `--text-muted`, so its fronts are a quiet gray. A closed cabinet is exactly one front
  with all four corners rounded.
- **Tray (open cabinet body).** An open cabinet's `.bob-cabinet-drawer` gets a fainter
  accent fill (`--bob-cabinet-tray-mix`) joined directly under its front, with no gap
  and no rule. The front's bottom corners square off and the tray's bottom corners
  round, so front plus tray read as **one compartment**. The tray ends where the
  contents end. Body content's left edge aligns with the front's chevron.
- **Spacing does the separating.** Drawers stack with a small uniform gap
  (`--bob-cabinet-gap`) of bare card fill between compartments. **No panel paints a
  border**, and the stack loses its top hairline because the first front is the
  boundary. A wider gap (`--bob-cabinet-role-gap`) sits at each role boundary (content →
  config → properties, from `PROPERTY_CARD_CABINET_KINDS[kind].role`). Properties
  therefore reads as the card's own foot, set apart from the child catalogs above it.
  This is quieter and more honest than today's dark rule.
- **The whole front is the handle.** A front looks like a pull, so clicking anywhere on
  it that is not one of its own controls toggles that cabinet. The chevron, noun,
  summary, meta text, a span-only attention chip, empty space, and the invisible keycap
  all count. The front gets `cursor: pointer` and `user-select: none`. Its hover tint
  steps up to `--bob-cabinet-front-hover-mix`, except while the pointer is over one of
  the front's own controls (action buttons, `Sync`, `+ project`, a button lint chip,
  links). The existing toggle `<button>` stays the one focusable, accessible control.
  Its `:focus-visible` ring moves to the whole front
  (`.bob-cabinet-head:has(.bob-cabinet-toggle:focus-visible)`) so it outlines the drawer
  rather than a sub-rectangle.
- **Typography stays calm.** The noun stays semibold `--text-normal` in mixed case and
  the summary stays muted. The band carries the hierarchy, so no uppercase kicker style
  or new colors are added. Fronts must stay quieter than the card's title block.

### Tokens (defined on `.bob-property-card`, retuned for dark)

| Token                           | Light    | `.theme-dark` | Notes                         |
| ------------------------------- | -------- | ------------- | ----------------------------- |
| `--bob-cabinet-radius`          | `6px`    | same          | Inside the card's 8px radius  |
| `--bob-cabinet-gap`             | `0.35em` | same          | Between same-role drawers     |
| `--bob-cabinet-role-gap`        | `0.8em`  | same          | content → config → properties |
| `--bob-cabinet-front-mix`       | `9%`     | `12%`         | Accent over card fill         |
| `--bob-cabinet-front-hover-mix` | `14%`    | `18%`         | Front hover                   |
| `--bob-cabinet-tray-mix`        | `3.5%`   | `5%`          | Open body                     |

These are starting values. Tune them only inside ±3 percentage points, and only from the
screenshot review below. Keep the front step clearly stronger than the tray step in both
themes.

### Fallbacks and states (must all hold)

- **Forced colors.** Fills vanish, so the front gets `1px solid CanvasText`. An open
  tray gets the same border with no top edge, so compartments stay outlined. The focus
  ring uses `Highlight`, extending the existing forced-colors block.
- **Reduced motion.** The new background-color transition on fronts joins the existing
  `prefers-reduced-motion` block (`transition: none`).
- **Armed `-` pick.** Lit keycaps, the footer overlay, and the digits are unchanged and
  still sit inside the front's trail.
- **Narrow panes (420px, container queries).** Fronts stay single-line, the summary
  still truncates with an ellipsis, and nothing clips. The existing
  `cabinet-heads-left-aligned-single-line` acceptance check must keep passing. The
  chevron stays within 8px of the toggle's left edge.
- **Open/close animation.** The tray grows and shrinks inside the existing
  `grid-template-rows` transition. A closed drawer must paint nothing: its fill sits on
  a 0-height box and its padding stays on the inner element only when open, as today.
- **Link-walk floor.** It is untouched. It keeps exactly one hairline above it and
  nothing in the stack paints another (`decisions:tree-notes-walk-sibling-rings`: the
  rail is the card's floor, below every cabinet).
- **Absorption and fail-open are untouched.** The change is presentation plus a pointer
  convenience. Stored callouts, claims, fingerprints, and every fail-open path behave
  exactly as before (`decisions:cabinets-absorb-catalogs-at-render-time`).

## Implementation (all in the `bob-plugins` linked repo)

Open `bob-plugins` with `/sase_repo` and read its `AGENTS.md`. `bob-ledger-tools` uses
the fragment build: edit `src/`, run `npm run build`, and never hand-edit `main.js`.

1. **CSS: `plugins/bob-ledger-tools/styles.css`.** Edit the cabinets chrome block near
   the end of the file.
   - Add the tokens on `.bob-property-card`, with dark overrides under
     `.theme-dark .bob-property-card`.
   - Stack: `display: flex; flex-direction: column; gap: var(--bob-cabinet-gap)`,
     `margin-block-start` about `0.65em`, and no `border-block-start`.
   - Panels: remove `border-block-end` and the `:last-child` override. Add a
     role-boundary rule: a panel whose `data-cabinet-role` differs from its previous
     sibling's gets extra `margin-block-start` so the total equals
     `--bob-cabinet-role-gap`. Enumerate the content→config, content→properties, and
     config→properties pairs with `+` selectors.
   - Properties inside the stack: neutralize the legacy foot rule with
     `margin-top: 0; border-top: 0; padding-top: 0`, using a selector more specific than
     `.bob-property-card .bob-property-card-foot`, for example
     `.bob-property-card .bob-property-card-cabinets > .bob-cabinet-panel[data-cabinet-kind="properties"]`.
     Leave the foot rule itself alone for any non-stack use.
   - Front: background, radius, horizontal padding about `0.45em`, `cursor: pointer`,
     `user-select: none`, and a short background-color transition. When open, square the
     bottom corners with
     `.bob-cabinet-head:has(> .bob-cabinet-toggle[aria-expanded="true"])`. The hover
     tint applies to the whole front, but not while one of the front's own non-toggle
     controls is hovered. Drop the toggle's own hover fill; the action-button hover
     stays.
   - Focus: move the ring from the toggle to the front, keeping
     `2px solid var(--interactive-accent)` with a small offset that fits inside the gap.
   - Tray: `.bob-cabinet-drawer[data-open="true"]` gets the tray fill and bottom radii.
     The open inner padding becomes about `0.4em 0.6em 0.55em` so body text lines up
     with the chevron.
   - Extend the existing reduced-motion and forced-colors blocks as described under
     Fallbacks.
   - Update the block's header comment to describe the drawer grammar.
2. **Role attribute: `src/240wl-plugin-cabinet-stack.js`.** In
   `propertyCardCabinetsAssemble`, where ordered panels are appended to the stack, stamp
   each panel with `data-cabinet-role = PROPERTY_CARD_CABINET_KINDS[kind].role`. That
   covers provider panels, wrapped config folds, and the Properties foot in one place.
3. **Whole-front click: `src/240wk-plugin-cabinet-chrome.js`.** In
   `propertyCardCabinetBuildHead`, add one `click` listener on the wrapper. It ignores
   the event when any of these hold:
   - the event is `defaultPrevented`;
   - the target is inside the toggle button (otherwise one click toggles twice);
   - an interactive element sits between the target and the wrapper, bounded to the
     wrapper: `button`, `a`, `input`, `select`, `textarea`, `label`, `[role="button"]`,
     `[role="link"]`, `[contenteditable="true"]`, or a focusable `[tabindex]`;
   - a non-collapsed text selection is anchored inside the front;
   - the toggle is disabled.

   Otherwise it calls `button.click()`, so the one existing toggle path (`onToggle`,
   focus-on-close, provider bodies, and session state) runs unchanged. Do not add new
   focusable elements or roles.

4. **Unit tests: `scripts/test-ledger-tools-cabinets-chrome.cjs`.** Extend the fake DOM
   with click bubbling if needed, then add tests that prove:
   - an assembled stack stamps the right `data-cabinet-role` on content, config, and
     Properties panels;
   - a click on a non-interactive trail child (meta) toggles exactly once;
   - a click on the toggle itself toggles exactly once, with no double toggle from
     bubbling;
   - a click on an action button runs that action and does not toggle;
   - a click on the keycap toggles;
   - a disabled toggle never toggles.
5. **Real-Obsidian acceptance: `scripts/obsidian-cabinets-e2e.cjs` and its `-lib`.**
   - Add a `cabinet-stack-separation` probe on the `dev` threshold fixture, which mixes
     open Projects, Albums, and Prose with closed Notebooks and Properties. Run it in
     Live Preview and Reading, light and dark, at 420px and 1400px. It asserts:
     - every front has a non-transparent computed background and radius of at least 4px;
     - every open drawer has a non-transparent background and every closed drawer has 0
       height;
     - consecutive panels' boxes are at least 3px apart, and the gap before Properties
       is larger than the same-role gaps;
     - no panel and not the stack paints a top or bottom border width greater than 0;
     - on a card with the link-walk floor (for example the area fixture), the floor
       keeps exactly one 1px top border.
   - Add a `cabinet-front-click-toggles` check in Live Preview. Click the empty trail
     area of a closed content front: it opens (`aria-expanded` flips), the editor
     selection is unchanged, and no raw Markdown is revealed. Click again and it closes.
   - Add screenshots `stack-dev-{live,reading}-{light,dark}-{narrow,wide}` to
     `screenshotNeeds()`. Update the self-test's count assertion (currently 78) to
     match.
6. **Docs: `docs/cabinets.md` in bob-plugins.** Add a short "Look" section after "Kinds
   and order". It says that each cabinet is a drawer front and an open cabinet's body
   sits in a fainter tray under it, that spacing (not rules) separates drawers with a
   wider gap at role boundaries, that the whole front toggles on click while keys are
   unchanged, and that forced colors outline fronts and trays. Run `npm run docs:check`.
   bob-cli's `docs/reference/plugins/` is a git-ignored mount of this page, so do not
   edit it in bob-cli.
7. **Version and deploy.** Bump `plugins/bob-ledger-tools/manifest.json` by one minor
   version from whatever is current at implementation time, as a `feat`. Run
   `npm run build`, then `npm test`, then `bob plugins sync` following the AGENTS.md
   rules on sync refusals.

## Verification

- `npm run build:check`, `npm test` (it includes the offline
  `test-obsidian-cabinets-e2e.cjs` self-test), and `npm run docs:check` all pass.
- Run the real acceptance (`docs/develop/validation.md`, "Real-Obsidian Cabinets
  acceptance") with
  `xvfb-run -a node scripts/obsidian-cabinets-e2e.cjs -e /snap/obsidian/current/app/obsidian -r <report.json> -o <shots dir>`.
  Hand the long run to `/sase_monitor` if needed. Every pre-existing check must still
  pass, along with the new separation and front-click checks.
- **Visual review: required, not optional.** Open and look at `stack-dev-*` (all 8),
  `area-live-{light,dark}-wide`, `album-live-dark-narrow`, `bank-live-light-wide`,
  `ref-live-dark-wide`, `threshold-love`, `threshold-dev`, and the `forced-colors` shot.
  Each must pass all of these:
  1. You can tell where every cabinet starts and ends without reading text.
  2. Every open body clearly belongs to the front above it.
  3. There are no double rules and no dark lines inside the stack.
  4. Fronts are visible but quieter than the card title in both themes.
  5. At 420px nothing wraps or clips.

  Tune tokens only within the stated range, and record the final values and a one-line
  verdict per screenshot in the report's `visualVerdict` fields.

## Non-goals

- No change to cabinet order, defaults, thresholds, `-`/`_` keys, the armed pick,
  absorption, Sync, header summary or meta text, or the link-walk floor.
- No sticky headers and no nested scrollers.
- No memory or decision-record change. The cabinet glossary entry ("one header row …
  over a body that opens in place") stays true.
