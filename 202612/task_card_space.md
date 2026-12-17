---
tier: tale
title: Open the Obsidian Task Card with Space
goal:
  Replace Ctrl+Shift+P with Space in Vim normal mode, preserving counts, typing, other
  Vim sequences and card actions.
size: medium
decisions:
  other_editors:
    ask:
      Should Space also open the note editors that the Task Card command falls back to?
    choices:
      native: Keep Vim movement there and use = or the palette for those editors
      editors:
        Open Schema, Record or Intention wherever the uncounted command already does
    default: native
    why:
      Daily notes mix tasks and prose. Moving through prose should not open the
      Intention editor.
    answer: native
  glossary_key:
    ask:
      Correct the Task Card shortcut in the Inbox File, Schedule Log and Task Dependency
      Link glossary entries?
    memory:
      - glossary:inbox-file
      - glossary:schedule-log
      - glossary:task-dependency-link
    default: true
    corrects: Add or remove dep links with Ctrl+Shift+P → Depends on
    answer: true
proposed_by: bbugyi200.athena.1np
proposed_with: codex/gpt-6.3-astra
decided_by: reviewer
decided_via: tui
create_time: 2026-12-17 11:14:48
status: wip
---

# Open the Obsidian Task Card with Space

## Recommendation

I agree with `bob.md#^ctrl-shift-p-to-space`. In Bryan’s Vim-enabled vault, opening the
card precedes common one-key actions. `Space g` reaches Tags and `Space 2` picks P2
without holding modifiers. Opening is reversible and writes nothing. The cost is giving
up Vim’s forward Space motion on a card target. Keep that motion elsewhere and leave
text entry alone. Retire the vault’s old chord, including its counted path. Outside Vim
normal mode use the existing **Task card (set properties)** palette command or a
user-selected binding.

One implementer can change the input route and the help that describes it together. The
linked tags task is already complete. Keep the existing picker, stages, writers,
settings, direct shortcuts and command ID. No new CLI, schema or Mac behavior.

## Where the key lives

Use `/sase_repo` from bob-cli to open `bob-plugins` and `gh:bobs-org/bob` with reasons.
Use only their returned checkouts, read their AGENTS.md files and inspect status before
editing. Recheck the bindings in case they have changed. The vault snapshot inspected at
`62bb0985b` has Vim enabled, one Ctrl+Shift+P binding for
`bob-navigation-hotkeys:set-bullet-property` in `.obsidian/hotkeys.json`, and only
`[<Space>` and `]<Space>` in `obsidian_vimrc.md` using Space. The latter insert blank
lines. The plugin at `33dd1c6d` registers the command without a default in
`plugins/bob-navigation-hotkeys/src/490-plugin-lifecycle.js`. A separate physical
listener in `610-plugin-jumps-and-counted-keys.js` intercepts **counted** Ctrl+Shift+P.
Changing hotkeys.json alone misses that listener. A global Space hotkey would intercept
typing, and an unconditional vimrc map would also consume unrelated motion and send
unhandled lines to a refusal notice.

## Implementation

