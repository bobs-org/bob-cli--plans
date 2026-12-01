---
tier: epic
title: Reduce plugin startup and background work
goal:
  Bob plugins share config reads and minute ticks, batch relation scans and burst
  refreshes, and preserve immediate edits and midnight catch-up with measured lower
  background cost.
phases:
  - id: background-baseline
    title: Measure startup and a full background minute
    size: medium
    depends_on: []
    description:
      "background-baseline: extend the isolated Obsidian profiler with a focused
      background mode and bounded idle duration; record a baseline before runtime
      changes."
  - id: shared-config
    title: Share config snapshots across the plugin bundles
    size: medium
    depends_on:
      - background-baseline
    description:
      "shared-config: replace all eighteen synchronous config.yml read sites and
      duplicated path resolvers with one tested snapshot loader, preserving caller
      defaults and errors."
  - id: relation-publish
    title: Publish the initial relation scan once
    size: medium
    depends_on:
      - shared-config
    description:
      "relation-publish: keep chunked relation reads but suppress scan-only intermediate
      rebuilds and notifications, preserving live edits, API flushes, and scan
      cancellation."
  - id: minute-ticker
    title: Consolidate minute timers and catch up on visibility
    size: medium
    depends_on:
      - relation-publish
    description:
      "minute-ticker: move ledger-tools minute callbacks to one lifecycle-owned ticker
      that sleeps while hidden and catches up exactly once on restoration, including
      across midnight."
  - id: command-chip
    title: Stop polling an inactive command chip
    size: small
    depends_on:
      - minute-ticker
    description:
      "command-chip: use command-run and sequence events to start and stop status-chip
      polling, preserving background-run progress and terminal settle feedback."
  - id: burst-refresh
    title: Coalesce refresh work during vault write bursts
    size: medium
    depends_on:
      - command-chip
    description:
      "burst-refresh: add a bounded per-vault burst coordinator for expensive ledger
      refresh lanes, keeping invalidation immediate and isolated edits and explicit
      gestures responsive."
  - id: background-acceptance
    title: Verify and measure the complete background-work change
    size: medium
    depends_on:
      - burst-refresh
    description:
      "background-acceptance: compare matched baseline and final profiles, enforce
      operation budgets, run package and real-Obsidian gates, deploy, and prepare
      evidence for the child epic land agent."
proposed_by: bbugyi200.athena.bob-cli-s9.14
proposed_with: codex/gpt-6-astra
parent_bead: bob-cli-s9.14
create_time: 2026-12-01 16:48:37
status: wip
---

- **PROMPT:**
  [prompts/202612/plugin_background.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/plugin_background.md)
- **PARENT:**
  [202611/bob_obsidian_mac_latency.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/bob_obsidian_mac_latency.md)

# Plugin startup and background work

This child epic implements the entire `plugin-background` phase of
`plan:202611/bob_obsidian_mac_latency.md`, assigned bead `bob-cli-s9.14`. The child
epic's land agent closes that assigned phase after verifying all children. No child
phase worker may close an ancestor; nobody in this child epic closes `bob-cli-s9`.
Record discovered work as `PROPOSED FOLLOW-UP:` notes on the assigned phase, never by
creating task beads.

## Evidence and scope

The phase had only the midnight catch-up guard in its notes, with no earlier
implementation or unfinished-work checkpoint. At planning time bob-plugins was clean at
`52934af1650fbb01060701047cf6e42ec8239ffd`. Inspection found the original per-chunk
relation publishes, all eighteen config read sites, the command chip's unconditional 250
ms interval, and the separate minute timers still present. Dependencies `bob-cli-s9.2`
and `bob-cli-s9.13` are closed; preserve the Gmail receipt gate and Find-panel observer
changes they delivered.

Audited evidence:

- Parent design: `plan:202611/bob_obsidian_mac_latency.md`, especially
  `plugin-background` and the rules for every phase.
- Profiling baseline: `file:explicit:1823c1552158e1ea8cc7ed9a`, matrix 1 at clean plugin
  source `4518975a97c61428de5cd1e3dc14013b435df167`, and repeat comparison
  `file:explicit:53915efb9f2df6b038cbd37b`.
- In that all-enabled sample, cold workspace readiness took 5,289 ms; ledger-tools
  accounted for 915.781 ms of cold-start CPU self time and 267.570 ms in the nominal
  1,000 ms idle window. The separately instrumented reload took 64,754 ms and is not
  cold-start timing. CPU sampling windows can overrun under load; use actual recorded
  durations for comparisons. Editor-extension and ViewPlugin census hooks were
  incomplete; do not treat their zero counts as evidence.
