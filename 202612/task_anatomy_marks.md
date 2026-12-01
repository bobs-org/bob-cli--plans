---
tier: epic
title: "Task anatomy marks: only note bullets wear the dot"
goal: "Inside every task block, Obsidian's default bullet dot appears only on note
  bullets. Every other sub-bullet (managed link lines, Gmail wires, log headers, and log
  rows) wears a quiet mark from the same stroke family as the req diamond and the drawer
  tray, so a task's anatomy reads at a glance. One bob-cli classifier decides each row's
  role, and every plugin reader is pinned to it by shared vectors. The marks are
  display-only, reversible, and fast. Bryan's two requested memory strands record the
  result.

  "
phases:
  - id: classifier-gaps
    title: Rust classifier knows REOPEN LOG and Gmail wire bullets
    depends_on: []
    size: medium
    description:
      "classifier-gaps: fix bob-cli-rt and bob-cli-sn in Rust. REOPEN LOG becomes a
      managed log and direct link-only mail bullets become a wire child kind that scoop,
      tidy, and merge never move. Includes RL/RW vectors and contract docs."
  - id: classifier-twins
    title: Plugin twins learn REOPEN LOG and wire bullets
    depends_on:
      - classifier-gaps
    size: medium
    description:
      "classifier-twins: carry the classifier-gaps rules into every bob-plugins
      task-block reader twin, copy the updated vectors byte for byte, sync, and close
      bob-cli-rt and bob-cli-sn."
  - id: anatomy-contract
    title: Task anatomy role model, TA vectors, and contract page
    depends_on:
      - classifier-gaps
    size: medium
    description:
      "anatomy-contract: add the pure Rust task_anatomy role model, the authoritative
      tests/fixtures/task_anatomy vectors, and docs/task-anatomy.md (roles, zones, note
      homes, marker grammar, guarantees), with pointers from the existing task docs."
  - id: anatomy-forest
    title: Ledger-tools anatomy forest pinned to the TA vectors
    depends_on:
      - classifier-twins
      - anatomy-contract
    size: medium
    description:
      "anatomy-forest: add a cached, pure taskAnatomyForest to bob-ledger-tools, built
      from its own twins, that reproduces every TA vector. Copy the vectors byte for
      byte and guard that copy."
  - id: log-marks
    title: Anatomy marks infrastructure and log marks
    depends_on:
      - anatomy-forest
    size: medium
    description:
      "log-marks: add the Toggle task anatomy marks gate, Live Preview and Reading view
      row attributes for every non-note role, the log-header glyphs with at-rest emoji
      suppression and folded counts, and the log-row timeline tick. Includes the
      look-e2e, plugin docs, and sync."
  - id: link-marks
    title: Link-line and wire marks plus the relation wrap fix
    depends_on:
      - log-marks
    size: medium
    description:
      "link-marks: draw per-kind link and wire glyphs and drop the chip widgets' label
      emoji under the gate. Fix the orphan-dot relation wrap in both toggle states.
      Prove the screenshot task end to end and publish before/after screenshots as
      artifacts."
  - id: memory
    title: Publish the note bullet glossary term and task anatomy decision
    depends_on:
      - link-marks
    size: small
    description:
      "memory: publish glossary:note-bullet and decisions:task-block-anatomy from the
      drafts below, with landing-commit evidence. Regenerate instructions and the docs
      glossary, and record the Mac parity follow-up."
decisions:
  memory_note_bullet:
    ask: Publish the new glossary:note-bullet strand drafted in this plan?
    memory:
      - glossary:note-bullet
    default: true
    requested:
      As a part of this change we should add an excellent new glossary term for "note
      bullet".
    answer: true
  memory_anatomy_decision:
    ask: Publish the new decisions:task-block-anatomy record drafted in this plan?
    memory:
      - decisions:task-block-anatomy
    default: true
    requested:
      We should also add a new decisions memory strand that describes a task's expected
      "anatomy". This decisions memory strand should include the most important
      decisions we have ever made (not just this particular change) related to a task's
      "anatomy".
    answer: true
  memory_task_drawer:
    ask:
      Also teach glossary:task-drawer that its entries are note bullets and REOPEN LOG
      is never a drawer?
    memory:
      - glossary:task-drawer
    default: false
    answer: true
proposed_by: bbugyi200.apollo.research.71.linker.w0
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-01 11:51:24
status: wip
---

- **PROMPT:**
  [prompts/202612/task_anatomy_marks.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/task_anatomy_marks.md)

# Plan: Task anatomy marks — only note bullets wear the dot

## Why

Today the plugins replace the bullet only on requirements (diamond) and drawer headers
(tray). Every other row under a task still wears Obsidian's dot: managed link lines, log
headers, and log rows. In the reference screenshot
(`~/tmp/screenshots/20261201_101300.png`) the dot sits on `🪢 linked from`, on both log
headers (next to their emoji), and on every log row. In the live vault only about 14% of
dotted rows under tasks are notes. So the dot says "some line", and machine history
drowns out authored prose. `docs/task-requirements.md` §4 already promises "a square for
a task, a ring for a Task Link, a diamond for a requirement, a tray for a drawer, a dot
for a note". This epic keeps that promise.

Background research, with all of its recommendations adopted except its memory steps,
which are gated by the memory decisions above:
`research:202612/task_anatomy_marks/task_anatomy_marks.md`. Its glyph path library is in
`research:202612/task_anatomy_marks/task_anatomy_marks__gem.md` §5.4. Read both with
`sase artifact read`.

