---
tier: tale
title: Make the Ctrl+Shift+- reference home picker render areas and projects properly
goal:
  The reference home picker shows styled, scrollable area/project/inbox rows like Change
  parent.
size: medium
decisions:
  kind_groups:
    ask:
      Should the home list also split into headed groups (Sub-projects of X, Inbox,
      Areas, Projects)?
    choices:
      badges:
        One flat list in bob's order; each row's kind shows only as a colored badge
      headed: Non-selectable headings above each kind run; arrow keys skip them
    default: badges
    why: the badge fixes the mashed text without changing ranking or keyboard model
    answer: badges
proposed_by: bbugyi200.athena.1l4
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-07 08:40:36
status: wip
---

# Make the Ctrl+Shift+- reference home picker render areas and projects properly

## Problem

Task `^fix-ctrl-shift-dash` in `~/bob/bob.md` (context: epic `bob-cli-vg`, child epic
`bob-cli-vg.6.1`) attaches a screen recording of Ctrl+Shift+- on a library reference
note (`ref/chat/sase_blog_zettel_anchor_fold_triage.md`). The **Change reference home**
modal renders as raw, unstyled text:

- Each row's kind and name run together: `areaabby`, `projectsase_blog`,
  `inboxmac_inbox`, `projectbob · current`, `projectbob_git · sub`.
- No row looks selected, even though the status line says it is previewing
  `bob_better_type_descs`. The disabled current row looks like every other row. Hue pips
  are invisible.
- The 50-row list has no scroll container, so it runs off the bottom of the modal.
  Arrow-key selection can leave the viewport.
- The header, search field, status line, and footer hints have no styling. The
  multi-line consequence text collapses onto one line.

**Root cause.** `plugins/bob-ledger-tools/src/174e-plugin-ref-reparent-picker.js` (added
in bob-plugins `630aa882`) builds a bare `Modal` with `bob-ref-reparent-*` classes and
reuses the Lives-under row spans (`bob-parent-row-kind`, `bob-parent-row-hue`,
`bob-parent-row-name`) from `298aa`. Neither class family has any CSS in
`plugins/bob-ledger-tools/styles.css`. In the Lives-under stage, the same inner spans
sit inside pill buttons (`.bob-property-editor-stage-suggestion.is-parent-row`). That
gives the pill a border, but its kind and name still touch (`areaabby`), and the hue pip
is still an invisible empty span. The generic Change parent picker
(`bob-navigation-hotkeys` `209-parent-note-picker-modal.js`, built on
`FilteredPickerModal` with the `bob-cnp-*` / `bob-pnp-*` styles) is the look Bryan
already knows from the same hotkey on area and project notes.

## Governing decisions

- `decisions:theme-hue-is-config-pin-exempt-area-hash`: the pip renders the hue Bob
  reports through the existing `propertyEditorParentHueFor` / `pomodoroHomeResolve`
  path. Never compute a hue client-side.
