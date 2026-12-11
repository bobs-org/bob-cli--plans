---
tier: epic
title: Bob Refs ⌘P project/area scope filter (^cmd-p-ref-key)
goal: 'In Bob Refs, ⌘P opens a searchable picker that scopes the reference list to one
  project, area, or legacy ref collection, including everything filed beneath it, and a
  bare Return on the preselected "All" row clears an active scope. bob computes every
  ref''s ancestry; the Mac app only filters what bob returned.

  '
decisions:
  membership:
    ask:
      Should a scope include everything filed under the chosen note, not just its direct
      children?
    choices:
      hybrid:
        Subtree via bob's parent_chain plus exact direct parent; `sase` shows 259 refs,
        31 open
      direct:
        Direct parent only (chain still feeds badges/crumbs); `sase` hides 111 of its
        259 refs
    default: hybrid
    why: Verified counts show direct-parent scoping hides 22 of sase's 31 open refs
    answer: hybrid
  picker_domain:
    ask: Should the picker offer areas and legacy ref collections as well as projects?
    choices:
      full:
        Projects, then areas, then legacy collections such as obsidian_ref and sase_ref
      homes: Projects and areas only; obsidian_ref's 262 refs become unscopable
      projects:
        Projects only, as the task literally says; areas and collections are not
        pickable
    default: full
    why: dev scopes 557 refs and obsidian_ref holds 29% of the panel
    answer: full
  closed_projects:
    ask:
      Should closed (done or canceled) projects stay pickable, dimmed with a "closed"
      caption?
    default: true
    why:
      813 of the 908 panel refs are finished; past projects are what history browsing
      needs
    answer: true
  memory_scope_decision_record:
    ask:
      After shipping, add a decisions-web record that ref scope membership is bob's
      parent walk?
    memory:
      - decisions
    default: false
    answer: false
  memory_ref_panel_glossary:
    ask:
      After shipping, update the ref-panel glossary strand to name ⌘P and the scope
      token?
    memory:
      - glossary:ref-panel
    default: false
    answer: true
phases:
  - id: chain
    title: bob ref rows emit parent_chain (bob-cli)
    depends_on: []
    size: small
    description: "chain: add the additive `parent_chain` field (HomeResolver ancestry,
      area and project notes only, nearest first, `closed` flags, `[]` when no home) to
      every `bob ref list` / `find` / `show` row under schema 1, with synthetic-vault
      tests, a before/after bench, and docs/ref.md; `-P` keeps its direct-parent
      semantics.

      "
  - id: core
    title: RefsCore scope filter, ranker seam, and picker state (bob-mac-capture)
    depends_on: []
    size: medium
    description: "core: in bob-mac-capture's portable RefsCore, decode and round-trip
      `parent_chain`, add the scope-filter value with its membership predicate, apply it
      at the kind-scope seam of RefsRanker and RefsTabsRanker, build the pure picker
      state (rows, groups, counts, A4 selection rules, key-based commit, revalidation),
      and add `refs-rank --project`, all with RefsCoreTests.

      "
  - id: panel
    title: ⌘P picker card, scope token, and panel lifecycle (bob-mac-capture)
    depends_on:
      - core
      - chain
    size: medium
    description:
      "panel: in bob-mac-capture's app target, route ⌘P to a Change-Parent-styled picker
      card, hold the scope filter in RefsPanelModel with full kind-scope lifecycle
      parity (token, Backspace peel, Ctrl-C, remembered view), meet the
      refresh-correctness criteria, add the ⌘K/footer/empty-state/VoiceOver surfaces and
      the older-bob banner, update docs/refs.md and docs/keyboard.md, and land through
      macOS CI."
proposed_by: bbugyi200.apollo.research.8y.plan
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-11 08:07:49
status: wip
---

- **PROMPT:**
  [prompts/202612/refs_cmd_p_scope_filter.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/refs_cmd_p_scope_filter.md)

