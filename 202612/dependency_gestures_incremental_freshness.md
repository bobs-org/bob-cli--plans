---
tier: epic
title: Dependency gestures and incremental freshness
goal:
  Dependency gestures read warm candidate notes safely, and freshness recomputes
  affected notes while preserving all gesture outcomes and review semantics.
phases:
  - id: baseline
    title: Measure a real dependency edit and incremental freshness work
    size: medium
    depends_on: []
    description:
      "baseline: extend the isolated Obsidian profiler with a dependency edit, add
      deterministic scan and freshness counters, and publish a baseline before
      production changes."
  - id: candidates
    title: Build conservative warm candidate discovery for both gesture plugins
    size: medium
    depends_on:
      - baseline
    description:
      "candidates: add plugin-local source twins for metadata-assisted discovery and
      bounded parallel reads, with content-backed completeness, invalidation,
      open-buffer precedence, and tests."
  - id: navigation
    title: Replace navigation recovery and picker scans
    size: medium
    depends_on:
      - candidates
    description:
      "navigation: integrate warm candidates into dependency recovery and dependency and
      relation stage fallbacks, preserving gesture writes and tightening the performance
      gate."
  - id: cycler
    title: Replace status cycler identity and recovery scans
    size: medium
    depends_on:
      - candidates
    description:
      "cycler: integrate warm candidates into 120, 130, and 135 identity, reference,
      recovery, and successor paths, retaining stale-metadata fallback and write guards."
  - id: freshness
    title: Reuse freshness evaluation for unchanged notes
    size: medium
    depends_on:
      - baseline
    description:
      "freshness: retain per-note rows and evaluated results, invalidate changed inputs
      and affected dependents, and reuse evaluations in queue, count, and lint
      projections."
  - id: evidence
    title: Verify integrated gesture correctness and performance
    size: medium
    depends_on:
      - navigation
      - cycler
      - freshness
    description:
      "evidence: run integrated gates, compare the real-Obsidian dependency profile and
      work counts against baseline, deploy, and prepare closure evidence for the child
      epic land agent."
proposed_by: bbugyi200.athena.bob-cli-s9.16
proposed_with: codex/gpt-6-astra
parent_bead: bob-cli-s9.16
create_time: 2026-12-01 16:45:24
status: wip
---

- **PROMPT:**
  [prompts/202612/dependency_gestures_incremental_freshness.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/dependency_gestures_incremental_freshness.md)
- **PARENT:**
  [202611/bob_obsidian_mac_latency.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/bob_obsidian_mac_latency.md)

# Dependency gestures and incremental freshness

Complete phase `bob-cli-s9.16` of `plan:202611/bob_obsidian_mac_latency.md` in the
linked `bob-plugins` repository. This is a child epic: each phase is bounded direct
coding work, followed by integrated verification. The child epic's land agent owns
completion of `bob-cli-s9.16`; individual phase workers close only their assigned beads.
Never close `bob-cli-s9`.

## Existing work and scope

Planning inspected clean bob-plugins commit `52934af1`. The assigned phase has one
breakage-review guard and no previous implementation checkpoint. The requested work has
not landed:

- Navigation `590-plugin-dependency-stage.js::readDependencyRecoveryVaultContents` still
  serially reads the whole vault. Its eight calling gesture sites remain in `600b`,
  `420` (two), `580`, `592`, `570`, `430`, and `600`.
- `590::refreshVaultDependencyStage` and
  `427-relation-stage-plugin.js::{refreshVaultRelationStage,refreshVaultLinkedFromIncoming}`
  already yield in batches and cancel obsolete requests, but still read every note.
  Preserve those protections and the Tasks Warm-cache fast path.
- Cycler `120-plugin-dependency-ids.js` still scans serially for ambiguity, propagation,
  and identity collisions. `130-plugin-references.js` and `135-plugin-successors.js`
  have useful Warm Tasks candidate paths plus serial cold fallbacks. Reuse this work.
