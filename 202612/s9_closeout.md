---
tier: epic
title: Finish the MacBook latency landing and close bob-cli-s9
goal: "The burst coordinator's freshness lanes stop producing idle Long Tasks and its
  matched background profile meets the chosen bar, the Track Card, Root Card, shared
  property-card host, and Branches cabinet stop refreshing on unrelated vault writes,
  the editor CPU gate passes on athena and apollo and measures the Gaps-section painter,
  and bob-cli-s9.19.3, bob-cli-s9.19.3.1, bob-cli-s9.19.4, and bob-cli-s9.19.5 are
  closed so the landing chain can close bob-cli-s9.19 and bob-cli-s9.

  "
parent_bead: bob-cli-s9.19
decisions:
  burst_bar:
    ask: Should bob-cli-s9.19.3 close only when all four same-run control targets pass?
    choices:
      matched_control:
        All four targets must pass; s9 stays open until the non-lane Long Task gap is
        gone
      lane_free:
        Lanes must cause no Long Tasks; attributed non-lane excess becomes tasks and s9
        can close
    default: matched_control
    why:
      It is the bar already set, and the non-lane gap has no proven non-coordinator
      cause
    answer: matched_control
phases:
  - id: lane-attribution
    title:
      Attribute every idle Long Task to a sanitized subsystem bucket in the profiler
    depends_on: []
    size: medium
    description:
      "lane-attribution: in bob-plugins, extend the Obsidian profiler's --lane-trace so
      each idle-window Long Task gets a sanitized owner/function bucket from the CPU
      samples inside its interval, and matched repeat comparisons report per-bucket
      counts for both builds, with alignment and sanitization tests."
  - id: freshness-slicing
    title: Bound the freshness memo build so background lanes never run a long task
    depends_on:
      - lane-attribution
    size: medium
    description:
      "freshness-slicing: in bob-plugins bob-ledger-tools, make the freshness-status-bar
      and freshness-marks lanes build the freshness memo in bounded, lane-traced slices
      with generation validation and atomic publication, keep synchronous
      freshnessEnsureMemo callers exact, add parity and cancellation tests, and deploy."
  - id: burst-acceptance
    title: Remove the coordinator-caused Long Task excess and close bob-cli-s9.19.3
    depends_on:
      - freshness-slicing
    size: medium
    description:
      "burst-acceptance: in bob-plugins, use paired attributed diagnostics to find and
      fix the remaining coordinator-caused idle Long Tasks, run the matched 5+5
      lane-traced background profile and gesture check, register sanitized reports, then
      close bob-cli-s9.19.3.1 and bob-cli-s9.19.3 under the burst_bar decision."
  - id: card-refresh
    title:
      Route card-host and Branches refreshes through relevance filters and burst lanes
    depends_on:
      - burst-acceptance
    size: medium
    description:
      "card-refresh: in bob-plugins bob-ledger-tools, carry out bob-cli-s9.19.4: filter
      the Track Card, Root Card, and Branches cabinet listeners to relevant paths, drop
      unfiltered resolved listeners, schedule the shared property-card host and cabinet
      rebuilds through burst lanes, test, deploy, measure, and close bob-cli-s9.19.4."
  - id: editor-gate
    title: Recalibrate the editor CPU gate and bring the Gaps-section painter under it
    depends_on:
      - card-refresh
    size: medium
    description:
      "editor-gate: in bob-plugins, carry out bob-cli-s9.19.5: recalibrate the expanded
      editor CPU ceilings over athena and apollo runs, measure and memoize the
      Gaps-section painter, fail the gate on unmeasured registered editor extensions,
      deploy, and close bob-cli-s9.19.5."
proposed_by: bbugyi200.athena.1k4
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-05 06:25:28
status: wip
---

- **PROMPT:**
  [prompts/202612/s9_closeout.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/s9_closeout.md)

# Plan: Finish the MacBook latency landing and close bob-cli-s9

## Context

