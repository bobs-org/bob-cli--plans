---
tier: epic
title: Narrow CapturePanelModel's keystroke work
goal: CapturePanelModel updates only the views that consume each keystroke result,
  keeps exact cached draft text, and prepares completion and picker presentations
  away from the main actor without changing capture behavior.
phases:
- id: editor_state
  title: Isolate editor and parse observation and cache the draft text
  size: medium
  depends_on: []
  description: 'editor_state: move editor text, selection, and parse presentation
    into a scoped observable owner; migrate its view consumers and cache plainDraft
    at text-change boundaries. Preserve native editing and parse freshness, and add
    publication and cache guards.'
- id: preview_state
  title: Isolate preview observation without weakening freshness
  size: medium
  depends_on:
  - editor_state
  description: 'preview_state: move preview presentation and its held-output state
    into a scoped observable owner, migrate preview and footer consumers, and preserve
    the approved dim cue, current-draft authorization, and explicit-preview behavior.'
- id: completion_state
  title: Isolate completion and picker observation
  size: medium
  depends_on:
  - preview_state
  description: 'completion_state: move inline completion and picker presentation into
    a scoped observable owner; migrate picker, menu, focus, and sizing consumers and
    finish the shell observation boundary so hot child changes do not broadcast through
    CapturePanelModel.'
- id: presentation_worker
  title: Prepare completion and picker presentations away from the main actor
  size: medium
  depends_on:
  - completion_state
  description: 'presentation_worker: extract pure response shaping and picker index
    preparation into a bounded worker, apply finished values under analysis and picker-session
    revision guards, and verify stale-work rejection, row parity, and the final observation
    boundaries.'
proposed_by: bbugyi200.athena.bob-cli-t1.11
proposed_with: codex/gpt-6-astra
parent_bead: bob-cli-t1.11
create_time: 2026-12-02 14:06:03
status: done
bead_id: bob-cli-t1.11.1
---

- **PROMPT:** [prompts/202612/capture_main_actor.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/capture_main_actor.md)
- **PARENT:** [202612/capture_panel_latency.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_panel_latency.md)
- **BEAD:** [bob-cli-t1.11.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-t1/bob-cli-t1.11.1.md)

# Narrow CapturePanelModel's keystroke work

## Scope and starting evidence

This is the implementation child epic for `bob-cli-t1.11`, the `mac-main-actor` phase of
`plan:202612/capture_panel_latency.md`. Implement that phase only. Its description and
approved design require scoped observable editor/parse, completion/ picker, and preview
state; off-main picker indexing and response shaping; and a cached `plainDraft`. Each
phase below is one bounded coding-agent assignment. Dependencies are serial because all
four touch the coordinator and view tree.

The assigned phase was in progress when inspected and had no earlier-work notes. The
clean linked `bob-mac-capture` checkout was at `eb6d9ef4`. Already landed: signposts
(`1afefba0`), hidden refresh work (`b5393e28`), latest-wins lane scheduling and
token-start pools (`bb977022`, `1210957e`, `d08be92b`), and held previews (`eb6d9ef4`).
Retain those implementations. Recheck current history before editing; do not replay
their changes. The bob-cli checkout was at `d6bbf9bd`.

Confirmed remaining work in `Sources/BobMacCapture/`:

- `CapturePanelModel.swift` remains a roughly 26,000-line `@MainActor`
  `ObservableObject`, with editor, parse, completion, picker, and preview values all
  published by that object. `CapturePanelView.swift` has fourteen broad model observers;
  picker and specialized card files add more.
- `plainDraft` builds `String(attributedDraft.characters)` on every read.
- `applyParse` publishes several fields, updates record/grammar presentation, and
  highlights the editor. `handleCompletionResponse` performs routing and presentation
  work on the actor inherited by the analysis task.
- Each source constructs an index before `presentPicker`; that method also calls
  `index.presentation(filter:)` synchronously. `updatePickerFilter` and scope,
  chip-reopen, and relation-flip paths have additional presentation calls.
- Existing per-source indexes in `CaptureCore` are largely immutable `Sendable` values.
  The app's `CapturePickerIndex` wrapper is not yet declared `Sendable`. This supports a
  small worker boundary without porting Bob's semantics.

## Binding decisions and limits

The enclosing epic's final choices remain `updating_cue = dim` and
`latency_record = yes`. Do not re-ask them. The decision record belongs to
`bob-cli-t1.14`; this child epic edits no memory.

