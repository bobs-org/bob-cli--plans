---
tier: tale
title: Period strip Gaps, coverage, and When
goal:
  Complete bob-cli-s8.8 with pooled coverage, a live weekly weave, and larger-period
  span columns in the Obsidian period strip.
size: medium
proposed_by: bbugyi200.apollo.bob-cli-s8.8
proposed_with: codex/gpt-6-astra
bead: bob-cli-s8.8
status: done
---

- **PARENT:**
  [202611/gap_time.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/gap_time.md)
- **BEAD:**
  [bob-cli-s8.8](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-s8/bob-cli-s8.8.md)
- **AGENTS:**
  - [bbugyi200.apollo.bob-cli-s8.8](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-s8.8.md)
- **COMMITS:**
  - [bacf5d5](https://github.com/bobs-org/bob-plugins/commit/bacf5d527518ce756132347141b2c6467b243ad1)
    — feat(period-strip): add Gap Time When charts

# Period strip: Gaps, pooled coverage, and When

Complete assigned phase **bob-cli-s8.8**, `period-strip-when`, from
`plan:202611/gap_time.md`. The period strip should show Gaps with its pooled coverage
hint and cycle Both → Roots → Types → When. When shows seven aligned day ribbons for a
week and tracked-within-span columns for larger periods.

## Scope and evidence

This is one medium implementation tale: the Rust producer and shared ribbon already
exist, leaving one bounded plugin surface plus its fixtures and docs. The phase is in
progress and has no earlier implementation or remainder notes. Do not reset its status
or reopen it. Recheck the phase and repository history before coding in case another
completion has landed since this proposal.

Prerequisites verified in the checkouts:

- `bob-cli-s8.6` is closed; its implementation is
  `16c16f6985ba33f55a48e083924edbc8d6456b69`. The producer is
  `src/native/periods/when.rs`; the exact contract is in `docs/periods.md` under “Gap
  Time's charts.when”. It emits the Gaps fact, pooled coverage, week weave rows
  containing canonical `day_span`, and span columns for larger periods. Its note records
  passing `just check` and `just docs-check`.
- `bob-cli-s8.7` is closed. bob-plugins commit `f488a4c8` provides the GAPS Day Strip
  fact and shared ribbon model, renderer, timer, and tests.
- The plugin period model still has five skeleton facts; its chart view array is
  `both, roots, types`. The fact adapter drops `coverage`, the chart digest omits
  `charts.when`, and switchability depends on positive Worked series.
- The shared ribbon currently assumes a per-day axis, renders its own legend, and owns
  segment activation. Its timer currently considers only Day Strip records. These are
  the integration seams, not missing producer features.
- `period-strip-fence.js` is already 958 lines. Keep every handwritten fragment at or
  below 1000 lines by introducing small When fragments.
- `sase bead epic-symbols bob-cli-s8.8` currently reports no entries; run it again
  immediately before closing.
- Planning baseline: all 56 tests passed in
  `scripts/test-ledger-tools-period-strip.cjs`,
  `scripts/test-ledger-tools-period-strip-charts.cjs`, and
  `scripts/test-ledger-tools-day-ribbon.cjs` using `node --test`.

Use `/sase_repo` to open `bob-plugins`, use only its returned checkout, and read its
`AGENTS.md`. Edit `plugins/bob-ledger-tools/src/`, update `src/fragments.json`, and
generate `main.js` through `npm run build`. The main bob-cli checkout needs
documentation changes only. Keep changes localized because the sibling Stats Dash phase
also uses the shared ribbon.

## Governing contracts

The parent epic's reviewer choices are final: `offclock_fills = links` and the three
memory choices are yes with exactly their listed authorized notes. This tale implements
the period surface. The epic's `gap-time-memory` phase owns the authorized
glossary/decision updates; make no memory edits here and leave it evidence of the
shipped behavior in the completion note.

Follow `decisions:off-clock-pomodoros-count-apart` and
`decisions:off-clock-follows-tag-then-note-default`: Worked stays distinct from
Off-clock, while the approved Gap Time contract uses the union of both clocks. Preserve
closed ledger history. Follow the read-only projection rule in the parent and
`decisions:today-is-read-from-the-ledger`; no derived gap fields or rows are written.
Follow `decisions:theme-hue-is-config-pin-exempt-area-hash` by reusing Bob's hues and
the existing ribbon/catalog helpers. Follow
`decisions:bob-cli-releases-ride-a-daily-train`: additive optional fields only, no
version or CHANGELOG edits.

Bob owns all totals, gap membership, ranks, quality, coverage percentages, and display
strings. JavaScript may project minutes into pixels and advance today's live edge. It
must not average percentages, sum sessions to recreate tracked time, aggregate a new
period, or turn missing evidence into zero. An open tail remains separate from settled
gaps and coverage.

## Implementation

### 1. Facts and the chart switch

In `239-plugin-period-strip-model.js`, add `gaps` to skeleton ids, labels, and skeleton
displays. Preserve the optional fact `coverage` object in `periodStripBuildFact`; ready
facts continue to come from `report.facts`, so older Bob and `stats.hide: [gaps]` omit
the fact and hint together.

In `239-plugin-period-strip-render.js`, add a quiet coverage sibling beneath Gaps using
the existing `periodStripRenderOffClock` wrapper/style pattern. Render the supplied
`coverage.display` verbatim: it already says `71% tracked`; do not append a second
“tracked”. Null coverage uses the supplied `–`, never `0%`. Keep typical and so-far
semantics. The Gaps fact opens Stats focused on gaps; make the hint's accessible action,
if separate, open coverage for the same period. `period.coverage` remains the distinct
logged-day/range label and is not a source for this hint.

Extend chart view normalization, cycling, labels, glyph, and the
`cycle-period-stats-charts` command in the chart model/render and fence fragments.
Persist `when` in the existing period-specific storage key; unknown stored strings
normalize to Both. Keep the Day Strip's storage independent. Make When reachable
whenever its supported payload exists, including off-clock-only/zero-Worked and empty
periods.

Use capability-aware fallback: if `charts.when` is absent, malformed, or unsupported,
omit that choice from the displayed cycle and render the existing Both view for a saved
When preference; retain the existing legacy Roots fallback when the older Roots/Types
contract is also absent. Preserve the preference so a later capable response can show
When. No new error banner or invented zero data is needed.

### 2. Shared ribbon painting and the weekly weave

Add focused `239-plugin-period-strip-when-model.js` and
`239-plugin-period-strip-when-render.js` fragments. Adapt each
`charts.when.rows[].day_span` into the existing `dayRibbonBuild` path while retaining
the report's home/type catalogs and the exact row identity. Rows with null blocks remain
visible as labelled empty rows with `–` coverage; future rows have no numeric evidence
or live edge.

Extend or extract the shared ribbon's drawing layer with optional compact,
explicit-axis, and noninteractive-track inputs. The regular Day Strip is the default
behavior and must retain its copy, segment keyboard, warning, and ledger-jump
interactions. Avoid a second implementation of session/gap drawing and avoid building a
full interactive ribbon then hiding its controls.

Render seven compact rows on the producer's integer-minute shared axis (`0..1440`,
whole-hour endpoints, at least six hours), with weekday labels left, supplied coverage
right, 4 px session beads, and shared hour labels below. Use root hues in When, matching
the Roots/Both ribbon idiom. Preserve off-clock dashed beads, bare gap thread, running
edge, open-tail dashes, and doubtful-data warning treatment. Compact labels must not
overlap; tooltips and supplied spoken summaries retain the detail when labels do not
fit. Long gaps never get alarm colors or missing-data hatch.

