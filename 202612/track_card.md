---
tier: epic
title: "Track Card: make the shipped card own the track page, then make it beautiful"
goal: 'Opening any album track in desktop Obsidian shows exactly one Track Card in place
  of native Properties, the inline title, the stored walk line, and the stored
  `[!track]` callout, in Live Preview and Reading view, with a cold or warm report. The
  card answers what collection this is, what is here, where to go next, and where
  changes belong. Source mode and every card-less reader still see clean stored bytes, a
  real-Obsidian e2e proves all of it, and "Track Card" is its own glossary term instead
  of an alias of Album Track.

  '
phases:
  - id: track-bytes
    title: Honest stored header and additive track report fields (bob-cli)
    depends_on: []
    size: medium
    description:
      "track-bytes: put the tally alone on the stored `[!track]` title line, move the
      membership sentence into the callout body, add `latest` and `breakdown` to each
      `tracks.items[]` report entry, keep TRACK_VERSION 1 so old pages classify stale
      and regenerate, and update goldens and docs/records.md."
  - id: own-the-page
    title: Mount the shipped Track Card reliably in both views (bob-plugins)
    depends_on: []
    size: large
    description:
      "own-the-page: fix the Live Preview and Reading hosts so the card adopts the title
      slot and owns frontmatter with real source text, absorb the stored walk line and
      `[!track]` callout through a track-specific shape check that accepts both byte
      shapes, make identity local-first with the report as a patch, fix the host-level
      defects, split the 999-line host fragment, and replace the stub e2e with a real
      xvfb Obsidian harness."
  - id: card-head
    title: Header polish, truthful state, and actions (bob-plugins)
    depends_on:
      - track-bytes
      - own-the-page
    size: medium
    description:
      "card-head: build the divider tile, kicker, title, and data-driven dek chips with
      snapshot-coherence rules; add one provenance slot (quiet Generated cue or a
      truthful state pill wired to the sync flight); replace the broken header `↗
      Record` action with `＋ <noun>` and `⊞ Schema`; add the empty-track teaching
      strip."
  - id: card-floor
    title: Cabinets, rail, and body styling (bob-plugins)
    depends_on:
      - card-head
    size: medium
    description:
      "card-floor: make the Records cabinet closed by default with occurrence-exact row
      mapping, fix the cursor-relative open-record command, add the Tracks cabinet to
      the Track Card, give the read-only Properties cabinet a truthful stamp and locked
      `+` editor, refine the rail, and fix the body CSS for record sections and featured
      quotes."
  - id: acceptance
    title: Acceptance matrix, docs, and the glossary split
    depends_on:
      - card-floor
    size: medium
    description:
      "acceptance: run the full real-Obsidian matrix over the representative track set
      in both themes, attach screenshots, finish the plugin and bob-cli docs, deploy
      with `bob plugins sync`, and apply the approved glossary and decision memory
      changes."
decisions:
  glossary_track_card:
    ask:
      Add a `track-card` glossary strand and retarget `album-track`, `property-card`,
      and `cabinet` to it?
    memory:
      - glossary:track-card
      - glossary:album-track
      - glossary:property-card
      - glossary:cabinet
    default: true
    requested:
      I want to start rendering a new "track card" (this glossary term should be
      re-defined--it should not be an alias for album track) at the top of album tracks.
    answer: true
  decision_track_header:
    ask:
      Record a new decision that the Track Card absorbs the stored track header only
      while it is mounted and shape-matched?
    memory:
      - decisions
    default: false
    answer: false
proposed_by: bbugyi200.athena.1ju
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-04 06:15:13
status: wip
---

- **PROMPT:**
  [prompts/202612/track_card.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/track_card.md)

# Track Card: make the shipped card own the track page, then make it beautiful

## Why this plan looks the way it does