# Plan: Bob Refs ⌘P project/area scope filter

## Context

The `^cmd-p-ref-key` task in `~/bob/bob.md` asks for a `<cmd+p>` keymap in the
bob-mac-capture ref panel (Bob Refs) that prompts for a project and filters refs to it.
When the panel is already filtered, the first choice must be "all" (or similar), and a
bare `<enter>` without Ctrl-N/P must select it and clear the filter.

The lead research report
(`research:202612/refs_cmd_p_project_filter/refs_cmd_p_project_filter__final.md`)
recommends building it in two repos. bob-cli emits each ref's ancestry. Bob Refs adds a
local, key-selected picker and a scope filter that behaves exactly like the existing
kind scope. This epic adopts that design and its requirement adjustments as the
baseline.

Governing decisions (read each with `sase memory read decisions:<keyword>` before
changing the behavior it governs):

- `decisions:mac-capture-is-a-thin-client`: bob owns semantics. The app "may filter or
  rank what `bob` returned". JSON grows additively and the app decodes new fields with
  `decodeIfPresent`.
- `decisions:route-scopes-cover-task-homes` (ruling D6): ancestry and roles come from
  `HomeResolver`, never from an "easy walk" re-derived in a client. This is why the
  ancestry lives in bob and not in Swift.
- `decisions:reference-parent-is-projected-eagerly`: frontmatter `parent` is the
  authoritative residence, so it is where the walk starts.
- `decisions:books-are-read-chapter-by-chapter`: `book_<id>` projects hold exactly one
  ref, so the picker leaves them out (A7).
