---
tier: epic
title: "Album subtracks: a choice outline whose tracks read as chapters"
goal: "Any choice of a single-value Choices field can name another choice of the same
  field as its `parent` (`key: {label, parent}`), recursively. Records keep their flat
  key. `bob albums sync` writes each subtrack at
  `<album>/tracks/<field>/<ancestors…>/<key>.md` and renders every parent track as a
  chapter: its own records, then each subtrack as a section one heading level deeper.
  `[n`/`]n` walk sibling subtracks and `↑` climbs one level. An invalid outline holds
  only that field's tracks. The outline then reaches the record walk, the `[!records]`
  index, PDF editions, capture completion, and every Obsidian card. The pilot nests
  `sase_blog_zettel`'s abstraction sections under 🧱 What is SASE?.

  "
decisions:
  slop_nesting:
    ask:
      Should the pilot also nest `slop` (🗑️ Defining "AI Slop") under `not_ready` (🛑
      Why SASE is still NOT ready?)?
    choices:
      nest:
        Ten parent lines; not_ready.md becomes a two-part chapter and slop.md moves into
        not_ready/
      flat: Nine parent lines; slop stays a root track beside not_ready
    default: nest
    why:
      Three of the five research reports flagged it, and the slop zettels argue the
      not-ready claim.
    answer: nest
  glossary_subtrack:
    ask:
      Add the `glossary:album-subtrack` strand your task asks for (Album Subtrack, aka
      subtrack) in the pilot phase?
    memory:
      - glossary:album-subtrack
    default: false
    answer: true
  glossary_corrections:
    ask:
      Correct the Album Track, Track Card, and Record Note glossary strands for nesting
      and outline order?
    memory:
      - glossary:album-track
      - glossary:track-card
      - glossary:record-note
    corrects: "`[n` / `]n` step between choices of the same field"
    default: true
    answer: true
  decision_record:
    ask:
      Record the subtrack architecture as a new
      `decisions:album-subtracks-nest-by-choice-parent` strand?
    memory:
      - decisions:album-subtracks-nest-by-choice-parent
    default: false
    answer: true
phases:
  - id: choice_outline
    title:
      "Choice outline: parse `{label, parent}`, derive one canonical tree, hold bad
      outlines"
    size: medium
    depends_on: []
    description:
      "choice_outline: in bob-cli, accept the mapping-form choice `key: {label, parent}`
      in the shared schema parser, add the `ChoiceOutline` helper (iterative pre-order
      DFS, ancestors, depth, children, every invalid case), emit
      `album_choice_parent_invalid` and hold that field's tracks without deleting
      anything, extend track-key path safety, keep flat fingerprints byte-stable, and
      expose `parent` in schema JSON."
  - id: outline_updates
    title: "Outline-safe `bob albums update`: preserve, refuse, and reparent"
    size: medium
    depends_on:
      - choice_outline
    description:
      "outline_updates: make every `bob albums update` choice op and the span writer
      carry mapping-form choices intact (today `choice.add` and `choice.move` silently
      drop them). Refuse removing a choice that has children, and refuse turning an
      outlined field into a list. Add `parent` to `choice.add` and `choice.set`, with
      cycle and descendant exclusion and compaction back to the string form. Return a
      dry-run `tracks` consequence that names the moved and rewritten pages."
  - id: subtrack_pages
    title: "Subtrack pages: nested paths, sibling rings, inclusive membership, JSON"
    size: medium
    depends_on:
      - choice_outline
    description:
      "subtrack_pages: write each subtrack at
      `<album>/tracks/<field>/<ancestors…>/<key>.md` with a parent-track `parent:`,
      `track_parent:`, and an ancestor alias. Give each page a sibling-ring walk line
      whose `↑` names the parent. Make membership and counts inclusive while keeping a
      direct count. Move reparented pages in the same transaction (directories they
      empty are pruned). Add the additive `tracks` JSON fields and the
      `album_subtracks_v1` capability. Prove flat albums are byte-identical."
  - id: chapter_pages
    title: "Chapter pages: a parent track reads its whole subtree"
    size: medium
    depends_on:
      - subtrack_pages
    description:
      "chapter_pages: render every parent track as a chapter. Its own records come
      first, then each subtrack as a `↓ <Field>` section with its records one heading
      level deeper, recursively, clamped at H6, and assembled from source records only.
      Write the parent callout tally and membership sentence, the empty-section stubs,
      and the all-empty teaching state. Pin the order and render invariants, document
      Album subtracks in `docs/records.md`, and measure the sync budget."
  - id: outline_order
    title: "Outline order: record walk and `[!records]` index follow the tree"
    size: medium
    depends_on:
      - choice_outline
    description:
      "outline_order: make `walk_by` group records in outline pre-order, and make
      `index_group_by` render a nested `[!records]` index (inclusive heading counts, own
      records before child groups, empty subtrees omitted). Held outlines fall back to
      today's flat declared order. Track members and `bob records show` group stops
      follow the new order."
  - id: edition_chapters
    title: "Edition chapters: album PDFs nest outline groups"
    size: small
    depends_on:
      - outline_order
    description:
      "edition_chapters: album and record PDF editions follow the nested index tree.
      Each outline group becomes a heading one level deeper than its parent group, with
      nested bookmarks and unique anchors, and flat albums render byte-identical
      editions."
  - id: capture_breadcrumbs
    title: "Capture breadcrumbs: record-value completions show where a choice lives"
    size: small
    depends_on:
      - choice_outline
    description:
      "capture_breadcrumbs: in bob-cli, order Choices record-value completions in
      outline pre-order and add an additive `detail` such as `in 🧱 What is SASE?` for
      nested choices, benched against the capture latency budget. In bob-mac-capture,
      render that detail as the row's secondary text. Capture grammar is unchanged."
  - id: card_paths
    title: "Plugin paths: every track parser, ring, and heading reader learns nesting"
    size: medium
    depends_on:
      - subtrack_pages
    description:
      "card_paths: in bob-plugins, generalize the 4-segment track path parsers to any
      depth (card model, header region, album data, nav groups, link guard, schema
      fallback). Make `track_parent` a managed key and accept a parent-track `↑` hub.
      Build rings from siblings, normalize mapping-form choices wherever plugins read
      album YAML, and classify track-page headings by meta-link target (record vs
      section) in the Records cabinet, open-track-record, body styling, and Record Card
      anchors."
  - id: card_outline
    title:
      "Track Card outline: crumbs, chapter contents, choice tree, real-Obsidian e2e"
    size: medium
    depends_on:
      - card_paths
      - chapter_pages
    description:
      "card_outline: make the Track Card show the outline. Add clickable ancestor crumbs
      in the kicker, a sub-tab offset on the divider tile, the `here · in subtracks`
      dek, and a Records cabinet that nests sections. Add a Tracks cabinet choice tree
      with branch disclosure, a rail whose `↑` is the parent track, and quiet section
      styling in the body. Add a nested fixture to the real-Obsidian track e2e (light
      and dark, zero vault mutation)."
  - id: index_card_outline
    title: "Album Card outline: nested `[!records]` groups fold and link at every level"
    size: small
    depends_on:
      - card_outline
      - outline_order
    description:
      "index_card_outline: teach the Album Card `[!records]` recognizer and the Records
      cabinet to parse nested outline group rows at any indent. Every group level folds
      and wears the hover `↗` to its (sub)track, found by its label path, not by label
      alone."
  - id: choice_pickers
    title:
      "Choice pickers: Record Card breadcrumb and tree picker, Schema Card parent picker"
    size: medium
    depends_on:
      - index_card_outline
      - outline_updates
    description:
      "choice_pickers: give Record Card choice chips the breadcrumb and the nested track
      link, and give the `=` choice picker an indented pre-order tree. The Schema Card
      shows choices nested and adds a Parent picker (self and descendants excluded) with
      a bob-previewed reparent confirmation that names the old and new breadcrumb and
      the pages moved and rewritten."
  - id: pilot
    title: "Pilot: nest the SASE blog's abstraction sections, accept, and record memory"
    size: small
    depends_on:
      - chapter_pages
      - outline_updates
      - edition_chapters
      - capture_breadcrumbs
      - choice_pickers
    description:
      "pilot: after every host reports `album_subtracks_v1`, nest the SASE blog's
      abstraction sections under `what` through `bob albums update`, sync once, read the
      chapter, and check index, walk, cards, PDF dry run, and budgets on the live vault.
      Then apply the accepted memory decisions."
