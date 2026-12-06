---
tier: epic
title: Numbered sections on generated track and subtrack pages
goal:
  Track pages of an opted-in Choices field carry prose-style section numbers (1., 3.4)
  on their generated outline headings, written by bob albums sync and styled like
  prose's muted hanging numbers, while every other page stays byte-identical.
decisions:
  chapter_lede:
    ask:
      Should a parent chapter's own root records stay an unnumbered lede before its
      numbered sections?
    choices:
      lede:
        Own records stay unnumbered; sections read 1., 2., ... and root captures never
        renumber them
      numbered:
        Own records read 1..N and sections continue N+1..; a root capture shifts every
        section
    default: lede
    why:
      It is prose's preamble rule and keeps top-level section numbers stable under root
      captures
    answer: lede
  leaf_records:
    ask: Should a leaf page number its own records as depth-1 sections (1., 2., 3.)?
    choices:
      numbered:
        Leaf records read 1., 2., 3.; records under chapter sections read 3.1, 3.2
      bare:
        Records never carry numbers; only subtrack section headings do, so leaf pages
        show none
    default: numbered
    why:
      Bare leaves leave most numbered-field pages without numbers, under-delivering the
      request
    answer: numbered
  pdf_editions:
    ask: Should this epic also number structured track PDF editions?
    choices:
      include:
        The pdf-track-editions phase numbers track editions and harmonizes the Section i
        of n kicker
      defer:
        Skip it; -M prints of stored pages already show numbers, and the phase only logs
        a follow-up
    default: include
    why:
      The report keeps it as phase 2 of the same epic so printed editions match stored
      pages
    answer: include
  memory_decision_record:
    ask:
      Add a decisions-web record that track outline headings carry page-local numbers,
      opt-in per field?
    default: false
    memory:
      - decisions
    answer: false
  memory_glossary:
    ask:
      Add a numbering sentence to the Album Track and Album Subtrack glossary strands?
    default: false
    memory:
      - glossary:album-track
      - glossary:album-subtrack
    answer: true
phases:
  - id: numbered-schema-key
    title: Parse, validate, fingerprint, report, and update the numbered field key
    size: medium
    depends_on: []
    description:
      "numbered-schema-key: add the Choices-only numbered key to the record schema,
      fingerprint, schema JSON, the albums update field.set/remove-inverse protocol, and
      the schema docs; the renderer still ignores it."
  - id: numbered-track-render
    title: Render page-local prose-grammar numbers on numbered-field track pages
    size: medium
    depends_on:
      - numbered-schema-key
    description:
      "numbered-track-render: move the prose token grammar into a shared markdown
      module, thread a page-local counter through the track renderer, emit the
      section_numbers page gate and token escape, add the capability and numbered
      goldens, and document the rules."
  - id: plugin-numbered-headings
    title: Teach the Track Card model to classify and de-number numbered headings
    size: medium
    depends_on: []
    description:
      "plugin-numbered-headings: in bob-plugins, add the strict section/record/body
      classifier and the de-number helper, fix jump fragments, Edit Guard labels, member
      rows, and managed keys, and keep bob-articles off track pages."
  - id: plugin-secno-look
    title: Give track section numbers prose's muted hanging look
    size: medium
    depends_on:
      - plugin-numbered-headings
    description:
      "plugin-secno-look: in bob-plugins, wrap the number token in Reading view and Live
      Preview, style it muted and hanging like prose, add the cabinet number column, and
      verify the look with screenshot e2e."
  - id: pdf-track-editions
    title: Number structured track PDF editions with the same tokens
    size: large
    depends_on:
      - numbered-track-render
    description:
      "pdf-track-editions: plan, then number structured track PDF editions through the
      shared helper and harmonize the section kicker, leaving unnumbered editions
      byte-identical."
proposed_by: bbugyi200.apollo.research.86.plan
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-06 16:18:29
status: wip
---

- **PROMPT:**
  [prompts/202612/track_section_numbering.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/track_section_numbering.md)

# Numbered sections on generated track and subtrack pages

## Goal

Generated album track pages (`<album>/tracks/<field>/<ancestors…>/<key>.md`) gain
prose-style section numbers (`1.`, `3.4`, `1.2.1`) on their **generated outline** —
subtrack section headings and member-record headings — when the album opts the field in
with `numbered: true`. The numbers are written into the stored bytes by
`bob albums sync` (the one writer) and styled by bob-ledger-tools exactly like prose's
muted hanging numbers.

