---
tier: tale
title: Repair the Areas re-root CLI fixtures and finish its landing
goal:
  The areas CLI integration tests honor root.md, the navigation reference meets its
  budget, and bob-cli-t6.8.1 plus parent phase bob-cli-t6.8 close normally.
size: medium
proposed_by: bbugyi200.athena.bob-cli-t6.8.1.land
proposed_with: codex/gpt-6-astra
bead: bob-cli-t6.8.1
status: done
---

- **PARENT:**
  [202612/areas_reroot.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/areas_reroot.md)
- **BEAD:**
  [bob-cli-t6.8.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-t6/bob-cli-t6.8.1.md)
- **AGENTS:**
  - [bbugyi200.athena.bob-cli-t6.8.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t6.8.1.land.md)
- **COMMITS:**
  - [751dc49](https://github.com/bobs-org/bob-plugins/commit/751dc496255ebd63a8abaa77d032dde2e820d491)
    — docs(navigation): trim hotkey reference under word cap

# Finish and close the Areas re-root

Fix the two remaining defects in epic `bob-cli-t6.8.1`, verify them, and close that epic
and its parent phase `bob-cli-t6.8` in this implementation turn. This is one bounded
coding task, including closeout. There is no later land agent for this tale. Do not wait
for this work's commit SHA, push, or CI result before closing; the finalizer commits the
completed work after the turn.

## Context already verified

Read `sase bead read bob-cli-t6.8.1 -r "Need landing review and follow-up outcomes"` and
`sase artifact read plan:202612/areas_reroot.md "Need approved re-root scope"`. The
original plan is `202612/areas_reroot.md` in the plans repository; resolve its current
local PLAN path through the bead, not a hard-coded checkout path.

The lander reviewed the epic, every note on phases `.1`, `.2`, and `.3`, their actual
code, and governing decisions on bob-cli `9a592c469`, bob-plugins `b3d5b357`, and
chezmoi `8af73c66`. The implementation is in bob-cli `ad296c2ba`, host-probe repair
`e43c9a6c4`, approved memory `9a592c469`, bob-plugins `c30348e4`, and chezmoi
`8af73c66`. The plugin phase note's `13e52c5` was a pre-finalizer SHA; `c30348e4` is the
landed implementation.

The host gate passed on athena, apollo, and the Mac. The six live areas were re-parented
in vault commit `e8681995a`, and the root catalog was synced in `1925645c3`. Phase `.3`
notes record baseline parity for hues, Ready caps, capture targets, Stats, periods, and
props. The lander's fresh installed `bob areas list -f json` and `bob areas check` found
`root.md`, 18 areas, six top-level areas, five current catalogs, and zero findings. No
repeat vault migration is needed.

Integration review covered all non-epic bob-cli commits after `ad296c2ba`, the plugin
Gap Notes documentation commits after `c30348e4`, and Mac capture changes through
`73e49c0a`. There is no new area-sentinel logic in the Mac. RequestScope and the TTL
repair in `1157a309c` preserve the re-root's theme rules. The shared snapshot cache
already invalidates on executable BuildIdentity, so its unchanged namespace schema is
not an upgrade bug.

The lander ran the ten focused plugin suites named below: 152/153 passed; only the
unrelated synthetic editor CPU budget failed (13.30 ms versus 13 ms). Its unchanged-tree
isolated rerun passed 9/9. All re-root tests passed. `npm ci` resolved the previously
reported missing CodeMirror dependency. The remaining completion scope is the CLI
fixture repair and navigation docs.

## Governing decisions and boundaries

- `decisions:areas-hang-from-the-vault-root` and
  `decisions:vault-root-is-path-canonical`: the exact untyped `root.md` is the sentinel
  and catalog host; nested namesakes are ordinary notes. Keep the deliberately temporary
  legacy `[[area]]` parent warning and acceptance.
- `decisions:theme-hue-is-config-pin-exempt-area-hash`: only its top-level parent
  definition was superseded. Hue precedence and cache behavior stay intact.
- `decisions:cabinets-absorb-catalogs-at-render-time` and
  `decisions:tree-notes-walk-sibling-rings`: preserve stored catalog bytes, the root
  Areas cabinet, Top level ring, and real upward stop to `root.md`.
- `decisions:bank-hub-is-path-canonical-never-area`: keep bank hub semantics.
- `decisions:mac-capture-is-a-thin-client`: no Swift implementation is needed.
- `decisions:bob-cli-releases-ride-a-daily-train`: do not edit Cargo package versions or
  CHANGELOG.md. The original JSON break already has a `!` commit.
- `decisions:decision-rules-are-read-at-planning-time`: these rules govern the repair;
  the lander read the decision roster and records.

No memory changes are required. The original epic's two accepted memory choices were
implemented. Do not remove the compatibility train: ready task `bob-cli-tj` owns that
future work after a published release and host-currency confirmation.

## 1. Repair the areas CLI integration fixtures

In `tests/cli/areas.rs`, ordinary rooted fixtures still create `area.md` and
`parent: "[[area]]"`, although the new graph requires exact `root.md`. The epic note and
`bob-cli-t1.15.1` independently reported nine failures: bare list, JSON shape, clean
check, damaged check, sync dry run, five-host sync, damaged-host partial sync, reparent
sync, and nightly ordering.

Update `tree_vault`, `write_realistic_tree`, standalone rooted fixtures, expected JSON
root/stem/parent/catalog hosts, `SYNC_HOSTS`, catalog reads, diff headers, damaged-root
paths, and changed-file lists to the new contract. Preserve `type: "[[area]]"` and
genuine child-area parents. Keep rooted area/project section-order coverage. Preserve
the actual lexical path order: the root catalog and `root.md` changed-file entry now
sort after `love.md`, not before `cash.md`. Do not change production ordering merely to
keep old test indices.

Retain meaningful tests for atomic catalog commits, a byte-identical second sync,
dry-run writes nothing, a damaged host remains untouched while healthy hosts sync, and
nightly runs areas before projects. Add a CLI legacy-train case using untyped `root.md`,
legacy `area.md` with an old owned Areas region, and at least one `[[area]]`-parented
area: assert the soft warning, the catalog on `root.md`, and byte-for-byte preservation
of `area.md` through sync. Existing Rust unit tests already cover absent/nested root
identity; avoid duplicating all of them.

Inspect any newer relevant commits before editing. Keep fixes focused on the contract
mismatch; do not bulk-rewrite unrelated `[[area]]` type references or intentional legacy
fixtures elsewhere.

## 2. Restore the navigation reference budget

Use `/sase_repo` to open `bob-plugins` and read its AGENTS.md. Use the returned checkout
only. Read `docs.md` through `/sase_memory_read` before changing docs.

The owned source `docs/bob-navigation-hotkeys.md` is 6077 words under
`bob_docs.markdown.count_words`. Re-root commit `c30348e4` grew it from 6051 to 6077
despite the approved plan forbidding growth of an over-cap page. Condense it below the
6000-word reference cap while preserving all public headings/anchors and behavior,
especially Open vault root, the top-level area up-stop, the Top level label, and the
distinction between root and legacy type sentinels. Prefer local prose reduction; no
information-architecture move or new page is needed. Edit the plugin source, never its
mounted copy in bob-cli.

Existing task `bob-cli-rs` requests a broader 300-word headroom improvement. It has been
corroborated. This tale need not take that broader scope; leave the task open unless its
actual acceptance criteria have been met.

After plugin changes run its required generation/build checks and `npm run docs:check`;
run `bob plugins sync` as its AGENTS requires even for documentation-only changes.
Follow the documented protected-deploy workflow if sync refuses; do not force it. No
plugin source/version change is expected.

## 3. Verify the integrated result

Run focused `cargo test --test cli areas::` and the relevant areas unit tests. Run the
normal file-change gate `just check`. Never run `just check-full`. For documentation run
`just docs-gen` and `just docs-check` from bob-cli, plus the plugin checks required
above. Preserve intentional generated changes.

Known unrelated baseline: `bob-cli-tf` owns three `collapsible_if` errors at
`capture_language/clip_placement.rs` and `capture/pomodoro_close.rs` that stop
`just check` before tests. The original epic explicitly allows unchanged, independently
established baseline failures to be recorded without repairing them. If these remain,
record the exact result and run `cargo test --workspace --no-fail-fast` separately so
the CLI repairs are still verified. Do not report a complete green gate when it stopped
at clippy. Any new re-root failure is this tale's work and must be fixed before
closeout. A `just check` pass versus a `check-full` failure would be a
test-infrastructure bug, never remaining epic scope; do not invoke the latter to
investigate.

The lander's focused plugin suites were `test-ledger-tools-areas-data.cjs`,
`test-ledger-tools-areas-catalog.cjs`, `test-ledger-tools-root-card.cjs`,
`test-ledger-tools-cabinet-host-catalogs.cjs`, `test-ledger-tools-home-card-model.cjs`,
`test-ledger-tools-nav-groups-tree.cjs`, `test-ledger-tools-tree-walk-rail.cjs`,
`test-ledger-tools-pomodoro-themes.cjs`, plus the reported daily-context and editor CPU
suites. No JavaScript changes are expected, so repeating functional acceptance or
real-Obsidian screenshots is unnecessary unless the repair uncovers a behavior problem.

For long checks use `/sase_monitor` and preserve these closeout instructions in the
continuation; wait for staging to exit, then finish through `/sase_final`. Do not order
closeout after this tale's own commit, push, or CI run.

## 4. Finish this landing in the coding turn

The lander completed all proposal triage and recorded every outcome on `bob-cli-t6.8.1`.
Include those outcomes in the close note:

- Phase `.1` #2, `.2` #1, `.3` #5: four of five documentation overages resolved through
  intervening commits (counts 5967 configuration, 5980 JSON outputs, 5997 vault format,
  5994 ledger tools). Navigation remains epic repair here; broader headroom was
  corroborated on `bob-cli-rs`.
- Phase `.1` #3: installer timing flake corroborated on `bob-cli-rf`; the lander's
  isolated run passed without edits.
- Phase `.1` #4: TTL rewrite failure fixed by `1157a309c` / `bob-cli-t1.15.1`; no
  duplicate task.
- Phase `.1` #5: t1 clippy sites fixed by that same repair; remaining clip sites are
  already `bob-cli-tf`. No vague duplicate clippy task.
- Phase `.2` #2: missing dependencies resolved by `npm ci`, no product task. The
  resulting CPU-budget flake was routed to active editor epic `bob-cli-s9.15.1`, whose
  phase `.8` introduced the budget.
- Phase `.3` #4: ready task `bob-cli-tj` owns compatibility retirement.
- Phase `.3` #6: unresolved memory links corroborated on `bob-cli-ga`.
- Phase `.3` #7: no host was excused, so no host-update follow-up was needed.

Then complete this exact sequence:

1. Re-read `bob-cli-t6.8.1` and its three children for any new notes. Recheck
   post-review drift relevant to the root graph/navigation. Confirm the two repairs
   above and all original child requirements are satisfied. Keep the successful
   live-vault result and phase `.3` rollout evidence in the note.
2. Run `sase bead epic-symbols bob-cli-t6.8.1`. Resolve every entry by wiring,
   privatizing, adding a legitimate non-test pragma, or deleting per Symvision policy.
   Re-key only when a still-open later bead really needs it. There were none at review
   time; do not assume that remains true.
3. Close normally:
   `sase bead close bob-cli-t6.8.1 --note "<source/commit review, drift integration, fixture and docs repairs, verification results, and every triage outcome>"`.
   If symbols remain, fix them and retry. If descendants are unfinished, finish or
   reopen them deliberately. Never use `--force` merely to pass, and never force a
   successful nested landing.
4. Run `just symvision` if the recipe is available, and resolve failures. At review time
   this repository had no such recipe; record that fact if still true. Set
   `status: done` in the frontmatter of the original epic's `202612/areas_reroot.md`
   PLAN file. Open the plans repo with `/sase_repo` before editing; consume its artifact
   through `sase artifact read`.
5. Inspect `sase bead read bob-cli-t6.8.1 -r "Need the parent link"`. Its direct parent
   is phase **`bob-cli-t6.8`**, whose scope is to propose and implement the approved
   Areas re-root. Read that phase, verify this now-closed child epic delivered its
   scope, check its epic symbols, and close it normally with
   `sase bead close bob-cli-t6.8 --note "Verified approved Areas re-root through bob-cli-t6.8.1, including its final CLI and documentation repairs and recorded rollout parity."`.
   Leave containing epic **`bob-cli-t6`** and its plan status to its waiting land agent.
   If the parent has new incomplete work, record that blocker on the parent and stop
   there; never force it closed.
6. Finish through `/sase_final`, declaring every changed repository for commit. The
   user-facing result must distinguish complete checks from any documented unchanged
   baseline failure and state which beads actually closed.
