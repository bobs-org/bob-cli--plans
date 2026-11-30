---
tier: tale
title: Gap Time day-span engine and capture compatibility
goal:
  Complete bob-cli-s8.1 with a shared pure interval engine, stable x= behavior,
  conformance vectors, and the Gap Time contract.
size: medium
proposed_by: bbugyi200.apollo.bob-cli-s8.1
proposed_with: codex/gpt-6-astra
bead: bob-cli-s8.1
status: done
---

- **PARENT:**
  [202611/gap_time.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/gap_time.md)
- **BEAD:**
  [bob-cli-s8.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-s8/bob-cli-s8.1.md)
- **AGENTS:**
  - [bbugyi200.apollo.bob-cli-s8.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-s8.1.md)
- **COMMITS:**
  - [56e7e16](https://github.com/bobs-org/bob-cli/commit/56e7e161261d0cde8296e49690c86b09e4fe8c54)
    — feat(day-span): add pure Gap Time engine, conformance vectors, and contract

# Gap Time: pure day-span engine and capture compatibility

Implement the `span-engine` phase of `plan:202611/gap_time.md`, assigned as
`bob-cli-s8.1`. Deliver the reusable Rust engine, its serializer and conformance
vectors, the shared interval primitive, the behavior-preserving timeline rebase, and
`docs/gap-time.md`. This is one bounded coding agent's work in bob-cli.

## Scope and authority

The assigned phase was in progress with no prior-work notes when inspected. At
`cdd2b8f6`, neither `src/native/day_span/`, its fixture directory, nor the contract doc
existed; path history showed no earlier implementation to retain. Recheck the bead and
current tree before coding, since other epic phases may land meanwhile.

Read `sase bead read bob-cli-s8.1 -r "Need the assigned scope and latest notes"` and the
approved parent artifact with `sase artifact read`. Do not reopen or manually change the
phase status. This tale fulfills this phase, not the whole parent epic.

The parent's reviewer choices are final: `offclock_fills = links` and all three memory
choices are yes. This phase adds no fill grammar or memory. The separate memory phase
owns the authorized glossary and decision records. Keep stats/agenda/ periods public
output, buffer settling, UI work, and all linked repositories out of this phase. Add no
CLI options, version changes, or CHANGELOG changes.

Governing decisions:

- `decisions:off-clock-pomodoros-count-apart` and
  `decisions:off-clock-follows-tag-then-note-default`: read the stored session clock;
  bare historical spans retain off-clock meaning. Do not resolve today's task tags to
  reclassify history or change existing credit-based Worked totals.
- `decisions:today-is-read-from-the-ledger`: the parent applies the read-time ledger
  principle to Gap Time. No gap rows, fields, or counters are written.
- `decisions:theme-hue-is-config-pin-exempt-area-hash`: accept optional resolved
  presentation metadata; do not invent a second hue resolver.
- `decisions:bob-cli-releases-ride-a-daily-train`: this phase preserves existing
  CLI/JSON contracts, with no release/version/changelog work.
- `decisions:decision-rules-are-read-at-planning-time`: these records and the decisions
  roster were read when authoring this plan.

## Existing seams and compatibility constraints

- `src/native/capture_pomodoros.rs` owns `scan`, `PomodoroScan`, and `PomodoroEntry`.
  Entries carry one-based lines, normalized ranges, placeholder flags, state, and status
  symbols. Canceled `[-]` rows are already excluded by the underlying ledger parser.
  Fenced and nested rows are excluded too.
- `src/native/capture/pomodoro_adjust.rs` owns `session_clock`, `SessionClock`, and the
  historical bare-span and conflicting-key behavior. Use it for clocks.
- `src/native/capture/pomodoro_timeline.rs` owns `TimedRow`, `collect_timed_rows`,
  `Timeline::build`, `Segment::label`, and the capture placement API. Preserve
  signatures used by capture callers. Numbering interleaves closed sessions and gaps,
  sorting by end descending, start descending, then line descending.
- `src/native/stats/homes.rs` has a private `parse_session_interval`; overlap detection
  intentionally keeps an overnight end above 1440 so it can compare sessions on
  consecutive dates. Its parser accepts compact or colon-separated times, including
  surrounding spaces.
- `src/native/stats/series.rs::format_minutes` already renders `35m` and `1h 25m`; reuse
  it. Register the new module in `src/native.rs`.

The old placement timeline is not the default daily reporting window. It clamps `now`
and the separately supplied rounded placement limit `t` to 0..1440, selects rows with
`start < t`, and computes numbered gaps only from the earliest selected start through
the last closed end. Open rows occupy start..t in that window. Head/tail, walls, row
ordering, tie breaks, labels, error strings, and rounding all remain byte-identical. In
particular, neither the live running session nor a gap between the last closed row and
that session may renumber existing `~n` tokens.

## Implementation

### 1. Shared interval parsing and scan adapter

Create a small pure interval module under `src/native/day_span/`. Provide one parser
returning a half-open minute interval, with `end += 1440` only when `end < start`. Equal
endpoints occupy no time. Keep day clipping at the caller, not inside the parser.
Preserve accepted ledger formats and stats' existing input behavior; reject invalid
hours/minutes and malformed input without UTF-8 slicing panics. Retain tiny caller
adapters if necessary to preserve signatures.

Adopt it in the day-span adapter, capture's timed-row reader, and stats homes. Remove
those duplicated wrap calculations. Do not broaden the change into agenda, settling, or
every time helper: adopt other callers only if needed and their output can be shown
unchanged. Pin homes' `2200-0100` result as `(1320, 1500)`, while day-span geometry
clips the same row to `(1320, 1440)`.

Add a pure adapter accepting note contents plus an existing `PomodoroScan`. It must also
support a convenience scan-once entry point for callers that do not already have a scan.
Preserve source line/name/range information for capture. `SpanRow` contains line,
start/end, open/canceled state, clock, and name; optional already-resolved hue/root/type
can be attached without any vault access.

The adapter uses existing scan entries and their source lines, including `session_clock`
for classification. A scan entry with neither a valid range nor a real placeholder is a
`malformed_row`, not an empty day silently. Normal placeholders and zero-duration rows
are excluded without false warnings; canceled rows remain excluded, and synthetic
canceled inputs to `compute` are ignored. Do not change the scanner's existing public
serialization or warnings.

### 2. Pure canonical computation

Expose `compute(rows, policy) -> DaySpan` and explicit input diagnostics, using small
typed structs/enums. `DaySpanPolicy` carries the ledger date and a pinned today/as-of
instant, or a past-day policy. Obtain clocks outside the engine; there is no I/O,
environment lookup, cache, or implicit call to the wall clock.

Implement the parent semantics:

- Count closed timed sessions on both clocks by their written geometry, ignoring credit
  amounts for geometry. Today, started open sessions occupy start..now, including
  overdue sessions. Exclude not-yet-started rows, placeholders, zero-length written
  ranges, canceled rows, and past-day open rows.
- Clip geometry to the ledger date's 0..1440 frame; no prior-day carry-in. Keep stored
  closed endpoints authoritative. Recomputing at an earlier pinned clock must never
  yield a negative interval or preserve stale elapsed minutes.
- Form the span from the eligible first start and last effective end. Union half-open
  intervals, merging adjacency, and subtract the union from the span. Every maximal
  uncovered interval counts, including one-to-four-minute slivers. No timed span means
  missing totals and coverage, not zero.
- Keep a running row at its exact start as a running state with zero elapsed minutes;
  avoid division by zero. A zero-width envelope has null coverage.
- Compute `tracked`, `gaps`, and integer `coverage_bp`, with half-up rounding. Keep
  per-clock geometry separate from existing credit metrics. For a disjoint breakdown of
  union time, give a minute covered by both clocks to Worked once; Off-clock receives
  the remaining covered minutes. Document and vector-test this overlap tie rule.
  `overlap` is the duration covered by two or more session intervals, counted once even
  for a triple overlap; it does not lower quality.
- Rank only gaps of at least five minutes, longest first and then earlier start. Label a
  gap only when rank <= 3 and duration >= 30. Keep chronological session and gap
  segments with original overlapping session rows intact.
- Keep today's open tail separate: latest effective ended-session end..now while nothing
  runs. It changes neither settled gap minutes nor coverage. At zero elapsed tail,
  report an open-gap state with zero live minutes consistently.
- States are `none` for a past day with no span, `not_started` for today before a timed
  session starts, `running`, `open_gap`, and `closed` for a past span. No previous-day
  live edge survives rollover.
- Produce deterministic, line-addressable warnings for `open_past_pomodoro`,
  `multiple_open_pomodoros`, `overdue_pomodoro` (>10 minutes beyond planned end), and
  `malformed_row`. Any makes `quality: partial`; otherwise `ok`. Keep all eligible
  running intervals in the union when several are open; choose the latest started row,
  then line, for the singular live descriptor and retain the warning so the output
  cannot imply that the ledger is unambiguous.

Use a sort/merge or boundary sweep, not per-minute allocations proportional to the
number of rows. Separate union/gap primitives from presentation so later stats and
agenda adapters can reuse them without new scans or time arithmetic.

### 3. Rebase the capture timeline through the same engine

Provide an explicit compatibility catalog/window helper inside `day_span`. It shares
normalized intervals and union/gap subtraction with `compute`, but accepts the legacy
first-start..last-closed-end bounds and open-wall cutoff `t`. Move gap eligibility and
catalog numbering into this shared layer so capture and reporting cannot independently
derive divergent indices. The timeline continues to own its placement-specific pins,
walls, head/tail, and errors.

Replace the hand-written union/subtraction loop in `Timeline::build` with this helper.
Keep every closed row in the catalog even when it overlaps another. Reuse the catalog
when associating reporting gaps with existing `~n` selectors. Do not number only gaps
and accidentally turn old `~2` into a different token.

The full reporting envelope can contain a newly bracketed gap after the last closed end
when a session is running. It counts and ranks normally but is outside the legacy
numbered catalog. Represent that fact explicitly: `numbered` counts all gaps meeting the
parent's five-minute eligibility rule, while `segment` is optional when there is no
existing `~n`. Never invent a selector or renumber capture to decorate it. The later
clock-pin phase adds stable fills for these gaps; document this boundary alongside the
distinction between gap rank and capture index.

Add a parity test at pinned time comparing engine catalog gap start/end, indices, and
exact labels to `Timeline` Gap segments through last closed end. Cover ordinary days,
overlap, slivers, stale/running walls, future rows around the rounded `t` boundary, tied
ends, and midnight clipping. Include the current 0730-0800 / 0830-0900 example, whose
gap is still `~2 gap 0800-0830`.

### 4. Shared schema-1 serializer

Add a typed shared writer in `src/native/day_span/`, independent of any command. It
emits `version: 1`, `date`, optional today-only RFC3339 `as_of`, `state`, `quality`,
nullable `span`, `tracked`, `gaps`, and `coverage_bp`, chronological `segments`,
optional `live`, `display`, and `warnings`.

- `span`: start/end in HH:MM plus minutes; render end-of-day as `24:00` so it cannot be
  confused with start-of-day. Capture retains its existing `0000` label.
- `tracked`: minutes, worked, off_clock, overlap.
- `gaps`: minutes, count of all maximal gaps, and count meeting the five-minute numbered
  eligibility rule.
- Session segments: kind, start/end/minutes, clock, name, line, hue (null when
  unresolved), and `running: true` only for started open rows. Allow producers to supply
  resolved root/type without doing any attribution inside the engine.
- Gap segments: kind, start/end/minutes, optional rank and legacy `segment`, and
  labelled. Slivers have no rank/index/label.
- Live running: kind, since, minutes, line. Live open gap: kind, since, minutes.
- Display: span/tracked/gaps/open duration strings, coverage, and one coherent
  accessibility summary. Half-up coverage display stays below 100% if any gap exists and
  above 0% if any tracked minute exists. Missing values display `–`. Summaries
  distinguish settled totals, live elapsed minutes, and doubtful rows.

Do not emit `fill` or advertise an executable `x=~HHMM` hint yet; that grammar does not
exist until `clock-pin-fills`. Leave a clear extension point for the later >=15-minute
`open_hint` teaching text. Public commands do not emit the new block in this phase, and
all current command goldens remain unchanged.

Keep production lint clean without making unrelated endpoints consume the block
prematurely. If unused future-facing entry points need temporary allowances, scope them
narrowly and annotate the later consumer. If using SASE epic-symbol allowances, key them
to the still-open parent `bob-cli-s8` or actual consuming phase, never to `bob-cli-s8.1`
at closure.

### 5. Conformance vectors and contract

Create `tests/fixtures/day_span/vectors.json` and a README modeled on
`tests/fixtures/event_buffer/`. Rust unit tests load them with `include_str!`. Use
independently hand-calculated expected intervals/totals, warnings, state, rank, and JSON
fields. Do not generate expected values with the engine under test.

Cover empty/past/today days, a single session, adjacency, both clocks, bare legacy
spans, containment, triple and cross-clock overlap, canceled/placeholder/ zero/malformed
rows, unordered rows, overnight clipping, no carry-in, slivers, 5-minute eligibility,
rank ties, the 30-minute and top-three label limits, coverage rounding/clamps, and
credit-vs-span disagreement. Cover before/at the first start, running, exact planned end
and +10/+11 minutes, an open tail, multiple open rows, future-start open rows, rollover,
backward clocks, and past-day open rows. Include null/no-span and zero-width-running
serialization.

Add metamorphic checks for nonnegative totals and `tracked + gaps = span`, and
invariance of geometric totals under row permutations, duplicate sessions, and splitting
a session into adjacent pieces. Source line/segment counts, warning attribution, legacy
capture indices, and overlap diagnostics are not expected to remain identical after
modifying the underlying source rows.

Write `docs/gap-time.md` as the root behavior contract. Include the definition,
canonical interval/state/quality rules, numbered-catalog boundary above, schema and
example, accessibility summary, the parent's visual language and exact copy deck, and
the sentence: "Gap Time is absence of a session record, not evidence of idleness,
distraction, or waste". Distinguish off-clock time, `#untracked`, `-k untracked`, the
forward agenda `events.gap` free window, Stats `not_tracked`, and Total's overlapping
sum. Explain wall-clock/DST, carry-in, credit/geometry, and overlap-breakdown
limitations. Include period sum and pooled coverage rules for later consumers without
implementing them.

Add Surfaces subsections Fills, Stats, Agenda, Periods, Obsidian, Capture panel, and
Menu bar. Mark them as later integrations; do not claim UI/flags/fills have shipped.
Preserve the parent's future copy deck as the integration contract. Add the page near
Stats/Pomodoro homes in both `mkdocs.yml` navigation trees. Run `just docs-gen` and
review generated contract/navigation artifacts. There should be no CLI reference changes
because no CLI behavior changed.

## Verification and completion

Run focused tests while iterating: the new day-span vectors and properties, existing
`pomodoro_timeline` unit tests, stats homes interval/overlap tests, and capture
past-placement/completion integration tests. Then format with `cargo fmt --all` and run
the required `just check` and `just docs-check` gates. Existing capture and command
goldens must pass unchanged. Inspect the final diff for accidental version, memory,
public-output, or unrelated generated changes.

Use `/sase_monitor` for long verification commands; stage and finish through
`/sase_final` according to those skills rather than ending with a live process. Do not
reopen planning merely because the work needs several verification runs.

If a failure reproduces identically on an unmodified base, record the exact failure and
baseline evidence as `PROPOSED FOLLOW-UP:` on `bob-cli-s8.1`, citing an existing
tracking task when known. Do not create beads; the parent land agent triages follow-ups.
Such a confirmed baseline failure does not prevent closure.

Before closing, run `sase bead epic-symbols bob-cli-s8.1`; resolve every entry or re-key
it to a still-open actual consumer. Once the entire phase scope is implemented and
verified, run only
`sase bead close bob-cli-s8.1 --note "<engine, parity, unchanged goldens, and gate evidence>"`.
Do not close `bob-cli-s8` or any other ancestor. Report the reusable API and any
catalog/serialization boundary needed by the next phase, then finish through
`/sase_final`.
