---
tier: epic
title: Relation labels that explain themselves
goal: "Every reusable task relation label carries one short sentence saying what it
  means. bob asks for that sentence before a new label's first use, and the capture
  panel, Obsidian, and the CLI show it wherever a label is picked or read.

  "
decisions:
  sentences:
    ask:
      Should the 11 drafted sentences be written to the vault's label journal as listed?
    choices:
      drafted: Write all 11 as listed, in the “it / the other task” voice
      hold: Ship the code, but leave the 11 labels undescribed until you write them
    default: drafted
    why:
      One command replaces any sentence later; “verified by” and “extended by” are least
      certain
    answer: drafted
  new_label_rule:
    ask: What should bob do with a new label that has no description?
    choices:
      refuse: Refuse it in capture and task relate; a one-off label is the way past
      warn:
        Let it through with a warning, so agents and typed drafts can skip the sentence
    default: refuse
    why:
      Refusing is the only part that makes a description required for agents and typed
      drafts
    answer: refuse
  task_types:
    ask: What should happen to descriptions for task types, which have the same gap?
    choices:
      tracked: Leave them to your existing ^theme-descs task; this epic adds nothing
      bead: File a follow-up task bead that reuses this epic's two-line row
    default: tracked
    why:
      Types live in config.yml, so their sentences belong there and need a separate
      design
    answer: tracked
  label_record:
    ask:
      Add a decision record for described labels and mark the journal record partly
      superseded?
    memory:
      - decisions:relation-labels-carry-descriptions
      - decisions:relation-label-prefs-live-in-per-host-journal
    default: false
    answer: true
  relation_glossary:
    ask:
      Add one line to the Task Relation glossary entry saying reusable labels carry a
      sentence?
    memory:
      - glossary:task-relation
    default: false
    answer: true
phases:
  - id: contract
    title: Label sentences in the journal, the CLI, and the shared vectors
    depends_on: []
    size: medium
    description:
      "contract: add the relation_label.describe event and its fold, the rename and
      reverse fixes, bob relations describe, descriptions in list and shell completion,
      the standing and closest-label rules, shared vectors, and docs. Additive only."
  - id: capture
    title: Descriptions and the ask flag on the capture lanes
    depends_on:
      - contract
    size: medium
    description:
      "capture: send descriptions, needs_description, and did_you_mean on
      capture-complete label rows, label_description on task rows, and warnings for
      undescribed labels in capture and task relate, with before-and-after bench
      numbers. Additive only."
  - id: mirror
    title: Obsidian label mirror, write API, and hover text
    depends_on:
      - contract
    size: medium
    description:
      "mirror: teach Bob Ledger Tools the new event, rules, and vectors, add
      api.relationLabels.describe, and show the stored direction and meaning when a
      label pill is hovered or read aloud."
  - id: stage
    title: Obsidian label stage, naming question, and manager
    depends_on:
      - mirror
    size: medium
    description:
      "stage: give the Obsidian label stage two-line rows and the naming question, show
      meanings on Links stage badges, and add missing flags and a Describe action to the
      Relation labels manager."
  - id: mac
    title: Mac relation card rows, naming question, and hover text
    depends_on:
      - capture
    size: medium
    description:
      "mac: give the Mac relation card 48-point two-line rows and the naming question,
      handle an undescribed label typed straight into a draft, and show meanings on
      hover in the preview line and the already-linked badge."
  - id: backfill
    title: Write the 11 sentences to the live journal
    depends_on:
      - stage
      - mac
    size: small
    expect_commit: false
    description:
      "backfill: confirm every machine runs a bob that knows the new event, write the
      approved sentences with bob relations describe, and check every surface. It only
      runs commands against the live vault, so it lands no commit."
  - id: enforce
    title: Refuse new undescribed labels, then record the rule
    depends_on:
      - backfill
    size: small
    description:
      "enforce: turn the new-label warning into the relation_label_undescribed refusal
      in capture and task relate as the one breaking commit, finish the docs, and apply
      only the accepted memory decisions."
proposed_by: bbugyi200.athena.research.bob-cli-15m.plan
proposed_with: claude/opus
parent_bead: bob-cli-15m
decided_by: reviewer
decided_via: telegram
create_time: 2026-12-23 23:46:34
status: wip
---

