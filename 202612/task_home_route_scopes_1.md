---
tier: epic
title: Task-home route scopes (@4 leaf projects, @5 root notes, @6 projects, @7 areas)
goal: "With capture.route_scopes mapping 4 leaf, 5 root, 6 project, and 7 area, typing
  @4 through @7 in a capture route slot opens a route menu narrowed to that set of task
  homes. Each menu has a header that says what the filter means, and each row shows
  where the work will go (breadcrumb, summary, role). A provably unique query expands at
  once, and fast typing can never mint a misspelled note. Roles agree with Stats and
  keep-moving by construction. The glossary gains one meaning of Root Note, and capture
  type filter becomes an alias of Route Scope. Unconfigured vaults behave exactly as
  before, and an unresolved scope never writes.

  "
model: "@xlarge"
phases:
  - id: home-scopes
    title: Four task-home scope kinds, role classifier, and home row detail in bob
    depends_on: []
    size: medium
    model: "@xlarge"
    description:
      "home-scopes: bob-cli leaf/root/project/area RouteScopeKind arms and loader slugs,
      a snapshot-backed HomeResolver role classifier proved at parity with keep-moving
      and Stats, the four scoped domains including inbox areas, header
      description/broader/legend fields, breadcrumb/summary/role row detail, cross-epic
      dependency edges and coordination notes on bob-cli-we, docs, and bench."
  - id: home-expand
    title: Continuation-less overtype and home-scope auto-apply proofs
    depends_on:
      - home-scopes
    size: small
    model: "@xlarge"
    description:
      "home-expand: after bob-cli-we.4 lands, widen auto-apply overtype to every
      continuation-less scoped row (segment matches included, per segment_overtype),
      exclude digit-led accelerators, prove full-domain uniqueness for the four home
      kinds with the worked queries, and write the gated superseding decision record."
  - id: root-glossary
    title: Root Note and Route Scope glossary consolidation plus root-note docs sweep
    depends_on:
      - home-scopes
    size: small
    model: "@xlarge"
    description:
      "root-glossary: after bob-cli-we.4's Route Scope strand lands, add the Root Note
      strand, widen Route Scope to seven kinds with the capture type filter alias,
      consolidate Root Card, Root Parent, Leaf Project, Top-Level Project, Event Task,
      and Task Split, and retire the other root-note senses in docs and user-visible
      strings."
  - id: mac-home-rows
    title: Mac presents task-home scoped menus with crumbs, summaries, and hints
    depends_on:
      - home-expand
    size: medium
    model: "@xlarge"
    description:
      "mac-home-rows: after bob-cli-we.5 and we.6 land, bob-mac-capture decodes the new
      kinds and header fields additively, renders breadcrumb, summary, and role badge in
      place of the filename line, shows empty states with broader-digit hints and the
      legend, verifies absorption on segment overtype, and passes exact-SHA macOS CI."
  - id: home-config
    title: Probe every host and enable @4 through @7 in Bryan's bob config
    depends_on:
      - mac-home-rows
    size: small
    model: "@xlarge"
    description:
      "home-config: after bob-cli-we.7 lands, probe each host's resolved bob for the
      four kinds, then add 4 leaf, 5 root, 6 project, 7 area to the chezmoi
      capture.route_scopes block, deploy, and smoke @7c plus a refused @4sa test on
      every host."
decisions:
  segment_overtype:
    ask:
      Should every continuation-less scoped row also absorb leftover stem letters after
      a segment match?
    default: true
    why:
      Without it, fast-typed @4monitor silently files into a brand-new
      sase_monitoritor.md
    answer: true
  home_row_detail:
    ask:
      Should scoped home rows show a parent breadcrumb, summary, and role badge instead
      of the filename?
    default: true
    why:
      33 of 38 leaves start with sase_; bare stems in a filename column are an
      unreadable wall
    answer: true
  filter_term_headline:
    ask: Which name should head the one glossary strand for digit filters?
    choices:
      route_scope:
        Route Scope heads it, matching config, JSON, and error names; alias capture type
        filter
      capture_type_filter:
        Capture Type Filter heads it; route scope becomes an alias; wire names unchanged
    default: route_scope
    why: Every config key, JSON span, and error code already says route_scope
    answer: route_scope
  memory_glossary:
    ask:
      Add the Root Note strand, widen Route Scope with its aliases, and consolidate the
      root-related strands?
    memory:
      - glossary
      - glossary:root-card
      - glossary:root-parent
      - glossary:leaf-project
      - glossary:top-level-project
      - glossary:event-task
      - glossary:task-split
    default: true
    requested:
      As a part of this change we should add excellent new glossary terms for "capture
      type filter" and "root note" (I think we have another glossary term that mentions
      roots; make sure that one is updated / consolidated with this new one if
      necessary).
    answer: true
  memory_home_scope_decision:
    ask:
      Write a task-home route-scope decision record that supersedes we.4's route-scope
      record in part?
    memory:
      - decisions
    default: false
    answer: true
proposed_by: bbugyi200.apollo.research.8w.plan
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-10 09:09:03
status: wip
---

