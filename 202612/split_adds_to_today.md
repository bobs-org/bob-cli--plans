---
tier: tale
title: Let Ctrl-G Return send any capture that only adds to today
goal:
  Ctrl-G Return captures the item at the caret even when the items above it also add
  tasks, links or notes to today's Pomodoros, or are not finished yet. It still refuses
  when a session operator such as x, = or +2 would run in a different order.
size: medium
decisions:
  record_add_rule:
    ask: Record that captures which only add to today may be sent in any order?
    memory:
      - decisions:adds-to-today-leave-in-any-order
      - decisions:one-item-leaves-through-bobs-split
    corrects: sending the item first could reorder today's Pomodoros, an `x=` run, a
    default: true
    answer: true
proposed_by: bbugyi200.apollo.bob-cli-1bp--review
proposed_with: codex/gpt-6.3-astra
bead: bob-cli-1bp
decided_by: reviewer
decided_via: mobile
create_time: 2026-12-31 11:14:45
status: wip
---

- **BEAD:**
  [bob-cli-1bp](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-1bp/README.md)

# Plan: Let Ctrl-G Return send any capture that only adds to today

This tale delivers task bead `bob-cli-1bp`. It changes only bob-cli. Bob Mac Capture
shows whatever `bob capture-split` answers, so it needs no change.

## The problem

```text
foo @sase:foo

bar @sase:bar ▌
```

Ctrl-G Return on `bar` answers `Capture “foo” first: both may change today's Pomodoros.`
and sends nothing.

Nothing about these two items conflicts. Each creates its own task and puts its own link
in today's note. `src/native/capture_split/reach.rs` keeps one yes/no fact per item,
"may touch Pomodoros", and `order()` refuses any two items that both say yes. That
treats adding a link like closing a session.

The same rule breaks a promise of the approved plan for this key
(`plan:202612/capture_one_item.md`): an unrelated unfinished neighbour never blocks the
send. Today `Fix the bike @+` above `bar @sase:bar` answers
`Capture “Fix the bike” first`, which nobody can do yet.

## What really conflicts

I ran the installed `bob` on throwaway vaults with fixed `BOB_NOW`. For 19 kinds of
capture and 3 ledgers (next up only, one running, one completed) I sent each pair one at
a time in both orders and compared the notes, ignoring the order of links.

| Pair                                                                                                                                          | Result                                                                   |
| --------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------ |
| New tasks (`@r:id`, with or without `#name` or an `&` prerequisite), `#agent` tasks, links to existing tasks, new project notes, `%z` snoozes | Same result in either order                                              |
| One of those and a toggle, a completion or a `*` blocked task                                                                                 | Same in these simple cases                                               |
| One of those and `x`, `=` or `+2`                                                                                                             | Often different: another session closes, starts or holds the link        |
| A `%n` note, or a task with no type at all, and an item that creates a Pomodoro                                                               | Inserting a new first open entry can change where the note or link lands |

Keep implicit placement at send time. In `src/native/capture/pomodoro_insert.rs`,
`select_default_pomodoro_line` prefers the running session for both. With none running,
`%n` prefers the last completed entry, then the first open one. An ordinary untyped new
task link uses the first open one. The split can't infer the effective type from the
absence of a typed marker. Bryan has `plan.default_type`. Automatic `#agent` links skip
running sessions (`decisions:agent-tasks-land-in-today`).

Even a typed link can affect the next implicit placement. In
`tests/cli/capture/agent_links.rs`, a lone FIX link changes an empty WORK + FIX entry to
FIX. Prose already there would keep WORK in the name
(`decisions:open-pomodoro-names-follow-task-links`). Accept that automatic naming also
runs at send time.

The table describes the fixtures. Three cases show why it can't be the whole rule.

- Start with no open FIX entry and two BUILD tasks, each naming `#fix` on its
  `@route:id` marker. In separate captures the first creates FIX and gets
  `[type:: FIX]`. The second keeps BUILD and can grow the name to FIX + BUILD. Reversing
  them changes **which task gets the field**. See the created and existing destination
  tests in `tests/cli/capture/task_theme_writes.rs`.
