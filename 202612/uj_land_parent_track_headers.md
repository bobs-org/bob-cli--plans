---
tier: tale
size: small
title:
  "Land bob-cli-uj: parent chapter Track Cards absorb their header, nested real-Obsidian
  acceptance passes, close the epic"
goal:
  Every parent chapter Track Card (populated, all-in-subtracks, and all-empty) absorbs
  its bob-written walk line and `[!track]` callout. The nested real-Obsidian Track Card
  acceptance passes in light and dark on athena. Epic bob-cli-uj is then closed and its
  plan marked done.
proposed_by: bbugyi200.apollo.bob-cli-uj.land
proposed_with: claude/opus
bead: bob-cli-uj
status: done
---

- **PARENT:**
  [202612/album_subtracks.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/album_subtracks.md)
- **BEAD:**
  [bob-cli-uj](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-uj/README.md)
- **AGENTS:**
  - [bbugyi200.apollo.bob-cli-uj.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-uj.land.md)
- **COMMITS:**
  - [e687ed8](https://github.com/bobs-org/bob-plugins/commit/e687ed8d547e841a496bdc4bf58f8b18269fd764)
    — fix(track-card): recognize nested parent chapter headers

# Land bob-cli-uj: parent chapter Track Cards absorb their stored header

## Why this tale exists

All twelve phases of epic `bob-cli-uj` (Album subtracks) are closed, and the bob-cli
side of the epic is verified on master `0343abcc`. Clippy is clean once the land agent
moved uj.6's test-only `group_records` import. `just docs-check` passes. The live pilot
holds 8 subtracks under `sase_blog_zettel`'s `what`.

The land agent then ran the nested real-Obsidian Track Card acceptance that uj.9 added
but could not run (no Obsidian on apollo). It ran on **athena**, which has snap Obsidian
and `xvfb-run`. The run **fails in both light and dark** at `acceptance-root-live-*`. On
every **parent** chapter page the Track Card mounts but never absorbs the stored header,
so the walk line and the `[!track]` callout stay visible under the card. This also
affects the live `sase_blog_zettel/tracks/section/what.md`.

Root cause, reproduced offline with `helpers.trackHeaderRegionPlan` on a bob-synced copy
of the e2e fixture:

- `root.md`, `root/branch.md`, and `root/peer.md` return
  `damage: "the membership sentence is edited"`. Leaf subtracks and flat tracks plan
  correctly.
- In bob-plugins `plugins/bob-ledger-tools/src/249zf0-track-card-header-region.js`,
  `trackHeaderParseClause` requires the clause to end in `<Field> is <Label>`. uj.4's
  writer (bob-cli `src/native/albums/track_render.rs`, around line 197) appends
  ` or nested under it` to the clause on a parent track. A populated parent writes
  `… whose Section is 📚 Root chapter or nested under it.`. An all-empty parent writes
  `… or nested under it lands here. Set `…`.
- `trackHeaderParseTally` rejects the tally fragment `all in subtracks`. The writer's
  `insert_tally_split` puts the split right after the count fragment:
  `N <plural> · <split> · <group fragments…>`. The split is `H here, M in subtracks`
  (already accepted) or `all in subtracks` (rejected, `the [!track] tally is edited`).

Governing decisions: `decisions:album-subtracks-nest-by-choice-parent` (parents render
full chapters; `↑` climbs one level), `decisions:album-tracks-are-stored-projections`
(bob is the only writer of these bytes, so the plugin verifies bob's exact grammar), and
`decisions:cabinets-absorb-catalogs-at-render-time` (the stored callout stays bob's
bytes, and nothing hides without a working card).

## Steps

### 1. Teach the header verifier the parent grammar (bob-plugins)

Open bob-plugins with `/sase_repo` and read its `AGENTS.md`/`CLAUDE.md`. Edit only the
`src/` fragment, never the generated `main.js`.

In `plugins/bob-ledger-tools/src/249zf0-track-card-header-region.js`:

- `trackHeaderParseClause`: after removing the `.` ending, or taking the head of
  `TRACK_HEADER_EMPTY_ENDING`, strip one exact trailing ` or nested under it` before
  matching ` <relation> <label>`. Accept the suffix only with relation `is`. Outlines
  apply to single-value fields only, so `includes … or nested under it` stays rejected.
  Report it in the result, for example `nested: true`. Any other appended text must
  still fail as "edited".
- `trackHeaderParseTally`: accept exactly one split fragment directly after the count
  fragment, either `all in subtracks` or `<H> here, <M> in subtracks`. Prefer an
  explicit pattern for both forms over loosening the generic fragment regex, and keep
  every existing rejection working.
- Keep the fragment at or below 1000 lines. Run `npm run build`.

### 2. Unit coverage with bob's real bytes

In `scripts/test-ledger-tools-track-header-ownership.cjs`, or the nearest Track Card
header test, add region-plan cases built from what bob writes:

- a populated parent (`5 chapters · 2 here, 3 in subtracks` plus
  `… or nested under it.`) with a hub-only walk line, as on a singleton root;
- a nested parent with a sibling ring walk line (`root/branch.md` shape);
- an all-in-subtracks parent (`3 chapters · all in subtracks`);
- an all-empty parent (`No chapters yet` plus `… or nested under it lands here. Set …`);
- negatives: text appended after ` or nested under it`, the suffix with `includes`, and
  a mangled split fragment, all still damaged.

To get exact bytes, build the fixture with `fixtureNotes({ acceptance: true })` from
`scripts/obsidian-track-ui-e2e-lib.cjs`. Run `bob albums sync` in a scratch git vault
that has a bare `origin`, mirroring `ensureGitWorktree` and `bobEnv` in
`scripts/obsidian-track-ui-e2e.cjs`. Use a bob built from current bob-cli master.

Run `npm run build:check`, the focused test files, and `npm run test:unit`. Some
failures are known and unrelated: `test-editor-update-cpu-performance` (task
`bob-cli-um`) and the schema-writer e2e full self-test (task `bob-cli-un`). Note them;
do not fix them here.

### 3. Real-Obsidian nested acceptance on athena (light and dark)

apollo has no Obsidian. athena (`ssh athena`) has `/snap/obsidian/current/app/obsidian`
and `xvfb-run`. Its installed `~/.cargo/bin/bob` is an older release without
`album_subtracks_v1`. Inside the harness, Obsidian runs with `HOME` set to a scratch
directory, so the plugin falls back to `bob` on `PATH`. **Put the new bob first on
`PATH`**, or the card reports the outline as held and the run proves nothing.

1. Build bob from bob-cli master in your workspace (`cargo build --bin bob`; find the
   target directory with `cargo metadata`). Strip it and `scp` it to a fresh scratch
   directory under athena's `/tmp`.
2. `git archive` the bob-plugins HEAD containing your fix, copy it to the same athena
   scratch directory, and extract it. No `npm ci` is needed for the e2e runner.
3. Run on athena from the extracted plugins tree:

   ```sh
   export PATH=<scratch>:$PATH
   for theme in light dark; do
     BOB_BIN=<scratch>/bob xvfb-run -a node --experimental-websocket \
       scripts/obsidian-track-ui-e2e.cjs -e /snap/obsidian/current/app/obsidian \
       --suite acceptance --theme $theme \
       -r <scratch>/report-$theme.json -o <scratch>/shots-$theme
   done
   ```

   Also run the default (all-suites) invocation once in light, so `ownership` and
   `floor` confirm flat headers are unchanged.

4. The first run stopped at its first failure, so the later nested checks (Reading view,
   ancestor crumbs, sub-tab depth, nested Records cabinet, Tracks choice tree, parent
   rail) have never run. Fix any further defects they reveal in the uj.8–uj.11 plugin
   code, and repeat until both themes pass. Copy the key screenshots back for your final
   note (Live Preview and Reading of `root.md` and `root/branch/deep.md`).
5. The harness uses isolated scratch vaults and never touches `~/bob`. Remove the athena
   scratch directory when done.

Coordination: epic `bob-cli-uk` (described choices) is in flight, and its uk.5/uk.7
phases change track headers and the Track Card. If a failure comes only from a uk header
change, do not take on uk scope. Record a `DISCOVERED ISSUE:` note on `bob-cli-uk`, and
prove this fix with a bob built from a bob-cli commit before that uk change.

### 4. Deploy and spot-check the live pilot

- Commit through the normal flow, then run `bob plugins sync`, which bob-plugins
  requires after every change. Follow `docs/develop/deployment.md` if sync refuses an
  overwrite. Never pass `-F` on your own.
- Read-only check: feed the live `~/bob/sase_blog_zettel/tracks/section/what.md` (a
  parent chapter) and `~/bob/sase_blog_zettel/tracks/section/what/macros.md` (a
  subtrack) through `helpers.trackHeaderRegionPlan` with their vault paths. Confirm both
  return a region with no `damage`. Do not write to the vault.

### 5. Close epic bob-cli-uj (final step, same turn)

1. Run `sase bead epic-symbols bob-cli-uj`. It listed no entries at landing time. For
   any entry now listed, resolve the symbol by wiring, privatizing, pragma, or deleting
   it. Re-key the Justfile line only if a still-open later bead needs the exemption.
2. Close the epic, recording what was verified: all 12 phases closed and their code
   reviewed; the uj.6 unused-import fix; clippy clean; `just docs-check` green; the live
   pilot (8 subtracks under `what`); the follow-up triage recorded in the epic's land
   note (tasks `bob-cli-ul`, `bob-cli-um`, `bob-cli-un`, the uk.6 ownership of the Mac
   Record Card breadcrumb, and the DISCOVERED ISSUE note on `bob-cli-uk`); this tale's
   parser fix with its unit tests; real-Obsidian nested acceptance passing in light and
   dark on athena; and the plugin sync:

   ```sh
   sase bead close bob-cli-uj --note "<the verification above>"
   ```

   Never use `--force` to make the close succeed. If it refuses because of leftover
   `--epic-symbol` entries, resolve them and close again.

3. Run `just symvision` if bob-cli has that recipe. It had none at `0343abcc`, so skip
   it if absent.
4. Set `status: done` in the frontmatter of the epic's plan file,
   `plan:202612/album_subtracks.md` (the PLAN path shown by
   `sase bead read bob-cli-uj`).
5. `bob-cli-uj` has no `parent_bead`, so nothing further cascades.

## Out of scope

- The pandoc 3.1.3 `commonmark_x+alerts` failures in `just check` (`bob-cli-ul`).
- The editor CPU perf budget (`bob-cli-um`).
- The schema-writer e2e warning assertion (`bob-cli-un`).
- Every bob-cli-uk phase, including the Mac Record Card vertical choice list (uk.6).
- No memory edits. The epic's authorized glossary and decision strands already landed in
  `0343abcc`, and this fix leaves them true.
