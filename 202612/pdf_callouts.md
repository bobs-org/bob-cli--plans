---
tier: epic
title: Callouts print as tinted, iconed, page-breakable boxes in ref PDFs
goal: 'Obsidian and GitHub callouts (`> [!type] Title`) print in every Markdown-born
  `bob ref create` PDF — generic Markdown, `-M` plain notes, and vault-note snapshots
  — as one consistent, beautiful box style that breaks cleanly across pages, keeps
  all content, and needs no new TeX packages on athena or the Mac.

  '
decisions:
  alert_semantics:
    ask: Which convention should color `important` and `caution` callouts?
    choices:
      github: important prints purple, caution red; GitHub's five-step severity ladder
        survives
      obsidian: important prints teal like tip, caution amber like warning; matches
        Obsidian
    default: github
    why: Agent-written refs use GitHub alerts, where the five names mean five severities
    answer: github
  decision_record:
    ask: Add a decisions-web record for this callout design (framed boxes, no new
      TeX packages)?
    memory:
    - decisions
    default: false
    answer: false
phases:
- id: engine
  title: Shared callout engine on the generic Markdown route
  depends_on: []
  size: medium
  description: 'engine: add the callouts module (Lua filter, TeX header, header-line
    separation), wire it into the generic and `-M` render paths and the saved-source
    catalog pass, with tests, gallery review, and docs.'
- id: snapshot
  title: Vault-note snapshots adopt the shared callout renderer
  depends_on:
  - engine
  size: medium
  description: 'snapshot: fix the snapshot callout header parser, serialize titles
    with their inline formatting, route snapshot callouts through the shared renderer,
    and retire the unbreakable minipage box.'
proposed_by: bbugyi200.athena.1jj
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-03 11:32:01
status: wip
bead_id: bob-cli-tt
---

- **PROMPT:** [prompts/202612/pdf_callouts.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/pdf_callouts.md)
- **BEAD:** [bob-cli-tt](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-tt/README.md)

# Plan: Callouts print as tinted, iconed, page-breakable boxes in ref PDFs

## Why the `[!note]` box did not render

The screenshot's PDF came from the generic Markdown route (`bob ref create file.md`, ref
type `chat`). That route reads Markdown with pandoc's `markdown+autolink_bare_uris`
reader (`code_catalog::MARKDOWN_PANDOC_READER`), which has no callout concept:
`> [!note] Nothing can page you yet` parses as a plain `BlockQuote` whose paragraph
starts with the literal `Str "[!note]"`, and pandoc prints it as an indented LaTeX
`quote`. None of the generic route's Lua filters (`table_layout`, `code_catalog`,
`image_guard`, `PANDOC_CODE_BREAK_FILTER`, `return_links`, glyph fallback) handles
callouts; the code-break filter only styles `.listen` divs.

Pandoc's own `alerts` extension is not a fix: it exists only for the commonmark/gfm
readers (and is off for `markdown` even on the Mac's pandoc 3.11), it knows only
GitHub's five names, and it has no custom titles, fold markers, or custom types.

There is a second, structural problem: pandoc's `markdown` reader will not let a list,
heading, or nested blockquote interrupt a paragraph. So the very common

```markdown
> [!warning]
>
> - first
> - second
```

parses as one run-on paragraph (`[!warning] - first - second`). A Lua filter cannot
recover the list from that AST, so the header line must be separated from its body
before pandoc reads the source.

Vault-note snapshots already parse callouts in Rust (`note_snapshot/obsidian.rs`) and
print them through `note.lua` as `BobCallout`, but that box is weak: one blue rule for
every kind, no default title, an unbreakable `minipage` (a callout taller than the
remaining page runs off the bottom), titles flattened to plain text (`plain_inlines`),
fold markers leaking into titles (`[!mail]- Re: x` gives the title `- Re: x`), and kinds
containing `_` rejected.

## The design (both phases implement it)

### What counts as a callout

A blockquote is a callout when the first thing on its first line is `[!kind]`:

```markdown
> [!kind] default title [!kind] Custom _title_ title keeps inline Markdown (code,
> emphasis, links) [!kind]- Folded title `+` / `-` fold markers are accepted and ignored
> [!kind|meta] Title `|metadata` is accepted and ignored Body lines are ordinary
> Markdown: paragraphs, lists, code, tables, images, headings, and nested `> > [!kind]`
> callouts.
```

- `kind` is `[A-Za-z0-9_-]+`, case-insensitive (`[!NOTE]` and `[!note]` are the same).
- The title is the rest of the first line. The body starts on the next line, exactly as
  in Obsidian and GitHub.
- A title-only callout (no body) prints as a one-row banner.
- Not a callout: the marker is not the first inline of the quote's first line, it is
  inside inline code or emphasis, or it is a link (`[!x](url)`). Plain blockquotes print
  unchanged.
- Folding never hides content: a PDF cannot fold, and a reading copy must keep every
  word, so `-` and `+` both print open.

### Kinds, tones, and icons

Seven tones. The blue, red, and green rules reuse Bob's existing hues (`3B6EA8` listen
card / `BobNextWip`, `B4443C` `BobBlocked`, `2E7D4F` `BobDone`). Every title ink is at
least 5.6:1 against its fill (WCAG AA for small bold text).

