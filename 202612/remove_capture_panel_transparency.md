---
tier: tale
size: small
title: Remove the capture panel's transparency
goal:
  The Bob Mac Capture panel is always opaque again, with no frost code or settings left,
  and hold-Option Peek works exactly as it does now.
decisions:
  card_outlines:
    ask: Keep the thin card outlines that arrived with the frost?
    choices:
      keep:
        Editor, agenda, preview and card edges keep a faint line that Increase Contrast
        strengthens
      drop: Every card edge goes back to exactly how it looked before the frost
    default: keep
    why: the lines are not transparency, and they still separate cards on a solid panel
    answer: keep
proposed_by: bbugyi200.apollo.bob-cli-12v
proposed_with: claude/opus
bead: bob-cli-12v
decided_by: reviewer
decided_via: tui
create_time: 2026-12-22 09:16:21
status: wip
---

- **BEAD:**
  [bob-cli-12v](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-12v/README.md)

# Remove the capture panel's transparency

Bead `bob-cli-12v` (Bob task `bob.md#^rm-transparency`) asks to remove the transparency
that was recently added to the capture panel, because Peek (hold Option) is enough.

- **What changes for Bryan:** the panel has a solid window background again. Settings ›
  Appearance keeps only **Hold Option to peek**.
- **What stays:** Peek's gesture, 0.3 s delay, 12% ghost, fades and setting. Geometry,
  the eye line, hotkeys and focus do not change.

The frost is removed outright, not just switched off by default. That takes out the
**Translucent background** toggle and the hidden `capturePanelBackdrop` key too.

All code and docs changes are in the linked repo **bob-mac-capture**. Open it with
`/sase_repo` and read its `AGENTS.md` first. bob-cli needs no file changes. No memory
note mentions the frost, so there are no memory edits.

## Where the transparency came from

| Commit     | What it did                                                  | In this plan                                          |
| ---------- | ------------------------------------------------------------ | ----------------------------------------------------- |
| `20b49106` | Frosted backdrop, clear window, settings, card outlines      | Remove; outlines follow `card_outlines`               |
| `39541229` | Hold-Option Peek                                             | Keep                                                  |
| `9b1d49c8` | Heavier materials on the frost, shared outline on more cards | Remove the materials; outlines follow `card_outlines` |

Do not `git revert`. Peek and later work edit the same files. Remove the pieces by hand
and use `git show 20b49106` and `git show 9b1d49c8` as the checklist.

## Governing decisions

- `decisions:mac-capture-is-a-thin-client`: this only changes how the app draws. No
  grammar, preview or write path is touched.
- `decisions:capture-keystrokes-have-latency-budgets`: state the lane cost in the commit
  (see Verification).

## Source changes (`Sources/BobMacCapture`)

1. **Delete `CapturePanelBackdrop.swift` and `CapturePanelWellMaterial.swift`.**
2. **`CapturePanelController.swift`.**
   - Remove the `reduceTransparency`, `increaseContrast` and `backdropStyleRawValue`
     properties and init parameters, `displayOptionsObserver` (including its `deinit`
     cleanup), `translucentBackgroundEnabled`, `setTranslucentBackgroundEnabled`,
     `refreshAccessibilityDisplayOptions` and `configureHostingSurface`, with every
     call.
   - Remove the `invalidateShadow()` block after `panel.setFrame` in the content-height
     path. It exists only for a non-opaque window.
   - Keep the `reduceMotion` parameter and everything named `peek`.
   - Do not set `isOpaque` or `backgroundColor` in `makePanel()`. The panel before the
     frost used AppKit's defaults. They also follow light/dark switches, which the
     frost's fixed layer color did not.
3. **`CapturePanelModel.swift`.** Remove `capturePanelTranslucencyEffective` and
   `capturePanelIncreaseContrast`, with their comment.
4. **`CapturePanelView.swift`.** Remove `backdropStyleRawValue`, `previewMode`,
   `showsFrostedBackdrop`, the two frost `.environment` lines and the `.background`
   backdrop, so `body` is `eventNoteObservedContent`. Only this view's `previewMode`
   goes; the choice cards have their own, older one.
5. **Materials.** Replace `.capturePanelWellBackground(...)` with the original fills:
   editor `.background(.regularMaterial)`, preview `.background(.thinMaterial)`, and
   agenda (`CaptureAgendaView.swift`) `.background(.thinMaterial)`. These within-window
   materials predate the frost and show nothing from behind an opaque panel.
