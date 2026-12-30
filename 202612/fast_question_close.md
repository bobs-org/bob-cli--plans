---
tier: epic
title: Close questions fast, with or without a record
goal: "One key on the Answer Card closes a question without a record. Closing with a
  record feels immediate, and capture offers the same choice.

  "
decisions:
  empty_close:
    ask: May a question close with neither an answer nor a record?
    choices:
      allow:
        One key closes it, and the task keeps a dated line that says there is no record
      need_answer:
        The card asks for a short answer first and cancelling stays the way to drop a
        question
    default: allow
    why: You asked for a faster close, and the task still shows what happened
    answer: allow
  record_rule:
    ask: Add a decision explaining when a question can close without a record?
    default: false
    memory:
      - decisions:questions-can-close-without-a-record
    answer: false
  update_memory:
    ask: If you record the new rule, link it from the old rule as a partial replacement?
    default: true
    memory:
      - decisions:questions-file-before-done
    corrects: No option skips this.
    answer: true
  update_glossary:
    ask: Correct the Question Task definition to include closing without a record?
    default: true
    memory:
      - glossary:question-task
    corrects: The task becomes Done only once the answer is filed
    answer: true
phases:
  - id: fast
    title: Filing reads only what it needs
    depends_on: []
    size: medium
    description:
      "fast: make bob's question form, filing and !note:id preview several times faster,
      with no change to what they write or return."
  - id: decline
    title: Decline a record in bob
    depends_on:
      - fast
    size: medium
    description:
      "decline: add the no-record mark, bob questions decline, the relaxed close rule,
      and note edits that Obsidian can apply itself."
  - id: draft
    title: Decline a record from a capture draft
    depends_on:
      - decline
    size: medium
    description:
      "draft: accept `- record:: no` under !note:id, offer it in completion, and return
      the draft edit that adds it."
  - id: card
    title: Answer Card that paints at once and can decline
    depends_on:
      - decline
    size: medium
    description:
      "card: show the answer immediately, drop the second dry run, add the no-record key
      and publish api.answers v3."
  - id: close
    title: Obsidian writes the note, so the close stops waiting
    depends_on:
      - card
    size: medium
    description:
      "close: apply bob's note edit in the editor, carry a declined record through every
      closing gesture, and time it in real Obsidian."
  - id: mac
    title: Decline a record in Bob Mac Capture
    depends_on:
      - draft
    size: medium
    description:
      "mac: add the no-record button and key to the question previews by applying bob's
      draft edit."
  - id: prove
    title: Roll out, time it on the Mac, and record the rule
    depends_on:
      - close
      - mac
    size: small
    description:
      "prove: check every host, sync the plugins, publish before and after timings,
      finish the guide, and update memory if approved."
proposed_by: bbugyi200.athena.bob-cli-1az--review
proposed_with: codex/gpt-6.3-astra
parent_bead: bob-cli-1az
decided_by: reviewer
decided_via: tui
create_time: 2026-12-30 14:44:40
status: wip
---

- **PROMPT:**
  [prompts/202612/fast_question_close.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/fast_question_close.md)

# Plan: Close questions fast, with or without a record

## What you will notice

**A third choice on the Answer Card.** `Ctrl+D` closes an unfiled question without a
record.

```text
QUESTION · sase_bob
How do I pair the gateway?

Answer                                     🤖 athena.k3 · 19:30
┌─────────────────────────────────────────────────────────────┐
│ Run the pair command.                                       │
└─────────────────────────────────────────────────────────────┘
Root       SASE                                   from the task

esc keep open            ⌃D close, no record   ↵ answer and close
```

The answer stays on the task. Where the record link would be, the line says so:

```markdown
- [x] #task How do I pair the gateway? [type:: QUESTION] ^pair
  - 🅰️ **ANSWER:** _2026-12-22 19:30 · 🤖 athena.k3_ — Run the pair command. · ❓ no
    record
```

- The task keeps your answer and details. Root and title are only for a record.
- `Enter` still files a record. Declining is always your choice, and never the default.
- You can change your mind. `bob questions file` still files a declined question, open
  or Done, and the link replaces the mark.
- The same choice exists in a capture draft (`- record:: no`), in Bob Mac Capture, and
  as `bob questions decline`.

