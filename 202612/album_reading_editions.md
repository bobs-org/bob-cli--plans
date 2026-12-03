---
tier: epic
title:
  "Album editions: `bob ref create` compiles every record into one beautiful reading PDF"
goal: "`bob ref create <album>` files one dated reference edition whose PDF prints every
  record of the album (masthead, contents, grouped record cards with all fields and
  authored bodies) in the album's own index order. The create fails closed instead of
  shipping a short or clipped PDF. Along the way, every note snapshot stops silently
  clipping tall callouts and embeds.

  "
decisions:
  eat_order:
    ask:
      Should the final phase group eat by cuisine (`index_group_by` = `category`) so it
      reads as a dining guide?
    choices:
      category:
        eat's index and edition both group by cuisine; one property change made through
        bob
      status: eat keeps grouping by To try / Liked in both its index and its edition
    default: category
    why: Research §9.1 recommends it; one data key fixes both views with no code fork
    answer: category
  decision_record:
    ask: Record the album-edition architecture as a new decisions strand?
    memory:
      - decisions:album-editions-compile-every-record
    default: false
    answer: false
phases:
  - id: snapshot_fixes
    title: "Snapshot engine: breakable boxes, escapes, clip tripwire, clean footer"
    size: medium
    depends_on: []
    description:
      "snapshot_fixes: make BobCallout and BobEmbed break across pages (framed), honor
      CommonMark backslash escapes, make a clipped page box a render error, print
      bob-bank fences as live queries, and remove PUA hyphens from footer text."
  - id: album_model
    title: "Album edition model: membership, grouping, typed fields, chrome removal"
    size: medium
    depends_on: []
    description:
      "album_model: an engine-neutral AlbumEdition built from one read of the album and
      each member. It reuses the albums and records code for registry, folder, grouping
      and fields. It also covers featured prose, card density, the intro and body
      extents, and the composite digest, and it fails closed."
  - id: album_print
    title: "Print profile: album edition typography in note.lua and note.tex"
    size: medium
    depends_on:
      - snapshot_fixes
    description:
      "album_print: render the album projected-Markdown contract in note.lua and
      note.tex: masthead, two-column contents with page numbers, group openers, full
      cards, compact and bare rows, featured prose, micro-kickers, and bookmarks. Proven
      by a hand-authored contract fixture."
  - id: album_projection
    title: "Album edition projection: classify, build the view, serialize the contract"
    size: medium
    depends_on:
      - album_model
      - album_print
    description:
      "album_projection: add NoteKind::Album and NoteKind::Record, build the
      SnapshotView from AlbumEdition, project record bodies with record identity and
      same-album jumps, serialize exactly the contract, and record goldens for album and
      record editions."
  - id: album_create
    title: "Create integration: coverage check, dry run, -S groups, summary, docs, gate"
    size: medium
    depends_on:
      - album_projection
    description:
      "album_create: wire album editions through create and overwrite. Adds a
      post-render coverage check, dry-run album lines, -S group selection, -C legacy
      Source restore, summary stamping, help, docs, and a corpus gate that renders every
      album."
  - id: zettel_edition
    title:
      "Acceptance: render every live album and regenerate the SASE Blog Zettel edition"
    size: small
    depends_on:
      - album_create
    description:
      "zettel_edition: make sure this host runs the shipped bob. Gate and eyeball every
      live album in scratch, apply eat_order, then regenerate the sase_blog_zettel
      edition through the normal lifecycle and report the Mac checklist."
proposed_by: bbugyi200.athena.1ji
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-03 10:56:50
status: wip
---

- **PROMPT:**
  [prompts/202612/album_reading_editions.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/album_reading_editions.md)

# Album editions: every record, beautifully, in one reading PDF

## Goal

Bryan's task `bob#^fix-ref-album-notes` asks that every record render beautifully in the
PDF from `bob ref create`, and that the SASE Blog Zettel reference be regenerated.

Today an album has two problems:

- It classifies as an ordinary note. Its PDF is a print of the stored `[!records]` index
  inside an unbreakable box, so most titles are clipped, and it contains no record
  content at all.
- The clip is reported only as a width warning.

After this epic:

```sh
bob ref create sase_blog_zettel -d          # preview: album line, omissions, earlier editions
bob ref create sase_blog_zettel             # dated album edition sase_blog_zettel_YYMMDD
bob ref create sase_blog_zettel -S Memory   # only the named groups
bob ref create eat -C                       # also print legacy "## Source" sections
bob ref create sase_blog_zettel -M          # literal print of the album note (escape hatch)
bob ref create sase_blog_zettel/memory      # one-record edition
```

There are no new flags, no new commands, no new ref type, and no per-record references.

- **One reading object.** One album makes one dated `ref_type: notes` edition with one
  reading task, filed at birth like every other vault-note snapshot.
- **Index order.** The edition reads in the same order and with the same labels as the
  album's own index.
- **Every record exactly once.** Each record prints once as a card or row. Each one has
  a Contents entry and a PDF bookmark.

This plan implements the consolidated research
`research:202612/album_reading_editions/album_reading_editions__final.md`. Bryan agreed
with every requirement in it. Its two working spikes (`__cld`, `__gem`) showed that the
existing Pandoc + XeLaTeX note profile renders every live album, including the
107-record `eat`, in under 8 s with zero Type 3 fonts.

## Governing decisions

- `decisions:references-are-ingested-at-birth`: an album edition is filed by the
  creating host exactly like any vault-note snapshot. Nothing about intake changes.
- `decisions:reference-sources-are-preserved-write-once`: the projected Markdown stays
  the preserved source. Its YAML carries the member manifest, so no new store file is
  needed.
- `decisions:code-copy-reads-render-time-catalog`: code blocks inside records are
  cataloged at render time. Suppressed legacy `## Source` fences are not.
