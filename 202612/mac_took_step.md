---
tier: epic
title: Ask how long a planned task took in Bob Mac Capture
goal: 'Preview Bob''s offer, let the user choose a duration or skip, and carry that
  choice through successor and route decisions into one guarded capture. An old Bob
  keeps its current behavior and canceling leaves the task open.

  '
phases:
- id: protocol
  title: Decode Took offers and protect the capture arguments
  size: medium
  depends_on: []
  description: 'protocol: record the Mac preview baseline, generate real fixtures,
    decode per-item offers and receipts and guard -T and ordered windows in CaptureCore.
    Run the shared Swift and exact-SHA gates.'
- id: card
  title: Build the Took card and its keyboard interaction
  size: medium
  depends_on:
  - protocol
  description: 'card: implement the standalone selection state, key mapping, raw editor,
    accessible card and reusable ribbon with fixture and interaction tests. Run the
    shared Swift and exact-SHA gates.'
- id: submission
  title: Preserve Took through every capture choice
  size: medium
  depends_on:
  - protocol
  description: 'submission: bind a Took answer to a fresh preview, validate raw edits
    with Bob and thread the guarded answer through downstream choices and refusals.
    Test the model before activation and run the shared Swift and exact-SHA gates.'
- id: panel
  title: Connect the preview and live panel and verify the full close
  size: medium
  depends_on:
  - card
  - submission
  description: 'panel: activate the preview and modal step together, test through
    the hosted panel, update protocol and key docs, compare Mac signposts with baseline
    and verify the integrated Swift tree through exact-SHA CI.'
proposed_by: bbugyi200.apollo.bob-cli-109.6
proposed_with: codex/gpt-6.3-astra
parent_bead: bob-cli-109.6
create_time: 2026-12-17 10:05:39
status: done
bead_id: bob-cli-109.6.1
---

- **PROMPT:** [prompts/202612/mac_took_step.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/mac_took_step.md)
- **PARENT:** [202612/took_card.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/took_card.md)
- **BEAD:** [bob-cli-109.6.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-109/bob-cli-109.6.1.md)

# Ask how long a planned task took in Bob Mac Capture

This implements `took-mac` from `plan:202612/took_card.md` §§5, 6.2 and 7.6 for
`bob-cli-109.6`. With an eligible `!dev:task`, the ledger preview says “Asks how long it
took · READ planned” and outlines Bob's suggested window. Return opens Took. A clean `1`
accepts the five-minute choice. If successors or inbox routes need answers, the close
waits for them. Only Bob writes the draft.

The CLI tree contains the answer implementation from `a0d333ee` with subsequent fixes
and the offer from `6b290975`. The linked Mac tree at `67e35cf0` has neither field.
Check the current trees before starting. Work in `bob-mac-capture` through `/sase_repo`
and read its `AGENTS.md` each phase. Paths below are relative to that checkout unless
qualified. Keep Rust, plugins, release files and memory unchanged. The outer epic's
landing agent owns its two authorized decision records.

## Contract and ownership

- The parent choices are final. Enter defaults to recording 5m, clean digits commit
  immediately, zero consumes the link without recording, and a running session means no
  card. Treat a choice as consent to continue the submit sequence. A later cancellation
  still prevents any write.
- Follow `decisions:mac-capture-is-a-thin-client`,
  `decisions:capture-keystrokes-have-latency-budgets` and
  `decisions:start-now-shows-the-gap-it-brackets`. Swift selects Bob's data. It never
  reads the vault, parses answer grammar, builds a substitute draft, calculates
  eligibility, rounds times or finds available intervals.
- Bob owns identity, placement, note retention, timestamps and clock policy under
  `decisions:today-is-read-from-the-ledger`,
  `decisions:consumption-keeps-notes-and-recorded-time`,
  `decisions:task-lines-carry-birth-and-close-minutes`,
  `decisions:gap-fill-tokens-pin-the-clock` and
  `decisions:off-clock-note-defaults-filter-by-task-type`. Use reported hues per
  `decisions:theme-hue-is-config-pin-exempt-area-hash`. Preserve explicit successor
  selection, jump precedence and escape behavior per
  `decisions:unblocked-tasks-are-offered`, `decisions:successor-jump-parks-the-walk` and
  `decisions:q-and-ctrl-bracket-mirror-esc`.