This epic absorbs two existing READY bug beads, `bob-cli-rt` (REOPEN LOG is scooped into
Notes) and `bob-cli-sn` (Gmail wire bullets are scooped into Notes, which silently
unwires the thread watch). Do not launch them separately.

**Governing decisions.** Every phase must honor these:
`decisions:task-reqs-are-met-with-their-task` (req recognition, the NOTES drawer rule),
`decisions:drawers-keep-their-names` (a drawer is a direct whole-bold child),
`decisions:capture-bullets-mirror-the-task-block`,
`decisions:existing-task-links-carry-notes`, `decisions:task-deps-are-depends-on-links`
(one Depends-On line; BLOCKS is its mirror),
`decisions:task-log-entries-are-stamped-at-write`, `decisions:rotten-keeps-are-logged`,
`decisions:notebook-routes-write-notes` (notebook bodies are note bullets),
`decisions:gmail-reply-wait-is-a-tagged-hold` (what the wire's watch protects),
`decisions:mac-capture-is-a-thin-client` (clients draw from bob, never from bytes),
`decisions:bob-cli-releases-ride-a-daily-train` (never edit `Cargo.toml` versions or
`CHANGELOG.md`; nothing here breaks a CLI or JSON contract, so no `!`).

## The design

### One invariant

**Inside a task block, a row wears Obsidian's default dot if and only if Bob's
classifier calls it a note bullet.** The dot therefore means "Bob's writers treat this
line as your words". Every structural or managed row wears a purpose mark instead. The
registry is closed. A row the classifier does not recognize is, by definition, treated
as a note by every writer, so its dot stays honest ("truthful or neutral", the task-link
ring rule). We never guess from prose.

### Roles (the anatomy)

A task block is a `#task` line plus every list line under it, down to the next task
boundary. A nested `#task` starts its own block. Every list line in the block (outside
fences, quotes, and frontmatter) gets exactly one role. The vector strings are
`role`/`kind`:

| Role / kind              | Example bytes                                      | Mark                                     | Ink tier             |
| ------------------------ | -------------------------------------------------- | ---------------------------------------- | -------------------- |
| `subtask`                | `- [ ] … #task`                                    | native checkbox (unchanged)              | lane styling         |
| `req`                    | `- [ ] text` (task or req child)                   | diamond family (unchanged)               | owner hue            |
| `drawer`                 | `- **Notes**`                                      | tray, dashed when empty (unchanged)      | owner hue, muted     |
| `note`                   | `- prose`, `- [[#^id\|stub]]`, `1. item`           | **native dot (or number); the only dot** | native, untinted     |
| `checklist`              | a checkbox under a note or inside a drawer         | native checkbox                          | native               |
| `link`/`depends-on`      | `⛓️ **DEPENDS ON:** …`                             | chain link                               | link-authored        |
| `link`/`links`           | `🪢 **LINKS:** …` (legacy `LINKS TO`)              | outgoing diagonal arrow ↗               | link-authored        |
| `link`/`blocks`          | `🧱 **BLOCKS:** …`                                 | two-course brick wall                    | link-generated       |
| `link`/`linked-from`     | `🪢 **LINKED FROM:** …` (legacy `BACKLINKS`)       | incoming diagonal arrow ↙               | link-generated       |
| `link`/`moved`           | `🧱 **MOVED:** …`                                  | reroute arrow ↪                         | link-frozen          |
| `link`/`subprojects`     | `🧩 **Sub-projects:** …` (legacy)                  | two-branch fork                          | link-frozen          |
| `wire`                   | direct `- [[mail/…\|✉️ …]]`                        | outline envelope                         | link-authored        |
| `log-header`/`cancel`    | `❌ **CANCEL LOG**` (task or dropped req)          | circle-slash ⊘                           | log-header           |
| `log-header`/`schedule`  | `🗓️ **SCHEDULE LOG**`                              | calendar                                 | log-header           |
| `log-header`/`work`      | `🛠️ **WORK LOG**`                                  | wrench                                   | log-header           |
| `log-header`/`rotten`    | `🥀 **ROTTEN LOG**` (also emoji-less, legacy case) | wilted stem                              | log-header           |
| `log-header`/`reopen`    | `📬 **REOPEN LOG**`                                | reopen loop ↺                            | log-header           |
| `log-entry`/`<log kind>` | every row anywhere in a log subtree                | one vertical timeline tick               | log-entry (faintest) |

`link` rows also carry `origin`: `authored` (DEPENDS ON, LINKS), `generated` (BLOCKS,
LINKED FROM), `frozen` (MOVED), or `legacy` (Sub-projects). Every row carries its
`owner` (the nearest task line) and that owner's state (`open`, `done`, `cancelled`).

Classification rules:

- A note bullet sits under a drawer, under a req (a req's notes stay with it; a req
  never gets its own Notes drawer), under another note, or directly under the task. On a
  req-owning task, a direct note that tidy has not filed yet is still a `note` and keeps
  the plain dot: no repair ink. Placement is a writer rule plus `bob task tidy`, never a
  typing-time validity nag.
- Nested `#task` subtasks may sit at the top level on any task. The "top-level only
  without reqs" rule applies to notes only.
- A split stub, a cross-note stub, and any note that merely contains a link stay `note`.
  The inline Task Link ring is unchanged, and no second ring is added.
- `wire` is the Gmail watch's direct link-only child, the rule `gmail/sync/scan.rs`
  (`direct_children` + `link_only_bullet`) applies. Pure classifiers cannot resolve
  notes, so they recognize the canonical writer form: one wikilink whose path sits under
  the Gmail folder (`gmail.folder`, default `mail`). A hand-written link the pure rule
  cannot see stays an honest `note`.
- A child of a managed link line or of a wire is classified as if it sat under a note.
- `__Title__`, ALL-CAPS prose, bold bullets deeper than a direct child, and malformed
  managed rows (for example `- 🗓 SCHEDULE LOG` with no bold) are `note`.
- Column-zero bullets in a `^prj` note's `## Notes` section are not task children. They
  get no row and keep their native dot.
- Google-owned Event Task description bullets (buffer reasons, private-note prose,
  copied description) are `note`.

### Marker grammar (the look)

- **One stroke family.** Every new glyph is a `16×16` viewBox with `fill="none"`,
  `stroke="black"`, `stroke-width="1.75"`, and round caps and joins. It is drawn as a
  CSS mask in the same `0.95em` marker slot the tray uses, so the rendered stroke is
  about `0.10em`. The look-e2e pins each glyph's stroke within 5% of the diamond's, as
  it pins the tray today. Start from gem's §5.4 paths, with two calls:
  - LINKS and LINKED FROM are bare mirror-image diagonal arrows (↗ out, ↙ in), with no
    frame, because a framed arrow reads as "external link".
  - The log row mark is the vertical tick (`M8 4.6v6.8`, drawn at about `0.55em`), not
    the commit node. A horizontal dash mimics the raw `-` that the caret reveals, and a
    circle collides with the `◦` and the Task Link ring.
- **Identity by shape, never by color.** All new glyphs are monochrome. The emoji they
  translate stay the only color in the block. The mark comes from the classified kind,
  never from the line's bytes, so emoji-less legacy headers still get their glyph.
- **Hierarchy = actionability.** Loudness follows this order, and the look-e2e asserts
  it through computed ink contrast: note dot ≈ req diamond > drawer tray >
  link-authored > log-header > link-generated > link-frozen > log-entry. New glyphs use
  `--text-muted` or `--text-faint` plus an opacity tier, defined once as CSS custom
  properties (`--bob-anatomy-ink-*`). They are never owner-hued: hue stays reserved for
  your structure (reqs, drawers).
- **One identity per row.** On a non-caret line, the inline identity emoji is suppressed
  at rest once the slot glyph shows it:
  - Log headers: hide the leading emoji, its VS16, and the following space.
  - Wire bullets: hide the alias's leading `✉️ `.
  - Chip widgets on link lines: hide the label emoji (`🪢 linked from` becomes
    `linked from`).

  Emoji show again on the caret line, in source mode, with the toggle off, and with the
  plugin unloaded.

- **Log headers read as archive labels.** The label text keeps its verbatim bytes and
  semibold weight in `--text-muted` ink. A folded log header appends ` · n` (its direct
  entries) in tabular numerals, exactly like a folded drawer.
- **Closed owners fade the whole gutter**, using today's tray rule (`grayscale(1)`,
  opacity `0.58`). `done/` archives render faded and unmodified.
