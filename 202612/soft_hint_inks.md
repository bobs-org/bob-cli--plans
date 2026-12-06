---
tier: tale
title: Soft inks for the off-clock and open-gap hints
goal:
  On Day and period Stats Strips, the off-clock hint wears a soft green and today's
  open-gap hint a soft red — lighter siblings of the Worked and Gaps inks — reliably
  gated on bob's positive minutes, legible at 4.5:1, and synced to the vault.
size: medium
proposed_by: bbugyi200.athena.1kf.f0
proposed_with: claude/opus
create_time: 2026-12-06 10:13:00
status: wip
---

# Soft inks for the off-clock and open-gap hints

## Goal

On the Day Strip, WORKED `1h 35m` is green and GAPS `1h 00m` is red. Their hints are
still plain grey: `◌ +15m off-clock` under WORKED and `┄ +29m open` under GAPS. Bryan
wants each hint to use a lighter version of its figure's colour, so it reads as part of
that figure. Off-clock should be a lighter green or blue, and the open gap a lighter red
or orange.

This plan builds on the approved `plan:202612/worked_gap_inks.md`, which shipped in
bob-plugins commit `c2a8a686` (plugin 1.187.9). That plan kept the green and red
"identity inks" for counted figures only, and its rules stay in force. This plan adds
one rule: a hint for time the figure leaves out wears a soft version of that figure's
ink.

Governing decisions:

- `decisions:off-clock-pomodoros-count-apart`: Bob records off-clock time but keeps it
  out of Worked.
- `decisions:gap-time-is-read-from-the-ledger`: the open gap shows live, but it only
  counts once a later session brackets it. Clients never recompute it.
- `decisions:start-now-shows-the-gap-it-brackets`: the Mac capture panel shows today's
  open gap through its start-now projection, which is why the Mac stays out of scope.
- `decisions:bob-cli-releases-ride-a-daily-train`: the bob-cli side is docs only. Do not
  touch `Cargo.toml` versions or `CHANGELOG.md`.

## Design

### The rule: strong ink means counted, soft ink means "recorded but not counted"

| Figure (strong ink, unchanged) | Its hint (new soft ink)        | Meaning of the soft ink                                                                                            |
| ------------------------------ | ------------------------------ | ------------------------------------------------------------------------------------------------------------------ |
| WORKED, green                  | `◌ +15m off-clock`, soft green | Time Bob recorded and kept off the work clock. It is related to Worked but not part of it.                         |
| GAPS, red                      | `┄ +29m open`, soft red        | Gap Time that is not counted yet. Once the next session brackets it, those minutes move into the red figure above. |

The colours tell a continuous story. An open gap is soft red while it is live. When the
next `=` brackets it, it joins the strong red figure. Off-clock time is soft green
because it is time spent outside Worked. Both soft inks stay constant identity inks,
like the strong ones. They never escalate with size, never react to the typical line,
and never animate.

### Why lighter tints rather than blue or orange

I rendered both options with the real `styles.css`, at Day Strip sizes, in light and
dark mode:

- **Blue reads as a link.** A blue `+15m off-clock` looks like an Obsidian hyperlink. It
  also clashes with the blue root-parent hue in the legend directly below, so it could
  read as "bob's time".
- **Orange reads as a warning.** Orange, `--text-warning`, and the Mac's orange `◆` are
  reserved for doubtful data (`docs/gap-time.md`, "Doubtful data" row). An orange open
  gap would look like a data problem.
- **A tint needs no legend.** A lighter version of the figure's own hue is understood at
  a glance. A new hue would need explaining.

So off-clock gets a soft green and the open gap gets a soft red. Do not implement blue
or orange.

### Palette (exact colour values per theme, matching the existing identity-ink tokens)

| Token                    | Light     | Dark      | Dark + `prefers-contrast: more` |
| ------------------------ | --------- | --------- | ------------------------------- |
| `--bob-stats-green-soft` | `#4A7D51` | `#78C782` | `#82D48B`                       |
| `--bob-stats-red-soft`   | `#C34941` | `#ED8174` | `#EF958C`                       |

