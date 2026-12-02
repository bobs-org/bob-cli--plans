---
tier: epic
title: Delegate Obsidian moving relation closes to bob
goal: Complete bob-cli-sd.9 with matching configuration, truthful consequences, guarded
  task-relate delegation, Undo, and review-walk behavior.
phases:
- id: policy
  title: Parse moving closing-label policies in both plugin consumers
  size: medium
  depends_on: []
  description: 'policy: implement long-form label parsing and vector parity in navigation
    and cycler, with a fail-closed guard until moving-close delegation is installed.'
- id: bridge
  title: Supply the task-relate bridge and disk-based Undo snapshots
  size: medium
  depends_on:
  - policy
  description: 'bridge: add ledger api.taskRelate v1, capability detection, planned
    write paths for complete Undo coverage, and disk post-image reads shared with
    merge.'
- id: preview
  title: Show moving-close consequences and confirmation state
  size: medium
  depends_on:
  - bridge
  description: 'preview: add synchronous dependent estimates, label metadata, authoritative
    report presentation, capability refusals, and consequence-bound confirmation state.'
- id: commit
  title: Complete moving-label delegation and integration coverage
  size: medium
  depends_on:
  - preview
  description: 'commit: connect explicit relation gestures to ID prompts, preview/reconfirmation,
    successor picks, apply, complete guarded Undo, and one review settle; document
    and deploy the finished integration.'
proposed_by: bbugyi200.athena.bob-cli-sd.9
proposed_with: codex/gpt-6-astra
parent_bead: bob-cli-sd.9
create_time: 2026-12-01 16:41:09
status: done
bead_id: bob-cli-sd.9.1
---

- **PROMPT:** [prompts/202612/obsidian_moving_relations.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/obsidian_moving_relations.md)
- **PARENT:** [202611/closing_labels_move_dependents.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/closing_labels_move_dependents.md)
- **BEAD:** [bob-cli-sd.9.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-sd/bob-cli-sd.9.1.md)

# Complete the Obsidian portion of moving closing labels

Parent design: `plan:202611/closing_labels_move_dependents.md`. Assigned phase:
**bob-cli-sd.9** (`plugins-nav`). This is a child implementation epic for that phase
alone; SASE supplies its provenance links.

## Scope and evidence

Read the assigned bead with
`sase bead read bob-cli-sd.9 -r "Need current phase scope and notes"` and read the
parent design through `sase artifact read`. The accepted research is
`research:202611/closing_label_dependent_handoff/closing_label_dependent_handoff.md`;
read it through `sase artifact read` too. If its first resolution reports missing,
prepare the research sidecar with `/sase_repo` and retry the audited artifact read. The
parent plan and the landed contracts override the earlier research where they differ.

At planning time the assigned bead was `in_progress`, had no earlier implementation
notes, and had no `--epic-symbol` entries. Its prerequisites are complete:

- bob-cli `c56a1203` implements `bob task relate`, including capture-equivalent effects.
  `src/native/task_relate.rs` emits schema 1 with `relation_updates`,
  `relation_cancels`, `relation_completes`, `merges`, `pull_in`, warnings, and
  shell/error fields. Its applied path list is **`applied`**, not merge's
  `applied_paths`. `bob task relate --help` is the documented capability probe.
- bob-plugins `9569c9e0` implements MOVED recognizers, chips, reopen copy, and the four
  byte-identical dependent-move fixture copies. Do not redo that phase.
- Navigation `022-relations-close-labels.js` still rejects every mapping and returns
  only `{keys, labels}`. Cycler `089e-successor-relation-policy.js` also rejects
  mappings and currently handles only three effect lists; its overlap filtering must
  account for merge too.
- Ledger exposes `api.taskMerge` from `174-plugin-task-merge-api.js` and lifecycle
  `170`; it does not expose `taskRelate`. Navigation
  `426-picker-relation-stage.js::commitRelationLabel` routes only merge through bob,
  before the JS close path.
