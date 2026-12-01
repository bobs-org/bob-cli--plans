---
tier: epic
title: Bound Bob plugin work during editing
goal:
  Bob editor updates reuse document facts, render visible marks incrementally, and meet
  tighter measured CPU budgets without changing appearance or behavior.
phases:
  - id: editor-core
    title: Shared editor facts and incremental decoration support
    size: medium
    depends_on: []
    description:
      "editor-core: establish shared visible-line facts, document-fact caching,
      selection invalidation, and meaningful CPU/correctness probes without changing
      feature semantics."
  - id: daily-context
    title: Bound daily-note and mail decoration work
    size: medium
    depends_on:
      - editor-core
    description:
      "daily-context: migrate calendar, Pomodoro theme/home, ledger type, mail receipt,
      Gmail hint, and no-reply renderers to cached context and incremental visible
      decorations."
  - id: task-structure
    title: Bound requirement, drawer, anatomy, and bank marks
    size: medium
    depends_on:
      - editor-core
    description:
      "task-structure: reuse structural document facts and line indexes for requirement,
      drawer, anatomy, and bank renderers, preserving ownership and selection reveal."
  - id: task-marks
    title: Share task-line mark scans and selection updates
    size: medium
    depends_on:
      - editor-core
    description:
      "task-marks: move freshness, priority, date, task tag/theme, root, progress,
      unblocked, Today, and snooze mark providers onto shared visible-line facts and
      bounded invalidation."
  - id: link-marks
    title: Share dependency and link mark scans
    size: medium
    depends_on:
      - editor-core
    description:
      "link-marks: migrate dependency, BLOCKS, relation, block-fold, task-link, frees,
      off-clock, and keep-moving marks to shared facts while preserving all refresh
      effects and interactions."
  - id: chips
    title: Cache chip context and update only affected spans
    size: medium
    depends_on:
      - editor-core
    description:
      "chips: remove repeated full-note fence scans and selection rebuilds from
      bob-chips Live Preview, preserving copy/run payloads and authoring behavior."
  - id: card-hosts
    title: Audit card hosts and remaining editor extensions
    size: medium
    depends_on:
      - editor-core
    description:
      "card-hosts: bound the remaining card, catalog, heading, banner, and editor-host
      parsing paths; document necessary whole-document work and preserve layout
      ownership."
  - id: editor-acceptance
    title: Verify editor parity and tighten measured budgets
    size: medium
    depends_on:
      - daily-context
      - task-structure
      - task-marks
      - link-marks
      - chips
      - card-hosts
    description:
      "editor-acceptance: integrate coverage, prove viewport and selection correctness
      in real Obsidian, publish before/after measurements, lower CPU and bundle
      ceilings, and deploy verified builds."
proposed_by: bbugyi200.athena.bob-cli-s9.15
proposed_with: codex/gpt-6-astra
parent_bead: bob-cli-s9.15
create_time: 2026-12-01 16:52:00
status: wip
---

- **PROMPT:**
  [prompts/202612/plugin_editor_hot_path.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/plugin_editor_hot_path.md)
- **PARENT:**
  [202611/bob_obsidian_mac_latency.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/bob_obsidian_mac_latency.md)

# Plan: Bound Bob plugin work during editing

## Scope and evidence

Complete phase `bob-cli-s9.15` (`plugin-editor`) of
`plan:202611/bob_obsidian_mac_latency.md`. Work is in the linked `bob-plugins`
repository. Open it with `/sase_repo` and read its `AGENTS.md`; paths below are relative
to that repository unless explicitly identified as bob-cli paths.

This is a child epic because a shared editor substrate, several independently tested
renderer families, and real-Obsidian acceptance exceed one direct coding agent. Each
phase above is one bounded coding or verification agent. The current phase has no
earlier implementation/remainder checkpoint; its sole earlier note requires Dataview
pills to stay enabled. The inspected plugin tree was clean at
`52934af1650fbb01060701047cf6e42ec8239ffd`, and the targeted rebuilds and full-note
scans still exist. Recheck newly landed work before each implementation phase.

Use the completed `bob-cli-s9.13` evidence, not its superseded dirty-source reports:

- `file:explicit:9a6ac033e191a03a2f5104b2`: clean-source first matrix summary at
  `4518975a97c61428de5cd1e3dc14013b435df167`, Obsidian 1.15.1, athena, ten samples and
  three warmups. All-enabled typing median/p95 was 110.10/161.00 ms; switch-note was
  482.15/2154.10 ms.
- `file:explicit:b4247d85a1102092eee5f0f2`: repeated-matrix comparison. Ledger-tools
  accounts for 33–37 seconds of attributed steady CPU per scenario. Same-input
  run-to-run variation is large. Unknown CPU remains unassigned, active ViewPlugin
  instance/factory instrumentation is incomplete, and the ablation removes no enabled
  plugins. Do not infer more precise attribution from those reports.
- Current synthetic gate, run during planning on athena, Node 20.19.2, plugin SHA
  `52934af1`:
  `node --test --require ./scripts/hermetic-bob-env.cjs scripts/test-editor-update-cpu-performance.cjs`
  passed 2/2. Typing best/median/p95 was 12.61/13.52/15.81 ms/update; cursor plus
  viewport movement was 12.08/12.36/13.79 ms/update; first construction plus one update
  was 40.97 ms. Load averages were 25.9/16.2/13.5 on 64 CPUs. Both enforced
  best-of-batch budgets remain 14 ms. This single noisy run is orientation, not budget
  calibration.

The eight named parent-plan hotspots are not eight identical full-document renderers:
task requirements already cache a forest by document and paint visible lines; bank marks
tokenize the whole note before filtering; mail and chips paint visible lines but still
split the entire note; calendar and theme marks build offscreen decorations. Preserve
the useful existing caches and fix their actual invalidations. New anatomy marks
(`b3c3bfc3`) also need coverage; the harness bead already recorded that coverage gap on
active epic `bob-cli-sq`.

## Binding decisions and boundaries

- `decisions:cabinets-absorb-catalogs-at-render-time`: stored catalogs remain
  byte-identical; hiding depends on a working mounted cabinet, and uncertain surfaces
  retain the native fallback.
- `decisions:task-reqs-are-met-with-their-task`: requirement ownership, states, and
  marks retain their existing meaning. This work changes no task bytes.
- `decisions:drawers-keep-their-names`: preserve the authored bold drawer title,
  case-folded identity, and ordinary treatment of bare ALL-CAPS bullets.
- `decisions:theme-hue-is-config-pin-exempt-area-hash`: cached structural facts must not
  replace current hue/catalog inputs or introduce a second hue resolver.
- `decisions:decision-rules-are-read-at-planning-time`: the roster and governing records
  were read for this plan. Read additional governing records before any unexpected
  semantic change; performance work does not authorize such changes.

Inherited reviewer choices stay final: `sync_interval = s60` and `walk_marks_lazy = yes`
concern other parent phases. This child epic edits no memory. Keep
`prettyRenderInlineFieldsInLivePreview = true`; no feature, plugin, mark, or pill may be
disabled to meet a budget. Leave the background refresh lanes and gesture writers owned
by `bob-cli-s9.14` and `bob-cli-s9.16` intact.

## Shared implementation contract

Keep existing model functions, widget classes, CSS, public APIs, refresh effects, and
production registration paths. Share the expensive input scan; retaining separate
decoration providers is acceptable and avoids changing precedence.

1. Add small, ordered source fragments for reusable editor facts and decoration updates.
   Register them through `src/fragments.json`, respecting the 1000-line fragment limit.
   Keep source helpers outside mixin classes where appropriate.
2. Cache immutable source facts by CodeMirror document identity. Share lazily
   materialized text/line offsets and context indexes; never stringify/split an
   unchanged document during a selection or viewport update. Scope mutable view and
   selection state to the EditorView, with weak ownership or explicit teardown. Two
   views of one document may share source facts but must not share selections,
   source-path-dependent facts, visible ranges, or rendered decoration sets.
3. Normalize `visibleRanges` into sorted, deduplicated whole-line spans, including
   folded/disjoint ranges and boundary/EOF lines. Build common line facts once for each
   needed line per document/view update: text, offsets, relevant task/link/field tokens,
   and syntax exclusions. Providers consume those facts instead of repeating document
   traversal and identical token scans. Share only identical grammars; keep specialized
   recognizers authoritative.
