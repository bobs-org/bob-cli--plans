---
tier: epic
title: Reparent references through one shared residence rule
goal: "Changing where a reference lives is one intuitive, reliable gesture on every
  surface: every Bob writer that moves a reading task updates the task, the managed
  embed, and frontmatter `parent:` in one write batch; `bob ref reparent` is the
  reference-addressed front door; reference-side gestures (Ctrl+Shift+-, Ref Card, Bob
  Refs) become real reparents; and the scan stops silently reverting `parent:` edits.

  "
decisions:
  archive_transplant:
    ask:
      Include the archive-transplant phase so `bob ref reparent` also handles references
      whose task is archived in done/?
    default: true
    why:
      It unlocks 32% of the library; phases before it already ship a complete feature.
    answer: true
  stamp_freshness:
    ask:
      Should `bob ref reparent` stamp `[fresh::]` on the moved reading task, like `task
      move -t` and Ctrl+Shift+M?
    default: true
    why:
      Reparent is the interactive library refile; its keyboard and -t siblings already
      stamp.
    answer: true
  batch_form:
    ask:
      Ship the batch form `bob ref reparent -P <PARENT> <REF>...` (one plan, one commit)
      in V1?
    default: true
    why:
      Bulk triage is the observed pattern; it is one clap shape plus a loop over one
      plan.
    answer: true
  memory_glossary_fixes:
    ask:
      Update the Ref Card and Ref Panel glossary strands when their reparent surfaces
      land?
    memory:
      - glossary:ref-card
      - glossary:ref-panel
    default: true
    corrects:
      It routes reading state, residence, and file name to the [[reference-task]] and
      `bob ref rename`.
    answer: true
  memory_reparent_record:
    ask: Record the eager parent-projection invariant as a new accepted decision strand?
    memory:
      - decisions
    default: false
    answer: true
phases:
  - id: residence-rule
    title: Shared residence rule in the Rust task-move engine
    depends_on: []
    size: medium
    description: "residence-rule: add a pure Rust residence rule that updates a moved
      reading task's reference note `parent:` and managed embed inside `plan_task_move`,
      report `ref_parents[]`, and publish the cross-language golden-vector fixture.

      "
  - id: reparent-command
    title: The bob ref reparent command
    depends_on:
      - residence-rule
    size: large
    description: "reparent-command: add the reference-addressed `bob ref reparent`
      facade over the Rust engine for live v2 and frontmatter-owned references, with
      batch, dry-run, JSON, same-parent repair, undo argv, completion, and docs.

      "
  - id: cli-surfaces
    title: bob-cli surfaces, diagnostics, and loud scan reverts
    depends_on:
      - reparent-command
    size: medium
    description: "cli-surfaces: make the scan report every parent revert with the
      honoring command, point diagnostics at the new verb, add the Command Mode row, the
      `props_ref_reparent_v1` capability with a residence-valued Lives under row, and a
      `parent` field on capture-targets.

      "
  - id: archive-transplant
    title: Archive transplant for done/ reading tasks
    depends_on:
      - reparent-command
    size: large
    description: "archive-transplant: let `bob ref reparent` move a closed reading task
      archived under done/ into the destination's done archive under its close month,
      healing links and the projected parent, gated by the archive_transplant decision.

      "
  - id: plugin-twin
    title: JavaScript twin of the residence rule behind Ctrl+Shift+M
    depends_on:
      - residence-rule
    size: medium
    description: "plugin-twin: implement the residence rule inside bob-plugins' JS task
      mover under the shared golden vectors, so Ctrl+Shift+M, counted moves, and plugin
      inbox routing carry the reference along, with a naming toast and picker subtitle.

      "
  - id: plugin-gestures
    title: Reference-side gestures in Obsidian
    depends_on:
      - cli-surfaces
      - plugin-twin
    size: large
    description: "plugin-gestures: route Ctrl+Shift+- on ref notes, Ctrl+Shift+M on the
      managed embed line, the capability-gated Ref Card Lives under row, and a
      YAML-excursion offer through a new ledger-tools `refReparent` API over `bob ref
      reparent -f json`.

      "
  - id: mac-change-parent
    title: Change Parent card in Bob Mac Capture's Refs panel
    depends_on:
      - cli-surfaces
    size: large
    description:
      "mac-change-parent: add a ⌘K Change Parent card to the Bob Refs panel that ranks
      destinations from cached capture-targets, previews by dry-run, runs `bob ref
      reparent -o -f json` in its own mutation lane, and offers move-back."
