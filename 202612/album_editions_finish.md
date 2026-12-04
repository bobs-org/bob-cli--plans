---
tier: tale
size: medium
title:
  "Finish album editions: fix the acceptance defects, pass live acceptance, close
  bob-cli-ts"
goal:
  "Every live album edition prints correctly: record source arrows open Obsidian, linked
  field values read as links, no legacy intro chrome, no orphaned headings, and sensible
  row density. The album corpus gate passes on the live vault, eat groups by category,
  the SASE Blog Zettel edition is regenerated, and epic bob-cli-ts is closed."
decisions:
  scratch_render:
    ask: Should `-o` render a scratch PDF of an already-captured vault note itself?
    choices:
      gate:
        The CLI keeps its refusal; only the corpus gate retries under a next-day BOB_NOW
      cli:
        "`-o` on a captured note renders a scratch PDF and installs nothing; help, docs,
        tests change"
    default: gate
    why: Unblocks acceptance without touching the create identity contract
    answer: gate
proposed_by: bbugyi200.athena.bob-cli-ts.land
proposed_with: claude/opus
bead: bob-cli-ts
decided_by: auto
status: done
---

- **PARENT:**
  [202612/album_reading_editions.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/album_reading_editions.md)
- **BEAD:**
  [bob-cli-ts](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-ts/README.md)
- **AGENTS:**
  - [bbugyi200.athena.bob-cli-ts.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-ts.land.md)
