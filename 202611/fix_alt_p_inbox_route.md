---
tier: tale
title: Fix Alt+P and Task Card priority routing out of inbox notes
goal:
  A routed Task Card answer (Alt+P, priority keys, and so on), Alt+N, or
  Ctrl+Shift+Enter on an inbox task moves the task to the chosen destination, even when
  the write regroups the task under a status heading.
size: small
proposed_by: bbugyi200.athena.1hv.3
proposed_with: claude/opus
create_time: 2026-11-29 10:53:37
status: wip
---

# Plan: Fix Alt+P (and Task Card priority) routing out of inbox notes

Completes `^fix-alt-p` in `~/bob/bob.md`: "Fix `<alt+p>` (and priority setting in the
task card) keymap in [[inbox]] files!" Its screen recording is
`~/bob/vid/20261129_094010.mp4`.

## What Bryan sees

In `gkeep_inbox.md` (an inbox area note), the cursor is on this ID-less task:

```
- [ ] #task Take abby to a Funplex somewhere! [💡](https://keep.google.com/u/0/#NOTE/1a223b41e9c.baee9b9014be605b "Open in Google Keep") [created::2026-11-28]
```

1. He presses `Alt+P`. The route picker opens with the title `Route out of gkeep_inbox`
   and the subtitle `… · then set P1`.
2. He presses `Enter` on `abby`.
3. The priority write lands in place: `[priority:: high]`, `[scheduled:: 2026-12-07]`, a
   🗓️ SCHEDULE LOG child, and `[fresh::]`. The future schedule makes the task Blocked
   `[?]`.
4. The move then refuses with
   `Not moved: Routed tasks changed; nothing was moved · still in gkeep_inbox`. The task
   stays in the inbox.

Pressing `1`–`4` in the Task Card's priority strip on an inbox task fails the same way.
Vault commits `fa9272171` and `6f16ce8fa` in `~/bob` show the exact in-place postimage:

```
## Tasks
[`⚪ 0 open`](#Tasks) · `🔵 0 next/wip` · [`🔴 1 blocked`](#Tasks#Blocked) · [`🟢 3 done/canceled`](#Tasks#Done%20&%20Canceled)

### Blocked

- [?] #task Take abby to a Funplex somewhere! [💡](https://keep.google.com/u/0/#NOTE/1a223b41e9c.baee9b9014be605b "Open in Google Keep") [fresh:: 2026-11-29] [created::2026-11-28] [priority:: high] [scheduled:: 2026-12-07]
	- 🗓️ **SCHEDULE LOG**
		- *2026-11-29 09:40 · 2026-12-07* — 🎲 P0 → P1 · in **8** (3–8) days
```

The Task Card's inbox behavior is intended: `docs/reference/plugins/task-card.md` says
"The task is in an inbox | Opens the route prompt before writing". The bug is only that
the move after the write fails.

## Root cause

The bug is in the linked `bob-plugins` repo, in the `bob-navigation-hotkeys` plugin.
Open that repo with `/sase_repo` before reading or editing it.

Every routed inbox answer runs "act, then move." The action's writer runs in place, and
then `commitInboxRoute` (`plugins/bob-navigation-hotkeys/src/655-plugin-inbox-route.js`)
moves the task. That method re-discovers the routed tasks positionally:
`discoverMovableObsidianTaskTargets(liveContent, startLine, additionalTaskCount)`, where
`startLine` is the line from before the write. It then checks the result with
`verifyInboxRouteTargets` (`255-inbox-route.js`).

That positional check breaks after a write that changes the task's status. Task settle
(the `bob-ledger-tools` taskSettle provider) regroups the row under a managed status
heading: `### Blocked` for a future schedule or a dependency, or
`### Next & In Progress` for a Next commit. In the repro, the heading plus a blank line
are inserted at the old start line, so the task sits two lines lower. The start line now
holds `### Blocked`, rediscovery returns `valid: false`, and the route fails with
`Routed tasks changed`. Per `decisions:task-status-is-derived`, a `scheduled` date after
today means Blocked `[?]`, so any routed P-level roll that schedules ahead hits this.

Every caller of `commitInboxRoute` has the same latent bug:

- **Task Card gate** (`455-picker-inbox-route-gate.js` `runInboxRoutedCommit`). This
  covers every routed Task Card commit, including the `Alt+P` quick roll
  (`681-plugin-quick-roll.js` → `457-picker-quick-roll.js` → `apply-recommendation`),
  the priority strip, Schedule, Blocked by, and Commit to Next.
