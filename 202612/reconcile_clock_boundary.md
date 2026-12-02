---
tier: tale
title: Reconcile staleness follows the plan's real time boundary
goal:
  bob task reconcile stops rejecting slow plans just because a minute passed, so the Mac
  tick tasks step stops failing with vault_changed.
size: medium
decisions:
  tick_waits:
    ask:
      Report a tasks run that exhausted retries on a transient reconcile reason as a
      tick wait?
    default: true
    why:
      Matches refs/projects contention waits; the two-hour stall escalation still
      alerts.
    answer: true
proposed_by: bbugyi200.apollo.h3
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-02 07:34:16
status: wip
---

# Reconcile: invalidate a pending plan by its real time boundary, not by every minute

## Problem

The Mac's `bob tick` has started failing in the tasks step (cron mails on 2026-11-30 and
twice on 2026-12-01). In every case, `bob task reconcile` used up its retry budget with
`reason=vault_changed` and the error
`the vault changed (planning clock crossed a minute or day boundary); rerun the command`:

```
✗ tasks     exit 1                                   138.6s
│ ... bob task reconcile: retry run=... exhausted retry budget attempts=1 elapsed=138.248s reason=vault_changed
```

Root cause: commit `38efd17d`
(`feat(reconcile): plan outside the lock and poll contention`, bead bob-cli-s9.11.1.3,
plan `plan:202611/reconcile_lock.md`) moved planning outside `bob_sync.lock`. Under the
lock, it now rejects the pending plan when `snapshot_inputs::planning_clock_stale` finds
that the Bob-local **minute** changed between planning and apply
(`src/native/task_status_hooks/sync.rs`, the check right after
`verify_quiet_without_sleep`). The epic plan explicitly chose this "conservative
minute/day invalidation" as a temporary measure.

On the Mac, a normal reconcile takes about 11 s. Under memory pressure, one attempt
takes 70 to 140 s. Every such attempt crosses a minute boundary, so it is always
rejected. The default retry budget is used up after one or two full replans, and the
step exits 1. Even at 11 s, about 1 in 5 attempts crosses a minute and pays for a full
extra replan on the 8 GB Mac.

The minute check is much stricter than the plan's actual clock dependence. Reconcile
reads the clock in exactly one place for planning (`planning_now`, which the
`tick_gated_clock_reads_declare_their_boundary_kind` source guard in `src/native/env.rs`
enforces). It uses that value in these ways only:

- the date: daily anchor, previous-daily selection, snooze planning (`now.date()`), and
  the next-day boundary
- minute precision only in `plan_settle`: ended off-clock Event Tasks, compared as
  `now_min` against each candidate's buffered `end_min`

`plan_pending` already folds both into the result's `next_boundary`: the next Bob-local
midnight or an earlier eligible buffered off-clock event end.
`docs/task-status-hooks.md` documents that field as "the earliest future instant when
reconcile can change its result without file edits." The tick dirty-input gate
(`src/native/tick/gates.rs::tick_change_gate`) already relies on that contract to skip
reconcile entirely. The staleness check should use the same boundary.

## Governing decisions

- `decisions:ended-off-clock-events-settle` and
  `decisions:settled-events-fill-their-buffers`: settle still has to catch an event
  whose buffered end passes between planning and apply. The new check must reject that
  plan, then replan and settle.
- `decisions:bob-cli-releases-ride-a-daily-train`: do not touch `Cargo.toml` versions or
  `CHANGELOG.md`. Mark any CLI/JSON contract break with `!`.
- `decisions:decision-rules-are-read-at-planning-time`: the roster was read for this
  plan. Read any other governing record before expanding scope.

## Change 1: boundary-based plan staleness (always)

In `src/native/task_status_hooks/snapshot_inputs.rs`, replace the minute rule with a
boundary-aware predicate. Pass the pending plan's computed `next_boundary` into it. It
is already stored on the pending result, so do not recompute it. A pending plan is stale
under the lock when **any** of these holds:

1. The Bob-local date at check time differs from `planning_now`'s date.
2. The Bob-local clock moved backward to an earlier minute than `planning_now`, for
   example after an NTP step or a DST fall-back. Reject conservatively, because settle
   may have treated an event as already ended.
3. The check-time clock has reached the plan's `next_boundary` (`>=`). Compare in one
   frame: either convert the check-time local clock with
   `bob_env::local_datetime_to_utc`, or keep the local-wall-time boundary on the pending
   plan and compare local times. Write a short comment explaining the choice and how it
   behaves around DST.
4. `next_boundary` is `None`, which is pathological. Fall back to the current
   conservative minute/day rule.

Requirements:

- Keep the check-time clock read as
  `bob_env::current_datetime_for_tick_boundary(TickBoundaryKind::TaskReconcileDate)` so
  that `BOB_NOW` stays authoritative and the env.rs source guard keeps passing. Never
  use `Utc::now()` here.
- Keep the error `reason` as `vault_changed` so retry eligibility
  (`retry::is_retryable`) does not change. Update the message text to describe the real
  cause, for example `planning clock reached the plan's next time boundary`. Keep the
  existing `the vault changed (...)` wrapper.
