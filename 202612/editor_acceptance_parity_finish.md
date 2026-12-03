---
tier: epic
title: Prove editor parity and finish real-Obsidian acceptance
goal: Incremental editor decorations match a full rebuild across all viewport-probe
  scenarios in real Obsidian. The four card runners have valid verdicts. A matched
  baseline-versus-final gesture matrix is published. Deployed builds are verified.
  The interrupted landing of bob-cli-s9.15.1.8.1 can then close it and its parent
  phase.
parent_bead: bob-cli-s9.15.1.8.1
phases:
- id: viewport-parity
  title: Resolve viewport-probe rebuild mismatches
  size: medium
  depends_on: []
  description: 'viewport-parity: make the real-Obsidian viewport probe report which
    field differs, classify its seven incremental-versus-rebuild mismatches, fix genuine
    renderer staleness in the owning renderer with focused tests, fix proven probe
    artifacts without weakening the comparison, and finish with a passing real-app
    run.'
- id: surface-verdicts
  title: Valid card-runner verdicts and chip reruns
  size: medium
  depends_on: []
  description: 'surface-verdicts: run card-foot, record-card, intention-card, and
    frontmatter-takeover with a validated Bob binary and short TMPDIR. Rerun the copy/command
    chip real-app suites on the stale-DOM guard build. Triage each persistent failure
    against the pre-epic baseline and post-start drift. Fix regressions caused by
    the editor epic.'
- id: matched-matrix
  title: Matched baseline-versus-final gesture matrix
  size: medium
  depends_on:
  - viewport-parity
  - surface-verdicts
  description: 'matched-matrix: on the clean final plugin tree, run the focused all-enabled
    probe and then the matched three-scenario baseline-versus-final gesture matrix
    in an uncontended host slot. Validate identities and provenance. Publish all six
    sanitized reports.'
- id: deploy-evidence
  title: Deploy, smoke, reconcile docs, and summarize acceptance
  size: small
  depends_on:
  - matched-matrix
  description: 'deploy-evidence: sync and hash-verify every editor-epic bundle, run
    the deployed-vault smoke, reconcile the editor-performance inventory and validation
    docs, rerun the package gates, and write the corrected acceptance summary.'
proposed_by: bbugyi200.athena.bob-cli-s9.15.1.8.1.land
proposed_with: claude/opus
create_time: 2026-12-03 06:55:42
status: done
bead_id: bob-cli-s9.15.1.8.1.5
---

- **PROMPT:** [prompts/202612/editor_acceptance_parity_finish.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/editor_acceptance_parity_finish.md)
- **BEAD:** [bob-cli-s9.15.1.8.1.5](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-s9/bob-cli-s9.15.1.8.1.5.md)

# Plan: Prove editor parity and finish real-Obsidian acceptance

## Why a child epic

