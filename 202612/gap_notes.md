---
tier: epic
title: Gap Notes — say what filled each gap
goal: "Every gap in a day's Gap Time can carry a short Gap Note pinned to a clock minute
  in the daily note's `## Gaps` section. Bob asks for one, with USED BEFORE completion,
  right after a start, tail record, or late close settles a gap of 15 minutes or more.
  Every surface that draws individual gaps marks noted ones with a quiet hollow ring,
  and `bob gaps`, the ribbons, and the Stats Dash read and write notes for any day. No
  measure changes: span, tracked time, Gap Time, coverage, and Worked are identical with
  or without notes.

  "
decisions:
  obsidian_start_prompt:
    ask: After an Obsidian start snippet settles a gap, how should Bob ask for its note?
    choices:
      card: The note card opens right after the snippet expands; Esc returns the caret
      notice: A quiet notice offers the card; Alt+G opens it, and typing continues
    default: card
    why: Bryan's own ^gap-notes task asks for the prompt when starting a Pomodoro
    answer: card
  gap_insight:
    ask:
      Add "Where the gaps went" phrase totals to bob gaps -r, bob stats, and the Stats
      Dash?
    default: true
    why: Totals by phrase are what turn the notes into a diagnosis of Gap Time
    answer: true
  glossary_gap_note:
    ask: Add the new glossary strand glossary:gap-note (the "Gap Note" term)?
    memory:
      - glossary:gap-note
    default: true
    requested:
      As a part of this change we should add an excellent new glossary term for "gap
      note".
    answer: true
  glossary_gap_time:
    ask:
      Correct glossary:gap-time so it no longer implies the vault holds no rows about
      gaps?
    memory:
      - glossary:gap-time
    default: true
    corrects:
      These are computed from the ledger at read time and never written as gap rows or
      counters.
    answer: true
  decision_record:
    ask: Record the design as decisions:gap-notes-are-pin-keyed-annotations?
    memory:
      - decisions:gap-notes-are-pin-keyed-annotations
    default: false
    answer: true
phases:
  - id: grammar
    title: Gaps section grammar, writer, vectors, and config
    depends_on: []
    size: medium
    description:
      "grammar: add `src/native/gap_notes/` with the `## Gaps` parser and row writer,
      shared vectors, the `gaps.note_prompt` config key, and the vault-format contract."
  - id: join
    title: Read-time join and day_span notes
    depends_on:
      - grammar
    size: medium
    description:
      "join: join note pins to the day_span engine's gaps at read time, publish notes
      additively in every day_span producer, and draw the terminal ring."
  - id: recall
    title: Log Recall gap kind
    depends_on:
      - grammar
    size: small
    description:
      "recall: add the `gap` Log Recall kind sourced from `## Gaps` rows, with vectors
      and docs."
  - id: cli
    title: bob gaps list and note
    depends_on:
      - join
    size: medium
    description:
      "cli: add the `bob gaps` group with `list` and `note`, the refusals, TEXT
      completion, and, if accepted, the Where-the-gaps-went totals."
  - id: offers
    title: Offer engine and bob gaps offer
    depends_on:
      - cli
    size: small
    description:
      "offers: add the pure offer engine (settled back-gap and late-close tail rules)
      and the `bob gaps offer` client protocol command."
  - id: capture
    title: Capture offers, -g, hint, and covered warnings
    depends_on:
      - offers
    size: medium
    description:
      "capture: attach `gap_note` offers to successful captures, add `-g/--gap-note`,
      the terminal hint, `gap_note_covered` warnings, and the picker suffix."
  - id: obsidian_card
    title: Obsidian gap note card and writer twin
    depends_on:
      - offers
      - recall
    size: medium
    description:
      "obsidian_card: add the gap Log Recall kind, the `## Gaps` JS writer twin with
      vector copies, `GapNoteModal`, and `api.gapNotes` in bob-plugins."
  - id: obsidian_prompts
    title: Obsidian post-gesture prompts
    depends_on:
      - obsidian_card
    size: small
    description:
      "obsidian_prompts: ask after Ctrl+Enter closes and start snippets via `bob gaps
      offer`, with dismissal memory and older-bob detection."
  - id: obsidian_marks
    title: Obsidian ribbon rings, tooltips, and Stats Dash notes
    depends_on:
      - obsidian_prompts
    size: medium
    description:
      "obsidian_marks: draw rings and noted tooltips on Day Strip and week ribbons, add
      note actions, and show notes in the Stats Dash gap family."
  - id: obsidian_section
    title: Obsidian Gaps section paint and ghost rows
    depends_on:
      - obsidian_marks
    size: medium
    description:
      "obsidian_section: paint `## Gaps` rows with rings, extent pills, a heading
      summary, muted covered rows, and clickable ghost rows."
  - id: mac_ribbon
    title: Mac idle ribbon rings
    depends_on:
      - join
    size: small
    description:
      "mac_ribbon: decode gap segment notes in Bob Mac Capture and draw the hollow ring
      and noted count on the idle day ribbon."
  - id: mac_card
    title: Mac post-write gap note card
    depends_on:
      - capture
      - recall
      - mac_ribbon
    size: medium
    description:
      "mac_card: keep the capture panel open after a write that carries an offer and
      show the card with USED BEFORE recall and fill-instead."
  - id: seal
    title: Glossary, decision record, and docs seal
    depends_on:
      - capture
      - recall
      - obsidian_section
      - mac_card
    size: small
    description:
      "seal: write the accepted memory changes and run the cross-repo docs checks
      against the shipped behavior."
proposed_by: bbugyi200.athena.1j6
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-02 13:32:15
status: wip
---

- **PROMPT:**
  [prompts/202612/gap_notes.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/gap_notes.md)

