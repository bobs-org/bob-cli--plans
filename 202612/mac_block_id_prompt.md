---
tier: tale
title: Open the capture panel's block ID prompt every time
goal:
  "Typing the ^ or : after @note in the Mac capture panel opens the block ID card every
  time, with a suggested ID for a new task, even when a relation follows the caret."
size: medium
proposed_by: bbugyi200.athena.bob-cli-18t--review
proposed_with: codex/gpt-6.3-astra
bead: bob-cli-18t
create_time: 2026-12-27 09:14:34
status: wip
---

- **BEAD:**
  [bob-cli-18t](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-18t/README.md)

# Open the capture panel's block ID prompt every time it is asked for

Task bead: `bob-cli-18t`. All code changes are in the linked repo `bob-mac-capture`;
open it with `/sase_repo` and read its `AGENTS.md` first. bob-cli needs no change.

## What is broken

The recording attached to the bead shows the **New ID** card (the block ID prompt with
its suggested ID) failing to open twice, with CLI `0.10.0+305.g735ed67` and app
`0.1.0+1064.g8ca55d2`:

| Typed                               | Draft (`‸` is the caret)                                         | Expected                                       | Shown                |
| ----------------------------------- | ---------------------------------------------------------------- | ---------------------------------------------- | -------------------- |
| `sase;` before an existing relation | `Answer sase-telegram gate! @sase:‸ ~sase:sase-telegram-for-all` | New ID card, `^answer-sase-telegram` suggested | note list for `sase` |
| `^` at the end                      | `Answer sase-telegram gate! @sase^‸`                             | New ID card                                    | note list for `sase` |
| `;` at the end                      | `Answer sase-telegram gate! @sase:‸`                             | New ID card                                    | New ID card (works)  |

The first draft also shows the wrong status line: "Type a new task, or + for an existing
one", although the task is already typed.

## Why

`bob` answers all three drafts correctly when asked at the caret. The app asks one byte
too early in the two broken ones.

1. For some picker needs the app asks `bob capture-complete` at the start of the
   unfinished token instead of at the caret, to get the whole unfiltered list in one
   call (`CapturePickerNeed.usesTokenStartPool` and
   `CapturePanelModel.tokenStartCursor`, added in `1210957e` on 2026-12-02).
2. For `@sase^` Bob's `interactive_placeholder` span covers only the `^`, so its start
   is the end of `@sase`. Bob is asked about the note name and correctly returns the
   note list. This happens whenever `.blockID` wins because it is in the token-start
   set.
3. `@sase:` works alone because `.pomodoroID` is not in that set. Beside a complete
   `~note:id`, `&note:id` or `*note:id`, Bob also reports `dependency_target`.
   `CapturePickerNeedRules.resolve` ranks that above `pomodoro_id` and `block_id`, and
   it is in the set. It also supplies the wrong status line.

The tests missed it because `Tests/Fixtures/fake-bob` invents a `task_block_id` span at
`6..6` for `@file^`. Real Bob sends `interactive_placeholder` at `5..6`. fake-bob also
ignores the cursor for these drafts.

### Same cause, also broken today

Checked against the installed `bob` by comparing the answer at the caret with the answer
at the placeholder's start for about 70 drafts:

- `@sase^` as the whole draft, which should open the scoped Go To browse
- ` ^` or ` :` on a project-note bullet (`Do it @sase^foo@` then `- hi ^`)
- `@sase+`, `@sase#` and `@sase:foo#` beside a complete relation
- `@sase:` or `@sase^` beside another unfinished picker token (`~sa`), or below an item
  that has one

In those samples the wrong replies miss the caret and the right ones cover it. That
check comes too late for a one-call fix. Also, a warm picker can open before the app
asks Bob at all. For example, in `First +ta` then a blank line then
`Answer the gate! @file^‸`, the draft-wide need is `.taskParent`. The warm parent picker
treats the one-byte placeholder under the caret as an empty query.

## Changes

### 1. Ask about the caret's own token

Move the cursor choice out of `CapturePanelModel` into a small pure type in
`CaptureCore` (suggested: `Sources/CaptureCore/CaptureCompletionCursor.swift`) so Linux
tests cover it:

