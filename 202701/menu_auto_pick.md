---
tier: tale
title: Show free percentages and the auto pick in the Mac menu
goal:
  The machine rows in Bob Mac Capture's menu show what percentage of each machine is
  free and mark the one that %sase:auto would pick right now, so the pick explains
  itself.
size: medium
proposed_by: bbugyi200.apollo.bob-cli-1bz--review
proposed_with: codex/gpt-6.3-astra
bead: bob-cli-1bz
create_time: 2027-01-01 18:07:14
status: wip
---

- **BEAD:**
  [bob-cli-1bz](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-1bz/README.md)

# Plan: Show free percentages and the auto pick in the Mac menu

This delivers task bead `bob-cli-1bz`.

## What you will see

Your screenshot, after this change:

```text
● athena   11 free    34%   21 of 32 in use
● apollo    7 free    35%   13 of 20 in use   (auto)
● hypnos    4 free   100%   0 of 4 in use     not automatic
Updated 52 seconds ago
```

The "Menu capacity mockup" (`file:explicit:c8c8f272423f1f1328364ae1`) shows it in light
and dark, with the three less common cases below. It was drawn on Linux, so the font
differs from the Mac's.

- **The percentage is the share that is free.** Among eligible machines with room for a
  whole agent, `%sase:auto` compares unrounded shares. Here apollo wins, 35% to 34%.
- **It sits in the same colored badge as the menu bar's count.** The color there already
  means "share free", and now the menu says the number behind it.
- **A solid `auto` capsule marks the pick.** It is black in light mode and white in
  dark, so it stands out without looking like another level of fullness.
- **A machine that auto skips says why.** Without `not automatic`, hypnos at 100% would
  make the pick look wrong.

| Case                                                           | What the rows say                                                                        |
| -------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| Less than one unit free                                        | `0 free` can still mean `15%` (0.75 of 5 free). Full or over shows `0%` on solid red     |
| Machines qualify but none fits a whole agent                   | `all full, shortest line` under the pick                                                 |
| An allowed machine's check failed but its number is still live | `last check failed` unless it is the fallback                                            |
| No allowed machine has a usable reading                        | `auto` on the fallback with `couldn't check capacity` underneath. A save can check again |
| Blocked, no answer or zero limit                               | No percentage                                                                            |
| Pacing is off, or every machine is kept out                    | Percentages where available, no `auto` capsule                                           |
| An older bob with the capacity command                         | Today's rows, unchanged                                                                  |

Opening the menu already asks for a fresh reading, so the mark can move to another row a
moment later. VoiceOver reads `apollo, 7 free, 35% free, 13 of 20 in use, auto`. The
icon's tooltip includes the same information when menu bar counts are enabled.

**Not included:** the menu bar icon, the capture panel's gauge (which shows the share in
use for the whole fleet), new columns in the `bob agents capacity` table, and choosing a
machine by clicking its row.

## Decisions this follows

- `decisions:capacity-glance-shows-room`: live views show room, so this is the
  percentage free and not the percentage in use. The free count stays first.
- `decisions:capacity-pacing-picks-at-capture`: the menu shows the likely pick. The save
  still picks again.
- `decisions:mac-capture-is-a-thin-client`: Bob works out the percentage, the pick, and
  the words. The app draws them and applies Bob's deadline.
- `decisions:bob-reads-capacity-from-the-gateway`: no new request, process, or timer.

No memory note becomes false, so none changes.

## Step 1: Bob sends what is missing (`bob-cli`)

Extend schema 1 of `bob agents capacity -f json`. Keep the existing `auto` fields.

| New field                    | Value                                                                                                                                                   |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `machines[].free_percent`    | Whole percent free, or `null` for blocked, stale or unavailable rows or an unusable limit                                                               |
| `machines[].auto_note`       | `not automatic` or `last check failed`. Omit when neither applies or pacing is off                                                                      |
| `machines[].stale.auto_note` | Carry over `not automatic` only. Otherwise omit it                                                                                                      |
| `auto.note`                  | `null` for `room`. Reuse `pick.detail(false)` for `queue` and `unchecked`                                                                               |
| `auto.stale_at`              | The picked row's `stale_at` for `room` and `queue`. For `unchecked`, always use report `now` plus three minutes, even if a cached number expires sooner |

Work in `src/native/agents/capacity/`.

- **`free_percent`** is `gauge::whole_percent(free.max(0.0), limit)`. Use the same
  function for the pick's summary after subtracting the draft's promised units. Keep
  ranking by the unrounded share.
- **`auto_note`** belongs in `project_report`. Pass the pacing flag from `cli.rs`
  separately since `auto` is absent when every machine is excluded. With pacing on,
  excluded rows get `not automatic`. Allowed, live, unblocked rows with `last_error` get
  `last check failed`. Drop the `pacing` argument from `render_text` and print
  `row.auto_note` in the existing suffix. Share the `not automatic` constant with
  `capture_complete/machines.rs`.
- **Tests** cover fractional room, full, over, idle, zero limit, blocked and stale.
  Check the pick and row agree at 12.5% (shown as 13%) and 99.7% (shown as 99%). Test
  both notes, including a failed check on an excluded row, and each pick reason's note
  and deadline. Update `capacity/tests.rs` and the exact comparisons in
  `tests/cli/agents_capacity.rs`. With pacing off, output must still omit auto.
