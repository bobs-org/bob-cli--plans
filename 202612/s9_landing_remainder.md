---
tier: epic
title:
  Land the MacBook latency epic by fixing its regressions and integrating later work
goal: "Bob stats and periods are no slower than before the latency epic, the burst
  refresh coordinator no longer merges refresh lanes into long tasks, the editor CPU
  gate passes on apollo, github.com SSH multiplexing stays on the Mac, and code that
  landed during the epic uses its cache-write admission, tick time boundaries, burst
  refresh lanes, and editor CPU gate.

  "
decisions:
  github_mux:
    ask:
      Should github.com SSH multiplexing apply only on the Mac (github-bob stays
      multiplexed everywhere)?
    choices:
      mac_only:
        Only the Mac multiplexes github.com; agent hosts lose the session-limit stderr
        noise
      keep_all:
        Every host keeps multiplexing github.com and its stderr noise under parallel git
    default: mac_only
    why: It was added for the Mac's vault remote; elsewhere it only adds noise
    answer: mac_only
phases:
  - id: stats-scan
    title: Restore the parallel stats scan and retire the stats-facts namespace
    depends_on: []
    size: medium
    description:
      "stats-scan: in bob-cli, route StatsIndex::read back to the parallel read_with
      scan, retire the stats-facts vault-cache namespace and its docs, keep stats and
      periods output byte-identical, and prove warm and cold stats/periods are no slower
      than the pre-epic base with bench_scans."
  - id: cli-integration
    title: Cache-write admission for Log Recall and a tick boundary for Gap Note follow
    depends_on: []
    size: medium
    description:
      "cli-integration: in bob-cli, make the Log Recall cache persist only under
      ob::try_admit_cache_write so gap-phrase completion never writes, cover the Gap
      Note completion slots in the read-only completion test, and give reconcile's Gap
      Note follow a tick next_boundary for future open timed rows."
  - id: burst-slicing
    title: Time-slice the burst refresh coordinator's flush
    depends_on: []
    size: medium
    description:
      "burst-slicing: in bob-plugins, make the bob-ledger-tools burst coordinator run
      queued refresh lanes one per macrotask instead of in one synchronous flush, with
      fake-timer tests, a deploy, and a matched real-Obsidian background profile showing
      idle Long Tasks back near the pre-coordinator level."
  - id: card-refresh
    title:
      Route card-host and Branches refreshes through relevance filters and burst lanes
    depends_on:
      - burst-slicing
    size: medium
    description:
      "card-refresh: in bob-plugins, stop the Track Card, Root Card, shared
      property-card host, and Branches cabinet from refreshing every open editor on
      every vault write: filter by relevant paths, drop unfiltered resolved listeners,
      and schedule through burst-coordinator lanes."
  - id: editor-gate
    title: Recalibrate the editor CPU gate and bring the Gaps-section painter under it
    depends_on:
      - card-refresh
    size: medium
    description:
      "editor-gate: in bob-plugins, recalibrate the expanded editor CPU ceilings over
      athena and apollo runs, add the Gaps-section editor extension to the gate with a
      memoized parse, and make the gate fail when a registered editor extension is
      neither measured nor explicitly exempt."
  - id: ssh-scope
    title: Scope github.com SSH multiplexing per the github_mux decision
    depends_on: []
    size: small
    description:
      "ssh-scope: in chezmoi, apply the github_mux decision to the managed github.conf
      include, keeping keepalives and connect timeouts on both host aliases, update its
      tests, apply on athena, and verify with ssh -G."
proposed_by: bbugyi200.athena.bob-cli-s9.land
proposed_with: claude/opus
parent_bead: bob-cli-s9
decided_by: auto
create_time: 2026-12-04 04:01:42
status: wip
---

- **PROMPT:**
  [prompts/202612/s9_landing_remainder.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/s9_landing_remainder.md)
- **PARENT:**
  [202611/bob_obsidian_mac_latency.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/bob_obsidian_mac_latency.md)

# Plan: Land the MacBook latency epic by fixing its regressions and integrating later work

