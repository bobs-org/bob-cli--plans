---
tier: tale
title: Stop the GTD review footer from flickering during the task walk
goal:
  Answering a walk row moves the review footer once, straight to the next row, and no
  other status item blinks beside it.
size: medium
proposed_by: bbugyi200.athena.1mc
proposed_with: claude/opus
create_time: 2026-12-13 14:49:50
status: wip
---

# Stop the GTD review footer from flickering during the task walk

## Goal

Fix `^fix-performance-gtd-review` in Bryan's `bob.md`: "Fix performance issue / flicker
with footer during GTD review task walk!". When a walk row is answered, the footer must
move once, straight from the old row to the next one. All code changes are in the linked
repo `bob-plugins` (open it with `/sase_repo`; read its `AGENTS.md`).

## What the recording shows

`vid/20261213_143550.mp4` in the vault, read frame by frame. Bryan presses Ctrl+Enter on
a landed WIP row in `sase.md`:

| Time   | Footer                                                                                 |
| ------ | -------------------------------------------------------------------------------------- |
| 0.0 s  | `Review 1/25 · WIP 1/2 · confirmed yesterday · Alt+P set P1`                           |
| 2.13 s | Cursor lands on the next WIP row; the toast already says `Review 1/24`                 |
| 2.23 s | Footer drops to the off-walk panel: `Review 25 due · 20 commitments · ]] next · WIP 2` |
| 9.10 s | Footer finally reads `Review 1/24 · WIP 1/1 · …`                                       |

Separately, a `§ 6` item appears for about 0.1 s at 3.6, 5.2, 6.9, 8.9 and 10.6 s. Each
time it shoves the whole status bar about 40 px sideways and back.

So there are two defects: a wrong, stale review panel for about 7 s, and a foreign
status item that blinks.

## Root causes

Causes 1–4 were reproduced in Node against the current source with 734 notes and 6,606
tasks, about the size of the vault. Cause 5 is the visible 2.23 s frame. Cause 6 was
reproduced against `bob-articles/main.js`.

Commit `5e4ec4ca` (Dec 5) moved the freshness memo rebuild into background slices. The
footer paints from whatever memo exists, so it now depends on the slices finishing and
on being told when they do. Both can fail.

1. **The slice chain is dropped.** `freshnessMemoRunScheduledSlice` runs each slice
   through `burstRefreshRunLane("freshness-memo-slice", …, { bypass: true })`.
   `createBurstRefreshCoordinator().run` returns early when `flushedLanes` or
   `flushingLanes` already has the lane. The second slice in one flush is therefore
   swallowed, nothing reschedules it, and the job sits open. After a two-file burst the
   memo was still unpublished after 6 s (`sign 664/734`, no timer pending).
2. **Synchronous drains publish silently.** `freshnessMemoDrainToCurrent` publishes with
   `notifyLanes: false`. When any other lane calls `freshnessEnsureMemo()`, the memo
   becomes current, the slice job is cancelled, and the footer is never repainted.
3. **The repaint after a publish can be swallowed.** If `freshness-status-bar` already
   ran in the current flush, the same dedupe drops the paint requested by the publish.
   The `freshness-marks` lane has the same problem.
4. **Steady writes starve the rebuild.** Every `modify` event bumps
   `freshnessNoteCacheGen`, and `freshnessMemoFoldJob` restarts signing at note 0. With
   a write every 150 ms or less, nothing published in 5 s.
5. **The footer trusts a memo it can tell is behind.** Even with a healthy rebuild, the
   Tasks cache trails the editor by the save and reparse time.
   `freshnessMatchQueueCursor` returns `null` as soon as the cursor line holds an entry
   with different text. The next row slides up onto the answered row's old line, so this
   happens on exactly the row the walk just landed on.
6. **`bob-articles` paints its section item for background tabs.**
   `articleObserveLookUpdate` calls `articleRefreshStatusBar(view)` for whichever
   CodeMirror view updated. The prose note `sase_blog_contents` was open in another tab,
   so each background refresh painted its `§ 6` over `sase.md`, and the next update of
   the active editor cleared it.

## Design

Causes 1–4 are fixed at the source, so the memo is prompt and the footer always hears
about it. Cause 5 is fixed by projecting answers nav already knows about onto the memo,
so the first paint after a landing is already the final one. Simply returning to a
synchronous rebuild on every footer paint was rejected: it restores the long task that
`5e4ec4ca` removed, and it would still show stale numbers until Tasks reparses the file.

