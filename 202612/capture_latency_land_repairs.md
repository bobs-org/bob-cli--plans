---
tier: epic
title: Finish the capture-latency epic — repair its regressions and take the Mac acceptance
goal: Every regression the capture-latency epic (bob-cli-t1) introduced is fixed.
  bob-cli's clippy gate and lib tests no longer fail on t1 code, and the request caches
  stop leaking outside a capture batch. bob-mac-capture master builds and passes CI
  with the snapshot-store tests t1.13 owed, and a cancelled parse can no longer wedge
  its lane. The Mac p95 acceptance that t1.14 skipped is measured and recorded.
parent_bead: bob-cli-t1
decisions:
  latency_record_evidence:
    ask: Should mac-accept correct the latency decision record's evidence (SHA typo,
      owed-Mac sentence)?
    memory:
    - decisions:capture-keystrokes-have-latency-budgets
    corrects: 'Open: Mac post-change re-run and the in-app signpost report (Mac unreachable
      during accept) — owed, tracked on bead `bob-cli-t1.14`.'
    default: true
    answer: true
phases:
- id: bob-repair
  title: Fix t1's clippy sites, cache-sweep regressions, and the request-cache leak
  depends_on: []
  size: medium
  description: 'bob-repair: in bob-cli, fix the five clippy-gate errors t1.4/t1.6
    introduced, the two cache-sweep tests t1.4 broke, and the per-thread request caches
    t1.5 added. Those caches outlive the capture batch and break prose extract/inline.
    Keep every t1 counter guard and byte-identity test green.'
- id: mac-repair
  title: Make bob-mac-capture master build, finish t1.13's tests, and stop the lane-turn
    leak
  depends_on: []
  size: medium
  description: 'mac-repair: in bob-mac-capture, fix the t1.13 build break at CapturePanelModel.swift:13671,
    audit t1.13 against its plan and add its owed tests. Release the lane turn when
    a request is cancelled right after it gets its turn (the t1.9 hang), then get
    exact-SHA macOS CI green.'
- id: mac-accept
  title: Measure the Mac acceptance and record it in the runbook and decision record
  depends_on:
  - bob-repair
  - mac-repair
  size: medium
  description: 'mac-accept: run bench_capture on the Mac against the landed bob-cli
    master. Ask Bryan to install the exact-SHA app and type the scripted drafts, then
    run capture-perf-report. Record the Mac p95s in capture-performance.md and correct
    the latency decision record''s evidence.'
proposed_by: bbugyi200.athena.bob-cli-t1.land
proposed_with: claude/opus
decided_by: auto
create_time: 2026-12-03 03:54:26
status: done
bead_id: bob-cli-t1.15
---

- **PROMPT:** [prompts/202612/capture_latency_land_repairs.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/capture_latency_land_repairs.md)
- **PARENT:** [202612/capture_panel_latency.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_panel_latency.md)
- **BEAD:** [bob-cli-t1.15](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-t1/bob-cli-t1.15.md)

# Plan: Finish the capture-latency epic — repair its regressions and take the Mac acceptance

## Context

Epic `bob-cli-t1` (`plan:202612/capture_panel_latency.md`, research
`research:202612/capture_panel_latency/capture_panel_latency.md`) closed all 14 phases.
The land audit then found work that the phases reported complete but that is broken or
missing. This child epic finishes it. Its `parent_bead` link lets its land agent resume
the `bob-cli-t1` landing afterwards. Do not close `bob-cli-t1`, run its symvision pass,
or edit `plan:202612/capture_panel_latency.md` from any phase here.

Audit state (bob-cli `5498b5f0`, bob-mac-capture `5b326c4f`):

1. **bob-cli `just lint` fails on t1 code.**
   - `clippy::collapsible_if` at `src/native/capture_drawers.rs:491` and `:648`, and at
     `src/native/relation_labels/scan.rs:224` and `:490` (from `cbf6980a`, t1.4).
   - `clippy::items_after_test_module` at `src/native/capture_complete/cli.rs:584` (from
     `c8974a5f`, t1.6).

   The other failing sites belong elsewhere:
   - `src/native/capture_language/clip_placement.rs:489` and
     `src/native/capture/pomodoro_close.rs:368`/`:385` are owned by task `bob-cli-tf`;
   - the `env.rs`/`ob.rs` sites are owned by `bob-cli-sb`.

   Do not fix those here.

