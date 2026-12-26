---
tier: epic
title: Every task an agent picks up lands in today's note
goal: "When Bryan hands a task to an agent, today's daily note gets that task's link
  without a second gesture, whichever surface launched the agent. Capture never writes
  `#agent` on a task that has no block ID or still sits in an inbox; it asks for what is
  missing.

  "
decisions:
  running_session:
    ask: Should an automatic link join a running session of the same type?
    default: false
    why:
      126 of your 127 first links went under an untimed Pomodoro, often with a timer
      running
    answer: false
  inbox_on_card:
    ask:
      What should the Task Card do when you hand over a task that is still in an inbox?
    choices:
      dim: Dims `#agent` and says to file the task first with Ctrl+Shift+M
      picker: Opens the note picker, moves the task, then returns to the Agent stage
    default: dim
    why:
      No agent has worked on an inbox task yet, so a second picker would rarely be used
    answer: dim
  take_back_unlinks:
    ask: Should taking back a request also remove the link Bob added?
    default: false
    why: You may still plan to do the task yourself today
    answer: false
  record_today_link_rule:
    ask: Record the automatic agent link and the home rule as a decision?
    memory:
      - decisions:agent-tasks-land-in-today
      - decisions:capture-tags-existing-tasks
      - decisions:capture-edits-sase-blocks
      - decisions:capture-notes-carry-task-edits
    default: false
    answer: true
phases:
  - id: today_links
    title: The link planner and bob agents today
    depends_on: []
    size: medium
    description:
      "today_links: build the one planner that decides whether and where an agent task
      links into today, the once-a-day receipt, and the `bob agents today` command."
  - id: tick_step
    title: Link at pickup from bob tick
    depends_on:
      - today_links
    size: small
    description:
      "tick_step: run `bob agents today -w` as a five-minute `agents` step in `bob
      tick`, right after `snooze`, with its receipt summary, off switch and docs."
  - id: capture_link
    title: Link when Capture adds the tag
    depends_on:
      - today_links
    size: medium
    description:
      "capture_link: link every task a capture newly tags `#agent` in the same write,
      and report the outcome in previews, JSON and the terminal."
  - id: capture_home
    title: No agent tag without a home and a block ID
    depends_on:
      - capture_link
    size: medium
    description:
      "capture_home: report what a tagged task is missing, refuse the real write until
      it is answered, and move an inbox task before it is tagged and linked."
  - id: mac_card
    title: The home and name card in Mac Capture
    depends_on:
      - capture_home
    size: medium
    description:
      "mac_card: adapt the File under card to ask for a home, a name or both, show Bob's
      link line in the preview and notice, and drop Keep for tasks being handed over."
  - id: task_card
    title: Agent stage and Tags in Obsidian
    depends_on:
      - today_links
    size: medium
    description:
      "task_card: show the link and any new block ID before Enter, ask bob to add the
      link after the edit, handle inbox tasks, and update the `#agent` tooltip."
  - id: finish
    title: End-to-end proof, guides and evidence
    depends_on:
      - tick_step
      - mac_card
      - task_card
    size: medium
    description:
      "finish: prove every launch path in throwaway vaults, finish the cross-surface
      guides, apply the memory decision if approved, and gather the bead's evidence."
proposed_by: bbugyi200.athena.research.bob-cli-183.plan
proposed_with: claude/opus
parent_bead: bob-cli-183
decided_by: reviewer
decided_via: tui
create_time: 2026-12-26 16:16:02
status: wip
---

- **PROMPT:**
  [prompts/202612/agent_task_today_links_1.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/agent_task_today_links_1.md)

# Every task an agent picks up lands in today's note

Task bead: `bob-cli-183`. Baseline: the lead report
`research:202612/agent_task_today_links/agent_task_today_links__final.md`, read from its
registered snapshot `file:explicit:6843e49d8a5e060fedf5a1c2`.

## What you get

You already link 90% of agent tasks by hand, usually in the same draft that tags them.
So this stays small and catches what slips through, at two moments.

1. **When you add `#agent`** in Capture or on the Task Card, the task is linked into
   today in the same action.
