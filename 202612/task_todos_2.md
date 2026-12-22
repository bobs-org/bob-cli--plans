---
tier: epic
title: Show and guard unfinished TODOs in Bob tasks
goal: "A task that still has TODOs looks unfinished wherever Bryan sees it, every link
  to it says how many TODOs it has, and Bob asks before it adds the agent tag to it.

  "
decisions:
  marker_rule:
    ask: What should count as a TODO inside a task?
    choices:
      colon:
        "`TODO:`, `TODO(name):`, or a list item that says only `TODO`; prose about TODOs
        stays quiet"
      word:
        Any standalone uppercase `TODO`, as SASE does; this task would then count one
        itself
    default: colon
    why:
      Every real TODO in open tasks has the colon; a false match would warn for as long
      as the task lives
    answer: colon
  record_decision:
    ask: Record the TODO rule and the ask-but-never-block rule as a decision memory?
    default: false
    memory:
      - decisions
    answer: true
  glossary_term:
    ask: Add a glossary memory entry for Task TODO?
    default: false
    memory:
      - glossary
    answer: true
phases:
  - id: detector
    title: Find and count a task's TODOs in bob
    depends_on: []
    size: medium
    description:
      "detector: add the one Rust TODO detector, its shared vectors, card wording and
      contract page, and report each request's TODOs in bob agents requests."
  - id: gate
    title: Ask before capture arms a task with TODOs
    depends_on:
      - detector
    size: medium
    description:
      "gate: make bob capture refuse to newly arm a task that has TODOs until the
      preview digest is passed back, and report the same facts in dry runs."
  - id: task-writes
    title: Guard splits and explicit reopens in bob
    depends_on:
      - gate
    size: medium
    description:
      "task-writes: reuse the TODO report and confirmation for task split, task restore
      --reopen and the project task in projects reopen."
  - id: marks
    title: Highlight TODOs and count them on the task line
    depends_on:
      - detector
    size: medium
    description:
      "marks: port the detector to Bob Ledger Tools, paint TODO markers in Live Preview,
      Reading view and recipes, add the task-line count pill, and publish the taskTodos
      API."
  - id: links
    title: Show the TODO count on every task link
    depends_on:
      - marks
    size: medium
    description:
      "links: add a cross-note count store and paint the count pill on prose task links,
      Pomodoro ledger rows, relationship chips and Tasks query rows."
  - id: card
    title: Ask before Obsidian arms a task with TODOs
    depends_on:
      - marks
      - gate
    size: medium
    description:
      "card: add a reusable confirmation to Bob Navigation Hotkeys, guard Tags and
      Delegate inside the write, and keep refused Bob Mail drafts editable."
  - id: promote
    title: Warn when Obsidian turns tagged text into a task
    depends_on:
      - card
    size: medium
    description:
      "promote: ask once when a split, requirement carry or bullet promotion creates a
      live agent request."
  - id: reopen
    title: Warn on explicit Obsidian reopens
    depends_on:
      - promote
      - task-writes
      - links
    size: medium
    description:
      "reopen: guard local and linked reopen gestures and handle bob's archive and
      project reopen confirmations."
  - id: mac
    title: Ask before Mac Capture arms a task with TODOs
    depends_on:
      - gate
    size: medium
    description:
      "mac: show bob's agent_todo report as a preview banner and a confirm card, and
      resubmit once with its digest."
  - id: bridge
    title: Tell the agent about TODOs that were left in
    depends_on:
      - detector
    size: small
    description:
      "bridge: add the count and a request to address open TODOs to dispatched worker
      instructions and bound macro prompts."
  - id: accept
    title: Prove the whole flow and publish the guide
    depends_on:
      - reopen
      - mac
      - bridge
    size: medium
    description:
      "accept: run the end-to-end cases on a scratch vault, confirm what is deployed,
      publish the how-to guide, and write any approved memory records."
proposed_by: bbugyi200.apollo.kg--review
proposed_with: codex/gpt-6.3-astra
decided_by: reviewer
decided_via: tui
create_time: 2026-12-22 16:25:44
status: wip
---

- **PROMPT:**
  [prompts/202612/task_todos_2.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/task_todos_2.md)

# Plan: Show and guard unfinished TODOs in Bob tasks

This plan delivers the `^tasks-todos` task in `sase_bob.md`. It takes the marker, count
and confirmation pattern from SASE and applies it to Bob's four requirements.

- Bob must warn before the `#agent` tag is added to any task containing TODOs.
- A task containing a TODO is treated and rendered differently.
- A link to such a task shows how many TODOs it has.
- TODOs are highlighted.

