---
tier: tale
size: small
title: Ctrl-J on a blank capture line inserts a plain newline
goal:
  Pressing Ctrl-J on a blank line in the Bob Mac Capture editor adds a new line without
  a `- ` bullet.
proposed_by: bbugyi200.apollo.bob-cli-13k
proposed_with: claude/opus
bead: bob-cli-13k
create_time: 2026-12-22 14:28:59
status: wip
---

- **BEAD:**
  [bob-cli-13k](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-13k/README.md)

# Ctrl-J on a blank capture line inserts a plain newline

Bead: `bob-cli-13k` (Bob task `bob.md#^fix-ctrl-j`). All code, test and doc changes are
in the linked `bob-mac-capture` repository. bob-cli and bob-plugins do not change.

## Problem

The attached recording shows a draft of three captures in the Mac capture panel. The
caret is on the empty line just below the first capture's last bullet:

```text
- [ ] When a question task is closed (from Obsidian or the capture panel)
|

Add support to tasks for TODOs! @bob:tasks-todos
```

Ctrl-J inserts a newline plus `- `, and Bryan then has to press Backspace to remove the
dash.

The dash is never useful there. A blank line ends a capture item, so the new `- ` row
cannot be a bullet of the item above it. Bob reads it as a separate item, and a lone `-`
means "shorten the Pomodoro by 5 minutes". In the recording the preview goes from 3 to 4
captures and gains `1330-1355 (25m) → 1330-1350 (20m), −5m`. `bob capture-parse` on a
similar draft confirms it: the stray row comes back as its own `pomodoro_adjust` item.

## Cause

`CaptureBulletNewlineEditResolver.resolve` in
`Sources/BobMacCapture/CapturePanelController.swift` handles two caret cases first: a
marker-only row, and a caret in a populated `- ` prefix. Everything else, including a
blank line, falls through to the final branch, which always inserts
`<terminator><indent>- `.

## Behavior after the fix

| Caret or selection                                                                                                             | Ctrl-J                                                                                          |
| ------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------- |
| Collapsed caret on an empty or whitespace-only line, including an empty draft and the empty last line after a trailing newline | **New:** insert one line terminator at the caret, with no dash; the caret moves to the new line |
| Marker-only row (`- `)                                                                                                         | Unchanged: becomes a blank separator                                                            |
| Populated `- ` row, caret at or before the body                                                                                | Unchanged: the prefix becomes a line terminator                                                 |
| Any other line with text                                                                                                       | Unchanged: starts a `- ` row with the row's indent                                              |
| Nonempty selection, wherever it starts                                                                                         | Unchanged: replaced by a new `- ` row                                                           |
| Template draft, drawer title end, inline Work Log close line                                                                   | Unchanged: these run before the resolver                                                        |

Whitespace-only lines count as blank because Bob also treats them as item separators.

One consequence: Ctrl-J on a marker-only row leaves the caret on a blank line, so a
second Ctrl-J there now adds another blank line instead of starting a new `- ` row.

## Changes in `bob-mac-capture`

Read that repository's `AGENTS.md` first.

1. **`Sources/BobMacCapture/CapturePanelController.swift`**
   - In `CaptureBulletNewlineEditResolver.resolve`, add a branch before the final
     insertion: when `selectedRange.length == 0` and `lineContent` is empty or all
     whitespace, return an edit that inserts `preferredCaptureLineTerminator(in: text)`
     at the caret and puts the caret right after it.
   - Do not reuse `resolvePlainNewline`. It always writes `\n`, while this path must
     keep the draft's CRLF or CR terminators.
   - Update the `supportedAuthoredIndent` comment, which says non-bullet lines still get
     a column-zero `- `. That is now true only for lines with text.
   - The key router and `insertBulletNewlineInEditableTextView` stay as they are.

2. **`Tests/BobMacCaptureTests/BobMacCaptureTests.swift`**, beside the existing
   `testBulletNewlineResolver…` tests and using `applyBulletEdit`. Assert both the text
   and the caret:
   - the recorded shape: a blank line between a bullet and a following blank line plus
     another capture;
   - an empty draft, and the empty last line after `Parent\n- child\n`;
   - a whitespace-only line, with the caret at its start, middle and end;
   - CRLF and CR drafts keep their terminator;
   - Ctrl-J twice from a marker-only row gives blank lines and no dash;
   - a nonempty selection that starts on a blank line still inserts a `- ` row.

   Add one `insertBulletNewlineInEditableTextView` test on a blank line that checks the
   text view's string and caret, and that completion is dismissed. No existing test
   expects a dash on a blank line, so existing expectations should pass unedited.

3. **`docs/keyboard.md`**
   - In the Ctrl-J row of the key table, add that a blank line gets a plain newline.
   - In "Editing the draft", the text says Ctrl-J starts a `- ` row "from anywhere".
     Change that to lines with text, and state the blank-line rule.

## Governing decisions

- `decisions:mac-capture-is-a-thin-client`: this is an editor text edit and adds no
  capture grammar to Swift. The resolver already makes the same kind of local whitespace
  and marker checks.
- `decisions:capture-keystrokes-have-latency-budgets`: the affected lane is the local
  Ctrl-J edit. The change adds one check of the current line and no subprocess, parse or
  vault read, so no bench run is needed.

No memory note becomes false, so there is no memory change.

## Verification

1. The macOS targets cannot be compiled on Linux. Following `AGENTS.md`, type-check a
   scratch copy on the Mac (`bundle.sh` and `just typecheck-tests`), then delete the
   copy. Run `just docs-check` at the same time, since the two are independent.
2. Run `Scripts/macos-ci-check` through `/sase_monitor` before landing. It runs the new
   XCTest cases and the Swift format lint.
3. After the push, run `Scripts/macos-ci-check --landed` through `/sase_monitor`. Do not
   close the bead while the macOS build is unverified.
4. Record the return with `sase bead return bob-cli-13k -o done`, giving the
   `bob-mac-capture` commit as evidence. Bryan's check: update the Mac app, put the
   caret on a blank line in the capture panel, press Ctrl-J, and see a new line with no
   `- `. Then close the bead with a note of what was verified.