2. **When an agent picks a task up**, Bob checks again and adds the link if today has
   none. This covers Keep notes, `#bob(...)` prompts, and tasks that were Blocked when
   tagged. The first moment alone would have caught 3 of the 12 tasks you tagged without
   a link.

Capture also stops writing `#agent` on a task with no block ID or no home outside an
inbox. One card asks for whatever is missing.

### Changes to your requirements

| #   | Change                                                             | Why                                                                                   |
| --- | ------------------------------------------------------------------ | ------------------------------------------------------------------------------------- |
| A1  | Link at pickup as well as at tagging                               | Tagging alone misses your phone, prompts and Blocked tasks                            |
| A2  | A Blocked task gets the tag but no link, and Bob says so           | A normal link would remove its date or prerequisites, and the agent could start early |
| A3  | A link in a closed Pomodoro, or a snoozed row, already counts      | The day already has it                                                                |
| A4  | An automatic link never lands in a running session                 | It matches what you do, and keeps that session's minutes yours                        |
| A5  | Bob links a task at most once a day                                | Otherwise it would put back a link you removed                                        |
| A6  | A linking problem never stops the tag                              | The pickup check repairs it                                                           |
| A7  | The home and ID rule covers a typed `#agent` as well as `%o:agent` | Same act, same rule                                                                   |
| A8  | The Task Card shows the new block ID instead of prompting for it   | Enter accepts it                                                                      |

