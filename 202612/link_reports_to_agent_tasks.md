---
tier: tale
title: Link each report's reading task to the agent task that asked for it
goal:
  When a report arrives from an agent that Bob launched or tracks, its new reading task
  already has a plain LINKS line to that agent's Bob task, on every host.
size: medium
decisions:
  single_agents:
    ask: Should reports from single agents be linked too, not only research swarms?
    default: true
    why: 4 of the 5 single-agent links Bryan made by hand went to the same task
    answer: true
  option_name:
    ask: What should the new `bob ref create` option be called?
    choices:
      relate_to: "`-R, --relate-to`, the same verb as `bob task relate`"
      link_to: "`-R, --link-to`, the same word as the LINKS line it writes"
    default: relate_to
    why: Bob already calls this action "relate" on the command line
    answer: relate_to
  backfill:
    ask: Should the coder also list link commands for older reports that have no link?
    default: false
    why:
      Only a couple of older reports lack one, and `bob task relate` fixes each by hand
    answer: false
  late_notes:
    ask:
      Should sase-bob leave reading tasks out of its "Linked since dispatch" bead notes?
    default: false
    why: It adds a third repo to prevent at most one extra note per finished bead
    answer: false
  record_decision:
    ask: Should a decision record say that reading tasks get this link once, at birth?
    default: false
    memory:
      - decisions
    answer: false
proposed_by: bbugyi200.apollo.research.bob-cli-188.plan
proposed_with: claude/opus
bead: bob-cli-188
decided_by: reviewer
decided_via: tui
create_time: 2026-12-26 17:00:13
status: wip
---

- **BEAD:**
  [bob-cli-188](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-188/README.md)

# Plan: Link each report's reading task to the agent task that asked for it

Sponsoring bead: `bob-cli-188` (Bob task `sase_bob.md#^link-ref-agent-tasks`).

Report:
`research:202612/link_reports_to_agent_tasks/link_reports_to_agent_tasks__final.md`,
read as `file:explicit:50e98236c3b6e30d26f44992`. It recommends building this. This plan
adopts its design, and lists below where the code led to something different.

## What changes for Bryan

A new report's reading task arrives with the link on it:

```markdown
- [ ] #task #ref [[ref/chat/some_report|Some report]] … ^ref-some-report
  - 🪢 **LINKS:** [[sase_bob#^link-ref-agent-tasks]]
```

`Ctrl+Shift+L`, `Ctrl+Enter`, `Tab` then turns it into `implemented by`, which closes
the reading task as it does today. The agent task gets its `LINKED FROM` line from the
next reconcile.

Two repos change: bob-cli gets one option on `bob ref create`, and the
`bob_research_capture` hook in chezmoi looks up the agent's task and passes it.

### Changes to the original request

1. **The link is written when the reading task is created.** Servers only queue that
   task, so when the hook ends there is no task in any note to link from.
2. **The agent note finds the task, not the `#agent` tag.** Bob removes the tag when an
   agent picks the task up.
3. **The link is offered once.** Bob never puts back a link that Bryan removed or
   relabeled.
4. **A missing match never blocks a report.** It is filed as today, and the log says
   why.
5. **The label stays Bryan's choice.** `implemented by` closes its task, so it would be
   wrong on an unread report.

### Where this plan differs from the report

- **Agent notes are named by stem, not by agent name.** Bob turns every run of
  characters outside letters, digits, `_` and `.` into one `-`. So
  `bob agents show -a 1mz--code` finds nothing, and `-a 1mz-code` finds the note. The
  hook applies the same rule first.
- **The link is attached in intake, after planning.** `IntakeSession::ingest` already
  sets `plan.queues_reading` there, under the locks and after the pull. `SyncOptions`
  needs no new field, so scans, drains, and renames cannot pass a link.
- **No check for a task linking to itself.** A new reading task always gets a free block
  ID.
- **The hook checks the address before passing it.** A malformed one makes
  `bob ref create` exit 2, which would lose the report.

## Rules for the worker

- Never edit files in the Bob vault. Read-only `bob` commands and dry runs are fine.
- Open chezmoi (and sase-bob, if `late_notes` is on) with `/sase_repo`, and read its
  `AGENTS.md` first.
- Governing decisions: `decisions:servers-queue-note-writes` (the link travels with the
  queued task), `decisions:references-are-ingested-at-birth` (the creating host files
  the reference), `decisions:relation-labels-carry-descriptions` (a plain link needs no
  description), `decisions:task-text-stays-live-on-its-bead` (a new link does not
  disturb a running agent), and `decisions:bob-cli-releases-ride-a-daily-train` (no
  version or changelog edits). None of them changes.

## Part 1: bob-cli

### The option

Add `-R, --relate-to <TASK>` to `bob ref create`, next to `-r, --ref-dir` in the help.
Suggested help text: "Link the new reading task to this task, without a label".

> [!decision] option_name = link_to
>
> The long name is `--link-to`. The short flag, behavior, and JSON field name
> (`relate_to`) stay the same. Use the chosen name everywhere below.