**A close that doesn't make you wait.** The card shows the answer as it opens. The
question is Done a moment after the key.

## Why it is slow today

These are median times in milliseconds for the installed `bob` on athena, measured on a
scratch clone of the live vault (9,992 notes).

| Step                                  | One unrelated change in the note queue | Queue empty |
| ------------------------------------- | -------------------------------------: | ----------: |
| Form (`bob questions file -d`)        |                                    606 |         362 |
| Filing (`bob questions file`)         |                                   1023 |         494 |
| Preview (`bob capture -d '!note:id'`) |                                    986 |         719 |

Only `bob questions list` was timed on the Mac (529–568 ms, about 1.45 times athena).
All Mac close times are estimates.

1. **A pending change triggers a vault-wide search.** Even the unrelated change held
   since December 28 costs time. `bob-cli-1aj` tracks why it is stuck.
2. **A ready, unchanged card calls `bob` three times.** It loads the form, starts a
   second check while you read, then plans again to file. Together those calls would
   take roughly 3 seconds on the Mac before allowing for overlap.
3. **Then Obsidian waits to notice the file `bob` wrote.** It checks every 20 ms for up
   to 5 seconds before it ticks the box.
4. **The answer is hidden until the form arrives**, though the note already holds it.
5. **The form costs too much even alone.** It walks the vault twice, and when a note was
   just saved it also rewrites an 8.7 MB cache, which adds about 25 ms. About half its
   time comes after that and still needs a profile. The first benchmarks, on a vault of
   about 3,200 notes, took about 100 ms.

## How it will work

```text
before  gesture → form → same form again → [Took card] → file, plan again → wait for disk → Done
after   gesture → card with the answer (form loads behind it)
          Enter  → [Took card] → bob writes the record → Obsidian writes the note → Done
          Ctrl+D → bob plans the edit → [Took card] → Obsidian writes the note → Done
```

- **One writer for the open note.** `bob` writes the record, the album and the
  neighbouring records in one guarded write, as today. It returns the change to the
  question's note, and Obsidian makes that change in the editor. Nothing has to be
  noticed on disk.
- **File or decline before Done.** If filing stops after the record is written, the
  question stays open. The next close finds the record by its `Answers [[…]]` link. If
  the answers differ, you choose which to keep.

### Targets

| What                                                        |                   Today |                  Target |
| ----------------------------------------------------------- | ----------------------: | ----------------------: |
| Card open with the answer readable                          |   when the form arrives | 50 ms after the gesture |
| Form, athena p50, one change queued                         |                  606 ms |                  150 ms |
| Filing, athena p50, one change queued                       |                 1023 ms |                  150 ms |
| `Ctrl+D` to Done in real Obsidian, athena p95               |            not possible |                  150 ms |
| `Enter` to Done in real Obsidian, athena p95                | baseline due in `close` |   the filing plus 50 ms |
| Gesture to Done on the Mac, immediate `Enter`, no Took card |    about 3 s (estimate) |  about 0.3 s (estimate) |

All targets are estimates. Measure the first five. Compare the original CLI and plugins
with the new ones on equivalent scratch vaults. Time both gesture to visible Done and
final key to Done. Separate immediate presses, presses after reading and Took closes.
Exclude human pauses. Explain misses and keep every guard.

### Rules for a declined record

- **State.** A question gets a fifth state, `declined`: one answer bullet that ends in
  `· ❓ no record`. The mark is outside the answer digest, like the record link.
- **The choice belongs to that answer.** Repeating it keeps the mark. Replacing it drops
  the mark. Moves and archives carry it, splits leave it on the original, and merges
  follow the existing answer rules.
- **Declined counts as settled, as filed does.** `!note:id`, a counted close, a
  Pomodoro, a group of offers and `bob agents accept` may finish it. Closing it alone in
  Obsidian still opens the card, so you can reconsider.
- **Only you decline.** An agent is refused, as it is for filing.
- **A filed question can't be declined.** Name the record even if only its
  `Answers [[…]]` link survives an interrupted filing.
- **`bob questions check`** skips declined questions. For a phone close with no record,
  it offers filing or declining when available.

