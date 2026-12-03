---
tier: epic
title: Capture panel Gap Time ribbon redesign with the start-now gap cost
goal: "The idle capture panel's day ribbon renders cleanly at every width and in both
  appearances. It makes today's total Gap Time its clearest number. While a gap is open,
  it shows exactly how much Gap Time a bare `=` started right now would add. Bob
  computes that number with the start writer's own rules.

  "
phases:
  - id: bob-start-now
    title: bob emits day_span.start_now
    depends_on: []
    size: medium
    description:
      "bob-start-now: add the additive, today-only, open-gap-only `day_span.start_now`
      step table to `capture-pomodoros --tasks`. Compute it from the bare-`=` writer's
      own start resolution and the Gap Time engine. Prove it with a `BOB_NOW` end-to-end
      test against a real `bob capture '='`. Document the contract and copy deck in
      docs/gap-time.md."
  - id: mac-ribbon
    title: Redraw the day ribbon and fix Calendar rail labels
    depends_on: []
    size: medium
    description:
      "mac-ribbon: in bob-mac-capture, replace the bead-on-thread ribbon with the
      channel design. This adds a seamed session fill, in-channel gap labels, rings that
      yield to labels, an accent open tail, a now marker, an hour axis, and the `Gaps`
      hero line. A pure, tested CaptureCore planner and a shared timeline label layout
      drive it. If chosen, the same helper fixes the Calendar rail labels. Review the CI
      render PNGs before closing."
  - id: mac-start-now
    title: Paint the start-now projection
    depends_on:
      - bob-start-now
      - mac-ribbon
    size: medium
    description:
      "mac-start-now: decode `day_span.start_now` tolerantly and select the step by the
      live wall minute. Paint `= now +27m → 2h 02m` with a ViewThatFits ladder, and
      extend the compact, help, and accessibility text. Keep the older-bob fallback.
      Generate the fixture from real bob output and review the CI render PNGs."
  - id: record-design
    title: Shared Gap Time docs and the decision record
    depends_on:
      - bob-start-now
      - mac-ribbon
      - mac-start-now
    size: small
    description:
      "record-design: update the Mac column and Capture panel section of
      docs/gap-time.md. If chosen, record the new decision strand and mark
      idle-capture-shows-day-ribbon superseded in part."
decisions:
  calendar_rail:
    ask:
      Also fix the Calendar rail's clipped edge hour labels and the free-time label that
      overlaps them?
    default: true
    why:
      It is the same bug class and helper, a few lines once the shared label layout
      exists
    answer: true
  decision_record:
    ask:
      Record a new decision for this ribbon and mark idle-capture-shows-day-ribbon
      superseded in part?
    memory:
      - decisions:idle-capture-shows-day-ribbon
      - decisions:start-now-shows-the-gap-it-brackets
      - decisions
    default: true
    corrects:
      one day ribbon beneath its title with session beads, bare gap thread, the now
    answer: true
proposed_by: bbugyi200.athena.1jh
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-03 09:45:45
status: wip
---

- **PROMPT:**
  [prompts/202612/capture_gap_ribbon.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/capture_gap_ribbon.md)

# Capture panel Gap Time ribbon: legible, reliable, and the cost of starting now

## Goal

The idle capture panel shows a day ribbon beneath **Today**. It shows today's recorded
Pomodoros and the gaps between them. This epic does three things:

1. It fixes the ribbon's rendering bugs. If the `calendar_rail` decision is accepted, it
   also fixes the same label bugs in the Calendar rail below the ribbon.
2. It makes the day's **total Gap Time** the clearest number on the ribbon.
3. It answers a question the panel does not answer today: _how much Gap Time would I add
   by starting a Pomodoro right now?_ Bob computes that answer with the same rules its
   start writer uses.

Governing decisions, all read for this plan:

- `decisions:idle-capture-shows-day-ribbon`. This plan partly reopens it; see the
  `decision_record` decision.
- `decisions:gap-time-is-read-from-the-ledger`. A client may advance only the live edge
  to now and may never recompute interval math.