- **PROMPT:**
  [prompts/202612/task_home_route_scopes_1.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/task_home_route_scopes_1.md)

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                                                | Why                                                                                                                                  |
| ------------ | ----------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| derives-from | research:202612/task_home_route_scopes/task_home_route_scopes__final.md | The lead research report's BUILD verdict, rulings D1-D8, exact semantics, design, and phasing are this plan's baseline requirements. |

<!-- sase:links:end -->

# Plan: Task-home route scopes (`@4`–`@7`)

This epic implements Bryan's vault task `bob.md#^leaf-root-area-prj-nums` ("Add support
for `.4` and `.5` for leaf/root notes!", with child "Use `.6` and `.7` for project/area
notes!"). It follows the lead research report
`research:202612/task_home_route_scopes/task_home_route_scopes__final.md`, whose verdict
was **BUILD**. Its recommended solution and the requirement adjustments it called out
are the baseline here. They are not reopened. Where the code differs from the report,
this plan follows the code; see
[Code differs from the report](#code-differs-from-the-report).

## Context

`bob-cli-we` shipped config-gated digit route scopes for albums, notebooks, and prose.
It provides the `route_scope` parse span, the `route_scope_unresolved` zero-write
refusal, and rule-B scoped menus. Its auto-apply, Mac, and config phases are still in
flight. Task homes are the most frequent `@` destination, and the least served: today
`@s` substring-matches 58 of 109 mixed routes. This epic adds four more kinds to the
same overlay, with no new sigil, no grammar bump, and no second completion system:

| Digit | Config slug | Header label  | Domain (eligible capture destinations)                                            | Live rows |
| ----- | ----------- | ------------- | --------------------------------------------------------------------------------- | --------: |
| `4`   | `leaf`      | Leaf projects | Project notes whose canonical root `R(n)` is another note                         |        38 |
| `5`   | `root`      | Root notes    | Area notes at any depth (inboxes included), plus project notes with `R(n)` = self |        25 |
| `6`   | `project`   | Projects      | Every eligible project note                                                       |        45 |
| `7`   | `area`      | Areas         | Every eligible area note, inboxes included                                        |        18 |

The teaching mnemonic, used in docs and the config comment: **4|5 split task homes by
role; 6|7 split them by type.** Invariants on a valid graph: `@4 ⊆ @6`, `@7 ⊆ @5`,
`@4 ∩ @5 = ∅`, `@5 = @7 ∪ (@6 ∖ @4)`. Every open task home appears in exactly two menus,
one by role and one by type. `@6` means _all_ eligible projects, never "@6 minus @4".

Governing decisions. Read each with `sase memory read decisions:<keyword>` before you
start a phase:

- `decisions:mac-capture-is-a-thin-client`: bob owns kinds, labels, domains, uniqueness,
  and replacements. The Mac decodes additively and renders bob's fields. It never
  carries a Swift table of kinds or labels.
- `decisions:capture-sigils-say-where-what-how`: `@` still says where. The digit only
  narrows which "where" the menu offers.
- `decisions:capture-keystrokes-have-latency-budgets`: name the lane, bench before and
  after, and never scale per keystroke with the vault. A >20% regression blocks.
- `decisions:capture-expands-unique-type-prefixes` and
  `decisions:capture-type-expansion-types-the-lead`: route scopes have no lead, and the
  type rule stays untouched. Also read the route-scope record `bob-cli-we.4` writes
  (roughly "Route Scopes Expand Unique Word-Boundary Matches"; find it in
  `sase memory read roster:decisions`) once it exists.
- `decisions:vault-root-is-path-canonical` and
  `decisions:areas-hang-from-the-vault-root`: exact `root.md` is the vault root. It is
  never a root note, area, or scoped row, even with stray frontmatter.
- `decisions:notebook-routes-write-notes`: notebook rows keep their existing behavior.
- `decisions:bob-cli-releases-ride-a-daily-train`: never edit the `Cargo.toml` version
  or `CHANGELOG.md`. Everything here is additive (`feat(capture):`, no `!`).

## Adjustments to the request (from the report, adopted)

1. **`bob-cli-uj` → `bob-cli-we`.** `bob-cli-uj` closed on 2026-12-05. "Parallel, but
   not more so" is honored against `bob-cli-we`'s open phases through the
   [cross-epic gates](#cross-epic-gates). `uj`'s landed record-choice breadcrumbs only
   need regression coverage.
2. **"Capture type filter" is an alias, not a second strand.** One Route Scope strand
   gets the aliases _capture type filter_ and _digit scope_. The headline is the
   `filter_term_headline` decision.
3. **"Root note" keeps its name and takes exactly one meaning**: an area note at any
   depth, or a project note that is its own root parent. The other two current senses
   (`root.md`, and a file in the vault-root directory) are retired from user-facing text
   in the same epic. Root Parent stays a distinct strand: a note's role and a task's
   attribution result are different concepts.
4. **No duration language.** The request's "likely short-term / long-term" is workflow
   intuition, not a definition. A leaf can live for years. Glossary and UI say _role_.
   The config comment may hint at the intuition.
5. **Overtype widens beyond `we.4`'s notebook-only rule** (`segment_overtype`). Reason:
   the verified hazard where `@4monitor` typed fast becomes `@sase_monitoritor` and
   silently files into a new note.
6. **Inboxes belong to `@5` and `@7`**, classified by the note's own metadata.
   `mac_inbox.md` is `type: "[[area]]"`, and `glossary:area-note` names the inboxes as
   area notes.
7. **Enablement is gated on per-host probes.** An older bob warn-and-skips `4: leaf`,
   which leaves digit 4 unreserved, so `@4foo` would mint `4foo.md`.
8. **`@xlarge` on every phase and the land agent; sizes stay honest** (D8).

## Code differs from the report

Verified on 2026-12-10 against bob-cli `master` `9014326a`:

1. **`bob-cli-we.4` has not landed.** `src/native/capture_complete/auto_apply.rs` has no
   route-scope branch yet: `overtype` is still computed only for
   `CompletionContext::TaskType`. The decisions roster has no route-scope record, and
   the glossary has no Route Scope strand. `we.1`–`we.3` are closed. `we.3` landed as
   `983b5134`, the scoped album, notebook, and prose menus in
   `capture_complete/candidates.rs`. `home-expand` and `root-glossary` must build on
   whatever `we.4` actually ships, so they are gated on it.
2. **Lexing is already kind-agnostic.** `route_scope_tokens_for_item`
   (`capture_language/draft.rs`) claims any configured digit and looks up its kind in
   the map. `GRAMMAR_REVISION` is 48. **No grammar bump.**
3. **Exhaustive matches to extend.** `RouteScopeKind` (`capture_language/model.rs`) has
   `as_str`, `menu_label`, and the loader's slug match (`config/capture.rs`, warning
   copy "must be album, notebook, or prose; skipping"). `route_scope_refusal`
   (`capture_language/draft.rs`) has a per-kind `(article, kind, target)` table, and
   `scoped_route_candidates` (`capture_complete/candidates.rs`) has the per-kind domain
   switch.
4. **Row fields already exist but are only filled for some kinds.** `CaptureTarget`
   carries `status` and the lowercased frontmatter `parent` route on area and project
   rows. `summary` and `breadcrumb` are filled only on notebook rows. The snapshot's
   `NoteFactsLite` already holds `summary_raw` and `parent_raw`, so row detail needs no
   body reads.
5. **The classifier pattern already exists.** `notebooks/scan.rs::analyze` builds
   `IndexedHomeSource::from_buffers(&snapshot.index(), &header_buffers)` and calls
   `HomeResolver::resolve_note` for hosts. `keep_moving::is_leaf_project` defines a leaf
   as `home.kind == Project && home.key == path && home.root_parent != home.key`, behind
   archive, inbox, and open-project guards.
6. **"Root note" is used more widely than the report lists.** Beyond `docs/capture.md`,
   `docs/ref.md`, `docs/records.md`, `docs/highlights-ref-sync.md`, the
   `capture-task-id --route` help, the `ref_residence` warning, and the `areas` graph
   error (`areas/graph.rs`: "parent does not resolve to the root note or an area note"),
   it also appears in `docs/plan.md`, `docs/pomodoro-homes.md`,
   `docs/task-dependencies.md`, and `docs/develop/plugins/ref-reparent.md`. Some of
   those uses already mean a reporting root, which is the new sense. Two tests assert
   "not a root note" (`task_move/tests.rs`, `ref_residence.rs`).
   `docs/reference/glossary.md` is **generated** from the glossary web
   (`just docs-gen`).

## Fixed choices (the report's other open questions)

- **Four digits, not two** (D1). The four-way split is Bryan's stated intent, and the
  worked queries below show each digit changing an outcome.
- **Config slugs `leaf`, `root`, `project`, `area`** (D2). A config value never meets
  route grammar, `@root` the route still refuses, and `root-glossary` removes the
  overloaded word at its source.
- **`mac_inbox` and the other inbox areas are in `@5` and `@7`** (D7).
- **No grammar bump** (item 2 above).
- **One phase for all four kinds.** They share one enum, loader, candidate builder, and
  test files. Splitting per digit would be artificial parallelism.
- **Header copy comes from bob.** `route_scope` gains an additive `description` for
  every kind (including `@1`–`@3`) and an optional `broader`. Scoped responses carry a
  `legend` of configured scopes. All three come from loaded config, never from Swift.

## Shared contract

**Config** (the chezmoi default is set only in `home-config`; bob hardwires nothing):

```yaml
capture:
  route_scopes:
    1: album
    2: notebook
    3: prose
    4: leaf # projects that report under another project
    5: root # areas and root projects: the homes Bob reports by
    6: project # every open project note
    7: area # every area note, inboxes included
  route_scope_expand: unique
```

Integer and string keys are equivalent, remapping is allowed, and two digits may map to
one kind. When nothing is configured, every surface stays byte-identical.

**Kinds and copy** (`RouteScopeKind` arms, exact strings for the four new kinds):

| Kind      | `as_str`  | `menu_label`    | `description`                                       | Refusal (`route_scope_unresolved`)                                           |
| --------- | --------- | --------------- | --------------------------------------------------- | ---------------------------------------------------------------------------- |
| `Leaf`    | `leaf`    | `Leaf projects` | `Projects that report under another project`        | `` `@4sa` is a leaf-project scope: pick a leaf project from the `@4` menu `` |
| `Root`    | `root`    | `Root notes`    | `Areas and root projects: the homes Bob reports by` | `` `@5x` is a root-note scope: pick a root note from the `@5` menu ``        |
| `Project` | `project` | `Projects`      | `Every open project note`                           | `` `@6x` is a project scope: pick a project from the `@6` menu ``            |
| `Area`    | `area`    | `Areas`         | `Every area note, inboxes included`                 | `` `@7x` is an area scope: pick an area from the `@7` menu ``                |

`@1`–`@3` get matching one-line descriptions in the same voice, for example
`Albums: accepting opens the record menu`, `Notebooks that hold note bullets`, and
`Prose notes: accepting opens the section menu`. Loader warning copy becomes "must be
album, notebook, prose, leaf, root, project, or area; skipping".

**`route_scope` response object** (additive on scoped `capture-complete` responses):

```json
"route_scope": {
  "key": "4", "kind": "leaf", "label": "Leaf projects",
  "description": "Projects that report under another project",
  "broader": {"key": "6", "label": "Projects"},
  "legend": [{"key": "1", "label": "Albums"}, {"key": "2", "label": "Notebooks"},
             {"key": "3", "label": "Prose notes"}, {"key": "4", "label": "Leaf projects"},
             {"key": "5", "label": "Root notes"}, {"key": "6", "label": "Projects"},
             {"key": "7", "label": "Areas"}]
}
```

- `broader` names the configured digit of the strict superset domain: leaf → project and
  area → root. It is omitted when that kind is unconfigured, and omitted for root,
  project, album, notebook, and prose.
- `legend` lists every configured scope in key order. When two digits map to one kind,
  the legend keeps both.
- Never renumber or rename `key`/`kind`/`label`. Never fork a second filter protocol.

**Domains.** All four filter the same warm `scan_completion_route_inventory` rows.
Terminal projects stay excluded and `with_prose` stays off. Membership classifies the
row's **note**, not its presentation kind. A kind-`inbox` row is in `@5`/`@7` because
its note is an area. If the synthetic default inbox row has no backing area note, it is
in neither. Exact `root.md` is never in any domain, even with stray `type:`/`parent:`
frontmatter. Blocked or paused projects follow the existing inventory policy, because a
valid filing destination is not the same as having Ready work.

**Role classifier** (D6). Run `HomeResolver::resolve_note` over an `IndexedHomeSource`
built **once per request** from the snapshot the inventory scan already loaded: header
buffers plus `snapshot.index()`, exactly as `notebooks/scan.rs::analyze` does. Never use
`DiskHomeSource` per row, never read note bodies, and never write a second root
algorithm. A note is a **root** when `home.key == path && home.root_parent == home.key`.
Areas at any depth always qualify, and so do `root: true` projects, top-level projects,
and orphans. An open project note that is not a root is a **leaf**. A task's `[root::]`
field never affects membership. Gate the pass behind a `with_roles` flag beside
`with_prose` (fold both into a small options struct if that reads better). `@`,
`@1`–`@3`, and `@7` never pay for it. `@4`, `@5`, and `@6` (for its badge, under
`home_row_detail`) do. Do **not** call `keep_moving::is_leaf_project`, because it
imports successor-offer policy. Do prove parity with it. Keep the resolver's existing
fallback and bounded-cycle behavior; graph repair is separate work.

**Ranking, uniqueness, and acceptance** stay `we`'s. Rule-B tiers are exact, stem
prefix, segment prefix, then display-only substring. Uniqueness counts the full
pre-truncation scoped domain. Ties keep scan order, and the inbox row is ranked like any
other row (never pinned). Accepting a home row inserts the ordinary bare route `stem`
with no continuation, so `:`, `^`, `#`, and `+` work after it unchanged. The filter is a
selection aid and is never stored. A bare digit opens the menu and never fires. Typed
`.4rel` rides the item-start dot alias; pasted, it stays literal. An unresolved scope
refuses before any write, in strict capture, dry-run, and mixed-item drafts alike.

**Row detail** (under `home_row_detail`; scoped home rows only, never `capture-targets`
JSON or the unscoped `@` menu):

- `breadcrumb`: ancestor stems from the top-level area down to the immediate parent,
  excluding the row itself and `root`. Walk the inventory rows' `parent` routes. The
  walk is bounded (depth 16), stops at a parent missing from the inventory after
  including that stem, and stops on a cycle. Omit it for top-level areas. Display-only.
- `summary`: the note's frontmatter `summary:` from the snapshot's `summary_raw`,
  trimmed to one line.
- `status`: the project status the row already carries.
- `role`: `"leaf"` or `"root"` on `@4`, `@5`, and `@6` rows, from the classifier.

> [!decision] home_row_detail = no Scoped home rows carry no `breadcrumb`, `summary`, or
> `role`, and `@6` skips the role pass. The Mac keeps today's row presentation (stem
> plus filename line) and still shows the header description, empty states, and legend.

