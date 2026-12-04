---
tier: tale
title: Album tracks get their album as parent
goal:
  Every generated Album Track's frontmatter starts with `parent` linking to its album
  note, existing pages migrate on the next sync, and the Track Card keeps the key
  read-only.
size: medium
decisions:
  memory_album_track_glossary:
    ask:
      Correct the Album Track glossary strand to say a track's `parent` names its album?
    default: true
    memory:
      - glossary:album-track
    corrects: '`type: "[[track]]"` and `album:` identify the page; it has no `parent`.'
    answer: true
  memory_decision_record:
    ask: Add a decision record stating that album tracks hang from their album?
    default: false
    memory:
      - decisions
    answer: false
proposed_by: bbugyi200.athena.1k2
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-04 12:02:54
status: wip
---

# Album Tracks Get Their Album As `parent`

## Problem

`bob albums sync` writes each Album Track (`<album>/tracks/<field>/<key>.md`) with
`type`, `album`, `track_field`, `track_value`, `title`, and `aliases`, but no `parent`.
Every other Bob-generated album page has one: record notes start with
`parent: "[[<album>]]"`, and album notes start with `parent:` naming their area or
project. Because tracks have no `parent`, Obsidian's Ctrl+- (open parent) says "No
parent link found", and parent-chain readers need special cases that go through `album:`
instead. Bryan wants every track's `parent` to be its album note.

### Why tracks were built without `parent`, and why that reason no longer holds

The original track plan (`plan:202612/album_tracks.md`, "Frontmatter") left out `parent`
because two things key on it: the registry's `album_child_reparent` check and the
plugin's album membership watcher. Both now exclude tracks by path:

- The album registry's vault snapshot (`src/native/notebooks/snapshot.rs`
  `collect_markdown`) already skips `is_album_tracks_path_in_vault` files. Tracks never
  reach `add_child_reparent_findings` (`src/native/albums/registry.rs`).
- Album membership and record counts are based on folders. Records are the direct
  `<album>/*.md` children. Tracks live under `<album>/tracks/` and are also skipped by
  path in `records/check.rs`, `records/show.rs`, stats, dataview, notebooks, prose,
  tick, snooze, collect_done, task status hooks, and highlights sync.
- In bob-plugins, `albumIsMember` checks `albumIsTrackPath` before looking at `parent`.
  The record walk, Record Sheet, and album `.base` views all require `type: [[record]]`.
  Album Card counts come from `bob albums list -f json`.

So adding `parent` cannot turn tracks into records or change any record count.

## Governing decisions

- `decisions:album-tracks-are-stored-projections`: `bob albums sync` stays the only
  writer. `parent` becomes one more Bob-owned, read-only key, written only by the track
  renderer.
- `decisions:bob-cli-releases-ride-a-daily-train`: do not edit the `Cargo.toml` version
  or `CHANGELOG.md`. This changes stored page bytes, not a CLI or JSON contract, so the
  commit gets no `!`.
- `decisions:tree-notes-walk-sibling-rings`: the derived sibling-ring and tree walk
  covers area, project, notebook, and prose notes only. Tracks keep their own
  report-driven field ring. Nothing in that walk changes.

## Design

### Rendered frontmatter

`render_track` in `src/native/albums/track_render.rs` emits `parent` as the first key.
That matches album notes (`parent`, `type`, `title`) and record notes (`parent`, `type`,
...):

```yaml
---
parent: "[[eat]]"
type: "[[track]]"
album: "[[eat]]"
track_field: status
track_value: liked
title: 💚 Liked
aliases:
  - Eat · Status · 💚 Liked
---
```

- Use `yaml_string_scalar(&format!("[[{}]]", declaration.stem))`, the same value
  `album:` gets.
- Keep `album:` unchanged. The plugin's Track Card header recognizer requires it,
  Ctrl+Shift+P resolves it, and the reference-snapshot parent walk reads it.

### Migrating existing pages: keep `TRACK_VERSION` at 1

Do **not** bump `TRACK_VERSION`. `classify_track` marks a page `Stale` only when its
trailer version equals `TRACK_VERSION` and its link-blind digest matches. Under a v2
renderer, every existing v1 page would be classified `Edited` and frozen forever.
Staying at v1 keeps the migration automatic:

- An existing page still has a valid v1 trailer, so it classifies as `Stale`.
- The next `bob albums sync` rewrites it with `parent`. That sync can be nightly, Bob
  Ledger Tools' lazy refresh, or a manual run.
- Hand-edited (`edited`) pages stay intact and without `parent`, as they do today. The
  readers below still handle them.

