---
tier: tale
title: Named clock-pinned x= records reuse their placeholder
goal:
  A named x=NAME~HHMM past record records the same-named open placeholder and its Task
  Links, exactly like x=NAME~, instead of creating a fresh row.
size: medium
decisions:
  unnamed_clock_fill:
    ask:
      What should an unnamed clock pin (`x=~HHMM`, the spelling every Gap Time fill
      token uses) record?
    choices:
      fresh:
        A fresh unnamed row as today; Gap Time fill tokens never borrow planned work
      placeholder:
        The next non-MEET placeholder and its links, like `x=~`; fills may record
        planned work
    default: fresh
    why:
      Fill vectors seed a LATER placeholder to prove fills never borrow; no name, no
      session
    answer: fresh
  memory_clock_pin_supersession:
    ask:
      Supersede part of `decisions:gap-fill-tokens-pin-the-clock` with a new
      named-clock-pin record?
    memory:
      - decisions:gap-fill-tokens-pin-the-clock
      - decisions:named-clock-pins-record-their-placeholder
    corrects: Clock-pinned fills never consume planned placeholders.
    default: true
    answer: true
proposed_by: bbugyi200.athena.1ig
proposed_with: claude/opus
decided_by: reviewer
decided_via: telegram
create_time: 2026-12-01 08:53:21
status: wip
---

# Named clock-pinned `x=` records reuse their placeholder

## Problem

A clock-pinned past record such as `x=build1~0755` always writes a brand-new closed row.
Bryan's screencast (2026-12-01) shows it. The day has a planned `- [ ] () — BUILD`
placeholder with five Task Links and a READ placeholder. `x=build1~` (tail suffix)
records that BUILD placeholder in place: the links get 🍅, the close outcomes apply, and
the five open tasks carry to a new `BUILD` continuation. `x=build1~0755` instead
previews `+ [x] (**0755-0800** [t:: 5m]) — BUILD` on a new row, reports "No Task Links —
the session simply closes", and leaves the BUILD placeholder and its links untouched.
The suffix should only say _when_. It should not change _which_ session gets recorded.

## Root cause

`src/native/capture/plan.rs` (the `x=` stack loop, around line 761) sends every member
of a stack containing any clock pin to
`pomodoro_past::resolve_clock_member_target(&member.spec)`. That function never reads
the ledger: it always returns `(usize::MAX, name, PastTargetSource::Created, None)`, so
`record_one_member` inserts a fresh row. This was deliberate at the time.
`decisions:gap-fill-tokens-pin-the-clock` says "Clock-pinned fills never consume planned
placeholders", and `docs/capture.md` says a named clock member "creates its own row even
when the name matches a planned or running session". This plan reverses that for
**named** members. Unnamed members are covered by the `unnamed_clock_fill` decision.

Governing decisions:

- `decisions:gap-fill-tokens-pin-the-clock`: partly superseded here (see Memory).
  Everything else stays: clock pins, whole-gap untyped fills, the off-clock
  counted-links rule, and refusing stale or occupied pins.
- `decisions:open-pomodoro-names-follow-task-links`: reusing a placeholder goes through
  the existing close path, so open names keep agreeing with their links.
- `decisions:task-lanes-are-sticky`: recording the placeholder's links has the same lane
  effects as `x=build~` today. Nothing new.
- `decisions:mac-capture-is-a-thin-client`: Bob Mac Capture renders bob's dry-run
  preview, so no client change is needed.
- `decisions:bob-cli-releases-ride-a-daily-train`: no `Cargo.toml` version or
  `CHANGELOG.md` edits. No CLI flag or JSON shape changes (`target.source` already has
  `placeholder`), so commit as `fix(capture): …` without `!`.

## Change

### 1. Resolver (`src/native/capture/pomodoro_past.rs`)

Change `resolve_clock_member_target` to take the staged day text,
`resolve_clock_member_target(staged: &str, spec: &PomodoroPastSpec)`, and rewrite its
doc comment. Rules:

- Scan `staged`. A missing `## Pomodoros` section errors exactly like
  `resolve_member_target`.