proposed_by: bbugyi200.apollo.research.8b.plan
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-06 21:45:57
status: wip
---

- **PROMPT:**
  [prompts/202612/ref_reparent_residence_rule.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/ref_reparent_residence_rule.md)

# Plan: Reparent references through one shared residence rule

## Context

Bryan asked for a `bob ref reparent` command whose logic Ctrl+Shift+M would reuse. The
lead research report
(`research:202612/ref_reparent_shared_residence_rule/ref_reparent_shared_residence_rule__final.md`)
says **build**, with three requirement adjustments every researcher reached
independently. This plan adopts them as the baseline:

1. **The layering is inverted.** The core logic lives as one **residence rule** inside
   the two engines that already move tasks: the Rust task-move planner and the
   JavaScript mover behind Ctrl+Shift+M. `bob ref reparent` is a thin,
   reference-addressed front door over the Rust engine. Ctrl+Shift+M never spawns `bob`
   (it is pure in-editor JS: unsaved buffers, one undo, counted moves, walk parking per
   `decisions:task-move-never-advances-the-walk`).
2. **Both directions are broken.** Moving the task leaves `parent:` stale until a scan,
   and editing `parent:` (Ctrl+Shift+- or YAML) is silently reverted by the next scan.
   This is the 2026-12-06 incident: vault commit `f4c1096f9` was reverted by
   `67dbc0015`. Reference-side gestures must become real reparents, and the scan must
   report reverts.
3. **The unit is the reference, not the task.** 63% of references have no live task. The
   command works per reference across ownership states.

**Invariant this epic establishes.** A reference lives where its reading task lives. For
every v2 reference, the reading task's residence, the managed embed's target, and
frontmatter `parent:` agree after every Bob write. Every writer that moves a reading
task updates all three in one write batch. Frontmatter-owned references (v1 closed
trackers, legacy and zorg notes) keep `parent:` as their truth. The scan remains a
backstop that now reports what it repairs.

**Governing decisions** (read each before changing its domain):
`decisions:reference-renames-keep-identity` and
`decisions:reference-ids-follow-file-stems` (reparent preserves `id`, `^ref-…`, paths,
annotations, lineage); `decisions:task-move-never-advances-the-walk` (JS twin keeps walk
parking); `decisions:references-are-ingested-at-birth` (`bob_sync.lock → scan.lock`
ordering); `decisions:open-pdf-writes-are-coordinated` (reparent never writes PDFs);
`decisions:projects-block-from-prj-line` (blocked-destination parity);
`decisions:unblocked-tasks-are-offered` (offer pattern for the YAML excursion);
`decisions:mac-capture-is-a-thin-client`; `decisions:q-and-ctrl-bracket-mirror-esc`
(every new card or picker); `decisions:ready-is-freshness-gated` (freshness stamp);
`decisions:bob-cli-releases-ride-a-daily-train` (never edit `Cargo.toml` versions or
`CHANGELOG.md`; every change here is an additive `feat`, with no `!`).

### Verified against the code (bob-cli `9645fe88`), with corrections

The report's load-bearing claims hold. These details differ from it or add to it; follow
the code:

- `plan_task_move` (`src/native/task_move/plan.rs:799`) is called by `bob task move`
  (`task_move/command.rs`), capture batch moves (`capture/batch_move.rs`), and also
  Gmail sync (`gmail/sync/reopen_plan.rs`, `gmail/sync/file.rs`). Composing the rule
  there covers all of them. The Gmail callers get it too, and that is harmless.
