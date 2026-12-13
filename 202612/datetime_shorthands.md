---
tier: tale
title: Show note datetimes as shorthands in Obsidian
goal:
  A dated note reads `16:39 — text` today and `Dec 8 — text` later, in Live Preview and
  Reading view, with the exact datetime on hover and the stored Markdown unchanged.
size: medium
decisions:
  log_rows:
    ask: Should task log rows use the same shorthands as notes?
    choices:
      shorten:
        Every task log row shortens too, including Schedule dates (06:55 · Dec 11 → Thu)
      keep_full: Only notes shorten; log rows in the same task keep their full datetimes
    default: shorten
    why:
      Notes and logs share one stamp, often lines apart; shortening only notes looks
      like a bug
    answer: shorten
proposed_by: bbugyi200.athena.1mi
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-13 16:56:22
status: wip
---

# Plan: Show note datetimes as shorthands in Obsidian

## Why

This completes `^datetime-shorthands` in `bob.md`: "Start rendering note bullet
datetimes using shorthands when possible!" Its screenshot circles the stamp on a task
note. Notes added to an existing task now start with a full datetime, and sixteen
characters of mostly the same digits sit in front of every thought:

```text
before:  • 2026-12-13 16:39 — The research swarm that implements this should think hard
after:   • 16:39 — The research swarm that implements this should think hard
```

Before and after in real Obsidian, for Live Preview and Reading view in light and dark:
`file:explicit:883d1484835ef3b0336b2eb0` (open it with `sase artifact open`).

## The design

**Today shows the time. Any other day shows the day.**

| Stamp                                                       | Shown on Dec 13, 2026   |
| ----------------------------------------------------------- | ----------------------- |
| `2026-12-13 16:39`                                          | `16:39`                 |
| `2026-12-12 22:10`                                          | `yesterday`             |
| `2026-12-08 20:22`                                          | `Dec 8`                 |
| `2025-07-07 00:00`                                          | `Jul 7, 2025`           |
| `2026-12-13 00:00`                                          | `today`                 |
| `2026-12-13 15:02 · 🤖 athena.foo`                          | `15:02 · 🤖 athena.foo` |
| `2026-12-13 06:55 · 2026-12-11 → 2026-12-17` (Schedule Log) | `06:55 · Dec 11 → Thu`  |

- **Same words as the task line.** The day comes from the existing date-mark label
  grammar, so a note's `yesterday` and the task's `+ yesterday` always agree. A bare
  24-hour time already means today on snooze marks.
- **`00:00` means "no time given".** Bob writes it when a note is backdated to a day, so
  it shows as a day and never as a clock time.
- **The exact datetime is one hover away.** The tooltip reads
  `Tue, Dec 8 at 20:22 · 5 days ago`. For `00:00` it leaves the time out:
  `Mon, Jul 7, 2025 · 524 days ago`.
- **The lead steps back so the note leads.** The whole lead is upright, slightly
  smaller, and muted, and its dash is faint. An agent's name becomes quiet with it.
  There is no icon: the row already has a marker, and the position says what the label
  is.
- **Editing is unchanged.** The shorthand stays while you type in the note. Moving the
  cursor onto the stamp, or clicking it, shows the full source text.
- **Copying is exact.** Copying from either view gives the full datetime, because
  `16:39` in another document would be meaningless tomorrow.

It is display-only. No Markdown changes, and no writer, parser, or Rust code changes.

### Governing decisions

- `decisions:task-log-entries-are-stamped-at-write`: stored stamps stay
  `YYYY-MM-DD HH:MM`. Only the display changes.
- `decisions:task-block-anatomy`: marks are display-only, monochrome, and never add an
  icon to a log row. No role or vector changes.
- `decisions:mac-capture-is-a-thin-client`: Bob Mac Capture keeps showing the bytes Bob
  returns.

No memory note becomes false, so there is no memory step.

### Considered and rejected

- **Time on every day (`yesterday 22:10`, `Dec 8 20:22`).** Nearly as long as the
  original. On an older note the day is what matters, and hover has the minute.
- **Past weekdays (`Tue`).** `docs/date-marks.md` already rejects them as ambiguous,
  because `Tue` there means next Tuesday.
- **Ages (`3h`, `5d`).** A second vocabulary, and the text would change while you read.
- **The 0.8em bold date-mark look.** Prototyped: as the first word of a sentence it
  reads as a badge and pulls the eye from the note.
- **Replacing the text in Reading view.** It breaks the freshness tooltip (see below)
  and copying.

### What the prototype proved

