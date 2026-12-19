---
tier: epic
title: Today Walk (]t) in Obsidian
goal: 'Add Today Walk (t) as a first-class, read-only, attention-free fifth bracket-walk
  family in Obsidian across bob-ledger-tools and bob-navigation-hotkeys, complete
  with api.todayWalk v1, the t walker footer, Pomodoro-hue landing toasts, [[ s t
  w n b ]] selector (walkMode v8), TW1-TW16 verification, docs, vimrc bindings, and
  authorized SASE memory updates.

  '
decisions:
  running_behavior:
    ask: How should an open running Pomodoro affect ]t ordering and cold-start entry?
    choices:
      running_entry: Keep ledger order; cold forward ]t/]T enters the running Pomodoro
        first
      pure_ledger: Keep ledger order and always cold-start at the first planned task
      hoist_running: Hoist the running Pomodoro to the top of the walk ring
    default: running_entry
    why: Enters live timed work immediately without permuting ledger ranks or bob
      plan parity
    answer: running_entry
  daily_pomodoro_origin:
    ask: 'How should ]t / [t behave when the cursor sits inside today''s ## Pomodoros?'
    choices:
      dive: Open the linked task (or Pomodoro's first/last task) directly from today's
        plan
      step_past: Step past a Task Link line to the next task; headers still enter
        the Pomodoro
      ignore: 'Ignore ## Pomodoros cursor lines and use the anchor or cold start instead'
    default: dive
    why: Pressing ]t on a link or Pomodoro header dives straight into that task's
      home note
    answer: dive
  memory_glossary_today_walk:
    ask: Add the new glossary:today-walk memory strand and run sase memory init?
    memory:
    - glossary:today-walk
    requested: I want to work the ^today-walk task in the ~/bob/bob.md file.
    default: true
    answer: true
  memory_glossary_walker_footer:
    ask: Update glossary:walker-footer for five bracket walks (s/t/w/n/b)?
    memory:
    - glossary:walker-footer
    corrects: Exactly one member shows at a time, chosen by the persisted bracket
      family (`s` / `w` / `n` / `b`) — never by cursor, timer, or remaining work.
      The four members are
    default: true
    answer: true
  memory_decision_today_walk:
    ask: Author a new decisions:today-walk-is-ledger-navigation decision strand?
    memory:
    - decisions:today-walk-is-ledger-navigation
    default: false
    answer: false
phases:
- id: today-walk-queue-api
  title: bob-ledger-tools Today Walk queue engine and api.todayWalk v1
  depends_on: []
  size: medium
  description: 'today-walk-queue-api: enrich todayCache metadata, build pure todayWalkQueueFromTasks,
    expose memoized api.todayWalk v1, and add TW1-TW6 oracle parity tests.'
- id: today-walker-footer
  title: bob-ledger-tools t walker footer panel and OKLCH hue styling
  depends_on:
  - today-walk-queue-api
  size: medium
  description: 'today-walker-footer: add todayWalkerFooterView, wire the walker-footer
    host and painter for mode t, add OKLCH hue/contrast CSS, and add footer unit tests.'
- id: today-walk-nav-and-selector
  title: bob-navigation-hotkeys ]t/]T walk, toast, and 5-family selector
  depends_on:
  - today-walk-queue-api
  - today-walker-footer
  size: medium
  description: 'today-walk-nav-and-selector: implement 5-tier origin and anchor-gap
    planning, Pomodoro-hue toast, runtime mixin, 4 commands, [[ s t w n b ]] selector
    (walkMode v8), and TW7-TW15 tests.'
- id: today-walk-preview-docs-and-rollout
  title: Chromium preview, docs, bundle budgets, sync, vimrc, and memory
  depends_on:
  - today-walk-nav-and-selector
  size: medium
  description: 'today-walk-preview-docs-and-rollout: verify TW16 Chromium light/dark
    contrast, update manifests, bundle budgets, bob-plugins and bob-cli docs, sync
    plugins, bind obsidian_vimrc.md, and apply accepted memory decisions.'
proposed_by: bbugyi200.apollo.research.9u.plan
proposed_with: agy/gemini-4-neon-xhigh
decided_by: reviewer
decided_via: tui
create_time: 2026-12-19 06:49:38
status: wip
bead_id: bob-cli-112
---

- **PROMPT:** [prompts/202612/today_walk.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/today_walk.md)
- **BEAD:** [bob-cli-112](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-112/README.md)

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                             | Why                                                                                                                                 |
| ------------ | ---------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| derives-from | [research:202612/today_walk/today_walk__final.md][1] | Consolidated Today Walk (]t) design research, trade-off analysis, visual spec, and TW1-TW16 conformance vectors informing this epic |

[1]:
  https://github.com/bobs-org/bob-cli--research/blob/HEAD/202612/today_walk/today_walk__final.md

<!-- sase:links:end -->

# Today Walk (`]t`) in Obsidian

Implement the **Today Walk (`t`)** bracket-walk family in Obsidian
(`~/bob/bob.md#^today-walk`) based on the consolidated lead research report
`research:202612/today_walk/today_walk__final.md`.

## Goal & Adopted Baseline

Add `t` as a first-class, strictly read-only, navigation-only fifth bracket-walk family
alongside `s` (freshness review), `w` (off-Today lanes), `n` (note links), and `b` (bank
rows):

- **Keys & commands:** `]t` / `[t` step through open `#task` definitions linked under
  today's open Pomodoros (wrapping); `]T` / `[T` jump to the first walked task of the
  next / previous occupied open Pomodoro (cycling); `]]` / `[[` and `]}` / `[{` repeat
  them while `t` is selected in the status-bar selector. Register no default Obsidian
  hotkeys (matching `w`, `n`, `b`); bind all four in `~/bob/obsidian_vimrc.md`.
- **Canonical ledger membership (Requirement R2):** Exact parity with
  `docs/plan.md#today` (`T1`–`T9`, `SP5`, `SP13`) and `src/native/plan_budget/today.rs`
  — dedicated first-child plain or embedded block links (with or without leading `🍅` or
  alias; never struck, trailing-`#`, mixed-text, nested, or fenced) under open
  (`c ∉ {x, X, -}`) Pomodoros (including exempt `PLAN`, off-clock `#off`/note-default,
  merged `A + B`, and unnamed `()` entries), resolving to a unique open `#task` (` `,
  `*`, `/`, `?`), deduplicated by `(path, blockId)` in first ledger occurrence order
  (unless `running_behavior = hoist_running`).
