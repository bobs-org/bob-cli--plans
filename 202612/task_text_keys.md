---
tier: tale
title: Make I, A, Ctrl+A and Ctrl+E stop at the words you wrote
goal:
  In Vim, I and A land at the text edges of task headlines and note bullets. On Mac,
  Ctrl+A and Ctrl+E do too, then reach the real line edge.
size: medium
decisions:
  ctrl_keys_mode:
    ask:
      On Mac, should Ctrl+A and Ctrl+E also move to the text edges in Vim Normal mode?
    choices:
      insert:
        Insert mode only. Normal mode keeps Ctrl+A (add 1 to a number) and Ctrl+E
        (scroll down)
      both:
        Normal mode too. Ctrl+A no longer adds to numbers and Ctrl+E no longer scrolls,
        in every note
    default: insert
    why:
      Insert mode is where I and A leave you, and Normal mode already has 0 and $ for
      the real ends
    answer: insert
proposed_by: bbugyi200.apollo.bob-cli-17w--review
proposed_with: codex/gpt-6.3-astra
bead: bob-cli-17w
decided_by: reviewer
decided_via: tui
create_time: 2026-12-26 10:42:59
status: wip
---

- **BEAD:**
  [bob-cli-17w](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-17w/README.md)

# Make `I`, `A`, Ctrl+A and Ctrl+E stop at the words you wrote

This is task `bob-cli-17w`. Open `bob-plugins` with `/sase_repo` and read its
`AGENTS.md` first. All changes belong there, in `task-status-cycler`, its tests and
docs. Test in a scratch vault only. Never edit files in Bryan's vault by hand.

## The problem

Bob writes a lot after your words. The bead's own task shows why that matters.

```markdown
- [/] #task Add more intuitive … note bullets! [💡](https://keep… "Open in Google Keep")
  [[agents/2026/bob-cli-17w|🤖 bob-cli-17w]] [created_at:: 2026-12-26T09:43]
  [created::2026-12-26] ^more-intuitive-i
```

Stock `A` puts the cursor after `^more-intuitive-i`, where typing breaks the block ID.
Stock `I` puts it before the `-`, where typing breaks the task. In the vault today,
7,004 of 7,008 task lines end in something Bob wrote, so `A` is wrong on nearly all of
them.

## What Bryan gets

`⟦ ⟧` marks the text edges. `I` and Ctrl+A go to `⟦`. `A` and Ctrl+E go to `⟧`.

```text
- [/] #task ⟦Add more intuitive … note bullets!⟧ [💡](…) [[agents/…|🤖 …]] [created_at:: …] [created::…] ^more-intuitive-i
	- *2026-12-26 10:00* — ⟦a note you wrote⟧ [created::2026-12-26]
```

| Key          | Mode   | Goes to                                                      |
| ------------ | ------ | ------------------------------------------------------------ |
| `I`          | Normal | Insert mode at the start of your text                        |
| `A`          | Normal | Insert mode at the end of your text                          |
| Ctrl+A (Mac) | Insert | Start of your text. If already there, column 0               |
| Ctrl+E (Mac) | Insert | End of your text. If already there, the real end of the line |
| `gI`         | Normal | Column 0, as in stock Vim (unchanged)                        |

- **Double press always reaches the real edge.** From either end on that side, stay at
  or go to the real edge. From anywhere else, go to the text edge. No timer or memory of
  the last key. After `A`, one Ctrl+E is enough.
- **`.` works across tasks.** `A` + ` (urgent)` + Esc, then `j.`, appends at the end of
  the next task's text. Counts (`3A!`), macros, and undo behave as in stock Vim.
- **Keep the chips folded.** Stop just before the space leading into the date chips and
  icon links so they stay folded while you type.
- **These keys only move the cursor.** They never edit the note, show a notice, or add a
  setting.

## Whose text is it?

Use the new edges on `#task` headlines and note bullets. A note can be a plain list item
anywhere, including a notebook, a quote or under another note. Keep stock keys on other
checkboxes, including requirements, and on managed rows and drawer headers. Notes under
requirements, drawers and answers still count.