- **PROMPT:**
  [prompts/202612/described_relation_labels.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/described_relation_labels.md)

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                                                           | Why                                                                                    |
| ------------ | ---------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| derives-from | [research:202612/described_relation_labels/described_relation_labels__final.md][1] | The lead report recommends this design, its requirement changes, and the 11 sentences. |

[1]:
  https://github.com/bobs-org/bob-cli--research/blob/HEAD/202612/described_relation_labels/described_relation_labels__final.md

<!-- sase:links:end -->

# Plan: Relation labels that explain themselves

## Goal

Bryan asked for every task relation label to have a description, shown in every UX that
shows labels. This epic gives each reusable label one short sentence. The sentence sits
under the label wherever Bryan picks one, and on hover wherever he reads one. It is
asked for once, when a new label is created.

This matters because labels do things. Six of the ten visible labels close the task they
are written on, and those six carry 460 of the 527 labelled links. The coloured badges
show the effect, but nothing on screen says which label fits.

Source report:
`research:202612/described_relation_labels/described_relation_labels__final.md`. Its
recommendation and its changes to the requirements are the baseline here. The report was
generated after this work was launched, so Bryan has not necessarily read it. The
changes he should know about are repeated below.

## Changes to what was asked

| Asked for                     | This plan                                                                     | Why                                                                           |
| ----------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| All labels need a description | New reusable labels need one. Existing ones warn and keep working             | Refusing old labels would turn missing prose into lost work                   |
| —                             | One-off labels (`\|\|`) are exempt                                            | They are never suggested again, and most already read as a remark             |
| Show it in any UX             | Always visible when choosing, on hover when reading, never written into notes | A sentence beside each of 527 links would bury the tasks                      |
| —                             | The sentence says what a label _means_; bob's badges say what it _does_       | Effects live in `config.yml` and can change, which would make the prose wrong |
| —                             | One sentence per label, none for the inverse                                  | On the other task, the hover shows the stored direction first                 |
| —                             | `recurred from` and `recurred to` ship with fixed text                        | Bob writes them; nobody picks them                                            |

## Where the code changed the report's design

These were checked against the current code. Follow this plan where the two differ.

1. **An inverse suggestion must flip the link, not just swap the word.** The report
   offers an inverse match through the same `⇥ use it` as a near spelling. But
   `supersedes` and `superseded by` point opposite ways, so swapping only the word would
   cancel the wrong task. Inverse suggestions therefore carry `flips_direction`.
2. **Obsidian works out the rule itself.** The report has bob tell both apps when to
   ask. Obsidian's label stage reads a JavaScript mirror and never calls bob while
   typing, so the rule lives in that mirror too, held to bob's by shared test vectors.
   The Mac still only obeys bob's flag.
3. **`bob task relate` has no one-off form.** Its label cannot contain `|`. Its refusal
   names `bob relations describe` and `bob relations hide LABEL --allow-unused` instead.
4. **In Obsidian the label is its own pill beside the task chip.** The chip's hover
   already shows the task's text, path, and status, so the meaning goes on the pill.
5. **"Reappeared" checks the wrong thing.** `renamed_reappeared` reports any old label
   still in the catalog, even with no links. It must require at least one link.
6. **Rust and JavaScript disagree on unused labels.** Rust lists every label the journal
   mentions; JavaScript lists only hidden ones, which is what the docs say. Both move to
   one rule: an unused label is listed when it is hidden or described.

## Governing decisions

- `decisions:relation-label-prefs-live-in-per-host-journal`: storage. It gains one event
  kind and one optional field; bob stays the only writer.
- `decisions:relation-label-hide-is-suggestions-only`: hiding, counts, and typed use are
  unchanged.
- `decisions:relation-label-rename-rewrites-history`: still one previewed transaction
  and one commit.
- `decisions:relation-card-tab-accepts-ctrl-d-hides` and
  `decisions:relation-equals-alias-and-flips`: picking a familiar label takes exactly
  the keys it takes today.
- `decisions:album-fields-carry-descriptions` and
  `decisions:album-choices-carry-descriptions`: the precedent. New things need a
  sentence, old gaps warn, and prose never changes behaviour.
- `decisions:mac-capture-is-a-thin-client` and
  `decisions:capture-keystrokes-have-latency-budgets`: bob decides when to ask, and the
  touched lanes are benched before and after.
- `decisions:bob-cli-releases-ride-a-daily-train`: only the refusal commit carries `!`.

## The contract