1. **Route Space in Bob Navigation Hotkeys.** Extend the existing property-key listener
   and its cleanup in `610`. Retire only the Ctrl+Shift+P branch of
   `countedBulletPropertyChord`. Leave counted B/L chords, Alt+P and the palette command
   intact. Use one physical entry for both bare and counted Space. No duplicate vimrc
   mapping or Obsidian hotkey. Follow Ledger Tools’
   `248m-plugin-schema-double-equals.js` for focus and Vim checks, adapted to allow
   numeric counts and both Markdown Source and Live Preview.
   - Require an unmodified Space keydown in the active, focused Markdown editor’s own
     CodeMirror content with readable normal Vim state. Exclude repeats, already handled
     events, IME composition, non-Vim, insert, replace, visual modes, selections,
     Reading view, prompts, controls, other editors, and open panels even if focus
     remains behind a modal. Keep Space in fields, pickers and the Tags stage local to
     them.
   - Permit only idle state or a pure positive numeric prefix. Reject pending operators,
     registers, motions and partial mappings, including `[`, `]`, `g`, `f` and `r`, with
     or without a count. Inspect the whole input state. `getPendingVimRepeat` accepts
     leading digits and by itself cannot prove this.
   - Check eligibility without moving the cursor, opening a modal or issuing a notice.
     Reuse `isBulletLine`, `getMarkdownLineContext`, `isObsidianTaskAtLine`,
     `parseLinkPickerTaskLink`, `navReqInfoAtLine` and `resolveDependencyStageEntry` as
     needed. Factor shared checks out of the picker and its note fallback. Preserve
     valid task and property bullets, dedicated Task Links, nested requirements
     including carried stubs, and managed Depends-On, BLOCKS, LINKS and LINKED FROM
     rows. A generic owner lookup alone is insufficient. Skip YAML, fenced examples, and
     unrelated lines. For unclaimed keys leave Vim input, event propagation and pending
     edits untouched. Never probe by running a command and then undoing its effects.

> [!decision] other_editors = native When `551-plugin-album-schema-fallback.js` would
> open a note editor, leave Space to Vim. Preserve that command fallback via the
> palette, and the existing `=` editor routes. Teach those routes on album, track,
> record and day/period notes, including the Record edit tooltip. Test that a task on a
> daily note still wins while ordinary daily prose keeps Vim motion.

> [!decision] other_editors = editors Include exactly the uncounted fallback targets
> from `551` in the Space gate. Reuse its desktop, capability and file checks and its
> priority order. Verify album and track Schema, Record and Intention opening and
> document Space alongside the existing entry points. Counts never select a note editor.

2. **Open once.** For an eligible event use the existing WeakSet deduplication across
   window/document, prevent default and stop propagation before Vim, flush pending
   navigation settles and resolve the live target as in the current route. Use
   `090-local-task-ids.js` to snapshot and clear a consumed count once. Pass the editor
   to `openBulletPropertyPicker` in `550`, with no explicit count for bare Space or
   `{countExplicit: true, additionalTaskCount: N}` for `N<Space>`. Preserve the
   difference between bare and `1<Space>`. An invalid counted session on a claimed
   target keeps the existing refusal and never falls back to another editor. Let the
   picker own redirects, link resolution, batches, review origin, guards and writes.
   Holding Space must neither reopen nor type into or act on the new card.
3. **Remove the vault override.** In the opened vault, delete only the exact
   Ctrl+Shift+P entry for this command, dropping the key if the list is empty. Preserve
   any other bindings, the Vim configuration and unrelated local edits. Change only the
   obsolete Task Card gesture cells in `crowded.md` and `rotten.md`. Leave `bob.md`,
   task state and history alone. Only the plugin deployment command may update installed
   bundles. Use normal SASE handling of the opened vault repo and normal vault sync for
   propagation. Plugin sync alone does not distribute hotkeys.json.
4. **Align live hints.** Audit Ctrl+Shift+P, its escaped and counted spellings, and the
   physical KeyP tests by context. Teach `Space` in Vim normal mode and sequences such
   as `Space b`, `Space x`, `Space t`, `Space r` and `N<Space>`. In bob-plugins include
   the nav manifest, recurring refusals and walk notices, Block ID Prompt’s dependency
   guidance, Ledger Tools’ priority, date, blocked, type, recurrence and footer hints.
   Adjust the Reading Board’s tooltip filter in `242-plugin-reading-board-models.js` so
   editor-only guidance stays hidden. Update exact-copy tests, the task-wikilink trigger
   fixture and shared `task_cancel/vectors.json` in lockstep with bob-cli. In bob-cli
   cover `src/native/note_ready/render.rs`, `plan_budget/mod.rs`,
   `capture/relations_cancel.rs`, `capture_complete/cancel.rs` and their CLI, unit and
   parity checks. Only presentation text changes. Preserve error codes, structured
   shapes, dates, task identifiers and capture examples using `ctrl-shift-p-to-space`.
