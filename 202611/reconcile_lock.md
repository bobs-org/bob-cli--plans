---
tier: epic
title: Shorten reconcile locking and expose lock contention
goal: Reconcile plans from validated snapshots outside the maintenance lock, writers
  wake promptly on release, and reconcile and tick report lock waits and hold time.
phases:
- id: lock-guard
  title: Instrument the shared maintenance lock and unify bounded polling
  size: medium
  depends_on: []
  description: 'lock-guard: introduce an owning maintenance-lock guard, owner diagnostics,
    monotonic timing, and a reusable injectable 150 ms polling helper; migrate existing
    lock consumers without changing their budgets or exit semantics.'
- id: snapshot-inputs
  title: Make reconcile consume a complete captured read set
  size: medium
  depends_on:
  - lock-guard
  description: 'snapshot-inputs: route reconcile''s write-planning inputs through
    captured bytes and validated inventories, including configuration, resolver lookups,
    archives, and theme inputs; keep the existing lock placement until coverage is
    complete.'
- id: reconcile-window
  title: Move planning outside the lock and integrate responsive retries
  size: medium
  depends_on:
  - snapshot-inputs
  description: 'reconcile-window: separate planning, lock acquisition, full validation,
    guarded application, and reporting; poll only the pending lock acquisition, retain
    other backoffs, and publish additive lock timings in reconcile JSON and tick detail.'
- id: acceptance
  title: Verify the contract and measure lock-hold improvements
  size: medium
  depends_on:
  - reconcile-window
  description: 'acceptance: complete race and CLI coverage, update locking and retry
    documentation, compare baseline and final binaries on isolated fixtures, record
    athena median and p95 timings, and run the required repository gates.'
proposed_by: bbugyi200.athena.bob-cli-s9.11
proposed_with: codex/gpt-6-astra
parent_bead: bob-cli-s9.11
create_time: 2026-11-30 11:20:19
status: done
bead_id: bob-cli-s9.11.1
---

- **PROMPT:** [prompts/202611/reconcile_lock.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202611/reconcile_lock.md)
- **PARENT:** [202611/bob_obsidian_mac_latency.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/bob_obsidian_mac_latency.md)
- **BEAD:** [bob-cli-s9.11.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-s9/bob-cli-s9.11.1.md)

# Reconcile outside the maintenance lock

## Scope and completion ownership

This child epic implements **bob-cli-s9.11**, phase `reconcile-lock` of
`plan:202611/bob_obsidian_mac_latency.md`. Its prerequisite, bob-cli-s9.5, is closed:
`2bdc8265` implemented the vault-sync precheck and `9c300684` corrected its lint. The
inspected base is `36a3ef60`. The assigned bead has no earlier implementation notes.
Current code still takes the lock before scanning and sleeps through the
2/4/8/16/30-second jitter ceilings; this work has not landed.

The work spans the shared lock's many consumers and reconcile's independent input
readers. Four sequential, directly implementable phases keep the lock API migration,
read-set correctness, transaction change, and acceptance bounded. Each phase must leave
the tree compiling and pass its focused checks. There are no new reviewer choices. The
parent epic's accepted `sync_interval = s60` and `walk_marks_lazy = yes` remain final;
neither requires work here. No memory edits are authorized here.

Child phase workers close only their own assigned child phase. The **child epic's land
agent** integrates and verifies all four phases, then completes the originating phase
bob-cli-s9.11 through the host's child-epic completion workflow. Before its close, run
`sase bead epic-symbols bob-cli-s9.11`; resolve or re-key any remaining entries to a
still-open owner. The planning audit found none. Do not close bob-cli-s9 or any other
ancestor. Record discovered work as `PROPOSED FOLLOW-UP:` notes on the worker's assigned
phase; the enclosing epic's land agent triages it.

## Governing decisions

Preserve the existing transformations and their conformance tests:

- `decisions:task-lanes-are-sticky`, `decisions:task-status-is-derived`, and
  `decisions:today-is-read-from-the-ledger`: keep sticky lanes, derived Blocked, and
  ledger-derived Today; do not persist or cache derived judgments across runs.
- `decisions:task-deps-are-depends-on-links`, `decisions:projects-block-from-prj-line`,
  and `decisions:subprojects-inherit-project-blocking`: preserve dependency projection,
  project inheritance, and consumption semantics. Honor the records' supersessions.
- `decisions:open-pomodoro-names-follow-task-links`: reconcile repairs open names using
  the existing agreement guards; it never retypes tasks or relocates links as a naming
  repair. Changed type inputs must prevent stale writes.
- `decisions:ended-off-clock-events-settle`,
  `decisions:off-clock-follows-tag-then-note-default`, and
  `decisions:off-clock-note-defaults-filter-by-task-type`: preserve settlement,
  inherited clock/type rules, and frozen closed history.