- **COMMITS:**
  - [5c3d17e](https://github.com/bobs-org/bob-cli/commit/5c3d17ebf85ceff34f660fa4b2d3050103ea5ad0)
    — feat(albums): finish album editions acceptance defects and land bob-cli-ts

# Finish album editions and land bob-cli-ts

## Context

Epic `bob-cli-ts` (`plan:202612/album_reading_editions.md`) added album and record
editions to `bob ref create`. All six phases are closed, but the acceptance phase
`bob-cli-ts.6` **failed** on the live vault. The epic's land agent already fixed the
three stale epic tests (the contract fixture now expects the serializer's escaped
`Snapshot\-Contract` and `Dec 3\, 2026`, and the `index_by` test expects `No Visited`).
After that fix, `just check` is clean except for the two goldens owned by task
`bob-cli-u0`.

This tale finishes the remaining epic work and then closes the epic. Read first:

- The epic plan `plan:202612/album_reading_editions.md`, which is the design spec
  (anatomy, contract, card densities, TeX rules). Find its path with
  `sase bead read bob-cli-ts -r "<why>"`.
- The acceptance report:
  `sase artifact read file:explicit:b05d15cc3220927de2274567 "<why>"`.
- The raw evidence bundle (six PDFs, page rasters, PDF object dumps, logs):
  `sase artifact read file:explicit:19978c059c2eab41098448cf "<why>"` prints a `.tar.gz`
  path. Extract it into a new empty scratch directory.
- Epic note #5 on `bob-cli-ts` (the land triage), which lists every follow-up outcome.
  Do not refile those tasks.

Governing decisions (cite them; none change):

- `decisions:references-are-ingested-at-birth`: the regenerated edition is filed by the
  normal create lifecycle.
- `decisions:reference-sources-are-preserved-write-once`: projected Markdown stays the
  preserved source.
- `decisions:cabinets-absorb-catalogs-at-render-time`: editions never rewrite the stored
  `[!records]` bytes.
- `decisions:open-pdf-writes-are-coordinated`: never copy bytes over `lib/` PDFs; an
  overwrite goes through bob.
- `decisions:reference-ids-follow-file-stems` and
  `decisions:reference-renames-keep-identity`: dated `<album>_<YYMMDD>` stems.
- `decisions:code-copy-reads-render-time-catalog`: record code blocks stay cataloged at
  render time.
- `decisions:bob-cli-releases-ride-a-daily-train`: never edit `Cargo.toml` versions or
  `CHANGELOG.md`. Everything here is a fix or additive, so no commit needs `!`.

Epic decisions stay final: `eat_order = category` (apply it in step 9), and
`decision_record = no` (edit no memory note).

**Concurrent work.** Active epic `bob-cli-tz` (album tracks) moved record-field
classification and the chrome pass into `src/native/albums/projection.rs`, and tracks
consume it. Keep edition-only behavior in
`src/native/highlights_ref/note_snapshot/album_projection.rs` and `album.rs` where you
can. If you must change shared types such as `FieldDisplay`, update every track caller
and test in the same change.

## Steps

### 1. Record source arrows open Obsidian

`project_album_snapshot` in `album_projection.rs` appends the record's `↗`
(`obsidian://…file=<album>/<stem>.md`). It then runs
`rewrite_inlines(&mut record.meta, …)` over the whole meta strip, which rewrites that
arrow into a jump to the record's own `#rec-*` anchor. The result: a self-link plus a
self-return pill beside every title. For example, `movies.pdf` p3 annotations 66 and 71
are `/GoTo subsection*.15/.17`, and none of the six albums has an Obsidian URI action to
its own record.

- Keep the source arrow out of the same-album rewrite. For example, render the field
  meta and the arrow separately, rewrite only the field meta, then append the arrow.
- Same-album links in field values that point to _other_ records must still become
  internal jumps.
- **Tests:**
  - Refresh the projection goldens with `BOB_UPDATE_GOLDENS=1`. Every album record's
    `.bob-record-meta` must end with an `obsidian://` `↗`.
  - Add a unit assertion that no record's meta links to its own anchor.
  - In the album synthetic profile render test, assert that the PDF has one Obsidian URI
    action per record (read it with `lopdf`), and that record titles earn no return
    pill.

### 2. Linked text fields read as links, never raw wikilinks

Text-kind fields reach `render_fields` as `FieldDisplay::MetaText` and print verbatim.
`eat.pdf` has 68 raw values, for example `Location [[nj_towns#^z-241117-0b|cranford]]`,
and the gate counted 68 raw block-ID residues there.

- Project `MetaText` values through the same Obsidian inline projection that record
  bodies use, with the record as the source identity. Do not build a new parser.
  - Wikilinks render their alias or phrase.
  - Resolved targets become `obsidian://` links that keep the heading or block fragment.
  - Same-album targets fall to the existing rewrite and become internal jumps.
  - Unresolved targets print their phrase as plain text, with the same warning bodies
    get.
- A field value never prints `[[`, `]]`, or a bare `^block-id`.
- **Tests:**
  - Extend `album-synthetic` with a Text field holding an aliased wikilink that has a
    block fragment, plus one same-album wikilink.
  - Assert the readable label, the URI, and that `[[` and `^` never appear outside code
    in the projected body.

### 3. Legacy album intro chrome is removed conservatively

The live intros keep generated chrome that the exact `render_intro` match misses:

- an empty `## Records` heading, whose `[!records]` region was already removed;
- `Schema: `bob records show <noun>``;
- teaching sentences such as
  ``Add one with `Name @movies/`; browse and sort in [[movies.base]].`` and
  `Browse and sort in [[eat.base]].`.

First read each live album note
(`~/bob/{sase_blog_zettel,eat,adventures,subscriptions, podcasts,movies,tv}.md`)
read-only, and confirm the shapes. Then extend `album_intro` in `album.rs`. Every rule
is keyed to this album's own stem and noun, and removes only whole lines or whole
sentences:

1. Drop a heading whose section is empty once the Records region is removed.
2. Drop a line that is exactly `Schema: `bob records show <singular>`` (ignore trailing
   whitespace and period).
3. Inside a paragraph, drop a sentence that is exactly one of:
   - ``Add one with `Name @<stem>/` `` plus an optional
     `; browse (and sort|every record) in [[<stem>.base]]`, then the period;
   - `Browse (and sort|every record) in [[<stem>.base]].`

   Drop a paragraph that this leaves empty.

4. Count the removals in the existing chrome counters. Surface them in the dry-run
   `omitted:` line only when non-zero.

Never delete plausible authored prose. In eat, the "Categories run morning to night…"
paragraph and "Related: [[drink]] · …" must stay.

**Tests:** unit tests with intros shaped like movies and eat assert the exact text that
is kept, and a near-miss sentence stays. Docs: add one sentence to the Album editions
subsection of `docs/highlights-create.md`.

### 4. The masthead kicker uses the parent's title

`parent_crumb` in `album.rs` takes the registry breadcrumb. For areas and projects, that
breadcrumb is the stem, so the live zettel edition printed `ALBUM · SASE_BLOG`. The spec
requires `ALBUM · SASE BLOG`.

- When the crumb is an area or project, use that note's display title. Reuse the title
  rule that area and project snapshots already use (frontmatter `title`, then first H1,
  then humanized stem); do not invent a new one.
- Leave the registry breadcrumbs that `bob albums list` prints unchanged.
- **Test:** a parent project with no title yields an uppercased humanized kicker.

### 5. Group and subgroup headings stay with their first record

The acceptance run found orphans at page bottoms:

- group headings: Movies "Watched" (p2), Subscriptions "Cancelled" (p8);
- subgroup labels: Adventures GARWOOD and WESTFIELD; Eat ELIZABETH, MT LAUREL,
  PRINCETON, and SUMMIT.

In `note.lua` and `note.tex`:

- Make each group opener reserve room for its kicker, heading, optional subgroup label,
  and first record, whether that record is a full card or a row. Follow it with
  `\nopagebreak`.
- Give `.bob-subgroup` its own `\needspace` and `\nopagebreak`, so it stays with the
  next row or card.
- Check that the row path (the `\BobRecordStyleRow` switch, the run-in H2, and hairline
  glue) adds no break point between a label and its first record.

Follow the epic plan's TeX rules: `framed` only, discardable hairlines, no TikZ or
`\href` in moving arguments.

**Test:** a profile render test whose fixture puts groups and subgroups near page
bottoms (for example, many rows). Using per-page `pdftotext`, assert that no page's last
body line is a group kicker, group heading, or subgroup label. These tests skip without
pandoc and xelatex; this host has both, so run them.

### 6. Compact rows paginate densely

The acceptance run found sparse pages:

- TV ran 4 pages, with only "WandaLa" on p4.
- Podcasts p4 held a single row.
- Eat ran 21 pages before regrouping, against the spec's estimate of 14–17.
- The zettel ran about 16 pages, against the spec's estimate of about 11 for 38 members;
  it now has about 50.

Re-measure after steps 1 and 5, since self-return pills added lines. Then tune row
spacing:

- Rows should reserve only about 2 lines, never the full card's
  `\needspace{7\baselineskip}`.
- Tighten the hairline skip and the row meta leading.

The bar: no page is left mostly empty by a reserve before a row, and no single row is
pushed alone onto a final page that normal spacing would have fit. Page estimates are
guidance, not limits. Add no colors or fonts.

### 7. Corpus gate: scratch album renders and an album-only mode

`scripts/dev/note_snapshot_corpus_gate` refused to render `sase_blog_zettel` because a
same-day edition was already captured (`render-0129.log`), even with `--output` outside
the library. `-N` conflicts with `-o`, and `-f -o` refuses.

> [!decision] scratch_render = gate When an album render exits non-zero with
> `already (queued|captured)`, retry it once with `BOB_NOW` set to the next calendar
> day. The dated stem then differs, and `--output` still installs nothing. Log
> `Corpus render date fallback: BOB_NOW=<value> (same-day edition already captured)` and
> count it in the summary, as the dry-run name fallback is counted. Never pass `-f`.
> Check the accepted `BOB_NOW` format in the source first.

> [!decision] scratch_render = cli When a vault note's default identity is already
> captured or queued, `-o/--output` renders to the exact output path without identity
> checks, minting, intake, store writes, or ref-note changes, and prints a `scratch:`
> line. Update the `Output:` help in `create.rs` `command()`, run `just docs-gen`,
> update `docs/highlights-create.md`, and add CLI tests (a captured note plus `-o`
> renders and writes nothing to the vault). The gate needs no fallback. Read
> `sase/memory/cli_rules.md` first.

Also add `--albums-only` to the gate. It renders only root `type: "[[album]]"` notes,
skips area/project renders and the vault-wide dry runs (the full run took 2h48m), and
keeps the vault-status and Type 3 checks. The default mode is unchanged. Update
`scripts/dev/note_snapshot_corpus_gate_test` for the new mode, plus the fallback under
the gate branch. `just check-scripts` must pass, apart from the known `bob-cli-rf`
install_ui test.

### 8. Verify the code

- Run `just check`. The only allowed failures are the two `bob-cli-u0` goldens
  (`syntax_coverage_golden`,
  `projects_catalog_snapshot_keeps_open_rows_and_omits_closed`) and the known
  `bob-cli-u1` flake. Fix any other failure.
- Run `just docs-check`, and `just docs-gen` if help text changed.
- Do not run `just check-full`.

### 9. Live acceptance on the vault host

Change the vault only through bob's own commands.

1. **Install and probe.** After step 8, run `just install` from this tree. Then
   `bob ref create sase_blog_zettel -d` must print the `album:` line and end with
   `writes: none`.
2. **Album gate.** Run
   `scripts/dev/note_snapshot_corpus_gate --albums-only ~/bob <scratch-dir>`, with the
   scratch directory outside the vault. Require exit 0: all 7 albums render (zettel
   included), coverage passes, and there are zero overfull warnings, missing-glyph
   warnings, Type 3 fonts, and raw `[[` or block-ID residues.
3. **Inspect every page.** Rasterize every page of every album PDF
   (`pdftoppm -r 70 -png`; contact sheets are fine) and look at all of them. Check:
   - **Zettel masthead:** kicker `ALBUM · SASE BLOG` and the summary dek.
   - **No chrome:** no teaching line, walk rail, `.base` link, or empty Records heading.
   - **Contents:** lists every member, and its jumps work.
   - **Record content:** every claim and every `## Notes` prints.
   - **Source arrows:** each `↗` is an Obsidian URI. Count URI actions with
     `mutool show` or `lopdf`.
   - **Layout:** no self-pills beside titles, no orphaned headings, sensible density.
   - **Fixing defects:** fix any album-edition defect you find in this tale, then rerun.
     Do not defer album defects. Non-album corpus failures are tracked elsewhere
     (`bob-cli-u2`–`u5`) and are out of scope.
4. **`eat_order = category`.**
   - Set `index_group_by: category` on `eat.md` with `bob props update eat` (see
     `docs/props.md`; preview with `-d` first). `bob albums update` has no
     `index_group_by` op, and you must never hand-edit the file.
   - Then run `bob albums sync -d` and `bob albums sync`.
   - Confirm that `bob albums check` is clean, that the stored `[!records]` index in
     `eat.md` groups by category, and that a scratch eat edition groups by category.
5. **Regenerate the zettel edition.**
   - Right before regenerating, run `bob ref show sase_blog_zettel_261203 -f json`.
     Context: at 18:24 EST on 2026-12-03, a same-day `-f overwrite` with the pre-fix
     build put a defective album edition there (0 annotations).
   - **New York date is still 2026-12-03, and `annotation_count` is 0:** run
     `bob ref create sase_blog_zettel -d`, then
     `bob ref create sase_blog_zettel -f overwrite`.
   - **Later date:** run `bob ref create sase_blog_zettel -d`, then
     `bob ref create sase_blog_zettel`. This mints `sase_blog_zettel_<YYMMDD>`, filed
     under `sase_blog`, and prints the earlier-snapshot hint.
   - **261203 has annotations on 2026-12-03:** do not overwrite it. Record the blocker
     on `bob-cli-ts` with `sase bead note` and stop before closing.
   - In every case: never copy bytes over `lib/notes/` PDFs, never hand-edit task state,
     and never cancel the old reading task, which is Bryan's call.
   - Confirm that `bob ref show <stem> -f json` reports the edition ready with
     `summary`, then rasterize the installed PDF and spot-check it.
6. **Report.** Give Bryan:
   - the stem;
   - whether `^ref-sase-blog-zettel-261203` is now stale and his to cancel;
   - the Mac checklist:
     - open the edition in Highlights and select a wrapped claim;
     - annotate across a page break;
     - follow a Contents link, a same-album jump and its return pill, and a `↗` into
       Obsidian;
     - let a scan sync the annotation back.

### 10. Close out epic bob-cli-ts (final step)

Do this in the same turn as the final code. Nothing here waits for this tale's commit,
push, or CI.

1. Run `sase bead epic-symbols bob-cli-ts`. For each listed `--epic-symbol` entry,
   either resolve the symbol (wire it up, privatize it, add a non-test pragma, or delete
   it per the Symvision epic-whitelist policy), or re-key the Justfile line to a
   still-open bead that needs it. None were listed at landing time.
2. Run `sase bead close bob-cli-ts --note "<verification>"`. The note covers:
   - the fixes from steps 1–7 and their tests;
   - the `just check` result (only the `bob-cli-u0` goldens failing);
   - the album gate result and the number of pages inspected;
   - `eat_order` applied;
   - the zettel stem and how it was produced;
   - that the Mac checklist is pending with Bryan;
   - a pointer to the land triage in epic note #5.

   Never use `--force` to make the close succeed. If the close is refused for leftover
   epic symbols, clean them up and close again.

3. Run `just symvision` and confirm the whitelist is clean.
4. Set `status: done` in the frontmatter of the epic's plan file: the PLAN path that
   `sase bead read bob-cli-ts` prints for `plan:202612/album_reading_editions.md`.
5. `bob-cli-ts` has no `parent_bead`, so there is no parent to close.