- **Selector & attention-free boundary (Requirements R1, D3, D4):** Place `t` between
  `s` and `w` (`[[ s t w n b ]]`) to follow the daily workflow (`s` decide → `t` execute
  today → `w` pull off-plan lanes → `n` notes → `b` bank) and `dash.md` order
  (`TODAY → PENDING → NEXT → READY`). `t` wears calm active ink with no attention dot
  (`has-attention` and `has-attention-ink` stay `false`), `bob walks` schema 1 stays
  `s`, `w`, `b`, and Bob Mac Capture stays unchanged. Zero `bob-cli` Rust changes, zero
  `bob-mac-capture` changes, zero subprocess spawns, and zero vault writes.
- **Walker footer meter & loading state (Requirement D7):** The `t` walker footer
  renders a contextual unit-labeled meter (`N/C links` in red when `counts.linksOver` →
  `⏰ N snoozed` when `counts.snoozed > 0` → `M sessions` otherwise) so `Today r/N`
  never sits beside an exempt-adjusted bare link fraction during normal work, and
  returns `freshnessFooterHiddenView()` while `Tasks` or `todayCache` are still warming
  (matching `s` and `w`).
- **Navigation-only isolation (Requirement R4):** Never stamps freshness, never creates
  a daily note, never mutates or clears the `]s` review landing/anchor, and never
  auto-advances on task close, unlink, release, move, or snooze. After a landed task
  leaves Today, the next `]]` / `]}` resumes at the first surviving ledger neighbor via
  anchor-gap snapshots.
- **Snoozed visibility (Requirement R6):** `## Snoozed` rows stay out of Today until
  woken into a live Pomodoro link, while `counts.snoozed` and `counts.nextWakeAt`
  surface calm/meter awareness in the `t` walker footer and clear toast.

## Governing Decisions

- `decisions:today-is-read-from-the-ledger` — Today is read strictly from dedicated Task
  Links under today's open Pomodoros; `## Snoozed` rows stay out until woken.
- `decisions:review-attention-follows-the-walk`, `decisions:w-count-reads-lane-excess`,
  `decisions:idle-capture-mirrors-walk-attention` — `bob walks` and Mac Capture
  attention marks remain `s`, `w`, `b`; `t` stays attention-free like `n`.
- `decisions:answering-advances-the-walk`,
  `decisions:task-move-never-advances-the-walk`,
  `decisions:successor-jump-parks-the-walk`,
  `decisions:closing-a-planned-task-asks-how-long-it-took`,
  `decisions:unblocked-tasks-are-offered` — Daytime closes trigger Took, Successor
  offers, `Ctrl+J` jump pins, or `]s` PRE/POST advances; `]t` never auto-advances or
  fights `]s` for cursor control.
- `decisions:consumption-keeps-notes-and-recorded-time`,
  `decisions:open-pomodoro-names-follow-task-links`, `decisions:task-lanes-are-sticky` —
  Task links, Pomodoro names, and sticky lanes keep their exact semantics; checkbox
  status alone never grants Today membership.
- `decisions:tree-notes-walk-sibling-rings` — `n` establishes the attention-free,
  read-only bracket-walk precedent that `t` mirrors.

## Codebase Verification & Adjustments

Direct verification against `bob-plugins` and `bob-cli` surfaced seven concrete
constraints that refine the research report's file map:

1. **1,000-line fragment ceiling in `bob-plugins`:**
   - `plugins/bob-ledger-tools/src/290-plugin-today-and-location.js` is currently at
     **1,000 lines** (exact ceiling). Keep edits in `290-plugin-today-and-location.js`
     net-zero or negative by delegating the extra `todayCache` metadata assembly to a
     pure helper in `060-today.js` (594 lines) or `072-today-walk-model.js`.
   - `plugins/bob-ledger-tools/src/180-plugin-plan-and-ready.js` is currently at **982
     lines**. Place `apiTodayWalkQueue()` and `todayWalkApi()` in a dedicated mixin
     fragment `180a-plugin-today-walk.js` (`BobLedgerToolsTodayWalkMixin`), register it
     in `src/fragments.json` and `310-install-methods.js`, and wire
     `todayWalk: this.todayWalkApi()` in `170-plugin-lifecycle.js` (865 lines).
   - `plugins/bob-ledger-tools/src/121-freshness-footer-paint.js` is currently at **974
     lines**. Keep additions in `121-freshness-footer-paint.js` under ~15 lines by
     placing `t`-panel theme-hue/over-meter DOM paint helpers in
     `123a-today-walker-footer.js`.
   - `plugins/bob-navigation-hotkeys/src/700-exports.js` is currently at **1,000
     lines**. Export new symbols via dedicated export fragments:
     `plugins/bob-ledger-tools/src/398-today-walk-exports.js` and
     `plugins/bob-navigation-hotkeys/src/762-today-walk-exports.js`.
2. **Avoid `dependencyTasksDuplicateKeys()` inside `todayWalkQueueFromTasks`:** The
   report suggested calling `dependencyTasksDuplicateKeys()`, but
   `270-plugin-dependency-model.js:78` calls `this.freshnessEnsureMemo()`, which would
   force a synchronous full-vault freshness scan inside the 50 ms `freshness-status-bar`
   paint lane. Instead, build task-level duplicate `(path, blockId)` detection directly
   in O(N) from the `tasks` array (matching `snoozedBuildClassifyInput` in
   `290a-snoozed-today-cache.js`), and cross-check live open editor buffers plus
   `metadataCache.getCache(path)?.blocks` for non-task lines sharing `^blockId`.
3. **Theme-catalog and snooze-detail live refreshes:** `279-plugin-pomodoro-themes.js`
   already maintains `this.pomodoroThemesGeneration` and `onThemesChange(callback)`. Use
   `this.pomodoroThemesGeneration` as `themesRev` in `apiTodayWalkQueue()`'s memo key
   and subscribe via `onThemesChange(() => this.scheduleFreshnessStatusBar())` in
   `setupFreshnessStatusBar()` (mirroring `subscribeBankWalkerFooter`). In
   `290a-snoozed-today-cache.js`, also call `this.scheduleFreshnessStatusBar()` when
   snooze `detailsChanged` or `dateOrPathChanged` so `⏰ N snoozed · next HH:MM` updates
   immediately when a snoozed row is retimed.
4. **In-flight review-walk guard:** Both `jumpToLaneTask` (`544-plugin-lane-walk.js:71`)
   and `jumpToBankRow` (`549-plugin-bank-walk.js:173`) check
   `if (this.reviewWalkBusy()) return false;` at entry. `jumpToTodayTask` adopts the
   same guard so an in-flight `]s` auto-advance is never interrupted, while serializing
   its own presses on `this.todayWalkChain` with no review gesture lock of its own.
