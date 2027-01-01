---
tier: epic
title: Waiting agents get their machine when they can start
goal: "A task that has to wait keeps `sase @auto` in its block. Once nothing holds it,
  athena picks the machine and the agent starts, and the waiting chip says what will
  start it.

  "
research:
  - ref: research:202701/starts_after_deferred_machine_pick/starts_after_deferred_machine_pick__final.md
    why:
      Sets the rule (pick when nothing holds the agent), athena as the only picker, the
      readers-first order, the edge cases and the seven key tests
decisions:
  blocked_too:
    ask:
      Should Blocked tasks tagged `#agent` keep `@auto` too, not only "starts after"
      ones?
    default: true
    why: Their pick goes stale the same way, and one rule is easier to remember
    answer: true
  partial_starts_next:
    ask: Should an agent that ends `partial` also start the next one?
    default: false
    why: Only 5 of 313 finished runs ended that way, and the missing part may matter
    answer: false
  review_templates:
    ask: Should the week and quarter review templates switch to `%sase:auto` now?
    default: false
    why:
      They name no machine today and run on athena; move them once the new pick has
      proved itself
    answer: false
  pick_record:
    ask: Should a new decision record replace "never `@auto`" for waiting tasks?
    default: false
    memory:
      - decisions:capacity-pacing-picks-at-capture
      - decisions:waiting-agents-pick-late
    answer: true
  pacing_term:
    ask:
      Should the Capacity Pacing glossary term say that waiting tasks get their machine
      later?
    default: false
    memory:
      - glossary:capacity-pacing
    answer: true
phases:
  - id: words
    title: Say what starts a waiting agent
    depends_on: []
    size: small
    description:
      "words: add one line to the waiting chip's tooltip and to `bob agents requests`
      that says what will start the agent, held in the shared vectors, then deploy the
      plugin."
  - id: contract
    title: Teach bob to read @auto
    depends_on:
      - words
    size: medium
    description:
      "contract: report `auto: true` for a stored `sase @auto`, give it its own
      sentences and mark, and stop the start preview from skipping tasks with an open
      TODO."
  - id: place
    title: bob agents place and its queue change
    depends_on:
      - contract
    size: medium
    description:
      "place: add the command that picks a machine for a released `@auto` task and the
      `place_task` note-queue change that carries the name to the vault."
  - id: dispatch
    title: sase-bob asks for the pick
    depends_on:
      - place
    size: medium
    description:
      "dispatch: accept `@auto` in sase-bob and call `bob agents place` once a settled
      task has nothing left to wait for, before any reservation."
  - id: pill
    title: A calm @auto pill in Obsidian
    depends_on:
      - contract
    size: medium
    description:
      "pill: draw `@auto` as a muted dashed pill everywhere the plugins show a task's
      machine, fix the twin start check, and deploy the plugins."
  - id: write
    title: Capture keeps @auto for waiting tasks
    depends_on:
      - place
    size: medium
    description:
      "write: make `bob capture` save `sase @auto` for tasks that cannot start yet,
      behind a switch that is off by default, within the preview's latency budget."
  - id: turn-on
    title: Update the machines and turn it on
    depends_on:
      - dispatch
      - pill
      - write
    size: medium
    description:
      "turn-on: update bob, sase-bob and the plugins on every machine, confirm the Mac
      can make `place_task`, turn the switch on in chezmoi, and check the chain."
proposed_by: bbugyi200.apollo.bob-cli-1by.plan
proposed_with: claude/opus
parent_bead: bob-cli-1by
decided_by: reviewer
decided_via: tui
create_time: 2027-01-01 18:56:27
status: wip
---

- **PROMPT:**
  [prompts/202701/waiting_agents_pick_late.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202701/waiting_agents_pick_late.md)

# Plan: Waiting agents get their machine when they can start

## What this changes

"Starts after" already launches agents. A waiting agent starts when the other task's
agent finishes with `done`, or when you check that task off. Closing the task was never
required. What goes wrong is the machine: `%sase:auto` picks one when you save, even if
the agent can't start for hours.