5. **Publish the shortcut.** Read `docs.md` via `/sase_memory_read`. Update the source
   plugin references for Task Card, Navigation Hotkeys, fallback editors, relations,
   marks, Copy Card and Block ID Prompt. In bob-cli update affected contracts and guide
   steps, especially projects, dependencies, relations, requirements, freshness, marks,
   plan and keep-ready-under-cap. Distinguish command behavior from physical-key
   behavior. Preserve historical decisions, changelogs and evidence. Regenerate the
   glossary and inventory from source. Do not hand-edit generated files.

> [!decision] glossary_key Use `/sase_memory_read` and `/sase_memory_write` for the
> three named strands. In Inbox File use “every non-closing Task Card answer” and retain
> the routing rules. In Schedule Log introduce the Task Card with `Space` in Vim normal
> mode. Keep the property and log semantics unchanged. In Task Dependency Link name
> `Space` then `b` in Vim normal mode for Depends on. Keep the direct dependency
> shortcuts. Run `sase memory init` before docs generation.

## Invariants

- `decisions:task-reqs-are-met-with-their-task` and
  `decisions:task-deps-are-depends-on-links` preserve ownership. Managed rows open their
  owner’s matching stage even with the cursor on a link. A dedicated Task Link targets
  the linked task.
- `decisions:task-card-tags-toggle-catalog` and
  `decisions:q-and-ctrl-bracket-mirror-esc` preserve in-card toggles and layered
  dismissal. `decisions:answering-advances-the-walk` keeps dismissal and refusal on the
  landing and one resolving commit advances once.
- `decisions:card-editors-cover-authored-type-fields` keeps the existing species editors
  available via `=`.

## Verification and rollout

- After `npm ci`, edit source fragments listed by `src/fragments.json` (at most 1,000
  lines each). Run `npm run build` for committed entrypoints and `npm run docs:gen` for
  inventory. Extend `scripts/test-navigation-hotkeys-vim-counts.cjs` and picker,
  fallback, owner, link, settle and hint tests. Assert one dispatch, count reset and
  next motion, untouched negative cases, old chord and counted old chord no longer
  claimed, unchanged direct shortcuts and cleanup on reload.
- Drive real key events in an isolated Vim-enabled Obsidian scratch vault with the
  migrated bindings. Adapt the existing `scripts/obsidian-snooze-card-e2e.cjs` task,
  link and counted scenarios or add a focused equivalent. Remove dependence on seeded P
  bindings in relevant harnesses. Direct command checks remain useful for palette paths
  but cannot rescue a failed physical key test. Verify bare Space, `1<Space>`,
  `2<Space>` (three tasks or bounded sibling links), owner redirects, `Space g` then
  highlight and Space, dismissal with unchanged note bytes, and a resolving review
  answer with one undo. Exercise insert typing, native motion, a pending operator, both
  bracket-Space blank-line maps, and normal Space after switching panes. Verify the
  selected fallback behavior.
- Run plugin `npm run build:check`, `npm run validate`, `npm test` and
  `npm run docs:check`. Run bob-cli `just docs-gen`, `just docs-check` and `just check`
  with local docs mounts pointing at the opened sources (`BOB_DOCS_BOB_PLUGINS_DIR` and,
  via `/sase_repo`, `BOB_DOCS_BOB_MAC_CAPTURE_DIR`). Follow `/sase_monitor` for long
  checks. Check vault JSON, diff scope and remaining shortcut mentions across the three
  changed repositories.
- Preview and deploy the changed plugins from the linked checkout with
  `bob plugins sync --dry-run` and `bob plugins sync`. Follow its deployment runbook on
  protection, never force. Verify with `bob plugins list`. Report deployment and vault
  propagation separately, including any reload needed. Use `/sase_final` for each
  changed repository in the single final declaration.
