---
tier: tale
title: Finish burst acceptance with explicit readiness and the actual candidate
goal:
  Prove the complete-index window and actual-candidate gestures, then close
  bob-cli-s9.19.7.3.1 and its parent phase.
size: medium
proposed_by: bbugyi200.athena.bob-cli-s9.19.7.3.1.land
proposed_with: codex/gpt-6-astra
bead: bob-cli-s9.19.7.3.1
status: done
---

- **PARENT:**
  [202612/burst_index_tail_acceptance.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/burst_index_tail_acceptance.md)
- **BEAD:**
  [bob-cli-s9.19.7.3.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-s9/bob-cli-s9.19.7.3.1.md)
- **AGENTS:**
  - [bbugyi200.athena.bob-cli-s9.19.7.3.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.19.7.3.1.land.md)
- **COMMITS:**
  - [2c386ec](https://github.com/bobs-org/bob-plugins/commit/2c386ec21a5c93da6c3fe75723ee7b52e55bd622)
    — fix(bob-plugins): prove index readiness and render gap ghosts

# Finish burst acceptance with explicit readiness and the actual candidate

## Outcome and ownership

Finish the remaining work of epic **bob-cli-s9.19.7.3.1**, then perform its landing in
this tale. Its parent is phase **bob-cli-s9.19.7.3**; close only that phase after the
epic, leaving containing epic **bob-cli-s9.19.7** to its waiting land agent. There is no
subsequent land agent for this tale.

The burst implementation is already present and correct in the reviewed paths. The
remaining work is bounded: distinguish readiness states in the profiler, integrate the
known Gaps rendering repair that blocks the gesture check, collect valid matched
evidence, and close the beads. One coding agent can do this directly. Use
`/sase_monitor` for long verification and profiling commands, carrying explicit
continuation instructions through each monitor.

## Audited starting point

Read these through the indicated audited commands:

- `sase bead read bob-cli-s9.19.7.3.1 -r "Need landing findings and follow-up outcomes"`
  and every child, especially `.1.2` notes #25–26 and `.1.3` notes #3–6.
- `sase artifact read plan:202612/burst_index_tail_acceptance.md "Need the original acceptance contract"`.
- `sase bead read bob-cli-s9.19.7.3 -r "Need parent phase scope and prior landing evidence"`.
- `sase bead read bob-cli-s9.19.3.1 -r "Need prior closeout and preserved follow-up triage"`
  and `bob-cli-s9.19.3` for the earlier acceptance closes.
- `sase artifact read file:explicit:e10ac32996ad695afe27c8cd "Need the raw matched comparison"`.
- `sase artifact read file:explicit:3d0b50d996378e3558afcf0e "Need the previous acceptance claim"`.
- `sase artifact read file:explicit:5f87d4995359d549157b6179 "Need the probe limitation and ghost-row reproduction"`.

The land audit reviewed bob-plugins commits `deebb8f4`, `b1937aff`, `b0157f3d`, and
`1a0ef775`, plus intervening and later commits through `dcfbc0da`. Metadata-only events
again activate bursts; relation-index reads synchronously flush pending publication and
agree with a cold build. All 181 focused burst, relation-index, profiler, lane-trace,
repeat-runner, and Track Card tests passed. Later Schema Card, description, Stats Strip,
soft-ink, and reorder work leaves the burst coordinator, plugin lifecycle, and
relation-index lifecycle byte-identical to measured candidate `189250b9`. Review any
newer drift before starting measurements.

The old comparison's numerical targets pass: lane median 0; idle count 10 versus control
20; idle max 123 ms versus control p95 189 ms; ledger idle CPU 25,548.574 ms versus
74,885.511 ms (65.88% lower). These numbers remain useful diagnostic evidence, but the
following gaps prevent the final completion claim:

1. `scripts/obsidian-perf-instrumentation.cjs:indexMilestoneInstallScript` initializes
   `seen` from current readiness and returns only transition timestamps. Both an
   already-ready page and a never-ready page return three nulls. The lander reproduced
   this with the actual generated scripts in Node's VM. The raw comparison has null
   Dataview milestones in control samples 1/5 and candidate samples 1/4/5; the report
   incorrectly treats all nulls as ready before the window. Thus the required Dataview
   readiness plus ten-second settling interval is unproven in five samples. Tasks Warm
   is informational, not an extra acceptance target.
2. The actual candidate's gesture run crashed twice with CodeMirror's
   `Block decorations may not be specified via plugins`. Only a scratch probe with
   `block: true` removed from the Gaps ghost widget completed. That workaround was never
   integrated. The same illegal ViewPlugin decoration remains at `dcfbc0da`. This
   independently discovered defect is tracked as **bob-cli-uy** and must be repaired as
   the compatibility prerequisite for acceptance on real candidate bytes.
3. The watcher missed candidate sample 5's plugin counts. Source inspection shows
   `waitForPlugins` checks every expected plugin at startup and reload, so a missed
   watcher poll alone is not evidence of a bad sample. Persist the sanitized counts and
   readiness evidence in the runner's output so the next acceptance does not depend on
   racing a temporary file watcher.

## Binding decisions and invariants

- `idle_window = index_complete`: same requested window for both builds, metadata cache
  clean and Dataview ready when installed, followed by at least ten seconds inside that
  window. Start with the existing 300,000 ms cap; controls previously needed about
  170–191 seconds. Unknown readiness cannot certify a sample.
- `burst_bar = matched_control`: all four targets must pass in one matched 5+5. Bryan's
  decision on gate `9135cb8a` is final: count is **one-sided**, candidate idle Long Task
  median <= control median + 2. The other three targets are unchanged: lane-attributed
  idle median 0 including freshness memo slices, idle max median <= control p95, and
  ledger idle CPU median at least 30% below control. Report the whole-profile figures
  separately as before. Do not re-open the scoring decision.
- `decisions:ready-is-freshness-gated`, `decisions:task-status-is-derived`,
  `decisions:task-lanes-are-sticky`, `decisions:today-is-read-from-the-ledger`,
  `decisions:task-deps-are-depends-on-links`, and
  `decisions:projects-block-from-prj-line`: scheduling changes preserve derived facts,
  synchronous freshness, lane order, latest-work coalescing, maximum deferral,
  direct/bypass behavior, and disposal.
- `decisions:gap-notes-are-pin-keyed-annotations`,
  `decisions:gap-notes-follow-their-stretch`, and
  `decisions:gap-time-is-read-from-the-ledger`: Gaps decorations stay read-only;
  preserve ghost rows, pins, click behavior, and source bytes. Do not change ledger
  math, note following, or prompts to make profiling pass.
- `decisions:mac-capture-is-a-thin-client`,
  `decisions:bob-cli-releases-ride-a-daily-train`, and
  `decisions:decision-rules-are-read-at-planning-time`: no resident helper, no release
  changes, and consult governing records before changing their behavior.

## Implementation

1. Open **bob-plugins** with `/sase_repo` and read its `AGENTS.md`. Run `npm ci`.
   Re-read **bob-cli-uy** and adopt an already-landed fix if one exists. Otherwise fix
   `plugins/bob-ledger-tools/src/278e-plugin-gap-section-paint.js`: block ghost widgets
   must be supplied through a CodeMirror StateField/direct decoration provider,
   following the existing `240i-plugin-property-card-title-ownership.js` or
   `240wg-plugin-cabinet-absorb-editor.js` patterns. Keep viewport-sensitive inline
   painting in its existing view plugin where appropriate. Carry stats refresh, document
   changes, live minute updates, selection behavior, and disposal through the new
   ownership path. Do not merely delete ghosts or swallow the exception. Add a real
   CodeMirror/Obsidian regression that actually renders ghost rows, proves their
   placement and click behavior, and observes no RangeError. Mocked decoration factories
   alone cannot catch this. Rebuild generated bundles from fragments.

2. Extend the profiler's sanitized result with explicit readiness evidence, keeping the
   existing numeric-or-null `indexMilestones` fields compatible. Distinguish readiness
   established before the window, an in-window transition, not observed ready, and
   absent/unavailable signals. Handle the installation-to-window-start interval
   explicitly. Resolve plugin readiness against the running plugin APIs; a missing or
   throwing API must never mean ready. Metadata and installed Dataview need affirmative
   evidence for acceptance; Tasks Warm remains informational. Keep polling no more
   frequent than the existing 200 ms cadence and dispose hooks.

   Thread this through `obsidian-perf.cjs`, `obsidian-perf-support.cjs`, and
   `run-obsidian-perf-repeat.cjs`. Derive and report complete-index eligibility and the
   settling interval per sample. Generic short background profiles may still be
   collected as diagnostics; the acceptance scorer must reject unknown, late, or
   insufficiently settled samples. Preserve shared requested-window identity and report
   accurate pre/post/unknown labels, including metadata ready before start. Retain
   enabled/expected and loaded counts per sample in the sanitized aggregates, and
   require all 19 plugins for this frozen acceptance fixture. Never infer load success
   from a matching configuration fingerprint or nonzero CPU alone.

3. Test the distinction with the actual instrumentation scripts: ready before
   installation; ready between installation and window start; ready inside the window;
   never ready; plugin absent; API unavailable/throws; transition exactly at the end;
   and fewer than ten seconds of settling. Check comparison aggregation, sample identity
   refusal, and privacy. Keep ordinary gesture output compatible. Update
   `docs/develop/profiler.md` to explain the additive evidence and its interpretation,
   staying within the documentation word budget.

4. Run the plugin checks required by its instructions: focused tests, `npm test`,
   `npm run validate`, and `npm run docs:check`. Use `just check` for any primary
   bob-cli file changes; never run `just check-full`. Separate unrelated known failures
   from regressions introduced here and record their triage. Deploy with
   `bob plugins sync`, following deployment protection instructions without `-F`.

## Acceptance on one stable candidate

After the fixes, use one stable candidate working tree and its rebuilt bundles for both
background and gesture runs. Record its base commit, exact bundle hashes, and any
uncommitted diff hash; the final implementation need not be committed or pushed before
verification or bead closure. Freeze a private copy of the Bob executable and the vault
input. A concurrent install must not change the measured executable. Use athena, fixture
date `2026-12-03`, and the same Obsidian executable on both sides. If the old frozen
input is unavailable, create one fresh snapshot for the entire new run and report that
fact; do not mix samples from different snapshots.

Build a coordinator-off control from the exact candidate, changing only
`this.setupBurstRefreshCoordinator();` in `170-plugin-lifecycle.js` and rebuilding. Keep
both builds stable throughout. Follow the existing scratch-build procedure and remove
owned scratch builds afterward. Run through `/sase_monitor` with the existing load gate:

```text
run-obsidian-perf-repeat.cjs --background-only --lane-trace --idle-ms 300000
  --plugin-root <control> --compare-plugin-root <candidate>
  --vault <frozen-input> --bob-binary <frozen-bob> --executable <obsidian>
  --fixture-date 2026-12-03 --output-dir <fresh-output>
```

Require all ten samples to prove index completion plus settling, 19 enabled/loaded
plugins, shared input/tool/executable identities, and complete candidate traces with
zero dropped runs or coordinator replacements. Score all four targets from this one run.
Investigate and fix any coordinator-caused misses instead of weakening targets or
selectively dropping samples. Register sanitized comparison and sample reports with
`sase artifact create --bead bob-cli-s9.19.3` and also reference them on the current
epic. Preserve the old reports as diagnostic history, with a corrective note explaining
the former readiness ambiguity.

Run `obsidian-perf.cjs --scenario all-enabled --runs 1 --warmups 0` on those same
candidate bundles, with the frozen input/executables/date. Register the actual candidate
gesture report and compare walk and close_task against
`file:explicit:5f87d4995359d549157b6179`, parent phase note #1, and the original s9.18
baseline `file:explicit:9461c779fdc904873f2f2a4b`. Investigate walk Long Tasks above 30.
A probe-only success is insufficient. Reconcile the candidate with the deployed bundle
and any later master changes explicitly.

## Final step: complete this landing

Only after the corrected acceptance passes, perform these actions in this tale's final
coding turn. None may depend on this turn's future commit SHA, push, or CI.

1. Re-read every descendant and the linked plan of `bob-cli-s9.19.7.3.1`, plus newer
   notes and source drift. Complete any reopened acceptance phases, including
   `bob-cli-s9.19.7.3.1.3`, with corrective verification notes. Close **bob-cli-uy**
   normally once its rendering regression and actual-candidate gesture check pass.
   Memory task **bob-cli-uz** remains independently tracked.
2. Reconfirm earlier acceptance beads **bob-cli-s9.19.3.1** and **bob-cli-s9.19.3**
   against the new proof. Resolve their epic symbols before any needed normal re-close.
   Preserve every outcome in `bob-cli-s9.19.3.1` note #2 in the updated close note, and
   preserve the current epic's lander follow-up triage note. If already closed, append
   corrective evidence; if reopened, close normally. Through `/sase_repo`, open
   **plans** and ensure `202612/burst_long_task_remainder.md` and
   `202612/burst_acceptance_closeout.md` are `status: done` only after this evidence.
3. Run `sase bead epic-symbols bob-cli-s9.19.7.3.1`. Resolve every listed entry by
   wiring, privatizing, a permitted non-test pragma, or removal; re-key only when an
   identified still-open later bead needs it. Check descendants and linked-plan
   readiness again. Close with
   `sase bead close bob-cli-s9.19.7.3.1 --note "<source and drift audit, readiness proof, four targets, actual-candidate gestures, artifact refs, and all triage outcomes>"`.
   Then run `just symvision` if available (both reviewed repos currently lack it) and
   set `status: done` in **plans/202612/burst_index_tail_acceptance.md**.
4. Re-read `bob-cli-s9.19.7.3.1` to confirm the parent link. Its parent is phase
   **bob-cli-s9.19.7.3**. Verify this tale completes that phase, then close only it
   normally with
   `sase bead close bob-cli-s9.19.7.3 --note "<new matched report, complete-index window, actual-candidate gesture result, and verified earlier closes>"`.
   If the preceding epic close already auto-closed this phase, append that required note
   explicitly because re-closing is a no-op. Leave **bob-cli-s9.19.7** and higher epics
   to their waiting land agents. Never use `--force` to make a successful nested landing
   advance. If any phase or parent remains incomplete, record the concrete blocker
   instead of claiming completion.
5. Finish through `/sase_final` with every changed repository declared for commit.
