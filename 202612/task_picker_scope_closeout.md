---
tier: tale
title: Finish the Open / Closed picker contract and land epic bob-cli-11y
goal: "Every eligible task picker matches the Task picker scope contract in copy and
  click targets, and epic bob-cli-11y is closed.

  "
size: small
proposed_by: bbugyi200.apollo.bob-cli-11y.land
proposed_with: claude/opus
bead: bob-cli-11y
create_time: 2026-12-22 01:28:10
status: done
---

- **PARENT:**
  [202612/task_picker_closed_scope.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_picker_closed_scope.md)
- **BEAD:**
  [bob-cli-11y](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-11y/README.md)

# Plan: Finish the Open / Closed picker contract and land epic bob-cli-11y

The land agent for epic `bob-cli-11y` checked all eight phases against the code. The
work is complete except for the four small gaps below, which the epic itself left. The
contract is `docs/capture.md#task-picker-scope` and
`plan:202612/task_picker_closed_scope.md`.

Governing decisions: `decisions:task-pickers-toggle-closed-with-cmd-x` (the scope
contract; do not edit it) and `decisions:mac-capture-is-a-thin-client` (Mac changes here
are display copy only).

Already done, do not repeat: the follow-up triage (recorded in the epic's notes), and
the bob-cli change that keeps draft tasks out of Closed lists. No bob-cli source change
is needed.

Open `bob-plugins` and `bob-mac-capture` with `/sase_repo` and read each `AGENTS.md`
before editing.

## 1. bob-plugins: Linked from Closed miss copy

Files: `plugins/bob-navigation-hotkeys/src/305-relation-stage-copy.js` and
`304-relation-stage-view.js`.

- `relationStageEmptyCopy` has no Linked-from case. Pass it the direction. When the
  direction is `from` and the scope is Closed, return
  `No editable closed tasks match “q” · archived tasks are read-only (~ flips to Links To)`
  with no toggle label, whatever the other scope holds. With an empty filter, drop
  ` match “q”`. All other cases keep today's text.
- `planLinkedFromStageView` adds the zero-match row only when CURRENT is empty
  (`ordered.length === 0 && out.length === 0`). Use `ordered.length === 0`, as
  `planRelationStageView` does.
- Extend `scripts/test-navigation-relation-stage-render.cjs`: the Closed miss with and
  without a filter, a miss while CURRENT has rows, and an unchanged Linked-from Open
  miss.

## 2. bob-plugins: `((` modal click targets and announcement

Files: `plugins/block-id-prompt/src/087-task-wikilink-picker-modal.js`,
`088a-task-wikilink-scope-view.js`, `089-task-wikilink-picker-pomodoro-view.js`, and
`styles.css`.

- The `✓ Closed` pill is a plain `div`, and the footer `⌘X` hint has no handler. The
  contract makes both click targets. Make the pill a `button`, and make only the scope
  hint clickable. Both prevent default on `mousedown`, so the filter keeps focus, and
  call `toggleScope()` on click. Follow `ensureRelationStageScopePill` and the
  `relation-scope-toggle` hint in bob-navigation-hotkeys. Pomodoro `((` shows neither.
- `toggleScope()` announces the size of the whole scope even when a filter is typed.
  Announce the number of matching rows instead: `Showing closed tasks, N matches`.
- Extend `scripts/test-block-id-prompt-task-wikilink-picker-runtime.cjs`: pill click,
  hint click, focus kept, and the filtered count.

## 3. bob-mac-capture: Closed wording

Files: `Sources/CaptureCore/DependencyPickerPresentation.swift` and
`WikilinkTaskPickerPresentation.swift`.

- In Closed scope with an empty filter, `((`, `~`, and `~~` still head the list
  **Completed history** (`~` and `~~` add `Non-blocking`). `/` shows one untitled
  section because the capsule already says Closed. Do the same for these three: when
  `includesClosedTasks` is true, return one section with id `closed`, kind `.matches`,
  an empty title, and rows in Bob's order.
- Mixed lists from an older Bob keep their last section, renamed **Closed history**. `&`
  keeps its `Non-blocking` subtitle.
- Change the row summaries `Completed history` and
  `Completed history — selecting never blocks` to `Closed history` and
  `Closed history — selecting never blocks`. Update the doc comments that name the old
  title.
- Leave Bob's own `Completed tasks never block` reason and the wire value
  `group: "completed"` alone.
- Update the two presentation test files, adding a Closed-scope section test for `((`
  and for `~`.

## 4. Docs

- bob-plugins `docs/task-relations.md`: state the Linked from Closed miss copy where it
  describes misses. Add to `docs/block-id-prompt.md` only if it does not already say the
  pill and hint are clickable.
- bob-mac-capture `docs/relationship-pickers.md`: rename **Completed history** to
  **Closed history** in the older-Bob sentence.
- Keep `docs/bob-navigation-hotkeys.md` (5,984 words) and `docs/bob-ledger-tools.md`
  (5,986) under their 6,000-word cap.

## 5. Verify

Run independent gates at the same time where they do not share a build.

- bob-plugins: `npm ci`, `npm run build`, `npm test`, `npm run validate`,
  `npm run docs:check`, then `bob plugins sync`. On apollo, `bob-navigation-hotkeys`,
  `bob-ledger-tools`, and `task-status-cycler` were deployed from other checkouts'
  uncommitted builds, so sync may refuse. Follow "When sync refuses an overwrite" in
  `docs/develop/deployment.md` and never pass `-F` on your own.
- bob-mac-capture: `just docs-check`, and `just portable-check` on athena if this host
  has no Swift. If any `Sources/BobMacCapture*` or `Tests/BobMacCapture*` file changed,
  also compile a scratch copy on the Mac as `AGENTS.md` describes. Run
  `Scripts/macos-ci-check` through `/sase_monitor` and get a green result for the final
  tree.
- One known flake is tracked as `bob-cli-12h`: `SaseLspStoreTests`
  `testFenceReindentsAMultilineInsertWithTheStructuralPrefix`. Rerun if it is the only
  failure.

## 6. Close out epic bob-cli-11y (final step)

Do this in the same turn as the final code. Do not wait for this work's own commit,
push, or CI run; the pre-landing `Scripts/macos-ci-check` result on the identical tree
is the Mac evidence.

1. Run `sase bead epic-symbols bob-cli-11y`. The land agent found no entries. If any
   appear, resolve the symbol, or re-key it only when a still-open later bead needs it.
2. Run `sase bead read bob-cli-11y -r "Confirm nothing new before closing"` and handle
   any note added since the land agent's triage note.
3. Close with
   `sase bead close bob-cli-11y --note "<gates run here, plus: all 8 phases verified against code; draft rows kept out of Closed in bob-cli; follow-ups triaged in the epic notes>"`.
   Never use `--force` to make the close succeed.
4. Run `just symvision` if the recipe exists. bob-cli had none at planning time.
5. Set `status: done` in the frontmatter of `202612/task_picker_closed_scope.md` in the
   plans sidecar (the PLAN path that `sase bead read bob-cli-11y` shows).

The epic has no `parent_bead`, so nothing further needs closing.
