---
tier: tale
title: Make bob-mac-capture master compile so ha.w0 can close bob-cli-sz
goal:
  bob-mac-capture master builds on macOS CI again, so the stalled ha.w0 session can
  rebase, pass its check, and close.
size: medium
decisions:
  agents_ci_rule:
    ask:
      Should bob-mac-capture's AGENTS.md say that an offline Mac never waives the macOS
      CI gate?
    default: true
    why: The current offline-Mac sentence is how t1.11.1.2 justified closing without CI
    answer: true
proposed_by: bbugyi200.apollo.hc
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-02 17:02:54
status: wip
---

# Unblock `ha.w0`: make bob-mac-capture master compile again

## Why

The `ha.w0` session is finishing epic `bob-cli-sz` (backslash Go To). Its finish plan is
`plan:202612/finish_backslash_goto_epic.md`. The session is alive but stalled. It has
looped for about 2.5 hours through six continuations and five CI monitors without
closing anything. The queued follow-up `ha.w0.w0` cannot start until it finishes.

Its last real result was close-eligible. Snapshot run `46969148031` (base `666ebee8`)
had Lint and Build green, and Test failed only the known t1.10 leftovers. Before the
session could close, origin moved. Since then, bob-mac-capture master has not compiled:

- `3cdae5a7` (bob-cli-t1.11.1.2, "isolate preview presentation state") added a stored
  property `let preview: CapturePreviewPresentationState` to `CapturePanelModel`. The
  long-standing action `func preview()` (the dry-run Preview button) still exists. Swift
  reports `invalid redeclaration of 'preview()'` in `CapturePanelModel.swift`. It also
  reports `cannot call value of non-function type 'CapturePreviewPresentationState'` at
  the `model.preview()` call in `CapturePanelView.swift`.
- Master runs `46970777486` (`3cdae5a7`) and `46975401850` (`2ddcd36d`, t1.11.1.3) both
  fail **Build**, so Test is skipped. `bob-cli-t1` note #6 records the break.
- t1.11.1.2 closed with "macOS-specific app and test targets remain unverified because
  the Mac host timed out". It skipped the AGENTS.md rule to run `Scripts/macos-ci-check`
  before landing and to watch the exact-SHA run after pushing. t1.11.1.3 then landed on
  top of it, also without CI.
- Nobody owns the fix. `ha.w0`'s instructions say not to fix t1's clash and to wait for
  origin to move. `bob-cli-t1.11.1.4` is running on athena on top of the broken base and
  has not noticed the break.

This tale fixes the Build on master. Once origin moves to a SHA that compiles, `ha.w0`
rebases, runs its snapshot check, and closes `bob-cli-sz`. That lets `ha.w0.w0` start.

No decision record governs this fix. It is a compile-only rename and changes no capture
behavior, so `decisions:mac-capture-is-a-thin-client` (which governs the unblocked epic)
still holds. Per `decisions:decision-rules-are-read-at-planning-time`, this is the full
governing set.

## Scope

All code changes are in linked repo `bob-mac-capture`. Open it with `/sase_repo` and
read its `AGENTS.md` first. Nothing changes in bob-cli except bead notes.

### 1. Confirm the break still stands

Fetch bob-mac-capture and look at the newest master macOS run
(`gh run list --repo bobs-org/bob-mac-capture --branch master`). Some other agent may
have pushed a SHA whose Build succeeds. If so, skip steps 2 and 3, do step 4's bead
notes citing that SHA and run, and finish.

### 2. Rename the preview presentation owner

The stored property is new in `3cdae5a7`. `func preview()` has been public for a long
time and has about 80 test callers. Rename the **property**, not the function:

- `CapturePanelModel.preview` (type `CapturePreviewPresentationState`) becomes
  `previewPresentation`. `previewState` is already taken by the forwarding
  `CapturePreviewState` accessor, so do not use that name.
- Update every reference to that owner: the forwarding accessors and `stateDidChange`
  wiring in `CapturePanelModel.swift`, and the views that observe it, including
  `CapturePanelView.swift`, `RecordCardView.swift`, and any other file `3cdae5a7`
  touched. Also update `Tests/BobMacCaptureTests/CapturePanelPublishTests.swift`. If
  `docs/develop/architecture.md` names the property, update it there too.
- Leave every unrelated `preview` alone. These are not the owner: local `let preview`
  bindings, `case .renamed(let preview)`, `CaptureRelationRenameResponse? preview`,
  `CapturePullInPreviewSnapshot.preview`, and anything in `Refs/`. Use `3cdae5a7`'s diff
  (`git show 3cdae5a7`) as the list of owner references, plus anything `2ddcd36d` added.
- Keep `func preview()` and all of its callers unchanged. Behavior must not change.

