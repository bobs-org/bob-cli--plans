---
tier: epic
title: Complete capture moving-close composition and previews
goal: Capture moves eligible dependents before cancel or complete, reports their consequences,
  offers note-local completion estimates, and passes all six accepted invariants so
  bob-cli-sd.5 can close.
phases:
- id: compose
  title: Compose dependent moves before capture closes
  size: medium
  depends_on: []
  description: 'compose: wire the existing label-policy planner into guarded capture
    staging before cancel and complete recovery, retain per-source reports, publish
    the additive dependents result, preserve safe write ordering, and test the core
    gestures.'
- id: present
  title: Render moved dependents and final task blocks
  size: medium
  depends_on:
  - compose
  description: 'present: complete human result rows, warning deduplication, final-position
    reporting, moved_dependent task blocks, and exact copy-vector coverage for both
    effects.'
- id: estimate
  title: Add note-local moving-close completion estimates
  size: small
  depends_on: []
  description: 'estimate: add optional dependents_estimate and the bob-authored consequence
    suffix to cancel and complete completion verdicts using only the source BLOCKS
    line.'
- id: acceptance
  title: Prove capture moving-close invariants and update its docs
  size: medium
  depends_on:
  - compose
  - present
  - estimate
  description: 'acceptance: add end-to-end coverage for vault cases A-E, staged chains
    and fan-out, all six invariants, legacy parity, and guarded failure behavior;
    update only capture implementation documentation and provide evidence to the land
    agent.'
proposed_by: bbugyi200.athena.bob-cli-sd.5
proposed_with: codex/gpt-6-astra
parent_bead: bob-cli-sd.5
create_time: 2026-12-01 07:08:48
status: done
bead_id: bob-cli-sd.5.1
---

- **PROMPT:** [prompts/202612/capture_moving_closes.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/capture_moving_closes.md)
- **PARENT:** [202611/closing_labels_move_dependents.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/closing_labels_move_dependents.md)
- **BEAD:** [bob-cli-sd.5.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-sd/bob-cli-sd.5.1.md)

# Complete capture support for closing labels that move dependents

This is a child epic for **bob-cli-sd.5**, the capture phase of
`plan:202611/closing_labels_move_dependents.md`. A configured moving cancel or complete
label must move an open source's eligible dependents onto its target before closing the
source. Capture must return the named consequences, and completion must offer an
inexpensive estimate. The implementation remains one guarded capture batch using the
existing shared Rust move planner.

## Scope, evidence, and ownership

The assigned phase was `in_progress`, with no earlier implementation notes, when read on
2026-12-01. Its dependencies are closed. Inspection found these landed building blocks:

- `aad4cf3b`: long-form close-label config and `moves_dependents` surfaces.
- `72661824`, `a831177c`, `7c1e3a18`, `713503d3`: extracted merge planner, label-policy
  implementation, complete rule vectors, and report/mirror fixes.
- `src/native/dependent_moves/` implements `MovePolicy::LABEL` and `MERGE`, target
  eligibility, per-dependent stays, minting, fan-out, BLOCKS repairs, plain-link
  absorption, and frozen MOVED records. Reuse it.
- `src/native/capture/relations_close.rs::plan_relation_close_effects` currently calls
  cancel and complete directly after opposite-effect preflight. It has no label-policy
  planner call.
- `RelationCancelJson` and `RelationCompleteJson` have no `dependents` field; completion
  verdicts have no `dependents_estimate`.
- `CaptureBatchPlanner` already guards scanned membership and read preimages, stages
  overlays, and orders writes. `capture/commit.rs` validates twice before installation,
  checks each target, and rolls back failures.

This is an epic because guarded graph composition, output/tracking, the separate
completion path, and end-to-end acceptance each form a bounded implementation task.
`compose` and `estimate` have disjoint initial ownership; `present` follows `compose`;
`acceptance` integrates all three. Every phase is direct coding work. Do not expand this
into the sibling `relate`, Mac, plugin, or enablement phases.

Read the approved parent design and its accepted research through audited reads:

```bash
sase artifact read plan:202611/closing_labels_move_dependents.md "Need the accepted moving-close contract"
sase artifact read research:202611/closing_label_dependent_handoff/closing_label_dependent_handoff.md "Need accepted edge cases and vault cases A-E"
```

The report is present after preparing the registered research sidecar with
`sase repo open bob-cli--research`; if an artifact read resolves missing, use that skill
to refresh access and retry the audited read. Do not read sidecar files directly. The
parent plan wins over older research wording. Local contracts are
`docs/task-relations.md` §§17–18 and §23 MD1–MD8, and the MOVED section of
`docs/task-dependencies.md`. Shared expectations live in
`tests/fixtures/dependent_moves/vectors.json` and its README.

