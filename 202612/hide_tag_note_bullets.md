---
tier: epic
title: "Hide #hide note bullets from album tracks and reading editions"
goal: "A record note bullet tagged #hide stays in its record but drops, with its whole
  subtree, out of stored album tracks and out of bob ref create album, track, and record
  editions. Every one of those surfaces says how many notes it hid. `bob ref create
  --show-hidden` brings back today's output exactly, and bob capture accepts #hide on
  record note lines.

  "
decisions:
  short_flag:
    ask: Which short flag should --show-hidden use, given -H is already --html?
    choices:
      upper_u: -U, --show-hidden; joins the uppercase Vault-notes flags (-C, -M, -S)
      lower_u: -u, --show-hidden; lowercase, like the unrestricted flag in fd and rg
    default: upper_u
    why:
      Uppercase matches every other Vault-notes flag; -H cannot be renamed away from
      --html
    answer: upper_u
  track_release:
    ask:
      When the track phase is ready, should stored tracks start hiding without checking
      with Bryan first?
    choices:
      ship:
        Track hiding lands with its phase; the next nightly sync drops the Rec trees
        from tracks
      confirm_first:
        The track-hiding worker asks Bryan before committing, so zettel sweeps can
        finish
    default: ship
    why:
      Approving this plan is the coordination point; hidden notes stay visible on Record
      Cards
    answer: ship
  capture_scope:
    ask: "Which capture routes should accept a typed #hide on note lines?"
    choices:
      records:
        Record note lines only, where v1 hides; notebook lines keep refusing until
        notebooks hide
      records_notebooks:
        Record and notebook note lines; on a notebook the tag does nothing until a
        follow-up
    default: records
    why: A tag that capture accepts should already do something where it was typed
    answer: records
  memory_decision_record:
    ask:
      Add a decisions-web record saying hidden notes stay out of compiled projections?
    memory:
      - decisions
    default: false
    answer: false
  memory_glossary_note_bullet:
    ask: "Add a paragraph about #hide-hidden notes to the glossary's Note Bullet term?"
    memory:
      - glossary:note-bullet
    default: false
    answer: true
phases:
  - id: hide-core
    title: Shared hidden-note predicate and subtree pass
    depends_on: []
    size: medium
    description: "hide-core: add one crate-wide #hide note predicate and a line-based
      pass that drops tagged subtrees, counts roots, never touches tasks, and removes
      emptied Notes sections, pinned by a shared vector fixture and property tests.

      "
  - id: edition-masthead
    title: Make the edition omitted line print on every record-bearing edition
    depends_on: []
    size: small
    description: "edition-masthead: fix note.lua so bob-omitted renders without
      bob-stats, give Album, Track, and Record editions one shared omitted builder, and
      keep bookkeeping counters in the dry-run line only.

      "
  - id: capture-hide-tag
    title: "Accept #hide on record note lines in bob capture"
    depends_on: []
    size: small
    description: "capture-hide-tag: exempt the exact #hide tag from the record route's
      task-marker refusal on note lines, keep every other refusal, and keep type
      completion and expansion away from it.

      "
  - id: edition-hiding
    title: Hide notes in bob ref create editions and add --show-hidden
    depends_on:
      - hide-core
      - edition-masthead
    size: medium
    description: "edition-hiding: run the shared pass on every edition record body
      before density, print per-card and masthead counts plus dry-run lines, add the
      --show-hidden flag with its refusals, and write the canonical Hidden notes docs
      section.

      "
  - id: ref-note-count
    title: Carry the hidden-note count into the reference note
    depends_on:
      - edition-hiding
    size: small
    description: "ref-note-count: stamp a hidden_notes marker extra when hiding removed
      notes, register it as a standard field so scans project it into reference-note
      frontmatter, and drop it on an overwrite with --show-hidden.

      "
  - id: track-hiding
    title: Hide notes in stored album tracks
    depends_on:
      - hide-core
      - edition-hiding
    size: medium
    description:
      "track-hiding: run the shared pass before empty-Notes stripping in the track body
      cache, add the per-record meta segment and the track-header tally segment, keep
      TRACK_VERSION 1, and document the track surfaces."
