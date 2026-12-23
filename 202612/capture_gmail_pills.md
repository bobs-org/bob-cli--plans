---
tier: tale
title: Show Obsidian's Gmail pill in the capture panel
goal:
  The capture panel's idle title row shows the same Gmail envelope and counts as
  Obsidian's status bar, from facts that bob owns.
size: medium
decisions:
  placement:
    ask: Where should the envelope sit in the capture panel's title row?
    choices:
      after: Right of the Keep bulb, in the empty spot you circled
      before: Left of the Keep bulb, in the same order as Obsidian's status bar
    default: after
    why: the box you drew on the screenshot is right of the bulb
    answer: after
proposed_by: bbugyi200.apollo.bob-cli-14g--review
proposed_with: codex/gpt-6.3-astra
bead: bob-cli-14g
decided_by: reviewer
decided_via: tui
create_time: 2026-12-23 09:06:07
status: wip
---

- **BEAD:**
  [bob-cli-14g](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-14g/README.md)

# Show Obsidian's Gmail pill in the capture panel

Task bead: `bob-cli-14g`.

## What you will see

With an empty draft, the title row ends with the pill you circled in Obsidian:

```text
Obsidian   ✓ 0 today  (✉ 1) (💡 3)  🤖 7
Capture    Today · Wed 23 Dec · Nothing running        s 73  w 15  a 18  (💡 3) (✉ 1)
```

- **Red `✉ N`** counts email tasks that are new or have a reply.
- **Orange dashed open envelope `N`** counts email tasks that are due again. Obsidian
  shows this second pill beside the first, so the panel does too.
- A pill with a count of zero is absent and leaves no gap.
- Hovering shows Obsidian's tooltip: the count in words, up to three tasks such as
  `↩ Ada · 9d — job`, then `+N more`. VoiceOver reads only the count in words.
- The pills are read-only, like the Keep bulb and the walk marks beside them.

> [!decision] placement = after The order is walk marks, Keep bulb, red envelope, orange
> envelope.

> [!decision] placement = before The order is walk marks, red envelope, orange envelope,
> Keep bulb.

VoiceOver follows the visual order in both cases.

## Why the panel has nothing to draw today

Obsidian counts these tasks in JavaScript (`gmailTasksSnapshot` in bob-ledger-tools).
`bob` reports only the GMAIL review group, which is a different and sometimes smaller
number: it leaves out replies on Blocked, planned, snoozed, and daily-note tasks. The
app never reads the vault, so `bob` must report the envelope's own counts.

## Approach

Add one optional object, `gmail_tasks`, to the `bob walks` report, and have the app
paint it.

- **Same scan.** `bob walks` already scans the vault for the `s` mark. Sharing that
  snapshot keeps the envelope and the GMAIL group consistent and adds no process or
  timer. A separate command was rejected because it would scan the whole vault twice on
  the Mac.
- **Same refresh.** Refresh on show when dirty, missing, or 60 seconds old. Vault
  changes debounce for 2 seconds while visible and only mark the cache dirty while
  hidden. Keep immediate triggers such as wake and submit. A failed `bob walks` request
  keeps the last good same-day report. A successful report with
  `gmail_tasks.available: false` hides the pills.
- **Safe in either install order.** An older app ignores the new key. An older `bob`
  omits it, so the app shows no pill and every other mark still works.

Governing decisions: `decisions:gmail-tasks-walk-in-their-own-group` (one rule decides
both the envelope and the group), `decisions:idle-capture-mirrors-walk-attention` (bob
owns the facts, wording included), `decisions:hidden-walk-marks-refresh-on-show`, and
`decisions:mac-capture-is-a-thin-client`. None of them changes.

`docs/mail-link-marks.md`, "Gmail task indicator", is the contract for what counts, the
order, and the words. This plan does not change it.

## 1. bob-cli: report the counts

### JSON

`bob walks -f json` gains a top-level `gmail_tasks`. `schema_version` stays 1 and
`walks` stays `s`, `w`, `b`.

```json
"gmail_tasks": {
  "available": true,
  "news": {
    "count": 4,
    "label": "4 new or replied email tasks",
    "lines": ["↩ Ada · 9d — job", "New · Bo — job", "↩ Cy · 2d — job", "+1 more"]
  },
  "due": null
}
```

- `news` and `due` are null when their count is zero.
- `label` is the tooltip's first line and `lines` is the rest of it, both word for word
  as Obsidian shows them.
- If the freshness scan fails, the object is `available: false` with a `reason`, and
  both lists are null.

### Human output

One line follows the five families. It uses the same labels, joined by `·`. The bullet
is red when anything is new or replied, and orange when tasks are only due again.

```text
✉ ● 2 new or replied email tasks · 1 email task due again
✉ · Email clear
✉ ? unavailable — <reason>
```

### Code

- `src/native/freshness/scan.rs`: move the wire lookup inside `wire_mail` (the
  `MailNoteReader` plus the per-note `NoteLines` cache) into a small reusable type, so
  the review rows and the envelope share one rule and read each mail note once.
