---
tier: tale
title: Finish the start-now ribbon and land bob-cli-tr
goal:
  The ribbon agrees with bare starts at the current wall minute, honors its cost and
  layout contracts, and bob-cli-tr is verified and closed.
size: medium
proposed_by: bbugyi200.athena.bob-cli-tr.land
proposed_with: codex/gpt-6-astra
bead: bob-cli-tr
status: done
---

- **PARENT:**
  [202612/capture_gap_ribbon.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_gap_ribbon.md)
- **BEAD:**
  [bob-cli-tr](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-tr/README.md)
- **AGENTS:**
  - [bbugyi200.athena.bob-cli-tr.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-tr.land.md)
- **COMMITS:**
  - [06c8c8f](https://github.com/bobs-org/bob-mac-capture/commit/06c8c8fc3097e0bcca6cf0bd5df6e47262349dca)
    — fix(agenda): finish start-now ribbon clock, ladder, and marker

# Finish the start-now ribbon and land bob-cli-tr

The ribbon must report the start and Gap Time that bare `=` actually writes at the
current wall minute. Finish the specific gaps below, verify both repositories, and close
**bob-cli-tr** in this tale. There is no later land agent for this tale.

## Context already audited

The parent epic is `bob-cli-tr`, with plan `plan:202612/capture_gap_ribbon.md`
(plans-repository path `202612/capture_gap_ribbon.md`). All four phases are closed. Read
that artifact and the epic's latest landing notes before editing. The accepted choices
remain `calendar_rail = yes` and `decision_record = yes`; do not re-ask them.

The land audit reviewed every phase note and these implementation commits:

- bob-cli `93ffd7ad` (projection/writer), `c37870e7` (docs/decision).
- bob-mac-capture `bc20dd87` (channel/Calendar), `2cf367df` (projection), `1dad917c`
  (generated fixture).

The Mac phase's verification run `47172769632`, SHA
`87f0b434473b80d0124a887ff7f03e8747ffc571`, is confirmed successful. Its 533/760
start-now PNGs fit the short fixture, but do not force the shorter ladder variants.

Post-start drift through bob-cli `c37870e7` comprises album/PDF/callout changes
(`d467a4c4`, `f8f88e6e`, `8ac1c663`, `4f48b769`, `617149f8`) and the capture performance
documentation correction `9cf8851d`. None changes the start writer or day-span code. Mac
drift through `6debe14d` comprises the item-start dot alias `58b5cfd5` and
completion-snapshot epoch invalidation `6debe14d`; these preserve the separate agenda
lane. Both checkouts matched freshly fetched origin/master during the audit. Check any
newer drift before final closeout, especially simultaneous Gap Notes work `bob-cli-tv`
if it has landed.

Follow-up triage is complete: **tr.1 note #1** is the only `PROPOSED FOLLOW-UP:`. Its
three pre-existing Clippy failures duplicate **bob-cli-tf**. The lander added +1 with
phase attribution and source/blame evidence at `c37870e7`: all three nested-if sites
originate in `07aef50cf`, closed `bob-cli-sr`. No new task was warranted; no other
proposal was declined. Preserve this outcome in the epic close note. These lint errors
are not ribbon work.

Governing decisions: `decisions:start-now-shows-the-gap-it-brackets`,
`decisions:gap-time-is-read-from-the-ledger`, `decisions:mac-capture-is-a-thin-client`,
`decisions:capture-keystrokes-have-latency-budgets`,
`decisions:bare-start-fits-before-next-event`,
`decisions:off-clock-pomodoros-count-apart`, `decisions:idle-capture-shows-day-ribbon`,
and `decisions:bob-cli-releases-ride-a-daily-train`.

## 1. Make the projection use the complete writer resolution

The isolated audit fixture was:

```markdown
# Day

## Events

- [ ] #task **1000-1030** Standup ^standup

## Pomodoros

- [x] (0800-0830 [t:: 30m]) — BUILD
- [ ] () — MEET
  - [[#^standup]]
```

With a canonical daily path `2026/20261129.md` and `BOB_NOW='2026-11-29 09:03:00'`, the
installed Bob emitted first-step `start: 09:05`, `adds_minutes: 35`, then a real
`bob capture '='` wrote `(**1000-1030** [t:: 30m])`. Current source independently
explains the mismatch: `bare_start_interval_with` only handles an overlapping MEET; the
writer then uses `unnamed_start_target_with`'s next-placeholder fallback and
`apply_meet_rule`, which can replace the provisional interval with the future MEET's
run.

Refactor `src/native/capture/meet_event_run.rs`, `pomodoro_start.rs`, and
`src/native/day_span/start_now.rs` so one shared resolution accounts for the actual
selected placeholder, its calendar run and late-join clamp, and the existing default-fit
behavior. Preserve existing writer semantics. The projection must match the final
written interval, not a preliminary value later overwritten by `apply_meet_rule`. Keep
the established no-placeholder projection behavior and the today/open-gap-only additive
field. Other producers and human output stay stable.

Extend `tests/cli/capture/start_now.rs` to exercise real writes for ordinary ceil, the
non-overlapping future MEET above, overlapping/clamped MEET, off-clock MEET, and a
default fit before an event. Compare both the written start and engine gap total at the
appropriate evaluation minute. Keep existing zero-addition, midnight, running/past-day,
and legacy output tests. Cover actual resolver refusals where reachable; do not invent a
refusal that the bare writer does not have.

## 2. Remove repeated resolution and vault I/O from projection generation

`start_now_value` currently loops over all 61 wall minutes, calls the full resolver each
time, and supplies a new `DiskCloseVault`. For each MEET candidate,
`compute_event_run_with` reparses events and creates a clock resolver; that resolver can
read inherited clock/root notes. This contradicts the accepted cost of at most 13
resolver/engine evaluations and no extra vault reads. The reported benchmark used a
small open-gap fixture rather than the requested real-vault A/B.

Prepare the authoritative event/start facts once and reuse the agenda's already resolved
event clocks (`agenda_events_payload` currently enriches `note_rows`). Use the same
prepared resolution for the writer and projection. Remove the projection's independent
disk-backed resolver. Enumerate actual outcome windows, including MEET transitions,
without running the whole parser/clock-resolution pipeline for every wall minute. Keep
the accepted bound through shared prepared resolution and reusable canonical engine
computation; do not duplicate Gap Time formulas or skip event boundaries merely to meet
a count. If necessary, expose a batch operation in the existing engine so preparation is
shared.

Add meaningful counters/fake-vault checks showing that an open-gap projection adds no
note reads, plus a one-hour call-budget test and writer-parity coverage at event
boundaries that are not five-minute marks. If an actual boundary case proves the
accepted numeric bound incompatible with exact results, record the counterexample on the
epic and obtain a targeted plan/decision revision; do not silently relax the accepted
decision or declare the epic complete.

Measure the agenda lane on the same real vault before/after, 20 warm runs each, median
and p95, using the project's existing benchmark conventions. Keep the measurement
read-only. A regression over 20% blocks landing. Add no refresh lane.

## 3. Select the correct wall minute and exercise the width ladder

Open `bob-mac-capture` with `/sase_repo`, then read its `AGENTS.md`.

In `Sources/CaptureCore/CaptureAgendaDaySpan.swift`, `startNowStep(now:)` selects
through `liveEdgeMinutes`, which computes `baseMinute + floor((now-asOf)/60)`. For
`as_of=09:05:50`, at `09:06:00` that still selects minute 09:05, and can show a 09:05
start instead of 09:10. Base wall-minute advancement on the snapshot's minute boundary,
preserving its RFC3339 offset, backward-clock clamp, and day-end behavior. Reuse the
corrected clock consistently for edge, step, and spoken time; Swift must still select
Bob's values rather than compute gap arithmetic. Add nonzero-second/fractional-second
tests at the inclusive through boundary and the next minute, plus expiry and rollover
coverage.

In `CaptureAgendaDayRibbonView`, the outer horizontal `.fixedSize` on `ViewThatFits`
prevents its width proposal from expressing the remaining hero-line space. Remove that
constraint as needed while keeping each candidate's intrinsic measurement, and add
long-total/noted fixtures that force dropping the hint and then `now` at 533 pt.
Preserve visible settled gaps with coverage and the cost. Verify real rendered bounds;
the existing short 533/760 fixture fits all words and cannot demonstrate the ladder.
Keep the original channel geometry and fold ladder.

Clamp the full 1.5 pt now-marker stroke inside the Canvas, not merely its center: the
planner currently returns `width` at the live right edge. Update its geometry test to
check the stroke bounds, including narrow widths.

## 4. Correct the contract prose and verify

Read `docs.md` via `/sase_memory_read` before documentation edits. Update
`docs/gap-time.md` for the complete writer resolution. Correct two concrete
contradictions: warning orange is permitted for partial-quality `◆` (so the blanket
"Nothing in the hero line ever turns orange" is false); the Calendar free-time label has
priority 1000 and beats colliding hour labels, not the reverse as the current paragraph
says. Keep Mac `docs/idle-agenda.md` aligned.

Run focused Rust and portable Swift regressions, then `just check` in bob-cli and
`just docs-check` in each repo whose docs changed. **Do not run `just check-full`.** If
`just check` still fails solely on the known bob-cli-tf lint sites, record the exact
result and ownership, run the relevant tests explicitly because Clippy stops the recipe
before tests, and do not misreport the gate as passing. Any newly caused failure remains
this tale's work.

For Swift changes, run `just portable-check`; perform the Mac scratch
`Scripts/bundle.sh`/`just typecheck-tests` best effort as required by AGENTS. Gate the
final source with `Scripts/macos-ci-check` before closing, using `/sase_monitor` for
long commands. Inspect the new run's ribbon PNGs in both appearances, high contrast, 533
and 760 widths, including every new ladder variant. Never close with unverified macOS
Build. Refresh affected docs media if applicable and rerun its gate. Any pushes during
the work require the exact-SHA macOS CI watch. Use the precommit gate to verify the
final dirty tree without requiring this tale's own final commit/push before closeout.

## 5. Finish the epic landing in this tale

After the fixes and applicable checks, reread `bob-cli-tr`, all four children and their
notes, and the linked plan. Review commits landed since the audit in both repos and
integrate any new overlap. Confirm all required descendants are closed and this tale has
not become an unclosed descendant blocking the epic. If the host created a bead for this
tale, finish that completed bead normally before closing the parent; do not force a
successful nested landing.

Run `sase bead epic-symbols bob-cli-tr`. The audit found no entries, but recheck:
resolve every entry by wiring, privatizing, a justified non-test pragma, or deletion;
re-key only to a still-open later bead that actually needs the exemption.

Close with `sase bead close bob-cli-tr --note "<verification>"`. The note must state the
writer/clock/performance/layout fixes and evidence, checks and any known unrelated gate
result, post-start integration review, all-child readiness, and the tr.1 → bob-cli-tf
follow-up outcome above. If close rejects leftover symbols or incomplete phases, finish
them and retry normally. Never use `--force` merely to succeed or advance successful
nested landing. Canceled/superseded work requires an explicit reason and the matching
resolution.

After close, run `just symvision` if the recipe is available; neither inspected justfile
currently defines it. Open the plans repo through `/sase_repo` and set `status: done` in
the frontmatter of `202612/capture_gap_ribbon.md`, the PLAN path reported by the bead.
Read sidecar artifacts through `sase artifact read`.

`bob-cli-tr` had no `parent_bead` at audit. Recheck with
`sase bead read bob-cli-tr -r "Need the parent link"`; if still absent, finish. If a
parent was added, apply the original land prompt's parent rules: verify and close only a
parent phase; for a parent plan, re-audit its previous landing note, descendants/notes,
linked plan and new drift, retire symbols, close normally, check symvision if available,
mark its plan done, and repeat through complete plan ancestors. Stop and note any
incomplete or ambiguous parent.

Finish through `/sase_final` with commit decisions for every changed repository. The
epic closes in the same turn as the final code; do not order its closeout after this
work's own final commit SHA, push, or post-push CI result.
