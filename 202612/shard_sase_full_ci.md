---
tier: tale
title: Shorten SASE Full CI and document manual runs for a pinned commit
goal:
  Run all three Python suites in parallel shards while preserving coverage, timings and
  release evidence, and let agents verify a manual Full CI run for the exact commit they
  need.
size: medium
proposed_by: bbugyi200.athena.bob-cli-125.1.5
proposed_with: codex/gpt-6.3-astra
bead: bob-cli-125.1.5
status: done
---

- **PARENT:**
  [202612/shorter_ci_waits.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/shorter_ci_waits.md)
- **BEAD:**
  [bob-cli-125.1.5](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-125/bob-cli-125.1.5.md)
- **AGENTS:**
  - [bbugyi200.athena.bob-cli-125.1.5](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-125.1.5.md)
- **COMMITS:**
  - [44d8f40](https://github.com/sase-org/sase/commit/44d8f40fdca57910a9b19d37c184fe4117331a1c)
    — ci(full): shard the Full CI test legs behind one verdict per version

# Shorten SASE Full CI and document how to run it for one commit

Implement `bob-cli-125.1.5`, the approved `sase_full_ci = yes` phase of
`plan:202612/shorter_ci_waits.md`. Use the SASE repository skill and run
`sase repo open sase -r "Implement the Full CI phase of bob-cli-125.1"`. Work only in
the returned SASE checkout, read its AGENTS.md, and use its audited memory reads for
`tools.md`, `docs_writing.md` and `lint_and_test.md`. Recheck the current workflows
before editing. Paths below are relative to SASE. Leave Bob code, all memory, `sase-21t`
and its gate alone.

## Scope and rationale

At SASE `09ca987b92`, `full.yml` already accepts both scheduled and manual events. Both
call `ci.yml`. The parent measured 15–19 minutes for the shared core build, then 80–110
minutes for Python 3.12 with coverage and 50–76 minutes for each other version. Split
just the exhaustive Full CI runs, including dispatches. Keep the existing PR and
published-core qualification paths. In particular, a shared failed shard upstream of all
three release jobs could cause a failed-only retry to rerun green blockers, which
`tools/_release_qualification.py::_check_history` rightly rejects.

Under SASE `decisions:ci-two-speed-split`, keep the two-hour schedule, concurrency,
permissions, separate per-SHA Master Gate with eight fast shards, and `ci_watch`
freshness policy. Run the whole existing suite on each version. Keep lint, visual
checks, isolation, tutorials, performance, telemetry and release requirements intact.
Leave `.github/release-qualification.json` and the release evaluator unchanged.

## Split the tests

1. Have the `full` job in `.github/workflows/full.yml` identify itself through the
   existing `caller-job: full` input to `ci.yml`. Use this identity to select the
   sharded path for both triggers and scope evidence to the real caller. A release
   dispatch also has a manual event, so the event alone cannot select this path. Keep
   the source default and the caller's checkout SHA.
2. Add a bounded `test-shard` matrix in `ci.yml` after `prepare` and `build-core`. Use
   four shards for 3.12 and two each for 3.13 and 3.14, eight jobs in all, with
   `fail-fast: false`, explicit timeouts and names distinct from the blocking jobs.
   Reuse the single core artifact and `setup-sase`, threading `inputs.ref` and the
   expected core version. Select the intended interpreter for venv creation and verify
   its actual minor version. Keep `runner.temp` at step scope.
3. Use `just test-cov` for 3.12 and `just test` for the others. Pass
   `SASE_TEST_SHARD=i/n`, the existing opt-in qualification plugin and a unique session
   path. Extend `tools/run_pytest` to admit coverage shards only with an explicit Full
   CI output directory. Preserve normal `just test-cov` reports and threshold, Master
   Gate behavior, rejection of explicit paths or node IDs and unrelated modes, worker
   limits, timing recording and suppression of partial selection-health records. Consume
   shard-only settings before nested runs.
4. Use `tests/_test_shards.py` and the committed timings to partition the complete
   nonvisual file set, including new files. Keep the same markers and visual exclusions
   as an unsharded run. Explicit file arguments can bypass directory ignores, so exclude
   the two `VISUAL_TEST_PATHS` from Full CI discovery as in the contention helper. At
   the inspected revision, 6,521 files minus 243 visual files give 6,278 files, split
   1,570/1,570/1,569/1,569 or 3,139/3,139. These are planning observations, never
   hard-coded counts or time predictions.
5. Record the actual selected file list with each shard. Stage it with the SHA, run ID,
   attempt, Python version, shard index and count, installed core version, test outcome
   and pytest session. Include the version-specific data below. Use a separate artifact
   per version, index and attempt outside the `qualify-evidence-*` namespace. Upload
   even on test failures, retaining a failing exit status. Never treat a missing upload
   as success.

## Keep a single verdict per Python version

Keep the existing `test` job ID and its one-axis `python-version` matrix, with
`test (3.12)`, `test (3.13)` and `test (3.14)` as the only matching jobs. Make it depend
on the shard matrix too. Explicitly handle the skipped dependency for PR and
`qualify-ci` callers so their original unsharded commands still run exactly once after
successful setup. On Full CI run aggregation even after shard failures to report
diagnostics. Keep failure and cancellation visible. Never let a skipped matrix produce a
green Full CI. Do not run the whole suite again in the reducer.

Use a small tested Python helper under `tools/` to validate and combine downloads in
separate directories per shard. Derive the expected indices from the planned width for
the version, independently of what was uploaded. Require the exact nonempty set for this
run, attempt, version and checkout, a consistent core, and file lists matching the
deterministic partitions with no omissions or overlap. Fail on absent, duplicate, mixed,
malformed or stale inputs. Partial Full CI reruns lacking fresh inputs must fail closed
with guidance to start a fresh Full CI for the same pin. Leave release failed-only retry
semantics alone.

- **Pytest.** Validate each `tests/_pytest_qualify_evidence.py` session before summing
  counts. Refuse zero collection, inconsistent counts, collection errors, failing
  outcomes and nonzero exits even if other shards passed. Preserve failing node IDs,
  verbatim flaky lines, collection status and failure details. Emit the existing session
  shape for valid reports, including red ones. Missing or corrupt reports must yield
  explicit invalid evidence and a red job. Retain the always-run
  `Write qualification evidence` and `Upload qualification evidence` steps,
  `tools/write_qualification_evidence`, job identity, inventory digest, candidate,
  generation, core, SHA and run/attempt bindings and existing artifact names. Verify
  `full / test (…)` and `qualify-ci / test (…)` independently.
- **Coverage.** Collect `--cov=src/sase --cov-branch` with
  [reports deferred](https://pytest-cov.readthedocs.io/en/latest/reporting.html) and no
  per-shard threshold. Stage the resulting database with a visible unique filename so
  uploads include it. Validate that every input contains readable branch data for the
  expected source tree.
  [Coverage combine](https://coverage.readthedocs.io/en/latest/commands/cmd_combine.html)
  can warn and skip a bad file. Combine exactly the four validated databases in a clean
  location, with matching source paths and the project's coverage configuration. Produce
  the existing terminal, HTML and XML reports and enforce
  `coverage report --fail-under=50` once on the union. Preserve the single nonblocking
  Codecov upload. Never average percentages.
- **Timings.** Collect raw per-file recordings from both 3.14 shards on master using
  `SASE_TEST_SELECTION_TIMINGS_DIR`. Isolate the outer recording from nested pytest
  runs. The normal loader filters by hostname. Validate and union the two raw duration
  maps across runners before applying the existing `tools/refresh_shard_timings` top-800
  and default-mean calculation once. Keep local host filtering unchanged. Publish one
  complete `shard-timings` artifact containing `shard_timings.json` with the same schema
  and 14-day retention for the ratchet. Attempt reporting even on red tests when data is
  complete. Never publish a partial table or overwrite a complete table with one.

## Document the wait

Update the sharding and timings paragraphs of `docs/contribute/development.md` and the
release evidence section of `docs/contribute/release-train.md`. Include a concrete
command sequence that a waiting agent can follow.

1. Resolve and record one full target SHA at the start. Reuse a qualifying success or
   monitor an in-flight `full.yml` run for it. A successful manual run counts exactly
   like a scheduled run for that SHA. There is no need to wait for the next cron event.
2. If needed,
   [dispatch full.yml](https://docs.github.com/en/rest/actions/workflows#create-a-workflow-dispatch-event)
   in `sase-org/sase` on a trusted branch or tag pointing at that SHA. For example, use
   `gh api --method POST -H 'X-GitHub-Api-Version: 2026-03-10' repos/sase-org/sase/actions/workflows/full.yml/dispatches -f ref="$ref" --jq .workflow_run_id`.
   Verify the resulting run ID, workflow, event and API `head_sha` against the pin
   before and after watching. A checkout override cannot change the
   [dispatch SHA](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#workflow_dispatch).
   If master moved, use a stable ref at the original pin, through the authorized host or
   maintainer if one must be created. Never chase the tip or move a release tag. Recheck
   the pin after cancellation or queue replacement.
3. Route waits through `/sase_monitor`. Inspect the run conclusion, jobs and
   `.venv/bin/python tools/release_metrics green "$sha"` JSON. Its exit code only
   indicates report generation. Distinguish Full CI evidence from `release_green`, which
   also requires Master Gate and all inventory blockers including release exercise. Keep
   watch freshness and sealed qualification separate. `tools/_release_metrics.py`
   already checks SHA without filtering on event. Preserve that behavior.

## Verification and handoff

- Extend the runner, shard and timing tests. Prove collection parity with an unsharded
  fixture, including new files, markers and visual exclusions. Exercise the actual merge
  helper with different hosts and a combined timing set larger than 800 entries. Test
  real complementary branch databases that pass together, a union below 50%, and
  missing, corrupt and line-only inputs.
- Exercise valid, failing, zero, mismatched, duplicate, stale and missing shard reports.
  Assert both the job outcome and emitted evidence. Update the workflow contract tests
  behind `tests/test_github_actions_ci_workflow.py` and
  `tests/test_github_actions_ci_master_gate.py`, including dependencies, trigger routes,
  timeouts, matrix widths, setup, commands, reporting and uploads. Exercise the real
  qualification writer, collector and green/failed-only retry fixtures. In
  `tests/test_release_metrics.py` prove scheduled and dispatched runs with prefixed
  aggregate names count equally, while a different SHA, red run, shard-only jobs,
  missing version, missing gate or missing exercise cannot satisfy the corresponding
  requirements.
- Run focused tests, workflow lint if available, `just docs-check` and
  `sase tool run check` from SASE. Follow `decisions:guarded-recipes` and
  `decisions:check-full-is-explicit`. Use `/sase_monitor` for long commands. Leave
  publishing to host completion under `decisions:host-owned-completion` and
  `decisions:handoffs-end-through-host-completion`.
- For the first hosted run with the change, use the pinned procedure. Record SHA, URL,
  queue and wall time, per-shard counts and durations, slowest job, combined coverage,
  master timings and the three job verdicts. Compare against the parent measurements and
  identify remaining failures. If the SHA only becomes available after finalization,
  pass this verification to the enclosing land agent and distinguish local results from
  hosted measurements.
- From bob-cli run `sase bead epic-symbols bob-cli-125.1.5` before closing. Resolve or
  re-key leftovers to an open phase or the parent. Record unrelated discoveries and
  failures reproduced identically on the clean base as `PROPOSED FOLLOW-UP:` notes on
  this bead. Create no beads. After implementation and verification close only
  `bob-cli-125.1.5` with the evidence in `--note`. Leave every ancestor to its land
  agent.
