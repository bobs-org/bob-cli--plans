---
tier: epic
title: Fix ten verified bug beads, one phase at a time
goal: "Ten confirmed bug beads are fixed in order by one agent at a time. Each fix
  starts from a failing regression test, master CI and the daily release train are green
  again, and every bead is closed with evidence from the fix that resolved it.

  "
decisions:
  direct_cancel_notes:
    ask: Should cancelling a task directly also keep the notes under its Pomodoro link?
    default: false
    why:
      The bead covers the unattended reconcile; the direct prune is documented and spans
      two repos
    answer: false
  gmail_partial_exit:
    ask: How should `bob gmail list -r` exit when only some saved threads fail?
    choices:
      zero: Exits 0 with `ok` true; each failed row carries its own error
      nonzero:
        Exits 1 with `ok` false, as unsafe archive receipts do today; healthy rows still
        print
    default: zero
    why:
      A thread deleted in Gmail is a normal state, and the failed row already reports it
    answer: zero
  uncertain_needle:
    ask: What should bank check show when a charge's stable name is uncertain?
    choices:
      omit_needle:
        Keeps the candidate finding but offers no match text or dismissal rule
      hide: Drops the candidate finding until its name is certain
    default: omit_needle
    why: The charge stays visible, and nothing over-broad can be pasted
    answer: omit_needle
  reading_marks_fallback:
    ask:
      If the known cause of the missing Reading-view tomato proves wrong, what should
      phase 10 do?
    choices:
      stop: Records the findings on the bead and leaves it open
      swap: Works bob-cli-ri instead (Obsidian spawning bob on every note switch)
    default: stop
    why:
      bob-cli-ri still needs its own remedy decision, so it should not start mid-phase
    answer: stop
  close_stale_beads:
    ask:
      Should the land agent also re-check and close beads the audit thinks are already
      fixed?
    default: false
    why: Each closure needs its own proof; a note on each bead is enough to start
    answer: false
phases:
  - id: master-green
    title: Turn master CI green again
    depends_on: []
    size: small
    description:
      "master-green: update three book-birth tests to the titled born `^prj` line so CI
      and the release train pass (bob-cli-x3)."
  - id: reconcile-keeps-notes
    title: Reconcile keeps authored notes under a cancelled task's link
    depends_on:
      - master-green
    size: medium
    description:
      "reconcile-keeps-notes: stop `bob task reconcile` from deleting authored notes and
      prose with a cancelled task's Pomodoro link (bob-cli-v8)."
  - id: rotten-log-bounds
    title: Period briefs read only the Rotten Log, newest entry first
    depends_on:
      - reconcile-keeps-notes
    size: small
    description:
      "rotten-log-bounds: bound the two Rotten Log readers in `bob periods brief` and
      report the newest reason (bob-cli-rx)."
  - id: notebook-header-need
    title: A lone notebook route asks for its note instead of erroring
    depends_on:
      - rotten-log-bounds
    size: medium
    description:
      "notebook-header-need: make `capture-parse` report a pending note for a lone
      `@notebook` header and drop the workaround (bob-cli-ws)."
  - id: list-child-pickers
    title: Pickers open on child lines under task-list items
    depends_on:
      - notebook-header-need
    size: medium
    description:
      "list-child-pickers: give admitted task-list child lines the same completion and
      needs as other child lines (bob-cli-pe)."
  - id: gmail-partial-list
    title: One unreadable thread no longer blanks the Gmail list
    depends_on:
      - list-child-pickers
    size: small
    description:
      "gmail-partial-list: keep healthy rows in `bob gmail list -r` and mark the failed
      ones (bob-cli-ic)."
  - id: log-recall-clock
    title: Log Recall follows Bob's clock and cache rules
    depends_on:
      - gmail-partial-list
    size: medium
    description:
      "log-recall-clock: cache date-free log facts in the shared vault cache and apply
      Bob's day after load (bob-cli-ua)."
  - id: overwrite-source-bytes
    title: Overwrite preserves the Markdown it rendered
    depends_on:
      - log-recall-clock
    size: small
    description:
      "overwrite-source-bytes: prepare assets before the overwrite path plans and stores
      its source bytes (bob-cli-u7)."
  - id: stable-needles
    title: Subscription suggestions match every payment
    depends_on:
      - overwrite-source-bytes
    size: medium
    description:
      "stable-needles: group charges that differ only by a payment code and prove each
      suggested needle (bob-cli-vx)."
  - id: reading-today-marks
    title: Today tomatoes appear in Reading view
    depends_on:
      - stable-needles
    size: medium
    description:
      "reading-today-marks: repaint Today marks after the Tasks plugin replaces rendered
      rows, proven in real Obsidian (bob-cli-qs)."
