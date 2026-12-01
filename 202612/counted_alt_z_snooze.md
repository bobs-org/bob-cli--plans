---
tier: tale
title: Counted N<Alt+Z> snoozes several tasks at once
goal:
  N<Alt+Z> snoozes the cursor's task or Task Link plus the next N targets to one
  same-day time in one card and one undoable commit.
size: medium
decisions:
  ineligible_targets:
    ask: Should a counted Alt+Z skip ineligible targets and still snooze the rest?
    choices:
      skip:
        Snooze the eligible targets; the card and notice list each skipped one with its
        reason
      refuse: Any ineligible target refuses the whole gesture and nothing is written
    default: skip
    why:
      Counted Alt+F already skips what it can't handle; Pomodoro link lists often hold
      Blocked rows
    answer: skip
  task_card_parity:
    ask:
      Should the Task Card `z` row also snooze every target of a counted or Task Link
      batch session?
    choices:
      parity:
        "`z` on a multi-target Task Card opens the same batch card; the single-task
        refusal goes away"
      alt_z_only: Only N<Alt+Z> batches; the Task Card keeps its single-task refusal
    default: parity
    why:
      Docs promise `z` opens the same card as Alt+Z; the batch runtime makes parity
      small
    answer: parity
proposed_by: bbugyi200.athena.1ih
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-01 09:24:35
status: wip
---

# Counted `N<Alt+Z>`: snooze several tasks at once

## Goal

In Obsidian's Vim normal mode, `N<Alt+Z>` should snooze the task or Task Link under the
cursor **plus the next N targets** to one time later today. The gesture uses one Snooze
Card, one time entry, one Enter, and one guarded, undoable commit. Without a count,
`Alt+Z` works exactly as it does today.

Source: the `^alt-z-work-with-count` task in `bob.md` (“Make `<alt+z>` work with
count!”). Its screencast shows the current single-target flow. With the cursor on the
`dev#^finish-roost` Task Link under the open BUILD Pomodoro, Bryan presses `Alt+Z`. The
card shows `⏰ Snooze "Finish roost!"` and the footer
`leaves BUILD · at 09:45 · in 34m · TODAY 8/13 now, 9/13 after`. He types `0945` and
presses Enter, the link moves into `## Snoozed`, and the notice reads
`Snoozed until 09:45`. Today a typed count is ignored.

## Governing decisions

- `decisions:answering-advances-the-walk`: one answer advances the walk at most once. A
  counted snooze is one gesture, so it gets at most one review-walk advance. It uses the
  same `advanceReview` path the single card already uses, and only when that path would
  advance.
- `decisions:task-lanes-are-sticky`: the lane rules for each target are unchanged. A
  Ready task is raised to Next and freshness-stamped, as in a single snooze, and Next or
  In Progress tasks keep their lanes.
- `decisions:bob-cli-releases-ride-a-daily-train`: the bob-cli change is documentation
  only. Never edit `Cargo.toml` versions or `CHANGELOG.md`.

## Where things live today (bob-plugins → `plugins/bob-navigation-hotkeys/src/`)

Open bob-plugins with `/sase_repo` and read its `AGENTS.md` first. Edit only the `src/`
fragments. Run `npm run build` and never hand-edit `main.js`. Each hand-edited fragment
must stay at or below 1000 lines. New fragments go into `src/fragments.json` in load
order.

- **Entry points** (`745-snooze-card-commands.js`):
  - `registerSnoozeTaskCommand` registers the `snooze-task` command (Alt+Z default, with
    collision-safe handling). Its `editorCallback` calls
    `openSnoozeCardCommon(plugin, editor, view, null)`.
  - `registerSnoozeAltZFallback` adds a capture-phase `keydown` handler on the document.
    It calls the same function and stops propagation.
  - Neither route reads the Vim count.
  - `snoozeTaskCardSource` refuses Task Card sessions with more than one target
    (`multi_task`).
- **Task Card row** (`310-task-card-previews.js`): `snoozeAvailable` requires
  `session.targetCount === 1`.
