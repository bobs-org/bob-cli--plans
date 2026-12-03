---
tier: epic
title: Finish editor acceptance in real Obsidian
goal: The bounded editor work of bob-cli-s9.15.1 is proven correct in real Obsidian,
  measured against a matched pre-epic baseline on one frozen input, published as sanitized
  artifacts, and deployed with verified builds, so phase bob-cli-s9.15.1.8 can close.
phases:
- id: viewport-probe
  title: Real-Obsidian viewport and selection probe
  size: medium
  depends_on: []
  description: 'viewport-probe: author and run a focused real-Obsidian runner that
    proves incremental editor decorations stay correct across scrolling, folds, edits
    above the viewport, undo/redo, Source mode, multiple selections, file switches,
    plugin reload, and metadata/time-only refresh.'
- id: surface-acceptance
  title: Run changed-surface real-Obsidian runners
  size: medium
  depends_on: []
  description: 'surface-acceptance: run the existing real-Obsidian mark, card, and
    chip runners for every renderer family bob-cli-s9.15.1 changed, triage each failure
    against the clean base, and fix in-scope regressions.'
- id: real-app-matrix
  title: Matched real-app gesture comparison and publication
  size: medium
  depends_on:
  - viewport-probe
  - surface-acceptance
  description: 'real-app-matrix: extend the repeat driver to a matched baseline-versus-final
    gesture comparison, run the focused probe and the matched three-scenario matrices
    under the monitor, publish sanitized reports, and attempt the Mac best-effort.'
- id: deploy-closeout
  title: Deploy, smoke, and reconcile acceptance evidence
  size: small
  depends_on:
  - real-app-matrix
  description: 'deploy-closeout: verify deployed builds, run the focused real-Obsidian
    smoke, reconcile validation and editor-performance docs with final coverage and
    results, rerun package gates, and write the acceptance summary.'
proposed_by: bbugyi200.athena.bob-cli-s9.15.1.8
proposed_with: claude/opus
parent_bead: bob-cli-s9.15.1.8
create_time: 2026-12-02 06:51:24
status: done
bead_id: bob-cli-s9.15.1.8.1
---

- **PROMPT:** [prompts/202612/editor_acceptance_real_app.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/editor_acceptance_real_app.md)
- **BEAD:** [bob-cli-s9.15.1.8.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-s9/bob-cli-s9.15.1.8.1.md)

# Plan: Finish editor acceptance in real Obsidian

## Scope and evidence

This child epic finishes phase `bob-cli-s9.15.1.8` (`editor-acceptance`) of
`plan:202612/plugin_editor_hot_path.md`. Seven agent turns worked that phase. Each ran
long real-app commands that ended its turn, and the last two stopped on the same
profiler blocker. The remainder does not fit one agent. All work happens in the linked
`bob-plugins` repository. Open it with `/sase_repo` and read its `AGENTS.md`. Paths
below are relative to that repository.

Already landed. Recheck it rather than redo it:

- `027874c0` expanded the editor CPU workload. It covers the migrated task, link,
  daily-context, structure, bank, and chip families by provider identity and output, and
  keeps the historical subset separately comparable.
- `b39442f3` calibrated the budgets from three athena runs. That set the legacy typing
  ceiling to 13 ms and cursor-plus-scroll to 4.5 ms. The expanded workload's ceilings
  are typing 47 ms, cursor-plus-scroll 28 ms, pure selection 1.5 ms, and viewport-only
  27 ms. The same commit lowered the changed bundle ceilings and updated
  `docs/develop/editor-performance.md` and `docs/develop/validation.md`. The calibration
  evidence, including the movement counters, is artifact
  `file:explicit:06185f69398eb2e4dda44b77`. Read it with `sase artifact read`.