- Before relying on `next_boundary`, check every consumer of `planning_now` / `now`
  inside `plan_pending` and its callees. Confirm that each is date-only or covered by
  settle's boundary. If a consumer has a minute-level dependency that `next_boundary`
  misses, fold it into `next_boundary` (the tick gate needs that anyway) rather than
  special-casing the staleness check. Record what you found in the commit message body.
- Update the doc comment on the predicate. It currently says the rule "does not publish
  `next_boundary`". Say instead that it now reuses `next_boundary`.

Tests:

- Rewrite the unit test `planning_clock_stale_on_minute_or_day_boundary` as a table:
  - same minute: fresh
  - one or more minutes later with the boundary still ahead: **fresh** (the regression)
  - exactly at the boundary or past it: stale
  - next Bob-local day: stale
  - backward minute: stale
  - `None` boundary falls back to the minute rule
- In `src/native/task_status_hooks/tests/sync.rs`, use the existing `live_request_vault`
  / `plan_pending` seams, for example the pattern in
  `archive_inventory_change_after_plan_invalidates_apply`. Advance `BOB_NOW` between
  planning and the guarded apply, and add:
  - no off-clock events, clock advanced several minutes on the same day: the live apply
    succeeds and writes.
  - an eligible open off-clock Event Task under an unstarted `()` MEET placeholder, with
    its buffered end between plan time and apply time: the apply is rejected with
    `vault_changed` and writes no notes. A fresh attempt at the later clock settles it.
  - clock advanced past local midnight: rejected.

## Change 2 (decision `tick_waits`): exhausted transient reconcile retries become escalating waits

> [!decision] tick_waits In `src/native/tick/adapters.rs::tasks`, on a nonzero exit,
> read the child's `{"ok": false, "reason": ...}` JSON (written by
> `task_status_hooks/output.rs::print_error`) before falling back to `generic_ok`. Map a
> run only when `applied_files` is empty; a partial apply always stays a failure:
>
> - `lock_contention`: `Outcome::Waiting`, reason `vault_busy`, summary
>   `vault busy · retrying next tick`, `consumes_interval: false`. This matches the
>   existing `lock_busy` mapping.
> - `vault_changed`, `quiet_period`, `unstable_read`: `Outcome::Waiting`, reason
>   `inputs_changed`, summary `notes changed during planning · retrying`,
>   `consumes_interval: true`. This matches the refs precedent: one tasks cadence limits
>   CPU on the slow Mac.
>
> Keep `append_lock_from_output` on these waits. Reuse the existing escalating-wait
> reasons (`tick/state.rs::is_escalating_wait`) so `CONTENTION_STALL_AFTER` (2 h) still
> turns a persistent wait into a stalled failure that alerts. Do not invent new reason
> strings, and do not broaden the shared `child_code` / `contention_wait` helpers for
> other adapters. Keep the mapping inside the tasks adapter.
>
> Add adapter unit tests next to `tasks_failure_appends_lock_summary`:
>
> - each mapped reason becomes the expected wait
> - a non-empty `applied_files` stays failed
> - an unknown reason stays failed
> - the lock summary is still appended
>
> Add or extend a `tests/cli/tick.rs` case if a stub-child pattern for tasks already
> exists there. Update `docs/tick.md` (Results and recovery, and the contention/waiting
> text) to say that the tasks step reports these waits.
>
> This changes the tick outcome and exit status for a case that used to fail. Follow the
> precedent `badcd30c feat(tick)!: report vault contention as waiting with escalation`
> and use a `feat(tick)!:` commit for this change, separate from the Change 1
> `fix(reconcile):` commit.

> [!decision] tick_waits = no Skip Change 2 entirely. Change 1 alone fixes every
> observed failure.

## Documentation

- `docs/task-status-hooks.md`, in the live-run paragraph: replace "a planning clock
  crossing a minute or day boundary cancels the run" with the boundary rule. The clock
  reaching the plan's `next_boundary` (the next Bob-local day or an earlier eligible
  buffered off-clock event end), or moving backward, cancels the run with no note
  writes. Cross-link the `next_boundary` JSON field description.
- `docs/tick.md` only when `tick_waits` is on (see above).
- Read the `docs.md` reference memory first, as the host instructions require. Run
  `just docs-check`.

## Verification

- `cargo fmt --all`
- Focused suites: `task_status_hooks` unit tests (snapshot_inputs, sync, retry), the
  reconcile CLI tests, and the `tick` adapter and CLI tests.
- `just check`. It is long, so run it through `/sase_monitor`.
- Optional and best effort: on the Mac (see the `tailnet` reference memory for access),
  after the release train ships the fix, check that `~/.local/state/cron/bob-tick.log`
  shows no further `planning clock` retries. No Mac-only code change or deployment is
  part of this plan.

## Out of scope

- Why individual Mac reconcile attempts sometimes take 70 to 140 s instead of about 11
  s. That is memory pressure and Mac latency, which epic bob-cli-s9 owns. If profiling
  points to a reconcile-specific hotspot, record it as a follow-up instead of fixing it
  here.
- Changing the retry budget or the `--retry-timeout` default.
- Vault edits, including closing the `^cron-lt-bbugyi-kellys` task in `dev.md`.
