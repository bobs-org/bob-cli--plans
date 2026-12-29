---
tier: tale
size: medium
title: "Keep macros after a project tag become a SASE block without ##"
goal:
  "A Google Keep note tagged `#+project #macro …` is filed with a SASE block that names
  the default machine, even when it has no `##`, and still starts no agent."
decisions:
  label_only:
    ask: Without `##`, should macros that are only Keep labels make a SASE block too?
    default: false
    why:
      Labels have no order, and one like `errands` on an ordinary note would become a
      macro
    answer: false
  name_machine:
    ask: Which blocks from Keep should spell out the default machine?
    choices:
      all:
        Pin the current default on nonempty recipes without a machine, with or without
        `##`
      without_hash:
        Leave the default implicit on `##` notes so it follows later writer changes
    default: all
    why: Adding `##` to the example keeps the same visible machine
    answer: all
  record_rule:
    ask: Record the new rule in the decision records, and mark the one it changes?
    default: true
    memory:
      - decisions:keep-notes-launch-one-agent
      - decisions:macros-make-a-keep-recipe
    corrects: "**A pull obeys `#+name` alone.**"
    answer: true
proposed_by: bbugyi200.apollo.bob-cli-1ag--review
proposed_with: codex/gpt-6.3-astra
bead: bob-cli-1ag
decided_by: reviewer
decided_via: tui
create_time: 2026-12-29 16:03:26
status: wip
---

- **BEAD:**
  [bob-cli-1ag](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-1ag/README.md)

# Plan: Keep macros after `#+project` make a SASE block without `##`

## What changes for Bryan

The note in the first screenshot is, in Keep, roughly:

```text
Add a sase-telegram /capacity command that shows useful information about a machine's capacity!
#+sase #beau #grill #plan
```

Today a pull files the macros as a text bullet and again as a `🏷` row. After this
change it writes what the second screenshot shows:

````markdown
- [ ] #task Add a sase-telegram /capacity command … [💡](…) [created_at:: …] [created::
      …]
  ```sase @athena
  #beau #grill #plan
  ```
````

- **No agent starts.** Only `##` asks for one. The task gets no `#agent`, and
  `bob gkeep sync` still ignores the note.
- **`#@apollo` picks another machine**, typed at the end of a line or beside the other
  tags, or as the Keep label `@apollo`.
- **The `^capacity-telegram-cmd` in the screenshot is outside this change.** Only
  `bob gkeep sync` mints a block ID when it hands a task to an agent.

## Cause

`tags::read` in `src/native/gkeep/tags.rs` splits a note into task and recipe only when
it has `##`. Without it, only the `#+name` is cut out, so typed macros stay in the text
and their labels stay in the label list. `route.rs` then has no recipe to render.

## The rule

**A macro right after the `#+name` starts a recipe, as `##` does.** "Right after" means
in the unbroken row of `#words` that follows the first typed `#+name` on its line. So
`#+sase #plan` and `#+sase #@apollo #plan` have a recipe. `#+dev M4 #plan`,
`#plan #+dev`, and `#+dev #123` do not.

Once a note has a recipe, everything that `##` notes already do applies unchanged:

- The text before `#+name` is the task and the text after it is the recipe, copied
  exactly without the tags that count.
- Macros typed beside tags before `#+name` move to the front in order. Then add macro
  labels whose names aren't already there or in the recipe. Those labels leave the `🏷`
  row.
- Keep `+alias` first unless a typed `+project` leads the recipe or the destination's
  `sase_project:` already names that alias.

Adding the Keep label `#` to the example before import keeps the same split. An ordinary
hashtag counts too. `Buy screws #+dev #errands` files a block with `#errands`, because
Bob knows the shape of a macro and not SASE's list. Nothing starts from it.

Three rules differ without `##`, because nothing can start by accident:

| Case                                            | Without `##`                                       |
| ----------------------------------------------- | -------------------------------------------------- |
| A `#@machine` in prose that does not count      | Ordinary text, with no `apart` problem and no hint |
| Two different `#@machine` tags                  | `two_machines` only when both count                |
| `##plan` after `#+name` with no macro beside it | Ordinary text, as today                            |

`#+name` with no macro after it behaves exactly as today, and so does its
`#@apollo needs ##` hint. Other tag problems on a recipe note without `##` do what they
already do: the task lands in `gkeep.target` with the `⚠️ **KEEP ROUTE:**` row.

