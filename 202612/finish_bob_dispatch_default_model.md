---
tier: tale
size: medium
title: Finish bob-cli-12w and launch Bob tasks on one configured default model
goal:
  New single-worker Bob dispatches and redos default to the configured model (Bryan's is
  @xlarge) unless the task's sase block controls model selection, and bob-cli-12w is
  returned and closed against landed commits.
bead: bob-cli-12w
proposed_by: bbugyi200.apollo.ke
proposed_with: claude/opus
create_time: 2026-12-22 09:58:52
status: wip
---

- **BEAD:**
  [bob-cli-12w](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-12w/README.md)

# Finish bob-cli-12w: launch Bob tasks on one configured default model

Sponsoring bead: `bob-cli-12w`. This plan replaces
`plan:202612/bob_dispatch_default_model.md`, which was approved earlier today.

## What remains, and what changed since that approval

**All of the implementation remains.** The first coder stopped before editing anything
because apollo was below the free-space floor that `sase repo open` enforces
(`workspace.repo_clone_min_free_bytes`, 21,474,836,480 bytes). There is no partial work
to recover.

The feature design below is the approved one, unchanged. Three things around it are new:

1. **The disk block should clear without anyone deleting anything.** SASE's hourly
   `managed_tmp_reap` job removes a dead launch's build directory two hours after its
   last write. One such directory
   (`cargo-targets/gh_bobs-org__bob-cli-ws12-261222_072041`) was last written at 07:35
   EST, so the 09:20 pass came 15 minutes too early. The next pass should free about 4.3
   GB. Apollo was about 0.4 GB short at 09:55. So the coder waits and retries instead of
   giving up on the first refusal.
2. **Closing takes two turns.** Commits land only after a turn ends, and the finalizer
   can close a bead only from a commit in the primary repository, which this work never
   touches. So the coder commits first, and its follow-up closes the bead.
3. **Source claims need a quick recheck.** The planning turn hit the same disk floor and
   could not open sase-bob. The file and function names below come from the approved
   plan, which was reviewed against source this morning. `sase update -n` also shows
   sase-bob commits upstream that apollo's installed copy lacks. If the source
   disagrees, follow the source, keep the rule in "New rule", and report the difference.

## Problem

When a recipe leaves the model unspecified, sase-bob supplies only the bead _size_
(`large` when it plans, `medium` otherwise). SASE core turns that size into `@large` or
`@medium`. Bryan nearly always wants `@xlarge`, so he has to repeat `%m:@xlarge`.

## New rule

1. The task's `sase` block controls model selection when it supplies a `%m:<model>`
   directive or a model-setting macro. Keep SASE's existing conflict checks.
2. Otherwise the launch uses `bob_sase.dispatch.default_model`.
3. If that key is empty, the bead size picks the model, exactly as today.

Document one subtlety of rule 1. An alias-only directive such as `%m(medium=sonnet)`
suppresses the bead fallback. SASE resolves `llm_provider.default_model` with that
override in effect. Preserve the directive verbatim.

Size still determines whether the worker plans first.

## Why this is a small change

SASE core already implements the precedence, so **core needs no change**:

- `Project.create(..., model=...)` accepts a model on task beads, and the
  `sase bead create --model` help calls it "the task-worker model".
- `task_model_directive_value(issue.model, size=issue.size)` in
  `src/sase/bead/work_prompt.py` prefers the bead's model over its size. Launches with
  no block use it through `render_task_prompt`.
- `compile_sase_block_task_prompt` in `src/sase/bead/work_sase_block.py` checks the
  block's model directive and macros before falling back to the same helper. Declared
  swarms branch earlier to `work_sase_swarm.py`, which ignores `issue.model`.

sase-bob never passes `model` when it drafts the bead. That is the gap to close.

## Step 0: Open the repositories

Open both with `/sase_repo`, back to back, before any other work:

- `gh:bobs-org/sase-bob`: the feature, its tests, and its docs
- `chezmoi`: Bryan's setting

If either open is refused for free space:

1. Start one `/sase_monitor` wait with weight 0 and a three-hour timeout, which spans at
   least two hourly cleanup passes. It polls once a minute until free space on `/home`
   exceeds 22,548,578,304 bytes (the floor plus 1 GiB, enough for both clones).
