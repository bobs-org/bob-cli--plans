---
tier: epic
title: Real-Obsidian profiling and plugin performance budgets
goal: Measure real Obsidian gestures by plugin on an isolated vault copy, enforce
  bundle and editor CPU budgets, and publish the baseline needed to complete bob-cli-s9.13.
phases:
- id: profiler
  title: Private real-Obsidian gesture profiler
  size: medium
  depends_on: []
  description: 'profiler: build a private scratch-vault runner, verified gesture matrix,
    early instrumentation, and sanitized CPU attribution reports in bob-plugins.'
- id: budgets
  title: Plugin bundle and editor CPU budgets
  size: medium
  depends_on: []
  description: 'budgets: add checked-in bundle ceilings and a synthetic editor-update
    CPU gate that executes production registered extensions, with baseline evidence
    and npm test integration.'
- id: evidence
  title: Profile the vault and publish the baseline
  size: medium
  depends_on:
  - profiler
  - budgets
  description: 'evidence: run all three plugin configurations on athena, publish sanitized
    JSON and Markdown artifacts, document reproduction, and verify and deploy the
    combined tooling.'
proposed_by: bbugyi200.athena.bob-cli-s9.13
proposed_with: codex/gpt-6-astra
parent_bead: bob-cli-s9.13
create_time: 2026-11-30 10:34:19
status: done
bead_id: bob-cli-s9.13.1
---

- **PROMPT:** [prompts/202611/obsidian_performance_harness.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202611/obsidian_performance_harness.md)
- **PARENT:** [202611/bob_obsidian_mac_latency.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/bob_obsidian_mac_latency.md)
- **BEAD:** [bob-cli-s9.13.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-s9/bob-cli-s9.13.1.md)

# Real-Obsidian profiling and plugin performance budgets

Implement the remaining scope of **bob-cli-s9.13**, the `perf-harness` phase of
`plan:202611/bob_obsidian_mac_latency.md`. The deliverable is a reusable measurement
tool and enforced regression budgets, plus real baseline evidence for the parent epic's
startup, editor, gesture, and final acceptance phases.

## Scope and sizing

The phase has no prior implementation notes. At inspection, bob-cli was at `f9636505`
and the clean bob-plugins checkout was at `460476d8`. There is no general gesture CPU
profiler or per-plugin bundle ceiling gate. Existing targeted performance tests and
real-Obsidian runners have landed and must be reused.

Use a child epic because two separate harnesses need substantial work: safe execution of
the real application and meaningful offline execution of registered editor extensions.
Their implementation phases are independent; real-vault evidence follows both. Each
phase has a bounded implementation and test contract below. No production performance
optimization belongs here; those remain in bob-cli-s9.14–s9.16.

All source changes belong to **bob-plugins**, opened with `/sase_repo`. Never put a
checkout's absolute path in a command contract. Do not edit the live vault directly. The
only live-vault operations are read-only copying/verification and the required
`bob plugins sync` deployment. Read `obsidian.md` before accessing the vault. No memory
edits are authorized in this child epic. The parent's final `sync_interval = s60` and
`walk_marks_lazy = yes` decisions remain unchanged and belong to other phases.

Governing records:

- `decisions:decision-rules-are-read-at-planning-time`: the decisions roster and
  applicable records were read for this plan.
- `decisions:cabinets-absorb-catalogs-at-render-time`: instrumentation and synthetic
  fixtures must exercise existing rendering; do not rewrite catalog bytes or remove
  decoration work to satisfy a budget.
- `decisions:bob-cli-releases-ride-a-daily-train`: no Cargo version, CHANGELOG, CLI
  contract, or release changes. Plugin tooling deploys through its existing workflow.

## Existing implementation anchors

- `scripts/obsidian-startup-smoke.cjs` exports `CdpClient`, `freePort`, and
  `seedProfileVault`. It demonstrates owned-target selection, reload with early
  injection, enabling community plugins only in the scratch renderer, plugin readiness,
  timeout handling, and process cleanup. Reuse the exports; extract a small shared
  helper only where necessary, keeping the smoke runner's behavior and tests intact.
- `scripts/obsidian-startup-smoke-lib.cjs` provides timeout and vault identity checks.
  Other `scripts/obsidian-*-e2e.cjs` runners demonstrate CDP key dispatch and editor
  readiness. A self-test never counts as a real Obsidian run.
- `scripts/e2e-scratch.cjs` retains failed runs by default and honors
  `BOB_E2E_KEEP_SCRATCH`. That policy is unsuitable for a copy of private notes: this
  profiler must always remove its private input/profile directory, including on error.
  Do not change other runners' retention policy.