proposed_by: bbugyi200.athena.research.6i.plan
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-12 10:11:54
status: wip
---

- **PROMPT:**
  [prompts/202612/ten_bug_beads.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/ten_bug_beads.md)

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                                                | Why                                                                               |
| ------------ | ----------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| derives-from | research:202612/task_bead_bug_fix_epic/task_bead_bug_fix_epic__final.md | The report ranked and verified the ten beads that this epic fixes, in this order. |

<!-- sase:links:end -->

# Plan: Fix ten verified bug beads, one phase at a time

## Why

Bryan asked for a ranked list of at most ten task beads that are real bugs, and an epic
that fixes them one after another. The research lead's report verified and ranked the
ten. This plan keeps that list and order. Every phase depends on the one before it, so
only one implementation agent works at a time.

| #   | Phase                    | Bead         | Repo        |
| --- | ------------------------ | ------------ | ----------- |
| 1   | `master-green`           | `bob-cli-x3` | bob-cli     |
| 2   | `reconcile-keeps-notes`  | `bob-cli-v8` | bob-cli     |
| 3   | `rotten-log-bounds`      | `bob-cli-rx` | bob-cli     |
| 4   | `notebook-header-need`   | `bob-cli-ws` | bob-cli     |
| 5   | `list-child-pickers`     | `bob-cli-pe` | bob-cli     |
| 6   | `gmail-partial-list`     | `bob-cli-ic` | bob-cli     |
| 7   | `log-recall-clock`       | `bob-cli-ua` | bob-cli     |
| 8   | `overwrite-source-bytes` | `bob-cli-u7` | bob-cli     |
| 9   | `stable-needles`         | `bob-cli-vx` | bob-cli     |
| 10  | `reading-today-marks`    | `bob-cli-qs` | bob-plugins |

## What checking the code changed

All ten beads were still `ready` and unowned on 2026-12-12 at bob-cli `f28ff13b`. The
Ubuntu CI job on that commit has already failed. Four points differ from the report:

- **Direct cancel deletes notes too.** The report and `bob-cli-v8` both say that
  cancelling from the Task Card keeps authored notes and only reconcile drops them. It
  does not: `prune_daily` (`src/native/task_cancel/prune.rs`) deletes a dedicated link
  bullet with its whole subtree. The `dedicated-bullet-with-children` vector that
  bob-plugins copies pins that behavior. So there is no keep-notes precedent there, and
  "direct cancel and reconcile agree" is a wider change than the bead. The
  `direct_cancel_notes` decision covers it. The real precedent is blocked-link
  consumption in `src/native/task_status_hooks/structure.rs`.
- **The overwrite fix needs more than moving one line.** The overwrite plan hashes the
  early bytes to choose the store path (`PlannedSourceStore::for_bytes`,
  `src/native/highlights_ref/create.rs` ~2235). Moving only the later clone would leave
  the note pointing at a store that was never written.
- **`bob-cli-87` and `bob-cli-d2` do not block phase 8.** Every phase of both epics is
  closed, and the bug is still present at `f28ff13b`.
- **The notebook workaround can simply go.** The parser already has a `notebook_note`
  need, and the route-scope check already expects it.

## Rules for every phase

- Start with `sase bead read <bead> -r "<why>"`. If the bead is closed or another agent
  owns it, record that on your phase bead and do not redo the work.
- Line numbers here are from `f28ff13b` (bob-plugins `27ad994a`) and will drift. Find
  the named function instead.
- Write the failing regression test first and see it fail. Then make the smallest fix.
- bob-cli gate: `just check`. If an earlier phase of this epic broke master, fix that
  first. Name any other unrelated failure on your phase bead.
