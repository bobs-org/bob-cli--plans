---
tier: tale
title: Ctrl+Enter closes Blocked tasks
goal:
  One Ctrl+Enter closes any Blocked task line in Obsidian, the same explicit close
  capture `!` performs.
size: medium
proposed_by: bbugyi200.athena.1lp
proposed_with: claude/opus
create_time: 2026-12-09 13:23:34
status: wip
---

# Plan: Ctrl+Enter closes Blocked `[?]` tasks (prioritized and dependency-blocked)

Vault task: `^fix-ctrl-enter` in `bob.md` — "Fix `<ctrl+enter>` keymap for prioritized
(and blocked) tasks!".

## Problem

In Obsidian, Ctrl+Enter on a Blocked `[?]` task line does nothing. That covers both
kinds of Blocked task Bryan hits every day:

- **Prioritized** tasks: a P-level priority roll (`P0 → P1 · in 6 (3–8) days`) writes a
  future `[scheduled::]` date, so `bob task-status-hooks` derives `[?]`.
- **Dependency-blocked** tasks: an open target on the `⛓️ **DEPENDS ON:**` line, or
  `#prj_is_blocked` inherited from a blocked `^prj`.

Bryan's screen recording (`vid/20261209_131146.mp4`, attached to the task) shows the
workaround. Ctrl+Enter twice on a `[?]` row does nothing and shows no notice. Alt+] then
unblocks it by hand: the status becomes `[ ]`, the date is retired, and a
`🔓 unblocked by hand` Schedule Log entry is written. Only then does Ctrl+Enter complete
it. So closing a Blocked task takes two gestures and leaves junk in the Schedule Log.

### Root cause (bob-plugins, `plugins/task-status-cycler`)

Both Ctrl+Enter entry points gate on the shared open/done predicate, which leaves out
`?`:

- `src/010-core.js`: `OPEN_DONE_TASK_SYMBOLS = [" ", "*", "/", "x"]` and
  `CLOSABLE_TASK_SYMBOLS = [" ", "*", "/"]`. The comment on
  `COMPLETE_AT_CURSOR_OPEN_SYMBOLS` says `[?]` is a status "which Ctrl+Enter still
  refuses".
- `src/140-plugin-vim.js` `handleVimTaskToggleOpenDoneAfterBank` (the real `<C-CR>` /
  `<C-Enter>` Vim mapping) and `src/160-plugin-completion.js`
  `handleToggleOpenDoneAfterBank` (the `toggle-task-open-done` command) both check
  `this.isOpenDoneTaskStatus(taskStatus)`. A `[?]` line fails that check, so it falls
  through to `handleActiveTaskBlockLinkOpenDone`. That finds no link and silently does
  nothing.
- `src/030-task-toggles.js` `getNextOpenDoneSymbol` returns `null` for `?`.
- bob-plugins commit `c8ec83fa` kept this "`[?]` refusal" on purpose when it added
  `completeTaskAtCursor`. No decision record backs the refusal, and bob's own close
  engine disagrees with it (next section).

### Precedent: bob already closes an explicitly named Blocked task

bob-cli's shared close engine (`src/native/task_complete/tree.rs`) has two root
policies:

- `RootPolicy::Explicit` admits a Blocked `[?]` **root**. Capture `!note:block-id` uses
  it (`src/native/capture/task_complete.rs`; refusal copy "only Ready, Blocked, Next,
  and In Progress tasks can be completed").
- `RootPolicy::CloseLink` (Pomodoro / Task Link closes) refuses a Blocked root.

Under both policies, Blocked **descendants** never close, and the close writes only
`[x]` plus `  [completion:: YYYY-MM-DD]`. The future `[scheduled::]`, `[priority::]`,
`#prj_is_blocked`, and the Depends-On line stay as they are. The test
`explicit_completes_blocked_root_while_close_link_refuses_it` in
`src/native/task_complete/tests/tree_tests.rs` pins this. `docs/projects.md` already
says a complete-label commit on a `^prj` "closes that lifecycle task the same way `!` or
Ctrl+Enter does". The fix makes Ctrl+Enter on the task's own line the plugin twin of
`RootPolicy::Explicit`.

## Governing decisions

- `decisions:task-status-is-derived`: Blocked is derived from open dependencies, future
  schedules, and the project. Done is terminal, and reconcile never edits closed lines,
  so a closed formerly-Blocked task is never re-blocked.
- `decisions:projects-block-from-prj-line`: `#prj_is_blocked` residents and `^prj`
  blocking. Alt+] refuses to cycle a project-blocked resident because Ready would just
  re-block. Closing it is terminal, so Ctrl+Enter must not copy that refusal.
