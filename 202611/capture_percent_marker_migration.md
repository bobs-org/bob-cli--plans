---
tier: tale
title: Migrate capture schedule, snooze, and priority to percent directives
goal:
  Complete bob-cli-s3.2 with line-owned task directives, legacy teaching rewrites, and
  verified writer parity.
size: medium
proposed_by: bbugyi200.apollo.bob-cli-s3.2
proposed_with: codex/gpt-6-astra
bead: bob-cli-s3.2
create_time: 2026-11-29 15:42:52
status: wip
---

- **PARENT:**
  [202611/capture_percent_task_directives.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/capture_percent_task_directives.md)
- **BEAD:**
  [bob-cli-s3.2](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-s3/bob-cli-s3.2.md)

# Migrate capture schedule, snooze, and priority to line-owned `%` directives

Complete phase `bob-cli-s3.2` of `plan:202611/capture_percent_task_directives.md`. After
this change, `%s3 Buy milk @home`, `@home %p2 Buy milk`, and `Buy milk %z1530 @home`
write the same tasks their former trailing spellings wrote. The old spellings teach
their replacements through errors and inline rewrites. Grammar revision becomes 35; JSON
schema versions remain 1.

## Scope and evidence

The assigned phase is already in progress and has no prior-attempt notes. Prerequisite
`bob-cli-s3.1` landed as `4757d5084eaed3845e1986939c58c34f35203364`. It supplies
`DirectiveSpec`, `DirectiveScope`, registry-driven copy and completion, and the
corrected incomplete/unknown/duplicate handling. The current grammar is still 34,
`TerminalMarkers` still receives active `s:` / `$` / `z:` markers, and
`retired_priority_marker_diagnostic` still recommends `$` without a rewrite. Thus the
migration has not landed.

This is one bounded implementation: the downstream scheduling, priority rolling, and
snooze writers already consume semantic marker fields. Keep their behavior and task
postimages intact while changing the shared parse boundary and its callers. The broad
fixture migration is mechanical, with exceptions reviewed. No new child epic is needed.

Before implementing, re-read `bob-cli-s3.2` and its parent design through audited
commands and inspect current history to avoid repeating intervening work. Do not change
the bead status manually or reopen it. Only this assigned phase may close; never close
the parent epic or another ancestor. The plan handoff's own bookkeeping belongs to SASE.

Governing records: `decisions:capture-sigils-say-where-what-how`,
`decisions:capture-reserves-clock-tags`,
`decisions:capture-bullets-mirror-the-task-block`,
`decisions:task-log-entries-are-stamped-at-write`,
`decisions:mac-capture-is-a-thin-client`, and
`decisions:bob-cli-releases-ride-a-daily-train`. The approved parent epic explicitly
extends the `%` family. Preserve routes, authored child ownership, clock tags, existing
Schedule Log bytes, and Bob's authority over grammar.

The parent's final choices remain `upkeep_birth_stamps = count`,
`memory_glossary = yes`, and `memory_decision_records = yes`. They introduce no choice
in this phase. `%f`/`%f0`, grammar 36, richer directive menus, Mac UI, and the
handwritten documentation and authorized memory updates belong to the later parent
phases. Do not edit memory here or duplicate their work.

## Required grammar

| Directive     | Meaning                                                                   |
| ------------- | ------------------------------------------------------------------------- |
| `%s`, `%s<N>` | Existing schedule offset; bare means 1; 0 remains valid.                  |
| `%p`, `%p<N>` | Existing configured priority level; bare means 1.                         |
| `%z<when>`    | Existing same-day snooze value grammar; bare `%z` is `incomplete_snooze`. |

Task directives belong to the task written by their physical line, at either edge under
the existing `%c` transparency and protected-range rules. Leading and trailing routes
remain transparent; masking preserves original byte offsets. Lowercase only, escaped
`\%s3` is literal, and a non-edge `%s3` stays prose. Different lines do not share
defaults or duplicate state. Task directives must not pass through item-wide
`directive::resolve()` as item directives.

Malformed edge tokens refuse with shared teaching copy: `%s01` / `%p01` reject padding;
`%sx` / `%px` explain the required number; `%s:3`, `%p:2`, `%z:1530` offer `%s3`, `%p2`,
`%z1530` rewrites; `%p0` explains that P0 has no priority level and suggests dropping it
or using `%f0` for fresh Ready. That last suggestion is the parent contract even though
`%f0` lands in the next phase. Overflow must not silently become prose. `%S3` remains
unknown. Nonempty snooze time validation continues through the existing clock-aware
parser.