### The journal event

```json
{
  "v": 1,
  "ts": "…",
  "host": "athena",
  "kind": "relation_label.describe",
  "key": "builds on",
  "name": "builds on",
  "description": "It starts from the other task's result.",
  "via": "bob-mac-capture"
}
```

- It lives in `.bob/relations/<host>.jsonl` with the existing lock, append, and ordering
  rules. The last writer wins per key.
- `relation_label.rename` gains an optional `reversed: true`, written only by
  `rename --reverse`. Ordinary renames serialize exactly as they do today.
- Readers treat a describe event with a missing or blank `description` as malformed.
  They accept any length, because only the writer enforces the limit.
- Older builds skip the event safely but report it as a malformed line. That is why
  `backfill` waits for every machine.

### The fold

Keep a label's sentence apart from its hidden state. `has_explicit_state` keeps meaning
"hidden or unhidden on purpose", so describing a label never blocks a rename from moving
its hidden flag.

| Event                                            | Effect on the sentence                                                      |
| ------------------------------------------------ | --------------------------------------------------------------------------- |
| describe                                         | Sets it                                                                     |
| hide, unhide                                     | None                                                                        |
| rename A → B                                     | A's sentence is always cleared. B receives it unless B already has one      |
| rename A → B, `reversed`                         | A's sentence is cleared and never moved, because its direction is now wrong |
| rename A → A (spelling only, or a pure reversal) | Kept                                                                        |

Hidden state keeps its present rename behaviour. The theme journal shares
`move_state_for_rename` and must not change.

### A label's standing

One function in `relation_labels` answers this for every caller. It checks the cheapest
facts first, so a described label never needs the vault scan.

| Standing  | Test, in order                                                     | When written                        |
| --------- | ------------------------------------------------------------------ | ----------------------------------- |
| Fixed     | `recurred from`, `recurred to`                                     | Goes through                        |
| Described | The journal has a sentence                                         | Goes through                        |
| Known     | Hidden, or has an effect in `config.yml`, or has at least one link | Goes through; warns unless hidden   |
| New       | Anything else                                                      | Warns until `enforce`, then refuses |

- Standing never depends on whether a catalog row exists, because described labels now
  have rows before their first link.
- A label hidden with `||` anywhere in the same draft counts as one-off for the whole
  draft.
- If the journal or catalog cannot be read, the label goes through with a warning.
  Missing evidence never blocks a capture.

### The closest existing label

For a New label only, offer at most one visible label. Never offer a hidden or fixed
one. Try these in order:

1. **`inverse`**: the typed text is the inverse of an existing label. Carries
   `flips_direction: true`.
2. **`start`**: the typed text is three or more characters and begins an existing label.
   The most-used match wins.
3. **`near`**: one edit away for labels of 4–5 characters, two for 6 or more. The
   closest wins, then the most used.

### JSON, all additive

| Where                                                                | Field                                                                                                                                                      |
| -------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Label rows in `relations list` and `capture-complete`                | `description` when there is one; `undescribed: true` when a Known, visible label has none                                                                  |
| `relations list` counts                                              | `undescribed`                                                                                                                                              |
| The typed row in `capture-complete`                                  | `needs_description: true` when New, sent whatever the pipe count, and `did_you_mean {label, key, replacement, hide_replacement, reason, flips_direction?}` |
| Relation picker rows with `existing_label`, and `relation_updates[]` | `label_description`                                                                                                                                        |
| `relations rename`                                                   | `description_note`, and `needs_description: true` when the new label ends up without a sentence                                                            |

`description` on a label row is the label's sentence. On a row about a task that word
already means the task's text, so those rows use `label_description`. A row carrying
neither `description` nor `undescribed` came from an older bob.

### The command

```text
bob relations describe LABEL DESCRIPTION [-b DIR] [-f human|json]
```

- One line of plain text. Collapse whitespace; refuse blank text, control characters,
  and anything over 140 characters. Over 100 succeeds with a hint to shorten it. Reuse
  `DESCRIPTION_AIM` and `DESCRIPTION_LIMIT` from `records/schema.rs`.
- Describing again replaces the sentence. Describing a label before its first use works.
- Refusal codes: `invalid_label`, `invalid_description`, `reserved_label` for the two
  fixed labels, `unchanged`, and `lock_busy`.