> [!decision] empty_close = allow `Ctrl+D` also works when there is no answer. The task
> then gets a bullet with the time and no text, as in
> `- 🅰️ **ANSWER:** *2026-12-30 14:05* · ❓ no record`. Parse the date as a stamp. This
> counts as `declined` but adds no answered count or `ANSWERED` pill. `- record:: no`
> alone in a draft does the same.

> [!decision] empty_close = need_answer Without an answer, `Ctrl+D` moves to the answer
> field and says "Write a short answer, or cancel the question." `bob questions decline`
> and a draft refuse with `answer_missing`, and a bullet without text is never written.

### Decisions this follows

- `decisions:questions-file-before-done`: its order stays, and agents still never file.
  Its claim "No option skips this" ends here, because you asked for the option it
  rejected. Its concern was a second button on every close, so `Enter` stays the
  default.
- `decisions:question-answers-file-under-their-root` keeps the root and read-first
  rules. Bare `!note:id` still files a complete answer unless already settled.
- `decisions:task-block-anatomy`: the mark is part of the managed answer row.
- `decisions:mac-capture-is-a-thin-client` and
  `decisions:capture-sigils-say-where-what-how`: `bob` owns the bullet, and the app
  applies `bob`'s edit.
- `decisions:capture-keystrokes-have-latency-budgets`: the preview budget and the rule
  that caches are patched, never deleted.
- `decisions:closing-a-planned-task-asks-how-long-it-took` and
  `decisions:took-card-opens-while-a-timer-runs` keep Took before any close writes.
- `decisions:question-reports-close-with-their-question` and
  `decisions:closed-after-links-close-the-waiting-task` still close eligible reports and
  hold waiting questions.
- `decisions:q-and-ctrl-bracket-mirror-esc`: `q` keeps meaning "back".
- `decisions:servers-queue-note-writes`: a queued change that touches the question is
  still honoured.
- `decisions:bob-cli-releases-ride-a-daily-train` and
  `decisions:mac-bob-comes-from-ci-builds` govern rollout. Leave versions and the
  changelog alone. Mark contract breaks with `!`.

## Phases

Change `docs/questions.md` first for new behavior. Follow the CLI and docs rules in
memory, regenerate CLI docs and run checks through `sase tool run check`. Benchmark only
on scratch clones. Compare capture lanes before and after. The Mac budgets and 20%
regression gate still apply.

### `fast`: filing reads only what it needs (bob-cli)

Start with a profile of `bob questions file -d` on a clone of the live vault, with one
unrelated change queued and one note just saved. Then remove what the close doesn't
need:

- **Skip queue work only for a proven unrelated change.** For a single locator, check
  the queue streams and resolve it uniquely on disk. Fall back to the full projection if
  a queued change could follow a moved task into this note, touches its path or IDs, or
  is ambiguous. Keep full scans for list and check. Never write projected text.
- **Resolve once per attempt.** Reuse walks and record reads. Report from the successful
  plan where it gives the same result, including new IDs, file lines and queued changes.
  Refresh on retry. Keep `form.roots` in real filing JSON too. The card requires it.
- **Avoid rewriting a warm snapshot cache.** Use the read-only loader when usable. It
  never writes on a miss, so keep an explicit cold-cache fill.
- **Fix what the profile shows** in the half that comes after the snapshot is loaded.

Profile `bob capture -d '!note:id'` too. It shares the filing planner but reads from
disk and checks the final batch separately. Keep locks, read checks and retries.

_Done when:_ tests match full projection for unrelated and same-note changes, moved
tasks, held and queued IDs, including refusals. Compare output and files byte for byte
with the old binary at a fixed time on identical clones. Publish the A/B table in
`docs/develop/capture-performance.md`.

### `decline`: decline a record in bob (bob-cli)

