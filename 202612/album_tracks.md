---
tier: epic
title: "Album tracks: read one slice of an album as one beautiful page"
goal: "Every declared value of an album's Choices fields gets a bob-owned, read-only
  Markdown page at `<album>/tracks/<field>/<value>.md` that holds every matching record
  (fields, featured claim, chrome-stripped body with headings one level deeper) under
  its own H2. `bob albums sync` is the only writer; capture and `bob records` never
  touch tracks; a hand-edited track is reported and never overwritten. In Obsidian a
  Track Card frames the page, and tracks are reachable from the Album Card, Record Card
  chips, the Schema cabinet, and the `]n` / `]N` walk.

  "
decisions:
  glossary_strand:
    ask:
      Add a new `glossary:album-track` strand (Album Track, aka track, track file, Track
      Card) in the acceptance phase?
    memory:
      - glossary:album-track
    default: false
    answer: true
  decision_record:
    ask:
      Record the stored-projection architecture as a new
      `decisions:album-tracks-are-stored-projections` strand?
    memory:
      - decisions:album-tracks-are-stored-projections
    default: false
    answer: true
  glossary_corrections:
    ask:
      Correct the Property Card and Cabinet glossary strands to list the Track Card and
      its cabinets?
    memory:
      - glossary:property-card
      - glossary:cabinet
    corrects:
      The shared family of title-slot album, record, day, period, [[area-card]],
      [[project-card]], [[bank-card]], [[root-card]], [[notebook-card]], [[prose-card]],
      and [[ref-card]] views,
    default: true
    answer: true
phases:
  - id: plugin_guards
    title: "Plugin guards: tracks are never members, records, or accidental notes"
    size: small
    depends_on: []
    description:
      "plugin_guards: in bob-plugins, keep `<album>/tracks/` files out of the album
      watcher and auto-sync, teach both record classifiers and the card species
      precedence the `track` kind, make a missing-track link sync instead of creating a
      note, and insert track links by exact path. Lands before any bob build writes
      tracks."
  - id: track_model
    title:
      "Track model: shared projection, `tracks:` key, membership, and path identity"
    size: medium
    depends_on: []
    description:
      "track_model: move the engine-neutral record projection out of the note-snapshot
      album edition into `albums::projection`, parse the album's optional `tracks:` key,
      validate choice keys as path-safe, reserve the `tracks` stem and `track` noun, and
      add the pure overlapping-membership projector, walk-order filter, and track path
      predicate. No file I/O."
  - id: txn_removals
    title: Guarded deletes in the host-catalog transaction
    size: small
    depends_on: []
    description:
      "txn_removals: teach `host_catalog::txn` exact-preimage file removals that roll
      back by restoring bytes, prune directories they empty, and commit the deletions in
      the same scoped commit, without changing any existing caller's behaviour."
  - id: track_render
    title: "Track render: the Markdown emitter, digest, and state classifier"
    size: medium
    depends_on:
      - track_model
    description:
      "track_render: render one track's exact bytes (frontmatter, walk ring line,
      `[!track]` callout, one H2 per record with meta line, featured callout, and
      demoted chrome-free body, trailer digest), classify an existing file as current,
      missing, stale, edited, or orphan, and pin it all with golden and property tests."
  - id: track_isolation
    title: "Track isolation: tracks stay out of every other bob reader and writer"
    size: medium
    depends_on:
      - track_model
    description:
      "track_isolation: keep track files out of bare-name link resolution, task, stats,
      plan, done, prose, ref, and freshness scans and vault-wide writers; stop `records
      show` reporting them; teach capture's `@album/tracks/...` refusal; add a `track`
      kind to Go To Notes and the props contract; write track links by exact path; guard
      capture lanes with a zero-track-read counter."
  - id: track_sync
    title: "`bob albums sync` writes tracks; list and check report them"
    size: medium
    depends_on:
      - plugin_guards
      - txn_removals
      - track_render
      - track_isolation
    description:
      'track_sync: plan track creates, updates, and deletes from the sync snapshot with
      full-byte member guards, verify them after the write, report per-album `tracks`
      objects, findings, and the `album_tracks_v1` capability in list and check, tag
      `kind: "track"` changes with actions, and document the behaviour and JSON.'
  - id: track_card
    title: "Track Card: the property card, members cabinet, rail, and record styling"
    size: medium
    depends_on:
      - track_sync
    description:
      "track_card: add the `track` property-card species (tile, kicker, title, tally
      dek, state pill), absorb the `[!track]` callout at render time, add a Records
      cabinet of the page's members, paint the walk rail with a `track` navGroups route
      for `]N`, and style record sections with scoped CSS."
  - id: track_card_ux
    title: "Track UX: open the record, edit guard, stale-on-open refresh, Restore"
    size: medium
    depends_on:
      - track_card
    description:
      "track_card_ux: add the open-record-at-this-section command, the first-edit
      notice, the single-flight refresh when a stale or missing track is opened, and the
      confirmed Restore for a track edited by hand."
  - id: track_entry_points
    title: "Entry points: Tracks cabinet, record chips, schema chips, index headings"
    size: medium
    depends_on:
      - track_card_ux
    description:
      "track_entry_points: add the Album Card Tracks cabinet, turn Record Card choice
      chips and Schema cabinet choice chips into track links that land on the record's
      section, and give Records cabinet group headings a quiet track link."
  - id: acceptance
    title: "Acceptance: live backfill, day-one narrowing, real Obsidian, memory"
    size: medium
    depends_on:
      - track_entry_points
    description:
      "acceptance: add the `track.md` type note and day-one `tracks:` narrowing,
      backfill the live vault in one commit, prove idempotence, budgets, and the
      Obsidian experience end to end, apply the accepted memory decisions, and hand
      Bryan the one Excluded-files gesture."
proposed_by: bbugyi200.apollo.research.7g.final.w0
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-03 16:29:52
status: wip
---

- **PROMPT:**
  [prompts/202612/album_tracks.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/album_tracks.md)

# Album tracks: read one slice of an album as one beautiful page

## Goal

Bryan's task `bob#^album-tracks` asks for four things:

- Any album field with a fixed set of values yields files at
  `<album>/tracks/<field>/<value>.md`.
- Track files render fast and lazily.
- Each track file holds one H2 per record that uses that track, with the entire record
  (including its Markdown sections, leveled one step) rendered under it.
- A new "album tracks" glossary strand (see the Memory section: memory writes need
  Bryan's approval in this plan's decisions).

Today an album offers a catalog (the `[!records]` index), a table (`.base` views), and
one-record-at-a-time reading (`[n` / `]n`). Nothing lets Bryan read a _slice_ of a
collection as one document. After this epic:

```text
sase_blog_zettel/tracks/section/memory.md     every 🧠 Memory zettel, claims and notes, in one scroll
sase_blog_zettel/tracks/status/seed.md        every 🌱 Seed zettel, in outline (walk) order
eat/tracks/category/coffee.md                 every ☕ coffee spot with its notes
eat/tracks/status/liked.md                    every 💚 Liked restaurant, morning to night
adventures/tracks/slot/morning.md             every ☀️ morning adventure (list field: one record, many tracks)
```

There is no new command and no new flag. `bob albums sync` (nightly, the plugin's
existing frontmatter auto-sync, opening a stale track, or by hand) keeps the pages
current. `bob ref create eat/tracks/category/coffee` prints a track like any ordinary
note on day one.

