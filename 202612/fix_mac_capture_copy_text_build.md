---
tier: tale
title: Restore the bob-mac-capture build broken by the copy-task-text action
goal:
  bob-mac-capture master compiles and passes macOS CI again, so `just install-all`
  installs it, with the Command-Shift-Return pull-in confirm covered by a regression
  test.
size: small
proposed_by: bbugyi200.athena.1ld
proposed_with: claude/opus
create_time: 2026-12-08 14:20:43
status: wip
---

# Restore the bob-mac-capture build broken by the copy-task-text submit action

## Problem

`just install-all` fails at the bob-mac-capture step. The installed app was at
`de1b652`, and master now fails to compile. `macOS 26 SwiftPM › Build` has been red on
every master push since `06f4d01 feat(capture): add copy task text submit action` (CI
runs for `06f4d01`, `6dcdd97`, and `7418f43`; the `bbe281f` run will fail the same way).
The install log the user pasted shows only the first error. CI shows eight errors, all
in the `BobMacCapture` target and all from `06f4d01`:

1. **`Sources/BobMacCapture/CapturePanelController.swift`, `perform(_:)`, case
   `.confirmPullInChoiceAndCopy`.** It calls
   `model.confirmPullInChoice(copyTaskText: true)`. The model has two overloads. One is
   `confirmPullInChoice()`. The other is
   `confirmPullInChoice(openAfterCapture: Bool, copyTaskText: Bool = false)`, and its
   `openAfterCapture` has no default. Swift cannot skip a non-defaulted leading
   argument, so the build fails with "missing argument for parameter 'openAfterCapture'
   in call".
2. **`Sources/BobMacCapture/CapturePanelView.swift`,
   `TaskIDPromptCard.linkSubmitTitle(for:)`.** `06f4d01` added `case submitAndCopy` to
   `CaptureTaskLinkFollowUp` (in `CapturePanelModel.swift`). It did not update the seven
   nested `switch followUp` statements that pick the Add-ID prompt's button title. Those
   are the `.taskLink`, `.dependency`, `.relation`, `.taskComplete`, `.wikilinkTask`,
   `.parentTaskPicker`, and `.projectTaskMove` cases, and each fails with "switch must
   be exhaustive". The `.blockedTask` case uses an `==` ternary instead of a switch.
   That case compiles but labels `.submitAndCopy` as "Add ID & Use" when it should say
   "Add ID & Capture".

**Why it shipped.** The copy-text phase (`bob-cli-vy.2`) landed `06f4d01` and verified
it afterward. Its gate chain runs docs-check, then the athena `portable-check`, then the
Mac `bundle.sh`/`typecheck-tests`, then `macos-ci-check`, joined with `&&`. On the first
run, `portable-check` failed on an unrelated Linux test-discovery issue, so the Mac
compile never ran. The follow-up agent fixed only that issue and pushed `bbe281f`.
Meanwhile `install-all` built master's tip. The CI Build step failed first, so the test
targets have not compiled on CI since `de1b652`. Tests added by `06f4d01`, `7418f43`,
and `bbe281f` have never been type-checked on macOS.

## In-flight work: check before editing

At planning time, two pipelines were converging on this same fix:

- The Keep-status phase agent (`bob-cli-vz.4`; its CI on `7418f43` went red because of
  this bug) had already made exactly the edits in step 2. They were uncommitted, waiting
  on its own verification chain.
- The copy-text phase's verification monitor (`bob-cli-vy.2`) will fail at the Mac
  `bundle.sh` step. Its configured follow-up will then try the same repair.

So **start by fetching `origin/master` in bob-mac-capture and inspecting both sites**:

- If **both** errors are already fixed upstream, make **no** source edits to
  `CapturePanelController.swift` or `CapturePanelView.swift`. That holds even when the
  upstream wording differs from step 2, for example an `==` chain instead of
  `followUp.submits`. Go straight to step 3 (regression test) and step 4 (verification).
- If **neither** or only one is fixed, apply only the missing part of step 2.
- If a rebase before landing hits a conflict with an identical or equivalent upstream
  fix, take upstream's version of those hunks.

## Steps

### 1. Open the repo

Open `bob-mac-capture` with `/sase_repo` and read its `AGENTS.md`. It sets the house
rules used below: compile on the Mac scratch copy, `Scripts/macos-ci-check` before
landing, exact-SHA CI watch after pushing, and format only the lines you change.

### 2. Fix the two compile errors (skip any part already fixed upstream)

- **Controller dispatch.** In `CapturePanelController.perform(_:)`, change the
  `.confirmPullInChoiceAndCopy` case to
  `model.confirmPullInChoice(openAfterCapture: false, copyTaskText: true)`. This mirrors
  the sibling `.confirmPullInChoiceAndOpen` case. Fix the call site, not the signature.
  Adding a default to `openAfterCapture` would create a second all-defaulted overload
  next to `confirmPullInChoice()` and would hide this class of mistake. The model
  already ensures one press either opens or copies, never both
  (`choice.openAfterCapture = !shouldCopyTaskText && ...`).