- `decisions:q-and-ctrl-bracket-mirror-esc`: this is a presentation change. Esc, q
  (typing in the search field), and Ctrl+[ behave exactly as they do now.
- `decisions:areas-hang-from-the-vault-root`: top-level areas report `parent: root`. The
  "under …" meta line shows that verbatim and invents nothing.
- `decisions:bob-cli-releases-ride-a-daily-train`: this work changes bob-plugins only.
  Do not touch bob-cli `Cargo.toml` or `CHANGELOG.md`.

## Scope boundaries

- Work only in the linked **bob-plugins** repo. Open it with `/sase_repo`
  (`sase repo open bob-plugins`), read its `AGENTS.md`, and run `npm ci` first. Edit
  `src/` fragments and `styles.css`, regenerate `main.js` with `npm run build`, and
  never hand-edit generated bundles. Keep every hand-edited fragment at or below 1000
  lines. If `174e` would exceed that limit, move the row and shell rendering into a new
  `174h-plugin-ref-reparent-picker-dom.js` fragment registered in `fragments.json` right
  after `174g`. Fragments share one script scope.
- Do not change picker behavior: ranking (`refReparentCandidateRows`), preview
  generations, commit rules, the save and revalidate guards, the key handling, and the
  service calls all stay as they are. The `bob-cli-vg.6.1` landing work separately owns
  the `SaveViews` / `RelatedPaths` / revalidate / scope-key seams in this same file. If
  that work has landed on `174e` before you start or before you commit, rebase onto it
  and keep both sets of changes. Touch only `onOpen`, `paint`, `moveSelection`'s
  repaint, and new rendering helpers.
- Make no bob-cli, memory, or vault-note edits. The only live-vault operation is the
  plugin deploy through `bob plugins sync`.

## Implementation

### 1. Picker shell (`174e`, `onOpen`)

- Add `bob-ref-reparent-modal` to `this.modalEl` and `bob-ref-reparent` to
  `this.contentEl`. `onClose` removes the modal class, matching `FilteredPickerModal`.
- Header: an icon tile (Lucide `network`, the same icon as Change parent) beside a
  title/subtitle stack. Get `setIcon` through a guarded `require("obsidian").setIcon`
  lookup, following the existing `areasObsidianSetIcon` precedent in `241ai`. It must be
  a no-op when the function is absent, so the test stubs keep working. Keep the existing
  title and subtitle text.
- Search row: a search icon plus the existing input. Keep the input element, its
  `bob-text` annotation, its placeholder, and its listeners unchanged.
- Status line: keep `role="status"` / `aria-live`. Set `data-kind` to the
  `refReparentPickerPreviewText(...).kind` value (`checking` / `ready` / `refusal`) on
  every paint, and render its `\n`-joined consequence lines as separate lines.
- Footer: keep the three hints, rendered as `kbd` + label groups.

### 2. Row anatomy (`174e`, `paint`)

Each `bob-ref-reparent-row` keeps `role="option"`, `aria-selected`, the `is-selected` /
`is-current` classes, and the click handler. It gains this structure:

- `span.bob-parent-row-hue` first, carrying `data-hue` when the hue helper returns one.
  Otherwise the span gets an `is-empty` modifier and no `data-hue`, so titles stay
  aligned.
- `div.bob-ref-reparent-row-text` holding `span.bob-parent-row-name` (the basename only,
  with no ` · current` / ` · sub` suffix text) and `div.bob-ref-reparent-row-meta`
  reading `under <parent>` when the row's `parent` (from bob's capture-targets report)
  is non-empty.
- `div.bob-ref-reparent-row-badges` holding `span.bob-parent-row-kind` with
  `data-kind="<kind>"` (DOM text stays the raw kind, for example `area`; CSS capitalizes
  it). Chips follow: `span.bob-ref-reparent-chip.is-current` "current" on the pinned
  row, and `span.bob-ref-reparent-chip.is-sub` "sub-project" on `row.child` rows.
- The disabled current row also gets `aria-disabled="true"`.
- After every paint and selection change (arrow keys, click, rerank), call
  `scrollIntoView({ block: "nearest" })` on the selected row when the method exists.

> [!decision] kind_groups = headed Also insert a non-selectable
> `div.bob-ref-reparent-group` heading (role `presentation`) before each run of rows
> that shares a group: "Sub-projects of <current>" for `child` rows, then one heading
> per kind (`Inbox`, `Areas`, `Projects`) in bob's order. The pinned current row stays
> ungrouped at the top. Headings are not entries in `session.ranked.rows`, so
> `selectedIndex` math, `moveSelection`, click indices, and `aria-selected` stay
> row-only. Tests assert that headings exist, are never selected, and are skipped by
> ArrowUp/ArrowDown.

### 3. Shared Lives-under presentation (`298aa`)

Add `data-kind` to the stage's `bob-parent-row-kind` span. Then
`.bob-property-editor-stage-suggestion.is-parent-row` becomes an `inline-flex` pill with
a gap, so its kind badge, hue pip, name, and child count no longer touch. Nothing else
in `298aa` changes.

### 4. Styles (`plugins/bob-ledger-tools/styles.css`)

Add one commented block, "Reference home picker (Ctrl+Shift+-, Ref Card Lives under,
managed-embed Ctrl+Shift+M)", near the existing `.bob-ref-yaml-offer-*` block. Use only
Obsidian CSS variables and the existing `--bob-hue-*` tokens. Mirror the `bob-cnp-*` /
`bob-pnp-*` visual language from `bob-navigation-hotkeys/styles.css`. Copy the values,
never depend on that plugin's stylesheet: the Ref Card entry point is ledger-tools-only.