**The rule:** _Bob picks the machine when the agent can start. If that is now, it picks
as you save. If not, the block says `@auto` until then._

| Moment                           | Block          | What you see                                                       |
| -------------------------------- | -------------- | ------------------------------------------------------------------ |
| You save a task that has to wait | `sase @auto`   | `runs on ○ auto · picked when it can start`                        |
| It waits                         | `sase @auto`   | Muted dashed `@auto` pill, and a `⧗` chip that says what starts it |
| Nothing holds it                 | `sase @apollo` | The usual apollo pill, in its color                                |
| It runs                          | `sase @apollo` | The usual agent link                                               |

A task that can start right away saves exactly as it does today.

**Is it worth it?** Yes, if it stays small. In the report's replay, the machine picked
at save time was full while the other had room about 1% of the time, so agents won't
start noticeably sooner. You get an honest preview, and a waiting agent stops counting
against the machines your _ready_ tasks could use. The cost is a later start, up to
about two minutes by the report's estimate, while the new name settles and syncs.

If you only want the clearer wording, send this back with "phase `words` only". It ships
by itself.

## Changes to your requirements

These come from the report,
`research:202701/starts_after_deferred_machine_pick/starts_after_deferred_machine_pick__final.md`.

| You asked for                                    | This plan does                                                | Why                                                                                              |
| ------------------------------------------------ | ------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| "Starts after" launches an agent                 | Keeps the launch rule and explains it in the tooltip          | It already launches on `done`                                                                    |
| Resolve `auto` when the other task is **closed** | Resolves it when **nothing holds the agent**                  | In four of your five cases, the other task was closed 1.6 to 35.9 hours after its agent finished |
| Keep `auto` while the other task is **open**     | Keeps it only while the agent **can't start**                 | An open task whose agent is `done` holds nothing                                                 |
| Only "starts after"                              | Also Blocked tasks tagged `#agent` (your call, `blocked_too`) | Same stale pick, one rule                                                                        |
| _(not stated)_                                   | Only athena, the default machine, picks                       | Two servers could pick differently and both launch                                               |
| _(not stated)_                                   | Drafts without `#agent` still get a machine on save           | You chose that in the pacing plan                                                                |

## What only you can do

Agents don't edit the vault, so two small things are yours:

- **Fix the label's description.** It still says "a reminder, not a blocker":

  ```bash
  bob relations describe "starts after" "Begins once the other task's agent is done, or you check it off."
  ```

- **Close `sase_bob#^starts-after-return`** if you agree that this covers it. "Starts
  after" already starts on a `done` return, and its `%sase:auto` TODO is this plan. Keep
  it open if you want agents to start after _any_ return, even a failed one.

## Governing decisions

- `decisions:agents-wait-on-their-tag`: what holds an agent. Unchanged, unless
  `partial_starts_next` is yes.
- `decisions:capacity-pacing-picks-at-capture`: room first, then the shortest line, then
  a visible fallback. This plan departs from clause 1 for waiting tasks only. It had
  rejected `@auto` in notes because every reader would have to learn the word and nobody
  would own the request. Here the readers learn it first, and athena owns it.
- `decisions:machine-owns-agent-request` and `decisions:machine-is-known-by-its-row`:
  `@auto` belongs to the default machine, as unknown names already do.
- `decisions:servers-queue-note-writes` and
  `decisions:queued-claims-land-on-edited-tasks`: servers queue the name, the Mac writes
  it, and your own edits win.
- `decisions:task-todos-ask-but-never-block`: an open TODO holds neither the pick nor
  the launch.
- `decisions:capture-keystrokes-have-latency-budgets`: `write` names its lanes and shows
  numbers from before and after.
- `decisions:mac-capture-is-a-thin-client`, `decisions:task-owned-sase-blocks`,
  `decisions:capture-edits-sase-blocks`,
  `decisions:bob-reads-capacity-from-the-gateway`, and
  `decisions:bob-cli-releases-ride-a-daily-train` also apply and are unchanged.

## Where the code differs from the report

