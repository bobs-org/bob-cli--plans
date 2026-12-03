---
tier: epic
title: Gap Notes follow their stretch
goal: 'A Gap Note''s time always reads where its stretch starts. When x= or any Bob
  write records part of a noted gap, the note moves to the rest of its stretch. bob
  gaps check reports every note that is off its gap, and bob task reconcile (the bob
  tick tasks step) corrects the ones the ledger proves.

  '
phases:
- id: follow-core
  title: Follow engine, pin mover, vectors, capture, contract docs, and memory
  size: medium
  depends_on: []
  description: 'follow-core: pure follow engine (exact write rule plus proven ledger
    rule), write::move_pin, a Rust-only follow vector fixture, capture staging with
    additive gap_note.moved JSON and a human line, the Gap Notes contract docs, and
    the memory decisions.'
- id: gaps-check
  title: bob gaps check, bob gaps note -m, and list hints
  size: medium
  depends_on:
  - follow-core
  description: 'gaps-check: a read-only lint over a day or a Stats range with error/warning
    findings, exact fix commands, and exit 1 on errors; a -m/--move-to option on bob
    gaps note; proven-move hints in bob gaps list.'
- id: reconcile-follow
  title: Reconcile follows and repairs today's Gap Notes
  size: medium
  depends_on:
  - follow-core
  description: 'reconcile-follow: a follow pass after type agreement in bob task reconcile
    that applies write-basis and ledger-basis moves to today''s ledger under the existing
    guarded write, reports gap_notes_moved, and counts them in the bob tick tasks
    summary.'
decisions:
  memory_follow_record:
    ask: Supersede the covered-pin clause with a new decisions:gap-notes-follow-their-stretch
      record?
    memory:
    - decisions:gap-notes-are-pin-keyed-annotations
    - decisions:gap-notes-follow-their-stretch
    default: true
    corrects: Covered pins stay where they are and remain visible as covered.
    answer: true
  memory_glossary_gap_note:
    ask: Rewrite the covered-pin sentence in the glossary:gap-note strand?
    memory:
    - glossary:gap-note
    default: true
    corrects: A pin that a later session covers is kept, shown muted, and never moved.
    answer: true
proposed_by: bbugyi200.athena.1jn
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-03 13:35:01
status: done
bead_id: bob-cli-tv
---

- **PROMPT:** [prompts/202612/gap_notes_follow_their_stretch.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/gap_notes_follow_their_stretch.md)
- **BEAD:** [bob-cli-tv](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-tv/README.md)

# Gap Notes Follow Their Stretch

## Problem

The 2026-12-03 screenshot shows the gap. The daily note had a gap from 11:55 to 13:00
with the Gap Note `- **1155** More procrastinating and some bathroom time`. Bryan then
used `x=` to record a 15-minute READ session at 11:55, which wrote
`[x] (1155-1210 …) — READ`. The pin 11:55 now sits inside READ. The read-time join
therefore classifies the note as **covered**. Its extent pill disappears, the real
12:10–13:00 gap shows as unnoted, and the row still says 11:55. Capture only warns
`gap_note_covered`. The current contract says this is intended: `docs/gap-notes.md` says
covered pins are "kept, shown muted, never moved". The same rule appears in
`decisions:gap-notes-are-pin-keyed-annotations` and `glossary:gap-note`.

Bryan reads the bold time on a Gap Note row as the time the note's stretch starts. The
fix makes that reading true. When recorded time covers a pin, the note follows the part
of its stretch that is still unrecorded. A diagnostic reports notes that are off their
gap. `bob task reconcile`, which `bob tick` runs as its `tasks` step, corrects the ones
the ledger can prove.

## The rule (product contract)

> **A Gap Note's time is where its stretch starts. When recorded time covers the pin,
> the note moves forward to the first minute of its stretch that is still unrecorded.
> When nothing of its stretch is left, the note is spent: it stays as a muted covered
> row, and Bob never deletes authored prose.**