5. **Mounted docs ownership:** Per `docs/_meta/mounts.yml` and `sase/memory/docs.md`,
   plugin docs (`bob-navigation-hotkeys.md`, `bob-ledger-tools.md`,
   `develop/plugin-apis.md`) live in `bob-plugins/docs/` (never hand-edited under
   `bob-cli/docs/reference/plugins/` or `bob-cli/docs/develop/plugins/`), while
   `docs/walks.md` and `docs/today-marks.md` live in `bob-cli/docs/`.
6. **Existing test & preview updates:** `bob-plugins/package.json` explicitly enumerates
   every unit test script in `test:unit`. Existing tests pinning 4 families or
   `walkMode` v7 (`scripts/test-navigation-bracket-mode-indicator.cjs`,
   `scripts/test-navigation-bracket-repeat.cjs`,
   `scripts/test-navigation-period-links.cjs`) plus `scripts/preview-bracket-mode.cjs`
   and `scripts/preview-walker-footer.template.html` must be updated.
7. **Bundle ceiling headroom:** `plugins/bob-ledger-tools/main.js` is currently
   11,269,211 bytes against its 11,296,233-byte ceiling in
   `scripts/plugin-bundle-budgets.json` (only 27,022 bytes remaining). If shipped Today
   Walk code exceeds that ceiling after build, re-baseline `bob-ledger-tools` (and
   `bob-navigation-hotkeys` if needed) in `scripts/plugin-bundle-budgets.json` using the
   checked-in `ceil(bytes * 1.05)` policy with exact byte count and SHA.

## Decision Branch Details

> [!decision] running_behavior = running_entry Keep `groups` and `entries` in pure
> first-occurrence ledger order (`todayOpenEntries` / `resolvedLinks`). Each task
> belongs to the first open Pomodoro entry that links it (`extraGroups = N - 1`); if a
> later duplicate sits under the unique running Pomodoro, record `alsoRunningRange` on
> the entry without moving it out of its first group. On a Tier-5 cold start, forward
> `]t` and `]T` enter `groups[counts.runningGroupIndex].first` when
> `counts.runningGroupIndex >= 0`, else `entries[0]`, then apply `(repeat - 1)` steps.
> Backward `[t` enters `entries[entries.length - 1]` and backward `[T` enters
> `groups[groups.length - 1].first`.

> [!decision] running_behavior = pure_ledger Keep `groups` and `entries` in pure
> first-occurrence ledger order (identical to `running_entry`), including
> `alsoRunningRange` on multi-linked tasks. On a Tier-5 cold start, forward `]t` and
> `]T` always enter `entries[0]` (`groups[0].first`), ignoring
> `counts.runningGroupIndex`, then apply `(repeat - 1)` steps. Backward `[t` / `[T`
> enter from the end.