- Repeat gesture medians varied substantially (all-enabled walk 752.5 versus 2,415.55
  ms). These are attribution evidence, not a stable acceptance threshold.
- Note #1 on `bob-cli-s9.14` requires exactly one immediate catch-up tick after
  visibility/focus restoration, with Today, snooze, freshness, and midnight
  `bob periods ensure` covered by a hide-before/show-after-midnight test. The note's
  follow-up research ref was unavailable during planning; the guard itself is explicit
  and binding.

Work is in the configured `bob-plugins` repository, opened through `/sase_repo`. Use its
printed path and read its `AGENTS.md`. Edit source fragments and manifests, then
regenerate `main.js`; keep hand-edited fragments at or below 1,000 lines. The sequential
dependencies deliberately avoid competing migrations of the ledger lifecycle, fragment
manifest, and test registration. Each phase is direct coding work sized to one
implementation agent.

The final parent decisions remain `sync_interval = s60` and `walk_marks_lazy = yes`.
They do not authorize memory edits in this plugin phase. Do not change memory, Mac
Capture, vault-sync cadence, task semantics, Dataview pills, or editor viewport
algorithms here. The sibling phases `bob-cli-s9.15` and `.16` own editor and gesture
optimizations; integrate their landed changes without absorbing their scope.

## Governing decisions

Read these records through `/sase_memory_read` before changing their governed paths:

- `decisions:today-is-read-from-the-ledger`: Today remains a read-time judgment of the
  current daily ledger; a timer or burst gate must not freeze yesterday's state.
- `decisions:task-lanes-are-sticky` and the surviving Blocked rule in
  `decisions:task-status-is-derived`: scheduling and caching do not change authored
  lanes, reconcile rules, or gesture writes.
- `decisions:cabinets-absorb-catalogs-at-render-time`: preserve stored catalogs and
  rendered content; deferring a refresh never hides a catalog without a working card.
- `decisions:unblocked-tasks-are-offered`: config migration preserves successor policy
  and explicit selection; fallback behavior must not auto-link successors.

No public Bob CLI/JSON contract or plugin API version changes are intended. If a
profiling option is added, follow `cli_rules.md`: alphabetical help with short aliases.
Read `docs.md` before updating the plugin-owned developer documentation.

## Phase background-baseline

Reuse `scripts/obsidian-perf.cjs`, its support/instrumentation modules, and the private
snapshot and subprocess lifecycle from phase `.13`. Add only the measurement seams
needed here:

1. `-g/--background-only` measures cold startup, the separately labelled census reload,
   and idle, then exits without gesture preparation or execution.
2. `-i/--idle-ms` accepts a finite bounded positive duration (up to 120,000 ms); its
   default stays 1,000 ms for existing runs. Reports include requested and actual window
   durations. Use 70,000 ms for this epic so a full minute is sampled.
3. Focused mode explicitly reports that gestures were not requested; it must not
   masquerade as a completed three-scenario gesture matrix. Keep existing CLI and report
   consumers working and preserve the normal full-profile path.

Extend the existing offline profiler tests for argument validation, focused-mode control
flow, report rendering, privacy, and timeout/cleanup. Update
`docs/develop/validation.md`. Do not repair unrelated census hooks as part of this
phase; report their existing incomplete status.

Before runtime edits, capture five independent all-enabled focused runs on athena using
the same frozen input snapshot, fixture date, Bob binary, plugin builds, and tool
revision. Reuse the existing snapshot helpers and repeat-run provenance checks; add a
small repeat driver if needed instead of duplicating the isolation layer. Record
source/build hashes and input identity in a sanitized aggregate. Report sample count,
median, nearest-rank p95, and each raw numeric sample for startup and idle self time
(including CPU ms per actual idle second), plus Long Task count/duration. With five
startup samples, p95 is the maximum and must be labelled as such.

Use the existing load gate (three samples of load average below 5, one minute apart) and
`/sase_monitor` for the profiling command and waits. Keep any private snapshot only for
the lifetime of its monitored run; do not publish vault bytes or leave a private vault
waiting between agents. Final acceptance can reconstruct baseline builds from this
recorded revision and run baseline/final against one newly frozen input. Publish
sanitized JSON and Markdown with `sase artifact create`, and note their refs on the
phase and `bob-cli-s9.14`.