Terms come from the existing join (`src/native/gap_notes/join.rs`). A note's **stretch**
is its attached slice: from its pin to the next pin in the same gap, or to the gap's
end. For today's open tail, the stretch ends at now. The first note in a gap also owns
the gap's head; that rule is unchanged. A **real gap** is either a numbered gap of at
least `MIN_FILL_GAP_MINUTES` (5), or today's live open tail.

### Following (write basis: exact)

A Bob writer that knows the day's ledger before and after its own write uses this rule.
Today those writers are capture and reconcile's settle pass. The rule applies to each
note that was **attached before** the write and is **covered after** it:

1. Start at `m = pin`. While some post-write session contains `m`, set `m` to that
   session's end. Chained sessions, such as an `x=build2 x=fix3` stack, are walked
   through in one pass.
2. The note moves to `m` when all of these hold:
   - `m` is before the stretch's pre-write end.
   - The note would own at least 5 minutes from `m`. The 5-minute floor does not apply
     when the note continues today's live open tail. That happens when its pre-write
     stretch ran to the tail's live edge, which keeps growing.
   - The pin has no duplicate row, and the row is in the first `## Gaps` section.
3. Otherwise the note is **spent**. It stays covered, and capture keeps warning
   `gap_note_covered` exactly as it does today.

Stretches are disjoint, so two notes can never follow onto the same minute. A note never
moves backward, and it never moves into time that was not part of its own stretch.

### Repair (ledger basis: proven from the current ledger alone)

A covered note with no pre-write slice gets this rule. It covers hand edits, Obsidian
edits, `bob gcal sync` born-done meetings, and the existing covered row in the
screenshot. Let `S` be the session that contains the pin and ends latest, and let
`q = S.end`. The note moves to `q` only when all of these hold:

1. No session starts strictly inside `(pin, q)`. This rejects stacked or swallowed
   sessions that the ledger alone cannot attribute.
2. `q` starts a gap segment or today's live open tail.
3. The destination has **no attached note**. This keeps the repair from stealing time
   from another note, or from reviving a long-spent note into a stretch it never
   described.
4. The destination is a real gap (see the definition above).
5. No later covered pin inside `S` also qualifies; the latest pin wins.
6. The pin has no duplicate row, and the row is in the first section.

Anything else stays covered and is reported by `bob gaps check`. When both rules apply
to a note, they agree. This is because each repair condition is a special case of the
exact rule.

### Worked examples (each one becomes a vector)

| Ledger before                                               | Change                                          | Result                                          |
| ----------------------------------------------------------- | ----------------------------------------------- | ----------------------------------------------- |
| gap 11:55–13:00, note `1155`                                | capture READ 11:55–12:10 (the screenshot)       | `1155 → 1210`, owns 12:10–13:00 · 50m           |
| same                                                        | `x=build2 x=fix3` placed at 11:55 (11:55–12:20) | `1155 → 1220`                                   |
| same                                                        | whole-gap fill 11:55–13:00                      | spent; `gap_note_covered` as today              |
| same                                                        | fill 12:20–12:40                                | unchanged; the pin is not covered               |
| notes `1155` A, `1230` B                                    | fill 11:55–12:40                                | A spent (11:55–12:30 recorded); B `1230 → 1240` |
| notes `1155` A, `1230` B                                    | fill 11:55–12:10                                | A `1155 → 1210` (owns to 12:30); B unchanged    |
| gap 11:55–13:00, note `1155`                                | fill 11:55–12:57                                | spent (3 minutes left, under the floor)         |
| open tail since 12:10, note `1210`, now 12:30               | record 12:10–12:28                              | `1210 → 1228`; continues the tail               |
| covered `1155` in READ 11:55–12:10, gap 12:10–13:00 unnoted | reconcile repair                                | `1155 → 1210` (ledger basis)                    |
| covered `1155` under hand-typed 11:55–12:05 + 12:05–12:20   | reconcile repair                                | not proven; `check` reports it                  |
| covered `1155`, gap at 12:10 already noted                  | reconcile repair                                | not proven; `check` reports it                  |

### Decided, with reasons

- **Spent notes are kept, never deleted.** A time write must not destroy authored prose.
  `docs/capture.md` already promises that filling a noted gap never deletes the note,
  and `bob gaps check` makes cleanup one command.
