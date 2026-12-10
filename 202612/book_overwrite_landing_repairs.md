---
tier: tale
title: Preserve book overwrite content and finish bob-cli-wa.5.1
goal:
  Repair the remaining promotion, reconciliation, and preview gaps, verify the
  integrated implementation, and close bob-cli-wa.5.1 plus parent phase bob-cli-wa.5.
size: medium
proposed_by: bbugyi200.athena.bob-cli-wa.5.1.land
proposed_with: codex/gpt-6-astra
bead: bob-cli-wa.5.1
create_time: 2026-12-10 01:29:25
status: done
---

- **PARENT:**
  [202612/book_overwrite_promotion.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/book_overwrite_promotion.md)
- **BEAD:**
  [bob-cli-wa.5.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-wa/bob-cli-wa.5.1.md)

# Finish book overwrite preservation and land bob-cli-wa.5.1

## Assignment and boundaries

Finish the remaining work in `bob-cli-wa.5.1`, then complete its landing in this tale.
Its linked plan is `plan:202612/book_overwrite_promotion.md`, at the repo-relative
plans-sidecar path `sase/repos/plans/202612/book_overwrite_promotion.md`. Its direct
parent is **phase `bob-cli-wa.5`**, within epic `bob-cli-wa`. Close the child epic and
that parent phase only. The containing epic has its own land agent. This tale has no
separate land agent: its coder owns verification and closeout.

This is substantial but bounded work for one coding agent: repair the existing overwrite
overlay, its transaction comparison, and its preview from known source defects. Reuse
the existing transaction, chapter renderer, source selection, link repair, and fixture
seams. Do not introduce another transaction or split this into agents. No live-vault
writes, plugin or Mac changes, memory changes, version bumps, or changelog edits belong
here.

The inherited decisions remain final: explicit book finishing, `book_<stem>.md` project
names, and substantive unnumbered units become chapters. Parent-authorized glossary and
decision-record work belongs to `bob-cli-wa.8`.

## Verified starting point

The landing audit read the epic and all notes on children `.1` through `.4`, both linked
plans, the governing decisions, implementation, acceptance tests, and commit history.
All four child phases are closed. None has a `PROPOSED FOLLOW-UP:` entry. The latest
fetched `origin/master` equaled the clean checkout at `4aeec603`.

The epic commits are `6be7856c` (overlay), `67ca1eaf` and `23c4d7f3` (transaction),
`7b19081e` (reconciliation), and `4aeec603` (routes). Their implemented foundations are
present: task transplantation and link repair; one recoverable scoped overwrite;
publication failpoints and recovery tests; immutable chapter bundles; protected catalog
projection through surviving tasks; local PDF, Markdown, vault-note, PDF URL/arXiv and
Audible selection; human/JSON previews; and the sanitized 17-chapter Audible
promotion/reconciliation acceptance test.

Since the first epic commit, sibling work landed book reparent/rename (`054ed7cc`),
chapter-derived state and `ref today` (`fc1d5a4c`), stable catalogs and renamed store
pointers (`28db1ef7`, `e425353f`, `6e4bbc85`, `58c0a119`), overwrite proof/retry repairs
(`4962489f`, `3a43f48a`, `b3cfd623`), and unrelated capture grammar/docs changes. Keep
those repairs. In particular, use `books::maintenance::catalog_outline_for_project`,
preserve renamed immutable-store pointers, and do not revert the settled-subtree or
annotated archive fixes. The capture/docs changes have no additional overwrite consumer
to wire up.

The findings below are static source evidence on `4aeec603`, not claimed passing
regression tests. The lander did not run `just check` before this repair proposal. Both
`sase bead epic-symbols bob-cli-wa.5.1` and `... bob-cli-wa.5` reported none. The
current justfile has `check`, but no `fix` or `symvision` recipe.

Follow-up triage is recorded on `bob-cli-wa.5.1`: no child proposals exist. The separate
pre-existing first-chapter freshness mismatch belongs to active parent epic `bob-cli-wa`
and is recorded there through `/sase_new_task` with source snapshot
`file:explicit:3541d1be3e355fe9b5c4e6bf`; do not create a duplicate or block this child
landing on a parent-wide birth-policy repair. The shared renderer currently stamps
`created`, not `fresh`; preserve its current birth rules here and keep authored
freshness protected. If parent changes land while implementing, incorporate their
canonical generated shape into the untouched comparison without resetting user progress.

## Governing decisions

- `decisions:task-block-anatomy`: promotion maps notes to `## Notes`, drawers to named
  H2s, outer requirements to `## Tasks` rows, and keeps managed links/logs with their
  owner; preserve descendant identities and authored text.
- `decisions:task-deps-are-depends-on-links`: reuse canonical link resolution and
  dependency IDs, with Depends-On authoritative and BLOCKS derived.
- `decisions:reference-parent-is-projected-eagerly` and
  `decisions:reference-ids-follow-file-stems`: owner, embed, parent, and repaired
  addresses agree without changing the reference identity.
