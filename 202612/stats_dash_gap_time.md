---
tier: tale
title: Complete Stats Dash Gap Time
goal:
  Show coverage, span bars, and actionable Gap time panels in Stats Dash and safely opt
  Bryan's overview in.
size: medium
proposed_by: bbugyi200.apollo.bob-cli-s8.9
proposed_with: codex/gpt-6-astra
bead: bob-cli-s8.9
status: done
---

- **PARENT:**
  [202611/gap_time.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/gap_time.md)
- **BEAD:**
  [bob-cli-s8.9](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-s8/bob-cli-s8.9.md)
- **AGENTS:**
  - [bbugyi200.apollo.bob-cli-s8.9](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-s8.9.md)
- **COMMITS:**
  - [243c4f3](https://github.com/bobs-org/bob-plugins/commit/243c4f3d95a4571d4449dc9639503d59fb1d7408)
    — feat(stats): add Gap Time coverage, gaps tiles, and span bars

# Complete Stats Dash Gap Time for bob-cli-s8.9

Implement the `stats-dash-gap-time` phase of `plan:202611/gap_time.md`, then verify and
close only `bob-cli-s8.9`. The dashboard must show how much of a day's span is recorded,
expose the largest gaps and doubtful rows, and let Bryan copy today's existing fill
tokens. A short recorded day must remain visibly short even when its coverage is 100%.

## Scope and evidence

This is one bounded implementation task. The assigned phase has no previous
implementation or remainder notes. Prerequisite `bob-cli-s8.8` is closed; its period
When charts landed in bob-plugins `bacf5d52`, following the shared Day Strip ribbon in
`f488a4c8`. Current plugin source has neither a `span` panel family nor a dedicated span
chart. The canonical Stats fixture already contains Gap Time producer fields. Reuse this
work.

The implementation is primarily in bob-plugins' `bob-ledger-tools`, with two bob-cli
documentation sections and one conditional chezmoi config change. Open linked
repositories using `/sase_repo` and read their `AGENTS.md`; paths below are relative to
each repository. All facts and interval semantics already exist in bob-cli. No Rust
engine, CLI grammar, schema, memory, or release changes are needed.

The parent epic's reviewer decisions are final: `offclock_fills = links` and all three
memory decisions are yes. This phase copies producer fill tokens unchanged and leaves
the authorized memory work to its sibling. Do not introduce or re-ask reviewer
decisions.

Governing records:

- `decisions:today-is-read-from-the-ledger`: retain the epic's read-time model; render
  reports without writing gap counters or session records.
- `decisions:off-clock-pomodoros-count-apart`: preserve the worked/off-clock
  distinction; both clocks count as tracked in Gap Time, while existing worked-time
  reports keep their meaning.
- `decisions:theme-hue-is-config-pin-exempt-area-hash`: use bob's supplied hues through
  the existing ribbon helpers, without new client inference.
- `decisions:bob-cli-releases-ride-a-daily-train`: additive optional fields, older-bob
  degradation, no Cargo version or CHANGELOG edits.

## Existing integration points

In `plugins/bob-ledger-tools/src/`, use these seams:

- `237-plugin-stats-models.js`: `statsTileModel` already accepts minutes and ratio
  units, report headline strings, colors, and direction metadata.
- `239-plugin-stats-chart-models.js` and `-render.js`: SVG geometry, focus selector,
  day/bucket selection, tooltip and keyboard behavior. Its current ratio domain is
  0–10000; a span chart needs a minutes domain instead.
- `239-plugin-stats-panel-models.js`: `statsPanelFamily` currently has no span branch.
  `239-plugin-stats-panel-render.js` dispatches family builders.
- `236-plugin-stats-data.js` and `-cache.js`: `apiStatsFetch`, request keys, caching,
  and `statsBuildArgs` support explicit date ranges and day grouping. Normal dashboard
  requests already use `stats show -a -f json`.
- `239-plugin-day-ribbon-model.js`, `-render.js`, and `-tick.js`: `dayRibbonBuild`,
  `dayRibbonRenderNode`, copy feedback, ledger jumps, and minute updates. The timer
  currently enumerates Day Strip records; the dashboard must be integrated explicitly,
  not assumed to tick already.
- `238-plugin-stats-block.js`: mount, repaint, visibility, and disposal. It is already
  990 lines; chart/data fragments also approach 1000.

Put substantial new logic in focused Stats span model/render/host fragments. Register
their source order, mixins, and test helper exports using the existing patterns. Keep
every hand-edited fragment at or below 1000 lines. Generate `main.js` with
`npm run build`; never edit it directly.

## Implementation

### 1. Tiles and span chart

Verify the generic tile path renders `coverage` as the supplied pooled ratio headline
(green, up is favorable) and `gaps` as supplied median-per-day minutes (gray, down is
favorable). Preserve quality and provisional treatment, the table/CSV semantics,
configured hiding, and the six-metric default overview. Do not calculate an average of
daily percentages or replace supplied displays.

For built-in `gaps` and `coverage` with `kind: span`, render the focus chart using the
matching coverage series' `num` (tracked minutes) and `den` (span minutes). Match points
by date and bucket end, not array index. A bar's full height is span, the solid lower
portion is tracked, and the upper remainder is bare gap. Use a shared minutes scale for
either focus metric. Preserve daily and grouped date axes and selection; coarser buckets
use their supplied pooled numerator and denominator. Never use summed session credits as
span.

Retain the focus selector, definition, responsive layout, missing-data hatch,
partial/today marks, pointer selection, arrows/Home/End/Enter, and day/bucket pinning.
Explain span/tracked/gaps/coverage in textual tooltips. A numeric zero gap is a real
recorded day; missing/null/invalid denominators are missing, not zero-height successes.
If the required coverage data is absent in an older or customized report, degrade safely
without inventing a span.

Do not draw ratio medians, quartile bands, or ratio prior values on a minutes axis. Keep
comparison values in their existing textual readouts; any prior geometry retained for
the span view must use that prior coverage series' own num/den. Other metric charts
retain their existing behavior.

### 2. Gap time family and selected-day detail

Add the `span` family and its builder, headed **Gap time**. Reuse the dashboard's
selected/pinned day. For that date, show:

- The existing shared ribbon, with bob's legend, summary, hues, dashed off-clock beads,
  and live open edge. Gap minutes remain beside coverage or tracked/span context.
- The largest numbered gaps, ordered by the supplied rank with time and duration. Offer
  Copy fill buttons only for today's nonempty supplied `fill` strings, using the
  existing copy helper and `Copied ✓` feedback. The open gap remains separate, with its
  supplied fill and explanation that it counts only once another session brackets it.
- Supplied open-row warnings, marked `◆`, with buttons that jump to their canonical
  daily-note line using existing navigation. Keep warnings visible even when no drawable
  span exists.
- The supplied overlap diagnostic (`tracked.overlap`), clearly named and separate from
  gap time. Do not reconstruct overlaps in JavaScript or mark overlap alone as doubtful
  data.

Use `day_spans` version 1 for the exact date. The producer emits at most the newest 35
eligible daily blocks; coarser requests may emit only today even without
`day_spans_truncated`. If detail is absent due to truncation or coarse grouping, request
that one day through the Stats cache using range `D..D`, group `day`, offset zero, and
compare false. Keep the parent window report and its panels intact. Do not substitute
another day's block.

Deduplicate detail requests and scope completion to the current date/view/ request
generation. A slow response for day A must not overwrite day B or a disposed view. Cache
a completed no-span/unsupported result so repaint does not cause an endless fetch loop.
Show loading, unavailable, and no recorded span states distinctly. Older reports lacking
the extension entirely must continue rendering their existing dashboard without repeated
probing.

Integrate today's dashboard ribbon into minute updates and existing refresh triggers
with explicit cleanup on disposal, hidden views, date changes, and midnight. Reuse
shared tick logic or a small host adapter, keeping all settled totals and rankings
unchanged between report refreshes. Preserve focus when updating the live edge and
support the existing ribbon toggle.

### 3. Window panels

Render `gap_time.by_size` and `gap_time.by_hour` directly from the parent window report.
These cover complete displayed days only; today's provisional day detail must not
replace those window totals.

The four size rows show their producer labels, minute displays, counts, and proportional
bars: Under 15m, 15m–1h, 1–3h, 3h+. Keep zero buckets visible. The hour profile has 24
labelled cells; tint comes from each supplied `coverage_bp` on a calm sequential ramp.
An unobserved null hour is distinct from a measured 0% hour. Tooltips and accessible
text include the hour and supplied tracked/gaps/coverage displays. Do not divide by 60
times days.

All new paint uses tabular numerals, text equivalents, light/dark colors, forced-colors
fallbacks, and reduced-motion behavior. Long gaps receive no red warning, shame
language, score, or hatch; hatching remains for missing data. Narrow layouts must not
overflow or move controls unexpectedly.

### 4. Bryan's overview

Open chezmoi and preserve the existing `stats.period_strip.top_roots: 5` in
`home/dot_config/bob/config.yml`. Before editing, exercise the installed release `bob`
with a disposable fixture vault/config selected through `BOB_CONFIG_FILE`, containing an
unknown overview id. Also exercise the proposed list. Record its version, command exit,
and warning/error result; the planning environment reported bob 0.6.0, which is not
compatibility proof.

If tolerated, set:

```yaml
stats:
  overview: [worked, reviewed, done, created, net, review_closed, coverage, gaps]
  period_strip:
    top_roots: 5
```

If unknown ids cause failure, leave the config unchanged and append the parent-approved
`PROPOSED FOLLOW-UP:` to `bob-cli-s8.9`, including the reproduction and need to opt in
after the release train ships the metrics. This permitted fallback does not prevent
phase completion.

For a changed chezmoi repository, arrange a SASE monitor continuation that runs
`chezmoi update -a --force` after the host commits the change. An explicit commit
declaration must settle before that command starts. Verify the apply result before
closing the phase; do not run it early against old source.

### 5. Tests, previews, and documentation

Add focused unit/integration coverage through the existing node harness and Stats
block/chart/panel tests, registering new test files in `test:unit`. Use hand-derived
fixtures for the invariants rather than tests that merely repeat helper implementations:

- A 30-minute fully tracked day versus a 180-minute day with 120 tracked: bar heights
  remain proportional to 30 and 180; pooled coverage is 150/210, not the mean of 100%
  and 67%. Tile strings come from the report.
- Clock lens changes leave both span metrics, geometry, and panels identical.
- Real zero gaps, no span, missing days, partial warnings without a span, overlaps,
  running/open-gap today, past days, and unknown block versions.
- Current/grouped series matching, prior comparison without mixed units, absent coverage
  data, and older reports without any new fields.
- Copy buttons copy exact supplied pins only today; session/warning links navigate to
  correct daily lines; keyboard activation and focus work.
- Capped and coarse reports fetch the correct one-day report once; stale responses,
  no-span responses, failure/retry, hidden views, unmount, and rollover do not leak
  requests or timers. Minute ticks change only live geometry/copy and never spawn bob or
  recompute settled figures.
- Four size rows, 24 hours, null versus zero coverage, and complete-window values
  retained while a day is pinned.

Extend `scripts/preview-stats-block.cjs` and its template with both focus metrics,
today's and past-day panels, warnings, empty/legacy reports, and narrow widths. Render
and inspect light/dark PNGs, forced colors, and reduced motion. Attach representative
PNGs through `/sase_artifact` and put their refs in the bead's verification note.

Update bob-plugins `docs/bob-ledger-tools.md` and bob-cli `docs/stats.md` (Obsidian
Stats block) plus `docs/gap-time.md` (Obsidian). Describe span bar height, complete-day
window panels, day-detail fetching, clock independence, today-only copy fills, and
compatibility behavior. Follow the docs memory; do not change unrelated front doors or
memory files.

## Verification, deployment, and completion

Run focused Stats/ribbon tests first, then bob-plugins `npm test`, `npm run docs:check`,
and build consistency checks. Run bob-cli `just check` and `just docs-check`, and
chezmoi `just test` if its config changed. Use `/sase_monitor` for long commands; stage
and wait for the staging command to exit, never leave an unmanaged subprocess at turn
end.

Run `bob plugins sync` for the plugin change. Follow its repository's overwrite-refusal
recovery instructions; never add `-F`. Complete the post-commit chezmoi apply when
applicable. Record check and deploy evidence.

Do not fix unrelated failures opportunistically. A failure reproduced identically on the
clean base must be recorded as a `PROPOSED FOLLOW-UP:` note on this phase, with any
existing tracking bead, and does not keep the completed phase open. Do not create task
beads.

Before closing, rerun `sase bead epic-symbols bob-cli-s8.9` (there were none at planning
time), resolve leftovers or re-key them to an appropriate open bead, and run
`sase bead close bob-cli-s8.9 --note "<verified results>"`. Never close `bob-cli-s8` or
another ancestor. Finish every turn through `/sase_final`, declaring all changed
repositories and keeping the assigned bead open until its actual implementation, checks,
and deployment are done.
