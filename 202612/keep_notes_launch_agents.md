---
tier: epic
title: Launch SASE agents from Google Keep notes
goal: "A Google Keep note tagged `#sase #+project` becomes one Bob task that launches
  one agent, the note's title shows what happened and when, and `bob gkeep pull` clears
  it without importing it again. `#+project` alone files a note in the right place.

  "
decisions:
  clear_notes:
    ask: What should `bob gkeep pull` do with a note whose agent has launched?
    choices:
      archive: Archives it and prints `not imported`; the task's 💡 link keeps working
      trash: Moves it to Keep's trash, emptied after seven days; the 💡 link then breaks
    default: archive
    why: You asked for delete, but archiving clears Keep just as well and loses nothing
    answer: archive
  public_notes:
    ask: Which projects may a Keep note launch an agent in?
    choices:
      same:
        Any project `#agent` reaches; bob-cli, sase, dev and actstat beads are public
      listed: Only notes you list in the config; the rest become tasks without `#agent`
    default: same
    why:
      It matches `#agent` in Obsidian; body, cash, job and love already refuse public
      projects
    answer: same
  sase_bob_route:
    ask: Where should agents for tasks in `sase_bob.md` run?
    choices:
      bob_cli: In bob-cli, which you typed by hand on this very task
      sase_bob: In sase-bob; bob-cli work filed there then needs a typed `+bob-cli`
      dev: In dev, as today; you type a `+project` whenever that is wrong
    default: bob_cli
    why: "Without a route, `#sase #+sase_bob` from the phone runs in the dev project"
    answer: dev
  phone_names:
    ask: Should roost, snipstop, actstat, sase-bob and sase-spotify work as `#+name`?
    choices:
      aliases:
        You paste five aliases at rollout; four file in `dev.md`, sase-bob in
        `sase_bob.md`
      skip: They stay unknown, and the note's title says so, until a note claims them
    default: aliases
    why: No note answers to these names today, and only bob-cli and tailnet are aliases
    answer: aliases
  record_rules:
    ask: Record the Keep tag rules and "receipts decide, marks display" as a decision?
    default: false
    memory:
      - decisions
    answer: true
phases:
  - id: shared
    title: Keep shared notes and typed tags from launching agents
    depends_on: []
    size: small
    description:
      "shared: fix bob-cli-15h so a cached note still knows it is shared, and escape a
      typed request tag in imported Keep text."
  - id: times
    title: Show the real launch time
    depends_on: []
    size: small
    description:
      "times: fix bob-cli-139 in sase-bob so launched_at is read as New York time, not
      UTC."
  - id: tags
    title: Read the tags and show where each note will go
    depends_on: []
    size: medium
    description:
      "tags: add one pure parser for the Keep tag group, resolve its project and
      machine, and show the destination or the problem in bob gkeep list."
  - id: routing
    title: File each note where its tag says
    depends_on:
      - tags
    size: medium
    description:
      "routing: split the pull writer into one reusable batch per destination note,
      recover every destination, and file #+project notes there."
  - id: handoff
    title: Hand tagged notes to agents from athena
    depends_on:
      - shared
      - routing
    size: medium
    description:
      "handoff: add bob gkeep sync, which files one armed task per quiet tagged note,
      exactly once, on the agents.writer host only."
  - id: marks
    title: Show the agent and its start time in the note's title
    depends_on:
      - handoff
    size: medium
    description:
      "marks: add the guarded title edit, the mark grammar, and the one function that
      says how far a handed-over note has got."
  - id: pull
    title: Clear launched notes and say so plainly
    depends_on:
      - marks
    size: medium
    description:
      "pull: group the pull output, archive launched notes without importing them, and
      update list, status, the badge and doctor."
  - id: drill
    title: Prove the crash and two-machine cases, and write the guide
    depends_on:
      - pull
    size: medium
    description:
      "drill: run the whole flow against a stateful fake Keep on two hosts with a crash
      at every step, and add the phone guide."
  - id: rollout
    title: Update every machine and install the job switched off
    depends_on:
      - times
      - drill
    size: small
    description:
      "rollout: confirm all three hosts run the new builds, then commit the chezmoi
      config, cron job and route with the switch off."
