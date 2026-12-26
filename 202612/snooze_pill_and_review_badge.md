---
tier: tale
size: medium
title: Move the snooze chip to the day card and draw REVIEW on the dash
goal:
  Today's snoozes show as a pill beside TODAY on the day card, the daily badges fit on
  one line, and every daily badge also shows on dash.md without a vault edit.
decisions:
  memory_day_card_glossary:
    ask: Should the "Day and Period Card" glossary note also mention the snooze pill?
    default: false
    memory:
      - glossary:intention-card
    answer: true
proposed_by: bbugyi200.athena.bob-cli-17x--review
proposed_with: codex/gpt-6.3-astra
bead: bob-cli-17x
decided_by: reviewer
decided_via: telegram
create_time: 2026-12-26 11:48:51
status: wip
---

- **BEAD:**
  [bob-cli-17x](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-17x/README.md)

# Move the snooze chip to the day card and draw REVIEW on the dash

Task bead: `bob-cli-17x`. The code is in the linked repo `bob-plugins`
(`plugins/bob-ledger-tools`). The behavior docs are in `bob-cli`. Open `bob-plugins`
with `/sase_repo` and read its `AGENTS.md` first. The bead requires Bryan's vault to
stay read-only, including during tests and deployment checks.

## What Bryan asked for

1. Move the snooze chip (`⏰ 1 · 12:00`) out of the daily badge row and into the day
   card, if that is a good idea.
2. Add the REVIEW badge to the dash, between TODAY and WIP.
3. The goal: every colored badge in a daily note is also on the dash, and the daily
   badges fit on one line.

His screenshot shows that "stats dash" means the Work row on `dash.md`. It does not mean
`dash_stats.md`, which the glossary calls the Stats Dash.

## What I found

- **Moving the chip is a good idea.** The five Work badges show counts against limits
  (`n/cap`). Snoozes have a clock time and no limit. At Bryan's width the day card's
  title row appears to have room for them without getting taller.
- **The REVIEW badge already works, but `dash.md` never calls it.** The REVIEW lane work
  left three `dash.md` edits for Bryan to paste, and they were never made. This bead
  also forbids vault edits. The plugin therefore has to draw the badge itself.
- **REVIEW's link is broken today.** The daily badge opens `dash#REVIEW Tasks`, a
  heading that `dash.md` does not have. Those tasks are listed under `PENDING Tasks`.
- **Widths, from a mock using the real stylesheet, scaled to Bryan's screenshot.** The
  daily block is about 33.6em wide.

| Row at Bryan's width                | Fits on one line?                         |
| ----------------------------------- | ----------------------------------------- |
| Five daily badges, two-digit counts | Yes, with room to spare                   |
| Six daily badges (CROWDED is red)   | Only with slightly tighter spacing        |
| Dash Work row with REVIEW added     | Barely today; two-digit counts would wrap |

## Design

```text
┌ SAT ┐ DAY · W52 · 2026
│ 26  │ Sat, Dec 26, 2026  (TODAY) (⏰ 1 · 12:00)

[TODAY 7/13] [REVIEW 3/13] [WIP 5/13] [NEXT 12/21] [READY 12/34]
★ WRITE · BUILD · READ   ○ sase_blog 4  ○ sase_bob 1
```

### 1. The snooze pill on the day card

- It sits in the title row right after TODAY and uses the same pill shape and height.
- It keeps the chip's exact text and tooltip. Use a violet tint unless at least one row
  is due, then amber. A blocked-only queue shows just the alarm and count. TODAY stays
  the stronger pill.
- Clicking it, or pressing Enter or Space on it, jumps to `## Snoozed`. Pressing the
  mouse on it must not move the editor's cursor.
- It appears only on today's card, and only while something is snoozed. An empty queue
  leaves no gap.

**One home at a time.** Keep drawing the fallback chip. Hide it only in the daily note's
own block while its pill is mounted. Mobile, other notes, embeds and hover previews keep
the chip. Exclude nested surfaces from the rule so an outer pane's pill cannot hide an
embedded chip.

