---
tier: tale
title: Put the task's headline at the top after every jump
goal:
  Every jump to a task in Obsidian's editor ends with the task's headline fully visible
  at the top of the note pane, like Vim's `zt`.
size: medium
decisions:
  room_below_last_tasks:
    ask:
      Should a task near the end of a note also reach the top, with blank space below
      it?
    default: true
    why: Without it, tasks near the end of a note stop partway down the pane.
    answer: true
  record_landing_rule:
    ask: Record "a jump to a task puts its headline on top" as a project decision?
    default: false
    memory:
      - decisions:task-jumps-put-the-headline-on-top
    answer: true
proposed_by: bbugyi200.athena.bob-cli-1bc--review
proposed_with: codex/gpt-6.3-astra
bead: bob-cli-1bc
decided_by: reviewer
decided_via: tui
create_time: 2026-12-30 21:03:36
status: wip
---

- **BEAD:**
  [bob-cli-1bc](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-1bc/README.md)

# Plan: Put the task's headline at the top after every jump

Bead: `bob-cli-1bc`. All code changes are in the linked `bob-plugins` repository. Bob
Mac Capture and bob-cli's own code do not change.

## What happens today

Enter and Control-F both center the task like Vim's `zz`. They take separate paths.

- **Bob's own landings.** Control-F search in the capture panel opens
  `obsidian://bob-goto-task`. That URL, the walks, Send task and successor jumps all end
  in `scheduleOpenTaskJumpCenter` in Bob Navigation Hotkeys. Other jumps, such as
  Ctrl+Shift+T after a split, set the cursor directly.
- **Obsidian's link landings.** `<Enter>` calls Obsidian's `openLinkText`. So do mouse
  clicks, the agents dashboard and most chips. Links in Tasks query results open the
  file at a line. All of them reach `MarkdownView.setEphemeralState`, which centers the
  line itself.

I measured both in Obsidian 1.16.2 with Vim mode and in-note backlinks on, then tried
the design below as a throwaway prototype. The pane was 822 px tall. The numbers are the
distance from the top of the pane to the headline:

| Jump                                                            |        Today |                        Prototype |
| --------------------------------------------------------------- | -----------: | -------------------------------: |
| `<Enter>` on a Task Link                                        |   415–441 px |                             5 px |
| Control-F search URL                                            |       400 px |                          not run |
| Last task in a long note                                        |   400–441 px | 5 px (304 px without extra room) |
| Same-note link, note open in another tab, file opened at a line | not measured |                             5 px |

On a copy of real notes, cards above the task redrew for about two seconds after the
landing. The headline moved by up to 72 px for a moment, then CodeMirror put it back at
5 px. So a few re-checks are enough, and no continuous loop is needed.

## The rule

- When a jump lands on a **task line**, that line goes to the top of the pane with
  CodeMirror's normal 5 px margin above it. A wrapped headline shows from its first row.
  Use the existing `isObsidianTaskAtLine` to decide.
- A jump to **any other line** scrolls as it does today. That covers Pomodoros, bank
  rows, requirements, bullets and headings.
- `<C-o>` / `<C-i>` return to a place, not to a task, so they do not change.

## Design

### 1. One landing helper (Bob Navigation Hotkeys)

Add `src/170a-task-headline-scroll.js` after `170-open-task-jump.js` in
`src/fragments.json`. It holds:

- `landEditorOnLine(plugin, editor, { line, ch })` replaces the cursor and center calls
  in 541, 610 and 650. For a task in the live buffer, use `setEditorCursorWithoutScroll`
  at the requested column and call the hold below. Otherwise keep `setEditorCursor` and
  `scheduleOpenTaskJumpCenter`. Return false if the cursor cannot be set.
- `holdTaskHeadlineAtTop(plugin, editor, line)`. It scrolls at once with
  `scrollEditorLineToTop`, so the note never flashes centered first. It then re-checks
  on the next frame and at about 150, 400 and 1000 ms, and scrolls again only if the
  headline is more than 1 px off. The next-frame check also covers Vim's trailing cursor
  scroll.
- A small pure function that takes the measured positions and returns whether the
  headline is aligned and whether the note needs more room. Unit tests cover it.

Measure the start of the line with `coordsAtPos` against the top of `scrollDOM`, plus
any `EditorView.scrollMargins`, because mobile Obsidian floats a header over the text.

Stop the re-checks as soon as any of these happens: a key press, wheel, touch or click
in that editor; the cursor leaves the line; the note changes; another landing starts;
the plugin unloads. Cancel any queued `scheduleOpenTaskJumpCenter` for that editor when
a task jump starts, including from a link. Bryan's own scrolling must always win. If
CodeMirror is missing, fall back to `editor.scrollIntoView`.

### 2. Room below the last tasks

> [!decision] room_below_last_tasks

