---
tier: tale
title: Make Enter flag the bank row, and file the flag task below the status row
goal:
  Ctrl+Enter, Alt+F, Enter flags a bank row without the mouse, returns to a Category
  card that shows it flagged, and files the task below the note's status-count row.
size: medium
proposed_by: bbugyi200.apollo.bob-cli-12t--review
proposed_with: codex/gpt-6.3-astra
bead: bob-cli-12t
create_time: 2026-12-22 08:36:32
status: wip
---

- **BEAD:**
  [bob-cli-12t](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-12t/README.md)

# Make Enter flag the bank row, and file the flag task below the status row

For `bob-cli-12t`. Open the linked `bob-plugins` repo with `/sase_repo`.

## What went wrong

Ctrl+Enter opens Category and Alt+F opens Flag. Three Enter presses do nothing. Clicking
**Flag rows** dims the buttons for about three seconds, then succeeds. Category returns
without `⚑ flagged`. In `cash.md` the task splits `## Tasks` from its status-count row.

Keep the `cash` default, bidirectional links and read-time flag status from
`decisions:flagged-bank-rows-link-to-flag-tasks`. Flagging leaves the checkbox and
category alone. Enter stays and Shift+Enter jumps. Follow
`decisions:q-and-ctrl-bracket-mirror-esc` for closing each layer.

## Changes in bob-plugins

Edit the sources under `plugins/bob-ledger-tools/src/` and rebuild `main.js`.
`241oc-plugin-bank-flag-mixin.js` has 985 of the allowed 1000 lines. Put new helpers in
a smaller flag fragment or add one to `src/fragments.json`.

### 1. Keep focus and handle Enter once

Obsidian focuses the first row's remove button after `onOpen` selects the title. At 3.2
s the button has a focus ring. At 3.4 s the existing-task count changes from 1 to 0. The
list response rebuilds the card, losing focus and leaving Enter out of reach of the
`contentEl` listener.

- Call `modal.focusPrimaryControl(true)` immediately after `modal.open()` returns in
  `bankFlagOpenModal`. Even a quick Enter should submit with every row intact.
- In `241ob-plugin-bank-flag-modal.js`, keep the task list and selection current, but
  update only the count in **New task** mode. Preserve typing and any open `[[` popup.
  When `paint()` must rebuild, restore the focused control and selection using
  `data-flag-*` attributes. Fall back to the primary field if the control is gone.
- Route keys through one `scope.register(null, null, …)` handler **before**
  `bobCardWireCloseKeys`, whose `true` return stops later handlers. Return `false` for
  keys consumed by `handleKeyDown` and `undefined` otherwise. Keep the DOM listener only
  as a fallback and unregister on close. Preserve picker, completion, text input and
  intentional button activation.
