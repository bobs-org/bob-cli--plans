---
tier: epic
title: Walk the tasks whose agents need you with ]a
goal: "Bryan sees how many agent-assigned tasks need an answer beside `a` in Obsidian
  and in idle Mac Capture, and steps through exactly those tasks with ]a / [a, most
  urgent first.

  "
phases:
  - id: report
    title: Make Bob report the tasks whose agents need Bryan
    size: medium
    depends_on: []
    description:
      "report: Add the read-only `a` family to `bob walks` in bob-cli as an additive
      top-level `agent_walk`, with its rule, label, shared vectors, client fixtures and
      docs."
  - id: engine
    title: Build the live agent queue and its footer panel
    size: medium
    depends_on:
      - report
    description:
      "engine: In bob-ledger-tools, build the memoized agent-walk queue API from live
      Tasks and agent-note facts, prove it against Bob's vectors, push attention with a
      count, and paint the `a` walker-footer panel."
  - id: walk
    title: Add the ]a keys, the lit a selector and the landing toast
    size: medium
    depends_on:
      - engine
    description:
      "walk: In bob-navigation-hotkeys, add the `a` family to the keys, repeats,
      selector and walkMode API, show the count beside the letter, land with an
      informative toast, then build, verify and sync the plugins."
  - id: capture
    title: Show a and its count in the Mac idle agenda
    size: medium
    depends_on:
      - report
    description:
      "capture: In bob-mac-capture, decode the optional `agent_walk` object and render
      `a` with its hue and count in selector order, tolerate older Bob versions, update
      docs and pass the macOS checks."
  - id: reference
    title: Prove the clients agree and publish the terminology
    size: small
    depends_on:
      - walk
      - capture
    description:
      "reference: Check the landed clients against one shared example, reconcile the
      bob-cli docs, apply the accepted memory decisions and regenerate the site."
decisions:
  declined_runs:
    ask: Should a task whose agent declined the work also count and be walked?
    default: false
    why:
      The Dash and robot marks treat Declined as settled, though a dispatch can still be
      redone.
    answer: false
  walk_glossary:
    ask: Define Agent Walk and add the a family to Walker Footer and Today Walk?
    memory:
      - glossary:agent-walk
      - glossary:walker-footer
      - glossary:today-walk
    default: true
    corrects: chosen by the persisted bracket family (`s` / `t` / `w` / `n` / `b`)
    answer: true
  agent_record:
    ask:
      Record what the a count means and mark the older idle-mark list partly superseded?
    memory:
      - decisions:agent-walk-counts-waiting-tasks
      - decisions:idle-capture-mirrors-walk-attention
    default: true
    corrects: monospaced `s`, `w`, and `b` marks in that order
    answer: true
proposed_by: bbugyi200.apollo.bob-cli-12d--review
proposed_with: codex/gpt-6.3-astra
parent_bead: bob-cli-12d
decided_by: reviewer
decided_via: tui
create_time: 2026-12-22 00:06:26
status: wip
---

- **PROMPT:**
  [prompts/202612/agent_walk.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/agent_walk.md)

# Walk the tasks whose agents need you with ]a

**bob-cli-12d** · Bryan asked for an agent walk that works like the other bracket walks,
with `a` highlighted and counted in Obsidian and the capture panel when one or more
agent-assigned tasks need attention.

**`a` counts the open tasks whose agent is waiting on Bryan, and `]a` visits exactly
those tasks.** The selector and walk share one live queue. Capture agrees on the same
saved data after refresh. It can lag while Obsidian indexes or the Mac holds cached
marks.

## What Bryan sees

| Situation                                        | Obsidian selector       | Idle Capture (with `s`, `t` lit) |
| ------------------------------------------------ | ----------------------- | -------------------------------- |
| Agents are running, queued or held; none waiting | plain `a`               | `s●4 t●2`                        |
| 3 tasks ready to review                          | `a3`, digit in green    | `s●4 t●2 a●3`, green dot         |
| 1 failed, 3 to review                            | `a4`, digit in red      | `s●4 t●2 a●4`, red dot           |
| 1 needs you, 1 failed, 3 to review               | `a5`, digit in accent   | `s●4 t●2 a●5`, accent dot        |
| The same, with `a` selected                      | letter and digit in ink | unchanged                        |

