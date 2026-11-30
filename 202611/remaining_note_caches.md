---
tier: epic
title: Finish the shared vault cache and migrate remaining note scanners
goal:
  Complete bob-cli-s9.10 with verified incremental note consumers, unchanged outputs,
  and measured warm latency improvements.
phases:
  - id: core-ready
    title: Recover the shared cache prerequisite and measure the remaining scans
    size: medium
    depends_on: []
    description:
      "core-ready: recover or verify the approved cache-core implementation, make its
      existing tests pass against current master, and establish optimized post-core scan
      baselines and a shared consumer-test harness before migrations start."
  - id: snapshot-facts
    title: Cache note facts without freezing cross-note classification
    size: medium
    depends_on:
      - core-ready
    description:
      "snapshot-facts: add reusable note-local frontmatter and body facts; migrate
      VaultSnapshot loading while rebuilding album claims, role classification, links,
      and overlays from current inputs; verify props and notebook consumers."
  - id: project-facts
    title: Cache project parsing and preserve current schedule judgments
    size: medium
    depends_on:
      - snapshot-facts
    description:
      "project-facts: migrate projects list and typed-note parsing to shared per-file
      facts, recompute schedule and cross-note results after load, and measure projects,
      plan, and walks without weakening writer preimages."
  - id: ref-facts
    title: Cache reference note and reading-task facts
    size: medium
    depends_on:
      - project-facts
    description:
      "ref-facts: cache note-local reference metadata and reading-task candidates, then
      rebuild selection, lineage, archive pairing, blocked reasons, and optional git
      dates from current inputs; prove ref list parity and cross-binary invalidation."
  - id: gmail-facts
    title: Cache Gmail list inputs while reading live receipt journals
    size: medium
    depends_on:
      - snapshot-facts
    description:
      "gmail-facts: cache saved-mail frontmatter and note-local backlink/watching facts
      while preserving hidden-folder membership, byte/error handling, and current
      account-scoped archive receipts and dead-link journals."
  - id: stats-facts
    title: Cache stats input facts for stats and periods
    size: medium
    depends_on:
      - snapshot-facts
    description:
      "stats-facts: reuse canonical task facts and cache daily/note inputs for
      StatsIndex; recompute date validity, archive residence, homes, journal state, and
      day spans after load; verify stats and periods against bypass."
  - id: capture-facts
    title: Reuse note facts in capture targets and interactive capture readers
    size: medium
    depends_on:
      - project-facts
      - ref-facts
    description:
      "capture-facts: migrate capture target discovery and remaining measured capture
      readers to shared facts, preserving record-registry failure and notebook policies;
      measure capture-pomodoros, completion, and the related-lane budget."
  - id: reconcile-facts
    title: Reuse parsed reconcile inputs without weakening its captured read set
    size: medium
    depends_on:
      - project-facts
    description:
      "reconcile-facts: cache expensive file-local parsing against exact captured input
      digests, preserve all source reads and preflight validation, and measure task
      reconcile with unchanged lock and retry behavior."
proposed_by: bbugyi200.athena.bob-cli-s9.10
proposed_with: codex/gpt-6-astra
parent_bead: bob-cli-s9.10
create_time: 2026-11-30 18:29:54
status: wip
---

- **PROMPT:**
  [prompts/202611/remaining_note_caches.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202611/remaining_note_caches.md)
- **PARENT:**
  [202611/bob_obsidian_mac_latency.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/bob_obsidian_mac_latency.md)

# Finish the remaining scanning commands through the shared vault cache

This child epic implements **bob-cli-s9.10**, the `cache-notes` phase of
`plan:202611/bob_obsidian_mac_latency.md`. The child epic's **land agent** owns combined
acceptance and closing bob-cli-s9.10. Its phase workers close only their own assigned
child phase. No worker or land agent may close bob-cli-s9 or bob-cli-s9.18. Do not
create task beads; record discovered follow-ups on the assigned child bead, and
consolidate them onto bob-cli-s9.10 for the outer epic's land agent.

## Evidence and why this is an epic

Planning inspected clean bob-cli master **9ce353b8**, then fetched origin; the remote
tip matched. `3906f7d2` contains the note-scan deduplication prerequisite, and
`f8781f64` contains the plan/projects scan deduplication. Preserve them. The s9.10 notes
contain only the build-identity guard, with no earlier implementation attempt. Six
consumer families have distinct parsing, membership, and error policies; several require
cross-file hydration. They are separate medium phases rather than one unbounded coding
tale.

