---
tier: epic
title: Keep just install-all working when bob-mac-capture master goes red
goal: 'bob-mac-capture master is green again on exact-SHA macOS CI, so its install
  gates run, and just install-all never spends a build on a bob-mac-capture SHA whose
  CI Build already failed.

  '
phases:
- id: mac_green
  title: Return bob-mac-capture master's exact-SHA macOS CI to green
  depends_on: []
  size: medium
  description: 'mac_green: fix the t1.10 leftover Test failures on bob-mac-capture
    master (close-pending footer verb, past-segment refresh, hold cue, relation rename)
    so Test, Bundle, and install steps run green.'
- id: install_ci_gate
  title: install-all consults bob-mac-capture's exact-SHA CI before building
  depends_on: []
  size: medium
  description: 'install_ci_gate: scripts/install_all looks up the pulled bob-mac-capture
    SHA''s macOS CI Build verdict with bounded gh calls, acts on a red verdict, hints
    on local-only failures, and adds tests and docs.'
decisions:
  red_build:
    ask: Should install-all skip building a bob-mac-capture SHA whose exact-SHA macOS
      CI Build already failed?
    choices:
      skip: Skips the build, keeps the installed app, warns with the CI run URL
      build: Builds anyway as today; the failure row adds the CI verdict
    default: skip
    why: A red CI Build means the Mac compile fails too; skipping saves minutes and
      a compiler dump
    answer: skip
proposed_by: bbugyi200.athena.1ja
proposed_with: claude/opus
decided_by: auto
create_time: 2026-12-02 18:08:59
status: wip
bead_id: bob-cli-te
---

- **PROMPT:** [prompts/202612/mac_capture_red_master_install.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/mac_capture_red_master_install.md)
- **BEAD:** [bob-cli-te](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-te/README.md)

# Keep `just install-all` working when bob-mac-capture master goes red

## Diagnosis

`just install-all` on the Mac failed in the bob-mac-capture step with
`invalid redeclaration of 'preview()'` in
`Sources/BobMacCapture/CapturePanelModel.swift`.

