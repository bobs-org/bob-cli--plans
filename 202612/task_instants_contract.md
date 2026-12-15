---
tier: tale
size: medium
title: Instant contract, shared vectors, and Rust readers
goal:
  The created_at/closed_at storage, validity, display, and witness contract is published
  with shared vectors, and bob-cli reads, places, and tolerates the companions without
  any writer emitting one yet.
proposed_by: bbugyi200.athena.bob-cli-y6.5
proposed_with: claude/opus
bead: bob-cli-y6.5
status: done
---

- **PARENT:**
  [202612/task_birth_close_minutes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_birth_close_minutes.md)
- **BEAD:**
  [bob-cli-y6.5](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-y6/bob-cli-y6.5.md)
- **AGENTS:**
  - [bbugyi200.athena.bob-cli-y6.5](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-y6.5.md)
- **COMMITS:**
  - [129c423](https://github.com/bobs-org/bob-cli/commit/129c42320fd45d5e3bbf42dfc75348a02aed1008)
    — feat(tasks): add the task-instants contract, shared vectors, and Rust readers

# Plan: Instant contract, shared vectors, and Rust readers

Phase `instant-contract` (bead `bob-cli-y6.5`) of epic `bob-cli-y6`
(`plan:202612/task_birth_close_minutes.md`). Repo: bob-cli only. **Readers only:** no
Bob writer emits a companion in this phase. The epic's DECISIONS are final and are not
re-asked here: `value_shape = datetime`, `close_keys = one_key`,
`note_gate_grace = strict`. This phase edits no memory note (the two authorized memory
edits belong to the `note-stamp-gate` phase).

Governing decisions: `decisions:task-log-entries-are-stamped-at-write` (minute grammar,
one clock per gesture, field dates stay dates, no backfill),
`decisions:task-block-anatomy` and `decisions:task-reqs-are-met-with-their-task`
(companions never on reqs, drawers, link rows, logs, or notes),
`decisions:fresh-confirms-at-birth` (a `%f` birth must read
`[fresh::] [created_at::] [created::]`), `decisions:ended-synced-meetings-are-born-done`
(sync reconstructions stay date-only in the witness table),
`decisions:bob-cli-releases-ride-a-daily-train` (never edit `Cargo.toml` versions or
`CHANGELOG.md`; no `!`, since no CLI or JSON contract changes),
`decisions:decision-rules-are-read-at-planning-time`.

## Downstream phases

Three later phases depend on this one: `rust-instant-surfaces` (lints, tidy, JSON),
`js-instant-readers` (the JS twin, which copies the vectors byte for byte), and
`rust-birth-writers`. Everything they need must exist when this phase lands:

- the contract docs;
- `tests/fixtures/task_instants/vectors.json`;
- the Rust resolver `task_instants`;
- the canonical-order placement helper `place_instant` / `remove_instant`;
- the minute helpers;
- the companion-aware `tasks_suffix_start` and freshness placement, plus their doc
  vectors.

## Findings this plan relies on (verified against the tree)

1. `docs/reference/vault-format.md` is at **5999 of its 6000-word** `reference/` cap
   (measured with `bob_docs.lint.count_words`), so the storage, validity, and witness
   contract cannot live there. Root contract pages (`date-marks.md`, `freshness.md`,
   `task-anatomy.md`) are exempt from word budgets. **Decision (planner): publish a new
   root contract page `docs/task-instants.md`.** `vault-format.md` gets only two short
   rows plus a link, and trims an equal number of words so the page stays at or
   under 6000.
2. The `just lint` / `just check` gate runs clippy with `-D unused`. A module with no
   production caller needs `#[cfg_attr(not(test), allow(dead_code))]` on its `mod` line
   in `src/native.rs`, the same as `task_anatomy` and others.
3. `env::current_datetime()` already returns Bob-local wall-clock time and honours
   `BOB_NOW`, `DATE`, and the configured `timezone`. The minute helpers therefore take
   and return `NaiveDateTime` and never sample a clock themselves.
4. Freshness placement (`src/native/freshness/placement.rs`):
   - `suffix_start_inner` lets `fresh`, `refresh`, `keeps`, and `unblocked` extend the
     trailing run.
   - `rebuild_without_fields` inserts the fresh group immediately before the Tasks
     suffix.
   - `mark_unblocked` inserts `[unblocked::]` immediately before the suffix.

   With companions in the run, both writers must land **left** of the companions.

5. `task_theme::trailing_metadata_start` and `gkeep/migrate_tasks.rs`
   `safe_metadata_suffix_start` already accept any key, so they need no change.
6. Some files look like they enumerate run keys but only contain `"unblocked"` or
   `"fresh"` as output or reason strings, never as field keys. They need **no change**:
   - `capture/block_diff.rs`, `capture/output.rs`, `capture/offer_verdicts.rs`
   - `capture/task_complete.rs`, `capture/pomodoro_blocks.rs`,
     `capture/relations_dependents.rs`
   - `task_status_hooks/output.rs`, `tick/adapters.rs`
7. These files emulate Obsidian Tasks and must keep stopping at unknown keys, so they
   are **unchanged**:
   - `task_status_hooks/parse.rs`
   - `dataview/tasks/{task.rs,parse.rs,render.rs,js.rs}`
   - `dataview/index.rs`

   They stay correct because companions always sit left of the Tasks suffix.

8. Title, alias, and slug cleaners are already generic and strip every `[k:: v]`:
   - `note_tasks::clean_description`, `capture_related/tokenize.rs`
   - `task_status_hooks/blocks.rs::title_for_mint`, `relation_labels/reverse.rs`,
     `periods/brief.rs::task_alias`
   - `projects/tags.rs`, `event_task.rs`

   No change is needed. Add one regression test (step 7).

9. Four Rust key lists **do** mishandle companions and change here (step 7):
   - `highlights_ref/note_snapshot/obsidian.rs` `BOOKKEEPING_FIELDS`
   - `highlights_ref/annotation_tasks.rs::strip_created_task_properties`
   - `highlights_ref/guard.rs::without_close_date_stamp`
   - `gcal/lifecycle.rs::split_suffix`
10. `highlights_ref/overwrite/book.rs::has_custom_fields` treats any unknown key as
    authored, which protects the chapter. That is safe today because no chapter carries
    a companion. It must change only together with the writer that stamps chapter
    births, so this phase records a follow-up instead (step 9).
11. Reopen strippers that name only `completion` / `cancelled` are owned by the
    `rust-close-helper` and `rust-close-writers` phases:
    - `task_complete/tree.rs::remove_completion_fields`
    - `task_move/plan.rs::{reopen_task_root_line,remove_cancelled_fields}`
    - `projects/gesture.rs::reopen_pre_edit`
    - `gcal/refile.rs::reopen_row` (through `remove_completion_fields`)
    - `project_cancel/restore.rs::remove_cancelled_date_if_equal`

    They are out of scope here.

## The contract (what the docs, vectors, and Rust must all say)

### Storage

```markdown
- [ ] #task Call the dentist [created_at:: 2026-12-14T19:15] [created::2026-12-14]
      ^dentist
- [x] #task Call the dentist [closed_at:: 2026-12-14T19:42] [created_at::
      2026-12-14T19:15] [created::2026-12-14] [completion:: 2026-12-14] ^dentist
```

- **Keys.** `created_at` pairs with `created`. `closed_at` pairs with `completion` on
  `[x]` / `[X]` and with `cancelled` on `[-]`.
  - The Tasks fields stay date-only forever.
  - Companions are optional and Bob-owned.
  - Every writer emits `[key:: value]`.
- **Value.** Strictly `YYYY-MM-DDTHH:MM`: 16 bytes, zero-padded, capital `T`, hour
  00–23, minute 00–59, a valid calendar date, no seconds, no offset. It is the local
  wall-clock minute in Bob's day zone.
- **Midnight.** `…T00:00` is real midnight. Unlike the note-stamp rule (where `00:00`
  means "no time given"), a companion never uses a sentinel: an unknown minute is an
  absent companion. The docs must say this explicitly, so the two rules are never
  "harmonized".
- **No backfill, ever.** A date without a companion is valid day-precision history.

### Field grammar (readers)

1. **Masking.** Inline code spans are masked first. A run of N backticks opens a span
   that the next run of exactly N backticks closes. An unmatched run is literal text.
   Masked bytes are never fields.
2. **Occurrence gate.** For a key K, it counts `(^|[^A-Za-z0-9_-])K\s*::`,
   case-insensitive, on the masked line. This matches the date-mark gate in
   `docs/date-marks.md` §Eligibility. `created\s*::` never matches `created_at::`.
3. **Canonical field.** It is `[K:: V]` or `(K:: V)` with:
   - a matching bracket pair;
   - ASCII-space padding only, zero or more spaces, after the opening bracket, after
     `::`, and before the closing bracket;
   - a lowercase key that touches `::`.

   Companions use the minute value. Partners (`created`, `completion`, `cancelled`) use
   a strict `YYYY-MM-DD` date. A partner is **valid** iff its key occurs exactly once
   and that occurrence is canonical. This is the date-mark eligibility rule, so a
   companion can only be valid when its partner's date mark renders.

4. **Task line.** A `#task` line is a list item with a one-character checkbox. Leading
   `>` quote markers are stripped first, using the freshness §3 rule, and indentation is
   allowed. Some whitespace-delimited token of the line must equal `#task`. Status `x` /
   `X` is done, `-` is cancelled, and anything else is open.
5. **Placement.** Scan the trailing run as freshness §3 does, with `closed_at` and
   `created_at` added to the run-extending non-Tasks keys. Let S be the start of the
   Tasks suffix (its leftmost Tasks element) and R the start of the run. A companion is
   **placed** iff all three hold:
   - the line is a `#task` line;
   - the line _has_ a Tasks suffix;
   - R ≤ companion start < S.

   Readers therefore accept any order inside the run, including the stale-host order
   `[created_at::] [fresh::] [created::]`. **Misplaced** means anything else:
   - inside or right of the suffix;
   - detached in the description;
   - on a line with no suffix, for example after a trailing `^id`;
   - on a non-`#task` line.

### Validity

The first failing rule wins, and each companion key gets at most one issue:

| Order | Code                     | Applies to   | Fails when                                                                   |
| ----- | ------------------------ | ------------ | ---------------------------------------------------------------------------- |
| 1     | `task_time_duplicate`    | both         | more than one gated occurrence of the key                                    |
| 2     | `task_time_malformed`    | both         | the single occurrence is not canonical, or its value is not a strict minute  |
| 3     | `task_time_misplaced`    | both         | not placed (rule 5 above)                                                    |
| 4     | `task_time_on_recurring` | `created_at` | the line has any gated `repeat` occurrence                                   |
| 5     | `closed_at_on_open_task` | `closed_at`  | the status is open                                                           |
| 6     | `task_time_mismatch`     | both         | the partner is not valid, or its date differs from the companion's date part |

`closed_at` stays valid on a closed recurring occurrence. Only a valid companion yields
a minute. Every reader treats anything else as absent: the mark falls back to its plain
day, the companion shows as a repair pill, and lints report its code. The lint surfaces
arrive in a later phase.

### Resolver

`task_instants(line)` returns one value per line:

- **`created`:** `{date, minute?}`. It is non-null iff the line is a `#task` line with a
  valid `created` partner. `minute` is set iff `created_at` is valid.
- **`closed`:** `{status: done|cancelled, date, minute?}`. It is non-null iff the status
  is closed and the matching partner is valid.
- **`issues`:** a list of `{key, code}`, with `created_at` first, then `closed_at`.

The resolver never reads frontmatter, file times, git, or inherited page fields.

### Canonical order and the placement helper

- **Canonical order.** Writers emit
  `[fresh::] [refresh::] [keeps::] [unblocked::] [closed_at::] [created_at::]`, then the
  Tasks suffix. `created_at` stays adjacent to `created` whenever `created` leads the
  suffix.
- **`place_instant(line, key, minute)`**:
  1. Remove every exact-key occurrence of `key`, collapsing the whitespace each removal
     leaves (as `remove_named_field` does).
  2. Recompute S and R.
  3. Peel the whole run [R, S) off the head. Re-emit its freshness-group fields with
     their bytes and relative order kept, then the companions in canonical key order
     (the other companion keeps its bytes), then the new `[key:: minute]`, then a single
     space and the suffix bytes unchanged. Stale orders come out canonical.
  4. Run the resolver on the result. If `key` is not valid there, return the **input**
     unchanged with `refused` set to the resolver's code for `key`. The helper can
     therefore never write an invalid companion. Recurrence, open-line, partner, and
     placement checks all fall out of the resolver.
  5. Return `{line, changed, refused}`.
- **`remove_instant(line, key)`** removes every exact-key occurrence with the same
  whitespace collapse. It is a no-op when there are none.
- **Callers.** No production code calls either helper in this phase. Writer phases and
  tidy will use them.

### Witness rule (documented here, implemented by later phases)

> Bob writes a minute only when the write is the moment, or an authoritative source
> reports the moment. Otherwise it writes the date alone.

The docs carry the epic's writer table, copied from
`plan:202612/task_birth_close_minutes.md` §4. They also carry these rules:

- one clock sample per gesture, shared by dates, companions, and logs;
- a companion is written only when its date equals both the partner date and the
  gesture's wall-clock date;
- never on `[repeat::]` lines, except `closed_at` on the closed occurrence after the
  spawn;
- reopen strips `closed_at` together with `completion` / `cancelled`;
- ambiguous writers default to date-only;
- never on reqs, drawers, managed link rows, log rows, or note bullets;
- day buckets (`scheduled`, `fresh`, `unblocked`) never get times;
- `bob task tidy` repairs open lines only and never rewrites closed lines.

The docs also carry a **Rollout** subsection: "Writers that emit companions: none yet."
Later phases append to it.

## Steps

### 1. Contract docs (write first)

- **New `docs/task-instants.md`** (title "Task birth and close minutes"; a one-line
  `description`). Follow the `docs/task-anatomy.md` contract style.
  - **Sections:** Storage, Field grammar, Placement, Validity (with the issue-code
    table), Resolver, Placement helper, Witness rule (with the writer table), Never on,
    History, Rollout, Vectors.
  - **Vector pointer:** link `tests/fixtures/task_instants/vectors.json` as the single
    source of truth, and state that bob-plugins copies it byte for byte.
  - **Links:** `docs/date-marks.md` (display), `docs/freshness.md` §3 (run and order),
    and `docs/task-anatomy.md` (roles).
  - **Registration:** follow commit `48f51a6b3` (how `task-anatomy.md` was added):
    - add a `docs/_meta/contracts.yml` entry under "Tasks and projects", with
      `order: 66` and a one-line summary;
    - add `mkdocs.yml` in both places, the contracts list beside `date-marks.md` and the
      "Tasks and projects" nav as `"Task birth and close minutes"` after "Task date
      marks";
    - add a `docs/reference/index.md` bullet;
    - regenerate the contract tables (`docs/README.md`, `docs/develop/contracts.md`)
      with `uv run --project tools/docs bob-docs gen`;
    - in `tools/docs/tests/test_contracts.py`, bump the entry count from 65 to 66 and
      update `README_TABLE_SHA256` to the regenerated table's hash.
- **`docs/date-marks.md`**, the display contract that `date-mark-display` implements:
  - **What you see:** add `+ 19:15`, `✓ 19:42`, and `⊘ 08:03` examples.
  - **Principles:** Tasks dates stay `YYYY-MM-DD`, and minutes live only in companions
    (link the new page). The non-goal "storage, parser" now means _date-mark JS_ still
    writes nothing.
  - **New section "Minutes".**
    - **Folding.** A valid companion folds into its partner's mark and never gets its
      own chip.
    - **Label.** On Δ 0 the label is `HH:MM` instead of `today`, for example `+ 00:00`
      at midnight. Every other Δ keeps today's grammar.
    - **Tooltip line 1.** `{Verb} {short date} at HH:MM · {relative}`, on every day.
    - **Lead time.** Close marks add the line `{lead} after it was created` when both
      minutes are valid and close ≥ created. In whole minutes, `lead` is `Nm` below 60,
      `Nh` / `Nh Mm` below 24h, and `Nd` / `Nd Hh` beyond that. It stays tooltip-only.
    - **`data-time`.** A mark with a valid companion carries `data-time="HH:MM"`.
    - **Adjacent companion.** When only U+0020 spaces separate the companion from its
      partner, one decoration spans from the first space before the companion through
      the partner field.
    - **Separated companion.** Examples are the stale-host order, or `closed_at` with
      `created_at` / `created` between it and `completion`. The companion gets its own
      hidden decoration, and the two decorations are pair-linked: a selection or click
      on either reveals both raw fields.
    - **Copy.** Copying stays exact.
    - **Accessibility.** The accessible name is the whole tooltip. Inspection works from
      keyboard and touch.
    - **Tabular numerals.** `today` and `19:15` are both five characters, so the swap
      causes no layout shift.
  - **Repair flag:** an invalid companion stays a dashed-orange repair pill, and its
    partner shows the plain day. Add `created_at` / `closed_at` to the repair-flag key
    list.
  - **Tasks query results.** Tasks renders the companion inside `.task-description`. The
    frame pass hides it in a carrier span and upgrades `.task-created` / `.task-done` /
    `.task-cancelled` with the minute, leaving Tasks' click and postpone handlers
    intact. Short mode stays glyph-only.
  - **Rollover.** Relabel from `data-date` + `data-time`, so `19:15` becomes `yesterday`
    in place.
  - **`api.dateMarks` v1.** It stays frozen. Additively, `model` gets an optional third
    `options` argument, and `render` gets `options.time: "HH:MM"`; `fields` is
    unchanged.
  - **Stamps section:** add one sentence contrasting stamp `00:00` with companion
    `00:00`.
  - **Vectors.** Today is `2026-10-07` unless noted. Add rows in the existing table
    style:
    - DT1–DT7:
      - DT1, valid created today `19:15`: one fold covers both fields, with tooltip
        `Created Wed, Oct 7 at 19:15 · today`.
      - DT2, yesterday `09:12`: `yesterday`.
      - DT3, done `19:42` with born `19:15`: tooltip
        `Done Wed, Oct 7 at 19:42 · today⏎27m after it was created`; `closed_at` is
        hidden and pair-linked.
      - DT4, cancelled `08:03` with no created minute: no lead line.
      - DT5, midnight: `00:00`.
      - DT6, stale-host order: the companion folds separately, and the caret reveals
        both fields.
      - DT7, closed `2026-10-07T10:05` with born `2026-10-05T08:00`: completion `10:05`
        with lead `2d 2h`, and created `Oct 5` with tooltip
        `Created Mon, Oct 5 at 08:00 · 2 days ago`.
    - DN10–DN15, each a plain day mark plus a repair pill:
      - DN10, mismatch;
      - DN11, duplicate (both companions are pills);
      - DN12, `closed_at` on an open line;
      - DN13, `created_at` on a `repeat` line;
      - DN14, the malformed values `2026-10-07 19:15`, `…T19:15:05`, `…T7:15`;
      - DN15, a companion inside the suffix.
    - RO3, rollover of DT1 to `yesterday`, keeping `data-time`.
    - T10–T12: T10, the Tasks-result carrier plus an upgraded `.task-created` reading
      `19:15`; T11, short mode with the carrier still hidden; T12, a mismatched
      companion that keeps no carrier.
    - RA2: `render(…, {time: "19:15"})`.

    Also add the new cases to "Live verification (Bryan, in Obsidian)".

- **`docs/freshness.md`.**
  - **§3, items 2, 3, and 6.**
    - `closed_at` / `created_at` join the run-extending non-Tasks keys and are not part
      of the suffix.
    - The rebuild peels trailing companions off the head and re-emits them, bytes and
      relative order kept, after the freshness group.
    - `mark_unblocked` / `markUnblockedLine` insert before those companions.
    - Companions inside the suffix or in the description are left untouched; tidy
      repairs them.
    - State the full canonical order.
    - Note that a stale JS stamper places `fresh` between a companion and `created`,
      which readers tolerate.
  - **§9 vectors (D = `2026-10-08`)**, added exactly:
    - **P21**
      `- [ ] #task Call the dentist [created_at:: 2026-10-08T09:30] [created::2026-10-08] ^dentist`
      →
      `- [ ] #task Call the dentist [fresh:: 2026-10-08] [created_at:: 2026-10-08T09:30] [created::2026-10-08] ^dentist`
    - **P22 stale-host order**
      `- [ ] #task Call [created_at:: 2026-10-01T09:30] [fresh:: 2026-10-02] [created::2026-10-01]`
      →
      `- [ ] #task Call [fresh:: 2026-10-08] [created_at:: 2026-10-01T09:30] [created::2026-10-01]`
    - **P23**
      `- [ ] #task Rename [fresh:: 2026-10-01] [refresh:: 14] [created_at:: 2026-09-10T08:00] [created::2026-09-10] [priority:: low]`
      → the same line with `[fresh:: 2026-10-08]`
    - **P24**
      `- [ ] #task A [closed_at:: 2026-10-05T10:00] [created_at:: 2026-10-01T09:30] [created::2026-10-01]`
      →
      `- [ ] #task A [fresh:: 2026-10-08] [closed_at:: 2026-10-05T10:00] [created_at:: 2026-10-01T09:30] [created::2026-10-01]`
      (freshness never repairs companions)
    - **P25 inside suffix**
      `- [ ] #task A [created::2026-10-01] [created_at:: 2026-10-01T09:30]` →
      `- [ ] #task A [fresh:: 2026-10-08] [created::2026-10-01] [created_at:: 2026-10-01T09:30]`
    - **P26 detached**
      `- [ ] #task Ask [created_at:: 2026-10-01T09:30] about it [created::2026-10-01]` →
      `- [ ] #task Ask [created_at:: 2026-10-01T09:30] about it [fresh:: 2026-10-08] [created::2026-10-01]`
  - **§10b:** add **UB20**: `mark_unblocked` on
    `- [ ] #task A [fresh:: 2026-10-01] [created_at:: 2026-10-01T09:30] [created::2026-10-01]`
    writes
    `- [ ] #task A [fresh:: 2026-10-01] [unblocked:: 2026-10-08] [created_at:: 2026-10-01T09:30] [created::2026-10-01]`.
- **`docs/reference/vault-format.md`:**
  - extend the freshness-group sentence after the anatomy table to say the minute
    companions (`closed_at`, `created_at`) sit between that group and the Tasks suffix;
  - add rows `created_at` and `closed_at` to "Authored and derived fields", each one
    short clause linking `../task-instants.md`;
  - trim redundant prose elsewhere on the page so `count_words` stays ≤ 6000. Never
    raise a ceiling.
- **`docs/task-anatomy.md`:** it lists roles, not line fields, so leave it unchanged.
  The new page links to it for "never on".
- Run `just docs-check` until it passes.

### 2. Shared vectors: `tests/fixtures/task_instants/`

`README.md` follows the `tests/fixtures/note_stamp/README.md` pattern:

- the file is the single source of truth, and bob-plugins copies it byte for byte;
- a behavior change edits bob-cli first;
- it documents the shape and the coverage list.

`vectors.json` has `schema_version: 1` and `cases[]` with `id` and `op`:

- **`resolve`:** `input` line, `expect`
  `{created: {date, minute|null}|null, closed: {status, date, minute|null}|null, issues: [{key, code}]}`.
- **`minute`:** `input` string, `expect` the canonical string or `null`.
- **`place`:** `key`, `minute`, `input`, `expect` `{line, refused: code|null}`.
- **`remove`:** `key`, `input`, `expect` line.

Minimum coverage, with ids TI*, TM*, TP*, TR*:

- **Resolve, valid cases:**
  - valid created pair:
    `- [ ] #task Call the dentist [created_at:: 2026-12-14T19:15] [created::2026-12-14] ^dentist`;
  - done with both companions;
  - cancelled with `closed_at` and no created minute;
  - legacy open and legacy done (no companions);
  - midnight `T00:00` is valid;
  - stale-host order is valid;
  - the `[created:: 2026-12-14]` (spaced) partner;
  - `(created_at:: …)` paren form;
  - zero-space `[created_at::2026-12-14T19:15]`;
  - quoted `> - [ ]` and tab-indented lines;
  - `[X]` done;
  - closed recurring occurrence: `closed_at` valid, no created minute.
- **Resolve, issues:**
  - duplicate `created_at`;
  - partner missing, partner duplicated (bracket plus paren), and partner date mismatch,
    all giving `task_time_mismatch`;
  - inside the suffix, detached in the description, after a trailing `^id`, and on a
    plain bullet and on a non-`#task` checkbox (req) line, all giving
    `task_time_misplaced`;
  - `created_at` with `[repeat::]`, giving `task_time_on_recurring`;
  - `closed_at` on `[ ]`, giving `closed_at_on_open_task`;
  - `[x]` carrying only `cancelled`, and `[-]` with a different `cancelled` date, both
    giving `task_time_mismatch`;
  - malformed: space for `T`, seconds, one-digit hour, `T24:00`, `2026-02-30`, lowercase
    `t`, `Created_at` key case, and a space before `::`;
  - a companion inside inline code, which is ignored with no issue;
  - both keys bad at once, with `created_at` listed first.
- **Minute:** valid `…T19:15` and `…T00:00`; `null` for space separator, seconds,
  `T7:15`, `T24:00`, `T19:60`, `2026-02-29`, lowercase `t`, a `Z` or `-05:00` suffix,
  and a leading space.
- **Place:**
  - `created_at` on a capture line, giving
    `- [ ] #task Call the dentist [created_at:: 2026-12-14T19:15] [created::2026-12-14] ^dentist`;
  - after `[fresh::]` (the `%f` birth), giving
    `[fresh:: 2026-12-14] [created_at:: …] [created::…]`;
  - `closed_at` on a done line, landing left of `created_at`;
  - replace an existing `closed_at`;
  - stale order normalized to
    `[fresh::] [closed_at::] [created_at::] [created::] [completion::]`;
  - move a misplaced exact-key companion out of the suffix;
  - a cancelled line;
  - a closed recurring occurrence, inserting before `[repeat::]`;
  - `[type:: X]` stays left;
  - refusals, each returning the input unchanged: recurring, open `closed_at`,
    mismatched date, and a non-`#task` line.
- **Remove:** strip `closed_at` from a reopened line, a no-op, and duplicates removed
  with whitespace collapsed.

### 3. Minute helpers: `src/native/task_fields.rs`

- `parse_strict_local_minute(&str) -> Option<NaiveDateTime>`: byte-exact grammar (as
  `parse_strict_calendar_date` does), then chrono validation.
- `format_local_minute(NaiveDateTime) -> String`: `%Y-%m-%dT%H:%M`; seconds are
  truncated.
- Unit tests cover:
  - the round trip;
  - truncation of `19:15:59` to `19:15`;
  - `format_local_minute(env::current_datetime())` under a `BOB_NOW` override, using the
    thread-local `TestEnvGuard` / `with_var` (never `std::env::set_var`; see
    `clippy.toml`).

### 4. Shared trailing-run scan: `src/native/freshness/placement.rs`

- Add the `closed_at` / `created_at` keys (import the constants from `task_instants`) to
  the run-extending keys in `suffix_start_inner`. Extract a `pub(crate)` scan that
  returns both the run start R and the suffix start `S: Option<usize>`.
  `tasks_suffix_start` keeps its signature and behavior for every companion-free line.
- Make the already-private `task_status`, `strip_blockquote_prefix`, and `scan_floor`
  reachable from `task_instants` (`pub(crate)`) rather than duplicating them.
- In `rebuild_without_fields`, after removing the freshness fields, peel the trailing
  companion fields off the head and re-emit them after the fresh / refresh / keeps
  group. In `mark_unblocked`, insert `[unblocked::]` before the trailing companions.
  Byte output for every companion-free input is unchanged: P1–P20 and UB1–UB19 must pass
  untouched.
- Update the module doc comment to cover the companions and the canonical order.
- In `placement_tests.rs`, add P21–P26 and UB20 (citing ids), and add the companion
  vectors to `parse_invariance_across_all_vectors`.

### 5. Resolver and placement helper: new `src/native/task_instants.rs`

- Register it in `src/native.rs` as
  `#[cfg_attr(not(test), allow(dead_code))] mod task_instants;`, next to `task_fields`.
- Public items:
  - `CREATED_AT_KEY` and `CLOSED_AT_KEY`;
  - `enum InstantKey`, `enum InstantIssueCode`, and `enum CloseStatus`, each with
    `as_str()`;
  - `struct CreatedInstant`, `ClosedInstant`, `InstantIssue`, `TaskInstants`;
  - `task_instants(line)`;
  - `place_instant(line, key, minute) -> InstantPlacement { line, changed, refused }`;
  - `remove_instant(line, key)`.
- Implement exactly the contract above: masking, the gate, canonical fields, task-line
  detection, placement via the step-4 scan, the validity order, and place-by-resolve
  refusal.
- Tests live in `src/native/task_instants/tests.rs`:
  - run every case of `tests/fixtures/task_instants/vectors.json` through `include_str!`
    (the `note_stamp.rs::shared_note_stamp_vectors` pattern), panicking on an unknown
    op;
  - property: every non-refused `place` output resolves `key` with that minute and no
    issue for `key`;
  - property: placing the same key and minute twice gives `changed: false`;
  - property: `remove_instant` then `task_instants` gives no minute for `key`.
- Keep the file under about 600 lines, splitting helpers into a submodule if needed.

### 6. No writer calls

Do not call `place_instant` from any production path in this phase. Writers belong to
`rust-birth-writers`, `rust-close-writers`, and `rust-instant-surfaces`.

### 7. Rust key lists and cleaners

- **`highlights_ref/note_snapshot/obsidian.rs` `BOOKKEEPING_FIELDS`:** add `created_at`
  and `closed_at`, and extend `bookkeeping_drops_while_unknown_fields_stay_muted` (about
  line 4115) so both drop. Do not change `refresh`; that is out of scope.
- **`highlights_ref/annotation_tasks.rs::strip_created_task_properties`:** also strip
  `created_at`, matched case-insensitively like `created`. A fresh `[created::]` is
  appended to the generated line, so a copied `created_at` would become a mismatch.
  Leave `closed_at` with its partner. Add a test.
- **`highlights_ref/guard.rs::without_close_date_stamp`:** after stripping the
  sync-inserted `[completion::]` / `[cancelled::]` before `^ref`, also strip one
  `[closed_at:: …]` that immediately precedes it, with single-space separation. A Bob
  close gesture on a `#pdf_task` line then still counts as a checkbox-only difference.
  Add a test.
- **`gcal/lifecycle.rs::split_suffix`:** add `"[closed_at::"` and `"[created_at::"` to
  the shell markers, so a companion lands in the vault-owned suffix and never in the
  hashed title span. Add a test beside
  `completion_fields_stay_in_the_vault_owned_suffix`.
- **`note_tasks`:** add a regression test that `clean_description` strips both
  companions, for example
  `Call the dentist [created_at:: 2026-12-14T19:15] [created::2026-12-14]` →
  `Call the dentist`.
- **Re-audit before finishing.** Run
  `rg -n '"(fresh|refresh|keeps|unblocked|created|completion|cancelled)"' src/native`
  and `rg -n '\[(created|completion|cancelled)::' src/native`. Confirm that any new hit
  beyond findings 5–11 above is either generic or listed here. Fix any real key list of
  the same kind in this phase.

### 8. Verify

- `just docs-check` passes.
- `just check` passes: fmt, clippy with `-D unused`, and every test binary. Use a
  generous timeout and rerun with a larger one if it is killed.
- `git diff` shows no change to `Cargo.toml` versions or `CHANGELOG.md`.
- **Commit** as one conventional commit, for example
  `feat(tasks): add the task-instants contract, shared vectors, and Rust readers`.
  - The body cites `decisions:task-log-entries-are-stamped-at-write`,
    `decisions:task-block-anatomy`, and `decisions:fresh-confirms-at-birth`.
  - No `!`: no CLI or JSON contract changes.

### 9. Bead bookkeeping

Do not create beads. Record each of the following with
`sase bead note bob-cli-y6.5 'PROPOSED FOLLOW-UP: …'`:

- **Book overwrite.** `highlights_ref/overwrite/book.rs::has_custom_fields` treats
  `created_at` as authored, and the regenerated chapter lines would drop a companion.
  When `rust-birth-writers` stamps book births, it must teach both the classifier and
  the regenerator to carry a valid chapter `created_at`.
- **Missed key lists.** Note any real key list found in step 7's re-audit but
  deliberately deferred.

Then run `sase bead epic-symbols bob-cli-y6.5`; it currently has none. Close with
`sase bead close bob-cli-y6.5 --note "<what was verified: docs-check, just check, vector counts>"`.
Never close the parent epic `bob-cli-y6`.

## Acceptance

- `docs/task-instants.md` exists. It is registered in the contracts registry and nav,
  and `just docs-check` is green.
- `docs/date-marks.md` carries the minute display contract, with DT, DN10–15, RO3,
  T10–12, and RA2 vectors.
- `docs/freshness.md` carries P21–P26 and UB20.
- `vault-format.md` is ≤ 6000 words and links the new page.
- `tests/fixtures/task_instants/vectors.json` plus its README exist, and every case
  passes in Rust.
- On every companion-free line, `tasks_suffix_start`, `stamp_fresh`, and
  `mark_unblocked` give byte-identical output: all existing P and UB vectors pass.
  Companion lines follow P21–P26 and UB20.
- `place_instant` never returns a line whose companion the resolver rejects.
- The four key lists are fixed with tests. The `clean_description` regression test
  passes.
- No production writer emits a companion. Nothing changes in Cargo versions or the
  CHANGELOG.