2. Its follow-up retries both opens at once and continues with this plan.
3. If the wait times out, stop. Note the free space on the bead and report it.

Do not delete files, run a cleanup with `--apply`, lower the floor, or edit another
checkout to get around the refusal. The size printed by `sase disk reap` is not reliable
here: it lists the same directory under two passes, so its 12.4 GB is really about 4.3.

bob-cli needs no change. It treats the block payload as opaque
(`decisions:task-owned-sase-blocks`, `decisions:machine-owns-agent-request`,
`decisions:capture-edits-sase-blocks`), and its docs make no claim about which model
runs. bob-plugins and bob-mac-capture are not involved.

## Step 1: Work in sase-bob

### Config key

In `src/bob_sase/config.py`, `default_config.yml`, and `config.schema.json`:

- Add `default_model: str = ""` to `DispatchConfig` and to `DISPATCH_KEYS`.
- `_read_dispatch` currently picks a coercer by "bool, else count". Give string keys
  their own coercer, `_as_model`: strip the value, allow the empty string, and reject
  non-strings, inner whitespace, and `|` selectors. A bad value follows the existing
  rule: the key keeps its default and doctor names the problem.
- The schema entry is a string with default `""` and the same shape limits.
- The comment in `default_config.yml` must say that an alias has to be quoted
  (`"@xlarge"`), because a bare `@` is invalid YAML.

### Put the model on the bead

- `sase_api.py`: add `model: str = ""` to `BeadDraft` and pass `model=draft.model` to
  `project.create` in `draft_in_store`. Read it back through `BeadRecord.of` into
  `BeadRecord.model` (empty when absent). Keep request identity, block bytes, digests
  and adoption matching unchanged. Retrying a generation after a config change must
  reuse the original bead and its stored model.
- `draft.py`: `bead_draft`, `bead_redo_draft`, and `_bead_draft` take
  `default_model: str = ""`. `_bead_draft` stores it, except for `research` mode, where
  it stores `""` because a declared swarm chooses a model for each role.
- Pass `config.dispatch.default_model` from the two callers that lead to a launch:
  `Drafter._prepare_dispatch_draft` in `draft.py`, and the redo path in `reactions.py`.
- Leave the call in `claim.py` alone. `sase bob claim` records an agent that is already
  running on a model of its own.

The bead keeps the default even when its block names a model. Core still runs the
block's model, and the agent note records the model that actually ran.

### Show it

- `sase_block.py`: add `sets_model: bool = False` to `ResolvedSaseBlock`, filled from
  `analysis.sets_model`.
- `commands.py`, `sase bob preview`: add one text line and an additive JSON object,
  `"model": {"source": ..., "value": ...}`.

  | `source`  | First matching condition   | `value`          | Text line                 |
  | --------- | -------------------------- | ---------------- | ------------------------- |
  | `swarm`   | research dispatch          | `null`           | `models set by the swarm` |
  | `recipe`  | the analyzer flags a model | `null`           | `recipe controls model`   |
  | `default` | the config key is set      | the config value | `default model @xlarge`   |
  | `size`    | the config key is empty    | `@<size>`        | `model @medium (by size)` |

  Use `decision.facts` for the selected recipe. If analysis failed before deriving a
  mode, keep the refusal and omit the model prediction. Keep preview static. A model
  hidden inside a macro body such as `#m_opus` wins at launch even though preview shows
  the configured or size-based fallback. Explain this limit in the docs.

- `health.py`, `sase bob doctor`: when the key is set, check that the installed sase
  recognizes the value. Use a lazy helper in `sase_api.py` over core's
  `classify_model_value` binding and `model_validity_snapshot()` (see
  `src/sase/sdd/plan_model_validation.py` for the call shape). Report an unknown model
  as an error with core's message. If the binding is missing, report that the check
  could not run; never crash.

### Tests

- `test_config.py`: the default is empty, a custom value is read, bad values (number,
  inner whitespace, `|`) fall back with one issue, and the schema agrees. Update the
  pinned inert dispatch summary.
- In `test_draft.py` and `test_reactions.py`, verify that first drafts and redos use the
  current default. Change the default between generations. Confirm that recovery still
  adopts the original bead, research carries no model and an empty key stores `""`.
- In `test_claim.py`, set a nonempty default and verify that a claimed bead still
  carries no model.
