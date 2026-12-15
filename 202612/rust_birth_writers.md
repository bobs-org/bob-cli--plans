---
tier: epic
title: Rust writers stamp witnessed births
goal: 'Every gesture-born Rust task birth writes `[created_at:: YYYY-MM-DDTHH:MM]`
  from the gesture''s one clock (capture, project-note capture, Task Split and req
  carry, `bob ref create` reading tasks, book births), Google Keep imports write Keep''s
  own instant, and every reconstruction, recurring line, and ambiguous writer stays
  date-only, with capture lanes inside their latency budgets.'
parent_bead: bob-cli-y6.9
phases:
- id: capture-births
  title: Birth helper and capture births
  size: medium
  depends_on: []
  description: 'capture-births: add the task_instants birth-stamp helper, give the
    format_task_line family an explicit Option birth minute, stamp capture and project-note
    births from the draft clock (gmail and Keep pass None for now), update docs/capture.md
    and every affected expectation, and bench capture before and after.'
- id: split-keep-births
  title: Task Split, req carry, and Keep births
  size: small
  depends_on:
  - capture-births
  description: 'split-keep-births: stamp Task Split and Close Card req-carry births
    from the gesture clock with an optional `now` input in the shared task_split vectors,
    and stamp Google Keep imports from Keep''s own creation instant; docs task-split,
    gkeep, and the task-instants rollout.'
- id: ref-book-births
  title: Ref create and book births
  size: medium
  depends_on:
  - capture-births
  description: 'ref-book-births: carry one birth minute from `bob ref create` through
    SyncOptions to the reading-task birth insert and the book birth (`^prj` and first
    chapter), teach book overwrite to accept and carry a valid first-chapter created_at,
    and keep scans, drains, reopens, and promotions date-only.'
proposed_by: bbugyi200.athena.bob-cli-y6.9
proposed_with: claude/opus
create_time: 2026-12-15 00:50:16
status: done
bead_id: bob-cli-y6.9.1
---

- **PROMPT:** [prompts/202612/rust_birth_writers.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/rust_birth_writers.md)
- **PARENT:** [202612/task_birth_close_minutes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_birth_close_minutes.md)
- **BEAD:** [bob-cli-y6.9.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-y6/bob-cli-y6.9.1.md)

# Rust writers stamp witnessed births

This child epic implements phase `rust-birth-writers` (bead `bob-cli-y6.9`) of the epic
"Task birth and close minutes" (bead `bob-cli-y6`,
`plan:202612/task_birth_close_minutes.md`). Read the parent plan's §3 (storage), §4
(witness rule), and its `rust-birth-writers` phase section with
`sase artifact read plan:202612/task_birth_close_minutes.md "<why>"` before you start.
The parent epic's DECISIONS are final: `value_shape = datetime`, `close_keys = one_key`,
and `note_gate_grace = strict`. This epic edits no memory note.

`docs/task-instants.md` is the contract (bob-cli `129c4232`, `644e50ec`). Its §Witness
rule table already lists every writer below; its §Rollout says "Writers that emit
companions: none yet". This epic turns the `created_at` column of that table on for the
Rust writers. It never writes `closed_at`: that is phase `rust-close-writers`
(`bob-cli-y6.10`), which waits on this epic. The plugin writers are phase
`js-instant-writers` (`bob-cli-y6.11`) in bob-plugins.

## Governing decisions

- `decisions:task-log-entries-are-stamped-at-write`: one clock sample per gesture feeds
  the date fields, the companion, and any logs. Field dates stay `YYYY-MM-DD`. No
  backfill: only lines born after this lands get a companion.
- `decisions:capture-keystrokes-have-latency-budgets`: capture changes state their lane
  cost with `scripts/dev/bench_capture` before and after.
- `decisions:mac-capture-is-a-thin-client`: the Mac renders bob's bytes. No Mac change
  is expected (see §Mac Capture).
- `decisions:fresh-confirms-at-birth`: `%f` / `%f0` stay the last line transformation,
  so a fresh birth reads `[fresh::] [created_at::] [created::]`.
- `decisions:task-block-anatomy` and `decisions:task-reqs-are-met-with-their-task`:
  companions go on `#task` lines only, never on requirements, drawers, notes, or log
  rows. A carried req becomes a real task, so its new `#task` line is a birth.
