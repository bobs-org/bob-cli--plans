---
tier: tale
title: Make every due keep ask for its Rotten Log reason
goal:
  On a single eligible due task, Alt+F or Ctrl+Alt+F asks for a Rotten Log reason or
  opens the decay card even when a previous answer moved the task.
size: small
decisions:
  first_keep:
    ask:
      Should the first due keep of a WIP or Next task with no valid stamp ask why and
      count toward decay?
    choices:
      count: Prompt, log and use one allowed keep, even for a task created today
      quiet:
        Stamp without counting on that first keep and fix only the moved-row failure
    default: count
    why:
      The walk already marks these tasks due. They account for 32 of 40 silent keeps
      outside NEW.
    answer: count
proposed_by: bbugyi200.athena.bob-cli-17o--review
proposed_with: codex/gpt-6.3-astra
bead: bob-cli-17o
decided_by: reviewer
decided_via: tui
create_time: 2026-12-26 06:59:11
status: wip
---

- **BEAD:**
  [bob-cli-17o](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-17o/README.md)

# Make every due keep ask for its Rotten Log reason

Bead: `bob-cli-17o`. Code lives in the linked repo `bob-plugins`; the contract doc lives
in `bob-cli`.

## Can we fix this, and should we?

Yes to both. `Alt+F` / `Ctrl+Alt+F` sometimes stamps a due task silently: no reason
prompt, no `[keeps::]` increment, no Rotten Log entry, and no decay card. There are two
separate causes. Both are small, and both were reproduced through the real gesture
handler.

Every recorded review keep since 2026-12-04, checked against the vault's git history:

| Row at the time of the keep                  | Asked and logged | Silent |
| -------------------------------------------- | ---------------- | ------ |
| WIP or Next, never stamped before            | 0                | **32** |
| Any rung, stamped on an earlier day          | 189              | **8**  |
| NEW (Ready, never stamped) — quiet by design | 0                | 2      |

### Cause 1 (the reported case): a keep right after another answer in the same note

`matchFreshStampExactEntry` in bob-navigation-hotkeys requires the queue row's line
number to equal the editor's line. The queue comes from the Tasks cache, which lags a
write. When the previous answer in that note moved lines (a new Rotten Log entry, or a
block moved by a decay step), the next row's cached line number is wrong, the match
fails, and the gesture falls through to the quiet stamp.

Bryan's screenshot shows `sase.md#^only-xlarge-epics`. It was at its limit
(`[keeps:: 2]`), so the 06:15:21 press on 2026-12-26 should have opened the decay card.
The row before it in the walk was `^release-next-version`, whose decay step moved a
12-line block from below it to above it. The vault sync at 06:15:14 still shows that
block in its old place, so the step landed at most 7 seconds before the press and the
cached line was wrong. The task was stamped instead, with no prompt and no card. This
code path also adds "early · not counted" to the notice, which is untrue here.

All 8 silent keeps in the second row of the table came within about 15 seconds of a
write that moved lines in the same note.

The walk already finds moved rows. `resolveReviewQueueLine` checks a block ID when
present and can find a unique exact line without one. The Alt+N rule in
`decisions:alt-n-answers-from-due-rows` also uses note and exact text. Keep counting
still requires the full text, even for tasks with IDs.

### Cause 2 (found while checking): a WIP or Next task with no `[fresh::]` never counts

`freshnessKeepLine` in bob-ledger-tools counts a keep only when the line already has a
`[fresh::]` date before today. That guard was written when only Ready tasks counted,
where "no stamp" means NEW. The decay ladder later added WIP and Next, but the guard
stayed. A task captured straight into Next, or moved to WIP when an agent picks it up,
has no stamp, so its first due keep is always silent.

Example: `bob.md#^better-review-status` was `[/]` with no `[fresh::]`, walked in
PENDING, and was stamped at 06:07 on 2026-12-26 with no prompt.

## Governing decisions

- `decisions:task-decay-is-one-ladder` — each rung allows N due keeps, then the card
  asks. This supersedes the older Ready-only rule. Early and Today-linked keeps stay
  quiet.
- `decisions:review-walk-is-tiered`, `decisions:gmail-tasks-walk-in-their-own-group` and
  `decisions:review-walks-in-its-own-group` — lane rows can be due without being NEW.
  GMAIL and REVIEW answers still follow the base tier.
- `decisions:unblocked-tasks-resurface-as-ticklers` — an unblock tickler preserves the
  streak.
- `decisions:answering-advances-the-walk` — Alt+F stays. Ctrl+Alt+F advances once after
  a committed keep, Step or Stay on a landing.
- `decisions:rotten-keeps-are-logged` — every counted keep prompts and writes one entry
  in the same write as the stamp. Unchanged.
- `decisions:rotten-keeps-use-priority-decay` — one increment helper, at most one count
  per review, and nothing decays without an explicit answer. Unchanged.
