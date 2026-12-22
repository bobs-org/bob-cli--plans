---
tier: tale
size: medium
title: Finish machine routing for agent tasks and close bob-cli-122
goal:
  A task moved to another machine before its agent starts is dropped once and never runs
  twice, the Live Preview speed regression is gone, and epic bob-cli-122 is closed.
proposed_by: bbugyi200.apollo.bob-cli-122.land
proposed_with: claude/opus
bead: bob-cli-122
status: done
---

- **PARENT:**
  [202612/agent_machine_routing.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/agent_machine_routing.md)
- **BEAD:**
  [bob-cli-122](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-122/README.md)
- **AGENTS:**
  - [bbugyi200.apollo.bob-cli-122.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-122.land.md)
- **COMMITS:**
  - [38ee9ba](https://github.com/bobs-org/bob-plugins/commit/38ee9bab7fcade890ae6659e62a6fdad7bb89a8c)
    — fix(bob-ledger-tools): restore line marks on every task anatomy row

# Finish machine routing for agent tasks and close bob-cli-122

## Context

Epic `bob-cli-122` lets Bryan address an `#agent` task to athena or apollo. All eleven
phases landed. The landing review checked every phase against the code, and found the
work in bob-cli, Bob Mac Capture and the host config complete. Three kinds of epic work
remain, in two repositories:

- **sase-bob** (`gh:bobs-org/sase-bob`): one bug that can run a task twice, routing code
  without tests, two outdated end-to-end tests, and text that still says "athena only".
- **bob-plugins** (linked repo): a Live Preview slowdown and an outdated bundle size
  limit. Each fails one test in the plugin suite.
- **The epic itself**: it has to be closed. No other agent will do that after this tale.

Open both repositories with `/sase_repo`. bob-cli needs no source change.

Governing decisions:

- `decisions:machine-owns-agent-request`: one machine owns each request, and updates to
  a claimed note check that note's `dispatch_host`, not the task.
- `decisions:task-owned-sase-blocks` and `decisions:capture-edits-sase-blocks`: the
  recipe fence keeps its shape. Nothing here writes fences.
- `decisions:task-block-anatomy`: the bob-plugins change keeps the task layout as it is.
- `decisions:bob-cli-releases-ride-a-daily-train`: no version or changelog edits in
  bob-cli.

## Part 1: sase-bob

### 1a. Drop a moved task whose launch was already granted (bug)

In `src/bob_sase/harvest.py`, `_reconcile_grant` sends a request that has a grant but
has not started to `_recheck_waiting_grant`. If the task has since moved to another
machine, that puts the request on hold and leaves its bead open. After about 48 hours
the bead goes to triage as ready, and approving it would run the work twice. The epic's
plan forbids a hold here. Approved launch is the live mode on both machines, so this is
the normal path.

Add this to `_reconcile_grant`, straight after the `_closed_before_launch` block and
before the comment "Proof wins over proc state":

```python
        if not possibly_running:
            moved = self._moved_before_launch(request, live=False)
            if moved is not None:
                self._drop_moved(request, moved)
                return None
```

`_drop_moved` already revokes the grant, cancels a gate, drops the request and settles
the note. The next tick's follow-through closes the bead. The landing review tried this
change with the fake vault and saw all four results. The unit suite had no new failures.

### 1b. Make the fake vault check what bob checks

In `tests/fakes/fake_vault.py`, `dispatch_update` looks up the note's task and refuses
when that task belongs to another machine. Real bob checks the `dispatch_host` stored on
the claiming note (`src/native/agents/ownership.rs` in bob-cli). The fake therefore
refused the note update that real bob accepts. Record `dispatch_host` on claims in the
fake and check updates against it. A note without the field belongs to the default
machine.

### 1c. Test the routing paths

Epic note #10 traced a large share of the missing coverage to commit `f7aca8a`. Add unit
tests for these cases, using the `Harness` classes in `tests/test_grant_harvest.py`,
`tests/test_launch_gate.py` and `tests/test_machine_routing.py`. Set
`h.vault.machines = ("athena", "apollo")` and move a task by setting its `machine`.

| Case                                                                          | Expected result                                                           |
| ----------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| Granted, then moved; harvest or the gate stage runs first                     | Dropped, grant revoked, note `dropped`, bead closed next tick, never held |
| Gated, then moved                                                             | Gate canceled, request dropped, bead closed                               |
| Held (paused), then moved                                                     | Dropped, bead closed                                                      |
| Grant is already running when the task moves                                  | Keeps running; no drop                                                    |
| Revoking the grant fails                                                      | Request unchanged; retried next tick                                      |
| Drafted, then moved before the claim                                          | Dropped, no agent note                                                    |
| bob answers `wrong_machine` to a claim, an anchor, a refusal or a note update | That request is skipped or dropped; the tick goes on                      |
| Card reaction on a moved task                                                 | Reports the moved reason; launches nothing                                |

The code is in `harvest.py` (`_moved_before_launch`, `_drop_moved`, and the
`wrong_machine` branch of the note writer), `launch_gate.py` (`_hold`, `_drop_moved`,
and the `wrong_machine` recheck), `draft.py` (`_drop_moved` and the claim refusal),
`intake.py` and `reactions.py`.

### 1d. Update two end-to-end tests

- `tests/e2e/real_sase_gateway.py`: after `pair`, the stored value is now
  `{version, gateways: [{url, deviceId, token, ...}], defaultKey}`. Take the row whose
  `url` is the gateway under test as `self.credential`. Keep every token-leak assertion.
- `tests/e2e/test_crash_suite.py::test_two_writers_refuse_then_busy`: another machine
  now skips a request it does not own. Expect that tick to be `ok` with one foreign
  line, and check that the note's bytes are unchanged and that there are no requests and
  no beads. Keep the busy-lock assertion.
- Add one crash-suite test in which a gated task moves to apollo. The request is
  dropped, its note says `dropped`, its bead is closed on the next tick, and nothing
  launches.

### 1e. Correct the messages and docs

- `src/bob_sase/sase_block.py`, `_dispatch_directive_refusal`: name the machine written
  in the retired directive, so `%dispatch:apollo` answers "write %sase:apollo instead".
  Fall back to the request's own machine when the directive names no configured one.
- `src/bob_sase/scan.py`, the `wrong_machine` refusal: say `belongs to <machine>` when
  the task still has `#agent`, and keep "add #agent to run there" only when it does not.
  Update the row in `docs/commands.md`.
- Replace text that says one host dispatches. Any machine listed in bob's
  `agents.machines` runs the tick for the tasks it owns, and `agents.writer` is the
  default for tasks that name no machine. `not_writer` means this host is not a
  configured machine or the default is unset. `wrong_machine` means another machine owns
  the task.
  - Code: `src/bob_sase/default_config.yml` (the "athena only" comments and the routine
    and job descriptions), `health.py` (`dispatch.writer`, and `dispatch.routine`, which
    says "ships disabled until rollout enables it" even where it is enabled),
    `harvest.py` `_notify_not_writer`, and the docstrings in `tick.py`, `intake.py`,
    `bob_client.py`, `claim.py` and `models.py`.
  - Docs: `docs/dispatch.md`, `docs/bob-contracts.md`, `docs/commands.md`.

## Part 2: bob-plugins

Run `npm ci` first. Edit `src/` files and build; never edit a generated `main.js`.

### 2a. Fix the Live Preview regression

Commit `d838d338` made `buildTaskAnatomyDecorations` in
`plugins/bob-ledger-tools/src/264-plugin-task-anatomy-marks.js` skip every row that is
not a recipe opener or a log header. Those rows lost their line attributes, and the
"task-structure providers" test fails.

1. Delete `if (!widget && row.role !== "log-header") continue;`.
2. Change `if (claimed || onCaret) continue;` to
   `if ((!widget && row.role !== "log-header") || claimed || onCaret) continue;`.

Leave the test's `anatomyRoles.has("link")` assertion alone. The landing review measured
the test file by itself: it fails without this change and passed twice with it. Epic
note #8 records that all 12 real-Obsidian cases also pass with it.

Run `npm run build`, raise the `bob-ledger-tools` manifest by one patch version, and run
`npm run docs:gen`.

### 2b. Reset the bob-sase bundle limit

`plugins/bob-sase/main.js` is 92,976 bytes and its limit is 81,958. The landing review
read the growth: it is the approved machine pill, the fence parser and the card badge.
In `scripts/plugin-bundle-budgets.json`, set the `bob-sase` entry to `bytes` 92976,
`ceiling` 97625 and `sha` `6cf09c9cf3499082` (the first 16 hex digits of the file's
SHA-256). Recompute all three if that file has changed since. Change no other plugin's
entry. Add the reason to `docs/develop/editor-performance.md`.

## Checks

Run independent suites side by side. Run the plugin CPU-budget tests alone, because they
fail when other tests share the machine.

- **sase-bob**: `sase tool run check`, then the crash suite with a debug build of bob in
  `BOB_E2E_BIN`. Run the gateway tests as `tests/e2e/README.md` describes, with a
  `sase_gateway` built from sase-core and this turn's bob-plugins checkout. If that
  binary cannot be built, say so in the close note.
- **Known sase-bob failures that this tale does not own**: eight tests with outdated
  hold reasons (`bob-cli-126`), three research tests (`bob-cli-11a`), and one switch
  test (`bob-cli-11q`). Without those fixes the 90% coverage gate may also stay just
  short: it was 89.44% before this work. No other failure is acceptable. Report the new
  figure.
- **bob-plugins**: `npm run build:check`, `npm run validate` and `npm test`, all
  passing.
- **bob-cli**: `just check` only if a file there changed. Do not run `just check-full`.

Then deploy the plugins to apollo's vault from the bob-plugins checkout with
`bob plugins sync --repo "$PWD" --no-pull`. If it refuses to overwrite another
checkout's deploy, do not pass `-F`; report the refusal instead.

## Closeout

Do this in the same turn as the code. Do not wait for a commit, a push or CI.

1. Run `sase bead epic-symbols bob-cli-122`. It listed nothing at review time. If an
   entry has appeared, resolve it, or re-key it to an open bead that still needs it.
2. Close the epic, adding this tale's test results to the note:

   ```bash
   sase bead close bob-cli-122 --note "Verified all 11 phases against the code and the plan. Follow-ups are in the landing review note: bob-cli-135 to bob-cli-139 filed, +1 on bob-cli-130, the rest fixed or declined with reasons. This tale fixed the granted-then-moved hold, the routing tests and wording in sase-bob, and the Live Preview regression and bundle limit in bob-plugins. Results: <results>"
   ```

   Never pass `--force`. If the close is refused, fix what it names and close again.

3. Run `just symvision` in bob-cli.
4. Set `status: done` in the frontmatter of `plan:202612/agent_machine_routing.md`, at
   the PLAN path that `sase bead read bob-cli-122` prints. Change nothing else in that
   file.
5. The epic has no parent bead, so nothing else needs closing.

End with a report to Bryan that names the two steps only possible after the commits
land:

- Update sase-bob on athena and apollo, so the double-run fix is live there, and on the
  Mac.
- Run `bob plugins sync` on the Mac to get the Live Preview fix.

## Out of scope

The follow-ups already filed (`bob-cli-130`, `bob-cli-135` to `bob-cli-139`), the known
sase-bob failures above, any Mac Capture change, and any memory edit.