- `decisions:mac-capture-is-a-thin-client`: Bob owns grammar, candidate meaning,
  replacement ranges, previews, and writes. Swift only reshapes Bob's returned facts and
  runs existing presentation algorithms. Keep subprocess arguments, counts, lane
  scheduling, JSON compatibility, and old-Bob fallbacks unchanged.
- `decisions:capture-expands-unique-type-prefixes` and
  `decisions:capture-type-expansion-types-the-lead`: preserve Bob-authored expansion
  eligibility, marker/lead undo steps, type-ahead, peel, and held Return behavior.
  Completion preparation must not authorize an edit.
- `decisions:relation-equals-alias-and-flips`: keep direction flips, selection and
  filter rules, and the fast double-equals literal escape.
- `decisions:similar-tasks-are-a-settled-heads-up`: keep its settle lane, held rows,
  action semantics, and Bob-authored matching unchanged.
- `decisions:idle-capture-shows-ledger-agenda`,
  `decisions:idle-capture-shows-day-ribbon`, and
  `decisions:hidden-walk-marks-refresh-on-show`: preserve the idle agenda, fixed eye
  line, day ribbon, and already-landed hidden refresh rules.
- `decisions:q-and-ctrl-bracket-mirror-esc`: keep focus-sensitive dismissal through the
  existing Esc dispatch.

Do not add snapshot pools or open-first protocol options: those belong to
`bob-cli-t1.13`. Do not change Rust capture semantics, release versions, changelogs, the
SwiftUI observation framework, or the app's installation. No new daemon, FFI, grammar,
ranking rules, or whole-model cleanup is part of this refactor.

## Architecture common to the phases

Keep `CapturePanelModel` as the main-actor orchestration and action facade. Give it
stable, privately owned observable child objects, provisionally named
`CaptureEditorState`, `CapturePreviewPresentationState`, and `CaptureCompletionState`.
Move the stored published values to their actual owner; never maintain duplicate mutable
copies. Existing coordinator getters/setters may forward to the child to preserve
command and test call sites, but must not publish again or forward a child's
`objectWillChange` to the parent.

Observe children only in the real `View` structs that consume them. A computed
`some View` property inside the root is not an observation boundary. Split those regions
into concrete views where necessary. Command callbacks may retain a plain coordinator
reference. A footer, record card, or sizing adapter that needs multiple domains can
observe the necessary narrow inputs; do not simply observe all three children at the
root. Keep focus requests and panel lifecycle in the coordinator. Use small equatable
projections for shell visibility/layout dependencies and publish them only when their
values change. Avoid redundant status/visibility assignments that would recreate the
parent broadcast on every parse. Preserve genuine status, error, accessibility, and
submit-state transitions.

Audit every moved property's consumers: SwiftUI bindings, `.onReceive` publishers,
`.onChange`, AppKit/native editor adapters, computed presentation helpers, and tests.
Any property observer with side effects must keep the same ordering explicitly in the
coordinator transition; moving storage must not silently drop those effects. Account for
Combine's `@Published` will-set behavior when updating projections.

Retain signpost names and boundaries. Add narrow counters or injectable preparation
hooks for deterministic tests, rather than wall-clock performance assertions. Main-actor
editor painting, native undo, focus, and final state publication remain on main. Only
immutable presentation inputs/results cross the worker boundary.

## Phase editor_state

1. Introduce the editor/parse state in a focused file. Move `attributedDraft`,
   `editorSelection`, parse diagnostics, latest parse, and parsed template into it. Keep
   analysis freshness and process identity authorization in the coordinator. Record
   presentation and grammar notices must subscribe to the correct parse inputs when they
   currently depend on these values.
2. Cache the exact plain text at text-changing boundaries. Cover native TextEditor
   bindings, `editorTextDidChange`, `setPlainDraft`, programmatic rewrites,
   clear/restore, stash/template application, undo/redo, and direct test assignments.
   Highlight-only transforms and selection changes must preserve the cache without
   reconstructing the characters. Synchronize it before an action can read the new
   draft; do not wait for a later SwiftUI callback. Preserve the setter's existing
   orchestration and avoid overlapping `AttributedString` mutation/access.
3. Extract the editor observation region, including its height/selection callbacks and
   record-route/marker overlays. Rewire `model.$editorSelection` and editor bindings to
   the owner. Keep only real shell transition inputs in the root.
4. Extend `CapturePanelPublishTests` and focused editor tests: parse/highlight changes
   reach editor consumers without parent broadcasts when shell state is unchanged;
   repeated plain-text reads do no reconstruction; text edits update exactly; Unicode,
   IME/native updates, undo/redo, and attribute-only repaint preserve text and
   selection. Reuse existing malformed-span and native-rewrite cases.
