---
tier: tale
title: Inline ⌘↵ Highlights cue for ref tasks
goal:
  Task Link lines to ref tasks (and the ref rows themselves) show a muted ⌘↵ Highlights
  capsule exactly when ⌘↵ will open the PDF, matching the ⌘↵ Gmail cue.
size: medium
decisions:
  scope:
    ask:
      Should the cue mark every line where ⌘↵ opens Highlights, not just ref tasks and
      their Task Links?
    choices:
      every_open:
        Also cues 🔖 bookmarks and highlight lines in ref notes, e.g. `⌘↵ Highlights ·
        p. 12`
      reading_only:
        Cues only ref reading tasks and Task Links/embeds to them; bookmarks keep the
        status chip
    default: every_open
    why: One rule (cue iff ⌘↵ opens Highlights) matches the ⌘↵ Gmail cue's promise
    answer: every_open
proposed_by: bbugyi200.athena.1i4
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-11-29 14:31:52
status: wip
---

# Inline `⌘↵ Highlights` cue for ref tasks

## Goal

In the editor, when ⌘↵ will open a reference in Highlights, show a quiet end-of-line
capsule on the cursor line. It should belong to the same family as the existing
`⌘↵ Gmail` and `⌘↵ Run` cues. The main case is the Pomodoro Task Link line to a ref
reading task, for example `- [[job#^ref-261123-bryan-bugyi-derrick-blakely]]`. Today ⌘↵
already opens that PDF in Highlights, but the line shows no cue. The Gmail Task Link
line just below it shows `⌘↵ Gmail`. The only signal is the `Highlights ⌘↵` chip in the
status bar, out of the eye's path.

Success means the cue is:

- **Intuitive:** the same capsule, slot, and grammar as its siblings: keycap, then the
  destination app.
- **Reliable:** it shows iff ⌘↵ will open Highlights from this line. It comes from the
  exact dry resolve that already drives the status chip and rail, and it never lingers
  on a line the cursor left.
- **Beautiful:** calm, grey, never jumpy. The yellow-orange of Highlights stays in the
  rail that already marks the line.

## What exists (read before coding)

All plugin work is in the linked `bob-plugins` repo; open it with the `/sase_repo` skill
and read its `AGENTS.md`. Plugins with `src/fragments.json` are built from fragments:
never hand-edit `main.js`, and keep every hand-edited fragment at or below 1000 lines.

- **⌘↵ chain**: `plugins/bob-navigation-hotkeys/src/677-plugin-ref-pdf-open.js`
  (`openReferencePdfInHighlightsOrLink`). It tries the steps in this order:
  1. A bob-chips command chip.
  2. `resolveHighlightsTargetAtCursor`, which opens a `reading`/`page` target, or
     explains a `removed`, `missing-highlight`, or `error` target with a notice.
  3. bob-mail `api.mailOpen`, only when the Highlights target is `none`.
  4. Obsidian's open-link-in-new-tab.
- **Resolver**: `677b-ref-pdf-target-resolver.js` (999 lines, do not grow).
  `{ dry: true }` additionally reports a missing PDF as an `error` whose message starts
  with `Reference PDF not found:`. Targets carry `kind`, `page`, `title`, `via`,
  `railLines`.
- **Existing hints pipeline**: `677d-highlights-hints.js` (974 lines; it has room for
  only a few more lines). It has:
  - `scheduleHighlightsHints` (120 ms settle) → `refreshHighlightsHints` →
    `_resolveHighlightsHintTarget` (cached dry resolve) → `_paintHighlightsHints`.
  - `_paintHighlightsHints` yields to command chips via `commandChipClaimsCursor`,
    paints the status-bar chip, and dispatches the 2px highlighter rail
    (`bobHighlightsRailField`/`bobHighlightsRailEffect`). It also has the active-view
    tracking pattern `_setHighlightsRail` / `_dispatchHighlightsRail`.
  - `clearHighlightsHints`, `teardownHighlightsHints`, `toggleHighlightsHints` (session
    toggle `Toggle Highlights hints`, on by default).
  - `getHighlightsCommandHotkey` + `formatHighlightsHotkey` give the live keycap (`⌘↵`).
- **Sibling cues to match exactly**:
  - `plugins/bob-ledger-tools/src/142k-gmail-open-hint.js` +
    `271i-plugin-gmail-open-hint.js`: the `⌘↵ Gmail` capsule. It is a widget at
    `cursorLine.to`, `side: 1`, under `Prec.highest`, `role="img"`, with an `aria-label`
    and `data-tooltip-position="top"`. It yields to command chips via
    `gmailOpenHintYieldsToCommandChip`.
  - `plugins/bob-chips/src/077-command-keymap.js`: `⌘↵ Run`, `⌘↵ Run · LABEL`. Its CSS
    is `.bob-run-chip-hint` in `plugins/bob-chips/styles.css`.
  - The Gmail CSS is `.bob-gmail-open-hint` in `plugins/bob-ledger-tools/styles.css`.
