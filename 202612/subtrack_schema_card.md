---
tier: epic
title: Subtrack authoring in the album Schema Card
goal: "Bryan can create, nest, lift, reparent, reorder, and remove album subtracks from
  the album Schema Card (`=`) by keyboard or pointer, every preview names exactly the
  pages that will change, each gesture saves as one commit with an exact undo, and track
  pages follow the outline on disk.

  "
decisions:
  memory_track_card:
    ask:
      Update glossary:track-card so `=` from a Track Card opens the Schema Card on that
      track's own choice?
    memory:
      - glossary:track-card
    default: true
    corrects: "`=` opens the album Schema Card at this track's field"
    answer: true
  memory_sibling_record:
    ask:
      Mint decision record "Album editor reorders stay among siblings; structure changes
      are explicit"?
    memory:
      - decisions
    default: false
    answer: true
phases:
  - id: cli_truthful_tracks
    title: Truthful tracks consequence and outline-aware walk replans in bob
    depends_on: []
    size: medium
    description:
      "cli_truthful_tracks: make bob's dry-run tracks consequence list exactly the pages
      whose bytes change, skip untracked fields, replan grouped walks when outline
      pre-order changes, document declared-order positions, and close bead bob-cli-v2."
  - id: choice_tree_core
    title: DOM-free choice tree, bob-semantics replay, and declared-order compiler
    depends_on: []
    size: medium
    description:
      "choice_tree_core: add a pure bob-ledger-tools module that models a Choices field
      as a tree, replays bob's choice ops, compiles any target tree into a self-verified
      declared-order envelope, and implements every structural gesture and
      parent-candidate rule, with property tests."
  - id: sibling_arrange
    title: Sibling-scoped arrangement and declared-order writes in the Schema Card
    depends_on:
      - choice_tree_core
    size: medium
    description:
      "sibling_arrange: route the Schema Card's reorders, drag, `c` adds, and `p`
      reparents through the tree core so nested fields move among siblings only, save in
      declared order with tidy-on-write, land reparents last, and gate parent gestures
      on album_subtracks_v1."
  - id: outline_visuals
    title: Quiet outline painting for nested Choices fields
    depends_on:
      - sibling_arrange
    size: medium
    description:
      "outline_visuals: paint nested fields as a hairline-rail outline with child
      tallies, a tinted selected subtree, capped indentation, no overflow, a full
      accessible tree, forced-colors support, and a reduced-motion-aware first-nest
      animation, while flat fields keep the chip cloud."
  - id: parent_picker
    title: One rebuilt, keyboard-first Parent picker widget
    depends_on:
      - outline_visuals
    size: medium
    description:
      "parent_picker: replace the broken Parent picker with a shared combobox widget
      (live filter, arrow and Ctrl+N/P highlight, digit codes only on an empty filter,
      depth-aware candidates) wired through explicit stage hooks, and make `p` a Move
      stage that previews and saves in two Enters."
  - id: subtrack_stages
    title: Add subtrack and the Parent row in add and edit stages
    depends_on:
      - parent_picker
    size: medium
    description:
      "subtrack_stages: ship `C` Add subtrack, the chip `＋` affordance, All-actions
      rows, a Parent breadcrumb row with the embedded picker in add and edit stages,
      Siblings and Under description context, tiered loud confirmation with truthful
      creation and move copy, and fail-closed teaching."
  - id: structure_gestures
    title: Nest, lift, and remove-and-lift as pending structure edits
    depends_on:
      - subtrack_stages
    size: medium
    description:
      "structure_gestures: add `>` nest and `<` lift as batchable pending arrangement
      edits with delta badges and a pending bar that names nests, lifts, and moves, save
      them through the loud two-Enter confirm, and turn parent removal into a teaching
      stage with Lift and remove."
  - id: depth_drag
    title: Depth-aware pointer drag with an honest drop caret
    depends_on:
      - structure_gestures
    size: medium
    description:
      "depth_drag: let a deliberate horizontal drag offset choose a new depth, with a
      caret that names the destination parent, legal targets bounded by cycles and the
      depth cap, and plain vertical drags still confined to siblings."
  - id: track_follow_through
    title: Track Card entry, post-apply track sync, and the Tracks cabinet ghost
    depends_on:
      - depth_drag
    size: medium
    description:
      "track_follow_through: land Track Card `=` on the track's own choice, request the
      album sync after outline-changing saves and undos with honest refresh states,
      follow open track pages that moved, add a render-time `＋ subtrack` ghost to the
      Tracks cabinet, and correct the Track Card glossary entry."
  - id: acceptance
    title: Real-Obsidian acceptance, docs coherence, and the usability check
    depends_on:
      - track_follow_through
      - cli_truthful_tracks
    size: medium
    description:
      "acceptance: run the full writer and UI e2e suites against a bob built from
      master, walk every subtrack gesture in real Obsidian on a scratch vault with
      light, dark, desktop, and 375 px screenshots, reconcile the docs, hand Bryan a
      usability script, and mint the sibling-reorder decision record if accepted."
proposed_by: bbugyi200.athena.1kn
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-06 14:46:10
status: wip
---

# Plan: Subtrack authoring in the album Schema Card

## Context

Bryan wants to specify album subtracks in the property card editor. On an album, record,
or track, `=` opens the album **Schema Card**, the only editor for the `record:` schema
and the choice `parent:` that makes a subtrack. This epic finishes that card instead of
adding a new surface. The `+` Property Editor keeps routing the `record` map to the
Schema Card, and the Record Card keeps only picking choice values.