- Merge `429a-relation-merge-commit.js::readRelationMergeNoteText` prefers editor
  buffers and is currently used for both preimages and postimages. A just-completed
  subprocess can therefore get an old postimage. The phase explicitly includes
  correcting this race.

Recheck these observations against current source before editing. All implementation is
in bob-plugins except the small additive preview-path field described below and its
bob-cli tests/docs. Open bob-plugins using `/sase_repo` and use only its returned path.
Read its `AGENTS.md`. Repository paths below are relative to their respective checkout.

The work spans four separable contracts: parsing, subprocess/Undo integration,
presentation/confirmation, and the gesture lifecycle. Each phase is bounded direct
implementation (`medium`); explicit serial dependencies keep intermediate deployments
safe and avoid concurrent edits to navigation's shared scope. No additional planning or
helper-agent launches are required for the listed phases.

## Fixed decisions and boundaries

The parent decisions are final: `duplicate_of = yes`; `memory_decision_record = no`;
`memory_glossary_task_relation = yes`. This child does not edit memory. The authorized
Task Relation glossary update belongs to the parent's enable phase; do not create
`decisions:closing-labels-can-move-dependents` or touch another memory note. Do not
modify chezmoi or enable host labels here. The outer enable phase verifies releases and
deployment before flipping config.

The implementation is governed by:

- `decisions:task-deps-are-depends-on-links`: Depends-On stores the edges; neither
  BLOCKS nor MOVED is dependency input.
- `decisions:projects-block-from-prj-line`: preserve project edge exclusions and
  inheritance; bob decides whether an edge moves.
- `decisions:unblocked-tasks-are-offered` and
  `decisions:unblocked-tasks-resurface-as-ticklers`: explicit successor selections,
  automatic recovery for stays, no transient unblock or offer for movers.
- `decisions:relation-label-hide-is-suggestions-only`: exact typed hidden labels keep
  their effects; successful one-off hiding remains a separate post-commit action.
- `decisions:relation-label-rename-rewrites-history`: rename never invokes close/move
  effects; display bob's warning about moving-label config.
- `decisions:relation-card-tab-accepts-ctrl-d-hides`: preserve selection/query semantics
  and do not spawn from paint or keyboard list navigation.
- `decisions:answering-advances-the-walk` and `decisions:successor-jump-parks-the-walk`:
  settle a successful answer once; if the existing successor picker supports a jump pin,
  land after writes and park instead of also advancing.
- `decisions:bob-cli-releases-ride-a-daily-train`: no Cargo version or CHANGELOG edits
  and no manual CLI release. The new path metadata is additive, schema 1.

Read the cited decisions with `/sase_memory_read` before implementation when they are
not already in context. Use `docs/task-relations.md` §23 MD1–MD9, CL5/CP6, and
`tests/fixtures/dependent_moves/vectors.json` as the binding behavior/copy source.
`docs.md` governs documentation changes.

Keep one Rust move planner. JS estimates eligibility for delegation and renders bob's
results; it does not perform dependent rewrites, cycle checks, project filtering, or
MOVED writes. Do not use task merge as a shortcut for a moving cancel/complete label.

## Shared implementation rules

1. Edit source fragments and `fragments.json`; generate `main.js` with `npm run build`.
   Every hand-edited fragment stays at or below 1000 lines. Register mixins and test
   exports as well as the source manifest.
2. Copy canonical fixtures byte-for-byte only. Extend
   `scripts/test-dependent-moves-vectors.cjs` or narrowly named sibling suites; do not
   rewrite the canonical behavior to match a JS implementation. Preserve the existing
   MOVED tests and twin checks.
3. Each plugin-changing phase bumps touched plugin manifests, builds, runs `npm test`
   and `npm run validate`, and deploys with `bob plugins sync --repo "$PWD" --no-pull`
   from the opened plugin checkout. Follow its documented protected-deploy recovery;
   never force an overwrite. Keep intermediate deployments guarded as specified below.
4. Run long gates through `/sase_monitor`, wait for the staging command itself to
   finish, and let its successor collect the result. Do not end a provider turn with a
   raw test subprocess still running.
