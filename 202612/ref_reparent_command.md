---
tier: tale
title: Add the reference-addressed reparent command
goal:
  Complete bob-cli-vg.2 with single and batch reference reparenting, guarded writes,
  reports, completion, documentation, and verification.
size: medium
proposed_by: bbugyi200.apollo.bob-cli-vg.2
proposed_with: codex/gpt-6-astra
bead: bob-cli-vg.2
status: done
---

- **PARENT:**
  [202612/ref_reparent_residence_rule.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ref_reparent_residence_rule.md)
- **BEAD:**
  [bob-cli-vg.2](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-vg/bob-cli-vg.2.md)
- **AGENTS:**
  - [bbugyi200.apollo.bob-cli-vg.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-vg.2.md)
- **COMMITS:**
  - [54e5f56](https://github.com/bobs-org/bob-cli/commit/54e5f56fd93e2ec9cf40921188327c2083cbe5e4)
    — feat(ref): add safe reference reparent command

# Implement the reference-addressed reparent command

Implement and close **bob-cli-vg.2**, the `reparent-command` phase of
`plan:202612/ref_reparent_residence_rule.md`. A reference can change its parent in one
planned transaction: move its live reading task and repair the reference's projection
together, or change only `parent:` when frontmatter owns the reference. Ship both single
and batch forms, guarded execution, useful reports, completion, and the phase's
documentation and tests.

## Scope and landed work

The checkout inspected for this plan has `3fb73444`
(`feat(task-move): moved reading tasks drag their reference note along`) at HEAD. Phase
bob-cli-vg.1 is closed. Its `src/native/ref_residence.rs`, task-move integration,
additive `MovePlan.ref_parents`/`warnings`, and 21-case residence fixture are already
present. Do not reimplement that work. Recheck the tree before starting in case more
work has landed. bob-cli-vg.2 has no prior implementation notes and the command is
absent.

This fits one medium coding agent: reuse the existing reference locator, parent
resolver, task-move planner, freshness primitive, and guarded-write lifecycle. Extract
narrow shared helpers where necessary; do not redesign these engines.

The parent epic's decisions are final: `batch_form=yes`, `stamp_freshness=yes`,
`archive_transplant=yes`, `memory_glossary_fixes=yes`, and `memory_reparent_record=yes`.
Archive transplant is implemented by bob-cli-vg.4, after this command lands; retain its
temporary structured refusal here. Catalog, props, capture-targets, and scan diagnostics
belong to bob-cli-vg.3. Plugin and Mac surfaces belong to their later phases. This tale
edits no memory or skills.

Governing decisions, read during planning:

- `decisions:reference-renames-keep-identity` and
  `decisions:reference-ids-follow-file-stems`: reparent changes neither reference paths
  nor identity. Keep `id`, `^ref-…`, title, source URL, annotations, lineage, and
  companion files.
- `decisions:references-are-ingested-at-birth`: use the maintenance lock that serializes
  writing scans. Reparent never needs `scan.lock`.
- `decisions:open-pdf-writes-are-coordinated`: this command performs no PDF writes;
  note-owned marker changes propagate through the existing scan writer.
- `decisions:projects-block-from-prj-line`: preserve task-move destination rules,
  including the existing blocked-project refusal and no automatic demotion.
- `decisions:ready-is-freshness-gated`: explicit moves use the canonical freshness
  stamp; do not invent a second freshness implementation.
- `decisions:bob-cli-releases-ride-a-daily-train`: additive feature, no version or
  changelog edits and no breaking-change marker.

Read `cli_rules.md` and `docs.md` through `sase memory read` before editing help or
docs. The parent plan and glossary:reference-note/reference-task define ownership. All
tests use scratch vaults; never run mutations against the live vault.

## 1. CLI and normalized request

Add `src/native/highlights_ref/reparent/` with `mod.rs`, `cli.rs`, `plan.rs`, and
`report.rs`; split execution into `apply.rs` if it keeps planning pure. Register the
builder in `highlights_ref/cli.rs` and dispatch in `highlights_ref/mod.rs`. Put
`reparent` between `rename` and `show` in Library help and add a preview example.

```text
bob ref reparent <REF> <PARENT>
bob ref reparent -P <PARENT> <REF>...
```

Public options, alphabetically by long name, with these short aliases: `-b/--bob-dir`,
`-d/--dry-run`, `-F/--follow-ups`, `-f/--format human|json`, `-o/--offline`,
`-P/--parent`, `-r/--ref-dir`. Live is the default. Explain exact locators, follow-up
scope, freshness, frontmatter ownership, temporary archive refusal, and online vault
matching.

Normalize clap's positional input into `{references, parent, follow_ups, ...}`: without
`-P`, require exactly two positionals; with `-P`, require at least one reference and use
every positional as a reference. Use explicit single-form and batch-form help examples.
Syntax errors exit 2. Handle options after positionals and `--` correctly; avoid a
trailing free-text argument that swallows flags. Deduplicate references by resolved note
path, preserving first request order.

Reuse `ref_library::build_index` and `show::resolve_show`: path, stem, id, URL, arXiv
ID, DOI, and exact title, with the existing reread-family selection rules. No fuzzy
mutation; return candidates for misses and ambiguity. Report related family notes
without moving them. Resolve the destination through `parent_notes::resolve_parent`,
preserving exact route/alias matching and near-miss suggestions. Map
notebook/album/non-parent failures to `not_a_parent` with their existing useful
explanation. Honor configured `-b` and `-r` throughout.

## 2. One plan from one guarded snapshot

Create a reparent plan containing final Markdown postimages, the complete guarded
read-set and scan paths, per-reference results, moved task records, repaired links,
relocations, and warnings. Resolve every requested reference before any write. One
invalid member refuses the entire batch.

Build from the same synced snapshot that will be guarded during apply. Existing
reference and parent read APIs read disk/cache separately: verify their resolution
evidence against the captured bytes and scan set before accepting the plan. If anything
changed, rebuild the whole plan within the bounded retry budget. Do not plan from a
stale index and then guard a newer, unrelated preimage. Reuse the
`task_move/command.rs::scan_vault` approach and `task_status_hooks_write` primitives;
expose a narrow snapshot helper if needed.

Use `RefTaskIndex::select`, `candidates`, `follow_ups`, `find_trackers`, and
`find_managed_embed` to classify ownership. Explicitly refuse an open in-note v1 tracker
and multiple open claimants before doing any frontmatter fallback. An unresolved v2
shape is not evidence that the reference is frontmatter-owned.

Ownership branches:

1. **Selected v2 task in a live note, open or closed.** Call `plan_task_move` with its
   exact source path, parent note destination, block-ID selector, `allow_closed: true`,
   `MovePlacement::Append`, `IdCollisionPolicy::Refuse`, `restore: false`, and
   `reopen: false`. Reuse the residence hook and transplant repair passes. Keep status,
   close dates, and block ID. Map collision and blocked-destination errors to the public
   codes below.
2. **Already in the destination note.** Bypass the mover's same-note refusal. Reuse the
   pure residence edit to repair stale/missing `parent:` and the managed embed only.
   Report `repaired` if those bytes change, otherwise `unchanged`. Do not shuffle or
   restamp an already-resident task, so repeat runs are no-ops.
3. **No v2 task: closed v1, legacy, or zorg.** Use a shared lossless parent-only edit
   and report `frontmatter_updated`, or `unchanged` when equal. Do not insert an embed
   or task. For a v1 tracker report `marker: "follows_on_scan"`.
4. **Selected task under `done/`.** Return `archived_task` with the parent plan's
   restore/archive-release hint. Keep this branch isolated for bob-cli-vg.4.

Factor the existing scalar-parent editor in `ref_residence.rs` behind a narrow API for
frontmatter-only and same-parent repairs, keeping the current golden-vector semantics.
It must preserve comments, newlines (including CRLF), key order, and all other bytes;
new values use `parent: "[[route]]"`. Malformed, duplicate, or list-shaped parent data
must fail safely, never be reserialized or silently lost.

The generic mover deliberately leaves projection failures as warnings. The
reference-addressed facade must verify that its selected task, embed, and parent agree
in the final postimages before returning success. Refuse unsafe shapes with a structured
explanation. A conflicting embed must not be overwritten blindly. The locator recognizes
legacy task lines without `#ref`, while the automatic move hook intentionally requires
that token: support the explicit facade through a validated reference-aware entry to the
same text-edit core, without broadening the generic mover's trigger or fabricating task
text.

Apply all source groups against an evolving in-memory snapshot, as
`task_move/command.rs::plan_many_from_scan` does; never merge independent plans that
overwrite the same destination/reference file. Deduplicate moved selectors, aggregate
repair counts, and compute final task locations from final postimages after all moves
and settling, not obsolete intermediate line numbers.

### Follow-ups, freshness, and existing task-move finishing

List every open annotation follow-up from the ref-task index. Without `-F`, all stay.
With `-F`, add only open follow-ups co-resident with the selected reading task as extra
selectors in that move; other notes and archived/closed follow-ups stay. Preserve each
follow-up's identity. Resolve its actual task block locator from its source line; its
annotation target `h-…` is not its own task ID. A same-parent repair alone does not move
follow-ups.

Use `freshness::placement::stamp_fresh` for roots actually moved, following
`capture/batch_move.rs::stamp_move_roots`. Fix one date for the whole transaction,
honoring test clock overrides. This canonical helper preserves refresh policy, clears
keeps/unblocked on eligible stamps, and leaves closed/cancelled tasks unchanged. Do not
force a freshness field onto terminal tasks. The inspected `task move -t` path does not
itself call the stamp helper, despite the parent plan's wording; reuse the real capture
helper/primitive, not that assumption. Keep two-note task move's existing unstamped
behavior.

Reuse the task-move command's live Pomodoro-link relocation and
`task_settle::settle_plan_postimages` behavior. Extract the narrowly needed
relocation/settling adapter rather than spawning `bob task move` or duplicating its
logic. Ensure the daily note joins the guarded read-set when changed. Apply settling to
relevant task files, without reformatting unrelated reference prose. Report `relocated`
and `needs_reconcile` truthfully.

## 3. Guarded execution and stable reporting

Dry run resolves and plans only: no locks, syncs, note writes, commits, or PDF writes.
Online live runs reuse `highlights_ref::intake::vault_identity_problem` before locks or
sync for the `-b`/`BOB_DIR` guard. Offline and dry-run are exempt.

For live execution use `TaskCommandShell::start` with the existing bounded task-move
timeout. Reject unsuccessful pre-sync before planning/writing. Acquire only
`bob_sync.lock`; do not use rename's PDF mutation session or `scan.lock`.

Use `task_status_hooks_write::{WritePlan, planned_write, apply_plan, ApplySession}` with
the complete read-set, preimage checks, recovery directory, and bounded whole-plan
retries only before any write has happened. Order destination files first,
repaired/reference/ledger files next, and source removals last. Preserve task-move
handling of partial writes: report applied/deferred paths and recovery, never
automatically replay selectors after a partial apply.

Commit only applied paths once via the shell: `bob ref reparent <stem> -> <parent>`, or
`bob ref reparent <n> references -> <parent>` for a batch. No-op runs make no commit.
Offline skips both syncs. Post-sync occurs only after successful local commit; preserve
local success evidence if post-sync fails. Distinguish no Git worktree, apply failure,
commit failure, and post-sync failure in the report, following the shell's existing
semantics rather than claiming a commit happened.

JSON has `schema_version: 1`, `command: "ref reparent"`, a consistently shaped
`references` array for single and batch calls, and top-level `commit`, `sync`,
`warnings`, and `error`. Include explicit `applied` and `committed` facts, mode,
changed/ok status, and recovery evidence where relevant. Per reference include:

- `outcome`: `moved`, `repaired`, `unchanged`, or `frontmatter_updated`;
- `ownership` (document stable values for live-task and frontmatter-owned cases);
- `from`/`to`: `{route, kind, label, matched}`, with nulls when unknown;
- `task`: `{from, to, block_id}`, or null for frontmatter-only;
- `note`: `{path, parent_before, parent_after, embed_before, embed_after}`;
- `follow_ups`: `{moved, stayed}`, plus `marker`, `repaired_files`, `relocated`,
  `needs_reconcile`, and related-family paths;
- `undo`: a reverse argv array, labeled **move back**, preserving vault/ref-dir options
  and `-F` when applicable. Use an exact reference path, not a potentially ambiguous
  title. When there is no valid prior parent, report no reverse command and explain why.
  Repaired/unchanged results must not claim exact byte undo.

Required public refusal codes: `unknown_reference`, `ambiguous_reference`,
`unknown_parent`, `ambiguous_parent`, `terminal_project`, `not_a_parent`,
`open_v1_tracker`, `multiple_open_ref_tasks`, `archived_task`, `block_id_collision`,
`blocked_destination`, and `vault_mismatch`. Other safety/operational failures have
stable codes, messages, and useful hints. Operational failures exit 1. Preserve
JSON-only stdout, including error paths; send progress to stderr.

Human output uses `Styler`, honors `NO_COLOR`, and names the title, old/new parent, task
source/destination and ID, changed reference spans, repaired files, follow-ups, and
local commit/sync outcome. Say "now lives under" for results and "move back" for reverse
argv. Preview wording must never imply files were written.

## 4. Completion and documentation

Extend the completion kind/provider table and presenter only as needed. REF slots should
offer reference notes, and PARENT slots should use `parent_candidates` so they offer
legal roots/aliases rather than every vault file. For the variable positional shape, use
the presenter's existing positional count and whether `--parent` is present: absent
`-P`, the second positional is a parent; present `-P`, every positional is a reference.
`-P`/`--parent=` values always complete parents. Preserve ordinary option completion and
support short attached forms, both shells, and vault/ref-dir overrides without writes or
subprocesses.

Update `docs/ref.md`: choose-a-command row, examples for preview/live/batch, ownership
matrix, follow-ups and stamps, refusal codes, report contract, online vs offline
behavior, and move-back limitation. Remove only caveats made obsolete by eager residence
updates; retain the unrelated intake-scan explanation. Add "Moving a reference" guidance
in `docs/task-move.md`. Generate CLI docs with `just docs-gen`; inspect generated
changes and run `just docs-check`.

## 5. Verification and phase completion

Add focused planner tests and `tests/cli/ref_library/reparent.rs`, registered in that
directory's `mod.rs`. Extend completion and help/alias tests. Use existing
scratch-vault, PDF fixture, fixed-clock, and Git helpers. Cover:

1. The incident-shaped move `bob -> sase_blog`: task, parent, embed, and inbound links
   in one scoped commit; stable IDs, PDF hash, annotations, and unrelated frontmatter.
   `ref list` has no new parent mismatch. A dry scan adds no projection repair. A second
   call is unchanged without a new commit; reported reverse argv moves the reference
   back.
2. Open and closed live tasks, legacy untagged reading tasks, fresh-stamp behavior,
   missing/stale embed/parent repair, CRLF/comments, unchanged bytes, and unsafe
   embed/parent refusals. Close status/dates and shared residence vectors stay valid.
3. Closed-v1, legacy, and zorg parent-only edits. For closed-v1, run the existing scan
   writer in a fixture and assert the new note parent propagates to its PDF marker
   without conflict/revert. Assert reparent itself never writes PDF bytes.
4. Batch moves from multiple sources and multiple references sharing one source, shared
   repaired files, duplicate REF locators, mixed ownership, final line numbers, and
   all-or-nothing planning when any member refuses.
5. Follow-ups staying by default, only eligible co-resident tasks moving with `-F`,
   elsewhere/closed follow-ups staying, and identity collision refusal.
6. Every required public refusal, family isolation, aliases, terminal/non-parent
   destinations, allowed `[?]` entry versus other marks into a blocked project, and the
   temporary archived-task refusal.
7. Dry-run and offline side effects, online vault mismatch before sync, pre-sync
   failure, stale-read retry, destination-first/source-last recovery, commit failure,
   and post-sync failure retaining applied/committed evidence. Reuse existing
   fault-injection seams rather than relying on timing races.
8. JSON envelope/no ANSI, NO_COLOR human output, exact argv round-trip including spaces,
   syntax exit 2, alphabetical help, permanent ref command aliases, and
   first/second/batch/`-P` completion in both shells.

Run focused tests first (`cargo test --lib ref_residence`, relevant new planner filters,
`cargo test --test cli ref_library::reparent`, and completion filters), then formatting,
`just check`, `just docs-gen`, and `just docs-check` with regenerated goldens included.
Use `/sase_monitor` for long checks rather than ending with a running subprocess. No
deployment or live-vault experiment is part of this phase.

Phase bob-cli-vg.1 recorded a clean-base `just docs-check` failure: the mounted
ledger-tools reference was 6002 words against a 6000-word limit. Treat that as prior
evidence, not an exemption: if it persists, reproduce on the clean current base and
record the matching failure on bob-cli-vg.2. For any genuinely pre-existing check
failure, add a `PROPOSED FOLLOW-UP:` note with evidence and close once this phase's
checks and scope are complete. Never create follow-up beads from this phase.

Record the parent plan's required out-of-scope follow-up with
`sase bead note bob-cli-vg.2 'PROPOSED FOLLOW-UP: Teach bob_ref the reparent command and specific birth parents — update the agent skill after the command contract lands.'`
Also record any other discovered work on this phase, for the epic land agent.

Before closing, run `sase bead epic-symbols bob-cli-vg.2`; there were no entries when
planning, but check again. Resolve any new entries or re-key to a still-open appropriate
phase/parent. Close only `bob-cli-vg.2` with
`sase bead close bob-cli-vg.2 --note "<implementation and verification evidence>"`.
Never set its status manually, reopen it, or close bob-cli-vg or another ancestor.
Finish through `/sase_final`, declaring the primary repository's verified feature work
and the assigned phase's completion.
