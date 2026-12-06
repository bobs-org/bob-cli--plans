---
tier: epic
title: 'Ship bob-cli''s next release: green master, a race-proof train, and the report'
goal: 'bob-cli''s next version (release-plz expects 0.7.0) ships through release.yml
  from a green exact SHA, with tag, GitHub Release, and binaries verified. The train
  no longer drops a green release when master moves during CI. A research report in
  the research sidecar explains, with data-driven figures, why the train stalled and
  what fixed it.

  '
decisions:
  race_fix:
    ask: How should the train survive master moving during its ~75-minute CI gate?
    choices:
      merge_back: Merge the tagged bump commit into the moved master; a raced push
        no longer drops a release
      ff_only: Keep fast-forward-only; ship by dispatching in quiet windows and retrying
        each rejected push
    default: merge_back
    why: Since 0.6.0, master moved during ~71% of 75-minute windows, so fast-forward-only
      rarely ships
    answer: merge_back
  memory_release_decision:
    ask: Record the merge-back rule as a new decision and mark the daily-train record
      partly superseded?
    memory:
    - decisions
    - decisions:bob-cli-releases-ride-a-daily-train
    - decisions:release-bumps-merge-back
    default: true
    corrects: A push can race the full CI gate; the fast-forward-only version bump
      then fails and waits for a retry slot.
    answer: true
phases:
- id: green-master
  title: Make an exact master SHA pass the train's full gate
  depends_on: []
  size: medium
  description: 'green-master: root-cause the two macOS flakes, sweep every remaining
    red node at the tip, and prove the full gate green with a release dry run.'
- id: train-race
  title: Stop a moving master from dropping a green release
  depends_on: []
  size: medium
  description: 'train-race: per race_fix, add a tested merge-back integration step
    to release.yml (or document quiet-window shipping), update release docs, and record
    the decision.'
- id: ship
  title: Dispatch, shepherd, and verify the release
  depends_on:
  - green-master
  - train-race
  size: medium
  description: 'ship: dry-run then dispatch release.yml, fix or rerun by failure class
    until it ships, then verify tag, Release, archives, and master ancestry.'
- id: report
  title: Research report with figures
  depends_on:
  - ship
  size: medium
  description: 'report: collect the train and CI run data, render charts and Mermaid
    diagrams, and publish the report and infographic in the research sidecar.'
proposed_by: bbugyi200.athena.1kb
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-06 06:49:44
status: done
bead_id: bob-cli-us
---

- **PROMPT:** [prompts/202612/ship_bob_cli_release_train.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/ship_bob_cli_release_train.md)
- **BEAD:** [bob-cli-us](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-us/README.md)

# Ship bob-cli's next release

## Why this is needed (evidence gathered while planning, 2026-12-06)

bob-cli last released **v0.6.0 on 2026-11-22**. Since then, **470 commits** have landed
on master: 212 `feat`, 79 `fix`, 9 `perf`, and **27 breaking (`!`)** commits. Under the
0.x rules in `docs/develop/releases/reference.md`, release-plz should bump
`bob-obsidian` to **0.7.0**. `crates/bob-obsidian-assets` is unchanged since v0.6.0, so
it should not bump. release-plz decides; nobody hand-edits either value.

The train is armed (`RELEASES_PAUSED=false`) and in rehearsal mode (`git_only = true`:
tags, GitHub Releases, and binaries; no crates.io). It has not shipped since v0.6.0:

| Since v0.6.0                                       | Count                                  | Failure class                                                                                                     |
| -------------------------------------------------- | -------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| Scheduled release.yml runs                         | 24                                     | 0 shipped                                                                                                         |
| Full CI red on the exact SHA                       | 20                                     | Rotating causes: fmt/clippy, macOS-only clippy, real regressions, missing pandoc, a clock time-bomb, macOS flakes |
| macOS job never acquired a runner                  | 2 (12-04)                              | GitHub capacity ("not acquired by Runner of type hosted")                                                         |
| CI green, then the fast-forward bump push rejected | 1 here (7 since 11-08)                 | Master moved during the CI gate                                                                                   |
| Master push CI (`ci.yml`, push, master)            | 170 failed, 228 cancelled, **0 green** | Superseded pushes cancel; no completed run was green                                                              |

