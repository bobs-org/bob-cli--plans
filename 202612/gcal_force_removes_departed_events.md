---
tier: tale
title: Make gcal sync -F remove rows whose events left the day
goal:
  A forced sync removes the Event Task row and MEET link of an event rescheduled off the
  day, as a first sync would.
size: medium
decisions:
  bob_cancelled:
    ask:
      Should `-F` also remove a row an earlier ordinary sync already cancelled because
      its event left the day?
    choices:
      remove:
        The `[-]` row and its Bob-only CANCEL LOG disappear too, so the day matches a
        first sync
      keep: The cancelled row and its CANCEL LOG stay as a record of the move
    default: remove
    why: -F promises the day "as on a first sync", which would never contain the row
    answer: remove
  decision_record:
    ask:
      Should the coder add a decisions record saying `-F` removes Bob-shaped rows whose
      events left the day?
    memory:
      - decisions
    default: false
    answer: false
proposed_by: bbugyi200.athena.1iq
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-01 15:11:12
status: wip
---

# `bob gcal sync -F`: remove rows whose events left the day

## Diagnosis (confirmed)

Your suspicion is correct. When a synced event is rescheduled to another day,
`bob gcal sync -F` leaves its Event Task row and its MEET Task Link in the old day's
note and reports nothing about them. It also makes them permanently unmanaged.

Evidence:

- **Real vault, 2026-12-01.** `^friberger-park` (19:00–20:00) was journaled for 12-01
  through the 09:08 reset. In the 14:45:01 `-F` run its `gcal.row` record is no longer
  re-emitted after the `gcal.reset` marker. Yet the vault commit for that run still has
  the `[*]` row and `[[#^friberger-park]]` under the open `() — MEET` placeholder. No
  cancel, removal, or `gcal.gone` record was written. Both disappeared only by hand in
  the next minute.
- **Reproduction** (scratch integration test, since deleted). Using the
  `tests/gcal_lifecycle.rs` fixture setup: first sync creates the future `Dentist` row
  `[*]` plus its link. Then the event moves to 10-31 (dropped from the day listing,
  `gog calendar event` lookup returns the new start), and `sync -F` runs. The row and
  link stay untouched, the output says nothing, and the journal after `gcal.reset` has
  no `dentist` record. A following ordinary sync also leaves the row. Without `-F`, the
  same ordinary sync correctly cancels it (`[-]`, CANCEL LOG
  `Moved to Sat 2026-10-31 in Google Calendar`, link dropped).
- **Same reproduction, after an ordinary sync has already cancelled the row.** `-F`
  leaves the `[-]` row and its CANCEL LOG in place.

## Root cause

`src/native/gcal/reset.rs::prepare` builds the reset journal from only the journaled
rows of the day that are _both_ still in the note _and_ present in this run's snapshot
`occurrences`. A row whose event moved to another day (or was deleted or declined) has
no occurrence, so `prepare` silently drops it
(`let Some(occurrence) = … else { continue; }`).

`sync_day` then passes `reset.journal` to `resolve_absent`, which looks for
journaled-but-absent occurrences to look up and cancel. It never sees the moved row, so
`apply_lifecycle` never cancels or removes it, and its MEET link is never dropped.
Finally `append_journal` writes the `gcal.reset` marker, which clears the day's folded
state, and `reset_refreshes` re-records only rows that have an occurrence. The moved row
loses its journal identity for good, so later ordinary syncs cannot clean it up either.

So `-F` does less than an ordinary sync for departed events. That contradicts its
documented promise to rebuild the day "as on a first sync"
(decisions:gcal-force-resets-the-day). A first sync would never write the row.

### Secondary bug found on the same path

`lifecycle::remove_meet_link` drops a dedicated link bullet only when the remainder
equals `"-"`. Stripping `[[#^id]]` from `\t- [[#^id]]` leaves `"- "` (trailing space),
so the line survives as an empty `\t-` bullet under the MEET entry. This was confirmed
in the reproduction: after the ordinary cancel, the placeholder kept a bare `\t-` child
above its remaining links. Ordinary cancels and both `refile.rs` callers share this
helper, and the fix below depends on it, so it is fixed here.

## Target behavior (`bob gcal sync -F` on day D)

For each row Bob journaled on D whose event has no included occurrence in D's snapshot
and whose line is still in D's Events section:

1. **Look the event up exactly as an ordinary sync does** (`resolve_absent` →
   `lookup_verdict`). A failed lookup still makes the snapshot incomplete, and nothing
   is written (decisions:bob-gcal-is-read-only-and-proposes-once).