A throwaway patch is stored as `file:explicit:7071a32375c206178617d35e`. Use it as a
reference, not as code to apply: it has no tests, toggle handling, or rollover. It
confirmed the following in real Obsidian:

- Replacing only the datetime inside the italics works with Live Preview's own asterisk
  hiding, and no row changes height.
- The freshness tooltip for a rendered task reads `🥀 Next 1 · last Dec 7 — …` by
  parsing the **text of the rendered `<em>`**
  (`freshnessMarkRottenLogSummaryFromListItem` in `135-freshness-rotten-log.js`). So the
  Reading view DOM must keep the original text.
- The hidden source text needs `font-size: 0` inside a mark that is `display: inline`.
  The family's `inline-flex` drops the label below the baseline and adds a newline when
  copying.

## Step 0: Start from current code

Two related changes may still be landing: `plan:202612/distinct_log_lines.md`, which
edits the task-anatomy CSS block and `docs/task-anatomy.md`, and epic `bob-cli-xq`,
which adds the capture side of note stamps. Update both repos first. Keep the log-lines
rules if they are present: log rows have muted text and small header labels. This plan
adds its own CSS block and edits none of theirs.

Open `bob-plugins` with `/sase_repo` and read its `AGENTS.md`. Edit `src/` fragments,
keep each at or below 1000 lines, run `npm run build`, and never hand-edit `main.js`.

## Step 1: Contract first (bob-cli)

Read `docs.md` with `/sase_memory_read`, then update the docs:

1. **`docs/date-marks.md`** owns this display. Add a "Stamps" section after "Recurrence"
   with the label table, tooltip, look, eligibility, caret rule, and the `ST`, `SL`,
   `SN`, `SC`, and `SR` vectors from Step 4. Also update:
   - "What you see" and "Surfaces and interaction";
   - "Rollover and toggle": the same toggle controls stamps;
   - "Rejected alternatives", with the list above;
   - "Non-goals": remove "italic dates in Schedule/Work/Cancel Log entries";
   - "Live verification", with one item per behavior above.
2. **`docs/task-anatomy.md`** and the "Task log entries" and "Record notes" parts of
   **`docs/reference/vault-format.md`**: one sentence each, saying Obsidian shows the
   stamp as a shorthand and the stored bytes do not change, with a link.
3. The date-marks summary in `docs/_meta/contracts.yml` and `docs/README.md`: mention
   stamps.
4. Run `just docs-gen` and `just docs-check`.

> [!decision] log_rows = keep_full
>
> Keep the "Non-goals" entry about log entries, leave out the `SL` vectors, and skip the
> "Task log entries" sentence.

## Step 2: The pure model (bob-plugins, `bob-ledger-tools`)

1. Add `136-note-stamp-twin.js`, a byte-identical fourth copy of the shared note-stamp
   twin, before the new fragment in `fragments.json`. Add ledger-tools to
   `scripts/test-note-stamp-twin-copies.cjs`, with its fixture copy and exports. Use its
   calendar and agent-name checks, so there is one grammar.
2. Add `136-stamp-marks.js`, after `136-recurrence-marks.js`, with synchronous helpers
   that never throw:
   - **Lead parser.** Input is a list item's content. A lead is one italic span at the
     very start, then `—`, then a nonblank body. Accept `*…*` and `_…_` with matching
     delimiters, because Prettier writes underscores and Reading view cannot tell them
     apart. The inside must be exactly one of:
     - `STAMP` or `STAMP · 🤖 NAME`;
     - `DATE`, `STAMP · DATE`, `STAMP · DATE → DATE`, or `DATE → DATE`.

     It returns the lead's length and one token per date or datetime. One invalid date
     rejects the whole lead.

   - **Label and tooltip.** The label is `dateMarkLabel(date, today)`, except that
     `today` with a time other than `00:00` shows the time. The tooltip is
     `{short date}[ at HH:MM] · {relative}`, using `freshnessShortDate` and
     `dateMarkRelativePhrase`. It has no verb, because a backdated stamp is not when the
     note was written.
   - **Element builder.** `span.bob-date-mark[data-field="stamp"]` with `data-date`,
     `data-time` when present, `role="img"`, `aria-label`, and
     `data-tooltip-position="top"`. The visible label is CSS generated content from
     `data-label` on `.bob-date-mark-label`. A rendered-view mark also gets
     `data-rendered="true"` and a `.bob-date-mark-source` child holding the original
     text, so `textContent` never changes. Leave out `data-when`, as recurrence marks
     do, so the closed-task rules do not match it.
   - **Widget.** Equality covers the label and tooltip, so a new day redraws it and an
     unchanged stamp never flickers. Mousedown puts the cursor on the stamp and focuses
     the editor, like the other date marks.