**Worked queries** (live vault; each digit changes at least one outcome):

| Typed  | `@4` leaf                        | `@5` root                        | `@6` project                    | `@7` area        |
| ------ | -------------------------------- | -------------------------------- | ------------------------------- | ---------------- |
| `bob`  | menu (4 `bob_*` leaves)          | **fires `bob`**                  | menu (5)                        | empty            |
| `job`  | **fires `job_email_recruiters`** | menu `job`/`job_2026`            | menu (2)                        | **fires `job`**  |
| `dev`  | empty                            | menu `dev`/`dev_plex_hack_patch` | **fires `dev_plex_hack_patch`** | **fires `dev`**  |
| `blog` | menu (4 blog children)           | **fires `sase_blog`**            | menu (5)                        | empty            |
| `cash` | empty                            | **fires `cash`**                 | empty                           | **fires `cash`** |
| `git`  | **fires `bob_git`**              | empty                            | **fires `bob_git`**             | empty            |
| `sase` | menu (33)                        | menu `sase`/`sase_blog`          | menu (35)                       | empty            |

These are the report's simulation against today's stems. Tests use fixture vaults built
to reproduce each _shape_. The live table is re-measured with bob's own `accelerator`
output in `home-expand`.

## Cross-epic gates

The plan validator accepts dependencies only between this epic's own phases. The
`bob-cli-we` gates are added as bead edges instead:

| Phase           | Waits on (`bob-cli-we`) | Why                                                                               |
| --------------- | ----------------------- | --------------------------------------------------------------------------------- |
| `home-scopes`   | nothing                 | `we.2`/`we.3` landed. Touches `candidates.rs` beside `we.4`; rebase, don't wait   |
| `home-expand`   | `we.4`                  | Extends `we.4`'s auto-apply branch, overtype, and accelerators in `auto_apply.rs` |
| `root-glossary` | `we.4`                  | Widens the Route Scope strand `we.4` creates; must not pre-empt it                |
| `mac-home-rows` | `we.5`, `we.6`          | Builds on `we.5`'s scoped-menu presentation and `we.6`'s expansion and absorption |
| `home-config`   | `we.7`                  | Edits the same `capture.route_scopes` block `we.7` adds; serialize the edits      |

**Mechanics.**

- The `home-scopes` worker finds this epic's phase bead ids with
  `sase bead read <this epic> -r "<why>"`. For every gate still open, it adds the edge:
  `sase bead dep add <phase bead> bob-cli-we.N`. It skips edges whose gate is already
  closed.
- Every gated phase checks its gates first: `sase bead read bob-cli-we.N -r "<why>"`. If
  a gate is not closed, hand a polling wait to `/sase_monitor`. Poll
  `sase bead list -s all -n 0 -f json` and select the id; never call `bead read` in a
  loop. When the gate closes, pull, rebase, and continue. If a gate is canceled or its
  epic is abandoned, ask Bryan with `/sase_questions`.