2. **Verdict `Moved`, `Deleted`, or `Declined`:**
   - **Removable task row:** delete the row line and its whole child block. Drop every
     same-note Pomodoros link to its block ID, then drop any untimed open MEET entry
     left childless. A task row is removable when all of these hold:
     - Its checkbox is `[ ]`/`[*]` and `lifecycle::row_untouched` holds. With
       `bob_cancelled = remove`, a `[-]` row also qualifies when its `❌ **CANCEL LOG**`
       is Bob's: every log entry reads `*YYYY-MM-DD HH:MM* — ` followed by one of Bob's
       three lifecycle reasons (`Deleted in Google Calendar`,
       `Declined in Google Calendar`, `Moved to … in Google Calendar`). The row's block
       must also contain no `🍅`, and no completed Pomodoro may link it (the same scope
       as `row_untouched`, minus the checkbox test).
     - Every other child line belongs to Bob's tracked description-bullet window. Use
       `bullet_block::find_block` with the journaled
       `DescriptionState::Tracked { hash, lines }`; `Absent` or `lines: 0` means no
       bullets are allowed. Any other child (your notes, LINKS/Depends-On lines, logs,
       edited bullets) makes the row not removable.
   - **Task row that is not removable:** today's ordinary lifecycle applies unchanged.
     An open untouched row carrying your notes is cancelled in place (`[-]`, CANCEL LOG,
     link dropped, notes kept). A worked row is left alone and reported once
     (`worked_kept`). An already-cancelled row not in Bob's shape is left as is.
   - **Context row:** remove it when it has no child lines. Span edits do not block
     removal, since `-F` already forgets span edits. Otherwise keep it and report once,
     as today.
   - **No tombstone.** Removals under `-F` write no `gcal.gone` record and no row
     record. The reset already forgot day D, so if the event later returns to D, an
     ordinary sync adds it fresh.
3. **Verdict `LeftAlone`** (calendar no longer synced, still listed on this day,
   awaiting reply, other omissions): keep the row and report once, exactly as an
   ordinary sync does.
4. **Carry identity forward.** Every departed-event row that stays in the note
   (cancelled, worked, left alone, or kept context) gets a fresh `gcal.row` record after
   the `gcal.reset` marker, rebased on its current line. Later ordinary syncs keep
   recognizing it instead of orphaning it.

Ordinary (non-`-F`) sync behavior is unchanged, apart from the empty-bullet fix.

Example: the 2026-12-01 case. `-F` after moving Friberger Park to 12-02 removes the
`[*]` row and `[[#^friberger-park]]` from the MEET placeholder, keeps
`[[#^westfield-w-abby]]`, and reports the row as removed with the reason
`Moved to Wed 2026-12-02 in Google Calendar`.

## Implementation

1. **`src/native/gcal/reset.rs::prepare`.** For each `previous` row with no matching
   occurrence, still locate its line with `plan::find_row_line`. Use the journaled
   `block_id`, the journaled `url`, `row_kind == "task"`, and `text_match: None`;
   URL-less context rows stay unmatched, matching the ordinary lifecycle's existing
   limit. When found, insert the same rebased
   `OccurrenceState { row: Some(rebased), ..Default::default() }` used for present rows
   (current block ID, span hashes, and root from the line; fresh flags). Rows whose line
   is gone stay dropped, as today. Update the doc comments to say departed rows are kept
   so the lifecycle pass sees them. Add a unit test covering a departed-but-present row
   and a departed-and-gone row.
2. **`src/native/gcal/lifecycle.rs`:**
   - Fix `remove_meet_link`: drop the line when the remainder, trimmed at both ends, is
     exactly `-`. A shared bullet keeps its other tokens. Add unit tests for tab- and
     space-indented dedicated bullets and for a shared bullet.
   - Add a pure predicate, for example
     `departed_row_removable(contents, line_index, block_id, description, allow_bob_cancelled) -> Option<RangeInclusive<usize>>`,
     returning the row-plus-child-block line range when removable. Unit-test each
     removable and non-removable shape listed above, including a `[-]` row whose CANCEL
     LOG has one hand-written entry (not removable).
3. **`src/native/gcal/plan.rs`:**
   - In `apply_lifecycle`, when `input.reset.is_some()` and the verdict is `Deleted`,
     `Declined`, or `Moved`, try the removal first:
     - Task rows use the predicate, drain the range, call `remove_meet_link`, and set
       `links_removed` so the existing childless-MEET cleanup runs. Fall back to
       `cancel_lifecycle_task` when the row is not removable.
     - Context rows use the childless-only rule.
   - Record removals in a new `SyncPlan` list (for example
     `rows_departed: Vec<GoneRow>`, with the time label and title read from the removed
     line). Clear it in the `!plan.changed` branch; leave it out of `records_empty`,
     since it writes no journal record and the note changes anyway.
   - Extend `reset_refreshes` to emit a refresh for each retained departed row still
     found in `plan.contents` and not in `rows_departed`. Build it from the old
     `RowRecord`: rebase block ID, spans, and root on the line; keep description, note,
     source, series ID, URL, and row kind; set `unacked` only when the tag is still on
     the line and was journaled. `PlannedRow` fields with no `RowRecord` source
     (`ical_uid`, buffer, off_clock) take neutral values. Confirm nothing in the journal
     fold depends on them for an absent occurrence.
