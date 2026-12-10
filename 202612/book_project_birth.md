---
tier: epic
title: Book project birth at the shared reference layer
goal: Complete bob-cli-wa.2 so every new books reference uses one guarded birth plan
  for a settled book project, chained chapter tasks, a reference catalog, and stored
  outline, with durable authored-outline and whole-book choices across queued intake.
phases:
- id: inputs
  title: Durable book birth inputs and chapter source storage
  size: medium
  depends_on: []
  description: 'inputs: implement shared source selection, validated content-addressed
    chapters.json storage, and durable host-local birth intent so queued intake retains
    authored outlines and whole-book mode. Reuse the landed BookOutline model.'
- id: shape
  title: Settled book project and reference catalog planning
  size: medium
  depends_on:
  - inputs
  description: 'shape: build a pure BookBirthPlan with the project, chapter chain,
    parent catalog, reference embed and Chapters region, and source_chapters metadata;
    share the parent catalog planner with capture and exclude generated chapters from
    prose.'
- id: execute
  title: Shared guarded book birth execution
  size: medium
  depends_on:
  - shape
  description: 'execute: integrate BookBirthPlan into reading-task planning, sync
    guards, execution, intake commits, and producer paths. Verify queued retries,
    partial-write recovery, strict parent/collision refusal, and settled create/scan
    births.'
- id: cli
  title: Book creation flags, complete previews, and acceptance
  size: medium
  depends_on:
  - execute
  description: 'cli: add -c/--chapters and -W/--whole-book, wire every books create
    route and reread, print the shared full birth plan in human and additive JSON
    dry runs, regenerate CLI documentation, and finish the birth-phase acceptance
    matrix.'
proposed_by: bbugyi200.athena.bob-cli-wa.2
proposed_with: codex/gpt-6-astra
parent_bead: bob-cli-wa.2
create_time: 2026-12-09 12:35:45
status: done
bead_id: bob-cli-wa.2.1
---

- **PROMPT:** [prompts/202612/book_project_birth.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/book_project_birth.md)
- **PARENT:** [202612/books_as_chaptered_projects.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/books_as_chaptered_projects.md)
- **BEAD:** [bob-cli-wa.2.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-wa/bob-cli-wa.2.1.md)

# Book project birth at the shared reference layer

## Objective and parent scope

Complete **bob-cli-wa.2**, the birth phase of
`plan:202612/books_as_chaptered_projects.md`. A newly filed `ref_type: books` reference
normally creates a settled `book_<id>.md` project, its only reading-task owner at
`^prj`, a sequential chain of `#chapter` tasks, a plain linked Chapters catalog in the
reference note, and an immutable outline bundle. All producers use the same shared birth
implementation. `-W` retains classic single-task birth.

This is a child epic because source persistence across queue retries, canonical
multi-note planning, guarded ingest execution, and the many create-route adapters are
separate implementation boundaries. Each phase is one medium coding assignment; the
dependencies are deliberately sequential because they establish and consume one shared
contract. The child epic's land agent verifies the aggregate work and closes
**bob-cli-wa.2**. Individual child phase workers close only their own phase. Nobody in
this child epic closes **bob-cli-wa** or another ancestor plan bead.

The parent decisions are final: `finishing=explicit`, `project_stem=book_prefix`, and
`unnumbered_units=yes`. Include substantive introductions, prologues, prefaces,
forewords, conclusions, epilogues, afterwords, and appendices. Never auto-finish the
project or auto-link a successor. The parent authorized glossary and decision-record
work, but those remain with its documentation phase; this child epic edits no SASE
memory and introduces no new reviewer decisions.

Later parent phases own reading-state aggregation/JSON and `bob ref today`, ongoing
Chapters refresh/doctor, overwrite promotion/reconciliation, reparent/rename, plugin
rendering, and live-book verification. Supply reusable contracts for those phases; do
not implement their behavior here. No live vault mutation is needed for this work.

## Existing work and implementation seams

At investigation, the tree was clean at `fdebac212e07b1dbb8f6152501dd944ae6816bce`. That
commit completes bob-cli-wa.1: `src/native/books/{outline,schema}.rs`, the
Audible/PDF/authored adapters, and outline-only create previews already exist.
bob-cli-wa.2 has no earlier-work notes. Do not repeat the classifier or PDF walker.
Recheck history and bead notes when implementation begins.

Relevant current behavior:

- `highlights_ref/reading_plan.rs::plan_birth_task` chooses `Insert`, adoption, or
  refusal. Its generic parent resolver falls back to `mac_inbox`; ordinary book project
  birth needs strict area/project validation instead of that fallback.
- `highlights_ref/sync.rs` builds the plan, determines residence, renders previews, and
  dispatches `execute_v2_reading_action`. `reading_execute.rs` writes a single
  insertion/edit and intentionally relies on orphan adoption after partial failure.
  `birth.rs` currently owns reread lineage, not a general birth transaction.
- `highlights_ref/intake.rs` holds maintenance then scan locks, pre-syncs, moves the
  queued bundle, plans and guards writes, executes, and commits a scoped path set. Some
  planning errors currently occur after reversible PDF moves; do book-specific preflight
  before installation/moves where inputs are already available, and recheck under the
  locks before the first book-note write.
- `guard.rs::scoped_write_path_set` currently covers a single reading destination.
  Extend it for every book-owned destination and its preconditions; do not silently
  inherit the ordinary insertion's dirty-file exemption for whole-file postimages.
- `capture_project_note.rs::render_project_note` is the common pure project renderer.
  Its defaults include the parent-prefixed filename, `#hide`, and a placeholder task
  when there are no residents. A book adapter must explicitly override those defaults.
- `capture/project_note.rs::stage_parent_projects_catalog` wraps
  `projects::plan_catalogs` over a snapshot, refuses damaged catalogs, and stages the
  parent postimage. Extract the reusable pure portion; retain capture's batch adapter.
- `source_store.rs` already hashes saved sources and validates pointers. Its JSON
  allowlist is `!/.bob/ref-sources/**/*.json`, which also covers chapters.json. Its
  Markdown-bundle lookup requires code.json/PDF identity, so it cannot by itself recover
  an authored outline or a `-W` choice for a queued PDF.
- `intake::IntakeRequest` has an expected Markdown pointer but no book birth options.
  `intake_status.rs` is only a best-effort last-success/last-failure record; do not use
  it as the authoritative pending intent store.
- `region.rs::split_note_body` and `overwrite.rs::body_has_authored_prose`/ frozen-note
  rendering need a shared Chapters ownership span. Exclude only a managed catalog,
  preserving authored same-name headings and fenced examples.
- `books::schema::outline_from_chapters_file` currently calls `BookOutline::new`, which
  reallocates every ID. A persisted outline reader for later phases must verify and
  preserve stored IDs rather than silently derive new ones from titles.

## Governing decisions

Honor these existing rules, with the parent plan's book-specific application:

- `decisions:references-are-ingested-at-birth`: same locks, local queue fallback, and
  one scoped ingest commit; all producers reach the shared writer.
- `decisions:reference-parent-is-projected-eagerly`: reference `parent:` and its managed
  embed both identify the reading task's residence, the book project.
- `decisions:reference-sources-are-preserved-write-once`: immutable, digest-verified
  source bytes and a note-local derived pointer, independent of source.md.
- `decisions:reference-ids-follow-file-stems`: use the finalized reference identity from
  target allocation, including reread suffixes; do not allocate a second identity.
- `decisions:task-deps-are-depends-on-links` and `decisions:task-block-anatomy`:
  canonical Depends-On first, then BLOCKS; fields are projections of ordinary links.
- `decisions:projects-block-from-prj-line` and
  `decisions:subprojects-inherit-project-blocking`: no project-to-own-chapter edge;
  existing book-level or ancestor holds still block residents.
- `decisions:task-lanes-are-sticky` and `decisions:unblocked-tasks-are-offered`: chapter
  sequencing adds no new lane policy, auto-linking, or auto-completion.
- `decisions:note-ready-cap-counts-the-lane` and
  `decisions:recurring-occurrences-walk-when-due`: at most one unblocked chapter;
  ordinary freshness rules govern it, and project visibility follows canonical #hide.
- `decisions:card-editors-cover-authored-type-fields`: `source_chapters` is derived,
  read-only metadata with an owner, not a new authored property.

Do not edit Cargo.toml versions or CHANGELOG.md. This phase does not introduce the
parent epic's separate `bob ref today` contract break.

## Shared contracts

### Birth inputs and durable queue intent

Use one internal typed book request: automatic source selection, explicit parsed
authored outline, or whole-book mode. Authored input wins over automatic sources;
`--chapters` and `--whole-book` conflict. A malformed explicit outline is an error with
the parser's line number, not a reason to fall back to another source.