- `decisions:mac-capture-is-a-thin-client`. Contracts are additive, the app uses
  `decodeIfPresent`, and the bob-cli change lands first.
- `decisions:capture-keystrokes-have-latency-budgets`. Every change states its lane
  cost.
- `decisions:bare-start-fits-before-next-event`. The projection models a bare `=`.
- `decisions:off-clock-pomodoros-count-apart`. Off-clock sessions are tracked, not gaps.
- `decisions:bob-cli-releases-ride-a-daily-train`. Never edit `Cargo.toml` versions or
  `CHANGELOG.md`. The new field is additive, so it needs no `!`.

The original Gap Time plan (`plan:202611/gap_time.md`) still holds. Its copy deck is in
`docs/gap-time.md`:

- No red, no hatch, no shame, and no score.
- Warning color is only for doubtful data, never for a long gap.
- Gap minutes always appear beside coverage, never alone.

This design keeps all three rules. Gaps become legible through shape and type weight,
not alarm colors.

## Diagnosis (screenshot of 2026-12-03 09:27)

The day ribbon is in `Sources/BobMacCapture/CaptureAgendaDayRibbonView.swift` in
bob-mac-capture. Its problems:

1. **Gap labels are clipped.** `drawGap` draws `30m` centered at `y = midY - 8 = 0` of a
   16 pt Canvas. The top half of the label falls outside the Canvas, and the rest sits
   on the thread.
2. **Touching sessions look like gaps.** Adjacent sessions are separate beads with a 3
   pt corner radius. The rounded notch between two beads reads as a small gap where
   there is none (four pairs in the screenshot).
3. **Gaps are the least visible element.** Each gap is a 1 pt `.tertiary` hairline, so
   gap lengths cannot be compared at a glance.
4. **Off-clock sessions look empty.** An off-clock session is a hollow gray dashed box,
   which looks more like an empty slot than tracked time.
5. **The running session uses the wrong color.** Its bead is hard-coded `.pink` instead
   of the panel's Now color, `CaptureEditorPalette.color(for: .pomodoroStart)`. Closed
   sessions are neutral gray by design: bob's agenda path deliberately sends `hue: null`
   for closed rows (`day_span_value` in `src/native/capture_pomodoros.rs`).
6. **There is no time reference.** Apart from `06:25–09:26`, nothing shows when a gap
   happened.
7. **The day's gap total is hard to find.** It is a small secondary caption
   (`48% · 1h 35m gaps`) at the far right. The open gap appears only as `· ┄ 12m open`,
   which turns orange at 15 minutes. That orange breaks the copy-deck rule about warning
   color.
8. **Nothing shows what starting now would cost.** The honest answer is not the live
   open-gap number. A bare `=` starts at the next 5-minute mark (`start_block_minute`
   uses `ceil`, in `src/native/capture/meet_event_run.rs`). It can also join a MEET that
   is in progress (`unnamed_start_target`). So the gap that a start brackets can be up
   to 4 minutes longer than the live count, or shorter. Only bob can say which.

The Calendar rail is `calendarRailView` in
`Sources/BobMacCapture/CaptureAgendaView.swift`. Its hour ticks come from
`CaptureAgendaPresentation.swift` in CaptureCore. Its problems:

- The first hour label `09` is centered at x = 0, so it renders as `9`. The last label
  is clipped the same way.
- The in-rail `firstGap` label (`560m`) is drawn at y = 8, on top of the rail line and
  the `14` hour label.

## Design

### Shape

```
Gaps 1h 35m · 48% tracked · ◦ 1 noted          = now +27m → 2h 02m · x=~0903 fills it
▕██████████ 30m ███▏ 30m ████│████ ███│███ ▒▒▒▒ ██ ◦ █████┆┄┄┄┄┄┄┄┆▎
06:25          07                08                  09                   now
```

