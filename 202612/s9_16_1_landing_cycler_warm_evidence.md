---
tier: tale
size: medium
title:
  Finish dependency-gesture landing - cycler cold fallback, honest warm-read evidence,
  and closeout
goal:
  The cycler cold fallback no longer re-scans through the warm reader, the synthetic
  benchmark proves candidate-proportional warm reads for navigation and cycler with real
  invalidation events, and epic bob-cli-s9.16.1 and its parent phase bob-cli-s9.16 are
  closed.
proposed_by: bbugyi200.athena.bob-cli-s9.16.1.land
proposed_with: claude/opus
bead: bob-cli-s9.16.1
status: done
---

- **PARENT:**
  [202612/dependency_gestures_incremental_freshness.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/dependency_gestures_incremental_freshness.md)
- **BEAD:**
  [bob-cli-s9.16.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-s9/bob-cli-s9.16.1.md)
- **AGENTS:**
  - [bbugyi200.athena.bob-cli-s9.16.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.16.1.land.md)
- **COMMITS:**
  - [7af8173](https://github.com/bobs-org/bob-plugins/commit/7af8173983bd7920f33e4f014d76b8cf8e0962ca)
    — fix(cycler): preserve warm discovery after superseded scans

# Finish the bob-cli-s9.16.1 landing

The land agent for epic `bob-cli-s9.16.1`, "Dependency gestures and incremental
freshness", verified all six phases. It found four remaining issues that the epic itself
caused. This tale fixes them and then performs the epic's closeout. Nothing resumes this
landing after you finish, so the closeout section is required work, not optional.

Read the epic's audit note first:
`sase bead read bob-cli-s9.16.1 -r "Need the land audit note and plan path"`. The last
note, "LAND AUDIT", has the evidence. The epic plan is
`plan:202612/dependency_gestures_incremental_freshness.md`; the PLAN path is printed by
`sase bead read`.

All code changes are in the linked **bob-plugins** repository. Open it with `/sase_repo`
(`sase repo open bob-plugins -r "<reason>"`), read its `AGENTS.md`, and use the printed
path. Edit `src/` fragments only, never generated `main.js`. Run `npm run build`, and
keep every hand-edited fragment at or below 1000 lines. The navigation twin
`plugins/bob-navigation-hotkeys/src/089-warm-candidate-reader-twin.js` and the cycler
twin `plugins/task-status-cycler/src/095-warm-candidate-reader-twin.js` must stay
byte-identical; `scripts/test-warm-candidate-reader-twins.cjs` enforces this. Do not
edit bob-cli versions or `CHANGELOG.md`
(`decisions:bob-cli-releases-ride-a-daily-train`).

## Governing decisions

- `decisions:task-deps-are-depends-on-links`: managed Depends-On links stay the
  authority. Successor and recovery discovery must keep finding every dependent of a
  closed prerequisite, including dependents that appear in content but not in stale
  metadata or the Tasks cache.
- `decisions:unblocked-tasks-are-offered` and
  `decisions:unblocked-tasks-resurface-as-ticklers`: successor offers and recovery
  stamps must not change. This tale changes how discovery reads notes and what the
  benchmark measures. It changes no writes.

## Background

- `TaskStatusCyclerSuccessorsMixin.buildSuccessorPool` (`135-plugin-successors.js`) is
  the cycler's warm entry point. It calls `getDependencyCandidateInventory` and returns
  `{ warm: true }` only when the inventory is complete and current. Every caller runs
  `readSuccessorColdDocuments` only when `pool.warm` is false: see
  `137-plugin-successor-project.js` (two sites),
  `137a-successor-offer-close-integration.js`, and `137b-successor-offer-close-api.js`.
- Commit `ecefecbd` made `readSuccessorColdDocuments` call the inventory again with
  `includeContents: true` before its legacy loop. That call re-reads and re-parses every
  eligible note, because it skips verified facts when `includeContents` is set. It also
  yields with `setTimeout` between batches of 8. When the pass is incomplete, the legacy
  loop then reads everything a third time. In the synthetic benchmark the cold scan went
  from 0.95 ms to 170 ms median.
- `scripts/dependency-gestures-incremental-benchmark.cjs` measures the cycler only
  through `readSuccessorColdDocuments`. Its `oneNoteChanges` phase edits the stub store
  (navigation) or calls `vault.modify` on a harness vault that emits no event (cycler).
  No reader is invalidated, so the navigation `oneNoteChanges` result of 0 body reads,
  which `7f8543e7` pinned in the smoke test, is an artifact. One changed note should
  cost one read. The cycler phase's required read-count and concurrency assertions in
  `test:perf` were never added.
- Navigation's `readDependencyRecoveryVaultContentsFromWarm`
  (`589-navigation-warm-integration.js`) retries once when a pass is superseded, meaning
  any vault or metadata change landed mid-pass. The cycler's
  `getDependencyCandidateInventory` (`120-plugin-dependency-ids.js`) does not retry. A
  superseded first pass therefore sends every cycler consumer to its full legacy scan:
  successor pool, ambiguity preflight, propagation, and reference paths.

## Work

### 1. Restore the cycler cold fallback

In `plugins/task-status-cycler/src/135-plugin-successors.js`, remove the inventory
detour from `readSuccessorColdDocuments`. That is the `explicitSources` construction and
the whole `getDependencyCandidateInventory({ includeContents: true })` block. The method
returns to its pre-`ecefecbd` behavior: open editor buffers first, then
`vault.cachedRead`, then `vault.read`, with the same `complete` accounting, `cache`
fill, and excluded-path filter (compare
`git show ecefecbd^:plugins/task-status-cycler/src/135-plugin-successors.js`). It
remains the conservative fallback and the full-scan differential oracle the epic plan
requires. Do not add new reads, parallelism, or writes there.

`includeContents` then has no caller. Remove it from both twin fragments with an
identical edit: the option, `stagedContents`, `publishedContents`, the `contents` result
keys, and the `includeContents ||` term in the queue filter. Restore the queue filter to
`!overlay.has(path) && (!facts.has(path) || dirty.has(path))`. Remove the pass-through
in `getDependencyCandidateInventory` and the reader test "cold consumers can borrow
bodies without caching prose" in `scripts/test-warm-candidate-reader.cjs`. Update any
cycler test that depended on the detour; each assertion about the documents a cold
fallback returns must still hold.

### 2. Retry a superseded cycler inventory once

In `getDependencyCandidateInventory` (`120-plugin-dependency-ids.js`), if
`reader.ensureContentInventory(...)` returns `superseded: true` and not `aborted: true`,
call it once more. Collect open buffers again and apply the caller's `explicitSources`
last, the same order as the first call. Then return the second result. Never retry more
than once. Consumers already compare `reader.generation` against `inventory.generation`,
so leave those guards in place.

Add a focused test in `scripts/test-task-status-cycler-dependencies.cjs` using the
in-memory harness. Invalidate one note through the reader while the first pass's read is
in flight; a wrapped `cachedRead` that fires the vault modify event once works. Then
assert that `buildSuccessorPool` still returns `warm: true` with the correct dependent,
and that the legacy full scan did not run: total body reads must be below two full vault
passes plus the candidate reads.

### 3. Make the synthetic benchmark measure the real paths

Edit `scripts/dependency-gestures-incremental-benchmark.cjs` and its smoke test
`scripts/test-dependency-gestures-incremental-benchmark.cjs`. The smoke test is in
`test:perf`.

- **Invalidate through events.** In `oneNoteChanges`, deliver the change the way
  Obsidian does: through the vault `modify` event that the readers subscribe to in
  `attach`. If a harness vault has no `on`/`offref`, give the benchmark's wrapper a
  minimal emitter before the first access, so the reader really subscribes. Then trigger
  `modify` for the changed file after updating its text. Do not call reader internals or
  private test hooks to fake the invalidation.
- **Cycler warm path.** Replace the cycler rows with the production composite that
  callers run. For a closed prerequisite in the connected graph, for example
  `closedTaskIds = new Set(["Owner__owner"])`, so that `Dependent.md` is the candidate:
  `pool = await plugin.buildSuccessorPool(closedTaskIds, {}, new Map())`, then
  `readSuccessorColdDocuments({}, new Map())` only when `!pool.warm`. Keep the cold
  fallback as a separate, clearly labelled row, for example `cyclerColdFallback`, that
  calls `readSuccessorColdDocuments` directly. The report must not present the cold
  fallback as the cycler gesture path. Update `markdownReport` and the system list. If
  the report shape changes, bump `schemaVersion`.
- **Smoke assertions**, on the existing 24-unrelated-note fixture, where 27 notes are
  eligible:
  - Navigation `oneNoteChanges.bodyReads.max === 1`, replacing the pinned 0.
    `repeatAccess` stays 0, and `firstAccess` stays at its current value.
  - Cycler warm `firstAccess` reads every eligible note once, with
    `peakConcurrentReads` > 1 and ≤ 8.
  - Cycler warm `repeatAccess` reads only the candidate notes. Pin the exact small
    number, which should be the one dependent note read for block-ID minting, and assert
    the pool was warm.
  - Cycler warm `oneNoteChanges` equals the repeat count plus exactly 1.
  - `cyclerColdFallback` reads all 27 notes with peak concurrency 1, as before the epic.
  - Keep the freshness assertions as they are.
- Update the benchmark paragraph in the bob-plugins `docs/develop/validation.md`, near
  "`npm run benchmark:dependency-gestures`". It currently says the benchmark drives "the
  cycler successor cold read". Say instead that it drives the cycler's warm successor
  discovery plus a separate cold-fallback row, and that one-note changes arrive as vault
  modify events. Keep the edit word-neutral or shorter: that page already triggers an
  over-budget lint warning, tracked on `bob-cli-s9`.

### 4. Gates, deploy, and evidence

In the bob-plugins checkout:

1. Run `npm ci` if `node_modules` is missing or older than `package-lock.json`. The
   linked checkout may have none, and two test files need `@codemirror/state`. This is
   recorded on `bob-cli-s9.15.1`; it is not this tale's defect.
2. Run `npm run build`, `npm test`, and `npm run validate`. If a failure also reproduces
   on a clean tree at the starting SHA, record it; otherwise fix it. Known flake
   `bob-cli-3w`, the ranker CPU clock, may fail under full-suite load; confirm it with
   an isolated rerun.
3. Run `npm run docs:gen` and `npm run docs:check` with `BOB_CLI_DIR` pointing at the
   current bob-cli checkout. `docs:check` currently fails only on bob-cli
   `docs/reference/glossary.md` generated drift from `e8349148`, which is recorded on
   `bob-cli-sd` and is not this tale's to fix. Any other docs failure is yours.
4. Run `bob plugins sync`. If it refuses an overwrite, follow `AGENTS.md` and
   `docs/develop/deployment.md` exactly; never pass `-F` on your own.
5. Run
   `node scripts/dependency-gestures-incremental-benchmark.cjs --samples 10 --output <tmp>/synthetic-landing.json`.
   Use `/sase_monitor` if it may run long. Publish the sanitized JSON and Markdown with
   `sase artifact create ... --bead bob-cli-s9.16.1`.
6. Add a `sase bead note bob-cli-s9.16.1` with:
   - the bob-plugins SHA and the exact argv;
   - the new cycler warm `firstAccess`, `repeatAccess`, and `oneNoteChanges` reads, peak
     concurrency, and median/p95;
   - the cold-fallback median against the 170 ms it was before this fix and the 0.95 ms
     baseline;
   - the navigation `oneNoteChanges` read count;
   - the artifact refs and the gate and deploy results.

No real-Obsidian rerun is required. These changes touch only the cycler's cold fallback,
a retry on a superseded pass, and test or benchmark code. Neither of the first two runs
in the profiled `dependency_edit` gesture when the inventory completes. The epic's
frozen-input A/B evidence is already on `bob-cli-s9.16.1.6`.

## Closeout (final step: required)

Do this in the same turn as the code. It needs no SHA, push, or CI result from this
work.

1. Run `sase bead epic-symbols bob-cli-s9.16.1`. For every listed `--epic-symbol` entry,
   resolve the symbol per the Symvision epic-whitelist policy: wire it up, privatize it,
   add a non-test pragma, or delete it. Re-key a Justfile line to a still-open bead only
   when that bead genuinely still needs the exemption. As of landing review there were
   no entries.
2. Close the epic: `sase bead close bob-cli-s9.16.1 --note "<verification>"`. The note
   must summarize:
   - the land audit, which is the epic's LAND AUDIT note;
   - this tale's fixes;
   - the gate, deploy, and benchmark results with artifact refs;
   - the follow-up triage outcomes from the LAND AUDIT note: DISCOVERED ISSUE notes on
     `bob-cli-s9.15.1`, `bob-cli-s9`, and `bob-cli-sd`; a +1 on `bob-cli-3w`; no new
     tasks.

   Never use `--force` to make the close succeed. If the close is refused for leftover
   `--epic-symbol` entries, finish that cleanup and close again.

3. Run `just symvision` in bob-cli if that recipe exists, and confirm the whitelist is
   clean. If it does not exist, say so in your final response.
4. Set `status: done` in the frontmatter of the epic's plan file,
   `202612/dependency_gestures_incremental_freshness.md`, at the PLAN path that
   `sase bead read bob-cli-s9.16.1` prints. It is currently `status: wip`.
5. The epic's `parent_bead` is the **phase** `bob-cli-s9.16`, "Dependency gestures and
   the freshness memo", inside epic `bob-cli-s9`. Read it with
   `sase bead read bob-cli-s9.16 -r "<why>"`. Confirm that this child epic delivered the
   phase's description: warm candidate reads replace the serial full-vault `cachedRead`
   loops in dependency-edit gestures, and the freshness memo recomputes only changed
   files. Confirm also that its GUARD note #1 is satisfied: a stale-metadata
   content-only target still writes through navigation and cycler 120/130/135, as
   covered by `test-navigation-warm-integration.cjs`,
   `test-task-status-cycler-dependencies.cjs`, and
   `test-task-status-cycler-successor-wiring.cjs`. Run
   `sase bead epic-symbols bob-cli-s9.16` and resolve any entries the same way. Then
   close only that phase: `sase bead close bob-cli-s9.16 --note "<what you verified>"`.
   **Leave `bob-cli-s9` open**; its own land agent owns it.