- The selector becomes `[[ s t w a n b ]]`: task walks first, then notes, then bank.
- The hover and spoken text on both surfaces is
  `Agents: 1 needs you · 1 failed · 3 to review`. Groups at zero are left out.
- Selecting `a` paints the walker footer: position, group, agent and what to do next.
- Recompute on a saved answer or task change, without another keypress. A task leaves
  when closed or when its last waiting link clears. A second waiting agent can take over
  without changing the count. A gate reply takes effect when the note leaves
  `needs_you`.

A landing shows one toast, in the same shape as the other walks:

```text
✕ FAILED 1/1 · 2 of 5
Fix the stale widget cache
bob-cli-11z · athena · 3h ago — finalizer failed
Open agent card
```

Show the bound **Open agent card** key when available. Suggest clicking the chip only
for a visible, clickable dispatch chip. Manual binds have a plain label and a view-only
card. Keep dispatch actions and gateway answers behind their existing settings.

## The rule

Count tasks. At initial inspection only 5 of 20 Review or Failed notes were linked from
open tasks.

A task is in the walk when both hold:

1. It is an indexed, open `#task` definition (`[ ]`, `[*]`, `[/]` or `[?]`) in a live
   note. Skip hidden directories, `_templates`, `_generated`, `_conflicts`, root
   `done/`, album tracks and root `dash.md` (case-insensitive for that filename).
2. Its **own line** carries a link to a waiting agent. Require the exact task tag on
   that line even when Tasks strips the global filter from tags. A nested task qualifies
   on its own merits (`decisions:task-block-anatomy`). No `#agent` requirement.

A linked agent note falls into a group by its `state`:

| Group       | States                  | Tier        | Walk hue |
| ----------- | ----------------------- | ----------- | -------- |
| `NEEDS YOU` | `needs_you`             | `needs_you` | accent   |
| `FAILED`    | `failed`                | `failed`    | red      |
| `REVIEW`    | `review`, `review_thin` | `review`    | green    |

Ignore other states, including Checking (stale `running`), Held and Declined. Exclude
superseded notes (nonempty `next`) and returned runs with a nonempty `change_request`
**before** ranking. Redo writes that key without changing the state. Keep the thin
review's “no evidence” cue even though its group is green.

Both engines use only the agent **frontmatter** visible to the chips. Require nonempty
`agent` and `run`, a recognized state and a valid nonnegative `evidence` count. Ignore
missing or damaged facts per link. Body markers and body-only redo data cannot affect
the walk. Match the configured `<folder>/<YYYY>/<stem>` exactly, allowing a trailing
`.md`, fragment and alias. Ignore embeds, inline code and wrong-year targets.

> [!decision] declined_runs Include `declined` in the red group at failed priority, with
> the same redo exclusion. Keep it distinct in `counts.declined` and the label
> (`1 declined`), and say `⊘ Declined` on landing. Include it in the task total, docs
> and vectors. Scope the extra rank to this walk so robot marks and the Dash keep their
> current behavior.

A task with several agents counts once, under its most urgent waiting agent. The later
link on the line wins a tie, as on task-link robot marks. One agent linked from two open
tasks counts as two tasks, because each line is a place Bryan can land.

A snoozed, scheduled, blocked or `#hide` task still counts. Its agent is waiting
regardless of when the task is planned. Manual binds count like dispatched runs, and the
walk does not depend on `agents_dash.enabled`.

**Order** follows the Dash by group, then newest `state_since` first (unknown last).
Break ties by task path and line. The Dash breaks ties by agent stem.

**Tier** is the first occupied group. **Label** is `Agents: ` followed by the nonzero
parts joined with `·` as in `1 needs you` / `2 need you`, `1 failed`, `3 to review`. Bob
owns these strings and both clients show them byte for byte. Obsidian appends its usual
` — click to show` only while `a` is not selected.

## Boundaries

- **Read-only.** The walk never writes a task, a note, freshness or an agent state. It
  never answers an agent and never advances by itself. The auto-advance in
  `decisions:answering-advances-the-walk` stays a `]s` behavior.
- **No vault edits.** The bead forbids them, and the maps for the other walks live in
  the vault's Vim configuration. The navigation plugin therefore registers `]a`, `[a`,
  `]A` and `[A` itself, as it already does for `\s` and `<C-o>`. Bryan has nothing to
  paste.
- **One rule, two engines.** Bob computes the fact for the CLI and Capture. The plugin
  computes it live from the editor's indexes. Shared vectors keep them equal. Swift does
  no task or agent arithmetic (`decisions:mac-capture-is-a-thin-client`).