**A closed prerequisite is not proof that its code landed.** bob-cli-s9.9 is closed, but
`src/native/vault_cache`, `tests/tasks_cache.rs`, and its cache docs are absent from
both this tree and freshly fetched origin/master history. The audited bead notes report
implementation and focused tests. The saved transcript
`gh_bobs_org__bob_cli-ace_run-bob_cli_s9_9__1-261130_142909` shows its final
`just check` monitor failed with exit 101, followed by no saved response. The approved
design is available as `plan:202611/tasks_vault_cache.md`. Recover and verify this
existing work first; never start a competing cache implementation on the assumption that
a closed bead's code must be present. Recheck before recovery because another finalizer
may have landed it meanwhile. Do not reopen or close bob-cli-s9.9 as part of this epic.

The s9.10 guard is binding: every namespace includes the running executable's identity,
and **every migrated consumer has a cross-binary invalidation test**. The referenced
follow-up research artifact currently resolves as missing; the guard itself and approved
cache-core design are available and sufficient.

Relevant implementation seams:

| Consumer         | Current source and important boundary                                                                                                                     |
| ---------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Snapshot / props | `src/native/notebooks/snapshot.rs`: `load`, `rebuild_classification`, `with_overlay`; `props/contract/read.rs` and `props/contract/mod.rs`                |
| Projects         | `src/native/projects/scan.rs`: `scan_projects_and_typed_notes`, `parse_project_at`, `walk_typed_notes`; the combined scan also supplies original contents |
| References       | `src/native/ref_library/mod.rs`: `build_index`; `ref_tasks/walk.rs`; `ref_library/row.rs`, `lineage.rs`, `blocked_by.rs`, `list.rs`                       |
| Gmail            | `src/native/gmail/list.rs`: `scan_list_notes`, `scan_list_directory`, `report`; saved-mail index, backlink and footer inputs share a pass                 |
| Stats / periods  | `src/native/stats/index.rs`: `read_with`, `parse_markdown_file`; `dataview/tasks/index.rs`: `StatsTaskParser`; `stats/span.rs`                            |
| Capture          | `src/native/capture_targets.rs`, `capture_notebooks.rs`, `capture_complete/`, `capture_pomodoros_agenda.rs`, `capture_related/`                           |
| Reconcile        | `src/native/task_status_hooks/{sync,parse,snapshot_inputs}.rs` and `task_status_hooks_write/`; only parsing may reuse facts from captured bytes           |

## Governing rules

The decisions roster and these records were read during planning:

- `decisions:decision-rules-are-read-at-planning-time`: this plan carries the
  constraints into implementation.
- `decisions:bob-cli-releases-ride-a-daily-train`: no Cargo version or CHANGELOG edits,
  no release publication. No public CLI/JSON break is intended; unexpected necessary
  breaks must be explicit and marked with `!`.
- `decisions:mac-capture-is-a-thin-client`: retain the subprocess architecture and
  canonical Rust parsers; no daemon, frontend cache, or duplicate grammar.
- `decisions:today-is-read-from-the-ledger`, `decisions:task-lanes-are-sticky`, and
  `decisions:task-status-is-derived` with supersessions: cache authored facts, including
  authored status symbols. Never persist computed Today, lane membership, urgency,
  blocking, freshness, or other runtime judgments.
- `decisions:similar-tasks-are-a-settled-heads-up`: capture changes retain the
  settle-triggered behavior and eligibility; remeasure related-lane p95 against its 50
  ms budget, explicitly identifying the host.

The outer epic's decisions remain final: `sync_interval = s60` and
`walk_marks_lazy = yes`. They require no work in this child epic. **No memory edits are
part of this plan.** All implementation is in bob-cli. Open any other repository through
`/sase_repo`; read sidecar artifacts through `sase artifact read`. Do not inspect
sibling workspaces to recover prior code. The real vault is read-only and used only for
authorized benchmarks; mutations in tests use isolated fixtures. Use `/sase_monitor` for
long builds, checks, and benchmark commands.

## Common cache and test contract

