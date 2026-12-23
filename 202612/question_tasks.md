---
tier: epic
title: Question tasks that file their answer before they close
goal: "A task typed QUESTION holds one answer bullet that Bryan or an agent can write.
  It becomes Done only after that answer is filed as a record in the question album,
  with links both ways. Agents answer with one command and cannot close the bead without
  it.

  "
decisions:
  close_without_saving:
    ask: Should Done also offer "close without saving" for throwaway questions?
    default: false
    why:
      One rule stays easy to trust, and Cancel or an ordinary task already covers
      throwaways
    answer: false
  starter_topics:
    ask: Which topics should the question album have on day one?
    choices:
      sase_and_bob:
        Adds SASE and Bob under dev with `bob albums update`; most question chats fit
        them
      none_yet: Leaves the album alone; your first closes create each topic
    default: sase_and_bob
    why: 43 of the 71 question-titled chats belong to those two notes
    answer: sase_and_bob
  memory_question_glossary:
    ask: Add the Question Task glossary entry that your first requirement asks for?
    default: false
    memory:
      - glossary:question-task
    answer: true
  memory_glossary_fixes:
    ask: Correct the Task Type and Note Bullet entries that this work makes wrong?
    default: true
    memory:
      - glossary:task-type
      - glossary:note-bullet
    corrects:
      link as needed, while naming a linked entry retypes its open linked tasks. Writers
    answer: true
  memory_decision_record:
    ask:
      Record the file-before-Done decision and mark the seven-zone record partly
      superseded?
    default: false
    memory:
      - decisions:questions-file-before-done
      - decisions:task-owned-sase-blocks
    answer: true
phases:
  - id: record-names
    title: Shorten long record filenames and stop repeating the title in the index
    depends_on: []
    size: small
    description:
      "record-names: cap generated record filenames at a word boundary (fixes
      bob-cli-11w) and drop an index value that only repeats the title."
  - id: question-type
    title: Give Bob a protected question type
    depends_on: []
    size: medium
    description:
      "question-type: add the questions config block, decide what counts as a question
      task, and stop Pomodoro naming from changing its type."
  - id: answer-row
    title: Teach Bob the answer bullet
    depends_on: []
    size: medium
    description:
      "answer-row: add the answer row to the task anatomy, with its zone, shared
      vectors, every transfer path, and the intent digest exclusion."
  - id: answer-command
    title: List questions and write answers from the command line
    depends_on:
      - question-type
      - answer-row
    size: medium
    description:
      "answer-command: add bob questions list and answer, and report question state on
      agent requests without the answer text."
  - id: file-record
    title: File an answer as a linked record
    depends_on:
      - record-names
      - answer-command
    size: medium
    description:
      "file-record: add bob questions file and check, with topic creation, links both
      ways and one form contract for every client."
  - id: close-rule
    title: Refuse Done on every Bob path until the answer is filed
    depends_on:
      - file-record
    size: medium
    description:
      "close-rule: check every open-to-Done change in capture and bob agents accept with
      one shared rule that names the question."
  - id: capture-answer
    title: Answer and close a question from a capture draft
    depends_on:
      - close-rule
    size: medium
    description:
      "capture-answer: accept answer, topic and detail bullets under a question toggle,
      complete them, and return the edit that adds missing ones."
  - id: plugin-row
    title: Draw the answer bullet in Obsidian and protect the type there
    depends_on:
      - question-type
      - answer-row
    size: medium
    description:
      "plugin-row: copy the vectors into each plugin twin, draw the A mark and ANSWERED
      pill, and keep a question's type in every Pomodoro gesture."
  - id: answer-card
    title: Build the Answer Card
    depends_on:
      - file-record
      - plugin-row
    size: medium
    description:
      "answer-card: build the Obsidian card that confirms the answer, picks or creates a
      topic, and files the record through bob."
  - id: close-guard
    title: Open the Answer Card from every Obsidian close
    depends_on:
      - answer-card
      - close-rule
    size: medium
    description:
      "close-guard: put the card between the mail guard and the Took card, hand Accept &
      close to it, and refuse group closes that include an unfiled question."
  - id: agent-answer
    title: Let agents answer with sase bob answer
    depends_on:
      - answer-command
    size: medium
    description:
      "agent-answer: add sase bob answer, tell workers to use it, and show a done
      question bead without an answer as Failed."
  - id: turn-on
    title: Turn question tasks on and document them
    depends_on:
      - capture-answer
      - close-guard
      - agent-answer
    size: medium
    description:
      "turn-on: check every machine, enable the type in chezmoi, add the chosen topics,
      publish the docs and make the approved memory changes."
  - id: mac-draft
    title: Fill in and preview the answer in Mac Capture
    depends_on:
      - capture-answer
    size: medium
    description:
      "mac-draft: apply Bob's draft edit on Return, preview the record, and draw the
      answer row in Bob Mac Capture."
  - id: bead-gate
    title: Let a bead require an answer before a done close
    depends_on: []
    size: medium
    description:
      "bead-gate: add the per-bead answer requirement and the answer receipt to
      sase-core and sase, checked in all three done-close paths."
  - id: require-answer
    title: Require an answer on question beads
    depends_on:
      - bead-gate
      - agent-answer
    size: small
    description:
      "require-answer: mark new question beads in sase-bob and send the receipt with
      each answer, so a done close without one is refused."