It builds on `research:202612/task_todos/task_todos.md`, which compared four independent
reports. The differences are in [Changes from the research](#changes-from-the-research).
For the evidence, open the research sidecar with `sase repo open research -r "<why>"`
and use `sase artifact read research:202612/task_todos/task_todos.md "<why>"`.

## What Bryan will see

1. **In a task.** `TODO:` and `TODO(bryan):` get SASE's bold navy-on-gold marker, and
   the rest of that line turns warm italic. The task line ends with a `TODO 2` pill that
   stays visible when the task is folded.
2. **On a link to the task.** The same `TODO 2` pill follows the link.
3. **On an armed task.** If the line carries `#agent`, its own pill becomes `⚠ TODO 2`.
4. **When arming.** Bob asks first. Here is the Obsidian card.

```text
Arm #agent with 2 TODOs?
sase_bob.md · Add new `!!` capture syntax…

  TODO: good support for "took panel"
  TODO(bryan): pick the confirm copy

Arming keeps the TODOs in the task.

[ Keep untagged ]                          [ Arm anyway  y ]
```

Only a deliberate `y` or the **Arm anyway** button approves the card. Return never
approves. At the CLI, review the warning and rerun with the printed confirmation flag.
Canceling leaves the proposed edit unapplied.

TODOs are derived from the text every time. Nothing is stored in the vault, and TODOs
never change a task's lane, status, freshness, walk, or ability to close or dispatch.

## Shared contract

The `detector` phase publishes the selected rule, examples, display behavior and
confirmation policy in `docs/task-todos.md` in bob-cli. Every phase follows that page
and the byte-identical fixtures in `tests/fixtures/task_todos/` (`vectors.json` for
spans and counts, `card.json` for wording and `arming.json` for before/after cases).

### What is a marker

> [!decision] marker_rule = colon
>
> 1. **Header.** Uppercase `TODO`, an optional `(owner)`, then `:`. The owner is one or
>    more characters other than parentheses. The character before `TODO` must not be a
>    letter, digit, `_`, `#` or `@`, and the character after the colon must not be `:`.
> 2. **Stub row.** A requirement, note or checklist row whose whole text is `TODO` or
>    `TODO(owner)`, with at most one trailing `.`, `!`, `?` or `…`. Ignore the bullet,
>    checkbox, note stamp, inline fields and block ID when testing this.
>
> `TODO write the copy`, `TODOs`, `todo:`, `@TODO: x`, `#TODO:` and `TODO():` are not
> markers.

> [!decision] marker_rule = word
>
> A marker is uppercase `TODO` with an optional `(owner)` and optional `:`, with no
> letter, digit or `_` immediately before or after `TODO` and no `#` or `@` before it.
> The stub-row rule is then redundant and is not built. Only a header that ends in `:`
> warms the rest of its line. Change the affected vectors: this task's own notes now
> count 1, and `TODO write the copy` counts 1.

Test letters and digits by Unicode class in both languages, not with a regex `\w`.

### What text counts

Count markers in the task's live, authored text. Use `task_anatomy` for role and owner,
the requirement forest for effective state and the Markdown parent index for
continuations and excluded ancestors. A legacy tick meets only that requirement. Pending
descendants still count. Keep each subtask independent.

| Counts                                                               | Does not count                                                                              |
| -------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| The task's own title                                                 | A nested `#task` and everything under it; it has its own count                              |
| Open requirements at any depth, and their notes                      | Dropped `[-]` or carried `[>]` requirements, with everything under them                     |
| Notes, whether loose, under a requirement or in a drawer             | The drawer's own title                                                                      |
| Unchecked checklist rows                                             | Checked or cancelled checklist rows, with everything under them                             |
| Unmarked continuation lines of any row that counts                   | Logs, managed link lines, Gmail wires, and Bob's `⚠️ AGENT:` and `⚠️ **GMAIL ROUTE:**` rows |
| The payload of the task's one valid direct `sase` fence, as raw text | Any other code fence, including one nested inside the recipe                                |

Inside a line that counts, ignore inline code, `%%` comments (including multi-line
ones), HTML comments, struck text, whole wikilinks and Markdown links with their
aliases, embeds, URLs, and `[key:: value]` or `(key:: value)` fields. To mention a TODO
without counting it, put it in backticks.

A closed task counts 0. A `^prj` task counts only its own block, not the project note's
`## Notes` section.

Scan the payload of a valid direct `sase` block with the same marker boundaries and
inline exclusions, skipping nested code fences. Map hits back through structural
indentation to the raw source. Parse no SASE grammar
(`decisions:task-owned-sase-blocks`). Under the colon rule, test stubs only on eligible
list rows.

### When Bob asks

Use the same open-task and request-tag tests as `bob agents requests`. Include Blocked
tasks. Match the live tag on the task's own line (`agent_tags::line_tags`, filtering to
`AGENT_TAG`), including `#AGENT` and accepted punctuation. A child mention, code sample,
`#agents`, `#agent/x` or retired spelling alone cannot arm the task. Keep existing
tag-edit protections and refusals.

A deliberate Bob write **newly arms** an open, tagged task if its previous state was
absent, closed or untagged. Compare each target's original state with its final composed
block. Ask once per gesture if any newly armed task has a positive count. Show the total
number being armed, how many have TODOs, and each affected task's location, count and
excerpts. One approval covers that set only.

