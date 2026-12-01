---
tier: tale
title: Repair dependent-move landing gaps
goal:
  Fix occurrence-safe stayed reports, inverse mirrors, and canonical slots, then close
  bob-cli-sd.4.1 and parent phase bob-cli-sd.4.
size: medium
proposed_by: bbugyi200.athena.bob-cli-sd.4.1.land
proposed_with: codex/gpt-6-astra
bead: bob-cli-sd.4.1
status: done
---

- **PARENT:**
  [202611/shared_dependent_move_planner.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/shared_dependent_move_planner.md)
- **BEAD:**
  [bob-cli-sd.4.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-sd/bob-cli-sd.4.1.md)
- **AGENTS:**
  - [bbugyi200.athena.bob-cli-sd.4.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-sd.4.1.land.md)
- **COMMITS:**
  - [713503d](https://github.com/bobs-org/bob-cli/commit/713503d335a3a17f161231276220ab8f67e288e9)
    — fix(dependent-moves): repair stayed reports, inverse mirrors, and canonical indent

# Repair dependent-move reporting and mirrors, then finish the nested landing

Complete the remaining work of `bob-cli-sd.4.1` (Shared dependent-move planner), then
close that epic and its parent **phase** `bob-cli-sd.4` in this implementation turn.
This is one bounded coding task. It has no separate land agent and must not wait for
another lander, its own commit SHA, a push, or CI before closing.

## Context and scope

Read these through the audited commands before editing:

```sh
sase bead read bob-cli-sd.4.1 -r "Need the landing findings and child readiness"
sase bead read bob-cli-sd.4.1.1 -r "Need extraction completion notes"
sase bead read bob-cli-sd.4.1.2 -r "Need label policy completion notes"
sase bead read bob-cli-sd.4.1.3 -r "Need conformance completion notes"
sase bead read bob-cli-sd.4 -r "Need parent phase scope and decisions"
sase artifact read plan:202611/shared_dependent_move_planner.md "Need the governing shared-planner contract"
sase artifact read plan:202611/closing_labels_move_dependents.md "Need the parent planner boundary"
```

The lander reviewed all child notes and the implementations in `72661824` (extraction),
`a831177c` (label policy), and `7c1e3a18` (conformance). All three phases are closed.
There were **zero PROPOSED FOLLOW-UP entries** to file or decline. The defects below are
caused by this epic and remain its work; do not turn them into separate backlog tasks.
While saving the reproduction attachment, the lander separately discovered SASE's
upload-outbox rejection of the namespaced project `bobs-org/bob-cli`. `/sase_new_task`
triage found no duplicate or causal active epic and filed `bob-cli-sj` (bug, size
large). It is outside this tale. Reproduction fixtures are embedded below, so the
pending attachment upload does not block repair.

Independent verification on the reviewed tree: all 29 existing dependent-move tests
passed (tool run `ea7d045b582e324599203736bf2df338`), including the 23-vector harness;
all 68 merge tests passed (`953d03807621a0707cde6eb18dd224ff`). Four temporary
regression probes failed exactly as described below in run
`7295ac085ab8218bdecd446c49608232` (exit 101). The probes were removed after collecting
evidence; recreate permanent regressions with the repair. Their fixture inputs and
expected outcomes are specified below. The final `just check` belongs after these
repairs, not to this review-only handoff.

At review, HEAD was `7c1e3a18`. Since the first epic implementation commit, unrelated
changes were tick dirty-input/time-boundary gating (`b54acddf`), the read-only vault
fact cache (`4585fac7`), and reference/glossary/search documentation. The pre-extraction
drift also included reconcile's frozen membership work (`883e4d53`) and capture/Gap Time
changes. The shared planner still takes captured note bytes and a `NoteIndex`, without
disk, config, or clock reads. Those changes need no new planner consumer. Recheck drift
since this SHA and preserve them. Capture composition remains the open `bob-cli-sd.5`
phase; do not implement it here.

The parent decisions are final: `duplicate_of = yes`, `memory_decision_record = no`,
`memory_glossary_task_relation = yes`. This repair needs no memory edits. Leave versions
and CHANGELOG alone.

Governing decisions, inherited from the approved epic:

- `decisions:task-deps-are-depends-on-links`: authored Depends-On is edge authority;
  BLOCKS, MOVED, and LINKED FROM are never dependency discovery input.
- `decisions:projects-block-from-prj-line` and
  `decisions:subprojects-inherit-project-blocking`: retain recognized project-tree
  exclusions and the shared graph builder.
- `decisions:unblocked-tasks-are-offered` and
  `decisions:unblocked-tasks-resurface-as-ticklers`: no offers, linking, recovery,
  status, or freshness changes in the planner.
- `decisions:capture-link-drops-blocking-deps`: remain a pure staged-note operation that
  the caller composes atomically with the close.
- `decisions:bob-cli-releases-ride-a-daily-train`: no version or changelog changes.

## 1. Preserve occurrence identity through stays and final reports

`src/native/dependent_moves/policy.rs` introduced `FrozenOccurrence.idless_ordinal` for
moved rows, but two remaining paths lose it:

- `malformed_candidates` deduplicates on path/block/title only, and the merge of
  malformed candidates into `occurrences` does the same. Two distinct idless rows with
  the same title become one stayed row and one warning.
- `push_stay` stores only public `StayedRow` data. Final relocation calls
  `final_task_line`, whose idless fallback finds the first row with that description.
  Two stayed rows are reported at the first row's line; identical titled rows that moved
  earlier can also interfere with this fallback.

Carry a private stable occurrence locator alongside each stay through finalization.
Include the frozen ordinal in discovery deduplication and relocate final idless rows
with the same occurrence-aware machinery used for mints, accounting for rows minted
earlier in the batch and for inserted/removed child lines. Do not stamp an ID on a row
merely to locate or report it. Preserve every stayed task's bytes. Keep duplicate-block
ambiguity conservative; do not select and rewrite one duplicate.

Permanent regression cases must cover:

1. Two identical idless `Same title` tasks in `dep.md`, each with
   `  - ⛓️ **DEPENDS ON:** [[src#^src]]`, on lines 1 and 3. `src.md` has
   `- [ ] #task Source ^src`; `dest.md` has `- [x] #task Target ^dst`. LABEL source
   `src.md#^src` to target `dest.md#^dst` must return two `target_unavailable` stays
   with final lines **1 and 3**, no writes or mints.
2. The same two tasks, but append ` trailing prose` to both dependency children and make
   T open. Return two `malformed_line` stays and two warnings, with accurate locations
   and unchanged text. Also cover one accepted occurrence and one malformed occurrence
   sharing a title, so combining discovery sources cannot drop the malformed one.
3. Same-note mutations before stayed rows, including an accepted/minted identical title,
   to prove that final public line numbers refer to the correct final task.

## 2. Retire inverse mirrors for absorbed plain links

The approved child plan's policy step 8 explicitly requires maintaining generated
inverse mirrors. `absorb_plain_links_between` only edits authored LINKS. The label path
never removes the corresponding plain LINKED FROM entries, leaving an inconsistent
staged result that later reconciliation must repair.

For each actually absorbed directed plain relation, update its existing inverse mirror
in the same label planning pass. Reuse relation parsing, identity resolution, and edit
planning from `src/native/task_relations/plan.rs` where appropriate. Remove only the
matching plain relation mirror, preserving labelled relations, mention mirrors,
unrelated/unresolved entries, protected history, and malformed content. Do not run a
whole-vault reconcile, read config, invent mirrors when disabled, or make a dependent
cause an otherwise permitted close to fail. All writes remain in the provided staged
map.

Preserve the merge adapter's byte-exact output and MG21 timing: either keep this
maintenance in the LABEL path or make the behavior explicitly policy controlled. Do not
silently change the shared absorption operation's MERGE behavior. Keep report endpoint
line numbers coherent with the final staged text; distinguish a removed LINKS child's
historical location from surviving task endpoint locations.

Reproduction fixture, using the same request as above, with all tasks open:

```text
src.md:
- [ ] #task Source ^src

dest.md:
- [ ] #task Target ^dst
  - 🪢 **LINKED FROM:** [[dep#^dep]]

dep.md:
- [ ] #task Dependent ^dep
  - ⛓️ **DEPENDS ON:** [[src#^src]]
  - 🪢 **LINKS:** [[dest#^dst]]
```

The result must report one move and one absorption, move D's edge to T, add T's BLOCKS,
write S's MOVED, and remove both the authored plain link and its now-empty inverse
mirror. Extend coverage to both directions, same-note rows, a mixed
plain/labelled/mention mirror, malformed mirrors, and CRLF/no-final-newline.

## 3. Use the canonical insertion indent

`docs/task-dependencies.md` §14.17 specifies existing child indent, otherwise parent
indent plus one tab. `moved_insert_slot` and `blocks_insert_slot` already supply that
value. `policy.rs::label_insert_indent` substitutes two spaces for a childless task
solely to match fixture expectations. Remove that override and use the shared slot's
indent; keep existing child indentation and frozen records untouched. The label BLOCKS
wrapper may still need its empty-stub handling, but should reuse shared insertion
behavior instead of maintaining a second default indentation rule.

With childless S and T in separate notes and D waiting on S, assert exact output:
`\t- 🧱 **MOVED:** [[dep#^dep]] → [[dest#^dst]]` on S and the canonical tab-indented
BLOCKS on T. Retain space-indented, nested, and existing-child cases.

Correct only the affected indentation expectations in the `rule` section of
`tests/fixtures/dependent_moves/vectors.json` and focused tests, and explain the
contract reconciliation in its README. Keep every rule's fates, membership, target
verdicts, and source-open invariant; leave `config`, `moved_line`, and `copy` sections
unchanged. Do not rewrite the contract to bless the special case.

## 4. Verify the finished planner

Run the new regressions and all existing shared-planner tests (including all 23 rule
vectors), the 68 merge regressions and byte-exact fixture, plus relevant
dependency/relation/status-hook tests. The merge fixture and existing merge expectations
must not change. Verify the accounting invariant and frozen records still hold after
mirror and location edits.

Use `just check` as the final file-change gate, normally via `sase tool run check`.
Never run `just check-full` for this task. A passing check with a check-full failure
would be test infrastructure work, not an excuse to keep this epic open. Follow
`/sase_monitor` if a verification run escalates; its successor must finish the closeout
below. Do not end with an ordinary running shell command.

Review the final diff and post-review commits for conflicts. Do not broaden this tale
into capture, task-relate, plugin, Mac, or rollout work. Record completed repairs and
check evidence on `bob-cli-sd.4.1`.

## 5. Finish this epic and its parent phase in the same coding turn

This is the tale's final step. Do it after local validation, before host commit; no part
depends on this work's SHA, push, or CI result.

1. Re-read `bob-cli-sd.4.1`, all three child beads and all their notes. Confirm all
   descendants and linked plans are ready, including any descendant introduced by this
   proposal. Recheck the parent link with
   `sase bead read bob-cli-sd.4.1 -r "Need the parent link"`. It is phase
   `bob-cli-sd.4`; do not close the containing epic `bob-cli-sd`.
2. Run `sase bead epic-symbols bob-cli-sd.4.1` and
   `sase bead epic-symbols bob-cli-sd.4`. Both were empty during landing review. Resolve
   every newly listed entry or re-key it only to a still-open later bead that needs it.
   `bob-cli-sd.5` owns the first production LABEL caller; the narrow documented
   `cfg_attr(not(test), allow(dead_code))` entries in `types.rs` may remain until that
   caller lands. Recheck and record the cleanup handoff on `bob-cli-sd.4`, naming that
   bead and the exact remaining allowances.
3. Close normally with
   `sase bead close bob-cli-sd.4.1 --note "Reviewed all three child phases and notes, their implementation commits and intervening drift; fixed occurrence-safe stayed reports, absorption inverse mirrors, and canonical insertion indentation; all 23 rule vectors, merge byte identity, accounting, and just check passed; zero child follow-up proposals; unrelated attachment outbox bug filed as bob-cli-sj after duplicate and active-epic triage; epic symbols clean."`
   Use only verification claims that actually passed. If close rejects symbols, finish
   their cleanup and retry. If it identifies an unfinished descendant, complete or
   reopen it deliberately. Never use `--force` to advance a successful nested landing or
   merely make close succeed.
4. Run `just symvision` when available. At review this checkout had no such recipe;
   verify availability again and record an explicit unavailable result if absent.
5. Set `status: done` in the frontmatter of the epic plan
   `plan:202611/shared_dependent_move_planner.md`, whose PLAN path is printed by the
   bead read. Use `/sase_repo` to open `plans` before editing, and use its printed path
   with relative file `202611/shared_dependent_move_planner.md`. Read the artifact
   through `sase artifact read`, not a direct sidecar file read. Preserve all other
   frontmatter and content.
6. Verify the completed child work fully meets parent phase `bob-cli-sd.4` (pure shared
   engine, merge parity, fates, fan-out, MOVED, and vectors), then close only that phase
   with
   `sase bead close bob-cli-sd.4 --note "Shared planner and landing repairs complete; verified merge byte compatibility, every rule vector, final occurrence reporting and inverse mirrors, canonical slots, accounting, and just check; detailed evidence on bob-cli-sd.4.1."`
   Leave `bob-cli-sd` and its outer plan to its already-waiting land agent.
7. Finish via `/sase_final`, declaring all changed repositories, including plans. No
   manual commit or additional agent launch is needed.
