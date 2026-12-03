---
tier: epic
title: Stamped record notes
goal: 'Every first-level `## Notes` bullet in a `dated_notes: true` album reads `*YYYY-MM-DD
  HH:MM* — body`. New notes carry the minute they were written, every existing note
  in the vault carries a `00:00` stamp, the stamp renders in italics everywhere Bryan
  reads a record, and the vault keeps itself in that shape.

  '
phases:
- id: stamp-writer
  title: Minute stamps in the record-note writers
  depends_on: []
  size: medium
  description: 'stamp-writer: replace the `YYYY-MM-DD: ` prefix with the italic `*STAMP*
    — ` lead in `bob records new|update` and capture, accept date-colon backdates,
    share one clock read per gesture, and update tests and docs.'
- id: tidy-restamp
  title: bob records tidy restamps date-colon notes
  depends_on:
  - stamp-writer
  size: medium
  description: 'tidy-restamp: teach tidy (and therefore nightly) to rewrite legacy
    date-colon `## Notes` bullets in dated albums to the canonical lead, with additive
    JSON and human reporting, verification, tests, and docs.'
- id: vault-restamp
  title: One-time vault migration
  depends_on:
  - tidy-restamp
  size: small
  description: 'vault-restamp: run the new tidy against ~/bob for the date-colon bullets,
    convert the legacy Zettel and undated bullets with a one-off script, verify, and
    publish through vault-sync.'
- id: mac-stamp-preview
  title: Italic stamps in Mac Capture record previews
  depends_on:
  - stamp-writer
  size: small
  description: 'mac-stamp-preview: render the canonical stamp lead as an italic, secondary-tone
    stamp in the record-note preview body and update diff lines of bob-mac-capture
    instead of literal asterisks.'
decisions:
  zettel_header:
    ask: When the 49 legacy Zettel note bullets in eat/ get stamps, what happens to
      their `YYMMDD#SEQ LID::N` header?
    choices:
      drop: Clean `*2024-06-03 00:00* — Great burger! ^z-…`; block ID and vault git
        keep the header
      keep: Lossless `*2024-06-03 00:00* — 240627 240603#1G LID::5 Great burger! ^z-…`;
        noise stays
    default: drop
    why: The stamp carries the date and the ^z block ID repeats the Zettel ID, so
      the header is noise.
    answer: drop
  decision_record:
    ask: Should we add a `record-notes-are-stamped-at-write` record to the decisions
      web?
    memory:
    - decisions
    default: false
    answer: false
proposed_by: bbugyi200.athena.1jo
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-03 13:31:59
status: done
bead_id: bob-cli-tu
---

- **PROMPT:** [prompts/202612/stamped_record_notes.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/stamped_record_notes.md)
- **BEAD:** [bob-cli-tu](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-tu/README.md)

# Plan: Stamped record notes

## Context

Albums with `record.dated_notes: true` prefix each first-level `## Notes` bullet that
Bob writes with `YYYY-MM-DD: ` (`render_note_bullet` and `has_date_prefix` in
`src/native/records/render.rs`). Create gets the date from `request.now.date()`
(`src/native/records/plan.rs`); update gets it from `PlanUpdateRequest.today`. Bryan
wants a datetime there instead, styled so it stands out, and wants every existing record
note converted with `00:00` as the time.

Vault census on 2026-12-03 (`~/bob`):

| Album            | dated | `YYYY-MM-DD: ` bullets | Legacy Zettel bullets | Undated bullets                                                   |
| ---------------- | ----- | ---------------------- | --------------------- | ----------------------------------------------------------------- |
| adventures       | yes   | 49                     | 0                     | 0                                                                 |
| eat              | yes   | 15                     | 49                    | 1 (`track_5.md`, with 2 nested children)                          |
| movies           | yes   | 2                      | 0                     | 0                                                                 |
| sase_blog_zettel | yes   | 17                     | 0                     | 1 (`microsoft_ceo_thinks_model_agnostic_architecture_is_good.md`) |
| subscriptions    | yes   | 47                     | 0                     | 0                                                                 |
| tv               | yes   | 1                      | 0                     | 0                                                                 |
| podcasts         | no    | —                      | —                     | out of scope (dated notes off)                                    |

All 49 Zettel bullets have the shape
`- [MODIFIED ]YYMMDD#SEQ LID::N BODY ^z-yymmdd-seq`, and in each one the Zettel ID
matches its block ID (`240603#1P` ↔ `^z-240603-1p`). Eleven of them have lazy
continuation lines. The `## Source` code fences in `eat/` hold similar lines. They are
code, not notes, and must never change.