- **Input:** `note:block-id` or `[[note#^block-id]]`, parsed by `TaskLocator::parse`.
  Parse it beside `parse_cli_producer`, before recovery, fetch, or writes. A malformed
  value exits 2.
- **There is no label argument,** so nothing can close a task by accident.
- **One value, given once.** A reread does not inherit it, unlike `-g`.

### Finding the task

Add one resolver that returns either the link text or a reason:

- Build the note index with `meetings::vault_index`, and resolve the note with
  `resolve_detailed`. A missing or ambiguous note is a reason, not an error.
- Read the note's text from `note_queue::Projection` when something queued changes that
  note, otherwise from the file. The agent task's own block ID may still be queued while
  the Mac sleeps.
- Find the task with `note_tasks::scan(..).by_block_id(..)`. Do not copy the substring
  match in `meeting_birth.rs`. Split `task_locator::resolve_task` so both share this
  step and its messages.
- Accept closed and archived tasks.
- Write the link with `cross_note_link`, never `canonical_link`. The short `[[#^id]]`
  form is wrong when the Mac adds the task to another note than the server planned.

### Writing the link

- Carry the parsed locator from `CreateOptions` (and `ClipOptions`) through
  `finish_create_intake` to `IntakeRequest`, beside `birth_minute`. Every other producer
  (`bob ref meet`, ref jobs, Keep import, snapshots) passes `None`.
- In `IntakeSession::ingest`, right after `reading_queue::route` is settled, resolve the
  locator and store the link in a new `PdfSyncPlan` field that defaults to `None`.
- In `execute_v2_reading_action`, the `Insert` branch adds one child through
  `ReadingInsertInputs.extra_children`, rendered by
  `task_relations::format::format_links_line` with the two-space indent that meeting
  notes use. The direct write and the queue both use that field, so the queue format
  stays at `insert_reading` version 1 and the Mac needs no update first.
- Add it only when the action is `Insert` and the kind is `Birth`. Both checks matter:
  an adopted task is also a `Birth`, and a reopened one is also an `Insert`.

### When there is no link

The report is filed as usual with exit 0, and stderr gets one `warning:` line with the
reason.

| Case                                                                     | Reason to print                                                        |
| ------------------------------------------------------------------------ | ---------------------------------------------------------------------- |
| The task is not found, is no task, or its ID is not unique               | the resolver's message                                                 |
| An existing reading task was adopted, or `-f=overwrite` kept the old one | the reading task already exists                                        |
| The capture is a book project or a meeting                               | these write their own links                                            |
| `-k`, intake turned off, or the PDF was left in `xlib/`                  | the link is not kept for the later scan; add it with `bob task relate` |
| `-L` only attached audio to an existing capture                          | no reading task was created                                            |

### Output

- After a successful create, print `linked: [[note#^id]]` below the `ingested:` line.
  Carry the result through `Ingested` and `IntakeOutcome::Ingested`.
- A human dry run prints `relate_to: [[note#^id]]`, or the warning, next to the producer
  lines on every route.
- A JSON dry run adds `relate_to` with `requested`, `link` (or null), and `problem` (or
  null). Some routes print JSON only when `-g` is given; `-R` must turn it on there too.
  Output without `-R` stays byte-identical.

### Tests

- `tests/cli/reading_queue.rs`: the link is in the queued block, and in the note after
  the Mac syncs. The target's block ID is still queued. The parent note is renamed
  before the Mac syncs, and the link still names the agent task's note.
- `tests/cli/highlights/`: a direct write; a target in the same note as the reading task
  (full note name); an archived target; an ambiguous basename; a missing target, which
  files the report with a warning; a malformed value, which exits 2 and writes nothing.
- Overwrite, adoption, and reopen add nothing. A reread links only the new task and
  leaves the old one alone. `-k` warns. A book warns.
- After reconcile, the reading task is still open and the agent task has one
  `LINKED FROM` entry.
- Dry run, human and JSON, for a found and a missing task. No-flag output is unchanged.
- Update the option order in `tests/cli/help_options.rs`, and add a `FreeText` entry in
  `completion/kinds.rs`, like `bob task relate --to`.
- `scripts/dev/ref_agent_acceptance`: give the scratch vault an agent note and its task.
  In `--self-test` and `--with-checkouts`, check that the reading task has the `LINKS`
  line, and that an agent without a note still files its report.

### Docs

- `docs/highlights-create.md`: the option, the cases without a link, and one example.
- `docs/task-relations.md` §8: a row in the writers table. It writes only the new
  reading task's `LINKS` line, has no mirror of its own (reconcile adds it), and is no
  explicit gesture, so close labels never fire.
- `docs/highlights-ref-sync.md`: the synopsis line, and one sentence under "Queued
  reading tasks".
- `docs/agents.md`: one sentence saying the research hook reads `agent_note.task` from
  `bob agents show -f json`.
- Regenerate the CLI reference with `just docs-gen`, then run `just docs-check`.

## Part 2: chezmoi, `bob_research_capture`

Change `home/bin/executable_bob_research_capture`.

1. **When.** Look the task up for a first capture and a reread, not for an overwrite.
2. **Which name.** Take `SASE_FILE_HOOK_AGENT` before the script swaps the linker for
   the lead, and only when `valid_agent` accepts it.