Obsidian leaves half a pane of blank space below a note, so a task near the end cannot
reach the top. When a landing needs more, add a class to that editor's `.cm-sizer` and
set a Bob-owned variable to the pane's height:

```css
.markdown-source-view.mod-cm6 .cm-sizer.bob-nav-headline-room {
  --editor-bottom-space: var(--bob-nav-headline-room) !important;
}
```

- Do not write `--editor-bottom-space` directly. Obsidian's resize handler resets it,
  which made the prototype jump to 304 px and back. The rule above did not flicker.
- It works with in-note backlinks, which Bryan has on.
- Add the room only when a landing needs it, so ordinary scrolling does not change.
  Update it when the pane is resized. Remove it when the editor shows another note and
  when the plugin unloads.

> [!decision] room_below_last_tasks = no

Skip this section. Those tasks stop at the lowest scroll position, still fully visible.

### 3. Send every landing through the helper

| Jump                                                                               | Change                                                                                                                                 |
| ---------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| Control-F search, Go To, snooze wake, refs, Send task, task moves, successor jumps | `jumpToActiveTaskMoveDestination` in `650-plugin-move-commit.js`                                                                       |
| `]s`, `]w`, `]t`, `]a` in the same note                                            | `moveToWalkEntry` in `541-walk-landing.js` (other notes already go through 650)                                                        |
| Ctrl+Shift+J / Ctrl+Shift+K                                                        | `jumpToOpenObsidianTask` in `610-plugin-jumps-and-counted-keys.js`                                                                     |
| Ctrl+Shift+T on a bullet or requirement                                            | Use the final task line in `653-plugin-task-split.js` and `656-task-split-persist.js`, in the same or another note. Keep one Vim jump. |
| Open a linked task's dependency or relation picker                                 | `openLinkedDependencyStage` in `593-plugin-blocks-api.js`                                                                              |
| Open a mention from Linked from                                                    | In `openRelationMentionSource` (427), keep the first occurrence's line and column. A child bullet keeps its usual scroll.              |
| Note changed while opening an agent recipe                                         | In `showTaskCardAgentRecipe` (355d), top-align only the fallback to the task itself.                                                   |
| Notes opened in the background after a capture                                     | `openBobOpenNotesEntry` in `676-plugin-open-notes-uri.js`                                                                              |
| `<Enter>`, clicks, Tasks query links, dashboards, chips                            | the hook below                                                                                                                         |

In 650, keep the cursor move inside the `vimJumpSuppressNativeMirror` block. For other
direct cursor moves, call `holdTaskHeadlineAtTop` only when the final target is a task.
Keep each caller's previous scroll for other targets. In 676, a new tab can receive both
`eState.line` and a direct cursor move. Keep one pending landing per editor. For a
hidden tab, wait until it first shows to measure and align, provided the note and target
are still current. Keep the primary tab focused.

**The link hook.** Add `src/676b-plugin-link-landing-scroll.js` to `src/fragments.json`,
register its mixin in 690 and wrap `MarkdownView.prototype.setEphemeralState` from 490.

- Call Obsidian's method first and return its result. Obsidian resolves a `#^block` link
  to `state.line` inside that call, so read `line` afterwards.
- If `state.line` is a task line and the view is in source mode (which includes Live
  Preview), call `holdTaskHeadlineAtTop`. Ignore states without `line`: tab switches and
  Back/Forward carry only focus, cursor or scroll.
- Catch errors in Bob's scroll code. Preserve Obsidian's receiver, arguments, return
  value and errors.
- On unload, restore the original if the wrapper is still in place. If another plugin
  wrapped it later, leave the wrapper but make it do nothing. A plugin reload must not
  stack wrappers.

`setEphemeralState` is a public `View` method, and one hook covers every link.
`689a-safe-app-reload.js` already installs and restores a hook on an Obsidian method, so
follow its pattern. The alternative is changing about a dozen call sites in Bob Ledger
Tools, which would still miss mouse clicks and the Tasks plugin.

**Bob Ledger Tools.** For these task jumps use `view.setEphemeralState({ line })` with a
zero-based line, then focus the editor. Keep the current fallback if the method is
missing and leave non-task rows alone.

- `gmailTasksOpen` in `295e-gmail-tasks-actions.js`. Its Reading view branch already
  does this.
- The Keep inbox indicator in `294-keep-inbox-indicator.js`, which opens the first open
  item.
- Bank flag tasks (`decisions:flagged-bank-rows-link-to-flag-tasks`). Pass a task option
  from `bankFlagOpenTaskLocation` (241oe) to `bankOpenMonthPathAtLine` (241k) so
  ordinary bank jumps keep their column and scroll.

## Speed

