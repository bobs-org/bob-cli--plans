---
tier: tale
size: medium
title: Finish freshness burst work and land its matched-control acceptance
goal:
  Eliminate coordinator-attributed idle Long Tasks, pass all four matched-control
  targets, and close bob-cli-s9.19.3.1 and parent phase bob-cli-s9.19.3.
proposed_by: bbugyi200.athena.bob-cli-s9.19.3.1.land
proposed_with: codex/gpt-6-astra
bead: bob-cli-s9.19.3.1
create_time: 2026-12-04 16:07:48
status: done
---

- **PARENT:**
  [202612/burst_long_task_remainder.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/burst_long_task_remainder.md)
- **BEAD:**
  [bob-cli-s9.19.3.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-s9/bob-cli-s9.19.3.1.md)

# Finish freshness burst work and land its matched-control acceptance

This tale finishes the remaining work of epic `bob-cli-s9.19.3.1` and its parent phase
`bob-cli-s9.19.3`. The coder owns the landing as well as the implementation; there is no
later land agent for this tale. Keep the approved `acceptance = matched_control`
decision. Do not substitute the rejected historical-count branch.

## Verified starting point

Read `plan:202612/burst_long_task_remainder.md` through `sase artifact read`, and read
the epic, all three children, and parent phase through `sase bead read`.

- bob-plugins `7df35a63` represents TasksDate wrappers, recurrence objects, and invalid
  moments. Incremental evaluation works; do not redo that phase.
- bob-plugins `90187e52` adds external lane tracing, report attribution, and matched-run
  identity checks. Those are implemented; do not redo that phase.
- The land audit at bob-plugins `9ff8e387` ran the freshness-incremental and three
  profiler suites: **100 passed, zero failed**. It reviewed both implementation commits,
  current source, every child note, and the acceptance artifacts.
- The matched 5+5 result is a failure, even though the measurement phase closed. Parent
  phase note #4 and `file:explicit:17c29306311995cb6ab77a86` give:

  | Metric                                  | Coordinator-off control |        Final | Required final             |
  | --------------------------------------- | ----------------------: | -----------: | -------------------------- |
  | Lane-attributed idle Long Tasks, median |             unavailable |           10 | 0                          |
  | All Long Tasks, median                  |                      10 |           26 | within 2 of control        |
  | Maximum Long Task, median / control p95 |            370 / 385 ms |       395 ms | at most control p95        |
  | bob-ledger-tools idle CPU, median       |            26666.445 ms | 17495.606 ms | at least 30% below control |

  Freshness status owns median 9 lane Long Tasks; freshness marks owns 1. The final's
  non-lane idle count is median 10, while control idle count is 2 in three samples and
  10/15 in the others. The maximum-duration miss is in startup.

- The 5,000-task / 250-note benchmark in child `.1` evaluates only one changed note, but
  still takes about 75 ms per memo build. About 52 ms is the all-task signature pass. In
  the live cold-index run, many notes also change together.
- Later plugin commits `ce4d7528` and `9ff8e387` repair Track Card rendering and add
  acceptance coverage. They do not change the freshness or profiler code. Later bob-cli
  changes `b6c3fdbb` and `0af091a4` concern capture aliases and glossary publication. No
  integration patch was required by the land audit. Recheck subsequent drift before
  closing.

## Constraints and governing decisions

- `decisions:ready-is-freshness-gated`, `decisions:task-status-is-derived`: preserve
  read-time classification and identical rows, queues, counts, lints, ranks, dependency
  invalidation, and current-input behavior. No persisted freshness/status classification
  and no stale read optimization.
- `decisions:task-lanes-are-sticky`, `decisions:task-deps-are-depends-on-links`,
  `decisions:projects-block-from-prj-line`, `decisions:today-is-read-from-the-ledger`,
  and `decisions:recurring-occurrences-walk-when-due`: preserve the current lane,
  dependency/project-blocking, ledger Today, and recurring occurrence inputs and
  results; signature optimization does not change their semantics.
- `decisions:mac-capture-is-a-thin-client`: no daemon or resident helper process.
- `decisions:bob-cli-releases-ride-a-daily-train`: no Cargo version or changelog edits,
  and no release work.
