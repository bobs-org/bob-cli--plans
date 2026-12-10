---
tier: epic
title: Book overwrite promotion and chapter reconciliation
goal: Complete bob-cli-wa.5 with atomic classic-book promotion, complete task-link
  repair, safe chapter reconciliation, and faithful read-only overwrite previews.
phases:
- id: promotion_plan
  title: Plan classic book promotion and link repair
  size: medium
  depends_on: []
  description: 'promotion_plan: build the read-only promotion overlay, reuse book
    birth and task-move primitives, and test complete postimages and refusals. Keep
    CLI enablement gated until the transaction and chapter reconciliation are ready.'
- id: transaction
  title: Execute book promotion through overwrite recovery
  size: medium
  depends_on:
  - promotion_plan
  description: 'transaction: consume the promotion overlay inside the existing overwrite
    transaction, including all preimages, scoped writes, verification, rollback, recovery,
    and one scoped commit. Test via the existing local transaction seam.'
- id: reconciliation
  title: Reconcile existing book chapters without losing work
  size: medium
  depends_on:
  - transaction
  description: 'reconciliation: add conservative untouched-chapter replacement and
    progress-preserving outline updates to the same overlay and transaction. Test
    reruns, adoption, changed outlines, authored changes, and terminal books.'
- id: routes
  title: Enable book overwrite routes and complete acceptance tests
  size: medium
  depends_on:
  - reconciliation
  description: 'routes: resolve replacement outlines across supported book create
    routes, enable the existing book flags for overwrite, expose complete human and
    JSON previews, update inaccurate help, and verify the phase acceptance matrix.'
proposed_by: bbugyi200.athena.bob-cli-wa.5
proposed_with: codex/gpt-6-astra
parent_bead: bob-cli-wa.5
create_time: 2026-12-09 19:18:31
status: done
bead_id: bob-cli-wa.5.1
---

- **PROMPT:** [prompts/202612/book_overwrite_promotion.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/book_overwrite_promotion.md)
- **PARENT:** [202612/books_as_chaptered_projects.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/books_as_chaptered_projects.md)
- **BEAD:** [bob-cli-wa.5.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-wa/bob-cli-wa.5.1.md)

# Book overwrite promotion and chapter reconciliation

## Scope and ownership

This is a child implementation epic for **bob-cli-wa.5**, the promotion phase of
`plan:202612/books_as_chaptered_projects.md` (parent epic `bob-cli-wa`). Implement that
phase only. The child epic's land agent supplies the completion evidence and closes
`bob-cli-wa.5` once all of this work is verified; individual child phase workers close
only their assigned phase. Nobody in this child epic closes `bob-cli-wa` or another
ancestor plan bead.

The parent decisions are final: finishing is explicit, project filenames use
`book_<reference-stem>.md`, and substantive unnumbered units get chapters. The parent
authorized glossary and decision memory work, but that belongs to its docs phase; **this
child epic edits no memory**. Do not add decisions that reopen those choices. Do not
create task beads: record discovered work as `PROPOSED FOLLOW-UP:` notes on the assigned
phase for the owning land agent to triage.

No live-vault promotion, plugin change, Mac change, version bump, or changelog edit
belongs here. The parent's verify phase owns Four Thousand Weeks' real promotion. Use
generated PDFs and sanitized fixtures, never personal book PDFs.

## Existing work and why an epic

The working tree was clean at `4fa4c4c7`. The audited read of `bob-cli-wa.5` showed
`in_progress` with no earlier implementation or remainder notes. Its dependency, the
birth phase, is closed. These commits already implement the prerequisites:

- `fdebac21`: outline model and create dry-run outlines.
- `7ff6cccd`, `f7571721`, `bd9dd0cd`: durable birth input, settled book rendering, and
  guarded shared birth execution.
- `b0a191f8`: `-c/--chapters` and `-W/--whole-book` create plumbing.

Promotion has not landed. `create.rs::prepare_local_overwrite_with_source` still
explicitly refuses either book flag, and `book_birth.rs::overlay_book_birth` returns
immediately for an existing reference note. `overwrite/execute.rs` verifies that the
original task remains at its original address. Reuse the landed birth infrastructure; do
not build it again.

The remaining work crosses pure task transplantation, durable transaction recovery,
chapter ownership, and several source routes. Four serial medium phases keep each coding
assignment bounded and avoid simultaneous edits to overwrite's core. The route phase is
the public enablement point; earlier phases must compile and test without weakening
existing refusals or silently enabling an incomplete path.

Before implementing each phase, re-read its notes and current code: sibling work on book
state, catalog upkeep, and moves may have landed. Reuse newly available facts and
catalog helpers rather than create a second recognition rule.

## Governing decisions

