---
tier: tale
title: Never offer to step a REVIEW task down
goal:
  A due keep on a started task whose agent waits on Bryan just confirms it. The decay
  card never opens for it, and bob, Ledger Tools, and Navigation Hotkeys agree on that.
size: medium
decisions:
  streak:
    ask: What should a keep in REVIEW do to the task's keep count?
    choices:
      hold:
        Preserves the count without a prompt or log entry. Counting resumes after REVIEW
      restart: Clears the count on a due keep without a prompt or log entry
      count:
        Asks why and logs each keep. After REVIEW the card opens only if the limit is
        reached
    default: hold
    why:
      Waiting on you says nothing about stalled work. Unblocked tasks already work this
      way
    answer: hold
  memory_record:
    ask:
      Record that REVIEW tasks do not decay, and mark the two older records it narrows?
    default: true
    memory:
      - decisions:review-tasks-do-not-decay
      - decisions:task-decay-is-one-ladder
      - decisions:review-walks-in-its-own-group
    corrects: decay, and Alt+F, Alt+N, and Alt+P act as they do on a PENDING row
    answer: true
  memory_glossary:
    ask: Correct the Task Decay and Keep Streak glossary entries?
    default: true
    memory:
      - glossary:task-decay
      - glossary:keep-streak
    corrects: A rung's N+1th due keep writes nothing and opens the
    answer: true
proposed_by: bbugyi200.apollo.bob-cli-1al--review
proposed_with: codex/gpt-6.3-astra
bead: bob-cli-1al
decided_by: reviewer
decided_via: tui
create_time: 2026-12-29 17:49:53
status: wip
---

- **BEAD:**
  [bob-cli-1al](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-1al/README.md)

# Never offer to step a REVIEW task down

## What you get

Today, `Alt+F` on a returned task that you have kept twice opens the decay card and
offers to move it to Next. The task is not stalled. It is waiting for your answer to its
agent.

With Bryan's two-keep limit and the proposed `hold` choice, the first two rows change.

| `Alt+F` on a due `[/]` task      | Today                          | After                                  |
| -------------------------------- | ------------------------------ | -------------------------------------- |
| Agent waits on you, kept 2 of 2  | Opens the decay card           | Confirms it: `in review · not counted` |
| Agent waits on you, kept 0 or 1  | Asks why, counts, logs         | Confirms it: `in review · not counted` |
| Agent still running, or no agent | Asks and counts, then the card | No change                              |
| Bob cannot read the agent note   | Asks and counts, then the card | No change                              |

- `Ctrl+Alt+F`, counted `N<Alt+F>`, and Task Link keeps follow the same rule. A counted
  batch no longer skips a REVIEW task with `needs a decision`; it confirms it.
- The task leaves today's walk. `Alt+F` stays and `Ctrl+Alt+F` advances once. Keep the
  usual walk journal event in the row's actual group.
- The leaf mark and `· decide` disappear from REVIEW tasks. The tooltip stops saying
  `Bob asks at 2` there.
- Next and Ready tasks still decay, even when an agent waits on them. They are not in
  the REVIEW lane.

> [!decision] streak = hold The keep stamps `[fresh::]` and leaves `[keeps::]` as it is.
> A task kept twice before its agent returned still shows 2 afterward, so the first due
> keep after you answer the agent can open the card.

> [!decision] streak = restart The keep stamps `[fresh::]` and removes `[keeps::]`, as
> other human stamps do. The notice reads `in review · count restarted`. A task you
> answer without keeping it first is not restarted, because Bob writes only when you
> press a key.

> [!decision] streak = count Both waiting rows ask why, increment up to 999 and log,
> even past the allowance (`kept 5× in WIP`). Esc writes nothing. After REVIEW the usual
> limit applies again.

With `hold` and `restart` the keep adds no Rotten Log entry. Changing the agent note
alone never changes the count.

## The rule

**A `[/]` task in REVIEW never decides.** REVIEW is the existing lane rule:
`plan_budget::review::is_in_review` in bob, `api.isInReview` in Ledger Tools. Both rest
on one waiting-agent lookup. Reuse it; do not write a second one.

Three points are easy to miss:

1. **The walk group is not the lane.** An email task with a newer reply walks in GMAIL
   even while its agent waits. It is in the REVIEW lane, so it must not decide either.
   Testing for the `in_review` tier alone would miss it.
2. **Marks do not use the overlays.** `freshnessMarkResolution` calls
   `freshnessEvaluate` directly, so the leaf would stay on REVIEW rows unless it is
   fixed too.
3. **The answer can change while a card is open.** If the agent returns first, choosing
   a step must write nothing.

`decide` still means a choice is due. Keep the `bob freshness` schema at 19 and the
freshness namespace at 17. The public fields keep their types. The commit needs no `!`.

Governing decisions: `decisions:task-decay-is-one-ladder` (narrowed),
`decisions:review-walks-in-its-own-group` (claim 3 narrowed),
`decisions:review-is-read-from-the-agent`, `decisions:agent-walk-counts-waiting-tasks`,
`decisions:gmail-tasks-walk-in-their-own-group`,
`decisions:ref-tasks-walk-after-review`, `decisions:rotten-keeps-are-logged`,
`decisions:decay-decisions-are-available-immediately`,
`decisions:unblocked-tasks-resurface-as-ticklers` (the precedent for `hold`),
`decisions:answering-advances-the-walk`,
`decisions:task-log-entries-are-stamped-at-write`, and
`decisions:bob-cli-releases-ride-a-daily-train`.

## Work

### 1. bob-cli: `decide` and the shared vectors

- In `src/native/freshness/scan.rs`, `review_rows_with`, save the tier before loading
  mail. Use that base tier for both lookups. For `Pending`, reuse
  `waiting_on(...).agent()` (also behind `is_in_review`) even if mail regroups it. Drop
  the second evaluation. An invalid `agents:` config still gives no agent.
- `src/native/freshness/state.rs`, `overlay_in_review`: when `base_tier` is `Pending`
  and the row has an agent, set `decide = false`. Then regroup as now, only from
  `Pending`. A GMAIL row keeps its tier and its null `agent` in JSON. Leave `decide_for`
  alone, since it cannot see agents. Update the comments on `overlay_gmail`,
  `overlay_in_review`, the `agent` and `decide` fields, and `Counts::decide`.
- `tests/fixtures/freshness_in_review/vectors.json` is the shared contract:
  - **IR9** becomes "a waiting agent holds the decay question": waiting and kept 3 is
    `false`; waiting and kept 1 is `false`; no agent, a running agent, and a missing
    agent note, each kept 3, are `true`. Update its order and counts.
  - **IR17** uses IR7's newer reply. Two WIP rows kept 3 stay in GMAIL with no public
    agent. Only the running one decides. Next and rotten Ready at their limits with a
    waiting agent both decide. Pin `counts.decide` at 3.
  - Update the fixture README, both Rust test headers and §10 in `docs/freshness.md` to
    IR1–IR17.
- `in_review_tests.rs`: the test that turns the overlay off now expects one more
  difference. Check the evaluations, queue and `counts.decide` against the old answers,
  subtracting only decisions suppressed by a waiting agent on a `Pending` base.
- In `tests/cli/freshness.rs`, expect `counts.decide` 0, `queue[2].decide` false and no
  `- decide` on the `bob.md` row. With broken `agents:` the count stays 1.

### 2. bob-plugins: Ledger Tools

- In `112-freshness-in-review.js`, share one safe `waitingOf(row)` lookup between marks
  and the queue. In `freshnessApplyReviewOverlay`, check PENDING rows and deciding GMAIL
  rows from PENDING. A lookup failure changes nothing.
- When an agent waits, clear `decide` on a copy. Only PENDING moves and gains `agent`
  and `linkCh`. Remember a suppressed decision as `decideHeld` only in the full memo
  evaluation. Leave the per-note cache and public queue shape alone.
- In `freshnessReviewAgentsMoved`, also check GMAIL rows from PENDING with `decide` or
  `decideHeld`. For these rows rebuild only when `Boolean(waitingOf(row).agent)` differs
  from `Boolean(decideHeld)`.