- `bob ref rename` does **not** use `TaskCommandShell`. It uses
  `highlights_ref/reference_mutation::acquire_mutation_session`, which takes
  `bob_sync.lock` and `scan.lock` because it moves PDFs. Reparent never touches a PDF,
  so it uses `TaskCommandShell` (`src/native/task_command_shell.rs`, `bob_sync.lock`
  only) like `task move`. Mutating scans take `bob_sync.lock` before `scan.lock`
  (`highlights_ref/scan_apply.rs::acquire_mutation_locks`), so holding `bob_sync.lock`
  already serializes reparent against live scans.
- `bob capture-targets` (`src/native/capture_targets.rs::CaptureTarget`) has `owner` and
  `breadcrumb` but no `parent`. The `parent` field is new and additive.
- The props capability pattern exists: `props_ref_contract_v1` is advertised from
  `src/native/catalog/assemble.rs` and defined in `props/show.rs`. The "Lives under" row
  uses `route: "reading_task"` in `props/contract/read.rs:354-368`.
- bob-plugins sources live under `plugins/<plugin>/src/`, for example
  `plugins/bob-navigation-hotkeys/src/250-task-move.js` (`planTaskMoveAcrossFiles`, line
  79), `211-parent-frontmatter-plan.js` (`planParentFrontmatterEdit`, line 275),
  `682-plugin-parent-change.js`, `655-plugin-inbox-route.js`, and
  `plugins/bob-ledger-tools/src/174-plugin-task-merge-api.js` (the `bobSpawnJson`
  precedent). The report omitted the `plugins/` prefix.
- Residence for a live task is the note stem only for root notes
  (`src/native/ref_tasks/select.rs`; daily notes have no residence). The managed embed
  is rendered by `ref_tasks/line.rs::managed_embed_line` and found by
  `ref_tasks/embed.rs::find_managed_embed`.
  `highlights_ref/projection.rs::residence_parent_value` renders the projected parent
  value.

### Settled choices (report defaults adopted; not open for review)

- Blocked destinations keep task-move parity: only `[?]` tasks may enter a blocked
  `^prj`. There is no auto-demote; file a follow-up only if the refusal bites.
- The task-move hook is always on and always reported. There is no `--no-reparent` flag.
- Destination block-ID collisions refuse on every surface (`block_id_collision`). A
  `^ref-…` ID is never suffixed.
- Open annotation follow-ups stay behind by default and are always listed.
  `-F/--follow-ups` escorts the co-resident ones.
- Ctrl+Shift+M shows a quiet "📖 reference follows" picker subtitle when the cursor task
  is a reading task.
- The existing "Change parent…" label is kept everywhere. Vocabulary: rows and fields
  say **Lives under**, actions say **Change parent…**, the CLI verb is `reparent`, and
  reports say "now lives under X".
- The Mac card is reached from the ⌘K menu. Add ⌘⇧M only if the Refs key router confirms
  that slot is free. It commits with `-o` (offline local commit) and leaves pushing to
  background sync.
- The Reading Board stays read-only, and capture grammar gets nothing new: capture move
  bullets and `> @dest` transfers inherit the rule through the Rust engine.

### Cross-cutting rules for every phase

- Before changing docs or CLI help, read `docs.md` and `cli_rules.md` with
  `/sase_memory_read`. For bob-cli docs, run `just docs-gen` and then `just docs-check`.
- Test only in scratch vaults and fixtures. Never mutate Bryan's live vault (`~/bob`),
  except through `bob plugins sync` in the plugin phases.
- Linked repos (bob-plugins, bob-mac-capture) must be opened with `/sase_repo`. Read
  their `AGENTS.md` first. Land bob-cli phases first: companion repos trail bob-cli
  master, and capability or catalog gating hides new actions from older `bob` binaries.
