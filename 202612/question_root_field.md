---
tier: epic
title: File each question's answer under its task's root
goal: "Closing an answered question files its record under the task's root area or
  project, with no topic to pick, and the question album stores one `root` link in place
  of `topic` and `area`.

  "
decisions:
  filing_gap:
    ask:
      How should filing work between the new code reaching a computer and the album
      switch?
    choices:
      pause: Filing waits on updated computers; questions stay open and nothing is lost
      keep_topics:
        Filing keeps asking for topics; topic code stays in three repos until a cleanup
        task
    default: pause
    why:
      Four records do not justify keeping two filing paths and their tests in three
      repositories
    answer: pause
  legends_root:
    ask: Which root should the Legends record get, since it has no task?
    choices:
      job_2026: Beside your Paperclip interview prep, counted on the job card
      dev: With general dev questions, where its area points today
      sase: With SASE questions, since it compares Paperclip with SASE
    default: job_2026
    why: Its topic was Paperclip, and job_2026_paperclip sits under that project
    answer: job_2026
  skip_ready_card:
    ask: Should Obsidian file a complete answer without showing the Answer Card?
    default: false
    why: The card is where you read an agent's answer before you accept it
    answer: false
  memory_decision_record:
    ask:
      Record the new filing rule as a decision, and mark the two decisions it partly
      replaces?
    default: false
    memory:
      - decisions
      - decisions:questions-file-before-done
      - decisions:root-albums-hang-from-vault-root
    answer: true
  memory_root_album_entry:
    ask:
      Update the Root Album glossary entry to say that a root album can use a root
      field?
    default: false
    memory:
      - glossary:root-album
    answer: true
phases:
  - id: root-kind
    title: The root field kind
    depends_on: []
    size: medium
    description:
      "root-kind: bob-cli. Add `values: root`, let a root album use either `area` or
      `root`, validate and complete its values, and lock the field."
  - id: root-views
    title: Walk, index, and Area Card counts by root
    depends_on:
      - root-kind
    size: medium
    description:
      "root-views: bob-cli. Group the album walk and index by root, count records under
      the nearest area, report the choosable roots, and add the capability and host
      probe."
  - id: root-cards
    title: Record Card and Schema Card support
    depends_on:
      - root-views
    size: medium
    description:
      "root-cards: bob-plugins. Edit a record's root from the Record Card, show and lock
      the field on the Schema Card, and label root groups in the walk footer."
  - id: bare-close
    title: A complete question files on a bare close
    depends_on: []
    size: medium
    description:
      "bare-close: bob-cli. Let a bare `!note:id` file and finish one answered question
      when nothing is missing, without slowing ordinary closes."
  - id: root-filing
    title: Questions file under their task's root
    depends_on:
      - root-cards
      - bare-close
    size: medium
    description:
      "root-filing: bob-cli. Replace topics with the task's root parent in the form, the
      CLI, drafts, completion, and docs. A breaking CLI and JSON change."
  - id: answer-card
    title: The Answer Card shows a root
    depends_on:
      - root-filing
    size: medium
    description:
      "answer-card: bob-plugins. Replace the topic field with a root field that is
      filled in, can be changed, and creates nothing."
  - id: mac-capture
    title: Mac preview of the root, and a guard on Return
    depends_on:
      - root-filing
    size: medium
    description:
      "mac-capture: bob-mac-capture. Preview the root, and never file an answer the
      draft did not write until its preview has been on screen."
  - id: switch
    title: Switch the live album
    depends_on:
      - answer-card
      - mac-capture
    size: medium
    expect_commit: false
    description:
      "switch: update every computer, then change the question album and its four
      records in one vault commit after Bryan approves the exact diff. It edits only the
      vault, so it lands no repository commit."
proposed_by: bbugyi200.athena.research.bob-cli-15o.plan
proposed_with: claude/opus
parent_bead: bob-cli-15o
decided_by: reviewer
decided_via: tui
create_time: 2026-12-24 08:42:46
status: wip
---

- **PROMPT:**
  [prompts/202612/question_root_field.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/question_root_field.md)

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                                                           | Why                                                                                                       |
| ------------ | ---------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| derives-from | [research:202612/question_album_root_field/question_album_root_field__final.md][1] | Recommends the root field kind, automatic filing, the Mac guard, and the rollout order this plan follows. |

[1]:
  https://github.com/bobs-org/bob-cli--research/blob/HEAD/202612/question_album_root_field/question_album_root_field__final.md