- **Capture uses the existing `bob walks` lane.** `agent_walk` does not go into
  `capture-pomodoros --tasks`, because it needs a whole-vault scan and the agenda must
  not wait for one (`decisions:idle-capture-mirrors-walk-attention`,
  `decisions:idle-capture-shows-ledger-agenda`). It adds no per-keystroke work
  (`decisions:capture-keystrokes-have-latency-budgets`).
- Preserve the Agents Dash, agents status bar, robot mark policy, Agent Card actions,
  dispatch, notifications and every other family's mark
  (`decisions:review-attention-follows-the-walk`,
  `decisions:w-count-reads-lane-excess`).
- Use the existing assigned-machine display. Leave dispatch ownership and routing
  unchanged (`decisions:machine-owns-agent-request`).

## Work already in flight

Epic `bob-cli-129.1` lights `t`. Its report landed in `55bf1493e`. Report can start now.
Open linked repos through `/sase_repo` and follow their `AGENTS.md`. Check upstream
again before landing each phase and rebuild generated files after merging source
fragments.

- Integrate the plugin work with `129.1.2` before publishing the new `walkMode`. v9
  promises `t`, so v10 (or next free version above it) must support **both**. Pin the
  same minimum in ledger. Test older peers, simultaneous marks and clearing either
  alone.
- Merge Capture with `129.1.3`'s agenda-owned `t` and reference with `129.1.4`'s
  glossary corrections. Verify the combined results before closing. Preserve all Today
  vectors.
- Follow `decisions:bob-cli-releases-ride-a-daily-train`. Leave the Cargo version and
  changelog to the train. Schema 1 grows additively.

## report · bob-cli

1. In `src/native/walks/mod.rs`, add `FamilyBody::Agents` and an `agents_family`
   builder. Put the rule in its own small module, for example
   `src/native/walks/agents.rs`.
   - Filter `Snapshot.all` from the shared freshness scan on `task.original_markdown`.
     `Snapshot.open` applies the user's global query, which could hide a waiting task.
   - Skip lines without `[[`. Use `agents::links::agent_link_spans` with
     `agents.folder`, then validate the full yearly path and stem. Read each target once
     within the vault. A stem lookup alone can silently resolve a missing link to a
     different year.
   - Project the shared frontmatter fields only. Full `parse_note` checks body markers,
     merges redo data from the body and defaults missing evidence to zero. Preserve its
     behavior for agent commands.
2. Emit an additive top-level object, following the `today_walk` precedent. The `walks`
   array stays exactly `s`, `w`, `b`, and the schema stays 1.

   ```json
   "agent_walk": {
     "family": "a",
     "name": "agents",
     "available": true,
     "attention": true,
     "tier": "needs_you",
     "label": "Agents: 1 needs you · 1 failed · 3 to review",
     "counts": { "tasks": 5, "needs_you": 1, "failed": 1, "review": 3 }
   }
   ```

   `counts.tasks` is the displayed count and equals the sum of the state counts. `tier`
   and `label` are non-null exactly when `attention` is true.

3. A `load_agents_config` error confined to the agents block makes only `a` unavailable,
   with a reason and no counts. A failed task scan disables `s`, `w` and `a`. A missing
   agents folder is available at 0.
4. Human output lists `s t w a b`. The lit line uses the tier hue through the existing
   styler, the calm line reads `Agents clear`, and `NO_COLOR` still works.