A link is not a time record. About a quarter of agent pickups end the day with no time
logged, and this plan does not close that gap. See [Follow-ups](#follow-ups).

## The rule, in one planner

One pure planner in bob-cli decides for every surface. It takes the final notes and
returns one outcome per task, with the text every client shows.

| Outcome             | When                                                                  | Text                                                   |
| ------------------- | --------------------------------------------------------------------- | ------------------------------------------------------ |
| `linked`            | Open, not Blocked, not in today yet                                   | `🍅 links under FIX` (`linked under FIX` once written) |
| `present`           | A dedicated link in any Pomodoro today, open or closed, struck or not | `🍅 already under FIX`                                 |
| `present`           | A snoozed row waits for later today                                   | `⏰ later today · 15:30`                               |
| `blocked`           | `[?]`, a future date, open prerequisites, or `#prj_is_blocked`        | `🍅 links in when the agent starts`                    |
| `deferred`          | Today's note is missing, unrendered, or has no `## Pomodoros`         | `🍅 links in once today's note is ready`               |
| `settled`           | The receipt says today already had it, and the link is gone           | none                                                   |
| `closed`, `missing` | Done or cancelled, or the task cannot be found                        | none                                                   |

- **Where the link goes.** The first open untimed Pomodoro of the task's type, or a new
  one. This is what a snooze wake does today: `resolve_or_create_destination` in
  `src/native/snooze/plan.rs`, with `never_running: true`. Share that function; do not
  copy it. An explicit `@note:id`, `#name` or `=` in the draft wins.
- **What else changes.** At tagging, Ready becomes Next, as with any link. At pickup the
  claim has already made the task In Progress, so only the daily note changes.
- **Freshness.** Follow the plan for `bob-cli-181`: a pull by hand confirms, and Bob's
  own links never do. Tagging in Capture or on the Task Card is a pull by hand, so it
  uses the existing link planner and its stamp. A pickup link adds no stamp. Add no
  second rule.
- **Over the limit.** Going past `plan.max_links` warns and still links.

> [!decision] running_session When a running session of the task's type exists, and only
> one does, link there instead of under an untimed Pomodoro. This is one argument in the
> planner; the texts stay the same.

### What I checked, and where I differ from the report

- `outcome` gains `closed` and `missing`, because a pickup list has to account for tasks
  that finished or went away before the check ran.
- The report offers one `insert_at` offset. That is not enough: a missing ID has to
  attach to the draft's existing `@route`, and a typed `@mac_inbox` has to be replaced.
  Bob returns a splice (range, before, after) instead, like today's `block_id.splice`.
- `capture-complete` already returns free IDs and the used ones for a chosen note, so
  the Mac card needs no new way to ask for names.
- `bob tick` rejects unknown step names. An `agents:` key in the shared config would
  stop every tick on a host with an older Bob, so the default cadence ships in code
  only.
- SASE and sase-bob need no change. They reach the vault only through `bob agents`, and
  a claim already leaves the `picked up` entry this feature reads.

## Phase: today_links

**bob-cli only.** Read `sase/memory/cli_rules.md` through `/sase_memory_read` first.

1. **Planner.** Add a module such as `src/native/agents/today.rs` with the outcomes
   above and no file access. Check Blocked before calling any link code.
   `ledger_identities` in `src/native/snooze/read.rs` reads only open Pomodoros, so
   detecting a link in a closed or struck row needs its own read. Prose mentions and
   nested notes do not count.
2. **Pickups.** A task was picked up today when its agent note's timeline has a
   `picked up` entry dated today in Bob's day zone. Do not use `launched_at`; a relaunch
   rewrites it. An agent that runs again without a new pickup is not one. Several agents
   on one task give one row.
3. **Receipt.** Keep a file under Bob's state directory, in the style of
   `src/native/snooze/receipt.rs`: the day, the vault, and each task that today has had,
   with who recorded it. Record both `linked` and `present`, after the vault write has
   landed. A new day starts empty. A missing or damaged file counts as empty, and a
   failed receipt write warns without failing the command.
4. **Command.** `bob agents today` lists today's pickups and their outcomes, colored for
   a terminal and as JSON with `-f json`.
   - `-w/--write` adds the links.
   - `-t/--task LOCATOR` limits it to one task, picked up or not. The task must carry
     `#agent` or an agent link.
   - `-q/--quiet` is for the tick step.
   - Writing uses the snooze shell's guards: vault lock, preimage check, one replan, and
     `deferred` instead of an error when the note keeps changing.
   - Agents cannot write (`agent_refused`), and neither can a host listed in
     `notes.servers` (`decisions:servers-queue-note-writes`). Without `-t`, the writer
     pin and the time-zone check also apply, as for the snooze sweep.
5. **Docs.** `docs/agents.md` gets a "Today links" section that owns the rule, the
   outcomes and the receipt. Run `just docs-gen` for the CLI pages.

**Tests.** A shared vector file under `tests/fixtures/` covers each outcome and
destination; the plugin phase copies it. Also check: a Blocked or future-dated task
keeps its hold, date and prerequisites; a removed link stays removed after a second run
and when it was removed before pickup; an automatic link never lands in a running
session; with no daily note nothing is written and a later run links.

## Phase: tick_step

Add the `agents` step to `STEPS` in `src/native/tick/catalog.rs`, right after `snooze`:
five minutes, two-minute ceiling, `agents today -w -q -f json`, and the same
today's-note-is-ready gate. Add its adapter (`linked 2 under FIX, RSCH` or
`nothing to link`), the help text, step names, completion, and `docs/tick.md` plus
`docs/reference/configuration.md`. `tick.steps.agents: off` turns it off. Leave the
shared config alone, for the reason above.

**Tests.** Extend `tests/cli/tick.rs`: order, cadence, off, wrong writer, a missing
daily note that waits without using up the interval, and a task from Keep linked by the
first tick after its pickup reaches the vault.

## Phase: capture_link

**bob-cli only.** This is the path where tagging and linking are one write.

1. **Find the tasks.** `detect_agent_todos` in `src/native/capture/agent_todos.rs`
   already works out which tasks a draft newly tags, but it stops early when no task has
   a TODO. Split that list out and use it for both. Only a settled preview whose notes
   mention `#agent` may do this work
   (`decisions:capture-keystrokes-have-latency-budgets`).
2. **Link after the moves.** Run the planner after `apply_inbox_routes` in
   `src/native/capture/plan.rs`, so the type and path come from the task's final home,
   and before the block trackers, type agreement and plan budget finish. Previews and
   the commit must plan the same bytes.
3. **Never reuse the `!` link for a Blocked task.** It removes the date and
   prerequisites.
