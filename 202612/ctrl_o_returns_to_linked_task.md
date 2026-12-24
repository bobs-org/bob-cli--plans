---
tier: tale
title: Ctrl+O returns to the task you just linked to today
goal:
  After Ctrl+Shift+Enter links a task, the first Ctrl+O lands on that task's new
  location, on or off the review walk and in its new note when the link also moved it.
size: medium
proposed_by: bbugyi200.apollo.bob-cli-15v--review
proposed_with: codex/gpt-6.3-astra
bead: bob-cli-15v
create_time: 2026-12-24 12:52:09
status: wip
---

- **BEAD:**
  [bob-cli-15v](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-15v/README.md)

# Ctrl+O returns to the task you just linked to today

Bead: `bob-cli-15v`. All code changes are in the linked `bob-plugins` repo (open it with
`/sase_repo`). Nothing in bob-cli or the vault changes.

## The problem

In the recording, Bryan answers a `]s` row with `Ctrl+Shift+Enter`, picks BUILD, and
names the block ID. Bob links the task, moves it from the top of the note down to
`### Next & In Progress`, and walks on to the next row. `Ctrl+O` should go back to the
task he just linked. It goes to line 868, a task he closed earlier.

There are two causes. I reproduced both with the real plugin classes:

1. **The link never records where the task went.** `taskSettle.applyToEditor` leaves the
   cursor on its physical line and returns the task's new line as `jumpTarget`. The
   contract (`docs/develop/task-settle.md`, "Cursor stay and jump") says the consumer
   records that target once. Task Status Cycler and Bob Navigation Hotkeys do. Block ID
   Prompt's `applySettledGestureToEditor` keeps only `result.applied` and drops it. In
   the recording the next row also slid up into the cursor's line, so the walk landing
   recorded nothing either, and `Ctrl+O` fell through to an old entry.
2. **The walk records the wrong starting point.** When an answer advances the walk, the
   landing's jump origin is the live cursor. After a settle that is the old physical
   line, which now holds an unrelated row. So fixing only cause 1 would work in the
   recording but not when the next row is on another line or in another note: the first
   `Ctrl+O` would land on that unrelated row. `Ctrl+Enter` closes already do this today.

## What Bryan will see

The first `Ctrl+O` after `Ctrl+Shift+Enter` lands on the linked task:

| Case                                               | First `Ctrl+O` today        | After                    |
| -------------------------------------------------- | --------------------------- | ------------------------ |
| Next row slides into the same line (the recording) | an old, unrelated jump      | the linked task          |
| Next row is on another line or in another note     | the row now in the old spot | the linked task          |
| Linked outside the walk                            | an old, unrelated jump      | the linked task          |
| Inbox task linked and moved to another note        | an old jump or an inbox row | the task in its new note |
| `Ctrl+Enter` close, next row on another line       | the row now in the old spot | the closed task          |

The last row comes from the same shared code. It matches
`decisions:answering-advances-the-walk`: "Every walk landing records a `<C-o>` jump back
to the answered row."

Unchanged: where the cursor sits after a link, where the walk lands, all toasts,
`Ctrl+I`, and a `]s` pressed by hand (it still returns to where it was pressed).
`Ctrl+Shift+M` still follows the moved task and parks the walk. `Ctrl+O` then returns to
the source note (`decisions:task-move-never-advances-the-walk`). A pinned successor
still parks the walk (`decisions:successor-jump-parks-the-walk`).

## Changes

### 1. Block ID Prompt: record the linked task's new location

- `src/141-plugin-target-settle.js`: let `applySettledGestureToEditor` take an optional
  callback that receives the applied settle result. Keep its boolean return. Add helpers
  that call the nav plugin's `api.recordJump(from, to)` with the moved task as `from`
  and the stay cursor as `to`. Both need zero-based `{ path, line, ch }`. Add the source
  path to `cursor`, which only has `line` and `ch`. Skip this settle jump when either
  `jumpTarget` or `cursor` is missing. Feature-detect the method and isolate callback
  errors so a successful write never falls through to a second edit.