Automatic source precedence is saved/fetched Audible metadata for Audible books, then
the source PDF's outline for PDF books, else no confident source. Never parse the
rendered Audible dossier's own PDF headings as the book's table of contents. Reuse the
already-landed confidence cap of 40 and source classifiers. Selection is offline at
intake: the writer does not fetch a replacement table of contents.

Preserve explicit options when create installs into xlib but cannot ingest, when `-k`
keeps intake, and when a later `scan -i` or full scan performs birth. Implement an
atomic, versioned host-local pending record under
`bob_cli_state_dir()/ref/book-birth/<vault-key>/<pdf-key>.json`. Record the canonical
vault identity, intended reference type/stem, installed stamped-PDF SHA-256, and typed
request (including parsed authored entries, not a temporary file path). The key must
include both target identity and full PDF digest. This follows the existing host-local
queue policy; it is not reference metadata and never goes in the PDF marker or a
user-editable property. Missing records mean automatic selection; invalid matching
records refuse rather than silently discarding an explicit choice.

Write durable intent before handing off an installed queued PDF; a failed intent write
must not report a safely queued create. Retain it through failed/held intake, and clean
it only after a verified successful birth. Reusing identical intent is idempotent; a
different file at the same target cannot inherit the choice. A dry run writes neither
the record nor the chapter bundle. An already-existing reference never gets implicitly
promoted merely because a record exists.

### BookBirthPlan and storage

Provide a shared plan object carrying finalized reference/project identity, effective
outline, source pointer and bytes, project and parent preimages/postimages, catalog
span/text, warnings, and the full intended write set. Keep selection and rendering
side-effect-free. Human previews, JSON previews, and execution consume this object.

The immutable source path is exactly
`.bob/ref-sources/books/<stem>--<sha12(chapters.json)>/chapters.json`. Serialize schema
v1 deterministically before hashing. Reuse byte-identical existing content; reject
different bytes at that address, unsupported versions, unsafe paths, duplicate task IDs,
and invalid pointers. Read stored IDs verbatim. New outlines still use the landed
allocator. For a failed-confidence birth, persist an empty effective task outline rather
than dangling task addresses; retain candidate information in the preview/diagnostic if
useful. Source rows with no task must never become broken links.

Source bundles join the successful scoped ingest commit and use the existing JSON
allowlist policy. Cover an already-correct allowlist, an ignored bundle diagnostic, and
tracking of the new file in tests; document the existing allowlist rather than editing
Bryan's live .gitignore in this coding epic.

### Canonical born shape

For a normal open book under an unblocked parent:

- Project filename is `book_<final-reference-id>.md`; for the usual reread identity this
  is `book_<base>__v2.md`. References without the optional frontmatter id use their
  finalized allocated note stem; project creation does not require `--include-id`. Its
  parent is the selected area/project, type/template and creation fields follow the
  shared renderer, `task_type` is configured `plan.reading_type` (READ by default), and
  `archive_keep: off` keeps the journal.
- One `#task #prj #ref` line links the reference first and ends in `^prj`. It carries
  the reference's requested reading status and canonical creation metadata. Chapters
  never carry `#ref`. No second classic `^ref-*` task is inserted in the parent.
- Each selected unit is a flat resident `#task #chapter`, with its allocated
  `ch-NN`/unnumbered ID, display title and available minutes/pages. Each after the first
  depends only on the immediately preceding chapter. Use
  `task_dependencies::{format_dependency_line,dependency_id}` and
  `task_dependencies::blocks::format_blocks_line` (or their existing exports). The first
  is Ready and fresh at birth; later chapters are Blocked and unstamped. Derived IDs,
  dependency fields, reverse lines, task order and section grouping must already match
  production reconciliation, including configurable task settings.
- Respect a blocked ancestor immediately. In that case even chapter one is blocked; the
  rule is at most one unblocked chapter, not a bypass of parent blocking.
- Derive #hide and project status with the same rules projects sync uses, including
  affected parent project state. Zero chapters means no placeholder task and an unhidden
  open ^prj. A terminal create/import never manufactures open work; preserve explicit
  terminal intent with the existing terminal status/stamp rules.
- The ref note has `parent: "[[book_<id>]]"`, `![[book_<id>#^prj]]`, derived
  `source_chapters:`, and `## Chapters` with a bob-owned `[!chapters]` callout. Parts
  group links; skipped material has no task. Static chapter/length totals are allowed;
  read/skipped/up-next glyphs and live progress counts are not stored. Preserve
  Highlights, audio, and authored notes.
