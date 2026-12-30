---
tier: epic
title: Find a task by its bead, everywhere
goal: Typing a bead ID such as sase-281 in any task search, in Obsidian or the capture
  panel, puts that bead's Bob task first and shows the ID on the row.
phases:
- id: core
  title: Agent IDs and their rank in bob
  depends_on: []
  size: medium
  description: 'core: write the contract and shared vectors, collect each task''s
    agent IDs from its line and the agent notes, send agent_ids on searchable task
    rows in completion and capture replies, and rank them in bob''s own search.'
- id: obsidian
  title: Bead search in every Obsidian task picker
  depends_on:
  - core
  size: medium
  description: 'obsidian: give block-id-prompt and bob-navigation-hotkeys one shared
    agent ID index and ranker, use it in all ten task searches, and show the matched
    ID.'
- id: mac_search
  title: Bead search in every capture panel task picker
  depends_on:
  - core
  size: medium
  description: 'mac_search: decode agent_ids, match them in all task pickers and the
    Move and Pull-In cards, lift the task title limit, and pin the matched ID on the
    row.'
- id: closed_count
  title: Say when the bead's task is closed
  depends_on:
  - mac_search
  - obsidian
  size: medium
  description: 'closed_count: count closed matches on an Open miss in the four pickers
    sharing the scope cache, offer Command-X, then write the decision record if approved.'
decisions:
  record_agent_ids:
    ask: Add a decision record that every task search matches agent IDs?
    default: false
    memory:
    - decisions:task-search-finds-agent-ids
    answer: true
proposed_by: bbugyi200.apollo.bob-cli-1aq--review
proposed_with: codex/gpt-6.3-astra
parent_bead: bob-cli-1aq
decided_by: reviewer
decided_via: telegram
create_time: 2026-12-30 01:12:30
status: done
bead_id: bob-cli-1aq.1
---

- **PROMPT:** [prompts/202612/bead_task_search.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/bead_task_search.md)
- **BEAD:** [bob-cli-1aq.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-1aq/bob-cli-1aq.1.md)

# Plan: Find a task by its bead, everywhere

## The problem

In the recording, Bryan opens Link to Task (`((`), types `sase-281` and gets "0 of 725".
The task exists, is open, and has `🤖 sase-281` on its line. Its title is about 250
characters long, and the app searches only the first 256 characters of a row. The ID
sits just past the limit.

Three open tasks lose their bead this way today: `sase-281`, `bob-cli-1ai` and
`fleet-4v`. The limit is one of five gaps:

| Gap                                                                                                      | Where                                   |
| -------------------------------------------------------------------------------------------------------- | --------------------------------------- |
| Text past 256 characters is not searched.                                                                | Every fuzzy picker in the capture panel |
| The agent link is removed from titles before the search.                                                 | Most Obsidian pickers                   |
| The same search can find a task or miss it, depending on whether its note is open.                       | Obsidian Task Card stages               |
| Earlier runs, dropped runs, and the bead a run was launched for (`for_bead`) are not on the task's line. | Everywhere                              |
| Nothing puts an exact ID first, and a long title hides the ID that matched.                              | Everywhere                              |

`bob-cli-1ax.1` will soon replace `🤖 sase-281` in capture panel titles with a robot
glyph. A search that depends on title text would then break again.

## What Bryan will see

Typing the ID finds the task, and the row shows why. The ID never gets cut off. The
title gives way first.

```text
(( Link to Task   sase-281                                      1 of 725
 ◐ I think I would like to implement these sugg…  🤖 sase-281   sase#^q-queue-4x-cap
```

The same in an Obsidian picker, where rows show no agent until an ID matches:

```text
Links to   sase-281
 ◐ I think I would like to implement these suggestions…  [robot] sase-281   ^q-queue-4x-cap
```

He can type any of these:

| Typed                                    | Finds                                                   |
| ---------------------------------------- | ------------------------------------------------------- |
| `sase-281`                               | The bead's task, first                                  |
| `sase-28`                                | Every bead that starts that way, updating with each key |
| `281`                                    | The number alone                                        |
| `bob-cli-1ax.1.3`, `bob-cli-1ax--review` | The task behind that phase bead or agent                |
| `sase-279`                               | The task whose run was launched for that bead           |
| An earlier run's bead                    | The task that ran it                                    |

