---
tier: epic
title: Send Bob agent tasks to a chosen machine
goal: "Bryan can address a Bob `#agent` task to athena or apollo while capturing it,
  exactly that machine claims and runs it, and every surface shows where it will run.

  "
decisions:
  apollo_authority:
    ask: How much may apollo launch on its own?
    choices:
      match:
        Same as athena. Public projects are allowed and tagged tasks launch without a
        gate
      private_only:
        No gate, but tasks in public projects such as bob-cli refuse on apollo
      gated: Public projects are allowed, but every launch waits for your approval
    default: match
    why: Apollo is only useful if it can take the same tasks athena takes
    answer: match
  envelope:
    ask: How should a task's recipe fence name its machine?
    choices:
      at: "`sase @apollo`: short, and `@` already means where in capture"
      attr: "`sase machine=apollo`: self-explanatory, with room for more attributes"
    default: at
    why: It matches capture's own rule, and `sase` stays the first word either way
    answer: at
  default_row:
    ask: What should Return do on the untouched machine menu?
    choices:
      explicit: Writes `athena` into the draft; a second Return submits
      hostless: Accepts the default without writing a name; a second Return submits
      submit: Submits at once to the default machine and writes no name
    default: explicit
    why: The task keeps its machine even if the default changes later
    answer: explicit
  daily_caps:
    ask: How should the daily limit on new agent requests work with two machines?
    choices:
      each: 12 per machine, so up to 24 a day
      split: 6 per machine, so 12 a day in total as now
    default: each
    why: A shared total would need state that both machines can write
    answer: each
  record_decisions:
    ask: Record machine ownership in the decision and glossary memory?
    default: false
    memory:
      - decisions:task-owned-sase-blocks
      - decisions:capture-edits-sase-blocks
      - decisions
      - glossary
    answer: true
phases:
  - id: envelope
    title: Read and write a machine on the recipe fence
    depends_on: []
    size: medium
    description:
      "envelope: add the agents.machines config, one shared parser for the sase fence
      opener, and machine-preserving writes in every bob-cli path that touches a recipe."
  - id: ownership
    title: Give every request one owning machine
    depends_on:
      - envelope
    size: medium
    description:
      "ownership: report each request's owner in bob agents requests schema 3, limit
      dispatch writes to the owner, and stamp the claiming machine on the agent note."
  - id: bridge
    title: Make sase-bob work only on its own machine's tasks
    depends_on:
      - ownership
    size: medium
    description:
      "bridge: require schema 3, skip other machines' requests at intake, drop requests
      that move before launch, and refuse unknown machines and %dispatch with a fix."
  - id: plugins
    title: Keep and show the machine in Obsidian
    depends_on:
      - envelope
    size: medium
    description:
      "plugins: teach every fence twin and recipe writer the machine name, then show the
      machine pill on the opener row, the recipe card, and the Delegate view."
  - id: grammar
    title: Accept a machine in the capture recipe marker
    depends_on:
      - envelope
    size: medium
    description:
      "grammar: read %sase:<machine> as grammar 54 on new and existing tasks, with
      re-addressing, teaching refusals, a sase_machine span, and dry-run facts."
  - id: completion
    title: Offer the machine menu while typing
    depends_on:
      - grammar
    size: medium
    description:
      "completion: add the MACHINE menu with one-key names, stop %sa at the colon, and
      chain %o:a into the menu, all inside the capture latency budgets."
  - id: rollout
    title: Install everywhere and turn on routing
    depends_on:
      - ownership
      - bridge
      - plugins
    size: small
    description:
      "rollout: confirm that all three hosts run the new builds, then commit the chezmoi
      change that configures both machines and enables intake on apollo."
  - id: smoke
    title: Prove one task runs on apollo
    depends_on:
      - rollout
    size: small
    expect_commit: false
    description:
      "smoke: apply the config in order and follow a hand-typed apollo task from tag to
      return. It only deploys and observes, so it ends without a commit."
  - id: agent_card
    title: Follow and answer apollo runs from Obsidian
    depends_on:
      - ownership
      - plugins
    size: medium
    description:
      "agent_card: name the machine on agent chips and the Agent Card, and send gate
      answers to that machine's gateway with one pairing per gateway."
  - id: mac
    title: Bring the machine menu to Bob Mac Capture
    depends_on:
      - completion
      - smoke
    size: medium
    description:
      "mac: render Bob's MACHINE menu, machine color, and typed chain, and read marker
      bounds from Bob so recipe editing keeps working."
  - id: acceptance
    title: Check the whole flow on both machines
    depends_on:
      - agent_card
      - mac
    size: small
    expect_commit: false
    description:
      "acceptance: run the capture, re-address, swarm, gate, and sync-failure drills
      with Bryan. It only verifies live behavior, so it ends without a commit."
