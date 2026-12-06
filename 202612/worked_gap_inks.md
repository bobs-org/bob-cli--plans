---
tier: tale
title: Worked in green, Gaps in red across the Stats Strips
goal:
  Paint Worked and counted Gap Time in the capture panel's green and red inks on the Day
  strip and its family.
size: medium
decisions:
  period_strips:
    ask:
      Should week, quarter, year, and all-time Stats Strips wear the same Worked and
      Gaps inks?
    default: true
    why:
      The Stats Strip family shares identical tiers; one ink language keeps it one
      family.
    answer: true
  palette:
    ask: Which green and red should the strips paint?
    choices:
      mac:
        Capture panel's exact inks; Review closed marks join them so each strip has one
        green, one red
      theme:
        Obsidian's --color-green/--color-red; follows themes but differs from the panel
    default: mac
    why:
      The task asks to match the panel; Obsidian's light green is only 2.6:1 on white.
    answer: mac
  gaps_ink_record:
    ask:
      Should a new decisions strand record the two-ink rule (Worked green, counted Gaps
      red, identity inks not grades)?
    memory:
      - decisions
    default: false
    answer: false
proposed_by: bbugyi200.athena.1kf
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-06 07:56:08
status: wip
---

# Worked in green, Gaps in red: one ink language for the Stats Strips

## Goal

Vault task `^worked-gap-time` (`~/bob/bob.md`): "Make worked/gap time green/red,
respectively, in the day strip! This should match how we show worked/gap time as
red/green in the capture panel!" Today the Day strip paints WORKED `1h 05m` and GAPS
`35m` in plain `--text-normal`. Bob Mac Capture (`bob-mac-capture` commit `518f9fa`,
`Sources/BobMacCapture/CaptureDayMetricStyle.swift`) already paints the title row's
Worked figure in bold green and settled Gap Time, start-now costs, and channel gap
labels in red. This plan gives the Obsidian strips the same language, so the two
surfaces on one screen read as one instrument.