<!-- sase:links:end -->

# Plan: File each question's answer under its task's root

This plan delivers `bob-cli-15o`. It implements option D of
`research:202612/question_album_root_field/question_album_root_field__final.md`.

A question's record will store one link, `root: "[[bob]]"`, which Bob takes from the
task. `topic` and `area` leave the question album. `podcasts` and `quotes` keep `area`
and do not change.

Until `switch` runs, the album still has topics, so nothing files under a root. That
makes the album the on-switch: every earlier phase can land without filing anything in a
new way. It also makes `switch` the step to hold if something looks wrong.

## Changes to the original requirements

These come from the report. Send the plan back if you disagree with one.

| #   | This plan does                                                                               | Why                                                                             |
| --- | -------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| 1   | "Root area/project note" means the task's **root parent**, including a `[root:: NOTE]` field | It is Bob's existing rule (`docs/pomodoro-homes.md`, R2). Filing ignores it now |
| 2   | A bare `!note:id` files and closes when nothing is missing                                   | Without it, capture still refuses a complete question, so the goal is not met   |
| 3   | On the Mac, Return files an answer you did not type only after its preview was on screen     | You are accepting the agent's text                                              |
| 4   | A question whose root is an inbox, or that has none, still asks                              | Filing under `mac_inbox` helps nobody                                           |
| 5   | You can name another root when filing                                                        | A question asked in `sase_bob` can be about Bob                                 |
| 6   | The album's index and walk group by root                                                     | Without topics, `question.md` becomes one flat list                             |
| 7   | Only the question album changes                                                              | Podcasts and quotes have no task to take a root from                            |
| 8   | Unchanged: agents never file, and closing several questions at once still refuses            | You may not have read those answers                                             |

**What you give up:** topic names and emoji, the four pages in `question/tracks/topic/`,
and subjects finer than a project. The Athena disk question becomes a plain `dev`
question. To group such questions, make a project with `root: true` and put
`[root:: NOTE]` on the task.

## What I checked

The report's main claims hold at bob-cli `f4ceee3f8`. These points refine it:

1. **The bare close fails in two places.** `DraftQuestions::file`
   (`src/native/capture/question_answer.rs`) skips an item without bullets, and
   `DraftEdit::new` (`src/native/questions/draft.rs`) returns nothing when no field is
   missing. So Bob refuses and has no edit to offer.
2. **The Mac guard needs no new JSON.** `form.answer.source` already says `task`,
   `record`, or `input`. The guard covers every answer the draft did not write, which is
   wider than the report's bare close and just as simple.
3. **A question that is already filed must keep closing as it does today.** If a bare
   close planned a filing for it, a record you had edited would start to refuse with
   `answer_differs`.
4. **The index can group only by a choices field.** In a throwaway copy of the album
   without `topic`, it came out flat. The same run settled a point the report left open:
   `bob albums sync` does plan to delete all four topic pages.
5. **The root rule can run on a vault snapshot.** `IndexedHomeSource` feeds
   `HomeResolver`, and `validate_root_with` (`src/native/gcal/root.rs`) already tests
   whether a note is its own root.
6. **sase-bob needs no change.** Its question instructions never mention topics.

I changed the report's order in one way. The bare close and both cards for the new field
land before `root-filing`, so fewer phases sit inside the pause described under
`filing_gap`.

## Governing decisions

- `decisions:questions-file-before-done`: Done needs a filed answer, and agents never
  file. This plan replaces only its "needs a topic" cost.
- `decisions:root-albums-hang-from-vault-root`: this plan widens "requires `area`" to
  "requires `area` or `root`". Everything else in it stays.
- `decisions:card-editors-cover-authored-type-fields`: why `root-cards` is in this epic.
- `decisions:album-fields-carry-descriptions`: the new field has a description.
- `decisions:album-tracks-are-stored-projections`: only `bob albums sync` deletes topic
  pages.
- `decisions:areas-hang-from-the-vault-root` and
  `decisions:vault-root-is-path-canonical`: `root.md` is never a valid root value.
- `decisions:mac-capture-is-a-thin-client`,
  `decisions:capture-keystrokes-have-latency-budgets`, and
  `decisions:q-and-ctrl-bracket-mirror-esc`.
- `decisions:bob-cli-releases-ride-a-daily-train` and
  `decisions:mac-bob-comes-from-ci-builds`: how builds reach each computer.

## Shared contract

Later phases build on these rules. Put them in `docs/records.md` and `docs/questions.md`
as each phase lands. If code and docs disagree, fix the docs first in the same change.