| On the line                                                                           | `#task` line                                   | Note bullet                             |
| ------------------------------------------------------------------------------------- | ---------------------------------------------- | --------------------------------------- |
| Indent, `>` marks, list marker, checkbox                                              | skip                                           | skip                                    |
| Tags at either edge                                                                   | skip all (`#task #gtd #pre`, `#agent`, `#off`) | skip only `#hide`; other tags are words |
| `**0900-0930**` leading an Event Task                                                 | skip                                           | text                                    |
| Note stamp lead, `*2026-12-26 10:00* — ` or signed                                    | skip                                           | skip                                    |
| Properties at either edge, `[key:: value]` or `(key:: value)`                         | skip                                           | skip                                    |
| Trailing link whose whole label is an icon, such as `[💡](…)`, `[📅](…)`, `[[…\|🔖]]` | skip                                           | skip                                    |
| Trailing agent link, `[[agents/…\|🤖 …]]`                                             | skip                                           | text                                    |
| Trailing `^block-id`                                                                  | skip                                           | skip                                    |

Keep the words and their Markdown, including links with words in them, bold text, inline
code (even `` `[x:: y]` ``) and fields in the middle of a sentence.

- If nothing is skipped at the end of a line, `A` and Insert mode Ctrl+E are stock.
- If a task has no words yet (`- [ ] #task  [created::…]`), both edges are the spot
  right after `#task `, the same place `O` leaves the cursor. If only one space is left
  there, typing touches what follows, as `i` does today. Never insert a separator for
  the user.
- Prose, frontmatter and fenced code keep today's behavior. The optional Normal mode
  Ctrl bindings below are the one exception.
- Visual mode `I` / `A`, and Ctrl+Shift+A / Ctrl+Shift+E, are unchanged.

Ctrl+A and Ctrl+E use CodeMirror's Mac bindings (including iPad). That's where these
keys already move to line edges. Leave Select All and the reading-view toggle alone on
Linux and Windows. With Vim off, nothing changes.

The row rules follow `decisions:task-block-anatomy`, `decisions:task-owned-sase-blocks`,
`decisions:task-reqs-are-met-with-their-task`, `decisions:drawers-keep-their-names`,
`decisions:questions-file-before-done`,
`decisions:task-lines-carry-birth-and-close-minutes`,
`decisions:requirements-carry-their-birth-minute`,
`decisions:task-log-entries-are-stamped-at-write`,
`decisions:calendar-events-are-daily-note-event-tasks`.

## Build it

Add two fragments to `plugins/task-status-cycler/src/`, listed in `fragments.json` after
`199g-open-line-req-stamp.js` and before `200-install-methods.js`. Export the helpers
for tests, add the mixin to `200-install-methods.js`, then run `npm run build`.

### 1. `199h-task-text-span.js`: find the text (pure)

`cyclerTextSpan(line)` returns candidate `{ start, end }` offsets in UTF-16, or `null`
for a non-list line. The version below ran read-only over 119,133 list items in the
vault with no invalid spans and averaged well under 0.1 ms per line. Use it with the
corrections below. The editor checks which rows qualify in step 2.