Bryan's task `bob#^track-cards` asks to replace the header that album track pages show
today with a new property card (a "track card"), and to add a "track card" glossary
term. The consolidated research `research:202612/track_card/track_card__final.md` (Bryan
agrees with all of its requirements; memory changes are gated by this plan's decisions)
found the central fact: **this is not a greenfield feature.** A Track Card species
already shipped in bob-plugins (epic `bob-cli-tz`: model `249ze`, host `249zf`, UX
`249zg`, Records cabinet `241te`, rail, edit guard, Restore, CSS, `docs/track-card.md`).
The screenshot in the task is that card **failing to render**. I re-verified the
load-bearing defects in source at bob-plugins `cdefbc4d` and bob-cli `771d3711`:

- `buildTrackCardDecorations()` (`249zf-track-card-host.js` ~845–918) builds the card,
  never calls `propertyCardAdoptTitle(view.dom, …)`, has no `WidgetType` fallback, and
  returns `Decoration.none`. In Live Preview, Bryan's mode, the fresh card is dropped.
  The Notebook (`249i` ~520–625) and Ref (`249s` ~540–610) hosts adopt the title slot
  and fall back to a widget.
- Live Preview passes `card.querySelector(".bob-property-card-foot")` instead of `card`
  as the ownership mount, so native Properties would stay visible even with the card up.
- `paintTrackCardReading()` passes `""` as `sourceText` to `trackCardOwnMounted` on both
  paths. `trackCardSourceTextFor()` reads only a cache that Live Preview fills; there is
  no `vault.cachedRead` fallback like `notebookCardEnsureSource`. In Reading view the
  frontmatter ownership refuses, and the card stacks on top of native Properties.
- `trackCardModel()` returns `null` unless the cached report carries `album_tracks_v1`
  and the album entry, so a cold report or release-train version skew unmounts an
  otherwise healthy card.
- `trackCardStatePill()` maps `stale` → "Refreshing…" and `missing` → "Missing —
  syncing…" with no operation input. That is false whenever no sync is running, and unit
  tests pin it.
- `"track"` is missing from the created-stamp `silent` list
  (`240m-plugin-property-card-created.js:191`), so every card prints a false
  `no created date`.
- `scripts/obsidian-track-ui-e2e.cjs` `realRun()` always fails with "staged but not
  executed", and the wrapper treats `UNRUN:` as a skip. The "real-Obsidian proof" never
  ran, and nobody noticed.
- bob-cli `track_render.rs` writes `> [!track] {tally} Every {noun} in [[…]]` with
  `whose …` continuing on the next line. Every card-less reader sees one sentence split
  across the bold callout title and its body, and the plugin scrapes the dek back out
  with a brittle `/\sEvery\s/` regex.
- `249zf-track-card-host.js` is 999 lines. The bob-plugins limit is 1000 per hand-edited
  fragment, so any fix must split it first.

So the work is: **(1) make the shipped card reliably own the page, (2) fix the stored
bytes, (3) polish it into something beautiful, (4) split the glossary.** No research leg
recommended a parallel implementation. Dataview or Bases, render-time body hydration,
write-back editing, and deleting the stored header were each rejected, and every one
would reopen `decisions:album-tracks-are-stored-projections`.

## Governing decisions

- `decisions:album-tracks-are-stored-projections`: tracks stay stored, Bob-owned, and
  read-only, and `bob albums sync` is their only writer. The card paints; it never
  writes the vault or spawns bob, except through the existing single-flight sync and
  Restore flows.
- `decisions:cabinets-absorb-catalogs-at-render-time`: stored bytes stay byte-for-byte
  bob's. Nothing hides without a working stand-in. Source mode, mobile, embeds, hover
  previews, print, and uncertain evidence show the stored header. The track header rule
  below extends this precedent to the walk line and `[!track]` callout (see the
  `decision_track_header` memory decision).
- `decisions:tree-notes-walk-sibling-rings`: the rail is the card's floor, below every
  cabinet, and positions are painted live, never written.
- `decisions:bob-cli-releases-ride-a-daily-train`: the bob-cli phase rides the train.
  Never edit `Cargo.toml` versions or `CHANGELOG.md`. Use no `!`: the JSON change is
  additive, and old pages regenerate as stale.
- `decisions:mac-capture-is-a-thin-client`: Bob Mac Capture is untouched.
- `decisions:decision-rules-are-read-at-planning-time`: phase workers inherit these
  citations and do not re-litigate them.

## Design (Claude leads the design)

The spec is the reader's four questions: _What collection am I reading? What is here?
Where can I go? Where do changes belong?_ One card answers all four, and nothing on it
is chrome Bryan has to read past.

```text
┌───────────────────────────────────────────────────────────────────────────────┐
│ ┌─▔▔─┐  TRACK · 📇 SASE Blog Zettel · SECTION           [＋ Zettel] [⊞ Schema] │
│ │ 🔁 │  Turn < Session < Clan < Tribe                                         │
│ └────┘  6 of 50 zettels · 🌱 6 Seed · newest Dec 3                 ◇ Generated │
│                                                                               │
│ ▸ Records · 6 zettels                                                     2   │
│ ▸ Tracks · 22 tracks · 2 fields                                           1   │
│ ▸ Properties · 6                                     generated · current  0   │
│ ───────────────────────────────────────────────────────────────────────────── │
│ ‹ 🧠 Memory              📇 SASE Blog Zettel · 6 of 16               Gates 🚦 › │
│                          ▮▮▮▮▮■▮▮▮▮▮▮▮▮▮▮                            ⇄ Status  │
└───────────────────────────────────────────────────────────────────────────────┘
## Agents Are Single-Turn        ← stored record sections continue, styled calmly
↗ Zettel · 🌱 Seed · Added 2026-12-03
```

The themed mock in
`research:202612/track_card/track_card_design__cld_assets/04_proposed_track_card.png` is
the visual target, with the tile and provenance-slot changes below.

### Head (what collection, what is here)

- **Tile: a new `divider` tile form.** The album card is a `stack`, a record card is a
  `sheet`, and a track is the **index divider** you flip to inside the stack. The tile
  is a card silhouette with a raised tab on its top edge. The form names the species in
  grayscale and forced-colors, as every other species' form does; hue never does. The
  tab's horizontal offset steps with the choice's position in its field ring, quantized
  to five stops, like staggered physical dividers. It sits at the left stop when the
  position is unknown and never animates. The face shows the choice label's leading
  emoji in the album hue, else the Lucide `tag` icon. Remove the hardcoded `💿` fallback
  and the `disc-3` species icon: a track is not music (`glossary:album-track`).
- **Kicker.** `TRACK · <album emoji> <Album title> · <FIELD LABEL>`. The album crumb is
  a real link to the album note. Only the album crumb truncates, with an ellipsis; the
  kicker never wraps.
- **Title.** The choice label, with its leading emoji moved into the tile. It wraps
  naturally, and the file stem never leads the page.
- **Dek chips, from data, never scraped prose.** The primary tally (`6 zettels`, group
  chips such as `🌱 6 Seed`) comes from the **stored** `[!track]` title line: the same
  snapshot as the body the reader sees. The parser accepts the new shape (the whole
  title line is the tally) and the old shape (the text before `Every`). Report data
  joins the stored numbers only when the report item's state is `current`, so two
  snapshots never mix: then `of N` (the album's record total, the number the Album Card
  shows), `newest <Mon D>` (from `latest`), and group chips that link to the sibling
  track for that group value when that field is tracked (from `breakdown`). Otherwise
  the chips are static stored text. The noun uses `entry.singular`, never
  `plural.replace(/s$/, "")`.
- **One provenance slot** at the right of the dek row says how this page relates to its
  sources, with exactly one message at a time:

  | Report item state    | Sync flight         | Slot shows             | Action                         |
  | -------------------- | ------------------- | ---------------------- | ------------------------------ |
  | unknown or cold      | any                 | `◇ Generated` (quiet)  | —                              |
  | `current`            | any                 | `◇ Generated` (quiet)  | —                              |
  | `stale` or `missing` | queued or running   | `Refreshing…`          | —                              |
  | `stale` or `missing` | idle                | `Needs refresh`        | `Refresh` (single-flight sync) |
  | `stale` or `missing` | last attempt failed | `Couldn't refresh`     | `Retry`                        |
  | `edited`             | any                 | `Edited by hand` (red) | `Restore` (existing confirm)   |

  `Generated` is a button-less caption with an accessible description: "Assembled by bob
  from the zettels whose Section is …; edit the zettels, not this page." The CLI command
  string stays in the stored fallback and the docs, out of the reading header. A small
  polite live region announces refresh outcomes.

- **Actions (top right).** `＋ <Noun>` copies a capture draft seeded with this choice:
  `Name @<album>/` (the Album Card's existing route), then a newline and
  `- <field>:: <choice key>`. The Notice names what was copied. `⊞ Schema` is the
  visible `=`: it opens the album Schema Card at `track_field`, with the tooltip "Album
  field settings — edits the album's schema, not this page". Remove the header
  `↗ Record` action: it always opened record #1 while its tooltip said "under the
  cursor", and each record's meta line already carries `↗ <Noun>`.
- **Empty track.** About 21% of live tracks are intentionally empty. They are valid
  pages, not errors. The dek is replaced by one quiet teaching strip: "No zettels in
  this section yet. Set Section to 🔁 Turn… on a zettel, or press ＋ Zettel." The
  Records cabinet is omitted (`glossary:cabinet`: empty catalogs get none). Nothing ever
  implies that a refresh will populate an intentionally empty track.

### Floor (where can I go)

- **Cabinets, fixed family order, all closed by default on tracks.**
  - **Records** (`-2`, present only with ≥1 record): a jump list of member H2s. Rows map
    to sections by source position plus occurrence, never first title match, so
    duplicate titles jump correctly. A trailing `↗` per row opens the source record. The
    cabinet stays closed by default on tracks regardless of
    `cabinets.all.records.open_up_to`, because there it duplicates the H2s just below.
    Opt in with `cabinets.track.records`.
  - **Tracks** (`-1`): the album's tracklist from the Album Card's Tracks cabinet
    provider (`241tf`). It has one row per tracked field, chips with counts, this
    track's chip filled in the album hue, and empty chips dashed. The rail shows
    neighbours; this shows the map. Opt in with `cabinets.track.tracks`.
  - **Properties** (`-0`): read-only. The foot stamp reads `generated · <state>`, never
    `no created date`. `+` opens the generic Property Editor with every managed key
    locked.
- **Rail (the card's floor).** The step row reads `‹ prev · <album> · k of n · next ›`.
  "k of n" is the choice's position in the field ring, said so in the docs. The group
  row has both arms at three or more tracked fields, a single `⇄ <Field>` arm when the
  previous and next fields are the same (two fields), and is hidden with one field. Keys
  are unchanged: `[n`/`]n` walk the choice ring with wrap, `[N`/`]N` jump fields,
  `-`/`-0`/`-1`/`-2`/`--` work the cabinets, and `=` and `+` as above.
- **Body (scoped CSS only).** Each record H2 gets a single hairline, with none above the
  first; the Reading double border comes from styling both `.el-h2` and its `h2`. The
  meta line is muted. The featured-claim pull-quote gets a 2px album-hue bar, scoped to
  the blockquote directly after a record's meta line, so authored quotes inside record
  bodies keep their own look. Fix the invalid `--callout-color` value in the `[!track]`
  fallback CSS; it needs an RGB triple. Add no per-H2 widgets and no heading click
  handlers.
- **Narrow panes (<28rem).** Actions wrap below the dek, and the step row collapses to
  `‹ k/n ›` with full accessible names. Never scroll horizontally or show a sticky
  overlay.
- **Accessibility.** Use real links for destinations and buttons for operations.
  Cabinets get disclosure semantics (`aria-expanded`, Enter/Space). Focus stays visible
  and stable across refreshes. Muted text keeps at least 4.5:1 contrast, rail controls
  are at least 24×24, and reduced-motion and forced-colors are honored.

### Ownership and absorption rule (reliability)

- **Local-first identity.** The full head paints synchronously from the exact path
  (`<album>/tracks/<field>/<key>.md`), `type: "[[track]]"`, frontmatter, the stored
  header text when available, and the album note's cached metadata. `album_tracks_v1`
  becomes a **patch gate, not a mount gate**: report-derived parts (state, ring
  position, `of N`, `newest`, chip links, Tracks cabinet, Restore) appear only when the
  report carries the capability and the album entry. A cold report never unmounts the
  card or flashes native Properties.
- **Native Properties** hide only under the family rule: title slot owned, `props_v1`,
  and confirmed real source text. Both views pass the card itself as the ownership
  mount.
- **The stored walk line and `[!track]` callout** hide only while the card is mounted
  **and** the first body lines still match the bob-generated header shape in the current
  source. The shape is one walk line made only of wikilinks and separators, then a
  `[!track]` head and its contiguous `>` lines, in either byte shape. A hand-edited
  header fails the check and stays visible. A page whose body was edited but whose
  header is intact still absorbs, and the red `Edited by hand` pill tells the truth.
- **Everything uncertain fails open** to the stored header and native Properties: Source
  mode, mobile, embeds, hover previews, print and PDF export, a failed mount, unload,
  and cold or contradictory evidence. The bytes fix makes that fallback presentable on
  its own.

### Deferred, explicitly

In-card filters and search, cross-filter bars, render-time body hydration, write-back
editing, mobile cards, per-H2 widgets, cover art, any new CLI noun or flag, and
automatic record creation. The 88-record `eat/tracks/status/liked` page renders fine as
native Markdown, so a Records-cabinet filter is a later proposal if real use demands it.

## Phase `track-bytes`: honest stored header and additive report fields (bob-cli)

Work in this bob-cli repo. Read the `docs.md` reference memory before editing `docs/`.

1. **Stored header bytes** (`src/native/albums/track_render.rs`, ~lines 105–140):
   - Line 1: `> [!track] {tally}`, the tally only.
   - Line 2: `> Every {noun} in [[{stem}|{Album}]] whose {Field} {is|includes} {Label}`,
     ending in `.` or the existing empty-track instruction.
   - Line 3: unchanged (`> Generated by \`bob albums sync\` — edit the {plural}, not
     this page.`).
   - Keep every word; only the line split changes.
2. **Keep `TRACK_VERSION = 1`.** `classify_track` marks a page `stale` when its trailer
   digest verifies under the same version, so every existing page regenerates on the
   next sync. Bumping the version would classify every live page `edited` and strand it.
   Add a regression test: a page rendered in the old shape, with a valid v1 trailer,
   classifies `stale`, and sync rewrites it to the new shape.
3. **Additive `tracks.items[]` fields** in `bob albums list|check -f json`
   (`tracks_sync.rs` `to_json`, carried from the same membership and grouping that
   render the page, so a `current` item agrees with its stored bytes by construction):
   - `latest`: the newest member's Added date (the same source as the meta line's Added
     date) as `YYYY-MM-DD`, or `null`.
   - `breakdown`:
     `{ "field": <grouping field key>, "groups": [{ "value", "label", "count" }], "needs_status": <n> }`,
     listing the nonempty groups in the same order as the stored tally fragments. It is
     `null` when the album has no status grouping field or the track's own field is that
     grouping field (the existing tally rule).
   - Existing keys are unchanged. There is no new capability, since the fields are
     additive under `album_tracks_v1`, and consumers must tolerate their absence.
4. Update the goldens (`tests/fixtures/albums/tracks/*.golden.md`) and
   `tests/cli/albums_sync.rs`. Add JSON assertions for `latest` and `breakdown`,
   including the null cases and an empty track.
5. **Docs.** In `docs/records.md` ("Album tracks"), describe the callout's three lines,
   the new item fields, and one sentence: "In Obsidian, Bob Ledger Tools frames the page
   with the Track Card", linked to the plugin's Track Card reference. Run
   `just docs-check`.
6. Run `just lint` and `just check`. Commit as `feat(albums): …` with no `!`. Ship it
   through the train only.

Done when: the goldens show the new header shape, old-shape v1 pages classify `stale`,
the JSON fields are documented and tested, and the gates pass.

## Phase `own-the-page`: mount the shipped Track Card reliably (bob-plugins)

Open bob-plugins with `/sase_repo` and read its `AGENTS.md`. Run `npm ci`. Every change
goes through `src/` fragments and `npm run build`; never hand-edit `main.js`. Keep each
fragment at or below 1000 lines.

1. **Split the host first.** Before fixing, move `249zf-track-card-host.js` into
   cohesive fragments (for example host core, Live Preview host, Reading host, and a
   header-region absorber) registered in `src/fragments.json` order. The split must not
   change behavior; its tests must stay green on their own.
2. **Live Preview.** Port the Notebook and Ref host pattern: call
   `propertyCardAdoptTitle(view.dom, card, { recognizer, onMount, … })`. On
   `slot`/`onMount`, own frontmatter with the editor's doc text and **`card`** as the
   mount. Otherwise insert a `WidgetType` block widget at the frontmatter end and
   release ownership, exactly like `249i` ~560–625. Remove the foot-node mount.
3. **Reading.** Add `trackCardEnsureSource(path)`, modeled on `notebookCardEnsureSource`
   (`vault.cachedRead`, then schedule a refresh), and pass real source text on both the
   `onMount` and slot paths. Never pass `""`.
4. **Title recognizer.** Track pages have no H1; their first body line is the stored
   walk line. Add a track recognizer (`requireHeading: false`, like
   `recordSheetTitleRecognizer`) and stop using `propertyCardHomeTitleRecognizer` for
   tracks. The inline title hides through kit title ownership.
5. **Header absorber.** Replace the generic catalog scanner
   (`propertyCardCatalogRegionRowsManaged`, which rejects rows without `[[…]]`) with a
   track-specific shape check for the walk line plus `[!track]` callout region. It
   accepts both byte shapes (fixtures for each), is keyed to the current source
   fingerprint, and absorbs in Live Preview and Reading only while the card is mounted,
   per the ownership rule.
6. **Local-first model.** `trackCardModel` stops returning `null` for a missing
   capability or album entry. Identity comes from path, frontmatter, stored header, and
   album-note metadata. Report data is an optional patch, and report state `unknown`
   shows no pill. Keep returning `null` only for non-track paths or a wrong `type`.
7. **Host defects.**
   - Remove the duplicate `propertyCardCabinetsAssemble` call (an orphaned empty
     container and a dropped `-1` keycap).
   - Add `"track"` to the created-stamp `silent` list.
   - Add `scheduleTrackCardRefresh` to the boot capability-confirmed refresh hook.
   - Drop the hardcoded `💿` tile fallback; use the species icon until `card-head` lands
     the divider tile.
   - Remove the over-broad `[!quote]` title hiding that hits authored quotes.
8. **Real e2e.** Make `scripts/obsidian-track-ui-e2e.cjs` real by porting the album UI
   harness (`obsidian-album-ui-e2e*.cjs`).
   - **Setup.** Use `xvfb-run -a` with a fresh `/tmp` scratch vault, never `~/bob`.
     Build a fixture album with a real `bob` (`BOB_BIN`) and `bob albums sync`. Cover a
     multi-field album, an empty track, an edited track, and a single-choice field.
   - **Probes in both orders** (Live-Preview-first and Reading-first), with a cold
     source cache and a cold report:
     - exactly one card;
     - native Properties, the inline title, the walk line, and the `[!track]` callout
       are hidden;
     - Source mode shows all stored bytes;
     - an edited header stays visible while an edited body's header absorbs;
     - `]n`/`]N` navigate;
     - no `no created date` text appears.
   - **Skip semantics.** The wrapper may report `UNRUN:` only when Obsidian, `xvfb-run`,
     or the bob binary is genuinely absent. On athena all three exist, so this phase
     must run the harness for real. A skip is not proof.
9. **Unit tests.** Rewrite the tests that pin broken behavior: the capability-gate
   `null` and the stale → "Refreshing…" label. Until `card-head` lands the truthful
   slot, show no pill for stale or missing. Add tests for both byte shapes, local-first
   mounting, and ownership-mount identity.
10. Update `docs/track-card.md` (ownership rule, local-first, fail-open list). Run
    `npm test`, `npm run docs:check`, and `bob plugins sync`.

Done when: the real harness passes on athena in both views and both orders, and the
`turn` fixture shows one card with no native Properties, walk line, or callout above the
first record H2.

## Phase `card-head`: header polish, truthful state, and actions (bob-plugins)

Implement the **Head** section of the design exactly:

- the `divider` tile form (kit species entry, `240g` tile builder branch, CSS for light,
  dark, and forced-colors, a quantized tab offset, and the Lucide `tag` fallback icon);
- kicker truncation;
- dek chips with the coherence rule, both byte shapes, `entry.singular`, and
  `latest`/`breakdown` consumed only when present and only for `current` items;
- the provenance slot, with its truth table wired to `albumSyncFlight`, the album report
  state, and the last sync outcome; delete the old `trackCardStatePill` labels;
- the `＋ <Noun>` and `⊞ Schema` actions, with `↗ Record` removed from the header;
- the empty-track strip.

Verify the seeded capture draft (with `Name` replaced) against `bob capture --dry-run`.
It must plan a record carrying the track's field value, for both a scalar and a list
Choices field. Extend the real e2e with probes for:

- the tile form attribute;
- dek text for warm, cold, and stale reports;
- each provenance-slot row (simulate queued, running, failed, and edited);
- clipboard text from `＋`;
- `⊞ Schema` opening the Schema Card at the field;
- the empty-track strip with no Records cabinet.

Update `docs/track-card.md`. Run `npm test`, `npm run docs:check`, and
`bob plugins sync`.

## Phase `card-floor`: cabinets, rail, and body styling (bob-plugins)

Implement the **Floor** section of the design:

- Records cabinet closed by default on tracks, with `cabinets.track.records` opt-in,
  occurrence-exact row mapping, per-row `↗`, and omission when empty;
- the cursor-relative "open record" palette command, fixed to use the real cursor
  position and the same occurrence mapping;
- the Tracks cabinet on the Track Card, reusing the `241tf` provider with the current
  chip filled and empties dashed, closed by default, with `cabinets.track.tracks`
  opt-in;
- the read-only Properties stamp and the locked-key `+` editor;
- rail refinements (center `album · k of n`, single `⇄` arm, hidden group row, narrow
  collapse);
- body CSS (single hairline, muted meta, scoped pull-quote, valid `--callout-color`);
- accessibility for the floor.

Extend the real e2e with probes for:

- cabinet order and keycaps `-0`/`-1`/`-2`;
- default-closed state despite `open_up_to: 5`;
- jumps to duplicate titles;
- Tracks cabinet chip states;
- rail arms at one, two, and three tracked fields;
- computed styles (one border per record H2, a pull-quote only at the claim position);
- narrow-pane layout.

Update `docs/track-card.md` and `docs/cabinets.md`. Run `npm test`,
`npm run docs:check`, and `bob plugins sync`.

## Phase `acceptance`: acceptance matrix, docs, and the glossary split

1. **Representative set.** Run the full real-Obsidian matrix over a scratch copy of
   these live-vault shapes:
   - the long `Turn < Session < Clan < Tribe` title;
   - an empty track;
   - the 88-record `eat/tracks/status/liked`;
   - an emoji-less `subscriptions` cadence label;
   - a single-choice field;
   - duplicate record titles;
   - a 16-choice field.

   Check light and dark themes, a narrow pane, 200% zoom, and a keyboard-only pass. Save
   screenshots of each view and theme with `sase artifact create` for Bryan's review,
   and fix any defect found. Defects outside this epic's scope become
   `PROPOSED FOLLOW-UP:` notes on the phase bead.

2. **Docs.** Do a final consistency pass over bob-plugins `docs/track-card.md`,
   `docs/cabinets.md`, and `docs/albums.md`, and over bob-cli `docs/records.md`
   (cross-links both ways). Run `npm run docs:check` and `just docs-check`, then
   `bob plugins sync`.
3. **Memory** (use `/sase_memory_write`; follow existing strand format, such as
   `glossary:ref-card`; then run `sase memory init`). Write each memory change against
   the behavior that actually shipped.

   > [!decision] glossary_track_card Add the `glossary:track-card` strand. Draft, to be
   > settled against the shipped behavior: "The note-top [[property-card]] for an
   > [[album-track]] page. Bob Ledger Tools paints it in desktop Live Preview and
   > Reading view in place of native Properties and the page's stored header (walk line
   > and `[!track]` callout), which stay byte-for-byte in the file for Source mode,
   > mobile, GitHub, and PDF readers. A divider tile wearing the choice emoji in the
   > album hue and a `TRACK · <Album> · <Field>` kicker lead the choice-label title and
   > a tally dek; an empty track teaches how to fill it. One provenance slot reads
   > Generated, or says truthfully that the page needs a refresh, is refreshing, could
   > not refresh, or was edited by hand (with Restore). Records, Tracks, and read-only
   > Properties cabinets stack above the field-walk rail at the card's floor. `=` opens
   > the album Schema Card at this track's field; `＋ <noun>` copies a capture draft
   > seeded with this choice. Identity paints local-first; the album report only patches
   > state and context. Painting never writes the vault or spawns bob; anything
   > uncertain shows the stored header and native Properties. Not the track page itself,
   > the Album Card's Tracks cabinet, an [[album-card]], or a [[record-card]]." Link
   > `docs/track-card.md`.
   >
   > In the same change, give `glossary:album-track` the aliases `track` and
   > `track file` only, change "In Obsidian, the Track Card frames the page." to "In
   > Obsidian, a [[track-card]] frames the page.", and add `[[track-card]]` to its See
   > list. Remove the alias first so the new strand's keyword resolves to the new file.
   >
   > Also correct two strands that the split and this epic's work would otherwise leave
   > false:
   >
   > - In `glossary:property-card`, replace "[[album-track]] Track Card views" with
   >   "[[track-card]] views". Replace "Track Cards gate on `props_v1` plus
   >   `album_tracks_v1`" with the local-first rule: Track Cards gate on `props_v1`, and
   >   `album_tracks_v1` only patches report-derived state. Keep "every key is
   >   read-only, and `=` opens the album Schema Card".
   > - In `glossary:cabinet`, change "Records on an [[album-track]] Track Card" to
   >   "Records and Tracks on a [[track-card]]".

   > [!decision] decision_track_header Add a decision record, for example
   > `decisions:track-header-absorbs-only-when-owned`, in the web's required shape
   > (Applies to, Claim, Why with rejected alternatives, Cost, Reopens when, Evidence
   > citing this epic's commits). It states the claim from the Ownership and absorption
   > rule section above. Rejected alternatives: deleting the stored header, hiding it
   > without a shape check, and render-time hydration. If the decision is off because no
   > human reviewed the plan, record a `PROPOSED FOLLOW-UP:` note on the phase bead. If
   > Bryan turned it off, file nothing.

Done when: the matrix passes with screenshots attached, docs pass both gates, the plugin
is deployed, and the approved memory changes are republished.

## Cross-phase rules

- Every bob-plugins phase extends the same real harness. A phase is not done until its
  probes pass in a real run on athena; `UNRUN:` there is a failure.
- Every bob-plugins phase ends with `npm test`, `npm run docs:check`, and
  `bob plugins sync`, and follows the repo's deployment rules if sync refuses an
  overwrite.
- The plugin always tolerates both stored byte shapes and both report shapes (with and
  without `latest`/`breakdown`). The installed `bob` reaches the new bytes only after
  the daily train, and the vault only after the next sync.
- Painting never writes the vault and never spawns bob. The only writers remain the
  existing single-flight `bob albums sync` (auto-refresh, Refresh/Retry) and the Restore
  flow.