All phases extend the cache designed in `plan:202611/tasks_vault_cache.md`, using one
storage/invalidation implementation. Keep its canonical-vault key, per-kind schema/input
hashes, current-executable build identity, stat plus content digest, two-second racy
rule, atomic best-effort writes, maintenance-lock write admission, nonblocking readers,
and complete `BOB_NO_CACHE=1` read/write/setup bypass. An unchanged warm run must not
rewrite its envelope. Cache corruption, unavailable storage, or unidentifiable builds
fall back to the normal parser; genuine source errors retain the consumer's existing
outcome.

**Cache parser inputs, not final reports.** Each payload is a function of its file's
bytes, relative path, and explicitly fingerprinted parser configuration. Use private
storage DTOs when public structs omit fields or contain derived values. In particular,
deriving Deserialize on `RefRow`, `Task`, or `StatsIndex` and serializing those whole
reports is not the design. Keep raw dates and authored symbols; use the same hydration
on hits, misses, and bypass.

Do not impose the Tasks inventory's exclusions on every caller. Keep a common
fingerprint/storage layer with caller-selected membership or explicit scan policies.
Gmail can include hidden directories inside its configured mail folder; reference
membership has `.assets` and conflict-name rules; snapshots and stats have their own
archive rules. Settings, journal files, configured external reference roots, and
optional Git inputs are not ordinary Markdown facts. Read them afresh or give them an
explicit complete identity. Do not add a global TTL.

Keep original bytes where consumers use them for overlays, homes, catalog edits, or
preimage checks. A generic byte payload can be shared where measured useful, but do not
persist several full-vault copies merely to avoid designing typed facts. Neither warm
JSON decode nor retained bodies may cost as much as the scan being removed. Writer
entrypoints keep their existing reread/preimage validation; optimizing a reader never
authorizes a stale write or persistence under the maintenance lock.

`core-ready` provides reusable subprocess/test helpers; each consumer supplies fixtures,
assertions, and its own namespace invalidation proof. Required matrix:

1. Cold, real warm hit, and `BOB_NO_CACHE=1` produce identical stdout, stderr and exit
   status on fixed inputs. Freeze effective time/config. For an existing output field
   explicitly measuring runtime (for example reconcile lock timing), compare semantic
   output with only those documented measurements isolated; do not normalize away dates,
   paths, diagnostics, ordering, or substantive fields.
2. Verify warm hits with parser/read counters or an internal sentinel; equality alone
   could pass with a cache that never hits. Verify unchanged cache bytes and metadata,
   bypass touching no cache state, and two vaults staying isolated.
3. Edits, same-size rewrite with restored mtime, atomic replacement, create, delete,
   rename, settings changes, namespace schema mismatch, corruption, and unwritable
   storage. Retain deterministic racy-window tests from core; each adapter adds mutation
   parity. Preserve symlink, extension, archive, and I/O error policies, including
   partial snapshots and invalid UTF-8.
4. Change only another file that affects the result: album declaration, parent,
   prerequisite, reference residence, journal, or daily ledger as applicable. Untouched
   cached files must produce the new result. Advance clock/date while retaining warm
   facts and compare with a fresh bypass run.
5. Warm a consumer with the test binary, copy it to another executable path with the
   same Cargo version, and run it against that namespace. Assert rebuild via changed
   persisted build identity plus a poisoned fact/sentinel or parser instrumentation,
   then output equality. Equality or a different cache filename alone does not prove
   stale facts were rejected. Cover every namespace the consumer reads, not only the
   original Tasks namespace.
6. Core owns concurrency and lock-admission machinery tests; consumers demonstrate they
   go through that machinery, including a held-lock miss returning correct results
   without persistence. Do not add per-consumer writer locks.

## Phase core-ready

First re-read bob-cli-s9.9 and check current master for its implementation. Consult the
approved cache-core plan and prior agent/file artifacts through SASE to recover existing
source when available. Do not manually commit, reopen beads, or overwrite concurrent
work. If recovery evidence is unavailable, implement the already-approved bounded
cache-core design locally with its original interfaces and tests, clearly recording why
recovery was impossible. This phase owns only the prerequisite, common test support, and
baseline; it does not migrate note consumers. Its scope matches the original
single-medium cache-core tale.

Verify reusable inventory and namespace APIs, pure task facts plus runtime hydration,
both maintenance lock paths, the cross-binary guard, and the original
`tests/tasks_cache.rs` behavior. Preserve newer `ob.rs` lock instrumentation and
reconcile read-set/preflight work. Expose the minimum caller-selected inventory seam
needed to preserve other scanners' membership and error policies; migrate Tasks without
changing its established inventory behavior.