- `.modal.bob-ref-reparent-modal`: `width: min(92vw, 720px)`,
  `height: min(82vh, 760px)`, zero padding, `var(--radius-l)` corners, overflow hidden.
  `.bob-ref-reparent` is a full-height flex column.
- Header, icon tile, title, and subtitle (ellipsized) styled like `.bob-cnp-header*`.
  The search row is a bordered field with an accent `:focus-within` ring and a
  borderless transparent input.
- `.bob-ref-reparent-status`: muted small text with `white-space: pre-line`, in a subtle
  bordered strip. `[data-kind="refusal"]` uses `var(--text-error)`, and
  `[data-kind="checking"]` uses faint text. Hide it when empty.
- `.bob-ref-reparent-results`: `flex: 1 1 auto; min-height: 0; overflow-y: auto` with
  the thin scrollbar treatment.
- `.bob-ref-reparent-row`: a flex row with a gap, padding, rounded corners, a
  transparent 3px left border, a hover tint, and a pointer cursor. `.is-selected` gets
  an accent 14% mix plus an accent left border. `.is-current` is muted, has a default
  cursor and no hover tint, and keeps its chip readable.
- `.bob-ref-reparent-row-text` is a flex column with `min-width: 0`. The name is
  ellipsized at `--font-ui-medium`. The meta line is ellipsized at `--font-ui-smaller`
  muted.
- Badges and chips are small bordered pills like `.bob-cnp-row-status`. Kind colors:
  `area` purple, `project` accent, `inbox` cyan. The `.is-current` chip uses accent, and
  `.is-sub` is muted.
- Shared `.bob-parent-row-*` base rules apply on both surfaces:
  - `-hue` is an 8px round dot. Write one `[data-hue="<h>"]` rule for each of the eight
    hues (blue, orange, aqua, yellow, magenta, green, violet, red) using
    `var(--bob-hue-<h>)`, with a faint-outline `.is-empty`.
  - `-kind` is a capitalized small badge.
  - `-name` is the ellipsized name.
  - `-children` is a muted count.
- `.bob-property-editor-stage-suggestion.is-parent-row`: `display: inline-flex`,
  `align-items: center`, `gap: 0.4em`.
- `.bob-ref-reparent-footer` / `-hint` / `kbd`: a border-top row of muted hints, styled
  like `.bob-cnp-footer`.
- Add a `@media (forced-colors: active)` block that gives rows, badges, chips, and pips
  a `CanvasText` border, plus a `prefers-reduced-motion` guard on the transitions.

### 5. Docs

In `docs/bob-navigation-hotkeys.md`, add one sentence to the "On an exact library
reference" paragraph under **Parent note**. It says each home row shows its hue pip,
name, where it lives (`under X`), and an Area / Project / Inbox badge, with `current`
and `sub-project` chips. With `headed`, it also mentions the group headings. Run
`npm run docs:check`. No bob-cli doc regeneration is needed: mounted plugin docs are
owned by bob-plugins.

## Verification