Consumers: no bob-plugins code parses the prefix (the album schema card only toggles
`dated_notes`), and the note-snapshot print path renders Markdown emphasis natively. Bob
Mac Capture's record preview renders bullet text through `TaskDisplayText`, so it would
show literal asterisks unless the `mac-stamp-preview` phase teaches it the lead.

Governing decisions:

- `decisions:task-log-entries-are-stamped-at-write` is the stamp precedent:
  `*STAMP* — BODY`, a `YYYY-MM-DD HH:MM` local write minute, and one clock read per
  gesture. Record notes adopt the same grammar on purpose. They differ in one way, at
  Bryan's explicit request: existing record notes are backfilled with `00:00`, while
  task logs are never backfilled.
- `decisions:mac-capture-is-a-thin-client`: bob writes the bytes, and the Mac only
  changes how those bytes are presented.
- `decisions:capture-keystrokes-have-latency-budgets`: the writer change touches the
  `capture --dry-run` and `capture-parse` lanes, so the stamp-writer phase states its
  lane cost.
- `decisions:bob-cli-releases-ride-a-daily-train`: never edit the `Cargo.toml` version
  or `CHANGELOG.md`. The tidy JSON change is additive, and no CLI or JSON contract
  breaks, so commits carry no `!`.

## Design

### The stamp

```markdown
## Notes

- _2026-12-03 12:59_ — Maps to the following SWE journey: (0) Unable to submit…
- _2025-07-03 00:00_ — Visited during the July 2025 beach vacation.
```

- **Lead.** `*`, STAMP, `*`, space, em dash (U+2014), space, then the body. This is the
  task-log grammar, so record notes and Work, Schedule, and Rotten logs read as one
  family across the vault.
- **STAMP.** `YYYY-MM-DD HH:MM`: zero-padded, 24-hour, local, seconds truncated. It
  comes from Bob's resolved clock (`bob_env::current_datetime()`, which honors `BOB_NOW`
  and the configured timezone). Reuse `task_log_stamp::task_log_stamp` and
  `parse_task_log_stamp`; do not add a second stamp formatter.
- **`00:00` means "time unknown".** Migrated and backdated-without-time notes carry it.
  A note really written at midnight looks the same. That cost is accepted and
  documented.
- **Why italics plus an em dash.** Markdown emphasis renders as italic in Obsidian
  Reading view and Live Preview, in print and PDF, and on GitHub, and still reads
  cleanly as plain text. It needs no plugin, and the em dash gives the stamp its own
  visual column before the prose. Rejected alternatives:
  - `*STAMP*:`, because the colon after the closing asterisk clutters.
  - Bold, which already means drawer and title.
  - Plugin-only CSS, which is invisible in print, on the Mac, and without the plugin.
  - Relative display such as "2 days ago", which goes stale.
  - Seconds or offsets in the stamp.

### Scope (unchanged)

Only first-level ordinary note bullets under `## Notes` in albums with
`dated_notes: true` carry a stamp. Nested children, bullets in named sections (the
`## Future Work` groups made from bold containers), and albums without `dated_notes`
stay exactly as today.

### Writer rule

For each first-level note text written into a dated album:

1. **Canonical lead** (`*YYYY-MM-DD HH:MM* — ` plus a nonblank body): written verbatim.
2. **Date-colon lead** (`YYYY-MM-DD: ` or `YYYY-MM-DD HH:MM: ` with a valid calendar
   date and time, plus a nonblank body): rewritten to the canonical lead, with `00:00`
   when no time was typed. This is how Bryan backdates: a `- 2025-07-03: Went for lunch`
   capture child or `-n` note keeps its own date.
3. **Anything else**: written as `*NOW* — text`.

Conformance vectors (dated album, write minute `2026-12-03 12:59`). Mirror these as unit
tests:

| #   | Note text in                             | Written line                                              |
| --- | ---------------------------------------- | --------------------------------------------------------- |
| W1  | `Spicy tuna was great`                   | `- *2026-12-03 12:59* — Spicy tuna was great`             |
| W2  | `*2025-07-03 18:30* — Dinner`            | `- *2025-07-03 18:30* — Dinner`                           |
| W3  | `2025-07-03: Lunch`                      | `- *2025-07-03 00:00* — Lunch`                            |
| W4  | `2025-07-03 18:30: Dinner`               | `- *2025-07-03 18:30* — Dinner`                           |
| W5  | `2025-02-30: Typo`                       | `- *2026-12-03 12:59* — 2025-02-30: Typo`                 |
| W6  | `2025-07-03 24:10: Late`                 | `- *2026-12-03 12:59* — 2025-07-03 24:10: Late`           |
| W7  | `\[ ] copied checkbox` (clip row)        | `- *2026-12-03 12:59* — \[ ] copied checkbox`             |
| W8  | `First visit` + children `oat latte`     | `- *2026-12-03 12:59* — First visit` then `  - oat latte` |
| W9  | `2025-07-03: Lunch` in a non-dated album | `- 2025-07-03: Lunch`                                     |
| W10 | named-section child `try decaf`          | `- try decaf` under its `## Title`                        |