- **Wiring**:
  - `490-plugin-lifecycle.js` calls `setupHighlightsHints` and forwards editor updates
    to `scheduleHighlightsHintsFromUpdate`.
  - `690-install-plugin-mixins.js` installs mixins.
  - The root nav api is built in `480-review-jump-and-nav-api.js`
    (`createDependencyNavApi`, root version 3).
  - `700-exports.js` is at the 1000-line cap. Follow `702-relation-mention-exports.js`
    for a small exports fragment.
- **Tests**:
  - `scripts/test-navigation-highlights-hints.cjs` (stubbed CM6 via
    `scripts/navigation-hotkeys-harness.cjs`).
  - `scripts/test-ledger-tools-gmail-open-hint.cjs`.
  - `scripts/test-navigation-command-chip-dispatch.cjs`.
  - The `test:unit` list in `package.json` is explicit.
- **Contracts**:
  - bob-plugins: `docs/highlights.md` (status chip + rail),
    `docs/bob-navigation-hotkeys.md`, `docs/develop/plugin-apis.md`.
  - bob-cli: `docs/mail-link-marks.md` § Gmail open hint and its **GO** vectors;
    `docs/ref.md` (the `Cmd+Enter` paragraph).
  - bob-cli `docs/reference/plugins/*` is a gitignored mount of the bob-plugins docs.
    Edit the source, not the mount.

No decision record governs ⌘↵ cues; the roster was checked (`roster:decisions`). The
design reuses the invariants already documented above: "one ⌘↵ cue at a time" and "the
chip shows exactly where the keymap is live".

## The design

### What the user sees

```text
•  job#^ref-261123-bryan-bugyi-derrick-blakely  ⌘↵ Highlights  🔑 1      ← ref Task Link
•  [[ref/x#^h-ab12|🔖]] that line about decay    ⌘↵ Highlights · p. 12    ← bookmark (scope = every_open)
•  job_email_recruiters#^product-engineer-dan-dowd  ⌘↵ Gmail  ⏭ 1         ← unchanged
```

**Label**:

- `<keycap> Highlights` for a `reading` target. Highlights resumes where you left off,
  so no page is shown.
- `<keycap> Highlights · p. N` for a `page` target with a known page, using the same `·`
  suffix grammar as `⌘↵ Run · LABEL`.
- A `page` target without a page number reads `<keycap> Highlights`.
- "Highlights" names the destination app, the same way "Gmail" does. It matches the
  status chip label and the "Opening … in Highlights" notice.