This plan implements the consolidated research
`research:202612/album_track_notes/album_track_notes__final.md`. Bryan agreed with every
requirement in it, except memory changes, which this plan gates behind its memory
decisions. The research's open questions are settled at its recommended defaults:

- every declared value of a tracked field gets a file, empty ones included;
- day one narrows `tv` (`tracks: false`) and `subscriptions`
  (`tracks: [status, cadence]`), and `eat` tracks both `status` and `category`;
- record H2s are plain heading text, and the record link leads the meta line;
- tracks are **stored**, bob-owned, read-only projections;
- `podcasts.category` stays open suggest text, so podcasts tracks `status` only.

## Governing decisions

- `decisions:cabinets-absorb-catalogs-at-render-time`: the Track Card and the Album
  Card's Tracks cabinet paint at render time. The stored `[!track]` callout and every
  track byte stay bob's. Nothing hides without a working card or cabinet.
- `decisions:capture-keystrokes-have-latency-budgets`: capture never renders, stages, or
  opens a track. A counter guard proves capture dry-runs read zero track files. The one
  capture-lane change (Go To Notes learns a `track` kind for files it already scans)
  states its bench cost.
- `decisions:hidden-walk-marks-refresh-on-show`: the lazy-refresh precedent. A track
  goes stale quietly and refreshes when it is opened, never on every vault event.
- `decisions:tree-notes-walk-sibling-rings`: the rail is the card's floor and positions
  are painted live, never stored. Tracks are applied deliberately as a _generated_ kind.
  Their whole file is bob's, so the step links are stored like a record's walk line, not
  derived like a tree note's.
- `decisions:vault-root-is-path-canonical` and
  `decisions:bank-hub-is-path-canonical-never-area`: precedent for identity by exact
  path. A file is a track only at its canonical path.
- `decisions:reference-ids-follow-file-stems`: precedent for keys as identity. A track's
  filename is the choice **key**, never its label, so relabeling never moves a file.
- `decisions:q-and-ctrl-bracket-mirror-esc`: the Restore confirmation closes with Esc,
  `q`, and Ctrl+`[`.
- `decisions:mac-capture-is-a-thin-client`: Bob Mac Capture is untouched. It already
  renders unknown Go To kinds with its default symbol.
- `decisions:bob-cli-releases-ride-a-daily-train`: every CLI and JSON change here is
  additive (new keys, a new `kind`, a new capability, a new `action` value). No `!`.
  Never edit the `Cargo.toml` version or `CHANGELOG.md`.
- `decisions:decision-rules-are-read-at-planning-time`: no existing decision governs
  albums or records directly. The `decision_record` memory decision offers to mint one
  so the next planner does not re-litigate stored versus painted.

## Design principles (Claude leads design)

1. **Intuitive.**
   - A track reads like a chapter of the album. Records come in the album's own walk
     order, so `eat/tracks/status/liked.md` runs morning to night like `]n`.
   - Every record keeps its own section headings.
   - Every record is one click from its source (`↗ Zettel`).
   - The page says what it is and how to change it: "edit the zettels, not this page".
   - Tracks are found where Bryan already looks:
     - a Record Card chip opens its track scrolled to that record;
     - the Album Card has a Tracks cabinet;
     - `]n` walks a field's tracks.
2. **Reliable.**
   - One writer: `bob albums sync`.
   - Exact bytes: a pure function of vault bytes, identical on athena, apollo, and the
     Mac.
   - A link-blind digest tells a hand edit from an Obsidian rename. A hand edit is never
     overwritten, and deleting the file heals it.
   - Deletes need an exact preimage and proof that bob wrote the file.
   - Capture and `bob records` never touch tracks.
   - Tracks are invisible to every task, stats, and link index, and to the bare-name
     link resolver.
3. **Beautiful.**
   - The stored page is already a clean document in Source mode, on GitHub, and in a
     PDF.
   - In Obsidian the Track Card frames it: the choice's emoji tile, `TRACK` kicker,
     tally chips, and a live rail.
   - Records read as calm sections: a hairline rule, a muted meta line, the claim as a
     pull-quote in the album hue.
   - Nothing on the page is chrome that Bryan has to read past.

## The track file contract

### Identity

A file is a track only when the whole tuple holds:

- `<album>.md` is a valid root album;
- `<field>` is a tracked Choices field;
- `<value>` is a declared, path-safe choice key;
- the path is exactly `<album>/tracks/<field>/<value>.md`.

Bob owns exactly those paths. Any other `.md` file under `<album>/tracks/` is an
**orphan**. Orphans are reported, and deleted only when their digest proves bob wrote
them.

- **Eligible fields (A1).** Every field whose kind is `Choices`, scalar or `list: true`.
  Text (even with `suggest`), dates, URLs, links, and numbers never mint tracks.
  Eligibility follows `FieldKind::Choices`, never the field name.
- **Selection (A2).** An optional top-level album key `tracks:`, beside `walk_by` and
  `index_group_by`:

  | `tracks:` value  | Effect                                                                                                                                                                     |
  | ---------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
  | absent or `true` | Every Choices field, in schema order.                                                                                                                                      |
  | `false`          | None. Existing bob-written tracks are deleted on the next sync.                                                                                                            |
  | `[field, …]`     | Those fields, kept in schema order. An entry naming an undeclared or non-Choices field is an `album_tracks_invalid` warning for that entry; the valid entries still apply. |
  | any other shape  | `album_tracks_invalid` warning, and that album's tracks are **held**: no creates, updates, or deletes until fixed. A typo never deletes a page or creates a burst.         |

- **Keys are identity (A3).** The filename is the stored choice key (`liked`, `turn`),
  never the label. A key is path-safe when it has one segment and:
  - it is non-empty and at most 64 bytes;
  - it contains none of `/ \ : * ? " < > | # ^ [ ]`, no control characters, and no
    leading `.`;
  - it is not `.` or `..`, and has no trailing space or dot;
  - no other key of the same field differs from it only by ASCII case.

  An unsafe key raises an `album_track_key_unsafe` warning and skips that one track. All
  82 live keys pass.

- **Every declared value gets a file (A4)**, empty ones included, with a teaching empty
  state. Paths, links, and rings stay stable, so a 0↔1 membership flip rewrites one
  callout instead of creating or deleting a file. Deletes happen only on schema events:
  a removed choice or field, or a narrowed `tracks:`.
- **Reservations (A9).**
  - `track` joins `ALBUM_RESERVED_RECORD_IDS` (an album may not name its noun `track`).
  - A record stem `tracks` is refused by `bob records new` and capture, with a hint.
  - Capture `@<album>/tracks/...` keeps refusing, now with a teaching message: "tracks
    are generated by `bob albums sync`; capture into `@<album>/` (new record) or
    `@<album>/<stem>` (existing record)".

### Anatomy (exact bytes)

`sase_blog_zettel/tracks/section/memory.md`, as `bob albums sync` writes it:

```markdown
---
type: "[[track]]"
album: "[[sase_blog_zettel]]"
track_field: section
track_value: memory
title: 🧠 Memory
aliases:
  - SASE Blog Zettel · Section · 🧠 Memory
---

[[sase_blog_zettel/tracks/section/the_agent_cli|‹ 🤖 Agent CLIs]] ·
[[sase_blog_zettel|↑ SASE Blog Zettel]] ·
[[sase_blog_zettel/tracks/section/turn|🔁 Turn \< Session \< Clan \< Tribe ›]]

> [!track] 3 zettels · 🌱 3 seed Every zettel in [[sase_blog_zettel|SASE Blog Zettel]]
> whose Section is 🧠 Memory. Generated by `bob albums sync` — edit the zettels, not
> this page.

## AGENTS.md Files are Not Enough

[[sase_blog_zettel/memory|↗ Zettel]] · 🌱 Seed · Added 2026-11-17

> [!quote] Claim AGENTS.md files are not enough. SASE adds structure to agentic memory.

### Notes

- 2026-11-22: I've implemented memory every wrong way possible, so I have to be
  converging on a solution soon, right?... Right?!

## Glossary and Decisions Memory Webs

[[sase_blog_zettel/glossary_and_decisions_memory_webs|↗ Zettel]] · 🌱 Seed · Added
2026-11-21

> [!quote] Claim _Not written yet_

## Skills should be Procedural Memories

…

<!-- bob:track v1 sha256:3f2a…(64 hex) -->
```

The rules behind every line:

- **Frontmatter.**
  - Keys appear in exactly this order: `type`, `album`, `track_field`, `track_value`,
    `title`, `aliases`.
  - There is **no `parent`**. The registry's `album_child_reparent` check and the
    plugin's membership watcher both key on `parent`, and the `album:` key avoids both
    with zero classifier edits.
  - Generated files are exempt from the vault convention that new notes carry a
    `parent`. `bank.md` and `root.md` are the existing path-canonical precedent.
  - The prefixed `track_field` / `track_value` keys avoid Obsidian's vault-wide
    property-type registry colliding with a record field named `field` or `value`.
  - `title` is the choice label.
  - The single alias is `<Album title> · <Field label> · <choice label>`, so Quick
    Switcher finds "restaurants liked" even though `liked.md` exists in four albums.
  - YAML scalars are emitted with the same quoting helper `albums::create` uses.
- **Walk line.** The tracks of one field form a ring in declared choice order, empty
  tracks included, wrapping. The line uses the record walk line's exact grammar and
  `sanitize_walk_label`:

  ```text
  [[<album>/tracks/<field>/<prev>|‹ <Prev label>]] · [[<album>|↑ <Album title>]] · [[<album>/tracks/<field>/<next>|<Next label> ›]]
  ```

  - A single-value field writes only the hub link.
  - A two-value field points both arms at the other track.
  - No position count is stored. "5 of 16" is painted live by the rail.

- **`[!track]` callout.**
  - The head is the tally: `N <plural>` plus the album's status (auto group field)
    breakdown in declared order, nonzero groups only, reusing `index::tally_text`. The
    breakdown is omitted when the track's own field _is_ that group field, so
    `eat/tracks/status/liked.md` says just `88 restaurants`.
  - Line two describes the track. A scalar field reads
    `whose <Field label> is <choice label>`; a list field reads
    `whose <Field label> includes <choice label>`.
  - Line three: "Generated by `bob albums sync` — edit the <plural>, not this page."
  - **Empty state:**

    ```markdown
    > [!track] No zettels yet Every zettel in [[sase_blog_zettel|SASE Blog Zettel]]
    > whose Section is 🛠️ Tools lands here. Set `section: tools` on a zettel, or capture
    > `Title @sase_blog_zettel/` with `- section:: tools`.
    ```

- **One H2 per member, in walk order.** Members are the album's canonical walk sequence
  (`walk::project_walk`: `walk_by` groups in declared order then title and path, else
  title and path), filtered to the track's members.
  - On the walk field's own tracks this degenerates to title order.
  - The H2 is the record's plain title, escaped with the walk-label/inert-text rules.
  - There is no link in the heading, so anchors, Outline, PDF bookmarks, and
    `[[track#Heading]]` stay clean.
- **Meta line** (one paragraph directly under the H2, fields joined by `·`):
  1. `[[<album>/<stem>|↗ <Record label>]]`, the open affordance. `<Record label>` is
     the album's record `label`, else the capitalized noun.
  2. Schema fields in schema order, except featured fields (rendered below), hidden
     non-schema keys (`lid`, `source_*`), and the track's own field:
     - **The track's own field.** It is omitted when scalar. On a list field, the
       record's _other_ values stay as `also <label>, <label>`.
     - **Choices** render as their labels, with list values joined by `, `.
     - **Text, number, link, and URL** fields render as `<Label>: <value>`. Links stay
       wikilinks with their authored alias. URLs become `[<host> ↗](<url>)`.
     - **Dates** render as `<Label>: YYYY-MM-DD`.
     - **A missing required value** renders as `⚠️ <Label> missing`; **an invalid
       value** as `⚠️ <Label>: <raw>`.
     - Empty optional fields are omitted.
  3. `Added YYYY-MM-DD` from `created`, last.
- **Featured field (shared rule).** Text, non-list, no `suggest`, and the album-wide
  longest value is at least 80 characters. Today only zettel `claim` qualifies.
  - It renders as `> [!quote] <Field label>` with the value, one paragraph per line.
  - A stub value (`...` or punctuation only) renders as `> *Not written yet*`.
- **Body projection (A6/A7).** The record body with chrome stripped by the shared
  projection:
  - the walk/nav line;
  - a redundant H1 equal to the title;
  - empty `## Notes` sections;
  - legacy `## Source` sections (always omitted in tracks).

  Then, outside code fences (the shared `markdown` fence parser, never a naive backtick
  toggle):
  - **Headings go one level deeper.** H1 and H2 become H3, H3 becomes H4, … H5 becomes
    H6. H6 becomes a bold paragraph. Setext headings convert to ATX at their demoted
    level.
  - **Block IDs are stripped**, both trailing ` ^id` and standalone `^id` lines, so no
    block ID is ever duplicated.
  - **Footnotes are namespaced** to the record stem (`[^1]` → `[^memory-1]`, references
    and definitions alike).
  - **Same-note links are re-pointed** at the record (`[[#Notes]]` →
    `[[sase_blog_zettel/memory#Notes]]`, `[[#^x]]` likewise).
  - **Task-shaped lines are neutralized** (`- [ ] x` → `- ☐ x`, `- [x] x` → `- ☑ x`).
    Records hold no tasks (`records check` errors on them), and this guarantees no
    scanner ever sees a task in a track.
  - Embeds, callouts, tags, tables, and other links pass through unchanged.

  A record with no featured value and no body is just its H2 plus meta line.

- **Trailer.** The last line is `<!-- bob:track v1 sha256:<64 hex> -->`. The digest is
  SHA-256 over every byte before the trailer line (LF endings) after collapsing each
  `[[…]]` and `![[…]]` span to `[[]]`. This link-blind digest is what makes Obsidian's
  `alwaysUpdateLinks` rewrites and bob's own link repair look like _staleness_, never
  like a hand edit, while any human text edit changes it.
- **Determinism.** The file is a pure function of the album note bytes and member note
  bytes:
  - no clock, host name, or relative age;
  - LF endings, one trailing newline, exactly one YAML document;
  - dates come only from records.

  So athena, apollo, and the Mac produce identical bytes, and git sync merges cleanly.

