---
tier: epic
title: One Agent key on the Task Card
goal: 'Pressing `a` on the Task Card always answers "what about an agent for this
  task?". A task with no SASE metadata gets a fast recipe composer that shows exactly
  what it will write. A task with a waiting, running or finished agent shows that agent
  and the right next step. No retired tag or macro is ever offered.

  '
decisions:
  digit_keys:
    ask: What should a digit do in the composer?
    choices:
      select: Picks the workflow; Enter launches, so extras can still be added
      launch: Launches that workflow at once, as today; extras must be toggled first
    default: select
    why: Launching costs an agent run, so one key owns it and you see the recipe first
    answer: select
  single_agent:
    ask: What should `a` open when one agent is at work or waiting on you?
    choices:
      panel: The Agent stage with the run on top; Enter then opens the Agent Card
      card: The Agent Card straight away; the stage is skipped until that run is settled
    default: panel
    why:
      The same key always lands in the same place, and the next recipe is one key away
    answer: panel
  decision_record:
    ask: Record the Agent stage and its configured recipes as a decision?
    default: false
    memory:
      - decisions:task-card-agent-stage
    answer: true
phases:
  - id: agents_api
    title: Ledger Tools taskAgents API
    depends_on: []
    size: small
    description:
      "agents_api: add a read-only, versioned API that lists a task's agents in
      attention order, says which allow a new run, and opens the Agent Card."
  - id: recipe_check
    title: Recipe highlighting and read-only arming checks
    depends_on: []
    size: medium
    description:
      "recipe_check: expose safe arming checks for a desktop that does not own dispatch
      in sase-bob preview, and add the bob-sase API for recipe highlighting and unknown
      macros."
  - id: recipe_model
    title: Configured recipes and the pure composer
    depends_on: []
    size: medium
    description:
      "recipe_model: read recipes, extras and models from shared Bob config, and build
      the pure parse and compose rules with property tests; ship Bryan's config."
  - id: compose
    title: The `a` key and the composer
    depends_on:
      - recipe_check
      - recipe_model
    size: medium
    description:
      "compose: replace Delegate and `d` with Agent and `a`; build the composer and the
      waiting face, instant paint, queued Enter, styles and the preview gallery."
  - id: runs
    title: Agents on the card and in the stage
    depends_on:
      - agents_api
      - compose
    size: medium
    description:
      "runs: show agent state on the card's first screen, add the run face with epic and
      swarm progress and several agents, and guard Run again using the linked notes and
      preview."
  - id: linked
    title: One linked task
    depends_on:
      - runs
    size: small
    description:
      "linked: make the Agent stage work on a Task Link with one target through a
      guarded write to the target's note."
  - id: finish
    title: Docs, live proof and deploy
    depends_on:
      - linked
    size: medium
    description:
      "finish: finish the docs, prove every state in real Obsidian on a scratch vault,
      review the screenshots, deploy with bob plugins sync, and gather the bead's
      evidence."
proposed_by: bbugyi200.athena.bob-cli-17y--review
proposed_with: codex/gpt-6.3-astra
parent_bead: bob-cli-17y
decided_by: reviewer
decided_via: tui
create_time: 2026-12-26 13:23:38
status: wip
---

- **PROMPT:**
  [prompts/202612/task_card_agent_stage.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/task_card_agent_stage.md)

# One Agent key on the Task Card

Task bead: `bob-cli-17y`. Its request: change the `d` option on the Task Card to `a`,
make the UX much better, stop showing obsolete tags, and support both tasks with no SASE
metadata and tasks with a running agent, epic or swarm.

## What is wrong today

The Task Card (`Space` in Vim normal mode) has a **Delegate…** row on `d`. It lives in
the `bob-navigation-hotkeys` plugin of the linked repo `bob-plugins`. Findings:

- **Its vocabulary is hard-coded.** It offers Do, Plan and Research as `#agent · #plan`
  pills. No open task still carries `#agent_plan` or `#agent_research`, so the old feel
  comes from the fixed list, not from leftover tags.
- **It misses how recipes are written.** Of about 166 recipes in the vault, most are a
  workflow (`#plan`, `#research_swarm(…)`, `#if_so_plan`), plus any of `#beau` and
  `#grill`, plus sometimes `%m:opus`, sent to one of two machines. Today all but the
  workflow means typing into the fence by hand.
