---
tier: epic
title: Ship bob task relate through capture's shared relation planner
goal: Complete bob-cli-sd.6 with a transactional task relate command whose note bytes
  and relation JSON match equivalent capture gestures.
phases:
- id: bridge
  title: Expose capture relation batch planning and guarded write inputs
  size: medium
  depends_on: []
  description: 'bridge: add a narrow crate-internal adapter around capture''s existing
    whole-batch relation and pull-in planning. Return the existing serialized relation
    rows, ordered staged files, and original read guards; bridge them to the shared
    task writer without changing planned bytes. Prove capture parity and stale-input
    refusal with focused tests. Do not register the public command yet.'
- id: command
  title: Ship the transactional relate CLI, completion, and documentation
  size: medium
  depends_on:
  - bridge
  description: 'command: use the bridge in bob task relate with TaskCommandShell,
    bounded re-planning, guarded writes, one scoped commit, sync/offline modes, capture-compatible
    offers and errors, human and schema-v1 JSON output, alphabetical registration,
    completion, generated docs, and command-level parity and lifecycle tests.'
proposed_by: bbugyi200.athena.bob-cli-sd.6
proposed_with: codex/gpt-6-astra
parent_bead: bob-cli-sd.6
create_time: 2026-12-01 11:39:45
status: wip
bead_id: bob-cli-sd.6.1
---

- **PROMPT:** [prompts/202612/task_relate.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/task_relate.md)
- **PARENT:** [202611/closing_labels_move_dependents.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/closing_labels_move_dependents.md)
- **BEAD:** [bob-cli-sd.6.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-sd/bob-cli-sd.6.1.md)

# Ship bob task relate

This is the child implementation epic for **bob-cli-sd.6**, the `relate` phase of
`plan:202611/closing_labels_move_dependents.md`. The parent contract is
`docs/task-relations.md` §23 MD9. The accepted research is
`research:202611/closing_label_dependent_handoff/closing_label_dependent_handoff.md`.
Use audited `sase artifact read` for both artifacts when consulting them.

## Current state and size

Inspection at bob-cli commit `c0f1db2a` found no `TaskRelate` command, module, or
registration; MD9 still says “contract only.” The assigned phase has no previous-work
notes. Earlier phases already supplied configuration, MOVED grammar, the shared
dependent-move engine, and capture integration. Relevant landed commits include
`78c9265b` (composition), `733c2276` (output), and `125ba7fc` (invariants). Recheck the
current tree before implementing, and preserve work that has since landed.

Two medium phases separate two bounded responsibilities: exposing an existing planner
with proof of semantic parity, and adapting it to the established task-command
transaction lifecycle. The second depends on the first; no concurrent editing of
capture's internals is necessary. The child epic's land agent verifies the integrated
result and completes bob-cli-sd.6. Child phase workers close only their own assigned
beads. Nobody in this child epic closes bob-cli-sd or another ancestor plan bead.

## Governing constraints

The parent review is final: `duplicate_of = yes`, `memory_decision_record = no`, and
`memory_glossary_task_relation = yes`. This child epic changes no canonical memory; the
parent's enable phase owns its authorized glossary work. Do not add the rejected
decision record, change host configuration, deploy plugins, or modify the Mac app.

Read `cli_rules.md` and `docs.md` through `sase_memory_read` before their respective
changes. The governing records are:

- `decisions:task-deps-are-depends-on-links`: Depends-On owns edges; BLOCKS is derived.
- `decisions:unblocked-tasks-are-offered`: recovery is automatic, linking requires
  explicit picks; moved dependents do not become offers.
- `decisions:unblocked-tasks-resurface-as-ticklers`: stayed dependents keep existing
  recovery/stamping, while moving dependents never transiently unblock.
- `decisions:projects-block-from-prj-line` and
  `decisions:subprojects-inherit-project-blocking`: preserve project inheritance and
  project-internal-edge checks through the existing engine.
- `decisions:relation-label-hide-is-suggestions-only`: an explicitly supplied hidden
  label still has its configured effects.