- For the envelope, let the reader resolve wires on already validated indexed rows.
  `MailNoteReader::linked` currently rechecks them with the sync parser, which accepts
  only `- [`. Obsidian also counts `* [ ]`, `+ [ ]`, and `1. [ ]` rows and numbered
  direct link-only children. Cover these in the read-only lookup without changing Gmail
  sync, the close guard, or existing review output.
- `src/native/freshness/mail.rs`: split the lane suffix (`in NEXT`, `in WIP`) out of
  `phrase`. Pass the classified `RowMail` to the shared wording helper. The review
  evaluator leaves `evaluated.mail` empty for replies outside GMAIL. Only
  `bob freshness` adds the suffix, keeping its output unchanged.
- `src/native/walks/gmail.rs` (new, beside `agents.rs`): select, classify, order, and
  word the tasks.
  - **Rows:** `snapshot.all` with status `[ ]`, `[*]`, `[/]`, or `[?]`. Check for the
    exact `#task` word in `original_markdown` because the index strips the global filter
    from `tags`. Exclude any tag containing `#hide` and any path containing `_conflicts`
    or `_templates` (case-insensitive), even for replies. Fenced and frontmatter rows
    never count.
  - **State:** evaluate each row as lane-visible only when it is in the snapshot's
    Ready, Pending, or Next rows. Otherwise its state is null and only a reply can count
    it.
  - **Class:** reuse `mail::classify`. New and Replied go to `news`; DueAgain goes to
    `due`.
  - **Order:** reuse the news ordering from `compare_gmail` (oldest turn, then created
    date, then path and line). For `due`, use the final `state::queue` rank by path and
    line, after grouping by note. Obsidian remembers note positions during a walk, so
    its due lines can differ in order after an answer. Compare exact order against a
    fresh memo.
  - **Cost:** look up wires only for rows whose own line or block holds a wikilink.
- `src/native/walks/mod.rs` and `cli.rs`: build the review rows once and share them
  between `s` and the envelope, add the JSON object and the human line, and explain it
  in `--help`. The envelope is not a bracket walk, so it gets no family letter.

### Tests

- New fixture `tests/fixtures/walks/gmail-tasks.json`, in the step-by-step vault format
  of `agent-attention.json`, holding the exact `gmail_tasks` object for each step. Pin
  both engines to noon UTC on 2026-11-07 for the GI dates and reply ages. Keep GI1–GI15,
  including variants for the list markers above and a replied `#HiDe/sub` row. Add the
  following to the fixture and the contract's table:
  - GI16: five new or replied tasks, for order and `+2 more`.
  - GI17: both lists lit at once.
  - GI18: a mail note with no sender.
  - GI19: a replied Next task, whose line has no `in NEXT`.
  - GI20: planned-today, snoozed, and daily-note tasks, which count only with a reply.
    Link an otherwise new Ready row under an open Pomodoro and a Next row under
    `## Snoozed` in `2026/20261107.md`. Ready rows do not enter the Snoozed set.
- `tests/cli/walks.rs` runs every step, checks that the vault's bytes do not change, and
  covers the three human lines and a failed scan. Update the exact human line order to
  `s t w a b ✉`.
- New golden `walks-gmail.json`: all five families and both pills lit. Existing goldens
  stay as they are and serve as older-bob inputs. Strip `gmail_tasks` only for the older
  golden comparisons in `tests/cli/walks.rs` and
  `tests/cli/capture/pomodoros_agenda.rs`.

### Docs

`docs/walks.md` (section, JSON, human output, vectors), `docs/mail-link-marks.md` (the
panel shows the same counts, plus GI16–GI20), and `just docs-gen` for the CLI reference.
Read the `docs.md` memory note first.

## 2. bob-plugins: prove both counts agree

Tests only; the pill in Obsidian does not change.

One existing limit on count parity is a nested path like `notes/2026/20261107.md`. The
plugin's `PLAN_DAILY_PATH_RE` treats it as daily, so an unstamped task there needs a
reply to count. Rust's `canonical_daily_date` only recognizes root-level year folders,
so the same Ready task can count as new. Leave shared daily-note rules unchanged.

- Copy `gmail-tasks.json` byte for byte beside the other walks fixtures and add the
  usual "copy matches bob-cli" check.
- In `scripts/test-ledger-tools-gmail-tasks.cjs`, replace the inline GI list with the
  fixture. Feed the harness mail frontmatter objects, exclude frontmatter from its mock
  Tasks cache, and populate Today and Snoozed membership from the daily note for GI20.
  Keep the existing reply-badge comparison. Compare counts, labels, and tooltip lines.
- Run this comparison before landing bob-cli. Resolve mismatches against
  `docs/mail-link-marks.md` in the report or test adapter. Report any conflict with
  Obsidian's existing behavior. Leave the live plugin and expected results alone.
- Run `bob plugins sync` afterwards, as that repository requires.