The ribbon is a **channel**: a recessed, rounded, neutral track that runs from the start
of the day's span to the live edge. Sessions fill the channel. Wherever no session sits,
the channel shows through, so gap length reads as area, like an unfilled stretch of a
progress bar. The channel uses no warning hue and no hatch. Hatch already means event
buffers and unattributed tracked time.

### Rows of the full form

The full form has three rows, with the height pinned in `CaptureAgendaLayoutMetrics`.

**1. Hero line.**

The left side is the day's settled Gap Time, always shown beside coverage:

- `Gaps` in `.caption.weight(.medium)`, `.secondary`.
- `1h 35m` in `.callout.weight(.semibold).monospacedDigit()`, `.primary`.
- `· 48% tracked` in `.caption`, `.secondary`.
- `· ◦ N noted` in `.tertiary`, only when bob's `gap_notes.noted > 0`.
- On partial quality, the orange `◆` replaces `48% tracked` (unchanged).

The right side holds the **start-now projection**. It appears only while bob reports an
open gap and supplies a step for the current minute. It reads `= now +27m → 2h 02m`:

- `=` in bold Now color, the same glyph as the agenda's `= starts it`.
- `now` in `.secondary`.
- `+27m` in semibold primary monospaced digits.
- `→ 2h 02m` in `.secondary`.

When it fits, bob's fill hint follows in `.tertiary` (`· x=~0903 fills it`). A
`ViewThatFits` ladder drops the hint first, then `now`. The projection is hidden while a
session runs, because a running session already counts as tracked through now. Against
an older bob without `start_now`, the right side falls back to today's `┄ 23m open` and
`display.open_hint`. Nothing in the projection or the fallback ever turns orange.

**2. Track (16 pt Canvas).**

- **Channel.** A rounded rect, 12 pt tall, radius 3.5, fill
  `Color.primary.opacity(0.07)` in light mode and `0.12` in dark mode. Increased
  contrast adds a 1 pt `primary.opacity(0.4)` stroke.
- **Sessions.** Plain rects clipped to the channel, so only the day's two ends are
  rounded. Worked sessions use Bob's hue through `PomodoroHomeColor`, else the neutral
  it returns. Off-clock sessions use the same color at 0.22 opacity with a 1 pt `[3, 2]`
  dashed inset stroke, so they read as filled. The running session uses the Now color.
- **Seams.** Touching or overlapping sessions get a 1 pt **seam**, punched with
  `.destinationOut`, never a rounded notch. The seam shows that two sessions abut, not
  that a gap lies between them.
- **Gap labels.** Only Bob-`labelled` gaps get a label: `.caption2.monospacedDigit()`,
  `.secondary`, centered vertically inside the channel. A label is drawn only when its
  measured width plus 8 pt fits inside the gap. It is never drawn outside the Canvas.
- **Gap-note rings.** A 5 pt ring sits at the center of each Bob note slice that is at
  least 8 pt wide. When a ring would touch a label, it moves to the label's leading side
  if there is room, and is dropped otherwise. The label always wins, and the hero line
  still counts noted gaps.
- **Open tail.** The open tail is the live, not-yet-counted gap from the last session's
  end to now. It is the same channel with an accent fill at 0.10 opacity and a dashed
  accent stroke at 0.6 opacity (the established open-gap idiom).
- **Now marker.** In live states, a 1.5 pt `.primary` line spans the full 16 pt at the
  live edge, clamped inside the Canvas.

**3. Axis (11 pt).**

- **Edge labels.** The span start (`06:25`) is leading-aligned at x = 0. The right edge
  reads `now` when live, else the span end, trailing-aligned at the right edge. Both use
  `.system(size: 9, design: .monospaced)` in `.secondary`.
- **Hour ticks.** Each whole hour strictly inside the domain gets a 1×3 pt tick and a
  two-digit label in `.tertiary`.
- **Label layout.** A shared **timeline label layout** helper hides any hour label that
  would overlap an edge label or a neighbor (6 pt padding). It never places a label
  outside the bounds.

### Compact form and accessibility

**Compact form.** One line: `Gaps 1h 35m · 48% tracked · = now +27m → 2h 02m`. The
fallback uses the existing open-gap text. The line truncates at the tail and stays on
the existing fold ladder.