proposed_by: bbugyi200.athena.research.bob-cli-15g.plan
proposed_with: claude/opus
parent_bead: bob-cli-15g
decided_by: reviewer
decided_via: tui
create_time: 2026-12-23 21:07:25
status: wip
---

- **PROMPT:**
  [prompts/202612/keep_notes_launch_agents.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/keep_notes_launch_agents.md)

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                                                         | Why                                                                                     |
| ------------ | -------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| derives-from | [research:202612/keep_notes_launch_agents/keep_notes_launch_agents__final.md][1] | Its recommended design, requirement changes and rollout order are this plan's baseline. |

[1]:
  https://github.com/bobs-org/bob-cli--research/blob/HEAD/202612/keep_notes_launch_agents/keep_notes_launch_agents__final.md

<!-- sase:links:end -->

# Plan: Launch SASE agents from Google Keep notes

## What changes for Bryan

Type a note on the phone and end it with tags:

```text
Rotate the relay key
Last done in June.
#sase #+tailnet #@apollo #plan Check the runbook first.
```

Athena checks Keep every five minutes. It files one task in `dev.md`, because `tailnet`
is an alias there, and the dispatch loop you already run launches it:

````markdown
- [ ] #task Rotate the relay key #agent [💡](…) [created_at:: 2026-12-23T19:58]
      [created::2026-12-23] ^rotate-relay

  ```sase @apollo
  +tailnet #plan Check the runbook first.
  ```

  - Last done in June.
````

The note's title then tells you where it stands, on the phone:

| Title starts with                 | What happened                                           | What `pull` does           |
| --------------------------------- | ------------------------------------------------------- | -------------------------- |
| _(no mark)_                       | Not picked up yet                                       | Leaves it                  |
| `⏳ Queued Dec 23 20:02 —`        | The task is filed. Edits here no longer reach the agent | Leaves it                  |
| `🤖 bob-cli-15k · Dec 23 20:14 —` | The agent started. Shows `@apollo` when it ran there    | Archives it                |
| `⚠️ No project "bbo" —`           | Nothing was filed. Fix the tag and Bob tries again      | Leaves it                  |
| `⚠️ Not launched: <reason> —`     | The task is in Obsidian with the reason under it        | Archives it with a warning |

`#+name` without `#sase` works on its own: nothing happens until you run `pull`, which
files the task in that note instead of `gkeep_inbox.md`.

Expect about 15 minutes from typing to a running agent, and nearly 30 when the queue is
busy. Most of that is today's launch queue.

**A launched note's text and pictures go into that project's bead, and some bead repos
are public.** That is already true of `#agent` in Obsidian.

This plan follows the research report
`research:202612/keep_notes_launch_agents/keep_notes_launch_agents__final.md`, which was
written after the task was launched. Bryan has not reviewed it separately.

## Changes to the original request

| You asked for                                | This plan does                                                     | Why                                                                                     |
| -------------------------------------------- | ------------------------------------------------------------------ | --------------------------------------------------------------------------------------- |
| Stamp notes instead of pulling them in       | Stamps them **and** files one task                                 | The agent works from a Bob task. `pull` still never imports the note a second time      |
| `pull` deletes these notes                   | `pull` archives them and says "not imported"                       | See the `clear_notes` decision                                                          |
| Text after `#+<project>` is the `sase` block | Text after the **whole tag group** is the block                    | You also want tags in any order; `#+bob #sase #plan` must not put `#sase` in the recipe |
| Launch if both tags are found on the note    | Both must sit **together**, or be real Keep labels                 | A note _about_ these tags must not launch. If they are apart, the title asks            |
| Add `+<project>` only for an alias           | Same, and skipped when the note's `sase_project:` already names it | Bob does not know SASE's projects. An extra `+bob-cli` is harmless                      |
| Configure `athena` as the default machine    | Nothing new                                                        | `agents.writer` is already `athena`; a second setting could disagree                    |
| _(not covered)_                              | One agent per note, ever                                           | An edit after handoff must not start another run. Use redo in Obsidian                  |

## Where this plan differs from the report

