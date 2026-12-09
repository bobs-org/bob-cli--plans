---
tier: tale
title: Capture panel copy chord moves to Control-Shift-Return
goal:
  In Bob Mac Capture, Control-Shift-Return (and Control-Shift-keypad-Enter) captures and
  copies new tasks' text on every surface where Command-Shift-Return does today.
  Command-Shift-Return stops copying, and Control-Return keeps capture-and-open.
size: small
decisions:
  retired_chord:
    ask:
      After the switch, should Command-Shift-Return do nothing on every capture surface?
    choices:
      inert:
        ⌘⇧↩ is swallowed everywhere; a habit press writes nothing and opens nothing
      open:
        ⌘⇧↩ acts as ⌘↩ again, as before the copy feature; records, type leads, and
        cards still swallow it
      alias: ⌘⇧↩ keeps copying beside ⌃⇧↩; docs name ⌃⇧↩ first
    default: inert
    why:
      A habit press during the switch should neither capture without copying nor open
      notes.
    answer: inert
proposed_by: bbugyi200.apollo.id
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-09 08:31:24
status: wip
---

# Capture panel copy chord moves to Control-Shift-Return

## Goal

Vault task `^ctrl-enter-copy` in `~/bob/bob.md` reads: "Switch `<cmd+shift+enter>`
capture keymap to `<ctrl+shift+enter>`!" It links to `^cmd-shift-enter-copy-cap-key`.
That task added Command-Shift-Return through epic `bob-cli-vy`
(`plan:202612/capture_copy_task_text.md`).

The task first said `<ctrl+enter>`. Bryan changed it to `<ctrl+shift+enter>` at
2026-12-09 08:09, so **Control-Return keeps its capture-and-open behavior**. The pending
proposal `plan:202612/ctrl_return_copies_task_text.md` was written against the old
wording and rebinds Control-Return. This plan replaces it.

After this change, Control-Shift-Return (Return or keypad Enter) does everything
Command-Shift-Return does today:

- In the editor, it submits the draft like Return.
- It sends `bob capture --copy-text`.
- It copies each task text that bob returns.

It behaves the same way on every surface: completions, pickers, cards, prompts, the
record card, and type-expansion leads. Command-Shift-Return follows the `retired_chord`
decision.

This change affects key routing, one hint string, tests, and docs. It does not change
the copy action itself, bob's `--copy-text` / `copy_text` contract, the
`capture.copy_template` config, the capability proof, the clipboard-history sequence, or
notifications.

## Governing decisions

- `decisions:mac-capture-is-a-thin-client`: all behavior changes stay in Bob Mac
  Capture. bob-cli changes only one tracked docs link. No bob grammar, JSON, or flag
  changes.
- `decisions:capture-type-expansion-types-the-lead`: Return and its modified submit
  forms stay inert while an untouched type lead is armed. The new copy chord therefore
  routes to `.typeExpansionTab` during a lead or its grace period, as today's chord
  does.
- `decisions:capture-keystrokes-have-latency-budgets`: **Lane cost: none.** The change
  only decides which chord sends the existing submit-and-copy commands. No `capture-*`
  lane, request, cache, or per-keystroke work changes, so no bench run is needed. Say so
  in the commit body.
- `decisions:bob-cli-releases-ride-a-daily-train`: the bob-cli commit is docs-only. Do
  not edit the `Cargo.toml` version or `CHANGELOG.md`. Do not mark it `!`, because the
  CLI/JSON contract does not change.

## Current behavior (verified on bob-mac-capture master `80f97e58`)

All routing lives in `Sources/BobMacCapture/CaptureKeyCommandRouter.swift`. Each check
compares `Self.strippedReturnModifiers(modifiers)` (Caps Lock, numeric-pad, function,
and help flags removed) against a modifier set.

| Surface (router function, approx. line)                       | ⌘⇧↩ today                                                                                                                         | ⌃⇧↩ today                                              |
| ------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------- |
| Editor Return case (~828)                                     | `.submitAndCopy`; with a selected completion `.acceptCompletionThenSubmitAndCopy`; during a type lead or grace `.typeExpansionTab` | falls into `keys.contains(.shift)` → `.insertNewline`   |
| Record card (same case, ~830)                                 | `.consumeKey`                                                                                                                      | `.insertNewline` (the record branch skips Shift chords) |
| Picker Return (~1640)                                         | `.acceptPickerRowAndSubmitAndCopy` / `.submitAndCopy`; Note Go To `.consumeKey`                                                    | `keys.contains(.control)` → `.consumeKey`               |
| Move choice (`moveChoiceCommand`, ~1007)                      | `.confirmMoveChoiceAndCopy`                                                                                                        | `.consumeKey`                                           |
| Mail Close (`mailCloseCommand`, ~1053)                        | `.confirmMailCloseAndCopy`                                                                                                         | `.consumeKey`                                           |
| Pull-in / Successor (~1128)                                   | `.confirmPullInChoiceAndCopy`                                                                                                      | `keys.contains(.control)` → `.consumeKey`               |
| Inbox route (`inboxRouteChoiceCommand`, ~1300)                | `.confirmInboxRouteChoiceAndCopy`                                                                                                  | `.consumeKey`                                           |
| Add block ID / Name Pomodoro (`isolatedPromptCommand`, ~1813) | `modifiers.contains(.command)` → `.consumeKey`                                                                                     | submits the prompt, like Return                         |