proposed_by: bbugyi200.apollo.research.8n.plan
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-08 14:28:54
status: wip
---

- **PROMPT:**
  [prompts/202612/hide_tag_note_bullets.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/hide_tag_note_bullets.md)

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                                                      | Why                                                                                                                                    |
| ------------ | ----------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| derives-from | research:202612/hide_tag_reading_surfaces/hide_tag_reading_surfaces__final.md | The consolidated research report that recommends this design, its requirement adjustments, and its open questions with their defaults. |

<!-- sase:links:end -->

# Plan: Hide `#hide` note bullets from album tracks and reading editions

## Context and lineage

This plan carries out the recommended solution of the consolidated research report
`research:202612/hide_tag_reading_surfaces/hide_tag_reading_surfaces__final.md`. The
report's verdict is **build it**. Its six required changes to the original request are
adopted as the baseline:

1. The short flag cannot be `-H`, because `bob ref create -H, --html <FILE>` already
   exists (verified in `src/native/highlights_ref/create.rs`) and `cli_rules.md` forbids
   hard renames. The default is `-U, --show-hidden` (see the `short_flag` decision).
2. "Ref notes indicate the count" becomes a `hidden_notes: N` reference-note property. A
   reference note's body never renders the source's note bullets.
3. A live PDF bug must be fixed first. `note_snapshot/note.lua` renders `bob-omitted`
   only inside `if is_meta_list(stats)`, and every album, track, and record edition sets
   `stats: Vec::new()`. On top of that, `album_projection.rs` builds the omitted line
   for `EditionKind::Album` only. Both were verified; today the line never prints.
4. Capture must accept the tag. `capture_language/record.rs` currently refuses `#hide`
   on record note lines
   (`` `#hide` is a task marker, and record notes take none outside field values ``).
   Verified.
5. Tasks never hide. Checkboxes and `#task` lines keep today's behavior. The task-side
   meaning of `#hide` (out of review, lanes, and dashboards) is not changed.
6. Stored tracks always hide, and `bob albums sync` gets no flag. The ways to see the
   hidden notes are the record's `↗` link and `bob ref create <track> -U`.

Governing decisions:

- `decisions:album-tracks-are-stored-projections`: tracks are clean stored pages with
  one writer, so hiding happens in `bob albums sync` output, never in CSS or a plugin.
- `decisions:task-block-anatomy`: note bullets are the only rows that can hide.
- `decisions:reference-sources-are-preserved-write-once` and
  `decisions:code-copy-reads-render-time-catalog`: the filtered projection is what
  pandoc consumes, so hidden code never reaches the preserved source or the catalogs.
- `decisions:recurring-occurrences-walk-when-due`: the task-side `#hide` is unchanged.
- `decisions:mac-capture-is-a-thin-client`,
  `decisions:capture-keystrokes-have-latency-budgets`,
  `decisions:capture-expands-unique-type-prefixes`, and
  `decisions:capture-type-expansion-types-the-lead`: these govern the capture phase.
- `decisions:notebook-routes-write-notes`: this is why notebook capture waits for
  notebook hiding (`capture_scope`).
- `decisions:bob-cli-releases-ride-a-daily-train`: merging is shipping. The change adds
  a flag and changes no CLI or JSON contract, so it is not a `!` break. Never edit
  `Cargo.toml` versions or `CHANGELOG.md`.

### Where the code differs from the report (these adjustments are this plan's)

- **The masthead shows only omissions a flag can restore.** Once `note.lua` is fixed,
  the album omitted string as built today would print `N walk lines removed` on every
  album edition, because every record carries a walk line. It would also print
  `N hidden keys`. Neither is something a reader can act on. The masthead slot therefore
  carries only `N hidden notes (-U restores)` and
  `N legacy Source sections (-C restores)`. The bookkeeping counters (`hidden keys`,
  `walk lines removed`) stay on the dry-run `omitted:` line. This removes those two
  counters from album projections' `bob-omitted` YAML. They never printed in the PDF.