| Report                                             | What is true                                                                                       | Effect                                                                   |
| -------------------------------------------------- | -------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------ |
| Schedule with a systemd timer and build an alert   | `cronrun` already guards overlaps, logs, and mails the first failure, daily reminders and recovery | A cron job in the chezmoi data. `sync` only decides when to exit nonzero |
| Escape `#agent` the way `#task` is escaped         | The `#task` rule needs whitespace on both sides, but `#agent.` is a live tag                       | The escape uses `agent_tags`' own matcher                                |
| Set `sase_project:` on `sase_bob.md`               | Agents never edit the vault, and sase-bob's `routes` config does the same job                      | The route goes in chezmoi                                                |
| `#sase` notes are ordinary tasks while sync is off | Dropping the recipe would lose what you typed                                                      | The task keeps its `sase` block and only lacks `#agent`                  |
| Put all five new aliases on `dev.md`               | `sase_bob.md` is an open project note, so it is the natural home for `sase-bob`                    | Four go on `dev.md` and one on `sase_bob.md`                             |
| Drop the title marks if they disturb typing        | That would need a code change after the phone test                                                 | A `gkeep.marks: off` setting                                             |
| A note is marked twice, then left alone            | Receipts are immutable, so nothing records which marks were written                                | Athena's Keep journal does. Bob never restores a mark you delete         |

The five-minute check is not a decision, because it is one line in the cron data.

## Decisions that govern this plan

- `decisions:machine-owns-agent-request`: the block's machine picks the owner; no name
  means `agents.writer`.
- `decisions:task-owned-sase-blocks`: one bare fence in Zone 3, opaque payload, and
  signed agents may not write it.
- `decisions:servers-queue-note-writes`: only claims and reading tasks are queued, so
  `sync` writes notes directly, as `bob capture` does.
- `decisions:sync-merges-task-blocks` lets those direct writes meet edits made on the
  Mac.
- `decisions:task-lines-carry-birth-and-close-minutes`: Keep's own instant is the birth
  minute.
- `decisions:task-todos-ask-but-never-block`: an unattended sync does not stop for a
  TODO. `sync` prints the count and launches.
- `decisions:mac-capture-is-a-thin-client`: Bob computes the Keep badge; clients render
  it.
- `decisions:bob-cli-releases-ride-a-daily-train` and
  `decisions:mac-bob-comes-from-ci-builds`: how builds reach each machine. Mark contract
  breaks with `!`; never edit the `Cargo.toml` version or `CHANGELOG.md`.

## Rules every phase keeps

- **Receipts decide, marks only display.** Every reader strips Bob's own mark from the
  title before it fingerprints a note. A `⏳` or `🤖` mark without a receipt is held,
  because the vault has not synced or the note is a copy.
- **The vault comes first.** The task is written, verified and committed before Bob
  touches Keep.
- **Nobody runs live Keep commands but Bryan.** Tests use `BOB_GKEEP_ADAPTER` and
  synthetic notes. No agent runs a live `login`, `list`, `pull` or `sync`, or edits the
  vault.
- **Agents cannot hand notes over.** Every new write path calls the existing
  `refuse_added_for_agent` check.
- Each bob-cli phase updates `docs/gkeep.md` for what it changes, keeps options sorted
  with a short alias each, runs `just docs-gen` after a CLI change, and passes
  `sase tool run check` plus `just docs-check`.

## Phase: shared (bob-cli)

Two safety fixes that stand alone.

**Shared notes (`bob-cli-15h`).** `gkeepapi` 0.17.1 drops a note's collaborators when
its state is saved and reloaded, so `serialize_note` reports `shared: false` from cache.
In `scripts/gkeep_adapter.py`:

- Save and restore the original role and share-request data beside the state, following
  the pattern `bob_pending_uploads` already uses.
- Stamp the cache with a generation, and discard any older cache once, because it may
  already have lost the data.
- Report `shared: true` when the evidence is missing or malformed. Never log who a note
  is shared with. Leave the server wire format alone.

Test a private note, a pending share and an established collaborator across repeated
reloads with an empty incremental response, in both `--self-test` and a default `pull`.

**Typed request tags.** `escape_task_text` escapes only `#task`, so a Keep title holding
`#agent` becomes a live request today. Escape every tag in `AGENT_REQUEST_TAGS` using
`agent_tags`' own boundary rule, so `#agent.` is caught and `#agents` is not. Put it in
the shared escaper if the Calendar and Gmail fixtures stay byte-identical for text
without those tags; otherwise put it in the Keep renderer.

Read `bob-cli-15h` first. If someone has already fixed it, do only what is left.

## Phase: times (sase-bob)