`bob-cli-s9` ("Make Bob operations in Obsidian fast on the 8 GB MacBook",
`plan:202611/bob_obsidian_mac_latency.md`) has 18 closed phases. Its land agent planned
the leftover regressions and integration work as child epic `bob-cli-s9.19`
(`plan:202612/s9_landing_remainder.md`). Read both epics and their landing notes with
`sase bead read` before starting; `bob-cli-s9` note #11 is the full landing triage.

State of `bob-cli-s9.19` today:

| Phase                                      | State                                 |
| ------------------------------------------ | ------------------------------------- |
| `.1` stats-scan (bob-cli `0bf707434`)      | closed                                |
| `.2` cli-integration (bob-cli `771d37119`) | closed                                |
| `.6` ssh-scope (chezmoi)                   | closed                                |
| `.3` burst-slicing, with child epic `.3.1` | open; acceptance fails 3 of 4 targets |
| `.4` card-refresh                          | open; never started                   |
| `.5` editor-gate                           | open; never started                   |

The waiting agents for `.4`, `.5`, and the `bob-cli-s9.19` land agent were dismissed,
and the `.3.1` landing tale (`plan:202612/burst_acceptance_closeout.md`) stopped after
its first step, so nothing will finish this work on its own. This epic finishes it. Each
phase closes the existing beads it names. Closing `bob-cli-s9.19` and `bob-cli-s9` is
not a phase: this epic's `parent_bead` link hands the landing back. After this epic
lands, its land agent closes `bob-cli-s9.19`, then `bob-cli-s9`, while each remains
complete.

### Burst work so far

All of it is in bob-plugins, plugin `bob-ledger-tools`.

- **Coordinator slicing landed.** `902161c0` and `cdefbc4d` run one queued lane per
  macrotask (`src/169-plugin-burst-refresh.js`).
- **Undated Tasks dates fixed.** `7df35a63` stopped TasksDate wrappers from clearing the
  per-note freshness cache.
- **Lane trace landed.** `90187e52` added `--lane-trace` to `scripts/obsidian-perf.cjs`
  and `scripts/run-obsidian-perf-repeat.cjs`.
- **Signatures compacted.** `5b9056e2` compacted freshness input signatures (4 date
  reads instead of 12, no JSON) and lets the status-bar and marks lanes share one memo
  per generation.
  - Benchmarks on 5,000 tasks across 250 notes, one note changed: plain median about 32
    ms (was about 75); Tasks-shaped median about 45 ms, p95 47–51 ms.
  - With 50 dirty notes the build is still about 59 ms.
- **Failed 5+5 at `90187e52`.** The matched run (bead `bob-cli-s9.19.3` note #4,
  `file:explicit:17c29306311995cb6ab77a86`) scored:

  | Metric                               | Coordinator-off control |      Final | Target                     |
  | ------------------------------------ | ----------------------: | ---------: | -------------------------- |
  | lane-attributed idle Long Tasks      |                     n/a |  10 median | 0                          |
  | `longTaskCount` median               |                      10 |         26 | within 2 of control        |
  | `longTaskMaxMs` median (control p95) |               370 (385) |        395 | at most control p95        |
  | `idleCpu:bob-ledger-tools` median    |              26666.4 ms | 17495.6 ms | at least 30% below control |
  - `freshness-status-bar` owned 9 of the 10 lane Long Tasks.
  - Non-lane idle Long Tasks were a median of 10 in the final build, against 2 in three
    of five control samples.
  - The `longTaskMaxMs` miss came from a startup Long Task.

- **Paired check after `5b9056e2`.** The last agent ran one short paired check (70 s
  idle, fixture 2026-12-03, same snapshot, zero dropped lane runs). This is its
  transcript summary; it was never recorded on a bead.
  - Control: 3 idle Long Tasks, 228 ms total, 119 ms max.
  - Candidate: 15 idle Long Tasks, 1,193 ms total, 155 ms max.
    - 7 lane-attributed, all `freshness-status-bar`: 10 runs, 642 ms total, 7 over 50
      ms.
    - `freshness-marks` stayed under 50 ms.
    - 8 unattributed, none overlapping a lane run.