# Plan: Gap Notes

## Why, and what changes from the request

Gap Time tells Bryan how much of a day went unrecorded (6–9 hours on a typical day), but
never why. A Gap Note is one reusable line, such as "lunch + school pickup" or "Slack
rabbit hole", attached to one gap. Completion steers toward a small vocabulary, so a
week's notes add up into "where the gaps went".

This design adopts the consolidated research `research:202612/gap_notes/gap_notes.md`,
with whose requirements Bryan agreed. Four adjustments to the original request carry
over from it:

| Request                          | Design                                                                                                                                                                                        | Why                                                                                                                                                                                                                                                                                                |
| -------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Prompt when _closing_ adds a gap | Offer after any gesture that **settles** a back-gap (a start, or an unplaced `x=` tail record) or **leaves** an elapsed tail (a late close)                                                   | A running session counts as tracked through now, so the gap behind it settles at the **start**. A close only creates the open tail. Close-only prompting would miss the multi-hour gaps between an on-time close and the next start. Bryan's own `^gap-notes` vault task says "whenever starting". |
| Every new gap                    | Only gaps of at least `gaps.note_prompt` minutes (default 15, `off` disables)                                                                                                                 | Keeps about 95 % of gap minutes at about two-thirds of the prompts (roughly 7–8 a day instead of 11).                                                                                                                                                                                              |
| (timing unspecified)             | The card appears **after the write lands**; Esc or a blank Enter skips and writes nothing; each gap is asked about once per client                                                            | An optional note must never hold up the start or close.                                                                                                                                                                                                                                            |
| `## Gaps` H2 at the bottom       | Accepted. The section is **sparse** (authored notes only, created with the first one) and **pinned** (`- **HHMM** text`). It never holds ranges, durations, or a generated list of every gap. | A stored range would be persisted geometry, and every ledger edit would leave it stale.                                                                                                                                                                                                            |

Notes can also be added later from any surface, for any day. Background syncs bracket
about 14 % of gaps, skips are normal, and history predates the feature.

Governing decisions (cite them in commits and docs where relevant):
`decisions:gap-time-is-read-from-the-ledger` (notes never become geometry; clients never
recompute interval math), `decisions:gap-fill-tokens-pin-the-clock` and
`decisions:named-clock-pins-record-their-placeholder` (the clock pin is the stable gap
identity; fills keep their meaning), `decisions:mac-capture-is-a-thin-client` (bob
decides offers and writes notes; the Mac only renders),
`decisions:idle-capture-shows-day-ribbon` (the Mac ribbon stays read-only: the ring is
decoration, not a click target), `decisions:q-and-ctrl-bracket-mirror-esc` (card key
handling), `decisions:cabinets-absorb-catalogs-at-render-time` (`## Gaps` is authored
content, never a cabinet or a bob-owned catalog), `decisions:rotten-keeps-are-logged`
(whose blank-reason stamp is deliberately **not** copied: a skip writes nothing), and
`decisions:bob-cli-releases-ride-a-daily-train` (every JSON change here is additive: no
`!`, no `Cargo.toml` or `CHANGELOG.md` edits).

## The design

### The concept

A **Gap Note** describes time. It never records time. Recording time is a **fill**
(`x=~HHMM`, usually an off-clock session), and that does shrink Gap Time. Every surface
that offers a note also offers the fill beside it, so "note it" and "record it instead"
are always one gesture apart. This matters for Bryan's `<=4 hours of gap time!`
intention: if typing "lunch" were easier than recording an off-clock lunch, Gap Time
would stay high while feeling logged.

### Vault format: a sparse, pinned `## Gaps`

```markdown
## Gaps

- **0845** coffee with Sam
- **1115** lunch + school pickup
  - Abby's car was in the shop
- **1555** nap
```

- **Section.** The section starts at a real `## Gaps` H2 and ends at the next `## `
  heading or at end of file. The scan is fence-aware and frontmatter-aware, and uses the
  same heading rule as `## Snoozed` (`src/native/snooze/parse.rs`): trailing text after
  the name still opens the section. Factor a shared daily-H2 bounds helper out of
  `snooze/parse.rs` rather than copying it, but only if the Snoozed behavior and vectors
  stay byte-identical.
- **Placement.** Writers create the section at end of file with the first nonblank note,
  separated from the content above by one blank line. Because `## Snoozed` inserts right
  after `## Pomodoros`, Gaps stays last either way. When a managed clear leaves the
  section with no nonblank lines, the heading goes too. A hand-left empty heading is
  tolerated. The daily template does not change: the section stays lazy.
- **Duplicate sections.** A vault-sync merge can produce two `## Gaps` headings. Readers
  read the rows of **every** real `## Gaps` section and report `duplicate_section`.
  Writers write only to the first. This intentionally differs from Snoozed: notes are
  authored prose and must never be silently ignored.
- **Rows.** A row is `- **HHMM** TEXT` at column 0. Readers also accept `HH:MM` and
  `H:MM` inside the bold; writers normalize to `HHMM`. TEXT is one nonblank line of
  inline Markdown. Writers refuse blank text, newlines, and text over 200 characters
  (the Log Recall cap). Indented child bullets are authored detail: they travel with the
  row and are ignored by geometry and recall. Writers keep rows sorted by pin, ties in
  file order.
- **Never stored:** a range, a duration, a rank, a stamp, or a 🤷 placeholder. The
  note's date and its pin are the when.
- **Diagnostics,** reported and never "repaired": `malformed` (row-like text that fails
  the grammar), `indented` (row-like text below column 0), `duplicate_pin` (several rows
  on one pin: the first in file order owns the slice, later ones get 0 minutes, and
  writers replace the first), `too_long`, and `duplicate_section`.
