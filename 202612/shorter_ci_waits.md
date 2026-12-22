---
tier: epic
title: Cut the time agents spend waiting on CI
goal: 'A Bob Mac Capture gate answers in about 17 minutes instead of 35, bob-cli pushes
  get a real Linux verdict in about 12 minutes instead of being cancelled, dead macOS
  runners are retried without an agent turn, and agents avoid repeat waits for the
  same files.

  '
decisions:
  landed_check:
    ask: When may an agent stop watching the run after landing on Mac Capture master?
    choices:
      tree: Stop on a verified file match, leaving the landed bundle stamp to master
        CI
      clean_rebase: Stop after any conflict-free rebase, even if the landed files
        differ
    default: tree
    why: A clean rebase can change the files. Even with matching files, 2 of 19 master
      runs failed.
    answer: tree
  bobcli_macos:
    ask: How often should bob-cli run its macOS tests outside the release train?
    choices:
      coalesced: One run at a time on the newest master commit; older waiting ones
        drop
      train_only: Drop the master trigger. Keep the train, pull requests and explicit
        gates
    default: coalesced
    why: An active master run can finish while newer pushes share one waiting spot
    answer: coalesced
  sase_full_ci:
    ask: Should this epic also speed up SASE's Full CI, the other wait you circled?
    default: true
    why: That one agent has waited 20 hours, and none of the Bob changes would help
      it
    answer: true
  bob_cli_rule:
    ask: Change the "watch every push" rule in sase.yml, which regenerates AGENTS.md?
    default: true
    why: The old rule would tell every bob-cli agent to wait for runs that are not
      needed
    answer: true
phases:
- id: green
  title: Make bob-cli CI able to pass again
  depends_on: []
  size: medium
  description: 'green: get the package under the cap and fix the failing macOS fixtures,
    agent tests and stale expectations.'
- id: gate
  title: Teach macos-ci-check to retry dead runners and reuse green trees
  depends_on: []
  size: medium
  description: 'gate: give each repo its own check list, retry confirmed runner misses
    and verify green runs before reusing them.'
- id: mac-lanes
  title: Split Mac Capture CI into parallel jobs
  depends_on:
  - gate
  size: medium
  description: 'mac-lanes: run two test shards and the bundle and install checks side
    by side, with proof that every test still runs once.'
- id: bob-lanes
  title: Split bob-cli CI by compiler memory and give macOS its own lane
  depends_on:
  - green
  - gate
  size: medium
  description: 'bob-lanes: keep the two large library builds from overlapping, stop
    cancelling Linux runs, and give macOS a separate workflow.'
- id: sase-full-ci
  title: Shorten SASE Full CI and clarify when a manual run counts
  depends_on: []
  size: large
  description: 'sase-full-ci: plan the SASE change that shards the slow test legs
    and lets a dispatched exact-commit run count as Full CI evidence.'
- id: settle
  title: Update the agent rules and record before and after times
  depends_on:
  - mac-lanes
  - bob-lanes
  size: small
  description: 'settle: change the wait instructions agents read, measure the new
    times, and close the older CI beads this work resolves.'
proposed_by: bbugyi200.athena.bob-cli-125--review
proposed_with: codex/gpt-6.3-astra
parent_bead: bob-cli-125
decided_by: reviewer
decided_via: tui
create_time: 2026-12-21 21:02:42
status: done
bead_id: bob-cli-125.1
---

- **PROMPT:** [prompts/202612/shorter_ci_waits.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/shorter_ci_waits.md)
- **BEAD:** [bob-cli-125.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-125/bob-cli-125.1.md)

# Cut the time agents spend waiting on CI

## What is slow, measured 2026-12-21

The bead's screenshot circles two agents in `WATCHING CI`. They wait on different
systems.

| Wait                          | Measured                                                                        | Cause                                                                   |
| ----------------------------- | ------------------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| `dev-z.6.1` on Mac Capture CI | 9 waits, 4.5 h in one phase; at least 21 h across 63 waits since 12-10          | One 35 min job does everything in sequence                              |
| `sase-21t` on SASE Full CI    | 6 waits, 20.6 h                                                                 | A 2 h run that starts every 3 to 22 h and passed 1 of the last 30 times |
| bob-cli `ci.yml`              | Last 200 runs through `42dfd969` — 3 passed, 44 failed, 152 cancelled, 1 queued | Runs outlast the gap between pushes, and master has failing checks      |

