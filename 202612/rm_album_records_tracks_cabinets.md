---
tier: tale
title: Remove the Records and Tracks cabinets from Album Cards
goal:
  Album Cards show only the Schema and Properties cabinets while the inline records
  index and Track Cards keep working unchanged.
size: medium
decisions:
  tracks_sync_chip:
    ask:
      Should the Album Card's Schema header take over the retired Tracks cabinet's
      needs-sync chip and Sync action?
    choices:
      move:
        Schema header gains a tracks needs-sync chip plus Sync; one more attention
        source and its tests
      drop:
        Album Card shows no track-health chip; health stays on Track Cards, auto-sync,
        and bob albums sync
    default: drop
    why:
      Tracks self-heal via auto-sync, and a bad tracks value already warns on the Schema
      header
    answer: drop
  config_rule:
    ask:
      "Delete the now-inert `records: { open_up_to: 5 }` line from the chezmoi-managed
      `cabinets.all` config block?"
    default: true
    why:
      No card type honors cabinets.all.records after this change, so the line only
      misleads
    answer: true
  memory_glossary:
    ask:
      Correct the Cabinet and Track Card glossary strands that still place
      Records/Tracks cabinets on Album Cards?
    default: true
    memory:
      - glossary:cabinet
      - glossary:track-card
    corrects: Records and Tracks on an [[album-card]]
    answer: true
proposed_by: bbugyi200.athena.1lm.w0
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-09 12:56:46
status: wip
---

## Goal