- In `250-plugin-freshness-mark-model.js`, pass `reviewLaneWaitingOf()` to all three
  `freshnessMarkResolution` calls. In `130-freshness-marks.js`, check waiting WIP even
  below the limit and after a stamp. Keep the evaluated tier and dots. Clear `decide`
  and suppress the `Bob asks` clause in `freshnessMarkKeepsLine`, which uses card
  capability independently of `decide`. Keep helpers in `112` to stay under 1000 lines.
- In `180c-plugin-review-lane.js`, refresh marks when lane membership changes without a
  queue rebuild, such as a below-limit GMAIL row. A published memo already does this.
- Copy the vectors byte for byte to
  `plugins/bob-ledger-tools/scripts/fixtures/freshness_in_review/vectors.json`.

### 3. bob-plugins: Navigation Hotkeys

- `229-review-lane.js`: add a small reader over `getLedgerIsInReview` that says whether
  a live line is `[/]` and in REVIEW. Check the status first: `getLedgerIsInReview`
  reads any line as if it were `[/]`, so a Next task would otherwise match. Without the
  API the answer is no.
- In `520-plugin-lane-links-and-review.js` and `532-plugin-freshness-link-refresh.js`,
  pass `inReview` per target using its live line and source path. For Task Links use
  `group.path`. In `195-rotten-keep.js`, `classifyRottenKeepTarget` marks a REVIEW keep
  `held` only after the exact due, Today, same-day and unblocked checks.
- Guard both the single card trigger in `520` and `partitionFreshStampDecisionSkips` in
  `050-decay-planner.js` against held targets, even if an older queue says
  `decide: true`. Keep the other targets' decisions intact.
- Carry `held` on each target through `planFreshStampBatch` in
  `480-review-jump-and-nav-api.js`. It reconstructs the target, stamper argument and
  stamped result. In both notice loops handle uncounted held rows before the early
  check, even on a first stamp. Keep early, Today and repeat behavior unchanged.
- `530-plugin-freshness-refresh-and-decay.js`: `revalidateFreshnessDecayCard` and
  `reopenFreshnessDecayCard` refuse a line that is now in REVIEW. The user sees the
  existing "queue changed" notice and nothing is written.

> [!decision] streak = hold Set `counted: false`, use `keepLine` and show
> `in review · not counted`.

> [!decision] streak = restart Set `counted: false` and `keepsAfter: 0`. In the shared
> stamper in `520`, use `api.stampLine` only for held targets. Show
> `in review · count restarted`.

> [!decision] streak = count Run the ordinary counted dry run, prompt and log, even at
> the limit. Keep `held` independent of `counted`. In `buildRottenKeepPromptModel`, show
> the new count without promising a card next time or saying `keep 3 of 2`. Keep the
> normal counted notice.

Bump both plugin manifests and correct Navigation's description of WIP keeps. Run
`npm run build` and `npm run docs:gen`. Never edit a generated `main.js` or inventory.

### 4. Tests in bob-plugins

- In `test-ledger-tools-freshness-in-review.cjs`, adjust the "no agent lookup" test for
  the same exception as Rust. A GMAIL row at its limit flips `decide` both ways as its
  agent starts and stops waiting. Below the limit only the mark needs a refresh.
- Check editor and rendered marks below and at the limit. Keep the dots, lose the leaf
  and `Bob asks`. Answering the agent restores the tooltip and any due leaf without a
  task edit. Include GMAIL and a zero limit.
- In `test-navigation-review-in-review.cjs`, wire the top-level `api.isInReview` into
  the harness. Changing only `tier` misses the live check. Test both keep keys with the
  chosen streak rule, preserving landing and journal assertions. Other keys still match
  PENDING. Spy on the reason prompt before supplying a reason. For `count`, check the
  subtitle and that Esc writes nothing.
- Cover stale `decide: true` in a single keep, mixed batch and Task Link session.
  Confirm the REVIEW row and skip only ordinary at-limit targets in the batch. Test
  never-stamped WIP, early and Today keeps, Next with a waiting agent, missing
  `isInReview` (old behavior), and a return during an open card (no write or reopen).
