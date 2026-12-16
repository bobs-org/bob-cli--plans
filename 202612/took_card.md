---
tier: epic
title: "Took card: closing a planned task records its past Pomodoro"
goal: 'Closing a task whose Task Link is planned under one of today''s untimed Pomodoro
  placeholders (Obsidian Ctrl+Enter, or `!note:id` + Return in Mac capture) asks "How
  long did it take?" before anything is written, and one keystroke records a correctly
  typed, correctly timed past Pomodoro holding only that task''s link. The link never
  again lands in an unrelated closed session, and every other close behaves exactly as
  it does today.

  '
decisions:
  enter_default:
    ask: What should Enter on the Took card do before any duration key is pressed?
    choices:
      record_5m: Records the highlighted 5m ending now; bob's default answer is 1
      no_time: Closes with no session, like 0; minutes always need a digit
    default: record_5m
    why:
      55-68% of real records are 5m, and every eligible task was planned and worked
      today
    answer: record_5m
  digit_commit:
    ask: Should a digit commit the record in one keystroke when its window is clean?
    choices:
      instant:
        1-9 commit at once; a dirty window explains first and commits on a second press
      staged:
        1-9 only move the highlight; Enter commits, costing one more key every time
    default: instant
    why:
      One key covers most real closes; take-back and the dirty-window guard keep it safe
    answer: instant
  zero_disposition:
    ask: Where should the closed task's link go when the answer is 0 (done, no session)?
    choices:
      consume:
        Leaves today's plan; its notes stay as text and only an emptied placeholder goes
      strike_in_place: Stays struck under its placeholder, which keeps it
    default: consume
    why:
      The fallback dump was the wrong type 7 of 8 times; consumption matches existing
      writers
    answer: consume
  running_session:
    ask: Should a close while a different session's timer runs open the Took card in v1?
    choices:
      no_card: No card; the link joins the running session exactly as today
      earlier_slots:
        Card offers only windows that end before the running session started
    default: no_card
    why: Zero running-row relocations since 2026-11-16; manual x= still covers the case
    answer: no_card
  memory_took_decisions:
    ask:
      Publish the two new decision records (Took card, identity-scoped record) when this
      epic lands?
    memory:
      - decisions
    default: false
    answer: true
phases:
  - id: took-planner
    title: bob-cli identity-scoped past record engine
    depends_on: []
    size: large
    description:
      "took-planner: add the Rust eligibility predicate with shared vectors, extract an
      identity-scoped fresh-row mode from the x= past planner, give task_complete
      retirement a per-identity destination override, and implement 0's link
      disposition, all proven by tests with no CLI surface yet."
  - id: took-flag
    title: bob capture -T/--took answer flag
    depends_on:
      - took-planner
    size: medium
    description:
      "took-flag: expose the engine as the additive -T/--took answer on one whole-item
      !note:id close, covering the open-task close, the already-done ledger-only settle,
      took_* refusals, the stale-window guard, JSON and human receipts, and
      capture/JSON/hooks docs."
  - id: took-offer
    title: past_record dry-run offer table
    depends_on:
      - took-flag
    size: medium
    description:
      "took-offer: add the additive past_record object to !note:id dry runs (capability
      flag, eligibility reason, slot table with per-digit verdicts, answers, teaching
      copy, gap annotations, ribbon beads, default, manual draft), golden-test every
      answer against -T, and bench the dry-run lane."
  - id: took-card
    title: bob-ledger-tools Took card component
    depends_on:
      - took-offer
    size: medium
    description:
      "took-card: build the Took card in bob-plugins' bob-ledger-tools as a cross-plugin
      API that renders a past_record offer with the shared day ribbon, keycaps, slot
      cycling, the dirty-window guard, = raw edit, Esc/q/Ctrl+[ cancel, and
      accessibility, resolving to an answer or a cancel."
  - id: took-close
    title: task-status-cycler Ctrl+Enter integration
    depends_on:
      - took-card
    size: large
    description:
      "took-close: wire the card into task-status-cycler's Ctrl+Enter close (ask first,
      existing pipeline, then one bob capture -T settle), with mirrored eligibility
      vectors, capability gating, handled cancel, skipped own retirement for the handed
      identity, failure fallback, take-back, walk and Gap Note chaining, docs, and bob
      plugins sync."
  - id: took-mac
    title: Bob Mac Capture Took step
    depends_on:
      - took-offer
    size: large
    description:
      "took-mac: add the preview row, the in-panel Took step before successor offers,
      the past_record capability gate, and the single -T submit to bob-mac-capture, with
      protocol docs, a preview-lane bench, and the exact-SHA macOS CI run watched to
      green."
proposed_by: bbugyi200.apollo.research.9k.plan
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-16 15:55:57
status: wip
---