- Ledger `230-plugin-freshness-api.js::freshnessEnsureMemo` rebuilds everything after a
  Tasks generation or frontmatter change. `freshnessBuildMemo` adapts every task; queue,
  counts, lints, and lookup-map construction then evaluate rows repeatedly.
  `170-plugin-lifecycle.js` deliberately advances a generation even if Tasks reuses its
  array. Preserve that correctness.
- `bob-cli-s9.13` is closed. Its baseline `file:explicit:1823c1552158e1ea8cc7ed9a`
  reports athena, Obsidian 1.15.1, clean plugin source `4518975a`, 7,641 Markdown files
  and 12,027 task rows, with Dataview pills enabled. It profiles open, walk, close,
  type, switch, and save, but no dependency edit. It is attribution context, not the
  missing dependency baseline.
- `sase bead epic-symbols bob-cli-s9.16` currently reports no entries. Recheck at
  completion because other phases can add guards.

Open bob-plugins through `/sase_repo` and read its `AGENTS.md`. All paths below are
relative to that checkout unless explicitly called bob-cli paths. Never edit deployed
plugin files in the vault. Generated `main.js` comes from `npm run build`; keep every
handwritten source fragment at or below 1,000 lines. The build forbids imports of
fragments outside each plugin's `src/`, so reusable candidate logic will use tested
source twins, following the existing snooze model convention, not a new build system or
a required runtime dependency between plugins.

## Governing decisions and invariants

The parent decisions are final: `sync_interval = s60`, `walk_marks_lazy = yes`. They do
not require work in this phase. No memory files may be changed here.

- `decisions:task-deps-are-depends-on-links`: managed Depends-On links remain the
  authority; identity fields remain projections. Preserve canonical bytes, ambiguity
  refusals, cross-note resolution, cycle guards, and undo behavior.
- `decisions:projects-block-from-prj-line` and
  `decisions:subprojects-inherit-project-blocking`: retain project reasons, resident and
  descendant handling, and each writer's existing recovery scope.
- `decisions:capture-link-drops-blocking-deps`: plugin gestures still consume blocked
  links by promoting prerequisites; do not import the capture-only drop behavior.
- `decisions:unblocked-tasks-resurface-as-ticklers` and
  `decisions:unblocked-tasks-are-offered`: recovery and applicable unblocked stamps
  remain automatic; successor links still require explicit selection.
- `decisions:task-lanes-are-sticky`, `decisions:today-is-read-from-the-ledger`, and
  `decisions:ready-is-freshness-gated`: this optimization changes neither writes nor
  classifications. Cache evaluation only for its exact runtime input generation; never
  persist Today, freshness buckets, or inferred lanes.
- `decisions:review-walk-is-tiered`, as superseded by
  `decisions:recurring-occurrences-walk-when-due`, and
  `decisions:task-decay-is-one-ladder`: keep current queue order, stages, recurring
  scope, due dates, counts, and consent-based decay semantics.

The phase's GUARD is mandatory: if candidate metadata fails to locate a requested id or
block, fall back to full eligible content discovery, reading open buffers before
`vault.cachedRead` (or the existing `vault.read` fallback). Cover navigation and cycler
120/130/135 with a target present in content but absent from metadata, and assert the
real gesture still writes correctly. An empty filter result is not proof of absence.
Likewise, finding one match does not prove uniqueness or completeness of fan-out.

## Phase baseline

Extend `scripts/obsidian-perf.cjs`, `obsidian-perf-support.cjs`, and their tests with a
dependency-edit operation. Use a fixed, synthetic source task and cross-note target
inside the existing private scratch vault. Invoke the real Depends on picker through its
registered hotkey, select the synthetic target, commit, and require the expected managed
link and identity projection in persisted scratch note bytes. Setup/reset is outside the
timed window and must leave a repeatable starting state for each sample. Do not time
only a private helper or stop at key dispatch. Record unsupported explicitly in the
third-party-only control.