- Byte preservation: `parent:` edits are span edits of that key only, written as a
  scalar quoted wikilink (`parent: "[[route]]"`). Never re-serialize YAML. Never touch
  `highlights_marker_base`, `hash`, status, or any other key. Never touch body text
  outside the managed embed slot, and never touch PDF bytes or `scan.lock`.

## Phase residence-rule: Shared residence rule in the Rust task-move engine

Add a pure module (suggested: `src/native/ref_residence/`). Conceptually it is
`follow(ref_note_text, moved_task_line, new_residence_route) -> Outcome`, which returns
the rewritten reference-note text or a reason to skip.

- **Trigger.** A moved block is a v2 reading task when its root line carries the exact
  `#ref` token and a `^ref-…` block ID and links a `ref/` note. That note's managed
  embed (after link repair) must confirm the relationship. A loose `[[ref/…]]` link in
  an ordinary task, or a `^h-…` follow-up, is not a reading task.
- **Refusals stay warnings.** In these cases make no frontmatter edit, emit a plan
  warning, and leave healing to the scan:
  - the embed disagrees;
  - more than one open claimant exists (reuse `ref_tasks::select_for_ref`);
  - the destination is not a residence the ref-task index recognizes. Residences are
    root notes, so nested destinations count here.
- **Effect.** It joins the same postimage map that already holds the embed repair:
  - set `parent:` to `residence_parent_value(new_route)` through a byte-preserving span
    edit. Reuse the lossless frontmatter inventory in `src/native/props/document.rs` and
    `src/native/yaml_spans`, or the props writer. Never re-serialize.
  - heal the managed embed slot if link repair left it missing or stale.
- **Where.** In `plan_task_move` after `transplant::repair_owned_postimages`, so it
  covers `bob task move` (two-note and `-t`), capture batch moves and transfers, inbox
  routing, `bob task restore -d`, and Gmail sync callers. A restore into a live note
  makes the reference task-owned again, so `parent:` follows.
- **Reporting.** `MovePlan` gains `ref_parents: Vec<{note, from, to}>` and warnings.
  `bob task move -f json` gains an additive top-level `ref_parents[]`. Human output adds
  one line per reference: `📖 <Title> now lives under <route>`. Surface the same
  additive field in the capture move report where moves are already reported.
- **Golden vectors.** Add `tests/fixtures/ref_residence/vectors.json` with a
  `README.md`, modelled on `tests/fixtures/dependent_moves/`. Cover these cases:
  - quoted, unquoted, missing, and list-valued `parent:`;
  - CRLF line endings and frontmatter key order;
  - missing or stale embeds;
  - a non-reading `[[ref/…]]` link;
  - a `^h-` follow-up;
  - multiple claimants;
  - a non-root destination;
  - an unchanged parent.

  Rust tests consume it byte-for-byte. The plugin-twin phase consumes the same file.

- **Never** stamp freshness here. Two-note `task move` keeps its no-stamp behavior.
- **Docs.** Update `docs/task-move.md` (the residence rule and `ref_parents[]`) and
  `docs/highlights-ref-sync.md` (every mover now writes the projection; the scan is the
  backstop).
- **Acceptance** (scratch vault):
  - after `bob task move` of a reading task, `bob ref list` reports no `parent_mismatch`
    for that reference;
  - `bob ref scan --dry-run` plans no change for its PDF;
  - one commit contains the task move, the embed, and `parent:`.

## Phase reparent-command: The bob ref reparent command

A thin facade under `src/native/highlights_ref/reparent/` (mirror `rename/`: `cli.rs`,
`plan.rs`, `report.rs`). Register it in the `bob ref` Library help group between
`rename` and `show` (`highlights_ref/cli.rs::HELP_GROUPS`), add it to `REF_AFTER_HELP`
examples, and dispatch it from `highlights_ref/mod.rs`.

**Shape** (live by default; options alphabetical, every long option has a short alias,
colored human output, `NO_COLOR` honored):

