---
tier: epic
title: Dependencies and relations on project-note task bullets
goal: Project tasks can depend on, block or relate to vault tasks and tasks in the
  same capture. The picker, parse result, preview and atomic write agree on the exact
  task, and blocked residents stay out of today's Pomodoros.
phases:
- id: owners
  title: Identify the project task that owns each modifier
  size: medium
  depends_on: []
  description: 'owners: Keep the four relationship families on their first-level project
    task rows in both parsers. Share the renderer’s eligibility and source coordinates.
    Cover structural exclusions, diagnostics and unchanged drafts.'
- id: targets
  title: Resolve project rows in the shared draft graph
  size: medium
  depends_on:
  - owners
  description: 'targets: Give residents stable occurrences alongside top-level items.
    Resolve adjacency, anchors, cycles and spans in editor and execution. Expose additive
    parse metadata and keep unimplemented writes fail-closed.'
- id: dependencies
  title: Stage project residents and write dependency edges
  size: medium
  depends_on:
  - targets
  description: 'dependencies: Reserve and mint resident IDs, register staged identities,
    and execute vault and draft & and * in both directions through the shared writers.
    Prove project guards, freshness, rollback and graph costs.'
- id: links
  title: Settle individual project links, offers and previews
  size: medium
  depends_on:
  - dependencies
  description: 'links: Integrate resident edges with colon links, both project forms,
    moves, promotion, selection and final reporting. Test mixed outcomes and prepare
    the guarded dependency path for the picker rollout.'
- id: relations
  title: Apply project task relations and their label effects
  size: medium
  depends_on:
  - links
  description: 'relations: Apply vault and local ~ and ~~ through the relation pipeline
    for each resident, including forward targets, mirrors, effects and overlap rules.
    Verify atomic mixed drafts through the batch planner.'
- id: picker
  title: Complete project relationships and publish the contract
  size: medium
  depends_on:
  - relations
  description: 'picker: Use the shared occurrences for cursor ownership, vault guards,
    draft rows and verified two-edit splices. Exercise all four contexts, enable the
    complete flow, document it and verify the CLI end to end.'
proposed_by: bbugyi200.athena.bob-cli-11x.8
proposed_with: codex/gpt-6.3-astra
parent_bead: bob-cli-11x.8
create_time: 2026-12-21 18:48:24
status: done
bead_id: bob-cli-11x.8.1
---

- **PROMPT:** [prompts/202612/project_bullet_relationships.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/project_bullet_relationships.md)
- **PARENT:** [202612/same_capture_dependencies.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/same_capture_dependencies.md)
- **BEAD:** [bob-cli-11x.8.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-11x/bob-cli-11x.8.1.md)

# Project task relationships in one capture

Complete `bob-cli-11x.8` in bob-cli. The parent design is
`plan:202612/same_capture_dependencies.md`, phase `project-bullets`. The phase has no
earlier attempt notes. At `3f8c0935`, grammar, completion, backward execution and
forward execution have landed (`3a271866`, `f20b648b`, `9921b5d7`, `3f8c0935`). The
decision record already exists. Leave memory alone. Keep the approved dash, standalone
IDs, unnamed-target splice and all four sigils. No new command, option, vault format or
client-side grammar.

The split is necessary because today's parsers pool child modifiers under one owner, the
resolver and both execution passes index one task per capture, and project creation
freezes offers and places links before the second pass. Each change needs its own
regression tests. The phases are serial because they share those contracts and the
project writer.

## Observable behavior

```text
Release @work^spring-clean@
- Draft notes ^notes &review:brief
- Proofread &-
- Publish :ship &^approval
- Get approval ^approval ~^notes|"related to"

Notify team @ops &^ship
```

This writes one project `work_spring_clean.md` and one ordinary task. Proofread waits on
Draft notes. Publish waits on Get approval, stays Blocked and unlinked, and raises that
Ready prerequisite to Next. Notify team waits on Publish. The relation has no scheduling
effect for an inert label. The header stays `^prj`. Test the reverse directions too, for
example `- Prepare *^send` makes Send wait on Prepare, and `- Prepare ~~^send` writes
the relation from Send to Prepare.

