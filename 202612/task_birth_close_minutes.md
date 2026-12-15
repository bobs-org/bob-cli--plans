---
tier: epic
title: Task birth and close minutes
goal: "Every task Bob witnesses being born or closed records that minute in an optional,
  Bob-owned companion field beside Tasks' unchanged date fields; date marks show the
  minute for today (`+ 19:15`, `✓ 19:42`, `⊘ 08:03`); a note written in its task's
  recorded birth minute is no longer stamped; and no history is invented or rewritten.

  "
decisions:
  value_shape:
    ask:
      Should the companions store the full local datetime `YYYY-MM-DDTHH:MM` rather than
      a bare time?
    choices:
      datetime:
        Self-validating against its Tasks date; Dataview types it; +16 source chars per
        field
      time_only:
        "`HH:MM` only; lighter bytes, but a hand-edited date silently re-attaches the
        time"
    default: datetime
    why:
      A stale or cross-day companion is detected and dropped instead of telling a
      confident lie
    answer: datetime
  close_keys:
    ask:
      Should one `closed_at` key record the close minute for both Done and Cancelled
      tasks?
    choices:
      one_key:
        One `closed_at`; the checkbox says which close it was; cancels gain a minute
      two_keys:
        "`completed_at` on Done and `cancelled_at` on Cancelled; more keys, same
        coverage"
      done_only: Only Done gets a minute; blank-reason cancels keep losing theirs
    default: one_key
    why:
      Blank-reason cancels currently record no minute anywhere; one key keeps lines
      short
    answer: one_key
  note_gate_grace:
    ask:
      Should the note-stamp gate suppress a stamp only in the exact recorded birth
      minute?
    choices:
      strict: Same absolute minute only, plus the kept same-gesture exemption
      one_minute: Also suppress one minute after birth; hides some genuinely later notes
    default: strict
    why:
      Literally the filed "iff"; lossless, and the gesture exemption covers minute
      rollovers
    answer: strict
  memory_note_bullet:
    ask:
      Should the Note Bullet glossary entry say a same-minute note is unstamped once the
      gate lands?
    memory:
      - glossary:note-bullet
    corrects:
      A note added after its task exists leads with `*YYYY-MM-DD HH:MM* — `, and a note
      written with the task does not.
    default: true
    answer: true
  memory_decision_record:
    ask:
      Should the epic record a new decisions strand for task birth/close minute
      companions?
    memory:
      - decisions
    default: false
    answer: true
phases:
  - id: split-leak
    title: Stop Task Split and promote leaking inline fields
    depends_on: []
    size: small
    description:
      "split-leak: fix READY bug bob-cli-xy in the Rust and JS Task Split twins and the
      promote path so inline fields never reach a new task's title, block ID, or alias,
      with shared vectors that already include the new companion keys."
  - id: rust-close-helper
    title: One Rust close-field pair helper
    depends_on: []
    size: medium
    description:
      "rust-close-helper: route every Rust writer and remover of
      `completion`/`cancelled` through one byte-identical pair helper so a later phase
      can add and strip `closed_at` in exactly one place."
  - id: js-close-helper
    title: One JS close-field pair helper
    depends_on: []
    size: medium
    description:
      "js-close-helper: do the same consolidation in bob-plugins for the status-cycler
      dispatcher, the nav cancel batch, and their removers, byte-identical today."
  - id: dql-datetime
    title: Native DQL datetime typing parity
    depends_on: []
    size: medium
    description:
      "dql-datetime: make `bob query` treat `YYYY-MM-DDTHH:MM` values as real DateTimes
      (member access, datetime minus datetime as a Duration, mixed date comparisons) to
      match Dataview 0.5.68."
  - id: instant-contract
    title: Instant contract, shared vectors, and Rust readers
    depends_on: []
    size: large
    description:
      "instant-contract: write the companion storage/validity/display contract and
      shared vectors, add the Rust `task_instants` resolver and minute helpers, extend
      `tasks_suffix_start` and canonical order, and teach every Rust key list about the
      companions."
  - id: rust-instant-surfaces
    title: Rust lints, tidy repair, and additive JSON
    depends_on:
      - instant-contract
    size: medium
    description:
      "rust-instant-surfaces: add the companion lints, let `bob task tidy` repair
      companions on open lines only, expose optional `created_at`/`closed_at` JSON keys,
      and tie-break the closed picker by `closed_at`."
  - id: js-instant-readers
    title: JS instant resolver and placement twin
    depends_on:
      - instant-contract
    size: medium
    description:
      "js-instant-readers: add the bob-plugins `taskInstants` twin and companion-aware
      `freshnessTasksSuffixStart`, copy the shared vectors byte for byte, and teach
      every JS key list about the companions."
  - id: date-mark-display
    title: Date marks show today's minute
    depends_on:
      - js-instant-readers
    size: large
    description:
      "date-mark-display: fold each companion into its date's mark so today reads `+
      19:15` / `✓ 19:42` / `⊘ 08:03`, with exact-minute tooltips, Tasks-result carriers,
      rollover, repair pills, and accessible names; deploy with `bob plugins sync`."
  - id: rust-birth-writers
    title: Rust writers stamp witnessed births
    depends_on:
      - split-leak
      - instant-contract
      - date-mark-display
    size: large
    description:
      "rust-birth-writers: write `created_at` from one clock per gesture at every
      gesture-born Rust creation site and from Keep's own instant, never on recurring
      lines or reconstructions, within capture latency budgets."
  - id: rust-close-writers
    title: Rust writers stamp witnessed closes
    depends_on:
      - rust-close-helper
      - rust-birth-writers
    size: large
    description:
      "rust-close-writers: write `closed_at` through the pair helper for every witnessed
      same-day Rust close, strip it on every reopen, keep it off recurrence clones, and
      leave sync reconstructions date-only."
  - id: js-instant-writers
    title: Plugin writers stamp witnessed births and closes
    depends_on:
      - split-leak
      - js-close-helper
      - date-mark-display
    size: large
    description:
      "js-instant-writers: apply the same witness rule to every bob-plugins birth and
      close writer, including Bob gestures that delegate the close to the Tasks command,
      then deploy with `bob plugins sync`."
  - id: note-stamp-gate
    title: Notes in the birth minute stay unstamped
    depends_on:
      - rust-birth-writers
      - js-instant-writers
    size: medium
    description:
      "note-stamp-gate: add one shared gate (Rust + JS twins, shared vectors) so capture
      and the open-line note scaffold skip the automatic stamp only when the note lands
      in its task's recorded birth minute."
proposed_by: bbugyi200.athena.research.6r.plan
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-14 20:23:37
status: wip
---

- **PROMPT:**
  [prompts/202612/task_birth_close_minutes.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/task_birth_close_minutes.md)

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                                                    | Why                                                                                                                                                                      |
| ------------ | --------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| derives-from | research:202612/task_birth_close_minutes/task_birth_close_minutes__final.md | The consolidated swarm report whose build verdict, companion-field design, witness rule, display grammar, note-stamp gate, and phasing this plan adopts as its baseline. |

<!-- sase:links:end -->

# Plan: Task birth and close minutes

Source task: `~/bob/bob.md#^task-create-close-times` — _"Start automatically storing the
creation time for all tasks that are created!"_, with three sub-requirements: show the
time on the create mark (`+1915` was offered as an example), use the creation minute to
decide when a note bullet gets a stamp, and store completion time too.

