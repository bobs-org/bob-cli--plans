---
tier: tale
title: Finish Mac Took batch selection, preview and launch checks
goal:
  Offer Took only for a single whole-item close, keep the mixed preview accurate, and
  prevent stale executable launches before closing bob-cli-109.6.1 and bob-cli-109.6.
size: medium
proposed_by: bbugyi200.apollo.bob-cli-109.6.1.land
proposed_with: codex/gpt-6.3-astra
bead: bob-cli-109.6.1
status: done
---

- **PARENT:**
  [202612/mac_took_step.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/mac_took_step.md)
- **BEAD:**
  [bob-cli-109.6.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-109/bob-cli-109.6.1.md)
- **AGENTS:**
  - [bbugyi200.apollo.bob-cli-109.6.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-109.6.1.land.md)
- **COMMITS:**
  - [96957a8](https://github.com/bobs-org/bob-mac-capture/commit/96957a81cf0255dd4213edde08a04e78d990b674)
    — fix(took): guard multi-close batches, mixed previews, and pre-launch identity

# Finish the Mac Took batch and executable checks

Complete the interrupted landing of `bob-cli-109.6.1` and its parent phase
`bob-cli-109.6`. The four phases in `plan:202612/mac_took_step.md` are closed. Read the
epic's landing notes. Use `/sase_repo` to open `bob-mac-capture`, read its AGENTS.md and
check changes since `b97b543c`. Paths below refer to that checkout unless qualified. The
lander refreshed the recorded receipt fixture for bob-cli `cf0d0b16`. Verify the prior
Mac push runs, including the lander's fixture commit, and use `/sase_monitor` for any
outstanding exact-SHA watch.

Keep the choices in `plan:202612/took_card.md` and on `bob-cli-109.6`. Enter defaults to
five minutes, a clean digit accepts immediately, zero consumes the link without
recording and a running session skips the question. Keep the second confirmation for
trims and annotated gaps. Only Bob chooses eligibility, placement, minutes, clock and
colours. Preserve the original draft, Move answers, clipboard guard, explicit successor
choices, jump precedence, one-layer cancel and ordered windows. The CLI Gap Note
omission was reported to `bob-cli-109` and remains with that epic. Leave Rust, plugins,
release files and decision records alone.

Follow `decisions:mac-capture-is-a-thin-client`,
`decisions:capture-keystrokes-have-latency-budgets`,
`decisions:capture-clip-is-line-owned` and
`decisions:start-now-shows-the-gap-it-brackets`. Leave Bob's policy intact under
`decisions:today-is-read-from-the-ledger`,
`decisions:consumption-keeps-notes-and-recorded-time`,
`decisions:task-lines-carry-birth-and-close-minutes`,
`decisions:gap-fill-tokens-pin-the-clock`,
`decisions:off-clock-note-defaults-filter-by-task-type` and
`decisions:theme-hue-is-config-pin-exempt-area-hash`. Preserve
`decisions:unblocked-tasks-are-offered`, `decisions:successor-jump-parks-the-walk` and
`decisions:q-and-ctrl-bracket-mirror-esc`.

## 1. Decide once for the entire batch

In a disposable vault from `Scripts/generate-took-fixtures.sh`, use the `SIMPLE_DAY`
setup, add a completed task with block ID `done` to dev.md and preview two
blank-line-separated items, `!dev:task` and `!dev:done`. Repeat in reverse order and
with `!dev:task` twice. A plain dry run returns one eligible `completed` item plus an
`already_done` item. Adding `-T 1` returns `took_ambiguous`. The current card cannot
complete these drafts, even with zero. Bob-cli's
`src/native/capture/plan.rs::refuse_took_item_count` counts every whole-item completion
before considering task status.

Fix `CaptureTookOffer.availability(in:)` in
`Sources/CaptureCore/CaptureTookModels.swift`. Scan `normalizedCaptures` once, count
every top-level `task_complete` item regardless of action, and require exactly one
before testing its `completed` action and supported eligible offer. Use that item's
offer and original index. The legacy top level mirrors item one and must never supply
another item's offer. Ignore nested relation completions. Keep `.unusable` for a broken
advertised eligible offer and the ordinary path for legacy, ineligible and multi-close
drafts. Share this selection across preview, submit and refreshed Move responses.

Extend `CaptureTookTests` and the hosted bulk test in `CaptureTookHostedPanelTests` with
both orders and duplicate identities. Assert no Took promise, no card, no `-T`, and a
single ordinary aggregate capture once other choices are answered. Keep the sole
already-done, two-open, old-client, nested, running and unrelated-item controls. Test
that a stray top-level offer cannot authorize another item. Use bounded waits.

## 2. Keep mixed previews consistent

`Tests/Fixtures/took-offer-mixed-batch.json` previews Buy milk and a READ close.
`Sources/BobMacCapture/CapturePanelView.swift` suppresses fallback Pomodoro blocks only
for a single item. In this batch the lower diff still shows the READ link moving into
FIX while the completion promises Took. Use the shared binding to keep that provisional
retirement out of the pending preview and its accessibility output. Preserve unrelated
item previews and independent session changes. Where Bob supplies only a cumulative diff
that cannot safely be separated, defer the ambiguous block display until the answer and
label the pending ledger effect clearly. Do not reconstruct a ledger by parsing
Markdown. Preserve actual receipt and block rendering after success and unchanged
rendering when there is no offer.

Cover the mixed fixture at index 1, a close first and a plain multi-close. Use the
generator's `RICH_DAY` with `x=fix1~1230` and `!dev:task` separated by a blank line. In
both orders the preview includes an independent recorded FIX block and a provisional
MEET change. The lander confirmed that `-T 1` needs `1230-1235,1450-1455` in this order
and the reverse when the close is first. `-T 0` keeps only `1230-1235`. Stale windows
refuse without changing either note. Check visible and spoken summaries and one guarded
write. Keep selection linear in the batch size with no extra process on the live preview
lane, no changes to latest-wins scheduling and no authorizations from held previews.

## 3. Recheck the executable when the process can start

`Sources/CaptureCore/BobProcessClient.swift` checks Took proof at `capture` entry.
`decodeCaptureResult` samples a new identity and `run` awaits a lane turn. Replacing Bob
during that wait can send `-T` to an older executable that files unknown flags as text.
Carry the proven identity through the private launch path for every Took answer,
including zero and explicit dry runs. After the lane wait and cancellation check,
compare it to the current identity immediately before launch. On mismatch release the
lane, refuse with no launch and no fallback, keep the draft and require fresh review.
Preserve ordinary and live-preview arguments and the existing response-time identity
check.

In `Tests/CaptureCoreTests/BobProcessClientTests.swift`, obtain proof from a preview
using `Tests/Fixtures/fake-bob`, then switch `identityTokenProvider` via
`laneTurnGrantedHookForTests`. Check the process record contains only the preview for
each stale dry-run and write attempt. Confirm a fresh request still works, and keep
unchanged-identity, replaced-before-call, capability and guarded no-retry tests green.

## 4. Verify the integrated tree

Read `docs.md` via `/sase_memory_read`. Update Mac `docs/took.md` for the whole-item
count and give Took its own `docs/protocol.md` compatibility row. An older Bob can
support past windows without supporting Took. Run `just check-scripts` (includes
`just docs-test`) and `just docs-check` with `BOB_CLI_DIR` pointing to bob-cli. Check
real isolated CLI responses against the tests. Format only touched Swift lines and run
`git diff --check`. Use `just check` for bob-cli file verification. Do not run
`just check-full`.

Compile and test per linked AGENTS.md. Read `tailnet.md` before remote work. Run
`just portable-check` on a non-Xcode host with Swift (athena scratch copy if needed).
For Mac-only targets, also try a disposable Mac copy without .git or .build, run
`Scripts/bundle.sh` and `just typecheck-tests`, and clean up scratch copies. Never use
Bryan's checkout or install the app. Report unavailable checks. Use `/sase_monitor` to
run the linked `Scripts/macos-ci-check` on the complete working tree before landing
Swift. Verify its exact snapshot through lint, Build, Test, Bundle, signature, launch
and install. Record the snapshot SHA and URL. Fix regressions and repeat as needed.
Never close on an unverified Mac Build. Follow the post-push watch rule for pushes you
perform. The no-session exception for paired Mac timing is documented on `bob-cli-109.6`
and tracked on `bob-cli-10r`. Report it as deferred unless a matched session is
available.

## 5. Complete the landing in the coding turn

Use the verified working tree and precommit snapshot as evidence. Close before
finalization without waiting for the coder's own commit, SHA, push or post-push CI.
There is no later land agent for this tale.

1. Recheck all four phases are done, the landing notes, intervening changes and the
   linked plan. Run `sase bead epic-symbols bob-cli-109.6.1`. For each entry wire,
   privatize, add a justified non-test pragma or delete the symbol. Re-key only to a
   still-open later bead needing the exemption.
2. Run `sase bead close bob-cli-109.6.1 --note "<verification>"`. Include the batch,
   preview and process checks, integration and CI evidence, plus the lander's triage
   outcomes for timing (`bob-cli-10r`), Move coverage (`bob-cli-10q`), caret tests
   (`bob-cli-10o`, fixed by `58798b94`), superseded runner retries and the corrected
   build (`441d8812`). Resolve any rejected checks and retry normally. Never use
   `--force` to advance this landing.
3. Run `just symvision` if available (absent at bob-cli `0523ef49`). Set only
   `status: done` in the frontmatter of the epic PLAN `plan:202612/mac_took_step.md` at
   the path shown by the audited bead read. Use `/sase_repo` for plans and
   `sase artifact read` for plan context.
4. Run `sase bead read bob-cli-109.6.1 -r "Need the parent link"`. Verify phase
   `bob-cli-109.6` against `plan:202612/took_card.md` §§6.2 and 7.6. Run
   `sase bead epic-symbols bob-cli-109.6` and apply the same cleanup. Close only that
   parent phase with `sase bead close bob-cli-109.6 --note "<verification>"`, including
   the Mac revision tested, test results, CI URL, timing exception and the existing CLI
   Gap Note report. Leave `bob-cli-109` and its plan open for its own land agent. Finish
   through `/sase_final`.