proposed_by: bbugyi200.apollo.research.a1.plan
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-21 16:10:10
status: wip
---

- **PROMPT:**
  [prompts/202612/agent_machine_routing.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/agent_machine_routing.md)

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                                                   | Why                                                                                         |
| ------------ | -------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| derives-from | [research:202612/agent_machine_routing/agent_machine_routing__final.md][1] | Its recommended pull design, requirement adjustments, and phasing are this plan's baseline. |

[1]:
  https://github.com/bobs-org/bob-cli--research/blob/HEAD/202612/agent_machine_routing/agent_machine_routing__final.md

<!-- sase:links:end -->

# Plan: Send Bob agent tasks to a chosen machine

## What changes for Bryan

Type `%o:a` at the end of a task and Bob writes `%o:agent %sase:` with a machine menu
open. Press `p` for apollo or `t` for athena, add a recipe if you want one, and press
Return. The task stores its machine on the recipe fence, and only that machine claims
and runs it.

````markdown
- [ ] #task Rebuild the gateway pairing flow #agent ^gw-pair
  ```sase @apollo
  %m:opus #plan
  ```
````

Tasks without a machine keep running on athena, so no vault migration is needed. Every
surface shows the machine as `● apollo` in one color.

This follows the research report's recommendation: run the same sase-bob on both
machines, and let Bob decide which one owns each task. `%dispatch` stays out of Bob
recipes, because the bead launcher ignores it and nothing on athena would see the remote
run finish.

## The ownership rule

Bob computes the owner from the block and `agents.machines`, so both machines reach the
same answer.

| The task's block                        | Owner                                           | What the other machine does |
| --------------------------------------- | ----------------------------------------------- | --------------------------- |
| No block, or no machine named           | The default machine (`agents.writer`, athena)   | Skips it                    |
| Names a configured machine              | That machine                                    | Skips it                    |
| Names an unknown machine, or is invalid | The default machine, which writes a refusal row | Skips it                    |

A task never falls back to another machine. If apollo is down, its tasks wait and say
so.

`agents.machines` is the feature's switch. Without it, plain blocks and capture behave
as they do today, and a block that names a machine is refused rather than run on athena.

## Where this plan differs from the report

The code or live hosts contradicted the report in these places. The plan follows the
code.

| Report                                                | What is true now                                                   | Effect                                                      |
| ----------------------------------------------------- | ------------------------------------------------------------------ | ----------------------------------------------------------- |
| Configure `dispatch_ok` for apollo                    | sase-bob `10f461a` removed it; every routed project dispatches     | Apollo's limits are its enabled projects and `allow_public` |
| Mix the machine into the intent digest                | The digest already hashes the raw fence, including the opener line | No digest change; tests pin it                              |
| Filter reactions and harvest by the note's machine    | Both walk the local ledger, and refresh already skips other hosts  | A regression test, not new filtering                        |
| `t` and `p` fall out of the existing tag rule         | That rule proves configured letters, prefixes, and segments only   | Bob derives the letters as a small new step                 |
| Nudge vault sync after each tick and stagger ticks    | A file watcher on each Linux host already syncs after a change     | Neither is built                                            |
| Colors `indigo` and `amber`                           | Bob has eight palette slots; `#agent` is already violet            | athena is blue, apollo is orange                            |
| Pin only the claim, anchor, refuse, and update writes | Guarded attachment reads use the same pin                          | They follow the owner too                                   |
| Plugins can come after the first apollo task          | The Task Card writes recipe fences and would add a second one      | Plugins ship before routing turns on                        |