Research: `research:202612/task_birth_close_minutes/task_birth_close_minutes__final.md`
(five independent researchers plus a lead verification pass). Verdict: **build**. This
plan adopts that report's recommended solution and requirement adjustments as the
baseline and re-verified its load-bearing claims against bob-cli `2f5437d2` and the
current bob-plugins checkout. Where the code refines the report, the plan follows the
code and says so below.

## 1. Baseline adopted from the report

The one-paragraph design: keep `[created::]`, `[completion::]`, and `[cancelled::]`
date-only forever; add two optional Bob-owned companions,
`[created_at:: YYYY-MM-DDTHH:MM]` and `[closed_at:: YYYY-MM-DDTHH:MM]`, placed left of
the entire Tasks suffix; render each companion inside its date's existing mark; write a
minute only when Bob witnesses the moment or an authoritative source reports it;
suppress a note's automatic stamp only when its write minute provably equals the task's
recorded birth minute. No backfill, no companions written on recurring lines, no
datetime ever inside a Tasks date field.

Requirement adjustments (from the report; restated because every phase depends on them):

| #   | As filed                           | Adjusted to                                                                                                                                                                 | Why                                                                                                                                                                                                                                                                                |
| --- | ---------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| A1  | Time stored in the date fields     | Companions `[created_at::]` / `[closed_at::]`; Tasks fields stay date-only                                                                                                  | Tasks 8.6.0 parses dates with end-anchored `YYYY-MM-DD` regexes and stops at the first value it does not recognize; a datetime blinds every field to its left and is cloned by recurrence. `docs/date-marks.md` vector DN7 already renders `[created:: …T09:30]` as a repair pill. |
| A2  | "All tasks that are created"       | Every **witnessed** creation plus authoritative sources (Google Keep's own instant)                                                                                         | Never invent precision.                                                                                                                                                                                                                                                            |
| A3  | `+1915`                            | **`+ 19:15`**, today only; other days keep `yesterday` / `Dec 8` with the minute in the tooltip                                                                             | Matches the shipped stamp rule "Today shows the time. Any other day shows the day." (`docs/date-marks.md` §Stamps); avoids reading as a signed number or year; same width as `today`.                                                                                              |
| A4  | Stamp iff minute ≠ creation minute | Stamp **unless** written with its task (same draft / scaffold) **or** in its recorded creation minute; backdated and agent-signed leads always stay; unknown minute → stamp | Keeps one-gesture births stable across minute boundaries; preserves provenance; zero regression for legacy tasks.                                                                                                                                                                  |
| A5  | "Completion time too"              | **Close time**: one `closed_at` for Done and Cancelled (see decision `close_keys`)                                                                                          | Verified: `src/native/task_cancel/line.rs::edit_source` returns `CancelLogOutcome::None` for a blank reason, so a blank-reason cancel records no minute anywhere.                                                                                                                  |
| A6  | (unstated) history                 | **No backfill, ever**                                                                                                                                                       | A date without a companion is valid day-precision history.                                                                                                                                                                                                                         |
| A7  | (unstated) neighbours              | Share one minute grammar and reader with `^universal-create-prop`; day-bucket fields (`scheduled`, `fresh`, `unblocked`) never get times                                    | One spelling for one concept; minutes on day buckets are false precision.                                                                                                                                                                                                          |
| A8  | (unstated) prerequisite            | Fix bead `bob-cli-xy` (Split field leak) before any writer adds keys                                                                                                        | Every new trailing key widens that leak.                                                                                                                                                                                                                                           |

## 2. Where the code refines the report (code wins)

1. **`bob task tidy` never rewrites closed tasks.** `src/native/task_tidy/mod.rs` states
   "Done and cancelled tasks are never touched: history is never rewritten." The report
   says tidy cleans orphaned companions; this plan limits tidy repair to **open** lines
   (for example `closed_at` left on a reopened line, or a mismatched `created_at`). On
   closed lines an invalid companion is ignored by readers, shown as the repair pill,
   and reported by lints, but never rewritten.
2. **Readers tolerate any order inside the trailing run.** Custom `bob-*` plugins are
   gitignored in the vault and deployed per host with `bob plugins sync`, and bob-cli
   ships on a daily train, so a stale host will keep running the old
   `tasks_suffix_start` / `freshnessTasksSuffixStart`. Those stop at the unknown
   `created_at` key and insert `[fresh::]` _between_ the companion and `[created::]`.
   Tasks still parses every date in that case. So readers accept a companion anywhere in
   the run of non-Tasks fields directly left of the Tasks suffix; writers always emit
   the canonical order; **misplaced** means inside or right of the Tasks suffix, or
   detached from the trailing run (in the description).
3. **Some Bob close gestures delegate to the Tasks command.** In bob-plugins,
   `toggleActiveCheckboxOpenDone` (`task-status-cycler/src/160-plugin-completion.js`)
   and `applyTasksCommandAndMaybeStamp` (`180-plugin-editor-edits.js`) run
   `obsidian-tasks-plugin:set-status-symbol-to-*` through `tryExecuteTasksCommand`, so
   Tasks writes the date field (and spawns the next occurrence of a recurring task). The
   Bob gesture must add `closed_at` in a post-command step of the same gesture, on the
   closed occurrence only. A raw checkbox click that never enters Bob code stays out of
   scope in v1 (see §9).
4. **`00:00` means different things in stamps and companions.** In the shipped note
   stamp contract, `00:00` means "no time given" (a backdated note shows `today`, not a
   clock). A companion never uses a sentinel: an unknown minute is an absent companion,
   so `[created_at:: …T00:00]` is real midnight and shows `+ 00:00`. The contract doc
   must say this explicitly so the two rules are not "harmonized" later.
5. **No reusable minute formatter exists.** `format_created_timestamp`
   (`src/native/capture_project_note.rs`) emits a frontmatter value with seconds and an
   offset. Add `format_local_minute` / `parse_strict_local_minute` beside
   `format_calendar_date` / `parse_strict_calendar_date` in `src/native/task_fields.rs`,
   honouring `BOB_NOW` and the configured time zone.
6. **Existing `created` spellings differ.** Task Split writes `[created:: X]` (with a
   space) in both languages; every other writer writes `[created::X]`. Readers accept
   both; writers keep their current `created` bytes. Companions are always written
   `[key:: value]`.
7. **The readers-before-writers rollout cannot be enforced on remote hosts by agents.**
   Item 2 makes a stale host safe (readable raw field, no data loss). The display phase
   deploys locally and records which hosts still need `bob plugins sync`; writer phases
   do not wait on remote hosts.
8. **Gcal Event Tasks carry no `[created::]` today**, so they get no `created_at`
   either.

## 3. Storage contract

```markdown
- [ ] #task Call the dentist [created_at:: 2026-12-14T19:15] [created::2026-12-14]
      ^dentist
- [x] #task Call the dentist [closed_at:: 2026-12-14T19:42] [created_at::
      2026-12-14T19:15] [created::2026-12-14] [completion:: 2026-12-14] ^dentist
```

> [!decision] value_shape = datetime Values are local 24-hour `YYYY-MM-DDTHH:MM`,
> zero-padded, no seconds, no offset. Every validity rule below that compares a
> companion's embedded date with its partner date applies.

> [!decision] value_shape = time_only Values are `HH:MM`. A companion attaches to
> whatever partner date sits on the line, so the date-equality checks, the
> `task_time_mismatch` lint, and the cross-day repair pill are dropped; the gate (§6)
> composes `created` date + `created_at` time; Dataview and `bob query` see the
> companions as text (`dql-datetime` still ships as general parity). The docs carry an
> explicit, narrower "local wall-clock minute of that day" promise.

- **Placement is contract.** Both keys join the run-extending non-Tasks set in
  `tasks_suffix_start` (Rust) and `freshnessTasksSuffixStart` (JS). Canonical writer
  order: `[fresh::] [refresh::] [keeps::] [unblocked::] [closed_at::] [created_at::]`,
  then the Tasks suffix. `closed_at` sits left of `created_at` so `created_at` stays
  adjacent to `[created::]` whenever `created` leads the suffix. A freshness stamp lands
  left of both companions.
- **Validity (readers).**
  - `created_at`: exactly one instance on the line; strict value; the line has exactly
    one valid `created` date equal to the companion's date (with
    `value_shape = datetime`); located in the trailing non-Tasks run; the line has no
    `[repeat::]` (writers never put one there, and a Tasks clone would carry a lie).
  - `closed_at`: exactly one instance; strict value; on `[x]` its date equals the one
    valid `completion` date, on `[-]` it equals the one valid `cancelled` date; on an
    open line it is inactive. `closed_at` is valid on a closed recurring occurrence.
  - Anything else is ignored by every reader (the mark falls back to its plain day),
    rendered as the standard dashed-orange repair pill, and reported by lints. Starting
    lint names: `task_time_mismatch`, `task_time_misplaced`, `task_time_duplicate`,
    `task_time_malformed`, `task_time_on_recurring`, `closed_at_on_open_task`.
