---
tier: tale
title: Open the recipe line after %o:a in every item of a bulk capture
goal:
  "Typing %o:a on a new task opens its %sase: line and machine menu, even when another
  item already has a recipe or the draft uses @@route"
size: small
proposed_by: bbugyi200.apollo.bob-cli-1av--review
proposed_with: codex/gpt-6.3-astra
bead: bob-cli-1av
create_time: 2026-12-30 09:38:12
status: wip
---

- **BEAD:**
  [bob-cli-1av](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-1av/README.md)

# Open the recipe line after `%o:a` in every item of a bulk capture

Work for task bead `bob-cli-1av`.

## What Bryan gets

In a single capture, `%o:a` becomes `%o:agent` and Bob opens a `%sase:` line with the
MACHINE menu. In the bead's video, the second item of a bulk capture gets only
`%o:agent`, and Bryan types `%sa` by hand. After this change the second item behaves
like a single capture:

```text
Add the new syntax @sase:capacity %o:agent
  %sase:athena #plan
- A note

#question Is this a good idea? @sase:q-capacity %o:agent
  %sase:▌                                 ← opened by %o:a
```

## Why it fails today

Both causes are in bob-cli. They were reproduced with bob `0.10.0+372.gf815557` and two
configured machines.

**1. A recipe in any other item switches the lead off.** `agent_lead` in
`src/native/capture_complete/machines.rs` stops when `draft_has_recipe(raw_text)` is
true, and that looks at the whole draft. A bulk draft without a recipe works. The same
draft with a recipe in an earlier or later item gets no lead, whether that recipe is
inline, on its own line, or in a fence. This is the case in the video.

The check isn't needed. `agent_lead` already calls `prove_sase_directive_expansion` in
`src/native/capture_language/sase_expand.rs`. It refuses when the item itself has a
recipe. `%sa` uses the same proof without the draft-wide check and works in those
drafts.

**2. `@@route` hides an unfinished recipe.** `inherit_editor_global_destination` in
`src/native/capture_language/editor_parse.rs` replaces an item's `needs` with those of
the `@@route`. It restores only the dependency needs. So `One @@work`, blank line,
`Two %sase:` parses as a finished task, although `bob capture` refuses it. The proof
needs `SaseBlock` for the typed `%sa` and exactly `[SasePayload]` after the edit. So
`%o:a`, `%sa` and the `%` menu's `%sase:` row all fail on tasks that inherit the route,
even in a single capture. An explicit local route still wins.

## Changes

### 1. Judge only the item being typed

- In `agent_lead`, remove the `draft_has_recipe(raw_text)` condition and its import.
  Update the comment to say the current item has no recipe yet.
- Delete `draft_has_recipe` from `src/native/capture_language/sase_block.rs`, and its
  import and four assertions from `tests/sase_block.rs`. Nothing else calls it.

One more draft changes: text that only mentions the marker, such as
``Fix the `%sase:` docs %o:a``, now gets the lead. `%sa` already expands there.

### 2. Keep an item's own recipe needs under `@@route`

In `inherit_editor_global_destination`, if the item needs `Need::SaseBlock`,
`Need::SasePayload` or `Need::SaseBlockClose`, keep **all** its needs in order. Put any
global needs first (bare `@@` still needs a route), without duplicates. Keep
`EditorMode::Incomplete` and inherit the route as usual. Do this before the early return
for items without dependencies. Keep the dependency target update.

Keeping only the recipe need would let `Fix @@work # %sa` expand while `#` still needs a
type. Leave items without a recipe need to `bob-cli-1ay`.

### 3. Docs

In `docs/capture.md`, change "Nothing in the draft writes a recipe yet" under "Choosing
a machine" to "This item has no recipe yet. Recipes in other items don't matter." Under
"Tag expansion", drop "have no lead and" from "Tags have no lead and get no trailing
space." CLI help doesn't mention the old rule.

## Tests

`src/native/capture_complete/tests/machines.rs`:

- Add bulk drafts to `an_agent_tag_leads_into_the_menu`, which also applies the lead and
  checks that the menu opens. Include the example above with `%o:a|` ending item 2 to
  cover the video's `#question` and `@route:id` (`pomodoro_task`). Cover an earlier
  inline recipe, an earlier recipe line with CRLF endings, an earlier fence, a later
  recipe, a `%sase!` in another item, and an `@work` list whose first bullet has a
  recipe.
- Add `@work+ex %o:a` beside another item's recipe. It must still carry
  `lead.requires.existing_sase_block == "absent"`.