```text
bob ref reparent <REF> <PARENT>              # single
bob ref reparent -P <PARENT> <REF>...        # batch: one plan, one commit
  -b/--bob-dir, -d/--dry-run, -f/--format human|json, -F/--follow-ups,
  -o/--offline, -P/--parent, -r/--ref-dir
```

> [!decision] batch_form = no Ship only `<REF> <PARENT>`. Do not add `-P`; batch callers
> loop.

**Resolution.**

- `<REF>` uses the same locator as `show` and `rename`: path, stem, id, URL, arXiv ID,
  DOI, or exact title. Ambiguity refuses and lists candidates; there is never a fuzzy
  mutation.
- `<PARENT>` resolves through `parent_notes::resolve_parent` (root areas, open
  non-terminal projects, inboxes, `project_name_aliases`), never fuzzily. Near misses
  are listed in `unknown_parent`.
- A reread `<REF>` selects one note. Family members elsewhere are mentioned in the
  report and never moved implicitly.

**Dispatch by ownership state:**

| State                                        | Action                                                                                                                                                                                                                                          |
| -------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| v2 task in a live note, open **or closed**   | Call `plan_task_move` with `allow_closed`. Source is the task's note, selector is its `^ref-…` ID, and destination is the parent's note. The residence rule updates the embed and `parent:`. All task-move destination rules apply unchanged.   |
| No v2 task (v1 closed tracker, legacy, zorg) | Make a single-file guarded byte-preserving `parent:` write. For v1, report `marker: follows_on_scan`. Verify in a test that the next scan propagates a note-side `parent:` change to the marker instead of reverting it or flagging a conflict. |
| v2 task archived under `done/`               | Refuse with `archived_task` and the hint "restore first (bob task restore) or reparent after the archive-transplant release". The archive-transplant phase replaces this.                                                                       |
| Open v1 in-note tracker                      | Refuse `open_v1_tracker` with the hint `bob ref migrate-tasks`.                                                                                                                                                                                 |
| Multiple open claimants                      | Refuse `multiple_open_ref_tasks` and list the claimants.                                                                                                                                                                                        |
| Already under `<PARENT>`                     | Report `unchanged`. If `parent:` or the embed is stale, repair only that and report `repaired`. Exit 0.                                                                                                                                         |

**Behavior.**

- Move with `[fresh::]`, reusing the `-t` stamping path.
- `-F` adds the reference's open annotation follow-ups that are co-resident in the
  source note to the same plan as extra selectors. Follow-ups elsewhere are never
  touched. Without `-F`, list them as `stayed`.
- Preserve the `^ref-…` ID, `id`, title, `source_url`, paths, annotations, and lineage.
  A destination block-ID collision refuses `block_id_collision`.

> [!decision] stamp_freshness = no Do not stamp. The moved reading task keeps its
> freshness fields byte-for-byte, like a two-note `bob task move`.

**Transaction.**

1. `TaskCommandShell::start`: bounded `bob_sync.lock`, never `scan.lock`.
2. Pre-sync.
3. Plan from the synced snapshot.
4. Guarded writes, destination first and source last, with preimage checks and a
   recovery directory, following `task move`'s apply path.
5. One scoped commit: `bob ref reparent <stem> -> <parent>`. Batches use
   `bob ref reparent <n> references -> <parent>`.
6. Post-sync.

`-o` skips both syncs. `-d` plans without locking, writing, or syncing. Reuse rename's
online `vault_mismatch` guard (`-b` versus `BOB_DIR`). Report honestly:
`applied`/`committed` versus a sync failure, so clients refresh instead of retrying a
move.

**JSON** (`schema_version: 1`, `command: "ref reparent"`, additive). Each reference has:

- `outcome`: `moved` | `repaired` | `unchanged` | `frontmatter_updated`;
- `ownership`;
- `from` and `to`: `{route, kind, label, matched}`;
- `task {from, to, block_id}`;
- `note {path, parent_before, parent_after, embed_before, embed_after}`;
- `follow_ups {moved, stayed}`, `marker`, `repaired_files[]`, `relocated[]`,
  `needs_reconcile`;