- In a sealed project, the trailing modifier run of a newly authored first-level
  `## Tasks` bullet belongs to that task. Use the child-line placement rules for all
  four sigils, including around `^id`, `:id` and a trailing seal. Preserve literal
  leading and mid-line prose, Markdown guards, escapes and opaque payloads. Apply the
  same rule to the task rows shared by the create and offer forms, including named
  Pomodoros.
- Inside the project, `-` addresses the immediately preceding first-level task bullet.
  Nested notes and requirements belong to their row. The first row has no previous
  sibling (`local_ref_no_previous`). A section, move, choice or structural slot in
  between breaks adjacency (`local_ref_not_a_task`). Never jump to a header or across
  that boundary. After the entire project, a top-level `&-` still means that project's
  `^prj`, even with bullets. The seal slug names the note. Preserve the existing
  teaching diagnostic for an unmatched `&^slug`.
- Authored `^id` and `:id` rows are anchors throughout the expanded draft, in either
  direction, including across projects and ordinary items. A moved existing ID,
  generated ID or reserved `prj` cannot declare one. Enforce ordinary status and
  direction rules for closed tasks. Preserve existing semantics for a resident waiting
  on another resident. A project can never wait on itself, its residents or its
  descendants.
- Keep one `items[]` and one `captures[]` entry per original capture item. Make every
  write part of the existing preimage-checked transaction. Never discard a recognized
  modifier, turn it into body text or fall back to disk for a missing draft name. Until
  a path works end to end, reject that whole combination in live capture and dry-run
  before any writes. Keep existing supported drafts usable in every phase. Follow the
  parent rollout rule by testing new writes directly through the planner while keeping
  one temporary refusal at the public capture boundary. Document any intermediate parse
  support and that refusal as they land. Remove the refusal together with the picker and
  end-to-end CLI tests.

## Implementation and acceptance

### owners

Work under `src/native/capture_language/`. In `item.rs`, `editor_parse.rs`, `model.rs`,
`dependencies.rs` and `project_tasks.rs`, retain each line's extracted relationships and
ranges until the project seal, task ID and move/section passes finish. Then partition by
owner. Today `scan_item_dependencies` and the editor's `ItemDependencySet::absorb` feed
one aggregate to ownership validation, which rejects `ProjectNote`. Keep that rejection
for the project header. Use shared row classification with
`src/native/capture_project_note.rs` and carry source coordinates on the authored row
through grouping. Never identify rows by title or final line number.

Reuse the current scanners, `ProjectTaskPass`, label handling, incomplete needs, coded
errors and UTF-8 spans. Diagnose misplaced modifiers even on lines that would otherwise
disappear after stripping. Exclude nested lines, move tokens, `^^`, sections, clip slots
and generated placeholders as owners and targets. Test both parsers on mixed siblings,
duplicate titles, a child seal, a bold section with clips or nested notes versus a named
task, IDs on either side of a modifier, checkbox rules, invalid and partial markers,
escapes and protected text. Preserve the project-specific duplicate, reserved and
move-collision diagnostics.

### targets

Under `src/native/`, extend `capture_language/draft_refs.rs` with an occurrence key
consisting of the expanded item and an optional authored sub-bullet index. Use a dense
internal graph with explicit predecessor and containing-item maps. Share the row mapping
between `attach_draft_ref_diagnostics`, `draft_local_pre_pass` in `capture/plan.rs` and
completion. Replace the `index - 1` shortcut for `*-` with the resolved target. Derive
the resident destination from `project_note_basename`, preserving the parent route on
the item. Keep the slug separate from the anchor namespace. Check duplicate IDs per
destination, ambiguity across notes, unknown names, self edges, `&- *-`, rewrites and
cycles over directed dependency pairs only. Include edges crossing top-level and
resident boundaries. Preserve template expansion equivalence and existing fan-out
errors.

In `capture_parse.rs` keep the existing arrays, source order and span kinds. Add
optional zero-based `owner_sub_bullet` and `resolved_sub_bullet` indices into the
corresponding `sub_bullets` where applicable. Keep `resolved_item` zero-based and
`resolved_span` on the actual task's ID token or title. A resident must never supply an
item-wide header owner. Test exact byte ranges with Unicode and CRLF, forward and
backward targets, and agreement of parse, dry-run and submit on each lexical refusal.
Ensure valid resident references cannot reach the ordinary item writer as header
references while execution is incomplete.

