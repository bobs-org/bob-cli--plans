---
tier: tale
title: Shared vault fact cache with the Tasks index as first consumer
goal:
  Complete bob-cli-s9.9 with a safe incremental cache, unchanged Tasks results, and
  measured warm-scan savings.
size: medium
proposed_by: bbugyi200.athena.bob-cli-s9.9
proposed_with: codex/gpt-6-astra
bead: bob-cli-s9.9
create_time: 2026-11-30 12:57:49
status: wip
---

- **PARENT:**
  [202611/bob_obsidian_mac_latency.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/bob_obsidian_mac_latency.md)
- **BEAD:**
  [bob-cli-s9.9](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-s9/bob-cli-s9.9.md)

# Shared vault fact cache with the Tasks index as first consumer

Implement and finish **bob-cli-s9.9**, the `cache-core` phase of
`plan:202611/bob_obsidian_mac_latency.md`. This is one bounded coding task in bob-cli: a
reusable per-file cache, one parser adapter, its correctness tests, and developer
documentation. Do not migrate other scanners or change task semantics.

## Verified starting point

Planning inspected bob-cli at `3906f7d2`. Re-check the current tree before editing;
other phases are active. The working tree was clean, no `src/native/vault_cache/`
existed, and no code implemented `BOB_NO_CACHE`. The prerequisite scan deduplication
landed in `f8781f64`, with further note-scan work in `3906f7d2`. Preserve both.

`sase bead read bob-cli-s9.9` showed one guard note and no previous implementation or
recorded unfinished attempt. A single medium tale is appropriate because the cache has
only one consumer here and can land as one tested change without unused infrastructure
between child phases. There are currently no `--epic-symbol` entries for this bead;
check again before closing.

Relevant code:

- `src/native/dataview/tasks/index.rs`: `TaskIndex::read` sorts the Markdown inventory,
  reads and parses each file, then calls `apply_dependencies`. `parse_file` builds
  note-local hierarchy. `StatsTaskParser` uses the same parser.
- `src/native/dataview/tasks/task.rs`: `Task::from_line` calculates urgency using `now`.
  The audit found no other clock-dependent parsing there or in `parse_file`. `TaskDate`
  has a private parsed date omitted by its public JSON serializer.
- `src/native/dataview/tasks/mod.rs`: `RichTaskIndex` and direct Tasks queries use
  `TaskIndex::read`. Keep these interfaces and external JSON stable.
- `src/native/log_history/scan.rs`: useful cache-location, SHA-256 keying and stale
  temporary-file precedent, but its cached catalog and timestamp policy are not the new
  cache contract.
- `src/native/env.rs`: `bob_cli_cache_dir` and `ensure_bob_cli_cache_dir` own cache
  locations and secure fallback checks; use `bob_env` environment access so test
  overrides work.
- `src/native/ob.rs`: `MaintenanceLock`, both acquisition paths (`try_acquire_lock` and
  `acquire_lock_waiting_with_clock`), and `Drop` own the process's maintenance-lock
  lifetime.
- `tests/tasks_parity.rs`, Tasks unit tests, `scripts/dev/bench_scans`, and
  `scripts/dev/test_bench_scans.py` supply existing correctness and timing seams.

The bead's guard requires each namespace to identify the running executable, not just
`CARGO_PKG_VERSION`, and a subprocess test using a copy of that executable. Both
research refs in the guard note resolved as missing during planning; the guard itself is
available in the audited bead read and is binding.

## Constraints and governing decisions

- `decisions:decision-rules-are-read-at-planning-time`: the roster and governing records
  were read to author this plan.
- `decisions:bob-cli-releases-ride-a-daily-train`: do not edit package versions or
  `CHANGELOG.md`. No CLI or JSON break is intended. Shipping remains the daily train;
  this task does not publish a release.
- `decisions:mac-capture-is-a-thin-client`: keep the subprocess architecture; add
  neither a daemon nor a second parser.
- `decisions:today-is-read-from-the-ledger`, `decisions:task-lanes-are-sticky`, and
  `decisions:task-status-is-derived` with its supersessions: persist authored facts
  only. Derive urgency, status interpretation, dependency state, Today, lanes, and other
  runtime judgments after loading.
- Preserve the accepted parent decisions `sync_interval = s60` and
  `walk_marks_lazy = yes`; neither needs implementation in this phase. No memory changes
  are authorized here. Do not re-ask the parent's decisions.
- Retain `done/` and past-year notes in the inventory: archived task IDs affect
  dependency resolution. Preserve dot-directory and shared directory exclusions.
