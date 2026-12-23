---
tier: epic
title: Stop Mac Capture agents from waiting hours on CI
goal: 'A Mac Capture change normally needs one precommit check and one landing check,
  each close to the real 35-minute run time plus the wait for one Mac, and no check
  is lost to a spent GitHub quota, a deadline that counts queueing, or a clean rebase.
  Every test and package check that runs today still runs.

  '
decisions:
  intel_precommit:
    ask: Run precommit checks on GitHub's Intel Macs if a five-run trial passes?
    default: true
    why: Almost no queue in the report's sample. Apple-silicon-only failures show
      later, on master
    answer: true
  clean_rebase:
    ask: Should a green precommit check still count after a conflict-free rebase?
    default: true
    why: Repeat checks cost one agent 9.8 hours. The landing check still tests the
      merged files
    answer: true
  speedup_task:
    ask: Should the landing agent file a task to make the Mac tests themselves faster?
    default: true
    why: The tests take 17 of the 35 minutes, but fixing that touches 116 test files
    answer: true
  mac_hardware:
    ask: Should the landing agent also file a task to plan a dedicated Mac for these
      checks?
    default: false
    why: Try the free fixes first; revisit if waits stay above 30 minutes
    answer: false
  rule_text:
    ask: Also write the clean-rebase and docs-only rules into sase.yml and the Mac
      AGENTS.md?
    default: false
    why: The script applies the clean-rebase rule itself, so agents behave correctly
      either way
    answer: false
phases:
- id: one-mac
  title: Run Mac Capture CI on one Mac instead of three
  depends_on: []
  size: medium
  description: 'one-mac: put the build, both test shards, and the package checks in
    one macos-26 job, move the script tests to Linux, and update the gate file and
    docs.'
- id: gate-wait
  title: Make macos-ci-check survive quota limits and long queues
  depends_on: []
  size: medium
  description: 'gate-wait: wait out GitHub rate limits, poll with free conditional
    requests, time queueing and running separately, and keep the branch when a cancel
    fails.'
- id: gate-reuse
  title: Stop macos-ci-check from repeating finished work
  depends_on:
  - one-mac
  - gate-wait
  size: medium
  description: 'gate-reuse: rerun only the jobs that missed a Mac, join a run already
    testing the same files, and accept a green check after a clean rebase.'
- id: intel
  title: Try Intel Macs for precommit checks
  depends_on:
  - one-mac
  - gate-wait
  size: small
  description: 'intel: run five fresh checks on macos-26-intel, adopt it for precommit
    checks only if they meet the bar, and record the numbers either way.'
proposed_by: bbugyi200.apollo.research.bob-cli-13a.plan
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-22 13:25:18
status: done
bead_id: bob-cli-13b
---

- **PROMPT:** [prompts/202612/mac_ci_wait_loops.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/mac_ci_wait_loops.md)
- **BEAD:** [bob-cli-13b](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-13b/README.md)

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                                                 | Why                                                                                |
| ------------ | ------------------------------------------------------------------------ | ---------------------------------------------------------------------------------- |
| derives-from | [research:202612/mac_capture_ci_waits/mac_capture_ci_waits__final.md][1] | Lead report for bob-cli-13a; source of the causes, numbers, and fixes planned here |

[1]:
  https://github.com/bobs-org/bob-cli--research/blob/HEAD/202612/mac_capture_ci_waits/mac_capture_ci_waits__final.md

<!-- sase:links:end -->

# Stop Mac Capture agents from waiting hours on CI

## Why it takes 12 hours

No single run is slow. One Mac Capture run needs about 35 minutes on one Mac. The hours
come from GitHub being short of Apple silicon Macs, multiplied by three loops of our
own. The numbers are from 2026-12-22, in the lead report,
`research:202612/mac_capture_ci_waits/mac_capture_ci_waits__final.md`.