- **The TODO mismatch is in three places.** The report names bob's `can_start`. The
  plugin's `agentWaitsCanStart` and `docs/task-relations.md` §24.5 say the same wrong
  thing.
- **The pick must come before the refusal row is cleared.** Intake clears that row on
  every tick in `_make_ready`. Picking after it would make the "every machine is
  excluded" row flicker.
- **The queue protects sase fences.** `made()` in `note_queue/dispatch.rs` refuses any
  change to one, so the new change type needs a narrow exception for the machine word.
- **Mac Capture needs one docs fix.** Its code is fine, but `docs/sase-recipes.md` says
  the saved task "never says `auto`".

## Rules for every phase

- Work in bob-cli unless the phase names another repo. Open others with
  `sase repo open`: `bob-plugins`, `chezmoi`, `bob-mac-capture`, and
  `gh:bobs-org/sase-bob`.
- Run bob-cli checks through `sase tool run check`. Never build on hypnos.
- Every contract change is additive, so no `!`. Don't edit `Cargo.toml` versions or
  `CHANGELOG.md`.
- Never write to the live vault by hand. Test in throwaway vaults under `$TMPDIR`.
  Deploying plugins with `bob plugins sync` is fine; never add `-F` on your own.
- Record follow-ups as `PROPOSED FOLLOW-UP:` notes on your phase bead.

## Phase `words`: say what starts a waiting agent

Repos: bob-cli and bob-plugins.

Give each wait reason a second line, stored in the shared vectors as a new `starts`
field (`null` where there is none):

| Reasons                                                                                                | Line                                                       |
| ------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------- |
| `agent_active`, `agent_requested`, `redo_pending`, `agent_unreadable`, `agent_asks`, `request_refused` | Starts when its agent is done, or when you check it off    |
| `no_agent`, `agent_dropped`, `agent_logged`                                                            | Starts when you check it off, or when an agent finishes it |
| `agent_failed`, `agent_partial`, `agent_declined`, `agent_unknown`                                     | Check it off to start this agent anyway                    |
| `target_*`, `not_a_task`, `loop`                                                                       | None. The link has to be fixed first                       |

With several unfinished waits, show one line: `Starts once each is done or checked off`.
Leave it out if any of them is refused. The line goes after the reasons and before
"Click to open it". The chip itself doesn't change.

- bob-cli: `src/native/agents/waits.rs`, `waits/words.rs`, the text output in
  `requests_cli.rs` (dimmed, next to the reason),
  `tests/fixtures/agent_waits/vectors.json`, and `docs/task-relations.md` §24.
- bob-plugins: `142u-agent-waits-model.js` and `142v-agent-waits-marks.js` in
  `plugins/bob-ledger-tools/src/`, the byte-for-byte copy of the vectors, and
  `docs/agent-waits.md`. Build, validate, run `npm run docs:check`, then
  `bob plugins sync`.

> [!decision] partial_starts_next Also make `agent_partial` a finished reason in both
> implementations, the vectors, and the docs. It then has no `starts` line.
> `decisions:agents-wait-on-their-tag` would become wrong, and this plan has no
> permission to edit it, so leave a `PROPOSED FOLLOW-UP:` note.

**Done when** both repos pass on identical vectors and a tooltip reads, for example:

```text
Waits for “Fix the parser”
Its agent is still working
Starts when its agent is done, or when you check it off
Click to open it
```

## Phase `contract`: teach bob to read `@auto`

- **Requests JSON.** `machine` gains `auto: true` when the block says `@auto`, and omits
  the key otherwise. Keep `known: false`, `source: "block"`, and the default machine as
  owner. An older sase-bob then refuses that one task instead of launching it without a
  machine. Don't add a `source` value: that made today's sase-bob reject every request.
- **Sentences** in `waits/words.rs`, with vectors. Blocked and waiting combine as they
  do today:

  | State            | Sentence                                             |
  | ---------------- | ---------------------------------------------------- |
  | Waiting          | Bob will pick a machine after “Fix the parser” lands |
  | Blocked          | Bob will pick a machine once unblocked               |
  | Nothing holds it | Bob is picking a machine                             |

