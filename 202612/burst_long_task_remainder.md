---
tier: epic
title: Remove the burst coordinator's idle Long Tasks at their measured source
goal: 'The background profile shows no idle Long Tasks from burst-coordinator lanes,
  and its Long Task count matches a coordinator-disabled control in the same run,
  so bob-cli-s9.19.3 can close.

  '
decisions:
  acceptance:
    ask: Judge the burst work against a same-run coordinator-off control instead of
      the old count of 9?
    choices:
      matched_control: Passes with no lane Long Tasks and a count within 2 of the
        same-run control
      historical_band: Keeps the 7-11 band; indexing Long Tasks may keep bob-cli-s9.19.3
        open
    default: matched_control
    why: The fixture changed, and the coordinator-off build measured 9 and 32 on it
    answer: matched_control
phases:
- id: freshness-snapshot
  title: Keep the freshness per-note cache incremental for undated Tasks dates
  depends_on: []
  size: small
  description: 'freshness-snapshot: in bob-plugins, make freshnessSnapshotDateField
    represent a Tasks 8.x TasksDate wrapper with a null moment, so freshnessBuildMemo
    stops clearing its per-note cache and re-evaluating every task on each Tasks cache
    update, with unit tests and a deploy.'
- id: lane-trace
  title: Attribute idle Long Tasks to burst lanes in the Obsidian profiler
  depends_on: []
  size: medium
  description: 'lane-trace: in bob-plugins, add an opt-in --lane-trace to obsidian-perf.cjs
    and run-obsidian-perf-repeat.cjs that times every burst-coordinator lane run from
    outside the plugin, and reports idle Long Tasks, Long Tasks that overlap a lane
    run, and per-lane totals in the sanitized reports, with tests.'
- id: burst-acceptance
  title: Matched control profile and closeout evidence for bob-cli-s9.19.3
  depends_on:
  - freshness-snapshot
  - lane-trace
  size: medium
  description: 'burst-acceptance: in bob-plugins, run the matched 5+5 lane-traced
    background profile of the deployed build against a scratch coordinator-disabled
    control, rerun the gesture check, register sanitized reports on bob-cli-s9.19.3,
    and record the result table there.'
proposed_by: bbugyi200.athena.bob-cli-s9.19.3
proposed_with: claude/opus
parent_bead: bob-cli-s9.19.3
decided_by: auto
create_time: 2026-12-04 12:33:11
status: done
bead_id: bob-cli-s9.19.3.1
---

- **PROMPT:** [prompts/202612/burst_long_task_remainder.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/burst_long_task_remainder.md)
- **BEAD:** [bob-cli-s9.19.3.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-s9/bob-cli-s9.19.3.1.md)

# Plan: Remove the burst coordinator's idle Long Tasks at their measured source

## Context