Open `gh:bobs-org/sase-bob` with `/sase_repo` and read `bob-cli-139`.

`_rfc3339` in `src/bob_sase/harvest.py` labels a 14-digit artifact timestamp as UTC.
Artifact directories are named in New York time, so parse that form as
`America/New_York`. Leave every other form alone. Test both sides of a daylight-saving
change, the repeated hour, and the comparison that converts both of its sides.

Agent notes already written keep their old times.

## Phase: tags (bob-cli)

Add a pure parser, `src/native/gkeep/tags.rs`, that no other code re-implements.

**The tag group**

- Tags are `#sase`, `#+name` and `#@machine`, in any case, with whitespace or the note's
  edge on both sides. `` `#sase` `` and `#sase:` are ordinary text.
- A group is a run of tags separated only by whitespace, on one line or several.
- The title and body are read as one text, title first. Checklist items follow as lines.
- A real Keep label counts as the same tag, with or without its leading `#`. Labels used
  this way leave the `🏷` line.
- **Before the group** is the task: the first line names it and the rest become notes.
  **After the group** is the recipe, copied exactly. With labels only, all the text is
  the task.
- When nothing comes before the group, the recipe's first line of prose names the task,
  skipping leading `#macro`, `%directive` and `+project` tokens. The recipe still keeps
  it.
- Checklist items after the group become `- [ ] text` or `- [x] text` recipe lines.

**Problems.** Each has a stable kind, a short text for the title, and a hint:

| Kind              | Title text                      | When                                                       |
| ----------------- | ------------------------------- | ---------------------------------------------------------- |
| `unknown_project` | `No project "bbo"`              | No area or project note answers to the name                |
| `closed_project`  | `"bob" is closed`               | The note is a finished project                             |
| `not_a_project`   | `"x" is not an area or project` | Any other note                                             |
| `ambiguous`       | `"x" names two notes`           | Two notes claim the alias                                  |
| `two_projects`    | `Two projects`                  | Different `#+` names; two different machines read likewise |
| `apart`           | `Put #sase and #+bob together`  | `#sase` shares the note with a `#+` or `#@` tag elsewhere  |
| `unknown_machine` | `No machine "apolo"`            | The name is not in `agents.machines`                       |
| `no_task`         | `No task text`                  | Tags only, with no picture                                 |

`#sase` with no `#+name` anywhere is not a problem. It imports as usual, with a hint. So
does `#@machine` without `#sase`: the tag stays in the text, since only an agent needs a
machine.

**Resolution.** Scan `parent_notes` once per run and use `resolve_parent_in`. Move the
error-to-problem mapping out of `gmail/route.rs` so both importers share it. The recipe
gains a leading `+name` only when the match was an alias, the recipe does not already
start with `+`, and the destination's `sase_project:` is not that name.

**Show it.** `bob gkeep list` adds `→ dev.md`, `🤖 @apollo` or the amber problem to a
note's `NOTE` cell. JSON notes gain an optional `route` object. No write path changes
yet.

Test the grammar as a table in Rust, and add a property test that the text before the
group, the tags and the recipe rebuild the note with nothing lost.

## Phase: routing (bob-cli)

`pull.rs` writes one target note inside one long `run`. Move the durable write into a
reusable batch: prepare the receipt, compare and swap, rename, verify, finalize. `sync`
uses the same code in the next phase.

- **One transaction file per destination.** Notes for the same destination share a
  batch. One failed destination does not stop the others, and only verified notes are
  archived. All destinations and receipts go into one scoped commit.
- **Recovery covers every destination.** `resolve_unfinished` skips any receipt whose
  destination is not `gkeep.target`, because marker migrations write receipts for other
  notes. Tell the two apart, and pin both with tests.
- **`#+name` picks the note.** Tasks go in with `capture::insert_task_line` and are
  settled as today. Pictures, `· revised` and the 💡 link are unchanged, and the tag
  group is gone from the text.
- **A problem never blocks an import.** Without `#sase`, a bad `#+name` files the note
  in the inbox with the tag still visible and one managed `⚠️ **KEEP ROUTE:**` row,
  written through `task_warning_row` as Gmail does.
- **`#sase` with a valid `#+name`** files the task with its recipe as a `sase` block but
  without `#agent`. This is what happens whenever sync is off.
