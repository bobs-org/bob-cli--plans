---
tier: tale
size: medium
title:
  "Land album tracks: fix the Track Card gaps, prove it in real Obsidian, close
  bob-cli-tz"
goal:
  "Every bob-plugins behaviour the album-tracks epic plan required works in real
  Obsidian: Ctrl+Shift+P on a track opens its Schema Card, record sections and the album
  hue render in both views, chips land on the right section, and a real-Obsidian e2e
  proves the Track Card and its entry points. Then epic bob-cli-tz is closed and its
  plan marked done."
proposed_by: bbugyi200.apollo.bob-cli-tz.land
proposed_with: claude/opus
bead: bob-cli-tz
status: done
---

- **PARENT:**
  [202612/album_tracks.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/album_tracks.md)
- **BEAD:**
  [bob-cli-tz](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-tz/README.md)
- **AGENTS:**
  - [bbugyi200.apollo.bob-cli-tz.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-tz.land.md)
- **COMMITS:**
  - [75441d4](https://github.com/bobs-org/bob-plugins/commit/75441d4040f530c617c941448f271d6c86ce9ca3)
    — feat(tracks): land Track Card gaps with real-Obsidian proof

# Land album tracks: fix the Track Card gaps, prove it in real Obsidian, close bob-cli-tz

## Why this tale exists

Epic `bob-cli-tz` (plan `plan:202612/album_tracks.md`) is fully implemented in bob-cli
and mostly implemented in bob-plugins. Every phase bead is closed. The land agent's
review found plan requirements that the plugin phases reported done but that do not
work, plus the real-Obsidian proof the plan required and no phase could run. This tale
finishes that remaining epic work and then closes the epic. **Its final step is the epic
closeout.** Nothing else resumes this landing, so do not stop before that step.

Read the epic plan first (`sase bead read bob-cli-tz -r "<why>"` prints its PLAN path).
Its sections "The Obsidian experience (bob-plugins)" and the `plugin_guards`,
`track_card`, `track_card_ux`, `track_entry_points`, and `acceptance` phases are the
contract for this tale.

Already done by the land agent (do not redo):

- bob-cli verification. All bob-cli phases are verified against source. Master CI passes
  every test except the 15 `meet_route` tests. Those need pandoc and are tracked by task
  `bob-cli-sy`.
- Stale phase-scoped `#[allow(dead_code)]` suppressions are removed from
  `src/native/albums/{tracks,projection}.rs`. The unused `parse_track_path` is deleted,
  and `parse_trailer` is now test-only.
- Follow-up triage. Outcomes are recorded as a note on `bob-cli-tz`. No task beads are
  needed from this tale for those proposals.

## Governing decisions

- `decisions:album-tracks-are-stored-projections`: tracks are stored, bob-owned,
  read-only pages written only by `bob albums sync`. Every fix here is plugin-side
  framing or navigation. Nothing writes a track except `bob albums sync`.
- `decisions:cabinets-absorb-catalogs-at-render-time`: the Track Card and its cabinets
  paint at render time. The stored `[!track]` callout and track bytes stay untouched.
- `decisions:q-and-ctrl-bracket-mirror-esc`: any modal this tale touches (Restore) keeps
  closing on Esc, `q`, and Ctrl+`[`.
- `decisions:bob-cli-releases-ride-a-daily-train`: if any bob-cli change becomes
  necessary, never edit the `Cargo.toml` version or `CHANGELOG.md`. Keep JSON changes
  additive.
- `decisions:decision-rules-are-read-at-planning-time`: these records were read for this
  plan. No other decision governs the touched behaviour.

## Work (bob-plugins)

Open bob-plugins with `/sase_repo` and read its `AGENTS.md`. Edit only `src/` fragments,
run `npm run build`, and never hand-edit generated `main.js`. Keep every fragment at or
under 1000 lines. Run `npm ci` first if `node_modules` is missing.

`bob-ledger-tools/main.js` is about 38.9 KB under its 9,213,842-byte ceiling in
`scripts/plugin-bundle-budgets.json`. Keep the additions small, and never raise a
ceiling.

1. **Ctrl+Shift+P on a track opens the album Schema Card at the track's field.** This is
   a defect.
   - `bob-navigation-hotkeys/src/551-plugin-album-schema-fallback.js` returns
     `not-direct-album` for any target whose `kind !== "album"`.
     `albumSchemaEntryTargetForFile` in `bob-ledger-tools` `242d` already returns
     `{ ok: true, kind: "track", albumPath }` for tracks, so the key press falls through
     to the bullet-property flow. It shows "Cursor is not on a bullet", or opens a
     picker that could write into a generated page.
   - Handle `target.kind === "track"`: call
     `ledger.openAlbumSchemaEntry({ filePath, field: <track_field> })`, reading
     `track_field` from the file's cached frontmatter, and return `handled: true`.
     `openAlbumSchemaEntry` already forwards `field`.
   - Add cases to `scripts/test-navigation-album-schema-fallback.cjs` at the routing
     level, not only the classifier: a track routes to the Schema Card with its field,
     and never to the bullet picker or the "no parent link" notice.
2. **Record-section styling works in Reading view and Live Preview.** This is a defect.
   - `bob-ledger-tools/styles.css` (the "Track Card (bob-cli-tz track-card)" block) uses
     `.bob-track-card-surface h2` and `h2 + p`.
     - In Reading view Obsidian wraps each block in its own `div.el-h2` / `div.el-p`, so
       `h2 + p` never matches.
     - Live Preview has no `h2` elements. Headings are `.cm-line.HyperMD-header-2`.
     - Result: the meta line is never muted or small anywhere, and the hairline only
       shows in Reading view.
   - Rewrite the rules so that in both views:
     - every member H2 gets the hairline;
     - the meta line directly under each H2 is muted and small;
     - `[!quote]` callouts read as a pull-quote with a 2 px bar.
   - The exact bytes bob writes are `## <title>`, a blank line, then the one-line meta
     paragraph. Sibling selectors keyed on that shape are acceptable, for example
     `.el-h2 + .el-p` in Reading and `.HyperMD-header-2 + .cm-line + .cm-line` in Live
     Preview. Stay CSS-only: no per-H2 widgets, no line decorations, and no work while
     typing or scrolling.
   - Add or extend a static style test (the track-card suite,
     `scripts/test-ledger-tools-track-card.cjs`) that pins the new selectors.
3. **The album hue reaches the card.**
   - `249zf-track-card-host.js` sets `data-root-hue=""`, which matches no hue rule. So
     the tile, the `[!quote]` bar, and the `[!track]` callout use the generic accent.
   - Resolve the album's hue the same way the Album Card does: `241p` passes
     `options.hue`, and `241ai` shows the hue helper pattern.
   - Set the attribute and the `--bob-property-card-accent` value on the card and on the
     surface scope, so the record-section `[!quote]` bar and the `[!track]` callout
     inherit it.
   - Painting must still never spawn bob. Use only cached report or catalog data.
4. **Track Card dek shows the full tally.**
   - The plan's dek is `3 zettels · 🌱 3 Seed`. `trackCardTallyText` (`249ze`) shows
     only the count.
   - Reuse the stored `[!track]` callout head, which bob already writes as the tally
     with the group breakdown (for example `2 zettels · 🌱 2 seed`). Read it from the
     cached source text, not by spawning bob.
   - Fall back to the count-only text when the head is unavailable. Update the model
     tests.
5. **Edit-guard notice says what the edit costs.**
   - `249zg-track-card-ux.js:322` says "Track pages are generated. Edit the records, not
     this page."
   - Use the plan's text: "Tracks are generated — this edit stops bob from refreshing
     <choice label>. Edit the <record noun> instead.", keeping the [Open <record label>]
     and [Undo] actions.
   - Update `scripts/test-ledger-tools-track-card-ux.cjs`.
6. **Track Card action for "Open the record under the cursor".**
   - The plan lists the palette, a Track Card action, and the edit-guard notice. Only
     the palette and the notice exist.
   - Add one title-block action to the Track Card that runs
     `bob-ledger-tools:open-track-record`. When the cursor is not inside a record
     section, it opens the first record.
   - Pin it in the track-card tests.
7. **Missing-track notice names the album title.**
   - `bob-navigation-hotkeys/src/641-album-record-link-guard.js:97` interpolates the
     folder stem.
   - Use the album title from the cached album report when available, falling back to
     the stem. Update the guard's test.
8. **Record Card chips land on the record's real heading.**
   - `242i-plugin-record-sheet-model.js` links chips to `<track path>#<raw title>`, but
     bob writes the H2 as `sanitize_walk_label(title, stem)`:
     - inert-escaped title text (`<`, `[`, `*`, `#`, `|` and similar get escaped);
     - falling back to the humanized stem for untitled records.
   - So escaped or untitled records land at the top of the track.
   - Resolve the anchor from the track file's metadata cache instead: the level-2
     heading whose section holds the `↗` link to this record's path. Fall back to the
     raw title only when the cache is not ready.
   - Add tests for an escaped title and an untitled record.
9. **Real-Obsidian e2e for tracks** (required by the `track_card`, `track_card_ux`, and
   `track_entry_points` phases; no phase ran them).
   - Add a track spec, modelled on `scripts/obsidian-album-ui-e2e.cjs` and its `-lib`,
     with an isolated scratch vault and a generated fixture album whose tracks come from
     a real `bob albums sync`. Cover:
     - the card mounts, `[!track]` is absorbed, and the rail reads "k of n";
     - `]n` / `]N` land correctly;
     - the card is absent in Source mode;
     - the Records cabinet click scrolls to the section;
     - one edit raises exactly one notice;
     - a stale track triggers exactly one sync, and Restore regenerates;
     - the Album Card Tracks chip, a Record Card chip (lands on the record's section), a
       Schema chip, and a Records-group `↗` each open the right track;
     - Ctrl+Shift+P on a track opens the Schema Card at its field (fix 1);
     - fixes 2–3 are present as computed styles in both views.
   - Add its offline self-test to `npm test` like the sibling e2e specs.
   - Run it for real on athena, following `docs/develop/validation.md`:
     - a fresh `/tmp` copy of the working tree, never `~/bob`;
     - `xvfb-run -a node --experimental-websocket …`;
     - the Obsidian Electron binary, not the Snap shim;
     - a `bob` binary built from bob-cli master that reports `album_tracks_v1` in
       `bob albums list -f json`.
   - Read the `tailnet.md` reference memory with `/sase_memory_read` for athena access.
   - If the harness itself cannot start Obsidian on athena (an environment fault, not a
     track defect), file it with `/sase_new_task` and record the attempt in the closing
     note. Do not loop on it.
10. **Docs.** Update `docs/track-card.md`, plus `albums.md` / `record-card.md` where
    behaviour changed (Ctrl+Shift+P, card action, chip anchors, styling). Then run
    `npm run docs:check`.

## Verification

- bob-plugins: `npm run build`, `npm run build:check`, the affected suites
  (`test-navigation-album-schema-fallback`, `test-ledger-tools-track-card`,
  `test-ledger-tools-track-card-ux`, `test-ledger-tools-track-card-ux-performance`,
  `test-ledger-tools-cabinet-tracks`, the record-sheet and record-link-guard suites, and
  the bundle-budget test), then the full `npm test`.
  - The full suite has one known unrelated failure: the
    `test-editor-update-cpu-performance` "expanded editor workload" cursor+scroll
    ceiling fails on apollo under load, identically before this epic. It is recorded on
    epic `bob-cli-s9`.
  - Any other failure must be shown to reproduce on unmodified HEAD before you call it
    pre-existing.
- `npm run docs:check`, then `bob plugins sync`, following the AGENTS.md rules for a
  refused overwrite.
- bob-cli: no source change is expected. If one becomes necessary, finish with
  `just check`. Its pandoc-dependent tests fail on apollo's pandoc 3.1.3 and pass with
  pandoc ≥ 3.1.11; that is environmental.

## Final step: close epic bob-cli-tz (mandatory)

1. Run `sase bead epic-symbols bob-cli-tz`. The land agent saw none.
   - For each listed `--epic-symbol` entry, resolve the symbol: wire it up, privatize
     it, add a non-test pragma, or delete it per the Symvision epic-whitelist policy.
   - Re-key the Justfile line only to a still-open bead that needs the exemption.
2. Close the epic:

   ```bash
   sase bead close bob-cli-tz --note "<verification>"
   ```

   - The note states what was verified: the fixes above with their tests, the athena e2e
     run (report path, pass/fail per case) or the filed environment task, and `npm test`
     / `docs:check` / `bob plugins sync` results.
   - Also restate the land agent's findings: bob-cli verified, master CI green except
     `bob-cli-sy` meet_route, dead-code cleanup, and follow-up triage per the epic's
     LANDING TRIAGE note.
   - Never use `--force` to make the close succeed. If the close is rejected for
     leftover epic symbols, finish that cleanup and close again.

3. Run `just symvision` if the recipe exists (bob-cli has none today; say so in your
   response).
4. Set `status: done` in the frontmatter of the epic's plan file
   `plan:202612/album_tracks.md` (the PLAN path printed by
   `sase bead read bob-cli-tz -r "<why>"`).
5. `bob-cli-tz` has no `parent_bead`, so the landing ends here.
6. In your final response, give Bryan the one human gesture from the epic plan: Settings
   → Files and links → Excluded files → add `/^[^/]+\/tracks\//`. Also give the day-one
   `tracks:` keys already set in the vault: `tracks: false` in `tv.md` and
   `tracks: [status, cadence]` in `subscriptions.md`.
   - Note that apollo's installed `bob` (built before track sync landed) does not know
     tracks yet. The next release train or a local `just install` fixes it.