proposed_by: bbugyi200.athena.research.bob-cli-13r.plan
proposed_with: claude/opus
parent_bead: bob-cli-13r
decided_by: reviewer
decided_via: tui
create_time: 2026-12-22 20:33:14
status: wip
---

- **PROMPT:**
  [prompts/202612/question_tasks.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/question_tasks.md)

# Plan: Question tasks that file their answer before they close

This plan delivers `bob-cli-13r`. It implements the solution recommended in
`research:202612/question_tasks_answer_then_file/question_tasks_answer_then_file__final.md`.

One rule carries the design:

> **A question becomes Done only after its answer is filed as a record.**

Agents and Bryan can both _answer_, by writing one bullet on the open task. Only Bryan's
close _files_: it confirms the answer, picks a topic, writes the record, links the two
and marks the task Done.

After `turn-on`, the feature is complete in Obsidian, in capture and for agents.
`mac-draft`, `bead-gate` and `require-answer` add to it, and nothing waits for them.

## Changes to the original requirements

These come from the report. Send the plan back if you disagree with one.

| The request said                          | This plan does                                                                            | Why                                                       |
| ----------------------------------------- | ----------------------------------------------------------------------------------------- | --------------------------------------------------------- |
| Closing requires an answer                | **Done** requires one. **Cancel** asks nothing and files nothing                          | A question that stopped mattering needs an honest exit    |
| Closed from Obsidian or the capture panel | The rule covers every path Bob controls, including **Accept & close** and Pomodoro closes | Accept is where most agent answers will be closed         |
| Agents answer questions                   | Agents answer. They never pick the topic, file, or close the task                         | Agents already cannot accept their own work               |
| An answer bullet                          | At most one per task: one line, with optional details beneath                             | One place to look                                         |
| Task and record link to each other        | The record's link sits in its body, not its frontmatter                                   | Archiving repairs body links but not ordinary frontmatter |
| A new record on close                     | Closing a reopened question updates its record                                            | Otherwise every reopen makes a duplicate                  |
| _(not mentioned)_                         | Naming a Pomodoro never changes a question's type                                         | Otherwise the rule can vanish without a trace             |

## What I checked in the code

The report's main claims hold at bob-cli `d2e9ebaa`. Three details differ or go further,
and the plan follows the code:

1. **bob-cli has its own rename path that retypes tasks.** The report covers capture's
   landing and `MEET`, but places entry renames only in bob-plugins.
   `plan_entry_retypes` in `src/native/capture_pomodoro_name.rs` also rewrites every
   linked task's type.