- The profiler blocker is fixed by the turn that proposed this plan. Its harness-only
  commit is in `scripts/obsidian-perf.cjs`, `scripts/test-obsidian-perf.cjs`, and
  `docs/develop/validation.md`. On the first dependency-edit sample, the fresh scratch
  profile still had about 2,300 notes queued for indexing. Obsidian's
  `metadataCache.inProgressTaskCount` was 2316. Tasks reported `Warm` with about 4.9k
  tasks, but none came from `profiler-other.md`. The Depends-on pool (167 candidates)
  therefore lacked the synthetic target.

  Gestures now wait, untimed, for `metadataCache.isCacheClean()`. The report records
  that wait as `startup.metadataIndexWaitMs`. The dependency setup also waits until the
  Tasks cache holds the canonical target row. Selection failures print sanitized stage
  diagnostics, and the Markdown summary's table is contiguous. A focused all-enabled
  probe (`-r 1 -w 0`, fixture 2026-12-02) then passed, with a 98.9 s index wait and
  19/19 loaded plugins verified. That probe ran on a dirty harness-only tree, so it is
  orientation, not publishable evidence. `npm test`, `npm run validate`, and
  `npm run docs:check` passed on that tree.

The accepted pre-epic real-app baseline is the bob-cli-s9.13 clean-source matrix
`file:explicit:9a6ac033e191a03a2f5104b2`, with its repeat comparison
`file:explicit:b4247d85a1102092eee5f0f2`. That baseline predates the metadata-index wait
and the dependency-edit gesture, so it is not causally comparable. The matched
comparison below supplies the causal real-app evidence. The synthetic A/B in
`scripts/test-editor-update-cpu-performance.cjs` remains the deterministic per-editor
enforcement.

## Binding decisions and boundaries

- `decisions:decision-rules-are-read-at-planning-time`: the roster was read for this
  plan. Read any further governing record before an unexpected semantic change.
  Verification and measurement authorize no behavior change.
- `decisions:cabinets-absorb-catalogs-at-render-time`,
  `decisions:task-reqs-are-met-with-their-task`, `decisions:drawers-keep-their-names`,
  and `decisions:theme-hue-is-config-pin-exempt-area-hash` govern the surfaces under
  test. A fix that a runner prompts must preserve them exactly.
- `decisions:task-deps-are-depends-on-links`: the dependency-edit gesture measures the
  existing Depends-on writer. It must not change dependency staging or bytes.
- `decisions:bob-cli-releases-ride-a-daily-train`: no bob-cli version, changelog, or CLI
  contract change is planned.

The parent plan's inherited choices remain final. Dataview pills stay on
(`prettyRenderInlineFieldsInLivePreview = true`). No feature, plugin, mark, or pill may
be disabled to pass a check or a budget. The background lanes and gesture writers of
`bob-cli-s9.14` and `bob-cli-s9.16` stay intact. Do not raise the calibrated ceilings to
absorb a regression; fix the hotspot in scope or record it. This epic edits no memory.

Real-app runs follow `docs/develop/validation.md`. They need a private scratch vault,
real key gestures, a fixed `--fixture-date`, clean committed plugin source, and verified
loaded builds. Publish only sanitized JSON and Markdown through `sase artifact create`,
after the documented sentinel and privacy scans. Never put vault content, screenshots of
private notes, raw profiles, or private paths in the repository or in artifacts. Use
`/sase_monitor` for every command longer than a few minutes, with a budget sized to the
command. Real-Obsidian runs are CPU-heavy. Do not overlap them with another agent's
matrix run on athena. The matrix's load gate requires a 1-minute load average below 5.

## Phase viewport-probe

No existing runner covers incremental decorations across viewport and selection changes.
Several mark runners scroll (for example `scripts/obsidian-block-marks-e2e.cjs` and
`scripts/obsidian-snooze-marks-e2e.cjs`). None combines folds, edits above the viewport,
undo/redo, Source mode round trips, plugin reload, and metadata or time-only refresh.