| Tone   | Rule     | Fill     | Title ink |
| ------ | -------- | -------- | --------- |
| Blue   | `3B6EA8` | `EEF3FA` | `2F5E96`  |
| Teal   | `1F8A8A` | `EBF6F6` | `146B6A`  |
| Green  | `2E7D4F` | `EDF6F0` | `23613D`  |
| Amber  | `C27C0E` | `FCF4E4` | `8A5600`  |
| Red    | `B4443C` | `FBEFEE` | `9A3129`  |
| Purple | `7A55B3` | `F4F0FA` | `5F3F94`  |
| Gray   | `8C959F` | `F4F5F7` | `57606A`  |

| Kinds (aliases)                                | Tone      | Icon                   |
| ---------------------------------------------- | --------- | ---------------------- |
| `note`                                         | Blue      | pencil                 |
| `info`                                         | Blue      | circled i              |
| `todo`                                         | Blue      | circled check          |
| `abstract`, `summary`, `tldr`                  | Teal      | clipboard lines        |
| `tip`, `hint`                                  | Teal      | light bulb             |
| `important`                                    | see below | speech bubble with `!` |
| `success`, `check`, `done`                     | Green     | check mark             |
| `question`, `help`, `faq`                      | Amber     | circled `?`            |
| `warning`, `attention`                         | Amber     | triangle with `!`      |
| `caution`                                      | see below | see below              |
| `danger`, `error`                              | Red       | octagon with `!`       |
| `failure`, `fail`, `missing`                   | Red       | circled x              |
| `bug`                                          | Red       | bug                    |
| `example`                                      | Purple    | bulleted list          |
| `quote`, `cite`                                | Gray      | quotation marks        |
| anything else (`agent`, `mail`, `projects`, …) | Gray      | small dot              |

> [!decision] alert_semantics = github `important` prints Purple with the speech-bubble
> icon, and `caution` prints Red with the octagon icon, as on GitHub (NOTE < TIP <
> IMPORTANT < WARNING < CAUTION).