Governing decisions: `decisions:gap-time-is-read-from-the-ledger` (clients never
recompute Gap Time, so the ink keys off bob's reported value);
`decisions:idle-capture-shows-day-ribbon` and
`decisions:start-now-shows-the-gap-it-brackets` (the capture ribbon, the reference
surface); `decisions:mac-capture-is-a-thin-client` (the Mac app needs no change here).

## Design

### Principles

1. **Identity inks, not grades.** Green is the colour of Worked, and red is the colour
   of counted Gap Time. The ink is constant: it never escalates with size, never reacts
   to the typical line or its ▲/▼ mark, and never animates. Warning treatment (`◆`, `⚠`,
   orange) stays reserved for doubtful data, as `docs/gap-time.md` requires.
2. **The capture panel's rule, exactly.** A figure is inked only when bob reports a
   positive, finite minute value. Zero (`0m`), missing (`–`), not-tracked, and skeleton
   figures stay uncoloured. Today's provisional figures are inked because they are bob's
   counted values. The live open gap (`┄ +12m open`) never turns red, because it is not
   counted until a later session brackets it. That matches the Mac's neutral
   `┄ 23m open`.
3. **The ink sits on the figure only.** The uppercase head, the `typical` line,
   `◌ +… off-clock`, `┄ +… open`, `◦ N noted`, the coverage text, and the gap thread all
   stay neutral. The strip gets two coloured anchors rather than a coloured region.
4. **A stale frame never reads as live.** A cached frame after a failed refresh already
   steps back to `--text-muted`. It drops the ink as well.
5. **Colour is never the only carrier.** The WORKED and GAPS labels, aria-labels, and
   tooltips are unchanged. Forced-colours mode maps the inked figures to `CanvasText`.

### Anatomy

| Element                                                       | Today                           | After                                                                                                                                             |
| ------------------------------------------------------------- | ------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| WORKED numerals                                               | `--text-normal`                 | worked ink (green)                                                                                                                                |
| WORKED unit letters (`h`, `m`)                                | `--text-muted`                  | worked ink softened toward `--text-muted` (start at `color-mix(in srgb, <ink> 70%, var(--text-muted))`), still one step quieter than the numerals |
| GAPS numerals and unit letters                                | same as Worked                  | gaps ink (red), with the same softened units                                                                                                      |
| Day ribbon gap duration labels (`35m`)                        | `--text-muted`                  | gaps ink                                                                                                                                          |
| Gap hairline, noted-gap rings, open-gap tail, now tick, beads | unchanged                       | unchanged                                                                                                                                         |
| Hints, typical line, caption, ribbon legends                  | neutral                         | neutral                                                                                                                                           |
| Review closed met/missed marks, ribbon copy flash             | `--color-green` / `--color-red` | see palette below                                                                                                                                 |

### Palette

> [!decision] palette = mac The palette is the Obsidian twin of
> `CaptureDayMetricStyle.ink`:
>
> | Ink            | Light     | Dark      | Dark + `prefers-contrast: more` |
> | -------------- | --------- | --------- | ------------------------------- |
> | green (Worked) | `#248A3D` | `#30D158` | `#30DB5B`                       |
> | red (Gaps)     | `#D70015` | `#FF453A` | `#FF6961`                       |
>
> Measured on white, `#248A3D` is 4.4:1 and `#D70015` is 5.4:1. Both pass for the 24 px
> bold figures, and the red passes 4.5:1 for the 10 px ribbon labels. Obsidian's
> `--color-green` (`#08b94e`) is 2.6:1. So that each strip carries exactly one green and
> one red, retarget `.bob-day-strip-value-mark[data-mark="met"]` to
> `var(--bob-stats-green)`, `[data-mark="missed"]` to `var(--bob-stats-red)`, and
> `.bob-day-strip-ribbon-flash` to green. `pending` stays yellow. Without this, Worked's
> forest green would sit next to the check's emerald green and look accidental.

> [!decision] palette = theme `--bob-stats-green` and `--bob-stats-red` alias
> `var(--color-green)` and `var(--color-red)`, with no hex values, no `body.theme-dark`
> override, and no `prefers-contrast` block. The marks and the flash already use these
> variables and stay untouched.

## Implementation

Work happens in two repositories: **bob-plugins**, opened with `/sase_repo`, and **this
bob-cli repo**, for docs only. Read `bob-plugins/AGENTS.md` first. Edit the
`plugins/bob-ledger-tools/src/` fragments, keeping each at or below 1000 lines, then run
`npm run build`. Never hand-edit the generated `main.js`. **bob-mac-capture is not
touched**, because it already ships these inks.

### 1. Tone model (pure, from bob's numbers, never from display text)

- In `plugins/bob-ledger-tools/src/239-plugin-day-strip-model.js`, add one shared pure
  helper next to `dayStripMarkState`:

  ```js
  // The capture panel's day-metric inks: Worked wears green and counted Gaps
  // wear red, only for a positive, finite, reported minute value. Twin of Bob
  // Mac Capture `CaptureAgendaDayRibbon.gapsTone` and the title row's
  // `minutes > 0` Worked rule. Never reads `display`.
  function statsMetricTone(id, unit, value, quality) { ... } // → "worked" | "gaps" | null
  ```

  It returns `null` unless `id` is `worked` or `gaps`, `unit === "minutes"`, `quality`
  is not `missing` or `not_tracked`, and `value` is a finite number greater than 0.
  `warning` quality still inks, as the Mac inks partial days. The function must not
  throw.

- `dayStripBuildFact` adds
  `tone: statsMetricTone(metricId, unit, point && point.value, quality)`. Skeleton facts
  in `dayStripModel` get `tone: null`.

### 2. Paint

- `dayStripRenderFact` (`239-plugin-day-strip-render.js`) sets `data-tone="<tone>"` on
  the `.bob-day-strip-value` span only when `fact.tone` is set,
  `model.state === "ready"`, `!model.stale`, the value is not empty, and the value is
  not a mark. Nothing else in the DOM changes, including the text, runs, aria, and
  tooltip.
- Ribbon gap labels need no JavaScript. `.bob-day-strip-ribbon-label` only paints on
  bob-`labelled` closed gaps in full-size ribbons. Compact When rows draw no labels.

### 3. Styles (`plugins/bob-ledger-tools/styles.css`)

- Define the palette once as body-level custom properties, `--bob-stats-green` and
  `--bob-stats-red`, valued as the chosen palette branch above specifies. Head the block
  with a comment naming the twin, `bob-mac-capture`'s
  `Sources/BobMacCapture/CaptureDayMetricStyle.swift`, and stating that a change lands
  in both.
- Value rules: `.bob-day-strip-value[data-tone="worked"]` sets a local
  `--bob-stats-metric-ink: var(--bob-stats-green)` and
  `color: var(--bob-stats-metric-ink)`. The `gaps` rules do the same with red. The unit
  letters inside an inked value use the softened mix from the anatomy table, so their
  contrast stays at least 4.5:1.
- `.bob-day-strip-ribbon-label` takes `color: var(--bob-stats-red)`. Its background
  pill, padding, and size stay the same.
- Stale: `.bob-day-strip-stale .bob-day-strip-ribbon-label` returns to `--text-muted`.
  The existing stale value rule must still win if a `data-tone` ever leaks, so place the
  ink rules before it or check specificity.
- Forced colours: inked values and their units take `CanvasText`. The existing
  `GrayText` ribbon-label rule stays.
- Apply the chosen palette branch's rule for the Review closed marks and the flash.

### 4. Unit tests (node, the existing FakeNode harnesses)

- `scripts/test-ledger-tools-day-strip.cjs`:
  - tone matrix for `statsMetricTone`: worked/gaps positive, zero, negative, `NaN`,
    `missing`, `not_tracked`, `warning`, non-minutes unit, and another metric id;
  - a painted ready strip carries `data-tone="worked"` and `data-tone="gaps"` only on
    those two values;
  - zero-worked, no-span (`–`), skeleton, and stale strips carry no `data-tone`;
  - `reviewed`, `done`, `created`, and the `review_closed` mark never carry it;
  - text, aria-label, and tooltip are byte-identical to before.
- Add stylesheet assertions next to the existing `styles.css` reads: the palette
  properties carry the chosen branch's values (the exact hex per theme, or the theme
  aliases), a stale override exists for the ribbon label, and a forced-colours rule
  covers inked values.