- `scripts/ledger-tools-harness.cjs` records editor registrations, but its CodeMirror
  stub omits `ViewPlugin`. Feature tests such as `test-ledger-tools-gcal-events.cjs`,
  `test-ledger-tools-task-link-marks.cjs`, and `test-ledger-tools-bank-marks.cjs`
  demonstrate `ViewPlugin.fromClass`, effects, fields, and decoration stubs.
- `scripts/cpu-work-perf-support.cjs` offers repeated CPU samples, host diagnostics, and
  thread/process CPU clocks. Its current budget helper uses the best sample; report
  median and p95 separately instead of calling that best sample a percentile.
- `package.json` has explicit `test:unit` and serial `test:perf` lists. `npm test`
  checks bundles and documentation before running both stages. Preserve that behavior.
- Athena has `xvfb-run`, executable `/snap/bin/obsidian`, and Node 20.19.2. Neither
  `undici` nor `ws` resolves in the inspected environment. Node 20's
  `--experimental-websocket` exposes the WebSocket required by `CdpClient`; Node 22+ can
  use its native WebSocket. Document and preflight both, without installing a new
  WebSocket dependency or changing system Node.

## Phase profiler

Add `scripts/obsidian-perf.cjs` with small support modules and offline tests. Keep
measurement policy, sanitization, aggregation, and orchestration separable. Provide
alphabetized help with short aliases for public options: executable, source vault,
report/output location, run count, warmups, and optional scenario selection. Defaults
run the full matrix. Allow the executable and Bob binary to be selected explicitly.
Reports use a versioned schema described below. Do not add this real-app command to
`npm test`.

### Private execution

1. Resolve the source vault explicitly and create a fresh runner-owned `0700` temporary
   root outside repositories. Copy regular Markdown files and the `.obsidian`
   configuration/plugin files needed for the enabled set. Exclude `.git`, `old_lib`,
   PDFs, unrelated attachments, application caches, and lock/socket files. Never
   hardlink source files or follow links back to live data; test symlink handling and
   path-containment checks. Preserve the private directory mode after copying.
2. Install current `plugins/*/{manifest.json,main.js,styles.css}` into the scratch
   vault. Keep the source enablement/configuration as the baseline, recording exactly
   which plugin IDs are installed and enabled in each scenario. Do not equate a `bob-`
   prefix with the managed set: `block-id-prompt` and `task-status-cycler` are managed
   too. Treat obsolete `bob-copy-chips` explicitly if still installed.
3. Give the child a separate HOME, XDG config/cache/state, Obsidian profile, Bob config,
   vault, and lock paths. Scrub inherited Bob path overrides and credentials, and
   rewrite scratch configuration paths that otherwise address live data. Use the real
   selected Bob binary for measured local operations with its vault fixed to scratch; do
   not substitute instantaneous fake scan responses. Prevent automatic network
   synchronization, external launches, and writes outside scratch. Record any necessary
   integration suppressions identically across scenarios, distinguishing this isolated
   measurement from an unrestricted desktop session. Do not copy Git remotes or auth
   state. Never execute copied workspace startup commands.
4. Launch an owned Obsidian Electron process on an independent Xvfb display with a
   loopback CDP port. Verify the renderer's real vault path before executing any
   gesture, and again after reload. Do not attach to an existing user session.
5. Bound startup, CDP calls, gestures, and total run duration. On success, exceptions,
   timeout, SIGINT, or SIGTERM, close CDP, stop and reap the owned app process tree, and
   delete private notes, config, and raw profiles. Ignore the generic e2e keep flag. A
   cleanup failure is an explicit failure with a private location diagnostic, not a
   successful measurement. A source-content fingerprint before/after detects accidental
   source modification; do not revert concurrent user edits.

### Scenarios and gestures

Use independent fresh copies of one input snapshot for three scenarios:

1. All enabled plugins with the current managed builds installed.
2. The same set minus `metadata-menu` and `bob-copy-chips`.
3. Third-party plugins only, excluding every managed or known retired Bob plugin.

If an excluded plugin was already absent, record that fact; do not revive a retired
plugin or imply its absence produced an improvement. Record actual loaded versions and
fail a scenario when an expected plugin failed to load.

Each scenario opens today's note, sends `]s` three times, closes one simple task with
Ctrl+Enter, types a fixed sentence, switches to another note, and saves. Use real CDP
key input and the public command paths; do not time direct internal helpers and label
them gesture latency. Assert focus, editor readiness, and each gesture's postcondition.
If required rows are absent, add minimal deterministic scratch-only probe rows and
report that augmentation without publishing private text. Reset mutation targets between
samples so every close measures equivalent work. Establish Vim normal/insert mode
explicitly. In the third-party-only scenario, Bob walk and close commands are
unavailable: mark them unsupported with a reason, never as zero latency; compare shared
open/type/switch/save operations across all three scenarios.