4. **Receipt.** Write it after `commit_capture_batch` succeeds, never in a dry run.
5. **Report.** Results gain `agent_handoff`: `supported`, `needs[]` (empty until the
   next phase) and `day_links[]` with `task`, `outcome`, `pomodoro`, `created` and
   `text`. The terminal prints the text under the task, with the plan count when it
   changes:

   ```text
   @sase_bob^nightly-sync Fix the nightly sync %o:agent

     + [*] #task Fix the nightly sync #agent ^nightly-sync
     🍅 links under FIX                                   plan 11 → 12 of 13
   ```

6. **Copy and docs.** The `#agent` row in the TAGS menu and `bob tags list` reads
   `Hand to a SASE agent · links it into today`. Update `docs/capture.md` (Tags says a
   tag leaves the daily note alone), `docs/reference/json-capture.md` and
   `docs/reference/capture-syntax.md`.

**Tests.** New and existing tasks; recipe and notes beside the tag; `@note:id` and
`#name` keep their own destination; a Blocked task, a snoozed one and one in a closed
Pomodoro; `%o:off`, `%o:hide` and recipe-only edits leave the daily note alone; an agent
that adds `#agent` is still refused first. Run `scripts/dev/bench_capture` before and
after, and record both on the bead.

## Phase: capture_home

**bob-cli only.** This is your requirement 1.

- **A dry run always succeeds** and lists what is missing in `agent_handoff.needs[]`:
  `item`, `line`, `title`, `missing` (`home`, `block_id` or both), ID suggestions when
  the home is known, and a splice for the draft. A task with something missing shows no
  link line yet.
- **A real run writes nothing** and refuses with `agent_home_required`, in the style of
  `ref_parent_required`. The message ends with the finished draft to run, with
  `@<area-or-project>` where only Bryan can decide.
- **A new task** gets its answer in the draft, as `@sase_bob^fix-nightly-sync`. Place it
  before any `%sase:`, because everything after that is recipe text. A draft built from
  a template has no safe place, so return no splice and say what to type.
- **A task already in an inbox** becomes an `inbox_route` candidate even though only its
  tag changes, marked `required: true`. Keeping it there is refused. The move, the tag
  and the link are one write, so no sync ever sees a tagged task in an inbox.
- **Which tasks.** Only tasks whose `#agent` this draft adds, typed or as `%o:agent`.
  Reopening, carrying or splitting an already tagged task keeps today's behavior.
- **Order of questions.** The agent refusal comes first, then home and name, then the
  existing cards, and the TODO card last (`decisions:task-todos-ask-but-never-block`).
- **Other callers.** Check every in-process user of capture, such as `bob gkeep pull`
  and `bob gmail sync`. None may start failing because of the new refusal.

Some drafts that work today will refuse, so land this as `feat(capture)!` and raise
`GRAMMAR_REVISION` by one. Do not touch versions or the changelog
(`decisions:bob-cli-releases-ride-a-daily-train`). Use `is_inbox_note` for what counts
as an inbox.

**Tests.** Every combination of missing home and ID, both marker positions, lists and
several items; a recipe that is unchanged byte for byte after the splice; an inbox task
that moves, is tagged, and is linked by its new path in one write; a refused "keep"; and
applying a splice, then capturing, with no second refusal.

## Phase: mac_card

**bob-mac-capture only**, opened through `/sase_repo`. Bob owns the grammar, the
splices, the names and the wording (`decisions:mac-capture-is-a-thin-client`). Adapt the
existing File under card (`CaptureRefFileUnder.swift`, `CaptureRefParentPicker*.swift`)
and `BlockIDField.swift`. Do not build a second card.

If something is missing, the preview says so quietly, and Return opens the card:

```text
Fix the nightly sync %o:agent
  🤖 Needs a home and a name · ⏎ choose

┌ 🤖 Give this task a home ──────────────────────────────┐
│  Fix the nightly sync                                  │
│                                                        │
│  Home    sase▌                                         │
│        ❯ sase_bob        project · dev › sase          │
│          sase            project · dev                 │
│  Name    ^fix-nightly-sync              ⇥ next idea    │
│                                                        │
│  🍅 links under FIX · plan 11 → 12 of 13               │
│  ⏎ Capture    ⌃⏎ Capture and open    esc Back to draft │
└────────────────────────────────────────────────────────┘
```