> [!decision] running_behavior = hoist_running When a unique running occupied Pomodoro
> exists, move its group ahead of earlier queued placeholders in `groups` and `entries`
> (preserving relative ledger order among all other groups), and assign multi-linked
> tasks that appear in the running Pomodoro to that running group first. Tier-5 cold
> start enters `entries[0]` (which is the running Pomodoro's first task when active).
> Update `TW1`–`TW4` parity tests to assert set equality and within-group order against
> `bob plan -f json` when a running Pomodoro sits below an earlier placeholder.

> [!decision] daily_pomodoro_origin = dive Tier 2 matches the cursor inside today's
> daily note `## Pomodoros`: on any open dedicated Task Link line
> (`ledgerMap.linksByLine[line1]`), `]t` and `[t` land on that linked task as step 1
> (`(repeat - 1) * direction` modular steps after), while `]T` / `[T` step `repeat`
> occupied groups from the enclosing open Pomodoro (`ledgerMap.entrySpanByLine[line1]`,
> even for duplicate links). On an open Pomodoro header or non-link child line, `]t`
> enters its first walked task (`[t` its last), or the next/previous occupied Pomodoro
> when empty, and `]T` / `[T` jumps to the next/previous occupied Pomodoro relative to
> that header. In the `t` walker footer, standing on a Task Link shows
> `🍅 Today N · <GROUP> i/m · ]] open task`.

> [!decision] daily_pomodoro_origin = step_past On an open dedicated Task Link line in
> `## Pomodoros`, `]t` / `[t` resolve the linked task's index and step
> `direction * repeat` past it (behaving like Tier 1); open Pomodoro headers still enter
> their first (`]t`) or last (`[t`) walked task; `]T` / `[T` still step from the
> enclosing Pomodoro. In the `t` walker footer, standing on a Task Link shows
> `🍅 Today N · <GROUP> i/m · ]] next` (and headers show `]] enter`).

> [!decision] daily_pomodoro_origin = ignore Omit Tier 2 daily-note `## Pomodoros`
> cursor matching in both `resolveTodayWalkOrigin` and `todayWalkerFooterView`; pressing
> `]t` / `]T` from `## Pomodoros` falls through to the same-day anchor (Tier 3/4) or
> cold start (Tier 5).

---

## Phases

### Phase 1: `today-walk-queue-api` — `bob-ledger-tools` Today Walk queue engine and `api.todayWalk` v1

**Repository:** `bob-plugins` (open via `/sase_repo`).

#### Scope & Implementation

1. **Extend open-entry & cache metadata (`plugins/bob-ledger-tools/src/060-today.js`,
   `290-plugin-today-and-location.js`, `290a-snoozed-today-cache.js`):**
   - In `060-today.js`:
     - Add `endLine` (1-based last sub-bullet line of the entry, or `entry.index + 1`
       when childless) to each frozen object returned by `todayOpenEntries(content)`.
     - Add `todayHasPomodorosSection(content)` using `planSectionRange(lines)` and a
       pure helper
       `todayBuildCacheMeta(content, dailyPath, links, resolved, openEntries, homeLabels, runningEntryLine, budgetSummary)`
       that packages
       `{ openEntries, resolvedLinks, unresolvedLinksCount, hasSection, homeLabels, runningEntryLine, budgetSummary }`
       so `290-plugin-today-and-location.js` stays `≤ 1,000` lines.
     - Keep `emptyTodayCache()` populated with empty defaults for those new fields
       (`openEntries: Object.freeze([])`, `resolvedLinks: Object.freeze([])`,
       `unresolvedLinksCount: 0`, `hasSection: false`, `homeLabels: new Map()`,
       `runningEntryLine: null`, `budgetSummary: null`).
   - In `290-plugin-today-and-location.js`:
     - Retain the new pre-sort metadata on `this.todayCache` (computing synchronous
       `budgetSummary` via
       `computePlanBudget(content, caps, dailyPath, { isOffClockLink })` so
       `linksCount`, `linksCap`, `linksOver`, and `offClockLinks` never re-read disk).
       Keep the existing running-first sort on `this.todayCache.details` untouched so
       `🍅` Today marks keep preferring the running entry.
     - Fix the stale-footer trap: call `this.scheduleFreshnessStatusBar()` on
       `changed || becameReady || detailsChanged || dateOrPathChanged` (currently only
       `changed || becameReady`), so starting a placeholder, renaming a Pomodoro, or
       moving a link between open Pomodoros repaints the `t` walker footer immediately
       without triggering a Tasks reload.
     - Verify `wc -l plugins/bob-ledger-tools/src/290-plugin-today-and-location.js`
       stays `≤ 1,000`.
   - In `290a-snoozed-today-cache.js`:
     - Also call `this.scheduleFreshnessStatusBar()` when snooze `detailsChanged` or
       `dateOrPathChanged` (keeping `TODAY_RELOAD_EVENT` gated on
       `plannedChanged || becameReady`) so `⏰ N snoozed · next HH:MM` stays current
       when a snoozed row is retimed.

2. **Create pure queue builder (`plugins/bob-ledger-tools/src/072-today-walk-model.js`,
   registered in `src/fragments.json` after `071-lane-walk-model.js`):**
   - Implement `todayWalkQueueFromTasks(tasks, todayCache, options)`:
     - Builds a local O(N) `tasksByKey` map and `duplicateTaskKeys` set directly from
       `tasks` (`"<path>.md#<blockId>"`) without calling `freshnessEnsureMemo()`.
     - Optionally accepts `blockLineFor(path, blockId)` (checking open editor buffers
       first via `app.workspace`, else
       `metadataCache.getCache(path)?.blocks?.[blockId]`) to reject non-task duplicate
       `^blockId`s (matching `today.rs:146-163` `BlockIdLookup::Duplicate`: if an open
       editor buffer has >1 line ending in `^blockId`, or
       `metadataCache.blocks[blockId]` points to a different line than the Tasks row,
       treat as duplicate/ambiguous and increment `counts.unresolved`).
     - Walks pre-sort `todayCache.resolvedLinks` (applying the `running_behavior`
       decision) and filters to unique open `#task` rows (` `, `*`, `/`, `?`; done
       `[x]`/`[X]` and cancelled `[-]` drop out silently without incrementing
       `unresolved`, matching `today.rs`).
     - Deduplicates by `(path, blockId)` keeping first-owner group; tracks `extraGroups`
       (number of additional distinct open Pomodoro entries linking the same task) and
       `alsoRunningRange` (when a later duplicate sits under the unique running
       Pomodoro).
     - Builds occupied `groups` keyed by physical `entryLine`
       (`groupId = String(entryLine)`):
       `{ id, entryLine, endLine, name, label, displayLabel, parts, baseHue, exempt, unnamed, running, range, placeholder, first, last, count, duplicateIndex, duplicateTotal }`.
       Repeated Pomodoro names remain distinct groups and populate
       `duplicateIndex`/`duplicateTotal` (`BUILD #1`, `BUILD #2`) when >1 occupied group
       shares a label.
     - Builds `entries` with
       `{ key, path, line, lineNumber, originalMarkdown, text, blockId, statusSymbol, statusName, lane, created, isEvent, isBlocked, offClock, groupId, groupIndex, groupRank, groupTotal, groupLabel, groupHue, groupExempt, groupRunning, groupRange, groupParts, ledgerLine, extraGroups, alsoRunningRange, rank, total }`.
     - Builds `ledgerMap`: `{ linksByLine, entrySpanByLine }` (mapping 1-based
       daily-note line numbers to `{ entryIndex, groupIndex, groupId, entryLine }` for
       dedicated Task Links and `{ entryLine, endLine, groupIndex, groupId }` for every
       open Pomodoro header and sub-bullet).
     - Computes `counts`:
       `{ total, groups, runningGroupIndex, linksCount, linksCap, linksOver, offClockLinks, hasSection, unresolved, snoozed, nextWakeAt }`.
     - Freezes the returned snapshot so callers cannot mutate `entries`, `groups`,
       `ledgerMap`, or `counts`.

3. **Add memoized plugin API mixin
   (`plugins/bob-ledger-tools/src/180a-plugin-today-walk.js`, `170-plugin-lifecycle.js`,
   `310-install-methods.js`, `398-today-walk-exports.js`):**
   - Implement `BobLedgerToolsTodayWalkMixin` in `180a-plugin-today-walk.js` (registered
     right after `180-plugin-plan-and-ready.js` in `src/fragments.json` and installed in
     `310-install-methods.js`):
     - `apiTodayWalkQueue(now = new Date())`: returns
       `{ available: false, reason: "tasks" | "today" | "error" }` when
       `planBlockTasks(this.app)` is non-array, `tasksCacheState()` is a non-`"Warm"`
       string, or `!this.isTodayCacheReady(now)`.
     - Memoizes on
       `(tasksRef, dateText, todayCacheRef, snoozedStamp, themesRev = this.pomodoroThemesGeneration || 0, capsKey, openEditorBlockStamp)`
       so cursor updates hit cache in O(1) without allocating.
     - Resolves theme hues via `this.pomodoroThemeHueFor(key, raw)`, exempt status via
       `planCaps.exempt`, off-clock via `this.planBudgetOffClockPredicate` (or cached
       budget facts), Event Task status via `snoozedIsEventTask`, and snoozed summary
       via `this.snoozedPlannedKeys().length` + `this.snoozedNextWakeAt()`.
     - `todayWalkApi()`: returns frozen
       `{ version: 1, queue: () => this.apiTodayWalkQueue() }`.
   - Wire `todayWalk: this.todayWalkApi()` onto `this.api` (keeping root
     `api.version: 3` additive) and initialize `this.todayWalkMemo = null` in
     `170-plugin-lifecycle.js`.
   - Add `398-today-walk-exports.js` exporting `todayWalkQueueFromTasks`,
     `todayHasPomodorosSection`, `todayBuildCacheMeta`, etc., for unit tests.

#### Verification

- Add `scripts/test-ledger-tools-today-walk.cjs` and register it in
  `bob-plugins/package.json` `test:unit`.
- Cover conformance vectors `TW1`–`TW6`:
  - `TW1`–`TW4`: Oracle parity asserting `todayWalkQueueFromTasks` matches
    `bob plan -f json` (`today_tasks`) on `docs/plan.md` `T1`–`T9`, `SP5`, `SP13` —
    including queued above running (`running_behavior`), multi-linked task
    (`extraGroups`, `alsoRunningRange`), closed/cancelled/struck/nested/mixed
    exclusions, and exempt `PLAN` + off-clock `#off` + Blocked `[?]` inclusion.
  - `TW5`–`TW6`: Duplicate `^blockId` (two `#task` lines OR one `#task` + one plain
    bullet via live buffer / metadataCache block mismatch) skips target and increments
    `counts.unresolved`; done/cancelled linked tasks drop silently without incrementing
    `unresolved`.
  - Memo invalidation tests: `todayCache` swap (including `detailsChanged` only),
    `tasks` change, `snoozedStamp` change, `pomodoroThemesGeneration` change, and
    unavailable states (`"tasks"`, `"today"`).
  - Verify `rebuildTodayCache` calls `scheduleFreshnessStatusBar()` on `detailsChanged`
    and `dateOrPathChanged` without firing `TODAY_RELOAD_EVENT`.
- Run `npm run build`, `npm test`, and `npm run validate` in `bob-plugins`.

---

### Phase 2: `today-walker-footer` — `bob-ledger-tools` `t` walker footer panel and OKLCH hue styling

**Repository:** `bob-plugins` (open via `/sase_repo`). **Depends on:**
`today-walk-queue-api`.

#### Scope & Implementation

1. **Create pure `t` walker footer view & paint helpers
   (`plugins/bob-ledger-tools/src/123a-today-walker-footer.js`, registered in
   `src/fragments.json` after `123-lane-walker-footer.js`):**
   - Implement `todayWalkerFooterView(queue, options = {})`:
     - Returns `freshnessFooterHiddenView()` when `!queue || queue.available !== true`.
     - Matches cursor in order:
       1. Task-definition match (`freshnessMatchQueueCursor(entries, cursor)`): renders
          `dueText = "Today r/N"`,
          `contextText = (group.running ? "▶ " : "") + group.displayLabel + " " + entry.groupRank + "/" + entry.groupTotal`,
          `contextHue = group.exempt || group.unnamed ? null : group.baseHue`,
          `detailText` by priority (`group.range` when running → `◌ off-clock` when
          `entry.offClock` → `+N more` / `Also ▶ …` →
          `laneWalkerFooterAgeLabel("worked" | "created", ...)`),
          `hintText = entry.isBlocked ? "Ctrl+Shift+B deps" : "Ctrl+Enter done"`,
          wrap-ordered remaining occupied groups `(g + 1) .. (G - 1), 0 .. (g - 1)`
          (each carrying `themeHue` when non-exempt/named, `running` prefix `▶`, and
          `#1`/`#2` disambiguation on duplicate labels), and contextual unit-labeled
          `meterText` (`N/C links` with `meterOver: true` when `counts.linksOver`, else
          `⏰ N snoozed` when `counts.snoozed > 0`, else `M sessions` / `1 session`).
       2. Daily-note `## Pomodoros` match (respecting `daily_pomodoro_origin`, when
          `cursor.path === queue.dailyPath`): on a Task Link line in
          `ledgerMap.linksByLine`, renders
          `Today N · <GROUP> i/m · ]] open task · <wrap-ordered remaining groups> · <meter>`;
          on an occupied Pomodoro header/child in `ledgerMap.entrySpanByLine`, renders
          `Today N · <GROUP> · ]] enter · <wrap-ordered remaining groups> · <meter>`.
       3. Off-task with nonempty queue: renders `Today N`, `contextText = "]] next"`,
          `hintText = quickRoll.compact` (when cursor is on an off-Today prioritized
          task line), all occupied groups in ring order, and `meterText`.
       4. Calm empty states (never hidden once ready):
          - `!counts.hasSection`: `🍅 No plan yet` (`mode: "clear"`).
          - `counts.hasSection && counts.total === 0 && counts.snoozed > 0`:
            `🍅 Today clear · ⏰ N snoozed` + `next HH:MM` (when `counts.nextWakeAt` is
            present).
          - `counts.hasSection && counts.total === 0 && counts.snoozed === 0`:
            `🍅 Today clear · ]w pulls from lanes` (or `N link(s) unresolved` when
            `counts.unresolved > 0`).
     - Sets `panel: "today"`, `glyph: "🍅"`, `mode: "today"` (or `"clear"`), rich
       multiline `tooltip`, and `ariaLabel`.
   - Export small DOM helper `freshnessFooterPaintTodayAttributes(el, parts, view)`
     (sets/removes `data-theme-hue` on `parts.context` and group tokens, toggles
     `.bob-freshness-meter-over` on `parts.meter`) so `121-freshness-footer-paint.js`
     stays `≤ 1,000` lines.

2. **Wire host, painter, status-bar mixin, and CSS (`122-walker-footer-host.js`,
   `121-freshness-footer-paint.js`, `240-plugin-freshness-status.js`, `styles.css`,
   `398-today-walk-exports.js`):**
   - `122-walker-footer-host.js`: Admit `"t"` in `walkerFooterWalkMode(plugin)`.
   - `121-freshness-footer-paint.js`: Add `"bob-freshness-today"` to `modes`, map
     `view.panel === "today"` to `data-walker-panel="t"`, call
     `freshnessFooterPaintTodayAttributes(el, parts, view)` (keeping total lines
     `≤ 1,000`), and forward `group.themeHue` (`data-theme-hue`) inside
     `freshnessFooterPaintGroups`.
   - `240-plugin-freshness-status.js`:
     - In `setupFreshnessStatusBar()`: subscribe to
       `this.onThemesChange(() => this.scheduleFreshnessStatusBar())` with unload
       cleanup via `this.register(...)` (mirroring `subscribeBankWalkerFooter`).
     - In `updateFreshnessStatusBar()`: keep pushing `s`, `w`, and `b` attention
       unchanged (never push `t` attention); when `!route.legacy && route.mode === "t"`,
       read `this.todayWalkApi().queue()`, read cursor + Work Log + `quickRoll` preview
       (only reading full lines when on a matched Today task or previewable task line),
       compute `todayWalkerFooterView`, dedupe with `paintKey`, and paint via
       `freshnessFooterPaint`.
     - In `freshnessStatusClicked()`: include `route.mode === "t"` alongside
       `"n" | "w" | "b"` so clicking the `t` footer invokes
       `bob-navigation-hotkeys:repeat-next-bracket-walk`.
   - `plugins/bob-ledger-tools/styles.css`:
     - Size `.bob-freshness[data-walker-panel="t"] .bob-freshness-icon`
       (`font-size: 0.92em; line-height: 1; vertical-align: -0.06em`) and set
       `font-variant-numeric: tabular-nums` on `.bob-freshness[data-walker-panel="t"]`
       so height never exceeds `1.6em` and ranks never jitter.
     - Route `[data-theme-hue]` inside `.bob-freshness[data-walker-panel="t"]` through
       `.bob-freshness`'s existing OKLCH lightness normalizer
       (`--bob-review-ink-l: 0.52` light / `0.80` dark,
       `oklch(from var(--bob-review-hue) var(--bob-review-ink-l) min(c, 0.16) h)`) with
       sRGB `color-mix` fallback for older Electron, guaranteeing `≥ 4.5:1` contrast for
       all 8 `--bob-hue-*` tokens (including red) in both themes.
     - Add `.bob-freshness-meter-over` red over-cap styling (normalized through
       `--bob-review-ink-l`), `@keyframes bob-walker-panel-in-t` (`120ms ease-out` under
       `prefers-reduced-motion: no-preference`), and `forced-colors: active` rules.
   - Export `todayWalkerFooterView` from `398-today-walk-exports.js`.

#### Verification

- Add `scripts/test-ledger-tools-today-walker-footer.cjs` and register it in
  `bob-plugins/package.json` `test:unit`, plus update
  `scripts/test-ledger-tools-walker-footer.cjs`:
  - Cover all `t` panel states (running task, queued task, snoozed meter, over-cap red
    meter, daily-note Task Link / header cursor, off-task with `Alt+P` `quickRoll`,
    `Today clear` with/without snoozed or unresolved, `No plan yet`, loading hidden).
  - Verify wrap-ordered remaining groups, duplicate Pomodoro name disambiguation
    (`BUILD #1`, `BUILD #2`), end-first width shedding (`freshnessFooterFit`),
    `data-walker-panel="t"`, `data-theme-hue`, click routing to
    `repeat-next-bracket-walk`, theme-catalog change repaint, and `detailsChanged`-only
    repaint (`TW16` unit side).
- Run `npm run build`, `npm test`, and `npm run validate` in `bob-plugins`.

---

### Phase 3: `today-walk-nav-and-selector` — `bob-navigation-hotkeys` `]t`/`]T` walk, toast, and 5-family selector

**Repository:** `bob-plugins` (open via `/sase_repo`). **Depends on:**
`today-walk-queue-api`, `today-walker-footer`.

#### Scope & Implementation

1. **Create pure walk planner & anchor model
   (`plugins/bob-navigation-hotkeys/src/544a-today-walk-model.js`, registered in
   `src/fragments.json` after `544-plugin-lane-walk.js`):**
   - `getTodayWalkApi(app)`: feature-detects `bob-ledger-tools` `api.todayWalk` with
     `version >= 1` and `typeof queue === "function"`.
   - `buildTodayWalkAnchor(entries, groups, landedIndex, todayText)`: snapshots
     `{ day, key, groupId, afterKeys, beforeKeys, afterGroupIds, beforeGroupIds }` so
     anchor-gap recovery tracks ledger order even after closes, unlinks, snoozes, or
     Pomodoro reorders.
   - `resolveTodayWalkOrigin(queue, options)` implementing the 5-tier resolution
     pipeline (respecting `running_behavior` and `daily_pomodoro_origin` decisions):
     1. **Tier 1 (Task definition):**
        `findReviewCursorIndex(entries, cursor, new Set())` (includes daily-note `^gtd`
        and `## Events` tasks).
     2. **Tier 2 (Daily note `## Pomodoros`):** matches
        `cursor.path === queue.dailyPath` against `ledgerMap.linksByLine[cursor.line]`
        and `ledgerMap.entrySpanByLine[cursor.line]` per `daily_pomodoro_origin`.
     3. **Tier 3 (Live same-day anchor):** `anchor.day === todayText` and `entries`
        contains `anchor.key` (resolving its current index/group).
     4. **Tier 4 (Anchor-gap):** `anchor.day === todayText` and `anchor.key` vanished —
        picks first surviving key in `afterKeys` (forward) / last in `beforeKeys`
        (backward) for `]t`/`[t`, and first surviving group in `afterGroupIds` / last in
        `beforeGroupIds` for `]T`/`[T`, wrapping when none survive.
     5. **Tier 5 (Cold start):** respects `running_behavior` decision (`running_entry`
        enters `groups[runningGroupIndex].first` when active, else `entries[0]`;
        `pure_ledger` / `hoist_running` enter `entries[0]`; backward enters
        `entries[last]` / `groups[last].first`).
   - `planTodayWalkJump(queue, options)` and `planTodayWalkGroupJump(queue, options)`:
     handle `direction ∈ {+1, -1}`, `repeat = normalizeVimRepeat(count)`, single-entry /
     single-group wrap (`wrapped: true`, `alreadyThere` flag so 1-item self-wrap avoids
     duplicate `<C-o>` history), and mid-group `[T` jumping to the **previous** occupied
     Pomodoro's first task.
   - `buildTodayWalkNoticeModel(entry, context)`,
     `buildTodayWalkEmptyNoticeModel(counts)`, and `formatTodayWalkNoticeText(model)`.

2. **Create rich landing toast
   (`plugins/bob-navigation-hotkeys/src/544b-today-walk-notice.js`, registered in
   `src/fragments.json`):**
   - Renders `.bob-nh-notice.bob-nh-today-walk` via
     `showTodayWalkNotice(plugin, model)`, replacing `this.todayWalkNotice` in place so
     rapid `]]` presses never stack.
   - Header: running `▶` badge when active, per-component type swatches for merged
     Pomodoros (`BUILD + FIX`), group label (with home-label / range /
     `Unnamed Pomodoro` fallback), `groupRank of groupTotal`, overall `rank/total`, and
     left accent border using `var(--bob-hue-<hue>, var(--interactive-accent))`
     (`--text-muted` when exempt/unnamed).
   - Walk rail:
     - `≤ 30` tasks: one dot per walked task in ring order separated by `6px`
       inter-Pomodoro gaps, each tinted in its own Pomodoro's `--bob-hue-*` (30% other
       groups, 55% current group, 100% `8px` dot + `2px` halo ring on landed task).
     - `> 30` tasks: proportional segmented bar (`flex-grow: group.count` per occupied
       Pomodoro in its hue) with a `2px` caret inside the active segment (mirroring
       `543-lane-walk-notice.js`).
   - Metadata chips: note stem (`Today` when resident in `dailyPath`), lane status chip
     (`◐ In Progress`, `★ Next`, `○ Ready`, `🔒 Blocked`), running range (`1400–1425`),
     latest Work Log (`readLatestWorkLog`) or `created` date, plus optional
     `◌ off-clock`, `+N more` / `Also ▶ …`, and `↻ wrapped`.
   - Contextual hint row:
     `[Ctrl+Enter] done · [Alt+Z] snooze · [Ctrl+Shift+Enter] unlink` by default; omits
     `[Alt+Z] snooze` on Event Tasks; substitutes `[Ctrl+Shift+B] deps` on Blocked `[?]`
     rows.
   - Calm empty cards: `No plan yet` vs `Today clear` (showing
     `⏰ N snoozed · next HH:MM`, unresolved link count, or `]w pulls from lanes`).