### One stamp per gesture

- `bob records new` and `bob records update` read the clock once per run.
- `bob capture` uses the batch's single `now` (read once in `plan_capture_batch_inner`,
  `src/native/capture/plan.rs`) for every record create and update in the draft. The
  stamp is byte-identical across records and equals the Work and Schedule Log minute of
  the same run.
- `capture-parse` overlays reuse the clock read they already make, so no new read is
  added. `capture --dry-run` renders the bytes a commit at that minute would write.

### Convergence through `bob records tidy`

Tidy gets a third rule, and `bob nightly` step 10 runs tidy's lock-free core, so the
vault converges on its own. An older bob (the Mac's binary until the release train
reaches it) and hand-typed `- 2026-12-03: …` lines keep producing the legacy form;
nightly tidy fixes both without anyone remembering a migration.

- **What it rewrites.** In albums whose record type has `dated_notes: true`, a column-0
  `- ` bullet with a date-colon lead (as in the writer rule) and a nonblank body is
  rewritten to the canonical lead. The bullet must sit between a level-2 `## Notes`
  heading and the next level-1 or level-2 heading, outside fenced code.
- **What it never touches.** Canonical bullets, undated bullets, nested bullets,
  continuation lines, other sections, fences, frontmatter, the walk line, block IDs,
  line endings (CRLF stays CRLF), the BOM, albums without `dated_notes`, and albums with
  no valid record type.
- **It never invents dates.** Undated bullets stay as written.

| #   | Before                                                | After                            |
| --- | ----------------------------------------------------- | -------------------------------- |
| T1  | `- 2026-11-15: Seeded…`                               | `- *2026-11-15 00:00* — Seeded…` |
| T2  | `- 2026-11-15 08:05: Call`                            | `- *2026-11-15 08:05* — Call`    |
| T3  | `- *2026-11-15 08:05* — Call`                         | unchanged                        |
| T4  | `- Menu items on …`                                   | unchanged                        |
| T5  | `  - 2026-11-15: child`                               | unchanged                        |
| T6  | `- 2026-11-15: x` under `## Source` or inside a fence | unchanged                        |
| T7  | T1 with a CRLF ending                                 | rewritten, CRLF kept             |
| T8  | T1 in an album without `dated_notes`                  | unchanged                        |
| T9  | `- 2026-13-01: x`                                     | unchanged                        |

## Phase: stamp-writer

1. Add the shared lead grammar, either as `src/native/records/note_stamp.rs` or as a
   section of `render.rs`; tidy-restamp reuses it. It provides:
   - a classifier that returns Canonical, DateColon { date, optional time, body }, or
     None, following the writer rule and vectors W1–W6;
   - `stamp_note_text(text, stamp) -> String`.

   Build both on `task_log_stamp` and `parse_task_log_stamp`. Delete `has_date_prefix`.

2. `render.rs`: rename `note_date` to `note_stamp` (`YYYY-MM-DD HH:MM`) on
   `RecordRenderRequest` and `RecordUpdateRequest`, and make `render_note_bullet` follow
   the writer rule. Section children and nested children stay unstamped.
3. `plan.rs`: create passes `task_log_stamp(request.now)`. Replace
   `PlanUpdateRequest.today` with `now: NaiveDateTime` and derive `today` from it. Then
   update every caller:
   - `records/cli.rs` (update and envelope paths) and `records/show.rs`;
   - `capture_record.rs` (its existing `now`);
   - `capture/record_note.rs`: thread the batch `now` into `plan_record_update_item`;
   - the unit tests.
4. Tests. Update the existing `YYYY-MM-DD: ` assertions in `render.rs` and `plan.rs`
   unit tests, `tests/cli/records.rs`, and `tests/cli/capture/record.rs`; the `BOB_NOW`
   fixtures give a fixed minute. Add tests for:
   - vectors W1–W10;
   - a two-record capture draft that shares one stamp;
   - a CRLF record update that keeps CRLF;
   - `-n` backdating through the CLI.