- **Home first**, because a free name depends on the note. Inboxes are never listed. The
  last home used for an agent task is selected, remembered apart from reference parents.
- **Names come from `capture-complete`** for the draft with the chosen home in it. A
  used name shows Bob's row for it and holds Return. Keep the old suggestion on screen
  while the next one loads.
- **Only what is missing can be edited.** With just the ID missing, the card is one
  filled field and one Return.
- **The draft stays the truth.** Accepting splices the answer in and submits. Esc leaves
  the draft as it was. Several items are asked one at a time.
- **An inbox task** uses the current inbox card, without Keep when Bob says `required`.
- **The link line** shows in the preview and in the notice after capture, in Bob's
  words. A `blocked` or `deferred` line is dimmed, not a warning.
- **An older Bob** has no `agent_handoff`, so the app captures as it does today. An
  older app shows Bob's refusal text and keeps the draft.

Update the panel docs (`docs/pickers.md`, `docs/capture-previews.md`,
`docs/task-tags.md`, `docs/keyboard.md`, `docs/protocol.md`) and generate fixtures from
the real `bob`. Check VoiceOver labels and light and dark renders. Follow that
repository's rules for compiling, `Scripts/macos-ci-check` before landing and `--landed`
after each push, both through `/sase_monitor`.

## Phase: task_card

**bob-plugins only**, opened through `/sase_repo`. Edit `src/` fragments, never the
generated `main.js`. The Agent stage is still being finished by `bob-cli-17y.1`; its
phases `.5` and `.6` change the same fragments. If either is open when you start, wait
for it to land through `/sase_monitor`, then build on what landed.

| Surface                           | Change                                                                    |
| --------------------------------- | ------------------------------------------------------------------------- |
| Agent stage, **Writes**           | One more line with the planned outcome, such as `🍅 FIX · today`          |
| Agent stage and Tags, no block ID | Show the ID Bob will add, such as `^fix-login-redirect`; Enter accepts it |
| Agent stage and Tags, in an inbox | Dim `#agent` and say `Give it a home first · Ctrl+Shift+M`                |
| Notice                            | `Armed for @athena · Plan · 🍅 FIX`                                       |
| Take back (`x`)                   | Keeps the link and says `still linked under FIX`                          |
| `#agent` capsule tooltip          | `Linked under FIX today` or `Links in when it starts`                     |

- **One edit, then one call.** The card makes one undoable edit to the task: tag,
  recipe, block ID, and Ready to Next with the existing stamp. It saves the note, then
  runs `bob agents today -w -t <task> -f json`, which touches only the daily note. The
  Took card already finishes this way.
- **A failed call is quiet.** The tag stays, the notice says the link will come when the
  agent starts, and the pickup check adds it. Mobile has no `bob`, so it always works
  this way there.
- **The preview line** comes from the read-only form of the same command, or from a
  small mirror tested against the shared vectors. It never delays the stage's first
  paint.
- **Mint IDs** with the existing helper in `082-blocks-mint.js`, against the IDs in the
  note.
- **The walk** still advances once after the write.

> [!decision] inbox_on_card = dim Dim `#agent` on inbox tasks in both places. Enter only
> repeats the hint, so the inbox gate that writes first and moves later is never
> reached.

> [!decision] inbox_on_card = picker Enter on `#agent` opens the existing inbox route
> picker, without Keep. Move the task first, reopen the Agent stage on the moved row,
> and tag only from there. Esc writes nothing. The Tags stage keeps the dimmed row and
> points to `a`.

> [!decision] take_back_unlinks Taking a request back also removes the link, but only
> one that Bob added today, that has no notes under it, and that sits in an open untimed
> Pomodoro. The notice says `link removed`. Any other link stays.

Update `docs/task-card.md` here and `docs/task-tag-marks.md` in bob-cli. Bump the
changed plugin versions, run `npm run build`, `npm test` and `npm run docs:check`,
refresh the stage's screenshots, and deploy with `bob plugins sync`. Never pass `-F`.

## Phase: finish

