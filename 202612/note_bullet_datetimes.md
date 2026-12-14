---
tier: epic
title: Datetime stamps on notes added to existing tasks
goal: 'A note bullet added to a task that already exists starts with the minute it
  was added, as `- *YYYY-MM-DD HH:MM* — text`, whether it comes from capture or from
  a Bob note gesture in Obsidian. Notes written together with a new task stay plain,
  and a stamp never leaks into a task title, block ID, or Gmail watch.

  '
phases:
- id: stamp-core
  title: Shared note-stamp grammar and stamp-free splits
  depends_on: []
  size: small
  description: 'stamp-core: share the record-note stamp grammar across bob-cli, add
    a strip helper and a vector fixture, and make `bob task split` drop the stamp
    from new task titles.

    '
- id: capture-stamps
  title: Capture stamps notes filed under existing tasks
  depends_on:
  - stamp-core
  size: medium
  description: 'capture-stamps: stamp every top-level note that `bob capture` files
    under an existing task, skip tasks created in the same draft and Gmail wires,
    and update tests and docs.

    '
- id: obsidian-stamps
  title: Obsidian readers and note gestures
  depends_on:
  - stamp-core
  size: medium
  description: 'obsidian-stamps: port the strip rule to the plugins'' split, promote,
    and block-ID naming code, then stamp notes opened with Ctrl+Shift+O and o/O when
    they are finished.

    '
decisions:
  stamp_obsidian_notes:
    ask: Should notes opened in Obsidian with Ctrl+Shift+O or o/O be stamped too,
      not just captured ones?
    default: true
    why: The task says all note bullets, and these gestures are Bob's own way to add
      one.
    answer: true
  sign_agent_notes:
    ask: When an agent captures a note onto a task, should the stamp also name the
      agent?
    default: false
    why: The task asks only for a datetime; every reader here accepts a signed stamp
      either way.
    answer: true
  glossary_note:
    ask: Should the Note Bullet glossary entry mention the new datetime stamp?
    memory:
    - glossary:note-bullet
    default: false
    answer: true
proposed_by: bbugyi200.athena.1md
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-13 14:53:31
status: done
bead_id: bob-cli-xq
---

- **PROMPT:** [prompts/202612/note_bullet_datetimes.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/note_bullet_datetimes.md)
- **BEAD:** [bob-cli-xq](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-xq/README.md)

# Plan: Datetime stamps on notes added to existing tasks

## Context

This completes `^note-bullet-datetimes` in `bob.md`: "Start adding datetime prefix to
all note bullets added to tasks after the creation of that task (i.e. not at creation)!"

Before and after, for `bob capture 'Ping Alice @foo+bar'` at 15:02:

```markdown
- [ ] #task Upgrade Postgres [created::2026-07-31] ^bar
  - Written when the task was created
  - Ping Alice ← today
  - _2026-12-13 15:02_ — Ping Alice ← after this plan
```

Bob already has this exact stamp. Task logs use it, and dated record notes use it
through `stamp_note_text` in `src/native/records/note_stamp.rs`. This plan reuses that
grammar and adds no second one.

### Verified against the code

- **One capture choke point.** Every note that capture files under an existing task goes
  through `plan_sub_bullet_capture` (`src/native/capture/sub_bullet.rs`). It has two
  callers in `src/native/capture/plan.rs`: the single-note path and the `file_block`
  closure in `plan_multi_note_sub_bullet_item`. The second also serves `@route:id` links
  with bullets, through `plan_link_note_bullets`. Both callers already hold the batch's
  one `now`.
- **A draft can create a task and then add a note to it.** `New thing @foo^newt`, a
  blank line, then `child note @foo+newt` works today. That note is part of creation.
- **Gmail wires must stay link-only.** A direct child holding only `[[mail/…|✉️ …]]`
  watches that thread. A note holding only a Gmail URL becomes a wire later, when the
  detached worker replaces the URL. A stamp on either would silently end the watch.
- **Split would leak the stamp.** `bob task split` and its JavaScript twin use the
  bullet text as the task title, the stub alias, and the minted `^id`.
- **Bob Mac Capture needs no change.** Its task card shows Bob's exact bytes, as it
  already does for Work Log rows. It hides an item's own text when `task_line` matches a
  card row, so `task_line` must carry the stamped bytes.

### Governing decisions

- `decisions:task-log-entries-are-stamped-at-write`: same minute format, one stamp per
  gesture, strict writers, tolerant readers, never backfill.
