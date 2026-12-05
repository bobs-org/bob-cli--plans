---
tier: tale
title: Fix stale and broken Gap Note pills in the Obsidian Gaps section
goal:
  Every Gaps row in a daily note paints its own current extent (including the live open
  tail) or none at all, never another row's pill or a stuck raw pin.
size: medium
decisions:
  revalidate:
    ask:
      When the Gaps section is on screen but the Day Strip is not, should the section
      refresh the shared stats cache?
    choices:
      self_refresh:
        Visible Gaps rows join the strip's debounced refresh; pills catch up seconds
        after an edit
      strip_only:
        Stay spawn-free; stale rows stay plain until the Day Strip next refreshes
    default: self_refresh
    why:
      The strip sits at the top of the note and Gaps at the bottom; they are rarely on
      screen together
    answer: self_refresh
  stale_scope:
    ask:
      When the note's Gaps pins no longer match bob's cached join, should only the
      affected gaps lose their pills?
    choices:
      gap:
        Only gaps whose pins changed go plain; other rows keep their pills while you
        type
      section:
        Every pill, ghost row, and the summary hide until fresh data; the section
        flickers per new note
    default: gap
    why: One new note changes the geometry of only the gap it lands in
    answer: gap
proposed_by: bbugyi200.athena.1k8
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-05 10:52:39
status: wip
---

# Fix stale and broken Gap Note pills in the Obsidian `## Gaps` section

Vault task: `^fix-stale-broken-gap-notes` in `~/bob/bob.md`. Its before and after
screenshots show today's daily note in Live Preview. The before shot was taken at about
10:39:

1. Row `06:25 Post-GTD dilly dallying` showed the pill `08:45–09:05 · 20m`, which
   belongs to the `0845` row three lines below.
2. Row `**0935** Chill in bathroom and eat muffins` showed raw bold `0935` instead of
   the quiet `09:35` pin, and it had no pill.
3. Row `10:10 I have no idea…` had no pill. It still had none after a refresh, while
   every other row recovered.

The fix lives in the linked **bob-plugins** repo, plugin `bob-ledger-tools`. Open it
with `/sase_repo` (`sase repo open bob-plugins -r "<why>"`) and read its `AGENTS.md`.
bob-cli needs no code change: its `day_span` JSON already carries everything the fix
needs.

Governing decisions:

- `decisions:gap-notes-are-pin-keyed-annotations`: the pin is a note's identity, joined
  at read time.
- `decisions:gap-notes-follow-their-stretch`: an open-tail stretch ends at now.
- `decisions:gap-time-is-read-from-the-ledger`: clients may advance only the live edge
  to now and may not recompute interval math. So this plan never derives geometry
  locally. It only hides geometry it can no longer trust and asks bob again.

## Root causes (verified)

All paths are under `plugins/bob-ledger-tools/src/` unless stated otherwise.

**A. The join data goes stale and nothing refreshes it.** The Gaps paint
(`278e-plugin-gap-section-paint.js` for Live Preview, `278f-…-reading.js` for Reading)
only _peeks_ the Day Strip's stats cache (`gapSectionDayReport`). Only the Day Strip
fetches, and `dayStripCheck` in `239-plugin-day-strip-registry.js` returns early when
`dayStripRecordIsShown(record)` is false. That is whenever the `bob-plan` strip at the
top of the note is scrolled out of view. The Gaps paint is also not subscribed to
`statsOnCacheUpdate`. Only a Day Strip settle (`dayStripSettled` →
`scheduleSnoozeMarksRefresh`) repaints it.

Evidence: in vault commit `5cd9bb1b5` (09:35), `**0845**` was on line 77. In the
screenshot, `**0625**` is on line 77, because three lines were added above the section
later. The cache was about an hour old.

**B. Rows are matched by line number before pin.** `gapSectionLocateNote`
(`278d-plugin-gap-section-model.js`) first matches a row to a join note by
`row.line === note.line`. With stale data, row `0625` on line 77 matched bob's old
`0845` note on line 77 and painted `08:45–09:05 · 20m`. The other rows fell through to
the `(pin, text)` fallback and looked correct. The fallback also requires exact text, so
editing a note's text drops its pill.