- `decisions:q-and-ctrl-bracket-mirror-esc`: the new card closes on `q` and Ctrl-[
  through Esc's own dispatch.
- `decisions:bob-cli-releases-ride-a-daily-train` and
  `decisions:release-bumps-merge-back`: phase `chain` ships on the daily train. No
  `Cargo.toml` or `CHANGELOG.md` edits, and no `!`, because the change is additive.

## Requirements (baseline; every adjustment called out)

- **R0 (task, kept verbatim).** ⌘P, while Bob Refs is key, opens a searchable in-panel
  prompt. When a scope filter is active, "All" is the first row and is preselected. A
  bare Return clears the filter, closes the prompt, and returns focus to the search
  field. It does nothing else and never opens a PDF.
- **A1 (report adjustment): membership is a subtree.** Membership uses the hybrid
  predicate, decided by bob's `parent_chain`:
  `member(route, ref) = equalFold(route, ref.parentRoute) || route ∈ ref.parent_chain`.
  The comparison is ASCII case-insensitive, like `bob ref list -P`. Membership never
  uses fuzzy matching, alias expansion, `.md` or `_ref` stripping, or prefix ancestry.
  Fuzzy matching only helps find picker rows.
- **A2 (report adjustment): picker domain.** Projects come first, then areas, then
  legacy and other parents. Each row has a kind badge, an ancestor crumb, and counts.
  The card is titled "Filter by project or area" and the token shows the bare route.
- **A3 (report adjustment):** closed projects stay in the picker, dimmed, with a
  "closed" caption.
- **A4 (report refinement of R0):** "All" is always pinned first and is preselected
  while the picker query is empty.
  - Filtered, empty query, Return: clear the filter.
  - Unfiltered, empty query, Return: close with no change.
  - A typed query selects the best-matching real row.
  - Return with zero matching real rows does nothing.
  - Committing the already-active route just closes.
- **A5 (report adjustment):** the filter is a second scope axis with exact kind-scope
  parity. The combined predicate is `usable ∧ scope-filter ∧ kind ∧ query`, applied at
  the ranker seam. The filter has a removable token and takes part in Backspace peel,
  Ctrl-C reset, and `RefsRememberedView`. It lives in memory only and is never
  persisted.
- **A6:** ⌘P is panel-local only. Caps Lock is ignored, IME composition passes through,
  and Ctrl-P stays "move previous".
- **A7:** `book_<id>` projects get no picker rows. They stay reachable through their
  ancestors.
- **A8:** bob owns ancestry and the contract grows additively. `schema_version` stays
  1. `bob ref list -P` keeps its direct-parent semantics.

**Planner adjustments (new in this plan):**

- **P1.** Every chain entry always carries `closed`, which is `false` for areas. The
  report's example omitted it on areas. Always-present fields match the convention in
  `src/native/ref_library/row.rs` and keep the Swift decoder trivial.
- **P2.** A plan holds at most five decisions, so the report's other open questions are
  settled at its own defaults:
  - Book-project rows are omitted (A7).
  - An unfiltered empty-query Return closes unchanged. Preselecting the selected ref's
    parent is a follow-up.
  - The wording is "Filter by project or area", a bare-route token, and a "⌘P Scope"
    footer hint. With `picker_domain = projects` the title is "Filter by project".
  - An older bob gets a banner, not a degraded picker.
  - There is no `--under` CLI flag.
- **P3.** A path-form parent such as `bob.md` from `[[bob.md|bob]]` does not get its own
  picker row when the same row's chain already names that note. Rows are compared
  case-insensitively, ignoring one trailing `.md`.
- **P4.** `core` runs in parallel with `chain`. This plan fixes the JSON contract below
  exactly, and `core` tests only against synthetic fixtures. `panel` waits for both, so
  the UI never lands before the field exists on bob-cli master.

## Verified against the code (bob-cli `1fdef9b1`, bob-mac-capture `18f8b442`)

These claims were confirmed:

- `HomeResolver::resolve_note` (`src/native/pomodoro_homes/resolve.rs`) walks
  frontmatter `parent` links. It keeps `residence_chain` (vault paths, nearest first,
  starting with the note itself), caches per path, guards cycles, and stops at
  `MAX_PROJECT_DEPTH`.
- `ref_library/today.rs` already builds a
  `HomeResolver::new(DiskHomeSource::new(bob_dir))`.
- `build_index` (`src/native/ref_library/mod.rs`) already runs post-passes
  (`lineage::apply_families`, `blocked_by::apply_blocked_by`). The new pass is the same
  shape.
- `-P` is an ASCII case-insensitive comparison against the row's frontmatter parent
  (`list.rs`).
- In bob-mac-capture:
  - `RefItem.make` drops rows without a safe `source_pdf`.
  - `RefsRanker.listing` applies `items.filter { scope.contains($0.kind) }` first.
  - `RefsTabsRanker.listing` keeps collision and unmatched tabs only under
    `scope == .all`.
  - `RefsKeyRouter` maps `KeyCode.p` only for Control.
  - `RefsReparentCard` is pure picker state in RefsCore.
  - `refs-rank` already has `--scope`.
- A live `bob ref list -R all -A -f json` run shows 908 PDF-backed rows under 32
  distinct parents, none of them path-form.

The code differs from the report in four places. The plan follows the code:

- `NoteFacts` (`src/native/pomodoro_homes/facts.rs`) carries kind, parent, and root, but
  no project status. `closed` therefore needs its own memoized status read, using
  `ProjectStatus::parse(frontmatter status).is_terminal()`. That is the predicate
  `capture-targets` and `parent_notes` already use.
- `RefsKeyRouter.swift` and `RefsPanelModel.swift` live in
  `Sources/BobMacCapture/Refs/`, the app target that `just portable-check` cannot
  type-check. RefsCore is portable. This is why the Mac work splits into `core` and
  `panel`.
- The `RefTaskView` doc comment in `row.rs` says `task` is "serialized right after
  `parent`". Inserting `parent_chain` means updating that comment.
- `bare_parent_name` keeps a path-link head (`bob.md`), and the Mac's `parentRoute` only
  strips brackets. The chain's normalized routes cover such rows (P3).

## Contract: `parent_chain` (shared by every phase)

`parent_chain` goes on every `bob ref list` / `find` / `show` row, directly after
`parent`. It is always present.

```jsonc
"parent": "sase_blog",
"parent_chain": [
  { "route": "sase_blog", "kind": "project", "closed": false },
  { "route": "sase",      "kind": "project", "closed": false },
  { "route": "dev",       "kind": "area",    "closed": false }
]
```

- **`route`** is the note's vault-relative path without `.md`. Every live home sits at
  the vault root, so in practice it is the stem.
- **`kind`** is `"project"` or `"area"`. No other notes are emitted.
- **`closed`** is `true` only for a project whose frontmatter `status` is terminal (done
  or canceled). It is always `false` for areas.
- **Start of the walk:** the ref note's frontmatter `parent`, the same value
  `build_index` already reads. It is resolved relative to the ref note with the
  resolver's link resolution, so path links and canonical link resolution behave as they
  do in every other HomeResolver walk.
- **Walk:** take the parent note's `residence_chain` and keep the area and project notes
  in order, nearest first. The parent itself is included when it is a home. Notes of
  type `ref`, notebooks, records, and `root.md` are walked through but never emitted.
  For example, a `sase_ref` row reports `[sase, dev]`.
- **`[]`** when the parent is missing, ambiguous, or unresolvable, or when the walk
  reaches no home. The `obsidian_ref → zorg_ref → ref` rows are the live example.

## Phase `chain`: bob-cli (size small)

The worker runs in the bob-cli repo. Before editing help or docs, read
`sase/memory/cli_rules.md` and `sase/memory/docs.md` (with `/sase_memory_read`).

1. **Row field.** Add `parent_chain: Vec<ParentChainEntry>` to `RefRow`, directly after
   `parent`. `ParentChainEntry` has `route`, `kind`, and `closed`, serializes in that
   order, and `kind` uses lowercase names. Update the `RefTaskView` doc comment. Give
   every other `RefRow { .. }` literal (tests, `highlights_ref`) an empty chain.
2. **Pass.** Add `apply_parent_chain(bob_dir, &mut rows)`, using one
   `HomeResolver<DiskHomeSource>` per call:
   - Resolve each row's parent target.
   - Memoize per resolved parent path (the resolver already caches walks per path).
   - Filter `residence_chain` by `resolver.facts(path).kind`.
   - Memoize the terminal-status read per project path.
   - Never re-read the ref note itself, because `build_index` already parsed it.
3. **Placement.** Call the pass in `build_index` beside `apply_blocked_by` only if the
   bench shows noise-level cost. Otherwise call it only on the list / find / show paths.
   Confirm that `show`, which is large and may build its own row, carries the field.
4. **Bench.** Time `bob ref list -R all -A -f json` on the live vault (read-only) before
   and after. The baseline is about 0.8 s. Record both numbers in the phase bead notes
   or the commit body.
5. **Tests** (`src/native/ref_library/tests.rs` or a sibling module), on a synthetic
   vault:
   - Sub-project depth gives `[sase_blog, sase, dev]`.
   - A `root: true` mid-chain project is still emitted and does not stop the walk.
   - A `type: ref` intermediate gives `sase_ref` → `[sase, dev]`.
   - A parent that reaches no home gives `[]`.
   - Missing and ambiguous parents give `[]`.
   - An inbox area is emitted as an area.
   - A closed project has `closed: true`.
   - A book project is emitted normally; omitting it is the Mac's job.
   - A ref whose reading task is archived under `done/` gets its chain from frontmatter,
     not from `task.path`.
   - A path-link parent `[[bob.md|bob]]` gives route `bob`.
   - A parent cycle terminates.
   - The JSON field sits right after `parent`, and `-P` results are unchanged.
6. **Docs.** In `docs/ref.md` "JSON envelope", describe `parent_chain` in the row field
   list and add it to the "additive under `schema_version` 1" sentence. In the
   `bob ref list` section, add one line saying that `-P` stays direct-parent and that
   `parent_chain` carries ancestry. Run `just docs-check`.
7. **Ship.** Commit as `feat(ref): …` with no `!`. It rides the next daily release on
   its own.

## Phase `core`: bob-mac-capture RefsCore (size medium)

Open `bob-mac-capture` with `/sase_repo` and read its `AGENTS.md` first. All work in
this phase is in `Sources/RefsCore`, `Sources/refs-rank`, and `Tests/RefsCoreTests`.
App-target call sites must stay source-compatible, so new parameters get defaults.

1. **Decoding.** Add `RefParentChainEntry`, which is public, `Codable`, `Equatable`, and
   `Sendable`, with `route`, `kind` (a tolerant string), and `closed`.
   - `RefRecord.parentChain` is decoded with `decodeIfPresent`. The custom `encode(to:)`
     writes it back (omitted when nil), so `refs-snapshot.json` round-trips.
   - `RefItem.parentChain` is set in `RefItem.make`, with an init default of `nil`.
     `nil` means an older bob; `[]` means the ref has no home.
2. **Filter.** New `RefsScopeFilter.swift`:
   - `RefsScopeFilter` is `.all` or `.route(String)`.
   - `admits(_ item:)` applies the A1 predicate through one shared ASCII
     case-insensitive route-key helper.

   > [!decision] membership = direct `admits` checks only `parentRoute` equality. The
   > chain still decodes and still feeds badges, crumbs, and `closed`.

3. **Ranker seam.**
   - `RefsRanker.listing` gains `scopeFilter: RefsScopeFilter = .all`, applied in the
     same `filter` as the kind scope. That puts it before counts, browse sections,
     search, and Newest grouping, never as a post-filter. `totalCount` and `openCount`
     reflect the filter, and ranking scores do not change.
   - `RefsTabsRanker.listing` gets the same parameter under the existing non-All rule.
     Under a filter, only tabs uniquely matched to an admitted ref appear, and collision
     and unmatched tabs appear only under `.all`. Matching runs against the full library
     before filtering.
4. **Picker state.** New `RefsScopeFilterPicker.swift`: pure state modeled on
   `RefsReparentCard`, with no write or dry-run machinery.
   - **Inputs:** the full items, the current kind scope, the active filter, and an
     optional enrichment map keyed by route (title, kind badge, aliases). The panel
     feeds the map from the capture-targets cache. Enrichment never adds rows.
   - **Rows:** "All", plus one row per distinct route key drawn from the chain entries
     and from parentRoutes (P3 dedupe).
     - Rows are counted over items admitted by the kind scope only, ignoring the query
       and the active filter.
     - Each row carries a total count and an open count (reading, next, ready).
     - Kind and `closed` come from the chain. A route that never appears in a chain is
       "collection/other".
     - The crumb is the chain suffix after that route, taken from the first item in id
       order.
     - Book projects are omitted: a route that equals any item's `book.project` minus
       `.md`, compared case-insensitively.
   - **Order:** "All" first; then projects, open before closed; then areas; then
     collection/other. Within a group, sort by open count descending, then total
     descending, then route ascending.

   > [!decision] picker_domain = homes The collection/other group is dropped.

   > [!decision] picker_domain = projects Only project rows remain.

   > [!decision] closed_projects = no Rows whose chain marks them closed are omitted.

   > [!decision] membership = direct Rows come from parentRoutes only. Each row's kind
   > and `closed` come from that row's first chain entry when it names the same note.
   - **Query:** case-insensitive match on route, title, and aliases. Snake_case segments
     count as word starts, so `blog` finds `sase_blog`. "All" stays pinned and visible.
   - **Selection:** selection is held by route key. Ctrl-N/P and ↑/↓ wrap.
     - With an empty query, "All" is selected.
     - With a non-empty query, the best real match is selected.
   - **Commit** returns one of:
     - `.clear` when the query is empty and a filter is active.
     - `.close` when the query is empty and no filter is active, or the selected route
       is already active.
     - `.apply(route)` for any other real row.
     - `.none` when the query matches zero real rows.
   - **Snapshot:** rows and counts are frozen when the picker opens. A
     `revalidate(route, items)` function reports whether the route is present or has
     vanished.

5. **refs-rank.** Add `--project ROUTE`, applying the same filter, for tuning parity
   with `--scope`. Update its usage text.
6. **Tests** (RefsCoreTests; synthetic fixtures only):
   - **Decoding:** a nil versus an empty chain, round-trip, and an unknown kind decoding
     tolerantly.
   - **Identity and predicate:** `sase`, `sase_ref`, and `sase_blog` stay distinct.
     `SASE` matches `sase`. A `sase_ref` row with chain `[sase, dev]` is admitted by
     `sase`. An `obsidian_ref` row with `[]` is admitted only by `obsidian_ref`.
   - **Listings:** filter × kind × query × Newest, with consistent counts.
   - **Tabs:** the collision and unmatched rules, and filtering never turning a
     collision into a unique match.
   - **Picker:** every A4 outcome, zero-match Return, group order, book omission, `.md`
     dedupe, the closed flag, counts that ignore the query and active filter, and
     revalidation of a vanished route.
7. **Process.**
   - Run `just portable-check`, on athena if `swift` is missing.
   - Do a best-effort scratch typecheck on the Mac, because app call sites compile
     against the changed RefsCore.
   - Run `Scripts/macos-ci-check` before landing.
   - After every push, watch the exact-SHA macOS run to green with `/sase_monitor`.

## Phase `panel`: bob-mac-capture app target (size medium)

Open `bob-mac-capture` with `/sase_repo` and follow its `AGENTS.md`. The app-target
files are under `Sources/BobMacCapture/Refs/`, and the tests are in
`Tests/BobMacCaptureTests`.

1. **Router** (`RefsKeyRouter.swift`). ⌘P triggers the new show-scope-filter action when
   `flags.subtracting(.capsLock) == .command` and no marked text is present. Ctrl-P
   keeps `.move(.previous)`. There is no global or Highlights-takeover chord.
2. **Card** (new `RefsScopeFilterCardView.swift`, reusing the chrome of
   `RefsChangeParentCardView`):
   - It contains a filter field and the rows. Each row shows the route or title, a kind
     badge, a crumb, and its counts. Closed rows are dimmed with a "closed" caption.
   - The title is "Filter by project or area".

     > [!decision] picker_domain = projects The title is "Filter by project".

   - **Keys:**
     - Typing filters, Ctrl-N/P and ↑/↓ move, and Return commits through the core state.
     - Esc and Ctrl-[ cancel one layer.
     - `q` cancels through Esc's dispatch, except inside the filter text field.
     - Tab never falls through to the panel's "open PDF".
     - A repeated ⌘P behaves like the existing cards' own shortcut and never stacks a
       second card.
     - Opening the card while another card is open follows the existing replace rules.
   - **Commit and cancel:**
     - On commit, revalidate the route against the latest snapshot. If it has vanished,
       keep the card open with a brief note.
     - Cancel changes nothing.

3. **Model** (`RefsPanelModel.swift`):
   - **State and ranking:** `scopeFilter` is threaded into both listings.
     `RefsRememberedView` gains the filter, so it survives hide/show and Ctrl-Tab. It
     resets on the existing fresh-default paths and on qualifying new-arrival resets,
     and temporary Highlights-key sessions restore it.
   - **Keys:** Backspace on an empty query peels Tabs/Newest first, then the scope
     token, then kind. Ctrl-C resets the filter.
   - **Selection:** a change re-ranks. The selected ref stays selected if it is still
     admitted; otherwise the first row is selected.
4. **Surfaces:**
   - The search-bar token (`RefsSearchBar.swift`) shows the bare route and a ✕. It sits
     after Tabs/Newest, beside the kind capsule.
   - The ⌘K menu (`RefsActionsMenu.swift`) gets "Filter by Project or Area…".
   - The widest footer variant (`RefsFooter.swift`) gets a "⌘P Scope" hint.
   - The empty state reads "No references in `sase` — ⌘P or ⌫ clears".
   - VoiceOver announces "Filtered to sase, 259 references" and "Scope filter cleared".
5. **Refresh correctness.** These are acceptance criteria, not polish:
   - Library publication reconciles eligibility and keeps row order where possible.
   - A selected row that a background refresh makes ineligible clears the actionable
     selection. `openSelected` checks current eligibility as well as identity, so Return
     never opens whichever row inherited the old index.
   - Arrivals are admitted and announced only when they pass the filter.
   - The open picker counts as user interaction for the untouched-show arrival reset,
     and it joins the existing "card open" guards.
   - When Change Parent moves the selected ref out of scope, the scope stays and the
     panel explains why. The filter is never auto-cleared.
   - A scope that has lost its last ref keeps its token and shows zero results with the
     clear hint.
   - A failed refresh keeps the last good snapshot and its scope.
6. **Older bob.** If no snapshot item carries `parentChain`, ⌘P shows the one-line
   banner "Scope filter needs a newer bob" instead of the picker.
7. **Docs** (this repo's `docs/`, not bob-cli's mirrored copies):
   - In `docs/refs.md`, update "The panel" key table, "Data", "Updates", and "Tabs".
   - In `docs/keyboard.md`, add ⌘P.
   - Run `just docs-check`.
8. **Tests:**
   - `RefsKeyRouterTests`: ⌘P maps to the new action, Ctrl-P is unchanged, Caps Lock is
     ignored, and IME composition passes through.
   - `RefsPanelModelTests`:
     - Backspace peel order, Ctrl-C reset, and the remembered view.
     - Highlights-key session restore and the arrival reset.
     - A refresh while the card is open.
     - The `openSelected` eligibility guard.
     - Change Parent moving the selected ref out of scope.
     - The older-bob banner.
   - A design fixture for the token and the card, alongside `RefsPanelDesignTests` and
     `RefsCopyCardDesignTests`.
9. **Process:**
   - Run `just portable-check`.
   - Do the scratch Mac compile (`bundle.sh` plus `just typecheck-tests`) on a copy,
     never Bryan's checkout. If the Mac is offline, the final report must say the macOS
     targets are unverified.
   - Run `Scripts/macos-ci-check` before landing, and watch the exact-SHA macOS run to
     green with `/sase_monitor` after every push.
   - Never close the phase while its macOS build is unverified.

## Memory decisions

> [!decision] memory_scope_decision_record After `panel` lands, add a decisions-web
> record through `/sase_memory_write`: "Reference scope membership is bob's parent walk
> (`parent_chain`), hybrid with the direct parent". It cites this plan, the research
> label, and the landed commits.

> [!decision] memory_scope_decision_record = no The `panel` worker records a
> `PROPOSED FOLLOW-UP:` note on its phase bead instead.

> [!decision] memory_ref_panel_glossary After `panel` lands, update the
> `glossary:ref-panel` strand to name ⌘P and the scope token, through
> `/sase_memory_write`.

> [!decision] memory_ref_panel_glossary = no The `panel` worker records a
> `PROPOSED FOLLOW-UP:` note on its phase bead instead. Nothing in the strand becomes
> false.

## Follow-ups (outside this epic)

- When the panel is unfiltered, preselect the selected ref's parent in the picker.
- An inspector parent chip as a mouse twin of the same filter.
- An `@route` search-field alias for the same filter state.
- MRU ordering in the picker.
- `bob ref list --under NOTE`, only if a real CLI workflow asks for subtree listing.
