---
tier: tale
size: medium
title: Finish book project birth so every birth is settled, linked, and honors -c
goal:
  Fix the four book-birth defects that the bob-cli-wa.2.1 land agent found. Born
  projects must be settled, catalog links must resolve, explicit -c outlines must be
  honored, and pending intent must survive until the whole birth succeeds. Then close
  epic bob-cli-wa.2.1 and its parent phase bob-cli-wa.2.
decisions:
  authored_confidence:
    ask:
      Should any explicit -c outline with 1-40 chapters birth those chapters, numbered
      or not?
    choices:
      honor:
        -c outlines with 1-40 chapters always birth them; empty or over-cap -c refuses
      refuse:
        Keep the three-numbered rule for -c but refuse a non-confident outline with exit
        2
    default: honor
    why: The parent plan says -c always wins, and Bryan typed the outline himself.
    answer: honor
proposed_by: bbugyi200.athena.bob-cli-wa.2.1.land
proposed_with: claude/opus
bead: bob-cli-wa.2.1
decided_by: auto
status: done
---

- **BEAD:**
  [bob-cli-wa.2.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-wa/bob-cli-wa.2.1.md)
- **AGENTS:**
  - [bbugyi200.athena.bob-cli-wa.2.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wa.2.1.land.md)
- **COMMITS:**
  - [ee390ec](https://github.com/bobs-org/bob-cli/commit/ee390ecd1462a4cce3ca4d13c13a1ce8fa436ae6)
    — fix(books)\!: settle book births under authored-confidence honor branch

# Finish book project birth (landing remediation for bob-cli-wa.2.1)

## Context

Epic **bob-cli-wa.2.1** (`plan:202612/book_project_birth.md`) implements the birth phase
**bob-cli-wa.2** of `plan:202612/books_as_chaptered_projects.md`. All four child phases
are closed, in commits 7ff6cccd, f7571721, bd9dd0cd, and b0a191f8. The land agent
reviewed the source and probed real births in temporary CLI vaults, and found four
remaining defects that this epic caused. This tale fixes them and then performs the
epic's closeout. Nothing resumes the landing after this tale, so its last step must
close the epic and the parent phase itself.

The land agent's own commit already landed these integration edits; do not redo them. It
removed the stale transitional `#[allow(dead_code)]` attributes from
`src/native/books/request.rs`, `books/sources/mod.rs`, `books/sources/authored.rs`, and
`books/schema.rs`. It also removed a redundant `use serde_json;` from `books/store.rs`
and fixed three `needless_borrow` lint errors in `tests/cli/highlights/book_birth.rs`.
`just lint` and `cargo fmt --all -- --check` pass after those edits. Do not reintroduce
dead-code allowances.

Governing decisions (read them with `sase memory read decisions:<keyword>`):
`decisions:task-deps-are-depends-on-links`, `decisions:task-block-anatomy`,
`decisions:subprojects-inherit-project-blocking`,
`decisions:projects-block-from-prj-line`, `decisions:note-ready-cap-counts-the-lane`,
`decisions:references-are-ingested-at-birth`,
`decisions:reference-parent-is-projected-eagerly`,
`decisions:reference-sources-are-preserved-write-once`, and
`decisions:reference-ids-follow-file-stems`. The epic plan's DECISIONS remain final:
`finishing=explicit`, `project_stem=book_prefix`, `unnumbered_units=yes`.

## Defect 1: catalog links point at the reference note itself

`books::plan::render_book_chapters_region` emits rows such as
`> - [[#^ch-01|Chapter One]]`. Those rows sit in `ref/books/<stem>.md`, which has no
`^ch-01` block, so every catalog link dangles. The parent plan's target shape is
`> - [[book_<stem>#^ch-01|…]]`.

- Pass the book project stem (`book_<final-reference-id>`, including reread suffixes)
  into the region renderer, and emit
  `[[book_<stem>#^<block_id>|<display title> · <length>]]`. Rows without a task still
  never become links.
- Update every caller and expectation: `plan_book_birth`, the dry-run human/JSON
  previews, and the tests in `books/plan.rs`, `highlights_ref/tests/book_birth.rs`, and
  `tests/cli/highlights/{book_birth,books_outline,audiobook_create}.rs`. Keep
  `book_chapters_span` and `strip_book_chapters_for_prose` behavior unchanged, and
  refresh their sample bodies to the real link form.
- Test: after a `-c` birth, the reference note has no `[[#^ch-` text. Every catalog link
  names `book_<stem>#^ch-…`, and every linked block ID exists in `book_<stem>.md`.

## Defect 2: a fresh birth is not settled

The acceptance row "Born-settled vault" fails. Reproduction: a CLI vault with
`write_blocked_tasks_settings(&vault)`, a daily note containing `## Pomodoros`, and
`BOB_DAY_FILE` pointing at it. Run `bob ref create … -t books -N probe -c <3 chapters>`
under area `sase`, then `bob task reconcile --dry-run -f json`. The result still
reports:

- `dependency_projection_updates`: `[id:: book_probe__ch-01]` and `[id:: …__ch-02]` on
  targets, plus `[dependsOn:: book_probe__ch-01]` and `[dependsOn:: …__ch-02]` on
  dependents.
- `grouped_task_sections` for `book_probe.md`: the status badge line under `## Tasks`
  and the Blocked chapters moved under `### Blocked`.
- Under a project parent whose `^prj` is Blocked (for example, a future
  `[scheduled::]`), `prj_is_blocked_tags_added` lists the book's `^prj` and every
  chapter.

`bob projects sync --dry-run` is already clean in both cases. Make the born bytes equal
what production reconciliation produces, using the production helpers rather than
copies.

- Dependency projections belong in the pure planner (`books/plan.rs`). Stamp
  `[id:: <task_dependencies::dependency_id(project_rel, block_id)>]` on every chapter
  that has a dependent. Stamp `[dependsOn:: <previous chapter's id>]` on every
  dependent. Place them exactly as reconcile does by reusing
  `task_status_hooks::reconcile::set_task_fields` (`pub(crate)` re-export; widen module
  visibility if needed, but do not copy it). Terminal births have no chain and get no
  fields.
- When the ancestor is blocked, the book's `^prj` is an inherited-blocked project, so
  `decisions:subprojects-inherit-project-blocking` applies. Tag the `^prj` and every
  open chapter with `#prj_is_blocked` through
  `projects::edits::normalize_prj_is_blocked_tag(line, true)`.
- Apply note-local settlement through the production `task_settle::SettleContext`
  (`SettleContext::for_vault(&config.bob_dir).settle_written_note(project_rel, &contents)`).
  Call it from one shared helper in `highlights_ref/book_birth.rs` used by both
  `overlay_book_birth` and `preview_book_birth_for_create`. Then previews, JSON, and
  writes all show the same settled bytes, and `books/plan.rs` stays vault-free. If a
  settled project line changes, keep `BookBirthPlan.project_task_line` and the
  `chapters` entries consistent with the written bytes.
- The `adopt_existing` path keeps the existing project bytes; never re-render or
  re-settle an adopted project.
- Recheck that `project_owns_stem`, `ref_tasks` owner discovery, and the byte-stable
  rescan test still pass with the stamped fields and grouping.
- Tests: add CLI coverage in `tests/cli/highlights/book_birth.rs` for two cases. Case
  (a) is an area parent with three chapters. Case (b) is a Blocked project parent: seed
  it, then run `bob task reconcile` and `bob projects sync` once before the create. In
  both cases, after the birth, `bob task reconcile --dry-run -f json` must report empty
  `grouped_task_sections`, `dependency_projection_updates`, `blocks_line_updates`,
  `prj_is_blocked_tags_added`, `prj_is_blocked_tags_stripped`, `marked_blocked`,
  `unblocked`, and `minted_dependent_block_ids`. `bob projects sync --dry-run` must
  print that catalogs are current. Add a `books/plan.rs` unit assertion for the
  `[id::]`/`[dependsOn::]` fields and the `#prj_is_blocked` tags.

## Defect 3: an explicit -c outline can silently birth zero chapters

`outline::is_confident` requires at least 3 numbered entries for
`OutlineSource::Authored` (`MIN_NUMBERED`). An explicit `-c` file with two chapters, or
with unnumbered titles, therefore becomes a zero-chapter project. The birth then warns
"retry with `bob ref create … -c FILE`", which is circular advice. The epic plan says
authored input always wins and an explicit choice is never accepted and silently
ignored. The `-c, --chapters` Books help text currently documents "at least three
numbered for a confident birth".

> [!decision] authored_confidence = honor For `OutlineSource::Authored`, an outline is
> confident when it has between 1 and `OUTLINE_CAP` (40) story chapters, with no
> numbering requirement. The PDF and Audible rules are unchanged. An authored outline
> with zero story chapters (an empty or parts-only file) or more than 40 refuses at
> parse/validate time (`BookBirthRequest::authored` / `validate`) with a precise exit-2
> teaching error naming the count.

> [!decision] authored_confidence = refuse Keep `MIN_NUMBERED` for authored input, but
> make `BookBirthRequest::authored` / `validate` refuse any non-confident authored
> outline with an exit-2 teaching error that names the rule.

Under either answer:

- Refuse before any vault write, pending-intent write, or chapter-store write, and
  refuse identically in dry runs. A stored pending record whose authored outline no
  longer validates refuses under the existing invalid-record rule.
- Never emit the zero-chapter recovery warning for an explicit `-c` request.
- Update the `Books:` help text in `src/native/highlights_ref/create.rs` and
  `docs/highlights-create.md` to state the rule. Run `just docs-gen` for the generated
  CLI reference.
- Update the existing wa.1/wa.2.1 unit tests that encode authored confidence
  deliberately (`books/outline.rs`, `books/sources/authored.rs`, `books/request.rs`).
- Tests: under `honor`, `-c` with two unnumbered titles (for example `Introduction` and
  `The Problem`) births two chained chapters. Under both answers, a parts-only `-c` file
  refuses with exit 2 and leaves the vault, pending-intent directory, and
  `.bob/ref-sources/books` untouched.

## Defect 4: pending intent is cleared too early, or never

`book_birth::execute_book_birth` calls `books::pending::remove_pending` right after the
project/parent writes. The marker and reference-note writes have not happened yet. If a
later write fails, a retry adopts the orphan `^prj` with automatic selection. The
reference catalog and `source_chapters` then disagree with the authored chapters. The
plan requires keeping the record until a verified successful birth.

The full `bob ref scan` drain also runs its own xlib intake (`scan_apply`). It never
calls `clear_pending_intent`, so a `-W -k` record drained by a full scan lingers
forever. Only `bob ref create` / `scan -i` intake clears it.

- Delete the `remove_pending` call from `execute_book_birth`.
- Clear the record best-effort, exactly like intake does now, only after the whole
  per-PDF birth succeeds. That means the reference note and marker are written, for
  every books birth path: book project births and `-W` classic births, via intake and
  via the full scan. Prefer one place in the shared per-PDF execution path so both
  routes agree. Keep intake's existing post-ingest clear as an idempotent backstop.
- Tests: a unit test where the pending record still exists right after
  `execute_book_birth` returns. A CLI test where `bob ref create … -t books -W -k`
  followed by a full `bob ref scan` births the classic task and leaves no pending
  record. Keep `kept_create_retains_authored_choice` green.

## Verification

- Focused: `cargo test --lib native::books`, `cargo test --lib highlights_ref`, and
  `cargo test --test cli highlights::`.
- `cargo fmt --all -- --check` and `just lint`.
- `just check`, run through `/sase_monitor` because it is long. Do not run
  `just check-full`.
- `just docs-gen`, then `just docs-check`. Known unrelated failure:
  `docs/reference/configuration.md` (6031/6000) and `docs/reference/json-outputs.md`
  (6042/6000) are over their word budgets since 2aec368b (bob-cli-we.2). Task bob-cli-s2
  and a DISCOVERED ISSUE note on bob-cli-we already track this; do not trim those pages
  here. Confirm that docs-check reports no other error and that this tale adds no budget
  error. A page this tale edits must stay under its cap.
- Do not edit `Cargo.toml` versions or `CHANGELOG.md`, do not edit SASE memory, and do
  not mutate the live vault.

## Final step: close the epic and its parent phase

1. Run `sase bead epic-symbols bob-cli-wa.2.1` and resolve every entry: wire it up,
   privatize it, or delete it per the Symvision epic-whitelist policy. Re-key a Justfile
   `--epic-symbol` line to a still-open later bead only when that bead truly needs the
   exemption. The land agent found none.
2. Close the epic:
   `sase bead close bob-cli-wa.2.1 --note "<verification: the four fixes, tests added, exact commands and results, plus the land agent's prior triage>"`.
   Never use `--force` just to make the close succeed.
3. Run `just symvision` and confirm the whitelist is clean.
4. Set `status: done` in the frontmatter of the epic's plan file
   `plan:202612/book_project_birth.md` (the PLAN path that
   `sase bead read bob-cli-wa.2.1 -r "<why>"` prints).
5. Handle the parent phase **bob-cli-wa.2**, a phase bead of epic bob-cli-wa:
   - Verify that the child plan completed the birth work the phase requires. Then record
     the downstream handoff on bob-cli-wa.2 with `sase bead note`, as the epic plan's
     "Completion and downstream handoff" section requires:
     - Request and selection:
       `books::{BookBirthRequest, BookBirthSelection, BookSourceKind, select_source}`.
     - Pending intent:
       `books::pending::{BookBirthIdentity, read_pending, write_pending, remove_pending}`,
       stored at `bob_cli_state_dir()/ref/book-birth/<vault-key>/<pdf-key>.json`.
       Records are keyed by canonical vault, ref type/stem, and full PDF SHA-256.
       Adapters:
       `highlights_ref::book_birth::{persist_pending_intent, clear_pending_intent}`.
     - Chapter store:
       `books::store::{plan_chapters_store, write_chapters_store, read_chapters_store}`
       at `.bob/ref-sources/books/<stem>--<sha12>/chapters.json`.
       `books::schema::outline_from_chapters_file` preserves stored IDs.
     - `source_chapters` metadata: the derived field in `highlights_ref::model`, with
       its derived role in `props/roles.rs`.
     - Catalog ownership:
       `books::plan::{book_chapters_span, strip_book_chapters_for_prose, render_book_chapters_region, BOOK_CHAPTERS_HEADING, BOOK_CHAPTERS_CALLOUT}`.
     - Planning:
       `books::plan::{plan_book_birth, BookBirthPlan, BookBirthPlanInput, plan_parent_catalog_for_birth}`
       and `projects::plan_parent_catalog_for_child`.
     - Execution:
       `highlights_ref::book_birth::{overlay_book_birth, execute_book_birth, preview_book_birth_for_create}`
       and `ReadingTaskAction::BookBirth`.
     - Overwrite boundary for bob-cli-wa.5: `OverwriteRequest.book_birth` carries the
       typed choice, and every overwrite path refuses `-c`/`-W` until promotion lands.
   - Run `sase bead epic-symbols bob-cli-wa.2` and resolve any entries.
   - Close the phase: `sase bead close bob-cli-wa.2 --note "<what you verified>"`.
   - Leave epic bob-cli-wa to its own waiting land agent. Do not close it.
