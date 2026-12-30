---
tier: tale
title: Record zero-length Pomodoros with x=question0
goal:
  A task that took a minute or less can be recorded and linked in the daily note as a
  `2215-2215` Pomodoro that adds no time.
size: medium
decisions:
  zero_clock:
    ask: At 22:13, which minute should `x=question0` write?
    choices:
      mark: "`2215-2215`, the five-minute mark every other `x=` ends on"
      exact: "`2213-2213`, the real minute, so no row is dated ahead of now"
    default: mark
    why: It matches your `2215-2215` example and keeps one rule for every count.
    answer: mark
proposed_by: bbugyi200.apollo.bob-cli-1aw--review
proposed_with: codex/gpt-6.3-astra
bead: bob-cli-1aw
decided_by: reviewer
decided_via: tui
create_time: 2026-12-30 09:21:17
status: wip
---

- **BEAD:**
  [bob-cli-1aw](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-1aw/README.md)

# Record zero-length Pomodoros with `x=question0`

For `bob-cli-1aw`, land `bob-cli` first, then the matching MEET fix in `bob-plugins` and
the display change in `bob-mac-capture`. Use disposable fixtures for all writes. Never
edit Bryan's vault.

## Why

Bryan wants a link in the daily note even for a task that took a minute or less. He
typed `x=fix1~=* x=build1=*6 x=question0` and Bob refused with
``a past Pomodoro needs at least one block: `x=question0` records nothing``. The
smallest explicit block count today adds five minutes to an ordinary recording.

With the task already linked under the QUESTION placeholder, `x=question0` will record
it like this. To supply the link directly, type `x=question0 @sase:some-question`.

```markdown
- [x] (**2215-2215** [t:: 0m]) — QUESTION
  - 🍅 [[sase#^some-question]]
```

Closing a MEET before it starts already writes `1300-1300` with `0m` (`docs/capture.md`,
"Closing a session that has not started"). A scratch-vault run with the installed `bob`
confirmed that the agenda counts such a row as done, and that spans and gaps ignore it.
Keep those readers unchanged.

## Design

**`0` is a count like any other.** `x=nameN` covers N five-minute blocks. `x=name0`
records the minute reached in the stack without advancing it. Links, Work Logs, close
outcomes, off-clock stamping, placeholders and types all work as they do for
`x=question1`.

**It takes no time.** It never overlaps anything, never needs `!`, and never opens,
splits, or closes a gap. It can be recorded while another Pomodoro is running, and the
running one is left alone.

**It still counts as a session.** A `[t:: 0m]` row adds 0 to Worked and 1 to Sessions.
An `[off:: 0m]` row counts only on the Off-clock and Total clocks
(`decisions:off-clock-pomodoros-count-apart`).

These examples use the default at 22:13 with BUILD closed 2100–2125 and nothing running
unless stated.

| Typed                                   | Result                                                                       |
| --------------------------------------- | ---------------------------------------------------------------------------- |
| `x=question0`, `x=0question`            | QUESTION `2215-2215`, `0m`                                                   |
| `x=0`                                   | The next untimed placeholder, `2215-2215` (still refuses if missing or MEET) |
| `x=question0 @sase:some-id`             | The same row with that task linked                                           |
| `x=fix1 x=build1 x=question0`           | FIX `2205-2210`, BUILD `2210-2215`, QUESTION `2215-2215`                     |
| `x=fix1~ x=question0`                   | FIX `2125-2130`, QUESTION `2130-2130`                                        |
| `x=question0~`                          | `2125-2125`, where the last session ended                                    |
| `x=question0~2140`                      | `2140-2140`                                                                  |
| `x=question0` while WORK runs from 2200 | QUESTION `2215-2215` with WORK unchanged                                     |
| `x=question0!`                          | Refused because it takes no time. Drop the `!`                               |
| `x=build@0`                             | Retired spelling. Bob suggests `x=build0`                                    |

> [!decision] zero_clock = mark Use the member's layout cursor. Only a cursor of 1440
> (the next midnight) becomes `2355-2355`, so the row stays at the end of today. Keep a
> true cursor of 0 as `0000-0000` and preserve earlier cursors even at 23:56–23:59.