Preserve sandboxing, read-only source access, network isolation, Dataview pills,
configuration fingerprints, source provenance, cleanup, and sanitized reports. Reuse
first-use, warmup, median, p95, CPU attribution, and Long Task aggregation. Add only the
scratch hotkey override needed for the operation, and test it. Keep existing operations
and reports compatible. Split harness support code when that makes the addition easier
to review; do not redesign the profiler.

Add a deterministic synthetic benchmark using the existing navigation, cycler, and
ledger harnesses: many unrelated notes, a small connected task graph, and a large
freshness task pool. Measure actual read counts, peak concurrent reads, row-adaptation
and evaluation counts, plus median/p95 timings for first access, repeat access, and
one-note changes. The benchmark exercises production methods and saves sanitized
results; counter instrumentation belongs in the test harness, not a public plugin API.
Do not introduce final optimized thresholds until the corresponding implementation.

Capture the dependency operation on athena before production changes: at least one
first-use sample, three warmups, and ten steady-state samples under all-enabled. Run
long commands through `/sase_monitor`; publish aggregate JSON/Markdown via
`sase artifact create`, and note exact argv, source SHA, host, date, fixture/config
fingerprints, and results on the phase bead. Establish a repeatable input for the final
A/B run without archiving private vault content. The final phase must replay both
baseline and final bundles against one frozen input if the live source changed.

Run the profiler tests and the standard plugin gates. After harness code lands, use
clean source for publishable measurements. This phase is complete when the operation and
baseline are usable by the following phases.

## Phase candidates

Add a small plugin-local candidate reader to navigation and an identical source twin to
cycler, with explicit callbacks for their existing path policy, content recognizers,
open-buffer collection, and cancellation. Add a twin equality test and shared behavior
fixtures. Keep discovery separate from writes.

The reader maintains path-keyed metadata hints and verified content facts. Metadata
`listItems`, block ids, and links/embeds prioritize likely notes for task pools,
identities, and inbound references. A pure link-only note can matter even without a task
checkbox. Closed and archived prerequisites remain resolvable: do not impose new
exclusions such as skipping `done/`.

Reuse warm entries and only refresh invalidated paths. Subscribe through registered
events to metadata `changed` and vault create/modify/delete/rename, invalidate both
rename paths, and clear on unload. A vault modify invalidates before metadata catches
up. Handle unavailable metadata, removed metadata, missing stat information, and APIs
absent in older harnesses conservatively. Bind asynchronous results to a generation; a
read finishing after another change must not publish a fresh-looking stale entry.
Include settings changes if a cached fact depends on settings.

Read all open editors on each request and overlay the explicit source content last.
Never use persisted text to prefilter an unsaved edit. Read closed candidate notes in
bounded parallel batches (initial limit eight), gather results deterministically, and
yield between batches. Preserve caller cancellation and per-file read failures; never
parallelize writes as a side effect of parallelizing reads.

Completeness is explicit. Metadata alone cannot certify a negative, a globally unique
id, or the complete set of inbound references. When a consumer needs such a proof,
perform a content-backed discovery pass over unknown/dirty eligible notes, retaining
compact facts for verified negatives. The first such request may scan everything;
unchanged subsequent requests must reuse that verified inventory. A requested-id miss
also forces the full eligible content fallback required by the GUARD. Retain relevant
note contents/snapshots only where consumers need them, rather than a second permanent
copy of every prose file. Eviction makes an entry unknown again.

Test metadata positive/negative/missing cases, partial matches with hidden duplicates,
unsaved additions/deletions, identity changes, link-only notes, deletion/rename,
modification before metadata update, invalidation during an await, unload/reload,
deterministic ordering, bounded concurrency, cancellation, and failed reads. Keep the
standalone full-scan path available as a differential oracle and conservative fallback.

## Phase navigation

Integrate the reader in `590::readDependencyRecoveryVaultContents`; audit all eight call
sites listed above and preserve their source-content overrides and recovery scope. A
recovery graph needs all relevant prerequisites and dependents, not just the directly
edited tasks. Use the content-backed complete task/relation inventory when needed. Keep
the complete vault path list for basename ambiguity and link-form ranking even when
content reads are narrowed.

