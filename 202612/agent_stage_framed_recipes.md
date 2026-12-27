---
tier: tale
size: small
title: Let framed swarm recipes switch to Do, Plan and Fix, then close the epic
goal: "On a saved recipe such as `#research_swarm(…):: text`, picking Do, Plan or Fix if
  worth it in the Task Card's Agent stage gives a recipe that SASE accepts. Then epic
  bob-cli-17y.1 and its parent task are closed.

  "
proposed_by: bbugyi200.athena.bob-cli-17y.1.land
proposed_with: claude/opus
bead: bob-cli-17y.1
status: done
---

- **PARENT:**
  [202612/task_card_agent_stage.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_card_agent_stage.md)
- **BEAD:**
  [bob-cli-17y.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-17y/bob-cli-17y.1.md)
- **AGENTS:**
  - [bbugyi200.athena.bob-cli-17y.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-17y.1.land.md)
- **COMMITS:**
  - [c946a53](https://github.com/bobs-org/bob-cli--plans/commit/c946a53d528a685450b44439b5410c8e5a770c43)
    — chore(plans): mark the Task Card Agent stage epic plan done

# Let framed swarm recipes switch workflow, then close the epic

This finishes the landing of epic `bob-cli-17y.1` (One Agent key on the Task Card). The
land agent checked all seven phases and found one gap. Its notes on the epic hold the
full evidence and the outcome of every proposed follow-up. Nothing else is left.

## What is wrong

About 35 of 170 saved recipes frame their text with `::`:

```text
#research_swarm(plan=true):: Compare the two login flows
```

When you pick another workflow, the composer keeps the `::`. The real `sase lsp`
answers:

| Recipe                      | Answer                                                   |
| --------------------------- | -------------------------------------------------------- |
| `#research_swarm(…):: text` | fine                                                     |
| `#plan:: text`              | error `too_many_args`, "Too many positional arguments"   |
| `#if_so_plan:: text`        | the same error, also with the configured Fix prose first |
| `#tale:: text`, `#epic:: …` | the same error                                           |
| `#plan text`                | fine                                                     |

So on these recipes **Plan** and **Fix if worth it** look selectable but can never
launch, and **Do** is refused with "The text after #research_swarm:: belongs to it". The
approved epic plan says a workflow switch preserves `::` framing. That is right only
when the new workflow takes text.

## The rule

A switch keeps the framing when the new workflow takes text, and drops only the framing
marks when it does not. The person's text always stays, word for word.

- **Takes no text:** a recipe with no macro (Do), or one whose macros are all among
  `#plan`, `#tale`, `#epic` and `#if_so_plan`.
- **Anything else** keeps today's behavior. That covers `#research_swarm` and any other
  configured macro. SASE's own check still reports a wrong one.

| Saved                                | Pick           | Result                                           |
| ------------------------------------ | -------------- | ------------------------------------------------ |
| `#research_swarm(plan=true):: Mulch` | Plan           | `#plan Mulch`                                    |
| `#research_swarm(plan=true):: Mulch` | Fix            | `Is this … fix? #if_so_plan Mulch`               |
| `#research_swarm(plan=true):: Mulch` | Do             | `Mulch`                                          |
| `#research_swarm::` then a new line  | Plan           | `#plan`, then the same new line and text         |
| `#epic(size=2):: Mulch`              | Plan, `b`      | `#beau #plan Mulch`                              |
| `#plan: Mulch` (the `: ` shorthand)  | Do             | `Mulch`                                          |
| `#plan:: Mulch`                      | Research       | `#research_swarm(…):: Mulch`, as today           |
| `#plan:: Mulch`                      | Plan (no move) | unchanged, byte for byte                         |
| `#other:: Mulch`                     | Plan           | refused, as today: that text belongs to `#other` |

## Changes in `bob-plugins`

Open the repo with `/sase_repo` and follow its `CLAUDE.md`. Two other open epics
(`dev-2c.1` and `bob-cli-183.1`) will also edit this stage, so start from current
`origin/master`.

1. **`plugins/bob-navigation-hotkeys/src/319d-task-card-agent-catalog.js`** Name the
   four workflows that take no text next to `AGENT_RECIPE_WORKFLOWS`, and give each
   normalized recipe a `takesText` flag from the rule above. Say in one comment that
   SASE rejects `::` on them.
2. **`plugins/bob-navigation-hotkeys/src/319e-task-card-agent-compose.js`** In
   `composeAgentRecipe`, when the framed token is the saved workflow and the new recipe
   takes no text, skip the "belongs to it" and "would have no text left" refusals.
   Remove the framing marks together with the old marker: `::`, or the single `:` of the
   shorthand. Do this in both paths: `agentRecipeReplaceWorkflow`, and the branch that
   takes the workflow away for Do. Keep the white space that followed the marks, except
   the one space a removed token takes with it. The read-back check at the end stays as
   it is.
3. **Tests**
   - `scripts/test-navigation-task-card-agent-compose.cjs`: put the table above in the
     common shapes. Correct the two rows that expect `#plan:: Mulch`, and the assertion
     that Do is refused on `#plan:: Mulch`. In the generated-recipe checks, ignore the
     framing of owned tokens when comparing words, and assert that a changed workflow is
     framed only if the saved one was and the new one takes text. Toggling back must
     still restore the exact bytes.
   - `scripts/test-bob-sase-recipes.cjs`: in the existing real `sase lsp` test, pin the
     facts behind the rule. `#plan:: Mulch` and `#if_so_plan:: Mulch` give
     `too_many_args`. `#plan Mulch` and `#research_swarm(plan=true):: Mulch` give no
     issue. The second needs the research plugin, so skip that one line without it.
   - `scripts/obsidian-task-card-agent-e2e.cjs`: add one `agent` case that opens a saved
     framed research recipe, presses `2` then `Enter`, and finds `#agent` and the
     unframed `#plan` recipe in the note after one write.
4. **Docs** In `docs/task-card.md`, under "Compose and launch", the sentence on changing
   the workflow should also say that text after `::` stays. The page is at its word
   limit, so shorten something nearby by as much. Read `docs.md` memory first.
5. **Version** Bump `bob-navigation-hotkeys` by a patch step and run `npm run docs:gen`.

No memory note changes. `decisions:task-card-agent-stage` stays true as written, and
`decisions:task-owned-sase-blocks` still holds: the person's own words are never
touched.

## Check and deploy

Run `npm ci`, `npm run build`, `npm run test:unit`, `npm run test:perf`,
`npm run validate`, and `npm run docs:check` with `BOB_CLI_DIR` set to the current
bob-cli checkout. Run the perf suite alone, because it measures time. Run the live suite
once for each group:
`xvfb-run -a node --experimental-websocket scripts/obsidian-task-card-agent-e2e.cjs --only <group>`
for `agent`, `todos`, `runs` and `linked`. The four can run at the same time.

Then run `bob plugins sync`, never with `-F` on your own, and compare the deployed
`manifest.json`, `main.js` and `styles.css` with the repo. Use scratch vaults only.
Never edit a vault note or arm a real task.

## Close the epic (last step, same turn)

Do this once the checks pass and the plugin is deployed. It needs no SHA, push or CI
result from this change. If a check fails and you cannot fix it, leave the epic open and
say so in a note on `bob-cli-17y.1`.

1. Run `sase bead read bob-cli-17y.1` and read any note newer than the land agent's
   "LANDING CHECK".
2. Run `sase bead epic-symbols bob-cli-17y.1`. It listed none at landing. Resolve or
   re-key any entry that appears.
3. Record the parent's return first. The parent `bob-cli-17y` is a task that requires a
   return and closes together with this epic:

   ```bash
   sase bead return bob-cli-17y -o done \
     -s 'The Task Card has one Agent key, a: compose and launch, or see and rerun the task'"'"'s agent' \
     -v 'Press Space then a on a plain task, on one with a running agent, and on one in review' \
     -e https://github.com/bobs-org/bob-plugins/commit/99df9d80a27a7bb416eab6cfb0f12b51f6f2027f \
     -e plan:202612/task_card_agent_stage.md \
     -e file:explicit:c85f072874d22b858622bf7b
   ```

4. Close the epic, adding your own results to the note:

   ```bash
   sase bead close bob-cli-17y.1 --note "All seven phases verified against the plan and its decisions; follow-ups triaged (see the FOLLOW-UP TRIAGE note). Framed recipes now switch to Do, Plan and Fix. <your check results and deployed version>"
   ```

   Never use `--force` to get past a refusal. Fix what it names.

5. Run `just symvision` if the recipe exists, and confirm it is clean.
6. Set `status: done` in the frontmatter of the epic's plan file,
   `202612/task_card_agent_stage.md` in the plans sidecar (the PLAN path that
   `sase bead read` shows).
7. Read `bob-cli-17y`. It should have closed with the epic. If it is still open, run
   `sase bead close bob-cli-17y --note "<what you verified>"`. It has no parent, so stop
   there.
