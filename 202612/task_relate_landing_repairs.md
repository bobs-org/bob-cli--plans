---
tier: tale
size: medium
title: Repair task relate boundaries and finish its nested landing
goal:
  Make task relate honor its locator and transaction contracts, prove integrated capture
  parity, and close bob-cli-sd.6.1 plus its parent phase bob-cli-sd.6.
proposed_by: bbugyi200.athena.bob-cli-sd.6.1.land
proposed_with: codex/gpt-6-astra
bead: bob-cli-sd.6.1
create_time: 2026-12-01 15:04:54
status: wip
---

- **PARENT:**
  [202612/task_relate.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_relate.md)
- **BEAD:**
  [bob-cli-sd.6.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-sd/bob-cli-sd.6.1.md)

# Task relate landing repairs

## Scope and evidence

This is only the remaining work from the landing review of **bob-cli-sd.6.1**, whose
linked plan is `plan:202612/task_relate.md`. Its parent is **phase bob-cli-sd.6**,
inside **epic bob-cli-sd**. Both child phases are already closed: `39fb71cb` added the
capture adapter and `c56a1203` added the command. Keep those implementations and repair
their boundaries; do not rebuild the feature.

At review, HEAD and freshly fetched origin/master were both `c56a1203`. The lander read
every child note and recorded its verification, integration review, and follow-up triage
on bob-cli-sd.6.1. Neither child proposed any follow-up, and all findings below are this
epic's unfinished work. No unrelated task was warranted. There were no epic-symbol
entries for bob-cli-sd.6.1 or bob-cli-sd.6, and no `symvision` recipe in the current
justfile; check again at closeout.

One coding agent can finish this bounded adapter/command/test repair. This tale has no
land agent. **Its coder must complete the nested landing in the final step below.**
Closing does not depend on this work's own commit, SHA, push, or CI result; close after
local verification and let `/sase_final` commit the work.

Read the linked epic plan with `sase artifact read` and the epic's review notes before
starting. Use `cli_rules.md` and `docs.md` through `/sase_memory_read` for help/docs
edits. No memory, package version, changelog, host configuration, plugin deployment, or
Mac app changes belong here. Parent reviewer choices remain `duplicate_of = yes`,
`memory_decision_record = no`, and `memory_glossary_task_relation = yes`; the parent
enable phase owns its glossary edit, not this tale.

Governing decisions, unchanged from the approved epic:

- `decisions:task-deps-are-depends-on-links`
- `decisions:unblocked-tasks-are-offered`
- `decisions:unblocked-tasks-resurface-as-ticklers`
- `decisions:projects-block-from-prj-line`
- `decisions:subprojects-inherit-project-blocking`
- `decisions:relation-label-hide-is-suggestions-only`
- `decisions:capture-link-drops-blocking-deps`
- `decisions:bob-cli-releases-ride-a-daily-train`

## 1. Repair the relation input boundary

`src/native/capture/relation_gesture.rs::encode_relation_draft` concatenates block IDs
accepted by `TaskLocator::parse`, whose validation rejects only a few characters.
`target:tgt|duplicate` therefore becomes `~target:tgt|duplicate`, and
`target:tgt||duplicate` becomes a hidden-label gesture even with no `--label`. The
lander reproduced the exact encoded drafts using installed grammar-40
`bob capture -d -f json` on a synthetic vault: with cancel label `duplicate`, both
yielded `cancel_effect: cancelled`. This was parser-level reproduction plus
current-source inspection; the installed binary lacked task relate, so add current-build
command regressions before claiming command-level proof.

Validate endpoint block IDs using the existing canonical block-ID validator before they
can become capture syntax. An invalid endpoint must refuse with a structured error and
leave notes, journals, and state untouched. Preserve `relate_missing_block_id` for
id-less locators and existing capture semantic refusal codes. Cover both locator
spellings and suffixes such as `|`, `||`, `!`, `=`, and other non-ID bytes. A supplied
locator must never change the label, direction, item count, or action family, mint an
endpoint, or enable hiding.

The source-name boundary also needs repair: `@route+id` accepts the capture route
alphabet, not arbitrary task-locator note paths. `My Source:src1`, `a+b:src1`, nested
paths, Unicode names, and `source.md:src1` cannot simply be concatenated into this
marker. Quoting alone is insufficient: `parse_sub_bullet_route_token` still calls
`is_route_token`; the existing test
`encoder_quotes_spaces_backslashes_quotes_and_unicode` checks an encoded string without
parsing its quoted source.

