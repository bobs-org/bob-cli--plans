---
tier: epic
title: Rust writers stamp witnessed closes
goal: 'Every witnessed same-day Rust close writes `[closed_at:: YYYY-MM-DDTHH:MM]`
  beside its `[completion::]` or `[cancelled::]` through the one close-field pair
  helper (capture closes, Close Card and mail closes, cancel labels, live Pomodoro
  closes, project-cancel cascades with one shared minute, task merges); every reopen
  and re-close strips a stale `closed_at`; recurring lines and reconstructions stay
  date-only; capture lanes stay inside their latency budgets.'
parent_bead: bob-cli-y6.10
decisions:
  ref_scan_flips:
    ask: Should the `bob ref scan` reading-task checkbox sync stay date-only instead
      of stamping the scan's minute?
    choices:
      date_only: The flip mirrors a status set earlier; no minute, and the docs list
        it as a reconstruction
      scan_minute: The flip gets the scan's own minute, so synced closes carry a minute
        that is not the close moment
    default: date_only
    why: The scan mirrors a status someone set earlier, so its run time is not the
      close moment
    answer: date_only
  past_pomodoro_closes:
    ask: Should a past-recorded Pomodoro close leave the tasks it completes date-only?
    choices:
      date_only: Only a live close stamps its tasks; recording an earlier session
        writes the date alone
      recorded_close: A recording stamps the session's recorded close minute when
        that minute falls on today
    default: date_only
    why: The recorded minute closes the session, not the task, and the write is not
      the moment
    answer: date_only
phases:
- id: close-pair-minute
  title: Close-pair minute, reopen strips, and engine plumbing
  size: medium
  depends_on: []
  description: 'close-pair-minute: make the task_close_fields pair helper strip every
    closed_at on every set and clear and place a witnessed minute behind the witness
    gates, give every close engine an explicit Option close minute with every caller
    passing None, fix the PDF dirty guard for a closed_at left of #hide, and correct
    the witness table.'
- id: capture-close-minutes
  title: Capture closes stamp the draft minute
  size: medium
  depends_on:
  - close-pair-minute
  description: 'capture-close-minutes: pass the capture draft clock as the close minute
    for `!` completes, complete and cancel labels, Close Card / successor-offer /
    mail closes, and live Pomodoro closes, update every changed expectation and docs/capture.md,
    add exact-byte CLI tests, and bench capture before and after.'
- id: project-merge-close-minutes
  title: Project cascades and merges stamp one minute
  size: medium
  depends_on:
  - capture-close-minutes
  description: 'project-merge-close-minutes: give `bob projects cancel` and every
    project-cancel cascade one shared closed_at minute, stamp task-merge retirements
    from `bob task merge` and capture merges, pin reopen and restore stripping end
    to end, and finish the docs/task-instants.md Rollout.'
proposed_by: bbugyi200.athena.bob-cli-y6.10
proposed_with: claude/opus
decided_by: auto
create_time: 2026-12-15 05:08:16
status: done
bead_id: bob-cli-y6.10.1
---

- **PROMPT:** [prompts/202612/rust_close_writers.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/rust_close_writers.md)
- **PARENT:** [202612/task_birth_close_minutes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_birth_close_minutes.md)
- **BEAD:** [bob-cli-y6.10.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-y6/bob-cli-y6.10.1.md)

# Rust writers stamp witnessed closes

This child epic implements phase `rust-close-writers` (bead `bob-cli-y6.10`) of the epic
"Task birth and close minutes" (bead `bob-cli-y6`,
`plan:202612/task_birth_close_minutes.md`). Read that plan's §3 (storage), §4 (witness
rule), and its `rust-close-writers` phase section with
`sase artifact read plan:202612/task_birth_close_minutes.md "<why>"` before you start.
The parent epic's DECISIONS are final: `value_shape = datetime`, `close_keys = one_key`,
and `note_gate_grace = strict`. This epic edits no memory note.

