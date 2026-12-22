---
tier: tale
title: Wrap Ctrl-A and Ctrl-E around the capture draft
goal:
  In the capture panel's input box, Ctrl-A on the start of the first line moves to the
  start of the last line, and Ctrl-E on the end of the last line moves to the end of the
  first line.
size: small
proposed_by: bbugyi200.athena.bob-cli-13e
proposed_with: claude/opus
bead: bob-cli-13e
create_time: 2026-12-22 14:21:12
status: wip
---

- **BEAD:**
  [bob-cli-13e](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-13e/README.md)

# Plan: Wrap Ctrl-A and Ctrl-E around the capture draft

Task bead: `bob-cli-13e`.

## Outcome

Ctrl-A and Ctrl-E already step between physical lines in the capture editor. Today they
stop at the edges of the draft. After this change they wrap, so repeated presses loop:

| Key    | Caret                       | Today                      | After                      |
| ------ | --------------------------- | -------------------------- | -------------------------- |
| Ctrl-A | Inside a line               | Start of that line         | Unchanged                  |
| Ctrl-A | Start of a later line       | Start of the previous line | Unchanged                  |
| Ctrl-A | Start of the **first** line | Stays put                  | Start of the **last** line |
| Ctrl-E | Inside a line               | End of that line           | Unchanged                  |
| Ctrl-E | End of an earlier line      | End of the next line       | Unchanged                  |
| Ctrl-E | End of the **last** line    | Stays put                  | End of the **first** line  |

For the draft `one⏎two⏎three`, Ctrl-A from inside `two` goes to the start of `two`, then
`one`, then `three`, then `two` again.

The original plan (`plan:202609/capture_line_edge_cycling.md`) chose to stop at the
edges and listed wrapping as the alternative to pick if Bryan wanted it. He now does.

## Scope

All edits are in the linked repo `bob-mac-capture`. Open it with `/sase_repo` and read
its `AGENTS.md` first. bob-cli needs no change: this moves the caret and touches no
capture grammar (`decisions:mac-capture-is-a-thin-client`).

Behavior to keep:

- **One-line and empty drafts:** there is no other line, so at the edge the key still
  falls through to AppKit as it does today.
- **Selected text:** a non-empty selection still falls through to AppKit.
- **Completion:** the list stays open and re-anchors at the new caret.
- **Other text fields:** the inline prompts, pickers, and stash picker keep native
  Ctrl-A and Ctrl-E.
- **Ctrl-Shift-J/K:** they still stop at the last and first line. The task names only
  Ctrl-A and Ctrl-E.

A draft that ends in a newline has an empty last line, and that line counts. Ctrl-A from
the first line lands on it, which matches how Ctrl-E already steps onto it. Holding a
key down keeps looping; there is no special case for key repeat.

## Changes

### 1. `Sources/BobMacCapture/CapturePanelController.swift`

Only `lineEdgeCyclingLocation(_:in:selectedRange:)` changes. Replace its two "no line to
step to" exits.

In `.beginning`, when the caret is already on the first line's start:

```swift
// The first line wraps to the last. `text.length` is always on the last line, even
// when a trailing newline leaves that line empty.
guard lineStart > 0 else {
    var lastLineStart = 0
    text.getLineStart(
        &lastLineStart,
        end: nil,
        contentsEnd: nil,
        for: NSRange(location: text.length, length: 0)
    )
    return lastLineStart > 0 ? lastLineStart : nil
}
```

In `.end`, when the caret is already on the last line's end:

```swift
// The last line wraps to the first, unless it is the only line.
guard contentsEnd < lineEnd else {
    guard lineStart > 0 else {
        return nil
    }
    var firstContentsEnd = 0
    text.getLineStart(
        nil,
        end: nil,
        contentsEnd: &firstContentsEnd,
        for: NSRange(location: 0, length: 0)
    )
    return firstContentsEnd
}
```

Update the doc comments on `lineEdgeCyclingLocation` and `moveLineEdge` to describe the
wrap, and to say that `nil` at an edge now means the draft has a single line.
`moveLineEdge` already scrolls the new caret into view, so its body stays as it is. The
key router and its command names also stay as they are.

### 2. `Tests/BobMacCaptureTests/BobMacCaptureTests.swift`

- `testMoveLineEdgeCyclesCaretInEditableTextView`: with `one\ntwo\nthree`, the third
  Ctrl-A now returns `true` and lands on 8, and the third Ctrl-E returns `true` and
  lands on 3. Add a one-line text view where both keys return `false` at the edge and
  leave the caret alone.
- `testLineEdgeCyclingLocationStepsAcrossPhysicalLines`: `(0, .beginning)` expects 8 and
  `(13, .end)` expects 3.
- `testLineEdgeCyclingLocationHandlesEdgeCaseDrafts`: keep the empty-draft, selection,
  and out-of-bounds cases, and set these wrap cases:

| Draft    | Edge         | Caret | Expected      |
| -------- | ------------ | ----- | ------------- |
| `a\n`    | `.beginning` | 0     | 2             |
| `a\n`    | `.end`       | 2     | 1 (was `nil`) |
| `a\r\nb` | `.beginning` | 0     | 3             |
| `a\r\nb` | `.end`       | 4     | 1             |
| `\nb`    | `.end`       | 2     | 0             |
| `abc`    | `.beginning` | 0     | `nil`         |
| `abc`    | `.end`       | 3     | `nil`         |

### 3. `docs/keyboard.md`

- In the Ctrl-A row, replace "Stop at the first" with "From the first, wrap to the
  last".
- In the Ctrl-E row, replace "Stop at the last" with "From the last, wrap to the first".
- In "Editing the draft", next to the Ctrl-Shift-J/K paragraph, add one sentence: Ctrl-A
  and Ctrl-E loop through the draft's lines, while Ctrl-Shift-J/K stop at the ends.

## Latency

`decisions:capture-keystrokes-have-latency-budgets` asks each capture change to state
its lane cost. This one adds no `bob` call and changes no lane. A press still makes one
selection change, which feeds the existing analysis path, and the wrap adds one local
line lookup. The capture bench measures `bob` lanes, so it has nothing to compare here.

## Verification

1. Run `just portable-check` and `just docs-check` in `bob-mac-capture`. They are
   independent, so run them side by side.
2. `portable-check` cannot type-check the changed files. Follow that repo's `AGENTS.md`
   to compile a scratch copy on the Mac with `bundle.sh` and `just typecheck-tests`,
   then delete the copy. If the Mac is offline, say so in the final report and continue.
3. Before landing, run `Scripts/macos-ci-check` through `/sase_monitor`. This is the
   only place the changed tests actually run, so read every red job.
4. After the push, run `Scripts/macos-ci-check --landed` through `/sase_monitor`.

## Finishing the bead

Once the macOS build is verified, record the return and then close the bead:

```bash
sase bead return bob-cli-13e -o done \
  -s 'Ctrl-A and Ctrl-E now wrap between the first and last lines of the capture draft' \
  -v 'Update the Mac app, type a three-line draft, press Ctrl-A until it passes line 1 (lands on line 3), then Ctrl-E past line 3 (lands on line 1)' \
  -e <bob-mac-capture commit SHA>
sase bead close bob-cli-13e --note "<what you verified>"
```

Never edit vault files. The change reaches Bryan when he next updates the Mac app; do
not run `just install` on his Mac.