Each weave row is the single navigation target: click/Enter opens its daily note;
Alt+Enter opens Stats pinned to that day and focused on gaps. Reuse the existing
modifier/new-leaf handling. Child ribbon geometry is not an additional focus stop and
does not intercept row activation to copy a fill. Use hover/accessible copy appropriate
to the row action, without advertising “click to copy” on noncopying weave segments.
Preserve arrows, Home, End, and roving tabindex; support up/down arrows for the vertical
row list too. All seven rows remain navigable, including missing and future days.

### 3. Span columns for quarter, year, and all time

Consume `charts.when.columns` directly. Quarters and years have weekly columns; all time
has quarterly columns. Retain each supplied id, path, clipped start/end, state, quality,
nullable numbers, and display strings. Join existing axis metadata by id where useful,
never by positional guesses.

Scale every column against the maximum supplied valid `span` in the same view. The
column's full height represents span, solid tracked rises from the baseline, and the
remaining upper section is bare/outlined gap. Do not normalize every column to 100%, use
Worked as the height, or collapse off-clock-only history as untracked. Tooltip and
accessible label state span, tracked, gaps, coverage, and current/quality qualifiers
using the producer's displays. Missing/future evidence stays distinct from zero.

Reuse the child-period axis navigation: arrows/Home/End, Enter to the child note,
Alt+Enter to Stats over its exact supplied range with gaps focused. Keep one target per
producer column. The existing year view's compact quarter fallback is Worked-based: do
not apply it to When or invent pooled quarter displays in JavaScript. At narrow widths
retain weekly geometry, use sparse/group axis captions, and expose individual labels
through focus and tooltips. Preserve existing Roots/Types behavior.