- `test_sase_api.py`: reopen the store and assert the saved model. Retrying with a
  different default returns the same ID and original model. Teach
  `tests/fakes/fake_beads.py` the field.
- `test_preview_area_check.py`: all four `source` values and an early refusal.
- Cover a known alias, an unknown alias and a missing binding in `test_cli.py` for
  `sase bob doctor`.
- `tests/e2e/real_sase_blocks.py`: configure `"@small"` in the sandbox so the default
  differs from both size aliases and the existing `%m:@xlarge` fixture. Pass the stored
  `bead.model` into `_compile_proof` where it currently hardcodes `model=None`. The
  planning block must keep `#plan` and emit `%m:@small` exactly once. The explicit block
  must emit only `%m:@xlarge` even though its bead stores `@small`. For the existing
  plain `#agent` control, use `render_task_prompt` with its stored model and size and
  assert one `%m:@small`. The block compiler requires a nonempty block.

### Docs

- `docs/dispatch.md`: add the key to the config example and table. State the three-step
  rule once, and correct the passages on derived size and bead creation so they no
  longer imply that size picks the model when a default is set.
- `docs/commands.md`: the new `preview` field and the doctor check.

## Step 2: Work in chezmoi

In `home/dot_config/sase/sase.yml`, the config shared by athena and apollo, add this
under the existing `bob_sase:` block:

```yaml
# Default for Bob task workers. A %m:<model> in the task's sase block overrides it.
dispatch:
  default_model: "@xlarge"
```

The shared `bob_sase:` block has no `dispatch:` key today. Apollo's overlay sets only
`dispatch.enabled`, and SASE deep-merges the two, so the overlays stay as they are.

## Step 3: Verify

1. In sase-bob, run `sase tool run check` (lint, types, and the fake-bob tests).
2. Run `just e2e tests/e2e/test_real_sase_blocks.py` with the sandbox setup in
   `tests/e2e/README.md`. CI skips this suite. Preparing its checkouts may hit the same
   disk floor. If they cannot be prepared, say plainly that these cases did not run.
3. Parse the edited chezmoi YAML and confirm that `bob_sase.dispatch.default_model` is
   the string `@xlarge`.

## Step 4: Land, then close the bead

1. **Implementation turn.** Stage a weight-0 `/sase_monitor` that waits for sase-bob's
   CI on the new commit. Then submit `/sase_final` with a `commit` decision for sase-bob
   and for chezmoi, using `bead_action: "keep"` wherever the template asks for one. The
   host commits before the monitor starts, so the monitor must look up the commit SHA
   when it runs. The two commits can land in either order.
2. **Follow-up turn.** Confirm both commits are on their remote default branches and
   that sase-bob's CI passed. If CI failed because of this change, fix it and repeat. If
   the cause is unrelated, check with `/sase_new_task` and name it in the close note.
3. Record the return with the landed SHAs, then close:

   ```bash
   sase bead return bob-cli-12w -o done \
     -s 'Bob tasks now launch on bob_sase.dispatch.default_model (@xlarge) unless the sase block sets a model.' \
     -v 'After updating SASE and dotfiles: sase bob doctor passes, and sase bob preview --task <locator> on a plain #agent task prints "default model @xlarge".' \
     -e <sase-bob SHA> -e <chezmoi SHA>
   sase bead close bob-cli-12w --note "<what was verified, whether e2e ran, and which machines still need the rollout>"
   ```

Never record `done` or close the bead before both commits have landed. If only part of
the work lands, record `partial` and leave the bead open.

## After the bead closes: rollout by Bryan

The new default takes effect on a machine only once that machine is updated. On athena
and apollo, run `sase update` (it fast-forwards the editable sase-bob checkout) and
`chezmoi update -a --force`. The coder does not run these, because `sase update` moves
all of SASE while other agents are working.

Order does not matter. Until sase-bob updates, the old plugin ignores the new key, and
`sase bob doctor` reports a warning.

## Out of scope

- **Agents started later by an approved plan.** The coder for an approved tale, and the
  phases of an epic, still use the plan's own `size` or `model`. They launch from the
  plan, not from the Bob task.
- **Research swarms.** Each role keeps the model its macro declares.
- **Beads already drafted.** They keep their stored model or existing size fallback.
- **The disk report's double count.** It belongs to SASE, not to this bead.
