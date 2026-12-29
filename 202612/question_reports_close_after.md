---
tier: tale
title: Reports for question tasks use the closed after label too
goal:
  A report made for a question task links to it with `closed after`, just like a report
  for any other task, so finishing the question in Bob also finishes the report's
  reading task.
size: small
decisions:
  memory_records:
    ask:
      Record that question reports close with their question, and mark the two records
      it changes?
    memory:
      - decisions:question-reports-close-with-their-question
      - decisions:closed-after-links-close-the-waiting-task
      - decisions:ref-tasks-walk-after-review
    default: true
    corrects: non-question tasks get that label by default
    answer: true
proposed_by: bbugyi200.apollo.bob-cli-1am--review
proposed_with: codex/gpt-6.3-astra
bead: bob-cli-1am
decided_by: reviewer
decided_via: telegram
create_time: 2026-12-29 17:31:41
status: wip
---

- **BEAD:**
  [bob-cli-1am](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-1am/README.md)

# Plan: Reports for question tasks use the closed after label too

## Why questions were left out

The approved plan that introduced the label deliberately left questions out
(`plan:202612/closed_after_links.md`, bead `bob-cli-195.1`).

- **The reason.** `closed after` finishes the report when its task is finished, and that
  marks the report as read. The original research found that 6 of 11 question reports
  were still open when their question closed. For ordinary work it was 1 of 39. The
  worry was that unread reports would quietly leave your list. See
  `research:202612/closed_after_links/closed_after_links__final.md`.
- **Who chose it.** You had asked for the label on every report. The research suggested
  the exception, and the plan offered it as the decision `question_reports`, with
  "plain" as the default. That default was approved.
- **What was weak about it.** The sample was 11 reports, and "still open" does not mean
  "unread". Nothing technical required it. The rule already works when the other task is
  a question.

**The same pattern showed up on 2026-12-29.** A read-only check followed reading tasks'
LINKS lines to Done questions, excluding one report created after its question closed.
It counted explicit `QUESTION` types or `q-` block IDs, so it could miss inherited types
or count a non-question with that prefix. Of the 26 matches, 15 were open when the
question closed. Eleven closed later, half within about 50 minutes. Four were still
open, all marked Next.

- `bob:ref-standing-release-task`
- `dev:ref-bob-macro-agnostic-recipes`
- `sase:ref-project-beads`
- `love:ref-abby-active-night-ideas`

**So this is the trade.** With the label, reports like those four close along with their
question. Bob names up to two waiting tasks and counts the rest
(`✓ Which port? · also closed “Port report”`). To keep one, reopen it, and it stays
open. This plan makes no change to those four.

The REF group (`bob-cli-19i`) comes after REVIEW so reports can close with the work
above them before you reach them. A question report's plain link cannot trigger that
close.

## What changes

This assumes the shared settings, where `highlights.report_task_relation` supplies
`closed after` and `relations.close_after_labels` gives it its effect. The table covers
a new report linked by `bob ref create -R` and a question finished through Bob.

| When                                         | Today             | After                               |
| -------------------------------------------- | ----------------- | ----------------------------------- |
| An agent files a report for a question       | Plain link        | `closed after` link                 |
| You finish that question                     | Report stays open | Report finishes with it             |
| You file its answer but don't finish it      | Report stays open | Same                                |
| You cancel the question without replacement  | Report stays open | Same, and Bob names the open report |
| The report arrives after the question closed | Report stays open | Same                                |

The last row includes reports still queued when the question closes. If a replacement
takes over, the report waits for the replacement. Every close-after link must be met. A
live link in an unfinished Pomodoro today or any other hold in `docs/task-relations.md`
§25.3 keeps the report open. A question that itself waits on another task still never
closes by itself, because it needs an answer.

## Governing decisions

- `decisions:closed-after-links-close-the-waiting-task`: the rule itself. Its clause 5
  and one rejected alternative hold the exception. It lists this request as a reason to
  reopen.
- `decisions:ref-tasks-walk-after-review`: repeats the exception in its reasons.
- `decisions:questions-file-before-done` and
  `decisions:question-answers-file-under-their-root`: unchanged. A question still closes
  only once its answer is filed, so a refused close finishes no report.
- `decisions:servers-queue-note-writes`: a queued report carries its finished LINKS
  line, so the queue format does not change.
- `decisions:bob-cli-releases-ride-a-daily-train`: no version or changelog edits. No CLI
  or JSON contract breaks, so the commit needs no `!`.

## Steps

### 1. Drop the exception in bob-cli

In `src/native/highlights_ref/relate_to.rs`:

- Remove the `is_question_task` check from `report_label`. Then remove what only that
  check used: the plan config load, the `HomeResolver`, the function's three parameters,
  the task-line lookup in `resolve`, and the unused imports.
- Keep every other fallback to a plain link: an unset or blank setting, an invalid
  label, a recurring-chain label, and a label that would close the report at once.
- Remove "Questions keep a plain link" from the `-R` help text.

Do not touch the `question` hold in `src/native/task_complete/close_after/guards.rs`. It
covers a question that is itself waiting, which is a different case.

### 2. Tests

- `tests/cli/highlights/relate_to.rs`: turn
  `a_question_gets_a_plain_report_link_even_when_its_type_is_inherited` into a test that
  the question's report gets `closed after` in the JSON preview, the `linked:` output
  and the written LINKS line. Assert the labelled line directly as in the adjacent test.
  `linked_tasks()` matches only the plain `CHILD` line.
