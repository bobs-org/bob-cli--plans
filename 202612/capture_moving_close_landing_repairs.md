---
tier: tale
title: Repair capture moving-close composition and finish its landing
goal:
  Legal cross-note moving-close chains commit safely, reports name final task positions,
  and bob-cli-sd.5.1 plus parent phase bob-cli-sd.5 close after verification.
size: medium
proposed_by: bbugyi200.athena.bob-cli-sd.5.1.land
proposed_with: codex/gpt-6-astra
bead: bob-cli-sd.5.1
status: done
---

- **PARENT:**
  [202612/capture_moving_closes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_moving_closes.md)
- **BEAD:**
  [bob-cli-sd.5.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-sd/bob-cli-sd.5.1.md)
- **AGENTS:**
  - [bbugyi200.athena.bob-cli-sd.5.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-sd.5.1.land.md)
- **COMMITS:**
  - [8df1f58](https://github.com/bobs-org/bob-cli/commit/8df1f580f67ffee3fc359f01a972de6d76cc2e78)
    — fix(capture): repair moving-close cross-note ordering and final report lines

# Repair capture moving-close composition and finish its landing

Finish the remaining work in **bob-cli-sd.5.1**, whose accepted plan is
`plan:202612/capture_moving_closes.md`, then close its parent **phase bob-cli-sd.5**.
This is a single-agent repair tale. Its coder owns the landing through completion; there
is no separate tale land agent and no returning lander to wait for.

## Audit and remaining scope

The land audit at bob-cli `125ba7fc` read the epic, all four closed children and every
note, the child and parent plans, accepted research, governing decisions,
implementation, and the four epic commits:

- `78c9265b`: compose the shared label-policy planner before close recovery.
- `733c2276`: consequence rows, moved-dependent task blocks, and copy vectors.
- `9dae9e68`: shared note-local completion estimates.
- `125ba7fc`: acceptance fixtures, guarded writes, and capture documentation.

The basic gestures, fan-out, target/stay matrix, project behavior, note-local estimates,
and six-invariant fixtures are present. Do not rebuild this feature. Two concrete
defects remain in composition and reporting, and the phase-3 documentation note is only
partly addressed. They are caused by this epic and must be repaired before it closes.

`cargo build --bin bob` passed during the audit. Fresh scratch-vault executions of that
build produced the failures below; no installed vault was used. The lander did not run
`just check` on this known-incomplete tree and did not run `just check-full`.

### 1. Cross-note chains refuse because intermediate file orders survive

`capture/relations_dependents.rs::stage_changed_postimages` ranks every changed note and
adds a `record_move` edge for every adjacent pair. That produces a total order per
source group, including unrelated mirror notes. `CaptureBatchPlanner` accumulates those
edges until `stable_move_write_order` topologically sorts the final file replacements.

Use the settings/config/time from `tests/cli/capture/relations_dependents.rs::setup` and
four notes:

```text
s1.md:
- [ ] #task First [id:: s1] ^s1
  - 🧱 **BLOCKS:** [[d#^dependent]]

s2.md:
- [ ] #task Second [id:: s2] ^s2

s3.md:
- [ ] #task Third [id:: s3] ^s3

d.md:
- [?] #task Dependent [id:: dependent] [dependsOn:: s1] ^dependent
  - ⛓️ **DEPENDS ON:** [[s1#^s1]]
```

Submit one draft with two items:

```text
@s1+s1 ~s2:s2|"superseded by"

@s2+s2 ~s3:s3|"superseded by"
```

Current result: exit 1 with
`{"error":"capture move write ordering contains a cycle","ok":false}`. All input note
bytes remain unchanged. The dependency graph is legal; intermediate S2-before-D and
later D-before-S2 installation constraints conflict. The existing
`staged_close_chain_moves_s1_to_s2_to_s3` test uses one note and misses this failure.

Repair moving-close ordering within the existing guarded writer. Retain explicit
provenance for label moves and their retirements, and derive their required installation
edges from the composed final obligation: the final holding target must be installed
before D, and D before retiring sources whose obligation it replaces. Intermediate
targets that later close must not leave obsolete target-before-D edges. Constrain only
actual participating roles, never a lexicographic total order across incidental notes.
Coalesce same-path roles as one file replacement. Keep ordinary transfer/merge ordering
and their refusal semantics intact; do not globally drop graph edges or suppress cycle
errors in `stable_move_write_order`.

For the fixture above, install S3 before D and D before the retired S1/S2 files. The
staged graph must end with D waiting on S3, both sources closed, and each source's
frozen MOVED record still naming its own historical target. Preserve stale-preimage
guards, membership guards, rollback, source refusals, and the no-transient-unblock rule.
Never make this pass by freeing D, omitting a move, or relabeling file-order collisions
as dependency-cycle stays.

Add regressions for this cross-note chain with cancel and complete labels, a shared
dependent/target across sources, and an incidental mirror note that must not impose an
unrelated total order. Inspect real staged file order and inject a failure at a retired
source to prove rollback. Reuse the existing commit test fixtures/hooks rather than
adding another transaction implementation.

### 2. Earlier dependents reports retain intermediate line numbers

`relations_close.rs` calls `refresh_dependents_lines` inside each item, before later
items and the final settle. `TaskBlockTracker` follows later changes, but
`relation_cancels[].dependents` and `relation_completes[].dependents` have no equivalent
final pass. The refresher also leaves idless stays at their earlier planner line.

The existing same-note chain fixture reproduces the bug without any special input:

```text
- [ ] #task First [id:: s1] ^s1
  - 🧱 **BLOCKS:** [[#^dependent]]
- [ ] #task Second [id:: s2] ^s2
- [ ] #task Third [id:: s3] ^s3
- [?] #task Dependent [id:: dependent] [dependsOn:: s1] ^dependent
  - ⛓️ **DEPENDS ON:** [[#^s1]]
```

Draft:

```text
@work+s1 ~work:s2|"superseded by"

@work+s2 ~work:s3|"superseded by"
```

Current output reports the first moved row at **line 8**; the committed dependent is at
**line 11**, and line 8 is the Third task. The second moved row correctly says 11.

Track report identities through the whole batch and finalize their location after all
items and settling, near the existing final result refresh/tracker finish in
`capture/plan.rs`. Reuse stable block IDs and occurrence-aware line origins for idless
stays. Do not mint IDs merely for reporting and do not match ambiguous rows by title.
Preserve each source's historical target attribution, exact MOVED strings, authored row
order, summary counts, and `moved_dependent` role/deduplication.

Extend the existing chain test to compare every moved/stayed row to final note bytes and
the corresponding task block where one exists. Cover both effects, later-item line
insertions, and identical-title idless stays so a fallback cannot silently choose the
wrong occurrence. A single-item idless malformed-stay scratch case passed the audit; do
not assume every idless case is broken. Exercise the ordinary and multi-note paths, and
keep dry-run versus real output equality with only the existing documented masks.

### 3. Finish the capture-specific documentation note

Phase `bob-cli-sd.5.1.3` note #2 explicitly left help and MD6/MD7 status claims for
acceptance. `docs/capture.md` now describes the implementation, but:

- `src/native/capture_complete/cli.rs` still describes the verdicts without their
  `dependents_estimate` or moving consequence suffix.
- `docs/task-relations.md` MD6, MD7, and MD8 still blanket-label the feature “contract
  only,” including the implemented Rust capture/completion pieces.

Read `docs.md` via `/sase_memory_read`, update only the capture/completion claims and
exact field/help facts made stale by this epic, and regenerate affected CLI reference
goldens through the established documentation command. Keep sibling command/client
status precise; do not claim that `task relate`, Mac, plugin, or enablement work has
landed merely because the Rust capture pieces have. No new command or option is needed.

## Decisions and integration constraints

The accepted parent reviewer choices remain `duplicate_of = yes`,
`memory_decision_record = no`, and `memory_glossary_task_relation = yes`. This repair
tale makes **no memory changes**. Parent phase bob-cli-sd.10 owns its authorized memory
work. No release/version/changelog edits, installed-vault changes, or config enablement.

Governing decisions, already read by the lander:

- `decisions:task-deps-are-depends-on-links`: actual moves use authoritative Depends-On
  links; only the approximate completion cue reads BLOCKS.
- `decisions:unblocked-tasks-are-offered` and
  `decisions:unblocked-tasks-resurface-as-ticklers`: moved D stays blocked, receives no
  transient unblocked stamp or offer; ordinary stays retain normal recovery.
- `decisions:projects-block-from-prj-line`: preserve project inheritance and never
  manufacture resident dependency edges.
- `decisions:capture-link-drops-blocking-deps`: retain one staged, guarded transaction.
- `decisions:task-lanes-are-sticky` and
  `decisions:consumption-keeps-notes-and-recorded-time`: keep existing close outcomes,
  freshness, notes, and recorded time.
- `decisions:relation-label-hide-is-suggestions-only`: hidden typed labels still work.
- `decisions:mac-capture-is-a-thin-client`: bob owns strings and final report locations.
- `decisions:bob-cli-releases-ride-a-daily-train`: additive contracts; no manual
  release.

Integration audit covered `7932d531` after epic creation and unrelated commits after the
first epic commit: `35522a4e` (cache envelope persistence), `a9941940` (named clock-pin
placeholders), `61887428` (snooze docs), and `994c0cf4` (card glossary docs). They
introduce no duplicate move planner or missed consumer. Keep cache reads separate from
authoritative guarded staged snapshots and preserve named-placeholder behavior. Before
final close, review any newer commits for additional overlap. This is direct master
work; the audited local HEAD and origin/master both were `125ba7fc`.

Follow-up triage is complete and recorded on bob-cli-sd.5.1. All four child notes were
reviewed; there were **zero PROPOSED FOLLOW-UP entries**. The lander used
`/sase_new_task` for a separately discovered repeated moving-close explanation in
`glossary:task-relation`: searches and the last-week sweep found no semantic duplicate
(bob-cli-ar covers duplicated title metadata; bob-cli-bu covers missing hide/rename
vocabulary). It was attached as `DISCOVERED ISSUE` to active parent epic bob-cli-sd,
whose phase bob-cli-sd.10 owns the memory work. No new task was created and no proposal
was otherwise declined. Carry that outcome into this epic's close note; do not repeat
the filing or move that parent's work into this repair.

## Verification

Run focused regressions first: capture moving-close CLI tests and unit commit tests,
completion estimates, dependent-move vectors, and representative existing merge and
transfer order/rollback tests. Confirm all six accepted invariants remain supported:
reconcile no-op, no transient unblock, dry-run equality/idempotence, BLOCKS/MOVED
accounting, MOVED as history only, and unchanged source outcome versus free close.

Run formatting and **`just check`** (normally `sase tool run check`) on the final code,
plus **`just docs-check`** after documentation changes. Do not run `just check-full`.
Use `/sase_monitor` if a verification command needs a handoff; its successor must finish
this tale's closeout. Do not end with an unobserved running subprocess. Treat a
check-full-only failure as a separate test-infrastructure issue, not remaining epic
work. Resolve any actual regression from this repair before closing.

## Final step: finish this epic and its parent phase

Do these actions in the same completed coding turn, after verification and before
`/sase_final`. They must **not** depend on this turn's commit SHA, a push, or its CI;
the host commits the final code after declaration. No land agent resumes this tale.

1. Reread `bob-cli-sd.5.1` and its four children, check every note against the final
   implementation, review newer drift, and inspect readiness of its linked plan
   `plan:202612/capture_moving_closes.md` through `sase artifact read`.
2. Run `sase bead epic-symbols bob-cli-sd.5.1`. Resolve every entry by wiring it,
   privatizing it, adding a justified non-test pragma, or deleting it according to
   Symvision policy; re-key only when a still-open later bead actually needs it. There
   were no entries at audit time. Run the same check for parent phase bob-cli-sd.5.
3. Close this epic normally:

   ```bash
   sase bead close bob-cli-sd.5.1 --note "<concrete verification of all four phases, cross-note ordering and rollback, final report positions, documentation, integration review, gate results, and recorded follow-up triage>"
   ```

   Replace the placeholder with actual results. If leftover symbols or unfinished named
   phases block closure, resolve them and retry; never use `--force` merely to succeed
   or to advance this successful nested landing.

4. Run `just symvision` if available (the audited justfile has no such recipe; record
   that fact if still absent). Use `/sase_repo` to open the plans sidecar before
   editing. Set `status: done` in `202612/capture_moving_closes.md`, using the PLAN
   location reported by `sase bead read` under that opened repository.
5. After the epic closes, run `sase bead read bob-cli-sd.5.1 -r "Need the parent link"`.
   Its parent is **phase bob-cli-sd.5**. Read that phase's current notes and verify this
   child completed its required composition, output, estimates, six invariants, and
   integration. Retire any remaining `sase bead epic-symbols bob-cli-sd.5` entries, then
   close only that phase normally:

   ```bash
   sase bead close bob-cli-sd.5 --note "<verified child completion and concrete capture/estimate/invariant/gate evidence>"
   ```

   Leave containing epic **bob-cli-sd** and its plan status to its waiting land agent.
   Do not force-close the phase or close any sibling. If a genuinely incomplete parent
   requirement remains, record its exact blocker and continue repairing within this
   capture scope; report any out-of-scope ambiguity without falsely closing it.

6. Finish through `/sase_final`, declaring every repository changed, including the plans
   sidecar, and report the actual closed bead IDs and verification results.