- Success: `🪢 Described “builds on” · It starts from the other task's result.` When it
  replaced a sentence, also print the old one, so it can be put back.

## The design on screen

### Choosing a label (Mac card and Obsidian stage)

```text
duplicate of  ⇄ duplicated by        8 links  ⊘ cancels  ↳ moves dependents   ⇥
The same work written down twice; the other task is the one to keep.
```

- Line one holds the label, inverse, link count, and effect badges. Line two is the
  meaning, one step quieter, on one line, cut with an ellipsis when long and shown in
  full on hover.
- A Known label with no sentence shows `No description yet` in the quietest style.
- Search still matches names only, so prose can never put a closing label under Tab.

### Naming a new label

Return on a New label opens one question in the same card.

```text
What does it mean when one task “builds on” another?
┌──────────────────────────────────────────────────────────┐
│ It starts from the other task's result.               39 │
└──────────────────────────────────────────────────────────┘
“It” is the task that holds the link. Call the other one “the other task”.
↩ save and link   ⌃D use once, no description   esc back
```

- When the typed text is close to an existing label, that label is offered first. Typing
  `duplicate` adds the line `Did you mean “duplicate of”?  ⇥ use it` under the field.
- **Return** saves the sentence, then links. **⌃D** makes the label one-off and links.
  **Esc** returns to the label list with the query and draft intact.
- Return on an empty field stays put and says
  `Write one sentence, or press ⌃D to use it once`.
- The counter turns amber past 100 characters and red past 140, where Return is
  disabled.
- `~`, `=`, and `|` type normally in this field. They flip or toggle things in the label
  list, so guard them here the way rename mode already does.
- If saving fails, the text stays in the field with bob's message under it.
- If the draft is then dropped, the label stays described and unused, which is harmless.
- One-off labels, and labels picked from the list, never see the question.

### Reading a label

Hovering a label pill in an Obsidian note shows two lines:

```text
this task — duplicate of → “Plan the trip”
The same work written down twice; the other task is the one to keep.
```

On the other task the pill reads `duplicated by`, but the hover still shows the stored
direction: `“Fix the trip” — duplicate of → this task`. “It” is always the task on the
left. Pills keep their size, and screen readers get the same text. Phones have no hover,
so there the meaning appears only in the label stage.

## Phases

Every phase reads this whole plan first. Rules for all of them:

- **bob-cli.** Read `cli_rules.md` and `docs.md` through `/sase_memory_read` before
  changing help or docs. Finish with `sase tool run check` and `just docs-check`. Never
  touch versions or `CHANGELOG.md`.
- **bob-plugins.** Open it with `/sase_repo` and read its `AGENTS.md`. Edit `src/`
  fragments, never `main.js`, and keep each at or under 1000 lines:
  `426-picker-relation-stage.js` is at 1000 and
  `428-picker-relation-label-vocabulary.js` at 972, so new code goes in new fragments
  registered in `src/fragments.json`. Bump the touched plugins' patch versions and add
  new test files to `test:unit`. Finish with `npm run build`, `npm test`,
  `npm run docs:check`, and `bob plugins sync` (never `--force`).
- **bob-mac-capture.** Open it with `/sase_repo` and read its `AGENTS.md`. Run
  `Scripts/macos-ci-check` before landing and `Scripts/macos-ci-check --landed` after
  every push, both through `/sase_monitor`.
- **The live vault.** `bob plugins sync` deploys plugin files there. Beyond that, only
  `backfill` writes to it, and only by running `bob relations describe`. Nobody edits a
  vault file by hand. Tests use scratch vaults.

### Phase `contract` (bob-cli)

- **Journal and fold.** `relation_labels/journal.rs`: the new event, `reversed`, and the
  fold table above. Relations need their own rename step; leave the shared theme one
  alone.
- **Catalog.** `relation_labels/mod.rs`: list an unused label only when it is hidden or
  described; expose descriptions, the two fixed sentences, `standing`, and `closest`.
- **Rename and reverse.** `rename.rs` and `reverse.rs`:
  - A visible label with no links is a free target, described or not, so it no longer
    refuses with `label_exists`. Hidden or linked targets still do.
  - Report what happens to the sentence. A reversed rename whose target has none says to
    describe it and prints the command.
  - `renamed_reappeared` requires at least one link.
- **Configured labels.** A described label with no links keeps `configured: true` and
  its effect flags. Today both the `list` overlay and the `capture-complete` overlays
  drop the mark as soon as a catalog row exists; `obsoleted by` hits this on day one.
