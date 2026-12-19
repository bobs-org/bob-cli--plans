---
tier: tale
title: Remove canceled, stopped agents from Obsidian’s Running queue
goal:
  Reconcile a stopped worker with its canceled SASE bead so the Bob dashboard and status
  bar stop counting it without changing the task.
size: medium
proposed_by: bbugyi200.athena.bob-cli-115
proposed_with: codex/gpt-6.3-astra
bead: bob-cli-115
create_time: 2026-12-19 15:52:18
status: wip
---

- **BEAD:**
  [bob-cli-115](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-115/README.md)

# Remove canceled, stopped agents from Obsidian’s Running queue

## Outcome for bob-cli-115

When Bryan stops a planner or direct worker and cancels its SASE bead, the bridge can
lack a final verdict. The next successful dispatch harvest should retire that stale
delegation. Its Agent Note should say **Dropped** with reason `bead canceled`. After
normal sync, the row leaves `dash_agents` and the desktop Running count falls by one.
The bound Bob task and its history stay intact. No extra Drop gesture or manual repair
is needed.

## Evidence and ownership

- The screenshot highlights `sase-21h` as Checking, last seen 2h 40m ago, beside a live
  epic. On December 19, 2026, `bob agents show -a sase-21h -f json` still showed a
  dispatch plan in `running` last observed at 17:31:24 UTC. Its request digest matches
  the bead’s external reference. The bead closed `canceled` at 17:32:39 UTC with no
  child plan. SASE shows the worker dismissed.
- The bridge’s named lookup succeeded with zero live workers, `is_live=false`,
  `is_done=false` and no wait or gate. Session completion was `unknown` with no outcome.
  At `sase-bob` revision `960159a`, replaying those facts or a missing completion
  against the in-memory harvest harness left both plan and enforced direct requests
  `launched` with a `running` note. Explicit host failures already leave Running.
- `bob-plugins` groups cached state in `244a-plugin-agents-dash-model.js`. Checking is a
  freshness label. Replaying the screenshot with the existing dashboard and status-bar
  helpers yielded two running entries, then one when only the stopped entry changed to
  `dropped`. Bob already supports dispatch updates to that terminal state in
  `src/native/agents/note.rs`.

Use `/sase_repo` and run
`sase repo open sase-bob -r "Implement canceled dispatch reconciliation for bob-cli-115"`.
Work only in the returned source checkout for the implementation, tests and dispatch
documentation. One coder can make and verify this change. Per
`decisions:decision-rules-are-read-at-planning-time`, the Bob roster was checked.
Preserve `decisions:task-lanes-are-sticky` by leaving task lanes alone. Keep the Bob CLI
contract, plugin, SASE core and vault unchanged.

## Implementation

1. In `tests/test_harvest.py`, reproduce the incident first with `Harness`,
   `claim_plan()`, an acknowledged launch and a real Running harvest in the fake vault.
   Include a grant-backed request. Then seed the stopped named lookup above, close the
   fake sponsor with resolution `canceled`, and seed a bare unknown host verdict. Show
   that the current code keeps the row running. Cover the identical direct path with
   `_enforced(h)`.
2. In `src/bob_sase/harvest.py`, share a narrow cancellation fallback between
   `Harvest._map_plan` without a child and `_map_enforced` for direct work. Apply it on
   a missing or inconclusive completion where harvest would otherwise preserve the stale
   observation. Require an already launched request and its own closed `bob` bead with
   explicit `CANCELED_RESOLUTION` from `sase_api.py`. Check the bead ID and request
   external reference. Keep the existing generation, capability, privacy, duplicate and
   lookup guards. A successful named lookup with no live worker can include a definite
   miss. An unavailable lookup must defer. Do not require a `done.json`, a positive
   `is_done`, or an elapsed-time threshold.
3. Protect current activity. A live worker, pending question or gate, recorded wait or
   handoff, or a definitive session verdict keeps its existing handling. Respect the
   validated issue tree before applying the fallback. For the direct case, check for a
   matching child only on a cancellation candidate if the ordinary handoff check has not
   already done so. Defer on unavailable or malformed tree evidence. Preserve child epic
   and lander precedence, research clan handling, manual binds, launch reconciliation
   and prelaunch Drop. A closed Bob task, an old observation, or absence of host facts
   alone never proves cancellation.
4. Use the existing request-scoped `_write_note` and writer-pinned `dispatch_update` to
   write `dropped` with the fixed reason. Clear obsolete gate and progress as
   appropriate. Keep the actual last sighting and let Bob apply its normal terminal
   timestamp rules. Do not manufacture a return, host outcome or failure alert. Only
   after a successful update, mark `bead_settled="closed"` before transitioning the
   ledger to `S.DROPPED` with the same reason so `LaunchDesk._follow_through` cannot
   re-close the sponsor. Keep transient errors and stale-generation refusals retryable.
   Preserve the existing missing-note policy and recovery via card reactions if
   interrupted after the note write. Do not reuse the prelaunch `_drop_closed` path,
   cancel a gate, revoke a grant or submit work. Count this once in the existing
   `harvested` metric.
5. Update the Harvest rules in `sase-bob/docs/dispatch.md` to describe the canceled
   sponsor exception, how existing rows recover on a normal tick, and when Checking
   remains appropriate. No migration or live repair command.

## Verification and delivery

- Parameterize the regression for a missing completion and a bare unknown. Exercise an
  immediate cancellation and a previously stale note. Assert the note and ledger agree,
  the last sighting and task are unchanged, and another tick produces no duplicate
  write, close, launch or notification. Inject a failed update then retry. Cover a
  mismatched request, unavailable lookup, active worker, gate, and child work. Retain
  coverage for an open bead with stale evidence, done with return, and an explicit
  failure.
- Use the checkout’s Python 3.12+ dev environment and fake services. Run focused pytest
  coverage for `tests/test_harvest.py`, `tests/test_grant_harvest.py`,
  `tests/test_reactions.py` and `tests/test_launch_gate.py`, then the repository’s full
  lint, type and test gate following its README and Justfile. Confirm the check runs
  against `sase-bob`. Check the diff and include this checkout in the SASE final
  declaration.
- For a read-only UI check, open `bob-plugins` through `/sase_repo` and use
  `scripts/test-ledger-tools-agents-dash.cjs` helpers with synthetic notes. Compare the
  stale row plus a live epic before and after the transition. Verify the Running queue
  and status bar both go from two to one and the epic remains. Never edit vault files,
  deploy a plugin, run a live dispatch tick, or change the example bead. Distinguish
  fixture verification from live observation in the return.
- After the approved fix is verified, record the sponsoring bead’s return with
  `sase bead return bob-cli-115 -o done -s '<summary up to 160 characters>' -v '<how to check the queue and count, up to 240 characters>' -e <commit SHA, SASE ref or HTTPS URL>`.
  Use `-n '<reason>'` in place of `-e` if no evidence target exists. Then run
  `sase bead close bob-cli-115 --note "<what you verified>"`.