- **Links.** On a URL-only note, `#+name` names the reading task's parent, like a
  trailing `@name`. If both are present and differ, `#+name` wins with a warning. A link
  note with `#sase` is always a task, never a clip.
- `gkeep_inbox.md` is required only when something is going there.

Human and JSON reports name each note's destination. Keep the top-level `target` field.
Commit with `feat(gkeep)!:`, because tagged notes now land somewhere else.

## Phase: handoff (bob-cli)

Add `bob gkeep sync [-b DIR] [-d] [-f human|json] [-i REF]... [-q]`, named like
`bob gmail sync` and `bob gcal sync`.

**Before contacting Keep**

| Situation                                           | Result                                                       |
| --------------------------------------------------- | ------------------------------------------------------------ |
| `gkeep.sync` is off (the default) and no `-i`       | Exit 0 with one dim line and no Keep contact                 |
| This host is not `agents.writer`                    | Exit 2 through `writer_pin::check_writer`, naming the writer |
| An agent is running it                              | Refused                                                      |
| A pull, a status check or vault maintenance is busy | Exit 0; the next run tries again                             |
| A rate-limit back-off is open                       | Exit 0; recorded in the status cache                         |

Read the token with `read_token_unattended`, so nothing ever prompts. Parse `gkeep.sync`
as `gmail.sync.archive` is parsed. `-i` works with the switch off, for one note at a
time, so the feature can be tried before it is turned on.

**Which notes.** A note is handed over when its tags resolve and all of these hold: it
was last edited at least two minutes ago, it is not pinned, shared, archived or marked,
and no receipt or legacy marker knows its ID. Shared notes never launch, even with `-i`.
A note that already has a task is never handed over; its problem reads
`Already a task · add #agent in Obsidian`.

> [!decision] public_notes = listed Also require the destination's stem to be in a new
> `gkeep.sync_projects` list. Other notes are filed with their recipe and without
> `#agent`, and their problem reads `Filed without an agent`. The list is empty by
> default.

**Writing the task.** Use the routing batch, adding `#agent`, a block ID from
`mint_block_id` that is unused in the destination, and `render_sase_fence_lines`.

- The receipt entry gains an optional `handoff: {"block_id", "machine", "at"}`, written
  in the **prepared** record before the note. Older Bobs ignore unknown receipt fields.
- Recovery may prove a handoff by finding that block ID with the note's 💡 URL anywhere
  in the vault, even if the note was edited since. After a crash Bob finds the task and
  never files a second one.
- Pictures follow today's rule. If one fails in a way that can be retried, the note
  waits.

**Failing quietly, then once.** A network or locked-token failure exits 0 until the
failures have lasted 15 minutes, then exits 1 with the fix. `cronrun` turns that into
one mail, a daily reminder and a recovery notice. After a reboot the fix is to run
`bob gkeep list` once in a terminal on athena.

Extend the shared fake adapter into a small stateful one: a JSON file of notes that
`snapshot` reads and later operations change. Test the quiet rule, each row above, a
crash after every step, the alias rule, and that a shared note never launches from a
fresh or an old cache.

## Phase: marks (bob-cli)

**The title edit.** Add a `retitle` operation to the adapter with
`{id, expect_title, title}`. It refuses with `changed` when the live title differs, and
ignores the body, so a body edit never blocks a mark. It syncs and confirms as `archive`
does, and never touches a shared or trashed note.

**The grammar.** One module writes, recognizes and strips marks. Times are in Bob's time
zone, and reason and name text can never contain the `—` separator. An untitled note's
mark is the whole title. A property test proves that stripping a mark always gives back
the original title. Every existing fingerprint (`plan.rs`, `imports.rs` callers,
`status`, `list`) moves to the stripped form in this phase, and unmarked notes keep the
fingerprints they have.

**How far a note has got.** One function answers this for `sync`, `pull`, `list`,
`status` and `doctor`:

| State       | Evidence                                                                          |
| ----------- | --------------------------------------------------------------------------------- |
| `waiting`   | Both tags, no receipt                                                             |
| `queued`    | A handoff receipt, and an open task that asks for an agent or has one not started |
| `launched`  | The task's linked agent note has `launched_at`                                    |
| `refused`   | A `⚠️ AGENT:` row under the task, or an agent that failed before it started       |
| `withdrawn` | The task is closed, gone, or lost `#agent` before anything started                |
| `problem`   | The tags cannot be used                                                           |