```css
:is(.cm-editor, .markdown-preview-view):has(.bob-day-card-snooze)
  .bob-plan-snoozed:not(
    :is(.markdown-embed, .internal-embed, .hover-popover, .canvas-node) *
  ) {
  display: none;
}
```

Remove the pill node when empty. A hidden placeholder would still match `:has()`. If
Reading detaches the header while the block remains mounted, the chip reappears until
the header returns. A card mounted in the body still counts.

### 2. One line of badges

- Wrap the badges in `.bob-plan-badges`, a full-width first line inside `.bob-plan`. The
  ★ types and root notes always start on the line below. The lint lines stay direct
  children of `.bob-plan`.
- When space is short, a container query tightens the gap, padding, letter spacing and
  font size (about 6%). Start at `31em`, or `38em` when CROWDED is in the row, then
  adjust those numbers in real Obsidian. In narrower panes the row still wraps; nothing
  is cut off.

### 3. REVIEW on the dash, with no vault edit

- `dash.md` already asks the plugin for the `pending` badge. When it does, and that row
  has no REVIEW badge, the plugin draws REVIEW first. It lands between TODAY and WIP and
  gets the same live updates.
- If Bryan later adds `"review"` to his script, the plugin sees that badge and adds no
  second one. Redraws never duplicate it either.
- REVIEW's link, in daily notes and on the dash, opens `REVIEW Tasks` when `dash.md` has
  that heading. If the heading is known to be missing, it opens `PENDING Tasks`, where
  those tasks are listed. The accessible label names the heading it will open.
- When the Work row contains REVIEW, the plugin's stylesheet tightens the row (gap, chip
  padding, about 5% on font size) so that two-digit counts fit at Bryan's width.

### Rules this follows

- `decisions:review-is-read-from-the-agent`: REVIEW stays a computed lane; nothing is
  stored.
- `decisions:pending-badge-says-wip`: the WIP label and its `PENDING Tasks` link stay.
- `decisions:today-is-read-from-the-ledger`: snoozed tasks still do not count in TODAY.
- `decisions:note-ready-cap-counts-the-lane`: CROWDED keeps its place and its rule of
  showing in daily notes only while red.

`bob-cli-16f` (open a grouped list from the REVIEW badge) stays separate work.

## Steps

### bob-plugins: `plugins/bob-ledger-tools`

Fragments may not exceed 1000 lines, and `180-plugin-plan-and-ready.js` (997),
`290-plugin-today-and-location.js` (982) and `340-…` (978) are nearly full. Put new code
in new fragments, listed in `src/fragments.json`, with new mixins added in
`310-install-methods.js`. Never edit `main.js` by hand.

1. **Pill** (new fragment next to `290c-snoozed-plan-chip.js`).
   - Reuse the daily read and stale-read guard in `290a-snoozed-today-cache.js`. In
     `rebuildSnoozedCache`, keep the input text privately with the classified rows while
     needed for clock resolution. Leave `api.snoozed` unchanged. This avoids a second
     asynchronous read and a separate meter cache.
   - Build the display synchronously with
     `snoozedPlanDataForRender(planBlockTasks(this.app), content, dailyPath, now)` and
     `snoozePlanMeterModel`. Follow `planBlockModel`'s mapping of `snoozedAvailable`,
     `snoozedQueue` and `snoozedTodayCount` to `available`, `queue` and `today_count`.
     Leave the block's forecast and lint behavior unchanged. Missing data stays neutral.
   - In `intentionCardBuildDom` (296b), paint immediately after TODAY in
     `.bob-property-card-title-row` when the day, date and daily path match. Follow
     `intentionCardDomGhost` for a native button and mousedown handling. Share the
     masked glyph, text, tooltip, accessible label and `jumpToSnoozedSection` action
     with `paintSnoozedPlanChip`. The existing anchor handles click but has no Space
     handler.
   - Call `refreshDayCardSnooze(now)` in `rerenderPlanBlocks()` before its early return.
     This runs for snooze changes, minute ticks, Tasks, Today and limit changes even
     without a block. Skip meter work when no relevant card exists. Isolate failures so
     the rest of the card and the badges still paint.
   - Walk `intentionCardSlotMap()` (296d) across windows. Update `entry.node` even for a
     parked Reading header. Body fallback entries have `node: null`, so find their cards
     under the entry's scope by `data-intention-source`. Clear stale pills on rollover.
     Keep the meter out of the card signature. Update only the button in place when
     text, tone or tooltip changes, retaining focus and binding the action just once.