- **It blocks.** Arming waits for `sase bob preview`, measured at 3.6 s.
- **It refuses the tasks that matter most.** Any task with an agent link gets "Task
  already has a bound agent". About 40 open tasks are in that state, most waiting for
  review.

About 1,500 open tasks have no SASE metadata, so the empty composer is the main screen.

## The design

One key, one place. `a` opens the **Agent** stage, and the stage shows the face that
fits the task. `Enter` always does the first thing on screen, and the footer names it.

| The task has                      | Face                            | `Enter`                        |
| --------------------------------- | ------------------------------- | ------------------------------ |
| no recipe, no `#agent`, no agent  | Composer                        | Launch                         |
| a recipe that is not armed        | Composer, opened on that recipe | Launch                         |
| `#agent`, no agent yet            | Waiting                         | Update, once something changed |
| an agent link, even with `#agent` | Run                             | Open agent card                |

### The card's first screen

The row reads **Agent…** with `a`. Its detail is painted from local data only:

- `Launch an agent`
- `Recipe ready · #beau #plan`
- `◌ Waiting · @apollo`
- `⚠ Refused · unknown machine apolo` (from the `⚠️ AGENT:` row dispatch writes)
- `● Running · Epic · 4/6 · @apollo`, with `+1` when there are more agents

Often that answers the question without pressing `a` at all.

### Composer

```text
Agent                                                    Esc Back
Fix login redirect

   1  Do                Work on the task as written
 ❯ 2  Plan              Plan first, then build
   3  Research          Research swarm, then a plan
   4  Fix if worth it   Decide if it needs doing, then plan

   b  Beautiful  ✓      g  Grill
   m  Model  default    @  Machine  athena

   ┌ Writes ───────────────────────────────────────────┐
   │ #agent    #beau #plan                             │
   └───────────────────────────────────────────────────┘
   🔒 my-project · private · large              ◌ Checking…

   ⏎ Launch     e Edit in note     Esc Back
```

- Digits and `↑`/`↓` pick a workflow. Extras toggle on their own letter. `m` and `@`
  cycle.
- **Writes** is the truth: the exact tag and recipe, highlighted like the fence in the
  note. Removed text is struck through, added text underlined. It replaces today's
  separate Before/After review.
- `e` puts that same recipe in the note without arming it, and places the caret in it.
  On an untouched saved recipe it only moves the caret.
- The stage always opens from the task's own state. It never remembers last time's
  choices, so the same keys always give the same result. Use the configured default only
  for a fresh, unarmed task. A bare `#agent` or a machine-only request means Do, even
  when Plan is the default. Use As written if the catalog omits Do. Opening Waiting must
  show no proposed change.
- A saved recipe that is not a plain configured one adds a selected first row,
  `0 As written`.
- `q` and `Ctrl+[` act as `Esc`. There is no filter box, so letters are free to be keys.

> [!decision] digit_keys = select A digit moves the selection. `Enter` is the only key
> that launches.

> [!decision] digit_keys = launch A digit selects and then runs the same path as
> `Enter`, including the TODO card and the queued check. Show the actual configured
> digits and verb in the footer. In Waiting a digit can only Update a changed request.

### Waiting

The composer with a status line on top: `◌ Waiting for @athena`, and under it
`The 🤖 link appears after pickup.` The first action is dimmed until a choice changes,
then reads **Update**. `x` **Take back** removes `#agent` and keeps the recipe. `e`
reads **Take back and edit** here. Dispatch can pick up a settled tag while the recipe
is still being typed. Removing `#agent` cannot recall a claim already in flight, even
before the link appears. When dispatch refused the task, its reason and fix replace the
status line in the warning tone.

### Run

```text
Agent                                                    Esc Back
Fix login redirect

   ┌───────────────────────────────────────────────────┐
   │ ● Running        abc-12           @apollo · 2h 5m │
   │ Epic   ▰▰▰▰▱▱   4 of 6                            │
   └───────────────────────────────────────────────────┘
 ❯ ⏎  Open agent card    Progress, history and notes
   e  Edit recipe        For the next run
   n  Run again          After this run ends
```