5. Add `tests/fixtures/walks/agent-attention.json` in the step-by-step form of
   `today-attention.json`: vault files, then the exact expected `agent_walk`. Publish
   `walks-agents.json` with all five families lit for the clients. Keep the older
   goldens as compatibility inputs by stripping only the newer keys for each comparison.
   Include expected winning links in test data so equal totals cannot mask a wrong
   landing.

   | Id  | Setup                                                                          | Expected                                  |
   | --- | ------------------------------------------------------------------------------ | ----------------------------------------- |
   | A1  | one open task, agent in `review`; then `review_thin`                           | on, `review`, 1, `Agents: 1 to review`    |
   | A2  | five tasks: 1 `needs_you`, 1 `failed`, 3 review                                | the example above                         |
   | A3  | `claimed`, `queued`, `running`, `held`, `unknown`, `accepted`, `dropped`       | off, 0                                    |
   | A4  | done and cancelled tasks linked to `review` and `failed` agents                | off                                       |
   | A5  | one task with `running` and `failed` links; one with two `review` links        | each counts once; the later link wins     |
   | A6  | missing, damaged and `next` notes; embeds, inline code, links on child bullets | ignored                                   |
   | A7  | one `review` agent linked from two open tasks                                  | 2                                         |
   | A8  | `review` agent gains a `change_request`; the task also links a `failed` agent  | off alone; `failed` with the second agent |
   | A9  | blocked, future-scheduled, snoozed and `#hide` tasks                           | all count                                 |
   | A10 | excluded paths, root `dash.md`, missing or near-miss task tag                  | never count                               |
   | A11 | custom `agents.folder`; no folder; invalid agents config                       | works; 0; only `a` unavailable            |
   | A12 | 2 `needs_you`                                                                  | `Agents: 2 need you`                      |
   | A13 | `declined`                                                                     | follows the `declined_runs` answer        |
   | A14 | accept, drop and close on three separate single-agent tasks                    | 3 → 2 → 1 → 0                             |
   | A15 | missing evidence, wrong year, body damage with valid facts                     | only the last counts                      |
   | A16 | drop one of two waiting agents, then redo the other                            | 1 with a new winner, then 0               |

6. Read `docs.md` and `cli_rules.md` first. Update walks, agents, JSON outputs, contract
   inventory, catalog, walks and root help, and goldens as in `55bf1493e`. Run
   `cargo test --test cli walks`, help tests, `just docs-gen`, `just docs-check` and
   `just check`. Verify unchanged fixture vault bytes.
7. Record read-only `bob walks` timings before and after on the same vault. No extra
   scan.

## engine · bob-plugins, bob-ledger-tools

Both plugin phases use new `src/` fragments and manifests (≤1000 lines each), build
`main.js`, run tests and follow the repo's protected sync procedure. Start with
`npm ci`.

1. **Pure model.** `agentWalkQueueFromTasks(tasks, factsFor, options)` returns frozen
   `{ entries, counts, tier, label }`. Read `originalMarkdown`. Extend the facts reader
   with `change_request`. Reuse `taskLinkAgentMarkRank`, `agentChipModel` and
   `agentFactsWithMachine`. Entries carry the lane walk's identity and line fields,
   group, overall and group ranks/totals, winning link path, stem, name, machine, state,
   reason, `state_since`, summary and origin. For a later winner set `linkCh` just
   inside its link (UTF-16). Adjacent links share a boundary in `agentCardCommand`.
   - `agentLinkTokens` and its prefilter hard-code `agents/`. Parameterize them from
     cached validated config for the walk and **Open agent card**. Verify the exact
     resolved file path. Keep default callers compatible. The Dash helper silently falls
     back on malformed config, so it cannot establish availability.
2. **Runtime API.** `api.agentWalk` v1 `queue()` follows `apiLaneWalkQueue`. Return
   `{ available: false, reason }` for cold Tasks or invalid config. Otherwise share one
   frozen snapshot across attention, panel and navigation.
   - Memoize by Tasks array, config and agent generation. On Tasks updates, config
     changes, agent metadata changes or agent file create/delete/rename (both paths),
     invalidate and schedule a coalesced repaint even with chips and Dash off. No disk
     reads or queue rebuilds on cursor movement.
   - Reuse a last known fact only during transient indexing of the same file. Evict on
     deletion, replacement, rename or damage. Retry unknown links on cache readiness.
3. **Attention push.** Before early returns in `240-plugin-freshness-status.js`, send
   `setAttention("a", { tier, label, count })` to supporting peers, clearing with `null`
   on calm, unavailable or unload. Deduplicate successful pushes by peer and payload,
   including the selection-dependent hint. Republish on navigation reload.
4. **Footer panel.** Admit `a` in `walkerFooterWalkMode`, painter and
   `freshnessStatusClicked` (repeat next). Use the existing slots.

   ```text
   🤖 Agents 2/5 · FAILED 1/1   bob-cli-11z · athena · 3h — finalizer failed   ]] next   REVIEW 3
   🤖 Agents 5   NEEDS YOU 1 · FAILED 1 · REVIEW 3   ]a start
   🤖 Agents clear
   ```

   Use the monochrome robot and group hue, dropping slots end-first. Distinguish clear,
   indexing and invalid configuration.