- **Capture follows only what its own write covered.** It never repairs older covered
  notes. A capture report then shows only consequences of the draft Bryan just
  submitted. Reconcile owns ledger-basis repair.
- **Head alignment is out of scope.** Bob does not snap a mid-gap first pin to the gap's
  start. The join already gives that note the head, and snapping would break
  `bob gaps note -a HHMM` replacement: a repeated `-a 1240` would split the gap instead
  of replacing the note.
- **Repair runs only on today's ledger, inside `bob task reconcile`.** That is the
  ledger hygiene command `bob tick` already runs every 15 minutes, and it already
  settles events into sessions on today's ledger only. Past days get findings with an
  exact fix command, not silent rewrites.
- **No new config.** Following is correctness, not prompting, so `gaps.note_prompt: off`
  does not disable it.

## Governing decisions

- `decisions:gap-notes-are-pin-keyed-annotations`: pins stay the only stored identity;
  no ranges are stored. This plan replaces only its "covered pins stay where they are"
  clause (see the memory decisions).
- `decisions:gap-time-is-read-from-the-ledger`: following moves a pin. It never changes
  span, tracked time, Gap Time, coverage, or Worked.
- `decisions:gap-fill-tokens-pin-the-clock` and
  `decisions:named-clock-pins-record-their-placeholder`: `x=~HHMM` resolution and
  placeholder reuse are unchanged; following runs on the resulting ledger.
- `decisions:settled-events-fill-their-buffers`: reconcile's settled MEETs can cover a
  pin, so reconcile follows them on the write basis.
- `decisions:capture-keystrokes-have-latency-budgets`: `capture --dry-run` is a settle
  lane. The follow pass must reuse the before/after joins that `covered_warnings`
  already computes, so the lane gains no extra day-span work. Phase 1 states the lane
  cost with `scripts/dev/bench_capture` before and after.
- `decisions:mac-capture-is-a-thin-client`: every JSON change is additive. Mac Capture
  and the Obsidian plugins need no change, because they render the corrected file.
- `decisions:bob-cli-releases-ride-a-daily-train`: no version or CHANGELOG edits. Every
  change here is additive, so no commit needs `!`.

## Phase 1: `follow-core`: follow engine, pin mover, and capture

**Engine.** Add `src/native/gap_notes/follow.rs`. It is pure, with no I/O or clock
reads, and it is the single implementation of both rules:

- `plan(before: Option<&str>, after: &str, policy: &DaySpanPolicy, scope) -> FollowPlan`.
  - `scope = Write` applies the exact rule only.
  - `scope = Repair` applies the exact rule to notes attached in `before`, then the
    ledger rule to every other covered note.
- `FollowPlan` holds:
  - `updated`, the postimage.
  - `moves[]`, each with `from`, `to`, `text`, post-move `line`, the new stretch
    (`start`, `end`, `minutes`, `open`), and `basis` (`write` or `ledger`).
  - `spent[]`, the write-basis notes left covered.
- Expose `proven_move(contents, policy, pin)` (or an equivalent) so `bob gaps check` and
  `bob gaps list` can report the same ledger-basis answer without writing.

**Writer.** Add `write::move_pin(note, from, to) -> Result<String, MoveRefusal>`. It
works on the first section only. It rewrites the row's bold pin to canonical `**HHMM**`
and keeps the row's text and child subtree byte for byte. It moves the subtree to its
sorted slot with the same `insert_index` rule `upsert` uses. It preserves CRLF and the
section's line count. Refusals are `missing` (no exact row at `from`) and `taken` (`to`
already has a row). `from == to` is a no-op. Update the module doc in `write.rs`: "no
cross-row repair" still holds, and `move_pin` is the one explicit row move.

**Vectors.** Add a Rust-only fixture, `tests/fixtures/gap_notes/follow_vectors.json`,
with documented `schemas`. Do not add groups to the shared `vectors.json`, because the
JavaScript twin copies that file byte for byte and its loader may reject unknown groups.
The new fixture has two groups:

- `move`: the writer cases. These are sorted reinsertion up and down, children kept,
  CRLF, `missing`, `taken`, and the no-op.
- `follow`: the planner cases. Every row of the worked-examples table, plus duplicate
  pins, a row in a duplicate section, a past-day (`is_today: false`) repair, and
  idempotence (planning the postimage again yields no moves).

Load the fixture with the same strict typed-loader pattern as
`src/native/gap_notes/vectors.rs`: unknown groups, runners, and modes are errors.

**Capture.** In `src/native/capture/gap_note.rs`, add a follow step. Call it from
`src/native/capture/mod.rs` before `stage_gap_note`, so `-g` and the offer engine see
the followed ledger. The step:

- Runs only when the day file changed (`original_target != updated_target`), with
  `scope = Write`, `before = original_target`, and `after = updated_target`, using
  today's `DaySpanPolicy` at the same `now` the existing code uses.
- Writes `updated` back into the staged day file, so the move commits in the same atomic
  batch.
- Computes the before and after joins once and shares them with `covered_warnings`.
  After following, only spent notes are attached-before and covered-after, so the
  existing `gap_note_covered` warning text and code stay unchanged.

Capture output:

- **JSON.** `gap_note` gains
  `moved: [{from, at, text, line, start, end, minutes, open}]`. Omit `moved` when it is
  empty. `gap_note` is now present when `offer`, `written`, or `moved` is non-empty.
  Existing goldens stay byte-identical. Dry runs still omit `gap_note`, but the dry-run
  postimage includes the move.
- **Human.** Print one dim line per move, after the success lines and before the offer
  hint: `◦ gap note 11:55 → 12:10 · More procrastinating and some bathroom time`. In a
  dry run, print `◦ would move gap note …`.

**Tests.** Add tests in `tests/cli/capture/gap_note.rs`:

- The screenshot case, by placed record, asserting the file bytes, the `moved` JSON, and
  the human line.
- A chained stack.
- A whole-gap fill, which keeps the existing `filling_a_noted_gap_warns_covered`.
- A small remainder that is spent.
- An open-tail continuation.
- `-g` together with a move.
- Dry-run postimage.

Run `scripts/dev/bench_capture` for the `capture --dry-run` lane before and after, and
put both numbers in the commit body.

**Docs and memory.**

- `docs/gap-notes.md`:
  - Replace "kept, shown muted, never moved" in the intro with the rule.
  - Add a `## Following covered notes` section with both rules, the floor, spent notes,
    and the worked-examples table.
  - Update the Capture section (`moved`, the human line).
  - Update the writer rules (`move_pin`) and the conformance vectors section (the new
    fixture).
- `docs/capture.md` § Filling gaps: a partial fill moves the note to the rest of its
  stretch, and a whole fill still warns `gap_note_covered`.
- `docs/reference/json-outputs.md`: capture `gap_note.moved`.
- Apply the memory decisions below, using the `/sase_memory_write` skill. Then run
  `sase memory init` and `just docs-gen`, which regenerates `docs/develop/decisions.md`
  and `docs/reference/glossary.md`.

> [!decision] memory_follow_record Add the strand
> `decisions:gap-notes-follow-their-stretch` as an accepted record titled "Gap Notes
> Follow Their Stretch". It has Applies to, Claim (the rule above), Why, Rejected, Cost,
> Reopens when, and Evidence. Why: Bryan reads the time as the start of the stretch, and
> a covered pin hid a real 50-minute noted gap. Rejected: keeping covered pins in place,
> deleting spent notes, and head snapping. Cost: the ledger rule cannot attribute
> stacked hand edits, so some covered notes still need `bob gaps check`. Evidence: this
> plan and the 2026-12-03 screenshot report. Link back with
> `[[decisions:gap-notes-are-pin-keyed-annotations]]`.
>
> In the same change, mark `decisions:gap-notes-are-pin-keyed-annotations` with
> `metadata.status: superseded-in-part` and
> `superseded_by: decisions:gap-notes-follow-their-stretch`. Add one back-link line
> saying that covered pins now follow their stretch (see
> `[[decisions:gap-notes-follow-their-stretch]]`). Do not edit the accepted body
> otherwise.

