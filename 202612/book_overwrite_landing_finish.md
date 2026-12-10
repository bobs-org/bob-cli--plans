---
tier: tale
title:
  Map promoted book-owner anatomy, finish overwrite acceptance, and land bob-cli-wa.5.1
goal:
  Finish the last book-overwrite gaps (owner anatomy mapping on classic promotion,
  transaction and route acceptance coverage), verify the integrated result, and close
  bob-cli-wa.5.1 plus its parent phase bob-cli-wa.5.
size: medium
proposed_by: bbugyi200.athena.bob-cli-wa.5.1.land
proposed_with: claude/opus
bead: bob-cli-wa.5.1
status: done
---

- **BEAD:**
  [bob-cli-wa.5.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-wa/bob-cli-wa.5.1.md)
- **AGENTS:**
  - [bbugyi200.athena.bob-cli-wa.5.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wa.5.1.land.md)
- **COMMITS:**
  - [ea2924d](https://github.com/bobs-org/bob-cli/commit/ea2924d440bdc0230c3d9c49f4e2eaaa80c52d8c)
    — feat(highlights): map classic book promotion anatomy and finish overwrite landing

# Finish book overwrite landing for bob-cli-wa.5.1

## Assignment and boundaries

This tale finishes child epic `bob-cli-wa.5.1` (plan:202612/book_overwrite_promotion.md,
plans-sidecar path `sase/repos/plans/202612/book_overwrite_promotion.md`) and then lands
it in the same turn. Its direct parent is **phase `bob-cli-wa.5`** of epic `bob-cli-wa`.
Close the child epic and that phase only; `bob-cli-wa` has its own waiting land agent.
No other agent resumes this landing, so the coder owns verification and closeout.

Out of scope: live-vault writes, bob-plugins or Mac changes, memory edits, version
bumps, `CHANGELOG.md`, and glossary/decision records (they belong to `bob-cli-wa.8`). Do
not introduce a second overwrite transaction or a parallel chapter recognizer.

**Never run `git stash` in the workspace.** The previous tale coder stashed its whole
diff to test the clean tree, was killed before popping it, and its work was only
recovered later by hand. To compare against clean master, use a separate
`git worktree add --detach <tmp> HEAD` and remove it afterwards.

## Starting point

All four child phases (`bob-cli-wa.5.1.1`–`.4`) are closed; none has a
`PROPOSED FOLLOW-UP:` entry. Epic commits: `6be7856c` (overlay), `67ca1eaf` and
`23c4d7f3` (transaction), `7b19081e` (reconciliation), `4aeec603` (routes). Later
sibling commits (`054ed7cc` rename/reparent, `fc1d5a4c` state/today, catalog and store
fixes `28db1ef7`, `e425353f`, `6e4bbc85`, `58c0a119`, overwrite proof/retry fixes
`4962489f`, `3a43f48a`, `b3cfd623`) stay as they are; the capture/docs commits since
have no overwrite consumer.

The second land-agent turn committed the recovered first-tale work plus its own repairs.
`src/native/highlights_ref/overwrite/book.rs` now has:

- a per-span `splice_chapter_blocks` that replaces only proven chapter spans and keeps
  intervening tasks, prose, headings, and blank-line separators, plus owner `#hide`
  settling on an empty-to-chapter fill (`ensure_owner_hide`);
- an untouched predicate that compares generated fields exactly (`type`, the first
  chapter's `created`, `id`, a single exact `dependsOn`), protects extra tags
  (`has_authored_tags`), and protects any `#chapter` task without a provable identity
  (`unproven_chapter_tasks`);
- `external_chapter_blocker`, which probes consumers with the canonical
  `collect_done::repair_links_in_note_with` grammar after masking only regenerated spans
  and normalizing relative or percent-encoded targets (`canonicalize_relative_links`);
- `apply_owner_edits`, which applies ordinary overwrite owner semantics through
  `execute::rewrite_task_alias` and `execute::rewrite_task_subtree`: an explicit `-s`
  sets the mark, and a real title change (`OverlayInput.title != existing_title`)
  rewrites aliases on links to the reference note. `stamp_close_date` only stamps `^ref`
  lines, so `^prj` owners change only their mark;
- `build_link_rewrites`, which builds per-consumer-file before/after records from the
  canonical repair one moved identity at a time;
- locator-aware `diff_outlines`.

`execute.rs` compares the full initial and locked overlays with `same_locked_preflight`.
`local.rs` labels created, updated, and unchanged files from actual postimages. The
Markdown and vault-note routes in `create.rs` keep the previewed heading outline at
execution instead of re-selecting a rendered-PDF outline.

Verified at that point: 126 `highlights_ref::overwrite` lib tests, 751 `highlights::`
CLI tests, the clippy gates, `cargo fmt --check`, and `just docs-check` all pass.
`just check` fails only on
`ref_library::rename::book_rename_moves_the_project_pair_and_rewrites_chapter_ids`. That
failure is pre-existing: it fails on clean master `7f47361e` and at its introducing
commit `054ed7cc` (bead `bob-cli-wa.6`), and it is recorded as a `DISCOVERED ISSUE` on
`bob-cli-wa`. It is not this tale's work; do not block on it. Confirm that it is still
the only failure.

Discovered-work triage for the epic is already done and noted on `bob-cli-wa.5.1`.
Append to that note only for new discoveries, through `/sase_new_task`.

## Governing decisions

- `decisions:task-block-anatomy`, `decisions:drawers-keep-their-names`,
  `decisions:task-reqs-are-met-with-their-task`: promotion maps the block one level out.
  Outer requirements become `## Tasks` rows, drawers become H2 sections, and notes go to
  `## Notes`. Managed link lines and logs stay with the owner byte for byte, and nothing
  is dropped or flattened into chapter source.
- `decisions:task-deps-are-depends-on-links`: Depends-On is authoritative. Repair
  derived IDs and mirrors with the canonical machinery.
- `decisions:reference-parent-is-projected-eagerly`,
  `decisions:reference-ids-follow-file-stems`: owner, embed, parent, and repaired
  addresses agree without changing the reference identity.
- `decisions:references-are-ingested-at-birth`,
  `decisions:reference-sources-are-preserved-write-once`,
  `decisions:open-pdf-writes-are-coordinated`: keep the lock order, write-once bundles,
  coordination, exact preimages, recovery, and the single scoped commit.
- `decisions:projects-block-from-prj-line`, `decisions:task-lanes-are-sticky`: keep
  holds and progress, never manufacture an owner-to-chapter dependency, and never finish
  or reopen chapters implicitly.

## 1. Map the promoted owner's anatomy one level out

Today `rewrite_owner_fragment` in `overwrite/book.rs` rewrites only the classic task's
first line and leaves its whole subtree under `^prj`. This keeps every byte, but it does
not give children their project homes. Implement the mapping in the overlay, inside the
same postimage, using `crate::native::task_anatomy::task_anatomy` roles and the
`task_reqs` and drawer recognizers. The contract is `docs/projects.md` ("Promotion moves
the boundary one level") and `docs/task-requirements.md` §8. The Ctrl+Shift+Alt+N seed
in bob-plugins is the behavior twin; open it through `/sase_repo` only if the docs leave
a case ambiguous.

- Managed link lines (Depends-On first, LINKS, BLOCKS and LINKED FROM mirrors, MOVED,
  legacy Sub-projects) and managed logs (Cancel, Schedule, Work, Rotten, Reopen headers
  with their rows) stay under `^prj` byte for byte.
- Outer pending requirements become open `## Tasks` rows
  (`- [ ] #task … [created:: …]`). Their descendant requirements stay requirements, and
  their direct notes follow the Notes rule. A dropped `[-]` requirement becomes a `[-]`
  row that keeps its Cancel Log, and a legacy `[x]` stays `[x]`. A nested `#task`
  subtask moves to `## Tasks` with its subtree.
- Loose notes, the Notes drawer, `[>]` stubs, and unmarked children (images and Gmail
  links included) merge into one `## Notes` section. A bold drawer becomes a
  `## <Title>` section with its title byte for byte. Where the seed would refuse
  (`not_a_drawer_title`, `reserved`), refuse the overwrite before any write.
- Place promoted rows after the chapter blocks so chapters stay one contiguous chain.
  Keep every block anchor so repaired consumers (`book_<stem>#^<id>`) and same-note
  relations still resolve. Recompute `expected_subtree`, owner `#hide`, and the parent
  catalog from the mapped postimage.

Replace `classic_promotion_carries_owner_children_verbatim` with mapping coverage:

- a requirement with a note and a child requirement;
- a dropped requirement with a Cancel Log;
- a loose note, a NOTES drawer, a bold `**Research**` drawer, and a `[>]` stub;
- an anchored subtask linked from another note.

Assert each home and the byte-preserved text. Also assert that consumer repair is
correct, and that task reconcile and project sync are no-ops on the postimage.

## 2. Transaction coverage in `overwrite/execute.rs`

Use the existing book test seam (`book_*` tests, injected sync, failpoints):

- A pre-sync callback adds a live consumer, in another note, for a chapter that the
  fresh outline would retitle. The initial plan was untouched and the locked plan
  becomes protected, with unchanged bundle preimages. Expect `preimage_changed`, the
  external edit retained, and no store, project, reference, or commit publication.
- Execute and verify an explicit owner status change on an untouched reconciliation.
  Also execute a terminal-owner reopen (`[x]` owner with `-s ready`) and a replacement
  title with progressed (protected) chapters. In each case chapter bytes must stay
  identical and `verify_book_promotion` must pass.
- Keep the four book publication failpoints, retry, and proved-commit tests green.

## 3. Route acceptance and preview parity

- Extend the sanitized 17-unit Audible acceptance fixture in `tests/cli/highlights/`
  with four consumers: another task's relation, another note's log mention, a daily Task
  Link, and a Markdown link. Assert that the human and JSON previews list each consumer
  file with its before/after target in `link_changes`. Then run a real promotion
  followed by a real identical overwrite. That rerun must be byte-stable, with no second
  project or owner.
- Markdown and vault-note routes: assert that the previewed chapter identities equal the
  executed ones, which pins the frozen heading outline. Keep authored `-c` precedence,
  `-W` behavior, and cheap refusals before source work. A dry run invokes neither pandoc
  nor listen, and writes nothing.
- JSON stdout must parse as exactly one value, including on warning paths.
- Update help or contract text only where it is now inaccurate (read `docs.md` via
  `/sase_memory_read` first), and run `just docs-gen` if CLI help changes.

## 4. Verify

Before finishing, fetch and read any new master commits, and integrate any book-state,
catalog, or move changes. Run the focused overwrite and book tests, then
`cargo fmt --all`, **`just check`**, and `just docs-check`. Do not run
`just check-full`. Use `/sase_monitor` for long runs, with an explicit continuation that
finishes the closeout below. Record the actual commands and their results.

## 5. Closeout (final step, same turn)

1. Re-read `sase bead read bob-cli-wa.5.1 -r "Final landing check"` and every
   descendant's notes. If the host gave this tale its own descendant bead, close it
   normally once the work and checks are done.
2. Run `sase bead epic-symbols bob-cli-wa.5.1`. Resolve each entry by wiring it up,
   privatizing it, adding a non-test pragma, or deleting it. Re-key an entry only to a
   still-open later bead that needs it. Repeat until none remain.
3. Run `sase bead close bob-cli-wa.5.1 --note "<verification>"`. The note covers the
   four phases, the source and commit audit, this tale's anatomy, transaction, and
   acceptance evidence, drift integration, the actual check results (naming the
   pre-existing rename failure), and follow-up triage. If the close is refused for
   symbols, clean up and retry. Never use `--force` merely to make the close succeed.
4. Run `just symvision` if the recipe exists; otherwise record that it is absent.
   Through the plans sidecar (`/sase_repo`; plan content via `sase artifact read`), set
   `status: done` in the frontmatter of `202612/book_overwrite_promotion.md`. Do the
   same for the superseded first landing tale
   `202612/book_overwrite_landing_repairs.md`, whose work this tale completes.
5. Run `sase bead read bob-cli-wa.5.1 -r "Need the parent link"` and confirm that the
   parent is phase `bob-cli-wa.5`. Read that phase and confirm its classic promotion,
   link repair, and progress-preserving reconciliation scope is complete. Then run
   `sase bead epic-symbols bob-cli-wa.5`, retire any leftovers, and close only that
   phase with
   `sase bead close bob-cli-wa.5 --note "<verified child landing and phase scope>"`.
   Leave `bob-cli-wa` and `books_as_chaptered_projects.md` for their land agent.
6. Finish through `/sase_final`, with commit decisions for every changed repository,
   including the plans sidecar. Report the epic and phase outcome. Closeout must not
   wait for this turn's commit, push, or CI result.