On an Open miss in a picker with a Closed list, the picker can show the count without
changing the list:

```text
        No open tasks match “sase-27y”
        ⌘X Show Closed · 1 match
```

## Design

### A task's agent IDs

An agent ID is a name Bryan could type to mean an agent's work on a task. Bob collects
them from two places and removes repeats, ignoring case:

1. **The task's own line.** For each agent link: the agent note's `bead`, the link's
   name, the file stem, then `for_bead`.
2. **Agent notes whose `task:` names this task**, newest `state_since` first: `bead`,
   `agent`, stem, `for_bead`.

The second source covers logged, dropped and replaced runs while their `task:` link
resolves, without reading any Agent Log. Moves and archives retarget linked and verified
logged runs. Match the block ID in the exact note path without `.md`. For a bare name,
use the vault's note resolution and skip ambiguous targets. Never attach one run to both
a living and an archived task by basename. A missing or damaged agent note still leaves
the name and stem from the link. A task without a block ID has only the first source.
Break equal `state_since` instants by agent note path, undated last.

In today's vault 280 of 296 agent notes have a `bead`, always the agent name. 276 notes
are linked from task lines and four more resolve only through `task:`. The other 16 name
a block ID that no longer exists.

A task tagged `#agent` that nobody has claimed has no bead yet. Its ID becomes
searchable when the claim reaches the vault.

### One rank, three engines

Bob, the plugins and the app each rank rows themselves. All three use this table, which
extends today's 0 to 3 scale. Comparison ignores case.

| Score | The typed term                                                                   | For `sase-281`                                               |
| ----: | -------------------------------------------------------------------------------- | ------------------------------------------------------------ |
|     6 | is the ID                                                                        | `sase-281`                                                   |
|     5 | is the ID followed by `.` or `--` and any suffix, or just the first dash of `--` | `sase-281.1.3`, `sase-281--review`, `sase-281.`, `sase-281-` |
|     4 | starts the ID and reaches its number                                             | `sase-28`                                                    |
|     3 | is the number                                                                    | `281`                                                        |
|     2 | starts the number                                                                | `28`                                                         |
|     1 | starts the project part                                                          | `sase`, `sase-`                                              |

Use the highest applicable score. Split at the last single `-` before the first `.` or
`--`. Everything after the split is the number, including any suffix. Without a split
(`k3`, `1mx--code`) the whole ID is the number, so a partial start scores 2. A single
dash followed by text (`sase-281-x`) misses. Scattered letters never match an ID, so
`sase-28` stops finding `sase-278` by its ID.

- A task's best ID counts for each term. The term's score is the better of that and
  today's best field. Every term must still match.
- Search the title with its agent link removed, in every engine. The ID has its own
  field.
- Skip a term that is only `🤖`, so a pasted `🤖 sase-281` works.
- Within the eligible results compare the strongest ID score of 4 to 6 first,
  descending, then use the picker's existing ordering with the new term scores. An exact
  ID plus a subsequence (6 + 0) must beat two title or locator prefixes (3 + 3) and an
  ID prefix plus a field prefix (4 + 3). Scores 1 to 3 get no special priority. Preserve
  existing tie order, including Closed history.

### What the row shows

- Show the strongest ID that won a term, breaking ties by `agent_ids` order. An ordinary
  field wins a weak tie. Highlight the matched part of the ID, or the whole ID for a
  score of 5.
- It sits right after the title, never shrinks and never wraps. Row height, insertion,
  selection and copied text do not change.
- When nothing matched an ID, rows look as they do now.
- Screen readers hear "agent sase-281" after the title.

### JSON

Searchable task rows of `bob capture-complete` and the Move and Pull-In cards in
`bob capture` get one optional list, best first by the order above:

```json
{ "text": "Fix it [[agents/2026/sase-281|🤖 sase-281]]", "agent_ids": ["sase-281"] }
```

Omit it when empty. Adding IDs leaves `text`, `replacement`, row order for an empty
query, `grammar` and `schema_version` unchanged. An older app ignores the list. With an
older bob keep searching the label when present in `text`.