Apollo and athena also enable different SASE projects. Apollo lacks actstat, roost,
sase-bob, sase-spotify, and snipstop. A task routed to one of those refuses on apollo,
and the row says so.

## Decisions that govern this plan

- `decisions:task-owned-sase-blocks` and `decisions:capture-edits-sase-blocks` define
  the fence and its capture edits. This plan extends both; the payload stays opaque to
  Bob.
- `decisions:task-tags-expand-unique-matches`,
  `decisions:type-accelerators-claim-one-letter`, and
  `decisions:capture-type-expansion-types-the-lead` define one-key expansion, peeling,
  and Return.
- `decisions:capture-percent-o-tags-tasks`, `decisions:capture-tags-existing-tasks`, and
  `decisions:capture-sigils-say-where-what-how` rule out per-machine tags.
- `decisions:mac-capture-is-a-thin-client` keeps all grammar in Bob.
- `decisions:capture-keystrokes-have-latency-budgets` requires before-and-after timings
  from `grammar`, `completion`, and `mac`. A regression above 20% blocks landing.
- `decisions:bob-cli-releases-ride-a-daily-train`: mark contract breaks with `!`; never
  edit the `Cargo.toml` version or `CHANGELOG.md`.

## Phase: envelope (bob-cli)

**Config.** Add `agents.machines` to `src/native/config/agents.rs`: an ordered list with
`name` (lowercase slug), `label`, `color` (palette slot), optional `key` (one letter of
the name), and `gateway_url`, which Bob validates as a string and otherwise leaves to
the plugins. Names and keys are unique, and `agents.writer` must be a member. A
malformed list becomes an `Invalid` value like `WriterPin::Invalid`, so agent listing
and manual binds keep working while dispatch and named machines refuse with
`config_invalid`.

**One opener parser.** Five places compare the fence info string to `sase`:
`note_tasks/sase_blocks.rs`, `task_children.rs` (twice), `task_tidy/mod.rs`, and
`capture_language/sase_block.rs`. Replace them with one shared parser:

- The first word is `sase` in any case; nothing else, or exactly one machine name, may
  follow.
- Any other trailing text is an invalid block with its own diagnostic, never an ordinary
  fence.
- Writers emit the lowercase canonical form, and `bob task tidy` normalizes tolerant
  spellings.

> [!decision] envelope = at The machine is written as `@apollo` after `sase`.

> [!decision] envelope = attr The machine is written as `machine=apollo` after `sase`.
> Read every `sase @name` in this plan as `sase machine=name`; capture syntax does not
> change.

**Classification.** The machine is reported separately from the payload. A fence with a
machine and no body is valid: its recipe is absent and its machine is set. A bare empty
fence stays absent. `revision` remains a hash of payload bytes only.

**Writers.** `task_block_layout/sase.rs` takes the machine and payload independently.
Tidy must stop deleting empty fences that name a machine. Move and archive stay
byte-for-byte, and split leaves the block in place. Merge coalesces only an equal
machine and payload pair; otherwise it refuses with `merge_sase_block_conflict`. Signed
agents still cannot add, change, or remove a machine.

**Safe interim.** Until `ownership` lands, `bob agents requests` (schema 2) reports a
block that names a machine as invalid. Today's sase-bob then refuses it instead of
running it on athena.

Extend the shared `task_anatomy` and `task_reqs` fixtures, and update the task anatomy,
merge, and configuration docs.

## Phase: ownership (bob-cli)

- Bump `bob agents requests` to `schema_version: 3` in every envelope and remove the
  interim rule. Each record gains
  `machine: {name, source: "block"|"default", known, owner, owned}`. The top level gains
  `machines: {current_host, default, configured}`. Hosts compare as `hostname_slug` does
  today.
- Replace `require_dispatch_writer` with an owner check on the bytes read under the
  vault lock. It covers `anchor`, `refuse`, claim binds, and guarded attachment and
  image reads.
- `update -O dispatch` checks the note, not the block, because a task can move after its
  claim. A claim stamps the sparse key `dispatch_host` from this host's name. A note
  without it belongs to the default machine.
