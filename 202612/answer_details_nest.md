---
tier: tale
title: Nest an answer's details under its Answers bullet
goal:
  New and repeat filings put answer details under one Answers bullet. The filed_records
  choice governs repair of existing flat details.
size: medium
decisions:
  leads:
    ask: Should an answer's time and author show once, on the Answers bullet?
    choices:
      once:
        The Answers bullet says who answered and when; a detail repeats that only if it
        differs
      each:
        Details keep the lead they have today, and the Answers bullet keeps the filing
        time
    default: once
    why:
      Six equal leads bury six short facts, and the task's own answer already shows one
      lead
    answer: once
  filed_records:
    ask:
      Should `bob records tidy` also nest the details of records that are already filed?
    choices:
      tidy: The nightly run fixes the 10 flat records by itself, in one commit
      leave: New details nest on every filing. Existing flat details stay where they are
    default: tidy
    why:
      The record in the screenshot is one of the 10, and tidy already repairs old record
      shapes
    answer: tidy
proposed_by: bbugyi200.athena.bob-cli-182--review
proposed_with: codex/gpt-6.3-astra
bead: bob-cli-182
decided_by: reviewer
decided_via: tui
create_time: 2026-12-26 14:58:34
status: wip
---

- **BEAD:**
  [bob-cli-182](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-182/README.md)

# Plan: Nest an answer's details under its Answers bullet

Sponsoring bead: `bob-cli-182`.

## The problem

Filing a question writes one bullet that links back to the task, and then one more
first-level bullet for each answer detail. Nothing shows that the details belong to the
answer, and each one repeats the same time and agent name:

```markdown
- _2026-12-26 07:04_ — Answers [[fleet#^athena-temp]].
- _2026-12-26 07:01 · 🤖 athena.fleet-45_ — Heat: over the last 30 days …
- _2026-12-26 07:01 · 🤖 athena.fleet-45_ — Cooler: the fans are already …
```

The cause is `record_notes` in `src/native/questions/file/record.rs`. It returns the
Answers line and every detail as separate `RecordNoteInput::bullet`s. Every way to file
(`bob questions file`, a bare `!note:id`, an answer in a draft, the Answer Card, and Bob
Mac Capture) goes through `plan_filing_in`, so one fix covers them all.

## The result

```markdown
- _2026-12-26 07:01 · 🤖 athena.fleet-45_ — Answers [[fleet#^athena-temp]].
  - Heat: over the last 30 days …
  - Cooler: the fans are already …
```

This is the shape the answer already has on its task: one lead, details beneath.

### Rules

1. **Beneath the link.** File each new detail under the Answers bullet. Rows beneath a
   detail stay beneath it, one level deeper. Use two spaces per level in new records.
2. **Time and author.** The example shows `leads = once`. See the `leads` callouts.
3. **Bryan's own notes stay out of it.** Notes added to the record later are still
   first-level bullets, and Bob never moves or nests them.
4. **Filing again adds beneath.** A new detail goes after the last row beneath the
   Answers bullet, not at the end of `## Notes`. Bullets that are already in the record
   never move when a question is filed again, and a detail found anywhere in the record
   is still not written twice.

> [!decision] leads = once For a new Answers bullet, use the same choice as
> `NewAnswer::form` in `file/merge.rs`. When `text_stays` is true, use
> `kept_lead.text(minute)`, even if the form sent the same answer back as input.
> Otherwise use Bryan's filing minute. Share this choice in `NewAnswer`. Leave the
> task's `added_rows` behavior alone.
>
> For each direct detail, an explicit canonical lead wins. Otherwise a kept detail uses
> `kept_lead.text(minute)` even when Bryan replaces the answer, and an added detail uses
> Bryan's filing minute. Omit a lead only when both minute and signer match the parent.
>
> | Filing                             | Answers bullet | Details                                     |
> | ---------------------------------- | -------------- | ------------------------------------------- |
> | The agent's answer as it is        | Agent's lead   | Bare                                        |
> | The same, plus a detail Bryan adds | Agent's lead   | Agent's bare; Bryan's has `*minute* — `     |
> | Bryan replaces the text            | `*minute*`     | Agent's keep the agent's lead; Bryan's bare |
> | Bryan writes the whole answer      | `*minute*`     | Bare                                        |
> | An answer typed without a lead     | `*minute*`     | Bare                                        |
>
> On a new record, `created` retains the filing time. When filing again adds rows,
> compare with the stored Answers lead. Keep that parent unchanged, and keep the new
> details' leads if the parent has no canonical lead.

> [!decision] leads = each The Answers bullet keeps `*minute*`, and every direct detail
> keeps the lead it gets today.

## Changes in bob-cli

Nothing changes in bob-plugins or Bob Mac Capture. The muted `07:01 · 🤖 …` lead already
works on nested bullets, and Mac Capture shows the record's Markdown as `bob` returns
it. The JSON keys of the form stay the same.