How these were derived (OKLCH):

- **Hue.** Each soft ink keeps the hue of its strong ink: about 147° for green and 27°
  for red.
- **Chroma.** Each has about 60–70% of the strong ink's chroma.
- **Light-mode lightness** is held at the 4.5:1 limit for small text. The Worked green
  `#248A3D` is already 4.40:1 on white. No lighter green can clear 4.5:1 at the hint's
  roughly 10 px size. So in light mode the softness comes from lower chroma, and from
  the hint's existing smaller size and 450 weight.
- **Dark-mode lightness** is equal to or above the strong ink, which gives a pale mint
  and a salmon.
- **No light high-contrast variant.** The strong inks have none either.

Contrast at rest:

| Ink        | Light, on `#FFFFFF` | Dark, on Obsidian `#1E1E1E` | Dark, on preview `#202124` | Dark high-contrast, on `#1E1E1E` |
| ---------- | ------------------- | --------------------------- | -------------------------- | -------------------------------- |
| Soft green | 4.83:1              | 8.17:1                      | 7.89:1                     | 9.32:1                           |
| Soft red   | 4.83:1              | 6.35:1                      | 6.13:1                     | 7.42:1                           |

### What gets the soft ink

The whole hint text gets one ink: glyph, number and word. It reads as a single soft
caption under its figure. I also tried tinting only the number, with the word left
muted. That looked heavier, which works against Bryan's request for something lighter.
Hint size, weight, spacing, text, aria-label and tooltip all stay the same.

These are the three hints that get a soft ink:

1. Day Strip WORKED hint `◌ +… off-clock`.
2. Day Strip GAPS hint `┄ +… open`. It appears on today only.
3. The `◌ +… off-clock` hint on week, quarter, year and all-time Stats Strips. Last time
   Bryan decided these strips share the strip inks.

### When a hint is inked (reliability)

- **The tone comes from bob's number, never from the displayed text.**
  - The off-clock tone applies when bob's off-clock minutes are finite and greater
    than 0. The existing hint gates already require this.
  - The open-gap tone applies when bob's `day_span.live.minutes` is finite and greater
    than 0. `┄ +0m open` stays muted.
- **Only ready, non-stale frames are inked.** A cached frame after a failed refresh
  keeps its hints, which is current behaviour, but shows them in `--text-muted`.
  - JavaScript leaves out `data-tone` on stale frames.
  - A CSS fallback mutes any `data-tone` that leaks onto a stale Day Strip hint.
- **Skeleton strips have no hints, so nothing changes there.**
- **Hover keeps the hue.** Today hover changes the hint from muted to `--text-normal`.
  An inked hint instead deepens to
  `color-mix(in srgb, <soft ink> 75%, var(--text-normal))` and keeps the existing hover
  background. That mix stays at least 5.3:1 on the hover background in both themes.
  Without it, the light soft inks would fall to about 4.1:1 on that background. Hover
  never switches to the strong ink, because strong green means Worked and strong red
  means counted Gaps.
- **The focus outline is unchanged.**
- **Forced-colours mode uses `CanvasText`.**
- **Colour is never the only signal.** The words "off-clock" and "open" carry the
  meaning without colour.

### What does not change, and why

- **Figures, units, typical lines and the noted-gap caption keep their colours.** The
  period-strip GAPS coverage hint also stays neutral; it is a ratio, not an open gap.
- **The day ribbon keeps its colours.**
  - Off-clock beads keep their root-parent hue, which identifies the root.
  - The open-gap thread, the now tick and the running bead's edge stay
    `--interactive-accent`, the "live now" colour.
  - Gap hairlines stay bare and labelled gap durations stay strong red.
  - A soft-red open thread would make the uncounted gap louder on the ribbon than
    counted gaps, which are grey hairlines. That is backwards.