Build an optimized baseline on the integrated core and run all existing
`scripts/dev/bench_scans` commands on athena with at least five measured samples and two
warmups. Measure the stat-inventory floor independently. Use a dedicated temporary
`XDG_CACHE_HOME` for cold runs; never delete the user's normal cache. Record host, SHA,
build mode, fixed effective time, file counts, cold/warm/bypass median and p95, cache
size and load cost. Do not compare the earlier cache-core debug numbers directly to
release benchmarks.

Produce an explicit command-to-scan map for **all** benchmark commands, including plan,
walks, reconcile, and logs. Assign each residual expensive reader to a phase below.
Treat warm time at least twice its inventory-only cost as an investigation trigger; also
inspect any command missing the outer 3x goal. Migration is required where avoidable
note reads/parsing dominate. Already-near-floor commands need recorded evidence rather
than a gratuitous namespace. Reconcile's separately captured read-set must retain
complete preflight semantics; its dedicated `reconcile-facts` phase covers validated
parse facts, never substituted stale source buffers. Logs already has a specialized
cache; record its measurements and leave it alone if they show no remaining expensive
note-parsing pass.

Run core focused tests and `just check`. Restore core docs if missing and run
`just docs-gen` / `just docs-check`. Record any failures reproduced identically on clean
base as `PROPOSED FOLLOW-UP:` notes rather than guessing from old notes. The phase is
complete only with reusable tested code present, not merely a closed prerequisite bead.

## Phase snapshot-facts

Own `notebooks/snapshot.rs`, private fact adapters, and snapshot/props tests. Cache raw
frontmatter facts, album declarations and schema diagnostics, and necessary original
bodies. Preserve deterministic ordering and `discovered` paths even for unreadable
notes. Keep `io_errors` and writers' partial-snapshot refusals; never turn a cache
miss/read error into an absent valid note.

`SnapshotFile::from_contents` currently classifies using the **whole-vault**
`record_ids` set. Cache pre-classification facts, rebuild that set from current album
declarations every load, and classify every note afterward. An album noun change must
reclassify unchanged record notes. `with_overlay` must apply staged
album/parent/header/body changes in memory using those same rules, with no disk cache
publication of overlay facts. Retain the full body for every category the existing
implementation retains, including a possible `area` root.

Migrate the `VaultSnapshot::load` seam so props contract, notebooks, records, and
project sync readers benefit without alternate behavior. Do not serialize a completed
snapshot or role graph. Test album-only changes, deletion of an album, malformed schema,
record collisions, body-retention transitions, unreadable files, and staged overlays.
Run relevant snapshot/album/record/notebook tests plus props CLI and contract tests and
the common cache matrix. Measure `props show` cold, warm and bypass, retaining the
existing role-resolution fast path.

## Phase project-facts

Own `projects/scan.rs` and its parser DTOs/tests. Migrate the combined project and
typed-note pass to the common inventory/facts while preserving its two different
membership rules and supplied contents. Split `parse_project_at` so byte-derived
frontmatter, task candidates, raw schedules, and diagnostics can be reused while
date-dependent schedule classification happens at load time. Keep existing sorting,
malformed-project diagnostics, task status semantics, ready-cap interpretation, and
parent/root resolution.

Reuse this adapter for `walk_typed_notes` and measured secondary project scans where
their inclusion policies match; pass policies explicitly when they differ. Preserve
original current bytes for any writer preimage/read set. Test schedules crossing
midnight with unchanged facts, only-parent edits, archived project task behavior,
terminal status, uppercase extensions, and exclusions. Run project list/sync tests,
relevant plan/walk tests and the common matrix; record release benchmarks for projects,
plan and walks. Profile a residual scan instead of claiming that caching only project
metadata removes all task/homes cost.

## Phase ref-facts

Own `ref_library` and `ref_tasks` cache adapters/tests. Persist per-note parsed
frontmatter/body metadata, identity inputs, annotation counts, legacy tracker and
managed-embed inputs. Persist per-source-note reading-task/follow-up candidates where
the benchmark shows `RefTaskIndex` scanning dominates. Reuse the existing one-pass
inventory and shared body data instead of restoring three walks.