- `decisions:decision-rules-are-read-at-planning-time`: retain these governing
  decisions; consult additional records if diagnosis expands governed behavior.
- Work in bob-plugins opened through `/sase_repo`; read its `AGENTS.md`. Edit fragments
  and regenerate `main.js` with `npm run build`; keep each hand-edited fragment at most
  1,000 lines. Deploy through `bob plugins sync`, following the documented
  overwrite-refusal workflow without `-F`.
- Keep the existing profiler's cold-index window, Long Task threshold, sample identity,
  and load gate. Do not hide work outside the measured window, disable useful lanes,
  discard valid slow samples, or weaken acceptance thresholds.

## 1. Bring freshness work below the Long Task boundary

Inspect `225-plugin-freshness-note-cache.js`, `226-plugin-freshness-memo-build.js`, the
row adapter and memo invalidation callers, and the two freshness lane callers. Measure
signature creation, note evaluation, and final queue/count/lint assembly separately on
the existing Tasks-shaped fixture and a real cold-index sample.

Replace avoidable allocation and duplicate reads in the input-signature pass. The
current representation creates labeled arrays for every field, JSON-encodes every note,
and reads all twelve date aliases even where they mirror each other. Use a compact
collision-safe representation and reuse per-note context reads. Any fast path for Tasks
objects must prove its shape/field precedence; retain a general path for plain objects
and divergent aliases. Object identity alone is not sufficient: Tasks objects and their
fields can mutate in place.

Preserve null/undefined and invalid-date behavior where the row adapter observes a
difference; unreadable values still force safe recomputation. Keep identity changes
invalidating dependent notes. Ensure status and marks reuse an already current memo
rather than rebuilding it independently for the same generation.

If profiling still finds a lane over 50 ms because many notes changed, bound background
work across macrotasks with explicit generation validation and atomic publication.
Synchronous consumers must still obtain current facts; cancellation, new edits, unload,
and day/config changes must never publish a mixed-generation memo. Do not just move a
long synchronous memo build to another callback.

Extend the existing tests with output parity against a cold rebuild for in-place edits,
null/invalid/throwing dates, divergent aliases, recurrence, dependency changes,
removal/rename/reorder, and changes to today/snooze/config inputs. Update tests that
inspect the old signature encoding to assert the semantic contract. For any yielding
path, test invalidation during work and unload cancellation. Report 5,000-task benchmark
medians/p95s and note-evaluation counts; use operation counts for deterministic guards
rather than a noisy new absolute unit-test limit.

## 2. Explain and remove the coordinator's residual Long Task gap

Use short paired diagnostics before paying for another 5+5 run. The scratch
coordinator-off build must differ from the candidate only by removal of
`this.setupBurstRefreshCoordinator();` in `170-plugin-lifecycle.js` and the resulting
regenerated bundle. Preserve the control's ordinary lane fallbacks.

Correlate CPU samples with Long Task intervals and the existing lane trace in both
builds. Inspect startup as well as idle. The earlier stack report is
`file:explicit:1dfd12d27b10852c22f8000f`; it names Dataview import/IndexedDB,
block-id-prompt basename rebuilding, `navGroupsTreeHandleChanged`,
`relationIndexApplyFile`, and a bank subprocess spawn. It does not establish each
subsystem's share in the matched run, so do not present those shares as known.

Use local diagnostic instrumentation or extend the profiler narrowly if needed.
Registered output may contain only aggregate counts and fixed allowlisted
subsystem/function identifiers, never raw profiles, stacks, note names, paths, or
content. If adding report fields, test sanitization, interval alignment, and the same
instrumentation on control and candidate. Preserve existing metric order and
traced/untraced identity refusal.

Fix coordinator-caused extra work, burst timing, or duplicate rebuilds identified by
this comparison, including any integration gap revealed by later changes. Preserve lane
ordering, latest-work coalescing, maximum deferral, direct/bypass semantics, and
disposal. Add a focused correctness/count regression for each fix. Do not turn the
unverified hypothesis that promise continuations coalesce into a separate task;
resolving the final/control excess remains this epic's work.