The parent reviewer decisions are final: `duplicate_of = yes`,
`memory_decision_record = no`, and `memory_glossary_task_relation = yes`. This child
epic edits **no memory**. The glossary decision remains with its owning parent phase; do
not add a decision record or re-ask accepted choices. Do not edit installed vault data,
host configuration, versions, or CHANGELOG.

Governing decisions:

- `decisions:task-deps-are-depends-on-links`: Depends-On is authoritative; BLOCKS is a
  projection, except for the explicitly approximate completion cue.
- `decisions:unblocked-tasks-are-offered`: moved dependents stay blocked and are never
  successor offers; never auto-link the replacement target.
- `decisions:unblocked-tasks-resurface-as-ticklers`: ordinary recovery still applies to
  stays; moved rows never receive a transient `[unblocked::]` stamp.
- `decisions:projects-block-from-prj-line`: move a project task's authored edge once,
  preserving inherited blocking without manufacturing resident edges.
- `decisions:capture-link-drops-blocking-deps`: dependency rewrites share capture's
  staged preimage-checked transaction.
- `decisions:task-lanes-are-sticky` and
  `decisions:consumption-keeps-notes-and-recorded-time`: retain existing close, lane,
  ledger-note, and recorded-time behavior.
- `decisions:relation-label-hide-is-suggestions-only`: typed hidden labels still execute
  their configured effects.
- `decisions:mac-capture-is-a-thin-client`: bob owns all consequence strings; consumers
  can render the additive payload without recomputing fates.
- `decisions:bob-cli-releases-ride-a-daily-train`: additive JSON only; no version or
  changelog edits, independent release, or breaking-change marker.

## Shared implementation contract

S means the closing source, T a relation target, and D an open task depending on S. Only
Added/Relabeled configured cancel or complete edges with `dependents: move` trigger
movement. Already-closed sources and Unchanged re-adds never move anything. Preserve all
existing source refusals, including new sources, recurring sources, item-action
conflicts, and opposite effects across the draft. An unsafe dependent is a stayed
result, never a new semantic refusal. A real I/O or stale-preimage error still refuses
without accepting a partial operation.

Use source identity, preserving first-authored source order and target order within each
source. Evaluate each source's moving targets together so fan-out does not lose the
original dependent set. Only include that source's targets; do not accidentally
construct a sources-by-targets Cartesian product. Process later groups/items against
earlier staged results. Retain enough source attribution for one `dependents` payload
per existing close row, even when several sources share a dependent or a target. Do not
coalesce close rows.

The move engine alone classifies targets and dependents. Pass note settings, the staged
note index, and the **vault-relative** previous-daily path; the capture context
currently returns an absolute previous-daily path. Do not reimplement graph
reachability, project exclusion, minting, or MOVED formatting.

The source's prerequisites, logs, dates, payload, and normal close outcome remain those
of a free close. Moves change only the existing engine's permitted dependency, mirror,
ID, and MOVED surfaces. Keep merge's Refuse/Refuse/no-record policy and its bytes,
output, and copy unchanged.

## Phase compose

Primary files: `capture/relations_close.rs`, a focused new
`capture/relations_dependents.rs` if useful, `capture/dependencies.rs`,
`capture/relations_cancel.rs`, `capture/relations_complete.rs`,
`capture/relations_merge.rs`, `capture/batch.rs`, and `capture/output.rs`.

1. Add a small orchestrator between opposite-effect preflight and either close writer.
   Expose the existing config policy through `DependencyContext` if needed. Use
   `collect_closing_edges` and `group_closing_edges`; combine the cancel and complete
   selections in authored update order before grouping. Preserve the existing
   preflight/refusal behavior, including no mutation of the vault if a later source
   refuses.
2. Load the guarded staged snapshot with `relations_merge::load_staged_snapshot`.
   Include newly created targets and earlier items' overlays, retain guards for every
   scanned note and vault membership, and call `plan_dependent_moves` with
   `MovePolicy::LABEL` for each source group. Stage only changed postimages through
   `stage_snapshot_postimage`. Continue close planning against those overlays; recovery
   must naturally see the replacement edges.
3. Keep T-before-D-before-S installation order for distinct participating files using
   the existing batch ordering machinery. Coalesce identical paths into their single
   file replacement, avoid per-group total-order constraints on unrelated notes, and
   test same-note and multi-item chains explicitly. Preserve read guards and rollback.
   Do not bypass ordering failures by silently freeing a dependent, dropping a move, or
   treating a file-order collision as a dependency-cycle stay. Keep this implementation
   within the existing staged writer; any necessary ordering adjustment must preserve
   merge and transfer tests.