- `decisions:unblocked-tasks-are-offered` and
  `decisions:unblocked-tasks-resurface-as-ticklers`: a managed Done keeps its automatic
  dependent recovery (`[unblocked::]` WRITE rule) and offers successors. A Blocked-root
  close is a managed Done like any other.
- `decisions:answering-advances-the-walk`: a Ctrl+Enter close on a `]s` landing advances
  the walk once.

## Scope

### In scope (bob-plugins `task-status-cycler`)

1. **Explicit Blocked-root close.** Ctrl+Enter on a `[?]` `#task` line (the cursor's own
   task line, through either the Vim mapping or the `toggle-task-open-done` command)
   closes it to `[x]` with the usual completion date. Use the existing Tasks-command
   write (`toggleActiveCheckboxOpenDone` → `setActiveCheckboxStatus` →
   `applyTasksCommandAndMaybeStamp`), which already accepts a `?` source (Alt+[ uses it
   for `? → -`).
   - Add a **separate**, Ctrl+Enter-only root predicate and transition. For example,
     `isCtrlEnterRootCloseStatus(taskStatus)` is
     `isOpenDoneTaskStatus(taskStatus) || symbol === "?"`, and a matching next-symbol
     helper maps `?` to `x`. Thread it (for example as an `{ blockedRoot: true }`
     option) through `toggleActiveCheckboxOpenDoneAndPropagate` and
     `toggleActiveCheckboxOpenDone`. In those functions, `closing` must be true for a
     `?` root: it drives the Mail Close guard, req-close owners, the close settle,
     `finalizeClosedTasks`, and walk continuation.
   - **Do not** add `?` to `OPEN_DONE_TASK_SYMBOLS`, `CLOSABLE_TASK_SYMBOLS`,
     `isOpenDoneTaskStatus`, or `getNextOpenDoneSymbol`. Pomodoro completion, Task Link
     resolution, transclusion traversal, and tree closes share those predicates. They
     are bob's `CloseLink` paths, and widening them would close Blocked descendants and
     linked targets. The first test in `scripts/test-task-status-cycler-ctrl-enter.cjs`
     pins the shared predicates ("without broadening excluded statuses") and must stay
     green unchanged.
2. **Same post-close behavior as any managed Done.** With `closing` true, the close
   must:
   - recover Blocked dependents and offer successors through `finalizeClosedTasks`
   - open the Mail Close Card for a Gmail Task (`cyclerMailCloseIsClose` already treats
     `?` as a close source)
   - meet or moot the task's requirements
   - honor bank-row and requirement-line guards, which run first and stay unchanged
   - on a `]s` walk landing, settle the review origin with `kind: "complete"`. In
     `140-plugin-vim.js` the walk branch computes
     `closing = isTranscludedCompletionClosableStatus(taskStatus)`. Make it true for a
     `?` root too, or the walk will not advance.
3. **Project-blocked residents close.** A `[?] … #prj_is_blocked` resident closes
   without the Alt+] "Project blocked" refusal. This matches capture `!`. The closed
   line keeps its bytes apart from `[x]` and the completion date.