The structural facts behind those numbers:

- **The push race.** The release job pushes the version bump with
  `git push origin HEAD:refs/heads/master`, fast-forward only, after a 60–90-minute full
  CI. From committer timestamps since 11-22, master stayed untouched for a 75-minute
  window only about 29% of the time (median gap between pushes: 22 minutes). Even a
  green SHA usually loses. Between 11-19 and 11-24, 6 green runs lost this race.
- **The schedule fires late.** The cron slots are 08:17 and 10:47 UTC, chosen to land in
  New York's quiet hours. GitHub created the runs 2–19 hours late, for example 12-05 at
  17:13 and 18:58 UTC, which puts them in the busiest landing hours.
- **Master stays red.** Many agents land directly. Push CI cancels superseded runs, so
  most SHAs never get a verdict. Lint, Ubuntu, and macOS each broke repeatedly.
- **Recent state.** On 12-05 a prior agent fixed the `meet_route` pandoc failures
  (fixture `29654ba9`; bead `bob-cli-sy`). Two macOS flakes then remained:
  - `native::ob::tests::diagnostics_notify_on_contention_and_once_at_the_terminal_outcome`
    (bead `sase-1wm`)
  - `albums_sync::edited_track_is_preserved_and_deleting_it_allows_regeneration` (bead
    `sase-1wn`)

  Both beads were filed in the **sase** project by mistake; they are bob-cli defects. At
  planning time, master tip `53da7f259` had lint, Ubuntu, and package green, with macOS
  still running. On 12-05, full-mode Ubuntu installed pandoc 3.7, and the
  `commonmark_x+alerts` tests passed. `bob-cli-ul` (pandoc 3.1.3) is a host issue on
  apollo, not a CI blocker.

## Governing decisions

- `decisions:bob-cli-releases-ride-a-daily-train`:
  - Ship only through the release train, at most once per New York day.
  - Ship only after full CI passes on the exact SHA.
  - No release PR.
  - Agents never edit the Cargo.toml version or CHANGELOG.md.
  - Contract breaks carry `!`.

  This plan keeps every one of those rules. Under `race_fix = merge_back`, it changes
  only the record's _Cost_ (the dropped fast-forward bump), through a new record.

- `decisions:decision-rules-are-read-at-planning-time`: the roster was read for this
  plan. Agents changing release behavior cite the record above.

## Non-negotiables for every phase

- Never hand-edit `Cargo.toml` `version`, `Cargo.lock` package versions, or either
  `CHANGELOG.md`.
- Never force-push, move or delete a tag, or delete a GitHub Release.
- Never pass `override_reason`; no release has shipped on 2026-12-06 New York time.
- Never make CI green by hiding a test, including:
  - `#[ignore]`;
  - `cfg`-gating a test away from macOS;
  - widening timeouts until a race stops showing;
  - deleting assertions that state real behavior.

  Fix the root cause. A test may be platform-gated only when the behavior genuinely does
  not exist on that platform, with a comment that says why.

- Rerunning a failed CI job on the same SHA (`gh run rerun <run> --failed`) is allowed
  only for infrastructure failures:
  - runner not acquired;
  - apt or network download failure;
  - a GitHub 5xx.

  It is never allowed to retry a failing test.

- Every repair is its own Conventional Commit (`fix(...)`, `test(...)`, `ci(...)`,
  `docs(...)`), landed on master like any other change.
- Every wait for CI uses `/sase_monitor`, never a blocking poll that outlives the turn.
- Scratch CI branches (`ci/**`, `ci/full*`, `ci/release/**`) are deleted when the
  experiment ends.

## Phase green-master: make an exact master SHA pass the train's full gate

The train's gate is the reusable `ci.yml` with `full: true` on the exact SHA:

- `lint` (`just fmt`, `just lint`, `just check-scripts`, `just check-release-tools`);
- `test (ubuntu-latest)` with the full-test tools (pandoc, poppler, TeX);
- `test (macos-latest)` (macOS `just lint`, then the tests);
- `package`.

