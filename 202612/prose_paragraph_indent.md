---
tier: tale
title: Book-style paragraph indents for prose notes in Bob Prose
goal:
  Prose notes show first-line indents on body paragraphs in Live Preview and Reading
  view as display-only paint, with no Markdown, formatter, or bob-cli change.
size: medium
decisions:
  paragraph_rule:
    ask:
      Should a paragraph indent only when it directly follows another body paragraph
      (book convention)?
    choices:
      book:
        First paragraph after a heading, callout, list, code, figure, or TODO stays
        flush
      indent_all:
        Every eligible body paragraph indents, including the first after a heading
    default: book
    why:
      Typographic standard that three of four researchers chose; flipping later is a
      one-line change
    answer: book
  joined_marker:
    ask:
      Ship the quiet joined soft-break marker on paragraph continuation lines in Live
      Preview in v1?
    default: true
    why:
      The screenshot incident was an invisible soft break, which an indent alone cannot
      reveal
    answer: true
  reading_compaction:
    ask:
      Remove the gap between indented paragraphs in Reading view (true book style) in
      v1?
    default: false
    why:
      Keeps v1 to the requested indent and avoids a Live Preview versus Reading
      divergence
    answer: false
  indent_size:
    ask: What first-line indent should --bob-prose-indent default to?
    choices:
      medium: 1.5em, about one line of the 1.65 leading
      wide: 2em, a more pronounced indent
      narrow: 1em, the minimum classic indent
    default: medium
    why:
      Within Butterick's range and near one line of leading; the CSS variable makes
      tuning trivial
    answer: medium
  decision_record:
    ask:
      Add a decisions strand recording that a prose paragraph is a blank-line Markdown
      paragraph and the indent is paint-only?
    memory:
      - decisions
    default: false
    answer: false
proposed_by: bbugyi200.athena.research.6e.plan
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-11 20:10:50
status: wip
---

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                                                                    | Why                                                                                                                                                                                |
| ------------ | ------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| derives-from | research:202612/prose_paragraph_indent_rendering/prose_paragraph_indent_rendering__final.md | Consolidated research verdict (BUILD) and design for display-only first-line paragraph indents in Bob Prose; this plan adopts its recommended solution and requirement adjustments |

<!-- sase:links:end -->

# Book-style paragraph indents for prose notes (Bob Prose plugin)

## Goal