- The first row names the reason to go there: **Answer** (needs you), **Review** (accept
  or request changes), **See what happened** (failed, declined), else **Open agent
  card**. All open the existing Agent Card. Only promise actions that card offers for
  this run and the current settings. Manual binds are view-only and a needs-you note may
  have no answerable gate. This stage copies none of those verbs.
- `Esc` from the Agent Card returns here, repainted.
- `n` **Run again** opens the composer on the saved recipe, with the verb **Run again**.
  It is on only when every linked run is over for dispatch. Otherwise it is dimmed with
  the reason. When available in review it adds
  `Request changes sends feedback with the next run`.
- Several agents are a numbered list in attention order. `Enter` opens the selected one.
- Show `Research` for a swarm, including while it waits for input. A planning swarm can
  then report `Epic · n/m` on the same note. Show that progress even when the mode is
  still research. A bar needs valid epic counts. Never infer member counts from links.
- A closed task with an agent still opens this face, with only the first row.

> [!decision] single_agent = panel `a` opens the run face, as drawn.

> [!decision] single_agent = card With exactly one link to a current agent that is held,
> queued (including claimed), running, needs you or is in review, `a` opens the Agent
> Card over the Task Card. Keep the stage for an armed request so Take back stays
> reachable. All other cases open the stage. The recipe stays reachable in the note
> itself.

### Look

Reuse the card's own type, spacing, radii and the agent chips' tones. The run panel gets
a thin left edge in its tone. Every state is a shape plus a word, never color alone.
Machine names use the shared machine pill. Motion is one short fade on the check result,
off under reduced motion. Height does not jump: the status line and the Writes box
reserve their space.

## Rules every phase keeps

- **Governing decisions.** `decisions:task-card-tags-toggle-catalog` (Tags stays on `g`
  and is unchanged), `decisions:task-owned-sase-blocks` (one block, its bytes are the
  person's), `decisions:machine-owns-agent-request` (`@machine` on the fence, unnamed
  means the default), `decisions:q-and-ctrl-bracket-mirror-esc`,
  `decisions:task-todos-ask-but-never-block`, `decisions:review-is-read-from-the-agent`,
  `decisions:agent-walk-counts-waiting-tasks` and
  `decisions:recipe-completion-has-one-contract`. Also keep
  `decisions:queued-claims-land-on-edited-tasks`,
  `decisions:task-text-stays-live-on-its-bead` and
  `decisions:answering-advances-the-walk`.
- **Compatibility.** `agent_card.delegate` stays the on/off key, default false. No
  change to bob-cli, Bob Mac Capture, capture grammar or dispatch. The only sase-bob
  change is an additive read-only preview field in `recipe_check`.
- **Dispatch has the last word.** The stage's check is an early warning. Dispatch still
  analyses the saved recipe and refuses what it must.
- **Repo rules.** Open `bob-plugins` with `/sase_repo` and follow its `CLAUDE.md`: edit
  `src/` fragments, never `main.js`. Keep each fragment within 1000 lines. Read
  `docs.md` memory before docs work in any phase. Run `npm ci`, `npm run build`,
  `npm run docs:gen` when inventory inputs change, `npm test`, `npm run validate` and
  `npm run docs:check` with `BOB_CLI_DIR` pointing at the current bob-cli checkout. Then
  run `bob plugins sync`, never with `-F` on your own. Each phase leaves a state that
  can ship.
- **The vault is read-only.** Never edit a vault file or arm a real task. Test on
  scratch vaults. Keep private task text out of fixtures, docs, commits and screenshots.

## Phase `agents_api`

In `bob-ledger-tools`, add `api.taskAgents`, version 1, next to `agentStops`. It is
additive, frozen, synchronous, and never throws.

- `forTask({ path, text })` returns the agents linked on that task line, built from the
  existing `agentLinkTokens`, note facts, `agentChipModel` and Agent Card model. Use
  `agentWalkGroupIndex` and its later-link tie break for needs you, failed, then review.
  Follow with held, live or queued, then settled or unreadable, with superseded last.
  Declined must never outrank a waiting review. Show a pending redo as changes
  requested.