5. Discoveries outside this scope become `PROPOSED FOLLOW-UP:` notes on the assigned
   phase bead, never new task beads. A failure reproduced identically on clean base is
   recorded with evidence and does not hold completion open.

## Phase policy

Implement the config contract in navigation
`021-relations-cancel-labels.js`/`022-relations-close-labels.js` and cycler
`089e-successor-relation-policy.js`, using the existing normalization, cache, and
warning mechanisms.

- Expose an immutable moving-key collection alongside `keys` and `labels`, and one
  helper for cancel/complete moving membership. A string or `{label: X}` defaults to
  free. Both block and flow maps accept exact `dependents: free|move` only on
  cancel/complete. Merge still moves by its own existing semantics and must not wear the
  moving-label flag.
- Reject an invalid entry whole: missing/illegal/non-string label, unknown keys, wrong
  dependent enum/type, sequence entry, or any `dependents` key in successor/merge.
  Warnings name list, 1-based entry index, and reason. Match canonical warning counts,
  duplicate-key first-wins policy, one warning for a conflicting duplicate, and
  four-list overlap removal. Remove overlap keys from the moving collection too.
- Cycler must recognize merge entries for overlap detection even though it is not
  becoming the merge writer. Keep its existing successor behavior and public consumers
  compatible.
- Retain cache stat-key behavior and warn-once behavior. Hide/catalog overlay must not
  erase policy.
- Upgrade the actual relation test YAML helpers: `parseConfigYamlWithLists` in
  `test-navigation-task-cancel-vectors.cjs`; the `parseYaml` functions in relation
  merge, complete-vector, and successor-vector suites; and `parseHarnessYaml` in
  `task-status-cycler-harness.cjs`. They must parse nested block entries and flow
  mappings, including booleans and sequences that the policy rejects. Prefer a shared
  test helper if it reduces duplicate parsing; do not alter unrelated YAML harnesses.
- Run every `config` vector through both consumers. Preserve legacy plain-label
  snapshots, cancel/complete/successor/merge cases, and first-wins/overlap diagnostics.

**Safe intermediate state:** before the parser lands, wire a guarded moving-label
dispatch seam in `426::commitRelationLabel` ahead of the JS close branch. Until the
moving handler is installed, refuse a configured moving close with an update notice
rather than performing a plain close. Keep link-only actions on already-closed sources
and legacy free labels working. This temporary conservative refusal is removed only by
the finished dispatch in phase commit; do not introduce a path that parses `move` and
silently frees dependents. Test direct typed entry as well as selected rows.

Acceptance: both JS policy consumers pass canonical config vectors; all existing
string-only behavior remains; moving labels cannot escape to the JS close writer during
this intermediate deployment.

## Phase bridge

### Complete write scope for Undo

The current relate dry run contains no changed-file list, although
`PreparedRelationGesture.changed_paths` already exists in
`src/native/capture/relation_gesture.rs`. Guessing Undo scope from source and target
would omit dependent, mirror, recovery, and daily-note writes.

Add **`planned_paths: string[]`** to the schema-1 `bob task relate` report in
`src/native/task_relate.rs`, derived only from `prepared.changed_paths` through the
existing vault-relative `display_paths`. Use `[]` when no prepared plan exists. Keep
`applied` as the authoritative list of files actually written; do not rename it.

Also expose **`write_images: [{path, before_sha256, after_sha256}]`** for those planned
outputs, with lowercase SHA-256 over exact bytes and `null` for a missing file. Derive
these from the same `WritePlan` snapshots/output bytes used by the writer, never by
reading disk after the write. The final applied report must describe the final
successful plan, including after any retry. Existing writer recovery code already hashes
original/proposed bytes; reuse its convention. This metadata lets the plugin prove that
its captured preimage was the one bob actually used, so Undo cannot erase an intervening
edit incorporated by a replan. Paths outside the vault are refused by the adapter before
snapshotting.