- **Honest everywhere.** The caret line reveals the native marker and source, as the
  tray does. Forced-colors uses `CanvasText`/`GrayText`. Reduced motion is respected.
  There are no new focus stops. Glyphs are decorative: the row text already names the
  row, so screen readers hear it once. Wrapped text hangs under the text column, not
  under the glyph.

### Mechanics (the reliability)

- **Classify once, draw everywhere.** bob-cli owns the role model and the
  `tests/fixtures/task_anatomy/` vectors. bob-ledger-tools reproduces them with a pure
  forest built from its own twins. That forest is cached per CodeMirror document version
  in a WeakMap, behind a `#task` prefilter, like the req and drawer forests. Do not copy
  the navigation twin into ledger-tools: fragments share one script scope, and the copy
  collides on global names.
- **Display-only.** No bytes change, no capture grammar bump, and no migration. Live
  Preview uses line decorations (`data-bob-anatomy`, `-kind`, `-origin`, `-owner-state`,
  `-count`) plus `Decoration.replace` for emoji suppression. Replace ranges depend on
  the selection, so rebuild them only when the active line changes, never as a
  whole-document rescan on cursor moves. Reading view sets the same attributes on `li`.
  It suppresses both `li::marker` and `li > .list-bullet`, wraps the suppressed emoji in
  a span, and restores the originals on toggle-off and unload.
- **One marker owner per row.** Req marks keep reqs and drawer marks keep drawers.
  Anatomy marks own only `link`, `wire`, `log-header`, and `log-entry` rows, and never
  paint `note`, `checklist`, `subtask`, `req`, or `drawer` rows. Audit the existing
  decorations on these rows (freshness rotten-log, block-mark folds, Log Recall,
  relation and dependency chips) so nothing double-marks.
- **Toggle.** Add a new persisted command, `Toggle task anatomy marks` (body class
  `bob-task-anatomy-marks`, data key `taskAnatomyMarks`, default on, synced to popouts).
  The existing req and drawer toggles stay untouched, since repurposing a learned
  command would be surprising.

### Explicit calls on the research's open questions