- Cache failures never become command failures. Actual vault/settings read or parse
  failures retain the uncached behavior, including path diagnostics.
- Phase workers record discoveries only as `PROPOSED FOLLOW-UP:` notes on bob-cli-s9.9.
  Do not create task beads or close bob-cli-s9 or another phase.

## 1. Reusable inventory and cache storage

Add `src/native/vault_cache/` and register it in `src/native.rs`. Keep the public
surface crate-internal and independent of Tasks types. Expose a sorted inventory and a
typed namespace loader accepting a parser callback, so the subsequent cache-notes and
tick-gates phases can reuse paths and fingerprints without copying storage or walking
logic. No new CLI command is needed.

### Inventory and validity

1. Walk directories without reading note contents. Match the existing Tasks walk:
   regular `.md` files, case-insensitive extension, no symlink traversal, sorted paths,
   skipped dot-directories and `is_always_excluded_note_directory_name` directories. Do
   not silently turn failed directory enumeration into an incomplete successful Tasks
   index.
2. Record vault-relative paths and metadata fingerprints: size and nanosecond mtime,
   plus device/inode and nanosecond ctime on Unix. Represent unsupported fields
   explicitly; a missing required stat/clock component must not become a trusted zero.
   Preserve the current path display and ordering conventions.
3. Canonicalize the vault for identity. An alias to the same vault shares an identity; a
   different vault never shares facts. If reliable identity cannot be obtained, perform
   the normal scan without persistence.
4. On a miss or racy entry, read the bytes once, compute a SHA-256 content digest, and
   parse from those bytes. Compare metadata immediately around that read; if it changes,
   return the normal read result but do not publish it as a stable cache entry. Never
   label old bytes with a newer fingerprint.
5. Use a documented two-second racy window based on real filesystem wall time, not
   `BOB_NOW` or the command's effective date. An mtime at or after read-start minus two
   seconds (including future timestamps) is racy. Persist this trust state: a subsequent
   run must reread a racy entry even if its metadata matches. Only a later stable reread
   outside that window can make it reusable. Missing or anomalous timing information is
   a miss.
6. A stable fingerprint match avoids opening the note and invoking the parser. After a
   required reread, unchanged content may reuse facts by digest. Paths remain part of
   the fact key because task metadata includes the note path; do not reuse a renamed
   note's old path-bearing facts.
7. Remove deleted entries and add new ones from each fresh inventory. Do not persist a
   TTL snapshot of the whole vault or use a cached inventory to hide new, removed, or
   renamed files.

### Namespaces and format

Use a deterministic compact JSON envelope initially, using existing serde_json and sha2
dependencies. Measure its warm decode/encode cost; if it is not clearly below fresh
parsing cost, switch the internal envelope to a measured compact binary format before
acceptance and document the choice. There is no public compatibility requirement for
cache files.

Store one independently replaceable file per canonical vault and fact namespace under
the Bob CLI cache directory, for example `vault-cache/<vault-digest>/<kind>.json`.
Include and validate the full identity inside the envelope, not only its hashed
filename:

- envelope schema, namespace name and namespace schema version;
- canonical vault identity;
- settings/input fingerprint;
- Bob package version and **running-build fingerprint**;
- per-path fingerprint, content digest, racy state and serialized facts.

The Tasks input fingerprint hashes a deterministic serialization of effective
`TasksSettings`, including global filter/query, format, status settings and presets.
Settings are still read and validated afresh before the namespace is opened;
absent/default settings and invalid settings retain existing behavior.

Derive running-build identity from `current_exe`'s canonical path plus size, mtime_ns,
and device/inode/ctime where available. This separates two binaries at different paths
even when their Cargo version is identical. Failure to establish identity disables cache
reuse and persistence, rather than falling back to the package version alone. Compute it
once per process where appropriate. Namespace and schema changes invalidate only the
affected namespace; build changes invalidate every namespace using the common build
identity.

### Persistence and maintenance locks

- `BOB_NO_CACHE=1` bypasses cache reads, writes, setup and cleanup entirely; the normal
  inventory, parser and post-load passes still execute. Consult it before calling
  cache-directory preparation. Document that it controls this shared vault cache, not
  unrelated OAuth, script, or application state.
- Missing, truncated, corrupt, wrong-vault, foreign-build or mismatched-schema data is a
  silent miss. Never use an unvalidated partial envelope. Keep normal stdout/stderr
  identical. No blocking file lock, writer wait or retry sleep is allowed in the cache
  reader.