| Gesture                                                                                | TODO confirmation                                                              |
| -------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| New task, first tag, split, requirement carry or promotion that creates a live request | Ask for markers in the resulting task, including children and the final recipe |
| Explicitly reopen a tagged task, including restore with `--reopen`                     | Apply the same check, since this makes the request live again                  |
| Remove a tag, repeat it, change a recipe or add a TODO on an already open armed task   | None. Keep any independent recipe review                                       |
| Move or rename an open armed task, even if its ID changes                              | None. A move that also adds the tag still qualifies                            |
| End the gesture closed or untagged, or resolve the last TODO before arming             | None                                                                           |
| Raw typing, sync, imports, automatic recurrence or lifecycle repairs                   | No interruption. Show the warning pill and report live requests                |

Bind approval to the ordered newly armed targets, including the zero-count members of a
mixed batch. Include the operation, vault-relative destination, identity, authored title
and each marker's kind, full header and full body up to the next marker or line end. Use
a stable source or draft-item identity and occurrence for ID-less or newly minted
targets. Ignore physical line numbers, generated stamps and rolled metadata. Never
truncate to the display excerpt for comparison. Recompute before writing, even on the
path that originally found zero. A new marker or a same-count replacement needs fresh
review. A minute passing alone does not.

For command-line writes, `agent_todo` is an optional top-level report on preview and
confirmation errors, with `digest`, `total` (markers), `armed_count`, `title`,
`subtitle`, `consequence`, `confirm` and `tasks[]` for the affected subset. Each row
gives `path`, one-based `line`, nullable `block_id`, `title`, `count` and plain-text
`excerpts[]`. Mirror mail-close's 12-hex digest convention. With a warning and no
matching `-A, --agent-todos <DIGEST>`, exit 1 before applying any edits. Return
`agent_todo_confirmation_required` or `agent_todo_confirmation_mismatch` and the current
report using the command's existing error envelope. Preserve all prior hard refusals,
particularly signed-agent protections, on preview and commit.

### Names that already exist

`TODO` is also the Tasks plugin's status type for Ready, the Ready docs mention a
"visible TODO pool", and `bob prose` treats `TODO` and `TBD` as empty-section stubs.
This feature is none of those, and the contract page must say so.

## Governing decisions

- `decisions:task-block-anatomy`: one Rust classifier with shared vectors, a closed role
  set, display-only marks, and no rails or washes. This plan adds no role.
- `decisions:task-owned-sase-blocks` and `decisions:capture-edits-sase-blocks`: the
  recipe stays opaque, and `%o:agent` can arm a task and set its recipe in one write.
- `decisions:capture-tags-existing-tasks` and `decisions:task-card-tags-toggle-catalog`:
  existing refusals keep their order and win over the new question.
- `decisions:task-reqs-are-met-with-their-task` and
  `decisions:drawers-keep-their-names`: they settle which requirement rows count and why
  a drawer title does not.
- `decisions:requirements-carry-their-birth-minute` and
  `decisions:task-lines-carry-birth-and-close-minutes` keep stamps out of semantic text.
- `decisions:task-deps-are-depends-on-links` keeps the managed dependency line
  authoritative.
- `decisions:capture-percent-o-tags-tasks`, `decisions:task-tags-expand-unique-matches`
  and `decisions:capture-clip-is-line-owned` govern tag resolution and clipboard
  placement. Grammar 53 retired the old request modes
  (`docs/reference/compatibility.md`).
- `decisions:bob-owns-recurring-occurrence-spawn` and
  `decisions:project-cancel-takes-its-work` preserve automatic spawns and cascade
  restores.
- `decisions:answering-advances-the-walk` leaves canceled gestures in place.
- `decisions:machine-owns-agent-request`: the requests envelope stays at schema 3.
- `decisions:mac-capture-is-a-thin-client`: the Mac shows only what bob reports.
- `decisions:capture-keystrokes-have-latency-budgets`: the `gate` phase states its lane
  cost and benches it.