- **Marks.** `task_link_marks/agent.rs` paints unknown machines as a warning. Give
  `auto` a neutral case without a hue.
- **Start preview.** `NoteView::can_start` in `agents/requests.rs` must stop requiring
  an empty TODO list. Dispatch starts those tasks, so the "starts 1 agent" preview was
  wrong. Fix §24.5 of `docs/task-relations.md` too.
- **Docs:** `docs/agents.md` (Requests), `docs/reference/json-outputs.md`, and
  `docs/reference/compatibility.md`.

**Done when** the vectors cover `@auto` waiting, blocked, both, and free, and requests
without `@auto` are byte-identical to before.

## Phase `place`: `bob agents place` and its queue change

```text
bob agents place -t <locator> -e <intent-digest> -o dispatch [-b <dir>] [-f json]
```

Model it on `bob agents anchor` and `bob agents refuse`, including help, colors, and
short options.

**Before the vault lock**

1. Refuse with `wrong_machine` anywhere but the default machine.
2. If this server has to queue the change and the enrolled machine can't make
   `place_task`, refuse. Never use the direct write that `route()` in
   `note_queue/enqueue.rs` falls back to.
3. Read capacity with `collect_capacity(rows, false)`. That reading is at most 20
   seconds old.

**Under the lock**

4. Read the task again with queued changes applied. It must have a block ID, be open,
   tagged `#agent`, and not Blocked, have every wait finished, and match the digest. An
   open TODO doesn't matter. If the block already names a machine, return
   `changed: false`.
5. Pick with today's `pick_machine`. First promise one unit for every _other_ task that
   is tagged, can start, and names a machine, so agents released together spread out.
6. Write the name, or queue `place_task`. Change only the machine word in the fence
   opener.

| Case                                        | Result                                                                               |
| ------------------------------------------- | ------------------------------------------------------------------------------------ |
| Pacing is off, or no reading is usable      | The pacing fallback (the default machine, or the first allowed one), with the reason |
| Every machine is excluded                   | `capacity_pacing_excluded`, naming the setting                                       |
| The task is held again, or its text changed | A refusal that sase-bob can retry                                                    |

The JSON reply carries the locator, machine, the pick's reason and summary, both
digests, `changed`, and `queued`.

**`place_task` version 1** holds the locator, before and after text, intent digest, and
machine. The Mac applies it by block ID while the task is open and still says `@auto`.
If the block names a machine by then, the change counts as made, with no conflict, so
your name wins. Edits elsewhere in the task don't stop it. Let `made()` accept a change
to the machine word from `auto` to a name, and nothing else in the fence.

**Docs:** a "Placing a waiting task" section in `docs/agents.md`, the queue table in
`docs/vault-git-sync.md`, the JSON reference, and the generated CLI pages
(`just docs-gen`).

**Done when** tests cover:

- Each refusal, and the fallback with pacing off.
- Two tasks released together on machines with equal room, which get different machines.
- A name typed while a pick is queued, which stays.
- A note edited elsewhere while a pick is queued, which still gets the name.
- A server whose enrolled machine lacks `place_task`, which writes nothing.
- A held task with an open TODO, which still gets a machine once released.

## Phase `dispatch`: sase-bob asks for the pick

Repo: `gh:bobs-org/sase-bob`.

- **Read it.** `MachineOwnership` in `models.py` accepts `auto`. `scan.py` doesn't raise
  `unknown_sase_machine` for it, and the arming check in `commands.py` doesn't refuse
  it.
- **Call it.** In `Intake._decide`, after the wait check and the anchor, and before
  `_make_ready` and `_reserve`: if the intent is settled and says `@auto`, call
  `bob agents place` and stop for this tick. The new name changes the digest, so the
  task settles again and launches by the normal path on the machine it names. Never
  reserve or launch a task that says `@auto`.
- **Handle errors.** Exclusion of every machine becomes one steady refusal row that
  names the setting. `wrong_machine` is forgotten, and `not_writer` raises, as for the
  other calls. Anything else waits for the next tick.