- Stage the parent's Projects catalog and any required parent lifecycle settling in the
  same batch. Project ownership is established by ^prj/#ref/first target, never filename
  alone. Refuse unrelated occupants (including the existing `book_ideas.md` namespace
  collision), terminal/non-parent destinations, and damaged parent catalogs before
  writes.

With no confident source, create that zero-chapter project and emit exactly one warning
naming `bob ref create … -c FILE -f overwrite`. A scan of existing legacy, classic, or
finished books does not promote them; promotion belongs to bob-cli-wa.5.

## Phase inputs

Implement the typed request, source-selection helper, validated chapter store, and
durable pending-intent codec in `src/native/books/` with narrow adapters in
`highlights_ref`. Reuse `BookOutline`, `ChaptersFile`, and all three source parsers.
Refactor the existing outline-only preview to consume shared selection as a real
production consumer; do not yet change public flags or activate project births.

Test source precedence, malformed authored input, stable serialization/pointer,
write-once reuse/refusal, preservation of stored IDs, empty/over-cap outlines, intent
round-trip and vault/PDF identity isolation. Use temporary directories and existing
sanitized fixtures. Remove transitional dead-code allowances when their consumers land;
any temporary epic-symbol entries must name an open consumer phase.

## Phase shape

Implement the pure BookBirthPlan/project adapter, Chapters region parser/renderer, and
shared parent-catalog planning helper. Extend the shared project renderer only as needed
for explicit book options while keeping capture defaults unchanged. Do not copy a second
project template or run a vault-wide mutating reconciliation to make birth settle after
the fact.

Integrate `source_chapters` into pipeline metadata rendering/carry-forward and
`props/roles.rs` derived-property classification. Preserve it on ordinary sync. Have
`region.rs`, annotation readers, and overwrite prose/archive logic use the owned catalog
span. This is catalog exclusion only, not overwrite promotion.

Test representative rendered plans against production dependency/project planners,
including zero/one/many chapters, part headings, duplicate titles, active area and
project parents, ancestor blocking, and non-default reading type. Verify capture's
project creation behavior is unchanged. Verify catalog-only content is not own_notes,
annotation content, or a reason to make an authored-prose archive; real surrounding
prose and fenced/same-name authored content remain intact.

## Phase execute

Add a book birth action to the shared reading plan and carry it through `sync.rs`,
`reading_execute.rs`, `guard.rs`, scan reporting/planning/application, and intake.
Resolve automatic sources and pending intent at that boundary so CLI create, queued/full
scan, typed ingest (`ingest.rs`), capture jobs, Keep, and Mac invocations all agree.
Wire current producers' existing saved Audible source into selection. Bump
`PIPELINE_VERSION` once when the behavior is activated.

Revalidate project absence/ownership, parent kind/status and exact touched preimages
under existing locks. Capture the complete path set before execution; include project,
ref, changed parent, chapters.json, and the existing PDF/source companions in the scoped
commit. Use existing atomic-write/precondition/rollback helpers in
`highlights_ref/reference_mutation.rs` where possible. Parent catalog edits must never
overwrite an intervening authored change. Do not add nested locks, run git outside the
ingest owner, or commit unrelated dirty notes.

Handle partial-write recovery explicitly: a uniquely matching orphan ^prj can be adopted
and its missing owned catalog/reference pieces completed without resetting existing
chapters, dates, marks, or notes. A completed birth followed by another scan is
byte-stable. If a write fails, restore uncontended postimages where possible; otherwise
report incomplete state and leave enough identity for an idempotent retry. Never
silently create a second reading owner. Test injected late failures and retries.

Integration tests must use real temporary Git vaults and generated PDFs. Verify birth
and queued drain include all files in one scoped commit, ordinary create and non-CLI
intake agree, wrong parent/collision/stale preimage leave no new book state, and
already-classic/legacy/terminal books are not adopted by a scan.

## Phase cli

Add `-c, --chapters FILE` and `-W, --whole-book` to `bob ref create`; sort help and give
precise help/teaching errors. `-c -` reads stdin once; refuse ambiguous use of stdin by
both the source target and chapter file. Validate the final effective ref_type on every
route, including explicit type overrides; both flags refuse on non-books. Carry the
parsed request through local PDF/Markdown/note and URL/Audible routes that resolve to
books, normal create, and `-f reread`.