5. Docs:
   - `docs/records.md`: the creating, updating, and CLI sections, the `dated_notes`
     description, and examples, including the Ramen Nagi example if its album is dated;
   - `docs/reference/vault-format.md` "Record notes": the grammar, `00:00`, and the
     backdating rule;
   - the `docs/reference/json-outputs.md` record-update example line;
   - `docs/capture.md`, wherever record notes are described;
   - any `-n/--note` help text that mentions dating.

   Then run `just docs-gen` and `just docs-check`.

6. Lane cost (`decisions:capture-keystrokes-have-latency-budgets`): no new reads or
   scans, and one constant-time format per note bullet. Run `scripts/dev/bench_capture`
   before and after, and quote the numbers in the phase report.
7. Gate: `just check`. Commit as
   `feat(records): stamp dated record notes with the write minute`.

## Phase: tidy-restamp

1. `notes_section.rs`: add `restamp_dated_notes(original) -> Option<(String, usize)>`.
   Reuse that module's line splitting, heading parsing, fence tracking, and
   `is_notes_heading`, plus the stamp-writer grammar (DateColon only).
2. `tidy.rs`:
   - `plan_tidy` derives `dated` from `album.declaration.record_type` (`false` when
     there is none) and passes it to `tidy_note`.
   - `TidyPass` and `ChangedFile` gain `notes_restamped: usize`.
   - The defensive self-check and `verify_clean` also assert that no restampable bullet
     remains in dated albums. Carry each host path's `dated` flag into the verify
     closure.
   - JSON stays additive at `schema_version` 1: add `counts.notes_restamped` and
     `changes[].notes_restamped`. Dry runs still include `diff`.
   - Human output names restamps per note beside the removals, for example
     `restamped 3 notes`, styled like the existing removal summary.
   - The commit subject stays `records: tidy (N notes)`.