## Phase shared-config

Create a small identical loader fragment in the three consuming bundles, following the
repository's twin-fragment parity-test precedent. Do not introduce a runtime require of
a sibling plugin file or require ledger-tools to be enabled first. Use a versioned
renderer-local registry (for example `globalThis[Symbol.for(...)]`) so the copies share
one cache in the actual Obsidian renderer. Keep injected test filesystem/parser
identities isolated; use weak identity keys and retain only the current snapshot per
path, with bounded path retention.

The loader provides a path resolver and a snapshot containing raw bytes, optional parsed
YAML, a fingerprint, and typed missing/read/parse outcomes. Retain per-caller
validation, notices, defaults, and raw-text parsers. In particular the cycler's existing
scalar parsing must not silently become a different YAML contract.

- Path precedence stays explicit `configPath`, nonblank `XDG_CONFIG_HOME`,
  `os.homedir()`, `HOME`, then the existing `~` fallback; preserve whitespace, joining,
  and guarded cabinet fallback behavior in regression vectors.
- Stat on access and reuse reads/parses when the fingerprint is unchanged. Include mtime
  and size, plus ctime/inode when available to catch atomic replacement and same-size
  rewrites. Never make unknown stats a permanently cacheable fingerprint. Verify the
  fingerprint again after a read; discard an unstable snapshot and use a bounded
  retry/uncached failure path rather than caching bytes under a wrong key.
- Cache missing state but re-stat so creation recovers. An unreadable/transient read or
  stat failure must retry on later access. Preserve each caller's behavior for malformed
  YAML and recovery. Hosts without Node/stat retain guarded uncached behavior. Do not
  serve a last-good config where the caller used defaults/errors.
- Expose a reset seam for existing tests and explicit plugin config writers. Avoid
  sharing mutable parsed objects that a consumer can modify for other callers.

Route the full inventory through this service:

| Bundle        | Source fragments and readers                                                                                                                                                                                       |
| ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| ledger-tools  | `090-freshness-config`, `171-relation-index-lifecycle`, `236-plugin-stats-data` (`statsReadConfigValue`), `240wn-plugin-cabinet-defaults`, `265-plugin-priority-marks`, both readers in `320-plan-lane-and-config` |
| navigation    | four readers in `020-config-load-and-tasks`, `021-relations-cancel-labels`, `022-relations-close-labels`, `063-mail-close-guard-api`, `102-copy-card-config`                                                       |
| status cycler | two readers in `087-successor-place`, `089e-successor-relation-policy`                                                                                                                                             |

Keep existing exported helper names as adapters; retire their independent file-read
caches where they would defeat shared invalidation. Existing projection memoization may
remain keyed to the shared fingerprint. Audit all source `readFileSync` sites again so
the inventory is complete; unrelated run records are not config readers.

Test across real bundle helpers: one read per unchanged filesystem/path fingerprint, one
YAML parse per parser identity, caller-specific missing/invalid defaults, changed path,
creation/deletion, replacement, a change during read, permissions recovery, mobile/Node
absence, distinct injected filesystems, plugin load order/unload/reload, and the stats
reader. Test all four old resolver adapters against one table. Add a source audit/parity
check to prevent new direct config reads bypassing the loader. Keep counters in tests or
profiling instrumentation, not permanent production logging.

## Phase relation-publish

In `171-relation-index-lifecycle.js`, retain the 24-file asynchronous read chunks,
prefilter, per-path versions, scan token, layout-ready registration, and teardown.
Change scan-only scheduling so there is at most one initial not-ready notification and
one completed-scan publication, independent of chunk count. Chunks accumulate facts
without requesting a full index rebuild. The completed snapshot includes the current
active-editor overlay. Target-resolution reads may require subsequent publication;
account for these separately from initial chunk publications.

Keep event-driven updates and public `api.relationIndex` synchronous read-flush
semantics. A live edit, rename, or delete during scanning must win over its older scan
read. Readiness remains false until the current scan has finished. Listener notification
publishes forward/reverse/mention structures atomically; labels and
`282-plugin-relation-render.js` consumers see a consistent generation. Frequent
`api.ready()` polling must not resurrect a rebuild per chunk.

Extend `scripts/test-ledger-tools-relation-index.cjs` with a many-chunk fixture, publish
and listener counters, ready polling, target reads, overlay edits during scan,
rename/delete races, rescan cancellation, empty/unreadable notes, and unload before an
awaited chunk finishes. Assert final outgoing/incoming/mention results match existing
vectors. Add the count invariant to the normal package gate and record before/after
cold-scan and warm-update CPU/time distributions using synthetic fixtures or the
existing measurement helper with private scratch cleanup.