1. The log row mark is the vertical tick.
2. Glyphs are per kind (one translation per emoji), with LINKS and LINKED FROM told
   apart by arrow direction.
3. REOPEN LOG joins zone 6 (logs) in authored relative order with the other logs.
4. Toggles stay separate.
5. The memory drafts are revised below and gated by the memory decisions.

The Mac is out of scope (see "Out of scope").

## Phase `classifier-gaps` — Rust classifier knows REOPEN LOG and Gmail wire bullets

Repo: bob-cli. This resolves `bob-cli-rt` and `bob-cli-sn` on the Rust side. Start by
adding a note to both beads saying this epic phase is fixing them. If either is already
closed by other work, verify the fix on master and add only what is missing.

1. **REOPEN LOG** (`bob-cli-rt`). Add `ManagedLogKind::Reopen` to
   `src/native/task_children.rs`. Recognize it through the existing reopen-marker
   recognizer (`gmail/sync/reopen_plan.rs` `is_reopen_log_marker`), moved or exposed in
   a neutral place, the way Cancel is recognized separately.
   - Do **not** widen `capture::ManagedTaskLogKind`. Its any-kind
     `first_direct_managed_log_start` lookup is `bob-cli-ry`'s separate bug, so leave
     pull-forward behavior unchanged.
   - Then make these follow: `task_block_layout` zone 6 (logs, authored relative order);
     `layout_violations` (no `note-outside-notes`); the first-req scoop (`insert_reqs`,
     `toggle_note_req`); `bob task tidy`; and `task_merge::payload::source_payload` (a
     REOPEN LOG stays on the tombstone like other managed logs).
2. **Wire bullets** (`bob-cli-sn`). Add `TaskChildKind::MailWire` for a direct link-only
   child whose single wikilink is a saved-mail target. The pure predicate is the
   canonical path under the Gmail folder, default `mail`; thread the configured folder
   through wherever settings already reach the classifier. A wire lives in zone 4
   (authored) and is never a loose note, so scoop, tidy, `layout_violations`, and merge
   leave it a direct child.
   - Writers that have vault access (tidy, capture, merge, the req writers) must also
     protect every line the Gmail watch scan itself resolves as a wire, even when it is
     a hand-written basename link. A watched wire must never be moved.
   - Reuse `link_only_bullet` rather than re-implementing it.
3. **Vectors and tests.** Add RL/RW cases to `tests/fixtures/task_reqs/layout.json` and
   `writes.json`:
   - REOPEN LOG on a req-owning task stays out of Notes through scoop and tidy.
   - REOPEN LOG under a merge source stays on the tombstone.
   - A wire bullet on a req-owning task stays direct through scoop and tidy.
   - A split stub `[[#^id|Alias]]` and a non-mail link-only bullet still scoop as notes.
   - An emoji-less legacy log header still classifies as a log.

   Update `tests/fixtures/task_reqs/README.md`, and add focused unit tests. Add a
   watch-scan regression test: after a first-req scoop, the wire still yields
   `LinkPlacement::ChildBullet`.

4. **Docs.** Update `docs/task-requirements.md` §3 (zone 6 lists REOPEN; zone 4 lists
   wires), `docs/gmail.md` (Watch: tidy and scoop never move a wire),
   `docs/task-drawers.md` (REOPEN LOG is never a drawer), and
   `docs/reference/vault-format.md` if its registry wording needs it. Follow
   `sase/memory/docs.md` (read it first), and run `just docs-check`.
5. Run `just check`. Commit with conventional `fix(...)` messages.

## Phase `classifier-twins` — Plugin twins learn REOPEN LOG and wire bullets

Repo: bob-plugins. Open it with `/sase_repo`, and read its `AGENTS.md` first. Every
task-block reader twin must agree with the classifier-gaps rules:

- Managed-line and reserved-key recognition (`drawer_is_managed_line`,
  `DRAWER_RESERVED_KEYS`) in each copy of the drawer twin: `bob-ledger-tools`
  `138a-task-drawers-twin.js`, `block-id-prompt` `164a`, `bob-navigation-hotkeys`
  `693a`, and `task-status-cycler` `193a`. These copies stay byte-identical.
- The req-lines twins (`165`, `694`, `194`) and the layout twins
  (`bob-navigation-hotkeys` `696-task-block-layout-twin.js`, `task-status-cycler`
  `196-task-block-layout-twin.js`). The JS first-req scoop and tidy paths must never
  move a REOPEN LOG or a wire. Where a twin already has an app handle, it also protects
  a wire that the metadata cache resolves to a mail note (frontmatter `type: "[[mail]]"`
  or `gmail_thread_id`).

Copy the updated `layout.json` and `writes.json` byte for byte to every plugin fixture
copy, and keep the `test-task-*-twin-copies.cjs` checks green. Then run `npm run build`,
`npm test`, and `bob plugins sync`, following the repo's sync-refusal rules (never `-F`
on your own). After both phases have landed, close the two beads:
`sase bead close bob-cli-rt --note "<commits from classifier-gaps and classifier-twins>"`,
and the same for `bob-cli-sn`.

## Phase `anatomy-contract` — Task anatomy role model, TA vectors, and contract page

Repo: bob-cli. Can run in parallel with `classifier-twins`.

