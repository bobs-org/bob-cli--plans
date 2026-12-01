---
tier: epic
title: Shared dependent-move planner
goal: Complete bob-cli-sd.4 with a pure shared dependency-move engine, byte-identical
  merge behavior, moving-label policies, and passing rule vectors.
phases:
- id: extract
  title: Extract the dependency move core without changing merge
  size: medium
  depends_on: []
  description: 'extract: extract shared dependency discovery, graph checks, rewrites,
    mirrors, id stamping, and plain-link absorption from task_merge; preserve merge
    output and refusal behavior with a byte-exact regression fixture.'
- id: policy
  title: Implement moving-label planning and frozen MOVED records
  size: medium
  depends_on:
  - extract
  description: 'policy: implement ordered label moves with target eligibility, stay
    reasons, id minting, project-aware cycle checks, fan-out, per-source attribution,
    and MOVED records over staged snapshots.'
- id: conformance
  title: Complete rule vectors and prove planner invariants
  size: medium
  depends_on:
  - policy
  description: 'conformance: run every dependent-move rule vector, repair fixture
    placeholders to use real domain shapes, add adversarial batch and preservation
    coverage, and prove the BLOCKS plus MOVED accounting invariant.'
proposed_by: bbugyi200.athena.bob-cli-sd.4
proposed_with: codex/gpt-6-astra
parent_bead: bob-cli-sd.4
create_time: 2026-11-30 14:09:24
status: done
bead_id: bob-cli-sd.4.1
---

- **PROMPT:** [prompts/202611/shared_dependent_move_planner.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202611/shared_dependent_move_planner.md)
- **PARENT:** [202611/closing_labels_move_dependents.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/closing_labels_move_dependents.md)
- **BEAD:** [bob-cli-sd.4.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-sd/bob-cli-sd.4.1.md)

# Shared dependent-move planner for bob-cli-sd.4

## Outcome and ownership

Complete the `planner` phase of `plan:202611/closing_labels_move_dependents.md`,
assigned as `bob-cli-sd.4`. This is a child epic of that phase. It supplies one pure
Rust dependency-move engine for merge and the next capture phase. The child epic's land
agent owns final integration evidence and closure of `bob-cli-sd.4`; individual child
phase workers close only their own assigned phases. Nobody working this plan may close
`bob-cli-sd`.

The implementation is split because the existing merge retirement module combines
dependency rewriting, provenance, cancellation, and reporting in 2,184 lines. First
isolate that code under a byte-preservation gate, then implement the new failure
policies, then exercise the complete cross-note and project matrix. Each phase is
bounded direct implementation work, and dependencies are serial because they share the
same Rust module.

The parent decisions are final: `duplicate_of = yes`, `memory_decision_record = no`, and
`memory_glossary_task_relation = yes`. This child epic needs no memory edits. The parent
enable phase owns its authorized glossary work. Do not add a decision record or ask
these choices again.

Capture composition, command/JSON presentation, `bob task relate`, plugins, Mac Capture,
and live configuration enablement belong to the parent epic's other phases. This plan
changes the shared planner and merge's internal consumer only. It never calls
`plan_task_merge` to implement a label close.

## Required context and governing rules

Read the parent plan and accepted research through audited artifact reads:

```sh
sase artifact read plan:202611/closing_labels_move_dependents.md "Need the parent planner contract"
sase artifact read research:202611/closing_label_dependent_handoff/closing_label_dependent_handoff.md "Need the accepted dependent-move design"
```

The parent plan's more specific rules supersede the research. Local contracts are
`docs/task-relations.md` §23 MD1–MD8, `docs/task-dependencies.md` §14.17, and
`docs/task-merge.md` MG5–MG9, MG13, MG16–MG17, and MG21. Read the rules, not only their
vector titles.

Governing decisions:

- `decisions:task-deps-are-depends-on-links`: authored Depends-On links alone identify
  incoming edges; BLOCKS is output, never discovery input.
- `decisions:projects-block-from-prj-line` and
  `decisions:subprojects-inherit-project-blocking`: use recognized projects and the
  existing project tree for inherited edges and internal-target exclusions; never
  synthesize resident Depends-On links.
- `decisions:unblocked-tasks-are-offered`: moving a dependency never links a task or
  creates a successor offer.
- `decisions:unblocked-tasks-resurface-as-ticklers`: the planner does not run recovery
  or change freshness; the caller closes after moves, so only dependents left behind
  participate in ordinary recovery.
- `decisions:capture-link-drops-blocking-deps`: staged dependency writes compose with
  the caller's all-or-nothing gesture; no filesystem access belongs in the shared
  planner.
