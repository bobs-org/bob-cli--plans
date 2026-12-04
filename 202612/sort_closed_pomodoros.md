---
tier: tale
title: Keep closed Pomodoros in chronological order
goal:
  Every Bob write and every reconcile leaves a daily ledger's closed Pomodoro rows
  sorted by start time, so an auto-settled MEET never sits above earlier work.
size: medium
decisions:
  decision_record:
    ask: Add a decision record saying closed Pomodoros stay in start-time order?
    memory:
      - decisions:closed-pomodoros-stay-chronological
    default: false
    answer: false
proposed_by: bbugyi200.athena.1jy
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-04 09:04:58
status: wip
---

# Keep closed Pomodoros in chronological order

Bryan wants closed Pomodoro rows in a daily ledger to sort themselves by start time.
This matters most for MEET rows, because Bob closes those without a gesture.

## What went wrong on 2026-12-04

This is the vault history of `2026/20261204.md`:

- **08:17.** The ledger ends `… [x] (0700-0710) FIX`, then an open timed
  `- [ ] (**0755-0820** [t:: 25m]) — READ`, then open `() — WRITE` and `() — MEET`
  (holding `^swings`, `^zoo`, `^friberger-park`).
- **08:46.** Reconcile settles the ended off-clock `^swings` event into
  `- [x] (**0830-0845** [off:: 15m]) — MEET`. Settle's private `closed_insert_at` puts
  it after the last _completed_ row with an earlier start (FIX 0700-0710). READ was
  still open, so the MEET lands above it.
- **08:51.** `bob capture x` closes READ in place, so `[x] 0755-0820 READ` now sits
  under `[x] 0830-0845 MEET`.

Every inserting writer already places closed rows in time order: gcal sync and `x=`
record use `ledger_place::closed_insert_at`, and settle uses its own copy of that logic.
Closing a row in place, retiming a closed MEET
(`decisions:meet-filing-follows-google-until-edited`), and hand edits can all still
leave history out of order. Sorted insertion alone cannot repair an existing disorder;
`decisions:sync-sorts-event-task-links` rejected that same approach for Event Task
links.

## Governing decisions

- `decisions:ended-off-clock-events-settle` and
  `decisions:settled-events-fill-their-buffers`: reconcile creates closed MEETs with no
  gesture. This is the main source of disorder; their behavior stays as it is.
- `decisions:meet-filing-follows-google-until-edited`: sync can retime or move
  Bob-shaped closed MEETs. Reconcile's sort repairs any resulting disorder.
- `decisions:sync-sorts-event-task-links`: precedent for repairing order on every run
  instead of only at insertion. Its own Event Task link sort is unchanged.
- `decisions:gap-time-is-read-from-the-ledger`: readers already order rows by time,
  never by file order. Sorting changes only how the ledger looks; no metric changes.
- `decisions:capture-keystrokes-have-latency-budgets`: the new pass runs inside
  `capture --dry-run`, a keystroke lane, so its lane cost must be benched before and
  after.
- `decisions:bob-cli-releases-ride-a-daily-train`: do not edit the `Cargo.toml` version
  or `CHANGELOG.md`. Every JSON change here is additive, so nothing needs a `!` marker.

## The rule

In a canonical daily note (`YYYY/YYYYMMDD.md`, recognized by
`task_status_hooks::canonical_daily_date`), the sortable closed rows of the real
`## Pomodoros` section are kept in ascending start-time order.

- **Sortable row.** A column-0 completed `[x]` entry, as recognized by
  `task_status_hooks::scan_pomodoros` (fenced examples and nested lookalikes are already
  excluded), whose header parses a `HHMM-HHMM` span. Both the canonical
  `(**SSSS-EEEE** [t::|off:: Nm])` form and the legacy bare span count. Use the same
  span parser as settle's `closed_insert_at`.
- **Key.** The start minute, read as wall-clock HHMM with no wrap. This matches
  `ledger_place::closed_insert_at` and Gap Time. Ties keep file order (a stable sort),
  so the result agrees with the existing rule "insert after the last completed row whose
  start is <= mine".
- **Unit of movement.** The whole entry block: the header through `entry_block_end`.
  That covers children, indented continuation text, and blank lines that are followed by
  indented lines. The block moves verbatim.
- **Slots.** Sortable blocks trade places only among the slots that sortable blocks
  already occupy. Everything else keeps its slot: open rows, the running row, `()`
  placeholders, cancelled `[-]` rows, untimed closed rows, blank separator lines,
  column-0 prose, and fenced blocks. Nothing crosses the section boundary. Lines between
  the first and last moved slot can shift when blocks differ in size; lines after the
  last slot never move.