> [!decision] label_only = yes Also set `has_recipe` for a project (typed or labeled)
> plus any `label_macro` label. Test an all-label recipe and a URL with just the labels
> `+dev` and `errands` as a task. Add `@apollo` and `@athena` to the latter and expect a
> `two_machines` warning task. Carry `has_recipe` through `TagRead::Problem` so
> `link_note` can't offer that bare URL for clipping. Update the last case in
> `labels_are_tags_for_the_whole_note` for `double_hash` (the label `#plan`). Document
> the label trigger in `docs/gkeep.md`.

## The default machine

The block names `agents.writer`, which is `athena` in Bryan's config. Do not hardcode
`athena`, and add no new setting: `decisions:keep-notes-launch-one-agent` rejected a
second setting because it could disagree with `agents.writer`.

- A counting `#@machine` wins. An unknown one still gives `unknown_machine`.
- With no explicit machine, use the writer's matching `agents.machines` row name. If no
  row matches or the writer is unset, leave the fence bare.
- A written machine stays fixed if the writer changes. `bob agents requests` reads its
  source as `block` when armed, even though the Keep route reports `machine: null` for a
  note that named no machine.
- An empty recipe with no `#@machine` still writes no block.

> [!decision] name_machine = without_hash Use the default machine only when
> `!tags.agent`. The `sync` and drill fixtures below then keep their bare `sase` fences.

## Steps

### 1. `src/native/gkeep/tags.rs`

- Add `has_recipe: bool` to `NoteTags`: `agent || macro_follows_project(&words)`. The
  new helper finds the first typed `#+name`, then walks the following words while they
  are on the same line and are not `Shape::Text`, and looks for a `Shape::Macro`.
- In `read`, switch from `agent` to `has_recipe` for: the `two_machines` problem, the
  `double_hash` problem, the split, `machine`, and `is_used` for labels. Rename
  `Parts::for_agent` to `Parts::with_recipe`.
- Keep `agent` for the machine's `apart` problem and for `TagRead::agent()`. Leave
  `is_unclear` alone, so an unclear `##` still asks first.
- For a recipe note without `##`, take the machines from `counting()`, not `every()`.
  Give the `#@name needs ##` hint only when there is no recipe.
- `link_note`: return `None` when `has_recipe`. Otherwise `https://… #+dev #plan` would
  turn into a clip and lose its recipe.
- Update the module docs, whose last paragraph says there is no recipe without `##`, and
  the field docs that say "Only with `agent`".

### 2. `src/native/gkeep/route.rs`

- In `Router::load`, match `writer.host()` normalized by `writer_pin::host_slug` against
  row names in `machines.configured()`, as in `require_writer_member`. Store the
  matching name or `None`. A bare `machines.name_of` lookup falls back to the input on a
  miss.
- `Destination.recipe` is `Some` when `tags.has_recipe`. Add the default machine to
  `Destination` as its own field. `lead_rows` uses the named machine, else the default
  when the recipe is not blank.
- Leave `Destination.machine` and `NoteRoute::machine()` as "what the note names". The
  sync handoff and the reports depend on `None` meaning the default.
- In `json`, include `machine` and `recipe` on resolved recipes even with
  `"agent": false`. Derive `task` from the split note. Keep project-only routes free of
  both extra keys.
- `remark()` stays tied to `agent`: nobody asked for an agent on these notes.

`list.rs`, `pull.rs`, `plan.rs`, `stage.rs`, and `sync.rs` need no logic change. Check
two of them by test: a pull run by an agent refuses such a note, because it adds a
`sase` block, and with `gkeep.sync: on` a pull still imports it instead of leaving it
for a sync.

### 3. Tests

In `tags.rs`:

- The reported note, with its four labels and without any: task, recipe
  `#beau #grill #plan`, `agent == false`, no labels left over.
- A table for the rule: `#@apollo` before, between, and after the macros, and as a
  label; a leading macro (`#grill #+bob #plan`); macros with arguments; prose and lines
  after the macros; the three cases above that have no recipe; a closed code fence;
  `##plan` alone and beside a macro; two machines; a machine in prose; nothing before
  the tags.
- Existing expectations that change on purpose: the end of
  `macros_between_the_tags_reach_the_recipe`, `Fix\n#sase #+bob #plan` in
  `the_rules_read_every_example_of_the_plan`, and `#+dev #plan it` in
  `a_project_alone_files_the_whole_note`. In `outcome`, handle drafts and drop the
  blanket `assert!(agent)` on problems. Check `agent()` separately for
  `Fix\n#+dev #plan ##grill` (false) and `Use ## here\n#+dev #plan` (true, still
  unclear).
