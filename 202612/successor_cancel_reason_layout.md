---
tier: tale
title: Keep the successor card's cancel reason field readable
goal:
  The inline cancel and drop reason field keeps its full width while suggestions are
  open below it.
size: small
proposed_by: bbugyi200.apollo.ir
proposed_with: claude/opus
create_time: 2026-12-14 08:11:50
status: wip
---

# Plan: Keep the successor card's cancel reason field readable

Source task: `^fix-cancellation-reason-prompt` in `~/bob/bob.md`, with screenshot
`~/bob/img/20261214_075915.png`.

## Problem

In Obsidian's successor card ("Pull in successors of …"), `Ctrl+Shift+X` opens the
inline "Why cancel? (optional)" field. After two typed characters the field collapses to
a sliver. You can't read what you are typing, the `USED BEFORE · NO MATCH FOR "…"`
heading takes over the line, and the `↵ · Esc back` hint runs off the right edge of the
row.

## Root cause

`successorRenderReasonEditor` in bob-plugins
(`plugins/bob-navigation-hotkeys/src/206d-successor-picker-verdict-render.js`) puts
three children in `.bob-successor-reason`: the input, the band host
(`.bob-successor-reason-recall-host`), and the hint. `styles.css` lays that wrapper out
as one non-wrapping flex row, written before the band existed. When Log Recall added the
band host (`7eb0685a`), the host got no layout rule of its own, so:

- the band sits beside the input instead of under it;
- its heading is `white-space: nowrap` and repeats the whole draft, so the host refuses
  to shrink and gets wider with every typed character;
- the input is the only child allowed to shrink (`min-width: 0`), so it gives up all its
  width.

The `[[` LINK band and the `((` task band open in the same host and squeeze the field
the same way. A requirement's inline **Drop** reason uses the same editor, so it has the
bug too.

The other navigation, block-id-prompt, and task-status-cycler prompts that attach this
band put its host in a block or column layout. This is the only one that puts it in a
row.

I measured this in headless Chromium, using the real `styles.css` and the editor's DOM
shape in a 1000px-wide card. No repo files were changed.

| State                       | Input today | Input with the fix | Hint past the edge today / fixed |
| --------------------------- | ----------- | ------------------ | -------------------------------- |
| Empty, band hidden          | 823px       | 831px              | 0 / 0                            |
| Long draft, no match        | **18px**    | 831px              | 158px / 0                        |
| Match with a long phrase    | **18px**    | 831px              | 1133px / 0                       |
| LINK band with a long title | **57px**    | 831px              | 0 / 0                            |

In a 500px card, every state with a band open goes from 18px to 331px. With the band
hidden, the row height does not change (73px before and after).

## Fix

All code changes are in the linked repo **bob-plugins**. Open it with `/sase_repo` and
read its `AGENTS.md` first.

### 1. Layout: `plugins/bob-navigation-hotkeys/styles.css`

Replace the flex row with a two-row grid: the field and its hint on the first row, the
band host across the full width below. The DOM, fragments, and key handling stay as they
are.

```css
/* The field and its hint share the first line. The band host (USED BEFORE,
   LINK, task links) always opens below at full width: its nowrap heading
   repeats the draft, so beside the field it would squeeze the field shut. */
.bob-successor-reason {
  display: grid;
  grid-template-columns: minmax(0, 1fr) auto;
  grid-template-areas:
    "input hint"
    "band band";
  align-items: baseline;
  column-gap: var(--size-4-2);
  margin-top: 2px;
}

.bob-successor-reason-input {
  grid-area: input;
  width: 100%;
  min-width: 0;
}
.bob-successor-reason-recall-host {
  grid-area: band;
  min-width: 0;
}
.bob-successor-reason-hint {
  grid-area: hint;
  white-space: nowrap; /* keep color and size */
}
```

Two details matter:

- Use `column-gap`, not `gap`. A row gap would add 8px under the field while the band is
  hidden.
- Give the visible band a small top margin (`var(--size-4-1)`) so its border does not
  touch the field. Cover `.bob-log-recall-band` both as the host itself (the fallback
  attach without links) and as a descendant slot, plus `.bob-link-band`. Hidden bands
  are `display: none`, so the margin costs nothing then.

### 2. Regression guards: `scripts/`

- `test-navigation-successor-verdicts.cjs` (runs in `npm test`): add one test that reads
  `styles.css`, as the successor-picker tests already do. Assert that the wrapper is a
  grid with the `"input hint"` / `"band band"` areas and a `minmax(0, 1fr)` first
  column, and that the input, band host, and hint each claim their area. In the same
  test, render the editor and assert that the input, band host, and hint are still
  direct children of the wrapper, since the grid depends on that.
- `obsidian-prose-task-e2e.cjs`, surface S6 (the real successor card): seed `tasks.md`
  with one cancelled task that has a Cancel Log reason, so USED BEFORE has history to
  show. After `walkTasks` returns and before Enter, the long draft matches nothing,
  which is the reported state. Record bounding boxes and check that:
  - the band is visible and starts at or below the input's bottom edge;
  - the input is at least 60% of the wrapper's width;
  - the hint and the band end within the wrapper's right edge.

### 3. Docs and version

- bob-plugins: bump the `bob-navigation-hotkeys` patch version in `manifest.json`
  (2.116.1 → 2.116.2, or the next patch if master has moved), then run
  `npm run docs:gen` to refresh the inventory.
- bob-cli: add one sentence to the band-height paragraph in `docs/log-recall.md`. It
  should say that the band always opens on its own line below the field and never
  narrows it. Do not touch `Cargo.toml` or `CHANGELOG.md`
  (`decisions:bob-cli-releases-ride-a-daily-train`).

## Not changing

- Keys and commit rules. Enter, Esc, `Ctrl+[`, and blur behave as they do now, so
  `decisions:q-and-ctrl-bracket-mirror-esc` still holds. Offers and writes also stay as
  `decisions:unblocked-tasks-are-offered` sets them.
- The shared band's content. It still reserves its three rows on no match, so
  suggestions do not jump while you type. The heading still repeats the draft and now
  ends in an ellipsis when it is too long.
- Bob Mac Capture's own cancel reason. The task is about Obsidian.
- The vault task itself. Bryan closes it after seeing the fix.

## Verification

1. In bob-plugins, run `npm ci` if needed, then `npm test`, `npm run validate`, and
   `npm run docs:check`. In bob-cli, run `just docs-check`.
2. Check the real layout:
   - On a host with Obsidian, run `obsidian-prose-task-e2e.cjs --only S6` as its header
     describes, and look at the light and dark screenshots.
   - On a host without Obsidian, measure the final `styles.css` in headless Chromium for
     the empty, no-match, matching, and LINK-band states at about 1000px and 500px.
     Report that the real-Obsidian check was not run.
3. Deploy from the bob-plugins checkout with
   `bob plugins sync --repo "$PWD" --no-pull -p bob-navigation-hotkeys`. If it refuses
   to overwrite another deploy, follow that repo's `AGENTS.md` and never pass `-F`.
4. Tell Bryan that sync only updates the vault on the host that runs it. His MacBook
   needs its own `bob plugins sync` and a plugin reload before the fix shows there.

## Done when

- The typed reason stays fully readable at the field's normal width while USED BEFORE,
  LINK, or task-link suggestions are open, for both Cancel and requirement Drop.
- The hint stays inside the row, and the row looks the same as today when no band is
  open.
- The new CSS test fails against the old stylesheet and passes with the fix.
