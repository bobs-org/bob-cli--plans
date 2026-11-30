---
tier: tale
title: Mac idle agenda day ribbon
goal:
  Render Bob's day-span ribbon with live minute updates, stable layout, accessible
  summaries, and verified macOS builds for bob-cli-s8.10.
size: medium
proposed_by: bbugyi200.apollo.bob-cli-s8.10
proposed_with: codex/gpt-6-astra
bead: bob-cli-s8.10
create_time: 2026-11-30 17:12:25
status: wip
---

- **PARENT:**
  [202611/gap_time.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/gap_time.md)
- **BEAD:**
  [bob-cli-s8.10](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-s8/bob-cli-s8.10.md)

# Mac idle agenda day ribbon — bob-cli-s8.10

Implement phase `mac-day-ribbon` from `plan:202611/gap_time.md`. The empty capture panel
will show today's recorded sessions and gaps immediately beneath Today, with settled
coverage and gap totals, a live edge, and Bob's fill hint. Complete and close only
`bob-cli-s8.10`; the parent epic `bob-cli-s8` belongs to its land agent.

## Scope and evidence

This is one bounded presentation feature, suitable for one coding agent after approval.
The phase has no earlier implementation or remaining-work notes. Dependency
`bob-cli-s8.5` is closed: bob-cli commit `8f14d096` supplies `day_span` on
`capture-pomodoros --tasks`, its serializer, and pinned fixtures. The inspected
bob-mac-capture master is `38e940c4`; its snapshot model has no `day_span` property and
its presentation has no ribbon. Recheck current history and the phase notes before
coding so intervening work is preserved.

Use `/sase_repo` to open `bob-mac-capture`, then read its `AGENTS.md`. All app paths
below are relative to that repository. The only bob-cli product edit is the Capture
panel subsection of `docs/gap-time.md`. Do not change the producer, capture syntax,
releases, calendar semantics, or vault. This phase does not implement ribbon clicks or
copy actions. Show Bob's hint as text. No memory edits: `bob-cli-s8.12` owns the epic's
authorized memory work.

The epic's reviewer choices remain final: `offclock_fills = links` and all three memory
choices are yes. This plan introduces no reviewer choices.

Governing decisions:

- `decisions:mac-capture-is-a-thin-client`: Bob owns facts and formatting; Swift owns
  decoding, geometry, caching, and pixels.
- `decisions:idle-capture-shows-ledger-agenda`: preserve same-day snapshots, refresh
  triggers, fixed editor eye line, and the existing group fold order. The approved epic
  explicitly permits completed sessions as read-only ribbon paint; it does not add
  completed agenda groups.
- `decisions:idle-capture-mirrors-walk-attention`: retain the separate walk attention
  lane and title marks; no new scan or process lane is needed.
- `decisions:theme-hue-is-config-pin-exempt-area-hash`: consume Bob's hue slot; missing
  or unknown hues are neutral, never locally hashed.
- `decisions:today-is-read-from-the-ledger`: this is a read-time projection.
- `decisions:bob-cli-releases-ride-a-daily-train`: leave versions and CHANGELOG.md
  untouched. These are additive schema-1 fields.

## Contract and rendering rules

Use `src/native/day_span/schema.rs`, `docs/gap-time.md`, and the actual
`tests/fixtures/capture_pomodoros/agenda-day-span-*.json` in bob-cli as the contract.
The relevant object contains `version`, `date`, RFC3339 `as_of`, `state`, `quality`,
nullable `span {start,end,minutes}`, `tracked`, `gaps`, nullable `coverage_bp`, optional
`live`, `segments`, `display`, and `warnings`. `live.kind` is `running` or `open_gap`,
with `since` and `minutes`; running identifies a ledger `line`, while open gaps may
carry `fill`. Session segments have times, minutes, clock, name, line, nullable hue, and
optional `running`. Gap segments have times, minutes, and optional rank, labelled,
segment and fill. Display supplies `coverage`, `gaps`, `span`, `tracked`, `open`,
optional `open_hint`, and `summary`.

The settled totals always come from `display`. Off-clock sessions count as tracked; they
are not gaps. An open gap extends beyond the settled span and never gets added to
settled gap minutes or coverage by Swift. Missing span, `not_started`, `none`,
missing/null `day_span`, and an incompatible block version produce no ribbon row or
reserved height. Unknown states decode to `.other`, preserving the rest of the agenda
without inventing a live state. Require the snapshot and day-span dates to match today
before showing the row.

For ordinary data, show right-aligned `37% · 6h 00m gaps`, adding `· ┄ 35m open` only
for `live.kind == open_gap`. That live number warms to orange at 15 minutes; append
Bob's `display.open_hint` when supplied, without constructing tokens or inventing a hint
as a local tick crosses the threshold. For partial data, replace the reassuring coverage
portion with an orange `◆` attention indicator and expose Bob's warning messages through
help and accessibility. Do not assume a `needs_closing` enum: the producer's fixture
with that name currently has `state: running`, `quality: partial`, and
`multiple_open_pomodoros`/`overdue_pomodoro` warnings.

