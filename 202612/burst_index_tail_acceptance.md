---
tier: epic
title: Measure the cold-index tail fairly, restore cold-index coalescing, and pass
  burst acceptance
goal: 'bob-ledger-tools''s burst coordinator coalesces cold-index work again; a matched
  5+5 lane-traced background profile in a window that both builds finish indexing
  inside passes all four burst_bar targets; bob-cli-s9.19.3.1 and bob-cli-s9.19.3
  are closed so the land agent can close bob-cli-s9.19.7.3.

  '
parent_bead: bob-cli-s9.19.7.3
decisions:
  idle_window:
    ask: Should the matched 5+5 use an idle window long enough for both builds to
      finish cold indexing inside it?
    choices:
      index_complete: A 120 s window that both builds finish indexing in; all four
        targets still apply
      fixed_70s: Faster indexing pulls the control's cut-off tail into the count;
        s9 likely stays blocked
    default: index_complete
    why: Both builds then count the same index work; 70 s penalizes the faster build
    answer: index_complete
phases:
- id: index-tail
  title: Record cold-index milestones and test the truncated-tail reading at 120 s
  depends_on: []
  size: medium
  description: 'index-tail: in bob-plugins, add idle-relative index milestones, a
    pre/post-index Long Task split, and a matched --idle-ms option to the background
    profiler with tests and docs, then run 2+2 paired diagnostics at 120 s for current
    master and an activation-on variant against a coordinator-off control.'
- id: cold-index-coalescing
  title: Let cold indexing start bursts again and fix any coordinator-caused excess
  depends_on:
  - index-tail
  size: medium
  description: 'cold-index-coalescing: in bob-plugins bob-ledger-tools, revert the
    activationAllowed gating (or apply the fixed_70s fix), fix every surviving coordinator-caused
    bucket excess with tests, keep relation-index reads exact, deploy, and post a
    passing 2+2 paired diagnostic at the decided window.'
- id: matched-closeout
  title: Run the matched 5+5 and gesture check, register reports, and close the burst
    beads
  depends_on:
  - cold-index-coalescing
  size: medium
  description: 'matched-closeout: in bob-plugins, run the matched 5+5 lane-traced
    background profile at the decided window plus the gesture re-check, register sanitized
    reports on bob-cli-s9.19.3, and close bob-cli-s9.19.3.1 and bob-cli-s9.19.3 only
    when all four burst_bar targets pass.'
proposed_by: bbugyi200.athena.bob-cli-s9.19.7.3
proposed_with: claude/opus
decided_by: auto
create_time: 2026-12-05 12:22:13
status: done
bead_id: bob-cli-s9.19.7.3.1
---

- **PROMPT:** [prompts/202612/burst_index_tail_acceptance.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/burst_index_tail_acceptance.md)
- **BEAD:** [bob-cli-s9.19.7.3.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-s9/bob-cli-s9.19.7.3.1.md)

# Plan: Measure the cold-index tail fairly, restore cold-index coalescing, and pass burst acceptance

## Context