**C. Per-line incremental updates keep pills from before the edit.**
`createGapSectionPaintExtension` runs the shared `updateTaskMarkDecorations` driver
(`265b-task-marks-incremental.js`). On a document change it rebuilds only the changed
lines and maps every other decoration through the change. But each row's paint depends
on the whole section: sibling pins and the join. An edit to one row (or a disk write by
`bob gaps note` or the card) leaves other rows wearing paint that no longer applies.

**D. Moving the caret never repaints (open bead `bob-cli-tl`).**
`gapSectionPaintShouldRebuild` ignores `update.selectionSet`. The builder skips the pin
widget on the caret line, so after typing `- **0935** …` and moving away, the row kept
its raw source.

**E. Open-tail notes are never painted.** At 10:39 the `1010` note sat on today's live
open tail. bob reports it under `day_span.live.notes`; check it with
`BOB_NOW=2026-12-05T10:39:00 bob gaps -f json`, which gives
`live.notes[0] = {at: "10:10", start: "10:10", end: "10:39", minutes: 29, …}`. Both
surfaces pass only `ribbon.segments` (closed gaps) to `gapSectionLocateNote`, so a
live-tail note always paints plain. `dayRibbonBuild` already decodes
`ribbon.live.notes`.

**F. View tracking is dead code.** `gapSectionPaintViews` is set to `null`, never to a
`Set`. The ViewPlugin never stores `this.view`, so `destroy` never removes it.

## Changes

### 1. One shared section paint model (`278d`, Live Preview and Reading)

Add one pure model function, for example
`gapSectionPaintModel({rows, ribbon, decoded, nowMinute})`, that both surfaces call in
place of their per-row `gapSectionLocateNote` + `gapSectionRowPaint` loops. It returns:

- the paint for each row, keyed by row line;
- the ghosts to draw;
- the heading summary, or none;
- whether any live-edge pill was painted.

Keep each hand-edited fragment at or under 1000 lines. If `278d` outgrows that, put the
new code in a new fragment (for example `278d1-plugin-gap-section-paint-model.js`)
listed in `src/fragments.json` right after `278d`. Export any new helpers the way
`394-gap-section-exports.js` exports the existing ones, so tests can reach them.

**Pin-keyed locate.** A note row's identity is its canonical colon pin
(`gapSectionColonPin`). Locate looks up attached notes in `segments[].notes`, then in
`ribbon.live.notes`, then in `decoded.covered`, then in `decoded.outside`, all by `at`.
Text never decides a match.

Among rows that share a pin, only the first in file order is matched; later ones already
paint muted `duplicate pin`. A row's line is never a match key on its own, so drop the
line-first branch.

**Open-tail pills.** A row attached through `live.notes` paints the `noted` tone:

- The live-edge note is the one whose `end` equals bob's as-of minute
  (`live.since + live.minutes`). Its pill reads `HH:MM–now · <minutes>`. The minutes are
  bob's `minutes` plus the whole minutes elapsed since bob's `as_of`
  (`dayRibbonAsOfMinute`), never less than bob's value. It renders through
  `gapSectionFormatMinutes`. This matches the `10:10–now` end that `bob gaps` and its
  JSON receipts already print.
- Any earlier live note (a pin followed by another pin in the open tail) paints its
  fixed `start–end · minutes` like a closed-gap note.
- Past days never have live notes.

**Stale guard.**

This is the default `stale_scope = gap` behavior; the callout after this list covers
`section`.

- _Doc pins_: every canonical pin of a `kind: "note"` row in every parsed section.
- _bob pins_: every `at` in `segments[].notes`, `live.notes`, `decoded.covered`, and
  `decoded.outside`.
- Each pin in the symmetric difference marks a _stale gap_: the closed gap segment
  (`start <= pin < end`) or the live tail (`pin >= live.since`) that contains it. For a
  pin bob knows but the document lost, that is the segment or live tail whose notes
  carried it.
- A pin that falls in no gap marks nothing. Its row just paints `plain` until bob
  classifies it.
- In a stale gap:
  - every row located there paints `plain` (ring plus quiet pin, no pill);
  - that gap's ghost row is suppressed;
  - the open-tail hint is suppressed if the stale gap is the live tail.
- Whenever the difference is non-empty, the heading summary chip is suppressed (its
  counts are stale). Covered and outside labels stay, because their state does not
  depend on sibling pins.
- Text-only edits never trigger the guard.