- `tokenStart(in:caretUTF8:need:) -> Int?` keeps today's offsets (`+1` for
  `.activeTask`, `+2` for `.wikilinkTask`, both capped at the caret). It now considers
  only placeholders that contain the caret (`start <= caret <= end`), not any
  placeholder before it.
- Prefer a live caret request when a one-byte `interactive_placeholder` ends at the
  caret and its item needs `block_id` or `pomodoro_id`. Use the containing item's
  `range` and `needs` in a batch and the top-level `needs` for a single draft without
  `items`. Bob marks the empty ID this way even when a higher-priority need such as
  `relation_target` wins. Return `nil` from `tokenStart` in this case. Bob's reply
  decides which card to open. Keep the token-start pool for the longer `~ta` query when
  the caret moves there in the same draft.

Take `.blockID` and `.dependencyTarget` out of `usesTokenStartPool`. Neither has a list
to fetch at a token start: a New ID card has no query while its placeholder exists, and
`dependency_target` describes the task, not the token at the caret.

**Keep `.mergeInSource` in the set.** Without it, `< +sa` would refill from the warm
parent-task snapshot, which includes tasks that cannot be merged.

### 2. Apply the same choice before the warm picker opens

In `startQueuedAnalysisIfIdle`, make the live caret decision before
`presentWarmTaskPickerIfAvailable`. For that case skip this shortcut and
`cachedEmptyQueryCompletion` (which can borrow a different item's `pomodoro_name`), and
go straight past the route cache to the existing live request. Preserve the completion
gates, request options, explicit record requests and generation checks. Pass the actual
`completionCursor` as `requestedCursor` as today.

Keep `handleBlockIDCompletion`'s separator-write, Escape, chip, exact Link and mid-part
guards. Its existing Link refetch for a nonempty query is independent of this fix. Avoid
a general retry when a reply misses the caret. Besides the process budget, `fake-bob`
serves `task-link-complete-full.json` with replacement `0..1` for `:dee` at byte 0. A
retry would break `testTaskLinkDeeOpensPickerWithOneCaptureComplete`.

### 3. Name the marker being typed, not the missing task

In `CapturePickerNeedRules.resolve`, move `dependency_target` below `pomodoro_id`,
`pomodoro_split_type`, `pomodoro_merge_dest`, `block_id`, `project_task_move`,
`template_row`, `list_item` and `section`. It stays above the Pomodoro-start, recipe and
notebook needs. A draft whose only need is `dependency_target` keeps its current hint.
Update the precedence comments on `CapturePickerNeed` and `pickerNeed(in:)`.

### 4. Make the fixtures honest

- Add `Scripts/generate-block-id-prompt-fixtures.sh`, following
  `Scripts/generate-relation-describe-fixtures.sh` (scratch vault, explicit `BOB_BIN`,
  fixed clock), and list it in the `docs-test` recipe. Create `file.md` as a task
  destination and put a task with `^target` in `tasks.md`. A missing `file.md` gives an
  empty suggestion list. Save the parse and both completions (at the caret and at the
  corresponding placeholder's start). Omit `‸` from the input and count UTF-8 bytes up
  to it, defaulting to the end. Use the app's `--all-tasks` and matching `--open-first`
  and `--draft-candidates` options.
  - `Answer the gate! @file^`
  - `Answer the gate! @file^‸ ~tasks:target`
  - `Answer the gate! @file:‸ ~tasks:target`
  - `Answer the gate! @file^‸ ~ta` and the same draft with the caret after `ta`
  - `First +ta` or `@tasks:target#`, a blank line, then `Answer the gate! @file^`
  - `Do it @file^trip@` with the bullet `- hi ^`
  - `Buy milk < +ta` and `:ta`, where the early answer is right
- Also record
  `bob capture-rewrite --cursor 23 -f json -- 'Answer the gate! @file; ~tasks:target'`.
  Have fake-bob serve the rewrite, parses and completions by draft and, where
  applicable, cursor. Its existing `@file;` branch only matches that exact draft. The
  hosted test needs `expand_sigil_alias` to write `:` at bytes 22..23.
- Correct fake-bob's hand-written parses for `@file^`, `@file:`, `@old:`,
  `Follow up @file^`, `Follow up @file:`, the nested `- child @file^` and the batch
  `Second @file^` to the placeholder span real Bob sends. Make its replies for them
  return the note list when asked before the separator. The existing tests on those
  drafts then guard this bug too.

### 5. Docs

- In `docs/task-pickers.md`, Block ID Picker, show valid positions with trailing text
  (`@file^‸ Answer the gate!`) or a relation (`Answer the gate! @file:‸ ~tasks:target`)
  and correct the list of status-line precedence.

## Tests

Portable (`Tests/CaptureCoreTests`), from the generated fixtures:

- the cursor choice for every draft above, plus a caret outside the placeholder. Check
  both positions in `@file^ ~ta`, with the caret after `^` and after `ta`.
- Verify the chosen reply's context and replacement. For the two complete-relation
  drafts, byte 22 returns `route` and byte 23 returns the ID with a nonempty
  `block_id.suggestions`. Test the `.activeTask` and `.wikilinkTask` offsets and caps.

Hosted (`Tests/BobMacCaptureTests`), typing the last key through the real key path:

- `;` before ` ~tasks:target` opens the New ID card with its suggestion selected. No
  note list remains, and the status line is `pomodoro_id`'s.
- `^` at the end, and `^` before ` ~tasks:target`, open the card. Return inserts the ID
  and leaves the relation text unchanged.
- Escape shows the chip. Backspace removes the separator. After that edit settles
  (`analysisBaselineForTesting`), typing `^` opens the card again.
- ` ^` on a project-note bullet opens the Project note card.
- The New ID suggestion still opens beside unfinished `~ta` and in the second item after
  `First +ta` with a warm parent snapshot or `@tasks:target#` with a warm Pomodoro name
  snapshot. Seed each as in `CaptureCompletionSnapshotPanelTests` and keep the ordinary
  warm picker tests green.
- Count one `capture-complete` at the caret per tested ID separator edit, filtering the
  fake-bob log by the resulting draft so background probes do not count.
- `pickerNeed(in:)` returns `.pomodoroID` or `.blockID` beside a complete relation, and
  still returns `.dependencyTarget` when that is the only need.

## Rules this follows

- `decisions:mac-capture-is-a-thin-client`: the app uses Bob's spans, needs and ranges
  and never reads the draft's characters to decide what a token is.
- `decisions:capture-keystrokes-have-latency-budgets` limits the completion lane to one
  process per keystroke. The two recorded failures each go from one route request to one
  ID request. On athena, alternating the old and proposed cursors (32 and 33) with
  installed `bob 0.10.0+304.g32af21d`, one warmup and 20 samples per cursor,
  `capture-complete` p95 went from 283.1 to 12.8 ms for `^` and 278.9 to 13.8 ms for `:`
  before the relation. Both used `--all-tasks`, the latter also
  `--open-first --draft-candidates`. These measure CLI time only. Check Mac signposts
  with `Scripts/capture-perf-report` before and after when a session is available.
  Report any missing Mac measurement. The picker first-open budget is 100 ms p95 and a
  budget miss or regression over 20% blocks landing under this decision.

## Verify and finish

1. In `bob-mac-capture`, run `just portable-check` and `just docs-check`, and rerun the
   new generator against a current `bob` to confirm it leaves no diff.
2. Type-check the macOS targets from a scratch copy on the Mac if it is online, as that
   repo's `AGENTS.md` describes.
3. Run `Scripts/macos-ci-check` before landing and `Scripts/macos-ci-check --landed`
   after the push, both through `/sase_monitor`. The hosted tests run only there.
4. Suggested commit:
   `fix(capture): open the block ID prompt after @note^ and beside relations`.
5. Once the landed check passes, record the return with the landed commit
   (`sase bead return bob-cli-18t -o done …`), telling Bryan to update the app and
   repeat the recording's keys. Then run
   `sase bead close bob-cli-18t --note "<what you verified>"`.

## Not included

- `Buy milk < @sase+` also gets the route list today. Bob reports the same
  `merge_in_source` need and generic placeholder for `< @sase+` and `< +abcde`. The
  latter needs the unfiltered merge pool. A second completion for scoped merge-in would
  exceed the one-process budget. Leave that separate from the ID fix.
- A relation on a project-note header (`Do it @sase^foo@ ~sase:x`) still gets no ID card
  on its bullets. `bob capture` refuses that draft, so there is nothing to name.
- Bob keeps reporting `dependency_target` beside an unfinished marker. Other clients may
  read it, and the app only needed to rank it lower.