Run current candidate selection, archive-pair resolution, family/lineage and
supersession passes, uniqueness rules, blocked reasons, counts, and requested Git date
completion after load. A reference's final `RefRow` depends on other notes; do not cache
it as though its own file were its only input. Preserve all internal fields currently
marked `skip_serializing` on public rows. If the caller configures a reference directory
outside the vault, preserve support with an explicitly identified inventory or uncached
fallback, never an empty successful index.

Test changes to a reading task with its reference untouched; prerequisite and parent
changes; archive pairing; family rename/deletion; identity collisions; configured ref
roots; optional Git changes; and membership/error diagnostics. Run ref list/show/find
and relevant ref-task/lineage/blocked tests plus the common matrix. Benchmark ref list
with the exact harness flags and report remaining cross-file work separately from
parse/load time.

## Phase gmail-facts

Own Gmail list fact adapters and tests; do not change remote transport or send, archive,
or sync actions. Cache only saved-mail frontmatter/index inputs and per-note
wikilink/watching/URL facts needed by `scan_list_notes`. Preserve the configured folder
and link-template semantics with explicit input hashes or post-load interpretation.
Rebuild duplicate handling, backlink totals and waiting footer from current file facts.
Re-read archive/dead-link journals and scope receipts to the current account on every
report; do not put that projection in a Markdown namespace. Journal-only edits must
change the result immediately.

The current scanner deliberately includes mail-index members under hidden directories,
and may read only their frontmatter. It treats lowercase `.md` as index membership but
case-insensitive Markdown as backlink input. Mail-folder I/O errors are fatal; some
general-note errors are skipped. Invalid UTF-8 outside frontmatter has specific
byte-reader behavior. Preserve all these distinctions, including the s9.8 regression
protecting hidden-mail indexing. Use a specialized inventory/parser adapter instead of
weakening the common Tasks inventory.

Test journal-only receipt changes/corruption, account and folder changes, malformed
frontmatter, hidden mail, `.MD`, invalid body bytes, symlinks, duplicates and
backlink-only edits. Run Gmail list/receipt regression coverage and the common matrix,
then benchmark `gmail list -a -f json` offline.

## Phase stats-facts

Own `stats/index.rs`, the stats adapter to canonical Tasks facts, and stats/period
tests. Reuse core Tasks parsing/hydration; do not create another task grammar or
serialize `StatsTaskRecord.status_type` as a permanently interpreted status. Cache raw
per-file task facts, daily session/field inputs and parent/home inputs needed by the
current `StatsIndex` buffer pass. Reuse or retain measured necessary body data for
`ArchivePairIndex` and homes without reopening all unchanged notes.

`parse_markdown_file` currently depends on `now`, `NoteIndex` and archive pairing. Its
whole result is therefore unsuitable as a file-local payload. Rebuild current path/link
indexes and archive residence, interpret statuses with current settings, and compute
raw-date validity (including Future), health counters and attribution after loading.
Journal files remain live inputs. The recently landed day-span fields (`span_rows`,
`open_timed`) must retain their behavior; current/open-past health, gap geometry, report
ranges and effective clock calculations stay fresh.

Test midnight/clock advancement on unchanged notes, future-date transitions, custom
Tasks settings/format refusal, archive binding changes with unchanged archived tasks,
parent and clock-default changes, journal-only changes, day spans, and malformed/missing
dates. Run stats index, compute, clock, span and CLI suites, periods tests, and the
common matrix for **both** stats and periods. Benchmark both commands and report
serialized size/load cost to catch duplicated-body overhead.

## Phase capture-facts

Own `capture_targets.rs` and only the measured capture-reader seams. Reuse the
snapshot/project/reference facts above for root route classification, project aliases,
notebook policy and album/record target inputs. Derive counts, conflict warnings,
breadcrumbs and eligibility from the current aggregate. Preserve the default inbox
ordering, task-only versus notebook-enabled entrypoints, and the rule that an incomplete
album registry hides record targets and reports failure.

Avoid loading the same snapshot/target set repeatedly within one command. Follow the
baseline trace through `capture-pomodoros --tasks`, route/task completion and
`capture-related`; migrate remaining expensive note parsing, reusing Tasks facts where
available. Keep today's ledger, snooze/time checks, recently closed eligibility, and
dependent-note state current. Do not cache draft-dependent completion/report output or
alter capture writes and preflight checks.