Implements Bob vault task `bob#^rm-records-tracks-cabinets` ("Remove "Records" and
"Tracks" cabinets from album cards!"). The task's screenshot shows the
`sase_blog_zettel` Album Card with two collapsed cabinets above Schema and Properties:

- **Records** · `74 zettels · ⚓ 20 anchor · 📎 51 fold · ✂ 3 cut · by Status`
- **Tracks** · `21 tracks · 2 fields`

Both are redundant on an album note:

- The stored `## Records` / `> [!records]` index already renders in the note body right
  below the card, painted by the same records painter the cabinet reuses (group folds,
  facets, date chips, the empty-album teaching line, and the hover `↗` from group
  headings to their tracks). A closed Records cabinet doesn't hide it.
- The Schema cabinet's choice chips already link to every track with member counts.

After this change an Album Card's stack is **Schema** (`-1`) above **Properties**
(`-0`). The **Track Card keeps its Records and Tracks cabinets exactly as they are
today**, including the `cabinets.track.tracks: { open_up_to: 29 }` rule shipped in
bob-plugins `94b4e803`.

## Governing decisions

- `decisions:cabinets-absorb-catalogs-at-render-time`: the stored `[!records]` callout
  stays byte-for-byte bob's, and nothing hides without a working cabinet. With no album
  Records cabinet, the stored section simply always renders inline. Don't touch the
  stored Markdown or bob's index writer.
- `decisions:album-tracks-are-stored-projections`: no new writers. Tracks stay reachable
  through Schema chips, the records index `↗`, and Track Cards.
- `decisions:decision-rules-are-read-at-planning-time`: these were read for this plan.
- `decisions:bob-cli-releases-ride-a-daily-train`: the bob-cli commit (memory and
  generated glossary only) must not touch the `Cargo.toml` version or `CHANGELOG.md`.

## Where the code lives

All plugin work happens in the `bob-plugins` linked repo. Open it with `/sase_repo` and
read its `AGENTS.md` first. `bob-ledger-tools` uses the fragment build: edit
`plugins/bob-ledger-tools/src/*.js`, run `npm run build`, and never hand-edit `main.js`.
Each hand-edited fragment must stay at or below 1000 lines. Run `npm ci` first if
`node_modules` is missing or stale.

How the stack works: `240wl-plugin-cabinet-stack.js` asks every registered content
provider, via `propertyCardCabinetProviderApplies(kind, context)`, whether it applies.
Each provider decides by `context.species`. Both providers involved here are shared
between `album` and `track` species:

- `241tb-plugin-cabinet-records.js` registers kind `records`. For `species: "track"` it
  delegates to `trackRecords*` in `241te-plugin-cabinet-track-records.js`. For
  `species: "album"` it runs ~650 lines of album-only machinery: stored-region summary,
  fingerprinted claims, Live Preview and Reading absorption, reveal, group-jump
  retarget, scroll helpers, and painter stand-down.
- `241tf-plugin-cabinet-tracks.js` registers kind `tracks`. It returns the album summary
  (`N tracks · M fields`) plus a per-field chip list, or the Track Card's current-field
  choice tree.

## Implementation

### 1. Tracks provider becomes Track-Card-only (`241tf-plugin-cabinet-tracks.js`)

- `cabinetTracksAppliesFor`: return `null` unless `species === "track"`. Keep the rest
  of the function as it is, because the `N tracks · M fields` / held-attention branch is
  still reachable on a Track Card whose tracks state is `held`.
- `cabinetTracksBuildBody`: delete the album-only per-field list (the
  `bob-cabinet-tracks-list` / `-row` / `-field` / `-chip` / `-count` block that runs
  when there is no `current` choice) and return instead. Keep the off, held, and
  no-fields teaching lines and the `current` choice-tree path.
- **Keep every shared helper**:
  - `albumTracksHeadingField`, `albumTracksNormalizeLabel`, `albumTrackItemForKey`,
    `albumTrackItemForLabel`, `albumTrackItemsForField`, `albumTrackLabelPath`, and
    `albumTrackItemForLabelPath`. The inline records model
    (`241r-plugin-album-records-model.js`) uses them for the group-heading `↗`, and so
    do the Schema and Track Card code.
  - The hover-title helpers (`cabinetTracksFieldHoverTitle`,
    `cabinetTracksChoiceHoverTitle`), the choice-tree builders, and the subtrack ghost.
  - Before deleting any other symbol, grep it across `src/` and `scripts/`.
- Rewrite the header comment to describe the Track Card role only.
- In `plugins/bob-ledger-tools/styles.css`, remove rules that only the deleted album
  list emitted. Grep each class first, and keep any rule the choice tree still uses.

### 2. Records provider becomes Track-Card-only (`241tb-plugin-cabinet-records.js`)

- `cabinetRecordsAppliesFor`: for `species === "track"`, delegate to
  `trackRecordsAppliesFor` as today. Every other species returns `null`.
- Delete the album-only machinery that is now unreachable:
  - The `cabinetRecordsLastApplies` and `cabinetRecordsBodies` maps.
  - The body-key, sweep, release-entry, and claim helpers.
  - The head-title, count, report-album, grouping-suffix, report-meta,
    region-for-source, and summary helpers.
  - The paint options and paint callout helpers, the reading-scope helpers, and the
    album branch of `cabinetRecordsBuildBody`.
  - `cabinetRecordsScrollHead`, `cabinetRecordsScrollToGroup`, `cabinetRecordsLater`,
    `cabinetRecordsReveal`, `cabinetRecordsRevealGroup`, and
    `albumRecordsCabinetStandDown`.
  - The provider's album-only `onOpen` claim and `repaintNative` hook.
- Keep the module as the `records` provider registration for Track Cards:
  - `applies` → `trackRecordsAppliesFor`
  - `paintKey` → `trackRecordsPaintKeyFor`
  - `buildBody` → `trackRecordsBuildBody`
  - `onClose` / `onBuildError` → `trackRecordsReleaseBody`
  - Keep `cabinetRecordsRegisterProvider` / `cabinetRecordsTeardownPlugin` with their
    current idempotence and generation semantics.
- Track Card Records cabinet behavior must stay identical: the same applies result,
  paint key, body, release on close and unmount, and teardown on unload. Re-read `241te`
  before slimming so nothing it relies on disappears.
- Trim `374k-exports-cabinet-records.js` to the surviving functions. Update
  `src/fragments.json` only if a fragment is removed or renamed.
- Rewrite the header comment, which currently says "open-by-default content provider for
  album cards".

### 3. Album inline records index paints immediately

- `240wd-plugin-cabinet-view.js`: remove `records: ["album"]` from
  `PROPERTY_CARD_CABINET_INLINE_HOST_TYPES`. This is required. Today Reading view defers
  every album `[!records]` paint by `PROPERTY_CARD_CABINET_INLINE_FALLBACK_MS` (150 ms)
  and retries while it waits for a Records cabinet to absorb it. Without the cabinet,
  that is a pure paint delay.
- `241t-plugin-album-records.js`:
  - Drop the `propertyCardCabinetDeferInlinePaint(el, ctx, "records", …)` branch and
    always call `paintNow()`.
  - Drop the two `albumRecordsCabinetStandDown(...)` skips (Reading and editor
    painters). No cabinet stands in for `[!records]` anymore.
  - Keep the `cabinetRecordsRegisterProvider` / `cabinetTracksRegisterProvider`
    registration and teardown calls: the Track Card still needs both providers.

### 4. Album group jump uses the native line jump (`241q-plugin-album-catalog.js`)

In `apiAlbumOpenGroup`, delete the `cabinetRecordsRevealGroup` retarget and its comment,
and always run `albumRevealRecordGroup` followed by
`view.setEphemeralState({ line: target.line })`. This is required, not cleanup.
`cabinetRecordsRevealGroup` returns `true` whenever the target has a group identity,
even when no cabinet exists. If the call stayed, it would swallow the native line jump
from `[!albums]` group chips.

### 5. Heading navigation stops special-casing Records (`241al-plugin-cabinet-host-catalogs.js`)

Remove `records` from `PROPERTY_CARD_NAVIGATION_HEADINGS`, delete the
`kind === "records"` `propertyCardCatalogRevealClaim` branch in
`propertyCardCabinetHostRevealNavigation`, and fix the comment above the constant.
Clicking the Outline's "Records" heading, or a `#Records` link, on an album note then
scrolls natively to the stored section.

### 6. Left unchanged on purpose

- `PROPERTY_CARD_CABINET_KINDS.records` / `.tracks` in `240wa`: the Track Card still
  uses them.
- The cabinet defaults loader in `240wn`: `album` stays a valid type because of Schema,
  and the `track` special case stays.
- The `records` region spec in `240wf-plugin-cabinet-regions.js`: it mirrors bob's
  `region.rs` and keeps its own tests.
- No bob-cli Rust code, no stored vault Markdown, and the
  `bob#^rm-records-tracks-cabinets` task line in the vault are all left alone. Bryan
  closes the task himself.

### 7. Tests (`bob-plugins/scripts/`)

- `test-ledger-tools-cabinets-records.cjs`:
  - Delete the album-cabinet behavior tests: tally summary, count, stale Sync, paint
    key, cabinet paint parity, subscriptions decoration, stand-down, and the group-jump
    cases.
  - Add tests that:
    - the `records` provider returns `null` for `species: "album"` even with a valid
      `[!records]` region and a cached report;
    - an assembled album card (the existing "assembled album cards mount …" harness)
      mounts no `records` or `tracks` panel, numbers Schema `1` and Properties `0`, and
      makes `--` open Schema;
    - the provider still registers and tears down idempotently.
- `test-ledger-tools-cabinet-tracks.cjs`: album-species cases now expect `null`, or are
  deleted if they only exercised the removed field list. Track-species cases stay
  unchanged.
- Add or adjust the album-catalog group-jump test: `apiAlbumOpenGroup` calls
  `albumRevealRecordGroup` and `setEphemeralState({ line })` for a target with a group
  identity.
- Reading-paint test: an album note's `[!records]` callout paints synchronously, with no
  deferral and no fallback timer.
- Navigation test: a "Records" heading click on an album note is not intercepted, so
  `preventDefault` is never called.
- Other suites that used the album Records or Tracks cabinet as a sample. Run the full
  suite to find them; likely candidates:
  - `test-ledger-tools-cabinets-absorption.cjs`, `-navigation`, `-chrome`,
    `-reading-paint`
  - `test-ledger-tools-album-records.cjs`, `test-ledger-tools-cabinet-defaults.cjs`
  - `preview-title-block-matrix.cjs`
  - `obsidian-cabinets-e2e-lib.cjs`, `obsidian-album-ui-e2e-lib.cjs`,
    `obsidian-cabinet-absorption-spike-lib.cjs`, `obsidian-track-ui-e2e-floor.cjs`

  Where a test used album Records only as a representative absorbing cabinet, move it to
  a kind that still absorbs (for example `projects` or `albums`) so absorption coverage
  isn't lost. Don't just delete it. Track Card suites
  (`test-ledger-tools-track-card.cjs` and the track e2e libs) must pass without semantic
  edits.

### 8. Docs (`bob-plugins/docs/`)

- `albums.md`:
  - Near line 100: "the **Schema** and **Records** cabinets join the card … `-2` opens
    Records" becomes Schema only, with `--` / `-1` opening Schema. Say the stored
    `[!records]` index renders inline below the card. Drop or relocate the stale
    "Records summary ends with `· walks by …`" sentence: that pill lives on the Schema
    header.
  - Near lines 455–475: delete "The Album Card gains a Tracks cabinet …" and its
    field-row tooltip sentence. Reword "Records cabinet group headings … gain a quiet
    hover `↗`" to describe the inline `[!records]` index group headings.
- `cabinets.md`:
  - In the cabinet table (rows ~33–37) and the counts table (~91), Records and Tracks
    are Track Card only.
  - Fix the Track Card paragraph (~138–145) that mentions the Album Card Tracks cabinet.
  - In "Absorption and fail-open" (~291–304), drop `[!records]` from the absorbed
    callouts and the "On an album note the Records cabinet paints …" sentence.
  - Note that `cabinets.album.records` / `cabinets.album.tracks` are valid but inert
    pairs, as `area.records` already is.
- `track-card.md`: in "Tracks cabinet" (~206–224), drop the Album Card sentences ("On an
  Album Card, the **Tracks** cabinet lists …", "the Album Card header
  `N tracks · M fields` is unchanged", "The Tracks cabinet also shows on Album Cards.").
- Grep `docs/` for any remaining "Album Card" + Records/Tracks cabinet claims. Run
  `npm run docs:gen` if a page description changed, then `npm run docs:check`.

### 9. Memory and generated glossary (bob-cli workspace), gated by `memory_glossary`

Use `/sase_memory_write` before editing.

- `memory_glossary = true`: in `sase/memory/glossary/cabinet.md`, change the
  content-cabinet list so Records and Tracks appear only on a `[[track-card]]` (delete
  "Records and Tracks on an [[album-card]];"). Leave Schema on an album card. In
  `sase/memory/glossary/track-card.md`, change the closing "Not …" sentence to drop "the
  Album Card's Tracks cabinet".
- Then run `sase memory init` and `just docs-gen` (regenerates
  `docs/reference/glossary.md`), then `just docs-check`.
- When `memory_glossary` is `false` and no human reviewed the plan, file a `memory` task
  bead with `/sase_new_task` instead.

### 10. Config cleanup, gated by `config_rule`

`config_rule = true`:

1. Open the `chezmoi` linked repo with `/sase_repo`.
2. In the source of `~/.config/bob/config.yml`, delete the `records: { open_up_to: 5 }`
   line under `cabinets.all`.
3. Keep the surrounding comment's Track Card note accurate.
4. Run `chezmoi apply ~/.config/bob/config.yml` and confirm the deployed file matches.

`config_rule = false`: skip this step.

### 11. `tracks_sync_chip`

- `drop` (default): nothing extra. Add one test asserting that an album report with an
  `album_tracks_invalid` warning still shows the Schema header's warning attention. This
  proves an invalid `tracks:` value stays visible on the Album Card. If that assertion
  fails because Schema issues don't include album findings, don't widen scope: file a
  `bug` task bead with `/sase_new_task`.
- `move`: add the Tracks cabinet's `cabinetTracksCounts` / `cabinetTracksPendingWords`
  attention, with its `↻ Sync` action calling
  `plugin.apiAlbumSync({ automatic: false })`, to the Album Schema cabinet header's
  attention. Schema errors win over warnings, and warnings win over the tracks chip. Add
  tests for the chip, its precedence, and the zero-write invariant.

## Verification

In `bob-plugins`:

1. `npm run build` and `npm run build:check`.
2. `npm test`, the full unit and perf suites.
3. `npm run docs:check`.
4. `npm run test:e2e:cabinets`, and the album and track UI e2e wrappers named in
   `docs/albums.md` "Verification", when `xvfb-run` and Obsidian are available. If they
   aren't, report that rather than skipping silently.
5. `bob plugins sync` to deploy to the vault. Follow `AGENTS.md` if the sync refuses an
   overwrite.

In bob-cli: `sase memory init`, `just docs-gen`, and `just docs-check`, when
`memory_glossary` is `true`.

Acceptance:

- An album note (for example `sase_blog_zettel.md`) in Live Preview and Reading shows an
  Album Card with only Schema and Properties cabinets, and the inline `## Records` index
  renders at once with group folds and track `↗` links.
- `-1` / `--` toggle Schema. Group chips in an owner's `[!albums]` catalog jump to the
  right group.
- A track page's Track Card still shows Records and Tracks cabinets with unchanged
  summaries, defaults, and bodies.

Suggested bob-plugins commit subject:
`feat(ledger-tools)!: remove Records and Tracks cabinets from Album Cards`. It retires
visible chrome and the `-2` keycap, like `a20290fe`'s keymap retirement.