5. **Text safety.** Agent names, reasons and summaries are untrusted strings. Set them
   with `textContent`, collapse whitespace and bound their length, as the chips do.
6. **Tests.** Commit a local copy of Bob's A-vectors and exercise the model and pushes
   in `test-ledger-tools-walk-attention-vectors.cjs` with a supporting peer. Test order,
   custom-folder card targeting, cursor memo hits, invalidations, indexing,
   deduplication, unload and each footer state. Extend `preview-walker-footer` and
   register new tests.

## walk · bob-plugins, bob-navigation-hotkeys

1. **Commands and keys.** Wire four Today-style commands and normal-mode Vim
   `defineAction` / `mapCommand` for `]a`, `[a`, `]A`, `[A` to one handler. Guard
   `reviewWalkBusy()`, remember `a`, then serialize jumps like `544c`. Wrap Vim actions
   for settle flush and pass `resolveVimJumpCount(actionArgs)` explicitly. Commands and
   `]]` / `[[`, `]}` / `[{` consume pending counts synchronously once.
   - In `620`, the ready listener stops after first success and re-entry repairs only
     jump history. Recheck the live adapter on editor activation and before bracket
     input, independent of the jump bridge. Install once per adapter, recover cleared
     bindings on reload, respect foreign mappings and clean up owned bindings on unload.
2. **Origin.** Step from the queued task under the cursor, else the live same-day
   landing. Snapshot ordered task and group neighbors at each successful landing as in
   `544a`. Match by path and unique block ID, else unambiguous original line text within
   the note. A reused line number alone cannot identify an answered task.
   - If the landing vanished, enter its first surviving neighbor in the requested
     direction, wrapping. Use this rule **before** cursor matching if another task slid
     under the unchanged landing cursor. Moving deliberately to a queued task restores
     cursor priority. With no survivor start at the first task forward or last backward.
     Entry counts as step one. `]A` / `[A` cycle to the first task of the next or
     previous occupied group, using the same rule for vanished groups.
3. **Landing.** Pass `jumpOrigin` and a `resolveLine` callback to `landOnWalkEntry` for
   `<C-o>` and moved lines. Return `ch: 0` for the first link, else `linkCh` so **Open
   agent card** targets the winner. Verify current text before using a saved offset.
   Refresh and replan once on stale data. Await successful settlement before recording
   the anchor or toast. Report a failed jump without changing other walks' anchors.
4. **Toast.** Show group shape and word, both positions, clean task title, agent,
   machine, age and bounded reason or summary. Keep the group hue and legibility without
   color. Replace the previous toast. Reserve `Agents clear` for a known empty queue.
   Explain a missing API, indexing or configuration error separately.
5. **`walkMode` next version.** Accept `a` everywhere a family is listed: `select`,
   `setAttention`, the persisted value, the repeat tables, both hint strings and the
   hard-coded list behind selector clicks. `setAttention` gains an optional positive
   integer `count`. Other families may omit it and look exactly as they do today. An
   invalid count is dropped, never a reason to refuse the mark.
6. **Selector.** A counted segment shows its letter followed by a smaller tabular digit
   in the tier hue, in place of the dot. When `a` is selected, letter and digit use the
   existing readable attention ink.
   - Include count in `bracketModeViewKey`. Show 1–99 then `99+`, retaining the exact
     number in accessible text and hover. Keep one button per segment and suppress its
     dot while counted. Use accent, red and green with readable contrast in both themes.
   - Give each nonshrinking button its base `--bob-bm-seg` plus space for the displayed
     digits (zero extra when calm). Set thumb width to the full selected button and
     offset to the sum of preceding widths using the same CSS lengths. Update both on
     count changes even while `n` or `b` stays selected. Preserve forced colors and
     reduced motion.
7. **Tests.** Cover cursor, anchor, cold start, wrap, empty, missing API, stale and
   multi-agent landings. From B in A/B/C, remove B so C slides under the cursor. Forward
   lands on C, backward on A, and `2]a` on A. Test rapid presses, group loss and
   midnight.
   - Exercise counted maps and repeats alongside existing Vimrc chords before and after
     adapter replacement, same-adapter reset and unload. Check one dispatch per chord.
   - Extend indicator tests and `preview-bracket-mode` for unset and every selection at
     0, 1, 12, 100 and back to 0. Assert both horizontal thumb edges against the active
     button after transitions and inspect light, dark and forced-color previews.
