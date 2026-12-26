---
tier: tale
title: Pulling a task into Today confirms it for the day
goal:
  "Whenever Bryan pulls a task into today's daily note, the task gets `[fresh:: today]`,
  so it stays out of the `]s` walk for the rest of that day however he later parks,
  drops, or unlinks it."
size: medium
decisions:
  snooze_confirms:
    ask: Should snoozing a Next or WIP task until later today confirm it too?
    default: true
    why:
      A snooze also puts the task in today's daily note, and a Ready task already gets
      the stamp
    answer: true
  memory_today_record:
    ask: Record the Today link rule as a new decision?
    memory:
      - decisions
    default: false
    answer: false
  memory_freshness_term:
    ask:
      Correct Task Freshness and Successor Offer so both include newly created tasks
      linked to Today?
    memory:
      - glossary:task-freshness
      - glossary:successor-offer
    default: true
    corrects:
      a new task is stamped at birth only by capture's `%f` / `%f0` and by a new-task
      `%z` snooze
    answer: true
proposed_by: bbugyi200.apollo.bob-cli-181--review
proposed_with: codex/gpt-6.3-astra
bead: bob-cli-181
decided_by: reviewer
decided_via: tui
create_time: 2026-12-26 14:14:23
status: wip
---

- **BEAD:**
  [bob-cli-181](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-181/README.md)

# Pulling a task into Today confirms it for the day

## What you get

Link an eligible task to Today once, and `]s` leaves it alone for the day. Parking with
`x*`, dropping with `x~1`, and unlinking all retain the stamp.

The original planner linked four tasks into a running session in a throwaway vault and
closed it with `x*`.

| Task when you typed `x*`                                   | After `x*` today          | Walks again today? | With this plan   |
| ---------------------------------------------------------- | ------------------------- | ------------------ | ---------------- |
| Captured with `@foo:bar`, then claimed by an agent (`[/]`) | no `fresh`                | **yes**            | stamped, no walk |
| Already WIP (`[/]`), last confirmed yesterday              | still yesterday's `fresh` | **yes**            | stamped, no walk |
| Already Next (`[*]`)                                       | stamped by `x*`           | no                 | no change        |
| Ready (`[ ]`)                                              | stamped when linked       | no                 | no change        |

Dropping all four with `x~1,2,3,4` also left the Next task due. Bare `x~` needs a
number.

Three limits apply.

- **The next review follows the lane interval.** Next and WIP default to one day
  (`decisions:review-walk-is-tiered`). A parked task can walk again tomorrow.
- **Recurring tasks and PRE/POST chores keep their own rules.** A live Today link can
  hide a due recurring task. Once the link leaves, it can walk again that day. Recurring
  tasks never get a stamp. Chores resolve by completion
  (`decisions:recurring-occurrences-walk-when-due`).
- **An agent that returns later that day does not bring the task back to `]s`.** `]a`
  shows it. This is already the rule (`decisions:review-walks-in-its-own-group`, claim
  4), but it will now cover more tasks. If you count on `]s` for same-day results, say
  so before approving.

## The rule

1. **A pull by hand confirms.** Stamp the eligible task as part of a successful explicit
   pull into today's open Pomodoros, even if the link already exists. Also count a link
   made while recording earlier work today with `x=` or linking and closing in one
   gesture with `=x`. Editing history or another day's ledger adds no confirmation.
   Today membership still comes only from live links
   (`decisions:today-is-read-from-the-ledger`).
2. **A link alone preserves the keep count.** For unchanged Next or WIP, keep
   `[keeps::]` and `[refresh::]`, clear `[unblocked::]`, and never increment a count,
   even if the link mints an ID or sets a type. This lets repeated pull-ins reach decay
   (`decisions:task-decay-is-one-ladder`,
   `decisions:unblocked-tasks-resurface-as-ticklers`). Lane changes, schedule
   retirement, dependency edits and managed Done successor picks keep their own resets
   (`decisions:unblocked-tasks-are-offered`, SO20).
3. **Working a task confirms it too.** On a human close, stamp a worked bare link even
   if the task was already `[/]`. This covers links typed by hand. A drop, completion or
   deferral alone neither grants nor erases this confirmation.
4. **Respect the link guard.** A refusal, a consumed request, or a Blocked task retained
   only in history adds no stamp. Neither does automatically raising its prerequisites.
   If capture safely drops local prerequisites and actually links the task, confirm it.
   Preserve Obsidian's own guard and the project and draft checks
   (`decisions:capture-link-drops-blocking-deps`,
   `decisions:projects-block-from-prj-line`,
   `decisions:subprojects-inherit-project-blocking`,
   `decisions:same-capture-dependencies`).