- Never edit the `Cargo.toml` version or `CHANGELOG.md`
  (decisions:bob-cli-releases-ride-a-daily-train). JSON changes in this epic are
  additive, so no commit needs `!`.
- Read the `docs.md` reference memory before changing `docs/` or CLI help.
- Open bob-plugins and bob-mac-capture only through `/sase_repo`, and read their
  `AGENTS.md`.
- Once the fix is verified, close the task bead with
  `sase bead close <bead> --note "<failing-before and passing-after evidence>"`. Phase
  workers never create beads; put `PROPOSED FOLLOW-UP:` notes on your own phase bead.

## master-green

`e567457e` deliberately changed the born book-project line to
`- [ ] Read [[ref/books/<id>|<Title>]]! #task #prj #ref … ^prj`. Three tests still
expect the old form, which fails CI on both systems and blocks every release:

- `src/native/highlights_ref/tests/book_birth.rs` ~79,
  `missing_books_note_births_a_project_and_is_byte_stable`
- `tests/cli/highlights/book_state.rs` ~186,
  `progress_moves_state_and_the_current_chapter`
- `tests/cli/highlights/scan_integration.rs` ~97,
  `v2_two_births_share_one_parent_and_settle`

Change only the tests, not the product. Assert the titled line, including
`#task #prj #ref`, and make `book_state` close the line that carries `^prj` rather than
matching a bare prefix. Leave the fixtures that hold the old line on purpose; bare-stem
owners are still supported. Also correct the stale "Reading task" row near the top of
`docs/books.md`.

**Done when** the three tests and `just check` pass.

## reconcile-keeps-notes

The cancelled-reference pass in `plan_structural_changes`
(`src/native/task_status_hooks/structure.rs` ~208) deletes the whole list item. Any
child notes, prose, and live sibling links on it go too. It runs unattended, so the loss
is silent. decisions:consumption-keeps-notes-and-recorded-time rejects exactly this.

Apply the rules that blocked-link consumption already uses. They cover every link form
that qualifies today, under open Pomodoros only:

| Bullet                                                | Result                                                         |
| ----------------------------------------------------- | -------------------------------------------------------------- |
| Only cancelled links, and no child list item survives | Removed, as today                                              |
| Only cancelled links, with surviving children         | Each link becomes the task's plain display text; children stay |
| Other text or links on the same line                  | Only the cancelled link goes; the line and its children stay   |

- Decide nested bullets first, so a child that is itself removed does not count as a
  surviving note.
- Reuse `kept_notes_display_text`, with the block ID as the fallback.
- `src/native/task_complete/retirement.rs` shares this planner, so completing a task
  follows the same rules. Test that path too.
- Live links that survive must count toward Next and In Progress again. Closed timed
  rows still stay, and only an entry this pass emptied is removed.
- Add an `action` field to `removed_canceled_references[]` with the names blocked links
  already use.
- This is an intended change to documented behavior. Update the tests that expect
  whole-item deletion (`src/native/task_status_hooks/tests/structure.rs` ~591–810 and
  `tests/cli/task_status_hooks/structure.rs` ~381), `docs/task-status-hooks.md`, the
  reconcile help text, and the comparison in `docs/projects.md` ~1406.

> [!decision] direct_cancel_notes = no Leave `prune_daily`, its vectors, and bob-plugins
> alone. Correct the sentence in `docs/projects.md` (~1458) that says a project cancel
> keeps authored notes. Record a `PROPOSED FOLLOW-UP:` for the direct-cancel and
> deferral prunes.

> [!decision] direct_cancel_notes Also give `prune_daily` the same keep-notes rule for
> its two cancel callers, `src/native/task_cancel/mod.rs` and
> `src/native/project_cancel/cascade.rs`. Leave `src/native/task_merge/plan.rs` as it
> is. Add keep-notes cases to `tests/fixtures/task_cancel/vectors.json` and copy the
> file to bob-plugins byte for byte. There, the planner already supports `keepNotes`;
> pass it, with display text, from the cancel call sites only, not from deferral. Then
> run `npm run build`, `npm test`, `npm run docs:check`, and `bob plugins sync`.

