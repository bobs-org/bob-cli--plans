---
tier: tale
title: Keep interrupted Mac CI snapshots recoverable
goal:
  The gate cancels late-appearing runs or preserves the branch and recovery
  instructions, and bob-cli-13b closes with verified cleanup.
size: small
proposed_by: bbugyi200.apollo.bob-cli-13b.land
proposed_with: codex/gpt-6.3-astra
bead: bob-cli-13b
create_time: 2026-12-23 08:01:39
status: wip
---

- **PARENT:**
  [202612/mac_ci_wait_loops.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/mac_ci_wait_loops.md)
- **BEAD:**
  [bob-cli-13b](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-13b/README.md)

# Keep a newly pushed Mac check recoverable when discovery lags

Finish and close `bob-cli-13b` in this tale. The lander reviewed all four closed phases
and intervening changes through bob-cli `a9c365192` and bob-mac-capture `f874cef9`. The
last CLI change concerned dispatch writes. The lander's `just check` passed on
`2152ba174`. The one-Mac workflow, quota handling, reruns, joining, rebase proof, Intel
decision, landing measurements and follow-up triage are accounted for. Only cleanup
while one or more expected run IDs are unknown needs repair.

## Reproduce the missing cancellation

Read `sase bead read bob-cli-13b -r "Check landing notes and new evidence"` and reread
on any change notice. Open `bob-mac-capture` with `/sase_repo` and read its AGENTS.md.
Check later commits touching the two gates and their tests. Use `/sase_memory_read` for
the docs, artifact and bead rules. Recheck `sase-235` and `bob-cli-125.1` for
overlapping repairs before editing either copy, as required by the original plan. The
lander's offline example is available with
`sase artifact read file:explicit:002e2194a767bd5691760aa7 "Reproduce the missed cancellation"`.

In both copies of `test_macos_ci_check.py`, extend the controlled-clock `WorldTests`
signal case. Set `world.interrupt_after_push = True` and give one planned run
`listed_after=5`. In a separate case, refuse discovery with a quota 403 after the push
until well beyond the cleanup budget. Today both cases exit 2, delete the branch and
leave the invisible run alive. The immediate-listing control cancels correctly.

## Repair cleanup of this invocation's snapshot

Change `scripts/dev/macos-ci-check` and the identical Mac `Scripts/macos-ci-check`.
`cancel_unfinished` calls `Follow.discover` only once. `Track.unfinished` is false
without an ID, so `clean_up` can treat an inconclusive search as success.

1. Retry incomplete discovery during the existing bounded cleanup interval, allowing
   time to cancel known jobs and verify ref deletion. Honor quota headers and retry
   spacing. Use one deadline for the entire cleanup. Keep identity checks on workflow,
   push event, SHA and branch. Never guess an ID.
2. If a newly visible owned run is unfinished, cancel it. Still cancel known owned runs
   if another workflow remains unknown. When a live run cannot be ruled out because the
   check was interrupted or discovery failed, keep the owned ref, exit 2 and explain how
   to recover. Include repo, branch, SHA, missing workflows, a branch-scoped run lookup
   and safe cancellation and deletion instructions. Print the URL and exact cancel
   command for known stuck IDs. Preserve cleanup on a confirmed failed push, an absent
   ref, finished runs and successful cancellation. Never delete a moved ref.
3. Cover both the one-workflow Mac case and the two-workflow bob-cli case. Assert the
   order of cancellation and deletion, bounded time on persistent failure, useful
   recovery output, and no change to joined or landed runs. Keep the ordinary
   empty-list, wrong-identity, push-failure and real signal tests meaningful. In
   bob-cli, let the first run be visible and refuse the second run's jobs request after
   it appears in the listing. Currently the first is cancelled and the branch disappears
   with the second still running. Verify both partial cleanup and recovery. Distinguish
   an ordinary full discovery window with successful empty responses from a failed or
   interrupted search.
4. Update the cleanup text in both scripts and both source `docs/develop/ci.md` pages.
   Keep the Mac landing comparison. Never edit the mounted copy.

Leave `--landed`, `--fresh`, clean rebase reuse, Intel rejection and all CI coverage
intact. No new agent rules, hardware work, Swift or release changes. The governing
boundaries remain `decisions:mac-capture-is-a-thin-client`,
`decisions:bob-cli-releases-ride-a-daily-train` and
`decisions:mac-bob-comes-from-ci-builds`.

## Verify on the working files

Run both complete offline gate suites together, then compare the scripts and the suites
pairwise with `cmp`. Run the combined `just docs-check` with `BOB_CLI_DIR` pointing at
the CLI checkout and the Mac docs mounted from the opened checkout. Run `just check` in
bob-cli. Never run `just check-full`. Use `/sase_monitor` for live Mac checks with
`--timeout 6h`. Run `Scripts/macos-ci-check` before landing the repair. Do not wait for
this tale's commit, push or CI result to close.

Handle post-push verification independently of the closeout below. For the lander's
earlier Mac docs push, find the commit that added the landing table with
`git log -S 'What changed for landings' -- docs/develop/ci.md` and run
`Scripts/macos-ci-check --landed <docs-rev>` through `/sase_monitor`. Arrange
`Scripts/macos-ci-check --landed` for the repair's push through `/sase_monitor` only
after the closeout.

## Finish the landing in the same turn as the repair

1. Recheck all four phases are done and the linked plan is
   `plan:202612/mac_ci_wait_loops.md`. Read it with `sase artifact read` and open
   `plans` with `/sase_repo` for the eventual edit. Recheck intervening gate changes and
   the lander's comparison in Mac `docs/develop/ci.md`. Run
   `sase bead epic-symbols bob-cli-13b`. Resolve every listed exemption by wiring,
   privatizing, applying an appropriate non-test pragma or deleting the symbol. Re-key
   only for a later open bead that still needs it.
2. Close with `sase bead close bob-cli-13b --note "<verification>"`. Include the actual
   test results, discovery repair, intervening changes, unchanged landed rule, green
   rebase and Intel verdict. Cite the 20 landings in
   `file:explicit:b135701da5158b0409352cb2` and repeat the lander's outcomes in the
   close note. Speedup is `bob-cli-14a`. Phase 1 notes 1, 4 and 6 went to `bob-cli-14b`,
   a +1 on `bob-cli-141` and `bob-cli-14c` respectively. Phase 3 notes 2 and 6 went to
   `bob-cli-14d` and `bob-cli-14e`. Phase 4 note 3 went to active `bob-cli-133.1` for
   its own held-list test and `bob-cli-14f` for the unrelated alias tip timeout. No
   hardware task or rule edits per review. If refused, address the named blocker and
   retry normally. Never force a successful landing.
3. Run `just symvision` if the recipe exists, then set only `status: done` in the
   original plan's frontmatter at `202612/mac_ci_wait_loops.md` in the opened plans
   checkout. Confirm with `sase bead read bob-cli-13b -r "Need the parent link"`. There
   is no parent. The research task `bob-cli-13a` already returned and closed. Finish
   through `/sase_final` for all edited repositories.