4. **A Blocked `^prj` closes and frees its residents.** Ctrl+Enter on a `[?]` `^prj`
   closes it. Its open residents that were Blocked only by the project then recover, as
   `docs/projects.md` describes for a `^prj` complete ("Open residents stay open;
   recovery unblocks residents that were blocked only by the project"). First check
   whether `finalizeClosedTasks` already does this for a closed `^prj`. If it does not,
   call the existing `recoverProjectResidentsAfterPrjUnblock(editor, activePath)` after
   the write, as the Alt+] path does in `src/145-plugin-cycle-settle.js`. Residents
   still Blocked for their own reasons stay `[?]`, and closed lines stay untouched.
5. **Reopen is unchanged.** Ctrl+Enter on the closed `[x]` line reopens it to `[ ]` as
   today, with the same-day successor-receipt takeback. If its date or prerequisites
   still block it, `bob task-status-hooks` re-derives `[?]` on its next run.
6. **No Schedule Log or schedule retirement on close.** Unlike Alt+], a close writes no
   `🔓 unblocked by hand` entry and does not retire the future `[scheduled::]` date.
   This matches `RootPolicy::Explicit` byte for byte.

### Non-goals

- Ctrl+Enter on a **link** whose target is Blocked: Pomodoro Task Links, Depends-On,
  BLOCKS, LINKS / LINKED FROM, and MOVED lines, embedded transclusion targets, and the
  fallback link branch. These stay on today's `CloseLink`-style rules. Blocked tasks
  keep no live Task Links under today's open Pomodoros anyway
  (`decisions:projects-block-from-prj-line`).
- Counted ranges, Alt+[ / Alt+] cycling, `completeTaskAtCursor` / `completeTaskLineText`
  (they already accept `?`), and the Alt+P picker's own "Ctrl+Enter roll" key, which is
  a picker-stage key and not this editor gesture.
- Any bob-cli Rust change. bob already behaves this way.
- Editing the vault task `^fix-ctrl-enter`. Bryan closes it.

## Implementation steps

Open bob-plugins with `/sase_repo` (`sase repo open bob-plugins …`) and work only in the
printed path. Read its `AGENTS.md` first. `task-status-cycler` uses the fragment build,
so edit `src/` fragments only, keep each hand-edited fragment at 1000 lines or fewer,
and never hand-edit `main.js`. Run `npm ci` first if `node_modules` is missing or stale.

1. **Predicate and transition** (`src/030-task-toggles.js`, plus `src/010-core.js` if a
   constant is cleaner). Add the Ctrl+Enter root predicate and next-symbol helper.
   Rewrite the `COMPLETE_AT_CURSOR_OPEN_SYMBOLS` comment so it no longer says Ctrl+Enter
   refuses `[?]`. Export the new helper through `src/210-exports.js` if the tests need
   it from `helpers`.
2. **Close path** (`src/160-plugin-completion.js`). Teach `toggleActiveCheckboxOpenDone`
   and `toggleActiveCheckboxOpenDoneAndPropagate` the explicit Blocked-root option, so
   `closing` and the next symbol (`x`) are right for `?`. Leave the transclusion
   propagation predicate (`closeOrReopenTranscludedTaskLine`) as it is. Widen
   `handleToggleOpenDoneAfterBank` to the new predicate and pass the option.
3. **Vim entry point** (`src/140-plugin-vim.js`). In
   `handleVimTaskToggleOpenDoneAfterBank`, widen the
   `this.isOpenDoneTaskStatus(taskStatus)` branch to the new predicate, pass the option
   on both the walk and non-walk calls, and make the walk branch's `closing` true for
   `?`. Keep the Pomodoro-context branches first and unchanged: they key on `" "` and
   `x` only. The `?` root reaches the widened branch exactly where the open/done branch
   runs today.
4. **`^prj` resident recovery.** Wire step 4 of the scope only if the finalize pass does
   not already cover it. Add a test either way.