**Done when** notes and prose survive, a bullet with no notes is still removed, dry-run
matches the real run, and a second reconcile changes nothing.

## rotten-log-bounds

In `src/native/periods/brief.rs`, `rotten_entries_as_of` (~2010) and `rotten_log_reason`
(~2158) start reading at `ROTTEN LOG` and never stop at the next log under the same
task. Entries from Work, Schedule, Cancel, or Reopen logs then count as keeps. Both also
report the last entry they see, which is the oldest, because these logs are newest
first.

- Replace both loops with one helper that finds the task's own Rotten Log header through
  the shared child classifier (decisions:task-block-anatomy) and reads only the rows
  beneath it.
- Pick the newest entry by date and time. On a tie, the first in the file wins. For a
  closed period, ignore entries after the period's end.
- Accept minute-stamped and date-only rows
  (decisions:task-log-entries-are-stamped-at-write).
- Change nothing about freshness or decay.

Test newest-first entries, each kind of sibling log after the Rotten Log, a following
task, a note that merely mentions "ROTTEN LOG", and an entry after the period's end.

**Done when** a task with two keeps and a Schedule Log beside them is no longer reported
as kept three times, and the reason shown is the newest one.

## notebook-header-need

`bob capture-parse -f json -- '@python'` reports the error `notebook_holds_no_tasks`
with no needs, although the route is fine and only the note is missing. Bob Mac Capture
shows that error as soon as a notebook is picked. The cause is the empty-list branch in
`src/native/capture_language/notebook.rs` (~3643).

- For a lone header, also with a trailing newline or an empty `- ` bullet, return mode
  `notebook_note`, needs `["notebook_note"]`, the normal notebook route span, the same
  `list` metadata, and no diagnostic.
- Keep the refusal when a checkbox or a task is aimed at a notebook, and for merge, `&`,
  and `*` forms. `bob capture '@python'` must still refuse and write nothing.
- Delete `awaits_first_notebook_note` in `src/native/capture_complete/auto_apply.rs`
  once tests cover a typed route, a menu pick, scope expansion (`@2py`), a trailing
  newline, and a header followed by other items.
- `assert_code` in `src/native/capture_language/tests/notebook.rs` checks the strict
  parser and the editor together. Split it for the two lone-header cases (~392).
- Update `docs/capture.md` ~1022 and `docs/notebooks.md`. Check in bob-mac-capture that
  it already accepts this need. If Swift must change, follow that repo's exact-commit
  macOS CI rule.

Governing: decisions:notebook-routes-write-notes,
decisions:mac-capture-is-a-thin-client.

**Done when** `@python` parses clean with that need and `cargo test route_scope` passes
without the exception.

## list-child-pickers

In `@work` / `- task one` / `  - note &wo`, `capture-complete` returns no context and
`capture-parse` reports no needs, although the finished `&work:wo` is accepted. A list
item's own bullet is its first line, so both orphan checks treat every child as having
no parent:

- `completion_field_at_with` in `src/native/capture_language/completion.rs` (~2599)
- `parent_task_selector_tokens` in `src/native/capture_language/tokens.rs` (~743)

`admitted_authored_lines` in `req_bullets.rs` already shifts list levels correctly. Use
its level for the orphan check and share one helper between the two places. Then find
why the open marker yields a placeholder span but no need, and fix that for list
children as well.

- Cover `&`, `*`, `~`, and `@` on note children, requirement children, and deeper
  requirement chains, with LF and CRLF. Also cover `+`, which the second check controls.
- A real orphan must still get nothing, and finished forms must write the same bytes as
  today.
- decisions:capture-keystrokes-have-latency-budgets applies. Record
  `scripts/dev/bench_capture` before and after for `capture-parse` and
  `capture-complete`. A regression over 20% blocks landing.
- Shell completion (`bob-cli-3j`) and queued references (`bob-cli-w6`) are separate
  work.

**Done when** each marker opens the same picker as it does under an ordinary task, and
the matching need is reported until the marker is complete.

## gmail-partial-list

`report` in `src/native/gmail/list.rs` (~160) stops at the first thread it cannot read,
so one deleted thread hides every other row.