Two occurrences of a family on one line produce `duplicate_capture_marker` with the real
`%s` / `%p` / `%z` label and offending range, including opposite edges. `%s` plus `%p`
composes: explicit date wins, no random roll and no Schedule Log. Preserve every
existing snooze conflict with scheduling, priority, Pomodoro names, session operations
and `!`, plus its existing-task behavior. A child-line `%z` refuses with “`%z` snoozes
the item's task — put it on the first line”.

Retired forms are recognized only in their formerly valid trailing marker region,
including either side of a trailing route:

| Input                              | Diagnostic                | Replacement        |
| ---------------------------------- | ------------------------- | ------------------ |
| `s:<N>`                            | `retired_schedule_marker` | `%s<N>`            |
| `z:<when>` or `z:`                 | `retired_snooze_marker`   | `%z<when>` or `%z` |
| `$<N>` in configured range, or `$` | `retired_priority_marker` | `%p<N>` or `%p`    |
| Formerly retired `p:<N>`           | `retired_priority_marker` | `%p<N>`            |

Every retirement gets a `DiagnosticRewrite`, not an alias or a valid mutation. With
known configuration, `$0`, above-range `$50`, and `$19.99` are literal prose; `\$` /
`\$2` keep their escape behavior for the covered range. If the level count is
unavailable, including `routing_off()` and invalid configuration, bare `$` and every
digits-only `$` token refuse conservatively. Leading `s:1`, mid-line `z:`, and bare `s:`
retain their previous prose behavior.

## Implementation

1. Extend `src/native/capture_language/directive.rs` with the three Task registry
   entries and typed payloads. Keep this module the sole recognizer of `%` spellings,
   shared refusal copy, malformed corrections, duplicate labels, and semantic span
   kinds. Resolve item directives separately from task occurrences. Add a shared
   per-line projection of occurrences to `TerminalMarkers`, original spans and
   diagnostics. Preserve source-line identity through masking; do not translate new
   tokens into synthetic legacy text or add a second `%` lexer in `markers.rs`.

2. Carry that line projection through strict and editor parsing before marker validation
   or task-kind selection, so existing checks see the values normally extracted from
   trailing markers. Main seams are `item.rs`'s masked singleton, list and target-run
   paths, `line.rs::resolve_line`, `target_runs.rs`, `capture/sections.rs`, and
   `editor_parse.rs`'s masked singleton/list paths. Merge semantic values at the
   line-resolution boundary, not only onto the final parent item. Audit early
   notebook/record/reference claims, non-task refusals, template expansion, forced
   routes, marker-only lines, authored requirements and drawers so masking cannot
   silently discard a task directive. Reuse existing kind and conflict validators.
   Parent-line directives must not leak into child task rows; child directives must not
   configure their parent.

3. Add optional configured priority-level count to `CaptureParseOptions` and
   `EditorParseOptions` in `model.rs`. Thread the invocation's loaded config into
   production construction sites in `capture/plan.rs`, `capture_parse.rs`,
   `capture_complete/engine.rs`, template and other editor helpers. Update every
   constructor; unavailable policy is explicit `None`, not an assumed default. Use the
   same count in ordinary and target-run legacy extraction and completion
   classification. Keep priority value validation in the existing writer path.

4. Generalize the existing retired-priority record/diagnostic machinery in `model.rs`,
   `markers.rs`, `target_runs.rs`, and `editor_classify.rs` for all retirement families.
   Legacy extraction detects refusals only; it no longer assigns active
   schedule/priority/snooze fields. Produce the same code, message and exact original
   token range on strict/editor paths, with quick fixes through the existing
   `DiagnosticRewrite` contract. Audit other old marker probes in dependencies, target
   selection and completion for consistent selective `$` behavior. Keep bank currency
   independent of capture marker recognition.

5. In `editor_parse.rs`, emit `schedule`, `priority`, and `snooze` spans for task
   occurrences; reserve `SpanKind::Directive` for item directives. Adjust `SeenMarkers`
   and metadata attachment to detect per-line duplicates across both edges without
   reporting the same duplicate twice or conflating separate lines.

6. Preserve the existing snooze picker during the migration. In
   `capture_language/completion.rs`, dispatch a lexer-claimed `%z<partial>` to
   `CompletionContext::Snooze` before the generic directive-name query. Derive the query
   from the value but make the replacement cover the whole token. Adapt
   `capture_complete/engine.rs`, its candidate mapping, and the shell adapter so
   accepted rows insert `%z<HHMM>` with no trailing space; preserve event/relative/
   used-time ordering and filtering. The old `z:` completion field disappears. Do not
   build the later phase's two-stage `%s`/`%p`/`%f` menus or additive menu metadata
   here. Existing item-menu order and behavior remain intact.