## Phase minute-ticker

Add a ledger-tools lifecycle service with named subscriptions and unsubscribe handles, a
testable clock/timer host, and one underlying minute timer per loaded plugin. Initialize
it before feature setup and dispose it after subscriptions are removed. Callback
failures are isolated. Pass one current time to all callbacks in a tick so they agree
across a minute/day boundary.

Replace the independent 60-second registrations in these fragments, retaining their
existing conditions and callbacks:

- `170-plugin-lifecycle`: Today, snooze, freshness, caps/badges and rollover work.
- `238-plugin-stats-block`, `239-plugin-day-strip-plan-host`,
  `239-plugin-day-ribbon-tick`, `241-plugin-reading-board-data`.
- Notebook `241a`, projects `241ab`, areas `241ag`, albums `241m`, and bank `241j`
  data-service rollover timers; bank badge `241na` and bank marks `241p` checks.
- `249d-plugin-home-card-host`, `271b-plugin-frees-marks`,
  `271g-plugin-keep-moving-marks`, `291-plugin-gcal-events`, `292b-plugin-period-notes`,
  `294-keep-inbox-indicator`.

Re-run the interval inventory to catch renamed fragments and document any remaining
timer's purpose. Modal-only timers and conditional five-second Tasks fallback remain
conditional. Ribbon callbacks must keep their visible/live-record predicate; unsubscribe
when unneeded and resubscribe on paint/show without making a hidden record poll.
Preserve once-per-day period ensure and existing retry behavior.

Hidden documents own no minute timer. Restoration from hidden/suspended state runs one
immediate catch-up and schedules the next minute. Coalesce visibilitychange and focus
for the same restoration, including the regular timer firing at that instant. Repeated
focus while already current is not another catch-up. Reconcile the existing Today/snooze
focus handlers with this service to avoid duplicates. Retain clocks and visibility seams
for headless hosts and clean up all events on unload; reload must not accumulate
handlers.

Use fake timers and lifecycle harnesses, not real-minute unit waits. Prove one
underlying timer, no hidden wakeups, one restoration tick, subscriber removal, callback
failure isolation, unload/reload, and subscriber eligibility changes. The mandatory
regression hides before midnight and shows after it with pending snooze/freshness
changes: Today and snooze are revalidated, freshness rolls over, and exactly one new-day
`periodNotesRunOncePerDay` ensure is requested despite both focus and visibility events.
Also cover hidden-within-day snooze expiry.

## Phase command-chip

`bob-command-mode/src/090-plugin.js` currently starts the 250 ms status-chip timer
unconditionally. Wire run-state and sequence-state transitions through existing
runner/workspace events to update the chip immediately and arm polling only while there
is visible active progress or terminal feedback to maintain. Opening a sheet is not
required: background commands must still show their status-bar chip. Use a one-shot
expiry for terminal settle feedback and clear all handles once idle. Retain necessary
output-tail polling while runs or output views are active.

Cover first run, adopted unfinished writers, progress, overlapping runs, sequence
transitions, terminal settle expiry, no sheet open, and unload/reload in command mode
harness tests. An inactive plugin must produce zero status-chip timer wakeups over
simulated minutes. Preserve writer detachment on unload and existing runner
timeouts/cancellation. Do not cancel a process to save UI work.

## Phase burst-refresh

Add one lifecycle-owned burst coordinator to ledger-tools. It observes vault
create/modify/delete/rename and corresponding metadata activity after layout-ready.
Count distinct Markdown paths rather than duplicate vault/metadata notifications for one
save. Initial policy: a second distinct path within 100 ms enters burst mode, 150 ms of
quiet releases it, and a 2-second maximum deferral forces progress under a sustained
stream. Make the constants injectable for deterministic tests.

The first event and an isolated user edit follow the existing refresh path with no
additional debounce. During a burst, preserve cheap per-file invalidation, version
increments, deleted identities, and dirty-path accumulation immediately. Queue expensive
work by lane key and execute each pending lane once on quiet release, using current
facts. Preserve deleted/renamed old paths as well as new paths. At the maximum deferral
flush current work once and continue tracking newer work.

Integrate the measured high-fanout refresh lanes, starting with:

- relation publication/listener paints (scan chunk batching stays intact);
- `schedulePlanBlockRerender`, `scheduleLiveWidgetRefresh`, and
  `scheduleDashboardCollectionsRefresh`;
- `scheduleStatsRevalidateForFile` and the day-strip report/paint schedulers;
- freshness/dependency/review decoration scheduling reached from the central
  metadata/Tasks-cache handlers.

Audit each integrated lane's existing timeout and in-flight promise logic; gating must
also intercept a previously scheduled callback when it wakes during a burst. Keep
per-file parser correctness and direct user actions outside the gate. Public read APIs
must flush necessary dirty facts or use the fresh path, and explicit refresh, gesture
completion, and visibility catch-up may bypass queued passive work. Such a bypass
consumes its pending lane so quiet release does not duplicate it. Never hold a vault
lock or defer a writer/gesture transaction.

If an async refresh is already running, new invalidation requests at most one follow-up.
An older result cannot clear newer dirty state or overwrite a newer result. Unload
cancels timers and queued callbacks without painting after teardown. The service need
not infer whether the producer is sync, tick, or another writer.

Test same-path duplicate events, isolated edits, bursts across event-loop turns,
multiple distinct paths, rename/delete during burst, two successive bursts, continuous
events hitting the cap, in-flight async refresh, direct API/gesture bypass, visibility
catch-up during a burst, and unload. Assert both final model equality and exact per-lane
call counts. Preserve `.2`'s Gmail snapshot gate.

## Phase background-acceptance

Re-run the focused profile on athena with matching tool, Bob executable, effective date,
configuration (Dataview pills enabled), frozen input, and load conditions. For a causal
comparison, reconstruct the pre-runtime-change plugin builds from the baseline phase's
recorded revision using this already-opened repo's history, and compare those builds
with final builds in isolated scratch runs against one snapshot. Do not rewind a shared
checkout, deploy baseline builds, or read another agent's workspace. Reuse the baseline
repeat driver; record five independent runs per build and enough provenance to
distinguish unrelated changes from this epic.

Publish before/after median/p95 startup and idle CPU, Long Tasks, relevant plugin self
time, relation publication counts, config read/parse counts, and timer/lane counts. Keep
cold start, census reload, and steady idle separate. The historical `.13` artifacts are
additional context, not substitutes for matched measurements. Report noisy or unchanged
metrics honestly; do not weaken a correctness gate to claim a speedup. Material
remaining hotspots become `PROPOSED FOLLOW-UP:` notes.

Enforce deterministic budgets in `npm test`: cold scan publications independent of chunk
count, one config read per stable fingerprint, one shared minute timer, zero
hidden-minute/inactive-chip wakeups, and one queued execution per burst lane per
release. Add a representative serial CPU budget with measured headroom where stable.
Tighten existing bundle ceilings when the final bundles permit it; do not raise
unrelated budgets or make the editor sibling's performance work a dependency.

Run `npm run build`, `npm test`, and `npm run validate`. Run `npm run docs:gen` and
`BOB_CLI_DIR=<current bob-cli checkout> npm run docs:check` for changed developer docs.
Use `/sase_monitor` for long gates. Confirm real-Obsidian startup smoke and the existing
relevant e2e/acceptance probes, including the normal gesture profile path (at least the
all-enabled scenario with 10 measured samples and 3 warmups). Keep failures that
reproduce identically on clean base as documented follow-ups; they do not leave a
finished phase open.

Every phase that changes bob-plugins runs `bob plugins sync` under that repo's
deployment rules after its checks. Never force over another checkout's deployment;
follow `docs/develop/deployment.md` to integrate a landed protected build. The final
phase repeats sync and a startup smoke against the resulting builds. Publish only
sanitized reports as artifacts, with refs and concise verification on the bead.

## Land responsibilities

The child epic land agent verifies all phase commits, generated bundles, deployment,
matched profile evidence, and the mandatory midnight regression. It collects the final
result on `bob-cli-s9.14`. Before closing each assigned phase, run
`sase bead epic-symbols <assigned-phase>` and resolve or re-key all leftovers to a
still-open owner. Before closing `bob-cli-s9.14`, specifically run
`sase bead epic-symbols bob-cli-s9.14` again (none existed at planning time).

The child land agent, once its descendants are complete, closes only its child epic and
the delegated phase `bob-cli-s9.14` with verified notes. It leaves `bob-cli-s9` and the
parent's acceptance phase to their assigned agents. A child phase's completion supplies
evidence to land; it never grants that worker authority to close an ancestor.