These are additive transport fields, with no new CLI flag or change to capture relation
rows/planner semantics. Update MD9 and the JSON reference. Test dry run/no-op,
exact-byte hashes (including CRLF), cross-note movers, selected-offer paths,
failure/no-plan, retry with a changed preimage, and a successful apply's planned/applied
coverage. Run formatting, clippy, the task-relate integration tests and relevant
relation-gesture tests, and `just docs-check`.

### Ledger adapter

Add a neighboring fragment to ledger `174-plugin-task-merge-api.js` and expose frozen
`api.taskRelate` v1 from `170-plugin-lifecycle.js`. Define and test these shared
signatures for subsequent phases:

- `capability()` returns a cached/pending capability result for the currently resolved
  bob executable; desktop-only.
- `preview(sources, target, label, picks, options)` invokes
  `task relate --dry-run -f json -t TARGET`, adds `-l LABEL` when present, and forwards
  explicit `-p` keys/none when supplied.
- `apply(sources, target, label, picks, options)` uses
  `task relate -o -f json -t TARGET`, the same label and explicit picks. Preserve
  authored source order and deduplicate identities without silently dropping an invalid
  source. Use argument arrays through `bobSpawnJson`, never shell interpolation.

Decode schema 1 strictly enough to reject malformed reports and preserve structured
error/warning details, including `applied` on partial failures. Do not reuse merge's
report shape (`merges` alone is insufficient). Keep additional unknown fields tolerant.
Require `planned_paths` and `write_images` for a delegated moving operation; a binary
missing this additive safety metadata receives the update-bob refusal, never a partial
Undo.

Use the documented `bob task relate --help` capability probe, cached by resolved bob
path with one in-flight request, invalidated on path change. Invoke it at
lifecycle/stage opening, not render, key selection, or per-row paint. A well-formed
preview also establishes capability. Mobile must not launch a process. Preserve the
distinct exact notices: `⛓ moving dependents needs the desktop app`,
`Update Bob Ledger Tools to move dependents`, and `Update bob to move dependents`.
Pending/transient failure disables application until confirmed; it is not proof of
permanent absence.

### Snapshot helper and merge correction

Introduce a small shared helper for uncached disk reads (`vault.read` or the vault
adapter, not `cachedRead` or editor `getValue`) and complete snapshots of an explicit
path list. Save all affected open Markdown editors before bob plans from disk. Refuse
conflicting duplicate editor buffers/save failures rather than choose arbitrary text.
These are existing files; if a planned path can be newly created, explicitly represent
that preimage and use the existing created-file Undo support.

Use disk reads for merge's postimages in `429a`, preserving merge's other behavior and
API. Add a regression with the editor still holding old text immediately after the
mocked CLI write, and ensure the captured postimage equals disk. Do not weaken the Undo
helper's changed-since guard. The moving path will snapshot all `planned_paths`
immediately before apply and only build an Undo action when every `applied` file has a
trustworthy before/after image whose hashes match the final report's `write_images`. A
missing image, intervening preimage edit, unexpected applied path, post-write edit, or
partial error must never offer a misleading partial Undo. Hash exact disk bytes with the
desktop crypto facility; do not normalize line endings.

Tests: `test-ledger-tools-task-relate.cjs` patterned after
`test-ledger-tools-task-merge.cjs`, exact argv (labels with spaces/quotes and multiple
sources), offered selections/none, unsupported/malformed/schema errors, mobile zero
spawns, capability deduplication/path changes, disk-read behavior, and existing merge
tests. Wire the new suites into `npm test`.

## Phase preview

Build the navigation presentation and state model separately from committing writes.
Preserve the intermediate dispatch guard.

- Resolve direction consistently with merge: Links-to has the stage sources and one
  selected target; Linked-from has selected rows as sources and the cursor task as
  target. Counted/marked batches retain authored order. Refuse Links-to with multiple
  targets for a moving label using the exact MD6 string.