3. **Create runtime mixin & wire commands, repeats, and `walkMode` v8
   (`544c-plugin-today-walk.js`, `546-plugin-bracket-repeat.js`,
   `547-bracket-mode-indicator.js`, `547a-bracket-mode-view.js`,
   `482-walk-mode-nav-api.js`, `490-plugin-lifecycle.js`,
   `690-install-plugin-mixins.js`, `762-today-walk-exports.js`, `styles.css`):**
   - `544c-plugin-today-walk.js` (`BobNavigationHotkeysTodayWalkMixin`, installed in
     `690-install-plugin-mixins.js`):
     - `jumpToTodayTask(direction, options = {})`: guards
       `if (this.reviewWalkBusy()) return false;`, consumes pending Vim counts
       synchronously (`consumePendingTodayWalkRepeat`), serializes on
       `this.todayWalkChain`, resolves queue via `getTodayWalkApi(this.app)`, plans
       jump, builds `resolveLine(content)` requiring both
       `resolveReviewQueueLine(content, entry)` and
       `findUniqueLinkPickerTargetLine(content, entry.blockId)` (rejecting closed,
       non-task, or duplicate-`^id` lines as stale), lands via
       `landOnWalkEntry(plan.entry, { jumpOrigin, resolveLine })` with one stale retry,
       awaits `landed.settled`, updates `this.todayWalkAnchor`, reads Work Log, and
       displays `showTodayWalkNotice`. Never touches `this.reviewLanding`,
       `this.reviewAnchor`, or `this.laneWalkAnchor`.
   - `546-plugin-bracket-repeat.js`: admit `"t"` in `normalizeBracketRepeatType`,
     `BRACKET_REPEAT_PLANS` (`jumpToTodayTask(1/-1)`), `BRACKET_REPEAT_UPPERCASE_PLANS`
     (`jumpToTodayTask(1/-1, { groupJump: true })`), and `BRACKET_REPEAT_EMPTY_NOTICE`
     (`]s, ]t, ]w, ]n, or ]b`).
   - `547-bracket-mode-indicator.js` & `547a-bracket-mode-view.js`: set
     `BRACKET_MODE_FAMILIES` to `["s", "t", "w", "n", "b"]` (`[[ s t w n b ]]`) with
     calm active ink (`has-attention` and `has-attention-ink` always `false` on `t`),
     update fallback checks (`547` line 777, `547a` line 32),
     `BRACKET_MODE_ACTIVE_HINT`, and `BRACKET_MODE_NONE_HINT`
     (`s review · t today · w lanes · n links · b bank`).
   - `482-walk-mode-nav-api.js`: bump `version` from `7` to `8`; `current()` returns
     `"s" | "t" | "w" | "n" | "b" | null`; `select("t")` succeeds; `setAttention` stays
     strictly `"s" | "w" | "b"` (rejecting `"t"` with
     `{ ok: false, reason: "invalid-type" }`).
   - `490-plugin-lifecycle.js`:
     - Register the 4 commands (no default hotkeys):
       - `jump-to-next-today-task`: `"Today walk: Jump to next task on today's plan"`
       - `jump-to-prev-today-task`:
         `"Today walk: Jump to previous task on today's plan"`
       - `jump-to-next-today-pomodoro`:
         `"Today walk: Jump to first task of next open Pomodoro"`
       - `jump-to-prev-today-pomodoro`:
         `"Today walk: Jump to first task of previous open Pomodoro"`
     - Each command calls `this.rememberBracketRepeatType("t")` before
       `this.jumpToTodayTask(...)`.
     - Update `repeat-next/prev-bracket-walk` and
       `repeat-next/prev-uppercase-bracket-walk` command names to include `]t` / `]T`.
     - Initialize `this.todayWalkAnchor = null`,
       `this.todayWalkChain = Promise.resolve()`, `this.todayWalkNotice = null` in
       `onload()` and hide/reset them in `onunload()`.
   - `plugins/bob-navigation-hotkeys/styles.css`: add `.bob-nh-today-walk` toast, merged
     swatch, running badge, grouped hue dot rail, proportional bar + caret, and
     `forced-colors` / `prefers-reduced-motion` CSS.
   - Add `762-today-walk-exports.js` exporting model, notice, and helper symbols for
     unit tests.