> [!decision] zero_clock = exact The row's minute is the smaller of the layout cursor
> and the current minute. The midnight case cannot happen, so skip the `2355` rule.
> Change the plain, linked, stacked `x=fix1 x=build1 x=question0`, and running rows
> above to `2213-2213`, and state this rule in the docs instead.

## What stays the same

- **Bare `-T 0` creates no new session.** Keep the Took card's `0` key, join-or-consume
  behavior and guard (`decisions:closing-a-planned-task-asks-how-long-it-took`,
  `decisions:took-card-opens-while-a-timer-runs`). Other answers follow the `x=`
  grammar. `-T fix0` and `-T 0~` file a fresh `0m` row with only the closed task's
  struck link and its notes (`decisions:took-record-carries-only-closed-task-links`). In
  the Took card, press `=` and type `fix0`.
- **`0x`, `x0`, and `=` starts do not change.** In particular, `=0` already starts an
  open zero-minute session. `x==0` still selects no tasks for the default duration.
- **A clock pin still needs a valid uncovered stretch**
  (`decisions:gap-fill-tokens-pin-the-clock`). Unplaced `x=question0` works during a
  running session of another name.
- **A non-clock record still refuses an open timed match.** A clock-pinned stack ignores
  a running namesake, reuses a matching untimed placeholder or creates a fresh row.
  Unnamed clock members always get a fresh row
  (`decisions:named-clock-pins-record-their-placeholder`).
- **The day ribbon does not draw these rows**, because they cover no time
  (`decisions:gap-time-is-read-from-the-ledger`).

## Work in bob-cli

1. **Grammar** (`src/native/capture_language/past.rs`)
   - In `validate_past_e`, accept a parsed count of 0 and remove the "needs at least one
     block" refusal. Preserve `blocks_typed: true` and the digit span. A zero still
     occupies one stack position and adds nothing to lead or offset counts.
   - In the retired `@D` rewrite, preserve a typed zero as `0`.
   - Raise `GRAMMAR_REVISION` to 67 in `capture_language/mod.rs` with a doc comment.
     Earlier revisions were raised whenever a refused draft became valid.
2. **Placement** (`src/native/capture/pomodoro_timeline.rs`, `pomodoro_past.rs`)
   - In `layout_forward` and `layout_backward`, give a typed zero
     (`member.typed && member.requested_minutes == 0`) equal endpoints at the cursor
     without a cut, including exactly at the forward limit. Still refuse past the limit.
     Keep `NoRoom` and `PastLimit` for other members.
   - In `compute_pinned_preflight` and `compute_clock_preflight`, allow `minutes == 0`
     only for `spec.blocks_typed && spec.blocks == 0`.
   - In `make_member_window`, apply `zero_clock` to both numeric endpoints of a typed
     zero before formatting the range, filing the row and deriving `closed_at` (the
     earlier of end and now). Leave the anchor, pin, layout cursor and all positive
     windows alone. Keep pin resolution, including empty-tail refusals, separate from
     allowing a zero to follow a member that fills the tail.
   - In `preflight_overlaps`, take the minimum start and maximum end of positive members
     only, keeping 1440 as a valid end. Using the last zero in `x=fix1 x=question0` near
     midnight could hide a FIX overlap. An all-zero stack covers nothing. Still check
     each member for an unnecessary `!` and keep every preview window in order.
3. **Gap Note offers** (`src/native/capture/gap_note.rs`)
   - Test first. `day_span::adapter::adapt_scan` already drops equal endpoints before
     `gap_notes::offer` looks up touched lines. Leave `gestures_from_items` alone if the
     tests pass (`decisions:gap-notes-are-pin-keyed-annotations`).
4. **Segment picker** (`src/native/capture_complete/pomodoros.rs`, called from
   `engine.rs` and `shell.rs`)
   - The picker only gets the suffix query. In `capture_language/completion.rs`, share
     the token lookup from `pomodoro_past_segment_field_at` and validate the active
     token up to the suffix with `validate_past_e`. Pass the typed-zero flag from both
     callers to `segment_candidate` to suppress `needs_repair`. Keep literal name digits
     and partial clocks like `~0` distinct from counts.
