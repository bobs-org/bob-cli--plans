---
tier: tale
title: ⌘X shows completed tasks in the (( picker
goal:
  Pressing ⌘X in Bob Mac Capture's (( picker switches between open and completed tasks,
  keeping the filter, as it already does in the / picker.
size: medium
proposed_by: bbugyi200.apollo.in
proposed_with: claude/opus
create_time: 2026-12-12 11:29:16
status: wip
---

# ⌘X shows completed tasks in the `((` picker

## Goal

In Bob Mac Capture, pressing ⌘X while the `((` (Link to Task) picker is open switches
the list between open tasks and completed tasks, keeping the typed filter. It should
feel exactly like ⌘X already does in the `/` (Go To · Tasks) picker.

This completes `^cmd-x-capture` in `bob.md`: "Add `<cmd+x>` support for `((` capture
panel support to see done tasks!".

## What is wrong today

The recording attached to the task (`vid/20261212_102808.mp4`) shows it: Bryan types
`Mention ((footprint`, gets 21 fuzzy open matches, presses ⌘X three times, and nothing
happens.

- The picker asks bob for `--open-first`, so completed rows are left out of the
  snapshot. They load only when a filter matches **no** open task. Any weak open match
  therefore hides every done task, and there is no key to ask for them.
- The key router maps ⌘X to a scope toggle only for `/` and `//`. For `((` it returns
  nil, and the native Cut does nothing without a selection.
- bob already answers `capture-complete --closed-tasks` for `((`. But its rows come back
  in path/line order with no close date, so an unfiltered completed list would open on
  May's notes. The `/` picker's closed rows are newest first and carry `closed`.

Measured on the live vault with bob 0.8.0 on apollo (read-only, warm cache):

| `((` request                                |  Rows | Payload |        Time |
| ------------------------------------------- | ----: | ------: | ----------: |
| `--open-first` (what the picker opens with) |   626 |  290 KB | 0.16–0.20 s |
| `--closed-tasks` (what ⌘X will fetch)       | 5,594 | 2.80 MB | 0.19–0.21 s |

`--closed-tasks` for `((footprint` already finds four completed tasks, including
`sase.md ^ref-sase-footprint-two-machines`.

## Behavior

| Situation                              | Result                                                                                                                                                                     |
| -------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| ⌘X in an open `((` picker              | Completed tasks only (done and cancelled). Capsule reads **Link to Task · Completed**, footer reads `⌘X Show Open`.                                                        |
| ⌘X again                               | Back to open tasks. Capsule **Link to Task**, footer `⌘X Show Completed`.                                                                                                  |
| Filter                                 | Kept across the toggle. Selection is kept if the row survives, else the first row.                                                                                         |
| While loading                          | Current rows stay on screen, never blank. Status says `Loading completed tasks…`, then `Showing completed tasks, N tasks`. A second ⌘X wins over a slow first one.         |
| Completed rows                         | Newest close date first, undated last. The existing quiet capsule gains the date: `Done Oct 3`, `Cancelled Oct 3`, or bare `Done` / `Cancelled` when undated.              |
| Return on a completed row              | Same as today: inserts bob's `[[note#^id]]`. An ID-less row opens the Add block ID prompt with `--allow-closed`. An ID-less row in `done/` stays dimmed with bob's reason. |
| Escape from the Add block ID prompt    | Returns to the completed list with the filter intact.                                                                                                                      |
| Escape to the reopen chip, then reopen | Keeps the chosen scope.                                                                                                                                                    |
| A new `((`                             | Always starts on open tasks.                                                                                                                                               |
| Held ⌘X (key repeat)                   | Consumed, no flapping.                                                                                                                                                     |
| bob without `--closed-tasks`           | Picker stays open on open rows and shows **Update bob to show completed tasks**.                                                                                           |

As in `/`, ⌘X replaces native Cut only while this picker is open. Open scope is
otherwise unchanged, including today's automatic history load when a filter has no open
match.

## Governing decisions

- `decisions:mac-capture-is-a-thin-client`: bob owns which rows are completed, their
  order, and their dates. The app only requests, filters locally, and renders. bob-cli
  lands first.
- `decisions:capture-keystrokes-have-latency-budgets`: the fetch happens once per ⌘X,
  never per keystroke. Payloads without `--closed-tasks` stay byte-identical, rows hold
  instead of blanking, and the index is built off the main actor as it is now. The lane
  to bench is `complete-wikilink-task`.
- `decisions:bob-cli-releases-ride-a-daily-train`: no version or `CHANGELOG.md` edits.
  The JSON change is additive, so no `!` and no grammar revision bump.

## Part 1: bob-cli

1. **Order closed rows newest first.** In `src/native/capture_task_wikilinks.rs`
   `candidates`, when `closed_tasks` is set, order by match score, then `#hide` rows
   last, then newest close date, undated last, then note path and line. Use
   `DependencyTask.closed_on`, which discovery already caches. Share one close-date key
   with the `/` picker by moving `closed_goto_order_key` out of
   `capture_complete/candidates.rs` into `capture_dependency_tasks.rs`; `/` output must
   not change. The membership rule stays `is_closed_or_archived`, so open-first and
   closed rows still add up to the whole catalog.
2. **Send the date.** Add `closed: Option<String>` to `WikilinkTaskCandidate`, omitted
   when none, and fill it only for `--closed-tasks`. The documented promise that the
   flagless response's bytes are unchanged must keep holding, and `--open-first` must
   not change either. `--links-only --task-links --closed-tasks` shares this builder and
   gets the same rows.
3. **Human output.** Show `· closed DATE` in `wikilink_task_line`, as the `/` rows do.
4. **Docs.** Update the `((` contract in `docs/capture.md` and the `capture-complete`
   help in `capture_complete/cli.rs`, then run `just docs-gen`. Say that
   `--closed-tasks` rows for `((` are newest first with an optional `closed`.
5. **Tests** in `tests/cli/capture/complete_wikilink_task.rs`, using dated, undated,
   cancelled, hidden, and `done/` rows:
   - closed-only membership, order, and `closed` values;
   - a query ranks by score first, then date;
   - the flagless and `--open-first` responses carry no `closed` and keep their order;
   - human output shows the date;
   - existing `/` closed tests pass unmodified.

`&` and `~` closed-row ordering is untouched.

## Part 2: bob-mac-capture

Reuse the tested `/` scope machinery rather than adding a second copy of it.

1. **Name the shared pieces for what they now do.** Rename `CaptureTaskGotoScopeState`
   to `CaptureClosedTaskScopeState`, the model's `gotoClosedTasksState` to
   `closedTaskScopeState`, and `toggleGotoClosedTasks` (method and key command) to
   `togglePickerClosedTasks`. Add `CapturePickerSource.supportsClosedTaskScope`, true
   for `.taskGoto` and `.wikilinkTask`.
2. **Key routing.** Add `pickerSourceIsWikilinkTask` to `CaptureKeyRoutingContext`, fill
   it in `CapturePanelController`, and route ⌘X for either source. Key repeats are
   consumed. Every other picker keeps native Cut.
3. **Fetch and apply** (`CapturePanelModel.swift`). Give the `/` toggle, fetch,
   staleness, failure, and apply functions the session's `source`, and branch only where
   `((` really differs:
   - request cursor is `range.start + 2`, where bob sees an empty query and returns the
     full pool;
   - expected context is `wikilink_task`;
   - the open-scope request passes `openFirst: true` and keeps `omittedClosedTasks`;
   - check only that the response's `replacement.start` matches, because bob's unclosed
     `((` end depends on the caret. This is the rule the existing `((` refetch uses;
   - reuse the session's exact source value, so its marker and trigger-removal ranges
     survive.
4. **Keep the automatic history load from fighting the toggle.**
   `loadClosedTaskHistoryIfNeeded` re-presents the picker as open scope, so a late reply
   could overwrite the completed list or drop a pending toggle. Toggling cancels that
   task. The loader must also not start, and must drop its reply, when the picker is on
   completed scope or a scope request is pending.
5. **Session round trips.** Carry the scope through `presentPicker`,
   `pickerIndexRequest`, `cancelPicker`, `cancelTaskIDPrompt`, and the preview
   installers. In `openPickerFromChip`, send `((` down the same path as `/`: show the
   chip's rows at once, then refetch the desired scope. Keep seeding the filter from
   bob's `query`. This also stops `((` reopen from fetching the full 3 MB list and
   mixing done rows into open scope. Make the "could not refresh" status name the scope
   that was requested.
6. **Presentation** (`WikilinkTaskPickerPresentation.swift`,
   `CapturePickerPresentation.swift`). Pass `includesClosedTasks` into
   `WikilinkTaskPickerIndex` for the empty states ("No completed tasks", "completed
   tasks"). Build the dated capsule from the decoded `closed` with the existing date
   formatter, and add the close date to the row's VoiceOver label. Extend the scope
   caption, footer hints, and hints accessibility label. At narrow widths the footer
   still drops `⌃↩` first.
7. **Fixtures.** Add `wikilink-task-complete-closed.json`, generated from the Part 1
   build by extending `Scripts/generate-wikilink-task-parse-fixtures.sh`, not written by
   hand. Teach `Tests/Fixtures/fake-bob` to serve it for `((` with `--closed-tasks`, and
   let its existing delay/fail/unsupported markers apply to `((` drafts.
8. **Tests.**
   - Router: ⌘X toggles in `((`, a repeat is consumed, other pickers still get nil.
   - Panel, in `CaptureWikilinkTaskPanelTests`, mirroring the `/` matrix: toggle both
     ways keeps the filter; exact argv for each scope; second toggle beats a slow first;
     failure and unsupported bob keep the current rows; Escape, chip, and reopen keep
     the scope, including with a toggle pending; a fresh `((` starts open; accepting a
     completed row inserts bob's link; the Add block ID prompt returns to completed
     scope.
   - History load: a late automatic reply cannot replace completed scope or cancel a
     pending toggle, and the no-open-match load still works in open scope.
   - Presentation: caption, hints, accessibility text, empty states, dated and undated
     capsules, and bob order breaking score ties.
   - Design render: add a completed state at both widths in light and dark, and look at
     the PNGs.
9. **Docs.** Update `docs/wikilink-completion.md`, `docs/keyboard.md`,
   `docs/task-pickers.md` (its "only while the Go To picker is open" line), and the
   `--closed-tasks` row in `docs/protocol.md`. Also correct the `((` section's claim
   that an empty filter lists completed history: open-first stopped doing that.

## Verification

**bob-cli**

- `just check` and `just docs-check`.
- Before/after `scripts/dev/bench_capture -o complete-wikilink-task` against the live
  vault. Rows and bytes must match the old binary, and p95 must be within 20%. Also time
  `capture-complete --closed-tasks` for `((` before and after; the table above is the
  baseline.
- Read-only check on the live vault: `capture-complete -a -C -c 2 -f json -- '(('` leads
  with today's closed tasks.

**bob-mac-capture**, following its `AGENTS.md`

- `just portable-check`, on a tailnet host with Swift if needed.
- Scratch typecheck on the Mac if it is reachable.
- `Scripts/macos-ci-check` before landing, then watch the exact-SHA macOS run to green
  with `/sase_monitor`.
- `just docs-check`.

**Acceptance:** replay the recording. `Mention ((footprint`, then ⌘X, lists completed
footprint tasks with close dates; Return inserts the link; ⌘X before Return goes back to
the 21-ish open matches with `footprint` still typed. If no Mac session is available to
the agent, the hosted panel tests cover this and the final report says the live check is
owed.

Land bob-cli first. The app stays compatible with the current bob either way: the toggle
works, only without dates and newest-first order.

## Out of scope

- ⌘X in the `&`, `*`, `~`, and `~~` pickers. They keep native Cut.
- The Pull-In reason's `((` band. It already lists completed history, and ⌘X there must
  keep cutting text in the reason field.
- Giving block IDs to ID-less tasks in `done/`.
- Editing the vault. Bryan closes `^cmd-x-capture` himself.
