---
tier: tale
size: medium
title: Finish capture presentation isolation and held-row behavior
goal:
  Complete bob-cli-t1.11.1 by preserving held picker rows, preparing pure completion
  presentations off main, scoping the concurrent Gap Note UI, restoring truthful
  disabled labels, and closing the epic and its parent phase.
proposed_by: bbugyi200.athena.bob-cli-t1.11.1.land
proposed_with: codex/gpt-6-astra
bead: bob-cli-t1.11.1
status: done
---

- **PARENT:**
  [202612/capture_main_actor.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_main_actor.md)
- **BEAD:**
  [bob-cli-t1.11.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-t1/bob-cli-t1.11.1.md)
- **AGENTS:**
  - [bbugyi200.athena.bob-cli-t1.11.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t1.11.1.land.md)
- **COMMITS:**
  - [cf4425f](https://github.com/bobs-org/bob-cli/commit/cf4425fb106d696d1f26e2590de203e014845306)
    — docs(capture): register picker-hold, gap-note, and pending-preview guards

# Finish capture presentation isolation and held-row behavior

Implement only the remaining work found by the land audit of `bob-cli-t1.11.1`, whose
approved plan is `plan:202612/capture_main_actor.md`. This is one bounded coding
assignment in the existing state owners, worker, views, and tests. The original four
phases are closed; do not replay them. This tale has no land agent. Its coder must
complete the closeout below, including parent phase `bob-cli-t1.11`, in the same turn as
its final code.

## Verified starting point

Open `bob-mac-capture` through `/sase_repo` and read its `AGENTS.md`. The land audit
used bob-cli `ad296c2b` and Mac `1a9631e2`. Refresh history before implementation. The
Mac push CI
[47026568175](https://github.com/bobs-org/bob-mac-capture/actions/runs/47026568175)
passed. Verification snapshot `baa7950b` has the identical tree
`6c30f6fa627a9963b27899896d11e900437e30e0`; its
[47026931765 run](https://github.com/bobs-org/bob-mac-capture/actions/runs/47026931765)
passed lint, build, tests, bundle, signature, smoke, and install/reinstall gates.

The audit read all four children and every note. Mac commits `666ebee8`, `3cdae5a7`,
`2ddcd36d`, and `45bbf532` added the owners/cache/worker; `cde14982` and `fc7a993a`
fixed compilation; `3c0d0c59`, `63b25ee7`, `618561eb`, `2b1bc7ac`, and `1a9631e2`
adapted tests. Bob-cli commits `e85a7268`, `612f1f4f`, `88a66f5a`, and `781e8266` added
the runbook guards. Keep the exact text cache, preview freshness checks, three scoped
owners, native undo behavior, and bounded worker already present.

Green CI misses these remaining requirements:

- `CapturePanelModel.presentPicker` clears `pickerPresentation` before awaiting
  preparation. `updatePickerFilter` does the same for more than 80 candidates.
  `CapturePickerView` consequently renders empty rows and an immediate spinner on each
  asynchronous filter. This violates the enclosing approved held-row behavior.
- `CapturePresentationWorker` prepares picker indexes/filter results and parse-need
  priority, but pure inline completion shaping remains on main:
  `applyNonActiveTaskCompletion`, `notebookPlaceMenuInitialIndex`,
  `placeMenuPresentation`, and `taskTypeMenuPresentation` scan/build responses there.
  The root view also derives directive headers and place-menu layout from raw child
  state, beyond its current context/count/visibility projections.
- `618561eb` changed four pending-preview action-title assertions from Close/Start to
  Capture. `primaryActionTitle` returns Capture before consulting pending state because
  trimmed previews cannot authorize the full draft. The documented behavior in Mac
  `docs/capture-previews.md` still requires disabled Close/Start. Presentation labels
  and permission to submit must remain distinct.
- Concurrent Mac commit `6671b3aa` added the Gap Note card. Its `GapNoteSession` calls
  `onChange` several times per text edit; `presentGapNoteOffer` forwards every event
  through `CapturePanelModel.objectWillChange.send()`. Integrate this new keystroke
  surface with the scoped observation architecture.

Other drift is already compatible: `44a4daa3` keeps ribbon rings within their view and
core presentation; `d9f1a04a` trimmed preview docs; the pre-phase clip UI `4fedae8c` and
preview stack fix `6e50efe1` remain intact. Later bob-cli clip, Gap Note, root, and
cache changes do not require a second Swift semantic implementation.

## Binding decisions and boundaries

The final enclosing choices remain `updating_cue = dim` and `latency_record = yes`. Live
timing and the decision record belong to `bob-cli-t1.14`; this tale edits no memory and
changes no budgets.

Honor the existing decisions:

- `decisions:mac-capture-is-a-thin-client`: Bob owns grammar, meaning, ranges, previews,
  and writes. Prepare existing returned facts only; preserve subprocess arguments,
  counts, scheduling, JSON compatibility, and older-Bob fallbacks.
- `decisions:capture-expands-unique-type-prefixes` and
  `decisions:capture-type-expansion-types-the-lead`: preserve Bob eligibility, native
  marker/lead undo, peel, type-ahead, and held Return ordering.
- `decisions:relation-equals-alias-and-flips`: preserve direction flips, filters,
  selection rules, and the fast literal double-equals escape.
- `decisions:similar-tasks-are-a-settled-heads-up`: preserve the settle lane and
  Bob-authored results and actions.
- `decisions:idle-capture-shows-ledger-agenda`,
  `decisions:idle-capture-shows-day-ribbon`, and
  `decisions:hidden-walk-marks-refresh-on-show`: preserve the fixed eye line, dedicated
  agenda/ribbon presentation, and hidden refresh rules.
- `decisions:q-and-ctrl-bracket-mirror-esc`: dismissal aliases still use Esc's dispatch.

Do not add snapshot pools/open-first protocol options (owned by `bob-cli-t1.13`), change
Rust capture semantics, migrate observation frameworks, install over Bryan's app, or
edit release versions/changelogs. Preserve newer concurrent work, including Bob-reported
Go To sigils; do not hard-code the older slash syntax from comments.

## Implementation

1. **Preserve held picker presentations through preparation.** In
   `CaptureCompletionState`, `CapturePanelModel`, and `CapturePickerView`, distinguish
   the last good rendered presentation from the revision authorized for actions. Hold
   rows, count, selection display, and the session's fixed row budget while a
   replacement filter/index is pending. Keep filter text immediate. Apply the approved
   delayed dim/header glyph; a fast answer never flashes the cue, and only a first load
   without prior rows may show an empty loading surface. Cancel cue timers on settle,
   failure, close, hide, and supersession. Preserve intentional session changes and
   existing Go To swap failure behavior; never present old rows as current facts of an
   unrelated picker.

   Keep generation, exact draft/caret, Bob identity, picker session/source/range,
   filter, and scope guards. Held rows must not authorize keyboard, click, modified
   Return, or submit actions. Do not let the existing `pickerPresentation` setter
   silently mark retained rows current for a new filter. Preserve first-open intent if
   the user types before the initial preparation finishes, including budget, selection,
   alias-tip delivery, status, and swap completion. A replaced waiter must settle
   exactly once. Retain the <=80 local filter fast path and New ID type-through.

   Extend deterministic barrier tests with >80 candidates: rows remain mounted while
   preparation is held; cue appears only after grace; fast answers do not show it;
   obsolete rows cannot be accepted; latest filter wins; cancellation/reopen, same-draft
   caret changes, scope/direction swaps, and Bob identity changes reject obsolete
   results. Update `CapturePickerTestWaiters` to wait for the current settled
   publication, not merely nonnil presentation (which may now be held). Every barrier
   must have a bounded timeout and guaranteed release/cleanup.

2. **Finish pure completion preparation and its observation boundary.** Extract
   immutable inputs/results for the existing pure candidate/menu construction, grouping,
   and initial-selection calculation into the bounded worker. Reuse
   `CapturePlaceMenuPresentation` and `CaptureTaskTypeMenuPresentation` (already checked
   Sendable), rather than inventing new ranking or grammar. Retain action routing,
   native attribute painting, focus, edits, and final publication on main. Cache
   prepared presentation facts in the completion owner so view getters do not repeatedly
   rebuild the response. Selection/temporary-hide changes must update their display
   without redoing unrelated preparation or adding Bob calls.

   Capture response identity plus analysis generation, exact draft/caret, Bob identity,
   and relevant menu selection/query inputs; revalidate after every suspension and
   before applying. Keep completion gates, cached-route completion, zero-debounce
   expansion, held Return, and deferred alias rewriting settling exactly once when work
   is replaced or canceled. Do not use unchecked Sendable for UI objects.

   Finish the shell-consumer audit while wiring the prepared values: directive group
   header count, place-menu row/group/empty-hint geometry, and record-preview change
   line sizing currently read child values from the root. Supply deduplicated equatable
   layout projections or a real narrowly subscribed sizing view where needed. Account
   for `@Published` will-set ordering. Do not subscribe the root to all child events.
   Test equal-count responses with different grouping/geometry, selection-only changes,
   off-main preparation with main responsiveness, bounded latest-wins work, stale
   completion rejection, presentation parity, and unchanged subprocess counts. Keep
   existing expansion and alias tests meaningful.

3. **Scope the concurrent Gap Note card.** Give the app-side Gap Note presentation a
   narrow observable owner/adapter, observed by `CaptureGapNoteCard`. Keep the portable
   `GapNoteSession` state machine and Bob writes authoritative and unchanged. Route its
   text/recall notifications to that owner rather than rebroadcasting through the panel
   model. The coordinator retains actions, receipt dismissal, focus/lifecycle, and
   deduplicated shell visibility/geometry transitions. Preserve listener teardown,
   refusal and retry, recall focus, layered Escape, the saved receipt, and Record
   instead's `setPlainDraft` path. Test that text/recall changes reach the card without
   parent/editor/preview/completion publications when shell state is unchanged, while
   open/save/dismiss still produce their real lifecycle changes.

4. **Restore truthful pending-preview labels.** Show the current pending state's
   Close/Start verb while its button is disabled; an ordinary stale held preview still
   cannot claim authority. Keep `previewAuthorizesActions`, `canSubmit`, Return, and
   explicit-preview freshness checks intact. Restore the four weakened assertions in
   `CapturePanelModelTests` (close list, start list, invalid bare-x list, and dangling
   Work Log) and assert submit remains refused. Preserve publication waits rather than
   changing expected product behavior to accommodate asynchronous preparation.

5. **Verify and update the focused documentation.** Run `just portable-check` in the
   linked Mac repo. Read tailnet memory before attempting the required best-effort Mac
   scratch bundle and `just typecheck-tests`; use an isolated rsync copy without
   `.git`/`.build`, remove it afterward, and never use the live checkout or install. An
   offline Mac does not waive hosted compilation/tests. Use `/sase_monitor` for long
   gates and run `Scripts/macos-ci-check` on the final working tree before closeout.
   Record its exact snapshot SHA/tree and successful macOS run. After any push performed
   before closeout, watch the exact pushed SHA through the same skill. Do not make
   closeout depend on this tale's eventual finalizer commit or push; a verified
   identical-tree precommit snapshot is the gate for the final code turn.

   Read docs memory before edits. Update Mac `docs/develop/architecture.md` and
   `docs/diagnostics.md` only as needed to describe actual owners/preparation, and
   register the new concrete guard names in bob-cli
   `docs/develop/capture-performance.md`. Run `just docs-check` in each repo whose docs
   changed, and `just check` for bob-cli file changes. Do not run `just check-full`.
   Keep `apply-parse-ui`, `picker-index`, and `keystroke-to-paint` meaningful; add a
   distinct preparation span if useful rather than silently changing a span's meaning.
   No absolute wall-clock CI thresholds.

   Fix introduced failures. For genuinely unchanged unrelated gate failures, record
   exact evidence and apply the enclosing baseline-failure rule, retaining the triage
   below. A check-full failure after a check pass would be test infrastructure, not
   remaining epic work. Live before/after Mac timings are not available from the audit;
   explicitly leave them to `bob-cli-t1.14` unless an already-authorized, non-installing
   workflow can measure these exact changes.

6. **Finish the landing in the final code turn.** Re-read `bob-cli-t1.11.1` and every
   child/notes, its linked `plan:202612/capture_main_actor.md`, and `bob-cli-t1.11`;
   review any new commits on both repositories since the audit and integrate affected
   call sites. Confirm all descendants and linked child plans are complete. Record final
   implementation, deterministic guards, checks, CI SHA/tree, measurement limitation,
   and all follow-up dispositions in the epic close note.

   Run `sase bead epic-symbols bob-cli-t1.11.1`. Resolve every listed exemption by
   wiring, privatizing, a justified non-test pragma, or deletion; re-key only to a
   still-open later bead that genuinely needs it. Then run
   `sase bead close bob-cli-t1.11.1 --note "<verified implementation, integration, gates, and all follow-up outcomes>"`.
   If a close names unfinished phases, finish or reopen them; never force successful
   nested landing. `--force --reason ... --resolution canceled|superseded` is only for
   an actual deliberate cancellation/supersession, never to make a close succeed. If a
   symbol causes rejection, fix it and close normally. Run `just symvision` if available
   (neither audited justfile currently has it). Set `status: done` in the epic's PLAN
   file, resolved from `sase bead read`; its canonical reference is
   `plan:202612/capture_main_actor.md`. Use `/sase_repo` for the plans repository if
   needed before editing its files.

   Re-read `sase bead read bob-cli-t1.11.1 -r "Need the parent link"`. Its parent is the
   phase `bob-cli-t1.11`. Verify this repair plus the four completed phases fulfill that
   phase's scoped observation, cached draft, and off-main shaping requirements; append
   the evidence and explicitly retain the timing gap for `bob-cli-t1.14`. Run
   `sase bead epic-symbols bob-cli-t1.11`, resolve or legitimately re-key every entry,
   then run
   `sase bead close bob-cli-t1.11 --note "<verified implementation, integration, CI, and deferred live timing evidence>"`.
   Confirm `just symvision` if available. Leave containing epic `bob-cli-t1` to its
   waiting land agent, and leave `capture_panel_latency.md` wip. End through
   `/sase_final`; no closeout step waits for this work's own commit SHA, push, or CI.

## Follow-up triage already completed by the lander

Retain these seven proposal outcomes in the close note; do not create duplicate tasks.
The epic's FOLLOW-UP TRIAGE note contains the full evidence and attribution.

1. `.1` note #1, `note_goto` search smoke: corroborated on active `bob-cli-sz`. Current
   source still omits the term expected at `#double-slash-picker`; the local built index
   is stale. Go To phase `.sz.1` owns the source change, not this epic.
2. `.1` note #4, seven baseline macOS failures: current exact-SHA CI passes. The
   Close/Start assertions were weakened by this epic and are repaired above; the other
   obsolete failures warrant no new task. The independent t1.9 cancellation hang already
   lives on `bob-cli-t1`, and one green run does not prove it fixed.
3. `.2` note #1, docs budgets: independent `+1` added to `bob-cli-s2` for JSON outputs
   (6117/6000 at `ad296c2b`); causal overages also recorded on active `bob-cli-t2` for
   its docs-seal phase `.13` (configuration 6044, vault-format 6091, JSON 6117). Mac
   capture-previews is 6000 after `d9f1a04a`: decline the resolved overage. The
   develop/plugins/validation 8000 cap is warning-level, not a failing gate: decline
   that proposed CI bug. No new task.
4. `.3` note #2, preview redeclaration/build errors: fixed by `cde14982`/`fc7a993a` and
   verified in full current macOS CI; no task.
5. `.3` note #3, docs budgets: consolidated into outcome 3.
6. `.4` note #4, content caps: consolidated into outcome 3.
7. `.4` note #5, duplicate vault_cache module: resolved by `b8cdc3c9` removing the
   orphan and `3853ce41` naming the explicit module path; decline as obsolete.

No new task beads were created. Do not broaden this tale to repair the Go To or Gap
Notes documentation, the t1.9 lane flake, or the containing epic's timing acceptance.