- Feed the real Ledger queue and lane lookup from `freshness-regroup-harness.cjs` to
  Navigation. For each queued IR row compare the single card trigger with the vector's
  `decide`. Check the actual stamp and log for eligible REVIEW keeps, including GMAIL.
- Extend `scripts/obsidian-decay-ladder-e2e.cjs`, its `-lib.cjs` fixture and self-test.
  Wait for a linked agent to put a due WIP task with 2 of 2 keeps in REVIEW. Press
  `Alt+F`, verify a stamp and no card, then set the agent running and wait for PENDING
  on the next review day. Check the chosen row below. Teach `extractRottenLogBodies` to
  read minute stamps as well as legacy dates. Check log dates against write time, since
  `pinToday` only sets the review day.

| Choice  | After the REVIEW keep                         | Next due keep in PENDING |
| ------- | --------------------------------------------- | ------------------------ |
| hold    | Still 2, no prompt or log entry               | Card opens               |
| restart | Count absent, no prompt or log entry          | Counts 1, no card        |
| count   | Reason prompt, 3 keeps, one new WIP log entry | Card opens               |

### 5. Docs

- bob-cli: `docs/freshness.md` (intro, §2a counting and `decide`, §4 GMAIL and REVIEW,
  §§5–7 stamping, walk and JSON, §10 vectors and §11 marks), `docs/plan.md` ("The REVIEW
  lane" says decay treats a waiting task as PENDING),
  `docs/concepts/freshness-and-the-review-walk.md` (keeps that only stamp),
  `docs/guides/run-morning-review.md`, and `docs/reference/json-outputs.md` ("Answers
  and decay follow `base_tier`").
- bob-plugins: `docs/bob-ledger-tools.md`, `docs/bob-navigation-hotkeys.md`, and
  `docs/develop/plugin-apis.md`. Use v17 in the namespace table and bob-cli intro. Edit
  the plugin pages at their source, outside bob-cli's docs mounts.

### 6. Memory

Use `/sase_memory_write` for approved edits, then `sase memory init` and
`just docs-gen`.

> [!decision] memory_record Add `decisions:review-tasks-do-not-decay` with the lane
> rule, chosen streak behavior, fallback and Next/Ready exclusions. Give the other
> streak choices and testing the walk group as alternatives. Mark
> `task-decay-is-one-ladder` and claim 3 of `review-walks-in-its-own-group` superseded
> in part. Preserve the existing successor and accepted text. Add back-links saying what
> changed.

> [!decision] memory_glossary Add the REVIEW exception to Task Decay and Keep Streak,
> including the chosen count behavior. Link the new record only if created.

## Check and land

1. Open bob-plugins with `/sase_repo` and follow its `AGENTS.md` from the start. Run
   `npm ci` after checkout. Point `BOB_CLI_DIR` at bob-cli for `npm test`,
   `npm run validate` and `npm run docs:check`. In bob-cli use the linked
   `BOB_DOCS_BOB_PLUGINS_DIR` for docs, run `sase tool run check` and `just docs-check`.
   Use `/sase_monitor` for long commands.
2. Run `bob plugins sync` and follow that repository's rules if it refuses an overwrite.
3. Read `tailnet.md` via `/sase_memory_read`. Run the decay-ladder e2e on athena in an
   isolated scratch vault. Never use the live vault. Report any skipped check in the
   return.
4. Land bob-cli first: the plugin suite compares its vectors with bob-cli's copy. The
   two sides can ship apart. Until bob's daily release, `bob freshness` may still print
   `decide` on a REVIEW row that Obsidian no longer asks about.
5. If work remains, return `partial` on `bob-cli-1al` and say what is left. Once landed,
   record `sase bead return bob-cli-1al -o done` with evidence and verification, then
   `sase bead close bob-cli-1al --note "<what you verified>"`. SASE closes
   `bob-cli-16e`.

**How Bryan checks it:** press `Alt+F` on a due REVIEW task with two keeps. No decay
card opens. Confirm the result for the approved streak choice in the table.

## Not in this plan

- Tasks whose agent is still running keep decaying as they do now.
- No new setting. `freshness.decay.pending_keeps: false` still turns the question off
  for all WIP tasks.
- The Mac app needs no change: it does not read `decide`.