- **Named member.** Select among open _untimed_ entries only: drop open timed rows
  (running or overdue) from the candidate set before calling
  `capture_pomodoros::select_capture_name(…, spec.name_is_literal)`. Then a running
  namesake never refuses and never shadows a later placeholder of the same name. Keep
  the legacy selection rules: whole slug, then prefix, in document order, and key
  equality for `#"…"` literals.
  - `Found(entry)` returns
    `(entry.line - 1, entry.name or canonical, PastTargetSource::Placeholder, None)`,
    the same tuple `resolve_member_target` builds for its placeholder branch. Share a
    small helper instead of duplicating it.
  - Anything else (only a running namesake, only a completed namesake, or no match)
    keeps today's result: a fresh row with the canonicalized typed name
    (`PastTargetSource::Created`, no did-you-mean warning). JSON for those cases stays
    byte-identical.
- **Unnamed member.** Follow the `unnamed_clock_fill` decision:

  > [!decision] unnamed_clock_fill = fresh Keep today's result:
  > `(usize::MAX, String::new(), Created, None)`. `day_span_fills.rs`,
  > `docs/gap-time.md` "Fills", and every untyped fill hint stay as they are.

  > [!decision] unnamed_clock_fill = placeholder Use
  > `capture_pomodoros::next_future_pomodoro(&scan)`. If it exists and is not a MEET
  > name (same `is_meet_name` check as the legacy branch), return it as `Placeholder`.
  > Otherwise return a fresh unnamed row. Never refuse, so fill tokens stay "executable
  > or absent". Then also update `tests/cli/capture/day_span_fills.rs`: its `LATER`
  > sentinel is now borrowed, so `assert_executes` and the committed-geometry test must
  > expect `target.source == "placeholder"`, a LATER-named recorded row, and the
  > consumed placeholder line. Also reword `docs/gap-time.md` "Fills" ("on a fresh row")
  > and the `x=~HHMM` rows in `docs/capture.md`.

In `plan.rs`, pass `&staged` (already read per member just above the call) to the clock
resolver. Because `staged` is re-read per member, a run like `x=build1~0755 x=build2`
resolves its second member against the first member's carried continuation, exactly like
a non-clock stack.

`record_one_member` should need no change. A `Placeholder` target takes the proven
legacy path: `write_window` into the placeholder; requested `@route:id` links appended
after its existing lineup; close outcomes; `file_recorded_block`, which files the closed
block chronologically and leaves the carried continuation at the source slot; and the
`Recorded`/`Linked`/`Next` block refs. Fresh rows keep using
`insert_named_placeholder_allowing_multiple_open` (`preflight.clock_pinned`), which
still matters for the running-namesake fallback. If any clock-only branch in preflight
or overlap checking assumes a `Created` target, fix it there and add a test.

### 2. Tests

Add or update CLI tests in `tests/cli/capture/pomodoro_past_clock.rs` (fixtures use
`BOB_NOW`/`BOB_DAY_FILE` as the file already does):

- **Screencast regression.** Day: `- [x] (**0805-0830** [t:: 25m]) — PLAN`, then
  `- [ ] () — BUILD` with two child Task Links to open tasks, then `- [ ] () — READ`
  with one link. Now is 08:40. `x=build1~0755` must report
  `target.source == "placeholder"`, name BUILD, window 0755–0800. The written note must
  hold one closed BUILD 0755–0800 row filed before PLAN, carrying both links, plus a
  carried BUILD continuation with the open links. There must be no extra fresh BUILD
  row, and READ must be byte-identical.
- **Parity with the tail suffix.** On fresh copies of that fixture, `x=build1~0830` and
  `x=build1~` both record 0830–0835. Assert the resulting day files are byte-identical.
  This is the behavior contract in miniature: the suffix says when, not what.
- Rewrite `clock_named_and_unnamed_leave_placeholders_and_children_intact`.
  `x=chore~0800` now records the CHORE placeholder (`placeholder`, CHORE 0800–0830, its
  `[[bob#^t1]]` link recorded) and creates no second CHORE row. Keep the `#"DEEP WORK"`
  sub-case (no placeholder, so `created`), and split it into its own test if that reads
  better.
- `clock_stacks_are_all_or_nothing_and_lay_out_in_both_directions`: in
  `x=2email~0800 x=read` the READ member is now `placeholder`, while EMAIL stays
  `created`. Same for `x=email x=2read~0830+`. Keep the windows and the `no room`
  refusal unchanged.
- **Running namesake.** A running `- [ ] (**0900-** …) — BUILD` (or a timed open row)
  placed before a `- [ ] () — BUILD` placeholder: `x=build~0800` records the placeholder
  and leaves the running row untouched. With no placeholder, the same token still
  creates a fresh row (existing behavior; keep or extend the current coverage).