#### Verification

- Add `scripts/test-navigation-today-walk.cjs` and register it in
  `bob-plugins/package.json` `test:unit`, covering `TW7`–`TW15`:
  - `TW7`–`TW11`: Cold start (running Pomodoro vs placeholders per `running_behavior`),
    `]T` skipping empty/duplicate-only Pomodoros, `[T` from mid-Pomodoro landing on
    previous occupied Pomodoro's first task, single-Pomodoro wrap, counted `3]t`, `2]T`,
    `2]]`, `2]}` landing once with one `<C-o>` jump, and stale
    `findUniqueLinkPickerTargetLine` rejection + single retry.
  - `TW12`–`TW13`: Daily-note `## Pomodoros` cursor behavior (per
    `daily_pomodoro_origin`), including duplicate links and Pomodoro headers.
  - `TW14`–`TW15`: Anchor-gap recovery after close/unlink/snooze, zero auto-advance, and
    complete isolation from `]s` (`reviewLanding`, `reviewAnchor`, `reviewWalkBusy()`)
    and `]w` (`laneWalkAnchor`).
- Update existing 4-family / `walkMode` v7 tests:
  - `scripts/test-navigation-bracket-mode-indicator.cjs`
  - `scripts/test-navigation-bracket-repeat.cjs`
  - `scripts/test-navigation-period-links.cjs`