### 5. Visual verification (Chromium preview harness)

- Extend `scripts/preview-day-strip.cjs` (and its template) with one new geometry or
  colour check, `(aa)`, in the style of checks `(s)` and `(x)`. In ready light and dark
  cells with positive values:
  - the WORKED and GAPS numerals compute exactly the palette ink for that theme;
  - their units compute a non-gray colour that contrasts at least 4.5:1;
  - the numerals contrast at least 3:1 against the strip background;
  - every ribbon gap label computes the red ink at 4.5:1 or better;
  - the open-gap hint computes the muted colour;
  - zero, missing, and skeleton values never compute either ink, and stale values
    compute the muted colour.

  Add the clause to the check legend string.

- Run the harness. Open the 540 px light and dark PNGs with the Read tool and look at
  them. The two figures should read as clear green and red anchors, the units as the
  same figure one step quieter, and nothing else on the strip should have gained colour.
  Tune only the unit mix if it looks muddy, and keep it at or above 4.5:1. All
  pre-existing checks `(a)`–`(z)`, including forced colours and reduced motion, must
  still pass.

### 6. Docs

- **bob-cli `docs/gap-time.md`**, under "Visual language and copy deck": the sentence
  "There is no red, no hatch, no shame, and no score." has been false for the capture
  panel since `518f9fa`. Rewrite it to state principle 1: Worked wears green and counted
  Gap Time wears red as identity inks, never a score; the thread stays bare and the open
  gap stays neutral. In the element table:
  - add `Worked figure` and `Gaps figure` rows (Obsidian: palette ink; Mac:
    `CaptureDayMetricStyle`; Terminal: plain);
  - change the `Labelled gap` Obsidian cell from `--text-muted` to the red ink.

  In the "Obsidian" surface paragraph, give the labels the red ink. Keep "Warning
  treatment is reserved for doubtful data, never for a long gap."