- `decisions:cabinets-absorb-catalogs-at-render-time`: the edition reads membership from
  the album registry and the folder. It never rewrites the stored `[!records]` bytes.
- `decisions:open-pdf-writes-are-coordinated`: overwriting an annotated edition still
  goes through the existing coordinated write path. Never copy bytes over `lib/` PDFs.
- `decisions:reference-ids-follow-file-stems` and
  `decisions:reference-renames-keep-identity`: the edition keeps the dated
  `<album-stem>_<YYMMDD>` stem and its normal identity lifecycle.
- `decisions:bob-cli-releases-ride-a-daily-train`: everything here is additive output,
  so no commit needs `!`. Never edit the `Cargo.toml` version or `CHANGELOG.md`. Making
  the clip tripwire an error is a bug fix, not a contract break.

## Design principles (Claude leads design)

1. **Intuitive.**
   - The edition reads like the album: same groups, same order, same labels and emoji.
   - Contents titles are links.
   - Same-album links jump inside the PDF and earn return pills.
   - Every record has a `↗` that opens it in Obsidian.
   - The dry run says exactly what will print and what is omitted, and how to restore
     it.
   - Every refusal names the record and the fix.
2. **Reliable.**
   - One read of every byte.
   - Membership comes from the folder, never from the possibly stale stored index.
   - It fails closed before installing anything.
   - A post-render coverage check compares PDF destinations with members.
   - A clipped page is an error.
   - The output is deterministic, so the source store dedupes.
3. **Beautiful.**
   - It uses the house note profile: Source Serif text, Inter UI, the existing palette.
     The design adds no colors.
   - The claim is the hero of a zettel card.
   - Catalog albums collapse to tight rows, so `eat` reads like a well-set directory.
   - Nothing is ever an unbreakable box.

## Edition anatomy and design language

```text
ALBUM · SASE BLOG                                     kicker: accent label font, parent crumb
📇 SASE Blog Zettel                                   display title 26 pt, album emoji
Topic-sized pieces of my SASE posts, one claim …      dek = album summary: (serif italic 13 pt)
38 zettels · 🌱 38 seed · Grouped by section           meta: [!records] tally + grouping field
Snapshot of SASE Blog Zettel · sase_blog_zettel · Dec 3, 2026
───────────────────────────────────────────────
<authored album intro, if any>
CONTENTS                                              2 balanced columns, page numbers right
🪝 Intro ....................... 2   🎨 Artifacts ................ 6
  SWEs Build the Software …     2     Artifact Links             6
No zettels yet (6): 🛠️ Tools · 💥 Fleet · ⚙️ Services · …   muted coverage line

SECTION 5 OF 12 · 2 ZETTELS                           group kicker (label font, accent)
🧠 Memory                                             group heading 16 pt sans bold, 1 pt rule
AGENTS.md Files are Not Enough                        record title 12.5 pt sans semibold
[🌱 Seed]  Added Nov 17, 2026 · ↗                     meta strip: chips, muted fields, ↗
CLAIM                                                 micro label
┃ AGENTS.md files are not enough. SASE adds …         featured prose: serif 11.5/15.5,
┃                                                     2 pt accent bar, breakable
NOTES                                                 micro-kicker (demoted ## Notes)
• Nov 22  I've implemented memory every wrong …       dated note lead as muted short date
─────────────── hairline (discardable at a page top)
787 Coffee  [☕ Coffee & treats]  Location Westfield · Visited Dec 23, 2025 · ↗   compact row
Some Title · ↗                                        bare row
```

**Card densities** are automatic and need no configuration:

- **Full card.** The record has a featured-prose value, or authored body text left after
  chrome removal. It shows a block title, the meta strip, featured fields, then the
  body.
- **Compact row.** No featured prose and no body, but at least one displayable field.
  The title runs in, followed by chips and fields on one line.
- **Bare row.** Only a title. It shows the title and `↗`.

**Featured prose rule.** A schema field is featured when all of these hold:

- its kind is `Text`;
- it is not a list and has no `suggest`;
- its longest value across the album's members is at least 80 characters.

Only zettel's `claim` qualifies among the live albums. A featured value that is empty or
only punctuation (`...`) renders as a quiet muted-italic stub, "Not written yet". It
never renders as an empty bar.

**Field display.** Fields display in schema order:

- **Choices**, scalar or list, become chips showing the choice label with its emoji.
- **The grouping field** is not repeated on cards.
- **Text and number** values show as muted `Label value`.
- **Links** show their display phrase. A link to a member of the same album becomes an
  internal jump.
- **URLs** show as `host ↗`, linked.
- **Dates**, including `created` (shown as `Added …`), print as `Mon D, YYYY`, never
  ISO. Inter turns digit-hyphen-digit into unmapped glyphs, and the long form reads
  better.
- **A missing required value** prints as a muted italic `<Label> missing`.
- **An invalid value** prints its raw text with a `⚠` accent chip.
- **Keys outside the schema** (legacy `lid`, `zorg_id`, `source_*`) and identity keys
  are hidden and counted in the dry run.

**Record bodies.** Each body goes through the existing Obsidian projection, with the
record as its source identity, so images, Mermaid, code, callouts, and embeds all work.
Chrome is removed:

- the Bob walk/nav line (`albums::walk::is_walk_or_nav_line`);
- frontmatter;
- and, by default, legacy `## Source` dumps. A dump is an H2 titled `Source` whose whole
  body is exactly one fence with an empty, `text`, or `plain` info string, plus blank
  lines.

`-C` restores those dumps. Every removal is counted.

Record headings at any level become micro-kickers. They stay out of the outline. Their
anchors are namespaced by record.