- Keep `not_writer` for a host that is not a configured machine or an unset pin. Add
  `wrong_machine` (exit 2, nothing written) for a request that another machine owns. The
  message names the owner.
- Manual binds stay unpinned.

Commit with `feat(agents)!:`. Installing this build on athena before `bridge` pauses new
intake there: sase-bob refuses the schema, tags wait, and running work continues. Leave
installs to `rollout`.

Tests cover each row of the ownership table on both hosts, a machine edit between read
and write, and machine-only edits changing `intent_digest`.

## Phase: bridge (sase-bob)

Open `gh:bobs-org/sase-bob` with `/sase_repo`.

- **Contract.** Require requests schema 3 and parse `machine` and `machines`. Use one
  `owner_of` helper everywhere.
- **Intake.** Drop requests this host does not own before baseline and settling, and
  count them as `foreign`. When an observed line becomes foreign, forget it without a
  vault write. The new owner clears any leftover refusal row before reserving.
- **Moves before launch.** Check the owner at draft, claim, gate, and launch rechecks.
  If the task moved, drop the request, close its unlaunched bead as canceled, cancel its
  gate or grant, and settle the note with `moved to apollo · add #agent to run there`.
  Do not hold it: a hold expires into triage and would duplicate the work. A redo on a
  moved task waits with the same reason.
- **Refusals.** Each row states the fix:
  - an unknown machine lists the configured names;
  - `%dispatch` in a recipe points to `%sase:<machine>`;
  - a project that is not enabled on this machine names the machine;
  - a plain block whose recipe is only a machine name, or a machine name followed by a
    recipe sigil, came from an older client and says to write `%sase:<machine>`.
    Ordinary prose such as "apollo disk is full" still runs.
- **Running agents.** `sase bob claim` and `#bob(...)` treat `wrong_machine` like
  `not_writer` today: they skip cleanly.
- **Reporting.** Add the machine to `sase bob scan`, `preview`, `status`, and `doctor`.
  Status counts tasks waiting for other machines. Doctor fails if this host runs intake
  but is not configured.

Tests include two hosts with separate ledgers over one vault, proving one bead, one
budget debit, and one launch, and that neither host touches the other's notes. Commit
with `feat(dispatch)!:`.

## Phase: plugins (bob-plugins)

- Copy the new fixtures and update every `task-fences-twin`, `task-block-layout-twin`,
  and `task-reqs-writers-twin` copy. Editing a recipe in the Task Card must keep its
  machine.
- Show `● name` in the machine's color on the opener row, the recipe card's badge row,
  and the Delegate view. Read names and colors from the shared Bob config.
- An armed task with no named machine shows a dim, borderless `● athena`. An unarmed
  draft shows a pill only when it names a machine. An unknown name shows a warning
  style.
- The recipe language server still receives only the payload.

Add a build marker that `rollout` can check, run the twin-copy tests, and deploy with
`bob plugins sync`.

## Phase: grammar (bob-cli)

Set `GRAMMAR_REVISION` to 54. When `agents.machines` is configured, a word glued to the
colon is a machine name:

| Typed                                    | Result                                                              |
| ---------------------------------------- | ------------------------------------------------------------------- |
| `%sase: #plan` on a new task             | Default machine, as today                                           |
| `%sase:apollo #plan`                     | Recipe on apollo                                                    |
| `%sase:apollo` on a new task             | Apollo with the default recipe                                      |
| `@note+id %sase:apollo`                  | Moves the task to apollo and keeps its recipe                       |
| `@note+id %sase: #plan`                  | Replaces the recipe and keeps its machine                           |
| `%sase:#plan`                            | Same as `%sase: #plan`; `#`, `%`, `+`, and `{` all start a recipe   |
| `%sase:apolo #plan`                      | Refuses with `unknown_sase_machine` and offers `%sase:apollo #plan` |
| A child fence opened with `sase @apollo` | Multi-line recipe on apollo                                         |

- Prose recipes need the space after the colon. Commit matches exact names only, never a
  prefix.
- `%sase!` clears recipe and machine together. It refuses when the task still has
  `#agent` and names a machine other than the default, because clearing would quietly
  send the task to athena.