4. On document edits, map existing decoration ranges through the transaction changes and
   recompute changed visible lines plus required structural dependents. Handle newline
   insertion/deletion, batched changes, undo/redo, and edits above the viewport. Genuine
   whole-document context (section boundaries, fences, ownership forests, same-note
   block targets) may rebuild once per new document, with indexed row lookup thereafter.
   It must not rebuild for each provider call. Keep time, metadata, config, theme, mail,
   and feature-toggle inputs separate and invalidate them through their existing
   effects/events.
5. Pure selection updates do nothing for selection-independent marks. Sensitive
   providers update only visible lines touched by the old/new selections, retaining
   other decoration objects. Consider every range and its extent, not just
   `selection.main.head`; moving within one line can still reveal/hide a token.
   Empty/nonempty selections and entering/leaving a marker are distinct cases.
6. Viewport changes reuse document facts and add/remove the visible marks needed by the
   new ranges. Source/Live Preview changes, path switches with the same document,
   metadata refreshes, and clock transitions still refresh correctly. Syntax-tree
   progress without text edits must not leave code spans mispainted.
7. Layout-producing card replacements and ownership/folding state need individual
   review. Do not blindly remove offscreen structural decorations. Prove their
   layout/reveal behavior; retain necessary document-wide state behind a document cache
   and record why it is required.

Do not add a persistent vault cache, daemon, new cross-plugin runtime dependency, timer,
or user-visible option. `bob-chips` keeps standalone operation; reuse a small source
helper through the repository build mechanism only if that preserves independent
loading, otherwise implement its equivalent local context cache.

## Phase editor-core

Implement the shared contract and prove it with one small representative provider
integration (priority marks in `265-plugin-priority-marks.js`). Subsequent phases own
their provider migrations. Give consumers a stable facts API, selection-dirty line
calculation, and range mapping/replacement helper; export test seams through the
existing helper convention. Keep the priority integration complete and usable without
the remaining phases.

Extend/extract support from `scripts/test-editor-update-cpu-performance.cjs` so it
supplies actual ChangeSets, persistent documents/views, selection ranges, viewport
changes, and effect transactions needed by production paths. Preserve the current legacy
workload and its 14 ms ceilings for comparable measurements. Add separate pure-selection
and viewport-only cases; the current `dispatchCursor` sets `viewportChanged: true` on
every operation. Add deterministic counters for full text materializations, common line
scans, provider evaluations, and unaffected decoration reuse. Test decoration mapping
with real CodeMirror semantics in the existing real-editor harness or a focused runtime
probe rather than only a stub that cannot reject invalid ranges.

Create an editor-path inventory in `docs/develop/editor-performance.md`: each production
ViewPlugin/update listener, rebuild trigger, source scope, selection dependency, owning
phase, and justified structural exception. Search source fragments and hand-maintained
main files, excluding generated duplicates. Include existing selection-independent
event-time, Today, snooze, task-link, progress, and unblocked behavior so later phases
cannot reintroduce selection rebuilds. Document the helper contract here. Capture three
comparable unchanged-workload baseline runs before changing production behavior; record
host, SHA, load, fixture, first use, median and p95 on the phase bead.

Acceptance: meaningful tests cover adjacent/disjoint/folded ranges, multi-selection,
same-doc two-view isolation, same-document path switches, source mode, and all ChangeSet
edge cases. One common input scan feeds multiple requesting providers; selection
movement does not materialize full text. Preserve useful-output assertions and the
deliberate-expensive-update failure probe in the CPU gate. New test files must be
explicitly added to package scripts.

## Phase daily-context

Own these ledger-tools fragments and their direct helpers/tests:
`291-plugin-gcal-events.js`, `279-plugin-pomodoro-theme-chips.js`,
`273-plugin-pomodoro-home-chips.js`, `268-plugin-ledger-type-marks.js`,
`271e-plugin-mail-link-marks.js`, `271i-plugin-gmail-open-hint.js`, and
`264b-plugin-no-reply-pills.js`.