- Even a bare existing-task link can drop prerequisites or, when blocked by a project,
  consume a live link and remove the session it empties
  (`src/native/capture/pomodoro_link.rs`, `decisions:capture-link-drops-blocking-deps`).
  With that task alone under a running Pomodoro, adding another link there first can
  keep the session alive. An existing-task snooze can remove an emptied untimed entry
  too (`src/native/snooze/plan.rs`).
- Append a third item `x!1` to the screenshot draft. If both links join a running
  session with no other links, sending `bar` first makes the close complete `bar`
  instead of `foo`. The parse proof sees the same number 1 in both drafts. Only the
  writer knows which task that number will mean
  (`decisions:close-selections-list-explicitly`).

## The rule

Each item gets one of three answers instead of a yes or no:

| Effect on today | Items                                                                                                      |
| --------------- | ---------------------------------------------------------------------------------------------------------- |
| **Apart**       | Never reaches today's note                                                                                 |
| **Adds**        | Adds its own task, link or note with ordinary placement, or is unfinished prose as defined below           |
| **Changes**     | May operate on a session, move or remove a link, retype a task on landing, or is too uncertain to classify |

`order()` refuses when an item above and the chosen item both reach today and at least
one of them **changes** it. Two adds can trade places unless a later command could use
their order. Keep the checks for linked items, `x=` runs, note pulls, shared edits and
the proof that both drafts keep their meaning. Preserve draft references as in
`decisions:same-capture-dependencies`.

Alternatives I rejected:

- **Plan both orders in memory and compare.** Exact, but it runs the whole capture
  planner twice on every Ctrl-G, can't read an unfinished neighbour, and the answer
  would depend on the ledger at that moment.
- **Let a second Return override the refusal.** It would need a new panel state and
  would still interrupt the ordinary case above.

`decisions:one-item-leaves-through-bobs-split` governs this, and its "Reopens when"
names this case: safe drafts are frequently refused.
`decisions:mac-capture-is-a-thin-client` keeps the rule in bob. For
`decisions:capture-keystrokes-have-latency-budgets`: only the `split` lane runs this
code, once per Ctrl-G. Classify from the existing parses, with no new vault reads,
parses or processes. A newly allowed split now reaches the ordinary two-draft proof
where the old refusal returned early.

## Changes

### 1. Classify the effect (`src/native/capture_split/reach.rs`)

Replace the `pomodoros` and `tags_agent` fields of `Reach` with one `today: Today`,
where `Today` is `Apart`, `Adds` or `Changes`. Decide it in this order:

1. **Changes** when any of these holds:
   - The mode is `PomodoroAdjust`, `PomodoroShift`, `PomodoroSplit`, `PomodoroMerge`,
     `PomodoroClose`, `PomodoroPast`, `PomodoroStart`, `TaskToggle`, `TaskMove`,
     `TaskMerge`, `TaskComplete`, `TaskDependency`, `NotePull` or `PomodoroLink`. The
     last includes marker-only `@r:id` and `^r:id`, existing-task snoozes and `@r:id!`.
     The split can't tell from the marker whether the link guard will fire.
   - Keep the session spans (including adjust, shift, split, merge and the whole start,
     close and past families), `TaskToggleExplicitToggle`, transfers, merge-in, all four
     `ProjectTaskMove*` spans, completion and blocked-task spans. Check them before
     treating a mode or nonempty body as an add. For example `foo @r:foo=` and
     `foo @r:foo=x` are both `PomodoroTask`. Even `x *` has a body.
   - A `PomodoroName` span selects a destination, including on a project note. A
     separate `TaskType` on a new task just sets its type.
   - A note on an existing task (`SubBullet`) has a `TaskType` or a prerequisite (`&`).
     In `src/native/capture/plan.rs` the former can relocate a live link and the latter
     can block the owner and consume its links. Include the same edits on a run of
     targets and keep the guard if an unfinished marker changes the mode to `Incomplete`
     but the existing target and edit are still present.
   - It has `merge_in`, `blocked_tasks`, or a relation with a label.
   - It has an error diagnostic.
   - It is unfinished (`Incomplete`, or `needs` is not empty) and either has no words of
     its own (`parse.body` is empty) or still needs a blocked task or a relation label.
   - It is a template row that cannot be expanded yet.