- **Notebook capture waits.** The report's Q9 opened capture on record and notebook
  lines. v1 hides only record bodies, so a `#hide` typed on a notebook line would do
  nothing. Notebook lines keep refusing until notebook snapshots hide (`capture_scope`).
- **Byte-identity is stated precisely.** A note with no `#hide` must produce exactly
  today's stored tracks. For editions, `-U` must reproduce the post-`edition-masthead`
  output byte for byte. The masthead fix is the one deliberate change to edition bytes;
  hiding itself must never change an edition run with `-U`.

## The rule (shared by every phase)

> A **hidden note** is a list item, not a checkbox, whose marker line carries the whole
> tag `#hide`. Bob keeps it in its note but leaves it, and everything nested under it,
> out of every compiled projection of that note, and says how many it left out.

- **Match:** exact lowercase whole-token `#hide`. Use the Tasks-plugin boundaries from
  `projects::tags::tag_span`: start of text, whitespace, `(`, `[`, or `{` on the left;
  end of text, whitespace, `]`, `)`, `}`, `:`, `.`, `,`, `;`, `!`, or `?` on the right.
  `#hidden`, `#hide/x`, `#hide-x`, and `#Hide` do not match. Mask before matching:
  inline code spans, `\#` escapes, `%%…%%` and `<!-- … -->` comments, `[[…]]` wikilink
  and embed interiors, Markdown link destinations, `<…>` autolinks, and bare URLs.
- **Unit:** the root item and its whole indented subtree, including untagged children
  such as the screenshot's `Why:` / `Where:` / `Fix:`. Count **one per hidden root**. A
  tagged child under a hidden parent is not counted again. A tagged child under a
  visible parent hides only its own subtree and counts 1.
- **Never hidden:** checkbox items; lines that carry `#task`; anything nested under a
  `#task` line (the task block); and any tagged root whose subtree contains a `#task`
  line, which stays visible and uncounted. Headings and paragraphs are never touched.
- **Emptied Notes:** when the pass hides at least one note, run
  `records::notes_section::strip_empty_notes_sections` afterwards, so a level-2
  `## Notes` emptied by hiding disappears. Hiding empties 45 of the 74 zettel Notes
  sections. When nothing hides, nothing else changes.
- **Determinism:** the result depends only on the source bytes. Output lines are a
  subsequence of input lines. Zero tags returns the input unchanged.
- **One phrase everywhere:** `1 hidden note` / `N hidden notes`. Zero prints nothing.

## Phase `hide-core`: shared hidden-note predicate and subtree pass

Create `src/native/markdown/hidden_notes.rs`, exported from `src/native/markdown.rs`.
Its public surface:

- `marker_line_hides(item_text: &str) -> bool`: the per-line predicate. It takes the
  item's text after the list marker and returns false for checkbox items and for text
  carrying `#task`. Phase 2 snapshot work (the follow-up) will call this same function
  on `ListItem.source`. Bob already has six `#hide` matchers that disagree, and this
  function must not become a seventh. Lift `is_task_tag_left_boundary` and
  `is_task_tag_right_boundary` out of `src/native/projects/tags.rs` into this module,
  and have `projects::tags` call the lifted functions. That move must not change
  `projects` behavior. Do not touch the existing task-side `#hide` matchers.
- `strip_hidden_notes(raw: &str) -> HiddenNotes { text: String, hidden: usize }`: a
  line-based structural pass. It preserves frontmatter bytes, BOM, and line endings.
  - List items are `-`, `*`, `+`, or `1.` / `1)` markers at any indentation, followed by
    a space or tab. Indentation is measured in columns, with tabs expanded to the next
    multiple of 4. A root's subtree is every following line up to the first non-blank
    line whose indentation is at or below the root's.
  - Use the shared `fence_marker` / `closes_fence` helpers to track fences. Track them
    relative to list content too, so a fence inside a visible item's content never has
    its contents read as list items.
  - Never leave two blank lines where the source had one, and never leave a dangling
    blank line at a section's start or end. The vectors pin the exact spacing.
