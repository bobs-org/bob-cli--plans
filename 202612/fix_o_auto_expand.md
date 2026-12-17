---
tier: tale
title: Fix %o tag auto-expansion on @route+id existing-task targets
goal:
  Unique-match `%o:` tag queries auto-expand on marker-only `@route+id` existing-task
  drafts with full unit, CLI, doc, and latency verification.
size: small
decisions:
  update_tag_expansion_decision:
    ask:
      Mark `decisions:task-tags-expand-unique-matches` superseded in part for
      existing-task tag expansion?
    default: true
    memory:
      - decisions:task-tags-expand-unique-matches
    corrects:
      reparse keeps the item's mode, adds no diagnostic, leaves no `task_tag` need, and
      names
    answer: true
proposed_by: bbugyi200.athena.1nq
proposed_with: agy/gemini-4-neon-xhigh
decided_by: reviewer
decided_via: tui
create_time: 2026-12-17 11:17:10
status: wip
---

# Fix `%o:` Tag Auto-Expansion on `@route+id` Existing-Task Targets

## Summary

Restore `capture-complete` `auto_apply` tag-name expansion when the `%o:` capture
directive targets an existing task with explicit marker-only `@route+id` syntax (the
`^fix-o-auto-expand` follow-up to `^fix-o-capture`).

This is a focused `bob-cli`-only fix (no `GRAMMAR_REVISION` or `schema_version` change,
no `bob-mac-capture` Swift changes, and no `Cargo.toml` / `CHANGELOG.md` edits).

## Governing Decisions

- `decisions:task-tags-expand-unique-matches` — defines catalog-wide unique-match
  auto-expansion, `peel`, `overtype`, row `accelerator`s, and the reparse proof in the
  `task_tag` completion context.
- `decisions:capture-tags-existing-tasks` — admits marker-only `@route+id %o:<tag>` as
  an existing-task tag edit (`EditorMode::TaskTag`, grammar 51) while keeping bare
  `@route+id` as Ensure Next (`EditorMode::TaskToggle`) and keeping completion catalog-
  and draft-shape-only.
- `decisions:capture-percent-o-tags-tasks` — defines the closed, ordered `%o:<tag>`
  catalog and agent/clock conflict groups.
- `decisions:mac-capture-is-a-thin-client` — Bob owns the `auto_apply` proof; Bob Mac
  Capture (`CaptureTypeExpansion.swift` and `CapturePanelModel.swift`) already applies
  Bob's `task_tag` `auto_apply`, `peel`, and `overtype` for grammar >= 50 without
  inspecting `parse.mode`, so no Swift changes are required.
- `decisions:capture-keystrokes-have-latency-budgets` — requires naming the touched
  keystroke lane, stating its cost delta, and checking capture bench performance.
- `decisions:bob-cli-releases-ride-a-daily-train` — non-breaking bug fix; do not mark
  with `!` and never edit `Cargo.toml` versions or `CHANGELOG.md`.

## Root Cause

1. When a draft is a marker-only explicit-plus target with its **first** partial or
   colon-typo tag token — such as `@bob+fix-o-auto-expand %o:a`,
   `@bob+fix-o-auto-expand %o:p`, `@bob+fix-o-auto-expand %o:h`,
   `@bob+fix-o-auto-expand %o:of`, `@bob+fix-o-auto-expand %o:agent_p`,
   `%o:h @bob+fix-o-auto-expand`, `@bob+fix-o-auto-expand %o;a`, or multi-target
   `@bob+a @bob+b %o:h` — `resolve_task_tag` in
   `src/native/capture_language/directive.rs` returns `Err(tag_not_configured)` (or
   `unknown_directive` for `%o;`), so `apply_line_task_directives` emits no
   `SpanKind::TaskTag` into `parent.spans` and pushes nothing to `seen.task_tags`.
