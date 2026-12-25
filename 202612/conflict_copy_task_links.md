---
tier: tale
title: Never show task links to sync conflict copies
goal:
  No task chip, relation row, count, or picker in Obsidian links to, counts, or resolves
  an ID to a task in a `_conflicts/` copy.
size: medium
proposed_by: bbugyi200.apollo.bob-cli-16i--review
proposed_with: codex/gpt-6.3-astra
bead: bob-cli-16i
create_time: 2026-12-25 08:05:35
status: wip
---

- **BEAD:**
  [bob-cli-16i](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-16i/README.md)

# Never show task links to sync conflict copies

Task bead: `bob-cli-16i` (Bob task `bob.md#^fix-task-links`).

## Problem

In `sase.md`, the `🧱 blocks` row under "Meet Skydive" shows three chips and `frees 3`.
Only the first is real. The other two open
`_conflicts/sase.kellys-macbook-pro-local-2026-12-21T165803-0500.md` and
`…-2026-12-22T093208-0500.md`, the copies that vault-sync saved after a merge.

The stored line is correct: `- 🧱 **BLOCKS:** [[#^try-skydive]]`. The extra chips are
added when Obsidian draws the row.

## Cause

A conflict copy is a full copy of a note, so its tasks repeat the live tasks' block IDs
and `[id::]` / `[dependsOn::]` fields. Obsidian's Tasks plugin indexes those copies, and
two of our plugins read its cache, or walk the vault, without skipping `_conflicts/`.

Feeding the real rows of `sase.md` and its two copies to the built `blocksChipModel`
gives the three chips and `frees 3`. Without the copies it gives one chip and `frees 1`.
Separate in-memory fixtures against the built plugins reproduced a relation and a
mention from a copy in `linkedFrom()`, a duplicate Blocks CURRENT row, and a copy
winning an ID lookup in a third note.

| Where (linked repo `bob-plugins`)                                                                                                                           | What leaks                                                                                                                                                                                         |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| ledger-tools `planBlockTasks` (`340-dashboard-views-and-plan-block.js`)                                                                                     | Feeds the shared task memo. BLOCKS chips and `frees N` gain copies. An open twin in a copy can also hide a 🔑, because `blocksLastBlocker` finds prerequisites by ID across all rows               |
| ledger-tools relation index (`171-relation-index-lifecycle.js`)                                                                                             | `relationIndexPrefilter` and the live file events accept copies. A copy that links to a task in another note adds a LINKED FROM or mention chip there                                              |
| nav `readStageTasksCache`, `collectStageBufferNotes`, `refreshVaultDependencyStage` (`590`), both scans in `427`, `navigationWarmListEligiblePaths` (`589`) | The Blocks stage's CURRENT rows, the ID lookup, and the cycle and "waits on" counts read copies. In `registerStageCacheRecords` the first row wins an ID, so a copy can take it from the live task |

Already correct, so leave them alone:

- bob-cli. Its hooks, capture, and query scans use
  `is_always_excluded_note_directory_name`, and no stored line in the vault links to a
  copy.
- task-status-cycler, through `isExcludedSuccessorVaultPath`.
- The task pickers in block-id-prompt and nav's link picker.
- Nav's stage RESULTS and its recovery index.

## The rule

**A task in a conflict copy is not a live task.** Nothing outside the copy links to it,
counts it, or resolves an ID to it. Inside an open copy, the dependency and relation
rows stay plain Markdown, as in the Conflict Card's Compare view.

"Conflict copy" means a path with an exact `_conflicts` segment. That is what nav's
`isConflictsNotePath` tests, so `notes/my_conflicts.md` is still a normal note.

This does not change how conflicts are reported, answered, or kept
(`decisions:conflicts-stay-lit-until-answered`, `decisions:sync-merges-task-blocks`),
and the Depends-On line stays the source of truth
(`decisions:task-deps-are-depends-on-links`).

## Changes in `bob-plugins`

Open the repo with `/sase_repo` and read its `AGENTS.md`. Edit `src/` fragments only,
then run `npm run build`. A fragment may not pass 1000 lines: `340` has 978, `590` has
977, and `171` has 955.

### 1. ledger-tools: filter the task feed once

Add a small fragment (for example `339a-conflict-copies.js`, listed before `340` in
`fragments.json`) with:

- `isConflictsNotePath(path)`, with the same meaning as nav's.
- `tasksOutsideConflicts(tasks)`, which drops rows whose `planTaskPath` is a copy.