> [!decision] memory_glossary_gap_note In `sase/memory/glossary/gap-note.md`, replace "A
> pin that a later session covers is kept, shown muted, and never moved." with this
> sentence: "When recorded time covers a pin, the note moves forward to the rest of its
> stretch; a note whose whole stretch is recorded is spent: kept, shown muted, never
> deleted."

**Done when:** `just check` (or the repo's full test and lint gate) and
`just docs-check` pass, and the worked-examples vectors are green.

## Phase 2: `gaps-check`: `bob gaps check`, `bob gaps note -m`, and `list` hints

Depends on `follow-core`. Read `sase/memory/cli_rules.md` first. Every long option needs
a short alias, options stay alphabetical, and the help must be excellent.

**`bob gaps check [-b DIR] [-D DAY | -r RANGE] [-f human|json]`** is a read-only lint.
Register it in `GAPS_MEMBERS` in `src/runner.rs`, alphabetically before `list`. Add it
to the completion tree and to `GAPS_AFTER_HELP` examples.

- **Scope.** The default is today. `-D` takes the same day values as `list`. `-r` takes
  the Stats range spelling that `bob gaps list -r` uses, resolved through the Stats
  range resolver, and checks every existing daily note in that range, including today
  when the range includes it. `-D` and `-r` conflict. A note without `## Gaps` yields no
  findings.
- **Findings.** Build them from the join plus `follow`:

  | Code                                     | Severity | Notes                                                                                                                                 |
  | ---------------------------------------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------- |
  | `covered`                                | error    | Carries `session {name, start, end, line}`. Carries `move_to {at, start, end, minutes, open}` only when the ledger rule proves a move |
  | `before_span`, `after_span`, `no_span`   | error    | Outside notes                                                                                                                         |
  | `duplicate_pin`, `malformed`, `indented` | error    | Row problems                                                                                                                          |
  | `future`                                 | warning  |                                                                                                                                       |
  | `too_long`, `duplicate_section`          | warning  |                                                                                                                                       |

  Each note finding has `line`, `at`, `text`, and `message`. When a command can fix it,
  the finding also has `fix`, an exact runnable command, with `-D YYYY-MM-DD` added when
  the day is not today:

  | Finding                       | `fix`                                         |
  | ----------------------------- | --------------------------------------------- |
  | Proven move                   | `bob gaps note -a 1155 -m 1210`               |
  | Other covered or outside note | `bob gaps note -a 1155 -c`                    |
  | Row problems                  | none (hand edits); the message names the line |

- **Exit codes** follow the `bob notebooks check` convention: 1 on any error, 0 for a
  report that is clean or has only warnings, and 2 for usage errors.
- **JSON:**

  ```
  {schema_version: 1, ok, days: [{date, path, findings: [...]}],
   counts: {days_checked, days_with_findings, errors, warnings, movable}}
  ```

- **Human output** is colored through `Styler`, and degrades under `NO_COLOR` and pipes:

  ```
  Gap Notes check · Thu Dec 3
    ✗ 11:55  More procrastinating and some bathroom time
             covered by READ 11:55–12:10 → moves to 12:10 · 12:10–13:00 · 50m
             bob gaps note -a 1155 -m 1210   · reconcile moves it on its next run
    ! 13:30  Walk — in the future
  ✗ 1 error · 1 warning · 1 movable
  ```

  - Error markers (`✗`) are red, warning markers (`!`) are yellow, and the times are
    bold.
  - The reason is dim, and the fix command is cyan.
  - Only today's movable rows get the "reconcile moves it" aside.
  - A clean day prints `✓ Gap Notes check · Thu Dec 3 · N notes, all on their gaps`.
  - A range groups only the days that have findings, under date headings, and ends with
    `N days · E errors · W warnings · M movable`.

**`bob gaps note -m/--move-to HHMM`** with `-a FROM` moves one note through
`write::move_pin`. It keeps the text and children.

- **Arguments.** `-m` requires `-a`, and conflicts with `-c` and with TEXT.
- **Checks.**
  - `FROM` must be an exact row; otherwise the command fails with `gap_note_missing`.
  - `TO` must pass the existing `validate_pin`, which gives the same refusals and
    nearest-gap hints.
  - `TO` must not already hold a pin; otherwise the command fails with
    `gap_note_pin_taken`.
- **Output.**
  - `-d` previews the move. Writes go through the existing `commit_note` stale-preimage
    guard.
  - The JSON receipt gains `moved_from`, which is omitted for other operations.
  - Human output: `Moved 11:55 → 12:10 (12:10–13:00 · 50m): …`.

**`bob gaps list`.**

- Covered rows under "Not on a gap" append ` → HH:MM` when a move is proven.
- The block ends with a dim `bob gaps check explains and fixes these`.
- In list JSON, `covered[]` entries gain an optional `move_to`.

**Tests.**

- CLI tests for check: clean, covered-movable, covered-unprovable, outside, malformed, a
  range across days, exit codes, and JSON shape.
- Tests for `-m`: success, `missing`, `taken`, invalid TO, and dry run.
- A test for the list hint.
- The help test for sorted public options, extending the existing
  `list_and_note_help_are_built_with_sorted_public_options`.

**Docs.**

- `docs/gap-notes.md` CLI section.
- `docs/reference/json-outputs.md`: gaps check and `moved_from`.
- Run `just docs-gen` to regenerate `docs/reference/cli/gaps.md`.

## Phase 3: `reconcile-follow`: the tick auto-correct in `bob task reconcile`

Depends on `follow-core`. Can run in parallel with `gaps-check`.

**Pass.** In `src/native/task_status_hooks/sync.rs`, add a gap-note follow pass right
after `apply_type_agreement`, modeled on it:

- **Input.** Take the selected daily ledger's composed output, or its contents when no
  output exists yet.
- **Plan.** Run
  `follow::plan(Some(<daily bytes as read>), <composed daily>, policy, Repair)`:
  - When the selected daily's date equals the planning date, use today's policy at
    `planning_now`; otherwise use the past policy.
  - Settle-covered notes follow on the write basis, and older covered notes repair on
    the ledger basis.
- **Writes.** Stage `updated` into the daily output. A move makes the daily note
  structural, so it obeys the existing quiet period, the stale-input guard, recovery
  copies, and dry run with no special case. Reconcile reads no gaps config.

**Output.**

- `SyncResult.gap_notes_moved: [{from, at, text, line, start, end, minutes, open, basis}]`.
  `schema_version` stays 1.
- The human section prints `◦ moved gap note 11:55 → 12:10 · <text>` (`would move` under
  `--dry-run`), with `(ledger)` dimmed after ledger-basis moves.
- Add moves to `change_count` in `output.rs`.
- In `src/native/tick/adapters.rs`, add `gap_notes_moved` to the `tasks` step's counted
  keys.
- Reconcile reports only moves. Unprovable covered notes belong to `bob gaps check`, so
  tick logs do not repeat them every 15 minutes.

**Tests.** Add tests under `src/native/task_status_hooks/tests/` and
`tests/cli/task_status_hooks`:

- The screenshot ledger repaired on the ledger basis.
- A settled off-clock MEET covering a pin, followed on the write basis.
- The unprovable cases left alone.
- Dry run writes nothing but reports the move.
- A second run is a no-op.
- Quiet-period deferral still applies.

**Docs.**

- `docs/task-status-hooks.md`: add a bullet to "In practice it:", a
  `### Gap Notes follow their stretch` subsection, and the Output and JSON fields.
- `docs/tick.md`: one sentence saying the `tasks` step also keeps today's Gap Notes on
  their stretch.

## Out of scope

- Obsidian plugin and Mac Capture rendering changes. They render the corrected file and
  ignore additive JSON. If Bryan later wants a live "moved" toast, that is a follow-up.
- Head snapping (see "Decided, with reasons") and deleting spent notes.
- Making `bob gcal sync` follow on the write basis. Tick runs reconcile right after
  intake, and the ledger rule covers single-cluster MEETs.
