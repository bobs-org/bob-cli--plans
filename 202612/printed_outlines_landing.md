---
tier: tale
size: medium
title:
  "Land printed outlines: honor -M on invalid tracks, keep Key text inert, tighten Key
  selection, then close bob-cli-up"
goal:
  "Epic bob-cli-up meets its own spec: `-M` prints a stored track page even when its
  track edition is unavailable, Key and kicker user text stays inert in TeX, the Key
  defines only fields printed cards show, the track dry run counts printed sections, a
  test pins track-edition order to the stored page, the docs match, and the epic is
  closed with its plan marked done."
proposed_by: bbugyi200.apollo.bob-cli-up.land
proposed_with: claude/opus
bead: bob-cli-up
status: done
---

- **PARENT:**
  [202612/printed_outlines.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/printed_outlines.md)
- **BEAD:**
  [bob-cli-up](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-up/README.md)
- **AGENTS:**
  - [bbugyi200.apollo.bob-cli-up.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-up.land.md)
- **COMMITS:**
  - [6932500](https://github.com/bobs-org/bob-cli--plans/commit/69325003d02fbd62451b24d5e8181e7e21bec0bb)
    — docs(plans): mark printed outlines epic and landing tale done

# Land printed outlines (finish epic `bob-cli-up`)

## Why this tale exists

Epic `bob-cli-up` (plan `plan:202612/printed_outlines.md`; read it with
`sase bead read bob-cli-up -r "<why>"` and open the PLAN path it shows) is fully
implemented by commits `bb733114`, `79ab7539`, `911d146b`, `3d3a4183`, and `11b31ee1`.
All five phases are closed. Its land agent checked the code against the plan and found a
few spec gaps that the epic itself caused. This tale fixes them and then lands the epic.
Nothing resumes the landing after you finish: **the closeout in step 7 is part of this
tale.**

The land review already established the following. Do not redo it.

- `just check` at `11b31ee1` with pandoc 3.1.11.1 first on `PATH` is green except one
  failure:
  `profile::tests::tall_callouts_and_embeds_break_across_pages_with_all_text_present`.
  It fails because `pdftotext` is missing on the host. That is tracked as `bob-cli-uq`,
  so do not fix it here.
- `just docs-check` is green.
- The only commits that landed between the epic's commits are the docs-only `0a873cca`
  and `192e38be`. They are still accurate, and nothing else needed integrating.
- Follow-up triage is done and recorded in the epic's `LAND TRIAGE` note:
  - `bob-cli-ul` (pandoc 3.1.3): +1 added.
  - `bob-cli-uq` (pdftotext): new task.
  - `bob-cli-u6`: +1 added. All `-S` refusals exit 1 while the help says "exits 2". That
    is pre-existing, so **do not change `-S` exit codes or the "exits 2" text here**.
  - Two proposals were declined.

## Governing decisions

- `decisions:album-tracks-are-stored-projections`: `bob albums sync` is the only writer
  of track pages. A track edition reads source records. `-M` prints the stored page as
  written, which is the escape hatch that step 1 restores.
- `decisions:album-choices-carry-descriptions`: descriptions are plain-text metadata.
  They never change membership, and they must print as inert text (step 2).
- `decisions:album-subtracks-nest-by-choice-parent`: one outline serves tracks, walks,
  and PDF editions, so the stored page and the track edition must agree on member order
  (step 5).
- `decisions:bob-cli-releases-ride-a-daily-train`:
  - no `Cargo.toml` version or `CHANGELOG.md` edits;
  - these are fixes, so no `!`, and subjects like `fix(ref): …`.
- The epic's reviewer decisions still bind. `contents_abstracts = abstracts` is already
  implemented. `decision_record = no` means **edit no memory note**.

## Before editing

- Read the `docs.md` reference memory (before touching `docs/` or CLI help) and the
  `cli_rules.md` reference memory (before changing `bob ref create --help`) with
  `/sase_memory_read`.
- For real pandoc renders and the pandoc-gated tests:
  - Put a pandoc ≥ 3.1.11 first on `PATH` and in `BOB_PANDOC_COMMAND`. A static release
    unpacked under `/tmp` works; one may still exist at `/tmp/bob-cli-tz10-pandoc/bin`.
  - Apollo's `/usr/bin/pandoc` 3.1.3 fails the alerts tests (`bob-cli-ul`).
- The live vault is read-only. Only `-d` dry runs may touch `~/bob`.

## Work

### 1. `-M` prints an invalid track's stored page (`create.rs`, `plan.rs`, `album_projection.rs`)

**Defect.** For an album track that fails track-edition validation,
`project_album_snapshot` returns `track edition unavailable: <reason>; run \`bob albums
check\` (or pass -M to print the stored page as written)`. The four reasons are:

- `field <f> has no tracks`;
- `<f>'s outline is held`;
- `<v> is not a choice of <f>`;
- `<path> is not the canonical page for <v>`.

`read_track_target` also refuses when the track frontmatter is missing or lacks
`track_field`/`track_value`.

The problem is that `create_vault_note_route` (`src/native/highlights_ref/create.rs`)
calls `note_snapshot::plan_snapshot` _before_ its `if options.plain` branch. So `-M`
hits the same refusal, which makes the teaching hint a dead end. No test covers `-M` on
a track.

**Fix.**

- Under `-M`, a track whose edition is _unavailable_ falls back to the ordinary
  vault-note plan:
  - the stored page prints as written;
  - the default name is `<note-stem>_<YYMMDD>`;
  - the ordinary title rules apply;
  - the parent is already resolved by create's preflight.
- The user still sees why, as one `warning:` line naming the unavailable reason, in both
  dry-run and real output, using whatever warning channel the `-M` route already prints.
- A **valid** track under `-M` keeps today's behaviour: the album-qualified name and
  title, and the stored page printed as written.
- Without `-M`, every refusal is unchanged.
- An invalid _album_ (`load_album_edition` failure) still refuses even with `-M`. Its
  message never offered `-M`.

**Implementation.**

- Make the unavailable case distinguishable without matching on message text. For
  example:
  - give `project_album_snapshot`/`plan_snapshot` a typed error or a `plain` flag;
  - or have `plan_snapshot` take the plain mode and, for `NoteKind::Track`, fall through
    to ordinary planning when the track scope is unavailable.
- `ClassifiedNote` is `Clone`.
- Keep `plan_snapshot`'s other caller (`plan.rs` tests, ~line 490) compiling.

**Tests.**

- A unit or CLI test: `-M -d` on a held-outline or non-canonical track succeeds, prints
  the warning, and names `<note-stem>_<YYMMDD>`.
- A CLI test: `-M -d` on a valid track still uses `<album>_<field>_<key>_<YYMMDD>`.
- The existing refusal tests stay green without `-M`.

### 2. Keep Key and kicker text inert in `note.lua`

**Defect.** User text reaches `note.lua` through div/header attributes. The Lua then
re-parses those attributes as Markdown with `parse_inlines(text)`, which calls
`pandoc.read(text, "commonmark_x")`. The attributes are:

- the Key field `label` and `rule` (`process_album_key_field`);
- the group heading `kicker`, which the epic made carry ancestor _choice labels_
  (`process_album_group_header`).

So a field rule `Use *only* $x$ <b>b</b>` prints with emphasis, as math, and with the
HTML tag dropped. That breaks the plan's rule that `*`, `[[`, `#tag`, `|`, `<b>`, `\`,
`%`, `$`, and `{` stay inert in Markdown and TeX. Verified with pandoc 3.1.11.1:
`*stars*` became `\emph{stars}`, and `<b>` was dropped.

**Fix.**

- Add a `literal_inlines(text)` helper that splits on whitespace into
  `pandoc.Str`/`pandoc.Space`. Pandoc's LaTeX writer escapes `Str`.
- Use it instead of `parse_inlines` for:
  - the Key field label and rule;
  - the group kicker;
  - the card field label in `process_album_field`, so a field's label renders the same
    on cards and in the Key.
- Leave `parse_inlines` for the embed `source` attribute and for metadata. Those paths
  are out of scope.

**Tests.** Add a pandoc-gated TeX test in `note_snapshot/profile.rs`, gated exactly like
the existing album TeX tests. Its fixture has:

- a Key field whose rule and label contain
  `*stars* $x$ \emph{y} <b>b</b> 100% #tag {z}`;
- a nested group whose parent label contains `*em*`.

Assert that:

- the TeX keeps the text literal (`\$x\$`, `\textbackslash`, `\%`, `\#tag`, `\{z\}`,
  `\textless{}b\textgreater{}` or the writer's equivalent);
- it contains no `\emph{stars}`, `\emph{em}`, or `\(`.

### 3. Key entries require a field that printed cards show (`album_projection.rs`)

**Defect.** The plan says a Key entry needs both of these:

1. the field is shown as chips on at least one printed card, or it is the record
   edition's group field;
2. the field has a rule, **or** one of its values printed on cards is described.

The code (`if field.rule.is_some() || !rows.is_empty()`, near `album_projection.rs:720`)
skips condition 1. So any Choices field with a rule gets an entry even when no printed
card shows it.

**Fix.** Require `used_choices.contains_key(&field.key)` as well.

**Tests.**

- A field with a rule that no printed card shows gets no entry.
- Keep the existing "rule but no described used values still gets its entry" behaviour.
- The `-S` and track filtering cases follow automatically, because `used_choices` is
  built from the printed members.

### 4. The dry-run `track:` section count counts printed sections

`AlbumEditionSummary.track_sections` is `count_track_sections(&scope.groups)`, which
counts the whole subtrack tree even when `-S` printed only part of it.

- Count the sections the edition actually prints.
- Extend the existing `-S` track test so it asserts the reduced count.

### 5. Track edition order equals the stored page's order (missing spec'd test)

The plan required this test: build a stored track page and a track edition from **one**
fixture and compare their record sequences. It does not exist. The walk order is already
shared (`walk.rs::album_walk_order`, used by both `tracks_sync.rs` and `album.rs`), but
the edition rebuilds the chapter layout in `append_track_routes`.

Add the test for two cases, and fix any mismatch it reveals:

- a parent track with its own records and nested subtracks (records out of title order,
  YAML not in convention order);
- a leaf track.

Render the stored page with the albums planner/renderer (`tracks_sync::plan_tracks` /
`track_render::render_track_with_cache`), writing the fixture to a temp vault if that
API needs one. Compare it with the edition's record order from the projected Markdown.

### 6. Docs and help

Edit `docs/highlights-create.md`:

- **§ Album editions.** Restate the Key's selection rule exactly:
  - one entry per Choices field, in schema order;
  - the field is shown as chips on at least one printed card, or is a record edition's
    group field;
  - and it has a field rule or a described value on a printed card;
  - the album edition's group field and the track edition's track field are excluded;
  - rows are only the described values that appear on printed cards, in outline
    pre-order, each as its card chip with crumbs.
- **§ Track editions.**
  - A page whose `album:` link does not resolve prints as an ordinary note.
  - List the refusal reasons, including the held outline.
  - Say that `-M` prints the stored page as written even when the track edition is
    unavailable, under the ordinary `<note-stem>_<YYMMDD>` name, with a warning.

If you change the `bob ref create --help` "Vault notes:" paragraph (`create.rs`
`command()`), run `just docs-gen` and update the CLI reference golden. Do not touch the
"unknown name exits 2" wording; `bob-cli-u6` owns it.

### 7. Verify, then land epic `bob-cli-up` (final step, same turn)

1. **Verify.**
   - `cargo fmt --all -- --check`.
   - `just check` with pandoc ≥ 3.1.11 first on `PATH`.
     - Known environmental failures are allowed: `tall_callouts…` without `pdftotext`
       (`bob-cli-uq`) and, only if the old pandoc is used, `bob-cli-ul`.
     - Everything else must pass. Do not run `just check-full`.
   - `just docs-check`.
   - A live read-only `bob ref create sase_blog_zettel/tracks/section/what -d` still
     succeeds.
2. **Epic symbols.** Run `sase bead epic-symbols bob-cli-up`. At landing time it listed
   none. For every entry now listed, resolve the symbol: wire it up, privatize it, add a
   non-test pragma, or delete it per the Symvision epic-whitelist policy. Only when a
   still-open later bead needs the exemption, re-key its Justfile line to that bead.
3. **Close** with `sase bead close bob-cli-up --note "<verification>"`. Write the note
   from this template, filling in what you actually ran:
   - Land review read the epic, all five phase beads and their notes, and commits
     `bb733114`, `79ab7539`, `911d146b`, `3d3a4183`, and `11b31ee1` against
     `plan:202612/printed_outlines.md`. It confirmed:
     - record anchors (`\hypertarget`);
     - class-based depth openers and records, the Contents indent, and
       `bookmarksdepth=5`;
     - sibling-position kickers with inclusive counts;
     - `-S` subtree selection with ancestor context;
     - ledes, the Contents rule and abstracts, and the Key;
     - Track editions: classification, refusals, the shared `album_walk_order`,
       `track_tally_head` reuse, name, title, provenance, dry run, help, and docs.
   - Integration: only the docs commits `0a873cca` and `192e38be` landed meanwhile; both
     are still accurate.
   - Land fixes (this tale): `-M` fallback for unavailable tracks, inert Key and kicker
     text, Key field-shown rule, printed-section dry-run count, and the stored-page
     order test, plus docs.
   - Gates: the results you got.
   - Follow-ups: see the LAND TRIAGE note (`bob-cli-ul` +1, `bob-cli-uq` filed,
     `bob-cli-u6` +1, two declined).

   Never pass `--force` to make the close succeed. If the close is refused for leftover
   `--epic-symbol` entries, finish that cleanup and close again.

4. Run `just symvision` if that recipe exists. Today's justfile has none; if so, say so
   in your final response.
5. Set `status: done` (it is `wip` today) in the frontmatter of the epic's plan file,
   the PLAN path that `sase bead read bob-cli-up` shows
   (`plan:202612/printed_outlines.md`).
6. `bob-cli-up` has no `parent_bead`, so nothing further lands.