Capture first-use samples separately from steady-state repetitions. Default to three
warmups and at least ten measured repetitions per supported operation, with the
percentile definition and sample count in the output. Include a bounded fixed idle
window and instrumented startup timing so the background phase can reuse this tool.
Distinguish a renderer reload measurement from cold process launch time.

### Attribution and report contract

Install instrumentation before plugins load (early reload injection is an existing
precedent). Record whether each hook installed early and successfully. Collect:

- CDP CPU profiles spanning startup, idle, and each gesture window. Attribute self time
  from sampled leaf frames and `timeDeltas`, converted from microseconds to
  milliseconds, to normalized script URLs and plugin IDs. Do not charge every ancestor
  the same sample. Preserve explicit core, GC, idle, and unknown buckets.
- Long Tasks strictly over 50 ms, with count, total/max duration, and scenario/gesture
  windows. Use supported browser instrumentation and report unavailable instrumentation
  as incomplete evidence. A Long Task is not automatically attributable to a plugin;
  keep task durations separate from sampled self-time claims.
- Runtime listener registrations, observers, and ViewPlugins by plugin where ownership
  is known, with explicit unknown totals and hook coverage. Separate registrations from
  active instances and source-code counts. Preserve native method semantics;
  unregister/disconnect/destroy paths must not inflate active counts. Track early
  Obsidian event registrations, DOM listeners, observer construction/observe/disconnect,
  and editor extension registration/instantiation through the narrowest workable hooks.
  Expensive stack-based inventory hooks should use a separate census pass if they
  materially contaminate timing; label timing and census passes and their overhead.

Sanitized JSON schema v1 contains provenance (host/OS/Node/Obsidian/Bob versions, plugin
source SHA and build hashes, dirty-state indicator), fixture counts/fingerprint,
scenario enablement, supported/unsupported operations, instrumentation coverage,
first-use and steady-state samples with min/median/p95, CPU attribution, Long Tasks, and
registration/active-instance census. The Markdown summary is rendered from that JSON. It
contains no note names/text, account identifiers, absolute private paths, unsanitized
errors, script source, screenshots, or raw profiles. Normalize known plugin URLs to
`plugin:<id>`; unknown paths become anonymous categories. Raw profiles exist only under
the private scratch root and are deleted after aggregation.

Offline tests cover copy filtering and path isolation, process/error cleanup, scenario
membership, missing plugin and unsupported gesture handling, sanitization with sentinel
private strings, profile attribution/units with known sample vectors, percentile
calculation, hook lifecycle accounting, and missing instrumentation. Demonstrate one
real synthetic-vault smoke run before considering this phase complete; the full live
copy baseline belongs to `evidence`.

## Phase budgets

Add a reviewable JSON budget file and focused tests. This phase owns `package.json`
updates; integrate the profiler's offline test filenames when its changes land. Do not
rewrite or reorder the existing explicit test lists wholesale.

### Bundle ceilings

Inventory every manifest-backed `plugins/*/main.js` and set its integer byte ceiling to
`ceil(current_bytes * 1.05)`. Record the baseline SHA and actual bytes. At the inspected
SHA there were 12 managed bundles, totaling roughly 17.7 MB; the largest were
ledger-tools (8,335,327 bytes) and navigation (5,441,067 bytes). Recalculate from the
implementation tree because sibling phases may land meanwhile.

The gate uses file byte sizes, rejects missing/nonfinite/nonpositive budget entries,
missing bundles, unmanaged stale entries, and newly added plugins without a ceiling.
Diagnostics identify plugin, actual bytes, ceiling, and excess. Normal test/build runs
never regenerate or raise ceilings. Use temporary fake inventories to prove boundary,
oversized, new-plugin, and removed-plugin failures. Wire the check into `test:unit`; it
runs after generated bundle freshness checking.

### Synthetic editor CPU

Create a dedicated extension harness using the existing mocks as building blocks. Load
the production bundles and capture actual registered extension definitions and update
listeners, instantiate their classes on a consistent editor model, and dispatch
realistic update objects. Include ledger-tools' calendar events, Gmail hints, Pomodoro
themes, task requirements, bank marks, type marks, mail-link marks, and bob-chips' Live
Preview path—the known editor hotspots in the parent design. Additional registered
extensions can join this workload, but report coverage explicitly instead of calling a
selected subset the whole renderer. Verify registration methods are called and each
required extension actually receives updates; missing CodeMirror dependencies or an
empty registration set must fail rather than silently disabling the work.