- `decisions:reference-parent-is-projected-eagerly`: the promoted owner, managed embed,
  and reference `parent:` change in the same transaction.
- `decisions:references-are-ingested-at-birth`: retain the existing lock order,
  pre-sync, and single scoped commit; never nest an independent birth transaction.
- `decisions:reference-sources-are-preserved-write-once`: write a new content-addressed
  chapters bundle, preserve older bundles, and validate reused bytes. `source_chapters:`
  remains note-local and derived.
- `decisions:reference-ids-follow-file-stems`: preserve the reference family, stem, and
  reference ID. The parent explicitly authorizes the reading-task address change from
  `^ref-*` to `^prj`, with one-to-one repair of its consumers.
- `decisions:task-deps-are-depends-on-links`: Depends-On is authoritative; repair
  derived IDs and BLOCKS mirrors with the canonical machinery.
- `decisions:projects-block-from-prj-line` and
  `decisions:subprojects-inherit-project-blocking`: retain task-level holds on the new
  `^prj`, settle inherited blocking, and never add a project-to-chapter dependency.
- `decisions:task-block-anatomy`: preserve relations, logs, notes, requirements, and
  descendant identity while mapping an ordinary task into project anatomy.
- `decisions:task-lanes-are-sticky` and `decisions:unblocked-tasks-are-offered`:
  overwriting does not reset existing activity, link chapters, or finish the book
  automatically.
- `decisions:open-pdf-writes-are-coordinated`: extend the existing coordinated overwrite
  path; retain annotated-overwrite holds and archive guarantees.

## Shared design

Add a focused book-overwrite module under `highlights_ref/overwrite/` rather than
expanding the already large create and execute files with parallel implementations. Its
plan is an overlay on `OverwritePreflight`, not a second transaction. It carries the
mode, source and final owner addresses, the chosen immutable outline, chapter store
pointer/bytes, deterministic Markdown postimages, every touched/created path, preimages,
link-rewrite details, warnings, and the expected final task subtree. Choose names to fit
the code; these are required facts, not a mandated public API.

The modes are classic promotion, untouched chapter replacement, and protected chapter
preservation. Non-books and classic `-W` overwrite keep the existing path. `-W` on an
existing chapter project must refuse with a teaching message: this work does not provide
a destructive project-to-classic conversion. A missing or low-confidence outline uses
the existing zero-chapter/fail-open rule for a new project, with exactly one
authored-outline recovery warning. An existing project with chapters must not lose them
merely because automatic extraction failed.

Separate cheap identity/safety preflight from final source-aware planning. Existing
parent/type/output/queue refusals must happen before expensive fetching/rendering. Once
the replacement source has been selected, freeze its outline and run the full preflight
again, including the book overlay, before publication. Locked re-planning uses the same
frozen source and timestamp, not a second network fetch or stdin read. Its result must
match the original plan and all preimages.

Preserve the existing `-P`-must-match rule at the selected reading's current residence.
Promotion takes the classic task's actual current parent, not its old PDF birth hint. A
project's outer parent and the reference's residence in that project are distinct:
overwrite never becomes an implicit reparent operation.

## Phase promotion_plan

Implement the read-only classic promotion overlay and focused planner tests.

1. Reuse `books::plan::{plan_book_birth, plan_parent_catalog_for_birth}`,
   `books::store::plan_chapters_store`, the shared project-note renderer, and
   `BookBirthSelection`. Build `book_<stem>.md` with `task_type` from configured reading
   type and `archive_keep: off`. Reject an invalid/terminal outer parent, unsafe path,
   multiple owner claimants, or a destination owned by another book. Recognition uses
   the `^prj`/`#ref` owner and resolved first reference link, never a filename alone. An
   empty book is recognized by its owner even with no residents.
2. Transplant the full classic task, preserving its checkbox unless explicit `-s`
   requests an allowed change, plus dates, freshness, priority, schedule, deps, and
   authored subtree. Change its description to `Read [[ref/books/<stem>|Title]]!` and
   address to `^prj`; retain `#ref`, add `#prj`, and settle `#hide` from actual
   residents. Keep LINKS/LINKED FROM and logs with the owner. Use existing promotion
   anatomy helpers for notes/drawers/requirements if needed; never drop an unknown child
   or flatten it into chapter source. Detect descendant anchor collisions before writing
   and resolve with the existing transplant collision policy.
3. Reuse `task_move::transplant` (`repair_moved_fragment`, `repair_vault_postimages`,
   and owned-link repair) and `MovedBlockTargets`. Map the old owner to
   `book_<stem>#^prj`, and map moved descendant anchors too. Rebase same-note links
   inside the moved subtree to their original targets. Repair inbound wikilinks,
   supported Markdown links, embeds, dependency tokens, relations/mirrors, daily Task
   Links, and owned link digests using existing rules. Preserve aliases, logs, unrelated
   text, and literal examples in code/comments.
