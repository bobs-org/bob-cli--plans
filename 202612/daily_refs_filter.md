---
tier: tale
title: Command-D shows today's PDFs in Bob Refs
goal:
  Command-D in Bob Refs narrows the list to the PDFs behind the task links in today's
  daily note, grouped under Now, Later Today and Earlier Today. Command-D in the capture
  panel keeps its own meaning.
size: medium
decisions:
  reports:
    ask:
      Should Daily also show PDFs tied to a listed task by a relation or dependency,
      such as an agent's report?
    default: true
    why: On December 30, 8 of the 12 PDFs were reports. Without them Daily shows 4.
    answer: true
  ref_panel_glossary:
    ask: Add one sentence about Daily to the Ref Panel glossary entry?
    default: false
    memory:
      - glossary:ref-panel
    answer: true
proposed_by: bbugyi200.athena.bob-cli-1b0--review
proposed_with: codex/gpt-6.3-astra
bead: bob-cli-1b0
decided_by: reviewer
decided_via: tui
create_time: 2026-12-30 20:15:18
status: wip
---

- **BEAD:**
  [bob-cli-1b0](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-1b0/README.md)

# Command-D shows today's PDFs in Bob Refs

Task `bob-cli-1b0`. Press `⌘D` in Bob Refs and the list shrinks to the PDFs behind the
task links in today's daily note. Press it again to get the library back.

## What Bryan sees

```text
┌────────────────────────────────────────────────────────────────────┐
│ 🔍 Search references                    ( ☀ Daily ✕ )  7 open · 12 │
│                                                                    │
│ NOW                                                                │
│  ▤ The app everyone uses to manage agents            ⏱ READ     ◐  │
│    Article · added Dec 17 · 22 pages                               │
│  ▤ Standing tasks: a home for scheduled agents       ⏱ READ     ○  │
│    Chat · added Dec 28 · 6 pages                                   │
│ LATER TODAY                                                        │
│  ▤ Seven active evenings                             ☾ 7:00 PM  ○  │
│    Chat · added Dec 27 · 4 pages                                   │
│ EARLIER TODAY                                                      │
│  ▤ Swarm blocks need one owner                         BUILD    ○  │
│    Chat · for “Swarms in SASE Blocks” · 9 pages                    │
│  ▤ Can a Bob task run any SASE macro?                  READ     ✓  │
│    Chat · read today · 11 pages                                    │
└────────────────────────────────────────────────────────────────────┘
```

| Action                                          | Result                                                                                                                                  |
| ----------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| `⌘D`                                            | Turns Daily on or off. The query, kind scope and `⌘P` scope stay. The first row is selected, as with `⌘0`. Holding the key toggles once |
| Typing                                          | Searches only today's PDFs. `⌘D` widens the search to the library within the same scopes                                                |
| `⌘0` or `⌘T`                                    | Replaces Daily. Newest, Tabs and Daily share one token slot, and only one can be on                                                     |
| `⌘D` in Newest or Tabs                          | Replaces that view with Daily                                                                                                           |
| `⌘1`…`⌘6`, `⌘P`                                 | Narrow Daily further                                                                                                                    |
| Click the token, or Backspace on an empty query | Turns Daily off before it removes a scope                                                                                               |
| `⌥↑` / `⌥↓`                                     | Jump between NOW, LATER TODAY and EARLIER TODAY with an empty query                                                                     |
| Esc, Ctrl-Tab                                   | Hide the panel and remember Daily, like the other views                                                                                 |
| Ctrl-C                                          | Resets everything, including Daily                                                                                                      |

**Daily** groups PDFs by where the link appears, regardless of reading progress. Today
still means open tasks with unstruck links under open Pomodoros
(`decisions:today-is-read-from-the-ledger`). Keep the library's NOW section, pink pills
and `⌘N` unchanged.

### What counts

Under open and closed Pomodoros, count direct child bullets holding one Task Link after
Pomodoro markers are stripped. Include plain, embedded, aliased and struck links, even
to done or cancelled tasks. Skip prose, nested bullets, fences and frontmatter. Also
count live Snoozed rows (asleep or due). A PDF qualifies in either of two ways.