- **bob-cli `docs/stats.md`, `### Day strip`**: add the ink rule from principles 2–5 to
  the facts paragraph. Change "gaps are neutral hairlines labelled only where bob marks
  them `labelled`" so the labels wear the red ink.
- **bob-plugins `docs/bob-ledger-tools.md`**: make the same two updates in the Day strip
  and ribbon paragraphs. The bob-cli site's `docs/reference/plugins/` copy is assembled
  from this file at build time; do not edit it in bob-cli.
- Run `just docs-check` in bob-cli and `npm run docs:check` in bob-plugins.

### 7. Period strips

> [!decision] period_strips Week, quarter, year, and all-time Stats Strips get the same
> inks:
>
> - `periodStripBuildFact` in `239-plugin-period-strip-model.js` adds `tone` from
>   `fact.metric`, `fact.unit`, `fact.value`, and `quality`, and its skeleton facts get
>   `null`. The fragments share one script scope, so guard the call with
>   `typeof statsMetricTone === "function"`, as the period painter already does for
>   `dayStripValueRuns`.
> - `periodStripRenderFact` (`239-plugin-period-strip-render.js`) sets `data-tone` on
>   `.bob-period-strip-value` under the same gate: a ready, non-stale, non-skeleton
>   model and a non-empty value.
> - Add `.bob-period-strip-value[data-tone=…]` to the value, unit, and forced-colours
>   rules. The pooled coverage hint stays neutral.
> - Add the paint assertions to `scripts/test-ledger-tools-period-strip.cjs`. Add the
>   equivalent `(aa)`-style colour check to `scripts/preview-period-strip.cjs`, run it,
>   and look at its light and dark PNGs.
> - Add one sentence to the bob-cli `docs/stats.md` Day strip section and to the
>   period-strip passage of bob-plugins `docs/bob-ledger-tools.md`: period strips share
>   the inks.
> - Acceptance: the week note's strip shows the same two inks on WORKED and GAPS.

> [!decision] period_strips = no Period strips stay untouched, and `statsMetricTone` is
> used only by the Day strip.

### 8. Ship

- Bump `plugins/bob-ledger-tools/manifest.json`'s version following the repo's recent
  commits.
- Run `npm run build`, then `npm test` (it includes `build:check`), in bob-plugins.
- Run `bob plugins sync` to deploy to the vault. Follow AGENTS.md if sync refuses an
  overwrite.
- In bob-cli this is docs-only work. Never edit `Cargo.toml` versions or `CHANGELOG.md`.
- Leave the vault task `^worked-gap-time` for Bryan to close.

> [!decision] gaps_ink_record Before committing, author a new `decisions` strand,
> "Worked Is Green And Gap Time Is Red", with `/sase_memory_write`. Give it the claim
> (principles 1–2), why, cost, reopens-when, and evidence: this plan, the vault task,
> and bob-mac-capture `518f9fa`. Then republish with the skill's `memory init` step.

## Acceptance

- On today's daily note, WORKED shows its figure in green and GAPS shows `35m` in red.
  The ribbon's closed-gap labels are red, and `┄ +… open`, the typical lines, and the
  hairlines are unchanged. Light and dark themes both match the capture panel's inks.
- A day with `0m` worked or no span shows neutral figures. A stale frame shows muted
  figures. The skeleton is unchanged.
- Unit tests, the build check, the preview harnesses (including the new `(aa)` check),
  and both docs checks pass, and `bob plugins sync` reports the new version synced.

## Out of scope

- The Stats dash panels, `bob stats` terminal output, the Bank Badge, and lane and root
  hues.
- Any bob-mac-capture change. Its palette is the reference, and the CSS comment and
  `docs/gap-time.md` record the twin.