`2ddcd36d` (completion_state isolate) has never compiled on macOS either. More errors
may show up once this one is gone. Fix any further **Build** errors with the smallest
compile-only change that keeps the intended behavior. Do not fix Test failures in this
tale.

### 3. Verify, land, and watch

Follow bob-mac-capture's `AGENTS.md`:

- Run `just portable-check`. If local `swift` is missing, run it on athena. Run
  `just docs-check` if any doc changed. Try a scratch Mac typecheck (best effort; the
  Mac is often offline).
- Run `BOB_MACOS_CI_DISCOVERY_SECONDS=900 python3 Scripts/macos-ci-check` from the Mac
  repo through `/sase_monitor`. If another run is occupying the `macos-26` runner, wait
  for it with a zero-weight `gh run watch` monitor first. A cancelled job with empty
  steps is not a result; retry it.
- **Pass bar:** Lint and Build succeed. Test may fail only the known t1.10 leftovers:
  - `CapturePanelModelTests`:
    `testClosePendingListPreviewsTrimmedDraftWithCloseDisabled`,
    `testInvalidBareXSelectionBlocksSubmissionAndClearsStaleCard`,
    `testLogPendingPreviewsTrimmedDraftWithCloseDisabled`,
    `testPastSegmentSubmitGuardsPreviewWindowsAndRefreshesOnRefusal`,
    `testStartPendingListPreviewsTrimmedDraftWithStartDisabled`
  - `CapturePreviewHoldHostedTests.testUpdatingCueAppearsOnlyAfterGrace`
  - `CaptureRelationPanelTests.testRelationCardRenamePreviewKeepsLatest`

  Any other failing test is either from this rename or was hidden behind the Build
  break. Find out which before landing. Fix it if it comes from this rename. If it is
  t1.11.1.2/.3 behavior, record it on `bob-cli-t1.11.1` and land anyway: a master that
  compiles is the goal.

- **Do not repeat `ha.w0`'s loop.** If origin moves after a passing snapshot, rebase.
  Only if the rebase conflicts, or Build could plausibly break, rerun the snapshot.
  Otherwise land, and let the exact-SHA run be the gate. Fix forward right away if that
  run fails Build.
- Commit in bob-mac-capture as
  `fix(capture): rename the preview presentation owner so CapturePanelModel compiles`.
  After the host pushes, watch the exact-SHA master run with `/sase_monitor` until it
  finishes. Record its Test list.

### 4. Tell the blocked agents

Add bead notes through `/sase_beads`:

- `bob-cli-t1.11.1`: the fix SHA and the exact-SHA run, its Test list, and any newly
  surfaced t1.11.1.2/.3 failures. This is the epic whose land agent verifies these
  phases.
- `bob-cli-t1.11.1.4`: rebase onto the fix SHA. Do not reintroduce a `preview` stored
  property. Run `Scripts/macos-ci-check` before landing, even if the Mac host is
  offline.
- `bob-cli-sz.2`: the fix SHA, its exact-SHA run, and its Test list, as the new base for
  `ha.w0`'s comparison. Do not close or edit `bob-cli-sz*` beads otherwise.

Do not kill, relaunch, or message `ha.w0`. At the end, run `sase agent list -a` and
report whether `ha.w0` picked up the new origin. If no `ha.w0` member is running or
waiting on a monitor, say so in the final report. The user can then decide whether to
relaunch it.

### 5. Close the CI-gate gap

> [!decision] agents_ci_rule In bob-mac-capture `AGENTS.md`, keep the existing "If the
> mac is offline, say in the final report that the macOS targets are unverified."
> sentence. Add right after it that an offline Mac only skips the scratch typecheck. It
> never waives `Scripts/macos-ci-check` before landing or the exact-SHA watch after
> pushing. Also add that a phase must not close while its macOS Build is unverified.
> Keep it to two short sentences in the file's existing voice. Include it in the same
> commit, or a separate `docs(agents):` commit. Run `just docs-check` only if AGENTS.md
> is mounted into the docs site.

> [!decision] agents_ci_rule = no Skip this step; AGENTS.md stays as it is.

## Out of scope

- The seven t1.10 Test leftovers on master. They are recorded on `bob-cli-t1` notes
  #4/#5 and belong to t1. Do not fix them here or file duplicates.
- Any `bob-cli-sz` work, including the Go To trees `ha.w0` carries uncommitted in its
  own workspace.
- SASE memory edits. Never edit `Cargo.toml` versions or `CHANGELOG.md`.

## Done when

- A bob-mac-capture master SHA containing the rename has an exact-SHA macOS run with
  Lint and Build succeeding. Its Test failures are only known t1 leftovers, or are
  recorded on `bob-cli-t1.11.1`.
- Bead notes on `bob-cli-t1.11.1`, `bob-cli-t1.11.1.4`, and `bob-cli-sz.2` cite that SHA
  and run.
- The final report states `ha.w0`'s status after the push.