- **Tidy invariance.** `render(tidy(x)) == render(x)` for every structural normalization
  `bob records tidy` performs: empty Notes, redundant H1, blank-line and
  frontmatter-order normalization. It is pinned by a property test so nightly ordering
  (album sync then records tidy) cannot make tracks stale. Content migrations such as
  restamping are out of scope.

### States and ownership

| State     | Meaning                                                                                                                 | Sync does                                                                                          |
| --------- | ----------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `current` | file bytes == rendered bytes                                                                                            | nothing                                                                                            |
| `missing` | no file, or a file with no trailer whose content outside frontmatter is blank (an accidental Obsidian/Templater create) | creates (or replaces, preimage-guarded)                                                            |
| `stale`   | trailer digest matches the file, bytes ≠ render                                                                         | rewrites                                                                                           |
| `edited`  | no valid trailer, or the trailer digest ≠ the file's link-blind digest                                                  | **never writes**; warns `album_track_edited` (hint: delete the file to regenerate it)              |
| `orphan`  | `.md` under `<album>/tracks/` that is not a planned track                                                               | deletes it when its digest proves bob wrote it; otherwise warns `album_track_orphan` and leaves it |

- **One writer.** `bob albums sync` plans tracks from the same coherent snapshot as
  indexes, walk lines, and catalogs. Track writes join the one scoped commit
  (`albums: sync (N notes)`).