- In the `nothing_is_lost` property test, guard the whole-task check with
  `!tags.has_recipe`. Drafts must pass the same word conservation checks as agent
  recipes.
- Test that `Fix\n#+dev\n#plan` with no labels stays unsplit. With `label_only` off, a
  bare link with just the labels `+dev` and `errands` stays eligible for clipping.
- `link_note` returns `None` for a link with `#+dev #plan`.

In `route.rs`: the default machine is written, a named one wins, an old machine name
still resolves, and the fence stays bare without a writer or a machine list. Isolate
`a_route_shapes_the_task_it_files` with `TestEnvGuard` and a temporary `BOB_CONFIG_FILE`
so its bare fence doesn't depend on the host. Test `Lab.Home` resolving to `@lab-home`.

In `tests/gkeep_pull_routes.rs`, set `writer: athena` and seed an open `sase.md` in the
test vault so `#+sase` resolves. Compare the exact preview and filed Markdown for the
reported note (no `🏷`, `#agent` or block ID), repeat with `#@apollo`, and check refusal
under `BOB_TEST_AGENT_NAME`. Use the existing `#+dev` destination in
`tests/gkeep_list.rs` to check both routes for `agent: false`, the recipe and `machine`
(null or `apollo`). In `tests/gkeep_sync.rs`, a sync skips the draft and a pull with
sync on imports it. With `name_machine = all`, the bare `sase` fences in
`tests/gkeep_sync.rs` and `tests/cli/gkeep_drill.rs` that come from notes without a
`#@machine` become `sase @athena`.

### 4. Docs and help

- `docs/gkeep.md`: the "Tags" table and "The task and the recipe", "Macros", and
  "Without `##`"; the table of what a pull files, with a new row for `#+name` with a
  macro after it. Update `apart`, `two_machines` and `double_hash`, the link-note
  exception and the JSON `route` example. Explain which machine the block names and show
  the List cell `→ dev.md @apollo` for a draft with an explicit machine and no robot.
- `src/native/gkeep/cli.rs`: the `pull` help says that the text after `#+name` becomes
  the block "with a ## tag". Add the macro case.
- In `docs/guides/launch-an-agent-from-your-phone.md`, explain that omitting both `##`
  and its Keep label `#` lets a pull file the example's recipe without starting an
  agent.

### 5. Decision records

> [!decision] record_rule `keep-notes-launch-one-agent` says that a pull obeys `#+name`
> alone, which this change makes false. Through `/sase_memory_write`, add the strand
> `sase/memory/decisions/macros-make-a-keep-recipe.md`: the rule above, the default
> machine, the answers to the other two decisions, the rejected alternatives (take only
> the macros and leave the prose as notes; let any macro in the note count; hardcode
> `athena`), the cost, and this plan as evidence. In the old record, add the new one to
> `superseded_by` and a back-link that says claim 2 is retired in part. Change nothing
> else in it. The new record also links `double-hash-launches-a-keep-note`, whose claims
> all stay. Then run `sase memory init`.

### 6. Verify and finish

- Run the focused gkeep tests while working. Run `just docs-gen` after any decision
  edits so it also refreshes `docs/develop/decisions.md`, then `sase tool run check` and
  `just docs-check`.
- Preview the reported note with `bob gkeep pull -d` against the test adapter, never
  live Keep, and compare it with the second screenshot.
- Commit as `fix(gkeep): …`. Do not touch `Cargo.toml` versions or `CHANGELOG.md`.
- Record `sase bead return bob-cli-1ag` with the commit SHA, then close the bead.

Existing tasks stay as filed. With `name_machine = all`, new sync handoffs also spell
out the configured default on nonempty recipes that name no machine.

## Governing decisions

- `decisions:double-hash-launches-a-keep-note`: `##` alone still decides whether an
  agent runs, and its split, macro, and `##name` rules are reused as they are.
- `decisions:keep-notes-launch-one-agent`: a pull still never starts an agent.
- `decisions:task-owned-sase-blocks`: one block, directly under the task line.
- `decisions:machine-owns-agent-request` and `decisions:machine-is-known-by-its-row`:
  `agents.writer` is the default, written as its row's name.