5. **Settle fix** (`src/native/task_status_hooks/settle.rs`, the `on_clock` loop)
   - It treats equal endpoints as a 24-hour session. For a `0000-0000` row that blocks
     the whole day, so no off-clock event settles. Skip rows with equal endpoints, and
     wrap past midnight only when the end is before the start
     (`decisions:settled-events-fill-their-buffers`).
6. **Keep each linked row** (`src/native/task_status_hooks/coalesce.rs`)
   - Exclude equal endpoints in `parse_header`. Two adjacent QUESTION rows at the same
     minute can pass the credit check even with different links, because each task gets
     zero minutes before and after the join. Keep their separate headers and links
     through reconcile. Preserve normal continuous joins.
7. **MEET starts** (`src/native/capture/meet_event_run.rs`)
   - Skip equal endpoints in `latest_closed_end` before taking the maximum. A
     zero-minute row inside a meeting would otherwise shorten its calendar run. The
     writer and `day_span.start_now` share this calculation
     (`decisions:start-now-shows-the-gap-it-brackets`).

Capture lanes touched are `capture-parse`, the segment picker in `capture-complete`, and
`capture --dry-run`. The added work is constant per stack member and uses no new vault
reads. Compare the baseline and changed binaries with `scripts/dev/bench_capture` (pass
`-b` for each), and put both results in the bead note
(`decisions:capture-keystrokes-have-latency-budgets`).

## Tests in bob-cli

- **Parse** tests move `x=0`, `x=fix0`, `x=0fix`, and `x=0!=1` out of the refusal tables
  in `capture_language/tests/past.rs` and `tests/cli/capture/parse_pomodoro_past.rs`.
  Assert `blocks: 0`, `minutes: 0`, and the same spans as a nonzero count. Update the
  `x=build@0` rewrite, current grammar assertions and
  `tests/fixtures/capture_sase/parse.json`. `x=0!=1` parses with repair and selection
  intact, then refuses the extra `!` at preflight.
- **Write** tests cover the table through the CLI. Check saved bytes and dry-run versus
  commit JSON `window`. Pass the windows in order to `--expect-past-windows`, including
  duplicate zeros. A mismatch must refuse with `pomodoro_past_windows_changed` and no
  writes.
- **Bryan's draft** needs a fixture at 22:13 with the last session ending at 2205. Give
  FIX one link, BUILD six and QUESTION one under their untimed placeholders.
  `x=fix1~=* x=build1=*6 x=question0` records FIX 2205–2210 and BUILD 2210–2215, parks
  FIX's link and BUILD's sixth, and keeps QUESTION's link under its own `0m` row. Expect
  `2215-2215` for mark or `2213-2213` for exact, with `closed_at` 2213 either way. A bad
  final link must roll back the whole stack.
- **Placement** covers zero first, middle and last, a forward run ending at a running
  wall, and backward placement (`~1+`, `~~`, `~HHMM+`). Test a clock fill followed by a
  zero at exact now. A further positive member still refuses. Verify a retained
  off-clock link writes `[off:: 0m]` and `=!1` completes a task.
- **Midnight** at 23:57 with `x=fix1 x=question0` keeps FIX at `2355-0000` and QUESTION
  at `2355-2355` for mark or `2357-2357` for exact. Repeat with a closed `2358-0000` row
  and require atomic refusal. At 23:57 with only BUILD closed 2100–2125,
  `x=question0~2342` must still write `2342-2342`. At 00:00 a plain zero writes
  `0000-0000` while a positive count still fails the midnight guard.
- **Row order** survives a later close, stable start-time sort and two reconcile passes.
  Include adjacent same-name zero rows with distinct resolved links and equal
  indentation, and a zero touching a positive row with the same link.
- **Took** records `-T fix0` and `-T 0~` as `recorded` with `row.minutes: 0`. Keep
  sibling links in place and preserve both `-T 0` outcomes.
- **Readers** keep day span, gaps, `~` numbering and Worked unchanged. A day containing
  only a zero has no span. Check session counts on both clocks. With an unnoted gap
  above threshold at 22:15 exactly, neither `x=question0` nor `-T fix0` offers a Gap
  Note. Adding a zero to an eligible positive stack preserves its offer. An off-clock
  event still settles beside `0000-0000`.