In albums with `dated_notes: true`, a first-level bullet starting `YYYY-MM-DD: ` leads
with a muted `Nov 22`, plus `, 2025` when the year differs from the snapshot year.

**Ordering.** The order is the `[!records]` index order, taken from the same code:

1. The grouping field: `index_group_by`, else the automatic field (`status`, else the
   first choices field).
2. Declared choice order.
3. `index_by` subgroups, only when a group has more than 12 members and at least 2
   distinct values. A missing subgroup value prints as `No <field label>`, never `—`.
4. `title_order`.
5. The trailing `⚠️ Needs …` group, last.

Group headings are omitted when the album has no grouping field, or exactly one occupied
group and no needs group. The meta tally already says it, and the outline stays flat.

**Contents.** Contents print when the edition shows at least 6 records. Group lines show
the emoji label and a page number. Record lines are indented and show a muted page
number. Below Contents comes one muted coverage line for empty declared groups:
`No <plural> yet (N): <labels joined by " · ">`. PDF bookmarks always run group →
record.

**Masthead.**

- The kicker is `ALBUM · <PARENT TITLE>`, uppercased in Rust.
- The display title is the album emoji plus the title. The dek is `summary:`.
- Meta is the index tally plus `Grouped by <field>`. When `-S` narrows the edition, a
  `Showing N of M <field plural>` line is added.
- The snapshot line keeps its current wording.
- There is no "In this note" H1 navigation line; Contents replaces it.

**Footer.** The left side reads `<display title> · Dec 3, 2026` (plus
`· closed tasks included` under `-C` for areas and projects). The right side reads
`n / N`. There is no running group header: LaTeX mark timing mislabels pages that open
mid-group.

**TeX rules for the implementers** (all verified traps from the spikes):

- No TikZ, `\href`, or raw user text inside moving `\section` arguments. Titles stay
  plain headings, and chips and links live in the meta strip.
- `framed` is used for every tall box. Never use a minipage.
- Use `\needspace` plus `\nopagebreak` to keep a kicker with its heading and first
  lines.
- Hairline separators use discardable vertical glue (`\leaders … \vskip`), so a page
  never starts with a rule.
- Use `No <field>` for a missing subgroup value, not `—`, which becomes `---` under
  `Ligatures=NoCommon`.
- Put a non-breaking space before every `↗`.
- Emoji stay AST `Str` nodes so the glyph fallback can wrap them.
- Never stringify user content into TeX. Page refs use generated safe labels, as the H1
  nav does today.

## Projected-Markdown contract (shared by `album_print` and `album_projection`)

The serializer is the only producer, and `note.lua` is the only consumer. Everything
stays semantic Markdown: fenced divs, spans, and attributes, never raw TeX. That keeps
the write-once source and `-L` narration clean.

**Metadata.** The existing keys keep their meaning: `title`, `bob-snapshot`,
`bob-kicker`, `bob-display-title`, `bob-dek`, `bob-meta`, `bob-stats` (`[]` for
editions), `bob-omitted`, `bob-snapshot-line`, `bob-footer`, `bob-glyph-table`, and
`bob-return-links`. Two keys are new:

```yaml
bob-kind: album # or: record. Absent for every other snapshot.
bob-edition: # provenance only; note.lua ignores it
  digest: <sha256 hex> # composite digest, see album_model
  members: 38
  sources: # path order, album first
    - route: sase_blog_zettel
      sha256: <hex>
    - route: sase_blog_zettel/a_gate_never_blocks_an_agent
      sha256: <hex>
```

**Body.** The body uses these blocks, in this order:

```markdown
<authored album intro blocks, if any: ordinary projected blocks, no synthetic "Content"
H1>

::: {.bob-contents}

- [🪝 Intro](#grp-intro)
  - [SWEs Build the Software Factory](#rec-swes-build-the-software-factory)
- [🧠 Memory](#grp-memory)
  - [AGENTS.md Files are Not Enough](#rec-memory) :::

::: {.bob-contents-empty} No zettels yet (6): 🛠️ Tools · 💥 Fleet · ⚙️ Services · 🔌
Plugins · 🔍 How I use SASE · 🎬 The Demos :::

# 🧠 Memory {#grp-memory .bob-group kicker="Section 5 of 12 · 2 zettels"}

[Westfield · 6]{.bob-subgroup}

## AGENTS.md Files are Not Enough {#rec-memory .bob-record}

::: {.bob-record-meta} [🌱 Seed]{.chip} Added Nov 17, 2026 ·
[↗](obsidian://open?vault=bob&file=sase_blog_zettel%2Fmemory) :::

::: {.bob-field label="Claim"} AGENTS.md files are not enough\. SASE adds structure to
agentic memory\. :::

::: {.bob-record-body} [Notes]{.bob-micro #rec-memory--notes}

- [Nov 22]{.muted} I've implemented memory every wrong way possible… :::

## 787 Coffee {#rec-787-coffee .bob-record .bob-row}

::: {.bob-record-meta} [☕ Coffee & treats]{.chip} Location Westfield · Visited Dec 23,
2025 · [↗](obsidian://…) :::
```

The block rules:

- **`.bob-contents`** holds exactly one bullet list. Every item is exactly one internal
  link, so `return_links.lua`'s `is_nav_list` exempts it from pills. Top-level items
  point at `#grp-*` with nested `#rec-*` items. When there are no group headings, the
  list is flat `#rec-*`. It is omitted below 6 records.
- **`.bob-contents-empty`** is optional, holds one paragraph, and only follows Contents.
- **`.bob-group`** headings are always H1. The bob-generated `kicker` attribute is
  parsed with `parse_inlines`.
- **`.bob-subgroup`** is a paragraph holding exactly one span.
- **`.bob-record`** headings are always H2. Add `.bob-row` for compact and bare rows.
  Every record has exactly one H2.
