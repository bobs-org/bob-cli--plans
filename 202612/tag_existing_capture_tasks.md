---
tier: tale
title: Tag existing tasks with @route+id and %o:<tag>
goal:
  Let the capture menu, preview and commit tag an explicitly selected open task while
  preserving its status, links and other content.
size: medium
decisions:
  replace_group:
    ask:
      Should a requested agent or clock tag replace a different member already on the
      task?
    choices:
      refuse: Show the conflict and leave the whole capture unwritten
      replace:
        Show the swap in preview and apply the Task Card’s group replacement on submit
    default: refuse
    why:
      A request to add a tag should not silently change an existing agent request or
      clock choice.
    answer: refuse
  memory_existing_tags:
    ask:
      Record the plus-target exception and mark both earlier %o decisions partly
      superseded?
    memory:
      - decisions:capture-percent-o-writes-off
      - decisions:capture-percent-o-tags-tasks
      - decisions:capture-tags-existing-tasks
    default: true
    corrects: The new-task-only and existing-clock-tag clauses stand.
    answer: true
proposed_by: bbugyi200.athena.1ni
proposed_with: codex/gpt-6.3-astra
decided_by: reviewer
decided_via: tui
create_time: 2026-12-17 07:36:44
status: wip
---

# Tag an existing task from Capture with `@route+id %o:<tag>`

## What should work

The task `bob.md#^fix-o-capture` asks to target `@foo+bar` with `%o`. Its attachment
`img/20261217_072157.png` shows Bob Mac Capture failing to preview this exact draft
against an In Progress task. Use a disposable fixture for every write.

```text
@bob+ctrl-shift-p-to-space %o:agent_plan
```

When Bryan submits this draft, preview the change to the existing task and commit it
once. Only the tag should change in this fixture.

```diff
-- [/] #task Migrate keymap [fresh:: 2026-12-16] [created_at:: 2026-12-16T12:26] [created::2026-12-16] [id:: bob__ctrl-shift-p-to-space] ^ctrl-shift-p-to-space
+- [/] #task Migrate keymap [fresh:: 2026-12-16] [created_at:: 2026-12-16T12:26] #agent_plan [created::2026-12-16] [id:: bob__ctrl-shift-p-to-space] ^ctrl-shift-p-to-space
```

The same operation works with a leading directive, trailing whitespace, multiple
distinct tags at either edge in typed order and an adjacent run of plain `@route+id`
targets. Each target gets the same edits in the usual atomic batch. Use the full
configured catalog, including reserved tags and custom names, with case-insensitive
lookup and canonical spelling on insertion.

This is a **tag-only** operation. It needs neither task text nor an open Pomodoro. Keep
the checkbox, dates, prerequisites, links, task type, children and ledger intact. Never
create a task, note or day file, promote to Next, trigger inbox routing, or launch an
agent from the writer. The tag has its usual downstream meaning. Bare `@route+id` still
means Ensure Next. The separate `^auto-colon-after-o` task, changes to agent dispatch
and changes to Task Card controls are outside this fix.

## Why the draft fails

Reproduced with the installed CLI at `cfd8810` and traced in source at `8fa4f09c` (the
screenshot CLI). `capture-parse` reports `task_toggle` with tag spans and no diagnostic.
Both completion menus disable tagging. Strict `capture --dry-run --no-clip` returns
“task text is required” at either edge. Adding prose instead gets the existing
sub-bullet refusal.

In `src/native/capture_language/item.rs`, `resolve_sub_bullet_kind` excludes tag intents
from the empty-body Ensure Next branch and then falls through to `missing_text_error`.
The editor's toggle test ignores those intents. `task_tag_policy.rs` rejects existing
shapes, and `capture/plan.rs` splices tags into new-task body text. Removing a single
guard would risk a status change or a spurious note. One bob-cli worker can fix the
classification, writer, menus and tests together using the existing task-line editor and
transaction.

## Implementation

1. **Give the operation its own meaning.** In
   `capture_language/{model,item,editor_model,editor_parse}.rs` add a distinct
   existing-task tag kind and editor mode (wire `task_tag`). Use the existing parsed
   block ID, route and ordered `TaskTagIntent` values. Decide before the empty-text
   error and before either editor conversion to Ensure Next, including the empty
   requirement placeholder path. Keep route and ID spans recognizable to the current
   client and preserve byte ranges, local markers and `targets[]` through target-run
   masking and recombination. Retain `task_tag_sigil` and `task_tag` spans, hue,
   incomplete needs, malformed token rewrites and precise duplicate or group
   diagnostics. Classify a partial name such as `%o:p` consistently with its expansion
   so the same-mode proof works.

   Share a narrow eligibility check between strict parsing, editor and completion.
   Require explicit, resolved plain plus markers and only tag directives on their parent
   line. Preserve existing refusals for note text or children, drawers, `!` toggles,
   retypes, link/close and relationship gestures, other task directives, clipboard and
   forced task selectors. Give unsupported mixes an actionable diagnostic suggesting a
   separate tag item. Never discard a modifier or treat the tag as prose. Preserve
   notebook routing, raw edge-tag rules, new-task forms (including body-bearing colon
   forms), and every untagged operation. In `capture_shape.rs` and `task_tag_policy.rs`
   isolate this exception from generic existing shapes and the shared freshness policy.