- **Commands.** `bob relations describe`, wired through `runner.rs`, `native.rs`,
  `completion/tree.rs`, and `completion/kinds.rs`. `bob relations` prints the meaning on
  a dim second line and `N undescribed` in the header. Shell completion adds the meaning
  after the count and effects. All stay readable with `NO_COLOR`.
- **Vectors.** Extend `tests/fixtures/relation_labels/vectors.json` with the fold cases,
  unused-label listing, `standing`, and `closest`. Cover each trap: a described unused
  rename target, a rename onto a label that already has a sentence, describe followed by
  a hidden-state move, a reversed rename, and describing `obsoleted by` before its first
  use.
- **Docs.** In `docs/task-relations.md`, amend RV1 (its ban on the word "description"),
  RV2, RV3, RV7, RV8, and RV10, and add RV11 "Describing a label". Update
  `docs/reference/json-outputs.md` and `docs/guides/link-related-tasks.md`, then run
  `just docs-gen`.

### Phase `capture` (bob-cli)

- **Label rows.** `capture_complete/candidates.rs`, `model.rs`, and `render.rs`:
  `description`, `undescribed`, `needs_description`, and `did_you_mean`. Set
  `configured` on described, unused, configured rows. The draft's zsh completion shows
  the meaning too.
- **Task rows.** `label_description` on relation picker rows that carry `existing_label`
  and on `relation_updates[]`.
- **The check.** Run it once per batch, over every item's typed relations, near the top
  of `plan_capture_batch_inner`. That one place covers `bob capture`, project-note rows,
  and `bob task relate`, which enters through `plan_capture_batch_from_items`. Load the
  journal and catalog at most once per batch, and the catalog only for a label the
  cheaper facts cannot settle.
- **Two warning codes**, so clients can tell them apart:
  - `relation_label_undescribed`: a New label. `enforce` turns this into the refusal.
  - `relation_label_missing_description`: a Known, visible label. Always a warning.
- **What it never touches.** Hand-edited lines, `bob task reconcile`, recurring tasks,
  and meeting notes do not pass through typed relations. Add a test for each so it stays
  so.
- **Lane cost.** Two lanes change: `capture-complete` label rows and `capture --dry-run`
  with a labelled relation. `scripts/dev/bench_capture` has no label scenario, so add
  one for each. Record before and after; a budget miss or a regression over 20% blocks
  landing.

### Phase `mirror` (bob-plugins, Bob Ledger Tools)

- **Model.** `147-relation-label-model.js`: the event, `reversed`, the fold,
  unused-label listing, fixed sentences, `standing`, and `closest`. Copy the vectors
  byte for byte, update their README, and run every new group.
- **API.** `api.relationLabels` stays version 1 and gains
  `describe(label, text, { via })`, `standing(label)`, and `closest(label)`. Rows gain
  `description` and `undescribed`. Pass flags first, then `--`, then the label and text,
  so a sentence may start with a dash. An older bob resolves as `unsupported`, like the
  other writers.
- **Effects from config.** `standing` needs the configured effect labels, which today
  are read in Bob Navigation Hotkeys. Take them as an argument rather than parsing the
  config in a second plugin.
- **Hover.** Label pills in Live Preview and Reading view get the two-line hover and
  matching accessible text, on both LINKS and LINKED FROM rows. Mention pills are
  unchanged. A journal change must refresh the text without reopening the note. Keep the
  Live Preview performance tests green.
- **Docs.** `docs/develop/plugin-apis.md` and `docs/task-relations.md`.

### Phase `stage` (bob-plugins, Bob Navigation Hotkeys)

- **Rows.** Move the effect lines onto line one so both apps match, then add the
  meaning. A temporary state (one-off, warning, just hidden, disabled) takes over line
  two while it lasts, so rows never change height.
- **The question.** As designed, for both new links and relabels, and with several
  targets selected. Keep the existing close, move, and merge confirmations: the question
  comes first, then the usual confirmation.
- **Suggestions.** `⇥` accepts a `start` or `near` match. An `inverse` match is a hint
  that names the other gesture (`l` or `⇧L`), because this stage cannot flip direction.
- **Without bob.** On a phone, or with a bob that has no `describe`, link the label and
  say that it still needs a description. Never block the link.
