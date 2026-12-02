---
tier: tale
size: medium
title:
  Finish landing bob-cli-s9.14.1 (plan-block repaint, focus catch-up, real midnight
  regression, closeout)
goal:
  Freshness-driven live refreshes repaint plan blocks again, focusing a current window
  no longer runs a full minute tick, the midnight catch-up regression drives the real
  subscribers, and epic bob-cli-s9.14.1 and its parent phase bob-cli-s9.14 are closed
  with verified notes.
proposed_by: bbugyi200.athena.bob-cli-s9.14.1.land
proposed_with: claude/opus
bead: bob-cli-s9.14.1
status: done
---

- **PARENT:**
  [202612/plugin_background.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/plugin_background.md)
- **BEAD:**
  [bob-cli-s9.14.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-s9/bob-cli-s9.14.1.md)
- **AGENTS:**
  - [bbugyi200.athena.bob-cli-s9.14.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.14.1.land.md)
- **COMMITS:**
  - [cc25d83](https://github.com/bobs-org/bob-plugins/commit/cc25d8315cdd22ea48503fb2da26bdff72603f37)
    — fix(bob-ledger-tools): repaint plan blocks and catch up midnight ticks

# Finish landing epic bob-cli-s9.14.1

The land agent for epic `bob-cli-s9.14.1` (Reduce plugin startup and background work,
`plan:202612/plugin_background.md`) checked all seven closed phases against the source
and the phase commits. Three gaps remain, and this epic caused all three. Fix them in
the configured `bob-plugins` repository, rerun the gates, deploy, and then finish the
landing: close the epic, close its parent phase `bob-cli-s9.14`, and mark the epic plan
done. Nothing resumes this landing after you finish, so the closeout below is part of
this tale and runs in the same turn as the code.

Open `bob-plugins` through `/sase_repo` (`sase repo open bob-plugins -r "<why>"`) and
use only the path it prints. Read its `AGENTS.md`. Edit `src/` fragments, never the
generated `main.js`. Run `npm run build` to regenerate, and keep each hand-edited
fragment at or below 1,000 lines. If `node_modules` is missing, run `npm install` first;
the `@codemirror/*` dev dependencies are already declared.

## Governing decisions

- `decisions:today-is-read-from-the-ledger`: Today is a read-time judgment of the
  current daily ledger. The focus fix below must not freeze yesterday's Today across
  midnight. A focus after a local-day change still catches up immediately.
- `decisions:ready-is-freshness-gated`: plan blocks gate READY through the freshness
  review predicate (`paintPlanBlock` calls `freshnessReviewPredicate`). A freshness
  review change must repaint plan blocks, which is why fix 1 restores that repaint.

No CLI/JSON contract, plugin API version, memory note, or Mac Capture change is
involved. Never edit bob-cli `Cargo.toml` versions or `CHANGELOG.md`.

## Fix 1: the live-widget fan-out repaints plan blocks again

Root cause: commit `ad97cd12` (phase `.6` burst-refresh) narrowed `scheduleReadyRefresh`
in `plugins/bob-ledger-tools/src/180-plugin-plan-and-ready.js`. Before, its 150 ms timer
ran `refreshReadyBadges`, `refreshDashboardLaneBadges`, and `rerenderPlanBlocks`. Now it
runs only `refreshReadyBadges`. `scheduleLiveWidgetRefresh`
(`src/220-plugin-heading-and-review.js`) relied on that timer to repaint plan blocks.
Paths that reach plan blocks only through the fan-out now leave them stale. Those are
the freshness memo review change and the midnight `refreshFreshnessForRollover` in
`src/230-plugin-freshness-api.js`. The land agent reproduced the regression with
`planBlockViews` holding one view and every other `schedule*` stubbed. After
`scheduleLiveWidgetRefresh()` and draining the timers, `paintPlanBlock` ran once on the
pre-burst bundle (the `ad97cd12` tree, whose `main.js` was not yet regenerated) and zero
times on `a6fad5cd`.

Change: in `scheduleLiveWidgetRefresh`, replace the separate
`scheduleReadyRefresh(options)` and `scheduleDashboardLaneRefresh(options)` calls with
one `schedulePlanBlockRerender(options)` call. That method already schedules the
`plan-block-rerender` lane plus the ready and lane-badge lanes, and it forwards
`options`, including `{ bypass: true }`. Keep each lane's single-timer and
burst-coordinator deduplication intact, so one fan-out produces at most one plan-block
paint per lane release.

Tests: extend `scripts/test-ledger-tools-burst-refresh.cjs` or the closest ledger-tools
harness test with exact paint counts:

- Outside a burst, `scheduleLiveWidgetRefresh()` paints each registered plan block once
  after the timers drain.
- During an active burst it paints nothing until quiet release, then paints once.
- `scheduleLiveWidgetRefresh({ bypass: true })` during a burst paints once immediately
  and not again on release.
- `refreshFreshnessForRollover` with a new date repaints plan blocks.

If existing per-lane count assertions move because the fan-out now schedules the
plan-block lane, update them to the new exact counts. Do not loosen them.

## Fix 2: focus while already current is not a minute catch-up

Root cause: in `plugins/bob-ledger-tools/src/165-minute-ticker.js`,
`minuteTickerHandleRestore("focus")` runs a full tick of every subscriber whenever more
than 1 s (`MINUTE_TICKER_RESTORE_DEDUP_MS`) has passed since the last tick. Before this
epic, a focus only ran the cheap `revalidateTodayCache` and `revalidateSnoozedCache`.
Now every alt-tab into a visible Obsidian window repaints the ready and lane badges,
review chips, collection chips, gcal paint, and the rollover subscribers. The epic plan
says "Repeated focus while already current is not another catch-up." Two smaller
deviations sit beside it:

- `minuteTickerWasHidden` is maintained but never read.
- A regular interval firing at the instant of a restoration is not coalesced. The test
  comment in `scripts/test-ledger-tools-minute-ticker.cjs` admits this. The plan
  requires coalescing visibility, focus, and "the regular timer firing at that instant".

Change:

- A restore-reason tick (`visibility`, `focus`, `restore`) runs a catch-up only when at
  least one of these holds:
  - the document was hidden since the last tick (`minuteTickerWasHidden`);
  - no tick has run yet;
  - the last tick is overdue (`now - lastTick >= MINUTE_TICK_MS`), which covers suspend
    or resume without a visibility change;
  - the local calendar day differs from the last tick's day, which preserves the
    immediate midnight Today catch-up that the old focus handler gave.
- Otherwise the restore returns `false` without calling subscribers and still ensures
  the timer.
- Keep the 1 s dedup so a visibility-plus-focus pair is one catch-up.
- A restoration catch-up that runs restarts the interval (clear, then ensure), so the
  next tick lands one minute later.
- An `interval` tick within the dedup window of a restoration tick is skipped.

Tests in `scripts/test-ledger-tools-minute-ticker.cjs`:

- Rewrite "repeated focus while already current" so a focus 5 s after a steady tick on a
  visible document is `false` with no callbacks.
- A focus after the document was hidden (hide, then focus with no visibility event) runs
  one catch-up.
- A focus 60 s or more after the last tick runs one catch-up.
- A focus after a local-day change on a visible document runs one catch-up.
- Restoration followed by an interval at the same instant runs callbacks once. Replace
  the old assertion that the interval tick returns `true`.
- Keep the existing hidden, restoration, coalescing, removal, isolation, eligibility,
  and unload/reload tests passing.

## Fix 3: the mandatory midnight regression exercises the real subscribers

Note #1 on `bob-cli-s9.14` makes this regression binding, and the epic plan restates it:
"hides before midnight and shows after it with pending snooze/freshness changes: Today
and snooze are revalidated, freshness rolls over, and exactly one new-day
`periodNotesRunOncePerDay` ensure is requested despite both focus and visibility
events." The current test ("hide before midnight and show after") subscribes a
hand-written stand-in callback with its own copy of the once-per-day gate. It calls
`minuteTickerClearTimer` and `minuteTickerHandleRestore` directly. It would still pass
if the real lifecycle subscriber or the period-notes subscription broke.

Change:

- Extract the inline `"lifecycle-minute"` callback in
  `plugins/bob-ledger-tools/src/170-plugin-lifecycle.js` (now about lines 590–670) into
  a named method on the plugin class, for example `lifecycleMinuteTick(now)`. Subscribe
  it as `"lifecycle-minute"` without changing its body or order.
- Rewrite the regression to drive the real pieces:
  - the real `lifecycleMinuteTick`;
  - the real `periodNotesWatchMidnight` subscription and the real
    `periodNotesRunOncePerDay` (record `periodNotesRunEnsure` calls instead of
    spawning);
  - the real Today rollover detection (`revalidateTodayCache` and
    `refreshTodayCacheForRollover`), with a day-keyed `currentTodayDailyPath` fake and a
    recorded `refreshTodayCacheFromDaily`;
  - the real snooze revalidation entry point and the real `refreshFreshnessForRollover`.
    Fake only vault reads, spawns, and memo construction where the harness cannot
    provide them.
- Deliver hide and show through the listeners that `setupMinuteTicker` registered. Emit
  the fake document's `visibilitychange` for hidden and for visible, and emit a `focus`
  on a fake global `window` that has `addEventListener` and `removeEventListener`. Do
  not call `minuteTickerClearTimer` or `minuteTickerHandleRestore` directly.
- Assert all of the following:
  - no minute timer is live while hidden;
  - after showing past midnight, Today rebuilds once for the new daily path;
  - snooze revalidation and freshness rollover both receive the post-midnight clock;
  - after fix 1, the freshness rollover schedules a plan-block repaint;
  - exactly one `periodNotesRunEnsure("midnight")` happens, and the following focus adds
    no callbacks.
- Keep the "hidden within the same day still revalidates snooze on show" case. Drive it
  through the same event path.

## Gates and deployment

1. `npm run build`, then `npm run build:check`.
2. Run the touched suites directly: minute ticker, burst refresh, relation index, shared
   config snapshot, command-mode status chip, and period notes.
3. Run `npm test` (unit and perf) and `npm run validate`. The full suite takes several
   minutes. Run it in the foreground with a large explicit timeout, or through
   `/sase_monitor`. If a failure reproduces identically on clean `origin/master`, record
   it through `/sase_new_task` instead of treating it as this work.
4. Changing `docs/` is not expected. If you do change it, run `npm run docs:gen` and
   `BOB_CLI_DIR=<current bob-cli checkout> npm run docs:check`.
5. Run `bob plugins sync` under the repo's deployment rules, then run the startup smoke.
   - Isolated:
     `xvfb-run -a node scripts/obsidian-startup-smoke.cjs -e /snap/bin/obsidian`.
   - Deployed: the same command plus `--deployed-vault ~/bob`.
   - The land agent saw both PASS on `a6fad5cd`, with layout-ready around 330 ms and
     zero exceptions.

## Closeout (final step; do it in this same turn)

All follow-up triage is done. It is recorded as a `LAND FOLLOW-UP TRIAGE` note on
`bob-cli-s9.14.1`, and the idle long-task finding is a `DISCOVERED ISSUE` note on
`bob-cli-s9`, routed to acceptance phase `bob-cli-s9.18`. Do not re-triage those. Use
`/sase_new_task` only for genuinely new issues that you find yourself. Never use
`--force` to make a close succeed.

1. Run `sase bead epic-symbols bob-cli-s9.14.1`. There were none at planning time. For
   each entry that appears, resolve the symbol by wiring it up, privatizing it, adding a
   non-test pragma, or deleting it. Re-key it only to a still-open bead that needs it.
2. Close the epic: `sase bead close bob-cli-s9.14.1 --note "<verification>"`. The note
   must cover both the land agent's verification and this tale's fixes:
   - Land verification:
     - All seven phases' commits are on bob-plugins master: `88bae8e1`, `e1922019`,
       `5a425242`, `33490e2e`, `0b56e743`, `85c49bff`, `ad97cd12`, `68ff92c7`,
       `56117a70`, `e29f61e4`, and `a6fad5cd`.
     - Generated bundles are current (`build:check`).
     - The epic suites passed 65/65 at `a6fad5cd`: shared config, relation index, minute
       ticker, status chip, and burst refresh.
     - The config-read source audit is enforced in the shared-config test.
     - `test:unit` registers the five suites; `test:perf` registers the background CPU
       budget.
     - The remaining `setInterval` sites are the shared ticker, the conditional 5 s
       Tasks fallback, command-mode tail and status-chip polls, and the
       headless-fallback ribbon path.
     - Matched 5+5 evidence: `file:explicit:d8a6346ebaffed387b073e68` and
       `file:explicit:0559841eb81f2f1827dc1de1`. `idleCpu:bob-ledger-tools` fell 40.22%
       and `idleCpu:bob-command-mode` fell to 0.
     - Integration review: the post-epic bob-plugins commits `7af81739` and `b39442f3`
       add no config reads, timers, or refresh lanes. bob-cli commits in the window are
       capture work with no plugin-background overlap.
     - Isolated and deployed startup smoke passed.
   - This tale's fixes and gate results: plan-block repaint, focus catch-up, and the
     real midnight regression, plus build, test, validate, sync, and smoke.
3. From the bob-cli checkout, run `just symvision` and confirm the whitelist is clean.
4. In the epic's plan file, set frontmatter `status: done`. That file is the PLAN path
   that `sase bead read bob-cli-s9.14.1 -r "<why>"` prints for
   `plan:202612/plugin_background.md`.
5. The parent `bob-cli-s9.14` is a phase bead of epic `bob-cli-s9`.
   - Confirm the child plan delivered the phase description:
     - the relation-index per-chunk publish storm is fixed (one not-ready and one
       complete publish);
     - all synchronous `config.yml` reads go through the shared snapshot loader;
     - always-on short timers are stopped (one shared minute ticker that sleeps while
       hidden; the status chip polls only while live);
     - refresh lanes are deferred during vault write bursts;
     - the binding midnight catch-up guard from its note #1 is covered by the real
       regression from fix 3.
   - Run `sase bead epic-symbols bob-cli-s9.14` and resolve or re-key any entries.
   - Close it with `sase bead close bob-cli-s9.14 --note "<what you verified>"`. Include
     the matched-profile artifact refs above and the long-task routing to
     `bob-cli-s9.18`.
   - Do not close `bob-cli-s9` or `bob-cli-s9.18`; their own agents own them.