- Add `Gaps` to `is_structural_h2_key` (`src/native/capture_drawers.rs`), so no project
  can grow a "Gaps" drawer.

### The read-time join (bob only)

Notes are joined to the day's gaps against the same `DaySpan` the serializer reports, on
the same snapshot. `compute()` stays note-blind: the join is a separate pure pass,
`gap_notes::join(&DaySpan, &[GapNoteRow], threshold)`. For each pin P:

1. If a session interval covers P (today, a running session covers through now), the
   note is **covered**. It is kept, reported with the covering session's name, range,
   and line, shown muted, and **never moved or rewritten**.
2. If P falls in a settled gap `[start, end)`, the note is **attached**.
3. Today only: if P falls in the live open gap `[since, now)`, the note is attached
   there. When a later session brackets that gap, the same pin lands inside the settled
   gap, with no migration and no second prompt.
4. Otherwise the note is **outside**, with a reason: `before_span`, `after_span` ("after
   the day's last session"), `future` (today, P ≥ now), or `no_span`.

Within a gap, attached notes partition it. Sorted by pin, each note owns the stretch
from its pin to the next pin, and the first note also takes the gap's head, so the
slices cover the whole gap. Half-open intervals make the edges exact: a pin at a
session's end is inside the following gap, and a pin at a session's start is covered.
Nothing joins across days.

Consequences, each of which needs a test: a fill that splits a gap leaves the note on
its pin's piece; a deleted session merges two noted gaps, and both pins partition the
result; a later edit that covers a pin makes the note covered (still shown, never
moved); and an open tail that is never bracketed is `outside` / `after_span`, which is
correct because it was never Gap Time.

**Invariant:** every numeric output of every command, and every geometry vector, is
byte-identical with and without a `## Gaps` section. A day without a `## Gaps` section
also produces **byte-identical JSON** to today's, because every new key is omitted when
empty. Existing goldens must not change.

### The offer rule (bob decides, clients render)

After a gesture's write lands, bob builds **at most one** offer from the rows that
gesture touched, against the post-write ledger at the exact current minute. Offers exist
for today only.

| Gesture                                                                                        | Candidate                                                                                                                                              |
| ---------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Start**: `=`, `=name`, link starts (`@route:id=`), Obsidian start snippets                   | The uncovered stretch that ends at the started row's start: the gap it just settled. Never the head stretch before the day's first session.            |
| **Unplaced tail record**: an `x=` stack with no `~` placement (`x=`, `x=3`, `x=build2 x=fix3`) | The stretch ending at the stack's earliest start                                                                                                       |
| **Close**: `x`, `Nx`, Obsidian Ctrl+Enter                                                      | When the closed row's end is before now: the open tail starting at that end. A close that is on time or early offers nothing; the next start will ask. |
| **Never**                                                                                      | Placed records and fills (`~`, `~n`, `~HHMM`, `~~`, `…+`), `+N`/`-N` resizes, hand edits, `bob gcal sync`, reconcile, `bob snooze wake`                |

A candidate survives only if it is at least `gaps.note_prompt` minutes long and has no
attached note. Of the survivors, the one with the latest end wins. The offer's **key**
is `YYYY-MM-DD@HHMM` of the stretch's start. That key is the same whether the gap is
still open or already settled, so a reset start, or a start after a prompted late close,
never asks twice. Clients remember dismissals in memory, per day, as
`{key: minutes_at_dismissal}`. They re-offer only if the same key comes back at least
one threshold longer, which happens when an open tail later settles into a much longer
gap. Two clients may each ask once about the same skipped gap; that is accepted and
documented. Plain `bob capture` never prompts. It prints one dim hint line instead.

The offer carries, all precomputed by bob:

```json
{
  "key": "2026-12-01@1115",
  "date": "2026-12-01",
  "pin": "1115",
  "start": "11:15",
  "end": "13:15",
  "open": false,
  "minutes": 120,
  "fill": "x=~1115",
  "before": {
    "name": "MEET",
    "start": "10:45",
    "end": "11:15",
    "clock": "worked",
    "hue": "…"
  },
  "after": {
    "name": "BUILD",
    "start": "13:15",
    "end": "13:15",
    "clock": "worked",
    "hue": "…",
    "running": true
  },
  "display": {
    "kicker": "GAP · 11:15–13:15 · 2h 00m",
    "prompt": "What filled it?",
    "hint": "◦ gap 11:15–13:15 · 2h 00m · note it: bob gaps note -- <what filled it>"
  }
}
```

For an open tail, `open` is `true`, `after` is `null`, and the kicker reads
`OPEN GAP · since 10:25 · 25m`.

### Contracts

**`day_span` (schema 1, additive only).** Each gap segment gains
`notes: [{at, text, line, start, end, minutes}]`, where `start`, `end`, and `minutes`
describe the note's slice. An open-gap `live` gains the same `notes` field. A top-level
`gap_notes` object appears **only when the note has a `## Gaps` section**:

```
{noted, noteworthy, noted_minutes, threshold_minutes,
 covered: [{at, text, line, session: {name, start, end, line}}],
 outside: [{at, text, line, reason}],
 warnings: [{code, line, message}],
 display: {summary: "◦ 4 of 8 noted · 4h 55m of 7h 05m"}}
```

`noteworthy` counts settled gaps of at least the threshold, plus any smaller gap that
has a note. With `off`, the threshold falls back to the five-minute numbering rule.
`display.summary`, the spoken sentence, appends `; 4 gaps noted` only when at least one
gap has a note.

**`bob capture` JSON (additive).** A successful real capture that touched today's ledger
gains a top-level `gap_note`:

```
{threshold_minutes, offer: {…} | null, written: {at, text, line} | null}
```

Dry runs never offer. Older clients ignore the field, and older bobs simply never send
it.

**CLI.** A new top-level group, `bob gaps`, goes in the **Daily workflow** help section.
Its membership rule: a day's Gap Time gaps and the Gap Notes that annotate them.
Implementers must read `sase/memory/cli_rules.md` and `sase/memory/docs.md` first.
`-D/--day` follows the existing convention.

```
bob gaps [list] [-b DIR] [-D DAY] [-f human|json] [-r RANGE] [-u]
bob gaps note   [-a HHMM] [-b DIR] [-c] [-D DAY] [-d] [-f human|json] [-- TEXT…]
bob gaps offer  -l LINE [-b DIR] [-f human|json]      # client protocol, labelled so in help
bob capture …   [-g, --gap-note TEXT]
```

A bare `bob gaps` runs the read-only `list`, which is allowed because `list` takes only
flags. `-r RANGE` exists only if `gap_insight` is accepted.

**Config.** A new `gaps:` namespace takes `note_prompt: 15` (whole minutes 1–240, or
`off`). Follow `src/native/config/snooze.rs`. The value is the floor for offers, ghost
rows, `-u`, and `noteworthy`.

### Completion: the Log Recall `gap` kind

`gap` is a new kind with **its own corpus**: the first-line text of `## Gaps` rows in
canonical daily notes. Children are excluded. `last_used` is the day plus the pin, at
minute precision. The usual normalization, deduplication, and 200-character rules apply.
The label is `Gap Notes` and the glyph is `◦`, the same ring the ribbons use, which
keeps one visual language.

Gap and Work phrases are never mixed: "wired the lexer" must never suggest into a gap,
and "lunch" never into a Work Log. Every surface honors the band contract: Ctrl+N/P fill
the field, Esc restores the draft, Enter writes what is visible, and the band never
claims Tab, Enter, or IME composition. Time-of-day affinity ranking is deferred (see Out
of scope).

### Visual language: a quiet ring

The day is a thread, sessions are beads, and gaps are bare thread. **A noted gap wears a
small hollow ring (`◦`) threaded on its line**, one ring per note, centred on that
note's slice. The ring is hollow, so it can never read as a tiny session bead. It uses
no colour signal, no red, and no warning glyph (`◆` stays reserved for doubtful data).
Note text appears only where there is room, and the textual equivalent always exists for
assistive tech.

| Surface                                                   | Treatment                                                                                                                                                                                                                                                                                                            |
| --------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Terminal ribbon (`capture-pomodoros --tasks`, `bob gaps`) | `◦` at the slice-midpoint cell, normal intensity, so it stays distinct from dim `·` and `┄` even when piped                                                                                                                                                                                                          |
| Obsidian Day Strip ribbon                                 | ~5 px ring: 1.25 px `--text-muted` border on `--background-primary`, brightening on hover. Noted tooltip `Gap 11:15–13:15 · 2h 00m · ◦ lunch + school pickup`. Forced colours use `CanvasText` on `Canvas`. Hidden when the slice is narrower than the ring plus 2 px; the tooltip and summary still carry the note. |
| Obsidian GAPS fact                                        | A quiet `◦ 4 noted` caption beside the typical line, when at least one gap is noted                                                                                                                                                                                                                                  |
| Week When weave                                           | ~3.5 px ring, inherited from the shared renderer. The row label adds `◦ 4 of 8`.                                                                                                                                                                                                                                     |
| Stats Dash gap family                                     | Note text after each range in the ranked and top-gap rows. `Add note` / `Edit note` chips beside `Copy fill` for any day.                                                                                                                                                                                            |
| `## Gaps` section (Live Preview and Reading)              | A ring replaces the bullet dot. A right-aligned extent pill (`11:15–13:15 · 2h 00m`). Heading chip `◦ 4 noted · 4h 55m of 7h 05m`. Covered and outside rows muted with their label. Ghost rows `＋ 14:15–14:50 · 35m` for unnoted gaps at or above the threshold.                                                    |
| Mac idle ribbon                                           | 4.5 pt ring when the gap is at least 6 pt wide. Compact text appends `· ◦ N noted`. VoiceOver reads bob's `display.summary`.                                                                                                                                                                                         |
| `x=~` picker rows (`capture-complete`)                    | A `· ◦ <note>` suffix on the gap row. The executable token never changes.                                                                                                                                                                                                                                            |
| Period briefs and `top_gaps`                              | `notes` on each top gap, so agent-drafted summaries can explain the day                                                                                                                                                                                                                                              |
| Aggregates (menu bar, `[GAPS …]`, quarter and year bars)  | No per-gap mark                                                                                                                                                                                                                                                                                                      |

**The note card**, with the same anatomy on the Mac and in Obsidian, in the ribbon's own
language:

```
╭──────────────────────────────────────────────────────────────╮
│ GAP · 11:15–13:15 · 2h 00m                                   │
│ MEET ▆▆━━━━━━━━━━━ ◦ ━━━━━━━━━━━▆▆ BUILD · now                │
│ ┌──────────────────────────────────────────────────────────┐ │
│ │ What filled it?                                          │ │
│ └──────────────────────────────────────────────────────────┘ │
│ ◦ USED BEFORE  ⌃N ⌃P                                         │
│    lunch + school pickup              14× · yesterday        │
│    Slack rabbit hole                   6× · 2d               │
│ ↵ note it · esc skip              or record it  x=~1115 ⧉    │
╰──────────────────────────────────────────────────────────────╯
```

The kicker and prompt come verbatim from bob's `offer.display`. The mini-ribbon draws
`offer.before` and `offer.after`, and the client computes nothing. After a save, the
receipt line reads `◦ Noted 11:15–13:15 · lunch + school pickup`. The interval shown is
frozen when the card opens. At save time bob re-resolves the pin, and if a session now
covers it, the refusal shows inline and the draft is kept.

### Reliability and the test checklist

Every phase owns the tests for its slice. Across the epic, these must exist:

- Join cases: exact pin, pin inside a gap, covered, each outside reason, and
  partitioning.
- Geometry and JSON byte-equality with and without notes; existing goldens unchanged.
- Threshold edge: a 14-minute gap stays silent; a 15-minute gap gets an offer.
- An on-time close is silent; a late close offers its tail.
- A start offers the settled back-gap once; a reset start does not ask again.
- Placed records and fills never offer.
- A skip writes nothing and creates no heading.
- `x=~HHMM` never creates a note and warns `gap_note_covered` when it covers one.
- Recall vectors for the new kind.
- Older-client and older-bob tolerance in both directions.
- Byte-equality of the JS writer twin against the shared vectors.
- Forced-colour and narrow-width ribbon fixtures.

Writes are atomic under the existing file coordination, and refuse when the note changed
between read and write. Every refusal writes nothing.

## Phases

### grammar

Create `src/native/gap_notes/` (`mod.rs`, `parse.rs`, `write.rs`, `vectors.rs`) with the
section grammar and the row writer from "Vault format". The writer API covers three
operations. `upsert(pin, text)` replaces the text when the pin already exists, keeping
the children, and otherwise inserts sorted. `clear(pin)` removes the row and its
children, and removes the heading when the section empties. `create` happens implicitly
on the first upsert.

Shared parity vectors go in `tests/fixtures/gap_notes/vectors.json`, in groups `rows`
(parse and diagnostics) and `write` (pre-image, operation, post-image, error). They
follow the `tests/fixtures/snooze/vectors.json` layout, because the bob-plugins twin
runs them verbatim. Add `Gaps` to `is_structural_h2_key`, and add the `gaps:` config
namespace (`note_prompt`, defaulting to 15, with `off` accepted and invalid values
reported like other config errors). Start `docs/gap-notes.md` as the contract page,
shaped like `docs/snooze.md`: concept, row grammar, writer rules, diagnostics, and
config. Then update `docs/reference/vault-format.md` and
`docs/reference/configuration.md`. Nothing reads notes yet.

### join

Add `gap_notes/join.rs` (the pure join from "The read-time join") and the
`day_span::schema` serializer support for `segments[].notes`, `live.notes`, the
`gap_notes` object, and the `display.summary` suffix. Do this with an optional join
argument or a wrapper, keeping `to_json_value` without notes byte-identical.

Wire the notes into every `day_span` producer, reading the `## Gaps` rows from the same
note contents each producer already reads:

- Stats: add `gap_notes` to `DailyNoteInputs` in `src/native/stats/index.rs` and bump
  `STATS_CACHE_SCHEMA`, because a note-only edit must invalidate the cache.
  `gap_time.top_gaps[]` gains `notes`.
- The capture agenda (`src/native/capture_pomodoros.rs` and
  `capture_pomodoros_agenda.rs`).
- `bob periods show` `charts.when` rows, and the period and day briefs
  (`src/native/periods/brief.rs`: `top_gaps` gain notes, and day briefs gain a
  noted-gaps line).

Teach the terminal ribbon (`RibbonCell` in `src/native/capture_pomodoros.rs`) to place
`◦` at each attached note's slice midpoint. Add join vectors to the shared fixture (a
`join` group: rows plus notes plus now, giving attachments, slices, and covered or
outside notes), plus golden byte-equality tests for days without a section. Update
`docs/gap-time.md`:

- Reword the "Nothing is ever written" paragraph so it says Gap Notes annotate gaps
  without storing geometry.
- Add rows to the visual table and copy deck.
- Document the new `day_span` fields.

Then update `docs/reference/json-outputs.md` and `docs/stats.md`.

### recall

Add `LogKind::Gap` (`gap`, label `Gap Notes`, glyph `◦`) to `src/native/log_history/`.
Its scan source is `## Gaps` rows in canonical daily notes, reusing the grammar parser.
`last_used` comes from the day and pin. Bump the scanner cache version, and include
`gap` in the `-l` value parser and in the default "all kinds" set.

Extend `tests/fixtures/log_recall/vectors.json` with gap-kind scanning cases. Ranking
stays kind-agnostic. Update `docs/log-recall.md`: catalog sources, the kind table, the
`bob logs list` options, and the Surfaces table rows the later phases add. Also update
`docs/reference/json-outputs.md`.

### cli

Register the `bob gaps` group in `src/runner.rs` (Daily workflow) and `src/native.rs`,
with `after_help` examples in the style of `SNOOZE_AFTER_HELP`. Then implement the
subcommands below.

**`list`** shows the colored terminal ribbon with rings, then one row per gap. Example
(`·` marks the unnoted gap):

```
Gaps · Tue Dec 1 · 7h 05m in 13 gaps · ◦ 4 of 8 noted (4h 55m)
07:55 ██▒·◦···█████·····◦·······█▒▒·◦·██·····███ 19:30
  ◦ 08:45–09:30      45m  coffee with Sam
  ◦ 11:15–13:15   2h 00m  lunch + school pickup
  · 14:15–14:50      35m  bob gaps note -a 1415 -- …
  ┄ 17:10–now        35m  open
```