- **The Mac capture panel is unchanged.**
  - It has no off-clock hint.
  - It shows today's open gap through the start-now projection
    (`decisions:start-now-shows-the-gap-it-brackets`). The projection's "adds" figure
    already wears strong red, because it is projected counted Gap Time.
  - The rare `┄ Nm open` fallback stays `.secondary`.
  - No Swift change, no macOS CI.
  - The soft tokens are Obsidian-only, and the CSS comment must say so.
- **The Stats Dash and terminal `bob stats` output are unchanged.**

## Implementation

There are two repositories:

- **bob-plugins** holds all the code. Open it with `/sase_repo` and read its `AGENTS.md`
  first.
- **This bob-cli repo** gets docs only.

In bob-plugins, edit the `plugins/bob-ledger-tools/src/` fragments, keeping each at or
below 1000 lines. Run `npm run build` and never hand-edit the generated `main.js`.

### 1. Tone helper (pure, from bob's numbers)

In `plugins/bob-ledger-tools/src/239-plugin-day-strip-model.js`, next to
`statsMetricTone`, add:

```js
// Soft hint inks: the off-clock hint wears Worked's soft green and today's
// open-gap hint wears Gaps' soft red, only for a positive, finite minute
// count reported by bob. Never reads `display`. Obsidian-only; no Mac twin.
function statsHintTone(kind, minutes) { ... } // → "off-clock" | "open-gap" | null
```

- It returns `null` for any other `kind`.
- It returns `null` when `minutes` is not a finite number greater than 0.
- It never throws.

### 2. Models

- **Day off-clock hint.** `dayStripOffClockHint` returns
  `{ display, offClock, tone: statsHintTone("off-clock", off) }`.
- **Day open-gap hint.** Where `dayStripModel` builds the GAPS `open-gap` hint from
  `ribbon.openHint`, add `tone: statsHintTone("open-gap", ribbon.openHint.minutes)`.
- **Period strips.** `periodStripBuildFact` (`239-plugin-period-strip-model.js`) adds
  `offClockTone`:
  - When `fact.offclock.value` is a number, use
    `statsHintTone("off-clock", fact.offclock.value)`. Guard it with
    `typeof statsHintTone === "function"`, as `statsMetricTone` is guarded there.
  - Otherwise use `null`.
  - The skeleton fact gets `offClockTone: null`.

### 3. Paint

- **Day Strip.** `dayStripRenderHint` (`239-plugin-day-strip-render.js`) sets
  `data-tone="<hint.tone>"` on the hint link node only when all of these hold:
  - `hint.tone` is set;
  - `model.state === "ready"`;
  - `!model.stale`.

  This applies to both the open-gap branch and the off-clock branch.

- **Period strips.** `periodStripRenderOffClock` (`239-plugin-period-strip-render.js`)
  does the same with `fact.offClockTone`, `model.state === "ready"` and `!model.stale`.
- **Nothing else changes in the DOM.** Classes, text, aria-label, title and activation
  stay byte-identical.

### 4. Styles (`plugins/bob-ledger-tools/styles.css`)

- **Tokens.** Add the two soft tokens to the existing "Stats Strip identity inks" block,
  using the palette table above:
  - `body` holds the light values;
  - `.theme-dark` holds the dark values;
  - `@media (prefers-contrast: more) { .theme-dark { … } }` holds the dark high-contrast
    values.

  Extend the block comment: the soft inks label time the figure leaves out (off-clock,
  the uncounted open gap). They are Obsidian-only, because the Mac shows no off-clock
  hint and covers the open gap with start-now.

- **Hint rules.**
  - `.bob-day-strip-hint[data-tone="off-clock"]` and
    `.bob-period-strip-hint[data-tone="off-clock"]` set a local
    `--bob-stats-hint-ink: var(--bob-stats-green-soft)` and
    `color: var(--bob-stats-hint-ink)`.
  - `.bob-day-strip-hint[data-tone="open-gap"]` does the same with
    `--bob-stats-red-soft`.
  - These rules must beat `.bob-day-strip-hint-open { color: var(--text-muted) }`, which
    sits later in the file. The attribute selector raises specificity, but confirm in
    the preview that it does.
