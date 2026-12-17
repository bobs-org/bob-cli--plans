---
tier: epic
title: Finish links in bob-rendered PDFs — bob-ref handler contract and link-gate,
  ladder, carry, and audit fixes
goal: The remaining bob-cli-10a work is done. obsidian://bob-ref links open the right
  reference PDF on the Mac through a handler that honors its documented contract.
  The post-render gate stops stripping links that work (the listen Play link, hand-written
  Obsidian links) and stops touching third-party PDFs, while it covers every bob-rendered
  route. Carry and the ladder have no panics or silent under-matches. The doctor audit
  reports live, uncached link health. Every bob-cli-10a phase's planned tests and
  docs exist.
phases:
- id: bob-ref-handler
  title: bob-ref protocol handler honors its contract (bob-plugins)
  size: medium
  depends_on: []
  description: 'bob-ref-handler: rewrite openBobRefUri to resolve src through source_markdown,
    validate params, pass page through, and open the note when there is no PDF. Fix
    the two protocol-registration tests, add handler tests and docs/bob-ref-uri.md,
    then build, test, and sync.'
- id: gate-fixes
  title: Link gate keeps working links and covers every bob-rendered route
  size: medium
  depends_on: []
  description: 'gate-fixes: expect the listen Play link, skip direct third-party PDFs,
    resolve hand-written obsidian://open links the way Obsidian does, URI-tolerant
    catalog filtering, gate web collections and ingest captures, turn the gate on
    in render tests, and prove that stamping keeps link annotations.'
- id: ladder-carry-fixes
  title: Ladder and carry correctness and their missing tests
  size: medium
  depends_on:
  - gate-fixes
  description: 'ladder-carry-fixes: fix the carry index panic, reference-style link
    prescan, silent collect failure, dot-path disagreements, non-ASCII check-ignore,
    honest unlink reasons, and dry-run behavior. Retire dead-code allowances and add
    the ladder, carry, and reference tests the parent plan required.'
- id: audit-and-docs
  title: Live doctor link audit, audit tests, measured backfill proposal, and docs
    links
  size: small
  depends_on:
  - bob-ref-handler
  - gate-fixes
  - ladder-carry-fixes
  description: 'audit-and-docs: re-classify vault-dependent link classes on every
    doctor run, add the missing audit fixtures, measure the real library read-only,
    propose the relink backfill with counts, and link the plugin bob-ref-uri doc.'
proposed_by: bbugyi200.apollo.bob-cli-10a.land
proposed_with: claude/opus
parent_bead: bob-cli-10a
create_time: 2026-12-17 00:36:32
status: done
bead_id: bob-cli-10a.7
---

- **PROMPT:** [prompts/202612/ref_pdf_links_finish.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/ref_pdf_links_finish.md)
- **PARENT:** [202612/ref_pdf_local_links.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ref_pdf_local_links.md)
- **BEAD:** [bob-cli-10a.7](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-10a/bob-cli-10a.7.md)

# Finish links in bob-rendered PDFs

This child epic finishes parent epic `bob-cli-10a` (plan
`plan:202612/ref_pdf_local_links.md`). Its land agent landed and audited the six phases
and found the gaps below. Every item was confirmed against the source at bob-cli
`78f810dc` and bob-plugins `bff5d71e`.

The parent epic's reviewer DECISIONS stay final and are not re-asked here:

- `image_links = file_open`
- `reference_landing = pdf`
- `carry_non_markdown = all_carriable`
- `carried_md_indexing = accept`, so there is no checkbox warning
- `decision_record = no`, so no decisions memory edits

## Already done by the parent lander (do not redo)

- The two clippy-gate errors from `bob-cli-10a.4` are fixed: `local_links/carry.rs` is a
  let-chain, and the dead `local_links::dry_run_line` wrapper is deleted. `just check`
  passes.
- Follow-up triage is recorded on `bob-cli-10a`. The docs word-budget failure in
  `docs/reference/plugins/task-status-cycler.md` (6044/6000) is pre-existing and tracked
  by `bob-cli-zb`. Do not fix it here. When `just docs-check` or `npm run docs:check`
  fails only on that budget, record it and move on.

## Governing decisions

- `decisions:code-copy-reads-render-time-catalog`: the catalog's `links[]` must equal
  what a click does. Every strip also filters `links[]`.
- `decisions:reference-sources-are-preserved-write-once` and
  `decisions:reference-renames-keep-identity`: the source store directory
  `.bob/ref-sources/<type>/<birth-stem>--<hash12>/` never moves on rename. The handler
  keys on `--<hash12>/`, never on the stem.