- **Completed-only namesake.** `x=plan~0800` with only a completed PLAN still creates a
  fresh row (`created`).
- **All-link tail on a reused placeholder.** Use a named clock member plus `@route:id`
  whose name matches a placeholder that already links another task. The new link appends
  after the existing lineup and nothing is relocated from other placeholders. Put this
  in `tests/cli/capture/pomodoro_past_links.rs` if it fits that file better.
- Leave unnamed tests (`clock_start_pin_fills_…_fresh_row`,
  `clock_unnamed_creates_without_a_planned_placeholder`, `day_span_fills.rs`) unchanged
  under `fresh`. Under `placeholder`, update them as the callout says.

Add a focused unit test for the resolver's named branch next to the existing
`pomodoro_past` unit tests, if a test module exists there. Then run the whole capture
suite, since `complete_past_fills.rs` and `pomodoro_past_links.rs` dry-run clock tokens
against fixtures that may hold same-named placeholders. Fix any expectation that encoded
the old fresh-row rule, and note each one in the commit message.

### 3. Docs (behavior contract, per the `docs.md` route)

`docs/capture.md`, "Recording a past Pomodoro":

- Replace the sentences starting "Every member of a clock-pinned run instead creates a
  fresh row" through "Neither target selection nor recording borrows a placeholder's
  children." New rule: a named clock member resolves among open placeholders like any
  named token (whole slug, else prefix) and records the match in place with its Task
  Links, close outcomes, and carried continuation. With no matching placeholder (only a
  running or completed namesake, or none) it creates its own row and never refuses a
  running namesake. State the unnamed rule the decision selects.
- Update the example rows: `x=chore~0800` (now from the CHORE placeholder, with its
  link), `x=2email~0800 x=read` and `x=email x=2read~0830+` (EMAIL created, READ from
  its placeholder). Leave the unnamed `x=~0800`, `x=~0830+`, `x=~0900`, and `x=~0000`
  rows alone unless the decision is `placeholder`.
- "Filling gaps": "records LUNCH … on a fresh row and attaches the standing task"
  becomes a fresh row, or the open LUNCH placeholder with the standing task appended
  after its lineup.

`docs/gap-time.md` "Fills" changes only under `placeholder`. Then run `just docs-gen`
(it regenerates `docs/develop/decisions.md` from memory) and `just docs-check`.

### 4. Memory (via `/sase_memory_write`, only if `memory_clock_pin_supersession` is accepted)

> [!decision] memory_clock_pin_supersession Both edits land together: the old record's
> `superseded_by` must point at a record that exists.

- Add `sase/memory/decisions/named-clock-pins-record-their-placeholder.md`, matching the
  shape of its sibling records (keyword, summary, `metadata.status: accepted`, Applies
  to / Claim / Why / Cost / Reopens when / Evidence).
  - **Claim:** a named clock-pinned `x=NAME~HHMM` member records the open untimed
    placeholder that name selects (with its Task Links, close outcomes, and carried
    continuation, exactly like `x=NAME~`), and creates its own row only when no
    placeholder matches. Add the unnamed rule the decision chose.
  - **Why:** the placement suffix says when, not what. Bryan's 2026-12-01 report: a
    clock pin "create[s] a new pomodoro instead of using the existing one (and the task
    links it contains)".
  - **Rejected:** always-fresh named fills (they drop the planned lineup and leave a
    stale placeholder).
  - **Evidence:** this plan and its landing commit.
  - Link `[[decisions:gap-fill-tokens-pin-the-clock]]`.
- In `gap-fill-tokens-pin-the-clock.md`, set `metadata.status: superseded-in-part` and
  `superseded_by:` the new record. Append one back-link line to the body (for example
  "Superseded in part: a named clock pin now records its same-named open placeholder;
  see [[decisions:named-clock-pins-record-their-placeholder]]."). Do not reword the
  accepted body.
- Run `sase memory init` to republish. The glossary's Gap Time entry stays true and
  needs no edit.

## Acceptance

- In the screencast scenario, `x=build1~0755` dry-run and commit record the BUILD
  placeholder (`placeholder` source, its links recorded, continuation carried), and
  `x=build1~0830` leaves a byte-identical note to `x=build1~`.
- Named clock members with no matching placeholder, and every unnamed clock member under
  `fresh`, produce byte-identical output to today.
- `just check` and `just docs-check` pass.