- `decisions:capture-link-drops-blocking-deps`: preserve capture's distinction between
  relation-only gestures and task-link gestures; relate must not accidentally execute a
  Pomodoro link or prerequisite-drop gesture.
- `decisions:bob-cli-releases-ride-a-daily-train`: leave package versions and
  CHANGELOG.md to the release train. This command and its JSON are additive.

## Required public behavior

```text
bob task relate [-d] [-f human|json] [-h] [-l LABEL] [-o] [-p PICKS] [-r SECONDS] -t TASK SOURCE...
```

Options are alphabetically listed with public short aliases: `--dry-run/-d`,
`--format/-f` (human default), `--help/-h`, `--label/-l` (omitted means plain),
`--offline/-o`, `--pull-in/-p` (all, none, or comma-separated numbers and keys),
`--retry-timeout/-r` (60 seconds default, zero fails fast), and required `--to/-t`.
SOURCE is one or more task locators in authored order. Both source and target accept
`note:block-id` and `[[note#^block-id]]` using the shared task-locator conventions.

Each source adds or relabels its LINKS edge to the target and fires exactly the
configured capture effects. For a given initial vault, configuration, clock, picks, and
edge order, compare against one equivalent multi-item capture draft with one
`@SOURCE ~TARGET|"LABEL"` item per source. The whole batch must share capture's
postpasses, offer numbering, and staged earlier-item results. Plain relations, successor
labels, cancel/complete labels with either policy, and merge labels all use the same
implementation as capture.

An id-less source or target refuses with `relate_missing_block_id`; it must never mint
an endpoint ID or silently create a task. This does not change the existing rule that
moving-label dependents without IDs may receive IDs. Preserve capture's other refusal
codes and messages, including relation conflicts and merge refusals. Do not replace them
all with a generic relate error.

The JSON envelope has `schema_version: 1`, `dry_run`, `relation_updates`,
`relation_cancels`, `relation_completes`, `merges`, `pull_in`, `warnings`, `commit`,
`pre_sync`, `post_sync`, and an error object with `stage`, `code`, and `message` when
unsuccessful. Use stable empty arrays for the four relation arrays. Flatten serialized
capture item rows in authored order; keep row bytes/values and nested schemas exactly as
capture exposes them. In particular, reuse capture's custom filtering of already-closed
cancel/complete records, rather than serializing its internal vectors directly. Retain
refusal details needed to render numbered offers. Shell fields such as `ok`, `mode`,
applied paths, or recovery details may follow the existing merge envelope additively
when needed to describe lifecycle outcomes.

`--dry-run` must not lock, sync, write notes or state, create directories, or commit.
Preview and application share planning and selection; intentional `would` versus
committed copy follows capture. No picks means no implicit selection. `--offline` still
commits locally in a worktree. A non-worktree applies changes and explicitly reports
skipped commit/sync, as merge does. An unchanged re-add writes nothing and creates no
gesture commit. `bob task relate --help` exiting zero is the capability probe; a new
catalog protocol is unnecessary.

## Phase bridge

### Existing entry points

- `src/native/capture/pull_in.rs::plan_with_pull_in` owns draft-wide selection, numbered
  offers, probe/replan, and final selection checks.
- `src/native/capture/plan.rs::plan_capture_batch` produces `PlannedCaptureBatch`,
  including finalized item results, ordered `text_files`, and `read_guards`.
- The relationship-only branch and
  `relations_close.rs::{plan_item_relations,plan_relation_close_effects}` already
  compose relation writes, dependent moves, close effects, and recovery.
- `src/native/capture/batch.rs` supplies `StagedTextFile`, `BatchReadGuards`, and the
  dependency-sensitive write ordering. `output.rs` owns the public serialization.
- `src/native/task_status_hooks_write` supplies `InputSnapshot`, `WritePlan`,
  `planned_write`, and the guarded `apply_plan` used by task merge.

### Implement

