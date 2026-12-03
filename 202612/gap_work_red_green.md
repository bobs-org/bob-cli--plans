---
tier: tale
title: Gap Time reads red, Worked reads green in the capture panel
goal:
  Everywhere the Mac capture panel shows them, today's Worked time is a bold green
  figure and Gap Time is the matching bold red figure, the same size and weight. The
  colors resolve legibly in light, dark, and increased contrast, and all of Bob's
  wording is unchanged.
size: medium
proposed_by: bbugyi200.athena.1jl
proposed_with: claude/opus
create_time: 2026-12-03 14:18:37
status: wip
---

# Plan: Gap Time reads red, Worked reads green in the capture panel

## Context

Task: `bob.md#^gap-work-red-green`, "Make gap and work time green/red, respectively, in
the capture panel!", with screenshot `img/20261203_115100.png`. Bryan's request named
`^fix-note-in-refs`, but every bullet in it describes `^gap-work-red-green`. That task
is the row directly above it in `bob.md`. `^fix-note-in-refs` is the `[!note]` PDF
callout fix, which already landed in bob-cli (`4f48b769`, `617149f8`). This plan
implements `^gap-work-red-green`.

Bryan's asks:

1. Gap Time reads **red** and Worked time reads **green** everywhere the capture panel
   shows them. The task title's "green/red, respectively" has the order reversed. The
   request ("make these red/green") and the meaning both say gap = red (a cost: today's
   intention is "<=4h of gap time!") and worked = green (the same green as done status).
2. The Worked figure is exactly as prominent as the Gap Time figure: the same size and
   both bold.
3. Bryan asked the planner to lead the design: intuitive, reliable, beautiful.

All of the work is in the linked **bob-mac-capture** repo (open it with
`sase repo open bob-mac-capture`). Read its `AGENTS.md` first. bob-cli needs no change:
every value and its wording are already Bob's, and this change is presentation only.

### Where these values appear today (all in bob-mac-capture)

| Surface                                                           | Code                                                                                                                                                                                                | Today                                                                      |
| ----------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| Title row, right side: `12 done · 1h 55m` (Worked)                | `CaptureAgendaView.titleAccessoryView` (~L900); text from `CaptureAgendaClock.summaryText(count:minutes:)` (`CaptureAgendaLayout.swift` ~L228) via `CaptureAgendaPresentation.makeTitleRow` (~L734) | one `.callout` tertiary string                                             |
| Ribbon hero (full form): `Gaps 3h 00m · 44% tracked · ◦ 2 noted`  | `CaptureAgendaDayRibbonView.settledHero` (~L105)                                                                                                                                                    | value `.callout.semibold` primary                                          |
| Ribbon start-now projection: `= now +27m → 3h 27m`                | `CaptureAgendaDayRibbonView.startNowProjection` (~L133); Bob's `day_span.start_now` step                                                                                                            | `+27m` caption semibold primary, `→ …` secondary                           |
| Ribbon compact fallback (what Bryan's screenshot shows): one line | `CaptureAgendaDayRibbonView.compactView` (~L43); string from `CaptureAgendaDayRibbon.compactText(now:)` (`CaptureAgendaDaySpan.swift` ~L909)                                                        | one `.caption` secondary string, so the gap value is not emphasized at all |
| Per-gap duration labels inside the ribbon channel                 | `CaptureAgendaDayRibbonView.measuredText(_:style: .gap)` (~L316) drawn in `drawTrack`                                                                                                               | caption2 secondary                                                         |

The screenshot explains the complaint. The fit planner usually folds the ribbon to its
compact form, so the gap total is small grey caption text. The Worked total is a pale
tertiary run in the title row. Neither one reads as a headline figure.

## Governing decisions

- `decisions:mac-capture-is-a-thin-client`: wording and values stay Bob's. The app only
  styles strings it already shows. No grammar, JSON, or bob-cli change.
- `decisions:gap-time-is-read-from-the-ledger`: the app never recomputes Gap Time. The
  tone logic reads Bob's minute fields (`day_span.gaps.minutes`, the start-now step's
  `adds_minutes` / `gaps_minutes`, and `completed_summary.minutes`) only to decide
  whether a value is non-zero.
- `decisions:idle-capture-shows-day-ribbon`: the ribbon stays read-only and keeps its
  pinned full and compact heights inside the fixed eye-line budget. The fold ladder is
  unchanged.
- `decisions:off-clock-pomodoros-count-apart`: Worked excludes off-clock minutes, so the
  dashed `◌ 15m off-clock` chip stays neutral. Off-clock time is not Worked.