**Mechanism behind the lane Long Tasks.** This comes from the source and the counts
above.

- **Without the coordinator**, `scheduleFreshnessStatusBar`
  (`src/240-plugin-freshness-status.js`) falls back to a 150 ms throttle. Each build
  during the cold-index burst sees few dirty notes, so it stays under 50 ms, even though
  total CPU is higher.
- **With the coordinator**, the lane waits for the 2 s maximum-deferral flush. Each
  build then sees about 2 s of dirty notes and runs 60–150 ms in one task.
- **Slicing lanes cannot split one memo build.**

**Unverified hypothesis about the 8 non-lane Long Tasks.** While the memo is stale for
up to 2 s, any synchronous `freshnessEnsureMemo()` caller outside a lane pays the large
build. Callers include walker footers, plan and ready blocks, dependency and block
marks, and keep-moving marks. Earlier stack samples
(`file:explicit:1dfd12d27b10852c22f8000f`, taken before `7df35a63`) named other code:

- Dataview import and IndexedDB;
- block-id-prompt basename rebuilds (`bob-cli-uh`);
- `navGroupsTreeHandleChanged` (`bob-cli-ui`);
- `relationIndexApplyFile`;
- one bank spawn.

No per-subsystem share has been measured, so do not present any of these as the cause.

### Later work that this epic must coexist with

- **Track Card landing.** It rewrote the Track Card into fragments: `ce4d7528`,
  `9ff8e387`, `cbbf8a39`, `062df608`, plus `b896064b` and earlier.
  - Its listeners now live in `src/249zf4-track-card-lifecycle.js`, not
    `249zf-track-card-host.js`.
  - It added a per-source cache invalidated by `trackCardInvalidateSource(path)`.
- **bob-cli since `bob-cli-s9.19` started.**
  - `729906f08`, `e05de38ae`, `2448cc678`: albums.
  - `5b13b7da9`: pomodoro sort.
  - `76cb35158`, `b6c3fdbb3`: capture aliases.
  - `0af091a40`, `2c83b5b72`: glossary.
  - None touches the burst, card-host, or editor-gate code. The land agent rechecks
    drift.

## Governing decisions

Read each record with `sase memory read decisions:<keyword> -r "<why>"` before changing
the behavior it governs.

- **`decisions:ready-is-freshness-gated`, `decisions:task-status-is-derived`,
  `decisions:task-lanes-are-sticky`, `decisions:today-is-read-from-the-ledger`,
  `decisions:task-deps-are-depends-on-links`, `decisions:projects-block-from-prj-line`,
  `decisions:recurring-occurrences-walk-when-due`**
  - Freshness, status, lanes, Today, and blocking stay read-time evaluations with
    identical results.
  - Slicing changes when the memo is computed, never what it contains.
  - Nothing persists a classification.
- **`decisions:cabinets-absorb-catalogs-at-render-time`,
  `decisions:album-tracks-are-stored-projections`,
  `decisions:areas-hang-from-the-vault-root`, `decisions:vault-root-is-path-canonical`**
  - Card and cabinet output stays byte-identical, and stored callouts and track pages
    are never written.
  - `card-refresh` changes only when render-time data refreshes.
- **`decisions:mac-capture-is-a-thin-client`.** No daemon or resident helper process.
- **`decisions:bob-cli-releases-ride-a-daily-train`.** No `Cargo.toml` version,
  `CHANGELOG.md`, or release work.
- **`decisions:decision-rules-are-read-at-planning-time`.** Re-read the roster before a
  design choice a record might govern.

> [!decision] burst_bar = matched_control
>
> This keeps `bob-cli-s9.19.3.1`'s approved `acceptance = matched_control` bar. In one
> matched 5+5 lane-traced background run, the candidate passes only if all of these
> hold:
>
> - lane-attributed idle Long Task median of 0, counting Long Tasks whose bucket is a
>   freshness memo slice as lane-attributed;
> - `longTaskCount` median within 2 of the control median;
> - `longTaskMaxMs` median at most the control p95;
> - `idleCpu:bob-ledger-tools` median at least 30% below the control median.
>
> `burst-acceptance` must fix every coordinator-caused excess the attribution finds. If
> the targets still fail, it records the result on `bob-cli-s9.19.3` and leaves `.3` and
> `.3.1` open. The landing chain then stops at `bob-cli-s9.19` and reports the blocker.