- **Add-ID prompt titles.** In `TaskIDPromptCard.linkSubmitTitle(for:)`:
  - `.taskLink`: add `case .submitAndCopy: return "Add ID, Capture & Copy"`. This
    mirrors `.submitAndOpen`'s "Add ID, Capture & Open".
  - `.dependency`, `.relation`, `.taskComplete`, `.wikilinkTask`, `.parentTaskPicker`,
    `.projectTaskMove`: extend each `case .submit, .submitAndOpen:` arm to
    `case .submit, .submitAndOpen, .submitAndCopy:`. Each one keeps its existing title.
  - `.blockedTask`: replace `followUp == .submit || followUp == .submitAndOpen` with
    `followUp.submits`. That property was added by `06f4d01` for exactly this purpose,
    and the change fixes the "Add ID & Use" mislabel.
- Keep every edited line within the 100-column limit in `.swift-format`. Do not reformat
  neighbouring lines.

No docs change is needed. `docs/keyboard.md`, `docs/capture-panel.md`, and
`docs/copy-task-text.md` already document Command-Shift-Return. The task-picker docs do
not list the existing "Add ID, Capture & Open" title either.

### 3. Add regression coverage for the uncovered key path

`.confirmPullInChoiceAndCopy` has no test, which is why nothing exercised this call
site. In `Tests/BobMacCaptureTests/CapturePullInChoiceModelTests.swift`, next to the
existing `.confirmPullInChoiceAndOpen` tests (for example
`testMarkedSubsetDispatchesOpaqueKeysOnceAndKeepsOpenAfterIntent`), add an `async` test
that:

- opens a pull-in choice the same way those tests do (`makeModel(record:stdout:)`,
  preview, `installCompatibleCaptureGrammarForTests()`,
  `submit(openAfterCapture: false)`);
- leaves the copy-text capability unproven, so the fake bob does not advertise
  `copy_text.supported`;
- asserts that `controller.perform(.confirmPullInChoiceAndCopy)` returns `true`, the
  choice card stays visible, `model.errorMessage` is
  `"Update bob to copy task text with ⌘⇧↩"`, no further `capture` call is recorded, and
  nothing is opened.

If the fake-bob fixtures can advertise `copy_text.supported` alongside pull-in offers
without new fixture plumbing, also add the positive path. It commits once with
`--copy-text`, writes bob's text through the `copyTextPasteboardWrite` seam, and opens
nothing. Otherwise skip the positive path; `CapturePanelModelTests` already covers the
copy write itself. Follow the async-test rule in `AGENTS.md`: never await an untimed
continuation or gate.

### 4. Verify (never skip compiling)

1. `just portable-check` on a host with Swift (athena).
2. Mac scratch compile (best effort; check `ssh mac zsh -lc 'roost status --json'` or
   simply try SSH):
   - rsync the checkout into a fresh `mktemp -d` directory on `mac`, excluding `.build`
     and `.git`;
   - run `./Scripts/bundle.sh` and then `./Scripts/typecheck-tests.sh` there;
   - delete the scratch directory.

   Never use Bryan's checkout on the Mac and never run `just install` there.
   `typecheck-tests` is the first macOS type-check of the test targets since `de1b652`,
   so it may report more errors in tests added by `06f4d01`, `7418f43`, or `bbe281f`.
   Fix any that are small and clearly caused by those commits. If one is large or
   ambiguous, stop, file it with `/sase_new_task`, and report it instead of guessing. If
   the Mac is offline, say so in the final report. That waives only this step.

3. `Scripts/macos-ci-check` from the bob-mac-capture checkout. It runs the full macOS
   Build, Test, and Bundle steps on a throwaway snapshot branch. Investigate any newly
   visible test failure the same way as in item 2.
4. Land the change. After the push, watch the exact-SHA `macOS 26 SwiftPM` run to green
   with `/sase_monitor`. If the run is red, fix it and repeat.

### 5. Hand back

The final report states:

- which fix parts this agent applied and which were already upstream;
- every gate that passed, with the green exact SHA;
- that Bryan can rerun `just install-all` on the Mac (agents must not run `just install`
  there).

Do not close or edit the `bob-cli-vy.2` or `bob-cli-vz.4` phase beads. Their own lanes
own closing them.

## Out of scope

- **Gating `install-all` on green CI.** For example, installing a linked repo only at a
  SHA whose macOS CI passed. This lives in bob-cli and is a design decision for Bryan,
  not part of this repair. Mention it in the final report and do not file it.
- **Pre-existing compiler warnings in the same log.** These include the always-failing
  `CapturePickerFilterNSTextField` cast in `CapturePanelController.swift` (from
  `1d5735a6`, October), `var held` in `resumeHeldTypeExpansionReturn`, and the
  implicit-`self` capture of `currentDraftHasTemplate`. None of them caused the failure.

## Governing decisions

No recorded decision governs this repair. It restores behavior the copy-text epic
(`plan:202612/capture_copy_task_text.md`) already specified and does not change bob's
capture contract, consistent with `decisions:mac-capture-is-a-thin-client`.