1. **`src/native/task_anatomy.rs`** (pure: no filesystem, no clock). Its entry point
   takes a note's contents and the global filter (plus the Gmail folder) and returns one
   row per list line inside any task block: `line`, `owner`, `owner_state`, `role`,
   `kind`, `origin`, and `depth`.
   - Compose it from the existing authorities instead of re-deriving them:
     `task_children` for direct children, the `task_reqs` forest for req positions,
     req-local notes, and a dropped req's Cancel Log, the drawer recognizer
     (`capture_drawers::recognize_drawer_header`), and log subtrees.
   - It must handle nested `#task` boundaries, fences inside list items, quotes,
     frontmatter, CRLF, and mixed tabs and spaces.
   - Nothing consumes it in production yet (the Mac parity follow-up will). Follow the
     existing `#[cfg_attr(not(test), allow(dead_code))]` precedent, and expose no CLI
     surface.
2. **`tests/fixtures/task_anatomy/vectors.json` + `README.md`** (TA vectors, schema like
   `task_reqs/vectors.json`). bob-cli owns the file, and plugins copy it byte for byte.
   - Cover every row of the role table and every rule bullet above. Use the screenshot
     task verbatim as one case, and add cases for:
     - a zero-req task with loose notes interleaved with drawers;
     - a req-owning task with a drifted top-level note;
     - a nested `#task` with its own children;
     - a dropped req's Cancel Log with entries;
     - REOPEN LOG;
     - legacy emoji-less and Title Case log headers;
     - a malformed log header;
     - all six link kinds plus the legacy `LINKS TO` and `BACKLINKS` spellings;
     - a wire, a split stub, a cross-note stub, a non-mail link-only bullet;
     - a checklist under a note and inside a drawer;
     - an ordered list under a note;
     - a fence and a quote under a task;
     - a `^prj` note with a `## Notes` section;
     - an Event Task with description bullets;
     - nested log rows;
     - done and cancelled owners;
     - CRLF.
   - A Rust test runs every case.
3. **`docs/task-anatomy.md`**, a new contract page ("Task anatomy": the reader contract
   for task-block roles and their marks). It covers:
   - the role table;
   - the six zones and note homes, summarized with links to `task-requirements.md` §3
     rather than restated;
   - the marker grammar and ink tiers from this plan, with a "Geometry" subsection that
     the plugin phases fill with final paths;
   - the dot guarantee and its edges (caret line, source mode, toggle off, plugins off,
     unrecognized rows);
   - the vectors section.

   Add it to `mkdocs.yml` next to `task-requirements.md`/`task-drawers.md`, and in the
   marks nav group as "Task anatomy". Rewrite the §4 "Shape grammar" sentence in
   `docs/task-requirements.md` to point at the new page, and add pointers from
   `docs/task-drawers.md` and `docs/reference/vault-format.md`. Read
   `sase/memory/docs.md` first, then run `just docs-check` and `just check`.

## Phase `anatomy-forest` — Ledger-tools anatomy forest pinned to the TA vectors

Repo: bob-plugins (`plugins/bob-ledger-tools`). Add a new fragment, for example
`264-plugin-task-anatomy-model.js` (≤1000 lines), registered in `src/fragments.json`.

- `taskAnatomyForest(contents, options)` returns the same rows as the Rust model.
  `taskAnatomyForestForDoc(doc)` wraps it with a WeakMap cache keyed by the CodeMirror
  document and a cheap `#task` prefilter. Like the drawer model, it never throws.
- Compose it from ledger-tools' own pieces: the req forest (`139-task-reqs.js`), the
  drawer twin and the drawer model's fence logic, the dependency, blocks, and relation
  line grammars (`140`, `141`, `144`), and the log-marker recognizers. Do not copy the
  navigation twin. The Gmail folder comes from the canonical default `mail` unless
  ledger-tools already knows the configured folder.
- Copy `tests/fixtures/task_anatomy/vectors.json` byte for byte under
  `plugins/bob-ledger-tools/scripts/fixtures/task_anatomy/`. Add a unit test that runs
  every TA case against the forest, and a twin-copy check in the existing
  `test-task-*-twin-copies.cjs` style. Add both to the npm test lists.
- Merging the drawer forest scan into this one is optional. Do it only if it is
  behavior-neutral and the drawer look-e2e stays green.
- Run `npm run build`, `npm test`, and `bob plugins sync`.

## Phase `log-marks` — Anatomy marks infrastructure and log marks

Repo: bob-plugins (`bob-ledger-tools`), plus bob-cli `docs/task-anatomy.md` Geometry
rows.

1. **Infrastructure.** Add a new mixin fragment, for example
   `264-plugin-task-anatomy-marks.js`, modeled on `264-plugin-task-drawer-marks.js`.
   - Command and persistence: setup, the `Toggle task anatomy marks` command, persisted
     `taskAnatomyMarks` (default on) through `saveLedgerToolsPluginDataPatch`, the
     `bob-task-anatomy-marks` gate class, and popout sync.
   - Live Preview: an extension that sets line attributes for every `link`, `wire`,
     `log-header`, and `log-entry` row, from `taskAnatomyForestForDoc`.
   - Reading view: a postprocessor that mirrors those attributes on `li`.
   - Restore everything on toggle-off and unload.

   Link and wire rows get attributes now but no CSS until `link-marks`, so their look
   does not change in this phase.