> [!decision] burst_bar = lane_free
>
> This replaces the auto-decided `acceptance = matched_control` bar of
> `bob-cli-s9.19.3.1`. The candidate passes when all of these hold:
>
> - lane-attributed idle Long Task median of 0, freshness slices included;
> - `longTaskMaxMs` median at most the control p95;
> - `idleCpu:bob-ledger-tools` at least 30% below the control median;
> - every idle Long Task above the control's median count is assigned a subsystem bucket
>   in the matched comparison.
>
> `burst-acceptance` still fixes any excess whose bucket is coordinator or freshness
> code. For each remaining bob-plugins subsystem with a median excess of 2 or more, use
> `/sase_new_task` to file a task or corroborate one (`bob-cli-uh` and `bob-cli-ui`
> already exist). Third-party buckets such as Dataview are recorded, not filed. Then
> close `.3.1` and `.3`, stating in the close notes that this bar replaced the
> total-count target.

## Rules for every phase

1. **Open other repos properly.** Open bob-plugins (and the `plans` sidecar, when a step
   says so) with `/sase_repo`. Use the printed path and read bob-plugins `AGENTS.md`.
   Never edit `~/bob` directly.
2. **Build, test, deploy.**
   - Edit plugin `src/` fragments and regenerate with `npm run build`. Never hand-edit a
     generated `main.js`, and keep each hand-edited fragment at or below 1,000 lines.
   - Run `npm ci` after checkout or lockfile changes. Then run `npm test` and
     `npm run validate`, plus `npm run docs:check` when docs change. Keep every
     `docs/develop/` page under the 8,000-word budget, splitting a page rather than
     exceeding it.
   - Deploy with `bob plugins sync`. If it refuses, follow `AGENTS.md` and
     `docs/develop/deployment.md`, and never pass `-F`.
3. **Measure before and after.**
   - Name the host, commits or managed build hashes, fixture date, Obsidian version, and
     medians and p95s.
   - Use `/sase_monitor` for every long command or wait.
   - Real-Obsidian samples run under `xvfb-run -a` with the runners' existing load gate.
4. **Keep reports sanitized.** Registered artifacts carry aggregate counts and
   allowlisted identifiers only: no raw profiles, stacks, note names, paths, or note
   content. Register them with `sase artifact create --bead <bead>`.
5. **Correctness over speed.** Rendered output, memo contents, queues, counts, and lints
   stay identical on the same inputs, proven by tests. A deferral that can serve stale
   facts to a synchronous caller, or skip a needed refresh, is a bug.
6. **Close beads normally.**
   - Close only the existing beads your phase names, with
     `sase bead close <id> --note "<evidence>"`.
   - Never use `--force` merely to make a close succeed.
   - If a close is refused, for example because a dependency is still open, record the
     refusal as a note on that bead and leave it for the land agent.
   - Never close `bob-cli-s9.19`, `bob-cli-s9`, or this epic.
7. **Follow-ups and memory.** Report follow-ups on your own phase bead as
   `PROPOSED FOLLOW-UP:` notes; do not create beads, except where the `lane_free` branch
   of `burst_bar` says to. No phase edits memory notes.

## Phase lane-attribution

**Repo:** bob-plugins.

**Files:**

- `scripts/obsidian-perf.cjs`, `scripts/obsidian-perf-support.cjs`, and
  `scripts/obsidian-perf-instrumentation.cjs`;
- `scripts/run-obsidian-perf-repeat.cjs`;
- their tests: `scripts/test-obsidian-perf*.cjs`, including
  `scripts/test-obsidian-perf-lane-trace.cjs`;
- the profiler page under `docs/develop/`.

No plugin source changes.