The overwrite promotion phase remains separate. Expose the typed request to its
preflight interfaces now, and explicitly refuse any new flag on an overwrite path that
cannot yet honor it; never accept and silently ignore the outline or whole-book choice.
State that temporary boundary in the phase handoff note for bob-cli-wa.5. The final
parent epic will make the fail-open recovery command fully operational.

Replace outline-only previews with the complete shared plan: project path/content,
chapter tasks and edges, reference embed/catalog/source pointer, and parent catalog
change. Preserve the existing additive `outline` JSON and add the birth details without
changing non-book JSON. `-W` uses classic birth and previews that shape; it does not
create an empty book project. Preview collision/parent failures are the same as writes,
and dry runs leave vault, queue intent, and source store untouched.

Update the CLI help, `docs/highlights-create.md`, relevant birth sections of
`docs/highlights-ref-sync.md`, and source-store synchronization guidance as needed. Run
`just docs-gen` and `just docs-check`. Leave the broad book guide, memory, and
later-phase behavior to the parent epic. Test all flag/route combinations through shared
adapter coverage rather than duplicating complete fixture suites per caller.

## Aggregate acceptance

Use the existing CLI test harness with fixed BOB_NOW, generated PDFs, sanitized Audible
JSON, offline render/adapter stubs, and fresh isolated Git vaults.

| Scenario                            | Required evidence                                                                                                                                                                    |
| ----------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Audible Four Thousand Weeks fixture | 17 resident chapter tasks, one ^prj owner, expected unnumbered units and no credits/part tasks                                                                                       |
| PDF and authored routes             | Shared classifier/IDs, authored precedence, correct lengths and stable source pointer                                                                                                |
| Born-settled vault                  | `bob task reconcile --dry-run` and `bob projects sync --dry-run` report no pending changes immediately after birth, including the parent                                             |
| Discovery                           | ^prj is the only reference-task owner; no `multiple_open_ref_tasks`; chapters never carry #ref                                                                                       |
| Ready and walk                      | At most one unblocked chapter and one Ready-cap contribution; blocked chapters absent; first chapter becomes due under ordinary freshness, not artificially forced into today's walk |
| Type inheritance                    | Chapter theme suggestion uses configured reading_type despite a conflicting parent-area default                                                                                      |
| Fail open                           | Zero actual chapters, no placeholder, unhidden ^prj, no dangling catalog links, one recovery warning                                                                                 |
| Whole book                          | Classic parent task/embed bytes and behavior match the pre-feature path, apart from required global pipeline-version metadata                                                        |
| Reread                              | Fresh project and chapter family with correct lineage; original chapter marks/notes untouched                                                                                        |
| Queue                               | -k and busy-lock fallback retain -c and -W after the source file/process is gone; drain uses the same identity and never refetches                                                   |
| Refusal/retry                       | Collision, terminal/non-parent, damaged catalog, stale preimage, and failed store writes preserve existing data; late failure retry creates no duplicate owner                       |
| Managed prose                       | Chapters excluded from own_notes/annotation counts/frozen archive, while authored prose and Highlights survive                                                                       |
| Existing references                 | Repeat scan is stable; no automatic promotion of classic, legacy zorg, or finished books                                                                                             |

Each phase runs its focused Rust/CLI regressions and formatting/lint checks appropriate
to the changed code. The cli phase or land agent runs final `just check` and
`just docs-check` after generated output is current. Use `/sase_monitor` for long
verification according to the host workflow; do not end a turn with a live command.
Record exact commands, results, and any limitations on the relevant phase bead.

## Completion and downstream handoff

The child land agent confirms all acceptance evidence, reviews the diff, and records the
shared API names, pending-intent location/identity contract, source_chapters reader,
catalog ownership helpers, and overwrite integration boundary on bob-cli-wa.2. That
supplies the state/catalog/promotion/moves phases with concrete contracts.

Before closure, run `sase bead epic-symbols bob-cli-wa.2`; there were none during
planning. Also clear or re-key any child-phase temporary symbol exemptions before those
child phases close. Close only completed assigned child phases during their work; after
the child epic lands, its land agent closes bob-cli-wa.2 with the aggregate verification
note. Leave bob-cli-wa to its own land agent.

Discovered out-of-scope work becomes a `PROPOSED FOLLOW-UP:` note on the worker's
assigned phase, not a new task bead. A check failure reproduced identically on the clean
base is recorded with evidence and any existing tracking bead; it does not leave a
completed phase open.