2. **Four bob-cli lib tests fail because of t1.**
   - `native::pomodoro_themes::tests::unchanged_ttl_sweep_does_not_rewrite_theme_cache_views`
     (t1.4's own guard): the cache view write counts are `[3,3,3]` vs `[2,2,2]`, so an
     unchanged sweep still rewrites `catalog-v1.json`, `completion-v1-*.json`, and
     `known-keys-v1.json`.
   - `native::relation_labels::tests::catalog_scan_prunes_vanished_vaults_and_sweeps_orphan_files`
     panics with "vanished cache is primed". After t1.4's write-on-change, a cold
     `Catalog::load` of a vault with no notes never writes its cache file.
   - `native::prose::convert::inline::tests::extract_then_inline_preserves_eligible_sections`
     and
     `native::prose::relocate::tests::relocation_round_trip_keeps_shortest_fragments_and_path_forms`
     fail with `InlineRefusal stub-missing` at `areas/owner.md`. **Root cause, confirmed
     by experiment:** t1.5 (`4bba3521`) added the thread-local `REQUEST_RESOLVER_INDEX`
     in `src/native/vault_links.rs`. `VaultLinkResolver::shared_or_build_index` stores
     the first index it builds on a thread and reuses it until
     `capture/request_context.rs::clear()` runs, which happens only at the start of a
     capture batch. So outside capture, any write followed by a resolve on the same
     thread sees a stale index. Disabling the `shared_resolver_index` lookup makes both
     prose tests pass. `REQUEST_SETTINGS_CACHE`
     (`src/native/task_status_hooks/settings.rs`) and `REQUEST_CATALOG_CACHE`
     (`src/native/pomodoro_themes/mod.rs`) follow the same unscoped pattern. They can
     also serve stale settings or a stale theme catalog after a write, including after a
     real (non-dry-run) capture commit on the same thread.

   Three other lib failures are **not** t1's, so leave them alone:
   - `catalog::tests::public_leaves_are_entries_or_excluded`,
     `completion::kinds::tests::every_value_arg_has_a_decision`, and
     `runner::tests::every_native_command_is_on_exactly_one_canonical_path` (Gap Notes
     `gaps` commands, epic `bob-cli-t2`);
   - the pandoc `meet_route` tests (`bob-cli-sy`).

3. **bob-mac-capture master is red.**
   - `5b326c4f` (t1.13) fails Build in exact-SHA run 47063060923:
     `CapturePanelModel.swift:13671: argument 'omittedClosedTasks' must precede argument 'preservingBudget'`.
     The closed-history merge passes `preservingBudget`/`preservingSelection` before
     `omittedClosedTasks`/`closedHistoryLoaded`.
   - t1.13 closed without any macOS build or test.
   - Its commit adds no tests, though its plan required them (see `mac-repair`).
4. **The t1.9 lane-turn leak is a real wedge, not just a flake.**
   `CaptureCoreTests.BobProcessClientTests.testCancelledTaskBeforeStartDoesNotBlockTheLane`
   hung CI run 46987643301 until the 20-minute watchdog killed it (1 of 6 runs).

   In `Sources/CaptureCore/BobProcessClient.swift`, `run(...)` does:
   - `try await waitForLaneTurn(...)`;
   - then `try Task.checkCancellation()`;
   - and only then registers `defer { finishLaneTurn(...) }`.

   If the task is cancelled after `enqueueLaneTurn` grants the turn
   (`inFlight = requestID` plus `resumeSuccess()`), `cancelLaneTurn` clears only
   `pending`, and `checkCancellation` throws before the `defer` exists. The lane's
   `inFlight` then never clears, and every later request on that lane waits forever. In
   the app, a parse cancelled at that instant would wedge the parse lane.

5. **The Mac acceptance was never taken.**
   - t1.14 measured athena floors only (the Mac was unreachable) and closed.
   - It owes the Mac bench re-run and the in-app signpost report, which its notes record
     as PROPOSED FOLLOW-UPs.
   - The plan says athena floors never substitute for Mac acceptance.
   - The decision record `decisions:capture-keystrokes-have-latency-budgets` says the
     Mac acceptance is "owed, tracked on bead `bob-cli-t1.14`" (a closed bead) and cites
     a nonexistent commit `f895e94f` (the real t1.8 commit is `f895e94e`).

Already settled by the `bob-cli-t1` land agent — do not redo:

- **Follow-up triage:**
  - created `bob-cli-tg` (warm `capture-session`, the session-gate verdict) and
    `bob-cli-th` (macos-ci-check run discovery);
  - closed `bob-cli-sl` and `bob-cli-bo` as resolved;
  - noted `bob-cli-jg` as partly resolved.
- **Drift review:** the concurrent Gap Notes, vault-root, clip, and Go To commits need
  no integration changes. Gap Note offers skip `--dry-run`, and the vault-root identity
  is lexical.

## Governing decisions

- `decisions:capture-keystrokes-have-latency-budgets`:
  - every change states its lane cost;
  - counter guards, never wall-clock bounds;
  - caches patched, never deleted;
  - latest-wins lanes;
  - stale visuals never authorize a write.
- `decisions:mac-capture-is-a-thin-client`: no Swift grammar; JSON stays additive; the
  older-bob fallback is preserved.
- `decisions:similar-tasks-are-a-settled-heads-up`: `capture-related` keeps its 50 ms
  Mac gate; misses are recorded, not redefined.
- `decisions:hidden-walk-marks-refresh-on-show`: the snapshot stores mark dirty while
  hidden.
- `decisions:bob-cli-releases-ride-a-daily-train`: never edit `Cargo.toml` versions or
  `CHANGELOG.md`.
- `decisions:decision-rules-are-read-at-planning-time`: the latency record stays an
  on-demand decisions strand, never `type: core`.

## Rules for every phase

- **Phase workers create no beads.** Write `PROPOSED FOLLOW-UP:` notes on your own phase
  bead.
- **Guards are counters or structural assertions.** No absolute wall-clock bound.
- **bob-cli verification is `just check`.**
  - Do not run `just check-full`.
  - `just check` stays red on the non-t1 sites and tests listed in Context items 1–2.
    Report exactly those, nothing more.
- **Mac phases follow bob-mac-capture's `AGENTS.md`:**
  - run `just portable-check`;
  - use a scratch rsync copy on `mac` for `bundle.sh` and `just typecheck-tests` when it
    is reachable, and never use Bryan's checkout or `just install`;
  - run `Scripts/macos-ci-check` before landing;
  - after every push, watch the exact-SHA macOS run to green with `/sase_monitor`;
  - format only the lines you change;
  - in tests, never await an untimed continuation.

## Phase details

### bob-repair — t1's bob-cli regressions (bob-cli)

- **Clippy.** Collapse the four `collapsible_if` sites into let-chains, and move the
  item(s) after `mod tests` in `capture_complete/cli.rs` above the test module (for
  example, `bob_dir_from_matches`). After this, `just lint` must report only the
  `bob-cli-tf`/`bob-cli-sb` sites.
- **Scope the request caches.**
  - Replace the unscoped thread-locals with an explicit request scope. For example, a
    `RequestScope` RAII guard in `capture/request_context.rs`: `plan_capture_batch`
    holds it for exactly one batch, and it clears all three slots on entry and on drop.
  - `shared_resolver_index`, the request settings cache, and the request catalog cache
    may serve or store only while a scope is active on the thread. Outside a scope,
    `VaultLinkResolver`, `note_tasks`/Tasks settings reads, and theme `Catalog` loads
    behave exactly as before `4bba3521`: build per caller, store nothing.
  - Nested or re-entrant batches must not clear an outer scope's facts mid-batch. Decide
    that explicitly and test it.
  - Keep the t1.5 guards in `src/native/capture/tests/preview_context.rs` green (≤ 1
    settings read, theme catalog load, and resolver index build per dry-run).
  - Add regression tests:
    - outside a scope, build a resolver, write a new note, then resolve it with a new
      `VaultLinkResolver` on the same thread: it is found;
    - a resolver built after a finished capture batch does not reuse that batch's index;
    - the same two checks for the settings and catalog caches where they are observable.
  - Both prose tests must pass.
- **Theme sweep (t1.4).** Make an unchanged TTL sweep write none of `catalog-v1.json`,
  `completion-v1-*.json`, and `known-keys-v1.json`, per t1.4's plan ("`cache_dirty` must
  not start `true`"). Find which `load_records` path still writes, and fix the code, not
  the test's expectation. Check whether the t1.5 request catalog cache interacts with
  it.
- **Relation-label cold write (t1.4).** A load with no existing cache file is a cold
  build and must persist its cache, even for a vault with zero notes. Only a sweep of an
  existing, unchanged cache skips the write.
  `catalog_scan_prunes_vanished_vaults_and_sweeps_orphan_files` must pass unchanged.
  Check `capture_drawers.rs` for the same "missing file counts as clean" pattern and fix
  it there too if present. Keep the write-on-change guards (`DRAWER_CACHE_WRITE_COUNTS`,
  `CACHE_WRITE_COUNTS`) green.
- **Lane cost.**
  - Run a release-build A/B with `scripts/dev/bench_capture` on athena
    (`BOB_DIR=~/bob`): pre-fix master versus the fixed build, on `dry-run-*`, `parse-*`,
    `parse-after-commit`, `complete-hash`, `complete-eq`, and the `&`/`~` lanes.
  - Payload bytes must stay identical and no p95 may regress by more than 20%.
  - Record the numbers in a phase bead note.
- **Verify.**
  - Run `just check` and report its remaining failures by name; they must be only the
    non-t1 items listed in Context.
  - Run `python3 -B scripts/dev/test_bench_capture.py`.
  - Add the new guards to the "Guards" list in `docs/develop/capture-performance.md`,
    then run `just docs-gen` and `just docs-check`. Pre-existing word-budget errors are
    known; do not trim unrelated pages.

### mac-repair — t1.13 build, t1.13 tests, lane-turn leak (bob-mac-capture)

- **Build.** Reorder the `presentPicker(...)` arguments at
  `CapturePanelModel.swift:13671` to the declared order. Then compile the targets in
  macOS CI, which means a scratch typecheck when `mac` answers, else
  `Scripts/macos-ci-check`. Fix whatever else t1.13 left uncompiled.
- **Audit t1.13 (`5b326c4f`) against its plan** (`plan:202612/capture_panel_latency.md`,
  section "mac-snapshots"). Fix every gap in this phase:
  - the open-task pool snapshot store for `+`, `:`, and `/`
    (`CaptureCompletionSnapshotStore`) is keyed on bob identity, context kind, and local
    day, never on draft text alone;
  - it refreshes on launch, on show (5 s window), after submit, and on filtered vault
    events, and marks dirty while hidden;
  - it serves from memory only for contexts whose bob candidate pool does not depend on
    the rest of the draft, and cites bob's candidate builders as the proof;
  - every other context paints held rows and swaps in bob's live answer;
  - the empty-query `#` and `=` catalogs are cached, but filtered rows and
    type-expansion proposals still come from bob per keystroke;
  - open-first `-O` for `&`, `~`, `~~`, and `((` uses lazy `-C` closed history, keeps
    the "Archived" relation rows, and falls back for an older bob;
  - the stores' resident size is bounded, with the bound documented.
- **Owed tests** (hosted XCTest with fake `bob` scripts and injected debounce):
  - store invalidation on watcher event, submit, show, and day change;
  - the older-bob fallback (no `-O` support → today's full fetch);
  - identical rows whether a pool comes from the snapshot or a live fetch;
  - an open-first picker requests `-C` only when the filter has no open match or on the
    closed toggle, and merges history without duplicates;
  - one `captureComplete` per picker open still holds.
- **Lane-turn leak (t1.9).**
  - In `BobProcessClient.run`, make every exit after a granted lane turn call
    `finishLaneTurn`. For example, register the `defer` before
    `try Task.checkCancellation()`, or finish the turn explicitly before throwing.
  - Audit the other lanes (`completion-background`, rewrite, and the snooze lane) for
    the same pattern.
  - Make the cancellation-race test deterministic. For example, cancel after the turn is
    granted (inject a hook, or use a fake `bob` that records start), and assert that the
    next request completes within a bounded wait.
  - Bound every await in `BobProcessClientTests` that could hang, so a regression fails
    fast instead of tripping the 20-minute watchdog.
- **Docs.** Update `docs/protocol.md`, `docs/develop/architecture.md` §Lanes, and
  `docs/diagnostics.md` only where behavior or bounds changed, then run
  `just docs-check`. Add any new guard names to bob-cli's
  `docs/develop/capture-performance.md` "Guards" list.
- **Verify.**
  - `just portable-check` passes.
  - `Scripts/macos-ci-check` passes: Lint, Build, Test, Bundle, signature, launch smoke,
    and install.
  - After the push, the exact-SHA master run is green, watched with `/sase_monitor`.
  - Record run IDs and SHAs in a phase bead note.

### mac-accept — the owed Mac acceptance (both repos)

- **Reach the Mac.**
  - Check `ssh mac` (and `roost status --json` where roost exists).
  - If it does not answer, use `/sase_questions` to ask Bryan to open the lid or start a
    roost session.
  - Never substitute athena numbers.
- **bob lanes on the Mac.**
  - Build a release `bob` of the exact landed bob-cli master SHA from a scratch rsync
    copy on `mac`, and run it from that scratch prefix. Never use Bryan's checkout, and
    never replace `~/.cargo/bin/bob`. Alternatively, use the installed `bob` if
    `bob --version` already contains every t1 and `bob-repair` commit.
  - Run `scripts/dev/bench_capture` over SSH (pipe the script to `python3 -`) on every
    lane.
  - Compare against the Mac baseline artifact `file:explicit:3e7c8382ada5351168a964ac`.
  - Register the JSON with `sase artifact create -b <this phase bead>`.
- **In-app numbers.**
  - Use `/sase_questions` to ask Bryan to install the app build from the exact
    bob-mac-capture master SHA that `mac-repair` landed.
  - Ask him to type the scripted drafts (`#`, `=`, `+`, `&`, `~`, a link preview, a
    commit followed by typing, and a hotkey show) and to confirm.
  - Then run `Scripts/capture-perf-report` over SSH within the unified-log window (about
    30 minutes).
  - Register its JSON as an artifact on this phase bead.
- **Freeze the measured table.**
  - In `docs/develop/capture-performance.md`, record the Mac p95 for every budget row,
    keeping first-use, warm, and invalidated paths as separate rows beside the frozen
    budgets and the athena floors.
  - Mark each row met or missed.
- **Misses.** For each budget miss, write a `PROPOSED FOLLOW-UP:` with the Mac numbers.
  Lanes already covered by `bob-cli-tg` (`capture-related`, `[[`, `~`/`&`, and
  `+`/`:`/`/` first open) need only their Mac numbers in a phase note, which the child
  land agent forwards to `bob-cli-tg`.
- **Decision record** (per `latency_record_evidence`; use `/sase_memory_write`). Edit
  only the evidence paragraph of
  `sase/memory/decisions/capture-keystrokes-have-latency-budgets.md`:
  - correct `f895e94f` to `f895e94e`;
  - replace the "Open: … owed, tracked on bead `bob-cli-t1.14`" sentence with the Mac
    bench and signpost artifact refs, plus this child epic's commits.

  Leave the claim, why, cost, and reopen clauses unchanged; the record stays accepted
  and supersedes nothing. Then run `sase memory init`, `just docs-gen` (which
  regenerates `docs/develop/decisions.md`), and `just docs-check`.

  > [!decision] latency_record_evidence Correct only the evidence paragraph as above.

  > [!decision] latency_record_evidence = no Leave the record untouched, and put the Mac
  > artifact refs in the runbook only.

- **If Bryan cannot run the in-app session.** Record the bench-only Mac acceptance and
  write a `PROPOSED FOLLOW-UP:` for the signpost report. Do not close the phase on
  athena numbers.

## Risks

- **Mac availability.** `mac-accept` depends on the Mac and on Bryan; it waits on
  `/sase_questions` rather than guessing.
- **Scope creep in the request-cache fix.** Keep the per-dry-run sharing and its counter
  guards exactly. Only the unscoped reuse goes away.
- **CI-only Swift.** t1.13's tests can only run in macOS CI. Budget for several
  `macos-ci-check` rounds, and never land on a red exact-SHA run.