- Cache Events/Pomodoros section boundaries, fenced lines, entry rows, line offsets, and
  same-note block lookup once per document. Render only intersecting visible rows.
  Calendar's current single plugin-wide `calendarEventScanCache` must not thrash between
  editors; keep current-minute/day refresh distinct from parsing.
- Theme cursor neutrality and clock-tag selection reveal update only affected lines.
  Preserve configured/unconfigured hue and tooltip results.
- Ledger-type marks discover visible links against the shared index and still resolve
  offscreen/same-note/cross-note targets. No full content parsing per link.
- Mail receipt rows retain their task-child context without splitting on scroll. Gmail
  hints are cursor-owned: update the old/new cursor-line output, use cached same-note
  target context, and preserve highlights-cue and target-file refreshes. Keep the
  already-landed mail refresh TTL/relevance gate unchanged.

Prove equality of visible ranges, classes, attributes, widget models and ordering
against the existing models. Cover a section/fence opener above the viewport, an
offscreen target edit, multiline selections, metadata-only mail changes, and
midnight/minute refresh. Run the affected gcal/event, Pomodoro, mail/no-reply, and
task-type suites plus the editor CPU gate. Add production output coverage for the
migrated renderers missing from the expanded workload.

## Phase task-structure

Own `264-plugin-task-reqs.js`, `264-plugin-task-drawer-marks.js`,
`264-plugin-task-anatomy-marks.js` and the document-cache boundary in its model, and
`241p-plugin-bank-marks.js`.

Reuse the already-existing requirement, drawer, and anatomy forests. Cache their line
indexes once instead of reconstructing `Map(rows.map(...))` on every update; avoid
anatomy's pre-cache `doc.toString()` on unchanged documents. Preserve model grammar,
generated/twin copies, owner boundaries, log recognition, and all vector fixtures.
Structural edits may invalidate the affected owner's entire block or rebuild the
document forest once; never invalidate only the edited line when an offscreen owner can
affect descendants. Bank tokenization becomes document/path cached with indexed visible
rows and independent report/catalog freshness.

Apply bounded selection reveal and range updates. Include requirements whose owner is
offscreen, nested owners, dropped/carried/excluded states, drawers with checkbox
content, anatomy logs/fences, bank day headings above the viewport, and bank selection
entry/exit. Preserve existing reading-view output. Add actual drawer and anatomy
production registration/output to the expanded performance workload, checking whether
`bob-cli-sq` has already supplied that coverage before duplicating it. Run structural
vectors/copy checks and bank/requirement/anatomy UI probes.

## Phase task-marks

Own the remaining ordinary task-line providers: `260-plugin-freshness-mark-render.js`,
`265-plugin-priority-marks.js` (finish the core integration only if needed),
`266-plugin-date-marks.js`, `264-plugin-task-tag-marks.js`,
`279-plugin-task-theme-editor.js`, `279-plugin-root-marks.js`,
`268-plugin-progress-marks.js`, `271-plugin-unblocked-glyph.js`,
`275-plugin-today-marks.js`, `277a-plugin-snooze-marks.js`,
`278a-plugin-snooze-row-paint.js`, and `291h-plugin-snooze-woken-pills.js`, with their
direct editor helpers.

Feed these providers shared line facts and cached syntax exclusions. Resolve selection
sensitivity by reading the builder, not deleting every `selectionSet` predicate
mechanically. Retain existing no-selection-refresh behavior. Keep freshness, date,
Today, and snooze facts current through existing snapshot/clock effects; only
source-derived facts go in the document cache. The freshness memo producer belongs to
`bob-cli-s9.16` and is not rewritten here.

Prove shared parsing across several simultaneously enabled providers, no output changes,
and no rebuilding unrelated rows on cursor movement. Cover selection overlap boundaries,
task versus plain/requirement lines, syntax exclusions, clock/day changes without edits,
mark toggles, inherited type changes, and source mode. Existing semantic tests remain
valid; update only tests that assert an obsolete unconditional rebuild implementation,
replacing them with observable parity/reuse checks. Supply group performance probes
through the core harness.

## Phase link-marks