6. **`AppSettings.swift`.** Remove `capturePanelTranslucent`, `capturePanelBackdrop` and
   both keys. Values already saved on the Mac are ignored, so add no migration.
7. **`AppDelegate.swift`.** Remove the three frost arguments, the
   `setTranslucentBackgroundEnabled` call and its settings sink. Keep the `reduceMotion`
   argument and the Peek wiring.
8. **`SettingsView.swift`.** Remove the toggle, its Reduce Transparency caption and the
   now-unused `reduceTransparency` environment value. The Appearance section stays, with
   the Peek toggle.
9. **`SnoozeWakeAcceptanceProbe.swift`.** Remove `increaseContrast` and `contrast()`,
   which only the frost used. Keep `reduceTransparency`; the snooze HUD needs it.

### Card outlines

> [!decision] card_outlines = keep

Keep `CapturePanelWellHairline.swift` and all of its call sites. Delete the
`capturePanelIncreaseContrast` environment key and read only SwiftUI's
`colorSchemeContrast`, as `RecordCardView` already does. It updates live, so the panel
needs no accessibility observer of its own. `opacity(...)` then takes only the system
contrast: 0.25 when increased, otherwise 0.08.

> [!decision] card_outlines = drop

Delete `CapturePanelWellHairline.swift`. Remove the outline from the 12 places that had
none before: ten in `CapturePanelView.swift`, plus the agenda pane and the snippet
picker. On the picker, Pull-In, move, inbox route, ref parent and mail close cards,
restore the earlier `strokeBorder(Color.primary.opacity(0.08), lineWidth: 0.5)` overlay.

## Tests (`Tests/BobMacCaptureTests`)

- Delete `CapturePanelTranslucencyTests.swift`.
- Add one test to `CapturePanelPeekTests.swift`: a panel from a real controller is
  opaque, has `windowBackgroundColor` and has `alphaValue` 1. If CI shows that AppKit
  reports `isOpaque` as false for this style mask, check only the background color and
  alpha.
- Leave the existing Peek and `CapturePeekPolicy` tests unchanged. They are the evidence
  that Peek still works.
- `CapturePanelWellSurfaceTests.swift`: remove the material, live-switch, fixture and
  editor-selection tests and the helpers only they use.

> [!decision] card_outlines = keep

Keep the three outline tests, using system contrast only, and rename the file and class
to `CapturePanelWellHairlineTests`.

> [!decision] card_outlines = drop

Delete `CapturePanelWellSurfaceTests.swift`.

## Docs (bob-mac-capture)

- `docs/capture-panel.md`: cut the **Appearance** bullet down to the opaque panel, the
  outline behavior (only if kept) and the Peek link.
- `docs/settings.md`: remove the **Translucent background** and `capturePanelBackdrop`
  rows. Drop "Works with a translucent or opaque background" from the Peek row.
- `docs/idle-agenda.md`: restore "the same thin-material pane as the live preview" and
  remove the frost link.
- `docs/develop/render-fixtures.md`: remove the paragraph about the opaque base and
  frost.
- `docs/keyboard.md` needs no change.

## Verification

- This search finds nothing in `Sources`, `Tests` or `docs`:
  `grep -rnE "[Ff]rost|capturePanelTranslucen|TranslucentBackground|PanelBackdrop|WellMaterial|WellBackground"`.
- Follow the repo's `AGENTS.md`:
  - `just portable-check` on athena if this host has no Swift.
  - A scratch compile on the Mac (`bundle.sh`, `just typecheck-tests`), then delete the
    copy. If the Mac is offline, say so.
  - `Scripts/macos-ci-check` before landing and `Scripts/macos-ci-check --landed` after
    the push, both through `/sase_monitor`.
- `just docs-check`. Report any failure that also occurs without this change.
- **Lane cost for the commit message:** nothing is added. Hotkey-to-panel loses the
  behind-window blur and one shadow refresh per resize; typing lanes are unchanged.
  Agents cannot install the build, so report the after-install latency as not measured.

## Closing out

- Two open beads still ask someone to test the frost. Add a note to each, and leave both
  open:
  - `bob-cli-12f`: the frost checks no longer apply; the Peek checks do.
  - `bob-cli-12g`: the frost on/off comparison no longer applies; the before/after Peek
    comparison does.
- Record `sase bead return bob-cli-12v` with the landed commit before closing the bead.
  Bryan's check: update the Mac app and open Capture over a colorful window. The panel
  is solid, holding Option still fades it, and Settings › Appearance shows only the Peek
  toggle.