### dependencies

In `capture/plan.rs`, `capture/batch.rs` and `capture/project_note.rs`, carry occurrence
keys through reservations, staged identities, forward edges and the map back to results.
Reserve authored IDs, `prj` and moved IDs including descendants before any mint. Share
ID allocation with the offer code. Mint once for a referenced unnamed row and any owner
needing an address, even with BLOCKS disabled. Keep unrelated rows ID-less. Use
`RenderedTask.source_index` to associate rows with their canonical staged path and ID,
and record births for created tasks only. Preserve or rebind identities across moves,
rerenders and routing. Refuse an unprovable match.

Stage the rendered note and moves before editing residents. Use the same
`DependencyContext`, staged index and writers as ordinary tasks
(`plan_existing_task_dependencies`, `plan_blocked_task_writes` with new blocker
semantics). Wire available targets in the first pass and queue later endpoints for
`apply_forward_draft_edges`. Resolve a draft endpoint by its proven path and ID even
with ambiguous vault basenames. Keep explicit vault lookup rules. Aggregate updates,
block references, consumed links and warnings into the owning result. Keep
`project_deps.rs` guards and graph checks for implicit project edges, including a
resident using `*parent:prj`. Never use the newborn shortcut to skip a required guard.

Use scratch-vault tests for sibling chains, forward fan-in, both cross-item directions,
mixed vault locators, minted-ID collisions, mirrors off, no newborn freshness stamps and
ordinary effects on existing targets. Adapt the three-task oracle in
`capture/tests/draft_forward.rs` to project rows. Check all 25 DAGs against equivalent
explicit locators on identical clocks and all 39 cyclic graphs for refusal and
byte-identical files. Include the parent catalog and day in rollback snapshots.

### links

Carry per-row link intent separately from ID and provisional status. Today's project
path freezes offers before staging, may render again after selection, and has both bulk
and move-ordered placement. Prevent any second render from overwriting staged edits. Use
the existing pull-in planning passes to derive stable eligible offers from settled
state. Account for direct vault blockers, forward `&`, earlier and later `*`, project
schedules and inherited blocking before placing a live link. Respect source order for
unaffected rows, named destinations and moves. Never drop a new prerequisite merely to
honor `:id`. Apply the §13.5 guard, promote eligible prerequisites, never raise `^prj`,
and preserve the existing star handoff order for an eligible linked blocker.

Refresh summaries and human previews from final staged rows, grouped by note. Keep the
project result's `task_line`, `block_id` and route intact. Include only actual links in
`project_note.task_links`. Report per-resident guard outcomes keyed by task ID when the
single project guard would lose information. Reuse `task_blocks`, dependency summaries
and zero-based `draft_item` metadata. Test one blocked and one successful link together,
no orphan Pomodoro, a later star, a blocked project, `-p` selection with duplicate
titles, a move between siblings and dry-run versus commit. No blocked row can be linked
or offered.

### relations

Use the occurrence and settlement machinery for both directions of `~` and `~~`, with
vault locators, `-` and forward/backward anchors. Run the ordinary validations and label
effects in `capture/{relations,relations_close}.rs` for the correct source. The current
forward path calling only `plan_relation_writes` is insufficient for effectful labels.
Reuse `plan_item_relations` or factor its common steps. Preserve label quoting, one-off
hides after successful commit, duplicate and plain-link overlap behavior, generated
mirrors, close/merge eligibility, and resulting guard or offer changes. Aggregate the
correct endpoint reports once, including `in_draft`, and settle after all effects. Test
reversed source writes, inert and configured labels, rejected effects, mixed
dependencies, and a later failure leaving files and journal unchanged.

### picker