- The `home-scopes` worker posts one `sase bead note` on each still-open gate:
  - **`we.4` and `we.6`:** "A sibling epic (`<this epic id>`) adds `leaf`, `root`,
    `project`, and `area` route-scope kinds whose rows, like notebook rows, have no
    continuation. Please express overtype eligibility as a 'row has no continuation'
    predicate rather than `kind == notebook` or an exhaustive kind switch. We will widen
    it in `home-expand`/`mac-home-rows`."
  - **`we.7`:** "A sibling epic adds keys `4`–`7` to the same `capture.route_scopes`
    block after you land. Please do not pre-add them."

## Phases

### home-scopes

bob-cli, `feat(capture):`, additive. Read `sase/memory/docs.md` with `/sase_memory_read`
before touching `docs/`.

- **Gates and notes first.** Do the [cross-epic gate mechanics](#cross-epic-gates):
  dependency edges and coordination notes.
- **Kinds.** Add `Leaf`, `Root`, `Project`, and `Area` to `RouteScopeKind` with the
  `as_str`, `menu_label`, and new `description` strings from the contract. Extend the
  loader's slug match and its warning copy, and add four refusal rows to
  `route_scope_refusal`. If `we.4` lands first with exhaustive matches on
  `RouteScopeKind`, add the arms when you rebase. Home rows are continuation-less, like
  notebooks.
- **Classifier.** Add a pure role module (for example `capture_targets/roles.rs` or
  beside the inventory scan) implementing the contract's classifier over the
  already-loaded snapshot. Reuse an index the scan already builds if one exists;
  otherwise build it once per request. Add `with_roles` to
  `scan_completion_route_inventory`.
- **Parity fixtures (D6).** Build one fixture vault and assert two agreements: the
  classifier matches `keep_moving::is_leaf_project` on every open project, and every
  root note it reports is the Stats `root_parent` of a task placed in that note. The
  fixture tree must cover:
  - area under area;
  - top-level project;
  - a `root: true` sub-project (the `sase_blog` shape);
  - a leaf under it;
  - a leaf with its own sub-projects (the `sase_art` shape);
  - an orphan project;
  - a broken parent link;
  - a cycle and the depth bound;
  - a terminal project (excluded);
  - an inbox-parented project (the `gkeep_gdocs_inbox_dump` shape: root, not leaf);
  - an inbox area;
  - exact `root.md` carrying stray `type: "[[area]]"` (excluded everywhere).

  The easiest wrong implementation, `kind == project && parent_is_project`, must fail
  this fixture.

- **Domains.** Extend `scoped_route_candidates` with the four domains from the contract.
  Classify inbox rows by their note. Prove the four set invariants on the fixture. An
  empty domain or match set returns the `route_scope` object with zero rows, never an
  error.
- **Header fields.** Add `description` to every `route_scope` object. Add `broader` and
  `legend`, computed from the loaded scope map. Thread the map to wherever
  `route_scope_at` builds `RouteScopeInfo`.
- **Row detail.** Implement `breadcrumb`, `summary`, `status`, and `role` per the
  contract (see the `home_row_detail = no` callout).
- **Regression.** With `capture.route_scopes` unset, `capture-parse`,
  `capture-complete`, and `capture` stay byte-identical. `@1`–`@3` responses are
  identical except for the additive `description` and `legend` keys.
  `bob capture-targets -f json` is byte-identical whether or not scopes are configured.
  `uj`'s record-choice breadcrumbs are unchanged.
- **Tests.**
  - Unit and CLI tests for each digit: the bare menu, the header fields, and the domain
    membership above.
  - Acceptance inserts the bare stem, and `:`/`^`/`#`/`+` still work after it.
  - The refusal copy for each kind, with zero writes, in strict, `--dry-run`, and a
    mixed-item batch where one unresolved item blocks every write.
  - `@40`, `@4` unconfigured, and the `.4rel` alias path.
- **Docs.** In the `docs/capture.md` "Route scopes" section, add the four kinds, the
  role/type mnemonic, the domain table, the header fields, the row detail, and the
  old-bob hazard (see `home-config`). `docs/reference/configuration.md` and
  `docs/reference/json-outputs.md` sit at the reference word cap. Add only the new slug
  list and the new keys, point to `docs/capture.md`, and trim elsewhere if needed.
  `just docs-check` must pass.
- **Bench.** Lanes: `capture-complete` route keystroke (≤50 ms Mac p95) and picker first
  open (≤100 ms). Run `scripts/dev/bench_capture` before and after for `@`, bare `@4`
  through `@7`, an ambiguous prefix (`@6sase`), and a unique one (`@7cash`). Also
  measure after a `parent:` or `root: true` edit, to show invalidation is correct and
  the warm path stays warm. Put p50/p95, payload size, and attributable reads in the
  commit body. `@` and `@1`–`@3` must not regress. A scoped response must not be slower
  than the unscoped `@` it filters by more than the role pass's measured cost.

### home-expand

bob-cli, `feat(capture):`, additive. **Gate:** `bob-cli-we.4` closed. Start by reading
what `we.4` shipped in `capture_complete/auto_apply.rs` and its decision record.

- **Home kinds in auto-apply.** Make sure `we.4`'s route-scope branch accepts the four
  new kinds. The destination proof (the reparse resolves to the selected route with no
  new diagnostic) must hold for bare-stem home rows.
- **Overtype.** Every scoped row without a continuation (notebook, leaf, root, project,
  area) reports `overtype` as the stem's characters after the matched query, for
  stem-prefix **and** segment matches alike. For example, `@4mon` on `sase_monitor`
  reports `itor`. Album and prose rows keep `null`. If `we.4` shipped a
  `kind == notebook` check or an exhaustive switch, replace it with a "row has no
  continuation" predicate.

  > [!decision] segment_overtype = no Keep `we.4`'s rule for notebooks unchanged, and
  > extend it only to the four home kinds on **stem-prefix** matches. Segment matches
  > report `null`. Add a test that documents the residual hazard (`@4monitor` typed fast
  > leaves `@sase_monitoritor`), and record a `PROPOSED FOLLOW-UP:` note on this phase's
  > bead.

- **Accelerators.** Never offer an accelerator that starts with a digit; `we`'s lexing
  can never fire one. For example, `job_2026` in `@5` reports `job_`, never `2`.
  Uniqueness is proved against the full domain, including rows hidden by truncation.
  Malformed inventory can never prove uniqueness.
- **Tests.**
  - Every cell of the worked-query table, built as fixture shapes. Include the exact
    stem that also prefixes another stem (`job`/`job_2026` in `@5`: no fire, exact row
    first).
  - A hidden competitor beyond the visible truncation blocks expansion.
  - `@4mon` reports overtype `itor` (under `segment_overtype`).
  - `#f` type expansion stays byte-identical.
  - `@1`–`@3` stay byte-identical except for the widened notebook overtype.
- **Live re-measure.** Run `bob capture-complete` against the live vault for bare `@4`
  through `@7` and record each digit's row count and per-row `accelerator` in the commit
  body, as the measured replacement for the report's simulation.
- **Docs.** Update the `docs/capture.md` "Route scopes" expansion text (overtype rule
  and digit-led accelerator exclusion).
- **Bench.** Same lanes and commands as `home-scopes`, before and after.
- **Memory.**

  > [!decision] memory_home_scope_decision Use `/sase_memory_write` to add one decision
  > strand in the `decisions` web (roughly "Route Scopes Cover Task Homes"). It states
  > where it applies; the claim (the four kinds and domains, inbox membership by note
  > metadata, HomeResolver-derived roles, the continuation-less overtype rule as
  > accepted, row detail, no grammar bump); why it beat the alternatives (rulings D1–D7
  > of the research report); the cost; what would reopen it (Stats changes what a root
  > parent is, or frecency ranking lands in scoped menus); and evidence (this plan, the
  > research label, the commits). Then mark `we.4`'s route-scope record
  > `metadata.status: superseded-in-part` with `superseded_by` and a `[[...]]` back-link
  > that names exactly the retired clause (its notebook-only, prefix-only overtype). Do
  > not reword its body. Run `sase memory init`.

  When this decision is off, write no decision strand. Record a `PROPOSED FOLLOW-UP:`
  note on this phase's bead describing the record and the supersession above.

### root-glossary

Memory plus bob-cli docs, `docs(glossary):` / `fix(docs):` as fits. **Gate:**
`bob-cli-we.4` closed, because its Route Scope strand must exist first. If `we.4` closed
without creating one, create the single canonical strand here; never create a second.
Read `sase/memory/docs.md` with `/sase_memory_read`. Use `/sase_memory_write` for every
memory edit.

> [!decision] memory_glossary Make the glossary edits below.

1. **Route Scope strand, widened.** Write the head and aliases per the decision below.
   The first line says what it is not: not a [[task-type]] lead (`#fix`), and not
   project creation. The body covers:
   - digits live only in config, from a closed seven-kind set;
   - the `route_scope` span and `needs: ["route"]`;
   - the zero-write `route_scope_unresolved` refusal;
   - rule-B matching with full-domain uniqueness, and opt-in unique expansion;
   - the Mac as a thin client;
   - `@1`–`@3` and `@4`–`@7` differ only in their domains, and 4|5 split by role while
     6|7 split by type.

   Keep exact overtype mechanics out; docs and the decision record own them.

   > [!decision] filter_term_headline = capture_type_filter Head the strand **Capture
   > Type Filter**, with aliases _route scope_ and _digit scope_. The first line adds
   > that config, JSON, and error names say `route_scope`. Retitle `we.4`'s strand in
   > place rather than adding a second strand. Keep its slug if renaming would break
   > existing `[[...]]` links.

   Under the default `route_scope`, the head stays **Route Scope** with aliases _capture
   type filter_ and _digit scope_.

2. **New Root Note strand.** Define it structurally, so that Root Parent's new rule
   sentence (item 3) is not circular: "An [[area-note]] at any depth (the inboxes
   included), or a [[project-note]] that reports for itself: one marked `root: true`, a
   [[top-level-project]], or an orphan project with nothing above it. These are the
   long-lived homes Bob reports by. Every root note is its own [[root-parent]]." It is
   derived and never stored; only `root: true` is authored. Area and project notes split
   exactly into root notes and [[leaf-project]]s, and `@5` lists them (link the Route
   Scope strand). Explicit "Not" list:
   - not `root.md` (see [[root-card]]);
   - not a file in the vault-root directory ("vault-root file");
   - not the task-level `[root::]` override;
   - not the ROOT pill alone.

   No duration language.