- `decisions:bob-cli-releases-ride-a-daily-train`: leave package versions and
  `CHANGELOG.md` to the release train. There is no CLI contract break.

## Verified starting point

At inspection, HEAD was `a5493a3a` and the worktree was clean. `bob-cli-sd.4` was in
progress with no earlier-work notes. No `src/native/dependent_moves/` implementation or
history was present. The prerequisites have landed:

- `aeb79b84` supplies the contract and shared vectors.
- `aad4cf3b` supplies config policy and label flags.
- `a5493a3a` supplies MOVED parsing, formatting, slots, and registry changes.

Recheck current code and the bead notes before implementing; preserve any work that
lands in the meantime. `sase bead epic-symbols bob-cli-sd.4` reported no entries during
planning.

Useful seams in the current tree:

- `task_merge/retirement.rs`: `OpenDependent`, `resolve_dependency_identity`,
  `find_open_dependents`, `reaches`, `validate_repoint_cycles`, `repoint_dependents`,
  BLOCKS add/remove, `stamp_target_dependency_id`, and `absorb_plain_links_between`.
  `apply_retirement` currently scans a snapshot layered with payload postimages,
  validates the complete merge graph, rewrites, then processes each source's provenance,
  plain-link absorption, and cancellation.
- `task_status_hooks::merge_dependency_edges`: pure graph builder with explicit and
  inherited project/resident edges. It must remain the graph authority, including after
  accepted project-edge changes.
- `project_dependencies::{ProjectContext, ProjectTree}`: recognition and
  internal/descendant exclusions. A bare `^prj` without project frontmatter is not a
  recognized project.
- `event_task::event_task_at`: canonical daily path, `## Events`, and a leading
  `**HHMM-HHMM**` span; arbitrary start/end fields are insufficient.
- `capture_block_ids::{mint_block_id, collect_used}` and the BLOCKS writer's
  `title_for_mint`/reservation approach: deterministic missing-ID handling that accounts
  for every anchor already in the destination note.
- `task_dependencies::moved::{format_moved_line, moved_insert_slot}`: reuse these
  instead of inventing a second MOVED writer or slot rule.
- `task_relations::ties::drop_plain_link_entries`: preserves untouched relation bytes
  while absorbing only plain entries.

## Shared interface and invariants

Use `src/native/dependent_moves/` with a small public crate-level facade, separate
types/planning/writing helpers as useful, and tests. Register it in `src/native/mod.rs`.
The shared module must not depend on merge's payload, cancellation, command, or report
types.

Supply an ordered request of source identities with ordered target identities, a staged
note map, and a neutral context containing task settings, the note index, and
caller-supplied previous-daily/read-only facts. No configuration, clock, vault scan, or
disk write occurs here. Paths use the snapshot's vault-relative identity convention
consistently. The next capture phase can obtain previous-daily information through its
existing dependency context; do not equate previous daily with yesterday.

The policy contract is `on_cycle: Refuse | Stay`, `missing_id: Refuse | Mint`, and
`record: bool`. Merge uses `Refuse/Refuse/false`; labels use `Stay/Mint/true`. Policy
selection must also preserve merge's existing eligibility and unresolved-link handling:
new conservative label rules must not accidentally change merge behavior.

Results need per-source/per-target eligibility, moved and stayed rows, stable reason
codes, minted-ID information, exact MOVED lines, warnings, and absorbed plain-link
reports. Expose enough source/target/dependent path information for the caller to order
writes T, dependents, S last. Preserve a deduplicated aggregate `(D,T)` view while
retaining each source's original membership for its own MOVED record. Final row line
numbers should refer to the final staged text; internal pre-edit offsets must not become
stale public descriptors.

Keep explicit gesture admission in the caller: it filters nonmoving and `Unchanged`
relation writes. The planner also skips closed sources. An `Unchanged` vector must
exercise that documented admission boundary rather than using existing MOVED lines to
infer whether an effect fired.

## Phase extract

1. Add a representative byte-exact merge regression fixture before moving code. Pin
   complete postimages and stable public records, errors, warnings, and write ordering.
   Include multiple sources sharing D, cross-note links, source prerequisites, a plain
   LINKS tie, and labelled relations. Use deterministic settings and timestamps. Capture
   expected values from the unchanged implementation, then keep them fixed across the
   extraction.
2. Move the dependency discovery, graph checks, edge rewrite, BLOCKS, target ID, and
   plain-link helpers into the neutral module. Retain source classification, payload
   copying, provenance, cancellation, prerequisite/orphan reporting, and offers in
   `task_merge`.