The consolidated research report,
`research:202612/subtrack_outline_editing/subtrack_outline_editing__final.md`,
re-verified the current state in source. Bryan accepted every requirement in it except
the memory changes, which this plan puts under memory decisions. The report established
these facts:

- bob 0.7.0 already accepts everything this design needs:
  `choice.add {parent, position}`, `choice.set {parent}`, `choice.move`,
  `choice.remove`, exact inverses, and the `album_subtracks_v1` capability. **No new op,
  no CLI contract break, and no `!` is needed.**
- **No gesture creates a subtrack.** `c` always adds a top-level choice, so each new
  subtrack takes two commits.
- The shipped `p` Parent picker is broken as an interaction (B4). Typing in its filter
  never repaints the list. It has no arrow selection. Enter re-picks the current parent,
  which silently cancels. Digits are hijacked while filtering. A pick drops into browse
  mode, so you need a second Enter.
- Nested fields compile reorders in the wrong order space (B1/B2). The card arranges in
  painted pre-order, but bob indexes the **declared** YAML list. Nudges, drags, and `c`
  adds therefore land somewhere other than where they were previewed. A `p` reparent
  lands at whatever sibling slot its old declared index implies (B3).
- bob's dry-run `tracks.rewrites` lists nearly every page of a nested field for any edit
  (C3, open bug bead `bob-cli-v2`). It ignores `tracks:` selection (C2). A reparent
  never replans `walk_by` record walks (C1).
- After a save, the plugin suppresses its own echo, so a previewed "1 page moves"
  doesn't happen on disk until some later sync (B8).

### Governing decisions

- `decisions:album-subtracks-nest-by-choice-parent`: the parent lives on the choice, and
  records keep flat values. Reparenting moves pages and can break hand-written links, so
  moves are loud.
- `decisions:album-tracks-are-stored-projections`: `bob albums sync` is the only track
  writer. The editor requests sync and never writes pages.
- `decisions:album-choices-carry-descriptions` and
  `decisions:album-fields-carry-descriptions`: a new subtrack still needs its
  one-sentence description. The Siblings and Under context exists to help write that
  boundary.
- `decisions:tree-notes-walk-sibling-rings`: reorders never leave the sibling ring. That
  is the precedent for this plan's one-sentence model.
- `decisions:q-and-ctrl-bracket-mirror-esc`: every new layer (the picker, stages,
  pending structure) backs out one layer per Esc, `q`, or `Ctrl+[`, through Esc's own
  dispatch.
- `decisions:cabinets-absorb-catalogs-at-render-time`: the Tracks cabinet ghost exists
  only at render time.
- `decisions:mac-capture-is-a-thin-client`: no capture or Mac change.
- `decisions:bob-cli-releases-ride-a-daily-train`: the bob-cli fixes change JSON values
  only. No `Cargo.toml` or `CHANGELOG.md` edits and no `!`.

## The design

### One sentence

**Reorders move a choice among its siblings. Structure changes only through gestures
that say so.** Alt+J/K, `m`, and plain drags never change a parent. `C`, the Parent row,
`p`, `>`/`<`, Lift and remove, and a deliberate sideways drag can. Every one of those
names its destination before it saves.

### Settled product rules

Bryan accepted the research recommendations, so these rules are fixed:

1. **Tidy-on-write.** A save that touches a single-value Choices field writes the
   field's declared YAML in outline pre-order (children under their parents). On a field
   that was out of convention, the first save also tidies. The preview says so ("also
   tidies Section's YAML into outline order · no pages move"). Tidying never changes
   sibling order, so it never changes a page.
2. **Key meanings.** `c` adds a sibling right after the selection, under the same
   parent. `C` adds a subtrack as the selection's last child. On a field row, `c` or
   `+ choice` adds a root at the end. A reparent lands as the destination's **last
   child**.
3. **Vocabulary.** The card says "subtrack" and "parent" even when the field has
   `tracks: false`. The editor never flips `tracks:` as a side effect, and untracked
   fields simply omit page lines.
4. **Post-apply sync.** After an apply or undo that changes tracks, the card requests
   the album sync itself and reports the outcome honestly.
5. **Nest and lift ship as `>`/`<`.** I chose to ship them as keys, because they match
   the Vim shift idiom and are unclaimed in the card. They also get All-actions rows for
   discoverability. Tab is rejected (Emoji Slot owns it), and Alt+H/L is rejected
   (Alt+←/→ are nudge aliases).

### Final key map (single-value Choices field, choice selected)

| Key                                              | Visible as        | Effect                                                                          | Loudness                    |
| ------------------------------------------------ | ----------------- | ------------------------------------------------------------------------------- | --------------------------- |
| `c`                                              | Add choice        | Sibling right after the selection, same parent. On a field row: root at the end | Quiet                       |
| `C` / chip `＋`                                  | Add subtrack      | New last child of the selection                                                 | Quiet (names the new page)  |
| `Enter`                                          | Edit choice       | Label, emoji, description, plus a **Parent** row                                | Loud only if Parent changes |
| `p`                                              | Parent…           | Move stage with the picker open. Lands as last child                            | Loud                        |
| `Alt+P` (inside stages)                          | Change…           | Opens the picker on the stage's Parent row                                      | (stage's tier)              |
| `Alt+J/K`, `Alt+Shift+J/K`, `Alt+←/→`, `m`, drag | Move              | Sibling group only, subtree as one block, clamped at the ends                   | Quiet                       |
| `>` / `<`                                        | Nest / Lift       | Pending: last child of the previous sibling / its parent's next sibling         | Loud on save                |
| sideways drag                                    | Nest/lift by drag | Depth follows horizontal offset. The caret names the parent                     | Loud on save                |
| `Ctrl+D` on a parent                             | Remove            | Teaching stage offering **Lift N & remove**                                     | Loud                        |