- **`.bob-record-meta`** directly follows every record H2. It ends with the `↗` source
  link.
- **`.bob-field`** blocks are optional and repeatable, in schema order. The stub variant
  is `::: {.bob-field .bob-field-missing label="Claim"}`.
- **`.bob-record-body`** is optional. Record headings inside it are paragraphs holding
  exactly one `.bob-micro` span, carrying the namespaced anchor.

**IDs.** `grp-` plus slug(choice value) and `rec-` plus slug(stem). slug lowercases,
keeps `[a-z0-9]`, maps every other run to `-`, and trims. Collisions get `-2`, `-3`, …
in edition order. Body anchors are `rec-<slug>--<heading-slug>`.

**Record edition (`bob-kind: record`).** The masthead differs:

- the kicker is `RECORD · <ALBUM TITLE>`;
- the display title is the record title;
- the first `bob-meta` item is the record's meta strip.

The body is the record's `.bob-field` blocks, then `.bob-record-body`. It has no
Contents, no group, and no record H2.

`note.lua` inserts hairlines between consecutive records and switches heading styles.
Markdown carries no separators.

---

## Phase `snapshot_fixes`: snapshot engine fixes for every note

This phase is the literal FIX in the task title. It repairs area, project, and ordinary
snapshots too.

1. **Breakable boxes.** Rebuild `BobCallout` and `BobEmbed` in
   `src/native/highlights_ref/note_snapshot/note.tex` on `framed.sty`'s `MakeFramed`
   (already in `RENDER_TEX_PACKAGES`) so they break across pages.
   - Keep the current look: the 2 pt `BobEmbedRule` left bar, the 0.6 em gap, embed
     indent, source label, and callout title.
   - Remove every nested `minipage`.
   - Add a reusable `BobRuledBegin`/`BobRuledEnd` (or equivalent) that the album
     featured-prose block can reuse later.