Find the task by its block ID and 💡 URL anywhere in the vault, `done/` included,
because tasks move. Read notes with queued claims applied (`AgentsVault::with_queue`),
then follow the task's own agent link to its note. That works for apollo's agents too,
once the vault syncs.

**Writing marks.** After handing notes over, `sync` updates titles. It writes each mark
once and records it in the host's Keep journal, so a mark Bryan deletes stays deleted.
The `🤖` mark is final: a later redo never changes it. A `refused` note that launches
after all does get its `🤖` mark. When a problem note is fixed, or its tags are removed,
the stale `⚠️` mark goes away.

`gkeep.marks: off` turns title edits off and leaves everything else working.

`sync` prints what it did:

```text
Google Keep → agents · 1 handed over · 1 launched · 1 needs a fix

  ⏳ Rotate the relay key        dev#^rotate-relay · @apollo
  🤖 Pager jumps when I resize   bob-cli-15k · Dec 23 20:14
  ⚠️ Fix the pager               No project "bbo" · closest: bob
```

## Phase: pull (bob-cli)

`pull` never imports a handed-over note, on any machine. It prints groups, and leaves
out empty ones:

```text
Google Keep → 2 to import · 2 already with an agent · 1 waiting

Imported
  ✓ Call the dentist            gkeep_inbox.md · archived
  ✓ Buy wood screws             dev.md · archived

Archived, not imported · an agent already has these
  🤖 Pager jumps when I resize   bob-cli-15k · Dec 23 20:14 · bob#^pager-jumps
  🤖 Rotate the relay key        tailnet-3p @apollo · Dec 23 21:02 · dev#^rotate-relay

Left in Keep
  ⏳ Speed up bank import        queued 20:31 · no agent yet

✓ 2 imported · 4 archived · 1 left in Keep
```

- **Archive** `launched` notes, `refused` notes with a warning, and `withdrawn` notes
  with "task closed before an agent started". Leave `waiting`, `queued` and `problem`
  notes. The existing content guard still protects every archive.
- **Edited after handoff.** Once the agent has started, `pull` files the new text beside
  the first task as a `· revised` task with its recipe and without `#agent`, then
  archives the note.
- **`-i REF`** on a `waiting`, `problem` or held note imports it as an ordinary task
  without `#agent`. This is the way out when a note is stuck.
- **Stuck notes.** A tagged note with no mark after 30 minutes gets an amber line naming
  `bob gkeep doctor` on the writer host.
- `pull -d` prints the same groups with "would". `-n` and `-q` keep their meaning.

> [!decision] clear_notes = trash `pull` moves `launched` notes to Keep's trash instead,
> with the same content guard and a new adapter operation. The group heading reads
> "Moved to Keep's trash, not imported", and every "Nothing is ever deleted from Keep"
> line in the docs and help is corrected. `refused`, `withdrawn` and revised notes are
> still archived.

**Everywhere else**

- `list` shows each state with its agent, start time and task.
- `status` JSON gains `keep.agents: {waiting, queued, launched, problem}`. The
  `keep.pull` partition stays as it is and stops counting handed-over notes, so the
  Obsidian footer and the Mac panel need no change. Keep every pinned indicator vector
  passing, and add one for a Keep that holds only launched notes: the badge is hidden.
- `doctor` gains a `sync` check: the switch, the writer, the age of the last good run,
  and any tagged note waiting too long.
- `docs/gkeep.md` no longer says there is no scheduled runner.

Commit with `feat(gkeep)!:` for the new `state` and `action` values.

## Phase: drill (bob-cli)

Prove the cases that cross phases, with the stateful fake Keep and two vault clones
acting as athena and the Mac:

1. A half-typed note does not launch, then does once it has been quiet for two minutes.
2. A crash after each step of `sync` leaves exactly one task and one receipt after the
   next run.
3. A Mac `pull` before, during and after the handoff files nothing extra, and archives
   the note only once the agent has started.
4. A Mac whose switch is still off imports a waiting note. Athena then never launches
   it.
5. A wrong project reaches the title, and a fixed one launches and clears the mark.
6. A body edit after handoff survives `pull` as a `· revised` task.
7. An apollo task gets its `🤖 … @apollo` mark on athena.
8. A shared or pinned note, a copied note with a mark, and a note about these tags never
   launch.