3. **Consolidation edits.**
   - Leaf Project opens "A project note that is not a [[root-note]]". It keeps the "may
     have sub-projects" warning and drops its duplicated `# Leaf Project` heading.
   - Root Parent's rule sentence becomes "the first root note on the walk, starting at
     the task's own note". Keep the `[root::]` override and fallbacks.
   - Top-Level Project adds "every top-level project is a root note".
   - Root Card: "the vault's one root note" becomes "the vault root, `root.md`". Its Not
     list gains "a [[root-note]]".
   - Event Task and Task Split link their existing root-note uses to [[root-note]].
4. **Docs sweep.** Classify each user-facing "root note":
   - **Vault-root-directory file** → "vault-root file". This covers `docs/capture.md`,
     `docs/ref.md` (`reading_task_unroutable`), `docs/records.md`,
     `docs/highlights-ref-sync.md`, `docs/task-dependencies.md`,
     `docs/develop/plugins/ref-reparent.md`, the `capture-task-id --route` help (its
     source string and the generated `docs/reference/cli/capture-task-id.md`), and the
     `ref_residence` warning ("is not a vault-root file").
   - **`root.md` itself** → "the vault root (`root.md`)". This includes the
     `areas/graph.rs` error.
   - **Reporting root** (`docs/pomodoro-homes.md`, `docs/plan.md`) already matches the
     new meaning. Keep the wording and link the glossary entry where the page links
     glossary terms.

   Leave code comments alone. Update the two tests that assert "not a root note". Run
   `just docs-gen` so `docs/reference/glossary.md` regenerates, then `sase memory init`
   and `just docs-check`.