- `decisions:books-are-read-chapter-by-chapter`: the `^prj` owner and the first chapter
  are the only book lines that carry `[created::]` at birth, so they are the only ones
  that get `created_at`.
- `decisions:references-are-ingested-at-birth`: `bob ref create` files the reference
  synchronously, so its reading task is witnessed. A later `xlib/` intake drain or scan
  is not the create moment and stays date-only.
- `decisions:bob-cli-releases-ride-a-daily-train`: never edit `Cargo.toml` versions or
  `CHANGELOG.md`. Mark a commit `!` only when it changes a documented CLI or JSON output
  (`capture-births` does: `feat(capture)!:`).
- `decisions:decision-rules-are-read-at-planning-time`: cite these in commits where
  relevant.

## Baseline (verified at bob-cli `8e9839b5`)

- `src/native/task_instants.rs`: `place_instant(line, InstantKey::CreatedAt, minute)`
  writes the canonical position and **refuses** (returns the input unchanged plus a
  code) whenever the resolver would reject the result: no `[created::]`, its date
  differs from the minute's date, any `[repeat::]`, no Tasks suffix, or a non-`#task`
  line. `format_local_minute` / `parse_strict_local_minute` live in
  `src/native/task_fields.rs`. Freshness placement already keeps companions in canonical
  order (`docs/freshness.md` P21–P26).