- `decisions:references-are-ingested-at-birth`,
  `decisions:reference-sources-are-preserved-write-once`, and
  `decisions:open-pdf-writes-are-coordinated`: retain lock order, immutable bundles,
  coordination, exact preimages, recovery, and one scoped commit.
- `decisions:projects-block-from-prj-line`,
  `decisions:subprojects-inherit-project-blocking`, `decisions:task-lanes-are-sticky`,
  and `decisions:unblocked-tasks-are-offered`: retain holds, progress, and explicit
  finishing; never manufacture an owner-to- chapter dependency or auto-link a successor.

## 1. Preserve all authored project content during reconciliation

Work principally in `src/native/highlights_ref/overwrite/book.rs`.

`splice_chapter_blocks` currently computes one interval from the first parsed chapter
through the last chapter's end and skips every line in that interval.
`parse_existing_chapters` skips nonchapter subtrees, so `classify_protected` can still
call a project untouched when an unrelated task, note, heading, or literal example lies
between two chapters. Replacement then deletes that content.

Replace only proven chapter block spans, preserving all intervening and surrounding
bytes. Bound chapter recognition to actual task regions and share the existing
Markdown/task readers where possible. Ambiguous or malformed shapes must select
protected reconciliation, not disappear from the safety proof. Preserve newline style,
section headings, and authored order. Verify that filling an empty project also settles
the owner's `#hide` and task sections so reconcile/projects sync are no-ops; the current
splice leaves the original unhidden owner unchanged.

The untouched predicate also only checks field _names_. `has_custom_fields` accepts any
`type`, `created`, `id`, and `dependsOn` values and does not protect additional tags.
For example, changing a chapter's `[type:: READ]` to `[type:: STUDY]` passes the
predicate and is silently overwritten from project `task_type`. Compare a chapter
against its canonical generated baseline, permitting only specifically understood
derived differences. Authored type/tag/field changes, unknown child content, altered
chains, and uncertain baselines protect the chapter set.

`external_chapter_blocker` currently searches raw `<book-stem>#^<id>` and an incorrect
hyphen-to-underscore dependency spelling, then skips the whole book and reference notes.
It misses supported `.md`, relative/encoded Markdown links, same-note links in authored
project prose, and authored links outside the ref's generated catalog. Resolve consumers
through the existing link/dependency grammar and `NoteIndex`; exclude only owned spans
that are safely regenerated. Protect any removed or repurposed identity with a consumer
that cannot be safely preserved. Do not treat literal code/comments as live consumers or
rewrite them.

Add regression cases using the existing settled-book fixture: an interleaved ordinary
task with notes, prose between chapters, a custom type and tag, malformed chapter
identity, and each supported inbound link form. Assert the unrelated bytes and all
protected chapter bytes survive, and that an ordinary untouched replacement still works
rather than conservatively disabling replacement for every book.

## 2. Finish owner promotion and transaction invariants

`rewrite_owner_fragment` currently changes the first line and appends the complete old
child subtree under `^prj`. It does not map notes, drawers, requirements, and subtasks
into project anatomy as the governing decision requires. Use the shared
`task_anatomy`/child classifiers and existing promotion conventions to make that mapping
in the overlay. Preserve text, log bytes, anchors, relation mirrors, and outgoing
same-note targets. Keep all resulting writes in the same transaction. Extend the
classic-promotion fixture with a requirement containing notes, a named drawer, loose
notes, and a subtask; assert both correct homes and repaired consumers.

Existing-project reconciliation preserves the owner verbatim even when the request
explicitly changes its status. `execute::apply_and_verify` computes the requested mark
and `verify_book_promotion` demands it, so a changed `-s` can fail after publication and
roll back. Plan explicit allowed owner status/title edits once, using ordinary
overwrite's established semantics, separately from protected chapter bytes. No explicit
owner change means preserve its mark/history; finishing never implicitly closes or
reopens chapters. Add execution tests for changed owner status, terminal-owner reopen,
and replacement title with progressed chapters. Keep book status derived from chapters
where the sibling state implementation requires it.

Before the locked mutation, `execute_with_sync_and_session` compares the initial plan
with the locked replan using only the bundle hash, task, note path, and PDF path. The
later accessor compares the locked plan to a fresh plan, but that does not establish
equality with the user's original preview. A newly linked chapter in a previously
untouched note can change reconciliation mode without changing the bundle's preimages.
Compare the complete relevant initial/locked overlay (reuse `same_locked_preflight`)
before publication. Freeze title, outline, and timestamp consistently first. Test a
pre-sync callback that adds such a consumer: return `preimage_changed`, retain the
external edit, and publish no overwrite. Retain all existing four book publication
failpoints, retry, and proved-commit tests.

## 3. Make previews describe the actual planned work

The classic overlay populates `LinkRewrite.path` with the old owner's source path for
every identity mapping, even when the changed link is in another note. Build the preview
records from actual repaired spans/postimages, retaining each affected file and
before/after target. Include dependency/owned-link changes under the existing supported
repair rules; do not list fenced examples as mutations.

