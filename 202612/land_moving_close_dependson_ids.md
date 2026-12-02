---
tier: tale
size: medium
title: Moved dependents keep their targets' real ids, then land bob-cli-sd
goal:
  Make every dependent-move rewrite rebuild `[dependsOn::]` exactly as reconcile R1/R4
  would, so a moving close leaves `bob task reconcile --dry-run` with nothing to do,
  then close epic bob-cli-sd.
proposed_by: bbugyi200.athena.bob-cli-sd.land
proposed_with: claude/opus
bead: bob-cli-sd
status: done
---

- **PARENT:**
  [202611/closing_labels_move_dependents.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/closing_labels_move_dependents.md)
- **BEAD:**
  [bob-cli-sd](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-sd/README.md)
- **AGENTS:**
  - [bbugyi200.athena.bob-cli-sd.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-sd.land.md)
- **COMMITS:**
  - [e847538](https://github.com/bobs-org/bob-cli/commit/e84753803a4083bbef69e4078ee5ad6f5a6e1f35)
    — fix(task-relations): rebuild moved dependents' dependsOn as reconcile R1/R4

# Moved dependents keep their targets' real ids, then land bob-cli-sd

This tale finishes the remaining work on epic **bob-cli-sd** (Closing labels that move
dependents, plan `plan:202611/closing_labels_move_dependents.md`). All ten phases are
closed and the feature is enabled live. The epic's land agent found one defect the epic
introduced. This tale fixes it and then closes the epic itself, because a
lander-authored tale has no separate land agent.

Governing decisions: `decisions:task-deps-are-depends-on-links`. The Depends-On line is
the source of truth, and `[dependsOn::]` / `[id::]` are derived from it by reconcile
R1–R10. `decisions:bob-cli-releases-ride-a-daily-train` also applies: never edit
`Cargo.toml` versions or `CHANGELOG.md`. This is a bug fix, not a CLI or JSON contract
break, so it gets no `!`. The epic's own reviewer decisions remain final: no decisions
record, and memory edits only to `glossary:task-relation`. This tale needs no memory
edits.

## The defect

Proposed by bob-cli-sd.10 note #2 and confirmed in source by the land agent.

The moving-label rewrite in `src/native/dependent_moves/policy.rs`
(`apply_label_repoint`, around line 1829) rebuilds a moved dependent's `[dependsOn::]`
from `task_dependencies::dependency_id(path, block)` for every kept identity. That
function always synthesizes the canonical `note__block` id. Reconcile, capture `&`
(`src/native/capture/dependencies.rs` near line 1555), and the doc comment on
`dependency_id` all prefer the target's **existing** `[id::]`. Meanwhile
`stamp_target_dependency_id` correctly keeps T's existing id. The two disagree.

Repro, installed bob on a scratch vault:

- T is `- [ ] #task GraphQL API [id:: graphql] ^graphql`.
- S is `[id:: rest] ^rest` with BLOCKS pointing at D, and D has `[dependsOn:: rest]`.

`bob capture '@work+rest ~work:graphql|"superseded by"'` writes D as
`[dependsOn:: work__graphql]`. The next `bob task reconcile --dry-run` then plans one
`dependency_projection_update` and warns `dependency_field_ids_dropped`. That breaks
docs/task-relations.md MD4 ("rebuild `[dependsOn::]`") and MD8 invariant 1 (a moving
close leaves reconcile with zero changes).

The same rebuild also mishandles D's other prerequisites. An unrelated prerequisite X
that carries a bare `[id:: x]` gets rewritten to its synthesized id.

`apply_label_repoint` has a second divergence from reconcile R4
(`docs/task-dependencies.md` §R4). It keeps an unresolvable link verbatim but drops the
dependent's unaccounted `[dependsOn::]` ids, which R4 keeps as heal breadcrumbs while
any unresolved link remains.

The merge twin in `src/native/dependent_moves/rewrite.rs` (around line 156; used by
`bob task merge`) has the same synthesized-id bug. That bug predates the epic: it was
extracted unchanged from `task_merge/retirement.rs` in 72661824. That twin already
handles R4 breadcrumbs through `has_unresolved`.

## Work

1. **One shared id resolver.** Add a crate-internal helper in
   `src/native/dependent_moves/` that returns the id R1 projects for a resolved
   `(path, block)` identity:
   - the task's existing valid `[id::]`, read from the current staged text via
     `note_tasks::scan` and `task_status_hooks::task_metadata`;
   - otherwise `task_dependencies::dependency_id(path, block)`, as today.

   Match reconcile's choices. Reconcile skips projecting previous-daily targets that
   have no `[id::]`. Archive (`done/`) targets project their own `[id::]` or the
   canonical id; see `reconcile.rs` `target_id` / `archive_id`. Check whether the staged
   snapshot contains the target's note. If it can be absent (for example `done/` archive
   notes), read that note's task the same way the planner already reads other notes.
   Never guess an id.