- `capture-parse` adds a `sase_machine` span with the machine's hue, and marker start
  and end offsets on the payload source. `capture --dry-run` reports `machine` and
  `existing_sase_block.machine`. Previews show both facts, such as
  `recipe → #plan · stays on ● apollo`.
- Without `agents.machines`, all of these bytes keep their grammar 53 meaning.

Extend `tests/fixtures/capture_sase`, with cases for CRLF, emoji payloads, schedules,
and draft references. Commit with `feat(capture)!:`.

## Phase: completion (bob-cli)

**Menu.** Add a `sase_machine` completion context after the colon, with rows in config
order. The default row comes first and is labeled `default`. `cursor_in_sase_block`
currently blocks completion in the marker, so open only the machine slot. Rows come from
config already in memory: no vault read, subprocess, or network call.

**One key.** A configured `key` wins. Otherwise Bob claims each name's first letter that
no other configured name contains, which gives `t` and `p`. After that, reuse the tag
engine's unique-prefix, reparse, overtype, and peel rules. Accepting a name adds one
space, and typing the full name plus a space needs no Backspace.

**`%sa`.** With two or more machines, `%sa` expands to `%sase:` with the menu open.
Space or a recipe sigil takes the default and gives the same `%sase: ` as today. With
fewer machines nothing changes.

**The `%o:a` chain.** When `%o:a` expands to `%o:agent`, Bob also proposes ` %sase:` as
a separate lead that opens the menu. It applies only when all of these hold:

- at least two machines are configured;
- the caret ends the task's own line and the draft has no recipe;
- the item is a new task, or an existing target whose settled preview proves it has no
  block.

Typing `gent` in order still finishes the word `agent`, so its letters never pick a
machine. A first `t` or `p` does. One Backspace or Escape on the untouched lead removes
it, because an empty `%sase:` refuses on submit. Paste, input methods, restored drafts,
and caret moves never chain.

```text
Rebuild the gateway pairing flow %o:agent %sase:▌
┌─ MACHINE ─────────────────────────────────────┐
│ ▸ athena   default · home server            t │
│   apollo   rendezvous server                p │
└───────────────────────────────────────────────┘
  Where should this run? · ⏎ default · ⌫ keep %o:agent
```

> [!decision] default_row = explicit Return writes `athena` and a space. A second Return
> submits.

> [!decision] default_row = hostless Return gives `%sase: ` with no name. A second
> Return on that untouched lead removes it and submits the task to the default machine.

> [!decision] default_row = submit Return on the untouched menu removes the lead and
> submits the task to the default machine.

Record `scripts/dev/bench_capture` results for `capture-parse`, `capture-complete`,
`capture-rewrite`, and dry-run before and after.

## Phase: rollout (hosts and chezmoi)

1. Confirm that athena, apollo, and the Mac run a bob that contains `ownership`, using
   `scripts/dev/bob-host-currency`. Where one does not, update that host's primary
   bob-cli checkout and run `just install`. Confirm that the Mac has the new plugin
   build.
2. Update the primary sase-bob checkout on athena and apollo right after bob, so the
   intake pause on athena stays short.
3. Only then change chezmoi:
   - `bob/config.yml`: keep `writer: athena`, and add athena (`home server`, blue) and
     apollo (`rendezvous server`, orange) with their gateway URLs.
   - `sase.yml`: move the shared enforcement, mode, and `gate_id` settings here from
     `sase_athena.yml`.
   - `sase_apollo.yml`: enable the `bob_dispatch` tick and `dispatch.enabled`.
   - Correct the comments that call dispatch athena-only.

If the Mac is offline, do not commit the config. An old bob there could file an
addressed fence into a task's notes. Report what is missing instead.

> [!decision] apollo_authority = match Also set `allow_public: true` and
> `feature_flags.approved_launch: true` in the apollo overlay.

> [!decision] apollo_authority = private_only Set `approved_launch: true` and leave
> `allow_public` at its default of false.

> [!decision] apollo_authority = gated Set `allow_public: true` and leave
> `approved_launch` off. Until `agent_card` ships, launch gates for apollo can be
> answered only in `sase tui` on apollo.