Fix what the drill finds. Then add `docs/guides/launch-an-agent-from-your-phone.md`,
modeled on "File email from your phone": the three tags, one example, the title marks,
what is public, how to hold a draft (pin it), and what to do when a note is stuck. Link
it from the Keep guide, `docs/gkeep.md` and `docs/agents.md`, and run `just docs-gen`.

> [!decision] record_rules Add one record to the decisions web with
> `/sase_memory_write`: the tag-group rules, one agent per note, `agents.writer` as the
> only host that hands notes over, and "receipts decide, marks display". Cite this plan
> and the report, then run `sase memory init`.

## Phase: rollout (chezmoi)

An older Bob would read a marked note as edited and import it again, so every machine is
updated first.

1. Confirm that athena, apollo and the Mac run a `bob` containing the `drill` commit
   with `scripts/dev/bob-host-currency --commit <sha>`, and that both servers run the
   sase-bob containing `times`. Update any that do not. The Mac takes a CI build, so
   wait for it with `/sase_monitor`.
2. In chezmoi, read the crontab notes and use the `/crontab` skill, then make one
   commit:
   - `home/dot_config/bob/config.yml`: `gkeep.sync: off`, with a comment on what turning
     it on does and that every machine reads it.
   - `home/.chezmoidata.yaml`: a `bob-gkeep-sync` job on athena, `*/5 * * * *`, running
     `bob gkeep sync -q`.
   - `home/dot_config/sase/sase.yml`: `sase_bob: bob-cli` under `bob_sase.routes`.
3. Apply it as that repository's instructions say, then check `cronctl status`, one
   logged run that exits 0 without contacting Keep, and the route in `sase bob scan`.

> [!decision] sase_bob_route = sase_bob The route is `sase_bob: sase-bob`.

> [!decision] sase_bob_route = dev Add no route. In "Turning it on", put the `sase-bob`
> alias in `dev.md` instead, because on `sase_bob.md` it would send that note's tasks to
> the sase-bob project.

Leave the switch off. Turning it on is Bryan's step, below.

## Turning it on (Bryan)

The land agent copies these steps into its closing summary.

1. **Test the title edit.** On the phone, write a throwaway note ending in `#sase #+zzz`
   and leave it open. After two minutes, find its REF with `bob gkeep list` on athena
   and run `bob gkeep sync -i REF`. The title should gain `⚠️ No project "zzz"` without
   disturbing what you are typing. No agent starts, because `zzz` is not a project. If
   it does get in the way, set `gkeep.marks: off`; notes still launch and `pull` still
   clears them.
2. **Add the names you want.** Agents never edit the vault, so paste these yourself. In
   `dev.md`, under the existing `project_name_aliases:`:

   ```yaml
   - actstat
   - roost
   - sase-spotify
   - snipstop
   ```

   In `sase_bob.md`, as a new property:

   ```yaml
   project_name_aliases:
     - sase-bob
   ```

   `#+sase-bob` then files in `sase_bob.md` and runs in the sase-bob project, while
   `#+sase_bob` files in the same note and follows the route chosen above.

3. **Turn it on.** Set `gkeep.sync: on` in chezmoi and run `chezmoi update -a` on each
   machine.

> [!decision] phone_names = skip Leave out step 2.

## Landing

Check the epic against this plan, then:

1. Confirm that `bob-cli-15h` and `bob-cli-139` are fixed by the `shared` and `times`
   commits, and close each with its commit.
2. File genuine leftovers with `/sase_new_task`, naming `bob-cli-15g`.
3. **Before closing the child epic**, record the sponsoring bead's return:

   ```bash
   sase bead return bob-cli-15g -o done \
     -s 'Keep notes tagged #sase #+project launch one agent, show it in their title, and are cleared by pull; ships switched off' \
     -v 'Follow "Turning it on" in the plan: tag a note #sase #+zzz, run bob gkeep sync -i REF on athena, see the title warning, then set gkeep.sync: on' \
     -e <this plan's plan: ref or URL> \
     -e research:202612/keep_notes_launch_agents/keep_notes_launch_agents__final.md
   ```

4. Close the child epic, then run
   `sase bead close bob-cli-15g --note "<what was verified>"`.