- **Show it.** `scan --dry-run`, the preview, and status say `Bob will pick a machine`
  instead of naming one.
- **Docs:** `docs/dispatch.md` ("Waiting for another task"), `docs/bob-contracts.md`,
  and `docs/commands.md`.

**Done when** tests, with an end-to-end run in a throwaway vault, show:

1. The other agent ends `done` while its task stays open: the block gets a name and the
   agent starts exactly once.
2. It ends `partial`: nothing is picked until the task is checked off. (Reverse this if
   `partial_starts_next` is yes.)
3. athena picks apollo while the Mac is asleep: apollo starts it once from the queued
   change, and the Mac later applies both changes cleanly.
4. A held task with an open TODO still gets a machine and launches.
5. With every machine excluded, the row stays the same across ticks.

## Phase `pill`: a calm `@auto` pill in Obsidian

Repo: bob-plugins. This phase needs the new requests field but not the command.

- **New kind `auto`** in the pill decision, which has three identical copies: `264p` in
  bob-ledger-tools, `319b` in bob-navigation-hotkeys, and `069p` in bob-sase. Keep them
  identical.
- **Look:** muted text, a dashed border, and no machine color or warning tone. It must
  read as "not yet", in light and dark themes, and stay distinct from the
  unknown-machine pill.
- **Title:** `Bob picks the machine when this agent can start`.
- **Everywhere a machine shows:** the agent capsule's sentence in `138c` (use the
  `contract` phase's sentences), `142p`, the Task Card (`319i`, `355a`), bob-sase's
  card, and both `styles.css` files.
- **Fix the twin:** `agentWaitsCanStart` in `271q` drops its TODO condition.
- Copy the vectors, update `docs/agent-waits.md`, build, validate, run
  `npm run docs:check`, and deploy with `bob plugins sync`.

**Done when** tests cover the new kind in all three copies, and rendered light and dark
views show `@auto`, a named machine, and an unknown machine side by side.

## Phase `write`: capture keeps `@auto` for waiting tasks

**Switch:** `agents.capacity_pacing_waits`, default `false`. It only matters while
`agents.capacity_pacing` is on. Document it in `docs/reference/configuration.md`.

With it on, an item that says `%sase:auto` and is tagged `#agent` is **held** when any
of its waits is unfinished.

> [!decision] blocked_too It is also held while the task is Blocked.

- **Held items** save `sase @auto`, report `machine: "auto"`, and carry
  `machine_pick: {source: "auto", reason: "waiting", summary: "picked when it can start"}`
  without a hue. The CLI prints a dim `○`.
- **Held items promise nothing,** named ones included. A ready task in the same draft
  sees the machines as they are.
- **Everything else is as today.** Adding a link to a task that names a machine keeps
  the name. Typing `%sase:auto` on it again defers it. Recipe mistakes still show at
  once.

**How to decide.** `machine::resolve` runs near the start of `plan_capture_batch_inner`,
before waits are known, and `judge_links` sees only new links. Recommended shape: guess
which items are held from the draft, plan once, then judge _all_ of each item's waits in
the staged notes with `DraftVault`. Plan again, once, only if a guess was wrong. Skip
all of it when the switch is off or no tagged item says `%sase:auto`.

**Latency.** The lane is the capture dry-run preview, which must settle within 150 ms
(p95) on the Mac. Measure `parse-sase-auto` and `dry-run-sase-auto` before and after in
a throwaway vault, and add `dry-run-sase-auto-held` with one waiting link and one wrong
guess. A missed budget or a regression over 20% stops the phase. Record the numbers in
`docs/develop/capture-performance.md`.

**Docs:** `docs/capture.md`, the Capacity pacing section of `docs/agents.md`, and the
capture syntax, JSON, and compatibility references.

**Done when** tests show:

1. With the switch off, or nothing held, the saved note and JSON are byte-identical to
   today.
2. A waiting task followed by a ready one: the ready task's pick ignores the waiting
   one.
3. A link to an open task whose agent is already `done` picks at once.
4. An existing task held by an older link keeps `@auto` when `%sase:auto` is typed on
   it.