- `undo`: the reverse argv, labeled "move back" rather than exact undo.

Top level: `commit`, `sync`, `warnings`, `error`.

Error codes: `unknown_reference`, `ambiguous_reference`, `unknown_parent`,
`ambiguous_parent`, `terminal_project`, `not_a_parent`, `open_v1_tracker`,
`multiple_open_ref_tasks`, `archived_task`, `block_id_collision`, `blocked_destination`,
`vault_mismatch`. Usage errors exit 2; operational errors exit 1.

**Human output** (one screen, verifiable):

```text
↪ SASE blog zettel: consolidated anchor/fold triage critique
  lives under   bob  →  sase_blog   (project · sase_blog.md)
  📖 task       bob.md:111  →  sase_blog.md:57   ^ref-sase-blog-zettel-anchor-fold-triage
  note          ref/chat/sase_blog_zettel_anchor_fold_triage.md   parent · embed
  links         3 repaired in sase.md, sase_blog.md, 2026/20261206.md
  follow-ups    none
✓ Committed 1a2b3c4  bob ref reparent sase_blog_zettel_anchor_fold_triage -> sase_blog
```

**Also in this phase:**

- shell completion for `<REF>` and `<PARENT>` (`src/native/completion/`);
- `docs/ref.md`: a choose-a-command row, a `reparent` section, and the "until a scan"
  caveat removed;
- a "Moving a reference" pointer in `docs/task-move.md`.

**Acceptance** (scratch vault reproducing the incident):

- the reference moves from `bob` to `sase_blog` in one commit;
- a second run reports `unchanged`;
- the `undo` argv restores it;
- a frontmatter-only legacy reference reports `frontmatter_updated`;
- each refusal state returns its code.

**Out of scope here:** the `bob_ref` skill update the report proposes (teach agents
`bob ref reparent` and specific birth parents). It is an agent-instruction change
outside `sase/memory/`. Record it as a `PROPOSED FOLLOW-UP:` note on this phase's bead.

## Phase cli-surfaces: bob-cli surfaces, diagnostics, and loud scan reverts

- **Loud scan reverts.** When a scan rewrites a v2 reference's `parent:` from residence
  and the prior frontmatter value was a different, present parent:
  - add a human scan line;
  - add an additive scan JSON entry
    `parent_reverts[] {note, frontmatter_parent, residence, honor: "bob ref reparent <stem> <frontmatter_parent>"}`;
  - on unattended or scheduled runs, raise a notification through the existing notify
    path (`src/native/notify.rs` / `darwin_notify.rs`; follow how scans already decide
    `attended`).

  A missing `parent:` that gets filled stays quiet.

- **Diagnostics.**
  - `parent_mismatch` in `ref_library/mod.rs` teaches both directions:
    `bob ref reparent <stem> <residence>` repairs, and
    `bob ref reparent <stem> <frontmatter parent>` moves the task. Drop "the next scan
    sets it".
  - The `highlights_ref/overwrite.rs:391` hint names `bob ref reparent`.
  - `bob ref doctor` points at it.
  - The props "Lives under" role string (`props/roles.rs`) names it.
- **Command Mode.**
  - Add a `ref-reparent` catalog row beside `ref-rename` (`src/native/catalog/table.rs`)
    with slots REF and PARENT, `Policy::PreviewFirst` with `DRY_RUN`, `syncs`,
    invalidating `references` and `tasks`, and a 120 s budget.
  - Add it to `FOR THIS NOTE` on ref notes wherever `ref-rename` is listed.
  - `task move` stays out of the catalog.
  - Update `docs/command-catalog.md`.
- **Props capability `props_ref_reparent_v1`.**
  - Advertise it beside `props_ref_contract_v1`.
  - The Ref Card "Lives under" row value shows the **residence** for task-owned
    references, not the frontmatter echo.
  - Keep `route: "reading_task"` unchanged on the wire for old plugins. Add an additive
    field telling capability-aware clients that the row's edit action is `ref_reparent`;
    pick a name consistent with the props contract.
  - Update `docs/props.md`.