- **The direct cause.** `3cdae5a7` (bead `bob-cli-t1.11.1.2`, "isolate preview
  presentation state") added a stored `let preview: CapturePreviewPresentationState` on
  `CapturePanelModel`. That name collides with the existing `func preview()` action, and
  `CapturePanelView` still called `model.preview()`. The phase closed with
  "macOS-specific app and test targets remain unverified because the Mac host timed
  out". `2ddcd36d` (t1.11.1.3) and `45bbf532` (t1.11.1.4) then landed on the red master.
  t1.11.1.4's `Scripts/macos-ci-check` snapshot (`50e0c321`) contained the
  `previewPresentation` rename and its Build passed, but the rename was left out of the
  commit it landed. Exact-SHA master CI recorded the break on every one of those
  commits: runs 46970777486, 46975401850, and 46983980697.
- **The failed install.** At 22:22Z, install-all fast-forwarded the Mac checkout
  `2ddcd36 → 45bbf53` with `git pull --ff-only` and ran `just install` on it.
  `scripts/install_all` never checks CI, so it spent 2m23s compiling a SHA whose CI
  Build had already failed.
- **Already fixed upstream.** `cde14982` (22:42Z, "rename the preview presentation owner
  so CapturePanelModel compiles") renames the property to `previewPresentation`. It also
  fixes the errors that were hidden behind the clash: the `@escaping` picker builder,
  the `nonisolated` index builders, `BlockIDPickerIndex.count`, and the test call sites.
  Its exact-SHA run 46987643301 passed Lint and Build. Rerunning `just install-all` on
  the Mac picks it up. No code change is needed for today's failure.
- **Why the break got through: master has been red for hours.** The macOS Test step has
  failed since `eb6d9ef4` (bead `bob-cli-t1.10`, "hold the last-good preview card", run
  46948177389). The last fully green master was `d08be92b`. While Test is red, CI skips
  Bundle, Verify plist and signature, Launch smoke test, and Install and reinstall,
  which are the steps that check `just install`'s path. Every `Scripts/macos-ci-check`
  also exits 1, so a newly broken Build looks the same as the red master an agent
  started from. Several agents saw the break and recorded it on the `bob-cli-t1` epic
  (notes #4–#9), but no task owns the `t1.10` test leftovers.

This epic restores a green master so CI is a meaningful gate again (`mac_green`). It
also makes install-all refuse SHAs that CI already knows do not build
(`install_ci_gate`). The two phases touch different repositories and are independent.

Governing decisions: `decisions:mac-capture-is-a-thin-client` (the Mac work below stays
presentation-only and must not move capture logic into Swift). No decision record
governs install-all or CI gating. `decisions:bob-cli-releases-ride-a-daily-train` still
applies: never edit `Cargo.toml` versions or `CHANGELOG.md`.

## Phase `mac_green`: return bob-mac-capture master's exact-SHA macOS CI to green

- **Repository:** `bob-mac-capture` (open it with `/sase_repo`; read its `AGENTS.md`
  first)
- **Size:** medium
- **Depends on:** none

### Goal

After this phase, the exact-SHA run for the commit you land on `master` succeeds as a
whole: Lint, Build, Test, Bundle, Verify plist and signature, Launch smoke test, and
Install and reinstall.

### Work

1. Rebase onto current `origin/master` (at least `cde14982`). Then read the newest
   exact-SHA master run whose Build passed, such as 46987643301 or later, and list every
   failing test. Use `gh run view <id> --log-failed` and grep for `: error:`. Fix the
   set you observe there. The failures recorded on `eb6d9ef4`/`4fedae8c` runs
   46948177389 and 46958987192 are:
   - **Footer verb on close-pending drafts (4 tests).** The tests are
     `CapturePanelModelTests.testStartPendingListPreviewsTrimmedDraftWithStartDisabled`,
     `testClosePendingListPreviewsTrimmedDraftWithCloseDisabled`,
     `testLogPendingPreviewsTrimmedDraftWithCloseDisabled`, and
     `testInvalidBareXSelectionBlocksSubmissionAndClearsStaleCard`. `primaryActionTitle`
     returns `"Capture"` where the tests expect `"Start"` or `"Close"`. The cause is
     t1.10's `previewAuthorizesActions` (`CapturePanelModel.swift`, near
     `var primaryActionTitle`), which requires `previewOutputsDraft == plainDraft`. A
     close-pending draft previews its trimmed draft on purpose: `=~` previews `=`, and
     `x*1,` previews `x*1`. So the guard fails and the footer falls back to "Capture".
     Make the footer name `closePendingAction` again while the current draft is
     close-pending. Keep t1.10's rule that a held or stale card never authorizes a
     write; the tests already assert that submit is refused for these drafts. Keep the
     tests' expectations, because they encode the documented pending-card behaviour that
     t1.10 did not set out to change.
   - **`testPastSegmentSubmitGuardsPreviewWindowsAndRefreshesOnRefusal`** expects two
     `capture --dry-run` invocations and sees one. Since t1.10, the held card may
     satisfy the test's second `waitUntil`
     (`previewOutputsDraft == draft && !isPreviewing`) before the refresh caused by the
     refusal lands. Alternatively, the refusal no longer re-previews. Find out which. If
     the refresh still happens, make the test wait for it, for example on the second
     recorded dry-run or a preview generation change. If the refresh was lost, restore
     it in the model.
   - **`CapturePreviewHoldHostedTests.testUpdatingCueAppearsOnlyAfterGrace`** is t1.10's
     own test. On CI the hold state stays `idle` and never reaches `cueVisible`. Find
     out why the cue never fires on CI, then fix the model or make the test's clock
     deterministic. Do not just lengthen the timeout.
   - **`CaptureRelationPanelTests.testRelationCardRenamePreviewKeepsLatest`** times out
     after 15 s with preview `nil` instead of `"prompted by now"`. It is intermittent
     and passed on `6e50efe1`'s run. If it fails on the current run, fix the cause. If
     it passes, run it again through `macos-ci-check`. If it is still flaky after that,
     file it with `/sase_new_task` (type `flake`) rather than widening this phase.
2. Keep every change minimal and inside the presentation model and tests.
   `bob-cli-t1.11.1.4` (in progress), `bob-cli-t1.13`, and `bob-cli-t1.14` are also
   editing `CapturePanelModel`, so rebase right before landing. Never reintroduce a
   stored `preview` property on `CapturePanelModel`: it is `previewPresentation`, and
   `func preview()` is the Preview action.
3. If you change documented behaviour, update `docs/capture-panel.md` or
   `docs/capture-previews.md` and run `just docs-check`. `docs/capture-previews.md` has
   little word-budget room, so prefer not to add words there.

### Verification

Follow bob-mac-capture's `AGENTS.md` exactly:

- `just portable-check`, run on a host with Swift
- the best-effort scratch compile on the Mac: `bundle.sh` plus `just typecheck-tests`
- `swift format` lint on the changed lines
- `Scripts/macos-ci-check`, which must exit 0 with every required step green before you
  land
- after you push, watch the exact-SHA master run to green with `/sase_monitor`

An offline Mac does not waive the last two. If a commit someone else lands in the
meantime turns master red, record a `DISCOVERED ISSUE:` note on the `bob-cli-t1` epic.
Do not fix it here.

## Phase `install_ci_gate`: install-all consults bob-mac-capture's exact-SHA CI before building

- **Repository:** `bob-cli` (this repo): `scripts/install_all`, its Python tests, and
  the install guide
- **Size:** medium
- **Depends on:** none

### Goal

`just install-all` never spends a build on a bob-mac-capture SHA whose exact-SHA macOS
CI Build already failed. When the Mac build does fail, the summary row says whether CI
agrees, so an upstream break and a local Mac problem read differently.

### Work

1. **Look up the verdict.** In `mac_capture_step` (`scripts/install_all`), after the
   checkout and `Scripts/install.sh` checks and before the signing preflight, resolve
   the CI verdict for the checkout's `HEAD`:
   - Look it up only when `HEAD` is on the upstream. `HEAD` must equal `@{u}` or be its
     ancestor; local commits that are not on the remote have no CI.
   - Derive `owner/repo` from the raw `git config --get remote.origin.url`, accepting
     only GitHub `git@github.com:owner/repo(.git)` or `https://github.com/owner/repo`
     URLs. Reading the raw config, rather than `git remote get-url`, lets tests map a
     GitHub URL to a local bare remote with `url.<bare>.insteadOf`.
   - Find the newest `ci.yml` run for that exact SHA with `gh run list`
     (`--commit <sha>`), then read its jobs. The verdict comes from the step named
     `Build`: `failure` means red, `success` means green, and anything else, or no run,
     means unknown. Match the step name in any job, not the `macOS 26 SwiftPM` job name,
     because job names change with macOS versions.
   - Bound every `gh` call with a total time limit of about 10 s. macOS has no `timeout`
     binary, so use a background process plus `kill`, or another approach that works in
     bash 3.2.
   - When `gh` is missing, unauthenticated, offline, or times out, the verdict is
     unknown. Unknown is silent and falls back to today's behaviour.
   - `BOB_INSTALL_CI_GATE=0` skips the lookup entirely.
2. **Act on it.**

> [!decision] red_build = skip If the verdict is red, do not run the signing preflight
> or `just install`. Add a `warn` summary row that names the short SHA, says the app was
> kept, and gives the run URL, for example
> `1 new commit · 2ddcd36 → 45bbf53 · 45bbf53 fails macOS CI Build · kept installed app · <url>`.
> Count one warning, do not count a failure, and do **not** call
> `install_ui_mark_installed`, so the next run's What's new digest still shows these
> commits.

> [!decision] red_build = build If the verdict is red, build as today. If the build then
> fails, append `· CI Build also failed for <sha> · <url>` to the failure detail.

In both branches, when the verdict is green and the local build still fails, append
`· CI Build passed for <sha>`. That points at the local toolchain or signing rather than
the code. 3. **Tests.** Add the tests to
`scripts/lib/install_ui/tests/test_install_all.py`:

- Add a `FAKE_GH` bin to `Sandbox`. It logs its argv to `out/gh.log` and answers from an
  env-selected verdict: `failure`, `success`, `in_progress`, no run, or exit 4 for
  unauthenticated.
- Map the sandbox's mac-capture origin to a GitHub URL through `url.*.insteadOf` in the
  sandbox git config, so pulls still hit the bare remote.
- Cover these cases under `FAKE_UNAME=Darwin`:
  - red, per the selected `red_build` branch
  - green builds
  - unknown and `gh` missing both build with no CI row
  - `BOB_INSTALL_CI_GATE=0` never invokes `gh`
  - a local commit ahead of upstream never invokes `gh`
  - a green verdict with a failing build shows the "CI Build passed" hint
- Keep the script bash 3.2-compatible, because `test_portability.py` guards that.

4. **Docs.** Read the `docs.md` reference memory with `/sase_memory_read` first. In
   `docs/guides/install-everything.md`, add one short sentence on the CI check to the
   bob-mac-capture description and a `BOB_INSTALL_CI_GATE=0` row to the environment
   table. Run `just docs-check`.
5. **The `just` recipe help line.** Keep the `install-all` comment in `justfile`
   accurate if its wording changes.

### Verification

`just check-scripts` (which includes the install_ui unittest discovery),
`bash -n scripts/install_all`, and `just docs-check`. `just check` is not needed for
script-only changes unless Rust files change. The live `gh` path cannot run on Linux CI.
In the final report, give the exact `gh` commands the script runs so Bryan can
spot-check one live run on the Mac.
