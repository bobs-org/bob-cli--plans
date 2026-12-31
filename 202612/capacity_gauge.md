---
tier: tale
title: Turn the capture panel's capacity into a colored gauge
goal:
  Make fleet usage easy to spot with a badge in the right corner of the capture panel's
  title bar that fills up and changes color as the fleet gets busier.
size: medium
proposed_by: bbugyi200.apollo.bob-cli-1br--review
proposed_with: codex/gpt-6.3-astra
bead: bob-cli-1br
create_time: 2026-12-31 12:47:36
status: wip
---

- **BEAD:**
  [bob-cli-1br](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-1br/README.md)

# Plan: Turn the capture panel's capacity into a colored gauge

This delivers task bead `bob-cli-1br`.

## What you will see

```text
before   ● ● ●     b CLI 0.10.0+395.g5742713 · CAP [41/56 73%] 5 queued
after    ● ● ●           b CLI 0.10.0+395.g5742713        5 queued  [CAP 41/56 73%]
```

The "Capacity gauge mockup" (`file:explicit:790473b022baeabd5454fe22`) shows the design
on your screenshot, light and dark examples, and four alternatives. It was drawn on
Linux, so the font differs slightly from the Mac's.

- **The badge is the gauge.** It fills from the left by the share of the fleet that is
  in use, so 73% used is 73% filled. Today it is a small gray box with brown text.
- **The badge carries the color.** The fill is bright, the rest a tint of the same
  color. The slightly larger numbers are near-black or white. The ten steps still run
  from blue (almost all free) to red (almost none).
- **The badge lines up with the input box's right edge.** The version returns to the
  center unless it needs to shift left to make room.
- **The queue sits to the left of the badge** with more contrast. The badge stays in
  place when the queue comes and goes.

| Badge                               | Meaning                                                    |
| ----------------------------------- | ---------------------------------------------------------- |
| `CAP 16/56 29%`, partly filled teal | 16 of the fleet's 56 are in use                            |
| `5 queued` `CAP 41/56 73%`, orange  | Five agents are waiting to start                           |
| `CAP 56/56 100%`, solid red         | The fleet is full                                          |
| `CAP 58.24/56 104%`, solid red      | Over the limit. Only the fill stops at 100%                |
| `without hypnos` `CAP 30/52 58%`    | hypnos has no usable count, so it is in neither number     |
| `CAP –`, a dashed outline           | No usable total. It never means zero                       |
| No badge                            | Bob lists no machines, is too old, or has not answered yet |

The numbers, their meaning and when they refresh do not change. Nor does the menu bar.

## Why this design

- Orange text on pale gray has to be darkened to brown. A bright orange fill lets the
  numbers stay legible. In dark mode a digit can be two-toned at the fill edge, dark on
  the bright part and white on the rest.
- A ring or thin underline is easy to miss. A gradient makes a busy fleet look partly
  calm. Keeping the badge beside the version makes the whole title shift with the queue.

## How it works

Only `bob-mac-capture` changes. The app still draws numbers that Bob sends
(`decisions:mac-capture-is-a-thin-client`,
`decisions:bob-reads-capacity-from-the-gateway`), and per-machine counts still show free
room (`decisions:capacity-glance-shows-room`). There is no new request and no new
process. The title bar observes only its own two stores, so typing costs nothing extra
(`decisions:capture-keystrokes-have-latency-budgets`).

## Steps

Use `/sase_repo` to open `bob-mac-capture`, and follow the `AGENTS.md` instructions it
prints. Never build on Bryan's MacBook.

### 1. The share, the colors and the spacing rule, in `Sources/CaptureCore`

These have no AppKit, so Linux can test them.

- **`MachineFleetLoad.share`** is a `Double?` from 0 to 1. Use nil for `–`, 0 when the
  fraction shows zero, 1 for `.exhausted`, and otherwise divide the unrounded totals.
- **`MachineCapacityInk.gauge(dark:)`** returns `fill`, `onFill`, `track`, `onTrack`, or
  nil for `.neutral`. Reuse the palette and leave the menu bar's `colors(dark:)` alone.

  | Ink                 | fill                             | onFill    | track                   | onTrack     |
  | ------------------- | -------------------------------- | --------- | ----------------------- | ----------- |
  | `.step(n)`, light   | `darkSteps[n]`                   | `#1D1D1F` | the fill at 30% opacity | `#1D1D1F`   |
  | `.step(n)`, dark    | `darkSteps[n]`                   | `#1D1D1F` | the fill at 26% opacity | `#FFFFFF`   |
  | `.exhausted`, light | `lightSteps[0]`, the whole badge | `#FFFFFF` | not visible             | not visible |
  | `.exhausted`, dark  | `darkSteps[0]`, the whole badge  | `#1D1D1F` | not visible             | not visible |

  The bright colors are SASE's dark-theme steps, used as a fill in both appearances. Say
  so in the type's comment.

- **Title placement** in a pure function. Center the version when it fits. Otherwise
  shift it left just enough to leave 12 points before the note or badge. Keep 80 points
  clear for the window buttons. If that leaves too little room, shorten the middle of
  the visible version with an ellipsis, keeping any warning suffix and the full gauge.

### 2. The title bar, in `CapturePanelTitleView.swift` and `CapturePanelView.swift`