- **One resolver per language.**
  `task_instants(line) -> { created: {date, minute?}, closed: {status, date, minute?}, issues[] }`,
  Rust and JS twins, run against one shared vector file. It never infers from
  frontmatter, file times, git, or inherited page fields (Dataview task rows inherit
  page `created`; that is not task birth).
- **Never on:** requirements, drawers, managed link rows, log rows, or note bullets
  (`decisions:task-block-anatomy`, `decisions:task-reqs-are-met-with-their-task`). Note
  bullets' own minute property belongs to `^universal-create-prop`.

## 4. Writers: the witness rule

> **Bob writes a minute only when the write is the moment, or an authoritative source
> reports the moment. Otherwise it writes the date alone.**

Mechanics shared by every writer: one clock sample per gesture (a capture draft, a
cascade, a sync run) is used for the date fields, the companions, and the logs
(`decisions:task-log-entries-are-stamped-at-write`); a companion is written only when
its date equals both the partner date the same gesture writes and the gesture's
wall-clock date (a backdated or other-day-attributed write gets the date alone).

| Writer                                                                                                                                                                                                                                                 | `created_at`                                                                                    | `closed_at`                                                                                   |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| Gesture-born creation: capture (CLI, Mac Capture, agents), project-note capture, `O` open-line task, `#task` snippet, Task Split, promote, project seed (both directions), `bob ref create` reading tasks, book births, successor/Close Card creations | yes — the gesture's clock                                                                       | —                                                                                             |
| Google Keep import                                                                                                                                                                                                                                     | yes — Keep's own creation instant projected to Bob's zone (`gkeep/render.rs` already parses it) | —                                                                                             |
| Bob closes: `=x`, Ctrl+Enter, Close Card, complete label, successor-offer close, decay Drop, project-cancel cascade (one shared minute), mail close, `bob task complete` / cancel, `bob ref` checkbox flips                                            | —                                                                                               | yes, iff the close date equals the wall-clock date                                            |
| `[repeat::]` lines                                                                                                                                                                                                                                     | **never**                                                                                       | on the closed occurrence only, added after Tasks (or Bob's settle) spawns the next occurrence |
| Reconstructions: gmail/gcal sync, born-done and past-day event closes, Highlights annotation and PDF checkbox sync, ref-library migration, template copies                                                                                             | no                                                                                              | no (v1)                                                                                       |
| Reopens: every path that strips `completion`/`cancelled` (task-move restore `--reopen`, gmail reopen, project-cancel restore, project reopen, JS cycler un-toggle)                                                                                     | —                                                                                               | stripped by the same pair helper                                                              |
| Raw Tasks checkbox click or Tasks edit modal (no Bob code)                                                                                                                                                                                             | no                                                                                              | no in v1; the mark degrades to `✓ today`                                                      |

Ambiguous writers default to **date-only**: never invent precision.

## 5. Display: one mark, more precise

`docs/date-marks.md` stays the owner. Same glyphs, tones, resting-closed styling, caret
reveal, toggle, and rollover as today. On Mon, Dec 14:

| Stored                        | Label                                         | Tooltip                                                          |
| ----------------------------- | --------------------------------------------- | ---------------------------------------------------------------- |
| Created today 19:15           | `+ 19:15`                                     | `Created Mon, Dec 14 at 19:15 · today`                           |
| Created today, no companion   | `+ today`                                     | `Created Mon, Dec 14 · today`                                    |
| Created yesterday 09:12       | `+ yesterday`                                 | `Created Sun, Dec 13 at 09:12 · yesterday`                       |
| Done today 19:42 (born 19:15) | `✓ 19:42`                                     | `Done Mon, Dec 14 at 19:42 · today` ⏎ `27m after it was created` |
| Cancelled today 08:03         | `⊘ 08:03`                                     | `Cancelled Mon, Dec 14 at 08:03 · today`                         |
| Created today at midnight     | `+ 00:00`                                     | real midnight, never "unknown"                                   |
| Invalid companion             | plain day mark + repair pill on the companion | —                                                                |

- The companion never gets its own chip: it folds into its date's mark (single folded
  span when adjacent; pair-linked reveal when separated), so the caret always reveals
  both raw fields together and copy stays exact.