5. **Bob's own links never confirm.** No new stamps from sync, meeting placement, wake,
   reconcile or agent claims. Exclude tasks resident in canonical daily notes from the
   new writes. Preserve existing status-change stamps and Event Task clock handling
   (`decisions:event-task-links-close-by-the-clock`).
6. **Repeated confirmation is idempotent.** Skip a task write when the resulting bytes
   match. Unlink keeps the lane (`decisions:task-lanes-are-sticky`).

### Where I differ from the sanity check

I agree with bob-cli-180 on human links and preserving keep counts. The same rule also
covers project rows, same-draft picks, explicitly pulled carries, and work on hand-typed
links. Snooze has its own choice because it places a link in today's daily note outside
the open Pomodoros.

## Surfaces

| Surface                                                                                                    | Today                                          | Change                                                       |
| ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------- | ------------------------------------------------------------ |
| New `@note:id` including `#name`, `=` and `=x`                                                             | no link stamp at birth, close can stamp later  | stamp at link time                                           |
| Project ` :id` rows and picked new project tasks                                                           | no birth stamp                                 | stamp linked rows                                            |
| Note pull and selected merge target created in the same draft                                              | explicitly skipped                             | stamp selected links                                         |
| Existing `@note:id`, `^note:id`, toggle-on `@note+id!`, Ensure Next, start, `=x`, `x=` and `bob ref today` | unchanged lane and schedule can skip the stamp | also confirm Next and WIP                                    |
| Worked bare links on `x`, `x*` or Obsidian Pomodoro close                                                  | only `[ ]` or `[*]` → `[/]`                    | include existing `[/]`                                       |
| Obsidian Ctrl+Shift+Enter, `^^` and `((` linking into today                                                | only rewritten lines stamp                     | include Next and WIP and preserve counts on ID or type edits |
| Moving a dedicated link from history into today's open Pomodoro                                            | move can retype without stamping               | confirm the newly live task                                  |
| Requirement carry **and pull in** via `-p N` or key, or Close Card                                         | linked Next without a stamp                    | stamp the new linked task                                    |
| Snooze (`bob snooze add`, `%z`, Snooze Card)                                                               | only Ready → Next                              | also Next and WIP (`snooze_confirms`)                        |
| Managed Done successor picks and moves with `:`                                                            | already stamp                                  | preserve                                                     |
| Toggle-off, unlink, drop, complete, defer, wake, sync and reconcile                                        | no link confirmation                           | preserve                                                     |

Bob Mac Capture delegates the behavior to Bob
(`decisions:mac-capture-is-a-thin-client`). Only its mirrored requirement test data and
provenance need updating.

## Work in bob-cli

1. **Stamp helper.** `stamp_fresh_preserve_keeps` in `src/native/freshness/placement.rs`
   already does what rule 2 needs. It is documented as being for the seed only; update
   that comment. Add no second placement routine.
2. **Existing-task links.** In `plan_task_link`
   (`src/native/capture_task_toggle/task_update.rs`), keep the generic stamp when status
   or schedule changes. Otherwise use the keep-preserving stamp for `[*]` and `[/]`.
   Pass eligibility from the vault-relative task path, using
   `task_status_hooks::canonical_daily_date`. Apply the daily exclusion only to the new
   stamp. A recurring or closed refusal leaves the line alone. Check
   `capture/{task_toggle,ensure_next,pomodoro_link,pomodoro_close}.rs` and
   `bob ref today` for staging when only the stamp changes. Preserve status flags and
   "already Next" wording. Leave the `=x` history guard intact.
   `capture/pomodoro_past.rs` uses `ExplicitPast` for a new recording of work earlier
   today. Preserve that placement and its ban on relocating live links.
3. **Worked rows.** In `src/native/capture_pomodoro_close/linked_tasks.rs`,
   `apply_startable` returns early for `[/]`. Stamp that case with keeps preserved under
   the same daily exclusion. Preserve status, roles, JSON and the selection rules for
   embedded, deferred, completed and dropped rows
   (`decisions:close-selections-list-explicitly`).