2. **A hand edit that keeps the agent's signature cannot be recognized.** The report
   says agents may never replace an answer Bryan edited. Bob sees only the signature, so
   replacing any answer also needs the digest of the text the agent last read.
3. **A bead return with no evidence maps to `review_thin` today.** For a question, the
   answer itself is the evidence, so an answered question bead maps to `review`.

**The glossary entry needs your yes.** It is requirement 1 of the original request, so
turn `memory_question_glossary` on when you approve. It defaults to off only because
this plan's prompt was generated from the bead, and SASE accepts a memory request by
default only when it can find the words in text a person typed.

A plan can hold five decisions, so the report's other open questions are settled here at
its defaults: the raw emoji is 🅰️, the type's color is `auto`, agents do not suggest a
topic, old chats are not backfilled, and the bead gate stays in this epic without
holding up `turn-on`.

## Shared contract

`question-type` creates `docs/questions.md` with this section's rules, and each later
phase extends it. If code and that page disagree, fix the page first in the same change.

### The switch

```yaml
questions:
  type: QUESTION
  album: question
```

Without this block, no task is a question task, so each phase can land and deploy before
`turn-on` without changing how Bryan works. Every phase that adds question behavior
needs a test for this off state. Older `bob` builds ignore the block. Two parts are not
behind the switch: the filename and index fixes in `record-names`, and recognizing an
answer bullet's bytes, which nothing writes until the switch is on.

### What counts as a question task

A `#task` whose _effective_ type is `questions.type`. Recurring tasks, Event Tasks,
reading tasks, `^prj` lines and `#gtd` checklist rows never count. A `?` in the title
means nothing.

### The answer bullet

```markdown
- [/] #task How do I pair the gateway with Obsidian? [type:: QUESTION] ^pair-gateway
  - 🅰️ **ANSWER:** _2026-12-22 19:30 · 🤖 athena.k3_ — Run the pair command on athena. ·
    [[question/how_do_i_pair_the_gateway_with_obsidian|❓ record]]
    - Pairing is per device.
```

- The lead uses the existing note-stamp grammar. An unsigned lead means Bryan wrote it.
- The record link appears only once the answer is filed.
- It is a direct child of the task, in a new zone right after the Cancel Log. That makes
  eight zones. A second answer bullet is reported as `duplicate_answer`, and writers
  refuse until one is removed.
- **Filed** means the bullet's record link resolves to an existing record in
  `questions.album`. A matching title never counts.

### The record

It uses the album's existing `topic`, `area`, `ask` and `answer` fields. The title and
`ask` are the question text without tags, fields or IDs. The topic's own rule sets
`area`. `## Notes` gets a stamped `Answers [[sase_bob#^pair-gateway]].` bullet plus one
stamped bullet per detail. If the album lacks one of those fields, filing refuses with
`question_album_invalid` and names it.

> [!decision] close_without_saving = yes Done still requires an answer, but the card
> gains a quiet second action, **close without saving** (Ctrl+Shift+Enter), and capture
> accepts `- topic:: none`. The bullet then ends with `· not saved` instead of a record
> link. The close rule accepts that marker, `bob questions check` skips it, and `none`
> is refused as a topic name. `file-record`, `close-rule`, `capture-answer` and
> `answer-card` each cover their part.

> [!decision] close_without_saving = no The form has one action. Bryan cancels a
> question that no longer matters.

## Rules for every phase

- Follow the target repository's own `AGENTS.md` and run its full gate. Use `/sase_repo`
  for any repository other than bob-cli.
- Never test against the live vault. Use scratch vaults and fixtures.
- In bob-cli, never edit versions or `CHANGELOG.md`
  (`decisions:bob-cli-releases-ride-a-daily-train`). Add new commands to the command
  catalog and run `just docs-gen` and `just docs-check`.
- Capture changes state their keystroke cost with a benchmark before and after
  (`decisions:capture-keystrokes-have-latency-budgets`).
