---
tier: tale
title: Period Gap Time facts, When charts, and brief evidence
goal:
  Complete bob-cli-s8.6 with pooled period coverage, shared span charts, brief facts,
  and verified parity across CLI surfaces.
size: medium
proposed_by: bbugyi200.apollo.bob-cli-s8.6
proposed_with: codex/gpt-6-astra
bead: bob-cli-s8.6
status: done
---

- **PARENT:**
  [202611/gap_time.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/gap_time.md)
- **BEAD:**
  [bob-cli-s8.6](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-s8/bob-cli-s8.6.md)
- **AGENTS:**
  - [bbugyi200.apollo.bob-cli-s8.6](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-s8.6.md)
- **COMMITS:**
  - [16c16f6](https://github.com/bobs-org/bob-cli/commit/16c16f6985ba33f55a48e083924edbc8d6456b69)
    — feat(periods): add Gap Time reports and briefs

# Complete period Gap Time reporting for bob-cli-s8.6

## Outcome and scope

Complete the `periods-gap-time` phase of `plan:202611/gap_time.md`, assigned as
`bob-cli-s8.6`. Period reports gain the sixth Gaps fact with pooled coverage, a When
chart payload, and the same Gap Time evidence in agent briefs. One pinned fixture proves
agreement with stats, capture agenda, and the idle Pomodoro token.

This is one bounded coding task: the span engine, metrics, metadata enrichment, and
other CLI surfaces already exist. No previous-work notes or recorded unfinished
implementation were present on this phase when inspected. A child epic is unnecessary.
Recheck the assigned bead and current tree before coding so work that lands during
approval is reused.

## Governing context

Read the parent artifact through `sase artifact read`, and the assigned bead with
`sase bead read bob-cli-s8.6 -r "Need approved scope and current phase notes"`. The
parent's reviewer decisions are final: `offclock_fills = links`, and its three memory
decisions are `yes` with their explicitly named allowlists. This phase does not change
capture grammar or memory. The parent epic's dedicated memory phase owns the approved
glossary and decision-record updates.

Governing decisions:

- `decisions:today-is-read-from-the-ledger`: derive facts at read time; never persist
  gaps, counters, or synthetic sessions in the vault.
- `decisions:off-clock-pomodoros-count-apart`: preserve Worked credit and clock
  semantics. Gap geometry unions both clocks; it is independent of `-k`.
- `decisions:theme-hue-is-config-pin-exempt-area-hash`: reuse Bob's supplied root/type
  metadata and hues; do not invent a second attribution policy.
- `decisions:bob-cli-releases-ride-a-daily-train`: keep these additions compatible; do
  not edit Cargo versions or CHANGELOG.

Read `docs.md` through `/sase_memory_read` before the documentation changes. The parent
epic's canonical semantics apply: half-open wall-clock intervals, overlaps counted once,
running time counted through the captured `now`, an idle open tail excluded from settled
totals, and no span represented as missing in metrics. Daily gaps sum across periods;
coverage pools tracked/span numerators and denominators. Completed-period comparisons
exclude today.

## Evidence and implementation seams

The inspected tree contains `0eef6055` (stats Gap Time), `8f14d096` (agenda and idle
token), and `392d62ed` (executable fill tokens). Do not reimplement them.

- `src/native/periods/report.rs`: `FACT_IDS` still has five entries.
  `load_daily_metrics` makes one day-grouped stats computation covering the requested
  period and typical history. `daily_metrics_from_report` currently discards
  `StatsReport.day_spans`. `aggregate` sums every numeric value, which would incorrectly
  sum coverage basis points. `build_facts`, `build_typical`, `render_human`, and the
  future-period branch are the integration points.
- `src/native/stats/span.rs`: `SpanCache` already computes and serializes shared day
  spans, including executable fills; it enriches session root/type/hue. Coverage daily
  points carry `num = tracked`, `den = span`. Its display helper clamps percentages away
  from a false 0% or 100%.
- `src/native/stats/compute.rs`: day-span JSON is capped at the most recent 35 eligible
  dates; metric points are not capped. A week plus four prior weeks fits this cap, and
  the requested week is at the end of that range. Long-period totals must come from
  metric points, never that capped JSON array.
- `src/native/periods/children.rs`: `column_specs` defines the chart axis (days for
  weeks, weeks for quarter/year, quarters for all time). `child_specs` instead defines
  parts-table children (quarters for year, years for all time). Use `column_specs` for
  When so it aligns with the existing strip chart axis.
- `src/native/periods/brief.rs`: period facts project `report.facts`; day facts use an
  already-read `StatsIndex`. The invocation captures `now` once. JSON success schema and
  `brief_version` are 3 / `brief v3`; shared error schema is
  1. Existing facts are a variable-length list and consumers/tests use labels.
- Tests live in `tests/cli/periods.rs`, `tests/cli/stats.rs`, and module unit tests. Add
  a focused `tests/cli/periods_gap_time.rs` registered in `tests/cli/main.rs` rather
  than greatly expanding the existing period suite.

## Implementation

### 1. Carry span evidence and pool coverage

Append `gaps` to `FACT_IDS`, retaining the five existing facts and their order. Include
`gaps` and `coverage` in the internal stats selection even when hidden, as Worked
already does for chart data. Only visible facts enter `facts[]`.

Retain the returned shared day spans in `DailyMetrics`, indexed by date, before moving
the remaining report fields. Keep the existing one-computation report path; no per-day
subprocesses or additional vault scans are needed.

Add a small pooled-coverage aggregation path over the observed daily points. Include
valid complete points and today's valid provisional point, sum `num` and `den` with safe
integer arithmetic, and compute basis points half up. No valid denominator yields `null`
and `–`; no-span days contribute neither zero denominators nor invented tracked minutes.
Preserve missing/not-tracked/partial quality through the existing combination rules.
Share the ratio calculation with the existing stats helper if a small visibility change
is needed, and reuse `stats::span::format_coverage` for the percentage clamp. Do not use
the stats summary headline, which intentionally excludes today.

The Gaps fact uses the existing sum, quality, `so_far`, and `build_typical` machinery.
Add exactly this hint shape:

```json
"coverage": {"value_bp": 7143, "display": "71% tracked"}
```

For no pooled span use `{ "value_bp": null, "display": "–" }`. This `display` is the
ready-to-paint hint; shared day-span `display.coverage` remains the existing bare
percentage. Coverage is a supporting value, not a seventh strip fact. Hiding `gaps`
hides its entire fact and hint. Hiding the standalone stats `coverage` metric does not
disable the supporting hint or chart calculations. Render the coverage hint next to Gaps
in human `periods show` output as well.

### 2. Emit `charts.when`

Keep `charts.version = 1`, Roots, Types, lanes, columns, children, and groups
compatible. Add a focused `src/native/periods/when.rs` module if useful to keep geometry
presentation out of the already-large report module.

For a week emit `kind: "weave"`, an `axis`, and exactly seven Monday–Sunday `rows`. Fix
the wire details here and document them:

- `axis: {start, end}` uses integer minutes from midnight, both multiples of 60, within
  0–1440. Floor the earliest session start and ceil the latest span end or today's live
  endpoint. Extend a shorter range to at least 360 minutes, first toward later hours
  then earlier if midnight prevents that. Empty weeks use 08:00–14:00 (480–840). Live
  paint may extend the axis but never totals.
- Each row has `date`, `label`, daily-note `path`, and `state`; shared states are
  `closed`, `running`, `open_gap`, `not_started`, and `none`. Future slots use `future`
  and have no segments or numeric evidence, even if a future note contains timed rows.
- On an available shared block, carry `day_span` unchanged as the canonical evidence
  object, and expose its `segments` and `display` on the row. Carry `quality`, optional
  `as_of`, and optional `live` for the thin renderer. Preserve gap fills, ranks, warning
  objects, spoken summary, and session `root`/`type`/`hue`; do not reconstruct their
  contents in periods.
- Absent past spans have `day_span: null`, `state: "none"`, empty segments, and
  `display.coverage` / `display.gaps` equal to `–`. Retain available metric quality and
  date-scoped warning evidence. Today still uses its shared block in `not_started`, even
  without a note. Future slots use `day_span: null` and the same empty display shape.
  Never interpret the shared serializer's raw no-span counters as a zero-valued metric.

For quarter, year, and all time emit `kind: "spans"` and `columns` in exactly
`column_specs` order, with matching IDs. Each entry includes `id`, `label`, `path`,
`start`, `end`, `state`, `quality`, `so_far`, nullable integer `tracked`, `gaps`,
`span`, nullable `coverage_bp`, and `display: {tracked, gaps, span, coverage}`. Sum
coverage numerators and denominators over each clipped child window;
`gaps = span - tracked` on the same valid span evidence. Display minute totals using the
existing formatter and coverage as a clamped percentage. All-missing and future entries
have null numbers and `–` displays. Partial spans retain observed values and quality.

The whole-period Gaps sum must equal the sum of valid chart-column gaps under the
built-in metric configuration; tracked + gaps = span in every valid column. No number is
affected by the selected clock lens. Existing future reports still avoid a stats
computation and return their empty When slots.

### 3. Add Gap Time to briefs

Period brief facts carry the new Gaps fact and a following `Coverage` fact whose display
is copied from the Gaps coverage hint. Preserve existing `facts.coverage`, which means
logged-day/range coverage and is a different concept. Omit the paired rows when the Gaps
fact is hidden. Preserve typical words and provisional labeling.

For a day, compute its shared span from the brief's existing `StatsIndex` and the same
captured `now` through `SpanCache`/the existing serializer, without another scan. Store
the prepared evidence in the context. Append Gaps and Coverage to day facts (respect
`stats.hide` for these added facts), and add `facts.top_gaps`, at most three ranked
settled gaps, with `{start, end, minutes, display}`. Use engine rank order, including
5–29 minute ranked gaps; the 30-minute visual-label threshold does not suppress brief
evidence. Exclude the open tail and unranked sub-five-minute slivers from this list
while retaining all settled minutes in the total.

Markdown renders the same facts and largest-gap time ranges as JSON. Briefs show no-span
evidence as missing, make today provisional, and include a concise quality caveat for
questionable spans. Future day briefs must not turn future timed rows into completed
evidence. Keep event titles private: the added list contains gap times and durations
only, not session names or task titles.

Retain `brief v3`, success schema 3, error schema 1, and existing instruction versions:
these are additive fact rows and an optional evidence list, with no renames/removals or
changed meaning of existing fields. Document this addition under the existing brief
contract. Preserve token budgets and required instructions/facts; extend existing
heavy-brief checks rather than changing their ceilings.

### 4. Verify semantics and cross-surface agreement

Use isolated temporary vaults and pinned `BOB_NOW`/timezone/config as existing CLI tests
do. Do not read or mutate Bryan's live vault. Include hand-derived expectations, not
just comparisons between two implementations.

One integration fixture should exercise all four public producers in one test. For
example, pin Wednesday 2026-12-02 at 12:30:

- Monday: 08:00–09:00 Worked and 10:00–11:00 off-clock: tracked 120, span 180, gaps 60.
- Tuesday: one 30-minute session: tracked/span 30, gaps 0.
- Today: Worked 08:00–09:00 credited as 30m, off-clock 10:00–11:00, Worked 10:30–11:30
  credited as 60m. Union tracked 150, span 210, gaps 60, overlap 30, coverage 7143 bp /
  71%; the 60-minute open tail is excluded. Include task links/root/type config to
  exercise metadata. A future placeholder and canceled row must not change these totals.

Assert the same settled `span`, `tracked`, `gaps`, `coverage_bp`, and matching display
fields from `stats show gaps coverage -r <today> -f json`,
`capture-pomodoros --tasks -f json`, and today's week weave `day_span`. Assert
`[GAPS 60m 71%]` from `pomodoro -g -w -l`; its Worked credit remains 90m, not union
geometry. Compare `as_of` on the JSON surfaces with a configured timezone. Metadata may
legitimately differ on the agenda, so do not require the entire enriched block to equal
it byte-for-byte.

The week's expected pooled values are tracked 300, span 420, gaps 120, coverage 7143 bp;
the mean of daily percentages would be different. Also verify day/period brief JSON and
Markdown against these values.

Add focused cases for:

- all three clock lenses; hidden Gaps and hidden coverage support; no span,
  pre-adoption, and partial open-past-row data; honest nulls rather than zeros;
- current-week running and not-started rows, future/empty weeks, axis minimum width and
  24:00 boundary, retained fill/root/type/hue metadata;
- closed-period typical values, minimum usable history, all-time no typical, and no
  comparison relation while current;
- quarter/year/all-time column identity and partitions (including 53-week 2026/Q4's
  fourteenth week), and totals over more than 35 span-bearing days;
- coverage display clamps with a tiny nonzero gap and tiny tracked fraction;
- three-largest-gap order/ties, open tail exclusion, no event-title leakage, and
  existing brief budgets;
- unchanged existing Roots/Types invariants and read-only vault bytes.

The running case compares JSON surfaces; the idle Pomodoro token is correctly absent
while a session runs. Reuse existing fixtures/helpers where practical without changing
their established expectations for unrelated metrics.

### 5. Document and finish this phase

Update `docs/periods.md` with the six-fact order, pooled hint and hide behavior, the
exact When payload including axis units and no-data states, daily/period brief
additions, and the distinction from logged-day coverage. Update
`docs/reference/json-outputs.md` and replace the future-tense Periods section and
definition caveat in `docs/gap-time.md`. Describe the producer contract; do not claim
the plugin renderer from another phase has shipped. Preserve published anchors. No new
CLI options or generated help changes are needed.

Run targeted period/Gap Time unit and CLI tests first, then formatting, `just check`,
and `just docs-check`. Use `/sase_monitor` for long commands, waiting for the staging
command itself to finish and finalizing its handoff as required. If a failure reproduces
identically on a clean base, record a `PROPOSED FOLLOW-UP:` note on `bob-cli-s8.6` with
the reproduction and any existing tracking bead, then finish the phase; do not leave it
open for that unrelated failure. Do not create task beads.

Before closure run `sase bead epic-symbols bob-cli-s8.6` again (none existed at planning
time). Resolve any remaining symbols, or re-key them to a still-open parent/later phase
where ownership belongs. Record the concrete When contract and passing checks for the
downstream `bob-cli-s8.8` worker in this phase's completion note. Close only the
assigned phase with
`sase bead close bob-cli-s8.6 --note "<implementation and verification evidence>"`.
Never set its status by hand, reopen it, or close `bob-cli-s8` or an ancestor. Finish
through `/sase_final`.