- **Bytes.** Preserve each line's terminator (`\n` or `\r\n`) and the file's
  final-newline state, following the terminator handling in
  `task_status_hooks/coalesce.rs`. A sorted ledger, or a note without a `## Pomodoros`
  section, returns byte-identical contents and no moves. The pass is idempotent.

## Implementation

### 1. Shared helper (`src/native/ledger_place.rs`)

The module doc already reads "Shared chronological placement for completed Pomodoro
rows". Add a pure `sort_closed_pomodoros(contents: &str) -> ClosedSort`, where
`ClosedSort` holds:

- `contents`
- `changed`
- `line_map: BTreeMap<usize, usize>`: zero-based old → new, covering every line. Build
  it from the permutation itself, never from a text diff.
- `moved: Vec<SortedPomodoro>`: one entry per row whose block landed in a different
  slot, carrying `name` and `span`.

Reuse `pomodoros_section_range` and the `scan_pomodoros` entry model; both are
`pub(crate)`. If it is cheap, read starts through one helper so that
`ledger_place::entry_start_min`, settle's private `closed_insert_at`, and the new sort
share a parser. Do not change insertion behavior.

### 2. Writers sort through settle (`src/native/task_settle.rs`)

In `settle_note`, when `relative_path` is a canonical daily note, run the sort after
`settle_local_schedules`, which is a 1:1 line pass. Daily notes are never
grouping-eligible, so grouping does not run on them. For daily notes, build
`SettleOutput.line_map` from the sort's exact map instead of `map_surviving_lines`:
duplicate child lines such as `- athena agent` appear under several rows and make text
matching ambiguous. Settle stays pure: no clock and no filesystem access.

This makes every settle-wired writer sort the day file in the same write. That covers
capture (`x` close, `x=` record, `=` start, links), snooze, task move, split and merge,
gmail, gkeep, highlights, and ref tasks. Reconcile's `compose_outputs` also calls
`settle_note`.

### 3. Capture forwards day-file coordinates (`src/native/capture/plan.rs`)

Until now, settle never moved day-file lines, so `settle_capture_notes` forwards only
some day-file coordinates through `day_entry`. Audit every day-file line that capture
emits or reads after settle, and remap it with `remap_line`. At minimum:

- `pomodoro_close`: `pomodoro_line`, `task_links[].ledger_line`, `tasks[].ledger_line`,
  `next.line`
- the `x=` record outputs
- the `pomodoro_start` destination line
- Pomodoro link results

Also check day-file consumers that run after settle and index lines with pre-settle
numbers. Examples: `event_conflict.rs` uses `summary.pomodoro_line`, and the
`pomodoro_section_offset` identity. Line numbers change only when a ledger was out of
order, so existing tests should stay green.

### 4. Reconcile sorts before coalescing (`src/native/task_status_hooks/sync.rs`)

Run the helper on `normalized_daily` right after `plan_settle` and before
`plan_coalesce`, then rescan the model, following the existing coalesce block. This lets
a settled MEET land in order, and lets coalesce join rows that become neighbors in the
same run, so a second run plans nothing. The compose-time `settle_note` then finds
nothing to move. A sort-only change must make the daily output structural, like settle
and coalesce: it obeys the quiet period and the stale-input guard. Add a test that
proves this.

Report the sort as follows:

- **JSON.** Add `sorted_pomodoros: [{ "name", "span" }]` (model
  `src/native/task_status_hooks/model.rs`). `schema_version` stays 1.
- **Human output.** Add a `sorted closed Pomodoros` section (`would sort` under
  `--dry-run`) and a `{} sorted` count in the Summary line (`output.rs`).
- **Change totals.** Count it in the planned-change total in `output.rs`, the tick tasks
  adapter total (`src/native/tick/adapters.rs`), and the drift meter's `LEDGER_FIELDS`
  (`scripts/dev/reconcile-drift`, plus a case in `scripts/dev/test_reconcile_drift.py`).
- **Zero-plan assertions.** Add the field to the key lists in
  `tests/cli/capture/relations_dependents.rs` and `tests/cli/settle_acceptance.rs`, if
  that file lists keys.
- **CLI help.** Update the `long_about` in `src/native/task_status_hooks/mod.rs`.

### 5. Docs

Read the `docs.md` reference memory first, because this changes `docs/` and user-visible
CLI help.