- In bob-plugins, run `bob plugins sync` after landing, and never pass `-F`.

## Phase record-names

**Repository:** bob-cli.

- In `src/native/records/stem.rs`, cap a _generated_ stem at 80 bytes, cut at the last
  `_` that fits. Cut mid-word only when there is no `_`. The cap applies to
  `bob records new` and `@album/` capture.
- Refuse an explicit stem that is too long for a filename with a coded error, not the
  raw OS error. When a shortened stem collides, the existing collision error must
  suggest an explicit stem.
- In `src/native/albums/index.rs`, skip a facet whose text equals the record's title.
- This fixes `bob-cli-11w`. Record the fix on that bead and close it once this lands.

**Done when:** a 450-character title creates a record through both surfaces, stems of 80
bytes or fewer are unchanged, and a record whose `ask` equals its title shows it once.

## Phase question-type

**Repository:** bob-cli.

- Parse the `questions:` block. Warn when its type is missing from `types:`.
- Add one shared predicate for "is this a question task". Every later phase uses it.
- Protect the type. Only an explicit change may remove it: `#fix` on the task, or the
  Task Card.
  - `CaptureTaskThemeContext::apply` (`src/native/capture/task_theme.rs`) must treat a
    question as a merge even when this run created the entry, so `BUILD` becomes
    `BUILD + QUESTION`.
  - `plan_entry_retypes` must leave question tasks alone and grow the entry's name
    instead.
  - `MEET` names never grow, so `routing::land` needs a "keep" outcome there: the task
    keeps its type and Bob warns. `bob task reconcile` must accept that pair and not
    repair it on every run.
- `bob types rename QUESTION …` refuses with `config_reference`, as it does for the
  reading type.
- Update `docs/task-types.md` where it says naming retypes linked tasks.

Governed by `decisions:open-pomodoro-names-follow-task-links` and
`decisions:pomodoro-names-are-configured-types`.

**Done when:** `^dev:pair#build` keeps a question typed `QUESTION` whether or not
`BUILD` already existed, renaming its entry keeps it too, and an ordinary task retypes
as before.

## Phase answer-row

**Repository:** bob-cli. Governed by `decisions:task-block-anatomy`, which allows a new
row only with a registry entry, shared vectors and a mark.

- Add the `answer` role and kind to `task_children.rs` and `task_anatomy.rs`. Match the
  🅰 emoji (with or without its variation selector) followed by `**ANSWER:**`, on a
  direct child only. Details beneath it are `note` rows.
- Add the zone to `task_block_layout`, `task tidy` and the writers. Tidy moves a drifted
  answer into place. A task's first requirement must not sweep it into Notes.
- Give every transfer path a defined behavior:
  - **Move and archive** carry it byte for byte, and repair the record's body link to
    the task.
  - **Split** never offers it and leaves it on the original task.
  - **Merge** keeps the target's answer. The source's answer becomes the target's answer
    if it had none and is a question; otherwise it becomes an ordinary note.
  - **Promotion** to a project turns it into a `## Notes` bullet.
- Leave the row and its details out of `intent_digest`, so an answer never looks like an
  edited request. Leave them out of request snapshots and TODO counts too.
- Update `docs/task-anatomy.md` (role table, eight zones, geometry, ink tier) and the TA
  and TR vectors in the same change. The mark is a plain letter A in the shared stroke
  family: `M3.5 13 8 3l4.5 10 M5.1 9.5h5.8`. Its ink is `--text-normal` at full opacity,
  because the answer is what the reader came for.

**Done when:** the vectors cover each case above, `intent_digest` is the same before and
after an answer, and an archive and restore round trip keeps both links working.

## Phase answer-command

**Repository:** bob-cli. Read `cli_rules.md` first.

- `bob questions` and `bob questions list`: open questions, answered ones first, each
  with its age, note and answer. `-t LOCATOR` shows one question with its full answer
  and digest. Human and JSON output.