**Mac Capture.** The 39 green precommit runs in the 200-run sample took a median 33.9
min from creation to completion. In
[one passing master run](https://github.com/bobs-org/bob-mac-capture/actions/runs/50937878641),
scripts and lint ran before a 3.6 min build, a 2.5 min test build and 6,852 serial
XCTests (18.4 min, 2 skipped). Bundle and install checks came last.

**Runners that never arrive.** 16 of 96 sampled macOS jobs were cancelled after about 15
min with no steps. GitHub's annotation reads "The job was not acquired by Runner of type
hosted even after multiple attempts". GitHub can mark the
[whole run failed](https://github.com/bobs-org/bob-mac-capture/actions/runs/50885618106/attempts/1)
and the job cancelled. The gate then reports a CI failure (exit 1). We saw up to 4
concurrent jobs against the Free plan's 5 macOS slots. That sample cannot rule out other
users of those slots.

**Repeated work.** 19 of 87 Mac Capture master runs (706 min including queues) tested
files that had already passed as a precommit snapshot. Two failed in Test
([first](https://github.com/bobs-org/bob-mac-capture/actions/runs/49196170444),
[second](https://github.com/bobs-org/bob-mac-capture/actions/runs/50538486093)). Both
choices above leave automatic master CI running. They save agent wait time.

**bob-cli compile memory.** `src/` is 1.3 million lines in one crate. In a local build
with debug info off, `rustc` peaked at 11.9 GB for the library and 11.4 GB for its test
build, and `cargo test` can overlap them.
[GitHub lists](https://docs.github.com/en/actions/reference/runners/github-hosted-runners)
16 GB for `ubuntu-latest` and 7 GB for `macos-latest`.

- macOS spends 20 to 45 min compiling tests; Linux needs 6 to 9.
- 5 of 6 sampled early Linux failures died with exit 143 and "The runner has received a
  shutdown signal" about 2 min in, while compiling `bob-obsidian`. This shows
  termination. We have no runner memory readings to establish why. The full-test hangs
  in `bob-cli-xp` also remain unexplained.

**bob-cli failures.** See `green` for the failures from the last completed red run.

## Governing decisions

- `decisions:bob-cli-releases-ride-a-daily-train`: the train still runs full CI, macOS
  included, on the exact SHA before it ships. No phase edits versions or `CHANGELOG.md`.
- `decisions:release-bumps-merge-back`: the merge-back flow is unchanged.
- `decisions:machine-owns-agent-request` governs the agent fixtures and schema in
  `green`.
- SASE's own `decisions:ci-two-speed-split` governs `sase-full-ci`.

## Rules for every phase

- Coverage never shrinks: every test and check that runs today still runs, on Linux and
  on macOS. Do not skip, loosen or delete a test to save time.
- Keep `macos-ci-check` identical in bob-cli (`scripts/dev/`) and bob-mac-capture
  (`Scripts/`). Reconcile the offline tests in `gate`, keeping the Mac copy's longer
  discovery and signal timeouts. Land both pairs together and check with `cmp`.
- Open sibling repos with `/sase_repo`. Send every CI wait through `/sase_monitor`.
- Probe Bob workflow edits on a `ci/**` branch and delete the branch afterwards.
- Update the owning docs page in the same commit: bob-cli `docs/develop/ci.md`, or
  bob-mac-capture `docs/develop/ci.md`. bob-cli's `docs/develop/mac-capture/ci.md` is a
  mounted copy, so do not edit it by hand. Run `just docs-check`.

## green

Repo: bob-cli. Rebase first and recheck each failure, because master moves often.

1. **Package cap.**
   [Run 50927359094](https://github.com/bobs-org/bob-cli/actions/runs/50927359094) at
   `3f8c0935` reported 9,437,924 bytes against the repo's 9 MiB limit (9,437,184). The
   local measurement was 9,443,106 bytes. About 230 out-of-line test files under `src/`
   are candidates.
   - Add negated patterns to `include` in `Cargo.toml` so test-only files are not
     packaged. Exclude only files reachable solely through `#[cfg(test)]`. Review the
     removed paths from `just package-list` for platform-specific code. Linux package
     verification alone cannot catch a missing macOS module.
   - Add a check to `tools/release/package_check.py`, with a unit test, that rejects
     test-only files in the archive.
   - Do not raise the limit. Record the new size and remaining headroom on the bead.
2. **Seven macOS failures** in `native::highlights_ref::local_links`: six in
   `carry::tests` and `existing_non_carriable_target_is_unsupported`. Five printed
   `OutsideSourceRepository` in run 50927359094.
   - Production `resolved_pass` already uses `ResolveContext::new` to canonicalize both
     paths. The direct `carry::prepare` tests pass a raw temp path as both arguments. On
     macOS that can compare `/private/var/...` with `/var/...`.
   - Give all direct fixtures the same canonical paths as production, including the
     refused-image case where any error can satisfy the assertion. Test a symlinked
     parent on Unix through the real resolver. Keep the escape checks intact.
3. **Agent tests.** Run 50927359094 failed 14 `native::agents` tests, one cache test and
   two CLI tests on each platform after `203dbe4a`. Fix the distinct causes.
   - Six exports reached `not_writer` because `agents.writer` was unset. Set a matching
     test host and writer. In the CLI attachment comparison use the same config for
     listing and export. Keep the refusal cases.
   - Six claim fixtures need `dispatch_host` after `request` per `FRONTMATTER_KEYS`.
     Include `machine` in `json_schema_snapshot` and expect `FACTS_SCHEMA` 3 in
     `tests/agents_cache.rs`. Preserve the invalidation checks.
   - The stale-write test starts with `^route`, so `install` has nothing to write. Start
     without an ID, scan for the locator and assert the plan changes the note before
     editing the machine. Keep the `stale_note` assertion.
   - Recheck `docs_reference::cli_reference_is_current` after rebasing and use
     `just docs-gen` if still stale. Keep ownership and CLI behavior unchanged.

Verify with `just check`, `just package-check`, `just check-release-tools` and
`just check-scripts`. The same run's lint job missed a progress frame in
`scripts/lib/install_ui/tests/test_live.py`. Check whether it recurs. Then push a
`ci/full/**` branch and confirm that `lint`, `package` and both `test` jobs pass. If a
job dies with exit 143 or no runner arrives, record the evidence and retry only
confirmed infrastructure failures. Pass unresolved resource problems to `bob-lanes`.

## gate

Repos: bob-cli and bob-mac-capture, same script.

1. **Requirements as data.** Replace the hard-coded `PROFILES` job and step lists with a
   checked-in `.github/ci-gate.json` in each repo. It names the workflow files, their
   required jobs and each job's required steps. The script stays identical while each
   repo owns its layout. Encode today's layout first, so this phase changes no coverage.
   A missing or malformed file, or missing coverage on a green run, exits `2`. Keep
   origin validation in the script. Read requirements from the revision being tested.
2. **Find all runs.** List by workflow, push event and branch without relying on
   `--commit` (`bob-cli-th`). Match the exact SHA locally and recheck identity on view.
   Match by workflow path in the branch list if a new workflow isn't registered yet.
   Discover and follow all workflows together under the existing deadlines. On interrupt
   or timeout, cancel only unfinished runs for this invocation's snapshot. Keep the
   verified deletion and cleanup error handling.
3. **Retry a runner miss** (`bob-cli-wf`). A cancelled job with no steps is unverified
   even if the workflow says failure. Check its check-run annotations for the hosted
   runner acquisition message. A real failure anywhere still exits `1` without retry.
   - Retry only confirmed misses on a still-current ref. Never retry a cancelled test,
     user cancellation or superseded run. Log at most two retries within the total
     deadline.
   - [GitHub documents `--failed`](https://cli.github.com/manual/gh_run_rerun) for
     failed jobs without promising it selects cancelled ones. Target one miss with
     `gh run rerun --job <databaseId>`. For multiple misses or a refused job retry,
     rerun the affected workflow only, after ruling out other failures.
   - Wait for a higher attempt on the same run and fresh results for the retried jobs.
     For a partial retry retain successful siblings from that run. Never accept stale
     results. If still unverified, exit `2` and report why.
4. **Reuse a green tree.** Compare `git write-tree` with `head_commit.tree_id` from the
   [Actions runs API](https://docs.github.com/en/rest/actions/workflow-runs). Use only
   recent same-repo pushes to `ci/precommit/*` or master. Check that `head_commit.id`
   matches `head_sha`. Require the same SHA and branch across workflows and verify every
   required job and step as for a fresh run. Reject incomplete metadata, pull requests
   and older greens superseded by a failure. On a miss, push and verify normally. On a
   hit, print the tested SHA and URLs.
5. **`--landed [REV]`** checks the pushed Mac Capture commit (default `HEAD`), using its
   tree and gate file even in a dirty checkout. Never push, delete or cancel here.
   - Under the approved tree rule a match can end the wait. Report that only the files
     matched. `Scripts/build-version` also uses commit ID, history and tags, so this
     cannot certify the landed stamp. Never override a known red landed run.
   - Otherwise follow the exact master push with the same retry rule and exit codes.
     Never use tree reuse for release or an explicitly required exact-SHA check.

Update both offline fixtures to supply the gate file. Test lookup lag, a delayed retry
that succeeds, exhaustion, real and mixed failures without retry, missing jobs or steps,
successful reuse, partial or red evidence and both `--landed` paths without cleanup. Use
a controlled clock for new cases (`bob-cli-ok`).

Verify with the offline tests in both repos and one live gate in each. If bob-cli is
still red from `green`, its live gate should report exactly those known failures.

## mac-lanes

Repo: bob-mac-capture. Run three macOS jobs in parallel. Check the shard results on
Linux.

| Job                        | Runner          | Work                                                                                                      | Expected                      |
| -------------------------- | --------------- | --------------------------------------------------------------------------------------------------------- | ----------------------------- |
| `test (1/2)`, `test (2/2)` | `macos-26`      | Toolchain check, `build --build-tests`, one shard                                                         | 16 to 17 min                  |
| `package`                  | `macos-26`      | Four offline Python suites, Swift format lint, bundle, plist and signature, launch, install and reinstall | Measure with scripts included |
| `check`                    | `ubuntu-latest` | Compare both test reports and combine render fixtures                                                     | Include in gate time          |

- **Shard by class.** After building, use
  `Scripts/xcode-swift.sh test list --skip-build` on each runner. Split the full
  `Module.Class/method` IDs by exact membership in a time-balanced list of qualified
  classes. New classes go to shard 2.
- With identical anchored, escaped class patterns, `--filter` and `--skip` select
  complementary sets. SwiftPM 6.3.3 passes all selected IDs in one `-XCTest` argument.
  An offline split of the example log by class time gave 3,379 and 3,473 tests (297 and
  309 KB of IDs). Check the runner's argument limit. If needed, run smaller batches of
  classes with `test --skip-build --filter` on both shards.
- **Prove it.** Capture completed XCTest case IDs from each log and preserve the test
  exit status. Require identical discovery lists and two nonempty shards. Compare sorted
  IDs including duplicates with each expected partition. Fail on overlap, omissions,
  repeats or unreadable output. Report XCTest skips separately.
- Drop the separate debug `swift build` only after confirming `--build-tests` compiles
  every product, including `refs-rank` and `capture-sase-lsp-bench`.
- Keep the 20 min watchdog across all batches in a shard, hang samples, render
  environment and uploads on failure. Give shard uploads distinct names. Publish one
  combined `render-fixtures` archive for `Scripts/docs_media.py` with the existing
  filenames and 14-day retention.
- Keep `fetch-depth: 0` for the package stamp and set `fail-fast: false` on the test
  matrix. One run needs up to 3 of the 5 macOS slots. Overlapping runs share that pool.
- Not attempted: caching `.build`. Checkout resets file times, so SwiftPM is likely to
  rebuild anyway.

Update `.github/ci-gate.json` in the same commit. Older checkouts carry their own
workflow and script, so gates already running are unaffected.

Verify with two fresh passing runs. A reused result cannot count twice. Check the
combined archive and record job times and shard counts. Investigate shard-only failures
for selection errors, order dependencies or existing flakes before changing tests.

## bob-lanes

Repo: bob-cli.

1. **One large library compile at a time.** Replace the Linux `test` job with three.
   - `unit` runs `cargo test -p bob-obsidian --lib`. The seeded-worker test in
     `src/native/ref_jobs/kick.rs` invokes `cargo build --bin bob`. Keep that test.
     Budget for a second, sequential library build and time it on both platforms.
   - `cli` runs `--test cli` (about 5,300 tests).
   - `integration` selects the remaining integration targets with repeated `--test`
     flags plus `--bins`. Run root `--doc` separately and the full assets package once.

   Use `tools/ci/` and `cargo metadata` to check that each workspace target is assigned
   once per platform. Keep the four binary harnesses. Avoid `--tests`, which also
   selects library unit tests. Keep `--locked --no-fail-fast` and run every group even
   if another fails. Set `CARGO_PROFILE_DEV_DEBUG` and `CARGO_PROFILE_TEST_DEBUG` to 0
   on both platforms so nested builds agree.

2. **Linux verdicts.** Stop cancelling superseded pushes. Keep all `lint` and `package`
   checks. `just lint` runs Clippy on all targets and can check both library forms
   together. Use `CARGO_BUILD_JOBS=1` for that step on both platforms. The package check
   builds the unpacked crate in the dev profile. Disable dev debug info there too and
   keep build verification enabled.
3. **A separate `macos.yml`** with two jobs, `unit` (plus the macOS lint and the
   archive-move presenter cases) and `integration` (everything else, including `cli`).
   It runs for pull requests, `ci/**` pushes, manual dispatch and `workflow_call`. Keep
   Bash 5 on both Mac jobs, and uv and just wherever tests run. Install the full Linux
   tools in every test job for `full: true` or a `ci/full*` push.

   > [!decision] bobcli_macos = coalesced Group only direct master pushes together with
   > `cancel-in-progress: false`. GitHub lets the current run finish and keeps the
   > newest pending run.

   > [!decision] bobcli_macos = train_only Add no master trigger.

4. **Release train.** Keep the guard's go-or-dry-run condition on both calls in
   `release.yml`. Pass `needs.plan.outputs.sha` to both and `full: true` to Linux. Every
   checkout uses the supplied SHA when present. Require both calls to succeed before
   `release` or `preview`. Keep the binaries-only path unchanged.

   Use separate concurrency prefixes per workflow and `github.run_id` outside the
   coalesced group, or omit concurrency there. A reusable call inherits the caller's
   event and ref. A `ci/release/**` push starts both direct and train runs for the same
   SHA. Neither may displace the other or share the train's `release` group.

5. **Gate.** Require both workflows in `.github/ci-gate.json` for snapshot pushes.
   Update the release reference and scratch-branch instructions for the split.
6. **Measure before tuning.** On `ci/full/**`, sample memory, swap, disk and compiler
   processes during tests, lint and packaging. Check for overlap and record peak use and
   time per job. Keep step limits below job limits to preserve diagnostics for
   `bob-cli-xp`. If Mac compilation still takes over 15 min, try these one at a time, at
   most three probes in total, and keep the best:
   - fewer cargo jobs;
   - more codegen units for the test profile;
   - an Intel runner as a diagnostic only. Retain arm64 coverage.

Expected: Linux about 12 min. macOS should drop well below today's 48 to 88 min, but the
real figure depends on step 6, so report it rather than assume it.

Verify with `just check`, a `ci/full/**` run, and a dry run on `ci/release/**`. Compare
the test inventory per platform, including the separate serial presenter rerun. Confirm
every called job checked out the guard SHA, all full-tool steps ran and preview waited
for both platforms. Cover those dependencies in release-tool tests.

## sase-full-ci

> [!decision] sase_full_ci Do this phase as written.

> [!decision] sase_full_ci = no Close this phase as declined without opening the SASE
> repo.

Repo: SASE, opened through `/sase_repo`. This phase proposes its own plan under SASE's
decisions. Starting facts:

- The run is as slow as its slowest leg: `build-core` takes 15 to 19 min, then
  `test (3.12)` with coverage takes 80 to 110 min. The 3.13 and 3.14 legs take 50 to 76.
- `full.yml` already supports manual dispatch and asks for a run every 2 hours. GitHub
  created the last 30 about 3 to 22 hours apart.
- `tools/release_metrics green <sha>` checks successful `full.yml` runs and required
  jobs by head SHA without filtering by event. Keep the separate Master Gate, `ci_watch`
  freshness and release qualification requirements.
- Master Gate runs eight balanced shards from `tests/shard_timings.json`.
  `tools/run_pytest` currently rejects `SASE_TEST_SHARD` outside fast mode.

The plan should cover:

- Sharding the three test legs. Combine 3.12 branch coverage before enforcing the
  existing 50% threshold. Keep one complete 3.14 `shard-timings` artifact for master.
  Preserve the per-version job names and evidence in
  `.github/release-qualification.json` for both Full CI and the release caller of
  `ci.yml`. Missing shards must fail the gate.
- Stating in SASE's release docs that a dispatched Full CI on an exact SHA counts the
  same as a scheduled one, so an agent can start the run it needs.
- Pinning one SHA per wait.
  [Dispatch](https://docs.github.com/en/rest/actions/workflows) against a branch or tag
  pointing to that commit and check the run's `head_sha`. If master moves, use a stable
  ref for the pin. A checkout override alone cannot make a run for a different tip
  count.

Do not change `sase-21t` or answer its gate; that wait belongs to its own epic.

## settle

1. **Agent rules.** Update both the offline-Mac paragraph and “After you push” in
   bob-mac-capture `AGENTS.md`. Keep the pre-landing Swift gate, then use
   `Scripts/macos-ci-check --landed` after pushing. Update the old lint and watchdog
   advice for independent jobs and per-shard samples.

   > [!decision] landed_check = tree Always run `--landed`. Only a verified file match
   > can waive the wait.

   > [!decision] landed_check = clean_rebase After a passing gate and a conflict-free
   > rebase, `--landed` may be skipped. This leaves changed files at risk of an
   > unwatched failure.

   > [!decision] bob_cli_rule Make the same change to the `bob-mac-capture` description
   > in bob-cli `sase/sase.yml`, naming `Scripts/macos-ci-check` in the Mac repo for Mac
   > changes. This is the source of the "watch the exact-SHA macOS run ... after every
   > push" text. Then run `sase memory init`, which regenerates `sase/memory/sase.md`,
   > `AGENTS.md` and the provider shims. Change no other memory and edit no generated
   > file by hand.

   > [!decision] bob_cli_rule = no Leave `sase/sase.yml` alone and note on the bead that
   > its rule is now out of date.

2. **Before and after.** Add the new job times to both CI docs pages. Use at least five
   fresh runs per repo. Compare like samples, including queue time. Report the median
   green precommit time, Mac acquisition misses per job and Linux cancellations per push
   separately from reused results and dropped pending Mac runs. If a target was missed,
   say so and name the slowest remaining step.
3. **Older beads.** Check `bob-cli-wf`, `bob-cli-th`, `bob-cli-xu`, `bob-cli-xp` and
   `bob-cli-ti` against the new behavior. Close those that are resolved, with evidence,
   and leave a note on the rest. `bob-cli-ti` waives a repeat precommit check after a
   clean rebase but retains the exact-SHA watch. Check its prerequisites and record any
   policy difference. A faster run alone cannot establish the cause of `bob-cli-xp`.

## Landing

The land agent verifies the goal against `settle`'s numbers. Before closing this epic it
runs `sase bead return bob-cli-125` with the outcome, a one-line summary, how Bryan can
check it, and a landed commit SHA.

## Not in this epic

- **Splitting the 1.3-million-line crate.** That is the lasting fix for compile time and
  memory, and a project of its own. If macOS compiling still dominates after
  `bob-lanes`, the land agent files it through `/sase_new_task` with the measurements.
- **Self-hosted runners.** Both repos are public, so outside pull requests could run
  code on Bryan's machines.
- **Individual flaky Mac tests.** They already have their own beads.
