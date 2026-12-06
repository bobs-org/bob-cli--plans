---
tier: tale
title: Album editions stop clipping the Contents and keep intro lists intact
goal:
  bob ref create renders album editions like sase_blog_zettel without the clipped-page
  refusal, and intro lists print as lists.
size: medium
decisions:
  intro_lists:
    ask:
      Also fix album intros that merge Markdown list items (the folded bullet in the
      same PDF)?
    choices:
      include:
        Fix both bugs here; the sase_blog_zettel edition prints correctly end to end
      defer:
        Fix only the clipped-page refusal; file the intro bug as a separate task bead
    default: include
    why: same command, same PDF, small and well-located root cause
    answer: include
  bulleted_intro_chrome:
    ask:
      Drop the generated intro chrome line from editions even when it is written as a
      list item?
    choices:
      drop:
        The bulleted chrome line is omitted, exactly like the unbulleted chrome line
        today
      keep: Only the list structure is repaired; the bulleted chrome line still prints
    default: drop
    why:
      it is byte-for-byte bob's render_intro chrome; a list marker should not change
      that
    answer: drop
proposed_by: bbugyi200.athena.1kc
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-06 07:02:03
status: wip
---

# Album editions: stop the Contents balance from clipping, and keep intro lists intact

## Problem

`bob ref create ~/bob/sase_blog_zettel.md -P sase_blog -i -f overwrite` refuses:

```
bob ref: error: clipped page content detected on page 2 (4.67702pt too high while the output page was assembled); hint: use -M/--plain to render the vault note without the snapshot profile
```

### Root cause (verified by reproducing with `BOB_HIGHLIGHTS_KEEP_WORKDIR=1` and `\setcounter{tracingmulticols}{2}`)

- Page 2 holds the end of the album's two-column **Contents**. That block is the
  `BobContents` environment in `src/native/highlights_ref/note_snapshot/note.tex`
  (around line 208): `\begin{multicols}{2}\raggedcolumns`. Every gap in it is fixed. The
  profile sets `\parskip=5pt` with no shrink. `\clubpenalty=\widowpenalty=10000` makes
  two-line described-group abstracts unbreakable.
- At `\end{multicols}`, multicol balances the remaining entries. No split fit within
  `\@colroom` (657.66pt). The trace showed `Rejected: last column too large!` for every
  height up to 665pt. multicol then accepted the natural first column (665.5pt) and
  clamped the box to `\@colroom`. Its log says
  `Balanced column too large, but less than 12.0pt` (`\maxbalancingoverflow` defaults to
  12pt). The clamped `\vbox` is overfull. XeTeX logs
  `Overfull \vbox (4.67702pt too high) has occurred while \output is active`.
- `collect_warnings` in `src/native/highlights_ref/note_snapshot/profile.rs` treats any
  output-time vbox overflow above 2pt as clipping. `render_note_pdf` then refuses. The
  guard came from `f8f88e6e fix(note-snapshot): harden print rendering`, and it works as
  intended: the Contents column really runs about 4.7pt past the text block. The bug is
  the profile's Contents layout. The guard is correct.
- Rejected alternative, checked empirically: setting `\maxbalancingoverflow=0pt` alone
  does **not** stop the refusal. multicol builds the trial box under `\vfuzz=0pt` and
  writes the same Overfull line before it rejects the balance, so the guard still fires.
  Raising the guard's 2pt threshold is also rejected, because it would hide real
  clipping.
- Fix that worked on the real failing render: give the Contents paragraph gaps a little
  shrink. With `\setlength{\parskip}{5pt minus 1.5pt}` inside `BobContents`, all 21
  pages rendered with zero Overfull and zero Underfull lines, and page 2 ended with room
  to spare. Visually, page 1 fits a few more entries and the spacing still looks even. A
  full-height column holds dozens of entries, so the shrink available is far more than
  multicol's 12pt overflow allowance. That makes this a structural fix rather than a
  tuned constant.

### Second bug in the same PDF: album intro lists are flattened

The album note's intro under the frontmatter is two list items:

```
- Track zettels with `Name @sase_blog_zettel/`; browse every record in [[sase_blog_zettel.base]].
- Blog post prose (e.g. the v1 draft) belongs in [[sase_blog_contents]].
```

The projected Markdown merges them into one bullet:
`- Track zettels ... base]]. \- Blog post prose ...`. The cause is `album_intro` in
`src/native/highlights_ref/note_snapshot/album.rs` (around lines 1266–1400). Its
teaching-sentence pass collects every run of consecutive non-blank, non-heading,
non-fence lines into one "paragraph" and joins it with `" "`. It then rebuilds the run
from split sentences. That flattens list items, and it would flatten blockquotes,
callouts (`> [!note]` lines), and table rows the same way. The generated-intro filter
(`line.trim() == intro_line.trim()`) also misses the chrome line once it has a list
marker.

## Governing decisions

- `decisions:album-choices-carry-descriptions`: choice descriptions become the one-line
  Contents abstracts. Those two-line, unbreakable entries are what make the final
  balance overflow, so the Contents layout has to absorb them.
- `decisions:bob-cli-releases-ride-a-daily-train`: do not edit `Cargo.toml` versions or
  `CHANGELOG.md`. Neither change alters the CLI or JSON contract, so neither commit
  needs `!`.

No decision record governs the clipped-page guard or the Contents typesetting.

## Changes

### 1. Shrinkable Contents gaps (fixes the refusal)