2. **Log visuals.**
   - Add the five log-header glyphs, the log-row tick, and the ink-tier custom
     properties to `styles.css` (a new block beside the drawer-tray block).
   - Hide the native `.list-bullet` and paint the slot `::before` mask, reusing the tray
     slot geometry. Do this in Live Preview and in Reading view (`li::marker` and
     `li > .list-bullet`).
   - Header label in `--text-muted`.
   - At-rest suppression of the header's leading emoji: `Decoration.replace` on
     non-caret lines in Live Preview, and a span wrap in Reading view.
   - Folded ` · n` count, closed-owner fade, forced-colors, and reduced motion.
3. **Look-e2e.** Add `scripts/obsidian-task-anatomy-look-e2e.cjs`, following the drawer
   and req look scripts, run in a disposable vault. Cover light/dark, Live
   Preview/Reading, caret on/off, open/done/cancelled owners, and toggle on/off. Assert:
   - `.list-bullet` is visible on exactly the `note` rows of an all-roles sheet and
     hidden on every log row;
   - glyph slot geometry equals the tray's, and stroke is within 5% of the diamond's;
   - emoji are hidden at rest and back on the caret line;
   - the hierarchy holds by computed ink;
   - toggle-off restores native Markdown.

   Also run a perf comparison against the unchanged baseline: no per-row vault reads,
   and no whole-document rescan on cursor moves.

4. **Docs.**
   - Plugin reference: add the toggle and the marks summary to
     `docs/bob-ledger-tools.md` in bob-plugins, then run `npm run docs:check`.
   - bob-cli: add the final log glyph paths to `docs/task-anatomy.md` Geometry, then run
     `just docs-check`.
5. Run `npm run build`, `npm test`, and `bob plugins sync`.

## Phase `link-marks` — Link-line and wire marks plus the relation wrap fix

Repo: bob-plugins (`bob-ledger-tools`), plus bob-cli `docs/task-anatomy.md`.

1. **Link and wire glyphs.** Add the six link glyphs with origin ink tiers and the wire
   envelope, in Live Preview and Reading view.
   - The chip widgets wrap their label emoji in a span that is hidden only under
     `body.bob-task-anatomy-marks`. These are the Live Preview widgets
     `150-dependency-element.js`, `141-blocks-model.js`/`152-blocks-widget.js`, and
     `146-relation-chip-model.js`/`153-relation-widget.js`, and the Reading renderers
     `280`/`281`/`282`. Give Reading view the same quiet label as Live Preview.
   - Hide the wire alias's leading `✉️ ` at rest.
   - Keep every chip action, link, tooltip, and keyboard behavior intact.
2. **Relation wrap fix (always on, not gated).** This removes the screenshot's orphan
   dot.
   - Today `.bob-dep-row` is `inline-flex` with `max-width: 100%`, and
     `.bob-relation-row.is-labelled .bob-relation-entry` uses `flex-basis: 100%`
     (`styles.css` around lines 1304–1317 and 1555–1566). Together they push the widget
     below a stranded marker.
   - Bound the labelled row to the width left after the marker (≈ `calc(100% - 1.5em)`,
     `vertical-align: top`). The label then shares the marker's first line while
     SUPERSEDES-style entries still stack.
   - Keep `.cm-line` `display: block`.
   - Verify with the toggle both on and off.
3. **Prove it on the screenshot task.** Extend the anatomy look-e2e with the
   screenshot's task verbatim and the link rows of the all-roles sheet. The screenshot
   task must show:
   - no default dot on LINKED FROM, either log header, or any log row;
   - dots only on the req-child note and the Notes note;
   - the diamond and tray unchanged;
   - the ↙ glyph and the `linked from` label on one line;
   - no duplicate emoji.

   Capture before (gate off) and after (gate on) screenshots in light and dark Live
   Preview and in Reading view. Publish them with `/sase_artifact`, and add a note on
   this phase's bead that links them for Bryan.

4. **Docs.** Add the link and wire glyph paths to `docs/task-anatomy.md` Geometry. Add a
   line to `docs/task-relations.md` and `docs/task-dependencies.md` chip sections about
   the gated label emoji. Update the plugin reference. Run `just docs-check` and
   `npm run docs:check`.
5. Run `npm run build`, `npm test`, and `bob plugins sync`.

## Phase `memory` — Publish the note bullet glossary term and task anatomy decision

Repo: bob-cli `sase/memory/`. Use `/sase_memory_write` before editing, and publish only
what the accepted memory decisions cover. Replace each `<…>` evidence placeholder with
the real landing commits and plan ref. Correct any fact that changed during
implementation (for example a glyph call), and otherwise keep the drafts verbatim. Then:

- Run `sase memory init`.
- Run `just docs-gen` to regenerate `docs/reference/glossary.md` (it is generated from
  the glossary web), then run `just docs-check`.
- Append `PROPOSED FOLLOW-UP:` notes to this phase's bead for the Mac parity work and
  the default-collapsed logs idea (see "Out of scope").

> [!decision] memory_note_bullet

Create the new `glossary:note-bullet` strand:

```markdown
---
keyword: Note Bullet
aliases:
  - task note
  - loose note
  - drawer note
---

A plain list item that holds authored prose: the unit Bob calls a note. Under a `#task`
it is the remainder of the one task-anatomy classifier: any list item that is not a
nested `#task` subtask, a [[task-requirement]], a [[task-drawer]] header, a managed link
line (Depends-On, BLOCKS, MOVED, [[task-relation]] LINKS or LINKED FROM, legacy
Sub-projects), a [[gmail-task]] wire (a direct link-only bullet to a saved mail note), a
managed log header (Cancel, Schedule, Work, Rotten, Reopen) or any row beneath one, or a
checkbox nested in note content. A [[notebook]]'s body is note bullets too.

