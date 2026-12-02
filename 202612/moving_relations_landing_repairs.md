---
tier: tale
title: Repair moving relation transactions and finish the Obsidian landing
goal:
  Correct successor offers, confirmation, and Undo, then close bob-cli-sd.9.1 and parent
  phase bob-cli-sd.9 after verification and deployment.
size: medium
proposed_by: bbugyi200.athena.bob-cli-sd.9.1.land
proposed_with: codex/gpt-6-astra
bead: bob-cli-sd.9.1
status: done
---

- **PARENT:**
  [202612/obsidian_moving_relations.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/obsidian_moving_relations.md)
- **BEAD:**
  [bob-cli-sd.9.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-sd/bob-cli-sd.9.1.md)
- **AGENTS:**
  - [bbugyi200.athena.bob-cli-sd.9.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-sd.9.1.land.md)
- **COMMITS:**
  - [e02ab2a](https://github.com/bobs-org/bob-plugins/commit/e02ab2a0f47644840a63a3e4d47c27ed576660ef)
    — fix(nav): repair moving-relation offers, confirmation, and Undo

# Repair moving-relation transaction boundaries and finish the landing

Finish **bob-cli-sd.9.1** (Delegate Obsidian moving relation closes to bob), then close
only its parent phase **bob-cli-sd.9**. This is the remaining work from the land audit,
not a reimplementation of its four closed phases. One coding agent can repair the
existing adapter/state/snapshot helpers and finish the landing directly. This tale has
no separate land agent: its final step below is mandatory.

Read `sase bead read bob-cli-sd.9.1 -r "Need landing audit and current descendants"`,
its children `.1` through `.4`, and parent phase `bob-cli-sd.9`. Read the existing
designs with `sase artifact read plan:202612/obsidian_moving_relations.md` and
`sase artifact read plan:202611/closing_labels_move_dependents.md`, supplying a reason
to each command. Open **bob-plugins** through `/sase_repo`, read its `AGENTS.md`, and
use only that returned checkout for plugin work.

## Accepted boundaries

The inherited reviewer decisions remain `duplicate_of = yes`,
`memory_decision_record = no`, and `memory_glossary_task_relation = yes`. Memory and
chezmoi enablement belong to outer phase **bob-cli-sd.10**, not this repair. Do not edit
memory, host config, Cargo versions, or CHANGELOG. Keep schema 1 and the single Rust
dependent-move planner; JS adapts reports and manages the gesture.

Read these governing decisions with `/sase_memory_read` before implementation:

- `decisions:task-deps-are-depends-on-links` and
  `decisions:projects-block-from-prj-line`: bob remains the edge/move authority; MOVED
  is history, not dependency input.
- `decisions:unblocked-tasks-are-offered` and
  `decisions:unblocked-tasks-resurface-as-ticklers`: explicit successor picks; recovery
  without picks remains automatic; movers must not appear as offers.
- `decisions:answering-advances-the-walk` and `decisions:successor-jump-parks-the-walk`:
  only an actual successful close settles once; a jump lands after writes and parks.
- `decisions:relation-card-tab-accepts-ctrl-d-hides`,
  `decisions:relation-label-hide-is-suggestions-only`, and
  `decisions:relation-label-rename-rewrites-history`: navigation stays local, typed
  hidden labels keep effects, and rename never invokes closing effects.
- `decisions:bob-cli-releases-ride-a-daily-train`: no manual CLI release.

## Audit evidence to preserve

Audited heads: bob-cli **253ea959**, bob-plugins **98c03eb4**, both equal to fetched
origin/master. Epic commits: CLI **7a8834c7**, **253ea959**; plugins **0c6e0935**,
**572e8336**, **05cb6f08**, **98c03eb4**. The four child notes were read. Long-form
policy parsing, config vectors, four-list overlap, additive write metadata, mixin
registration, and merge's disk postimage correction are present.

The six focused plugin suites below pass **89/89** on the audited tree, despite the gaps
below. `npm run validate` passes (build outputs, inventory, 12/12 manifests).
`just check` fails at rustfmt in `tests/cli/task_relate.rs` around lines 1080, 1114, and
1138, before lint/tests. The only proposed follow-up, **bob-cli-sd.9.1.4 note #1**, is
this same formatting defect from phase .2; the lander recorded its disposition on the
epic: **no separate task, finish as epic work**. There were no unrelated proposals to
file. Carry this disposition into the close note.

Intervening CLI work includes **cb610dd7/c02481d9** clip-site assembly, **e440758a**
type completion, **c1cc6eb3/5b458653** task-anatomy documentation, and **663dd4d8**
Schedule Log placement/REOPEN/Gmail classification. Intervening plugin work includes
**33b4bfe1**, **04d79925**, **4a257f62**, **22c3cf62**, **db304faf**
editor-facts/incremental renderers, **dd116906** chip caching, the profiler fixes, and
**2cceb14b** REOPEN/Gmail managed lines. Inspection found no competing move planner or
consumer needing migration; these changes already coexist in source and generated
manifests. Preserve them and inspect any newer drift before closing.

The installed `/home/bryan/.cargo/bin/bob` rejects `task relate`; the lander could not
claim a fresh-built real-process integration pass. Host readiness is already owned by
`.10`. Use a freshly built checkout binary and an isolated vault for the bridge
verification below; never test writes in the live vault or enable labels.

## 1. Consume the real successor report

Repair `bob-navigation-hotkeys/src/428c-relation-move-preview.js` and the offer
model/jump adapters in `429b-relation-move-commit.js`.

`relationMoveCollectOffers` currently reads only `pull_in.groups[].rows[].offer` and
`pull_in.offers`. Actual Rust `PullInJson` has no `offers` field; normal group entries
contain metadata, while `rows` is for requirement choices. Successor rows are in
`relation_completes[].task_complete.unblocked`, `relation_successors`, and
`keep_moving`. See bob-cli `capture/output.rs` (`all_offer_rows`,
`TaskCompleteUnblockedJson`, `TaskCompleteOfferJson`) and `pull_in_copy.rs`.

A fixture using those exact serialized fields, with `pull_in.offer_count = 1` and one
nested offered unblocked row, yielded **zero parsed offers**, **zero picker calls**, and
apply picks **none**. Existing commit tests manufacture `pull_in.offers` and group rows,
masking this failure.

Collect actual offered rows by their stable keys in bob's numbered order, merge group
metadata/copy without conflating distinct project/relation groups, and preserve each
row's `note_path`, `block_id`, line convention, text, status, `block_id_needed`, and
offer destination. Only explicit picks become `-p` keys; dismissal remains `none`. Never
invent an offer from a mover or target. Preserve the existing picker behavior. Resolve a
jump from the final applied report so a picked id-less task uses its newly minted
identity; do not land from a stale pre-apply location. Bind confirmation and pending
picks to the current offer identities and meaningful outcomes, not just counts or
numbering.

Replace misleading fixtures with actual schema-shaped ones and add a real-process
test/fixture path using the built bob through the ledger bridge. A complete with a
stayed/recovered dependent must display its offer; selected and none outcomes must match
the Rust result. Keep requirement rows distinct from task successor rows.

## 2. Make confirmation and cancellation guard the whole transaction

Repair the moving preview/commit state in `426`, `428`, `428c`, and `429b` as needed;
keep one explicit in-flight transaction identity independent of visual confirmation
state.

Confirmed probes against the landed exports:

- With estimate 1, first preview moving 2 arms confirmation. If the next preview moves 1
  different dependent, the current method returns **false, true** and applies, because
  `needsConfirm` checks count mismatch/batch size instead of any changed prior
  consequence. It must return **false, false** with no apply until a further Return
  confirms the same consequence.
- After an estimated-positive preview authoritatively moves zero, changing the estimate
  to zero makes `retainedMoving` false and returns **legacy**. Keep this gesture
  delegated even when the retained authoritative outcome is zero/stays.
- While `previewRelationMove` awaits a deferred promise, calling
  `clearRelationMoveConfirmation()` and leaving the label stage still leads to **one
  apply** when the promise resolves. Clearing also resets `relationMoveBusy`, allowing
  overlap. A view reset must not release another operation's lock.
- An apply result with empty `applied`, `relation_cancels`, and `relation_completes`
  still shows Undo and calls walk settle once.

Invalidate a pending operation on label/selection/source/target/direction changes,
ID-prompt cancellation, stage exit/close, and relevant capability or vault changes.
Recheck its identity after every awaited save, preview, and picker, and immediately
before apply. Abort obsolete work without writes or advance. Keep double Return
suppressed until that transaction completes. Preserve ID-prompt resume and its authored
direction, label, mode, query, refs, and overrides.

Any changed previously presented authoritative consequence requires review and a fresh
Return even when its count equals the original estimate. Newly selected offers must
obtain their own complete write scope before apply; do not compare against or save only
an obsolete pre-pick summary. Invalidate stale selections when the offer set changes.
Never treat an unavailable/stale dependency index as verified zero: the current index
refresh runs only at stage opening, so refresh or invalidate it on relevant edits before
permitting legacy zero fallback. Keep genuinely verified-zero/mobile and
already-closed/unchanged behavior compatible.

Judge success from actual applied close rows. No-op/link-only results, partial errors,
canceled prompts, and obsolete requests must not claim a close or advance the walk. A
real close settles exactly once; a successor jump parks once.

Add regression tests through the actual installed commit entrypoint, with real
preview-state methods where relevant (the current harness stubs
`relationMoveStateForLabel`). Cover the probes above, equal-count changed identities,
repeated drift, changed offer picks, cancellation during each async boundary, duplicate
Return after invalidation, and a newly added dependent after a zero estimate.

## 3. Make Undo images describe the bytes that will be restored

Repair `429c-relation-disk-snapshots.js`, `429b::relationMoveBuildUndoRestores`, and
ledger `174b-plugin-task-relate-api.js` validation.

`snapshotVaultDiskPaths` reads text, then separately reads bytes for hashing; postimage
construction does the same. A controlled adapter returning **old text** from `read` and
**intervening text** from `readBinary` produces an inconsistent snapshot. Given a report
whose before hash matches the intervening text and whose after hash matches applied
text, `relationMoveBuildUndoRestores` returns **ok: true** with restore text **old
text**. Undo would erase the intervening edit.

Read one exact byte image per path and derive both text and hash from that image.
Preserve CRLF and refuse an image that cannot be represented faithfully for the existing
restore writer. Distinguish a genuinely missing file from an unreadable file or a failed
hash; only a proven missing preimage may use created-file Undo. Check every applied path
against its captured preimage and the final applied report, and withhold the entire Undo
for any missing/mismatched image or partial result. Keep the all-file changed-since
guard before the first restore. Preserve the merge disk-postimage fix and its tests.

The ledger decoder currently accepts `../outside.md` in both `planned_paths` and
`write_images`; `normalizeVaultRelativePath` only trims/replaces separators. Validate
vault-relative paths before any snapshot read, save, or Undo construction (reject
traversal, absolute/drive paths, and malformed scope). Require coherent, unambiguous
image coverage and valid applied-path lists without discarding partial error evidence.
Keep unknown additive JSON fields tolerant.

Save relevant open Markdown buffers before planning, including dependencies whose
unsaved edges can affect membership. Saving all open Markdown buffers at the explicit
gesture boundary is acceptable; never do this during row rendering. Refuse conflicting
duplicate buffers/save failures. If selected offers or a re-preview introduces a new
affected editor, save and re-preview until the final scope is covered before capturing
preimages. Preserve a bound on repeated drift and return to review instead of applying
an unsettled plan.

Test the split-read race with an intervening edit, CRLF, missing/created files,
read/hash failures, invalid paths, unexpected applied files, and an edited dependent
preventing every restore. Include an offer that adds a previously unplanned open daily
note to exercise final-scope saving.

## 4. Verify and deploy the integrated repairs

Run formatting to repair `tests/cli/task_relate.rs` and verify only intended formatting
changes. Do not add a formatting-only test. Run **`just check`** in bob-cli; **do not
run `just check-full`**. A full-only failure is test infrastructure, not remaining epic
work.

In bob-plugins, edit source fragments, register any extracted helpers/mixins and
exports, keep every hand-edited fragment at most 1000 lines, bump touched plugin
manifests, and regenerate main.js and docs inventory. Preserve the later editor
performance/anatomy work. Run the focused suites:

```sh
node --test --require ./scripts/hermetic-bob-env.cjs \
  scripts/test-dependent-moves-vectors.cjs \
  scripts/test-ledger-tools-task-relate.cjs \
  scripts/test-navigation-relation-merge.cjs \
  scripts/test-navigation-relation-move-guard.cjs \
  scripts/test-navigation-relation-move.cjs \
  scripts/test-navigation-relation-move-commit.cjs
```

Then `npm run build`, `npm test`, `npm run validate`, and the mounted docs check with
`BOB_CLI_DIR` explicitly set to the current primary checkout. Read `docs.md` through
`/sase_memory_read` before any documentation edits. Run the real bridge against a
freshly built CLI and isolated vault: cancel and complete, explicit picked/none
successor behavior, all changed paths/images, and reconcile no-op. Do not use the old
installed bob as proof of the current CLI contract. Review any new commits since the
audit heads for integration before final verification.

Deploy via `bob plugins sync --repo "$PWD" --no-pull` from the opened plugin checkout.
Follow its documented protected-deploy recovery; do not force an overwrite. Record
tested revisions/tree, manifest versions, checks, and deployment outcome. Use
`/sase_monitor` for long commands, with explicit continuation through the final step
below; wait for the staging command to exit and finalize the turn, never wait for your
own staged successor. Closing does not depend on this work's future commit SHA, push, or
CI result.

## 5. Finish this epic and its parent phase in the coding turn

This step belongs to the tale coder, not a future land agent. After fixes, gates, and
deployment, reread **bob-cli-sd.9.1**, every descendant and note, the linked epic plan,
and any post-audit drift. Resolve remaining epic-caused issues; carry the formatting
proposal disposition above into the final verification note. If a new genuinely
unrelated follow-up is discovered, use `/sase_new_task` and record its outcome. Do not
duplicate the formatting proposal as a task.

1. Run `sase bead epic-symbols bob-cli-sd.9.1`. Resolve each entry by wiring,
   privatizing, a justified non-test pragma, or deletion under the Symvision policy.
   Re-key only when a named still-open later bead genuinely needs it. The audit found no
   entries, but recheck current state.
2. Close normally with
   `sase bead close bob-cli-sd.9.1 --note "<actual verification of children, decisions, fixes, intervening integration, checks/deployment, and follow-up disposition>"`.
   Retry only after resolving any reported incomplete descendants or symbols. **Never
   force a successful nested landing.** Do not use force just to satisfy the command;
   canceled/superseded work requires a deliberate reason and the user prompt's lifecycle
   rules.
3. Run `just symvision` where available to confirm no stale whitelist. If this checkout
   has no recipe, record that fact and the epic-symbols result.
4. Open the plans repo with `/sase_repo` and set **`status: done`** in frontmatter of
   **`202612/obsidian_moving_relations.md`** (the epic's linked PLAN). Use its audited
   artifact read for context and the opened plans checkout for edits.
5. Run `sase bead read bob-cli-sd.9.1 -r "Need the parent link"` and verify the parent
   is still phase **bob-cli-sd.9**. Reread that phase and confirm this repaired child
   completes its config/cue/delegation/Undo/walk scope. Run
   `sase bead epic-symbols bob-cli-sd.9` and resolve/re-key any entries by the same
   rules. Close **only this phase** normally with
   `sase bead close bob-cli-sd.9 --note "<actual child completion, integrated behavior, tested revisions and versions, checks, deployment, and follow-up disposition>"`.
   Confirm with `just symvision` if available.
6. Leave containing epic **bob-cli-sd** and its
   `202611/closing_labels_move_dependents.md` plan open for the already-waiting outer
   land agent and enable phase. If the parent phase is incomplete or ambiguous, record
   its concrete blocker instead of closing it.
7. Finish through `/sase_final` with commit declarations for every changed repo,
   including bob-plugins and the plans repo. Closing in the same turn as final code is
   expected; no step waits on that code's own commit, push, or CI SHA.