This epic implements the consolidated research report
`research:202612/track_section_numbering/track_section_numbering__final.md` (lead
`research.86.final`). Its verdict is **build it**; its recommended design, requirement
adjustments, and rules below are the baseline.

Governing decisions (read and cited):

- `decisions:album-tracks-are-stored-projections` — numbers live in stored bytes written
  only by `bob albums sync`; render-time-only numbering (CSS counters, plugin-only
  decoration) was already rejected.
- `decisions:album-subtracks-nest-by-choice-parent` — the choice outline is the one
  structure; additive schema must be understood by every host before it is written into
  the vault (the reason this epic uses a field-level key that old hosts reject rather
  than an album-level key they silently ignore).
- `decisions:prose-notes-are-owned-prose` — tracks borrow prose's token grammar and look
  only; `bob prose format` never runs on tracks and tracks never gain
  `type: "[[prose]]"`.
- `decisions:bob-cli-releases-ride-a-daily-train` — all bob-cli changes here are
  additive (no `!`); never edit `Cargo.toml` versions or `CHANGELOG.md`.

## Requirement adjustments adopted from the report (called out)

| #   | Adjustment to the request as written                                                                                                                                                                 |
| --- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| A1  | "Sections" means the generated outline only: subtrack section headings and member-record headings. Record-body headings (`### Notes`, projected through `demote_and_neutralize`) are never numbered. |
| A2  | Numbering is opt-in per Choices field (`numbered: true`, default off). Flat catalogs (`eat`, `adventures`, `movies`, status/category fields) stay byte-identical.                                    |
| A3  | Counters are page-local and restart at `1.` on every stored page; a parent chapter's own root records are the unnumbered lede (see DECISION `chapter_lede`).                                         |
| A4  | "Like prose notes" means prose's token grammar and typography, not the prose formatter, its counting semantics, or its ownership rules. Literal digit-leading titles survive untouched.              |
| A5  | The bob-ledger-tools de-number/fragment fix and the deterministic page gate ship before any field is enabled.                                                                                        |
| A6  | No per-page toggle, Track Card button, or write-back. The field key is the only new configuration.                                                                                                   |

## Where the code differs from the report (follow the code)

- **Shared helper location.** `src/native/markdown.rs` is a single-file module, not a
  directory. Put the shared grammar in `src/native/markdown/section_number.rs` declared
  with `mod section_number;` inside `markdown.rs` (Rust's non-`mod.rs` submodule layout)
  and re-export what callers need; do not convert `markdown.rs` into `markdown/mod.rs`.
- **Token-shaped titles (N-T8).** The report says token-shaped titles such as
  `1. Introduction` are escaped but that `1.5 million users` doubling is accepted. The
  code's own grammar treats `1.5 million users` as a token
  (`strip_section_number("1.5 million users").token == Some("1.5")`, asserted in
  `src/native/prose/tests/mod.rs`). This plan therefore uses one rule: on a numbered
  page, any generated outline heading title whose leading text `strip_section_number`
  recognizes gets a backslash before the token's first `.` (`1\. Introduction`,
  `1\.5 million users`). The plugin removes that one escape after stripping, so
  strip-once still recovers the exact source title. Titles such as `9`, `30 Burger`,
  `787 Coffee`, and `2024 taxes` never match and are never touched.
- **Jump fragments.** `trackCardOpenRecordTarget`
  (`plugins/bob-ledger-tools/src/249zg-track-card-ux.js`) builds
  `targetPath + "#" + headingText` and labels from the raw enclosing H2 text, and
  `trackCardMemberRows` (`249ze-track-card-model.js`) exposes raw heading text as row
  titles. The report is right that these must de-number. Its classifier treats any
  heading whose range has a non-track link as a record. A body heading such as
  `### 1. Setup` with a link in its body would then be stripped. That is why the plugin
  phase adds a strict classifier.
- **Golden fixtures.** The report suggests turning `chapter-what.golden.md` into the
  numbered specimen. Instead keep every existing golden byte-identical, as proof that
  off means off. Add new `*-numbered.golden.md` goldens.

## Resolved open questions (report defaults adopted without a decision)

The report lists eight open questions, and a plan may carry at most five decisions.
Questions 1, 3, and 7 are the `chapter_lede`, `leaf_records`, and `pdf_editions`
decisions above. The rest take the report's recommended default here. A reviewer who
wants otherwise can say so in review feedback.

