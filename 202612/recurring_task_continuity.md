---
tier: epic
title:
  "Recurring tasks that keep their recipe: Bob writes the next occurrence, the steps
  travel, last time is one hop away"
goal: "Every managed close of a recurring task (Obsidian Ctrl+Enter and the walk,
  Pomodoro and link-based closes, capture `!`, Mac Capture, relation complete labels,
  and the Task Card) goes through one Bob recurrence planner. In one write with one
  undo, it closes the occurrence and writes the next one, with Tasks' date math and
  Tasks syntax on disk. It moves the recipe (reqs, named drawers, open subtasks) forward
  and keeps the record (notes, logs, wires, relations) on the closed row. Where the
  chain scope applies, it links the new occurrence back with `recurred from`. No close
  path ends a series or loses its steps silently. Cancel becomes an honest Skip or Stop.
  The Task Card gains a Repeat stage.

  "
decisions:
  recipe_handling:
    ask: How should a recurring task's recipe reach the next occurrence?
    choices:
      move_roles:
        Reqs, named drawers except Notes, and open subtasks move; the closed row keeps a
        lean record
      copy_roles:
        The same rows are copied; every closed row keeps a full copy (~20,000 more done/
        lines a year)
      pinned_drawer:
        Only reqs and one `**Pinned**` drawer move; every other drawer stays with the
        record
    default: move_roles
    why:
      The classifier already knows the recipe rows; moving keeps done/ a record of what
      happened
    answer: move_roles
  chain_scope:
    ask:
      Which new occurrences should link back with `recurred from` (the shipped
      `recur.auto_link` default)?
    choices:
      smart:
        Non-checklist always; PRE/POST rows only when the closed row left a record or
        has an authored ID
      all:
        Every spawn links; about 4,300 IDs and link rows a year, mostly to bare
        checklist lines
      non_checklist:
        Non-checklist tasks only; a checklist day that left a note is never linked
      no_chain: No links at all; the recipe still travels
    default: smart
    why: Links the chores worth reading without minting an ID on every bare daily chore
    answer: smart
  chain_label:
    ask: What should the chain relation say?
    choices:
      recurred_from: "`recurred from`, shown inverse `recurred to`"
      last_time: "`last time`, shown inverse `next time`"
    default: recurred_from
    why: Matches the two-word relation style; `previous` and `repeats` read ambiguously
    answer: recurred_from
  memory_decision_record:
    ask:
      Add a decision record that Bob owns the recurring spawn, superseding the walk
      record's cancel clause in part?
    memory:
      - decisions
    default: false
    answer: true
  memory_glossary_terms:
    ask:
      Add glossary terms for the recurring vocabulary (recipe, record, occurrence
      chain)?
    memory:
      - glossary
    default: false
    answer: true
phases:
  - id: rule_engine
    title: A pure recurrence rule engine pinned to Tasks 8.7.0 by golden vectors
    depends_on: []
    size: medium
    description: "rule_engine: add src/native/task_recur/ with rule parsing for Tasks'
      English grammar, next-date math (due > scheduled > start, offsets kept, `when
      done` from the gesture day), upcoming runs, plain-English labels, and Bob's
      shorthand. Pin it with tests/fixtures/task_recur/rule_vectors.json generated from
      Tasks 8.7.0's own Recurrence. Unparseable and undated rules refuse by name.

      "
  - id: chain_primitives
    title: The `recurred from` relation pair and occurrence-dated, archive-aware IDs
    depends_on: []
    size: small
    description: "chain_primitives: add the `recurred from`/`recurred to` named inverse
      pair with vectors and docs, reserve it from suggestions and effect config, extract
      one note+done/ used-ID collector, add mint_occurrence_block_id, and route every
      mint onto an existing recurring line through it.

      "
  - id: spawn_planner
    title: The recurring close planner, where the recipe travels and the record stays
    depends_on:
      - rule_engine
      - chain_primitives
    size: medium
    description: "spawn_planner: add a pure plan_recurring_close for Done over
      task_block_layout and task_anatomy. It routes child rows by role, applies the
      spawn line rules, places the spawn above, mints dated IDs, and writes the chain
      LINKS line and its LINKED FROM mirror in reconcile's canonical form per
      `recur.auto_link`. Pin it with spawn vectors that bob-plugins copies.

      "
  - id: lifecycle_planner
    title: Skip, Stop, and the pristine reopen reversal in the same planner
    depends_on:
      - spawn_planner
    size: medium
    description: "lifecycle_planner: add the Skip (cancel plus spawn) and Stop (cancel
      plus series-ended log, no spawn) close kinds and plan_reopen_reversal. The
      reversal removes a pristine spawn and returns its recipe in one write, and leaves
      an edited spawn alone. Extend the vectors.

      "
  - id: rust_surfaces
    title:
      Capture `!`, Pomodoro `x`, and relation complete labels spawn through the planner
    depends_on:
      - lifecycle_planner
    size: medium
    description: "rust_surfaces: route capture `!` and the completable picker, Pomodoro
      `x`/`=x` linked roots, and relation complete labels through the planner. Leave
      recurring descendants open under both tree policies. Refuse merges into a
      recurring task's reqs (A8) and correct every recurring refusal's copy. Contract
      changes are `!`; no Mac Swift work.

      "
  - id: recurring_lints
    title: Recurring lints and tidy stripping of leaked per-occurrence fields
    depends_on:
      - spawn_planner
    size: small
    description: "recurring_lints: add the recurring_invalid_rule,
      recurring_stale_fields, and report-only recurring_recipe_stranded freshness
      warnings, teach bob task tidy to strip leaked fresh/keeps/unblocked/created_at
      from open recurring rows, and document all of them.

      "
  - id: js_twin
    title: ledger-tools api.taskRecur v1, a byte-for-byte JS twin on the shared vectors
    depends_on:
      - lifecycle_planner
    size: medium
    description: "js_twin: twin the rule engine, shorthand, labels, ID mint, and
      spawn/lifecycle planners in bob-ledger-tools. Expose them as api.taskRecur v1 with
      archive-ID and config readers, add vectors and copy-check tests, add the inverse
      pair to both JS inverse tables, and keep the reserved label out of suggestion
      rows.

      "
  - id: close_transaction
    title: One-write, one-undo recurring Done in the active editor
    depends_on:
      - js_twin
    size: medium
    description: "close_transaction: add api.taskRecur.commitClose, which composes the
      plan, closed_at, and settle into one CM6 transaction (or a preimage-checked
      vault.process). Switch every active-editor managed Done on recurring rows away
      from the Tasks command, and add the close notice, the per-gesture guard, and the
      reopen reversal.

      "
  - id: linked_closes
    title: Link-based, transcluded, Pomodoro, and counted closes never end a series
    depends_on:
      - close_transaction
    size: medium
    description: "linked_closes: route every rewriteTaskLineForLocalFallback caller and
      the counted-range and command-missing fallbacks through commitClose for recurring
      targets, refuse recurring lines in the local writers, refuse cycling a recurring
      row to `-`, and unlock or correct the successor offer-close.

      "
  - id: honest_cancel
    title: Task Card Skip and Stop and honest recurring copy across navigation hotkeys
    depends_on:
      - close_transaction
    size: medium
    description: 'honest_cancel: add the Task Card `x` two-mode stage (Skip this
      occurrence or Stop repeating). Replace every "cancelled with Obsidian Tasks"
      message, route relation complete effects through commitClose, keep batch and roll
      paths refusing honestly, and update the RECURRING walk notice.

      '
  - id: chain_display
    title: Date-anchored chain chips, traveling-drawer marks, and the recurrence header
    depends_on:
      - js_twin
    size: medium
    description: "chain_display: render `↗ recurred from [✓ Dec 1]` and `↙ recurred to
      [? Jan 1]` chips with hover detail and archive-safe jumps. Add the repeat notch on
      traveling drawers and the muted `once` pill, and replace the Task Card recurrence
      line with `↻ <rule> · next <date> · last ✓ <date>`.

      "
  - id: repeat_stage
    title: Task Card `r` Repeat stage with live preview and skip missed runs
    depends_on:
      - honest_cancel
    size: medium
    description: "repeat_stage: bind Task Card `r` to a stage with presets, shorthand
      and full Tasks English input, a live next-three preview, a `when done` toggle,
      Ctrl+D to stop repeating, and a fast-forward past missed runs for overdue
      fixed-cadence rows.

      "
  - id: finish
    title: Cross-surface acceptance, docs, and memory as answered
    depends_on:
      - rust_surfaces
      - recurring_lints
      - linked_closes
      - honest_cancel
      - chain_display
      - repeat_stage
    size: small
    description:
      "finish: run the end-to-end acceptance on a scratch vault across capture,
      Pomodoro, and Obsidian paths, archive and repair the chain, report the live-vault
      lints read-only, complete docs/recurring-tasks.md with the pilot checklist, sync
      the plugins, and apply the memory decisions as answered."
proposed_by: bbugyi200.apollo.research.9h.plan
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-16 10:41:56
status: wip
---

- **PROMPT:**
  [prompts/202612/recurring_task_continuity.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/recurring_task_continuity.md)

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                                                           | Why                                                                                                                                |
| ------------ | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| derives-from | [research:202612/recurring_task_continuity/recurring_task_continuity__final.md][1] | The consolidated swarm report whose build verdict, requirement adjustments A1–A8, design, and open questions this epic implements. |

[1]:
  https://github.com/bobs-org/bob-cli--research/blob/HEAD/202612/recurring_task_continuity/recurring_task_continuity__final.md

<!-- sase:links:end -->

# Recurring tasks that keep their recipe

## Goal

`~/bob/bob.md#^better-recur` asks for two things: "Auto-link to previously completed
task!" and "Preserve task anatomy for recurring tasks!" A 2026-12-16 note asks the
implementing swarm to add any other recurring functionality that is objectively useful.