2. **Adds** when any of these holds:
   - The mode is `PomodoroTask`, `PomodoroNote` or `PomodoroProjectNote`. Count
     `ProjectTaskLinkMarker` here. In a project, `- Buy tickets :buy` creates a task and
     links it, while `- :buy` moves an existing task and is a change.
   - It has a `Snooze` span on a new task, or it tags a task `#agent`. Keep the
     `tags_agent` helper for body, child and `%o:agent` spellings.
   - It is unfinished and has words of its own, such as `Fix the bike @+` or
     `Fix it @work:`. It can't be captured yet, so it has no turn to lose, and the panel
     previews it afresh once it is finished.
3. **Apart** otherwise.

Keep the matches on `EditorMode` and `SpanKind` exhaustive, so a new kind can't be
forgotten. The spans that only name a place or an ID (`PomodoroRoute`,
`PomodoroBlockId`, `ActiveTaskRoute`, `ActiveTaskBlockId`, `ProjectNoteOfferMarker`) no
longer count as changes. Check each remaining span against how `bob capture` uses it,
and leave it a change when unsure.

Toggles, completions and `*` stay changes, although they passed the simple cases above.
A toggle can take a link away, `*` takes a blocked task out of today
(`decisions:capture-star-blocks-existing-tasks`), and finishing a task can record a
session or free the tasks that wait on it.

Keep a separate flag on `Reach` for items that can use the order of entries or links. In
`order()`, scan the items below the chosen add once. If it overtakes another add, refuse
with the existing Pomodoro `split_order` message when a later item can select by link
number, next entry or name. Mark those readers from the same session start, close, past,
split, merge and `PomodoroName` spans or modes, including suffixes. For example `=~2`
drops link 2, and a bare `=` can start a different newly created placeholder. Update the
comment that items below never matter. Taking the first add still works, as does
crossing only `Apart` items.

Keep `edits_named` on `PomodoroLink` and the existing refusal precedence. A link and a
plain note on its task still refuse with `both use work:fix`. Two links already hit the
Pomodoro check first. The refusal text and JSON stay as they are.

### 2. Tests

In `src/native/capture_split/tests.rs`:

- Assert the exact returned drafts and carets for the screenshot, trailing space
  included. Also take `bar` with `Fix the bike @+` above it.
- Exercise each add against `bar @sase:bar` (success) and `x2` (order refusal). Swap the
  two inputs and always select the second. This catches an add misclassified as either
  `Changes` or `Apart`. Use `Build @work:build`, `Build @work:build #fix`,
  `Build @work:build &work:prep`, `Notes %n`, `Trip @work:trip@`,
  `Trip @work^trip@\n- Buy tickets :buy`, `Later @work^later %z1500`,
  `@work^ship Ship #agent`, `Fix the bike @+` and `Fix it @work:`.
- Pair each change with `bar @sase:bar` in both orders, selecting the second item.
  Require `split_order` for the Pomodoro reason, with distinct task IDs. Cover `x`,
  `x2`, `=`, `=fix`, `+2`, `++2`, `=/fix`, `=*fix#work`, `x=5`, `@work+fix`,
  `@work+fix!`, `!work:fix`, `foo @work:foo=`, `foo @work:foo=x`, `^work:other=x2`, `@`,
  malformed `x9q` and unfinished `x *`, `=fix~` and `foo @work:foo=x1,`. Include
  `Wait @work+fix*` to exercise an error on an ordinary `Task` without an operator span.
  Include the less obvious changes:
  - `Build @work:build#fix`, `@work:fix`, `^work:fix`, `@work:fix %z1500`, `@work:fix!`,
    `Note @work+fix #fix`, `Note @work+fix &work:prep`.
  - `Trip @work^trip@#fix\n- Buy tickets :buy`, project bullets `- :buy`, `- ^buy`,
    `- ^^` and `- :`, `@work+foo > @home` and `Title @work:new < @work+old`.
  - `@work` and `@work+fix &work:prep`.
  - `Build *work:old`, `Build *`, `Build ~work:old|dup` and `Build ~work:old|`.