### Governing decisions

- Bob owns the facts, and the app only ranks and draws
  (decisions:mac-capture-is-a-thin-client).
- Every lane keeps its budget (decisions:capture-keystrokes-have-latency-budgets).
- A miss never changes the scope, and open-only pickers stay open-only
  (decisions:task-pickers-toggle-closed-with-cmd-x). Only the explicit toggle shows
  Closed. Keep draft-only searches local (decisions:same-capture-dependencies).
- Logged runs stay inert. Finding a task by one changes nothing about it
  (decisions:agent-log-keeps-earlier-runs).
- Similar Tasks keeps its scores (decisions:similar-tasks-are-a-settled-heads-up).

### Working beside `bob-cli-1ax.1`

That epic changes the same rows, and its picker phases (`bob-cli-1ax.1.3` and
`bob-cli-1ax.1.7`) are told to read this bead. Either epic may land first. Rebase, keep
both changes, and hold to these rules:

- When present, `agent_ids` supersedes the marks epic's low-priority label search. Keep
  that fallback only for older replies without IDs. A label never supplies IDs.
- Bob keeps one fingerprinted cache of agent note facts. Whoever lands second extends
  it. Cache the task line's link targets and aliases before display cleanup. Join the
  current agent facts at request time, so editing only an agent note refreshes both
  features. Mark eligibility and winner selection never filter search IDs.
- At rest the app shows whatever is there: the label today, the robot mark later. On an
  ID match the ID follows the robot and takes the place of `@machine`. Without a live
  robot, show a plain robot and ID. Never invent a run state for history.

## Phases

Follow each repository's `AGENTS.md`. Record leftovers as `PROPOSED FOLLOW-UP:` notes on
the phase bead. No phase edits vault files.

### core

Repository: bob-cli.

1. **Contract.** Add "Find a task by its agent" to `docs/agents.md` with the two
   sources, the rank table and the row rules. Link to it from §6.3 of
   `docs/task-dependencies.md` and from the picker sections of `docs/capture.md`.
   Document `agent_ids` there and in `docs/reference/json-capture.md`.
2. **Vectors.** Add `tests/fixtures/task_agent_ids/vectors.json` with two lists:
   - `ids`: note text plus agent notes, and the expected list per task. Cover a normal
     run, a `bead` that differs from the agent name, `for_bead`, a logged run, a dropped
     run on a cancelled task, a task in `done/`, a missing agent note, a damaged one, a
     link in a code span, an embed, two tasks sharing one `for_bead`, a custom agent
     folder, matching basenames with the same block ID, and no block ID.
   - `ranks`: ID, term, expected score or null. Cover every table row, `bob-cli-1ax`,
     `sase-1yx.land`, `1mx--code`, `k3`, mixed case, `sase-2810` against `sase-281`, and
     `sase-278` against `sase-28`. Include each keystroke of a `--review` suffix. Pin
     the mixed-term ordering above in all three engines.
3. **Index.** Add `src/native/task_agent_ids.rs`. Extend the marks epic's agent note
   namespace if present, otherwise create `agent-note-facts`. Load
   `<agents.folder>/<YYYY>/*.md` once per request that needs task IDs. Index `agent`,
   `bead`, `for_bead`, `task` and `state_since` by agent path and by task identity.
   Reuse `agents::links::agent_link_spans` and `parse_task_link`. Keep one inventory
   even when marks use only a subset. Bump changed cache schemas, including
   `dependency-task-facts` for line links. `bob __complete` uses the read-only loader.
   Document the cache in `docs/develop/vault-cache.md`. An unreadable note only loses
   its own facts.