- Ranges and minutes are dim and tabular; the note text is normal weight.
- Only the first unnoted row carries the teaching hint.
- Covered and outside notes follow under a dim `Not on a gap` subheading, with their
  reasons.
- `-u/--unnoted` keeps only unnoted gaps at or above the threshold.
- `-f json` emits `schema_version: 1` with the `day_span` block, a `gaps[]` list (each
  gap with its notes and a `noteworthy` flag), and the covered, outside, and warning
  lists.

**`note`** writes or replaces one note.

- `-a HHMM` sets an explicit pin. Without `-a`, the target is the day's latest gap that
  has no note, the open tail included; the command prints which gap it chose.
- `-c/--clear` removes the note whose slice holds the pin, or the exact-pin row even if
  that note is covered or outside. With `-c`, `-a` is required.
- `-d/--dry-run` previews.
- `-D` writes any day, so past days work too.
- Refusals, each with a teaching message and the nearest stretches where relevant:
  `gap_note_pin_covered`, `gap_note_outside_span`, `gap_note_future`, `gap_note_empty`,
  `gap_note_multiline`, `gap_note_too_long`, `gap_note_no_gap`, and `no_daily_note`.
- Human success prints the receipt line. JSON reports
  `{schema_version: 1, ok, date, note: {at, text, line, start, end, minutes, open}, replaced, cleared, dry_run}`.

