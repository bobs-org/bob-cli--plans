---
tier: tale
size: medium
title: Finish Change Parent lifecycle integration and land its epic
goal:
  Repair the remaining Change Parent lifecycle defects, verify the integrated feature,
  and close bob-cli-vg.7.1 and parent phase bob-cli-vg.7.
proposed_by: bbugyi200.apollo.bob-cli-vg.7.1.land
proposed_with: codex/gpt-6-astra
bead: bob-cli-vg.7.1
status: done
---

- **PARENT:**
  [202612/refs_change_parent.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/refs_change_parent.md)
- **BEAD:**
  [bob-cli-vg.7.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-vg/bob-cli-vg.7.1.md)
- **AGENTS:**
  - [bbugyi200.apollo.bob-cli-vg.7.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-vg.7.1.land.md)
- **COMMITS:**
  - [57c9e88](https://github.com/bobs-org/bob-mac-capture/commit/57c9e8867a157eac6c52d8c8fbc84601ca68a763)
    — fix(mac-capture): keep Change Parent writes across hide and scan

# Finish Change Parent and its landing

This is the remaining work from the landing audit of **bob-cli-vg.7.1**. One coder can
finish this bounded change in the existing Refs coordinator and tests. This tale has no
land agent: its coder must perform the closeout below, including closing
**bob-cli-vg.7.1**, marking **plan:202612/refs_change_parent.md** done, and closing the
original parent **phase bob-cli-vg.7**. Leave the containing epic **bob-cli-vg** to its
already-waiting land agent.

Read the assigned tale bead, `bob-cli-vg.7.1`, both children `bob-cli-vg.7.1.1` and
`bob-cli-vg.7.1.2`, and parent phase `bob-cli-vg.7` through `sase bead read`. Read the
approved context with `sase artifact read plan:202612/refs_change_parent.md` and
`sase artifact read plan:202612/ref_reparent_residence_rule.md`, supplying specific
reasons. The latter's `mac-change-parent` section is this work's parent scope. Open
bob-mac-capture through `/sase_repo` and read its `AGENTS.md`; paths under `Sources/`
and `Tests/` below are in that linked repository.

## What is already verified

- bob-mac-capture `5408dc51` implements the portable protocol, hierarchy ranking,
  catalog capability, report presentation, and pure card reducer. `89511f58` integrates
  the AppKit card, shared targets, preview worker, mutation lane, and move-back. The
  audit read these commits and their actual source and tests.
- GitHub's API confirms exact-SHA CI run **47849020065** for
  **89511f58851c337fa9376b307f94aea8713deeb8** succeeded, including macOS 26 SwiftPM
  Lint, Build, Test, Bundle, plist/signature, launch smoke, and install/reinstall. The
  child notes' earlier test-harness and footer failures are fixed in that tree; the
  later dispatch failures are superseded by this success.
- The schema-1 Swift report matches Rust `src/native/highlights_ref/reparent/report.rs`.
  It preserves partial-apply facts, uses direct offline argv, does not implement
  residence or PDF mutation in Swift, and keeps note-path identity. Real scratch
  fixtures cover live, archived, frontmatter-only, repair/no-op, refusal, and move-back;
  partial apply has a synthetic report. Unsupported Bob hides both entry points.
- Later Mac commit **5cdf1490** adds PDF-scoped Highlights-save scans and queued scope
  coalescing. Its origin must survive reparent deferral. Later bob-cli commits
  **e2753506**, **95e69689**, and **f159d8e1** add scoped scans and lazy parent lookup,
  including the integrated scoped-context constructor fix. They do not change the
  reparent JSON. The audit also checked **1ee82527**'s sibling Ref Card documentation
  change. Both branches matched origin/master after a fresh fetch during the audit;
  recheck later drift before closeout.
- Epic note #1 correctly reports generated glossary drift from bob-cli **e4db0e78**. The
  lander regenerated `docs/reference/glossary.md`; the only content change adds Change
  Parent to the Ref Panel card list. The read-only
  `uv run --project tools/docs bob-docs gen --check` then passed. This integration edit
  is to be committed by the lander's finalizer before this tale starts. Full
  verification remains below; no `just check-full` was run.
- Every note on the two child phases was reviewed: **zero PROPOSED FOLLOW-UP entries**.
  No unrelated task was warranted. Earlier CI dispatch delays are resolved by successful
  exact-tree CI, not outstanding feature work. All defects below are caused by this epic
  and stay here. This disposition is also recorded on the epic.
  `sase bead epic-symbols bob-cli-vg.7.1` and the same command for `bob-cli-vg.7` were
  empty, but must be rerun before closing.

## Governing decisions

Honor the original approvals without asking again: archive_transplant=yes,
stamp_freshness=yes, batch_form=yes, memory_glossary_fixes=yes,
memory_reparent_record=yes. This repair consumes Bob's semantics unchanged and requires
no new memory edits or CLI flags.

- `decisions:mac-capture-is-a-thin-client`: keep Bob as the sole semantic authority and
  writer; only orchestrate and present its reports.
- `decisions:capture-keystrokes-have-latency-budgets`: one active preview worker with
  the latest pending request, warm local filtering, held stale consequences without
  write authority, and the existing Mac latency budgets.
- `decisions:q-and-ctrl-bracket-mirror-esc`: one dismissal ladder, literal q only in
  text controls, Ctrl+[ consumed rather than inserted.
- `decisions:reference-renames-keep-identity` as amended by
  `decisions:reference-ids-follow-file-stems`: reparent never changes note identity;
  invalidate old move-back locators when a later rename/removal makes them obsolete.
- `decisions:open-pdf-writes-are-coordinated`: do not introduce PDF writes or use a scan
  as a substitute for reparent; preserve scoped-scan coordination.
- `decisions:bob-cli-releases-ride-a-daily-train`: no version or changelog edits.

## 1. Repair operation ownership and move-back lifetime

Use `RefsPanelModel.swift`, `RefsLibrary.swift`, `RefsPanel.swift`, and the existing
portable move-back scope. Add bounded failing regression cases before changing the
affected behavior. Keep this within the current architecture.

The audit found these concrete source defects:

1. `perform(.escape)` unconditionally clears `moveBackOffer`, even while its write is
   running. `finishMoveBack` then returns early because it requires the offer, losing
   completion/error. Several direct/menu entry points (notably `openTodayLinkCard` and
   `openRenameCard`) guard reparent apply but omit `isMoveBackRunning`.
   `RefsLibrary.linkToToday` has no mutation guard. Consume dismiss/input during writes
   consistently across keyboard, menu, and direct model paths, and serialize Link to
   Today with reparent/move-back at the appropriate shared boundary. Hiding/switching
   panels must retain the operation and publish its eventual outcome. Test blocked
   move-back plus Esc/Ctrl+[, action-menu invocation, duplicate Cmd-Z, and hidden
   completion/failure.
2. `updateRefsConfiguration()` returns early during a write without invalidating its UI
   generation or retaining a pending reset. `finishReparent` subsequently reads the
   _current_ vault/executable to scope the _old_ result and last-used route.
   `triggerMoveBack` never calls `offer.isValid(in:)` (that method currently has only a
   test caller). Freeze operation scope at launch. Let the old writer settle without
   cancellation, but do not publish its offer, route preferences, targets, inspector
   result, or stale capability into a replacement scope. Apply the deferred
   reset/reprobe after settling; verify scope again before move-back. Test vault and
   executable changes during apply and move-back, including a late old capability
   response. Recheck already creates a new fetcher in AppDelegate; preserve that
   behavior rather than treating cache reset as an independent bug.
3. Offers are not invalidated by successful rename, removal from a fresh snapshot, or a
   later write that partly applies and fails. Retire obsolete offers on these
   transitions. Exercise move -> rename -> Cmd-Z, move -> removed reference -> Cmd-Z,
   and move -> second partial move -> dismiss error -> Cmd-Z; no obsolete reverse
   command may run. Retain native editor undo and explicit retry for a still-valid
   failed move-back.
4. The reparent/move-back catch paths refresh only if a visible watcher event set
   `deferredWatcherRefresh`. A timeout can have written while the panel is hidden, when
   watcher handling sets `watcherRefreshDirty` instead. Reconcile potentially written
   state after an uncertain transport failure, even without a watcher event. Refresh
   reference and Today snapshots and invalidate the affected inspector on partial writes
   as well as success. Test hidden timeout and partial-apply detail freshness; never
   retry writes automatically.

Preserve selection/search/scope and Seen/open-history identity. Do not replace Bob's
returned undo command with a manufactured reverse move.

## 2. Finish preview, close-key, and scoped-scan integration

- In `ensureReparentPreviewWorker`, the canceled debounce catch clears
  `reparentPreviewTask` without checking ownership. Dismiss/reopen can install a new
  worker before the old catch runs, letting the old worker erase the new handle. Give
  the worker an ownership token and condition every completion/cleanup on that token.
  Add an injected-debounce race test that releases old cancellation after reopening and
  proves exactly one active worker and one latest pending preview, with stale results
  unable to authorize Return.
- Validate the selected canonical destination as well as the frozen note when accepting
  preview/apply reports. Currently `validateIdentity` merely requires a nonempty
  `to.route`, while the reducer associates that report with the captured request route.
  Test a same-note report for a different destination and reject it without write
  authority or a move-back offer. Preserve tolerant presentation decoding and legitimate
  refusal/partial-write reporting.
- The Change Parent key map always treats q as text and has no focus context; the
  controller returns the unhandled event before the normal close ladder. Route q outside
  a text control to the same dismissal action as Esc, keep literal q in its filter, and
  preserve IME ownership while consuming Ctrl+[ safely. Test controller-level
  focused/non-text behavior, Caps Lock, and Ctrl+Tab; do not broaden this into a rewrite
  of unrelated cards.
- Protect the **5cdf1490** scan integration with bounded library tests: start an
  apply/move-back, queue two distinct `.highlightsSave(pdfs:)` requests, and verify one
  merged follow-up after the write settles. Also exercise a scan's post-scan refresh
  window: `runScanPass` clears `scanInFlight` before awaiting refresh, while reparent
  guards only that flag and the queued follow-up directly calls `startScanPass`. Prevent
  a queued scan from starting over a newly admitted reparent. Keep the original PDF set
  and held-editor retry behavior. Ensure watcher/pull refreshes coalesce without
  exposing stale completion state.

## 3. Complete docs and evidence

Read `docs.md` through `/sase_memory_read` before documentation edits. Confirm the
lander's generated glossary fix is present. Add Change Parent/Cmd-Shift-M and
move-back/native-undo behavior to the repeated Refs keyboard table in
`bob-mac-capture/docs/keyboard.md`; keep `docs/refs.md` and `docs/protocol.md` accurate
after the lifecycle repairs and under their word caps.

The existing note records Mac local-filter p95 2.1 ms at 1,000 targets and 4.6 ms at
4,000. It does not record the approved before/after Mac File-under comparison, warm-open
timing, or preview-settle timing. Recover usable existing evidence via the audited SASE
transcript/artifact skills if available, otherwise measure those bounded synthetic cases
in an isolated Mac scratch copy. Record commands, build, sample sizes, before/after p95,
warm first-open, preview settle, and process counts on the epic. Use the pre-core parent
of 5408dc51 as the existing File-under baseline. Local filter p95 must be <=16 ms; warm
first-open goal <=16 ms and ceiling 100 ms; retain the original <=150 ms settled-preview
target and no >20% regression in an existing lane. Keep explicit mutation timing
separate. Linux timing is diagnostic.

Run `just portable-check` on a Swift host (athena if necessary, after reading tailnet
memory). For AppKit changes make the required best-effort isolated Mac scratch copy,
excluding .git/.build, run `Scripts/bundle.sh` and `just typecheck-tests`, and remove
the copy. Never use the live vault, Bryan's Mac checkout, or install the app there. Run
`Scripts/macos-ci-check` through `/sase_monitor` **before landing**; wait for the
staging command to exit, then finish through `/sase_final` as the monitor skill
requires. Passing snapshot CI must cover the final Swift tree including the new
regressions. Do not mistake skipped Build/Test for coverage.

Run bob-cli `just docs-gen`, `just docs-check`, the linked repository's
`just docs-check`, and **`just check`** for file-change verification. Do not run
`just check-full`. A check-full failure with a passing check would be test
infrastructure, not remaining epic work. Use `/sase_monitor` for long commands. Recheck
drift after any monitor continuation and retain the above acceptance cases: old Bob
hidden, scratch move, same-parent repair/no-op, returned offline move-back,
refusal/partial apply, refresh/reselect, and unchanged note/PDF identity.

## 4. Finish this tale and close the original epic and phase

This closeout is part of the coder's assignment. Do not wait for another land agent and
do not order closeout after this work's own commit SHA, push, or CI run. Use the passing
pre-landing snapshot gate above for the final tree, then close in the same turn as the
final code. If a push occurs during work, observe its exact-SHA macOS run as required,
but never create a dependency on a future finalizer commit to perform these closes.

1. Reread `bob-cli-vg.7.1` and its descendants, all new notes, and linked-plan
   readiness. Recheck post-audit drift against both repositories' current master. Record
   fixes, integration evidence, test outcomes, performance evidence, and the follow-up
   disposition (zero original proposals; all audit defects resolved). Triage any
   genuinely new unrelated proposal with `/sase_new_task`, identifying the proposing
   bead, and record its disposition. Epic-caused failures remain here.
2. If this tale is an open descendant, close **this assigned tale bead** normally after
   its implementation and checks pass, before attempting the ancestor close. Use the
   tale ID supplied by the host; closing never cascades. Its finalizer still commits the
   finished code. Do not force any successful close.
3. Run `sase bead epic-symbols bob-cli-vg.7.1`. For every entry resolve the symbol (wire
   it up, privatize it, add a permitted non-test pragma, or delete it), or re-key only
   to a still-open later bead that actually needs the exemption. Then run
   `sase bead close bob-cli-vg.7.1 --note "<verified behavior, lifecycle fixes, integration, check and macOS evidence, and follow-up dispositions>"`.
   If rejected for open descendants or symbols, resolve the named issue and retry
   normally. Never use `--force` merely to succeed or advance this nested landing.
4. Run `just symvision` where available after close (the audited bob-cli and Mac
   justfiles currently have no such recipe). Open the plans sidecar with `/sase_repo`
   before editing, use the PLAN path from `sase bead read`, and set `status: done` in
   **plan:202612/refs_change_parent.md**.
5. Re-read `bob-cli-vg.7.1` for its parent link. Verify that parent **bob-cli-vg.7 is
   still a phase**, reread its scope/notes, and confirm the completed child plan
   satisfies `mac-change-parent`. Retire/re-key all entries from
   `sase bead epic-symbols bob-cli-vg.7`, then close only that phase normally:
   `sase bead close bob-cli-vg.7 --note "<child completion and integrated behavior, including final macOS Build/Test evidence>"`.
   Do not close bob-cli-vg or mark its plan done; its waiting land agent owns that. If
   the parent is incomplete or ambiguous, record the concrete blocker on it and report
   it instead.
6. Finish through `/sase_final`, declaring every changed repository, including the plans
   sidecar. Report the actual close statuses and checks; do not claim a new commit or
   push exists before the host finalizer creates it.