1. **Prove the paths** in throwaway vaults with a throwaway `BOB_CONFIG_FILE`: a new
   task from Capture; one missing its home and ID; an existing inbox task; a Blocked
   task that is later picked up; a Keep-style pickup with no link; a removed link that
   stays removed; and the Task Card in scratch Obsidian. Use fixture agent notes. Do not
   launch real agents or write to Bryan's vault.
2. **Guides.** Say what now happens by itself in
   `docs/guides/launch-an-agent-from-your-phone.md` and
   `docs/guides/finish-a-task-before-an-agent.md`, and link both to the "Today links"
   section. Fix any remaining text that says a tag leaves the daily note alone.
3. **Evidence.** List the commits of all three repositories, the bench numbers and the
   screenshots on this phase's bead for the land agent.

> [!decision] record_today_link_rule Through `/sase_memory_write`, add
> `decisions:agent-tasks-land-in-today`: the two moments, the outcomes, once a day,
> never into a running session, and no `#agent` from Capture without a home and an ID.
> Give the rejected options: linking inside the claim (servers must not write the daily
> note), a prompt at pickup, and linking Blocked tasks. Mark the three older records as
> superseded in part, for a newly added `#agent` only, with back-links. Then run
> `sase memory init`. Without this decision, those records will still say a tag never
> touches the daily note.

## Rules for every phase

- Work in the repository your phase names. Open the others through `/sase_repo`.
- Never edit files in Bryan's vault. Read-only `bob query` is fine.
- Bob refuses `#agent` from agents, by design. Test it only as the existing tests do, in
  a temporary vault with its own config that names no agent variables. Never work around
  the refusal in the real vault.
- `bob-cli-181` changes `plan_task_link`, new-task births and
  `src/native/snooze/plan.rs`. Rebase before you start, and use its helpers if it has
  landed.
- In bob-cli, run `sase tool run check` through `/sase_monitor`, and `just docs-check`
  when docs change. Put scratch files under `$TMPDIR`.
- These decisions govern the work and stay as they are:
  `decisions:servers-queue-note-writes`, `decisions:projects-block-from-prj-line`,
  `decisions:today-is-read-from-the-ledger`, `decisions:task-lanes-are-sticky`,
  `decisions:open-pomodoro-names-follow-task-links`,
  `decisions:unblocked-tasks-are-offered` (it rejects guessing the next task; here Bryan
  has already acted on this one), `decisions:task-card-tags-toggle-catalog` and
  `decisions:machine-owns-agent-request`.

## How you check it

1. Send yourself a Keep note tagged for an agent. Within about five minutes of the
   pickup reaching your Mac, today's note has its link.
2. Capture `Try this %o:agent` with no home. The card asks, lists no inbox, and the task
   never appears in `mac_inbox.md`.
3. Remove the link that Bob added. It stays gone for the rest of the day.

Steps 1 and 3 need the new Bob on your Mac. Step 2 also needs the new Mac Capture.

## Landing this epic

The land agent owns the sponsoring bead's evidence. Before closing this child epic,
check that all three repositories are pushed with green CI and that the plugins are
deployed. Then record the return, adding the main commits as further `-e` values, and
close the epic as usual. Do not close `bob-cli-183` without this return.

```bash
sase bead return bob-cli-183 -o done \
  -s 'Agent tasks now link into today when tagged and again at pickup; Capture asks for a home and block ID first' \
  -v 'Capture "Try this %o:agent" with no home: the card asks and lists no inbox. Launch from Keep: today gets the link within about 5 minutes of pickup.' \
  -e plan:202612/agent_task_today_links.md \
  -e research:202612/agent_task_today_links/agent_task_today_links__final.md
```

If the plan was archived under another name, use the reference that `sase bead read`
shows for this epic. If the `research:` label does not resolve, use
`file:explicit:6843e49d8a5e060fedf5a1c2`.

## Follow-ups

Neither is part of this epic.

- **Agent work with no recorded time.** Show, at the end of the day, the agent tasks
  that are linked but have no time. This is the larger gap in the log. Look at it after
  a week of automatic links.
- **Closing without a time removes the link.** That erased 3 of the 4 links that went
  away. Check whether `bob agents accept` does the same.