proposed_by: bbugyi200.apollo.research.7r.final.w0
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-05 07:53:51
status: wip
---

- **PROMPT:**
  [prompts/202612/album_subtracks.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/album_subtracks.md)

# Album subtracks: a choice outline whose tracks read as chapters

## Goal

Bryan's task `bob#^album-subtracks` asks for six things:

1. Any choice can name another choice of the same field as its parent.
2. Subtracks live at `~/bob/<album>/tracks/<parent_track>/<track>.md`.
3. A parent track's page renders all of its subtracks.
4. An excellent new glossary term: "album subtrack" (aka "subtrack").
5. The first use case is `sase_blog_zettel`'s `section` field, organizing its
   sub-sections.
6. Subtracks nest recursively.

Today the zettel _SASE is many abstractions_ says "The sub-sections below each describe
one of these abstractions". Yet those nine sections are flat siblings of 🧱 What is
SASE?, because the data model cannot nest them. After this epic, the sentence becomes
structure:

```text
sase_blog_zettel/tracks/section/what.md                 🧱 What is SASE? — the whole chapter: 6 own zettels, then 9 sections (45 zettels)
sase_blog_zettel/tracks/section/what/macros.md          📜 Prompt language (macros) — one section, ↑ climbs to what.md
sase_blog_zettel/tracks/section/what/memory.md          🧠 Memory — ‹ 🤖 Agent CLIs · ↑ 🧱 What is SASE? · 🔁 Turn… ›
sase_blog_zettel/tracks/section/not_ready/slop.md       🗑️ Defining "AI Slop" (decision slop_nesting)
```

This plan implements the consolidated research
`research:202612/album_subtrack_hierarchy/album_subtrack_hierarchy__final.md`. Bryan
agreed with every requirement in it. The one exception is memory: memory changes happen
only through this plan's memory decisions. The research's requirement adjustments stand:

- The `<field>` path segment stays (adjustment 1).
- Outlines apply to single-value fields only (2).
- Parents are full recursive chapters (3).
- Depth has a safety cap of 16 (4).
- Outline order is computed by pre-order DFS (5).
- `[n`/`]n` walk the sibling ring, and `↑ == parent:` (6).
- Every host upgrades before the first `parent:` is written (8).
- Moving a page under a new parent breaks hand-written links to it, an accepted cost
  (9).

Adjustment 7 (v1 blast radius) is kept as phasing. Track pages and their cards land
first. The research's phase 3 follows in this same epic: the walk, the index, editions,
capture completion, and the choice pickers. The research's open questions are settled
here:

- **Section caption.** `↓ <Field label>` (`↓ Section`). It is the album's own words, and
  its verb differs from the record's `↗`.
- **Index nesting.** In this epic (`outline_order`, `index_card_outline`).
- **Pilot timing.** The pilot nests whatever abstraction sections exist when it runs, so
  the pending `^merge-vcs-tools` merge can land before or after.
- **`slop`.** A decision (`slop_nesting`).

## Governing decisions

- `decisions:album-tracks-are-stored-projections`.
  - Subtracks are the same stored, Bob-owned, read-only species, and `bob albums sync`
    remains their only writer.
  - Capture and `bob records` never render, stage, or open a track.
  - A parent chapter is the "one readable chapter" that decision already preferred over
    membership-only pages. Its rejection of membership-callout-only files is why parents
    inline their subtree instead of listing links.
- `decisions:tree-notes-walk-sibling-rings`.
  - `[n`/`]n` walk the sibling ring under one parent, wrapping.
  - Tracks keep their stored step links, as `album_tracks` applied them, and the rail
    paints positions live.
  - `[N`/`]N` stay the tracked-field jump.
- `decisions:cabinets-absorb-catalogs-at-render-time`.
  - The Track Card, Records, and Tracks cabinets paint nesting at render time.
  - Stored bytes stay byte-for-byte bob's, and nothing hides without a working card.
- `decisions:bob-cli-releases-ride-a-daily-train`.
  - Every CLI and JSON change here is additive: new keys, new op fields, a new
    capability, a new finding code. No `!`.
  - Never edit the `Cargo.toml` version or `CHANGELOG.md`.
  - The release train is also why the pilot waits for every host.
- `decisions:capture-keystrokes-have-latency-budgets`.
  - Capture grammar is unchanged, and capture never reads a track.
  - The one capture-lane change (`capture_breadcrumbs`) states its bench cost before and
    after.
- `decisions:mac-capture-is-a-thin-client`.
  - Bob Mac Capture only renders the `detail` bob returns. It never parses the outline.
- `decisions:q-and-ctrl-bracket-mirror-esc`.
  - The Schema Card's reparent preview and parent picker close with Esc, `q`, and
    Ctrl+`[`.
- `decisions:reference-ids-follow-file-stems`.
  - Precedent for keys as identity: a track's path segments are choice **keys**, so
    relabeling never moves a file.
- `decisions:decision-rules-are-read-at-planning-time`.
  - No existing record governs choice hierarchies. The `decision_record` memory decision
    offers to mint one.

## Design principles (Claude leads design)

1. **Intuitive: an outline you already know how to read.**
   - The hierarchy is written exactly where the choice is declared. The YAML reads as
     the outline when children sit under their parents.
   - A record still stores one flat key (`section: macros`). Nothing about records,
     capture, or Bases changes.
   - The folder tree mirrors the outline, so the explorer, GitHub, and the Obsidian
     Outline pane all show the book's shape.
   - A parent page is the chapter you would print. Pressing `]n` from its first record
     visits the same records in the same order.
   - `↑` always climbs exactly one level. Frontmatter `parent:`, the walk line, the
     rail, and `open-parent-note` all agree.