- `src/140-plugin-target-plans-and-rewrites.js`: `applyTargetTaskPlan` accepts the
  callback in `options` and passes it only on the branch that writes `source.editor`. A
  settle in a background pane must not record a jump, because the cursor is not there.
- `src/120-plugin-pomodoro-links.js`, `applyPomodoroTaskLink`: pass the callback on the
  two writes that carry the task (the same-note write and the task-note write), never on
  the separate daily-note write. Record straight after the task write unless the gate
  says `move`. Then hold the settle jump for this attempt. If the daily write fails,
  record that pending jump once before returning the partial failure. This path never
  reaches `finishPomodoroLinkWithInboxRoute`. Refusals before a write record nothing.
- For a `move` gate only, `finishPomodoroLinkWithInboxRoute` in
  `src/124-plugin-pomodoro-inbox-route.js` records once before continuing the walk. On a
  successful move, discard the inbox jump and use `destinationAnchor.line - 1` in the
  destination note as `from`. Read `to` from `source.editor.getCursor()` in the inbox
  **after** the move, which can shift the cursor again. This works even for an
  already-Next task with only a daily write and no settle jump. On a failed or skipped
  move, record only a pending inbox jump, if any.

### 2. Bob Navigation Hotkeys: start the walk's jump at the answered task

- `src/255-inbox-route.js`: `inboxRoute.commit` also returns the `destinationAnchor`
  that `commitInboxRoute` already computes (`{ path, line, blockId, text }`, `line`
  one-based). This is additive, so the namespace stays v1. An older nav without it
  records no routed jump.
- New `src/536d-plugin-review-answer-jump.js` mixin (add it to `src/fragments.json` and
  `src/690-install-plugin-mixins.js`):
  - Hook the existing `recordJump` in `src/620-plugin-dash-and-vim-jumps.js` to remember
    `{ from, to }` with the current `reviewGestureSeq` only on success. The mixin
    installer rejects duplicate methods.
  - `reviewAnswerJumpOrigin(seq)` returns that `from`, carrying `to` as `stay`, only
    when the supplied sequence matches and the live cursor is still on the `to` note and
    line. Otherwise it returns null. The sequence check keeps a jump recorded before
    this answer from being used.
- `src/536-plugin-review-advance.js`: `continueReviewWalkAfter` passes `origin.seq` and
  the pre-write row (`origin.path`, `origin.line`) to `advanceReviewWalkAfterAnswer`.
  Both landing calls there use the helper's origin and fall back to the live cursor,
  including for callers without a sequence.
- `src/535-plugin-review-checklist-walk.js`: write the PRE regression below first.
  PRE/POST completion clears the remembered jump before closing the row, then uses the
  same helper with today's literal origin as the fallback. Keep the pinned follow branch
  first and the PRE crossing rules intact (`decisions:ctrl-enter-leaves-pre`).
- `src/090-local-task-ids.js` and `src/630-plugin-vim-link-and-leaves.js`: the jump
  context carries `stay` and the answered row's pre-write location. At the current
  history tip, collapse the exact `origin → stay` pair into `origin → landing`. If the
  immediately preceding entry is this answer's original walk landing, remove that stale
  entry too. Otherwise the second `Ctrl+O` still visits the old line. Keep earlier
  history, update the index and release discarded bookmarks. Do this only when recording
  the landing, after the token and active-path checks, so a failed landing keeps history
  intact.

- Start the noted jump as null in `src/490-plugin-lifecycle.js`. Export the new history
  helper for unit tests from its own `src/766-review-answer-jump-exports.js`, like the
  other numbered export fragments. List it in `src/fragments.json` too. `700-exports.js`
  is already at 1000 lines.

Four more fragments are within about 12 lines of the build's 1000-line cap (`120-`,
`536-`, `620-`, `630-`). Keep new logic in `141-`, `124-`, `536d-` and `090-`.

### 3. Docs, versions, build

- `docs/block-id-prompt.md`: in the linking section, say that `Ctrl+O` returns to the
  linked task, including in its new note after a routed link.
