---
tier: tale
title: Separate the Capture text wells from the frost and land bob-cli-121
goal:
  Strengthen the editor, agenda and preview against distracting backdrop colors, make
  panel outlines respect Increase Contrast, and finish the verified landing.
size: medium
proposed_by: bbugyi200.apollo.bob-cli-121.land
proposed_with: codex/gpt-6.3-astra
bead: bob-cli-121
create_time: 2026-12-21 23:40:09
status: wip
---

- **PARENT:**
  [202612/capture_panel_see_through_1.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_panel_see_through_1.md)
- **BEAD:**
  [bob-cli-121](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-121/README.md)

# Separate the Capture text wells from the frost and land bob-cli-121

Bryan asked for a correction before landing in epic note 2. Read the private attachment
there with `sase bead read bob-cli-121 -r "Review the screenshot and landing notes"`.
Keep the image private. On the installed 20b49106 build the gray editor, agenda and
frame almost merge, while a yellow patch crosses the editor and agenda. At x=1770 in the
2880 × 1740 image, the frame, empty editor and agenda backgrounds at y=450/510/600 have
RGB values (234,236,237), (233,236,237) and (230,236,238). At x=1210 the gap between the
wells is (234,220,187) and the top of the agenda is (234,230,211). Use these
observations to recognize the problem, never as palette constants or test thresholds.

The approved plan is `plan:202612/capture_panel_see_through_1.md`. The installed example
supplies the evidence its material adjustments called for. Only the resting presentation
and the incomplete Increase Contrast coverage need code. Use `/sase_repo` to open
`bob-mac-capture` and follow its `AGENTS.md`. Work in that checkout for source, tests
and mounted docs. Keep both closed phases intact.

## Preserve the approved behavior

- Keep the active behind-window popover as the default, the hidden comparison key, both
  live Appearance toggles and the opaque Reduce Transparency fallback. Keep full resting
  window alpha, square backing, the hosting view, shadow, focus, hotkeys and layout.
  Preserve Option alone from rest, 300 ms hold, 0.12 Peek alpha, 140/90 ms fades, Reduce
  Motion and all instant exits. Leave memory, settings schema, Refs and HUDs alone.
- Keep presentation in the app under `decisions:mac-capture-is-a-thin-client`. Preserve
  the fixed eye line, folds, ribbon, attention marks, syntax colors and 0.35/0.55 hold
  cues under `decisions:idle-capture-shows-ledger-agenda`,
  `decisions:idle-capture-shows-day-ribbon` and
  `decisions:idle-capture-mirrors-walk-attention`. Retain the existing key dispatch
  under `decisions:q-and-ctrl-bracket-mirror-esc`.
- Under `decisions:capture-keystrokes-have-latency-budgets` keep the cost to material
  selection and border drawing. Add no work in show, input or sizing, no extra blur
  layers, processes, model publications or per-row effects.

## Correct the surfaces

1. In `Sources/BobMacCapture/CapturePanelView.swift`, propagate the effective frosted
   state to the wells with a local SwiftUI environment value or equivalent small view
   input. Reuse `model.capturePanelTranslucencyEffective && !previewMode` from the root
   backdrop. Default to false for isolated fixtures. Keep the view hierarchy stable on
   live changes so the insertion point and selection survive.
2. Follow the approved material sequence on this frosted background. Change
   `CaptureAgendaPaneView` in `CaptureAgendaView.swift` and `PreviewPane` together from
   thin to regular, then the `AutosizingCaptureEditor` well from regular to thick. Use
   one native material per well, with the existing clipping and hairline. Keep the
   original thin/thin/regular combination for opaque, reduced transparency and render
   fixtures. The surrounding frame should still show ambient color and motion. Stop at
   that step. Do not change window opacity, color individual rows, add a slider or alter
   the Go To card.
3. Complete the shared 0.5 pt outline on top-level Capture wells. The outer borders in
   `CapturePickerView.swift`, `CapturePullInChoiceView.swift`,
   `CaptureMoveChoiceView.swift`, `CaptureInboxRouteChoiceView.swift`,
   `CaptureRefParentPickerView.swift` and `CaptureMailCloseCardView.swift` use a fixed
   0.08 opacity. Replace those overlays with the shared `CapturePanelWellHairline.swift`
   behavior, preserving their inset stroke and corner radii. Add it to the unoutlined
   radius-8 `CaptureSnippetPickerView`. Use 0.25 on either increased system contrast or
   the controller override and 0.08 otherwise, including with frost off. Keep overlays
   noninteractive and accessibility-hidden. Avoid double borders. Leave nested rows,
   capsules, headers and already adaptive cards alone.