4. **Rows.** Resolve IDs before filtering. Set `agent_ids` on task candidates in
   `wikilink_task`, `task_link`, `task_goto`, `active_task`, `task_dependency`,
   `blocked_task`, `relation_to`, `relation_from`, `task_complete`, `task_parent`,
   `project_task_move`, routed `task` and Link-intent `pomodoro_block_id`. Include
   closed rows, merge sources and targets, and `--links-only --task-links` for Pull-In.
   - Scoped Go To sends unfiltered `block_id.goto.rows` in `task_block_id`. Enrich task
     rows in `capture_caret_goto::browse`, including the paired archive. New ID
     suggestions, `used` and `project_task_block_id` have no task candidates.
   - Carry IDs on `MoveChoiceRow` and the Pull-In task rows
     (`TaskCompleteUnblockedJson`, `TaskCompleteStillBlockedJson`) in capture previews
     and choice replies. Reuse available lines and snapshots. Keep search data out of
     writes, choice keys and confirmation digests.
5. **Rank.** Add the table to `capture_link_tasks::match_score` through a form that
   takes the task's IDs, and use it in every task caller. Teach the three rankers that
   do not share it: `capture_active_tasks::rank` (4 to 6 lead its prefix group, 1 to 3
   join its prefix group), `project_move_match_rank` (lower ranks win here) and
   `rank_task_group` (including `TaskSearch::BlockIdOnly` for Link). Pass
   `strip_agent_links(text)` as the title field. Apply ID precedence across Today in
   `capture_completable_tasks::order_for_picker` and across identified and ID-less
   groups in `rank_open_tasks`. Preserve the `-D` draft prelude on the wire, explicit
   draft-only queries and New ID. The app ranks the combined snapshot locally.
6. **Tests.** Run both vector lists. With a 400-character title and an eligible task per
   context, assert that `sase-281` ranks first in queried lists and carries `agent_ids`
   in unfiltered snapshots too. Test empty New ID candidates separately. Count added
   body opens, zero on stable warm inputs and at most one per changed agent note. Change
   only an agent note, then remove it. Check fresh IDs, the line fallback, cold/warm
   equivalence and byte-identical output for a vault without agents.
7. **Speed.** Compare warm release builds before and after with
   `scripts/dev/bench_capture`, 20 runs, on `complete-caret`, `complete-plus`,
   `complete-colon`, `complete-slash`, `complete-bang`, `complete-star`, `complete-amp`,
   `complete-tilde`, `complete-tilde-closed`, `complete-tilde-from-closed`,
   `complete-wikilink-task` and `complete-wikilink-task-open-first`. Include
   representative Move and Pull-In dry runs and a plain draft with no added agent reads.
   Record p95, bytes and row counts in `docs/develop/capture-performance.md`. Check the
   <300 KB budget on opt-in Open-first payloads. A budget miss or p95 regression over
   20% blocks landing absent a new decision. Listing and statting 296 notes took about 1
   ms on apollo and the lists add an estimated 7 KB to an open reply. Only Mac
   measurements establish Mac acceptance.
8. If `bob-cli-1ax.1.3` or `bob-cli-1ax.1.7` is still open, add a `sase bead note` to it
   with the `agent_ids` contract and the commit.

Run `sase tool run check` and `just docs-check`.

### obsidian

Repository: bob-plugins.

1. **Twin.** Add one `task-agent-ids` twin fragment, byte-identical in `block-id-prompt`
   and `bob-navigation-hotkeys`, with a copy check like the other twins. It holds:
   - an index built when a picker opens, from `metadataCache` frontmatter under the
     configured `agents.folder` (default `agents/`)
   - `agentIdsForTask({ path, blockId, rawLine })`
   - the rank table and the matched range.

   Refresh on agent note metadata changes, renames and deletions while a picker is open.
   Invalidate cached terms and ranked rows too. A note Obsidian has not indexed yet
   falls back to the link on the line. Never throw into a picker.

2. **Matchers.** Use it in all ten searches:

   | Search                                                                        | Change                                                                                                                                                                                                                |
   | ----------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
   | `((` picker (including Pomodoro), and `((` in prose prompts (`api.taskLinks`) | Score IDs in both Open and Closed in `032` and the separate prose term cache and buckets in `132a` and `132`. Take the link out of the title field. Pass optional `agentId` and match range through to the prose band |
   | `[[note#^^`                                                                   | Match IDs too, and list a score of 4 to 6 first                                                                                                                                                                       |
   | Depends on, Blocks, Links to, Linked from                                     | Add the ID score to `dependencyStageTermTier`. Always build the title from the raw line when there is one, so open and closed notes agree                                                                             |
   | Local task list                                                               | Match IDs too                                                                                                                                                                                                         |
   | Send task (merge)                                                             | Read `agent_ids` from bob's reply. Order strong ID matches by tier ahead of title matches, preserving the exact block-ID shortcut                                                                                     |
   | Successor picker                                                              | Preserve `blockId` and `rawLine` through row normalization in `206a`, using the task preimage when supplied. Match IDs in `matchingRows` without changing offer keys or marks                                         |