Esc, `q`, and `Ctrl+[` back out one layer at a time: close picker → cancel stage → leave
hint mode → revert pending arrangement → close card.

### What it looks like

The browse outline. Flat fields keep today's wrapping chip cloud and only nested fields
become an outline:

```text
 Section · Choices · 15 choices · walks records
   👋 Intro
   🧱 What is SASE?                                      ·4
   │  ⚙️ Config, Plugins, and Services
   │  🧩 Macros
   │  🖥️ TUI                                            ·2   ＋
   ┃  ┃  ⌨️ Keymaps                       ← selected subtree rail tinted (album accent)
   ┃  ┃  🎨 Themes
   │  🛠️ Tools + Compute
   🔭 Future
 c choice · C subtrack · p parent · > nest · < lift · ⏎ edit · ⋯ all actions
```

The Add subtrack stage (`C` on 🧱 What is SASE?):

```text
┌ New subtrack ──────────────────────────────────────────────────────┐
│ Parent   🧱 What is SASE? · last of 5                  Change… ⌥P │
│ ☻  Label        [ Tools + Compute                              ]  │
│    Description  [ What SASE runs on: models, machines, and CI. ]  │
│    Siblings · ⚙️ Config, Plugins, and Services · 🧩 Macros · +2    │
│    Under    · 🧱 What is SASE? — SASE as a whole: a meta-harne…   │
│                                             Save ⏎   Cancel esc   │
└────────────────────────────────────────────────────────────────────┘
  Creates Section › What is SASE? › Tools + Compute · new page
```

The Move stage (`p` on 🧩 Macros, after picking 🖥️ TUI):

```text
┌ Move 🧩 Macros ────────────────────────────────────────────────────┐
│ Parent   🧱 What is SASE?  →  🖥️ TUI · last of 3       Change… ⌥P │
│ Section › What is SASE? › Macros → Section › What is SASE? › TUI › │
│ Macros · 1 page moves · 3 rewritten                                │
│ Links to moved pages may need updating.                            │
│                                             Move ⏎   Cancel esc   │
└────────────────────────────────────────────────────────────────────┘
```

The picker, open inside a stage, with the filter typed:

```text
│ ┌ Filter parents ───────────────────────────────────────────────┐ │
│ │ tu▏                                                            │ │
│ └────────────────────────────────────────────────────────────────┘ │
│ ▸ What is SASE? › 🖥️ TUI                                            │
│   What is SASE? › 🛠️ Tools + Compute                                │
│   Excludes 🧩 Macros and its subtracks · 1 hidden (deeper than 16)  │
```

A pending structure edit (`>` then `<`):

```text
   🧱 What is SASE?
   │  🖥️ TUI
   │  │  🧩 Macros                     ↳ TUI
   🔭 Future                           ↰ top
 ↳ 1 nest · ↰ 1 lift · ⏎ preview · esc revert · u step back
```

After saving: `Saved · refreshing tracks…` changes to
`Saved · tracks refreshed · 1 page moved`. If sync held or failed, it says so instead,
with **Open** or **Retry sync**.

### Reliability core

A single-value Choices field is edited as a **tree projection**: a parent map plus the
ordered sibling groups, painted in pre-order. Every gesture edits the projection. On
save, the DOM-free compiler built in `choice_tree_core` does the following:

1. Derives the target declared order as the projection's pre-order.
2. Emits `choice.set {parent}` top-down in target pre-order, so no intermediate state
   forms a cycle.
3. Emits `choice.move`s against the **declared** list.
4. Appends any `choice.add {parent, position}`.
5. **Replays bob's semantics locally**, including bob's per-op validation and depth cap,
   and requires the replay to equal the projection. Otherwise the result is
   `compile-mismatch` and nothing is sent.
6. Dry-runs through bob for the consequence.
7. Applies one envelope, which makes one commit with one undo.

A new bob-side placement op stays deferred. Every gesture maps onto existing ops, and
the local replay makes the plugin self-verifying. Reopen that if agents start editing
outlines through `bob albums update` directly.

### Fail-closed rules

| Situation                                    | Behaviour                                                                                                                                                                                 |
| -------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| List Choices field                           | No `C`, Parent, `>`/`<`. Pressing them bumps and says "Subtracks need a single-value field"                                                                                               |
| Held outline (`album_choice_parent_invalid`) | Paints declared order as today. Reorders stay flat and truthful. Structural gestures are disabled behind a calm **Outline held** badge that names the problem and jumps to the line (`y`) |
| Report lacks `album_subtracks_v1`            | All parent gestures hidden. `c` adds a plain sibling                                                                                                                                      |
| Depth cap 16                                 | The picker hides destinations that are too deep and says how many. Gestures bump and announce "Already 16 levels deep"                                                                    |
| Stale fingerprint                            | Refuse and repaint, never rebase                                                                                                                                                          |
| Card closed mid-save                         | Save finishes. A Notice reports the result and the sync outcome                                                                                                                           |
| Mobile                                       | Read-only (unchanged)                                                                                                                                                                     |

## Delivery rules for every phase

- **Repos.** `cli_truthful_tracks` works in bob-cli. Every other phase works in the
  linked **bob-plugins** repo (Bob Ledger Tools). Open it with `/sase_repo` and read its
  `AGENTS.md` first.
- **Plugin phases are serialized on purpose.** Each one regenerates
  `plugins/bob-ledger-tools/main.js`, bumps the plugin version per the repo convention,
  and touches shared Schema Card fragments and `styles.css`. Only `choice_tree_core`
  (new files) runs beside the bob-cli phase.