The semantic commands (`submitAndCopy`, `…AndCopy`) and their handlers in
`CapturePanelController.swift` and `CapturePanelModel.swift` are keyed by command, not
by chord. They do not change.

## Changes

### 1. Router (`bob-mac-capture`, `Sources/BobMacCapture/CaptureKeyCommandRouter.swift`)

1. Next to `ignoredReturnModifiers`, add two named constants with a short doc comment
   that cites `^ctrl-enter-copy`:
   - `copyReturnModifiers: NSEvent.ModifierFlags = [.control, .shift]`
   - `retiredCopyReturnModifiers: NSEvent.ModifierFlags = [.command, .shift]`

   When you are done, no Return-routing branch should contain a literal
   `[.command, .shift]`. Refs routing (`Refs/RefsKeyRouter.swift`) uses ⌘⇧ for other
   keys. Leave it alone.

2. **Editor Return case.** Use `copyReturnModifiers` in three places: the record-card
   consume, `expansionModifierEligible` (`!keys.contains(.shift) || keys == copy`), and
   the copy branch. Keep the copy branch above `keys.contains(.command)` and
   `keys == .control`. Order matters: the record card must still consume the chord
   before the general path runs.
3. **Picker Return case.** Swap the predicate. The copy branch must stay first, ahead of
   `keys.contains(.command)`, `keys == .control` (relation pickers open the label prompt
   there), and the `keys.contains(.control)` consume. Note Go To still consumes.
4. **Move, Mail Close, Pull-in, and Inbox route cards.** Swap the predicate in the first
   line of each Return case. In Pull-in, the branch must stay above `keys == .control`
   and `keys.contains(.control)`.
5. **`isolatedPromptCommand`.** Return `.consumeKey` for exact `copyReturnModifiers`
   (stripped) before returning `submit`. Add block ID and Name Pomodoro then keep their
   documented "consume" row. Plain Return and Control-Return still submit those prompts,
   and any Command-modified Return is still consumed.
6. **Retired chord.** Implement the selected branch:

> [!decision] retired_chord = inert Return `.consumeKey` for exact
> `retiredCopyReturnModifiers` in two places: at the top of the editor Return case,
> before the record-card and type-expansion logic, and at the top of the picker Return
> case, before `keys.contains(.command)`. The four cards already fall through to
> `.consumeKey`, and prompts already consume every Command-modified Return. Assert those
> paths in tests instead of adding code. Show no status hint.

> [!decision] retired_chord = open Delete the old copy branches. Keep `.consumeKey` for
> ⌘⇧↩ on the record card. Keep ⌘⇧↩ in `expansionModifierEligible` so an untouched type
> lead still swallows it. Elsewhere ⌘⇧↩ falls into the existing Command-Return
> branches. In the editor that means `.submitAndOpen` or
> `.acceptCompletionThenSubmitAndOpen`. In a picker it means `.acceptPickerRowAndSubmit`
> or `.submitAndOpen`, and Note Go To gives `.acceptPickerRow`. The cards keep consuming
> ⌘⇧↩.

> [!decision] retired_chord = alias Add one helper, `isCopyReturn(_ keys:)`, that
> accepts both modifier sets. Use it at every copy-chord check: the copy branches, the
> record-card consume, type-expansion eligibility, and the prompt consume.

7. **No controller change.** In `CapturePanelController.swift`, `typeAheadKeyKind(for:)`
   already leaves Control-modified Return unbuffered: it flushes the type-ahead tail,
   then routes. Control-Return takes the same path.
   `holdSubmitKeyForTypeExpansionIfNeeded` already skips Shift chords, as it did for
   ⌘⇧↩. Do not widen either one.
8. **Must not change:** Return, Control-Return, Command-Return, Shift-Return, and
   Option-Return on every surface; the Pull-in link-name field, where any
   Control/Command Return commits the name; the gcal-note, meeting-notes, stash, and
   template-shelf Return handling; and Ctrl+Tab panel switching.

### 2. Upgrade hint string

Change `⌘⇧↩` to `⌃⇧↩` in the two places that say **Update bob to copy task text with
⌘⇧↩**:

- `Sources/BobMacCapture/CapturePanelModel.swift`, `requireCopyTextCapability()`
- `Sources/CaptureCore/BobProcessClient.swift`, the `BobClientError.unsupportedOption`
  text, about line 2083

### 3. Tests (`bob-mac-capture`)

In `Tests/BobMacCaptureTests/BobMacCaptureTests.swift`:

- Rename `testCommandShiftReturnRoutesCopyByCaptureSurface` (~622) to
  `testControlShiftReturnRoutesCopyByCaptureSurface`. Drive it with `[.control, .shift]`
  on key codes 36 and 76, plus one event with `.capsLock` added. Keep every surface
  assertion: editor, completion with and without a selection, picker with and without a
  row, Note Go To, record card, both prompts, type lead and grace, Move, Pull-in, Inbox
  route, and Mail Close. Also assert:
  - Control-Return still routes to `.submitAndOpen` and
    `.acceptPickerRowAndSubmitAndOpen`.
  - Control-Return still submits both prompts.
  - Shift-Return and Option-Return still route to `.insertNewline`.
- Change the `[.command, .shift]` copy assertions near lines 581–586 to the new chord.
- Change the type-expansion grace assertion near line 1708 to the new chord, and add the
  lead-applied case.
- Two tests currently assert that ⌃⇧↩ is consumed. Update them:
  - The picker test near line 870 should expect `.acceptPickerRowAndSubmitAndCopy`.
  - The Pull-in test near line 949 should expect `.confirmPullInChoiceAndCopy`.
- Add `testRetiredCommandShiftReturnRouting`. It asserts the selected `retired_chord`
  branch on the editor, completion, picker with and without a row, Note Go To, record
  card, both prompts, type lead and grace, and all four cards.

Elsewhere in `Tests/`:

- Update the hint string in `CapturePanelModelTests.swift` (~98) and
  `CapturePullInChoiceModelTests.swift` (~587).
- Search `Tests/` for any other Return or keypad-Enter event built with
  `[.command, .shift]`, and for the old `⌘⇧↩` glyph. Update whatever remains.

### 4. Docs

In bob-mac-capture, whose `docs/` tree is mounted into Bob's site:

- `docs/copy-task-text.md`:
  - Update the front-matter `description`, the intro sentence, and the table header.
  - Update the bolded upgrade hint to `⌃⇧↩`.
  - Keep the sentence saying Command-Return and Control-Return keep their open-notes
    behavior.
  - Add one sentence for the retired chord, by branch:
    - `inert`: "Command-Shift-Return no longer copies; the capture panel ignores it."
    - `open`: it captures like Command-Return.
    - `alias`: it still copies too.
- `docs/keyboard.md`:
  - Rename the editor-table row (~103) to Control-Shift-Return.
  - Update the picker and card sentences (~201, ~206).
  - Document Command-Shift-Return for the selected branch. For `inert`, add a row that
    reads "Consume" in every column.
- `docs/capture-panel.md` (~565): name Control-Shift-Return.

In bob-cli:

- `docs/reference/mac-capture/index.md:19`: change "Command-Shift-Return" to
  "Control-Shift-Return".
- Do not edit the other `docs/reference/mac-capture/*.md` files. They are gitignored
  copies that the docs build mounts from the bob-mac-capture checkout.
- Leave `docs/capture.md` as is. Its `--copy-text` section names no chord.

## Out of scope

- bob's `--copy-text` behavior and JSON, `capture.copy_template`, the clipboard-history
  sequence, and status and notification copy other than the hint string.
- The Obsidian plugin's Ctrl+Shift+Enter (`link-task-to-pomodoro`), which is a separate
  surface.
- Holding the copy chord while type-expansion analysis is still in flight. This gap
  already exists for ⌘⇧↩.
- Editing the vault task. Bryan closes `^ctrl-enter-copy`.

## Verification

1. Run `just portable-check` in bob-mac-capture on a host with Swift. Apollo has none,
   so use athena. Note that this check cannot type-check `Sources/BobMacCapture*` or
   `Tests/BobMacCapture*`.
2. Run the scratch Mac type-check from the Mac repo's `AGENTS.md` (best effort):
   1. rsync the tree, without `.build` or `.git`, to a scratch directory on the mac.
   2. Run `Scripts/bundle.sh` and `just typecheck-tests` there.
   3. Delete the scratch copy.

   Never use Bryan's checkout or `just install`. If the mac is offline, say in the
   report that the macOS targets are unverified locally.

3. Run `just docs-check` in bob-mac-capture and again in bob-cli. The bob-cli gate
   mounts the linked Mac checkout.
4. Run `Scripts/macos-ci-check` from bob-mac-capture before landing.
5. After pushing, watch the exact-SHA macOS CI run to green with `/sase_monitor`. Fix
   any red **Lint Swift formatting** step and recheck the later steps. Format only the
   changed lines (`.swift-format`: 4 spaces, 100 columns).
6. In the report, give Bryan one manual check for after his next install. In the editor,
   a picker, and the Move card, Control-Shift-Return should capture and copy,
   Control-Return should still open notes, and Command-Shift-Return should follow the
   chosen branch.

Suggested commits:

- bob-mac-capture: `feat(capture): move copy task text to Control-Shift-Return`
- bob-cli: `docs(mac-capture): name Control-Shift-Return for copy task text`