- **`Alt+N` lane route** (`511-plugin-lane-inbox-route.js` `finishLaneInboxRoute`). A
  commit to Next regroups the task under `### Next & In Progress`.
- **block-id-prompt's `Ctrl+Shift+Enter`**, through the nav api (`255-inbox-route.js`
  `createInboxRouteApi` →
  `plugins/block-id-prompt/src/124-plugin-pomodoro-inbox-route.js`).

Fixing `commitInboxRoute` fixes all of them, with no caller changes.

## Fix: re-find routed tasks by identity, not by line number

### 1. Pure relocation helper (`plugins/bob-navigation-hotkeys/src/255-inbox-route.js`)

Add `relocateInboxRouteTargets(content, expected)` next to `verifyInboxRouteTargets`.
`expected` is the frozen `captureInboxRouteExpected` rows
(`{ line, raw, blockId, text }`). The helper never throws and returns one of:

- `{ valid: true, error: null, targets }`, where `targets` is a frozen list of
  `{ line, rawLine }` sorted by line.
- `{ valid: false, error, reason }`, where `reason` is `"missing"` or `"ambiguous"`.

Algorithm:

1. Split `content` with `splitMarkdownContent` and compute `getMarkdownLineContexts`
   once.
2. Candidate lines are movable open task rows:
   `isObsidianTaskAtLine(text, i, contexts, lines)`, `isOpenObsidianTaskLine(lines[i])`,
   and `!isProjectLifecycleTaskLine(lines[i])`.
   - Blocked `[?]`, Next `[*]`, and In Progress `[/]` count as open.
   - Closing actions never route, so closed rows (`[x]`/`[-]`) are excluded. A done task
     with the same text therefore cannot make an open one ambiguous.
3. If `expected` is empty, the result is invalid with reason `missing`.
4. Resolve every entry that has a `blockId` first. Its match is the candidate whose
   `getTrailingBlockId` equals that ID.
   - Exactly one match claims that line.
   - Zero matches, or more than one, refuses with reason `missing` or `ambiguous`.
   - A supplied block ID stays authoritative: there is no text fallback for it. This
     matches `resolveNavTaskIdentity` in `181a-nav-task-settle.js`.
5. Then resolve every ID-less entry. Its matches are the unclaimed candidates whose
   `normalizeInboxRouteTaskIdentity(line)` equals `entry.text`.
   - Exactly one match claims that line.
   - Zero matches refuses with reason `missing`.
   - More than one refuses with reason `ambiguous`. Never pick by the old line number:
     after a regroup, an identical sibling can slide into that slot, and moving it would
     move the wrong task. The existing helpers already follow "Never guesses: any
     mismatch refuses."
   - `cleanTaskDisplayText` strips the checkbox, inline fields, emoji dates, and the
     block ID. The repro's before and after lines therefore normalize to the same
     identity. Assert this in a test using the exact lines above.
6. Return the claimed lines as `{ line, rawLine }` sorted ascending. The move core
   already accepts non-contiguous targets: `buildTaskMoveRanges` in
   `240-cancel-and-lanes.js` sorts and merges them.

Export the helper from `700-exports.js`, next to `captureInboxRouteExpected` and
`verifyInboxRouteTargets`. Keep `verifyInboxRouteTargets` as it is: it is still exported
and tested.

### 2. Use the helper in `commitInboxRoute` (`655-plugin-inbox-route.js`)

Replace the rediscovery and `verifyInboxRouteTargets` pair (around lines 828–847) with
`relocateInboxRouteTargets(liveContent, expected)`.

- On `missing`, keep the existing reason text `Routed tasks changed; nothing was moved`.
- On `ambiguous`, use `Routed task matches more than one inbox task; nothing was moved`.
- Both go through the existing `fail(...)` helper, so the notice keeps its
  `Not moved: … · still in <inbox>` shape.
- Pass the relocated targets to `planAndWriteTaskMoveFiles` and set `count` to the
  number of relocated targets.
- Keep `startLine` as a required request field. It is now only the cursor fallback
  (`{ line: startLine, ch: 0 }`), not identity. `additionalTaskCount` no longer affects
  relocation, because `expected.length` defines the run.
- Leave `handledRefs` unchanged. They are the pre-gesture `{ path, line, raw }` refs the
  walk settle already expects (`decisions:answering-advances-the-walk`: a routed answer
  on a landing still advances exactly once with the `route` outcome).
