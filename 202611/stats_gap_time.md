---
tier: tale
title: Stats Gap Time metrics, day spans, and open-row diagnostics
goal:
  Complete bob-cli-s8.4 with clock-independent gaps and pooled coverage, bounded
  day-span JSON, forgotten-open-row health, tests, docs, and verified performance.
size: medium
proposed_by: bbugyi200.apollo.bob-cli-s8.4
proposed_with: codex/gpt-6-astra
bead: bob-cli-s8.4
status: done
---

- **PARENT:**
  [202611/gap_time.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/gap_time.md)
- **BEAD:**
  [bob-cli-s8.4](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-s8/bob-cli-s8.4.md)
- **AGENTS:**
  - [bbugyi200.apollo.bob-cli-s8.4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-s8.4.md)
- **COMMITS:**
  - [0eef605](https://github.com/bobs-org/bob-cli/commit/0eef6055f3509e2c5e01e0e105d5db8681e06df8)
    — feat(stats): report Gap Time, day spans, and open-past health

# Stats Gap Time: metrics, day ribbons, and forgotten open rows

## Objective and scope

Complete assigned phase `bob-cli-s8.4` (`stats-gap-time`) of `plan:202611/gap_time.md`.
Stats will report settled gap minutes and pooled coverage, publish bounded shared
day-span blocks and complete-window breakdowns, and warn about past timed Pomodoros left
open. Implement this in bob-cli, including tests, docs, and the live-vault performance
check. Close only `bob-cli-s8.4` after verification.

This is one medium implementation tale: the pure geometry engine, serializer, fill
tokens, ratio pooling, and series presentation already exist. No prior implementation or
remaining-work note was recorded on the assigned phase when inspected. Its dependency
`bob-cli-s8.3` is closed. At inspected source `f44863a0`, `56e7e161` introduced the
day-span engine and `392d62ed` published executable fill tokens; Stats still has no span
metric or day-span report. Check for intervening work before implementing.
`sase bead epic-symbols bob-cli-s8.4` currently reports no entries.

## Binding decisions and boundaries

The parent epic's reviewer decisions are final: `offclock_fills = links`, and all three
memory choices are `yes`. This phase does not alter capture grammar or memory; the
authorized memory work belongs to the epic's later phase. Do not re-ask those choices or
create task beads. Record discovered follow-up work on this phase with
`PROPOSED FOLLOW-UP:` notes for the land agent.

Governing records:

- `decisions:today-is-read-from-the-ledger`: derive facts at read time; write no gap
  rows, task fields, counters, or vault caches.
- `decisions:off-clock-pomodoros-count-apart`: preserve Worked/Off-clock/Total credit
  totals and historical stamps. Gap geometry is a union of both clocks and is
  independent of the selected stats clock.
- `decisions:off-clock-follows-tag-then-note-default`: consume recorded session clock
  classification; changing task policy must not rewrite closed history.
- `decisions:bob-cli-releases-ride-a-daily-train`: these are additive schema-1 changes.
  Do not edit package versions or CHANGELOG.md or publish a release.

Preserve the existing default overview, metric order before the two appended built-ins,
closed-session list, existing metric values, and CSV layout. Other phases own period
facts/charts, agenda output, CLI flags, Obsidian and Mac rendering, and the user's
personal configuration. Tell the land/downstream agents that bob-plugins'
`scripts/fixtures/stats/canonical.json` must be regenerated; do not edit plugins here.

## Implementation

### 1. Retain geometry inputs in the single-pass index

In `src/native/stats/index.rs`, retain day-span inputs alongside the unchanged
`DailyNoteInputs.closed_pomodoros`. Reuse the existing `capture_pomodoros::scan` inside
`parse_daily_note` and `day_span::adapter::adapt_scan`; do not scan the vault again.
Keep open timed rows' original line, range, name, clock, and counted links needed for
presentation and diagnostics. Preserve malformed-row evidence. Exclude placeholders,
canceled rows, and zero-length rows according to the shared adapter. Do not add open
rows to `closed_pomodoros` or existing credit calculations.

Add a focused `stats/span.rs` module (or equivalent small module) for request-local
day-span evaluation and report projections. Use the pure engine's `DaySpanPolicy` and
`compute`, with `StatsRequest.now` sampled once. Past days use the past policy; today
uses minutes from that same instant. Reuse computed day facts across metrics, window
summaries, health, and JSON instead of recomputing geometry per metric. Keep this cache
in memory for one request only.

Build today's RFC3339 `as_of` from the pinned wall time and Bob's configured timezone
(host zone only when unconfigured), using existing timezone helpers where available. Do
not sample the clock again or label local time as UTC. Handle ambiguous/nonexistent
local times consistently with existing Bob time resolution and document the existing DST
wall-clock limitation. Keep this boundary testable with pinned time/config.

The shared engine remains authoritative: both clocks bracket the day, written ranges
determine geometry, overlapping intervals count once, overnight ends clamp to midnight,
and carry-in from the previous day is excluded. Today counts started open rows through
now; a trailing open gap is reported separately and excluded from settled gaps and
coverage. Never reconstruct gaps from credited minutes or summed session lengths.

### 2. Register and evaluate the span kind

Add `SpanMeasure::{Gaps, Coverage}` and `MetricSpec::Span { measure: SpanMeasure }` in
`stats/registry.rs`. Require a supported `measure` for a custom span definition and give
field-specific diagnostics for missing or invalid values. Wire every exhaustive match,
including `kind_name`, `parse_spec` and its supported-kinds error, parameters, unit
compatibility, source, defaults, and evaluation dispatch. Defaults are:

| Measure  | Unit    | Color | Direction | Source  |
| -------- | ------- | ----- | --------- | ------- |
| gaps     | minutes | gray  | down      | derived |
| coverage | ratio   | green | up        | derived |

Append `gaps` / `Gaps` and `coverage` / `Coverage` after all existing `BUILTINS`. Leave
`default_overview` unchanged. Existing hide, custom override, explicit selection,
dependency, and since behavior must apply to the new kind. It has no clock override or
task/type filtering: `-k worked`, `-k off-clock`, and `-k total` produce identical span
values and metadata. Formula inputs can use the new evaluated values through the
existing dependency machinery.

Wire the evaluator into `stats/metrics.rs` and `compute.rs::evaluate_one` without
changing other evaluators' semantics. Use the existing Pomodoro-heading adoption
boundary for span metrics, independent of off-clock adoption; apply explicit metric
`since` and the global floor with the existing rules. Before adoption is `not_tracked`;
an eligible day without a span is null/missing with reason `no timed Pomodoros`,
including an empty section. Preserve diagnostic warnings even when there is no numeric
value. A real one-session span has zero gaps and full coverage. A numeric day with
engine warnings is partial and carries their reason. Every today value is provisional.

For coverage set `num = tracked minutes`, `den = span minutes`, and `value` in basis
points. Let existing ratio aggregation pool numerators/denominators across days and
buckets, never average daily percentages. Gaps reuse minute totals, medians, and Day
typical; coverage has no typical. Audit coverage presentation in series output as well
as day-span JSON: round half up, never display 100% with a remaining gap or 0% with
tracked minutes. Scope any formatting changes to span coverage so checklist and journal
ratios retain their behavior.

### 3. Add parts and complete-window gap summaries

Each gaps daily value has minute parts for `gap_size` and `hour`. Bucket each maximal
gap once by its whole length: `<15`, `15..<60`, `60..<180`, and `>=180` minutes.
Keys/labels are `under_15m` / `Under 15m`, `15m_to_1h` / `15m–1h`, `1h_to_3h` / `1–3h`,
and `3h_plus` / `3h+`. Include sub-five-minute gaps in totals, parts, and counts even
though the engine does not number/rank them. Split gap minutes exactly at clock-hour
boundaries into keys `00` through `23`. Each dimension conserves the gap total. Add
readable parts labels without changing existing home labels.

Add typed `gap_time` report structures in `stats/report.rs`, built over complete days in
the displayed window only (exclude today, prior window, lead-in, and future days):

- `by_hour`: exactly 24 ascending entries `{hour, tracked, gaps, coverage_bp, display}`.
  Use integer hours 0–23. `tracked` is the union intersected with that hour across
  eligible days. The denominator is tracked + gaps inside each day's envelope, not 60
  times the number of days; absent observations give null coverage. Supply display
  strings for tracked, gaps, and coverage so clients need no arithmetic.
- `by_size`: four entries in the order above, each
  `{key, label, minutes, count, display}`; zero buckets are explicit.
- `top_gaps`: at most five `{date, start, end, minutes, display}`, largest first, ties
  by earlier date then start. Use ISO dates, HH:MM edges, and the existing minute
  formatter. Include only settled interior gaps.

Reuse the engine's union semantics for hourly tracked time, including overlaps across
clocks. The window summary is clock-independent and present even if the overview does
not select gaps. With no complete span days, hourly/size minute counts are zero, hourly
coverage is null, and top gaps are empty. Document these exact shapes.

### 4. Publish bounded day spans with presentation metadata

Add `day_spans` to Stats JSON using `day_span::schema::to_json_value`, never a second
serializer. For a day-grouped displayed range include days with a span and include today
even in `not_started` when it lies in the range. Coarser grouping need not serialize
historical day ribbons; include today's block if the range includes today. Keep at most
the latest 35 eligible day blocks, output chronologically, and emit
`day_spans_truncated: true` when eligible blocks were dropped. Prior comparison and
lead-in days do not consume this allowance. Clients can fetch a one-day range.

Enrich session segments with lead `root`, lead `type`, and the root hue where available,
using `HomesEngine` and existing type-component routing. Include running sessions'
metadata without treating them as credited closed sessions. Attribute only the bounded
emitted days when possible. Ensure the homes/type catalogs retain entries needed by the
emitted segments even when no Pomodoro metric is selected; audit `prune_home_catalog`
and `report_theme_hues` in `compute.rs`. Avoid held resolver borrows across calls that
remember/resolve roots.

All shared `day_span` fields, executable fills, warnings, quality, and spoken summary
come from the existing writer. Do not let since filters, the 35-block limit, or JSON
presentation truncate the underlying metric/window computations. CSV continues to render
only metric points, with the existing header and empty clock for span rows.

### 5. Report forgotten past open rows

Extend `HomesHealthReport` with `open_past_pomodoros` and `open_past_pomodoro_rows`
containing `{date, path, line, time_range}`. Follow existing window-scoped homes health:
count qualifying timed open rows in the displayed window strictly before today,
independently of clock and metric selection. Keep the count exact and cap detail at 50,
deterministically ordered by date then line. Never count placeholders,
canceled/zero-length rows, today's rows, or future notes.

Surface `open_past_pomodoro` in the shared warning list and human rendering. Reuse the
engine's exclusion/warning semantics rather than implementing another interpretation.
Prevent duplicate warnings when both built-ins or custom span metrics are selected.
These rows remain excluded from occupied time and keep affected day facts doubtful.

## Verification and documentation

Add fixture days under a separate stats span fixture/overlay so M1–M17 and existing
clock fixtures retain their results. Extend the documented M-vector table and tests with
hand-derived expectations. At minimum prove:

- Day A with 08:00–09:00 worked and 10:00–11:00 off-clock has span 180, tracked 120,
  gaps 60, coverage 6667 bp. Day B with one 08:00–08:30 session has span/tracked 30 and
  gaps 0. Their pooled coverage is 150/210 = 7143 bp, not the mean of percentages.
- No note/empty heading, pre-adoption, missing, zero gaps, partial, malformed, open
  past, not-started, running, overdue, multiple-open, and live-open-gap states. Pin now
  and verify the open gap is excluded and the running edge advances.
- The existing day-span vectors still pass: overlap/duplicate/order/split invariance,
  credit/range mismatch, overnight clamping, and executable fills.
- Gap-size boundaries at 14/15/59/60/179/180 minutes, hour-crossing gaps, hourly union
  under overlap, absent-hour nulls, and conservation of all parts/window minutes.
- All clock lenses agree; adoption does not depend on off-clock history; custom span
  metrics, incompatible units, invalid measure, hidden metrics, and formulas work.
- Overview is unchanged, catalog appends two entries, existing closed credits and
  sessions remain unchanged, coverage displays clamp correctly, and CSV has no ribbons.
- Day grouping, coarser grouping with today, 35/36 eligible days, sparse windows,
  one-day drill-down, prior/lead-in exclusion, metadata on running/closed segments,
  50/51 warning rows, and deterministic repeated JSON.

Place focused unit tests beside the new span module and registry/index/series code;
extend `tests/cli/stats.rs` for public JSON, catalog, warning, and CSV behavior. Run
targeted checks first (`cargo test --lib native::stats`,
`cargo test --lib native::day_span`, `cargo test --test cli stats`), then `just check`.
Use `/sase_monitor` for long commands and await the staging command's own exit before
ending a turn. If a failure reproduces identically on clean base, record the exact
evidence as `PROPOSED FOLLOW-UP:` on this phase and do not leave it open for that
unrelated failure.

Update `docs/stats.md` (seven kinds, catalog, quality, health, schema, M-vectors,
limitations, and remove day-start from Later), `docs/reference/json-outputs.md`,
`docs/reference/configuration.md` (an overview opt-in example), and only the Stats
surface section of `docs/gap-time.md`. State that Gap Time is absence of recorded
sessions rather than evidence of idleness, and explain both-clock geometry, union versus
credit totals, open gaps, DST, and previous-day carry-in. Run `just docs-gen` and
`just docs-check`; inspect generated changes. No new CLI option is needed.

Before editing implementation, preserve a release executable built from the clean base
for comparison. Benchmark that and the final release binary on the same read-only live
vault/config, pinned `BOB_NOW`, host, and thread settings. Follow the warm-run method in
`docs/stats.md` Performance: report a cold run separately and medians of nine
interleaved runs for overview and `stats show -a -f json -r 4w`. Compare to the measured
base (historical reference is about 340–370 ms); keep overhead within 10%. Avoid a
second vault pass and do bounded metadata enrichment if needed. Record source
identities, commands, sample counts, timings, and load caveats; verify existing metric
values agree across baseline and final while allowing the additive report fields.

## Completion

Record verification and performance evidence on `bob-cli-s8.4`, plus the downstream
canonical.json regeneration requirement. Re-run `sase bead epic-symbols bob-cli-s8.4`;
resolve any entries or re-key their justfile ownership to the still-open parent/later
phase. Close only `bob-cli-s8.4` with `sase bead close ... --note` after its scope is
verified. Leave `bob-cli-s8` and every ancestor for its land agent. Finish using
`/sase_final`; no manual git commit or release is part of this tale.