### The field

```yaml
root:
  label: Root
  description: The area or root project this question belongs to.
  values: root
  required: true
```

| Rule                     | Behaviour                                                                                                                                        |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| Shape                    | The key is `root`. It holds one required link and has no default                                                                                 |
| Accepted                 | An area that is not an inbox, or a project that is its own root parent, open or closed                                                           |
| Refused                  | Inboxes (`record_root_inbox_forbidden`), missing notes (`record_root_missing`), `root.md` and other notes (`record_root_invalid`)                |
| A sub-project            | Refused when written (`record_root_not_root`), naming the root to use. On a stored record it is only a warning, because a project can move later |
| Offered in menus         | Open ones only, in root order                                                                                                                    |
| Which albums             | An album under `root.md` has exactly one of `area` (`values: area`) or `root` (`values: root`)                                                   |
| Neither field            | `album_root_needs_area`, with a message that names both choices                                                                                  |
| Both, or adding a second | `album_root_field_conflict`                                                                                                                      |
| `values: root` elsewhere | `album_root_field_needs_root`                                                                                                                    |
| Removing or loosening it | `root_album_root_locked`                                                                                                                         |

**Root order** is one shared function: areas in today's area order, each followed by the
root projects whose nearest area it is, by title. Projects with no area come last.

### Which root a filing stores

1. The root you name.
2. The root the record already has, if that note still exists. Filing again never moves
   a record by itself.
3. The task's root parent, from `HomeResolver::home_for_task`. This works for archived
   questions too.

If none of these gives an accepted root, the form reports `root` as missing and says
why.

### The form

`bob questions file LOCATOR -d -f json`, `question_close.form`, and
`question_filed.form` share these changes:

| Key                              | Meaning                                                                                                                                            |
| -------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| `missing[]`                      | `answer`, `root`, `title`                                                                                                                          |
| `root`                           | Null, or `link`, `note`, `title`, and `source` (`input`, `record`, or `task`)                                                                      |
| `root_problem`                   | Null, or one sentence: why the task's own root cannot be used                                                                                      |
| `roots[]`                        | What you can pick, in root order: `link`, `note`, `title`, `kind` (`area` or `project`), `area` (the nearest area's title, or null), and `records` |
| `topic`, `topics[]`, `new_topic` | Gone                                                                                                                                               |

`schema_version` stays 1. A client tells the forms apart by `roots`.

### The bullets

`- root:: sase` names a root by note name, title, or link. It replaces `- topic:: …`. A
`topic::` bullet is refused with `invalid_question_answer`, and the message says that
answers now file under a root.

## Rules for every phase

- Use `/sase_repo` for any repository other than bob-cli, and follow its `AGENTS.md`.
- Test in scratch vaults and fixtures, never the live vault. Only `switch` may change
  the live vault, and only after its gate is approved.
- In bob-cli, run checks through `sase tool run check`. Read `cli_rules.md` before you
  change options and `docs.md` before you change docs. Run `just docs-gen` and
  `just docs-check`. Never edit versions or `CHANGELOG.md`.
- In bob-plugins, edit `src/` fragments, build, and run `bob plugins sync` after
  landing. Never pass `-F`.
- `podcasts` and `quotes` fixtures must give the same bytes before and after each phase.

## Phase root-kind

**Repository:** bob-cli.

- Add `FieldKind::Root` beside `FieldKind::Area`. `FieldKind::Area` appears in 16 files
  under `src/native`. Visit each one, and either add a `root` case or leave it out on
  purpose.
- Add the either-or rule to `add_root_area_identity_findings`
  (`src/native/albums/registry.rs`) and to the bounded lookup capture uses. Extend
  `is_root_album_candidate` to match.
- Check values with the existing root test over the snapshot. Do not write a second copy
  of the rule. Load the snapshot only when a schema has an `area` or `root` field, as
  `AreaLookup::needed_for` does today.
- Cover `bob records new`, `update`, `check`, and `show`, `@album/` capture, and choice
  rules that set a `root` field.
- Complete root values in capture and in the shell, in root order. Match on note name,
  title, alias, or breadcrumb.
- Lock the field in `src/native/albums/update/ops.rs`. `field.add` refuses kind `root`,
  because a root album already has its one field. `bob albums create root …` keeps
  scaffolding `area`.
- Keep the editor coverage test in `src/native/props/editor_coverage.rs` green.

**Done when:** a scratch root album with `root` and no `area` passes `bob albums check`;
each row of [the field table](#the-field) has a test; and valid roots are tested for an
area, a top project, a `root: true` project, a closed project, and a project with no
area above it.

## Phase root-views

**Repository:** bob-cli.

- **Walk.** With `walk_by` omitted, a `root` album walks by `root`, in root order, and
  `walk_by_origin` stays `root_default`. Records whose root cannot be resolved go last.
- **Index.** When an album has a `root` field and no choices field to group by, head its
  index with its roots in the same order, and count them in the tally line. Every writer
  must give the same bytes: `plan_album_write`, `bob albums sync`, the reports, and the
  printed editions in `src/native/highlights_ref/note_snapshot/album.rs`.
  `index_group_by` stays choices-only.
- **Area Cards.** `compute_area_slices` counts a `root` record under the nearest area at
  or above its root, worked out when read. A `[[sase_bob]]` record counts for `dev`. The
  shape of `slices[]` does not change.
- **Reports.** Add the capability `album_root_field_v1`, and a top-level `roots[]` in
  `bob albums list -f json` when any album has the field. It uses the row shape of the
  form's `roots[]` without `records`, so no client has to work out the root rule.
- **Probe.** Add `root-field` to `scripts/dev/bob-host-currency`, with its offline
  tests.

Index grouping is the first thing to cut. If it cannot land well here, ship the rest and
leave a `PROPOSED FOLLOW-UP:` note on the phase bead.

**Done when:** a scratch album with records under `dev`, `bob`, a closed project, and a
deleted note gives the expected walk, index, and slices; slice counts plus `needs_area`
equal the record count; and a second `bob albums sync` changes nothing.

## Phase root-cards

**Repository:** bob-plugins, in bob-ledger-tools.

- **Record Card:** the `root` row opens the same picker as `area`, filled from the
  report's `roots[]`, and keeps preview and Undo. Start from
  `242x-plugin-record-card-area-rules.js`.
- **Schema Card:** show the field's kind, its lock, and its walk toggle, as for `area`.
  Offer no "add root field". The `area` checks are in `241w`, `241yc`, `241yg`, and
  `241yz`.
- **Walk footer:** name and tint root groups. `242t-plugin-record-walk-model.js` accepts
  only choices and `area` today.
- Turn all of this on only with `album_root_field_v1`. With an older `bob`, the cards
  look as they do now.
- Update the album and record card docs.

**Done when:** unit tests cover each surface with and without the capability, and the
Record Card's real-Obsidian test changes a root and undoes it.

## Phase bare-close

**Repository:** bob-cli. This phase stands alone. It fixes today's dead end for a
question whose form is already complete.

- Before anything else is planned, find out whether a whole-item `!note:id` without
  bullets names an open question with an answer that is not filed. If the form is ready,
  file it and finish the task in one write, and report `question_filed`.
- Keep these as they are:
  - a question that is already filed closes without planning a filing
  - two questions in one draft refuse, whether or not either has bullets
  - counted closes, subtasks, relations, successor offers, and `bob agents accept` still
    refuse
  - an agent is refused
- When something is missing, return today's refusal and `draft_edit`. Reuse the form
  that was just planned. Planning it twice would double the slowest part of the preview.
- Do the cheap checks first: are questions on, and is this one task a question. An
  ordinary `!note:id` must stay inside the 20% gate. Measure `!dev:plain` and
  `!dev:port` as in "Answer in a draft" in `docs/develop/capture-performance.md`, and
  add the results there.
- Update "Closing a question" and "Answering in a draft" in `docs/questions.md`.

**Done when:** a bare close of a complete question writes the record link and Done
together, each case in the list above has a test that shows no file changed or the same
result as before, and the benchmark passes.

## Phase root-filing

**Repository:** bob-cli. Mark the commit `!`.

- Replace topics with [the root rule](#which-root-a-filing-stores) in
  `src/native/questions/`, and delete the topic code: ranking, creating, and the choice
  rule that sets an area. `check_fields` needs `root`, `ask`, and `answer`.
- An album that still has `topic` refuses with `question_album_invalid`. The message
  says that the album has not been switched to `root` yet.
- `bob questions file` gains `-r/--root` and loses `-t/--topic` and
  `-D/--topic-description`. With no options it files an answered question.
- Every printed fix command must run as it stands. `-r ROOT` appears only when the
  task's own root cannot be used. That covers `bob questions check`, the close refusal,
  and `bob agents accept`.
- Drafts take `- root::`, with a menu of `roots[]`. When a root is missing, the draft
  edit adds an empty `- root:: ` bullet. Bump the capture grammar version if
  `docs/capture.md` requires it.
- `file_answer` retries with one `QuestionLookup`, which remembers note homes. Rebuild
  it for each attempt, so a project moved in between is noticed.
- Add the probe `question-root` to `scripts/dev/bob-host-currency`. It checks that a dry
  run in a throwaway vault returns `form.root`.
- Update `docs/questions.md`, `docs/capture.md`, `docs/guides/ask-a-question.md`, the
  capture syntax and JSON references, and the generated CLI pages.

> [!decision] filing_gap = pause There is one filing path. A computer with this phase
> installed cannot file until `switch`. Questions stay open and keep their answers.

> [!decision] filing_gap = keep_topics Keep today's topic filing, its options, its
> bullets, and its form keys whenever the album has `topic` and no `root`. `answer-card`
> and `mac-capture` then draw whichever form Bob returns. `switch` files one task bead
> to remove the topic path from all three repositories.

> [!decision] memory_decision_record Through `/sase_memory_write`, add
> `decisions:question-answers-file-under-their-root`: an answer files under its task's
> root parent, a named or stored root wins over it, a complete question files on a bare
> close, and a root album has exactly one of `area` or `root`. Mark
> `decisions:questions-file-before-done` (a topic is needed to close) and
> `decisions:root-albums-hang-from-vault-root` (`area` is required) partly superseded by
> it.

> [!decision] memory_root_album_entry Through `/sase_memory_write`, change
> `glossary:root-album` to say that a root album needs exactly one of a required `area`
> or `root` field, that it walks by that field, and that Area Cards count a `root`
> record under its nearest area.

**Done when:**

- a bare close of a new, answered question writes one record and Done together, and
  without an answer it still asks for one
- the stored root is tested for an area, a top project, a sub-project, a `root: true`
  project, a `[root::]` field, an archived task, an inbox, and a project with no area
- filing again after the task moved keeps the record's root, and `--root` changes it
- a project moved during a retry is noticed

## Phase answer-card

**Repository:** bob-plugins, in bob-ledger-tools (`249zi`, `249zj`, and `249zk`).

- Replace the topic field with **Root**. It opens filled in, says "from the task" when
  Bob took it from there, and picks from `roots[]`. Remove "Create …" and **Covers**.
- When no root can be used, leave the field empty, show `root_problem` under it, and put
  the cursor there if the answer is already filled in.
- An answered question with a usable root still opens complete and takes one `Enter`.
- `answerCardReportIsWhole` must require `roots`. With an older `bob` the card says to
  update `bob`, and the task stays open.
- Keep the version of `api.answers` unless the shape callers see changes. Put the marker
  `bob-question-root-v1` in the bundle for the host check.
- Update `docs/question-tasks.md` and the plugin API page.

> [!decision] skip_ready_card When the form is ready with nothing typed, one close files
> without opening the card, and a notice names the record and its root. **Accept &
> close** does the same. The card still opens when something is missing, when the task
> and record disagree, or when the question is already filed.

> [!decision] skip_ready_card = no The card always opens, as it does today.

**Done when:** the real-Obsidian test covers an agent-answered question, one with no
answer, an inbox question, a changed root, and an old `bob`, and light and dark
screenshots have been checked for spacing and contrast.

## Phase mac-capture

**Repository:** bob-mac-capture.

- **Guard.** `submitAfterLivePreview` waits for the preview and then submits. When that
  preview reports `question_filed` and `form.answer.source` is not `input`, stop. Show
  the record, say "Read the answer, then press Return", and submit on the next Return. A
  Return pressed while that preview is already on screen files at once. A held Return
  never counts as the second one.
- **Root.** Decode `root`, `root_problem`, `roots`, and the missing part `root`. The
  record preview shows Root in place of Topic and Area. The banner says "needs a root"
  and gives Bob's reason. Remove the topic code and its fixtures.
- Capture new fixtures from a real `bob` built from `root-filing`.
- Update `docs/question-answers.md`.
- Compile and check as that repository's `AGENTS.md` says, with `Scripts/macos-ci-check`
  before landing and `--landed` after each push, both through `/sase_monitor`. Epics
  `bob-cli-152.1`, `bob-cli-15m.1`, and `bob-cli-15n` change the same panel, so rebase
  on them first.

**Done when:** tests cover an early Return, a Return with the preview on screen, a held
Return, an answer typed in the draft (one Return, as now), and an older `bob`, and both
CI gates are green.

## Phase switch

This phase changes the live vault. Approving this plan approves the steps. The gate in
step 4 approves the exact diff.

1. **Update every computer.** Read `tailnet.md` for access. Bring athena, apollo, and
   the Mac up to date through their documented install, then require this to pass:

   ```bash
   scripts/dev/bob-host-currency --probe root-field --probe question-root \
     --plugin bob-ledger-tools=bob-question-root-v1
   ```

   An older `bob` rejects `values: root` and stops updating that album. If a computer
   cannot be checked, do not switch. Ask Bryan with `/sase_questions`.

2. **Check the Mac app.** The installed app must include `mac-capture`. Without its
   guard, an early Return could file an answer nobody has read. Do not install the app
   yourself. If it is behind, ask Bryan to install it before he approves the gate.
3. **Prepare and rehearse.** Take a fresh inventory. A record filed since this plan gets
   its task's root parent. If a new record has no task, ask. Rehearse the whole change
   in an isolated clone, with the locking, backup, and rollback steps of
   `plan:202612/migrate_root_albums.md` ("Isolated rehearsal" and "Shared procedure").
4. **Ask.** Use `/sase_gate` with the exact diff on view. The approved command must take
   the vault lock, confirm that the files still match the rehearsal, write, check, and
   commit, and restore the files if any check fails.
5. **Finish.** Run `bob albums sync`, which rewrites the index and walk lines and
   deletes the four topic pages. Then run `bob albums check`,
   `bob records check question`, and `bob questions check`.

The change, in one vault commit:

| File                                 | Change                                                                                                                                                                   |
| ------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `question.md`                        | Remove `topic`, `area`, and `walk_by: topic`. Add [the field](#the-field). Change the summary's "organized by topic" to "filed under the area or project they belong to" |
| `question.base`                      | Group the three views by `root`. Remove `topic_label` and the Topic and Area columns                                                                                     |
| Does canceling a gmail task…         | `root: "[[bob]]"` replaces `topic` and `area`                                                                                                                            |
| Do I need the sase gateway…          | `root: "[[sase_bob]]"`                                                                                                                                                   |
| How much longer… root disk on athena | `root: "[[dev]]"`                                                                                                                                                        |
| Legends                              | The `legends_root` answer, as a link                                                                                                                                     |

Never set `root` to Checkbox for the whole vault in Obsidian. Projects use `root: true`,
records now use a link, and Obsidian keeps one type per property name.

**Done when:** the four records have the roots above, all three checks are clean, the
topic pages are gone, a second sync changes nothing, the `dev` Area Card counts the
three `dev` questions, and a dry run of `bob questions file` on an answered question
reports nothing missing. Open one record in Obsidian and note how its Properties sidebar
draws `root`. The report could not check that.

## Landing this epic

The land agent repeats the flow in a scratch vault: ask, answer as an agent, close with
a bare `!note:id`, reopen, and close again. It confirms that `bob questions check` is
clean on the live vault. Before it closes this epic, it records the return on the
sponsoring bead:

```sh
sase bead return bob-cli-15o -o done \
  -s "Answers file under their task's root; topic and area are gone from the question album" \
  -v 'Close sase_bob#^critique-sase-recipes: nothing asks for a topic, its record says root: "[[sase_bob]]", and the dev Area Card counts one more question' \
  -e <this plan's plan: ref> \
  -e research:202612/question_album_root_field/question_album_root_field__final.md
```

If `bob-cli-15o` is still open after the epic closes, close it then.

## Settled at the report's defaults

A plan can hold five decisions, so these are settled here:

- Closing a whole Pomodoro does not file its answered questions.
- There is no optional `topic` for finer subjects. Use a root project or search.
- Filing again keeps the record's root.

The two memory decisions default to off because this plan's instructions say so. With
them off, the two decision records will still say that a topic and an `area` are
required, and the Root Album entry will still say `area`. I recommend turning both on.

## Left out on purpose

- Listing questions on Project Cards. Backlinks cover it for now.
- A tool that swaps `area` for `root` on other albums.
- Moving `podcasts` or `quotes` to `root`.

**The fallback.** If `root-kind` or `root-views` turns out much larger than expected,
stop before `root-filing` and tell Bryan. The report's option C keeps `area`, adds
`root` as an ordinary link, and has Bob fill in both. It reaches the same goal without a
new field kind, and the stored roots carry over.