## Implementation

1. **Optional decoding.** Add `CaptureAgendaDaySpan` and focused nested models in
   CaptureCore, preferably a new `CaptureAgendaDaySpan.swift`. Add an optional defaulted
   property to `CaptureAgendaSnapshot`, its initializer, decoder, and coding keys in
   `CaptureAgendaModels.swift`. Use `decodeIfPresent` with safe defaults and
   unknown-enum fallbacks. A malformed optional ribbon block must not fail the entire
   agenda; unsupported block versions hide the feature. Reuse `PomodoroHomeHue` and the
   RFC3339 parser.

2. **Pure presentation and geometry.** Add a focused ribbon presentation type with
   decoded segments, settled display strings, warning/help text, stable accessibility
   label, and live presentation data. Reuse `EventTimeRailGeometry.minutes`, `x`, and
   `spanWidth` for safe conversion; normalize to the span's start through its end or the
   live edge, not a whole-day axis. Clamp geometry, handle `24:00`, zero/narrow widths
   and invalid bounds without negative or non-finite dimensions. Skip unusable segments
   without inferring missing ledger facts. Preserve supplied segment order and labels;
   do not compute unions, ranks, totals, coverage, or states.

   The only advancement is the nonnegative whole-minute difference between now and Bob's
   offset-aware `as_of`, applied to the existing live edge and live minutes. A backward
   clock never retracts below the snapshot. Clamp at the day end and hide yesterday's
   row on rollover. If `as_of` is invalid, retain snapshot paint but disable ticking.
   Running segments extend to now (including overdue ones); open-gap thread extends from
   the settled end to now. Settled `display` strings stay unchanged until Bob refreshes
   them.

3. **Rows, measurement, and fit.** Follow the headline-row integration in commit
   `18de389e`. Add `dayRibbon` to `CaptureAgendaRowKind`, a ribbon row property and
   `dayRibbonNeedsTick` to `CaptureAgendaPresentation`, and presentation payload/variant
   to the row and its equality/cache key. Update initializers and loading/empty/stale
   branches. A completed-only same-day snapshot can still show a ribbon even when there
   are no open groups.

   Place the row immediately after title and before headline in
   `CaptureAgendaFitPlanner.render()`. It is a fixed top-level row, never a group member
   or chip expansion. Define shared explicit metrics in `CaptureAgendaLayout.swift`: a
   full form with a 16-point track and one caption/totals line, and a compact one-line
   text form. Pin each form's height, including consistent padding, in both planner and
   renderer. If the full layout exceeds the available budget, try the compact ribbon
   before entering the existing group/Calendar/Later-today fold ladder. Keep that
   compact form through later folds and expansions; do not drop the row or move the
   editor to make it fit. This independent choice does not change the order of existing
   fold steps.

   Measure both forms in `CaptureAgendaRowMeasurer` and preserve the existing height
   resolver's convergence. Update every exhaustive switch, especially `isCalendarKind`,
   `isSnoozedKind`, `showsChip`, `bottomPad`, `content`, and planner `finish()`. Exclude
   this decorative row from hidden-task counts. Minute ticks must invalidate live paint
   without causing measurement or resize loops.

4. **SwiftUI paint and accessibility.** Use a focused new view, Shapes/Canvas inside a
   height-bounded GeometryReader, called from `CaptureAgendaView`. The full form has
   start/end labels, right-aligned totals, and the 16-point track. Use tabular caption
   numerals. Worked beads use `PomodoroHomeColor`; off-clock beads retain a `[3, 2]`
   dashed outline; running beads use Now pink while preserving the off-clock
   distinction. Gaps are tertiary hairlines; the open gap is an accent dash ending at a
   now hairline. Only Bob-labelled gaps at least 44 points wide receive duration text.
   Keep the future-facing Calendar rail separate. Use text truncation/help rather than
   wrapping into unbudgeted rows at narrow widths.

   Make the ribbon one accessibility element labelled exactly with Bob's
   `display.summary`. Put advancing live minutes in `accessibilityValue`; do not rewrite
   the summary or announce each tick. Hide decorative children, provide non-color
   clock/gap descriptions in help, support increased contrast, and disable ribbon
   animations, respecting Reduce Motion.

5. **Minute lifecycle.** Surface `agendaHasDayRibbonTick` in `CapturePanelModel` and
   include it in the existing `CapturePanelView.agendaPane` `TimelineView(.everyMinute)`
   gate. It is true only for a present, same-day, valid live running/open-gap ribbon.
   Use the existing `panelVisible` gate and refreshAgendaPlan path; do not spawn a
   timer, reread the vault, or request Bob every minute. Verify that an open gap ticks
   even when no Pomodoro, Calendar event, or snoozed task requires ticking. Preserve
   store refresh, stale handling, day change and wake rules.