- `src/native/capture/plan.rs` samples `let now = bob_env::current_datetime();` once per
  draft (`today = now.date()`) and threads `now` into `plan_capture_item_inner`. Births:
  `format_task_line` (callers: the `Task` arm, the ref-capture fallback line in the ref
  item planner (~line 2931), `gkeep/render.rs:106`, `gmail/sync/file.rs:4747`),
  `format_task_with_block_id_line`, `format_pomodoro_task_line`, and two inline `%f`
  copies in `plan_capture_item_inner` (`Task` and `TaskWithBlockId` arms with
  `fresh_base`). `stamp_fresh` is applied last (the "Fresh stamping is the final
  transformation" block). `format_bullet_line` writes a note bullet, never a task.
- `src/native/capture_project_note.rs`: `render_authored_task` appends `[created::DATE]`
  to resident tasks unless the body already carries one; the placeholder
  `(REPLACE WITH TASK DESCRIPTION)` row also gets `[created::]`; the `^prj` line has no
  `[created::]` (the note's frontmatter `created:` records the project).
  `ProjectNoteRenderInput.now` is the draft clock.
- `src/native/task_split/plan.rs::plan_task_split(snapshot, request, today: &str, …)`
  builds `"{indent}- [ ] #task {title} [created:: {today}] ^{id}\n"`. Callers:
  `task_split/command.rs` (two sites, each calling `bob_env::current_datetime()`) and
  `task_split/carry.rs::carry_req`, reached from `task_complete/req_writes.rs` (the
  Close Card req carry) with a `today: &str`. `tests/fixtures/task_split/vectors.json`
  (SP1–SP69, input `"today"`) is shared with bob-plugins
  (`plugins/bob-navigation-hotkeys/scripts/fixtures/task_split/`), which copies it by
  hand; nothing compares the copies at test time.
- `src/native/gkeep/render.rs::render_note_in` writes
  `format_task_line(&task_text, &created, None, None)` with `created` from
  `created_date_in(note, tz)`: Keep's RFC 3339 `note.created` projected to Bob's zone,
  falling back to `Utc::now()` when it does not parse.
- `src/native/highlights_ref/sync.rs::execute_v2_reading_action`, arm
  `ReadingTaskAction::Insert`, computes `created` from a fresh
  `bob_env::current_datetime()` and calls `execute_reading_insert` →
  `ref_tasks/line.rs::render_ref_task_line(mark, target, title, created, id, reading)`.
  `ReadingTaskPlan.kind` says why: `Birth` (no ref note yet) or `Reopen` (a fresh line
  for an archived task). Arm `ReadingTaskAction::BookBirth` calls
  `book_birth::execute_book_birth` with `plan.book_birth`. `SyncOptions`
  (`highlights_ref/model.rs`) already carries the producer's `book_birth` request;
  construction sites include `intake.rs` (two), `mod.rs` (two), `reference_mutation.rs`,
  `scan_plan.rs` (two), `scan_json.rs`, `rename/plan.rs` (two), and
  `overwrite/execute.rs`.
- `src/native/books/plan.rs::plan_book_birth` writes the owner
  `- [m] Read [[ref/books/<stem>|<Title>]]! #task #prj #ref [type:: R] [created::D]{ #hide} ^prj`
  and gives only the first chapter `[created::D]` (later chapters and terminal births
  carry none).
- `src/native/highlights_ref/overwrite/book.rs`: `classify_protected` calls
  `has_custom_fields`, whose `_ => return true` arm treats any unknown key, so
  `created_at`, as authored work. The untouched branch (`plan_untouched_reconciliation`)
  regenerates chapter blocks with the shared birth renderer and keeps the owner line.
  `promote_task_line` (promotion of an existing reading task) is a reconstruction. This
  is the `bob-cli-y6.5` follow-up note #1.

## Shared rules (every phase)

- **One helper, one rule.** `capture-births` adds, beside `place_instant` in
  `src/native/task_instants.rs`:

  ```rust
  /// Witness-rule birth stamp (docs/task-instants.md §Witness rule).
  /// `None` (a reconstruction or an ambiguous writer) and every resolver
  /// refusal (recurring, `created` missing or on another day, no Tasks
  /// suffix, not a `#task` line) return `line` unchanged.
  pub(crate) fn stamp_birth(line: &str, birth: Option<NaiveDateTime>) -> String
  ```

  It preserves one trailing `\n` / `\r\n` (Task Split builds lines with `\n`) and never
  hand-places a field. Every birth writer goes through it; never string-append
  `[created_at::`.

- **Explicit classification.** Each writer takes `birth: Option<NaiveDateTime>`, and
  every call site passes `Some(clock)` or `None` deliberately. Gestures pass the same
  `NaiveDateTime` their `created` date came from. Never sample a second clock for the
  companion. Where a site only has a `&str` date today, thread the datetime it was
  derived from.
- **Witness rule.** A companion is written only when its date equals the `created` the
  same write emits. The resolver enforces this, so a backdated or other-day `created`
  stays date-only. Keep is the one authoritative source: its minute is Keep's instant,
  not the wall clock.
- **Date-only stays date-only.** Pass `None` for gmail-filed tasks, Highlights
  annotation tasks, `promote_task_line`, `ref_library/migrate_tasks`, the project-note
  placeholder row, authored bodies that carry their own `[created::]`, ref reopen
  inserts, and every scan, drain, or sync path. Do not touch those writers except to
  pass `None` where a signature changes.
- **Test clocks.** Do not special-case a date-only `BOB_NOW`: it is midnight, and a
  companion's `T00:00` is real midnight (`docs/task-instants.md` §Storage). Update
  expected bytes rather than loosening assertions to `contains`. New focused tests use a
  clock with a minute (for example `BOB_NOW=2026-12-14 19:15:42` →
  `[created_at:: 2026-12-14T19:15] [created::2026-12-14]`).
- **Docs move with code.** Append the phase's writers to `docs/task-instants.md`
  §Rollout ("Writers that emit companions"), replacing "none yet" in the first phase to
  land. Use one bullet per phase so parallel phases merge cleanly. Run `just docs-check`
  (`sase memory read docs.md` first).
- **Gates.** `just check` (fmt, clippy, every test binary) and `just docs-check` green.
  Phase workers never create beads; record `PROPOSED FOLLOW-UP:` notes on your own phase
  bead. Never close `bob-cli-y6.9` or `bob-cli-y6`.
- **Sibling phases.** `rust-close-writers` (`bob-cli-y6.10`) will later touch
  `render_ref_task_line` close insertion, `task_complete`, and `ref_tasks/edit.rs` for
  `closed_at`. Keep this epic's edits to birth lines so its rebase stays mechanical.

### Birth helper and capture births

Phase `capture-births`. Repo: bob-cli.

1. **Helper.** Add `stamp_birth` (above) with unit tests in
   `src/native/task_instants/tests.rs`: `None` is unchanged; a canonical capture line
   gains the companion directly left of `[created::]`, with `[priority::]`,
   `[scheduled::]`, and `^id` after it unchanged; `[repeat:: every day]`, a `created` on
   another day, no `created`, a plain bullet, and a req-shaped line are unchanged; a
   trailing `\n` survives.
2. **Signatures.** `format_task_line`, `format_task_with_block_id_line`, and
   `format_pomodoro_task_line` gain `birth: Option<NaiveDateTime>` right after
   `created`, build the full line as today, then return `stamp_birth(&line, birth)`.
   Give the two inline `%f` copies the same treatment, or fold them into the helpers
   with a status-base parameter if that is byte-identical. Leave `format_bullet_line`
   and `format_sub_bullet_line` alone.
3. **Capture call sites.** `Task`, `TaskWithBlockId`, and `Pomodoro` births pass
   `Some(now)`. The ref-capture fallback line passes the same draft `now`: the worker
   writes the stored `task_line` verbatim, and its `created` is the capture date. Thread
   `now` into that planner if it only has `today`. `gmail/sync/file.rs` passes `None`
   (reconstruction). `gkeep/render.rs` passes `None` here; `split-keep-births` switches
   it to Keep's instant.
4. **Project-note capture.** `render_authored_task` gains the birth minute.
   `render_project_note_with_clips` passes `Some(input.now)` only when Bob appended the
   `[created::]`. An authored body with its own `[created::]`, the placeholder row, and
   moved or merged existing tasks stay as they are.
5. **Downstream transforms.** The companion is placed when the line is built, so the
   later steps see it: `#type` marker, `%o` / `%a` splices (body-level, before the
   build), dependencies and minted IDs (`*`, `~~`, `%z`), merge-in, derived `[?]`
   status, and `stamp_fresh` last. Prove each with tests rather than assuming it. Any
   check that compares a planned new-task line against vault bytes (unchanged or
   duplicate detection, block diffs, `capture_related` corpora) must stay
   companion-insensitive; `bob-cli-y6.5` audited the key lists, so extend that audit
   only where a test shows a leak.
6. **Tests.** Add a focused CLI suite (for example `tests/cli/capture/birth_minutes.rs`
   registered in `tests/cli/capture/mod.rs`) covering: plain task; `%p` priority and
   `%s` schedule (`[?]`); `^id` and `:` Pomodoro task; `*` / `~~` minted IDs; `%f` →
   `[fresh::] [created_at::] [created::]` and `%f0`; `%o`; a typed
   `[repeat:: every day]` body → no companion; a project-note capture (residents
   stamped, `^prj` and placeholder not); bullets, sub-bullets, drawers, reqs, and note
   bullets → never; `--dry-run` JSON `task_line` and preview rows equal the written
   bytes; a ref capture's queued fallback `task_line` carries the companion. Then update
   every existing expectation that a capture birth now changes (`tests/cli/capture/*`,
   `src/native/capture/tests/*`, `capture_project_note.rs` tests, and any gmail or gkeep
   test touched only by the signature).
7. **Latency.** Before editing, build the base and record
   `BOB_DIR=~/bob scripts/dev/bench_capture --json -b "$(command -v bob)"`. After, A/B
   with `-b "$(command -v bob)" -b ./target/release/bob`
   (`docs/develop/capture-performance.md`). Expected cost: one O(line) `place_instant`
   per new task line per dry run. Put both tables (or the per-lane medians) in the
   commit body and a bead note. A budget miss or a >20% regression on any lane blocks
   landing.
8. **Docs.** `docs/capture.md`: the new-task rule near
   "`- [ ] #task <text> [created::YYYY-MM-DD]`" (state the companion, its canonical
   position, and the recurring and date-only exceptions, linking
   `task-instants.md#witness-rule`), plus every worked example that shows a newly
   captured line (leave examples of existing tasks alone). Update `docs/projects.md` and
   `docs/reference/json-outputs.md` only where they show newly written bytes. Then the
   §Rollout bullet. Commit `feat(capture)!: stamp capture births with created_at`.

### Task Split, req carry, and Keep births

Phase `split-keep-births`. Repo: bob-cli. Depends on `capture-births` (`stamp_birth` and
the new `format_task_line` signature).

1. **Task Split.** `plan_task_split` gains `birth: Option<NaiveDateTime>` and stamps
   each new task line through `stamp_birth`. `task_split/command.rs` samples
   `bob_env::current_datetime()` once per command run, derives `today` from it, and
   passes `Some(now)`.
2. **Req carry.** `carry_req` gains the same parameter. `task_complete/req_writes.rs`
   passes the Close Card gesture's clock: find where its `today` comes from and thread
   that `NaiveDateTime`. Do not sample a new one.
3. **Shared vectors.** Add an optional input `"now": "YYYY-MM-DDTHH:MM"` to
   `tests/fixtures/task_split/vectors.json`. Absent means `None`, so SP1–SP69 stay byte
   identical. Add cases from SP70 on: a cursor split with `now` (companion left of
   `[created:: …]`); a count split stamping every new task with the same minute; a
   carried requirement; a section bullet routed to `## Tasks`; and `now` on a different
   date than `today` (no companion). Update the Rust runner and
   `tests/fixtures/task_split/README.md` (schema plus coverage row). Do not edit
   bob-plugins: `js-instant-writers` (`bob-cli-y6.11`) owns the JS twin and its copy. If
   `bob-cli-y6.11` is already closed when you land, record
   `PROPOSED FOLLOW-UP: bob-plugins task_split vectors copy and JS twin must honor the optional "now" input (SP70+)`
   on your bead.
4. **Keep.** In `gkeep/render.rs`, derive the birth minute from the same parsed
   `note.created` instant that `created_date_in` projects (local wall time in Bob's
   zone, seconds truncated). Pass it to `format_task_line`. When `note.created` does not
   parse (the `Utc::now()` fallback), pass `None`. Revisions (`· revised`) use the same
   Keep instant because their `created` does. Update `src/native/gkeep/render.rs` tests
   and the `tests/gkeep_pull*.rs` expectations. Add a case where the Keep instant falls
   on a different local day than UTC.
5. **Docs.** `docs/task-split.md` (new task line bytes and the vector schema),
   `docs/task-requirements.md` §6 if it shows the carried task line, `docs/gkeep.md`
   (task line bytes), and the §Rollout bullet. Use `feat(tasks):`, adding `!` only if a
   documented CLI or JSON output example changes.

### Ref create and book births

Phase `ref-book-births`. Repo: bob-cli. Depends on `capture-births` (`stamp_birth`).

1. **One clock from the producer.** Add `birth_minute: Option<NaiveDateTime>` to
   `SyncOptions`. Only the synchronous `bob ref create` producer sets it, to the one
   clock it samples per run. That covers every route of `bob ref create`, including the
   meeting route and a capture ref job's worker that runs it. Every other construction
   site passes `None`: scans, `scan_json`, the `xlib/` intake drain, rename, reparent,
   overwrite, reference mutations, and tests. Trace the create path (`create.rs` →
   ingest/intake → `plan_single_pdf_sync` → `execute_pdf_sync_v2`) and list each
   construction site's classification in the commit body.
2. **Reading-task birth.** In `execute_v2_reading_action`, for
   `ReadingTaskAction::Insert` when `plan.kind == ReadingTaskKind::Birth` and
   `birth_minute` is `Some(m)`, take `created` from `m`'s date, so there is one clock,
   and pass `Some(m)` to `render_ref_task_line`. It gains `birth: Option<NaiveDateTime>`
   and stamps through `stamp_birth` after its existing close insertion, so a born-closed
   line reads `[created_at:: …] [created::D] [completion:: D] ^id`. `Reopen` inserts and
   anything without a producer minute pass `None` and keep today's `created` source.
   `render_ref_task_line` never writes `closed_at` here.
3. **Book birth.** `BookBirthPlanInput` gains `birth_minute`. `plan_book_birth` stamps
   the `^prj` owner and the first chapter (the lines that carry `[created::]`) through
   `stamp_birth`. `execute_v2_reading_action`'s `BookBirth` arm feeds the producer
   minute through `plan.book_birth`. Verify with a unit test that the owner's
   `[created::D] #hide ^prj` tail accepts the companion. If the resolver refuses it,
   leave the owner date-only and record a `PROPOSED FOLLOW-UP:`. Never hand-place.
4. **Book overwrite (y6.5 follow-up #1).** In `has_custom_fields` /
   `classify_protected`, accept exactly one `created_at` on the first chapter when
   `task_instants` reports it valid and its date equals `expected_created`. Any other
   `created_at` stays authored (protected): on a later chapter, invalid, duplicated, or
   on another day. In `plan_untouched_reconciliation`, regenerate the first chapter with
   the old chapter's valid minute as `birth_minute` (carried, not the overwrite run's
   clock: an overwrite is not a birth). With no valid old minute, pass `None`. The owner
   line stays byte-for-byte; `promote_task_line` stays date-only. Tests: an untouched
   overwrite of a stamped book keeps chapter 1's companion and regenerates; a companion
   on chapter 2 protects; a legacy unstamped book is unchanged.
5. **Tests.** `bob ref create` CLI tests (`tests/cli/highlights*`,
   `tests/cli/ref_library`, `src/native/highlights_ref/tests/*`) with a minute clock:
   open birth stamped; born-closed (`x`, `-`) birth stamped with no `closed_at`; book
   birth stamps `^prj` and chapter 1 only; `bob ref scan` / drain birth, reopen insert,
   and Highlights annotation tasks stay date-only. Update existing expectations that
   create-path births change.
6. **Docs.** `docs/ref.md` and/or `docs/highlights-ref-sync.md` (the reading-task birth
   line), `docs/books.md` (owner and first chapter at birth; overwrite carries the
   chapter minute), and the §Rollout bullet. Use `feat(ref):`, adding `!` only if a
   documented CLI or JSON output example changes.

## Mac Capture

No bob-mac-capture change is planned.
`Sources/CaptureCore/CaptureTogglePresentation.swift` strips every `[key:: …]` field
generically (underscore keys included), so preview text hides the companion.
`Tests/Fixtures/*.json` are pinned snapshots that `Scripts/generate-*-fixtures.sh`
records against a named bob revision, and nothing compares them to a live bob. If
`capture-births` finds a Mac fixture or test that does compare live bytes, update it in
bob-mac-capture (open with `/sase_repo`, read its `AGENTS.md`) and watch the exact-SHA
macOS CI run to green with `/sase_monitor`.

## Land agent

After all three phases close, the child land agent:

1. Verifies the tip: `just check` and `just docs-check` green; no `Cargo.toml` version
   or `CHANGELOG.md` edits; `docs/task-instants.md` §Rollout lists capture, project-note
   capture, Task Split, req carry, Keep, `bob ref create`, and book births.
2. Smoke-tests on a scratch vault with `BOB_NOW=2026-12-14 19:15:42`: one capture, one
   `%f` capture, and one recurring body show the expected bytes; `bob task split`
   stamps; a gmail-filed task stays date-only.
3. Runs `sase bead epic-symbols bob-cli-y6.9` and resolves any leftovers.
4. Closes `bob-cli-y6.9` with
   `sase bead close bob-cli-y6.9 --note "<what you verified, including the bench numbers>"`,
   carrying forward every phase's `PROPOSED FOLLOW-UP:` note.

No phase closes `bob-cli-y6.9`. No agent in this epic closes `bob-cli-y6` or marks the
parent plan done.

## Acceptance

- Capture at 19:15 writes `[created_at:: 2026-12-14T19:15] [created::2026-12-14]` left
  of any `priority` / `scheduled` / `^id`; a `%f` birth reads
  `[fresh::] [created_at::] [created::]`; a typed `[repeat::]` birth stays date-only;
  bullets, notes, reqs, and drawers never gain a companion.
- Dry-run JSON `task_line` and preview rows equal the written bytes. Capture lanes stay
  within budget, with before and after bench numbers recorded.
- Project-note residents are stamped; `^prj`, the placeholder, and authored `created`
  bodies are not.
- Task Split and Close Card req carry stamp each new task with the gesture's minute.
  SP1–SP69 are byte-identical, and the SP70+ `now` cases pass.
- Keep imports carry Keep's own instant in Bob's zone; an unparseable instant stays
  date-only.
- `bob ref create` reading tasks and book births (`^prj`, first chapter) are stamped.
  Book overwrite keeps a valid chapter 1 minute and still protects authored companions.
  Scans, drains, reopens, gmail, Highlights annotations, promotions, and migrations stay
  date-only.
- No `closed_at` is written anywhere by this epic, and no history is rewritten.