- `hide_record_notes(raw: &str) -> HiddenNotes`: runs `strip_hidden_notes`, then
  `strip_empty_notes_sections` when `hidden > 0`. This is the single entry point that
  both later phases call.

Tests:

- A shared fixture `tests/fixtures/hidden_notes/vectors.json` (the shape follows
  `tests/fixtures/task_anatomy/vectors.json`), loaded by a Rust test. It covers:
  - The live Rec shape from `sase_blog_zettel` (a `#hide` Rec parent with `Why:`,
    `Where:`, and `Fix:` children).
  - The tag in leading, middle, and trailing position.
  - Boundary negatives: `#hidden`, `#hide/x`, `#hide-x`, `#Hide`.
  - Masking negatives: code span, fence, `\#hide`, `%%#hide%%`, an HTML comment, a
    wikilink target, a link destination, a URL.
  - A tagged child under a visible parent, and a tagged child under a hidden parent
    (counted once).
  - Ordered items, tab and space indentation, and a loose list.
  - Checkbox and `#task` negatives, a task-holding subtree that stays visible, and a
    note nested under a `#task` line.
  - A Notes section where every note hid (the heading drops) and one where some survive
    (the heading stays).
  - A record with no frontmatter (the pass still runs; the empty-Notes strip returns
    `None`).
- Proptests: output lines are a subsequence of input lines; input without `#hide` is
  returned unchanged; the pass is idempotent (`f(f(x)) == f(x)`).

There is no user-visible change, so no docs change. Run `just fmt`, `just lint`, and
`just test`.

## Phase `edition-masthead`: make the omitted line print on every record-bearing edition

1. **`note.lua`:** build the `\BobStats` paragraph from status counts when there are
   any, then append `bob-omitted` when it is present, each independently. The current
   `if is_meta_list(stats)` gate must stop suppressing `bob-omitted`. Ordinary notes
   with stats render byte-identical to today.
2. **One omitted builder:** `album_projection.rs`
   (`let omitted = if kind == EditionKind::Album …`) and `create.rs::album_omitted_line`
   each assemble the same segments today. Replace both with one helper that has two
   views:
   - The **masthead view** holds only restorable segments:
     `N legacy Source sections (-C restores)`. The edition-hiding phase adds
     `N hidden notes (-U restores)` in front of it.
   - The **dry-run view** holds every segment in that order, plus `N hidden keys` and
     `N walk lines removed`.

   Both views apply to `EditionKind::Album`, `Track`, and `Record`.

3. **Counts follow the printed records:** add a per-member `legacy_omitted` to
   `AlbumMember`, set from `record_chrome`. The masthead segment then sums over the
   records actually printed, which `-S` and Track/Record scope can narrow. The dry-run
   view may keep the album-wide bookkeeping counters.
4. **Tests:**
   - A real pandoc run on an album edition with empty `bob-stats` and a non-empty
     `bob-omitted` emits `\BobStatsBegin{}`… with the omitted text. A pandoc-free unit
     test is not enough; follow the existing tests that call pandoc.
   - An ordinary note renders identically to today.
   - A Track edition and a Record edition print the restorable slot.
   - Dry runs print `omitted:` for all three kinds.
5. **Docs:** update the album-edition paragraph of `docs/highlights-create.md`, which
   currently documents the `omitted:` dry-run line. Describe the masthead slot and say
   that the dry-run line now covers Track and Record editions too.

## Phase `capture-hide-tag`: accept `#hide` on record note lines

1. In `capture_language/record.rs::refuse_record_markers`, skip a `#TYPE` occurrence
   whose name is exactly `hide` when its span lies in a note line or a nested note line
   (the `record_scan_regions` note regions). It is still refused on the title, on
   section headers, and outside the note regions. Every other `#TYPE` marker keeps its
   `record_marker_unsupported` refusal.