4. **`src/native/gcal/sync.rs`:**
   - Report `rows_departed` as `removed` rows of kind `task` or `context`, using
     `SkipReason::removed_in_google(reason)` so the human line reads like other
     lifecycle removals.
   - Do not append `gcal.gone` for them in `append_journal`.
   - In the `report.force` summary, add `−N removed` and `−N cancelled` to the change
     list so a removal-only reset is not summarized as "nothing to rewrite" or "rows
     reconciled".
   - The JSON shape is unchanged (existing `action` and `kind` values only), so this is
     not a contract break; commit as `fix(gcal): …`.
5. **`docs/gcal.md`.** Run `sase memory read docs.md` first.
   - § Reset a day (`-F`): add that Bob-shaped rows whose events moved off the day, were
     deleted, or were declined are removed along with their MEET links. Rows you worked
     or annotated are cancelled or kept exactly as an ordinary sync would treat them.
     Removals leave no tombstone.
   - § Reconciling Google-side changes: add the matching `-F` sentence to the "journaled
     occurrence that leaves the snapshot" bullet.
   - Check that `bob gcal sync -h` (`sync_force_arg` in `src/native/gcal/cli.rs`) still
     reads accurately; it should.
     > [!decision] decision_record

6. **`decision_record`.** Use `/sase_memory_write` to add one `decisions` record for the
   `-F` departed-row removal rule. Cite this plan, `docs/gcal.md` § Reset a day, and the
   new tests as evidence, and link `[[decisions:gcal-force-resets-the-day]]`.

## Tests

Integration tests go in `tests/gcal_sync.rs` beside the `force_reset_*` tests, reusing
the `moved_event_names_the_new_day` setup from `tests/gcal_lifecycle.rs` (drop `dentist`
from the listing and serve a `fake.event_lookup` with the new start).

- `force_reset_removes_a_moved_untouched_row_and_its_link`:
  - After `-F -f json`: no `^dentist` row, no `Bring insurance card` bullet, no
    `[[#^dentist]]`, no Pomodoros line that is only `-` plus whitespace; the MEET
    placeholder keeps its other links.
  - The report has a `removed`/`task` row with the Moved reason.
  - The journal after `gcal.reset` has no `dentist` `gcal.row` or `gcal.gone`.
  - A following ordinary sync is `unchanged` and appends nothing.
  - Moving the event back to 10-30 makes the next ordinary sync add it fresh with a
    link.
- The same removal for a deleted (lookup 404) event and a declined event.
- `force_reset_cancels_a_moved_row_with_your_notes`: a hand note under the row means
  `-F` cancels in place, keeps the note, and drops the link. A `dentist` `gcal.row`
  follows the reset marker, and the ordinary rerun is unchanged.
- `force_reset_keeps_a_worked_moved_row`: a row linked under a completed Pomodoro stays,
  the `worked_kept` warning fires once, and identity is carried forward.
- `force_reset_after_ordinary_cancel` (a CANCEL LOG with a hand-added entry is always
  kept):

> [!decision] bob_cancelled = remove The Bob-cancelled `[-]` row and its CANCEL LOG are
> removed, and no `gcal.row` or `gcal.gone` for it follows the reset marker.

> [!decision] bob_cancelled = keep The Bob-cancelled `[-]` row and its CANCEL LOG stay,
> with a carried-forward `gcal.row` after the reset marker; the predicate's `[-]` branch
> is omitted.

- `-F -d` previews the removal in the diff and writes neither the note nor the journal.
- Regression: `emptied_meet_entry_is_removed_with_the_cancel` and
  `moved_event_names_the_new_day` (ordinary path) assert no empty `-` bullet remains in
  the Pomodoros section.

## Verification

- `just fmt`, `just lint`, and the gcal suites
  (`cargo test --test gcal_sync --test gcal_lifecycle`, plus `cargo test gcal` for unit
  tests), then `just test`.
- `just docs-check` after the docs edit.
- Do not edit `Cargo.toml` versions or `CHANGELOG.md`
  (decisions:bob-cli-releases-ride-a-daily-train).

## Out of scope

- Ordinary sync still cancels (`[-]`) rather than removes untouched departed rows
  (decisions:bob-gcal-is-read-only-and-proposes-once).
- URL-less context rows whose events leave the day remain unmatched, the same limit the
  ordinary lifecycle has today.

## Governing decisions

- decisions:gcal-force-resets-the-day — `-F` rewrites the day "as on a first sync"; this
  fix makes that hold for departed events.
- decisions:bob-gcal-is-read-only-and-proposes-once — lookup verdicts, untouched-only
  cancels, and no writes on an incomplete snapshot.
- decisions:calendar-events-are-daily-note-event-tasks and
  decisions:synced-meetings-link-by-phase — the rows and MEET Task Links being removed.
- decisions:meet-filing-follows-google-until-edited — Bob-owned versus Bryan-owned
  filing; links under completed Pomodoros stay Bryan's.
- decisions:bob-cli-releases-ride-a-daily-train — no version or changelog edits.