2. In `src/native/capture_language/editor_parse.rs` (`parse_editor_item_inner`),
   `task_tags_only` requires `!seen.task_tags.is_empty() && parent_has_task_tag`, so
   `before_item.mode` falls through to `EditorMode::TaskToggle`.
3. In `src/native/capture_complete/auto_apply.rs::task_tag_lands`, splicing the expanded
   `%o:<tag>` replacement (e.g. `%o:agent`, `%o:agent_plan`, `%o:hide`) resolves the tag
   in the catalog, turning `task_tags_only` true and parsing `after_item.mode` as
   `EditorMode::TaskTag`.
4. `task_tag_lands` still checks `before_item.mode != after_item.mode` (written before
   grammar 51 added `EditorMode::TaskTag`), so `TaskToggle != TaskTag` fails the reparse
   proof and `decorate_task_tag` returns `None` (`auto_apply: null`). By contrast, a
   second tag on an already-tagged existing task (`@bob+id %o:agent %o:h`) starts and
   ends in `EditorMode::TaskTag`, so only the first tag (and post-expansion edits like
   `@bob+id %o:agent_p`) fails to expand.
5. Separately, `existing_task_tag_item_eligible` in `src/native/task_tag_policy.rs`
   returns `true` immediately when `item.mode == EditorMode::TaskTag` without checking
   forbidden spans or `item.targets` homogeneity, allowing a mixed multi-target draft
   that already carries one valid tag (such as `@bob+a @bob+b! %o:off %o:h`) to pass
   shape validation and emit `auto_apply` even though `@bob+b!` is an explicit toggle
   refused by strict capture.

## Design Choice

Fix the reparse proof in `auto_apply.rs` using the shared structural eligibility
predicate in `task_tag_policy.rs`, rather than changing `editor_parse.rs` to report
`EditorMode::TaskTag` for unresolved `%o:<partial>` tokens:

- `editor_parse.rs` intentionally keeps `EditorMode::TaskTag` aligned with resolved
  `CaptureKind::TaskTag` (`editor_agrees_with_execution_for_resolved_captures`), so
  leaving `capture-parse` modes intact avoids an unnecessary parse-contract shift.
- Even if unresolved `%o:a` reported `TaskTag`, the supported `%o;a` colon-typo
  expansion is parsed as `DirectiveOccurrence::Invalid` (not `DirectiveKind::TaskTag`),
  so `task_tag_lands` still needs to permit the guarded `TaskToggle -> TaskTag`
  transition.
- This mirrors `decorate_route_scope` in the same file (which already permits a proved
  mode transition) and shares one structural predicate with
  `task_tag_policy::reject_editor_shape`.

## Capture Lane Cost

- **Lane:** `capture-complete` (`task_tag` keystroke lane; Mac warm p95 budget
  `<= 50 ms`, matching the type/name menu keystroke budget in
  `decisions:capture-keystrokes-have-latency-budgets`).
- **Cost delta:** Zero vault reads and zero additional editor parses (`before_item` is
  supplied by `engine.rs`; `after_parse` already runs once per unique-match proposal).
  The new compatibility predicate performs only an `O(|spans| + |markers| + |targets|)`
  in-memory scan on the existing-task path with zero allocations.

## Implementation Plan

### 1. Share and Tighten Structural Eligibility (`src/native/task_tag_policy.rs`)

- Change `existing_task_tag_item_eligible` from private to
  `pub(crate) fn existing_task_tag_item_eligible(item: &EditorItemParse) -> bool`.
