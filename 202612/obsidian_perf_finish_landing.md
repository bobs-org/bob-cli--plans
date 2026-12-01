---
tier: tale
title: Finish the Obsidian profiler and land its epic
goal:
  Produce faithful plugin-attributed gesture baselines and effective CPU gates, then
  close bob-cli-s9.13.1 and parent phase bob-cli-s9.13.
size: medium
proposed_by: bbugyi200.athena.bob-cli-s9.13.1.land
proposed_with: codex/gpt-6-astra
bead: bob-cli-s9.13.1
status: done
---

- **PARENT:**
  [202611/obsidian_performance_harness.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/obsidian_performance_harness.md)
- **BEAD:**
  [bob-cli-s9.13.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-s9/bob-cli-s9.13.1.md)
- **AGENTS:**
  - [bbugyi200.athena.bob-cli-s9.13.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.13.1.land.md)
- **COMMITS:**
  - [b9f2168](https://github.com/bobs-org/bob-plugins/commit/b9f21686245a22bd97d2b6f33bbd6d2a883cb340)
    — feat(perf): repair Obsidian profiler and repeat harness

# Finish the Obsidian profiler and land its epic

Repair the measurement defects found while landing **bob-cli-s9.13.1**, then finish that
epic and its parent **phase bob-cli-s9.13**. This is remaining work for
`plan:202611/obsidian_performance_harness.md`, not a new performance feature. One coder
can finish the bounded tooling repairs, run the existing measurement matrix through SASE
monitors, and perform the closeout below. There is no separate land agent for this tale.

## Existing work and audit evidence

The three original phases are closed. Their current source is in **bob-plugins**, which
must be opened through `/sase_repo`; read its AGENTS.md before editing. Audited heads:
bob-cli `d3bb205c`, bob-plugins `bacf5d52`. Review any subsequent drift before
implementation and again before closeout. The nine epic commits are `34945683`,
`1669f4aa`, `96266bed`, `c63e4095`, `ca85e2e7`, `be7e1beb`, `0f49f066`, `fcc76fb8`, and
`6bb804fd`.

Keep the existing private-copy isolation, bundle ceilings, offline tests, and reporting
infrastructure. The current offline profiler/bundle tests pass 25/25; the CPU tests pass
2/2 on athena Node 20.19.2 (typing best 1.84 ms, cursor best 8.81 ms). Those tests miss
the acceptance defects below. The epic's first note also records repeated unchanged-tree
CPU failures on apollo under shared load.

Read the epic's landing-audit note and its children's notes with `sase bead read`. Read
existing artifacts using `sase artifact read`:

- `file:explicit:b48176ab5bf6f92d4134f793`: the only successful full JSON matrix.
- `file:explicit:1c3b94ef2ea57bb1b3d46e59`: its Markdown summary.
- `plan:202611/obsidian_performance_harness.md`: original acceptance contract.

These historical reports must remain immutable. They have no plugin CPU buckets,
different scenario fixture fingerprints across midnight, null Obsidian version, and
close-task medians around 40 seconds caused by fallback waits. The second unchanged run
failed, so repeatability evidence is missing. Do not use these numbers as a product
baseline or speedup claim; publish corrected replacements.

## Constraints and governing decisions

- `decisions:decision-rules-are-read-at-planning-time` governs the plan. The roster and
  applicable records were reviewed during landing.
- `decisions:cabinets-absorb-catalogs-at-render-time`: preserve rendered cabinets and
  stored catalogs. Fix probe focus and fixtures without disabling rendering.
- `decisions:ctrl-enter-leaves-pre`: a PRE close can legitimately advance to a different
  note. Observe the original target's completion rather than requiring that the active
  editor still contain it. Do not change product walk behavior.
- `decisions:bob-cli-releases-ride-a-daily-train`: no Cargo version, CHANGELOG, or
  release changes. No product performance optimization is part of this repair.
- Preserve the parent's final `sync_interval = s60` and `walk_marks_lazy = yes` choices.
  Parent phase note #2 requires Dataview pills enabled:
  `prettyRenderInlineFieldsInLivePreview = true`. Do not disable them to pass.
- No memory edits. Read `obsidian.md` before accessing the live vault, `docs.md` before
  documentation edits, and `cli_rules.md` before changing public options. Live-vault
  access is limited to read-only copying/verification and the required managed
  `bob plugins sync` deployment. Never publish private notes, raw profiles, script
  sources, account identifiers, or unsanitized diagnostics.

## 1. Preserve one reproducible input and truthful provenance

In `scripts/obsidian-perf-support.cjs`, installing managed builds currently deletes each
copied plugin directory, losing its rewritten `data.json`. An isolated probe using a
synthetic `bob-ledger-tools/data.json` confirms it disappears. Replace only build-owned
manifest/main/styles bytes while preserving safe copied settings. Retain credential
scrubbing, path rewriting, network isolation, source fingerprints, 0700 scratch roots,
no symlinks/hardlinks, and unconditional private cleanup.

`runProfile` currently copies the live vault again for every scenario, and
`ensureProbeContent` recomputes today's date each time. Freeze the input and probe
identity/date once for the entire comparison; derive independent scenario copies from
that snapshot. The repeated matrix must use the same input, effective day, Bob
executable, config, and managed build hashes. Ensure date-sensitive Bob/plugin
operations agree with the frozen fixture or reject an invalid comparison explicitly.
Record the common input fingerprint and augmentations. Test a clock crossing midnight
and ensure scenarios cannot silently switch from an existing large daily note to a newly
created empty one.

Fix `sourceDirty`: `git status --porcelain --no-optional-locks` exits 129 because the
last option is global, not a status option. Use a valid global option or
`GIT_OPTIONAL_LOCKS=0`, distinguish probe failure from actual dirtiness, and test
clean/dirty/error states. Record an actual Obsidian version, Bob executable hash,
tool/source identity, and build/config fingerprints sufficient to compare runs.
Working-tree evidence may truthfully record dirty source plus content hashes; completion
must not depend on this tale's eventual commit SHA or push.

Integrate `749e4eee` by reading the repository's authoritative `retired-plugins.json`
instead of maintaining a second hard-coded retirement list. Retain honest absent-plugin
reporting: the existing all-enabled and ablation scenarios both load 19 plugins because
metadata-menu and bob-copy-chips are absent. Never imply their removal caused an
improvement or reinstall retired plugins.

## 2. Measure the requested gestures and fail invalid samples

Repair `scripts/obsidian-perf.cjs` with small testable helpers. Direct workspace APIs
may prepare/reset an untimed fixture; the measured path must be the stated public
gesture. Preserve current cabinet/focus behavior and the -0/-- keys from the post-start
cabinet changes.

- `open_today` and `switch_note` currently time `leaf.openFile`. Time public
  quick-switcher input/selection and verify the exact target and focused editor. Keep
  setup opens outside those intervals and make first-use labels truthful.
- Walk currently retries Ctrl+Alt+J and then `nav.jumpToDueTask` inside the `]s`
  interval. Establish readiness and Vim mode before timing three real `]s` inputs. Wait
  for the settled expected landing, including cross-file movement and the product's
  gesture guard; mere cursor movement is not sufficient. No internal-helper success may
  masquerade as a successful `]s` measurement.
- Close currently waits twice for 20 seconds and finally calls `editor.setValue` to
  complete the checkbox. Remove successful fallback rewriting from the timed path.
  Prepare an eligible simple scratch target, send Ctrl+Enter, and observe that target's
  real completion even if the walk changes the active file. Reset equivalent state
  outside timing. Canceled checkboxes do not count as Done.
- Save currently switches away from the edited daily note before sending Ctrl+S and then
  accepts already-autosaved content. Keep the intended editor active, establish a fresh
  edit/save boundary, and verify persistence of that edit from the adapter rather than a
  cache that could already satisfy the assertion. Explicitly account for Obsidian
  autosave semantics in the reported operation.

Bound CDP input and settle checks, and reject a failed gesture/sample with sanitized
diagnostics. Do not inflate latency with intentional fallback deadlines. A retry may
restart a fully reset sample outside its measurement; it must record failed attempts and
must not select only faster valid samples. Add orchestration tests that fail when keys
do nothing, a fallback changes the checkbox, the wrong note is active, or a stale save
already satisfies the old postcondition. Prove the public routes in a real
synthetic-vault smoke before attempting private evidence.

Fix the smoke wrapper's failure lifecycle in `test-obsidian-perf-smoke.cjs`: spawn
errors, timeout, and signals must clear timers, stop/reap the owned process group within
a bound, and remove its root. Do not apply `unref` as a substitute for
ownership/cleanup. Add child-failure and timeout checks without launching the full live
matrix merely to test teardown.

## 3. Make attribution and timing evidence meaningful

The published JSON has **zero** `plugin:<id>` buckets across startup, idle, and all
gesture samples. `cpuProfileStop` only passes managed IDs to the URL matcher, excluding
third-party ownership, and URL-only attribution loses evaluated script identity. Capture
early CDP script identity/URL ownership (for example through `Debugger.scriptParsed` and
`scriptId`) and map known loaded managed and third-party scripts to plugin IDs using
verified evidence. Keep leaf-frame self-time accounting, microsecond conversion,
explicit core/GC/idle/unknown buckets, and sanitization. Do not guess unknown ownership.
Use a synthetic known-plugin CPU workload to prove nonzero attribution to the right
plugin, and preserve a documented unknown fraction.

`coldProcessLaunchMs` is calculated after renderer reload; stop its timer at the first
cold readiness milestone and measure reload separately. Stack census hooks currently run
during timed startup: separate the census pass from clean startup timing when it
materially affects cost, and report the pass/coverage clearly. Existing unsupported
editor-extension/ViewPlugin hooks may remain explicitly incomplete; do not replace
missing runtime evidence with static source counts.

Long Tasks currently receive the active window when their observer callback runs, not
when the task occurred. Record non-overlapping timestamped measurement windows, flush
pending entries, and classify by occurrence time with an explicit boundary policy. Give
repeated CPU/Long Task samples a phase and index (first-use, warmup, steady-state) so
consumers can align them with measured latency. Test delayed observer delivery, repeated
operation names, and startup-versus-reload clocks.

## 4. Repair the synthetic editor CPU workload, then calibrate

In `test-editor-update-cpu-performance.cjs`, ledger extension factories are called
directly instead of capturing production registration methods. `dispatchTyping` sets
`docChanged` without changing the document; selection ranges are always empty; cursor
samples alternate different instances rather than moving one editor; and listener
exceptions are swallowed. Current diagnostics show zero output for task requirements,
bank marks (including the bank note), type marks, mail links, Gmail hints, Pomodoro
themes, calendar events, and event-link times. The total-output assertion passes solely
because block marks and chips draw something.

Capture extensions through their actual production registration paths with the minimal
required mocks/configuration. Preserve the named hotspot coverage and use canonical
synthetic note syntax, including current MOVED grammar where relevant. Keep about 2,000
daily lines and a bank fixture. Exercise real insertion/deletion state transitions and
cursor moves with both in-viewport and boundary-crossing updates on persistent
instances. Keep fixture construction and initial setup outside steady-state measurement.
Assert useful output/callback behavior for each required hotspot and fail on missing
registration or an unexpected listener error. Correct first-use units: the current
single dispatch is divided by BATCH_OPS and incorrectly described as a cold batch.

Only after workload correctness, gather at least three unchanged baseline runs with >=3
warmups and >=7 measured CPU batches, recording samples, actual clock, Node/host/load,
fixture/build identity, and output coverage. Reproduce the epic's load sensitivity and
choose documented sampling/clock/headroom changes supported by unchanged-tree evidence.
Retain the existing best-of-batch enforcement policy unless measured evidence justifies
a clearly explained adjustment. Never load-skip the gate or blindly raise its threshold.
The deliberately expensive production update must still fail. Keep all unrelated
performance budgets and the twelve existing bundle ceilings unchanged; the current build
passes them.

## 5. Verify and publish two comparable matrices

Update `docs/develop/validation.md` to match the repaired commands, windows,
configuration, bounds, limitations, and budget policy. Keep real profiling outside
`npm test` and integrate new offline tests into the existing explicit test stages. The
public npm wrapper must also work on the documented Node 20 environment by providing the
WebSocket flag as needed; it currently launches plain node.

Run focused regressions, `npm run build`, `npm test`, `npm run validate`,
`npm run docs:gen`, and `BOB_CLI_DIR=<authorized-bob-cli-checkout> npm run docs:check`.
Use `just check` for file-change verification; never run `just check-full`. A
`just check` pass with a separate full-check failure is test infrastructure, not
additional epic scope. Use `/sase_monitor` before long checks and app runs;
continuations must preserve the full closeout obligations in step 6.

Run the real synthetic-vault smoke, then **two successful unchanged** full private
live-vault matrices on athena, each with three scenarios, three warmups, and at least
ten measured samples per supported operation. Use a checked-in reusable repeat driver or
equivalent durable command rather than relying on the vanished
`/tmp/obsidian-perf-s9.13.1.3-run.sh`. Recheck readiness/load before each matrix, with
bounded waiting; fix gesture races rather than merely raising deadlines. Use the same
frozen input/date and exact build/config identities for comparison. Do not mark failed
matrices as completed evidence or silently drop failed samples.

Publish sanitized JSON and Markdown plus a repeat comparison, with sentinel/private data
checks before `sase artifact create`. Link the artifacts to bob-cli-s9.13.1 and
bob-cli-s9.13. Report plugin CPU leaders/unknown fraction, actual ablation differences,
startup/idle, first-use/min/median/p95, Long Tasks, instrumentation coverage,
repeated-run variation, and any measured harness overhead. Record provenance and exact
portable reproduction commands on the epic. Do not claim a product speedup or
extrapolate athena results to Mac memory pressure.

Deploy via `bob plugins sync --repo <opened-bob-plugins> --no-pull` and the existing
deployment smoke workflow. Follow the documented overwrite recovery without `-F`.
Post-start day ribbon (`f488a4c8`), period charts (`bacf5d52`), cabinets, and MOVED
changes must remain represented by the current builds/configuration; do not revert them
to obtain a cheaper baseline. Recheck drift before final verification.

## 6. Finish this landing in the coder's final completion turn

The lander completed follow-up triage and recorded every outcome on bob-cli-s9.13.1:
public opens, close fallback, walk stalls, smoke linger, and the missing repeat are epic
work covered above; requested docs and deployment were delivered; the unrelated
idle-agenda URL proposal already has bob-cli-sc and source fix `ba7339f2` (evidence
added to that task, no new duplicate or misleading +1). Copy these outcomes into the
final close note, with repair evidence. Newly discovered unrelated work still requires
`/sase_new_task`; epic-caused defects remain here until resolved.

After all implementation, evidence, deployment, and checks succeed:

1. Re-read bob-cli-s9.13.1 and all three original children, their notes, and its linked
   plan. Verify every scope item and new note, descendant readiness, and post-audit
   drift. Existing closed phases need not be reopened just to attach this tale's
   repairs; do not falsely claim a still-incomplete scope is done.
2. Run `sase bead epic-symbols bob-cli-s9.13.1`. Resolve each entry by wiring it,
   privatizing it, adding a legitimate non-test pragma, or deleting it per policy.
   Re-key a Justfile entry only to a still-open later bead that needs it. The landing
   audit found none, but recheck. Never leave a stale exemption behind.
3. Close normally with
   `sase bead close bob-cli-s9.13.1 --note "<verified repairs, two comparable matrices and artifact refs, current checks/deployment, governing decisions, drift integration, and every follow-up outcome>"`.
   If exemptions reject closure, repair them and retry. If named descendants are
   incomplete, finish or reopen them; never force a successful nested landing. Use
   `--force --reason ... --resolution canceled|superseded` only for a deliberate genuine
   abandonment, never to bypass failed work or make close succeed.
4. Run `just symvision` if available and confirm its whitelist is clean. If the recipe
   is absent, record that fact rather than inventing a pass. It is absent in the audited
   bob-cli justfile. Open the plans repo via `/sase_repo`, use the PLAN path returned by
   the bead read, and set `status: done` in frontmatter of
   `202611/obsidian_performance_harness.md`.
5. Read `sase bead read bob-cli-s9.13.1 -r "Need the parent link"` and
   `sase bead read bob-cli-s9.13 -r "Verify child completed the parent phase"`. Confirm
   this remains a phase parent and that the repaired profiler, effective gates,
   evidence, and Dataview-pills requirement fulfill it. Run
   `sase bead epic-symbols bob-cli-s9.13`, retire any stale entries, then close **only
   that phase** with
   `sase bead close bob-cli-s9.13 --note "<specific child completion and verified profiling/budget evidence>"`.
   Leave the containing epic **bob-cli-s9** and its plan status to its already-waiting
   land agent. If the parent is incomplete or ambiguous, note its exact blocker and
   report it.
6. Finish through `/sase_final`, committing all changed repositories. These closes
   belong in the same turn as the final code and plan-status changes. Do not wait for
   this work's own future commit SHA, push, or CI result before closing.
