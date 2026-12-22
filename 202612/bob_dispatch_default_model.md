---
tier: tale
size: medium
title: Launch Bob tasks on one configured default model
goal:
  New single-worker Bob dispatches and redos default to the configured model (Bryan's is
  @xlarge) unless the task's sase block controls model selection.
proposed_by: bbugyi200.apollo.bob-cli-12w--review
proposed_with: codex/gpt-6.3-astra
bead: bob-cli-12w
create_time: 2026-12-22 09:32:09
status: wip
---

- **BEAD:**
  [bob-cli-12w](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-12w/README.md)

# Launch Bob tasks on one configured default model

Sponsoring bead: `bob-cli-12w`.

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

## Repositories

Open each with `/sase_repo` before reading or editing it:

- `gh:bobs-org/sase-bob`: the feature, its tests, and its docs
- `chezmoi`: Bryan's setting

bob-cli needs no change. It treats the block payload as opaque
(`decisions:task-owned-sase-blocks`, `decisions:machine-owns-agent-request`), and its
docs make no claim about which model runs. bob-plugins and bob-mac-capture are not
involved.

If `sase repo open` refuses because the host is under its free-space floor, stop and
report that. Do not edit another checkout instead.

## Work in sase-bob

### 1. Config key

In `src/bob_sase/config.py`, `default_config.yml`, and `config.schema.json`:

- Add `default_model: str = ""` to `DispatchConfig` and to `DISPATCH_KEYS`.
- `_read_dispatch` currently picks a coercer by "bool, else count". Give string keys
  their own coercer, `_as_model`: strip the value, allow the empty string, and reject
  non-strings, inner whitespace, and `|` selectors. A bad value follows the existing
  rule: the key keeps its default and doctor names the problem.
- The schema entry is a string with default `""` and the same shape limits.
- The comment in `default_config.yml` must say that an alias has to be quoted
  (`"@xlarge"`), because a bare `@` is invalid YAML.

### 2. Put the model on the bead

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

### 3. Show it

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

### 4. Tests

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

### 5. Docs

- `docs/dispatch.md`: add the key to the config example and table. State the three-step
  rule once, and correct the passages on derived size and bead creation so they no
  longer imply that size picks the model when a default is set.
- `docs/commands.md`: the new `preview` field and the doctor check.

## Work in chezmoi

In `home/dot_config/sase/sase.yml`, the config shared by athena and apollo, add this
under `bob_sase:`:

```yaml
# Default for Bob task workers. A %m:<model> in the task's sase block overrides it.
dispatch:
  default_model: "@xlarge"
```

Each machine's overlay already sets only `dispatch.enabled`, and SASE deep-merges the
two, so the overlays stay as they are.

## Out of scope

- **Agents started later by an approved plan.** The coder for an approved tale, and the
  phases of an epic, still use the plan's own `size` or `model`. They launch from the
  plan, not from the Bob task.
- **Research swarms.** Each role keeps the model its macro declares.
- **Beads already drafted.** Keep their stored model or existing size fallback.

## Verification

1. In sase-bob, run `sase tool run check` (lint, types, and the fake-bob tests).
2. Run `just e2e tests/e2e/test_real_sase_blocks.py` with the sandbox setup in
   `tests/e2e/README.md`. CI skips this suite. If the e2e checkouts cannot be prepared,
   report that these cases did not run.
3. Parse the edited chezmoi YAML and confirm that `bob_sase.dispatch.default_model` is
   the string `@xlarge`.

## Rollout

The two commits can land in either order. The current sase-bob ignores unknown dispatch
keys at runtime and reports a warning in `sase bob doctor`. Its old JSON schema rejects
the new key until the plugin is updated.

After the commits land, each dispatch machine (athena and apollo) needs an updated
sase-bob checkout and `chezmoi update -a --force`. Then `sase bob doctor` should accept
the model, and `sase bob preview --task <locator>` on a routable plain `#agent` task
without a block should print `default model @xlarge`.

After implementation and verification, the coding agent records
`sase bead return bob-cli-12w` with a landed commit as evidence and the preview check
above as the verify line. Say which machines, if any, still need rollout. Then run
`sase bead close bob-cli-12w --note "<what was verified>"`.