- **Badges.** Relation badges on rows in the Links stage
  (`410-picker-filter-and-render.js`) get the meaning on hover.
- **Manager.** Relation labels shows the meaning, flags missing ones, and puts their
  count in the subtitle. Its action list gains `Describe` with the `d` key. The fixed
  labels are not listed there today and stay out.
- **Rename preview.** Show bob's `description_note`.
- **Docs.** `docs/bob-navigation-hotkeys.md` and `docs/task-card.md`.

### Phase `mac` (bob-mac-capture)

- **Decode.** `CaptureCompletionCandidate` already reads `description`. Add the new row
  fields, `label_description` on both row types, and `description` on
  `CaptureRelationLabelInfo` for the Hidden section. Everything decodes tolerantly.
- **Rows.** `RelationLabelPromptCard`: fixed 48-point rows from
  `CapturePanelLayout.completionRowHeight`, and a list height for five rows (the
  existing `completionViewportHeight`, 252 points, in place of 156). Shrink the list
  rather than clip the card when the panel is short. An older bob keeps today's one-line
  rows.
- **The question.** A describe state beside the existing `rename` state on
  `CaptureRelationLabelPromptState`, with its own key routing. Ask only when the fresh
  typed row says `needs_description` and one-off is off. Save on the serial
  `relation-label-pref` lane so a save survives closing the panel.
- **Suggestions.** `⇥` on a `start` or `near` match links that label. On an `inverse`
  match it flips the direction, fills in the label, and returns to the label list, so
  Bryan sees the flipped sentence before Return commits it.
- **Labels typed straight into a draft.** When a preview or a capture reports
  `relation_label_undescribed`, as a warning or an error, offer to answer the question
  right there, then refresh the preview. This is how the panel asks instead of failing
  once `enforce` lands.
- **Hover.** The preview line and the `Already linked · label` badge show the meaning.
  The rename preview shows `description_note`.
- **Tests and docs.** Fixtures from a bob built from master, plus the older-bob
  fixtures. Hosted keyboard tests for every key in the question, VoiceOver labels, and
  light, dark, and increased-contrast renders. Update `docs/relationship-pickers.md`,
  `docs/keyboard.md`, and `docs/protocol.md`. Report before-and-after panel timings from
  `Scripts/capture-perf-report`; if no Mac session is available, say so rather than
  estimating.

### Phase `backfill` (live vault)

1. **Wait for the machines.** Read `tailnet.md` through `/sase_memory_read`. On athena,
   apollo, and the Mac, `bob relations describe --help` must exit 0. If one lags, write
   nothing and poll through `/sase_monitor`. Do not upgrade a machine yourself. After a
   day of waiting, use `/sase_questions` to tell Bryan which one needs
   `just install-all`.
2. **Write the sentences.** Run one `bob relations describe` per row below. Skip a label
   that already has a sentence, and list any whose text differs. Never invent text for a
   label the table lacks; list it instead.
3. **Check.** `bob relations -a` shows every sentence and `0 undescribed`. A second run
   changes nothing. The only vault change is new lines in `.bob/relations/`. Look at the
   Mac card, the Obsidian stage, a label hover, and the manager, and say plainly which
   of these could not be checked.

> [!decision] sentences = drafted
>
> Approving this choice is what authorizes the 11 writes. If the DECISIONS block says no
> human reviewed the plan, stage the 11 commands behind `/sase_gate` instead of running
> them.

> [!decision] sentences = hold
>
> Skip steps 2 and 3. Still do step 1, because later labels need every machine ready.
> Hand Bryan the 11 ready-to-edit commands. The labels keep working and warn when used.

| Label            | Sentence                                                             |
| ---------------- | -------------------------------------------------------------------- |
| `implemented by` | The other task does everything it asked for.                         |
| `superseded by`  | The other task replaces it: same goal, different approach.           |
| `inspired by`    | The idea came from the other task; neither one waits on the other.   |
| `merged into`    | A piece of a bigger effort; its notes now live in the other task.    |
| `verified by`    | Its work is built; the other task checks that it really works.       |
| `extended by`    | Its own work is done; the other task takes it further.               |
| `duplicate of`   | The same work written down twice; the other task is the one to keep. |
| `starts after`   | Best begun once the other task ends; a reminder, not a blocker.      |
| `notes from`     | Its notes were taken during the other task, usually a meeting.       |
| `idea for`       | A suggestion the other task could use, with no promise to do it.     |
| `obsoleted by`   | The other task made it unnecessary, so nobody needs to do it.        |