No other vault migration is needed.

### Readers that special-case tracks

- `src/native/highlights_ref/note_snapshot/classify.rs`: `default_parent` goes through
  `album:` before it walks `parent:`. Keep that hop, because it checks that the target
  is an album and it serves parentless edited or legacy pages. Rewrite the doc comment
  on `cached_track_album_link`, which says "Album Tracks intentionally have no `parent:`
  key". It should say that tracks name their album in both `parent:` and `album:`, and
  that the hop reads `album:` so pages written before the parent key resolve the same
  way.
- `src/native/props/roles.rs`: the Track branch already locks every key as `Derived`
  (temporal `parent` handling runs first but doesn't apply to tracks). No code change is
  needed. Extend the test, below.
- `src/native/note_catalog`: tracks keep their alias-derived `<Album> · <Field>` detail.
  The breadcrumb is only a fallback. No code change is needed.

### bob-plugins (linked repo; open with `/sase_repo` as `bob-plugins`)

An audit of every `parent` consumer in the plugins found no mis-counting risk. One fix
is required:

- **Required:** `plugins/bob-ledger-tools/src/249ze-track-card-model.js`. Add
  `parent: true` to `TRACK_CARD_MANAGED_KEYS`. Without it, the Track Card's Properties
  drawer files `parent` under the editable "loose" group, at the top and unfolded. That
  breaks the documented rule that every stored track key is Bob-owned and read-only, and
  a hand edit would flip the page to "Edited by hand". The Ref Card uses the same
  managed-key pattern.
- `docs/track-card.md` (around lines 92–94): add `parent` to the list of stored,
  Bob-owned keys. This doc is mounted into the bob-cli site under
  `docs/reference/plugins/`. It is owned by bob-plugins, so edit it only there.
- `plugins/bob-ledger-tools/src/242d-plugin-album-entrypoints.js` (around lines
  169–170): the comment "Generated tracks carry no parent link" is now stale. Change it
  to say that the branch resolves the Bob-owned `album:` key, which every track carries,
  including pages written before `parent`. Keep the behavior as it is.

These plugin behavior changes follow from the new key and need no code:

- Ctrl+- on a track opens its album.
- Ctrl+= (open child note) on an album lists its tracks.
- The album delete guard counts tracks as children.
- The Ctrl+Shift+- parent picker's popularity ordering counts tracks.

Do not filter tracks out of those views.

## Implementation steps

### bob-cli

1. **Renderer.** In `render_track` (`src/native/albums/track_render.rs`), push
   `parent: "[[<stem>]]"` right after the opening `---\n`, before `type`. Leave
   `TRACK_VERSION` at 1 and add a one-line comment saying why it stays.
2. **Goldens.** Regenerate the three track goldens with
   `UPDATE_TRACK_GOLDENS=1 cargo test --lib albums::track_render`. Check the diff of
   `tests/fixtures/albums/tracks/{zettel-memory,eat-liked,adventures-morning}.golden.md`:
   it should be only the added `parent:` line.
3. **Renderer unit test.** In the `track_render.rs` tests (next to
   `assert_render_contract` or the golden tests), assert that the parsed frontmatter's
   first key is `parent` with value `[[<album stem>]]`, and that it equals the `album`
   value.
4. **CLI tests** (`tests/cli/albums_sync.rs`):
   - In `track_sync_creates_all_choices_once_and_reports_json`, assert that each created
     track starts with `---\nparent: "[[eat]]"\ntype: "[[track]]"\n`.
   - Add `valid_parentless_track_is_stale_and_sync_adds_its_parent`, modeled on
     `valid_legacy_track_is_stale_and_sync_rewrites_its_header`:
     1. Sync once.
     2. Remove the `parent:` line from one generated track and re-sign it with
        `link_blind_track_digest`.
     3. Write the file and commit it.
     4. Assert `albums list -f json` reports the item `state` as `"stale"`.
     5. Run `sync -f json`, then assert `counts.tracks == 1` and that the rewritten page
        contains `parent: "[[eat]]"`.
   - Add a regression assertion, in an existing track test or a new one, that after a
     sync with tracks present, `albums list -f json` (or `check`) still reports the
     album's record count as only its records, and reports no `album_child_reparent`
     issue.
5. **Reference snapshot parent.** In
   `src/native/highlights_ref/note_snapshot/classify.rs`:
   - Rewrite the `cached_track_album_link` doc comment as described in the Design
     section.
   - In the tests, keep the existing parentless `TRACK` fixture as legacy coverage. Add
     a `TRACK_WITH_PARENT` case (`parent: [[eat]]` plus `album:`) asserting that
     `default_parent` still resolves `Cash` with reason `ancestor Cash`.
6. **Props test.** Add `"parent"` to the key list in `track_keys_are_all_read_only`
   (`src/native/props/roles.rs`).
7. **Note catalog test.** Add `parent: "[[eat]]"` to the track fixture in
   `track_kind_ranks_with_records_and_carries_album_field_detail`
   (`src/native/note_catalog/tests.rs`). Keep its assertions: kind `track`, rank 5, the
   choice-label title, and detail `Eat · Status`.
8. **Docs.** In `docs/records.md` "Album tracks":
   - Replace "It has no `parent`." and the key list with the new key order, starting
     with `parent` linking to the album.
   - Add one sentence: pages written before this change read as stale, and the next sync
     adds `parent`.

   Check for other user-visible text that says tracks have no parent:
   `rg -n -i "no .parent" docs src`. Edit only the generated glossary page through
   step 9.

   > [!decision] memory_album_track_glossary

9. **Glossary memory** (only if `memory_album_track_glossary` is accepted). In
   `sase/memory/glossary/album-track.md`:
   1. Replace "`type: "[[track]]"` and `album:` identify the page; it has no `parent`."
      with a sentence saying `type: "[[track]]"` and `album:` identify the page and
      `parent` links to its album, like a record's.
   2. Run `sase memory init`.
   3. Run `just docs-gen` to regenerate `docs/reference/glossary.md`.
      > [!decision] memory_decision_record

10. **Decision record** (only if `memory_decision_record` is accepted). Add a
    `decisions` strand ("Album Tracks Hang From Their Album") with the standard Applies
    to / Claim / Why / Cost / Reopens when / Evidence shape. Evidence: this plan,
    `plan:202612/album_tracks.md` (the superseded no-parent rationale), and the
    implementing commit. Then run `sase memory init` and `just docs-gen`.
11. **Gates.** Run `just docs-check` and the repo's standard Rust gate (fmt, clippy,
    `cargo test`, or the `just` recipe that wraps them).
