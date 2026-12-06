---
tier: tale
title: Number structured track PDF editions with stored-page tokens
goal:
  Opted-in track PDFs match stored-page section numbers while other editions retain
  their output.
size: medium
proposed_by: bbugyi200.apollo.bob-cli-va.5
proposed_with: codex/gpt-6-astra
bead: bob-cli-va.5
create_time: 2026-12-06 18:34:37
status: wip
---

- **PARENT:**
  [202612/track_section_numbering.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/track_section_numbering.md)
- **BEAD:**
  [bob-cli-va.5](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-va/bob-cli-va.5.md)

# Number structured track PDF editions with stored-page tokens

Implement the remaining PDF scope of phase `bob-cli-va.5` from
`plan:202612/track_section_numbering.md`. A structured track edition for a Choices field
with `numbered: true` must print the same section and record numbers as its stored track
page. Its Contents labels must agree with its headings. Other fields, whole-album
editions, and standalone record editions retain their existing output.

## Scope, evidence, and governing decisions

This is one bounded implementation for a single coding agent. The assigned phase has no
previous-work notes or recorded unfinished implementation. The prerequisites have
landed: `e49923cd` adds the schema key and `RecordField::is_numbered()`, and `230c837f`
adds stored-page numbers plus the shared grammar in
`src/native/markdown/section_number.rs`. Inspection of `album_projection.rs`, `view.rs`,
and `serialize.rs` confirms that structured editions do not yet carry section numbers.
Recheck this evidence on the implementation checkout before editing.

The parent epic's choices are final: `chapter_lede = lede`, `leaf_records = numbered`,
and `pdf_editions = include`. Do not re-ask them. The authorized glossary work has
already landed and belongs to another phase; this implementation changes no memory
notes.

Governing decisions:

- `decisions:album-subtracks-nest-by-choice-parent`: use the existing choice outline,
  record membership, and document order for both pages and editions.
- `decisions:album-tracks-are-stored-projections`: `bob albums sync` remains the sole
  writer of stored tracks. Structured PDF generation continues to read source records;
  generated page text is only its route marker.
- `decisions:prose-notes-are-owned-prose`: share the numbering grammar without invoking
  the prose formatter or changing track ownership or note types.
- `decisions:bob-cli-releases-ride-a-daily-train`: this is additive. Do not edit package
  versions or `CHANGELOG.md`, and do not introduce a release step.

Limit the change to Rust track/PDF projection and serialization, their tests, and new
fixtures where useful. No plugin work, vault edits, rollout, CLI switches, capability
changes, PDF typography redesign, or new public JSON fields are needed.

## Contract

The flag comes from the resolved album field, via `field.is_numbered()`. Do not infer it
from a stored page's possibly stale `section_numbers` frontmatter or text.

- Each track page/edition starts a fresh sequence. Depth one is `1.`, `2.`, etc.; deeper
  tokens are `1.1`, `1.2.1`, using the existing shared `format_number`.
- A parent track's direct records form an unnumbered lede and consume no slots. A leaf
  track numbers all direct records at depth one, including compact and bare PDF rows.
  List-valued Choices fields have leaf tracks and follow this rule.
- Child sections consume slots in declaration order. Within a section, its direct
  records come first and its child sections continue the same next-depth sequence.
- Empty sections reserve the slots they occupy in the stored page. PDFs keep their
  existing omission of empty sections; visible numbers may therefore have gaps. Match
  the stored renderer's early return for an entirely empty subtree: its section consumes
  one slot, but its suppressed descendants do not consume slots.
- Compute numbers before `-S` selection and empty-group pruning. Filtering retains each
  surviving entry's number, including the contribution of omitted ancestor records and
  preceding siblings. It must not reclassify a parent as a leaf.
- Apply the stored-page H6 limit by logical outline depth, not the PDF's clamped heading
  level. Source sections at group depth `d` have stored H`d+2` and number depth `d+1`;
  their records have stored H`d+3` and number depth `d+2`. Anything beyond stored H6
  receives no token and consumes no slot. Preserve the existing PDF layout/clamping for
  these entries.
- Never number record-body headings, field labels, subgroup labels, the masthead, or
  descriptions. Keep canonical choice values, record routes, raw titles, anchors, link
  targets, and source metadata independent of display numbers.