- The keycap comes from the live binding of
  `bob-navigation-hotkeys:open-reference-pdf-in-highlights`
  (`formatHighlightsHotkey(getHighlightsCommandHotkey(app))`, which gives `⌘↵` for the
  vault's Meta+Enter). No binding means no cue, because there is no key to advertise.

**Accessible name / hover tooltip** (`aria-label`, with `data-tooltip-position="top"` so
Obsidian shows it on hover). It names _what_ will open, which the capsule itself stays
too short to say:

- reading: `Cmd+Enter opens “<title>” in Highlights — resumes where you left off`
- page: `Cmd+Enter opens “<title>” at page N in Highlights`

`<title>` is the resolver's `target.title`. Spell the binding from the hotkey:
`Meta`/`Mod` → `Cmd`, `Alt` → `Option`, `Ctrl`, `Shift`, `Enter`.

**Look**: identical to the `⌘↵ Gmail` and `⌘↵ Run` capsules, so the three read as one
family:

- interface font `0.8em`
- ink `color-mix(in srgb, var(--text-muted) 70%, var(--text-normal))`
- wash `color-mix(in srgb, var(--text-muted) 12%, transparent)`
- `border-radius: 999px`, `padding: 0.05em 0.45em`, `margin-inline-start: 0.35em`
- `white-space: nowrap`, `vertical-align: baseline`, `user-select: none`,
  `cursor: default`
- `font-variant-numeric: tabular-nums`, so page numbers don't jitter
- never changes line height
- hidden in `@media print`

No highlighter-ink tint and no icon. The 2px highlighter rail already paints this exact
line, so the capsule stays the family's quiet grey. Class `bob-highlights-open-hint`.
DOM is a single listener-free `span` (`role="img"`).

**Slot**: a widget decoration at the cursor line's end, `side: 1`, provided under
`Prec.highest`. This is the same slot as `⌘↵ Gmail`: right after the link text and
before trailing line-end marks such as the `🔑 1` count. One cue per editor, only in the
active editor.

**Motion**:

- The cue appears when the existing 120 ms hint settle resolves, in the same pass that
  paints the status chip and rail.
- It fades in over 120 ms (opacity, ease-out), using a CSS animation on mount. Under
  `prefers-reduced-motion: reduce` there is no animation.
- Because the cue arrives after a settle, the fade makes it read as calm, not jumpy.
- Widget `eq` must compare the full model (text + aria) so unrelated transactions reuse
  the DOM and never replay the fade.

### When it shows (all must hold)

1. The `Toggle Highlights hints` session flag is on. This is the same switch as the
   status chip and rail: one toggle for every Highlights hint.
2. The platform is macOS desktop, the view is a Markdown editing view (Live Preview or
   Source), and `getRefPdfEditorContext()` is non-null. These are exactly the status
   chip's conditions. Reading view, mobile, and other platforms never show it.
3. The cached dry resolve for the cursor head's line is openable:
   - every_open: `kind` is `reading` or `page`
   - reading_only: `kind` is `reading`
4. No command chip claims the cursor. `_paintHighlightsHints` already nulls the target,
   and the cue must consume that same yielded target.
5. A ⌘↵ binding exists.

It never shows for `removed`, `missing-highlight`, or any `error` (PDF missing or
unsynced, legacy ref without `source_pdf`, unsafe path). In those cases ⌘↵ explains
rather than opens, and the status-bar chip keeps its muted explanation. It never shows
on lines whose target is `none`.

> [!decision] scope = reading_only The model filter accepts only `kind === "reading"`.
> Docs describe the cue as marking ref reading tasks and the Task Links / managed embeds
> pointing at them. The bookmark, page, and in-ref-note vectors (HC7, HC8) expect no
> cue.

### One ⌘↵ cue at a time

The precedence of the cues mirrors the key chain: **Run > Highlights > Gmail**.

- **Run** already wins (see condition 4).
- **Gmail yields to Highlights.** Whenever the Highlights target for the cursor line is
  anything but `none`, ⌘↵ never reaches bob-mail. That includes muted error kinds, where
  the key explains. So the `⌘↵ Gmail` capsule must not show there.
  - Today no real line is both, because no ref reading task links a mail note. The rule
    still makes the invariant hold by construction.
  - Implement it as an additive, versioned nav api namespace `api.highlightsCue` v1
    `{ version: 1, field, claimsCursor(state) }`. `claimsCursor` is synchronous and
    never throws. It returns true iff the cue field holds a claim (any non-`none`,
    non-yielded target) anchored on the line of `state.selection.main.head`.
  - The root api `version` stays 3.
  - In bob-ledger-tools, feature-detect it. `buildGmailOpenHintDecorations` returns
    `Decoration.none` when it claims the cursor. `gmailOpenHintShouldRebuild` also
    returns true when
    `update.startState.field(field, false) !== update.state.field(field, false)`. That
    way the Gmail cue reacts in the same transaction as the claim, with no timers and no
    cross-plugin method calls.
  - With nav absent or older, today's Gmail behavior is unchanged.
  - Known limit: a collision line can show `⌘↵ Gmail` for one settle before the
    Highlights claim lands. That is acceptable given that no such lines exist today. Do
    not delay every Gmail cue to avoid it.

### State and lifecycle (the reliability core)

Keep the cue and its claim in a CM6 `StateField` (value `{ anchor, claim, cue } | null`,
where `cue` is the frozen visible model or null). Provide its decorations through
`EditorView.decorations` under `Prec.highest`. Set and clear it with one `StateEffect`.

- **Paint**: `_paintHighlightsHints` hands the _yielded_ target and context to a new
  `_paintHighlightsOpenCue`, which dispatches set/clear into the active view.
  - **Pitfall, must fix**: `_paintHighlightsHints` returns early when its status-chip
    `paintKey` is unchanged. Picture the screencast's `j`/`k`: cursor on the ref line,
    `j` (the cue clears synchronously), `k` back within the 120 ms settle. The settle
    resolves the same paintKey, and the cue would never come back.
  - The cue dispatch must therefore run on every settle, before or independent of that
    short-circuit. Make it idempotent by comparing against the view's current field
    value; do not dispatch when nothing changed.
- **Clear synchronously**: the field's `update` checks every transaction, not only those
  carrying the cue effect. When the selection head lands on a different line than the
  anchor, the value drops to null in that same transaction. The cue therefore never
  lingers on a stale line, and neither does the Gmail arbitration claim.
- **Doc changes**: map the anchor through `transaction.changes`. While typing on the
  line, the widget rides the new line end, and the next settle confirms or removes it.
  Drop the value if its anchor line is deleted.
- **Views**: track the painted view the way `_setHighlightsRail` does. When the active
  editor changes, clear the cue in the old view first. `clearHighlightsHints` (toggle
  off, no context) and `teardownHighlightsHints` (unload) clear it everywhere painted.
- **No new work**: no second resolver call, no new vault reads, no new timers. The cue
  is a pure function of the target the settle already computed.

## Implementation steps

1. **New fragment** `plugins/bob-navigation-hotkeys/src/677f-highlights-open-cue.js`,
   listed after `677e-command-chip-dispatch.js` in `src/fragments.json`. It holds:
   - Constants: class, fade duration.
   - The pure model `highlightsOpenCueModel(target, { keycap, spoken, scope })` → frozen
     `{ visible, claim, text, ariaLabel }`, plus a spoken-binding helper.
   - The widget class, guarded on `WidgetType`.
   - The effect, the field, the `Prec.highest` extension factory, and
     `highlightsCueClaimsCursor(state)`.
   - A `BobNavigationHotkeysHighlightsOpenCueMixin` with
     `_paintHighlightsOpenCue(context, target)` and `clearHighlightsOpenCue()`.
   - Everything guarded and never throwing, in the style of its neighbours.
2. **Imports** (`010-requires-and-config.js`): add `WidgetType` from `@codemirror/view`
   and `Prec` from `@codemirror/state`. Both are feature-detected; the Node harness may
   lack them.
3. **Hook in** (`677d-highlights-hints.js`, only a few lines, staying at or below 1000):
   - Call the cue painter from `_paintHighlightsHints`, ahead of the paintKey early
     return.
   - Call the cue clearer from `clearHighlightsHints`.
4. **Register**:
   - In `490-plugin-lifecycle.js`, register the cue extension with
     `registerEditorExtension` beside `setupHighlightsHints`.
   - In `690-install-plugin-mixins.js`, install the new mixin.
   - In `480-review-jump-and-nav-api.js`, add `highlightsCue` v1 to the root api.
   - Add a small exports fragment after the 700 series for test helpers.
5. **Styles**: `plugins/bob-navigation-hotkeys/styles.css`, next to the Highlights chip
   and rail block. Add the `.bob-highlights-open-hint` capsule, a
   `bob-highlights-open-hint-in` opacity keyframe under
   `prefers-reduced-motion: no-preference`, and `@media print` `display: none`.
6. **Gmail yield**: `plugins/bob-ledger-tools/src/271i-plugin-gmail-open-hint.js` gets
   the `api.highlightsCue` yield and the field-change rebuild described above. It stays
   feature-detected.
7. **Versions and build**:
   - Bump the manifest versions: bob-navigation-hotkeys minor, bob-ledger-tools minor.
   - Run `npm run build`, then `npm run docs:gen` so the facts tables and inventory
     follow.
8. **Docs**, written as contracts in the voice of the existing pages:
   - bob-plugins `docs/highlights.md`: add an "Inline cue" paragraph after the
     status-bar chip paragraph covering label, conditions, slot, look, motion,
     arbitration, and the toggle.
   - bob-plugins `docs/bob-navigation-hotkeys.md`: in the ⌘↵ section, mention the cue
     beside the command-chip keycap.
   - bob-plugins `docs/develop/plugin-apis.md`: add an `api.highlightsCue` v1 row and a
     short paragraph, in the style of the `commandChipDispatch` text.
   - bob-cli `docs/mail-link-marks.md` § Gmail open hint: add condition 5, "no
     Highlights target claims the line (nav `api.highlightsCue`); ⌘↵ would open or
     explain Highlights first", and add a GO vector for it.
   - bob-cli `docs/ref.md`: in the `Cmd+Enter` paragraph add one sentence saying a muted
     `⌘↵ Highlights` capsule marks the cursor line where the key will open the PDF.
   - Update only guide steps made incorrect (per `docs.md`). Never touch bob-cli
     `CHANGELOG.md` or `Cargo.toml`.

## Conformance vectors (unit-test each)

Cursor on the stated line, macOS, Live Preview, hints on, binding Meta+Enter, PDF
present unless stated. `R` = `[[job#^ref-261123-x]]`, a Task Link to an open
`- [ ] #task #ref [[ref/…|X]] ^ref-261123-x` row.

| #    | Line / condition                                                        | Expected                                                                                                          |
| ---- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| HC1  | `- R`                                                                   | `⌘↵ Highlights`                                                                                                   |
| HC2  | the reading task row itself                                             | `⌘↵ Highlights`                                                                                                   |
| HC3  | managed embed `![[job#^ref-261123-x]]` in the ref note                  | `⌘↵ Highlights`                                                                                                   |
| HC4  | HC1 with the PDF missing or not yet synced                              | none; status chip muted `PDF missing`                                                                             |
| HC5  | Task Link to a non-ref task                                             | none                                                                                                              |
| HC6  | Task Link to a Gmail Task                                               | `⌘↵ Gmail` only                                                                                                   |
| HC7  | `🔖` bookmark line, page 12                                             | every_open: `⌘↵ Highlights · p. 12`; reading_only: none                                                           |
| HC8  | inside a ref-note highlight block or `### Page 7` caption               | every_open: `⌘↵ Highlights · p. 7`; reading_only: none                                                            |
| HC9  | tombstone `Removed highlight`                                           | none                                                                                                              |
| HC10 | a command chip claims the cursor on that line                           | `⌘↵ Run` only                                                                                                     |
| HC11 | line resolves a Highlights target (open or error) and also a Gmail open | no `⌘↵ Gmail`; `⌘↵ Highlights` iff openable                                                                       |
| HC12 | on HC1, `j` then `k` back inside one settle window                      | cue returns on the settle (paintKey pitfall)                                                                      |
| HC13 | cursor head leaves the line                                             | cue and claim gone in that same transaction                                                                       |
| HC14 | typing at the end of HC1's line                                         | cue stays at line end; next settle confirms                                                                       |
| HC15 | `Toggle Highlights hints` off, then on                                  | none, then back                                                                                                   |
| HC16 | not macOS, or Reading view, or no ⌘↵ binding                            | none                                                                                                              |
| HC17 | split panes on the same note, focus moves                               | cue only in the focused editor; old view cleared                                                                  |
| HC18 | aria-label for HC1 / HC7                                                | `Cmd+Enter opens “X” in Highlights — resumes where you left off` / `Cmd+Enter opens “X” at page 12 in Highlights` |

## Tests

- New `scripts/test-navigation-highlights-open-cue.cjs`, added to `test:unit` in
  `package.json`. It covers:
  - the model (labels, aria, scope filter, binding absent)
  - the field (set, clear-on-line-leave, map-on-edit, anchor-line deletion)
  - paint wiring through `_paintHighlightsHints`, including HC12 with the real debounce
    and cache path
  - view switching and the toggle
  - `api.highlightsCue.claimsCursor`

  Extend the stubs in `scripts/navigation-hotkeys-harness.cjs` (`WidgetType`,
  `Decoration.widget`, `Prec`) only as needed. Keep the existing suites green.

- `scripts/test-ledger-tools-gmail-open-hint.cjs`: add vectors for the yield (claim → no
  Gmail cue; field change → rebuild; nav absent → unchanged).

## Verify and ship

1. In bob-plugins, run `npm run build`, `npm run build:check`, `npm run docs:gen`,
   `npm run docs:inventory:check`, `npm test`, and `npm run validate`. All must pass.
2. Do a visual check in Chromium from the built `styles.css`. A throwaway capture is
   fine; extending `scripts/preview-command-chips.cjs` is optional. Render
   `⌘↵ Highlights`, `⌘↵ Highlights · p. 12`, `⌘↵ Gmail`, and `⌘↵ Run` on one line each,
   in light and dark. Confirm identical capsule height, radius, wash, ink, and baseline,
   and that the line height is unchanged. Report the result.
3. From bob-cli, run `BOB_CLI_DIR=<bob-cli checkout> npm run docs:check` in bob-plugins,
   and run `just docs-check` in bob-cli.
4. Run `bob plugins sync` to deploy to the vault. Follow bob-plugins `AGENTS.md` if it
   refuses; never pass `-F` on your own.
5. Tell Bryan the final check happens on the Mac: put the cursor on the ref Task Link
   line from the screencast and see `⌘↵ Highlights` in the Gmail cue's slot. The cue
   hides off macOS, so the Linux e2e runners cannot show it.

## Out of scope

- The status-bar chip and rail stay as they are.
- No change to what ⌘↵ does.
- No clickable inline cue: the siblings are listener-free, and the status chip is the
  clickable surface.
- No glossary or memory edits. No existing memory statement becomes false; the Gmail
  Task entry's "exactly when that delivery path is live" stays true.