- Tasks query results (`dash.md`, `blocked.md`, `rotten.md`, `crowded.md`): the
  companion renders inside `.task-description`; the existing frame pass hides it in a
  carrier span and upgrades Tasks' own `.task-created` / `.task-done` /
  `.task-cancelled` spans, leaving Tasks' click-to-edit and postpone handlers intact;
  short mode stays glyph-only.
- Midnight rollover reuses `refreshDateMarksForRollover` with a `data-time` attribute:
  `+ 19:15` relabels to `+ yesterday` in place; no timers, no writes.
- Accessibility: the accessible name is the full tooltip sentence; inspection works from
  keyboard and touch, not hover alone.
- Lead time ("27m after it was created") stays tooltip-only in v1; it is wait time, not
  work time.
- `api.dateMarks` v1 stays frozen; time is an additive option.
- `19:15` and `today` are both five characters; tabular numerals keep the swap free of
  layout shift.

## 6. The note-stamp gate

One shared helper (Rust + JS twins, shared vectors). Rules, in order:

1. **Written with its task** (same capture draft — `planner.task_was_created` in
   `stamp_capture_note_block`, `src/native/capture/plan.rs` — or the `O` → note
   scaffold's `creationNote` flag in
   `task-status-cycler/src/199b-open-line-plan.js::planOpenLineNoteStamp`): no stamp,
   exactly as today.
2. **The lead carries information** — an explicit `YYYY-MM-DD:` backdate or an
   agent-signed `· 🤖 host.agent` lead: keep it. Noise reduction never outranks
   provenance.