- Prepare storage through `ensure_bob_cli_cache_dir` and propagate its failure only as
  disabled persistence. Use private directories/files where supported. Use a unique
  temporary file in the destination directory, write the complete envelope, then
  atomically replace the namespace file. Concurrent writers may replace one another's
  optimization state; every next reader revalidates source fingerprints. They must never
  see half a file or wait for a writer.
- Remove only owned temporary files older than the documented stale threshold (use the
  precedent's ten minutes); do not sweep another live writer's temp. Sweep only on a
  write path. A warm stable unchanged run must not rewrite a file, change its mtime, or
  update a last-access timestamp. Racy rereads with identical facts and unchanged trust
  state also need no rewrite; the transition from racy to stable may update the entry
  once.
- Make write suppression explicit in `ob::MaintenanceLock` ownership rather than
  inferring it from the lock file's existence. Add a process-local, RAII-controlled
  admission mechanism shared by maintenance acquisition and cache publication. The cache
  uses try-admission and skips persistence on contention or held ownership. Both
  maintenance acquisition paths must make acquiring the OS lock and marking ownership
  atomic with respect to cache publication; release/unwind clears ownership after
  unlocking. This prevents a check-then-write race with another thread. Do not hold the
  admission mutex across maintenance polling sleeps or callbacks, or acquire
  `bob_sync.lock` merely to write a cache.
- Guard every storage mutation, including directory creation and temp sweeping, with
  that permission. Under a held maintenance lock a miss still computes the correct
  result in memory and discards its pending persistence. Do not flush it from `Drop`.
  Keep lock diagnostics, polling deadlines and lock ordering intact. Add tests for both
  acquisition paths, held ownership, release and unwind. Coordinate narrowly with any
  newer changes to `ob.rs`.

## 2. Pure Tasks facts and runtime hydration

Introduce a private serializable per-file fact type, separate from `Task`'s external
JSON representation. Refactor the existing parser rather than adding a second grammar.
Facts contain byte-derived descriptions, authored status symbol, priority, raw dates,
IDs, dependency IDs, tags, block IDs, file/line/heading data, and note-local hierarchy.
Do not persist urgency, interpreted status objects, `is_done`, `is_blocked`,
`is_blocking`, query results or lane/Today decisions.

Use the same fact-to-Task hydration on cache hits, misses and bypassed reads:

1. Reconstruct `TaskFile` and `TaskDate` correctly. In particular, valid raw date
   strings must restore `valid_date()` and invalid date strings must retain their
   current public representation. Simply deriving Deserialize on the existing `TaskDate`
   would leave its serde-skipped date empty and is unacceptable.
2. Interpret status symbols through the current `StatusRegistry`, then recompute
   `is_done` and other settings-derived runtime fields.
3. Recompute urgency from the existing formula with the caller's `now`. Refactor the
   formula to accept the needed parsed fields instead of reparsing task Markdown.
   Preserve floating-point calculation order and public values.
4. Aggregate file tasks in the same path/line order, then run the unchanged cross-file
   `apply_dependencies` pass. Cached dependents must react when only their prerequisite
   note changes, including one in an archive directory.
5. Retain the existing `StatsTaskParser::parse_file` behavior through the shared pure
   parse/hydration functions; stats persistence belongs to cache-notes.

Route `TaskIndex::read` through the generic Tasks namespace, preserving its signature.
This covers `RichTaskIndex` users and direct queries automatically. Do not migrate
reconcile's separate captured read-set scanner or weaken its snapshot/preimage checks.
Reconcile still belongs in the acceptance timings even if this first consumer alone does
not make it faster.

## 3. Correctness and regression tests

Use isolated temporary vault/config/cache roots and fixed `BOB_NOW`. Do not let tests
share the developer's cache or modify tracked fixtures. Use parser-call or note-read
counters and injectable time/metadata in unit tests, not wall-clock performance
assertions. Include a genuine warmed-hit assertion so the differential tests cannot pass
merely because caching is always disabled.

Add the following coverage in focused cache/Tasks unit tests and a subprocess
integration test (for example `tests/tasks_cache.rs`):

- Inventory parity: exclusions, `.MD`, archived IDs, deterministic order, symlink
  behavior, vault aliases and distinct-vault isolation.
- Cold, warmed and bypassed Tasks output are byte-identical. Exercise JSON, ordinary
  rendered output and a function query using date/status/hierarchy fields, as well as
  representative RichTaskIndex queries. Retain the existing parity suite as the external
  serialization oracle.
- Scripted edits: content edits, same-size rewrites with restored mtime inside the racy
  window, inode-replacing atomic saves, creation, deletion and rename. Unit tests
  simulate coarse metadata so ctime cannot accidentally make the racy-rule test vacuous.
  A racy entry must stay untrusted until a safe reread.
- Global filter/query, task format and status settings changes; namespace schema and
  build-identity invalidation; a second test namespace remains intact when only the
  Tasks inputs change.
- Truncated/malformed cache, wrong-vault envelope, unwritable or non-directory cache
  root, and interrupted-write leftovers all yield normal scan results. A real
  unreadable/invalid source or invalid settings still reports the normal command failure
  and never silently reuses facts.
- Date rollover changes urgency and scheduled/start judgments on a true warm hit, while
  date values, invalid dates, nested hierarchy, custom statuses and public JSON remain
  correct. Changing only one prerequisite refreshes blocking state for a dependent whose
  own file remains cached.
- An unchanged warm run leaves persisted bytes and metadata unchanged. `BOB_NO_CACHE=1`
  neither reads a deliberately poisoned cache nor creates, repairs or touches cache
  files/directories.
- Two independently spawned bob processes run against the same empty namespace
  concurrently. Both outputs match bypass, the result on disk is a complete valid
  envelope, and a subsequent invocation successfully warms from it. A process holding
  the maintenance lock must not delay a read-only cache user.
- Explicit build guard: warm with `CARGO_BIN_EXE_bob`, copy that binary to a different
  executable path without changing its Cargo version, and invoke it against the same
  vault/cache. Verify the persisted build identity changes and facts rebuild (use an
  internal sentinel or test seam), and its output equals bypass. Output equality alone
  is not proof of invalidation.
- Lock admission tests prove no directory/temp/namespace mutation under either
  maintenance acquisition path, a miss still returns the correct facts, and a later
  unlocked run can persist. Use deterministic synchronization for the cross-thread
  transition race, not timing sleeps.

## 4. Documentation, measurements and completion

Add `docs/develop/vault-cache.md` with title/description frontmatter and related links,
then link it from `docs/develop/index.md` and the appropriate `mkdocs.yml` developer
navigation. Cover location, namespaces, stat and content identity, exclusions, build
identity, the racy rule, runtime hydration, corruption recovery, lock write suppression
and `BOB_NO_CACHE=1`. Follow the docs reference memory; do not edit mounted docs or
generated CLI output manually.

Before changing implementation, preserve a baseline optimized binary or collect the
baseline measurements. Run the existing `scripts/dev/bench_scans` on athena before/after
for `--only plan`, `--only walks` and `--only task-reconcile`, with `--json`, at least
five samples and two warmups. Report cold first-use and warm median/p95 separately, plus
bypass measurements on the finished binary. Preserve one fixed effective
date/config/vault for comparable samples and retain the harness's vault-change guard.
Use a dedicated temporary `XDG_CACHE_HOME` because `--cold` deletes the Bob CLI cache it
targets; never clear the normal user cache.

Measure the inventory-only floor and namespace load/hydration versus uncached read/parse
time using an ignored developer timing test or equivalent internal benchmark seam.
Report file/task counts, serialized size and the final format. Warm load must be
substantially cheaper than the work it replaces, and stable warm hits should open no
unchanged Markdown files. Use syscall evidence on Linux where available. Do not invent a
speedup for reconcile if it uses a different scanner. A missing 3x improvement is useful
evidence for the later cache-notes and acceptance phases, not permission to broaden this
phase.

Read-only real-vault benchmarking is authorized by the parent. If another repo must be
opened, use `/sase_repo`; for best-effort Mac measurements read tailnet memory first and
report the host explicitly. Athena numbers are required; unavailable Mac access is not a
blocker. Keep private vault content out of committed timing artifacts; aggregate timings
and counts suffice.

Run focused tests first, then formatting, **`just check`**, **`just docs-gen`** and
**`just docs-check`**. Use `/sase_monitor` for long builds/checks/benchmarks instead of
leaving a background subprocess at turn end. A failure that reproduces identically on
the clean base is recorded as a `PROPOSED FOLLOW-UP:` on this bead, with any existing
tracking bead cited, and does not prevent completion of otherwise verified work. Do not
merely assume a failure is pre-existing.

Record the implementation/API summary, test results, before/after median and p95,
inventory/serialization measurements and any limitations on bob-cli-s9.9. This provides
the handoff for cache-notes and tick-gates without expanding their scope. Re-read the
assigned bead before close, run `sase bead epic-symbols bob-cli-s9.9`, and resolve or
re-key any remaining entries to a still-open owning bead. When all requirements above
are verified, close **only** `bob-cli-s9.9` with a note describing that evidence, then
finish through `/sase_final`. This planning turn leaves the bead in progress for the
approved tale's coding agent.