2. **Reliable: a typo never moves a page.**
   - An invalid outline holds only that field's tracks: no creates, updates, or deletes,
     and a finding names the case and the fix.
   - Old bob fails closed on mapping-form choices. The pilot proves every host is
     upgraded before writing one.
   - Albums without parents render **byte-identical** pages, fingerprints, walks,
     indexes, and editions, pinned by goldens and by a live-vault dry run that must
     report zero changes.
   - A reparent happens in one guarded transaction: create, preimage-guarded delete,
     rewrites, and directory pruning. Hand-edited pages never move.
   - Chapters are assembled from source records only, never from child files, so a stale
     or edited child can't leak into its parent.
   - `bob albums update` preserves `parent` through every edit and refuses to orphan
     children.
3. **Beautiful: hierarchy that stays quiet.**
   - The album keeps one hue, with no color per depth.
   - Human labels appear everywhere. Keys appear only in tooltips and paths.
   - Pages use full reading width, with no nested bordered cards.
   - Depth is told by heading size, a crumb trail, a sub-tab offset on the tile, and
     indentation in the cabinets.
   - A section heading is visibly different from a record heading (`↓` versus `↗`) and
     never shouts.
   - An empty subtrack is a two-line stub that shows what is still to write.

## The outline (schema contract)

```yaml
section:
  required: true
  values:
    intro: 🪝 Intro
    what: 🧱 What is SASE?
    macros:
      label: 📜 Prompt language (macros)
      parent: what
    the_agent_cli:
      label: 🤖 Agent CLIs
      parent: what
    # … the other abstraction sections, parent: what …
    how_i_use_sase: 🔍 How I use SASE
```

- **Shape.** A choice entry is `key: <label>` (unchanged) or `key: {label, parent}`, in
  block or flow style.
  - `label` is a required non-empty string, and `parent` is optional.
  - Any other key in the mapping, a missing or non-string label, or an empty mapping is
    a schema `InvalidChoice` error, exactly like today's non-string label.
  - bob writers emit block style. A choice whose `parent` is cleared compacts back to
    `key: <label>`.
- **Model.** `RecordChoice` gains `parent: Option<String>`.
  - Every constructor and reader of `RecordChoice` keeps working with `parent: None`.
  - Raw-YAML readers that pull a choice label straight out of `values:` (for example
    `choice_label_in_map` in `albums/update/ops.rs`) must understand both forms. The
    `choice_outline` phase greps for them all.
- **The tree.** One helper, `ChoiceOutline`, in a new
  `src/native/records/choice_outline.rs`, is built once per field.
  - It parses leniently: forward references are legal.
  - It derives one canonical **pre-order DFS**: roots in declared order, each node's
    children in declared order. The traversal is iterative with an explicit stack and a
    visited set; never trust input depth.
  - Each node exposes `key`, `label`, `parent`, `ancestors` (root first), `depth` (0 for
    roots), `children`, and its pre-order index.
  - It answers `subtree(key)`, `is_descendant(a, b)`, and `siblings(key)`.
  - Every consumer uses it: track paths, rendering, rings, JSON order, walk, index,
    editions, completion, and update validation. When no choice has a parent, the
    pre-order equals declared order, and every consumer must be byte-identical to today.
- **Invalid outlines hold, never flatten.** Validation produces one
  `album_choice_parent_invalid` **warning** per problem.
  - Its `key_path` is `record.fields.<field>.values.<key>.parent`, with the line when
    known, and its message names the case and the fix:

    | Case                             | Message names                                                                 |
    | -------------------------------- | ----------------------------------------------------------------------------- |
    | unknown parent                   | the missing key; if another field declares it, says parents stay in one field |
    | self parent                      | the key                                                                       |
    | cycle                            | the full chain, e.g. `a → b → c → a`                                          |
    | `parent` on a `list: true` field | that outlines need a single-value field                                       |
    | non-string `parent`              | the YAML kind found                                                           |
    | depth > 16                       | the chain and the cap; suggests 2–3 levels                                    |

  - Any problem **holds that field's outline**. Tracks for that field are neither
    created, updated, nor deleted, and existing files under `<album>/tracks/<field>/`
    are guarded but never classified as orphans.
  - While held, the walk, the index, and completion treat the field as flat in declared
    order.
  - Other fields and other albums stay live, and capture is unaffected because records
    store flat keys.
  - The finding suggests the authoring convention: "declare each child under its
    parent".

- **Path safety.** `track_key_is_path_safe` additionally rejects keys ending in `.md`
  (ASCII case-insensitive). Otherwise a parent `foo.md` would mint the file `foo.md.md`
  beside the directory `foo.md/` in confusing ways. A descendant of a path-unsafe choice
  is itself skipped as unsafe; its finding names the unsafe ancestor. Case twins stay
  refused across the whole field.
- **Fingerprint.** `album_schema_fingerprint` serializes a choice as `[value, label]`
  when it has no parent and `[value, label, parent]` when it has one. Every flat album's
  fingerprint is byte-stable (pin it with a test).
- **Schema JSON.** `RecordField::schema_json` choices gain `"parent": "<key>"` only when
  set. This applies to album reports and `bob records show`.
- **Records and direct membership.** A parented choice can still receive records
  directly; there is no forced "General" child. An empty subtrack is legal.

## Track paths and identity

- Root: `<album>/tracks/<field>/<key>.md`, today's path, stable forever.
- Subtrack: `<album>/tracks/<field>/<ancestor keys…>/<key>.md`. The parent page keeps
  its path and gains a sibling children directory (the folder-note shape every album
  already uses). Only a reparented subtree moves.
- Identity stays `(album, field, key)`. The path encodes ancestry but never defines it.
  A file at a non-canonical path is an orphan, deleted only when its trailer proves bob
  wrote it.
- `is_album_tracks_path`, the directory pruners, and the search-exclusion regex
  `/^[^/]+\/tracks\//` already match any depth. Pin nested paths in their tests.
- `bob ref create <album>/tracks/<field>/<ancestors…>/<key>` already resolves the album
  through `album:` (`cached_track_album_link`). Add a nested-path case to its test.

## The chapter page (exact anatomy)