2. **Badge row** in `paintPlanBlock`. Draw TODAY, the fallback snooze chip, the lanes,
   READY and CROWDED into `.bob-plan-badges`. Give `paintCrowdedPlanChip` (290d) the
   outer `.bob-plan` as its summary target. It currently appends the count to the paint
   host's `aria-label`, which would leave it out of the outer `role="status"` after
   wrapping.
3. **Dash** in `renderDashboardLaneBadge`.
   - Scope automatic pairing to `sourcePath` of `dash.md` and the actual Work host
     (`.dashboard-badges` with `aria-label="Work badges"`). Other callers still get the
     one lane requested. Return the WIP anchor for `pending` even when adding REVIEW.
   - Use the existing widget registration, refresh and component cleanup for both lanes.
     Reuse a REVIEW widget in that row for either call order, keeping it before WIP. On
     a replacement row let the existing component/lane cleanup retire the old widgets.
     The lane class is `.bob-plan-in-review`. NEW and ROTTEN use `.bob-plan-review`.
   - Resolve the target using cached headings for `dash.md`. Keep `REVIEW Tasks` while
     headings are unknown. Use `PENDING Tasks` when it is present and `REVIEW Tasks` is
     absent. Keep the existing default in calls without heading context. Apply this to
     both daily and dash anchors. Pass the heading through `dashboardLaneBadgeModel`
     (070) to both REVIEW text helpers (073a), including the unavailable state. In 180,
     refresh `href` alongside `aria-label` and resolve the current target on hover,
     click and keydown. The handlers now capture the initial heading. Preserve source
     path and modifier behavior.
4. **Styles** in `styles.css`: the pill (both tones, focus ring, forced colors, reduced
   motion, text contrast of at least 4.5:1 in light and dark), the hide rule, the badge
   row and the dash row. Scope the tighter dash spacing to Work with REVIEW and cover
   both the note's `.task-count-chip` (TODAY) and the plugin's `.bob-plan-chip` anchors.
5. Raise the plugin manifest's minor version and run `npm run build`. If the bundle
   budget fails, report the growth and follow that check's own instructions.

### Tests in bob-plugins

- **Pill.** Cover asleep, due, blocked-only, empty, unavailable, stale reads and
  midnight. Only today's day card qualifies. Test both mount orders, a day without a
  plan block, a parked header and a body fallback. Retime without changing membership,
  then change only the forecast tooltip. Assert stable card and button identity and one
  jump per activation. Both display toggles leave the meter available.
- **Badge row.** Expect TODAY, REVIEW, WIP, NEXT, READY, then CROWDED when red. Types,
  roots and lints stay outside the row. Update direct-child lookups in
  `scripts/test-ledger-tools-{review-lane,dashboard-parity,ready-badge,work-badge-tone}.cjs`.
  Keep summary and lint assertions on the outer block.
- **Dash.** Test the current `pending`, `next` calls, explicit `review` before or after
  `pending`, same-row and replacement-row redraws, live count changes and unload. Assert
  one REVIEW before WIP, no extra widgets on generic hosts, and no cross-pane
  interference. Include REVIEW in the Work integration test's label filter, which
  currently ignores it. Keep a self-contained test independent of `BOB_DASHBOARD_FILE`.
- **Parity.** Compare the five daily Work badges with the full Work row. Check red
  CROWDED against the dash's separate Review row.
- **Link.** Exercise unknown headings → PENDING only → both headings on a mounted
  widget. Check the actual opened and previewed links, href and accessible name,
  including `REVIEW –`. WIP always opens `PENDING Tasks`.

The shared fixture `tests/fixtures/snooze/marks.json` does not change, because the
chip's text, tone and tooltip do not change.