- `decisions:capture-keystrokes-have-latency-budgets`: lane cost is **none**. This
  changes how the idle agenda is styled, with no new process, lane, cache, or
  per-keystroke work.

## Design

### One shared "day metric" recipe

Worked and Gap Time are a pair, the two numbers that score the day. Both use the same
recipe on every surface, defined once in a new
`Sources/BobMacCapture/CaptureDayMetricStyle.swift`:

- **Figure**: `Font.system(.callout, design: .rounded, weight: .bold)` with
  `.monospacedDigit()`. Bold meets Bryan's "both bold". SF Pro Rounded gives the two
  scores their own typographic voice. A bold red number in the default face looks like
  an error message, while rounded bold looks like a stat, the same way Apple's Activity
  figures do. Monospaced digits stop the figures from jittering as minutes tick.
- **Lead-in label**: `.caption.weight(.medium)`, `.secondary`. That is `Gaps` before the
  gap figure and `12 done ·` before the Worked figure, so both rows read "quiet label,
  loud colored figure".
- **Ink**, one dynamic color per metric, written as constants next to the font, with
  `PomodoroHomeColor` as the per-scheme hex precedent:

  | Metric         | Light (standard and increased) | Dark      | Dark, increased contrast |
  | -------------- | ------------------------------ | --------- | ------------------------ |
  | Worked (green) | `#248A3D`                      | `#30D158` | `#30DB5B`                |
  | Gaps (red)     | `#D70015`                      | `#FF453A` | `#FF6961`                |

  The light values are Apple's accessible system-green and system-red variants. Plain
  `systemGreen` text (`#34C759`) is too pale on the light glass, at about 2:1. These
  stay at 3.7:1 or better on the light pane and above 4:1 on the dark pane. Resolve them
  from `@Environment(\.colorScheme)` and `\.colorSchemeContrast`, the way the ribbon
  view already does.

### Which quantities wear the inks (and which deliberately do not)

The rule: **red marks counted (or projected-counted) Gap Time, and green marks Worked
time. Weight carries hierarchy: only the settled totals are bold figures.**

| Surface                                                     | Treatment                                                                                                                                                                                                                               |
| ----------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Title `12 done · 1h 55m`                                    | `12 done ·` uses the lead-in style. `1h 55m` uses the figure style in Worked green. `◌ off-clock` chip and stale marker are unchanged.                                                                                                  |
| Ribbon hero, full form                                      | `Gaps` uses the lead-in style. The gap value uses the figure style in Gaps red. Coverage, `◆` partial, and `◦ N noted` are unchanged.                                                                                                   |
| Ribbon compact form                                         | Same as the hero: `Gaps` lead-in plus the bold red figure. Everything else on the line stays `.caption` secondary or tertiary, as today. The row keeps its pinned 19 pt height, and a callout line fits inside it.                      |
| Start-now projection, full and compact                      | `=` stays the Now pink. `now` stays secondary. `+27m` (the gap cost Bob says starting now adds) is caption **semibold in Gaps red**. `→ 3h 27m` (the projected Gaps total) is caption **regular in Gaps red**. The hint stays tertiary. |
| Channel gap labels                                          | caption2 regular in Gaps red (was secondary). The font is unchanged, so the measured label widths and the layout are unchanged.                                                                                                         |
| Live open gap `┄ 23m open`, open tail, and open rings       | **Stay neutral or accent.** The open gap is not Gap Time until a later session brackets it (glossary `gap-time`). `docs/idle-agenda.md` already promises "the live gap never turns orange", and that promise now covers red too.        |
| Session beads, running bead, gap-note rings, channel thread | Unchanged. Beads carry theme hues, and a red wash over the thread would fight the pink running bead and overload the row.                                                                                                               |

Neutral cases (reliability): a figure only gets an ink when its minutes are positive.
`Gaps 0m`, a start-now step with `adds_minutes` of 0 or missing, and `–` all render in
the figure font with `.primary` ink, or `.secondary` for `–`. A zero-gap day should read
as calm, not alarming. Worked never shows at 0, because `summaryText` already omits the
minutes then.

Accessibility: no spoken wording changes. Color is never the only carrier: the `Gaps`
label, the `done` count, and Bob's `display.summary` and help text keep their meaning.
Increased contrast picks up the high-contrast inks.

## Implementation

### 1. CaptureCore: structured, testable pieces (no view logic)