`docs/task-instants.md` is the contract. Its §Witness rule table already lists the
closes below; its §Rollout lists the Rust birth writers (`bob-cli-y6.9`, landed) and the
bob-plugins close writers (`bob-cli-y6.11`, landed), but no Rust close writer. This epic
turns the `closed_at` column on for the Rust writers. It never writes `created_at`.

## Governing decisions

- `decisions:task-log-entries-are-stamped-at-write`: one clock sample per gesture feeds
  the close date, the `closed_at` companion, and any log the gesture writes (the Cancel
  Log stamp and `closed_at` carry the same minute). Field dates stay `YYYY-MM-DD`. No
  backfill: only closes after this lands get a minute.
- `decisions:project-cancel-takes-its-work`: a project cancel and every task it takes
  with it share the cascade's one stamp, so they share one `closed_at`; reopening
  restores every untouched row and strips that minute with its `[cancelled::]`.
- `decisions:ended-off-clock-events-settle`,
  `decisions:ended-synced-meetings-are-born-done`, and
  `decisions:past-day-sync-closes-bob-filed-meetings`: reconcile's settle and every gcal
  close are reconstructions of an event that already ended, so they stay date-only.
- `decisions:event-task-links-close-by-the-clock`: a live timed Pomodoro close that
  completes an `ended_inside` Event Task is the user's close gesture, so it stamps the
  close minute like any other task that close completes.
- `decisions:capture-keystrokes-have-latency-budgets`: every capture change states its
  lane cost with `scripts/dev/bench_capture` before and after.
- `decisions:mac-capture-is-a-thin-client`: the Mac renders bob's bytes; no Mac change
  is expected (see §Mac Capture).
- `decisions:task-block-anatomy` and `decisions:task-reqs-are-met-with-their-task`:
  `closed_at` goes on `#task` lines only; requirements, drawers, notes, and log rows
  never get one (the resolver refuses non-`#task` lines).
- `decisions:bob-cli-releases-ride-a-daily-train`: never edit `Cargo.toml` versions or
  `CHANGELOG.md`; mark a commit `!` only when it changes a documented CLI or JSON byte
  example, as `b779151f` (`feat(capture)!:`) did for births.

## Baseline (verified at bob-cli `8f8f0dfc`)

- `src/native/task_close_fields.rs` (phase `bob-cli-y6.2`) is the only Rust writer and
  remover of `[completion::]` / `[cancelled::]`. Writers: `set_close` (Done re-appends
  `  [completion:: D]` before a trailing `^id`; Cancelled upserts ` [cancelled:: D]`),
  `insert_close_at`, `stamp_close_if_missing`. Removers: `clear_close`,
  `clear_close_status`, `clear_close_fields`, `clear_close_if_dated`. Every write exits
  through the private `place_close_minute` (today it `debug_assert!`s
  `minute.is_none()`) and every strip through `strip_close_minute` (today the identity).
  Every caller passes `minute: None`.
- `src/native/task_instants.rs`: `place_instant(line, InstantKey::ClosedAt, minute)`
  places canonically and refuses (input back unchanged plus a code) when the resolver
  would reject it: an open checkbox, a non-`#task` line, no valid partner date equal to
  the minute's date, no Tasks suffix. The resolver **accepts** `closed_at` on a closed
  recurring line (a Tasks-spawned occurrence), so recurrence is the caller's gate.
  `remove_instant(line, InstantKey::ClosedAt)` strips with whitespace collapse.
  `parse_strict_calendar_date` / `format_local_minute` live in
  `src/native/task_fields.rs`. `task_complete::is_recurring_task_line` matches
  `[repeat::`, `(repeat::`, and `🔁`.