1. The linked task is the PDF's own reading task, or a chapter of that book.
2. For other tasks, follow one relation or dependency in either direction to a reading
   task. Count plain and labelled relations, even for reports that closed with the task.
   Exclude text mentions (`💬`). Stop at the reading task.

> [!decision] reports = no Drop rule 2 throughout, including its parsing, copy and
> tests. Bob sends only `reading_task` rows. Use a direct reading task in the JSON
> example and fixtures.

## Part 1: bob-cli

Bob decides membership and order. The app joins note paths and draws the rows
(`decisions:mac-capture-is-a-thin-client`). Add `daily_refs` to successful
`bob plan -f json` replies alongside `date` and `today_tasks`. Keep schema 3. When Bob
has a configured time zone, include its IANA name as `day_timezone` so the Mac can
expire the cache at Bob's midnight even while travelling.

```json
{
  "date": "2026-12-30",
  "day_timezone": "America/New_York",
  "daily_refs": [
    {
      "ref": "ref/chat/swarm_blocks_one_owner.md",
      "via": "relation",
      "place": "closed",
      "pomodoro": "BUILD",
      "time_range": "1535-1550",
      "wake_at": null,
      "ledger_line": 78,
      "task": {
        "path": "sase_bob.md",
        "block_id": "swarm-blocks",
        "title": "Swarms in SASE Blocks"
      }
    }
  ]
}
```

- `ref` and `task.path` are vault-relative Markdown paths. `ledger_line` is the
  one-based line of the link or snooze. `task` is the task it names, with a plain title
  stripped of fields, tags, agent links and wikilink markup. Rules 1 and 2 give `via`
  values `reading_task` and `relation` respectively.
- `pomodoro` and `time_range` (`HHMM-HHMM`) are null when absent. Only snoozed rows have
  a non-null `wake_at` (four digits such as `1900`). All times are Bob's wall time.
- **Order.** Show `open` in ledger order, then `snoozed` by wake time, then `closed` by
  descending start time, untimed last. Keep source order for ties and links within a
  session. Sort multiple PDFs on one link by `ref`.
- **One row per reference.** The first `place` wins. Within a place prefer
  `reading_task`, then the first occurrence. Use the winner's position and details
  together.
- Return `[]` for a missing daily note or no matches. Keep existing daily read errors.
  Skip dead, ambiguous or unreadable targets without changing `warnings`.

In `src/native/plan_budget/cli.rs`, build the extra fields only for JSON from the same
daily text as Today. Keep them on the CLI result, outside the `PlanReport` shared by
capture, reconcile and task-status hooks. Human output stays unchanged.

In `src/native/plan_budget/daily_refs.rs` use the existing readers.

- Get entries from `capture_pomodoros::scan`. In `capture_pomodoro_start`, use
  `prepare_session_scan` once per day and `session_links_from_scan` per entry. Reuse the
  `snooze::read` classification in `snoozed.rs` even without a Pomodoros section. Use
  `RowState::is_live()` to exclude blocked, ignored and history rows.
- Resolve paths with `VaultLinkResolver` and unique block IDs with `note_tasks::scan`.
  Resolve `[[#^id]]` in the note containing that link. Cache each touched note's text
  and scans for this pass. Avoid a second vault walk.
- Match `ref_tasks::parse_task_file_fact` candidates by task line. Resolve the raw
  target to a library note by path or unique reference stem, as in `ref_tasks/walk.rs`.
  Handle an in-note `^ref` with `ref_tasks::find_trackers` even without `#task`. Map
  `#chapter` through its book's `^prj` (`decisions:books-are-read-chapter-by-chapter`).
- Use the direct-child parsers in `task_relations` and `task_dependencies`. Follow LINKS
  and DEPENDS ON. For LINKED FROM and BLOCKS, verify the reading task's corresponding
  forward link back to the exact task. Generated lines can be stale
  (`decisions:task-block-anatomy`, `decisions:task-deps-are-depends-on-links`). A report
  filed by `bob ref create -R` appears via its asking task once reconcile adds the
  reverse link. Daily never runs reconcile or applies closing labels
  (`decisions:closed-after-links-close-the-waiting-task`,
  `decisions:question-reports-close-with-their-question`).

