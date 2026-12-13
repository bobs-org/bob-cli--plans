---
tier: tale
title: Make task logs distinct from task drawers
goal:
  In a task block, log headers and log rows read as quiet history that cannot be
  mistaken for a drawer and its notes, in Live Preview and Reading view.
size: small
decisions:
  entry_ink:
    ask: Should the rows inside a log also drop to muted ink, not just the log header?
    choices:
      muted: Log rows recede as history; drawer notes keep full ink
      normal: Only the header changes; log rows read as loudly as drawer notes
    default: muted
    why:
      New drawer notes now carry the same stamp as log rows, so only a dot or tick tells
      them apart
    answer: muted
proposed_by: bbugyi200.athena.1mh
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-13 16:42:07
status: wip
---

# Plan: Make task logs distinct from task drawers

## Why

This plan covers the `^distinct-log-lines` task in `bob.md`: "Make log lines (1 and 2)
distinct from task drawers (3) somehow!" Its screenshot circles the marker glyphs of
`ROTTEN LOG` (1), `WORK LOG` (2), and the `Notes` drawer (3).

The three rows look alike because they share almost everything you notice first:

| Signal       | Drawer `Notes`            | Log `WORK LOG`            |
| ------------ | ------------------------- | ------------------------- |
| Marker       | 0.95em stroke glyph, gray | 0.95em stroke glyph, gray |
| Label size   | body size                 | body size                 |
| Label weight | semibold                  | semibold                  |
| Row text     | full ink                  | full ink                  |

Only the glyph's shape and one step of label ink differ. It is also about to get worse:
notes added to an existing task now lead with the same italic `*YYYY-MM-DD HH:MM* —`
stamp that log rows use (bob-plugins `323972ab`), so even the rows underneath match.

## The design

**A drawer is a section you wrote. A log is history Bob kept. Draw a log one typographic
step below a drawer.**

- **Header label becomes an eyebrow.** `WORK LOG` is set small, tracked, and medium
  weight in muted ink. `Notes` keeps its full-size semibold title. Size, weight, and
  tracking now all differ, so the two separate at a glance.
- **Header glyph shrinks to match.** Each log keeps its own glyph (calendar, wrench,
  stem, circle-slash, loop), drawn at 0.8em and centered in the same 0.95em slot. The
  text column does not move.
- **Log rows recede.** Their text drops to muted ink, so a log reads as one quiet block
  and stamped notes stay in full ink. Links, inline code, and emoji keep their own
  color.

Before and after, rendered in real Obsidian from a scratch copy, in light and dark:
`file:explicit:007f93a61c8ba437dcece6a3` (open it with `sase artifact open`).

The prototype was checked in Live Preview and Reading view in both themes, plus the Live
Preview caret line in light. No Live Preview row changed height, so CodeMirror's layout
is unaffected. The folded state was not rendered; the look test below covers it.

### Rules that keep it reliable

- **Display only.** No Markdown changes, no classifier change, no new vectors, and no
  JavaScript. The existing `data-bob-anatomy-role` attributes already say which rows are
  log headers and log rows, so this is a stylesheet change.
- **Same gate.** Everything sits under `body.bob-task-anatomy-marks`. **Toggle task
  anatomy marks** still restores native Markdown. No new toggle.
- **Steady under the cursor.** On the caret line the native marker and emoji return, as
  they do now, while the label keeps its eyebrow size and rows keep their ink. Moving
  through a block never makes text change size.
- **Drawers do not change.** No drawer rule, glyph, or ink is edited.

### Considered and rejected

- **One shared "history" glyph for every log.** Prototyped: it turns muddy at marker
  size and drops the link to each log's emoji.
- **Only shrinking the label.** Prototyped: the full-size glyph then looks too heavy
  beside it.
- **Rails, washes, cards, or color emoji in the marker slot.** Already rejected by
  `decisions:task-block-anatomy`.
- **Changing the drawer instead.** Its tray is shared with Bob Mac Capture and pinned to
  the requirement diamond's stroke.

### Governing decisions

- `decisions:task-block-anatomy`: closed roles, identity by shape, monochrome glyphs,
  display-only marks, and the dot reserved for notes. All still hold.
- `decisions:drawers-keep-their-names`: drawer titles are untouched.
- `decisions:task-log-entries-are-stamped-at-write`: stamps are untouched.
- `decisions:mac-capture-is-a-thin-client`: no contract changes. Bob Mac Capture's
  agenda already draws log headers smaller and fainter (`.footnote`, tertiary label
  color), so the Mac app needs no work. This brings Obsidian in line with it.

No memory note becomes false, so this plan has no memory step.

## Step 1: Stylesheet (bob-plugins)

Open `bob-plugins` with `/sase_repo` and read its `AGENTS.md`. Edit the "Task anatomy
marks" block in `plugins/bob-ledger-tools/styles.css`. It is hand-edited, not generated.

1. Add these custom properties to the `body.bob-task-anatomy-marks` block:

   | Property                           | Value               |
   | ---------------------------------- | ------------------- |
   | `--bob-anatomy-log-label-size`     | `0.76em`            |
   | `--bob-anatomy-log-label-weight`   | `500`               |
   | `--bob-anatomy-log-label-tracking` | `0.06em`            |
   | `--bob-anatomy-log-label-rise`     | `0.08em`            |
   | `--bob-anatomy-log-glyph-size`     | `0.8em 0.8em`       |
   | `--bob-anatomy-ink-log-text`       | `var(--text-muted)` |