Today nothing under a recurring task survives completion. Obsidian Tasks rewrites one
line and leaves every child glued to the closed row, so Bryan has stopped putting
anything there. Procedures, `copy[…]` templates, and `run:` chips are crammed into
titles of up to 470 characters (14 of the 24 open recurring rows exceed 160). The
history is an unlinked stack of bare `[x]` clones.

After this epic, closing a recurring task by any managed path:

- writes the next occurrence in Tasks syntax, with Tasks' dates;
- moves the **recipe** (reqs, named drawers, open subtasks) to it;
- leaves the **record** (Notes, logs, wires, relations, skipped-step stubs) on the
  closed row;
- links the new occurrence back to the last one worth reading.

It does all of that in one write with one undo.

## Is this a good idea?

Yes. The research verdict was "build", reached independently by five researchers and
verified by the lead. The two bullets are symptoms of one architectural gap: nobody on
Bob's side owns the spawn. So every surface either patches after Tasks or refuses. Gem's
audit found 14+ refusal sites, and this plan's verification found more (below).

Recurring tasks are Bob's most frequent closes, about 11.7 a day. Yet they are the only
tasks that cannot hold structure.

Taken literally, both bullets go wrong:

- **Copy everything.** Logs, Gmail wires, and satisfied dependencies would smear forward
  forever.
- **Link every occurrence.** That mints about 4,300 IDs and link rows a year, 99.8% of
  them pointing at bare checklist lines.

The adjustments below keep what Bryan meant.

Approaches rejected in the research, and not revisited here:

- waiting for Tasks upstream to copy children (issue #2519, closed not-planned);
- flipping `recurrenceOnNextLine`;
- a hidden series or template object;
- folding the chain into successor offers;
- folding in `^forever-tasks`.

## What changes from the task as written

Every adjustment is called out. A1–A8 come from the report and are the baseline here.
C1–C4 are this plan's own adjustments, made where the code disagreed with the report or
where the split demanded it.

| #      | Adjusted requirement                                                                                                                                                                                                   | Why                                                                                                                                                                                                                                                 |
| ------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **A1** | **Bob owns the recurring spawn** on every managed path. Tasks grammar stays verbatim on disk. Unparseable or undated rules refuse loudly and name the rule.                                                            | A heal-after-Tasks approach cannot fix link-based closes, and Tasks' in-memory API leaves capture and Mac refused forever.                                                                                                                          |
| **A2** | **The recipe travels; the record stays,** routed by the existing anatomy roles. `#once` keeps a req behind. There is no per-line pin marker in v1: "pinned sub-bullets" is read as "the role is the pin".              | Copying everything smears history, and per-line pins tax the dominant case, a checklist.                                                                                                                                                            |
| **A3** | **Chain non-checklist spawns always; chain checklist spawns only when the closed row left a record or has an authored `^id`.** The relation is the inert `recurred from`: never a dependency, Task Link, or successor. | Linking everything would add about 4,300 bare links a year.                                                                                                                                                                                         |
| **A4** | **No close path may end a series or lose its steps silently.** Link-based and embedded closes route through the planner, which closes the Rust `RootPolicy::Explicit` guard gap and the JS local fallback.             | This is the most expensive failure in the domain.                                                                                                                                                                                                   |
| **A5** | **Honest cancel.** Skip and Stop gestures, a refusing cycle-to-`-`, and corrected copy everywhere.                                                                                                                     | Cancelling through Tasks never spawns, yet the copy says it does.                                                                                                                                                                                   |
| **A6** | **Occurrence-dated, archive-aware IDs** for every mint on a recurring line.                                                                                                                                            | Note-local minting reuses IDs after archive.                                                                                                                                                                                                        |
| **A7** | **One write, one undo. A managed reopen reverses a pristine carry.**                                                                                                                                                   | Today a recurring Done takes several undo steps.                                                                                                                                                                                                    |
| **A8** | **Merging into a recurring task refuses** with a hint to merge into its Notes drawer.                                                                                                                                  | `docs/task-merge.md:24`: a merged source becomes a req in the target's reqs zone, so under A2 it would recur forever. This is a `!` break and a new refusal code.                                                                                   |
| **C1** | **`#once` applies to reqs only; every named drawer except Notes always travels.** The report also allowed `#once` on drawers.                                                                                          | Code: `capture_drawers::drawer_body_title` (`src/native/capture_drawers.rs:1682`) requires the whole title to be bold, so `- **Template** #once` would stop being a drawer and become a note. A one-off reference belongs under Notes, which stays. |
| **C2** | **A recurring descendant reached by a tree close is left open with reason `recurring` under both root policies.** The directly targeted recurring root goes through the planner.                                       | Today `CloseLink` closes recurring descendants silently while `Explicit` leaves them open. A chore embedded under other work should not close implicitly.                                                                                           |
| **C3** | **The cheap lints ship in this epic:** `recurring_invalid_rule`, `recurring_stale_fields`, and a report-only `recurring_recipe_stranded`. Only the raw-click _repair_ trails into the next epic.                       | Without the lints, a stranded recipe from a raw checkbox click would go unreported until the backstop lands.                                                                                                                                        |
| **C4** | **Fast-forward past missed runs lives in the Repeat stage.** It is not a choice that pops up during Ctrl+Enter.                                                                                                        | It keeps the close zero-friction and gives catch-up one home. A step-once close notice points there.                                                                                                                                                |

## Where the code corrects or sharpens the report

Verified for this plan against bob-cli `f029624b` and bob-plugins `master`:

- **More loss paths than reported.** Besides the transcluded route
  (`task-status-cycler/src/190-plugin-targets.js:507`, callers `160:494`, `160:677`,
  `160:834`, `161:161`, `170:811`), two more paths close a recurring row without a
  spawn:
  - `180-plugin-editor-edits.js:416`: the local fallback runs when the Tasks command is
    missing or fails.
  - `180:462` `setCheckboxStatusLocalForLine`: used by counted Alt+]/Alt+[ ranges
    (`150-plugin-commands.js:712`).

  Alt+[ on an open recurring row wraps to `-` through Tasks' `set-status-symbol-to--`
  with no notice (`020:5` ring, `145:5`).

- **The cancel copy is in more places.** "…cancelled with Obsidian Tasks so the next
  occurrence is handled" appears at `bob-navigation-hotkeys` `040:151`, `070:37`,
  `240:111`, `241:117`, `360:189`, and `540:817`. Related copy is at `230:589`,
  `310:474`, `310:593`, `428:466`, `428:474`, and `242:75`. Tasks 8.7.0 never spawns on
  `[-]`.
- **Ctrl+Enter today.** It runs `obsidian-tasks-plugin:set-status-symbol-to-x`
  (`190:777`), not `executeToggleTaskDoneCommand`. After that, three more edits follow:
  - The `closed_at` follow-up (`199f`) is a separate undo step.
  - Freshness is skipped when the line count changes.
  - Settle tries to join the previous history step (`143:152`) and may not.
- **There is no recurrence date math anywhere in bob-cli.** `dataview/tasks/task.rs:921`
  `normalize_recurrence` only validates and normalizes rule text. bob-cli also has three
  recurring detectors that disagree:
  - `task_complete::is_recurring_task_line` is a substring test.
  - `task_instants::is_recurring_line` is field-gated.
  - `RichTask.is_recurring` is false for invalid rules.

  This plan keeps the conservative substring detector as "is it recurring" and makes the
  engine decide "can I plan it". A detected-but-unparseable row refuses; it never
  completes.

- **`recurring_undated` is a freshness scan warning** (`freshness/scan.rs:468`), not a
  task lint, and there is no health registry. New lints join the freshness scan.
- **The archive already suffixes colliding IDs** (`collect_done/archive.rs`
  `next_available_block_id`) and repairs links. R3 is softer than reported, but dated
  IDs still ship: they keep IDs stable and readable, and archive never has to rename
  them. `ref_tasks/insert.rs:95-130` already collects used IDs from a note and its
  `done/` archive. That logic gets extracted rather than reinvented.
- **There is no `bob task complete`.** Obsidian closes are written in JS, which is why
  the JS twin is load-bearing. The only Rust close entry is
  `capture/task_complete.rs:176` `complete_existing_task` (`!` and complete labels).
  Pomodoro `x` goes through `complete_embedded_trees` (CloseLink, `tree.rs:843`).
- **A test pins today's bug:** `tests/cli/capture/close_minutes.rs:461`
  `pomodoro_close_leaves_a_recurring_descendant_date_only`. It must change.
- **The anatomy classifier does not name a row's drawer, or tell Notes from named
  drawers.** The planner reads `task_block_layout.rs` (`TaskBlock::read`,
  `BlockChild::is_notes_drawer`, `zone_of`) beside `task_anatomy`.
- **Relation inverses are display-only and hard-coded in three places:**
  - bob-cli `task_relations/inverse.rs:11` `NAMED_PAIRS`;
  - `bob-navigation-hotkeys/src/303a` `RELATION_INVERSE_NAMED_PAIRS`;
  - `bob-ledger-tools/src/145a`.

  There is no built-in label catalog, and effect labels are config-only, empty by
  default.

- **Mac Capture has no task-recurrence logic** (only gcal event badges). It inherits
  everything through bob's JSON, and no Swift change is planned.
- **The JS twin pattern exists.** The anatomy twin's vectors are byte copies under
  `plugins/bob-ledger-tools/scripts/fixtures/` and are checked by
  `scripts/test-ledger-tools-task-anatomy-{vectors,copies}.cjs`. API namespaces carry
  their own `version` in `bob-ledger-tools/src/170-plugin-lifecycle.js:262-501`.

## Governing decisions

- `decisions:task-block-anatomy`: roles, six zones, and Notes homes. The planner routes
  by these roles and emits zone order. No new managed row kind is added; the chain is a
  relation.
- `decisions:task-reqs-are-met-with-their-task`: reqs are never ticked, so an untouched
  req under a Done owner carries no occurrence information and can move. Only drop and
  carry write to reqs.
- `decisions:drawers-keep-their-names`: traveling drawers keep their names verbatim.
- `decisions:recurring-occurrences-walk-when-due`: the walk tiers, the RECURRING tier,
  and "never stamped" are unchanged. The spawn lands above the closed row, as Tasks does
  today.
- `decisions:task-lines-carry-birth-and-close-minutes`: recurring births stay date-only
  (adopted default 8). The witnessed close minute goes on the closed row.
- `decisions:task-log-entries-are-stamped-at-write`: Skip and Stop Cancel Log entries,
  and Repeat-stage Schedule Log entries, are stamped with the gesture minute.
- `decisions:unblocked-tasks-are-offered`: successor offers are untouched. The chain is
  an inert backward edge, never an offer.
- `decisions:answering-advances-the-walk` and `decisions:ctrl-enter-leaves-pre`: walk
  advancement after a recurring Done behaves exactly as today.
- `decisions:relation-label-hide-is-suggestions-only` and
  `decisions:relation-label-prefs-live-in-per-host-journal`: the reserved chain label is
  a documented rule, not a journal hide. Counts, mirrors, and typed use stay.
- `decisions:task-deps-are-depends-on-links` and
  `decisions:gmail-reply-wait-is-a-tagged-hold`: Depends-On lines and wires are
  per-occurrence and stay. `#awaiting_reply` never crosses to the spawn.
- `decisions:mac-capture-is-a-thin-client`: the spawn bytes come from bob.
- `decisions:capture-keystrokes-have-latency-budgets`: preview work states its lane
  cost, and preview never reads `done/`.
- `decisions:q-and-ctrl-bracket-mirror-esc`: the new Task Card stages honor q and
  Ctrl+[.
- `decisions:project-cancel-takes-its-work`: `recurring_project_task` refusals are
  unchanged.
- `decisions:bob-cli-releases-ride-a-daily-train` and
  `decisions:release-bumps-merge-back`: never edit `Cargo.toml` versions or
  `CHANGELOG.md`. Mark contract breaks with `!`.
- `decisions:capture-task-directives-are-line-owned`: governs the follow-up `%r`
  directive, not this epic.

## The contract

### Close kinds

| Kind     | Closed row N                                                                                       | Next occurrence N+1                         | Chain                                 |
| -------- | -------------------------------------------------------------------------------------------------- | ------------------------------------------- | ------------------------------------- |
| **Done** | `[x]`, `[completion::]`, witnessed `[closed_at::]`                                                 | spawned with the recipe                     | per scope                             |
| **Skip** | `[-]`, `[cancelled::]`, `[closed_at::]`, a Cancel Log entry (reason, or `skipped this occurrence`) | spawned with the recipe                     | per scope; the chip reads `⊘ skipped` |
| **Stop** | `[-]`, `[cancelled::]`, `[closed_at::]`, a Cancel Log entry `🛑 series ended` (plus reason)        | none; the anatomy stays as the final record | none                                  |

### Routing: the recipe travels, the record stays

This is the `recipe_handling = move_roles` table; the callouts under The report's open
questions give the other branches.

| Child row (anatomy role, plus layout for drawers)                                         | At Done or Skip                                                                                                                                    |
| ----------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| Depth-1 req subtree in which every req is `[ ]` and none is `#once`                       | **moves** whole, including its note children                                                                                                       |
| Depth-1 req subtree containing any `[-]` drop, `[>]` carry, or `#once` row                | original **stays** as record; a reset copy **moves** (every req `[ ]`, `#once` rows and their subtrees omitted, no `^id`, no req `[created_at::]`) |
| Depth-1 req tagged `#once`                                                                | **stays** whatever its state; nothing is copied                                                                                                    |
| Named drawer (bold title, not Notes), with everything inside it                           | **moves** verbatim                                                                                                                                 |
| `**Notes**` drawer, and loose notes on a task with no reqs                                | **stay**                                                                                                                                           |
| Open nested `#task` subtask with its block                                                | **moves**; the notice says so                                                                                                                      |
| Closed subtask, Gmail wire                                                                | **stay**                                                                                                                                           |
| `⛓️ DEPENDS ON`, `🧱 BLOCKS`, `🧱 MOVED`, `🪢 LINKS`, `🪢 LINKED FROM`, `🧩 Sub-projects` | **stay**                                                                                                                                           |
| Cancel, Schedule, Work, Rotten, Reopen logs                                               | **stay**                                                                                                                                           |

Moved rows keep their bytes and IDs. The spawn's children are emitted in zone order. N's
remaining children keep their authored order.

To make standing text travel, put it in a named drawer. Sitting-specific notes belong in
Notes. `docs/recurring-tasks.md` teaches both.

### Spawn line rules (N → N+1)

- **Status.** `[?]` when N+1's earliest date is in the future, else `[ ]`.
- **Dates.** Set by the engine:
  - reference is `due`, then `scheduled`, then `start`;
  - other present dates keep their day offset from the reference;
  - `when done` counts from the gesture day.
- **Kept verbatim.** Description, tags, `[repeat::]`, `[type::]`, `[priority::]`,
  `[refresh::]`, and any field not in the stripped list.
- **Birth.** `[created:: today]`, date-only.
- **Stripped:**
  - fields: `[fresh::]`, `[keeps::]`, `[unblocked::]`, `[created_at::]`,
    `[closed_at::]`, `[completion::]`, `[cancelled::]`, `[id::]`, `[dependsOn::]`;
  - the block `^id`;
  - tags: `#prj_is_blocked`, `#awaiting_reply`;
  - any other Bob per-occurrence field the phase finds in `task_fields` (for example
    snooze). List each one in the docs.
- **Placement.** The whole spawn block goes immediately above N's line, at N's
  indentation (Tasks' order under `recurrenceOnNextLine: false`).
- **N keeps** its `^id`, `[id::]`, and `[dependsOn::]`. Dependents unblock through the
  existing recovery.
- **Still due.** If N+1's reference date is still on or before today for a fixed-cadence
  rule, the engine steps once, exactly as Tasks does. The summary sets `still_due`.

### IDs

- **Format.** `^<stem>-YYYYMMDD` (adopted default 6), using the row's own occurrence
  (reference) date.
- **Stem.** The existing ID with any trailing `-YYYYMMDD(-k)?` stripped, so suffixes
  never accumulate. With no existing ID, the first `suggest_ids_with_used` candidate.
  The stem is truncated at a word boundary so the whole ID fits the existing block-ID
  limit.
- **Dedupe.** Against the note plus its paired `done/` archive, adding `-2`, `-3`, … on
  collision.
- **When.** Minting is silent, inside the same close edit. This is a documented
  exception to interactive ID confirmation, like mention IDs. Minting happens only when
  the chain needs it: both N (the target) and N+1 (the source the mirror names) get one.
- **Authored vs minted.** An ID counts as _authored_ unless it has the minted shape for
  that row's own occurrence date.

### The chain

- **N+1 gets** `🪢 **LINKS:** recurred from [[…#^<N-id>]]` (label per `chain_label`).
- **N gets** the matching `🪢 LINKED FROM` mirror entry `(recurred from)`. Both are
  written in the same edit with `task_relations::format`'s canonical slot and bytes, so
  a later `bob task reconcile` is a no-op.
- **Link form.** Use the form `bob task archive` link repair rewrites
  (`collect_done/link_repair.rs`). If same-note `[[#^id]]` is not repaired, use
  `[[<note-stem>#^id]]`. Add a date alias only if the LINKS parser and link repair both
  accept aliases; otherwise the chip supplies the date.
- **Scope** comes from `recur.auto_link: smart | all | non_checklist | off`. All four
  values ship; `chain_scope` picks the default (its `no_chain` answer is `off`).
  Checklist means exact `#gtd` + `#pre`/`#post`
  (`freshness::state::checklist_from_tags`).
- **"Left a record"** means at least one staying child row other than the chain's own
  `recurred from` line. Otherwise one link would make a checklist linked forever.
- **Label rules.** No commit effect. Config refuses to put the label in any effect list.
  Never a Task Link or dependency. **Reserved from suggestions by construction**
  (adopted default 11): never offered by the relation card, stage, `relations list`
  default, or completion, while counts, mirrors, chips, and typed use stay and no
  hide-journal event is written.

### Reopen reversal

A managed reopen of a closed occurrence N first finds its spawn S. The pair is matched
by the chain (LINKS/mirror). Unlinked pairs are matched strictly:

- adjacent, at the same indent;
- the same rule and normalized description;
- S's `created` equals N's close date.

S is **pristine** when re-planning N's close from the reconstructed pre-close block
reproduces S byte for byte. A pristine reversal is one write:

1. Remove S.
2. Return the moved rows to N in zone order, and drop the reset copies (N kept the
   originals).
3. Remove the `recurred from` mirror entry.
4. Reopen N with the existing reopen writer.

Minted IDs stay. If S was edited, only N reopens, and the notice says the next
occurrence was left alone.

### Refusals and codes

| Code                         | When                                                       |
| ---------------------------- | ---------------------------------------------------------- |
| `recurring_rule_unsupported` | The rule text cannot be parsed; the message quotes it      |
| `recurring_undated`          | No due, scheduled, or start date                           |
| `recurring_not_open`         | The row is already closed                                  |
| `recurring_block_changed`    | A surface's preimage no longer matches; nothing is written |
| `merge_target_recurring`     | A8; hint: merge into the task's Notes drawer               |
| `recurring_spawn_edited`     | Reversal only: reopen proceeds and the spawn stays         |

A refused plan is a distinct handled failure. No caller may fall through to the Tasks
command or a local checkbox writer.

### Notices and display

- **Close notice**, one line in the walk's tone:
  - full:
    `Done · next Fri, Jan 1 — 2 steps and Template came along · ↩ Dec 1 kept 1 note`
  - bare chore: `Done · next tomorrow`
  - Skip: `Skipped Dec 1 · next …`
  - Stop: `Stopped repeating · Dec 1 was the last`
  - still due: adds `· still due Mon, Dec 14`
- **Chain chips** are date-anchored, because every occurrence has the same title:
  - `↗ recurred from [✓ Dec 1]` or `[⊘ Dec 1 · skipped]`;
  - hover shows the close minute and the newest Notes entry;
  - the mirror reads `↙ recurred to [? Jan 1]`;
  - clicking jumps to the record even after archive;
  - plugins-off shows a plain link.
- **Anatomy marks** (display-only, caret reveals source): a small repeat notch on the
  tray mark of each traveling drawer, and a muted `once` pill on `#once` reqs.
- **Task Card header:** `↻ monthly · 1st · next Jan 1 · last ✓ Dec 1`.

All of these are calm and monochrome, in the existing mark ink.

## Reliability

- **One authority.** Rust `task_recur` decides; the JS twin matches it byte for byte on
  shared vectors. Rule vectors are generated from Tasks 8.7.0 itself and are never hand
  authored.
- **One write.** Close, spawn, carry, chain, mirror, `closed_at`, and settle land in one
  transaction: one undo in Obsidian, one staged batch in capture.
- **Idempotent.** Writes are compare-and-replace on the block's preimage. A repeated
  key, a stale snapshot, or a changed buffer never spawns twice. Cross-note closes use a
  preimage-checked `vault.process`.
- **No double spawn.** Managed paths never call a Tasks command on recurring rows, and a
  direct write does not trigger Tasks. A raw checkbox click still makes Tasks clone the
  line; `recurring_recipe_stranded` reports it and the follow-up backstop repairs it.
- **No regression for everything else.** Non-recurring closes stay byte-identical; each
  touched surface keeps its existing tests green. Walk advancement keys on row identity,
  so a multi-line spawn above the closed row cannot misland.
- **Never guess.** Unparseable, undated, or ambiguous cases refuse or report, and they
  name the rule or both lines.

## The report's open questions

The plan validator allows five decisions. Two go to the memory proposals, so the three
most consequential design questions are decisions. Every other answer is adopted exactly
as the report recommends; to flip one, reject the plan with feedback.

| #   | Report question                              | Status                     | Answer                                                                                                |
| --- | -------------------------------------------- | -------------------------- | ----------------------------------------------------------------------------------------------------- |
| 1   | Spawn ownership                              | adopted (A1)               | Bob-native engine                                                                                     |
| 2   | What travels                                 | decision `recipe_handling` | `move_roles` (with C1)                                                                                |
| 3   | Move vs copy                                 | decision `recipe_handling` | `move_roles`                                                                                          |
| 4   | Link scope                                   | decision `chain_scope`     | `smart`                                                                                               |
| 5   | Relation label                               | decision `chain_label`     | `recurred_from`                                                                                       |
| 6   | ID format                                    | adopted                    | `^<stem>-YYYYMMDD`, archive-aware                                                                     |
| 7   | Skip/Stop in the main epic                   | adopted                    | yes (`lifecycle_planner`, `honest_cancel`)                                                            |
| 8   | Birth minute on the spawn                    | adopted                    | date-only (`decisions:task-lines-carry-birth-and-close-minutes`)                                      |
| 9   | Close card on recurring owners               | adopted                    | stays skipped in v1                                                                                   |
| 10  | Phasing                                      | adopted, with C3/C4        | this epic: engine, carry, chain, R1–R4, Skip/Stop, display, Repeat stage, lints; backstop repair next |
| 11  | Chain label in suggestions (this plan's own) | adopted                    | reserved by construction (see The chain)                                                              |

Item 11 exists because the report's "hidden from default suggestions" brushes against
`decisions:relation-label-hide-is-suggestions-only`. A documented reserved label written
by Bob is not a silent auto-hide of a label Bryan chose. If the reviewer would rather
see it suggested like any label, that is a one-line filter removal in `chain_primitives`
and `js_twin`.

If Bryan overrules item 1, reject this plan. The Tasks-in-memory fallback rescopes
`rule_engine` (validation only), `js_twin` (dates from Tasks'
`apiV1.executeToggleTaskDoneCommand`, normalized because `[?]` toggles to `[ ]`), and
`rust_surfaces` (capture, Mac, and Pomodoro keep refusing). The other phases keep their
shape.

> [!decision] recipe_handling = copy_roles The routing table keeps every recipe row on
> the closed occurrence and writes a fresh copy on the spawn: reqs reset to `[ ]`
> without IDs or req birth minutes, drawers verbatim with their `^id`s dropped. The
> reversal deletes the spawn without moving anything back. `finish` reports the measured
> `done/` growth on the bead.

> [!decision] recipe_handling = pinned_drawer Only req subtrees and a drawer titled
> exactly `**Pinned**` (case-folded) travel, and every other named drawer stays with the
> record. The traveling-drawer notch marks only Pinned. `docs/recurring-tasks.md`
> teaches Pinned as the home for standing text.

## Working beside active work

- `bob-cli-104.7` (close writers losing fields) touches `task_close_fields`.
  `spawn_planner` lifts the recurring `closed_at` skip there only for planner closes.
  Rebase onto 104.7 if it has landed, and do not duplicate its fix.
- `bob-cli-104.4` (cancel prune and direct cancel keeping notes) touches the cancel
  writers that `lifecycle_planner` reuses for Skip and Stop. Rebase onto it the same
  way.
- `bob-cli-bj` (relation label vocabulary) owns the label catalog. `chain_primitives`
  adds only the reserved-label filter and must not reshape the catalog.

## Phases

Each phase agent reads this whole plan first. Shared rules:

- **bob-cli phases.** Read `cli_rules.md` and `docs.md` with `/sase_memory_read` before
  touching commands, config, or docs. Finish with `just check`, update the docs you make
  wrong, and run `just docs-gen` and `just docs-check`. Use `BOB_NOW` for every
  time-dependent test. Mark changed CLI/JSON contracts with `!` in commit subjects.
  Never edit `Cargo.toml` versions or `CHANGELOG.md`.
- **bob-plugins phases.** Open the repo with `/sase_repo` and follow its `AGENTS.md`:
  - Edit `src/` fragments, never a generated `main.js`. Keep each fragment at or under
    1000 lines.
  - Add new test files to `package.json` `test:unit`.
  - Run `npm run build` and `npm test`, then the docs check, then bump the manifest.
  - Run `bob plugins sync` and follow its overwrite-refusal procedure. Never pass `-F`.
- **Vectors are the contract.** `tests/fixtures/task_recur/*.json` (bob-cli) is
  canonical. bob-plugins keeps byte copies checked by a copy test. A behavior change is
  a vector change in bob-cli first.
- **Scratch vaults.** Tests use scratch vaults that are their own Git roots. No phase
  writes to the live vault except `bob plugins sync`. Read-only greps of `~/bob` are
  fine.
- Record any `PROPOSED FOLLOW-UP:` notes on your own phase bead. Do not create task
  beads.

| Starts                    | Phases                                 |
| ------------------------- | -------------------------------------- |
| At once                   | `rule_engine`, `chain_primitives`      |
| After both                | `spawn_planner`                        |
| After `spawn_planner`     | `lifecycle_planner`, `recurring_lints` |
| After `lifecycle_planner` | `rust_surfaces`, `js_twin`             |
| After `js_twin`           | `close_transaction`, `chain_display`   |
| After `close_transaction` | `linked_closes`, `honest_cancel`       |
| After `honest_cancel`     | `repeat_stage`                         |
| After everything          | `finish`                               |

### Phase `rule_engine` (bob-cli)

- **Module.** Add `src/native/task_recur/` (`mod.rs`, `rule.rs`, `shorthand.rs`, tests).
  It is pure: `NaiveDate` in and out, no IO.
- **`parse_rule(text) -> Result<Rule, RuleError>`** accepts Tasks 8.7.0's documented
  English grammar:
  - `every [N] day(s)|week(s)|month(s)|year(s)` and `every weekday`;
  - `every [N] week(s) on <Day>[, <Day>…]`;
  - `every [N] month(s) on the <ordinal|last> [<weekday>]`;
  - `every <Month> <day>` and the yearly forms;
  - an optional trailing `when done`, case-insensitive.

  Keep one normalizer: make `dataview/tasks/task.rs:921` `normalize_recurrence` call
  into the engine's, or the reverse, so the two can never disagree. Anything else
  returns `RuleError::Unsupported { text }`.

- **Date functions:**
  - `next_dates(rule, TaskDates { start, scheduled, due }, gesture_day) -> Result<TaskDates, RuleError>`
    implements the reference and offset rules in The contract. No reference date returns
    `RuleError::Undated`.
  - `upcoming(rule, dates, n)` returns the next runs.
  - `first_on_or_after(rule, dates, day)` serves fast-forward.
- **`describe(rule)`** returns the short plain-English label used by the header and the
  stage (`daily · when done`, `monthly · 1st`, `weekly · Mon, Fri`).
- **Shorthand.** `normalize_shorthand(input) -> Result<String, RuleError>` returns
  canonical Tasks English:
  - `Nd`/`Nw`/`Nm`/`Ny`, where N = 1 gives the singular form;
  - weekday lists such as `mon,fri`;
  - `weekdays`;
  - `1st`/`15th`/`last` for monthly on the …;
  - a trailing `!` adds `when done`.

  Full Tasks English passes through `parse_rule`. Capture `%r` will reuse this later.

- **Vectors.** Write `tests/fixtures/task_recur/rule_vectors.json`
  (`schema_version: 1`). It includes every distinct `[repeat::]` value in the vault
  (read-only grep of `~/bob`, `done/` included) plus edges:
  - month-end clamping (Jan 31 monthly), a leap-day yearly rule, `on the last Friday`,
    and `every 2 weeks on Monday`;
  - `when done` closed early and closed late;
  - scheduled+due offsets, a weekend crossing, and a year boundary.

  Generate the expected dates from Tasks 8.7.0's own `Recurrence`:
  1. Open `gh:obsidian-tasks-group/obsidian-tasks` with `/sase_repo` and check out tag
     `8.7.0`.
  2. Run a small dump script under its test tooling.
  3. Commit the JSON and a `tests/fixtures/task_recur/README.md` that names the tag, the
     script (keep it under `tests/fixtures/task_recur/generator/` if it is standalone),
     and the regeneration command.

  If Tasks cannot be run, stop and record why on the bead. Never hand-author expected
  dates. The shorthand and `describe` cases are Bob-owned grammar and are hand-authored
  in their own sections. The README says bob-plugins copies these files byte for byte.

- **Docs.** Start `docs/recurring-tasks.md` with "Rules Bob understands" (grammar,
  shorthand, refusals) and add it to `mkdocs.yml` nav beside the task pages.

### Phase `chain_primitives` (bob-cli)

- **Relation pair.** Add the `chain_label` pair (default `recurred from` /
  `recurred to`) to `task_relations/inverse.rs` `NAMED_PAIRS`, keeping it sorted (the
  `tables_are_sorted` test checks this). Add an inverse case to
  `tests/fixtures/relation_labels/vectors.json` and a row to `docs/task-relations.md`
  §10.
- **Reserved label.** Add one `CHAIN_LABEL` constant.
  - Filter it out of suggestion rows after ranking (adopted default 11): the card and
    stage rows, the `bob relations list` default, and completion. The catalog row,
    counts, mirrors, chips, and typed use stay, and typed use is not flagged `hidden`.
  - `config/relations.rs` refuses the label in `cancel_labels`, `complete_labels`,
    `merge_labels`, and `successor_labels` with a named error.
- **Used-ID collector.** Extract the note+archive used-ID collector from
  `ref_tasks/insert.rs:95-130` (`ArchivePairIndex::read_vault` → `rebind_destination` →
  `archive_contents_for`) into one helper. Switch it and
  `ref_library/migrate_tasks/plan.rs` to the helper.
- **Minting.** Add
  `capture_block_ids::mint_occurrence_block_id(description, existing_id, occurrence_date, used)`
  and `is_minted_occurrence_id(id, occurrence_date)` per The contract. Pin them in
  `tests/fixtures/task_recur/id_vectors.json`.
- **Route the mint sites.** Audit every `mint_block_id` caller that can mint onto an
  existing task line (at least `task_status_hooks/relations.rs:824`,
  `task_status_hooks/blocks.rs:230`, `task_complete/successors.rs:3416`,
  `dependent_moves/policy.rs:519`, `relation_labels/reverse.rs:797`, and
  `capture/blocks_mirror.rs:280`). When the line is recurring, mint through
  `mint_occurrence_block_id` with note+archive used IDs. Non-recurring mints stay
  byte-identical.

### Phase `spawn_planner` (bob-cli)

- **Planner.** Add `src/native/task_recur/spawn.rs` with
  `plan_recurring_close(input) -> Result<RecurClosePlan, RecurRefusal>`. It is pure over
  `&str`.
  - **Input:** note contents and note path, the closing task's line index, a `CloseKind`
    enum (Done now; design room for Skip/Stop), the gesture clock (date + minute), the
    `AutoLink` scope, used IDs (note ∪ archive), and task settings.
  - **Output:** the full postimage plus a serializable `RecurCloseSummary`. The summary
    has: spawn line, next dates, `still_due`, moved counts and drawer names, reset-req
    count, kept counts (notes, logs, stubs, `#once`), chain target, and minted IDs.
    Notices on every surface render from this summary.
- **Block reading.** Use `task_block_layout::TaskBlock::read`, `zone_of`, and
  `BlockChild::is_notes_drawer` together with `task_anatomy` roles. Implement the
  routing table, spawn line rules, placement, IDs, and chain exactly as in The contract.
  Emit spawn children in zone order through the `task_block_layout` writers.
- **Close fields.** Write the closed row's fields through
  `task_close_fields::set_close`. Lift its recurring `closed_at` skip
  (`task_close_fields.rs:228`) for planner closes only, and rebase onto `bob-cli-104.7`
  if it has landed.
- **Chain bytes.** Write LINKS and LINKED FROM through `task_relations::format`
  (`format_links_line`, `format_linked_from_line`) in their canonical slots. Test that
  `bob task reconcile` afterwards is a byte no-op, and that `bob task archive` repairs
  both sides of the chain. Pick the link form per The contract.
- **Config.** Add `recur.auto_link` in a new `src/native/config/recur.rs`. Its default
  comes from `chain_scope`. Document it in the config reference.
- **Vectors.** Write `tests/fixtures/task_recur/spawn_vectors.json`
  (`schema_version: 1`). Cases:
  - bare daily PRE;
  - a checklist day with a note;
  - a checklist with an authored `^id`;
  - a chip-heavy long-title review;
  - the report's Jenika shape: two standing reqs, a `**Template**` drawer with a Gmail
    link and copy chip, a `#once` req, a Notes entry, and a Schedule Log;
  - an overdue fixed-date chore (`still_due`), and `every day when done`;
  - drop, carry, and `#once` nested in a subtree;
  - open and closed subtasks, a Gmail wire, and Depends-On with `[id::]`;
  - other LINKS and LINKED FROM, and all five logs;
  - leaked `fresh`/`keeps`/`unblocked`/`created_at`, and `#awaiting_reply` with
    `#prj_is_blocked`;
  - an ID collision with the archive;
  - every scope value, and every refusal.
- **Docs.** Fill `docs/recurring-tasks.md` with the routing table, spawn rules, IDs,
  chain, and config.

### Phase `lifecycle_planner` (bob-cli)

- **Skip** (`CloseKind::Skip { reason }`): N `[-]`, close fields, and a Cancel Log entry
  through the existing Cancel Log writer, stamped with the gesture minute. The recipe
  carries and the spawn is written as for Done. The summary sets `skipped`.
- **Stop** (`CloseKind::Stop { reason }`): N `[-]`, close fields, and a Cancel Log
  `🛑 series ended` entry. No spawn and no chain; the anatomy is untouched.
- **Reversal.**
  `plan_reopen_reversal(contents, closed_line, clock) -> Pristine { postimage } | SpawnEdited | NoSpawnFound`
  implements the reopen reversal in The contract. Pristine means a byte-for-byte replan
  match. Reuse the existing reopen writer and its Reopen Log behavior.
- **Ordering.** Rebase onto `bob-cli-104.4` if it has landed.
- **Vectors.** Add the Skip, Stop, and reversal cases (pristine, edited spawn, unlinked
  checklist pair, no spawn) to `tests/fixtures/task_recur/lifecycle_vectors.json`.

### Phase `rust_surfaces` (bob-cli)

- **Capture `!`.** In `capture/task_complete.rs:275` `complete_existing_task`, a
  recurring root runs `plan_recurring_close(Done)` inside the staged batch. Then
  successors, retirement, offer-close, and settle run exactly once, as today.
  - `bob capture -d` and the JSON outcome report the spawn summary as new optional
    fields (`!`).
  - Refusals become coded `usage_code` errors with teaching text that names the rule.
  - Preview never reads `done/`: minted IDs are computed at commit. State the preview
    lane cost with a bench before and after
    (`decisions:capture-keystrokes-have-latency-budgets`).
- **Picker.** `capture_completable_tasks.rs` enables recurring rows. Remove
  `RECURRING_DISABLED_REASON` and the sink-last sort key, but keep the `recurring` field
  for display. `capture_complete/complete.rs:81` stops refusing.
- **Pomodoro `x`/`=x`.** In `capture_pomodoro_close/linked_tasks.rs` →
  `complete_embedded_trees`, a recurring root goes through the planner. A recurring
  descendant is left open with reason `recurring` under both policies (C2), which closes
  the `tree.rs:517`/`636` gap. Rewrite `tests/cli/capture/close_minutes.rs:461` for the
  new behavior.
- **Relation labels.** `capture/relations_complete.rs:247` complete labels on a
  recurring target close through the planner (Done). `relations_cancel.rs:230` keeps
  refusing, but its copy names Skip or Stop on the Task Card, because a label cannot say
  which one. `relations_merge.rs:117` keeps refusing with corrected copy.
- **Other copy.** Correct `capture_complete/cancel.rs:105` and `merge.rs:54`.
  - Offer-close (`task_complete/offer_close.rs:310`, `capture/offer_verdicts.rs:224`):
    unlock it when it closes through the same entry; otherwise correct the copy.
  - No message anywhere may still say Tasks writes the next occurrence.
- **A8.** `task_merge` refuses a recurring _target_ task with `merge_target_recurring`
  and a hint naming the Notes drawer route. Drawer and section targets on a recurring
  task stay allowed (`!`).
- **Mac.** No Swift change is planned. Confirm `docs/reference/mac-capture/protocol.md`
  needs no capability change. Only if a Swift edit proves necessary, make it in
  bob-mac-capture and watch the exact-SHA macOS CI run with `/sase_monitor`.
- **Docs.** Update the `docs/capture.md` code tables, `docs/task-merge.md`, and the
  surfaces section of `docs/recurring-tasks.md`.

### Phase `recurring_lints` (bob-cli)

- **Warnings.** Add three freshness scan warnings in `freshness/scan.rs`
  (`collect_warnings`, `lint_message`), documented in `docs/freshness.md` §4:
  - `recurring_invalid_rule`: a `repeat` field the engine refuses. Key off the raw field
    or the substring detector, because `RichTask.is_recurring` is false for invalid
    rules.
  - `recurring_stale_fields`: an open recurring row carrying any field the spawn rules
    strip. It flags the `dev.md:189` `[fresh::]` leak.
  - `recurring_recipe_stranded` (report only, never writes) names both lines when:
    - an open and a closed row sit adjacent at the same indent, with the same rule and
      normalized description;
    - the open row's `created` equals the closed row's close date;
    - the open row has no reqs or named drawers while the closed row has some.

    This is the detector half of the follow-up backstop.

- **Tidy.** `bob task tidy` strips `fresh`/`keeps`/`unblocked`/`created_at` from open
  recurring rows. Extend the `task_instants::repair_open_instants` path or add a sibling
  fixer, inside tidy's normal preview/apply flow.
- **Tests** in `tests/cli/freshness.rs` and the tidy tests.

### Phase `js_twin` (bob-plugins: bob-ledger-tools, bob-navigation-hotkeys)

- **Fragments.** Add new `bob-ledger-tools` fragments that twin `task_recur` (rule,
  shorthand, describe, ID mint, spawn, lifecycle) as pure functions.
- **API.** Expose `api.taskRecur` with `version: 1` in `170-plugin-lifecycle.js`:
  - `parseRule`, `normalizeShorthand`, `describe`, `nextDates`, `upcoming`,
    `firstOnOrAfter`;
  - `planClose`, `planReopenReversal`, `mintOccurrenceId`;
  - `archiveUsedIds(file)`: the paired `done/` note from `done_tasks:` frontmatter, else
    the canonical `done/<parent>/<stem>_done.md` path, mirroring `collect_done/pair.rs`;
  - `autoLinkScope()`: reads `recur.auto_link` from bob's config YAML the way
    `bob-navigation-hotkeys/src/021` reads relation config.
- **Vectors.** Keep byte copies at
  `plugins/bob-ledger-tools/scripts/fixtures/task_recur/*.json`. Add
  `scripts/test-ledger-tools-task-recur-vectors.cjs` (every case through the built
  `main.js`) and `scripts/test-ledger-tools-task-recur-copies.cjs` (byte identity via
  `scripts/bob-cli-checkout.cjs`).
- **Inverse pair.** Add it to `RELATION_INVERSE_NAMED_PAIRS` (nav `303a`) and the `145a`
  twin. Refresh the `relation_labels` vectors copy and extend
  `scripts/test-ledger-tools-relation-chips.cjs`.
- **Reserved label.** Filter it from `api.relationLabels.rows` suggestions (`147`) after
  ranking.
- **Docs** in `docs/develop/plugin-apis.md`.

### Phase `close_transaction` (bob-plugins: bob-ledger-tools, task-status-cycler)

- **`commitClose`.** Add
  `api.taskRecur.commitClose({ editor | file, line, kind, reason, clock })` in
  ledger-tools.
  - It plans with the twin, then computes settle (the `applyTaskSettleToEditor` logic)
    on the post-plan text. It dispatches close, spawn, carry, chain, mirror,
    `closed_at`, and settle as one CM6 transaction, which is one undo step.
  - For another note, it uses `vault.process` with a preimage check
    (`recurring_block_changed`).
  - It returns `{ ok: true, summary }` or a handled `{ ok: false, code, message }` that
    callers must not fall through on.
  - A per-gesture guard keyed on the block preimage swallows repeats.
- **Cycler switch.** For recurring rows only, task-status-cycler stops running
  `obsidian-tasks-plugin:set-status-symbol-to-x` and calls `commitClose` instead, for:
  - Ctrl+Enter (`160:514` → `180:337` `applyTasksCommandAndMaybeStamp`);
  - the walk's `completeTaskAtCursor` (`160:319`);
  - single-row Alt+] reaching `x`;
  - the api `completeTaskLineText` (unlock `160:290`).

  The `199f` and freshness follow-ups are skipped for these rows because they are folded
  in. Non-recurring closes are unchanged.

- **After the write.** `finalizeClosedTasks` runs exactly once. Requirement close stays
  skipped for recurring owners (adopted default 9), and successor offers are unchanged.
- **Walk.** Walk advancement (`decisions:answering-advances-the-walk`,
  `decisions:ctrl-enter-leaves-pre`) keys on row identity. Add tests with a multi-row
  recipe above a PRE boundary.
- **Notice.** Render the close notice from the summary. A refusal names the rule and the
  fix: Task Card `r` when `repeat_stage` ships, otherwise the field.
- **Reopen reversal.** Alt+]/Alt+[ moving a closed recurring row back to an open status
  calls `planReopenReversal`. A pristine spawn is reversed in one write; an edited spawn
  reopens N only, with a notice.
- **Docs.** Update bob-cli `docs/reference/plugins/task-status-cycler.md` (about lines
  191–213 say Tasks writes the next occurrence).

### Phase `linked_closes` (bob-plugins: task-status-cycler)

- **Route through `commitClose`.** Every recurring target on these routes closes through
  `commitClose` (cross-note via `vault.process`):
  - the `rewriteTaskLineForLocalFallback` routes: `160:494`, `160:677`, and `160:834`
    (embed lines), `161:161` (Task Link Ctrl+Enter), and `170:811` (Pomodoro tree
    close);
  - the `180:416` command-missing fallback;
  - the `180:462` + `150:712` counted ranges.

  In the Pomodoro tree, the recurring root goes through `commitClose` and a recurring
  descendant is left open (C2).

- **Defense in depth.** `rewriteTaskLineForLocalFallback` and
  `rewriteTaskLineForTranscludedSource` refuse recurring lines outright.
- **Cycle to `-`.** Alt+]/Alt+[ cycling a recurring row to `-` (`145:5`, `150:2-74`)
  refuses with `Repeats — skip or stop it from the Task Card (Ctrl+Shift+P x)`.
- **Offer-close** (`089g:457`, `089i:121`, `089h:33`): close recurring successors
  through `commitClose`, or else correct the copy.
- **Fixtures.** Update the bob-plugins-owned `task_close_fields` dispatcher vectors that
  pin the old recurring local fallback. Add one test per path.

### Phase `honest_cancel` (bob-plugins: bob-navigation-hotkeys)

- **Two-mode stage.** Task Card `x` on a recurring row opens a stage:
  - **Skip this occurrence** is the default (Enter) and takes an optional reason.
  - **Stop repeating** is an explicit choice and takes an optional reason.

  Both go through `commitClose`. q and Ctrl+[ mirror Esc. Update the footer hints.

- **Copy.** Replace the copy at `040:151`, `070:37`, `230:589`/`613`/`631`/`692`/`710`/
  `762`/`770`, `240:111`, `241:117`, `310:474`/`593`, `360:189`, `428:466`/`474`, and
  `540:817`.
  - Batch, priority-roll, and recommended-roll paths still refuse recurring rows; they
    never end a series implicitly. Their copy names the Task Card gesture.
  - `428:474`'s "complete it in Obsidian" becomes a working completion.
- **Relation effects.** The `242:75` complete effect on a recurring target goes through
  `commitClose` (Done). The `241` cancel effect refuses and names Skip or Stop.
- **Walk notice.** The RECURRING notice (`480:3-4`) adds `Ctrl+Shift+P x skip/stop`.

### Phase `chain_display` (bob-plugins: bob-ledger-tools, bob-navigation-hotkeys)

- **Chips.** The relation chip model (`146`), widget (`153`), and render (`282`) show
  `recurred from` entries date-anchored, per Notices and display.
  - The glyph comes from the target's status, and stopped rows read `⊘ … · stopped`.
  - Hover shows the close minute and the newest Notes entry.
  - The mirror chip reads `↙ recurred to [? Jan 1]`.
  - Clicking resolves archived targets through the repaired `done/` form.
- **Anatomy marks** (`264` marks): a repeat notch on traveling drawers' tray marks on
  recurring tasks, and a muted `once` pill on `#once` reqs. Both are display-only, with
  caret reveal.
- **Task Card header.** Replace the `Recurring · next run …` line (`142c:351`, parsed at
  nav `321:80`) with `↻ <describe> · next <date> · last ✓ <date>`, built from
  `api.taskRecur` and the relation index. Omit "last" with no chain.
- **Styles.** Light and dark, in the existing mark ink. Plugins-off stays plain
  Markdown.

### Phase `repeat_stage` (bob-plugins: bob-navigation-hotkeys)

- **Binding.** Bind plain `r` on the Task Card (unbound today; `314` key model).
- **Stage contents:**
  - presets: daily, weekdays, weekly on today's weekday, monthly on today's date, and
    yearly;
  - free input accepting shorthand or full Tasks English, through `normalizeShorthand`
    and `parseRule`;
  - a live next-three-runs preview with the `describe` subtext, and a `when done`
    toggle.
- **Enter** writes `[repeat:: …]`. On an undated task it also writes `[scheduled::]` as
  the first run. Invalid input shows the error inline and never writes.
- **Ctrl+D** stops repeating: it removes `[repeat::]`, keeps the task as a one-off, and
  writes a Schedule Log entry.
- **Fast-forward (C4).** On an open recurring row whose date has passed and whose rule
  is not `when done`, the stage offers `Skip missed runs → next <date> (skips N)`. It
  shifts the dates with `firstOnOrAfter(today)` and writes a Schedule Log entry naming
  the skipped dates. It creates no cancelled rows.
- **Commit.** Writes go through the Task Card's existing commit path with settle, as one
  undo step. q and Ctrl+[ mirror Esc.

### Phase `finish` (bob-cli and bob-plugins)

- **End-to-end acceptance** on a scratch vault (its own Git root):
  - close the three pilot shapes (bare daily PRE, chip-heavy review, overdue fixed-date
    chore) through capture `!`, `x!`, and the plugin harness's Ctrl+Enter;
  - assert identical postimages for identical inputs across Rust and JS;
  - run `bob task archive` and assert both chain sides repair;
  - assert reconcile and tidy are no-ops.
- **Live vault, read-only.** Run the `recurring_*` warnings and report them on the bead;
  `dev.md:189` is expected.
- **Docs.** Complete `docs/recurring-tasks.md` with the pilot checklist: a week on the
  three shapes with zero mistaken history links, duplicate heads, lost next tasks, or
  retyped instructions. Run `just docs-gen` and `just docs-check`, then a final
  `bob plugins sync`.
- **Memory.** Apply `memory_decision_record` and `memory_glossary_terms` as answered
  through `/sase_memory_write`. If either is off and no human reviewed the plan, record
  a `PROPOSED FOLLOW-UP:` note on this bead for it.
- **Wrap-up.** Leave `^better-recur` for Bryan to close. Note on the bead that the
  one-time title unpack is available as a follow-up.

## Follow-ups (not in this epic)

1. **Raw-click backstop repair:** strict-pair hooks repair reusing the planner. The next
   epic.
2. **Capture `%r<spec>`:** a line-owned directive sharing the shorthand
   (`decisions:capture-task-directives-are-line-owned`). Mac gets it through the JSON
   wire; it needs a grammar bump.
3. **Capture-level Skip and Stop** for recurring cancels (CLI and Mac).
4. **A recurring-aware requirements close card,** if wanted after living with it.
5. **`bob task history <ref>`,** a chain walk.
6. **A reviewed one-time unpack** of the 14 long recurring titles into title, reqs, and
   drawers. Agent-assisted, never automatic.
7. **A spawn birth minute,** through a superseding decision record once the backstop has
   proven itself.

## Out of scope

- `^forever-tasks` (intraday counters).
- A series master object or `[series::]` field.
- Stored streak counters (derivable from the chain later).
- Nested-recurrence semantics beyond "an open subtask moves as-is".
- Teaching Tasks to copy children.
- Automatic vault-wide title rewriting.
- `#awaiting_reply` holds on recurring lines (flag for the Gmail owner).
- Mobile or third-party raw edits beyond the lint.