- **bob-plugins gates.** Edit `src/` fragments only. Keep each hand-edited fragment at
  or below 1000 lines, splitting into new fragments listed in `src/fragments.json` when
  needed. Then run `npm run build`, `npm test`, and `npm run docs:check`, then
  `bob plugins sync`, following AGENTS.md if it refuses. Register new test scripts in
  `package.json`. Run the writer e2e (`scripts/obsidian-album-schema-writer-e2e.cjs`)
  with `BOB_BIN` pointing at a `bob` built from current bob-cli master, so real-bob
  assertions run instead of `UNRUN`.
- **bob-cli gates.** Run `just check`, and `just docs-check` for docs edits. Never edit
  `Cargo.toml` versions or `CHANGELOG.md`.
- **Docs.** Each phase documents its own behaviour in the plugin reference
  (`docs/albums.md`, `docs/track-card.md` in bob-plugins). New hotkeys belong in the
  plugin reference. bob-cli's `docs/reference/plugins/` is a generated mount, so never
  edit it.
- **Never touch Bryan's live vault in tests.** Use the hermetic env and scratch vaults.
- Phase workers record discovered work as `PROPOSED FOLLOW-UP:` notes on their phase
  bead.

## Phase sections

### cli_truthful_tracks — Truthful tracks consequence and outline-aware walk replans in bob

Files: `src/native/albums/update/ops.rs` (`build_tracks_consequence`,
`tracks_for_field`, `ring_and_ancestors`), `src/native/albums/update/plan.rs`
(`walk_needs_replan`), `docs/records.md`. Read `src/native/albums/track_render.rs`
(`render_track_with_cache`, `render_track_walk_line`, the chapter section renderer) to
learn what each page depends on.

1. **Rewrites mean bytes change (C3, bead `bob-cli-v2`).** Today the code seeds
   `ring_and_ancestors` for every key unconditionally. Replace that with a per-page
   comparison of the schema-derived inputs a track page renders. For each key with a
   page on both sides, derive a signature of everything `render_track_with_cache` reads
   from the schema for that page:
   - path and ancestors
   - parent key, label, and link
   - title, label, emoji, description (summary and lede), and alias inputs
   - the sibling ring's membership and order, plus the previous and next neighbours'
     labels and paths
   - the field's label and list-ness, and the album title and nouns used on the page
   - the ordered descendant subtree's keys, labels, descriptions, and paths (chapter
     sections)
   - whether the page is a parent (tally head)

   A page is in `rewrites` exactly when its signature differs and it is not a move.
   Record membership is unchanged by schema ops, so the signature ignores it. Keep the
   JSON shape (`choices`, `moves`, `rewrites`). A created choice keeps an empty `before`
   crumb, which the plugin renders as "Creates …".

2. **Respect `tracks:` (C2).** Build before-paths from the before declaration's
   effective track fields and after-paths from the after declaration's
   (`effective_track_fields`). Exclude keys that sync would skip as unsafe. A field
   tracked on neither side yields no entry. Cover `tracks: false` and a listed selection
   that omits the field.
3. **Outline-aware walk replan (C1).** `walk_needs_replan` compares the selected field's
   effective outline **pre-order** (the order grouped walks follow). Use the same
   outline function as the walk planner, not declared order. A reparent that changes
   pre-order replans. An outline-neutral declared move (a tidy) does not.
4. **Tests.**
   - A cross-check test plans tracks on a temp-vault fixture with members, before and
     after each op, through the real track planner. It asserts that the consequence's
     `moves[].to` ∪ `rewrites` ∪ created pages equal exactly the set of track paths
     whose planned bytes differ. The op matrix:
     - description edit on a nested leaf, which must report the leaf plus the ancestor
       chapters that embed its lede, and never its siblings or other branches
     - label edit on a middle node
     - sibling reorder
     - outline-neutral declared move, which must report no `tracks` entry
     - subtree reparent
     - child add and root add
     - leaf remove
     - an edit on an untracked field, which must report no entry
   - Unit tests cover C1 in both directions.
   - The existing `reparent_preview_lists_moves_and_rewrites` must still pass with
     truthful counts.
5. **Docs (`docs/records.md`).** State that choice `position` indexes the field's
   **declared** YAML list, not the painted outline. State that `choice.set {parent}`
   keeps the entry's declared slot, so editors pair it with `choice.move`s to keep
   declared order in outline pre-order. Define `tracks.rewrites` as the other pages
   whose bytes change, with untracked fields excluded. Note that walk replans follow
   outline pre-order.
6. Close the READY bug bead `bob-cli-v2` with `sase bead close`, naming the fixing
   commit.

Done when: `just check` and `just docs-check` pass, the cross-check matrix is green, and
a live dry run (`bob albums update -d`, nothing written) of a description edit on a
nested leaf no longer reports the whole field.

### choice_tree_core — DOM-free choice tree, bob-semantics replay, and declared-order compiler

Add a new pure fragment beside `241we-plugin-choice-outline.js` (for example
`241wf-plugin-choice-tree.js`), plus exports for tests. It has no DOM and no plugin
state. The names below are illustrative.

- **Model.** `fromChoices(choices, {list})` returns a tree with `parentOf`, ordered
  `childrenOf` per parent (the root group included), `declared` keys, and labels and
  emoji. Sibling order is the declared relative order, matching bob's `ChoiceOutline`. A
  held outline (unknown parent, self-parent, cycle, too deep, non-string parent, list
  field with parents) returns `held: true` with problems, and every structural gesture
  refuses on it. `preorder(tree)`, `depthOf`, `subtreeHeight`, `siblingsOf`, and
  `slotOf` (index within siblings) round it out.
