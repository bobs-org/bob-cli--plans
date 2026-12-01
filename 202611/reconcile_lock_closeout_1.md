---
tier: tale
size: medium
title: Complete reconcile snapshot and retry correctness and land the lock epic
goal:
  Reconcile preserves complete snapshot semantics, bounded retries, and visible lock
  diagnostics, then bob-cli-s9.11.1 and parent phase bob-cli-s9.11 close normally.
proposed_by: bbugyi200.athena.bob-cli-s9.11.1.land
proposed_with: codex/gpt-6-astra
bead: bob-cli-s9.11.1
status: done
---

- **PARENT:**
  [202611/reconcile_lock.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/reconcile_lock.md)
- **BEAD:**
  [bob-cli-s9.11.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-s9/bob-cli-s9.11.1.md)
- **AGENTS:**
  - [bbugyi200.athena.bob-cli-s9.11.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.11.1.land.md)
- **COMMITS:**
  - [883e4d5](https://github.com/bobs-org/bob-cli/commit/883e4d53166273515ace48d4c75d625bf1a32a4d)
    — fix(reconcile): freeze snapshot membership and restore retry wait diagnostics

# Finish reconcile snapshot and retry correctness, then land bob-cli-s9.11.1

## Ownership and scope

This is the remaining work from the landing audit of **bob-cli-s9.11.1**,
`plan:202611/reconcile_lock.md`, rechecked at bob-cli master **9ce353b8**. Its four
phase beads are closed. This tale has one coding agent and no separate land agent: **the
coder must finish the epic landing and close its parent phase bob-cli-s9.11 in this same
workstream**. Do not create another epic for these bounded repairs.

The original plan's lock API, unlocked planning/quiet wait, guarded apply, additive
JSON/tick summary, documentation, and athena measurements are already implemented. Do
not redo them. Repair the specific gaps below and their regression coverage. No plugin,
Mac, deployment, release, CLI-option, or memory changes are required. The accepted
parent decisions remain `sync_interval = s60` and `walk_marks_lazy = yes`; neither needs
implementation here.

## Audit evidence and integration already reviewed

The lander read the epic, every child and every note, both governing plans, and the
source/diffs of **b0df92e7** (guard), **ef21a372** (snapshots), **38efd17d** (lock
window/retries), and **94dcc0dc** (acceptance). The existing source confirms the lock is
acquired after planning/quiet waiting, live no-ops reach preflight, staging retains
repeat validation and terminal partial-apply behavior, and budget enrichment happens
after guard release. Versions and CHANGELOG.md were untouched.

Concurrent commits were reviewed from epic creation, including 84f1793a, c68e4970,
dbe9d0c7, f8781f64, 3906f7d2, e5cffa40, ba7339f2, aeb79b84, e726d467, aad4cf3b, and
a5493a3a. There is no PR/base split: master and origin/master matched 94dcc0dc. The
vault-sync precheck still falls through to the shared guard; the lane-index optimization
is already used by post-release budget enrichment; unrelated list scans do not belong in
reconcile's snapshot; new long-form relation config already goes through the captured
parser; MOVED is already in the shared managed-line recognizer and reconcile tests.
Preserve these integrations. In particular, do **not** make resolver visibility equal to
the narrower Tasks scan just because f8781f64 standardized Tasks exclusions. Check
commits after 9ce353b8 for relevant drift before closing.

The acceptance phase's note records passing `just check`, docs generation/checks, and
20-sample release benchmarks on athena (36a3ef60 vs 38efd17d): held-time median/p95 fell
from 90.8/123.2 to 52.1/77.6 ms for writes, 43.8/57.5 to 4.3/4.3 ms for no-ops, and
2077/2102 to 66.8/76.2 ms for structural writes. Preserve the distinction between
external lock measurements and JSON timings. Those are predecessor measurements, not a
fresh gate on this tale's changes.

No child contains a `PROPOSED FOLLOW-UP:` entry. Follow-up triage is completed in the
epic landing note: the alias-timing comparison flake was fixed in 94dcc0dc; the two
other unnamed library flakes cannot be identified from the acceptance note or saved
chat. Same-type/all-type searches, the last-week task sweep, active-epic inspection, and
reads of possible matches bob-cli-3t and bob-cli-hr did not establish a duplicate or a
distinct actionable issue. No task or +1 was invented. All confirmed defects below are
this epic's own remaining work, not backlog tasks.

## Current landing re-audit

The renewed landing read the epic's three earlier notes and every child note and
confirmed the defects below still exist at **9ce353b8**. The earlier closeout proposal
has no pending or approved run in `sase plan list`; its archive is classified as
inferred rejected, which is pipeline state, not evidence of reviewer feedback. This
proposal refreshes the same bounded remaining work; do not start a second competing
repair.

The additional commits after the first audit are 26388abd, 1f5a298e, 392d62ed, 2013dbfd,
f44863a0, 07e03f79, 8f14d096, f5d2b765, a0fa1463, 0eef6055, and 9ce353b8. These add
capture/Gap Time/stats behavior and documentation. They leave the lock, reconcile,
guarded-write, home/theme resolver, and tick seams unchanged. Current master and
origin/master both point to 9ce353b8. No new conflicting integration requires an edit;
retain the shared lock in capture's writers and the current shared parsers.

Fresh isolated Rust probes extracted the current `retry_live_loop` and `poll_lock`
functions with fake surrounding types/time, compiled successfully, and confirmed:
initial `unstable_read` with a ten-second budget gives `plans=1, succeeded=false`; an
immediate uncontended acquisition with ten milliseconds of injected probe elapsed time
gives `waited_ms=10, probes=1`. These demonstrate specific control-flow/accounting bugs;
they are not a cargo-suite or `just check` pass. No source was edited by the lander.

Follow-up triage was refreshed with `/sase_new_task`, same-type/all-type searches,
last-week sweeps, active epic scope inspection, and reads of bob-cli-3t and bob-cli-hr.
There are still no child `PROPOSED FOLLOW-UP:` entries. The alias-JSON timing comparison
was fixed; unnamed benchmark-load failures do not justify a new task or speculative
corroboration. These outcomes are recorded on bob-cli-s9.11.1; copy them into its close
note. The repair defects are epic work. No `--epic-symbol` entry currently exists for
this epic, and the current justfile has no `symvision` recipe.

## Governing decisions

The lander read the decisions roster and these records. Preserve their supersessions:

- `decisions:task-lanes-are-sticky`, `decisions:task-status-is-derived`,
  `decisions:today-is-read-from-the-ledger`: preserve sticky lanes and derived
  Blocked/Today; never persist derived judgments across invocations.
- `decisions:task-deps-are-depends-on-links`, `decisions:projects-block-from-prj-line`,
  `decisions:subprojects-inherit-project-blocking`: preserve dependency projection,
  inheritance, and blocked-link consumption.
- `decisions:open-pomodoro-names-follow-task-links`: preserve exact and ambiguous
  lookups and agreement guards; repair names, not task types or link locations.
- `decisions:ended-off-clock-events-settle`,
  `decisions:off-clock-follows-tag-then-note-default`,
  `decisions:off-clock-note-defaults-filter-by-task-type`: the captured resolver must
  preserve inherited clock/type behavior and frozen history.
- `decisions:theme-prefs-live-in-per-host-journal`: reuse the existing journal parser,
  fold ordering, and bounded warnings.
- `decisions:bob-cli-releases-ride-a-daily-train`: no version or changelog edits;
  preserve the additive JSON contract.
- `decisions:decision-rules-are-read-at-planning-time`: consult additional governing
  decisions before any scope expansion. No memory edits are authorized by this tale.

## 1. Complete the captured resolver and archive read set

The current `SnapshotHomeSource::from_files` in
`src/native/task_status_hooks/snapshot_inputs.rs` derives both exact membership and
basename candidates from task `files` plus selectively admitted relation archives.
Settle and coalesce even pass an empty archive slice. This differs from the replaced
`DiskHomeSource`/`VaultLinkResolver`: exact supported paths can be outside the task
scan, and basename fallback includes non-hidden Markdown beneath `done/` and other
directories excluded from task scanning. A second same-basename note there can change a
formerly unique answer to ambiguous; an excluded ancestor can change inherited
clock/type decisions. The original plan explicitly required distinct inventories.

Also, `load_relation_archives` scans `done/`, but `write_plan_and_session` validates
only `markdown_files(vault)` plus journal membership. `markdown_files` excludes the
archive tree. Adding a new archived relation/mention source while reconcile waits
therefore evades membership validation. `load_archive_file`'s early `is_file` return
does not record a missing explicit target. Archive/reference/dependency loaders can
capture the same path again and parse the later bytes while `push_unique_input` retains
the first preimage. These are gaps in the snapshot transaction, not permission to weaken
existing writer safeguards.

Use one reconcile-local captured input store with stable identity/bytes and explicit
inventories, reusing `InputSnapshot`, `snapshot_for_path`, and `NoteIndex`:

1. Keep task-write eligibility unchanged. Capture the separate resolver basename
   inventory with the live resolver's exclusions, plus the supported exact-path and
   ancestor lookups actually consumed. Include missing lookup snapshots. Keep the
   existing symlink/outside-vault refusal rules; never use a live disk fallback while
   interpreting a captured plan.
2. Feed settle, coalesce, and agreement from that common captured source. Keep staged
   task post-images separate from immutable preimages. Do not depend on the relation
   prefilter to supply every task/ancestor needed by the home/type resolver.
3. Record the complete archive scan membership, even archives excluded by a byte
   prefilter, and validate it under the lock along with resolver and journal
   inventories. Add/remove/rename, a new ambiguity, a missing target appearing, and an
   absent directory acquiring a relevant member must invalidate no-op and write plans
   alike. Handle scan/read failures conservatively rather than validating an
   accidentally empty inventory.
4. Reuse an already captured path's exact bytes in every archive/reference/dependency
   consumer; otherwise explicitly reject an inconsistent recapture before any writes. Do
   not parse one version and validate another. Remove the absent-config branch's
   filesystem read of `/definitely/missing/bob-cli-test-config.yml`; build defaults
   purely. Preserve invalid-config and journal warning behavior, including whole-file
   relation parse warnings currently filtered out by `starts_with` checks in sync. Keep
   capture failures distinct from an actually absent config: unstable bytes should reach
   the retry controller, while an unreadable existing input must not silently become a
   validated missing input.

Add differential tests against `DiskHomeSource` on fixed fixtures: archived/excluded
exact paths, inherited off-clock/type ancestors, and basename ambiguity caused by a note
outside task-write eligibility. Add real pending-plan/apply tests that mutate an archive
relation source, an ancestor/config/settings input, a missing target, or an inventory
after planning and assert zero stale writes, including a no-op case. Exercise repeated
access to one captured archive across consumers; assert the same bytes are consumed and
changed preimages are rejected. Preserve ordinary task/project and journal semantics
with the existing focused suites.

## 2. Restore the retry policy and correct timing accounting

`retry_live_loop` in `task_status_hooks/retry.rs` uses
`plan().map_err(|error| error.with_lock(timings))?` at the initial call and every
replan. Thus even an allowlisted `unstable_read` ends the invocation immediately. An
isolated Rust probe compiled the exact production function with fake planning and
logging dependencies: with a 10-second budget and a planner that fails once with
`unstable_read` then succeeds, it printed `plan_calls=1, succeeded=false`.

Route planning and apply errors through the same allowlist/budget/backoff decision.
Preserve the initial attempt at zero budget, 2/4/8/16/30-second jitter ceilings, full
backoff for non-lock retryables, the pending-plan polling path, and terminal partial
application. Retain cumulative timings when a later replan fails. Maintain the
documented replan after an expired contention window; do not replan per probe. Since
`apply_pending_live` can spend time on quiet preparation before it begins a poll,
compute its remaining polling allowance at acquisition time against the window and
overall budget, not a stale duration calculated before preparation. An active guarded
apply may finish after the budget; starting extra waiting must remain bounded.

`ob::poll_lock` currently counts elapsed time between entry and immediate success as
contention waiting. A source-extracted fake-clock probe with an uncontended first probe
and 10 ms between clock reads printed `waited_ms=10, probes=1`, violating documented
zero wait. Make a first successful probe report zero contention wait even if the thread
was descheduled. In sync, account hold time **after** dropping/releasing the guard so
metadata cleanup/unlock is included; continue to exclude budget enrichment.

Test the production retry controller with initial and subsequent planning failures,
mixed planning/lock/apply reasons, zero/short/overflow-safe large budgets, no replay
after partial application, and cumulative metrics on terminal errors. Use injected time
for uncontended probe latency and quiet-preparation budget consumption. Keep the
existing CLI one-document JSON and dry-run-zero tests.

## 3. Connect owner diagnostics to production waiters

Owner records and bounded event callbacks exist, but `apply_pending_live` and Gmail's
`acquire_vault_lock` explicitly discard `LockWaitEvent::Contended(_)`.
`acquire_lock_waiting` discards the record while invoking a generic first-wait callback.
Only fail-fast `report_lock` displays `LockOwnerDiagnostic::summary()`. This does not
meet parent phase bob-cli-s9.11's requirement that waiters report the owner/held-for
time.

Provide a shared bounded diagnostic rendering/reporting seam and wire the existing
waiting entry points, reconcile, and Gmail to it. Preserve quiet APIs and exit codes;
diagnostics must go to stderr in JSON mode and never include capture text or arbitrary
argument values. Emit first contention and meaningful owner changes, plus a bounded
terminal outcome, not a line per 150 ms probe. Preserve OS-lock authority, same-host
liveness checks, malformed/empty/future metadata tolerance, fixed-writer budgets, and
Gmail's shared budget. Test that the production waiter surfaces valid owner/held-for
information, suppresses repeated same-owner notices, and leaves stdout as one JSON
document. Keep tick compatible with old JSON lacking lock metrics.

## 4. Verify the repaired contract and current integration

Run focused library/CLI coverage for `ob`, task_status_hooks, guarded writes,
pomodoro_homes/themes, Gmail shared lock budgeting, and tick adapters. Include an
orchestration test proving a second writer can acquire during planning, cannot acquire
during validation/staging/application, and can acquire before report enrichment. Reuse
narrow test hooks rather than timing-sensitive sleeps. Existing staging races and
recovery/partial-apply tests must continue to pass.

Run `cargo fmt --all`, then **`just check`**. Do **not** run `just check-full`. If
documentation/help changes are needed, first read `docs.md` via `sase_memory_read`, then
use the documented generation/check commands. No blanket benchmark rerun is needed for
retry/reporting edits. If completing the resolver/archive inventory materially expands
lock-held validation, compare a representative isolated fixture with the original
placement as prescribed by the approved epic plan, label the candidate as base SHA plus
working-tree changes, and retain fixture/sample details; never benchmark live writes
against the real vault. Do not weaken validation to make the timings look better.

Use `sase_monitor` for long gates and carry this tale's closeout instructions through
the continuation. Recheck relevant commits since 9ce353b8 and record any integration
edits. New unrelated failures must follow `sase_new_task`; failures caused by this work
must be repaired here. A passing `just check` with a `just check-full` failure reported
elsewhere is test infrastructure work, not a new epic requirement.

## 5. Finish this epic's landing and close only its parent phase

This is the tale's final step and belongs to its coder. Do it after successful local
verification, **before the host creates this work's commit**. Do not wait for this
work's own SHA, push, or CI run, and do not leave the close to another land agent.

1. Read `bob-cli-s9.11.1` and every descendant/linked plan again, including any
   descendant this tale acquired. Resolve every newly recorded note and readiness
   blocker. If the host created a separate descendant bead for this tale, close that
   completed bead normally before closing its epic. Copy the lander's follow-up triage
   outcomes above into the final close note along with this tale's verification.
2. Run `sase bead epic-symbols bob-cli-s9.11.1`. For every entry, wire up, privatize,
   add a justified non-test pragma, or delete the symbol per Symvision policy; re-key
   only when a still-open later bead actually owns the exemption. The lander's initial
   audit found no entries, and the current justfile has no symvision recipe, but inspect
   again rather than assuming that remains true.
3. Close normally with
   `sase bead close bob-cli-s9.11.1 --note "<specific source, race/retry/diagnostic verification, passing gates, drift review, and follow-up outcomes>"`.
   If symbols or unfinished phases reject the close, fix them and retry. Never use
   `--force` to make a successful nested landing advance. Cancellation or supersession
   is allowed only as a deliberate justified outcome with the required `--reason` and
   non-done resolution, not as a shortcut around incomplete work.
4. Run `just symvision` if available after the close; if the recipe remains absent,
   record that fact and the clean epic-symbol result. Use `sase_repo` to open the plans
   sidecar before editing. Set `status: done` in **202611/reconcile_lock.md**, the plan
   resolved from `plan:202611/reconcile_lock.md` by the bead's PLAN link. Use the opened
   repository's printed path, not a path from another invocation.
5. Run `sase bead read bob-cli-s9.11.1 -r "Need the parent link"`. Its parent is **phase
   bob-cli-s9.11**, whose required behavior is owner/held-time diagnostics, complete
   snapshots planned outside the lock and validated inside it, and responsive bounded
   polling. Read that phase, verify these repairs complete its scope, and run
   `sase bead epic-symbols bob-cli-s9.11`, resolving/re-keying any entries before
   closing it normally with
   `sase bead close bob-cli-s9.11 --note "<what was verified in child epic bob-cli-s9.11.1, including gates and remaining-work fixes>"`.
   Leave **bob-cli-s9** and its plan open for its already-waiting land agent; do not
   mark `202611/bob_obsidian_mac_latency.md` done. If the parent link or its readiness
   has become ambiguous, leave that parent open and record the concrete blocker.
6. Finish through `sase_final`, declaring all changed repositories, including the plans
   sidecar. Mark this repair tale's archived plan done when its full scope is complete
   as well. The host commits after the turn; no close step depends on that SHA.