- `decisions:decay-decisions-are-available-immediately` — an at-limit due keep opens the
  card and writes nothing. Unchanged.
- `decisions:fresh-confirms-at-birth` — plain capture stays unstamped. This is why the
  fix is in the keep helper and not in capture.
- `decisions:bob-cli-releases-ride-a-daily-train` — no `Cargo.toml` or `CHANGELOG.md`
  edits.

No glossary term or decision record becomes false, so this plan edits no memory.

## Changes in `bob-plugins`

Open the repo with `/sase_repo`, read its `AGENTS.md`, and run `npm ci` before testing.
Edit `src/` fragments only, then run `npm run build`.

1. **Match a due row by note and exact text.** In
   `plugins/bob-navigation-hotkeys/src/480-review-jump-and-nav-api.js`, change the
   candidate filter in `matchFreshStampExactEntry`. Collect rows with the same path and
   exactly the same source line text. Prefer matches on the editor's line as today. If
   none are there, require exactly one matching queue row **and** verify it against the
   live note. One cached row can otherwise authorize two identical lines in a counted
   batch because `deduplicateFreshStampTargets` deduplicates by path and line.

   For that fallback only, require `resolveReviewQueueLine(content, entry)` to succeed
   at the target's zero-based line. This rejects a copy when the original is still
   present, including when it is outside the selection. Keep zero matches `missing`,
   multiple candidates `ambiguous`, and unresolved matches uncounted with no card. Keep
   the lane and `reviewEntryAnswerTier` checks. Never authorize by nearest line, block
   ID alone or the looser `matchFreshStampRefs` used for walk bookkeeping.

   Pass the source snapshot at all four calls in the navigation plugin's `src/`. Use
   `content` in `520-plugin-lane-links-and-review.js` (single and counted),
   `group.content` in `532-plugin-freshness-link-refresh.js`, and `liveContent` for
   revalidation and `content` for reopen in `530-plugin-freshness-refresh-and-decay.js`.
   Without a snapshot only the original same-line match can authorize. Keep the queue
   entry and key intact. Replace the old eligibility comment and keep the 997-line
   fragment within its 1,000-line limit.

   History, prompt subjects, card context and writes use the live target line. Keep the
   guard against a change to that line or its child block while the card is open.
   `reopenFreshnessDecayCard` reads whatever now occupies `cardCtx.line`. If it differs
   from `cardCtx.rawLine`, do not let the new fallback reopen on a different task.

2. **Count the first keep of an unstamped WIP or Next task.** In
   `plugins/bob-ledger-tools/src/080-freshness-placement.js`, change the `priorValid`
   guard in `freshnessKeepLine`:
   - with a readable stamp, keep the rule that it must be before today;
   - with no readable stamp (`read.fresh === null`), allow the count only when the
     status is `/` or `*`. This follows §4's lane due rule, including when the only
     stamps are malformed or future-dated. A valid stamp for today still wins.

   An unstamped Ready task (NEW) stays uncounted. A same-day repeat stays uncounted
   because the first keep writes today's stamp. The gesture predicts counting by a dry
   run of this helper, so the prompt, the entry, and the increment all follow with no
   other change. Update the function's comment.

   > [!decision] first_keep = quiet Keep the existing ledger helper, its API docs and
   > tests, and the mixed Task Link test unchanged. In the navigation and bob-cli docs
   > below, describe the quiet first stamp instead of the first-keep increment. Only
   > Navigation Hotkeys needs a version bump and sync.

3. **Versions.** Patch-bump both plugin manifests from whatever is current on `master`,
   and regenerate the docs inventory. The freshness API version does not change: the two
   fixes work independently, so a mixed old/new pair is safe. If only one plugin
   changes, bump only that one.

### Tests

Four tests in `scripts/test-navigation-keep-counting.cjs` encode the old rules. A
prototype of both changes broke only these among the 72 freshness, keep, decay, and
review test files that run without `npm ci`:

- "exact eligibility refuses every stale-cache shape": supply live note content for the
  moved row. Keep the refusals for edited text (even with the same block ID), wrong
  path, missing row and duplicate queue entries at the same position.
- "stale queue match stamps uncounted and never inflates": now counts exactly once and
  logs.
- "single Alt+F preserves NEW, lane, and early tasks without counting": the "pending
  lane" row was quiet only because its fixture line number was wrong. Use a real `[/]`
  line at the matching position with no due tier.
- "counted Task Link sessions route Pending, counted, and Next answers to separate
  logs": the unstamped `[/]` target now counts, so the prompt lists 3 targets and it
  logs `kept 1× in WIP`.

Add tests for:

- Two identical queue rows at different lines allow the unique same-line hit only. With
  one cached row and two identical live tasks, the copy at a different line cannot count
  or open a card. Test the copy alone and a batch containing both. With neither line at
  the cached position, neither counts. A repeated Task Link to a uniquely moved target
  still counts and logs once, and an at-limit linked target still skips.