3. **No valid `created_at` on the owning task** (every legacy task): stamp — today's
   rule. Never treat a missing time as `00:00` and never compare days only.
4. **Otherwise** suppress the automatic plain lead iff the gesture's minute equals the
   task's recorded absolute minute (full `YYYY-MM-DDTHH:MM` comparison, sampled at the
   write's one clock).

> [!decision] note_gate_grace = one_minute Rule 4 also suppresses when the gesture's
> minute is exactly one minute after the recorded birth minute; vectors add
> `+1 min → unstamped` and `+2 min → stamped`.

Ownership resolves through the anatomy classifier: a note under a req belongs to the
req's owning task; a `^prj` project's `## Notes` resolves to its `^prj` line. Moves,
tidies, splits, and merges never restamp history.

## 7. Settled open questions (beyond the five-decision cap)

The report's remaining open questions, each settled at its recommendation:

| Question                                    | Settled                                                                          | Why                                                                                                                                                                                                 |
| ------------------------------------------- | -------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Key names                                   | `created_at` / `closed_at`                                                       | Unused in the vault; self-describing; one constant per language if ever renamed before writers land.                                                                                                |
| Recurring tasks                             | No `created_at` ever; `closed_at` on the closed occurrence only, after the spawn | Mirrors freshness's `Refusal::Recurring` (`src/native/freshness/placement.rs`: "Tasks would copy the stamp into the next occurrence").                                                              |
| Keep imports                                | `created_at` from Keep's own instant                                             | Authoritative source.                                                                                                                                                                               |
| Retrospective gcal closes                   | Date-only in v1                                                                  | `decisions:ended-synced-meetings-are-born-done` and `decisions:past-day-sync-closes-bob-filed-meetings` attribute closes to the note day; event-end precision needs a raw-vs-buffered choice first. |
| Agent note in the birth minute              | Keep the signed lead                                                             | Provenance.                                                                                                                                                                                         |
| Cancel time                                 | Yes, via `closed_at` (or per `close_keys`)                                       | Blank-reason cancels currently lose their minute.                                                                                                                                                   |
| Coordination with `^universal-create-prop`  | Don't block either; share the minute grammar and `parse_strict_local_minute`     | One spelling for one concept.                                                                                                                                                                       |
| Lead-time display beyond tooltips           | Not in v1                                                                        | The bytes make any later Stats view a query away.                                                                                                                                                   |
| Narrow `^task-props-use-time`               | Yes: only instants get times; `scheduled`, `fresh`, `unblocked` never do         | Day buckets with minutes are false precision.                                                                                                                                                       |
| Hold writers until every host syncs plugins | No                                                                               | §2 items 2 and 7: stale hosts degrade safely; agents cannot deploy remotely.                                                                                                                        |

## 8. Phases

Every phase: cite governing decisions in commits and docs where relevant; Rust/JS twins
always share one vector file owned by bob-cli and copied byte for byte into bob-plugins
(the `tests/fixtures/note_stamp/` pattern); open bob-plugins with `/sase_repo`, run
`npm run build` (never hand-edit generated `main.js`), keep fragments ≤ 1000 lines, run
`npm test`, and finish with `bob plugins sync`; bob-cli runs `just test` and, for docs,
`just docs-check`. Never edit `Cargo.toml` versions or `CHANGELOG.md`
(`decisions:bob-cli-releases-ride-a-daily-train`); mark a commit `!` only when it
changes a documented CLI or JSON contract. Epic phase workers never create beads; record
`PROPOSED FOLLOW-UP:` notes on the phase bead.

### Stop Task Split and promote leaking inline fields

Phase `split-leak`. Repos: bob-cli, bob-plugins. Implements READY bead `bob-cli-xy`.

- Rust `src/native/task_split/plan.rs` (`plan_task_split`, the title from
  `strip_note_stamp`, the task line near line 339) and JS
  `bob-navigation-hotkeys/src/257-task-split-apply.js` (`planSplitBullets`, the
  `taskLine` template) strip **every** inline field (generic, not a `created` special
  case) from the title, block-ID slug, and stub alias before building the new task.
- Promote (Ctrl+Shift+], `getPromoteLineToObsidianTaskRewrite` /
  `addCreatedFieldToObsidianTaskLine` in `task-status-cycler/src/030-task-toggles.js`):
  a bullet whose `created` value is a `YYYY-MM-DDTHH:MM` datetime is normalized to its
  date part so Tasks can read it; a strict date is kept as today; any other value is
  left alone (no new behavior).
- Vectors in `tests/fixtures/task_split/vectors.json` (copied byte for byte into
  bob-plugins) cover `[created::2026-12-01]`, `[created:: 2026-12-01T09:30]`,
  `[created_at:: …]`, `[closed_at:: …]`, and `[fresh::]` bullets.
- Close `bob-cli-xy` with `sase bead close bob-cli-xy --note "<what you verified>"`. If
  it is already closed when this phase starts, verify the fix and add only the new
  vectors.

### One Rust close-field pair helper

Phase `rust-close-helper`. Repo: bob-cli. Pure refactor; output bytes identical.

- Today: `task_complete/tree.rs::add_or_replace_completion_field` (5 callers),
  `task_cancel/line.rs::upsert_cancelled_date` (reached from about 7 sites), the
  add-if-missing writers `highlights_ref/note.rs::stamp_close_date` and
  `ref_tasks/line.rs::stamp_close_date_any_id`, born-closed ref lines in
  `render_ref_task_line`, and four removers (`remove_completion_fields`,
  `task_move/plan.rs::remove_cancelled_fields` / `reopen_task_root_line`,
  `projects/gesture.rs::reopen_pre_edit` via `remove_all_inline_fields`,
  `project_cancel/restore.rs::remove_cancelled_date_if_equal`).