> [!decision] memory_glossary = no Make no memory edits. Still do the docs sweep and the
> three user-visible string fixes in item 4. They retire wording, not memory. Do not
> regenerate the glossary page.

### mac-home-rows

bob-mac-capture. **Gates:** `bob-cli-we.5` and `bob-cli-we.6` closed. Open the repo with
`/sase_repo`, read its `AGENTS.md`, and read what `we.5`/`we.6` actually landed before
designing. Use a bob build that includes `home-expand` for fixtures.

- **Decode additively.** Decode `route_scope.description`, `broader`, `legend`, and row
  `role` with `decodeIfPresent`. Prove that the new `kind` values decode on the existing
  types, and that an older bob (no new fields) renders exactly as `we.5` does. Headers
  and labels come from bob's JSON; add no Swift kind table.
- **Header.** Show the `label` as the title and the `description` as a quiet subtitle.
  Add a compact one-line legend (`4 Leaf projects · 5 Root notes · …`) from `legend`,
  with the active digit emphasized. Reuse existing typography, selection, and palette.
  Add no new colors and no new card species.
- **Rows** (under `home_row_detail`):
  - the stem is the primary identity;
  - a quiet breadcrumb (`dev › sase › sase_memory`) replaces the filename line whenever
    `breadcrumb` is present;
  - `summary` appears as dimmed detail;
  - project `status` uses the existing treatment;
  - inside `@6`, root projects get a small `root` badge reusing the ROOT pill treatment,
    and leaves get none;
  - long names truncate gracefully.

  Under `home_row_detail = no`, rows keep today's presentation.