**Why.** The lane trace attributes only Long Tasks that overlap a traced lane run of at
least 50 ms. The rest are counted but unexplained. Without stacks in sanitized reports,
no matched run can separate coordinator-caused work from indexing work.

**Change.**

1. **Bucket each idle Long Task.** Under `--lane-trace`, take the CPU profile the run
   already records for the idle window. For each idle Long Task, sum sampled self time
   inside its interval by bucket and keep the top bucket, plus the top three with their
   milliseconds.
   - **Clock alignment.** Align the profile clock with the Long Task clock explicitly,
     for example by recording `performance.now()` in the renderer when the profile
     starts and checking it against a known marker. Test the alignment.
2. **Bucket identity.** A bucket is an owner plus an optional function. Every owner and
   function name is an identifier, never text from the vault.
   - Owners: a managed bob plugin id, a third-party plugin id, `obsidian`, `program`,
     `gc`, or `unknown`.
   - Function: the frame's function name, for managed bob-plugins frames only. Use
     `(anonymous)` for unnamed functions. Third-party and Obsidian frames carry no
     function name.
   - Drop any name that fails a strict identifier pattern.
   - Freshness memo work must land in identifiable buckets. `freshness-slicing` relies
     on this.
3. **Reports.**
   - Per sample, record bucket counts and totals.
   - In `run-obsidian-perf-repeat.cjs` comparisons, record per-bucket median Long Task
     counts for both builds and the per-bucket excess.
   - Preserve existing metric order and the identity refusal between traced and untraced
     runs.
   - Update `--help` text and the profiler docs.
4. **Tests.**
   - Sanitization: injected paths, note names, and content never reach a report.
   - Interval alignment, including Long Tasks at window edges.
   - Bucket ranking, and the unchanged output when `--lane-trace` is off.
   - Comparison math on synthetic samples.

**Acceptance.**

- `npm test` and `npm run validate` pass.
- One short paired `--background-only --lane-trace` diagnostic on athena runs the
  current master build against a scratch control whose only change is removing
  `this.setupBurstRefreshCoordinator();` in `src/170-plugin-lifecycle.js`, plus the
  regenerated bundle. It shows populated buckets for both builds.
- Post the per-bucket table on your bead as a sanitized artifact, and remove the scratch
  control afterwards.

## Phase freshness-slicing

**Repo:** bob-plugins, plugin `bob-ledger-tools`.

**Files:**

- `src/225-plugin-freshness-note-cache.js`, `src/226-plugin-freshness-memo-build.js`,
  and `src/230-plugin-freshness-api.js` (`freshnessEnsureMemo`);
- the lane callers: `src/240-plugin-freshness-status.js` (`scheduleFreshnessStatusBar` /
  `updateFreshnessStatusBar`) and `src/260-plugin-freshness-mark-render.js`;
- their tests, starting with `scripts/test-ledger-tools-freshness-incremental.cjs`.

**Goal.** No background freshness lane runs a memo build longer than one bounded slice,
however many notes are dirty. No synchronous caller ever sees a stale or mixed memo.

**Change.**

1. **Measure first.** On the existing Tasks-shaped 5,000-task / 250-note fixture, time
   signature creation, note evaluation, and final queue/count/lint assembly separately.
   Do this for 1, 50, and 250 dirty notes.
2. **Sliced background build.** Add a background build path used by the
   `freshness-status-bar` and `freshness-marks` lanes.
   - It processes notes in chunks across macrotasks, under a per-slice work bound
     measured in notes or tasks and backed by a small time budget. Assembly is also
     bounded if step 1 shows it can exceed the budget.
   - It captures the full input identity at start: the tasks array, `tasksGen`,
     `noteCacheGen`, `frontGen`, `dateText`, `configKey`, and `todayStamp`.
   - It revalidates that identity before every slice. It restarts or folds in new dirty
     notes when inputs change, and never publishes a memo built from mixed generations.
   - It publishes atomically by assigning `this.freshnessMemo` once. The existing
     review-changed trigger (`TODAY_RELOAD_EVENT`, live widget refresh) fires exactly as
     it does today.
   - The lane renders when the build publishes.
   - Unload, day rollover, and config change cancel the pending slices.