4. **New linked tasks.** In `src/native/capture/plan.rs`, determine ordinary `:` link
   eligibility once before finalizing the root line. Reuse the date, dependency,
   inherited project and forward-block checks at placement. Stamp eligible births after
   all fields settle, before building the block, previews and any dependency copies.
   Handle the early `plan_pomodoro_close_task_item` return separately. Preserve its
   history behavior and stamp an eligible `=x` link even if the following close defers
   it. Never treat a blocked history entry as a live pull. Skip recurring stamps without
   failing capture. Preserve `%f` and `%f0`, which can turn `:` into an unlinked `^`,
   their JSON `fresh` / `fresh_lane` fields and human suffixes. Route `%z` through
   snooze.
5. **Project notes.** In `src/native/capture/project_note.rs` settle inherited blocking
   before passing eligible link rows and the date to the renderer in
   `src/native/capture_project_note.rs`. Exclude held rows, future or blocked projects,
   `^prj` and unpicked rows. Check picked project offers through the same-draft
   selection path.
6. **Note pull.** In `src/native/capture/note_pull.rs` remove the `!offer.is_new` stamp
   guard for selected placements. Keep creation flags for reporting. Apply rule 2 to
   unchanged Next and WIP picks, including a minted ID. Preserve the generic Ready
   promotion. Update NP2 and NP17.
7. **Merge offers.** In `src/native/capture/transfer.rs` remove the `task_was_created`
   exemption for `stamp_selected_target_fresh`. Use the normal selected-target write in
   `src/native/task_merge/plan.rs` for both `<` and its two-item `>` equivalent.
   Preserve birth metadata, blocked and unpicked results.
8. **Requirement pull-in.** In `src/native/task_complete/req_placement.rs`
   (`raise_to_next`, called through `capture/req_placement.rs`), use `input.today` to
   stamp the new task at successful placement, including when already Next. Keep the
   `[>]` stub, nested requirements, ordinary unlinked carries and failure paths free of
   this stamp (`decisions:task-reqs-are-met-with-their-task`).
9. **Snooze.** In `plan_add` in `src/native/snooze/plan.rs` keep the Ready path. For
   eligible Next and WIP adds, apply just the keep-preserving stamp. Running the full
   link planner could retire a schedule and write a Schedule Log. Preserve refusal
   checks and recompute `task_unchanged` from actual bytes.

> [!decision] snooze_confirms = no Skip the Next and WIP snooze change across both
> clients, including adapter, tests and fixture updates. Keep the documented Ready-only
> stamp.

## Work in bob-plugins

Open the repository with `/sase_repo` and edit `src/` fragments, never the generated
`main.js`.

1. **Target planner.** In block-id-prompt's `planTargetTaskUpdate`
   (`070-daily-and-activation-plans.js`), opt into an injected uncounted keep for Today
   links to Next or WIP with unchanged status and no removed future schedule.
   `lineRewritten` alone is misleading because minting an ID sets it. Apply to the final
   typed line. Include freshness-only diffs in `hasChanges`.
2. **Keep helper.** Use bob-ledger-tools'
   `api.freshness.keepLine(line, date, { counted: false })` alongside
   `getFreshnessStampLine`. If missing, skip the new stamp without falling back to a
   count-clearing stamp. Preserve existing availability checks, guarded writes and
   partial-failure reporting throughout.
3. **Today only.** In `120-plugin-pomodoro-links.js` check the destination
   `dailyFile.path` for Ctrl+Shift+Enter. In `129-plugin-task-wikilink-pomodoro.js`
   check the source daily note for sole-content `^^` and `((`. Compare with
   `todayDailyPath` and exclude canonical daily task targets in both. Leave general
   naming, prose, unlink and duplicate refusals alone.
4. **Worked rows.** In task-status-cycler's `170-plugin-pomodoro.js` handle already-WIP
   bare worked targets on Ctrl+Enter closing today's open session. Re-resolve and guard
   the keep-only write. The forced status path in `190-plugin-targets.js` rejects
   unchanged status. Keep that protection for unrelated actions. Mirror Rust's role and
   daily exclusions.
5. **Moves out of history.** In bob-navigation-hotkeys check the Ctrl+Shift+M bullet and
   whole-entry move paths (`650`/`651`). When a moved dedicated task link becomes live
   in today's open destination, confirm its resolved eligible target even if no type
   edit is needed. Combine with guarded task edits and preserve existing type and lane
   behavior. Skip struck links, renames, splits, live-to-live reshuffles and other
   dates.
6. **Requirement pull-in.** In task-status-cycler pass the existing stamp function
   through `198g-req-close-integration.js` and `planReqPullInLinks` to
   `reqPullInRaiseToNext` in `198e-req-close-pull-in.js`. Mirror Rust for the Close
   Card's explicit carry-and-pull choice.
