---
tier: tale
title: The review walk finishes a note before it moves on
goal:
  Inside one review group, `]s` visits every due task in a note before it opens the next
  note, and answering a task never makes the walk skip anything.
size: medium
decisions:
  record_note_grouping:
    ask: Should this add a decision record for grouping the review walk by note?
    default: false
    memory:
      - decisions:review-walk-finishes-each-note
    answer: false
proposed_by: bbugyi200.athena.1mm
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-14 08:23:45
status: wip
---

# The review walk finishes a note before it moves on

## Goal

Complete `^gtd-walk-prefer-same-file` in Bryan's `bob.md`: "GTD review walk should
always prefer tasks in the same file if they are in the same review group (e.g. both
NEXT and need to be refreshed)!"

The work spans this repo and the linked repo `bob-plugins` (open it with `/sase_repo`
and read its `AGENTS.md` first).

## Cause

The `]s` walk follows one sorted queue, built twice from the same contract
(`docs/freshness.md` §4):

- Rust: `queue()` in `src/native/freshness/state.rs`, shown by `bob freshness list`.
- Plugin: `freshnessQueue()` in `plugins/bob-ledger-tools/src/110-freshness-queue.js`,
  which feeds `]s`, the walker footer and `rotten.md`.

In most groups the path is only a late tiebreaker, after due date and creation date.
Lane tasks are nearly all due on the same day, so creation date decides and notes
interleave. On the vault as of 06:30 on 2026-12-14:

| Group   | Rows | Notes | Walk order today                               |
| ------- | ---- | ----- | ---------------------------------------------- |
| PENDING | 13   | 3     | bob → blog draft → bob → sase → blog draft     |
| NEXT    | 11   | 7     | sase and the blog draft are each visited twice |

## The rule

Inside a group, a note's rows walk together.

- **Between notes:** a note takes the place of its most urgent row, using the group's
  existing order. Shortest interval, oldest due and never-stamped rows still pull their
  note forward.
- **Inside a note:** rows keep the group's existing order.
- **Groups:** the order PRE → … → POST does not change, and a note is never carried
  across a group boundary.
- **PRE and POST:** unchanged. Configured stages still come first, then file order.
- **NEW:** unchanged, because it is already in path order.

Every existing order vector (S14, Q1, Q2, L5, R2, RC12, UB14, CS1–CS16) should still
hold. If one fails, fix the code, not the vector.

Sorting notes alphabetically was rejected. It is simpler, but it would undo Q1, the
ROTTEN order Bryan asked for, and the same late-alphabet notes would lose out whenever
the walk stops early.

## The trap: answering must not move a note

`]s` steps from the cursor's index in a freshly rebuilt queue. When a note's most urgent
row is answered, its next row may rank lower, so other notes jump ahead of the cursor
and are skipped. I simulated answering every row of this morning's 61-row queue:

| Ordering                                       | Note switches | Rows left behind                    |
| ---------------------------------------------- | ------------- | ----------------------------------- |
| Today's order                                  | 24            | 0                                   |
| Grouped, places recomputed after each answer   | 15            | 10 at the first wrap, 2 at the next |
| Grouped, each note keeps its first place today | 19            | 0                                   |

So the plugin must remember each note's place for the day. The Rust command has no
cursor and stays stateless.

## Changes

### 1. bob-cli: `src/native/freshness/state.rs`

In `queue()`, after the existing sort and before stage and rank numbering, regroup the
rows: give each `(tier, path)` the index of its first row, then stable-sort by that
index. PRE and POST rows keep their own index. Update the doc comment.

The JSON shape does not change, so the schema stays 16 and the commit needs no `!`.

### 2. bob-plugins: `110-freshness-queue.js`

- Extract the inline comparator into a named function so it can also compare notes.
- After the sort, group by note with the same rule as Rust.
- Add an optional last argument to `freshnessQueue`: a `Map` from tier plus path to the
  sort key of the row that first gave the note its place. Use a stored key when there is
  one, store a key when there is none, and never overwrite one. Without the map, the
  result must match Rust exactly.

Not overwriting also covers arrivals. A new unstamped task captured into a later note
during the walk sorts first inside that note, but does not drag the note's other rows
behind the cursor.

### 3. bob-plugins: `226-plugin-freshness-memo-build.js` and lifecycle

- `freshnessMemoAssemble` is the only production caller of `freshnessQueue`. Pass it a
  map held on the plugin, and start a new map when the date or `configKey` changes.
- Initialize it in `170-plugin-lifecycle.js` and clear it in
  `170-plugin-lifecycle-teardown.js`.
- A plugin reload forgets the places, just as it already forgets the current review
  task.

`freshnessProjectAnswered` only drops and renumbers rows, so it needs no change.
bob-navigation-hotkeys needs no change either. The separate `]w` lane walk already sorts
by path inside each lane.

Run `npm run build`, bump the bob-ledger-tools patch version, and run
`npm run docs:gen`. The API shape is the same, so the freshness namespace stays at 14.