### 1. Coordinator: continuations and fresh facts

`plugins/bob-ledger-tools/src/169-plugin-burst-refresh.js`

- Add `run` option `continuation: true`: run the work immediately, with no dedupe and no
  change to `flushedLanes`, `flushingLanes`, `queued` or `slices`. It means "next step
  of one job", never "repeat of finished work". Keep going through `run()` so the
  profiler's lane trace still sees every slice.
- Add option `freshFacts: true`: forget that the lane already ran in this flush, then
  queue or run it normally. Pass it through `burstRefreshScheduleLane`, including on the
  delayed-timer path.
- All other lanes keep today's once-per-flush behavior.

### 2. Memo: always finishes, always announces

`plugins/bob-ledger-tools/src/227-plugin-freshness-memo-slice.js`

- Run slices with `{ continuation: true }` instead of `{ bypass: true }`.
- Replace the `notifyLanes` branch with one `freshnessAnnounceMemo()` called by every
  publication, background or synchronous. It coalesces into a single zero-delay timer,
  then paints the footer through
  `burstRefreshRunLane("freshness-status-bar", …, { continuation: true })` and schedules
  the marks refresh with `freshFacts: true`. The paint runs in its own macrotask, never
  inside the caller of `freshnessEnsureMemo()`. Clear the timer on unload.
- Add a staleness deadline, `FRESHNESS_MEMO_MAX_STALE_MS = 1000`. Record when the memo
  first fell behind, clear that on publish, and when a slice runs past the deadline
  finish with `freshnessMemoDrainToCurrent()`. A clean drain measured 35–70 ms on
  athena, and this caps it at about one per second during a sustained write stream.

A scratch prototype of section 1 and the first two bullets published in 180–260 ms in
every burst scenario that used to hang, and the footer repainted in both silent cases.
Of 162 existing tests in the five related files, one failed: the slicing test that
asserts `bypass === true`. Update it to assert `continuation === true`.

### 3. Nav: publish recent answers

`plugins/bob-navigation-hotkeys/src/536-plugin-review-advance.js`

- `addReviewAnsweredKeys` is the single funnel for answers. Store the time
  (`reviewAdvanceNow()`) next to each key and its pre-answer text.
- Bump `reviewWalk` to v3 with an additive, read-only, never-throwing `answers()`. It
  returns frozen `{ day, inFlight, refs: [{ key, text, at }] }`, omitting refs with no
  text. `inFlight` is true while the _gesture_ lock is held: from capture until
  `settleReviewWalkLock`, or until the lock expires (3 s at most). It is false during
  the 350 ms settle window, so track which kind of lock is held.
- `capture` and `continue` do not change. `task-status-cycler` checks `version >= 2`.

### 4. Footer: project answers, hold while in flight

`plugins/bob-ledger-tools/src/120-freshness-footer.js`, `110-freshness-queue.js`,
`240-plugin-freshness-status.js`

- Add a pure `freshnessProjectAnswered(memo, refs, options)`. It drops queue entries
  whose key **and** `originalMarkdown` both equal an answered ref, then renumbers rank,
  tier and stage positions and lowers `walk`, `byTier` and the per-tier due counts.
  Share the numbering pass with `freshnessQueue` instead of copying it. Return the same
  memo object when nothing matches, and never mutate the memo.
- Use the projected memo for both the `s` panel and the `s` attention mark, so the two
  cannot disagree. Leave the `✓ … today` meter to the real memo.
- Projection must end by itself, so Undo works:
  - once a memo no longer contains the ref's key and text, that ref is settled for good;
  - an unsettled ref expires 10 s after `at`.
- While `answers().inFlight` is true, an `s` panel paint keeps the current view and
  re-arms the existing 50 ms context timer. This covers the gap between the write and
  the landing.
- In `freshnessMatchQueueCursor`, a text mismatch on the cursor's line falls through to
  the existing unique-text match instead of returning `null`. Duplicate text and
  duplicate block IDs still return `null`.
- With an older nav (no `answers`), skip projection and holding.

### 5. Section item follows the active note only

`plugins/bob-articles/src/035-plugin-look.js`