- `decisions:task-block-anatomy`: only rows Bob classifies as notes are stamped. No new
  row kind, so the registry and TA vectors do not change.
- `decisions:capture-bullets-mirror-the-task-block` and
  `decisions:existing-task-links-carry-notes`: placement and nesting do not change.
- `decisions:drawers-keep-their-names`: drawer headers are never stamped.
- `decisions:notebook-routes-write-notes`: notebook notes are not task notes and stay
  plain.
- `decisions:gmail-reply-wait-is-a-tagged-hold`: the wire stays a direct link-only
  child.
- `decisions:mac-capture-is-a-thin-client`: Bob owns the bytes.
- `decisions:capture-keystrokes-have-latency-budgets`: the capture phase states its lane
  cost with a bench before and after.
- `decisions:bob-cli-releases-ride-a-daily-train`: no `Cargo.toml` version or
  `CHANGELOG.md` edits. Nothing here breaks a contract, so commits carry no `!`.

## The contract

### What gets a stamp

| Note                                                                                                                  | Stamped?                     |
| --------------------------------------------------------------------------------------------------------------------- | ---------------------------- |
| Top-level note filed under an existing task, in one of its drawers, or in a `^prj` note's `## Notes` or other section | Yes                          |
| Each top-level clipboard row (`%c`, `--clip`) filed there, including image embeds                                     | Yes                          |
| Note opened in Obsidian directly under an existing requirement                                                        | Yes                          |
| Bullets nested under a note                                                                                           | No; they belong to that note |
| Requirements and any bullets written under them in the same gesture                                                   | No                           |
| Drawer headers, managed links, logs, subtasks                                                                         | No                           |
| Notes written in the same draft that creates their task or project note                                               | No                           |
| A note whose whole text is a saved-mail wikilink or one Gmail URL                                                     | No; it is a Gmail wire       |
| Notebook notes, Pomodoro notes, Gap Notes, Google-owned event description bullets                                     | No                           |
| Notes moved by move, merge, tidy, promotion, or the first-requirement scoop                                           | Bytes unchanged              |

There is no backfill. Existing notes stay as they are, and nothing guesses a date.

### How the text is written

This is `stamp_note_text`, unchanged:

| Typed at 15:02 on 2026-12-13  | Written                              |
| ----------------------------- | ------------------------------------ |
| `Ping Alice`                  | `*2026-12-13 15:02* — Ping Alice`    |
| `2026-12-01: Talked to Bob`   | `*2026-12-01 00:00* — Talked to Bob` |
| `2026-12-01 18:30: Dinner`    | `*2026-12-01 18:30* — Dinner`        |
| `*2026-12-01 18:30* — Dinner` | unchanged                            |

The middle rows are how Bryan backdates a note, exactly as on record notes.

### Where a stamp is removed

When a stamped note becomes a task, the lead is dropped from the new title, stub alias,
and minted ID. Signed leads (` · 🤖 NAME`) are dropped too. Text that only looks
similar, such as a date-colon lead or a malformed stamp, is left alone.

`Ctrl+]` (note to requirement and back) keeps the bytes, so toggling twice restores the
note exactly. If a stamped requirement is later carried into its own task, the split
rule strips it.

## Phase: stamp-core

Work in bob-cli.

1. Move `src/native/records/note_stamp.rs` to `src/native/note_stamp.rs` and update its
   callers. Record behavior stays byte-identical.
2. Add `strip_note_stamp(text) -> &str`. It removes a canonical lead, signed or not, and
   returns anything else untouched. Build it on the existing canonical classifier.
3. Add `tests/fixtures/note_stamp/vectors.json` plus a short README. bob-cli owns the
   file and plugins copy it byte for byte. Cases are `{id, op, input, expect}` with `op`
   of `stamp` or `strip`. Cover plain, both date-colon forms, canonical, signed, invalid
   dates, a malformed interior, and multibyte text beside the dash. A Rust test runs
   every case.
4. In `src/native/task_split/plan.rs`, strip the lead in `collect_candidates` for all
   three candidate sources: task notes, requirements, and section bullets. Strip after
   the checkbox is parsed and before the stub check, so a stamped link-only note is
   still refused as `split_stub`. Children keep their bytes.