**Accessibility.**

- The label stays Bob's `display.summary`.
- The value adds Bob's step `display.spoken` while a projection step applies.
- The help text adds Bob's step `display.tooltip`.

### Geometry belongs to CaptureCore

All geometry is a pure planner in CaptureCore: channel, session rects, seams, gap rects,
label and ring placements, the open tail, the now x, and the axis ticks and labels. A
text-width closure is injected, so the planner is unit-tested by `just portable-check`
on athena. The SwiftUI view only draws the planned primitives.

The planner computes hour-tick positions in Swift. That is presentation geometry, as in
the Calendar rail's existing ticks. It is not ledger interval math.

### Contract: `day_span.start_now`

The field is additive within schema 1. It is present only on
`bob capture-pomodoros --tasks`, only for today, and only while `state == "open_gap"`:

```json
"start_now": {
  "gesture": "=",
  "steps": [
    {"through": "09:30", "start": "09:30", "from": "09:03",
     "adds_minutes": 27, "gaps_minutes": 122,
     "display": {"adds": "+27m", "gaps": "2h 02m",
       "tooltip": "= now starts at 09:30 · adds 27m (09:03–09:30) · gaps 1h 35m → 2h 02m",
       "spoken": "Starting now begins at 09:30 and adds 27 minutes of gap time; today's gaps become 2 hours 2 minutes."}},
    {"through": "09:35", "start": "09:35", "...": "..."}
  ]
}
```

- **Steps.** Each step is one window of wall minutes, ending at `through` (inclusive),
  in which a bare `=` would write the same `start`. Steps run from the `as_of` minute to
  the earlier of `as_of` + 60 minutes and 23:59, in order.
- **Exactness.** Bob computes each step with the writer's own start resolution. That is
  `compute_pomodoro_start_range` / `start_block_minute` with the empty suffix, plus the
  unnamed-start MEET join (`unnamed_start_target`). Bob then adds one hypothetical open
  session at that start to the day's span rows and evaluates the engine's `compute()` at
  the later of the window's first minute and `start`. `adds_minutes` is the gap delta
  and `gaps_minutes` the resulting total. There is never a second formula.
- **Refusals.** A window where the resolver would refuse carries `"start": null` and no
  numbers.
- **Placeholders.** Whether a future placeholder exists does not change the projection.
  The gap cost of starting a Pomodoro now does not depend on which one starts.
- **Client selection.** The client selects the first step whose `through` is greater
  than or equal to its live wall minute. Like the live edge, this advances from `as_of`
  and is selection by clock, not computation. When no step applies, or the selected step
  has a null `start`, the client shows the fallback.

### Lane cost

The work stays on the existing `agenda` lane (`capture-pomodoros --tasks`), which is not
a keystroke lane. The projection adds at most 13 resolver calls and 13 `compute()` calls
over the day's already-parsed rows. It adds no vault reads and no new refresh trigger.

### Out of scope

- A numeric daily gap budget. The Gap Time plan rejected numeric goals and scores. A
  budget meter would reopen that and needs its own decision.
- Home hues for closed sessions on the agenda path. That path keeps closed rows
  lightweight.
- The Obsidian Day Strip and the other Gap Time surfaces.

## Phases

### Phase `bob-start-now`: bob emits `day_span.start_now`

- **Repo:** bob-cli.
- **Size:** medium.
- **Depends on:** none.

Implement the `start_now` contract above.

- **Start resolution.** Extract or expose one pure helper: "the `[start, end)` a bare
  `=` would write at wall minute M on this day". It wraps `compute_pomodoro_start_range`
  and the unnamed-start MEET join. Both the real start writer and the projection must
  call it. Do not copy its logic.
- **Steps.** Build the steps in `src/native/day_span/`, for example a new
  `start_now.rs`, by calling `compute()` on the rows plus one hypothetical open
  `SpanRow`. Insert the steps from `day_span_value` in `src/native/capture_pomodoros.rs`
  (today, `open_gap` only) through a new optional argument on
  `to_json_value_with_notes`.