- **Hover.** `.bob-day-strip-hint[data-tone]:hover` and
  `.bob-period-strip-hint[data-tone]:hover` set
  `color: color-mix(in srgb, var(--bob-stats-hint-ink) 75%, var(--text-normal))`. The
  existing hover background stays.
- **Stale.** `.bob-day-strip-stale .bob-day-strip-hint[data-tone]` sets
  `color: var(--text-muted)`, including on hover.
- **Forced colours.** In the existing `@media (forced-colors: active)` blocks, add
  `[data-tone]` hints for both strips with `color: CanvasText`.
- **No transitions or animation.**

### 5. Exports and the stylesheet contract

- **Exports.** `src/350-exports.js` is exactly 1000 lines. Add `statsHintTone` to the
  existing `dayStripMarkState, statsMetricTone,` line instead of adding a new line.
  Confirm `npm run build:check` passes.
- **Stylesheet contract.** `scripts/test-ledger-tools-stats-block.cjs` only allows a hex
  value on an allow-listed palette-token line. Extend its
  `stats-(?:orange|violet|green|blue|red)` alternation to accept an optional `-soft`
  suffix.
- **Reading Board slice.** The Reading Board stylesheet contract slices up to the
  `/* Stats Strip identity inks.` marker. Keep that marker text unchanged so the slice
  still ends there.

### 6. Unit tests (the existing FakeNode harnesses)

**`scripts/test-ledger-tools-day-strip.cjs`:**

- **Tone matrix for `statsHintTone`.** Cover:
  - each kind with a positive value;
  - 0, a negative value, `NaN`, `Infinity`, a string and `null`;
  - an unknown kind.
- **Rendering cases:**
  - A ready strip with off-clock minutes and an open gap paints `data-tone="off-clock"`
    on the WORKED hint and `data-tone="open-gap"` on the GAPS hint.
  - An open gap with `live.minutes: 0` paints no tone.
  - A stale strip keeps both hints but paints no tone.
  - The existing hint text, aria-label and title assertions stay unchanged.
- **Stylesheet assertions.**
  - The six soft hex values appear in the identity block.
  - The hover rule uses the 75% `--text-normal` mix.
  - The forced-colours block covers `[data-tone]` hints.

**`scripts/test-ledger-tools-period-strip.cjs`:**

- A ready week with a WORKED `offclock: { value: 190, display: "3h 10m" }` paints
  `◌ +3h 10m off-clock` with `data-tone="off-clock"`.
- Zero, missing and stale cases paint no tone.
- The GAPS coverage hint never carries a tone.

### 7. Chromium previews (visual and contrast checks)

**`scripts/preview-day-strip.cjs` and its template:**

- **Replace the current check.** Today the (aa) check fails unless the open-gap hint is
  muted. Replace that with a new check (ab):
  - On ready, non-stale light and dark cells, a toned off-clock hint computes the soft
    green.
  - A toned open-gap hint computes the soft red.
  - Both use exact RGB values from a new soft entry in `STATS_INK`.
  - Each is at least 4.5:1 against its opaque background.
  - Neither computes the strong green or strong red.
  - Stale cells' hints compute `--text-muted`.
- **Forced hover.** Using the existing `CSS.forcePseudoState` helper, force `:hover` on
  the today cell's open-gap hint and on an off-clock hint fixture. Each must stay
  non-grey (hue kept) and at least 4.5:1 against its hover background, and must not
  shift its box.
- **Forced-colours pass.** Add the new checks to the existing forced-colours pass's
  contrast filtering, as (aa) already is.
- **Matrix description.** Update the text in `matrixMarkdown`.

**`scripts/preview-period-strip.cjs` and its template:**