8. **Docs.** Add a short `docs/agent-walk.md` page in bob-plugins and link it from the
   navigation, ledger and agent-chips pages. The first two pages already exceed the docs
   word cap, so do not grow them. Update `docs/develop/plugin-apis.md`.
9. **Finish.** Run `npm run build`, `docs:gen`, `validate`, `npm test` and `docs:check`,
   and stay under the bundle ceilings. Navigation had about 90 KB left at inspection.
   Then run `bob plugins sync` without force. Report failures that predate this work
   separately.

## capture · bob-mac-capture

1. In `WalkAttentionModels.swift` decode optional `agent_walk` independently on
   `WalkAttentionSnapshot`. In `CaptureAgendaPresentation.makeWalkMarks`, admit one
   same-day `a` from that field only. Require available, attentive, known tier, nonblank
   label and positive `counts.tasks`. Missing, old or malformed data leaves siblings
   intact. Preserve the agenda's `t` even without a walks snapshot.
2. Render in `s t w a b` order through `WalkMarksView`, including its help and combined
   VoiceOver text. In `WalkAttentionTone`, use red for failed, green for review and
   system accent for needs you. No new controls, settings or notifications.
3. Test count-only changes, duplicate prevention, both arrival orders and failed
   refresh. Agent-note events use the existing visible debounce and hidden dirty-on-show
   path (`decisions:hidden-walk-marks-refresh-on-show`).
4. Check five two-digit marks with Keep, off-clock stats and stale text at 620 and 760
   pt, larger type, light, dark and increased contrast. Preserve truncation order, day
   ribbon and editor eye line (`decisions:idle-capture-shows-day-ribbon`).
5. Update `fake-bob`, fixtures, idle agenda, protocol and settings docs. Run
   `just portable-check`, `just docs-check`, the prescribed scratch Mac bundle and test
   typecheck when reachable, and `Scripts/macos-ci-check` before landing. Use
   `/sase_monitor` after every push and require green exact-SHA macOS CI before close.

## reference · bob-cli

1. Compare the landed CLI, plugin vectors and Mac fixture on the same synthetic example.
   Verify counts, tier and label. Report only counts from any read-only real-vault
   checks.
2. Reconcile `docs/walks.md` with the verified example. Apply only accepted choices via
   `/sase_memory_write` after `129.1.4`, preserving its Today corrections and its
   supersession of the original three-mark restriction. Run `sase memory init` after
   memory edits, then `just docs-gen` and `just docs-check`.

> [!decision] walk_glossary Add `glossary:agent-walk` with the rule, order, keys and
> read-only boundary. Update Walker Footer's membership and count treatment. Correct the
> selector in Walker Footer and Today Walk.

> [!decision] agent_record Add `decisions:agent-walk-counts-waiting-tasks`. Cite this
> epic and the verified vectors for counting waiting tasks, using the independent walks
> refresh and keeping movement explicit. Explain why note counts, held/running states
> and automatic advance were rejected. Add the successor and back-link for `a` to the
> partial supersession of `decisions:idle-capture-mirrors-walk-attention`. Preserve the
> body and all existing successors, including Today.

## Done when

- With the shared example, Obsidian, `bob walks` and Capture all show 5, and `]a` makes
  exactly five stops before wrapping: needs you, failed, then the three reviews.
- Simulate a dispatch acceptance on the fixture. The count falls and the next `]a` lands
  on the following task. No agent answers live work or edits Bryan's notes.
- With nothing waiting, neither surface shows a mark, a digit or a reserved gap.
- `]s`, `]t`, `]w`, `]n` and `]b` behave and look as they did before.
- An older Bob, an older app or an older plugin degrades to "no `a` mark" without an
  error.

## Landing

The land agent verifies each phase and records the sponsoring bead's return **before**
closing the child epic.

```bash
sase bead return bob-cli-12d -o done \
  -s 'Added the agent walk: ]a visits tasks whose agents need you; a is lit and counted in Obsidian and Capture' \
  -v 'Compare the count beside a in Obsidian and idle Capture, press ]a, accept one review, and watch the count drop' \
  -e <landed commit SHA>
```

After the child epic closes, verify the return and run
`sase bead close bob-cli-12d --note "<what was verified>"`. File genuinely separate
follow-up work through the new-task skill and name `bob-cli-12d` in it.