- Update the method's header comment: it now says it "re-discovers the routed tasks".

Keep the fragment at or below the repo's 1000-line limit. It is about 909 lines today,
and the net change should be near zero.

### 3. Tests (bob-plugins `scripts/`)

In `scripts/test-navigation-inbox-route.cjs`:

- **Pure `relocateInboxRouteTargets` cases:**
  - An in-place rewrite on the same line resolves.
  - The repro's exact gkeep lines resolve after the row is regrouped under a new
    `### Blocked` heading two lines lower, with `[?]`, fields, and a SCHEDULE LOG child.
  - A `^abc` task regrouped below another task resolves by its ID.
  - A dropped block ID returns `missing`.
  - Two open ID-less rows with the same text return `ambiguous`.
  - A closed `[x]` row with the same text does not cause ambiguity.
  - In a counted run of two, if the first task regroups below the second, both resolve,
    sorted by line.
  - A `^prj` line never matches.
- **`commitInboxRoute` integration on `routedCommitFixture`:**
  - Simulate the write by rewriting the editor content so the routed task, with its
    child, sits under a new `### Blocked` heading at a lower line with `[?]`,
    `[priority:: high]`, `[scheduled:: …]`, and a SCHEDULE LOG child.
  - Call with the original `startLine`.
  - Assert: `ok: true`, the notice `Moved to Health`, Health holds the task and both
    children, the source no longer holds the task, and the cursor stays in bounds.
  - Cover both an ID-less task and the `^abc` task.
- **Unchanged:** the existing "refuses on identity drift" case, a dropped `^abc`, must
  stay green.

In `scripts/test-navigation-lane-inbox-route.cjs`, add one Alt+N case using the real
`commitInboxRoute` that the harness wraps around line 337. The lane write regroups the
task under `### Next & In Progress`, and the route still moves it with one composed
toast.

The Task Card gate tests stub `commitInboxRoute`, so they need no change.

### 4. Ship the plugin

- Bump the `bob-navigation-hotkeys` `manifest.json` patch version. It is `2.107.18`
  today; re-read it first, since other agents may have bumped it.
- Run `npm run build` (never hand-edit `main.js`), then regenerate the docs inventory so
  `npm test` and `npm run docs:check` pass.
- Run `npm test`, then `bob plugins sync`. If sync refuses, follow the repo `AGENTS.md`
  rule: never use `-F` on your own.

### 5. bob-cli docs (this repo)

`docs/projects.md` § Inbox routing:

- In **Act then move**, replace "then nav re-discovers the routed tasks from the same
  start line" with wording like: "then nav re-finds each routed task by identity (its
  block ID, else its unique task text) wherever the write left it — a schedule or lane
  change can regroup it under `### Blocked` or `### Next & In Progress` — and moves
  them". Add that an ID-less task whose text matches another open inbox task stays in
  the inbox with the `· still in <inbox>` notice.
- In the opening sentence, name `Alt+P` among the gestures that route. It applies the
  Task Card recommendation, so it routes like any Task Card commit.

`docs/task-dependencies.md` §9 (`inboxRoute` v1): add one clause saying the `line` in
`commit` requests is the pre-write start line and serves only as a cursor hint. Commit
re-finds the routed tasks from `expected` by identity. This is not a contract break: the
request and result shapes are unchanged.

Run `just docs-check`. Per `decisions:bob-cli-releases-ride-a-daily-train`, never edit
the `Cargo.toml` version or `CHANGELOG.md`.

## Verification

- bob-plugins: `npm test` and `npm run docs:check` pass. The new tests fail before the
  fix: check by temporarily reverting the `commitInboxRoute` change, or reason from the
  old positional rediscovery.
- bob-cli: `just docs-check` passes.
- `bob plugins sync` deploys the new nav version to the vault.
- Manual check for Bryan in Obsidian (the agent cannot press keys there):
  1. In `gkeep_inbox.md` or `mac_inbox.md`, put the cursor on an un-prioritized task.
  2. Press `Alt+P`, then `Enter` on an area.
  3. The task lands in that area as P1 and scheduled, and the toast reads
     `Moved to <area>`.
  4. Repeat with the Task Card (`Ctrl+Shift+P`) priority strip key `1` on another inbox
     task.

## Out of scope

- bob-cli's Rust `--inbox-route` capture path. It is a separate engine and is not
  involved in this bug.
- Changing which Task Card actions route.