Author `scripts/obsidian-editor-viewport-e2e.cjs`, plus a `-lib.cjs` for pure helpers.
Use the shared scratch lifecycle (`scripts/e2e-scratch.cjs`; see "Real Obsidian runner
scratch" in `docs/develop/validation.md`). Follow the conventions of the existing mark
runners for launching Obsidian, installing managed builds, and driving CDP. Use a
synthetic vault only. One long note of at least 2,000 lines must make several provider
families paint at once. Include priority, date, freshness, task tags and themes,
requirements, drawers, anatomy, Depends-On/BLOCKS/relation lines, task links, copy and
command chips, bank rows, and Events/Pomodoros rows. Add a second note whose task is a
cross-note dependency target.

Drive real key gestures where Obsidian offers them. Otherwise use public editor APIs,
for example to set multiple selections. Cover these cases:

- Scroll far out and back.
- Fold and unfold a heading and a list block.
- Insert and delete lines, including newlines, above the viewport.
- Undo and redo.
- Switch to Source mode and back to Live Preview.
- Multiple and nonempty selections that enter and leave tokens.
- Switch to another file and back.
- Disable and re-enable `bob-ledger-tools` and `bob-chips`.
- Make a metadata-only change by editing the cross-note target in the other note.
- Make a time-only refresh through the existing clock/day effect seams. Never wait for
  the wall clock.

After each step, capture a canonical snapshot of the visible decorations: classes,
`data-` attributes, widget labels, and order. Compare it with a reference snapshot taken
after a forced full rebuild of the same view, for example by reopening the note in a
fresh leaf. The comparison must show no lost, stale, or duplicate marks.

Click one chip and one dependency mark to prove that their actions still work. Read note
bytes through the vault adapter, and prove that rendering wrote nothing beyond the
step's intended edit. Keep reports sanitized. They contain counts, class names, and step
labels, never note text.

Register a `test:e2e:editor-viewport` package script. Add the helper unit test to the
explicit `test:unit` list. Document the runner in `docs/develop/validation.md`. Run it
under the monitor. Fix any regression it finds in the owning renderer, preserving that
renderer's semantics and the calibrated budgets. If a fix falls outside this epic,
record it as a `PROPOSED FOLLOW-UP:` on this phase. Run `npm run build`, `npm test`,
`npm run validate`, and `npm run docs:check`, then `bob plugins sync` per `AGENTS.md`.

## Phase surface-acceptance

Run the existing real-Obsidian runners for the renderer families that bob-cli-s9.15.1
changed. Run them on the current committed tree, with each runner's documented
invocation (`-h` or the matching `docs/develop/validation.md` section):

- **Marks:** block marks, frees marks, keep-moving marks, off-clock link chips, event
  link times, task-link marks, snooze marks, task requirements, task drawers, and task
  anatomy, plus their `-look` variants where present.
- **Chips:** copy chips, including author and look, and command chips, including keymap
  and look.
- **Cards and hosts:** cabinets, record card and record walk, title block, frontmatter
  takeover, bank UI, card foot, home cards, intention card, and section map.

Run each runner sequentially; never run two of them in parallel. For each failure, rerun
once to rule out a flake. If it still fails, reproduce it on the pre-epic tree
(`52934af1650fbb01060701047cf6e42ec8239ffd`) in a `git worktree` outside the shared
checkout. Never rewind the shared checkout.

- A failure that is new since that tree is in scope. Fix it in the owning renderer, with
  a focused regression test.
- A failure that reproduces identically on the base is pre-existing. Record it as a
  `PROPOSED FOLLOW-UP:` that cites any tracking bead.
- A flake is recorded as such.

Record a per-runner outcome table on this phase bead: runner, result, attempts, and the
disposition of any failure. After any plugin change, run the full package gates and
`bob plugins sync`.

## Phase real-app-matrix

`scripts/run-obsidian-perf-repeat.cjs` accepts `--compare-plugin-root` only with
`--background-only`. Extend it so a gesture matrix can also compare a baseline plugin
root with a final one. Freeze one private snapshot and one fixture date. Run the full
three-scenario matrix (10 runs, 3 warmups) once with the baseline `--plugin-root` and
once with the final checkout. Apply the existing below-5 load gate before each matrix.

The input, Bob, Obsidian, fixture-date, and profiler-tool identities must match. Plugin
source SHA and build hashes may differ and are reported. Write
`obsidian-perf-matrix-baseline`, `-final`, and `-comparison` `.json`/`.md`. The
comparison reports these fields per scenario and operation:

- first use;
- median and p95 with their deltas;
- Long Tasks;
- top attributed CPU buckets per plugin;
- the unknown fraction;
- `metadataIndexWaitMs`;
- the actual plugin-set difference.

It never infers a speedup from the ablation scenarios. Add unit coverage to
`scripts/test-obsidian-perf-repeat.cjs`, and document the mode beside the background
comparison in `docs/develop/validation.md`.

Use `52934af1650fbb01060701047cf6e42ec8239ffd` as the baseline. The parent plan
inspected that pre-epic tree. Check it out with `git worktree` outside the shared
checkout, and never deploy its builds. Disclose that baseline-versus-final also includes
the concurrent `bob-cli-s9.14`/`bob-cli-s9.16` work and unrelated features landed
between the two SHAs. Per-plugin CPU attribution narrows that, but per-editor causal
claims rest on the synthetic A/B. If a gesture cannot run on the baseline builds, record
the exact failure. Then run the existing final-only two-matrix repeat instead, and
disclose that no causal real-app comparison was possible.

The sequence:

1. Commit the driver change.
2. Run the focused all-enabled probe (`-s all-enabled -r 1 -w 0`) on the clean committed
   tree.
3. Run the matched comparison under `/sase_monitor`. A pair can take several hours, so
   size the budget accordingly.

Review the reports for these points:

- the verified loaded plugin IDs and builds;
- the clean-source indicator;
- the frozen fixture provenance;
- teardown.

Run the sentinel and privacy scans before publishing. Publish the sanitized reports with
`sase artifact create --bead` on this phase.

Read `tailnet.md` and attempt a best-effort Mac measurement of the editor CPU gate or
the focused probe. Record the outcome, but do not block completion on an offline Mac.
Note the artifact refs, comparison headline numbers, and disclosures on this phase bead.

## Phase deploy-closeout

The tree must be clean and current. Run `bob plugins sync`, without `-F`. If it refuses,
follow `docs/develop/deployment.md` and the rule in `AGENTS.md`. Verify that each
deployed bundle that bob-cli-s9.15.1 changed matches its committed build hash. Run the
focused real-Obsidian smoke (`npm run smoke:obsidian`; see its `-h`) against the
deployed builds.

Reconcile `docs/develop/editor-performance.md` and `docs/develop/validation.md` with the
final state:

- the inventory dispositions;
- the expanded and legacy coverage;
- the calibrated ceilings;
- the new viewport runner;
- the matched-comparison mode;
- where the published results live.

Run `npm run docs:gen` and `npm run docs:check`, then `npm run build`, `npm test`, and
`npm run validate`. Write one acceptance summary as a note on this phase bead. It lists
every check and its result, plus the CPU calibration, matrix, and Mac artifact refs, the
viewport-probe and surface-runner outcomes, the deploy verification, and every open
`PROPOSED FOLLOW-UP:` from this epic's phases.

## Checks and landing

Every coding phase runs its focused tests, `npm run build`, `npm test`,
`npm run validate`, and `npm run docs:check` for doc changes. It commits generated
bundles only through the SASE finalizer, never by hand-editing `main.js`, and runs
`bob plugins sync` after plugin changes. New test files go in the explicit package test
lists. Hand-edited fragments stay at or below 1000 lines.

Phase workers close only their own phase, after `sase bead epic-symbols <phase-id>`
reports nothing left over. They record discovered out-of-scope work as
`PROPOSED FOLLOW-UP:` notes on their own phase, never as new beads. A failure that
reproduces identically on the clean base does not keep a phase open.

This child epic's land agent checks every phase's evidence and runs
`sase bead epic-symbols bob-cli-s9.15.1.8`. It copies the deploy-closeout acceptance
summary and all artifact refs onto `bob-cli-s9.15.1.8` as a note, then closes
`bob-cli-s9.15.1.8` with a verification note. It never closes `bob-cli-s9.15.1`,
`bob-cli-s9.15`, or `bob-cli-s9`. Those belong to their own land agents.