**TEXT completion.** Add a dynamic completion provider in `src/native/completion/`
(follow `providers.rs`), so that `bob gaps note -- l<TAB>` completes from the `gap`
catalog in frecency order. If the completion engine cannot serve trailing free-text
values, record that as a `PROPOSED FOLLOW-UP:` note on the phase bead, not a hack.

> [!decision] gap_insight Add the "Where the gaps went" totals. `-r/--range RANGE`
> (reuse `bob stats` range parsing) aggregates noted minutes by normalized phrase (the
> Log Recall key) across the range: phrase, count, and minutes, with `unnoted` last.
> Stats JSON gains `gap_time.by_note` (the top 10 phrases over complete displayed days)
> from the same aggregation function. Without this decision, omit `-r` and `by_note`.

Docs: the CLI section of `docs/gap-notes.md`, then `just docs-gen` for the CLI
reference. Generated help must stay alphabetical, with every long option given a short
alias.

### offers

Add `gap_notes/offer.rs`: a pure `offer(rows, notes, now, threshold, touched)`, where
`touched` is a list of `(line, Started | TailRecorded | Closed)`, returning
`Option<GapNoteOffer>`. It implements "The offer rule" on the post-write
`uncovered_stretches` map (`src/native/day_span/stretch.rs`, using `StretchRole` to
exclude the head stretch), filtered through the join. It also builds the `before` and
`after` neighbour beads, the `fill` (only when the pin resolves to exactly the stretch,
as `fill_stretches` already guarantees), and the `display` strings.

Add an `offer` group to the shared vectors. Then add **`bob gaps offer -l LINE`**, the
client protocol for clients that edit the ledger themselves (Obsidian). It reads today's
note from disk and infers the gesture from the row at LINE:

- an open row that has started counts as `Started`;
- a closed row whose end is before now and is the latest end counts as `Closed`, which
  offers the tail;
- anything else gets `offer: null`.

It returns `{schema_version: 1, ok, threshold_minutes, offer}`. Document the offer rule,
the key, the dismissal contract, and the JSON in `docs/gap-notes.md`.

### capture

In `src/native/capture/`, classify each item's ledger effect as a touched row, using the
start, close, and past summaries the batch already builds. After `commit_capture_batch`
succeeds, compute the offer from the committed day contents and set the top-level
`gap_note` on `CaptureResult`, serialized in `output.rs`. Real captures only; never on
dry runs.

- **`-g/--gap-note TEXT`** computes the offer from the staged day postimage before
  commit. It stages the note upsert into the same all-or-nothing batch (CAS and rollback
  included), reports `written`, and refuses `gap_note_unasked` when the batch has no
  offer. Register the flag in `capture_flag_guard`.
- **Human output** prints `offer.display.hint` as one dim line after the success lines.
- **`gap_note_covered`.** After any capture write to today's ledger, compare the join
  before and after. Every note that goes from attached to covered gets a structured
  warning: `fill 11:15–13:15 covers gap note "lunch" (kept, now covered)`.
- **Picker suffix.** `capture-complete` whole-gap rows
  (`src/native/capture_complete/pomodoros.rs`) append `· ◦ <first note>` when the
  stretch has one. The `replacement` stays unchanged.

Update `docs/capture.md` (the Filling gaps section plus the new flag), the capture
section of `docs/gap-notes.md`, and `docs/reference/json-outputs.md`. Run the capture
conformance suites. Any change to existing goldens is a bug unless the golden captures a
new offer.

### obsidian_card

Open `bob-plugins` with `/sase_repo` and read its `AGENTS.md`. Then:

- **Recall kind.** Add `gap` to nav's `LOG_RECALL_KIND_META`
  (`plugins/bob-navigation-hotkeys/src/184-log-recall-band.js`) and to BLT's
  `LOG_HISTORY_KINDS` (`plugins/bob-ledger-tools/src/279-plugin-log-history.js`). An
  unknown kind currently falls back to `work`, so check every place a kind is switched
  on.
- **JS twin.** Add a parser and writer twin for the `## Gaps` grammar, following the
  Snoozed precedent (`061`–`064-snooze-*-twin.js`, `738-snooze-mutation-planner.js`).
  Copy `tests/fixtures/gap_notes/vectors.json` into each consuming plugin's
  `scripts/fixtures/gap_notes/`, with a byte-equality copy test like
  `scripts/test-snooze-model-twin-copies.cjs`.