`planBlockTasks` returns the filtered list. That one call feeds the memo, BLOCKS and
Depends-On chips, frees marks, keep-moving marks, blocked marks, and the lane counts, so
do not add a filter to each of them. Two requirements:

- **Stable identity.** Several caches compare `memo.tasks === tasks`. Keep the original
  task objects in order and return the original array when it holds no copy. Cache both
  outcomes in a `WeakMap` keyed by the original array so per-task calls stay O(1) on a
  hit. Recheck on length changes and invalidate at the start of the existing
  `obsidian-tasks-plugin:cache-update` handler in `170-plugin-lifecycle.js`, before
  rebuilding the memo. The plugin supports refilling the same array, even at the same
  length.
- **Unavailable stays `null`.** Do not turn a missing Tasks plugin into an empty list.

### 2. ledger-tools: keep copies out of the relation index

Add one predicate, "Markdown and not a conflict copy", and use it in place of
`relationIndexIsMarkdownFile` at its four call sites: the prefilter, both scheduled
reads, and the metadata `changed` handler. `relationIndexActiveEditor` also returns
`null` for a copy, so an open copy is not overlaid. Renaming a note into `_conflicts/`
must still remove it from the index, and renaming it out must add it. Recheck the file
in `scanChunk` before reading it. A queued file's path can change after the startup
prefilter.

Return `[]` from `relationIndexScanMentions` for a copy. It parses its caller's text
directly, bypassing file admission. Treat a destination under `_conflicts/` as
unresolved in `relationIndexResolvePath` so cached block metadata alone cannot make it a
live target.

### 3. ledger-tools: plain rows inside a copy

`dependencyChipModelForLine`, `blocksChipModelForLine`, and `relationChipModelForLine`
return `null` when the source path is a copy. Without this, a Depends-On row in an open
copy would say "not a task", because its own tasks are no longer in the memo. Reading
view's `renderDependencyChipsIn` (`280`) calls `dependencyChipModelForDomLinks`
directly. Skip copy sources there too, before decorating any anchors or hiding the
label. BLOCKS and relations already use the line models in both views.

### 4. nav: keep copies out of the stages

Use the existing `isConflictsNotePath` in:

- `readStageTasksCache`: drop the rows after normalizing. The Task Card reads this too.
  A Warm cache containing only copies stays ready with zero tasks.
- `collectStageBufferNotes`: skip copies in other tabs. Keep the edited note's explicit
  text for the stage owner and same-note CURRENT links, even inside a copy. RESULTS
  already excludes copies. Preserve the final live owner lookup in
  `readWarmDependencySnapshotsForStage` (`589`), which calls
  `collectStageBufferNotes().get(owner)` after awaiting the inventory. Allow that
  specific owner on this read so an edit during refresh wins over the initial text.
- `refreshVaultDependencyStage` and the two fallback scans in
  `427-relation-stage-plugin.js`: skip copies before reading them.
- `navigationWarmListEligiblePaths` and the full scan in
  `readDependencyRecoveryVaultContents`: change both, because a test requires their
  results to match byte for byte.

Leave `readDependencyVaultFileList` as it is. It supplies paths for link spelling and
daily-note selection. It does not supply task rows.

### 5. Versions

Raise the patch version in the `manifest.json` of `bob-ledger-tools` and
`bob-navigation-hotkeys`. Run `npm run docs:gen` afterward so the generated plugin
inventory matches the manifests for `npm test` and `npm run validate`.

## Tests

Write these first and see them fail on the current build. Go through a plugin instance
with a stubbed `getTasks()` or vault, so the real feed is covered and not only the pure
model.

- `test-ledger-tools-blocks-chips.cjs`
  - The screenshot: a live owner, a live dependent, and two stamped copies of both give
    one chip and `frees 1`, in Live Preview and Reading view.
  - A dependent whose other prerequisite is closed in the live note but open in a copy
    keeps its 🔑.
  - `notes/my_conflicts.md` still counts.
  - Check array identity through `freshnessMemoCaptureInputs().tasks`. An unchanged
    array gives the same filtered result, a replaced one gives a new one, and an array
    without copies comes back unchanged. Refill a mixed array at the same length, fire
    the cache update, and check that only the new live rows remain. With Tasks
    unavailable, expect `null`.
- In the BLOCKS, dependency and relation chip suites, open a copy. Live Preview adds no
  replacement widget. Reading view keeps the original label, separators and anchors
  visible, including a same-note Depends-On target in the metadata cache.
- `test-ledger-tools-frees-marks.cjs`: the ledger's `🔑 N` ignores copies. Use the real
  freshness memo here. The existing `makePlugin` stub replaces it with unfiltered rows.