2. **Backslash escapes.** Add the CommonMark backslash-escape construct (`\` plus ASCII
   punctuation becomes a literal character) to the snapshot inline parser
   (`parse_inlines` / `match_construct` in `note_snapshot/obsidian.rs`).
   - `\<`, `` \` ``, `\*` and `\[` must round-trip exactly once through `serialize.rs`.
   - Code spans, URLs, and Obsidian's table-escaped wikilinks (`[[note\|alias]]`) must
     keep working.
3. **Clip tripwire.** In `note_snapshot/profile.rs` `collect_warnings`, any
   `Overfull \vbox (Xpt too high) has occurred while \output is active` with X > 2 pt
   becomes a render error. That message means content was clipped.
   - The create refuses with a message naming the clip, the page if known, and the `-M`
     escape hatch. Nothing is installed.
   - Other overfull lines keep today's warning behavior.
   - Before landing this, prove that legitimate tall content cannot trip it:
     - Add a 300×3000 px image test.
     - Cap printed image height below the text block (for example `0.85\textheight` with
       `keepaspectratio`), including the hairline frame and centering space.
     - Do the same for Mermaid images.
4. **`bob-bank` fences.** Add `bob-bank` to `QUERY_FENCE_NAMES` in `obsidian.rs`, so
   those fences print as live queries instead of raw YAML.
5. **Clean footer text layer.** `mutool draw -F text` shows the ISO footer date's
   hyphens as PUA glyphs.
   - Diagnose the cause. It is likely Inter contextual alternates (`calt`/`case`)
     between digits. Prefer a font-feature fix in the sans setup (for example
     `RawFeature=-calt`) so every Inter run extracts real hyphens.
   - Also decouple the footer from `\@title`. `note.lua` typesets the `bob-footer`
     metadata AST once into a savebox, wrapped in fixed raw delimiters and never
     stringified. `note.tex`'s left footer uses that box and falls back to `\@title`.
   - Set `bob-footer` to `<display title> · <Mon D, YYYY>` in `note_masthead`
     (`plan.rs`) and `compose_bob_masthead` (`transclusion.rs`). Keep
     ` · closed tasks included` under `-C`.
   - The identity title, PDF `title`, and ref-note title stay unchanged.

**Tests.**

- A callout and an embed each longer than two pages render completely: every line is
  present in the `pdftotext` layer, with no tripwire.
- `\<` in a title and in an `[!albums]`-style catalog row prints once.
- A synthetic clip produces the error. You can do this through a deliberately
  unbreakable raw block in a profile test.
- The tall image renders.
- A `bob-bank` fence renders as a live query.
- The footer text layer reads `Dec 3, 2026`, with real hyphens anywhere in sans text.
- Update the affected goldens with `BOB_UPDATE_GOLDENS=1`.
- `contract.projected.md` changes only if the footer key's content changes; edit it by
  hand.
- `just check` passes. Run the profile render tests on a host with pandoc and xelatex.
  They skip without them, so do not rely on a skip.

**Docs.** In `docs/highlights-create.md` (Vault note targets): callouts and embeds break
across pages, and a clipped page is a refusing error with `-M` as the escape hatch.

**Visual QA.**

- Render today's `sase_blog_zettel` with `-M` and one long area note into a scratch `-o`
  path outside the library. Run `-d` first and confirm the plan writes nothing to the
  vault.
- Rasterize with `pdftoppm -r 70 -png` and look at the pages. The callout rule must
  continue across the page break, and nothing may collide with the footer.

## Phase `album_model`: the album edition model (no rendering)

Add a new module, for example `src/native/highlights_ref/note_snapshot/album.rs` (split
into a directory if it grows). It turns one album, or one record of an album, into an
engine-neutral `AlbumEdition`. Every rule reuses existing albums and records code, so
the edition can never disagree with `bob albums` or the `[!records]` index. This phase
does not wire anything into `plan_snapshot`. Behavior of `bob ref create` is unchanged
after it lands.

**Inputs.** The per-projection `SourceStore`, the album or record identity, the bob dir,
the snapshot date, and `include_legacy_sources` (`-C`).

**Album resolution.**

- Resolve the album through `AlbumRegistry` (`albums/registry.rs`, `resolve_route` /
  `resolve_route_head`).
  - `AlbumInvalid` and `DiscoveryIncomplete` refuse. Show the first finding plus a hint:
    `bob albums list <stem>` for details, or `-M` to print the note as written.
  - An entry without a `usable_type` also refuses.
- Derive the declaration from the same bytes the `SourceStore` holds. If the registry's
  `AlbumEntry.contents` differs from the store bytes, re-read once, then refuse with
  "album changed while reading; rerun".
- Take the parent crumb from the entry's breadcrumb or parent title.
- Take the nouns from `albums::report::resolved_plural` / `resolved_singular`.

**Membership (one read).**

- Enumerate the album folder's immediate `.md` children with the same rule and safety
  checks as `records::catalog::load_folder`. Factor out a shared listing helper; never
  re-implement the rule.
- Read each member exactly once through the `SourceStore`, then build `IndexedRecord`
  with `records::catalog::staged_record`.
- Folder diagnostics or an unusable folder refuse.
- A listed member that cannot be read triggers one re-list, which covers a rename race.
  If it still fails, refuse with the path and the I/O error.
- A member whose YAML is invalid stays in. It gets the humanized-stem title (the same
  fallback as `GroupingRecord`), `invalid_frontmatter = true`, and a warning.
- Never read membership from the stored `[!records]` callout.

**Grouping.**

- Call `albums::grouping::group_records` with the record type's fields, `index_by`,
  `index_group_by`, and `index_facets`. Build `GroupingRecord::from_indexed` per member.
- Keep the needs group, subgroups (`LARGE_GROUP`), and `title_order` exactly as they
  come back.
- Compute empty declared groups as declared choices with zero members.
- Expose `index.rs`'s tally text (`tally_text`, currently private) and reuse it for the
  masthead meta. Do not re-derive it.

**Typed fields.**

- For each schema field in order, read `raw_value`, then
  `records::plan::yaml_to_inputs`, then
  `records::schema::validate_literal_values(field, …, snapshot_date)`.
- Classify each value as one of:
  - a choice chip (label with emoji, using `albums::output::split_icon` where useful);
  - featured prose (the rule above);
  - a meta item (text, number, link with display phrase and target route plus a
    same-album flag, URL with host, date);
  - missing required;
  - invalid (raw text plus a flag).
- Exclude the grouping field from cards. Keep `created` as `Added <date>`.
- Count keys outside the schema and identity keys as hidden.

**Chrome removal.** This works line by line on raw text, outside fenced code:

- Compute each record's body extents (byte and line ranges) after removing frontmatter,
  walk/nav lines, and, unless `-C`, legacy `## Source` dumps (the conservative rule
  above). A `Source` section that holds any prose stays.
- Compute the album intro extents: the album body minus frontmatter, minus the exact
  `albums::create::render_intro(plural, stem)` line, minus the Records region (located
  by `albums::index::records_spec` + `host_catalog::owned_regions`), and minus walk/nav
  lines.
  - A damaged region refuses. Never delete plausible authored text.
  - A blank remainder means no intro.

**Density.** Full when there is a featured value or non-blank body. Row when there is at
least one displayable field. Bare otherwise.

**Provenance.** `sources` is album first, then members, sorted by path, with route and
SHA-256 from the store bytes. The digest is the SHA-256 of `bob-album-edition-v1\n` +
`<route>\t<sha256>\n` for each source.

**Record edition.** `load_record_edition` resolves a record's album from its `parent`.
It builds the album edition, so the album-wide featured rule and labels match, then
selects the one record. A record whose album does not resolve is not an edition. The
caller falls back to an ordinary note.

**Counters for the dry run.** Records; occupied, declared, and empty groups; full, row,
and bare counts; needs count; legacy Source sections omitted; hidden keys; walk lines
removed; invalid-frontmatter records.

**Unit tests** use `CountingLoader` fixtures:

- **Single read.** Store reads equal 1 plus the member count.
- **Stale callout.** An extra folder member that the stored `[!records]` callout lacks
  still appears.
- **Every member exactly once** across groups and needs.
- **Index order.** Edition order equals the row order `albums::index::render_callout`
  produces for the same fixture. This is the single-semantic-authority test.
- **`index_by`.** Subgroups appear above 12 members, and `No <field>` for missing
  values.
- **Featured rule.** Short text is not featured, and `suggest` or list text is not
  featured.
- **Placeholder stub.** `...` produces a stub.
- **Walk line and Source dump** are removed and counted. `-C` keeps the dump, and a
  Source section with prose stays.
- **Invalid YAML record** is kept and flagged.
- **Refusals.** An unreadable member refuses after one re-list. An invalid schema
  refuses. A damaged Records region refuses.
- **Digest.** The digest is stable for unchanged bytes and changes when any member
  changes.
- **Record edition** matches its album card.

`just check` passes.

## Phase `album_print`: album typography in the print profile

Implement the contract above in `src/native/highlights_ref/note_snapshot/note.lua` and
`note.tex`. Work against a hand-authored fixture, so this phase never waits for the
projection.

1. **The contract fixture.** Add
   `tests/fixtures/note_snapshot/album-contract.projected.md`. Like
   `contract.projected.md`, it is hand-authored, compared exactly, and has no update
   switch. It contains:
   - an album masthead with `bob-kind: album`;
   - an intro paragraph and a `bob-bank` live query;
   - Contents with 4 groups and the empty-group line;
   - a group with `index_by` subgroups;
   - about 40 records, enough for several pages. They mix:
     - full cards with a long claim that crosses a page break;
     - a featured stub;
     - a body with micro-kickers, dated notes, a fenced code block, an image, and a
       same-album internal link;
     - compact rows, bare rows, and an invalid chip;
     - titles containing `<`, `&`, `#`, and `\`.
   - Add a second small fixture for `bob-kind: record`.
2. **Album mode.**
   - When `bob-kind` is `album` or `record`, `note.lua` emits one raw switch at document
     start, `\BobAlbumMode`, defined in `note.tex`. It redefines the `\section` and
     `\subsection` title formats and spacing for group and record headings.
   - It suppresses the H1 "In this note" nav line.
   - It never adds a synthetic Content heading.
3. **Handlers.**
   - **`.bob-contents`.** A `CONTENTS` kicker, then `multicols` 2 with `\raggedcolumns`.
     - Group lines are semibold sans 8.5 pt with emoji. Record lines are indented,
       regular sans 8.5 pt.
     - Right-aligned muted `\pageref*` page numbers use generated safe labels that
       `note.lua` places after each group and record heading. Long titles wrap with a
       hanging indent, with the number on the last line.
     - Add `multicol.sty` (tlmgr `tools`) to `RENDER_TEX_PACKAGES`. The
       `header_packages_are_all_declared` test enforces it.
   - **`.bob-contents-empty`.** Muted sans 8 pt.
   - **`.bob-group`.**
     - The kicker paragraph is label font, accent, uppercased in Lua.
     - The H1 is sans bold 16 pt with a 1 pt `BobRule`.
     - `\needspace{9\baselineskip}` keeps the kicker, heading, and first record
       together.
   - **`.bob-subgroup`.** A quiet label-font sub-kicker.
   - **`.bob-record`.** Full card: block H2 at sans semibold 12.5 pt,
     `\needspace{7\baselineskip}`, and `\nopagebreak` before the meta strip.
   - **`.bob-row`.** A run-in H2 at sans semibold 9.5 pt, followed by the meta paragraph
     on the same line. `note.lua` emits `\BobRecordStyleFull` or `\BobRecordStyleRow`
     only when the style changes.
     - Pandoc wraps identified headers in `\hypertarget{…}{…}`, which can break run-in
       headings. Verify this first. If it does, move the header's identifier onto an
       empty AST span at the start of the meta paragraph, so the named destination
       survives and no id is interpolated.
     - If run-in still misbehaves, fall back to a two-line tight row. Never emit raw
       `\pdfbookmark` text.
   - **Hairlines.** Insert a hairline between consecutive records in a group, using
     discardable leaders.
   - **`.bob-record-meta`.** Unwrap it to its paragraph in sans 8.5 pt muted. Existing
     chips stay chips. `↗` is an accent-colored link with a non-breaking space before
     it.
   - **`.bob-field`.**
     - A micro label from the `label` attribute, parsed with `parse_inlines` and
       uppercased in Lua.
     - Then the content in serif 11.5/15.5 pt ink inside the breakable ruled block from
       `snapshot_fixes`.
     - `.bob-field-missing` drops the bar and prints muted italic.
   - **`.bob-micro`.** A label-font 6.8 pt muted, uppercased paragraph, with a 3-line
     needspace.
   - **`.bob-record-body`.** Unwrap it. Its blocks keep the ordinary handlers.
   - **Record mode.** The meta item renders chips through the existing masthead meta
     path.
4. **Bookmarks.** Group headings are level 0 and record headings level 1, both coming
   from pandoc headers. Emoji survive in outline titles, as they do today.

**Tests.** Use profile render tests that skip without the toolchain, and run them on a
host that has it.

- The exact projected-Markdown round trip.
- The PDF has one named destination per `rec-*` id (`pdf_dests::named_dest_pages`) and
  per `grp-*`.
- The outline nests group → record, read with lopdf.
- No unresolved `??` page refs appear in the text layer.
- Contents links earn no return pills; check the return-links report.
- The same-album internal link earns one.
- `pdffonts` shows no Type 3.
- No overfull warnings and no tripwire.
- The `pdftotext` layer contains every record title once in Contents and once in the
  body.

`just check` passes.

**Visual QA (required).**

- Render both fixtures and rasterize every page with `pdftoppm -r 70`.
- Inspect every page as an image. Fix anything that looks off before finishing:
  - widowed headings;
  - a rule at a page top;
  - cramped rows;
  - emoji tofu;
  - misaligned page numbers;
  - a claim bar that does not continue across a break.

Keep the existing palette and faces; add no new colors or fonts.

## Phase `album_projection`: from AlbumEdition to the serialized contract

1. **Classification.** Add `NoteKind::Album` (frontmatter `type: "[[album]]"`, via
   `projects::scan::frontmatter_is_album`) and `NoteKind::Record`
   (`frontmatter_is_record`, and only when its album resolves) to `classify.rs`.
   - Update `as_str` (`album`, `record`), the `source_kind` match in `plan.rs`, and
     every exhaustive match.
   - Area and project handling is unchanged. Album and record notes are not Bob task
     notes, so the `is_bob` path must not run for them.
2. **Branch in `plan_snapshot`.** For an album or record, load the `AlbumEdition`
   (`album_model`) from the same `SourceStore` and build the `SnapshotView`. `-M` keeps
   today's literal route.
3. **View blocks.** Add the semantic blocks or heading classes the contract needs to
   `view.rs`: contents, empty-groups line, group heading with kicker, subgroup label,
   record heading (full or row), record meta, featured field (and stub), micro-kicker,
   and record body. Keep the view engine-neutral. `serialize.rs` emits exactly the
   contract grammar.
4. **Record bodies.** Project each record's body extents through the existing Obsidian
   projection with the record's own identity. `project_obsidian_syntax_selection` is the
   existing selection seam.
   - Embeds inside records use the existing one-level expander and its 64 KiB / 1,500
     line guard.
   - A long primary record is never demoted to a link; records are primary content.
   - Body headings become micro-kickers with namespaced anchors. Apply the dated-note
     lead rule.
   - Collect assets, warnings, and link counts into the view summary.
5. **Same-album links.** Rewrite wikilinks that resolve to a member of this edition,
   with or without a heading fragment, to internal links to `#rec-*` or
   `#rec-*--heading`. They then earn return pills.
   - Other vault links stay `obsidian://`. Album self-links stay `obsidian://`.
   - In a filtered (`-S`) edition, a link to a member that was not selected stays an
     `obsidian://` link. Never leave a dangling internal target.
6. **Masthead and intro.** Build the masthead, footer, `bob-kind`, and `bob-edition`
   metadata from the design above. Project the intro extents as ordinary blocks.
7. **Plan fields.**
   - `SnapshotPlan.source_digest` becomes the composite digest for editions. It flows
     into the store's `source_note_sha256`, and docs say so.
   - Add `SnapshotPlan.album: Option<AlbumEditionSummary>`: kind, the counters, and the
     ordered `rec-*` anchor ids for the coverage check.
   - The projected bytes must be deterministic for unchanged inputs.
8. **Integrity guard.** Before serializing, assert that every member appears exactly
   once in the body, and in Contents when Contents prints. A violation is an internal
   error that refuses the create; it is never a warning.

**Goldens and tests.** Use `BOB_UPDATE_GOLDENS=1` helpers like
`assert_transclusion_golden`, over synthetic fixture vaults.

- `album-synthetic.projected.md` covers:
  - groups, needs, and empty groups;
  - full, row, and bare densities;
  - a featured stub;
  - a Source dump omitted;
  - a walk line dropped;
  - an invalid-YAML record;
  - a same-album link and a fragment link;
  - a code fence and an image;
  - `\<` in a claim.
- `album-index-by.projected.md` is shaped like `eat`, with more than 12 members in a
  group.
- `album-stale-callout.projected.md`: a folder member missing from the stored callout
  still prints.
- `record-edition.projected.md`.
- An end-to-end render of `album-synthetic` through the profile (skips without the
  toolchain) where every `rec-*` destination is present.
- After the change, `bob ref create <album> -d` in a temp vault reports the `album`
  source kind.

`just check` passes.

**Visual QA (required).** Render each live album: `sase_blog_zettel`, `eat`,
`adventures`, `subscriptions`, `podcasts`, `movies`, and `tv`.

- Use a scratch `-o` path outside the library, after a `-d` shows no vault writes. If in
  doubt, use a throwaway vault copy with `-b`.
- Rasterize and inspect every page. Tune spacing and densities until each album reads
  well. The zettel should be around 11 pages, `eat` around 14–17, and `tv` around 2.
- Fix projection-side issues here, and fix print-side issues in `note.lua` and
  `note.tex`.

## Phase `album_create`: create integration, selection, provenance, docs, gate

1. **Coverage check.** After the XeLaTeX render, and before stamping or installing:
   - Read the PDF's named destinations with `pdf_dests::named_dest_pages`.
   - Require every expected `rec-*` id from `SnapshotPlan.album`.
   - On a mismatch, refuse with `album edition lost N records (<first 5 stems>)`. Leave
     no installed PDF, store, or intake.
   - Run the check in both `create_snapshot_plan` and the `-f overwrite` path
     (`overwrite_vault_note`).
   - Also make the overwrite path emit render warnings the way create does. Today it
     drops `outcome.warnings`.
2. **Dry run and create output.** Extend `print_snapshot_plan` and
   `print_snapshot_projection_summary` in `create.rs`. Keep all output pandoc-free in
   `-d`.

   ```text
   source: sase_blog_zettel (album · sha256 1a2b3c4d · 38 records)
   album: 38 zettels · 12 of 18 sections · 14 full · 24 rows · 0 bare · 0 need a section
   omitted: 90 legacy Source sections (-C restores) · 3 hidden keys
   ```

   - Print the `omitted:` segments only when they are non-zero.
   - A real create prints a matching `shown:` line.
   - A record edition prints `source: … (record · …)` and no `album:` line.
   - Past about 200 members or 512 KiB of projected Markdown, warn and keep rendering.
     The 20-member collection-URL cap does not apply.

3. **`-S` for editions.**
   - Match group choice labels or values case-insensitively, ignoring a leading emoji
     and U+FE0F. `Memory`, `memory`, and `🧠 Memory` all match. The needs group matches
     by its label.
   - Contents, kickers (`of M` still counts all occupied groups), the masthead
     `Showing N of M` line, the anchor list, and the coverage check reflect the
     selection.
   - An unknown name fails on the same error path as an unknown note section today and
     lists the available groups.
   - `-S` on a record edition refuses: a record has no groups.
   - Update the `-S` and `-C` help text in `create.rs` `command()` to state the album
     meaning: "this group" and "legacy `## Source` sections". Then run `just docs-gen`.
4. **`summary` on the ref note.**
   - For every vault-note snapshot whose source frontmatter has a scalar string
     `summary:`, stamp it into the marker and so into the ref note's frontmatter. The
     Ref Card already renders it as the dek.
   - Add `summary` to `COMMON_USER_FIELDS` (`highlights_ref/mod.rs`) and
     `MARKER_EXTRA_ORDER` (`stamp.rs`), and to the extras in `compose_markdown_marker`
     and the overwrite path.
   - Follow exactly how `author` and `source_url` round-trip through scan sync and
     marker writes today. Add a test proving that a later note-side `summary` edit
     survives a sync the same way a title edit does.
5. **Docs.** Read `sase/memory/docs.md` first.
   - In `docs/highlights-create.md`, under "Vault note targets", add an "Album editions"
     subsection covering:
     - detection and the record edition;
     - anatomy and densities;
     - ordering, which equals the index;
     - `-S`, `-C`, and `-M` semantics;
     - legacy Source suppression;
     - fail-closed refusals and the coverage check;
     - the composite `source_note_sha256`;
     - regeneration: same-day `-f overwrite` versus a new dated edition. Point at
       Recapture.
   - Add an example to the code block there.
   - Add a Related pointer in `docs/records.md`.
   - `just docs-check` passes.
6. **Corpus gate.** Extend `scripts/dev/note_snapshot_corpus_gate` to render (not
   dry-run) every `type: "[[album]]"` note with `--output --no-audio`.
   - Fail on a non-zero exit, which includes coverage and tripwire, on any overfull or
     missing-glyph warning, and on any Type 3 font (`pdffonts`).
   - Update `scripts/dev/note_snapshot_corpus_gate_test` and keep `just check-scripts`
     green.
7. **CLI tests** under `tests/cli/highlights/`:
   - A temp-vault album dry run prints the lines above and `writes: none`.
   - A real create into a temp library installs one PDF and ref note with `summary`.
   - `-S Memory` narrows the edition.
   - An unknown `-S` lists the groups.
   - An unreadable member refuses with nothing written.
   - A unit test feeds the coverage checker a PDF that lacks one destination.
   - Same-day `-f overwrite` of an album edition replaces it through the existing
     lifecycle.

`just check` passes.

## Phase `zettel_edition`: acceptance on the live vault

Run on the vault host. This phase changes the vault only through bob's own lifecycle.

1. **Confirm the installed bob is current.** `bob ref create sase_blog_zettel -d` must
   print the `album:` line. If it does not, run `just install` from an up-to-date master
   checkout.
2. **Gate every live album.** Run
   `scripts/dev/note_snapshot_corpus_gate ~/bob <scratch>` and require it to pass.
   Rasterize each album PDF in scratch and look at every page.
   - The zettel: kicker `ALBUM · SASE BLOG` and the summary dek. No teaching line, walk
     rails, or `.base` link. Contents lists every live member, with working jumps. Every
     card has its full claim and body. Every `## Notes` prints.
   - `eat`: about 107 records, about 90 Source omissions in the dry run, and about 14–17
     pages.
   - Defects are not patched here. Record each as a `PROPOSED FOLLOW-UP:` on the phase
     bead and stop before step 4.
3. **`eat_order`.**

   > [!decision] eat_order = category Set `index_group_by: category` on `eat.md` through
   > bob's own property or album commands, never by hand. Let bob regenerate the
   > `[!records]` index (`bob albums sync`). Confirm the Obsidian index and a scratch
   > `eat` edition both group by category.

   > [!decision] eat_order = status Leave `eat.md` untouched.

4. **Regenerate the zettel edition.** First recheck
   `bob ref show sase_blog_zettel_261203` and its highlights count.
   - **Same New York day as `261203`:** run
     `bob ref create sase_blog_zettel -f overwrite`.
   - **Otherwise:** run `bob ref create sase_blog_zettel -d`, then the real create. It
     mints a fresh dated edition, files it under `sase_blog`, and prints the
     `earlier snapshot … is still unread` hint.
   - Never copy bytes over a `lib/notes/` PDF, and never hand-edit task state.
5. **Report to Bryan:**
   - the new stem;
   - that the stale `^ref-sase-blog-zettel-261203` reading (0 highlights) is his to
     cancel in Obsidian;
   - the Mac checklist:
     - open the edition in Highlights;
     - select a wrapped claim;
     - annotate across a page break;
     - follow a Contents link, a same-album jump and its return pill, and a `↗` link;
     - let a scan sync the annotation back.

## Memory

> [!decision] decision_record In `album_create`, after the docs land, add a decisions
> strand `decisions:album-editions-compile-every-record` through `/sase_memory_write`.
> It records the claim: one album makes one dated edition; membership comes from the
> folder; order equals the index; editions fail closed with a coverage check; there are
> no per-record references. It also records the rejected alternatives (restyle the
> callout, transclude catalog rows, one reference per record, a new command, another
> engine) and what would reopen it. Cite this plan and the research report as evidence.

No existing memory note becomes false through this work. The Album Note, Record Note,
Reference Note, and Ref Card glossary strands stay accurate, and the Ref Card already
documents the `summary:` dek this epic starts filling.

## Acceptance (epic)

- `bob ref create <album>` prints every folder member exactly once, as a card or row,
  with a Contents entry and a bookmark. It follows the `[!records]` index order, with
  full claims and bodies, and with legacy Source dumps omitted and counted.
- Any lost record, unreadable member, invalid album, damaged Records region, or clipped
  page refuses before anything is installed.
- Callouts and embeds in every note snapshot break across pages. Backslash escapes print
  once. Footers extract clean dates.
- The zettel edition is regenerated and passes the visual and text-layer checks. Every
  live album passes the corpus gate with zero Type 3 fonts.

## Out of scope (record as follow-ups if they still matter)

- A `print:` album key for per-album omissions. Add it only when a real album asks for
  one.
- Record-aware Highlights: a `records.json` mapping stem → page range beside
  `code.json`, so annotations group under their record.
- Surfacing `source_note` and `summary` in `bob ref show -f json`, and in the Ref Card
  outside the Managed drawer (bob-plugins).
- Allowing cross-day overwrite of a 0-highlight snapshot.
- Inlining albums into parent project snapshots.
- Two pre-existing glitches found while planning:
  - `-S`'s help says an unknown name exits 2, but the code exits 1.
  - The `-f overwrite` vault-note path stores the projected Markdown from before asset
    preparation.