- `decisions:reference-ids-follow-file-stems`: `id` is only a fallback.
- `decisions:references-are-ingested-at-birth`: carried paths ride the intake commit.
- `decisions:open-pdf-writes-are-coordinated`: nothing here writes filed PDFs. The
  backfill stays a proposal.
- `decisions:mac-capture-is-a-thin-client`: no Swift changes.
- `decisions:bob-cli-releases-ride-a-daily-train`: never edit `Cargo.toml` versions or
  `CHANGELOG.md`.

## Phase `bob-ref-handler` (bob-plugins)

Open the `bob-plugins` linked repo with `/sase_repo` and read its `AGENTS.md`. The
plugin is `plugins/bob-navigation-hotkeys`, built from fragments: edit `src/` and never
hand-edit `main.js`.

Today, `src/677h-plugin-bob-ref-uri.js` compares `src` (a hash12) against `source_pdf`,
so it never matches. It also skips validation, drops `page`, shows a Notice instead of
opening the note when there is no PDF, and shipped no tests or docs. Its registration
also broke two existing tests (parent epic note #1).

### Contract

`obsidian://bob-ref?src=<hash12>&id=<ref id>[&page=<n>]`

- `src` is valid only as exactly 12 characters of `[0-9a-f]`. `page` is valid only as a
  positive integer. Ignore invalid or missing parameters; never throw on them.
- `id` arrives percent-decoded by Obsidian. Trim it.

### Resolution order

Read only from `metadataCache`; never write the vault. Skip notes under `ref_history/`:
archive notes keep their old `source_markdown` pointer, so after an overwrite an old
`src` would otherwise match the archive.

1. **`src`:** the reference note whose frontmatter `source_markdown` contains
   `--<src>/`. The pointer looks like
   `source_markdown: .bob/ref-sources/chat/ace--5d3be944e47e/source.md`, and bob's
   parser is `hash12_from_pointer` in
   `src/native/highlights_ref/local_links/reference.rs`.
2. **`id`:** the reference note whose frontmatter `id` equals `id`. Keep the existing
   basename and `ref/<id>.md` fallbacks only if they cannot pick a non-reference note.
3. **Not found:** show `Notice("Bob: reference not found (<id or src>)")`.

### Landing (`reference_landing = pdf`)

- When the reference has `source_pdf`, call
  `this.openReferencePdfPath(source_pdf, { page })`
  (`src/677-plugin-ref-pdf-open.js:455`). Omit `page` when it is absent.
- When it has no `source_pdf`, open the reference note in Obsidian.

### Tests

- Update `scripts/test-navigation-goto-task-uri.cjs` ('onload registers both read-only
  navigation protocols…', around line 831) and
  `scripts/test-navigation-open-notes-uri.cjs` ('onload registers bob-open-notes beside
  bob-goto-task', around line 691) for the three-protocol set.
- Add handler unit tests in a new `scripts/test-navigation-bob-ref-uri.cjs`, confirming
  that the `npm test` glob picks it up. Cover:
  - a `src` hit after a rename, where the stem and id differ from the store's birth
    stem;
  - an `id` fallback with a missing or invalid `src`;
  - not found, checking the Notice text;
  - malformed `src` and `page`;
  - `page` passed through to `openReferencePdfPath`;
  - a reference with no `source_pdf`, which opens the note;
  - a `ref_history/` archive note that is never chosen.

### Docs

- Add `docs/bob-ref-uri.md` beside `docs/open-notes-uri.md`, covering the contract,
  resolution order, landing, and failure Notice.
- Add the page to `docs/nav.yml` and to the read-only URI line in `docs/index.md`.
- Keep `docs/bob-navigation-hotkeys.md` at or below its current word count. It has about
  2 words of headroom; `bob-cli-rs` tracks that.

### Gate

1. Run `npm run build`, `npm test`, and `npm run docs:check`. The word-budget failure
   noted above is the only allowed docs:check failure.
2. Commit in bob-plugins.
3. Run `bob plugins sync`. If sync refuses an overwrite, follow `AGENTS.md` and never
   pass `-F` on your own.

## Phase `gate-fixes` (bob-cli)

The files involved are `src/native/highlights_ref/link_gate.rs`, `create.rs`,
`note_snapshot/profile.rs`, `clip.rs`, `collection.rs`, `ingest.rs`, and
`meetings/profile.rs`.

### Listen Play link

`play_uri` (`create.rs`, near `bound_audio_path`) binds `lib/<type>/<stem>.mp3` for
intake creates, or `audio.dest` for library creates. The audio is copied only at install
(`stamp.rs`), after the gate runs, so the production gate strips the Play link as
`goto_missing`. Overwrite (`overwrite_play_uri`) and vault-note snapshot renders have
the same problem.

- Pass the bound companion-audio vault-relative path into `GateContext` as an expected
  path, the same way `carry_rel_paths` is passed. Do this on every route that renders a
  Play URI.
- Add a regression test that renders a listen card with a real pandoc or a Play-link PDF
  fixture, and assert that the Play annotation survives the gate.

### Direct-PDF captures

Both gate sites in `clip.rs` (around lines 384 and 934) run before `is_direct_pdf` is
known. That gates and re-saves third-party PDFs, which violates parent R2.

- Move each gate after the kind is known, and skip it when `response.kind == "pdf"`.
- Add a test proving a direct-PDF capture's bytes are untouched.

### Hand-written `obsidian://open` links

Rung 1 keeps these links byte-exact. But `classify_obsidian` requires
`vault_root.join(file)` to be a regular file under `symlink_metadata`, so it strips
links that Obsidian opens. Resolve them the way Obsidian does:

- Accept `file` as a vault path with or without `.md`.
- Accept a bare note name (no `/`) when exactly one vault note has that basename.
- Follow symlinks that stay inside the vault.
- Classify a link whose `vault=` names a vault other than bob's as `ok_uri`.

Keep bob's own baked links strict. Add tests for each accepted form and for a genuinely
dead link, which must still be stripped.

### Catalog filtering

`link_gate::filter_catalog` compares URIs as exact strings. Use the
`pdf_links::same_uri` equivalence, so that a stripped link with spaces or non-ASCII
characters also leaves `links[]`. Add a test.

### Route coverage

The parent plan requires the gate on web-collection renders, and they skip it today
(`collection.rs`: parts captured around line 1688 and composed without a gate).

- Gate each non-PDF captured part, or the composed PDF, before stamping.
- Do the same for the URL-ingest web capture (`ingest.rs`, around line 1776).
- Inventory the audiobook and podcast dossier renders (`create/audiobook_route.rs`,
  `create/podcast_route.rs`). Gate them if bob renders their PDF; if not, say why in the
  phase note.
- Wherever a gated route records a catalog, filter its `links[]` too. The web-article
  route in `clip.rs` prints warnings today but never filters.

### Tests turn the gate on

- The test-only `render_temp_pdf` and the `render_note_pdf` and `render_meeting_pdf`
  tests pass no vault today, so the `cfg!(test)` gate never runs. Give them a temp vault
  so any finding fails the test.
- Use `link_gate::assert_gate_clean` with positive minimum counts in the local-links
  render tests: kept, vault, carried, and bob-ref.
- Remove the blanket `#[allow(dead_code)]` on `GateStats`, `GateStats::is_ok`, and
  `GateOutcome.stats` by using those items or deleting them.

### Stamp preservation

Extend the real marker-stamp path tests in `stamp.rs` (not only a lopdf load and save)
to prove that stamping keeps an `obsidian://open` annotation and an `obsidian://bob-ref`
annotation.

### Verification

Run `just check`. When docs change (`docs/highlights-create.md`, the gate paragraph),
also run `just docs-check`; the word-budget failure is the only allowed one.

## Phase `ladder-carry-fixes` (bob-cli)

The files involved are `src/native/highlights_ref/local_links.rs`,
`local_links/carry.rs`, `local_links/reference.rs`, `create.rs`, and
`docs/highlights-create.md`.

### Correctness fixes

1. **Carry index panic.** In `carry::prepare`'s install loop, a refused candidate whose
   target starts with `"image in "` records only the embedded-image entry. A direct link
   to the same image keeps its stale candidate index in `linked_paths`, so
   `local_links.rs` `plan.files[*index]` panics or picks the wrong file.
   - Map every refused candidate's `linked_targets` to `Err(reason)`.
   - Let a target resolve only to an index in `plan.files`.
   - Add a regression test: a carried `.md` embeds `Shot.png`, which is also linked
     directly after the `.md`, and the image is refused.
2. **Reference-style links.** `has_link_candidates` misses documents whose only links
   are reference-style (`[x][1]` plus `[1]: ../sibling.md`).
   - Also treat `]:` and `][` as candidates. It may over-match; it must never
     under-match.
   - Add a test.
3. **Silent collect failure.** When the collect pandoc pass or its workdir fails, print
   one `warning:` naming the failure. Leave `files[]` absent ("unrecorded"), not `[]`.
4. **Dotfiles.** Make rung 3 and the gate agree: a vault target whose file name starts
   with `.` is not a vault link. Carry refuses any source whose destination relative
   path has a dot component, because Obsidian does not open those paths and the gate
   strips them. It drops to rung 6 with a clear reason.
5. **Non-ASCII ignore check.** Carry's single `git check-ignore` must handle non-ASCII
   paths. Use `-z` (NUL-separated input and output) or `-c core.quotePath=false`. Add a
   UTF-8 filename test.
6. **Honest reasons.**
   - Construct `UnlinkReason::UnsupportedFileType` for existing non-carriable targets,
     and remove its `#[allow(dead_code)]`.
   - Never report an existing file as `missing`. When carry is unavailable
     (`-o`/External output), give a distinct reason instead.
   - Malformed `%` escapes and control characters are not "outside the source
     repository".
   - Opt-out (`bob-local-links: false`) unlinked records carry a reason.
   - Remove `ManifestEntry.title`'s `#[allow(dead_code)]` by using the field or dropping
     it.
7. **Dry run.**
   - `--dry-run` must not copy carried files anywhere, including scratch. Hash and plan
     only.
   - The Markdown `-f overwrite -d` path must print the same `files:` line as create's
     dry run.
   - A vault-note `-M` dry run must keep the help text's "without running pandoc"
     promise, or the help text must be corrected (`just docs-gen` and `just docs-check`
     if help changes).
8. **Docs.** `docs/highlights-create.md` says carried files are "installed with the
   saved source before the PDF". In create and overwrite, the store is written after the
   PDF. Correct the sentence.

### Missing tests the parent plan required

- **Ladder:**
  - The `warning:` lines are printed.
  - The `source.md` digest is unchanged.
  - The on-disk `code.json` `links[]` holds the post-rewrite URIs, and `files[]` records
    every outcome.
  - A genuinely wrapped link in the hostile fixture.
  - A dot-directory target.
  - A dry-run test.
- **Carry:**
  - An oversize file (use a sparse file or a lowered test threshold) is unlinked.
  - The carried paths appear in the actual intake commit, not only
    `carried_paths_for_pdf`.
  - Dry run writes nothing.
- **Reference:**
  - Match (b) by `source.origin` and by `source.repo` (remote plus path).
  - A positive match (c): a unique id equals the stem and the first H1 equals the title.
  - A rename case that truly cannot match by digest.

### Verification

Run `just check`, and `just docs-check` when docs change.

## Phase `audit-and-docs` (bob-cli)

The files involved are `src/native/highlights_ref/doctor.rs`, `docs/ref.md`, and
`docs/highlights-create.md`.

1. **Live classification.** The per-host cache (`~/.cache/bob-cli/ref-pdf-links.json`)
   is keyed only by PDF path, size, and mtime, but `obsidian_open` and `bob_ref` depend
   on the vault. Cache only the PDF-derived facts: each annotation's URI or action kind,
   its page, and whether a named destination exists. Re-classify the vault-dependent
   classes on every run. Add a test where a link target is deleted after the first run
   and the second run reports it.
2. **Fixtures.** Add audit fixtures for `goto_missing` and a real `unknown_scheme`, plus
   a test of the row and top-10 warning text.
3. **Measurement.** Measure the cold and warm `bob ref doctor` runs on the real library,
   read-only (the cache lives outside the vault). Record the time and the `pdf links:`
   breakdown in the phase note. Then record a `PROPOSED FOLLOW-UP:` for the
   approval-gated relink backfill, with the measured counts. That backfill uses
   coordinated `.forMerging` writes, is dry-run by default, and lands in one scoped
   commit (parent R7, `decisions:open-pdf-writes-are-coordinated`). Never write filed
   PDFs in this phase.
4. **Docs.** Once `bob-ref-handler` has landed and its page is assembled, link the
   plugin's page from the rung-4 section of `docs/highlights-create.md` as
   `reference/plugins/bob-ref-uri.md`. Update `docs/ref.md` if the audit row's wording
   changes. Run `just docs-check`; the word-budget failure is the only allowed one.

Run `just check`.

## Verification

- bob-cli phases: `just check` (fmt, gated clippy, every test binary), plus
  `just docs-check` when docs or help change. Never run `just check-full` unless asked.
- bob-plugins phase: `npm run build`, `npm test`, `npm run docs:check`, and
  `bob plugins sync`.
- **Mac acceptance, by Bryan, after this epic lands** (unchanged from the parent plan):
  1. Re-render one swarm synthesis.
  2. Click one carried `.md`, `.png`, and `.svg`; one `bob-ref` link with Obsidian
     closed and again with it open; one vault `obsidian://open` link; one `https` link;
     and one listen Play link.
  3. Confirm that no -50 dialog appears.