Own `270-plugin-dependency-model.js`, `272-plugin-blocks-model.js`,
`278-plugin-relation-model.js`, `272d-plugin-block-mark-folds.js`,
`142f-block-marks-editor.js` and its mixin in `272c-plugin-block-marks.js`,
`284-plugin-task-link-marks.js`, `271b-plugin-frees-marks.js`,
`271c-plugin-off-clock-link-chips.js`, `271g-plugin-keep-moving-marks.js`, and
`291e-plugin-event-link-times.js`. Use the inventory to trace their actual production
registration paths.

Reuse shared visible task/link facts and document indexes, retaining ordering and the
specialized dependency/relation grammars. Preserve click targets, folds, tooltips,
editable source reveal, counterpart lookup, metadata refresh effects, and existing
selection-independent rings/pills. Distinguish decoration work from commands and gesture
writers; do not change dependency staging or task mutation.

Test long-note scrolling, folds, link target edits outside the viewport, selections
inside/across tokens, refresh-only updates, and two views. Run dependency, blocks,
relation, block-mark, task-link, frees, keep-moving, off-clock and event-time tests; add
focused production workload output and counter coverage for this group.

## Phase chips

Own `plugins/bob-chips/src/050-live-preview.js`, related context helpers, and only the
relevant update scheduling in `077-command-keymap.js`.

The current builder splits the full note, then calls
`copyChipCursorLineIsFenced`/`copyChipCursorInFrontmatter` for every visible line. Cache
or incrementally maintain that context once per document; no prefix scan per visible
row. Keep chip discovery viewport-bound. Map unchanged decoration ranges on edits;
selection movement recomputes only old/new affected chip lines or spans, including
same-line overlap changes. Preserve the command feedback painter's legitimate
focus/selection behavior and standalone plugin loading.

Retain exact copy/run payload bytes, widget positions and click/keyboard actions, atomic
source reveal, fences of varying delimiters, frontmatter and indented-code exclusion,
alt-click authoring, and preview state. Use the existing copy/command chip unit and
real-Obsidian suites, extend `scripts/test-copy-chips-live-preview-performance.cjs` to
exercise the real builder and repeated viewport/selection updates, and retain useful
chip output in the combined CPU gate. Editing a fence opener outside the viewport must
refresh all newly affected visible chips.

## Phase card-hosts

Audit and fix the remaining paths from the core inventory, centered on
`242k-plugin-record-sheet.js`'s unconditional selection rebuild and the shared
property-card hosts/coordinators. Inspect `220-plugin-heading-and-review.js`,
`240i-plugin-property-card-title-ownership.js`, `240wg-plugin-cabinet-absorb-editor.js`,
the `241*` catalogs/headers, `242v-plugin-record-walk-rail.js`,
`248c-plugin-bank-setup-hosts.js`, `249*-host*` card fragments,
`296d-plugin-intention-card-title-slot.js`, `bob-mail/src/055-plugin-archive-banner.js`,
and `bob-articles/src/035-plugin-look.js` where they participate in editor updates.

Determine whether each full-text access is command-only, already cached, genuinely
structural, or an avoidable update-time scan. Record evidence in the inventory; retain
already-correct paths. Cache necessary document models and scope inline decorations
without breaking block heights, title/frontmatter ownership, cabinet absorption, Find
reveal, folds, or rails. Remove selection rebuilds only when their observed output is
selection-independent. Selection-dependent card behavior may retain structural updates
only for its documented boundary transitions.

Audit other `selectionSet` listeners (navigation highlights/section-map, today/location,
pending settle, and command keymaps): record why behavioral cursor listeners remain, and
route any actual decoration inefficiency to its owner phase before integration. The
acceptance phase must have a disposition for every found hot path, not just the eight
originally named files.

Run the existing property/card/title/frontmatter/cabinet/record/heading tests and
focused real-Obsidian ownership/scroll/Find probes. Assert pure cursor motion outside
relevant boundaries does not remount cards or reparse full source. No catalog source
bytes or UI ownership contract may change for speed.

## Phase editor-acceptance

Integrate all phase results on the current tree, reconciling concurrent background and
gesture work without reverting it. Complete the inventory and expanded CPU coverage:
every changed renderer family must register through production setup, receive meaningful
updates, and produce expected decorations. Coverage is by provider identity/output, not
a fixed extension count that would forbid shared passes. Keep the unchanged legacy
workload separately comparable; adding coverage never justifies relaxing its existing
gate.