- Inject `offclock` on WORKED in one ready week fixture.
- Assert the soft green at 4.5:1 or better in light and dark.
- Keep the parser's `color(srgb …)` handling, which the last change added.

**Look at the screenshots.** At 540 px, in light and dark, check:

- the today cell, with an open gap and off-clock;
- an off-clock hint case;
- a period week.

Confirm that:

- each hint reads as a quieter sibling of the figure above it;
- the soft red never matches the strong red of the GAPS figure or the ribbon labels;
- the soft green never matches the WORKED figure.

### 8. Docs

Use `/sase_memory_read` on `docs.md` before editing `docs/` in bob-cli.

**bob-plugins `docs/bob-ledger-tools.md`:**

- In the Day Strip paragraph, after "WORKED is green; counted GAPS are red.", add that
  the off-clock hint is soft green and today's open-gap hint soft red.
- In the period paragraph, "Period strips share those inks" already covers the period
  off-clock hint.
- The assembled plugin reference sits at bob-cli's 6000-word docs-check cap, which the
  last change hit. Keep the net word change at zero or below by tightening nearby
  sentences in the same section.

**bob-cli `docs/gap-time.md`, "Visual language and copy deck":**

- Replace "The thread stays bare and the open gap stays neutral." with the
  strong-versus-soft rule: counted figures wear strong inks; the off-clock and open-gap
  hints wear soft inks of the same hue; the thread stays bare.
- Add two table rows, "Off-clock hint" and "Open-gap hint":

  | Column   | Off-clock hint                       | Open-gap hint                                    |
  | -------- | ------------------------------------ | ------------------------------------------------ |
  | Obsidian | `--bob-stats-green-soft`, whole hint | `--bob-stats-red-soft`, whole hint               |
  | Mac      | —                                    | `.secondary`, fallback only; start-now covers it |
  | Terminal | plain                                | plain                                            |

**bob-cli `docs/stats.md`, around the WORKED/GAPS ink paragraph:**

- That paragraph currently says the live open gap "stays neutral" and lists the
  off-clock and open-gap hints among the neutral elements. Rewrite it:
  - the off-clock hint wears the soft green;
  - today's open-gap hint wears the soft red;
  - both only for bob's positive minute values;
  - a stale frame mutes both;
  - everything else listed there stays neutral.

No memory note states the old "open gap stays neutral" rule, so no memory edits are
needed. Do not touch `sase/memory/`.

### 9. Version, gates and deploy (bob-plugins)

1. Bump `plugins/bob-ledger-tools/manifest.json` by one patch version from its current
   value, then run `npm run docs:gen` to regenerate the version inventory.
2. Run, all passing:
   - `npm run build`;
   - `npm test`;
   - `npm run docs:check`;
   - `node scripts/preview-day-strip.cjs`;
   - `node scripts/preview-period-strip.cjs`.
3. In bob-cli, run `just docs-check`.
4. Run `bob plugins sync` from the bob-plugins checkout, not from bob-cli. If it refuses
   to overwrite, follow bob-plugins `AGENTS.md` and never pass `-F` on your own.

## Acceptance

- A ready Day Strip with off-clock time and a live open gap shows:
  - `◌ +15m off-clock` in soft green and `┄ +29m open` in soft red, in light and dark;
  - WORKED and GAPS figures still in strong green and red.
- Week, quarter, year and all-time strips show their `◌ +… off-clock` hint in soft
  green.
- These stay muted:
  - `┄ +0m open`;
  - any hint on a stale cached frame;
  - the period coverage hint;
  - all ribbon elements.
- Every inked hint is at least 4.5:1 at rest and on hover in the preview themes, keeps
  its hue on hover, and is `CanvasText` under forced colours.
- Hint text, aria-labels, tooltips, hint geometry and every height budget are unchanged.
- Both docs sets describe the strong-versus-soft rule, and the docs checks pass.
- The plugin is synced to the vault.