- **`bob capture-targets`.** Add an additive per-target `parent` (the target note's own
  frontmatter parent route), so pickers can rank sub-projects of the current parent
  first. Check that bob-mac-capture's decoders tolerate the new key (the `capture-*`
  protocol may grow additively).
- **Acceptance:** tests for each surface. `just docs-check` passes.

## Phase archive-transplant: Archive transplant for done/ reading tasks

> [!decision] archive_transplant = no Make no code change. Record a
> `PROPOSED FOLLOW-UP:` note on this phase's bead holding this section's spec, then
> close the phase.

When it is on, replace the `archived_task` refusal:

- move the closed block from `done/<src>_done.md` into `done/<dest>_done.md` under its
  close-month heading, creating the archive or heading as `collect_done` would;
- pair source and destination through `src/native/collect_done` and `done_archive.rs`;
- trim emptied month headings (reuse `trim_emptied_month_headings`);
- heal links vault-wide through the transplant repair passes;
- set the projected `parent:`;
- refuse `archive_binding_conflict` when the archive's own `parent:` binding contradicts
  the destination.

Archived residence comes from the archive's `parent:` (see
`ref_tasks/tests.rs::archived_residence_*`). Verify that `bob ref list` reports the new
parent afterwards. Docs: `docs/ref.md` and `docs/task-archive.md`. Acceptance: an
archived reference reparents in one commit, a second run is `unchanged`, and `undo`
restores it.

## Phase plugin-twin: JavaScript twin of the residence rule behind Ctrl+Shift+M

In bob-plugins (open with `/sase_repo`, read `AGENTS.md`):

- Implement the rule as a small pure function beside `planTaskMoveAcrossFiles`
  (`plugins/bob-navigation-hotkeys/src/250-task-move.js`), using
  `planParentFrontmatterEdit`. Compose it into the mover's existing auxiliary-file batch
  that already repoints the embed, so one gesture writes task, embed, and `parent:`
  together. Undo behaves exactly like the existing embed repair.
- This covers Ctrl+Shift+M, counted moves (`3<Ctrl+Shift+M>`), and plugin inbox routing
  (`255-inbox-route.js`, `655-plugin-inbox-route.js`). Walk parking is unchanged.
- Add `scripts/test-ref-residence-vectors.cjs`, consuming bob-cli's
  `tests/fixtures/ref_residence/vectors.json` exactly as
  `scripts/test-dependent-moves-vectors.cjs` does, and wire it into `npm test`.
- The toast adds "📖 _Title_ now lives under **route**". The picker shows the "📖
  reference follows" subtitle when the cursor task is a reading task.
- An older plugin degrades to today's behavior (a stale `parent:` healed by the scan),
  never to a wrong move.
- Bump plugin versions per repo convention, update the plugin docs, run `npm test`, and
  commit. After it lands, run `bob plugins sync`.

## Phase plugin-gestures: Reference-side gestures in Obsidian

In bob-plugins:

- **ledger-tools `refReparent(notePath, route, {dryRun})`.** Runs
  `bob ref reparent <note> <route> -f json` through `bobSpawnJson` and is desktop-only.
  Model it on `174-plugin-task-merge-api.js`. Expose availability from the bob catalog
  capability `props_ref_reparent_v1`.
- **Ctrl+Shift+- on a ref note** (`682-plugin-parent-change.js`):
  - on a `type: "[[ref]]"` note under `ref/`, open a parent picker filtered to valid
    residences;
  - pin the current parent with a disabled "current" badge and rank sub-projects of the
    current parent first (capture-targets `parent`);
  - Enter commits through `refReparent`, and the toast reports the result.
  - Frontmatter-owned notes take the same path.
  - When bob lacks the capability, show a Notice saying the edit would be reverted and
    to use Ctrl+Shift+M on the reading task. Never write `parent:` directly on a
    task-owned ref note.
