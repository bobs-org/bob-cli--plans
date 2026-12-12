---
tier: tale
title: Keep bob ref create code blocks inside the page
goal:
  Every code block in a bob ref create PDF stays inside the page, with no text lost off
  the bottom or right edge and no code block aborting the render.
size: medium
proposed_by: bbugyi200.athena.1m2
proposed_with: claude/opus
create_time: 2026-12-12 08:04:50
status: wip
---

# Plan: Keep `bob ref create` code blocks inside the page

## Goal

Every code block in a PDF made by `bob ref create` stays inside the page. No text runs
off the bottom or the right edge, and no code block aborts the render. This closes the
`^fix-bob-ref-block-overflow` task in `~/bob/bob.md`.

Today a long wrapped line at the foot of a page runs off the paper, and the words that
fall past the edge appear on no page. The task's screenshot shows this in
`sase_blog_master_factory_conclusion`: the end of one paragraph in the fenced draft is
simply missing.

## What is wrong

I reproduced the screenshot from the preserved source, then rendered a set of torture
documents. There are six separate faults. Only the first is in the screenshot.

| #   | What happens today                                                                   | Cause                                                                                                                                                                                                                                                                            |
| --- | ------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | A long wrapped line runs off the bottom of the page                                  | fvextra puts each wrapped source line in one `\parbox[t]`. TeX cannot break that box, and it counts every row after the first as box _depth_, which `\vsplit` does not measure. The line looks one row tall, so it "fits".                                                       |
| 2   | A long token (JSON one-liner, hash, URL) runs off the right edge of a labelled block | `breakanywhere` has no effect. Pandoc wraps every token in a group such as `\NormalTok{…}`, and fvextra only breaks at spaces inside groups unless `breaknonspaceingroup` is set. Bob's `\exhyphenpenalty=10000` also disables the `\discretionary` breaks fvextra would insert. |
| 3   | A fence with no language, or an indented block, never wraps at all                   | Pandoc emits plain `verbatim` for a block with no classes, so bob's `Highlighting` setup does not apply.                                                                                                                                                                         |
| 4   | A token of about 1,000 characters or more aborts the render                          | XeTeX 0.999996 crashes on a single word that long, and fvextra typesets the raw line as one word to measure it.                                                                                                                                                                  |
| 5   | A code block longer than a page inside a callout or quote aborts the render          | `framed` cannot split a frame nested in another box, so it recurses until TeX runs out of input stack.                                                                                                                                                                           |
| 6   | A code block inside a table cell aborts the render                                   | `\BobCodeAnchor` uses `\nopagebreak`, which `longtable` redefines as `\noalign`.                                                                                                                                                                                                 |

I found these on the generic Markdown route. The vault-note snapshot and meeting routes
load the same headers, so the same fix covers them; I confirmed fault 5 on a snapshot.

## Approach

Replace fvextra's line boxing, for `Highlighting` only, with a small TeX file that puts
each wrapped row in the vertical list as its own box. A page can then end between any
two rows. `fancyvrb`'s public `formatcom` option installs the handlers, so nothing
global is patched.

Choices made, with reasons:

- **Keep the look.** Same font, tint, `↪` marker, and hanging indent.
- **Never strand one row.** The gap after a wrapped line's first row and the gap before
  its last row stay closed, so a page never starts or ends with a lone piece.
- **Spaces win.** A break inside a token costs 500, so prose-like code still breaks at
  spaces and only tokens longer than a row are split.
- **Colour survives a page break.** Marks record the colour at each row end, so a long
  comment or string keeps its colour on the next page.
- **Unlabelled blocks print like `text` blocks.** They gain the same grey tint as every
  other block. This is the one deliberate visual change. It avoids a second code path.
- **Nested blocks paint their tint row by row** when they sit inside another box
  (callout, quote, table cell, footnote), because `framed` cannot split there.

I rejected two alternatives. Switching to `tcolorbox` or `listings` adds packages to
every host and replaces the highlighting. Hard-wrapping lines in Lua cannot know the
real column width inside lists, callouts, and cells.

Governing decisions:

- `decisions:code-copy-reads-render-time-catalog` — the catalog must keep the exact
  source text and language. The new label is added _after_ the catalog filter has
  recorded the block, so an unlabelled block still reports no language.
- `decisions:reference-sources-are-preserved-write-once` — only the pandoc AST changes;
  the preserved `source.md` bytes do not.
- `decisions:bob-cli-releases-ride-a-daily-train` — no version or changelog edits.

No memory note becomes false, so no memory change is planned.

## Changes

All paths are in `bob-cli`, under `src/native/highlights_ref/` unless noted.

1. **Add `code_blocks.tex`** with the content in the appendix. It is a tested prototype,
   not a sketch; keep its logic unless a test shows a fault.