- Make `articleRefreshStatusBar` derive everything from the active Markdown view. Calls
  made for any other view leave the item alone, including late outline and stale-hint
  results for a background tab. With the same note open in two panes, use the active
  pane's cursor.
- `articleObserveLookUpdate` still tracks composing and stale hints for background
  views, but only the active editor's update may paint or clear the item.
- Skip the DOM write when text, title and visibility are unchanged.
- The existing `file-open` / `active-leaf-change` / `layout-change` refresh already
  handles switching notes; keep it.

## Tests

Extend the existing files, so the explicit lists in `package.json` need no new entries.
Write the failing case first for each cause.

- `test-ledger-tools-burst-refresh.cjs`: repeated continuations in one flush all run and
  consume no queued lane; `freshFacts` re-runs a flushed lane exactly once; plain lanes
  are still deduped.
- `test-ledger-tools-freshness-slicing.cjs`: a sliced rebuild finishes while a
  multi-lane flush runs; an open job always has a slice scheduled; a synchronous ensure
  by another lane repaints the footer once; a publish after the footer lane already ran
  still repaints; a write every 50 ms publishes by the deadline; unload clears the
  announce timer.
- `test-ledger-tools-freshness-footer.cjs`: projection gives the same view as a real
  rebuild without the answered row (first, middle and last row of a tier, last row of
  the walk, staged PRE rows); settle, 10 s expiry, and undo before and after settling;
  the shifted-line match; duplicates still return `null`; hold and release around
  `inFlight`.
- `test-ledger-tools-walker-footer.cjs`: the `s` mark and panel agree under projection;
  older nav falls back cleanly.
- `test-navigation-review-advance.cjs` (two assertions pin version 2 and need updating):
  `answers()` shape, freezing, day rollover, and `inFlight` across capture, record,
  settle, refusal and lock expiry.
- `test-bob-articles.cjs`: a background prose update never touches the item; a late
  outline for a background tab never paints; active prose still follows the cursor;
  switching notes sets and clears it; unchanged paints write nothing.

### Real Obsidian

Extend `scripts/obsidian-walker-footer-e2e.cjs`, which passes on athena in about 25 s
with `xvfb-run -a node --experimental-websocket`. Seed `task-status-cycler` and
`bob-articles` too, two due WIP rows in a project note, and a numbered prose note open
in a background tab. Record every footer and section-item change with a
`MutationObserver`, then answer a landed row with Ctrl+Enter, and another with
Ctrl+Alt+F, while a second note is being written. Assert:

- the due text goes directly from `Review 1/N` to `Review 1/N-1`, never through `N due`;
- no repaint follows when Tasks catches up, unless a count really changed;
- the section item stays hidden the whole time the project note is active.

Confirm this scenario fails on the unmodified source before relying on it.

## Docs

- `docs/develop/plugin-apis.md`: `reviewWalk` v3 and `answers()`.
- `docs/bob-ledger-tools.md`, walker-footer paragraph: the footer advances with the
  landing, before Tasks reparses the note.
- `docs/bob-articles.md`: the section item describes the active note only.
- Regenerate the inventory with `npm run docs:gen`.

No `bob-cli` contract changes: queue order, counts and attention rules stay as they are
in `docs/freshness.md` and `docs/walks.md`.

## Finish

1. Run `npm ci`, then `npm run build`, `npm test`, `npm run validate` and
   `npm run docs:check`. `test:perf` guards one queued run per burst lane per release;
   if `freshFacts` trips it, fix the extra run rather than loosening the budget.
2. Bump the three plugin manifests following the repo's convention.
3. Run `bob plugins sync` and follow `AGENTS.md` if it refuses an overwrite. Never pass
   `-F`.
4. Leave `^fix-performance-gtd-review` open for Bryan to check on the Mac and close. In
   the final message, tell them to reload Obsidian first.

## Governing decisions

- `decisions:answering-advances-the-walk` — nav still owns when the walk advances; the
  footer only reads what nav recorded.
- `decisions:review-attention-follows-the-walk` — the `s` mark still means "`]s` has a
  row to land on", now computed from the projected queue.
- `decisions:review-walk-is-tiered` — tier order and membership are untouched.

## Out of scope

- The `w`, `n` and `b` panels, beyond repainting promptly after a memo publish.
- The roughly 0.5 s between the key press and the note changing, and the further 0.5 s
  until the landing. Those belong to the close gesture, not the footer.
