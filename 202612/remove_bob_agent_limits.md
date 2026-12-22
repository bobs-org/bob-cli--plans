---
tier: tale
title: Remove the daily cap and review hold from sase-bob
goal:
  "An #agent task starts no matter how many agents ran today or how many returns are
  waiting for review."
size: medium
proposed_by: bbugyi200.athena.1pl
proposed_with: claude/opus
bead: bob-cli-123
create_time: 2026-12-21 19:07:00
status: wip
---

- **BEAD:**
  [bob-cli-123](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-123/README.md)

# Plan: Remove the daily cap and review hold from sase-bob

## What changes for Bryan

An `#agent` task starts no matter how many agents ran today or how many returns are
waiting for review. The rows `12 returns await review` and `daily cap of 12 reached`
stop appearing, and existing ones clear themselves.

**Tasks that are waiting now will launch on their own.** At planning time that was
three: `bob#^fix-notes-capture`, `bob#^fix-ci-somehow`, and one in `sase.md`. Remove
`#agent` from any you no longer want before approving.

## What is wrong today

There are two limits, and each exists in two places. All four have to go, or tasks stop
at the next one.

| Limit       | sase-bob (`bob_sase.dispatch`) | Core SASE (`bead.approved_launch`) | State at planning time |
| ----------- | ------------------------------ | ---------------------------------- | ---------------------- |
| Daily cap   | `daily_cap: 12`                | `daily_cap: 12`                    | 11 used in sase-bob    |
| Review hold | `unreviewed_hold: 8`           | `unreviewed_hold: 8`               | 12 waiting, so blocked |

- The screenshot shows the review hold, whose limit is 8. Its "12" is the number of
  returns waiting. The daily cap is the one configured to 12, and it was one request
  from blocking too.
- The hold does look broken. It counts every agent note in `review` or `review_thin`,
  including manual binds and notes whose task is already closed. The Obsidian status bar
  leaves those out, so it showed 4 while the hold saw 12.
- Core matters because athena runs with `approved_launch: true`. If only sase-bob
  changed, tasks would be claimed and then held in core as `review backlog`.

## What still limits agents

These stay, because they pace launches rather than block work:

- SASE's host-wide `max_running_agents` (10).
- Five launches per pass, in sase-bob and in core.
- `batch_gate_over`, `sase bob dispatch pause`, and the `enabled` switch.

## Step 1: Lift core's limits (chezmoi)

Open `chezmoi` with `/sase_repo`. In the shared `home/dot_config/sase/sase.yml`, set:

```yaml
bead:
  approved_launch:
    daily_cap: 1000000
    unreviewed_hold: 1000000
```

Core has no "off" value: anything below 1 falls back to 12 and 8, and its evaluator
reads these as 32-bit numbers. Say that in a short comment. The shared file covers
athena now and apollo once its dispatch is enabled. Core's shipped defaults stay as they
are for other SASE users.

Do this first, so nothing sase-bob releases gets held in core.

## Step 2: Remove the limits from sase-bob

Open `sase-bob` with `/sase_repo` and start from the latest `main`.

- **Config** (`config.py`, `default_config.yml`, `config.schema.json`): remove
  `daily_cap` and `unreviewed_hold`. Treat them as retired keys, as `10f461a` did for
  `dispatch_ok`: accepted, ignored, one warning each, and marked deprecated in the
  schema.
- **Intake** (`intake.py`): remove both checks from `_qualify`, their refusal helpers,
  and the review count. A task already refused for either reason must clear its row and
  get reserved on the next tick.
- **Launch gate** (`launch_gate.py`): remove both checks from `recheck` and drop its
  `caps` argument, including the call in `harvest.py`. Keep the reasons `daily cap` and
  `review backlog` in `TRANSIENT_HOLDS`, so requests held before the upgrade still
  resume.
- **Redo** (`reactions.py`): remove both checks, so "request changes" is not blocked
  either.
- **Ledger** (`ledger/store.py`): `reserve` and `reserve_redo` stop taking `daily_cap`,
  and `BudgetExhaustedError` goes away. Keep the `budget` table as a plain count of
  requests per day, so no migration is needed. Attached claims still do not count.
- **Status** (`harvest.py`, `commands.py`): `sase bob dispatch status` prints
  `today   11 requests (2026-12-21)`. In JSON, `budget` keeps `day` and `used` and loses
  `left` and `cap`; bump that payload's `schema_version` to 2.
- **Source report** (`tick.py`): keep sending the review count to core, because its
  report API requires one. It no longer blocks anything here.
- **Docs**: update `docs/dispatch.md`, `docs/commands.md`, `docs/bob-contracts.md`,
  `README.md`, and the module docstrings. Mention the two core settings in
  `docs/dispatch.md`, since a host with core's defaults would still be held.

Tests should replace the old cap tests with these cases:

- More than 12 requests in one day, with more than 8 returns waiting, all get reserved.
- A task carrying either old refusal row clears it and gets reserved.
- A request held as `daily cap` or `review backlog` resumes.
- A redo goes through under the same conditions.
- A config that still sets the retired keys loads, with one warning per key.

Run the repository's full check and its e2e suite. The suite needs a debug `bob` whose
requests schema matches sase-bob's; bob-cli `master` is already at 3, so build an older
revision if 122.3 has not landed. Commit with
`feat(dispatch)!: remove the daily cap and review hold`.

## Working around bob-cli-122

Phase `bob-cli-122.3` is changing the same sase-bob files, and `bob-cli-122.7` installs
the result.

- Read both beads and sase-bob's `main` before starting, and again before landing. If
  122.3 landed first, rebase and keep all of its owner checks.
- Add a note to `bob-cli-122`: the limits are gone, so its `daily_caps = each` decision
  no longer applies. Its tests that count one budget debit per request still hold.

## Step 3: Deploy on athena

Approving this plan authorizes committing and pushing both repositories during the turn
with `/sase_git_commit`, because the live check needs landed commits.

1. Run `chezmoi update -a --force`, as that repository requires.
2. Check that the installed `bob agents requests` schema is the one sase-bob's `main`
   requires. Today both are 2, and 122.3 raises sase-bob to 3.
3. **If they match,** fast-forward the primary sase-bob checkout. It is an editable
   install and each tick starts a new process, so nothing needs reinstalling.
4. **If they do not match,** do not update sase-bob, because intake would stop. Instead,
   set `bob_sase.dispatch.daily_cap` and `unreviewed_hold` to 1000000 in the same shared
   `sase.yml`, which the installed version still reads. Add a note to `bob-cli-122.7` to
   remove those two keys when it updates sase-bob.

Apollo needs nothing here. It does not run dispatch yet, and 122.7 updates it.

## How to check it

- `sase bob dispatch status` shows the last tick as `ok`, with no cap unless the
  fallback in step 3 was used.
- Within about ten minutes, no `⚠️ AGENT:` row in the vault mentions a daily cap or
  waiting returns, and tasks still tagged `#agent` have an agent link.
- `sase bead approved-launch dry-run` shows no grant held for `review backlog` or
  `daily cap reached`.
- `sase bob doctor` reports no new problems.

Only read the vault; never edit it. Then record the return on `bob-cli-123` with the
commits as evidence.

## Out of scope

- **bob-cli.** It only writes the row text it is given. Its tests use these phrases as
  sample text and stay as they are.
- **An "unlimited" setting in core SASE.** The large numbers do the job without a core
  release.
- **The mismatch between the status bar's 4 and the 12 notes.** It blocks nothing once
  the hold is gone.