5. Update `docs/task-split.md` §2 first, then add vectors from SP56 on to
   `tests/fixtures/task_split/vectors.json`, its README, and the §6 index:
   - a stamped loose note;
   - a stamped drawer entry with a trailing `^anchor`;
   - a signed lead;
   - a stamped requirement being carried;
   - a stamped section bullet;
   - a stamped note with children.
6. Gate with `just check`. Commit as
   `feat(split): drop the note stamp when a note becomes a task`.

## Phase: capture-stamps

Work in bob-cli.

1. Add one pure helper that stamps a rendered note block: each zero-indent `- ` row gets
   `stamp_note_text`, and every other row is returned as is. It skips a row that is a
   Gmail wire (`is_gmail_wire_bullet_in_folder` with the configured folder) or whose
   whole text is one match from `gmail::ids::find_gmail_urls`.
2. Apply it at both callers, before `plan_sub_bullet_capture` and before the item's
   output is built. Stamp the rows, not only the joined text, so the preview roles still
   line up. Requirement blocks keep their own path and are never stamped.
3. Use `task_log_stamp(now)` from the batch `now`. A draft that files several notes, or
   one note on several tasks, shares one minute, and it matches any log entry from the
   same run.
4. Skip the stamp when this draft created the parent task. Decide that from the batch's
   original file text (`loaded_texts`), as the note-pull planner already does for
   freshness. A task that an earlier item only moved or merged into this note still
   counts as existing.
5. Output. `text` stays the typed text. `task_line`, the human preview, and
   `task_blocks` carry the stamped bytes. `--dry-run` and the commit must agree for the
   same clock. No schema or grammar revision changes.
6. > [!decision] sign_agent_notes
   >
   > Pass the signer from `resolve_agent_for_request()`, as record notes do. Reuse the
   > same additive top-level `agent` field, the `agent_*` warnings, and the one dim
   > `🤖 signed as …` stderr line. Read the agent config only when a note will be
   > stamped, and test that other drafts never load it. Extend "Agent-signed notes" in
   > `docs/records.md` to cover task notes.

   > [!decision] sign_agent_notes = no
   >
   > Always pass no signer. Agent runs and human runs write the same bytes.

7. Tests. Existing sub-bullet, multi-note, clip, drawer, `^prj`, link-with-notes,
   multi-target, and Gmail tests pin plain bytes. Update them with a fixed `BOB_NOW`.
   Add:
   - every "Yes" and "No" row of the contract table that capture can produce;
   - same-draft creation for a task and for a project note, which stay plain;
   - a task moved earlier in the draft, which is stamped;
   - both Gmail wire forms, on a direct child and inside a drawer;
   - the backdating rows;
   - one minute shared across a multi-note and multi-target draft, and with a Work Log
     entry from the same run;
   - CRLF notes;
   - dry-run bytes equal to committed bytes;
   - a `**Bold**` single note, which becomes a stamped note instead of an empty drawer
     header.
8. Docs: the "Sub-bullets under existing tasks", "Several notes at once", "Clipboard
   notes", and `%c` examples in `docs/capture.md`; the note rules in
   `docs/task-anatomy.md`; `docs/reference/vault-format.md`;
   `docs/reference/json-outputs.md` where it describes `task_line`; and any guide that
   shows output from `@route+id`. State the contract table once, in `docs/capture.md`,
   and link to it. Run `just docs-gen` and `just docs-check`.
9. > [!decision] glossary_note
   >
   > With `/sase_memory_write`, add one sentence to the **Content** paragraph of
   > `glossary:note-bullet`: a note added after its task exists leads with
   > `*YYYY-MM-DD HH:MM* — `, and a note written with the task does not. Then run
   > `sase memory init`.
10. Lane cost: the `capture --dry-run` lane gains one string format per note and no new
    file reads or scans. Run `scripts/dev/bench_capture` before and after and record the
    numbers in the phase notes. A budget miss or a regression above 20% blocks landing.
11. Gate with `just check`. Commit as
    `feat(capture): stamp notes added to existing tasks`.

## Phase: obsidian-stamps

Work in the `bob-plugins` linked repo, opened with `/sase_repo`. Read its `AGENTS.md`:
edit `src/` fragments, run `npm run build`, keep fragments at or below 1000 lines, and
never hand-edit a generated `main.js`.

### Readers

1. Add a small note-stamp twin (stamp, strip) and copy
   `tests/fixtures/note_stamp/vectors.json` from bob-cli byte for byte. Use identical
   fragments in `bob-navigation-hotkeys`, `block-id-prompt`, and `task-status-cycler`,
   with a test that runs the vectors against each and fails if the copies drift. Reuse
   each plugin's existing stamp validation where it has one.