### 4. Repaint and live lifecycle

Include the full When payload and the fact coverage hint in the paint digest/key so
changes repaint even with the same fetch timestamp and fact values. Carry the local
date/live-minute seam into the When model. Update only today's live endpoint on minute
ticks; keep supplied settled totals, coverage, quality, and typical values unchanged
until an ordinary refresh. If now crosses the axis end, widen the shared axis to the
next whole hour within 24:00 and project every row on that same domain.

Extend the existing shared 60-second scheduler with period-record hooks in a small new
runtime fragment. A visible current-week When record can keep it alive even when the Day
ribbon setting is off. Only active visible live When records repaint; switching views,
hiding/removing records, unload, and rollover release them. A day rollover clears the
previous live edge and uses the normal period refresh path. Keep focus/roving selection
stable across tick repaints. Do not launch a Bob subprocess per minute or fetch every
row independently. Keep large fence edits to small lifecycle hooks.

## Validation and delivery

Add producer-shaped fixtures for current and closed weeks plus quarter, year, and
all-time span columns, including different spans with equal coverage, off-clock-only
data, null/future evidence, partial warnings, running/open-gap today, and a 24:00
boundary. Use real producer JSON for the normal contract fixture and small hand-authored
edge cases; keep the older fixtures to prove backwards compatibility.

Extend the period tests and add a dedicated When test file to `test:unit` if needed.
Meaningful coverage must prove:

- Optional/hidden Gaps, exact pooled hint text, null versus zero, so-far and typical
  behavior; coverage-only and When-only changes invalidate paint.
- The four-way cycle, persistence, unknown-value fallback, independence from Day Strip
  controls, older/malformed payload fallback, and zero Worked.
- Seven aligned rows, shared-axis positions, 24:00, row activation, Alt+Enter
  range/metric, roving focus, and no nested segment activation.
- Column height tracks absolute span and tracked thickness; unequal spans with equal
  coverage remain unequal. Missing/future values are not zero.
- Minute tick visibility, view switching, Day toggle independence, midnight, cleanup,
  focus retention, and no recomputation/fetch. Existing Day ribbon copy/keyboard tests
  still pass after shared renderer changes.

Update `scripts/preview-period-strip.cjs` and its HTML template to exercise When with
production rendering at the existing 320/410/530/700/1000 px widths, light/dark,
enlarged text, forced colors, and reduced motion. Keep the existing 320 px Both and 270
px single-view base budgets and existing narrow-width allowances; When uses the
single-view budget. Check no overflow, clipped hint, or label overlap, plus shared-axis
and span proportions. Update old five-fact expectations rather than relaxing budgets.
Inspect and publish representative light/dark weekly and larger-period PNGs through
`/sase_artifact` and include their refs in the phase evidence.

Update bob-plugins `docs/bob-ledger-tools.md` (facts, switch, interactions, live
behavior), bob-cli `docs/periods.md` (strip rendering), and `docs/gap-time.md` under
Obsidian. Describe shipped behavior and older-Bob fallback. Read `docs.md` memory before
editing docs; mounted plugin docs must be edited in their source repository.

Run the focused Node period/ribbon tests after `npm run build`, then the required
bob-plugins gates `npm test`, `npm run docs:check`, and the preview script. Run bob-cli
`just check` and `just docs-check` for the final tree. Use `/sase_monitor` for long
gates and wait for each staging command itself to exit before finalizing. Run
`bob plugins sync` from the linked source checkout; never force an overwrite. On a
refusal, follow its `AGENTS.md` and `docs/develop/deployment.md` reconciliation
procedure.

Record exact verification and visual artifact refs on `bob-cli-s8.8`. Discovered
unrelated work is only a `PROPOSED FOLLOW-UP:` note on this phase, never a new bead. If
a gate fails identically on the clean base, record the reproduction and any existing
tracking bead and finish this phase as instructed. Before closing, run
`sase bead epic-symbols bob-cli-s8.8` and resolve or re-key any entries to an
appropriate still-open bead. Close **only bob-cli-s8.8** with
`sase bead close bob-cli-s8.8 --note "<verified behavior and gates>"` after the scope is
implemented and verified; never close `bob-cli-s8` or another ancestor. Finish through
`/sase_final` with every changed repository accounted for.