- Token-shaped source titles remain literal: a numbered record titled `1. Introduction`
  visibly reads `1. 1. Introduction`; a lede with that title visibly reads
  `1. Introduction`. Bare digit-leading titles and emoji also survive. The stored-page
  escape is Markdown syntax, not literal PDF text.

## Implementation

### 1. Share the counter and assign tokens from the unfiltered track model

Move the existing private `SectionCounter` from `src/native/albums/track_render.rs` into
`src/native/markdown/section_number.rs`, exposing only crate-local construction and
`next(depth)`. Update the track renderer to import it. Keep its reset and formatting
behavior unchanged; callers continue to guard the H6 cutoff. This small extraction
shares the counter as well as the token grammar and must leave all existing stored-page
goldens byte-identical.

In `src/native/highlights_ref/note_snapshot/album_projection.rs`, extend the resolved
`TrackEditionScope` with the effective flag and a page-local token lookup. Build the
lookup in or immediately after `resolve_track_scope`, while the complete canonical
`direct_members` and `groups` are available. Walk the existing `AlbumEditionGroup` tree
in stored-page order, with records before child groups, using one counter for the whole
page. Use `group.count == 0` to honor the stored empty-subtree stop. Key groups by
choice value within the scoped field and records by the existing canonical route
convention; reuse `relative_member_route` where the model carries `.md` paths. Do not
key by titles or projected vector indices.

Initialize parent lede entries without tokens and leaf entries at depth one. Skip lookup
allocation/work when the field is off. Apply the resulting tokens when building
projected records and groups, after filtering if convenient, but never derive counters
from `project_groups`' pruned output or `selected_indices`.

### 2. Carry presentation numbers without changing identity

Add an internal optional `section_number: Option<String>` to `EditionRecord` and
`EditionGroup` in `src/native/highlights_ref/note_snapshot/view.rs`. Initialize all
other construction sites to `None`. Populate it only for numbered track editions. Leave
`title`, `label`, `value`, anchor identities, and record routes unchanged.

In `serialize.rs`, use one small presentation helper to combine an optional token with
the raw title/label. Use it consistently for group headings, record headings,
root-record Contents entries, nested group Contents entries, and leaf Contents entries.
Feed that plain display text through the existing `Inline::Text` pipeline exactly once.
`escape_text` already escapes ASCII punctuation: do not first run
`escape_leading_section_number` on the typed title, which would print an unwanted
backslash after another round of escaping. Preserve raw labels on source links and
ordinary body references.

No token parsing or stripping belongs in the structured pipeline. The heading AST
continues to supply PDF bookmarks with the same display text and stable explicit
anchors. The default note-profile TeX already suppresses automatic numbering; do not
turn Pandoc numbering on or add a second numbering mechanism.

### 3. Remove conflicting ordinal kickers only for numbered tracks

Leave `assign_group_kickers`' existing behavior intact for whole albums and unnumbered
tracks. For numbered tracks, use the inclusive record tally alone at the top level
(`2 zettels`), and retain the existing ancestor breadcrumb where applicable followed by
the tally (`Macros › 1 zettels`). Remove `Section i of n` and nested `i of n` from this
branch. These ordinals count visible group siblings and can disagree with heading tokens
after records, empty sections, or `-S`. Preserve the existing pluralization and
breadcrumb eligibility conventions.

## Verification

Use deterministic source fixtures and existing helpers in `album_projection.rs`
(`nested_files`, `rendered_track_page`, `try_project_fixture_with_sections`) to test
observable output. Compare structured numbers against numbers emitted by the real stored
renderer; do not merely assert the new lookup against itself. Compare corresponding
entries by record route or section choice, accounting for Markdown escaping and
intentionally omitted empty PDF sections. Keep existing golden files unchanged and add
numbered fixtures if they make the contract easier to review.

Cover the following with a compact set of fixtures/tests:

1. Parent lede, several direct section records, then a grandchild section sharing their
   counter, plus a later sibling. Include an empty section before an occupied one and a
   branch whose descendants are entirely empty. Check source-page token parity and the
   absence of misleading kicker ordinals.