5. Document the editor owner and text-cache invariant in the Mac architecture page; add
   the concrete guard names to bob-cli's capture-performance runbook.

Done when editor/parse updates have a real observation boundary and every supported
draft mutation keeps cached text exact. Other domains can still publish through the
coordinator until their phases, but this phase must compile and pass its checks.

## Phase preview_state

1. Move live preview state, held outputs, updating-cue visibility, preview results,
   output draft, destination/open-plan data, pending close presentation, and preview
   refusal presentations to the preview owner. Keep capture-success state separate
   unless a renderer actually needs it. Inventory similar-task and Gmail-peek display
   inputs so the preview observes their existing owner without widening the shell.
2. Preserve `previewState`'s effects (`releaseAgendaHold`, `settlePreviewHold`), grace
   cancellation, `clearPreviewOutputs`, explicit preview, failures, and lifecycle reset
   behavior. Do not convert held presentation into submit authorization.
3. Give the preview pane and dependent footer/open-hint/ghost-title views explicit
   subscriptions. Keep the dim/header-progress branch and measured-height behavior.
   Route shell sizing changes through deduplicated metrics/projections.
4. Test that preview-only updates do not notify editor/completion/parent observers
   unless a shell value genuinely changes. Run and extend the existing held-card,
   caret-move, grace, stale pull-in/past-window, refusal, and explicit-preview tests.
5. Update owner documentation and register actual guards in the runbook.

Done when a held/settled preview updates only its consumers and all current-draft
freshness checks still reject stale actions.

## Phase completion_state

1. Move `completionResponse`, selected completion index, File-under menu state,
   `picker`, `pickerPresentation`, and `pickerChip` into the completion owner. Include
   related presentation-only values (such as the alias-tip row) after auditing their
   consumers; keep lifecycle, generation, and action authorization in the coordinator.
   Preserve the single source of truth for picker row identity.
2. Migrate inline menu, picker, filter, chip, record fallback, selection, and relevant
   footer views. Update binding and publisher call sites across `CapturePanelView`,
   `CapturePickerView`, record and pull-in views, and controller/native adapters. Keep
   row order, fixed picker budget, focus repair, and keyboard routing identical.
3. Finish the shell boundary audit across all three owners. Parent views may observe
   small visibility/focus/geometry projections, never retransmit every child change.
   Deduplicate unchanged shell/status values without losing announcements.
4. Extend publisher tests with a cross-domain matrix: highlight, completion selection,
   picker filtering, and preview refresh each notify only their consumers. Add a hosted
   view regression for unrelated subtree reevaluation using a test-only counter if
   needed. Retain layout, eye-line, selection, picker marker, scope-swap, alias, and
   type-expansion tests. Assert outcomes, not a total @Published count.
5. Update architecture and guard documentation. Leave this phase's preparation
   algorithms synchronous; the next phase changes their executor behind the now stable
   publication API.

Done when the root no longer subscribes to all hot data indirectly, menus/pickers update
correctly, and cross-domain observation tests pass.

## Phase presentation_worker

1. Extract immutable request/result values for existing completion response shaping,
   parse-derived presentation decisions (including `pickerNeed`), index construction,
   and initial filtered presentation. Reuse the `CaptureCore` index implementations; add
   checked `Sendable` conformances or smaller value snapshots as needed. Do not use
   unchecked Sendable to carry AppKit objects or the mutable coordinator.
2. Use a bounded non-main executor: one active preparation and one replaceable latest
   request per relevant lane/session, with cancellation on lifecycle invalidation.
   Merely wrapping work in the existing inherited `Task {}` is insufficient. Pure work
   uses a dedicated actor or explicitly detached worker without capturing the main-actor
   model. Main remains responsible for interaction routing and edits.
3. Capture analysis generation, exact draft, caret/requested cursor, Bob identity, and
   applicable picker session/source/range/scope revision. Revalidate after every
   suspension and immediately before publishing. A same-draft caret move, hide/show,
   cancel/reopen, client change, relation flip, or Go To scope swap must invalidate
   obsolete work. Keep current typed filter/selection/budget when replacing a held
   snapshot; an old job must never resurrect a closed picker or unlock the editor.
4. Migrate all index construction and initial presentation paths, including chip reopen,
   relation flips, Go To toggles/swaps, and warm-note snapshots. `presentPicker` becomes
   a guarded apply of a finished presentation. Keep local filter semantics; if filtering
   is queued with the worker, give it its own filter revision and retain immediate field
   text. An accept must never splice a row from an obsolete filter. Test the existing
   New ID type-through path explicitly.