**Tests.** Cover the inclusion and exclusion rules above, a snooze-only day, a missing
note, same-note links, duplicate IDs, a dead link, `done/`, a frozen tracker and a
chapter. Check all four managed lines, stale reverse links, a mention, a two-step chain,
two reports on one task, and duplicates across places and both `via` values. Assert
unchanged Today and warnings, and no new fields in capture, reconcile or hook JSON.

**Docs.** Add a “Daily references” section and the JSON example to `docs/plan.md`.
Update the `bob plan` row in `docs/reference/json-outputs.md`. Read `docs.md` memory
first.

**Checks.** Run `sase tool run check` and `just docs-check`. Time `bob plan -f json` on
the real vault before and after. It took about 0.3 s. The median may grow by at most 50
ms.

## Part 2: bob-mac-capture

Open the linked repo with `/sase_repo` and follow its audited `AGENTS.md` read. Record
fixtures from the Part 1 build using a test vault.

### Data

- **Fix the version check first.** `BobRefsFetcher.plan()` currently requires schema 2,
  so it rejects today's schema 3 before Refs can use it. Accept exactly 2 and 3 for this
  call in one fetch. Both carry `today_tasks`. Keep all other schema checks intact.
- Decode `date`, `day_timezone` and `daily_refs` in `RefsPlanResponse`. Skip individual
  bad rows. Cache these optional fields with `RefsToday`, preserving old snapshots. Join
  `ref` to `RefItem.id` (note path). The catalog already filters for PDF paths.
- `RefsLibrary.runTodayPass` currently hides failures. Track plan status separately from
  library status. Only a successful live reply missing `daily_refs` means unsupported.
  An old cache leaves support unknown. Accept `[]` as empty. On failure keep today's
  saved rows if available, otherwise show the retry state below.
- On entry call `requestTodayForPanelOpen()` with its five-second limit. Show current
  cached rows immediately, otherwise show loading rows. If support is unknown, keep the
  previous view to restore on an unsupported reply. Switching away cancels the pending
  switch. Late replies must never turn Daily back on.
- Check `date` against the current day in Bob's zone (local by default) on show, entry
  and reply. At midnight while visible, clear expired rows and request a fresh plan.
  Discard a late reply from yesterday. Retry once, then show the retry state.

### List

- In `RefsRanker`, intersect Daily with kind and `⌘P` scopes before counting or
  searching. Browse shows only the three Daily groups in Bob's order, omitting empty
  groups. Search uses the library's single ranked list. Carry Daily details into both.
- One function in `RefsPanelModel` switches between library, Newest, Tabs and Daily, so
  two can never be on together. The view saved while Highlights' `⌘T` session is open
  must include Daily.
- Rebuild Daily when **either** the plan or the library changes, even if only the links,
  order or times changed. Defer joins during cards, writes or pending opens and apply
  them when safe. Keep existing reset rules on show. While Daily is visible, arrivals
  and scans cannot reset the view or select the newest PDF.
- Select the first match on entry, including after loading. On refresh keep the selected
  path. If it leaves, clear selection even through `⌘R` and later updates so Return
  cannot open a neighbour. Rename currently refreshes only the library. Update Daily
  from Bob's `to.path` too (`decisions:reference-renames-keep-identity`,
  `decisions:reference-ids-follow-file-stems`).
- Add `--daily` to `refs-rank`. Require `--plan` with Daily data, reject `--newest` with
  it and print note paths so equally titled PDFs can be checked.

### Look

- **Token.** Same accent capsule as Newest and Tabs, with `sun.max` and “Daily”.
  VoiceOver says “Daily filter. Activate to clear.”
- **Pill.** In Daily use the winning link for the row, inspector and VoiceOver. Open
  gets pink with the Pomodoro name, closed gets quiet grey, snoozed gets grey with a
  moon and wake time. Use NOW or EARLIER for unnamed sessions. Leave other views alone.
- **Caption.** In browse and search, replace the date phrase on a `relation` row with
  `for “<task title>”` before computing search highlight ranges.
- **Inspector.** Explain the link even in search. Examples include “Linked in READ,
  3:00–3:25 PM”, “For “Swarms in SASE Blocks” · BUILD, 3:35–3:50 PM” and “Snoozed until
  7:00 PM”. Omit missing times.