1. **Baseline at the tip.** Read the newest master CI result. Dispatch a release dry run
   on master with
   `gh workflow run release.yml -R bobs-org/bob-cli --ref master -f dry_run=true`. It
   never pushes, tags, or publishes. Its full CI is not cancelled by later pushes, and
   its preview job shows the next version. Wait on it through `/sase_monitor`.
2. **Fix `sase-1wm` at its root.** In `src/native/ob.rs:1412`, the test asserts exactly
   `probes: 4` within a real 325 ms wait, and loaded macOS runners manage 3.
   - Drive the test through the existing injectable `acquire_lock_waiting_with_clock`
     (`src/native/ob.rs:720`) with a fake `now` and a recording `sleep`. Keep the lock
     contention real, so the probe schedule becomes deterministic.
   - Keep the behavior the test states: one `Contended` notice with an owner, then
     exactly one `TimedOut` after the budget.
   - Audit the rest of `ob.rs`'s tests and the `props::lock_wait_*` tests (they failed
     on macOS on 11-23) for the same real-clock probe-count pattern, and convert any you
     find.
3. **Fix `sase-1wn` at its root.** In `tests/cli/albums_sync.rs:710`, macOS sometimes
   finds nothing to commit in the test's own `commit_all` (`tests/cli/support.rs:872`).
   - Reproduce it on a macOS runner from a scratch `ci/<topic>` branch. The scratch
     branch may change `ci.yml` to loop just this test on macOS; that change never
     lands.
   - Establish the actual cause before changing anything. Candidates include a
     background writer or autocommit racing the test's edit, sync output that already
     contains the edit, and git's racy-clean index on APFS timestamps.
   - Fix the cause in the product or the test helper. Then prove it with a macOS loop of
     at least 30 iterations, and do the same for the fix in step 2.
4. **Sweep every other red node at the tip.**
   - Use the dry run's results plus the failure history since 11-22 to find what still
     fails or flakes at the tip. Nodes that failed in train runs, to recheck (several
     were probably fixed already):
     - `props::absolute_note_with_relative_bob_dir_stays_confined`
     - `props::lock_wait_*`
     - `props::contract::update_json_returns_candidate_contract_after_clear_apply_and_undo`
     - `native::capture_flag_guard::tests::guard_specs_match_clap_declarations`
     - `native::completion::kinds::tests::every_value_arg_has_a_decision`
     - `areas::*`
     - `albums::*` and `records::update_envelope_capability_in_album_reports` (likely
       fixed by `4734540a8`)
     - the clippy `result_large_err` on `(GoogleError, AttemptPlan)`
   - Fix whatever is still red, including macOS-only clippy findings that Linux hosts
     cannot see.
   - If a failure was introduced by an in-flight epic, still fix it here. Append a
     `DISCOVERED ISSUE:` note on that epic's bead so its owner knows.
5. **Bead hygiene.**
   - Close `sase-1wm` and `sase-1wn` with `sase bead close <id> --note "..."`, naming
     the fix commit and the loop evidence. Say in each note that the bead was filed in
     the wrong project.
   - Close `bob-cli-sy` once a full gate is green, unless a live agent still owns it.
   - Record anything you will not fix as `PROPOSED FOLLOW-UP:` notes on this phase bead.
6. **Acceptance.** A release dry run on a master SHA that contains every fix ends with:
   - the guard reporting a dry-run GO preview;
   - `lint`, full Ubuntu, macOS, and `package` all green;
   - the preview naming the next `bob-obsidian` version.

   Put the run URL, SHA, and per-job durations in a bead note; the report phase uses
   them.

## Phase train-race: stop a moving master from dropping a green release

> [!decision] race_fix = merge_back

Today the bump commit B (parent: the CI-tested SHA S) can only fast-forward master. The
new rule: **tag B, the exact CI-tested content plus release-plz's version and changelog
edits, and integrate B into whatever master has become.**

This is safe with the pinned release-plz 0.3.173. Verified from its source at tag
`release-plz-v0.3.173`:

- `crates/release_plz_core/src/command/update/updater.rs` `get_package_diff` takes
  `release_boundaries` from the tag commit. It skips the tag commit and all of its
  ancestors, and follows every merge lineage. Commits that raced in on the other side of
  the merge therefore appear in the _next_ changelog exactly once.
- `crates/release_plz_core/src/command/release.rs` `create_git_tag_and_release` tags
  `repo.current_commit_hash()` through the GitHub API, and the release path supports a
  detached HEAD.

1. **Add `tools/release/integrate_bump.py`** with `tools/release/test_integrate_bump.py`
   (unittest; temporary git repos with a bare `origin`, in the style of
   `test_train_guard.py`).
   - Inputs:
     - `--planned-sha S`
     - `--bump-commit B` (defaults to HEAD)
     - `--remote` and `--branch` (default `origin` and `master`)
     - `--attempts N` (default 5)
     - `--dry-run`
   - Behavior:
     - Fetch the branch. Fail closed if S is not an ancestor of the remote tip
       (rewritten history).
     - If the tip equals S, push B as today's fast-forward.
     - Otherwise, check out the tip in a scratch worktree and create a merge commit M
       with `git merge --no-ff B`. Its first parent is the tip, its second parent is B,
       and its subject is `chore(release): merge <bump subject> into master`. A
       `chore(release)` subject never matches `release_commits`, so the merge is not
       release-worthy.
     - Push M as a fast-forward of the fetched tip. If master moved again, refetch,
       re-merge, and retry up to N times, then fail closed.
     - On a merge conflict: abort, print the conflicting paths, and fail closed. Nothing
       is tagged.
     - Leave the checkout detached at B, so release-plz tags B and never M. M contains
       untested raced commits.
   - Output: write `mode=ff|merge|noop`, the raced-commit count, and the merge SHA to
     `GITHUB_OUTPUT` and `GITHUB_STEP_SUMMARY`.
   - `--dry-run` computes the same plan and merge locally (conflicts included) without
     pushing.
   - The tests cover:
     - fast-forward;
     - one and several raced commits;
     - a re-race on push, then success;
     - attempts exhausted;
     - a conflict on Cargo.lock or CHANGELOG.md;
     - rewritten history;
     - `--dry-run` making no remote change;
     - HEAD left at B.
2. **Wire it into `.github/workflows/release.yml`.**
   - In "Bump version and changelog", replace the inline push with the script. Keep
     today's "no changes from release-plz update" path, where HEAD stays S, and its "a
     bump left over from a failed run still ships" behavior.
   - Make sure "Publish tag and GitHub Release" runs `release-plz release` with HEAD
     detached at B.
   - In the dry-run `preview` job, commit the previewed bump locally, then run the
     script with `--dry-run`, so every dry run reports whether the release would
     fast-forward, merge (and over how many commits), or conflict.
   - Update the header comments.
   - Keep the job graph, concurrency group, permissions, and pins otherwise unchanged.
3. **Rehearse with the pinned tool.**
   - Install release-plz 0.3.173 into a temporary root, for example
     `cargo binstall --root <tmp> release-plz@0.3.173`, and put it first on `PATH`.
     Never replace the user's `~/.cargo/bin/release-plz` (0.5.0).
   - In a scratch workspace repo: tag v0.1.0, add `feat` commits, plan S, run
     `release-plz update`, commit B, add two raced `feat` commits on the bare origin,
     run the script, and tag B by hand.
   - Add one more `feat` and run `release-plz update` again. The new changelog section
     must list exactly the two raced commits plus the new one, nothing from before the
     tag, and no duplicates.
   - Put the transcript in a bead note.
4. **Prove the workflow path.**
   - Push a `ci/release/<topic>` branch; it is always a forced dry run. Confirm that the
     preview reports the integration plan and that the workflow parses.
   - Delete the branch.
   - Run `just check-release-tools` and `just check-scripts`. Also run `actionlint` if
     it is installed.