5. Preserve current bob-call scheduling and completion expansion ordering. An already
   awaited completion gate, zero-debounce expansion, held Return, and deferred alias
   rewrite must settle exactly once even when a preparation is superseded or canceled.
6. Add deterministic tests with injected, bounded preparation barriers: main-actor
   responsiveness while preparation is held; out-of-order/stale result rejection;
   cancel/reopen and Bob-identity changes; at most one active plus one pending job; and
   no new subprocess calls. Cover every picker source with before/after index and
   presentation parity (row IDs, order, counts, warnings, refusal and partial fallback,
   selection and budget). Add focused tests to existing hosted suites, not a separate
   duplicate interaction harness.
7. Keep `apply-parse-ui`, `picker-index`, and `keystroke-to-paint` meaningful: index
   preparation must be measured where it now runs, without silently changing an existing
   span's meaning. Add a distinct span if needed. Update architecture, diagnostics, and
   the runbook with owners, revision guards, and test names.

Done when only finished presentation publication and native UI work execute on main, the
response cannot outlive its authorized revision, and the full existing hosted behavior
suite remains green.

## Verification required in every coding phase

Open `bob-mac-capture` through `/sase_repo`, read its current `AGENTS.md`, and work only
at the path it returns. Format only changed lines. Run `just portable-check`; it does
not verify the AppKit/SwiftUI targets. For those, best-effort compile an isolated
scratch rsync copy on `mac` (exclude `.git` and `.build`) with `Scripts/bundle.sh` and
`just typecheck-tests`, then remove the scratch copy. Read the tailnet memory before
remote access. Never use Bryan's checkout or install a build. The Mac's Command Line
Tools lack XCTest; CI must execute hosted tests.

Before landing Swift, run the repo's `Scripts/macos-ci-check`, following `/sase_monitor`
for this long gate. Watch the exact-SHA macOS run after every push. Fix introduced
failures, including compile and concurrency errors. Run `just docs-check` in each
repository whose docs changed. Mac docs belong in that repo's `docs/`; do not edit
bob-cli's mounted Mac documentation mirror. Run bob-cli's required checks for its
runbook edits. Do not skip compilation to finish a phase.

Use injected debounce/grace values and fake-bob fixtures. Every async test barrier or
continuation must time out and clean up; no absolute latency CI thresholds. If a failure
reproduces identically on the clean base, record evidence as a `PROPOSED FOLLOW-UP:`
note on the assigned phase, referencing any existing tracker, and follow the enclosing
epic's baseline-failure completion rule.

Each phase records its changed paths, named guards, tested SHA/run URLs, and any
measurement gap in its own bead. Register newly produced evidence artifacts with
`sase artifact create`; consume previous artifacts through `sase artifact read`. Before
closing each assigned child phase, run `sase bead epic-symbols <that-phase>` and resolve
or re-key leftovers. Child phase workers close only their own bead and create no task
beads; follow-ups are notes for the land agent.

## Child epic landing and parent-phase completion

The child epic land agent verifies all four phases together, reviews the final
observation/worker call graph, and confirms exact-SHA macOS build/test evidence. It adds
a concise evidence note to `bob-cli-t1.11` identifying the landed commits, publication
guards, cache tests, stale-result tests, and measured limitations.

For performance proof, compare `apply-parse-ui` and `keystroke-to-paint` (plus
`picker-index`) before/after on the reference Mac using the same drafts and Bob binary:
ordinary task text, `#`/`=` menus, large task/dependency pickers, picker filtering, and
a linked preview. Use `Scripts/capture-perf-report`, recording the tested app SHAs,
sample counts, p50/p95, and whether the scenario was warm. Obtain an app run only
through an already authorized workflow; do not install over Bryan's app. If Bryan cannot
run the build, record exact-SHA CI/structural evidence and explicitly leave live timing
proof to `bob-cli-t1.14`, as the enclosing phase permits. Never claim timings from an
older installed build prove this refactor. Only that enclosing acceptance phase freezes
budgets and writes decision memory.

After all child work is complete and verified, the child epic's land agent completes the
enclosing phase `bob-cli-t1.11` as requested by this assignment: run
`sase bead epic-symbols bob-cli-t1.11`, resolve/re-key any remaining symbols to an
appropriate still-open bead, then
`sase bead close bob-cli-t1.11 --note "<verified implementation and gates>"` once its
descendants permit closure. This is a land-agent responsibility, never authorization for
a child coding phase to close an ancestor. Do not close `bob-cli-t1` or any other
ancestor. Keep `bob-cli-t1.11` in progress while proposing this plan; planning alone is
not completion.