- **PROMPT:**
  [prompts/202612/took_card.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/took_card.md)

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                                                 | Why                                                                                                                                                                                                   |
| ------------ | ------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| derives-from | [research:202612/ctrl_enter_took_card/ctrl_enter_took_card__final.md][1] | Lead research report for bob.md#^ctrl-enter-creates-past-poms; its verdict (build), requirement adjustments R1-R5, Took card design, -T/--took contract, and open questions are this plan's baseline. |

[1]:
  https://github.com/bobs-org/bob-cli--research/blob/HEAD/202612/ctrl_enter_took_card/ctrl_enter_took_card__final.md

<!-- sase:links:end -->

# Plan: The Took card — closing a planned task records its past Pomodoro

This plan implements the recommendation of the lead research report
`research:202612/ctrl_enter_took_card/ctrl_enter_took_card__final.md` for
`bob.md#^ctrl-enter-creates-past-poms` ("Closing tasks with task links should create
past pomodoros!"). The report's verdict is **build it**; its recommended design and its
requirement adjustments are adopted as the baseline below and are not relitigated here.

## 1. The problem in one example

Today, closing a task whose link sits in an untimed placeholder `- [ ] () — NAME` runs
the Pomodoro Marker retirement order (`docs/task-status-hooks.md`, "The containing
bullet is relocated according to this order"): (1) the single open timed Pomodoro, else
(2) the **last completed Pomodoro in document order**, else (3) strike in place. Rule 2
attributes the work to the wrong type and time with zero minutes:

```markdown
- [x] (**1345-1355** [t:: 10m]) — FIX
  - ~~[[sase#^fix-stranded-escalate]]~~
  - 🍅 ~~[[dev#^ref-claude-reset-support-request]]~~ ← a READ task, in FIX, 51 min late
- [ ] () — READ
  - [[job#^ref-paperclip-founding-engineer]]
```

After this epic, `Ctrl+Enter` then `1` on that READ task writes:

```markdown
- [x] (**1345-1355** [t:: 10m]) — FIX
  - ~~[[sase#^fix-stranded-escalate]]~~
- [x] (**1450-1455** [t:: 5m]) — READ
  - 🍅 ~~[[dev#^ref-claude-reset-support-request]]~~
- [ ] () — READ
  - [[job#^ref-paperclip-founding-engineer]]
```

The sibling link and its placeholder stay put; Worked time, per-type stats, Gap Time,
and Gap Notes become correct without typing `x=`.

## 2. Baseline requirements (adopted from the report)

The report's adjustments to the task's four bullets, adopted as written:

- **R1 — Narrow eligibility.** The card opens only for a non-exempt close of a task
  whose live dedicated Task Link sits under one of today's open **untimed** `()`
  placeholders, while no timed row is open. Exempt: PRE/POST checklist rows, Event
  Tasks, recurring tasks, bank/gap/requirement rows, other days' notes, bulk multi-task
  closes, and mobile.
- **R2 — Duration and slot on both surfaces.** Obsidian and the Mac capture panel show
  the same card: duration plus time slot, one keypress apart.
- **R3 — Same machinery, selected by identity.** "Same machinery as `x=`" means the same
  planner and answer grammar, selected by task identity. It does not mean `x=NAME`
  placeholder reuse, and it does not mean a client-composed positional draft. The record
  is a fresh row holding only the closed task's link and that link's own child notes.
- **R4 — Opt-out per close, never automatic.** Enter takes the default, `0` closes with
  no session, and Esc cancels with the task still open.
- **R5 — Zero new capture grammar.** The card is a front end to the planner. `-T` is an
  answer flag; plain `bob capture` without it is byte-identical; all JSON is additive,
  so the change rides the daily release train with no `!` break.

## 3. Where the code refines the report

All of the following were verified against bob-cli `7909f7d2`, one commit after the
report's `26d8d2db`. Each item adds detail the phases need; none contradicts the
report's design.

1. **Retirement is shared with reconcile.** Capture-side retirement
   (`src/native/task_complete/retirement.rs::retire_completed_links`) runs the reconcile
   structural planner (`plan_structural_changes` / `apply_structural_plan` in
   `task_status_hooks`) with its dedupe flag on. The per-identity destination override
   must be an optional input that only the `-T` path passes. `bob task reconcile` passes
   none and stays byte-identical.
2. **A stale-window guard already exists.** The hidden `--expect-past-windows` flag and
   the `pomodoro_past_windows_changed` refusal already protect `x=` submits, and the Mac
   sends them (`BobProcessClient.swift`). The report says "the rounded boundary is
   rechecked on submit". That recheck reuses this guard; no new guard is invented.
3. **Capability follows the same-executable preview pattern.** The Mac already gates
   `--req-choice` on the dry-run capability `pull_in.reqs.supported`. The Took card
   gates `-T` the same way, on `past_record.supported`.
4. **The plugin retires links itself.** In bob-plugins,
   `task-status-cycler/src/130-plugin-references.js::finalizeClosedTasks` runs
   `retireClosedTaskReferencesNow` (`retireClosedTaskReferencesInText`). This is the
   "plugin's own strike" that must skip the identity handed to bob.
5. **Shared vectors have a convention.** bob-cli
   `tests/fixtures/event_task_close/vectors.json` is the source of truth. bob-plugins
   mirrors it byte-for-byte under
   `plugins/task-status-cycler/scripts/fixtures/event_task_close/`, with a README that
   pins the bob-cli commit. The Took eligibility vectors follow the same convention.
6. **The planner functions exist with module visibility.** `compute_preflight`,
   `compute_pinned_preflight`, `compute_clock_preflight`, and `preflight_overlaps` in
   `src/native/capture/pomodoro_past.rs` are `pub(super)`/private. Extracting them is a
   refactor inside `src/native/capture/`, and `x=` stays byte-identical.
7. **`-T` is free.** `bob capture`'s short options include `-t` (`--task`) but no `-T`
   or `-W`.
8. **The report's `research:` label does not resolve from this project.** The report was
   read through its recorded `file:` snapshot, and the lineage link above names the
   canonical label.

## 4. Governing decisions

Applied: `decisions:mac-capture-is-a-thin-client`,
`decisions:capture-keystrokes-have-latency-budgets`,
`decisions:start-now-shows-the-gap-it-brackets` (bob precomputes the table; the client
selects and never computes), `decisions:today-is-read-from-the-ledger` (narrowed by R1),
`decisions:answering-advances-the-walk`, `decisions:successor-jump-parks-the-walk`,
`decisions:ctrl-enter-leaves-pre`, `decisions:event-task-links-close-by-the-clock`,
`decisions:q-and-ctrl-bracket-mirror-esc`,
`decisions:consumption-keeps-notes-and-recorded-time`,
`decisions:open-pomodoro-names-follow-task-links`,
`decisions:pomodoro-names-are-configured-types`,
`decisions:off-clock-note-defaults-filter-by-task-type`,
`decisions:gap-fill-tokens-pin-the-clock`, `decisions:gap-time-is-read-from-the-ledger`,
`decisions:gap-notes-follow-their-stretch`,
`decisions:task-lines-carry-birth-and-close-minutes`,
`decisions:close-selections-list-explicitly`, `decisions:unblocked-tasks-are-offered`,
`decisions:theme-hue-is-config-pin-exempt-area-hash`, and
`decisions:bob-cli-releases-ride-a-daily-train` (additive flag and JSON; no `!`).

Deliberate deviation: `decisions:named-clock-pins-record-their-placeholder` governs `x=`
clock pins, where "the placement suffix says when, not what". A close already knows
_what_, so a Took record uses identity scope, not placeholder reuse. The `x=` behavior
that decision governs is unchanged. Recording this deviation as a decision record is
`memory_took_decisions` (§9).

## 5. Shared design contract

Every phase implements against this section. bob-cli owns every rule in it; clients
render and select.

### 5.1 Eligibility

A close is **eligible** when all of the following hold:

- The gesture completes a non-recurring `#task` (open → Done) that is not an Event Task
  and not a `#gtd #pre/#post` checklist row.
- Today's daily note has, under `## Pomodoros`, an open **untimed** `()` entry with a
  live dedicated Task Link to that task. Identity is the resolved (vault-relative path,
  block ID). Plain, embedded, and aliased dedicated links qualify. Struck links,
  mentions, prose, fences, Depends-On and relation lines, and closed history do not.
- No timed row is open, including an overdue running row.

Stable snake_case refusal reasons are `running_session`, `no_placeholder_link`,
`duplicate_link` (two or more live dedicated links to the identity across today's
untimed entries), `event_task`, `recurring`, `checklist`, `not_today` (no daily note, or
an already-Done task not completed today), `canceled`, and `not_task`. The already-Done
variant (§5.4) additionally requires the link to still be unstruck under its placeholder
and the completion date to be today. Obsidian decides eligibility from its synchronous
Today cache so the card opens instantly; **bob re-checks at commit and is
authoritative**, so a stale cache can never authorize a write.

> [!decision] running_session = earlier_slots A running timed row no longer refuses. The
> slot table offers only windows that end at or before the running row's start, and the
> `ending now` and `after the last session` slots are dropped. `running_session` stays a
> refusal reason only when no earlier window exists. The shared vectors gain
> running-session cases.

### 5.2 Answer grammar

An answer is `0`, or the duration-and-placement part of `x=E[s][!]` with an optional
configured-type name: `1`, `3`, `2~`, `2~1245`, `3!`, `fix2`. It is parsed by the
existing `x=` past-token parser, not by string concatenation. Durations stay on the
5-minute grid. A typed name is gated by `decisions:pomodoro-names-are-configured-types`.
The outcome is fixed: the task completes.

### 5.3 The row it writes

- **Name.** The task's effective type, via the `settle_closed` one-worked-type rule
  (`src/native/pomodoro_themes/agree.rs`), falling back to the placeholder's name.
- **Clock.** The counted-links rule. An off-clock task records `[off:: Nm]`, which takes
  space but adds zero Worked minutes.
- **Placement.** The `x=` planner, unchanged: preflight, an overlap guard on both clocks
  (including occupancy through now and future timed rows), `!` trims, chronological
  insert through `ledger_place`, and clock pins for gap fills. An older gap is addressed
  by its clock edge, never by row index. The end-of-day boundary `…-0000` is allowed; a
  start before midnight is refused.
- **Content.** Only the identity's link bullet moves, carrying its own child notes, in
  canonical struck form `🍅 ~~[[…]]~~`. Sibling links, sibling notes, prose, and the
  placeholder stay. The placeholder is removed only when this operation emptied it;
  otherwise `agree_entry` may rename it.
- **Close stamps.** `[completion:: today]` and `[closed_at::]` at the gesture minute are
  written by the close path that already owns them (Tasks plus the follow-up in
  Obsidian, the capture minute on the Mac). The recorded interval never forges the close
  minute, and the close minute never moves the interval.
- **Answer `0`.** Records no session:

> [!decision] zero_disposition = consume The identity's link is consumed from today's
> plan. Its authored child notes stay as clean task text, and the placeholder is removed
> only when this operation emptied it, using the same consumption helper and
> only-emptied rule as Blocked-task consumption.

> [!decision] zero_disposition = strike_in_place The identity's link is struck in place
> under its placeholder (retirement rule 3) and is never relocated. The placeholder
> keeps it.

### 5.4 `bob capture -T, --took <ANSWER>`

- This is a public option with a short alias, listed alphabetically in help, with value
  name `N[~SLOT][!]|0`. It applies to exactly one whole-item `!note:id` item in the
  draft. Zero such items is a usage error (`took_needs_close`). Two or more is
  `took_ambiguous` (exit 1, nothing written). Other non-`!` items may share the draft.
- **Task open** (the Mac path): the task closes exactly as `!` does today: the
  `[closed_at::]` capture minute, dependent recovery, and successor offers through the
  existing `-p/-x/-X/-j` flags. Retirement's fallback for this identity is replaced by
  the record in §5.3, or by the `0` disposition. Every other completed identity keeps
  the normal retirement rules and can never land in the new row.
- **Task already Done today** (the Obsidian settle): ledger-only. Nothing is recovered,
  offered, or written to the task line. This extends the idempotent `already_done`
  action, so a retry is safe.
- **Not eligible**: refuses `took_not_applicable` (exit 1, nothing written), with
  `reason` from §5.1.
- **Stale guard**: `--expect-past-windows <window>` is honored for the Took window, and
  a mismatch refuses `pomodoro_past_windows_changed`.
- `--dry-run -T <answer>` previews exactly the write.
- **Without `-T`**: byte-identical to today, including human and JSON output.
- **Output**: an additive per-item `took` object, roughly
  `{answer, outcome: recorded|skipped, row: {line, name, window, minutes, clock}, source: {line, name, removed}, disposition: moved|consumed|struck}`.
  The existing `gap_note` offer chain is preserved exactly as after `x=`. The human
  receipt is one colored line, `✓ Done · READ 14:50–14:55 · 5m`, followed by the
  existing tail.

### 5.5 `past_record` dry-run offer

Every whole-item `!note:id` dry run from a supporting bob carries `past_record`. When
the close is ineligible it is `{supported: true, eligible: false, reason}`. When the
close is eligible it is the full offer:

```json
{
  "supported": true,
  "eligible": true,
  "task": {
    "path": "dev.md",
    "block_id": "ref-claude-reset-support-request",
    "title": "Read Claude reset support request"
  },
  "source": { "line": 41, "name": "READ", "siblings": 1 },
  "name": "READ",
  "clock": "on",
  "hue": { "...": "the same hue object theme pills already carry" },
  "as_of": "1453",
  "default": { "slot": 0, "n": 1, "answer": "1" },
  "slots": [
    {
      "key": "now",
      "kind": "now",
      "label": "ending now",
      "edge": "1455",
      "rounded": 2,
      "gap": null,
      "options": [
        {
          "n": 1,
          "minutes": 5,
          "verdict": "ok",
          "answer": "1",
          "window": "1450-1455",
          "manual": "x=…"
        },
        {
          "n": 3,
          "minutes": 15,
          "verdict": "trim",
          "answer": "3!",
          "window": "1440-1455",
          "trim": { "name": "FIX", "minutes": 5 },
          "message": "takes 5m from FIX · press 3 again to trim"
        },
        {
          "n": 9,
          "minutes": 45,
          "verdict": "refuse",
          "code": "…",
          "message": "No free 45m slot ending now"
        }
      ]
    }
  ],
  "ribbon": { "...": "the Gap Note offer's neighbour-bead payload" }
}
```

Slots run in this order: `ending now`, then `after the last session` (when it differs),
then open gaps newest first. There are at most 6 slots in total, each with `n = 1…9`.
Gap slots answer with clock pins, and an annotated gap carries its Gap Note excerpt in
`gap.note`. Clients treat any option that is not `ok`, and any annotated slot, as dirty
(§5.6). `manual` is a bob-authored `x=` draft that records the same window without the
link, used by the plugin's failure chip. Field names may be refined by `took-offer`, but
the semantics may not, and the final shape is documented in
`docs/reference/json-outputs.md` before any client phase starts.

> [!decision] enter_default = no_time `default` is `{answer: "0"}`, and Enter means
> "done, no session". Minutes always need a digit (`1` = 5m). The card still opens with
> the 5m ending-now option visually highlighted as the suggested first digit.

### 5.6 The Took card (identical keys on both surfaces)

```text
╭───────────────────────────────────────────────────────────────────────╮
│  ✓ DONE   Read Claude reset support request                  ● READ  │
│           How long did it take?                                       │
│   12:45 ┄┄┄ gap ┄┄┄ 13:45 ▐▌ FIX ▐▌ 13:55 ┄┄┄┄┄┄ 55m ┄┄┄┄┄┄ ▐█▌ 14:55 │
│                                                      ╰ 14:50–14:55    │
│   ①  5m    ②  10m    ③  15m    ④  20m    ⑤  25m    ⑥–⑨               │
│   ~  ending now  ·  after FIX 13:55  ·  gap 12:45 ◦ lunch             │
│   x=read1                    0 no session · = edit · esc keep open    │
╰───────────────────────────────────────────────────────────────────────╯
```

| Key                       | Action                                                                               |
| ------------------------- | ------------------------------------------------------------------------------------ |
| `1`–`9`                   | Record N blocks (5N minutes) in the selected slot and close (see `digit_commit`)     |
| Enter                     | Commit the highlighted choice (see `enter_default`)                                  |
| `~` / Tab, Shift-Tab, ↑/↓ | Cycle the slot; the ribbon's ghost block moves live; nothing commits                 |
| `h`/`l`, ←/→              | Move the duration highlight; the ghost block resizes; nothing commits                |
| `0`                       | Close with no session (§5.3)                                                         |
| `=`                       | Edit the raw answer token in place; Enter commits; bob's teaching errors show inline |
| Esc / `q` / Ctrl+[        | Cancel: nothing is written anywhere and the task stays open                          |

> [!decision] digit_commit = instant A digit whose option is `ok` in a non-annotated
> slot commits immediately. Any other digit explains on its first press ("takes 5m from
> FIX · press 3 again to trim, or 2 to fit"; "gap has a note: ◦ lunch") and commits only
> when the same digit is pressed again. Take-back (§6.3) is the safety net.

> [!decision] digit_commit = staged Digits only move the highlight and update the ghost
> block and `x=` token. Enter commits. Dirty options still show their explanation before
> Enter commits them.

Visual language: the ribbon is the shared day ribbon that the Gap Note card, Day strip,
and Mac idle agenda already draw. Occupied time uses the muted type colours, and the
proposed interval is one outlined ghost block wearing the hue bob reports (solid for
Worked, dashed for off-clock), animated in about 120 ms while respecting reduced motion.
Keycaps reuse the Task Card's hollow teaching digits. Times are tabular. The card keeps
a fixed height. Shape, clock label, and exact times carry meaning without relying on
colour, and the live `x=read1` token teaches the grammar. When no slot fits, the card
says "No free 10m slot · try 5m or finish without time"; recording is disabled, but `0`
and Esc remain. Selection changes are announced together for assistive tech, and the
chips behave as a normal radio group.

## 6. Surface integration

### 6.1 Obsidian: ask first, write last

1. For a Gmail Task, the Mail Close Card comes first; only `y` continues.
2. The **Took card** opens. Nothing has been written yet. It opens instantly from the
   Today cache and the ledger-tools day-ribbon model, then fills slot labels and
   per-digit verdicts when the dry-run offer arrives. A digit pressed before the offer
   arrives still commits, and bob validates it.
3. The **existing close pipeline runs unchanged**: Tasks set-status, the `[closed_at::]`
   follow-up, transclusion closes, and `finalizeClosedTasks` (recovery plus the
   successor picker). The one exception is that `retireClosedTaskReferencesNow` skips
   the handed identity's links in today's daily note.
4. The daily note is saved if it is open in an editor. Then the plugin runs
   `bob capture -T <answer> -f json -- '!<path>:<id>'`, passing `--expect-past-windows`
   for the chosen window.
5. A receipt toast follows, then walk advance or park, then the Gap Note card if and
   only if bob's result carries `gap_note.offer`.

Successors run before the record because picked successor links are placed into the
predecessor's placeholder. Running the record first could empty and remove that
placeholder.

| Failure                                                                             | Result                                                                                                                                             |
| ----------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| Esc on the card                                                                     | Nothing written; the walk stays put; the gesture counts as handled (no fall-through to another Ctrl+Enter owner)                                   |
| bob refuses or fails at step 4                                                      | The task stays closed; the plugin strikes the link in place (never the last-completed dump) and shows bob's message plus a copy chip with `manual` |
| Eligibility changed meanwhile (e.g. a reconcile retired the link during the picker) | `took_not_applicable`; same fallback                                                                                                               |
| Daily note changed on disk                                                          | bob's changed-on-disk abort; re-save and retry once, then fall back                                                                                |
| Divergent split views / unverifiable buffers                                        | Refuse before asking; today's close                                                                                                                |
| Missing or old bob, mobile, unknown capability                                      | Today's close, byte-identical                                                                                                                      |

### 6.2 Mac capture

The live dry-run preview's ledger row for an eligible `!note:id` reads "Asks how long it
took · READ planned", with the default window ghosted on the ribbon. Return opens the
in-panel **Took step**, with the same keys and visual language; Esc backs out one layer
to the draft. The step sits in `CapturePanelModel.swift`'s
`submit → choice → continueSubmit` pipeline before Pull-In and inbox routing. The
successor-offer step follows, then **one**
`bob capture -T <answer> --expect-past-windows <window> … -- '!note:id'`, then the
existing Gap Note card. The step is gated on `past_record.supported` (decoded with
`decodeIfPresent`). The app never passes `-T` to an older binary. A draft, executable,
vault, or generation change invalidates the choice. Swift renders and selects; it
computes no windows and reads no vault data.

### 6.3 Take-back (Obsidian)

The cycler keeps an in-memory receipt per handed identity: the daily-note path and the
bytes before and after bob's write. A same-day Ctrl+Enter reopen of that task restores
the "before" bytes only if the note still equals "after" (preimage-checked). Otherwise
the reopen proceeds normally with the notice
`READ 14:50–14:55 stays recorded (edited since)`. A later ordinary reopen always
preserves recorded time. This mirrors the successor take-back receipts
(`136-plugin-successor-receipt.js`).

## 7. Phases

Cross-repo rules for every phase:

- bob-cli ships only through the daily release train. Never edit `Cargo.toml` versions
  or `CHANGELOG.md`. Everything here is additive, so there is no `!`.
- The bob-plugins and bob-mac-capture phases open their repo with `/sase_repo`
  (`sase repo open bob-plugins` / `sase repo open bob-mac-capture`) and read its
  `AGENTS.md` first. Plugin changes deploy with `bob plugins sync`, never by editing
  `~/bob/` directly.
- The plugin and Mac phases test against a locally built bob with `-T` while the
  installed bob may still be older, which is why their capability fallbacks are
  mandatory.

### 7.1 `took-planner` — bob-cli identity-scoped past record engine (large)

This phase builds the engine with no CLI surface; its tests drive it directly.

1. **Eligibility predicate** (§5.1). Add it as a new capture module (for example
   `src/native/capture/took.rs`). Inputs are the task identity, the staged task note and
   day text, today/now, and the open vs already-Done-today mode. The output is
   `Eligible { placeholder entry (line, name, sibling count), link bullet range, effective type, clock }`
   or `NotApplicable { reason }`.
2. **Shared vectors.** Add `tests/fixtures/took/eligibility.json` plus a `README.md`
   that declares bob-cli the source of truth and that the Obsidian mirror consumes every
   case not marked `rust_only`, following `tests/fixtures/event_task_close/`. A Rust
   test consumes every vector. Cover every reason in §5.1, plain, embedded, and aliased
   links, struck links, mentions, Depends-On lines, an overdue running row, and the
   already-Done variant.
3. **Identity-scoped record mode.** Extract placement planning from
   `src/native/capture/pomodoro_past.rs` (`compute_preflight`,
   `compute_pinned_preflight`, `compute_clock_preflight`, `preflight_overlaps`, the
   `pomodoro_timeline` segment and pin logic, and the `ledger_place` chronological
   insert) behind a function that takes one parsed answer and writes a fresh
   single-identity closed row (§5.3) instead of selecting a placeholder. The `x=` suites
   must pass unchanged.
4. **Retirement destination override.** Extend `retire_completed_links`
   (`src/native/task_complete/retirement.rs`) and the structural planner it calls with
   an optional per-identity destination. Only that identity's dedicated bullet, with its
   own child notes, moves into the new row in `🍅 ~~[[…]]~~` form. Every other identity
   keeps the original destination set and can never target the new row. Only-emptied
   placeholder removal still applies. Reconcile passes no override and stays
   byte-identical, which a reconcile snapshot test proves.
5. **Answer `0`.** Implement §5.3's disposition. This phase owns it for both
   `zero_disposition` branches.
6. **Tests.** Cover the §1 live-bug fixture exactly; a sole-link placeholder (the
   placeholder is removed); a prose note under the placeholder (it stays); a link with
   its own child notes (they move with it); an off-clock task (`[off::]`, zero Worked);
   a `!` trim; a `~HHMM` gap pin; the midnight boundary; an overlap refusal; reconcile
   run twice afterwards (no duplicate, no movement); and Worked minutes, Gap Time, and
   attribution recomputed from the final ledger.

### 7.2 `took-flag` — `bob capture -T/--took` (medium)

1. Implement §5.4 in `src/native/capture/cli.rs` and the request plumbing, following
   `sase/memory/cli_rules.md`: a short alias, alphabetical help, and excellent `--help`
   text. Parse the answer with the past-token parser (§5.2), with teaching usage errors
   for malformed answers.
2. Route the open path through `complete_existing_task`
   (`src/native/capture/task_complete.rs`) with the identity override. Route the
   already-Done path through the extended `already_done` branch as a ledger-only settle.
3. Honor `--expect-past-windows`, and commit through capture's guarded batch
   (`src/native/capture/commit.rs`). Add a fault-injected failed second file write that
   rolls back the whole batch.
4. Add the `took` JSON object, the human receipt, `took_*` refusals with `reason`, and
   dry-run parity. Add a byte-identical snapshot of a representative `!` capture without
   `-T`.
5. Add a golden test: for a placeholder holding only the closed task's link, `-T 1`
   leaves the same daily-note bytes as the equivalent manual `x=` capture that completes
   that link.
6. Docs: a new subsection under `docs/capture.md` § "Completing tasks with '!'",
   `docs/reference/json-outputs.md` (the `took` object and `took_*` codes), and a note
   in `docs/task-status-hooks.md` § Pomodoro Marker that a `-T`-handed identity bypasses
   relocation rules 1–3. Run `just docs-gen` and `just docs-check`, after reading
   `sase/memory/docs.md`.

### 7.3 `took-offer` — `past_record` dry-run offer (medium)

1. Attach §5.5's `past_record` to every whole-item `!note:id` dry run, computed from the
   already-parsed day rows with no new vault reads. Reuse the Gap Note offer's
   neighbour-bead payload for `ribbon`, and the theme hue object for `hue`.
2. Compute per-option verdicts by running the §7.1 planner on each candidate answer: at
   most 6 slots × 9 digits, on the dry-run lane only. Add `default` (per
   `enter_default`), the `rounded` minutes, Gap Note excerpts, and `manual`.
3. **Golden contract test:** for every option of every fixture day,
   `bob capture --dry-run -T <answer>` writes exactly `window` (or refuses with `code`
   for `refuse`), and `manual` dry-runs to the same window. This is what lets clients
   select without computing.
4. **Bench** per `decisions:capture-keystrokes-have-latency-budgets`. Name the lane
   (`capture --dry-run`, last-edit-to-settled-preview ≤ 150 ms Mac p95) and run
   `scripts/dev/bench_capture` before and after on a `!note:id` draft. A >20% regression
   blocks landing. Record the numbers where `docs/develop/capture-performance.md` keeps
   them.
5. Document the final shape in `docs/reference/json-outputs.md` and `docs/capture.md`.
   That doc is the contract the client phases read.

### 7.4 `took-card` — bob-ledger-tools Took card (medium; bob-plugins)

1. Add a cross-plugin API in `plugins/bob-ledger-tools` (following the Gap Note card API
   pattern in `249z-plugin-gap-note-card-api.js`) that opens the card from a provisional
   model (Today cache plus `239-plugin-day-ribbon-model.js`), accepts the `past_record`
   offer when it arrives, and resolves to `{answer}` or `{cancel: true}`.
2. Implement §5.6 exactly: reuse the day-ribbon renderer, add the ghost block, keycaps,
   slot cycling, duration highlight, the dirty-window guard (per `digit_commit`), Enter
   (per `enter_default`, from the offer's `default`), `0`, the `=` raw edit (the API
   returns the raw token, and the caller shows bob's teaching error inline through a
   card method), cancel keys through Esc's dispatch
   (`decisions:q-and-ctrl-bracket-mirror-esc`), fixed height, reduced motion, and
   radio-group accessibility.
3. Add plugin tests for the key handling, the dirty-window guard, offer-arrival merging,
   and a digit pressed before the offer arrives. Add a plugin reference docs entry.

### 7.5 `took-close` — task-status-cycler integration (large; bob-plugins)

1. **Predicate twin.** Add a JS eligibility predicate over the Today cache. Mirror
   `tests/fixtures/took/eligibility.json` byte-for-byte to
   `plugins/task-status-cycler/scripts/fixtures/took/` with a README that pins the
   bob-cli commit. Add a test script, like
   `scripts/test-task-status-cycler-event-task-close.cjs`, that runs every
   non-`rust_only` vector.
2. **Capability.** Cache `past_record.supported` per bob executable, learned from the
   dry run. While it is unknown, the first eligible close awaits the dry run (about 1.3
   s cold) before choosing the card or today's close.
3. **Ordering and integration** per §6.1, in `160-plugin-completion.js` and
   `130-plugin-references.js`. `retireClosedTaskReferencesNow` skips the handed identity
   in today's daily note. Spawn bob following the existing bob-call conventions
   (`162-plugin-completion-restore.js`: `BOB_DIR`, `NO_COLOR`, timeout,
   `bob-not-found`). Answer `0` also goes through `-T 0`, so bob owns the disposition.
4. **Guards.** A cancel counts as handled. Release the walk lock on cancel, swallow the
   opening keypress until key-up, and ignore repeats while busy. Implement every row of
   the §6.1 failure table, including the strike-in-place plus `manual` copy-chip
   fallback.
5. **Take-back** (§6.3). **Walk**: advance on a committed write
   (`decisions:answering-advances-the-walk`), park on a Ctrl+J pin
   (`decisions:successor-jump-parks-the-walk`), and stay put on Esc. **Gap Note**: chain
   the existing card if and only if `gap_note.offer` is present.
6. **Tests.** Cover ordering (Mail `y` gate, then card, then pipeline, then settle),
   cancel, `0`, every failure row, take-back with and without an intervening edit,
   double press, the old-bob fallback, and walk advance/park. Update the plugin docs
   (task-status-cycler reference, hotkeys) and run `bob plugins sync`.

### 7.6 `took-mac` — Bob Mac Capture Took step (large; bob-mac-capture)

1. Implement §6.2: decode `past_record` (`decodeIfPresent`), add the preview ledger row,
   insert the in-panel Took step (§5.6 keys, with Esc as a one-layer back-out) in
   `CapturePanelModel.swift` before Pull-In and inbox routing, and make the single `-T`
   submit through `BobProcessClient.swift` with `--expect-past-windows`.
2. Add a capability gate and invalidation tests modeled on the existing
   `--expect-past-windows` and `pull_in.reqs.supported` tests. Generate fixtures with
   the `Scripts/generate-pomodoro-past-fixtures.sh` pattern. Add a compatibility row to
   `docs/protocol.md`.
3. Bench the preview lane before and after (`Scripts/capture-perf-report`). Mac
   acceptance is Mac-measured. If no Mac session is available, record a
   `PROPOSED FOLLOW-UP:` note on the phase bead.
4. GitHub Actions is the only gate for macOS targets. After every push, watch the
   exact-SHA macOS run to green with `/sase_monitor`, or gate first with
   `scripts/dev/macos-ci-check`.

## 8. Defaults settled without a reviewer decision

The report raised ten open questions, and a plan may carry at most five decisions. The
four above are the ones where the researchers disagreed. The rest take the report's
recommended defaults:

- **Gap Note offer after the record**: keep `x=` parity. It self-limits to noteworthy
  bracketed gaps, at least `gaps.note_prompt` (15m by default).
- **Every `x=` complete writing `[closed_at::]`**: not in this epic. The Took path gets
  its minute from `!`/Tasks; changing general `x=` semantics is separate.
- **Flag spelling**: `-T, --took`.
- **Multi-item drafts and batch closes**: refuse `took_ambiguous` and exempt bulk closes
  in v1.
- **Ship order**: bob-cli first. `took-card`/`took-close` and `took-mac` depend only on
  bob-cli phases and may run in parallel. Obsidian Ctrl+Enter is the headline surface.
- **Take-back in v1**: yes, under either `digit_commit` answer.
- **Trial**: after landing, Bryan judges about 20 eligible closes. If most end in
  `0`/Esc, flip `enter_default`. Any duplicate row, accidental parent close, or
  overwritten note blocks release regardless.

## 9. Memory

> [!decision] memory_took_decisions = no No decision records are written. The deviation
> from `decisions:named-clock-pins-record-their-placeholder` is documented in
> `docs/capture.md` and this plan only. Phase workers record a `PROPOSED FOLLOW-UP:`
> note instead of writing decision strands.

When the decision is yes, the last landing phase writes two strands in the `decisions`
web through `/sase_memory_write`. The first is "Closing a planned task asks how long it
took": eligibility, ask first and write last, Esc cancels, `0` means no session, the
digit-commit rule, and take-back. The second is "A Took record carries only the closed
task's links": identity scope with no placeholder reuse, backed by the 62%-siblings and
prose-drag evidence, with a back-link to
`decisions:named-clock-pins-record-their-placeholder` stating that closes are scoped by
identity.

## 10. Follow-ups (outside this epic)

- Fix reconcile's last-completed fallback for every other close surface (raw checkbox
  clicks, agent closes, mobile), for example strike in place or consume when the
  destination's type differs.
- One-card batch closes sharing one session.
- The while-running variant (earlier slots only), if `running_session = no_card`.
- An optional typed-ahead `x=` spelling for the Took answer.
- Writing `[closed_at::]` from every `x=` complete, as its own decision.