2. **Use it at both rebuild sites.** Use it in `apply_label_repoint` in `policy.rs` and
   in the merge repoint loop in `rewrite.rs`. Both twins then share one policy. Fix the
   merge twin too: it is the same root cause, and leaving it would keep two rebuild
   rules in one module.

   The merge fixture `tests/fixtures/task_merge/dependent_move_extract.json` and the
   MG/MG21 merge tests must stay byte-identical, because their targets carry no
   non-canonical `[id::]`. If any merge expectation changes, the change must be exactly
   this bug fix, and the commit message must name it.

3. **R4 breadcrumbs on the label path.** When any link on the moved dependent's
   Depends-On line stays unresolved, keep the dependent's unaccounted existing
   `[dependsOn::]` ids, in the order reconcile R1/R4 produces. That makes the following
   reconcile a no-op, as the merge twin's `has_unresolved` branch already does. Prefer
   sharing that logic between the twins over copying it.

4. **Tests.** Pin the behavior in Rust. Do **not** edit
   `tests/fixtures/dependent_moves/vectors.json`. bob-plugins byte-copies it four times,
   and the JS side never rebuilds moved dependents' fields (it delegates to
   `bob task relate`).
   - Unit tests in `src/native/dependent_moves/tests.rs`:
     - label move onto a bare-id T: D's field becomes `[dependsOn:: graphql]`;
     - D with an extra prerequisite X carrying a bare `[id:: x]`: X's id is preserved;
     - D with an unresolvable second link plus a breadcrumb id: the breadcrumb is kept;
     - merge repoint onto a bare-id destination: D gets the destination's real id.
   - CLI tests in `tests/cli/capture/relations_dependents.rs`, reusing `reconcile_dry` /
     `assert_reconcile_no_changes`:
     - capture moving close onto a bare-id T, then `bob task reconcile --dry-run`
       reports zero changes and no `dependency_field_ids_dropped`;
     - the same for the extra-prerequisite case.
   - CLI test in `tests/cli/task_relate.rs`: one `bob task relate` moving close onto a
     bare-id T, followed by the reconcile no-op check.
   - CLI test in `tests/cli/task_merge.rs`: one `bob task merge` into a bare-id
     destination, followed by the reconcile no-op check.

5. **Docs.** Read the `docs` reference memory first with `/sase_memory_read`. In
   docs/task-relations.md §23, tighten two sentences:
   - MD4 step 2: "rebuild `[dependsOn::]`" becomes "rebuild `[dependsOn::]` as reconcile
     R1/R4 would, using each target's existing `[id::]`";
   - the MD3 "moves" row: the same clarification.

   Run `just docs-gen`, then `just docs-check`. A docs-check failure that reproduces on
   the clean base tree is not this tale's work: record it as a note, not a fix.

6. **Gate.** Run `just check` (fmt, clippy, full `cargo test`). Do not run
   `just check-full`. A test that fails on the clean base tree and passes in isolation
   is a known flake: `capture_pomodoros_agenda::september_shaped_vault_finishes_fast` is
   tracked as bob-cli-gz. Rerun it and do not chase it.

## Closeout of epic bob-cli-sd (final step, same turn as the code)

Do this in the same turn as the code. Do not wait for this work's own commit SHA, push,
or CI.

1. Run `sase bead epic-symbols bob-cli-sd`. At planning time it listed none. Resolve any
   entry it now lists using the Symvision epic-whitelist policy: wire it up, privatize
   it, add a non-test pragma, or delete it. Re-key a Justfile line only to a still-open
   bead that needs it.
2. Close the epic: `sase bead close bob-cli-sd --note "<verification>"`. Never use
   `--force` merely to make the close succeed. The note should cover:
   - all ten phases were verified closed and their notes addressed;
   - the bare-id `[dependsOn::]` / R4 breadcrumb fix, with its tests and `just check`
     result;
   - the docs-check result;
   - the earlier landing triage recorded on bob-cli-sd: bob-cli-gz +1, bob-cli-sc +1,
     the README-hash proposal declined as already fixed by 8f6d648e, and epic notes
     #1–#3 resolved;
   - the integration review: the post-epic task-anatomy, clip-site, preview-row, cache,
     and bob-plugins shared-config-snapshot work already handles MOVED and long-form
     labels, so no changes were needed.
3. Run `just symvision` only if that recipe exists. The bob-cli justfile has no
   `symvision` recipe at planning time; if it is still absent, say so in your final
   report.
4. Set `status: done` (currently `status: wip`) in the frontmatter of the epic's plan
   file. That is the `PLAN` path shown by
   `sase bead read bob-cli-sd -r "Need the plan path for closeout"`, plan
   `plan:202611/closing_labels_move_dependents.md`.
5. bob-cli-sd has no `parent_bead`, so nothing further needs to close.