2. **Add `code_blocks.rs`**, shaped like `callouts.rs`: a module comment and
   `pub(crate) const HEADER_INCLUDES: &str = include_str!("code_blocks.tex");`. Register
   it in `mod.rs`.
3. **Wire the header into both render paths**, as the last bob header, after
   `callouts::HEADER_INCLUDES` (which loads `framed`):
   - `render_temp_pdf_from` in `create.rs` (before `generic_glyph_header`)
   - the `header-includes` argument in `note_snapshot/profile.rs`

   Leave the existing `Highlighting` definition in `PANDOC_HEADER_INCLUDES`. It is the
   fallback for fvextra older than 1.5, which lacks the macro the new code needs.
   Correct that constant's doc comment: it claims pandoc emits _every_ fenced block as
   `Highlighting`, which is fault 3.

4. **Label unlabelled blocks** in `PANDOC_CODE_BREAK_FILTER` (`create.rs`). Add a
   `CodeBlock` handler that inserts the class `text` when `cb.classes` is empty and the
   output is LaTeX, and register it beside `Code` and `Div`. This filter already runs
   after the code-catalog filter on both routes.
5. **Fix the anchors** in `code_catalog.tex`: in `\BobCodeAnchor` and
   `\BobCodeEndAnchor`, replace `\nopagebreak[4]` with `\penalty\@M`. Both follow
   `\par`, so the meaning is the same outside tables.
6. **Extend `header_packages_are_all_declared`** in `render_tex.rs` to include the new
   header. No new package is needed.

## Tests

Render tests follow the existing pattern: gate on `skip_pandoc_xelatex`, and render
through `render_temp_pdf_from`. Add one helper that reads `pdftotext -bbox` and asserts
that every code word lies inside the text area. Plain `pdftotext` is not enough, because
it also prints text that fell off the page. Put several cases in one document to keep
the suite fast; each render takes about 3–5 seconds.

- **Generic route, page edges.** One source line taller than a page, made of unique
  tokens; a 1,500-character token; a JSON one-liner; an unlabelled fence; an indented
  block. Every token is present and inside the text area.
- **Generic route, containers.** A 120-line fence in a callout, a long line in a list
  item, a fence in a grid-table cell, and a fence in a footnote. The render succeeds and
  every token is inside the text area.
- **Snapshot route.** A vault note with a long wrapped line and a 120-line fence inside
  a plain quote. Today this one aborts.
- **Catalog.** An unlabelled block still reports `lang: null` with its exact text, and a
  block that spans pages reports the right `page` and `page_end`. Extend
  `code_catalog_preserves_source_and_maps_rendered_pages` if that is simplest.
- **Without TeX.** The filter adds `text` only to blocks with no classes. Both routes
  pass the new header after the callout header. `code_catalog.tex` contains no
  `\nopagebreak`.

Confirm that the new render tests fail before the fix.

## Docs

In `docs/highlights-create.md`:

- Add a `## Code blocks` section between Tables and Callouts. Cover wrapping at spaces
  and then inside long tokens, the `↪` marker, page breaks between rows, unlabelled
  blocks printing like `text`, and the fact that `bob ref code` still returns the
  original text.
- In Callouts, replace the sentence about the "existing `Highlighting` setup" and say
  that code in a box also continues across pages.
- In Prerequisites, note that page-safe wrapping needs fvextra 1.5 (2022-11-30) or
  newer, and that older copies keep the old wrapping.

## Verification

1. `just check` and `just docs-check` pass. Run the render tests on a host with pandoc
   and XeLaTeX, and confirm they ran rather than skipped.
2. With a scratch vault (`-b`), a scratch `HOME`, and `-o` to a scratch path, render the
   preserved source of `sase_blog_master_factory_conclusion`. Its "That's the job. It's
   an interesting one." sentence must be fully visible. Never write to the real vault.
3. Look at the rendered pages, not only the assertions: one generic document and one
   snapshot, each with a block that crosses a page and a block in a callout.

## Evidence for the prototype

- I rendered all 552 preserved library sources that contain code, before and after. All
  552 succeed both ways, with no measurable slowdown. References with any text outside
  the text area drop from 71 to 16.
- I inspected what remains. The text reported is table cells, table headers, inline code
  and URLs, and one page of prose that meets the footer. None of it is a code block.
- Output on an ordinary document is pixel-identical across fvextra 1.5, 1.6.1, 1.12, and
  1.14, which covers CI, athena, and the Mac. On 1.4 it falls back to today's behaviour.
- Ordinary short blocks move by at most 0.25pt per row, because fvextra 1.12 adds a
  hidden overlap that the new code does not.

## Out of scope

- **Existing PDFs.** They do not change. Bryan can rebuild the one in the screenshot
  with `-f overwrite`; it holds his highlights, so that is his call.