### 1. One pure module for the Answers block

Add a small module under `src/native/questions/` for these operations on record text,
without vault reads or writes.

- **Finding the Answers bullet.** Use `markdown::MarkdownIndex::parse` directly. Look
  for a live first-level bullet under `## Notes` whose body after `strip_note_stamp`
  starts with `Answers [[`. Apply the link test from `TaskRef::is_linked_from` to that
  specific link, including aliases and the block ID. Ignore YAML, quotes, fences and
  incidental mentions of the task. Use the same live-link rules when checking for an
  existing backlink so an example in a fence cannot suppress the real one.
- **Rendering the rows.** Reuse `detail_bullets` for escaping and relative indentation.
  For each direct detail, prefix its first line with ` -` and each subsequent nonblank
  line with two spaces **in addition to** its existing indent. Pass one string per
  physical line to `with_nested`, including empty strings for blank lines. Only a fence
  that is itself a direct detail gets a `Code:` row. A fence under a detail stays under
  it.
- **Inserting rows.** The bullet's `block_end` is the byte offset after its last
  nonblank line, including any nested fence. Match the indent of its first direct child
  bullet if present, otherwise use two spaces. Keep the file's line endings, and a
  missing final line end stays missing only if nothing was added after it.

### 2. Filing

In all three cases, keep filing's duplicate check against existing bullet first lines
anywhere in the record, stripping only canonical stamps. Filter before inserting or
appending so restoring a missing link never copies details twice.

- **No link back yet** (a new record, or an existing one without the link): write one
  `RecordNoteInput::bullet("{lead}Answers {link}.")` and pass the rows through the
  existing `with_nested`. Keep writing leads here, not through the album's stamping,
  which would read `2027-01-05: the release` as a date.
- **The Answers bullet exists.** Insert only missing rows beneath it. Pass no appended
  notes for this insertion.
- **A backlink remains without a clear Answers bullet.** If Bryan rewrote it as prose or
  an ordinary note, fall back to first-level details with their own leads as today.
  Never attach details to an unrelated bullet that happens to mention the task.

`Planner::stage` is the only caller of `RecordStage::stage_update`. Pass the already
read `FiledRecord` path and contents as the expected target and original bytes. Check
that `resolve_update_target` selects that path. Use a copy with any insertion applied as
the input to `plan_record_update`, then pass the untouched original to `stage` for the
write guard. Drop the second read in `stage_update` so offsets and guard always refer to
the same snapshot. Keep the existing album planning, preview and retry path.

Update the comments and doc comments that describe the old shape.

### 3. Records that are already filed

> [!decision] filed_records = tidy `bob records tidy` runs every night on athena, and
> its job is to bring old records to the current shape. Teach it this one:
>
> - Within the selected albums, consider only `questions.album`. Require one unambiguous
>   Answers bullet under `## Notes` followed by a first-level stamped bullet before
>   looking up the task. Skip just this repair if questions are off, config is broken,
>   or the task cannot be resolved. Ordinary tidy rules still run.
> - Keep lookup inside `questions`, where `QuestionVault` and `QuestionLookup::album`
>   are visible. Open once per run without `for_reading` or `lock`. Real runs already
>   hold the lock and dry runs take none. Resolve the link with
>   `resolve_question_anywhere` for live and archived tasks. Require one nonblank answer
>   whose `QuestionLookup::record_path` resolves back to this exact record.
> - Indent matching siblings in place, keeping order. Only take the consecutive run
>   following the Answers subtree. Stop at the first unrelated or ambiguous item, prose
>   or heading. Compare each **whole** stamped bullet, including continuations, children
>   and fences, with the old writer's rendering of one direct detail via
>   `detail_bullets`. Account for explicit detail leads and line endings. Filing's
>   first-line check alone would move an edited subtree or an unrelated `Code:` block.
>   Count each task detail at most once, including matches already nested. Leave
>   uncertain matches alone.
> - Run nesting before the other `tidy_note` rules. Include nesting alone in the
>   condition that produces `TidyPass.after`. Keep the record's original bytes for the
>   diff and write guard and add the matched task note's path and exact contents to
>   `TidyPlan.dependencies` so an edit to either note invalidates the plan. Use the same
>   combined pass for the defensive second pass in `plan_tidy` and for `verify_clean`,
>   reusing the matched answer data. A second run plans nothing.
> - Report `answers_nested` (direct details moved) in `counts` and each `changes[]` row.
>   Show `nested N answer details` for nonzero counts in both `change_totals` and
>   `change_names` so a nesting-only change never prints as `unchanged`.
>
> With `leads = once`, move the task answer's canonical lead to Answers and remove it
> from the moved details only if they all share that lead, the old unsigned Answers
> minute equals the record's local `created` minute, and the parent had no children.
> Otherwise keep all leads. This preserves a distinct filing time and the attribution of
> any existing children. With `leads = each`, only indentation changes.