- Add one module (for example `src/native/task_close_fields.rs`) owning
  `set_close(line, status, date, minute: Option<…>)`, `clear_close(line)`, and the
  conditional "remove only if equal" variant; route every site above through it. The
  `minute` parameter exists now and every caller passes `None`.
- Keep each caller's current placement and spacing semantics (characterize them with
  golden tests first); the existing test suite must pass unchanged.

### One JS close-field pair helper

Phase `js-close-helper`. Repo: bob-plugins. Pure refactor; output bytes identical.

- Today: the cycler dispatcher `rewriteTaskLineForLocalFallback` with
  `addOrReplaceCompletionField` / `addOrReplaceCancelledField` / `removeCompletionField`
  / `removeCancelledField` (`task-status-cycler/src/030-task-toggles.js`,
  `050-picker-and-links.js`), and the nav cancel batch `planTaskCancelBatch`
  (`bob-navigation-hotkeys/src/240-cancel-and-lanes.js`) through
  `upsertBulletProperty(…, "cancelled", …)`.
- Introduce one shared close-field helper with the same `minute` parameter, following
  whichever cross-plugin sharing pattern the repo already uses (the bob-ledger-tools
  API, or a checked twin file like `021-note-stamp-twin.js`), and route both plugins
  through it. Characterize current bytes first.

### Native DQL datetime typing parity

Phase `dql-datetime`. Repo: bob-cli. Independent of the rest.

- `src/native/dataview/value.rs` carries `DataviewValue::DateTime(String)`; member
  access (`.hour`, `.minute`, `.day`), datetime − datetime → Duration, and
  datetime-vs-date comparison do not behave like Dataview 0.5.68. Verify each against
  Dataview semantics, fix them, and add `tests/fixtures/dataview_parity` cases for
  `YYYY-MM-DDTHH:MM` inline task fields (sorting, `T.closed_at - T.created_at`,
  `T.created_at.hour`).
- Lexical sorting must stay correct.

### Instant contract, shared vectors, and Rust readers

Phase `instant-contract`. Repo: bob-cli. Readers only — no writer emits a companion yet.

- **Docs first:** `docs/date-marks.md` (fields table, label/tooltip grammar for minutes,
  the `00:00` note from §2 item 4, fold and pair-linked reveal, Tasks-result carrier,
  rollover `data-time`, repair cases, new conformance vectors in the DM/DN/RO/T style);
  `docs/freshness.md` §3 (canonical run order) and §9 (placement vectors with
  companions, including the stale-host order); `docs/reference/vault-format.md` (storage
  contract, validity, witness rule); `docs/task-anatomy.md` if it lists line fields. Run
  `just docs-check`.
- `tests/fixtures/task_instants/vectors.json` + `README.md` (the note-stamp fixture
  pattern): valid pairs, legacy lines, midnight, duplicates, mismatched dates, misplaced
  inside the suffix, stale-host order, open line with `closed_at`, recurring lines,
  `[created:: X]` vs `[created::X]`, quoted/code/indented lines.
- `src/native/task_fields.rs`: `parse_strict_local_minute`, `format_local_minute`.
- Rust resolver `task_instants` (new module beside `task_fields`), running the vectors.
- `src/native/freshness/placement.rs`: `created_at` / `closed_at` extend the run in
  `suffix_start_inner`; writers' canonical order per §3; update the module doc.
- Audit every Rust list that enumerates the run keys (`"unblocked"` / `"keeps"`
  enumerations: `highlights_ref/note_snapshot/obsidian.rs` `BOOKKEEPING_FIELDS`,
  `capture/block_diff.rs`, `capture/output.rs`, `capture/offer_verdicts.rs`,
  `capture/task_complete.rs`, `capture/pomodoro_blocks.rs`,
  `capture/relations_dependents.rs`, `task_status_hooks/output.rs`, `tick/adapters.rs`,
  and any others found) and every title/alias/key cleaner
  (`note_tasks::clean_description` already strips all inline fields; confirm the rest)
  so companions never reach titles, Pomodoro names, Task Link aliases, similar-task
  corpora, or block IDs.

### Rust lints, tidy repair, and additive JSON

Phase `rust-instant-surfaces`. Repo: bob-cli.

- Lints from §3 surfaced through the existing lint/report surfaces that already carry
  freshness lints (follow `freshness/scan.rs`); no new top-level command unless
  `sase/memory/cli_rules.md` is followed.
- `bob task tidy` repairs companions on **open** lines only (drop `closed_at` on an open
  line, drop invalid/duplicate companions, reorder into canonical order); closed lines
  are never rewritten.
- Additive JSON: where a JSON row already reports a task's close date (the
  `capture_task_wikilinks` `closed` field from `closed_on`) or created date, add
  optional `closed_at` / `created_at` siblings; document in
  `docs/reference/json-outputs.md`. Additive only
  (`decisions:mac-capture-is-a-thin-client`: the app decodes with `decodeIfPresent`).
- `capture_dependency_tasks::order_closed_for_picker` (newest close first) tie-breaks
  same-day closes by `closed_at` descending, companion-less rows after timed ones.

### JS instant resolver and placement twin

Phase `js-instant-readers`. Repo: bob-plugins.

- Copy `tests/fixtures/task_instants/vectors.json` byte for byte; add the `taskInstants`
  twin in bob-ledger-tools (exposed on its API for the other plugins) and run the
  vectors.
