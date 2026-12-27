---
tier: epic
title: Name any row under a task, and keep that name when it becomes a task and back
goal: "A requirement or nested note can carry an ordinary ^id that capture, promote,
  demote, recurrence, and moves all keep intact, so a link such as [[db#^empty-input]]
  keeps opening the same work while it changes from requirement to task and back.

  "
decisions:
  dropped_fields:
    ask: What should demoting do with a task's priority, schedule, and type?
    choices:
      drop:
        The preview lists each one, then Bob removes them; about 389 of 690 open tasks
        qualify
      refuse:
        A task that has any of them can only be merged, so very few tasks can be demoted
    default: drop
    why:
      A requirement cannot hold them, and nearly every backlog task has a priority or
      schedule
    answer: drop
  pomodoro_links:
    ask: Which Pomodoro links should stop a task from being demoted?
    choices:
      any_day: One link on any day keeps it a task; you can still merge it
      today_only:
        Only today's links count; older sessions would then link to a requirement
    default: any_day
    why: Recorded time belongs to a task, and merge already covers tasks with history
    answer: any_day
  nested_id_strand:
    ask:
      'You asked for this: add a "Nested Block ID" glossary strand, with "local block
      ID" as an alias?'
    default: false
    memory:
      - glossary:nested-block-id
    answer: true
  req_strand_fix:
    ask: Correct the Task Requirement strand's list of what Bob writes to a requirement?
    default: true
    memory:
      - glossary:task-requirement
    corrects: The only Bob writes are drop
    answer: true
  decision_records:
    ask: Write two decision records, and mark the two older records they partly replace?
    default: false
    memory:
      - decisions:nested-ids-are-obsidian-block-ids
      - decisions:demote-moves-merge-retires
      - decisions:filing-a-task-goes-through-bob
      - decisions:task-reqs-are-met-with-their-task
    answer: true
phases:
  - id: safe-cli
    title: One in-use check, and four CLI bugs fixed
    depends_on: []
    size: medium
    description:
      'safe-cli: add one case-insensitive "IDs in use" check in bob-cli, then fix the
      recurrence reset copy (fused lines, copied note IDs) and task split (cross-note
      clashes, duplicate IDs), with vectors and contract docs.'
  - id: safe-plugins
    title: The same rules in Obsidian, with link repair
    depends_on:
      - safe-cli
    size: medium
    description:
      "safe-plugins: port the split and recurrence fixes to the JavaScript twins, make a
      cross-note Ctrl+Shift+T repair links in every note, and repair links to nested
      rows when a task is promoted to a project."
  - id: capture-ids
    title: "Capture: ^ names the row it ends"
    depends_on:
      - safe-cli
    size: medium
    description:
      "capture-ids: let a trailing ^id name any requirement or nested note in task
      drafts, open the ID prompt for that row on a lone ^, and refuse clashes with a
      free name. Breaking grammar change."
  - id: mac-prompt
    title: Prove the Mac prompt on nested rows
    depends_on:
      - capture-ids
    size: small
    description:
      "mac-prompt: record the new bob answers as fixtures and test that the capture
      panel's ID prompt names the nested row itself, with no new parser in Swift."
  - id: name-rows
    title: Name a requirement from the Copy card and Ctrl+6
    depends_on:
      - safe-plugins
    size: small
    description:
      "name-rows: offer the Copy card's B row on an unnamed requirement as it is for a
      note, and make Ctrl+6 refuse a name that differs only in case."
  - id: demote-plan
    title: Demote planner, refusals, and contract
    depends_on:
      - safe-cli
    size: medium
    description:
      "demote-plan: write docs/task-demote.md and the pure planner that moves a task
      back to its row or under a chosen task with its IDs, including every refusal and
      shared vectors."
  - id: demote-cli
    title: bob task demote
    depends_on:
      - demote-plan
    size: medium
    description:
      "demote-cli: add the bob task demote command with preview, JSON report, guarded
      writes, completion, docs, and a two-machine sync test."
  - id: bring-back
    title: Ctrl+Shift+T brings a task back
    depends_on:
      - safe-plugins
      - demote-cli
    size: medium
    description:
      "bring-back: open a Bring back card with Ctrl+Shift+T on the row a promotion left,
      show bob's dry run, write through bob task demote, and offer Undo."
  - id: send-demote
    title: Alt+Enter on the Send card
    depends_on:
      - bring-back
    size: small
    description:
      "send-demote: let Alt+Enter on a task row of the Ctrl+Shift+M picker demote
      instead of merge when bob allows it, and say why when it does not. Enter still
      merges."
  - id: req-marks
    title: A diamond on links to requirements
    depends_on: []
    size: small
    description:
      "req-marks: draw the requirement diamond in front of a link whose target is a
      requirement, with the same states and limits as the task link ring."
  - id: memory
    title: Glossary strand and decision records
    depends_on:
      - capture-ids
      - demote-cli
      - send-demote
    size: small
    description:
      "memory: write the memory changes the approved decisions allow, checked against
      what actually shipped, and republish."
  - id: round-trip
    title: Follow one link through the whole trip
    depends_on:
      - mac-prompt
      - name-rows
      - send-demote
      - req-marks
    size: medium
    description:
      "round-trip: add a real-Obsidian test that follows one pasted link before
      promoting, after promoting, and after bringing it back, in one note and across
      two, and fix what it finds."
proposed_by: bbugyi200.athena.research.bob-cli-18w.plan
proposed_with: claude/opus
parent_bead: bob-cli-18w
decided_by: reviewer
decided_via: tui
create_time: 2026-12-27 13:49:10
status: wip
---

- **PROMPT:**
  [prompts/202612/nested_block_ids.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/nested_block_ids.md)

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                                         | Why                                                                                |
| ------------ | ---------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| derives-from | [research:202612/nested_block_ids/nested_block_ids__final.md][1] | The lead report recommends plain ^id, six safety fixes, and a new bob task demote. |

[1]:
  https://github.com/bobs-org/bob-cli--research/blob/HEAD/202612/nested_block_ids/nested_block_ids__final.md

<!-- sase:links:end -->

# Plan: Name any row under a task, and keep that name

This plan delivers bead `bob-cli-18w` and follows the lead report,
`research:202612/nested_block_ids/nested_block_ids__final.md`.

## What changes for you

```text
1  a requirement                          2  promoted
- [ ] #task Ship import ^ship             - [ ] #task Ship import ^ship
    - [ ] Accept an empty file ^empty-input   - [>] [[#^empty-input|Accept an empty file]]
        - Example from support ^sample    - [ ] #task Accept an empty file ^empty-input
                                              - Example from support ^sample

3  brought back: the same as 1            Links to ^empty-input and ^sample never changed.
```

- `^foo` at the end of a requirement or nested note names that row. No new syntax.
- `Ctrl+Shift+T` promotes a row, and the same key on the row left behind brings it back.
- `bob task demote` does the same from the command line.

## Changes to the request

| You asked for                 | This plan does                                | Why                                                                      |
| ----------------------------- | --------------------------------------------- | ------------------------------------------------------------------------ |
| New syntax such as `@foo`     | Plain `^foo`                                  | It never touches the parent's ID, and only `^` works in an Obsidian link |
| IDs local to one task         | Unique in the note, ignoring case             | `[[bob#^docs]]` cannot say which task it means                           |
| Resolve duplicates on promote | Only when the row enters another note         | Within one note a promotion adds no ID                                   |
| The term "local block ID"     | "Nested Block ID", with your term as an alias | "Local" would teach the wrong scope                                      |
| Demote any task               | Only a task nothing uses _as a task_          | A Pomodoro or dependency cannot point at a requirement                   |
| –                             | Six existing bugs are fixed first             | Naming more rows would trigger them                                      |

A plan holds five decisions at most, so two of the report's questions are settled here
with its defaults. Send feedback to change either:

- **Enter on the Send card keeps merging**, and `Alt+Enter` demotes (`send-demote`).
- **The diamonds are included** (`req-marks`). Nothing depends on that phase except the
  final test, so it can be dropped.

**Please turn on `nested_id_strand` when you approve.** Your task asks for this glossary
strand, so I recommend it. It starts switched off only because SASE could not match my
quote of your request to text you typed: it reached me through the research swarm.

## What I checked in the code

Most of the report holds. I reproduced these on throwaway vaults with the installed
`bob`:

- Capture writes `^ship` on a requirement and on a note beside an existing `^ship`,
  accepts `^Ship` as well, and writes a lone nested `^` into the note.
- Splitting one of two rows named `^dup` succeeds and leaves two `^dup`.
- `strip_trailing_id` in `src/native/task_recur/spawn.rs` drops the line ending, and
  `reset_req_branch` strips IDs from requirement lines only.
- `src/native/task_split/plan.rs` reuses an anchor without looking at the destination.

Three points differ from the report or go beyond it:

1. **The recurrence bug has a second copy.** `145c-task-recur-planner.js` in
   bob-ledger-tools also strips only requirement lines. `safe-plugins` fixes it.
2. **Today's nested prompt moves the ID to the parent.** For a nested row,
   `block_id.owner_line` and `block_id.splice` name the owner's line, and the Mac shows
   "on 'owner task'". `capture-ids` must return the row's own line, which the Mac
   already treats as an ordinary prompt.
3. **"Same bytes" needs a limit.** Promotion already drops a note's leading date stamp
   and inline fields, and files notes in canonical order. The guarantee covers a
   requirement branch already in canonical order, and a note without a stamp or fields.

`bob-cli-18t`, which the report says to wait for, has landed its Mac fix (`7be56645`).
`bob-cli-18s.1.4` (named templates in the capture panel) is still running, so
`capture-ids` rebases on it and takes the next free grammar revision. That is 65 today.

## Rules for every phase

- **One name rule.** An ID is in use when any live row of the note ends in it, ignoring
  case. Frontmatter and code fences don't count. Bob checks only the rows it is about to
  write. It never scans the vault for old duplicates and never adds an ID to a nested
  row by itself.
- **A free name** starts with the owner's ID (`^export-docs`), then falls back to a
  number (`^docs-2`). Moves and promotions into another note keep today's number suffix.
- Update the contract page and shared vectors in the same commit as the behavior. Rust
  owns the vectors, and the plugin twins copy them.
- Run checks through `sase tool run check` in bob-cli and `npm test` in bob-plugins.
  After a plugin change, run `bob plugins sync`. Mac changes use
  `Scripts/macos-ci-check` through `/sase_monitor`.
- Never edit the Bob vault, `Cargo.toml` versions, or `CHANGELOG.md`.

Governing decisions: `decisions:capture-sigils-say-where-what-how`,
`decisions:task-block-anatomy`, `decisions:task-reqs-are-met-with-their-task`,
`decisions:requirements-carry-their-birth-minute`,
`decisions:filing-a-task-goes-through-bob`, `decisions:sync-merges-task-blocks`,
`decisions:task-deps-are-depends-on-links`,
`decisions:bob-owns-recurring-occurrence-spawn`,
`decisions:mac-capture-is-a-thin-client`,
`decisions:capture-keystrokes-have-latency-budgets`, and
`decisions:bob-cli-releases-ride-a-daily-train`.

## Phase `safe-cli` (bob-cli)

1. **Shared check.** Add one helper that maps each live ID in a note, folded to lower
   case, to its spelling and lines. Build it on `block_ids_in_markdown`, which already
   skips fences. Use it in split, and in `rename_fragments` and
   `next_available_block_id`, so `bob task move` also sees `^QA` and `^qa` as a clash.
   Capture's move bullets keep refusing on a clash.
2. **Recurrence.** Keep the line ending when an ID is stripped. In a reset copy, strip
   the live ID from every row, notes included, but not inside fences. The closed
   occurrence keeps its IDs. A subtree that moves intact keeps its IDs too.
3. **Split into another note.** Run the promoted task and everything under it through
   `rename_fragments` with the rename policy, then repair links with the new names. Add
   `renamed_block_ids` to the JSON report, and a line to the human one.
4. **Split a duplicated ID.** When an ID on a selected row, or on a row that travels
   with it, appears elsewhere in the note, refuse with `split_duplicate_id`. Name both
   lines and suggest renaming one. Count only live rows, so an `^id` inside a fence is
   ignored.

Tests: new SP vectors for each split case, recurrence tests with a named requirement
plus a dropped step (LF and CRLF), and a CLI test that writes across two notes and
checks links in a third. Docs: `task-split.md`, `task-move.md`, `recurring-tasks.md`.

## Phase `safe-plugins` (bob-plugins)

1. Port the in-use check and copy the new vectors. Apply them in
   `257-task-split-apply.js` and `259-task-split-req-carry.js`.
2. **Repair links after a cross-note split.** Reuse `rewriteTaskMoveBlockLinks` for
   every note that links to a moved ID, with renames applied. The writes join the
   existing guarded transaction in `656-task-split-persist.js`, so rollback and Undo
   cover them.
3. **Promotion to a project.** `667-plugin-project-promotion.js` collects backlinks only
   for the task's own ID. Collect them for every ID that moves into the project note,
   and point them there. Check that reversing a project
   (`666-project-reversal-rewrites.js`) brings the links back, and fix it if it doesn't.
4. **Recurrence twin.** Strip note IDs from the reset copy in
   `145c-task-recur-planner.js`, and test that lines stay separate.

The split notice names any rename, for example `^first-req is now ^first-req-2`.

## Phase `capture-ids` (bob-cli)

```text
@db
- Ship import ^ship
  - [ ] Accept an empty file ^empty-input
  - Morgan asked for this ^why
```

| On a nested row                             | Result                                                                                             |
| ------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `^id` at the end                            | Names that row, in a single task, a list, an existing task, or a new project                       |
| A lone `^` at the end                       | `capture-parse` reports `block_id` as missing, and the prompt suggests names from that row's words |
| `:id`, or a lone `:`                        | As today. `:` plans a task, and a requirement cannot be planned                                    |
| `\^id`                                      | Literal text, as on a task line                                                                    |
| Under `@route#section`                      | As today: literal text and no prompt                                                               |
| A drawer title, or a row holding only `^id` | As today                                                                                           |

- Lone `^` on the parent line keeps its current meaning.
- `block_id.owner_line` is the nested row's own line, `splice` inserts in place, and
  `used` lists the note's IDs and the draft's other IDs.
- A clash with the draft or the note is refused before any write, for example
  `^docs is already used in db (line 12); try ^export-docs`. One draft with several
  clashes names each line.
- The checks run in `capture-parse`, `--dry-run`, and the commit from one function.
  Remove the refusals that told you to move a nested `^id` to its task.
- Mark the commit with `!`. Update `docs/capture.md` and the spans and help it
  generates.
- Per the latency decision, show `scripts/dev/bench_capture` before and after for the
  parse, complete, and dry-run lanes. The note's IDs must come from warm state.

## Phase `mac-prompt` (bob-mac-capture)

Add recorded `bob` answers for a nested `^` in each draft kind to `fake-bob`. Test that
the prompt opens for the row, suggests names from its text, inserts on that line, and
announces `Inserted ^why` without naming another task. Remove Swift code only if no
`bob` answer can reach it any more; the nested `:` prompt still names the owner. Any
wrong wording that comes from `bob` is fixed in bob-cli.

## Phase `name-rows` (bob-plugins)

- **Copy card.** `copyCardBulletIsNoteBullet` rejects every checkbox row. Accept an open
  or dropped requirement under a task, so `B` names it first and then copies the link,
  as it does for a note. A checklist row inside a drawer keeps today's behavior.
- **Ctrl+6.** Refuse a new name that matches another row's ID in any case. Changing only
  the case of a row's own ID stays allowed.
- Suggestions come from the row's words, without its birth minute.

Update `docs/copy-card.md` and `docs/block-id-prompt.md`.

## Phase `demote-plan` (bob-cli)

Write `docs/task-demote.md` first, then a pure planner in `src/native/task_demote/`. It
shares merge's source checks and requirement layout, and move's rename, indentation, and
link repair. It must not copy them.

**Where the task goes**

| Case                                             | Result                                                                                                                                                |
| ------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| One open task holds a `[>]` row that links to it | Replaces that row                                                                                                                                     |
| Several do                                       | `demote_home_ambiguous`, listing each; choose with `--into`                                                                                           |
| None does                                        | `demote_no_home`; choose with `--into`                                                                                                                |
| `--into <task>`                                  | Becomes the last requirement of that task, which files its loose notes as any first requirement does                                                  |
| `--row <note:line>`                              | Replaces that exact row, which must hold only a link to the task. This is the only way a plain link bullet is replaced, and it turns back into a note |

**What happens to each part**

| Part                                       | Result                                                                         |
| ------------------------------------------ | ------------------------------------------------------------------------------ |
| ID, nested IDs, notes, nested requirements | Kept, one level deeper                                                         |
| `**Notes**` header                         | Removed; its notes stay. Other drawers become ordinary notes                   |
| Schedule, Rotten, and other logs           | Travel along, and become logs again on the next promotion                      |
| Priority, schedule, type, lane, freshness  | Removed, and reported one by one                                               |
| Birth minute                               | The one on the `[>]` row; in a new home, the normal rule for a new requirement |
| Generated "linked from" line               | Removed; Bob rebuilds these                                                    |

In another note, a clash gets a number suffix, and links in every note follow.

> [!decision] dropped_fields = refuse A task with a priority, schedule, or type is
> refused with `demote_has_fields`, which names them.

**Refusals.** Nothing is written. Each one names the reason and says that a merge still
works, where it does:

- a Pomodoro links to the task;
- it has a dependency or relation in either direction;
- it has an agent link, an `#agent` tag, a SASE recipe, or a Work Log;
- it is recurring, `^prj`, a reading, an event, an email, a question, or a `#gtd` row;
- it is closed, holds an open nested task, or its new owner is closed or recurring;
- its new owner is inside it, or the depth would pass 16;
- it goes back to a note but has requirements.

> [!decision] pomodoro_links = any_day Search the ledgers of every daily note, completed
> and struck links included.

> [!decision] pomodoro_links = today_only Search today's ledger only. Say in the docs
> that older session links then open a requirement.

Vectors `DM01` onward cover every row of these tables. A property test promotes and then
demotes generated branches and expects the same bytes, within the limit stated above.

## Phase `demote-cli` (bob-cli)

```text
bob task demote db:empty-input                 back to the row it left
bob task demote db:empty-input --into db:ship  under a task you choose
```

- Options follow `bob task merge`: `--dry-run`, `--format`, `--offline`,
  `--retry-timeout`, plus `-i/--into` and `-R/--row`. Every long option has a short one.
- The preview shows the row as it will read, the notes that come along, the links that
  keep working, and what is dropped. `--format json` carries the same facts: `home`,
  `dropped`, `renamed_block_ids`, `repaired_files`, and every file written, so a client
  can undo.
- Writes use the maintenance lock, guarded batch, scoped commit, and sync that split
  uses. The destination is written first and the task's old lines are removed last.
- `bob task reconcile` right after a demote changes nothing.
- Add shell completion, run `just docs-gen`, and link the page from `task-split.md`,
  `task-merge.md`, and `task-requirements.md`.
- **Sync test:** in `vault_block_merge`, demote on one side while the other side edits
  the same task, edits its old owner, or links the task. Nothing may be lost or doubled.
  A real conflict must be set aside and logged.

## Phase `bring-back` (bob-plugins)

`Ctrl+Shift+T` on a `[>]` row, or on a bullet that holds only a link to a task under the
same owner, opens this card instead of refusing:

```text
 Bring back                                   Ship import
 ──────────────────────────────────────────────────────────
  ◯  Accept an empty file                     ^empty-input
  ↓
  ◇  Accept an empty file                     ^empty-input
     1 note comes along · 2 links still work
     Drops P2 and Jan 6
 ──────────────────────────────────────────────────────────
  ↵ bring back      esc keep the task
```

- Everything on it comes from `bob task demote --dry-run --row`. The plugin decides
  nothing.
- When bob refuses, the card shows the reason, Enter does nothing, and a line points to
  `Ctrl+Shift+M` if a merge would work.
- Save, stale-note, timeout, and Undo handling reuse the Send card's filing code
  (`643-plugin-send-task-filing.js`). Undo restores every note, and the cursor stays on
  the row.
- Without the desktop app or a new enough `bob`, the key keeps today's message.
- Other keys on a `[>]` row, such as `Ctrl+Shift+Enter`, don't change.

Match the look of the existing cards, check light and dark themes in real Obsidian, and
add the page section and keymap entry.

## Phase `send-demote` (bob-plugins)

In the Send card's task list (`Ctrl+Shift+M`, then `+`), Enter merges exactly as today.
The preview strip gains one line: `⌥↵ make it a requirement · keeps ^id`, or the reason
bob gives when it can't. `Alt+Enter` runs `bob task demote --into`. It is off for
drawers, sections, notebooks, and a count above one. Update `docs/send-task.md`.

## Phase `req-marks` (bob-cli docs, bob-plugins)

A link to a requirement gets the diamond already used beside requirements: hollow when
open, slashed when dropped, an arrow when moved out, and filled when met. It follows the
ring's rules in `docs/task-link-marks.md`: only a certain target gets a mark, embeds and
managed lines never do, and the link text doesn't change. Links to notes stay plain.
Extend that contract and its vectors, then the resolver and both renderers in
bob-ledger-tools. Check that a note with many links costs no more to open than before.

## Phase `memory` (bob-cli)

Use `/sase_memory_write`, change only what the answers allow, and republish with
`sase memory init`. Compare each sentence with the shipped behavior first.

> [!decision] nested_id_strand Write `glossary:nested-block-id`, titled "Nested Block
> ID", with the aliases local block ID, req ID, and note ID. It says:
>
> - A trailing `^id` on a requirement or on a note bullet under a task names that row
>   alone, never its owner.
> - It is an ordinary Obsidian block ID, so `[[note#^id]]` opens it, and it must be
>   unique in the whole note, ignoring case.
> - The name stays when the row is promoted, demoted, moved, or switched between
>   requirement and note. Bob renames it only when it enters a note that already uses
>   the name, and then repairs the links. A merge is different: the cancelled original
>   keeps the ID.
> - It makes a row linkable, not plannable. Bob never adds one to a nested row by
>   itself.
>
> Link it to `task-requirement`, `note-bullet`, `task-split`, `task-merge`, and
> `task-link`.

> [!decision] req_strand_fix In `glossary:task-requirement`, add demote to the list of
> what Bob writes: a `[>]` stub becomes `[ ]` again when its task is brought back.
> Change nothing else.

> [!decision] decision_records Write `decisions:nested-ids-are-obsidian-block-ids` (why
> `^id` beat `@id` and `^~id`, and that an ID is an address, not a task identity) and
> `decisions:demote-moves-merge-retires` (demote keeps the ID and moves the task; merge
> keeps the cancelled original; both share one planner). Mark
> `filing-a-task-goes-through-bob` and `task-reqs-are-met-with-their-task` as partly
> superseded.

The records default to off because the report proposed them and you didn't ask for them.
If they stay off, two older records become slightly out of date: one says every filing
goes through `bob task merge`, and one says only drop and carry write to a requirement.

## Phase `round-trip` (bob-plugins)

Extend the real-Obsidian harness behind `scripts/obsidian-task-split-e2e.cjs`, on its
own scratch vault. Paste one link to a requirement and one to its nested note, then
click both:

1. before promoting;
2. after `Ctrl+Shift+T`;
3. after bringing it back.

Repeat with the task promoted into a second note that already uses both names, with a
link in a third note. Check that every link lands on exactly one row, that step 3
matches step 1 byte for byte in the one-note case, and that Undo restores every note.
Take light and dark screenshots of both cards and the marks, and fix what looks wrong.
Record what can't be tested here (mobile) in the phase notes.

## Done when

1. Promote then demote in one note, with no edits between, gives back the same bytes,
   and no other note changes. The limit is the one stated under "What I checked in the
   code".
2. The same trip across two notes leaves every link on exactly one row, from the CLI and
   in Obsidian.
3. No capture, promotion, demotion, or recurrence leaves two equal IDs among the rows it
   wrote, ignoring case.
4. A recurring task with a named requirement and a dropped step keeps its line breaks.
5. A task with a Pomodoro link that counts under `pomodoro_links` is refused with a
   reason, and nothing is written.
6. In real Obsidian, one pasted link works before promoting, after it, and after
   bringing the task back.

## For the land agent

Check the six points above on the landed code, and file the follow-ups below only if
they are still wanted. Then, **before closing this epic**, record the return on the
sponsoring bead:

```bash
sase bead return bob-cli-18w -o done \
  -s "<one line: rows under a task keep their ^id through promote and demote>" \
  -v "<one line: name a requirement, link it, press Ctrl+Shift+T twice, follow the link>" \
  -e <plan-ref-or-URL> \
  -e research:202612/nested_block_ids/nested_block_ids__final.md
```

## Left for later

- Promoting a deeper note by itself. Today it takes the whole note above it.
- Requirements in the `((` link picker.

Not planned: automatic IDs on every row, dependencies or Pomodoro links on requirements,
a capture sigil for demote, or a vault-wide duplicate check.