2. **Glyph size.** In both `::before` rules (Live Preview and Reading view), change the
   mask from `center / contain` to `center / var(--bob-anatomy-mask-size, contain)`, in
   the `-webkit-mask` and `mask` lines. Set
   `--bob-anatomy-mask-size: var(--bob-anatomy-log-glyph-size)` on the `log-header` role
   rule.
   - Also set `--bob-anatomy-mask-size: contain` on the base `[data-bob-anatomy-role]`
     rule. In Reading view the log rows are nested inside the header's `li`, so without
     this reset they would inherit the header's glyph size.
   - Keep the `::before` box at 0.95em, so the slot geometry does not move.
3. **Header label.** In the Live Preview `.cm-strong` rule and the Reading view `strong`
   rule for `log-header`, replace `font-weight: 600` with the new weight, and add
   `font-size`, `letter-spacing`, and `vertical-align` (the rise). Keep `--text-muted`.
   The rise centers the label on its glyph.
4. **Folded count.** In both `log-header` `::after` count rules, use the label size and
   rise instead of `0.82em`, so `WORK LOG · 2` reads as one label.
5. **Log rows.** Set `color: var(--bob-anatomy-ink-log-text)` on `log-entry` rows for
   `.cm-line` and `.markdown-preview-view li`.
   > [!decision] entry_ink = muted Do this step. If `entry_ink = normal`, skip it, omit
   > `--bob-anatomy-ink-log-text`, and leave the log-row text checks and wording out of
   > steps 2 and 3.
6. Update the block's lead comment to state the rule: logs are drawn one typographic
   step below drawers.

## Step 2: Tests (bob-plugins)

1. **Stylesheet contract**, in `scripts/test-ledger-tools-task-anatomy-marks.cjs`.
   Assert that the custom properties exist, the base role rule resets the mask size, the
   `log-header` rule sets it, both views use the label properties, and no
   `bob-task-drawer-marks` rule uses any `--bob-anatomy-log-*` property.
2. **Real-Obsidian look test**, in `scripts/obsidian-task-anatomy-look-e2e.cjs`:
   - Add a stamped drawer note to `SOURCE`
     (`    - *2026-11-29 10:11* — Stamped drawer note stays dotted`), so the look-alike
     case is pinned. Assert that it keeps its dot.
   - Make `parseGeometry` use the computed mask size. It reads the `::before` box today,
     so it would keep reporting the old stroke for the smaller glyph.
   - For log headers, expect a 0.95em slot with a 0.8em glyph, and a stroke within 5% of
     the diamond's times `0.8 / 0.95`. Link and wire glyphs keep their current check.
   - Replace the "label is semibold" assertion. On open owners, a log label must be
     smaller, lighter in weight, and lower in ink contrast than the drawer label.
   - Log row text must have lower contrast than drawer note text, and at least 4.5:1
     against the pane, in both themes. The header label must also reach 4.5:1.
   - In Live Preview, a log header row must be the same height as a drawer header row.
   - On the caret line, the header label keeps its small size.
   - With the toggle off, the header label returns to its native size and weight, and
     log rows return to native ink.
   - The existing ladder, fold, emoji, and byte-identity assertions must still pass.

## Step 3: Docs

- **bob-cli `docs/task-anatomy.md`** is the contract page. Read `docs.md` with
  `/sase_memory_read` first, then update:
  - "Log headers read as archive labels": the eyebrow treatment and the rule that a log
    sits one typographic step below a drawer.
  - "One stroke family": log-header glyphs draw at 0.8em, centered in the 0.95em slot.
  - "Hierarchy = actionability": the log-entry tier now covers row text as well as the
    tick. Links, inline code, and emoji keep their color.
  - "Geometry": a small table of the new custom properties and values.
  - "Honest everywhere": label size and row ink hold steady on the caret line.
- **bob-plugins `docs/bob-ledger-tools.md`**: extend the "Task anatomy" bullet to say
  logs are drawn smaller and quieter than drawers.

## Step 4: Verify and deploy

1. In bob-plugins, run `npm ci` if needed, then `npm test`, `npm run validate`, and
   `npm run docs:check`.
2. Run the look test against real Obsidian:
   `xvfb-run -a node scripts/obsidian-task-anatomy-e2e.cjs -r <scratch>/report.json`.
   Use the default executable (`/snap/bin/obsidian`); the one in `~/.local/bin` is only
   a CLI shim. Open the screenshots and compare them with the before/after artifact,
   including the folded header.
3. Run the drawer look test too (`scripts/obsidian-task-drawers-e2e.cjs`), to show that
   drawers did not move.
4. In bob-cli, run `just docs-check`.
5. Run `bob plugins sync` to deploy to the vault. If it refuses to overwrite, follow the
   bob-plugins `AGENTS.md` steps and never pass `-F` unprompted.

Use a `feat(ledger-tools): …` commit in bob-plugins and a `docs(task-anatomy): …` commit
in bob-cli. Do not edit `bob.md`; closing the task is Bryan's call.

## Out of scope

- Any change to Markdown bytes, log writers, stamps, or the role model.
- Drawer, requirement, link, and wire marks.
- Bob Mac Capture.
- The raw bold `LINKED FROM:` label in Reading view when its chips do not resolve. It is
  a separate, existing behavior.

## Done when

- In a task with both a drawer and a log, the two headers differ in size, weight, and
  ink in Live Preview and Reading view, in light and dark.
- A stamped drawer note and a stamped log row are distinguishable by ink as well as by
  marker.
- All checks in Step 4 pass, and the change is synced to the vault.