- **Lazy refresh (A5).** Triggers:
  - nightly;
  - the plugin's existing single-flight frontmatter auto-sync (membership, retitles, and
    schema edits are all frontmatter);
  - opening a stale or missing track (new);
  - running `bob albums sync` by hand.

  Body-only record edits schedule nothing. They wait for one of those triggers, and the
  staleness is visible (`album_tracks_stale`, the card's Refreshing pill), never silent.

- **Never in capture or `bob records`.** No capture lane and no `bob records` writer
  reads, renders, or stages a track. Capture create/update keeps staging only walk
  lines, exactly as today. The research text that says "record writes stage affected
  track membership updates" conflicts with its own capture rule and its glossary draft.
  This plan resolves it in favour of never.
- **Held albums.** An invalid album (index `damaged`) or an invalid `tracks:` value
  holds that album's tracks: they are reported, and nothing is written or deleted.

### Keeping tracks out of everything else (A9)

| Surface                                                                                                           | Rule                                                                                                                                                                                                                        |
| ----------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Bare-name links (`vault_links::NoteIndex`)                                                                        | Track paths stay in `relative_paths` (exact `[[eat/tracks/status/liked]]` resolves) but never enter `basename_paths`, so `[[memory]]` keeps resolving to the record.                                                        |
| bob writers that insert links by basename (capture `[[`, link rewrites)                                           | A track is always written by exact path.                                                                                                                                                                                    |
| Task, stats, plan, done-collection, prose, ref, freshness, gmail, and other vault scanners and vault-wide writers | One predicate, `albums::is_album_tracks_path(path)`. It matches a `tracks/` directory **immediately under a root album folder** (`<stem>/tracks/…` where `<stem>.md` is a root note), never every directory named `tracks`. |
| `bob records show` recursive fallback (`record_outside_folder`)                                                   | Skips track paths, so `bob records show eat liked` never reports a track as a record outside its album.                                                                                                                     |
| Records orphan scan and album membership                                                                          | Already safe: type is `track`, and membership counts direct `.md` children only. Pinned by tests.                                                                                                                           |
| Go To Notes (`note_catalog`)                                                                                      | New kind `track` (rank with records). Title is the choice label; detail is `<Album> · <Field>`. Zero extra reads, since the catalog already scans these files.                                                              |
| Props contract (`props::roles::NoteKind`)                                                                         | New kind `track` (wire name `track`). Every key is bob-owned and read-only, so the Properties cabinet never invites an edit.                                                                                                |
| Bases                                                                                                             | Already safe: all 7 `.base` files filter `note.type == link("record")`.                                                                                                                                                     |
| Obsidian search and graph duplicates                                                                              | One human gesture: Settings → Files and links → Excluded files, add `/^[^/]+\/tracks\//`. It is documented in the docs and handed to Bryan by the acceptance phase. Bob never edits `.obsidian/app.json`.                   |

### JSON and CLI contract (all additive)

`bob albums list|check -f json`:

- **Capabilities.** `capabilities` gains `album_tracks_v1`.
- **Per-album object.** Each album entry gains:

  ```json
  "tracks": {
    "state": "current",
    "selection": "default",
    "fields": [{"key": "section", "label": "Section", "list": false, "tracks": 16}],
    "total": 22,
    "counts": {"current": 22, "missing": 0, "stale": 0, "edited": 0, "orphan": 0},
    "items": [{"field": "section", "value": "memory", "label": "🧠 Memory", "count": 3,
               "path": "sase_blog_zettel/tracks/section/memory.md", "state": "current"}],
    "orphans": [{"path": "sase_blog_zettel/tracks/section/old.md", "bob_written": true}]
  }
  ```

  - `state` is `current | stale | held | off | empty`. It is `stale` when anything is
    missing, stale, or a bob-written orphan.
  - `selection` is `default | listed | off | invalid`.
  - `items` are in field schema order, then declared choice order.

- **Findings.**

  | Code                     | Severity | Notes                                           |
  | ------------------------ | -------- | ----------------------------------------------- |
  | `album_tracks_stale`     | warning  | counts, hint `bob albums sync`                  |
  | `album_track_edited`     | warning  | per path                                        |
  | `album_track_orphan`     | warning  | hand-made orphans only                          |
  | `album_tracks_invalid`   | warning  | `key_path` `tracks` or `tracks.<entry>`         |
  | `album_track_key_unsafe` | warning  | `key_path` `record.fields.<field>.values.<key>` |

  None of these is an error, and none blocks indexes, walks, or catalogs.

`bob albums sync -f json`:

- `changes[]` items carry `kind: "track"` and `action: "create" | "update" | "delete"`.
  Existing kinds keep `action: "update"`.
- A dry run includes diffs, against an empty side for creates and deletes.
- `counts.tracks` counts track changes.
- Each `albums[]` entry carries the same `tracks` object, reconciled after a commit like
  `walk`.

Human sync output:

- One summary line per album, like walk lines: `eat — 12 tracks (3 created, 9 updated)`.
- The "current" message becomes "album indexes, catalogs, and tracks are current".

### Budgets

| Measure                                                                            | Budget                                                                                                                                      |
| ---------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| Track planning added to `bob albums sync` on the live vault (0.51 s dry run today) | ≤ 150 ms                                                                                                                                    |
| Track state added to `bob albums list` (0.36 s today)                              | ≤ 60 ms. If exceeded, compute states from digests without rendering, and record the choice in docs.                                         |
| Steady state                                                                       | A second sync is a byte-identical no-op. A frontmatter edit rewrites only the entered/left tracks plus tally changes (typically 1–4 files). |
| Capture lanes                                                                      | Zero track reads (counter guard). The `//` Go To change states its `scripts/dev/bench_capture` cost before and after.                       |
| A stale track opened in Obsidian                                                   | Fresh in ≤ 1.5 s on athena                                                                                                                  |

## The Obsidian experience (bob-plugins)

- **Track Card** (species `track`, gated on `props_v1` plus `album_tracks_v1`):
  - **Title block.**
    - The tile wears the choice emoji in the album hue, falling back to 💿.
    - The kicker reads `TRACK · 📇 SASE Blog Zettel · Section`.
    - The title is the choice label without its emoji (the tile carries it).
    - The dek is the tally chips (`3 zettels · 🌱 3 Seed`).
  - **State pill.** Shown only when not current: `Refreshing…` (shimmer while the single
    sync runs), `Missing — syncing…`, or `Edited by hand` (red, with **Restore**).
  - **Callout absorption.** The `[!track]` callout is absorbed at render time while
    mounted. Uncertain contexts show the stored callout.
  - **Cabinets.** A **Records** content cabinet lists the page's members (from the
    metadata cache's H2s; click scrolls to the section). The Properties cabinet (`-0`)
    is read-only.
  - **Floor.** The rail `‹ 🤖 Agent CLIs · 5 of 16 · 🔁 Turn… ›`, from the stored line
    plus a `track` navGroups route.
  - **`]N` / `[N`** jump to the first track of the previous / next tracked field,
    wrapping.
  - **`=`** opens the album's Schema Card at this field.
- **Record sections.** Scoped CSS only: no per-H2 widgets and no work while scrolling or
  typing.
  - A hairline rule above each H2.
  - The meta line is muted and small.
  - `[!quote]` callouts render as a pull-quote with a 2 px bar in the album hue.
  - The `[!track]` callout type gets a disc icon even with the card off.
- **Open the record.** The meta line's `↗ Zettel` is a native link and works
  everywhere. A command, **Open the record under the cursor** (palette, Track Card
  action, and the edit-guard notice), opens the enclosing record _at the matching
  section_: inside `### Notes` it lands on the record's `## Notes`. There is no
  click-to-open on the heading itself, because that would fight cursor placement in Live
  Preview Vim.
- **Edit guard.** The first user edit in a track raises one notice per burst: "Tracks
  are generated — this edit stops bob from refreshing 🧠 Memory. Edit the zettel
  instead." It offers [Open zettel] and [Undo].
  - It never blocks the edit, and skips IME composition, modals, and non-user
    transactions.
  - It is gated by a cached per-view species check, so other notes pay nothing.
- **Stale-on-open.** Opening a track whose fresh report state is `stale` or `missing`
  requests the existing single-flight album sync once per episode (the
  `recordWalkRequestSync` pattern). An `edited` track never syncs.
- **Restore.** On an edited track: a confirm modal (Esc, `q`, or Ctrl+`[` cancels)
  trashes the file to the system trash, requests sync, and reopens the regenerated page.
- **Entry points.**
  - **Album Card Tracks cabinet** (new content cabinet, between Records and Outline).
    One row per tracked field: the field label, then value chips with counts in declared
    order. Empty values are muted; clicking a chip opens the track.
    - The header summary is `22 tracks · 2 fields`.
    - An attention chip counts edited, stale, or missing tracks, with the cabinet's Sync
      action.
    - A disabled album (`tracks: false`) shows a one-line teaching state.
  - **Record Card choice chips** become links to their track, landing on this record's
    H2. This is the most natural discovery path: "show me every other 🧠 Memory zettel".
  - **Schema cabinet choice chips** link to their tracks.
  - **Records cabinet group headings** grouped by a tracked field get a quiet hover `↗`
    to that track.

## Phases

Every phase reads this whole plan first. Every bob-cli phase finishes with `just check`;
every bob-plugins phase with `npm test` and `npm run docs:check`, then
`bob plugins sync`. In bob-plugins, edit `src/` fragments, never generated `main.js`,
and keep fragments at or under 1000 lines. Before touching `docs/` in bob-cli, read the
`docs.md` reference memory with your `/sase_memory_read` skill. A bob-cli phase may need
`just install` to test against the live vault. Only `track_sync` or later may install a
build that writes tracks.

### Phase `plugin_guards` (bob-plugins)

This phase lands first so that no bob build can ever write tracks into a vault whose
plugins misread them.

- **Album watcher.** `bob-ledger-tools` `241l-plugin-album-data.js` (`albumIsMember`,
  `albumRelevantPath`, `albumFingerprintNeedsSync`):
  - A `<stem>/tracks/**` path under a known album folder is never a member and never
    schedules a sync. Before the first report lands, any `<root>/tracks/<a>/<b>.md`
    counts as a track.
  - Track changes may still invalidate the cached list (debounced), but never schedule a
    sync.
  - bob's own sync writes (its `changed[]`) stay echo-suppressed, so writing tracks
    never schedules a trailing sync. Test this explicitly.
- **Classifiers.** Both "anything else is a record" classifiers learn `track`:
  - `albumSchemaEntryKindOf` and `ALBUM_SCHEMA_ENTRY_NON_RECORD_TYPES` in
    `242d-plugin-album-entrypoints.js`;
  - `parentRuleKindOf` and `PARENT_RULE_NON_RECORD_TYPES` in `bob-navigation-hotkeys`
    `208-parent-note-picker-model.js`.

  Keep their `bob-prose-type-v1` grep markers. Ctrl+Shift+P on a track resolves its
  album through the `album:` key and opens that album's Schema Card. It never shows the
  "no parent link" notice.

- **Species precedence.** In `propertyCardNoteSpecies` (`240t`), a `track` note never
  resolves to the record species. Until `track_card` lands, it gets native Properties.
- **Missing-track links.** Clicking, or `]n` to, a link whose target is a missing
  canonical track path never creates a note (no Obsidian/Templater create). Instead it
  shows "This track hasn't been generated yet — syncing <Album>…", schedules the
  single-flight sync, and opens the page once it exists.
- **Exact-path links.** `bob-navigation-hotkeys` `buildLinkIndexEntries` and `[[` link
  suggestions insert tracks by exact path, mirroring bob.
- **Tests.** Unit tests in the album-data and classifier suites. Then build, `npm test`,
  and `bob plugins sync`.

### Phase `track_model` (bob-cli)

- **Shared projection.** Create `src/native/albums/projection.rs` and move into it the
  engine-neutral pieces of `src/native/highlights_ref/note_snapshot/album.rs`:
  `FieldDisplay`, `AlbumField` classification (`classify_member_fields`),
  `featured_field_keys`, `is_stub_text`, `AlbumDensity`, `link_parts`, and the chrome
  pass (`record_chrome`, `legacy_source_section_end`, `is_source_heading`).
  - `album.rs` imports them back, behaviour-preserving. Every existing note-snapshot and
    album-edition test stays green with no golden change.
  - Replace the chrome pass's naive backtick toggle with the shared
    `crate::native::markdown` fence parser only if no edition golden changes. Otherwise
    leave the edition path as-is and use the shared parser in tracks only.
  - Coordinate with epic `bob-cli-ts`: if `bob-cli-ts.6` is still open, rebase onto it
    and keep its behaviour byte-identical.
- **`tracks:` key.** Parse it in `parse_album_declaration` into
  `AlbumDeclaration.tracks: TrackSelection { Default, Listed(Vec<String>), Off, Invalid }`,
  with physical line numbers, the findings above, and `tracks_authored`. Add it to the
  schema fingerprint inputs exactly as `walk_by` is: YAML formatting and source lines do
  not affect it, and an unset key keeps the existing fingerprint.
- **Effective fields.** `effective_track_fields(declaration) -> Vec<&RecordField>`
  returns the Choices fields per the selection, in schema order.
- **Key safety.** A `track_key_is_path_safe(field, key)` check per the rules above, plus
  the case-twin check across a field's keys. It produces `album_track_key_unsafe`
  findings on the album.
- **Reservations.** `track` joins `ALBUM_RESERVED_RECORD_IDS`. Stem `tracks` is refused
  in `records::stem` validation for album records (new and capture) with the teaching
  hint.
- **Membership projector.**
  `project_track_membership(fields, records: &[GroupingRecord], walk_order) -> Vec<TrackMembership { field, value, label, members }>`:
  - one entry per declared value of every effective field, empty ones included;
  - members are the records whose validated value equals the key (scalar) or whose
    validated list contains it (list, deduplicated);
  - unparseable or undeclared values join nothing;
  - a record invalid in an unrelated field still joins;
  - members are ordered by filtering
    `walk::project_walk(records, walk::walk_field(decl))` slot order.

  Do not reuse `grouping::group_value`, which returns `None` for multi-value lists.

- **Path identity.**
  - `track_path(stem, field, key) -> PathBuf` builds the canonical path.
  - `is_album_tracks_path(path, is_album_stem)` is the shape predicate: exactly
    `<stem>/tracks/…` under a root album stem.
  - `parse_track_path` returns `(stem, field, key)` for exactly
    `<stem>/tracks/<field>/<key>.md`.
- **Tests (pure, no I/O).** Selection parsing (every row of the table), unsafe keys and
  case twins, list multi-membership (`[morning, evening]` lands on both), invalid
  values, walk-order filtering with and without `walk_by`, empty declared values, the
  path predicate (nested `tracks` dirs and non-album roots excluded), the reserved stem
  and noun, and the unchanged edition goldens.

### Phase `txn_removals` (bob-cli)

- **Planned removals.** Add
  `removals: Vec<PlannedRemoval { target, original: Vec<u8> }>` to
  `host_catalog::txn::PlannedTxn`. Update every existing constructor (about 15 files)
  with `removals: Vec::new()`. No behaviour change for them.
- **`apply_and_commit` install.**
  1. Validate read dependencies as today.
  2. Before any staged write, check every removal's exact preimage. A changed or missing
     file is `stale_note`.
  3. Install staged files.
  4. Remove each target, re-checking its preimage immediately before removal.
  5. Prune directories the removals emptied, bottom-up, stopping at the first non-empty
     directory and never removing the vault root or a root folder.
  6. Run `verify` and commit `files ∪ removals` in the one scoped commit (`git add --`
     stages deletions).
- **Rollback.** Any failure after a removal restores each removed file's exact bytes
  only while the path is still absent (never over a later create), recreates pruned
  directories as needed, then rolls back staged files as today. The rollback note lists
  anything left in place.
- **Tests.** Mirror the existing txn tests: a removal is committed with rewrites, a
  stale removal preimage refuses before any write, a verify failure restores removed
  files, a commit failure restores and unstages, a later re-create is never overwritten,
  directory pruning stops correctly, and an empty plan is a no-op.

### Phase `track_render` (bob-cli)

- **Emitter.** Add `src/native/albums/tracks.rs` (split if it would pass ~1000 lines).
  - `render_track(decl, record_type, membership, member_texts, all_tracks_of_field) -> String`
    produces the exact anatomy above. It uses the shared projection for field
    classification, the featured rule, and chrome, plus the Markdown-only steps:
    demotion, block-ID strip, footnote namespacing, self-link re-pointing, task-line
    neutralization, and the Setext→ATX conversion.
  - It reuses `walk::sanitize_walk_label`, `index::tally_text`, `inert_text`, and the
    YAML scalar helper. It never re-derives them.
- **Digest.** `link_blind_digest(text)` and
  `parse_trailer(text) -> Option<(version, digest)>`.
- **State classifier.**
  `classify_track(existing: Option<&str>, rendered: &str) -> TrackState`, including the
  blank-file-is-missing rule. `classify_orphan(existing) -> bob_written: bool`.
- **Golden fixtures** under the album test fixtures:
  - **Zettel-shaped:** claim, stub claim, footnotes, a same-note link, a fence
    containing `## `, a Setext heading, an H6, and a trailing `^id`.
  - **Eat-shaped:** a legacy `## Source` dump, hidden `lid`/`source_*` keys, a link
    field with an alias, a URL, a date, an 88-member track rendered within budget, and a
    status-track tally without breakdown.
  - **Adventures-shaped:** list multi-membership with `also …`, an empty value's
    teaching state, an invalid value, a kept non-title H1, and a single- and two-value
    ring.
- **Property and behaviour tests.**
  - Rendering twice gives identical bytes.
  - `render(tidy(x)) == render(x)` over the structural tidy rules.
  - Exactly one YAML document; LF only; one trailing newline.
  - An Obsidian-style link-target rewrite classifies `stale`, never `edited`.
  - A one-character text edit classifies `edited`.
  - A blank Templater-style file classifies `missing`.
  - No line of output matches the task checkbox grammar or carries a block ID.
- **Docs.** Draft the `## Album tracks` section of `docs/records.md` (anatomy and
  rules). `track_sync` completes it with states, JSON, and sync behaviour.

### Phase `track_isolation` (bob-cli)

- **NoteIndex.** `vault_links::NoteIndex::from_paths` and `with_additional` keep track
  paths out of `basename_paths`. The album-folder check uses the path set: `<stem>.md`
  is present at the root. Test this: with `sase_blog_zettel/memory.md` and
  `sase_blog_zettel/tracks/section/memory.md` present, `[[memory]]` resolves to the
  record and the exact track path resolves to the track.
- **Scanner and writer audit.** Grep every vault walker and vault-wide writer:
  `is_excluded_directory`, `should_skip_directory`, `excluded_directory`,
  `should_skip_scan_dir`, `is_excluded_count_path`, the `collect_markdown`-style walkers
  in tasks, stats, plan, freshness, done-collection, prose, ref, gmail, relations
  rename, task reconcile, and `capture_links`. Each one either skips
  `albums::is_album_tracks_path` or is proven not to need it with a one-line comment and
  a test (link-target repair writers may touch tracks; the digest tolerates them).
  Ref-library scans skip tracks, but an explicit `bob ref create <track path>` still
  snapshots the track as an ordinary note; pin that with a test. Record the audited list
  in the phase's commit message.
- **`records show`.** `record_outside_folder` skips track paths.
- **Capture.** `@<album>/tracks…` refusals carry the teaching message, and the record
  stem `tracks` is refused (from `track_model`).
  - A counter guard in the style of the capture preview-context load counters asserts
    that `capture --dry-run` over a routed and an `@album/` draft opens zero track
    files.
  - Capture `[[` completion inserts a track only by exact path.
- **Go To Notes.** `note_catalog` gains `NoteKindKey::Track` (`as_str` `track`, ranked
  with `Record`), title from frontmatter, and detail `<Album title> · <Field label>`.
  - Run `scripts/dev/bench_capture` for the `//` lane before and after on athena, and
    put the numbers in the commit message. Mac Capture renders `track` with its default
    symbol and label.
  - A Mac symbol is out of scope (see Out of scope).
- **Props.** `props::roles::NoteKind::Track` (wire name `track`) with every frontmatter
  key bob-owned and read-only. `bob props show <track>` reports it. Update the props
  contract docs and goldens.
- **Tests** for each surface above. No track file is ever written in this phase.

### Phase `track_sync` (bob-cli)

- **Planning.** `albums::sync::plan_sync` composes a track plan per album next to the
  index and walk projections, from the same `VaultSnapshot` and `RecordCatalog` folder:
  - read each member's full text once (the walk plan already does) and each existing
    track and orphan once;
  - render, classify, and emit `FileEdit`s for creates (`target_existed: false`) and
    updates, plus `PlannedRemoval`s for bob-written orphans;
  - hold the album on an invalid declaration or `tracks:`;
  - add a full-byte read dependency for every member and the album note (this is the
    change from frontmatter-only), plus the `tracks/` directory membership;
  - tag `kind: "track"` with `action` through `merge_edits`, which learns that track
    paths are their own class and never merge across kinds.
- **Verification.** `verify_current_hosts` learns the track path class via
  `parse_track_path`. After the write it re-plans that album's tracks and requires each
  written path to be `current` and each removed path to be absent. Slash paths that are
  neither tracks nor record walk hosts still fail.
- **Report.** `report::project_album_from_folder` and `build_report` compute the
  `tracks` object and findings for list and check within budget. Add the
  `album_tracks_v1` capability. `report_of` reconciles track states after a commit like
  walks.
- **Nightly** needs no change (`sync_with_existing_lock`). Confirm with a test that
  nightly's album step writes tracks and that `records tidy` afterwards leaves them
  current.
- **Human output.**
  - Per-album track summary lines.
  - Dry-run diffs for creates and deletes.
  - The widened "current" message.
- **Docs.**
  - Complete `docs/records.md` `## Album tracks`: identity, `tracks:`, anatomy, states,
    lazy refresh, edit safety, the Excluded-files gesture, and churn numbers.
  - Update `docs/reference/json-outputs.md` (the list/check `tracks` object, findings,
    capability, sync `action`/`kind`/`counts.tracks`) and the `bob albums` CLI reference
    prose.
  - Run `just docs-gen` if help text changed, and `just docs-check`.
- **Tests (fixture vaults).**
  - The first sync creates every declared track in one commit, and a second sync is a
    no-op.
  - A frontmatter edit rewrites only the affected tracks.
  - `tracks: false` deletes bob-written tracks and prunes empty directories.
  - A removed choice deletes its track.
  - A hand-edited track is reported and never written.
  - Deleting an edited track regenerates it.
  - A hand-made orphan is kept and reported.
  - An invalid `tracks:` holds everything.
  - A record body edit between plan and install refuses as `stale_note`.
  - JSON shapes are checked against the documented contract.
  - Planning time on a generated 100-record album is asserted loosely (no flaky
    wall-clock gate). The live-vault budget is measured in `acceptance`.

### Phase `track_card` (bob-plugins)

- **Species.** Register `track` in `PROPERTY_CARD_KINDS` / `PROPERTY_CARD_SPECIES`
  (`240f`) with word `Track`, tile, icon `disc-3`, and band. Insert its predicate before
  `record` in `propertyCardNoteSpecies` (`240t`). Add it to the hard-coded kind lists:
  - frontmatter ownership (`240q`), with every key read-only per the props contract;
  - foot state (`240p`);
  - cabinet default types (`240wn`);
  - builtin kinds and `=` dispatch (`248m`), where `=` opens the album Schema Card at
    `track_field`.

  The Ref Card host (`249s`) is the simplest template for a read-only species.

- **Title block.** Use `propertyCardBuildTitleBlock` (`240g`). Field labels, choice
  labels, counts, and state come only from the cached album report item. Painting never
  spawns bob.
- **Absorption.** Add a `[!track]` region spec (`240wf`) absorbed by the card in editing
  and reading views (`240wg`/`240wh`). The stored bytes stay untouched.
- **Records cabinet.** A Records cabinet provider for the `track` species, modelled on
  `241tb`. Rows are the file's H2 headings from the metadata cache. Clicking a row
  scrolls to the heading (and in Live Preview moves the cursor there). The header
  summary is the tally.
- **Rail and `]N`.** Add a `track` route in `navGroupsResolve` (`296f`) before `tree`:
  - the step comes from the stored walk line;
  - groups are the tracked fields in schema order;
  - each group's head is the field's first declared track;
  - the rail position is the item's index in the field's ring.

  The rail docks as the card floor (`240u`).

- **CSS.** Track-scoped styles keyed on the species class the kit applies to the view.
  They cover the H2 hairline, the meta line, the `[!quote]` pull-quote in the album hue,
  and the `[!track]` callout icon and colour (that one is unscoped, so it works with the
  card off). Check light and dark themes, reading and Live Preview.
- **Tests.**
  - Unit tests: the species model, title model, nav route, and cabinet rows.
  - E2E: extend `scripts/obsidian-album-ui-e2e.cjs` (or add a track twin) with a
    generated fixture track: the card mounts, the callout is absorbed, the rail reads "k
    of n", `]n` / `]N` land correctly, and the card is absent in Source mode.
- **Docs.** A new bob-plugins `docs/track-card.md` reference page, plus `albums.md`,
  `cabinets.md`, the navigation hotkeys page, and the docs inventory.

### Phase `track_card_ux` (bob-plugins)

- **Open record command.** Register `bob-ledger-tools:open-track-record` (no default
  hotkey):
  1. Find the enclosing H2 from metadata-cache headings.
  2. Take the record link from that section's first link (the `↗` link).
  3. Map the cursor's enclosing H3+ heading back to the record heading one level up.
  4. Open it with the `#heading` subpath through `workspace.openLinkText`.

  Mod opens a new tab.

- **Edit guard.** A CodeMirror update listener gated by a cached per-view
  `species === "track"` check:
  - it fires on the first user-originated doc change of a burst;
  - it shows the notice with [Open <record label>] and [Undo];
  - it never blocks, and skips IME composition, annotated machine writes, and open
    modals.

  Follow `scheduleDependencyHandEditMirrorFromUpdate` (`bob-navigation-hotkeys`
  `600-plugin-dependency-mirror.js`) and stay inside the `bob-cli-s9.15.1` editor
  hot-path bounds: O(1) for non-track views. Add a perf test.

- **Stale-on-open.** On file-open of a track with `album_tracks_v1`, await a fresh album
  report if the cache was invalidated. When the item is `stale` or `missing`, request
  `albumScheduleSync` once per episode, keyed by path and report generation as in
  `recordWalkRequestSync` / `recordWalkClearSyncedEpisodes` (`242t`). Show the
  Refreshing pill until the report revalidates.
- **Restore.** The `Edited by hand` pill's Restore opens a confirm modal (Esc, `q`, and
  Ctrl+`[` cancel). It then trashes the file to the system trash, schedules the sync,
  and reopens the path when it exists again.
