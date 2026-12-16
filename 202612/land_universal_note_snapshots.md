---
tier: tale
size: medium
title:
  "Land universal note snapshots: finish five epic-caused gaps, then close bob-cli-z0"
goal:
  A section-limited print never stands in for a full reading copy. Track and record
  surfaces say how much their own target changed. Retry after a failed sheet print
  always either prints or says why not. A generated track page opens as a Track. The
  Prints row never claims "unchanged" from a stale cache. Epic bob-cli-z0 is then closed
  and its plan marked done.
proposed_by: bbugyi200.athena.bob-cli-z0.land
proposed_with: claude/opus
bead: bob-cli-z0
status: done
---

- **PARENT:**
  [202612/universal_note_snapshots.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/universal_note_snapshots.md)
- **BEAD:**
  [bob-cli-z0](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-z0/README.md)
- **AGENTS:**
  - [bbugyi200.athena.bob-cli-z0.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-z0.land.md)
- **COMMITS:**
  - [aa9b042](https://github.com/bobs-org/bob-plugins/commit/aa9b04214c9c27005fb85f938aa74c2c6b51a421)
    — feat(ledger-tools): land universal snapshots tale (chips, headers, retry, species,
    prints)

# Land universal note snapshots

Epic `bob-cli-z0` (plan `plan:202612/universal_note_snapshots.md`) shipped all 16
phases: `bob snapshots keep|list|show|diff|recover|check`, keep-first `bob ref create`,
the shared SnapshotService, the universal `gs` sheet, the Snapshots cabinet, and the
version sheet. Its land agent verified every phase. It also fixed the epic's flaky
`queued_names` test, removed stale phase-staging `allow(dead_code)` markers, and filed
every distinct follow-up as a task (see the epic's lander triage note). Five problems
the epic itself caused are still open. This tale finishes them, then closes the epic.

Governing decisions (read with `sase memory read decisions:<keyword> -r "<why>"`):
`decisions:note-snapshots-freeze-the-print-source-set`,
`decisions:prose-snapshots-are-archive-first`,
`decisions:snapshots-top-the-cabinet-stack`,
`decisions:cabinets-absorb-catalogs-at-render-time`,
`decisions:reference-sources-are-preserved-write-once`, and
`decisions:bob-cli-releases-ride-a-daily-train`. Every change here is additive: no `!`,
and never edit the `Cargo.toml` version or `CHANGELOG.md`. Prose wire contracts and
`bob prose …` output stay byte-identical.

Before you start, read `cli_rules.md` and `docs.md` with `/sase_memory_read`. Open
`bob-plugins` with `/sase_repo` and follow its `AGENTS.md`/`CLAUDE.md`: edit `src/`
fragments, never generated `main.js`; keep each fragment ≤ 1000 lines; run
`npm run build`, `npm test`, `npm run docs:check`; bump the manifest; then run
`bob plugins sync` (never `-F`; follow its overwrite-refusal procedure).

## 1. A section-limited print is not a full reading copy (bob-cli + bob-plugins)

From `bob-cli-z0.7` note #3. `bob ref create NOTE -S <section>` prints only some album
groups, but `source_note_options` (`src/native/highlights_ref/create.rs`,
`fn source_note_options`, ~line 353) records only `closed`, `plain` and `show_hidden`.
The partial print therefore joins its version as a default-options reading copy. A later
`gs` or `bob snapshots keep` then reports `exists` and will not print the full copy
without `-a`.

- Record each `-S` selection as a `section:<name>` entry in `source_note_options`,
  keeping the list sorted and deduplicated (names exactly as the user passed them after
  the existing `-S` normalization). Default prints stay byte-identical, with the field
  absent.
- `reading_copy` dedupe (`src/native/snapshots/reading_copy.rs`,
  `src/native/snapshots/readings.rs` `queued_copy`) already compares the sorted options
  list. Confirm a sectioned copy no longer matches a default keep or print. Never treat
  a sectioned copy as satisfying the unchanged-target rule
  (`drift::unchanged_target_run`).
- bob-plugins `241toa-plugin-cabinet-snapshots-subjects.js`
  (`CABINET_SNAPSHOTS_OPTION_WORDS`, reading chip text ~line 219) renders unknown
  options raw. Show `section:Intro` as a readable chip word, for example `§ Intro`.
  Apply the same wording anywhere else reading options are named (Snapshot sheet, Ref
  Card Printed-from strip), if they name options.
- Tests: a CLI or unit test showing that `ref create -S` records `section:` options, and
  that a following `snapshots keep -w` on the same version prints a full copy instead of
  `exists`. Add a plugin unit test for the chip word.
- Docs: `docs/snapshots.md` (Reading copies, options) and `docs/highlights-create.md`
  (`source_note_options`).

## 2. Per-target members and measure for track and record surfaces (bob-cli + bob-plugins)

From `bob-cli-z0.6` note #4 and `bob-cli-z0.14` note #1. The plan's eligibility table
gives each target its own measure: Track → records in the track, Record → words. Track
and record card headers should read `Close · 1 edited since v6`. Today
`live.targets{route}` (`src/native/snapshots/drift.rs`, `TargetDrift`) carries only
`changed` and `unchanged_since`. Version and reading rows carry only the album-wide
measure (76 records, not the 9 in Close).

- Additive `snapshots_v1` JSON:
  - `live.targets{route}` gains `members` (added/edited/removed/moved, counted only
    within that target's scope, against the latest version) and `measure` (`unit`,
    `value`; for a track, records in its scope; for a record, its words; for the album,
    the album measure).
  - Each `readings[]` entry of an album-family version gains the target-scoped `measure`
    at that version.
  - Reuse `drift.rs` `Scopes` (per-version content sets from each version's own edition)
    and `measure.rs`. Don't fork the counters.
  - Single-note subjects either omit the new fields or mirror the subject values; pick
    one and document it.
- Budgets: keep vault-wide `bob snapshots list -f json` within the epic's ≤ 150 ms p95,
  and `list sase_blog_zettel -f json` with drift within ≤ 200 ms p95 (release, read-only
  on `~/bob`). Record both numbers.
- bob-plugins: `241toa` `cabinetSnapshotsTargetSummary` renders
  `Close · 1 edited since v6` (or `Close unchanged since v6`). Filtered Track/Record
  rows show the target measure. The Snapshot sheet's Prints row (`241trb`
  `noteSnapshotSheetTargetDrift`) uses the per-target counts. Keep the track card's
  paint key target-only, so an unrelated sibling edit still never repaints the Close
  card.
- Tests: a bob-cli unit test that a sibling edit leaves `live.targets[track]` with
  `members` all zero and `changed: false`, while an in-scope edit reports `edited: 1`.
  Plugin tests on a captured fixture for both header forms and the filtered-row measure.
- Docs: `docs/snapshots.md` JSON section; plugin `docs/cabinets.md`,
  `docs/track-card.md`, `docs/record-card.md` where they describe the header.

## 3. Retry after a failed sheet print always prints or says why (bob-plugins)

From `bob-cli-z0.16` note #4. After a forced XeLaTeX failure, the first Retry click
silently did nothing; a retry 400 ms later worked. In
`241tnc-plugin-snapshot-service-writes.js` (~lines 377–382, 487), the version's printing
mark is released only after `snapshotServiceRefreshNow("keep")` resolves. Meanwhile
`241tt` `proseSnapshotSheetPrint` (~line 390) returns `{ ok: false, code: "busy" }` for
a marked version, and the toast's Retry button (~line 352) discards that result.

- Release the printing mark as soon as bob's command has exited with a failed reading
  (no print is running any more), then refresh. Any remaining `busy` answer from Retry
  must show a Notice and keep a working Retry, never a silent no-op.
- Test: a unit test that drives keep → failed reading → immediate Retry and asserts that
  a second print is requested (or a busy notice is shown). Do not cover only the
  delayed-retry path.

## 4. A generated track page opens as a Track on cold open (bob-plugins)

From `bob-cli-z0.16` note #3. On a fresh profile, `gs` on
`sase_blog_zettel/tracks/section/close.md`, before Obsidian indexed its frontmatter,
showed species `record` titled `close`. `241trb` `noteSnapshotSheetSpeciesFromBob` maps
any non-album page of an album subject that is not yet known as a track to `record`.

- Classify the page as a track whenever bob's subject is an album and the note lives
  under that album's track tree (`<album stem>/tracks/…`, the layout `bob albums sync`
  writes), whatever the metadata cache says. Re-derive the badge and title once metadata
  arrives, if the sheet is still open.
- Test: the species model with an empty metadata cache for a `tracks/` page returns
  `track`; a record page directly under `<album>/` stays `record`.

## 5. The Prints row never claims "unchanged" from a stale cache (bob-plugins)

From `bob-cli-z0.16` note #5 (display half). While a service refresh is pending after an
edit, the sheet's Prints row can still say `Close · unchanged since v6`, read from the
cached list (`241trb` `noteSnapshotSheetTargetDrift`). The fresh keep preview meanwhile
correctly offers a new print.

- When the cached list predates the latest edit or the preview (or a refresh is
  pending), show no drift claim, or a neutral "checking…", rather than "unchanged".
  Repaint the row when the refresh lands. The fresh preview's `reading.state` and
  `version.unchanged` win over the cache whenever they disagree.
- Test: a model test with a stale cached `live.targets` saying unchanged and a preview
  saying a new version prints. The row must not say "unchanged".

## 6. Verify

- bob-cli: `just check`, `just docs-gen` (commit any generated diff), `just docs-check`.
- bob-plugins: `npm run build`, `npm test`, `npm run docs:check`. Bump each touched
  plugin's manifest, then `bob plugins sync`.
- Record the budget numbers from step 2 in the epic's close note.

## 7. Close out epic bob-cli-z0 (final step)

This tale is the epic's landing. Finish it in this same turn, after steps 1–6 pass:

1. Run `sase bead epic-symbols bob-cli-z0`. For every listed `--epic-symbol` entry,
   resolve the symbol: wire it up, privatize it, add a non-test pragma, or delete it per
   the Symvision epic-whitelist policy. (At landing time the list was empty.) Never
   re-key to a closed bead.
2. Close the epic: `sase bead close bob-cli-z0 --note "<verification>"`. The note should
   state:
   - all 16 phases were verified against their commits: bob-cli `72ba35417` …
     `edd11bf3c`; bob-plugins `d7234c00`, `671e6343`, `3b532cd4`, `dc005572`,
     `6f216e07`;
   - the lander fixed the `queued_names` flake and the stale `allow(dead_code)` markers;
   - post-epic drift was reviewed: the agents, capture `%o:<tag>` and req birth-minute
     commits do not touch snapshots, vault Git or note walkers;
   - the follow-up triage outcome: tasks `bob-cli-zk` … `bob-cli-103`, a +1 on
     `bob-cli-zc`, a DISCOVERED ISSUE on `bob-cli-87`, plus declined-as-resolved items;
   - what this tale fixed, with its tests and budget numbers.

   Never pass `--force` merely to make the close succeed. If the close names unfinished
   phases or leftover epic symbols, finish them and close again.

3. Run `just symvision` if the recipe exists. At landing time it did not; if it still
   does not, say so in the close note and skip it.
4. Set `status: done` in the frontmatter of
   `sase/repos/plans/202612/universal_note_snapshots.md` (the PLAN path shown by
   `sase bead read bob-cli-z0`). It currently says `status: wip`.
5. `bob-cli-z0` has no `parent_bead`, so nothing above it needs closing.