**Home.** Under a task, a note bullet sits in a drawer, under a req (it stays with that
req), under another note bullet, or directly under the task only while the task owns no
req; those loose notes are the task's implicit Notes. A task's first req scoops its
loose notes into a `- **Notes**` drawer born with them, and `bob task tidy` files later
drift; a drifted note is still a note bullet. A `^prj` task keeps its notes in the
project note's `## Notes` section.

**Content.** Any inline Markdown, links, and [[task-link]]s (a [[task-split]] stub left
in a note's place stays a note bullet), a `[created::]` stamp, a trailing `^id`, and
nested note bullets. A checkbox or numbered item beneath it is an ordinary checklist or
list, never a req. [[event-task]] description bullets are note bullets. A note bullet
never carries `#task`.

**Display.** Inside a task block, Obsidian's default dot belongs to note bullets alone;
every other row wears its own mark (checkbox, req diamond, drawer tray, link and log
glyphs, the log-row tick). The dot means every Bob writer treats the line as a note, so
an unrecognized row keeps it. Plugins off, a note bullet is an ordinary Markdown list
item. See `docs/task-anatomy.md` and [[decisions:task-block-anatomy]].
```

> [!decision] memory_anatomy_decision

Create the new `decisions:task-block-anatomy` strand. The record composes the
task-anatomy decisions Bob has made so far: it states the anatomy at full strength and
cites each earlier record for its own mechanics instead of restating them.

```markdown
---
keyword: A Task Block Has One Anatomy, And Only Notes Wear The Dot
aliases:
  - task anatomy
  - task block anatomy
  - six zones
  - dot means note
summary:
  "Every list line under a #task has one bob-classified role from a closed set (subtask,
  req, drawer, managed link, wire, log, note); direct children sit in six writer zones;
  notes have one home per task shape; and only note bullets wear Obsidian's default dot."
metadata:
  status: accepted
  decided: <publish date>
---

**Applies to.** bob-cli, bob-plugins, Bob Mac Capture, and the vault.

**Claim.** A task block is a `#task` line and every list line beneath it down to the
next task boundary. Each list line has exactly one role, decided once by bob's
classifier (`src/native/task_anatomy.rs` over `task_children`, `task_reqs`, and the
drawer recognizer) and copied by every plugin reader through shared vectors. The roles
are closed:

1. **Subtask** — a nested `#task` checkbox; it carries its own lane, freshness, and ID
   and starts a fresh block.
2. **Requirement** — any other checkbox child of the task or of a req, at any depth; met
   or moot with its owner, never ticked
   ([[decisions:task-reqs-are-met-with-their-task]]).
3. **Drawer** — a direct child whose whole title is bold; it holds notes, keeps its name
   verbatim, and is identified case-folded ([[decisions:drawers-keep-their-names]]).
4. **Managed link line** — one line per kind, never a list of bullets: the authored
   `⛓️ DEPENDS ON:`, which is the dependency source of truth
   ([[decisions:task-deps-are-depends-on-links]]), and `🪢 LINKS:`; their generated
   mirrors `🧱 BLOCKS:` and `🪢 LINKED FROM:`; frozen `🧱 MOVED:`; legacy
   `🧩 Sub-projects:`.
5. **Gmail wire** — a direct link-only bullet to a saved mail note; it watches the
   thread and must stay a direct child
   ([[decisions:gmail-reply-wait-is-a-tagged-hold]]).
6. **Managed log** — a Cancel, Schedule, Work, Rotten, or Reopen header and every row
   beneath it: append-only, newest-first, minute-stamped history that moves byte for
   byte ([[decisions:task-log-entries-are-stamped-at-write]],
   [[decisions:rotten-keeps-are-logged]]).
7. **Note bullet** — everything else: authored prose ([[glossary:note-bullet]]). A
   checkbox inside note content or a drawer is a plain checklist, never a req.

The registry is closed: an unrecognized row is a note, and a new managed row needs a
registry entry, shared vectors, and a mark before any writer emits it.

Direct children sit in six zones: Cancel Log; managed links, Depends-On first;
requirements, each with its whole subtree; authored rows (notes, wires, subtasks);
drawers, Notes first; logs. Zone order is a writer rule plus `bob task tidy`, never a
validity rule, and authored order inside a zone survives. Notes have one home per task
shape: loose under a task with no reqs (implicitly its Notes); a `- **Notes**` drawer
born with its first note once the task owns a req; the project note's `## Notes` section
for a `^prj` task. A req's own notes stay under the req.

Every surface speaks this anatomy. Capture bullets mirror the block they write
([[decisions:capture-bullets-mirror-the-task-block]],
[[decisions:existing-task-links-carry-notes]]); a notebook body is note bullets
([[decisions:notebook-routes-write-notes]]); promotion maps the block one level out
(outer reqs become `## Tasks` rows, drawers H2 sections, notes `## Notes`) and reversal
restores it; split, merge, move, and promotion carry notes and logs byte for byte.

