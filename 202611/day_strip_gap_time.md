---
tier: tale
title: Day Strip Gap Time and shared day ribbon
goal:
  Complete bob-cli-s8.7 with the GAPS fact, accessible live day ribbon, copyable fills,
  verified layout, and deployed plugins.
size: medium
proposed_by: bbugyi200.apollo.bob-cli-s8.7
proposed_with: codex/gpt-6-astra
bead: bob-cli-s8.7
status: done
---

- **PARENT:**
  [202611/gap_time.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/gap_time.md)
- **BEAD:**
  [bob-cli-s8.7](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-s8/bob-cli-s8.7.md)
- **AGENTS:**
  - [bbugyi200.apollo.bob-cli-s8.7](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-s8.7.md)
- **COMMITS:**
  - [82d39c1](https://github.com/bobs-org/bob-cli/commit/82d39c103eacc29aee10e51c945aadb70dc46ce5)
    — docs(stats): Day Strip GAPS fact, shared ribbon contract and budgets, day_ribbon
    config, Gap Time Obsidian surface

# Finish bob-cli-s8.7: Day Strip Gap Time and shared day ribbon

## Outcome and scope

Complete the `day-strip-ribbon` phase of `plan:202611/gap_time.md`, tracked by
`bob-cli-s8.7`. The daily note gains a sixth GAPS fact and a live ribbon showing
sessions and the gaps between them. Today’s gap targets copy Bob’s executable fill
tokens; sessions and doubtful rows open their ledger lines. The implementation includes
accessible interaction, configuration, previews, documentation, deployment, and
verification before closing the source phase.

This is one bounded coding tale: the CLI contract is shipped, the existing Day Strip
cache, model, paint, and host seams are established, and no earlier implementation or
remaining-work note exists on the phase. The linked plugin checkout inspected at
`f7a78928` has five facts and no day ribbon. In bob-cli, `0eef6055` supplies Stats
`day_spans`, `gaps`, `coverage`, and health warnings; `392d62ed` supplies executable
fill tokens. Re-check current history and the phase before implementation so newly
landed work is preserved.

Implement the daily surface and a reusable ribbon primitive here. The period When view
and Stats Dash integration belong to later phases. Their callers should be able to
supply a day block, colors, an optional shared axis, compact sizing, and action handlers
without importing the Day Strip host or independently parsing the ledger.

## Governing contracts

- Read `sase bead read bob-cli-s8.7 -r "Need current phase and final decisions"` and the
  parent design through `sase artifact read` before implementation. The epic’s
  `offclock_fills = links` is final: copying a token does not execute capture or select
  a new clock rule.
- `decisions:today-is-read-from-the-ledger`: this surface reads Bob’s report; viewing,
  ticking, toggling, and copying never change notes or journals.
- `decisions:off-clock-pomodoros-count-apart`: Worked retains its existing meaning. The
  epic’s Gap Time contract includes sessions on both clocks, counts their union once,
  and keeps the live open gap outside settled gaps and coverage.
- `decisions:theme-hue-is-config-pin-exempt-area-hash`: use Bob’s reported hues and the
  existing root/type lane mappings; never hash names or scan the vault for colors.
- `decisions:bob-cli-releases-ride-a-daily-train`: additive schema-1 consumers; do not
  change bob-cli versions or CHANGELOG.md.
- The epic already accepted `memory_surface_strands = yes`, authorizing its dedicated
  `gap-time-memory` phase to update the named strands after reading shipped phase
  results. Provide exact evidence for the Day Strip and Off-Clock corrections below as
  part of that existing handoff; do not re-ask this decision.

## Repository and implementation seams

Open `bob-plugins` using `/sase_repo`, use only the returned checkout, and read its
AGENTS.md. Edit committed source fragments, not generated `main.js`; register new
fragments in `plugins/bob-ledger-tools/src/fragments.json`, wire mixins/exports using
the established build pattern, and run `npm run build`. Every hand-edited fragment must
remain at most 1,000 lines. In particular, `239-plugin-day-strip-registry.js` currently
has 989 lines: put new live behavior in a separate mixin and extract a cohesive existing
helper only if needed.

Relevant existing files under `plugins/bob-ledger-tools/src/`:

- `239-plugin-day-strip-model.js`, `-render.js`, `-lanes.js`, `-theme-model.js`,
  `-fit.js`, `-registry.js`, `-hosts.js`, `-plan-host.js`, and `-fence.js`.
- `236-plugin-stats-data.js` and `236-plugin-stats-cache.js`: schema-1 transport,
  visible-only fetching, single-flight requests, and cache notifications.
- `291-plugin-gcal-events.js`: `calendarEventUpdateClockTimer` is the precedent for a
  clock timer that exists only while a relevant current-day view is visible.
- `plugins/bob-chips/src/090-plugin.js`: inspect the actual `api.copyChips.copy`
  signature and result before calling it.

## Implementation

1. **Select the supplied day data and add GAPS.** Append `gaps` to
   `DAY_STRIP_METRIC_IDS`, labels, and skeleton displays. Keep the present
   metric-selection behavior: omitted or hidden metrics stay omitted. Use Bob’s metric
   display and `typical` unchanged, including its relation mark. Select only
   `report.day_spans`’ matching date with supported `version: 1`. Decode defensively:
   absent blocks, unknown versions/states, malformed optional fields, and older Bob must
   not break the existing strip. A no-span day displays the supplied missing value and
   has no ribbon. Do not manufacture zero or borrow another date’s block. Add the
   today-only `┄ +<open display> open` hint beneath GAPS, parallel to
   `dayStripOffClockHint`/`dayStripRenderHint`; it is its own keyboard stop opening
   Stats with D pinned and `gaps` focused. Preserve the Worked off-clock hint.

2. **Add the shared ribbon model and painter.** Create focused model/render fragments
   (for example `239-plugin-day-ribbon-model.js` and `-render.js`). Accept already
   computed intervals and displays from `src/native/day_span/schema.rs` and the Stats
   catalog. Time-to-pixel projection and formatting supplied segment minutes are
   presentation; do not derive gaps, totals, rankings, or coverage. Place the ribbon
   above the existing lanes. Its left legend is `07:35 → 17:10 · span 9h 35m`; its right
   side is `37% tracked · so far · HH:MM` for today, with past-day copy without live
   suffixes. Keep the bars switch anchored across Both/Roots/Types changes.

   Use the epic’s visual contract: an 8 px track, 6 px session beads with 2 px radii,
   faint hour ticks, and a 1 px notch between touching beads. Worked beads use the
   existing root mapping in Both/Roots and the type mapping in Types. Off-clock beads
   keep the same identity with a light tint and dashed outline. Gaps are neutral
   hairlines; paint labels only where Bob supplied `labelled: true`, hiding labels when
   necessary to avoid collisions at narrow widths. The open gap is a dashed accent
   thread to a 1 px by 12 px now tick. The running bead ends at now with an accent edge.
   Respect overlap geometry; do not add overlapping minutes. Use `CanvasText` and
   `GrayText` in forced colors, tabular digits, and reduced motion. No alarm color,
   hatching, or judgment for long gaps.

3. **Provide interaction through injected actions.** Use the exact tooltip copy deck in
   the parent plan: e.g. `Gap 11:30–12:55 · 1h 25m`, followed today by
   `· click to copy x=~1130` only when a fill exists; the open-gap tooltip explains that
   it counts once the next session starts. Session tooltips name clock, time, duration,
   and root/type label; running tooltips say `so far`.

   A supplied today `fill` copies verbatim via `bob-chips`’ `api.copyChips.copy`,
   falling back to `navigator.clipboard` when the API is unavailable. Show `Copied ✓`
   only after successful copying; handle failure without false success or an unhandled
   rejection. Never construct a fill from `~n`, invent a missing token, or offer fills
   on past days. Session activation opens its canonical daily note at Bob’s line; use
   existing navigation helpers and convert line indexing at the navigation boundary.
   Blank track opens Stats pinned to D with `gaps` focused. Stop segment events from
   also opening Stats.

   The ribbon has one tab stop, `role="img"`, and Bob’s `display.summary` as its
   accessible label. Left/Right move a selected segment and visible tooltip; Enter
   performs its supported action. Make selection perceivable without color and preserve
   focus/selection across ticks and lane repaints. Avoid adding one tab stop per bead.
   Keep existing mouse/editor-focus behavior. Partial data replaces the coverage label
   with a `◆` warning, using supplied reasons and an actionable warning row when its
   line exists; absent line data stays non-actionable.

4. **Integrate a paint-only minute clock and toggle.** Add a separate live mixin with a
   testable now seam. Use one 60 s timer per plugin while a visible, enabled current-day
   ribbon has a live block; handle multiple automatic/fence hosts, tab/document
   visibility, host removal, plugin teardown, and midnight. Advance only the live edge,
   tick, and associated live elapsed copy from Bob’s `as_of`. Keep supplied settled
   gaps/coverage/typical and summary authoritative. Clamp negative elapsed and stop at
   day rollover rather than stretching yesterday into today. Do not spawn Bob or
   recompute totals for a paint tick. Normal data refresh and cache invalidation
   continue through the existing registry.

   Include relevant `day_span` content, live minute, and toggle/lane state in paint
   deduplication: a changed gap fill or warning must repaint even when fact values are
   unchanged. Preserve cached report objects. Add session command `Toggle Day ribbon`
   and plugin-read `stats.day_ribbon` (default true), mirroring the existing
   configuration reader. The effective ribbon visibility is config enabled and session
   enabled for both automatic strips and explicit fences. Hiding the ribbon leaves GAPS
   and the other facts available. A config/session change repaints from cache, stops an
   unnecessary timer, and keeps bars switching stable; it does not write settings or
   note content.

5. **Fixtures, regression tests, and visual evidence.** Regenerate
   `plugins/bob-ledger-tools/scripts/fixtures/stats/canonical.json` using the isolated
   config, `homes_vault`, and pinned clock in that directory’s README; refresh
   `canonical.meta.json` provenance. Add internally consistent presentation fixtures for
   closed, running, open-gap, zero-length open gap, no-span, partial, off-clock,
   overlapping, absent fills, hidden gaps, and old-Bob cases.

   Extend the current Day Strip tests and add focused shared-ribbon/runtime tests to
   `test:unit`. Verify selection of the correct date, supplied typical/hues, immutable
   totals across ticks, copy API/fallback/failure, session/warning line navigation,
   keyboard selection and focus restoration, dedup invalidation, no extra spawns, single
   timer with multiple hosts, hidden/removed-host cleanup, toggles, and midnight.
   Include a date covered by metric series but omitted from bounded `day_spans`; it must
   degrade safely rather than display another day.

   Update `scripts/preview-day-strip.cjs` and its template with ribbon states and checks
   at 360, 410, 540, 700, and 900 px in light/dark, plus forced colors and reduced
   motion. Preserve the no-`button`, non-overlap, baseline, fixed-switch, full-width
   lane, and badge-separation checks. Measure and document new explicit budgets for
   ribbon on/off and Both/single lanes. Update old-Bob/skeleton geometry assertions to
   compare equivalent capabilities; optional absence of a ribbon must not require an
   empty ribbon row. Aim for six facts on one line at 540 px. Only if measured usable
   layout cannot meet that width use the epic’s sanctioned quiet Gaps-under-Worked
   fallback, retaining gap navigation and reporting why. Run the preview, inspect the
   resulting PNGs, and publish representative light and dark images through
   `/sase_artifact`, with the matrix report as evidence.

6. **Document shipped behavior and supply the memory handoff.** Read `docs.md` through
   `/sase_memory_read`. Update bob-plugins `docs/bob-ledger-tools.md` and bob-cli
   `docs/stats.md`’s Day strip contract/budgets, `docs/reference/configuration.md` for
   `stats.day_ribbon`, and only this phase’s Obsidian subsection in `docs/gap-time.md`.
   Describe supplied totals versus the advancing edge, copy-only fills, no-span/old-Bob
   behavior, keyboard navigation, warning repair, and toggles. Preserve sibling phases’
   documented surfaces.

   Record the actual fact count, ribbon/toggle behavior, and clock semantics in this
   phase’s completion evidence for the existing `gap-time-memory` phase. Its accepted
   `memory_surface_strands` work must replace `glossary:day-strip`’s “five LABEL-value
   facts” with the shipped behavior and qualify `glossary:off-clock-pomodoro`’s “the
   [[day-strip]] facts leave it out”: Worked still excludes off-clock time while Gap
   Time counts it as tracked. This keeps those already-approved corrections with the
   epic’s dedicated memory owner, based on verified UI rather than planned behavior.

## Verification, deployment, and completion

Run focused Node tests during development, then `npm run build`, `npm test`,
`npm run docs:check`, and the expanded Day Strip preview from the opened plugin
checkout. Run bob-cli `just docs-check` and the epic’s required `just check`. Use
`/sase_monitor` for long commands; if a command escalates, monitor that exact run rather
than starting a duplicate. Do not end a turn with an unmanaged live command. Inspect
generated entrypoints and fixture diffs before completion.

Deploy with `bob plugins sync` as bob-plugins AGENTS.md requires. Never force an
overwrite: on refusal follow `docs/develop/deployment.md`, inspect upstream history and
whether the named deploy has landed, and monitor an active owner if necessary. Verify
the sync result and keep all changed repositories in the final declaration.

Before closing, run `sase bead epic-symbols bob-cli-s8.7` again (there were no entries
at planning time). Resolve any entries or re-key a still-required exemption to a
still-open owning bead. Record discovered out-of-scope issues only as
`PROPOSED FOLLOW-UP:` notes on `bob-cli-s8.7`; do not create beads. A check failure
proved identical on the clean base is recorded with evidence and does not leave the
completed phase open.

Close only `bob-cli-s8.7` with
`sase bead close bob-cli-s8.7 --note "<implementation, gates, deployment, and preview evidence>"`
once its scope is complete. Do not close `bob-cli-s8` or any ancestor. The phase result
should name the reusable renderer contract for `period-strip-when` and
`stats-dash-gap-time`, list any baseline-only failures, and link the preview artifacts.
Finish through `/sase_final`.
