---
tier: tale
title: Show every Prose Outline section and make its rows Ctrl+L targets
goal:
  The open Prose Card Outline cabinet lists every section with no inner scroller, and
  Ctrl+L hints each row and jumps to it.
size: medium
decisions:
  finding_hints:
    ask: Should Findings rows with a line become Ctrl+L link-hint targets too?
    default: true
    why:
      Findings share the Outline cabinet and its jump, so one rule covers the whole
      cabinet
    answer: true
  memory_prose_card_glossary:
    ask: Should the glossary:prose-card strand drop its "bounded outline" claim?
    memory:
      - glossary:prose-card
    default: true
    corrects: "`--` or a `to write` chip opens a bounded outline whose rows jump to"
    answer: true
proposed_by: bbugyi200.athena.1k6
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-05 09:26:35
status: wip
---

# Plan: Show every section in the Prose Card Outline cabinet and make its rows Ctrl+L targets

## Goal

This plan implements the vault task `^fix-prose-outline-cabinet` in `~/bob/bob.md` ("Fix
prose note outline cabinet so all sections are shown!"). Its subtask says "The
`<ctrl+l>` keymap should support these outline section links!"

The bug video (`~/bob/vid/20261205_091239.mp4`, Live Preview on `sase_blog_contents.md`)
shows the problem. The measure row reads `15 sections`, but the open Outline cabinet
stops after row `1.8 Tools + Compute`. The remaining rows sit inside a hidden inner
scroller, and macOS hides its scrollbar. Pressing `Ctrl+L` puts hint letters on the
crumbs (`DEV · SASE · SASE_BLOG`) and the walk-rail links, but not on any outline row.

All code changes are in the linked **bob-plugins** repo (open it with
`sase repo open bob-plugins`; read its `AGENTS.md` first). The only bob-cli changes are
the glossary memory strand and its generated docs page (decision
`memory_prose_card_glossary`).

## Root causes (verified)

1. **Clipped outline.** In `plugins/bob-ledger-tools/styles.css` (Prose Card block,
   about line 15013):

   ```css
   .bob-prose-note-card-outline {
     min-width: 0;
     margin-block-start: 0.3em;
     max-block-size: 22em;
     overflow: auto;
   }
   ```

   `proseNoteCardPaintSnapshot` in `src/249p-plugin-prose-note-card-outline.js` already
   paints every section. The CSS bound and the inner scroller are the only reason rows
   are missing. The cabinet drawer around it (`.bob-property-card .bob-cabinet-drawer`,
   a `0fr`→`1fr` grid with `.bob-cabinet-drawer-inner { overflow: hidden }`) grows to
   fit its content, so removing the bound shows every row.

2. **No Ctrl+L hints.** `Ctrl+L` belongs to the third-party **Jump to link** plugin
   (`mrj-jump-to-link` 0.6.2, command `activate-jump-to-link`), not to a Bob plugin. In
   Live Preview and Reading view it collects hint targets with
   `containerEl.querySelectorAll('a, .metadata-link-inner')`. It activates a target by
   dispatching
   `new MouseEvent("click", { bubbles: true, cancelable: true, metaKey: <Shift held> })`
   on the element, and it marks the target with a `.jl-anchor` class
   (`position: relative`) plus an absolutely positioned `span.jl.popover.jl-preview`
   child. Outline rows are `<button class="bob-prose-note-card-outline-row">`, so the
   plugin never sees them. The crumbs, footer links, and every other cabinet row (Prose,
   Branches, Tracks, Records) are `<a>` elements, so those already get hints.

## Governing decisions

- `decisions:cabinets-absorb-catalogs-at-render-time` rejects **nested scrollers**:
  "Traps scroll inside the card and breaks walk and reveal." The outline's `22em` scroll
  box is such a scroller. Removing it brings the Outline cabinet in line with that
  decision. Do not add a different cap, a "show more" fold, or any inner scroller.
- `decisions:prose-notes-are-owned-prose` and the Prose Card's passive contract still
  hold: painting never writes the vault, computes counts, or spawns bob. This change is
  DOM and CSS only.

## Changes (bob-plugins)

`bob-ledger-tools` uses the committed source build. Edit `src/` fragments and
`styles.css`, run `npm run build`, and never hand-edit `main.js`. Each hand-edited
fragment must stay at or below 1000 lines.

### 1. Drop the inner scroller (`plugins/bob-ledger-tools/styles.css`)

- Remove `max-block-size: 22em;` and `overflow: auto;` from
  `.bob-prose-note-card-outline`. Keep `min-width: 0` and the top margin. No rule may
  give the outline, its rows list, or its findings list a `max-height` /
  `max-block-size` or an `overflow: auto|scroll`.
- In the reduced-motion rule
  (`.bob-prose-note-card.is-reduced-motion .bob-prose-note-card-outline, … { scroll-behavior: auto; }`),
  drop the outline selector, because it no longer scrolls. Keep the measure-row
  selector.

### 2. Make outline rows anchors (`src/249p-plugin-prose-note-card-outline.js`)

In `proseNoteCardPaintSnapshot`, create each section row with `doc.createElement("a")`
in place of `"button"`:

- Keep the class `bob-prose-note-card-outline-row`, `data-depth`, the child spans, and
  the `aria-label` (`Jump to <number> <title>`).
- Do **not** set `href`, `data-href`, or the `internal-link` class. Obsidian would then
  treat the row as a vault link, and `propertyCardCabinetBindBodyLinks` / hover-link
  would try to resolve it. The row is an in-note jump.
- Set `role="link"` and `tabindex="0"` so the row is still focusable and is announced as
  a link. Remove `type="button"`.
- Keep the click handler: `preventDefault()`, then
  `options.onJumpSection(section, index)`. Ignore modifier keys. Jump to link sends
  `metaKey: true` when Shift is held, and the row must still jump in place, once.
- Add Enter/Space keyboard activation. Reuse `propertyCardKitBindKeys(node, handler)`
  from `src/240l-plugin-property-card-group-row.js` (fragments share one script scope;
  guard with `typeof … === "function"`, as the codebase does elsewhere), or add an
  equivalent local helper.

> [!decision] finding_hints Apply the same conversion in `proseNoteCardAppendFindings`
> to a finding row that has a line and an `onJumpFinding` handler:
> `<a role="link" tabindex="0">`, the same click/keys behavior, and its existing
> `aria-label`. A finding row without a line stays a non-interactive `div`. If declined,
> findings keep today's `<button>` rows unchanged.

### 3. Anchor styling (`plugins/bob-ledger-tools/styles.css`)

Obsidian styles bare `a` elements (link color, underline, and `.markdown-rendered a` in
Reading view). Make the anchor rows look exactly like today's button rows in both Live
Preview and Reading view:

- Scope the rules under `.bob-prose-note-card` (for example
  `.bob-prose-note-card a.bob-prose-note-card-outline-row`). Set
  `text-decoration: none`, the existing `color: var(--text-muted)`, and the existing
  hover/focus-visible `var(--text-normal)`, with enough specificity to beat the theme's
  link rules. Keep `display: grid`, the three-column template, depth indents, and the
  `:has(.bob-prose-note-card-outline-summary)` two-line layout working on `a`.
- Add a visible `:focus-visible` ring that matches nearby card controls
  (`outline: 2px solid var(--interactive-accent)`, with an offset that stays inside the
  drawer's `overflow: hidden`, for example a negative or `0` offset).
- If `finding_hints` is accepted, do the same for `a.bob-prose-note-card-finding`, which
  today relies on `button.bob-prose-note-card-finding` rules for cursor and hover.
- Jump to link adds `.jl-anchor { position: relative }` and an absolute hint span at the
  row's top-left. Absolutely positioned children do not take a grid cell, so the row
  layout must not shift while hints show. Confirm this in the e2e screenshot.

### 4. Unit tests (`scripts/test-ledger-tools-prose-note-card-stub.cjs`)

Extend the existing outline tests (the `MiniNode` DOM already records tag names,
attributes, and listeners):

- Section rows are `tagName === "A"`, with `role="link"` and `tabindex="0"`, no `href`,
  no `data-href`, and no `internal-link` class. All rows paint for a snapshot with many
  sections (for example 30, mixed depth 1/2): none are dropped.
- `dispatch("click", { metaKey: true })` on a row calls `onJumpSection` exactly once
  with that row's index. Enter and Space keydowns call it too. Other keys do not.
- If `finding_hints` is accepted, a finding row with a line is an `A` with the same
  behavior, and a finding without a line stays a `DIV`.
- A CSS guard reads `plugins/bob-ledger-tools/styles.css` (several tests already read
  `styles.css`) and asserts that no rule whose selector targets
  `.bob-prose-note-card-outline`, `.bob-prose-note-card-outline-rows`, or
  `.bob-prose-note-card-findings` declares `max-block-size`, `max-height`, or
  `overflow: auto|scroll`. This guards against a nested scroller coming back.

### 5. Real-Obsidian acceptance (`scripts/obsidian-note-cards-e2e.cjs`)

The current `prose-article-legacy.md` fixture has 12 headings. That can fit under the
old 22em cap, so it does not reproduce the bug. Add a long fixture to
`scripts/fixtures/note-cards/`, for example `prose-long-outline.md`: a numbered prose
note shaped like the video's note, with at least 30 sections, depth-1 parents with
several depth-2 children, and some section summaries so rows are taller. Register it in
the runner's fixture list and keep every existing case's expectations intact. In Live
Preview, with the Outline cabinet opened via `--`:

- Record `prose-outline-shows-all-sections`. Every `.bob-prose-note-card-outline-row`
  count equals the measure row's `N sections`. The outline's computed `overflow-y` is
  `visible` and its `max-height` is `none`, and `scrollHeight <= clientHeight + 1`. The
  last row's bounding rect bottom is at or above the cabinet drawer's bottom (not
  clipped).
- Record `prose-outline-link-hint-targets`. Reproduce Jump to link's discovery contract
  inside the page:
  `view.currentMode.editor.containerEl.querySelectorAll('a, .metadata-link-inner')`
  contains every outline row. Dispatch
  `new MouseEvent('click', { bubbles: true, cancelable: true, view: window, metaKey: false })`
  on the last section's row, then assert that the editor cursor line is that section's
  heading line. Repeat with `metaKey: true` (Shift-held hint): the cursor lands in
  place, the active file is unchanged, and no new leaf opens.
- Take a light screenshot of the expanded long outline with the report, plus one with
  `.jl-anchor` and a `span.jl.popover.jl-preview` injected on two rows. This checks that
  hint badges sit on the rows without moving them.

Update `scripts/test-obsidian-note-cards-e2e.cjs` (the offline `--self-test` suite) for
any new case names or fixture-list changes. Run the real acceptance as
`docs/develop/validation.md` describes:
`xvfb-run -a node scripts/obsidian-note-cards-e2e.cjs -o <dir> -r <report>`. Review the
per-case verdicts and screenshots. If the run is long, use `/sase_monitor`; do not end
the turn to wait for it.

### 6. Docs (`docs/prose-card.md` in bob-plugins)

- In the Outline paragraph, replace "expands a bounded outline" with wording saying the
  open Outline cabinet lists every section in place with no inner scroll; the card
  grows, and `--` closes it.
- Add one sentence: outline rows (and, if `finding_hints` is accepted, findings that
  name a line) are anchors, so link-hint tools such as Jump to link (`Ctrl+L` in Bob's
  vault) label each visible row, and choosing a hint jumps the same way a click does.
- bob-cli's `docs/reference/plugins/` is a git-ignored mount of this directory, so do
  not edit it in bob-cli. Run `npm run docs:check` in bob-plugins.

### 7. Build, verify, deploy (bob-plugins)

```bash
npm ci            # only if node_modules is missing or the lockfile changed
npm run build
npm run build:check
node --test --require ./scripts/hermetic-bob-env.cjs scripts/test-ledger-tools-prose-note-card-stub.cjs scripts/test-ledger-tools-cabinets-prose.cjs scripts/test-obsidian-note-cards-e2e.cjs
npm test          # full gate: build check, docs inventory, unit, perf
npm run docs:check
bob plugins sync
```

The repo does not require a manifest version bump for this change; recent ledger-tools
fixes did not bump it. If `bob plugins sync` refuses an overwrite, follow the
bob-plugins `AGENTS.md` procedure exactly (never pass `-F` on your own).

## Memory (bob-cli)

> [!decision] memory_prose_card_glossary In `sase/memory/glossary/prose-card.md`, change
> the "Fold and title" bullet's "`--` or a `to write` chip opens a bounded outline whose
> rows jump to their sections" so it says the open outline lists every section in place
> (no inner scroll). Change nothing else in the strand. Then run `sase memory init`,
> regenerate the reference glossary with `just docs-gen`, and confirm `just docs-check`
> passes. `docs/reference/glossary.md` must change only in the Prose Card entry. If
> declined, follow `/sase_memory_write`'s Declined Changes rule instead.

## Out of scope

- Reading-view jump behavior. Ctrl+L there now hints rows, and choosing one does exactly
  what a click does today. Do not change `proseNoteCardJumpToSection`.
- The Jump to link plugin itself, vault hotkeys, and `~/bob/bob.md`. Leave the vault
  task for Bryan to close.
- Other cards' cabinets. No other in-card cabinet body has a nested scroller. Modal
  stages, such as the album schema stage and bank setup card, are not cabinets.

## Acceptance

- In Live Preview on a 15+ section prose note, opening the Outline cabinet shows every
  section row with no inner scrollbar. The cabinet grows, and `--` still closes it.
- `Ctrl+L` puts a hint letter on every visible outline row (and on findings rows with a
  line, if chosen). Typing a row's letter moves the cursor to that section's heading,
  same as clicking it, including with Shift held.
- Tab focus reaches each row, and Enter/Space jumps to it. Rows look the same as before:
  no underline and no link color.
- Unit tests, `npm test`, `npm run docs:check`, the real-Obsidian note-cards acceptance
  (including the two new cases), `bob plugins sync`, and, with the memory decision,
  `just docs-check` in bob-cli all pass.