- Extract the shared forbidden-span / clean-item guard so it applies to **both**
  `EditorMode::TaskTag` and `EditorMode::TaskToggle`:
  - Reject when `item.route.is_none()`, `item.block_id.is_none()`, or any of
    `dependencies`, `blocked_tasks`, `relations` is non-empty.
  - Reject when `item.spans` contains any forbidden span kind
    (`TaskToggleExplicitToggle`, `Schedule`, `Priority`, `Snooze`, `Fresh`, `TaskType`,
    `Directive`, `PomodoroStart`, `PomodoroClose`, `Drawer`).
  - Reject when `!item.body.trim().is_empty()` or `!item.sub_bullets.is_empty()`.
  - When `item.mode == EditorMode::TaskTag`: also require
    `item.targets.iter().all(|target| target.mode == EditorMode::TaskTag)` (vacuously
    true for single-target items where `targets` is empty; rejects mixed multi-target
    runs like `@bob+a @bob+b! %o:off %o:h`).
  - When `item.mode == EditorMode::TaskToggle`: keep the explicit-plus
    `local_destination_markers` + `existing_target_tag_eligible` proof and also require
    `item.targets.iter().all(|target| target.mode == EditorMode::TaskToggle)`.
- Update the doc comment on `existing_task_tag_item_eligible` to note it backs both
  `reject_editor_shape` and `auto_apply::task_tag_lands`.

### 2. Allow the Guarded `TaskToggle -> TaskTag` Transition (`src/native/capture_complete/auto_apply.rs`)

- Add a helper:

  ```rust
  fn task_tag_mode_compatible(
      before_item: &EditorItemParse,
      after_item: &EditorItemParse,
  ) -> bool
  ```

  - When `before_item.mode == after_item.mode`: return `true`, except when
    `after_item.mode == EditorMode::TaskTag`, in which case require
    `crate::native::task_tag_policy::existing_task_tag_item_eligible(after_item)` so
    mixed multi-target runs cannot expand.
  - Otherwise, return
    `before_item.mode == EditorMode::TaskToggle && after_item.mode == EditorMode::TaskTag && crate::native::task_tag_policy::existing_task_tag_item_eligible(before_item) && crate::native::task_tag_policy::existing_task_tag_item_eligible(after_item)`.

- Replace `before_item.mode != after_item.mode` in `task_tag_lands` with
  `!task_tag_mode_compatible(before_item, after_item)`, keeping all existing checks
  (`gained_diagnostic`, `!after_item.needs.contains(&Need::TaskTag)`, and the
  `SpanKind::TaskTag` end-offset and target resolution proof).
- Update the doc comments on `decorate_task_tag` and `task_tag_lands` to describe both
  mode preservation and the guarded `TaskToggle -> TaskTag` existing-task transition.

### 3. Update Capture Contract Docs (`docs/capture.md`)

- In `docs/capture.md` under `#### Tag expansion {#tag-expansion}`, update the fourth
  reparse-proof bullet to state that reparsing with `%o:<tag>` keeps the item's mode (or
  transitions a marker-only explicit `@route+id` item from `task_toggle` to `task_tag`),
  adds no diagnostic, and names that tag.

### 4. Update Decision Record (Conditional on Memory Decision)

> [!decision] update_tag_expansion_decision Mark
> `sase/memory/decisions/task-tags-expand-unique-matches.md` superseded in part without
> editing its accepted body:
>
> - Set `metadata.status: superseded-in-part` and add
>   `superseded_by: [decisions:capture-tags-existing-tasks]`.
> - Append a single back-link paragraph at the bottom:
>   `Superseded in part by [[decisions:capture-tags-existing-tasks]]: on a marker-only explicit @route+id existing-task tag edit, expanding the first tag transitions the reparse mode from task_toggle to task_tag rather than keeping task_toggle.`
> - Run `sase memory init` to regenerate `AGENTS.md`, provider shims, and
>   `sase/memory/decisions.md`.
> - Run `just docs-gen` so `docs/develop/decisions.md` reflects the updated status and
>   back-link.

> [!decision] update_tag_expansion_decision = no Leave
> `sase/memory/decisions/task-tags-expand-unique-matches.md`, generated memory files,
> and `docs/develop/decisions.md` untouched.

### 5. Add Comprehensive Unit & Integration Tests