3. Route merge through the shared planning core with its refusing policies. Preserve its
   complete-batch cycle validation and exact error codes and messages, including
   `merge_dependency_cycle`, `merge_dependent_missing_id`, and
   `merge_dependency_uncertain`. Section destinations still refuse open dependents
   exactly as today.
4. Preserve source attribution from the original merge snapshot and the timing of MG21
   absorption after source provenance. If necessary, expose the shared absorption
   operation separately so the merge adapter can invoke it at its existing point. Do not
   reorder this merely to simplify the label path. Shared machinery is required;
   duplicated re-pointers are not an acceptable extraction.
5. Preserve merge's unresolved-link and `[dependsOn::]` breadcrumb policy,
   target-is-dependent exception, sorting, CRLF/final-newline behavior, mirror
   semantics, and unchanged retry handling. Merge writes no MOVED.

Validation: all existing `native::task_merge` tests, including MG5, MG7, MG9, MG21,
idless refusals, inherited cycles, unresolved breadcrumbs, and unchanged retry; the new
byte-exact fixture; formatting and lint. Existing tests may change imports only, not
expected behavior.

## Phase policy

Implement the label-policy path over the extracted machinery, with focused tests
alongside each nontrivial behavior. The input map includes earlier items' staged
results, so repeated invocations can carry S1 → S2 → S3.

1. Freeze source-to-dependent membership at the start of this invocation, before any S
   link is removed. Discover only open authored dependents, not implied project
   residents or BLOCKS entries. Preserve enough identity for idless tasks across
   inserted/deleted lines; never keep using a stale task offset after mutating its note.
2. Classify each target once: `accepts`, `closed`, `archived`, `event_task`, or
   `read_only`. Use established domain predicates. An unavailable target yields
   `target_unavailable` stays, no moves, and no target writes. A dependent cannot turn a
   permitted close into a refusal.
3. Classify candidates with exact MD3 reason codes: `is_target`, `cycle`,
   `project_internal`, `target_unavailable`, `malformed_line`, and `read_only`.
   Malformed or uncertain direct Depends-On children must still be discoverable for
   warnings when a source link can be identified conservatively; scan only within the
   recognized child, never arbitrary prose, fences, MOVED, or BLOCKS. This diagnostic
   scan does not create a graph edge or authorize a rewrite. Duplicate identities,
   ambiguous/unresolved links, or mismatched spans are conservatively untouched under
   the label policy. Closed D is omitted.
4. For each ordered `(D,T)` proposal, evaluate the graph after the proposed source
   replacement plus all earlier accepted proposals. Reject only this proposal as `cycle`
   when T can reach D. A moving `^prj` can change inherited edges; refresh those through
   the existing graph builder, rather than adding only the new explicit edge to a stale
   inherited graph. Keep merge's all-proposals refusal algorithm intact.
5. Use the recognized project tree for MD3's two internal-edge directions. Reject a
   resident waiting on its own project task and a project task waiting on its own
   residents/descendants as the existing model requires. Reuse or narrowly expose the
   predicate used by reconcile/BLOCKS instead of creating an alternative
   project-recognition rule.
6. Reserve and mint D's missing block ID only when a move is accepted, using
   `mint_block_id` with the existing writer's cleaned title and a per-note used-ID set
   including earlier mints. Preserve any existing derived `[id::]`. Do not mint or
   otherwise write untouched candidates.
7. Replace each source edge with its accepted target set in authored order; deduplicate
   resolved identities and preserve unrelated prerequisites. A source with no accepted
   replacement retains its edge until the ordinary close. D already waiting on T still
   counts as moved when its S edge is removed. Fan-out must not lose the second target
   because the first rewrite removed S; shared dependents of several sources reach one T
   edge while remaining attributable to every contributing S.
8. Rebuild `[dependsOn::]`, remove moved D from S's BLOCKS (drop when empty), add D to
   each accepting T's BLOCKS, and stamp T's missing `[id::]`. Absorb plain LINKS entries
   in both directions using the shared helper; keep labelled relations and protected
   history intact. Maintain relevant inverse relation mirrors so the future capture
   composition need not repair an inconsistent intermediate plan.
9. Write one MOVED line per source/accepting target, in authored target order, with
   exactly the moved dependents in BK21 order. Canonicalize links from S's note; use
   `format_moved_line` and `moved_insert_slot`. Preserve existing frozen records and
   their bytes; later events append. Do not touch S's status, prerequisites, notes,
   logs, or other task fields.

The write scope is dependency children/fields, minted block IDs, the affected BLOCKS
mirrors, MOVED records, and plain-link absorption plus its generated mirrors. Never edit
status, lane tags, schedule, priority, freshness, or Pomodoro links. No close/recovery
routine is called here.