- **Empty state.** Show it in the same list frame: "No leaf projects match 'xyz'" (label
  lowercased). When `broader` is present, add a hint: "Try @6 for Projects".
- **Absorption.** Confirm that `we.6`'s overtype absorption is driven only by bob's
  `overtype`. It must compare characters case-insensitively, including `_`, `-`, and
  digits. It must work for segment overtype (`@4mon` → `@sase_monitor`, typed `itor`
  absorbed) and for every continuation-less kind, not only notebooks. Generalize any
  `kind == notebook` check.
- **Safety carried over.** Undo group, Backspace peel, armed Tab and Return, the
  in-flight submit guard, and the stale draft, caret, and generation checks. Add race
  tests for delayed and reordered replies and the rapid `.`-then-`4mon` sequence.
- **Accessibility.** Keyboard-only use. VoiceOver announces the filter (label plus
  description) and each row's meaning (stem, breadcrumb, role). Verify light and dark,
  long names, and reduced motion.
- **Tests and CI.** Use hosted tests with real-bob JSON fixtures for every new field and
  kind. Agent hosts have no Swift toolchain, so GitHub Actions is the gate. Run
  `scripts/dev/macos-ci-check` before pushing, or after every push watch the exact-SHA
  macOS run to green with `/sase_monitor`.
- **Latency.** Measure the lanes on a real Mac session if one is available. If not,
  record a `PROPOSED FOLLOW-UP:` note rather than claiming the budget is met. An offline
  Mac never waives CI.

### home-config

chezmoi. **Gate:** `bob-cli-we.7` closed. Open the repo with `/sase_repo` and follow its
`AGENTS.md`. Read `sase/memory/tailnet.md` with `/sase_memory_read` before reaching
other hosts.

- **Probe first.** On every host that receives this config (athena, apollo, mac), use
  temporary config and a fixture vault to check the bob executable that `bob` actually
  resolves to. Each key `4`–`7` must produce `route_scope` with the expected kind and
  label, and `bob capture --dry-run '@4sa test'` must refuse with
  `route_scope_unresolved`. A host still on an older bob reads `4: leaf` as a
  warn-and-skip and leaves the digit unreserved. If any host fails, hand a wait for the
  next release train to `/sase_monitor` and re-probe. Never enable on a failing host.
- **Enable.** In `home/dot_config/bob/config.yml`, add `4: leaf`, `5: root`,
  `6: project`, and `7: area` to `we.7`'s `capture.route_scopes` block. Use one comment
  in the block's style: the 4|5 role / 6|7 type mnemonic and what each digit offers. The
  comment may say leaves are usually the short-focus projects. Deploy as that repo
  instructs.
- **Smoke on each host.** `bob capture-complete` on `@7c` returns the `cash` proposal
  (or the menu the live accelerators predict). `bob capture --dry-run '@4sa test'`
  refuses and creates no `4sa.md`.

## Latency

Every bob phase names its lane and puts `scripts/dev/bench_capture` before/after numbers
in its commit body. `capture-parse` is unchanged, because there is no grammar change.
The lanes are the `capture-complete` route keystroke (≤50 ms Mac p95) and picker first
open (≤100 ms).

The role pass walks at most the ~63 homes, through parent chains of depth ≲4, using
header facts already in memory. That is one index per request, with no body reads and no
per-keystroke vault scan. The live counts and the no-benchmark caveat come from the
research. This plan claims no measured numbers until the phases record them.

## Risks

- **Old bob + new config** is the largest rollout hazard. `home-config` handles it with
  per-host probes; "unknown config is ignored" is not a safety argument.
- **`we.4`/`we.6` drift**: they may hard-code notebook overtype. The coordination notes
  ask for a continuation predicate, and `home-expand`/`mac-home-rows` generalize
  whatever lands.
- **Docs word caps** on the reference pages: document in `docs/capture.md` and keep the
  reference pages minimal. `json-outputs.md` is also tracked by `bob-cli-s2`.
- **`sase_*` clustering**: `@4sase` is still 33 rows. Breadcrumbs and accelerators are
  the honest UI; renaming is a vault choice outside this epic.
- **Shadowing**: with 4–7 configured, a route literally named `4x`…`7x` is unreachable
  from the panel. None exists today, and `--route` is the escape.
- **Wrong digit** fails safe to a menu or an empty state, never to a wrong write.

## Follow-ups (not in this epic)

- Frecency ranking inside scoped menus (complementary, not a substitute).
- The Mac-measured bench for the scoped lanes, if no phase could run a Mac session.
- Vault choices for Bryan: thinning the `sase_*` leaf wall, and adding `summary:` to the
  45 homes without one.