- `docs/bob-navigation-hotkeys.md`, "Immediate task settling": say that after an answer
  advances the walk, `Ctrl+O` returns to the answered task's new location.
- `docs/develop/plugin-apis.md`: document `destinationAnchor` on `inboxRoute.commit`.
- Patch-bump both plugin manifests. Run `npm run build` and `npm run docs:gen`, and
  never hand-edit `main.js`.

## Tests

Add `scripts/test-link-today-jump-back.cjs` and list it in `test:unit` in
`package.json`. It drives the real Block ID Prompt, Navigation Hotkeys and Ledger Tools
`taskSettle` together, reusing `navigation-review-gestures-harness.cjs`,
`block-id-prompt-harness.cjs` and `ledger-tools-harness.cjs`. Seed an older jump first,
as in the recording. After each gesture, call `traverseVimJumpHistory(-1, 1, …)` and
assert the note and block ID under the cursor:

- the recording: new block ID, next row slides into the same line;
- next row on another line, and next row in another note;
- a link outside the walk;
- an inbox link through the real `api.inboxRoute.commit` with a shifted source cursor,
  checking the rewritten daily link and the block ID in the destination after `Ctrl+O`.
- a `Ctrl+Enter` close whose next row is on another line, and a PRE close likewise. Use
  `task-status-cycler-harness.cjs` and register nav's API for the cycler. For PRE, use
  `claimReviewWalkCompletion` as in `test-navigation-morning-review-settle.cjs`. Keep
  the NEW task in the note but leave NEW and PROJECTS out of the queue so the walk
  advances to PENDING, away from both the old line and the closed task.
- after a real `]s` landing and answer, the second `Ctrl+O` reaches the prior jump and
  two `Ctrl+I` presses return through the answered task to the next row.
- an answer that does not move its task, right after a status cycle that did: `Ctrl+O`
  returns to the answered row, not the cycled task.

Extend the existing files:

- `test-block-id-prompt-target-settle.cjs`: one `recordJump` per moved task for
  same-note and separate-note links. A background editor, a missing `jumpTarget`, a
  missing or old nav, or a throwing `recordJump` adds no jump. The link itself still
  succeeds exactly once.
- `test-block-id-prompt-pomodoro-link-runtime.cjs`: a routed success records the
  destination even without a task write. A failed move or a failed daily write after
  regrouping records the settled inbox task exactly once. The daily failure never calls
  commit or advances the walk. Cancel and no-op paths add no jump.
- `test-navigation-jump-history.cjs`: only collapse the exact pair at the current tip
  and preserve any unrelated preceding entry.
- `test-navigation-inbox-route.cjs`: `destinationAnchor` passes through on success.

## Finish

1. In `bob-plugins`, run `npm ci`, `npm test`, `npm run validate` and
   `npm run docs:check`. Use `/sase_monitor` for long runs.
2. Run `bob plugins sync`. If it refuses, follow that repo's `AGENTS.md`; never pass
   `-F`.
3. Record the return on `bob-cli-15v` with `sase bead return` (outcome `done`, the
   commit SHA as evidence). Suggested check for Bryan: reload Obsidian, press `]s`, link
   the row with `Ctrl+Shift+Enter`, then press `Ctrl+O`; the cursor lands on the linked
   task.
4. Close the bead with `sase bead close bob-cli-15v --note "<what you verified>"`.

## Evidence

Review reproduced the PRE failure on unmodified code. The closed chore moved from line 6
to 22 and the walk landed on line 17. History ended in `6 → 22 → 6 → 17`, so `Ctrl+O`
returned to line 6. A real inbox commit also shifted the cursor from line 7 to 6 and
returned the destination internally, but the public API omitted it.

I prototyped this design in a scratch copy. Every case in the table returned to the
right task on the first `Ctrl+O`. The routed move itself was mocked, so the real
`inboxRoute.commit` path still needs its test. The 58 existing test files around these
paths ran with 0 failures. The full suite, `npm run validate`, the docs check,
`bob plugins sync` and a real Obsidian session have not been run, and the new tests
above are not written yet.
