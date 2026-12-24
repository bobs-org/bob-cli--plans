---
tier: tale
title: Launch agents from Google Keep notes with `##`
goal:
  A Google Keep note with a typed `##` or the Keep label `#`, plus a `#+project`, starts
  one agent. Everything after `#+project` is its recipe, macros included, whether they
  were typed or are only labels. `#sase` no longer starts anything.
size: medium
decisions:
  label_macros:
    ask: Should a macro that is only a Keep label run, as if you had typed it?
    default: true
    why:
      Ignoring a `plan` label starts unsupervised work; a stray label only adds one word
    answer: true
  ask_unclear:
    ask:
      Should Bob ask on the note's title when it is unclear whether a typed `##` is a
      tag?
    default: true
    why:
      A launch can't be taken back, and filing the note silently would hide the mistake
    answer: true
  ask_double_hash:
    ask: Should Bob ask on the title when a recipe has a word like `##grill`?
    default: true
    why: SASE runs no macro for it; today that started bob-cli-15w without its plan
    answer: true
  drop_sase:
    ask: Should `#sase` stop starting agents as soon as this ships?
    default: true
    why: You asked for `##` instead of it, and one trigger needs half the rules
    answer: true
  record_rules:
    ask:
      Record the `##` rules as a decision and mark the old Keep record partly
      superseded?
    default: false
    memory:
      - decisions
    answer: true
proposed_by: bbugyi200.apollo.research.bob-cli-15x.plan
proposed_with: claude/opus
bead: bob-cli-15x
decided_by: reviewer
decided_via: mobile
create_time: 2026-12-24 13:32:48
status: wip
---

- **BEAD:**
  [bob-cli-15x](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-15x/README.md)

# Plan: Launch agents from Google Keep notes with `##`

## What changes for Bryan

Both of your screenshots start one agent with the recipe `#grill #plan`, and the task is
`foobar` with the note `Some note..`:

```text
foobar
- Some note..

#+sase #grill #plan ##
```

- **`##` says whether an agent runs.** Type it, or give the note the Keep label `#`.
  Keep names a chip after the hashtag without its first `#`, so `##` shows up as `#`.
- **`#+project` says where the recipe starts.** The text before it is the task. The text
  after it is the `sase` block, without Bob's own tags.
- **Macros work typed or as labels.** A `plan` label counts as `#plan`.
- **When Bob is unsure, he asks on the note's title** and starts nothing.

Swapping the word alone would not work. Your macros sit between `#+sase` and `##`, so
today's code would treat the whole note as the task and send an empty recipe.

This plan follows
`research:202612/keep_double_hash_launch_trigger/keep_double_hash_launch_trigger__final.md`.
That report was written after you started this task, so you have not reviewed it.

## Changes to your request

| You asked for                             | This plan does                                                                                    | Why                                                 |
| ----------------------------------------- | ------------------------------------------------------------------------------------------------- | --------------------------------------------------- |
| The note is labeled `##`                  | Accepts the labels `#` and `##`                                                                   | Keep names the chip `#`                             |
| `##` anywhere                             | A label always counts. A typed `##` counts when it ends its line or stands beside another `#word` | A pasted `## Goals` heading must not start an agent |
| All text after `#+<project>` is the block | The same, without `##`, `#@machine` and a repeated `#+project`                                    | They would reach the agent as text                  |
| Macros expand, label or not               | Typed ones are copied. Ones that are only labels go in front                                      | See `label_macros`                                  |
| _(not covered)_                           | Asks about `##grill`                                                                              | See `ask_double_hash`                               |

## The rules

A _word_ is separated by whitespace or zero-width characters, as today. Lines are the
title, the body lines, and the checklist items. Nothing inside a closed code fence is a
tag. An unclosed fence is ordinary text.

1. **A typed tag counts** when it is the last word on its line, or when the word before
   or after it on that line is a `#word`: `##`, `#+name`, `#@name`, `#name`, `#!name` or
   `##name`. `#123` is not one. This applies to `##`, `#@machine` and repeats of
   `#+name`. The first `#+name` always counts.
2. **A note asks for an agent** when it has the label `#` or `##`, or a typed `##` that
   counts. `` `##` ``, `##.` and `###` are ordinary text.
3. **A `##` that does not count** is a heading when it is the first word of a line
   without a `#+name`. Headings are text. Any other one is unclear: if the note has a
   `#+name` and nothing else asks for an agent, the problem is `apart`,
   `Put ## and #+sase together`. Once something else asks, unclear ones stay as text.