2. **Make both menus agree.** In `capture_complete/{directives,task_tags,auto_apply}.rs`
   account for the probe removing the token at the caret. The first tag's probe can look
   like bare Ensure Next, while a sibling tag can leave the new mode. Recognize only
   eligible plus targets, checking all members. Enable the Stage 1 Tag row and valid
   TAGS replacements, preserving sibling conflicts and the signed-agent guard. Keep
   catalog-only ranking, whole-token replacement, accelerator, peel, overtype and
   reparse checks. Never inspect the stored task on menu keystrokes. Stored-line checks
   belong in preview and commit.

3. **Stage a guarded edit.** Split the new operation out of the new-task body splice in
   `capture/plan.rs::plan_capture_item_inner`. Dispatch after normal destination and
   option checks, before any toggle, dependency or child writer. Use a focused planner
   helper and the batch's catalog and task settings. Include the kind in
   `fanout_task_target` and existing identity validation. Resolve the exact ID via
   `note_tasks::scan` and `lookup_capture_task` on `CaptureBatchPlanner::read_existing`
   contents. Check `status_type.is_open()` explicitly. Reject missing, duplicate,
   non-task and closed targets. Use the current staged snapshot, including earlier
   items, and retain the transaction's stale-file check and all-or-nothing writes.

   Reuse `task_line_tags::{read,hide_owner,apply,TagEdit}` in `src/native` and its
   shared byte contract. Check protected occurrences and live group members, including
   deprecated off spellings. Never edit text inside code, links, embeds or fields.
   Respect project sync ownership of `#hide` on open project tasks and scheduled tasks
   in dated projects. Warn when adding `#hide` to Next or In Progress about skipping
   daily lane review. Keep `agent_tags::refuse_added_for_agent` on the final write set
   in `capture/mod.rs` for dry run and commit.

   Apply ordered additions to the resolved physical line once and stage only changed
   bytes. Preserve indentation, spacing, field order, unrelated tags, line endings and
   final newline state. Honor editor refusals. A tag already present by itself in its
   group is an idempotent success, as is a present ungrouped tag. Report unchanged
   targets honestly. Repeating a tag or specifying two members of one group **in the
   draft** still refuses under either choice.

> [!decision] replace_group = refuse Check existing group members before `TagEdit::add`,
> which otherwise swaps them. On a different agent or clock member, refuse with
> `tag_conflict`, name both tags and the target, and point to Task Card Tags for a swap.

> [!decision] replace_group = replace Use the existing Task Card group replacement
> semantics for stored members, including legacy clock aliases. Show removed and added
> spellings. Keep protected ranges, ownership checks and agent refusals in force.

4. **Report the real result.** Return `kind: task_tag` with the existing result
   envelope, target, block ID, useful summary text, `previous_task_line` and final
   `task_line`. Feed a tag-edit role and exact `TaskBlockRef` into
   `capture/task_blocks.rs` for the cumulative before/after preview. Keep `captures[]`,
   fanout metadata and `open_notes` accurate. Check human output in `capture/output.rs`,
   including a no-op. No fabricated child, created-task copy text, toggle direction,
   link or placement. The Mac's `CaptureModels.swift` decodes mode and kind as strings
   and already displays Bob's task blocks and TAGS rows. Exercise the generic result
   path and verify that the panel shows the changed task and no toggle action. No new
   Swift grammar or plugin writer.

5. **Publish the contract.** Use the next grammar revision (51 on this base) for the
   newly accepted form and changed parse mode, keeping `schema_version: 1`. Update
   current revision assertions and help in `capture_parse.rs`, `capture_complete/cli.rs`
   and `capture/cli.rs`. Update `docs/capture.md` (including clock, agent, marker-only,
   target-run, directive and menu wording), `docs/reference/capture-syntax.md` and
   `docs/reference/compatibility.md`. Preserve historical grammar entries. Show the
   example, conflicts and the difference from bare Ensure Next. Read docs memory first,
   use `just docs-gen` for generated references and inspect the diff. Mark the changed
   parse contract with `!` in the implementation commit. Leave versions and changelog to
   the train.