`sase_blog_zettel/tracks/section/what.md` after the pilot (the frontmatter quoting
follows today's `yaml_string_scalar`):

```markdown
---
parent: "[[sase_blog_zettel]]"
type: "[[track]]"
album: "[[sase_blog_zettel]]"
track_field: section
track_value: what
title: 🧱 What is SASE?
aliases:
  - SASE Blog Zettel · Section · 🧱 What is SASE?
---

[[sase_blog_zettel/tracks/section/intro|‹ 🪝 Intro]] ·
[[sase_blog_zettel|↑ SASE Blog Zettel]] ·
[[sase_blog_zettel/tracks/section/how_i_use_sase|🔍 How I use SASE ›]]

> [!track] 45 zettels · 6 here, 39 in subtracks · 🌱 45 seed Every zettel in
> [[sase_blog_zettel|SASE Blog Zettel]] whose Section is 🧱 What is SASE? or nested
> under it. Generated by `bob albums sync` — edit the zettels, not this page.

## Breadth and Depth

[[sase_blog_zettel/breadth_and_depth|↗ Zettel]] · 🌱 Seed · Added 2026-11-14

> [!quote] Claim I have taken a breadth-first approach with SASE, …

## 📜 Prompt language (macros)

[[sase_blog_zettel/tracks/section/what/macros|↓ Section]] · 6 zettels · 🌱 6 seed

### Agent Control Flow

[[sase_blog_zettel/agent_control_flow|↗ Zettel]] · 🌱 Seed · Added 2026-11-15

> [!quote] Claim Agent control-flow …

#### Notes

- 2026-11-20: …

## 🛠️ Tools + Compute

[[sase_blog_zettel/tracks/section/what/tools|↓ Section]] · No zettels yet

<!-- bob:track v1 sha256:… -->
```

`sase_blog_zettel/tracks/section/what/macros.md`, a leaf subtrack:

```markdown
---
parent: "[[sase_blog_zettel/tracks/section/what]]"
type: "[[track]]"
album: "[[sase_blog_zettel]]"
track_field: section
track_value: macros
track_parent: what
title: 📜 Prompt language (macros)
aliases:
  - SASE Blog Zettel · Section · 🧱 What is SASE? › 📜 Prompt language (macros)
---

[[sase_blog_zettel/tracks/section/what/automation|‹ ⚙️ Config, Plugins, and Services]] ·
[[sase_blog_zettel/tracks/section/what|↑ 🧱 What is SASE?]] ·
[[sase_blog_zettel/tracks/section/what/the_agent_cli|🤖 Agent CLIs ›]]

> [!track] 6 zettels · 🌱 6 seed Every zettel in [[sase_blog_zettel|SASE Blog Zettel]]
> whose Section is 📜 Prompt language (macros). Generated by `bob albums sync` — edit
> the zettels, not this page.

## Agent Control Flow

…
```

The rules:

- **Frontmatter.**
  - The key order is `parent`, `type`, `album`, `track_field`, `track_value`,
    `track_parent`, `title`, `aliases`.
  - `parent:` names the parent track by its exact path link, or the album for roots
    (unchanged).
  - `track_parent:` appears **only on subtracks**, so root pages are byte-identical. It
    lets a cold card skip path parsing.
  - A subtrack's one alias is
    `<Album> · <Field> · <ancestor labels joined by " › "> › <label>`.
  - `TRACK_VERSION` stays 1, following the `2448cc67` precedent: changed pages classify
    `stale` once and resync, and nothing freezes as `edited`.
- **Walk line.**
  - `‹`/`›` step through the **sibling ring**: the same field, the same parent, sibling
    pre-order, wrapping, with empty siblings included.
  - `↑` links the parent track with its sanitized label, or the album for roots.
  - With a single sibling, only the `↑` link is written (today's one-value rule, per
    level).
  - Two siblings point both arms at each other.
  - On flat fields this is exactly today's ring.
- **Membership is inclusive.** A page's members are every record whose validated value
  is the page's choice or any descendant, in album walk order.
  - The page's _direct_ members are those whose value is exactly the page's choice.
  - Count, `latest`, and the status `breakdown` are inclusive.
- **Callout.** A leaf's callout is today's, byte for byte. A parent's head is the
  inclusive tally with one split segment:
  - `N here, M in subtracks` when both are > 0;
  - `all in subtracks` when N = 0;
  - omitted when M = 0, so a parent whose subtracks are all empty reads like a leaf with
    stubs.

  Its membership sentence ends `… is <label> or nested under it.`
  - A parent with occupied descendants never shows the empty-track teaching sentence.
  - An all-empty parent keeps the teaching sentence (`No zettels yet`, `Set \`section:
    what\` …`) plus its stubs.

- **Chapter body.** Own records come first: today's record block (H2, meta line,
  featured quote, demoted body). Then each child in sibling order, as a **section
  block**, recursively:
  - A section block is a heading with the child's label, then the meta line
    `[[<child path>|↓ <Field label>]] · <that child page's own tally head>`. The tally
    is the same text as that page's callout head, so the split segment appears when the
    child is itself a parent.
  - An empty child, meaning its whole subtree is empty, writes only
    `[[<child path>|↓ <Field label>]] · No <plural> yet`.
  - The section's own records come next, then its child sections. Nothing is ever read
    from a child file.
- **Heading depth.** `k` is a record's or section's depth below the page (0 = the page's
  own records).

  | Element                | Level                | Past H6        |
  | ---------------------- | -------------------- | -------------- |
  | Section at depth k ≥ 1 | H(1 + k)             | bold paragraph |
  | Record heading         | H(2 + k)             | bold paragraph |
  | Record body heading L  | H(max(L, 2) + 1 + k) | bold paragraph |

  At k = 0 this is exactly today's demotion, so leaves and flat albums don't churn.
  Generalize `demoted_heading` with the offset; never duplicate it.

- **Meta lines inside a chapter.** The track's own scalar field is omitted from every
  record's meta line on the page, because the enclosing heading already says it. All
  other meta rules are unchanged.
- **Cost discipline.** Project each record's chrome-stripped body once per sync, and
  apply the heading offset per placement. A record appears on its own page and on every
  ancestor page.
- **Determinism and tidy invariance.** Pin pure-function bytes, LF, one trailer, and
  `render(tidy(x)) == render(x)` for chapter pages too.

## Navigation

- `[n`/`]n`: the sibling ring under one parent, read from the stored walk line. Root
  rings now hold only roots, so once a field nests, its root pages' rings change.
- `↑`, frontmatter `parent:`, and `open-parent-note` name the page one level up. The
  rail's parent arm reads "🧱 What is SASE? · Section · 3 of 9".
- `[N`/`]N`: the tracked-field jump, unchanged. It goes to each field's first track in
  pre-order.
- Root sibling rings plus inlined chapters already read the whole post in book order
  without duplication: `]n` from `what.md` goes to `how_i_use_sase.md`.

## JSON and CLI contract (all additive)

`bob albums list|check|sync -f json`:

- `capabilities` gains `album_subtracks_v1` beside `album_tracks_v1`.
- `tracks.items[]` follow field schema order, then **pre-order** within each field
  (declared order for flat fields). Each item gains:
  - `parent`: a key or `null`;
  - `depth`;
  - `ancestors`: keys, root first;
  - `children`: keys in sibling order;
  - `direct`: the direct member count.

  `count` keeps its documented meaning ("the page's member count"), which becomes
  inclusive. An old plugin therefore shows a full chip for a container parent, never a
  dashed empty one.