This epic finishes phase `bob-cli-s9.19.7.3` ("burst-acceptance") of
`plan:202612/s9_closeout.md`. That phase has already had ten agent runs. Read the parent
epic `bob-cli-s9.19.7`, its phase `bob-cli-s9.19.7.3` (note #1), `bob-cli-s9.19.3`
(notes #1–#10), and `bob-cli-s9.19.3.1` (notes #1–#2) with `sase bead read` before
starting.

The parent epic's DECISION is final: **`burst_bar = matched_control`**. In one matched
5+5 lane-traced background run, the candidate passes only if all four targets hold:

- lane-attributed idle Long Task median of 0, with freshness memo slices counted as lane
  work;
- `longTaskCount` median within 2 of the control median;
- `longTaskMaxMs` median at most the control p95;
- `idleCpu:bob-ledger-tools` median at least 30% below the control median.

The control is the candidate with only `this.setupBurstRefreshCoordinator();` removed
from `plugins/bob-ledger-tools/src/170-plugin-lifecycle.js`, plus its regenerated
bundle.

### What the ten runs established

All code is in bob-plugins, plugin `bob-ledger-tools`.

1. **The coordinator saves CPU only when cold indexing can start a burst.**
   - At `5e4ec4ca` (freshness slicing), metadata `changed` events could start a burst.
     The `bob-cli-s9.19.7.2` paired 70 s diagnostic measured `idleCpu:bob-ledger-tools`
     17,680 ms against 27,104 ms for the control (34.8% below). It had 0 lane-attributed
     idle Long Tasks.
   - `087e3cb9` (by this phase's 4th run) stopped metadata events from starting a burst
     (`observe(path, { activationAllowed: false })` in
     `src/169-plugin-burst-refresh.js`). They can still extend a burst that a vault
     write started.
   - The matched 5+5 at `7ee9308e` (`087e3cb9` plus its bundle) passed 3 of 4 targets:
     - lane-attributed Long Tasks 0;
     - `longTaskCount` 10 against 9;
     - `longTaskMaxMs` 392 against a control p95 of 415.
   - It failed CPU: 27,154 ms against 26,924 ms (+0.85%). Matched comparison:
     `file:explicit:c61790aa2f4e3e9dd8ab228b`.
   - The `relation-index-publish` lane alone took a median 24,700 ms of that run's idle
     time. Without a burst, `relationIndexEnsureTurnFlush`
     (`src/171-relation-index-lifecycle.js`) publishes once per task. Each
     `publishRelationIndex` rebuilds every map over all records, and cold indexing
     produces thousands of these tasks. In the `bob-cli-s9.19.3` note #4 run (activation
     allowed), the same lane took 88.9 ms in 29 runs.
2. **The "excess" that prompted `087e3cb9` matches a truncated index tail, not new
   work.** The corrected 2+2 at `5e4ec4ca` (`file:explicit:baf9c05669218cef2231564d`,
   per-task `startMs` relative to the idle window) shows:
   - **Control** idle Long Tasks: 3 and 2, all `dataview`/`obsidian`. All start between
     67.2 s and 69.4 s, at the end of the 70 s window. Each sample's last one is the
     roughly 120 ms `dataview` task.
   - **Candidate** idle Long Tasks: 6 and 8.
     - The same roughly 120 ms `dataview` task starts at about 40 s.
     - A cluster follows at about 49–51 s: `dataview`, `obsidian`, `unknown`, and
       `block-id-prompt:buildBasenameIndex` co-buckets.
     - One `block-id-prompt` task follows at about 60 s.
     - None is lane-attributed.
   - **Reading.** With coalescing, cold indexing finishes about 28 s sooner. The
     post-index tail (Dataview completion, resolved-time handlers) then lands inside the
     window. The control's matching tail starts at 67–69 s, so most of it falls after 70
     s.
   - **Caveat.** This is two samples per side, and no index-completion marker was
     recorded. Phase `index-tail` must prove or refute it.
3. **The count and CPU targets conflict in a 70 s window.**
   - Any change that saves the required 30% of CPU speeds up indexing.
   - That pulls tail Long Tasks the control never shows into the candidate's count.
   - Removing the speed-up with `087e3cb9` also removed the saving.

### Measurement facts phases rely on

- **Runners.** `scripts/obsidian-perf.cjs` accepts `--idle-ms` up to
  `MAX_IDLE_WINDOW_MS = 120_000`. `scripts/run-obsidian-perf-repeat.cjs` hard-codes
  `BACKGROUND_IDLE_MS = 70_000` for `--background-only` and refuses samples whose
  requested window differs.
- **No index marker.** Background-only runs never call `waitForMetadataIndex`, so no
  report records when cold indexing finishes.
- **Lane-trace output.** `--lane-trace` already records each idle Long Task's start,
  duration, lane, and sanitized bucket (`bucketTasks`). It also records per-lane totals
  and per-bucket medians.
- **Pitfalls that cost earlier runs whole turns.**
  - Run monitors from the opened bob-plugins checkout, not the bob-cli workspace.
  - Load profiler scripts from that checkout, not from `/tmp`.
  - Pass the frozen snapshot's `input` vault, not its parent. Otherwise the run loads 0
    plugins and its trace reads `plugin-missing`.
  - Reject any sample with fewer than 19 enabled and loaded plugins.

## Governing decisions

Read each record with `sase memory read decisions:<keyword> -r "<why>"` before changing
the behavior it governs.

- **`decisions:ready-is-freshness-gated`, `decisions:task-status-is-derived`,
  `decisions:task-lanes-are-sticky`, `decisions:today-is-read-from-the-ledger`,
  `decisions:task-deps-are-depends-on-links`, `decisions:projects-block-from-prj-line`**
  - Coalescing changes when derived data is computed or published, never what it
    contains.
  - Nothing persists a classification.
- **`decisions:mac-capture-is-a-thin-client`.** No daemon and no resident helper
  process.
- **`decisions:bob-cli-releases-ride-a-daily-train`.** No `Cargo.toml` version,
  `CHANGELOG.md`, or release work.
- **`decisions:decision-rules-are-read-at-planning-time`.** Re-read the roster before a
  design choice a record might govern.

> [!decision] idle_window = index_complete
>
> **Window.** Matched acceptance profiles each sample until both of these hold:
>
> - Obsidian's metadata cache is clean and the Dataview index (when present) reports
>   ready;
> - a settle margin of at least 10 s has passed since then.
>
> Use 120 s, the profiler's current cap. Raise the cap only if a control sample in
> `index-tail` needs more, and record the evidence.
>
> **Comparison.** Both builds use the same requested window. The four `burst_bar`
> targets apply unchanged over it. A sample whose marker falls outside the window is
> invalid, not passing.

> [!decision] idle_window = fixed_70s
>
> **Window.** Matched acceptance keeps the 70 s window. Phase `index-tail` still records
> the index marker, at 70 s, as evidence.
>
> **Fix.** Phase `cold-index-coalescing` may coalesce only lanes that do not speed up
> index completion enough to pull tail Long Tasks into the window. Start with a lane
> that publishes data rather than painting, such as `relation-index-publish`.
>
> **Failure.** If no configuration passes all four targets in a paired diagnostic, phase
> `matched-closeout` still runs the 5+5 and records the failure.

## Rules for every phase

1. **Open other repos properly.**
   - Open bob-plugins with `/sase_repo` and read its `AGENTS.md`. Open the `plans`
     sidecar the same way when a step says so.
   - Work only in the printed path. Never edit `~/bob` directly.
2. **Build, test, deploy.**
   - Edit plugin `src/` fragments and regenerate with `npm run build`. Never hand-edit a
     generated `main.js`, and keep each hand-edited fragment at or below 1,000 lines.
   - Run `npm ci` after checkout or lockfile changes. Run `npm test` and
     `npm run validate`, plus `npm run docs:check` when docs change.
   - Keep every `docs/develop/` page under its word budget; split a page rather than
     exceed it.
   - Deploy with `bob plugins sync`. If it refuses, follow `AGENTS.md` and
     `docs/develop/deployment.md`, and never pass `-F`.
3. **Measure honestly.**
   - Use `/sase_monitor` for every long command or wait.
   - Real-Obsidian samples run on athena under `xvfb-run -a`, with the runners' existing
     load gate.
   - Use one frozen snapshot of `~/bob`, fixture date `2026-12-03`, and the same Bob and
     Obsidian 1.15.1 executables on both sides.
   - Name the host, commits, managed build hashes, medians, and p95s.
4. **Keep reports sanitized.**
   - Registered artifacts carry aggregate counts and allowlisted identifiers only.
   - No raw profiles, stacks, note names, paths, or note content.
   - Register with `sase artifact create --bead <bead>`.
5. **Correctness over speed.** Rendered output, memo contents, queues, counts, and lints
   stay identical on the same inputs, proven by tests. Synchronous callers never see
   stale facts.
6. **Preserve coordinator behavior.** Keep lane ordering, latest-work coalescing,
   maximum deferral, direct/bypass semantics, and disposal.
7. **Leave non-coordinator subsystems alone.**
   - `bob-cli-uh` owns the block-id-prompt basename index, and `bob-cli-ui` owns the
     nav-groups tree.
   - No Dataview change and no resident process.
8. **Scratch builds.** Remove every scratch control or variant worktree when the phase
   ends.
9. **Follow-ups.** Record follow-ups as `PROPOSED FOLLOW-UP:` notes on your own phase
   bead; do not create beads. No phase edits memory notes.
10. **Never close** `bob-cli-s9.19.7.3`, `bob-cli-s9.19.7`, `bob-cli-s9.19`,
    `bob-cli-s9`, or this epic.

## Phase index-tail

**Repo:** bob-plugins. **Files:**

- `scripts/obsidian-perf.cjs`, `scripts/obsidian-perf-support.cjs`, and
  `scripts/obsidian-perf-instrumentation.cjs`;
- `scripts/run-obsidian-perf-repeat.cjs`;
- their tests (`scripts/test-obsidian-perf*.cjs`, including the lane-trace tests);
- the profiler section of `docs/develop/validation.md`.

No plugin source changes.

**Change.**

1. **Index milestones.** In every background sample, record idle-window-relative times
   for these events, each `null` when it never happened inside the window:
   - Obsidian's metadata cache first becoming clean (the existing
     `metadataIndexCleanExpression`, polled at most every 250 ms, or a `resolved`
     listener installed before the window);
   - Dataview's index-ready signal, when the plugin exposes one;
   - the Tasks plugin reaching `Warm`.

   Each value is a number or `null`; never record vault text.

2. **Tail split.** Under `--lane-trace`, label each idle Long Task `pre-index` or
   `post-index` against the metadata-clean milestone. Report counts per label and per
   bucket.
3. **Window option.** Add `--idle-ms` to `run-obsidian-perf-repeat.cjs`
   `--background-only`.
   - Default 70,000; maximum the profiler cap.
   - The requested window joins the shared comparison identity, so different windows
     never aggregate or compare.
   - Matched comparisons report each side's milestone medians and p95s. They also report
     the number of samples whose metadata-clean milestone fell inside the window.
4. **Help and docs.** Update `--help` and the profiler docs.
5. **Tests.**
   - Milestone sanitization.
   - The `null` milestone path.
   - Pre/post labelling at the boundary.
   - Window identity refusal.
   - Comparison math on synthetic samples.
   - Unchanged output when the new options are off.

**Diagnostic.** Build two scratch variants from current master in throwaway worktrees:

- the coordinator-off control described in Context;
- an activation-on variant: master with only `087e3cb9`'s `activationAllowed` gating
  reverted, plus its regenerated bundle.

Then run two 2+2 paired `--background-only --lane-trace --idle-ms 120000` comparisons on
one frozen snapshot: control against current master, and control against activation-on.
Use the matched runner's `--plugin-root` and `--compare-plugin-root`; if the runner
fixes background samples at five, use the profiler's two-run path, as the 4th run did.

**Report on your bead** as a sanitized artifact. For each build, give:

- milestone times;
- idle Long Tasks split pre/post index, by bucket;
- the four `burst_bar` metrics over 120 s;
- `idleCpu:bob-ledger-tools`;
- the `relation-index-publish` lane total.

Say plainly whether the truncated-tail reading in Context holds. It holds if, over a
window both builds finish indexing in, activation-on's idle Long Task count is within 2
of the control's, with CPU at least 30% below. Report every bucket whose excess survives
the longer window.

If a control sample's metadata-clean milestone falls outside 120 s, raise the cap with a
test and rerun that pair.

**Acceptance.** `npm test`, `npm run validate`, and `npm run docs:check` pass; the
artifact is registered; the scratch worktrees are removed.

## Phase cold-index-coalescing

**Depends on:** `index-tail`. **Repo:** bob-plugins, plugin `bob-ledger-tools`.

**Files:**

- `src/169-plugin-burst-refresh.js`;
- `src/171-relation-index-lifecycle.js`, only if a fix needs it;
- `scripts/test-ledger-tools-burst-refresh.cjs` and the relation-index tests.

**Change.**

1. **Restore cold-index activation** under the decided window.
   - With `idle_window = index_complete`, revert `087e3cb9`'s `activationAllowed` gating
     so metadata `changed`/`deleted` events can start a burst again. Replace its
     regression test with one asserting that metadata-only activity starts a burst and
     coalesces `relation-index-publish`.
   - With `idle_window = fixed_70s`, follow that callout's fix.
2. **Fix surviving excess.** For each bucket `index-tail` reported with a surviving
   excess, decide whether the coordinator causes it:
   - burst timing that concentrates other work;
   - deferred lanes that force catch-up in non-lane callers;
   - duplicate rebuilds.

   Fix each coordinator-caused one with a focused operation-count or correctness test.
   Record each non-coordinator one with its bucket and count as a `PROPOSED FOLLOW-UP:`
   note.

3. **Keep relation-index consumers exact.** A v1 `api.relationIndex` read still flushes
   a pending publish synchronously (`flushRelationIndexPublish`). Add a test proving
   that a read during an active burst returns the same maps as a cold publish.

**Verify.** `npm test` and `npm run validate` pass. Deploy with `bob plugins sync`.

**Diagnostic.** Run a 2+2 paired lane-traced diagnostic at the decided window: the
deployed candidate against a fresh coordinator-off scratch control. Post its sanitized
four-target table, with milestones and the pre/post split, on your bead. Only start the
matched 5+5 phase with a diagnostic that shows all four targets passing; otherwise
record which target misses and why, and keep iterating within this phase.

## Phase matched-closeout

**Depends on:** `cold-index-coalescing`. **Repo:** bob-plugins. This phase finishes
`plan:202612/burst_acceptance_closeout.md` sections 2–4 for `bob-cli-s9.19.3.1` and
`bob-cli-s9.19.3`.

**Matched acceptance.**

1. Keep the deployed candidate tree stable for every sample; note any concurrent deploy.
2. Build the coordinator-off scratch control from the candidate's exact commit.
3. On athena, run `scripts/run-obsidian-perf-repeat.cjs --background-only --lane-trace`
   at the decided `--idle-ms`. Use one frozen snapshot, fixture date `2026-12-03`, the
   control as `--plugin-root`, and the candidate as `--compare-plugin-root`.
4. Score by `burst_bar`. Record:
   - every sample, median, p95, and pass/fail;
   - the per-bucket table and the pre/post index split;
   - milestones, and how many samples fell inside the window;
   - trace completeness: 0 dropped runs, no coordinator replacement.
5. **Gesture re-check.** Run `obsidian-perf.cjs --runs 1 --warmups 0` on the candidate.
   Report `walk` and `close_task` time and Long Tasks against:
   - `bob-cli-s9.19.7.3` note #1;
   - `bob-cli-s9.19.3` note #4;
   - the s9.18 matrix `file:explicit:9461c779fdc904873f2f2a4b`.

   Investigate walk Long Tasks above 30.

6. **Reports.**
   - Register sanitized comparison, sample, and gesture reports on `bob-cli-s9.19.3`.
   - Reconcile the candidate's bundle hashes with the deployed vault.
   - Remove the scratch control.

**Closeout, only when all four targets pass.**

1. Run `sase bead epic-symbols bob-cli-s9.19.3.1` and resolve every entry.
2. Close `bob-cli-s9.19.3.1`. The note covers:
   - the source audit;
   - all four targets;
   - artifact refs;
   - every follow-up triage outcome in `bob-cli-s9.19.3.1` note #2, preserved verbatim
     in substance.
3. Run `just symvision` if the recipe exists; record it when absent.
4. Open the `plans` sidecar with `/sase_repo`. Set `status: done` in both
   `202612/burst_long_task_remainder.md` and `202612/burst_acceptance_closeout.md`.
5. Close `bob-cli-s9.19.3`. The note covers:
   - slicing and coalescing semantics;
   - the window decision;
   - the passing matched and gesture results;
   - the implementation commits;
   - artifact refs.
6. If any target fails, record the full result on `bob-cli-s9.19.3`, leave `.3` and
   `.3.1` open, and close only this phase with that evidence.

## Landing

The land agent for this epic:

1. **Audits the work.** It reviews every phase's commits and notes and confirms both:
   - matched acceptance passed;
   - `bob-cli-s9.19.3` and `bob-cli-s9.19.3.1` are closed.
2. **Triages follow-ups.** It runs `/sase_new_task` on each `PROPOSED FOLLOW-UP:`,
   corroborating `bob-cli-uh` and `bob-cli-ui` instead of duplicating them.
3. **If both beads are closed,** it closes `bob-cli-s9.19.7.3` with a note citing the
   passing comparison, the closes, and the window decision.
4. **If acceptance failed,** it records the blocker on `bob-cli-s9.19.7.3` and leaves it
   open. Under `burst_bar = matched_control`, the landing chain stops at `bob-cli-s9.19`
   and reports the blocker.