5. **Docs** (`docs/develop/releases/`; read `docs.md` memory first):
   - `how-the-release-train-works.md`: the flow diagram and prose, with "fast-forward or
     merge back".
   - `reference.md`: the version-bump commit section, plus the observed GitHub schedule
     delay (2–19 h, so a slot is a request, not a time).
   - `recover-a-failed-release.md`:
     - replace "push rejected" with "integration conflict" and "attempts exhausted";
     - add a "macOS runner never acquired" entry whose remedy is
       `gh run rerun <run> --failed`, which keeps the planned SHA;
     - add the rule that infrastructure-only failures may be rerun and test failures
       never are.
   - `docs/develop/ci.md` if it describes the push.

   Then run `just docs-gen` and `just docs-check`.

6. **Memory** (only with `memory_release_decision` = yes; use `/sase_memory_write`):
   - Add the new decision strand `decisions:release-bumps-merge-back`:
     - Applies to: bob-cli.
     - Claim: the train tags the bump commit on the exact CI-tested SHA and merges it
       into a moved master; fast-forward when master did not move; conflicts fail
       closed.
     - Why: the race numbers above, and the release-plz source evidence.
     - Cost: master gains occasional bot merge commits; a merge conflict still drops the
       day.
     - Reopens when: release-plz changes its tag-bounded walk, or the repo moves to PRs.
   - Mark `decisions/bob-cli-releases-ride-a-daily-train.md` with
     `metadata.status: superseded-in-part` and
     `superseded_by: "[[decisions/release-bumps-merge-back]]"`, and add one back-link
     sentence stating that its fast-forward-only Cost is retired. Do not change its
     accepted body otherwise.
   - Run `sase memory init`, then `just docs-gen` so `docs/develop/decisions.md`
     regenerates.

> [!decision] race_fix = ff_only

Make no workflow or memory change. Update `recover-a-failed-release.md` and
`reference.md` with:

- the measured race odds;
- the quiet-window dispatch recipe: dispatch right after a landing when no SASE land
  agent is active, and on rejection re-dispatch instead of forcing;
- the schedule-delay note;
- the runner-acquisition rerun rule.

Run `just docs-check`. Skip the memory steps even if `memory_release_decision` is yes,
because no claim becomes false.

## Phase ship: dispatch, shepherd, and verify the release

1. **Preconditions.**
   - `green-master` and `train-race` are closed.
   - Check `gh release list -R bobs-org/bob-cli -L 3`. If a scheduled run already
     shipped today, skip to step 4 and verify that release.
2. **Preview.** Dispatch a dry run with
   `gh workflow run release.yml -R bobs-org/bob-cli --ref master -f dry_run=true` and
   monitor it. Expect:
   - `bob-obsidian 0.6.0 → 0.7.0` (or whatever release-plz computes; never edit it);
   - `bob-obsidian-assets` unchanged;
   - a CHANGELOG diff whose Breaking group lists the `!` commits;
   - under merge_back, an integration plan line.
3. **Release.**
   - Dispatch `gh workflow run release.yml -R bobs-org/bob-cli --ref master` with no
     inputs, and monitor it to completion. This is the train's own sanctioned manual
     trigger: same guard, full CI, and release-plz. The user's request and plan approval
     authorize it.
   - Handle each failure by its class, following
     `docs/develop/releases/recover-a-failed-release.md`:
     - **A test or lint failure on the exact SHA:** root-cause fix on master as its own
       commit, then dispatch again. Never re-roll a test.
     - **Infrastructure only:** `gh run rerun <run> --failed`, which keeps the planned
       SHA.
     - **Push rejected (ff_only):** re-dispatch in a quieter window.
     - **Integration conflict (merge_back):** find which raced commit touched
       Cargo.toml, Cargo.lock, or CHANGELOG.md, resolve that on master, and dispatch
       again.
     - **Guard SKIP for today:** a release already happened; verify it.
   - Keep cycling until the release ships. Log each cycle (run URL, SHA, cause, and
     action) as a bead note.
4. **Verify the shipped release.**
   - Tag `vX.Y.Z` points at a commit whose parent is the CI-tested SHA, and whose diff
     against it touches only `Cargo.toml`/`Cargo.lock` versions and `CHANGELOG.md`.
   - `git merge-base --is-ancestor vX.Y.Z origin/master` succeeds.
   - The GitHub Release body matches the new CHANGELOG section.
   - The `binaries` job attached `bob-x86_64-unknown-linux-gnu.tar.gz` and
     `bob-aarch64-apple-darwin.tar.gz`.
   - In a new empty temp directory, the Linux archive's `./bob --version` prints the new
     version, and `./bob --help` exits 0.
   - `python3 tools/release/train_guard.py` in explain-only mode now reports today as
     released.
   - If the assets crate bumped, its `bob-obsidian-assets-v*` tag exists.