- **MEET** gets a shared case in `tests/fixtures/meet_event_run/vectors.json`. Copy the
  late-join example and add `1315-1315` after `1250-1310`. At 13:15, `=` must start the
  1300–1400 MEET at 1310. Check `day_span.start_now` separately on the same input.
- **Picker** omits `needs !` on Pomodoro candidates for `x=question0~` and
  `x=0question~` and keeps it for `x=question1~` and `x=question~`.

## Docs in bob-cli

- In "Recording a past Pomodoro" in `docs/capture.md`, explain count 0 with an example
  row. Correct the grammar overview, teaching errors, overlap, picker, `-T` and MEET
  late-join text.
- Replace the `x=0` refusal in `docs/reference/capture-syntax.md`. Document grammar 67
  in `docs/capture.md`, `docs/reference/compatibility.md` and
  `docs/reference/json-capture.md`. Keep schema 1 and historical revision notes.
- Mention the zero-row exception in `docs/task-status-hooks.md` and reconcile help in
  `task_status_hooks/mod.rs`. Update `x=`, `-T` and grammar help in `capture/cli.rs`,
  `capture_parse.rs` and `capture_complete/cli.rs`, then run `just docs-gen` and
  `just docs-check`.

## Work in bob-plugins

In `plugins/bob-ledger-tools/src/035-meet-event-run.js`, mirror the equal-endpoint skip
in `eventRunLatestClosedEnd` so Obsidian's `se` + Tab writes the same MEET as `=`. Leave
`eventRunOverlapMinutes` alone. Copy the shared vectors to
`plugins/bob-ledger-tools/scripts/fixtures/meet_event_run/vectors.json` and clarify the
late-join sentence in `docs/bob-ledger-tools.md`.

## Work in bob-mac-capture

The app already decodes and shows `0m` (`decisions:mac-capture-is-a-thin-client`). The
timeline can show a shared minute just once.

```text
before  2210 ── FIX 5m ── 2215 ── QUESTION 0m ── 2215
after   2210 ── FIX 5m ── 2215 ── QUESTION 0m
```

- In `CapturePomodoroPastPresentation.timelineText`, leave out a 0-minute member's end
  when it equals the last clock printed. If it differs (midnight or the exact choice),
  show its own minute once beside the name, e.g. `QUESTION 0m at 2355`. Preserve the
  preceding end and typed order. The preview card, notification, and VoiceOver text
  share this string.
- Add a fixture made from real `bob capture --dry-run --format json` output for
  `x=fix1 x=question0`. Test the total, the member text, and the timeline, both for the
  stack and for `x=question0` alone. Cover repeated zeros and a zero whose minute
  differs from the preceding end. Use Bob's returned windows throughout.
- Add one sentence to `docs/capture-previews.md`.

## Finish

1. In `bob-cli`, run `sase tool run check` through `/sase_monitor`. It usually takes
   about 40 minutes. Do not edit `Cargo.toml` versions or `CHANGELOG.md`.
2. In `bob-plugins`, run `npm ci`, `npm run build`, `npm test` and `npm run docs:check`.
   For the sync check, set `scratch_vault` to a disposable vault with `bob-ledger-tools`
   in the test config's `plugins.sync` list. From the plugin checkout run
   `bob plugins sync --no-pull -p bob-ledger-tools -b "${scratch_vault:?}"`.
3. In `bob-mac-capture`, run `just portable-check` and `just docs-check`, then
   `Scripts/macos-ci-check` before landing and `Scripts/macos-ci-check --landed` after
   the push, both through `/sase_monitor`. Land `bob-cli` first.
4. Use `feat(capture): record zero-length past Pomodoros with x=name0` as the `bob-cli`
   commit subject.
5. After landing, use `sase bead return bob-cli-1aw -o done` with `-s` for the outcome,
   `-e` for the landed commit and `-v` for Bryan's check. With a linked QUESTION
   placeholder, preview `x=question0` and look for the link under a closed row with
   identical endpoints and `0m`. Then close the bead with a verification note.