- **Tests and docs.** Unit tests for each gesture. E2E: an edit raises exactly one
  notice; a stale track triggers exactly one sync; Restore regenerates. Update
  `docs/track-card.md`.

### Phase `track_entry_points` (bob-plugins)

- **Tracks cabinet.** Add `tracks` to `PROPERTY_CARD_CABINET_KINDS` (content, rank 55,
  between Records and Outline) and register a provider for the `album` species (modelled
  on `241tb`) from the report's `tracks` object.
  - Rows are fields; chips are values with counts.
  - The attention chip counts stale, missing, and edited tracks, and wires the existing
    Sync action.
  - `tracks: false` shows a teaching line naming the key.
  - Default open state follows `cabinets:` config like the others.
- **Record Card chips.** In `recordSheetRenderChips` (`242j`; models in `242i` around
  the choice chips), a choice chip for a tracked field with a track item renders through
  `recordSheetRenderLink` to `<track path>#<record title>`.
- **Schema chips.** `albumSchemaPaintChoice` (`241x`) links each chip to its track. The
  editable Schema Card modal stays unlinked.
- **Records cabinet headings.** When the index groups by a tracked field, its group
  headings gain a quiet hover `↗` to the track.
- **Tests and docs.** Unit tests for every model and E2E for clicking each entry point.
  Update `albums.md`, `record-card.md`, and `cabinets.md`.