- **Resolution**:
  - `resolveSnoozeAtCursor` (`686-snooze-runtime-commit.js`) wraps the pure
    `resolveSnoozeCursorTarget` (`683-snooze-runtime-resolve.js`).
  - Kinds are `definition | live-link | woken-link | history-link | snoozed-row`.
  - Refusal copy is in `SNOOZE_RUNTIME_REFUSAL_MESSAGES`.
  - `resolveSnoozeAtCursor` already accepts `{sourcePath, cursorLine}` overrides.
- **Planner**: the pure `snoozeMutationPlanner.plan` (`738-snooze-mutation-planner.js`)
  plans one task:
  - Ready → Next promotion and the freshness stamp, through block-id-prompt
    `api.snoozePlanning.planTargetTaskUpdate`.
  - Consuming live Pomodoro links together with their notes.
  - An upsert into the Snoozed section. Rows sort by time, then by link text.
  - It takes `task.line` (1-based) and the task note's `contents`.
- **Commit**:
  - `runSnoozeCommit` (686) checks the day, plans, and then calls
    `commitSnoozePlans(plans)`.
  - `commitSnoozePlans` already accepts any list of `{path, preimage, postimage}`. It
    checks every preimage before writing and rolls back earlier writes when a later
    write fails.
  - `snoozeRuntimeInFlight` is the reentry lock.
- **Card**:
  - The modal is `SnoozeCardModal` (`744-snooze-card-modal.js`), backed by the pure
    model in `743-snooze-card-model.js`: `rankSnoozeSuggestions`,
    `buildSnoozeCardFooter`, `snoozeCardForecastCounts`, and `resolveSnoozeCardKey`.
  - Facts come from `getSnoozeCardFacts` (686).
- **Count conventions to reuse**:
  - Across Bob keymaps, a count N means the cursor target plus the next N targets. This
    holds for Alt+F, Ctrl+Shift+P, Ctrl+Shift+M, and Ctrl+Shift+T.
  - Consume the count the way `withPendingTaskMoveCount` does
    (`615-plugin-counted-task-move.js`): `isVimNormalModeEditor`, then
    `resolveVimCodeMirror` and `getPendingVimRepeat(cm)`, then
    `resetPendingVimInputState(cm, reason)`.
  - Discover targets with the helpers in `220-property-targets.js`:
    - `discoverCountedObsidianTaskTargets(content, line, N)` finds the next N real
      `#task` checkboxes in document order.
    - `discoverLinkPickerTargets(content, line, N)` finds the next N dedicated Task Link
      siblings at the same indent under the same parent. It clamps at the end of that
      parent, which is the Pomodoro entry for ledger links.
- **Docs that currently promise single-task only**:
  - bob-plugins `docs/bob-navigation-hotkeys.md`, section “Snooze task (Alt+Z)”: “…or
    multiple-task uses refuse”.
  - bob-plugins `docs/task-card.md`: the `z` row of the key table and the “## Snooze”
    section.
  - bob-cli `docs/snooze.md`, section “Obsidian gestures”: “The card takes one task only
    and refuses counted or multi-target use”.

## Behavior contract

1. **Count consumption.**
   - In Vim normal mode, both Alt+Z routes read the pending count before Vim handles the
     chord: the command `editorCallback` and the capture-phase DOM fallback.
   - After reading the count, call `resetPendingVimInputState(cm, "counted-snooze")` and
     pass `additionalCount = N`.
   - Use one shared helper, `withPendingSnoozeCount(editor, view)`, so the count is
     consumed once whichever route fires first.
   - With no count, the existing single-target flow is unchanged, byte for byte.
2. **Target discovery.**
   - On a `#task` line, use `discoverCountedObsidianTaskTargets`.
   - On a dedicated Task Link (live, woken, or struck history), use
     `discoverLinkPickerTargets`.
   - On a Snoozed row, a counted press refuses with “Counted snooze starts on a task or
     Task Link” and writes nothing.
   - On anything else, show the existing single-target refusal.
   - A count larger than the number of available targets clamps silently, as other
     counted keys do.