3. **Row.** Draw the matched ID after the title: the robot shape of
   `--bob-task-link-agent-glyph`, then the ID in muted text with the picker's own
   highlight. Give it `flex: none` so the title truncates first. Each plugin carries its
   own copy of the rule, so it works with Bob Ledger Tools off. Check light, dark and a
   narrow pane.
4. **Tests.** Copy the vectors byte for byte and compare them with the bob-cli checkout
   as `prose_trigger_vectors.json` does. Table-test every search with a 400-character
   title, a logged run and a note that is open and then closed. Test Closed matches and
   counts where supported, and their exclusion in open-only searches. Change only agent
   metadata mid-query and verify the modal and prose band refresh. Keep the `((`
   performance test green.
5. **Docs.** Update `docs/block-id-prompt.md`, `docs/task-card.md`,
   `docs/task-relations.md` and `docs/send-task.md`. Link to bob's contract for the
   rules.

Run `npm test` and `npm run docs:check`, then `bob plugins sync`. Confirm in the real
vault, read-only, that `sase-281` finds `[[sase#^q-queue-4x-cap]]` in the `((` picker
and in Links to.

### mac_search

Repository: bob-mac-capture.

1. **Decode** `agent_ids` on `CaptureCompletionCandidate`, `CaptureGotoRow`,
   `CaptureMoveChoiceRow`, `TaskCompleteUnblocked` and `TaskCompleteStillBlocked` with
   `try?`, so a wrong type costs only the list.
2. **Match.** Add `AgentIDMatcher` in `CaptureCore` with the rank table, tested against
   bob's vectors. Compare scores 4 to 6 explicitly before the fuzzy total. For 1 to 3
   use the ordinary `FuzzyMatcher` score at weight 90 only after the ID rule matches,
   with highlights from that rule. Index IDs once per snapshot, independent of title
   length. Use it in the eight index types that hold a title field, so Link to Task,
   Task Link, Go To Tasks, Depends On, Blocks, Links To, Linked From, Active Task,
   Complete, Parent Task, Merge-in, project Move and Block ID Link all gain it. Also:
   - scoped Go To in `BlockIDPickerIndex.gotoPresentation`, on task rows only
   - the Move card and Pull-In offer filter, which today search by substring
   - Pull-In reason `((`, where bob already ranks the query. Show the match in
     `PullInTaskRowContent` and keep the band's own explicit scope toggle.

   The New ID picker names a new block and stays as it is.

3. **Order.** Apply the shared priority within the current scope. In Complete, put the
   strong ID matches ahead of Today without duplicating them. Check the rendered
   sections and `orderedRowIDs` as well as the sort, so Return acts on the first match.
   Keep Today first otherwise. Draft rows keep their tie order and a leading `^` in
   draft-aware filters still narrows to them. Never mix Open and Closed. Preserve exact
   block-ID pins in Block ID Link and scoped Go To. Test a title match in Today or the
   draft against an exact bead elsewhere, and the same searches without a strong ID
   match.
4. **Limit.** Raise the searchable prefix for task titles from 256 to 2,048 for older
   replies. Keep `FuzzyMatcher.maxFieldLength` at 256 by default for other fields,
   including Refs. Test both limits.
5. **Row.** When a row has `agent_ids`, take links to those agents out of the title and
   draw the label as its own view after it. At rest it looks as it does now and gives
   way to the title. On an ID match it shows the matched ID, highlighted, at a fixed
   width. The detail strip still shows the full title and the ID. If the robot mark has
   landed, follow "Working beside `bob-cli-1ax.1`".