- `tracks.fields[]` gains `subtracks` (how many of the field's tracks have a parent) and
  `held` (true when the field's outline is held; a held field reports `tracks: 0` and no
  items).
- Schema `fields[].choices[]` gains `parent` when set.
- New warning `album_choice_parent_invalid`.
- `bob albums update` dry-run results gain a `tracks` consequence for ops that change
  the outline (see `outline_updates`).
- Human sync output is unchanged in shape; moves read as one create plus one delete.

## Editing the outline (`bob albums update`)

- **Safety (mandatory before any vault carries a parent).**
  - Every choice helper in `albums/update/ops.rs` carries the whole YAML entry, not just
    a string label: `choice_order`, `choice_label_in_map`, `insert_choice`,
    `move_choice`, `set_choice_label`, and `remove_choice`.
  - Today `insert_choice` and `move_choice` `filter_map` through `choice_label_in_map`,
    so a mapping-form choice would be **silently dropped** by any later `choice.add` or
    `choice.move`. Pin that it no longer can.
  - The span writer (`spans.rs`) patches a mapping-form entry's `label:` line in place,
    preserving the `parent:` bytes, and renders new mapping entries in block style.
  - `choice.set {label|emoji}` preserves `parent`.
  - `choice.remove` refuses `choice_has_children` whenever the choice has children, even
    at zero records. The refusal reports the child count and names the children.
  - `field.set {list: true}` on a field whose outline has any parent refuses
    `choice_parent_list_field`.
- **Parent ops.**
  - `choice.add` and `choice.set` accept `parent: "<key>"`, and `choice.set` also
    accepts `parent: null` to clear it and compact the entry.
  - Refusal `choice_parent_invalid` covers each case, with a message: unknown, self, a
    descendant (it would form a cycle), a list field, and depth > 16.
  - Inverses restore exactly: removing a parented leaf restores it with its parent at
    its slot, and a reparent's inverse restores the prior parent.
- **Preview consequence.** For any envelope that changes a field's outline, the result
  carries a `tracks` consequence computed by planning tracks for the before and after
  schemas. Name the keys in `docs/records.md`. It holds:
  - the changed choices, each with its old and new breadcrumbs (labels);
  - `moves[]` with the old and new paths for the choice and every descendant;
  - `rewrites`, the other track pages whose bytes change (ancestors, ring neighbours).

  This preview is the Schema Card's confirmation text (`choice_pickers`).

## Outline everywhere else

- **Record walk (`walk_by`).** Groups follow outline pre-order: each node with own
  records is one group, and the needs group comes last. `[N`/`]N` jump between group
  heads in that order.
  - Track members, and so chapter order, follow the walk.
  - With a held outline, or no parents, behaviour is today's byte for byte.
- **`[!records]` index (`index_group_by`).** On an outlined field the index nests:

  ```markdown
  > - **🧱 What is SASE?** · 45
  >   - [[sase_blog_zettel/breadth_and_depth|Breadth and Depth]] — 🌱 Seed · …
  >   - **📜 Prompt language (macros)** · 6
  >     - [[sase_blog_zettel/agent_control_flow|Agent Control Flow]] — 🌱 Seed · …
  >   - **🤖 Agent CLIs** · 4
  >     - …
  ```

  - Heading counts are inclusive, so top-level counts still sum to the album total.
  - A node's own records come before its child headings.
  - A subtree with no records is omitted, like today's empty groups.
  - When `index_by` subgroups apply, they nest inside each node's own-records block.
  - The tally line is unchanged.

- **PDF editions.** Edition order already equals `[!records]` order. Groups nest as
  headings one level per depth, with nested bookmarks and unique group anchors. Flat
  albums render identical editions.
- **Capture completion.**
  - Record-value candidates for Choices fields come in outline pre-order.
  - A nested choice carries an additive `detail`: `in 🧱 What is SASE?`, joined with `›`
    for deeper ancestors.
  - Matching stays on the choice's own key and label.
  - Bob Mac Capture shows `detail` as the row's secondary text.
  - Zero grammar changes.

## The Obsidian experience (bob-plugins)

- **Kicker.** `TRACK · 📇 SASE Blog Zettel · Section · 🧱 What is SASE?`.
  - Each ancestor crumb is clickable and opens that track. The album crumb opens the
    album, as today.
  - On narrow panes, middle crumbs ellipsize first, keeping the album and the immediate
    parent visible. The full trail shows in the tooltip.
  - Labels resolve local-first from the album note's cached schema, so identity paints
    before any report.
- **Tile.** The divider tile's tab stop shifts by depth, quantized, so form (not just
  hue) says "subtrack" in grayscale.
- **Dek.** It reads `45 zettels`, then a quiet `6 here · 39 in subtracks` chip pair,
  then the status chips. The dek uses inclusive counts.
- **Records cabinet on a parent page.** Own record rows come first, then one section row
  per child (label, inclusive count, a `↓` that opens the subtrack). Under each section
  row, its record rows sit indented with a hairline guide in the album hue, recursively.
  - Clicking any row scrolls to its heading at whatever level.
  - Section rows fold, as render-time state only.
- **Tracks cabinet.** Flat fields keep today's chip row. A field with an outline shows
  its roots on the chip row; a root with children wears a small `▸ n` caret.
  - The branch containing the current page is open: beneath the row, an indented sub-row
    prefixed `🧱 What is SASE? ›` holds the children's chips, recursively.
  - Other branches open on caret click. Clicking a chip still navigates.
  - The current choice and its ancestors wear the album hue.
  - A chip is dashed only when its whole subtree is empty.
  - Keys show only in tooltips.
- **Rail.** `‹ prev · ↑ <parent> · <Field> · k of n · next ›`, where the parent arm is
  the parent track for subtracks and the album for roots, and the position counts within
  the sibling ring. The group arms are unchanged.
- **Body.** Record headings at any level keep the record style; section headings get a
  quieter section style:
  - a hairline rule in the album hue above;
  - the `↓ Section · 6 zettels` meta line as a muted eyebrow pill;
  - no box and no extra color per depth.

  Classification is by the meta line's first link target: under `<album>/tracks/` means
  a section, a record path means a record. It never assumes "every H2 is a record".

- **Record Card.** A choice chip on a nested value reads
  `🧱 What is SASE? › 📜 Prompt language (macros)`, with the ancestors muted. It opens
  the record's own subtrack, scrolled to the record's heading at any level.
  - The `=` picker lists the outline in pre-order with depth indentation and the usual
    digit codes.
  - A filtered match shows its ancestor breadcrumb dimmed.
- **Schema Card.** Choices display nested.
  - Each choice gains a Parent action: a picker that excludes the choice itself and its
    descendants and offers "No parent".
  - Confirming shows bob's preview: "📜 Prompt language (macros): Section › → Section ›
    🧱 What is SASE? · 1 page moves · 3 pages rewritten". Enter applies it through
    `bob albums update`.
  - Esc, `q`, and Ctrl+`[` close it.
- **`[!records]` index (Album Card).** Nested group rows fold at every level and wear
  the hover `↗` to their (sub)track. The lookup is by label path within the group
  field, never by label alone.
- **Fail-open everywhere.** Anything the card can't parse shows the stored header and
  native Properties. Painting never writes the vault or spawns bob.

## Rollout and the pilot

1. Every code phase lands while no vault note carries `parent:`. Each bob-cli phase that
   touches projections proves this with a **live-vault dry run**: `bob albums sync -d`
   with the new build must report zero changes to tracks, indexes, walks, and catalogs
   against `~/bob`. That makes flat byte-identity true in production as well as in
   goldens.