4. Remove the old subtree from its parent and stage the parent's Projects catalog
   against that same postimage. Compose all changes to each file once, including
   annotation-history rewrites when they target that file. Produce the reference embed,
   `parent:`, chapters catalog, and `source_chapters:` changes in the overlay.
5. Hook the optional overlay into read-only preflight so it has a production consumer
   and every new read/write path participates in dirty-path checks and fingerprints.
   Keep normal route enablement for the routes phase. Do not use broad dead-code allows;
   any temporary epic-symbol exemption must name a still-open consumer phase and be
   removed when consumed.

Planner acceptance: a sanitized gtd-like parent with a classic reading task, a same-note
relation, another note's log mention, a daily Task Link, outgoing same-note
deps/relations, and a task depending on the reading yields complete postimages with no
old owner identity left in live links or dependency fields. The original created/fresh
dates and log bytes survive. Verify collision and parent refusals, terminal/blocked
owners, empty outlines, and zero filesystem writes.

## Phase transaction

Consume the classic overlay through `overwrite/execute.rs` and existing recovery.

1. Include the project, parent, reference, chapter store, every repaired note, and any
   existing archive/source-store writes in one manifest. Collect absent preimages too.
   Extend the locked comparison and final coordinated-accessor recheck to cover overlay
   inputs, new claimants, and all changed files; a late change refuses before mutation.
   Never silently re-target or accept a changed source/task after rendering.
2. Teach staging validation and `apply_final_projection` about the planned final
   residence: a classic parent's preflight identity is not the final book residence.
   Preserve reference identity and the established PDF marker policy while making note
   parent/embed consistent immediately. Avoid an old `-P` value overwriting the planned
   residence during projection.
3. Publish all overlay writes through the existing expected-preimage functions and
   write-once chapter-store validation. Do not call the independently committing birth
   executor or task-move command. Register each new file and its expected bytes in
   durable intent recovery, including ignored/content-addressed store paths as
   appropriate; retain the chapter store's gitignore safety checks.
4. Verify the final owner at the new address, exactly one reference owner, repaired
   links, carried subtree, correct residence, and chapter structure. Adapt existing
   task/subtree verification instead of disabling it for books. Single-PDF sync must not
   create another task, undo the move, or write outside the manifest; its second dry run
   must be a no-op. Success receipts report the new task address.
5. Keep the existing one scoped commit and proof, rollback, post-sync, audio,
   annotations/archive, and write coordination behavior. A failed precommit verification
   restores every touched file and removes only proven new files. A crash after the
   proven commit keeps the promoted result. Existing intent formats must remain
   recoverable if extra fields become necessary.

Use the transaction's local/injected-sync test seam. Add failpoints after project
creation, parent removal/catalog write, repaired-note publication, and store write; test
retry and recovery as well as a commit-reporting failure. Include an unrelated dirty
file that stays outside the commit, a newly dirty inbound note that refuses, and a
pre-sync change that invalidates the plan. Rerunning after successful promotion must
never create a second project or reference owner.

## Phase reconciliation

Extend the same planner and executor for an already matching book project.

1. Classify chapter state before changing anything. Ordinary generated Depends-On and
   BLOCKS children are not added user children. Closed/canceled or started chapters,
   Next commitments, notes/logs/requirements/subtasks, extra chapters, altered
   dependency chains, custom titles/fields, or an unverifiable baseline protect the
   existing tasks. Compare against the previous valid chapter bundle and canonical
   shape; ignore only known generated differences. Do not infer untouched from open
   checkboxes alone. Terminal projects are protected.
2. For provably untouched chapters and a confident fresh outline, replace only the
   chapter task blocks and re-chain them with the shared birth renderer. Preserve the
   project owner and all nonchapter content. Reuse unchanged identities and avoid
   gratuitous date/freshness resets on identical reruns. Never delete or repurpose a
   chapter with external links/dependents that cannot be mapped safely; use the
   protected path with an explanatory warning instead.
3. For protected chapters, keep their task bytes, IDs, marks, order, children, fields,
   and authored text. Publish the fresh immutable `chapters.json` and update its
   pointer, while reporting a stable outline-versus-tasks diff (added, removed, renamed,
   reordered/locator changes). Ordinary PDF/metadata overwrite still runs; 'new
   chapters.json only' describes the chapter reconciliation, not an instruction to skip
   the source overwrite. Never reset, delete, or reopen progress.
4. Re-project the reference catalog from actual surviving task identities/titles; use
   source metadata only where it matches. Do not introduce dead links to entries that
   were not minted. Reuse catalog upkeep/facts code if its sibling phase has landed;
   otherwise keep the projection boundary small for it to consume. Ensure later sync
   cannot overwrite preserved titles with the new source outline.