5. An untagged draft still gets a machine.

## Phase `turn-on`: update the machines and turn it on

Repos: chezmoi and bob-mac-capture. Readers must be live everywhere before anything
writes `@auto`.

1. Update bob and then sase-bob on athena and apollo from their primary checkouts,
   fast-forward only, holding the dispatch lock while sase-bob moves. Leave any checkout
   with local changes alone and report it.
2. Update bob on the Mac with its `just install`, which downloads the CI build. Confirm
   the plugins from `words` and `pill` are deployed.
3. Let the Mac sync twice. `bob vault-sync status` on both servers must list
   `place_task` v1.
4. Set `agents.capacity_pacing_waits: true` in `home/dot_config/bob/config.yml`, and
   correct the comments that say the name is always written on save. Commit, then run
   `chezmoi update -a --force` on all three machines.
5. Check without touching the vault: a `bob capture` dry run of a waiting draft says
   `auto`, and one that can start names a machine. Then follow the next real chain if
   one exists. Otherwise say plainly that no real chain has run yet.
6. Fix the "never says `auto`" sentence in bob-mac-capture's `docs/sase-recipes.md`. Run
   its docs check, and `Scripts/macos-ci-check --landed` after the push through
   `/sase_monitor`.

If the Mac is asleep or can't be updated, leave the switch off, finish the rest, and
report the remaining steps. Don't force it.

**To undo:** turn the switch off. New saves name a machine at once again, and tasks that
already say `@auto` still get theirs.

> [!decision] review_templates Change the two "starts after" chains in `task_templates`
> (week and quarter reviews) to `%sase:auto`, and check each with a dry run.

> [!decision] pick_record Add the record `decisions:waiting-agents-pick-late`: a tagged
> task that can't start keeps `@auto`, and the default machine picks once nothing holds
> it. Mark `decisions:capacity-pacing-picks-at-capture` as superseded in part (clause 1,
> waiting tasks only), with a back-link and no other change. Use `/sase_memory_write`.

> [!decision] pacing_term Correct `glossary:capacity-pacing`, which says Bob "chooses
> once, when the capture is saved". Use `/sase_memory_write`.

Both memory edits default to no because you didn't ask for them. I recommend yes: once
the switch is on, both notes say something false for waiting tasks. If they stay off,
leave a `PROPOSED FOLLOW-UP:` note, unless you turned them off yourself.

## Edge cases

| Case                                                      | Result                                          | Phase               |
| --------------------------------------------------------- | ----------------------------------------------- | ------------------- |
| Several agents are released together                      | They spread out                                 | `place`             |
| You type a machine before the pick, or while it is queued | Your name stays                                 | `place`             |
| The task is unblocked, or the link is removed             | It is picked like any other release             | `dispatch`          |
| The other task is canceled, or the links form a loop      | Today's warning row; nothing is picked          | `dispatch`          |
| No usable reading, or pacing is off                       | It gets the fallback machine, and Bob says why  | `place`             |
| The Mac is asleep                                         | It still launches; the note catches up later    | `place`, `dispatch` |
| athena is down                                            | It waits, like every task that names no machine | none                |
| You remove `#agent` while it waits                        | It stays `@auto`, and nothing runs              | none                |

## Not in this plan

Live gauges, moving a task once it has a machine, a new scheduler, deferring drafts
without `#agent`, and any Swift change.

## Landing

Before closing this epic, the land agent checks each phase's "Done when" list and
records the return on the sponsoring bead, with this plan's own `plan:` ref in place of
the placeholder:

```bash
sase bead return bob-cli-1by -o done \
  -s 'Waiting agents keep @auto until they can start, then athena picks the machine; the waiting chip says what starts them' \
  -v 'Hover a waiting chip in Obsidian: it says what starts the agent. Then save an #agent %sase:auto task that starts after an open one: it says @auto until the other agent is done.' \
  -e <plan-ref> \
  -e research:202701/starts_after_deferred_machine_pick/starts_after_deferred_machine_pick__final.md
```

If the switch is still off because the Mac couldn't be updated, use `-o partial` and say
so.