- **Docs:** the field list, example and "Capacity pacing" section in `docs/agents.md`.

## Step 2: The app reads it (`bob-mac-capture`, `Sources/CaptureCore`)

Open the repo with `/sase_repo` and follow its `AGENTS.md`. Never build on the MacBook.

In `MachineCapacity.swift`:

- **`MachineCapacityFace`** decodes optional `freePercent` (an `Int` in 0…100) and
  `autoNote` independently. Ignore malformed fields and percentages on blocked or
  unknown faces. Bob's stale face preserves exclusions without matching English text.
- **`MachineCapacityReport`** tolerates missing or damaged `now` and `auto`. An older
  bob can already send `auto` without `stale_at`. Keep the rows and show no mark.
- **`MachineCapacityRow.auto`** is nil, `.picked(note:)`, or `.skipped(text)`.
  `rows(at:)` sets `.picked` on the machine the pick names while
  `report.now <= date < auto.stale_at`, even if a fallback's reading has expired.
  Otherwise use `.skipped` for the face's `auto_note`, or nil.
- **`nextExpiry`** includes the pick's deadline, so the store redraws on time even if
  Bob has gone quiet.
- **`spoken`** adds `35% free` after the headline, and `auto` plus its note, or the skip
  text, at the end.

Do not work out a percentage or a pick in Swift when Bob sends none.

## Step 3: The menu draws it (`MachineCapacityMenu.swift`)

The columns become dot, name, headline, percentage, detail, auto.

- **Percentage badge:** the menu bar badge's height (15), corner radius (4) and
  `ink.colors(dark:)`, with 11-point semibold monospaced digits and 5 points of padding.
  Every badge is as wide as the widest, with text aligned right so the `%` signs line
  up. Keep the badge's background: without it, the weakest light-mode color has a
  contrast of only about 3.3:1 on the gray glass in your screenshot, against 4.66:1 on
  the badge.
- **`auto` capsule:** 15 points high, 7 points of padding, 11-point semibold. `#1D1D1F`
  with white text in light mode, `#F2F2F2` with `#1D1D1F` text in dark.
- **Skip text:** 11 points, secondary color, in the same column as the capsule.
- **Notes under a row** become a list, one line each, because a picked row can have both
  its own note and the pick's.
- **An empty new column takes no width and no gap.** With an older bob the rows must
  measure exactly as they do today.
- Choose light or dark from `effectiveAppearance` while drawing, and redraw when it
  changes. Rows still take no clicks.

## Step 4: Fixtures, tests, and docs in the Mac repo

- **Fixtures** come straight from `bob agents capacity -r -f json`. Document
  `Scripts/generate-capacity-fixtures.sh` in the fixture README. Use `BOB_BIN`, fake
  gateways via `BOB_AGENTS_CURL`, fixed `BOB_NOW`, and temporary `BOB_CONFIG_FILE` and
  `XDG_STATE_HOME` per case. Reprint `three` and `states` with pacing off. Add `auto`
  (the screenshot), `auto-full`, `auto-failed` and `auto-offline`. For `auto-failed`,
  fetch successfully first, then fail athena's refresh in that cache.
- **`MachineCapacityTests`** cover missing or malformed fields, an old pick without a
  deadline, an unlisted pick, clock rollback and exact expiry. Test a fallback outliving
  a cached number, an exclusion surviving expiry, a failed-check note disappearing with
  its number and another row expiring before the winner.
- **`MachineCapacityMenuTests`** check titles, fit (including both notes on one row),
  the mark moving in place and unchanged columns without the new fields. Render all six
  fixtures in light and dark.
- **`MachineCapacityStoreTests`** verify the mark expires without Bob even when no
  reading has a deadline. **`StatusItemCapacityTests`:** the new tooltip and VoiceOver
  text.
- **Docs:** the rows in `docs/diagnostics.md` ("Machine capacity"), the older-bob row in
  `docs/protocol.md`, and one sentence in `docs/sase-recipes.md` ("Let Bob pick the
  machine") saying that the status menu marks the current pick.

## Checks before closing

Read `bob-cli-1bz` again first, in case Bryan added a note. Request capacity with
`sase role request worker` before builds, suites and other heavy checks. Run one heavy
compile at a time on a 16 GB host.

1. In `bob-cli`: the capacity and machine-menu tests, then `sase tool run check` and
   `just docs-check`.
2. In the Mac repo, on a Linux host with Swift (athena): `just portable-check` and
   `just docs-check`.
3. `Scripts/macos-ci-check` through `/sase_monitor`, which must pass before landing. It
   takes about an hour.
4. Look at the `capacity-menu-*` images in that run's `render-fixtures` artifact beside
   the mockup. Check that the `%` signs line up, badge text is centered top to bottom,
   the capsule is crisp, and nothing is cut off. Fix and rerun if anything is off.
5. Land `bob-cli` first. Either order is safe, but the menu shows nothing new until the
   Mac has both. After every Mac push, run `Scripts/macos-ci-check --landed` through
   `/sase_monitor`.
6. Record
   `sase bead return bob-cli-1bz -o done -s "<summary>" -v "<check>" -e <commit>`, then
   close the bead with a note of what was verified. Bryan's check: run
   `just install-all` from bob-cli on the Mac, click the `b`, and compare the `auto` row
   with the last line of `bob agents capacity`.