- Run `npm run build`, `npm test`, and `npm run validate` in `bob-plugins`.

---

### Phase 4: `today-walk-preview-docs-and-rollout` — Chromium preview, docs, bundle budgets, sync, vimrc, and memory

**Repositories:** `bob-plugins` (via `/sase_repo`), `bob-cli` (workspace checkout), and
live vault `~/bob/obsidian_vimrc.md`. **Depends on:** `today-walk-nav-and-selector`.

#### Scope & Implementation

1. **Chromium visual & contrast preview (`TW16`):**
   - Update `bob-plugins/scripts/preview-walker-footer.template.html` and
     `bob-plugins/scripts/preview-walker-footer.cjs`:
     - Add `todayFixtures` covering running Pomodoro, queued + snoozed, over-cap red
       meter, daily-note link cursor, off-task, `Today clear` (with and without
       snoozed), and `No plan yet`.
     - Update the integrated status-bar mode sweep to `["s", "t", "w", "n", "b"]`,
       verifying invariant 7 (selector rect never moves), `data-walker-panel="t"`, and
       zero overflow / clean end-first shedding across `1100`, `700`, and `460 px` in
       both light and dark themes with `≥ 4.5:1` WCAG AA text contrast across all 8
       `--bob-hue-*` tokens.
   - Update `bob-plugins/scripts/preview-bracket-mode.cjs` to sweep
     `[null, "s", "t", "w", "n", "b"]`.
   - Run `node scripts/preview-walker-footer.cjs` and verify every assertion and
     contrast check passes.