3. Help and docs:
   - `build_cli_tidy` `about`, `long_about`, and examples (`about` might read "Tidy
     Record Notes: remove empty `## Notes` sections and redundant H1s; restamp
     date-colon notes");
   - `src/native/nightly.rs` step 10 wording;
   - `docs/records.md` "Tidying…", including its title, the JSON field list, and the
     commands table row;
   - `docs/vault-git-sync.md` nightly step 9;
   - the `docs/reference/json-outputs.md` tidy row.

   Then run `just docs-gen` and `just docs-check`.

4. Tests:
   - unit tests for T1–T9, the BOM, `## Notes` followed by `## Source` with fenced
     legacy lines, a lazy continuation line, idempotence (a second pass plans nothing),
     and a non-dated album being ignored;
   - CLI tests (next to the existing tidy tests in `tests/cli/records.rs` and
     `tests/cli/albums_tidy.rs`) for JSON counts, the dry-run diff, and a real run's
     single commit.
5. > [!decision] decision_record
   >
   > Author `sase/memory/decisions/record-notes-are-stamped-at-write.md` with the
   > `/sase_memory_write` skill, following the decisions descriptor's record shape. Its
   > parts:
   >
   > - **Applies to:** bob-cli, Bob Mac Capture, and the vault.
   > - **Claim:** the lead grammar, the writer rule, one stamp per gesture, tidy
   >   convergence, the `00:00` backfill, and never inventing dates.
   > - **Why:** Bryan's 2026-12-03 request, with
   >   `decisions:task-log-entries-are-stamped-at-write` as precedent.
   > - **Rejected:** the alternatives listed under "Why italics plus an em dash".
   > - **Cost:** `00:00` is ambiguous.
   > - **Reopens when:** minute precision proves to be noise.
   >
   > Link it to `[[decisions/task-log-entries-are-stamped-at-write]]`, then run
   > `sase memory init` and `just docs-gen`.
6. Gate: `just check`. Commit as `feat(records): tidy restamps date-colon record notes`.

## Phase: vault-restamp

This phase mutates Bryan's live vault, so work dry-run first and verify everything.

1. Run `bob vault-sync`. Record a baseline: the census counts (re-run the census, since
   counts may have grown since 2026-12-03), the number of `^z-` block IDs under `eat/`,
   and the SHA-256 of every record file in a dated album.
2. From this phase's bob-cli checkout (which contains both earlier phases), run
   `cargo run --release -- records tidy -b ~/bob -d -f json`. Review the diff: the only
   changes should be date-colon restamps, plus any empty-Notes or H1 removals the
   nightly would make anyway. Then run it without `-d`. That is one
   `records: tidy (N notes)` commit, and tidy pre-syncs and post-syncs itself.
3. Write a one-off Python script in a scratch directory outside both repos (run it with
   `python3 -I`). For each dated album record, it rewrites first-level `## Notes`
   bullets outside fences:
   - **Zettel bullets.** Match `^- (?:\d{6} )?(\d{6})#(\w{2}) LID::\S+ (.*)$`. The stamp
     is the Zettel ID date (`YYMMDD` → `20YY-MM-DD`) at `00:00`.

     > [!decision] zettel_header = drop
     >
     > The new line is `- *20YY-MM-DD 00:00* — <rest>`, where `<rest>` is everything
     > after the `LID::N ` token, including the trailing `^z-…` block ID.

     > [!decision] zettel_header = keep
     >
     > The new line is `- *20YY-MM-DD 00:00* — <header> <rest>`, keeping the original
     > `[MODIFIED ]YYMMDD#SEQ LID::N` tokens verbatim at the start of the body.

     Leave continuation lines and the blank lines between bullets untouched.

   - **Undated bullets.** The two known bullets (and any new undated first-level bullet
     the census finds) get the author date of the earliest vault commit that added their
     exact text, `git -C ~/bob log --reverse --format=%as -S '<text>' | head -1`, at
     `00:00`. On 2026-12-03 that gave `eat/track_5.md` → 2026-11-04 and
     `sase_blog_zettel/microsoft_ceo_thinks_model_agnostic_architecture_is_good.md` →
     2026-11-21. Re-verify these at run time. If no commit is found, use the record's
     `created` date; if there is none, leave the bullet and report it. Nested children
     stay unstamped.

   The script runs in dry-run mode first and prints a unified diff. It also asserts
   that:
   - every changed line maps one-to-one;
   - the body bytes after the lead are unchanged (under `keep`, apart from the header
     move);
   - block IDs are preserved;
   - no other line in the file changed.

4. Apply the script, then run `bob vault-sync`; it commits and publishes the edit as
   `vault(<host>): N files`.
5. Verify:
   - The census reports zero non-canonical first-level `## Notes` bullets in dated
     albums.
   - The `^z-` count under `eat/` is unchanged.
   - `## Source` fences are byte-identical.
   - Files outside dated-album folders are unchanged.
   - `bob records check` shows no new findings against the baseline.
   - A second tidy dry run plans nothing.
   - `sase_blog_zettel/research_swarms.md` reads
     `- *2026-12-03 00:00* — Maps to the following SWE journey: …`.

   Report the counts per album. Nothing is committed in bob-cli unless a bug surfaces;
   if one does, fix it in bob-cli with a test before touching more of the vault.

## Phase: mac-stamp-preview

Open `bob-mac-capture` with `/sase_repo` and follow its `AGENTS.md`: compile everything,
run `just portable-check`, typecheck on the Mac, run `Scripts/macos-ci-check` before
landing, and watch the exact-SHA macOS run to green with `/sase_monitor`.

1. Add a pure `CaptureCore` parser, for example
   `RecordNoteStampLead.split(_:) -> (stamp: String, body: String)?`. It accepts exactly
   the canonical lead `*DDDD-DD-DD DD:DD* — ` (digits by pattern; bob is the authority
   on validity) and, when present, an optional leading `- ` with indentation. Add
   portable unit tests: canonical, missing em dash, single-digit hour, date-colon legacy
   (not parsed), and a body containing asterisks.
2. Where the lead parses, render it as an italic, `.secondary`, monospaced-digit stamp,
   then `—`, then the body through the existing
   `TaskDisplayText`/`CapturePickerRichText` path:
   - `RecordNoteBodyLine` (planned body of a new record);
   - `RecordChangeLineView` (update diff lines).

   The gutter glyph, wash, and diff semantics do not change. Accessibility labels read
   the stamp and body without asterisks. The Markdown disclosure still shows the raw
   bytes.

3. Update the record-preview page under `docs/reference/mac-capture/` (the page that
   describes record previews) and run `just docs-check`.
4. Commit as `feat(records): italic stamps in record note previews`.

## Verification (epic)

- `just check` is green in bob-cli after each bob-cli phase. bob-mac-capture's exact-SHA
  macOS CI is green.
- A manual smoke against a scratch vault with `BOB_NOW=2026-12-03T12:59:00`:
  - `bob records update <type> <stem> -n 'Went back'` writes
    `- *2026-12-03 12:59* — Went back`.
  - `-n '2025-07-03: Lunch'` writes `- *2025-07-03 00:00* — Lunch`.
  - `bob capture` of two records in one draft shares one stamp.
- The live vault passes every vault-restamp check, and `research_swarms.md` in Obsidian
  shows an italic stamp before an em dash.