2. Parent and child leaf editions independently restart numbering; flat and list Choices
   leaf editions number all their full, compact, and bare records. An empty numbered
   track does not invent headings.
3. `-S` selection of a later sibling or grandchild retains its full-page token,
   including counters consumed by filtered-out direct ancestor records. The existing
   leaf `-S` refusal remains unchanged.
4. Logical stored H6 and past-H6 cases stay in parity even though PDF headings are
   clamped. Body headings such as `Notes` and `1. Setup` remain untouched.
5. Token-shaped and digit-leading titles (`1. Introduction`, `1.5 million users`, `9`,
   `30 Burger`, `787 Coffee`, `2024 taxes`), emoji, and duplicate titles print literally
   without leaked escapes. Include a token-shaped lede title. Ensure title/anchor
   identity and raw source-link labels remain stable.
6. A specimen with at least six records exercises Contents; headings and all Contents
   labels carry matching numbers and unchanged link targets. Repeated projection is
   deterministic. An authoritative numbered schema works with stale unnumbered stored
   text, and an off schema ignores a stale page gate.
7. Existing unnumbered snapshot/album/record/stored-track goldens remain exact. Check
   absent and explicit-false flags. Whole-album and record editions of an opted-in field
   still do not gain display numbers. Schema input changes may legitimately alter source
   digests, so do not mistake that for display changes.

Add a numbered track Pandoc-to-TeX test alongside the existing note-profile tests in
`src/native/highlights_ref/note_snapshot/profile.rs`, using a projection fixture from
the behavior above. Verify numbered headings and Contents labels, preserved
anchors/bookmark-producing headers, an unnumbered lede/body heading, literal titles, and
no second automatic numbering pass. Use existing dependency checks and report any
skipped tool-dependent verification accurately.

Pin the stored-page `-M` route separately. Add a regression beside
`section_numbering_self_numbered_doc_prints_author_numbers_only` in
`src/native/highlights_ref/create.rs`, feeding a real numbered track golden through the
existing `section_latex`/`PANDOC_CODE_BREAK_FILTER` harness with numbering requested.
Assert the generated tokens appear once and Pandoc does not add numbers to lede or body
headings; Contents and labels survive. Keep the existing CLI `track_plain_*` coverage
green. If a CLI routing gap remains, extend `tests/cli/highlights/album_create.rs` with
a numbered `-M` fixture rather than changing the plain route unnecessarily.

Run focused suites first, adapting filters to existing test names:

```sh
cargo test --lib native::albums::tracks::render::tests
cargo test --lib native::markdown::section_number::tests
cargo test --lib native::prose::
cargo test --lib native::highlights_ref::note_snapshot::album_projection::tests
cargo test --lib native::highlights_ref::note_snapshot::profile::tests
cargo test --lib section_numbering_
cargo test --test cli highlights::album_create
cargo fmt --all
just check
```

Use `/sase_monitor` for long verification, including prepared final completion if
appropriate; do not end a turn with a live command. Inspect changed fixtures and the
final diff. A full PDF smoke test may reuse the existing guarded real-create test; the
essential new assertion is content parity, not merely PDF file creation.

## Completion and phase boundaries

Record verification on `bob-cli-va.5`. Before closing, run
`sase bead epic-symbols bob-cli-va.5` and resolve any leftovers or re-key them to a
still-open appropriate bead. There were no entries at planning time; recheck. After
implementing and verifying the entire scope, close only this phase with
`sase bead close bob-cli-va.5 --note "<verified behavior and checks>"`. Never close
`bob-cli-va` or another ancestor. Honor any host-managed tale association without
manually changing the assigned phase's status.

Record discovered out-of-scope work only as
`sase bead note bob-cli-va.5 'PROPOSED FOLLOW-UP: <summary — evidence>'`; create no
beads. If a check fails identically on the clean base, record that evidence and any
existing tracking bead, then complete this phase per the worker instructions. Use
`/sase_final` for host finalization with the implementation commit subject
`feat(albums): number track PDF editions` (no `!`).

The completion report should remind Bryan that enabling the field remains a manual
post-epic action: deploy the plugin phases, verify `album_track_numbers_v1` on
athena/apollo/mac, enable the intended field, preview `bob albums sync -d`, then run the
guarded sync. This phase does not perform those rollout steps.
