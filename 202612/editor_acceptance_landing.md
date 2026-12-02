---
tier: tale
title: Finish editor acceptance and close its epic
goal:
  Copy chips stay current after edits, real-Obsidian acceptance and deployed-build
  verification are complete, and bob-cli-s9.15.1.8.1 plus its parent phase close
  normally.
size: medium
proposed_by: bbugyi200.athena.bob-cli-s9.15.1.8.1.land
proposed_with: codex/gpt-6-astra
bead: bob-cli-s9.15.1.8.1
status: done
---

- **PARENT:**
  [202612/editor_acceptance_real_app.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/editor_acceptance_real_app.md)
- **BEAD:**
  [bob-cli-s9.15.1.8.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-s9/bob-cli-s9.15.1.8.1.md)
- **AGENTS:**
  - [bbugyi200.athena.bob-cli-s9.15.1.8.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.15.1.8.1.land.md)
- **COMMITS:**
  - [d226213](https://github.com/bobs-org/bob-plugins/commit/d22621323c9387b6e7aedb4a4545a327c2c113f9)
    — fix(editor-acceptance): guard chip reuse and strengthen viewport probe

# Finish the editor acceptance landing

Complete the remaining work of `bob-cli-s9.15.1.8.1`, then close that epic and its
parent phase `bob-cli-s9.15.1.8` in this tale. There is no later land agent for this
tale. This is one bounded renderer fix plus repairs and reruns of existing acceptance
tools; it does not need another phase graph. Long measurements use `/sase_monitor` and
may require continuation turns by the same coding workflow.

All implementation paths below are relative to the linked `bob-plugins` checkout. Open
it with `/sase_repo` and read its `AGENTS.md`. Read the original plan through
`sase artifact read plan:202612/editor_acceptance_real_app.md`, and the current epic and
parent phase through `sase bead read`. Do not depend on old temporary logs.

## Verified starting point

The landing review read all four child beads and every note, the approved plan, the
source and diffs of commits `429a33de`, `513c6941`, `78dcf65f`, and `c929ef4b`, and the
published probe and repeat evidence. At review, bob-cli was `07aef50c` and bob-plugins
was `4fc2d01b`; both matched fetched origin/master. The newer plugin commits `8655c7f0`
(Command Mode timer receiver repair) and `4fc2d01b` (vault-root navigation) do not
conflict with the editor changes. Preserve them. Recheck drift when starting and before
closing, especially new ledger/card providers.

The 18 focused tests in `test-obsidian-editor-viewport-e2e.cjs`,
`test-copy-chips-live-incremental-spans.cjs`, and `test-obsidian-perf-repeat.cjs` pass.
They do not prove the following gaps closed:

- `78dcf65f` added an unconditional successful `CopyChipLiveWidget.updateDOM` in
  `plugins/bob-chips/src/050-live-preview.js`. When a copy chip changes from
  `old payload` to `new payload`, its widgets compare unequal, but the new widget
  accepts the old DOM unchanged. A direct reproduction with the existing `FakeDocument`
  and `copyChipBuildLiveDecorations` retained `old payload` after `updateDOM` returned
  true. Listeners still close over the old widget too.
- `scripts/test-copy-chips-live-incremental-spans.cjs` is absent from the explicit
  `package.json` `test:unit` command.
- The new viewport runner aborted before its first comparison: it waits for DOM presence
  of `.bob-run-chip`, then requires that chip to be inside the physical screen. Its
  fixture puts the command chip below the copy chip. Copying this new harness to an
  older plugin tree and reproducing the abort proves neither a pre-existing product bug
  nor viewport correctness. Later scenarios never ran. Its initial family gate asserts
  only three classes, its sole main note is a bank month rather than a canonical daily
  note, and it does not install Dataview.
- Four surface runners never obtained a valid product verdict: card-foot, record-card,
  intention-card, and frontmatter-takeover. The attempted `BOB_BIN` pointed at a
  nonexistent `target/debug` location despite `CARGO_TARGET_DIR`.
- The matched baseline matrix completed, but the final matrix never started because the
  below-5 load gate timed out. Same-SHA repeats are useful noise evidence, not the
  required matched result. The approved fallback applies only to a baseline gesture that
  cannot run, not host contention.
- Deploy verification matched 10/12 plugins; ledger-tools and navigation had protected
  concurrent deploys. The isolated smoke passed, but deployed-build smoke did not. The
  acceptance summary also contains mistyped artifact IDs.

Existing valid evidence, to preserve with accurate labels:

- Focused probe at clean `c929ef4b`, 19/19 loaded plugins:
  `file:explicit:a3755abba9b7d6bd271aff99` (JSON),
  `file:explicit:1ca96b5baa8e0bcb64033f04` (Markdown).
- Same-SHA repeat run 1: `file:explicit:1ba9f40a06ded5ed93c8b51d`,
  `file:explicit:6fc38ee1deb5c825a7fe8830`; run 2:
  `file:explicit:c1af717a278236ca994501fd`, `file:explicit:f8206684464bbd386c4a08d5`;
  comparison: `file:explicit:dfe2df2246807b931e4d80e5`,
  `file:explicit:1e440106c322b903b35b9ef0`.
- CPU calibration: `file:explicit:06185f69398eb2e4dda44b77`. Legacy ceilings remain
  typing 13 ms / cursor-plus-scroll 4.5 ms; expanded ceilings remain 47 / 28 / 1.5 / 27
  ms. Do not raise them.
- Mac was reachable but roost was off, battery 44%, lid open; the documented best-effort
  attempt is complete. No Mac speedup was measured or claimed.

## Governing decisions

The landing planner read the decisions roster and each governing record. Preserve
`decisions:decision-rules-are-read-at-planning-time`,
`decisions:cabinets-absorb-catalogs-at-render-time`,
`decisions:task-reqs-are-met-with-their-task`, `decisions:drawers-keep-their-names`,
`decisions:theme-hue-is-config-pin-exempt-area-hash`,
`decisions:task-deps-are-depends-on-links`, and
`decisions:bob-cli-releases-ride-a-daily-train`.

This is parity work. Do not change task writers, dependency staging/bytes, cabinet
ownership, theme calculation, or user gestures. Dataview pills stay enabled with
`prettyRenderInlineFieldsInLivePreview = true`; no feature may be disabled to pass
acceptance. Preserve the s9.14 background lanes and s9.16 gesture writers. No memory,
CLI contract, version, or changelog changes are planned.

## 1. Repair copy-widget reuse and register its regression test

Fix `CopyChipLiveWidget.updateDOM` so changed text/label cannot reuse stale content or
stale gesture payloads. Returning false to let CodeMirror rebuild unequal content is
acceptable; retaining DOM requires updating both presentation and event state. Preserve
the live DOM span anchor and fail-closed exact-span guard for Alt+Click. Compare the
existing guarded command-chip `updateDOM` in `051-live-command-widget.js`; preserve its
mount retargeting and running feedback.

Add a meaningful content-change case using the existing fake DOM or real editor harness,
asserting the visible label and copied/edited payload after reuse or recreation. Keep
the edit-above-span regression. Correct the misleading test comment that assumes equal
widgets necessarily call `updateDOM`. Register the regression file in `test:unit`. Build
generated bundles from fragments, never by hand.

## 2. Make the viewport runner prove its advertised coverage

Repair `scripts/obsidian-editor-viewport-e2e.cjs` and its helper. Control the viewport
explicitly: scroll the target into view, wait for a visible postcondition in the active
editor root, and compare the same viewport/selection state after rebuild. Do not replace
the visible assertion with a mere DOM-presence assertion.

Make each required provider family observably present at the relevant step, rather than
checking only that its token occurs in the fixture text. Use canonical daily and bank
paths as necessary for daily Events/Pomodoros versus bank rows; keep a long note of at
least 2,000 lines and a cross-note dependency target. Install and verify Tasks and
Dataview where required; enable pills. Use deterministic fixture dates and the existing
time-effect seams. The Bob shim must return the necessary canonical fixture facts if a
family needs them; an empty successful subprocess must not quietly remove coverage.

Exercise and record all original scenarios: far scroll/back; heading/list folds; newline
insertion/deletion above the viewport; undo/redo; Source/Live Preview; multiple nonempty
selections entering/leaving tokens; file switch/back; plugin disable/re-enable;
metadata-only cross-note update; time-only refresh. For each, compare a canonical
visible decoration snapshot with a full rebuild and verify note bytes through the
adapter. Prove live editor chip and dependency actions as well as any Reading checks;
the existing copy action switches to Reading first. Preserve labels/order/data
comparisons without publishing private content.

Use focused tests for visibility and fixture validity. Run the repaired runner in real
Obsidian. A baseline renderer failure can remain separately tracked under the original
plan's rule, but must not abort every unrelated scenario or count as a successful
viewport proof. Isolate that assertion, compare current and baseline, and continue the
remaining required scenarios without silently dropping coverage. Repair new regressions
in scope and retain sanitized per-step evidence.

## 3. Finish valid surface verdicts and measured acceptance

Resolve an executable Bob binary from the actual Cargo target directory (for example
`cargo metadata --format-version 1 --no-deps`), validate it is an executable file, and
supply that exact `BOB_BIN` plus a short scratch `TMPDIR`. Keep Bob fixed across each
baseline/final comparison. Run card-foot, record-card, intention-card, and
frontmatter-takeover sequentially with their documented options. Rerun once on failure
and compare persistent failures against plugin baseline
`52934af1650fbb01060701047cf6e42ec8239ffd` in a detached worktree under an allowed
private location. Never rewind the shared checkout or deploy the baseline.

Rerun the copy/command chip real-app acceptance after step 1. Audit the original surface
table against the plan's look/author variants: the chip runners already include
companion look/author checks; execute any genuinely uncovered variant, rather than
treating a standalone offline helper test as real-app evidence. Do not rerun unrelated
passing suites without a changed surface or missing evidence.

Use the existing `run-obsidian-perf-repeat.cjs` matched mode for a full three-scenario
baseline/final pair (10 samples, 3 warmups, one frozen private input/date). First run a
focused all-enabled probe on the tested clean plugin tree. Coordinate an uncontended
host slot and use `/sase_monitor`; do not overlap another matrix, weaken the below-5
gate, or relabel a timeout as an unsupported baseline gesture. Read the monitor skill
before staging commands and let each staging command exit. Finish runtime changes before
the clean-source measurement turn via normal SASE host finalization; no manual commit
command is authorized by this tale.

Validate matching input/Bob/Obsidian/tool identities, loaded builds, cleanliness, sample
counts, metadata-index wait, CPU/Long Task fields, private-copy provenance, and
teardown. Publish all six sanitized baseline/final/comparison JSON/Markdown files with
`sase artifact create --bead bob-cli-s9.15.1.8.1`, after sentinel/privacy scans.
Disclose concurrent changes and actual ablation composition. A deterministic baseline
gesture incompatibility may use the original final-only fallback with the exact failure
disclosed; contention remains pending acceptance, never success.

## 4. Deploy, reconcile evidence, and verify

Integrate any newly landed source, preserving the existing timer/navigation fixes. Run
`bob plugins sync` without `-F`; if refused, follow `AGENTS.md` and
`docs/develop/deployment.md`, fetch landed protected builds, and wait through
`/sase_monitor` for genuinely active owners. Do not convert a protected deploy into a
completed hash check. Verify committed hashes for every editor-epic changed bundle, then
run `smoke:obsidian` with its deployed-vault verification option.

Reconcile `docs/develop/editor-performance.md` and `docs/develop/validation.md` with the
final coverage and published evidence. Preserve published URLs. Correct the claim that
the validation page's 8000-word warning is a hard error, and do not omit required
evidence links because of that warning. Use `/sase_memory_read` for docs rules before
editing. Run `npm ci` when the lockfile's dependencies are missing, then focused tests,
`npm run build`, `npm test`, `npm run validate`, `npm run docs:gen`, and
`npm run docs:check` with `BOB_CLI_DIR` pointing at the current host checkout. Run
`just check` for bob-cli file changes; never run `just check-full`. Use monitors for
long checks. Reproduce unrelated gate failures on the unchanged tree and record exact
ownership rather than claiming an all-green result.

Write a corrected acceptance note on `bob-cli-s9.15.1.8.1` and copy it to parent phase
`bob-cli-s9.15.1.8`. Include actual command results, source/build identities, per-step
viewport and per-runner outcomes, correct artifact refs, calibration, matched
numbers/disclosures, Mac limitation, deployment verification, and the follow-up
dispositions below. Do not copy mistyped refs from phase .4.

## Follow-ups already triaged by the lander

The lander completed `/sase_new_task` duplicate searches, last-week sweeps, and an
active-epic review before proposing this tale. Do not refile these proposals:

- Phase .1's missing initial chip: retained as this epic's new-harness repair.
- Phase .2 short TMPDIR: corroborated `bob-cli-np`; supplying valid BOB_BIN and
  obtaining missing verdicts remains this tale's work, not a separate product bug.
- Phase .2 bank invalid-fence and walk-learn: corroborated `bob-cli-m6` and
  `bob-cli-m7`; queue-card-live/reading: new `bob-cli-t7`.
- Shared off-clock/event LP OR11/OR12: new `bob-cli-t8`; event shared-pill looks,
  row-height, and unresolved progress-link diagnosis: new `bob-cli-t9`, related to
  existing Reading-view tracker `bob-cli-gi` without assuming the same root.
- Task-link cross-note/swap checks: `bob-cli-ta`; requirement file/drop gestures:
  `bob-cli-tb`; drawer expansion/bold promotion: `bob-cli-tc`.
- Snooze Reading tomatoes: corroborated `bob-cli-qs`; home-card baseline failures:
  corroborated `bob-cli-qr`.
- Title-block surface-embed-record retry: new flake `bob-cli-td`. Record-walk
  Promise-collected: no new flake or +1 because the note changes both tree and
  environment between failure and pass; an adjacent diagnostic note was added to
  `bob-cli-ov`, without asserting its null.openFile root cause applies.
- Phase .2 refused deployment and phase .4 deploy/smoke retry: retained here.
- Phase .3 matched-run retry (duplicate proposals in notes #2 and #4): retained here.
- Phase .3 docs proposals (#2/#3) and .4 summary: capture-syntax is now 5997/6000, so
  that historical error is resolved; validation is 9281/8000 with warning severity,
  already 8988 before this child epic, not a standalone CI defect. Current configuration
  (6044) and vault-format (6095) hard overages were routed to causally responsible
  active epic `bob-cli-t2`; JSON outputs (6105) received both a `bob-cli-s2`
  corroboration and a `bob-cli-t2` issue note. No duplicate umbrella budget task was
  filed. Correct the current docs gate's actual diagnostic list in the final summary,
  including mounted pages if they still fail.
- Stale `node_modules` was resolved with `npm ci` in the phases; it is not a new product
  failure. The ancestor's dependency preflight note remains that epic's responsibility,
  not evidence that this child may skip dependency installation.

## 5. Close this epic and only its parent phase

This is the tale's final step. It must run here, not be left for another land agent, and
must not wait for the SHA, push, or CI of this step's own final commit. Finish the final
evidence/doc edits, verification, and these closes in the same turn; `/sase_final`
commits that turn afterward.

1. Re-read `bob-cli-s9.15.1.8.1`, all descendants and their notes, its linked plan, and
   changes since this review. Confirm every obligation above is complete and every
   follow-up has its recorded outcome. If a new epic-caused issue remains, finish it
   before closing; do not treat a closed child status as proof.
2. Run `sase bead epic-symbols bob-cli-s9.15.1.8.1`. For every entry, wire up,
   privatize, add an appropriate non-test pragma, or delete the symbol according to
   Symvision policy; only re-key a whitelist line when a specific still-open later bead
   actually needs it. None existed at this landing review.
3. Close normally with
   `sase bead close bob-cli-s9.15.1.8.1 --note "<concrete source, integration, acceptance, deploy, and follow-up verification>"`.
   If rejected for remaining symbols or phases, finish that work and retry. Never use
   `--force` just to make it succeed or to advance a successful nested landing.
4. Run `just symvision` if the repository provides it (the reviewed bob-cli justfile has
   no recipe); record availability and the result. Open the plans sidecar with
   `/sase_repo`, use the audited linked-plan read, and set `status: done` in the
   frontmatter of `plan:202612/editor_acceptance_real_app.md` (relative plan path
   `202612/editor_acceptance_real_app.md`). Use the PLAN path returned in your own bead
   read, not any predecessor's checkout path.
5. Read `sase bead read bob-cli-s9.15.1.8.1 -r "Need the parent link"` and confirm
   parent `bob-cli-s9.15.1.8` is still the phase for editor acceptance. Re-read its
   scope and notes, verify this child plan completes the phase, retire any entries from
   `sase bead epic-symbols bob-cli-s9.15.1.8`, and close only that phase with
   `sase bead close bob-cli-s9.15.1.8 --note "<verified editor parity, measured budgets, published comparisons, deployed builds, and carried follow-ups>"`.
   Leave containing epic `bob-cli-s9.15.1` and its plan to its waiting land agent. If
   the phase is incomplete or ambiguous, add a concrete blocker note and report it; do
   not force it closed. Finish through `/sase_final`.