> [!decision] stale_scope = section Any non-empty difference suppresses every pill,
> every ghost row, and the heading summary for the whole section. Rows still paint
> rings, pins, and muted diagnostics.

**Cold cache.** With no join (cold cache or an older bob), paint stays structural, as
today.

### 2. Live Preview update path (`278e`)

- Initialize `gapSectionPaintViews` as a `Set` in `setupGapSectionPaint`. Store
  `this.view = view` in the ViewPlugin constructor so `destroy` can remove it. On each
  build, record on the plugin instance:
  - the note date;
  - the set of painted Gaps row line numbers;
  - whether any painted row or ghost was in the viewport;
  - whether a live-edge pill was painted.
- **Document changes rebuild in full.** On `update.docChanged`, call
  `plugin.buildGapSectionDecorations(view)` directly instead of the incremental driver.
  The builder already reads and parses the whole note on every update, so the driver
  saved no work. It only let unchanged rows keep stale pills. Viewport-only changes and
  refresh effects can keep using the driver or rebuild in full; choose whichever is
  simpler, since the section is small.
- **Caret boundary (closes bead `bob-cli-tl`).** `gapSectionPaintShouldRebuild` also
  returns true for a selection-only update when the old or new main caret line is in the
  last build's painted row-line set. That update rebuilds in full. Any other
  selection-only update keeps the decoration set without reading the source. This is the
  bounded selection-reveal pattern the record sheet uses
  (`recordSheetSelectionNeedsRebuild` in `242k-plugin-record-sheet.js`).
- Build the decorations from the shared model (change 1), passing the current local
  minute as `nowMinute`.

### 3. Reading paint (`278f`)

Replace the per-row locate and paint calls in the sweep with the shared model, passing
the same ribbon (including `live`) and the current minute. Ghost and heading-chip
handling follow the model's output. Record the swept note's date and whether a live-edge
pill was painted, so the refresh fan-out in change 4 can reach it.

### 4. Freshness: subscribe, revalidate, tick

This is the default `revalidate = self_refresh` behavior; the callout after this list
covers `strip_only`.

- **Subscribe.** Register one `statsOnCacheUpdate` listener for the Gaps paint, next to
  the Day Strip's subscription. When the updated key is the request key that any tracked
  Gaps view (Live Preview or Reading) reads for its date, schedule one coalesced Gaps
  repaint: `refreshGapSectionEditors` plus `refreshGapSectionReadingViews`. Use a
  dedicated short timer like `scheduleSnoozeMarksRefresh`'s 16 ms one, so a cache store
  does not refresh every snooze surface. Keep `applySnoozeMarksRefresh` calling the Gaps
  refresh as it does now.
- **Factor the request.** Move the request selection out of `gapSectionDayReport` (the
  `dayStripRequestFor` + `statsRequestFor` resolution) into a helper. The peek and the
  revalidation must then resolve the identical key.
- **Revalidate.** Add `gapSectionCheckAll()`. Run it at the end of `dayStripCheckAll` so
  it rides the same triggers: the 2 s quiet window after `metadataCache` changes,
  `active-leaf-change`, and show and rollover rechecks. Also schedule it through the
  existing debounced `dayStripScheduleRecheck` when a build paints visible Gaps rows on
  a missing or dirty entry. A decoration build never spawns. For each tracked Gaps view
  whose rows were in the viewport, on a shown tab, for today or a past day (skip future
  days), with `dayStripCanSpawn()` true:
  - If the entry is missing, or `statsCacheEntryIsDirty(entry, now, gen)` and its age is
    at least `DAY_STRIP_TODAY_MIN_AGE_MS` (today) or `DAY_STRIP_PAST_MIN_AGE_MS` (past),
    fetch through the shared single-flight queue (`apiStatsFetch(options)`). Several
    views and a visible Day Strip on the same key must cause exactly one spawn.
  - If the entry is dirty but younger than the minimum age, arm one coalesced follow-up
    check for when it comes of age. Today a recheck skipped for age is never retried
    until the next vault event.

  Never fetch per keystroke.

- **Tick the live edge.** While any tracked Gaps view painted a live-edge pill,
  subscribe to the shared minute ticker (`subscribeMinuteTick("gap-section-live", …)`)
  and schedule the Gaps repaint on each tick. Unsubscribe when no view paints one, and
  on unload.