- **Display strings.** Use `format_minutes` and the existing `HH:MM` helpers for every
  display string, matching the copy deck.
- **Human output.** Unchanged. The TTY ribbon stays as is.

Tests:

- Unit tests for the step windows:
  - `ceil` rounding at :00/:01/:04/:05.
  - A start that lands exactly on the last session's end (`+0m`).
  - The 23:59 cap.
  - A MEET whose event run overlaps the start block.
  - A refused window.
  - The `state == running` and past-day cases, where the field is absent.
- An end-to-end CLI test pinned with `BOB_NOW`, using the existing capture test harness:
  - For a fixture day in an open gap, read `start_now.steps[0]`.
  - Run `bob capture '='` at the same `BOB_NOW`.
  - Assert that the written start equals `steps[0].start`.
  - Assert that `capture-pomodoros --tasks` at `BOB_NOW = start` reports
    `day_span.gaps.minutes == steps[0].gaps_minutes`.

  This is the reliability guarantee: what the ribbon promises is what `=` does.

- Byte-identical output elsewhere: existing day-span vectors and stats/periods goldens
  stay unchanged.

Docs, in `docs/gap-time.md`:

- Document the block in "The `day_span` block" and the Agenda surface.
- Add the projection rows to the copy deck: visible `= now +27m → 2h 02m`, the tooltip,
  and the spoken text.
- Leave the Mac column and the Capture panel section to phase `record-design`.

Lane cost: time `bob capture-pomodoros --format json --tasks` on the real vault before
and after (20-run loop, median and p95) and record the numbers in the commit message. A
regression above 20% blocks landing.

Run `just` checks per repo conventions. Land on master.

### Phase `mac-ribbon`: redraw the day ribbon (and the Calendar rail labels)

- **Repo:** bob-mac-capture. Open it with `/sase_repo` and read its `AGENTS.md` first.
- **Size:** medium.
- **Depends on:** none. This phase uses only fields bob already ships.

Implement everything in **Design** except the start-now projection and its compact,
help, and accessibility text. Keep the existing open-gap fallback text, minus the orange
tint.

- **Planner.** Add the pure geometry planner `CaptureAgendaRibbonLayout` in
  `Sources/CaptureCore/` and the shared `TimelineLabelLayout` helper. Label input is
  center x, width, priority, and edge alignment. Output is the visible labels with
  clamped x and no overlaps.
- **View.** Rewrite `CaptureAgendaDayRibbonView` to draw the planned primitives. Pass
  the measured text width from `GraphicsContext.resolve(_:).measure(in:)`.
- **Metrics.** Add `dayRibbonAxisHeight` and set the new pinned `dayRibbonFullHeight`
  (≈ 56) in `CaptureAgendaLayoutMetrics`. Update `CaptureAgendaFitPlanner` and the
  height-consistency, eye-line, and model tests that pin heights.
- **Hero line.** Build the hero line, and remove `isOpenTinted` and its test.

  > [!decision] calendar_rail

- **Calendar rail** (only when `calendar_rail` is accepted). Route the Calendar rail
  tick labels through `TimelineLabelLayout` so edge labels align inward. Move the
  in-rail free label onto the tick-label row as the highest-priority label, and hide any
  hour label it would overlap.

Tests:

- CaptureCore unit tests (portable):
  - Touching and overlapping sessions yield seams and no gap rects.
  - Labels appear only when they fit and stay inside the Canvas.
  - Rings never intersect labels.
  - The open tail ends at the live edge, and the now marker is clamped.
  - A sweep over widths 200–800 pt and spans of 5 minutes to 18 hours proves that axis
    labels never overlap or leave the bounds.
  - With `calendar_rail` accepted: Calendar rail edge labels stay inside the bounds, and
    the free label beats a colliding hour label.