- **Grammar** (`src/native/task_answer/content.rs`): read, write and replace the mark
  beside the record link. An answer that ends in those words when typed is made inert,
  as a typed record link is. Update [the answer](docs/task-anatomy.md#answer).
- **State and close rule.** Treat `declined` as settled in both `unfiled_closes` and
  `draft.rs::unfiled_question`. Otherwise a bare `!note:id` can still file it before the
  final check. Update list, check, `bob agents requests` and `docs/agents.md`.
- **`bob questions decline LOCATOR`** with `-a/--answer`, `-n/--note`, `-e/--expect`,
  `-d/--dry-run` and `-f/--format`. It takes the lock, writes one guarded change to the
  note, and never touches the checkbox. Check for a record both ways without needing a
  valid album schema or root. Keep invalid config refusals. Accept open, Done and
  archived questions. Filing later replaces the mark with the link.
- **Note edits.** `decline` returns `note_edit` with the path, one-based first line and
  before/after lines. Guard the whole task block, including insertions. Obsidian uses
  `decline -d`, which writes nothing.
- **`bob questions file -l/--leave-note`** returns the same edit and writes the other
  files. Keep the original note as a checked read dependency. Return a guard with the
  form so the write can reject a changed root or record under lock. `--expect` checks
  only the answer. Require a saved block ID for this option and let the dry run supply
  an ID edit if needed. Keep normal filing atomic.
- **Repair and rollout.** Offer `decline` for a missing record only when allowed. Add a
  tested `question-decline` probe for both commands in `scripts/dev/bob-host-currency`.

_Done when:_ tests cover each state change, an agent, a cancelled, filed, duplicate and
archived question, stale answers and roots, and text that looks like the mark. Interrupt
a filing before the note edit, then verify decline refuses and filing again adopts the
one record. Target 60 ms p50 for `bob questions decline -d`.

### `draft`: decline a record from a capture draft (bob-cli)

```text
!sase_bob:pair
- record:: no
```

- The bullet closes the question and marks its answer in one write. `answer::` and plain
  bullets still go on the task. `no` is the only value. A filled `root::` or `title::`
  beside it is refused with `invalid_question_answer`, because nothing would use it.
- Offer `record::` and then `no` in completion. Test `record::no` too. Like `std::fs`,
  it is detail text today, so mark the grammar change with `!` if it becomes a field.
- Preview and submit return `question_declined` with the answer and its source. Never
  silently file if declining fails. Reuse the CLI's agent and record checks.
- Offer `decline_edit` on `question_close` or `question_filed` only for one editable
  `!note:id` that can decline. Use `draft_edit`'s UTF-8 ranges, keep answers and
  details, and remove only blank fields. Never discard a filled root or title. Show the
  same option in terminal refusals.
- Raise the grammar revision, update `docs/capture.md` and
  `docs/reference/compatibility.md`, and add a tested draft probe for the Mac rollout.

_Done when:_ the parse, completion, preview, submit, Took and `closed after` tests pass
with the bullet, and the capture lanes pass the 20% gate.

### `card`: the Answer Card (bob-plugins, Bob Ledger Tools)

- **Paint at once.** Accept the caller's task text and line. Show the answer, author and
  details immediately, with a quiet placeholder for the root. Fill untouched fields as
  the form arrives. Preserve typing, focus and drafts even if loading fails.
- **One dry run for an unchanged card.** Reuse a ready form. Recheck edits after a
  pause. Ignore stale replies. Keep `--expect` and check the root and record at filing.
  If the answer or a shown root changes, show the change and ask again. An early `Enter`
  never accepts unseen differences.
- **`Ctrl+D` and its button.** Run `bob questions decline -d` with the answer and
  details even before the form arrives or after it fails. Compare the original answer
  with what was shown before accepting. Hide the muted button for an existing record.
  Ignore held keys.
- **`api.answers` v3.** Only `open({ decline: true })` offers the choice. Preserve v2
  callers and keep the choice available on retry. `finish` can return `noteEdit` for
  either path without writing the task note. Keep drafts until applied. `question()`
  also says `declined`. Update `docs/develop/plugin-apis.md`.
- **Marks.** Draw `❓ no record` in muted text on the answer row, in both views and with
  forced colors. An answer without text gets no pill.

_Done when:_ the card's unit tests and `scripts/obsidian-answer-card-e2e.cjs` pass, with
screenshots in light, dark, forced colors and at 480 px, and the card shows the answer
within 50 ms in real Obsidian. The card also still works with today's cycler and with a
`bob` that has no `decline`, where `Ctrl+D` says to update `bob` and changes nothing.

### `close`: Obsidian writes the note (bob-plugins)

- **Remove the poll.** Use v3 in Task Status Cycler's `fileQuestionAnswer`. Apply
  `noteEdit` in the editor or through `vault.process` for a closed note. Check the task
  identity and lines, including after Took. Stop on divergent panes. Retry once for
  unrelated edits. If still stale, leave the question open. Ask again for a changed
  answer. Never close a different row.
- **Keep a stable link.** If filing needs a block ID, save just the ID Bob supplies
  after the last card and before the record points to it. Recheck uniqueness. Two
  questions with the same title must never adopt each other's records after a crash.
- **Every gesture.** Pass the current task text, line and opt-in from rows, links,
  embeds, counted cycles, Pomodoros, offers and checkbox clicks. In Ledger Tools'
  `agentCardFileAnswer`, also apply and save the edit before `bob agents accept`. Groups
  and relation checks accept settled questions and still refuse the rest.
- **Took.** Keep the order. Cancelling writes nothing. Time both `capture -d` calls for
  the offer and validation, which can plan another filing. Save Done before ledger
  settlement.
- **Undo** takes back the close and link in the editor. Closing again adopts the record.

Before syncing or landing this phase, require all hosts to pass
`scripts/dev/bob-host-currency --probe question-decline --plugin bob-ledger-tools=bob-question-root-v1`.
Wait for compatible builds through `/sase_monitor`. Keep the existing marker, add new
markers to both bundles and update `docs/question-tasks.md`.

_Done when:_ `scripts/obsidian-question-close-e2e.cjs` checks both choices across
gestures, open and closed notes, two panes, an edit during filing and a stop between
record and note. Print the before and after timings on a vault of comparable size.

### `mac`: Bob Mac Capture

- Both question previews offer **No record** only with a usable `decline_edit`. Apply it
  once to the exact draft Bob saw. Recheck the edited draft and submit through Return's
  usual steps, including Took, only if Bob confirms the decline. A stale or malformed
  edit must never submit the original draft.
- `Control-D` does the same on a fresh press with no menu, selection or marked text and
  the caret at line end. Keep existing menu keys and forward delete elsewhere.
- Show the answer and "Closes without a record". Keep the read-first rule for answers
  you didn't type. Update `docs/question-answers.md` and Bob's JSON fixtures.

_Done when:_ the core and panel tests cover both previews, the key's conditions,
VoiceOver labels, one Undo, stale replies and an older `bob`. Run `just portable-check`
and the Mac scratch build when available. Run `Scripts/macos-ci-check` through
`/sase_monitor` before landing and with `--landed` after each push. Both must pass.

### `prove`: roll out, time it, record the rule (bob-cli)

- Run `bob plugins sync`, then check every host with `bob-host-currency`, both probes
  and both new `--plugin` markers.
- Time the form, `decline -d` and the preview on a Mac scratch clone over SSH. Publish
  alongside athena's numbers. Keep estimates separate from measurements.
- Update the guide `docs/guides/ask-a-question.md`: when to skip a record, and the key.

Use `/sase_memory_write` for the approved changes.

> [!decision] record_rule Add `decisions:questions-can-close-without-a-record` with the
> rule, why it changed and what would reopen it.

> [!decision] update_memory If recorded, link the new rule from
> `decisions:questions-file-before-done` and mark the old decision partly superseded.
> Preserve its text and existing successor.

> [!decision] update_glossary Correct `glossary:question-task` to describe both ways to
> settle a question.

_Done when:_ all hosts pass and timings are published. Bryan can open an answered,
unfiled question with no Took prompt, press `Ctrl+Enter` then `Ctrl+D`, and see it Done
with `❓ no record`.

The land agent records `sase bead return bob-cli-1az` before it closes this epic.

## What I decided against

- **Tick the box first, write the record in the background.** It would feel instant, but
  a failed write would leave a Done question without its record.
- **Let Obsidian write the record too.** Filing also changes the album and the
  neighbouring records. `bob` can undo such a write as a whole, and a plugin can't.
- **Keep one `bob` running for each card.** It could save about 100 ms more, at the
  price of a protocol and process lifetimes in three repositories. Worth another look
  only if the targets are missed.
- **Put the mark on the task line.** It would outlive the answer it was about, and it
  would add one more field to a crowded line.
- **Use Cancel for this.** A cancelled question reads as dropped, though this one was
  answered.

## Out of scope

- Closing several unsettled questions at once stays refused.
- Phones still can't run `bob`, so they close without asking, and `bob questions check`
  lists those.
- The stuck queued change itself, which `bob-cli-1aj` tracks.
