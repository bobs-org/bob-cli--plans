---
tier: epic
title: Links in bob-rendered PDFs land or print as text
goal:
  Every clickable link in a PDF that bob renders opens something useful (a vault file, a
  reference's PDF, a carried copy, or a web URL), anything bob cannot make open prints
  as plain text with a create-time warning, and bob ref doctor reports the dead links
  still in the existing library.
decisions:
  image_links:
    ask:
      Should a link to an image open the original file instead of jumping to the printed
      figure?
    choices:
      file_open:
        Opens the carried PNG/SVG in Obsidian, original bytes one drag away; return
        links unchanged
      figure_jump:
        Jumps to the printed figure with a return pill; swap moves after image_guard; no
        original
    default: file_open
    why:
      The incident asks the reader to attach the original screenshot; a figure jump
      cannot give it.
    answer: file_open
  reference_landing:
    ask:
      Should a link to a report that became a reference open its PDF in Highlights
      rather than its note?
    choices:
      pdf:
        Handler calls openReferencePdfPath; reading stays in Highlights, note fallback
        off-Mac
      note: Handler opens the reference note in Obsidian; the PDF is one more click away
    default: pdf
    why:
      The reader clicked inside a PDF; staying in the same reading app is least
      surprising.
    answer: pdf
  carry_non_markdown:
    ask:
      Should images, SVG, PDF, audio, and video targets be carried too, not only
      Markdown?
    choices:
      all_carriable:
        Carry md plus image, svg, pdf, audio, video; Mac acceptance confirms non-md
        opens
      markdown_only:
        Carry only .md; image and media links print as plain text with a warning
    default: all_carriable
    why:
      49 dead links are images and Obsidian opens attachments natively; acceptance can
      drop a type.
    answer: all_carriable
  carried_md_indexing:
    ask:
      Should carried Markdown stay indexable by Obsidian plugins (Dataview, Tasks)
      without extra warnings?
    choices:
      accept:
        Carried .md stays byte-exact; bob walkers and Obsidian search/graph already skip
        it
      warn:
        Also warn at create time when a carried .md holds '- [ ]' lines; bytes still
        unchanged
    default: accept
    why:
      Research reports rarely hold task checkboxes, and _generated/ is already excluded
      elsewhere.
    answer: accept
  decision_record:
    ask:
      Publish a decisions record "Links in bob PDFs land or print as text" when the epic
      lands?
    memory:
      - decisions
    default: false
    answer: false
phases:
  - id: bob-ref-uri
    title: obsidian://bob-ref handler in bob-navigation-hotkeys
    size: small
    depends_on: []
    description:
      "bob-ref-uri: add a read-only bob-ref protocol handler in bob-plugins that
      resolves src then id and lands via openReferencePdfPath, with tests, docs, and
      plugin sync."
  - id: ladder
    title: Render-time link ladder for vault paths and plain-text fallbacks
    size: medium
    depends_on: []
    description:
      "ladder: collect, resolve-in-Rust, and swap local links before code_catalog (rungs
      0-3 and 6), with the opt-out, files: line, warnings, dry-run, code.json
      files/source.repo, docs, and fixtures."
  - id: gate
    title: Post-render link gate on every bob-rendered PDF
    size: medium
    depends_on:
      - ladder
    description:
      "gate: shared lopdf link classifier run on each fresh render before cataloging or
      filing; strips and warns in production, fails tests, keeps catalog equal to PDF."
  - id: carry
    title: Carry linked files into _generated/ref-files
    size: medium
    depends_on:
      - gate
    description:
      "carry: rung 5 write-once copies of linked outside-vault files plus one hop of
      images, under attachment guards, in the source store's lifecycle and intake
      commit."
  - id: reference
    title: Bake obsidian://bob-ref links for references
    size: medium
    depends_on:
      - bob-ref-uri
      - carry
    description:
      "reference: rung 4 unambiguous matching of reference sources by digest,
      origin/repo path, or stem plus H1, baking bob-ref URIs the gate can validate."
  - id: audit
    title: Link audit row in bob ref doctor
    size: small
    depends_on:
      - gate
    description:
      "audit: read-only pdf links doctor row classifying every bob-rendered reference
      PDF with the gate classifier, plus carried-copy drift warnings and docs."