- `bob questions answer LOCATOR TEXT`, with a repeatable `-n/--note` for details:
  - It takes the vault lock and works only on an open question task. Locators match
    `bob agents requests -t`.
  - The answer is one line. Neutralize tags, inline fields and block IDs in the text,
    and keep links.
  - Sign it with `agent.name_env`, as record notes are signed.
  - Repeating the same answer changes nothing. Replacing one needs
    `-r/--replace DIGEST`. A signed agent can never replace an unsigned answer.
- `bob agents requests` gains an additive `question` object: null for other tasks,
  otherwise the state, signer, time and answer digest. **It never carries the answer
  text**, because bead pages for bob-cli are public.

**Done when:** an agent's answer survives a stale digest, a concurrent edit and a
repeated call without losing text, and refusals say what to do next.

## Phase file-record

**Repository:** bob-cli.

- `bob questions file LOCATOR` takes the answer, details, topic and an optional title.
  In one all-or-nothing write it updates the topic list, the record, the album index and
  walk lines, and the answer bullet with its record link. It does not close the task.
- A dry run is the **form contract** that Obsidian and capture share. It returns:
  - the current answer, its signer, time and details;
  - topics with label, area and description, the task's own area first and then most
    recently used, with the default marked;
  - whether a new topic is possible here, and the area it would get;
  - whether this creates or updates a record;
  - what is still missing.
- A new topic needs a label and one sentence
  (`decisions:album-choices-carry-descriptions`). It gets a rule that sets the task's
  area (`decisions:album-choice-field-rules`). Refuse when the task sits in an inbox,
  because an inbox cannot be a topic's area.
- When the bullet already links to a record, update that record. If its answer differs
  from the bullet's, the form starts from the record and reports both texts.
- When an unrelated record already has the filename, report it and ask for a title.
- A signed agent is refused with `agent_refused`.
- `bob questions check` lists Done questions with no record, record links that go
  nowhere and duplicate answers, each with the command that fixes it. Filing works on a
  Done question for this repair.

**Done when:** a failure at any write leaves every file unchanged, and filing the same
question twice leaves exactly one record.

## Phase close-rule

**Repository:** bob-cli.

- Add one shared check that compares each changed file before and after, and finds every
  question task that went from open to Done without being filed. A record staged in the
  same run counts as filed. `src/native/capture/mail_close.rs` is the model.
- Run it as capture's last step, so toggles, `x!1`, counted closes, closes caused by a
  relation, and subtasks closed with their parent are all covered. Run it in
  `bob agents accept` over the files it is about to write.
- A real run refuses with `question_answer_required`, naming each question and its note.
  A dry run succeeds and returns the form for a single question.
- Cancel, merge and duplicate stay allowed, and any answer bullet stays in place.
- Search the crate for every other writer that can turn an open task Done, and list each
  one in `docs/questions.md` as covered, or as unable to reach a question and why.

**Done when:** each listed path has a test showing refusal before filing and success
after it, and a refusal changes no file.

## Phase capture-answer

**Repository:** bob-cli.

```text
!sase_bob:pair-gateway
- answer:: Run the pair command on athena, then paste the code into settings.
- topic:: sase
- Pairing is per device.
```

- Capture refuses bullets under `!note:id` today. Allow them for one question task only:
  `answer::`, `topic::`, `title::` when the filename is taken, and plain detail bullets.
  Every other task keeps today's refusal.
- Filing and closing happen in the same write, and `-T` still works.
- If the task already has an answer, only the topic is needed. A written `answer::`
  replaces it.
- `- topic:: "Gateway" — Pairing devices with SASE` creates a topic.
- Reuse record-field completion for field names and topics. `#q` must complete to
  `#question` through the existing type expansion.
- When something is missing, the dry run returns a new field holding a Bob-written draft
  edit: the bullets to add, and where the caret goes. Keep it apart from today's rewrite
  hints, which promise that Return never changes the draft. A plain CLI run refuses and
  prints the bullets to add.