4. **The first typed `#+name` splits the note.** Tags that count are cut out on both
   sides and their gaps closed. A line that held only cut tags disappears. Everything
   else is copied exactly. If `#+name` is only a label, all the text is the task.
5. **A macro typed beside Bob's tags belongs to the recipe,** even in front of `#+name`.
   "Beside" means an unbroken run of `#words` on one line that holds a tag that counts.
   So `#plan #+sase ##` gives the recipe `#plan`.
6. **Label macros.** On a note for an agent, a label shaped like a macro name
   (`[a-z_][a-z0-9_]*`, with `/` between parts) becomes `#name`, unless the recipe
   already has that macro, with or without arguments. Macros from rules 5 and 6 go at
   the front of the recipe, behind a leading `+project`, in the order found. Labels used
   this way leave the `🏷` line. `Work` and `to do` stay on it.
7. **`##name` in the recipe, or beside Bob's tags in front of it, is a problem:** kind
   `double_hash`, title `Write #grill, not ##grill`, naming the macro without arguments.
   It covers `##+name` and `##@name` too. A label named `#grill` is the same problem,
   and then the hint says to rename the Keep label to `grill`.

These stay as they are: different `#+` or `#@` names anywhere are still `Two projects`
or `Two machines`. A `#@machine` that does not count and is not a label is `apart`.
Without `##`, a note is only filed by its `#+name`, and `#@machine` stays in the text.

> [!decision] label_macros = no Skip rule 6. All labels that are not Bob's tags stay on
> the `🏷` line, so a note whose macros are only labels starts an agent with an empty
> recipe.

> [!decision] ask_unclear = no In rule 3, an unclear `##` is ordinary text, and the note
> is filed by its `#+name`.

> [!decision] ask_double_hash = no Skip rule 7. `##grill` is copied into the recipe as
> text.

> [!decision] drop_sase = no `#sase`, typed or as the label `sase`, means the same as
> `##` in every rule. Messages and docs name only `##`, with one line in `docs/gkeep.md`
> about the old spelling.

### Test cases

`/` is a line break. I ran a throwaway Python model of the rules on these. All of them
go into the Rust table test.

| Note                                                | Labels                                   | Result                                        |
| --------------------------------------------------- | ---------------------------------------- | --------------------------------------------- |
| `foobar / - Some note.. / / #+sase #grill #plan ##` | `#`, `+sase`, `grill`, `plan`; also none | Recipe `#grill #plan`                         |
| The same without `##`                               | all four                                 | Recipe `#grill #plan`                         |
| `foobar / - Some note..`                            | all four                                 | Recipe `#grill #plan`                         |
| The same as row 2                                   | all but `#`                              | Filed in `sase`, no agent                     |
| `Fix / ## #+tailnet #@apollo #plan Check first.`    | –                                        | On apollo, `#plan Check first.`               |
| `Fix / #+sase #plan #@apollo ##`                    | –                                        | On apollo, `#plan`                            |
| `Fix ## / It pages twice. / #+sase #plan`           | –                                        | Task `Fix`, `It pages twice.`; recipe `#plan` |
| `Fix / #+sase #plan / ## / Go on.`                  | –                                        | `#plan`, newline, `Go on.`                    |
| `Fix / #+sase #plan / ## Details / Check X`         | `#`                                      | `#plan`, then the heading and its text        |
| `Design / ## Goals / Ship it / #+bob`               | –                                        | Filed in `bob`, whole text kept, no agent     |
| `Use ## instead of the old tag / #+sase`            | –                                        | Asks: `Put ## and #+sase together`            |
| The same                                            | `#`                                      | Starts; the first line stays whole            |
| `## Fix the pager #+sase`                           | –                                        | Asks                                          |
| `Rename / #+bob-cli ##grill ##plan`                 | `#`, `+bob-cli`, `#grill`, `#plan`       | Asks: `Write #grill, not ##grill`             |
| `Fix / #grill #plan #+sase ##`                      | none; also all four                      | Task `Fix`, recipe `#grill #plan`             |
| `Fix / #plan ##`                                    | `+sase`                                  | Task `Fix`, recipe `#plan`                    |
| `Reboot #@Apollo first / #+bob ##`                  | –                                        | Asks: `Put ## and #@Apollo together`          |
| `Fix / #+bob +sase Go ##`                           | `plan`                                   | `+sase #plan Go`                              |
| `Fix / #+tailnet Go ##` (an alias)                  | `plan`                                   | `+tailnet #plan Go`                           |
| `Fix / #+bob #research_swarm:: look into this ##`   | `research_swarm`                         | `#research_swarm:: look into this`            |
| `Fix / #+bob go ##`                                 | `Work`, `to do`, `plan`                  | `#plan go`; `🏷 Work, to do`                  |
| `#+bob #plan Speed up the import. ##`               | –                                        | Task `Speed up the import.`                   |
| `Fix / #sase #+bob #plan`                           | –                                        | Filed in `bob`, no agent                      |
| `Tell them ##`                                      | –                                        | Hint `## needs #+project`                     |