- **Replay.** `replay(entries, ops)` mirrors bob's documented semantics and per-op
  validation:
  - `choice.add`: insert at `position`, defaulting to append. The parent must exist.
  - `choice.set {parent}`: parent change only, the declared slot is unchanged, and
    `null` clears it.
  - `choice.move`: remove, then insert at `position`.
  - `choice.remove`: refuses `choice_has_children`.
  - Cycle, self, and depth-cap refusals must match `validate_choice_parent` exactly.
    Read `ops.rs` (`ancestor_depth`, `subtree_height`) and mirror the arithmetic,
    including the cap of 16.
  - The result carries the refusal code bob would use.
- **Compile.** `compile(savedChoices, target, {add})` follows steps 1–5 of the
  reliability core. A pending add uses a placeholder key in replay. It returns
  `{ok, ops, tidied, parentChanges, moveCount}` or `{ok: false, code}`. Use
  `compile-mismatch` when the replay disagrees, and bob's refusal code when replay
  validation refuses. Reuse the absolute-order emitter idea from
  `schemaArrangeAbsoluteOrderOps` in declared space. On a flat field, compile emits
  exactly the ops today's flat compile emits.
- **Gestures.** Each returns a new target tree or `{refused, reason, copy}` with
  teaching copy:
  - `reorderSibling(key, toIndex)`, clamped
  - `reparentLast(key, parent|null)`
  - `planAdd({after: key} | {childOf: key} | {root: true})`, which returns
    `{parent, siblingIndex}`
  - `nest(key)`: becomes the last child of the previous sibling, or "Nothing above
    ‹label› to nest under"
  - `lift(key)`: becomes the parent's next sibling, or "‹label› is already top level"
  - `liftChildren(key)`: children take the key's slot under its parent, in order
  - `transfer(key, parent, index)`, the general form drag needs
- **Candidates.** `parentCandidates(tree, key)` returns a "No parent · top level" row
  first, then pre-order rows `{value, label, emoji, depth, crumbs, code}`. It excludes
  the key, its descendants, and destinations where the destination depth + 1 + the key's
  subtree height would exceed the cap, and reports `{excludedSubtree, hiddenForDepth}`
  counts. For a new choice (`key` absent), only the depth rule applies. Leave
  `albumChoiceParentCandidates` and the Record Card pickers unchanged.
- **Tests.** Add `scripts/test-ledger-tools-choice-tree.cjs`:
  - every gesture and refusal
  - a fixture copied from the SASE zettel shape (an out-of-convention `tui` declared
    after unrelated roots), proving that compile tidies without changing any sibling
    order
  - a deterministic seeded property test (≥ 500 random trees up to depth 6 × random
    gesture sequences). It asserts that compile → replay equals the target, that
    declared order equals pre-order afterwards, that every emitted op passes replay
    validation, and that flat fields compile identically to the legacy compiler.

Done when: the module is exported, `npm test` is green, and no UI behaviour changed.

### sibling_arrange — Sibling-scoped arrangement and declared-order writes in the Schema Card

Wire the tree core into the Schema Card's arrange and write paths. Relevant code:
`241w-plugin-album-schema-model.js` (`albumHeaderPresentField`),
`241xa-plugin-schema-arrange-model.js` (`createArrangement`, `compileAlbumArrangement`,
`simulateAlbumOps`), `241xb-plugin-schema-arrange-dom.js`
(`schemaArrangeScopesFromAlbumModel`, drag gap math, `schemaArrangeIsLoudAlbumReport`),
`241yb-plugin-album-schema-arrange.js`, `241ye-plugin-album-schema-place.js` (the add
ghost), and `241yh-plugin-album-schema-parent.js` (`schemaPickParent`).

1. **Projection.** A single-value Choices field arranges as **one arrangement scope per
   sibling group**. The root group keeps today's `choices:<field>` id, so flat fields
   are unchanged. Child groups get a parsable id built with a separator no choice key
   can contain, plus one helper that parses it. Pre-create an empty child group for
   every choice of an eligible field. Painting derives pre-order from the projected
   groups, so a moved parent carries its subtree as one block. List fields and held
   outlines keep one flat declared-order scope.
2. **Engine `transfer`.** Add `transfer(fromScope, toScope, id, index)` to
   `createArrangement` with the same undo, coalescing, journal, and dirty semantics as
   moves. Unit-test it now. `structure_gestures` and `depth_drag` will use it, so the
   projection shape must not need reworking later.