## 3. bob-mac-capture: paint the pills

### Data (`CaptureCore`)

- Decode optional `gmail_tasks` in `WalkAttentionSnapshot` the way `agent_walk` is
  decoded: a malformed object hides only the pills.
- Add `CaptureAgendaGmailMark` (kind, count, label, help). Build it only from a same-day
  report that is available, with a positive count and a non-blank label. Compute nothing
  in Swift.
- Carry the marks through the presentation and its loading form, `makeTitleRow`, the
  row, and its measurement key (including `hasAccessory`). `CaptureAgendaFitPlanner`
  pins `presentation.titleRow` directly. Its `headerWithNotesChip` copy only handles
  group headers.

### Look (`CaptureAgendaView`)

- Pull the capsule out of `KeepMarkView` into one shared view, used by both. Height,
  padding, spacing, type size, transition, and Reduce Motion handling are then
  identical. Keep's own rendering must not change.
- Icons are the SF Symbols `envelope` and `envelope.open`, the counterparts of
  Obsidian's `mail` and `mail-open`, just as Keep uses `lightbulb`.
- Colors go in a new `GmailMarkTone`, next to `KeepMarkTone`. The inks come from the
  Obsidian CSS formula applied to its default red and orange:

  |                | Light ink | Dark ink  | Increased contrast, light / dark | Capsule                                                                    |
  | -------------- | --------- | --------- | -------------------------------- | -------------------------------------------------------------------------- |
  | New or replied | `#AC2F39` | `#FF8A85` | `#900E24` / `#FFA49D`            | red fill 15% light, 20% dark, 28% increased contrast; solid 30% red border |
  | Due again      | `#A53F00` | `#F5A24C` | `#8B2500` / `#FFBC67`            | no fill; dashed 45% orange border                                          |

  Fill and border hues reuse `WorkBadgeTone` red and orange. Increased contrast draws
  the border in the primary color at 35%, as Keep does.

- The two envelopes sit 4 points apart. Obsidian's faint chevron between them is left
  out because this row is the narrower one.
- **Narrow panels.** Today the title text gives way first, then the stale caption. Keep
  that order. Extend the busiest-row fit check in `AgentWalkMarkTests` at panel widths
  760 and 620 points (704 and 564 for the row). Include five two-digit marks, Worked,
  off-clock, stale, Keep 12, and both envelopes at 12. The row must stay on one line, no
  pill may clip, and the word "Today" must stay readable. If it does not fit, the orange
  pill drops its number and keeps its icon; its hover text and VoiceOver label keep the
  count. Do not build that fallback if the row already fits.

### Tests

- `CaptureCoreTests`: decode the copied `walks-gmail.json`. Cover each pill alone, both,
  and neither; an older bob; a malformed object; yesterday's report; the VoiceOver
  order; and the measurement key.
- `GmailMarkToneTests`: pin the hexes and at least 4.5:1 for each ink over its tinted
  capsule on the panel's light and dark backgrounds, as `KeepMarkToneTests` does.
- `BobMacCaptureTests`: refresh behavior (visible and hidden mail edits, a failed
  request and a successful report with an unavailable scan), the busiest-row fit above,
  and PNG renders in light, dark, and increased contrast. Look at the renders before
  landing.

### Docs

Add a "Gmail mark" section to `docs/idle-agenda.md` after "Keep mark", and update the
`bob walks` entry in `docs/protocol.md`.

## Order and landing

1. Land bob-cli first, because its fixtures are the source for both clients.
2. Then land bob-plugins and bob-mac-capture in either order. Verify both copies against
   the landed fixtures.
3. Commit types are `feat` for bob-cli and the app, `test` for the plugins. Nothing is a
   breaking change. Do not touch versions or changelogs.

## Verification

- bob-cli: the full test suite, lints, and `just docs-check`.
- bob-plugins: `npm ci` after checkout, then `npm run validate` and `npm test`.
- bob-mac-capture: `just docs-check`, `just portable-check`, a scratch typecheck on the
  Mac as its `AGENTS.md` describes, `Scripts/macos-ci-check` before landing, and
  `Scripts/macos-ci-check --landed` after pushing, both through `/sase_monitor`. If the
  Mac is offline, say so in the report.
- Run suites that do not depend on each other at the same time.
- **Real vault, read-only:** the new `bob walks` shows the same two numbers as
  Obsidian's status bar at that moment.
- **Speed:** the median of five `bob walks -f json` runs on the real vault is at most
  10% slower than before the change. If it is slower, narrow the wire lookups before
  landing.

Then record the return and close the bead:

```bash
sase bead return bob-cli-14g -o done -s '<what shipped>' \
  -v 'Open Capture with an empty draft: its red envelope count matches the Obsidian status bar' \
  -e <commit SHA>
sase bead close bob-cli-14g --note "<what you verified>"
```

## Out of scope

Clicking a pill to jump to the task, any change to what counts as an email task, and any
change to Obsidian's pill.