2. The written record note line keeps `#hide` verbatim. Its position follows what the
   user typed.
3. Preview and spans must show the accepted `#hide` as note text or a tag, never as a
   type-marker chip. Type completion and unique-prefix type expansion must never propose
   rewriting `#h…` / `#hide` on a record note line
   (`decisions:capture-expands-unique-type-prefixes`). Because Mac Capture only renders
   the spans bob returns, no Mac change should be needed. Confirm that with the
   `bob capture` JSON span output, and record any Mac-side gap as a proposed follow-up.
4. The cost is one exact name comparison per marker occurrence, so no keystroke lane
   gets slower (`decisions:capture-keystrokes-have-latency-budgets`). Say so in the
   commit message.
5. **Tests:**
   - A note line with a trailing `#hide` is accepted and written verbatim.
   - A nested note line with `#hide` is accepted.
   - The title `#hide` still refuses.
   - `#health` and other types still refuse.
   - `\#hide` stays literal.
   - `bob records update -n` with `#hide` keeps it.

   Add capture vectors under `tests/fixtures/capture_type_marker` if that fixture owns
   record-route cases.

6. **Docs:** update the record capture paragraph in `docs/records.md` and the matching
   capture reference. Run `just docs-gen` if help text changes.

> [!decision] capture_scope = records_notebooks Also exempt exact `#hide` from
> `notebook_marker_unsupported` on notebook note lines in
> `capture_language/notebook.rs`. The docs must say the tag is accepted on notebooks but
> hides nothing until the notebook-snapshot follow-up lands.

## Phase `edition-hiding`: hide notes in `bob ref create` editions and add `--show-hidden`

1. **The flag:** add `Arg::new("show-hidden").long("show-hidden").short('U')` to
   `create.rs::command()`:
   - `ArgAction::SetTrue`, `help_heading("Vault notes")`, `conflicts_with("plain")`,
     listed alphabetically.
   - Help text: "Also print notes tagged #hide (album, track, and record editions hide
     them and count them by default)".
   - Add a `show_hidden: bool` to `CreateOptions`.
   - Extend both refusals that already name `--closed`/`--plain`/`--section`: several
     TARGETs, and non-vault-note targets (URL, Markdown file, PDF). Both exit 2.
   - On ordinary vault notes, `-U` is accepted and changes nothing in v1.
   - Update the `after_help` Vault-notes paragraph and the examples
     (`bob ref create sase_blog_zettel -U`).

   > [!decision] short_flag = lower_u Use `.short('u')` and spell `-u` in all help,
   > docs, and output hints (for example `(-u restores)`).

2. **Plumbing:** `plan_snapshot(… include_closed …)` → `project_album_snapshot` → the
   edition builder in `note_snapshot/album.rs` all gain `show_hidden`. In the member
   loop, before `record_chrome`, call
   `markdown::hidden_notes::hide_record_notes(&raw_text)` unless `show_hidden` is set.
   Store the count on `AlbumMember.hidden_notes`. Because hiding happens before
   `body_text` and density are computed, an all-hidden record compacts to a `Row` card
   instead of an empty-looking `Full` card. Under `-U`, still count the tagged roots for
   the summary line, but leave the body untouched.
3. **Card meta:** in `album_projection.rs`, after `render_fields`, append a
   `N hidden notes` text segment (with `push_separator`) when the count is above zero.
   The `↗` arrow is appended after it, so the count sits next to the arrow that opens
   the record. A record whose only meta would be this segment prints as a `Row`, not a
   `Bare` title row, so the count and `↗` stay visible.
4. **Masthead and summaries:**
   - The total is the sum over printed records (after `-S`). The masthead view leads
     with `N hidden notes (-U restores)`.
   - The dry-run `omitted:` line and the create summary lead with the same segment.
   - Under `-U`, print `hidden: N notes shown` when N > 0, and add no omitted segment.
   - Expose the total on `AlbumEditionSummary` (`hidden_notes`) for the `ref-note-count`
     phase.