- **Split the view.** `CapturePanelTitleView` keeps the glyph and the version. A new
  `CapturePanelCapacityView` has the note and the badge. A container in a file of its
  own places both on the traffic lights' center line with a SwiftUI `Layout` that uses
  the function from step 1. The badge ends `rootPadding` (18 points) from the panel's
  right edge. With a nil load, show only the centered version and glyph. Let the version
  take a width limit instead of forcing `.fixedSize()` horizontally. Keep
  `panelTitleOverlay` click-through for dragging. Remove `·`, `titleSeparatorSpacing`
  and unused badge sizes.
- **The badge** is a capsule 20 points high with 9 points of padding on each side and 6
  points between its parts.
  - Bold `CAP` at 8.5 points, 0.5 tracking and 85% opacity gives 4.63:1 on the reddest
    step.
  - Use 12-point monospaced digits, semibold for the fraction and medium for the
    percentage.
- **The fill.** Draw the row of text once in `onTrack` on the track. Lay the same row
  over it in `onFill` on the fill, masked to `share` of the width from the left with a
  straight edge. Clip both to the capsule.
- **`–`** is a capsule with a 1-point dashed outline (`dash: [3, 2]`, as in the agenda)
  and secondary text. It has no fill.
- **The note** is 10.5 points, semibold, `.primary` at 75% opacity, 7 points left of the
  badge. Move `fittingNote` to `CapturePanelCapacityView` and measure in that font up to
  120 points. A missing machine takes priority over the queue.
- **Motion.** Use `.snappy(duration: 0.25)` and `.numericText()` for load changes. In
  light mode switch the fill and text colors together without fading into or out of
  solid red. Otherwise the digits briefly blend into the fill. With Reduce Motion
  nothing animates.
- **Increase Contrast** adds a 1-point inner outline to a known load in `onTrack` at 60%
  opacity, or `onFill` when solid. Use full `.primary` for the note. Keep the dash
  outline for unknown loads.
- **An inactive panel** dims both parts to 50%, as today.
- **VoiceOver** keeps the `capture-panel-title` heading with
  `presentation.accessibilityLabel`. When a load exists, read `load.spoken` once as
  `capture-panel-capacity`. It includes both the queue and missing machines when both
  apply. Remove the combined `heading(with:)`.

### 3. Tests

- **`MachineFleetLoadTests`** check `share` for a normal load, `0/56`, a load rounded to
  zero, `31.996/32`, over the limit, a partial total and `–`.
- **`MachineCapacityInkTests`** require 4.5:1 for `onFill` against the fill and
  `onTrack` against the visible track, including `CAP` at 85%. Blend the track over
  `#FFFFFF` in light mode and `#1E1E1E` in dark. Keep the menu bar fixture checks.
- **`CapturePanelTitleCapacity.swift`** must call the moved `fittingNote`. Keep the wide
  name case that falls back to `without 1 machine`.
- **Spacing and `CapturePanelTitleLayoutTests`** cover centering, shifting and the
  80-point stop. At 620 and 760 points, check the version and capacity anchors
  separately against the close button's center line and clear of zoom. Without a load,
  expect only the centered version anchor. Otherwise check the 18-point right inset and
  center the version whenever that leaves at least 12 points before the note or badge.
  If it cannot fit centered, check a 12-point gap. Include the 40-character hash with
  `.dirty` from `BobVersionTests` beside `.widest`. Keep all checks below the title bar.
- **`CapturePanelTitleDesignTests`** render the new container with both AppKit anchors
  off. Keep all current cases and add `0/56 0%`, `41/56 73%` with `5 queued`,
  `58.24/56 104%` and the long hash. For the queued example also use
  `RenderFixtureWriter.writeHosted` with both high-contrast appearances and
  `.environment(\._colorSchemeContrast, .increased)` as in `PickerTaskMarksDesignTests`.
  Give those images distinct names.
- **`BobVersionTests` and `BobVersionStoreTests`** check the version heading and the
  load's `spoken` text separately. Capacity changes leave `panel.title` and Copy
  Versions alone.

### 4. Docs

In `docs/capture-panel.md` explain the right-aligned gauge and when the version shifts.
Update the examples in `docs/diagnostics.md` under "The fleet's total". Keep that
heading so links still work. Call it the title bar in `docs/settings.md` and
`docs/protocol.md`.

### 5. The decision record

After landing, use `sase bead note dev-4u` to add to the proposed decision update. The
fleet gauge at the right of the title bar uses fill length to show load. The proposal to
avoid solid colored backgrounds for ordinary menu bar counts still stands. Cite this
plan and the commit.

## Checks before closing

Read `bob-cli-1br` again first, in case Bryan added a note. Run checks that do not
depend on each other at the same time.

1. Run `just portable-check` on Linux with Swift (athena). For `just docs-check` in the
   Mac repo, set `BOB_CLI_DIR` to this `bob-cli` checkout and `BOB_DOCS_BOB_PLUGINS_DIR`
   to the `bob-plugins` checkout opened through `/sase_repo`.
2. Then run `Scripts/macos-ci-check` through `/sase_monitor`. It takes about 50 minutes
   and must pass before landing.
3. Compare its `panel-title-*` images with the mockup, in light and dark at both widths.
   Allow several minutes for the `render-fixtures` download. Check that `CAP` sits level
   with the centered digits, the fill edge is sharp, and digits stay readable without
   doubling at that edge in dark mode. Fix and rerun if anything is off.
4. After every push, run `Scripts/macos-ci-check --landed` through `/sase_monitor`.
5. Run `sase bead return bob-cli-1br -o done -s "<summary>" -v "<check>" -e <commit>`,
   then close the bead with a verification note. The check for Bryan is to run
   `just install-all` from bob-cli on the Mac, open the panel and compare the gauge's
   filled share with its percentage.