2. **Scope mechanism:** field-level opt-in `numbered: true`, with an absent key meaning
   off. The report's alternative, auto-on for outlined fields, would have old hosts
   rewrite pages unnumbered every night (version-skew churn, already rejected in
   `decisions:album-subtracks-nest-by-choice-parent`). It is kept only as a later
   one-line default flip.
3. **Page gate key:** `section_numbers: true`. It is the same key and meaning prose
   notes use, and it is bob-owned on track pages, so a hand edit trips `Edited`.
4. **Past-H6 fallback:** unnumbered. Bold paragraphs are not outline entries.
5. **Per-choice `numbered: false` and spine/index alignment:** deferred.
6. **Hanging-gutter breakpoint:** start at prose's 46rem container width with a 0.85rem
   gap. Move toward about 54rem only if the look phase's screenshots show wide track
   panes clipping multi-digit tokens.

## Contract shared by every phase

### Schema

- New Choices-field key `numbered` (bool). Authored on any non-Choices field (any value)
  the album schema is invalid (`InvalidFieldOption`, "numbered is only valid for choices
  fields"), mirroring `min`/`max` on non-number fields. Non-bool values fail like other
  bool options.
- Store it as `RecordField.numbered: Option<bool>` (absent ≠ explicit `false`, so
  update-protocol round trips stay exact). The **effective** flag is
  `numbered == Some(true)`: an absent key means off (resolved question 2 below). Keep
  the rule in one small function so a later default flip is a one-line change.
- Allowed on list and single-value Choices fields alike. A list field has only flat leaf
  pages, so only the leaf rule applies to it.
- An un-upgraded bob rejects the key (`reject_unknown_keys`, schema.rs) and holds that
  album. That fail-closed hold is the intended upgrade gate. Never enable a field until
  every host reports `album_track_numbers_v1`.

### Numbering rules (stored bytes)

On a page whose field is effectively numbered:

| Rule | Behavior                                                                                                                                                                                                                                                                                                                                                                 |
| ---- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| N-T1 | Number exactly the headings emitted by `render_section` and `render_member` in `src/native/albums/track_render.rs`. Output of `demote_and_neutralize` (record body headings) is never numbered.                                                                                                                                                                          |
| N-T2 | Token grammar is prose N5 via the shared helper: depth 1 `1.`, deeper `1.1`, `1.1.1`; written `{hashes} {number} {title}` with one space; the number precedes any emoji (`## 1. 📜 Prompt language (macros)`). Number depth = heading level − 1 (H2 → depth 1).                                                                                                          |
| N-T3 | Parent chapter (page has outline children): root own records follow DECISION `chapter_lede` (default: unnumbered lede, no counter consumed). Child sections number `1.`, `2.`, … in outline declaration order, **including empty stubs**. Under a section, its records and then its grandchild sections share one document-order counter (`1.1`, `1.2`, …).              |
| N-T4 | Leaf page: own records follow DECISION `leaf_records` (default: each is a depth-1 section `1.`, `2.`, `3.`). With `leaf_records = bare`, records are never numbered anywhere and only section headings consume numbers.                                                                                                                                                  |
| N-T5 | Counters restart per stored page; a child page never copies its parent's numbers. `TrackBodyCache` keeps caching **unnumbered** chrome-stripped bodies. Numbers are added only where `render_section`/`render_member` build their headings, so one record can carry different numbers on different pages.                                                                |
| N-T6 | Numbers only on real headings H2–H6. The past-H6 bold-paragraph fallback stays unnumbered and consumes no number (resolved question 5).                                                                                                                                                                                                                                  |
| N-T7 | Every page of an effectively numbered field emits `section_numbers: true` (resolved question 4). It goes in the frontmatter immediately before `aliases:`, after `title:` and the optional `summary:`. Pages of other fields omit it.                                                                                                                                    |
| N-T8 | Titles are never rewritten except for the one-backslash token escape described above. It applies to every generated outline heading on a numbered page, numbered or lede, so the plugin's strip-once never eats a real title. Unnumbered pages are never escaped (byte identity).                                                                                        |
| N-T9 | Numbers are a pure function of (choice outline, membership order, effective flag). Re-sync with unchanged inputs is byte-identical. `TRACK_VERSION` stays `1`: `classify_track` treats a valid v1 page whose bytes differ as `Stale`, so old pages refresh in one guarded sync; bumping the version would freeze every page as `Edited`. `classify_orphan` is unchanged. |

### Specimen (the zettel chapter `sase_blog_zettel/tracks/section/what.md`)

```markdown
## Breadth and Depth ← lede: unnumbered own record

…

## Why a TUI?

## 1. 📜 Prompt language (macros) ← was: ## 📜 Prompt language (macros)

[[…/what/macros|↓ Section]] · 6 zettels · 🌱 6 seed

### 1.1 Agent Control Flow

### 1.2 Alternations

### 1.3 Layers of Prompt Management

#### Notes ← body heading: never numbered

### 1.4 Model Alias Pools

…

## 2. 🤖 Agent CLIs

### 2.1 Auto-Retry Agent Failure

…

## 9. 🎮 TUI and Telegram ← empty stub keeps its slot
```

Leaf `…/what/macros.md`: `## 1. Agent Control Flow` … `## 6. The Wait Directive`, with
`### Notes` untouched. Every page of a field without the key stays byte-identical.

### JSON and capability (additive only, no `!`)

- Capability `album_track_numbers_v1` joins both capability arrays
  (`src/native/albums/report.rs` `to_json` and `src/native/albums/sync.rs`). It is added
  in `numbered-track-render`, the phase that makes numbers real.
- `tracks.fields[].numbered: bool` (effective flag) in `AlbumTracksReport::to_json`
  (`src/native/albums/tracks_sync.rs`).
- `RecordField::schema_json` reports `numbered` only when authored, with its authored
  bool.

## Phase details

### Phase `numbered-schema-key` (bob-cli)

1. `src/native/records/schema.rs`: add `"numbered"` to `FIELD_KEYS`; add
   `numbered: Option<bool>` to `RecordField`; parse with the existing optional bool
   helper and enforce Choices-only as in the contract. Update every `RecordField { … }`
   literal (about 47 across `src/`) with `numbered: None`. This is mechanical; keep it
   minimal.
2. `album_schema_fingerprint`: append the authored value (e.g.
   `json!(["numbered", value])`) **only when authored**, as `description` is.
   Fingerprints of schemas without the key stay byte-stable. Add a test beside
   `flat_fingerprint_is_byte_stable_and_parent_changes_it`, and one in `report.rs`
   beside `album_schema_fingerprint_tracks_order_and_semantic_changes`.
3. `RecordField::schema_json`: emit `numbered` only when authored.
4. `bob albums update` (`src/native/albums/update/`):
   - `field.set` accepts `numbered` (bool) in `set` and in `unset`, following the
     existing `suggest` handling in `ops.rs`. The inverse restores the prior authored
     value, or unsets it when it was absent.
   - A `field.remove` inverse restores an authored `numbered` through its follow-up
     `field.set`, alongside required/default/bounds. Undo of a removal must not lose the
     flag.
   - `valid_restore_key_path` (`protocol.rs`) accepts the `numbered` property.
   - A `numbered` set on a non-Choices field refuses through the shared schema
     validation, with a typed diagnostic. `field.add` does not take `numbered`.
5. Tests: schema parse (true/false/absent; non-bool; non-Choices refusal; list Choices
   accepted); fingerprint stability; update protocol set/unset/inverse and remove→undo
   round trip.
6. Docs (read `sase/memory/docs.md` first; run `just docs-check`): `docs/records.md`
   Schema options table gains a `numbered` row. It says the key numbers that field's
   track outline headings, links to the new numbering section added in the next phase
   (or states the rule inline), and tells readers to upgrade every host before writing
   it. The "Updating an album schema" section gains a `field.set` `numbered` example.
7. Gate: `just check` (or `just all`) green. Commit as
   `feat(albums): accept a numbered choices-field key`. No `!`.

The renderer ignores the key in this phase. No capability is advertised yet, so nobody
enables it.

### Phase `numbered-track-render` (bob-cli)

1. **Shared grammar.** Move `SECTION_NUMBER`, `StrippedNumber`, `strip_section_number`,
   and `format_number` from `src/native/prose/sections.rs` into
   `src/native/markdown/section_number.rs` (see "Where the code differs"). Make them
   `pub(crate)`. Add `escape_leading_section_number(title) -> Cow<str>` (the N-T8
   escape) there. Prose imports from the new home. `prose/mod.rs`'s
   `pub(crate) use sections::strip_section_number` keeps working (re-export from the new
   module). All prose tests stay green and unchanged.
2. **Renderer** (`src/native/albums/track_render.rs`):
   - Compute the effective flag once per page from the field and outline.
   - Thread a small counter (e.g. a `SectionCounter` holding `[usize; 8]` with
     `next(depth) -> String` built on the shared `format_number`) through
     `render_own_records` / `render_section` / `render_member`. `TrackRenderCtx` methods
     take `&self`, so pass `&mut SectionCounter` or hold it in a `RefCell`.
   - Extend `heading_at(level, title)` with an optional number, or add a sibling.
     `heading_at` is also used by `demoted_heading` for body headings, which must stay
     unnumbered.
   - Apply N-T3/N-T4/N-T6 with the decisions above. Lede records on a parent page
     consume no counter. Empty stubs consume their slot.
   - Apply the N-T8 escape to every outline heading title on numbered pages only.
   - Emit the N-T7 frontmatter line on numbered pages only.
3. **Reports**: `tracks.fields[].numbered`, plus the `album_track_numbers_v1` capability
   in both arrays.
4. **Goldens and tests** (`tests/fixtures/albums/tracks/`, `UPDATE_TRACK_GOLDENS=1`
   regenerates):
   - Every existing golden (`zettel-memory`, `eat-liked`, `adventures-morning`,
     `chapter-what`, `chapter-macros`) stays **byte-identical**.
   - New `chapter-what-numbered.golden.md` and `chapter-macros-numbered.golden.md`
     reproduce the specimen shape.
   - Unit tests: leaf numbering; parent with lede plus sections plus grandchildren
     (records then grandchild sections share a counter); empty stub keeps its slot;
     entirely empty numbered track (frontmatter gate but no numbered headings); depth-6
     clamp, where the bold fallback is unnumbered and consumes nothing; digit-leading
     titles untouched (`9`, `30 Burger`, `787 Coffee`, `1950s originals`); token-shaped
     titles escaped (`1. Introduction`, `1.5 million users`) and recovered exactly by
     strip-once plus unescape; emoji after number; duplicate titles.
   - Ownership: an existing valid v1 **unnumbered** page classifies `Stale` against its
     numbered render, never `Edited`; rendering twice is byte-identical (`Current`); a
     hand-edited page stays `Edited`; `classify_orphan` is unchanged.
   - Purity: one `TrackBodyCache` shared across the parent chapter and the child leaf
     yields different numbers for the same record and no numbered bytes in cached
     bodies.
   - `tests/cli/albums.rs`: the capability appears; `tracks.fields[].numbered` is
     reported; a numbered field's pages rewrite on sync while other fields' pages stay
     `current`; `numbered` on a text field holds the album with the diagnostic. Also
     update capability assertions in `tests/cli/records.rs` if they pin the full array.
5. **Docs** (`sase/memory/docs.md` route; `just docs-check`): in `docs/records.md`, add
   a "Numbered track sections" subsection under Album subtracks. It covers the rules
   table, the specimen, the `section_numbers: true` page gate, and the note that links
   into generated headings are not durable (link to source records instead). Add a
   Number column to the heading-level table. Add the host-upgrade sentence: "Upgrade
   every host so it reports `album_track_numbers_v1` before writing `numbered:` into a
   vault album." Add the enable procedure from "Rollout" below. Update the capability
   lists in `docs/records.md` and `docs/reference/json-outputs.md`.
6. Gate: `just check` green. Commit as
   `feat(albums): number sections on opted-in track pages`. No `!`.

### Phase `plugin-numbered-headings` (bob-plugins linked repo)

Open the repo with `/sase_repo` (`bob-plugins`) and read its `AGENTS.md`. Edit `src/`
fragments, run `npm run build`, keep each fragment ≤ 1000 lines, and run `npm test`.
When done, run `bob plugins sync`, following its documented refusal procedure and never
forcing on your own. This phase does not need the new bob binary. Build fixtures from
the specimen bytes above, or copy `chapter-what-numbered.golden.md` from bob-cli if it
has landed.

1. **Page gate.** A track page is numbered iff its frontmatter has
   `section_numbers: true`. Add the key to `TRACK_CARD_MANAGED_KEYS`
   (`249ze-track-card-model.js`) so it never shows as an editable property.
2. **Strict 3-way classifier** shared by the model and UX fragments.
   - A heading is a **section** when the first link on the first non-blank line after
     it, at column 0, targets `/tracks/`.
   - It is a **record** when that link targets a non-track record. It carries the `↗`
     meta alias that `render_member_meta` writes.
   - Everything else is a **body** heading. bob writes `\n{heading}\n\n{meta}`, so the
     meta link sits at heading line +
   2. Existing row membership and jump climbing semantics stay as they are today. The
      strict kind decides only stripping and numbering.
3. **De-number helper** `trackCardDenumber(text)`. Strip at most one leading token with
   prose's exact regex (`^(\d{1,3}\.|\d{1,3}(?:\.\d{1,3})+\.?)(?:[ \t]+|$)`), then turn
   a leading `\d{1,3}\.` that bob escaped back into the plain token. Apply it only when
   the page gate is on **and** the heading is a section or record. Body headings and
   every heading on unnumbered pages pass through untouched, so `## 2.0 Architecture` on
   an unnumbered page is never eaten.
4. **Fix consumers:** `trackCardOpenRecordTarget` fragments (`linkText`) and
   `label`/`heading`, and Edit Guard labels, use de-numbered titles.
   `trackCardMemberRows` rows expose `title` (de-numbered) plus a new `number` (the
   token or `null`). Their `titleKey`/occurrence logic uses the de-numbered title. The
   Records cabinet (`241te-plugin-cabinet-track-records.js`) shows de-numbered titles.
5. **Schema Card** (`241w-plugin-album-schema-model.js`): a field with `numbered: true`
   shows a read-only `numbered` bit beside `suggest`. It adds no toggle (A6). Confirm
   the schema model tolerates the key.
6. **Confirm bob-articles stays off track pages.** Its `section_numbers` reader
   (`020-article-core.js`) and the prose note card must stay scoped to prose notes. Add
   a test that a `type: [[track]]` page with `section_numbers: true` gets no prose look
   or card.
7. Tests: unit tests for the classifier and de-number helper, covering numbered
   section/record/lede/body headings, escaped token titles, and unnumbered pages that
   keep raw text. Cover fragment and label construction on numbered records and on
   unnumbered `### Notes`. Extend the track UI e2e
   (`scripts/obsidian-track-ui-e2e*.cjs`) with a numbered fixture page for the
   open-record command and the Edit Guard label.
8. Docs: `docs/track-card.md` gains the strip rule and the page gate. Run
   `npm run docs:check`.
9. Commit in bob-plugins (`feat(ledger-tools): de-number numbered track headings`), then
   run `bob plugins sync`.

### Phase `plugin-secno-look` (bob-plugins linked repo)

Same repo rules as above. Make the number quiet and the title keep its weight. Copy
prose's `.bob-secno` treatment from `plugins/bob-articles/styles.css` and its
Reading/Live Preview wrapping (`025-article-look.js`, `035-plugin-look.js`) into
bob-ledger-tools. Plugins do not share code, so copy the pattern instead of importing
it.

1. **Reading view:** a markdown post-processor on numbered track pages wraps the leading
   token of section and record headings in `<span class="bob-track-secno">`. It maps
   headings by line through `getSectionInfo` to the strict classifier from the previous
   phase. It is idempotent, never touches body headings, and leaves the emoji at the
   title edge.
2. **Live Preview:** a CM6 `Decoration.mark` over the same token range on classified
   heading lines of numbered pages only.
3. **CSS** (`.bob-track-secno`): `var(--text-muted)`, `var(--font-normal)`,
   `tabular-nums`. On wide Reading panes the number hangs in the left margin (container
   query; breakpoint and gap per resolved question 8). It sits inline on narrow panes,
   in Live Preview, and in print (`@media print` static fallback, as prose does).
4. **Records cabinet:** a muted, tabular number column from
   `trackCardMemberRows().number`. Titles, links, and aria labels use the de-numbered
   title.
5. **Validation:** add a look e2e (pattern: `scripts/obsidian-*-look-e2e.cjs`, run under
   `xvfb-run`). Capture fresh screenshots of the specimen page in light and dark, wide
   and narrow panes, 200% zoom, and print preview. Assert computed styles (muted color,
   normal weight, tabular-nums, hanging position on wide panes), that no multi-digit
   token clips, and that the span unwraps cleanly when the plugin unloads. Start at
   prose's 46rem / 0.85rem, and move toward 54rem only if the screenshots show clipping,
   and say so in the commit message.
6. Docs: `docs/track-card.md` look section; `npm run docs:check`.
7. Commit (`feat(ledger-tools): hang track section numbers like prose`), then run
   `bob plugins sync`.

### Phase `pdf-track-editions` (bob-cli; large — plan before implementing)

> [!decision] pdf_editions = defer Implement nothing. Record a `PROPOSED FOLLOW-UP:`
> note on this phase's bead describing the work below, then close the phase.

With `pdf_editions = include`: structured track PDF editions
(`src/native/highlights_ref/note_snapshot/album_projection.rs` and `serialize.rs`)
scoped to an effectively numbered field emit the same page-local tokens via the shared
`section_number` helper, under the same lede/leaf/past-H6 rules and decisions. A track
edition prints with the same numbers as its stored page. Harmonize
`assign_group_kickers`' `Section i of n` kicker so it does not contradict the heading
number. Editions of unnumbered fields and whole-album editions stay byte-identical, and
existing PDF/snapshot goldens stay green. The stored-page `-M` print already works,
because the Lua `has_manual_number` gate (`src/native/highlights_ref/create.rs`)
suppresses pandoc renumbering on self-numbered documents. Add a test that pins that
behavior for a numbered track page. Commit as `feat(albums): number track PDF editions`.
No `!`.

## Memory (only if the reviewer turns these on)

The `numbered-track-render` worker handles both of these after its code commit, through
`/sase_memory_write`. No existing memory claim becomes false, so both default off.

> [!decision] memory_decision_record Add an accepted decisions strand. Generated track
> outline headings (subtrack sections and member records) carry page-local,
> prose-grammar numbers, opt-in per Choices field with `numbered: true`. Record-body
> headings and unopted fields never number, and `TRACK_VERSION` stays 1. It cites the
> research report, the rejected alternatives (render-time counters, always-on,
> album-level key, schema-global addresses), and the landing commits.

> [!decision] memory_glossary Add one sentence to each of the `glossary:album-track` and
> `glossary:album-subtrack` strands. Album Track: a numbered field numbers its section
> and record headings page-locally. Album Subtrack: a numbered chapter's sections read
> `1.`, `2.`, … after an unnumbered lede of its own records.

## Rollout (after the epic; not a phase)

bob-cli ships only through the daily release train. Phase agents cannot wait for every
host to upgrade, so enabling is a manual step for Bryan, documented in
`docs/records.md`:

1. Confirm the plugin phases are deployed (`bob plugins sync` ran).
2. Confirm athena, apollo, and mac each report `album_track_numbers_v1` in
   `bob albums list -f json` capabilities.
3. Add `numbered: true` under `record.fields.section` in the `sase_blog_zettel` album
   note.
4. Preview with `bob albums sync -d`. Expect only the `section` field's pages to change,
   all as `stale` rewrites and none `edited`. Then run the guarded `bob albums sync`.

The final phase to land states these steps in its summary.

## Acceptance (epic)

- **Outline:** numbered leaf; parent with lede, sections, and grandchildren; empty stub
  keeps its slot; entirely empty track; invalid outline still holds the field.
- **Ownership:** old valid v1 pages classify `Stale`, never `Edited`; edited pages stay
  protected; a second sync is byte-identical; orphan recognition is unchanged.
- **Off means off:** every non-opted field and album stays byte-identical, and the
  existing goldens are unchanged.
- **Titles:** digit-leading titles untouched; token-shaped titles escaped; emoji after
  the number; duplicates; strip-once plus unescape recovers the exact source title.
- **Plugin:** fragment jumps and Edit Guard labels de-numbered on numbered records;
  unnumbered `### Notes` untouched; no stripping on unnumbered pages; hanging-number
  geometry verified wide and narrow, in both themes, at zoom, and in print; clean unwrap
  on unload.
- **Purity:** numbers stay invariant under record edits that don't change membership
  order; no numbered bytes leak from `TrackBodyCache`.
- **Release:** additive only, with no `!`, no version edits, and no `CHANGELOG.md`
  edits.

## Follow-ups (out of scope)

- `tracks.items[].number` JSON and a Tracks-cabinet number column.
- A `§ 1.4` status-bar readout on track pages, like prose's.
- Per-choice `numbered: false` and spine/index alignment (resolved question 6).
- A Schema Card toggle for `numbered` (A6 keeps v1 configuration hand-edited or through
  `bob albums update` `field.set`).