1. Add a narrow crate-internal module, for example `capture/relation_gesture.rs`,
   exported through `capture/mod.rs`. Its request accepts the vault, ordered source
   locators, target locator, optional label, preview mode, and pull-in picks. Its
   prepared result owns the finalized capture plan and exposes only what the command
   needs: serialized relation report, human rendering, changed paths, and the guarded
   task write plan. Keep capture implementation details private.
2. Construct relation-only capture requests and call `plan_with_pull_in` in process. Do
   not spawn `bob capture`, parse its stdout, call the top-level capture commit
   function, or duplicate relation/close logic. Use a small canonical draft encoder that
   quotes and escapes note names and labels with capture's grammar; validate locator
   shape and label legality before encoding. Test the encoder's round trip, including
   spaces, backslashes, quotes, Unicode, and syntax-looking labels. It must produce
   exactly the intended number of relation-only items and no task creation, note
   bullets, ledger-link gesture, hidden-label directive, or template expansion. Defaults
   must preserve capture's normal noninteractive requirement/offer refusals. Preserve
   applicable live-only checks from `capture/mod.rs::capture` as well, especially
   `refuse_unconfirmed` for `batch.mail_close`. A dry-run may present the consequence
   while a live call without the required confirmation refuses, exactly as capture does;
   the adapter must not bypass a check merely because it lives outside
   `plan_with_pull_in`. Extract and reuse that validation if needed, without inventing
   public confirmation flags outside MD9.
3. Serialize through existing capture item serializers and collect the four public
   relation arrays, capture warnings, and the same draft-level `pull_in` result. Provide
   a narrow renderer that reuses capture's relation and offer formatting; avoid printing
   the unrelated capture-item success wrapper. Preserve meaningful preview and committed
   wording, moved/stayed names, and target caveats.
4. Convert capture's ordered text files and original read guards into the shared task
   writer's `WritePlan`. Include read-only scanned inputs, their existence and bytes,
   and Markdown scan membership, not only output files. When acquiring the writer's
   metadata snapshots, compare them against the original captured bytes and missing
   states; a fresh read must never silently replace a stale preimage. Fail with a typed
   retryable change result if they differ. Include any additional snapshots the task
   writer requires without weakening capture's read guards.
5. Preserve the exact ordered postimages, including same-file coalescing and target then
   dependent then source ordering. Do not run merge's extra settle transformation over
   them: capture already finalized these bytes and parity is the contract. This bridge
   prepares a write plan but performs no writes, lock, sync, or commit.
6. Expose structured planning failures so the command can preserve capture codes and
   distinguish stale-input retries from semantic refusals without matching strings. Keep
   existing capture command output and behavior unchanged.

### Prove before completing the phase

Add focused library tests beside the bridge that compare it with the existing capture
planner/serializer on identical fixtures. Cover plain, cancel-free, complete-free,
moving cancel, moving complete, merge, a hidden moving label, relabel/unchanged,
already-closed source, mail-close confirmation/refusal, and multiple sources sharing a
target/dependent. Cover omitted, none, all, numbered, keyed, mixed, and invalid pull-in
choices, including a stayed dependent that is offered and a moved dependent that is
never offered. Compare final postimages and serialized row values; do not normalize away
behavior-bearing fields.

Prove no writes during preparation and refusal when a read-only input changes or a
Markdown note is added/removed between planning and write-plan construction. Check
ordered outputs with same-note and separate-note sources/dependents/target. Reuse
`tests/fixtures/dependent_moves/vectors.json` and existing capture fixtures where
practical; do not copy the dependent-move algorithm into tests. Run the focused new
library tests and affected capture relation tests. Record the adapter API on the phase
bead for the command worker.

## Phase command

1. Add `src/native/task_relate/` with a small CLI, request conversion, transaction
   runner, and output layer. Reuse `TaskCommandShell` from `task_command_shell.rs` and
   the lifecycle in `task_merge/command.rs::execute_live`; do not clone merge's
   transformation or offer-selection implementation.