- Handle failures per row: not found, wrong identity, malformed response, timeout, and
  rate limit. After a rate limit, mark the remaining rows the same way rather than
  sending more requests.
- Setup, gog version, and authorization failures still fail the whole command.
- On a failed row, JSON has `new_messages: null` and `remote_error: {kind, message}`.
  Never print a zero for a count that was not read. The table marks the row and adds a
  one-line summary. Use only Bob's fixed error text, never raw gog output.
- If no displayed row could be read, return `ok: false` and exit 1.

> [!decision] gmail_partial_exit = zero When at least one row was read, `ok` is true and
> the exit code is 0.

> [!decision] gmail_partial_exit = nonzero Any failed row sets `ok` to false and exits
> 1, with every row still printed.

Test with the fake gog in `tests/gmail_search_peek.rs`: one healthy and one missing
thread in both formats, all threads missing, and an authorization failure. Update
`docs/reference/json-outputs.md`, and move the `-r` paragraph in `docs/gmail.md` (~723)
from "Link" to "List".

**Done when** the healthy thread prints with its count beside the marked failure.

## log-recall-clock

`src/native/log_history/scan.rs` uses the computer's clock instead of Bob's, ignores
`BOB_NO_CACHE`, and caches Schedule dates already capped at the day of the scan. An
unchanged note therefore stays wrong after midnight. Athena also holds 1,568 old catalog
files.

- Cache date-free facts per note in a new `src/native/vault_cache.rs` namespace. Cap
  legacy Schedule dates and compute ranking after loading, using
  `bob_env::current_datetime()`.
- `bob __complete` must use the read-only loader (`src/native/completion/providers.rs`
  ~124).
- Keystroke callers may still reuse a result for 30 seconds, so `capture-complete` does
  not walk the vault on every key. That snapshot must be tied to Bob's current day and
  must be neither read nor written under `BOB_NO_CACHE=1`. Record `bench_capture` before
  and after (decisions:capture-keystrokes-have-latency-budgets).
- Delete old `catalog-v*-<hash>.json` files in Bob's own `log-history` cache directory,
  by exact name pattern and only when cache writes are admitted. Bound how long any new
  snapshot file is kept.
- Keep reading date-only entries and never rewrite them
  (decisions:task-log-entries-are-stamped-at-write).

Test that moving `BOB_NOW` across midnight changes the result with no note edit, that a
configured timezone wins over the system one, that the bypass touches no cache file, and
that cached and bypassed output match. Update `docs/log-recall.md` and the namespace
table in `docs/develop/vault-cache.md`.

**Done when** those tests pass and the benchmark shows no regression over 20%.

## overwrite-source-bytes

`overwrite_vault_note` in `src/native/highlights_ref/create.rs` (~2761) takes its source
bytes before `note_snapshot::assets::prepare` rewrites the Markdown (~2931). Ordinary
create prepares first. The saved source then differs from what was printed
(decisions:reference-sources-are-preserved-write-once).

- For the projected route, run `prepare` once, before the overwrite is planned. Use the
  prepared Markdown for the planned store path, the stored bytes, and the render, and
  keep the result for staging. `prepare` only reads images into memory, so a dry run
  still writes nothing.
- Leave the plain `-M` route alone, and do not touch existing stores.

Next to `vault_note_same_day_overwrite_plain_markdown` in
`tests/cli/highlights/overwrite_local.rs`, test a note with one image whose file
extension changes during preparation and one missing image. A create and a same-day
overwrite must store the same bytes. The note's `source_markdown` must point at that
file, its hash must match, the dry run must name the same path, and an older store must
be unchanged.

**Done when** that test passes and the existing reuse and collision tests still do.

## stable-needles

`bob bank check` treats `Google Cloud 4l2t4` and `GOOGLE *CLOUD KLCW` as different
merchants and suggests match text containing the payment code, so a pasted record misses
the next charge. The code is in `find_candidates` and `candidate_needle`
(`src/native/bank/check_subscriptions.rs`).

Do not change `merchant_key` (`src/native/bank/identity.rs`); import history depends on
it. Add grouping for candidates only:

- Fold case and punctuation, then compare names with the last word removed.
- Merge such groups only when the shared part has at least two words, the last words all
  differ, at least one of them mixes letters and digits, and the merged charges still
  pass the existing timing and amount checks. A last word made only of letters, such as
  `KLCW`, never justifies a merge by itself.
- Suggest a needle only after proving it with `contains_folded`: the suggested set must
  match every charge in the group and no other outflow in the journal. More than one
  needle is fine; show all of them in the JSON proposal, the create command, and the
  dismissal rule.

> [!decision] uncertain_needle = omit_needle When no needle set passes that proof, print
> the candidate with `match: null` and no rule.

> [!decision] uncertain_needle = hide When no needle set passes that proof, do not
> report the candidate.

Test four monthly Google Cloud charges with different codes in both spellings, two
merchants that share their first two words, two all-letter endings, and today's ordinary
candidates, which must not change. Update the candidate paragraph in `docs/bank.md`
(~1075).

**Done when** the four charges give one suggestion that matches all four, and distinct
merchants never merge.

## reading-today-marks

In bob-plugins, the Tasks plugin replaces each task row after Bob paints its 🍅, and
nothing paints it again. `scripts/obsidian-snooze-marks-e2e.cjs` already fails on this
(`reading-tomato-regression`). First reproduce that failure on the current commit and
confirm that rows keep `data-bob-today-key` after Tasks renders.

- After the Reading postprocessor stamps rows, schedule a short, bounded frame pass that
  re-applies marks to the stamped rows in that section. Follow the queue, retry, and
  teardown pattern in `279-plugin-task-theme-tasks.js`. Do not add a MutationObserver.
- `276-plugin-today-marks-reading.js` is 994 lines and the limit is 1000, so put new
  code in a new fragment and list it in `src/fragments.json`.
- Tasks query results, daily notes, and unmapped rows stay unmarked, as bob-cli
  `docs/today-marks.md` requires. Never match by title. Repainting must not add a second
  mark, and turning marks off must remove them.
- Add a unit test that replaces a stamped row after the first paint.

Run `npm run build`, `npm test`, `npm run docs:check`, and the e2e under `xvfb-run` on
athena, which has Obsidian installed. Do not loosen the e2e check. Then run
`bob plugins sync`. If it refuses, follow that repo's `AGENTS.md` and never pass `-F` on
your own.

> [!decision] reading_marks_fallback = stop If the cause does not hold, add the evidence
> to `bob-cli-qs`, leave it open, and finish the phase.

> [!decision] reading_marks_fallback = swap If the cause does not hold, add the evidence
> to `bob-cli-qs`, leave it open, and fix `bob-cli-ri` here. Refresh catalogs only for
> relevant file changes or while a visible surface needs them, and prove it by counting
> `bob` runs across note switches.

**Done when** `reading-tomato-regression` passes in real Obsidian and the bundle is
deployed.

## Land agent

- Confirm that each bead's regression test is on master and that CI passed on the exact
  final commit on both systems. Confirm the next scheduled release run gets past that
  gate.
- Close any of the ten beads that a phase fixed but left open. Triage every
  `PROPOSED FOLLOW-UP:` through `/sase_new_task`.

> [!decision] close_stale_beads = no Add one note each to `bob-cli-tp` (the Mac fix is
> on master as `b05e8c2f`) and `bob-cli-j7` (the main path now strips `.md`; only small
> leftovers remain), and to the audit's other likely-fixed beads: `pu`, `vh`, `l6`,
> `tf`, `ss`, `rq`, `t0`, `np`, `mv`, `ul`. Each note says what to re-check. Close none
> of them.

> [!decision] close_stale_beads Re-check those same twelve beads against master. Close
> only the ones you prove fixed, with the proof in the closing note, and leave a note on
> the rest.

## Not in this epic

Left for later, in the report's order: `bob-cli-ri`, `bob-cli-wx`, `bob-cli-ut` with
`bob-cli-m9` (these two must be fixed together), then `bob-cli-jp` and `bob-cli-t3`. Two
need their own plan: `bob-cli-wl` (daily notes renamed to a single letter, trigger
unknown) and `bob-cli-cd` (a vault git change that must be coordinated across hosts).