Keep ordinary capture syntax unchanged. Add a narrow crate-internal typed relation-input
path into the existing whole-batch planner, so validated locator identities do not have
to masquerade as capture route tokens. Factor the parse/planning boundary and pull-in
planner callback only as much as needed: all probes and final replans must use the same
typed source/target inputs and the same downstream relation/close, offer-numbering,
settle, read-guard, and ordered-write machinery. Do not use per-source independent
plans, subprocess capture, string replacement of note contents, or a second relation
algorithm. Do not broaden capture's public grammar to solve this CLI adapter problem.

Retain all applicable planner and live checks, especially mail-close refusal,
project/album/notebook/task eligibility, relation conflicts, and endpoint resolution.
Resolve exact paths before fallback names with shared task-locator conventions, preserve
case and ambiguity checks, and reject unsupported note characters explicitly rather than
reinterpret them. Tests must exercise real source and target resolution for the
supported names, not just encoder output. For normal capture-compatible names compare
against an independently authored capture draft; for general names use the shared typed
planner and existing forced-route/task capture entry points where those express the same
operation.

## 2. Repair human reporting and help

`task_relate.rs::print_report` only prints warning objects with a `message`, while
`CaptureWarning::Text` serializes as a JSON string. Preserve the public warning JSON and
reuse capture's warning-to-human rendering so text warnings (including policy/config
warnings) are visible. Keep numbered offers, picks, moved/stayed rows, and target
caveats understandable without duplicating their semantics. Render refusal offer details
when available.

The command also prints `Related` and every prepared committed-action message after a
guarded-write refusal or partial apply. Distinguish preview, completed, unchanged,
refused, and partial outcomes; do not present unapplied planned actions as successful.
Show applied/deferred paths and recovery location when recovery is needed, and preserve
machine-readable stage/code/message reporting. Use the failure-injection coverage below
to verify this behavior.

Fix the help example that currently prints literal `\"starts after\"`; it must be a
copyable shell command with ordinary quotes. Regenerate the CLI reference with
`just docs-gen`, inspect generated changes, and preserve unrelated capture JSON
documentation. Do not edit generated memory pages or canonical memory as an incidental
docs-generation cleanup.

## 3. Complete the missing transaction and integration proof

Extend `tests/cli/task_relate.rs` and focused module tests. Existing nine CLI tests
cover the happy path and some semantic refusals, but do not prove the required
held-lock, pre-sync, retry, partial-write, or moving-label lifecycle.

- On isolated fixture vaults, prove dry-run succeeds while the maintenance lock is held
  and creates no notes, journals, cache/state files, recovery directories, or commits.
  Check the whole fixture/state tree, not only Markdown files.
- Prove a live lock failure and pre-sync failure leave gesture inputs untouched, return
  their stages, and keep JSON parseable. Reuse isolated merge/shell git fixtures without
  real-vault access or external sync.
- Expose a small test seam around planning/apply session creation. Use existing
  `ApplySession` hooks (`before_preflight`, `after_staging`, `before_replace`,
  `fail_staging`) and a deterministic clock/budget where needed. Prove a changed
  read-only input and membership change rebuild the entire batch and replace old
  reports, or fail at timeout. Zero timeout fails fast. No timing-based races.
- Prove partial apply never retries or replays the gesture, preserves safe write
  ordering and recovery evidence, and commits only applied paths. Cover commit and
  post-sync failures with accurate reports. Assert exactly one gesture commit and the
  `+N` batch subject on success, unchanged re-add creates none, and unrelated dirty
  paths remain untouched.
- Add command-level moving cancel and moving complete parity, including shared
  dependents across multiple sources. Compare all resulting Markdown bytes, all four
  relation arrays, and pull-in with one equivalent capture batch at a fixed
  clock/config. Cover a stayed dependent offered alongside moved dependents that are
  never offered; exercise omitted/none/all/numbered/keyed/mixed/invalid selections and
  preserve hidden-label behavior.