7. **Snooze.** Pass the same optional keep through block-id-prompt's `174` snooze
   adapter and navigation's `738` single planner, `738a` batch option list, `686`/`686a`
   preview and commit paths, including the Snooze Card. Missing `keepLine` alone must
   not break an otherwise supported snooze.
8. **Review walk.** Linking a landed NEXT, PENDING or REVIEW row can now change its
   line. Confirm the walk still advances exactly once
   (`decisions:answering-advances-the-walk`).
9. Follow the repository's version, build and deployment steps for changed plugins,
   including `npm run build` and `bob plugins sync`.

`keepLine` already ships. No grammar, JSON schema or API version change is needed.

## Docs and memory

Use `/sase_memory_read` for `docs.md` before editing docs or help.

- Update `docs/freshness.md` §§1, 2a, 5 and 8 with the rule, the table below,
  `bob ref today` as a human link and the meter effect.
- Cover births, picks, link schedules, recording and closing in `docs/capture.md`, plus
  MI3/MI9 in `docs/task-merge.md`. Update `docs/task-dependencies.md` §12 for NP2, NP17,
  created project picks and the pulled-carry contract including §§12.25–26 and RV29–35.
  Align `docs/snooze.md` with the selected rule.
- Update the `@<route>:<block-id>` example in `bob capture --help` and run
  `just docs-gen`.
- In bob-plugins cover these gestures in `docs/block-id-prompt.md`,
  `docs/task-status-cycler.md` and `docs/bob-navigation-hotkeys.md`.

> [!decision] memory_today_record Add `decisions/today-links-confirm-tasks.md` with
> rules 1–6 and the approved snooze outcome. Explain the costs and why these
> alternatives fall short.
>
> - **Stamp in reconcile.** Automation never stamps, and it would confirm Bob's own
>   links.
> - **Have the walk skip tasks found in today's closed Pomodoros.** `x~1` and unlink
>   leave no link to read, and two engines would need the new rule.
> - **Clear the keep count on every link.** Daily pull-ins would never reach decay.
> - **Stamp only in `x*`.** `x~1` and unlink would still leave the task due.
>
> It reopens if Bryan wants a confirmed task back in `]s` when its agent returns.

> [!decision] memory_freshness_term In Task Freshness, add new tasks linked to Today to
> what stamps at birth. In Successor Offer, correct “while a task the same capture
> creates is never stamped.” Include tasks created and picked in one draft. An offer
> alone grants no stamp.

Use `/sase_memory_write` for accepted memory changes and republish with
`sase memory init`. Leave `decisions:fresh-confirms-at-birth` intact. Plain unlinked
capture still enters NEW unstamped, and `%f` / `%f0` remain explicit confirmations
(`decisions:ready-is-freshness-gated`).

## Tests

Use one set of fixtures with exact task before/after bytes, ledger effects and a fixed
date D. Keep the source in bob-cli and a byte-identical copy in bob-plugins verified
with `cmp`. Run both languages against the real freshness helpers. Test guard, date and
write behavior through actual callers, including distinct expected results where one
gesture toggles off and another ensures a link.

| ID   | Case                                                            | Expected                                                                  |
| ---- | --------------------------------------------------------------- | ------------------------------------------------------------------------- |
| TL1  | Link Ready with `[keeps:: 2]`                                   | `[*]`, `[fresh:: D]`, no `keeps` (as now)                                 |
| TL2  | Link Next with no stamp                                         | `[*]`, `[fresh:: D]`, no `keeps` added                                    |
| TL3  | Link WIP with yesterday's stamp and `[keeps:: 1]`               | `[/]`, `[fresh:: D] [keeps:: 1]`                                          |
| TL4  | Link Next already stamped D                                     | same bytes, no task-note write                                            |
| TL5  | Link recurring Next                                             | same bytes                                                                |
| TL6  | Link Next that retires a future schedule                        | generic stamp, no `keeps` (as now)                                        |
| TL7  | Project-blocked request consumed by the guard                   | no target stamp or new confirmation on raised prerequisites               |
| TL8  | Link an already-WIP Event Task in a canonical daily note        | no freshness edit, clock behavior intact                                  |
| TL9  | Link and retype a Next task                                     | new type, `[fresh:: D]`, count kept                                       |
| TL10 | Ensure an already-current link with an old stamp                | same ledger, `[fresh:: D]`. Toggle-off or refused duplicate adds no stamp |
| TL11 | Mint an ID while linking Next with keeps, refresh and unblocked | ID last, D once, keeps and refresh preserved, unblocked removed           |
| TL12 | Work a hand-typed WIP link on close                             | D, unchanged status and keep count, no extra log                          |