- Each entry has `stem`, `pathPart`, `name`, `origin`, `state`, the chip's `text`,
  `tone`, `mark` and `tooltip`, `machine`, `modeLabel`, `size`, `duration`, `status`,
  and:
  - `progress`: `{ text, done, total }`. `done` and `total` are null unless the text
    ends in `n/m` with `0 ≤ n ≤ m` and `m > 0`. Null when the note has none.
  - `canRunAgain`: true only for `review`, `review_thin`, `failed`, `declined`,
    `dropped` and `accepted`, the states sase-bob's ledger calls terminal. False for
    every other state, an unreadable note, an unknown word, a superseded run (`next`) or
    a pending `change_request`. Redo leaves the old state on the note while it requests
    another run.
  - Expose `superseded`, `redoPending` and the card's available actions and gate
    readiness for the first-row label. Render note and refusal strings as text.
  - `readable`: false for a missing, unindexed or damaged note. The entry is still
    listed.
- `open(entry, { path, text, onClose })` opens the Agent Card through `openAgentCard`,
  and returns the modal or null. Notify the caller once on close, including when no note
  changed.
- `subscribe(listener)` reports changes to agent notes and returns an unsubscribe
  function.

Closed task lines are read too. The caller decides what to offer. Test every state,
several links, ties, pending redos, superseded and damaged notes, a custom
`agents.folder`, links in code, and progress such as `Epic · 4/6`, `Epic`, `7/6` and
`0/0`. Add the row to the API table in `docs/develop/plugin-apis.md`.

## Phase `recipe_check`

**Desktop arming.** Open `sase-bob` with `/sase_repo`. In `commands._preview_request`,
`scan.task_refusals` can put `wrong_machine` first on every mode when Obsidian runs on a
different host from the writer. The first refusal hides any later task or privacy
refusal. Simply ignoring that code would be unsafe.

Add `modes[mode].arming: { allowed, refusal }` to the preview JSON. Derive it from the
complete list already computed for that row, excluding only `wrong_machine` for a known,
configured owner. Keep all other refusals, including public-store policy, and the same
safe message filtering. Preserve `allowed`, `refusal`, the text output and all dispatch
checks. This is a local eligibility check. It cannot promise acceptance on the owning
host. Cover owner and non-owner previews, a blocked task or private source behind
`wrong_machine`, unknown machines, and absence of task text in
`tests/test_preview_area_check.py`. Document the field in `docs/commands.md` and run
that repo's `sase tool run check`.

**Draft diagnostics.** In `bob-sase`, add `api.recipes`, version 1. The top-level API
version stays 1.

- `paint(el, text, issues)` renders a recipe with the same token classes as the note's
  card, and marks `issues`. It works with the language server off, through
  `saseLexicalTokens`.
- `check(text, { project, signal })` resolves to `{ state, issues }`. Use a unique,
  single-use `sase-block` URI with `bob_block=1` for each immutable draft on the running
  server. Accept diagnostics only from that connection and URI, matching the version
  when present. The current server omits it, even for an empty diagnostic list. Always
  close the document and remove the listener. `state` is `ok`, or `unavailable` when the
  server is off, lost, on mobile, or silent for 2 s. Each issue has its text range,
  code, severity and message.

`check` starts no process of its own, and its document never enters a note's own
documents. Fall back without a project when the server rejects one, as notes do. Test
versionless replies, stale replies, `unknown_macro` at warning severity, multiline
ranges, abort, timeout, server loss, overlapping calls and cleanup. Document it in
`docs/bob-sase.md` and a Bob SASE section of `docs/develop/plugin-apis.md`.

## Phase `recipe_model`

In `bob-navigation-hotkeys`, add pure modules with no Obsidian or DOM code. Nothing
visible changes yet.

**Config.** Read these through the shared-config snapshot, beside `agent_card.delegate`:

```yaml
agent_card:
  recipes:
    - { id: do, name: Do, hint: Work on the task as written, mode: direct }
    - {
        id: plan,
        name: Plan,
        hint: "Plan first, then build",
        text: "#plan",
        mode: plan,
        default: true,
      }
  extras:
    - { key: b, name: Beautiful, text: "#beau" }
  models: [opus]
```