| Loop                             | What happens                                                                                            | Evidence                                                                                                                          |
| -------------------------------- | ------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| Three Macs per run               | About half of all Mac jobs never get a machine, and a run needs three                                   | Runs where every job got a Mac first time fell from about half to 1 in 15 to 19. Median time to green rose from 76 to 133 minutes |
| The gate gives up or starts over | `macos-ci-check` reads a spent GitHub quota as "not logged in", and its 90-minute limit counts queueing | 11 of 13 checks that did not pass had no test result, which cost 12.9 hours                                                       |
| Rebasing discards a pass         | `master` moves about every 68 minutes, sooner than most checks finish                                   | `bob-cli-12c.1.2` passed twice and still spent 9.8 hours without landing                                                          |

I checked the script and workflow claims against bob-mac-capture `5165cc58` and bob-cli
`3505ed069`. They hold, and the two copies of the script are identical.

## Where this plan differs from the report

- **`master` runs are not grouped.** The report suggests a `concurrency:` group on Mac
  Capture `master`. `--landed` follows the landed commit's own run, and GitHub ends a
  replaced run with no jobs, so the watcher exits `2`. bob-cli run 51054813450 ended
  that way today. Grouping would also make each landing wait for the one before it,
  while the account rarely fills its five Mac slots.
- **bob-cli's `macos.yml` gets no retry job.** The report wants to copy the one in
  `mac-build.yml` to protect the release train. `release.yml` calls `macos.yml` as a
  reusable workflow, so a separately started run cannot turn a failed Release run green.
  Landing agents already rerun missed jobs through `--landed`.
- **The clean-rebase rule lives in the script.** The report puts it in `AGENTS.md`. The
  script can prove a clean rebase exactly, and then no agent has to judge it.
- **The Intel bar is time to green.** The report asks for a job time of at most 35
  minutes, which is what Apple silicon takes. A slower Intel Mac with no queue could
  fail that and still finish sooner.

The report's question about dropping `--landed` is not asked again. Bryan chose
`landed_check = tree` on `bob-cli-125.1` today, and this plan keeps it.

## Governing decisions

- `decisions:mac-capture-is-a-thin-client`: untouched. No app or grammar code changes.
- `decisions:bob-cli-releases-ride-a-daily-train` and
  `decisions:mac-bob-comes-from-ci-builds`: no bob-cli workflow, version, or changelog
  changes.

## Rules for every phase

- **Coverage never shrinks.** Do not skip, loosen, or delete a test or check.
- **One script, two copies.** `Scripts/macos-ci-check` in bob-mac-capture and
  `scripts/dev/macos-ci-check` in bob-cli stay byte-identical. Change both, and both
  offline suites, in the same phase and confirm with `cmp`. Each suite takes about 90
  seconds, so run the two at the same time.
- **Look for overlap before editing the script.** `sase-235` and the `bob-cli-125.1`
  land agent are looking at the same faults. Read both beads first. If either has
  already changed the script, rebase and drop what is done. Otherwise leave a note on
  each that this epic owns these edits.
- **Docs in the same commit.** Update `docs/develop/ci.md` in the repo you change and
  run `just docs-check`. bob-cli's `docs/develop/mac-capture/ci.md` is a mounted copy;
  never edit it by hand.
- **CI waits go through `/sase_monitor`.** Never sit waiting to collect timing samples.
  Use the runs the work produces anyway.

## one-mac

Repo: bob-mac-capture. Change `.github/workflows/ci.yml`, `.github/ci-gate.json`, and
the docs in one commit. The new layout has two jobs:

| Job       | Runner          | Required steps                                                                                                                                                                                                      |
| --------- | --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `scripts` | `ubuntu-latest` | Check scripts (all five Python suites)                                                                                                                                                                              |
| `macos`   | `macos-26`      | Show toolchain, Build, Test (1/2), Test (2/2), Compare shards, Combine render fixtures, Upload render fixtures, Lint Swift formatting, Bundle, Verify plist and signature, Launch smoke test, Install and reinstall |

1. Check out with `fetch-depth: 0`, because the bundle stamp counts commits. Build once
   with `--build-tests`. Set the job limit to 90 minutes.
2. Run the shards one after the other on that build with `Scripts/ci-test-shards run`.
   Keep the 20-minute watchdog per shard. Do not run them side by side: `stop_hung`
   kills every `xctest` process on the machine.