- Production callers of the pair helper:
  - `task_complete/tree.rs::finish_close_node` (`TreeWork.date`), reached from
    `complete_task_tree` (`capture/task_complete.rs::complete_existing_task`, which
    serves `!note:block-id` items and complete labels via
    `capture/relations_complete.rs`) and `complete_embedded_trees`
    (`capture_pomodoro_close/linked_tasks.rs`).
  - `task_complete/offer_close.rs::edit_done_root` and `edit_cancel_root` from
    `plan_offer_close` / `describe_offer_close` (`OfferCloseInput` has `today` and
    `stamp`; built in `capture/offer_verdicts.rs` and `capture/task_complete.rs`).
  - `task_cancel/line.rs::edit_source` / `edit_source_create_log` (`date`, `stamp`).
    Callers: `task_cancel/mod.rs::plan_task_cancel` (`TaskCancelInput`, built in
    `capture/relations_cancel.rs` and `task_merge/retirement.rs`), `offer_close.rs`,
    `project_cancel/cascade.rs` (`CascadeInput.stamp`, from
    `projects/sync_engine.rs::pure_plan_over`), `projects/gesture.rs::cancel_pre_edit`,
    `task_merge/retirement.rs` (section provenance), and `gcal/lifecycle.rs`.
  - Date-only by nature: `task_status_hooks/settle.rs::plan_settle` (reconcile's settle
    of ended off-clock Event Tasks), `gcal/plan.rs::render_occurrence`,
    `gcal/refile.rs::complete_row` / `reopen_row`, `highlights_ref/note.rs`
    (`stamp_close_if_missing`), `ref_tasks/line.rs` (`render_ref_task_line` born-closed
    inserts and `stamp_close_date_any_id`, used only by
    `ref_tasks/edit.rs::flip_checkbox_mark`).
  - Reopens: `task_move/plan.rs::reopen_task_root_line` → `clear_close` (serves
    `bob task restore -r` and `gmail/sync/reopen_plan.rs::apply_live`),
    `projects/gesture.rs::reopen_pre_edit` → `clear_close_fields`,
    `project_cancel/restore.rs` → `clear_close_if_dated`, `gcal/refile.rs::reopen_row` →
    `clear_close_status`.
- Clocks: capture samples one `now` per draft;
  `capture/dependencies.rs::DependencyContext::with_now` builds
  `stamp = task_log_stamp(now)` and keeps `today`, not `now`.
  `capture_pomodoro_close::plan_pomodoro_close_for_entry_at(…, now, work_log_at, …)`
  gets the ledger close time and the write time; live closes pass the same clock twice,
  and `capture/pomodoro_past.rs` passes the recorded `closed_at_dt` and
  `preflight.now_truncated`. `projects/gesture.rs` and `projects/sync_engine.rs` derive
  `stamp` from one `now`. `MergeContext` (`task_merge/command.rs`,
  `capture/relations_merge.rs`, `capture/transfer.rs`) carries `today` and `stamp`.
- Shared vectors that run these engines (`tests/fixtures/task_cancel`, `offer_close`,
  `relation_complete`, `project_cancel`, `req_close`, `event_task_close`, `task_settle`)
  are copied byte for byte into bob-plugins, and both runners write date-only bytes
  today (the JS runners run without the bob-ledger-tools placer).
- bob-plugins (`bob-cli-y6.11`) already stamps its own closes through its close-field
  twin. Its JS-only
  `plugins/task-status-cycler/scripts/fixtures/task_close_fields/vectors.json`
  (`minute_cases`, `minute_clears`) pins: strip every `closed_at` first on every set and
  clear; place only on a closed, non-recurring `#task` line whose close date is the
  minute's day; otherwise the date-only bytes.