- `tests/cli/reading_queue.rs`: the queued report for `^ask` now expects
  `closed after `.
- `tests/cli/question_closing.rs`: add one test that a report waiting on a question
  finishes with it. Reuse `ways()`, including `bob agents accept`. Add
  `close_after_labels: [closed after]` under the fixture's existing `relations` key.
  Give each case a reading task in another note with a `closed after` link to
  `[[dev#^<way.id>]]`.
  - With the initial fixture, each command refuses and the report is unchanged.
  - Filing the answer alone leaves the report open.
  - After the close, the report is Done with the question's `closed_at` minute.
  - This includes both `implemented by` cases. The fixture's string entry defaults to
    `dependents: free`. Only the shared config sets `dependents: move`, which would make
    the report wait for `dev:plain` under §25.2.
  - Also cover the one-step close in a fresh fixture. A bare `!dev:pair` can file the
    existing answer and finish the question in one write. Check that the report closes
    with it, without a separate `bob questions file`.

### 3. Docs

- `docs/highlights-create.md`, "Link to the task that asked": replace the paragraph that
  starts "A question always gets a plain link". Say that a question's report gets the
  label too, that it finishes with the question, and that you can reopen it if you have
  not read it. Keep the sentences about unset and invalid labels.
- `docs/task-relations.md` §8, the `bob ref create -R` row: remove "Questions keep a
  plain link."
- `docs/questions.md`, "Closing a question": add one bullet saying that finishing a
  question also finishes eligible reports linked `closed after` it when the rule is
  enabled. Link to §25.
- Run `just docs-gen` for the generated CLI and decision pages, after step 5.

### 4. Shared config comment

In the linked `chezmoi` repo, `home/dot_config/bob/config.yml`, the comment above
`report_task_relation` says a question's report keeps a plain link. Remove that sentence
and keep the rest. No setting changes value.

### 5. Decision records

> [!decision] memory_records Follow `/sase_memory_write`.
>
> - Add the record `decisions:question-reports-close-with-their-question`, with status
>   accepted. `bob ref create -R` uses the configured `highlights.report_task_relation`
>   for questions under the same conditions as for other tasks. Cite this approved plan
>   and the earlier research. Give the earlier reason and both counts (6 of 11, then 15
>   of 26). Give Bryan's reason: reports should link the same way whatever kind of task
>   asked for them. State the cost: a report not read yet closes with its question and
>   shows as read until it is reopened. The rejected alternative is keeping the
>   exception. It reopens if Bryan keeps reopening reports that closed this way.
> - Mark the two older records `superseded-in-part`, with `superseded_by` and one
>   closing back-link paragraph that names only the retired clause. Leave their accepted
>   text alone.
> - Run `sase memory init`.

### 6. Reports that already exist

A report's link is written once, so existing reports keep their plain links. The bead
forbids vault edits. Use the read-only `bob questions list -f json` to include open
questions with inherited types. Give Bryan commands in the final reply only for open
reports that still have a plain link to one of those questions. These were the three
candidates on 2026-12-29.

```bash
bob task relate -l "closed after" -t bob:q-best-feature-beads bob:ref-most-useful-agent-feature-beads
bob task relate -l "closed after" -t sase:q-queue-cap-inherit sase:ref-session-wide-queue-capacity
bob task relate -l "closed after" -t sase:q-feature-beads sase:ref-useful-feature-beads-last-7-days
```

Only the first command was previewed. Its dry run relabelled the link and closed
nothing. Use `-d` for any further previews and leave the live commands to Bryan.

## No plugin or Mac change

- **Obsidian.** After the answer check and filing, a question close goes through
  `finalizeClosedTasks` and `stageCloseAfter`. Ledger Tools can call
  `bob task close-after` for a waiting report regardless of the finished task's type.
- **Mac Capture** shows Bob's own sentences and has no copy of the rule.

A dry run in a throwaway vault, with the bob installed now, already gives
`✓ Which seeds? · also closed “Seeds”` for a report linked `closed after` a question.
Only the label on new reports is missing.

## Verify

1. Run the three changed test files first.
2. Run `just docs-check`, and run `sase tool run check` through `/sase_monitor`. That
   check usually takes about 40 minutes.
3. In a throwaway vault with the shared settings, use the newly built binary. With an
   area `dev`, a question `^port` there and a fresh Markdown input, run
   `bob ref create report.md -P dev -d -j -R dev:port`. Check that `relate_to.label` is
   `closed after` and `relate_to.link` points to `[[dev#^port]]`.

Never create, close, or edit tasks in Bryan's vault as a test. Reports get the new label
once the machine that files them has the new bob. Once the bob-cli commit exists, run
`scripts/dev/bob-host-currency --commit <sha> --plugin bob-ledger-tools=closeAfterApi`.
The script requires a plugin marker. Report the release rows separately from the
existing plugin check, without waiting for rollout.

## Finish the bead

Record the return, then close the bead:

```bash
sase bead return bob-cli-1am -o done \
  -s "Reports for question tasks now link with closed after and finish with the question" \
  -v "Open the next report an agent files for a question: its LINKS line says closed after. Finish the question and the notice names the report." \
  -e <bob-cli commit SHA>
sase bead close bob-cli-1am --note "<what you verified>"
```

## Not in this plan

- The four reports listed at the top, whose questions are already Done.
- A per-report option on `bob ref create` to choose the label.
- Holding back a report because it is marked Next. If reports keep closing before you
  read them, that is the first thing to try.