A read-only check on 2026-12-26 compared the vault's 10 filed records with their tasks.
All 46 flat details match a detail on their task exactly, and all of them carry the
answer's own lead. In each record, `created` is the same minute as the Answers bullet.
So nothing is lost in any of them.

> [!decision] filed_records = leave Leave `tidy.rs` alone.

The coder never edits vault files. If approved, the repair runs when the updated
`bob records tidy` next runs there.

### 4. Documentation

Read the `docs.md` and `cli_rules.md` reference memories first.

- `docs/questions.md`: the example under **The record**, and the paragraph after it that
  says each detail gets a bullet of its own. State the lead rule, and what filing again
  does with a new detail under **Filing again**.
- In `docs/records.md` and `docs/reference/vault-format.md` under **Record notes**,
  distinguish ordinary unstamped children from filed details that carry a lead.
- Only when `filed_records = tidy`, update the tidy summary there,
  `docs/vault-git-sync.md` step 9, `build_cli_tidy` help, and the tidy contract, JSON
  fields and command table in `docs/records.md`. Clarify that moving an existing lead
  preserves attribution and that nesting can affect rendered tracks on the next
  `bob albums sync`.

No SASE memory note describes the old shape, so none changes.

## Tests

In `tests/cli/question_filing.rs`, `src/native/questions/file/tests.rs`, and unit tests
of the new module:

- A new record matches byte for byte, with a detail that has its own child and one with
  fenced code (`filing_links_the_task_and_its_record_and_leaves_the_task_open`).
- Cover the lead table for `once`, or the existing per-detail leads for `each`. Include
  an explicitly stamped detail, a form echoing the same text, and an answer without
  details (one Answers line, no empty child).
- `2026-01-05: not a date.` stays text as a nested row, also after `bob records tidy`.
- Repeating a filing gives `unchanged`. Repairing the task's stale link after a record
  rename gives `updated` (`a_record_is_found_again_after_its_link_is_lost`), then
  `unchanged` on repeat. Both keep one record and one copy of each detail. Also cover
  the reverse case where the task still links to a record missing its Answers bullet.
- Filing again with a new detail puts it beneath the Answers bullet when Bryan has added
  a first-level note below, when the bullet has no children yet, when the children are
  indented with a tab, and in a record that is still flat (whose bullets stay put).
- Windows line ends and a missing final line end. Check insertion after a closing fence
  and before a later heading. A fenced imitation cannot become the parent.
- A link back in prose falls back to first-level bullets.
- The dry-run form's `record.markdown` equals what the real run writes on both create
  and update. Use `before_write` to edit the record during a refile and verify the retry
  keeps the edit and inserts the new detail once.

When `filed_records = tidy`, include tidy unit and CLI tests alongside the existing
coverage in `src/native/records/tidy.rs` and `tests/cli/records.rs`.

- A flat record with matching leads becomes byte-identical to a fresh filing given the
  same inputs and time. Cover an archived question and a nesting-only change.
- Preserve edited subtrees even when the first line matches, a later note repeating an
  already nested detail, and backdated notes. Keep leads for mixed authors, a differing
  `created` minute or existing children.
- With no resolvable task, a link to another record, questions off or broken config,
  skip nesting and still perform any ordinary tidy work.
- Check dry-run diffs and counts against a real run in a temporary vault. A dry run
  writes nothing, a task edit invalidates a pending repair, and a second successful run
  is clean.

## Checks before closing

1. `just docs-gen`, then `just docs-check`.
2. When `filed_records = tidy`, preview the change against the real vault with the new
   binary via `cargo run --bin bob -- records tidy question -d`. Check the diff against
   the baseline of 10 records and 46 details, accounting for any edits or new filings
   since the survey. Never run it against the real vault without `-d`.
3. `sase tool run check`, handed to `/sase_monitor` because it takes about 18 minutes.

Commit as `fix(questions): …`. It is not a breaking change: no JSON key or option goes
away. Do not touch `Cargo.toml` versions or `CHANGELOG.md`.

Then record the return before closing the bead:

```bash
sase bead return bob-cli-182 -o done -s '<what changed>' \
  -v 'Close a question whose answer has details; its record shows them under Answers' \
  -e <commit SHA>
sase bead close bob-cli-182 --note '<what you verified>'
```

If a repair of filed records was approved, say in the note that it runs with the first
nightly after the release, or at once with `bob records tidy question`.

## Governing decisions

- `decisions:questions-file-before-done`: the record links back from its body, and only
  Bryan files. Both stay.
- `decisions:question-answers-file-under-their-root`: which root a record gets does not
  change.
- `decisions:task-block-anatomy`: keep the task's answer placement and existing filing
  edits unchanged.
- `decisions:album-tracks-are-stored-projections`: only `bob albums sync` writes tracks.
- `decisions:bob-cli-releases-ride-a-daily-train`: no version or changelog edits.
