---
tier: tale
size: medium
title: Finish and land bob-cli-s3 — the `%` task-directive gaps the land review found
goal:
  Close the last gaps in epic bob-cli-s3 and close it. Bare `%` shows the Task group on
  new-task drafts. The `%z` time picker works on new tasks. No user-facing copy, help
  text, or doc page still teaches `s:` / `z:` / `$` as live syntax or reports a stale
  grammar revision.
proposed_by: bbugyi200.apollo.bob-cli-s3.land
proposed_with: claude/opus
bead: bob-cli-s3
status: done
---

- **PARENT:**
  [202611/capture_percent_task_directives.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/capture_percent_task_directives.md)
- **BEAD:**
  [bob-cli-s3](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-s3/README.md)
- **AGENTS:**
  - [bbugyi200.apollo.bob-cli-s3.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-s3.land.md)
- **COMMITS:**
  - [84ee6ca](https://github.com/bobs-org/bob-cli--plans/commit/84ee6ca7de08c2c2ba28ffbfd9d06b717314b9d2)
    — docs(plans): mark bob-cli-s3 percent-directives epic done

# Plan: finish and land bob-cli-s3 (`%` task directives)

Epic `bob-cli-s3` (`plan:202611/capture_percent_task_directives.md`) has all six phases
closed. Its land review found the remaining work below. All of it was caused by the
epic, so it belongs to the epic, and this tale must close the epic itself at the end
(§6).

Governing decisions: `decisions:capture-task-directives-are-line-owned`,
`decisions:fresh-confirms-at-birth`, `decisions:capture-sigils-say-where-what-how`,
`decisions:mac-capture-is-a-thin-client`, `decisions:notebook-routes-write-notes`,
`decisions:bob-cli-releases-ride-a-daily-train`.

Ground rules:

- bob-cli only. Bob Mac Capture is a thin client, so the completion fixes below reach it
  with no Swift change.
- Do not edit bob-plugins. Its snooze-card twin
  (`plugins/bob-navigation-hotkeys/src/743-snooze-card-model.js:221`) already reads
  `same-day only — Schedule (%s) defers to another day`. The Rust side must match it.
- Never edit `Cargo.toml` versions or `CHANGELOG.md`. Use non-breaking `fix(capture)` /
  `docs(capture)` commit subjects: this is copy and completion repair, and grammar stays
  at revision 36.
- Never touch bank or currency `$` handling.

## 1. Stage 1 `%` menu hides the Task group on new-task drafts (bug)

**Repro.** Use a vault with the Tasks plugin `data.json` and an empty `BOB_CONFIG_FILE`.
Run `bob capture-complete -b <vault> -f json --cursor 10 -- 'Fix sink %'`. It returns
only `%c %n %t`. `'% Fix sink'` with `--cursor 1` and `'Fix sink @jobs %'` do the same.
Only existing-task drafts such as `@jobs:later %` list `%f %s %z %p`, and there most of
those rows are disabled. The plan (§5 Stage 1 and its visibility rule) requires every
Task row on items that create _or_ select a task.

**Root cause.** `stage_one_candidates` in `src/native/capture_complete/directives.rs`
gates the Task rows on `is_task_directive_target(item)`, using `request.item`. That item
was parsed with the bare `%` still in the draft, so its mode is
`EditorMode::Incomplete`. Existing-task drafts pass only because of their
`local_destination_markers` block-ID fallback.

**Fix.**

- Decide task-targetness on a probe of the item with the current `%…` token removed. Use
  the existing `candidate_item(request, "")` helper or an equivalent neutral probe, and
  keep the existing-task fallback.
- Non-task items must still omit the Task group from the bare-`%` listing: references
  and bare URLs, records, notebooks and notebook notes, `%n` notes, Pomodoro starts, and
  session operations. A typed task letter there still yields the disabled Stage 2 row.
- A draft that is only `%` has no item, so it may keep omitting the group.
- Keep the row order `%c %n %t [%l] %f %s %z %p`, `initial_selection: none`, the
  continuation cursors, and the disabled-reason sources (`task_directive_refusal`)
  unchanged.

**Tests.**

- Update `bare_percent_opens_ordered_directive_menu_with_no_initial_selection` in
  `src/native/capture_complete/tests/directives.rs`. It currently pins the wrong
  `["%c", "%n", "%t"]` for `Remember this %`. Expect the seven rows, with `group` `item`
  / `task`.
- Add a unit case proving at least one non-task item (for example a bare URL reference
  or a notebook note) still omits the Task group.
- In `tests/cli/capture/complete_directives.rs`, add a new-task case (`Fix sink %`, plus
  the leading form `% Fix sink`) with a priority config. Assert:
  - `%f`, `%s`, `%z`, and `%p` are enabled;
  - each enabled row has a `continuation.cursor` equal to its `cursor_after`, and
    `next_missing_field: false`;
  - shell completion lists them as `nospace` rows.

## 2. `%z` time picker is disabled on new-task drafts (bug)

**Repro.** Create the daily note `2026/20261130.md` and set
`BOB_NOW="2026-11-30 12:00:00"`. Then:

- `bob capture -n -- 'Fix sink %z1530'` succeeds ("snoozed until 15:30").
- `bob capture-complete ... -- 'Fix sink %z'` returns every time row disabled with
  `snooze needs one #task`.
- `'Fix sink %z15'` does the same.

Before the epic, the `z:` picker offered these times. The Stage 1 `%z` row is disabled
on new tasks for the same reason.

**Root cause.** `snooze_target_refusal` in `src/native/capture_complete/directives.rs`
returns `AddRefusal::NotTask` whenever the probed item has no `route` plus `block_id`.
It also tries to resolve an existing target even for a new task that carries its own
`^id`.

**Fix.**

- Run the existing-target guard only when the probed item selects an existing task: the
  existing-task modes the Stage 1 predicate already recognises, such as a solo
  `@route:id` / `^route:id` link or `TaskToggle`.
- For an item that creates a new task (`EditorMode::Task`, or `PomodoroTask` with a
  body), return no target refusal. Parse-level conflicts (`%s` / `%p` / `%f`, Pomodoro
  names, `!`, child-line `%z`) still arrive through `probe_refusal`, so completion still
  never offers what execution refuses.
- Keep the existing-task behaviour byte-identical: Blocked, Event, closed, and missing
  targets still disable with the planner's copy.

**Tests.** In `src/native/capture_complete/tests/snooze.rs`, add new-task cases for
`Fix sink %z` (enabled rows with `%z<HHMM>` full-token replacements and no trailing
space) and a typed `Fix sink %z15`. Add a past-time case that still disables, teaching
`%s1`. Keep the existing-task refusal tests green.

## 3. Finish the `migrate` copy sweep in source

1. `src/native/snooze/when.rs:78`: change
   `"same-day only — Schedule (s:) defers to another day"` to
   `"same-day only — Schedule (%s) defers to another day"`, matching the bob-plugins
   twin byte for byte. Update the module and doc comments at lines 11 and 56 (`s:`
   becomes `%s`). Update every test that pins the old copy;
   `rg -n 'Schedule \(s:\)' src tests` finds them, starting with
   `src/native/capture_complete/tests/snooze.rs:311`.
2. `src/native/capture/project_note.rs:2343` (`move_task_blocked_birth`): change both
   `` `s:{}` `` to `` `%s{}` ``, giving: "`%s3` starts … so it cannot take Ready task
   `^id` yet; drop `%s3` or move the task after it starts". Update any test that pins
   it, and add one if none exists, in the project-note move tests under
   `tests/cli/capture/`.
3. Notebook refusals in `src/native/capture_language/notebook.rs` (the
   `parse_schedule_token` / `parse_priority_token` parent-line scans near lines
   1776–1797 and 2526–2545). These still label the error `` `s:N` `` / `` `$N` ``, for
   example "notebook notes do not take `s:N`", which teaches a retired spelling as a
   marker.
   - Label the error with the typed token's current spelling through the shared helpers
     `markers::retired_schedule_replacement` / `markers::retired_priority_replacement`.
     `Keep @dev_tools s:3` then reads "notebook notes do not take `%s3`; …", the same
     copy `%s3` already gets.
   - Gate the `$` branch on
     `markers::retired_dollar_level(token, priority_level_count)`, threading the parse
     options' count. Above-range `$50`, `$0`, and `$19.99` then stay prose on notebook
     items exactly as on the task path. An unknown count still refuses every digits-only
     `$`.
   - Keep the codes `notebook_marker_unsupported` / `notebook_create_unsupported`.
   - In `src/native/capture_language/tests/notebook.rs`,
     `teaching_refusals_name_the_marker` has duplicate `%s3` / `%p2` lines left by the
     migration. Replace the duplicates with `Keep @dev s:3` / `Keep @dev $2` cases. Add
     a create-form twin near line 817, and a configured-count case showing
     `Keep $50 @dev` is prose.
4. Doc comments that describe old spellings as live syntax. Review each hit and update
   the ones that describe current behaviour; leave comments that describe the retirement
   handling itself. The known hits are:
   - `capture_language/snooze.rs` module and item docs (`z:<when>` intent);
   - `capture_complete/model.rs:1014` (the draft's `z:`);
   - `capture_schedule_log.rs:46` (`$<N>` capture);
   - `capture_language/dependencies.rs:1686-1687` and `:1741`;
   - `capture_language/tokens.rs:2540`, `:2663`, and `:2845`.

   Final sweep: `rg -n -F -e 's:<N>' -e '$<N>' -e 'z:<' -e '(s:)' -e '`s:' -e
   '`z:' src`, excluding bank and env-var `$` hits.

## 4. Finish the `docs` sweep and grammar-revision drift

Check each example with the binary before rewriting it. Use a scratch vault and
`BOB_NOW`, and run `bob capture -n` or `bob capture-parse`.

- Clap help still says `grammar: 32`: `src/native/capture_parse.rs:212` and
  `src/native/capture_complete/cli.rs:308`. Change both to `grammar: 36`, then run
  `just docs-gen` to regenerate `docs/reference/cli/capture-parse.md` and
  `capture-complete.md`.
- `grammar: 34` claims about the current revision: `docs/capture.md:1460`, `:9192`, and
  `:10824`, plus `docs/reference/json-outputs.md:47`. Change them to 36. Historical
  revision prose stays, for example the compatibility history and the decision record in
  `docs/develop/decisions.md`.
- `docs/capture.md:10825`: "bare `#`, `%`, or `z:`" becomes "… or `%z`".
- `docs/capture.md:4990`: `--2 s:1` becomes `--2 %s1`. This is verified: it is still an
  invalid shift.
- `docs/capture.md:6514-6518`: the ` :id` paragraph. Today both
  `- Draft memo :draft-memo %s2` and `- Draft memo %s2 :draft-memo` schedule the task
  and write `^draft-memo`, because `%s2` is a line-owned edge directive. This is
  verified on a `@jobs` list. Rewrite the example so it no longer claims the second
  order "leaves `%s2` as literal text".
- `docs/capture.md:6868` (`move_task_blocked_birth` row): quote the §3.2 copy verbatim
  with `%s3`.
- `docs/capture.md:6940` (MV8): `- ^a s:2` becomes `- ^a %s2`. Confirm it still yields a
  `move_bullet_*` diagnostic; if the outcome changed, state the true outcome.
- `docs/capture.md:7779`: `New outcome < @foo+f s:3` becomes `%s3`. This is verified:
  still `merge_in_extra_text`. Confirm the rewrite wording.
- `docs/task-dependencies.md:4956` and `:5034` (PDG4): `@route:id s:N` becomes
  `@route:id %s<N>`.
- `docs/snooze.md:310`: quote "Schedule (%s)".
- Final sweep:
  `rg -n -e ' s:[0-9<N]' -e ' z:[0-9<+]' -e '`z:`' -e '\(s:\)' -e 'grammar: 3[0-5]' docs --glob '!docs/reference/cli/**'`.
  Every remaining hit must be a retired-form row, historical prose, or bank/currency
  `$`.
- Mounted Mac pages (`docs/reference/mac-capture/…`) and their recorded Mac fixtures are
  pinned to older grammar revisions. Leave them alone.

## 5. Verify

Run `cargo fmt --all`, `just check`, and `just docs-check`. Do not run
`just check-full`.

The only failure you may accept in `just check` is the unrelated real-clock time-bomb
`native::meetings::tests::row_badge_decodes_without_a_journal_entry`. Task bead
`bob-cli-s7` tracks it; do not fix it here, and say so in the close note. If it is
already fixed on master, `just check` must be fully green. Any other failure is this
tale's to fix.

Spot-check each repro in §1 and §2 again against the rebuilt `bob`.

## 6. Close out epic bob-cli-s3 (final step)

Do this in the same turn as the final code. Never wait for this work's commit SHA, push,
or CI.

1. Run `sase bead epic-symbols bob-cli-s3`. For every listed `--epic-symbol` entry,
   resolve the symbol: wire it up, privatize it, add a non-test pragma, or delete it per
   the Symvision epic-whitelist policy. Re-key a Justfile line only to a still-open
   later bead that needs the exemption. The land review saw none, but re-check.
2. Run `sase bead close bob-cli-s3 --note "<verification>"`. The note must record:
   - all six phases verified against the source and commits 4757d508, 98d476cc,
     4904aca6, 6ddb94c9, 946d245c, and the bob-mac-capture and bob-plugins commits;
   - this tale's fixes (§1–§4);
   - the integration check: the concurrent 2fc3ee2d, af3ba67a, and f8538fee commits
     needed no change, and the item-start `\`→`%` alias now opens the full menu;
   - follow-up triage: the s3.4 and s3.5 PROPOSED FOLLOW-UPs were epic-caused and are
     fixed here (§3.1, §3.2), and `bob-cli-s7` was filed for the unrelated meetings
     test;
   - the `just check` result.

   Never use `--force` to make the close succeed. If the close is refused for leftover
   `--epic-symbol` entries, finish that cleanup and close again.

3. Run `just symvision` and confirm the whitelist is clean.
4. Set `status: done` in the frontmatter of the epic's plan file,
   `plan:202611/capture_percent_task_directives.md` (the PLAN path shown by
   `sase bead read bob-cli-s3`).
5. `bob-cli-s3` has no `parent_bead`, so the landing ends here.