Run focused shared-planner tests plus the unchanged merge suite. Remove obsolete
temporary dead-code allowances in the existing MOVED writer as its functions become
production-used. For label-only entry points awaiting `bob-cli-sd.5`, use only narrow,
documented temporary allowances consistent with the repository, and list their cleanup
on `bob-cli-sd.4` for that phase. Any `--epic-symbol` must name a bead that remains open
while it is needed.

## Phase conformance

Build a rule-vector harness under `dependent_moves/tests` using
`tests/fixtures/dependent_moves/vectors.json`. Run every `rule` entry, currently
MD-R1–MD-R18 and MD-R-A–MD-R-E, through the real shared planner. Assert fates and
reasons, warnings, target verdicts, MOVED bytes, Depends-On/BLOCKS postimages, derived
fields, and untouched task fields. The vector postimage is before close: S must still be
open.

Complete the deliberately unfinished fixtures without weakening their intended contract:

- MD-R8: use a real canonical daily `## Events` task with a leading time span instead of
  start/end fields. Assert the existing event predicate recognizes it; do not broaden
  the production predicate for the fixture.
- MD-R11: pin the actual deterministic minted ID, its collision behavior, and complete
  Depends-On/BLOCKS/MOVED postimages. The empty BLOCKS stub on S must disappear once it
  has no remaining dependents.
- MD-R14: assert one aggregate `(D,T)` move plus the separate MOVED line on both
  sources, not just the final deduplicated dependency.
- The project vectors currently omit project frontmatter. MD-R5 must use a recognized
  project. MD-R15's project-dependent example must place its replacement outside that
  project, since a recognized `^prj` waiting on its own resident would correctly stay
  `project_internal`. MD-R16 must distinguish external authored incoming dependents from
  local inherited residents using recognized project notes. Preserve the stated fates;
  document fixture repairs in the fixture README. Also retain ordinary
  unrecognized-`^prj` coverage so production recognition is not broadened.

Add focused cases for missing target `[id::]`, read-only T, mixed valid and invalid
fan-out, two proposals that jointly cycle, project inheritance after an earlier accepted
move, descendant internal edges, several idless rows with colliding titles, multiple
D/S/T rows in one note, duplicated block identities, ambiguous/unresolved prerequisites,
malformed lines, plain links in both directions beside labelled links,
CRLF/no-final-newline, and staged S1 → S2 → S3. Check unchanged admission with an open
source too, so it is not accidentally tested only through the closed-source guard.

Prove invariant 4 with accepted, current pre-close dependency membership: for every
source, remaining frozen BLOCKS membership union MOVED dependent membership equals its
open dependents at close; no closed or invented resident appears. Fan-out can list D in
several MOVED lines, so compare membership sets while separately checking each target's
records. Compose the existing pure close planners in tests to observe the frozen result
without adding production capture integration. Keep malformed/uncertain exceptions
explicit rather than inventing membership from BLOCKS.

Keep existing merge expectations unchanged and retain the new byte-identity fixture. Do
not edit the config/moved_line/copy vector sections to make rule tests pass. Other
repositories consume the fixture later through their own parent phases; do not modify or
deploy them here.

## Verification and land

Use the actual package/test filters from the checkout. The focused Rust commands are
`cargo test --lib native::task_merge` and `cargo test --lib native::dependent_moves`;
run relevant existing task-dependency and task-status-hooks regressions when shared
helpers change. The final gate is `just check` (formatting, lint, and the full workspace
test suite). Long gates use `/sase_monitor`; wait for its staging command to exit, then
use `/sase_final` as required. Do not leave a running shell test to be killed at turn
end.

Each phase records what passed, the finalized shared interface, and any temporary
allowances on its assigned bead. Workers do not create task beads. Record unrelated
discoveries as `PROPOSED FOLLOW-UP:` notes on the assigned phase. A failure reproduced
identically on the clean base is recorded with evidence and any existing tracking bead;
it does not leave a completed phase open.

The child epic's land agent verifies all three phases, rule vectors, merge byte
compatibility, and the final gate. It leaves capture composition to `bob-cli-sd.5` and
supplies that phase's implementation notes through the bead record. Before closing, run
`sase bead epic-symbols` for the child epic and `sase bead epic-symbols bob-cli-sd.4`;
remove resolved allowances or re-key genuinely pending ones to the still-open capture
phase/outer epic. Close the child epic through its normal land workflow, then close only
the assigned outer phase with:

```sh
sase bead close bob-cli-sd.4 --note "Shared planner extracted; merge compatibility, every rule vector, and planner accounting verified; checks recorded on the child epic."
```

Do not close `bob-cli-sd` or another ancestor. `bob-cli-sd.4` stays in progress during
this planning handoff; the host owns its status.
