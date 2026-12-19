---
tier: tale
size: medium
title: Finish Today Walk footer, notice, and group-jump gaps and land bob-cli-112
goal:
  Close the remaining Today Walk (bob-cli-112) implementation gaps in bob-plugins
  (complete the t walker footer panel to match plan:202612/today_walk.md and
  daily_pomodoro_origin = dive, fix five bob-navigation-hotkeys group-jump and
  landing-toast bugs, update tests, Chromium preview, docs, and vault sync) and finish
  closing out epic bead bob-cli-112.
proposed_by: bbugyi200.apollo.bob-cli-112.land
proposed_with: agy/gemini-4-neon-high
bead: bob-cli-112
status: done
---

- **PARENT:**
  [202612/today_walk.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/today_walk.md)
- **BEAD:**
  [bob-cli-112](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-112/README.md)
- **AGENTS:**
  - [bbugyi200.apollo.bob-cli-112.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-112.land.md)
- **COMMITS:**
  - [f0cc130](https://github.com/bobs-org/bob-plugins/commit/f0cc1302c13d0287e6816c109ad923a8b2502ea0)
    — feat(today-walk): complete footer and navigation

# Finish Today Walk (`bob-cli-112`) Gaps and Land Epic

The `bob-cli-112` landing audit verified Phases 1–4 across `bob-plugins`, `bob-cli`, and
`~/bob/obsidian_vimrc.md` and found concrete remaining epic work in `bob-plugins` before
`bob-cli-112` can close cleanly:

- **Phase 2 (`bob-ledger-tools` `t` walker footer)** landed a simplified placeholder
  view in `plugins/bob-ledger-tools/src/123a-today-walker-footer.js` that omits
  wrap-ordered remaining Pomodoro groups, daily-note `## Pomodoros` dive hints
  (`]] open task` / `]] enter`), the off-task `]] next` + `Alt+P` `quickRoll` state,
  Work Log / created age and priority detail fields, blocked/done hints, `No plan yet` /
  `Today clear` `mode: "clear"` states, singular `1 session`, per-context/group
  `data-theme-hue` painting, icon sizing, `forced-colors` CSS, and a dedicated footer
  unit test file.
- **Phase 3 (`bob-navigation-hotkeys`)** has five concrete defects in
  `544a-today-walk-model.js`, `544b-today-walk-notice.js`, `544c-plugin-today-walk.js`,
  and `styles.css`: duplicate-only Pomodoro `]T` / `[T` origin fallback, unformatted RFC
  3339 `nextWakeAt` in empty toasts, missing `"Today"` note chip for daily-note tasks,
  missing `is-current-group` dot opacity, and untinted / mispositioned proportional bar
  segments and caret (`> 30` tasks), plus exempt left-border hue suppression.

All three `PROPOSED FOLLOW-UP:` entries from `bob-cli-112.1` and `bob-cli-112.4` have
already been triaged and recorded on `bob-cli-112` (`bob-cli-10f` +1, `bob-cli-sh` +1,
`bob-cli-113` `DISCOVERED ISSUE` note). Do not re-triage them and do not modify any
`sase/memory/` files.

## Governing Decisions

- `decisions:today-is-read-from-the-ledger` — Today membership and ordering remain
  strictly read-only over dedicated Task Links under today's open Pomodoros;
  `## Snoozed` rows stay out until woken.
- `decisions:review-attention-follows-the-walk`, `decisions:w-count-reads-lane-excess`,
  `decisions:idle-capture-mirrors-walk-attention` — `t` stays strictly attention-free;
  never push `t` attention to `api.walkMode` or change `bob walks`.
- `decisions:tree-notes-walk-sibling-rings` — `t` mirrors `n` as a strictly read-only,
  navigation-only bracket walk.
- `decisions:theme-hue-is-config-pin-exempt-area-hash` — exempt (`PLAN`) and unnamed
  Pomodoros stay muted (`null` hue / `--text-muted`) rather than carrying a saturated
  theme hue.
- **Final epic decisions on `bob-cli-112`:** `running_behavior = running_entry` and
  `daily_pomodoro_origin = dive`.

## Repository Setup

Open `bob-plugins` via `/sase_repo`
(`sase repo open bob-plugins -r "Finish bob-cli-112 Today Walk footer, notice, and group-jump gaps"`)
and read its `AGENTS.md` before editing. Every hand-edited `src/` fragment MUST stay
`≤ 1,000` lines; never hand-edit generated `main.js` files.

## Implementation Steps

### 1. Complete `t` walker footer panel in `bob-ledger-tools` (`bob-plugins`)

1. **`plugins/bob-ledger-tools/src/123a-today-walker-footer.js`** (keep `≤ 1,000`
   lines):
   - Implement the full 4-case `todayWalkerFooterView(snapshot, options = {})` matching
     `plan:202612/today_walk.md` Phase 2 and `daily_pomodoro_origin = dive`:
     - Loading / unavailable: return `freshnessFooterHiddenView()` when
       `Number.isInteger(options.navVersion) && options.navVersion < 8`,
       `options.hidden === true`, or `!snapshot || snapshot.available !== true`.
     - Shared helpers:
       - Meter (`counts.linksOver` → `${linksCount}/${linksCap} links` with
         `meterOver: true`, `meterTone: "warn"`; else `counts.snoozed > 0` →
         `⏰ ${counts.snoozed} snoozed`; else
         `sessions === 1 ? "1 session" : "${sessions} sessions"`).
       - `todayWalkerFooterNextWake(value)`: extract `HH:MM` from RFC 3339
         (`T(\d{2}):(\d{2})`) or preserve bare `HH:MM`, returning `next HH:MM` (or
         `""`).
       - `todayWalkerFooterGroupToken(group)`: builds
         `{ key: group.id, label: (group.running ? "▶ " : "") + (group.displayLabel || group.label), count: group.count, themeHue: group.exempt || group.unnamed ? null : validHue(group.baseHue), running: group.running === true }`.
       - Wrap-ordered remaining occupied groups from `currentGroupIndex`:
         `(g + 1) .. (G - 1), 0 .. (g - 1)` when `currentGroupIndex >= 0`, or all
         occupied groups in ring order `0 .. (G - 1)` when off-task. Set `groups` to the
         array of tokens and `groupsText` to their compact joined summary for `paintKey`
         and tooltips.
       - `todayWalkerFooterContextHue(group)`: returns `null` when
         `!group || group.exempt === true || group.unnamed === true`, else the validated
         hue in `TODAY_WALKER_FOOTER_HUES`.
     - **Case 1 — Task-definition match** (`freshnessMatchQueueCursor(entries, cursor)`
       or direct `path + lineNumber === line0` match when `sourceLine` is omitted in
       unit tests):
       - `dueText = "Today ${entry.rank}/${entry.total || total}"`
       - `contextText = (group && group.running ? "▶ " : "") + groupLabel + " " + entry.groupRank + "/" + entry.groupTotal`
         (using `group.displayLabel` so repeated Pomodoro names show `BUILD #1` /
         `BUILD #2`).
       - `contextHue = todayWalkerFooterContextHue(group)`
       - `detailText` by strict priority:
         1. `group.range` when `group && group.running && group.range`
         2. `"◌ off-clock"` when `entry.offClock === true`
         3. `entry.alsoRunningRange ? "Also ▶ " + entry.alsoRunningRange : "+${entry.extraGroups} more"`
            when `entry.alsoRunningRange` or `entry.extraGroups > 0`
         4. `laneWalkerFooterAgeLabel("worked", options.workLog.date, todayText)` when
            `options.workLog && options.workLog.date`
         5. `laneWalkerFooterAgeLabel("created", entry.created, todayText)` when
            `entry.created`
         6. `""` otherwise.
       - `hintText = entry.isBlocked ? "Ctrl+Shift+B deps" : "Ctrl+Enter done"`
       - `groups`: wrap-ordered remaining occupied groups (excluding
         `entry.groupIndex`).
       - `mode: "today"`.
     - **Case 2 — Daily-note `## Pomodoros` cursor (`daily_pomodoro_origin = dive`)**
       when
       `cursor && snapshot.dailyPath && sameVaultPath(cursor.path, snapshot.dailyPath)`
       (or exact path equality) and `Number.isInteger(cursor.line0)`:
       - Let `line1 = cursor.line0 + 1`.
       - If `ledgerMap.linksByLine[line1]` hits an entry (`entryIndex >= 0`):
         - Resolve `entry = entries[hit.entryIndex]` and its group (preferring
           `hit.groupIndex >= 0 ? groups[hit.groupIndex] : groups[entry.groupIndex]`).
         - Render `dueText = "Today ${total}"`,
           `contextText = (group && group.running ? "▶ " : "") + groupLabel + " " + entry.groupRank + "/" + entry.groupTotal`,
           `contextHue = todayWalkerFooterContextHue(group)`, `detailText = ""`,
           `hintText = "]] open task"`, `groups` = wrap-ordered remaining occupied
           groups from that group, and `meterText`, `mode: "today"`.
       - Else if `ledgerMap.entrySpanByLine[line1]` hits an occupied Pomodoro
         (`span.groupIndex >= 0` and `groups[span.groupIndex]`):
         - Render `dueText = "Today ${total}"`,
           `contextText = (group.running ? "▶ " : "") + groupLabel`,
           `contextHue = todayWalkerFooterContextHue(group)`, `detailText = ""`,
           `hintText = "]] enter"`, `groups` = wrap-ordered remaining occupied groups
           from `span.groupIndex`, and `meterText`, `mode: "today"`.
     - **Case 3 — Off-task with nonempty queue (`entries.length > 0`)**:
       - `dueText = "Today ${total}"`, `contextText = "]] next"`, `contextHue = null`,
         `detailText = ""`,
         `hintText = options.quickRoll && typeof options.quickRoll.compact === "string" ? options.quickRoll.compact : ""`,
         `groups` = all occupied groups in ring order, and `meterText`, `mode: "today"`.
     - **Case 4 — Calm empty states (`entries.length === 0`, `mode: "clear"`)**:
       - `!counts.hasSection`: `dueText = "No plan yet"`, `contextText = ""`,
         `detailText = ""`, `hintText = ""`, `groups = []`, `meterText = ""`,
         `mode: "clear"`.
       - `counts.hasSection && snoozed > 0`: `dueText = "Today clear"`,
         `contextText = "⏰ ${snoozed} snoozed"`, `detailText = ""`,
         `hintText = nextWake`, `groups = []`, `meterText = ""`, `mode: "clear"`.
       - `counts.hasSection && snoozed === 0`: `dueText = "Today clear"`,
         `contextText = ""`, `detailText = ""`,
         `hintText = unresolved > 0 ? (unresolved === 1 ? "1 link unresolved" : "${unresolved} links unresolved") : "]w pulls from lanes"`,
         `groups = []`, `meterText = ""`, `mode: "clear"`.
   - Export and implement `freshnessFooterPaintTodayAttributes(el, parts, view)`:
     - When `view && view.visible && view.panel === "today"`:
       - Set or remove `data-theme-hue` on `parts.context` from `view.contextHue` (only
         when non-empty).
       - Toggle `.bob-freshness-meter-over` (alongside `.bob-freshness-meter-warn`) on
         `parts.meter` from `Boolean(view.meterOver || view.meterTone === "warn")`.
     - Otherwise remove `data-theme-hue` from `parts.context` and remove
       `.bob-freshness-meter-over` from `parts.meter`.
   - Update `todayWalkerFooterRequest(plugin)`:
     - Match `route.mode === "w"` in `240-plugin-freshness-status.js`: call
       `plugin.freshnessFooterCursor(false)` first; only call
       `plugin.freshnessFooterCursor(true)` when on a matched Today task or a
       previewable task line (`POMODORO_CLOCK_TASK_LINE_RE`), reading
       `laneWalkerFooterReadLatestWorkLog(source.sourceLines, current.lineNumber)` for a
       matched task and
       `navApi.quickRoll.preview({ lines: source.sourceLines, line: source.line0 })` for
       an off-Today previewable task line.
     - Pass `{ navVersion, cursor, workLog, quickRoll, todayText: snapshot.date }` to
       `todayWalkerFooterView`.
     - Include `view.mode`, `view.contextHue`, `view.meterTone`, `view.meterOver`, and
       `view.groupsText` in `paintKey`.

2. **`plugins/bob-ledger-tools/src/121-freshness-footer-paint.js`** (currently 982
   lines; stay `≤ 1,000` lines):
   - In `freshnessFooterPaintGroups`: when `group && group.themeHue`, set
     `data-theme-hue` on `token` (else remove it).
   - In `freshnessFooterPaint`: replace the inline `data-today-hue` block with a call to
     `freshnessFooterPaintTodayAttributes(el, parts, view)` (net line delta `≤ +5`,
     keeping file under 990 lines).
   - Export `freshnessFooterPaintTodayAttributes` from
     `plugins/bob-ledger-tools/src/361b-exports-today-walker-footer.js` (or
     `398-today-walk-exports.js`).

3. **`plugins/bob-ledger-tools/styles.css`**:
   - Add
     `.bob-freshness[data-walker-panel="t"] .bob-freshness-icon { font-size: 0.92em; line-height: 1; vertical-align: -0.06em; }`
     and keep `font-variant-numeric: tabular-nums` on
     `.bob-freshness[data-walker-panel="t"]`.
   - Route `.bob-freshness[data-walker-panel="t"] [data-theme-hue="<hue>"]` (covering
     `parts.context` and `.bob-freshness-group` tokens for all 8 hues: `aqua`, `blue`,
     `green`, `magenta`, `orange`, `red`, `violet`, `yellow`, referencing
     `var(--bob-hue-<hue>, var(--bob-area-<hue>, var(--interactive-accent)))`) through
     `.bob-freshness`'s OKLCH lightness normalizer
     (`oklch(from var(--bob-today-footer-hue) var(--bob-review-ink-l) min(c, 0.16) h)`)
     with sRGB `color-mix(in srgb, var(--bob-today-footer-hue) 60%, var(--text-normal))`
     fallback, so every hue achieves `≥ 4.5:1` contrast in both light and dark themes
     while `.bob-freshness-due` and exempt/unnamed groups remain calm neutral ink.
   - Style
     `.bob-freshness[data-walker-panel="t"] .bob-freshness-meter.bob-freshness-meter-over`
     (and `.bob-freshness-meter-warn`) with the normalized red ink.
   - Add `@media (forced-colors: active)` rules for
     `.bob-freshness[data-walker-panel="t"]` so hues defer cleanly to system
     `CanvasText` / `Highlight`.

### 2. Fix remaining `bob-navigation-hotkeys` Today Walk defects (`bob-plugins`)

1. **`plugins/bob-navigation-hotkeys/src/544a-today-walk-model.js`**:
   - In `resolveTodayWalkOrigin` Tier 2 (`daily-link`): when `hit.groupIndex >= 0`, use
     `hit.groupIndex`; only fall back to `todayWalkGroupIndexOfEntry(queue, entryIndex)`
     when `!groupJump`. When `groupJump === true` and `hit.groupIndex < 0` (cursor sits
     on a duplicate Task Link inside a duplicate-only Pomodoro), preserve
     `groupIndex = -1` so `]T` / `[T` step from the enclosing Pomodoro's ledger
     position.
   - In `planTodayWalkGroupJump`: treat `origin.kind === "daily-link"` with
     `origin.groupIndex < 0` identically to `origin.kind === "daily-header"` with an
     empty header, reading `queue.ledgerMap.entrySpanByLine[cursor.line]` as `ringHint`
     for `stepTodayWalkOccupiedGroup`.

2. **`plugins/bob-navigation-hotkeys/src/544b-today-walk-notice.js`** and
   **`plugins/bob-navigation-hotkeys/src/544c-plugin-today-walk.js`** and
   **`plugins/bob-navigation-hotkeys/styles.css`**:
   - Add `todayWalkFormatWakeClock(value)` extracting `HH:MM` from RFC 3339
     (`T(\d{2}):(\d{2})`) or keeping bare `HH:MM`, and use it in
     `buildTodayWalkEmptyNoticeModel` and `renderTodayWalkEmptyFragment` so empty toasts
     render `next 14:30` instead of raw ISO timestamps.
   - In `buildTodayWalkNoticeModel`: accept `context.dailyPath` and set
     `noteName = "Today"` when `sameVaultPath(entry.path, context.dailyPath)` (falling
     back to `todayWalkNoteName(entry.path)`). Pass `dailyPath: queue.dailyPath` from
     `544c-plugin-today-walk.js`.
   - In `buildTodayWalkNoticeModel` / `renderTodayWalkNoticeFragment`: carry
     `groupExempt: entry && entry.groupExempt === true` and suppress the left accent
     border hue (`var(--text-muted)`) when `model.groupExempt === true` or
     `!model.groupHue`.
   - In `renderTodayWalkNoticeFragment`:
     - On the dot rail (`≤ 30` tasks): add `is-current-group` to non-current dots whose
       `dot.groupId === model.groupId`, and add
       `.bob-nh-today-walk-dot.is-current-group { opacity: 0.55; }` in
       `plugins/bob-navigation-hotkeys/styles.css`.
     - On the proportional bar (`> 30` tasks): set each segment's color via
       `style="flex-grow: ${count}; color: ${todayWalkNoticeHueStyle(segment.hue)}"`,
       and append `.bob-nh-today-walk-caret` **inside** the active `seg` (which has
       `position: relative`) with
       `style="left: calc(${((Math.max(1, model.groupRank) - 0.5) / Math.max(1, model.groupTotal)) * 100}% - 1px)"`.

### 3. Update tests, Chromium preview (`TW16`), docs, bundle budgets, and vault sync

1. **Unit tests (`bob-plugins`)**:
   - Create `scripts/test-ledger-tools-today-walker-footer.cjs` and register it in
     `bob-plugins/package.json` under `test:unit`. Cover every `t` walker footer state:
     running task (`▶`, `range`), queued task (Work Log / created age), off-clock,
     `+N more` / `Also ▶ …`, blocked hint (`Ctrl+Shift+B deps`), exempt/unnamed `null`
     hue, daily-note Task Link (`]] open task`), daily-note Pomodoro header
     (`]] enter`), off-task (`Today N · ]] next` + `Alt+P` `quickRoll.compact`),
     wrap-ordered remaining groups, `#1`/`#2` disambiguation, `1 session` vs
     `M sessions`, snoozed meter, over-cap red meter (`meterOver`), `No plan yet`,
     `Today clear` (with snoozed + RFC 3339 `nextWakeAt`, with unresolved links, and
     empty `]w pulls from lanes`), loading hidden, `data-theme-hue` DOM attributes on
     `parts.context` and group tokens, and end-first width shedding
     (`freshnessFooterFit`).
   - Update existing assertions in `scripts/test-ledger-tools-walker-footer.cjs` to
     match the completed `t` footer contract.
   - Extend `scripts/test-navigation-today-walk.cjs` with unit tests for all five Phase
     3 fixes: duplicate link in a duplicate-only Pomodoro `]T` / `[T`, RFC 3339
     `nextWakeAt` formatting in empty toast, `dailyPath` → `"Today"` note chip, exempt
     left-border suppression, dot `is-current-group` class, and proportional bar hue +
     in-segment caret positioning.
2. **Chromium preview (`TW16`)**:
   - Update `bob-plugins/scripts/preview-walker-footer.template.html` and
     `bob-plugins/scripts/preview-walker-footer.cjs` to exercise the full `t` walker
     footer (context + per-group `data-theme-hue` contrast `≥ 4.5:1` across all 8 hues
     in light and dark at `1100`, `700`, and `460 px`, daily-note dive, off-task,
     `No plan yet`, `Today clear`, and 5-mode `s/t/w/n/b` integrated sweep).
   - Run `node scripts/preview-walker-footer.cjs` and confirm every `t-*` and 5-mode
     integrated assertion passes (the 12 pre-existing `n-create` checks are tracked by
     `bob-cli-sh`).
3. **Docs, build, budgets, and sync**:
   - Update `bob-plugins/docs/bob-ledger-tools.md` to accurately describe the completed
     `t` walker footer (groups, daily-note `]] open task` / `]] enter`, off-task
     `]] next` + `Alt+P`, `No plan yet` / `Today clear`, `data-theme-hue`) and fix the
     stale `[[ s w n b ]]` on line 334 to `[[ s t w n b ]]`.
   - Run `npm run build` and `npm run docs:gen` in `bob-plugins`.
   - Run
     `node --test --require ./scripts/hermetic-bob-env.cjs scripts/test-plugin-bundle-budgets.cjs`
     — if `bob-ledger-tools` or `bob-navigation-hotkeys` exceeds its checked-in ceiling
     from this change, re-baseline it in `scripts/plugin-bundle-budgets.json` using the
     `ceil(bytes * 1.05)` policy with exact bytes and SHA.
   - Run `npm run validate`, all Today Walk and walker-footer unit tests (plus
     `test-navigation-bracket-mode-indicator.cjs`, `test-navigation-bracket-repeat.cjs`,
     `test-navigation-period-links.cjs`, `test-navigation-group-links.cjs`,
     `test-plugin-bundle-budgets.cjs`), `npm run docs:check` (with `BOB_CLI_DIR` set to
     the `bob-cli` workspace checkout), and `bob plugins sync` (following the
     overwrite-refusal rules in `bob-plugins/AGENTS.md`).
   - Run `just check` in `bob-cli` (do NOT run `just check-full`). Note: `bob-cli`
     currently has a pre-existing `bob-docs lint` failure on `BOB_YOUTUBE_API_KEY` from
     active epic `bob-cli-113` (`e4d35479`), which is unrelated to `bob-cli-112`.

### 4. Close out epic bead `bob-cli-112`

Execute these exact closeout steps in the same turn as the code changes above (never
wait for push/CI, and never use `--force` merely to make close succeed):

1. Run `sase bead epic-symbols bob-cli-112`. If any `--epic-symbol` entries appear,
   resolve them (wire up, privatize, add a non-test pragma, or delete per the Symvision
   epic-whitelist policy) or re-key only if a still-open later bead requires the
   exemption.
2. Close `bob-cli-112` normally (it has no `parent_bead`):
   ```bash
   sase bead close bob-cli-112 --note "Verified all four phases of Today Walk (bob-cli-112) across bob-plugins, bob-cli, and ~/bob/obsidian_vimrc.md; closed remaining Phase 2 t-walker-footer spec/decision gaps and Phase 3 group-jump/notice defects; verified unit tests, TW16 Chromium light/dark contrast, docs, bundle budgets, and bob plugins sync. Pre-existing follow-ups triaged earlier by the land agent: bob-cli-10f (+1), bob-cli-sh (+1), and bob-cli-113 (DISCOVERED ISSUE note)."
   ```
3. Run `just symvision` in `bob-cli` to confirm the Symvision whitelist is clean.
4. Read the `PLAN` path from
   `sase bead read bob-cli-112 -r "Need plan file path to mark done"`
   (`sase/repos/plans/202612/today_walk.md`) and update `status: wip` to `status: done`
   in its YAML frontmatter.