- Compute the immediate candidate count from `buildVaultDependencyStage` and
  `collectBlocksStageCurrent` (`590` and `302`), using current buffers/cache, open
  incoming edges only, excluding T. Count by identity, including id-less dependents
  where represented. Exclude already-closed/no-op sources by the same edge-change
  preview used for existing close effects. Do not treat an unavailable/stale index as a
  confirmed zero or spawn a subprocess per row.
- Preserve distinctions between the estimate and authoritative bob results. Build a
  report summary keyed by source/target identities and label, with counts, named
  moved/stayed rows, target verdicts, warnings, offers, and the preview's planned paths.
  A dependent's fate/reason comes from bob. Render bob-authored messages and copy
  vectors; never label movers freed or unblocked.
- Add `moves dependents` metadata in `426::renderRelationLabelItem`, the cancel/complete
  strip and helper copy in `305-relation-stage-copy.js`, footer hints and batch banners,
  and the live strip rendering in `428-picker-relation-label-vocabulary.js`. Reuse merge
  styles where appropriate. Target-unavailable caveats are amber and explicit;
  malformed/read-only stays are warnings. Include correct single/plural,
  multiple-source, and mixed-close variants.
- Capability/refusal state disables affected rows and guards typed commits. With an
  installed moving handler, verified zero candidates use the legacy JS path even on
  mobile; something potentially movable requires desktop/API support. A
  closed/archived/event target is not a reason to pretend the reverse count is zero: bob
  explains that stay outcome.
- Define confirmation state keyed by source/target identities, normalized label, effect,
  and authoritative named outcomes/offers, not merely a count. A change of selection,
  direction, label, sources, relevant vault state, or capability invalidates prior
  confirmation. If the first authoritative moved count differs from the estimate, show
  the authoritative rows and require another Return without writing. A later preview
  that changes consequences also re-arms rather than commits. In particular, an
  authoritative zero after an estimated positive stays in the delegated transaction; it
  does not fall back to JS.
- Expose the pure summary/nonce helpers and a narrow preview state interface for the
  commit phase. Register fragments/mixins/exports. No Rust planner logic is duplicated.

Tests: config-derived and exact typed hidden-label metadata, no-spawn navigation, both
directions, counted/marked batches, T exclusion, id-less candidates, unavailable index,
authoritative cycle/project/read-only/target-unavailable stays, zero/one/many counts,
equal-count changed identities, fresh-Return behavior, and every applicable `copy`
vector. Extend the existing stage-render tests and add
`test-navigation-relation-move.cjs` as needed.

## Phase commit

Add `429b-relation-move-commit.js` after `429a` (split cohesive helpers if needed for
the 1000-line cap) and register/install its mixin. Complete the
`426::commitRelationLabel` dispatch before the old JS close planner:

- Delegate only explicit additions or relabels into a moving cancel/complete label on
  open sources with a positive candidate count (or a retained authoritative moving
  preview). Verified zero candidates retain the existing JS path. Already-closed
  sources, unchanged re-adds, free labels, unlink, rename, hand edits, and background
  reconciliation never trigger moves. Capability/refusal checks run before any relation
  write; never catch an error and fall through to a plain close.
- Reuse the missing-ID prompt queue for S/T, adapting both completion/resume branches in
  `426` and the subtitle in `400-picker-local-task.js`. Preserve label, direction,
  query, stage mode, counted/marked refs, and pending overrides. Cancellation writes no
  relation. Do not resume into the merge handler. Refresh references and eligibility
  after ID insertion.
- Save editors, perform the authoritative dry run, render its results, and enforce phase
  preview's confirmation rules. Two or more closing sources require the established
  second-Return banner. If another confirmation was already satisfied for the same
  authoritative consequence, do not add redundant arbitrary confirmations. Double Return
  while a preview/apply is in flight cannot submit twice.
- For completes, adapt `pull_in.offers` to the existing `pickSuccessorOffers` model with
  stable offer keys and no default selections. Follow the established cancel/none
  semantics, forward only explicitly selected keys, and preserve jump-pin behavior where
  supported. Never offer moved dependents or auto-link T. Re-preview with selected picks
  to obtain the actual write scope; changed consequence/offer identities return to
  review without applying stale picks.