Integrate `590::refreshVaultDependencyStage` and both serial fallbacks in
`427-relation-stage-plugin.js`. Preserve the current Tasks Warm and relation-index
paths, modal generations, yields, selected rows, query, CURRENT rows, ordering, and
zero-read search behavior. Snapshot each selected note once per generation; re-overlay
live buffers before publication. Do not make a Warm-empty Tasks cache itself trigger a
gratuitous scan; apply unresolved-identity fallback at the consumer that needs it.

Extend the existing dependency writer, stage stale-guard, mirror, Blocks, project, and
relation tests with optimized/full-scan byte comparisons. Exercise the shared recovery
helper through every caller family. Preserve preimage refusals, one transaction per
gesture, cursor placement, and no writes on picker dismissal. Include a stale-metadata
content-only target, a second hidden duplicate, archived prerequisites, and a reference
in a note with no tasks.

Tighten `scripts/test-navigation-dependencies-stage-performance.cjs`: on a verified warm
inventory, unrelated notes cause zero body reads; one dirty candidate causes one
discovery read, apart from explicitly counted write preflights; reads are bounded and
concurrent; typing a search causes no reads; cancellation stops further batches. Record
timing deltas and lower the existing timing ceilings only from measured stable results.
Do not replace correctness assertions with a timing-only success condition.

## Phase cycler

Integrate the reader in:

- `120`: `findAmbiguousDependencyIds`, `propagateDependencyBlockIds`, and
  `findDependencyIdentityCollisions`.
- `130`: cold `recoverBlockedDependentsNow` and `mutateTaskBlockReferences` discovery.
- `135`: candidate reads in `buildSuccessorPool` and `readSuccessorColdDocuments`.

Reuse the existing Warm Tasks pool and `readSuccessorNoteText` open-buffer semantics.
Preserve caller-supplied linker restrictions. Full-fan-out and uniqueness checks must
include unknown/dirty notes, even when another candidate matched. Invalidate the
existing origin-keyed ambiguity memo when identities elsewhere change; an unchanged
origin is not sufficient to reuse a global uniqueness result.

Keep read failure behavior specific to each operation: ambiguity preflight remains
unsafe on an unreadable relevant note, recovery still reports failures, and incomplete
successor discovery never masquerades as complete. Preserve project policies, selected
offer revalidation, stamps, line endings, cursor behavior, and existing sequential
write/preimage handling.

Extend dependency, successor, offer, and reference-mutation tests using the same
candidate fixtures and full-scan oracle. Include actual writes with stale metadata in
each of 120/130/135; a partial candidate set; custom legacy ids; duplicate ids in a
second note; archived prerequisites; unsaved inbound links; and a concurrent edit. Add
deterministic read-count/concurrency assertions to `test:perf` and record the
before/after synthetic timings.

## Phase freshness

Extract memo construction from the nearly 1,000-line `230-plugin-freshness-api.js` into
appropriately ordered fragments. Retain per-note task input signatures, adapted rows,
and complete evaluated results. Reuse unchanged note evaluations after a file-local
update; regroup and rebuild public ordering/maps against the current Tasks list so
task-object replacement, fallback line numbers, and duplicate keys stay correct. Never
key validity on array identity, task object identity, or block id alone.

Tasks cache-update currently supplies no dependable path and may mutate the same array
or task objects. On that event, compare immutable snapshots of every relevant task
input, grouped by path, to identify changed notes; a cheap O(task-count) signature pass
is acceptable. The measured requirement is avoiding Markdown parsing and freshness
evaluation for unchanged inputs. Include all inputs consumed by `freshnessRowFromTask`,
lane visibility, dates, status/dependencies, tags, identity, and ordering; ambiguous or
unrepresentable inputs force a conservative rebuild.

