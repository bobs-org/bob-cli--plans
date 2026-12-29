---
tier: tale
title: Fix the three memory link warnings from sase init
size: small
goal:
  "`sase init` reports no memory link warnings for bob-cli, and the published decisions
  page shows the same three links correctly."
decisions:
  fix_record_links:
    ask:
      Correct two link targets and quote one example link in two accepted decision
      records?
    default: false
    memory:
      - decisions:capture-sigils-say-where-what-how
      - decisions:flagged-bank-rows-link-to-flag-tasks
    answer: true
proposed_by: bbugyi200.athena.bob-cli-19r
proposed_with: claude/opus
bead: bob-cli-19r
decided_by: reviewer
decided_via: tui
create_time: 2026-12-29 06:22:09
status: wip
---

- **BEAD:**
  [bob-cli-19r](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-19r/README.md)

# Plan: Fix the three memory link warnings from `sase init`

**Turn on `fix_record_links` when you approve this plan. It is the whole fix, and it
starts off.** You asked for this in the task ("Fix these warnings!"), but SASE only
accepts a request typed into the agent's own prompt as consent to edit memory, so it
needs your yes here.

All three warnings come from links in two decision records. Correcting two link targets
and quoting one example clears them. I tried exactly these edits on a scratch copy:
SASE's own validator went from three warnings to none, with no blockers.

| Warning                                                                           | Cause                                                                                                                                             | Fix                        |
| --------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------- |
| `decisions.md`: `[[<home>#^<id>\|⚑]]`                                             | The summary of `flagged-bank-rows-link-to-flag-tasks` shows a link pattern as plain text, and SASE copies that summary into the decisions roster. | Quote the pattern as code. |
| `capture-sigils-say-where-what-how.md`: `[]`, "did you mean glossary:task-drawer" | A bare `[[task-drawer]]` inside a decision is looked up among decisions, not glossary terms.                                                      | `[[glossary:task-drawer]]` |
| `capture-sigils-say-where-what-how.md`: `[]`, "did you mean … glossary:task-type" | The same, for `[[task-type]]`.                                                                                                                    | `[[glossary:task-type]]`   |

Accepted decision records are not edited in place when a decision changes course.
Nothing changes course here: no claim, reason or status is touched, only where two links
point and how one example is quoted. The same record already uses both `glossary:` forms
in its Evidence paragraph.

## Edits

> [!decision] fix_record_links
>
> - In the Claim paragraph of
>   `sase/memory/decisions/capture-sigils-say-where-what-how.md`, change
>   `[[task-drawer]]` to `[[glossary:task-drawer]]` and `[[task-type]]` to
>   `[[glossary:task-type]]`. Change nothing else in the file, including its line
>   breaks.
> - In the `summary:` line of
>   `sase/memory/decisions/flagged-bank-rows-link-to-flag-tasks.md`, put backticks
>   around `[[<home>#^<id>|⚑]]`. Keep the YAML double quotes. The body already quotes
>   this pattern, so leave the body alone.

These edits are the whole fix. If the decision is turned off there is nothing to land:
leave the notes alone, leave `bob-cli-ga` open, and return `bob-cli-19r` as declined.

Then regenerate what is built from those notes:

1. Run `sase memory init --no-commit`. It rewrites the roster in
   `sase/memory/decisions.md`, which is never edited by hand. `--no-commit` leaves the
   commit to the turn's final declaration.
2. Run `uv run --project tools/docs bob-docs gen`. It rewrites
   `docs/develop/decisions.md`. This is the second half of `just docs-gen`; the first
   half rebuilds the CLI reference, which this work does not touch.

The finished diff should hold four files: the two records, `sase/memory/decisions.md`,
and `docs/develop/decisions.md`. In the scratch run each generated file changed only on
the lines that hold these links. If anything else changes, find out why before keeping
it.

The published page improves too. Today it prints the two bare links as raw brackets, and
browsers swallow `<home>` and `<id>` as unknown HTML tags. Afterwards it has two working
glossary links and a readable example.

## Checks

- `sase init memory --check` prints no `Warnings:` section.
- `sase memory read decisions:capture-sigils-say-where-what-how -r "<why>"` no longer
  ends with an `Unresolved:` line.
- `just docs-check` passes.
- `sase tool run check` passes. It often takes more than 15 minutes, so start it through
  `/sase_monitor` if it will not fit in the turn.

The last two do not depend on each other and can run at the same time. To keep them from
waiting on one compile lock, build `bob` first and give `just docs-check` a copy of that
binary through `BOB_BIN`.

## Beads

- `bob-cli-ga` already asks for the two glossary links, and its latest evidence mentions
  the third warning. Once the checks pass, close it with a note that says this work
  fixed it.
- Record the return on `bob-cli-19r`, then close it. Bryan can check the result by
  updating the primary bob-cli checkout and running `sase init -a -c`: the bob-cli
  section should have no warnings. The warnings name files in that checkout, so they
  stay until it has the commit.

## Not in this plan

Two of the warnings print `[]` instead of the link because `sase init` lets its terminal
library read `[task-drawer]` as a style tag. That is a bug in SASE, not in these notes,
so I filed it as `bob-cli-19y`. This fix does not depend on it.

Governing decision: `decisions:decision-rules-are-read-at-planning-time`.