### Phase `acceptance` (live vault, both repos)

1. **Install.** Install current bob-cli (`just install`) and plugins
   (`bob plugins sync`) on athena.
2. **Type note.** Create the root type note `track.md` with `parent: "[[type]]"`, a
   `created` stamp, and one sentence in the style of `album.md` / `record.md`: "Track
   notes are generated pages that gather every [[record|record]] of one [[album|album]]
   sharing one choice value; `bob albums sync` writes them — edit the records, not the
   track."
3. **Day-one narrowing.** Make minimal top-level frontmatter edits beside `walk_by`:
   `tracks: false` in `tv.md`, and `tracks: [status, cadence]` in `subscriptions.md`.
4. **Backfill.** Run `bob albums sync -d` and review the diff. Then run
   `bob albums sync`, which must make one commit. A second sync must be a no-op.
5. **Spot checks.**
   - `adventures/tracks/slot/morning.md` and `evening.md` share a multi-slot record.
   - Bare `[[memory]]` still resolves to the record (`bob albums check`,
     `bob records check` clean of new findings).
   - `bob records show eat liked` reports no track.
   - `bob ref create eat/tracks/category/coffee -d` succeeds.
   - Measure every budget in the Budgets table and record the numbers in the bead's
     closing note.
6. **Real Obsidian.** Open `sase_blog_zettel/tracks/section/memory.md` and
   `eat/tracks/status/liked.md` in real Obsidian through the repo's e2e harness or
   screenshots:
   - the card, rail, and Records cabinet render;
   - `]n` / `]N` work;
   - a Record Card chip lands on the right section;
   - an edit raises the notice;
   - a body edit makes the track stale and opening it refreshes it.