- In `src/native/highlights_ref/note_snapshot/note.tex`, change the `BobContents`
  environment so its paragraph gaps can shrink inside the multicols group:

  ```tex
  \newenvironment{BobContents}{\par\vspace{4pt}\begin{multicols}{2}\raggedcolumns\setlength{\parskip}{5pt minus 1.5pt}}{\end{multicols}\par\vspace{4pt}}
  ```

  Keep the natural 5pt so short Contents look the same as before. Shrink is only used
  when a column would otherwise overrun. Update the comment above the environment with
  one line explaining why: multicol accepts a balanced column up to
  `\maxbalancingoverflow` taller than the page, and the shrink absorbs that instead of
  spilling past the text block.

- Do not touch `collect_warnings`, the 2pt threshold, or `\maxbalancingoverflow`.

### 2. Album intros keep block structure

> [!decision] intro_lists = include This section and test 3 apply only when
> `intro_lists = include`; with `defer`, file one task bead for it via `/sase_new_task`
> instead.

In `album_intro` (`album.rs`), keep the teaching-sentence removal, but stop joining
lines that carry Markdown block structure:

- Treat a line as a **block line** when its trimmed-left text starts with a list marker
  (`- `, `* `, `+ `, or `<digits>. ` / `<digits>) `), a blockquote or callout marker
  (`>`), or a table pipe (`|`), or when it is an indented continuation of such a line.
  Write a small helper such as `block_line_prefix(line) -> Option<(prefix, content)>`
  that splits the marker and indentation from the content.
- The paragraph collector gathers only runs of plain prose lines. It must stop at a
  block line, the same way it already stops at blanks, headings, and fences.
- Handle each block line on its own. Run `strip_teaching_sentences` on its content only,
  then rejoin it with its original prefix. Drop the line if no content remains, and
  count removed sentences in `walk_lines_removed` as today. Never join a block line to
  its neighbours.
- If `bulleted_intro_chrome = drop`: in the first per-line filter loop, also skip
  (`continue`) a line whose content after a single list marker equals
  `intro_line.trim()`. Treat it exactly like the existing plain-line skip
  (`if line.trim() == intro_line.trim() { continue; }`), which does not increment
  `walk_lines_removed`, so the dry-run `omitted:` counts stay consistent between the two
  forms.
- Leave plain prose paragraphs exactly as they behave today. The existing tests
  `intro_removes_legacy_chrome_movies_shape`,
  `intro_removes_legacy_chrome_eat_shape_and_keeps_prose`, and
  `intro_keeps_near_miss_sentence` must still pass unchanged.

## Tests

1. **Contents balance regression (real render)** in `profile.rs` tests, next to
   `album_contract_renders_with_destinations_outline_and_clean_text`. Use the same skip
   guards: pandoc, xelatex, pdftotext, and `skip_if_missing_note_profile_packages`.
   - Build a synthetic projected album Markdown with **no real vault content**. Base its
     frontmatter and `::: {.bob-contents}` shape on
     `tests/fixtures/note_snapshot/album-contract.projected.md`. Contents shape: a
     `.bob-contents-rule` span, then groups as list items with a
     `[...]{.bob-contents-lede}` abstract and nested record links (`<#rec-...>`), with
     matching group and record headings in the body so the links resolve.
   - Pick the group count, record count, and abstract lengths so that the **unfixed**
     template refuses with `clipped page content`. Confirm this once by temporarily
     reverting the one-line `note.tex` change. The real failing case had about 14
     groups, each with a two-line abstract, and 70 records, ending the Contents near the
     bottom of page 2. A small parameter sweep during development is fine. Pin one
     reproducing configuration in the test, not a sweep.
   - Assert that `render_note_pdf` succeeds and that `outcome.warnings` contains no
     `NoteWarning::ClippedPage`.
   - If no synthetic configuration reproduces after a reasonable search, keep the
     real-render test as a non-regression smoke test and say so in the commit message.
     Do not commit the user's vault content as a fixture.
2. **Static profile assertion**: a cheap unit test that the shipped `BobContents`
   definition contains `\setlength{\parskip}{5pt minus`. This guards against the shrink
   being dropped by accident.
3. **Intro list tests** in `album.rs` tests, using the existing `album_note` and
   `Fixture` helpers. Applies when `intro_lists = include`.
   - Two list items, the first being the bulleted `render_intro` line and the second
     authored prose. The authored item survives as its own `- ...` line, and no `\-` or
     `-` join appears. With `bulleted_intro_chrome = drop`, the chrome item is gone.
     With `keep`, it survives as a separate list item.
   - A callout or blockquote intro (`> [!note] Title` / `> body line`) keeps both lines,
     each with its own `>` prefix.
   - A list item that contains a teaching sentence plus authored text keeps its marker
     and the authored text, and loses only the teaching sentence.
4. Run `just check` or the repo's standard format, lint, and test gates. Also run the
   note_snapshot and album test modules with pandoc and xelatex available, so the real
   renders actually run instead of skipping.

## Manual verification

These steps are non-destructive. They redirect the ref, lib, and xlib dirs and keep
intake. Run them with a build of this branch:

```bash
BOB_HIGHLIGHTS_KEEP_WORKDIR=1 <built bob> ref create ~/bob/sase_blog_zettel.md -P sase_blog \
  -r <tmp>/ref -l <tmp>/lib -x <tmp>/xlib -k
```

- Expect success, with no `clipped page content` refusal.
- In the kept workdir's `note.log`, expect no `Overfull \vbox`.
- In `projected.md`, expect the intro's authored bullet on its own list line.
- Do not run the user's real `-f overwrite` capture. Bryan can rerun it after the
  release.

## Docs

User-visible behaviour only changes in that this album now renders. The guard text in
`docs/highlights-create.md` ("clipped by more than 2 pt ... refuses") stays accurate, so
no doc change is required. If the implementer touches `docs/`, they must first read
`sase memory read docs.md`.