3. Keep failures independent, as they are today:
   - Shard 2 runs even if shard 1 fails, as long as the build passed.
   - Lint runs even if tests fail. A red lint skips only Bundle and the steps after it.
   - Nothing runs after a cancellation, so use `!cancelled()` in the conditions.
4. Write both shards under one directory as `test-shard-1` and `test-shard-2`, which is
   what `ci-test-shards check` and `combine` read. Keep every artifact name and the
   14-day retention. `Scripts/docs_media.py` downloads `render-fixtures` by name.
5. Correct the two paragraphs in `AGENTS.md` that say the shards and `package` are
   separate jobs. Change facts only, not rules.

The Python suites have no macOS-only cases, so moving them to Linux loses nothing.

**Verify** with two runs, started together:

- The real precommit check passes, and Compare shards reports that every discovered test
  ran exactly once.
- A throwaway `ci/**` branch with one failing shard 1 test and one badly formatted line
  shows that shard 2 still ran, lint is red, and Bundle was skipped. Delete the branch
  afterwards.

Replace the job tables in the docs. Keep today's measurements as the "before" numbers
and add the new times from these runs.

## gate-wait

Repos: both. Four changes to the script:

1. **A spent quota is a pause, not a login failure.**
   - Recognize primary and secondary rate limits and HTTP 429 before the `http 403`
     login marker. Real 401, bad-credential, and permission errors still stop the check.
   - Wait until the reset time in the refused call's own headers (`X-RateLimit-Reset` or
     `Retry-After`), plus a little jitter, and then continue. For calls that show no
     headers, read them from `gh api -i repos/<repo>`.
   - Never use `gh api rate_limit`. Today it reported 4,996 calls left while real calls
     were being refused.
   - Cover every `gh` call, including the login check at startup, reruns, and cancels.
2. **Poll for free.** Replace `gh run view` polling with `gh api -i` on
   `actions/runs/<id>` and `actions/runs/<id>/jobs`, sending back the last `ETag`.
   - An unchanged answer is a 304 and costs no quota. I confirmed that today on both
     endpoints. `gh` exits `1` on a 304, so do not treat it as an error.
   - Convert the reply to the field names the script already uses, so the pass and fail
     rules do not change.
   - Poll about every 45 seconds while queued and 15 while a job runs, with 20% jitter.
     `BOB_MACOS_CI_POLL_SECONDS` still sets a fixed interval. The job-settling and
     branch-deletion retries reuse the poll interval today, so give them their own.
3. **Separate limits for queueing and running.**

   | Variable                     | Default | Counts                                                  |
   | ---------------------------- | ------- | ------------------------------------------------------- |
   | `BOB_MACOS_CI_QUEUE_SECONDS` | 14400   | Time when no required job is running, across all reruns |
   | `BOB_MACOS_CI_RUN_SECONDS`   | 5400    | Time since the newest running job started               |
   | `BOB_MACOS_CI_TOTAL_SECONDS` | unset   | If set, still caps the whole check                      |

   Raise the rerun limit for confirmed missing Macs from two to four. Tell agents to use
   one monitor timeout, `--timeout 6h`, in both docs pages.

4. **Never orphan a run.** If a cancel fails, retry it within the cleanup time. If it
   still fails, keep the branch, print the run URL and the cancel command, and exit `2`.
   Today the branch is deleted and the run keeps holding a place in the queue.

**Verify** offline with the controlled clock:

- a quota 403 against a real permission 403, at startup, while polling, and in cleanup
- an hour of queueing that spends quota only when something changes
- a job that starts after three hours in the queue and is allowed to finish
- a failed cancel that keeps the branch

Then run one live check of each kind in bob-mac-capture: precommit, then `--landed`.

## gate-reuse

Repos: both. Three changes:

1. **Keep finished jobs.** When two or more jobs miss a Mac, run
   `gh run rerun <run> --failed` first. Rerun the whole workflow only if GitHub refuses.
   One missed job keeps using `--job`. The existing check that rejects copied old
   results still applies.