One false alarm remains: `Explain ##` with `to people using #+bob` on the next line
starts an agent. That is the price of "anywhere".

## Where this plan goes beyond the report

I checked the report against the code. Its main claims hold. These points differ:

| Report                                         | What I found                                                                                                                                | Effect                                             |
| ---------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------- |
| Text before `#+name` is always the task        | `#plan #+sase ##` without a `plan` label would lose the macro silently, the very failure the report warns about                             | Rule 5                                             |
| The adapter skips labels with a `deleted` time | gkeepapi writes `deleted: now` into the cache for any label it could not look up yet. Skipping those would drop real labels after a restart | Tell the server's rows from the cache's; see below |
| `sync.rs` waits on the later time              | `is_stuck` in `plan.rs` also reads `edited`. An old note you label today would be called stuck at once                                      | Both use one helper                                |
| Code fences hide only `##`                     | A fenced `#@apollo` or `#+name` would still count                                                                                           | No tag counts in a closed fence                    |

## What to build in bob-cli

**`src/native/gkeep/tags.rs`.** Implement the rules in this one reader. `main_group`
goes away. A note without an agent keeps today's cutting of its `#+name` byte for byte.
New hints: `## needs #+project` and `#@apollo needs ##`. The `apart` hint says how to
fix it: end a line with `##`, or add the label `#`. Update the module comment.

**`src/native/gkeep/marks.rs`.** Add the shape `Write #\S+, not ##\S+`.
`Put ## and #+x together` already matches.

**`scripts/gkeep_adapter.py` and `model.rs`.** Leave what is sent to Google alone, as
the sharing patch does.

- Report `updated` beside `edited`. In Rust it is an optional field with a default. One
  `KeepNote` helper returns the later of the two times. The two-minute wait and
  `is_stuck` use it. The text `edited in the last 2 minutes` stays.
- gkeepapi 0.17.1 ignores `deleted` when it loads a note's `labelIds`. Patch
  `NodeLabels._load`, guarded by the version check like the other patches, to skip rows
  with a real `deleted` time (later than 1970). In `save_state`, set `deleted` back to
  zero on the `labelIds` rows of the dump: Bob never removes a label, so gkeepapi's
  stamp there only means "not looked up yet". Mind the trailing boolean in that list.
- Do not raise `_STATE_GENERATION`. That would make every machine download all of Keep
  again. A label removed before the upgrade may count until its note next changes, and
  rollout step 3 would show it.

**`src/native/gkeep/sync.rs` and `cli.rs`.** Replace the `#sase` messages (`no ## tag`)
and the help text.

**`src/native/gkeep/render.rs`.** Escape the `#` of a label in `label_child`. The
request snapshot reads `🏷 #grill, #plan` as two task tags and hands the agent `🏷 ,`.
Reuse `escape_tag_hashes` from `task_text_escape.rs` on the joined line, and keep
today's escape of request tags.

## Tests

- **`tags.rs`:** test the empty-recipe bug first. Add the table above, fences, checklist
  items, zero-width characters, and an indented line behind a cut tag. Existing tests
  that encode the old rules change on purpose, each to a stated new result.
- **`nothing_is_lost`** needs a new claim: every word is in the task, in the recipe, or
  is a tag of Bob's, in its old order apart from macros moved to the front. A word that
  is not in the note comes from a label.
- **`tests/cli/gkeep_drill.rs`:** both screenshots from Keep to `bob agents requests`,
  comparing the exact block text. Checking only the mode would miss a leftover `##`.
  Also: adding or removing a label after the handoff starts nothing.
- **`some_notes_never_start_an_agent`:** its `apart` note begins with the tag, which
  would now be a heading. Reword it to put `##` inside the sentence.
- **Waiting:** an old `edited` with a fresh `updated` waits, and is not stuck.
- **Adapter self-test:** a label the server deleted is gone, also after a reload. A
  label whose name arrives on a later page survives a save and a reload. An upload is
  unchanged for a note without deleted labels.