5. **Bookkeeping.**
   - `bob-cli-tj` and `bob-cli-tm` wait on "a release containing" their gating work.
     Verify that ancestry and append a note naming the release.
   - Record the final run URL, job timings, the integration mode, and the raced-commit
     count in a bead note for the report.

## Phase report: research report with figures

Write the report in the research sidecar. Open it with `sase repo open research`.

**Location:** `202612/bob_cli_release_train_recovery/`, with these files:

- `bob_cli_release_train_recovery.md` (the report)
- `bob_cli_release_train_recovery.diagrams.md` (the Mermaid sources, per sidecar
  convention)
- `bob_cli_release_train_recovery_infographic.png`
- a `figures/` directory
- a `data/` directory holding the raw `gh` exports (JSON/CSV) plus the collection and
  chart scripts, so every figure regenerates from committed data

The sidecar is public, so include no emails or personal data.

Load `/dataviz` before writing any chart code and `/mermaid_diagrams` before any
diagram. Render each figure to SVG and PNG. Then open every PNG and check that it is
legible and matches its caption. Each figure answers one named reader question:

1. **Ledger of every release.yml run since 2026-11-05:** a strip timeline colored by
   outcome:
   - shipped;
   - guard skip;
   - CI red (lint, Ubuntu, macOS);
   - runner not acquired;
   - push rejected;
   - cancelled.
2. **Master push CI outcomes per day since v0.6.0:** stacked bars showing success,
   failure, and cancelled, with zero green.
3. **What broke, when:** a heatmap of failing nodes × day, with the top nodes plus lint
   and clippy steps.
4. **Schedule delay:** a dumbbell chart of each cron slot against when GitHub actually
   created the run.
5. **Race odds:** P(master quiet for _w_ minutes) against _w_, with the measured CI
   duration band and the observed rejections marked.
6. **Before and after:** a Mermaid `gitGraph` comparing the fast-forward race with the
   merge-back integration, or, under ff_only, with the quiet-window dispatch.
7. **The shipping run:** a Mermaid flowchart of its job graph, annotated with durations.
8. **Infographic:** one PNG summarizing the story, in the sidecar's style.

Report outline:

1. TL;DR: what shipped, and when.
2. How the train is meant to work.
3. Why it stalled: four causes, each with evidence.
4. What we fixed and why:
   - each root cause and its fix commit;
   - the merge-back design, with the release-plz source evidence and the alternatives
     rejected: forcing, re-gating on a moved master, a master freeze, and more slots.
5. The release itself: the version, the notes summary, and the verification evidence.
6. What remains: the `PROPOSED FOLLOW-UP:` notes from earlier phases. Candidates:
   - lands watch exact-SHA CI, as bob-mac-capture's do;
   - auto-retry runner-acquisition failures;
   - stop agents landing on a red master.

Sources are the phase bead notes, commits, and `gh` data. Cite the evidence refs and
`decisions:bob-cli-releases-ride-a-daily-train`. Link the report to this epic's plan
with `sase artifact link add <research-ref> related <plan-ref> "<reason>"`.

## Risks

- **Other agents keep landing.** Master can go red again between green-master and ship.
  The ship phase owns fixing that, and the merge-back design removes the race itself.
- **macOS runner capacity is outside our control.** The response is a rerun of the
  failed jobs, never a code change.
- **The first real merge-back is the 0.7.0 release itself.** Mitigations:
  - the scratch-repo rehearsal with the pinned release-plz;
  - the unit-tested script;
  - the dry-run integration preview.

  The failure mode is closed: nothing is tagged unless master contains B.

- **A scheduled run may fire mid-epic** and ship with the old fast-forward path. That is
  fine: ship verifies it, and train-race still benefits the next release.