2. For live runs, acquire the maintenance lock, complete pre-sync when applicable, and
   then build a fresh prepared plan. Apply the bridge's `WritePlan` through
   `task_status_hooks_write::apply_plan`. Re-plan on the same retryable conditions as
   merge only when no files were applied and the timeout remains. A retry must discard
   old row/offer reports and rebuild the entire batch. Never retry a partial apply;
   retain the established applied/deferred/recovery reporting and safe commit behavior.
   Preserve the capture source-last ordering in the writer.
3. Commit only actually applied paths once, under
   `bob task relate: “{S}” {label} “{T}”`, adding `+N` for additional sources in the
   same style as task merge. Use a readable `links to` phrase for an omitted label.
   Preserve unrelated dirty notes. Run post-sync according to merge's lifecycle; report
   lock, pre-sync, apply, commit, and post-sync failures with their stages. The dry-run
   path bypasses the shell and writer entirely.
4. Register `NativeCommand::TaskRelate` in `src/native.rs`, route and list it in
   `src/runner.rs` between reconcile and rename-drawer, update the runner's command
   inventory tests and task-group examples, and register its Clap tree and semantic
   argument kinds in `src/native/completion/{tree,kinds}.rs`. Check existing label
   completion support before adding a kind; keep the existing completion protocol.
5. Add `tests/cli/task_relate.rs` and register it with the integration harness. Command
   tests must compare whole resulting note trees and the four relation arrays plus
   `pull_in` against equivalent capture calls on independent identical scratch vaults
   with fixed clock/config. Cover each effect family from bridge, multi-source ordering,
   both locator syntaxes, invalid/missing endpoint IDs, hidden labels, unavailable
   targets, unchanged re-add, and semantic failure after an earlier source would have
   written. The failing batch must write nothing.
6. Add lifecycle tests using merge's isolated lock/state/git fixture patterns: dry-run
   creates no files and does not take a held maintenance lock; offline commits exactly
   the changed paths; non-worktree succeeds without sync/commit; lock/pre-sync failure
   writes nothing; a stale read or membership change either replans successfully or
   fails at timeout; partial failure never replays the gesture. Use the existing
   writer's injection seams for deterministic race/failure coverage, not
   timing-dependent sleeps. Assert one gesture commit, correct subject, and intact
   unrelated dirty files. Check JSON remains machine-readable on failures.
7. Update MD9 from contract-only to implemented, document the command and examples
   through Clap help, and run `just docs-gen`. Inspect generated task reference, command
   inventory, and completion changes. Update `docs/reference/json-outputs.md` if its
   coverage index needs the new envelope. Run help/completion and docs-reference tests
   and `just docs-check`. Do not change canonical memory during generation.

## Integrated acceptance and landing

The land agent must verify all phase changes are present together, run the focused
task-relate, capture relation, and task-merge suites plus help/completion coverage, then
`just check` and `just docs-check`. Use `sase_monitor` before starting long checks and
wait for the handoff command itself to finish. Do not end a turn with an unmanaged
command still running.

On a reconciled scratch fixture, perform moving cancel and moving complete through
relate, assert MOVED and Depends-On changes, then verify a reconcile dry run is a no-op.
Compare capture and relate output for moved/stayed rows and offers, and verify repeat
execution is unchanged. Use scratch vaults only, never the real Bob vault.

The parent epic notes an existing docs contract-table snapshot mismatch tracked by
`bob-cli-hs`. Do not assume it is still present or expand this scope to unrelated
repairs. If any check fails, reproduce on the clean base; an identical base failure is a
`PROPOSED FOLLOW-UP:` note with evidence and the existing task reference, and does not
block completion. Phase workers create no task beads; they record discoveries on their
own assigned phase. The land agent records any remaining parent-level follow-up on
bob-cli-sd.6.

Before closing each assigned child phase, run `sase bead epic-symbols <assigned-id>` and
resolve or re-key leftovers to a still-open owner. Before the child land agent closes
**bob-cli-sd.6**, run `sase bead epic-symbols bob-cli-sd.6` and resolve/re-key every
entry; none were present at planning time. Close only after integrated verification with
a note identifying parity, lifecycle, docs, and check evidence. The parent epic
**bob-cli-sd remains open** for its own land agent.