> [!decision] revalidate = strip_only Skip the revalidation bullet and the min-age
> follow-up. Still subscribe to cache updates and tick the live edge. The stale guard in
> change 1 is then the only protection until the Day Strip next refreshes.

### 5. Tests (`scripts/test-ledger-tools-gap-section.cjs`; it is already in `test:unit`)

Replace the existing "locate prefers the source line" test with pin-keyed cases, and
add:

1. **Screenshot regression.** The 09:35-era join has `0625`, `0655`, `0725`, and `0845`
   on lines 74–77. The document has the same rows on lines 77–80, plus `0935` (line 81)
   and `1010` (line 82). Assert the following:
   - row `0625` never paints `08:45–09:05`;
   - each of the four known rows paints its own extent;
   - rows `0935` and `1010` paint `plain` with their quiet pins.
2. **Stale guard.**
   - An unknown pin inside a known gap makes that gap's rows plain, suppresses its
     ghost, and suppresses the summary, while other gaps keep their pills.
   - A removed pin makes its old gap stale.
   - A text-only edit changes nothing.
   - A pin outside every gap marks no gap.
   - Under `section`, also show that any difference strips the whole section.
3. **Open tail.** A live note paints `10:10–now · 29m` at bob's as-of minute and `· 32m`
   three minutes later. An earlier live note keeps its fixed extent. Past days paint no
   live pill.
4. **Update gate.**
   - A selection-only update onto or off a painted row rebuilds and toggles the pin
     widget.
   - A selection-only update elsewhere returns the same decoration set without
     rebuilding.
   - A document change that inserts a row above existing rows leaves no pill on a row
     whose pin differs from the pill's note.

   Use the real-CodeMirror pattern in
   `scripts/test-ledger-tools-daily-context-incremental.cjs` or
   `scripts/test-editor-update-cpu-performance.cjs` where the fake view is not enough.

5. **Freshness** (with stubbed cache, clock, and fetch):
   - A visible Gaps view with a dirty entry and a hidden Day Strip causes exactly one
     `apiStatsFetch` after the recheck.
   - A clean entry, a future day, or `dayStripCanSpawn() === false` causes none.
   - A dirty entry younger than the minimum age arms one follow-up that fetches once it
     comes of age.
   - A cache update for the view's key schedules one Gaps repaint; another key schedules
     none.
   - The minute subscription exists only while a live-edge pill is painted.
6. **Reading parity.** The Reading sweep paints the same tones and pills as Live Preview
   for case 1 and case 3.

### 6. Docs

- `docs/bob-ledger-tools.md`, section "Gaps section paint": replace "`(pin, text)`
  fallback" with pin-keyed matching. Add:
  - open-tail pills `HH:MM–now · Nm`, advancing each minute;
  - stale-pin rows painting plain until bob confirms;
  - the section refreshing the shared Day Strip cache when it is on screen (debounced,
    never per keystroke), under the default `self_refresh`.
- `docs/develop/editor-performance.md`, row for `278e`: set triggers to
  `D/V/S(boundary)/E/M`. Say that document edits rebuild the small section in full and
  that selection rebuilds only when crossing a painted row. Drop "tracked by
  `bob-cli-tl`".

## Verification

In bob-plugins:

1. `npm ci` if `node_modules` is missing or stale.
2. `npm run build` (never hand-edit the generated `main.js`).
3. `npm run build:check`.
4. `npm test`.
5. `npm run docs:check`.
6. `bob plugins sync`. Follow the repo `AGENTS.md` if sync refuses an overwrite. Never
   pass `-F` on your own.

Check against the real vault, read-only:

- `bob gaps -f json` and `BOB_NOW=2026-12-05T10:39:00 bob gaps -f json` must show the
  `live.notes` shape the open-tail pill reads.
- Feed today's `~/bob/2026/20261205.md` and that JSON through the new model in a scratch
  node script. Do not commit the script. Confirm that every row's pill matches the
  `bob gaps` list.

Do not edit the vault, the daily note, or `~/bob/bob.md`; Bryan closes the vault task
himself.

## Bead bookkeeping

This plan absorbs task bead `bob-cli-tl` (root cause D). After the bob-plugins tests
pass and `bob plugins sync` succeeds, close it:

```bash
sase bead close bob-cli-tl --note "<what you verified>"
```

The note should name the selection-boundary rebuild and the new test.