- **`docs/task-status-hooks.md`.** Add an intro bullet, a `### Sorted closed Pomodoros`
  subsection between "Settled off-clock events" and "Gap Notes follow their stretch",
  the JSON field in Output, and one sentence in "Writers settle note-local structure"
  saying settle also sorts closed rows in canonical daily notes.
- **`docs/capture.md`.** Next to "A recorded row is inserted chronologically…", say that
  any capture write leaves the day file's closed rows in start order. For example,
  closing a running row moves it above a later closed MEET.
- **`docs/concepts/today-and-the-pomodoro-ledger.md`.** Add one sentence: closed entries
  stay in start-time order.

### 6. Decision record

> [!decision] decision_record

Use `/sase_memory_write` to add
`sase/memory/decisions/closed-pomodoros-stay-chronological.md`, following the web's
record shape:

- **Applies to.** bob-cli writers and reconcile, plus the vault.
- **Claim.** The rule above.
- **Why.** Bryan's 2026-12-04 request and the history above.
- **Rejected alternatives.**
  - Sorted insertion only: it cannot repair existing disorder.
  - Inserting settled MEETs after open timed rows: it puts closed rows after open ones.
  - Reconcile-only sorting: disorder lingers for up to 15 minutes after a capture close.
  - Moving every closed row above the open queue: it moves open rows.
- **Cost.** A hand-ordered history is re-sorted on the next write.
- **Reopens when.** Bryan wants manual history order to stick.

Link `[[decisions:sync-sorts-event-task-links]]` and
`[[decisions:ended-off-clock-events-settle]]`, then run `sase memory init`.

If the decision is false, file the record as a `memory` task bead through
`/sase_new_task` instead.

## Tests

- **Helper unit tests (`ledger_place.rs`).**
  - The 2026-12-04 fixture: MEET 0830 with its struck 🍅 child above READ 0755 with its
    nested note. They swap, children travel with them, and the exact line map is right.
  - An already sorted ledger stays byte-identical.
  - Ties keep file order.
  - Open, placeholder, cancelled, and untimed closed rows keep their slots.
  - Closed slots on both sides of an open row.
  - Blank separators are kept.
  - CRLF, and a file with no final newline.
  - A fenced example is ignored.
  - A note with no Pomodoros section is unchanged.
- **Settle tests (`src/native/task_settle/tests.rs`).**
  - A canonical daily note is sorted, with the exact `line_map`.
  - A non-daily note that has a `## Pomodoros` heading is untouched.
- **Capture CLI (`tests/cli/capture/pomodoro_close.rs`).**
  - Reproduce 2026-12-04: run `bob capture x` with `BOB_NOW` set to 08:51. The READ
    block lands above the MEET.
  - `pomodoro_line` and each `ledger_line` match the written file.
  - Dry-run output equals the commit.
  - Add one `x=` record case over an already disordered ledger.
- **Reconcile CLI (new `tests/cli/task_status_hooks/sort.rs`, registered in `mod.rs`).**
  - Dry-run reports `sorted_pomodoros`, and the live run writes it.
  - A second run is a no-op.
  - `[x] FIX 0900-0905`, `[x] MEET 1000-1015`, `[x] FIX 0905-0910` sort and then
    coalesce the two FIX rows in one run.
  - A sort-only change respects the quiet period.
- **Regressions.** `tests/cli/settle_acceptance.rs`, the coalesce, settle, and gcal
  suites, and `scripts/dev/test_reconcile_drift.py` stay green.

## Verification

- `just fmt`, `just lint`, `just test`, `just check-scripts`, and `just docs-check`.
- **Lane cost.** The lane is `capture --dry-run`, with a settled-preview budget of ≤ 150
  ms p95. Run
  `BOB_DIR=~/bob scripts/dev/bench_capture --json -b "$(command -v bob)" -b ./target/release/bob`
  and record before and after numbers in the commit message. The helper makes one pass
  over a day file that is already loaded, so expect noise. A regression over 20% blocks
  landing.
- **Manual replay.** Copy today's `2026/20261204.md` into a scratch vault and run
  `bob task reconcile --dry-run -f json` against it. It should report the READ and MEET
  rows under `sorted_pomodoros`. Never write the live vault from tests.

## Out of scope

- Plugin-side JS writers in bob-plugins that close rows directly. Reconcile repairs
  those on its next tick, at most 15 minutes later.
- Sorting open rows, or moving closed rows across open ones.
- Changing how settle, gcal, or `x=` choose insertion points.