> [!decision] alert_semantics = obsidian `important` prints Teal with the speech-bubble
> icon (Obsidian's tip family), and `caution` prints Amber with the triangle icon
> (Obsidian's warning family).

Default title: the kind as the author wrote it, first letter upper-case and the rest
lower-case, with `-` and `_` shown as spaces (`[!NOTE]` → "Note", `[!mail-sent]` → "Mail
sent"). Two acronym overrides: `tldr` → "TL;DR", `faq` → "FAQ".

### How a callout looks

Validated with real renders on athena (pandoc 3.1.11, Debian TeX Live) and the Mac
(pandoc 3.11, BasicTeX 2026). The recipe is in the appendix.

- Full text width. A 2.5pt left rule in the tone's rule color, a full-height tint in the
  tone's fill, and square corners, matching the existing listen card.
- Padding: 7pt top and bottom, 10pt left of the text (after the rule), 10pt right.
- Title row: a 1em icon drawn in the title ink, a 0.5em gap, then the title in the sans
  face, bold, `\small`, in the title ink. The first body line sits about 3pt below the
  title row.
- Body: the document's own serif face, size, ink, and paragraph spacing. It is reading
  text, not a caption.
- `\medskip` above and below a top-level box. A box starts only when at least four lines
  fit on the page, and the title row never ends a page on its own.
- Page breaks: the body splits across pages, and every fragment repeats the rule and
  tint. Nothing runs into the bottom margin.
- Nested callouts sit inside the parent's padding, separated like a paragraph, with no
  doubled `\medskip`.

### Content inside the box

- Code blocks wrap with the existing fvextra `Highlighting` setup. Code-catalog anchors
  (`\BobCodeAnchor`) keep working, so `bob ref code` pages stay correct.
- Lists, images (bounded by the box width), tables, and Mermaid figures all work. A long
  table splits across pages; its header row does not repeat.
- Footnotes inside a callout print at the foot of the page (`\makesavenoteenv`). Without
  it they would be silently lost, as the prototype showed.
- A heading inside a callout prints as a bold sans subhead inside the box, the title's
  face at body size. It keeps its id as a link target and is never numbered and never
  listed in the Contents or bookmarks. A real `\section` inside a box would renumber the
  document and break the lone-H1 logic in `PANDOC_CODE_BREAK_FILTER`.
- Same-document links into a callout keep resolving.

### The text layer stays clean

Icons are TikZ paths only (like the snapshot status glyphs), so they never enter the PDF
text layer. `pdftotext` of a callout yields its title line, then its body, with no
`[!kind]` marker and no icon glyphs. The highlight extraction used by `bob ref scan`
sees only real words.

### Non-goals

- Plain (non-callout) blockquote styling, and the listen card, are unchanged.
- PDF, PDF URL, arXiv, Spotify, and web-article routes are unchanged: they pass through
  or are printed by the browser engine. The meeting dossier profile is unchanged.
- No backfill of existing library PDFs, no new CLI flags or config, and no Obsidian
  callout CSS read at render time.
- No new TeX packages. `tcolorbox` (with `pdfcol` and `tikzfill`) would give rounded
  corners but is missing from the Mac's BasicTeX. Requiring it would break every
  Markdown render there until a manual `tlmgr` install, so the design uses `framed`,
  which pandoc's template already requires.

### Known limitations (documented, not fixed)

- An escaped `\[!note]` still opens a callout, because pandoc's AST cannot tell it from
  `[!note]`. To print the marker literally, wrap it in inline code or emphasis.
- A nested callout taller than a page cannot split; only the outermost box splits (a
  `framed` limitation).

## Architecture

New module `src/native/highlights_ref/callouts.rs`, registered in
`highlights_ref/mod.rs`, owning three things.

1. `FILTER: &str = include_str!("callouts.lua")` is the shared pandoc Lua filter.
   - For LaTeX output it turns each callout `BlockQuote` into a flat block sequence:
     `RawBlock \begin{BobCallout}{<Tone>}{<icon>}`, then a `Plain` holding
     `\BobCalloutTitleBegin{}` + title inlines + `\BobCalloutTitleEnd{}`, then the body
     blocks, then `RawBlock \end{BobCallout}`.
   - Header split: the first block must be a `Para` or `Plain` whose first inline is a
     `Str` starting with `[!`. Accumulate `Str` and `Space` until the closing `]`,
     because metadata may contain spaces. Then parse kind, optional `|meta`, and
     optional fold marker. The title is the remainder of that `Str` plus the inlines
     before the first `SoftBreak` or `LineBreak`, trimmed of edge spaces. Inlines after
     the break become a leading body `Para`, followed by the remaining blocks.
   - Only tone and icon names from the fixed table are ever interpolated into TeX.
     Author text stays AST, so pandoc escapes it.
   - Nested quotes work because pandoc applies `BlockQuote` bottom-up.
   - Body `Header` blocks become subheads: a `Plain` with an empty id-carrying `Span` (a
     link target) and `\BobCalloutHeadBegin{}` / `\BobCalloutHeadEnd{}` raw wrappers.
2. `HEADER_INCLUDES: &str = include_str!("callouts.tex")` holds the palette, icons,
   `BobCallout` environment, and title/subhead macros. See the appendix.
3. `pub(crate) fn separate_callout_headers(markdown: &str) -> Cow<'_, str>` inserts one
   blank quote line after every callout header line whose next line continues the same
   quote with content.
   - Rules: skip YAML front matter. Track fenced code (backtick and tilde, at top level
     and inside quotes, closing when the quote ends) and never rewrite inside it. A
     header is a line with up to 3 leading spaces, one or more `>` markers (each with an
     optional single space, spaces allowed between markers), then `[!kind…]`.
   - A header must open its quote: the previous line's quote depth is lower, or the
     previous line is blank or absent.
   - Insert the header's own `>` prefix (trailing space trimmed), keeping the source's
     line endings (LF or CRLF), only when the next line has depth ≥ the header's and is
     non-blank at that depth. Lazy continuation lines are left alone; the Lua split
     handles them.
   - Return `Cow::Borrowed` when nothing changes. The function is idempotent.

It is a deterministic render projection, like the Lua filters. The preserved `source.md`
keeps the author's bytes (`decisions:reference-sources-are-preserved-write-once`). The
code catalog stays render-time (`decisions:code-copy-reads-render-time-catalog`), and
the projection never changes code bytes: it only inserts blank quote lines outside
fences. Every pandoc pass that reads a Markdown-route source must apply the same
projection so catalogs and PDFs agree.

## Phase `engine`: shared engine on the generic Markdown route

1. Add the `callouts` module, `callouts.lua`, and `callouts.tex`, starting from the
   appendix recipe. Implement the kind table, default titles, header split, subheads,
   and `separate_callout_headers` exactly as designed above. Settle the final tone and
   icon table per `alert_semantics`.
2. Wiring (`create.rs`):
   - `RenderFilters` gains `callouts: PathBuf`, and `write_render_filters` writes
     `callouts.lua`.
   - `render_temp_pdf_from` passes it as the first `--lua-filter`, before
     `table_layout`, so every later filter sees ordinary blocks.
   - Append `super::callouts::HEADER_INCLUDES` to that route's `header-includes` list.
   - Do not add it to the snapshot route yet: `note_snapshot/note.tex` still defines
     `BobCallout` until phase `snapshot`.
   - `meet_route` builds `RenderFilters` but uses its own profile; leave it unchanged.
3. `freeze_markdown_source` writes `separate_callout_headers(markdown)` to the frozen
   file. Confirm every caller is covered: Markdown create, `-f overwrite` of a Markdown
   file, and `-M` plain notes. The diagrams pass reads the same frozen file.
   `plan.source_markdown` and the source store keep the original bytes.
4. `ref_library/attach.rs::record_source_catalog` applies the same projection to valid
   UTF-8 bytes for the `markdown`, `plain_note`, and `attached` routes before pandoc
   reads them.
5. `render_tex.rs`: add `footnotehyper.sty` (tlmgr `footnotehyper`) to
   `RENDER_TEX_PACKAGES`, and note `framed.sty` as also used by bob's callout header.
   Include `callouts::HEADER_INCLUDES` in `header_packages_are_all_declared`. Both hosts
   already have every package (verified 2026-12-03).
6. Tests:
   - Rust unit tests for `separate_callout_headers`: list, heading, and nested-quote
     bodies; title-only; lazy continuation; marker not first; marker inside a fenced
     block, inside a quoted fence, and in front matter; CRLF; idempotence; unchanged
     input stays borrowed.
   - Real-pandoc filter tests (skip without pandoc, following
     `table_layout.rs::skip_pandoc`) running `-f MARKDOWN_PANDOC_READER -t latex` with
     `callouts.lua`. Cases:
     - a synthetic version of the screenshot (title on the header line, body on the next
       lines, no `[!` left in the output);
     - default titles, GitHub upper-case, acronym titles;
     - fold markers and `|meta`;
     - an unknown kind (Gray, dot icon, "Agent");
     - a title with inline code and emphasis;
     - nested callouts;
     - a heading inside a callout (subhead with `\hypertarget`, no `\section`);
     - a plain blockquote (`\begin{quote}`);
     - a marker inside inline code (plain quote).
   - Update any existing test that pins the generic filter order or `header-includes`.
   - A gated (pandoc + xelatex) real render of a synthetic gallery fixture through the
     production generic chain, for example via the `render_temp_pdf` test helper.
     Assert:
     - it renders;
     - `pdftotext` shows titles and bodies and never `[!`;
     - a long callout spans two pages;
     - footnote text inside a callout is present;
     - a table and a code block inside callouts are present.
   - Fixtures must be synthetic; never copy vault content into the repo.
7. Visual review: render the gallery fixture (every kind, a title-only banner, nested,
   long and page-crossing, code, table, list, image, footnote, heading) through the
   production route. Inspect pages with `pdftoppm -png` against "How a callout looks".
   Repeat best-effort on the Mac over `ssh mac` when it is online (see the tailnet
   memory note), since it runs pandoc 3.11 with BasicTeX.
8. Docs (read the `docs.md` memory note first):
   - Add a `## Callouts` section to `docs/highlights-create.md` covering syntax, the
     kinds table, print behavior, content support, and the known limitations.
   - Update the Prerequisites package sentence to mention `framed` and `footnotehyper`.
   - Add one sentence to the `bob ref create` long help's Output paragraph (callouts
     print as tinted boxes; folds print open).
   - Run `just docs-gen` if help feeds generated docs, then `just docs-check`.
9. Gate: `just all` (fmt, lint, test). Commit as `feat(ref): …`, with no `Cargo.toml`
   version or `CHANGELOG.md` edits (`decisions:bob-cli-releases-ride-a-daily-train`).

## Phase `snapshot`: vault-note snapshots adopt the shared renderer

1. Change `note_snapshot/obsidian.rs::parse_callout_header`:
   - accept `_` in kinds;
   - drop `|metadata`;
   - strip a `+` or `-` fold marker before the title;
   - keep kinds lower-case. Add tests, including `[!mail]- Re: x` → kind `mail`, title
     `Re: x`.
2. `note_snapshot/serialize.rs`: serialize `Block::Callout` as
   `::: {.callout kind="…"}`. Add an optional first child `::: {.callout-title}` holding
   `render_inlines(title)` (code, emphasis, links, and chips survive), omitted when the
   author gave no title, instead of the lossy `title` attribute built with
   `plain_inlines`. Update serializer and profile tests that pin the old shape.
3. Extend `callouts.lua` with a `Div` handler that emits the same sequence for:
   - `Div.callout` with a `kind` attribute and an optional `Div.callout-title` first
     child;
   - pandoc-native alert divs (class `note`, `tip`, `important`, `warning`, or `caution`
     whose first child is `Div.title`). The snapshot reader `commonmark_x` enables
     `+alerts` on both hosts; require the `title` child so unrelated `.note` divs are
     untouched.
4. Snapshot render (`note_snapshot/profile.rs`):
   - add `--lua-filter callouts.lua` immediately before `note.lua`;
   - append `callouts::HEADER_INCLUDES` to its `header-includes`;
   - delete the `classes["callout"]` branch from `note.lua`;
   - delete `BobCallout`, `\BobCalloutTitleBegin`, and `\BobCalloutTitleEnd` from
     `note.tex`. Body blocks reach `note.lua` as ordinary siblings, so task rows, chips,
     wikilinks, and Bob catalog rewrites (`bob.rs`) inside callouts keep their snapshot
     styling. In this route the title uses Inter SemiBold (`\sffamily\bfseries`) and the
     body Source Serif.
5. Bob catalog callouts (`[!projects]`, `[!notebooks]`, `[!records]`, `[!albums]`,
   `[!areas]`) and custom kinds (`agent`, `mail`, `mail-sent`) print in the Gray tone
   with their titles. The catalog logic is unchanged.
6. Tests:
   - Update `profile.rs` assertions for the new `\begin{BobCallout}{Tone}{icon}` form.
   - Add a gated real snapshot render of a synthetic vault note with a callout taller
     than a page. It must now split across pages, where the minipage overflowed.
   - Cover a `[!mail]-` callout with a formatted title, a nested callout, and a catalog
     callout.
   - Visual review as in phase `engine`, for snapshot fonts.
7. Docs: in `docs/highlights-create.md`, state that vault-note snapshots print callouts
   with the same style, and make the `## Callouts` section say it covers both routes.
   Then run `just docs-check`.
8. Memory: the decision record below, only if approved.
9. Gate: `just all`, then commit as `feat(ref): …`, as in phase `engine`.

> [!decision] decision_record Use `/sase_memory_write` to add one `decisions` strand,
> for example `pdf-callouts-are-framed-boxes`.
>
> - Claim: Markdown callouts print through one shared renderer as `framed`, tinted,
>   iconed boxes that split across pages; folds print open; no TeX package beyond what
>   pandoc's template already needs.
> - Why: the Mac's BasicTeX lacks `tcolorbox`/`pdfcol`/`tikzfill` (verified 2026-12-03),
>   and the snapshot `minipage` overflowed pages.
> - Cost: square corners; nested boxes cannot split; tables inside callouts do not
>   repeat headers.
> - Reopens when every render host ships `tcolorbox`.
>
> Cite this epic's commits as evidence, then run `sase memory init`.

## Appendix: validated TeX recipe

Prototype header used for the renders above. Adopt it, then polish only against the
visual spec. Icons are 1em glyphs on a 0.84em-wide grid, with the stroke color taken
from the current tone.

```latex
\usepackage{framed}
\usepackage{needspace}
\usepackage{tikz}
% Mirror pandoc's own choice so a later template load is a no-op on 3.1 and 3.11.
\IfFileExists{footnotehyper.sty}{\usepackage{footnotehyper}}{\usepackage{footnote}}
\definecolor{BobCalloutBlueRule}{HTML}{3B6EA8}\definecolor{BobCalloutBlueFill}{HTML}{EEF3FA}\definecolor{BobCalloutBlueInk}{HTML}{2F5E96}
% … Teal, Green, Amber, Red, Purple, Gray from the tone table …
\makeatletter
\newlength{\BobCalloutOuterParskip}
\newcount\BobCalloutDepth
\def\BobCalloutTone{Blue}
\tikzset{bobcalloutglyph/.style={line width=0.75pt,line cap=round,line join=round,
  color=BobCallout\BobCalloutTone Ink,x=1em,y=1em,baseline=-0.12em}}
\newcommand{\BobCalloutIconnote}{\tikz[bobcalloutglyph]{\draw (0.1,-0.05)--(0.1,0.13)--(0.6,0.63)--(0.78,0.45)--(0.28,-0.05)--cycle; \draw(0.5,0.53)--(0.68,0.35);}}
\newcommand{\BobCalloutIconinfo}{\tikz[bobcalloutglyph]{\draw (0.42,0.3) circle (0.4); \draw (0.42,0.12)--(0.42,0.32); \fill (0.42,0.47) circle (0.05);}}
\newcommand{\BobCalloutIcontodo}{\tikz[bobcalloutglyph]{\draw (0.42,0.3) circle (0.4); \draw (0.25,0.3)--(0.37,0.18)--(0.6,0.42);}}
\newcommand{\BobCalloutIconabstract}{\tikz[bobcalloutglyph]{\draw (0.08,-0.08) rectangle (0.76,0.68); \draw (0.24,0.46)--(0.6,0.46); \draw (0.24,0.3)--(0.6,0.3); \draw (0.24,0.14)--(0.48,0.14);}}
\newcommand{\BobCalloutIcontip}{\tikz[bobcalloutglyph]{\draw (0.28,0.03)--(0.56,0.03); \draw (0.32,-0.1)--(0.52,-0.1); \draw (0.29,0.15) .. controls (0.29,0.3) and (0.1,0.36) .. (0.1,0.5) .. controls (0.1,0.86) and (0.74,0.86) .. (0.74,0.5) .. controls (0.74,0.36) and (0.55,0.3) .. (0.55,0.15) -- cycle;}}
\newcommand{\BobCalloutIconimportant}{\tikz[bobcalloutglyph]{\draw (0.02,0.7)--(0.82,0.7)--(0.82,0.12)--(0.38,0.12)--(0.16,-0.08)--(0.16,0.12)--(0.02,0.12)--cycle; \draw (0.42,0.36)--(0.42,0.55); \fill (0.42,0.23) circle (0.045);}}
\newcommand{\BobCalloutIconsuccess}{\tikz[bobcalloutglyph]{\draw (0.06,0.3)--(0.32,0.04)--(0.8,0.56);}}
\newcommand{\BobCalloutIconquestion}{\tikz[bobcalloutglyph]{\draw (0.42,0.3) circle (0.4); \draw (0.29,0.42) .. controls (0.29,0.56) and (0.55,0.56) .. (0.55,0.42) .. controls (0.55,0.32) and (0.42,0.32) .. (0.42,0.2); \fill (0.42,0.08) circle (0.045);}}
\newcommand{\BobCalloutIconwarning}{\tikz[bobcalloutglyph]{\draw (0.42,0.72)--(0.84,-0.04)--(0,-0.04)--cycle; \draw (0.42,0.2)--(0.42,0.43); \fill (0.42,0.07) circle (0.045);}}
\newcommand{\BobCalloutIcondanger}{\tikz[bobcalloutglyph]{\draw (0.25,-0.1)--(0.59,-0.1)--(0.83,0.14)--(0.83,0.48)--(0.59,0.72)--(0.25,0.72)--(0.01,0.48)--(0.01,0.14)--cycle; \draw (0.42,0.25)--(0.42,0.47); \fill (0.42,0.11) circle (0.045);}}
\newcommand{\BobCalloutIconfailure}{\tikz[bobcalloutglyph]{\draw (0.42,0.3) circle (0.4); \draw (0.27,0.15)--(0.57,0.45); \draw (0.27,0.45)--(0.57,0.15);}}
\newcommand{\BobCalloutIconbug}{\tikz[bobcalloutglyph]{\draw (0.42,0.24) ellipse (0.22 and 0.32); \draw (0.42,0.56)--(0.42,-0.08); \draw (0.2,0.32)--(0.02,0.4); \draw (0.64,0.32)--(0.82,0.4); \draw (0.2,0.12)--(0.02,0.04); \draw (0.64,0.12)--(0.82,0.04); \draw (0.32,0.6)--(0.24,0.72); \draw (0.52,0.6)--(0.6,0.72);}}
\newcommand{\BobCalloutIconexample}{\tikz[bobcalloutglyph]{\fill (0.08,0.6) circle(0.05); \fill (0.08,0.3) circle(0.05); \fill (0.08,0.0) circle(0.05); \draw (0.25,0.6)--(0.8,0.6); \draw (0.25,0.3)--(0.8,0.3); \draw (0.25,0)--(0.8,0);}}
\newcommand{\BobCalloutIconquote}{\tikz[bobcalloutglyph]{\fill (0.2,0.42) circle (0.14); \draw[line width=1pt] (0.32,0.45) .. controls (0.32,0.2) .. (0.12,0.04); \fill (0.6,0.42) circle (0.14); \draw[line width=1pt] (0.72,0.45) .. controls (0.72,0.2) .. (0.52,0.04);}}
\newcommand{\BobCalloutIconcustom}{\tikz[bobcalloutglyph]{\fill (0.42,0.3) circle (0.16);}}
% framed calls \FrameCommand on every page fragment: rule + tint each time.
\newcommand{\BobCalloutFrame}[1]{{\color{BobCallout\BobCalloutTone Rule}\vrule width 2.5pt}%
  {\setlength{\fboxsep}{7pt}\colorbox{BobCallout\BobCalloutTone Fill}{\hspace{3pt}#1\hspace{3pt}}}}
\newenvironment{BobCallout}[2]{%
  \setlength{\BobCalloutOuterParskip}{\parskip}%
  \def\BobCalloutTone{#1}\def\BobCalloutIconName{#2}%
  \let\FrameCommand\BobCalloutFrame
  \par
  \ifnum\BobCalloutDepth=0 \addvspace{\medskipamount}\needspace{4\baselineskip}\fi
  \advance\BobCalloutDepth by 1
  \MakeFramed{\advance\hsize-\width \FrameRestore}%
  \setlength{\parskip}{\BobCalloutOuterParskip}%
}{%
  \par\unskip\endMakeFramed\par
  \ifnum\BobCalloutDepth=1 \addvspace{\medskipamount}\fi
}
\newcommand{\BobCalloutTitleBegin}{\par\noindent\bgroup\sffamily\bfseries\small
  \color{BobCallout\BobCalloutTone Ink}\csname BobCalloutIcon\BobCalloutIconName\endcsname\hspace{0.5em}}
\newcommand{\BobCalloutTitleEnd}{\egroup\par\nopagebreak[4]\vspace{-0.4\parskip}}
% \BobCalloutHeadBegin/End: same face as the title at body size, no icon.
\makeatother
\makesavenoteenv{BobCallout}
```

Prototype findings to keep:

- Without `\makesavenoteenv`, footnotes inside a box are silently lost.
- Loading plain `footnote` when pandoc later loads `footnotehyper` fails with
  `\savenotes already defined`; the `\IfFileExists` line above avoids it.
- A 70-row `longtable` inside a box splits across pages.
- A `minipage` inside `\MakeFramed` would defeat page breaking, so pad through the frame
  command instead.

## After release

Existing PDFs are not backfilled. Once the release train ships this, Bryan can re-render
the healthchecks reference from its original Markdown with
`bob ref create <file.md> -f overwrite`. It keeps the note, stem, and reading task.