> [!decision] daily_caps = split Set `dispatch.daily_cap: 6` in both overlays.

## Phase: smoke (hosts)

This phase is the gate for the Mac work.

1. Run `chezmoi update` on athena, then the Mac, then apollo. The default machine must
   know the machine list before anyone else does.
2. Check `sase bob status` and `sase bob doctor` on athena and apollo. Apollo's first
   intake run records existing tags without firing them, so let it finish before any
   apollo task exists.
3. Agents cannot arm a task. Ask Bryan through `/sase_questions` to add one in a private
   project that both hosts enable, with a `sase @apollo` fence and the text "Report this
   machine's hostname and change nothing."
4. Confirm that apollo claims it, one bead and one worker exist, the return names
   apollo, and athena wrote nothing. Then confirm that a plain task still runs on
   athena.

In the same question, offer the unrelated repair of athena's expired link to apollo.
Bryan runs `sase machine repair apollo` on athena personally, because it needs a secret.
It restores fleet visibility in the TUI, and nothing here depends on it.

If the smoke test fails, record what happened on the bead and leave this phase open.

## Phase: agent_card (bob-plugins)

- Chips name the machine: `Queued for apollo`, `Running on apollo`, `Review · apollo`. A
  stale sighting reads `Checking apollo · seen 4m ago`. The card header shows the same
  pill.
- Use `dispatch_host` for the assigned machine and keep `host` as the observed one. A
  note without `dispatch_host` belongs to the default machine.
- Resolve the gateway from the note's machine through `agents.machines[].gateway_url`.
  Fall back to `agent_card.gateway_url` for the default machine only, never for another
  one.
- Replace the single stored credential with one per gateway URL. Migrate the athena
  pairing without asking Bryan to pair again. The Pair command lists each machine and
  its status. Tokens stay in device-local storage and out of messages.

This overlaps Bryan's open `^configure-sase-gateway` task; mention that in the phase's
closing note.

## Phase: mac (bob-mac-capture)

Confirm that `dev-1e.1.2`, the Mac half of the `%sa` work, has landed first.

- Add a grammar 54 check. Render the MACHINE rows with underlined letters, the machine's
  hue in the draft, and `runs on ● apollo` in the preview.
- Apply Bob's chain as separate undo steps, with Backspace, Escape, and Return behaving
  as `completion` defines.
- `SasePayload.swift` matches the literal text `%sase: `. Use Bob's marker offsets on
  grammar 54, and keep the old match for older Bobs.
- Recipe preload and the switch to a multi-line fence must keep a named machine.

Follow the repository's rules: compile what you change, run `Scripts/macos-ci-check`
before landing, and watch the exact-SHA macOS run to green. Record
`Scripts/capture-perf-report` results.

## Phase: acceptance (hosts)

Bryan arms the tasks; the agent observes and records results on the bead.

- `%o:a`, `p`, Return runs a plain task on apollo. `%o:a`, Return, Return runs one on
  athena.
- `#research_swarm` completes on apollo.
- Moving a task to apollo before athena launches it leaves one live bead, not two.
- Stopping vault sync mid-claim and restarting it leaves one bead, one worker, and one
  return.
- A question from an apollo run is answered from the Agent Card.
- An unknown machine typed by hand gets a refusal row with the right names.

Record two `PROPOSED FOLLOW-UP:` notes: Telegram delivery for apollo's gates, and a
per-note default machine once this has some use.

> [!decision] record_decisions Before closing, use `/sase_memory_write` to add a
> decision record that each request has exactly one owning machine, mark the two SASE
> block records as superseded in part, and add a Machine glossary term. This is the one
> case where the phase commits.

## Out of scope

- **Telegram for apollo's gates.** It needs work in sase and sase-telegram. Until then,
  answer them in the Agent Card or `sase tui`.
- **A default machine per note.** Wait until addressing single tasks has had some use.
- **A shared daily limit and automatic failover.** Both need state shared across
  machines.
- **Repairing `%dispatch` itself.**

The review form holds five decisions, so the report's other open questions use its
recommended answers: clearing an armed apollo task refuses, Telegram and per-note
defaults come later, and the link repair is offered during `smoke`.