- **The vault task.** Leave `^fix-bob-ref-block-overflow` for Bryan to close.
- **A line whose highlighted TeX passes 200,000 bytes** (about 25,000 characters of
  minified code). It fails today on TeX's own `buf_size` limit and still will.
- **A nested callout taller than a page.** This stays a documented limitation.

File these as task beads with `/sase_new_task`, after its duplicate check:

- Vault-note snapshots print `> ` in front of every line of a fence inside a quote or
  callout, and so put the wrong text in the code catalog.
- Long inline-code tokens, such as hashes, overflow narrow table cells.

## Appendix: `code_blocks.tex`

```tex
% bob ref create: page-safe code blocks (see docs/highlights-create.md).
%
% fvextra typesets each wrapped source line as one \parbox[t]. TeX cannot
% break that box, and counts every row after the first as box *depth*, which
% neither the page builder nor framed's \vsplit measures. A long line at the
% foot of a page therefore ran off the paper. Here every wrapped row becomes
% its own box in the vertical list, so a page can end between any two rows.
%
% Loaded after fvextra and framed. Adds no packages. Needs fvextra 1.5+
% (\FV@InsertBreaks#1#2); older copies keep the stock wrapping.
\makeatletter
\newbox\BobCodePending
\newbox\BobCodeSource
\newbox\BobCodeRow
\newcount\BobCodeLines
\newcount\BobCodeRowIndex
\newcount\BobCodeRowCount
\newif\ifBobCodeInset
\newmarks\BobCodeColorMarks
% Cost of breaking inside a token. A space always wins, but a token longer
% than a row still wraps. Keep it well under 10000: TeX squares it per row.
\newcommand{\BobCodeTokenBreak}{\penalty500\relax}
\@ifpackagelater{fvextra}{2022/11/30}{%
  \DefineVerbatimEnvironment{Highlighting}{Verbatim}%
    {breaklines,breakanywhere,breaknonspaceingroup,commandchars=\\\{\},formatcom=\BobCodeFormat}%
}{}
% formatcom runs after fancyvrb has picked its line handlers; replace them for
% this block only.
\def\BobCodeFormat{%
  \let\FancyVerbBreakAnywhereBreak\BobCodeTokenBreak
  \XeTeXprotrudechars\z@
  \BobCodeLines\z@
  \global\setbox\BobCodePending\box\voidb@x
  \let\FV@ProcessLine\BobCodeProcessLine
  \let\FV@ListProcessLastLine\BobCodeLastLine}
% One source line stays pending so the last one can take \widowpenalty.
\def\BobCodeProcessLine#1{\BobCodeFlush\z@\BobCodeSplit{#1}}
\def\BobCodeLastLine{%
  \BobCodeFlush\widowpenalty
  \ifnum\BobCodeLines>\z@
    \ifBobCodeInset\nobreak\BobCodePad\fboxsep\fi
    \prevdepth\dp\strutbox
  \fi}
\def\BobCodeFlush#1{%
  \ifvoid\BobCodePending\else
    \ifnum\BobCodeLines=\z@
      \ifBobCodeInset\BobCodePad{\dimexpr\fboxsep+2pt\relax}\nobreak\nointerlineskip\fi
      % Carries any list label and takes the normal glue above the block.
      \setbox\z@\hbox{\ifvoid\@labels\else
        \hbox to\z@{\kern\@totalleftmargin\box\@labels\hss}\fi}%
      \ht\z@\ht\strutbox\dp\z@\z@\box\z@
      \nobreak\kern-\ht\strutbox
    \else
      {\advance\interlinepenalty#1\relax
       \ifnum\BobCodeLines=\@ne\advance\interlinepenalty\clubpenalty\fi
       \penalty\interlinepenalty}%
    \fi
    \unvbox\BobCodePending
    \advance\BobCodeLines\@ne
  \fi}
% A token's colour opens in one row and closes in a later one. Marks record
% the colour in force at each row end so every row can open and close its own;
% \relax means "back to the base colour", empty means "unchanged".
\let\BobCodeSetColor\set@color
\let\BobCodeResetColor\reset@color
\def\BobCodeMarkColor{\marks\BobCodeColorMarks{%
  \ifx\current@color\BobCodeBaseColor\noexpand\relax\else\current@color\fi}}
\def\BobCodeBaseMark{\relax}
% Typeset one source line as a paragraph, then move its rows to
% \BobCodePending one at a time.
\def\BobCodeSplit#1{%
  \begingroup
  \edef\BobCodeHsize{\the\hsize}\edef\BobCodeLinewidth{\the\linewidth}%
  \setbox\BobCodeSource\vbox{%
    \hsize\dimexpr\linewidth-\FV@BreakSymbolIndentLeft\relax
    \@parboxrestore\FV@RaggedRight
    \interlinepenalty\z@\clubpenalty\z@\widowpenalty\z@\brokenpenalty\z@
    \hrule\@width\z@\@height\z@\penalty\z@
    \let\BobCodeBaseColor\current@color
    \def\set@color{\BobCodeSetColor\BobCodeMarkColor}%
    \def\reset@color{\BobCodeResetColor\BobCodeMarkColor}%
    \noindent\hskip-\FV@BreakSymbolIndentLeft
    \strut\FV@InsertBreaks{\FancyVerbFormatText}{#1}\nobreak\strut\@@par
    \global\BobCodeRowCount\prevgraf}%
  % \splittopskip puts every split row's baseline at one known height, so rows
  % keep an even pitch although colour marks trail them in the list.
  \vbadness\@M\vfuzz\maxdimen\splitmaxdepth\maxdimen\boxmaxdepth\z@
  \splittopskip4\baselineskip
  \setbox\z@\vsplit\BobCodeSource to\z@
  \let\BobCodeOpenColor\@empty
  \BobCodeRowIndex\z@
  \loop\ifnum\BobCodeRowIndex<\BobCodeRowCount
    \advance\BobCodeRowIndex\@ne
    \setbox\BobCodeRow\vsplit\BobCodeSource to\dimexpr\splittopskip+.5\baselineskip\relax
    \setbox\BobCodeRow\vbox{\unvbox\BobCodeRow}%
    \setbox\BobCodeRow\hbox{\lower\dimexpr\ht\BobCodeRow-\splittopskip\relax\box\BobCodeRow}%
    \BobCodeDressRow
    \global\setbox\BobCodePending\vbox{%
      \baselineskip\z@\lineskip\z@
      \ifnum\BobCodeRowIndex>\@ne
        \unvbox\BobCodePending
        % Never strand one wrapped row: the first and last gaps stay closed.
        \penalty\ifnum\BobCodeRowIndex=\tw@\@M
          \else\ifnum\BobCodeRowIndex=\BobCodeRowCount\@M
          \else\interlinepenalty\fi\fi
      \fi
      \box\BobCodeRow}%
  \repeat
  \endgroup}
\def\BobCodeDressRow{%
  \edef\BobCodeCloseColor{\splitbotmarks\BobCodeColorMarks}%
  \ifx\BobCodeCloseColor\@empty\let\BobCodeCloseColor\BobCodeOpenColor
  \else\ifx\BobCodeCloseColor\BobCodeBaseMark\let\BobCodeCloseColor\@empty\fi\fi
  \ht\BobCodeRow\ht\strutbox\dp\BobCodeRow\dp\strutbox
  \setbox\BobCodeRow\hbox to\BobCodeHsize{%
    \BobCodeFill{\ht\strutbox}{\dp\strutbox}%
    \kern\leftmargin
    \ifnum\BobCodeRowIndex=\@ne\FV@LeftListNumber\else
      \hbox to\z@{\hbox to\FV@BreakSymbolIndentLeft{%
        \hss\FancyVerbBreakSymbolLeft\hskip\FV@BreakSymbolSepLeft}\hss}%
    \fi
    \kern\FV@BreakSymbolIndentLeft
    \ifx\BobCodeOpenColor\@empty\else\special{color push \BobCodeOpenColor}\fi
    \box\BobCodeRow
    \ifx\BobCodeCloseColor\@empty\else\special{color pop}\fi
    \hss}%
  \let\BobCodeOpenColor\BobCodeCloseColor}
% framed cannot split a frame nested in another box. Code inside a callout,
% quote, table cell, or footnote paints its tint row by row instead, so the
% outer box can break between rows. The 0.25pt overlap hides viewer seams.
\def\BobCodeFill#1#2{%
  \ifBobCodeInset
    \rlap{\kern\dimexpr\leftmargin-\fboxsep\relax\color{shadecolor}%
      \vrule\@width\dimexpr\BobCodeLinewidth+2\fboxsep\relax
        \@height\dimexpr#1+.25pt\relax\@depth#2}%
  \fi}
\def\BobCodePad#1{\nointerlineskip\hbox to\hsize{%
  \edef\BobCodeLinewidth{\the\linewidth}\BobCodeFill{#1}{\z@}\vrule\@width\z@\@height#1\hss}}
\AtBeginDocument{%
  \providecolor{shadecolor}{RGB}{248,248,248}%
  \def\Shaded{\par
    \ifinner
      \BobCodeInsettrue\addvspace\topsep
      \def\endShaded{\par\addvspace\topsep}%
    \else\snugshade\let\endShaded\endsnugshade\fi}%
  \def\endShaded{}}
\makeatother
```