- Override `onEscapeKey` as Category does. Obsidian binds Escape before `onOpen`, so
  replace the late Escape registration. Route Esc, Ctrl+[ and non-typing `q` through the
  same back-out action, one layer at a time.

### 2. Show progress and prevent a second action

Show `Flagging…` or `Appending…` on the chosen button. While busy, consume keys and
block edits, clicks and dismissal, including both `×` buttons, the backdrop and **Open
existing**. Ignore late list updates until the write finishes. On failure restore the
controls, draft and focus.

### 3. Show the right flag on Category

Even a fully reloaded editor misses the chip. `bankCategoryContextAt` copies
`token.flagged`, which covers only bare `⚑` and `!!`. The parser puts links in
`token.flagLinks`. The existing refresh test checks the link count and skips painting.

In `248-plugin-bank-category-card-actions.js` and `247-plugin-bank-category-card-ui.js`,
derive the header on open, refresh and `setReport` from the current row. Reuse
`bankFlagChipModelsForRow` with the row path, matching report row and
`bankFlagResolveLink` fallback. Show `⚑ flagged` for a bare mark or any open or missing
target. Done and cancelled links alone stay clear. A stale report must neither hide a
new link nor flag an unrelated row when the basket was used.

### 4. Keep the next edit safe

The code also exposes a race. `bankFlagModalClosed` can read the old buffer before
Obsidian reloads. Filing then risks losing the link. After reload an ID-less row with an
old capture fails the exact-line check.

- After bob succeeds, keep Flag busy in `bankFlagCommit` until the affected Category
  editor catches up. Verify the month's disk bytes against `write_images[].after_sha256`
  and compare the editor with `snapshotServiceSameText`. Check immediately, then every
  50 ms for up to 1.5 s. Never call the pre-write flush again. Skip the wait for an
  untouched month.
- Refresh the same row's context and exact line before filing. If the editor times out,
  the read fails or the row can't be verified, close the stale Category card and advise
  reloading. Keep the success notice and guarded Undo. Never retry the write. After a
  successful Undo, refresh any still-open Category card against the restored month so
  the chip and captured line agree again.
- For a same-tab jump through Shift+Enter, **Open task** or **Open existing**, dismiss
  the originating Category card. Preserve jump history. Pass `skipPendingSave: true` to
  `bankOpenMonthPathAtLine` when opening the just-written task so a stale task pane
  cannot save over it.

## Changes in bob-cli

`insert_task_at_top` in `src/native/bank/flag.rs` inserts immediately after the heading.
In `src/native/capture/sections.rs`, expose a small `pub(crate)` helper using
`line_spans`, `markdown_headings` and `tasks_heading_end_after_badge_row`. Select the
first level-two `Tasks` heading outside frontmatter and fences. `tasks_section()`
accepts any level, so using it directly could put a task under `### Tasks`. Leave
capture behavior unchanged.

Insert below the optional legacy comment and full count row, before existing tasks. Keep
a blank line on each side, preserve line endings and create `## Tasks` if absent. Leave
append mode and count updates to their existing paths. Document the placement in
`docs/bank.md` under `flag`.

## Regression tests

In `scripts/test-ledger-tools-bank-flag.cjs` and
`scripts/test-ledger-tools-bank-flag-cards.cjs`, model Obsidian's initial Escape
binding, focus after `onOpen` and focus loss to `body` on removal. Dispatch matching
scope handlers in order, stopping on a defined result. Only unconsumed events reach the
DOM and native button actions.

- Open through the plugin. Check title focus before and after a delayed list reply.
  Press Enter in each case and from `body`. Each run submits once with all rows. Test
  Shift+Enter and both open buttons, including Category dismissal.
- Check focus and caret after a home change, failed submit and two ArrowDown presses in
  append mode. Test popup completion, layered close keys, typing `q` and a busy card
  with a late reply, repeated Enter, Esc and clicks.
- Assert the **rendered chip** with an already fresh editor, a stale report, mixed
  statuses, closed-only links, bare marks and a basket excluding this row.
- Delay editor reload by 100 ms. File imported and ID-less rows and check the saved
  lines retain the link. If reload never arrives, verify Category closes at the deadline
  without saving or retrying. Test Undo with Category still open.

In `flag.rs`, check exact ordering with a real four-chip row, with and without a legacy
marker or following blank line. Cover CRLF, a count row at EOF, decoys in YAML, fences
and `### Tasks`, and notes missing the row or the whole section.

## Verification and delivery

1. In bob-plugins run `npm ci`, `npm run build`, `npm run validate`,
   `npm run docs:check` and `npm test`. In bob-cli run `just check` and
   `just docs-check`. Use `/sase_monitor` for long suites.
2. Use synthetic vaults only. Run `bob bank flag <id> -b <scratch-vault> -d` with the
   built CLI. Check placement before `bob task reconcile` can repair it.
3. Extend `scripts/obsidian-bank-ui-e2e.cjs`. Bind Ctrl+Enter in the fixture and pass
   the modifiers through the key helper. In `obsidian-bank-ui-e2e-lib.cjs` forward stdin
   for `bank flag -i -` to the built CLI in passthrough mode. Run a scratch copy on
   athena under `xvfb-run`. Send Ctrl+Enter, Alt+F, wait for the list reply, verify
   title focus, then press Enter. Check the link, closed Flag card and visible Category
   chip. Report if the live check cannot run.
4. After implementation, deploy with `bob plugins sync` per the plugin repo's
   `AGENTS.md`. Never force an overwrite.
5. Once verified, the implementer records `sase bead return bob-cli-12t` with evidence
   before closing the bead. Tell Bryan to reload Obsidian and try Ctrl+Enter, Alt+F,
   Enter on a waiting row. Placement on the Mac needs the updated CLI.