## Checks and acceptance

- Start with a failing end-to-end fixture in `tests/cli/capture/task_tags.rs`. Check the
  exact screenshot draft with and without the trailing space, the reversed order, an
  unlinked Ready task with no day file, and a Blocked task with open prerequisites.
  Assert exact bytes, dry-run immutability, preview matching commit, stable ID and no
  additional writes. Include an existing link and prove ledger bytes stay identical.
- Cover the eligible and refused shapes in the language and policy tests and
  `tests/cli/capture/{complete_directives,task_toggle,offclock,agent_tags}.rs`. With a
  user fixture and the default catalog, check `@foo+bar %`, `@foo+bar %o:`,
  `@foo+bar %o:p` → `@foo+bar %o:agent_plan`, exact-name Return, disabled rows, bare
  `%o` and escaped text. Exercise a custom catalog tag too. A signed agent must see
  disabled agent rows and `agent_request_refused` for a new agent request on preview and
  commit. Test with an isolated fixture signature, never against a real agent queue.
- Cover both tag groups under the selected policy, protected markup, case, multiple
  tags, repeated submission, CRLF, project-owned hide and lane warnings. Keep
  `tests/fixtures/task_line_tags/vectors.json` passing unchanged. In `multi_target.rs`
  and batch tests check duplicate aliases, per-target error context, earlier staged
  edits, and complete rollback for a bad later target or item. Exercise a
  changed-on-disk refusal. Run focused Rust tests, `cargo test --test cli capture::`,
  `just docs-check` and `just check`.
- Measure parse, directive/TAGS completion, expansion, settled dry run and first parse
  after commit. On athena, installed `cfd8810`, 2 warmups and 20 samples, local
  subprocess p50/p95 in ms were 8.26/9.04 for the screenshot parse, 8.59/9.11 for
  completion ending in `%o:p`, 7.02/9.26 for the failing preview, and 20.96/22.83 for
  the successful `@bob Example %o:off` control. The fast refusal measures only the error
  path. Record before/after release results with
  `scripts/dev/bench_capture -b BEFORE -b AFTER -o parse-plain,parse-typed,complete-plus,dry-run-routed,parse-after-commit`
  plus the direct probes above and a successful existing-task preview control. Follow
  `docs/develop/capture-performance.md` for warm Mac acceptance and signposts. Keep menu
  paint ≤50 ms, settled preview ≤150 ms, first parse ≤25 ms and one process per lane. No
  added vault-wide scans, per-row reparses or cache invalidation. A budget miss or >20%
  regression on comparable lanes blocks landing under the performance decision. Report
  any unverified Mac measurements explicitly.

## Governing decisions and memory

- `decisions:capture-percent-o-tags-tasks` and `decisions:capture-percent-o-writes-off`
  reopen specifically for a guarded existing-task edit. Keep catalog and spelling rules,
  `decisions:capture-reserves-clock-tags`,
  `decisions:capture-sigils-say-where-what-how`,
  `decisions:capture-task-directives-are-line-owned` and
  `decisions:capture-bullets-mirror-the-task-block`.
- Follow `decisions:task-card-tags-toggle-catalog`,
  `decisions:task-tags-expand-unique-matches`, `decisions:mac-capture-is-a-thin-client`
  and `decisions:capture-keystrokes-have-latency-budgets`.
- Preserve `decisions:task-lanes-are-sticky`,
  `decisions:capture-link-drops-blocking-deps`,
  `decisions:off-clock-follows-tag-then-note-default` and
  `decisions:off-clock-note-defaults-filter-by-task-type`. Ship under
  `decisions:bob-cli-releases-ride-a-daily-train`.

Use `/sase_memory_write` for the correction to the decisions web. The earlier tag
decision calls for a successor. Both annotations depend on that record.

> [!decision] memory_existing_tags Create `decisions:capture-tags-existing-tasks`
> recording the explicit plus-target exception, guarded edit, selected group policy,
> costs, alternatives, reopening conditions and evidence from this task and tests.
>
> Mark `decisions:capture-percent-o-tags-tasks` partly superseded only for the
> existing-task exception.
>
> Mark `decisions:capture-percent-o-writes-off` partly superseded for existing targets
> and describe the selected treatment of existing clock tags.

For each approved annotation, use `metadata.status: superseded-in-part`, append to
`superseded_by` preserving existing entries and add a short
`[[decisions:capture-tags-existing-tasks]]` back-link identifying the retired
restriction. Keep accepted bodies intact and avoid dangling links. Run
`sase memory init` for accepted changes and follow the skill's declined-change handling.