### 4. Tests

Add these vectors to `docs/freshness.md` §10 as "Note grouping (NR1–NR8)", then mirror
them in `state_tests.rs` and `test-ledger-tools-freshness-queue.cjs`, citing the ids.
Today is 2026-10-08.

| Id  | Setup                                                                                                          | Expected order                                      | Runs in |
| --- | -------------------------------------------------------------------------------------------------------------- | --------------------------------------------------- | ------- |
| NR1 | PENDING, all due today: `a.md:9` created 10-01, `b.md:1` 10-02, `a.md:3` 10-03, `c.md:1` 10-03, `b.md:5` 10-04 | a9, a3, b1, b5, c1                                  | both    |
| NR2 | NR1 plus a due NEXT row `a.md:20`                                                                              | NR1, then a20                                       | both    |
| NR3 | ROTTEN: `d.md:1` `[refresh:: 1]`; `c.md:2` and `d.md:5` on 7 days, `c.md:2` due earlier                        | d1, d5, c2                                          | both    |
| NR4 | TICKLER: `a.md:1` returned 10-06, `b.md:1` 10-07, `a.md:4` 10-08; and the same dates as RECURRING rows         | a1, a4, b1                                          | both    |
| NR5 | PRE: `b.md:1` and `a.md:1` in stage 2, `b.md:9` in stage 1                                                     | b9, a1, b1                                          | both    |
| NR6 | NR1, then `a.md:9` is answered, same remembered places                                                         | a3, b1, b5, c1 (a fresh build gives b1, b5, a3, c1) | plugin  |
| NR7 | NR6, then an unstamped `[/]` arrives at `c.md:9`                                                               | a3, b1, b5, c9, c1                                  | plugin  |
| NR8 | NR6, then the date or config changes                                                                           | same as a fresh build                               | plugin  |

Also add:

- One plugin-level test that NR6 and NR8 hold through `freshnessEnsureMemo` and the
  sliced background build, not just the pure function.
- One walk test that drives navigation's real `planReviewJump` over ledger's real
  `freshnessQueue`. Answer every NR1 row from the cursor; each row is visited once, in
  order, with no wrap.

Existing memo tests compare a warm plugin with a cold rebuild. If one fails only because
the warm plugin remembers places, reset the places in that test's cold-rebuild helper.

### 5. Docs

Read the `docs.md` reference memory first.

- `docs/freshness.md` §4: state the rule above the per-tier table, and say the table now
  gives the order inside a note and between notes' leading rows. Add that Obsidian keeps
  each note's place for the day while `bob freshness list` recomputes it on every run.
  Correct the sentence that TICKLER residents are contiguous only for the same `due_on`.
- `docs/freshness.md` §13: add a rollout line with the new ledger version.
- `docs/concepts/freshness-and-the-review-walk.md`: one sentence after the tier table.
- `docs/guides/run-morning-review.md`: in step 2, note that after answers, or after
  tasks change during the day, Obsidian's note order can differ from a fresh
  `bob freshness`.
- bob-plugins `docs/bob-navigation-hotkeys.md` ("Review walk") and
  `docs/bob-ledger-tools.md` ("Freshness, review, and readiness"): one sentence each.

> [!decision] record_note_grouping Off by default: `docs/freshness.md` carries the rule,
> and no memory note becomes false. Through `/sase_memory_write`, add the strand
> `sase/memory/decisions/review-walk-finishes-each-note.md`: the rule, the remembered
> place, the two rejected orders (alphabetical notes, places recomputed after each
> answer), and the cost below. Link it to `decisions:review-walk-is-tiered`. Run
> `sase memory init`, then `just docs-gen`.

## Governing decisions

- `decisions:review-walk-is-tiered` and `decisions:recurring-occurrences-walk-when-due`:
  the tier order, and one contract mirrored in Rust and JavaScript. Both are kept.
- `decisions:answering-advances-the-walk`: an answer moves once to the next remaining
  row. The remembered places keep that true.
- `decisions:task-move-never-advances-the-walk` and
  `decisions:successor-jump-parks-the-walk`: a parked walk resumes at the row's
  neighbour. Unchanged.

## Accepted costs

- A less urgent row can walk before a more urgent one in another note, for example a
  7-day ROTTEN row before another note's 1-day row. That is what "always prefer the same
  file" asks for.
- Starting by hand in the middle of a note still walks downward from there. The rows
  above come back on the wrap, as today.

## Verification

- bob-cli: `just check` and `just docs-check`.
- bob-plugins: `npm ci` if needed, then `npm test`, `npm run validate` and
  `npm run docs:check`.
- Run the new `bob` build's `freshness list -f json` on the live vault (read-only). In
  every group except PRE and POST, each note must form one unbroken run.
- Deploy with `bob plugins sync`, following the repo's rule if it refuses an overwrite.

Commit both repos as `fix(freshness): …`. Do not edit the vault: Bryan closes the task
after trying the walk.