- `mode` (`direct`, `plan`, `research`) says which row of `sase bob preview` gates the
  entry. A planning swarm also needs the plan row. Mark it with `requires_plan: true` in
  config.
- A recipe's marker is the first macro in its `text`. The built-in list, used when the
  key is absent, is Do, Plan (`#plan`) and Research (`#research_swarm`), with no extras
  or models.
- At most 9 recipes and 6 extras. An extra's `key` is one letter outside
  `a e m n q r x`. A bad or duplicate row is skipped and named in the stage. Reject
  ambiguous markers and configured text that would introduce or change a `+project`
  override. Use the first valid recipe if none has a default. With no usable rows, keep
  Edit available.

**Compose.** `readAgentRecipe(text, catalog)` finds the workflow, extras, model and
everything else. `composeAgentRecipe(base, choices, catalog)` returns the new text and
its edits. `319a-task-card-delegate-recipes.js` uses a fixed regex and handles only
simple arguments. Keep its fence and byte-preservation behavior. Replace the regex with
a conservative scan that skips code, escaped `##` and Jinja, balances arguments
including quotes, and preserves `::` framing. Recognize all five existing markers
(`#plan`, `#tale`, `#epic`, `#if_so_plan`, `#research_swarm`) even outside the
configured list so a switch never appends a competing workflow. Leave uncertain spans
for manual editing.

- Unchanged choices return the saved recipe byte for byte.
- Every result is computed from the saved text, so toggling back restores it exactly.
- A new recipe reads `%m:opus #beau #grill #plan`: model, extras in config order,
  workflow. When the workflow's text starts with prose, the model and extras go on a
  line above it.
- In a saved recipe, an extra goes just before the workflow marker, or at the end
  without one. The model goes after a leading `+project`. Removing a token takes one
  space with it.
- Switching workflow replaces the old marker **and** its arguments, or the old
  configured text when it is there verbatim. Picking the workflow already there keeps
  its arguments.
- Prose, `+project`, other macros and other directives are never touched or reordered.
- Two workflow markers, or a repeated extra or model, make the recipe **as written
  only**. Edit stays available. Launch still requires a passing check. Other choices say
  why they are off.
- Do with no payload and no explicit machine writes no fence. With an explicit machine
  it keeps a machine-only fence. Use `taskSaseBlockSet` for either case, including a
  machine change with identical payload. For `e`, use `taskSaseBlockSlot` when an empty
  editable fence is needed. Refuse duplicate, malformed or ambiguous blocks without
  touching them.

Prove these as properties over generated recipes, plus one table of the common real
shapes written with neutral prose.

**Bryan's config.** Open `chezmoi` with `/sase_repo`. In
`home/dot_config/bob/config.yml`, add recipes Do, Plan (default), Research and Fix if
worth it, extras Beautiful `b` and Grill `g`, and model `opus`. Keep the digits 1–3 as
they are today. Research's text is
`#research_swarm(lead_model=@xxlarge,gemini=true,image=true,image_model=codex/gpt-6.3-astra,grok=true,plan=true)`,
with `mode: research` and `requires_plan: true`. Fix's text is
`Is this something we can or should fix? #if_so_plan`, mode `plan`. Confirm every macro
against `sase macro list`. Apply it the way that repo documents.

## Phase `compose`

Replace Delegate with the Agent stage's composer and waiting face.

**Rename.** The row id, label, key, stage, fragments, CSS classes, exports, tests and
the manifest description become Agent and `a`. Update the explicit test list in
`package.json`. `d` is unbound on the Task Card. `Ctrl+D` and the Agent Card's own Drop
key stay. Keep the config key and the documented anchor. Never offer `#agent_plan` or
`#agent_research`. Keep the guarded legacy cleanup in the tag writer, including
protected spans. If the saved task gets `retired_agent_tag` before preview can route,
offer a disarmed repair through Edit and recheck the saved result before arming. Leave
`319b-task-sase-machine-pill.js` as it is: a test keeps its copies in three plugins
identical.

**Speed.** Pressing `a` paints the whole stage from memory, with no subprocess first.
Then, in the background:

1. Capture the target and whole note. Await any needed save of the target editor. Never
   write the proposed recipe to get a preview.
2. Run `sase bob preview` once per composer or Waiting session. Reuse the mode rows when
   choices change. Viewing a run needs no subprocess.
3. Compare `sase_block.present` and `digest` with the **saved** payload, independent of
   the draft. Use the CRLF handling of `saseMatchesDigest`. Absent and machine-only
   recipes report absent with null digest. Check the saved machine separately. Retry a
   stale read once, then stop. No reply from a closed stage or older check may enable a
   write.
4. Check configured texts and the current composed draft with `api.recipes.check` in the
   routed project. Reuse identical results within the session, and discard stale
   replies. `unknown_macro`, even a warning, dims the affected row with
   `SASE doesn't know #name` and blocks launching with it. Show unchecked status on
   `unavailable`. A missing API also falls back to plain text. Never change the
   selection on a late reply.

**Eligibility.** For an unchanged recipe use the preview's derived mode. For a new mix
use its configured mode and label the result an estimate. A new
`#research_swarm(plan=true)` needs both research and plan to pass. Its size is large and
either row being public makes the combined destination public. The research row alone
omits plans and primary on a plain task. Show that the swarm chooses its role models.

Require a valid route, known visibility and affirmative permission on each required row.
Use the new `arming` result for `wrong_machine` only with a known configured owner. On
older versions respect the original refusal and explain the preview upgrade. Never arm
an unknown machine. A refused saved recipe or machine can be repaired via `e` without
arming.

**Enter.** Before newly arming, check TODOs on the proposed result, recipe included. Ask
once for those markers, including on Run again. An already armed Update is not a new
arm. During checks show `Launches when the check passes · Esc cancels`. Pin that intent
to the task, snapshot, choices and session. Cancel on back, edit, choice change, retry,
close, unload or task change. Ignore repeat submissions. Once the preview and applicable
macro checks settle, write once. On preview failure, timeout, unknown visibility or a
blocking diagnostic, write nothing, show the fix and let `r` retry. Keep Take back and
Edit usable offline. Without readable opt-in config (normally on mobile) the row stays
hidden. If shown on mobile, explain that launching needs desktop and Tags (`g`) can arm.

**Write.** One editor undo step covers the tag and the fence. Keep the existing
whole-note guard, inbox routing, TODO recheck and review-walk settling. When the note
changed while the stage was open, write nothing, repaint from the note as it is now, and
say `This note changed. Check and press Enter again.` The Notice reads
`Armed for @athena · Plan · Beautiful`; it never claims that the agent started. `@`
cycles default, then each configured machine, using the existing machine reader. An
unknown name such as `@apolo` warns and `@` repairs it.

Handle the waiting task's own `⚠️ AGENT:` row here. Ignore code and child tasks. Re-read
the task when its note changes, including a refusal or a claim arriving while Waiting is
open. Never reuse the old line number for a different task. If identity is uncertain,
require reopening. Until `runs` lands, a task with an agent keeps today's disabled row.

**Gallery.** Add `scripts/preview-task-card-agent.cjs` in the style of the other preview
scripts. It renders composer and Waiting states from production code in light, dark,
narrow and forced colors.

Test keys, repeats, composition input, `q` and `Ctrl+[` layering, each check outcome,
queued Enter against every cancel path, exactly-once writes, undo, the changed note, and
TODOs. Port the existing Delegate tests rather than dropping cases.

## Phase `runs`

Use `api.taskAgents` for the first-screen detail and the run face.

- Read the API defensively, as `241b-agent-stops-nav.js` does. Without it, list the
  links by name with no state, open the agent's note on `Enter`, and turn Run again off.
- Repaint on task and agent changes, keeping selection by link identity. Unsubscribe on
  close. While the Agent Card is on top it alone handles its keys. On return refresh the
  target and restore focus to the invoking face. Handle a null open without losing the
  Task Card.
- **Run again** writes `#agent` and keeps the 🤖 link. For an existing terminal
  generation dispatch requires its link to remain on the task. Require a nonempty,
  complete set of links with `canRunAgain` on every entry, checked again at write time.
  Arming preserves the links. A later bind replaces them, so say so when there are
  several.