- Save any newly affected open editors and re-preview if saving changes the plan.
  Capture disk preimages for **all** final `planned_paths`, including cross-note
  dependent, mirror, recovery, and today's ledger writes. Apply through
  `api.taskRelate`; re-read disk postimages for the actual `applied` paths and verify
  both captured images against the applied report's hashes. Do not infer Undo scope from
  source/target alone. If the command replans onto additional paths or incorporates an
  intervening edit, show its result honestly and withhold Undo rather than restore only
  part of the gesture or erase that edit.
- Render the exact successful relation notice with moved counts and bob's warnings. Call
  `showGuardedUndoNotice` with `Undo relate` only for complete verified snapshots. The
  all-file changed-since guard must run before any restore; regression tests must prove
  an edited dependent prevents every restore. Report structured/partial errors without a
  success notice or walk advance.
- After a real successful close, call `settleReviewOrigin` once through the normal
  capture/continue contract. With a successor jump pin, land once after all writes and
  park. Preview, refusals, no-op re-adds, aborted ID prompts, and failed application
  never advance. Clear confirmation/pending batch state once after success. Keep the
  existing post-success one-off hide behavior for moving labels as well as ordinary
  labels.

Update bob-plugins `docs/task-relations.md`: long-form config, moving metadata/strips,
desktop/API requirements, one-target rule, re-confirmation, explicit successor picks,
guarded Undo, and the delegated-complete `!` semantics. No new hotkey. Regenerate the
plugin inventory if required by manifest changes; run `npm run docs:check` with
`BOB_CLI_DIR` explicitly pointing to the primary checkout and use the opened plugin
checkout for the mounted docs, avoiding the docs script's fallback clone.

Integration coverage must exercise the actual commit entrypoint, with a ledger bridge
stub and in-memory disk/editor divergence: moving cancel, moving complete,
picked/no-pick complete, hidden/typed labels, relabel into moving, already-closed and
unchanged, zero-candidate desktop/mobile legacy paths, mobile with candidates, missing
API/old bob, multiple targets, both directions, counted/marked batches, ID resume/abort,
changed preview twice, duplicate Return, API errors and partial reports, disk
postimages, complete cross-note Undo, stale-dependent Undo refusal, one walk advance,
and jump parking. Keep all merge and legacy closing suites green.

Finally, use the built current bob against an isolated small vault/config through the
bridge to verify a moving cancel and complete write the expected Depends-On/MOVED data
and that reconcile is a no-op. Never run these gesture tests in the live vault. Build,
bump manifests, run the required gates, and deploy the tested plugin sources.

## Child land agent and completion evidence

The child land agent verifies every child phase is closed and the integrated
source/gates/deployment are complete, including zero-candidate compatibility and the
fully installed moving handler. Review the final diff for generated-file discipline,
fragment size, safe dispatch, correct `applied`/`planned_paths` handling, all-file Undo,
and no extra memory/config changes. Do not rerun unchanged passing suites without a new
integration concern; record the exact tested revisions, touched plugin versions, docs
results, and deployment outcome on bob-cli-sd.9.

Run `sase bead epic-symbols` for every bead before closing it. Resolve owned temporary
symbols or re-key a genuinely unfinished reference to a still-open bead; no stale
references may remain. This child land agent is responsible for completing and closing
**bob-cli-sd.9** after its child work is finished, with a note stating the verified
behavior and gates. Child phase workers close only their own assigned beads. No worker
or child land agent is authorized to close **bob-cli-sd** or any higher ancestor. Any
host-required child-epic bookkeeping follows the host's land instructions and does not
grant permission to close the outer epic.

Do not leave the assigned phase open for an unrelated base failure: reproduce it on the
clean base, append `PROPOSED FOLLOW-UP:` evidence (including an existing tracking bead
if known), and complete this scope. Missing actual moving-label behavior, incomplete
Undo coverage, unsafe fallback, or an unverified deployment remains required work, not a
follow-up.