`overwrite/local.rs` labels every `touched_path` an update, although these include
protected projects and existing immutable stores. Distinguish created/changed files,
unchanged inputs, and reused stores from the overlay's actual postimages. Keep human and
JSON representations consistent. `diff_outlines` currently reduces entries to ID/title
pairs, so add the required locator/reorder differences; compare against surviving tasks
where source and protected task identity diverge.

Exercise source-aware preview parity at the existing route seams. The Markdown and
vault-note paths currently preview heading-derived outlines but may replace them with a
different rendered-PDF outline before execution. Freeze one chapter identity selection
from the selected source, and represent any later derived locator enrichment honestly; a
preview must not promise replacement of different tasks than execution. Preserve
authored `-c` precedence, authoritative Audible chapters, `-W` behavior, and cheap
refusals before expensive source work. No dry-run pandoc/listen, intent/store
publication, or vault commit is allowed. JSON stdout must parse as one JSON value,
including warning paths.

Extend the sanitized 17-unit Audible acceptance fixture to include another task's
relation, another note's log mention, a daily Task Link, and a Markdown link. Assert
preview file/target accuracy and a real promotion followed by a real identical overwrite
(not only a repeated dry run). Keep progress-preserving source replacement and later
sync coverage. Add representative Markdown/vault-note preview/execution parity
assertions using existing offline renderer fixtures. Update inaccurate contract/help
text only where needed, after reading `docs.md`; regenerate with `just docs-gen` when
CLI/help output changes.

## 4. Verify the integrated result

Fetch/read later master commits before finishing and integrate any newly landed
book-state/catalog/move changes with these repaired paths. Preserve sibling rename and
reparent semantics; cover a renamed or reparented promoted book retaining its valid
historical store pointer and surviving chapter identities. Reuse the shared catalog and
facts helpers instead of adding parallel recognition rules.

Run the focused overwrite planner/executor tests and applicable book/Audible CLI tests,
including the added regressions. Confirm no-op task reconcile and project sync on
settled promotion, empty-to-chapter, and untouched replacement fixtures. Use
`cargo fmt --all` (or `just fix` only if that recipe now exists), then **`just check`**
and `just docs-check`. Do not run `just check-full`. A full-check infrastructure failure
is not remaining epic work when `just check` passes. Use `/sase_monitor` for long
verification, with an explicit continuation that finishes this tale's closeout; never
end while a monitor staging command is running. Record actual commands and results, not
merely earlier agents' reported passes.

All epic-caused failures remain part of this tale. Handle genuinely unrelated
discoveries through `/sase_new_task`, and append their outcomes to the epic note. No
commit SHA, push, or CI job produced by this tale is a prerequisite for closing the
epic. The host commits the completed code after `/sase_final`.

## 5. Complete the landing in the coder's turn

After verification, re-read `bob-cli-wa.5.1` and every descendant's notes and check
linked-plan readiness. If the host assigned this tale a separate descendant bead,
complete and close it normally once its implementation and checks are finished so it
does not remain an unfinished descendant. Never force a successful landing.

1. Run `sase bead epic-symbols bob-cli-wa.5.1`. Resolve every listed symbol by wiring it
   up, privatizing it, adding an appropriate non-test pragma, or deleting it under the
   Symvision policy; re-key an entry only to a still-open later bead that really needs
   it. Repeat until none remain.
2. Close with `sase bead close bob-cli-wa.5.1 --note "<verification>"`. The note must
   cover all four child phases/notes, the source and commit audit, preservation
   regressions and transaction proof, drift integration, actual check outcomes, and the
   follow-up triage from this tale. If refused for symbols, finish cleanup and retry. If
   refused for unfinished named phases, finish or deliberately resolve their real scope;
   never use `--force` merely to get a successful close.
3. Run `just symvision` if the recipe is available; otherwise record its absence. Open
   the plans sidecar through `/sase_repo`, use audited artifact reads for plan content,
   and set `status: done` in the frontmatter of `202612/book_overwrite_promotion.md`
   under the printed plans-repo path.
4. Read `sase bead read bob-cli-wa.5.1 -r "Need the parent link"` and verify the direct
   parent is still phase `bob-cli-wa.5`. Read that phase and confirm this child
   completed its classic-promotion/link-repair and progress-preserving reconciliation
   scope. Run `sase bead epic-symbols bob-cli-wa.5`, retire any leftovers, then close
   only that phase with
   `sase bead close bob-cli-wa.5 --note "<verified child landing and phase scope>"`.
   Re-closing an already normally closed phase is safe; do not force it. Leave
   `bob-cli-wa` and `books_as_chaptered_projects.md` for their waiting land agent.
5. Finish this tale's own plan status as required by its host and submit `/sase_final`
   with commit decisions for every changed repository, including the plans sidecar.
   Report the epic and parent-phase outcome. Do not defer closeout until after this
   turn's commit, push, or CI result.