The two fixed sentences ship in code instead: `recurred from` is "The other task is its
previous occurrence." and `recurred to` is "The other task is its next occurrence."

### Phase `enforce` (bob-cli)

> [!decision] new_label_rule = refuse
>
> Turn the New-label warning into a refusal with code `relation_label_undescribed`,
> carrying the label and, when known, its place in the draft. It applies to
> `bob capture`, dry runs included, and `bob task relate`. Nothing is written when it
> refuses. The message names both ways forward: for capture, the exact
> `bob relations describe` command or `||`; for relate, `describe` or
> `hide --allow-unused`. Subject:
> `feat(relations)!: require a description for new relation labels`.

> [!decision] new_label_rule = warn
>
> Leave the warning as it is and land no breaking commit. Say in RV11 that a new label
> warns. The rest of this phase is unchanged.

- **Tests.** Each standing through capture and relate, a mixed draft with `||` and `|`
  on the same new label, unreadable journal and catalog, and a refused batch that writes
  no file.
- **Docs.** RV11 states the final rule; update `docs/capture.md` and the refusal lists.

> [!decision] task_types = bead
>
> Through `/sase_new_task`, file one task bead for type descriptions. Say that the
> sentences belong in `config.yml` and that the two-line row is ready to reuse.

> [!decision] label_record
>
> Through `/sase_memory_write`, add `decisions:relation-labels-carry-descriptions`:
> every new reusable label carries one sentence; one-off labels are exempt; older gaps
> warn; prose never changes behaviour; the sentence lives in the label journal. Record
> the rejected alternatives (sentences in `config.yml`, a closed vocabulary, label
> pages, refusing old labels), the cost, and what would reopen it: the question mostly
> being dodged or filled with junk. Mark
> `decisions:relation-label-prefs-live-in-per-host-journal` superseded-in-part with one
> back-link sentence, because its list of event kinds and its rename rule are out of
> date once this ships. Both were proposed by the report rather than requested, so this
> is off by default.

> [!decision] relation_glossary
>
> In `glossary:task-relation`, add one sentence: a reusable label carries a one-sentence
> description, required before its first use, while a one-off label carries none.

If a memory decision is off and no human reviewed the plan, record a
`PROPOSED FOLLOW-UP:` note on the phase bead. If a reviewer turned it off, file nothing.

## Landing

The land agent, before it closes this epic:

1. Checks that `bob relations` shows a sentence on every visible label (or, under
   `sentences = hold`, that the 11 commands reached Bryan). Checks that a scratch-vault
   capture with a new undescribed label behaves as `new_label_rule` says.
2. Tells Bryan about two things this epic does not change. Athena's applied config does
   not list `obsoleted by` until chezmoi is applied, so its cancel badge is missing
   there. Some older `superseded by` links really mean "made unnecessary"; they are left
   alone.
3. Records the sponsoring bead's return:

   ```bash
   sase bead return bob-cli-15m -o done \
     -s "New relation labels need a one-sentence description, shown wherever a label is picked or read." \
     -v "Run bob relations: each label shows its sentence. Then type a new label in the capture panel or an Obsidian task: it asks what the label means before linking." \
     -e <this plan's plan: ref or URL> \
     -e research:202612/described_relation_labels/described_relation_labels__final.md
   ```

   Adjust the summary if a decision changed the outcome.

4. Closes the epic, then closes `bob-cli-15m` if it is still open.

## Risks

- **The question gets dodged.** If ⌃D or junk text becomes the habit after a month, turn
  the refusal back into a warning. The display is worth more than the requirement.
- **A machine lags.** Its bob reports the new lines as malformed but loses nothing.
  `backfill` waits, and so does `enforce`.
- **Capture gets slower.** The check reads the small journal first, so after the
  backfill almost no label needs the catalog. The bench decides.
- **The two rule engines drift.** Every rule Obsidian mirrors has a shared vector.

## Non-goals

- Label pages, a new manager screen, searching by description, or a separate dictionary
  file.
- A closed label vocabulary.
- A key for editing a sentence inside the card. Use the manager or the command line.
- Clearing a sentence without replacing it.
- Descriptions on task types, beyond the `task_types` decision.
- Relabelling existing links.
