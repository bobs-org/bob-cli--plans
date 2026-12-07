---
tier: tale
title: Reparent archived reference reading tasks
goal:
  Complete bob-cli-vg.4 with guarded archive-to-archive moves, correct residence and
  embed projections, and verified move-back behavior.
size: medium
proposed_by: bbugyi200.apollo.bob-cli-vg.4
proposed_with: codex/gpt-6-astra
bead: bob-cli-vg.4
status: done
---

- **PARENT:**
  [202612/ref_reparent_residence_rule.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ref_reparent_residence_rule.md)
- **BEAD:**
  [bob-cli-vg.4](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-vg/bob-cli-vg.4.md)
- **AGENTS:**
  - [bbugyi200.apollo.bob-cli-vg.4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-vg.4.md)
- **COMMITS:**
  - [4816230](https://github.com/bobs-org/bob-cli/commit/4816230f2f06bbf469b5289e97860d5ea19dc855)
    — feat(ref)\!: transplant closed archived reading tasks on reparent

# Reparent archived reference reading tasks

## Scope and accepted choices

Complete only phase `bob-cli-vg.4` (archive-transplant) of
`plan:202612/ref_reparent_residence_rule.md`. When a reference's selected closed reading
task is in `done/`, `bob ref reparent <REF> <PARENT>` must move that block into the
destination parent's archive under its close month, repair its links and reference
projection, and commit the complete change once. Running the command again must be a
no-op; the reported move-back argv must work.

The phase has no earlier work or remaining-work notes. The prerequisite is already on
the inspected base: `54e5f56f` added the reparent command and `1300db26` fixed its check
gate. Do not rebuild that command. There are no `--epic-symbol` entries for this phase
at planning time. Recheck before closing.

The epic's final choices are `archive_transplant=yes`, `stamp_freshness=yes`, and
`batch_form=yes`. Honor all three without new reviewer decisions. Freshness continues
through the existing canonical helper, whose documented `Closed` refusal preserves
done/cancelled roots unchanged; this phase does not override that refusal or reopen a
task. The approved memory edits belong to other phases; this tale changes no memory. No
new CLI flags, plugin changes, Mac changes, or live-vault operations are needed.

This is one medium implementation because the missing path can compose existing pure
archive, transplant, projection, and transaction helpers. It does not need another
general-purpose archive command or changes to ordinary task-move policy.

## Governing rules

- `decisions:reference-renames-keep-identity` and
  `decisions:reference-ids-follow-file-stems`: preserve the reference note path, PDF
  bytes, reference `id`, reading-task block ID, title, source URL, annotations, and
  lineage. No ID suffixing on collision.
- `decisions:task-block-anatomy`, `decisions:task-reqs-are-met-with-their-task`, and
  `decisions:task-deps-are-depends-on-links`: move the whole task subtree, preserve
  requirement checkboxes and authored content, and repair both link destinations and
  their derived dependency tokens through shared helpers.
- `decisions:references-are-ingested-at-birth` and
  `decisions:open-pdf-writes-are-coordinated`: retain reparent's current
  `TaskCommandShell` lifecycle and maintenance lock; this operation writes no PDFs and
  takes no `scan.lock`.
- `decisions:ready-is-freshness-gated` and the epic's stamp decision: reuse canonical
  stamping semantics, including the closed-task exclusion.
- `decisions:projects-block-from-prj-line`: retain existing live-task destination
  behavior; archive transplant leaves the task closed in an archive and never turns it
  into an active resident or runs an implicit restore.
- `decisions:bob-cli-releases-ride-a-daily-train`: this is additive behavior; do not
  edit Cargo versions or `CHANGELOG.md`.

The parent epic's byte-preservation rule remains binding: reference frontmatter changes
only through lossless `parent:` span edits; reference body changes only in the managed
embed slot or supported inbound-link repairs.

## Current seams and pitfalls

- `src/native/highlights_ref/reparent/plan.rs::build` rejects archived selections as
  `archived_task`. Its existing loop stages every reference against one evolving
  `VaultSnapshot` before constructing a single `WritePlan`.
- `task_move::plan_task_move` refuses all archive destinations, even in restore mode.
  Keep that public behavior. Use a small dedicated pure archive planner under
  `highlights_ref/reparent/archive.rs`, returning postimages and move/repair records
  that the existing reparent facade can compose.
- `collect_done::pair::ArchivePairIndex::from_contents` builds the metadata-first pair
  census from captured buffers. `for_archive` and `for_source` distinguish safe
  bindings, absence, and conflicts. A refusal is never permission to infer a filename. A
  valid reciprocal noncanonical pair must remain usable.
- `collect_done/archive.rs` owns archive frontmatter, source `done_tasks:` edits, and
  month-aware insertion. `collect_done/plan.rs` derives close months with
  `ref_tasks::close_date` plus strict calendar parsing, falling back to `Undated`.
  `task_move/plan.rs::trim_emptied_month_headings` already performs fence-aware
  trimming. Expose or extract narrow reusable helpers rather than duplicating these
  algorithms.
- `task_move::transplant` provides range cutting/removal, collision checking,
  moved-fragment repair, vault-wide repair, and owned-field repair. Reuse the same
  repair sequence as task move, including destination repair before insert.
- `ref_residence::apply_residence_projection` currently uses one route for both
  frontmatter and embed. Archives require two: `parent: "[[bob]]"` but
  `![[done/bob_done#^ref-example]]`. The verifier also assumes a single route.
- `reparent::make_write_plan` currently requires every output to have an existing UTF-8
  input. A new archive needs a captured missing preimage using
  `task_status_hooks_write::capture_optional` / `InputKind::Archive`, with that input
  included in the guarded read set. Never substitute unguarded file writes.
- `tests/cli/ref_library/reparent.rs::batch_is_all_or_nothing_and_preserves_duplicate_resolution_order`
  currently uses a valid archived reference as its failing batch member. Replace that
  with a real binding conflict when archived reparent becomes supported.

## Implementation

### 1. Plan a closed archive block transplant from the staged snapshot

After existing reference resolution and ambiguity checks, dispatch a selected archived
task to the dedicated archive planner. Continue refusing an unresolved v2 owner; do not
treat an open task incorrectly stored in `done/` as movable or fall back to a
frontmatter-only update.

Build the pair index from the current staged snapshot for each archive request, so an
earlier member of a batch can create or extend the same archive. Resolve the source
archive's binding and the requested live parent's destination pair:

- Source must have one safe bound parent. An orphan, contradictory binding, or ambiguous
  binding refuses with structured `archive_binding_conflict`.
- Use the existing bound destination archive when there is one, including a valid
  reciprocal noncanonical path. If safely missing, create its canonical path from
  `SourceLookup::Missing`. Do not rename unrelated archives or run retention-based
  collection as part of reparent.
- Refuse unsafe destination bindings as `archive_binding_conflict`, with the affected
  paths and an actionable hint. Never overwrite an archive's contradictory `parent:` or
  silently merge competing archives.

Resolve the selected block by exact path and stable block ID against staged bytes, not a
line number from the initial library index. Reuse task selection and subtree boundaries.
Require a closed reading root and no open `#task` descendants; untagged
requirement/checklist descendants may remain unchecked. Duplicate or ambiguous anchors
refuse. Move the complete subtree, preserving closed status, completion/cancellation
dates, historical fields, prose, notes, drawers, and fenced code except supported
link/dependency repairs.

For an actual move, check every incoming anchor against the destination with
`IdCollisionPolicy::Refuse`; report `block_id_collision`, never rename even a descendant
anchor. Derive the destination heading from the root's valid close date, or `## Undated`
when none is valid. Reuse archive insertion to merge into an existing month or create
the heading in canonical order. Create a missing archive with canonical `parent:` and
`type: "[[done]]"`, and losslessly ensure the destination live note's `done_tasks:`
points at its archive. Keep the source archive and its pairing even when empty; only
trim newly empty month headings.

Construct moved targets for all subtree anchors. Run moved-fragment repair, destination
repair, vault-wide repair, and owned-field repair as in task move. This includes
pathless links to anchors that stay in the source, links within the subtree,
wiki/Markdown embeds and aliases, dependencies, and supported owned references. Preserve
literal code examples. Locate final task lines by identity after insertion and all
repairs.

### 2. Integrate projection and reports without changing live behavior

Factor the pure projection helper to accept a residence route and a separate embed-note
route. Keep the existing single-route entry point as a wrapper for live callers and
golden vectors. Archive callers pass the destination live parent as residence and the
actual destination archive path without `.md` as embed target. Retain disagreement and
malformed-frontmatter refusals. Extend projection verification to check those two
distinct values.

If the source archive is already the resolved destination archive, make no physical
move, month cleanup, freshness edit, or follow-up move. Repair only a stale/missing
reference parent or embed and report `repaired`; otherwise report `unchanged`. Validate
the pair before treating this as a no-op.

Keep the JSON envelope at schema 1 and the existing outcomes. Report archived ownership
explicitly (for example `archived_task`), `from`/`to` as live parent views, and
`task.from`/`task.to` as actual archive locations in the existing task-location
convention. Update line-location lookup and verification so they never look for an
archived task in the live destination. Include all changed archives, metadata notes,
reference notes, and repaired bystanders in reporting. Build move-back argv from the
original bound parent route using the existing undo helper. Human output should clearly
show the archive-to-archive move.

For archived owners, standalone annotation follow-ups remain listed as stayed, including
with `-F`: closed/archived/elsewhere follow-ups are already excluded, and an invalid
open archived task must not be carried into another archive. Children that are part of
the selected closed task block travel with that block. Do not run active Pomodoro-home
relocation for closed archive moves; normal vault-wide link repair still updates
historical links. Preserve existing relocation behavior for live members of a mixed
batch. Canonical freshness stamping must continue leaving closed roots and their
freshness fields unchanged.

### 3. Support archive creation in the guarded transaction

Extend the facade's capture/write-plan seam narrowly for new archive outputs. Capture
optional destinations before relying on their absence; if a destination appears between
the Markdown scan and this capture, restart planning with the existing stale-snapshot
retry instead of planning over different bytes. Retain the original absence input for
shared new destinations across a batch. Include the additional input in
`WritePlan.inputs` and keep `scan_paths` as the original membership used by the apply
guard.

Allow a planned archive create from a missing preimage. Keep replacement guards for
every existing file, all-or-nothing planning, destination-first/source-last ordering,
recovery records, one scoped commit, and current dry-run/offline/sync semantics. Do not
let general note settlement regroup month sections or rewrite unrelated archived
history. Check exact archive bytes in tests and narrow the settlement inputs if its
generic passes would violate preservation.

### 4. Regression coverage and docs

Use isolated temporary vaults only. Add focused planner/helper tests plus CLI coverage
in `tests/cli/ref_library/reparent.rs` (split archive tests into a sibling module if
that improves readability):

1. A done reference moves into an existing archive's matching month; an absent month is
   ordered correctly; a missing archive is created with reciprocal metadata. Verify both
   completed and cancelled roots and the Undated fallback.
2. Source cleanup removes an emptied month, retains a nonempty month, and does not
   interpret fenced headings as structure. Preserve unrelated archive bytes, CRLF
   conventions, closed fields, nested requirements, notes, and logs.
3. Inbound wiki/Markdown/embedded links and dependency tokens to the root and
   descendants move correctly; links to anchors left behind still resolve; code examples
   remain unchanged. Preserve all block IDs.
4. After an offline live run, exactly one commit contains the complete change,
   `bob ref list` reports the destination residence without parent mismatch, and the
   managed embed names the archive. A second run makes no writes or commit. Execute the
   returned move-back argv and verify residence, links, close-month placement, and
   closed status are restored.
5. Same-parent stale/missing projection repairs without moving the block. Conflicting
   embeds, orphan/contradictory/duplicate archive pairs, collisions, and invalid open
   archived task/subtask cases refuse before any write. Include a valid noncanonical
   reciprocal destination pair.
6. Mixed live/archive batches and two archived references sharing a source or newly
   created destination preserve all staged edits and commit once. A later conflicting
   member cancels the entire plan. Keep duplicate-locator ordering coverage. `-F` leaves
   standalone archived/elsewhere follow-ups in place.
7. Test a planned missing destination appearing before apply and an existing input
   changing before apply through the existing guarded-write test seam: neither
   overwrites the concurrent bytes. Dry-run creates no archive, metadata, lock, recovery
   state, or Git commit.

Read `docs.md` and `cli_rules.md` via `/sase_memory_read` before documentation edits.
Update `docs/ref.md`'s ownership table, safety errors, closed freshness wording, and
examples; replace its temporary archived-task refusal text. Add a short
archive-to-archive reparent contract to `docs/task-archive.md`, including close-month
filing, binding conflicts, and the distinction from restore. Update generated CLI docs
only via the normal generator when it changes them.

## Validation and completion

Run the focused reparent integration tests and affected archive/transplant/ residence
unit tests, then `just docs-gen`, `just docs-check`, formatting fixes, and `just check`.
Use `/sase_monitor` for a long verification handoff rather than ending a turn with an
unmanaged subprocess. Do not broaden tests repeatedly after passing unless a new edit or
failure warrants it.

If a check fails identically on the clean base, record a `PROPOSED FOLLOW-UP:` note on
`bob-cli-vg.4` with reproduction evidence and any existing tracking bead, then complete
this phase per the launch instructions. Record other discovered out-of-scope work the
same way; create no task beads.

Before closure, run `sase bead epic-symbols bob-cli-vg.4` again and resolve or re-key
any outstanding entries to a still-open appropriate bead. Once the whole scope is
implemented and verified, close only the assigned phase with
`sase bead close bob-cli-vg.4 --note "<implementation and verification evidence>"`. Do
not close `bob-cli-vg` or any ancestor plan bead. End through `/sase_final`.