- `test-ledger-tools-relation-index.cjs`: a copy with a LINKS entry and a text mention
  pointing to different live tasks in another note adds no row after the startup scan, a
  `changed` event, a create, or as the active editor. Use different targets so the
  relation cannot mask the mention. Check `scanMentions` directly and a cached target
  that resolves into a copy. Test renaming in and out, including a rename of the same
  file object between prefilter and chunk read.
- `test-navigation-dependencies-stage-ranker-and-pool.cjs` and
  `test-navigation-blocks-stage-view.cjs`: put the copy first in `getTasks()` and test
  the ID lookup from a third note so an owner buffer cannot win it by construction.
  Blocks CURRENT lists the live dependent once. An open copy in another tab adds
  nothing. Inside a copy, an existing same-note Depends-On link resolves in CURRENT and
  no copy appears in RESULTS. A Warm cache of only copies returns
  `{ ready: true, tasks: [] }`.
- `test-navigation-warm-integration.cjs`: add a copy to the vault fixture. For a live
  owner, the warm and forced full scans still match, omit the copy and never call
  `vault.cachedRead` on it. Force the standalone scans for Depends On, Links to and
  Linked from as well. With a copy as owner, change its buffer during a warm refresh and
  check CURRENT uses the latest text.

Register any new test file in `package.json`.

## Docs

Contracts in this repo (`bob-cli`), following `sase memory read docs.md`:

- `docs/task-dependencies.md`
  - §14.9 Data: state the rule for the reverse index and the 🔑.
  - §7: rows inside a copy stay plain.
  - §6.2: exclude copies from the vault pool. Preserve the edited note's own CURRENT
    links and the existing RESULTS exclusions.
  - New vectors DC13 and BC16. Never renumber.
- `docs/task-relations.md`
  - §11 Startup scan and Updates: copies are never indexed.
  - New vectors LC15 and MN26.
- `docs/conflicts.md`: one sentence under "What counts" saying that the saved copy is a
  record, so its tasks never appear as links, chips, or counts.

In `bob-plugins`, add one line to `docs/task-relations.md` beside the "no longer live"
bullet and one to `docs/blocks-mirrors.md`.

## Check and deploy

1. In `bob-plugins`: `npm ci`, `npm run build`, the focused tests, `npm test`,
   `npm run validate`, and `npm run docs:check`.
2. In `bob-cli`: `just docs-check`. No Rust changes are planned. If any are made, also
   run `sase tool run check`.
3. Repeat the check on real data, read-only, from a script under `$TMPDIR`. Load the
   built ledger-tools bundle with the stubs from `test-ledger-tools-blocks-chips.cjs`,
   and return the task rows of `sase.md` and its copies from `getTasks()`. The row under
   `^ref-meet-skydive` must have one chip and `frees 1`. If that task has changed, use
   another task whose open dependent is repeated in a copy. Never edit vault notes.
4. Deploy with `bob plugins sync` as `docs/develop/deployment.md` describes. If it
   refuses to overwrite another checkout's build, follow "When sync refuses an
   overwrite" there and never pass `-F`. Then `bob plugins list` must show both plugins
   as `synced`.

This deploys to the vault on the machine that runs it. Bryan's Mac gets the build from
its own `bob plugins sync` and an Obsidian reload.

## Close the bead

Record the return, then close it. Give the landed commit with `-e` when there is one, or
use `-n '<reason>'` instead.

```bash
sase bead return bob-cli-16i -o done \
  -s 'Task chips, relation rows, and nav stages no longer read tasks in _conflicts/ copies' \
  -v 'On the Mac run bob plugins sync and reload Obsidian. In sase.md, Meet Skydive shows one blocks chip and "frees 1"' \
  -e <commit SHA>
sase bead close bob-cli-16i --note "<what you verified>"
```

## Out of scope

- Deleting or moving old copies. They are the record of what sync set aside.
- Links that somebody wrote to a copy by hand.
- Renaming a block ID in block-id-prompt collects every note that links to it, with no
  path filter (`collectCandidateReferenceFiles`), so it can also rewrite a link inside a
  saved copy. That is a write, not a link we show. Confirm it, then file it through
  `/sase_new_task`.
- The same plugin's full-vault `readTaskDependencyDocuments` can feed copies to
  `planTaskLinkBlockConsumption`. With a closed live prerequisite and an open twin, a
  read-only fixture produced a promotion edit for the copy. Include this write risk in
  follow-up triage, separate from the picker display fix.