- Start from a reconciled scratch fixture, apply both moving effect families, assert
  MOVED and Depends-On changes, then show reconcile dry-run has no changes and repeating
  relate is unchanged. Include human moved/stayed/offer evidence, successor-label
  coverage, and mail-close preview/live refusal at the command boundary. Keep
  source-last write order and exact capture postimages.
- Verify help/completion registration and visible-label completion, including hidden
  labels excluded from suggestions but usable explicitly.

The previous integration review covered `c0f1db2a..c56a1203`: `8df1f580` fixed
moving-close final ordering/positions; `ca6cc4f1` and `48f51a6b` changed shared
task-child/anatomy authorities; `c72086cb`, `a1668b17`, and `ee2dd35e` changed clip
placement and additive capture preview rows; `b3967e9d` fixed default-fit output;
`d96ba06a` changed PDF diagnostics. The adapter already inherits the shared planner and
serializer, and MD9 does not require a new preview_rows field. Preserve these changes.
Review any newly landed commits before final acceptance and integrate actual conflicts
or duplicated logic as part of this work.

## 4. Run the acceptance gates

Run focused adapter/task-relate, affected capture relations and task-merge tests, plus
help/completion/docs-reference coverage. Then run **`just check`** and
**`just docs-check`**. Never run `just check-full` for this tale. Use `/sase_monitor`
before starting long commands; wait for the staging command to exit, finalize, and let
the monitor successor continue this same tale through closeout. Do not leave a running
unmanaged command at turn end.

If verification finds another epic-caused issue, finish it here. An unrelated failure
requires reproduction on the clean base and `/sase_new_task` triage; record its outcome
on bob-cli-sd.6.1, with the proposing bead identified. The old docs-contract mismatch
reference `bob-cli-hs` is context, not proof that any current failure is pre-existing. A
`just check-full` infrastructure issue is not remaining feature work.

## 5. Finish this epic's landing and its parent phase

This is the final step and must be performed by the tale coder. Do not defer it to the
original lander or wait for this tale's own commit/push/CI.

1. Re-read bob-cli-sd.6.1 and **every descendant and note**, including this tale if it
   is registered as a descendant. Verify all scoped work and linked plans are ready.
   Close any completed descendant tale normally before closing the epic; do not rely on
   a later finalizer to close a descendant that blocks the explicit epic close. Include
   the lander's no-follow-up triage and any new outcomes in the verification note.
2. Run `sase bead epic-symbols bob-cli-sd.6.1`. Resolve each entry by wiring it,
   reducing visibility, a justified non-test pragma, or deleting dead code; only re-key
   to a concrete still-open later bead that still needs the exemption.
3. Close normally:
   `sase bead close bob-cli-sd.6.1 --note "<verified locator safety, capture byte/JSON parity, lifecycle/failure tests, integration review, gate evidence, and follow-up outcomes>"`.
   If symbols block closing, finish their cleanup and retry. If descendants or named
   phases are unfinished, finish or reopen them. **Never use `--force` merely to succeed
   or to advance a successful nested landing.** A genuinely canceled/superseded outcome
   requires a deliberate reason and matching resolution, not a shortcut to completion.
4. Run `just symvision` if the recipe is available; otherwise explicitly record its
   absence. Use `/sase_repo` to open the plans repo before writing, and set
   `status: done` in **`plan:202612/task_relate.md`** (the concrete PLAN path returned
   by the bead under the opened repo). Read it through audited artifact access and use
   the opened workspace path, never a sibling checkout.
5. Run `sase bead read bob-cli-sd.6.1 -r "Need the parent link"` and
   `sase bead read bob-cli-sd.6 -r "Verify parent relate phase readiness"`. The linked
   parent is phase **bob-cli-sd.6**. Verify its lock/sync/retry/guarded write/commit,
   capture parity, picks, JSON/docs/completion scope is now complete. Resolve/re-key any
   `sase bead epic-symbols bob-cli-sd.6` entries, then close **only that phase** with
   `sase bead close bob-cli-sd.6 --note "<child epic completion and parent phase verification>"`.
   Leave containing epic **bob-cli-sd** and its plan
   `plan:202611/closing_labels_move_dependents.md` to its waiting land agent. If the
   parent has become incomplete or ambiguous, record the concrete blocker there and
   report it instead of forcing a close.
6. Finish through `/sase_final`, declaring all changed repositories (including plans)
   for commit. Report the completed epic/phase or any actual blocker.