5. **Tests** (`scripts/test-task-status-cycler-ctrl-enter.cjs`, plus the existing
   harness `scripts/task-status-cycler-harness.cjs`):
   - Flip `Ctrl+Enter still refuses [?] while completeTaskAtCursor closes it` in
     `scripts/test-task-status-cycler-task-links-api.cjs`. Ctrl+Enter now closes `[?]`
     too: rename the test and assert `[x]` and the completion date.
   - Vim `<C-CR>` and the command each close a prioritized `[?]` (P-level `[priority::]`
     and future `[scheduled::]`, with a Schedule Log child). Only the status and
     completion date change. The date, priority, and Schedule Log are untouched, and no
     `🔓 unblocked by hand` entry appears.
   - A dependency-blocked `[?]` with an open Depends-On target closes. The Depends-On
     line is byte-identical, and `finalizeClosedTasks` receives the closed identity.
   - A Blocked dependent of the closed `[?]` task recovers. That proves the recovery and
     successor pass runs for a Blocked root.
   - A `#prj_is_blocked` resident closes with no "Project blocked" notice.
   - A `[?]` `^prj` closes, and a resident Blocked only by the project recovers. A
     resident with its own open prerequisite stays `[?]`.
   - Ctrl+Enter on the closed line reopens to `[ ]`.
   - Regression guards: a Pomodoro close or a Task Link Ctrl+Enter still never closes a
     Blocked target, and the first test's shared-predicate table stays as it is.
   - A walk-landing Ctrl+Enter on a `[?]` row settles `kind: "complete"`, using the
     harness's existing review-walk fakes.
6. **Version, manifest, docs.** Bump `plugins/task-status-cycler/manifest.json` from
   `1.65.4` to the next minor version, `1.66.0`. Add one sentence to its `description`:
   Ctrl+Enter on a Blocked `[?]` task line closes it like any other managed Done, as
   bob's explicit close does. Its dependents recover, successors are offered, and links
   and embeds to Blocked tasks keep today's rules. Then run `npm run build` and
   `npm run docs:gen` to regenerate `main.js` and the docs inventory. Search `docs/` and
   the plugin's other copy for any claim that Ctrl+Enter refuses or ignores `[?]`, and
   fix it.
7. **Verify.** Run `npm test`, or at minimum `npm run build:check`, the touched
   `node --test --require ./scripts/hermetic-bob-env.cjs scripts/test-task-status-cycler-*.cjs`
   suites, and `npm run validate`. Then run `npm run docs:check`. Finally run
   `bob plugins sync` to deploy. If sync refuses an overwrite, follow the bob-plugins
   `AGENTS.md` procedure and never pass `-F` on your own.
8. **bob-cli contract doc** (this repo). In `docs/task-status-hooks.md`, next to the
   "Hand-unblocking with the Task Status Cycler plugin's option-bracket cycle"
   paragraph, add a short paragraph with three points:
   - Ctrl+Enter on a `[?]` task line closes it straight to Done, the same explicit close
     capture `!note:block-id` performs.
   - The closed line keeps its schedule, priority, and Depends-On bytes, and the hooks
     never re-block a closed line.
   - Reopening returns `[ ]`, and the next hooks run re-derives `[?]` if a reason
     remains.

   Check `docs/task-dependencies.md` (the managed-Done table around §12) and
   `docs/projects.md` for any sentence this makes false. Run `just docs-check`.
   `docs/reference/plugins/task-status-cycler.md` is mounted from bob-plugins, so do not
   edit it here. Do not touch `Cargo.toml` versions or `CHANGELOG.md`.

## Acceptance

- In Obsidian, Ctrl+Enter on any `[?]` `#task` line closes it in one gesture:
  prioritized (future date), dependency-blocked, project-blocked resident, or Blocked
  `^prj`. The successor and recovery behavior matches a close from `[ ]`.
- Ctrl+Enter on the closed line reopens it. Shared open/done predicates, Pomodoro
  closes, Task Link closes, and transclusion propagation behave exactly as before.
- bob-plugins tests, build check, validate, and docs check pass; bob-cli
  `just docs-check` passes; the plugin is deployed with `bob plugins sync`.