The display grammar is identity by shape, state by fill and ink: a checkbox for a
subtask, a diamond for a requirement, a tray for a drawer, a monochrome stroke glyph for
each managed link line, wire, and log header (its emoji translated into the same stroke
family and hidden at rest), one faint timeline tick for every log row, and Obsidian's
default dot for note bullets only. Marks are display-only: bytes never change, the caret
line shows source, unrecognized rows keep the dot, plugins-off is plain Markdown, and
clients draw from bob's classification, never from bytes
([[decisions:mac-capture-is-a-thin-client]]).

**Why.** In December 2026 about 86% of the dotted rows under live tasks were not notes
(log rows, log headers, managed link lines), so the dot meant "some line" and history
drowned prose, though `docs/task-requirements.md` §4 already promised "a dot for a
note". Split-brain readers had corrupted blocks: tidy filed Gmail's REOPEN LOG and the
thread-watch wire into Notes because the classifier did not know them (`bob-cli-rt`,
`bob-cli-sn`). One Rust authority whose vectors every plugin twin copies is the cure.
The zones and note homes already held on disk: tidy found 0 repairs across 609 open
tasks on 2026-12-01.

**Rejected alternatives.**

- **Dots on managed rows (the status quo).** The dot carried no information.
- **The raw emoji promoted into the marker slot.** Multicolor bitmaps shout over the
  stroke marks and cannot follow themes or forced colors.
- **Hiding the dot with no replacement.** Emoji-less legacy headers go bare and the text
  column misaligns.
- **Callout, card, or container wrappers; zone washes, rails, or brackets.** They
  rewrite bytes or fight the outliner and caret reveal.
- **Per-renderer pattern matching.** It drifts; REOPEN LOG proved it.
- **A Notes header on every task.** Drawers would stop being nonempty by construction.
- **Repair-colored marks on a drifted top-level note.** Placement is a tidy rule, not a
  typing-time nag.
- **Per-entry icons inside logs.** The header names the log; rows need the quietest
  mark.
- **Every link-only bullet as a note.** Tidy would scoop the Gmail wire and silently end
  its watch.

**Cost.** A glyph library and emoji-suppression decorations to maintain in Live Preview
and Reading view; every new child kind needs a registry entry, vectors in Rust and each
plugin twin, and a glyph before a writer emits it; plugins-off, GitHub, and mobile still
show plain dots and emoji.

**Reopens when.** A new managed row cannot fit the role model; Bryan wants notes
interleaved beside reqs on req-owning tasks; Obsidian's list-marker DOM stops being
stylable; or daily use shows the glyphs too loud or too quiet to earn their keep.

**Evidence.** `research:202612/task_anatomy_marks/task_anatomy_marks.md`;
`plan:<this epic's plan ref>`; bob-cli `<classifier-gaps>`, `<anatomy-contract>`
commits; bob-plugins `<classifier-twins>`, `<anatomy-forest>`, `<log-marks>`,
`<link-marks>` commits; `docs/task-anatomy.md`; `docs/task-requirements.md` §3–§4;
`tests/fixtures/task_anatomy/vectors.json`; beads `bob-cli-rt`, `bob-cli-sn`.
```

> [!decision] memory_task_drawer = no

If this is declined, `glossary:task-drawer` is left alone. If it is accepted, make two
one-line edits:

- After "its entries are plain bullets", name the entries [[note-bullet]]s.
- Add the Reopen log to the "Managed lines and logs are never drawers" list.

## Out of scope

- **Bob Mac Capture parity.** The Mac never draws Obsidian's dot. Its agenda already
  gives log headers and log rows their own row kinds, and parity needs its own design:
  an additive `anatomy` field on agenda and preview lines, Swift gutter drawing, and
  exact-SHA macOS CI. `task_anatomy.rs` is shaped to serve it. The `memory` phase
  records it as a `PROPOSED FOLLOW-UP:`.
- **Default-collapsed logs.** Logs are most rows under tasks. Fold state is per-view UI
  state and needs its own design, so this is proposed as a follow-up only.
- **`bob-cli-ry`** (pull-forward any-kind log lookup) stays its own bead.
- Any change to bytes, capture grammar, writers' placement rules (beyond the two
  classifier fixes), or the req, drawer, and task-link marks.

## Epic acceptance

- On the screenshot task, with the gate on: no default dot on LINKED FROM, on either log
  header, or on any log row. Dots remain exactly on the req-child note and the Notes
  note. The diamond and tray are unchanged. The relation glyph shares the label's first
  line, and no emoji is duplicated.
- With the gate off, the orphan dot is still gone, and the rest is native.
- Zero-req task: loose notes are dotted, drawers interleave, and no Notes header is
  forced.
- Req-owning task with a hand-typed top-level note: a plain dot until tidy files it, and
  no mark changes mid-typing.
- REOPEN LOG and a dropped req's Cancel Log render as logs. A wire wears the envelope,
  and no tidy, scoop, or merge moves it. The thread watch survives (Rust test).
- Unrecognized or malformed rows keep the native dot. Fences, quotes, frontmatter, and
  CRLF are untouched.
- Caret reveal, selection, IME, undo, folding, and copy behave natively. Toggle-off and
  plugin unload restore everything. Forced-colors, reduced motion, narrow panes, and
  wrapped lines stay legible.
- Rust and JS agree on every TA vector. `just check`, `just docs-check`, `npm test`, and
  `npm run docs:check` are green. The plugins are synced, and the before/after artifacts
  are published.