4. Recheck master drift since Mac `cc531abc` and bob-cli `59e2e9850` for new direct
   users of these wells. Preserve the newer Pull-In scope buttons and native Cut/IME
   routing (`afc004b1`) and SASE payload editing (`cc531abc`). Peek already restores
   before these commands. Keep the existing panel shell shared with event and meeting
   modes.
5. Read the docs memory via `/sase_memory_read`. Update `docs/idle-agenda.md` and the
   Appearance bullet in `docs/capture-panel.md` to state the distinction between opaque
   and frosted materials. Retain the existing key, accessibility, fixture and Peek
   guidance. Keep both pages below their lint caps.

## Verify before closing

- Add focused tests of the actual material selection used by the three wells in both
  modes, preview suppression, live switching and both sources of contrast. Keep the
  existing `NSHostingView` and title/eye-line invariants. Check that an active editor
  retains selection across an appearance switch. Exercise the real backdrop host in the
  hosted test so an unrelated material cannot satisfy it. Preserve Peek policy and
  controller tests, including key delivery and zero publications. Fixtures can prove
  geometry and styling choices. Only hardware can show the composited backdrop.
- State lane cost in the commit and report. Use `Scripts/capture-perf-report` on
  available installed Mac signposts, with the build, load and sample size. The original
  pre-frost p95 was 316.72 ms (2 opens). The loaded pre-Peek p95 was 541.07 ms (5
  opens). Neither establishes a feature delta. Follow the original A1/A3 post-install
  protocol via bob-cli-12f and bob-cli-12g. Keep the 60 ms show p95 and 20% regression
  limits. Report any confirmed miss, apply the plan's rollback/reopen rule and never
  claim an unmeasured pass.
- Format only changed Swift lines. Compile and run `just portable-check` (use athena if
  needed). Per Mac AGENTS, best effort rsync an isolated scratch copy without .build or
  .git to mac, run `Scripts/bundle.sh` and `just typecheck-tests`, then remove the
  scratch copy. Never install or use Bryan's checkout. Report an offline Mac. Run
  `Scripts/macos-ci-check` on the final working tree to green before landing, using
  `/sase_monitor` for long gates. Run `just docs-check` against these mounted sources.
  If unrelated plugin lint still blocks it, document the exact baseline, verify the
  changed pages separately and run the strict build and offline links from bob-cli. Run
  `just check` for file verification in bob-cli. Never run `just check-full`. Fix any
  failures caused by this work.

## Finish the landing in this same coding turn

This tale has no land agent. Finish the following before the final declaration, without
waiting for this tale's commit, push or post-push CI. The required exact-SHA watch via
`/sase_monitor` after any push is separate from closeout.

1. Re-read bob-cli-121 and its two children via `sase bead read` with reasons. Verify
   closed descendants, the linked original plan and no new unresolved issues. The epic
   has no parent. The lander audited the four Mac commits 20b49106, ed34dbaa, 7d2ea54a
   and 39541229 and the intervening changes. Check for newer drift. Both phases
   committed, with no NO COMMIT notes.
2. Run `sase bead epic-symbols bob-cli-121`. Resolve every entry by wiring it, making it
   private, adding a justified non-test pragma or deleting it. Re-key only if a named
   still-open later bead needs it. Rerun until clean.
3. Run `sase bead close bob-cli-121 --note "<verification>"` with actual results for the
   reviewed commits, screenshot correction, integration, tests, docs and symbol audit.
   Include the lander's triage outcomes. Phase 1 #1 went to bob-cli-zb and bob-cli-rs
   with active owners bob-cli-122 and bob-cli-11y. Phase 1 #2 and phase 2 #1 share
   bob-cli-12f. Phase 1 #2–3 and phase 2 #2 share bob-cli-12g. Decline phase 2 #3
   because the reviewer explicitly chose no memory record and the requested draft is
   already on the phase. No duplicate tasks. If refused, resolve the indicated symbols
   or unfinished work and retry normally. Never force a successful landing.
4. After close, run `just symvision` if available and report an absent recipe. Use
   `sase bead read bob-cli-121 -r "Need the parent link"` to confirm there is no
   ancestor to close. Using `/sase_repo` for plans and an audited
   `sase artifact read plan:202612/capture_panel_see_through_1.md "Verify the original epic plan before marking it done"`,
   set only the original plan's frontmatter `status: done` at
   `202612/capture_panel_see_through_1.md` under the printed plans root. Verify the
   status and finish through `/sase_final`.
