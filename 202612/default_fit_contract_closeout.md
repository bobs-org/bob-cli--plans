---
tier: tale
title: Keep fitted start reports consistent and land bob-cli-sm
goal:
  New-task default-fit reports match the saved ledger and authored task text, and
  bob-cli-sm closes with verified integration.
size: small
proposed_by: bbugyi200.athena.bob-cli-sm.land
proposed_with: codex/gpt-6-astra
bead: bob-cli-sm
status: done
---

- **PARENT:**
  [202612/bare_start_fits_before_next_event.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/bare_start_fits_before_next_event.md)
- **BEAD:**
  [bob-cli-sm](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-sm/README.md)
- **AGENTS:**
  - [bbugyi200.athena.bob-cli-sm.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-sm.land.md)
- **COMMITS:**
  - [8c3fc81](https://github.com/bobs-org/bob-cli--plans/commit/8c3fc8100ed2545407141dd54ea2c93108461909)
    — chore(plans): mark default-fit epic plan done

# Keep every fitted start report consistent, then land bob-cli-sm

## Goal and boundaries

Finish the remaining work from the landing audit of epic `bob-cli-sm`, whose plan is
`plan:202612/bare_start_fits_before_next_event.md`. A new-task start that fits before an
event must report the fitted destination clock and preserve the task's authored text.
This is one focused Rust repair, regression coverage, and the epic's closeout. The tale
coder owns the closeout; no land agent resumes after this tale.

Governing decisions: `decisions:bare-start-fits-before-next-event`,
`decisions:event-buffers-widen-the-span`, `decisions:mac-capture-is-a-thin-client`, and
`decisions:bob-cli-releases-ride-a-daily-train`. Keep the existing rule, warning copy,
JSON shapes, and exemption behavior. Do not edit versions or CHANGELOG.md. The parent
epic's `record_decision=yes` choice is already implemented; no memory edit is needed.

## Audited state and concrete defects

The lander read the epic, its plan, all three children and all their notes. All phases
are closed. Implementation commits are CLI `c0f1db2a`, Mac `e87ff0f1`, and plugins
`096ddcf7`. The current CLI baseline is `d96ba06a`. Detailed verification and drift
findings are recorded in the epic's LAND AUDIT and INTEGRATION REVIEW notes.

`src/native/capture/event_conflict.rs::apply_default_fit_to_item` fits the staged
post-image and then manually updates report fields. Two inconsistencies remain:

1. `plan_capture_with_pomodoro_link` in `src/native/capture/pomodoro_link.rs` builds a
   new-task start's destination from `summary.time_range`, including its Markdown
   wrapper and clock field. The default-fit helper updates destinations only if their
   value equals the plain old `HHMM-HHMM` clock. Thus a new task's destination keeps the
   original 25-minute clock after its ledger and start summary become 10 minutes.
2. The helper unconditionally replaces the old timer inside `item.result.task_line`. On
   a new-task capture this is the task headline, not the Pomodoro headline. A literal
   old timer in task prose changes in JSON even though the saved task is unchanged.

These were reproduced with the installed `bob` against isolated scratch vaults; the same
faulty branches are present in source at `d96ba06a`. Reproduce with a binary built from
the working tree before claiming the repair is verified. Set
`BOB_NOW="2026-11-01 11:50:00"`, `BOB_DAY_FILE` to the fixture daily note, and pass
`-b <fixture-vault> -f json` to `bob capture`. Create `sase.md` with a Tasks heading,
and this daily note:

```markdown
## Events

- [ ] #task **1200-1230** Standup ^standup

## Pomodoros

- [ ] () — BOB
```

`Work @sase:new-work=` writes `1150-1200` with 10 minutes and reports that in
`pomodoro_start`, but reports `(**1150-1215** [t:: 25m])` in
`pomodoro_link_destination.time_range`. The new session's name follows normal task type
placement and is not relevant to the defect.

`Work (**1150-1215** [t:: 25m]) @sase:new-work=` additionally reports a task headline
containing `(**1150-1200** [t:: 10m])`, while `sase.md` retains the authored
`(**1150-1215** [t:: 25m])` text. Use separate fresh fixtures for each capture.

## Implementation and verification

1. Add focused CLI regressions beside the existing default-fit tests in
   `tests/cli/capture/event_start_warnings.rs`. Exercise new-task starts in dry-run and
   commit modes; verify destination timing agrees with the written/start clock, literal
   task prose agrees with the saved task, dry-run writes nothing, and the fitted ledger
   matches an explicitly counted `=2` start. Pin an ordinary existing task-link start as
   well, so the plain clock representation remains supported.
2. Correct the report updates in `apply_default_fit_to_item`. Preserve each endpoint's
   established representation: replace an old decorated range with the new decorated
   range and an old plain range with the new plain range. Only rewrite `task_line` when
   it actually represents the started Pomodoro headline, using structured item
   kind/identity rather than matching task prose. Keep source/previous-session clocks
   intact. Check the other start report fields for the same stale-clock problem; remove
   the proven inconsistencies without introducing another fit predicate or a second
   grammar implementation. A broad start-planner refactor is unnecessary for these two
   bounded report defects.
3. Run the relevant CLI default-fit and shared `meet_event_run` tests, then the
   canonical `just check`. Do not run `just check-full`. Use `/sase_monitor` if a long
   check needs continuation, and resume this same repair/closeout afterward. A reported
   baseline lint problem exists as `bob-cli-ss` (unused capture-language code introduced
   by clip-placement work); inspect actual failures before assigning causality, use
   `/sase_new_task` for unrelated discoveries, and do not describe a failed check as
   passing. Keep unrelated ongoing epic work out of this repair.

## Integration evidence and follow-up disposition

The lander reviewed post-start CLI commits through `d96ba06a`, including moving-close
finalization, task-anatomy changes, the relate adapter, clip-placement changes, and the
xelatex diagnostic. None adds a competing timer or needs another feature hookup. The CLI
branch equaled freshly fetched origin/master at the audit.

Mac `6f8df668` adds moving-close presentation without changing the start-card warning
renderer; `759689b4` changes PATH discovery only. The phase's master CI run
`46705486551` passed on `6f8df668`, and precommit run `46709241156` passed. Earlier
runner-capacity failures in sm.2 notes 2–5 are resolved by note 6. No Swift edits are
needed. If new evidence requires Swift edits, follow the linked repo's compile and macOS
CI rules; do not waive them.

Plugin changes after `096ddcf7` concern task-anatomy twins and profiler source
dirtiness. The Rust/JS `meet_event_run/vectors.json` files are identical. On the current
plugin tree, `node --test scripts/test-ledger-tools-meet-event-run.cjs` passed 63/63 and
`npm run build:check` passed. No plugin edits are needed. Recheck drift since these
baselines before closing; use `/sase_repo` before reading linked repos.

No child has a `PROPOSED FOLLOW-UP:` note. The original sm.1 plan did explicitly defer
the named-link fit/full token issue, and the lander triaged it through `/sase_new_task`:
small bug `bob-cli-st` is ready. It originated in pre-epic formatter commit `273e09a7`
(`bob-cli-f6.4`), has no semantic duplicate or causal active epic, and remains outside
this repair. The broad search hit `bob-cli-v` was declined as a duplicate because it
concerns Clippy. These outcomes are already on `bob-cli-sm`; include them in the close
note. No other follow-up proposal remains to be triaged.

## Final step: complete this tale and close bob-cli-sm

Do this after the code and verification are complete, in the same turn as the final
code. Do not make closeout depend on this repair's own commit SHA, push, or CI result.

- Read `bob-cli-sm` and all descendants again to confirm readiness and incorporate any
  new notes. Complete/close this tale's own assigned bead first if it is a descendant
  that would otherwise block the epic close. Never use `--force` to advance a successful
  nested landing.
- Run `sase bead epic-symbols bob-cli-sm`. Resolve every entry (wire it up, privatize
  it, add a justified non-test pragma, or delete it), or re-key it only to a still-open
  later bead that needs the exemption. The audit found no entries. Recheck after any
  cleanup; a refused close means finish the named work and retry, not force.
- Close normally with `sase bead close bob-cli-sm --note "<verification>"`. The note
  must name the two repaired contract defects, test results, all-child/decision audit,
  post-start and post-audit integration checks, resolved Mac gate notes, and follow-up
  `bob-cli-st` plus the declined unrelated duplicate candidate described above.
- Run `just symvision` when that recipe is available, confirming the whitelist is clean.
  The audited justfile has no symvision recipe, so record that explicitly if still
  absent; do not invent a passing run.
- Use `/sase_repo` to open the plans repo, read the epic plan through
  `sase artifact read plan:202612/bare_start_fits_before_next_event.md "Need closeout status"`,
  and set `status: done` in the frontmatter of
  `202612/bare_start_fits_before_next_event.md` under the returned plans checkout. This
  is the linked PLAN file of `bob-cli-sm`.
- Re-read `sase bead read bob-cli-sm -r "Need the parent link"`. The audit found no
  `parent_bead`; if still absent, finish normally through `/sase_final`. If a parent has
  since been attached, verify its required work: close only a parent phase, or re-audit
  a parent plan's previous landing note, all descendants/notes, linked plan, and drift
  before normally closing it, retiring its symbols and marking its plan done. Stop and
  note the blocker at the first incomplete/ambiguous parent. Never force a successful
  nested landing. Declare every changed repository for commit.