Exercise the following paths in addition to the shared cases.

- **Births.** Check dry-run and actual bytes for `@note:id` with a type and named
  Pomodoro, start, `=x` and `=x0`. Cover date, `&`, inherited and forward blockers, a
  recurring body, project rows, picks and held links. Keep
  `capture_new_tasks_carry_no_fresh` for ordinary unlinked capture and retain `%f` /
  `%f0` contract tests. Rewrite
  `capture_link_leaves_next_untouched_without_future_schedule`. Update other
  expectations only for confirmed tasks.
- **Picks.** Flip NP17 and the selected same-draft merge test in
  `tests/cli/capture/merge_in.rs`. Check both transfer spellings, unpicked negatives,
  NP2 with keeps, and SO20's independent reset.
- **Pulled carries.** Update `task_complete/tests/req_placement_tests.rs` and
  `tests/fixtures/req_close/{vectors.json,README.md}`, especially RV29–35 `notes_after`.
  Test mixed picks, ordinary `-k`, `-p all` (doesn't select requirements), nested stubs
  and failed placement. Exercise the Close Card. Copy the vectors to
  `scripts/fixtures/req_close/` in task-status-cycler and bob-navigation-hotkeys and to
  `Tests/Fixtures/req_close/` in bob-mac-capture (open via `/sase_repo`). Verify with
  `cmp`. Update `Tests/Fixtures/req_close-provenance.md` for the vector copy, preserving
  provenance of independently generated responses.
- **Work and history.** Check `x`, `x1`, `x*` and Obsidian close with a bare WIP link.
  Include `x~1`, `x!`, unlisted deferred links and embeds as controls. Distinguish
  `=x0`'s explicit link from a close alone. Record earlier work today with `x=`, check
  no relocation and preserve blocked history. Test history-to-open moves with and
  without a type edit against ordinary reshuffles.
- **Obsidian and automation.** Cover Ctrl+Shift+Enter, `^^` and `((`, yesterday and
  tomorrow, a missing `keepLine`, stale targets, and one walk advance on a landed link.
  Check meeting sync, reconcile, claim and wake add no stamp.
- **Snooze if approved.** Update `task_unchanged` tests and
  `tests/fixtures/snooze/vectors.json`. Mirror and compare in `scripts/fixtures/snooze/`
  of block-id-prompt, bob-ledger-tools, bob-navigation-hotkeys and task-status-cycler.
  Exercise the real stamper in single, counted and card preview/commit cases. Check
  unchanged schedules, no log, daily exclusions and same-day idempotence.

## Verification

1. **The reported case.** In a throwaway vault with Tasks statuses configured, repeat
   the four-task run including the agent claim. Assert each stamp before closing so the
   close cannot mask a missing link stamp. After `x*`, `bob freshness list` should show
   none of the four due. Repeat from clean fixtures with `x~1,2,3,4` and unlink. Check
   the same day in the plugin walk. With default lane intervals and no live links,
   advance `BOB_NOW` to tomorrow with its daily note present and confirm the four are
   due again.
2. **Speed.** Measure `scripts/dev/bench_capture` lanes `dry-run-link`, `dry-run-typed`
   and `dry-run-start` before and after. Respect the applicable budgets and the 20%
   regression limit (`decisions:capture-keystrokes-have-latency-budgets`).
3. **Gates.** Run `sase tool run check` in bob-cli through `/sase_monitor` and
   `just docs-check`. In bob-plugins run `npm ci` before building, `npm test` and
   `npm run docs:check`. For the Mac fixture run `just portable-check` and follow the
   Mac repository's CI instructions, including `Scripts/macos-ci-check --landed` via
   `/sase_monitor` after each push. Leave crate versions and changelog alone
   (`decisions:bob-cli-releases-ride-a-daily-train`).

## Known side effect

`✓ N today` uses `upkeep_today`. Stamped Next and WIP rows are excluded while in those
lanes. Finishing one today can add one to the count and affect an enabled daily budget.
Test both stages and repeated confirmation.

## Closing the bead

This work belongs to `bob-cli-181`. When all affected repositories are verified, record
the return and then close it. Never edit vault files by hand.

```bash
sase bead return bob-cli-181 -o done -s '<one line>' \
  -v 'Capture a task with @note:id, park it with x*, then press ]s: it should not walk today' \
  -e <commit SHA>
sase bead close bob-cli-181 --note "<what you verified>"
```
