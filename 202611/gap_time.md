---
tier: epic
title: "Gap Time: see and shrink the untracked time inside each day"
goal: "Every day's untracked time — the minutes between the first Pomodoro's start and
  the last one's end that no session covers — becomes Gap Time: one bob-computed,
  read-only measure with a live open gap, painted as the same calm day ribbon (sessions
  as beads, gaps as bare thread) in the Day Strip, period Stats Strips, the Stats Dash,
  the capture panel's idle view, and the menu bar; every gap carries a clock-pinned x=
  fill token that records the whole gap in one capture, so tracked time can actually
  rise.

  "
decisions:
  offclock_fills:
    ask: How should an x= gap fill land on the off-clock clock?
    choices:
      links:
        Only by linking an existing off-clock task; the counted-links rule stays the one
        clock rule
      marker:
        Links, plus a task-free off-clock marker on x= fills; reopens two accepted clock
        decisions
    default: links
    why:
      love.md already holds off-clock tasks, so one link keeps root attribution and the
      rule intact
    answer: links
  memory_gap_time_term:
    ask:
      Should a new Gap Time glossary strand define untracked time, keeping it as an
      alias?
    memory:
      - glossary:gap-time
    default: true
    requested:
      As a part of this change, we should add an excellent new glossary term for
      "untracked time".
    answer: true
  memory_surface_strands:
    ask:
      Should the Day Strip, Stats Strip, menu bar, and Off-Clock strands describe their
      shipped Gap Time behavior?
    memory:
      - glossary:day-strip
      - glossary:stats-strip
      - glossary:mac-menu-bar-pomodoro-indicator
      - glossary:off-clock-pomodoro
    default: true
    corrects: five facts (Worked, Reviewed, Done, Created, Review closed)
    answer: true
  memory_gap_time_records:
    ask:
      Should the epic file the four Gap Time decision records and mark the records they
      partly supersede?
    memory:
      - decisions:gap-time-is-read-from-the-ledger
      - decisions:idle-capture-shows-the-day-ribbon
      - decisions:idle-capture-shows-ledger-agenda
      - decisions:gap-fill-tokens-pin-the-clock
      - decisions:settled-events-fill-their-buffers
      - decisions:ended-off-clock-events-settle
    default: false
    answer: true
phases:
  - id: span-engine
    title:
      "bob-cli: the pure day-span engine, shared interval primitive, vectors, and the
      Gap Time contract"
    depends_on: []
    size: large
    description:
      "span-engine: build src/native/day_span (settled and live views, union math,
      ranked gaps, warnings), share one session-interval parser, rebase Timeline::build
      on the engine with byte-identical x= behavior, pin it in conformance vectors, and
      write docs/gap-time.md."
  - id: settle-buffers
    title: "bob-cli: settled off-clock events occupy their buffered span"
    depends_on: []
    size: small
    description:
      "settle-buffers: make reconcile settle ended off-clock Event Tasks on the
      [buffer::] span instead of the bare meeting span, so travel and prep stop leaving
      phantom gaps."
  - id: clock-pin-fills
    title:
      "bob-cli: x= clock pins (~HHMM), whole-gap picker rows, fill tokens, and off-clock
      fills"
    depends_on:
      - span-engine
    size: large
    description:
      "clock-pin-fills: turn the reserved four-digit x= suffix into a clock pin whose
      untyped form fills the whole gap, add whole-gap picker rows, emit fill tokens from
      the engine, stop pinned fills from consuming placeholders, and make off-clock
      fills one gesture."
  - id: stats-gap-time
    title:
      "bob-cli: span metric kind (gaps, coverage), day_spans JSON, and the open-past-row
      lint"
    depends_on:
      - clock-pin-fills
    size: large
    description:
      "stats-gap-time: index open timed rows, add the span kind with gaps and coverage
      built-ins plus gap-size and hour parts, emit bounded per-day day_spans and a
      window gap_time summary, and lint forgotten open rows."
  - id: agenda-gap-time
    title: "bob-cli: day_span on capture-pomodoros --tasks and bob pomodoro --gaps"
    depends_on:
      - clock-pin-fills
    size: medium
    description:
      "agenda-gap-time: add the live day_span block to the idle agenda JSON on the
      lightweight daily path, a colored text ribbon to its human output, and the opt-in
      [GAPS] idle-line token."
  - id: periods-gap-time
    title:
      "bob-cli: Gaps period fact, pooled coverage, When chart data, briefs, and
      cross-surface parity"
    depends_on:
      - stats-gap-time
      - agenda-gap-time
    size: large
    description:
      "periods-gap-time: append gaps to the period facts with a pooled coverage hint,
      emit charts.when (week weave rows, child span columns), feed gaps to periods
      brief, and prove every surface reports the same settled totals."
  - id: day-strip-ribbon
    title: "bob-plugins: Day Strip GAPS fact, live day ribbon, and click-to-copy fills"
    depends_on:
      - stats-gap-time
    size: large
    description:
      "day-strip-ribbon: add the sixth GAPS fact with its open-gap hint and a shared
      day-ribbon renderer lane with a minute now tick, tooltips, keyboard access,
      copy-on-click fills, a toggle, and updated height budgets."
  - id: period-strip-when
    title: "bob-plugins: period Gaps fact, coverage hint, and the When chart view"
    depends_on:
      - periods-gap-time
      - day-strip-ribbon
    size: large
    description:
      "period-strip-when: paint the Gaps fact and pooled coverage hint, and add When to
      the chart switch: a seven-day weave on weeks and tracked-over-span columns on
      quarters, years, and all time."
  - id: stats-dash-gap-time
    title:
      "bob-plugins: Stats Dash coverage and gaps tiles, span bars, Gap time panels, and
      overview opt-in"
    depends_on:
      - period-strip-when
    size: large
    description:
      "stats-dash-gap-time: render the ratio and minutes tiles, a span-bar focus chart,
      a pinned-day Gap time panel with ribbon and repair list, gap-size and hour-profile
      window panels, and opt Bryan's overview in."
  - id: mac-day-ribbon
    title: "bob-mac-capture: the idle agenda day ribbon row"
    depends_on:
      - agenda-gap-time
    size: large
    description:
      "mac-day-ribbon: decode day_span, draw one fixed ribbon row under the title with
      right-aligned totals and an open-gap hint, tick it each minute, fold it to text,
      speak bob's summary, and land it green on exact-SHA macOS CI."
  - id: menu-bar-gaps
    title: "chezmoi: Hammerspoon Gap Time lines and a truthful phi anchor"
    depends_on:
      - agenda-gap-time
    size: medium
    description:
      "menu-bar-gaps: request and parse the [GAPS] token with fallbacks, add Gap Time
      tooltip and dropdown lines, anchor the phi reminder to bob's last end, and update
      the README spec."
  - id: gap-time-memory
    title: "memory: Gap Time glossary strand, strand corrections, and decision records"
    depends_on:
      - settle-buffers
      - stats-dash-gap-time
      - mac-day-ribbon
      - menu-bar-gaps
    size: small
    description:
      "gap-time-memory: write the Gap Time strand, correct the surface strands to what
      shipped, file the decision records only if approved, and republish with sase
      memory init."
proposed_by: bbugyi200.apollo.research.6u.linker.w0
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-11-30 04:07:01
status: wip
---

- **PROMPT:**
  [prompts/202611/gap_time.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202611/gap_time.md)