6. **Tests and visual evidence.** Add hand-authored
   `Tests/Fixtures/agenda-day-ribbon-*.json` cases for running, open gap, not started,
   partial/needs-closing, and absent `day_span`. Use the landed producer fixtures as
   contract examples and test the real optional shapes. Include a mixed worked/off-clock
   fixture with a non-null hue and labelled gap so the visual branches are exercised.

   Cover missing/null/unknown/malformed data; old snapshot compatibility; same-day and
   mismatched-day guards; stable settled totals across ticks; RFC3339 offsets; forward
   and backward clocks; rollover; missing as_of; 14-to-15-minute tint; running versus
   open-gap wording; warning handling; row order; full-to-compact budgeting; unchanged
   existing fold order; and independent tick flags. Extend CaptureCore
   model/presentation/planner tests and
   `Tests/BobMacCaptureTests/CaptureAgendaModelTests.swift`. Extend
   `CaptureAgendaHeightConsistencyTests` for full, compact, completed- only, heavy and
   expanded layouts at both supported content widths, keeping its two-point tolerance.
   Add panel eye-line regression coverage.

   Extend `CaptureAgendaDesignTests` at 760/620 panel widths in light and dark,
   including compact, partial, and open-gap states with pinned clocks. Inspect the
   render PNGs (including increased contrast and Reduce Motion checks) and attach
   representative light/dark images via `/sase_artifact`. The workflow's
   `render-fixtures` artifact supplies the macOS PNGs.

7. **Documentation.** Read `docs.md` through `/sase_memory_read` before editing. In the
   Mac repo update `docs/idle-agenda.md` with placement, full/compact budget behavior,
   live versus settled values, visibility, minute ticks, warnings, accessibility and
   compatibility. Correct its existing statement that Headline sits directly under
   Today. Add a `day_span` capability row to `docs/protocol.md`. Fill only
   `docs/gap-time.md`'s Capture panel section in bob-cli, preserving other phases'
   sections. State that Gap Time records absence of sessions, not idleness, and hints
   are read-only in this phase.

## Validation and completion

- Run the Mac repo's `just portable-check`; if Swift is absent use athena per
  `AGENTS.md`, after reading `tailnet.md` through `/sase_memory_read`. Format only
  changed Swift lines. Portable checks do not compile AppKit/SwiftUI.
- Best effort compile a scratch copy on the Mac, excluding `.build` and `.git`, with
  `Scripts/bundle.sh` and `just typecheck-tests`, then remove that scratch copy. Do not
  use Bryan's checkout or install the app. Command Line Tools lack XCTest, so the
  scratch test gate is typechecking, not `--build-tests`. If unavailable, record that
  evidence and use actual macOS CI for compilation and tests; never declare uncompiled
  Swift complete.
- Run `just docs-check` with the current primary bob-cli checkout selected by
  `BOB_CLI_DIR` and the opened Mac repo selected as the mount source. Do not allow the
  wrapper to clone or read a different checkout implicitly. Run the applicable primary
  `just check` gate. The closed producer phase recorded pre-existing failures: an unused
  BTreeSet in `src/native/task_dependencies/moved_tests.rs` at base `07e03f79`, and the
  mounted capture-panel reference exceeding 6,000 words. Reproduce any still- present
  failure on the clean base before classifying it as pre-existing.
- Run `Scripts/macos-ci-check` from the Mac repo through `/sase_monitor` before landing
  Swift. It snapshots the tree to a temporary CI branch, checks that exact SHA, and
  removes the branch. Inspect every required step, not just lint. After every subsequent
  push, watch the exact-SHA macOS run to green through `/sase_monitor`; never reuse
  success from an earlier SHA. Carry the work through monitor handoffs until gates
  settle. Record the verified SHA and run URL and inspect/attach the PNGs before
  completion.
- Do not create follow-up beads. Record unrelated or proven clean-base failures with
  `sase bead note bob-cli-s8.10 'PROPOSED FOLLOW-UP: ...'` and evidence; such failures
  do not leave this phase open. Fix failures caused by this implementation.
- Immediately before closure run `sase bead epic-symbols bob-cli-s8.10`; it was clear
  during planning. Resolve any new entries or re-key them to a still-open phase or the
  epic. Then close only `bob-cli-s8.10` with
  `sase bead close bob-cli-s8.10 --note '<implementation, checks, exact-SHA CI and render evidence>'`.
  Do not hand-edit status or close an ancestor. End through `/sase_final` with commit
  declarations covering both repositories' own changes.