proposed_by: bbugyi200.apollo.research.9j.plan
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-16 16:02:53
status: wip
---

- **PROMPT:**
  [prompts/202612/ref_pdf_local_links.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/ref_pdf_local_links.md)

# Links in bob-rendered PDFs land or print as text

Task: `bob#^fix-ref-pdf-links` ("Fix `bob ref create` PDFs so all links always work!").
Source: the lead's consolidated research report
`research:202612/ref_pdf_local_links/ref_pdf_local_links__final.md`. It says to build
this, and this plan adopts its recommended solution.

## Problem

The Markdown route passes every non-`#` link through to pandoc unchanged
(`docs/highlights-create.md`, "Local links and return pills": "Non-`#` links |
Untouched"). Pandoc/hyperref then writes relative paths as scheme-less `/URI`
annotations, and those can never open. Clicking one in Highlights raises the macOS "-50"
dialog. The reader `markdown+autolink_bare_uris` (`code_catalog.rs`) also turns bare
`create.rs:7584` text into false links with scheme `create.rs`. Directory targets become
garbage `/GoToR` actions. `code_catalog.lua`'s `is_uri_target` records only targets that
have a scheme, so `bob ref links` and the Copy card never see these links. The research
scanned all 981 library PDFs: 241 of them carry at least one link that cannot work
(1,279 relative-path links, 10 false `file:line` autolinks, and 13 `GoToR` actions). 903
of those links point at sibling reports in ephemeral research checkouts, and 284 point
at files that are already references.

## Requirements baseline (adopted from the report, not relitigated)

- **R1 Guarantee:** every clickable link in a bob-rendered PDF opens something. A target
  bob cannot make open prints as plain text with a create-time `warning:`. Third-party
  web link rot is out of scope.
- **R2 Scope:** every bob-rendered route. PDFs that are stamped as-is (papers, arXiv,
  URL PDFs) are excluded.
- **R3:** links are bob-authored output, so bob owns every target it bakes.
- **R4:** bare `file:line` autolinks become links only for known schemes, and directory
  targets are demoted to text.
- **R5:** rewrites happen only in the pandoc AST. `source.md` stays byte-identical, and
  nothing string-replaces Markdown or PDF bytes.
- **R6:** a post-render link gate checks the actual PDF annotations.
- **R7:** backfilling the existing library is audit-first. Writes need Bryan's approval
  after he reads the audit, so they are a follow-up.
- **R8:** no opt-out may keep a scheme-less URI. With `bob-local-links: false`, paths
  print as text.

## Where the code differs from the report (follow the code)

- `bob ref doctor` already exists (`highlights_ref::doctor::doctor_vault`, with library
  rows in `append_library_doctor_rows`). The audit is a new row there, not a new
  command.
- The existing `obsidian://open` builders (`note_snapshot::resolve::percent_encode`,
  `render_uri_template`, `DEFAULT_OBSIDIAN_URI_TEMPLATE`) put a fragment inside the
  encoded `file` parameter (`file=Note.md%23Heading`), not as a trailing `#frag`. Reuse
  those builders unchanged.
- The note-snapshot route (`note_snapshot::profile::render_note_pdf`, `note.lua`)
  already resolves its own links (`links: N resolved · M unresolved`) through
  `VaultLinkResolver`. The ladder therefore targets `render_temp_pdf_from` in
  `create.rs`, which serves plain `.md` and `-M/--plain`. The gate covers every route.
- The report's `files:` line omits vault links. This plan prints every nonzero class:
  `files: 2 in vault · 1 reference · 3 carried (412.6 KiB) · 1 unlinked`.

## Governing decisions

- `decisions:code-copy-reads-render-time-catalog`: resolve inside the pandoc render with
  a collect → resolve-in-Rust → swap pattern and no second Markdown parser for document
  links. The catalog records the final URIs, so copying a link equals clicking it.
- `decisions:reference-sources-are-preserved-write-once`: `source.md` stays write-once.
  Carried files are write-once too and live outside `lib/`.
- `decisions:note-snapshots-freeze-the-print-source-set`: freeze what a print reads, at
  render time.
- `decisions:references-are-ingested-at-birth`: carried paths join the same scoped
  intake commit as the PDF, note, and store.
- `decisions:reference-renames-keep-identity` and
  `decisions:reference-ids-follow-file-stems`: stems and ids move on rename, so baked
  reference links key on the source-store `hash12`, with `id` as a fallback.
- `decisions:open-pdf-writes-are-coordinated`: the only allowed path for the deferred
  backfill. This epic never writes filed PDFs.
- `decisions:mac-capture-is-a-thin-client`: no resolution logic in Swift.
- `decisions:bob-cli-releases-ride-a-daily-train`: no version or CHANGELOG edits.
  `code.json` changes are additive and need no `!`.

## Design summary

**The ladder.** Each link in document order takes the first rung that matches:

| Rung | Target                                                    | Result                                                                            |
| ---- | --------------------------------------------------------- | --------------------------------------------------------------------------------- |
| 0    | `#anchor`                                                 | Untouched; `return_links.lua` keeps owning it                                     |
| 1    | `http`, `https`, `mailto`, `tel`, `obsidian`              | Kept byte-exact                                                                   |
| 2    | Any other scheme, including bare `file:line` autolinks    | Plain text; explicit (non-autolink) ones warn                                     |
| 3    | Path inside the vault (not a dot directory)               | `obsidian://open` on the live file; a `.pdf` under `lib/` falls through to rung 4 |
| 4    | A bob reference's source (phase `reference`)              | `obsidian://bob-ref?src=<hash12>&id=<id>`                                         |
| 5    | Existing carriable file outside the vault (phase `carry`) | Copied to `_generated/ref-files/…`, then `obsidian://open`                        |
| 6    | Anything else                                             | Plain text (a Span of the link content) plus one `warning:` per distinct target   |

**Matching is conservative:**

- Resolve against the source file's directory, after splitting off the query and
  fragment.
- Percent-decode well-formed segments once.
- Reject encoded separators, control characters, symlink escapes, and paths that leave
  the source's git toplevel. With no git toplevel, the boundary is the source's
  directory.
- Never fuzzy-match.

**Beauty.** No new chrome:

- Resolved links keep the one link ink (`BobLinkInk`).
- Unresolved links lose their color and read as prose, like dead `#` links do today.
- No new create flag and no new subcommand.

## Defaults for the report's other open questions

The schema allows five decisions. These lower-stakes open questions from the report are
fixed to its recommended defaults:

- **Backfill writes (open question 7).** A follow-up, not a decision here. By the
  report's own rule, rewriting dead links in existing PDFs waits until Bryan has read
  the audit, and this epic is what produces that audit. The relink then gets its own
  approval-gated plan: coordinated `.forMerging` writes, dry-run by default, one scoped
  commit.
- **Vault growth (open question 5).** Accepted under the caps in phase `carry`: at most
  200 files per render, warning at 50 MiB or more, refusing at 95 MiB or more per file.
  The estimate is tens of MB over the library's life.
- **PDFKit drift (open question 6).** Accepted. The marker-stamp tests and the `audit`
  row (re-run after macOS upgrades) cover it. Create does not re-classify the stamped
  PDF.
- **Missing fourth report (open question 8).** Proceed. Three independent reports
  converged, and the lead verified every contested claim.

## Phases

### Phase `bob-ref-uri`: obsidian://bob-ref handler (bob-plugins)

Work in the `bob-plugins` linked repo; open it with `/sase_repo` and read its
`AGENTS.md`. Plugin: `plugins/bob-navigation-hotkeys`. This plugin uses the fragment
build, so edit `src/` fragments and never hand-edit `main.js`.

- Register a third read-only handler next to `bob-goto-task` and `bob-open-notes` in
  `src/490-plugin-lifecycle.js`:
  `registerObsidianProtocolHandler("bob-ref", params => …)`.
- Put the logic in a new fragment, for example `src/677h-bob-ref-uri.js`, listed in
  `src/fragments.json`. Keep it at 1000 lines or fewer.
- Contract: `obsidian://bob-ref?src=<hash12>&id=<ref id>[&page=<n>]`.
  - Validate `src` as 12 lowercase hex characters and `page` as a positive integer.
  - Invalid or missing parameters are ignored, never thrown on.
- Resolution order:
  1. The reference note whose frontmatter `source_markdown` contains `--<src>/`. This
     segment survives renames.
  2. The note whose frontmatter `id` equals `id`.
  3. Otherwise show a Notice: `Bob: reference not found (<id or src>)`.

  Use `metadataCache`; never write the vault.

- Landing (decision `reference_landing`):
  - `pdf`: call the existing `openReferencePdfPath(source_pdf, { page })`
    (`src/677-plugin-ref-pdf-open.js`). It already opens Highlights, jumps pages via
    Hammerspoon, and falls back when there is no PDF or no macOS. A reference without
    `source_pdf` opens its note.
  - `note`: open the reference note in Obsidian.
- Tests: unit tests next to the existing protocol-handler and ref-pdf-open tests,
  covering:
  - a `src` hit after a rename (the stem differs from the id),
  - an `id` fallback,
  - not found,
  - malformed parameters,
  - `page` pass-through,
  - a reference with no PDF.
- Docs: add `docs/bob-ref-uri.md` beside `docs/open-notes-uri.md`, add it to the docs
  inventory and nav, and run `npm run docs:check`.
- Gate: run `npm run build`, `npm test`, and `npm run docs:check`; commit in
  bob-plugins, then run `bob plugins sync`. If sync refuses an overwrite, follow
  `AGENTS.md` and never pass `-F` on your own.

### Phase `ladder`: render-time resolution, rungs 0–3 and 6 (bob-cli)

New module `src/native/highlights_ref/local_links.rs`, with Lua filters under
`src/native/highlights_ref/`.

1. **Collect.** Add a prepass that runs pandoc with the same reader
   (`MARKDOWN_PANDOC_READER`) and a `local_links_collect.lua` filter. It records every
   `Link` in document order: target, title, and whether it is a bare autolink (a pandoc
   autolink has the `uri` class). Reuse the `diagrams_collect.lua` prepass if both can
   share one pandoc invocation cleanly. Otherwise run a separate cheap prepass, skipped
   when the source has no `](` and no bare-URI candidates.
2. **Resolve in Rust.** Classify each distinct target through rungs 0, 1, 2, 3, and 6
   using the matching rules above.
   - Rung 3 detects a vault path by canonicalizing the target and checking that it sits
     under the configured vault (`bob_dir`) and outside every dot directory.
   - Rung 3 builds the URI with `note_snapshot::resolve::percent_encode` and
     `render_uri_template` (default template, vault name from config, as the snapshot
     route does).
   - The fragment is appended inside the `file` parameter, matching the snapshot
     builder.
   - A `.pdf` under `lib/` is left for rung 4. Until phase `reference` lands it is a
     plain vault link, and that is acceptable.
   - Structure the resolver as an ordered rung list returning
     `LinkOutcome { Keep, Vault, Unlinked { reason } }`, so that `carry` and `reference`
     each add one rung and one variant in their own submodule (`local_links/carry.rs`,
     `local_links/reference.rs`).
3. **Swap.** `local_links.lua` reads the resolution table through a metadata path, the
   same way the diagrams swap reads `results`. It rewrites `Link.target`, or replaces
   the Link with `pandoc.Span(link.content)` for rung 2 and rung 6. Add it to
   `RenderFilters` and pass it in `render_temp_pdf_from` **immediately before
   `code_catalog`**, so the catalog, `bob ref links`, and the Copy card record final
   URIs. Update every `RenderFilters` construction site, including tests.
4. **Opt-out.** Frontmatter `bob-local-links: false` skips rewriting. Every non-rung-0
   and non-rung-1 link then prints as plain text (R8), and the summary line reads
   `files: off (bob-local-links: false)`.
5. **Output.**
   - On success, after the `links:` line, print `files: …` listing the nonzero counts
     for in vault, reference, carried, and unlinked. Print it only when the document had
     local targets.
   - Print one `warning:` per distinct unlinked target with a short reason (`missing`,
     `directory`, `outside the source repository`, `unsupported file type`,
     `unknown scheme <s>`) and an occurrence count when greater than 1.
   - `--dry-run` prints the same `files:` plan line without rendering, following
     `diagrams::dry_run_line`.
6. **Manifest (additive, `code.json` v1).**
   - Add a `files` array to `StoredCatalog`. Absent means unrecorded; empty means
     checked and none. Each record holds `target` (as authored), `kind`
     (`vault | reference | carried | unlinked`), the landing `path` or `uri`, `sha256`,
     `bytes`, and `reason` for unlinked records.
   - Add `source.repo` (`remote`, `path`, `commit`) to `StoredSource`. Fill it from the
     source's git toplevel when one exists. It is optional, so older clients still
     parse.
   - Extend `bob ref links` and `ref_library::code` readers only if they must, and keep
     their existing URI ordinals and raw-byte output stable.
7. **Docs.**
   - Rewrite the "Non-`#` links | Untouched" row and the surrounding sentences in
     `docs/highlights-create.md`.
   - Add a "Local file links" eligibility table in the same style.
   - Document `bob-local-links: false` and the `files:` line.
   - If help text changes, run `just docs-gen`, then `just docs-check`.
8. **Tests.** Use an incident-shaped fixture: four relative links (two images, one SVG,
   one sibling `.md`), one in-vault note link, one https link with a query and fragment,
   bare `src/x.rs:12` text, a directory link, and a missing file. Also use a hostile
   fixture: duplicate basenames, UTF-8 names, encoded separators, a symlink escape,
   wrapped links, and `bob-return-links: false`. Assert:
   - no scheme-less `/URI`, `/GoToR`, or `/Launch` in the rendered PDF;
   - https bytes are identical;
   - the vault link is exactly the snapshot-builder URI;
   - dead targets have no annotation and print a `warning:`;
   - bare `file:line` text is never a link;
   - `#` return-link pairing counts are unchanged;
   - the `source.md` digest is unchanged;
   - `code.json` `links[]` holds post-rewrite URIs and `files[]` records every outcome.

> [!decision] image_links = figure_jump The swap filter runs after `image_guard` instead
> of before `code_catalog`. It rewrites a link whose image target is printed as a Figure
> in this document into a `#` link to an anchor Span placed inside that Figure's
> content, so `return_links.lua` pairs it. `code_catalog_report.lua` then walks the
> final URIs. Image targets that are not printed fall through to `carry`.

### Phase `gate`: post-render link gate (bob-cli)

New module `src/native/highlights_ref/link_gate.rs` with a classifier shared with phase
`audit`.

- **Classifier.** Use lopdf over a PDF's `/Annots`, reusing the walks in `pdf_links.rs`
  and `pdf_dests.rs`. Each link action gets one class:
  - `ok_uri`: rung-1 schemes;
  - `obsidian_open`: the decoded `file` exists in the vault, or is in this render's
    carry plan once `carry` lands;
  - `goto_ok`: the named destination exists in the name tree;
  - `scheme_less`;
  - `goto_missing`;
  - `goto_r`;
  - `launch`;
  - `unknown_scheme`.

  Phase `reference` adds `bob_ref`. The classifier must take its context (vault root,
  carry plan, reference lookup) as parameters, so the doctor can call it without a
  render.

- **Wiring.** Run the gate on the freshly rendered temp PDF, before
  `code_catalog::build` maps pages and before any hashing, stamping, or filing. Wire it
  into `render_temp_pdf_from`, `note_snapshot::profile::render_note_pdf`, and
  `render_profile_pdf`, and into any other pandoc → reference-PDF call site the phase
  finds by inventory. Web-article and web-collection renders get the gate. If that
  inventory finds scheme-less URIs surviving there, record a `PROPOSED FOLLOW-UP:` on
  the phase bead to absolutize against the article URL rather than widening scope.
- **On a violation in production:**
  - remove the offending link annotation with lopdf (the text keeps its ink; this is a
    safety net, not the primary mechanism);
  - drop the matching entry from the catalog's `links[]` so copy still equals click;
  - print `warning: removed a link that could not open: <uri> (p. N)`.
- **In tests,** any gate finding is a failure. Add a shared test helper that every
  render test can call, and assert positive outcomes (counts of kept, vault, and later
  carried and reference links) so that flattening every link cannot pass.
- Extend the existing lopdf marker-stamp tests to prove the stamp preserves the new
  annotations. Do not re-classify the stamped PDF on every create; the `audit` row
  catches later drift.
- Docs: one paragraph in `docs/highlights-create.md` on the gate's guarantee and its
  warning.

### Phase `carry`: carried files, rung 5 (bob-cli)

Submodule `local_links/carry.rs`, plus wiring in create/intake.

- **Destination.**
  `_generated/ref-files/<ref_type>/<stem>--<hash12>/<path relative to the source's git toplevel>`,
  where `hash12` is the source-store key (`source_store::hash12_for` over the bytes
  pandoc consumes). With no git toplevel, use the path relative to the source's
  directory. `_generated/` needs no changes: Obsidian opens it; `native.rs` excludes it
  from bob walkers; `.obsidian/app.json` filters it from search and graph; and the vault
  `.gitignore` allowlists the carriable types.
- **Eligibility** (decision `carry_non_markdown`):
  - `all_carriable`: `md`, `png`, `jpg`, `jpeg`, `gif`, `webp`, `svg`, `pdf`, audio, and
    video.
  - `markdown_only`: `.md` only.

  Also carry one hop of local images embedded in each carried `.md`. Find them with
  `pulldown-cmark` (already a dependency); that file is read by Obsidian, not pandoc, so
  this does not violate the no-second-parser rule for document links. Go no deeper.

- **Guards.**
  - Carry at most 200 files per render.
  - Reuse the attachment guard thresholds and planner (`docs/attachments.md`, "Copy
    safeguards": warn at 50 MiB or more, refuse at 95 MiB or more).
  - Run one `git check-ignore` over every destination.
  - Apply the same containment rules as the ladder.
  - A refused file drops to rung 6 with a reason (`too large`, `would not sync`,
    `cap reached`).
- **Checkbox lines.** Applies only if decision `carried_md_indexing` = `warn`: when a
  carried `.md` contains `- [ ]` lines, print one `warning:` naming the carried path,
  and still copy the bytes unchanged.
- **Write-once.** Matching bytes reuse the existing copy. A mismatch refuses
  replacement, and that link drops to rung 6 with `carried copy differs (<path>)`.
  Renames and retypes never move carried files.
- **Lifecycle.**
  - Carried files follow the source store's lifecycle exactly: stage them in scratch
    with the store and install them into the vault before the PDF is installed.
  - They join the scoped intake commit's path set (`intake.rs`), and queued (`xlib/`)
    creates leave them for `bob ref scan -i` just like the store.
  - A failed render or `--dry-run` copies nothing.
- **Gate.** Pass the carry plan into the gate's `obsidian_open` check.
- **Manifest and output.**
  - `files[]` records `carried` entries with `path`, `sha256`, and `bytes`.
  - The `files:` line shows `N carried (<size>)`.
- **Docs and tests.**
  - Add carried rows to the "Local file links" table and describe the carry store.
  - Tests: the sibling `.md` and its embedded figure are carried; bytes match the
    recorded sha256; a re-render reuses the copy; changed bytes refuse replacement; an
    oversize or ignored file is unlinked; the carried paths appear in the intake commit;
    and dry-run writes nothing.

### Phase `reference`: obsidian://bob-ref links, rung 4 (bob-cli)

Submodule `local_links/reference.rs`. Requires phase `bob-ref-uri` to have been merged
and synced; the handler must exist before bob-cli bakes its first `bob-ref` link.

- **Match, before rung 5 and on the rung-3 `lib/*.pdf` fall-through.** Matching is
  unambiguous only:
  - **(a)** The target file's sha256 has its first 12 characters equal to a store
    directory `.bob/ref-sources/*/*--<hash12>/`, and the full digest of that store's
    `source.md` matches.
  - **(b)** The target equals a stored `code.json` `source.origin`, or matches
    `source.repo` (`remote` plus repo-relative `path`).
  - **(c)** Exactly one reference id equals the file stem, **and** the file's first H1
    equals that reference's title after trimming.
  - A `lib/*.pdf` target matches the reference whose `source_pdf` is that path.

  Look up references through the read-only `ref_library` index. Build the store-digest
  index lazily, only when the document has local targets.

- **URI.** `obsidian://bob-ref?src=<hash12>&id=<percent-encoded id>`. Omit `src` when
  the reference has no source store; the handler then falls back to `id`. Drop the
  fragment and record that in the `files[]` record. `&page=` is a follow-up.
- **Gate.** Add the `bob_ref` class: `src` names an existing store and a reference
  resolves, or `id` resolves.
- **Output and docs.**
  - The `files:` line counts `reference`.
  - Document the rung in `docs/highlights-create.md` and link the plugin's `bob-ref-uri`
    doc.
- **Tests.** The incident's `claude_weekly_reset_expiry.md` case resolves by (a). Also
  test a rename case (the stem differs from the id), a stem collision without an H1
  match (no fuzzy landing on an unrelated reference), and a `lib/*.pdf` link.

### Phase `audit`: link audit row in `bob ref doctor` (bob-cli)

- Add a library row in `append_library_doctor_rows`. For each bob-rendered reference
  (one with a `source_markdown` pointer), classify its PDF's links with the `gate`
  classifier, read-only. Print `pdf links: ok (N PDFs checked)` or
  `pdf links: 241 of N PDFs carry 1,302 links that cannot open (1,279 relative · 10 file:line · 13 GoToR)`,
  and add one warning listing up to the 10 worst references.
- Measure the cold run on the real library, read-only. If it exceeds about 5 s, add a
  per-host cache keyed by path, size, and mtime under bob's cache directory. Never write
  into the vault.
- Report carried files whose bytes no longer match the `files[]` sha256 (hand-edited
  copies) as a separate warning. This is how drift in indexable carried Markdown
  surfaces (decision `carried_md_indexing`).
- No new flag. If a detail listing proves necessary, read `cli_rules.md` first and
  record it as a `PROPOSED FOLLOW-UP:`.
- Update `docs/ref.md` (the doctor rows) and update the doctor `after_help` only if its
  sentence becomes incomplete. Run `just docs-gen` and `just docs-check` if help
  changes.
- Tests: fixture PDFs with each dead class, a clean PDF, and a carried-file mismatch.
- If decision `decision_record` is `true`, this phase also authors the record through
  `/sase_memory_write`, cites this plan and the research report, and runs
  `sase memory init`.

## Verification

- Every bob-cli phase: `just fmt`, `just lint`, `just test` (or the relevant
  `cargo test` subsets first, then the full gate), and `just docs-check` when docs
  change.
- bob-plugins phase: `npm run build`, `npm test`, `npm run docs:check`, and
  `bob plugins sync`.
- **Mac acceptance, by Bryan, once after `reference` ships.** Re-render one swarm
  synthesis. Click one carried `.md`, one carried `.png`, one carried `.svg`, one
  `bob-ref` link with Obsidian closed and once with it open, one vault `obsidian://open`
  link, and one `https` link. Confirm no -50 dialog. Then save annotations in
  Highlights, sync, reopen, and re-click. If a non-Markdown type misbehaves, flip
  `carry_non_markdown` for that type.

## Follow-ups (not in this epic)

- Approval-gated relink backfill of existing PDFs through coordinated `.forMerging`
  writes, dry-run by default, one scoped commit, after Bryan reads the audit. Phase
  `audit` records it as a `PROPOSED FOLLOW-UP:` with the measured counts.
- Heading→page anchors so `bob-ref` links can carry `&page=`.
- A Bob Refs "Originals" export row in bob-mac-capture (a byte-exact file export from
  the Copy card).
- GitHub-permalink fallback for non-carriable code and data targets (26 links today).
- Highlights shows `(null):` above bob's marker note because the marker `/Text`
  annotation has no `/T`. This is cosmetic and needs its own check.