2. Split: strip the lead where `256-task-split-plan.js` builds candidate titles, notes
   and requirements alike. Copy the updated `task_split/vectors.json` and pass SP56
   onward.
3. Block-ID naming: strip the lead in `promptBlockIdCleanHeadline` in both copies of
   `015-prompt-block-id-naming.js`, so a stamped note's suggested ID comes from its
   words.
4. Promote: strip the lead in `getPromoteLineToObsidianTaskRewrite`
   (`030-task-toggles.js`), so `Ctrl+Shift+]` on a stamped `## Notes` bullet makes a
   clean task title. Report the removal through `edits` so the cursor maps correctly.
5. Search the plugins for any other path that turns a plain bullet into a task or
   project title, including the project-conversion code in `bob-navigation-hotkeys`, and
   strip there too.

### Writer

> [!decision] stamp_obsidian_notes = no
>
> Skip this section. The reader work above still ships, because captured notes are
> stamped.

> [!decision] stamp_obsidian_notes
>
> Stamp a note when it is finished, not when its empty bullet opens. Typing `*` to start
> a drawer or `- [` to start a requirement on the empty bullet keeps working, and an
> abandoned bullet is still removed cleanly.

6. In `141-plugin-open-line.js`, when a pending `note` scaffold is flushed (leaving
   insert, blur, or switching leaf) and was not pruned, stamp the finished note. A row
   qualifies only if it is nonblank, still classifies as a note, is not a Gmail wire or
   a lone Gmail URL, has no canonical lead, and its parent is the task, a drawer, a
   project section, or a requirement. A note nested under another note is left plain.
7. Also stamp the siblings Bryan added with Enter in the same insert session. Record how
   many lines sit before and after the scaffold when it opens; the new rows are those
   between, at the scaffold's indent. If the surrounding lines changed in the meantime,
   for example from a vault sync, write nothing rather than guess.
8. Pressing `Ctrl+Shift+O` again while still in insert mode finishes the pending note
   first, then plans the next one from the updated text. Pending task scaffolds keep
   today's handling.
9. A note opened with `Ctrl+Shift+O` while the insert session that typed its task with
   `O` is still open counts as creation and stays plain.
10. Use one stamp per flush from `getTaskLogStamp()`. The stamp is its own undo step, so
    one Undo returns the text exactly as typed. Keep the cursor on the same character.
11. Out of scope, and said so in the docs: notes typed with plain Enter outside these
    gestures, pasted text, mobile edits, and direct file edits.

### Tests, docs, deploy

12. Extend `test-task-status-cycler-open-line.cjs` with every rule in steps 6–10,
    including an abandoned scaffold, a drawer typed from the empty bullet, a requirement
    typed from the empty bullet, an Enter run, a changed surrounding line, `^prj`, CRLF,
    and Undo in Vim and non-Vim. Extend the split, naming, and toggle tests for the
    readers. Run `npm run build:check`, `npm test`, and the task-settle undo e2e.
13. Docs: the "Ctrl+Shift+O notes" and "o and O continuation" sections of
    `docs/task-status-cycler.md`, the promote behavior, and the block-ID naming page.
    Link to bob-cli's contract table instead of copying it. Run `npm run docs:check`.
14. Commit as `feat(task-notes): stamp notes added to existing tasks`. Bump versions the
    way recent plugin commits do. Deploy with `bob plugins sync`, and follow the repo's
    rules if it refuses to overwrite another checkout's build.

## Verification (epic)

- `just check` is green in bob-cli and `npm test` is green in bob-plugins.
- The shared fixtures are byte-identical across both repos.
- In a throwaway vault with `BOB_NOW=2026-12-13T15:02:00`:
  - `bob capture 'Ping Alice @foo+bar'` writes `- *2026-12-13 15:02* — Ping Alice`;
  - a draft that creates `^newt` and then adds a note to it writes that note plain;
  - a note holding only `[[mail/dana|✉️ Dana]]` is written plain and still classifies as
    a wire;
  - `bob task split` on the stamped note creates `#task Ping Alice` with the ID
    `ping-alice`.
- In Obsidian, `Ctrl+Shift+O` on an existing task, some text, then Esc leaves one
  stamped note, and one Undo removes only the stamp.
- The live vault is not migrated. The only vault changes are the deployed plugins and
  the notes Bryan adds from then on.