- Share a small CaptureCore value for a validated offer and its item index, plus the
  intent to accept an option, skip, validate raw text or cancel. The card owns selection
  and emits intents. The model owns preview freshness, subprocesses and continuation.
  The panel phase connects them. This lets card and submission proceed independently
  without exposing a partial close.

## 1. Decode Took offers and protect the capture arguments

1. Collect the **before** measurement described below against the unchanged Mac app.
   Record both revisions and the procedure for the panel phase.
2. Read bob-cli's `docs/reference/json-capture.md` under Took receipts and
   `past_record`, `docs/capture.md` under `-T`, and the examples in
   `tests/cli/capture/{took,took_offer}.rs`. Build the current bob locally and set
   `BOB_BIN` explicitly. Follow `Scripts/generate-pomodoro-past-fixtures.sh` for a
   reproducible Took generator with isolated synthetic vaults, fixed clock, config and
   normalized paths. Add it to the script checks. Include clean, off-clock, annotated
   gap, trim, refusal, running session, mixed batch, recorded and zero responses. Verify
   regeneration is stable.
3. Extend `CaptureCommandSuccess` in `Sources/CaptureCore/CaptureModels.swift` with
   optional `past_record` and `took` via `decodeIfPresent`, preserving initializer
   defaults and Codable round trips. Put nested types in a focused file. Reuse
   `CapturePomodoroThemeRef` and `CaptureGapNoteBead` as appropriate. Keep optional
   fields optional, including source name, hue, neighbours, error code and the row on a
   skipped receipt.
4. Use `normalizedCaptures` once. The top-level fields mirror item one in a batch.
   Require exactly one whole-item task completion, even if a second close would be
   ineligible. Use Bob's `task_complete.action == "completed"` and
   `past_record.supported == true` plus `eligible == true` for that item. Ignore nested
   relation closes and the already-done ledger-only path. Allow unrelated items. Share
   this selection between presentation and submission. Absent, unsupported or ineligible
   offers leave the normal path intact. An advertised but unusable eligible payload must
   never authorize an unguarded close. Fail safely with a refresh message.
5. In `BobProcessClient.capture`, require current same-executable proof before emitting
   a selected `-T`, including explicit dry runs. Model this on
   `requirementChoiceCapabilityProof`, check identity across the preview and again at
   dispatch, and reject stale proof before spawning. Older binaries can file unknown
   flags as text. Leave `captureLivePreview` arguments unchanged. Pass the opaque answer
   as one argument before `--` and keep the entire draft as one argument after it. Never
   retry without Took.
6. Provide an ordered guard builder. In the original normalized item order combine every
   `pomodoro_past` window with the selected Took window at the close index into one
   comma-separated `--expect-past-windows`. Bob consumes this list in order in bob-cli's
   `src/native/capture/plan.rs`. For example, accepting a clean default at 14:53 could
   produce
   `bob capture --format json -T 1 --expect-past-windows 1450-1455 -- '!dev:task'`. Zero
   sends `-T 0`, adds no window and preserves any existing guards. Reject incomplete
   guarded submissions. Preserve the existing grammar and freshness checks for plain
   `x=`.
7. Extend portable decoding and process tests following `BobProcessClientTests` and
   `CapturePullInClientTests`. Assert exact argv for both mixed orders, zero, raw
   validation, no support, a replaced binary and unrelated drafts. Verify stale answers
   cause zero process launches and legacy argv is stable.

## 2. Build the Took card and its keyboard interaction

Build a standalone, testable state machine and a SwiftUI view with callbacks in new
files. Expose an event mapper for the panel's existing key router. Keep the live model,
router dispatch and preview activation for later integration.