### Docs

- `bob-cli`
  - `docs/snooze-marks.md`: the pill, the one-home rule and the fallback. Keep the
    `#plan-chip` anchor working, because `docs/plan.md` links to it.
  - `docs/dashboard.md`: REVIEW now appears by itself, so remove the first `dash.md`
    edit. The other two become optional, for a separate REVIEW section. Describe the
    link fallback.
  - Update the meter references in `docs/snooze.md`, `docs/plan.md` and
    `docs/_meta/contracts.yml`. In `docs/plan.md` also fix the Today roots layout
    example and distinguish the optional separate REVIEW section from the automatic
    badge.
- `bob-plugins`: `docs/intention-card.md` (title block) and `docs/bob-ledger-tools.md`
  (badge paragraph). Document the Work host behavior in `docs/develop/plugin-apis.md`.
- After the manifest, docs and any approved glossary changes, run `just docs-gen` in
  `bob-cli` with `BOB_DOCS_BOB_PLUGINS_DIR` set to the opened checkout. It regenerates
  the contract table in `docs/README.md`, `docs/develop/contracts.md` and the plugin
  inventory checked by `npm run validate`.

> [!decision] memory_day_card_glossary Add one sentence to the `glossary:intention-card`
> note saying that today's card shows the snooze pill. Use `/sase_memory_write`, then
> run `sase memory init`. The note stays true without this, so the default is no.

## Check the result

1. In `bob-plugins`, run `npm ci` after checkout, then `npm run validate`,
   `npm run test:unit` and `npm run docs:check` with `BOB_CLI_DIR` set to this bob-cli
   checkout. That script already runs `just docs-check` with the linked plugin docs. Run
   `npm run test:perf` alone because load skews it. Those tests do not load CSS.
2. In `bob-cli`, run `sase tool run check` if anything besides docs changed.
3. In real Obsidian use only isolated scratch vaults. Extend
   `scripts/obsidian-snooze-marks-e2e.cjs`. Its visible chip, toggle and jump checks
   open `plan.md` and should stay. The daily fixture in
   `obsidian-snooze-marks-e2e-lib.cjs` has no `bob-plan` fence. Add one for the combined
   case, keeping the existing line-sensitive jump checks accurate. Capture light and
   dark in Live Preview and Reading. Check the following in each mode.
   - Today's card shows one pill beside TODAY with no extra title line at Bryan's width.
     The daily chip exists but has no layout box. An embedded block keeps its chip.
     Removing and restoring the card switches the daily chip back and forth. Click,
     Enter and Space each reveal the actual `## Snoozed` heading in both modes (the jump
     in 277c currently targets the editor, so check visible navigation).
   - Five badges with two-digit counts, and six with CROWDED, each sit on one line in a
     33.6em block. Reuse the geometry probe in `scripts/obsidian-review-rows-e2e.cjs`
     where helpful. Its forced letter spacing would override the new compact styling, so
     measure production CSS too.
   - The dash Work row, built with `dash.md`'s own calls and styles, fits two-digit
     counts on one line at the matching width (about 28em). Confirm both width estimates
     in Obsidian and check that narrower panes wrap without clipping.

   Check typing latency in Live Preview. If `:has()` slows typing, scope a data
   attribute to the pane and clear it on pill removal, header detachment and teardown.
   Inspect the screenshots. If Obsidian cannot run, say so in the return.

4. From `bob-plugins`, preview deployment with
   `bob plugins sync --repo "$PWD" --no-pull --dry-run -p bob-ledger-tools`. A bare sync
   writes plugin files and a stamp in Bryan's vault. Leave live deployment to Bryan.
   Never pass `-F`.

## Finish

Never edit a file in the vault, including `dash.md`. Record
`sase bead return bob-cli-17x` first, then run
`sase bead close bob-cli-17x --note "<what you verified>"`. Tell Bryan how to check it:
on the Mac, run `bob plugins sync` and reload Obsidian. Today's card should show the
pill beside TODAY when something is snoozed, the badges should fit on one line, and
`dash` should show REVIEW between TODAY and WIP.