2. An old bob reading a mapping-form choice rejects the schema and holds the album
   (verified: `parse_field_kind` refuses non-string labels). It never churns, but
   capture into that album refuses. So the pilot first checks that every host (apollo,
   athena, the Mac's capture bob) reports `album_subtracks_v1`, and that the plugins
   carrying `card_outline` and `choice_pickers` are deployed.
3. The pilot writes the outline through `bob albums update`, dogfooding the parent ops
   and the preview. One `bob albums sync` then makes one commit:
   - creates the nested pages;
   - deletes the flat ones (bob-written, preimage-guarded);
   - rewrites `what.md` as the chapter;
   - rewrites the affected root ring neighbours.
4. **Rollback.** Clear the parents (one `bob albums update` envelope) and sync.

## Budgets

| Measure                                                         | Budget                                                            |
| --------------------------------------------------------------- | ----------------------------------------------------------------- |
| `bob albums sync -d` on the live vault, flat (before the pilot) | within noise of the pre-epic number, recorded by `subtrack_pages` |
| `bob albums sync -d` on the live vault after the pilot          | ≤ 50 ms above the pre-pilot number                                |
| Track corpus growth from the pilot                              | about +21 KB (research measure); report the real number           |
| Capture record-value completion keystroke (bench)               | no regression beyond bench noise                                  |

## Phases

Every phase reads this whole plan first.

- **bob-cli phases** finish with `just check`. Before touching `docs/`, read the
  `docs.md` reference memory with `/sase_memory_read`.
- **bob-plugins phases** are opened with `/sase_repo`.
  - Read its `AGENTS.md`. Edit `src/` fragments, never generated `main.js`, and keep
    each fragment at or under 1000 lines (split new fragments in `src/fragments.json`).
  - Bump the touched plugin manifests and regenerate the docs inventory row
    (`npm run docs:gen`).
  - Finish with `npm run build`, `npm test`, `npm run docs:check` (with `BOB_CLI_DIR`
    set), and `bob plugins sync`.
- **The bob-mac-capture change** gates with `Scripts/macos-ci-check` before landing, or
  a `/sase_monitor` exact-SHA macOS watch after pushing.
- **The vault.** No phase before `pilot` writes `parent:` into any vault note. A phase
  may install its build (`just install`) to run read-only dry runs against `~/bob`.

### Phase `choice_outline` (bob-cli)

- **Parser.** In `src/native/records/schema.rs`, parse each choice as a string or a
  `{label, parent}` mapping, with the shape errors described in "The outline".
  - Add `parent` to `RecordChoice` and update every constructor.
  - Grep for raw-YAML readers of `values:` labels across `src/` and route them through
    one helper that understands both forms. The `albums/update/ops.rs` helpers belong to
    `outline_updates`, but must at least not panic here.
- **Outline.** Add `src/native/records/choice_outline.rs` with `ChoiceOutline` and its
  error enum.
  - Use an iterative DFS and full-chain cycle reporting.
  - Apply the depth cap of 16.
  - Unit-test every case, including forward references, multiple roots, deep chains, and
    a 10,000-deep adversarial chain (no recursion, no stack overflow).
- **Album declaration.** In `src/native/albums/mod.rs`, build each Choices field's
  outline once.
  - Store the effective per-field outline state on `AlbumDeclaration` (valid outline or
    held).
  - Emit `album_choice_parent_invalid` findings with line numbers. Extend
    `track_key_findings` for the `.md` suffix and unsafe ancestors.
  - Expose a small API that the sync, walk, index, and completion phases call to get a
    field's effective outline (`None` when held or flat).
- **Field-level hold in sync.** In `tracks_sync.rs`, a held field plans no edits or
  removals, and its subtree never yields orphans. Report it in `fields[]` with
  `held: true`. Its files stay read dependencies so the transaction still guards them.
  Test: an album with one held field and one healthy field syncs the healthy one and
  leaves every byte under the held field untouched, including a bob-written page that
  would otherwise be an orphan.
- **Fingerprint and schema JSON.**
  - Serialize parent only when present, and pin the flat fingerprint against today's
    value.
  - Add `parent` to `schema_json` choices.
- **Tests and docs.**
  - Old-bob fail-closed is a property of shipped binaries, so instead document it.
  - Add `docs/records.md` coverage of the schema shape and the finding (a short "Choice
    outlines" paragraph under Schema). The full § Album subtracks lands in
    `chapter_pages`.

### Phase `outline_updates` (bob-cli)

- Implement "Editing the outline": the safety rules, the parent ops, the inverses, and
  the preview consequence, across `albums/update/{protocol,ops,spans,plan,run}.rs`.
- **Tests.**
  - Each op on a field mixing string and mapping entries, in block and flow styles,
    keeps every untouched byte.
  - `choice.add`/`choice.move` no longer drop mapping entries (regression first).
  - `choice.set` label/emoji keeps `parent`.
  - Every refusal, with its message.
  - Undo round-trips: apply an envelope, then its inverse, and get the original bytes.
  - Clearing a parent compacts the entry.
  - The preview lists the right moves and rewrites for a reparent of a subtree with
    descendants.
- **Docs.** Update `docs/records.md` "Updating an album schema" with the new op fields,
  refusals, and the preview consequence's exact key names. Also update the module doc
  comment's wire examples in `albums/update/mod.rs`.

### Phase `subtrack_pages` (bob-cli)

- **Before any change.**
  - Record `bob albums sync -d` timing on the live vault.
  - Add golden tests that capture today's exact track bytes, walk lines, and report JSON
    for representative fixture albums: scalar and list fields, one-value fields, empty
    tracks, and `walk_by` plus `index_group_by`.
- **Implementation.**
  - In `tracks.rs`, make `track_path` take the ancestor chain.
  - `project_track_membership` gains inclusive members plus a direct count, built from
    the outline's subtrees; scalar fields only, and list fields keep today's behaviour.
  - Order items in pre-order.
  - In `track_render.rs`, write the frontmatter (`parent` link, `track_parent`, alias
    chain) and the sibling-ring walk line with the `↑` parent.
  - Parent pages still list their **direct** records only in this phase; chapters arrive
    in `chapter_pages`.
  - In `tracks_sync.rs` and `report.rs`, add the JSON additions and the capability.
- **Moves.**
  - Test a leaf moving under a parent, a subtree moving (descendants follow), a child
    moving back to root (the emptied directory is pruned), and a hand-edited old page
    staying as an `album_track_orphan` while the new page is created.
  - Test that a repeated sync is a no-op.
- **Proof.**
  - The goldens are unchanged for every flat fixture.
  - A live-vault `bob albums sync -d` with the new build reports zero changes.
- **Docs.** Update `docs/records.md` Album tracks (paths, the walk line, and the JSON
  item and field keys) and `docs/reference/json-outputs.md` (the capability).

### Phase `chapter_pages` (bob-cli)

- **Rendering.** Implement "The chapter page" in `track_render.rs`:
  - section blocks, the depth table with clamping, and the omitted own-field meta;
  - the callout split segment and the "or nested under it" sentence;
  - stubs and the all-empty teaching state;
  - the once-per-sync body projection cache.
- **Tests.**
  - Goldens for `what.md`-shaped and `macros.md`-shaped pages built from a fixture album
    shaped like the pilot, plus a depth-6 outline that exercises every clamp.
  - Properties:
    - "a parent page's record order == its subtree's order in `project_walk`", with
      `walk_by` on the field and the YAML in convention order;
    - `render(tidy(x)) == render(x)` for chapter pages;
    - an edited or stale child file never changes the parent's bytes;
    - flat goldens stay unchanged.
- **Proof.**
  - A live-vault dry run shows zero changes.
  - Measure the sync budget on a scratch copy of the vault: clone `~/bob` to a temp
    directory, apply the pilot outline there, and sync. Record the numbers in the phase
    bead.
- **Docs.** Add `docs/records.md` § "Album subtracks" with:
  - the schema shape, the authoring convention, and the eligibility rules;
  - paths and identity, including the stated cost: reparenting moves pages, so link to
    records or the album from hand-written notes, not to a subtrack;
  - the chapter anatomy and the heading table;
  - navigation, holds, JSON, and the rollout rule (upgrade every host first).

  Mention subtracks in the `bob albums sync` long help.

### Phase `outline_order` (bob-cli)

- **Walk.** In `walk.rs`, order `bucket_choice_members` groups by the field's effective
  outline pre-order.
- **Index.** In `grouping.rs` and `index.rs`, give `RecordGroup` an outline depth and
  inclusive counts, and render the nested index as specified. That covers inclusive
  heading counts, own records first, omitted empty subtrees, and `index_by` subgroups
  nested inside own-record blocks.
- **Downstream.** Track membership order and `bob records show` group stops follow
  automatically. Verify both.
- **Tests and proof.**
  - Add goldens for a nested index and walk, where the YAML is deliberately _not_ in
    convention order (so pre-order differs from declared order).
  - Test that a held outline falls back to today's bytes.
  - Pin the flat goldens.
  - A live-vault dry run shows zero changes.
- **Docs.** Update `docs/records.md` "Record walk" and the index paragraphs.

### Phase `edition_chapters` (bob-cli)

- **Editions.** In `src/native/highlights_ref/note_snapshot/` (`album.rs`,
  `album_projection.rs`, `view.rs`, and the `note.lua`/`note.tex` templates as needed):
  - carry the nested grouping into `AlbumEdition`;
  - render each group heading at `group level + depth`, clamped like tracks;
  - nest bookmarks and keep anchors unique (`edition-group-<value>` stays unique per
    key).
- **Tests.** Add a nested-edition golden plus a flat-edition byte-identity check.
- **Proof.** A dry-run `bob ref create sase_blog_zettel -d` on the live vault still
  succeeds.

### Phase `capture_breadcrumbs` (bob-cli, bob-mac-capture)

- **bob-cli.**
  - In `src/native/capture_complete/records.rs` and `model.rs`, order Choices value rows
    by the effective outline.
  - Add the optional `detail` to `RecordValueCandidate` (skipped when `None`). Compute
    it from the already-parsed schema; no new reads per keystroke.
  - Bench the record-value completion lane before and after with the repo's capture
    bench, and record both numbers.
- **bob-mac-capture.**
  - Decode `detail` with `decodeIfPresent` on the completion candidate.
  - Set it as `secondaryText` for `.recordValue` rows in `CompletionRowContent`, and add
    a unit test.
  - Run the macOS gate described above.
- **Docs.** Update `docs/completion.md` (or the capture record section) for the new
  field.

### Phase `card_paths` (bob-plugins)

All of these are in `plugins/bob-ledger-tools/src` unless prefixed `NH/`
(`plugins/bob-navigation-hotkeys/src`).

- **Path parsing.**
  - `249ze-track-card-model.js` `trackCardParsePath` accepts ≥ 4 segments with
    `parts[1] === "tracks"` and returns `ancestors = parts.slice(3, -1)`.
  - Add `track_parent` to the managed keys.
  - `trackCardItemFor` and `trackCardRing` select by `(field, value)` and ring by
    `(field, parent)`.
- **Header region.** In `249zf0-track-card-header-region.js`:
  - validate `track_parent` against the path;
  - accept walk arms whose tail is `field/ancestors…/sibling`;
  - accept an `↑` hub that is the parent track path for subtracks, or the album for
    roots.
- **Other parsers.**
  - `241l-plugin-album-data.js` `albumIsTrackPath`: the cold rule becomes
    `parts.length >= 4 && parts[1] === "tracks"`.
  - `296l-plugin-nav-groups-track.js`: generalize the regex, make the ring siblings, and
    keep the field jump.
  - `NH/641-album-record-link-guard.js`: generalize the regex.
  - `NH/551-plugin-album-schema-fallback.js`: make the fallback ≥ 4 segments.
- **Mapping-form choices.** Add one shared helper that normalizes a choice entry read
  from album frontmatter (`string` or `{label, parent}`). Use it at every site that
  reads `record.fields.*.values` from the metadata cache. Audit both plugins, including
  `241u-plugin-album-header-model.js` and the schema fallback, so nothing renders
  `[object Object]`.
- **Heading classification.**
  - `trackCardMemberRows` (`249ze`) returns record rows at any level plus section rows,
    each with a depth. Classify by the first link of the meta line under the heading.
  - `trackCardOpenRecordTarget` (`249zg`) uses the nearest enclosing _record_ heading
    and its `↗` link, so it never opens a `↓` section link as a record.
  - `trackHeaderBodyStyleLines` (`249zf0`) and the Live Preview twin (`249zf3`) style
    record headings at any level and give section headings and `↓` meta lines their own
    classes. This phase only adds the classes; `card_outline` styles them.
  - `recordSheetTrackAnchorFor` (`242i`) finds the record's heading at any level, and
    the chip's track link uses the report item's `path`, never a hand-built 4-segment
    path.
- **Tests.**
  - Update the suites that pin 4-segment shapes.
  - Add nested cases to `test-ledger-tools-track-card.cjs`, `-track-card-ux.cjs`,
    `-track-header-ownership.cjs`, `test-ledger-tools-albums-data.cjs`, and
    `test-navigation-*`. Use a fixture page with exactly the anatomy in this plan.
  - Flat pages must behave identically.

### Phase `card_outline` (bob-plugins)

- **Card.** Implement "The Obsidian experience" for the Track Card:
  - the kicker crumbs (`249ze` `trackCardKickerParts`, `249zf1` build);
  - the tile tab offset (`240g`, `249ze`);
  - the dek split;
  - the nested Records cabinet (`241te`) and the Tracks cabinet tree (`241tf`), plus
    styles;
  - the rail parent arm (`249zf1` `trackCardRailSpec`);
  - section styling in Reading and Live Preview.
- **E2E.** Build bob-cli from master (it includes `chapter_pages`) and point `BOB_BIN`
  at it. Extend `scripts/obsidian-track-ui-e2e.cjs` and its lib with a nested album
  fixture:
  - a parent page with own records and two sections, one of which has a depth-2 child;
  - a singleton sibling ring;
  - an empty stub.

  Assert:
  - the kicker crumbs and rail arms;
  - the cabinet tree with the current branch open;
  - Records cabinet scroll targets at H2 and H3;
  - `]n`/`[n`/`↑`, and `[N` still jumping fields;
  - light and dark screenshots;
  - zero vault mutation.

- **Docs.** Update `docs/track-card.md` and the cabinets reference.

### Phase `index_card_outline` (bob-plugins)

- **Recognizer.** In `241r-plugin-album-records-model.js` and
  `241s-plugin-album-records-dom.js` (and the region spec `240wf` if its grammar needs
  it):
  - parse nested `**Label** · N` rows at any indent, telling outline groups apart from
    `index_by` subgroups by the group field's choices;
  - fold every level;
  - decorate each outline heading with the hover `↗` to its track, resolved by the
    label path within the group field.
- **Records cabinet.** `241tb` follows the same tree.
- **Tests.** Add unit tests for nested, flat, and `index_by` mixes, and update
  `docs/albums.md`.

### Phase `choice_pickers` (bob-plugins)

- **Record Card.**
  - Breadcrumb chips (`242i`).
  - An indented pre-order picker with digit codes (`242n`, `242o`) and filtered
    breadcrumbs.
- **Schema Card.**
  - Nested choice display (`241w`, `241x`, `241yc`).
  - The Parent action and picker, with self and descendants excluded and a "No parent"
    option.
  - The preview runs `bob albums update` as a dry run with the parent op and renders the
    `tracks` consequence (old → new breadcrumb, moved pages, rewritten pages). Enter
    applies through the existing guarded update path (`242c`).
  - Esc, `q`, and Ctrl+`[` close it.
- **Tests.** Unit tests for the picker exclusion and the preview rendering, plus one e2e
  step that reparents in a temp vault and sees the page move.
- **Docs.** Update `docs/record-card.md` and the Schema Card docs.

### Phase `pilot` (live vault, all repos)

1. **Hosts.**
   - Read the `tailnet.md` reference memory with `/sase_memory_read`.
   - On apollo, athena, and the Mac, `bob albums list -f json` must list
     `album_subtracks_v1`, and `bob plugins sync` must have deployed the plugins
     carrying `choice_pickers`.
   - If any host lags, do not touch the vault. Hand a polling wait (for the next release
     train) to `/sase_monitor` and resume when every host reports the capability.
2. **Baseline.** Run `bob albums sync -d` on `~/bob`; it must report zero changes.
   Record the timing.
3. **Outline.** Write one `bob albums update sase_blog_zettel` envelope with
   `choice.set {parent: "what"}` for every abstraction section declared between `what`
   and `how_i_use_sase`. Today those are `macros`, `the_agent_cli`, `memory`, `turn`,
   `gate`, `plan`, `project`, `tools`, and `automation`. Use the list as declared when
   this phase runs.
   - Add `slop → not_ready` when `slop_nesting = nest`.
   - Run the dry run first and check that its `tracks` consequence lists exactly the
     expected moves. Then apply.
4. **Sync.** Run `bob albums sync -d`, review the diff, then `bob albums sync` (one
   commit). A second sync must be a no-op.
5. **Spot checks.**
   - Read `what.md` end to end, and follow ring, `↑`, and section links.
   - Check the `[!records]` index nesting.
   - `]n` order on records must match the chapter order.
   - `bob albums check` shows no new findings.
   - Run `bob ref create sase_blog_zettel/tracks/section/what -d` and
     `bob ref create sase_blog_zettel -d`.
   - Measure the Budgets table and record the numbers in the bead's closing note.
   - Open `what.md` and `what/macros.md` in real Obsidian through the track e2e
     harness's read-only mode or screenshots.
6. **Memory.** Apply the accepted memory decisions with `/sase_memory_write`, then
   regenerate the published glossary (`just docs-gen`, `just docs-check`).
7. **Hand-off.** Give Bryan the final outline, the commit, and the budgets. Point out
   the optional depth-2 idea from the research (a `memory_webs` child under `memory`) as
   a writing call for him, not something this epic applies.

## Memory

All memory edits happen in the `pilot` phase through `/sase_memory_write`, and only as
the decisions allow. A phase worker whose decision is off records a
`PROPOSED FOLLOW-UP:` note instead.

> [!decision] glossary_subtrack Add `glossary:album-subtrack` (aka subtrack), adapting
> the research §6 draft to this plan's final contract. It should cover:
>
> - a choice of a single-value Choices field that names a same-field `parent`
>   (`key: {label, parent}`);
> - the same stored track species and one writer;
> - the folder-note path with the `<field>` segment;
> - flat record values, so reparenting edits no record;
> - recursive nesting;
> - the parent track as a chapter (`↓ <Field>` sections, one heading level deeper);
> - `↑ == parent:`, sibling `[n`/`]n`, and the unchanged `[N`/`]N`;
> - holds on invalid outlines.
>
> It names what a subtrack is _not_: a record, a sub-album, a nested record folder, an
> index group, a list-field value, or a music subtrack. It links `[[album-track]]`,
> `[[album-note]]`, `[[record-note]]`, `[[track-card]]`, and `[[link-walk]]`.

> [!decision] glossary_corrections Each of these strands states something this epic
> makes false.
>
> - **`glossary:album-track`.**
>   - Rewrite the path sentence to cover
>     `<album>/tracks/<field>/<ancestor keys…>/<key>.md`.
>   - Say that parent tracks also hold their subtracks' records as nested sections.
>   - Say that a subtrack's `parent` links to its parent track.
>   - Say that `[n` / `]n` step between sibling choices under one parent (today: "`[n` /
>     `]n` step between choices of the same field").
>   - Link `[[album-subtrack]]`.
> - **`glossary:track-card`.** Describe the kicker's ancestor crumbs (today: "a
>   `TRACK · <Album> · <Field>` kicker"), the rail's parent-track `↑`, and the Records
>   cabinet's nested sections.
> - **`glossary:record-note`.** Change "with `walk_by` set, the field's choice groups in
>   declared order and then title order" to the field's outline pre-order (declared
>   order when the field has no parents).

> [!decision] decision_record Add `decisions:album-subtracks-nest-by-choice-parent`.
>
> - **Applies to:** bob-cli albums, bob-plugins, the vault.
> - **Claim:**
>   - the parent lives on the choice;
>   - folder-note paths keep the field segment;
>   - records keep exact flat values;
>   - parent tracks render full chapters assembled from source records;
>   - sibling rings;
>   - invalid outlines hold;
>   - one writer.
> - **Rejected:** flat subtrack paths, summary-only parents, path-shaped keys, a second
>   field, record-to-record parents, render-only trees, and a top-level outline key
>   (version-skew churn).
> - **Costs:** reparents move files and break hand links; parents duplicate descendant
>   bytes.
> - **Reopens when:** link breakage bites (then use flat paths), list-field outlines are
>   wanted, or chapter write-back is wanted.
> - **Evidence:** this plan, the research report, and the landing commits.

## Non-goals

- **List-field outlines.** cdx's deepest-assigned placement rule is the recorded
  follow-up if a real use appears.
- **Repairing hand-written links to a moved subtrack.** Document the convention instead.
- **Record-to-record hierarchy, sub-albums, or nested record folders.**
- **A stored `[!subtracks]` overview callout.** The heading tree is the table of
  contents.
- **Capture grammar changes.**