4. Define the final additive `RelationDependentsJson` shape in `output.rs`, with an
   optional, omitted-when-absent `dependents` field on both close rows. Populate it from
   the source group's engine result. Implement bob-authored strings in one focused
   formatter reusable by both effects. Include the payload for an applicable moving
   close even when no dependent moved; omit it on ordinary free closes and preserve
   already-closed serialization rules.
5. Preserve the MD7 fields exactly: `target_verdict`, `moved[]`, `stayed[]`,
   `moved_lines[]`, `message`. Moved rows carry `path`, one-based `line`, `block_id`,
   `text`, `target: {path, block_id, text}`, optional true-only `minted_block_id`, and
   `message`. Stayed rows carry `path`, `line`, `block_id`, `text`, `reason`, and
   `message`. Reuse the engine's aggregate verdict and reason codes; do not invent
   public fields or versions. Retain exact MOVED strings from the planner, rather than
   reconstructing them from final graph state.
6. Append the MD6 summary clause to the existing cancel/complete sentence. For multiple
   accepting targets, attribute clauses and counts to each target's moved rows in
   authored order; never attribute every move to the first target. Use
   `would move`/`would wait` for dry runs. Preserve existing free-close copy
   byte-for-byte. Malformed/read-only warnings use `relation_dependent_not_moved` and
   retain the untouched verdict.
7. Remove the label-policy dead-code allowances in `dependent_moves/types.rs` as the
   fields/methods gain production consumers. Do not remove allowances for
   still-unconsumed surfaces merely to replace them with blanket lint exemptions; the
   presentation phase finishes this cleanup. No `--epic-symbol` entries existed for
   bob-cli-sd.5 at planning.

Verify a moving cancel and complete, `~~` creating T, a fan-out, two sources sharing
D/T, mixed free/moving labels on S, an already-closed S, an Unchanged re-add, relabel
into moving, and unchanged opposite-effect refusals. Test that D stays blocked, receives
no unblocked stamp, and is absent from recovery and offers. Run existing close,
dependent-move, and representative merge tests.

## Phase present

Primary files: `capture/output.rs`, `capture/task_blocks.rs`,
`capture/relations_close.rs`, and focused report/CLI tests. Coordinate with the compose
result type rather than introducing a second engine result.

1. Render each bob-authored moved/stayed result once beneath its owning cancel/complete
   row. Use MD6 exact copy and correct singular/plural forms. For warnings already
   rendered as a stayed row, suppress their duplicate human warning line while retaining
   structured JSON warnings. Preserve all unrelated warnings and existing complete
   detail/requirement rows.
2. Add `TaskBlockRole::MovedDependent` serialized as `moved_dependent`. Build
   deduplicated `TaskBlockRef`s from final staged identities for both cancel and
   complete. Never reuse `Moved`, which denotes task transfer. Preserve before-images so
   previews show the rewritten Depends-On line and any minted ID. Carry refs through
   ordinary and multi-note item paths.
3. Refresh report line positions after the composed close inserts logs or removes rows,
   and retain correct block tracking across later capture items. Use stable IDs where
   present and existing line-origin mechanisms for untouched idless stays; do not select
   ambiguous rows by title alone.
4. Cover every applicable `copy` vector with production formatter assertions, including
   target-unavailable caveats, all stay reasons, warnings, zero movers, fan-out, and
   dry-run forms. Assert absence of `freed`/`unblocked` descriptions for moved rows and
   absence of duplicate rendered details.
5. Finish removal of phase-owned temporary allowances once their consumers exist. Keep
   fields absent on free closes and legacy task-block output unchanged unless the draft
   actually moves dependents.

## Phase estimate

Primary files: `capture_complete/cancel.rs`, `capture_complete/complete.rs`,
`capture_complete/model.rs`, and `capture_complete/tests/relations.rs`.

1. Add optional `dependents_estimate` to both closing-label verdicts, omitted when the
   relevant typed normalized label is not moving. Do not infer the policy merely because
   some configured label moves. Preserve `moves_dependents` on candidate rows already
   implemented by bob-cli-sd.2.
2. Reuse source resolution and the source note bytes already loaded. Read only S's own
   accepted BLOCKS child line, deduplicate its linked identities, and subtract T when T
   is listed. Do not scan the vault or load each dependent to refine the estimate. Do
   not invoke the authoritative move planner here.
3. Return the numeric estimate, including zero, only in the applicable moving cue.
   Append `· ⛓ moves {k} dependent(s) to “{T}”` only for an actionable close with
   k >= 1. Already-closed/recurring/new-source verdicts keep their link-only or refusal
   messages without falsely promising a move.