3. **Visible to the trace.** Every slice runs through
   `burstRefreshRunLane("<freshness slice lane>", work, { bypass: true })`, or an
   equivalent traced path, so `--lane-trace` times it. Slicing must never move Long
   Tasks out of the lane count.
4. **Synchronous callers stay exact.**
   - `freshnessEnsureMemo()` stays synchronous and returns current facts.
   - If a sliced build for the same inputs is in flight, finish its remaining work
     synchronously, reusing the progress, or discard it and build. Either way the result
     equals a cold rebuild.
5. **Keep the backlog small during bursts.** The control stays under 50 ms per build by
   refreshing every 150 ms. Keep incremental preparation running in slices while Tasks
   updates keep arriving, rather than only at the 2 s flush. Then synchronous callers
   rarely meet a large dirty backlog, and the background lanes only render.
   - Keep total bob-ledger-tools idle CPU at least 30% below the coordinator-off
     control. Prove that with the short paired diagnostic, not by assumption.

**Tests.**

- Output parity against a cold rebuild for:
  - in-place task edits;
  - null, invalid, and throwing dates, divergent date aliases, and recurrence;
  - dependency changes;
  - note removal, rename, and reorder;
  - today, snooze, and config changes.
- Invalidation between slices.
- Unload during slices.
- A synchronous call while a build is in flight.
- Exactly one publication per generation.
- Slice-count and per-slice work bounds, asserted as operation counts rather than
  absolute milliseconds.
- Existing coordinator tests stay green.

**Acceptance.**

- `npm test` and `npm run validate` pass, and the build is deployed with
  `bob plugins sync`.
- On your bead, report benchmark medians and p95s for 1, 50, and 250 dirty notes, both
  for the largest slice and the whole build.
- Run one short paired attributed diagnostic against a coordinator-off scratch control,
  built as in `lane-attribution`. It must show zero lane-attributed idle Long Tasks,
  freshness slices included, and the idle CPU comparison. Post its sanitized tables on
  your bead.

## Phase burst-acceptance

**Repo:** bob-plugins. This phase finishes the scope of
`plan:202612/burst_acceptance_closeout.md`, sections 2–4, for `bob-cli-s9.19.3.1` and
`bob-cli-s9.19.3`. Read that plan, both beads, and all their notes first. Preserve
`bob-cli-s9.19.3.1` note #2's follow-up triage outcomes in your close notes.

**Explain and remove the coordinator-caused excess.**

1. **Paired diagnostics first.** Run short paired attributed diagnostics: the current
   build against a coordinator-off scratch control, built as in `lane-attribution`. Use
   at least 2+2 samples before paying for a 5+5.
2. **Compare buckets, startup included.** Compare per-bucket idle Long Task medians
   between the two builds, and check startup too: the `longTaskMaxMs` miss came from
   startup.
3. **Fix every excess whose cause is the coordinator.** That includes:
   - burst timing that shifts other subsystems' work into long tasks;
   - lanes whose deferred work forces large catch-up in non-lane callers;
   - duplicate rebuilds;
   - an integration gap with later code.
4. **Preserve coordinator behavior.** Keep lane ordering, latest-work coalescing,
   maximum deferral, direct/bypass semantics, and disposal.
5. **Test each fix.** Add a focused correctness or operation-count regression for each.
6. **Leave non-coordinator subsystems alone.** A non-coordinator subsystem whose excess
   appears in both builds is not this phase's fix. `bob-cli-uh` and `bob-cli-ui` own the
   basename-index and nav-groups-tree handlers. No Dataview change and no resident
   process.

**Matched acceptance.**

- **Protocol.**
  - Deploy the candidate with `bob plugins sync` and keep its tree stable for every
    sample.
  - Run the matched 5+5 on athena with
    `scripts/run-obsidian-perf-repeat.cjs --background-only --lane-trace`.
  - Use one frozen snapshot of `~/bob`, fixture date `2026-12-03`, the same Bob and
    Obsidian 1.15.1 executables on both sides, the control as `--plugin-root`, and the
    candidate as `--compare-plugin-root`.
