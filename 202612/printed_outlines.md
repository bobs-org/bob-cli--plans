---
tier: epic
title: "Printed outlines: album, track, and record PDFs that read like the album"
goal: "`bob ref create` prints an album's choice outline as the book's structure and its
  descriptions as the book's voice. Album editions nest sections with depth-aware
  typography, an indented Contents with one-line abstracts, and a Key that defines every
  described chip. `-S` selects whole subtrees. Track pages print as track editions: the
  chapter typeset from source records, with the choice description as its dek. Record
  editions print again, and their kicker names the record's place in the outline.
  Undescribed flat editions keep today's projected bytes.

  "
decisions:
  contents_abstracts:
    ask:
      How should an album, track, or record edition's Contents treat a described
      section?
    choices:
      abstracts:
        A muted one-line description under each title; about one line per section
      titles: Titles only, as today; definitions print only at each section opener
    default: abstracts
    why: Paper has no hover, so the Contents becomes a reading map
    answer: abstracts
  decision_record:
    ask:
      Record the printing architecture as a new `decisions:editions-print-from-sources`
      strand?
    memory:
      - decisions:editions-print-from-sources
    default: false
    answer: false
phases:
  - id: record_anchor
    title: "Record editions print again: emit the record's own destination"
    size: small
    depends_on: []
    description:
      "record_anchor: every `bob ref create <album>/<record>` refuses today with `album
      edition lost 1 records (rec-…)`, because a record edition never prints its `rec-*`
      anchor while the coverage check expects it. Emit the anchor, keep the fail-closed
      check, and add the real-pandoc test that would have caught it."
  - id: nested_print
    title:
      "Nested print: depth-aware openers, records, Contents, bookmarks, kickers, and
      subtree `-S`"
    size: medium
    depends_on:
      - record_anchor
    description:
      "nested_print: make album editions print the outline correctly at every depth.
      Classify headings by class, never by level; give each group depth its own opener;
      keep records identical at every depth (hairlines and row/full switching included);
      indent Contents by depth; raise the bookmark depth; rewrite kickers as sibling
      position plus inclusive count; make `-S` keep whole subtrees with ancestor
      context. Add breadcrumbs to nested-choice chips, empty-group lines, and the record
      edition kicker."
  - id: described_print
    title: "Described print: styled ledes, Contents abstracts and rule, and the Key"
    size: medium
    depends_on:
      - nested_print
    description:
      "described_print: give group ledes their own quiet style, print the group field's
      rule above Contents and each described section's abstract inside it (per
      contents_abstracts), and add the Key, which defines every described chip a reader
      will meet. Album and record editions only. Undescribed editions keep today's
      projected bytes."
  - id: track_editions
    title:
      "Track editions: `bob ref create <track>` prints the chapter from source records"
    size: medium
    depends_on:
      - described_print
    description:
      "track_editions: route album track pages to a new Track edition kind built by the
      album edition engine from the same pure planner `bob albums sync` uses. It gets a
      TRACK masthead with the description as dek and the stored tally as meta, own
      records first, then subtracks as nested sections. Add album-qualified names and
      alias titles, teaching refusals, dry-run lines, docs, and help. The commit carries
      `!` because the default name changes."
  - id: print_acceptance
    title: "Acceptance: real renders on a scratch vault, visual review, and hand-off"
    size: small
    depends_on:
      - track_editions
    description:
      "print_acceptance: render album, track (parent, leaf, other field), and record
      editions, flat and nested and described, on a scratch copy of the vault. Review
      every page image, the bookmarks, and the budgets. Run the live-vault dry runs,
      attach the page images as artifacts, apply the accepted memory decision, and hand
      off."
proposed_by: bbugyi200.apollo.hu
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-05 18:29:32
status: wip
---

- **PROMPT:**
  [prompts/202612/printed_outlines.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/printed_outlines.md)

# Printed outlines: album, track, and record PDFs that read like the album

## Goal

Bryan asked that the PDFs `bob ref create` makes use the sub-section support from
`bob-cli-uj` (album subtracks) and the field and choice descriptions from `bob-cli-uk`
(described album choices). He asked Claude to lead the design and make it intuitive,
reliable, and beautiful.

Both epics touched album editions: uj.6 (`0cf840d2`) nests edition groups, and uk.5
(`57511400`) prints an italic lede under described group headings. A real render on a
scratch copy of the vault, with the uk Appendix copy applied, shows that this is not
enough. Today's output:

1. **Nested album editions break their own typography.** `note.lua` restyles only
   level-1 groups and level-2 records, and `\BobAlbumMode` only redefines `\section` and
   `\subsection`. So:
   - a nested section heading such as 📜 Prompt language (macros) prints in the record
     style (12.5 pt, no rule), and after a compact row it would even print run-in;
   - its records print as muted 10.5 pt `\subsubsection`s, with no hairlines and no
     row/full switching (scratch album edition, page 5).
2. **Contents flattens depth.** Subsections print flush with chapters.
3. **The kickers mislead.** "Section N of M" counts groups across every depth (14 for
   the blog), and the count is direct only. 🧱 What is SASE? holds 48 zettels but reads
   "Section 2 of 14 · 6 zettels", and a parent with every record in subsections would
   read "0 zettels". With `-S`, the numbering also skips the filtered groups.
4. **`-S what` keeps only the 6 direct records** and drops every subsection. The
   filtered masthead says "Showing 6 of 69 Sections": these are record counts, but they
   wear the group noun.
5. **Most descriptions never reach paper.** Group ledes print as plain body italics.
   Field rules and every non-group choice description (the zettel status ladder, eat's
   Liked and Not liked, movie verdicts) are not printed anywhere. Paper has no tooltip.
6. **Track pages print as generic notes** (`track_what.pdf`, `track_memory.pdf`). They
   get a NOTE kicker, a flat "In this note" bar, and a synthetic "Content" H1. They also
   print the Obsidian walk line and the `[!track]` callout, with its "Generated by
   `bob albums sync` — edit the zettels, not this page." instruction. Sections and
   records print as the same H1, and `↗ Zettel` / `↓ Section` links point into the
   vault.
7. **Record editions refuse on every album**: `album edition lost 1 records (rec-…)`.
   `render_record_edition_content` never prints the record's anchor, but
   `record_anchor_ids` expects it. This has been broken since `4a36fbfe`. The CLI tests
   only dry-run with a missing pandoc, so nothing caught it. Reproduced on
   `sase_blog_zettel`, `eat`, and `movies` records.
8. **Record editions hide the group field** (cards do), so a record's section is not
   printed anywhere on its own PDF.

After this epic, `bob ref create sase_blog_zettel` prints a book whose chapters nest the
way the outline does. `bob ref create sase_blog_zettel/tracks/section/what` prints that
chapter as its own reference. `bob ref create sase_blog_zettel/memory` prints the zettel
again, headed `RECORD · SASE BLOG ZETTEL · 🧱 WHAT IS SASE? › 🧠 MEMORY`.

## Governing decisions

- `decisions:album-subtracks-nest-by-choice-parent`. The outline is one structure for
  tracks, walks, indexes, and **PDF editions**. Parents render full chapters assembled
  from source records: own records first, then each subtrack one level deeper. Track
  editions follow exactly that anatomy.
- `decisions:album-tracks-are-stored-projections`. `bob albums sync` stays the only
  writer of track pages.
  - A track edition **reads source records**, never the stored page bytes. A stale page
    therefore cannot leak into print, and printing never waits on a sync.
  - `-M` keeps printing the stored page as written, so the decision's "a clean document
    in Source mode, GitHub, and PDF" stays true.
  - Nothing here writes a track.
- `decisions:album-choices-carry-descriptions`. Descriptions are plain-text metadata.
  They never change order, membership, or density. Absent descriptions print nothing: no
  filler, and no nag on paper.
- `decisions:bob-cli-releases-ride-a-daily-train`.
  - No `Cargo.toml` version or `CHANGELOG.md` edits.
  - The `track_editions` commit changes the documented default name of track references,
    so it carries `!`. Every other change is additive or a fix.
- `decisions:reference-ids-follow-file-stems`. A track reference's id follows its new
  album-qualified stem. Nothing else about ids changes.
- `decisions:references-are-ingested-at-birth`,
  `decisions:reference-sources-are-preserved-write-once`, and
  `decisions:code-copy-reads-render-time-catalog`. Filing, the preserved `source.md`,
  and the render-time code catalog work unchanged for every edition kind, including
  Track.
- `decisions:decision-rules-are-read-at-planning-time`. No record governs how references
  print albums. The `decision_record` memory decision offers one.

## Design principles (Claude leads design)

1. **The outline is the book.** Depth reads the same way on every surface: heading form,
   Contents indent, bookmark nesting, and kicker breadcrumbs. A heading's _form_ (kicker
   or not, rule or not) says "section" or "record" at every depth; its level alone never
   does. A record looks identical wherever it sits.
2. **Name, then meaning, on paper.** This is uk's principle carried to print. The label
   is the headword, and the description sits one step quieter beneath it: smaller,
   muted, italic, never bold.
   - Paper has no hover, so the **Key** is the print-native tooltip. It defines each
     described chip once, up front, the way an atlas legend does.
   - The rule that organized the book (the group field's description) sits above its
     table of contents.
3. **Print from sources, never from projections.** Album, record, and track editions are
   all assembled from the album declaration and its records. A track edition takes its
   members, order, and chapter tree from the same pure planner `bob albums sync` uses.
   The PDF and the page therefore agree by construction.
4. **Quiet when absent.** A flat, undescribed album prints today's projected Markdown
   byte for byte. Nothing new appears until a description or a parent exists. The bug
   fixes are the only changes.
5. **Fail closed, teach the fix.** Every refusal names the cause and the next command.

## The design

### Projected-Markdown contract (shared by album, track, and record editions)

Heading levels stay uj.6's:

- a group at depth `d` is level `1 + d`;
- a record under a group of depth `d` is level `2 + d`;
- an ungrouped record is level 2.

The clamps:

- Groups clamp at level 4 and records at level 5 (`\subparagraph`), so every heading
  stays a real heading with a bookmark.
- Outlines deeper than the clamp share the deepest style, and the outline cap of 16
  stays bob's.

New projected constructs, all degrading to plain text outside LaTeX (so `-L` narration
reads them as sentences):

| Construct                   | Markdown                                                                         | Emitted when                                            |
| --------------------------- | -------------------------------------------------------------------------------- | ------------------------------------------------------- |
| Group lede                  | `[<inert description>]{.bob-lede}` paragraph right after the group heading       | the group's choice is described (replaces uk.5's `*…*`) |
| Contents rule               | `[<inert rule>]{.bob-contents-rule}` first block inside `.bob-contents`          | the edition's grouping field is described               |
| Contents abstract           | `[<inert description>]{.bob-contents-lede}` paragraph after the group's link     | per `contents_abstracts`, for described groups          |
| Key                         | `::: {.bob-key}` holding one `::: {.bob-key-field label="…" rule="…"}` per field | at least one Key entry exists (see Key)                 |
| Key row                     | a paragraph: the chip, then the description                                      | inside a key field                                      |
| Chip crumb                  | `[ancestor › ancestor › ]{.bob-crumb}` inside the chip span, before the label    | the chip's choice is nested                             |
| Record anchor (record kind) | `[]{#rec-…}` paragraph before the record's first field                           | always, in record editions                              |

`.bob-lede` replaces uk.5's `*description*`. Update its test
(`described_edition_groups_render_italic_ledes`) to the new form. Nothing in the vault
is described yet (the uk backfill is still in flight), so no printed reference changes
retroactively.

### Typography (`note.tex` + `note.lua`)

`note.lua` stops matching `blk.level == 1` and `blk.level == 2`. It classifies every
`.bob-group` header (carrying a `depth="d"` attribute) and every `.bob-record` header by
class, at any level.

- Before each one it emits a style switch for that LaTeX level:
  - `\BobGroupStyle{<level>}{<depth>}`;
  - `\BobRecordStyle{<level>}{full|row}`.
- The switch calls `\titleformat` for the level, so `\subsection` can be a section
  opener on one page and a record card on the next.
- The hairline and record-style pass runs at every depth. Each group opener, at any
  depth, resets "seen record".

| Element                               | Spec                                                                                                                                    |
| ------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| Group opener, depth 0 (chapter)       | today's: accent kicker (`\BobGroupKicker…`), sans bold 16/19 pt `BobInk`, 1 pt `BobRule` full-width rule, `\needspace{12\baselineskip}` |
| Group opener, depth 1 (section)       | accent kicker, sans bold 14/17 pt `BobInk`, 0.5 pt `BobHairline` full-width rule, 10 pt above, `\needspace{10\baselineskip}`            |
| Group opener, depth ≥ 2 (subsection)  | accent kicker, sans bold 13/16 pt `BobInk`, no rule, 8 pt above, `\needspace{9\baselineskip}`                                           |
| Group lede                            | serif italic 11/15 pt `BobMuted`, 1 pt above and 4 pt below, `\nopagebreak` from its heading                                            |
| Record heading                        | today's at **every** depth: full = sans bold 12.5/15 pt block; row = sans bold 9.5/11.5 pt run-in                                       |
| Hairline                              | `\BobAlbumHairline` between consecutive records of the same group, at any depth                                                         |
| Bookmarks                             | album, record, and track modes set `\hypersetup{bookmarksdepth=5}`, so every group and record has a bookmark nested by depth            |
| Contents group entry, depth `d`       | sans bold 8.5/11 pt `BobInk`, hanging at `d × 1.2em`, page number right                                                                 |
| Contents record entry under depth `d` | sans 8.5/11 pt, hanging at `(d + 1) × 1.2em` (a track edition's own records hang at 0)                                                  |
| Contents abstract                     | sans italic 7.5/10 pt `BobMuted`, at the group title's text indent, 1 pt below                                                          |
| Contents rule                         | serif italic 9/12 pt `BobMuted`, full width, under the CONTENTS kicker and above the columns                                            |
| Key kicker                            | `KEY`, exactly the CONTENTS kicker's style                                                                                              |
| Key field line                        | field label in `\BobLabel` caps (`BobMuted`), then the field rule in sans italic 8/11 pt `BobMuted` on the same line                    |
| Key row                               | the card chip, 0.6 em, then the description in sans 8.5/11 pt `BobInk`; wrapped lines hang past the chip                                |
| Chip crumb                            | inside the same chip and size; ancestors in a new `BobFaint` (`#8C959F`) joined by `›`, then the leaf label in today's chip ink         |

Mock (the blog album edition, described, `contents_abstracts = abstracts`):

```text
CONTENTS
Pick the section whose argument the zettel makes, not every topic it mentions.
🪝 Intro                                      2 │ 🧱 What is SASE? (cont.)
   Why SASE exists: the software factory, …     │      📜 Prompt language (macros)      5
   Inspired by the SASE Paper                 2 │         Prompts as a language: macros, …
   …                                            │         Agent Control Flow             5
KEY
STATUS  Climb Seed → Draft → Ready → Placed as it earns it; Later and Cut are parking.
[🌱 Seed]  A title and a real one-sentence claim; no prose yet.

SECTION 2 OF 6 · 48 ZETTELS
🧱 What is SASE?                                                  ← 16 pt
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ ← 1 pt rule
SASE as a whole: a meta-harness of many abstractions, and the bets behind its shape.
Breadth and Depth                                                 ← record, 12.5 pt
[🌱 Seed] · Added Dec 3, 2026 · ↗
…
🧱 WHAT IS SASE? › 1 OF 8 · 6 ZETTELS
📜 Prompt language (macros)                                       ← 14 pt
───────────────────────────────────────────────────────────────── ← 0.5 pt hairline
Prompts as a language: macros, alternations, waits, and deterministic control flow.
Agent Control Flow                                                ← same record style
```

### Kickers (group openers)

- **Flat editions** (no printed group has a child) keep today's bytes:
  `Section i of n · k <plural>`.
- **Outlined editions.**
  - A top-level group reads `Section i of n · k <plural>`.
  - A nested group reads `<ancestor labels joined by " › "> › i of n · k <plural>`, for
    example `🧱 What is SASE? › 3 of 8 · 6 zettels`.
  - `i of n` counts **printed siblings** only, so filtering never leaves a gap.
  - `k` counts the printed records in the group's **whole subtree**: inclusive, like
    track counts, so a parent never reads "0".
- The needs group stays last among top-level groups and keeps its label.
- `note.lua` uppercases kickers, as today.

### Chip and line breadcrumbs

- **Nested-choice chips.** A chip for a nested choice (any outlined Choices field shown
  as chips on a card, in a record masthead, or in the Key) carries its ancestors as a
  `.bob-crumb` prefix, mirroring the Obsidian Record Card chip. Flat choices keep
  today's bytes.
- **Empty groups.** The "No zettels yet (n): …" contents line names nested empty groups
  with their parent: `🧱 What is SASE? › 🛠️ Tools`.
- **Record kicker.** It becomes `RECORD · <ALBUM> · <group value breadcrumb>` when the
  album has a group field and the record has a value in it, for example
  `RECORD · SASE BLOG ZETTEL · 🧱 WHAT IS SASE? › 🧠 MEMORY`. Without one, it stays
  `RECORD · <ALBUM>`.

### `-S` selects subtrees (album and parent-track editions)

- `-S <name>` matches a group at **any** depth: by label or value, case-insensitive,
  ignoring a leading emoji (today's normalizer). It keeps that group's whole subtree.
- Every ancestor of a kept group prints as a context opener (kicker, heading, and lede)
  without its own records, unless it was itself selected. `needs` still selects the
  needs group, and repeats union.
- An unknown name still exits 2. `available groups:` now lists labels in outline
  pre-order (not alphabetically), deduplicated.
- The filtered masthead reads `Showing <shown> of <total> <record plural>`, for example
  `Showing 48 of 69 zettels`. This fixes today's group-noun mislabel.
- A record or leaf-track edition with `-S` refuses (exit 2): "a record edition has no
  groups" (today's) or "a leaf track has no sections; -S selects a parent track's
  subtracks".

### The Key (album, record, and track editions)

The Key appears after Contents (and the empty-groups line), or directly after the
masthead when there is no Contents, and before the first record or group.

- **Entries.** One entry per Choices field, in schema order, that meets both conditions:
  1. it is displayed as chips on at least one printed card, or it is the record
     edition's group field (see below);
  2. it has a field rule, **or** at least one of its values printed on the edition's
     cards is described.
- **Excluded fields.** The album edition's group field, and the track edition's track
  field: their meanings already print as ledes and as the dek.
- **Record editions** include the group field's value, since it has no heading lede
  there. The kicker gives the place, and the Key gives the meaning.
- **Rows.** Only **described values that appear on printed cards**, in outline
  pre-order, each as its card chip (crumbs included) plus its description. Undescribed
  values get no row and no filler. Values that no card shows never appear, so the Key
  defines exactly what a reader will meet.
- **No entries, no Key.** Undescribed editions stay byte-identical.

### Track editions

`bob ref create <album>/tracks/<field>/<ancestors…>/<key>` targets a page (route,
wikilink, alias, or path, resolved as today). When its frontmatter has
`type: "[[track]]"`, it sits under an album's `tracks/`, and it names a resolvable
album, it classifies as a new `NoteKind::Track` and renders as `EditionKind::Track`.

```text
TRACK · SASE BLOG ZETTEL · SECTION
🧱 What is SASE?                                                ← display title (label)
SASE as a whole: a meta-harness of many abstractions, and the bets behind its shape.  ← dek
48 zettels · 6 here, 42 in subtracks · 🌱 48 seed                 ← stored tally head
Snapshot of SASE Blog Zettel · Section · 🧱 What is SASE? · sase_blog_zettel/tracks/section/what · Dec 5, 2026
─────────────────────────────────────────────────────────────────
CONTENTS · rule · own records, then 8 sections with abstracts
KEY · Status
Breadth and Depth …          ← own records first, no heading (as on the page)
SECTION 1 OF 8 · 6 ZETTELS
📜 Prompt language (macros)   ← each subtrack is a depth-0 section of this chapter
Prompts as a language: …
```

- **Identity.** `(album, track_field, track_value)` comes from the frontmatter and is
  validated against the album declaration:
  - the field is in `effective_track_fields`;
  - its outline is not held;
  - the value is declared and path-safe;
  - the page sits at its canonical `track_path`.
- **Refusals** (exit 1, nothing written):
  - An invalid album refuses exactly as an album edition does.
  - Any other failed check refuses with `track edition unavailable: <reason>; run \`bob
    albums check\` (or pass -M to print the stored page as written)`.
  - The reasons are `field <f> has no tracks`, `<f>'s outline is held`,
    `<value> is not a choice of <f>`, and
    `<path> is not the canonical page for <value>`.
- **Members and order.** They come from `project_track_membership`, with the **same walk
  order** `bob albums sync` derives in `tracks_sync.rs`. Factor that derivation into one
  shared helper; never copy it.
  - The chapter tree is the outline's children (`chapter_children`). Each section holds
    that child's direct members, recursively.
  - Empty subtrees are omitted from the body and listed on the "No … yet" contents line,
    as in album editions.
  - A leaf track is flat, in walk order.
- **Cards.** Album edition cards, with the **track field hidden**, because the masthead
  says it. The album's group field shows as chips (with crumbs) whenever it differs from
  the track field, since no heading carries it there. Each card keeps its `↗` to the
  record's Obsidian URI.
- **Masthead.**
  - Kicker: `TRACK · <ALBUM TITLE> · <FIELD LABEL>`, plus
    ` · <ancestor labels joined by " › ">` for subtracks.
  - Display title: the choice label.
  - Dek: the choice description from the declaration (none when undescribed).
  - Meta: `track_tally_head`, the exact words of the stored callout head. Make it
    `pub(crate)` and never re-derive it. With `-S`, add `Showing N of M <plural>`.
  - Snapshot line: `Snapshot of <alias> · <route> · <date>`.
  - Footer: `<label> · <date>`.
- **Contents and Key.** Contents appears at 6 or more printed records. Own records come
  first, then the sections. The rule line is the track field's description, printed only
  when the edition has sections. The Key works as specified above.
- **Name, title, parent, provenance.**
  - Default name: `<album>_<field>_<key>_<YYMMDD>`, for example
    `sase_blog_zettel_section_what_261205`. Bare choice stems such as `seed` or `liked`
    collide across albums. `-N` overrides.
  - Identity title: `<alias> · <YYYY-MM-DD>`, where the alias is the page's own alias
    (`SASE Blog Zettel · Section · 🧱 What is SASE?`), computed by the helper sync uses.
    `-T` overrides.
  - Parent: today's album parent chain (`cf6dd4f3`).
  - `source_note`: the track route. `source_note_sha256`: the composite edition digest
    over the album and its member sources.
  - Marker `summary`: the choice description.
  - The vault holds no earlier track snapshots, so no reference is renamed.
- **Dry run.**
  - `source: <route> (track · sha256 <8> · N records)`.
  - `track: <tally head> · <k> sections · <full> full · <rows> rows · <bare> bare`, with
    zero segments omitted.
  - `writes: none`.
- **Unchanged.** The coverage check, `-C`, `-L`, `-f overwrite`, `-o`, and intake behave
  exactly as for album editions. `-M` prints the stored page as written.

### Record editions

- Print the record anchor `[]{#rec-…}` so the coverage check passes and in-PDF links to
  the record resolve.
- Add the breadcrumb kicker and the Key described above.
- Nothing else changes: the masthead meta stays the card chips, and fields and body
  print as today.

## Engine shape

- **One builder.** Generalize `album.rs::build_edition` over an `EditionScope` (`Album`,
  `Record { index }`, `Track { field, value }`) instead of forking it. Each scope
  supplies:
  - its member subset and order;
  - its structural (hidden-on-cards) field;
  - its group tree;
  - its masthead inputs.
- **Shared model.** `AlbumEditionGroup` already carries `description` (uk.5). It gains
  `depth`, an inclusive `count`, and `ancestors` (labels). `EditionGroup` (`view.rs`)
  carries the same, plus its printed sibling position. The view gains
  `key: Vec<KeyField>` and `contents_rule`.
- **Descriptions** come from the parsed declaration (`effective_description`), never
  from track pages and never from rendered text.
- **Stay pure.** Projection stays pure and deterministic. `render(tidy(x)) == render(x)`
  and the flat goldens stay pinned.

## Budgets

| Measure                                                          | Budget                                                                 |
| ---------------------------------------------------------------- | ---------------------------------------------------------------------- |
| `bob ref create sase_blog_zettel -d` (scratch copy, ~0.85 s now) | within 10% of the pre-epic number recorded by `nested_print`           |
| `bob ref create sase_blog_zettel/tracks/section/what -d`         | at or below the album dry run plus 10% (today's generic route: ~1.9 s) |
| Blog album edition page count after the backfill copy            | report it; Contents abstracts may add at most one page                 |
| Flat, undescribed fixtures' projected Markdown                   | byte-identical (pinned goldens)                                        |

## Phases

Every phase reads this whole plan first.

- **bob-cli only.** Finish with `just check`.
  - Apollo's `/usr/bin/pandoc` 3.1.3 fails the pandoc-gated tests (`bob-cli-ul`). Report
    those failures as known, not new.
  - For real renders, point `PATH` and `BOB_PANDOC_COMMAND` at a pandoc ≥ 3.1.11. A
    static release unpacked into a scratch directory works, and one was at
    `/tmp/bob-cli-tz10-pandoc/bin` when this plan was written. Otherwise run the render
    on athena (read the `tailnet.md` reference memory with `/sase_memory_read` first).
- **Read before editing.** Read the `docs.md` reference memory before touching `docs/`,
  and `cli_rules.md` before changing CLI help, both with `/sase_memory_read`.
- **Commits.** Subjects follow the train rules. Only `track_editions` carries `!`.
- **The vault is read-only.**
  - Never run a non-dry `bob ref create` or `bob albums sync` against `~/bob`.
    Live-vault checks are `-d` dry runs.
  - Real renders use a **scratch vault**. Copy `~/bob` without `.git`, `lib/`, and
    `xlib/` (`rsync -a --exclude=.git --exclude=lib --exclude=xlib ~/bob/ $S/vault/`).
    Then `git init`, commit, clone a bare `$S/origin.git`, add it as `origin`, and set
    upstream (`bob albums sync` pre-syncs and needs a remote).
  - Export `BOB_DIR=$S/vault` and pass `-b $S/vault -o $S/out/<name>.pdf`, with
    `BOB_HIGHLIGHTS_KEEP_WORKDIR=1`. Use `BOB_NOW` to dodge a same-day "already
    captured" refusal.
  - Rasterize with `mutool draw -r 60 -o $S/png/<name>-%02d.png <pdf>` and check
    bookmarks with `mutool show <pdf> outline`.
  - When the live vault is still undescribed (the uk backfill, `bob-cli-uk.10`, may not
    have landed), apply the Appendix copy of `plan:202612/album_choice_descriptions.md`
    to the scratch album notes, then run `bob albums sync -b $S/vault`.

### Phase `record_anchor`

- **Fix.** In `serialize.rs` `render_record_edition_content`, open the record content
  with the record's anchor paragraph (`[]{#<rec id>}`). Make sure `note.lua` keeps the
  identifier, so pandoc emits `\hypertarget`. Leave `check_album_coverage` exactly as
  strict as it is.
- **Tests.**
  - A projection test: the record edition's projected Markdown carries `#rec-<stem>`.
  - A pandoc-gated render test (skip when pandoc is missing or too old, matching the
    existing gating): a record edition's PDF named destinations include the record id.
  - A CLI test in `tests/cli/highlights/album_create.rs` that runs a **real** record
    create when a capable pandoc is present (gated the same way).
- **Proof.** On a scratch vault, a real `bob ref create sase_blog_zettel/<record>` and a
  real `bob ref create eat/<record>` each produce a PDF.
- **Docs.** None: the documented behaviour finally holds.

### Phase `nested_print`

- **Before any change.**
  - Record the album dry-run timing on a scratch copy.
  - Add goldens that pin today's projected Markdown for the flat synthetic fixtures (if
    the existing `album-synthetic` goldens don't already cover flat grouped, flat
    ungrouped, `index_by` subgroups, needs, and row/bare densities, extend them).
- **Model.** Group depth, inclusive counts, printed-sibling positions, and ancestor
  labels go in `album.rs` / `album_projection.rs`. Fix `project_groups` so the index
  counts only printed groups.
- **Serialize.** The `depth` attribute on group headings, the kickers, the empty-group
  crumbs, the chip crumbs, the record kicker, and the clamps.
- **`note.lua` / `note.tex`.** The class-based classification, the style switches, the
  depth styles, the hairline and row/full pass at every depth, Contents indentation by
  depth (pass the nesting depth through `album_walk_contents_list`), `BobFaint`, crumbs,
  and `bookmarksdepth=5`.
- **`-S`.** Subtree selection with ancestor context, the outline-ordered
  `available groups:`, and the `Showing N of M <record plural>` fix.
- **Tests.**
  - The flat goldens are unchanged.
  - Nested goldens: a depth-3 outline whose YAML is not in convention order, and whose
    groups mix own records with children, an all-in-subsections parent, and a
    row-density record directly before a nested opener. Kicker text pins inclusive
    counts and sibling positions.
  - `-S` on a parent, on a leaf child (ancestor context), on two groups, and an unknown
    name.
  - Chip crumbs on a nested non-group field; the record kicker.
  - Pandoc-gated TeX tests: a nested group opener never emits `[runin]`; level-3 records
    get `\BobRecordStyle`.
- **Proof.**
  - Scratch renders of the nested blog edition and an `-S what` edition. Look at the
    pages: openers per depth, uniform records, hairlines, and an indented Contents.
  - `mutool show … outline` nests chapter › section › record.
  - The live `bob ref create sase_blog_zettel -d` and `-S what -d` succeed.
- **Docs.** In `docs/highlights-create.md` § Album editions: nesting, kickers, Contents
  depth, bookmarks, `-S` subtree semantics, chip crumbs, and the record kicker.

### Phase `described_print`

- **Implementation.**
  - `.bob-lede` (replacing `*…*`) with its TeX style.
  - `.bob-contents-rule` and `.bob-contents-lede`; obey `contents_abstracts`.
  - The Key model (`KeyField`), its selection rules for album and record editions, its
    serialization, and `note.lua` handlers with fixed TeX wrappers only. Keep the house
    rule: user text stays AST and is never stringified into a TeX argument.
- **Tests.**
  - Undescribed editions are byte-identical (flat and nested goldens from
    `nested_print`).
  - A described flat album: ledes, rule, abstracts, and a Key with only used, described
    values.
  - A described nested album: abstracts at depth.
  - A record edition: the Key includes the group value.
  - A field with a rule but no described used values still gets its entry.
  - The group field is excluded from album Keys.
  - Hostile text (`*`, `[[`, `#tag`, `|`, `<b>`, `\`, `%`, `$`, `{`) stays inert in
    Markdown and TeX.
- **Proof.** Scratch renders of the described blog album, `eat` (status chips), and a
  record. Look at the lede, the Contents abstracts, and the Key.
- **Docs.** In `docs/highlights-create.md`: ledes, the Contents rule and abstracts, and
  the Key, with its selection rules stated exactly.

### Phase `track_editions`

- **Classification and routing.** In `classify.rs`, add `NoteKind::Track` (no regression
  for `default_parent` track tests). Route it through `plan.rs` and
  `album_projection.rs` into `EditionScope::Track`. Add `EditionKind::Track` and
  `bob-kind: track` (`note.lua` treats it like album).
- **Shared helpers.** Expose `track_tally_head`, `chapter_children`, the alias builder,
  and the shared walk-order helper from `albums/` as `pub(crate)`. Refactor
  `tracks_sync.rs` to call the shared walk-order helper, and keep its goldens unchanged.
- **Naming and validation.** In `create.rs` / `plan.rs`: the default name, the identity
  title, the dry-run lines, and the refusals.
- **Help.** In `bob ref create --help`, the "Vault notes:" paragraph:
  - say that album tracks print as track editions;
  - give their default name;
  - say that `-M` prints the stored page;
  - add `bob ref create sase_blog_zettel/tracks/section/what` to the examples.
- **Tests.**
  - Classification: canonical, nested, orphan path, held outline, untracked field, and
    unknown value.
  - The member order equals the stored page's order (build both from one fixture and
    compare record sequences).
  - Parent chapter anatomy; leaf flat; a status track whose cards show section chips
    with crumbs.
  - The name, the title, the dry-run lines, `-S` on a parent, and `-S` refused on a
    leaf.
  - The coverage check runs for track editions.
  - A CLI dry-run test.
- **Proof.**
  - Scratch renders of `section/what`, `section/what/memory`, and `status/seed`.
  - A live `bob ref create sase_blog_zettel/tracks/section/what -d`, timed against the
    budget.
- **Docs.**
  - Add `docs/highlights-create.md` § Track editions.
  - Add one sentence in `docs/records.md` § Album tracks pointing to it.
  - Run `just docs-gen` and `just docs-check`.
- **Commit.** `feat(ref)!: print album tracks as track editions` (the default name
  changed).

### Phase `print_acceptance`

1. **Scratch vault.** Build it as described, on master with every phase landed. Apply
   descriptions if the live vault still lacks them, and sync.
2. **Render matrix.** Run real creates and keep the workdirs:
   - the blog album, plain, plus `-S what` and `-S memory`;
   - `eat` and `movies` albums (flat; described chips);
   - tracks `section/what`, `section/what/memory`, and `status/seed`;
   - one record each from the blog, `eat`, and `movies`;
   - one album whose scratch schema is **undescribed** (rebuild it from the live note),
     to diff its projected Markdown against a pre-epic build's (byte-identical).
3. **Look at every page image.** Check heading forms per depth, uniform records,
   hairlines, the Contents indent and abstracts, the Key, ledes, crumbs, kickers, and
   bookmarks (`mutool show … outline`). Fix any defect inside this phase, or record it
   as a `PROPOSED FOLLOW-UP:` note on this phase bead.
4. **Budgets.** Measure the Budgets table and record the numbers in the closing note.
5. **Live vault.** Run read-only dry runs of the blog album, `-S what`, the `what`
   track, and one record.
6. **Artifacts.** Attach before/after page images (the nested chapter opener, Contents,
   the Key, the track masthead, and the record masthead) with `/sase_artifact`.
7. **Memory.** Apply only the accepted memory decision through `/sase_memory_write`,
   then regenerate (`just docs-gen`, `just docs-check`). When the decision is off, do
   nothing.
8. **Hand-off.** Give Bryan:
   - the artifacts and the budget numbers;
   - the commands to print his blog now: `bob ref create sase_blog_zettel` and
     `bob ref create sase_blog_zettel/tracks/section/what`;
   - a note that his live PDFs gain ledes, abstracts, and Key rows once the uk backfill
     has landed and the vault is re-synced.

## Memory

> [!decision] decision_record Add `decisions:editions-print-from-sources` (via
> `/sase_memory_write`, in `print_acceptance`).
>
> - **Applies to:** bob-cli `bob ref create` vault-note editions (album, record, track).
> - **Claim:**
>   - Album, record, and track editions are assembled from the album declaration and its
>     source records, never from stored projections (the `[!records]` index or track
>     pages). A track edition uses the same pure planner as `bob albums sync`, so page
>     and PDF agree.
>   - The choice outline is the edition's structure at every depth: heading form,
>     Contents indent, bookmarks, and kickers.
>   - Descriptions print as group ledes, Contents abstracts, the grouping rule above
>     Contents, the track dek, and a Key that defines each described chip on the printed
>     cards.
>   - Undescribed flat editions keep their bytes.
> - **Rejected:**
>   - printing the stored track page (stale between syncs, Obsidian chrome, flat heading
>     levels);
>   - per-card definitions (noise on every card);
>   - leaving non-group descriptions off paper (no tooltips in print);
>   - level-based heading styles (depth 1 is both a section and a record).
> - **Costs:** a track edition reads every member; the Key adds a front-matter block;
>   track references take album-qualified names.
> - **Reopens when:** stored pages gain print-only fidelity the edition lacks, or the
>   Key proves to be noise.
> - **Evidence:** this plan, the scratch-render findings in its Goal, and the landing
>   commits.

## Non-goals

- Printing tracks of list fields as outlines (list fields cannot nest), or grouping a
  leaf track edition by the album's group field. A track edition mirrors its page.
- Any write to track pages, album schemas, or the live vault.
- The pre-existing `uncovered glyphs: U+FE0F` warning and the pandoc 3.1.3 test failures
  (`bob-cli-ul`).
- Description search, long-form definitions, or printing undescribed values with filler
  text.
- Changing `bob-cli-uj`, `bob-cli-uk`, or their beads.