7. Sweep user-facing source copy and comments for the former spellings, including
   `capture/cli.rs`, `plan_budget`, `snooze/when.rs`, `capture_language/snooze.rs`, and
   `pomodoro_*` refusals. Registry-owned functions supply capture teaching copy to all
   consumers. Old syntax remains only where needed to recognize, describe or test
   retirement. Bump `GRAMMAR_REVISION` to 35 in `capture_language/mod.rs` and document
   this exact migration there. Read the `docs.md` memory and run `just docs-gen` for
   changed CLI help and generated references. Leave Cargo versions and CHANGELOG
   unchanged.

8. Use `/sase_repo` to open `bob-plugins`, then read its `AGENTS.md`. Change
   `plugins/bob-navigation-hotkeys/src/743-snooze-card-model.js` to the same “same-day
   only — Schedule (%s) defers to another day” Rust copy. Update its assertions and run
   `npm run build` to regenerate the committed entrypoint; never hand-edit `main.js`.
   Verify the plugin and run `bob plugins sync` from that opened checkout. Follow its
   deployment-protection instructions if sync refuses, without forcing an overwrite.
   Include that repo in finalization.

## Verification

Migrate valid old-syntax inputs in `tests/` and in-source tests, retaining exact
expected task/vault postimages, Schedule Log timestamps and fixed-seed rolled dates.
Review each candidate rather than replacing all dollar/colon strings: keep bank
currency, deliberate literal prose and explicit retirement tests. Update only
grammar-dependent diagnostics, source spans, completion replacements, help goldens and
grammar-version expectations where output legitimately changes. Useful inventories are
`rg -n -F -e 's:<N>' -e '$<N>' -e 'z:<' -e '(s:)' src` and
`rg -n ' s:[0-9]| z:[0-9+]| \$[0-9]?' tests src`.

Add focused strict/editor/CLI regressions in the existing capture-language tests,
`tests/cli/capture/priority.rs`, `snooze.rs`, `parse_snooze.rs`, `sections.rs`, and
`capture_complete/tests/snooze.rs`, covering:

- Both edges and both sides of a route, mixed item/task directives, UTF-8 offsets,
  protected code/links, escapes, lowercase-only grammar, defaults and `%s0`.
- All malformed forms, overflow, same-family duplicates in either order and on opposite
  edges, and no duplicate for the same family on separate task lines.
- Retirement codes and whole-token rewrites, `p:` teaching `%p` directly, config bounds
  including non-default level counts, unknown/invalid config, `$0`, `$50`, `$19.99`,
  escaped dollars, and leading/mid-line legacy prose.
- Per-line list/project/section task behavior, unchanged non-task restrictions, `%z`
  child refusal, existing-task snooze, and the full existing snooze conflict matrix.
  `%s` plus `%p` retains its explicit date and omits the roll/log.
- `%z`, `%z15`, and relative queries opening the time picker with full-token
  replacements, UTF-8-safe ranges and no trailing space, including shell output.
- Semantic span kinds, schema 1, grammar 35, strict/editor/dry-run agreement, and failed
  batches/dry runs leaving vault files unchanged.

Run focused tests while developing, then the required complete `just check` and
`just docs-check`. In the linked plugin checkout run `npm run build:check`, `npm test`,
`npm run docs:check`, and the required sync. The snooze-specific regressions include
`scripts/test-navigation-snooze-card.cjs` and
`scripts/test-snooze-model-twin-copies.cjs`. Use `/sase_monitor` for long commands and
await the staging command's own exit before ending a turn.

If a failure is suspected to predate this work, reproduce it on the clean base using the
authorized repository workflow. An identical clean-base failure is recorded on this
phase as `PROPOSED FOLLOW-UP: ...`, citing an existing task when known, and does not
keep the finished phase open. Never create follow-up beads.

## Completion

Review the diff for unintended task-output changes and residual active teaching of old
syntax. Record checks, parity evidence and deployment outcome. Run
`sase bead epic-symbols bob-cli-s3.2` immediately before closing; planning found none,
but resolve any new entries or re-key them to a still-open owner. Close only
`bob-cli-s3.2` with `sase bead close bob-cli-s3.2 --note "<verified evidence>"` after
the scope is complete. Finalize all changed repos through `/sase_final`, using
`feat(capture)!:` for the bob-cli migration and an appropriate plugin commit message.
Never close `bob-cli-s3` or another ancestor.