This child epic finishes `bob-cli-s9.19.3` ("Time-slice the burst refresh coordinator's
flush"), a phase of `plan:202612/s9_landing_remainder.md`. Its land agent closes
`bob-cli-s9.19.3`. That phase's slicing code has landed in bob-plugins (`902161c0`,
`cdefbc4d`) and is deployed. Its matched 5+5 background profile still measured a median
of 24 Long Tasks on both the pre-slicing and the sliced build, against a target of 7–11
(bead note #2).

The diagnosis is in `file:explicit:1dfd12d27b10852c22f8000f` and in bead note #3. Read
the report before starting any phase. In short:

- **The idle window is a cold-index window.** About 5,400 metadata `changed` events
  cover the whole 70 s window while Obsidian indexes the fresh vault copy. The
  coordinator stays in burst mode and flushes every 2 s.
- **Each coordinator Long Task is a single lane.** It is `freshness-status-bar` (once
  `freshness-marks`), 110–160 ms per run, once per flush. Slicing works, but it cannot
  split one lane.
- **Root cause of that lane's cost.** `freshnessSnapshotDateField` in
  `plugins/bob-ledger-tools/src/225-plugin-freshness-note-cache.js` gets `task.due` and
  `task.start` from Tasks 8.6.0. Those getters return a `TasksDate` wrapper whose
  `moment` getter is `null` for an undated task.
  - `planCoerceDate` returns null for it, so the field falls through to
    `freshnessSnapshotUnrepresentable()`.
  - `freshnessBuildMemo` then clears its per-note cache and re-evaluates every task
    (about 5,100 tasks, 110–125 ms) on every Tasks cache update.
- **The remaining idle Long Tasks are indexing work the coordinator does not schedule.**
  This is 8–11 per sample: Dataview `FileImporter` and IndexedDB, block-id-prompt
  `buildBasenameIndex`, `navGroupsTreeHandleChanged`, `relationIndexApplyFile`, and one
  `bankSpawnFetch` spawn.
- **No matched baseline exists.** A build that never sets up the coordinator measured 9
  and 32 Long Tasks on today's fixture. The historical 9 came from another frozen input
  (`2584cc…` versus today's `35b935…`).

## Governing decisions

- `decisions:ready-is-freshness-gated` and `decisions:task-status-is-derived`
  - Freshness classification stays a read-time evaluation.
  - `freshness-snapshot` only makes an existing input signature representable.
  - Every memo, queue, count, and lint result must stay identical. No new stored
    classification, cache of derived status, or write is added.
- `decisions:mac-capture-is-a-thin-client`
  - No phase adds a daemon or resident process.
  - The profiler work is test tooling only.
- `decisions:bob-cli-releases-ride-a-daily-train`
  - No bob-cli release work happens here; every phase is in bob-plugins.

Do not re-ask the parent epic's `github_mux` decision; it does not apply here.

> [!decision] acceptance = matched_control
>
> `burst-acceptance` passes when the deployed build, measured against a scratch
> coordinator-disabled control in one matched 5+5 lane-traced background run, has:
>
> - a median of 0 idle Long Tasks attributed to lanes;
> - a `longTaskCount` median within 2 of the control's median;
> - a `longTaskMaxMs` median no higher than the control's p95;
> - `idleCpu:bob-ledger-tools` at least 30% below the control's median.
>
> The historical 7–11 band is dropped.

> [!decision] acceptance = historical_band
>
> `burst-acceptance` keeps the parent plan's targets:
>
> - `longTaskCount` median 7–11;
> - `longTaskMaxMs` no higher than master's;
> - `idleCpu:bob-ledger-tools` at least 30% below 26905.215 ms.
>
> If the count misses only because of Long Tasks not attributed to lanes, record a
> `PROPOSED FOLLOW-UP:` for each owning subsystem on `bob-cli-s9.19.3`. Then leave that
> bead open for the land agent to triage.

## Phase freshness-snapshot

**Repo:** bob-plugins, plugin `bob-ledger-tools`. Edit `src/` fragments, run
`npm run build`, and never hand-edit `main.js`.

1. **Represent TasksDate wrappers.** In `freshnessSnapshotDateField`
   (`src/225-plugin-freshness-note-cache.js`), handle an object that has a `moment` key.
   - A `null` or `undefined` moment snapshots the same as a null field (`["n"]`).
   - A valid moment snapshots as `["date", <local YYYY-MM-DD>]`, as today's
     `planCoerceDate` path does.
   - Only a value that is truly unreadable stays unrepresentable.
   - Do not change `planCoerceDate`'s own contract, which other callers use.
2. **Audit the other fallbacks.**
   - Check every other `freshnessSnapshotUnrepresentable()` branch in that file against
     the real shape of a Tasks 8.6 `Task`: `status`, `tags`, `dependsOn`, recurrence,
     the `*Date` fields, and the `scheduled`/`created`/`start`/`due` getters.
   - Fix any other branch that a normal task reaches.
   - Use a small stub modeled on Tasks' `TasksDate` (`constructor(date)`, a
     `get moment()` returning a clone or `null`) rather than the vault's plugin bundle.
3. **Tests.** Extend the freshness note-cache unit tests (find them with
   `grep -l freshnessNoteInputSignature scripts/*.cjs`), and add any new file to
   `package.json`'s test lists.
   - A task list with `TasksDate` fields, dated and undated, produces a representable
     signature.
   - Adding or removing a due date changes that note's signature.
   - After one note's tasks change, `freshnessBuildMemo` re-evaluates only that note and
     the notes its identity changes dirty. Count the calls to
     `freshnessEvaluateNoteTasks`.
   - The rebuilt memo's `queue`, `counts`, and lints equal a cold full rebuild of the
     same input.
4. **Acceptance.**
   - `npm test` passes.
   - Deploy with `bob plugins sync`.
   - On the bead, report the per-rebuild re-evaluated note count and memo build time
     before and after, for a Tasks-shaped fixture of at least 5,000 tasks across 250
     notes where one note changes.
   - Use the existing performance-test style (`scripts/test-*-performance.cjs`), or a
     one-off measurement script that is not committed.

## Phase lane-trace

**Repo:** bob-plugins. **Files:** `scripts/obsidian-perf.cjs`,
`scripts/obsidian-perf-instrumentation.cjs` (if needed),
`scripts/run-obsidian-perf-repeat.cjs`, their tests (`scripts/test-obsidian-perf.cjs`,
`scripts/test-obsidian-perf-repeat.cjs`), and the profiler section of `docs/develop/`
that documents these scripts.

No plugin source changes: the trace attaches from outside the plugin.

1. **Option.**
   - Add `--lane-trace` to `obsidian-perf.cjs`, valid with and without
     `--background-only`.
   - `run-obsidian-perf-repeat.cjs` forwards it to every sample and records it in the
     shared identity, so traced and untraced runs never compare.
   - Update both scripts' `--help` text.
2. **Attach.**
   - After the census pass and before the idle window starts, wrap the live
     `app.plugins.plugins["bob-ledger-tools"].burstRefreshCoordinator.run`.
   - Every `work` function it receives is replaced by a wrapper. The wrapper records
     `{ lane, startMs: performance.now(), durationMs }` in a renderer buffer and then
     calls the original.
   - Every lane run goes through `run()`: sliced, direct, and bypass. A missing plugin
     or coordinator records `laneTrace: { status: "unavailable" }` instead of failing.
3. **Attribute.**
   - Classify each idle-window Long Task, using its existing `startMs`.
   - It is lane-attributed when a traced lane run of at least 50 ms overlaps it.
   - Report these idle-window values:
     - `idle` count, total, and max;
     - the lane-attributed Long Task count, with counts by lane;
     - per-lane `runs`, `totalMs`, `maxMs`, and `over50Ms`.
   - Lane keys are plugin-internal identifiers, not note names. Keep every existing
     privacy guarantee of the sanitized report.
4. **Repeat summaries.**
   - When traced, add `idleLongTaskCount` and `laneLongTaskCount` to the per-sample
     metrics, the background summary, and the matched comparison table, with median and
     p95 like the other metrics.
   - Existing metrics and their order stay unchanged.
5. **Tests.**
   - Argument parsing and help text.
   - Attribution on synthetic Long Task and lane-trace data: overlap edges, runs under
     50 ms, and an unavailable trace.
   - The new report fields, and the repeat summary and comparison with traced and
     untraced inputs.
   - A traced run refuses comparison with an untraced one.
6. **Acceptance.**
   - `npm test` passes.
   - Run one real traced background sample against the deployed checkout. Put its idle,
     lane-attributed, and per-lane numbers on the bead.

## Phase burst-acceptance

**Repo:** bob-plugins. The profile runs wait on the host-load gate and can take hours.
Hand every long command to `/sase_monitor` before starting it, and never end a turn
waiting for it.

1. **Builds.**
   - **Final:** the current bob-plugins master with both earlier phases landed. It must
     also be the build `bob plugins sync` deployed.
   - **Control:** a scratch `git worktree` of that same commit under `/tmp`.
     - Remove the `this.setupBurstRefreshCoordinator();` call in
       `plugins/bob-ledger-tools/src/170-plugin-lifecycle.js`, then run `npm run build`
       there.
     - Never commit, push, or deploy it, and remove the worktree afterwards.
2. **Matched background profile.**
   - Run `node scripts/run-obsidian-perf-repeat.cjs --background-only --lane-trace` with
     `--plugin-root` set to the control and `--compare-plugin-root` set to the final
     checkout.
   - Use `--fixture-date 2026-12-03`, the s9.18 Obsidian executable, the Bob binary, and
     the source vault `~/bob`.
   - Run it under `xvfb-run -a` on athena, as `bob-cli-s9.19.3`'s earlier runs did (see
     its bead notes).
3. **Targets.** Apply the `acceptance` decision exactly.
4. **Gesture re-check.**
   - Run one all-enabled gesture profile of the final build with
     `obsidian-perf.cjs --scenario all-enabled --runs 1 --warmups 0`.
   - Report `walk` and `close_task` medians and Long Tasks against the s9.18 matrix
     (`file:explicit:9461c779fdc904873f2f2a4b`) and against bead note #2 (walk 155.80 ms
     / 1, close_task 2446.60 ms / 7).
   - If walk Long Tasks exceed the `4518975a` baseline of 30, record a
     `PROPOSED FOLLOW-UP:` with the attribution.
5. **Evidence.**
   - Register each sanitized comparison and gesture report with
     `sase artifact create --bead bob-cli-s9.19.3`.
   - Put the result table on `bob-cli-s9.19.3`: control and final medians, p95s, and
     pass or fail per target.
   - Record each subsystem that owns idle Long Tasks not attributed to lanes as a
     `PROPOSED FOLLOW-UP:` on `bob-cli-s9.19.3`, with its stacks and counts.
6. **Never close `bob-cli-s9.19.3` from this phase.** Its closure belongs to this epic's
   land agent, and only when the targets pass.