- Add `@@work` on another item, on the same item, and on its own first line.
- Add the inline-code mention from change 1.
- In `the_lead_stays_out_of_every_other_draft`, remove
  `Other %sase: #plan\n\nFix sink %o:a|`, which is now a positive case. Keep the cases
  where the item itself has a recipe. Add a child `- %sase: #plan`, an unfinished
  `%sase` line and `Fix @@work # %o:a|`. For `@work+ex %o:a|\n  %sase!`, assert that the
  tag still expands without a lead.

`tests/cli/capture/sase_shortcut.rs`:

- Add `@@work` to `ELIGIBLE` on another item, on the same item, on its own first line,
  and with a later item that refers back with `&-`. Separately check that
  `Fix @@work %|` offers the `%sase:` row. A bare `%` takes a different path from `%sa`.
- Add `Fix %sa|\n\n@@` and `Fix @@work # %sa|` to `INELIGIBLE`. Repeat the latter with
  `%o:`, `~` and `&` in place of `#`. Keep the `@@dev_tools` notebook refusal.
- Dry-run two new tasks with `TWO_MACHINES`. Use `@work^one` and `@work^two`, then
  repeat with one `@@work` declaration and standalone `^one` and `^two`. Omit
  `#question` because the scratch config has no task types. Give item 1 `%o:agent`,
  `%sase:athena #plan` on its own line and a note. End item 2 with `%o:a`. Apply the
  returned tag row and lead, request completion at `lead.cursor_after`, apply the apollo
  row and type `#check`. Check both `captures` for route `work`, the right ID and
  machine, and each recipe's own fence and payload in `preview_rows`.

`src/native/capture_language/tests/sase_block.rs`:

- Compare `mode` and ordered `needs` under `@@work` and `@work` for `%sa`, `%sase:`,
  `# %sase:`, `& %sase:` and an unclosed `sase` fence. Check the inherited route too. A
  complete recipe under `@@work` still needs nothing.

If an existing test expects empty `needs` for an unfinished recipe under `@@route`,
update it and say so in the close note.

## What stays the same

- **Bob Mac Capture needs no change.** It applies a valid lead immediately for a new
  task. For an existing task it waits for `SaseStoredRecipe.atCaret` to report `absent`.
  Neither the client nor its docs impose a draft-wide recipe check.
- **No grammar bump and no `!`.** Bob accepts and refuses the same drafts. Only the
  editor's proposals and its report of unfinished items change. Don't edit the version
  or `CHANGELOG.md`.
- The other lead conditions stay: two or more machines with a default, the caret at the
  end of the task's own line, no same-line note for an existing task, and one task per
  recipe.

Governing decisions: `decisions:task-tags-expand-unique-matches`,
`decisions:capture-edits-sase-blocks`, `decisions:machine-owns-agent-request`,
`decisions:capture-notes-carry-task-edits`, `decisions:agent-tasks-land-in-today`,
`decisions:notebook-routes-write-notes`, `decisions:same-capture-dependencies`,
`decisions:mac-capture-is-a-thin-client`,
`decisions:capture-keystrokes-have-latency-budgets`, and
`decisions:bob-cli-releases-ride-a-daily-train`. None of them requires the draft-wide
check, so no memory changes.

## Keystroke cost

The affected lane is the type/name menu keystroke, with a 50 ms p95 budget on the Mac. A
bulk draft that already has a recipe will run the same proof as one that doesn't. On
apollo, the installed bob took about 14 ms median without the proof and 16 ms with it on
similar two-item drafts. These are estimates. No vault read is added.

Before landing, compare the installed `bob` with a release build using two configured
machines and a default.

```bash
BOB_DIR=~/bob scripts/dev/bench_capture --json -r 20 \
  -o complete-tag-chain,complete-machine-menu,rewrite-sase-shortcut,parse-long \
  -b "$(command -v bob)" -b "${CARGO_TARGET_DIR:-target}/release/bob"
```

Also time both binaries on the same `capture-complete` draft with a recipe in item 1 and
`%o:a` ending item 2. Report before and after p50 and p95 in the commit message. A p95
regression over 20% or a missed Mac budget blocks landing. Server timings alone can't
confirm the Mac budget.

## Verify and finish

1. Run the focused tests while working, then `sase tool run check` and
   `just docs-check`. Start the builds and the full check through `/sase_monitor`: on
   apollo, a test build waited more than 25 minutes in the shared compiler queue.
2. With the built binary and a two-machine config, replay the video's draft through
   `bob capture-complete` and confirm that `auto_apply.lead` is there. Never write to
   Bryan's vault.
3. Record the bead's return, then close it with
   `sase bead close bob-cli-1av --note "<what you verified>"`. For the return's check,
   tell Bryan to update bob on the Mac, start a bulk capture whose first item has a
   `%sase:` recipe, and type `%o:a` at the end of the second item.