- Append `x!1`, `=~2`, `=` or `other @work:other=x!1` to the screenshot draft. Taking
  `bar` refuses even with a plain item before the operator. Taking `foo` succeeds.
  Replacing the operator with a plain task lets `bar` leave again.
- `@work:fix` and `More @work+fix` still refuse for the shared task. A plain note like
  `More @work+fix` alone can cross `x2`.
- The existing order and `#agent` tests pass unchanged.

In `tests/cli/capture/split.rs`, prove it on real notes. Give the notes a `theme:` so
tasks have types. For ledgers with a running session, only a next-up Pomodoro, and only
completed ones plus a placeholder, split a two-item draft at its second item. Capture
that item and then the rest in one vault, and the two items in typed order in another.
Assert the second item's index and both texts before using them. Use single-type session
names here. Require the same task fields, session headers (including times and status)
and link subtrees under each Pomodoro, including their counts. Ignore only sibling
order, including the order of newly created placeholders. The existing `blocks()` sorts
top-level blocks only, so compare sibling links within their own entry. Keep the
original whole-draft test intact. Cover two types, one type twice and an `#agent` task.
Follow `agent_links.rs` for isolated config and state. Assert the expected links
actually exist. Send both vaults the same number of captures: a whole-draft capture
tidies the ledger once and two captures tidy it twice, which is not an ordering
difference.

Test send-time placement separately. With only an open WORK placeholder, have a FIX task
create a new first placeholder. Pair it with `Notes %n` and, separately, a new task with
no effective type (no inherited or global default). Each goes under WORK when sent first
and FIX when sent second. With a completed entry and no running session, the note stays
with the last completed entry.

### 3. Docs

In `docs/capture.md` under "When a capture can't leave alone":

- Show the two-task success and why adding `x!1` prevents sending the second first.
  Explain the guard on existing-task links, named destinations and edits that can move
  or consume links. Retain the other `split_order` reasons.
- Contrast unfinished prose like `Fix the bike @+` with a bare `@`, an unfinished
  operator like `x *` or a malformed close like `x9q`.
- Explain the send-time placement rules above. Link and new placeholder order can
  differ, and implicit destinations and automatic session names can change.

Nothing changes in the JSON, the help text or the Mac docs.

> [!decision] record_add_rule Use `/sase_memory_write`. Add the decision record
> `adds-to-today-leave-in-any-order` with the rule above, both rejected alternatives,
> its cost (link and new placeholder order can differ, and implicit destinations and
> automatic names resolve when sent), the evidence, and what reopens it if reordering
> changes a task or a session operation. Mark `one-item-leaves-through-bobs-split`
> `superseded-in-part` with `superseded_by` and a back-link that retires only the clause
> that any reordering of today's Pomodoros refuses. Leave its accepted body otherwise
> unchanged. Then run `sase memory init` and `just docs-gen`.

## Verify and finish

1. While working, run the split tests alone: the `capture_split` unit tests, and the
   `split` and `agent_links` tests of the capture CLI suite.
2. Run `sase tool run check` and `just docs-check`. The full check takes about 45
   minutes, so hand it to `/sase_monitor`.
3. Time `bob capture-split` before and after on the same three-item draft that succeeds
   on both builds. Report the newly allowed case separately so the old early refusal
   isn't the baseline for a successful split.
4. Commit as `fix(capture-split): …`. Do not touch `Cargo.toml` versions or
   `CHANGELOG.md`.
5. Record `sase bead return bob-cli-1bp`, then close the bead. How Bryan checks it:
   after the Mac has the new `bob`, type `foo @sase:foo`, a blank line and
   `bar @sase:bar`, then press Ctrl-G and Return. `bar` is captured and `foo` stays.
   Return then captures `foo`, and both links sit under one Pomodoro.