Test route rename/deletion, alias conflicts, notebook parent changes, album-only record
changes and partial-registry failures, task-only edits, ledger-only edits, and a clock
change on warm input. Use the common matrix for each migrated capture command; run
existing completion, targets, agenda and related regression suites. Measure
cold/warm/bypass capture-pomodoros plus representative completion and related
invocations. Report athena related-lane p95 and the 50 ms comparison; Mac measurements
are best-effort after reading tailnet memory, not substituted for required athena
evidence.

## Phase reconcile-facts

Own narrow parse adapters in `task_status_hooks` and their tests. Start from the
core-ready profile of `task reconcile --dry-run -f json`. Reconcile captures original
Markdown/settings/journal bytes for a later complete read-set preflight; keep that
capture and all membership checks. Reuse expensive per-file parsing only by the digest
of those **exact captured bytes**, path, parser settings and build identity. Do not
obtain facts through a second disk read that could race the captured snapshot. Add an
already-read-bytes cache entrypoint in the shared core if necessary, with the same
storage and lock-admission rules.

Cache only measured file-local grammar work in `parse.rs` and theme/home parse inputs in
`snapshot_inputs.rs`. Keep dependency assembly, project propagation, clock/date
judgments, journal folding, edits and final reports after load. Read and write behavior,
exclusive lock window, retries, owner diagnostics, clock-staleness checks, quiet-period
checks, recovery and preimage verification remain unchanged. If profiling shows most
remaining time is mandatory source capture or other non-parser work, quantify that
limitation and avoid an unused namespace. This phase is not a rewrite of reconcile or
the outer reconcile-lock phase.

Test identical dry-run semantics across cold, warm and bypass with cached parse facts; a
changed prerequisite or settings file; date/minute boundaries; and source mutation after
capture but before apply. The latter must still take the existing changed-vault retry
path, including additions/deletions to the read-set inventory. Run reconcile
parse/sync/read-set/preflight suites plus the common matrix and a cross-binary test for
each added namespace. Measure dry-run median/p95 and parse versus capture cost; preserve
any required raw source reads in the evidence rather than claiming that zero note opens
is appropriate for a writer preflight.

## Child-epic land agent: combined acceptance and closeout

All eight phases must be complete. Integrate/rebase their changes, resolve shared
module/test registration conflicts, and check the final combined tree. Run `just check`;
run `just docs-gen` and `just docs-check` for the cache developer documentation. Update
`docs/develop/vault-cache.md` with namespaces, input hashes, membership differences,
post-load passes, build invalidation, bypass, and measured limitations; follow the docs
memory. Do not add public cache-management commands.

Re-run the full benchmark command set under the same release build conditions as
core-ready. Provide cold first-use, warm median/p95, bypass, stat floor, cache sizes and
note-read/parser evidence. Compare to the optimized bench-clock table on bob-cli-s9.1,
explicitly noting vault/build drift; retain a same-tree bypass comparison as the
controlled result. The outer target is **at least 3x warm** for every benchmarked
interactive command. For each miss, name the residual cost and evidence. Fix regressions
and incomplete in-scope migrations; a measured target miss with explained residual
non-scan cost is reported honestly, as the outer plan requires. Do not claim reconcile
improves merely because Tasks is cached, and do not leave an avoidable second scan
unexamined.

No arbitrary open-ended performance phase remains: use the core-ready inventory of
commands to show each is migrated or justified near-floor/non-parser work. Record larger
out-of-scope remediation as `PROPOSED FOLLOW-UP:` notes on bob-cli-s9.10 for outer-epic
triage. Keep benchmark artifacts aggregate-only, without private vault content. Use
audited SASE artifact registration for durable measurement files that later acceptance
will consume.

For failures reproduced identically on the clean base, record evidence and any existing
tracking bead as `PROPOSED FOLLOW-UP:` and finish otherwise verified work; old failure
notes alone are not a reproduction. Fix failures introduced by this epic before closing.
Check `sase bead epic-symbols` for each child before its close and for **bob-cli-s9.10**
before the land agent closes that phase; resolve or re-key leftovers to a genuinely
still-open owner.

Only the child epic's land agent closes **bob-cli-s9.10**, with a note listing the
integrated implementation, parity/build-guard tests, measurements and limitations. It
may settle its own child epic under the normal host workflow; it must not close the
outer epic bob-cli-s9 or the outer acceptance phase bob-cli-s9.18. The planning turn
leaves bob-cli-s9.10 in progress and hands this plan to SASE approval before any
implementation changes.