Complete `~/bob/bob.md` → `^render-indent-para-prose` ("Start rendering indented
paragraphs in prose notes!"). Prose notes (`type: "[[prose]]"` and legacy `[[article]]`)
get a first-line indent on body paragraphs in Live Preview and in Reading view. This is
pure render-time paint in the **bob-plugins** linked repo, plugin `plugins/bob-articles`
(Bob Prose, currently 0.6.1). It changes no Markdown bytes and does not touch bob-cli.

The design is the recommended solution of research report
`research:202612/prose_paragraph_indent_rendering/prose_paragraph_indent_rendering__final.md`,
together with its requirement adjustments. Those are taken as the baseline here and are
not reopened. The report's most important open questions are this plan's `decisions:`.
The rest are under "Settled defaults" below.

Governing decisions:

- `decisions:prose-notes-are-owned-prose`: formatting stays inside the note type, and
  bob never changes words. A CSS indent is layout paint.
- `decisions:cabinets-absorb-catalogs-at-render-time`: painting over the stored bytes at
  render time is the house pattern.
- `decisions:task-block-anatomy`: its "clients draw from bob's classification" rule
  exists because split-brain _writers_ corrupted bytes. This classifier is display-only
  and plugin-local, so the worst case is a wrong indent, never corruption. A local
  classifier is therefore acceptable for v1, and its vectors are shaped so they can be
  promoted to bob-cli later.
- `decisions:bob-cli-releases-ride-a-daily-train`: not involved, since nothing in
  bob-cli changes. Never edit bob-cli `Cargo.toml` or `CHANGELOG.md`.

## Settled defaults (report open questions beyond the five-decision cap)

The plan format allows at most five decisions. The report's three lower-impact open
questions take its recommended defaults here. Bryan can override any of them in plan
review feedback.

- **S1. No settings UI.** Bob Prose gets no paragraph-style setting. The only knob is
  `--bob-prose-indent`: set it to `0` in a CSS snippet to turn the indent off. Two live
  prose notes do not justify a setting.
- **S2. Trail lines use sase.sh `tools/blog_import`'s strict `ZETTEL_RE`.** The pattern
  is `^\s*→\s*\[\[[^\]\n]+\]\]\s*$`, not the looser `^\s*→(\s|$)`. All 71 trail lines in
  the current draft match it. This gives publish parity: Obsidian skips over exactly the
  lines the published post drops.
- **S3. The published sase.sh post is not indented.** On mobile-width web columns the
  convention is paragraph gaps, not indents, and that post belongs to a different
  project. Nothing is filed for it.

## Requirements (adopted from the report)

1. **Paragraph = blank-line-separated Markdown paragraph.** Single newlines, hard
   breaks, and soft wraps never start a new indent. "One Enter = new paragraph" is a
   separate proposal and is out of scope.
2. **Indent rule:** follows `paragraph_rule`. Under `book`, a paragraph indents only
   when the previous non-transparent flow block is also an eligible body paragraph. The
   note's first paragraph and the first paragraph after a heading, callout, list, code
   block, figure, or `TODO` stub stay flush.
3. **Eligibility:** only top-level body paragraphs. Excluded: frontmatter, ATX and
   setext headings (including a paragraph that a following `===` or `---` line turns
   into a setext heading before save), lists and their lazy continuations, quotes and
   callouts (including `> [!summary]`), fenced code (backtick and tilde, including
   fences that contain blank lines or fake paragraphs), 4-space or tab indented code,
   `$$` math blocks, tables, thematic breaks, footnote definitions (and their indented
   continuations), `%% … %%` comments, HTML blocks and comments, embed- or image-only
   blocks (figures), trail lines (settled default S2), and blocks whose whole text is
   exactly `TODO`. Inline emphasis, links, code spans, and footnote references inside a
   paragraph do not disqualify it. If a region is uncertain, leave it unindented.
4. **Transparency:** trail-only blocks, footnote definitions, and comments are skipped
   when deciding whether a paragraph follows a paragraph. This matches the published
   post, where trail lines vanish. `TODO` stubs and figures are not transparent; they
   break the run.
5. **Surfaces:** Live Preview and Reading view, plus hover popovers and PDF export
   wherever the post-processor classes reach. **Source mode stays raw.** Notes that are
   not prose are untouched, as are prose sections inside area or project notes, the
   record pane, and Ledger Tools' Prose Card. Painting is gated by the note's own
   frontmatter and by the existing `.bob-article` scope class.
6. **Spacing unchanged in v1** unless `reading_compaction` is on. Live Preview blank
   lines always keep full height, because collapsing them desyncs the vim
   relative-number gutter and the caret.
7. **Joined marker** (only if `joined_marker` is on): a quiet, informational mark on the
   continuation lines of a multi-line body paragraph in Live Preview only. It must cause
   no layout shift and must not look like an error. A deliberately hard-wrapped
   paragraph legitimately shows it.
8. **One CSS custom property, `--bob-prose-indent`** (default per `indent_size`) on
   `.bob-article`. Indent with `text-indent`, never `each-line`, `hanging`, padding, or
   margins. Add no settings UI (settled default S1).
9. **Passive paint:** classification is local, synchronous JS. It spawns no `bob`
   subprocess, makes no vault writes, and does zero work in editors for notes that are
   not prose. It must **not** depend on the bob outline snapshot, `articleOutlines`,
   `articleLookGeneration`, or the stale-hint machinery. It also works on mobile: the
   plugin is not desktop-only, and no part of this feature needs bob.
10. **Negative requirements:** 4-space-indented lines still render as code. The
    `bob prose format` contract, the formatter, and extract/inline are unchanged. No
    vault files are edited, and no leading spaces or `&nbsp;` are added to any note. Do
    not touch `~/bob/bob.md`; Bryan closes the task.

## Where the code differs from the report (verified against bob-plugins `master`)

- **Fixtures are synthetic, not copies of the real note.** The report asks for snapshot
  fixtures built from `sase_blog_contents.md` (both HEAD and vault commit `3f9519079`).
  bob-plugins is a **public** GitHub repo, and that essay is an unpublished draft.
  Existing fixtures follow the same rule: for example,
  `scripts/fixtures/note-cards/prose-with-title.md` is a 15-line synthetic note. So:
  - Commit two short synthetic fixtures that copy the real note's _shape_ (trail lines
    between paragraphs, a trail line lazily inside a paragraph, `TODO` stubs, footnote
    definitions, a `[!summary]` callout, and the screenshot's single-newline "two
    paragraphs").
  - Check the live note only with an **uncommitted** local run (step 7).
- **The gate cannot ride the section-number machinery.**
  - `articleCreateSecnoExtension` only rebuilds when the bob-outline generation changes.
  - `articleRenderReadingSecnos` returns early when no outline is cached.
  - The paragraph look therefore needs its own ViewPlugin and its own post-processor.
    Both are gated by
    `articleHasArticleType(<frontmatter of the view's or ctx's file>)`.
  - When a note gains or loses the prose type, `articleRefreshViewClasses` (it already
    runs on `metadataCache` `changed`) must also re-evaluate the paragraph ViewPlugin.
    An empty `dispatch({})` on that path's CM views, as `articleRefreshSecnoViews` does,
    is enough.
- **Fragments are listed explicitly in `src/fragments.json`.** New fragments must be
  added there in source order, and each must stay at or below 1000 lines. Pure helpers
  are exported through `src/050-exports.js` `helpers` for tests.

## Implementation

All paths are relative to the bob-plugins repo root. Open it with `/sase_repo`
(`sase repo open bob-plugins`). Read its `AGENTS.md` first, then run `npm ci`.

### 1. Classifier: `plugins/bob-articles/src/026-paragraph-roles.js`

This is a pure function with no Obsidian or CodeMirror dependencies:

```js
articleParagraphRoles(text, (options = {})); // -> Map<lineIndex0, role>
```

- **Roles:** `indent`, `flush`, `joined`, `trail`, `figure`. Lines with no role are
  never painted.
  - `indent` and `flush` mark the **first physical line** of an eligible body paragraph.
  - `joined` marks each later line of a body paragraph (either kind).
  - `trail` marks a `ZETTEL_RE` line, whether standalone or lazily inside a paragraph.
  - `figure` marks an embed- or image-only block.
- **Normalization:** accept CRLF and a leading BOM. Line indices are 0-based over the
  whole file, frontmatter included, so `index + 1` equals the editor line number. Reuse
  `articleSplitText` from `020-article-core.js` if it fits.
- **Pass 1, block grouping.**
  - Skip a leading `---` frontmatter block.
  - Track backtick and tilde fences (by fence length), `$$` math, `%%` comments, and
    HTML comment and block regions.
  - Group the remaining lines into blocks, using the exclusion list in requirement 3.
  - Lists swallow lazy continuation lines. A quote line starting with `>` swallows lazy
    lines.
  - A paragraph followed by an `===` or `---` line is a setext heading.
  - A thematic break that does not follow a paragraph is a break.
  - Indented code needs a blank line before it (or must follow a non-paragraph block). A
    4-space line directly after a paragraph line is a lazy continuation, per CommonMark.
- **Pass 2, roles.** Walk the blocks with previous-block context, applying
  `paragraph_rule`, transparency (requirement 4), and the `TODO` and figure exclusions.
  - Keep the rule switch in one named constant or function, so flipping between `book`
    and `indent_all` is a one-line change.
  - Define `ARTICLE_ZETTEL_RE` with the exact regex from settled default S2. Add a
    comment naming sase.sh `tools/blog_import` as the coupled consumer.
- **No fixed look-behind and no early exit on long fences or lists.** The scan is linear
  over the whole document.

### 2. Live Preview: `plugins/bob-articles/src/036-plugin-paragraphs.js`

- **ViewPlugin.** Add `articleCreateParagraphExtension()`, returning a ViewPlugin.
  Register it from `articleSetupLook()` next to the secno extension, keeping
  `ArticlePrec` handling consistent.
  - On construction: compute `isProse` for the view (`articlePathForCmView` plus
    frontmatter). For notes that are not prose, store `ArticleDecoration.none` and do
    nothing else.
  - On `docChanged`, or when `isProse` flips: reclassify the whole document. Build the
    result with `ArticleRangeSetBuilder`, adding
    `ArticleDecoration.line({ class: "bob-prose-indent" })` at the start of each
    `indent` line. If `joined_marker` is on, also add
    `ArticleDecoration.line({ class: "bob-prose-joined" })` at each `joined` line.
  - Put the range computation in a pure, exported helper,
    `articleParagraphLineDecorations(text)` returning `[{ line, from, className }]`, so
    it can be unit-tested without CodeMirror.
- **Gate refresh.** Extend the prose-type refresh path, the code in
  `articleRefreshViewClasses` or one called from it. When a view's prose status changes,
  nudge that view's CM editor so the plugin re-evaluates `isProse`.
- **Failure.** Errors degrade to `Decoration.none`, never a throw.

### 3. Reading view (same fragment)

- **Post-processor.** Register `articleRenderReadingParagraphs(el, ctx)` as its own
  `registerMarkdownPostProcessor` in `articleSetupLook()`. It is independent of
  `articleRenderReadingSecnos`.
  - Gate on the `ctx.sourcePath` file's frontmatter being prose.
  - Call `ctx.getSectionInfo(el)`. Without section info (some embeds and hovers), leave
    the block flush.
  - Classify `info.text` once per distinct text, using a small memo keyed on the text
    string.
  - If the role at `info.lineStart` is `indent`, add `bob-prose-indent` to `el`'s
    top-level `<p>` (or to `el` itself when it is the `<p>`).
- **No callback state.** Keep no "previous paragraph" state across callbacks, since
  rendering is chunked.
- **Stale-role hazard.** Obsidian re-renders only the sections whose source changed. A
  paragraph whose _predecessor_ changes can keep a stale class. For example, inserting a
  paragraph above turns the next paragraph from `flush` into `indent`.
  - Keep a per-path signature of the last indent line set.
  - When the post-processor sees a new signature for a path, schedule one debounced
    `previewMode.rerender(true)` for that path's Reading views. Follow the
    `articleRefreshReadingViews` precedent.
  - Guard against loops, so the same signature never triggers twice.
- **Teardown.** Clear the timers and memo in `articleTeardownLook()`.

### 4. CSS: `plugins/bob-articles/styles.css`

- `.bob-article { --bob-prose-indent: <indent_size>; }`
- Live Preview only:
  `.bob-article .markdown-source-view.mod-cm6.is-live-preview .cm-line.bob-prose-indent { text-indent: var(--bob-prose-indent); }`.
  Source mode (no `is-live-preview`) stays raw.
- Rendered:
  `.bob-article .markdown-rendered p.bob-prose-indent { text-indent: var(--bob-prose-indent); }`.
  This also covers print, so make sure the existing `@media print` block does not undo
  it.
- If `joined_marker` is on: a faint dotted mark for
  `.is-live-preview .cm-line.bob-prose-joined`, in `--text-faint`, drawn in the left
  gutter or margin. It must not move the text column, must not fight Obsidian's or the
  theme's own `.cm-line` pseudo-elements, and must work in light and dark themes.
- If `reading_compaction` is on: in Reading view only, drop the paragraph's top margin
  before `p.bob-prose-indent`. Otherwise add no spacing rules.

### 5. Tests

- **Vectors: `scripts/fixtures/prose_paragraph_roles/vectors.json`.** Use a
  `{ name, text, roles: { "<line1>": "<role>" } }` shape so the vectors can be promoted
  to bob-cli later. Cover:
  - note-first paragraph; paragraph→paragraph; heading→paragraph; `[!summary]`→paragraph
  - a trail-only block between paragraphs (transparent); a trail line lazily inside a
    paragraph
  - footnote definitions (transparent); a `TODO` stub between paragraphs (breaks the
    run)
  - fences containing blank lines and fake paragraphs, tilde fences, an unclosed fence
  - `$$` math; `%%` and HTML comments; setext `===` and `---` after a paragraph; a
    thematic break
  - list lazy continuation; quote lazy continuation; tables; an embed-only figure;
    4-space code after a blank line versus a 4-space lazy continuation
  - multi-line joined paragraphs; CRLF; BOM; frontmatter offsets; an empty document
- **Synthetic draft-shaped fixtures.** Add
  `scripts/fixtures/prose_paragraph_roles/draft-shaped.md` plus
  `soft-break-incident.md`. Their expected roles go in the vectors, or in a sibling
  expectations JSON. The incident fixture must show the screenshot shape: the "second
  paragraph" line is `joined`, not `flush` or `indent`.
- **Unit test: `scripts/test-bob-articles-paragraphs.cjs`.** Register it in
  `package.json` `test:unit`. It loads `plugins/bob-articles/main.js` with the same
  obsidian and codemirror stubs as `scripts/test-bob-articles.cjs`; extract a small
  shared stub helper if that is cleaner. It covers:
  - the vectors
  - `articleParagraphLineDecorations`, including the joined classes per `joined_marker`
  - the post-processor's tagging with fake `el` and `ctx`, including missing section
    info, non-prose `sourcePath`, and memo reuse
  - the rerender signature: it fires once per change and never loops
  - the gate: notes that are not prose get no decorations and no classify call
- **Extend the CSS-presence test** in `scripts/test-bob-articles.cjs`:
  - `--bob-prose-indent`, `text-indent: var(--bob-prose-indent)`, and the
    `is-live-preview` scoping are present
  - the joined rule is present only if `joined_marker` is on
  - no `each-line` or `hanging`, and no padding-based paragraph indent
- **Perf: `scripts/test-bob-articles-paragraphs-performance.cjs`.** Register it in
  `test:perf`. A 5,000-line synthetic prose document (mixed paragraphs, trails, fences,
  lists) must classify and build decorations within a per-update budget. Follow the
  budget style of `scripts/test-editor-update-cpu-performance.cjs`.
- **Real Obsidian e2e: `scripts/obsidian-prose-paragraphs-e2e.cjs`.** Add
  `npm run test:e2e:prose-paragraphs`. Use the shared scratch lifecycle
  (`scripts/e2e-scratch.cjs`, `docs/develop/validation.md` "Real Obsidian runner
  scratch") and an offline `--self-test` covered by a unit test, as the existing runners
  do. Run it under `xvfb-run -a`. It checks:
  - **Live Preview:** indented paragraph lines carry the class and a nonzero computed
    `text-indent`. Trail, list, code, and heading lines do not. The caret sits at column
    0 of an indented line. Vim `j`/`k` and relative line numbers are unchanged.
    Indentation does not flicker when the caret enters a line.
  - **Source mode:** shows no indent.
  - **Reading view:** the class lands on `p` inside the `.el-p` wrappers.
  - **Stale-role case:** insert a paragraph above, switch to Reading, and the next
    paragraph flips to indented.
  - **Joined marker:** present, without moving the text.
  - **Other notes:** a note that is not prose is untouched.
  - **Unchanged files:** note file hashes do not change.
  - **Breadth:** light and dark themes, and a narrow pane.
  - Save screenshots, and review them.
  - If the caret check fails with `text-indent` on `.cm-line`, the fallback is to skip
    the indent on `.cm-active` lines only. Record that choice in the docs.

### 6. Docs and version

- **`docs/bob-articles.md`.** Add a "Paragraph look" section covering:
  - the Markdown-paragraph rule, the book (or indent-all) rule, the exclusions and
    transparency
  - the joined marker (if `joined_marker` is on)
  - overriding `--bob-prose-indent` (set it to `0` in a snippet to disable)
  - the `ZETTEL_RE` coupling with sase.sh `tools/blog_import`: a change on either side
    is a known update to the other
  - the Obsidian version the e2e ran on, as the tested boundary (the manifest floor is
    1.8.7)
- **`docs/develop/validation.md`.** Add one entry for the new e2e runner.
- **Version.** Bump `plugins/bob-articles/manifest.json` from `0.6.1` to `0.7.0`. Run
  `npm run docs:gen` so the generated facts table follows the bump.
- **No bob-cli edits.** `docs/prose.md` stays accurate as written.

### 7. Build, verify, ship

1. Run `npm run build`. It regenerates `plugins/bob-articles/main.js`; never hand-edit
   it.
2. Run `npm test`, `npm run validate`, `npm run docs:check`, and
   `npm run test:e2e:prose-paragraphs`. All must pass.
3. Check the live note with an uncommitted run. Use a throwaway node one-off outside the
   repo that requires the built plugin's `helpers` (stubs as in the tests).
   - Classify `~/bob/sase_blog_contents.md`. Under `book`, the indent lines are **12 and
     159 only**, and all 71 strict-`ZETTEL_RE` trail lines are `trail`.
   - Classify the screenshot-era text from
     `git -C ~/bob show 3f9519079:sase_blog_contents.md`. Line 158 is `flush` and line
     159 is `joined`.
   - Record the counts in the commit message. Commit none of that text.
4. Run `bob plugins sync`. Follow bob-plugins `AGENTS.md` exactly if sync refuses an
   overwrite: never pass `-F` on your own.
5. Confirm that Bob Prose 0.7.0 reports `synced`.
6. **Memory: `decision_record`.**
   - If it is on, record the rule after shipping as one new `decisions` strand (for
     example `decisions:prose-paragraphs-are-markdown-paragraphs`). Use
     `/sase_memory_write`. The strand says a prose paragraph is a blank-line Markdown
     paragraph, the indent is paint-only, and soft breaks show as joined. Cite this plan
     and the bob-plugins commit as evidence.
   - If it is off, follow `/sase_memory_write`'s "Declined Changes" rule and make no
     memory edits.

## Acceptance criteria

- In Live Preview and in Reading view, `sase_blog_contents.md` shows indents only on
  eligible paragraphs (lines 12 and 159 under `book`).
- Trail lines, `TODO` stubs, headings, the `[!summary]` callout, footnotes, lists, and
  code stay flush. Source mode is raw.
- Notes that are not prose, prose sections in area or project notes, and Ledger Tools'
  Prose Card are visually unchanged.
- No vault file bytes change. 4-space-indented code still renders as code.
- All `npm test`, `validate`, `docs:check`, and e2e checks pass.
- Bob Prose 0.7.0 is deployed and synced.

## Follow-ups (out of scope for this plan; do not implement)

- sase repo `tools/blog_import`: warn when a published paragraph contains a soft break
  that is not a trail line (a different project).
- "Enter starts a paragraph" ergonomics in prose notes. This needs vim `o` care; live
  with the indent and joined marker first.
- Promote the `→` outline trails to nested lists (a vault-content choice for Bryan).
- Reading and export spacing compaction (if `reading_compaction` is off).
- Promote the classifier and vectors to bob-cli only if bob gains a consumer, for
  example a `joined-lines` prose finding or PDF parity for note snapshots.
- An optional bob-cli test pinning the tab-led-line-as-paragraph classification
  accident.