Invalidate affected notes on task edits, frontmatter changes, creates, deletes, and
renames. Audit `planTaskIsBlocked`/`planLaneVisible` dependencies on the full task list:
changes to a prerequisite can invalidate dependent notes whose own text is unchanged.
Maintain reverse dependency invalidation, or explicitly detect the affected global
blocking facts and conservatively rebuild when their influence cannot be localized. Day
rollover, relevant configuration/settings changes, and uncertain global state invalidate
all evaluations. Today and snoozed membership changes must invalidate their affected
rows; a full rebuild on their stamp change is an acceptable first version. Clear note
caches and listener state on unload.

Make `freshnessQueue`, `freshnessCounts`, and `freshnessCollectLints` accept/reuse a
precomputed evaluation aligned with each row, retaining their current public call
signatures or compatible optional arguments. Do not cache only the abbreviated
lookup-map result: queue/decay/count/lint fields need the full evaluation. Aggregate and
sort cached contributions globally as required. Preserve config lint order, unambiguous
lookup maps, rank O(1), reload events, and tasks-only refresh suppression.

Differential tests compare incremental snapshots and public freshness APIs with a forced
full rebuild after edits, same-array and same-object changes, object replacement,
insertion/reordering, deletion/rename, duplicate ids, frontmatter changes, cross-note
dependency changes, Today/snoozed changes, config changes, midnight, and unavailable
Tasks. Cover existing recurring, stages, unblocked, and decay fixtures. A large
many-note fixture must show zero row adaptation/evaluation on a no-change read and work
proportional to the affected notes after a local change, including queue/count/lint
construction. Record first-use and steady-state median/p95 and add the work-count
regression to the package test lists.

## Phase evidence and landing

Each implementation phase registers new tests in `package.json`, runs `npm run build`,
`npm test`, and `npm run validate`, and deploys with `bob plugins sync` per the repo's
instructions. Preserve concurrent work from the startup and editor phases. Follow the
documented deploy-conflict workflow; do not force another checkout's deployed build. If
documentation or generated inventory changes, read the applicable docs memory and run
`npm run docs:gen` and `npm run docs:check` with the current bob-cli checkout provided
through `BOB_CLI_DIR`. Do not change bob-cli versions or its changelog.

The evidence phase reruns all integrated gates and the baseline dependency operation
with the same harness, configuration, and frozen input for A/B. Require the same final
synthetic note bytes and report first-use, steady-state median/p95, body-read counts,
freshness adaptation/evaluation counts, CPU attribution, and Long Tasks. Run at least
ten steady-state samples after three warmups. Attribute concurrent source changes
explicitly; unrelated plugin improvements are not evidence for these scans.

Publish sanitized JSON/Markdown artifacts and put their references, exact argv, SHAs,
host, counts, measurements, and test/deploy results on the bead. Try Mac measurements
best-effort only after reading `tailnet.md`; athena evidence is sufficient when the Mac
is unavailable. Do not publish raw profiles or private note names/content. Keep Dataview
pills enabled. Tighten relevant performance ceilings from measured results; do not
loosen bundle or CPU budgets to conceal regressions.

Acceptance requires byte-equivalent gesture outcomes, all stale-metadata guards,
candidate-proportional warm reads, unchanged-note freshness reuse, and the required
real-Obsidian comparison. Report any latency target missed with its cause. A check
failure reproduced identically on the clean base is recorded as `PROPOSED FOLLOW-UP:` on
the assigned phase bead, citing an existing task if known, and does not leave an
otherwise completed phase open. Workers never create task beads.

Each child worker runs `sase bead epic-symbols <its-bead>` before closing only its own
bead; resolve symbols or re-key them to a still-open owner. The evidence worker leaves
ancestor closure to the child epic land agent. That land agent verifies every child,
checks `sase bead epic-symbols bob-cli-s9.16`, records the complete verification and
artifact references, and closes this child epic and `bob-cli-s9.16` under its landing
authorization. It must leave `bob-cli-s9` open. Follow `/sase_final` for every ending
turn and `/sase_monitor` for long-running commands.
