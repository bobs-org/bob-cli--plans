---
tier: tale
title: Make I, A, Ctrl+A and Ctrl+E stop at your words on requirements
goal:
  On a requirement, all four keys stop at the words Bryan wrote and leave the hidden
  date and block ID alone.
size: small
proposed_by: bbugyi200.athena.bob-cli-193--review
proposed_with: codex/gpt-6.3-astra
bead: bob-cli-193
create_time: 2026-12-27 21:48:16
status: wip
---

- **BEAD:**
  [bob-cli-193](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-193/README.md)

# Make `I`, `A`, Ctrl+A and Ctrl+E stop at your words on requirements

This is task `bob-cli-193`. All changes belong in the linked `bob-plugins` repo, in
`task-status-cycler`, its tests and its docs. Open it with `/sase_repo` and read its
`AGENTS.md` first. Never edit Bryan's vault by hand.

## The bug

In the video Bryan starts typing at the end of this requirement and the caret lands
after the hidden date, so Backspace eats the date and not his words:

```markdown
    - [ ] Implement a recurring task that … versions of t [created_at:: 2026-12-27T21:10]
```

The four keys already stop at your own words on `#task` headlines and note bullets
(`bob-cli-17w`). That work left requirements on the stock keys on purpose, with no
reason recorded. The code that finds the words already gets requirements right. Only the
check for which rows count, `cyclerTextLineQualifies`, turns them away.

## What Bryan gets

`I` and Ctrl+A go to `⟦`. `A` and Ctrl+E go to `⟧`.

```text
	- [ ] ⟦Implement a recurring task that … versions of t⟧ [created_at:: 2026-12-27T21:10] ^a-req
```

- All four keys work on requirements as they do on tasks and notes. A second Ctrl+A or
  Ctrl+E reaches the real edge of the line, and `.` works from a task to a requirement.
- The date stays folded after `A`. It reads `+ 21:10` that day and `+ yesterday` the
  next.
- Nested, dropped, carried and hand-ticked requirements count too. On a carried one the
  link is the words.
- A requirement follows the note rules: tags on it are words, because Bob never writes
  tags there. The birth minute, block ID, note stamp, icon links and `#hide` are
  skipped.
- Other checkboxes keep the stock keys: top-level ones, checklists under a note or in a
  drawer, and anything in a fence or quote. None of those is a requirement.

This follows `decisions:task-reqs-are-met-with-their-task` (what a requirement is),
`decisions:task-block-anatomy` (which checkboxes stay plain) and
`decisions:requirements-carry-their-birth-minute` (where the date sits). No memory note
needs an edit.

## The fix

In `plugins/task-status-cycler/src/199i-task-text-keys.js`, ask the plugin's own
requirement check in place of rejecting every checkbox:

```diff
-  if (!isTask && CYCLER_TEXT_CHECKBOX_RE.test(line)) return false;
+  if (!isTask && CYCLER_TEXT_CHECKBOX_RE.test(line)) {
+    return cyclerReqInfoForText(doc.toString(), lineIndex) !== null;
+  }
```

`cyclerReqInfoForText` (`193-req-line-guard.js`) is what Ctrl+] and the drop gestures
use. It already handles fences, frontmatter, quotes and drawers, and returns null on an
error, which leaves the stock key. Update the two comments in the file that list which
rows count. Leave `199h-task-text-span.js` and the shared twin files alone. Run
`npm run build`; never edit `main.js` by hand.

The planner tried the fix in a scratch copy before review. Both unit test files for
these keys passed. In real Obsidian 1.16.2, 127 of 127 Linux checks and 129 of 129
checks with the Mac keys emulated passed. In a 5,000-line note the first press after an
edit took about 22 ms.

## Tests

`scripts/test-task-status-cycler-task-text-keys.cjs`:

- `SPANS`: add a requirement with a birth minute, one that also has a block ID, one with
  tags at both edges (kept), a carried link, and a signed stamp.
- `ROWS`: change `a requirement` from `no` to `yes`. Add `yes` rows for nested, dropped,
  carried and hand-ticked (`[x]`) requirements. Add `no` rows for a checkbox under a
  requirement's note, in the Notes drawer, and under the quoted task. Rename the test to
  include requirements.

`scripts/obsidian-task-text-keys-e2e.cjs`:

- Add a requirement with a birth minute and `^a-req` between the signed note and
  `Short one`. The self-test then expects 6 marked rows.
- The `j.` runs now cross it. The two four-row runs need one more `j.`, and the count
  and macro runs that landed on `Short one` now land on the requirement.
- Add the row to every `insertKeys` list that has the signed note, except the one in the
  final off and on loop. Add it to `macKeys` with both presses of both keys.
- Try the edit from the video in Live Preview. For this check alone, leave off the space
  and `^a-req` after the date. Send `A<Backspace>` and check that only the last letter
  of the words disappears. The space before `[created_at:: …]` and the whole field must
  stay.
- Run the "stays folded after `A`" check on the requirement as well as the task, in
  light and dark. On the requirement's own line, check for
  `.bob-date-mark[data-subject="req"]` and no raw `[created_at::`. Save separate
  screenshots for each row and look at them.

## Docs and version

- `docs/task-text-keys.md`: name requirements in the description, the intro, the example
  and the note column of the table. Take them out of the "keeps its stock keys" list,
  and say which checkboxes still keep them.
- `docs/task-status-cycler.md`: change "on `#task` headlines and note bullets" to "on
  tasks, requirements and notes". The page is at its word limit, so add no words.
- `manifest.json`: version 1.76.2, or the next free patch. Name requirements in the last
  sentence of the description. Then run `npm run docs:gen`.

## Finish

1. In `bob-plugins`: `npm ci`, `npm run build`, `npm test`, `npm run validate` and
   `npm run docs:check`. Use `/sase_monitor` for the long ones.
2. On athena (`ssh athena` from another host), run the real Obsidian check from
   `docs/develop/deployment.md` against the built files. `-p linux` and `-p mac` can run
   side by side with separate `-r` report paths so neither overwrites the other.
3. Deploy with `bob plugins sync --repo "$PWD" --no-pull -p task-status-cycler`. If it
   refuses to overwrite another build, follow that repo's `AGENTS.md`. Never pass `-F`
   on your own.
4. Record the return, then close the bead:

   ```bash
   sase bead return bob-cli-193 -o done \
     -s 'Vim I and A and Mac Ctrl+A and Ctrl+E now stop at your words on requirements too' \
     -v 'On a requirement with a + time mark press A: the caret lands right after your words and the mark stays folded. Ctrl+E then goes to the real end.' \
     -e "$PLUGIN_COMMIT"
   sase bead close bob-cli-193 --note "<what you verified>"
   ```

   If the host has not committed yet, replace `-e …` with `-n '<reason>'`. If the real
   Obsidian check could not run, use `-o partial` and say so.

## Done when

- On the line from the video, `A` lands right after `versions of t` with the date still
  folded, and `I` lands right before `Implement`.
- On Mac, two presses of Ctrl+A or Ctrl+E reach the real edge of a requirement.
- Other checkboxes, drawers, fences and quotes behave as they did before.