- `decisions:theme-prefs-live-in-per-host-journal`: preserve the per-host journal fold
  and ordering when making catalog reads snapshot-based.
- `decisions:bob-cli-releases-ride-a-daily-train`: leave versions and CHANGELOG.md to
  the train. The lock summary is additive; do not remove or rename JSON fields.
- `decisions:decision-rules-are-read-at-planning-time`: the roster and these records
  were read while planning. Read any additional governing record before expanding scope.

## Current seams and correctness hazards

`src/native/ob.rs` returns a raw `File` from `try_acquire_lock` and
`acquire_lock_waiting`. The waiting variant already opens once and polls at 250 ms.
Callers include task commands, vault rewrites, reference operations, Gmail, calendar
sync, periods, and vault-sync. Some store the guard as an explicit `File`, including
`task_command_shell.rs`; migrate those types in the same phase.

`task_status_hooks/sync.rs::sync_task_statuses` holds the lock from entry through
`plan_budget_for_sync`. `compose.rs::apply_guarded_outputs` constructs a `WritePlan` and
invokes `task_status_hooks_write/apply.rs::apply_plan`. Existing preflight checks
captured identity **and bytes**, missing inputs, note membership, output destinations,
and already-written outputs. Preserve recovery, staging, replacement, and terminal
partial-apply behavior. `apply_plan` currently returns immediately on empty outputs; the
new live reconcile path must validate its read set even when its plan is a no-op.

Captured task notes are not the whole read set. Settle/coalesce use `DiskHomeSource`;
type agreement reads `Catalog::load`, configuration, Tasks settings again, and a
raw-file fallback in `StagedAgreementLookup`. Configuration is currently captured
_after_ it was used, which can validate different bytes from those that made the
decision. Catalog loading also reads journals, daily history, and root-area notes.
`HomeResolver` lazily loads type rules from configuration. A late snapshot of these
paths or validation of only changed destinations is insufficient.

## Phase lock-guard

1. Introduce an RAII maintenance-lock guard in `ob.rs` (or a focused child module). It
   owns the locked fd and monotonic acquisition instant. Keep the lock file at
   `BOB_VAULT_SYNC_LOCK_FILE` or its existing default and preserve the inode: never
   unlink or atomically replace a lock file. Migrate all acquisition entry points and
   explicit guard holders to this type; preserve existing success/quiet/exit behavior.
2. After successful OS lock acquisition, write a bounded versioned owner record through
   the same fd: `pid`, host label, command prefix, and UTC `acquired_at`. Capture only
   executable and command routing words, not capture text, message bodies, or arbitrary
   flag values. Use existing host-label helpers where possible. Truncate/rewind/write
   only while holding the lock. Clear the record before unlock in normal release and
   Drop, including unwinding paths. Diagnostic-write failure must not create a false
   contention result or release mutual exclusion silently.
3. Contention diagnostics read the record from the opened fd with a small size cap.
   Report owner and held-for time when available; tolerate empty, partial, malformed,
   legacy, or future-dated records. Liveness checks are host-local: an absent same-host
   pid is stale; permission denied or another host is unknown. The OS lock remains
   authoritative regardless of metadata, including after a crashed owner. A waiter never
   clears metadata or steals a held lock. Use an injectable liveness check for
   deterministic tests; do not assume Linux `/proc` exists on macOS.
4. Extract one testable polling helper with a 150 ms maximum sleep, clamped to the
   remaining monotonic duration. Open once and count actual `try_lock` probes. Return
   acquisition timing and guard ownership together. Expose a hook for owner/wait
   diagnostics without printing into JSON stdout. Keep notification volume bounded:
   first contention, meaningful owner change, and final outcome, not every poll.
   Existing fixed waits retain their budgets (including approximately 3-second live
   writers) but use this helper. Zero timeout performs one immediate attempt.
5. Test exclusion between independent opens/processes, metadata visibility while held,
   cleanup on drop/error, stale pid, malformed/empty records, uncontended acquisition,
   release during a wait, and exact deadline handling with a fake clock. Exercise
   existing waiting/quiet APIs and the existing vault-sync lock-free precheck tests.

Deliver a compiling shared API, focused tests, and the timing API needed below. Changing
the central lock type must update every consumer in this phase.

## Phase snapshot-inputs

Introduce a reconcile-local snapshot/source object and route production planning through
it **while leaving lock acquisition at its current location**. This isolates correctness
work from concurrency changes and avoids unused scaffolding.