- `highlights_ref/guard.rs::without_close_date_stamp` drops one `[completion::]` /
  `[cancelled::]` directly before ` ^ref` plus a ` [closed_at:: …]` directly before it.
  A bob-plugins Tasks-command close on a generated PDF line
  (`- [ ] #task #ref [[lib/x.pdf]] #hide ^ref`) places `closed_at` left of `#hide` (a
  trailing tag is in the Tasks suffix), which the guard then reads as a non-checkbox
  edit (`bob-cli-y6.5` follow-up note #2; confirm with a failing test first).

## Where the code refines the parent plan (code wins)

1. **No Rust writer spawns a recurrence.** `capture` refuses `!` on a recurring task
   ("complete recurring tasks in Obsidian so Tasks writes the next occurrence"), and the
   cancel engine (`task_cancel` verdicts), offer closes, and relation labels refuse
   recurring sources. The only Rust closes that can land on a recurring line (a
   `CloseLink` descendant in `task_complete/tree.rs`) do not spawn one. So every Rust
   close of a recurring line stays date-only. The parent plan's "closed occurrence gains
   `closed_at` after the spawn" vector is the bob-plugins Tasks-command close
   (`bob-cli-y6.11`, documented in §Rollout); this epic pins the Rust side as "recurring
   stays date-only".
2. **`task_status_hooks/settle.rs::plan_settle` is not a recurrence settle.** It is
   `bob task reconcile` completing ended off-clock Event Tasks
   (`decisions:ended-off-clock-events-settle`): a reconstruction, so `None`.
3. **The reading-task checkbox flip is a sync.** `ref_tasks/edit.rs::flip_checkbox_mark`
   runs only from `bob ref scan` / `sync` when a Highlights marker or frontmatter status
   moved (`highlights_ref/reading_plan.rs::v2_task_status_signal`,
   `docs/highlights-ref-sync.md` "a marker- or frontmatter-only move drives a checkbox
   line edit"). No `bob ref` command closes a reading task directly. See decision
   `ref_scan_flips`.
4. **A shared close-minute fixture does not fit yet.** The `bob-cli-y6` DISCOVERED ISSUE
   suggests promoting the JS `minute_cases` to a bob-cli-owned fixture. The families
   differ: the JS Done re-append also removes `[cancelled::]` and JS has a re-append
   Cancel, while Rust Done keeps `[cancelled::]` and Rust Cancel only upserts. Phase
   `close-pair-minute` copies the JS expected bytes verbatim into Rust golden tests for
   every case whose family bytes agree and pins Rust's own bytes for the rest; the land
   agent records a follow-up for a true shared fixture.

## Shared rules (every phase)

- **One exit, one rule.** Only `task_close_fields` writes or strips `closed_at`. No
  engine string-appends `[closed_at::`, calls `place_instant(…, ClosedAt, …)`, or strips
  the key itself.
- **Explicit classification.** Every engine takes `close_minute: Option<NaiveDateTime>`
  and every production call site passes `Some(clock)` or `None` deliberately. A gesture
  passes the same `NaiveDateTime` its close date and log stamp came from; never sample a
  second clock. Where a site only has `today` and a `stamp` string, thread the `now`
  they were derived from instead of re-parsing the stamp.
- **Witness gate.** The helper writes a minute only when its date equals the close date
  the same write emits; the resolver also requires a closed `#task` line and its
  partner. A backdated or other-day close (a past ledger day, a pre-midnight Bob day)
  stays date-only without any caller check.
- **One minute per gesture.** Multi-row closes share the gesture's minute: every task in
  one embedded-tree close, every row and the `^prj` in one cascade. (The bob-plugins
  per-row sampling in counted closes is a separate `bob-cli-y6` DISCOVERED ISSUE.)
- **Shared vectors stay date-only.** Every vector runner for the fixtures in §Baseline
  passes `None`, so no byte-copied fixture changes. Pin minutes in Rust unit tests and
  `tests/cli` instead.
- **Test clocks.** Use a clock with a minute (for example `BOB_NOW=2026-12-14 19:42:10`
  → `[closed_at:: 2026-12-14T19:42] [completion:: 2026-12-14]`). A date-only `BOB_NOW`
  is real midnight and stamps `T00:00`; update expected bytes rather than loosening
  assertions to `contains`.
- **Docs move with code.** `docs/task-instants.md` owns the contract. Run
  `sase memory read docs.md` before editing `docs/` or CLI help, and keep
  `just docs-check` green.
- **Gates.** `just check` (fmt, clippy, every test binary) and `just docs-check` green.
  Phase workers never create beads; record `PROPOSED FOLLOW-UP:` notes on your own phase
  bead. Never close `bob-cli-y6.10` or `bob-cli-y6`.
- **Sibling work.** Phase `note-stamp-gate` (`bob-cli-y6.12`) may land concurrently and
  edits `src/native/note_stamp.rs`, `capture/plan.rs::stamp_capture_note_block`, and the
  stamp sections of `docs/capture.md` / `docs/date-marks.md`. Keep this epic's edits
  away from those so rebases stay mechanical.

### Close-pair minute, reopen strips, and engine plumbing

Phase `close-pair-minute`. Repo: bob-cli.

1. **Helper.** In `src/native/task_close_fields.rs`:
   - `set_close`: strip every `closed_at` (`remove_instant(line, InstantKey::ClosedAt)`)
     **before** the date write, so a re-close keeps its family's spacing (JS case
     `Reclosed`: `- [x] #task Reclosed  [completion:: 2026-12-14] ^abc`). Then write the
     date with the unchanged family bytes, then place the minute.
   - `insert_close_at` (and so `stamp_close_if_missing` when it inserts): insert at `at`
     (an offset into the input), then strip `closed_at`, then place.
   - `place_close_minute(dated, date, minute)` places `[closed_at:: M]` through
     `place_instant` only when `minute` is `Some`, `minute.date()` equals
     `parse_strict_calendar_date(date)`, and `!is_recurring_task_line(&dated)`. A
     refusal or any failed gate returns the dated line, date-only. Remove the
     `debug_assert!`.
   - `strip_close_minute` = `remove_instant(line, InstantKey::ClosedAt)`. Every clear
     already exits through it; `clear_close_if_dated` keeps stripping only when it
     removed the matching date.
   - Update the module and function docs (they say "every caller passes `None` until
     `closed_at` companions are written").
2. **Golden tests** in `src/native/task_close_fields/tests.rs`, from the bob-plugins
   fixture above (open bob-plugins with `/sase_repo` to read it; do not edit it):
   - Copy each `minute_cases` / `minute_clears` expected string verbatim where the Rust
     family matches: status `x` on a line without `[cancelled::` → `set_close(Done)`;
     status `-` with placement `upsert` → `set_close(Cancelled)`; clears `x-` →
     `clear_close`, `-` → `clear_close_status(Cancelled)`. Cover plain, `^id`, `Born`
     (`created_at` kept), `Fresh`, re-close with a minute and with `None`, Done after
     Cancelled (Rust's own bytes, `[cancelled::]` kept), Cancelled after Done, other
     day, all three repeat spellings, open line, untagged, indented, and quoted.
   - Add Rust-only cases: `insert_close_at` / `stamp_close_if_missing` with a minute and
     with a stale `closed_at`; `clear_close_fields` and `clear_close_if_dated` (equal
     date strips, other date keeps) on lines carrying `closed_at`.
   - A byte difference from a JS case that the family difference above does not explain
     is a parity bug: record it as a `PROPOSED FOLLOW-UP:` note, do not hide it.
3. **Engine plumbing (every production caller passes `None` in this phase).** Add an
   explicit close minute, placed next to the date or stamp it belongs with:
   - `task_complete::tree`:
     `complete_task_tree(…, completion_date, close_minute, policy)` and
     `complete_embedded_trees(…, completion_date, close_minute)`; `TreeWork` carries it
     into `finish_close_node`.
   - `OfferCloseInput.close_minute`, used by `edit_done_root`, `edit_cancel_root`, and
     `recover_for_single_close`, so the preview and the write agree.
   - `task_cancel::line::edit_source` /
     `edit_source_create_log(…, stamp, close_minute, reasons)` and
     `TaskCancelInput.close_minute`.
   - `project_cancel::CascadeInput.close_minute`; `projects/gesture.rs::cancel_pre_edit`
     takes one.
   - `task_merge::MergeContext.close_minute`, used by both retirement cancels in
     `task_merge/retirement.rs`.
   - `capture_pomodoro_close`: `plan_pomodoro_close_for_entry_at` takes an explicit
     `close_minute` and `ClosePlanner` passes it to `complete_embedded_trees`.
   - Every test caller and vector runner passes `None` (or a deliberate `Some` in a new
     test). The whole existing suite must pass with unchanged expectations: nothing
     writes a minute yet, and strip-on-set changes only lines that carry `closed_at`.
4. **Final date-only sites.** Keep `None` and add a one-line "reconstruction" comment
   at: `task_status_hooks/settle.rs`, `gcal/plan.rs`, `gcal/refile.rs::complete_row`,
   `gcal/lifecycle.rs`, `highlights_ref/note.rs`, `ref_tasks/line.rs` (born-closed
   inserts and `stamp_close_date_any_id`).

   > [!decision] ref_scan_flips = date_only `stamp_close_date_any_id` stays `None`; the
   > witness table lists the reading-task checkbox sync under reconstructions.

   > [!decision] ref_scan_flips = scan_minute `stamp_close_date_any_id` takes
   > `close_minute`; `flip_checkbox_mark` passes the one clock the scan run already
   > samples for its date (`env::current_datetime()` today), and a test pins a scan flip
   > to `x` gaining `[closed_at:: …]` beside the inserted `[completion::]`.

5. **Reopen and re-close strips.** Unit or CLI tests prove each reopen strips
   `closed_at` with its date: `bob task restore -r` (`reopen_task_root_line`), the gmail
   reopen (`apply_live`), `bob projects reopen` (`reopen_pre_edit`), project-cancel
   restore (`clear_close_if_dated`, equal and unequal dates), and
   `gcal/refile.rs::reopen_row`. Update `bob task restore --help` (`-r` "with its
   [completion::]/[cancelled::] field removed") and the matching doc to name the
   `closed_at` minute too.
6. **PDF dirty guard.** In `highlights_ref/guard.rs::without_close_date_stamp`, when the
   close field before ` ^ref` is dropped, also drop one self-contained `[closed_at:: …]`
   (bracket-free value) anywhere earlier on that same line, with the space before it.
   Tests: base `- [ ] #task #ref [[lib/papers/x.pdf]] #hide ^ref` against current
   `- [x] #task #ref [[lib/papers/x.pdf]] [closed_at:: 2026-12-14T19:42] #hide [completion:: 2026-12-14] ^ref`
   is checkbox-only; the adjacent form still is; a `closed_at` on another line of the
   body is not dropped.
7. **Docs.** `docs/task-instants.md`:
   - §Placement helper: a paragraph for the close pair (`set_close` and friends strip
     every `closed_at`, then place a witnessed minute only on the close's own day and
     never on a recurring line; every clear strips it), mirroring the `stamp_birth`
     paragraph.
   - §Witness rule table: the `[repeat::]` row says the minute is added after Obsidian
     Tasks spawns the next occurrence and that no Rust writer spawns one, so a Rust
     close of a recurring line is date-only (drop "or Bob's settle"); the
     reconstructions row adds reconcile's settle of ended off-clock Event Tasks; apply
     the `ref_scan_flips` branch to the "`bob ref` checkbox flips" entry.
8. Commit as `feat(tasks): …` (no `!`: no documented byte changes yet).

### Capture closes stamp the draft minute

Phase `capture-close-minutes`. Repo: bob-cli (bob-mac-capture only if §Mac Capture finds
a live-bytes fixture).

1. **Clock.** Give `DependencyContext` the draft `now` it already builds `stamp` from
   (for example a `now` field set in `with_now`), so capture closes read one clock.
2. **Turn on** `Some(now)` at:
   - `capture/task_complete.rs::complete_existing_task` → `complete_task_tree`
     (`!note:block-id` items, complete labels, and every other caller of
     `complete_existing_task`); the root and every closed subtask share the minute.
   - Both `OfferCloseInput` builders (`capture/offer_verdicts.rs` and the
     `describe_offer_close` preview in `capture/task_complete.rs`): Close Card Done and
     Cancel, successor-offer closes, and the Mail Close Card (verify it routes through
     `plan_offer_close`; if it has its own close write, classify it the same way).
   - `capture/relations_cancel.rs` → `TaskCancelInput.close_minute`: cancel labels,
     including a blank-reason cancel, which gains its first recorded minute (parent plan
     A5).
   - Live Pomodoro closes in `capture/pomodoro_close.rs` (`plan_pomodoro_close`,
     `plan_pomodoro_close_for_entry`): `Some(now)` for tasks a selection or an
     `ended_inside` Event Task close completes. A closed ledger day other than today
     stays date-only through the helper's gate.

   > [!decision] past_pomodoro_closes = date_only `capture/pomodoro_past.rs` passes
   > `None`; a test pins a past recording that completes a task as date-only.

   > [!decision] past_pomodoro_closes = recorded_close `capture/pomodoro_past.rs` passes
   > `Some(closed_at_dt)` only when
   > `closed_at_dt.date() == preflight.now_truncated.date()`; tests pin a same-day
   > recording stamping the recorded minute and a yesterday recording staying date-only.

   Any other capture call site the compiler surfaces: classify it explicitly and say so
   in the commit message.

3. **Tests.** Add `tests/cli/capture/close_minutes.rs` (shape like
   `tests/cli/capture/birth_minutes.rs`) pinning exact bytes with a minute clock: `!`
   complete of a `^id` task (with a subtask closed in the same tree sharing the minute);
   a complete label; a cancel label with and without a reason (Cancel Log stamp and
   `closed_at` agree); Close Card Done and Cancel; a mail close; a live Pomodoro close
   with `!1`; a past-recording close (per decision); a capture whose `today` is not the
   clock's date (date-only); a re-close over a stale `closed_at` where a path allows
   one; a recurring `CloseLink` descendant staying date-only. Each case checks dry-run
   JSON equals real JSON where the command has a dry run, and that `bob freshness list`
   reports no `task_time_*` or `closed_at_on_open_task` lint.
4. **Expectations.** Update every capture test and unit test whose exact bytes change.
   The companion re-emits the trailing run, so `Foo  [completion:: D] ^id` becomes
   `Foo [closed_at:: M] [completion:: D] ^id`; fix substrings that include the old
   double space. Never loosen an assertion to `contains` to dodge the minute.
5. **Docs.** `docs/capture.md`: every byte example of a capture close shows
   `[closed_at::]`; state the rule once where capture closes are described (the draft
   minute, same day only, never on recurring lines; a past recording per decision).
   Append one `docs/task-instants.md` §Rollout bullet "Rust close writers (`closed_at`)"
   listing the capture closes. Mark the commit `feat(capture)!:` if a documented capture
   byte example or JSON `task_line` example changed (precedent `b779151f`).
6. **Bench.** Run `scripts/dev/bench_capture` on athena's `~/bob` before and after (same
   base and cache state; `bob-cli-yf` tracks its A/B sampling noise) and put the
   per-lane p50s in the commit message. Expected cost: O(1) placement on commit and
   preview paths of closing items only.

### Project cascades and merges stamp one minute

Phase `project-merge-close-minutes`. Repo: bob-cli.

1. **Projects.** `projects/gesture.rs`: `cancel_pre_edit(…, Some(now))` with the `now`
   that makes `stamp`. `projects/sync_engine.rs::pure_plan_over`:
   `CascadeInput.close_minute = Some(now)` from the same `now` as its `stamp`, so
   `bob projects cancel` writes one minute on the `^prj`, every open resident, and every
   open sub-project `^prj`. A cascade that a later `bob projects sync` (or vault sync)
   runs for a `^prj` cancelled in Obsidian stamps the sync's minute: that write is the
   moment those members are cancelled, and their Cancel Log entries carry the same
   stamp. The `project_cancel` vector runner keeps `None`.
2. **Merges.** `MergeContext.close_minute = Some(now)` in `task_merge/command.rs`
   (`bob task merge`), `capture/relations_merge.rs`, and `capture/transfer.rs` (the
   capture draft clock from phase `capture-close-minutes`), so a retired source gains
   the minute its Cancel Log entry carries.
3. **Tests** (exact bytes, minute clock): `tests/cli/projects/cancel_reopen.rs` — one
   cancel stamps the `^prj` and every cascaded row with one `closed_at`;
   `bob projects reopen` strips it from every restored row and the `^prj`; a row closed
   later on its own keeps its own minute through the restore. A sync-run cascade stamps
   the sync's minute. `bob task merge` and a capture merge stamp the retired source; a
   recurring or already-closed source is refused as today. `bob freshness list` reports
   no `task_time_*` lint afterwards.
4. **Docs.** Extend the §Rollout "Rust close writers" bullet with project cancels and
   cascades, `bob projects sync` cascades, task merges, and the reopen/restore strips;
   list the date-only Rust closes (gcal, settle, Highlights, reading-task sync,
   born-closed ref lines, and per decision the past recording). Update byte examples in
   `docs/projects.md` and `docs/task-merge.md` if they show closed lines. Mark `!` only
   if a documented byte example changed. If capture code changed, state the capture lane
   cost with `scripts/dev/bench_capture` before and after.

## Mac Capture

No bob-mac-capture change is planned.
`Sources/CaptureCore/CaptureTogglePresentation.swift` strips every `[key:: …]` field
generically, and `Tests/Fixtures/*.json` are pinned snapshots recorded against a named
bob revision that nothing compares with a live bob (verified by `bob-cli-y6.9`). If
`capture-close-minutes` finds a Mac fixture or test that compares live bytes, update it
in bob-mac-capture (open with `/sase_repo`, read its `AGENTS.md`) and watch the
exact-SHA macOS CI run to green with `/sase_monitor`.

## Land agent

After all three phases close, the child land agent:

1. Verifies the tip: `just check` and `just docs-check` green; no `Cargo.toml` version
   or `CHANGELOG.md` edits; `docs/task-instants.md` §Rollout lists the Rust close
   writers and the date-only Rust closes; the witness table matches the chosen
   `ref_scan_flips` branch.
2. Smoke-tests on a scratch vault with `BOB_NOW=2026-12-14 19:42:10`: a capture `!`
   complete, a cancel label, a Pomodoro close with `!1`, and `bob projects cancel` show
   the expected `closed_at` bytes; `bob projects reopen` and `bob task restore -r` strip
   them; a recurring descendant and a gcal sync close stay date-only.
3. Records a `PROPOSED FOLLOW-UP:` on `bob-cli-y6.10` for a bob-cli-owned shared
   close-minute fixture (§Where the code refines, item 4) unless a phase already did,
   and carries forward every phase's `PROPOSED FOLLOW-UP:` notes.
4. Runs `sase bead epic-symbols bob-cli-y6.10` and resolves any leftovers.
5. Closes `bob-cli-y6.10` with
   `sase bead close bob-cli-y6.10 --note "<what you verified, including bench numbers>"`.

No phase closes `bob-cli-y6.10`. No agent in this epic closes `bob-cli-y6` or marks the
parent plan done.

## Acceptance

- A capture `!` complete at 19:42 writes
  `[closed_at:: 2026-12-14T19:42] [completion:: 2026-12-14]` on the root and every
  subtask it closes; a cancel label writes the same minute beside `[cancelled::]` and in
  its Cancel Log stamp, blank reason included; Close Card, successor-offer, and mail
  closes stamp; a live Pomodoro close stamps the tasks it completes.
- `bob projects cancel` stamps the `^prj` and every cascaded row with one minute;
  `bob projects reopen`, project-cancel restore, `bob task restore -r`, gmail reopen,
  and gcal reopen strip `closed_at` with the date they remove; a re-close never keeps a
  stale minute.
- Task merges stamp the retired source.
- Recurring lines, other-day closes, gcal and gmail syncs, reconcile's settle,
  Highlights PDF checkbox sync, born-closed ref lines, and (per decision) reading-task
  scan flips and past recordings stay date-only.
- Every shared vector file is byte-identical; dry-run JSON equals real JSON; no
  `task_time_*` lint after any stamped close; the PDF dirty guard treats a
  `closed_at`-left-of-`#hide` close as checkbox-only.
- Capture lanes stay within budget, with before and after bench numbers recorded; no
  history rewritten; no version or CHANGELOG edits.