5. Repeated promotion adopts a proven matching owner; ambiguous duplicate owners refuse.
   Durable recovery first rolls back an incomplete transaction or proves a committed
   one, then normal planning adopts the survivor. Do not blindly adopt an arbitrary
   `book_` file or overwrite authored remnants of a partial operation.

Test first generation, identical reruns, an empty project gaining authored chapters, an
untouched changed outline, missing/corrupt old bundles, source extraction failure, and
every preservation trigger above. Include closed, canceled, In Progress, and Next
chapters; a preserved project with all chapters closed; and an external chapter
dependency. Task reconcile and project sync must be no-ops on clean settled fixtures. Do
not attempt to repair intentionally authored divergent chains during overwrite.

## Phase routes

Enable the feature after the core modes work, with source-aware preview parity.

1. Replace the temporary refusal in `create.rs::prepare_local_overwrite_with_source`
   with the book policy. Carry existing `BookBirthRequest` values, reusing the already
   parsed authored outline (stdin is read once). Automatic selection comes from the
   replacement Audible metadata, local PDF outline, downloaded PDF/arXiv outline, or
   applicable Markdown/vault-note source; no confident outline uses the existing
   fail-open policy. Explicit authored input wins. Keep non-books and unsupported route
   refusals and classic whole-book behavior intact.
2. Share source-selection/final-preflight plumbing rather than duplicating it between
   local PDF, Markdown, vault-note, PDF URL/arXiv, and Audible routes.
   `overwrite_audiobook` currently prints its preview before `prepare_dossier`; move
   only the needed source discovery before the book preview, not rendering or narration.
   Select from authoritative Audible chapters rather than dossier-PDF headings. Final
   real planning uses the replacement's source, not stale live `source_chapters` data. A
   saved source may support an explicitly identified offline preview; do not present
   stale source as newly fetched evidence.
3. Human dry run shows mode, old/new owner, project/parent/catalog/store writes,
   complete per-file link changes (before/after targets, not just counts), chapter
   additions/replacements or preserved progress, warnings/diff, and `writes: none`. JSON
   dry run remains valid JSON and adds equivalent structured book information beside
   existing fields. Do not print human preambles into JSON. Dry runs do not publish a
   chapter store, queue intent, recovery intent, note, or vault commit, and do not
   invoke pandoc/listen merely to build a preview.
4. Replace `tests/cli/highlights/book_birth.rs::overwrite_with_flags_refuses` with
   targeted enabled/refused cases. Add a focused book-overwrite integration suite using
   existing sanitized Audible fixtures and generated tiny PDFs. Include the full Four
   Thousand Weeks-shaped link fixture (17 readable units), real promotion, repeated dry
   run, authored `-c` replacement, progress-preserving overwrite, `-W`, `-P` mismatch,
   and late-change refusal. Keep non-book, annotated, audio, source-store, and ordinary
   overwrite regression coverage.
5. Update the create help's now-false overwrite refusal and narrow contract text in
   `docs/highlights-create.md`/`docs/ref.md` if needed. Coordinate with the parent docs
   phase, which owns `docs/books.md` and memory. Follow `docs.md`, regenerate CLI
   docs/help fixtures with `just docs-gen`, and run `just docs-check`.

## Verification and completion

Each phase runs focused unit/integration tests that exercise its changed behavior, plus
formatting and applicable lint. The final routes phase and child land agent verify the
combined result with `just fix`, `just check`, and the docs gate. Use `/sase_monitor`
for long verification as instructed by the environment. Re-run broader checks only when
new changes or failures justify doing so.

Required observable results across the completed child epic:

- Classic promotion preserves historical task work and repairs every supported reference
  to its old address in one guarded, recoverable, scoped commit.
- New chapters are settled and the reference has exactly one `^prj` owner; first chapter
  freshness and chapter-to-chapter dependencies use existing birth rules.
- Untouched replacements are safe; any progress or authorship survives byte-for-byte
  apart from intentional identity repairs. New source bytes remain immutable history.
- Repeated execution/recovery never duplicates the project or resets progress.
- Human and JSON previews faithfully describe the planned changes with no writes.
- Existing non-book and annotated overwrite guarantees remain covered.

Record commands and outcomes on the assigned bead. A check failure that reproduces
identically on the clean base is recorded as `PROPOSED FOLLOW-UP:` with any known
tracking bead and does not strand the phase. Before each close, run
`sase bead epic-symbols <assigned-phase-id>` and remove or re-key remaining symbols to
an actual open consumer. At final completion the child land agent also runs
`sase bead epic-symbols bob-cli-wa.5`, then closes only `bob-cli-wa.5` with a note
summarizing the implemented modes and verified recovery/acceptance evidence.