| Input                                              | Required treatment                                                                                                                                                                                                                    |
| -------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Selected daily, previous daily, task/project notes | Capture stable identity and bytes before parsing; preserve external `BOB_DAY_FILE` and canonical-path handling.                                                                                                                       |
| Tasks settings and Bob config                      | Capture optional presence/absence once, then parse those bytes for every planning consumer, including dependencies, relations, plan config, type sources, and resolver type rules.                                                    |
| Archived or indirect referenced notes              | Record every successful or missing lookup used by the plan; preserve existing archived-reference and link ambiguity behavior.                                                                                                         |
| Resolver inventories                               | Preserve each resolver's exact-path/basename rules and exclusions; record membership so additions, removals, or a newly ambiguous basename invalidate planning.                                                                       |
| Theme catalog inputs                               | Build from captured daily-history/root-area buffers, configuration, and captured journal bytes plus journal-file membership; use the existing parsers/fold. Do not trust cached facts whose source version differs from the snapshot. |
| Time and selected day                              | Capture one effective planning clock/day; refresh it on a new attempt, and retain enough information to reject a plan across a relevant clock boundary before writing.                                                                |

Reuse `InputSnapshot`, stable capture, and `NoteIndex` rather than building a second
filesystem transaction framework. `pomodoro_homes/resolve.rs::IndexedHomeSource` and
`HomeSource` provide useful seams, but the task scan's exclusions are not necessarily
the live resolver's exclusions. Preserve those distinct inventories. Provide narrowly
scoped constructors over already-captured buffers where needed (`config/themes.rs`
already has a text parser; journal parsing/folding is separate). Keep disk entry points
for unrelated commands. Inject captured type rules into the resolver instead of allowing
its lazy config read. Remove unrecorded disk fallbacks from reconcile planning;
missing-input behavior still follows existing contracts.

The snapshot must store the exact bytes consumed, not capture a new version after
parsing. Supplement `WritePlan` validation with the additional inventories (including an
absent journal directory becoming present). Preserve immutable preimages separately from
staged post-images: agreement may inspect the staged task line but must validate the
original file. Do not broaden task scan eligibility to satisfy resolver needs.

Add focused differential tests against existing disk readers on a fixed fixture and
fixed clock: dependencies, inherited project blocking, archived/ambiguous links,
off-clock settle/coalesce, type agreement, config defaults and invalid configuration,
missing settings, and journal fold. Assert identical proposed note bytes and semantic
reports. A controlled edit to config after its first read must not affect the plan
without invalidating the captured read set. Check that only one captured version is used
by all planning consumers.

## Phase reconcile-window

Split orchestration into a pending plan and its guarded application. The pending plan
owns snapshots/inventories, composed writes, report data, and the clock context; it must
remain usable while waiting without rescanning the vault.

The live path is:

1. Capture and compute the complete plan outside `bob_sync.lock`.
2. Wait for any structural quiet period outside the lock. Preserve the current
   two-second safety rule. Under the lock, verify quietness without sleeping; if a
   relevant mtime became recent, return the existing `quiet_period` outcome and retry
   outside the lock. Use a reconcile-specific apply seam if needed so unrelated
   `apply_plan` consumers retain their existing contract.
3. Acquire the lock, then validate **every** captured input and inventory before
   recovery/staging/writes, including live no-op plans. A changed file, missing input
   appearing, inventory change, or relevant day/minute boundary makes this plan stale;
   release and rebuild through the existing safe retry policy. Use conservative
   minute/day invalidation for clock-driven decisions if needed; do not implement the
   sibling phase's public `next_boundary` or tick gates here.
4. Apply with the existing guarded-write machinery. Keep repeat preflight after staging,
   per-replacement safeguards, recovery manifests, and applied/deferred-file accounting.
   Partial application remains terminal and is never replayed.
5. Release the guard immediately on successful application or failure. Run the existing
   read-only `plan_budget_for_sync` enrichment after release, preserving its existing
   use of daily input versus post-apply disk data. It is report enrichment, not an input
   to planned writes. Emit the existing result plus timing.

Dry-run executes the same planner without lock acquisition, quiet waits, owner-file
creation, staging, recovery, or note writes. It retains its existing report behavior.

Integrate polling into `task_status_hooks/retry.rs` using `RetryEnv`. For a pending plan
blocked only by the lock, calculate the existing upper-half jitter window and poll the
acquisition every 150 ms until its end or the overall remaining retry budget, whichever
comes first. Acquisition before that endpoint immediately proceeds to full validation;
never acquire and drop just as a readiness probe. Do not run the whole planner every 150
ms. If a contention window expires, advance the existing retry schedule within the
original overall budget. Other retryable reasons retain their existing full jittered
backoff and rebuild inputs. Preserve the initial attempt for timeout zero, deadline
overflow safety, and the rule that an active apply may finish after the retry budget. A
discarded plan never writes anything.