Run three unchanged-tree CPU calibration repetitions on athena after integration. Report
min/best, median, p95 and first-use separately for typing, pure selection, viewport-only
movement, and selection with scrolling. Include counters proving: one shared
visible-line fact scan, no full source materialization on unchanged-doc movement, no
selection-independent rebuilds, and bounded dirty-line work. Report the expanded
workload separately from the historical subset.

Lower legacy typing and cursor ceilings below 14 ms based on measured results; use the
established maximum run-best × 1.25, rounded up to 0.5 ms rule. Calibrate new workload
budgets transparently with the same method. If a legitimate hotspot still prevents
improvement, fix it in scope rather than deleting coverage or raising the legacy gate.
Lower changed plugin bundle ceilings to measured levels with documented headroom in
`scripts/plugin-bundle-budgets.json`; do not increase unrelated ceilings, minify
bundles, or silently absorb concurrent feature growth. Record exact provenance and
reconcile any unrelated growth separately.

Use `scripts/obsidian-perf.cjs` / `scripts/run-obsidian-perf-repeat.cjs` through
`/sase_monitor` for the long real-app runs. Follow `docs/develop/validation.md`: private
scratch vault, real key gestures, Dataview pills on, fixed fixture date, clean committed
plugin source and verified loaded builds. Start with a focused all-enabled probe, then
the three-scenario matrix. Publish only sanitized JSON and Markdown through
`sase artifact create`, using audited reads for earlier artifacts. Do not put vault
content or raw profiles in the repo.

Compare against the accepted baseline with exact source/config/fixture differences
disclosed. For a causal product comparison, obtain a fresh baseline and candidate on the
same frozen input with the same harness and Bob/Obsidian versions; never claim a speedup
from incomparable live snapshots. The legacy synthetic A/B is the deterministic
enforcement evidence if live-input comparability is unavailable. Report real-app
median/p95, first use, attributed CPU and Long Tasks with the known
unknown-attribution/instance-census limits. Attempt Mac measurement best-effort after
reading `tailnet.md`; do not block completion on an offline Mac.

Use existing real-Obsidian mark/card/chip acceptance runners for the changed surfaces,
adding a focused viewport/selection probe if none exercises incremental decorations.
Verify scroll out/back, folded ranges, edits above the viewport, undo/redo, source mode
and back, multiple selections, file switching, plugin reload, and metadata/time-only
refresh. Assert no lost/stale/duplicate marks, unchanged widget appearance/actions, and
no rendering writes to note bytes.

## Checks, deployment, and landing

Every coding phase runs its focused tests and `npm run build`, `npm test`, and
`npm run validate`; use `/sase_monitor` for long commands. Commit generated bundles
through the SASE finalizer, never hand-edit them. Maintain explicit package test lists.
Update the performance inventory and `docs/develop/validation.md` to match final
coverage/budgets; run `npm run docs:gen` and `npm run docs:check` for changed plugin
docs. Run bob-cli `just check` and the required docs gates if that repo is changed. No
CLI contract or release metadata change is planned.

After each plugin change, run `bob plugins sync` under the repo's deployment rules. If
another agent's deploy is protected, fetch and follow `docs/develop/deployment.md`;
never force an overwrite. Final integration repeats the complete package gates and
verifies the deployed changed bundles with a focused real-Obsidian smoke. Record
before/after measurements, checks, deployment and sanitized artifact references on phase
beads, and summarize for the parent acceptance worker.

Child phase workers close only their assigned phase after checking
`sase bead epic-symbols <phase-id>` and resolving/re-keying leftovers. They never close
ancestors. Discovered out-of-scope work is a `PROPOSED FOLLOW-UP:` note on their own
phase, not a newly created bead. A failure reproduced identically on the clean base is
documented as such, citing any existing tracking bead, and does not leave a completed
phase open.

The child epic land agent owns integration evidence for completing delegated
`bob-cli-s9.15`, including `sase bead epic-symbols bob-cli-s9.15` (none at planning
time), under the host's delegated landing lifecycle. Its child workers provide evidence
only. Do not close `bob-cli-s9` or change its accepted decisions. Leave `bob-cli-s9.15`
in progress while this proposal/implementation is pending.
