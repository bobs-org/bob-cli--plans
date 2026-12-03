---
tier: tale
title: Finish capture snapshot invalidation and land the latency repairs
goal:
  Completion snapshots preserve in-flight invalidations, acceptance claims match the
  evidence, and bob-cli-t1.15 plus its ready parent plan are closed normally.
size: medium
proposed_by: bbugyi200.athena.bob-cli-t1.15.land
proposed_with: codex/gpt-6-astra
bead: bob-cli-t1.15
status: done
---

- **PARENT:**
  [202612/capture_latency_land_repairs.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_latency_land_repairs.md)
- **BEAD:**
  [bob-cli-t1.15](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-t1/bob-cli-t1.15.md)
- **AGENTS:**
  - [bbugyi200.athena.bob-cli-t1.15.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t1.15.land.md)
- **COMMITS:**
  - [9cf8851](https://github.com/bobs-org/bob-cli/commit/9cf8851d14e70b51a0d6575566a1f2131f85fa73)
    — docs(capture): label paint/settle rows CLI-only with app acceptance owed on
    bob-cli-tq

# Finish capture snapshot invalidation and land the latency repairs

## Outcome and scope

Finish the remaining work in epic `bob-cli-t1.15`, then land it and recheck its parent
plan `bob-cli-t1`. One coder owns this bounded repair and its closeout; there is no
later land agent for this tale. Closeout happens in the same turn as the final code. It
must not wait for this work's own commit SHA, push, or CI run. Use the pre-landing macOS
snapshot gate before closing.

Read `bead:bob-cli-t1.15` and `plan:202612/capture_latency_land_repairs.md` through the
audited SASE commands. Use `/sase_repo` to open `bob-mac-capture` and the plans sidecar;
read each applicable AGENTS.md. Read artifacts through `sase artifact read`, not
directly from sidecars.

The land audit inspected all three child beads and every note, Rust repair `1157a309`,
acceptance `8426786c`, and Mac repairs `6e1b0638`, `65e97d2a`, `73e49c0a`, `6228bd32`,
`22e0d5e2`. Mac CI run `47109572222` succeeded on snapshot
`c7c1531adccedd21803ffa96ab6fd98b1a2969a7`; its tree is identical to landed `22e0d5e2`.
The request scopes, cold-empty cache writes, unchanged theme sweep, lane-turn defer,
open-first fallback, and added snapshot tests are present.

Post-start bob-cli drift through `8426786c` includes docs refresh `b246aedf`, SSH PATH
repair `e43c9a6c`, Gap Notes docs registration `312456f9`, Areas memory/docs `9a592c46`,
vault-cache declaration `a9739ea0`, Areas fixture repair `e8c5aa74`, and
compatibility-comment change `1b566fd6`. They preserve the capture repairs. The active
Go To reversal `bob-cli-tk` is an integration concern described below.

## Governing decisions

- `decisions:capture-keystrokes-have-latency-budgets`: keep the budgets, counters,
  bounded stores, latest-wins results, and stale-visual authorization rule. Report lane
  costs; do not introduce wall-clock unit-test assertions.
- `decisions:mac-capture-is-a-thin-client`: Bob remains the grammar and candidate
  authority; use its responses and preserve older-bob fallback.
- `decisions:hidden-walk-marks-refresh-on-show`: the approved repair plan extends the
  hidden-event dirty-only policy to completion snapshots.
- `decisions:similar-tasks-are-a-settled-heads-up`: preserve the 50 ms related gate; the
  warm-session investigation is outside this tale.
- `decisions:bob-cli-releases-ride-a-daily-train`: no Cargo version or changelog edits.
- `decisions:decision-rules-are-read-at-planning-time`: decisions stay on demand.

This tale makes no memory changes and does not redo the accepted Rust repair.

## 1. Preserve invalidations that arrive during snapshot refresh

In bob-mac-capture `CapturePanelModel.swift`, the current
`captureCompletionSnapshotsDidChange` returns immediately when the store is empty. An
event during the first refresh is therefore lost. With an existing store, `markDirty()`
can also be overwritten when an older in-flight refresh reaches
`completionSnapshotStore.finishRefresh`, which unconditionally clears dirty. Hidden
launch refresh is a concrete path: `AppDelegate.applicationDidFinishLaunching` starts a
forced refresh while the panel is hidden, and hidden events must survive until show.
Launch refresh itself is correctly wired; do not add a second launch refresh.

Implement an explicit invalidation generation/epoch, or an equivalent token:

- Count every relevant filtered event even when the store is empty. A refresh captures
  the invalidation version at its start.
- A reply can mark the store clean only if that version is still current. A partial or
  failed refresh must not certify missing or obsolete pools as fresh.
- While hidden, an event marks dirty and queues no new process. An older refresh may
  finish, but cannot erase the newer dirty mark. The next show refreshes.
- While visible, coalesce events during a refresh into one necessary follow-up; avoid
  parallel duplicate refreshes and retry loops on permanent failure.
- Keep client/vault/day isolation, 5-second refresh policy, and the 8 MiB estimated
  resident cap. Out-of-date snapshots may supply held visuals, but cannot cause
  `warmPickerOpened` to skip required current-context completion or authorize an action
  on dirty data. Inspect `presentWarmTaskPickerIfAvailable`,
  `cachedEmptyQueryCompletion`, and `tokenStartPool` together; retain the existing
  presentation authorization mechanism rather than inventing Swift grammar.

Add deterministic hosted tests with controllable fake-bob response release: event during
an empty initial refresh; event during an existing-store refresh while hidden followed
by show; visible events coalesced during a refresh; partial failure; dirty rows cannot
bypass required revalidation. Use bounded waits and structural request counts. Existing
snapshot/live row parity, one completion per ordinary picker open, day/identity
invalidation, and lazy closed-history tests stay green. Avoid a timeout wrapper that
waits indefinitely for an uncancellable child.

## 2. Check the actual Go To snapshot contract and acceptance claims

At the audit baseline the Mac snapshot probes include `(.taskGoto, "/", 0)`, while
bob-cli `8426786c` uses backslash for Go To (grammar 42). The store rejects a response
with the wrong context, so a fake-bob-only test can hide an absent pool. `bob-cli-tk` is
actively restoring slash; read its current state before editing. Integrate with whatever
grammar has actually landed, without waiting for that epic or resurrecting a superseded
spelling. Make the snapshot probe yield a Bob-confirmed `task_goto` context for the
supported version, with safe live-fetch fallback otherwise. Add a contract-sensitive
test using actual/current Bob responses, including mismatched-context rejection; do not
make fake-bob return `task_goto` for an argv the real CLI interprets differently.

In bob-cli `docs/develop/capture-performance.md`, distinguish subprocess-only results
from app paint acceptance. The table currently calls type/name keystroke-to-rows-painted
and preview-settled rows "Met" based only on CLI wall time, while the in-app report is
explicitly owed. Label those results accurately as CLI measurements with end-to-end app
evidence pending on `bob-cli-tq`. The default full `((` payload is intentional; the <300
KB budget applies only to explicit open-first, so do not call the unchanged full payload
a failed opt-in measurement. Preserve all numbers and budgets and the Mac artifact
`file:explicit:6091c23139c9cd56cba49a34`.

The Rust repair's phase note #1 also reports a routed dry-run p95 increase of 29.1%
despite the plan's <=20% condition, attributed to one sample. Resolve that claim with a
matched interleaved A/B for that lane (pre-repair `d962ee6a` versus current repaired
code, release builds, same private cache conditions, at least 20 measured samples,
identical payloads, record all samples). Record its result without discarding slow
samples; investigate any persistent regression caused by the repair. Do not repeat
unrelated benchmark work. For the Swift change record the structural lane cost: no new
hidden-event work, at most one coalesced visible follow-up, and unchanged normal
warm-open request count.

Update the Mac diagnostics/architecture descriptions and runbook guards only where the
freshness behavior changes. Do not trim unrelated documentation or alter the latency
decision record.

## 3. Verify the final tree

- Run `just check` in bob-cli; never run `just check-full`. The land audit's ToolRun
  `22f5c9b8356fe79a384568a1d11812f4` failed only on pre-existing `collapsible_if` at
  `capture/pomodoro_close.rs:368/:385` and `capture_language/clip_placement.rs:489`,
  owned by `bob-cli-tf`. Report known unchanged failures precisely. Because clippy stops
  tests, separately run the relevant request-context/theme/relation/drawer/prose guards
  if still blocked.
- Run `python3 -B scripts/dev/test_bench_capture.py` and `just docs-check` for the
  touched docs. The known literal-query test failure is tracked by `bob-cli-fo` and
  active `bob-cli-tk.1`; check whether its fix has landed. Warning-level develop word
  budgets are not errors.
- In bob-mac-capture follow AGENTS.md: `just portable-check`; best-effort scratch rsync
  build plus test typecheck on the Mac, never Bryan's checkout; then
  `Scripts/macos-ci-check` on the final source tree. Require its Lint, Build, Test,
  Bundle, signature, launch and install gates to pass before closeout. Use
  `/sase_monitor` for long commands. The snapshot gate tests uncommitted changes, so
  closeout does not depend on the final commit/push. Any later push still gets the
  repository-required exact-SHA CI watch.

## 4. Finish this epic's landing, then recheck the parent plan

The lander already triaged every proposal, recorded in a `FOLLOW-UP TRIAGE COMPLETE`
note on `bob-cli-t1.15`. Carry these outcomes into the close note:

1. `t1.15.1 #2` Areas failures: resolved by `e8c5aa74` / closed `bob-cli-t6.8.1`; no
   task.
2. `t1.15.2 #1` docs budgets: reference pages now below 6000; plugin-apis 7999 below
   8000; validation is warning-level. No new task.
3. `t1.15.3 #2` deferred owner-assisted signposts: ready small task `bob-cli-tq`. The
   approved repair plan permits bench-only acceptance; do not block this tale's landing
   on the separately scheduled owner session.
4. `t1.15.3 #3` and note #1: Mac numbers, including @ 147 ms, corroborated on
   `bob-cli-tg` for the same capture-complete profiling/transport investigation. Full
   payload proposal declined because no opt-in payload failure was measured.
5. `t1.15.3 #4`: independently reproduced; corroborated `bob-cli-fo` and recorded
   `DISCOVERED ISSUE` on `bob-cli-tk`. Non-t1 Clippy independently corroborated on
   `bob-cli-tf`.

Re-read the epic and all three children with `sase bead read ... -r ...`; confirm each
note is addressed and compare commits/source that landed since this audit. Resolve any
additional epic-caused work before closing. The existing children are closed, and the
parent link is plan bead `bob-cli-t1`.

Run `sase bead epic-symbols bob-cli-t1.15`. Resolve each entry by wiring, privatizing, a
justified non-test pragma, or deletion; only re-key to a still-open later bead that
truly needs it. There were no entries at the audit baseline. Then run
`sase bead close bob-cli-t1.15 --note "<verification of all phases, invalidation/probe fixes, benchmarks, integration, checks, and the five triage outcomes above>"`.
Never force a successful nested landing. If close is refused, finish the named
descendant or symbol work and retry normally. Run `just symvision` if available (there
is no recipe at the audit baseline). Through the opened plans repo, set `status: done`
in the linked epic plan `202612/capture_latency_land_repairs.md`.

Next inspect `bob-cli-t1` as a **plan** parent, not a phase: read its prior landing
notes, every descendant and every note (including nested `t1.11.1` and this repair
epic), and `plan:202612/capture_panel_latency.md`. Re-run descendant and linked-plan
readiness checks, review post-child drift, and verify the remaining work in its prior
land note is resolved. If complete, retire its `sase bead epic-symbols bob-cli-t1`
entries, close with `sase bead close bob-cli-t1 --note "<what was rechecked>"`, run
`just symvision` if available, and mark `202612/capture_panel_latency.md` done. Continue
through any directly parented plan ancestors under the same checks. If a parent is
incomplete or ambiguous, leave it open and add a note with the precise blocker; if
instead the parent is a phase, close only that verified phase normally and leave its
containing epic to its waiting land agent. Never use `--force` to advance a successful
landing.

Finish through `/sase_final`, committing every changed repository, including the plans
sidecar. This final closeout step is part of the tale's implementation, not deferred to
an absent lander or to the tale's own eventual commit.