- `bob-ledger-tools/src/080-freshness-placement.js`: companions extend the run in
  `freshnessTasksSuffixStart` (`FRESHNESS_TASKS_KEYS` stays Tasks-only); canonical
  order; run the updated `docs/freshness.md` placement vectors.
- Audit every JS key list that enumerates the run keys or date keys
  (`139a-task-settle-model.js`, `bob-navigation-hotkeys/src/130-fences-and-status.js`,
  `266-plugin-date-marks.js` key lists, the freshness evaluate/marks files, title and
  alias cleaners) so companions never leak into titles, aliases, or chips.

### Date marks show today's minute

Phase `date-mark-display`. Repo: bob-plugins. Implements §5 against the updated
`docs/date-marks.md`.

- `bob-ledger-tools/src/136-date-marks.js` (`dateMarkLabel`, `dateMarkModel`,
  `dateMarkSources`, `buildDateMarkElement`): label and tooltip use the resolved minute;
  the companion folds into its partner's mark; invalid companions render the repair
  pill.
- `266-plugin-date-marks.js` (Live Preview decorations, `renderDateMarksIn`,
  `refreshDateMarksForRollover`, `relabelRenderedDateMarks`): fold and pair-linked caret
  reveal; `data-time` rollover.
- `267-plugin-date-marks-tasks.js` (`decorateTasksResultDates`): carrier span for the
  companion inside `.task-description`; upgrade `.task-created` / `.task-done` /
  `.task-cancelled`.
- Accessible names; keyboard/touch inspection; tabular numerals; no layout shift.
- Tests: every new vector in `scripts/test-ledger-tools-date-marks*.cjs`; legacy lines
  render byte-identically; plugins-off leaves readable raw fields.
- Add the new cases to `docs/date-marks.md` "Live verification (Bryan, in Obsidian)".
- Finish with `bob plugins sync`, and record on the phase bead which other hosts
  (apollo, the Mac) still need `bob plugins sync` before their own writers matter.

### Rust writers stamp witnessed births

Phase `rust-birth-writers`. Repo: bob-cli (bob-mac-capture only if its fixtures drift).