3. **Per-target resolution is the single path.**
   - Resolve each discovered line with `resolveSnoozeAtCursor`, using `cursorLine` and
     `sourcePath` overrides against the same captured editor text.
   - Identity mapping, eligibility, history-link handling, and ambiguity refusals are
     therefore identical to a single Alt+Z on that line.
   - If two targets resolve to the same task identity, handle it once and keep the first
     in document order.
4. **Ineligible targets**, per DECISION `ineligible_targets`:

   > [!decision] ineligible_targets = skip Targets that resolve to a refusal are
   > skipped: blocked, done, cancelled, event_task, not_task, ambiguous_target,
   > needs_naming, or prose_mention. The card lists each one as skipped with its refusal
   > reason. In a batch, `needs_naming` never opens the block-ID prompt. When no target
   > is eligible, show the first target's refusal as a Notice and open no card.

   > [!decision] ineligible_targets = refuse Any refused target refuses the whole
   > gesture before the card opens. The Notice names the first one:
   > `<title>: <reason>; no tasks were snoozed`.

5. **Single collapse.** When a count leaves exactly one eligible target and none were
   skipped, open today's single-task card unchanged.
6. **Batch card.** Reuse `SnoozeCardModal` in a batch mode (`options.batch`).
   - Title `⏰ Snooze N tasks`, with `aria-label` `Snooze N tasks`.
   - Below the header, a compact list of target titles: the first 5, then `+K more`.
   - In skip mode, add a muted `skips <title> · <reason>` line for each skipped target.
   - The input, ranked suggestions, keys (Ctrl+N/P, Tab, Enter), close aliases (Esc, q,
     Ctrl+[), and 30-second refresh timer are unchanged. Batch mode has no snoozed-row
     actions: no Wake now and no Unsnooze.
   - Footer, through `buildSnoozeCardFooter`:
     - `leaves <Pomodoro>` appears only when every live-link target leaves the same
       Pomodoro entry.
     - `wakes into <X>` appears only when every target shares one destination.
     - `at HH:MM · in …` stays as it is today.
     - The `TODAY` counts come from the batch's daily postimage. `now` is the
       post-snooze count. `after` is `now` plus the number of on-clock targets not
       already counted.
     - Generalize `snoozeCardForecastCounts` to take a list of identities with a
       per-target on-clock flag.
     - Omit `after` whenever any target's clock is unknown. Never invent counts.
7. **Commit: one atomic gesture.**
   - Add a pure batch planner that chains `snoozeMutationPlanner.plan` over the eligible
     targets in document order. It passes along each path's latest postimage, for the
     daily note and for every task note.
   - Before each step, find the task's line again by its unique `^block` in the current
     postimage. Lines shift when links are consumed, rows are inserted, or a task lives
     in the daily note.
   - A missing or duplicated block, or any planner refusal, refuses the whole batch and
     names that target. Nothing is written.
   - The output is one `{path, preimage: original, postimage: final}` for each touched
     path. **Invariant:** the batch postimages equal the result of applying the
     single-target plans one after another.
   - Commit through one `commitSnoozePlans` call, under the same `snoozeRuntimeInFlight`
     lock and the same day-changed and stale checks as `runSnoozeCommit`.
   - The daily note's whole batch undoes with one Ctrl+Z. Cross-note task edits undo per
     editor, as today.
   - On success:
     - Call `refreshSnoozeRuntimeConsumers` once.
     - Show one Notice: `⏰ Snoozed N tasks until HH:MM`, plus ` · skipped K` in skip
       mode.
     - Advance the review walk at most once, through the same `advanceReview` option the
       single card passes.
   - Per target, everything else stays the same:
     - Ready → Next with a freshness stamp.
     - A live link and its notes move into that task's own Snoozed row.
     - A closed Pomodoro's history link stays untouched.
     - A woken task's struck row is replaced.
8. **Task Card**, per DECISION `task_card_parity`:

   > [!decision] task_card_parity = parity `snoozeTaskCardSource` returns a batch source
   > for an explicit task session and for a Task Link session with more than one target.
   > It records each target's line, raw line, and (for links) resolved identity, and
   > rechecks them for staleness exactly like the single source. The card opens in batch
   > mode. In `310-task-card-previews.js`, the `snooze` row is enabled for
   > `session.valid && targetCount >= 1`. When `targetCount > 1`, its detail reads
   > `Snooze N tasks for later today`. Update the existing `multi_task` Task Card
   > expectations in `scripts/test-navigation-snooze-card.cjs`.

   > [!decision] task_card_parity = alt_z_only The Task Card keeps its single-task
   > refusal and its copy. Only `N<Alt+Z>` reaches batch mode.

9. **Non-goals.**
   - Visual-mode selections.
   - Counted retime, unsnooze, or wake of Snoozed rows.
   - Any bob-cli code or CLI change: `bob snooze add` stays single-target.
   - Any bob-ledger-tools API change.
   - Bob Mac Capture.

## Implementation steps (bob-plugins, `plugins/bob-navigation-hotkeys`)

1. **Pure batch planner.** Add `src/738a-snooze-mutation-batch.js`, registered right
   after `738-snooze-mutation-planner.js`.
   - Export `snoozeMutationPlanBatch(input)` through `module.exports.helpers`.
   - Input: the shared request fields (`when`, `clock`, `dailyPath`, `day`,
     `freshDateText`, `stampLine`, `planTargetTaskUpdate`, `identities`), plus
     `targets[]`. Each target carries its task facts and its note's original contents.
   - Output: `{ok, plans, operations, refusal, failedTarget}`.
2. **Batch runtime.** Add `src/686a-snooze-runtime-batch.js`, registered after 686 and
   before `690-install-plugin-mixins.js`. Either extend
   `BobNavigationHotkeysSnoozeRuntimeMixin.prototype` or add a new mixin to 690's list.
   Methods:
   - `resolveSnoozeBatchAtCursor(editor, {sourcePath, sourceContents, cursorLine, additionalCount, explicitTargets})`.
     It returns a frozen batch:
     `{ok, kind: "batch", targets[], skipped[], sourcePath, departure}`. It can also
     return a refusal, or a single resolution when the batch collapses.
   - `getSnoozeBatchCardFacts(batch)`. Reuse `getSnoozeCardFacts` for clock, zone,
     events, and plan counts, and supply a batch `previewCounts(when)` from the batch
     planner's daily postimage.
   - `runSnoozeBatchCommit(batch, run)`. It mirrors `runSnoozeCommit`: in-flight lock,
     day check, reading the daily and task notes, the batch planner, one
     `commitSnoozePlans` call, a refresh, and at most one advance.
3. **Card model.** Add the batch helpers to `743-snooze-card-model.js`, or to a new
   `743a-…` fragment if 743 would grow too large:
   - title and list copy, with the `+K more` overflow,
   - skipped-line copy,
   - success-notice copy,
   - the generalized multi-identity `snoozeCardForecastCounts`, keeping single-identity
     callers working.
4. **Modal.** In `744-snooze-card-modal.js`, add batch mode (`options.batch`).
   - The header, list, and footer render from the batch helpers.
   - `confirmSelection` calls `runSnoozeBatchCommit` in batch mode.
   - The repeated-Enter guard and close behavior are unchanged.
5. **Entry points.** In `745-snooze-card-commands.js`:
   - Add `withPendingSnoozeCount(editor, view)`.
   - Call it from the `snooze-task` `editorCallback` and from the
     `registerSnoozeAltZFallback` handler, before `openSnoozeCardCommon`.
   - Give `openSnoozeCardCommon` an `{additionalCount}` option that routes to the batch
     resolver when it is greater than 0.
   - Apply the Task Card change per DECISION `task_card_parity`, including
     `310-task-card-previews.js`.
6. **Version and generated files.**
   - Bump `plugins/bob-navigation-hotkeys/manifest.json` to its next minor version
     (feature).
   - Run `npm run build` and `npm run docs:gen`.

## Docs

- bob-plugins `docs/bob-navigation-hotkeys.md`, “Snooze task (Alt+Z)”: replace “or
  multiple-task uses refuse” with the counted contract:
  - `N<Alt+Z>` takes the target plus the next N tasks or sibling Task Links;
  - skipped targets, or a whole-batch refusal, per the decision;
  - a counted press on a Snoozed row refuses;
  - one card, one undo for the daily note, at most one walk advance.
- bob-plugins `docs/task-card.md`: the `z` row of the key table and “## Snooze”, per
  `task_card_parity`.
- bob-cli `docs/snooze.md`, “Obsidian gestures”: replace the single-task sentence with
  the counted contract. Leave `docs/guides/snooze-task-for-later-today.md` unchanged;
  none of its steps becomes incorrect. `docs/reference/plugins/` is a gitignored mount
  of the bob-plugins docs, so do not edit it.

## Tests

New `scripts/*.cjs` unit files must be added to the `test:unit` list in `package.json`.

- **Vim count**, in `scripts/test-navigation-hotkeys-vim-counts.cjs` or the snooze card
  test:
  - The `editorCallback` and the DOM fallback each read and reset a pending count
    exactly once.
  - Without a count, the single-target path is unchanged.
  - Insert mode ignores counts.
- **Batch resolution:**
  - a task-line batch;
  - a Task Link batch clamped at the end of its Pomodoro entry;
  - identity dedupe;
  - the counted Snoozed-row refusal;
  - mixed eligibility under both decision branches;
  - `needs_naming` in a batch never opens the block-ID prompt;
  - collapse to the single card.
- **Batch planner:**
  - equals sequential single plans for two tasks in the same note, tasks in different
    notes, and a task defined in the daily note;
  - Ready promotion twice in one note (line relocation);
  - a history-link target leaves the closed Pomodoro untouched;
  - one failing target refuses the batch;
  - CRLF input.
- **Runtime commit:**
  - one `commitSnoozePlans` call across three paths;
  - a stale preimage refuses before any write;
  - a failed second write rolls back;
  - the in-flight lock refuses reentry;
  - exactly one review advance.
- **Card:**
  - title, list, `+K more`, and skipped copy;
  - footer `TODAY` counts from the batch postimage, with `after` omitted when a clock is
    unknown;
  - success notice copy;
  - no snoozed-row actions in batch mode;
  - Task Card row availability per decision.
- **Real Obsidian e2e**, in `scripts/obsidian-snooze-card-e2e.cjs`. Add a required
  `counted-alt-z-snoozes-batch` assertion (and, under parity,
  `task-card-counted-z-opens-batch`):
  1. Enable `vimMode` in the scratch vault, as other e2e scripts do with
     `app.vault.setConfig('vimMode', true)`.
  2. Put the cursor on a Pomodoro Task Link that has at least two sibling links, one of
     them Blocked.
  3. Type `2`, then send a real Alt+Z keypress.
  4. Assert the batch title and the skipped line.
  5. Press Enter.
  6. Assert the daily note bytes: the eligible links and their notes moved into sorted
     Snoozed rows, and the Blocked link is untouched.
  7. Assert that one Ctrl+Z restores the daily note.

  Run it with `xvfb-run -a node scripts/obsidian-snooze-card-e2e.cjs`.

## Validation and deploy

- bob-plugins: run `npm run build`, `npm test`, `npm run validate`,
  `npm run docs:check`, and the snooze-card e2e above. Then run `bob plugins sync`. If
  sync refuses, follow the protocol in bob-plugins `AGENTS.md` and never pass `-F` on
  your own.
- bob-cli: run `just docs-check`.

## Acceptance criteria

- `2<Alt+Z>` on the first of three sibling Task Links under an open Pomodoro opens
  `⏰ Snooze 3 tasks`. Typing `0945` and pressing Enter moves all three links, with
  their notes, into `## Snoozed` as `**0945**` rows. A Ready target is now Next with
  today's freshness stamp. The Notice reads `⏰ Snoozed 3 tasks until 09:45`, and one
  Ctrl+Z restores the daily note.
- `Alt+Z` without a count behaves and writes exactly as before.
- Ineligible targets and the Task Card follow the chosen DECISION branches. A failed or
  stale batch writes nothing.
- All bob-plugins tests and the e2e pass, the plugin is synced to the vault, and the
  bob-plugins and bob-cli docs both describe the counted gesture.