- **`src/native/task_tag_policy.rs` (`mod tests`):**
  - Test `existing_task_tag_item_eligible` on clean `TaskToggle` and `TaskTag`
    (single-target and multi-target) vs mixed multi-target (`@jobs+a @jobs+b! %o:off`,
    `@jobs+a @jobs+b#Notes`) and forbidden spans.
- **`src/native/capture_complete/tests/task_tags.rs`:**
  - Verify every seed-catalog unique match (`a`, `A`, `p`, `pl`, `r`, `of`, `h`, `HI`,
    `agent_p`, `agent_r`) expands on `@jobs+later %o:<query>` with expected
    `replacement`, `peel`, and `overtype`, and that applying the proposal parses cleanly
    in `EditorMode::TaskTag` with zero diagnostics and no `Need::TaskTag`.
  - Verify leading-edge (`%o:h @jobs+later`, `%o:h @café+über`), colon-typo
    (`@jobs+later %o;a` with peel `%o;`), multi-tag (`@jobs+later %o:off %o:h`,
    `@jobs+later %o:h %o:of`), multi-item (`Fix sink\n\n@jobs+later %o:h`), and
    multi-target run (`@jobs+a @jobs+b %o:h`) expansions all succeed.
  - Verify non-expansion guards on `@jobs+later`: exact names (`on`, `ON`, `agent`,
    `hide`) have `auto_apply: None` and `initial_selection: Some("none")`; ambiguous
    (`o`), empty (`%o:`, `%o`), mid-token caret (`@jobs+later %o:ag` at `len - 1`),
    duplicates (`@jobs+later %o:hide %o:h`), and group conflicts
    (`@jobs+later %o:on %o:of`, `@jobs+later %o:agent %o:p`) all stay `None`.
  - Verify ineligible existing-task shapes never emit `auto_apply`: colon links
    (`@jobs:later %o:h`), explicit toggle (`@jobs+later! %o:h`), body text
    (`@jobs+later note %o:h`), child bullets (`@jobs+later %o:h\n- child`), mixed
    directives/types/drawers (`%s1`, `#FIX`, `#Notes`), and mixed target runs
    (`@jobs+a @jobs+b! %o:h`, `@jobs+a @jobs+b! %o:off %o:h`).
  - Verify custom `capture.tags` configured accelerator and nested-tag segment expansion
    work on `@jobs+later %o:<query>`.
- **`tests/cli/capture/complete_directives.rs`:**
  - Assert `auto_apply` (`index`, `peel`, `overtype`) in CLI JSON output for
    `@jobs+later %o:a`, `@jobs+later %o:p`, `@jobs+later %o:agent_p`,
    `@jobs+later %o:h`, `%o:h @jobs+later`, and `@jobs+a @jobs+b %o:h`, and assert
    `auto_apply` is absent on `@jobs:later %o:h` and `@jobs+later! %o:h`.
  - In `tags_menu_refuses_agent_tags_while_an_agent_signs`, assert signed
    `@jobs+later %o:a` and `@jobs+later %o:p` omit `auto_apply`, while signed
    `@jobs+later %o:h` emits `auto_apply`.

## Verification

1. Run `just fix` to ensure formatting is clean.
2. Run `just check` (fmt, clippy, lib + CLI integration tests, scripts check).
3. Run `just docs-check` (validates `docs/capture.md` and generated
   `docs/develop/decisions.md` if updated).
4. Verify capture keystroke lane latency per
   `decisions:capture-keystrokes-have-latency-budgets`: build release `bob` and run an
   A/B comparison with
   `BOB_DIR=~/bob scripts/dev/bench_capture --json -o complete-hash,complete-eq -b "$(command -v bob)" -b <release-bob>`
   plus warm timing of `capture-complete` on `@bob+fix-o-auto-expand %o:h` to confirm no
   regression against the `<= 50 ms` budget.