| Input                         | Effect                                                                                                                                                     |
| ----------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Return                        | Accept the highlighted option, initially Bob's default slot and digit. Apply the same safety checks as digit selection.                                    |
| `1`–`9`                       | Highlight by `n`. Immediately accept an unannotated `ok` using its exact answer and window.                                                                |
| `~`, Tab, Shift-Tab, Up, Down | Cycle slots in Bob's order, with Shift-Tab and Up going back.                                                                                              |
| `h`, `l`, Left, Right         | Move the duration highlight without accepting.                                                                                                             |
| `0`                           | Accept the explicit no-session answer, including when no interval fits.                                                                                    |
| `=`                           | Edit the raw answer token inline. Return requests validation and continuation.                                                                             |
| Esc, `q`, Ctrl+[              | Use one back action for the active layer. Leave raw editing first, then leave Took for the draft. `q` types in the text field and Ctrl+[ always backs out. |

A trim or an annotated gap needs a second deliberate press for the same slot and digit.
Show Bob's message, trim cost and note as applicable before acceptance. Require the same
digit again after a digit warning. Guard repeated Return on a dirty highlight as well.
Ignore auto-repeat for confirmation and clear the warning on selection, edit or offer
changes. A refusal has no answer or window. Show the reason, disable recording that
option and leave navigation, zero and cancel usable. Unknown verdicts cannot submit.

Use the Gap Note and `CaptureAgendaDayRibbonView` styling for a reusable ribbon in the
preview and fixed-height card. Show task title, type, clock, “How long did it take?”,
hollow digit keycaps, slot labels, tabular times, actual option minutes and Bob's live
`manual` teaching string. The token for editing is `answer`. Draw muted neighbours and a
moving outlined ghost at the supplied interval, solid for Worked and dashed for
off-clock, with a roughly 120 ms transition respecting Reduce Motion. The ribbon only
supplies neighbours for the default window. Use the selected gap and window data for
other slots without inventing neighbours. Provide radio-group semantics, one combined
selection announcement and a non-colour indication of clock and warning state.

Test navigation, dirty rearming, refused defaults, short actual durations, raw input,
escape aliases, repeated keys, reduced motion and accessibility with the real fixtures.
Exercise narrow widths and long titles and notes.

## 3. Preserve Took through every capture choice

Work in `CapturePanelModel.swift` and its submit context types. Keep this phase
independent of SwiftUI. Exercise the same model entry points the live panel will use,
leaving the user-facing switch to the panel phase.

1. Extend `makePullInPreviewSnapshot` and both live and explicit preview paths to retain
   the selected offer and ordered guard data from the same response. Bind them to the
   exact draft, process identity, vault directory identity, analysis generation, request
   and seed. Include refreshed Move previews. Validate at choice, async completion,
   subsequent confirmation and dispatch. Editing, client or vault replacement, a
   superseding preview, generation changes, hide/reset and cancellation invalidate
   pending work. A held preview can stay visible during refresh but cannot authorize a
   write.
2. Implement begin, accept and back operations with a single bound context. Carry the
   accepted value into `continueSubmit` past the Took check and through
   `openPullInChoice`, `commitPullInChoice`, `CaptureInboxRouteSubmitContext`,
   `submitInboxRouteAnswers` and `dispatchCapture`. Preserve Move answers, open/copy
   intent, seed, clipboard digest, template, requirements, verdicts and jump. Audit
   refusal paths including mail confirmation, successor refresh and inbox routing.
   Resume with a still-valid full context or return to review. Never silently lose the
   answer, use a stale window or fall through to a plain write.
3. Normal choices use the offer directly. For a raw edit, use the explicit
   `capture(dryRun: true, …)` path on Return with the original draft and choice inputs,
   positive proof and opaque `-T` answer. Keep clipboard authorization intact. This dry
   run obtains the window. Only the final write sends the full guard, using Bob's
   matching `took.row.window` or skipped receipt. Reject drift in previously previewed
   `x=` windows. Display teaching errors inline with editable text retained. Ignore late
   results after cancellation or replacement. Do no per-character validation subprocess
   work.
4. A clean path makes exactly one mutating capture. Keep write-free refusals separate
   from success and uncertain transport errors. `pomodoro_past_windows_changed`,
   `took_not_applicable` and invalid close counts keep the draft, explain the error and
   refresh for explicit review. Never automatically repeat a write. Keep the existing
   successful `presentGapNoteOffer(success.gapNote?.offer)` and landing behavior.
5. Use the fake Bob harness and patterns in `CaptureRequirementPipelineTests`,
   `CapturePanelModelTests` and `CapturePreviewHoldHostedTests`. Assert request order,
   final arguments, zero writes on invalidation at each step, one successful write
   across choices, stale refusals and raw validation failures. Bound all waits and
   callbacks.

## 4. Connect the preview and live panel and verify the full close

- Update `CaptureTaskCompletePresentation` and `CapturePanelView.completePreviewItem`
  using the batch-level selection. Replace the conflicting retirement line for that item
  with the planned-type copy and default ghost. Keep status and accessibility text
  consistent. Retain other task details and use the actual receipt after success. No
  promise of Took for multiple closes.
- Activate the model step in the common submit path after any Move choice and before
  Pull-In, requirement decisions and inbox routing. Respect the existing wait for
  current analysis and live preview on fast Return. Connect the card to
  `CapturePanelView`, `CapturePanelController` and `CaptureKeyCommandRouter` following
  Move's modal routing, input lock, focus, sizing and cleanup. Consume card keys before
  editor commands. Prevent a second Return or a stale async callback from bypassing the
  choice. Back from a downstream layer restores the preceding choice when current.
  Cancel from Took restores the unchanged draft and editor focus.
- Drive the hosted panel with fake Bob through Return, default 5m, clean and dirty
  digits, `0`, raw success and error, cancellation and keyboard focus. Verify no write
  before required answers, explicit successor selection, routing and a single guarded
  close. Include an old executable, running session, bulk close, held preview, changed
  vault and stale-window refresh. Test a success with and without a Gap Note offer.
  Recheck a real isolated close against the locally built CLI.
- At CLI `6b290975`, `src/native/capture/gap_note.rs::gestures_from_items` only checks
  start, close and past fields. A standalone Took item has only `took` among those
  session results. Report the actual integration result separately from the hosted test
  with an injected offer. The outer epic should handle missing CLI offers. Never
  manufacture an offer in Swift.
- Read `docs.md` through `/sase_memory_read`. Update the Mac `docs/protocol.md`
  compatibility matrix and relevant panel key reference. Cover capability, eligibility,
  keys, guard order, stale recovery and older Bob behavior. Run `just docs-test` and
  `just docs-check` with `BOB_CLI_DIR` pointing at the current bob-cli checkout.

## Measurement and completion for every phase

The affected lane is live `capture --dry-run` through settled preview. Keep the
latest-wins schedule, one process per lane per keystroke, existing hold behavior and
bounded decoding of at most six slots by nine options. The CLI phase's athena debug
numbers in bob-cli `docs/develop/capture-performance.md` do not establish Mac
acceptance.

Use `Scripts/capture-perf-report` per `docs/diagnostics.md` on separate Mac signpost
samples before protocol changes and after panel integration. Compare the same eligible
close, vault fixture, release Bob and sequence of edits, with an ordinary draft as
control. Record revisions, sample counts, p50 and p95 for `preview-settled` and relative
change. A Mac p95 above 150 ms or regression over 20% blocks landing under the latency
decision. If no Mac session is available, record the missing measurement as a
`PROPOSED FOLLOW-UP:` on the assigned phase for relay to `bob-cli-109.6` at landing, as
the parent directs. Keep CI mandatory.

Each phase must compile and test its changes. Follow linked `AGENTS.md`, format only
touched lines, run `git diff --check` and use `just portable-check` on non-Xcode hosts
(athena scratch copy if Swift is unavailable). Read `tailnet.md` before remote work. For
Mac-only targets, try a disposable Mac copy excluding `.git` and `.build`, run
`Scripts/bundle.sh` and `just typecheck-tests`, then remove the copy. Never install or
use the owner's checkout. Report unavailable local checks.

Before landing Swift, run the **linked repository's** `Scripts/macos-ci-check` through
`/sase_monitor`. After every push watch that exact SHA's macOS workflow to green through
`/sase_monitor`. Record the SHA and run URL, inspect failures through Build, Test,
Bundle and install gates, fix and recheck. Never close with an unverified macOS Build.
Phase workers check their own epic symbols and close only their assigned child after
verification. Record discovered work as proposed follow-ups on that child. For an
unrelated check failure, include identical clean-base evidence and any tracking ID.

The child epic's land agent verifies the integrated tree, performance evidence or the
documented session exception, CI, protocol docs and outstanding notes. Before closing
the assigned enclosing phase `bob-cli-109.6`, run
`sase bead epic-symbols bob-cli-109.6`, resolve or re-key any remaining entries to an
open owner and use `sase bead close bob-cli-109.6 --note "<verification>"` with the Mac
revision, test results, CI run and measurement outcome. Leave `bob-cli-109` and all
ancestor plans to their own landing agents.