2. **Join a run that is already testing these files.** Before pushing, look for an
   unfinished `ci/precommit/*` or `master` run with the same tree and no real failure,
   and follow it.
   - `--fresh` never joins.
   - Never cancel a joined run. Delete its branch only after the run has finished.
   - If the joined run is cancelled without a result, push a snapshot as usual instead
     of exiting `2`.
3. **Accept a clean rebase.**

   > [!decision] clean_rebase The precommit check exits `0` without pushing when all of
   > these hold:
   >
   > - A snapshot from the last 24 hours passed every rule for reusing a green run.
   > - That snapshot's commit exists in this checkout, and its base is an ancestor of
   >   the new base on `origin/master`.
   > - `git merge-tree --write-tree --merge-base=<old base> <snapshot> <new base>` has
   >   no conflict and produces exactly the files being checked.
   >
   > Print the tested SHA and both bases. Say that the combined files are untested until
   > `--landed` passes. After a further edit, a conflict, `--fresh`, or an older git,
   > the normal check runs. `--landed` itself does not change: rebased files are new
   > files, so it follows the commit's own `master` run.

   > [!decision] clean_rebase = no Skip this item. Every rebase onto a moved `master`
   > needs a new precommit check.

I tried that merge command in a scratch repo with git 2.43. A clean rebase gave the same
tree, a later edit gave a different one, and a conflict exited `1`.

> [!decision] rule_text In bob-mac-capture `AGENTS.md`, say that a green precommit check
> survives a conflict-free rebase, and that commits touching only `docs/` or Markdown
> need `just docs-check` and `just check-scripts` but no Mac check. In bob-cli
> `sase/sase.yml`, correct "Only a verified match of the same files ends the wait
> early", then run `sase memory init`. Match both to the `clean_rebase` answer.

Then settle `bob-cli-ti`, which asks for the clean-rebase rule in `AGENTS.md`. Close it
with evidence if the script or the text now covers it. Otherwise leave a note.

**Verify** offline: two misses that keep a green job, a joined run that passes, a joined
run that its owner cancels, and each clean-rebase condition failing on its own. Then use
the new script to land this phase.

## intel

Repo: bob-mac-capture.

> [!decision] intel_precommit = no Close this phase as declined, without changes.

Use `macos-26-intel` for everything except pushes to `master`, which stay on `macos-26`.
It is a free GitHub runner, and the code has no processor-specific parts. Run
`Scripts/macos-ci-check --fresh` five times, two at a time. Do not wait for a busy time
of day; record when each run started.

Adopt it only if all of these hold:

- All five runs pass every required step, with the same number of tests as Apple
  silicon.
- Every Mac job starts within 5 minutes.
- The median time from push to green is 50 minutes or less.

A failure that already has its own flaky-test bead may be rerun once. Any other failure
means the trial failed; do not change tests to make Intel pass.

Record the five runs in `docs/develop/ci.md` either way. If adopted, also document:

- **The gap.** When the landed files match a green precommit check, `--landed` ends at
  once, so nobody watches the Apple silicon run on `master`.
- **The way back.** Switching to `macos-26` is a one-line change. GitHub plans more
  Apple silicon capacity for January and February 2027, and macOS 26 is the last Intel
  version.

Render fixtures for the docs still come from Apple silicon, because `docs_media.py`
reads only green `master` runs.

## Landing

The land agent checks the goal against landings that happened during this epic, without
waiting for more. For each one it records the number of precommit runs, any quota or
deadline stops, and the total wait. It adds a short before-and-after table to
bob-mac-capture's `docs/develop/ci.md`.

It files follow-ups through `/sase_new_task`:

> [!decision] speedup_task Make the Mac tests faster: replace the `fake-bob` shell
> process in panel tests, remove fixed sleeps, then run the two shards side by side.

> [!decision] mac_hardware Plan a dedicated Mac that `macos-ci-check` reaches over
> Tailscale. Never register it as a GitHub runner, because these repos are public.

If `bob-cli-13a` is still open, the land agent records its return with a landed commit
before closing this epic.

## Not in this epic

- **bob-cli's own Mac jobs.** They miss runners too, but Mac Capture agents do not wait
  on them.
- **A shared watcher for `master`.** It could replace the per-agent `--landed` check,
  but Bryan has just decided to keep that check.