2. **Manifests, bundle ceilings, and plugin sync (`bob-plugins`):**
   - Bump `version` in `plugins/bob-ledger-tools/manifest.json` and
     `plugins/bob-navigation-hotkeys/manifest.json` (and update their descriptions
     concisely for Today Walk).
   - Run `npm run build` and `npm run docs:gen`.
   - Run `npm test` — if `test-plugin-bundle-budgets.cjs` reports `bob-ledger-tools` (or
     `bob-navigation-hotkeys`) exceeded its checked-in ceiling solely from shipped Today
     Walk code, re-baseline that entry in `scripts/plugin-bundle-budgets.json` using the
     documented `ceil(bytes * 1.05)` policy with exact bytes and SHA, then re-run
     `npm test` and `npm run validate`.
   - Deploy built plugins to `~/bob/` with `bob plugins sync` (following the
     overwrite-refusal rules in `bob-plugins/AGENTS.md`).

3. **Documentation (`bob-plugins/docs/` & `bob-cli/docs/`):**
   - In `bob-plugins/docs/` (source of truth for mounted plugin docs):
     - `docs/bob-navigation-hotkeys.md`: add a Today Walk (`]t` / `[t`, `]T` / `[T`)
       section, update the bracket-repeat and `[[ s t w n b ]]` selector documentation,
       and regenerate command inventory via `npm run docs:gen`.
     - `docs/bob-ledger-tools.md`: document the `t` walker footer panel states, hue
       rules, and shedding.
     - `docs/develop/plugin-apis.md`: document `bob-ledger-tools` `api.todayWalk` v1 and
       `bob-navigation-hotkeys` `api.walkMode` v8.
   - In `bob-cli/docs/`:
     - `docs/walks.md`: note that `t` (Today walk) is intentionally attention-free like
       `n` and stays out of `bob walks` schema 1.
     - `docs/today-marks.md`: cross-link the `]t` Today walk as the forward counterpart
       to `🍅` Mod+click / _Go to today's Task Link_.
   - Run `npm run docs:check` (from `bob-plugins`, with `BOB_CLI_DIR` set to the
     `bob-cli` checkout) and `just docs-check` (from `bob-cli`).

4. **Vault vimrc bindings (`~/bob/obsidian_vimrc.md`):**
   - Add `exmap` + `nnoremap` mappings right between the `]s` and `]w` blocks:
     ```vim
     " ]t / [t walk open tasks linked under today's open Pomodoros; ]T / [T jump to the next / previous occupied open Pomodoro.
     exmap bob_next_today_task obcommand bob-navigation-hotkeys:jump-to-next-today-task
     exmap bob_prev_today_task obcommand bob-navigation-hotkeys:jump-to-prev-today-task
     exmap bob_next_today_pomodoro obcommand bob-navigation-hotkeys:jump-to-next-today-pomodoro
     exmap bob_prev_today_pomodoro obcommand bob-navigation-hotkeys:jump-to-prev-today-pomodoro
     nnoremap ]t :bob_next_today_task<CR>
     nnoremap [t :bob_prev_today_task<CR>
     nnoremap ]T :bob_next_today_pomodoro<CR>
     nnoremap [T :bob_prev_today_pomodoro<CR>
     ```
   - Update the `]]` / `[[` and `]}` / `[{` header comments in `~/bob/obsidian_vimrc.md`
     to include `]t` today and `]T` / `[T` Pomodoros.

5. **SASE Memory updates (through `/sase_memory_write`, gated strictly by accepted
   memory decisions):**

   > [!decision] memory_glossary_today_walk Create `sase/memory/glossary/today-walk.md`
   > (`title: Today Walk`, `aliases: [t walk, today bracket walk]`,
   > `summary: The ]t / [t bracket walk over open tasks linked under today's open Pomodoros, grouped by Pomodoro (]T / [T).`)
   > defining Today Walk with `[[task-link]]`, `[[pomodoro]]`,
   > `[[decisions:today-is-read-from-the-ledger]]`, `[[snoozed-task]]`,
   > `[[walker-footer]]`, `[[task-type]]`, and `[[link-walk]]` links (reflecting the
   > accepted `running_behavior` and `daily_pomodoro_origin` choices), then run
   > `sase memory init`.

   > [!decision] memory_glossary_walker_footer Update
   > `sase/memory/glossary/walker-footer.md` to state five persisted bracket families
   > (`s` / `t` / `w` / `n` / `b`), describe the `t` today footer member alongside `s`,
   > `w`, `n`, and `b`, and update the selector notation to `[[ s t w n b ]]`, then run
   > `sase memory init`.

   > [!decision] memory_decision_today_walk Author
   > `sase/memory/decisions/today-walk-is-ledger-navigation.md` summarizing Today Walk's
   > ledger-only navigation contract (citing
   > `research:202612/today_walk/today_walk__final.md` and the landed commits/docs),
   > then run `sase memory init`.

   > [!decision] memory_decision_today_walk = no Leave the `decisions` web unchanged. If
   > the epic decisions were not human-reviewed (`decided_by != reviewer`), record a
   > `PROPOSED FOLLOW-UP:` note on this phase bead per `/sase_memory_write`; if a human
   > reviewer declined it, file nothing.

   _(Note: The research report also suggested adding `]t` to the contrast list in
   `glossary:link-walk`. That optional wording polish is intentionally left out of scope
   here — it was not requested on `^today-walk`, fixes no strictly false claim, and
   cannot take a separate `default: false` toggle because `glossary:link-walk` and
   `glossary:walker-footer` mutually link each other in the `glossary` web.)_

#### Verification

- `bob-plugins`: `npm run build`, `npm test`, `npm run validate`,
  `node scripts/preview-walker-footer.cjs`, `npm run docs:check`, and
  `bob plugins sync`.
- `bob-cli`: `just docs-check` (and `sase memory check` if any memory decision was
  accepted).
- `~/bob/obsidian_vimrc.md`: verify all four `exmap`/`nnoremap` lines match exact
  `bob-navigation-hotkeys` command IDs with no conflicts.