3. **Candidates.** Try these in order, each once, and stop at the first note:
   1. the name as a stem: `re.sub(r"[^A-Za-z0-9_.]+", "-", name).strip("-")`, so
      `1mz--code` becomes `1mz-code`;
   2. the name before the first `--`, so `dev-1v--1` becomes `dev-1v`;
   3. from that shorter name, the bead inside `research.<bead>.<role>`. The pattern
      `^research\.(.+?)\.[a-z]+(?:\.f\d+)?$` also handles dotted beads such as
      `research.bob-cli-15m.1.final`.
4. **Lookup.** Run `bob agents show -a <stem> -f json` with a 3-second timeout. Use
   `agent_note.task` when `ok` is true, `schema_version` is 1, and the value matches
   `^\[\[[^\[\]|#^]+#\^[A-Za-z0-9-]+\]\]$`. Do not filter on the agent's state.
5. **Old bob.** Run the existing `bob ref create --help` probe once, and use it for both
   `-g/-u` and the new option. Without the option, skip the lookup. The two repos can
   then ship in either order.
6. **Pass it** as `-R <task>`, one argv item each.
7. **Any failure means no link.** Print one stderr line either way, such as
   `bob-research-capture: task=[[sase_bob#^link-ref-agent-tasks]] agent-note=bob-cli-188`
   or `task=none (no agent note)`. Run the create exactly once and return its exit code.

> [!decision] single_agents = no
>
> Drop candidates 1 and 2 as lookups. Only a name that matches the `research.` pattern,
> after cutting it at `--`, is looked up.

Extend `tests/bash/bob_research_capture_test.sh`. The fake `bob` must answer
`agents show`:

- each name form above, including the linker case where the credited agent is the lead;
- no note, a null or malformed task, bad JSON, a non-zero exit, and a timeout: one
  create call each, without `-R`;
- an overwrite makes no lookup, and a reread passes `-R`;
- an older bob without the option gets neither a lookup nor `-R`;
- a create that fails with `-R` is not retried.

## Optional work

> [!decision] backfill
>
> Compare credited references (`bob ref list -f json`) with their agents' notes, using
> the same name rules. Put one ready-to-run
> `bob task relate -t <agent task> <reading task>` line per unlinked report in the final
> reply. Do not run them, because they edit the vault.

> [!decision] late_notes
>
> In sase-bob, `late_links.py` `_add` leaves out a found task that has no bead and whose
> title is a link to a note under `ref/` (`snapshot.title_parts`). Bob does not report
> the `#ref` tag in `metadata.tags`, so do not test for it. Bead links stay as they are.
> Add a case to `tests/test_late_links.py`, and one sentence under late links in
> `docs/bob-contracts.md`.

> [!decision] record_decision
>
> With `/sase_memory_write`, add one short strand to the `decisions` web and run
> `sase memory init`. Claim: a report's reading task links to its agent's task at birth,
> without a label, once. Give the reason (the queue leaves nothing to link later), the
> rejected alternatives from the report, and what would reopen it (swarm names change,
> or a second tool needs the lookup).

## Verification

1. bob-cli: `sase tool run check`, `just docs-check`, and
   `scripts/dev/ref_agent_acceptance --self-test`. Run `--with-checkouts` with the
   changed chezmoi checkout too.
2. chezmoi: `just test-bash`, or the changed test file alone while working.
3. With the built `bob`, do a dry run against the real vault, which writes nothing:
   `bob ref create <any report>.md -N link_probe -P sase_bob -R 'sase_bob:link-ref-agent-tasks' -d -j`.
   `relate_to.link` must name the agent task.

## Rollout and delivery

- Commit each repo through the normal finalizer, bob-cli as `feat(ref): …` (nothing
  breaks) and chezmoi as `feat(capture): …`.
- Servers get the new bob the way they do today. Until then the hook's help probe keeps
  reports filing without a link.
- chezmoi needs `chezmoi update -a --force` on athena and apollo after its commit lands.
  If the commit lands only as the turn ends, say in the final reply that this step is
  left for Bryan.
- **Last step:** record the return, then close the bead through `/sase_final` with
  `bead_action: "close"`:

  ```bash
  sase bead return bob-cli-188 -o done \
    -s "New reading tasks arrive linked to the agent task that asked for the report" \
    -v "Update bob and chezmoi on both servers, run a swarm from a Bob task: its reading task has a LINKS line. Ctrl+Shift+L, Ctrl+Enter, Tab closes it." \
    -e <this plan's ref or URL> \
    -e research:202612/link_reports_to_agent_tasks/link_reports_to_agent_tasks__final.md
  ```

## Known limits

- If the agent task moves or is archived before the Mac adds the reading task, the link
  breaks and needs a fix by hand. The gap is usually about a minute, or longer while the
  Mac sleeps.
- If either task is later made to wait on the other, Bob drops the plain link, as it
  does today.
- Reports from agents without an agent note keep today's manual flow.
- If research swarms get a new naming scheme, links stop while reports keep filing. The
  hook log then says `task=none`.