- **Ctrl+Shift+M on the managed embed line.** It is refused today ("must start on a real
  #task checkbox"). Resolve the embedded reading task, open the same picker, and keep
  the cursor in the ref note afterwards.
- **Ref Card "Lives under."** With the capability, Enter opens the home picker. Reuse
  the Area/Project Lives-under stage: hue pips, the current-parent badge, and a live
  debounced dry-run consequence line. Without the capability, keep today's jump-to-task.
- **YAML excursion offer.** When an excursion closes with a changed `parent:` on a
  task-owned ref note, offer "Move the reading task to **X**? ⏎ move · Esc put back"
  (the offer pattern of `decisions:unblocked-tasks-are-offered`). Enter runs
  `refReparent`. Esc, q, and Ctrl+[ put the old value back byte-for-byte.
- Every picker and offer honors `decisions:q-and-ctrl-bracket-mirror-esc`.
- Update docs (Ref Card, hotkeys; also bob-cli `docs/reference/plugins/` pages if they
  are generated from there), run `npm test`, and commit. After it lands, run
  `bob plugins sync`.

> [!decision] memory_glossary_fixes When this phase lands, update `glossary:ref-card` so
> `=` routes residence to `bob ref reparent` and Lives under is actionable, using
> `/sase_memory_write`.

## Phase mac-change-parent: Change Parent card in Bob Mac Capture's Refs panel

In bob-mac-capture (open with `/sase_repo`, read `AGENTS.md`):

- Add a ⌘K action **Change Parent…** between Rename and Link to Today. It opens a card
  modelled on the Rename card:
  - current parent as the kicker;
  - filterable destinations from cached `bob capture-targets`, ranked through
    `CaptureRefFileUnder`: sub-projects of the current parent first (the new `parent`
    field), then siblings, then last-used;
  - a debounced dry-run consequence strip, with no per-keystroke subprocess.
- Return runs `bob ref reparent <ref> <route> -o -f json` in its own mutation lane, then
  refreshes the snapshot and re-selects. The banner reads "Now lives under X · ⌘Z move
  back", built from the JSON `undo` argv. Esc, q, and Ctrl+[ back out.
- Stay a thin client (`decisions:mac-capture-is-a-thin-client`). List the command as
  optional in `docs/protocol.md`; an older bob hides the card. Update `docs/refs.md`.
- Add the ⌘⇧M chord only if the Refs key router confirms the slot is free.
- After pushing, watch the exact-SHA macOS CI run to green with `/sase_monitor` (or gate
  first with `scripts/dev/macos-ci-check`).

> [!decision] memory_glossary_fixes When this phase lands, add Change Parent
> (`bob ref reparent`) to `glossary:ref-panel`'s card list, using `/sase_memory_write`.

## Memory

> [!decision] memory_reparent_record When it is on, the residence-rule phase authors a
> new `decisions` strand for the invariant above through `/sase_memory_write`. Frame it
> as "reference parent is projected eagerly from reading-task residence", and cite the
> research report and this plan as evidence. When it is off, the residence-rule phase
> records it as a `PROPOSED FOLLOW-UP:` note on its bead.

The report also proposed adding the write-time rule to `glossary:reference-note`. That
strand's claim ("Frontmatter `parent` is projected from where that task lives") stays
true, so the addition corrects nothing. The plan validator allows only one glossary
decision, and it is spent on the two corrections above. The residence-rule phase
therefore makes no edit there and records the touch-up as a `PROPOSED FOLLOW-UP:` note
on its bead.

## Follow-ups (not in this epic)

- Auto-demote Ready `[ ]` into a blocked project, if the parity refusal bites during
  triage.
- Better birth parents at `bob ref create -P`, and the `bob_ref` skill teaching.
- Reading Board context-menu reparent.
- After release, Bryan can repair the incident reference with
  `bob ref reparent sase_blog_zettel_anchor_fold_triage sase_blog` and close
  `^fix-weird-state` and `^better-ref-reparent` in bob.md. Agents do not run this
  against the live vault.