6. **Tests.** Record a fixture from bob. Loop over every `CapturePickerSource` through
   an exhaustive switch, so a new picker cannot compile until someone decides how it
   searches agents. Cover the recording itself (725 rows, a 250-character title,
   `sase-281`), older bob without the list, a child bead, two tokens, and unchanged
   insertion. Test the separate Go To, Move, Pull-In offer and reason rows with no ID in
   `text`. Test both landing orders with and without a live mark, including a logged ID
   and a different current agent. Expect one matched ID and no duplicate robot.
7. **Speed.** Compare before and after with `Scripts/capture-perf-report` and the
   largest recorded replies. Check Mac p95 for first paint ≤100 ms, local filtering ≤16
   ms per key (ID and long word) and settled preview ≤150 ms. Apply the same regression
   gate as `core`.
8. **Docs.** Add the searched fields and agent IDs to `docs/task-pickers.md`,
   `docs/relationship-pickers.md` and `docs/wikilink-completion.md`, and `agent_ids` to
   `docs/protocol.md`.

Run `just portable-check`, `just docs-check`, and the scratch build and typecheck when
the Mac is awake. Run `Scripts/macos-ci-check` before landing and
`Scripts/macos-ci-check --landed` after each push, both through `/sase_monitor`. Inspect
renders of a long title, a short title, a selected row, light, dark and increased
contrast.

### closed_count

Repositories: bob-mac-capture, and bob-cli for the record.

Obsidian already counts closed matches on a miss. The app counts them only after the
first ⌘X, and Go To Tasks may not mention closed tasks at all.

1. In Go To Tasks, `((`, `~` and `~~`, wait for a nonempty Open filter to miss for 150
   ms on a settled snapshot. Skip draft-only queries and known empty Closed pools. If
   uncached, fetch the same unfiltered Closed pool as ⌘X once per session on a
   latest-wins background lane. Keep Linked From's editable-only restriction.
2. Add a cache-only path to `CaptureClosedTaskScopeState`. Its ordinary `request` and
   `apply` change scope. Cancel the delay on new input. Once started, a fetch can warm
   only the same session, source, draft, range and bob identity. Cancel on close. Count
   against the latest filter off the main actor, reusing the Closed index across misses.
   Publish only for a still-current Open miss.
3. Update only the message to `⌘X Show Closed · 1 match`, or the plain miss for zero. A
   failure keeps today's message and allows manual retry. Never change rows, selection
   or scope in the background. An explicit ⌘X uses the cached list or joins the
   in-flight fetch, keeping the typed ID and normal toggle behavior.
4. Test each picker for one match, none, failure, stale replies, typing on, a toggle
   during the fetch and one background fetch per session. Verify no work for open-only
   or draft-only misses. Measure repeated misses against the largest Closed pool under
   the 16 ms local filter budget. Update the scope notes in `docs/task-pickers.md`. Use
   the same Mac checks as `mac_search`.

> [!decision] record_agent_ids **I recommend yes.** It is off because Bryan did not ask
> for a record. Planners read the roster, and a redesign that drops the agent's name
> from titles would otherwise break this search again. Write the strand
> `decisions:task-search-finds-agent-ids` with `/sase_memory_write`, citing the landed
> commits. It claims that every task search matches agent IDs through `agent_ids` with
> one shared rank, that titles never carry that job, and that a matched ID is always
> visible. Its cost is a third copy of the rank, held together by vectors. It reopens if
> one engine ranks for all clients.

> [!decision] record_agent_ids = no Write no record. The contract in `docs/agents.md`
> and the tests carry the rule.

## Finishing

The land agent takes real bead IDs, read-only: the three in "The problem", a closed
task, a dropped run and a `for_bead`. It checks them with `bob capture-complete` and in
Obsidian, and in the app when the Mac is awake. It reports anything it could not check
as unverified.

This epic is sponsored by the Bob bead `bob-cli-1aq`. Before closing the epic, the land
agent records that bead's return:

```bash
sase bead return bob-cli-1aq -o done \
  -s '<what searching for a bead now does>' \
  -v '<open Link to Task, type sase-281, and see its task first>' \
  -e <commit SHA>
```

Then `bob-cli-1aq` is closed with a note that says what was verified.
