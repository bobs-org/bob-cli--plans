---
tier: tale
title: Stop the Gmail list after two timeouts in a row, then close the bug epic
goal: "A stalled connection can no longer hold `bob gmail list -r` for a full timeout on
  every row, and epic bob-cli-x9 is closed.

  "
size: small
proposed_by: bbugyi200.athena.bob-cli-x9.land
proposed_with: claude/opus
bead: bob-cli-x9
status: done
---

- **PARENT:**
  [202612/ten_bug_beads.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ten_bug_beads.md)
- **BEAD:**
  [bob-cli-x9](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-x9/README.md)
- **AGENTS:**
  - [bbugyi200.athena.bob-cli-x9.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-x9.land.md)
- **COMMITS:**
  - [80cb812](https://github.com/bobs-org/bob-cli--plans/commit/80cb8125677fa9e5d8f58371ea919fd8cc254a6e)
    — chore(plans): mark gmail timeout epic done

# Plan: Stop the Gmail list after two timeouts in a row, then close the bug epic

## Why

Epic `bob-cli-x9` fixed ten bugs. Its land agent checked all ten and found one problem
that the epic itself introduced (note #1 on `bob-cli-x9.6`).

`bob gmail list -r` reads one Gmail thread per displayed row. Before the epic, the first
timeout ended the command. Commit `bb2cbef6` made a timeout a failure of that row only,
which is right for one slow thread. But when the connection stalls, every row now waits
for the full `gmail.timeout_secs` (60 seconds by default). A full page of 20 rows can
take 20 minutes, and `-a` has no limit. Only a rate limit stops the remaining requests.

Everything else in the epic is verified and recorded in the "LANDING REVIEW" note on
`bob-cli-x9`, including an outcome for every `PROPOSED FOLLOW-UP:` note. Do not repeat
that work.

## The change

In `read_remote_counts` (`src/native/gmail/list.rs`):

- After two `timeout` failures in a row, give each remaining row that same timeout error
  without another request, as a rate limit already does after one failure.
- Any other answer between them, good or bad, starts the count again. It shows that the
  connection still works.
- One slow thread still fails alone, and the rows after it are still read.

The exit status, JSON fields, table marks, and summary line keep their current rules:
exit 0 when at least one displayed row was read, otherwise `ok: false` and exit 1.
Nothing is added to the JSON, so the commit needs no `!`. Use one "stop asking" error
for both causes instead of a second early-exit branch, and update the function's doc
comment.

## Tests

Add to `tests/gmail_search_peek.rs`, beside
`list_remote_stops_asking_gmail_after_a_rate_limit`. Use `saved_threads`,
`set_thread_fail(.., "context deadline exceeded: ..", 1)`, and `thread_get_calls`. Write
them first and see the first one fail.

| Saved rows, in displayed order            | Expected                                                                                     |
| ----------------------------------------- | -------------------------------------------------------------------------------------------- |
| healthy, timeout, timeout, healthy thread | 3 requests; row 1 has its count; rows 2 to 4 are `timeout` with `new_messages: null`; exit 0 |
| timeout, healthy, timeout, healthy        | 4 requests; both healthy rows have counts                                                    |
| timeout, timeout, healthy thread          | 2 requests; every row is `timeout`; `ok: false`; exit 1                                      |

Also check the table summary for the first case:
`could not read 3 of 4 threads from Gmail: 3 timed out`. The existing rate-limit and
per-kind tests must pass unchanged.

## Docs

Read the `docs.md` reference memory first. In `docs/gmail.md`, the failure table under
"List" has a `timeout` row. Say there that after two timeouts in a row, the rows after
them are marked the same way without another request. Leave
`docs/reference/json-outputs.md` alone: it is at its word limit, and the fields do not
change.

## Rules

- Never edit the `Cargo.toml` version or `CHANGELOG.md`
  (decisions:bob-cli-releases-ride-a-daily-train).
- Run `just check` and `just docs-check`. Do not run `just check-full`.
- `bob-cli-xo` tracks a known flaky lib test
  (`warm_task_facts_rehydrate_clock_and_dependency_state`). If only that test fails, run
  `just check` again.

## Close the epic

Do this last, in the same turn as the code. Do not wait for this commit to be pushed or
for its CI.

1. Run `sase bead epic-symbols bob-cli-x9`. It listed nothing at planning time. If an
   entry appears, resolve it (wire it up, make it private, or delete it), or re-key its
   Justfile line to a still-open bead that needs it.
2. Run `sase bead close bob-cli-x9 --note "<verification>"`. In the note, say that the
   LANDING REVIEW note covers the ten phases, the integration check, and every
   follow-up, and that `bob gmail list -r` now stops asking after two timeouts in a row.
   Give the new tests' failing-before and passing-after results and the `just check`
   result. Never use `--force`. If the close is refused, fix what it names and close
   again.
3. This repo had no `just symvision` recipe at planning time. Run it only if
   `just --list` shows it.
4. Set `status: done` in the frontmatter of the epic's plan file, at the PLAN path that
   `sase bead read bob-cli-x9 -r "Need the plan path"` prints. Change nothing else
   there.
5. `bob-cli-x9` has no parent bead, so nothing else needs closing.

**Done when** the new tests and `just check` pass, `bob-cli-x9` is closed, and its plan
file says `status: done`.