5. **Byte-identity guard:** before adding hiding, capture goldens from the
   post-`edition-masthead` build for album, track, and record fixtures that contain
   `#hide`. After the change, `-U` must reproduce them byte for byte. Also assert that
   for fixtures without `#hide`, the default output equals the `-U` output.
6. **More tests:**
   - Density downgrade: an all-hidden record becomes a `Row`.
   - Singular and plural wording.
   - The masthead appears on Album, Track, and Record kinds.
   - `-S` counts only printed records.
   - The coverage check is unaffected.
   - No hidden code block reaches the code catalog or the preserved `source.md`: the
     projected Markdown is what is stored.
   - `-U -M` exits 2; `-U` with a URL or with several targets exits 2.
   - `-H saved.html` still works (a regression guard).
   - Help lists `-U` under Vault notes, alphabetically.
7. **Docs:**
   - Write the canonical `## Hidden notes` section in `docs/records.md`: the rule,
     matching, unit, counting, never-hidden rows, and the two ways to see hidden notes.
     Include the family sentence: _"`#hide` keeps a line in its note but out of Bob's
     derived views: review and lanes for a task, tracks and reading editions for a
     note."_
   - Link to that section from the album/track/record paragraphs of
     `docs/highlights-create.md`. Document `-U`, its conflicts, and its output lines.
   - State that v1 covers records only.
   - Run `just docs-gen` and `just docs-check`.

## Phase `ref-note-count`: carry the hidden-note count into the reference note

1. Add `"hidden_notes"` to `stamp.rs::MARKER_EXTRA_ORDER` after `return_links`, and to
   `highlights_ref/mod.rs::COMMON_USER_FIELDS` so `is_standard_user_field` accepts it.
   That lets scans project it into frontmatter without an unknown-field warning.
2. Push `("hidden_notes", MarkerValue::Number(N))` into the marker extras only when
   hiding applied (no `-U`) and the edition total is above zero. Cover every vault-note
   marker path in `create.rs`: fresh create, reread (`-f`), in-place `-f overwrite`,
   `-L`, and external `-o`. An `-o` PDF has no reference note but still gets the marker
   and the masthead count.
3. `-f overwrite -U`, or an overwrite after the tags were removed, must leave neither
   the new marker nor the reference note's frontmatter with a stale `hidden_notes`.
   Check the overwrite note-rewrite path and test it directly.
4. **Tests:**
   - The marker carries `hidden_notes` only when N > 0.
   - `bob ref scan` projects it into the reference note frontmatter, and it survives a
     rescan.
   - It disappears on `-f overwrite -U`.
   - Marker rendering puts it after `return_links`.
5. **Docs:** list `hidden_notes` with the other marker and frontmatter fields wherever
   `docs/highlights-create.md` and `docs/highlights-ref-sync.md` document
   `return_links`.

## Phase `track-hiding`: hide notes in stored album tracks

1. **Body cache:** in `albums/track_render.rs::projected_member_body`, call
   `hide_record_notes(raw)` **first**, before `strip_empty_notes_sections` (which
   currently runs first). Then continue with H1 stripping and `record_chrome` as today.
   `TrackBodyCache` stores `(body, hidden)` per path, and `projected` returns both.
2. **Per-record meta:** `render_member_meta` appends `N hidden notes` as the last `·`
   segment, after `Added …`:
   `[[sase_blog_zettel/research_swarms|↗ Zettel]] · 🌱 Seed · Added 2026-12-03 · 1 hidden note`.
   Keep it plain text, not a link; a second wikilink would add a duplicate backlink.
3. **Page total:** in `render_track_with_cache`, sum `hidden` over `membership.members`
   (the inclusive page). When the sum is above zero, write
   `> [!track] {tally} · N hidden notes`, with the segment before any italic lede. Do
   not change `track_tally_head`, which editions share, or the `↓ <Field>` section
   captions. The report's lead verified that the Track Card's tally recognizer already
   accepts this fragment, and that its positional meta-line detection ignores a trailing
   plain segment.