4. Cover `~`, `~~`, new-target text, same-note and qualified links, T appearing in
   BLOCKS, missing/malformed BLOCKS, zero/one/multiple estimates, nonmoving and hidden
   typed labels, and inverse-label hints. Prove no vault scan with the existing
   completion test instrumentation or a focused read-count test. Both cancellation and
   completion must use the same count logic.

## Phase acceptance

Add a dedicated CLI fixture module under `tests/cli/capture/` and register it beside
`relations_cancel` and `relations_complete`. Reuse their deterministic `BOB_NOW`,
scratch vault, and dry-run/real-run harness patterns. Shared rule vectors describe the
**pre-close** planner graph; layer real closing behavior on top instead of asserting
those pre-close bytes as final source bytes.

Exercise the research cases as scratch vaults: A Roost (`verified by`), B WhisperFlow
(`superseded by`), C intro cycle (stay and normal recovery), D Real ID (`duplicate of`,
enabled), and E Video (two dependents held until verification). Add explicit staged
S1→S2→S3 chains, fan-out and source deduplication, closed/archived/Event
Task/previous-daily targets, all stay reasons, idless movers, project
dependents/residents, source `^prj`, and the documented tree-close limit. Assert
unchanged S prerequisites and no new resident edges. Reuse engine tests for the complete
graph matrix; CLI tests must prove capture composition rather than duplicate every
engine unit case.

Prove all six parent invariants with integration evidence:

1. Start from reconciled fixtures. A moving close followed by
   `bob task reconcile --dry-run` reports zero changes.
2. Moved D remains Blocked with no transient `[unblocked::]`, freshness/lane change, or
   successor offer. Include an instrumented intermediate staged assertion if final bytes
   alone would hide a close-then-reblock bug.
3. Dry-run writes no vault files and equals the committed plan/output apart from
   documented dry-run/commit metadata and required would-forms. An Unchanged re-run
   changes no bytes and appends no MOVED line. Do not mask entire payloads to make
   comparisons pass.
4. Frozen BLOCKS plus MOVED records account for exactly S's pre-close open dependents,
   respecting fan-out and the documented untouched exceptions. Reuse the engine's
   passing invariant tests and add composed-close evidence.
5. Delete all MOVED records from a copy of the completed fixture; blocking, fields,
   promotion, and offer results remain identical, and reconcile is still a no-op. MOVED
   must remain history only.
6. Compare S's own task-line bytes against an equivalent free-close fixture with the
   same label spelling, time, and ordinary source-ID preconditions. Moving does not
   alter source outcome, schedule, priority, or freshness.

Also prove source-last installation for separate notes, same-note coalescing, read-only
scanned-note edits and added/deleted note membership causing a stale plan refusal, and
injected rename failure rolling back all writes. Include line shifts caused by Cancel
Logs and later items. Keep existing merge byte-identity and transfer-order tests green.
Fix integration failures within this scope; do not defer unmet acceptance requirements
to the parent.

After reading `docs.md`, update capture examples and capture-specific status claims in
`docs/capture.md` and, if needed, the exact JSON reference/MD7. Mark only completed Rust
capture/completion portions implemented; sibling commands and clients may still be
contract-only. No broad documentation or memory rewrite, and no new command/option in
this child epic.

## Verification and landing

Run focused tests while implementing: the relevant capture close modules, completion
relations tests, `dependent_moves` vectors, and existing `task_merge` regression tests.
Discover exact Cargo test filters from the checkout instead of inventing a test target.
Use `cargo fmt --all`, then `just check` for the integrated Rust gate. Run
`just docs-check` after docs changes. Use `/sase_monitor` for long gates and wait for
the staging command to exit before finalizing; do not abandon a live tool session.

Each worker records implementation and verification evidence on its own child phase,
runs `sase bead epic-symbols <its-id>`, resolves or re-keys any remaining allowances to
a still-open owner, and closes only its assigned child phase. Record unrelated findings
as `PROPOSED FOLLOW-UP:` notes, never new task beads. A gate failure reproduced
identically on the clean base is documented with commands and matching evidence; it does
not keep a completed phase open.

The **child epic's land agent** integrates all child phases, verifies the full scope
above, and is the designated agent to finish **bob-cli-sd.5**. Before closing it, read
its current notes and run:

```bash
sase bead epic-symbols bob-cli-sd.5
sase bead close bob-cli-sd.5 --note "Verified capture moving-close composition, output, completion estimates, all six invariants, and recorded gate results"
```

Replace the note with concrete passing checks and any evidenced clean-base failures. Do
not close **bob-cli-sd**, any of its other phases, or an ancestor plan bead. Child phase
workers supply evidence and do not close bob-cli-sd.5. Leave bob-cli-sd.5 in progress
while this proposal is reviewed and implemented; never manually reopen it or change its
assigned status.