- Design render fixtures: extend `CaptureAgendaDesignTests` with ribbon fixtures in
  `Tests/Fixtures/` that cover:
  - touching sessions;
  - an off-clock session;
  - three labelled gaps;
  - a noted gap that is also labelled;
  - a narrow 533 pt panel;
  - running;
  - an open gap.

  Render each in light and dark mode, plus increased contrast.

Verification, per the Mac repo's `AGENTS.md`:

- Run `just portable-check` on athena.
- Do a scratch compile on the mac (`bundle.sh` and `just typecheck-tests`).
- Run `Scripts/macos-ci-check` before landing.
- After you push, watch the exact-SHA macOS run to green with `/sase_monitor`.
- Then download that run's `render-fixtures` artifact
  (`gh run download <id> -n render-fixtures`) and **look at every ribbon PNG**. Iterate
  until none shows clipping, a notch that reads as a gap, overlapping text, or a label
  outside its slot.
- Refresh `docs/media.yml` images with `just docs-media` if an agenda image changed.

Docs: rewrite the ribbon paragraph in `docs/idle-agenda.md` and run `just docs-check`.

### Phase `mac-start-now`: paint the start-now projection

- **Repo:** bob-mac-capture.
- **Size:** medium.
- **Depends on:** `bob-start-now`, `mac-ribbon`.

Decode and paint the projection.

- **Model.**
  - Decode `day_span.start_now` in `CaptureAgendaDaySpan` with `decodeIfPresent`
    throughout. A malformed block hides only the projection.
  - Add `CaptureAgendaDayRibbon.startNowStep(now:)`. It selects by the live wall minute,
    the same base and elapsed minutes as `liveEdgeMinutes`, and returns nil while
    running, without a step, or when the step's `start` is null.
- **Rendering.**
  - Render the right side of the hero line with its `ViewThatFits` ladder and the `=`
    glyph styled like `= starts it`.
  - Extend the compact text, `helpText` (step `tooltip`), and `accessibilityValue` (step
    `spoken`).
  - The minute tick already re-renders live ribbons, so add no new refresh trigger.
- **Fixtures.** Generate the open-gap fixture from real bob output with a pinned
  `BOB_NOW`, following the repo's `Scripts/generate-*-fixtures.sh` pattern. Use it in
  the model tests and in `CaptureAgendaDesignTests`.

Tests:

- Step selection at a window boundary.
- Past the last step, with fallback.
- A null `start`.
- Running, where the projection is hidden.
- An older bob without `start_now`, where the fallback is byte-identical to the
  `mac-ribbon` output.
- Ladder variants at 533 pt and 760 pt.

Verification, CI artifact review, and docs (`docs/idle-agenda.md`, `just docs-check`)
are the same as in `mac-ribbon`.

### Phase `record-design`: shared docs and the decision record

- **Repo:** bob-cli.
- **Size:** small.
- **Depends on:** `bob-start-now`, `mac-ribbon`, `mac-start-now`.

Update `docs/gap-time.md`:

- In "Visual language and copy deck", update the Mac column of the element table:
  - channel track;
  - seams;
  - in-channel labels;
  - rings that yield to labels;
  - the accent open tail;
  - the axis;
  - the start-now projection.
- In "Capture panel", update the section so it describes the shipped ribbon and drops
  the orange open tint.

Run the docs gate per `sase/memory/docs.md`.

> [!decision] decision_record

If `decision_record` is accepted, use `/sase_memory_write`, then:

- Add the decisions strand `decisions:start-now-shows-the-gap-it-brackets`. It covers
  the channel ribbon and the bob-computed, writer-exact `start_now` projection, and
  states:
  - the claim;
  - why it beat the alternatives (Swift-side `now − since`, which is wrong by up to 4
    minutes; a refresh-on-expiry lane; hiding the cost);
  - the cost;
  - the reopen conditions;
  - evidence: the landed commits of the three earlier phases and this plan.
- Mark `decisions:idle-capture-shows-day-ribbon` with
  `metadata.status: superseded-in-part` and `superseded_by`, plus a one-line back-link
  naming the retired "bare gap thread" painting.
- Run `sase memory init`.