4. **Keep `TRACK_VERSION = 1`.** Old signed pages then classify `Stale` and regenerate
   once. Bumping the version would wrongly classify them as `Edited`.
5. **Tests:**
   - Goldens for mixed visible and hidden notes, an all-hidden record (its Notes heading
     drops, so no bare `#### Notes`), and singular and plural counts.
   - A member with no `#hide` renders byte-identical to today.
   - A page with no hidden notes renders byte-identical to today, so every existing
     track golden passes unchanged.
   - A second `bob albums sync` is a no-op.
   - A parent page's total includes subtrack records.
   - A footnote referenced only from a hidden note may leave an orphan definition.
     Accept that in v1; record the behavior in a test comment.
6. **Docs:** in `docs/records.md`, extend the track section (meta line, `[!track]` title
   line, and the body-chrome sentence "Bob removes the record walk line…") and the
   canonical `## Hidden notes` section with the track surfaces. Run `just docs-check`.
7. **Memory:** if `memory_decision_record` or `memory_glossary_note_bullet` was
   accepted, author it through `/sase_memory_write` after the code lands, citing this
   epic's commits. Otherwise record a `PROPOSED FOLLOW-UP:` note on the phase bead.

> [!decision] track_release = confirm_first Before committing, the track-hiding worker
> asks Bryan through `/sase_questions` whether the remaining `sase_blog_zettel` sweeps
> are finished. Commit only on yes. Otherwise leave the phase open, with the work and
> the question on its bead.

**Release note (sweep cliff):** with `track_release = ship`, the first nightly
`bob albums sync` after the train ships this rewrites the 16 affected tracks once. That
removes about 36% of the album's track words, and Rec triage continues on Record Cards,
where the notes stay visible. Run `just check` before finishing.

## Settled open questions (report defaults, adopted)

The plan format allows only five decisions, so the report's remaining open questions are
settled here with its recommendations:

- **Q2:** `-U` with `-M` exits 2. `-M` prints the stored bytes, which no longer contain
  the hidden notes.
- **Q3:** `-U` output is byte-identical to the unhidden render, with no mark on the
  revealed notes.
- **Q4:** matching is exact lowercase.
- **Q5:** counts are per hidden root.
- **Q6:** on tracks, the count goes in the `[!track]` tally segment and the per-record
  meta segment. No track frontmatter key, no body count lines.
- **Q7:** no `bob albums sync --show-hidden`.
- **Q8:** the reference-note count is the `hidden_notes` marker extra.
- **Q10:** ordinary, notebook, area, and project snapshots are a follow-up.
- **Q11:** marking `#hide` notes in Obsidian is a follow-up.
- **Q12:** this is not a `!` break.

## Follow-ups (outside this epic)

Phase workers record these as `PROPOSED FOLLOW-UP:` notes on their beads:

1. **bob-cli Phase 2:** an AST pass in `note_snapshot/visibility.rs` over `Block::List`
   items via `ListItem.source` and `marker_line_hides`. It must follow the task anatomy,
   and a note subtree holding a real task stays visible. It applies to ordinary,
   notebook, area, and project snapshots. It also opens notebook capture (unless
   `capture_scope = records_notebooks` already did), and `-U` then applies to those
   kinds.
2. **bob-plugins:**
   - The Track Card shows the `N hidden notes` tally fragment as a muted eye-off chip
     instead of a generic group chip.
   - The Ref Card shows a quiet `N hidden notes` readout from `hidden_notes`.
   - `#hide` note bullets in Obsidian get the task eye-off pill, with the tooltip
     "hidden from tracks and reading editions". Never fold or conceal them while
     authoring.
3. **Optional:** a `hidden_notes` count on `bob albums list|check` track items, behind a
   capability.
4. **Optional:** a capture `%h` directive.