`decisions:walk-landings-take-half-a-second` governs walk landings. The helper starts no
`bob` process and no refresh. It makes one initial scroll and at most four re-checks,
only in the visible editor. `scripts/test-walk-landing-performance.cjs` must pass
without loosened counts. The walks still move exactly as
`decisions:answering-advances-the-walk`, `decisions:successor-jump-parks-the-walk` and
`decisions:task-move-never-advances-the-walk` say; only the scroll position changes.

## Tests

Run `npm ci` and take the baseline profile below before changing the plugins.

**Unit tests** (new `scripts/test-navigation-task-headline-scroll.cjs`, added to
`test:unit`):

- Open and closed tasks go to the top, including line zero. Pomodoros, requirements,
  bank rows and headings keep their old behavior. Ignore `#task` in YAML and fences.
- The first scroll happens at once. Re-checks scroll only when the headline is off, and
  each stop condition ends them. Jump between a Pomodoro and a task in both orders
  before the next frame and verify the last jump wins.
- If enabled, room is added only when needed, follows a resize and clears on note change
  or unload.
- Have the original method fill in `line` during the call. Check that its result
  survives a scroll error, Reading view and states without `line` are untouched, and
  unload and reload work even if another plugin wrapped the hook.
- Update tests that expect a centered task, such as
  `test-navigation-hotkeys-open-task-jump.cjs`, and keep their non-task cases. Cover
  both split paths, linked pickers, mentions, the recipe fallback, Gmail, Keep and bank
  flags. Verify the cursor column and jump history stay intact.

**Real Obsidian** (new `scripts/obsidian-task-headline-e2e.cjs`, plus an offline
self-test in `test:unit` and a `test:e2e:task-headline` script). Base it on
`obsidian-section-map-e2e.cjs`, with Vim mode and in-note backlinks on. Give Obsidian a
short `TMPDIR` to avoid launch failure. For task jumps, check the right note and cursor
line, then measure the first row just after landing and again after two seconds. Expect
0–12 px below the pane top. If extra room is declined, allow the scroll limit near the
end and check the headline is fully visible.

- `<Enter>` on a Task Link: a middle task, a wrapped headline, the last task in a long
  note, a task in a short note, a same-note link, and a note open in another tab.
- `bob-goto-task` with a task in the middle and at the end. Include a stale line
  re-found by block ID and a tab initially in Reading view.
- `bob-open-notes` with two task targets. Check focus, then show the background tab and
  check its last task.
- A mouse click on a Task Link, and a file opened with `eState: { line }`.
- `]s` in the same note and another note, and Ctrl+Shift+J.
- `bob-goto-task` on a Pomodoro line stays centered.
- Scrolling right after a landing is not undone.

Look at the screenshots of the wrapped and last-task cases to confirm nothing is cut
off.

**Full checks.** Run `npm run build`, `npm test`, `npm run test:e2e:task-headline`,
`npm run validate` and `npm run docs:check`. Hand long runs to `/sase_monitor`.

**Walk profile.** Before and after on athena, follow `docs/develop/profiler.md` and run
`npm run profile:obsidian -- --landings 10 --vault <private-copy>` on the same
disk-backed snapshot. Record median and worst notice-to-paint times in the bead. The
targets are under 0.5 s and 1 s respectively. Track misses separately.

## Docs and versions

- `docs/goto-task-uri.md`: replace "the line is centered" with the new rule, including
  that non-task lines stay centered.
- `docs/open-notes-uri.md`: say where a supplied task line lands.
- `docs/bob-navigation-hotkeys.md`: add a short "Where a jump lands" section outside the
  generated blocks. Cover the rule, the room below the last tasks, and Reading view.
- Bump the minor version of Bob Navigation Hotkeys and the patch version of Bob Ledger
  Tools. Regenerate the docs inventory.

> [!decision] record_landing_rule

Add the decision record through `/sase_memory_write`: the rule, the two code paths, why
one hook beats changing each call site, and what it costs (less context above the task).

## Not included

- **Reading view.** Obsidian already puts a linked task at the top there. Tasks near the
  end still stop short. Control-F switches to editing. `<Enter>` follows Obsidian's link
  behavior, including when reusing a tab.
- **Toasts.** A walk's toast appears at the top right for a few seconds. In a narrow
  pane it can cover the end of the headline.

## Finish

1. Commit and land bob-plugins, then run `bob plugins sync`. If it refuses, follow "When
   sync refuses an overwrite" in `docs/develop/deployment.md`. Never pass `-F`.
2. Record the return, then close the bead:

   ```bash
   sase bead return bob-cli-1bc -o done \
     -s 'Jumping to a task now puts its headline at the top of the note' \
     -v 'After a plugin sync and Obsidian reload, press Enter on a Task Link, then open a task from Ctrl+F search; both headlines sit at the top' \
     -e <bob-plugins commit SHA>
   sase bead close bob-cli-1bc --note "<what you verified>"
   ```