Add `lock: { waited_ms, attempts, held_ms }` to reconcile success/error JSON. Define all
three as nonnegative integers: `attempts` counts actual OS lock probes across the
invocation, `waited_ms` sums contention waiting (excluding planning and other backoffs),
and `held_ms` sums guarded intervals across attempts through release. Uncontended live
acquisition has one probe; dry-run and failures before acquisition have zero values.
Attach metrics once in the orchestration layer so early failures and budget exhaustion
are covered. Existing output and reason fields stay intact. Timing reads use monotonic
time; owner `acquired_at` is display metadata only.

In `tick/adapters.rs`, append the lock summary to the tasks step's existing `detail` for
success and waiting/failure results where available. Keep older child JSON and stored
receipts readable, current outcomes/cadences unchanged, and diagnostics out of JSON
stdout. Coordinate with bob-cli-s9.12 through the source/API and bead notes; that phase
owns dirty-input gates and `next_boundary`, not this child epic.

Test with injected planning/acquisition hooks and fake time:

- Another writer can acquire the lock while reconcile is computing; no unrelated writer
  acquires during validation/staging/application.
- A changed read-only dependency or ancestor, config/settings change, note
  addition/removal/rename, missing input appearing, and journal membership/content
  change between planning and acquisition all prevent stale writes, including no-op.
- An edit during staging and a failure after the first replacement retain the existing
  recovery and non-retry behavior.
- A lock released just after a poll is acquired within the next polling interval;
  polling does not rerun the planner or exceed its deadline. Non-lock backoff retains
  its current sequence. Test zero/short/large budgets and mixed retry reasons.
- JSON remains one document; timings reflect multiple attempts and dry-run zeros; tick
  detail includes them and older output remains accepted.

## Phase acceptance

Each earlier phase runs its focused tests. This phase closes integration gaps and
documents the final contract in `docs/task-status-hooks.md` and the appropriate tick
reference. Update existing retry help wording in `task_status_hooks/mod.rs` to explain
short lock polling versus other backoffs without adding CLI options. Follow `docs.md`;
regenerate generated CLI references with `just docs-gen`, then run `just docs-check`. Do
not edit generated reference prose by hand.

Measure on **athena**, retaining the pre-implementation commit and build profile. Use an
isolated fixture vault, separate lock/config/state/cache paths, and a fixed effective
date. Restore the same fixture outside each measured sample so live reconcile performs
identical work; also measure a no-change fixture. Never run live reconcile for
benchmarking against Bryan's real vault. Exercise both ordinary note edits and
structural edits, and distinguish quiet-period effects.

- Use `scripts/dev/bench_scans --only task-reconcile` for dry-run before/after
  end-to-end measurements. Preserve its read-only command allowlist; use a separate
  fixture runner for live writes.
- Measure baseline lock hold using external OS-lock tracing or the phase lock-guard
  build before moving the lock. Compare that instrumented original placement with the
  final code using equivalent instrumentation and the same optimized build profile.
  Report the precise SHAs and method; do not compare a debug baseline to a release
  candidate or label end-to-end time as lock hold time.
- Report median/p95 total time, actual held time, and release-to-acquisition latency
  with a controlled contender, with at least 20 measured samples plus explicit
  warmup/first-use notes. Include fixture file count, host, sample counts, poll
  interval, cache state, and whether quiet-period waiting was required.
- The structural acceptance is that scans, planning, quiet sleeps, and budget enrichment
  no longer occur under the lock. The measured held-time median/p95 must fall for the
  representative fixture; investigate any failure rather than hiding it in total-runtime
  results. Remaining full read-set validation cost is expected and must not be traded
  for weaker correctness. Timing tolerances belong in the benchmark report;
  deterministic correctness tests should not depend on tight CI wall-clock thresholds.
- Optional Mac numbers are best effort only; use the tailnet memory and normal access
  rules first. No Mac-only code change or deployment is required by this phase.

Run `cargo fmt --all`, focused Rust library/CLI suites for locks, guarded writes,
reconcile, and tick, then `just check`. If scripts change, run `just check-scripts`. Use
`/sase_monitor` for long verification commands per host instructions. If a gate failure
reproduces identically on the clean base, record the failure and reproduction as a
`PROPOSED FOLLOW-UP:` with any existing tracking bead, and do not strand the phase on
it. No unrelated fixes or task-bead creation are part of this plan.

Publish concise before/after evidence on the assigned bead and make it available to the
child land agent and bob-cli-s9.18. If an artifact is used, follow the audited SASE
artifact workflow; store only fixture data and aggregate timing results. The child land
agent verifies the whole originating phase, confirms no stale epic symbols, and supplies
the completion note for bob-cli-s9.11 without closing bob-cli-s9.
