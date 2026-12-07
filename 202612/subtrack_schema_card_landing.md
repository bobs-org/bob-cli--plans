---
tier: tale
size: medium
title: Finish and land the subtrack Schema Card epic (bob-cli-v5)
goal:
  The subtrack authoring epic bob-cli-v5 meets its own acceptance bar. Every save is one
  schema commit whose post-apply track sync reports honestly. The undo chain restores
  the album YAML byte for byte. Lift-and-remove saves in real Obsidian. The 375 px
  outline never scrolls sideways. The plugin and bob-cli gates are green. The dry-run
  tracks consequence also stays truthful for numbered fields. Then the epic closes.
proposed_by: bbugyi200.athena.bob-cli-v5.land
proposed_with: claude/opus
bead: bob-cli-v5
status: done
---

- **PARENT:**
  [202612/subtrack_schema_card.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/subtrack_schema_card.md)
- **BEAD:**
  [bob-cli-v5](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-v5/README.md)
- **AGENTS:**
  - [bbugyi200.athena.bob-cli-v5.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-v5.land.md)
- **COMMITS:**
  - [f52c7f3](https://github.com/bobs-org/bob-plugins/commit/f52c7f329fd1804f6a426fb8edaf4b9ffedc2a65)
    — feat(album-schema): land subtrack save, undo, and post-apply sync

# Plan: Finish and land the subtrack Schema Card epic (bob-cli-v5)

## Context

Epic `bob-cli-v5` ("Subtrack authoring in the album Schema Card", plan
`plan:202612/subtrack_schema_card.md`) has all ten phases closed. Its land agent found
that the epic does not yet meet its own goal. The goal says each gesture saves as one
commit with an exact undo and that track pages follow the outline on disk. The
acceptance phase (`bob-cli-v5.10`) loosened its e2e assertions and recorded the reds as
follow-ups instead of fixing them. This tale finishes that work and then performs the
epic's closeout. **Nothing resumes the landing after this tale. Its last step closes the
epic.**

Read first: `sase bead read bob-cli-v5 -r "<why>"`, which includes the land agent's
`LAND TRIAGE` note, and `sase bead read bob-cli-v5.10 -r "<why>"`, whose notes #4–#10
hold the acceptance reds. The acceptance JSON report is attached to bob-cli-v5.10 note
#1. Use `sase artifact read` or the attachment path that `sase bead read` prints.

Repos: the bob-cli workspace (this repo) and the linked **bob-plugins** repo (Bob Ledger
Tools). Open bob-plugins with `/sase_repo` and read its `AGENTS.md`. Edit only `src/`
fragments, run `npm run build`, and keep each hand-edited fragment at 1000 lines or
fewer. After any plugin change, run `bob plugins sync` and follow AGENTS.md if it
refuses. Never pass `-F` on your own.

### Governing decisions

- `decisions:album-tracks-are-stored-projections`: `bob albums sync` is the only track
  writer. The card requests a sync and never writes pages. "One commit per save" means
  one **schema-envelope** commit (`bob albums update`). The sync that follows may add
  its own sync commit.
- `decisions:album-subtracks-nest-by-choice-parent`: moves are loud, and bob refuses to
  remove a parent that still has children or that records still use (`choice_used`).
- `decisions:album-editor-reorders-stay-among-siblings-structure-changes-are-explicit`:
  do not change gesture semantics while fixing the bugs below.
- `decisions:cabinets-absorb-catalogs-at-render-time`: the Tracks cabinet ghost stays
  render-only.
- `decisions:bob-cli-releases-ride-a-daily-train` (with
  `decisions:release-bumps-merge-back`): never edit `Cargo.toml` versions or
  `CHANGELOG.md`. The bob-cli change here changes JSON values only, so it gets no `!`.

### Verified state at landing (2026-12-07)

- bob-cli master 9645fe88: `just check` exits 0. `just docs-check` fails only on lint:
  `docs/reference/plugins/bob-ledger-tools.md` is over budget at 6002 words (cap 6000).
  That file is the mounted copy of bob-plugins `docs/bob-ledger-tools.md`, which the
  epic's phases grew the most.
- bob-plugins master ee433e98: `npm run test:unit` gives 11560 pass and 3 fail:
  1. `scripts/test-ledger-tools-choice-pickers.cjs` › "Parent action and p key open a
     Move stage whose pick keeps the stage and previews". It expects All-actions text
     `Parent`, but the shipped row reads `Parent…  p`. The epic caused this: v5.3, v5.5,
     and v5.6 reworked the row. The plan specifies the row as **Parent…** `p`, so the
     copy is right and the test is stale. Also make sure the fixture's report carries
     `album_subtracks_v1` (v5.4 #1).
  2. `scripts/test-prose-field-roles.cjs`: the text control at
     `plugins/bob-ledger-tools/src/241yh-plugin-album-schema-parent.js:477` (the
     parent-picker filter input) needs a bob-text role within the previous 3 lines. The
     epic caused this too (v5.5/v5.6). Follow the role convention that the test
     enforces.
  3. `scripts/test-ledger-tools-property-editor-write-safety.cjs` › "rename and delete
     close…". **Not epic work.** Commit 5b22721e caused it, and it is filed as
     `bob-cli-vh`. Leave it alone.
- The real-Obsidian album UI e2e run (`scripts/obsidian-album-ui-e2e.cjs`, report on
  v5.10) had 12 reds:
  - `subtrack-*` saves: every post-apply sync reported `kind:"failed"`, even though the
    previewed pages really changed on disk (previewPages equals diskDelta). The add
    produced 2 commits and the reparent produced 3 (schema plus 1–2 syncs). The harness
    accepted `delta <= 3`.
  - `subtrack-undo-restores-yaml`: the `u` chain never returned `eat.md` to its
    walk-start bytes. Git went from 9 to 34 commits.
  - `schema-outline-no-overflow-375`: the nested Status outline has scrollWidth 818
    against clientWidth 375. Phase v5.4 owned "no overflow (B7)".
  - Lift-and-remove only showed the `choice_used` refusal. The `eat` fixture has no
    unused parent with children, so a successful **Lift N & remove** never ran.
  - `fold-key-round-trip`, `fold-vim-motions`, `live-single-header-no-warning`,
    `live-title-blanks-collapse-and-reveal`, `preview-/live-title-block-before-report`,
    `presentation-preserves-bytes`, `schema-task-priority`, and
    `schema-fallback-title`/`-blank`. These look like knock-ons of v5.10's harness
    change, which replaced the missing `BOB_CONFIG_FILE` with a config adding
    `cabinets: album: schema: open`. That changes the cabinet stack, so `-1` and `--`
    target differently. A vim delete motion then removed `# E` from `# Eat`, and the
    title checks saw `eat`. The undo leftovers then drift the YAML for later checks.
    Confirm this; do not assume it.
- Integration gap from epic `bob-cli-va` (numbered track sections, which landed after
  phase v5.1). `track_page_signature` in `src/native/albums/update/ops.rs` omits the
  field's `numbered` flag. But `track_render.rs` emits `section_numbers: true` and
  numbered headings when `field.is_numbered()`. So a `field.set {numbered}` dry run
  under-reports `tracks.rewrites`.

## Steps

### 1. Plugin unit reds caused by the epic

Fix reds 1 and 2 above. For red 1, update the test to assert the shipped `Parent…` label
and its `p` key hint, and give the fixture `album_subtracks_v1`. For red 2, add the
missing bob-text role. Do not change the shipped copy.

### 2. Docs budget

Trim bob-plugins `docs/bob-ledger-tools.md` until bob-cli's docs lint passes. Keep the
meaning: tighten the epic-added Schema Card prose first. Run `npm run docs:check` in
bob-plugins and `just docs-check` in bob-cli. Both must pass.

### 3. bob-cli: numbered fields in the truthful tracks consequence

In `src/native/albums/update/ops.rs`, add the field's `numbered` flag to
`track_page_signature`. If `track_render.rs` reads any other numbering input that the
signature does not already cover, add it as well. Extend the existing v5.1 cross-check
matrix, the one that plans tracks before and after each op through the real track
planner and compares the result with the consequence. Add these cases:

- `field.set {numbered: true}` on a tracked nested field. Every page whose bytes change
  appears in `rewrites`, and nothing else does.
- The same toggle on an untracked field. It reports no entry.

If `docs/records.md` lists the inputs behind `tracks.rewrites`, add numbering to that
list. Gate with `just check` and `just docs-check`.

### 4. Honest post-apply track sync (v5.10 #7)

The code is in `plugins/bob-ledger-tools/src/241ym-plugin-album-schema-track-sync.js`
(`schemaRunTrackSync`, `albumSchemaTrackSyncAssessment`), together with `apiAlbumSync`
and `albumScheduleSync` in `241m-plugin-album-data-service.js`.

1. In real Obsidian, capture the raw `apiAlbumSync` result that the card receives after
   an outline-changing save. Find which branch of the assessment returns `failed`.
   Candidates:
   - `refreshed.stale` is true because the sync's own page writes bump
     `albumVaultGeneration` after the revalidating list.
   - The card joined an automatic or trailing sync flight whose result differs.
   - The album entry lookup misses.
2. Fix it so that a sync which wrote the previewed pages reports `refreshed` with the
   correct moved count. Report `held` only when a page was really edited by hand or
   orphaned, and `failed` only when the sync really failed. Keep **Retry sync** as a
   sync-only action. Keep the update service's own-echo suppression.
3. Run at most one album sync per save or undo. Coalesce the update service's
   trailing/debounced sync with the card's request instead of running both. Every save
   then makes exactly one schema commit plus at most one sync commit.
4. Add unit tests that use the real result shapes, including the stale-after-own-writes
   case and the joined-flight case.

### 5. Exact undo chain (v5.10 #8)

Diagnose why repeated `u` plus apply does not restore `eat.md` to its walk-start bytes.
Candidates:

- The track-move verification before undo (commit 7416cbfd) refuses because the sync
  state reads `failed`. Step 4 may fix this.
- The undo stack holds only the last envelope.
- A pending arrangement is left behind.
- The harness misdrives the card.

Fix the product or the harness, whichever is wrong. Every undo must be one schema
commit, and after the full chain the album YAML must equal the walk-start bytes exactly.

### 6. No horizontal overflow at 375 px (v5.10 #6)

At a 375 px viewport, find the element that overflows in the nested Status outline: walk
the descendants and compare their right edges with the card. Fix it the way the epic
plan specified: rails drawn with padding and `box-sizing: border-box` (not `width: 100%`
plus a margin), ellipsis-truncated labels with a full-text tooltip, and the narrow
indent cap of 3. Add or extend a DOM test if one can catch the overflow. The e2e check
`schema-outline-no-overflow-375` must pass.

### 7. Make the real-Obsidian walk prove the acceptance contract

In `scripts/obsidian-album-schema-subtrack-e2e-lib.cjs` and
`scripts/obsidian-album-ui-e2e.cjs`:

- **Commits.** Per save, assert exactly one schema-envelope commit and at most one sync
  commit. Classify commits by message, not by a `delta <= 3` window.
- **Sync status.** It must be `refreshed`. Assert that preview page counts equal the
  number of track pages whose bytes changed on disk after the sync.
- **Lift-and-remove success.** In the walk, `C` adds an unused parent (for example
  "Scratch"), then `C` again adds an unused child under it. `Ctrl+D` on the parent then
  saves **Lift 1 & remove** as one commit. Assert that the child lands in the parent's
  old slot under the parent's old parent and that the parent is gone. Keep the
  used-parent `choice_used` refusal as its own check.
- **Undo.** The undo chain must restore the walk-start YAML bytes exactly. Track pages
  must follow after the post-undo sync.
- **Isolate the walk's side effects.** Run the pre-existing checks (fold, title,
  presentation, schema-fallback, task priority) under the config and vault state they
  were written for. Alternatively, if the mixed Tracks+Schema stack is intended product
  behaviour, update the fold checks to target the right cabinet. Make sure the subtrack
  walk leaves the vault as it found it before later checks run.
- **Classify what stays red.** For any check that is still red, run the album UI e2e
  with the pre-epic plugin build: the generated `plugins/bob-ledger-tools/main.js` and
  `styles.css` from bob-plugins commit 8ec424f1, under the current harness without the
  subtrack walk. A check that is red there too is pre-existing. File it through
  `/sase_new_task` naming bob-cli-v5 as the proposer, and note the outcome on
  bob-cli-v5. Anything red only after the epic is epic work: fix it here.

### 8. Gates and deploy

- bob-cli: `just check` and `just docs-check`. Build `bob` from this tree for `BOB_BIN`.
- bob-plugins:
  - `npm run build`, `npm run build:check`, and `npm test`. The only allowed failures
    are `bob-cli-vh`'s write-safety node and documented load flakes. Rerun any flake
    once in isolation to prove it is one.
  - `npm run docs:check`.
  - The writer e2e (`scripts/obsidian-album-schema-writer-e2e.cjs`) with `BOB_BIN`, with
    no `UNRUN`.
  - The full album UI e2e with `BOB_BIN` on a scratch vault. It must be green apart from
    checks classified as pre-existing and filed in step 7. Never use Bryan's live vault.
- Attach the final album UI e2e JSON report to a `sase bead note bob-cli-v5` entry.
- `bob plugins sync`. If it refuses because another checkout deployed (v5.10 #10),
  follow AGENTS.md and `docs/develop/deployment.md`. Do not pass `-F`.

### 9. Close out epic bob-cli-v5 (final step, same turn as the code)

Do not wait for any SHA, push, or CI result from this work.

1. Run `sase bead epic-symbols bob-cli-v5`. For each listed `--epic-symbol` entry,
   resolve it per the Symvision epic-whitelist policy: wire it up, privatize it, add a
   non-test pragma, or delete it. Re-key a Justfile entry only to a still-open bead that
   needs the exemption. There were none at landing time.
2. Close the epic. Summarize what you verified: phases 1–10 reviewed, plus steps 1–8
   above with their test counts and e2e result, and the follow-up outcomes from the
   `LAND TRIAGE` note together with any new ones from step 7:

   ```bash
   sase bead close bob-cli-v5 --note "<verification>"
   ```

   - If the close is refused because `--epic-symbol` entries remain, finish step 1 and
     close again.
   - Never use `--force` just to make the close succeed.

3. Run `just symvision` and confirm the whitelist is clean.
4. Set `status: done` in the frontmatter of the epic's plan file. That is the PLAN path
   `sase bead read bob-cli-v5` shows for `plan:202612/subtrack_schema_card.md`.
5. bob-cli-v5 has no `parent_bead`, so there is no parent to close. Confirm this with
   `sase bead read bob-cli-v5 -r "Need the parent link"` before finishing.

## Out of scope

- `bob-cli-vh` (the write-safety test failure from 5b22721e) and `bob-cli-3w` (the
  stage-ranker load flake). Both have their own beads.
- Memory edits. The epic's DECISIONS authorized only glossary:track-card and the
  sibling-reorder decision record, and both have already shipped.
- New gestures and any deferred item from the epic plan.