## Context

This child epic finishes the landing of `bob-cli-s9`
(`plan:202611/bob_obsidian_mac_latency.md`, "Make Bob operations in Obsidian fast on the
8 GB MacBook"). Its 18 phases are closed, and the land agent verified them. Acceptance
and the landing review found regressions the epic caused. They also found code that
landed while the epic was open and could not yet use the epic's infrastructure. Each
item below is evidenced on the `bob-cli-s9` bead: its landing triage note and
`bob-cli-s9.18` notes #2–#8. The full acceptance report is
`file:explicit:00ca4858749a729504962b97`.

Out of scope, and already triaged by the land agent (do not redo):

- **New tasks:** `bob-cli-u8` (remaining warm-scan gap), `bob-cli-u9` (Mac refs full
  scan), `bob-cli-ua` (Log Recall day-clamped facts, `Local::now`, `BOB_NO_CACHE`,
  catalog sweep), and `bob-cli-ub` (Dataview upgrade).
- **Corroborated:** the capture-related budget miss, on `bob-cli-tg`.
- **Declined:**
  - the cold-cache first-use penalty, beyond what `stats-scan` removes;
  - the close_task/walk CPU attribution shifts, except the re-check in `burst-slicing`;
  - DATE stripping at three standalone plugin spawn sites.

Closing `bob-cli-s9` is not a phase. This epic's `parent_bead` link hands the landing
back: after this epic lands, its land agent resumes the `bob-cli-s9` closeout.

## Governing decisions

Read each record with `sase memory read decisions:<keyword> -r "<why>"` before changing
the behavior it governs.

- `decisions:bob-cli-releases-ride-a-daily-train`
  - bob-cli changes ship only through the daily train.
  - Never edit the `Cargo.toml` version or `CHANGELOG.md`.
  - Mark any CLI or JSON contract break with `!`. None is expected here.
- `decisions:today-is-read-from-the-ledger`, `decisions:task-lanes-are-sticky`, and
  `decisions:task-status-is-derived`
  - No cache or gate may store Today, lanes, or derived statuses.
- `decisions:gap-notes-follow-their-stretch` and
  `decisions:gap-time-is-read-from-the-ledger`
  - Gap Note follow and Gap Time stay read-time computations from the ledger.
  - `cli-integration` changes only when reconcile reruns, never what it decides.
- `decisions:mac-capture-is-a-thin-client`
  - No phase adds a daemon or a resident process.
- `decisions:cabinets-absorb-catalogs-at-render-time`,
  `decisions:album-tracks-are-stored-projections`,
  `decisions:areas-hang-from-the-vault-root`, and
  `decisions:vault-root-is-path-canonical`
  - `card-refresh` keeps every stored callout and page byte-for-byte.
  - It changes only when render-time data is refreshed.
  - Track pages stay lazily refreshed projections.
- `decisions:decision-rules-are-read-at-planning-time`
  - Re-read the roster before any design choice that a record might govern.

## Rules for every phase

1. **Open other repositories with `/sase_repo`** (`bob-plugins`, `chezmoi`). Use the
   path it prints and read that repo's `AGENTS.md`. Never edit `~/bob` directly; plugin
   changes reach the vault only through `bob plugins sync`.
2. **Measure before and after.**
   - Name the host, the commits, and the median and p95.
   - bob-cli phases use `scripts/dev/bench_scans`, which gives each binary a private
     cache.
   - Plugin phases use the `bob-plugins` profiler (`scripts/obsidian-perf.cjs`,
     `scripts/run-obsidian-perf-repeat.cjs`) and the CPU gate.
   - Mac numbers are best-effort over `ssh mac`.
3. **Correctness over speed.**
   - Every change keeps output byte-identical on the same inputs, proven by tests.
   - A cache, gate, or deferral that can serve stale facts or skip a needed refresh is a
     bug.
4. **Gates.**
   - bob-cli: `just check`, plus `just docs-check` and `just docs-gen` when docs or help
     change. Do not run `just check-full`.
   - bob-plugins: `npm run build`, `npm test`, `npm run validate`, and
     `npm run docs:check` when docs change. Then run `bob plugins sync`; if sync
     refuses, follow the repo's CLAUDE.md/AGENTS.md rules and never pass `-F`.
     Hand-edited fragments must stay at or below 1,000 lines.
   - chezmoi: the repo's own checks.
5. **No memory edits.** No phase changes a decision, glossary, or reference note.
6. **Report follow-ups on your own bead** as `PROPOSED FOLLOW-UP:` notes; never create
   beads. Phase workers never close `bob-cli-s9` or this epic.

## Phase stats-scan

**Repo:** bob-cli.

**Root cause.** Commit `68f96b62b` (phase `bob-cli-s9.10.1.6`) changed
`StatsIndex::read` (`src/native/stats/index.rs`) to call a new `read_cached` path.

- **Serial work.** `read_cached` loads the `stats-facts` vault-cache namespace through
  `vault_cache::load_namespace`, which parses misses serially. It also hydrates every
  file serially.
- **Full note bodies in the cache.** Each fact keeps the full note text
  (`StatsFileFact.contents`), because homes, archive pairing, and period briefs need the
  bytes. That makes the warm envelope 19.8 MB: about 105 ms to decode, plus about 105 ms
  of hydrate/homes/journal work.
- **What it replaced.** The older `read_with` path still exists. It reads with
  `read_markdown_parallel` and parses with `parse_markdown_files_parallel`, and
  `parse_markdown_file` calls the same `parse_stats_file_fact` + `hydrate_markdown_file`
  functions, so it already understands every later input, including `## Gaps` rows.

Acceptance measured the slowdown on athena (median ms, release builds):

| Command | Base `866003139` warm | Master `410ab8984` warm | Master with `BOB_NO_CACHE=1` |
| ------- | --------------------: | ----------------------: | ---------------------------: |
| stats   |                   286 |                     378 |                          486 |
| periods |                   274 |                     371 |                          477 |

Cold-cache runs were 0.46× and 0.45× the base. A cache cannot beat the parallel direct
scan here, because its consumers need every note's bytes anyway.

**Change.**

1. **Restore the direct scan.** Make `StatsIndex::read` use the parallel `read_with`
   scan with `fs::read_to_string`, and remove `read_cached`, `StatsFileFact`'s cache
   role, and the `STATS_CACHE_*` constants.
   - Keep `parse_stats_file_fact`/`hydrate_markdown_file` only if `read_with` still
     shares them; otherwise fold them back.
   - Remove now-dead serde derives only where nothing else needs them; the commit also
     touched `capture/pomodoro_adjust.rs`, `day_span/adapter.rs`,
     `pomodoro_homes/session.rs`, and the Tasks index.
2. **Find every consumer.** Search for every caller of `StatsIndex::read` and every
   reader of the `stats-facts` namespace (for example `periods brief`, Day Strip, and
   stats-backed capture or projects surfaces). Confirm they all get the direct scan, and
   that nothing else reads `stats-facts` bodies.
   - `docs/develop/vault-cache.md` says `stats` builds its archive pair index from
     cached bodies. It now builds it from the scan's buffers, as before.
3. **Rewrite `tests/stats_cache.rs`.**
   - Keep the parity guarantees: default and `BOB_NO_CACHE=1` runs of `stats` and
     `periods brief` produce identical output, cross-binary runs match, and custom
     statuses still change results.
   - Assert that no `stats-facts` envelope is written.
   - Keep every stats and periods CLI suite green without changing goldens. A golden
     change means a behavior change, so find it and fix it.
4. **Update the docs.** In `docs/develop/vault-cache.md`, remove the `stats-facts`
   namespace row and the notes that depend on it, and say stats and periods use a
   parallel direct scan. Update any other doc or help text that names `stats-facts`. Run
   `just docs-check` and `just docs-gen`.
5. **Clean up stale envelopes.** Old `stats-facts` envelopes in users' caches are
   harmless, because the build identity already orphans them. Delete them only if the
   cache module already sweeps orphaned namespaces; never add a migration.

**Acceptance.**

- **Benchmark on athena.** Build release binaries of `866003139` and the phase tree. Run
  `scripts/dev/bench_scans --only stats periods` with 5 runs and 2 warmups, in four
  modes: warm, `--cold`, `--date-env gdate` warm, and `--date-env gdate` cold. Run both
  binaries in the same session.
- **Target.** The phase build's warm and cold medians for stats and periods are each at
  most 1.05× the base build's. Also report p95 and the master `410ab8984` row for
  reference.
- **Mac, best effort.** Copy the script and binary to a temp dir over `ssh mac`, and
  never touch `/Users/bbugyi/.cargo/bin/bob`.
- **Gates.** `just check` and docs gates pass. Record the table on your bead.

## Phase cli-integration

**Repo:** bob-cli. Three fixes for code that landed while the epic was open.

**1. Log Recall cache-write admission.**

- **The problem.** `log_history::load` (`src/native/log_history/scan.rs`) always
  rewrites its catalog with `collect_done::atomic_write`. Gap Note phrase completion
  (`src/native/completion/providers.rs` `gap_phrases`, added by `73623166f`) calls
  `load(bob_dir, None)`. So every TAB on the `gaps note TEXT` and `capture --gap-note`
  slots walks and stats the vault and fsyncs a catalog of about 1 MB.
- **What it breaks.** The provider header promises no state files. The epic's admission
  gate `ob::try_admit_cache_write()` (`src/native/ob.rs`) already refuses cache writes
  during completion and under the maintenance-lock and writer rules, but this loader
  never asks it.
- **Persist under admission.** Persist the catalog, and sweep stale temp files, only
  while holding an admission from `ob::try_admit_cache_write()`. Drop the admission
  after the write. Without one, return the freshly built catalog unsaved.
- **Reuse a fresh catalog.** Give `gap_phrases` the 30-second `max_age` that
  `capture_complete`'s Log Recall lane already uses (`capture_complete/engine.rs`), so a
  recent catalog is reused without a walk.
- **Tests.**
  - Extend `completion_is_read_only` (`tests/cli/completion/vault.rs`) with both Gap
    Note slots.
  - Isolate the in-process completion test that loads Log Recall
    (`src/native/completion/present.rs`, around the Gap phrase case) under a temporary
    cache directory (`XDG_CACHE_HOME` through the existing test env guard), so tests
    stop writing to the developer's real `~/.cache`.
  - Add a unit test proving `load` writes nothing while completion read-only mode is
    active and still returns the same catalog.
- **Scope limit.** The day-clamp, `Local::now`, `BOB_NO_CACHE`, and catalog-sweep
  problems belong to `bob-cli-ua`. Do not fix them here.

**2. Tick time boundary for Gap Note follow.**

- **What changed.** Commit `00dae03b3` added Gap Note follow/repair to task reconcile.
  `src/native/task_status_hooks/sync.rs` (around the `follow::plan` call) builds
  `DaySpanPolicy::today(date, planning_now minutes, None)` for today's daily note.
- **Why the gate is now unsound.**
  - `day_span/compute.rs` skips an open timed row whose start is still after `now`.
  - Such a row joins the span, and can change a stretch, when the clock passes its
    start, without any file change.
  - The epic's tick gate (`src/native/tick/gates.rs`) skips the tasks step when its
    input fingerprint is unchanged and no published `next_boundary` has passed.
  - Reconcile publishes no boundary for this minute dependency, so a skipped tick can
    miss the follow move until the periodic full run.
- **Add the boundary.** Include the earliest future start, in Bob-local time on today's
  daily note, of any open timed row that the follow policy currently skips, in the
  `next_boundary` that reconcile publishes. Use the existing boundary kinds and
  conversion helpers; add a kind only if the existing set cannot express it.
- **Check the rest of the follow plan.** Review its other uses of `now`, including "for
  today's open tail the stretch ends at now":
  - For each one, either add the matching boundary, or prove with a unit test that a
    later `now` can only refuse, never newly require, a move.
  - Document the conclusion in a code comment next to the boundary.
- **Tests.**
  - Extend the boundary-kind guard unit test from the tick-gates phase, which fails when
    a reconcile clock read has no matching boundary kind, to cover this clock read.
  - Add a test that a tasks-step skip before the row's start is followed by a rerun
    after it.
  - `tests/cli/tick_time_boundaries.rs` must pass unmodified.

**3. Acceptance.**

- `just check` passes.
- Report the TAB cost of a `bob __complete` Gap phrase call before and after, as the
  median of 10 on athena against a copy-free read-only run of `~/bob`, plus whether a
  catalog file was written.

## Phase burst-slicing

**Repo:** bob-plugins. **File:**
`plugins/bob-ledger-tools/src/169-plugin-burst-refresh.js`.

**Problem.** `createBurstRefreshCoordinator`'s `flushQueued` runs every queued lane
synchronously in one task. It is called both on the quiet release and every
`maxDeferralMs` (2 s) while a burst continues.

Matched 5+5 background profiles (fixture 2026-12-03, Obsidian 1.15.1) attribute the
whole idle Long Task rise to the coordinator commits
(`ad97cd12`/`68ff92c7`/`56117a70`/`e29f61e4`):

| Metric                   |   Before | After |
| ------------------------ | -------: | ----: |
| longTaskCount (median)   |        9 |    26 |
| longTaskTotalMs          |     1163 |  3077 |
| idleCpu:bob-ledger-tools | baseline |  -37% |

The two control pairs did not move the same way: `7f8543e7` → `85c49bff` stayed at 9 →
9, while `e192201` → HEAD rose 10 → 25. `longTaskMaxMs` is unchanged at about 390 ms.
Evidence: `file:explicit:80d3aec8279e153b3409e7a3`,
`file:explicit:afe813cee6e73d4de09ca7d6`, `file:explicit:ea5acd6dc9c165ce77a154a8`.

**Change.**

1. **One lane per macrotask.** A flush snapshots the queue, runs one lane, then
   schedules the next through the coordinator's injected `setTimeout` (0 ms), so tests
   can drive it with fake timers.
2. **No duplicates, no lost work.**
   - A lane re-queued while a slice is pending replaces its pending work and runs once.
   - A lane run directly through `run()` (bypass, or burst inactive) is removed from the
     pending slices.
   - `flushingLanes` re-entrancy keeps its current meaning inside each slice.
3. **Cleanup and ordering.**
   - `dispose()` cancels the pending slice timer and drops queued slices.
   - The quiet release and the maximum-deferral flush share the sliced path.
   - A maximum-deferral flush does not start a second concurrent slice chain.
   - Lane order stays insertion order.
4. **Tests.** Extend the coordinator's existing unit tests, with every new file added to
   `package.json`'s lists, to cover:
   - one lane per tick;
   - re-queue during slicing;
   - a direct run during slicing;
   - dispose mid-flush;
   - continuous bursts across two maximum-deferral intervals.

**Acceptance.**

- **Background profile.** Deploy with `bob plugins sync`. Run the matched 5+5 background
  profile with `scripts/run-obsidian-perf-repeat.cjs`, comparing this phase's build
  against the current master build. Use the same fixture date, Obsidian version, and
  load gate as the s9.18 runs.
- **Targets.**
  - longTaskCount median within 2 of the pre-coordinator control (9).
  - longTaskMaxMs no higher than master's.
  - idleCpu:bob-ledger-tools at least 30% below the `e192201` baseline in
    `file:explicit:ea5acd6dc9c165ce77a154a8`.
- **Gesture re-check.** Run one all-enabled gesture profile and report `walk` and
  `close_task` medians and Long Tasks against the s9.18 matrix
  (`file:explicit:9461c779fdc904873f2f2a4b`). If walk Long Tasks stay above the
  `4518975a` baseline of 30, record a `PROPOSED FOLLOW-UP:` with the attribution.
- **Artifacts.** Register sanitized reports with `sase artifact create --bead` and put
  the table on your bead.

## Phase card-refresh

**Repo:** bob-plugins, plugin `bob-ledger-tools`.

**Problem.** Card hosts added while the epic was open refresh every open editor on every
vault write, bypassing the burst coordinator and the relevance gating that the
`mail-observer` phase applied to Gmail receipts.

- **Track Card** (`src/249zf-track-card-host.js`, `70f4eb10`)
  - Its listeners on metadata `resolved`/`changed` and vault create/modify/delete/rename
    take every path.
  - Each event schedules `propertyCardHostRefreshEditors`
    (`src/240d-plugin-property-card-host-editor.js`), even when no track is open.
  - Album data already arrives through `apiAlbumSubscribe`.
- **Root Card** (`src/249zc-plugin-root-card-host.js`, `a11850c0`)
  - Its path-filtered `changed` handler is undone by an unfiltered `resolved` and by
    vault create/modify/delete.
  - Areas data already arrives through `apiAreasSubscribe`.
- **Branches cabinet** (`src/241td-plugin-cabinet-branches.js`, `d8456388`)
  - Every metadata change queues its own animation-frame callback, without
    de-duplication.
  - Each callback reads the root's children before checking that a Branches cabinet is
    mounted.
  - Every vault create/delete/rename starts a 1,200 ms full tree-index rebuild, which
    duplicates the Prose cabinet's identical timer
    (`src/241tc-plugin-cabinet-prose.js`).
- **Older hosts** (Home, Notebook, Ref-note) share the same pattern through
  `createPropertyCardHost` (`src/240c-plugin-property-card-host.js`).

**Change.**

1. **Shared host.** Route `createPropertyCardHost`'s `scheduleRefresh` through a burst
   lane keyed per host, using `burstRefreshScheduleLane` or `burstRefreshRunLane`, so
   refreshes coalesce during a vault write burst. The first refresh when no burst is
   active keeps today's timing.
2. **Track Card.**
   - Drop the unfiltered `resolved` listener.
   - Filter `changed` and the vault events to track pages and their album notes.
   - Refresh only when a track page is open in some leaf.
3. **Root Card.**
   - Drop the unfiltered `resolved` and vault `modify` listeners.
   - Keep create/delete/rename only for paths that can change root membership or the
     root note itself.
   - Rely on `apiAreasSubscribe` for area data.
4. **Branches cabinet.**
   - Return early when no Branches cabinet is mounted.
   - De-duplicate the per-frame callback.
   - Share one delayed tree-rebuild scheduler with the Prose cabinet, run through a
     burst lane.
5. **Tests.** Add or extend unit tests proving, for each host:
   - an unrelated write schedules no editor refresh;
   - a relevant write does;
   - refreshes during a simulated burst coalesce into one after it ends;
   - plugin unload leaves no timer or listener behind.
   - Existing card, cabinet, and real-Obsidian e2e suites must stay green.

**Constraints.**

- Rendered cards and cabinets stay identical
  (`decisions:cabinets-absorb-catalogs-at-render-time`).
- Never write stored callouts or track pages
  (`decisions:album-tracks-are-stored-projections`).
- Leave `bob-cli-ri` (catalog data services spawning on file-open) to its task, but do
  not make it worse.

**Acceptance.** Deploy with `bob plugins sync`. In one real-Obsidian run on a scratch
vault copy, or with the profiler's background mode while a scripted burst writes 20
unrelated notes, report the editor refresh dispatches and CPU before and after.

## Phase editor-gate

**Repo:** bob-plugins. **Files:** `scripts/test-editor-update-cpu-performance.cjs`,
`docs/develop/editor-performance.md`, and
`plugins/bob-ledger-tools/src/278e-plugin-gap-section-paint.js`.

1. **Recalibrate the ceilings.** The expanded `cursorAndScroll` ceiling (34.5 ms/op,
   calibrated by `bob-cli-s9.15.1` in `0dd1fe9a` from athena runs only) fails on apollo
   under normal agent load. Apollo has 16 CPUs, Node v24.15.0, and load 4–5.
   - Apollo's best results were 35.14 and 37.23 ms/op on `7cec2b94`, and 35.44 and 35.87
     ms/op on `c553787a`; the album commits do not move it. See `bob-cli-s9` note #10.
   - Recalibrate every expanded ceiling with the documented method: the maximum run-best
     × 1.25, rounded up to 0.5 ms. Use three unchanged-tree runs on athena and three on
     apollo.
   - For apollo, use `ssh apollo` and a temporary scratch copy (rsync without `.git` and
     `node_modules`, then `npm ci`). Never touch another checkout, and delete the copy
     afterwards.
   - If apollo is unreachable, say so, keep athena-only ceilings, and record a
     `PROPOSED FOLLOW-UP:`.
   - Record every sample in `docs/develop/editor-performance.md`.
2. **Measure the Gaps-section painter.**
   - `createGapSectionPaintExtension` (`278e`, added by `da3fc66b` after the gate
     existed) runs on every daily-note keystroke. Each time it reads the full text,
     parses every Gaps section, and rebuilds the day ribbon.
   - Add it to `EXPANDED_HOTSPOTS`, call its setup in `buildWorkload`, and give the
     daily fixture a `## Gaps` section and timed ledger rows.
   - Memoize the parse and ribbon build so an edit that changes neither the Gaps section
     nor the ledger rows it reads reuses the previous result. The rendered output must
     stay identical.
   - Remove the dead `gapSectionPaintViews` tracking, or set it up as the Set its
     readers expect.
   - Do not change selection-driven rebuilds; `bob-cli-tl` owns that bug.
3. **Coverage guard.** Make the gate fail when an editor extension registered through
   production setup is in neither hotspot list nor an explicit, commented exemption
   list, so a future editor plugin cannot skip measurement unnoticed.

**Acceptance.**

- `npm test` passes on athena.
- The CPU gate passes on athena and on apollo (best-effort as above).
- Deploy with `bob plugins sync`.
- Put the new ceilings and the Gaps-section per-op cost on your bead.

## Phase ssh-scope

**Repo:** chezmoi. First read the `tailnet.md` reference memory with
`/sase_memory_read`.

The managed include `home/private_dot_ssh/private_github.conf` sets these options for
`Host github-bob github.com` on every host:

- `ControlMaster auto`
- `ControlPath ~/.ssh/cm-%n-%C`
- `ControlPersist 10m`
- keepalives and `ConnectTimeout`

On athena, parallel agent git traffic exceeds GitHub's per-connection session limit, and
OpenSSH prints `mux_client_request_session: session request failed` and
`ControlSocket ... already exists, disabling multiplexing` on stderr (`bob-cli-s9.3`
note #1). The Mac's vault remote is `github.com`; athena and apollo use `github-bob`.

> [!decision] github_mux = mac_only
>
> - Make the include a chezmoi template.
> - `github-bob` keeps the three Control options on every host.
> - `github.com` gets them only when `.chezmoi.os` is `darwin`.
> - Both aliases keep `ServerAliveInterval 15`, `ServerAliveCountMax 2`, and
>   `ConnectTimeout 10` everywhere.
> - Keep the include-first hook working, and update the existing tests that pin the
>   ControlPath and options to assert the per-OS split.

> [!decision] github_mux = keep_all
>
> Leave the include unchanged and record on your bead that the noise is accepted.

**Acceptance.**

- The repo's checks pass.
- Apply the change on athena with `chezmoi apply` for that file only.
- Show `ssh -G github.com` and `ssh -G github-bob` on athena: control options per the
  decision, and keepalives on both.
- Show a best-effort `chezmoi execute-template` or `ssh -G` preview for the Mac over
  `ssh mac`, without applying chezmoi there.
- Tell Bryan in your final message to run `chezmoi update` on the Mac.