1. `CaptureDayMetricTone` (public enum: `worked`, `gaps`, `neutral`), for example in
   `CaptureAgendaLayout.swift` or a small new CaptureCore file.
2. Title summary as structure, not a string to re-parse:
   - Add `public struct CaptureAgendaTitleSummary: Equatable, Sendable` with `doneText`
     (`"12 done"`), `workedText: String?` (`"1h 55m"`, nil when minutes are 0), and
     `text` (exactly today's `summaryText` string).
   - Add `CaptureAgendaClock.summary(count:minutes:) -> CaptureAgendaTitleSummary?`, and
     reimplement `summaryText(count:minutes:)` as `summary(...)?.text` so the two cannot
     drift.
   - Add `titleSummary: CaptureAgendaTitleSummary?` to `CaptureAgendaRow`. Keep the
     `init` parameter defaulted to nil so the other call sites compile unchanged.
     Populate it in `makeTitleRow`. Keep `accessoryText` and the accessibility label
     byte-for-byte as they are today, because existing tests pin `"1 done · 2h 40m"`.
     `CaptureAgendaRowKey` needs no change: the title is one line and its height does
     not depend on weight.
   - Carry the new field through every place that rebuilds a row from `base`. For
     example, `CaptureAgendaFitPlanner` copies `accessoryText` and `titleOffClockText`
     around L533 to L543. Grep for `titleOffClockText:` to find each copy site.
3. Ribbon tones and compact runs on `CaptureAgendaDayRibbon`
   (`CaptureAgendaDaySpan.swift`):
   - `gapsTone`: `.gaps` when `daySpan.gaps.minutes > 0`, else `.neutral`.
   - `startNowTones(for step:) -> (adds: Tone, gaps: Tone)` from `addsMinutes` and
     `gapsMinutes`. Missing or zero gives `.neutral`.
   - `public struct CaptureAgendaDayRibbonTextRun: Equatable, Sendable` with `text`, a
     `role` (`label`, `gapsFigure`, `detail`, `openGap`, `hint`, `startNowSigil`,
     `startNowWord`, `startNowAdds`, `startNowGaps`), and a `tone`. Separators (`" · "`)
     are `detail` runs.
   - `compactRuns(now:) -> [CaptureAgendaDayRibbonTextRun]`, then reimplement
     `compactText(now:)` as `compactRuns(now:).map(\.text).joined()`. This makes the
     styled and plain compact forms identical by construction. Every existing
     `compactText`, `totalsText`, and `settledTotalsText` assertion must still pass
     unchanged.

### 2. BobMacCapture: paint the recipe

1. New `CaptureDayMetricStyle.swift`: `figureFont`, `labelFont`, and
   `ink(_ tone: CaptureDayMetricTone, scheme:, contrast:) -> Color`. Neutral resolves to
   `.primary`. Add a doc comment that states the rule from the Design section.
2. `CaptureAgendaView.titleAccessoryView`: when `row.titleSummary` is present, render
   `doneText ·` in the lead-in style and `workedText` in the figure style with Worked
   ink. Build it as one `Text` using SwiftUI `Text` interpolation, the way
   `CapturePickerView` ~L1436 does, so baselines and truncation stay single-run. Avoid
   the deprecated `Text + Text`. Fall back to today's plain `summary` rendering when
   `titleSummary` is nil. Keep the stale-suffix split as it is.
3. `CaptureAgendaDayRibbonView`:
   - `settledHero`: the label in the lead-in style, and the gap value in the figure
     style with `ink(ribbon.gapsTone, …)`.
   - `startNowProjection`: tint `adds` with Gaps ink at caption semibold, and `→ gaps`
     with Gaps ink at caption regular, using `startNowTones`.
   - `compactView`: render `ribbon.compactRuns(now:)` as one interpolated `Text`. Map
     roles to fonts: `gapsFigure` gets the figure style, `label` the lead-in style,
     `hint` tertiary, `startNowSigil` the Now pink bold, and everything else today's
     `.caption.monospacedDigit()` secondary. Apply the tone ink where the tone is not
     neutral. Keep `lineLimit(1)`, tail truncation, and the pinned compact height.
   - `measuredText(_, style: .gap)`: the foreground becomes Gaps ink. The font is
     unchanged.
4. The row measurer needs no change. It already renders the same `CaptureAgendaRowView`
   for the title, and ribbon heights are pinned. If you touch it, check that the
   measured title height is unchanged.

### 3. Tests

- `Tests/CaptureCoreTests/CaptureAgendaPresentationTests.swift`: `titleSummary` splits
  `"1 done · 2h 40m"` into `doneText` and `workedText`. `workedText` is nil when minutes
  are 0. `summaryText == titleSummary.text`. The existing `accessoryText` and
  accessibility assertions are unchanged.
- `Tests/CaptureCoreTests/CaptureAgendaDayRibbonTests.swift`: `gapsTone` is `.gaps` for
  the existing fixtures and `.neutral` for a 0-minute payload built from one of them.
  The start-now tones follow `adds_minutes` and `gaps_minutes`, including missing and 0.
  Assert `compactRuns` joined equals `compactText` for the running, open-gap,
  open-gap-noted, partial, and start-now fixtures. The `gapsFigure` run's text equals
  `display.gaps`, and the open-gap run stays `.neutral`.
- `Tests/BobMacCaptureTests/CaptureAgendaDesignTests.swift`: add a
  `agenda-day-ribbon-start-now-compact` render that reuses the start-now fixture and
  clock with a small budget (as `agenda-day-ribbon-compact` does with budget 80), so it
  forces the compact form. That fixture has `completed_summary` 2 done / 60m, so this
  render shows Bryan's screenshot state: the green Worked figure above the red compact
  Gaps figure. Add the same render with `contrast: .increased`. The existing ribbon and
  title renders cover the full form in light and dark.

### 4. Docs (`docs/idle-agenda.md`; run `just docs-check`)

- Title paragraph (~L26): the Worked summary's minutes are a bold, rounded, green
  figure.
- Ribbon paragraphs (~L63 to L95): Bob's settled `Gaps` total is the matching bold red
  figure in both forms. The start-now cost and projected total are red. Channel gap
  labels are red. The open gap stays neutral ("never turns orange" becomes "never turns
  orange or red"). Zero and missing values stay uncolored. State the rule once: red
  marks counted Gap Time, and green marks Worked.

### 5. Verify and land (bob-mac-capture `AGENTS.md` rules)

1. `swift-format` only the lines you changed. Run `just portable-check` (CaptureCore
   builds and tests on athena).
2. Run a scratch typecheck on the mac (best effort, see `AGENTS.md`): rsync without
   `.build` and `.git`, run `Scripts/bundle.sh` and `just typecheck-tests`, then delete
   the copy. Never use Bryan's checkout or `just install`. If the mac is offline, say so
   in the final report.
3. `Scripts/macos-ci-check` (it waits for CI, so run it in the foreground with a long
   timeout). Then download that run's `render-fixtures` artifact
   (`gh run download <run-id> -n render-fixtures`) and **look at** the
   `agenda-day-ribbon-start-now*`, `agenda-day-ribbon-compact*`,
   `agenda-day-ribbon-layout*`, and `agenda-agenda-headline*` PNGs in light, dark, and
   high-contrast. Check that the two figures match in size and weight, that the reds and
   greens are legible on both panes, that nothing new truncates at 533 and 620, and that
   the open gap is still neutral. Fix and re-check until they look right.
4. Land through the normal SASE finalize flow. After the push, watch the exact-SHA macOS
   run to green with `/sase_monitor`.
5. The docs hero image (`docs/images/capture-agenda*.png`, from the `agenda-headline`
   fixture, which shows `1 done · 30m`) can only be refreshed from a green master run
   (`just docs-media`). File one xsmall follow-up task bead with `/sase_new_task` to run
   it after this lands.

## Out of scope

- The Obsidian Day Strip, Stats Strip, `bob stats`, and the menu-bar status item. The
  request is the capture panel. If this palette proves itself, matching those surfaces
  is a separate task.
- Gap Note cards and `x=` gap-segment completion rows. They name a gap's clock span as
  an insertion target and are not Gap Time totals.
- Any change to Bob's JSON or wording, threshold-based coloring (for example, red only
  past the day's gap goal), and the ribbon geometry.

## Acceptance

- In the idle capture panel, the title row's Worked minutes and the ribbon's settled
  Gaps total use the same rounded bold callout figure, in green and red respectively, in
  both the full and compact ribbon forms, in light, dark, and increased contrast.
- The start-now cost and projected total and the channel gap labels read red. The open
  gap, off-clock chip, beads, and rings are unchanged. Zero and missing values are
  uncolored.
- All visible and spoken strings are unchanged. Existing CaptureCore string assertions
  pass untouched, and the new tone and run tests pass.
- `just portable-check`, `just docs-check`, `Scripts/macos-ci-check`, and the exact-SHA
  macOS run after the push are green. The render fixtures were inspected visually.