- **Footer.** Add `⌘D Daily` next to `⌘0 Newest`, in the two longest hint sets. While
  Daily is on, every set shows `⌘D Library`.
- The count, row height, header style and Reduce Motion behavior stay as they are.

| Nothing to show because                              | Message                                                                                                                   |
| ---------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| No PDFs today                                        | “No PDFs in today's daily note”, then “⌘D goes back to your library”                                                      |
| A scope hides them                                   | “No Chats in today's daily note”, or “Nothing from sase in today's daily note”                                            |
| The query misses                                     | “No daily PDFs match “swarm””, then “⌘D searches your library”                                                            |
| Bob could not be read and nothing is saved for today | “Couldn't read today's daily note · ⌘R to retry”                                                                          |
| Bob is too old                                       | `⌘D` keeps the current view and says “Daily needs a newer bob”, as `⌘P` does. Say it only after a reply without the field |

### Keeping the two ⌘D keys apart

Task `bob-cli-1au` gives Capture `⌘D` and adds **Edit → Duplicate Task…** with the same
key. Only one panel is visible at a time. The Edit menu works app-wide.

- Use the local monitor's key-window guard in `RefsPanel.swift`. Keep card routing
  first. In `RefsKeyRouter` match exactly Command, ignoring Caps Lock. Yield to marked
  text and keep `⌃D` scrolling. In `processKeyEvent` consume the toggle and its repeats
  before menu dispatch. Only the first press acts.
- Test `handleKeyDown` with Refs as the key window and with it hidden. Check the
  validated Edit menu has no enabled `⌘D` in Refs, even over a retained capture draft.
  When Duplicate is present, verify it still works in Capture. Fix its availability only
  if needed. Rebase before landing since both tasks edit `docs/keyboard.md`.

### Tests, docs and checks

- **Compatibility.** Test the fetcher with schema 2, schema 3 without Daily and schema 3
  with Daily. Move plan mismatch tests in `RefsFetchingTests` and `RefsLibraryTests` to
  schema 4. Check Today survives a bad Daily row or failed fetch.
- **Portable tests.** Old and new caches, all three groups, order, scopes, search,
  count, captions, explanations and every message.
- **Panel tests.** Replace the existing unbound `⌘D` assertion. Cover the key table,
  repeat, composition, each card, view switches and restore including Highlights, cold
  launch, midnight across zones, failure and retry, both reply orders, a plan-only
  change, deferred joins, scan, rename and selection loss. Keep Newest, Tabs and scope
  expectations apart from new hints.
- **Design tests.** Render Daily with all three sections, Daily with a scope and a
  query, and the empty state, in light and dark, at wide and narrow widths. Look at the
  CI images before landing. Check that long names and titles truncate cleanly.
- **Docs.** Update `docs/refs.md` (Daily, keys, data, updates and tuning),
  `docs/keyboard.md`, `docs/refs-inspector.md`, both plan version references in
  `docs/protocol.md` and the `refs-rank` usage in `docs/diagnostics.md`.
- Run `just portable-check` and `just docs-check`, and format only changed lines. Do the
  scratch Mac typecheck from `AGENTS.md`. Run `Scripts/macos-ci-check` before landing
  and `Scripts/macos-ci-check --landed` after every push, both through `/sase_monitor`.

> [!decision] ref_panel_glossary In `sase/memory/glossary/ref-panel.md`, after the
> sentence on `Command-0`, `Command-T` and `Command-P`, say that `Command-D` narrows the
> list to the PDFs behind the Task Links in today's daily note, closed Pomodoros
> included. Then run `sase memory init`.

## Done when

- Part 1 is on master, then Part 2, with both repos' checks green, including macOS CI on
  the landed files.
- Save `bob plan -f json` to a scratch file. Pipe `bob ref list -R all -A -f json` to
  `swift run refs-rank --daily --plan <file>` and compare the paths and order with that
  day's links under the chosen rule. Never write to Bryan's vault.
- The bead has its return, then is closed. The return tells Bryan to update `bob` and
  the app on the Mac, open Bob Refs and press `⌘D`.