- Update `docs/capture.md` and the capture syntax reference, and bump the grammar
  version as they require.

**Done when:** the draft above files and closes in one run, and applying the returned
edit to `!sase_bob:pair-gateway` and filling it in gives the same result.

## Phase plugin-row

**Repository:** bob-plugins.

- Copy the new vectors byte for byte and update every twin that classifies or lays out
  task children: bob-ledger-tools, bob-navigation-hotkeys, task-status-cycler and
  bob-sase.
- Draw the A mark. Hide the emoji at rest, as other managed rows do, and show the source
  on the caret line. Cover Live Preview, Reading view and light, dark and forced-colors
  modes. A closed task fades it like its neighbours.
- Show a small `ANSWERED` pill on the line of an open, answered question, so Bryan can
  see what is ready to close.
- Protect the type in every gesture that can retype: the block-id-prompt link picker
  (including Alt+Enter and new entries), successor theme writes in task-status-cycler,
  the inbox route in bob-navigation-hotkeys, and Pomodoro rename. For a question, the
  entry's name grows and the picker's consequence line says so. Confirm the rename path
  first: the report took it from the docs and did not test it.

**Done when:** twins match the vectors, the look test covers the mark and pill in both
themes, and no gesture except the Task Card and an explicit type edit changes a
question's type.

## Phase answer-card

**Repository:** bob-plugins, in bob-ledger-tools beside the Took card, behind a
versioned API.

```text
╭──────────────────────────────────────────────────────────────╮
│  QUESTION · sase_bob.md                                      │
│  How do I pair the gateway with Obsidian?                    │
│                                                              │
│  Answer                               🤖 athena.k3 · 19:30   │
│  ┌──────────────────────────────────────────────────────────┐│
│  │ Run the pair command on athena, then paste the code into ││
│  │ settings.                                                ││
│  └──────────────────────────────────────────────────────────┘│
│  + 2 details go into the record's notes                      │
│                                                              │
│  Topic    SASE            files under dev                    │
│                                                              │
│  esc  keep open                         ↵  answer and close  │
╰──────────────────────────────────────────────────────────────╯
```

- Everything shown comes from `bob questions file` in dry-run JSON. The card never reads
  or writes a vault file itself, and it writes nothing until it is confirmed.
- **Enter** goes to the next empty field, or closes when nothing is missing. With an
  agent's answer and the right topic already in place, a close is Ctrl+Enter, read,
  Enter.
- **Shift+Enter** adds a detail line. **Tab** moves between fields.
- Typing an unknown topic offers `Create "Gateway"`, asks for its one sentence and shows
  the area it will use.
