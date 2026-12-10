---
tier: tale
size: medium
title: Finish and land books as chaptered projects (bob-cli-wa)
goal:
  Fix the five remaining book-project defects the bob-cli-wa landing audit found, then
  close epic bob-cli-wa and mark its plan done.
decisions:
  glossary_book_project:
    ask:
      Should the tale correct the Book Project glossary strand's born ^prj sample to the
      titled form?
    memory:
      - glossary:book-project
    default: true
    corrects: "(`- [ ] #task #prj #ref [[<id>]] … ^prj`)"
    answer: true
proposed_by: bbugyi200.athena.bob-cli-wa.land
proposed_with: claude/opus
bead: bob-cli-wa
decided_by: auto
status: done
---

- **PARENT:**
  [202612/books_as_chaptered_projects.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/books_as_chaptered_projects.md)
- **BEAD:**
  [bob-cli-wa](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-wa/README.md)
- **AGENTS:**
  - [bbugyi200.athena.bob-cli-wa.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wa.land.md)
- **COMMITS:**
  - [4599087](https://github.com/bobs-org/bob-cli--plans/commit/45990873fcbb607b8d13db188b8b54c80255246b)
    — chore(plans): mark books_as_chaptered_projects done

# Plan: Finish and land books as chaptered projects (bob-cli-wa)

## Context

Epic `bob-cli-wa` (plan `202612/books_as_chaptered_projects.md`) has all nine phases
closed. The land agent's audit found five defects that the epic itself caused. They must
be fixed before the epic can close. This tale fixes them and then **lands the epic
itself**. Nothing resumes the landing after this tale, so the closeout steps at the end
are part of the work.

Already settled by the land agent (recorded in a `bob-cli-wa` note; do **not** change
these):

- **No `[fresh::]` at birth.** The first chapter keeps `[created::]` only. Classic
  reading-task birth stamps no freshness either, and automated births stay unstamped per
  `decisions:fresh-confirms-at-birth` and `decisions:ready-is-freshness-gated`.
  `docs/books.md` already says this.
- `pipeline_version` was already bumped (`highlights-ref-mvp-3` → `mvp-4` in
  `bd9dd0cd`).
- When promotion stamps a chapter's `[created::]`, it uses the classic owner's date
  (`overwrite/book.rs` uses that date as the canonical "untouched" baseline).
- Follow-ups outside this epic are already filed as `bob-cli-wn`, `bob-cli-wo`,
  `bob-cli-wp`, and `bob-cli-wq`. Do not work on them here.

Governing decisions: `decisions:books-are-read-chapter-by-chapter`,
`decisions:album-tracks-are-stored-projections`,
`decisions:cabinets-absorb-catalogs-at-render-time`,
`decisions:task-deps-are-depends-on-links`,
`decisions:reference-sources-are-preserved-write-once`,
`decisions:fresh-confirms-at-birth`, and `decisions:bob-cli-releases-ride-a-daily-train`
(never edit `Cargo.toml` versions or `CHANGELOG.md`). The epic's reviewer decisions
still hold: finishing is explicit, `book_<id>` naming, unnumbered units get tasks,
glossary edits are allowed, and decisions records are immutable.

Constraints: tests use generated or sanitized fixtures only, never Bryan's book PDFs. Do
not edit the live vault except through `bob` commands. Every bob-owned writer must stay
born-settled: `bob task reconcile --dry-run` and `bob projects sync --dry-run` are
no-ops right after birth, and identical overwrite reruns are byte-stable.

## 1. Catalog and doctor must use chain order, not file order

**Defect (wa.8 note #2).** Settled book projects group tasks by status (`## Tasks`
intake, `### Blocked`, `### Done & Canceled`). When a chapter closes,
`bob task reconcile` moves it under `### Done & Canceled`. Today
`src/native/books/maintenance.rs::catalog_outline_for_project` and
`chapter_chain_issues` both read chapter tasks in **file order** (`read_chapter_tasks`).
After `bob ref scan -w` or a Highlights sync, the ref catalog then lists the closed
chapter last, and `bob ref doctor` warns "chapter tasks are out of outline order".

**Fix.**

- Order chapter tasks in chain order before projecting or checking them. Follow the
  Depends-On `[[#^id]]` links from the head. Place chapters the chain does not reach in
  stored `chapters.json` order, then file order.
  `src/native/books/facts.rs::order_chapters` already implements this rule. Share it
  (lift a small generic helper, or make maintenance reuse it) so there is only one copy.
- `chapter_chain_issues` must still report real damage: missing, duplicate, or
  unexpected IDs; damaged Depends-On edges; and a chain whose links put chapters in an
  order other than the outline. A status-group move alone must not trigger "out of
  outline order".
- Callers to keep correct: `highlights_ref/sync.rs` (~line 1383),
  `highlights_ref/doctor.rs` (~612), and `highlights_ref/overwrite/book.rs` (~2626, plus
  the tests near 4490 and 4522).
- **Tests:**
  - A unit test with chapters out of file order but chained in outline order. The
    projection keeps outline order and doctor reports no issue.
  - A CLI test on a scratch vault: birth an authored 4-chapter book, close `^ch-intro`,
    run `bob task reconcile`, then `bob ref scan -w`. The catalog keeps Introduction
    first, and `bob ref doctor` shows `book chapters` as ok.

## 2. Authored time locators are start offsets, not lengths

**Defect (wa.8 note #3).** In `src/native/books/sources/authored.rs`, a ` | 18:48`
locator becomes both `Locator::AudioMs` and `Length::Minutes` of the same offset. A
start time is being read as a duration.

**Fix.**

- Derive audio lengths from consecutive start offsets, the way
  `fill_authored_page_lengths` derives page spans.
- The last timed chapter, and any chapter whose next start is missing or not later than
  its own, gets no length.
- Keep the locator.
- **Tests:** parser unit tests covering consecutive offsets, the last chapter, and a
  non-monotonic offset.
- **Docs:** update `docs/books.md`. It currently says the time locator is "also shown as
  the chapter's whole-minute length". Also update `docs/highlights-create.md` if it
  repeats that claim.

## 3. Born `^prj` carries the book title like promotion does

**Defect (wa.9 note #2).** `src/native/books/plan.rs::plan_book_birth` renders:

```
- [ ] #task #prj #ref [[<stem>]] [type:: READ] [created::…] #hide ^prj
```

As a result, the parent's `## Projects` row, the `^prj` embed, and the ref note show the
bare stem. The plan's target shape, and promotion
(`overwrite/book.rs::rewrite_owner_line`), use
`Read [[ref/books/<stem>|<Title>]]! #task #prj #ref …`.

**Fix.**

- Thread the reference title into `BookBirthPlanInput`. Construction sites are
  `highlights_ref/book_birth.rs` (~188, ~605), `overwrite/book.rs` (~507, ~2069, and the
  tests), and the `plan.rs` tests.
- Render the born owner as:
  `- [{mark}] Read [[ref/books/<stem>|<alias>]]! #task #prj #ref [type:: READ] [created::…]{ #hide} ^prj`.
  Use `ref_tasks::line::sanitize_title_alias` for the alias. Use the actual ref type
  directory, which is always `books` here. Keep every existing field and tag, and keep
  `#prj_is_blocked` normalization.
- A reread `__v2` birth aliases with the reread title, the same way promotion does
  (`Ideas (v2)`).
- Existing bare-stem owners must keep working with no migration:
  - `prj_claims_ref` and reference discovery must still claim them.
  - Do not rewrite them on sync, scan, or an identical overwrite rerun.
  - An overwrite reconcile of a born book with no real title change stays byte-stable,
    both for new titled owners and for legacy bare-stem ones.
- Confirm that the parent `## Projects` catalog row now shows the title, and that
  born-settled checks (reconcile and projects-sync dry runs) are still no-ops.
- Update the birth unit and CLI fixtures that pin the old bytes, including
  `tests/cli/highlights/book_birth.rs`, `tests/cli/ref_library/*`, and the
  `highlights_ref` tests.
- **Docs:** update the "Born shape" sample and bullets in `docs/books.md`.
- Do not edit decision records.

> [!decision] glossary_book_project Through `/sase_memory_write`, change the
> `glossary:book-project` strand's sample `^prj` line from
> `- [ ] #task #prj #ref [[<id>]] … ^prj` to the titled born form
> `- [ ] Read [[ref/books/<id>|<Title>]]! #task #prj #ref … ^prj`. Change nothing else
> in the strand, then run `sase memory init`.

## 4. Closing units end a flat outline's current part

**Defect (wa.9 note #3).** Flat sources keep the last part running onto trailing units.
Four Thousand Weeks lists "Afterword: Beyond Hope" and the Appendix under "Part II".

**Fix.**

- Add one shared rule in `src/native/books/outline.rs`: a top-level (not nested inside a
  part container) chapter-role unit whose unnumbered slug is one of the closing units
  ends the current part. The closing units are `conclusion`, `epilogue`, `afterword`,
  and `appendix` (including the `apendix` spelling). Those units get `part: None` and
  level 1.
- Apply the rule in `sources/audible.rs`, `sources/authored.rs`, `sources/pdf_toc.rs`,
  and `sources/markdown.rs`. A unit truly nested under a part (for example, a PDF
  outline child) keeps its part.
- Stored `chapters.json` files are write-once, so only new outlines change. Never
  rewrite existing stores.
- **Tests:** classifier and source tests. Use the sanitized Four Thousand Weeks Audible
  fixture: its 17 units keep their IDs and the afterword and appendix have no part. Add
  a nested-PDF case that keeps its part, and an authored case.
- **Docs:** update `docs/books.md` where it describes parts.

## 5. Refuse an overwrite `-s` that chapter progress would override

**Defect (wa.9 note #5).** `bob ref create … -f overwrite -s <status>` on an existing
book project with chapter progress stamps the explicit status on the `^prj` and
replacement marker. The chapter-derived status (`docs/books.md`, "Reading state") wins
at post-write verify, so the overwrite rolls back with `verify_failed`. This reproduces
in `book_execute_title_change_keeps_protected_chapters` when the fixture keeps
`-s next`.

**Fix.**

- During overwrite planning, before any write (`overwrite/book.rs` and `overwrite.rs`,
  where `request.explicit_status` is read), compute the status the planned book
  postimage will derive, using the same `books::facts` derivation readers use.
- If an explicit `-s` differs from it, refuse with exit 2 and a precise teaching error.
  The error names the derived status and its `book_chapters:<read>/<total>` evidence,
  and says that a chaptered book's status follows its chapters and `^prj`. Use a stable
  code, for example `book_status_derived`.
- A `-s` that agrees with the derived status, or any `-s` on a promotion or birth whose
  postimage derives that status, keeps working.
- Dry runs report the same refusal.
- **Tests:**
  - A unit test for the refusal.
  - A CLI test: a book with one read chapter plus `-f overwrite -s next` exits 2, writes
    nothing, and leaves no rollback residue.
  - A test that a matching `-s` still succeeds.
- **Docs:** update `docs/books.md` (overwrite section) and the generated docs if help
  text changes (`just docs-gen`).

## 6. Verify

- Run the focused tests for each item: `cargo test --lib native::books`,
  `cargo test --lib highlights_ref::overwrite`, and `cargo test --test cli highlights::`
  and `ref_library::`.
- Run `cargo fmt --all`, `just check` (do **not** run `just check-full`),
  `just docs-gen`, and `just docs-check`.
- Make a scratch-vault birth of an authored book (never the live vault). Confirm that
  `bob task reconcile --dry-run -f json` and `bob projects sync --dry-run` are no-ops.

## 7. Closeout: land epic bob-cli-wa (final step, same turn as the code)

Do this in the same turn as the final code. Do not wait for this tale's own commit,
push, or CI.

1. Run `sase bead epic-symbols bob-cli-wa`. For each listed `--epic-symbol` entry,
   either resolve the symbol (wire it up, privatize it, add a non-test pragma, or delete
   it per the Symvision epic-whitelist policy) or re-key it to a still-open bead that
   needs it. At planning time there were none.
2. Close the epic: `sase bead close bob-cli-wa --note "<verification>"`. The note
   summarizes:
   - the five fixes, with commands and results;
   - the land agent's audit: all phases and nested child epics reviewed;
   - the settlements above (freshness, pipeline_version, promotion created date);
   - follow-up tasks `bob-cli-wn`, `bob-cli-wo`, `bob-cli-wp`, and `bob-cli-wq`;
   - integration review: non-epic commits since `fdebac21` and bob-plugins since the
     plugin phase showed no conflicts;
   - verify step 4: a live Obsidian visual check was not possible from athena. It is
     covered by the wa.7.1 landing's 338/338 real-Obsidian cabinet matrix, and a live
     look is left for Bryan.

   Never use `--force` merely to make the close succeed.

3. Run `just symvision` if the recipe exists. The justfile had none at planning time.
   Say so if it is still absent.
4. Set `status: done` in the frontmatter of the epic's plan file,
   `202612/books_as_chaptered_projects.md`, in the SASE plans repo. Find its path with
   `sase bead read bob-cli-wa -r "<why>"` (the PLAN line).
5. `bob-cli-wa` has no `parent_bead`, so no ancestor landing remains.