Use a deterministic large synthetic daily note (about 2,000 lines), with realistic task
rows, ledger sections, links, events, chips, and prose, plus a fixed visible range.
Exercise insertion/deletion (`docChanged`) and pure cursor movement (`selectionSet`)
separately, including movement across a viewport boundary. Keep fixture construction,
module loading, and one-time setup outside steady-state timing. Capture first-use cost
separately. Verify expected nonempty decoration output and callbacks, and test that a
deliberately expensive update breaches the gate. Never copy real note contents into a
committed fixture or simplify the production path to obtain passing timings.

Measure batches of updates to reduce CPU clock granularity, divide by operation count,
and sample repeatedly through `cpu-work-perf-support.cjs`. Use the existing stable
best-of-batch CPU policy for enforcement, with at least seven measured samples and three
warmups; report min, median, and p95 as distinct diagnostics. Check in separate typing
and cursor budgets established from three baseline runs, with explicit headroom
(initially 25%, rounded upward to a documented precision). Record the actual clock,
coverage, fixture dimensions, samples, host, and SHA alongside the baseline evidence. If
repeatability demands a different headroom, justify it with samples instead of blindly
increasing a failing threshold. Add only the new CPU test to serial `test:perf`; keep
all existing budgets intact. Later optimization phases may lower these ceilings with
measured evidence.

## Phase evidence

Integrate both implementations. Add the profiler's offline tests to `test:unit` and a
convenient explicit profiling npm command, reconciling any package edits from budgets.
Update `docs/develop/validation.md` with exact commands, prerequisites, report meanings,
measurement limitations, scratch deletion behavior, and the policy for intentionally
lowering or changing budgets. Follow `docs.md` and `cli_rules.md` for documentation and
option help; use `BOB_CLI_DIR` set to the current authorized checkout for mounted docs
checks so the docs script does not silently clone another repository.

Run the full three-scenario profile on athena against the private live-vault copy and
repeat enough samples for first-use, median, and p95 evidence. Record actual scenario
differences, unsupported Bob gestures in the third-party control, CPU-heavy plugin URLs,
Long Tasks, startup/idle data, and census coverage. Compare repeated unchanged runs to
disclose measurement variation. This phase adds measurement, so do not claim a product
speedup: its before/after evidence is baseline versus repeat, the plugin ablation
matrix, and unchanged bundle sizes under newly enforced ceilings. Athena measurements
are not estimates of an 8 GB Mac's memory-pressure stalls.

Register only the sanitized JSON and Markdown reports with `sase artifact create`; read
`sase_artifacts.md` first and associate the reports with the phase and `bob-cli-s9.13`.
Run a sentinel/private-data check before publication. Append artifact references, exact
reproduction commands, source/build provenance, numeric summaries, and limitations to
the bead. These reports are the handoff to bob-cli-s9.14, s9.15, s9.16, and s9.18. Do
not publish the scratch vault, raw CPU profile, or private logs.

## Validation, deployment, and completion

For each implementation phase, run focused offline tests and the repository's
`npm run build`, `npm test`, and `npm run validate`. Run `npm run docs:gen` and
`BOB_CLI_DIR=<authorized-bob-cli-checkout> npm run docs:check` when docs change. Source
fragments, if any need edits for reusable test seams, stay within 1,000 lines;
regenerate `main.js` instead of hand-editing it. Keep product behavior unchanged.

After plugin-repository changes, deploy using
`bob plugins sync --repo <opened-repo> --no-pull` and the existing deployment smoke
workflow. Follow the overwrite guard's recovery procedure; never force over a sibling
agent's unlanded build. Use `/sase_monitor` before long checks or real profile runs,
preserving exact commands and the work remaining in the monitor continuation. Do not end
a provider turn with a running unmanaged subprocess.

Phase workers close only their own assigned child phase. Record discoveries as
`PROPOSED FOLLOW-UP:` notes; do not create task beads. A failure reproduced identically
on the clean base is recorded with evidence and any existing tracking ID, and does not
prevent phase completion under the parent instructions. Missing real profiling evidence
or an inoperative new budget is unfinished scope, not a clean-base exception.

The **child epic's land agent** owns integration and completion of the containing phase
`bob-cli-s9.13` after all child phases land and their evidence is verified. It must
re-read that bead, verify artifact references and the full acceptance evidence, run
`sase bead epic-symbols bob-cli-s9.13`, resolve or re-key any remaining entries to a
still-open appropriate bead, then close `bob-cli-s9.13` with the concrete validation and
profile summary. Do not close `bob-cli-s9` or any higher ancestor. Do not mark
`bob-cli-s9.13` complete merely because this child plan was proposed.