- **Esc**, **Ctrl+[** and **q** outside a text field keep the task open
  (`decisions:q-and-ctrl-bracket-mirror-esc`). What was typed comes back if the card is
  reopened before Obsidian restarts.
- The title field appears only when the filename is taken. The answer difference appears
  only when the task and record disagree.
- Ignore repeated keys and the chord that opened the card, as the Mail Close Card does.
  Give the dialog a name, a focus order and readable errors, and keep typed text when
  bob fails.

**Done when:** the card passes a real Obsidian test for the agent-answered, empty,
new-topic, taken-title and bob-failure cases, and screenshots in both themes are checked
for spacing and contrast.

## Phase close-guard

**Repository:** bob-plugins.

- Order: mail guard, **Answer Card**, Took card, successor picker. Esc at any card
  before the write leaves every file unchanged.
- After the last card, `bob questions file` writes, then the existing Obsidian close
  runs unchanged (`decisions:closing-a-planned-task-asks-how-long-it-took`). If that
  close fails, the task stays open with its record linked, and closing again updates the
  same record.
- Cover the call sites that use the mail guard today: Ctrl+Enter on a task, on a Task
  Link and on an embed; status cycling into Done; counted ranges; Pomodoro cascades;
  successor offer closes; and checkbox clicks. A gesture that closes one question opens
  the card. A gesture that closes several tasks refuses if any is an unfiled question,
  and names it.
- **Accept & close** on the Agent Card opens the Answer Card, files, then accepts.
- With `questions:` set on desktop, a missing card or an old `bob` means the close is
  refused with a notice. On mobile there is no `bob`, so the close goes through with a
  notice, and `bob questions check` lists it later.
- An advancing walk still advances exactly once
  (`decisions:answering-advances-the-walk`), and successors are still offered
  (`decisions:unblocked-tasks-are-offered`).

**Done when:** every listed gesture has a test, cancelling a question opens no card, and
a failed close followed by a retry leaves one record.

## Phase agent-answer

**Repository:** sase-bob.

```sh
sase bob answer <bead-id> 'Run the pair command on athena.' \
  -n 'Pairing is per device.' -e <evidence ref>
```

- It finds the task from the bead, writes the bullet through `bob questions answer`,
  then records the bead's return. The return says only "Answered in Bob" and how to
  check it. The answer never enters the bead. Without `-e`, the no-evidence reason is
  that the answer is on the Bob task.
- If the return fails after the bullet lands, running the same command again finishes
  the job. It passes `bob`'s refusals through unchanged.
- Question beads carry a data field that marks them, set from the request's `question`
  object. Their instructions give this exact command in place of the usual return
  command, name it as the one exception to "never edit vault files", and say who runs it
  in direct, plan and research modes. Agents that cannot find an answer record a
  `partial` or `declined` return as usual.
- Harvest shows a done question bead with no answer as `Failed · no answer`, the way a
  missing research report already works in `enforcement.py`. An answered one maps to
  `review` even without other evidence.
- Update `docs/commands.md`, `docs/dispatch.md`, `docs/bob-contracts.md` and the
  `bob_claim` skill.

**Done when:** tests cover all three modes, a redo that replaces an earlier answer, a
question bead closed with no answer, and an older `bob` that lacks the `question` field.

## Phase turn-on

**Repositories:** chezmoi and bob-cli. Everything stays off until this phase.

1. Confirm that `bob` on athena, apollo and the Mac includes `capture-answer`, and that
   the deployed plugins include `close-guard`. Read `tailnet.md` for access. Update a
   machine that is behind through its documented install path. An older `bob` closes
   questions without asking, so if a machine cannot be checked or updated, leave the
   switch off and ask Bryan with `/sase_questions`.
2. Run the whole flow in a scratch vault with the new config: ask, answer as an agent,
   close, reopen, close again, archive, check.
3. In chezmoi, add `QUESTION: auto` to `types:` and the `questions:` block, and apply it
   on each machine through chezmoi's own workflow.
4. Finish `docs/questions.md`, add it to the site navigation, add a short guide for
   asking and closing a question, and link both from the capture, task type and records
   pages.
5. Make only the memory changes that were approved, through `/sase_memory_write`.
6. Run `bob questions list` and `bob questions check` on the live vault. Both are
   read-only.

> [!decision] starter_topics = sase_and_bob Add `sase` and `bob` to the `topic` field of
> the question album with `bob albums update`, each with a one-sentence description and
> a rule that sets `area` to `[[dev]]`. Preview it with a dry run first. This is the
> epic's only write to the live vault, and it never edits a file by hand.

> [!decision] starter_topics = none_yet Leave the album unchanged and make no live vault
> write.

> [!decision] memory_question_glossary Add the glossary entry `glossary:question-task`,
> with the aliases "question" and "answer bullet": a `#task` whose effective
> [[task-type]] is `QUESTION`. Its answer bullet is the one managed `🅰️ **ANSWER:**` row
> beneath it, holding a one-line answer with who wrote it and when, and optional
> details. Agents or Bryan may answer while the task is open. It becomes Done only once
> the answer is filed as a [[record-note]] in the question album, with links both ways.
> Cancelling files nothing. It is not a SASE question, not a Blocked `[?]` task, and
> never inferred from a `?`.

> [!decision] memory_glossary_fixes In Task Type, say that naming an entry leaves
> question tasks alone. In Note Bullet, add the answer bullet to the rows that are not
> notes.

> [!decision] memory_decision_record Add `decisions:questions-file-before-done`,
> covering the rule, the type protection and the eighth zone, and mark
> `decisions:task-owned-sase-blocks` partly superseded by it. With this off, that record
> keeps saying there are seven zones.

**Done when:** the switch is on everywhere, both live commands run cleanly, and the docs
gate passes.

## Phase mac-draft

**Repository:** bob-mac-capture. Governed by `decisions:mac-capture-is-a-thin-client`:
Bob decides, the app applies and draws.

- When Bob returns the missing-bullets edit, Return applies it and moves the caret
  instead of submitting. One Undo restores the draft. When nothing is missing, Return
  submits.
- Preview the record that will be filed, and draw the answer row with the A mark in the
  task block preview.
- An older `bob` that does not send the field leaves today's behavior unchanged.
- Before this phase lands, the panel can still close a question if Bryan types the
  bullets.
- Follow that repository's rules for compiling Swift and for `Scripts/macos-ci-check`
  before and after landing, both through `/sase_monitor`. Epics `bob-cli-12c.1`,
  `bob-cli-133.1` and `bob-cli-134.1` are changing the same panel, so rebase on them
  first.

**Done when:** tests cover applying the edit, Undo, submitting, a stale reply and an
older `bob`, and both CI gates are green.

## Phase bead-gate

**Repositories:** sase-core first, then sase with its core revision pin moved.

- Add an optional per-bead flag, `close_requires_answer`, beside
  `close_requires_return`, set by whoever creates the bead. Keep the wording generic:
  core knows nothing about Bob.
- Add an optional answer receipt to the return record: a `sha256:` digest, never the
  text. `sase bead return` can set it.
- Check both in the three places that check for a return today: the ordinary close and
  the delegated parent close in `mutation/close_remove.rs`, and the update-to-closed
  path in `mutation/notes_update.rs`. The delegated path withholds the close with a
  note, as it does now for a missing return.
- A `partial` or `declined` return passes without a receipt. "I couldn't find out" must
  stay an honest result.
- A later return without a receipt keeps the earlier one. Otherwise a land agent's
  return would erase the proof.
- The refusal has its own code and points to the answer command in the bead's
  description.
- Both fields are omitted when unset, so existing beads and events read the same.

**Done when:** all three paths are tested with and without a receipt, replayed events
match live results, and sase shows the new refusal as a clear sentence.

## Phase require-answer

**Repository:** sase-bob.

- Set the flag on new question beads when the installed sase supports it, and send the
  answer's digest as the receipt from `sase bob answer`. On an older sase, keep the
  harvest check from `agent-answer` as the only guard.
- Existing beads are not changed.

**Done when:** closing a question bead as done without an answer is refused, answering
lets it close, and a delegated close without an answer is withheld.

## Landing this epic

The land agent checks the whole flow once more in a scratch vault, then confirms that
`bob questions check` is clean on the live vault. Before it closes this epic, it records
the return on the sponsoring bead:

```sh
sase bead return bob-cli-13r -o done \
  -s "Question tasks: one answer bullet, filed as a linked record before Done; agents use sase bob answer" \
  -v "Add a #question task, press Ctrl+Enter, answer it and pick a topic; the task closes and links to its new record in the question album" \
  -e <this plan's plan: ref> \
  -e research:202612/question_tasks_answer_then_file/question_tasks_answer_then_file__final.md
```

If `bob-cli-13r` is still open after the epic closes, close it then.

## Left out on purpose

- Agents suggesting a topic, filing records, or closing question tasks.
- Backfilling records from old question-titled chats.
- Better titles and search for saved agent chats. That is worth its own task.

After a month, three things show whether this earns its place: `bob questions check` is
empty, most agent-answered questions close with nothing typed, and Bryan has gone back
to at least a few records. If the last one fails, drop the required topic first.