> [!decision] log_rows = keep_full
>
> Accept only the first group of shapes. A Work Log row has the same bytes as a stamped
> note, so also skip any row the anatomy forest classifies as `log-entry`: use
> `taskAnatomyMarkModelForDoc(doc).byLine` in Live Preview, and the row model
> `renderTaskAnatomyIn` stores in Reading view, from a post-processor that runs after it
> (order 54). When a rendered row has no source mapping, leave the full datetime. Add
> vectors for a Work Log row in both views.

## Step 3: Surfaces (bob-plugins, `bob-ledger-tools`)

Put this code in a new `266a-plugin-stamp-marks.js` fragment. `266-plugin-date-marks.js`
is at 932 lines, so it should only gain calls. Stamps join the existing date-mark
extension, toggle, refresh effect, and rollover; add no new extension, command, or
setting.

1. **Live Preview**, inside `buildDateMarkDecorations`, before the `::` fields because
   the lead always comes first on its line:
   - Only list lines qualify, and a stamped requirement counts. Check cheaply that the
     content starts with `*` or `_` and a digit before parsing.
   - Replace **only** each datetime token. Add mark decorations for the lead and the
     dash. Leave the asterisks to Obsidian.
   - Reveal per lead: if a cursor or selection touches the lead, from its first
     delimiter to its last, add no stamp decorations to that line. The reveal zone
     contains every replaced range, so a cursor can never sit in hidden text. A cursor
     elsewhere on the line reveals nothing.
   - Skip code, as date marks do. Record every added range for the incremental updater.
2. **Reading view**, called from `renderDateMarksIn`, which also covers embeds, hover
   previews, and album tracks:
   - Visit `em` elements that are the first real content of a list item or its
     paragraph. Skip checkbox, bullet, and fold controls. The `em` must hold one text
     node, and a text node starting with `—` must follow it.
   - Wrap the tokens, the lead, and the dash without changing any text.
   - A second pass over the same element must add nothing.
3. **Midnight.** `relabelRenderedDateMarks` updates `data-label` and `aria-label` for
   stamps. Live Preview already redraws through the refresh effect.
4. **Toggle.** "Toggle task date marks" covers stamps. Put all stamp CSS under
   `body.bob-date-marks`, so switching it off, or unloading the plugin, shows the
   original datetime at once in both views.
5. `api.dateMarks` v1 does not change: `fields` stays the same four, and
   `model("stamp", …)` is `null`.
6. **CSS**, in a new block after the date marks:

   | Part             | Style                                                                    |
   | ---------------- | ------------------------------------------------------------------------ |
   | Lead             | `0.88em`, upright, `--text-muted`, tabular numbers                       |
   | Mark in the lead | `display: inline`; inherits font, size, and weight; no margin or padding |
   | Dash             | `--text-faint`                                                           |
   | Hidden source    | `font-size: 0`                                                           |
   | Hover            | the family's 10% capsule, with no layout shift                           |

   Add a `--bob-date-color-stamp` theme hook. Use system colors in forced-colors mode.

## Step 4: Tests (bob-plugins)

Add `scripts/test-ledger-tools-stamp-marks.cjs` and list it in `test:unit`. Run the
vectors from `docs/date-marks.md` word for word. Today is `2026-10-07`, a Wednesday:

| #   | List item content                                                  | Expected                                                    |
| --- | ------------------------------------------------------------------ | ----------------------------------------------------------- |
| ST1 | `*2026-10-07 16:39* — Ping Alice`                                  | `16:39` · `Wed, Oct 7 at 16:39 · today`                     |
| ST2 | `*2026-10-06 22:10* — x`                                           | `yesterday` · `Tue, Oct 6 at 22:10 · yesterday`             |
| ST3 | `*2026-09-30 08:12* — x`                                           | `Sep 30` · `Wed, Sep 30 at 08:12 · 7 days ago`              |
| ST4 | `*2025-07-07 00:00* — x`                                           | `Jul 7, 2025` · `Mon, Jul 7, 2025 · 457 days ago`           |
| ST5 | `*2026-10-07 00:00* — x`                                           | `today` · `Wed, Oct 7 · today`                              |
| ST6 | `*2026-10-07 15:02 · 🤖 athena.research.91.grk* — x`               | `15:02`; the agent name stays as text                       |
| ST7 | `_2026-10-07 16:39_ — x`, and the same on a `- [ ]` line           | `16:39`                                                     |
| ST8 | `*2026-10-09 09:00* — x`                                           | `Fri` · `Fri, Oct 9 at 09:00 · in 2 days`                   |
| SL1 | `*2026-10-07 06:55 · 2026-10-05 → 2026-10-11* — 🎲 P1 roll`        | `06:55 · Oct 5 → Sun`                                       |
| SL2 | `*2026-09-26 → 2026-10-01* — x`                                    | `Sep 26 → Oct 1`                                            |
| SL3 | `*2026-10-07 06:55 · 2026-10-08* — x`                              | `06:55 · tomorrow`                                          |
| SL4 | `*2026-10-01* — x`                                                 | `Oct 1`                                                     |
| SN1 | `*2025-02-30 18:30* — x`; `*2026-10-07 06:55 · 2026-13-01* — x`    | untouched (invalid date; the whole lead is rejected)        |
| SN2 | `*2026-10-07 15:02 · research.91.grk* — x`                         | untouched (not a valid signature)                           |
| SN3 | `*2026-10-07 16:39* - x`; `*2026-10-07 16:39* —` with no body      | untouched                                                   |
| SN4 | `*2026-10-07 16:39_ — x`; `**2026-10-07 16:39** — x`               | untouched                                                   |
| SN5 | `Moved *2026-10-07 16:39* — x`; the ST1 lead in a plain paragraph  | untouched (not the start of a list item)                    |
| SN6 | `*2026-10-07T16:39* — x`; `*2026-10-07 16:39:05* — x`; inside code | untouched                                                   |
| SC1 | ST1, cursor at the first `*`, inside, or just after the last `*`   | full source, no stamp decorations on that line              |
| SC2 | ST1, cursor in the dash, at the body start, or at the line end     | shorthand stays                                             |
| SR1 | a rendered ST1 when the day becomes `2026-10-08`                   | label and tooltip become `yesterday`; `textContent` is same |

Also test:

- Every canonical and non-canonical input in the shared note-stamp fixture is accepted
  or rejected the same way here.
- Reading view `textContent` is identical before and after, and a second pass adds
  nothing.
- `freshnessMarkRottenLogSummaryFromListItem` returns the same line before and after
  stamps are drawn.
- A line with a stamp and a `[created:: …]` field gets both marks, in order.
- Toggle off leaves no stamp decorations, and the CSS rules are gated on the body class.
- The incremental updater gives the same decorations as a full rebuild after typing,
  scrolling, and cursor moves.

**Real Obsidian.** Add `scripts/obsidian-stamp-marks-e2e.cjs`, built like
`obsidian-task-anatomy-e2e.cjs` with its scratch vault, for both themes and both views.
Use a fixture with loose, drawer, and agent-signed notes, a stamped requirement, and all
five logs. Assert that:

- the labels are right and share the note text's baseline;
- no single-line row changes height;
- the lead has lower contrast than the note body, and at least 4.5:1;
- the cursor rules SC1 and SC2 hold;
- copying a Reading view row gives the full datetime on one line;
- toggling restores the full text;
- the note's bytes are unchanged.

Existing tests that look for a datetime in a Live Preview row's text will need updating.

## Step 5: Docs, verify, deploy

1. `docs/bob-ledger-tools.md` in bob-plugins: one bullet after the date mark, linking to
   the contract.
2. Run `npm ci` if needed, then `npm test` (it includes the editor performance suite),
   `npm run validate`, `npm run docs:check`, the new e2e, and
   `obsidian-task-anatomy-e2e.cjs`. Open the screenshots and compare them with the
   before/after artifact.
3. In bob-cli, run `just docs-check`.
4. Bump the plugin versions the way recent plugin commits do, then run
   `bob plugins sync`. If it refuses to overwrite, follow the bob-plugins `AGENTS.md`.
   Never pass `-F` unprompted.

Commit as `feat(date-marks): show note datetimes as shorthands` in bob-plugins and
`docs(date-marks): add the stamp shorthand contract` in bob-cli. Do not edit `bob.md`;
closing the task is Bryan's call.

## Out of scope

- Stored bytes, stamp writers, and backfill.
- Bob Mac Capture, CLI output, and PDF editions, which keep full datetimes.
- Pomodoro times, Gap Notes, and Events rows, which have their own formats.

## Done when

- In `bob.md`, a note stamped today shows only its time, an older one shows only its
  day, and hovering gives the exact datetime, in Live Preview and Reading view.
- Typing in a note never changes its shorthand, and putting the cursor on the stamp
  always shows the real text.
- Labels change after midnight without a reload.
- All checks in Step 5 pass, and the change is synced to the vault.