```js
const TEXT_SPAN_HEAD_RE = /^[ \t]*(?:>[ \t]*)*(?:[-+*]|\d+[.)])(?:[ \t]+|$)(?:\[[^\]\n]\](?:[ \t]+|$))?/;
const TEXT_SPAN_TASK_RE = /^[ \t]*(?:>[ \t]*)*(?:[-+*]|\d+[.)])[ \t]+\[[^\]\n]\][ \t]+(?:.*[ \t])?#task(?=[ \t]|$)/;
const TAG = "#(?!\\d+(?:[ \\t]|$))[\\p{L}\\p{N}_/-]+";
const FIELD = "\\[[A-Za-z][\\w-]*::(?:\\[\\[[^\\]\\n]*\\]\\]|[^\\[\\]\\n])*\\]|\\([A-Za-z][\\w-]*::(?:\\[\\[[^\\]\\n]*\\]\\]|[^()\\n])*\\)";
const ICON = "(?:\\p{Extended_Pictographic}[\\uFE0E\\uFE0F\\u200D\\u{1F3FB}-\\u{1F3FF}]*)+";
const ICON_LINK = `\\[${ICON}\\]\\((?:[^\\s()]|\\([^\\s()]*\\))*(?:[ \\t]+"[^"\\n]*")?\\)|\\[\\[[^\\[\\]|\\n]*\\|${ICON}\\]\\]`;
const AGENT_LINK = "\\[\\[agents/[^\\[\\]\\n]*\\]\\]";
const BLOCK_ID = "\\^[A-Za-z0-9-]+";
const lead = (source) => new RegExp(`^(?:${source})(?=[ \\t]|$)`, "u");
const tail = (source) => new RegExp(`(?:^|[ \\t])(?:${source})$`, "u");
const LEAD_TAG = lead(TAG), LEAD_HIDE = lead("#hide"), LEAD_FIELD = lead(FIELD);
const TASK_TAILS = [BLOCK_ID, FIELD, TAG, ICON_LINK, AGENT_LINK].map(tail);
const ITEM_TAILS = [BLOCK_ID, FIELD, "#hide", ICON_LINK].map(tail);

function cyclerTextSpan(line) {
  const head = TEXT_SPAN_HEAD_RE.exec(line);
  if (!head) return null;
  const isTask = TEXT_SPAN_TASK_RE.test(line);
  const hasClock = isTask && parseEventTaskClockSpan(line) !== null;
  const skipBlank = (at) => at + /^[ \t]*/.exec(line.slice(at))[0].length;
  let start = head[0].length;
  let leadEnd = start; // where typing goes when no text is left
  for (;;) {
    const rest = line.slice(start);
    const token = (isTask ? LEAD_TAG : LEAD_HIDE).exec(rest);
    const stamp = token ? 0 : cyclerTextStampLength(rest);
    const clock = !token && !stamp && hasClock && /^\*\*\d{4}-\d{4}\*\*/.test(rest) ? 13 : 0;
    const length = token ? token[0].length : stamp || clock;
    if (!length) break;
    leadEnd = Math.min(line.length, start + length + (stamp ? 0 : 1));
    start = skipBlank(start + length);
  }
  let end = line.trimEnd().length;
  let peeled = false;
  while (end > start) {
    const text = line.slice(start, end);
    const hit = (isTask ? TASK_TAILS : ITEM_TAILS).map((re) => re.exec(text)).find(Boolean);
    if (!hit) break;
    peeled = true;
    end = start + text.slice(0, hit.index).trimEnd().length;
  }
  if (end <= start) return { start: leadEnd, end: peeled ? leadEnd : line.length };
  // Leading properties go last, so an empty task never loses its own stamps to them.
  for (let field; (field = LEAD_FIELD.exec(line.slice(start, end))); ) {
    const next = skipBlank(start + field[0].length);
    if (next >= end) break;
    start = next;
  }
  return { start, end: peeled ? end : line.length };
}
```

- Use `text.length - stripNoteStamp(text).length` for `cyclerTextStampLength`.
  `021-note-stamp-twin.js` already handles signed and unsigned leads.
- After peeling the tail, keep skipping tags and stamps as well as fields at the front.
  In `- [ ] #task [type:: DEV] #off Fix it [created::2026-12-26]` the text starts at
  `Fix`. Keep the empty `O` case above the final pass.
- Skip only the one clock validated by `parseEventTaskClockSpan` in
  `061-event-task-clock.js`. A second clock in the title is text.
- Prefix every new constant and helper because fragments share one script scope.

Put the double-press rule in `cyclerTextEdge(span, edge, ch, lineLength)`. For Ctrl+A
use `span.start` and `0` for `text` and `real`. For Ctrl+E use `span.end` and
`lineLength`. Return `ch === text || ch === real ? real : text`.

### 2. `199i-task-text-keys.js`: wire the keys

**Which lines count.** Share one check across all four keys. Use
`getEditorViewFromEditor(cm)` for Vim. Cache the Markdown index in a `WeakMap` keyed by
`view.state.doc`. Look up each cursor's zero-based line separately. Build the index only
if the candidate would change where the key lands.

- Use `taskFenceFrontmatterEnd` and `taskMarkdownIndex` in `021b-task-fences-twin.js`.
  Exclude frontmatter and `fenced` lines. The `live` check in
  `cyclerReqTypingBlockedLine` also rejects every quote. For quoted lists, check fences
  within the quote with the quote prefix removed. Keep original offsets.
- Skip non-task checkboxes and horizontal rules like `- - -`. Under a task use the
  index's `parents` and `tasks` with `taskBlockClassifyChild` on direct children.
  Exclude managed links, wires, log headers and their log entries, answers, warnings and
  drawer headers. Don't skip the notes below an answer or drawer. Leave the shared twins
  alone.

**`I` and `A`.** Call `registerTaskTextVimMappings(vim)` from `registerVimMappings()` in
`140-plugin-vim.js`. Define two actions and map them with
`vim.mapCommand(key, "action", name, {}, { context, isEdit: true })`.

Give each mapping its own `context = new String("normal")`, as in
`bob-navigation-hotkeys/src/544g-plugin-agent-walk-keys.js`. Vim matches contexts
loosely but unmaps by identity. Save the adapter, key and context for each successful
map. On partial failure or unload, unmap just those pairs once on that adapter. Plain
`unmap("I", "normal")` can remove a later user mapping or stock `I` after a map reset.

In each handler `(cm, actionArgs, vimState)` follow these steps.

1. Leave a read-only editor alone. Compute the target from the current line, even on
   repeat. If the line doesn't qualify or lookup fails, use the stock column. For `I`
   that's the first non-blank or line length on whitespace alone. For `A` it's line
   length.
2. Save `vimState.lastEditActionCommand` and `vimState.lastEditInputState`.
3. `cm.setCursor(line, ch)`, then `this.enterVimInsertMode(cm)`.
4. If `vimState.insertMode` is true (the helper returns nothing), restore both values
   and set `vimState.insertModeRepeat = actionArgs.repeat || 1`.

Step 4 keeps `.` and counts working. Entering through `i` would otherwise record a plain
`i`. The original handler prototype ran against `@replit/codemirror-vim` 6.4.0, where
`.`, `2.`, `3A!`, macros, `gI`, Visual `A`, and unmapping all passed. Attaching a motion
to the stock insert action does not work, because the engine copies the action's
arguments before the motion runs. Check for `vim.handleKey` and `vim.unmap` before
overriding any key.

Do not call `flushPendingTaskSettleBeforeCommand` here. Stock `I` and `A` do not, and
doing so would end the creation session that `O` opens.

**Ctrl+A and Ctrl+E.** In `110-plugin-lifecycle.js`, register a `Prec.high` editor
keymap next to `registerCyclerReqTyping()` with `{ mac: "Ctrl-a", run }` and
`{ mac: "Ctrl-e", run }`. Check the mode directly. Keymap priority alone doesn't tell us
which handler runs first.

- Return `false` unless `view.cm?.state?.vim?.insertMode` is true. Also fall through
  while composing, in Replace mode (`view.cm.state.overwrite`), or when no eligible
  cursor has a text edge different from the real edge.
- Otherwise apply the rule to each selection head. Use the real edge on other lines.
  Preserve the main cursor and dispatch one selection-only transaction with
  `scrollIntoView: true` and `userEvent: "select"`. Consume the key even at the real
  edge.

> [!decision] ctrl_keys_mode = insert Nothing more to do.

> [!decision] ctrl_keys_mode = both Also map `<C-a>` and `<C-e>` as Normal actions with
> the same cleanup. Gate these mappings on the same Mac and iPad platforms as the editor
> keymap, including `navigator.platform === "MacIntel"`. Vim mappings have no `mac`
> option. Stay in Normal mode and leave the last edit alone. Use `cyclerTextEdge` with
> the start of the last character for each end (`findClusterBreak` from
> `@codemirror/state`, backwards, so we never split an emoji). Clamp an empty span to
> its start and all columns to the last character, or 0 on an empty line. On all other
> rows, including prose and code, go to 0 or the last character. Document the loss of
> increment and scroll in every note.

## Tests

Add `scripts/test-task-status-cycler-task-text-keys.cjs` to the `test:unit` list in
`package.json`.

- **Spans.** Check exact start and end offsets. One case per row of the table above,
  plus the bead's own line, mixed leading fields and tags, an empty `O` scaffold with
  one and with two stamps, `[root:: [[sase]]]`, a URL containing `(b)`, `page #4` (not a
  tag), `ask #work` on a note (kept) and on a task (skipped), a quoted task, a numbered
  item, a bare `- `, a signed note, a malformed stamp, an invalid clock, a second clock
  in an event title and wrapped prose (`null`).
- **Always true.** For every non-null span, `0 <= start <= end <= line.length`. From
  every column check the first Ctrl press against the rule and the second against the
  real edge. Check that a third stays there.
- **Through both handlers.** In one document mix frontmatter, a task, an ordinary and a
  quoted fence, a quoted task, a managed log, a checkbox, `- - -` and notes under a req,
  drawer and answer. Check each landing, then add a fence and check again.
- **Fake Vim.** Have `i` overwrite both edit fields and the count. Verify restoration,
  whitespace-only lines, read-only mode and no settle. Model unmapping as in
  `scripts/test-navigation-agent-walk.cjs`. Test partial registration, a later remap, a
  map reset and double unload.
- **Keymap.** Follow the `- [` typing tests. Check mixed cursors, a single dispatch, no
  edits and fallthrough on prose, composition, Vim off and other modes.

Add `scripts/obsidian-task-text-keys-e2e.cjs`, with a `test:e2e:task-text-keys` script
and a `--self-test`, modeled on `scripts/obsidian-vim-yank-flash-e2e.cjs` and its
scratch vault. Run the self-test in `test:unit`. Obsidian bundles its own Vim engine.
Send real key events through CDP and assert mode, cursor and exact note bytes.

- Type a marker with `I` and `A` on the bead's line, a stamped note and indented prose.
  Press Esc and use `.` on a task with different text and suffix lengths. Check `3A!` +
  Esc, undo, a recorded macro, `gI` and Visual `I` and `A`.
- Check native Linux shortcuts first. Then set `navigator.platform` to `MacIntel` before
  scripts load with `Page.addScriptToEvaluateOnNewDocument` and reload the scratch page
  as in `scripts/obsidian-startup-smoke.cjs`. Report this as Mac keymap emulation. Check
  Ctrl+A and Ctrl+E from mid-text, right after `I` and `A`, and inside the suffix. Check
  both presses and unchanged Shift variants.
- With `insert`, verify Normal increment and scroll. With `both`, verify Normal movement
  on a task ending in emoji, an empty item and prose. Test the approved choice only.
  Visual mode and Vim off should match the plugin-disabled baseline.
- After `A` in Live Preview, the date chip and icon link are still folded. Save light
  and dark screenshots and look at them.
- Disable, re-enable and disable the plugin. Check stock, new and stock keys again.

Run the end-to-end check on athena (`ssh athena` from another host) against the exact
built files under review. Use `/sase_monitor` for a long run.

## Docs and release

- `docs/task-status-cycler.md`: add `### I, A, Ctrl+A and Ctrl+E` after the `o` and `O`
  section, with the key table, the "whose text" table, the double-press rule, and the
  macOS note.
- `docs/develop/deployment.md`: add the new end-to-end check to "Obsidian upgrade
  check", since the handler relies on Vim engine internals.
- `manifest.json`: version 1.74.0 (or the next free minor), plus one sentence in the
  description. Run `npm run docs:gen`.

## Finish

1. In `bob-plugins`: `npm ci`, `npm run build`, `npm test`, `npm run validate`, and
   `npm run docs:check`.
2. From that checkout, deploy with
   `bob plugins sync --repo "$PWD" --no-pull -p task-status-cycler`. If it refuses to
   overwrite another build, follow that repo's `AGENTS.md`. Never pass `-F` on your own.
3. Record the return, then close the bead:

   ```bash
   sase bead return bob-cli-17w -o done \
     -s 'Vim I and A and Mac Ctrl+A and Ctrl+E stop at your words on task headlines and note bullets' \
     -v 'On a task press A, type ! and press Esc. Press . on another task. On Mac try Ctrl+E twice from mid-text in Insert mode.' \
     -e "$PLUGIN_COMMIT"
   sase bead close bob-cli-17w --note "<what you verified>"
   ```

Use the actual bob-plugins commit for `PLUGIN_COMMIT`. If there is no SHA yet, use the
bead's `-n` option with the reason. If the athena run cannot be done, say so in the
return and use `-o partial`. Do not claim `.` or the Mac bindings work in Obsidian
without it.

## Done when

- On the bead's own line, `A` lands right after `bullets!` and `I` right before `Add`.
- On a signed note, both insertions leave the stamp and trailing fields intact.
- On Mac, two presses of Ctrl+A or Ctrl+E reach the real edge from every column in the
  approved modes.
- `.` after an `A` edit lands at the end of the next task's text in real Obsidian.
- Prose, code fences and frontmatter keep stock behavior except for the optional Normal
  Ctrl bindings. Visual mode and non-Vim editing are unchanged.