- `decisions:q-and-ctrl-bracket-mirror-esc`: the card closes on Esc, `q` and Ctrl+[.
- `decisions:task-status-is-derived` as amended by `decisions:task-lanes-are-sticky`
  keeps TODOs out of status and lane decisions.
- `decisions:mac-bob-comes-from-ci-builds` governs Mac CLI deployment checks.
- `decisions:bob-cli-releases-ride-a-daily-train`: mark the contract break with `!`, and
  never edit versions or `CHANGELOG.md`.

## Changes from the research

| Report said                                                                         | This plan does                             | Why                                                                                                                                      |
| ----------------------------------------------------------------------------------- | ------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------- |
| Hold unattended writes, such as a recurring spawn, that would arm a task with TODOs | Leave them alone                           | Stalling a recurring task over a TODO is a worse surprise than the TODO. The pill, the requests report and the prompt line still show it |
| Add a TODO count to the sase-bob launch gate                                        | Leave it out                               | Approved launches show no gate, and gates are built from ledger rows, which would need a new field                                       |
| Verify that sase-bob accepts unknown request keys                                   | Done                                       | `models.py` keeps unknown fields in `raw`, so the new keys are safe to land first                                                        |
| Prompt `[y/N]` on a terminal                                                        | Refuse and print the exact confirm command | That is what the mail-close gate does; it has no terminal prompt                                                                         |
| `capture_flag_guard.rs` does not exist                                              | Register the new flag there too            | It exists, and an unregistered long flag is refused before clap runs                                                                     |
| Capture has an Obsidian panel                                                       | Cover Bob Mail's task dialog instead       | It is the plugin surface that runs `bob capture` with free text                                                                          |
| Leave relationship chips for later                                                  | Include them in `links`                    | A Depends-On or LINKS entry is a task link too, and the request covers task links                                                        |
| Warm a multi-line item's continuation lines                                         | Warm only the marker's own line            | It is simpler, and the marker already draws the eye                                                                                      |

Hand-typed and synced tags can only show the warning after the edit. Bob's own explicit
reopen commands can ask first. The Capture `@route+id!` toggle changes a Pomodoro link,
so it is not a reopen test.

## Phase: detector (bob-cli)

1. Add `src/native/task_todos.rs`, a pure module with no filesystem or clock. It takes
   note text and the task settings, composes `note_tasks::scan`, `task_reqs` and
   `task_anatomy::anatomy_for_note`, and returns one record per task: line, block ID,
   count, and ordered items. Each item has its kind (`title`, `req`, `note`, `checklist`
   or `sase-block`; a continuation line takes its row's kind), one-based line, header
   span and body span as half-open UTF-8 byte ranges in the raw line, and a plain-text
   excerpt of at most 120 characters. End bodies at the next header or end of line and
   paint only unmasked text. Keep display spans for closed owners separately from live
   items so faded markers yield count 0 and an empty `todos[]`. Reuse the note's scan,
   lines, requirements and anatomy when available. With no `TODO`, skip marker work and
   treat all known tasks as zero.
2. Add `tests/fixtures/task_todos/vectors.json` in the style of the `task_anatomy`
   vectors, with stable IDs. Cover both marker forms for the approved rule, the scope
   table, a legacy tick with a pending descendant, fenced recipe examples and the
   `^tasks-todos` wording (0 for colon, 1 for word). Include `-  TODO: x` with two
   spaces, a stamped note, two markers on one line, a nested task (parent 0, child 1), a
   closed task, Unicode neighbors, CRLF, an unclosed fence, duplicate or invalid recipes
   (0), and a marker beyond 80 KB. No size cutoff may skip it.
3. In `src/native/agents/requests.rs`, reuse `NoteView` to compute TODOs once per note.
   Add `todo_count` and `todos[]` (`line`, `kind`, `header`, `text`) to every request
   record, including targeted reads of untagged or closed tasks. Test both list and
   targeted JSON. Show the count beside the task in human output. The fields are
   additive, so the schema stays at 3. The task's `digest`, `intent_digest` and the
   recipe `revision` must not change.
4. Add the shared card wording as a pure function in the same module: `title`,
   `subtitle` and `consequence` for one task, for several, and for a batch where only
   some have TODOs. Pin it in `tests/fixtures/task_todos/card.json`. The `gate` and
   `card` phases both build on it. For a tagged reopen, use **Keep closed** and **Reopen
   anyway**. For a split or promotion name that operation explicitly. Pin the arming
   table in `arming.json`, including case, punctuation, protected text, Blocked, an
   already armed task alongside a new one, and equal tag totals across different tasks.
5. Register `docs/task-todos.md` in `docs/_meta/contracts.yml` and the `mkdocs.yml`
   `llmstxt` list beside `task-anatomy.md`. Run `just docs-gen` for the navigation and
   README table. Update `docs/agents.md` and the requests rows in
   `docs/reference/json-outputs.md`, which still label the current envelopes schema 2.

Done when the vectors pass in Rust, existing request digests are unchanged in tests, and
`just check` and `just docs-check` pass.

## Phase: gate (bob-cli)

1. Build a reusable Rust report and digest from the shared contract. Follow
   `src/native/capture/mail_close.rs` for error handling and rendering. Keep the report
   independent of capture arguments so other commands can use it.
2. Use the final staged Markdown in `capture_finish` (`batch.text_files`,
   `original_target` and `updated_target`), after all items and post-passes. Skip
   detection if no final file contains both `TODO` and an ASCII case-insensitive
   `#agent`. Once triggered, include originals and moves from other staged notes. Reuse
   `pair_task_lines` within a note and carry the planner's project, transfer and inbox
   move mappings through to the check (see `TaskBlockTracker` in
   `capture/task_blocks.rs`). IDs are note-local and can change. Never infer a move from
   a shared title or ID alone, or an arming from summed `FamilyTagCounts`. Distinguish
   an automatic recurring spawn from an explicitly armed new task.
3. Keep the existing order of mail-close, signed-agent refusal, then TODOs. Include both
   reports and both flags on a combined dry run after all hard checks pass. For live
   refusals, show the current warning before offering its flag. The first mail-only
   refusal offers only `--mail-close`. When the TODO warning follows, include the
   validated mail digest alongside `--agent-todos` so the next run can succeed. Never
   supply an unseen approval or let one digest stand in for the other.
4. Share `confirmation_command` and shell quoting. Ensure the printed retry targets the
   original vault (`--bob-dir`), preserves the draft, choices and safety checks such as
   `--expect-clip-sha256`, and omits `--dry-run`. Test the printed command against a
   scratch vault with quotes in the draft. Put the warning and count on the first human
   error line since Bob Mail displays only that line.
5. Wire `-A, --agent-todos` through `capture/cli.rs`, `CaptureRequest`, both the long
   option and `short_values` in `capture_flag_guard.rs`, `completion/kinds.rs`,
   `capture/output.rs` (single and bulk) and help tests. Update `docs/capture.md`,
   `docs/reference/json-capture.md` and the contract. Run `just docs-gen`. Commit as
   `feat(capture)!`. The capture syntax and grammar revision stay unchanged.

Test the shared vectors, a new task via `%o:agent` or literal `#AGENT`, an expanded tag,
`@route+id %o:agent` on stored notes, arming with a recipe, a marker from `%c` or a
later batch item, moving with an ID collision, mixed batches, automatic recurrence, and
mail-close plus TODOs. Check hard refusals, no partial writes, confirmation across a
minute boundary, and a changed marker beyond character 120 with the same count. Pin the
clock for byte comparisons with ordinary writes.

Run `scripts/dev/bench_capture` before and after. Also measure a dry run that actually
hits the guard. Work scales with affected note text, with no vault scan or added
parse/completion work. Report p95 and payload sizes. A budget miss or regression over
20% blocks landing under `decisions:capture-keystrokes-have-latency-budgets`.

## Phase: task-writes (bob-cli)

1. A bullet such as `- TODO: choose a host #agent` keeps its tag in `task_split/plan.rs`
   when it becomes a task. Check the new tasks in the settled split plan, including
   promoted requirements. Also check the explicitly reopened roots in
   `task_move/restore.rs` with `task_move/command.rs`, and the selected `^prj` in
   `projects/gesture.rs` with `projects/sync_engine.rs`. Leave ordinary moves, closed
   restores, incidental project cascade repairs and background sync alone.
2. Reuse the shared `agent_todo` report, codes and `-A, --agent-todos` on
   `bob task split`, `bob task restore --reopen` and `bob projects reopen`. Build
   retries from the actual command and its selectors. Check dry runs and every live
   replan after hard refusals and before applying the staged writes. Preserve lock,
   sync, stale-input and signed-agent checks. Keep the confirmation at the command
   boundary so unrelated callers of shared write machinery never get a prompt.
3. Cover tagged and untagged splits, moved children, same-title tasks in different
   files, restored IDs that change, tagged project roots, replan drift and quiet
   negative cases. Assert no gesture edits or commit on refusal and the usual bytes on
   approval. Update help, completions, the split, archive and project contracts, and
   `docs/reference/json-outputs.md`. Run `just docs-gen` and mark the break with `!`.

## Phase: marks (bob-plugins)

1. Port the detector to Bob Ledger Tools as a pure fragment on top of
   `taskAnatomyForest`. Copy the detector and arming fixtures byte for byte and add the
   same vector and fixture-copy tests that `task_anatomy` has. Convert raw UTF-8 spans
   to editor UTF-16 positions once per line. Verify the highlighted substrings and jump
   targets with emoji, accented text, CRLF and dedented recipe payloads.
2. Paint markers with `Decoration.mark`, never a replacing decoration, so the caret, Vim
   motions, selection, search and copy stay native. Selection must win over the marker's
   color. Markers in a closed task are drawn faded and not counted. Reading view gets
   the same classes. Map through source positions. Never regex the flattened rendered
   text, which has lost Markdown exclusions, indentation and ownership.
3. Colors come from custom properties with a theme hook first: `--bob-todo-ink` (default
   `#00005f`) and `--bob-todo-bg` (default `#ffd700`). Adding a marker must not change
   line height or shift text. Forced colors keep a visible outline.
4. Add the task-line pill where the title ends, before the agent chip and trailing
   metadata. It always includes the word: `TODO 1`, not `1`. An armed line shows
   `⚠ TODO 1` with a warning outline. A click unfolds the task and moves the cursor to
   its first marker. The tooltip lists up to three excerpts, then `+N more`.
5. Paint the same marker inside the task's `sase` recipe in Bob SASE, both on the card
   and while editing. Without this, a recipe TODO would be counted but not lit. Bob SASE
   asks the Ledger Tools API and paints nothing when it is missing.
6. Publish `api.taskTodos` v1: `scan(text)` returning the per-task records, and
   `version`. A failed scan returns `null`, distinct from a successful zero. Never
   throw. Document the shape, offset units and empty results in
   `docs/develop/plugin-apis.md`.
7. Add the command **Toggle task TODO marks**, on by default, in the same form as the
   other mark toggles. It controls marker and pill rendering, including recipe and link
   marks, independently of scans and confirmations.
8. Add a plugin page for the marks and link it to the bob-cli contract.

Limit local marker work on notes without `TODO` to one text check per document version.
Links can still point to another note that has TODOs. Extend
`scripts/test-editor-update-cpu-performance.cjs` to cover the local fast path.

## Phase: links (bob-plugins)

1. Add a count store to Bob Ledger Tools. For a target note it answers from, in order:
   the live editor text, then a cached result for the file's current revision and
   settings, then unknown. On a miss schedule one shared `cachedRead` per visible target
   file outside rendering. Drop late results by generation. Cache counts, including
   verified zeros, and excerpts in a bounded cache. Invalidate on live edits, editor
   close, settings changes, rename and delete. Use the text delivered by `metadataCache`
   `changed` without displacing newer unsaved edits. Notify and repaint visible
   consumers on changes, including the last TODO disappearing.
2. Extend `api.taskTodos` with `countFor(path, { blockId, line })`, returning a number
   or `null` for unknown, and `onChange`. Document both in
   `docs/develop/plugin-apis.md`. Resolve by unique block ID using the current note,
   never a stale line fallback for a missing or duplicate ID. For ID-less query rows
   verify the source line still identifies the task. Reuse the link resolver and
   eligibility rules in `docs/task-link-marks.md` independently of the ring and
   agent-mark toggles.
3. Paint the pill after the link on:
   - prose task links that qualify for a status ring;
   - Pomodoro ledger Task Link rows, which still get no ring;
   - managed task links (Depends On, BLOCKS, MOVED, LINKS, LINKED FROM and any legacy
     Sub-projects link resolving to a task), inside the owning renderer. Preserve raw
     source on reveal and avoid duplicate decoration.
   - rendered views, popovers and embeds that contain those links;
   - Tasks query rows, which show the task-line pill because their children are not
     visible there.
4. The order after a link is: agent robot, TODO pill, off-clock chip.
5. Closed, unresolved, ambiguous, zero and unknown targets show nothing. An embed itself
   gets no link pill. Its rendered contents still get their own marks.
6. The link tooltip may show excerpts, but the accessible label gives only the count, so
   a note's text is not read out on an unrelated page.
7. Update `docs/task-link-marks.md` in bob-cli and the plugin page.

Test an unsaved child-only edit, editor close, rename, duplicate ID, aliased, Markdown
and same-note links, and a stale read completing after a newer edit. Check one read per
target revision and no scans per link. Hold the 1,000-line, 2,000-link budgets in
`scripts/test-ledger-tools-task-link-agent-marks-performance.cjs`.

## Phase: card (bob-plugins)

1. Add one modal to Bob Navigation Hotkeys modeled on `MailCloseCardModal`. Only `y` or
   an explicit click on the affirmative button confirms. Focus the safe choice. Enter,
   Esc, `q`, Ctrl+[, outside click and other keys leave the edit unapplied. Ignore
   repeats, composition and the opening chord until released. Return to the draft on
   cancellation. Test the wording against the copied `card.json`.
2. Expose the shared preflight and card through a versioned Navigation Hotkeys API
   following `api.mailCloseGuard`. Document it in `docs/develop/plugin-apis.md`. Accept
   the planned before/after text and target identities or a CLI report. Use Ledger
   Tools' `api.taskTodos.scan` on complete notes once per version. Pin eligibility
   against `arming.json`, including the mixed-case live tag. If unavailable, check the
   affected final block for standalone uppercase `TODO` and warn of possible TODOs with
   no invented count. Keep plurals and identifiers quiet. A failed read goes through the
   existing stale-task path.
3. **Tags.** Summarize only actionable new arms in the footer. At
   `applyTaskCardTagsStagePlan`, resolve the final grouped edits against current
   documents before writing any note. One TODO approval replaces the extra Enter for a
   batch. Without a TODO warning keep the normal batch confirmation. Preserve skipped
   edits, `#hide` warnings, undo grouping and review behavior.
4. **Delegate.** Show the current count in the banner. In
   `commitTaskCardDelegateSelection`, check the allowed preset's `plan.updated` against
   its source, including any added or removed recipe markers. On a newly armed task with
   TODOs, fold any required recipe Before and After into the card. Otherwise retain the
   existing recipe review, including on an already armed task. Preserve bound-task
   refusals, the owning machine and the full-note stale check.
5. Recheck synchronously against the exact proposed bytes in the editor transaction or
   `vault.process` callback, including targets which had zero markers at preflight.
   Compare per-note evidence from the batch approval. On drift skip that note through
   the existing stale path and report any partial result honestly. A canceled card
   performs no writes, routing, or review advancement.
6. Test Bob Mail's **Task from this email** through `mailCaptureTask`. Its plain capture
   refusal must explain the TODO warning on the first line and leave the draft open and
   editable. Update `docs/task-card.md`.

Test single and mixed targets, removing or repeating the tag, recipe switches with and
without arming, missing API, a first TODO arriving after preflight, and a child edited
while the card is open. Extend `scripts/obsidian-task-card-delegate-e2e.cjs`.

## Phase: promote (bob-plugins)

1. Check the resulting task blocks when Bob creates a task from authored text that
   already contains `#agent`. Use the shared Navigation Hotkeys card and fresh-text
   recheck before either same-note or cross-note writes in `653-plugin-task-split.js`
   and `656-task-split-persist.js`. Guard requirement carry as well as ordinary split.
2. For a multi-carry in Task Status Cycler's `198d-req-close-apply.js`, preflight the
   planned carries together before the first `api.taskSplit.carryReq` write. Pass
   approval down and verify each result against its planned target. Canceling skips the
   proposed carry writes. Preserve the existing post-close boundary and leave the
   initiating task closed.
3. Check task conversions in Task Status Cycler (`getPromoteLineToObsidianTaskRewrite`,
   `plannedObsidianTaskContents`) and project promotion in Navigation Hotkeys
   (`111-project-seed-reqs.js`). Ask at the gesture boundary before committing any newly
   armed task. Keep synchronous editor transforms pure and recheck their inputs after
   awaiting the card. Audit other plugin task creators with the same rule. Keep tasks
   that merely change location quiet.
4. Test an existing tag promoted from a bullet, a TODO only in its children, mixed
   counted selections, multi-carry, changing text during confirmation, an already armed
   subtask moving intact and a demotion. For a missing card API on a risky write give a
   visible warning and a way to retry. Document the affected gestures.

## Phase: reopen (bob-plugins)

1. For an explicit Bob reopen of an existing tagged task, evaluate the resulting open
   block. A closed task's displayed count is always zero. Use the shared card and stale
   recheck for Task Status Cycler status cycles and completion gestures, including
   counts, linked and transcluded targets. Start at `150-plugin-commands.js`,
   `160-plugin-completion.js` and `180-plugin-editor-edits.js`. Keep normal close,
   status changes between open lanes, undo and automatic repairs quiet.
2. For archived and project roots use bob's confirmation report at the existing
   subprocess boundaries (`162-plugin-completion-restore.js` and Ledger Tools'
   `177-plugin-project-lifecycle-api.js`). Display it once and pass the digest only
   after approval. Ask locally only for locally planned writes. On mismatch require new
   approval. Never fall through to an unguarded local rewrite.
3. Test cancellation, a changed child, signed-agent refusal, an ID renamed during
   restore and an untagged project with automatic cascade restores. Preserve existing
   reopen side effects only on success. Update the plugin docs.

## Phase: mac (bob-mac-capture)

1. In `CaptureModels.swift`, decode the optional batch-level `agent_todo` report on
   success and failure. An older bob omits it. A warning code without a usable report
   keeps the draft and shows the error.
2. While previewing, show a quiet banner with bob's `title`.
3. On `agent_todo_confirmation_required`, show a card in the style of
   `CaptureMailCloseCard`, with bob's text unchanged. A deliberate `Y` or click
   resubmits once with `--agent-todos <digest>` through `BobProcessClient`. Return only
   hints at `Y`. No Return modifier approves TODOs. Ignore key repeats. Esc, `q` and
   Ctrl+[ keep the draft.
4. On a mismatch, show the new report and ask again. Never resubmit by itself.
5. If a capture needs both the mail-close and the TODO confirmation, keep the first
   digest when the second card opens, so both are sent together.
6. Keep the original submit context in `CapturePanelModel`, including open, copy,
   pull-in, inbox answers, clipboard guard and other choices. Invalidate approvals on
   edits or cancellation. Never use a preview digest as consent.
7. Update `docs/capture-previews.md` and `docs/protocol.md`.

Test optional decoding, Return beating the preview, cancellation, stale responses,
changed clipboard, repeated keys, combined confirmations and exact retry arguments. Add
no subprocess per keystroke. Use `Scripts/capture-perf-report` before and after for the
warm Mac edit-to-settled-preview p95 (≤150 ms). Apply the budget and 20% regression
rule. Follow the repository's `AGENTS.md` for compilation, portable and scratch Mac
checks. Run `just docs-check`, then `Scripts/macos-ci-check` before landing and
`Scripts/macos-ci-check --landed` after every push, both CI checks through
`/sase_monitor`.

## Phase: bridge (sase-bob)

Open `gh:bobs-org/sase-bob` with `/sase_repo`.

1. Read `todo_count` from `AgentRequest` in `src/bob_sase/models.py`. Accept only a
   nonnegative integer. Missing or invalid optional data gives 0 without changing
   dispatch or the required bob version.
2. For a positive count, use one shared formatter for the worker instruction
   `This task still has 2 TODOs. Treat each as an open question, and say how you resolved it in your return.`
   Use the singular for one.
3. The dispatch path builds worker descriptions in `draft.py::_bead_draft`. Include the
   line in worker rules for both section-based and legacy quoted descriptions, including
   redos. Also cover `prompt.py::render_prompt_part` for bound `#bob` launches with a
   return contract. Leave unbound fallback prompts alone. Never interpolate vault text
   into instructions, modify quoted task or recipe bytes, or change ledger, launch
   gates, eligibility or request digests.
4. Update `docs/bob-contracts.md` and `docs/dispatch.md`. Test both worker paths with
   zero, one, several, malformed and missing counts, and prove that a marker containing
   macro syntax stays quoted in task data. Run the repository's guarded check via
   `sase tool run check`.

## Phase: accept

1. Use an isolated scratch vault and test profile with dispatch and sync disabled. Never
   run mutation cases against the live vault. Use a minimal fixture matching the
   `^tasks-todos` wording to prove 0 under the colon rule or 1 under the word rule. For
   interaction tests use an unbound task with no initial TODOs. The real task has an
   agent link that disables Delegate. Enable `agent_card.delegate` in the test profile
   and provide an allowed preview as in the Delegate e2e.
2. Reset the fixture for each path. Add `TODO: x` in a child and check highlighting and
   `TODO 1` on the folded task, cross-note link, managed chip and ledger row. Verify all
   of the following.
   - Capture refuses `@route+id %o:agent` until confirmed. Compare the approved bytes
     with the ordinary edit at the same clock. Use isolated human-mode test fixtures and
     separately prove that signed-agent refusal still wins.
   - Tags, Delegate, promotion and explicit reopen each ask once. Enter never approves.
     A changed marker invalidates approval. A repeated tag stays quiet.
   - Mac Capture keeps the draft on cancel and submits once per approval. Verify a
     hand-typed tag shows `⚠ TODO 1`, `bob agents requests` reports 1, and a fixture
     worker description mentions the count without dispatching anything.
   - Resolve the last marker. All pills disappear, including on unsaved edits.
3. Check the marker, both pills and the card in light, dark and forced-colors modes.
   Attach screenshots from the scratch fixture and verify accessible labels.
4. Confirm the deployed versions of `bob` on athena, apollo and the Mac, the synced
   plugins, the installed Mac app and the sase-bob checkout on athena and apollo. Report
   anything not yet updated and the command that updates it. Do not force a plugin sync.
5. Write the new `docs/guides/finish-a-task-before-an-agent.md` in bob-cli using
   `docs/_templates/how-to.md` and the applicable surface tags. Show how to mark an open
   point, jump back from the pill and respond to a warning. Add the guide to
   `docs/guides/index.md` and `mkdocs.yml`. Run `just docs-gen` and verify the contract
   link in `docs/README.md`. This guide is the phase's expected commit.
6. Write only the memory that was approved, through `/sase_memory_write`.

> [!decision] record_decision
>
> Add one decision strand saying what counts as a task TODO, and that TODOs make Bob ask
> but never block, hold or change a task. Include the rejected alternatives: a stored
> count, a `#todo` tag, a Blocked lane, and a hard refusal.

> [!decision] glossary_term
>
> Add a `task-todo` glossary strand that defines the marker, what counts, and the three
> unrelated uses of the word.

## Rules for every phase

- Each phase lands on its own in one repository. The exception is `links`, which also
  updates one bob-cli page.
- Open linked and external repositories through `/sase_repo` and read their `AGENTS.md`
  when present. For bob-plugins, run `npm ci`, edit source fragments and manifests, then
  run `npm run build`, `npm test`, `npm run docs:check` and `bob plugins sync`. Follow
  the repository's instructions if sync refuses.
- Read `docs.md` and, for flag changes, `cli_rules.md` through `/sase_memory_read`.
- For bob-cli, run `just check` and `just docs-check`. Hand long runs to
  `/sase_monitor`.
- If the contract turns out to be wrong, fix `docs/task-todos.md` and the shared vectors
  first, then every copy. Never let one surface differ.

## Out of scope

- `TBD` and `FIXME`, a TODO dashboard or walk, and any warning when closing a task.
- TODO highlighting outside tasks.
- Painting markers in the Mac draft editor, which would need new parse spans.
- Changes to dispatch policy, eligibility or launch confirmation.

## Risks

- **False alarms.** These would teach Bryan to press `y` without reading. The colon rule
  and the masking table are the defense, and the vectors pin both.
- **A wrong zero on a link.** A stale count is worse than none, so unknown always shows
  nothing.
- **Client lag.** Between landing `gate` and `mac`, Mac Capture can only show the
  refusal text. The user can still remove the TODO, drop the tag or run the printed
  command. Land `mac` soon after.
- **Rollback.** The marks have a toggle. Revert dependent client and command changes
  before removing their shared guard. No vault migration is needed.