# Gap Time: see and shrink the untracked time inside each day

## Goal

Bryan wants to start tracking the "untracked" time between the first and last Pomodoro
of each day, so that untracked time shrinks over time. He wants it shown in daily notes,
period notes, the Stats Dash, and the capture panel's idle view, visible live through
the day, with a new glossary term and every other objectively useful supporting feature.

The research report `research:202611/gap_time_tracking/gap_time_tracking.md` (five
independent researchers plus a lead synthesis) found the problem is real and growing.
Two full-vault audits agree that **the median day has a ~6h hole** no session covers
(~58% of the day's span), and November's median was **9h 00m** (~35% coverage). The
minutes sit in big blocks: on the median day the three largest gaps hold 81% of gap
time. Nothing in Bob shows any of this today; the only gap listing is the `x=~99` error
message. Bryan agreed to every requirement the report recommends, except memory changes,
which need his approval or an explicit request (he explicitly requested the glossary
term). This epic adopts the report and splits it into phases distinct agents can land.

## The design in one page

**Name: Gap Time.** "Untracked" already means _off-clock_ throughout Bob (`#untracked`
is a deprecated `#off` alias in `src/native/clock_tags.rs`, `-k untracked` selects the
Off-clock lens in `src/native/stats/clock.rs`, and "untracked session" is an Off-Clock
Pomodoro alias). That is the _opposite_ of this feature, where recording lunch off-clock
_reduces_ the number. So the concept is **Gap Time**; "untracked time" survives only as
a glossary search alias. No key, JSON field, lens, tag, metric id, or UI string ever
spells `untracked`. The `x=` picker already labels these stretches `~2 gap 0800-0830`,
so the glossary names what the UI already says.

**Definition.** A day's **span** runs from the first timed session's start to the last
timed session's end, on either clock. **Tracked** time is the union of all timed
sessions' intervals (worked and off-clock), with overlaps counted once. **Gap Time** =
span − tracked, exact to the minute. **Coverage** = tracked ÷ span, the trend metric (up
is good). Gap minutes always sit beside tracked time or coverage, never alone, because
raw gap minutes alone reward tracking less: one 5-minute Pomodoro scores a perfect zero.

**Live, but honest.** Today, a running session counts as tracked up to now. While
nothing runs, the time since the last session ended is the **open gap**: painted live
(`┄ +35m open`) but counted as Gap Time only once a later session brackets it. If the
day ends first, it falls outside the span and never counts. Without this rule the number
would grow all evening and retract at midnight. A day with no timed Pomodoro has no
span: every value is _missing_, never zero.

**One engine, thin painters.** One pure Rust engine (`src/native/day_span/`) computes
every fact from the ledger at read time. It also feeds the `x=` past-recording timeline,
so the gap you see is always the gap you can fill. `bob stats`, `bob periods`,
`bob capture-pomodoros --tasks`, and `bob pomodoro --gaps` emit one shared `day_span`
block. The Obsidian plugins, the Mac capture panel, and Hammerspoon only paint it, and
the only time math a client may do is advance the live edge to "now". Nothing is ever
written to the vault: no gap rows, no `[gap::]` key, no frontmatter counters
(`decisions:today-is-read-from-the-ledger`).

**One visual language: beads on a thread.** The day is a thread, sessions are beads, and
gaps are bare thread. There is no red, no hatch, no shame, and no score. Worked beads
take the lane hue, off-clock beads are dashed (the existing off-clock idiom), the open
gap is a dashed thread to a hairline now tick, and only the three largest gaps of 30
minutes or more get quiet duration labels. The same ribbon appears in the Day Strip, in
the week notes' When weave, in the Stats Dash day panel, as a terminal text ribbon, and
in the capture panel's idle view.

```text
DAY STRIP (today, 17:45)
 WORKED    REVIEWED  DONE  CREATED  REVIEW CLOSED  GAPS
 2h 55m    12        5     8        ◐              6h 00m
 typical…                                          typical 6h 05m
                                                   ┄ +35m open
 07:35 → 17:10 · span 9h 35m                       37% tracked · so far · 17:45
 ▬▬ ▬  ─────── ▬▬▬▬ ▬ ▬▬ ─ 1h 25m ─ ▬ ╌▬╌ ▬▬  ─ ▬▬┄┄┄┄│
 ● gtd 50m  ● bob 1h 13m  ● sase 27m  +2                                   ● ■
 ████████████████████████████████████████
```

**Filling is the lever.** The data shows visibility alone will not move the number, so
filling a gap must be cheap and correct. Today's `~n` tokens renumber whenever a session
closes, and an untyped `x=~n` fills only 25 minutes of an 85-minute gap. The reserved
four-digit `x=` suffix becomes a **clock pin**: `x=~1130` starts at 11:30 and, untyped,
fills the whole gap. Every gap and the live open gap carry this token, generated by the
same resolver that executes it, so a copied hint never goes stale and never proposes a
refused run. Off-clock life (lunch, family, errands) fills off the clock in one gesture,
so coverage rises without corrupting Worked.

## Decisions made here (not reviewer choices)

Bryan agreed to the research's recommendations, so these are settled:

- **Envelope:** both clocks bracket the span, with no config knob in v1. Auto-settled
  evening off-clock events stretch some spans; the ribbon makes that legible (a long
  bare stretch ending at a dashed evening bead) instead of configuring it away.
  "Worked-bounded or a configured day frame" is the reopen condition.
- **Six Day Strip facts:** `gaps` is appended to the Day Strip's five facts and to the
  period `FACT_IDS`. The ribbon is the hero lane. If the height budget genuinely breaks
  at the 540 px one-line width, the sanctioned retreat is a quiet hint line under WORKED
  instead of a sixth fact; update the budget table either way.
- **Metrics:** `gaps` (minutes, gray, direction down) and `coverage` (ratio, green,
  direction up) are new built-ins of a new `span` kind. They are appended to the end of
  the catalog and kept out of `default_overview`, so the default dash doesn't shift.
  Bryan's own config opts in (phase `stats-dash-gap-time`). Both are clock-blind: `-k`
  never changes them.
- **Clock pins fill whole gaps:** `~HHMM` is new grammar, so its untyped default can
  mean "fill to the far edge of this stretch" without changing `~n` (still
  `min(25, room)`). Clock-pinned fills never consume planned placeholders.
- **Gap sizes** are neutral size buckets, never judgments: `under_15m`, `15m_to_1h`,
  `1h_to_3h`, `3h_plus`, labelled `Under 15m`, `15m–1h`, `1–3h`, and `3h+`.
- **Coverage display** rounds basis points half up to whole percent, but never shows
  `100%` while any gap minute exists and never `0%` while any tracked minute exists.
- **No new top-level command.** `bob gaps` is deferred: stats, periods, the agenda, and
  the pomodoro token cover every renderer. `bob pomodoro` gains one opt-in flag.
- **Contracts are additive within schema 1.** Nothing needs a `!` commit
  (`decisions:bob-cli-releases-ride-a-daily-train`; never edit Cargo.toml versions or
  CHANGELOG.md). Clients decode every new field optionally and degrade to today's
  rendering against an older `bob`.
- **The idle ribbon partly reopens** `decisions:idle-capture-shows-ledger-agenda`.
  Completed Pomodoros appear as read-only paint, never as rows or click targets. The
  thin-client rule (`decisions:mac-capture-is-a-thin-client`) and the agenda's
  lightweight path stay intact: no whole-vault pass is added to `capture-pomodoros`
  (`decisions:idle-capture-mirrors-walk-attention` rejected exactly that).
- **Rejected:** auto-created sessions; calendar-explained gaps (only 0.8% of gap minutes
  overlap a calendar span); OS or window activity tracking; new notifications or
  banners; numeric goals, streaks, badges, and percentile ranks (`docs/stats.md` already
  rejects productivity scores and streak counters); red or alarm styling for long gaps.

Governing decisions read for this plan: `decisions:today-is-read-from-the-ledger`,
`decisions:off-clock-pomodoros-count-apart`,
`decisions:off-clock-follows-tag-then-note-default`,
`decisions:off-clock-note-defaults-filter-by-task-type`,
`decisions:capture-reserves-clock-tags`, `decisions:capture-sigils-say-where-what-how`,
`decisions:mac-capture-is-a-thin-client`, `decisions:idle-capture-shows-ledger-agenda`,
`decisions:idle-capture-mirrors-walk-attention`,
`decisions:ended-off-clock-events-settle`, `decisions:event-buffers-widen-the-span`,
`decisions:theme-hue-is-config-pin-exempt-area-hash`,
`decisions:bob-cli-releases-ride-a-daily-train`.

## Shared definitions (all phases)

### Canonical semantics

For canonical daily note D, at instant _now_ (today) or day end (past days):

- **Timed session:** a `## Pomodoros` row with a `**HHMM-HHMM**` span that is closed
  (`[t::]`, `[off::]`, or a legacy bare span). Today only, an open row that has already
  started (running, including overdue) also counts, occupying `start → now`. Never
  counted: `()` placeholders, zero-length rows, canceled `[-]` rows, rows not yet
  started, and open rows on _past_ days (those get an `open_past_pomodoro` warning).
- **Interval rule:** intervals are half-open `[start, end)`, so touching sessions
  neither overlap nor gap. A row whose end is before its start wraps (`end + 1440`) and
  is clamped to D's `[00:00, 24:00)` frame. Time a previous day's row carries past
  midnight is not part of D (a documented limitation). Rows sort by time, never by file
  order. The written range is authoritative for position; credit fields (`[t:: Nm]`) are
  ignored for geometry, though credit totals elsewhere are untouched. Times are ledger
  wall-clock, and DST is a documented two-days-a-year limitation.
- **Span:** `[min start, max end]` over timed sessions. No timed session means no span:
  every value is missing.
- **Tracked:** the measure of the union of timed intervals. `worked` and `off_clock`
  split it by clock, and `overlap` is reported separately as a diagnostic.
- **Gap:** a maximal uncovered interval inside the span. Gap Time is the sum of gaps.
  Gaps of 5 minutes or more are _numbered_ (they are the `~n gap` segments `x=` fills)
  and _ranked_ by minutes descending (ties go to the earlier start). Sub-5-minute
  slivers count in the total but stay unnumbered, unranked, and unlabelled. A gap is
  `labelled` when its rank is ≤ 3 and it lasts at least 30 minutes.
- **Open gap (today):** the latest session end → now, while nothing runs and at least
  one session has ended. It is reported apart and never included in Gap Time or
  coverage.
- **States:** `none` (past day, no span), `not_started` (today, no timed session yet),
  `running` (a session is running now), `open_gap` (today, nothing running, at least one
  session ended), and `closed` (a past day with a span). `quality` is `ok` or `partial`.
  It is `partial` when warnings make the number doubtful: `open_past_pomodoro`,
  `multiple_open_pomodoros`, `overdue_pomodoro` (more than 10 minutes past its planned
  end), or `malformed_row`. Overlap alone is a diagnostic, not partial.
- **Periods:** period Gap Time is the sum of daily Gap Time. It is never Monday-first to
  Sunday-last. Period coverage is pooled (Σ tracked ÷ Σ span over days with a span),
  never an average of daily percentages. Today is excluded from completed-period
  comparisons and shown as "so far".
- **Identities** that the vectors must prove: `tracked + gaps = span`, every value is
  non-negative, results are invariant to row order, duplicates, and splitting one
  session into adjacent pieces, and the same day plus the same `as_of` yields the same
  settled totals on every surface.

### The `day_span` block (schema 1, `version: 1`)

One serializer in `src/native/day_span/` produces this block for every surface. Clients
may rely only on these fields:

```json
"day_span": {
  "version": 1,
  "date": "2026-11-29",
  "as_of": "2026-11-29T17:45:00-05:00",
  "state": "open_gap",
  "quality": "ok",
  "span": {"start": "07:35", "end": "17:10", "minutes": 575},
  "tracked": {"minutes": 215, "worked": 190, "off_clock": 25, "overlap": 0},
  "gaps": {"minutes": 360, "count": 12, "numbered": 9},
  "coverage_bp": 3739,
  "live": {"kind": "open_gap", "since": "17:10", "minutes": 35, "fill": "x=~1710"},
  "segments": [
    {"kind": "session", "start": "07:35", "end": "08:00", "minutes": 25,
     "clock": "worked", "name": "PLAN", "line": 31, "hue": null},
    {"kind": "gap", "start": "11:30", "end": "12:55", "minutes": 85,
     "rank": 1, "labelled": true, "segment": "~11", "fill": "x=~1130"}
  ],
  "display": {
    "span": "9h 35m", "tracked": "3h 35m", "gaps": "6h 00m", "coverage": "37%",
    "open": "35m", "open_hint": "x=~1710 fills it",
    "summary": "Day span 07:35 to 17:10, 9 hours 35 minutes: 3 hours 35 minutes tracked, 37 percent; 6 hours in 12 gaps; largest 11:30 to 12:55, 1 hour 25 minutes; open gap 35 minutes since 17:10."
  },
  "warnings": [{"code": "open_past_pomodoro", "line": 61, "message": "…"}]
}
```

- `as_of` is present only for today. `live` is present only in `running` or `open_gap`.
  A running `live` has `kind: "running"`, `since` set to the session start, and the
  session's `line`.
- Segments are in chronological order. Sessions may overlap one another, but gaps never
  overlap anything. The running session is a `session` segment with `"running": true`
  whose `end` is `as_of`'s minute.
- `fill` appears only on today's numbered gaps and on `live` for an open gap. It is
  added by `clock-pin-fills`, so earlier phases ship the block without it. `segment`
  (the current `~n`) is informational only; fills never use it.
- `hue` is bob's root hue slot when the producer already has it, else `null`. Stats
  producers also add `root` (the lead root-parent key) and `type` (the lead type
  component), so Obsidian beads match the lane legend. Clients render the hue Bob
  reports (`decisions:theme-hue-is-config-pin-exempt-area-hash`).
- `display.summary` is the one spoken sentence every surface uses for accessibility.
  `open_hint` is the teaching text for an open gap of 15 minutes or more.

### Visual language and copy deck

| Element        | Obsidian (CSS)                                                                                                 | Mac (SwiftUI)               | Terminal        |
| -------------- | -------------------------------------------------------------------------------------------------------------- | --------------------------- | --------------- |
| Track          | span-scaled, 8 px row; faint 1 px hour ticks under it                                                          | 16 pt fixed row             | ~48 cells       |
| Worked bead    | 6 px, 2 px radius, lane hue (roots in Both/Roots view, types in Types view); 1 px notch between touching beads | root hue slot, else neutral | `█` in hue      |
| Off-clock bead | same hue at a light tint with a 1 px dashed outline                                                            | dash `[3, 2]`               | `▒`             |
| Gap            | 1 px hairline thread in `--text-faint`; never hatched (hatch already means unattributed tracked time)          | `.tertiary` hairline        | `·`             |
| Labelled gap   | `1h 25m`, 10 px tabular `--text-muted`, centred on the thread with background padding                          | only when ≥ 44 pt wide      | —               |
| Open gap       | 1 px dashed thread to now in `--interactive-accent` at ~55%                                                    | accent dashed               | `┄`             |
| Running bead   | filled to now with a 2 px accent leading edge                                                                  | pink (the Now colour)       | `█`             |
| Now tick       | 1 px × 12 px hairline, accent                                                                                  | hairline                    | `│`             |
| Ends           | start time left, end (or now) right; 10 px tabular muted                                                       | caption, monospaced digits  | `07:35 … 17:45` |
| Doubtful data  | `◆ 1 open row needs closing` in `--text-warning`, replacing `% tracked`                                        | `.orange` text              | `◆`             |

Copy (exact strings, shared everywhere):

| Where              | Text                                                                                         |
| ------------------ | -------------------------------------------------------------------------------------------- |
| Fact label / value | `Gaps` / `6h 00m`                                                                            |
| Today hint         | `┄ +35m open`, beside the typical line, mirroring the `◌ +Nm off-clock` hint                 |
| Coverage           | `37% tracked`                                                                                |
| Gap tooltip        | `Gap 11:30–12:55 · 1h 25m`; today adds `· click to copy x=~1130`                             |
| Open gap tooltip   | `Open gap since 17:10 · 35m · counts once the next session starts · click to copy x=~1710`   |
| Session tooltip    | `BUILD 11:00–11:25 · 25m · bob`; off-clock reads `◌ MEET 08:30–08:45 · 15m off-clock · love` |
| Running tooltip    | `BUILD running since 17:20 · 25m so far`                                                     |
| No span            | fact `–`; no ribbon row                                                                      |

Rules for every surface:

- Everything carried by colour is also carried by text (labels, tooltips, spoken
  summary).
- Numerals are tabular. Updates happen at minute granularity with no per-second
  animation, and reduced motion is respected.
- Forced-colours mode maps beads to `CanvasText` and thread to `GrayText`. Light, dark,
  and narrow widths are all verified.
- Warning treatment is reserved for doubtful data, never for a long gap.
- "Gap Time is absence of a session record, not evidence of idleness, distraction, or
  waste" appears in `docs/gap-time.md`.

### Where things live

- bob-cli: `src/native/capture/pomodoro_timeline.rs` (`Timeline::build`, the ≥5-minute
  rule, newest-first numbering), `src/native/capture_language/past.rs` (the reserved
  suffix refusal), `src/native/capture_complete/pomodoros.rs` (segment picker),
  `src/native/capture/pomodoro_past.rs` (pinned preflight), `src/native/stats/`
  (`index.rs` `DailyNoteInputs`, `registry.rs` `BUILTINS`/`MetricSpec`, `metrics.rs`,
  `compute.rs`, `series.rs`, `homes.rs` private `parse_session_interval` and overlaps,
  `report.rs`), `src/native/periods/report.rs` (`FACT_IDS`, `aggregate`, `build_facts`)
  and `brief.rs`, `src/native/capture_pomodoros.rs` and `capture_pomodoros_agenda.rs`,
  `src/native/pomodoro.rs` (`idle_line`, clap definitions; `-g` is free),
  `src/native/task_status_hooks/settle.rs`, `src/native/env.rs` (`BOB_NOW`).
- bob-plugins (`sase repo open bob-plugins`): `plugins/bob-ledger-tools/src/` fragments
  `236-plugin-stats-*`, `237-plugin-stats-models.js`, `238-plugin-stats-block.js`,
  `239-plugin-stats-*`, `239-plugin-day-strip-*`, `239-plugin-period-strip-*`,
  `239-plugin-time-lanes-model.js`, and `styles.css`. Fragments are capped at 1000 lines
  (several are near it), so add new fragments. Previews are
  `scripts/preview-{day-strip,period-strip,stats-block}.cjs`; fixtures are under
  `scripts/fixtures/stats/`.
- bob-mac-capture (`sase repo open bob-mac-capture`):
  `Sources/CaptureCore/CaptureAgenda*.swift`,
  `Sources/BobMacCapture/CaptureAgendaView.swift`, `CapturePanelView.swift`,
  `CapturePanelModel.swift`, `EventTimeRail.swift`, and `docs/idle-agenda.md`. Commit
  `18de389e` (the headline row) is the precedent for the full set of files a new idle
  row touches.
- chezmoi (`sase repo open chezmoi`): `home/dot_hammerspoon/init.lua`,
  `pomodoro_countdown.lua`, `tests/hammerspoon/`, the README "Pomodoro menu bar"
  section, and `home/dot_config/bob/config.yml`.

## Phase details

### span-engine (bob-cli)

Build the engine everything else paints, without changing any user-visible behavior.

1. **Engine.** Add `src/native/day_span/` (pure, no I/O):
   - `SpanRow` inputs come through one adapter over `capture_pomodoros::scan` entries:
     line, start, end, open, clock, name, and canceled.
   - `DaySpanPolicy` holds the date plus `now` for today, or day end otherwise.
   - `compute(rows, policy) -> DaySpan` returns settled totals, the live view, state,
     quality, warnings, and ordered segments, all per the canonical semantics.
   - Gap ranking, `numbered`, and `labelled` are computed here, once.
2. **One interval primitive.** Five copies of HHMM-range parsing exist today
   (`pomodoro_timeline::parse_range_minutes`, the private stats
   `homes::parse_session_interval`, agenda `range_minutes`, `pomodoro.rs`
   `hhmm_to_minutes`, and settle), and their wrap rules differ: the timeline wraps when
   `e <= s` and clips to 1440, while homes wraps when `e < s` and keeps ends past 1440
   for cross-day overlap detection.
   - Introduce one shared parser that returns raw `(start, end)` with the wrap, and let
     each caller clamp.
   - Adopt it in the timeline, the engine, and stats homes, keeping homes' unclamped
     ends.
   - Adopt it elsewhere only where outputs stay byte-identical.
3. **Timeline rebase.** `Timeline::build` takes its gap edges from the engine, keeping
   the same window (`first` start → last closed end), the same ≥5-minute rule, and the
   same newest-first numbering.
   - Every existing capture test and golden must pass unchanged.
   - Add a parity test: at a pinned now, the engine's numbered gaps that end at or
     before the last closed end equal the timeline's Gap segments, byte for byte.
4. **Vectors.** Add `tests/fixtures/day_span/vectors.json` plus a README, following the
   `tests/fixtures/event_buffer/` pattern (`include_str!`). Cover:
   - the union identities, including order, duplicate, and split invariance;
   - empty days; a single session; adjacent sessions; overlaps (including a fully
     contained one and a triple overlap); zero-length, canceled, and placeholder rows;
     out-of-order rows; an overnight row clamped at midnight;
   - sub-5-minute slivers; rank ties; label thresholds; the coverage display clamps;
   - the live states under pinned now: before the first start, at a start, running,
     overdue, open gap, multiple open rows, a not-yet-started open row, rollover, and a
     clock moving backward;
   - past-day open rows; credit-vs-span disagreement. Rust tests load the vectors. JS
     and Swift test only "advance to now", so no mirror is needed.
5. **Serializer.** Add the shared `day_span` JSON writer (the fields above minus
   `fill`), with `display` built from the existing duration formatter and the coverage
   display rule.
6. **Contract doc.** Write `docs/gap-time.md`, a root behavior contract added to
   `mkdocs.yml` next to Stats and Pomodoro homes in both nav trees. It contains:
   - the definition and canonical semantics, the not-idleness sentence, and the "Not:"
     list (off-clock, `#untracked`, `-k untracked`, the agenda's forward `events.gap`
     "free" window, `not_tracked`, Total's overlapping sum);
   - the `day_span` block, and the visual language and copy deck from this plan;
   - limitations;
   - one "Surfaces" subsection stub per later phase (Fills, Stats, Agenda, Periods,
     Obsidian, Capture panel, Menu bar), so later phases fill in only their own section.
     Run `just docs-gen` and `just docs-check`.

Acceptance: `just check` is green, the vectors pass, the timeline parity test passes,
and there is no output change in any existing golden.

### settle-buffers (bob-cli)

`plan_settle` (`src/native/task_status_hooks/settle.rs`) settles ended off-clock Event
Tasks on the bare `event.span`, ignoring `[buffer:: -30m +15m]`. That leaves 10–30
minute phantom gaps before and after settled lunches and visits, and it contradicts
`decisions:event-buffers-widen-the-span` ("The buffered span is what the event
occupies").

- Settle on the buffered span: `max(00:00, start − before)` to `end + after`, using the
  same helper sync and the MEET event run already use.
- An event is "ended" when its buffered end ≤ now.
- Keep trimming around on-clock sessions, the midnight-crossing skip, the ≥5-minute
  pieces, idempotence, and the Event Task completion behavior. Completion still follows
  the meeting clock, as in timed close.
- Already-settled rows are history and are not migrated.
- Tests: extend `src/native/task_status_hooks/tests/settle.rs` and
  `tests/cli/settle_acceptance.rs` with before-only, after-only, both-sides, and
  trimmed-by-a-worked-session buffer cases.
- Docs: `docs/task-status-hooks.md` and `docs/gcal.md` § Off-clock events.

### clock-pin-fills (bob-cli)

Make filling a gap one stable gesture. The grammar lives in bob-cli and
`docs/capture.md` first (`decisions:mac-capture-is-a-thin-client`).

1. **Clock pins.**
   - `x=E~HHMM`: exactly four digits, `0000`–`2359`; the `.` alias for `~` works as it
     does for segments. This replaces today's refusal of three-or-more-digit suffixes
     for exactly four digits; other lengths keep a teaching refusal.
   - Start pin `~HHMM`: the member starts at HH:MM. An **untyped** count fills to the
     far edge of the uncovered stretch containing HH:MM: the gap's end, the tail's T or
     the running wall, or (in the head) the first row's start. A typed count is exact
     under today's guard rules (`!` trims one edge; erase, split, or open overlap
     refuses).
   - End pin `~HHMM+`: the member ends at HH:MM. Untyped, it fills back to the stretch's
     start.
   - A pin inside a closed session, at or after T, or inside a running session refuses.
     The teaching copy names the session and the nearest gaps' tokens, for example
     `11:40 is inside BUILD 11:30–11:45; the next gap starts at 11:45: x=~1145`.
   - Run placement follows the existing rule: a start pin goes on the run's first item,
     an end pin on its last. Nothing records past now.
   - Add capture-parse spans for the suffix using the existing past-segment span kind,
     so Bob Mac Capture highlights it with no change.
2. **Placeholders.** Clock-pinned members never consume planned placeholders or their
   links. An unnamed pinned member records a new unnamed closed row, and a named one
   creates a new closed row even if a same-named placeholder exists. Plain `x=` and `~n`
   keep their current behavior byte for byte.
3. **Whole-gap picker rows.** The `pomodoro_past_segment` picker
   (`capture_complete/pomodoros.rs`) adds a clock row for the tail and for every
   numbered gap, inserting `~HHMM` (the suffix only, never `!`). Its label reads, for
   example, `~1130 gap 1130-1255 · whole 1h 25m`. Order rows tail, then gaps
   newest-first, beside the existing `~n` rows. Typed digits prefix-match both the index
   and the clock.
4. **Fill tokens.** The shared serializer gains `fill` on today's numbered gaps and on
   the open-gap `live` (`x=~HHMM`, untyped). Add a test that, for every day-span vector
   at its pinned now, `bob capture --dry-run '<fill>'` records exactly that gap. This
   proves a hint never proposes a refused run.
5. **Off-clock fills.** A session goes off-clock only by the counted-links rule, so an
   unlinked `x=lunch~1130` lands on Worked. That is the easiest way for this feature to
   corrupt the Worked signal.

   > [!decision] offclock_fills = links An `x=` item may also link one or more existing
   > tasks, so the recorded session keeps those Task Links and is stamped `[t::]` or
   > `[off::]` at write time by the counted-links rule
   > (`decisions:off-clock-follows-tag-then-note-default`). A `love.md` task makes the
   > fill off-clock. Design the spelling in this phase's plan, consistent with the
   > `@route:block-id` / `^route:block-id` link grammar and
   > `decisions:capture-sigils-say-where-what-how`, and complete it from the existing
   > task-link picker. No new clock rule is added.

   > [!decision] offclock_fills = marker Do everything in `links`, plus an explicit
   > task-free off-clock marker on an `x=` item that stamps `[off:: Nm]` with no Task
   > Link. This reopens `decisions:off-clock-pomodoros-count-apart` (counted-links rule)
   > and `decisions:capture-reserves-clock-tags` (edge clock tags are task tags), so the
   > phase plan must choose a spelling that cannot be confused with a task tag, document
   > the new rule in `docs/capture.md`, and record a `PROPOSED FOLLOW-UP:` for the
   > superseding decision record.

   Either way, every fill's preview and result name the clock it lands on (`◌ off-clock`
   or `Worked`). `docs/capture.md` gains a "Filling gaps" recipe: standing life tasks
   (meals, family, errands, commute, rest) under the off-clock `love.md` area, and the
   one-capture fill that uses them.

6. **Docs.** Update `docs/capture.md`: the suffix table, the timeline diagram, the
   reserved-suffix sentence, and the teaching-error rows (replace the `x=2~0800` row).
   Also update `docs/gap-time.md` § Fills and run `just docs-gen` / `just docs-check`.

### stats-gap-time (bob-cli)

1. **Index.** `DailyNoteInputs` (`src/native/stats/index.rs`) keeps only completed rows
   today. Add timed open rows (line, range, name; never placeholders) so stats can
   compute today's live view and lint past days. Existing metric values must not change.
2. **Kind and built-ins.** Add `MetricSpec::Span { measure: gaps | coverage }`, wired
   through `kind_name`, `parse_spec` (and its six-kinds error text), `default_unit`
   (minutes / ratio), `default_color` (gray / green), `default_direction` (down / up),
   `unit_compatible`, and `parameters`. Evaluate it in `metrics.rs` / `compute.rs`
   `evaluate_one`. Append the built-ins `gaps` (`Gaps`) and `coverage` (`Coverage`) at
   the end of `BUILTINS`, and leave them out of `default_overview`.
   - Daily value: `gaps` is settled Gap Time. `coverage` is basis points with `num` =
     tracked and `den` = span, so the existing ratio pooling applies.
   - Today is provisional: settled so far, running counted to now, open gap excluded.
   - Quality: no span is `missing` ("no timed Pomodoros"); the existing pre-adoption
     `not_tracked` rule applies; warnings make the day `partial` with the warning's
     reason.
   - `gaps` gets the Day `typical` automatically (minutes). Coverage, as a ratio, gets
     no typical, which is fine because no strip shows it as a fact.
3. **Parts.** `gaps` gains parts dimensions `gap_size` (the four buckets) and `hour`
   (`"00"`–`"23"`, gap minutes split at clock-hour boundaries). Add a top-level
   `gap_time` window block over the window's complete days:
   - `by_hour[24]`: `{hour, tracked, gaps, coverage_bp, display}`;
   - `by_size[]`: `{key, label, minutes, count, display}`;
   - `top_gaps[]`: up to 5 `{date, start, end, minutes, display}`. The Dash paints these
     without arithmetic.
4. **`day_spans`.** Add a top-level array with one shared block per day of a day-grouped
   range that has a span, plus today in any state when the range includes it.
   - Session segments add `root` and `type`.
   - Keep only the most recent 35 days and set `day_spans_truncated: true` beyond that;
     clients drill down with a one-day range.
   - Never emitted in CSV.
5. **Health.** Add `health.homes.open_past_pomodoros` (a count) and
   `open_past_pomodoro_rows` (`date`, `path`, `line`, `time_range`; capped at 50). This
   catches the ~15 real forgotten open rows that silently turn work into phantom gaps.
   Add warning code `open_past_pomodoro` to human output.
6. **Docs and tests.**
   - `docs/stats.md`: the `span` kind, built-in catalog rows, data quality, health, the
     Schema-1 additions (`day_spans`, `gap_time`), and Limitations (clock-blind, DST,
     carry-in). In "Later", the "day start" item is now covered by the span.
   - Also update `docs/reference/json-outputs.md`, `docs/reference/configuration.md` (an
     overview opt-in example), and `docs/gap-time.md` § Stats.
   - Add hand-derived M-vector rows and fixture-vault days for every quality state.
   - Note in the phase result that bob-plugins' `canonical.json` must be regenerated.
   - Re-measure release `bob stats` on the live vault (baseline ~340–370 ms) and keep it
     within +10%.

### agenda-gap-time (bob-cli)

1. **Agenda JSON.** `bob capture-pomodoros --tasks` adds `day_span` with `as_of` (the
   pinned now, RFC 3339). It is computed from the single read and `scan` the agenda
   already performs, with no extra vault pass.
   - Bead `hue` reuses the agenda's per-entry `pomodoro_homes` resolution, resolving
     closed rows through the same path only if the live-vault and golden timings stay
     within +15 ms; otherwise `hue: null`.
   - Older clients ignore the block.
2. **Human output.** `--tasks` text output gains one coloured text ribbon line on a TTY
   (plain otherwise):
   `07:35 ██·▒··███·· 1h25m ··█▒▒·███┄┄│ 17:45   37% tracked · 6h 00m gaps · ┄ 35m open`.
3. **`bob pomodoro -g|--gaps`.** On the idle line only, print
   `[GAPS <minutes>m <percent>%]` after `[WORKED …]` and before `[LAST …]`:
   `[WORKED 175m] [GAPS 360m 37%] [LAST 1700-1710] — READ`. The value is settled Gap
   Time and the token is omitted when there is no span.
   - Follow `cli_rules.md`: alphabetical options, a short alias, excellent help, and the
     usage line.
   - The `BOB_CLI_USE_SCRIPT` fallback rejects it like `--worked`.
4. **Tests and docs.**
   - New agenda goldens at pinned `BOB_NOW` for running, open gap, not started,
     needs-closing (two open rows), and no-note days.
   - `bob pomodoro` CLI tests for the token.
   - Docs: the agenda JSON section of `docs/capture.md`,
     `docs/reference/json-outputs.md`, `docs/gap-time.md` § Agenda and § Menu bar token,
     and the generated CLI reference (`just docs-gen`).

### periods-gap-time (bob-cli)

1. **Fact.** `FACT_IDS` becomes `worked, reviewed, done, created, review_closed, gaps`.
   - The `gaps` fact is the sum of daily gaps, with `so_far`, quality, and `typical`
     from `build_typical`.
   - It adds `coverage: {value_bp, display}`, pooled over the period's days with a span
     (complete days plus today's provisional value).
   - `aggregate` sums today, so add a pooled ratio path. A hidden metric (`stats.hide`)
     is omitted as usual.
2. **`charts.when`** (additive).
   - **Week:** `kind: "weave"` with a shared hour `axis` (`start`/`end` on whole hours
     from the week's earliest start to latest end, at least 6 hours wide) and seven
     `rows`. Each row has `date`, `label`, `state`, `display.coverage`, `display.gaps`,
     and the compact segments from the day's `day_span` (with `root` / `type`). Future
     days are empty.
   - **Quarter, year, all time:** `kind: "spans"` with one `columns` entry per child
     period (`id`, `tracked`, `gaps`, `span` minutes, `coverage_bp`, displays).
3. **Briefs.** `bob periods brief` facts list Gaps and pooled Coverage. Day briefs
   (`day_facts`) add Gaps, Coverage, and the three largest gaps with times, so drafted
   summaries can state the trend neutrally. Version the brief text if its consumers
   expect it.
4. **Cross-surface parity.** One integration test on one fixture vault at one pinned
   `BOB_NOW` asserts identical settled totals from `bob stats` `day_spans`,
   `bob capture-pomodoros --tasks`, `bob periods show <week>` weave rows, and
   `bob pomodoro -g -w -l`.
5. **Docs.** `docs/periods.md` (six-fact table, coverage, `charts.when`, brief),
   `docs/reference/json-outputs.md`, and `docs/gap-time.md` § Periods.

### day-strip-ribbon (bob-plugins; bob-cli docs)

Open bob-plugins and read its `AGENTS.md`. The Day Strip lives in bob-ledger-tools.

1. **GAPS fact.** Extend `DAY_STRIP_METRIC_IDS` and the skeleton with `gaps`. Bob's
   typical line works unchanged; the ▲/▼ marks follow bob's `typical.relation`.
   - The today-only `┄ +35m open` hint mirrors `dayStripOffClockHint` /
     `dayStripRenderHint`. It is its own keyboard stop that opens Stats with D pinned
     and `gaps` focused.
   - An older bob without `gaps` omits the fact, as `stats.hide` does.
2. **Shared ribbon renderer.** Add new fragments (e.g. `239-plugin-day-ribbon-model.js`
   and `-render.js`) that paint one `day_span` per the visual language. The Period weave
   and the Dash day panel reuse them in later phases.
   - It sits as the top lane, with a legend row (`07:35 → 17:10 · span 9h 35m` left,
     `37% tracked · so far · HH:MM` right) over the track.
   - Bead hues come from the existing root and type lane mappings
     (`timeLaneRootSegments`, `timeLaneThemeSegments`), following the bars switch: roots
     in Both/Roots, types in Types. The visible legend doubles as the ribbon legend.
   - The bars switch must never move between presses.
3. **Live edge.** A 60 s timer, running only while today's note is visible (the
   `calendarEventUpdateClockTimer` precedent), advances the now tick and the open-gap or
   running edge from bob's `as_of`. Data refresh keeps the strip's existing triggers.
   Include `day_span` in the repaint dedup key.
4. **Interaction.**
   - Hovering any segment shows the copy-deck tooltip.
   - Clicking a gap or the open gap (today) copies its `fill` through
     `api.copyChips.copy` (fallback `navigator.clipboard`) with the Copied ✓ flash.
   - Clicking a session opens its ledger line. Clicking blank track opens Stats with D
     pinned and `gaps` focused.
   - The ribbon is one focusable `role="img"` with bob's `display.summary` as its label.
     ←/→ walk segments with a moving tooltip, and Enter acts. Doubtful days show the `◆`
     warning, which jumps to the row.
5. **Toggle.** Add the session command `Toggle Day ribbon` plus `stats.day_ribbon`
   (default true), read like `stats.day_strip`.
6. **Budget and polish.**
   - Update `scripts/preview-day-strip.cjs` budgets and checks (six facts on one line at
     ≥ 540 px if achievable, otherwise use the sanctioned hint fallback) and the budget
     table in bob-cli `docs/stats.md` § Day strip.
   - Verify light, dark, forced colours, reduced motion, and 360–900 px widths. Attach
     preview PNGs as artifacts (`/sase_artifact`).
7. **Fixtures, tests, docs.**
   - Regenerate `scripts/fixtures/stats/canonical.json` from bob-cli and add synthetic
     live-state fixtures.
   - Add node tests for the model, renderer, tick, copy, and keyboard, and add any new
     file to `test:unit`.
   - Docs: bob-plugins `docs/bob-ledger-tools.md`, bob-cli `docs/stats.md` § Day strip,
     `docs/reference/configuration.md` (`stats.day_ribbon`), and `docs/gap-time.md` §
     Obsidian.
   - Run `npm test`, `npm run docs:check`, and `bob plugins sync` (never `-F`; follow
     `AGENTS.md` on refusals).

### period-strip-when (bob-plugins)

1. **Facts.** The `gaps` fact already appears through `report.facts`. Add it to
   `PERIOD_STRIP_METRIC_IDS` (the skeleton), and paint `coverage` as a quiet
   `37% tracked` hint under it, in the `periodStripRenderOffClock` style.
2. **When view.** The chart switch becomes Both → Roots → Types → When, with
   `cycle-period-stats-charts` following. Give When its own switch glyph; an unknown
   stored value falls back to Both, and the stored memory stays independent of the Day
   Strip.
   - **Weeks:** a weave of seven mini-ribbons (4 px beads) on bob's shared hour axis,
     with the weekday label left, coverage right, hour labels below, and today's row
     live. A row opens its daily note, and Alt+Enter opens Stats for that day.
   - **Quarters, years, all time:** one column per child period. The column height is
     its total span, with solid tracked at the bottom and bare gap above, on a shared
     scale. Hover reveals span, tracked, gaps, and coverage, so a short period can't
     impersonate a long one.
   - Keep the existing axis keyboard model (arrows, Home, End, Enter).
3. **Budgets, tests, docs.** Update `scripts/preview-period-strip.cjs` budgets (keep the
   320/270 px frame), add fixtures and tests, update bob-plugins
   `docs/bob-ledger-tools.md`, bob-cli `docs/periods.md` § strip rendering, and
   `docs/gap-time.md` § Obsidian. Run `npm test`, `npm run docs:check`, and
   `bob plugins sync`.

### stats-dash-gap-time (bob-plugins; chezmoi config)

1. **Tiles.** `coverage` renders as a ratio tile (green, pooled headline) and `gaps` as
   minutes (gray, median per day). The tile model already supports both units; verify
   colours and direction marks.
2. **Span-bar focus chart.** When the focus metric is `gaps` or `coverage`, each day's
   bar height is its span, with solid tracked below and bare gap above, from `coverage`
   `num`/`den`. This makes the Goodhart trap visible: a lazy day is a short bar, not a
   good one. Missing days keep the hatch-for-missing treatment.
3. **Gap time panel family.** Add a `statsPanelFamily` branch for the `span` kind. The
   pinned day shows the shared ribbon and a repair list:
   - the largest gaps, with copy-fill buttons today;
   - `◆` open rows needing closing (jump to the row);
   - overlaps. It drills down with a one-day request when `day_spans` was truncated.
4. **Window panels.** Gap-size breakdown bars (minutes and count) and a 24-cell hour
   profile. Each cell's tint is that hour's coverage on a calm sequential ramp (never
   red), with bob's display in the tooltip, painted from `gap_time`.
5. **Overview opt-in.** Open chezmoi. In `home/dot_config/bob/config.yml`, set
   `stats.overview` to the default six plus `coverage` and `gaps`. First verify that the
   installed release `bob` tolerates unknown overview ids. If it does not, record a
   `PROPOSED FOLLOW-UP:` to apply the change after the release train ships the metrics.
   Commit, then run `chezmoi update -a --force` per that repo's gotcha.
6. **Tests and docs.** Update `scripts/preview-stats-block.cjs`, the stats block and
   panel tests, bob-plugins docs, bob-cli `docs/stats.md` § Obsidian Stats block, and
   `docs/gap-time.md` § Obsidian. Run `npm test`, `npm run docs:check`, and
   `bob plugins sync`.

### mac-day-ribbon (bob-mac-capture)

Open bob-mac-capture and read its `AGENTS.md`. Never land uncompiled Swift.

1. **Model.** Add `CaptureAgendaDaySpan` (and segments) decoded with `decodeIfPresent`
   into `CaptureAgendaSnapshot`. Unknown states become `.other`. An older bob gives no
   row; an older Mac ignores the key.
2. **Presentation.** Add a `dayRibbon` row directly under the title row, outside the
   fold ladder (beside the headline row in `render()`), with a pinned `.frame(height:)`.
   - The ribbon covers the past and the calendar rail covers the future: the two never
     merge.
   - Right-aligned totals: `37% · 6h 00m gaps · ┄ 35m open`. The open figure warms to
     `.orange` at ≥ 15 minutes and appends bob's `open_hint`.
   - Fold to a compact one-line text form when the budget is tight, without moving the
     eye line.
   - Add the row kind to every exhaustive switch (`isCalendarKind`, `isSnoozedKind`,
     `showsChip`, `bottomPad`, `content`, the planner's `finish()`).
3. **Drawing.** Use `GeometryReader` with Shapes or Canvas, reusing
   `EventTimeRailGeometry`. Beads use bob's hue slot via `PomodoroHomeColor`. The
   running bead is pink to now, off-clock is dashed `[3, 2]`, gaps are a tertiary
   hairline, and the open gap is an accent dash to a now hairline. Labels show only when
   ≥ 44 pt wide.
4. **Tick.** Add `dayRibbonNeedsTick` (running or open gap) to both `CapturePanelView`
   (`TimelineView(.everyMinute)` gate) and `CapturePanelModel`. The only time math is
   advancing the live edge and open minutes from `as_of` to now. A snapshot whose date
   is not today is never shown.
5. **Accessibility.** The row is one element labelled with bob's `display.summary`, with
   the changing open minutes in `accessibilityValue` so it isn't re-announced every
   minute. Support increased contrast and Reduce Motion.
6. **Tests.**
   - Hand-authored `Tests/Fixtures/agenda-day-ribbon-*.json` for running, open gap, not
     started, needs closing, and no `day_span`.
   - Model decode, presentation, planner, and tick-flag tests.
   - `CaptureAgendaDesignTests` renders at 760/620 in light and dark, and
     height-consistency tests pass.
7. **Docs.** `docs/idle-agenda.md` (a new ribbon section, budget, folding, tick,
   accessibility), the `docs/protocol.md` capability row, and bob-cli `docs/gap-time.md`
   § Capture panel. Run `just docs-check`.
8. **Gate.** `just portable-check`, the scratch compile plus `just typecheck-tests` on
   the Mac, `Scripts/macos-ci-check`, then push and watch the exact-SHA macOS run to
   green with `/sase_monitor`. Attach render PNGs as artifacts.

### menu-bar-gaps (chezmoi)

Open chezmoi and read its `AGENTS.md`.

1. **Command.** Run `bob pomodoro --show-stale --worked --last --gaps`. On exit 2 (older
   bob), fall back to the current command, then to the existing `--last` fallback.
2. **Parser.** `parseBobPomodoroIdle` accepts an optional `[GAPS <m>m <p>%]` between
   `[WORKED …]` and `[LAST …]`. Every other unknown token still hides the item, and
   tests pin that.
3. **Lines.** The tooltip and dropdown gain `Gap time today 6h 00m · 37% tracked` (a
   disabled row; mind the stacking inserts at index 2). The title stays unchanged.
4. **φ anchor.** When `[LAST HHMM-HHMM]` gives today's last end, anchor
   `missingShownEpoch` to that end, so `φ Nm` states the true open gap. Keep the current
   app-local anchor when no last end exists, and keep wake/unlock re-anchoring
   consistent with the new rule.
5. **Tests and docs.** busted specs in `tests/hammerspoon/` for the token, fallbacks,
   lines, and anchor; the README "Pomodoro menu bar" section; and bob-cli
   `docs/gap-time.md` § Menu bar. Commit, then run `chezmoi update -a --force`.

### gap-time-memory (memory)

Use `/sase_memory_write` for every change, then run `sase memory init`. Describe what
actually shipped (read the phase results), not this plan's guesses.

> [!decision] memory_gap_time_term Add the `glossary:gap-time` strand, keyword **Gap
> Time**, aliases `untracked time`, `gaps`, `open gap`, `day span`. Draft:
>
> The minutes inside a day's span that no timed [[pomodoro]] covers, on either clock.
> The day span runs from the start of the day's first timed Pomodoro to the end of its
> last. Worked and [[off-clock-pomodoro]] sessions are both tracked, their union counted
> once, so span = tracked + Gap Time and coverage = tracked ÷ span. Today a running
> session counts up to now; while nothing runs, the time since the last session ended is
> the **open gap**, painted live (`┄ +35m open`) but counted only once a later session
> brackets it. A day with no timed Pomodoro has no span and no Gap Time, never zero.
> Each gap of five minutes or more is a `~n gap` segment, and today's carry a
> clock-pinned fill token (`x=~1130`) that records the whole gap. bob computes every
> value from the ledger at read time; the [[day-strip]], [[stats-strip]],
> [[stats-dash]], [[capture-panel]], and [[mac-menu-bar-pomodoro-indicator]] paint it as
> one day ribbon: sessions as beads, gaps as bare thread. Gap Time means the ledger does
> not say what happened, not that the time was idle or wasted. Not an Off-Clock Pomodoro
> (recorded time; its legacy "untracked" aliases keep that meaning), the `#untracked`
> tag or `-k untracked` lens, the capture agenda's forward `gap` ("38m free"), a Stats
> `not_tracked` day, or Total's overlapping sum. See `docs/gap-time.md`.

> [!decision] memory_surface_strands Correct the strands the epic makes false:
>
> - `glossary:day-strip`: six facts with GAPS, the ribbon lane, and its toggle.
> - `glossary:stats-strip`: six facts, the coverage hint, and the Both/Roots/Types/When
>   switch.
> - `glossary:mac-menu-bar-pomodoro-indicator`: the `--gaps` command, the Gap time line,
>   and the φ anchored to the last end.
> - `glossary:off-clock-pomodoro`: off-clock time counts as tracked in Gap Time, so "the
>   [[day-strip]] facts leave it out" no longer holds for GAPS. Its "untracked" aliases
>   are legacy, with a "Not [[gap-time]]" pointer.

> [!decision] memory_gap_time_records File four records, each citing the shipped commits
> and docs:
>
> - `gap-time-is-read-from-the-ledger`: the canonical semantics, both clocks bracket the
>   span, the open gap kept apart, no span means missing, bob as the only engine, keys
>   never say `untracked`. Reopens on day-frame or worked-bounds demand.
> - `idle-capture-shows-the-day-ribbon`: partly supersedes
>   `decisions:idle-capture-shows-ledger-agenda`, which gets the `superseded-in-part`
>   mark and a back-link.
> - `gap-fill-tokens-pin-the-clock`: clock pins, whole-gap untyped fills, never
>   consuming placeholders, and the chosen `offclock_fills` answer.
> - `settled-events-fill-their-buffers`: partly supersedes
>   `decisions:ended-off-clock-events-settle`, with the same marking.
>
> When this is answered no and no human reviewed the plan, record a
> `PROPOSED FOLLOW-UP:` note on this phase bead instead of filing records.

## Acceptance across the epic

- The same day plus the same `as_of` gives byte-equal settled totals in `bob stats`,
  `bob periods show`, `bob capture-pomodoros --tasks`, and `bob pomodoro -g` (the
  periods-phase test). Every client paints bob's `display` strings and never recomputes
  a total.
- Every gap a surface shows today carries a `fill` whose dry run records exactly that
  gap, and a gap shown is always a gap `x=` can fill.
- Older bob gives no new rows and no breakage on every client; older clients ignore new
  fields. No contract break, no `!`, no version or CHANGELOG edits.
- Gates per repo: bob-cli `just check` and `just docs-check`; bob-plugins `npm test`,
  `npm run docs:check`, and `bob plugins sync`; bob-mac-capture `Scripts/macos-ci-check`
  plus green exact-SHA macOS CI; chezmoi `just test` plus `chezmoi update -a --force`.
- Each visual phase attaches preview or render PNGs (light and dark) as artifacts so
  Bryan can judge the ribbon's beauty directly.

## Success measure and later work

Baseline pooled coverage is 42% (Jun–Nov) and 35% in November. Review after about four
weeks:

- If coverage is flat, the problem is fill friction: prioritize standing life tasks and
  more fill affordances.
- If gap time fell _and_ tracked time fell, the incentive trap is biting: revisit the
  headline framing.

This is a personal before/after comparison, not a causal experiment.

Later, each with its own plan or decision:

- click-to-insert fills in the capture panel (reopens the idle-agenda "row clicks"
  condition);
- inline gap dividers inside `## Pomodoros`, behind their own toggle;
- past-day fills (`x=` is today-only by design);
- a quarter/year hour-profile heatmap;
- a `bob gaps` terminal report, if wanted;
- a `short_gap` series, if the size breakdown proves insufficient.