Update `capture_language/completion.rs` and
`capture_complete/{engine,draft_candidates,candidates,shell}.rs`. Resolve cursor
ownership even on partial sigils. Use that resident's route, typed entries and
eligibility for vault and draft rows. Keep move, task-ID and relation-label contexts
distinct. Reuse the existing `in_draft` shape and one-based containing `item`. Keep
`draft:N` for ordinary rows and use unique opaque `draft:N.B` keys for residents with
one-based sub-bullet B. Order the actual previous target first, then nearest above and
below. Disable duplicates, illegal project edges and cycles with a reason and empty
replacement. Keep self and unaddressable rows unselectable. Preserve Open/Closed
filtering and alias behavior.

Keep `-D`, draft-only caret queries without vault discovery, single-edit shell rows and
the unexpanded-template restriction. For unnamed non-adjacent tasks suggest a safe ID
avoiding existing, moved, reserved and dangling IDs. Insert at the correct task edge,
respecting a trailing seal. Reparse both edits, map shifted byte offsets in either
direction and require the same owner and intended target before enabling a row. Test
both splice orders, identical titles, CRLF, Unicode, preserved labels, final cursor and
action summary. Apply returned edits and submit the resulting draft in CLI tests. No Mac
changes are planned. Record a concrete client incompatibility as a proposed follow-up on
the assigned phase.

Update `docs/capture.md` including blanket project refusals,
`docs/reference/capture-syntax.md`, `docs/reference/json-capture.md`,
`docs/task-dependencies.md` and affected CLI help. Keep schema 1 and the parent's
grammar 53 contract additive. Correct stale temporary refusal text. Verify no temporary
holds remain.

## Verification and landing

- Before docs/help edits read `docs.md` via the memory skill. Run `just check` and
  `just docs-check` for each phase. Fix regressions. Report identical clean-base
  failures with evidence as `PROPOSED FOLLOW-UP:` on the assigned phase. Create no task
  beads.
- Use scratch vaults only. Run `scripts/dev/bench_capture` before and after for affected
  lanes with a tracked scratch fixture in `BOB_DIR`. Record the lane cost and
  before/after p95 table in each commit body. Include parse, picker and dry-run as
  applicable, with representative project drafts via `--link-draft` and focused probes.
  Respect 25 ms parse, 100 ms picker and 150 ms settled preview budgets and the 20%
  regression gate. Assert no extra process, zero vault graph passes on pure newborn
  chains and one shared snapshot when vault facts are needed.
- Keep versions and changelog untouched. Mark any CLI or JSON break with `!`. Recheck
  the existing project, offer, move, draft, relation and completion suites. The child
  epic's land agent verifies integration, runs `sase bead epic-symbols bob-cli-11x.8`,
  resolves or re-keys any leftovers to still-open work and closes the assigned parent
  phase `bob-cli-11x.8` with verification evidence. Phase coders close only their own
  assigned beads. Leave `bob-cli-11x` to its own land agent.

## Governing decisions

- Draft and ownership rules follow `decisions:same-capture-dependencies`,
  `decisions:capture-sigils-say-where-what-how`,
  `decisions:capture-bullets-mirror-the-task-block`,
  `decisions:capture-task-directives-are-line-owned`,
  `decisions:capture-clip-is-line-owned`, `decisions:drawers-keep-their-names`,
  `decisions:task-block-anatomy`, `decisions:task-reqs-are-met-with-their-task` and
  `decisions:task-owned-sase-blocks`.
- Writers follow `decisions:task-deps-are-depends-on-links`,
  `decisions:capture-star-blocks-existing-tasks`,
  `decisions:capture-link-drops-blocking-deps`,
  `decisions:projects-block-from-prj-line`,
  `decisions:subprojects-inherit-project-blocking`, `decisions:fresh-confirms-at-birth`
  and `decisions:unblocked-tasks-are-offered`.
- Picker and label behavior follows `decisions:mac-capture-is-a-thin-client`,
  `decisions:relation-equals-alias-and-flips`,
  `decisions:relation-card-tab-accepts-ctrl-d-hides`,
  `decisions:relation-label-hide-is-suggestions-only`,
  `decisions:relation-label-prefs-live-in-per-host-journal` and
  `decisions:task-pickers-toggle-closed-with-cmd-x`.
- Measurements and delivery follow `decisions:capture-keystrokes-have-latency-budgets`
  and `decisions:bob-cli-releases-ride-a-daily-train`.