12. **Live-vault dry run (read-only).** Run the workspace build with
    `albums sync --dry-run -f json` against the real vault (default `BOB_DIR`). Confirm
    that:
    - every existing track plans `update`;
    - no track is newly reported `edited`;
    - no `album_child_reparent` issue appears.

    Report the counts. Do not run a real sync. The release train and nightly sync will
    apply it.

### bob-plugins

13. Open the repo with `/sase_repo` (`bob-plugins`) and read its `AGENTS.md`.
14. Make the three edits from the Design section: the managed key, the docs, and the
    stale comment.
15. Tests:
    - In the Track Card unit tests (for example
      `scripts/test-ledger-tools-track-card.cjs`, or the property-card foot-adapter
      tests that build the track foot spec), add `parent` to the track frontmatter
      fixture.
    - Assert that `parent` lands in the managed group, not the loose group.
    - Add `parent` to the other track fixtures that list stored keys where this is
      cheap.
16. Run `npm run build` (never hand-edit generated `main.js`), `npm test` (or
    `npm run validate`), and `npm run docs:check`. Then run `bob plugins sync` as its
    `AGENTS.md` requires, following its refusal protocol if sync refuses. The
    managed-key change is safe to deploy before the bob-cli release because it has no
    effect on pages that lack `parent`.

## Non-goals

- Do not change the `album:` key, the track path identity, or the walk line, and do not
  bump the `[!track]` callout or `TRACK_VERSION`.
- Do not filter tracks out of the plugin's child-note picker, delete guard, or
  parent-picker popularity.
- Do not add a parent-picker refusal for track sources. It is a pre-existing gap:
  `bob props` already locks track keys, and a hand edit only marks the page `edited`.
  File it with `/sase_new_task` if it seems worth doing.
- Do not run a real `bob albums sync` on the live vault, and do not change `Cargo.toml`
  or `CHANGELOG.md`.

## Verification

- Fresh syncs write `parent: "[[<album>]]"` as the first key of every track. The goldens
  show only that line added.
- An existing parentless v1 page classifies `stale`, and one sync adds `parent`. Edited
  pages stay untouched.
- Album record counts, groups, `[!records]` tallies, and `albums check` issues do not
  change when tracks are present.
- The reference-snapshot default parent for a track still resolves to the album's owning
  area or project, with or without `parent`.
- In Obsidian, the Track Card's Properties drawer shows `parent` under Managed
  (read-only), and Ctrl+- on a track opens its album.