- With `first_keep = count`, cover `freshnessKeepLine` in
  `scripts/test-ledger-tools-freshness-keeps.cjs`. Unstamped `[/]` and `[*]` lines with
  `counted: true` write `[keeps:: 1]`. The same lines with `counted: false` and
  unstamped `[ ]` do not. Pin the malformed-only and future-only cases too. A second
  same-day call changes nothing.
- Cause 2 through the gesture with `first_keep = count`. A due, unstamped `[/]` or `[*]`
  row prompts and writes `kept 1× in WIP` or `kept 1× in Next` for both `Alt+F` and
  `Ctrl+Alt+F`. Observe the prompt before supplying a reason. Esc leaves the note and
  walk untouched.
- The real sequence for cause 1: two due rows in one note with a queue that keeps
  returning the pre-write line numbers. Keeping the first inserts log lines; keeping the
  second must still prompt, count, and log.
- The reported case in `scripts/test-navigation-decision-card-handlers.cjs`. Use the
  card-capable harness and `refreshTaskFreshness` with `advance: true` on a shifted
  `[*]` row like `sase.md#^only-xlarge-epics`, with a prior-day stamp, `[keeps:: 2]`,
  Next limit 2, `decide: true` and two previous log entries. Put a different line at the
  cached position. Assert the Next card opens with that history, with no stamp, reason
  prompt or advance. Submit Step and Stay separately through
  `applyFreshnessDecayCardChoice`, both with the old queue and with the queue caught up
  before submit. Each changes only the intended task, clears the streak, adds one
  corresponding entry and advances once. With the queue still stale, editing the child
  log must refuse the write and reopen for a fresh choice. Moving another at-limit task
  into the card's position must neither apply the choice nor open a card for that
  neighbour.
- An unstamped `[*]` row linked under today's open Pomodoro stays quiet. Exercise
  `isToday` returning true even with a matching below-limit queue row.

### Plugin docs

- `docs/develop/plugin-apis.md`: for `first_keep = count`, state the WIP/Next exception
  to the `keepLine` prior-stamp rule, including how unreadable dates are handled.
- `docs/bob-navigation-hotkeys.md`: in the `Alt+F` section, explain the chosen first
  keep behavior and how a uniquely matched row still asks after a previous answer moved
  it in the same note.

## Changes in `bob-cli` (docs only)

Read `sase/memory/docs.md` through `/sase_memory_read` first. No Rust changes: Rust
reads and clears `keeps` but has no increment path, and it already marks these rows as
due.

- `docs/freshness.md` §2a: document same-line preference and the unique queue and live
  note checks for a moved row, always requiring path and exact text. State the guard on
  `keepLine`. In the event table, distinguish NEW (unstamped Ready) from the chosen
  first-keep behavior for due WIP and Next rows.
- `docs/freshness.md` §10a: add K14 (a uniquely moved row still counts once) and, for
  `first_keep = count`, K15 (an unstamped `[/]` or `[*]` counted keep writes
  `[keeps:: 1]`, an unstamped `[ ]` does not). Update the heading range and qualify the
  claim that every vector is in `vectors.json`. These new cases live only in the
  JavaScript tests, like the other increment cases.
- `docs/freshness.md` §13: add a dated rollout line with the shipped plugin versions.
- `docs/concepts/freshness-and-the-review-walk.md`: the three paragraphs on keeps still
  describe the rules before the decay ladder (only Ready rows ask, a blank Next answer
  writes nothing, WIP asks for a Work Log summary). Correct them to the current
  behavior.

## Behavior to expect

- With `first_keep = count`, a WIP or Next task captured earlier the same day also asks
  when it comes up for ordinary lane review. That uses one allowed keep on its rung.
- Past silent stamps are not repaired. The contract has no backfill, so those tasks
  start counting at their next due keep.
- NEW, early, same-day, Today-linked, project (`^prj`), recurring, checklist, and
  unblocked rows stay quiet, as today.

## Verification

1. In `bob-plugins`: `npm test`, `npm run validate`, and `npm run docs:check`. Set
   `BOB_CLI_DIR` for the docs check to the root of the edited `bob-cli` checkout so it
   checks the two sets of changes together.
2. In `bob-cli`: `sase tool run check`.
3. Run `bob plugins sync` and confirm each changed plugin reports its new version as
   synced. If sync refuses an overwrite, follow the repo's `AGENTS.md`; never pass `-F`.
4. Never edit vault files.

Then record the bead's return with the landed commit, before closing it:

- `sase bead return bob-cli-17o -o done -s '<summary>' -v '<check>' -e <commit SHA>`
- Check for Bryan: after Obsidian reloads the plugins, press `Ctrl+Alt+F` on two due
  tasks in a row in one note, one of them at its keep limit. Each press asks for a
  reason or opens the decay card.
- `sase bead close bob-cli-17o --note "<what was verified>"`