The lander's follow-up triage is recorded on `bob-cli-s9.19.3.1`. Independently
confirmed preexisting basename/tree-index inefficiencies are separately tracked as
`bob-cli-uh` and `bob-cli-ui`, with independent work-count evidence in
`file:explicit:15575a3da72589300a9ef251`; do not wait for those tasks or for downstream
phase `bob-cli-s9.19.4`, which is itself blocked by this landing. Coordinate any
necessary shared-file change by recording its scope on the affected bead. No third-party
Dataview change or new resident process is authorized here.

## 3. Verify and collect the final matched evidence

Run `npm ci` after checkout/lock changes, then `npm run build`, `npm test`, and
`npm run validate`. Run `npm run docs:check` if documentation changed. Update profiler
documentation only if its supported interface changes. In bob-cli, file-change
verification is `just check`; never run `just check-full`.

Deploy the candidate with `bob plugins sync`. Preserve a stable candidate tree for every
sample and record managed build hashes, including any uncommitted changes; a new commit
SHA is not a prerequisite. Use `/sase_monitor` for all long commands and waits, and
preserve explicit continuation instructions for this tale's remaining acceptance and
closeout. A measurement-only handoff must not close the epic before its result is
inspected.

Run the original matched 5+5 protocol on athena with
`scripts/run-obsidian-perf-repeat.cjs --background-only --lane-trace`, a single frozen
snapshot of `~/bob`, fixture date `2026-12-03`, the same Bob executable and Obsidian
1.15.1 executable for both sides, control as `--plugin-root`, and candidate as
`--compare-plugin-root`. Use the runner's existing load gate and `xvfb-run -a`. All four
targets in the starting table must pass. Record every sample, median, p95, pass/fail,
and trace completeness (zero dropped runs and no coordinator replacement). A
startup-only maximum miss still fails its target.

Repeat the all-enabled gesture check with `--runs 1 --warmups 0`; report walk and
close_task time/Long Tasks against parent note #4 and the s9.18 matrix
`file:explicit:9461c779fdc904873f2f2a4b`. Investigate walk Long Tasks above 30. Register
sanitized comparison, sample, and gesture reports on `bob-cli-s9.19.3` and link them in
the current epic's verification note. Reconcile candidate versus deployed bundle hashes
after the run using the safe deployment rules; concurrent deploys must be reported
accurately. Remove the scratch control afterwards.

## 4. Finish this epic and its parent phase

This is the final step of the tale. It must run after passing verification, in the same
work turn as the final code when possible. It must never wait for this work's commit
SHA, push, or CI result. Re-read the epic and all descendants and notes, confirm every
approved target and all remaining work above is complete, and review source/history
drift since `9ff8e387` in bob-plugins and `0af091a4` in bob-cli. Preserve the lander's
follow-up triage outcomes in the close note.

1. Run `sase bead epic-symbols bob-cli-s9.19.3.1`. Resolve every entry by wiring,
   privatizing, a justified non-test pragma, or deletion; re-key only if a concrete
   still-open later bead genuinely needs it. The previous audit found none.
2. Close normally with
   `sase bead close bob-cli-s9.19.3.1 --note "<source/drift audit, all four matched targets, gesture/gate evidence and artifact refs, and follow-up outcomes>"`.
   If closure reports unfinished descendants or exemptions, finish those first. Never
   force a successful nested landing. Canceled/superseded work requires an explicit
   deliberate resolution and reason, never force merely to make it pass.
3. Run `just symvision` if available; record its absence if no recipe exists. Open the
   plans repository with `/sase_repo`, then set `status: done` in the frontmatter of
   `202612/burst_long_task_remainder.md` (the epic PLAN currently resolves under
   `sase/repos/plans/`). Use the path printed by the repo skill.
4. Re-read `bob-cli-s9.19.3.1` for its parent link. The parent is the phase
   `bob-cli-s9.19.3`. Verify that the passing child acceptance completes its
   burst-slicing scope, including the previously recorded failed measurements.
   Inspect/retire any exemptions on that phase and close only that phase normally:
   `sase bead close bob-cli-s9.19.3 --note "<slicing semantics, passing matched control and gesture results, implementation and artifact references>"`.
   Leave containing epic `bob-cli-s9.19` and its plan to its already-waiting land agent.
   Do not mark `202612/s9_landing_remainder.md` done.
5. Finish through `/sase_final` so all changed repositories, including the plan status,
   are committed by the host. Report the two closures and validation.