1. **Unit tests.** Extend `scripts/test-ledger-tools-ref-reparent-picker.cjs`, which is
   already in `test:unit`:
   - Update the "rows pin the disabled current home first" test to the new anatomy.
     Kinds still read `["area","project","inbox"]` from `.bob-parent-row-kind` (now
     inside the badges container). Each name element's text is exactly the basename,
     with no kind prefix and no suffix. The current row has `aria-disabled="true"` and a
     `current` chip. The child row has a `sub-project` chip.
   - A row whose plugin stub returns a hue from `pomodoroHomeResolve` carries
     `data-hue`. A row without one gets `is-empty`.
   - A row with a `parent` shows `under <parent>`.
   - `modalEl` gains `bob-ref-reparent-modal` on open and loses it on close.
   - `moveSelection` calls `scrollIntoView({block:"nearest"})` on the newly selected
     row. Spy by overriding the stub element's method.
   - The status element's `data-kind` becomes `refusal` after a refused preview and
     `ready` after a previewed one.
   - A stylesheet contract test reads `plugins/bob-ledger-tools/styles.css`. It asserts
     the `.modal.bob-ref-reparent-modal`, `.bob-ref-reparent-results` (with
     `overflow-y: auto`), `.bob-ref-reparent-row.is-selected`,
     `.bob-ref-reparent-row.is-current`, `.bob-parent-row-kind`,
     `.bob-property-editor-stage-suggestion.is-parent-row` rules, and all eight
     `.bob-parent-row-hue[data-hue=…]` rules.
   - With `headed`, add the heading assertions from the decision callout.
   - Keep every existing picker, preview, commit, and Esc/q/Ctrl+[ test passing
     unchanged in intent. Update any parent-stage test that inspects `298aa` DOM for the
     new `data-kind` attribute.
2. **Focused run.**
   `node --test --require ./scripts/hermetic-bob-env.cjs scripts/test-ledger-tools-ref-reparent-picker.cjs scripts/test-ledger-tools-ref-reparent.cjs scripts/test-navigation-hotkeys-ref-reparent-dispatch.cjs scripts/test-ledger-tools-ref-note-card-editor.cjs`
   plus whichever parent-stage test files reference `298aa`. The epic note records one
   known pre-existing failure (`bob-cli-vh`, in the property-editor write-safety suite).
   Do not count it against this change, and do not hide new failures.
3. **Full gates.** Run `npm run build`, `npm test`, `npm run validate`, and
   `npm run docs:check`. Hand long runs to `/sase_monitor`. A failure that reproduces
   identically on a clean checkout of the base commit gets documented with evidence, not
   bypassed.
4. **Real-Obsidian look proof (required, since the bug is purely visual).** Add
   `scripts/obsidian-ref-reparent-picker-look-e2e.cjs`, a sibling of
   `obsidian-ref-card-acceptance-e2e.cjs`. Reuse its shared CDP harness and
   `fixtures/ref-cards` and follow its conventions: arg parsing, `--out` PNG evidence,
   and `--self-test`, wired into the unit suite the same way the sibling runners'
   self-tests are. It should:
   - Build a disposable scratch vault with root areas carrying distinct hues, a project
     with direct sub-projects, an inbox, and a ref note whose `parent` is that project.
   - Open the picker on that ref note through the real hotkey dispatch path, or
     `refReparentOpenPicker`, with the real `BOB_BIN` / `BOB_CLI_DIR`.
   - Capture light and dark screenshots.
   - Assert in the page:
     - the kind badge and name boxes do not overlap, and have at least a 4px gap;
     - the results container scrolls (`scrollHeight > clientHeight`, overflow auto)
       while the modal stays inside the viewport;
     - after enough ArrowDown presses to pass the fold, the selected row is fully
       visible;
     - the selected row's computed background differs from an unselected row's;
     - at least one hue pip has a non-transparent background.

   Run it under `xvfb-run` and **look at the PNGs** before claiming success. Record the
   exact command and result. If the harness cannot run at all in this environment, say
   so plainly in the final report, with the error, rather than claiming visual
   verification.

5. **Deploy.** Run
   `bob plugins sync --repo <opened bob-plugins path> --no-pull bob-ledger-tools`.
   Follow `docs/develop/deployment.md` if sync refuses: never pass `-F` on your own.
   Bump the plugin manifest version only if the repo's own checks require it.
6. **Coordination note.** After the change is committed and deployed, add a
   `sase bead note bob-cli-vg.6.1 "<one paragraph>"`. Give the plugin commit, the new
   row/shell anatomy and CSS block, and the look-runner command. The epic's landing
   acceptance should screenshot the restyled picker rather than re-fix it. Do not close
   or change the status of any `bob-cli-vg*` bead.

## Done when

The Ctrl+Shift+- reference home picker in the vault matches the Change parent picker's
look:

- each row shows a hue pip, the name, an `under X` line, and a distinct
  Area/Project/Inbox badge, with no mashed `areaabby` text;
- the selected row is clearly highlighted and stays scrolled into view;
- the current row is visibly pinned and muted;
- the list scrolls inside a bounded modal;
- the consequence lines render on separate lines.

The Lives-under stage pills no longer mash kind and name. All gates pass, apart from
documented pre-existing failures. The real-Obsidian screenshots were inspected, and
`bob-ledger-tools` is deployed.