3. **Reorders stay among siblings.** Alt+J/K, Alt+Shift+J/K, Alt+←/→, `m` gap badges,
   and pointer drag act only within the selected choice's sibling group. At a group end
   they clamp with the existing bump and an announcement ("First among What is SASE?'s
   subtracks"). Drag's legal gaps are only that group's gaps.
4. **Compile through the core.** `compileAlbumArrangement` routes every single-value
   Choices field through the tree compile (declared-space moves, tidy, replay proof).
   The fields scope and bank arrangements are untouched. Existing flat-field arrange
   tests must pass unchanged.
5. **`c` adds after the selection.** From a selected choice, `c` opens the add stage for
   a sibling right after it, under the same parent. From a field row, `c` or `+ choice`
   adds a root at the end. The add ghost lives in the target sibling group, and Alt+J/K
   slide it only there. The op is the compile output: any tidy moves, then
   `choice.add {parent, position}` in declared space.
6. **`p` lands last.** The existing picker's pick compiles through `reparentLast`, so
   the envelope is `choice.set {parent}` plus the landing and tidy `choice.move`s, and
   the choice becomes the destination's last child. The picker UI itself is rebuilt in
   `parent_picker`.
7. **Capability gate (B6).** Hide `p` and any parent-bearing add when the album report
   lacks `album_subtracks_v1`, matching how descriptions gate on
   `album_choice_descriptions_v1`.
8. **Truthful text.** When a compile tidies, the pending bar and preview add "also
   tidies ‹Field›'s YAML into outline order · no pages move". Add a `moves` reason to
   `schemaArrangeIsLoudAlbumReport`: a report whose `tracks` consequence has moves is
   loud. Reorders never move pages, so they stay quiet.
9. **Tests.** Update the arrange, place-drag, and card tests for sibling scopes. Add
   cases for clamping at group ends, a subtree moving as one block, and drag gaps
   confined to the group. Extend the writer e2e with real bob for:
   - a nudge of a nested child
   - an add after a nested child
   - a subtree reparent landing last
   - a reorder on an out-of-convention field (the tidy)

   Each must save as one commit, and `u` undo must restore the original YAML bytes.

10. **Docs.** Update `docs/albums.md`: reorders stay among siblings, `c` adds after the
    selection, `p` lands last, and tidy-on-write.

### outline_visuals — Quiet outline painting for nested Choices fields

Paint nested fields so the structure reads at a glance without decoration.

- **Flat fields stay a chip cloud.** Nothing new appears until a field actually nests.
  The first nest animates cloud → column with the existing 140 ms FLIP.
  `prefers-reduced-motion` disables it.
- **Rails.** Use 1 px hairlines in `--background-modifier-border`, hanging from the
  parent's emoji centre. Indent about 1.1em, aligned to the label axis (replacing
  today's cramped 0.85em). No per-depth colours and no nested boxes.
- **Selected subtree.** The selected choice's rails tint with the album accent at about
  35–40% (`color-mix`), which says "these move together".
- **Child tally.** Parents show a muted direct-child count (`·4`) after the label.
- **Indent cap.** At most 5 visual steps on desktop and 3 at narrow widths (≤ 480 px).
  Deeper rows show a compact ancestor pill (`… › TUI`). Full ancestry stays in the
  accessible name and tooltip.
- **No overflow (B7).** Draw rails with padding and `box-sizing: border-box` instead of
  `width: 100%` plus `margin-left`. Truncate long labels with an ellipsis and give them
  a full-text tooltip. Add a test that the outline never scrolls horizontally at 375 px.
- **Accessibility.** Implement the WAI-ARIA tree pattern **fully**:
  `role=tree/treeitem/group`, `aria-level`, `aria-setsize`, `aria-posinset`,
  `aria-selected`, and `aria-activedescendant` on the focused container. If any part
  cannot be made correct, use semantic nested lists without tree roles instead. A
  partial tree is not acceptable. Announce gesture results politely through the existing
  live region ("Tools + Compute, under What is SASE?, 4 of 4"). Keep the visible focus
  ring.
- **Themes.** Use theme tokens only, and check light and dark. Under `forced-colors`,
  rails use CanvasText and the selected tint uses Highlight.
- **Tests.** DOM tests cover structure, ARIA attributes, the indent cap, and flat-field
  byte-identical markup. Run the album UI e2e at desktop and 375 px.
- **Docs.** Describe the nested display in `docs/albums.md`.

### parent_picker — One rebuilt, keyboard-first Parent picker widget

Replace `241yh`'s wrapper chain with a shared widget that `p` uses now and the stage
Parent rows reuse in `subtrack_stages`.

- **Model (DOM-free).** State is `{filter, highlight, digitPrefix}`. Candidates come
  from the tree core's `parentCandidates`. The filter is a case-insensitive match on
  label, key, and ancestor crumbs, ranked label-prefix > label-substring > crumb/key.
  ↑/↓ and Ctrl+N/Ctrl+P move the highlight, clamping with a bump. Home/End go to the
  ends. Digit codes fire only while the filter is empty, so digits type normally once
  text is present. The initial highlight is the current parent.
- **DOM.** Use the combobox pattern: the input has `role=combobox`, `aria-controls`, and
  `aria-activedescendant`, over a `listbox`. Typing repaints **only the list region**,
  preserving caret, selection, and IME composition.
  - Unfiltered rows show the indented outline with rails.
  - Filtered rows show muted crumbs (`What is SASE? › `) and the label, with the match
    subtly marked.
  - "No parent · top level" is the first row, and the current parent wears a muted
    `current` tag.
  - Muted footnotes: "Excludes ‹label› and its subtracks" and "N hidden · deeper than 16
    levels".
  - Empty state: "No matching parents."
  - Rows never overflow (B7).
- **Explicit hooks.** Give the Schema Card a small stage-kind handler registry (draft,
  build, keydown, enter, op) and register the Move stage and picker through it. Delete
  the `schemaParentWireCard` prototype-wrapping chain.
- **`p` becomes a Move stage.** Browse `p` on an eligible choice opens **Move ‹emoji
  label›** with the picker open and focused.
  - A pick (Enter on the highlight, a click, or a digit code) closes the picker and
    **keeps the stage**.
  - The Parent row then shows `old → new · last of N`, and the stage dry-runs at once.
  - Status paints bob's consequence, led by the move crumbs: `includes N subtracks`,
    then page counts, then "Links to moved pages may need updating". The formatter lives
    here and is shared. It renders an empty `before` as **Creates ‹crumb›** (C4).
  - The primary button reads **Move ⏎**. Enter applies once that revision's preview has
    painted (existing latch), so a move always takes two Enters: pick, then save.
  - Picking the current parent disables the primary button and shows "Already here".
  - `p` (outside text inputs), Alt+P, or the row's **Change…** button reopens the
    picker.
  - Esc closes the picker. The next Esc cancels the stage.
- **Tests.** Cover each B4 defect as a regression test:
  - typing filters and repaints
  - arrows and Ctrl+N/P move the highlight
  - Enter picks the highlight, not the current parent
  - digits type while filtering
  - a pick keeps the stage and paints the preview

  Also cover caret preservation and the Esc ladder. In the writer e2e, do a
  keyboard-only reparent (filter, arrows, Enter, Enter) with one commit and an undo
  round trip.

- **Docs.** Document the picker keys and the Move stage.

### subtrack_stages — Add subtrack and the Parent row in add and edit stages

The authoring feature itself.

- **`C` Add subtrack** on an eligible selected choice opens the add stage with Parent
  preset to the selection, landing last. The stage title reads **New subtrack** when a
  parent is set and **New choice** otherwise, and it updates live.
- **Chip `＋`.** On hover, focus, or selection of an eligible choice, show a quiet `＋`
  at the chip's trailing edge, titled "Add subtrack under ‹label› (C)". It is keyboard
  reachable and has an accessible name. Clicking it is the same as `C`.
- **Discoverability.** All actions (`⋯`) lists **Add choice** `c`, **Add subtrack** `C`,
  and **Parent…** `p`. With an eligible choice selected, the hint strip reads
  `c choice · C subtrack · p parent`.
- **Parent row** is the first row of both the add stage and the Enter edit stage.
  - It shows the destination breadcrumb with emoji (`None · top level` for roots), a
    slot hint (`after ⚙️ Config` / `first` / `last of N`), and **Change… ⌥P**.
  - Alt+P from any stage control, or Enter/Space on the button, opens the shared picker
    inline under the row. First confirm Alt+P is unclaimed by the card and by Obsidian
    defaults (handle it by `event.code` so macOS Option doesn't type π). If it is
    claimed, pick an unclaimed Alt chord and document it.
  - A pick returns focus to the control that had it.
  - In the add stage, changing Parent moves the ghost to the new group's end.
  - In the edit stage, a changed parent shows `old → new` in the accent.
- **Siblings and Under context (B5).** Replace the description input's pre-order
  "Nearby" (`241yi-plugin-album-schema-descriptions.js`) with two lines:
  - **Siblings**: the destination group's true siblings, nearest to the landing slot
    first, truncated with `+N`.
  - **Under**: the parent's label and its description, omitted for roots.

  Both update live when Parent changes, so a subtrack's description is written as a
  boundary inside its parent.

- **One envelope.**
  - The edit stage merges the label, emoji, and description `choice.set` with the
    compiled parent change and moves.
  - The add stage is any tidy moves plus `choice.add {parent, position}`.

  Either way: one preview, one commit, one undo.

- **Loudness tiers.**
  - Sibling and subtrack adds are quiet: one Enter saves. When the field is tracked, the
    status names the page they create ("Creates Section › What is SASE? › Tools +
    Compute · new page").
  - Any parent change is loud. It uses the Move stage's consequence copy, the primary
    button reads **Move & save ⏎**, and the preview latch applies.
- **Fail-closed teaching.** Apply the fail-closed table, including the held-outline
  badge on the field row with its jump to the line and the depth-cap bump.
- **Tests.** Unit and card tests cover:
  - `C` → label → description → Enter creates a nested choice in one commit, with YAML
    in pre-order
  - an edit-stage parent change plus a label change applies in one commit
  - Siblings and Under content
  - the gates

  Run the writer e2e for both stages, each with an undo round trip.

- **Docs.** Document Add subtrack, the Parent row, `＋`, All actions, and the vocabulary
  rule.

### structure_gestures — Nest, lift, and remove-and-lift as pending structure edits

- **`>` Nest** makes the selection the last child of its previous sibling. **`<` Lift**
  makes it its parent's next sibling. Both are **pending arrangement edits** through
  `transfer`, so several can be batched. They paint live in the outline and refuse with
  a bump and copy at the edges (previous sibling missing, already top level, depth cap,
  list field, held outline, capability).
- **Delta badges.**
  - nested item: `↳ ‹new parent›`
  - lifted item: `↰ top` or `↰ ‹new parent›`
  - plain reorder: keeps `↑n`/`↓n`

  The pending bar names the kinds separately:
  `↳ 1 nest · ↰ 1 lift · ↕ 2 moves · ⏎ preview · esc revert · u step back`.

- **Save.** Enter previews. Any parent change makes the report loud, so bob's
  consequence paints with the shared formatter and a second Enter applies. The result is
  one envelope with one commit and one undo, and `u` steps back pending edits one at a
  time.
- **All actions.** Add **Nest under previous** `>` and **Lift out** `<`, each with its
  enabled state.
- **Remove a parent.** `Ctrl+D` on a choice with children opens a teaching stage: "🧩
  Macros has 2 subtracks. Move them first (p), or lift them to What is SASE? and remove
  Macros." The primary action is **Lift 2 & remove ⏎**. It is loud, and its envelope is
  the compiled `liftChildren` plus `choice.remove`, with one undo. bob's existing
  refusals for choices that records still use stay as they are.
- **Tests.** Cover the model and card for nest, lift, batches, refusals, and badges. In
  the writer e2e, cover nest, lift, a mixed batch, and remove-and-lift, each with an
  undo round trip.
- **Docs.** Document the keys, badges, and remove-and-lift.

### depth_drag — Depth-aware pointer drag with an honest drop caret

- **Vertical drags stay among siblings** (as built in `sibling_arrange`). A deliberate
  horizontal offset of at least one indent step changes depth, using the outliner rule.
  At a gap, the legal depths run from the depth of the row below up to one more than the
  depth of the row above. They are further bounded by the cap and by never dropping into
  the dragged subtree.
- **The caret says so.** It indents to the chosen depth and shows `↳ ‹parent›` or
  `↰ top` while the drop would change a parent.
- **Drop.** The drop records a pending `transfer` plus reorder, which saves like any
  pending arrangement and is loud if a parent changes. Esc cancels the drag. Autoscroll
  works as today, and reduced motion is respected.
- **Accessibility.** Drag needs only a single pointer. Keyboard equivalents already
  exist: Alt+J/K, `>`, `<`, and `p`.
- **Tests.** Pure, DOM-free drop-target math covers legal depth ranges, the cap, and
  self-subtree exclusion. Card drag tests cover sibling-only vertical drags and sideways
  nesting.
- **Docs.** Document depth drag.

### track_follow_through — Track Card entry, post-apply track sync, and the Tracks cabinet ghost

- **`=` lands on the choice (A9).** From a Track Card, or the album entrypoint resolving
  a track page (`242d-plugin-album-entrypoints.js`), `=` opens the Schema Card with the
  track's own choice selected and its field in view. It reads
  `track_field`/`track_value` from the page frontmatter through the existing
  `openAlbumSchemaCard(model, path, {field, choice})`. If the choice is gone, it falls
  back to the field.
- **Post-apply sync (A10, B8).**
  - After an apply or undo whose report carries a non-empty `tracks` consequence, the
    card waits for the post-write refresh, then requests
    `apiAlbumSync({ automatic: true })`. It coalesces with any in-flight sync, since
    sync is single flight.
  - The status region shows `Saved · refreshing tracks…`, then one of:
    - `Saved · tracks refreshed · N pages moved`
    - `Saved · 1 track held — edited by hand` with **Open**
    - `Saved · tracks could not refresh` with **Retry sync**
  - **Retry sync** runs only the sync and never replays the mutation.
  - If the card closed, the outcome goes to a Notice.
  - Keep the update service's own-echo suppression as it is.
- **Follow moved pages.** Once the sync settles, any open leaf showing a `moves[].from`
  path re-opens at its `moves[].to` path, so the reader stays on their page.
- **`＋ subtrack` ghost.** At the end of a Track Card's Tracks cabinet subtrack list,
  add a render-time ghost row **＋ subtrack**. It opens the Schema Card's Add subtrack
  stage under that track's choice. It shows only on desktop, with the capability, on an
  eligible field, with a valid outline. It is never stored
  (`decisions:cabinets-absorb-catalogs-at-render-time`).
- **Tests.** Cover entrypoint selection, the sync state machine (refreshed, held,
  failed, retry without replay, closed card), leaf following, and ghost gating.
- **Docs.** Update `docs/track-card.md` and `docs/albums.md`.

> [!decision] memory_track_card If accepted, this phase also corrects
> `sase/memory/glossary/track-card.md`. "`=` opens the album Schema Card at this track's
> field" becomes "at this track's own choice (its field in view)". Then run
> `sase memory init`. If declined, record a `PROPOSED FOLLOW-UP:` note instead.

### acceptance — Real-Obsidian acceptance, docs coherence, and the usability check

- Build `bob` from bob-cli master, which includes `cli_truthful_tracks`, and set
  `BOB_BIN`. Run the full writer e2e and album UI e2e suites.
- **Walk it in real Obsidian on a scratch vault** with the existing CDP harness. Never
  use Bryan's live vault. The walkthrough:
  1. Create a subtrack under a chapter with `C`.
  2. Reparent keyboard-only with `p` (filter, arrows, Enter, Enter).
  3. Nest with `>` and lift with `<` in one batch.
  4. Reorder siblings by drag and do a sideways depth drag.
  5. Remove-and-lift a parent.
  6. Undo each step.

  Assert:
  - one git commit per save
  - YAML back to its original bytes after the undo chain
  - track pages moved on disk after the post-apply sync
  - every preview's page counts equal the pages that actually changed

- **Screenshots.** Capture the outline, the stages, the picker, and pending badges in
  light and dark, at desktop width and at about 375 px. Attach them to the phase bead.
- **Docs coherence.** Make `docs/albums.md`, `docs/track-card.md`, and bob-cli
  `docs/records.md` agree with the shipped keys and copy. Run `npm run docs:check` and
  `just docs-check`.
- **Usability check.** End the phase with a short script for Bryan, without blocking on
  his answer: "On the SASE zettel album, add 'Macros' under 'Foundations', move that
  branch somewhere else, then undo it, without being told about `p`." Record anything
  confusing as `PROPOSED FOLLOW-UP:` notes.

> [!decision] memory_sibling_record If accepted, this phase mints a new `decisions`
> record through `/sase_memory_write`: **"Album editor reorders stay among siblings;
> structure changes are explicit."** It cites this plan, the research report, and the
> landing commits, then runs `sase memory init`. If declined, nothing is filed.

## Deferred (with their cheap later paths)

These are deferred, each with a cheap path later:

- nesting choices inside the Add field stage
- outlines for list fields
- a bulk outline modal
- parents in the capture grammar
- Mac Capture authoring
- auto-repair of hand-written links to moved pages
- a bob-side `choice.place` op

The depth cap (16) and bob's refusal to delete a parent that still has children
(`choice_has_children`) both stay.