- **Scoring.** Judge the result by `burst_bar`.
  - Record every sample, median, p95, and pass/fail.
  - Record the per-bucket table and trace completeness: zero dropped runs, and no
    coordinator replacement.
- **Gesture re-check.** Run `obsidian-perf.cjs --runs 1 --warmups 0` and report `walk`
  and `close_task` time and Long Tasks. Compare them with `bob-cli-s9.19.3` note #4 and
  the s9.18 matrix `file:explicit:9461c779fdc904873f2f2a4b`. Investigate walk Long Tasks
  above 30.
- **Reports.**
  - Register sanitized comparison, sample, and gesture reports on `bob-cli-s9.19.3`.
  - After the run, reconcile the candidate's bundle hashes against what is deployed, and
    report concurrent deploys accurately.
  - Remove the scratch control.

**Closeout.** Do this only when the chosen bar passes; otherwise see the
`matched_control` callout.

1. Run `sase bead epic-symbols bob-cli-s9.19.3.1` and resolve every entry.
2. Close `bob-cli-s9.19.3.1` normally. The note covers the source audit, all targets,
   artifact refs, and follow-up outcomes.
3. Run `just symvision` if the recipe exists; record it when absent.
4. Open the `plans` sidecar with `/sase_repo` and set `status: done` in both
   `202612/burst_long_task_remainder.md` and `202612/burst_acceptance_closeout.md`.
5. Close phase `bob-cli-s9.19.3` normally. The note covers slicing semantics, the
   passing matched and gesture results, the implementation commits, and artifact refs.

## Phase card-refresh

**Repo:** bob-plugins, plugin `bob-ledger-tools`. This phase carries out
`bob-cli-s9.19.4` as specified in `plan:202612/s9_landing_remainder.md`, "Phase
card-refresh", updated for the current tree. Read `bob-cli-s9.19.4` and its related link
to `bob-cli-ui`.

**Current sources.**

- **Shared host.** `src/240c-plugin-property-card-host.js` (`scheduleRefresh`) and
  `src/240d-plugin-property-card-host-editor.js` (`propertyCardHostRefreshEditors`).
- **Track Card.** `src/249zf4-track-card-lifecycle.js`. Its listeners are:
  - an unfiltered metadata `resolved`;
  - `changed` plus vault create, modify, rename, and delete, each calling
    `trackCardInvalidateSource(path)` and `scheduleTrackCardRefresh()`;
  - album data through `apiAlbumSubscribe`.
- **Root Card.** `src/249zc-plugin-root-card-host.js`:
  - unfiltered `resolved` and vault create, modify, and delete listeners next to a
    path-filtered `changed`;
  - area data through `apiAreasSubscribe`.
- **Cabinets.** `src/241td-plugin-cabinet-branches.js` and
  `src/241tc-plugin-cabinet-prose.js`:
  - an animation-frame reconcile per metadata change, not de-duplicated;
  - duplicate 1,200 ms tree-rebuild timers on vault create, delete, and rename.
- **Older hosts.** Home, Notebook, and Ref-note share `createPropertyCardHost`.

**Change.**

1. **Shared host.** Route `scheduleRefresh` through a burst lane keyed per host kind. A
   refresh when no burst is active keeps today's timing.
2. **Track Card.**
   - Drop the unfiltered `resolved` listener.
   - Filter `changed` and the vault events to track pages and their album notes. Derive
     the predicate from the Track Card model, including the managed `parent` key.
   - Keep `trackCardInvalidateSource` for every path whose source the cache can hold,
     and prove that with a test.
   - Refresh only when a track page is open in some leaf.
3. **Root Card.**
   - Drop the unfiltered `resolved` and vault `modify` listeners.
   - Keep create, delete, and rename only for paths the existing `changed` filter
     already treats as relevant (`root.md`, dated period notes, `all_time.md`) or that
     can change root membership.
   - Rely on `apiAreasSubscribe` for area data.