7. **Memory.** Apply the memory decisions below with your `/sase_memory_write` skill.
   Regenerate the published glossary page if the glossary changed (`just docs-gen`,
   `just docs-check`).
8. **Hand-off.** In the final response, give Bryan the one human gesture (Settings →
   Files and links → Excluded files → add `/^[^/]+\/tracks\//`) and the day-one
   `tracks:` keys that were set.

## Memory

All memory edits happen in the `acceptance` phase, through `/sase_memory_write`, and
only as the decisions allow.

> [!decision] glossary_strand Add the `glossary:album-track` strand, adapting the
> research §9 draft to this plan's final contract:
>
> - stored path and identity;
> - Choices eligibility and the `tracks:` key;
> - all declared values, empty ones included;
> - walk order, the meta line, the featured claim, and demoted chrome-free bodies;
> - `bob albums sync` as the only writer, with its lazy triggers, never capture or
>   `bob records`;
> - edited tracks never overwritten (delete to regenerate);
> - `type: "[[track]]"`, `album:`, no `parent`, and exact-path resolution;
> - the Track Card and `]n`.
>
> It names what a track is _not_: a record note, an index group, a `.base` view, a
> Pomodoro's trackedness, or a music track. It links `[[album-note]]`,
> `[[record-note]]`, `[[property-card]]`, and `[[link-walk]]`.

> [!decision] decision_record Add `decisions:album-tracks-are-stored-projections`.
>
> - **Applies to:** bob-cli albums, bob-plugins, and the vault.
> - **Claim:** stored, bob-owned, read-only projections with one writer.
> - **Rejected alternatives:** render-time hydration (the two-plane design),
>   membership-callout-only files, native embeds, CLI- or PDF-only, Dataview/Bases, and
>   writing tracks inside capture.
> - **Costs:** duplicated bytes, scanner exclusions, a visible stale window.
> - **Reopens when:** write-back editing is wanted; track volume passes ~5 MB; search
>   duplication proves intolerable despite the Excluded-files entry.
> - **Evidence:** this plan, the research report, and the landing commits.

> [!decision] glossary_corrections Both strands enumerate a closed set that this epic
> extends, so each would turn false:
>
> - `glossary:property-card` lists the card family ("The shared family of title-slot
>   album, record, … and [[ref-card]] views"). Add the Track Card, with one sentence:
>   tracks gate on `props_v1` plus `album_tracks_v1`, every key is read-only, and `=`
>   opens the album Schema Card.
> - `glossary:cabinet` lists every content cabinet ("Above it come content cabinets (…
>   Records on an [[album-card]]; …)"). Add "Tracks on an [[album-card]]" and "Records
>   on a Track Card".

When this plan runs with no human review and an unrequested memory decision is off, the
acceptance phase records a `PROPOSED FOLLOW-UP:` note on its own bead instead of
editing.

## Acceptance (epic)

- **Live vault.**
  - Every declared value of every tracked Choices field in the live vault has exactly
    one current track. `tv` has none, and `subscriptions` has `status` and `cadence`
    only.
  - A second `bob albums sync` is a byte-identical no-op.
  - `bob albums check` shows no new errors.
- **Isolation.** Capture dry-runs read zero track files, and bare record links resolve
  exactly as before.
- **Edit safety.** A hand edit is reported and survives every later sync. Deleting it
  heals it. An Obsidian record rename leaves affected tracks `stale` (never `edited`),
  and the next sync makes them current.
- **Obsidian.** Tracks read beautifully in Obsidian with the plugins on, and cleanly in
  Source mode, on GitHub, and with plugins off.
- **Budgets.** Every budget in the Budgets table holds on athena.

## Coordination with in-flight work

- **`bob-cli-ts` (album editions, acceptance phase open).** `track_model` extracts from
  `note_snapshot/album.rs` behaviour-preservingly. Rebase onto any late `ts.6` change.
- **`bob-cli-qq` (Property Card Cabinets) and `bob-cli-ms` (Record Card).** The plugin
  phases build on their landed kit. If either is mid-flight in the same fragments,
  rebase rather than fork the kit.
- **`bob-cli-s9.15.1` (bound plugin work during editing).** The edit guard and the CSS
  must respect its hot-path bounds.
- **`bob-cli-tu` (stamped record notes).** Tracks copy whatever Notes bullets the
  records hold. A restamp migration makes tracks stale once, and they refresh lazily.

## Out of scope (record as follow-ups if they still matter)

- Track editions in `bob ref create` (the album edition filtered to one value, kicker
  `TRACK`). Day one prints a track as an ordinary note.
- Narrative (hand-ordered) member order within a track, an in-card filter, and
  cross-field narrowing pills.
- Write-back editing from a track to its record: the recorded reopen trigger for the
  whole architecture.
- A `tracks.set` op in `bob albums update` for toggling a field from the Tracks cabinet.
- A Bob Mac Capture SF Symbol and label for the `track` Go To kind.
- A `⚠️ Needs <field>` track for records missing a value.