- An open task both armed and linked shows the run face with `◌ Armed again · @apollo`
  or the refusal, and `x` Take back. Disable `n` while armed. Here too, `e` must take
  back before editing. Closed tasks expose no recipe or tag writes.
- When the Agent Card closes its task, close the Task Card too.
- Turn on the row for closed tasks that have an agent. Other closed tasks say
  `Reopen the task to launch an agent`. Counted selections say
  `Pick one task, or press g to tag them all`.

Test and show in the gallery every agent state, an epic at zero, partial and full
progress, a swarm with and without subsequent epic progress, long names, three agents, a
damaged note and a refusal. Test pending redo, late claim and a state change while Run
again is queued.

## Phase `linked`

On a Task Link with exactly one target, the stage reads and writes the target's own
note. Use the Tags stage's writers as the pattern (`taskCardTagsEditorForPath`, then
`vault.process`): prefer an open editor, otherwise compare the whole note inside
`process` and write only on a match. Use the target path, block ID, line and contents
throughout preview, TODO confirmation, agent lookup and the final guard. Recheck inside
the write callback. `vault.process` has no editor undo stack. `e` opens the target note
with the caret in the recipe. Name the target note under the title. Several targets get
the counted reason. Test open, closed, moved, changed and deleted targets. Leave the
source link untouched, including for same-note links.

## Phase `finish`

- **Docs.** Rewrite the Delegate section of `docs/task-card.md` as Agent: the key table,
  the three faces, the config with its defaults, and what each check message means. Keep
  a working `#delegate` anchor. Update the TODO card text, `docs/bob-sase.md`, the agent
  docs that should point here, and generated plugin facts. Read `docs.md` memory first.
  bob-cli's `docs/reference/plugins/` is a generated copy; do not edit it.
- **Live proof.** Turn `scripts/obsidian-task-card-delegate-e2e.cjs` into an Agent run
  on real Obsidian with a scratch vault and a stand-in `sase`: launch from an empty
  task, extras and model, queued Enter, take back, refusal, a non-owner desktop, a
  running epic, a research swarm, review to Agent Card and back, run again, a linked
  target, and one-step editor undo.
- **Numbers.** Measure `a` to first paint over at least 30 opens on a large note, and
  report the median and p95. Aim for a median under 50 ms with no subprocess before it.
- **Beauty.** Look at every gallery image at full size, in both themes. Fix clipping,
  jumping height, uneven key columns, weak contrast and any state that reads by color
  alone. Attach the final images.
- **Deploy.** Run the full checks, then `bob plugins sync`, and confirm that the
  deployed versions match. Plugin sync does not upgrade sase-bob. Verify the new preview
  field with a scratch task and report any installed-version gap separately from the
  stand-in test.

> [!decision] decision_record Use `/sase_memory_write` to add
> `decisions:task-card-agent-stage`. Record the approved digit and single-agent
> behavior. The Agent stage follows the task's state and reads recipes, extras and
> models from `agent_card` in shared Bob config with built-in defaults. The Agent Card
> keeps every verb on a run. Explain why a fixed-only list, a second accept or answer UI
> and choices that stick between tasks lost. Then run `sase memory init`.

## Landing

The land agent checks that each face above matches its drawing and that no phase left a
`PROPOSED FOLLOW-UP:` unhandled. Before closing this epic, it records the return on the
Bob bead, then closes the epic, then the bead:

```bash
sase bead return bob-cli-17y -o done -s '<one line, at most 160 characters>' \
  -v 'Press Space then a on a plain task, a running one and one in review' -e <commit SHA>
sase bead close bob-cli-17y --note "<what was verified>"
```

## Risks

- **The check is not exact for a new mix.** The preview reads the saved recipe, so an
  unsaved one is judged by its `mode` and by the macro check. A wrong `mode` in config
  could show the wrong size or destination. Dispatch re-analyses the saved recipe and
  refuses with a visible row, which the card then shows.
- **Muscle memory.** `d` stops working. `a` is free on the card, and the row shows its
  key.
- **Undo after pickup.** Undo or Take back cannot recall a claimed request. The Run face
  then shows the agent. Drop is unavailable while running and does not stop a live
  worker.