- Thread the gesture's single clock to every birth site: `capture/plan.rs`
  (`format_task_line` and its callers, `format_task_with_block_id_line`,
  `format_pomodoro_task_line`, the two inline copies in `plan_capture_item_inner`),
  `capture_project_note.rs` (`render_authored_task`, `render_project_note_with_clips`),
  `task_split/plan.rs`, `books/plan.rs::plan_book_birth`, `ref_tasks/line.rs`
  (`render_ref_task_line`, when reached from a creating gesture such as
  `bob ref create`), and `gkeep/render.rs` (Keep's own instant). Date-only
  (reconstructions observed during a sync): gmail-filed tasks (`gmail/sync/file.rs` via
  `format_task_line`), `highlights_ref/annotation_tasks.rs`, and
  `highlights_ref/overwrite/book.rs` (`promote_task_line`) unless the phase shows a
  given call is a user gesture; migrations (`ref_library/migrate_tasks`) stay date-only.
  Thread the minute as an `Option` so each call site states its classification
  explicitly.
- Never on `[repeat::]` lines (including a capture that adds `repeat` at birth), never
  when the written `created` differs from the clock's date.
- Companion placement through the §3 canonical-order helper, never string-appended; `%f`
  / `%f0` births (`decisions:fresh-confirms-at-birth`) produce
  `[fresh::] [created_at::] [created::]`.
- Update `docs/capture.md` byte examples; this changes documented capture output, so
  mark the commit `feat(capture)!:`.
- `decisions:capture-keystrokes-have-latency-budgets`: run `scripts/dev/bench_capture`
  before and after and state the lane cost (expected: O(1) formatting from an
  already-sampled clock). If Mac Capture fixtures embed preview line bytes, update them
  in bob-mac-capture (open with `/sase_repo`) and watch the exact-SHA macOS CI run to
  green with `/sase_monitor`.

### Rust writers stamp witnessed closes

Phase `rust-close-writers`. Repo: bob-cli.

- Pass `Some(minute)` to the pair helper from witnessed closes: `task_complete`
  (`finish_close_node`, `offer_close::edit_done_root`), `task_cancel` (`edit_source`,
  `edit_source_create_log`), `project_cancel/cascade.rs` (one shared minute across the
  cascade, `decisions:project-cancel-takes-its-work`), `task_merge/retirement.rs`,
  `projects/gesture.rs::cancel_pre_edit`, capture `=x` closes, `bob ref` checkbox flips
  (`ref_tasks/edit.rs::flip_checkbox_mark`), and any other Rust caller that a user
  gesture reaches (for example a decay Drop or mail close that shells out to `bob`).
- Pass `None` from reconstructions: `gcal/refile.rs::complete_row`,
  `gcal/plan.rs::render_occurrence`, `gcal/lifecycle.rs`, Highlights PDF checkbox sync
  (`highlights_ref/note.rs`), born-closed ref lines.
- `task_status_hooks/settle.rs::plan_settle`: for a recurring task, `closed_at` lands on
  the closed occurrence after the next occurrence exists, and the spawned line carries
  no companion. Vector: complete a recurring task → exactly one date-only `created` and
  no companions on the next occurrence; the closed one gains `closed_at`.
- Every reopen path strips `closed_at` through `clear_close`: task-move restore
  `--reopen`, gmail reopen (`gmail/sync/reopen_plan.rs::apply_live`), project reopen,
  project-cancel restore (which clears `closed_at` when it removes the matching
  `cancelled`).
- Minute only when the close date equals the clock's date.

### Plugin writers stamp witnessed births and closes

Phase `js-instant-writers`. Repo: bob-plugins.

- Births with the gesture's one clock (the clock the note stamp twin already uses):
  `199b-open-line-plan.js::formatOpenLineTaskLine` (`O`), `030-task-toggles.js` promote,
  `bob-ledger-tools/src/030-snippets.js::computeSnippetExpansion` (`#task` snippet),
  `257-task-split-apply.js`, project seed (`100-yank-and-paths.js`
  `buildProjectTaskLineFromChildBullet`, `buildTaskLineFromProjectNote`,
  `111-project-seed-reqs.js::buildProjectSeedReqTaskLine`).
- Closes through the `js-close-helper` helper with a minute: cycler dispatcher paths,
  `planTaskCancelBatch` and its callers (decay picker cancel, relation cancel, offer
  close, recommended roll). Un-toggles strip `closed_at`.
- Tasks-command closes (§2 item 3): after `tryExecuteTasksCommand` returns from a Bob
  gesture, add `closed_at` to the closed line (the occurrence that now carries
  `completion` / `cancelled`), never to a spawned recurrence; if the post-step cannot
  locate the closed line unambiguously, write nothing.
- Same witness and recurrence rules as the Rust writers; same vectors where shared.
- Finish with `bob plugins sync`.

### Notes in the birth minute stay unstamped

Phase `note-stamp-gate`. Repos: bob-cli, bob-plugins.

- Add the gate helper to `src/native/note_stamp.rs` and its JS twin
  `021-note-stamp-twin.js` (all copies), with gate vectors added to
  `tests/fixtures/note_stamp/vectors.json`: born-with-task unstamped; same-minute second
  gesture unstamped; next minute stamped; legacy task stamped; yesterday-19:15 vs
  today-19:15 stamped; backdated and agent-signed leads preserved; note under a req
  resolves to its owning task; `^prj` `## Notes` resolves to the `^prj` line.
- Wire it into `stamp_capture_note_block` (`src/native/capture/plan.rs`) and
  `planOpenLineNoteStamp` (`199b-open-line-plan.js`), keeping both existing same-gesture
  exemptions first.
- Update `docs/capture.md` §Task-note stamps and the stamp section of
  `docs/date-marks.md`.

> [!decision] memory_note_bullet Update the Content paragraph of the
> `glossary:note-bullet` strand so it says a note added after its task exists leads with
> a stamp unless it lands in the task's recorded creation minute, and a note written
> with the task does not. Use `/sase_memory_write`, then `sase memory init`.

> [!decision] memory_decision_record Author a new `decisions` strand through
> `/sase_memory_write` (claim: task lines carry their birth and close minute in
> `created_at` / `closed_at` beside Tasks' dates; Bob writes a minute only when it
> witnesses it), linking `decisions:task-log-entries-are-stamped-at-write`, then
> `sase memory init`. When this decision is off, record a `PROPOSED FOLLOW-UP:` note
> instead.

## 9. Acceptance criteria

- Capture at 19:15 writes `[created_at:: 2026-12-14T19:15] [created::2026-12-14]` left
  of any `priority` / `scheduled` / `id`; Tasks still parses every field; `dash.md`
  `sort by created` is unchanged; a later freshness stamp lands left of both companions.
- Ctrl+Enter at 19:42 writes the `closed_at` / `completion` pair; reopen removes both; a
  project-cancel cascade shares one `closed_at`; restore clears it.
- Completing a recurring task leaves exactly one date-only `created` and no companions
  on the next occurrence; the closed original gains `closed_at`.
- Live Preview today shows `+ 19:15` / `✓ 19:42`; after midnight `+ yesterday` without
  reload; tooltips show the exact minute; the caret reveals both raw fields; legacy
  `+ today` is unchanged; plugins off shows plain readable fields.
- Note-stamp gate vectors pass in both languages.
- Editing `created` to another day turns the companion into a repair pill, never a
  silent lie; tidy repairs open lines and never touches closed ones.
- `bob query` orders same-day tasks by `created_at` and computes
  `T.closed_at - T.created_at` as a duration.
- Capture latency stays within budget with before/after numbers; no history rewritten;
  no version or CHANGELOG edits.

## 10. Follow-ups (not in this epic)

- **Measured interception of raw Tasks checkbox clicks.** After a week, count closes
  lacking `closed_at` with one saved `bob query`; only if direct clicks are common,
  route `#task` checkbox clicks through Bob's close path (the mail-close-guard
  precedent).
- **Event-end precision for gcal closes**, after choosing raw, buffered, or clipped end.
- **`^universal-create-prop`** reuses `parse_strict_local_minute` and the minute grammar
  for note bullets; settle its key spelling before that bead's writer phase.
- Any other host's `bob plugins sync` after the display phase (apollo, the Mac).

## 11. Governing decisions

`decisions:task-log-entries-are-stamped-at-write` (minute stamps at write; one stamp per
gesture; field dates stay dates; no backfill), `decisions:task-block-anatomy`,
`decisions:task-reqs-are-met-with-their-task`, `decisions:mac-capture-is-a-thin-client`,
`decisions:capture-keystrokes-have-latency-budgets`,
`decisions:bob-cli-releases-ride-a-daily-train`,
`decisions:ended-synced-meetings-are-born-done`,
`decisions:past-day-sync-closes-bob-filed-meetings`,
`decisions:project-cancel-takes-its-work`, `decisions:fresh-confirms-at-birth`,
`decisions:task-decay-is-one-ladder`, `decisions:unblocked-tasks-are-offered`,
`decisions:decision-rules-are-read-at-planning-time`.