4. **Cabinets.**
   - Branches returns early when no Branches cabinet is mounted, and de-duplicates the
     per-frame callback.
   - Branches and Prose share one delayed tree-rebuild scheduler run through a burst
     lane.
   - Do not change `navGroupsTreeHandleChanged`; `bob-cli-ui` owns it.
5. **Tests.** For each host:
   - an unrelated write schedules no editor refresh;
   - a relevant write does;
   - refreshes during a simulated burst coalesce into one;
   - unload leaves no timer or listener.

   Existing card, cabinet, Track UI, and real-Obsidian e2e suites stay green. Leave
   `bob-cli-ri` to its task, but do not make it worse.

**Acceptance.**

- Deploy with `bob plugins sync`.
- In one real-Obsidian run on a scratch vault copy, with a scripted burst writing 20
  unrelated notes, report editor refresh dispatches and CPU before and after. Under
  `--lane-trace` or the attribution buckets, show that the new card lanes cause no
  lane-attributed Long Tasks.
- Put the table on `bob-cli-s9.19.4`, then close it normally with a note naming the
  commits and evidence.

## Phase editor-gate

**Repo:** bob-plugins. This phase carries out `bob-cli-s9.19.5` exactly as specified in
`plan:202612/s9_landing_remainder.md`, "Phase editor-gate". Read `bob-cli-s9` note #10
for the apollo failure.

**Files:**

- `scripts/test-editor-update-cpu-performance.cjs`: `EXPANDED_HOTSPOTS`,
  `EXPANDED_BUDGETS_MS`, and `buildWorkload`;
- `docs/develop/editor-performance.md`;
- `plugins/bob-ledger-tools/src/278e-plugin-gap-section-paint.js`.

**Change.**

1. **Recalibrate.** Recalibrate every expanded ceiling as the maximum run-best × 1.25,
   rounded up to 0.5 ms, using three unchanged-tree runs on athena and three on apollo.
   - On apollo, use `ssh apollo` and a temporary rsync copy without `.git` or
     `node_modules`, then `npm ci`. Delete the copy afterwards.
   - Read the `tailnet` reference memory first.
   - If apollo is unreachable, keep athena-only ceilings and record a
     `PROPOSED FOLLOW-UP:`.
   - Record every sample in the doc.
2. **Gaps-section painter.**
   - Add the painter to `EXPANDED_HOTSPOTS` and to the workload, with a daily fixture
     that has a `## Gaps` section and timed ledger rows.
   - Memoize its parse and ribbon build, so an edit that changes neither reuses the
     previous result with identical output.
   - Remove the dead `gapSectionPaintViews` tracking, or initialize it as the `Set` its
     readers expect.
   - Do not change selection-driven rebuilds; `bob-cli-tl` owns them.
3. **Coverage guard.** Fail the gate when an editor extension registered through
   production setup is in neither hotspot list nor a commented exemption list.

**Acceptance.**

- `npm test` passes on athena, and the CPU gate passes on athena and, best-effort, on
  apollo.
- Deploy with `bob plugins sync`.
- Put the new ceilings and the Gaps-section per-op cost on `bob-cli-s9.19.5`, then close
  it normally.

## Landing notes for this epic's land agent

These notes are not a phase.

1. **This epic.** Verify, integrate, and close it as usual.
2. **`bob-cli-s9.19`.** Then handle the parent as the land-epic procedure describes.
   - Confirm its six phases and `.3.1` are closed with passing evidence, or with the
     `lane_free` outcome recorded.
   - Recheck drift since the commits listed above.
   - Close it, run `just symvision`, and set `202612/s9_landing_remainder.md` to
     `status: done` in the `plans` sidecar.
3. **`bob-cli-s9`.** Continue to its parent.
   - Recheck its goal and its note #11 triage outcomes.
   - Close it, and set `202611/bob_obsidian_mac_latency.md` to `status: done`.
4. **Stopping rule.** Stop at the first ancestor that is still incomplete, and record
   why on it. Never use `--force` to advance the chain.