This child epic finishes the remaining work of `bob-cli-s9.15.1.8.1` ("Finish editor
acceptance in real Obsidian", `plan:202612/editor_acceptance_real_app.md`). That epic's
first landing proposed a medium tale (`plan:202612/editor_acceptance_landing.md`). The
tale's coder chain ran twelve turns. It finished step 1 and most of step 2's harness
repair, then stopped on a failing viewport run without a continuation. Steps 3–5 never
started. The rest needs one diagnosis-heavy correctness phase, an independent runner
phase, an hours-long load-gated measurement, and a deploy closeout. That is more than
one agent can finish. All plugin work happens in the linked `bob-plugins` repository.
Open it with `/sase_repo` and read its `AGENTS.md`. Paths below are relative to that
repository. Read the parent plan and the earlier tale with `sase artifact read`. Read
`bob-cli-s9.15.1.8.1`, its phases, and their notes with `sase bead read`. Do not depend
on old `/tmp` logs.

## Verified starting point (landing audit, bob-plugins `b3d5b357`, bob-cli `9a592c46`)

Done and verified. Preserve this work:

- `d2262132` fixed the copy-chip stale-DOM reuse. `CopyChipLiveWidget.updateDOM` in
  `plugins/bob-chips/src/050-live-preview.js` now returns false unless the payload, face
  text, and face class all match. Alt+Click still anchors on the live DOM span
  (`copyChipLiveAnchorSpan`), with cached spans as the fail-closed fallback.
  `scripts/test-copy-chips-live-incremental-spans.cjs` is registered in `test:unit` and
  passes.
- The viewport runner (`scripts/obsidian-editor-viewport-e2e.cjs` and its `-lib`) now
  uses canonical daily and monthly bank notes plus a synthetic `bank.md` hub
  (`decisions:bank-hub-is-path-canonical-never-area`). It installs Tasks and Dataview
  with Live Preview pills enabled and asserts visible families in the active editor. It
  uses the editor API for folds and undo/redo, keeps scenarios running after a mismatch,
  and restores viewport and selection after reload (`44a26840`, `0682f359`, `67a4518d`,
  `13e52c5f`). Its offline tests pass.
- Same-SHA probe and repeat evidence, CPU calibration (legacy 13 / 4.5 ms; expanded 47 /
  28 / 1.5 / 27 ms; never raise), and the Mac best-effort attempt are recorded in phase
  `bob-cli-s9.15.1.8.1.3` with correct refs. Phase `.4` mistyped three of them; never
  copy refs from `.4`.

The last real run used clean source `13e52c5f`, `BOB_BIN` set to an installed
`bob 0.6.0`, and fixture date 2026-12-02. It passed 20 of 27 steps, had no coverage
failures, and made 480 Bob-shim calls with 0 unsupported. Every family check passed: 14
daily provider families plus the bank row. Folds, newline insertion and deletion above
the viewport, undo/redo, multiple selections, the file switch to the cross-note target,
cross-note metadata-only refresh, time-only refresh, plugin disable/re-enable, and
dependency-chip open all matched. Seven comparisons failed. Each compared the live
snapshot with the same viewport after a ledger-tools and chips reload:

| Step                                   | Sanitized evidence                                                                                            |
| -------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| `daily-provider-families-visible`      | 35 vs 35 entries; first difference at index 2, both `task-list-item-checkbox` (data or label differs)         |
| `scroll-to-end`                        | decorations equal; `scrollTop` 69104 vs 69032 after 6 restore attempts while `scrollHeight` moved 70069→69754 |
| `switch-to-source-mode`                | live snapshot keeps one `.bob-calendar-event-time` in Source mode; rebuilt has none                           |
| `switch-back-to-live-preview`          | 22 vs 23 entries; first difference at index 0, the editor root                                                |
| `switch-back-to-long-note`             | 117 vs 117; first difference at index 115, `task-list-item-checkbox`                                          |
| `copy-chip-action`                     | live snapshot holds the transient `is-copied` state and its tooltip (82 vs 81); reload clears it              |
| `return-to-live-preview-after-actions` | 117 vs 117; first difference at index 0, the editor root                                                      |

The report also records `clientHeight: 0` for the measured scroller. The viewport metric
may be reading the wrong element.

Post-start drift since the epic started: Command Mode timer repair `8655c7f0`,
vault-root navigation `4fc2d01b`, Root Card `a11850c0`/`606b394c`, cabinet root branches
`d8456388`, areas from the vault root `c30348e4`
(`decisions:vault-root-is-path-canonical`, `decisions:areas-hang-from-the-vault-root`),
and the Gap Notes card/prompts/painters (`872f2fdd`, `861186f7`, `cfffc8b2`,
`da3fc66b`). None duplicates or conflicts with this epic's runner, chip fix, or matrix
driver. The new Gaps painter already uses the shared `updateTaskMarkDecorations` driver.
Its caret-reveal staleness and unregistered test are tracked by `bob-cli-tl`. Do not fix
them here and do not add the Gaps family to the probe. In bob-cli, the landing removed
the now-redundant `#[path]` on `vault_cache` from `3853ce41`. `just check` currently
stops at three pre-existing clippy `collapsible_if` errors tracked by `bob-cli-tf`.
`cargo build` is unaffected.

## Governing decisions

The landing read the decisions roster
(`decisions:decision-rules-are-read-at-planning-time`). This is parity and acceptance
work. Preserve `decisions:cabinets-absorb-catalogs-at-render-time`,
`decisions:task-reqs-are-met-with-their-task`, `decisions:drawers-keep-their-names`,
`decisions:theme-hue-is-config-pin-exempt-area-hash`,
`decisions:task-deps-are-depends-on-links`,
`decisions:bank-hub-is-path-canonical-never-area`,
`decisions:vault-root-is-path-canonical`, and
`decisions:bob-cli-releases-ride-a-daily-train`. Do not change task writers, dependency
staging or bytes, cabinet ownership, theme calculation, or user gestures. Dataview pills
stay enabled (`prettyRenderInlineFieldsInLivePreview = true`). Never disable a feature
to pass acceptance. Preserve the s9.14 background lanes and the s9.16 gesture writers.
No memory, CLI contract, version, or changelog changes are planned.

## Shared rules for every phase

- Run real-Obsidian and long commands through `/sase_monitor`. Let staging commands
  exit, and continue in the monitor's follow-up turn. Runners require a clean committed
  plugin tree, so finish edits through normal SASE host finalization before staging a
  clean-source run. No manual commit command is authorized.
- Resolve Bob from the actual Cargo target: run `cargo build` in the current bob-cli
  checkout, read `target_directory` from `cargo metadata --format-version 1 --no-deps`,
  and require `<target>/debug/bob` to be an executable file. Export it as `BOB_BIN` and
  record `bob --version`. An unset or empty `BOB_BIN` makes the probe shim answer
  nothing; that run is invalid, never a verdict. Use a short private `TMPDIR` such as
  `/tmp/btmp`, which also avoids `bob-cli-np`.
- Baseline comparisons use a detached worktree of
  `52934af1650fbb01060701047cf6e42ec8239ffd` in a private location. Never rewind the
  shared checkout and never deploy the baseline. Keep Bob fixed across each
  baseline/final pair.
- Run `npm ci` whenever `node_modules` lacks a lockfile dependency. Build bundles from
  fragments with `npm run build`, never by hand. Run `bob plugins sync` without `-F`
  after plugin changes. Run `just check` for any bob-cli file change, and never run
  `just check-full`. Record the `bob-cli-tf` clippy stop rather than claiming green.
- Phase workers never create beads. Record `PROPOSED FOLLOW-UP:` notes on your own phase
  bead.

## Phase viewport-parity

1. Make the mismatch report actionable without leaking content. For each differing
   snapshot row, extend `safeSnapshotMismatch` (or a sibling) to emit the row index,
   tag, added and removed class names, data-attribute keys whose values differ, and
   whether the label digest changed. Use a sanitized hash for values; plain values are
   allowed only for keys that are synthetic fixture identifiers. Cover all differing
   rows up to a small cap, not only the first. Measure viewport state on the element
   that actually scrolls; the current `clientHeight: 0` must be explained or fixed. Add
   offline unit tests for the new diagnostics.
2. Rerun the probe in real Obsidian under `/sase_monitor` and classify every mismatch:
   - **Probe artifact.** The difference is legitimate state that a reload must clear, or
     a measurement error. Examples: the transient copy-chip `is-copied` feedback, or an
     end-of-document scroll clamp after height re-estimation. Fix the probe's timing or
     measurement, for example by waiting for the feedback timeout before the snapshot,
     or comparing the scroll anchor line rather than raw pixels at the document end.
     Write a test or report assertion that explains the fix. Never strip classes, drop
     rows, or loosen equality for a whole step.
   - **Renderer staleness.** The live incremental set differs from what a rebuild
     produces for the same document, viewport, selection, and mode. Likely candidates
     are the Source-mode event-time widget, the editor-root difference after Live
     Preview returns, and the checkbox-row data. Find the owning renderer through
     `docs/develop/editor-performance.md`. Fix its update predicate or incremental
     mapping, for example a missed Live Preview field flip or a missed selection or
     effect trigger. Add a focused offline regression test that drives the same
     transition. Rebuild bundles.
   - **Outside the reloaded plugins.** The differing row is produced by Obsidian, Tasks,
     Dataview, or a plugin the probe does not reload. Prove that with the new
     diagnostics, keep the assertion, and make the comparison reload that owner too or
     scope the snapshot to the reloaded plugins' decorations. State which in the report.
3. Show that the fix, not luck, made each step pass. Rerun until a clean committed tree
   passes all 27 steps with no coverage failures, a nonzero shim call count, and zero
   unsupported calls. If a failure reproduces only with a renderer change from before
   the editor epic (`52934af1`), it may stay as a separately tracked failure under the
   original plan's rule. Record exact evidence, keep every other scenario running, and
   never count it as a passing viewport proof.
4. Record the per-step outcome table, source and build identities, `BOB_BIN` version,
   report schema, and the fix for each mismatch on the phase bead. Keep the report
   sanitized and out of the repository.

## Phase surface-verdicts

1. With the validated `BOB_BIN` and short `TMPDIR`, run sequentially:
   `scripts/obsidian-card-foot-e2e.cjs`, the record-card runner, the intention-card
   runner, and `scripts/obsidian-frontmatter-takeover-e2e.cjs`. Use the options and
   `xvfb-run` wrappers documented in `docs/develop/validation.md`. Rerun once on
   failure.
2. Rerun the copy-chip and command-chip real-app suites, including their look and author
   variants (`obsidian-copy-chips-*`, `obsidian-command-chips-*`). Their last PASS
   predates `d2262132`'s `updateDOM` guard. Audit the original surface table against the
   parent plan's look/author variants and run any variant that never ran in real
   Obsidian. Do not rerun unrelated passing suites.
3. For each persistent failure, run the same runner on the baseline worktree. If the
   baseline passes, bisect between the baseline and the current tree. Fix regressions
   caused by the editor epic (`bob-cli-s9.15.1` commits, including this epic's) in the
   owning renderer, with a focused test. Record failures caused by later drift, such as
   Root Card, cabinet root branches, the vault re-root, or Gap Notes, as
   `PROPOSED FOLLOW-UP:` naming the commit and its bead. Record baseline-identical
   failures as pre-existing with exact subcases, and check them against the
   already-filed trackers listed below before proposing anything new.
4. Record the runner table (base | current | rerun | disposition) with the Bob version
   and source SHAs on the phase bead.

## Phase matched-matrix

1. Start from the clean final plugin tree containing both earlier phases. Run
   `bob plugins sync` without `-F`. Run the focused all-enabled probe
   (`scripts/obsidian-perf.cjs`, `-r 1 -w 0`, the frozen fixture date). Confirm 19/19
   loaded plugins, clean source, metadata-index wait, private-copy provenance, and
   teardown.
2. Run `scripts/run-obsidian-perf-repeat.cjs` in matched mode (`--compare-plugin-root`
   on the baseline worktree) for the full three-scenario baseline/final pair: 10
   samples, 3 warmups, one frozen private input and date. Coordinate an uncontended slot
   first. Check host load and running SASE agents, and wait through `/sase_monitor` with
   bounded sleeps rather than overlapping another matrix. Never weaken the below-5 load
   gate. A load-gate timeout is pending acceptance, never success, and it is not a
   baseline gesture that cannot run. The original final-only fallback applies only to a
   deterministic baseline gesture incompatibility, disclosed exactly.
3. Validate matching input, Bob, Obsidian, and tool identities, loaded builds,
   cleanliness, sample counts, metadata-index wait, CPU and Long Task fields,
   private-copy provenance, and teardown. Run sentinel and privacy scans. Publish all
   six sanitized baseline/final/comparison JSON and Markdown files with
   `sase artifact create --bead <this phase bead>`, and list their refs on the phase
   bead. Disclose concurrent changes: the final tree includes post-start drift, so the
   ablation composition is not a pure editor delta. Report medians, first-use times, and
   the largest differences honestly. Claim no Mac speedup; the Mac best-effort attempt
   is already recorded.

## Phase deploy-evidence

1. Integrate newly landed source and preserve unrelated fixes. Run `bob plugins sync`
   without `-F`. If it refuses, follow `AGENTS.md` and `docs/develop/deployment.md`:
   fetch landed protected builds and wait through `/sase_monitor` for owners that are
   genuinely active. Never turn a protected deploy into a claimed hash match. Verify
   that the deployed `main.js` equals the committed `main.js` for every editor-epic
   changed bundle, at least bob-chips, bob-ledger-tools, bob-command-mode,
   block-id-prompt, task-status-cycler, and bob-navigation-hotkeys. Then run
   `npm run smoke:obsidian -- --deployed-vault ~/bob`.
2. Reconcile `docs/develop/editor-performance.md`: add a row for
   `plugins/bob-ledger-tools/src/278e-plugin-gap-section-paint.js` (D/V/E/M via the
   shared driver; selection gap tracked by `bob-cli-tl`). Make sure every fragment that
   defines or registers an editor extension or update listener has a row or is named by
   its registration owner. The audit's coarse scan flagged
   `bob-navigation-hotkeys/src/676-*`, `677d-*`, `677f-*` and
   `task-status-cycler/src/199a-*`, `199c-*`; confirm each before adding it. Reconcile
   `docs/develop/validation.md` with the final viewport coverage, runner verdicts, and
   published refs. That page is a mounted develop page at 9308/8000 words. Its budget is
   a warning, not an error: condense so the net word count does not grow, and keep every
   required evidence link. Read docs rules through `/sase_memory_read` before editing.
3. Run `npm run build`, `npm test`, `npm run validate`, `npm run docs:gen`, and
   `npm run docs:check` with `BOB_CLI_DIR` set to the current bob-cli checkout. Use
   monitors for long runs. At the audit, `docs:check` failed only on
   `reference/plugins/bob-navigation-hotkeys.md` (6077/6000), owned by `bob-cli-rs` and
   active epic `bob-cli-t6`. Reproduce any gate failure on the unchanged tree and record
   who owns it rather than claiming all green.
4. Write the corrected acceptance summary as a note on this phase bead. Include actual
   commands and results, source and build identities, the viewport per-step table, the
   per-runner table, calibration, matched numbers with disclosures and correct refs, the
   Mac limitation, deploy verification, and the follow-up dispositions below. The land
   agent copies it upward.

## Follow-ups already triaged (do not refile)

Recorded on `bob-cli-s9.15.1.8.1` note #1 and rechecked at this landing:

- Pre-existing baseline failures: `bob-cli-m6`, `bob-cli-m7`, `bob-cli-t7` (bank UI);
  `bob-cli-t8` (off-clock OR11/OR12); `bob-cli-t9` and related `bob-cli-gi` (event
  pills); `bob-cli-ta` (task-link cross-note and swap); `bob-cli-tb` (requirement
  file/drop); `bob-cli-tc` (drawer expansion and bold); `bob-cli-qs` (snooze Reading
  tomato); `bob-cli-qr` (home-cards).
- `bob-cli-np` (long TMPDIR); `bob-cli-td` (title-block flake); `bob-cli-ov`
  (record-walk diagnostic note).
- This landing: `bob-cli-tl` (Gaps caret reveal and unregistered test), `bob-cli-rs` and
  a `bob-cli-t6` note (nav-hotkeys page over cap, unregistered vault-root test), and
  `bob-cli-tf` (clippy gate).

## Landing handoff

This epic's land agent verifies and closes this child epic. Because `parent_bead` is
`bob-cli-s9.15.1.8.1`, it then resumes that interrupted landing. It verifies
`bob-cli-s9.15.1.8.1` against its plan, retires its epic-symbol entries, and closes it
normally with the copied acceptance summary. It runs `just symvision` if available and
marks `plan:202612/editor_acceptance_real_app.md` done. It then verifies and closes only
the phase `bob-cli-s9.15.1.8` and leaves containing epic `bob-cli-s9.15.1` to its own
waiting land agent. None of those closes is a phase of this plan. Never use `--force` to
advance a successful nested landing.