- **`GapNoteModal`** in BLT draws the card anatomy and copy deck from "Visual language".
  It attaches the USED BEFORE band through `api.logRecall.attach` with `kind: "gap"`.
  The fill chip copies `x=~HHMM` (bob-chips `copyChips` first). `q` types; Esc and
  Ctrl+[ back out.
- **Save path.** Run `await view.save()` when the daily note is open, then
  `bob gaps note -D DAY -a PIN -d -f json -- TEXT` to validate the pin against disk. On
  success, apply the twin edit through `writeLinkPickerNoteChange` (the open editor when
  there is one, otherwise `vault.process`), guarded by a pre-image comparison like
  `commitSnoozePlans`. On refusal, show bob's message inline and keep the draft.
  Afterwards call `api.logs.noteUsed`.
- **API.** Expose `api.gapNotes` v1 with `open({date, pin} | {offer})` and
  `supported()`. `supported()` feature-detects `bob gaps` once per session; an older bob
  hides every affordance.

Use `bobSpawnJson` for every spawn. Update `docs/develop/plugin-apis.md` and the plugin
reference docs, run `npm test`, then `bob plugins sync`.

### obsidian_prompts

In task-status-cycler's `completeActivePomodoroTask`
(`plugins/task-status-cycler/src/170-plugin-pomodoro.js`), after `finalizeClosedTasks`
and any successor UI settle, run `await markdownView.save()`. Then call
`bob gaps offer -l LINE -f json` (through BLT's API, not a new `execFile`) and open
`api.gapNotes.open({offer})` when there is an offer that has not been dismissed.

> [!decision] obsidian_start_prompt = card BLT's start-snippet path
> (`300-plugin-vim-and-snippets.js` `expandFromEditor`) does the same once the expansion
> has been written. The card opens; Esc or skip returns the caret exactly where the
> snippet left it.

> [!decision] obsidian_start_prompt = notice BLT's start-snippet path shows a quiet
> notice instead: `◦ Gap 11:15–13:15 · 2h 00m — Alt+G to note it`. Alt+G opens the card
> for the last offer within 2 minutes; typing never pauses.

Keep dismissals per plugin session as `{key: minutes}` with the re-offer rule. Never
prompt on mobile, when `supported()` is false, or when the active file is not today's
daily note. Add tests and docs, then run `bob plugins sync`.

### obsidian_marks

In BLT:

- **Ribbon model.** Add `notes` to the segment allowlist in `dayRibbonBuild` **and** to
  `dayRibbonDedupKey` (`239-plugin-day-ribbon-model.js`). Add the noted tooltip
  (`dayRibbonGapTooltip`, plus the open-gap tooltip).
- **Rendering.** Draw the ring in `dayRibbonRenderNode`
  (`239-plugin-day-ribbon-render.js`), including the open thread, with forced-colour and
  narrow-width fixtures.
- **Clicks.** On today's ribbon, a plain click still copies the fill. Alt+Click, or
  keyboard `n` on a focused gap, opens `api.gapNotes.open({date, pin})`. On past days
  there is no fill, so a plain click opens the card.
- **Week When weave.** Rings are inherited; add the `◦ N of M` row label.
- **GAPS fact.** Add the `◦ N noted` caption.
- **Stats Dash.** In `statsPanelSpanGaps` and `statsPanelSpanTopGaps`
  (`239-plugin-stats-span-panels.js`), show note text after the range, and add
  `Add note` / `Edit note` chips beside `Copy fill`.

> [!decision] gap_insight Add a compact "Where the gaps went" list to the gap family
> from `gap_time.by_note`. Phrases are ranked by minutes, with a muted `unnoted` row,
> and the list degrades to nothing on an older bob.

Run the focused tests (`scripts/test-ledger-tools-day-ribbon.cjs`, `-stats-span.cjs`,
`-period-strip-when.cjs`) and `npm test`. Update `docs/bob-ledger-tools.md` (Day Strip
and GAPS, Stats gaps) and run `bob plugins sync`.

### obsidian_section

In BLT, paint the `## Gaps` section, modelled on the Snoozed row paint (`143b` model,
`278a` Live Preview, `278b` Reading). Put the new code in **new fragments**, because
`278a`, `291`, and the plan host are near the 1000-line fragment limit.

- **Rows.** A ring replaces the dot. The pin renders as a quiet `11:15`. The extent pill
  comes from the day's `day_span` notes, matched by line with a `(pin, text)` fallback.
  Covered and outside rows are muted and carry bob's reason label.
- **Heading chip.** Show `gap_notes.display.summary`.
- **Ghost rows.** For each unnoted gap at or above the threshold, add a quiet
  `＋ 14:15–14:50 · 35m` widget after the last row. Clicking it opens the card. Ghost
  rows are decoration only and never write.
- **Data.** Reuse the Day Strip's stats fetch and cache for that day. Never call bob per
  keystroke.

Add tests, update `docs/bob-ledger-tools.md`, and run `bob plugins sync`.

### mac_ribbon

Open `bob-mac-capture` with `/sase_repo` and read its `AGENTS.md`. Then:

- **Decode.** Decode `notes` on `GapSegment` and on the open-gap `Live` in
  `Sources/CaptureCore/CaptureAgendaDaySpan.swift`, using `decodeIfPresent`. Pick a new
  field name: `labelled` already means something else. Also decode the `gap_notes`
  summary.
- **Draw.** Draw the 4.5 pt hollow ring in `drawGap` (and `drawOpenThread`) in
  `Sources/BobMacCapture/CaptureAgendaDayRibbonView.swift`, only when the gap is at
  least 6 pt wide.
- **Compact text.** Append `· ◦ N noted` to the compact text (`totalsText`).
- **Accessibility.** VoiceOver keeps reading bob's `display.summary`.
- **Read-only.** The ribbon stays non-interactive, per
  `decisions:idle-capture-shows-day-ribbon`.

Add `Tests/Fixtures/agenda-day-ribbon-*` cases and update `docs/idle-agenda.md`. Gate
the work with `Scripts/macos-ci-check`, then watch the exact-SHA macOS CI run to green
with `/sase_monitor`.

### mac_card

- **Decode the offer.** Decode the top-level `gap_note` into `CaptureCommandSuccess`
  (`Sources/CaptureCore/CaptureModels.swift`, `decodeIfPresent`, a new `CodingKeys`
  case).
- **Session.** Add a `GapNoteSession` state machine modelled on `GcalNoteSession`, with
  phases `inactive`, `editing`, `writing`, `refused`, and `saved`.
- **Stay open.** In `completeSubmit` (`Sources/BobMacCapture/CapturePanelModel.swift`),
  when the success carries an offer that has not been dismissed, do not call
  `panelDismisser()`. Instead show a one-line receipt of what was written, with the card
  below it. This is the second stay-open-after-write flow after event note mode.
- **Save.** Enter runs a new `BobProcessClient.gapNoteSave` (
  `bob gaps note -D DAY -a PIN -f json -- TEXT`, on its own lane), shows the receipt,
  then hides.
- **Skip and errors.** Esc, Ctrl+[, a blank Enter, or focus loss hide immediately, and
  `q` types. Extend `hidePanel`'s in-flight guard to cover `writing`. A refusal shows
  inline and keeps the draft.
- **Fill instead.** ⌘F switches to a capture draft prefilled with `x=~HHMM `.
- **Recall band.** Generalize `CapturePullInRecallBand` and `LogRecallBandPresentation`,
  whose emoji is currently hard-coded to `❌`, so they take a `LogRecallState` and a
  kind. Load the `gap` kind via `logHistory(kinds:)`.

Add `Tests/Fixtures/fake-bob` branches and panel tests. Update `docs/capture-panel.md`
(Submit), `docs/protocol.md` (optional `gap_note`), and add a gap-note section. Gate
with `Scripts/macos-ci-check`, then watch the exact-SHA macOS CI run to green with
`/sase_monitor`.

### seal

Read this plan's DECISIONS with `sase bead read`, then apply only the accepted memory
changes, through `/sase_memory_write`:

> [!decision] glossary_gap_note Create the glossary strand `glossary:gap-note` (keyword
> `Gap Note`, aliases `noted gap`, `gap annotation`) from the draft below, adjusted to
> the behavior that actually shipped. Link it with `[[gap-time]]`,
> `[[off-clock-pomodoro]]`, `[[work-log]]`, `[[note-bullet]]`, and `[[snoozed-task]]`.

> [!decision] glossary_gap_time In `glossary/gap-time.md`, replace "never written as gap
> rows or counters" with wording that keeps the claim true: the values are never
> written; [[gap-note]] rows annotate gaps without storing geometry.

> [!decision] decision_record Add `decisions/gap-notes-are-pin-keyed-annotations.md`.
> **Claim:** pin plus phrase only, in a sparse `## Gaps` section; a read-time join;
> covered pins are kept and never moved; notes never change a measure; offered after the
> write for settled back-gaps and late-close tails at or above the threshold; a skip
> writes nothing. **Rejected:** stored ranges, generated catalogs, Pomodoro child
> bullets, frontmatter maps, `.bob/` journals, close-only prompting, pre-write cards,
> prompting on every gap, and 🤷 bullets. **Evidence:** this plan and the research
> report. Keep `decisions:gap-time-is-read-from-the-ledger` unmarked: it is refined, not
> superseded.

Run `sase memory init` after any memory edit. Then run `just docs-check` in bob-cli,
`npm run docs:check` in bob-plugins, and `just docs-check` in bob-mac-capture. Confirm
`docs/gap-notes.md` describes what shipped across all three repos. If a memory decision
is off and no human reviewed it, follow `/sase_memory_write`'s Declined Changes rule.

Glossary draft:

> **Gap Note** — One short line saying what filled an uncovered stretch of a day's
> [[gap-time]] ("lunch + school pickup", "Slack rabbit hole"). It is a column-0 row
> `- **HHMM** TEXT` in the daily note's `## Gaps` section, which sits last and is
> created with the first note. The bold minute is a **pin**, the same clock identity an
> `x=~HHMM` fill uses. Bob joins each pin to the gap containing it at read time, so a
> note follows its gap through renumbering, a growing open tail, and later fills.
> Several pins may split one long gap; each owns the minutes up to the next. Indented
> children hold detail.
>
> A Gap Note explains time; it never records it. Span, tracked time, Gap Time, coverage,
> and Worked are identical with or without notes. To record the time instead, fill the
> gap, usually with an [[off-clock-pomodoro]]; the note card offers both. A pin that a
> later session covers is _covered_: kept, shown muted, never moved.
>
> When a start or `x=` tail record settles a gap, or a late close leaves an open tail,
> of at least `gaps.note_prompt` minutes (default 15) with no note yet, Bob offers one
> optional "What filled it?" card after the write lands. USED BEFORE suggestions come
> from the Log Recall `gap` kind. Esc or a blank Enter skips and writes nothing. Noted
> gaps wear a hollow ring (`◦`) on every ribbon that draws individual gaps. `bob gaps`
> lists and writes notes for any day.
>
> Not a [[work-log]] entry, a Pomodoro note (`%n`), a [[note-bullet]], a
> [[snoozed-task]] row, a private event note, or a fill. See `docs/gap-notes.md`.

## Out of scope (record as follow-ups if wanted)

- Time-of-day affinity in gap recall ranking (`--at HHMM` inside bob's `score`, with
  extended vectors). Frecency comes first; revisit if real use shows mis-ranked
  suggestions.
- Re-checking the prompt threshold. If the skip rate stays above about 70 % after a few
  weeks, raise the default to 30. Measure it only from Bryan's report.
- A Mac "gap note mode" for annotating past gaps from the panel. The Mac ribbon stays
  read-only.
- Menu-bar or `[GAPS …]` noted counts.