- **The rest:** `gkeep_sync`, `gkeep_list`, `gkeep_pull_routes`, `gkeep_queue`,
  `route.rs` and `marks.rs` move to `##`. The test note builder gets `updated`.

Use only `BOB_GKEEP_ADAPTER` and synthetic notes. No agent runs a live `login`, `list`,
`pull` or `sync`, or edits the vault. Finish with `sase tool run check`,
`just check-adapter` (the adapter self-test is not part of `check`) and
`just docs-check`.

## Docs

Read `docs.md` through `/sase_memory_read` first. Update:

- `docs/gkeep.md`: Tags, what a pull does, tag problems with `double_hash`, sync, and
  the JSON samples.
- `docs/guides/launch-an-agent-from-your-phone.md`: `##` in the examples, and that Keep
  labels are named without the first `#` (`#`, `+sase`, `plan`).
- `docs/guides/drain-google-keep.md`, `docs/agents.md`,
  `docs/reference/configuration.md` and `docs/reference/json-outputs.md`.
- `docs/reference/cli/gkeep.md` through `just docs-gen`.

In the `chezmoi` repository, opened with `/sase_repo`, change `#sase #+project` to
`## #+project` in the comment above `gkeep.sync` in `home/dot_config/bob/config.yml`.
Change no setting. Clients need nothing: `sase`, `sase-bob`, `bob-plugins` and
`bob-mac-capture` do not know the tag.

Commit bob-cli as `feat(gkeep)!:`, because the trigger and the hints change. Do not
touch the `Cargo.toml` version or `CHANGELOG.md`
(`decisions:bob-cli-releases-ride-a-daily-train`).

## Decisions that govern this plan

- `decisions:keep-notes-launch-one-agent`: this plan replaces claim 1, that tags count
  as a group, and the `#sase` wording in claim 2. It rejected tags "anywhere" because a
  note about the tags would launch, and text after `#+name` because `#sase` could end up
  inside. Rules 1, 3 and 4 answer both. Claims 3 to 7 stay: one agent per note, only the
  `agents.writer` host, and receipts decide.
- `decisions:task-owned-sase-blocks`: Bob still treats the block as opaque. He checks
  only the shape of a label, never SASE's list of macros.
- `decisions:machine-owns-agent-request`: unchanged.

> [!decision] record_rules Use `/sase_memory_write`. Add one record to the decisions web
> with the rules above, the reasons, and what they cost. Mark
> `keep-notes-launch-one-agent` as `superseded-in-part` with a back-link and leave its
> text alone. Run `sase memory init`, then `just docs-gen`.

> [!decision] record_rules = no Change no memory. The old record then still describes
> `#sase` tag groups. Follow the declined-change rule in `/sase_memory_write`.

## After it lands: steps for Bryan

The coder repeats these in the final answer and runs none of them.

1. Install the new bob on athena, apollo and the Mac. Check with
   `scripts/dev/bob-host-currency --commit <sha>`. **Do not use `##` before that:** an
   older bob files such a note as an ordinary task and archives it.
2. Run `chezmoi apply` on apollo. The report found `gkeep.sync` still off there.
3. Run `bob gkeep list`. Retag waiting notes that still say `#sase`, and look for a 🤖
   you do not expect.
4. Test the wait with a private note that you left alone for three minutes. Add the
   labels `#` and `+nosuch`, which is no project, so nothing can start. Run
   `bob gkeep sync -d -i REF` on athena at once.
   - `edited in the last 2 minutes`: the wait works.
   - `No project "nosuch"`: Keep does not report label changes in time. Until that is
     fixed, add the label `#` last. The fix is to hand over a labeled note only after
     two runs in a row saw the same labels.
5. Remove the label `#` and preview again. It should say `no ## tag`.

**Keep in mind:** a launched note's text and pictures go to the project's bead, and some
beads are public. A shorter trigger makes that easier to forget.

## Delivery

As the last step, record the return for the sponsoring bead, then close it through
`/sase_final` with `bead_action: "close"`:

```bash
sase bead return bob-cli-15x -o done \
  -s "<one line: what now works>" \
  -v "Tag a private Keep note with ## and #+nosuch, wait two minutes, then run bob gkeep sync -d -i REF on athena: it names the unknown project" \
  -e <this plan's ref or the commit SHA> \
  -e research:202612/keep_double_hash_launch_trigger/keep_double_hash_launch_trigger__final.md
```
