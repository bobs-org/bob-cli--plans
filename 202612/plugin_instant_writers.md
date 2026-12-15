---
tier: epic
title: Plugin writers stamp witnessed births and closes
goal: Every bob-plugins gesture that births a task or closes one writes the gesture's
  own minute as `[created_at::]` or `[closed_at::]` beside Tasks' unchanged date,
  through the bob-ledger-tools `taskInstants` placer, so the date marks show `+ 19:15`
  / `✓ 19:42` / `⊘ 08:03`; every reopen strips `closed_at`; recurring lines, other-day
  writes, and reconstructions stay date-only; then deploy with `bob plugins sync`.
parent_bead: bob-cli-y6.11
decisions:
  reversal_minute:
    ask: Should the project-to-task reversal stay date-only instead of stamping the
      reversal minute as the task's birth?
    choices:
      date_only: No companion; the witness table moves the reversal to reconstructions
      gesture_clock: Stamp the reversal minute; the mark shows the reversal time as
        the birth
    default: date_only
    why: Reversal copies `created` from frontmatter, so Bob never witnessed the birth
    answer: date_only
phases:
- id: plugin-birth-writers
  title: Plugin births write created_at
  size: medium
  depends_on: []
  description: 'plugin-birth-writers: add the shared instant-writer twin and the `api.taskInstants`
    accessors in the cycler and nav, then write `created_at` from one clock sample
    at the `O` open line, promote, the `#task` snippet, Task Split, and project seed
    (child bullets and req seeds), with the reversal per `reversal_minute`; tests,
    docs, build, deploy.'
- id: plugin-local-close-writers
  title: Local close writers write and strip closed_at
  size: medium
  depends_on:
  - plugin-birth-writers
  description: 'plugin-local-close-writers: give the close-field twin its `minute`
    (strip `closed_at` on every set and clear, place it through the injected placer),
    then thread one clock through the cycler local fallback, transcluded closes, `completeTaskLineText`,
    offer close, relation complete, and the nav cancel batch and its callers; tests,
    docs, build, deploy.'
- id: plugin-tasks-command-closes
  title: Tasks-command closes gain closed_at
  size: medium
  depends_on:
  - plugin-local-close-writers
  description: 'plugin-tasks-command-closes: after a Bob gesture runs a Tasks set-status
    command, add `closed_at` to the one closed occurrence (never a spawned recurrence),
    strip it on reopen, keep the close verify/settle/finalize chain intact, finish
    the docs and live checks, and deploy.'
proposed_by: bbugyi200.athena.bob-cli-y6.11
proposed_with: claude/opus
decided_by: auto
create_time: 2026-12-15 00:53:28
status: done
bead_id: bob-cli-y6.11.1
---

- **PROMPT:** [prompts/202612/plugin_instant_writers.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/plugin_instant_writers.md)
- **PARENT:** [202612/task_birth_close_minutes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_birth_close_minutes.md)
- **BEAD:** [bob-cli-y6.11.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-y6/bob-cli-y6.11.1.md)

# Plugin writers stamp witnessed births and closes

This child epic implements phase `js-instant-writers` (bead `bob-cli-y6.11`) of the epic
"Task birth and close minutes" (bead `bob-cli-y6`,
`plan:202612/task_birth_close_minutes.md`). Read the parent plan's §2–§4 with
`sase artifact read plan:202612/task_birth_close_minutes.md "<why>"`, and read bob-cli
`docs/task-instants.md` (the storage, placement, validity, and witness contract) before
you start. The parent's DECISIONS are final: `value_shape = datetime`,
`close_keys = one_key`, `note_gate_grace = strict`. This epic edits no memory note.

## Governing decisions

- `decisions:task-log-entries-are-stamped-at-write`: one clock sample per gesture,
  shared by the date field, the companion, and any log stamp the gesture writes. Field
  dates stay dates. No backfill: nothing ever adds a minute to an existing line.
- `decisions:task-block-anatomy` and `decisions:task-reqs-are-met-with-their-task`:
  companions go on `#task` lines only, never on reqs, drawers, link rows, logs, or
  notes.
- `decisions:project-cancel-takes-its-work`: the project-cancel cascade and restore are
  bob-cli's (plugins delegate through `api.projectLifecycle`), so no plugin writes or
  strips a companion for them; Rust phase `bob-cli-y6.10` owns that.
- `decisions:task-decay-is-one-ladder`: a decay Drop's Rotten and Cancel logs share one
  stamp, and its `closed_at` is that same stamp.
- `decisions:bob-cli-releases-ride-a-daily-train`: bob-cli changes here are docs only.
  Never edit `Cargo.toml` versions or `CHANGELOG.md`; no commit needs `!`.
- `decisions:decision-rules-are-read-at-planning-time`: cite these records in commits
  where relevant.

## Baseline (verified at bob-plugins `c6915da7`, bob-cli `8e9839b5`)

Open bob-plugins with `/sase_repo` and read its `AGENTS.md`. Edit `src/` fragments, run
`npm run build`, and never hand-edit a generated `main.js`. Each hand-edited fragment
stays at or below 1000 lines, and the manifest order in `src/fragments.json` is the
concatenation order. Many fragments you touch are near the cap (cycler `160` 990, `180`
959, `190` 991, `089i` 995; nav `510` 993, `540` 998, `550` 998, `653` 983,
`700-exports` 999), so new logic goes in new fragments (new cycler mixins register in
`200-install-methods.js`; nav exports go in a new `7xx-*-exports.js`).

- **Placer.** bob-ledger-tools `src/081-task-instants.js` publishes `api.taskInstants`
  (namespace `version: 1`: `resolve(line)`, `parseMinute(v)`, `place(line, key, minute)`
  → `{line, changed, refused}`, `remove(line, key)`; every member is synchronous and
  never throws). `place` removes every same-key field, re-emits the trailing run in
  canonical order, and refuses (returning the input) when the resolver would reject the
  key, so it already refuses `created_at` on `[repeat::]` lines, `closed_at` on open
  lines, a partner-date mismatch, a missing partner, and a line with no Tasks suffix.
  Probes at this baseline: `- [ ] #task Call [created::2026-12-15] ^dentist` +
  `created_at`/`…T09:30` →
  `- [ ] #task Call [created_at:: 2026-12-15T09:30] [created::2026-12-15] ^dentist`;
  `- [x] #task Call [created::2026-12-14]  [completion:: 2026-12-15] ^dentist` +
  `closed_at` →
  `… Call [closed_at:: 2026-12-15T09:31] [created::2026-12-14]  [completion:: 2026-12-15] ^dentist`;
  a recurring closed line accepts `closed_at`; `place` collapses the double space in
  `#task  [created::D]`, so fixed templates must not route through it (see `O`).
- **Accessor pattern.** The cycler reaches ledger-tools with `getFreshnessStampLine()`
  (`task-status-cycler/src/190-plugin-targets.js:523`), nav with its twin in
  `bob-navigation-hotkeys/src/510-plugin-link-commit-and-lane.js:454`. A missing plugin
  or API returns null, and the caller writes without the stamp.
- **Clock.** Plugins read the Obsidian host's local clock: cycler `formatLocalDate`
  (`010-core.js:120`), `getCreatedDateString` / `getCompletionDateString`
  (`190-plugin-targets.js:687-692`), and the overridable `getTaskLogStamp()` (`:704`,
  `YYYY-MM-DD HH:MM`); nav `formatTaskLogStamp` / `isTaskLogStamp`
  (`220-property-targets.js:562-577`); ledger-tools `formatLocalDate`
  (`020-time-and-pomodoro.js:202`). The companion uses the same host clock as the date
  it partners, so the two always agree on the day.
- **Close twin.** `task-status-cycler/src/022-task-close-fields-twin.js` (owner) is
  copied byte for byte to `bob-navigation-hotkeys/src/016-task-close-fields-twin.js`
  (checked by `scripts/test-task-close-fields-twin.cjs`; JS-only bytes pinned in
  `plugins/task-status-cycler/scripts/fixtures/task_close_fields/vectors.json`).
  `taskCloseSet(line, status, date, minute = null, {placement})` and
  `taskCloseClear(line, statuses)`; `minute` is reserved and every caller passes null.
- **Bundle budgets.** `scripts/plugin-bundle-budgets.json` ceilings: ledger-tools
  10,720,025 of 10,729,874 bytes (about 9.8 KB headroom; only the snippet change goes
  there, so keep it tiny), cycler 1,701,243 of 1,758,654, nav 5,848,621 of 6,007,435.
  Never raise a ceiling; if one would be exceeded, stop and record a
  `PROPOSED FOLLOW-UP:`.
- **Shared vectors.** bob-cli owns
  `tests/fixtures/{task_split,task_cancel,offer_close,relation_complete,mail_close,req_close,project_cancel}`;
  bob-plugins copies each byte for byte. Rust phases `bob-cli-y6.9` (births) and
  `bob-cli-y6.10` (closes) run concurrently and may change these fixtures.

## Shared rules (every phase)

- **The witness rule.** Write a companion only when the gesture itself writes the
  partner date, the minute comes from the same clock sample as that date, the minute's
  date equals the partner date, the line is not recurring (except `closed_at` after a
  Tasks spawn, phase 3), and the resolver accepts the result. Anything else writes the
  date alone, byte-identical to today. Never invent a minute, never add one to an
  existing date the gesture did not write, never touch a line the gesture did not write.
- **One placer.** Every companion that is not part of a fixed template goes through
  `api.taskInstants.place` (or `remove`), reached through the accessor; with
  ledger-tools missing, older than namespace v1, or refusing, write date-only. A fixed
  template (the `O` line, the `#task` snippet) may emit `[created_at:: M] [created::D]`
  literally because that order is canonical by construction, but a test must prove each
  template resolves valid through the ledger-tools `taskInstants`.
- **Pure stays pure.** Pure planners take the minute and placer as optional inputs and
  never read a clock or the app; plugin methods sample the clock and resolve the API.
  Without those inputs every pure function returns today's bytes, so every existing test
  and shared vector passes untouched.
- **Shared fixtures are bob-cli's.** Before changing a writer that runs a shared
  fixture, diff bob-cli master's fixture against the bob-plugins copy and check
  `git log -- tests/fixtures/<name> src/native/<module>` for `bob-cli-y6.9` /
  `bob-cli-y6.10` changes. If the Rust side changed a fixture, copy it byte for byte and
  make the JS match: run that vector test with the ledger-tools placer injected, and use
  the Rust input field name for any minute input. If not, leave the fixture alone and
  pin the minute behavior in JS-only tests. Never edit a shared fixture only in
  bob-plugins. If the two sides disagree on a rule, follow `docs/task-instants.md` and
  record a `PROPOSED FOLLOW-UP:`.
- **Tests wire the real placer.** New tests inject the ledger-tools helpers
  (`createTaskInstantsApi()` from `scripts/ledger-tools-harness.cjs`) as
  `app.plugins.plugins["bob-ledger-tools"].api.taskInstants`, and assert every written
  line through `taskInstants`. Each writer gets: same-day write (companion valid), API
  missing (byte-identical legacy line), other-day or backdated date (date-only),
  recurring line (no `created_at`), existing date kept (no companion), and the caret or
  cursor position unchanged.
- **Docs move with code.** Each phase appends its writers to bob-cli
  `docs/task-instants.md` §Rollout ("Writers that emit companions"), updates any byte
  example it changes (bob-cli `docs/`, bob-plugins `docs/`), and runs `just docs-check`
  (bob-cli) and `npm run docs:check` (bob-plugins).
- **Gates per phase.** In bob-plugins: `npm run build`, `npm test` (build check, docs
  inventory, unit, perf, bundle budgets), `npm run docs:check`. In bob-cli:
  `just docs-check`. Then `bob plugins sync`, following the bob-plugins `AGENTS.md`
  rules if it refuses. Phase workers never create beads; record `PROPOSED FOLLOW-UP:`
  notes on your own phase bead.

### Plugin births write created_at

Phase `plugin-birth-writers`. Repos: bob-plugins, bob-cli (docs).

1. **Instant-writer twin.** Add a pure, byte-identical twin owned by the cycler
   (`task-status-cycler/src/023-task-instant-writers-twin.js`, copied to nav as
   `bob-navigation-hotkeys/src/017-task-instant-writers-twin.js`, checked by a new cmp
   test like `test-task-close-fields-twin.cjs`): `taskInstantMinute(date)` (local
   `YYYY-MM-DDTHH:MM` from one `Date`), `taskInstantMinuteFromStamp(stamp, date)` (a
   valid `YYYY-MM-DD HH:MM` log stamp whose day equals `date` → its minute, else null),
   `taskInstantWitness(minute, partnerDate)` (the minute iff strict and same day), and
   `taskInstantPlace(api, line, key, minute)` (calls `api.place`, returns the input on a
   missing API or a refusal). Add `getTaskInstantsApi()` to the cycler
   (`190-plugin-targets.js` is at the cap, so put it in a new mixin) and to nav,
   mirroring `getFreshnessStampLine()` and requiring `taskInstants.version >= 1` with
   function members. Add an overridable cycler `getWitnessClock()` returning
   `{date, minute}` from one `new Date()`, the clock tests inject like
   `getTaskLogStamp()`.
2. **`O` open line** (`199b-open-line-plan.js`, `141-plugin-open-line.js:307`).
   `formatOpenLineTaskLine(indent, today, minute)` emits
   `{indent}- [ ] #task  [created_at:: M] [created::D]` when `taskInstantWitness(M, D)`,
   else today's bytes; `planOpenLine(contents, line, dir, today, minute)` threads it to
   both task branches (`openLineNewTaskPlan`, the nested-task branch). The plugin
   samples `getWitnessClock()` once. The caret stays after `#task ` (two spaces kept),
   so typed text lands left of the companion. Update `docs/task-status-cycler.md:488`.
3. **Promote** (`030-task-toggles.js` `getPromoteLineToObsidianTaskRewrite`, callers
   `getObsidianTaskToggle`, `050-picker-and-links.js:450`,
   `055-obsidian-task-toggle-ranges.js:72`, `180-plugin-editor-edits.js:561`). Thread an
   optional `{minute, resolve}`. Only when the rewrite inserts `[created::D]` itself,
   insert ` [created_at:: M] [created::D]` as the same single edit, then keep it only if
   `resolve(nextLine).created.minute === M`; otherwise fall back to the date-only edit.
   A kept strict date or a normalized `…THH:MM` value gets no companion: the gesture did
   not write that date's birth.
4. **`#task` snippet** (bob-ledger-tools `030-snippets.js`). `computeSnippetExpansion`
   emits `#task  [created_at:: M] [created::D]` from its one `now` (cursor offset
   unchanged), and `findExpansion` keeps it only when `taskInstants` on the resulting
   line reports `created.minute === M`, else the date-only replacement. A snippet typed
   outside a task line or before a `[repeat::]` therefore stays date-only. Mind the
   ledger-tools headroom.
5. **Task Split** (nav `257-task-split-apply.js:518` `planSplitBullets`, gesture
   `653-plugin-task-split.js:656`, carry `259-task-split-req-carry.js:853`). Accept an
   optional minute input (name it `minute` unless bob-cli master's
   `tests/fixtures/task_split` already carries one under another name; then use that
   name and copy the fixture). The task line becomes
   `#task <title> [created_at:: M] [created:: <today>] ^<id>` when
   `taskInstantWitness(M, today)` and the resolver accepts the line; titles are already
   field-free (split-leak). The gesture and the carry each sample one clock. Without the
   input, bytes are unchanged.
6. **Project seed** (nav `100-yank-and-paths.js:509`
   `buildProjectTaskLineFromChildBullet`, callers in `110-project-seed.js:193`;
   `111-project-seed-reqs.js:55` `buildProjectSeedReqTaskLine`, callers `:405`, `:535`).
   Thread an optional `{minute, resolve}` from one gesture clock. Only a child converted
   from a non-task bullet (`!parsedChild.hasTask`) whose builder adds `[created::D]`
   itself gets `created_at`, placed with the resolver check; a child already a `#task`
   was born earlier and stays as is.

> [!decision] reversal_minute = date_only The project-to-task reversal
> (`buildTaskLineFromProjectNote`, `100-yank-and-paths.js:766`, caller
> `210-rename-and-line-context.js:843`) writes no companion. In bob-cli
> `docs/task-instants.md` §Witness rule, move "project seed (both directions)" to
> "project seed (child bullets and req seeds)" and add the reversal to the
> reconstruction row ("project→task reversal") with a one-line reason.

> [!decision] reversal_minute = gesture_clock The reversal threads the gesture clock
> like the seed: when the written `created` equals the clock's date (its frontmatter
> date is today, or it fell back to `now`), insert `[created_at:: M]` through the
> placer. The witness table stays as written.

7. **Docs and deploy.** Append the plugin birth writers to `docs/task-instants.md`
   §Rollout, noting they use the Obsidian host's local clock like the dates they
   partner. Update `docs/task-split.md` and any bob-plugins doc that shows a birth
   line's bytes. Run the gates and `bob plugins sync`.

### Local close writers write and strip closed_at

Phase `plugin-local-close-writers`. Repos: bob-plugins, bob-cli (docs).

1. **Twin minute.** In `022-task-close-fields-twin.js` (then copy to nav `016`):
   `taskCloseSet(line, status, date, minute, {placement, placeInstant})` first strips
   every `[closed_at::…]` (same strip style as the date keys), writes the date exactly
   as today, then, when `taskInstantWitness(minute, date)`, the line is not recurring
   (`[repeat::]` / `(repeat::)` / `🔁`), and `placeInstant` is a function, places
   `closed_at` through it; a refusal keeps the date-only line. `taskCloseClear` also
   strips `closed_at`. A re-close without a witnessed minute must never keep a stale
   minute that could match the new date. Local writes never stamp a recurring line: the
   plugin does not witness a spawn there. Add JS-only fixture cases with a minute and
   the injected placer; every existing case stays byte-identical. Update the header.
2. **Cycler local paths.** `rewriteTaskLineForLocalFallback(line, sym, date, options)`
   and `rewriteTaskLineAsDone(line, date, options)` pass `options.closeMinute` and
   `options.placeInstant` to the twin (`050-picker-and-links.js:565`,
   `030-task-toggles.js:81`). Callers sample one clock: the local metadata fallback
   (`180-plugin-editor-edits.js:478-500`, which also serves counted ranges), transcluded
   closes (`190-plugin-targets.js:480-515` via `rewriteTaskLineForTranscludedSource`),
   and `completeTaskLineText(line, {date, minute})` (`160-plugin-completion.js:271`): an
   explicit `minute` is used, `null` means date-only, and an absent key samples the
   clock (still date-matched). Moves to open statuses strip `closed_at` through the
   twin's clear.
3. **Successor offer close** (`089i-successor-offer-close-apply.js:263`, `089g:321`):
   done rows pass
   `minute: taskInstantMinuteFromStamp(successorOfferCloseStamp(context), today)` to
   `completeTaskLineText`; cancel rows get it from the nav cancel batch below.
4. **Relation complete** (nav `597-relation-complete-compose.js:290`): pass the gesture
   stamp's minute when the gesture has one, else omit the key so the cycler samples. Its
   post-checks (status, completion date, block ID) must still pass.
5. **Nav cancel batch** (`240-cancel-and-lanes.js:1` `planTaskCancelBatch`). With
   `details.placeInstant` present, derive the minute from `details.stamp` with
   `taskInstantMinuteFromStamp(stamp, date)` and pass both to `taskCloseSet`; without
   it, bytes are unchanged. Every caller passes `placeInstant` from
   `getTaskInstantsApi()`: counted cancel (`550:21`), decay picker cancel and Drop
   (`540:842`), relation cancel (`596:238`), recommended roll (`070:100`), and the
   offer-close cancel API (`713-nav-offer-close-apis.js:15`).
6. **Identity audit.** Re-run and, where needed, extend the suites whose post-close
   checks read the written line: offer-close drift and identity (`089j`, `089k`),
   receipts, mail-close guard, relation complete and cancel writers, decay Drop, and
   recommended roll. A `closed_at` on the after-line must not turn a success into a
   refusal or a stale verdict.
7. **Docs and deploy.** Append these writers to `docs/task-instants.md` §Rollout; update
   the close-twin description in `docs/task-relations.md` (the `done` vector generation
   note) and any bob-plugins doc that shows close bytes
   (`docs/task-status-cycler.md:170`, `:345`). Run the gates and `bob plugins sync`.

### Tasks-command closes gain closed_at

Phase `plugin-tasks-command-closes`. Repos: bob-plugins, bob-cli (docs).

Ctrl+Enter, status cycling (`145-plugin-cycle-settle.js:41`), project lifecycle (`146`),
Pomodoro reopen (`170:596`), and `completeTaskAtCursor` (`160:365`) all reach
`applyTasksCommandAndMaybeStamp` (`180-plugin-editor-edits.js:335`), the only
`tryExecuteTasksCommand` call. There Obsidian Tasks writes the date (and spawns a
recurrence) and Bob never sees the bytes beforehand.

1. **Pure follow-up planner** (new fragment):
   `planTasksCommandInstantFollowUp({nextSymbol, line, lineDelta, readLine, minute, api})`
   → zero or more `{line, text}` replacements.
   - Close (`x` or `-`): candidates are `line` when `lineDelta === 0`, `line` and
     `line + 1` when `lineDelta === 1`, and nothing otherwise (an `onCompletion` delete
     or anything unexpected). Exactly one candidate must be a `#task` line closed in the
     requested state (`x`/`X` or `-`); place `closed_at` there through the API.
     Recurring is allowed here because the spawn already happened. If no candidate or
     more than one matches, write nothing. If the other candidate is the spawned open
     occurrence and carries a cloned `closed_at`, remove it.
   - Any other status with `lineDelta === 0`: remove a `closed_at` from `line`.
   - A refusal (Tasks set to write no done date, or a midnight mismatch) writes nothing.
2. **Wire it** into `applyTasksCommandAndMaybeStamp`: sample `getWitnessClock()` once
   before the command, apply the replacements as follow-up edits right after the command
   returns, before the freshness stamp and the Gmail close notice. The edit is a
   separate undo step, like the existing freshness follow-up. Then
   `verifyClosedTaskAfterTasksWrite`, the close settle, `locateSettledClosedTask`, and
   `finalizeClosedTasks` (`160:365-420`, `143-plugin-close-settle.js:55`) read the
   stamped line and must still verify, settle, focus, and finalize; prove each with
   tests.
3. **Tests** with the fake Tasks command used by
   `test-task-status-cycler-ctrl-enter.cjs`: a plain Done; a Cancel; a recurring Done
   with the next occurrence inserted above and below (the closed one gains `closed_at`,
   the next one has no companion and exactly one date-only `created`); a reopen strips;
   an `onCompletion` delete writes nothing; Tasks without done dates writes nothing;
   ledger-tools missing leaves Tasks' bytes; an idless row still settles and locates.
4. **Docs, live checks, deploy.** `docs/task-instants.md` §Rollout: Bob gestures that
   delegate to a Tasks command now write `closed_at`; a raw checkbox click or the Tasks
   modal still writes none (unchanged row). Add live-verification items to
   `docs/date-marks.md`: `O` at 19:15 shows `+ 19:15`; Ctrl+Enter at 19:42 shows
   `✓ 19:42`; closing a recurring task stamps only the closed occurrence; reopening
   drops the minute. Update `docs/task-status-cycler.md` where it describes the Tasks
   follow-up. Run the gates and `bob plugins sync`.

## Land agent

The child land agent:

1. Verifies all three phases at their tips: bob-plugins `npm test` and
   `npm run docs:check`, bob-cli `just docs-check`, fragments within the cap, bundle
   budgets unchanged, every shared fixture byte-identical to bob-cli master, and no
   `Cargo.toml` or `CHANGELOG.md` edits.
2. Confirms `bob plugins sync` deployed the final build on athena and records on
   `bob-cli-y6.11` which hosts still need `bob plugins sync` (check `.bob-deploy.json`
   over the tailnet as `bob-cli-y6.8` did; expected apollo and the Mac).
3. Carries the phases' `PROPOSED FOLLOW-UP:` notes onto `bob-cli-y6.11` for the parent
   land agent.
4. Runs `sase bead epic-symbols bob-cli-y6.11` and resolves any leftovers.
5. Closes `bob-cli-y6.11` with
   `sase bead close bob-cli-y6.11 --note "<what you verified>"`.

No phase closes `bob-cli-y6.11`. No agent in this epic closes `bob-cli-y6` or
`bob-cli-y6.12`, or marks the parent plan done.

## Acceptance

- `O` at 19:15 writes `- [ ] #task  [created_at:: …T19:15] [created::…]` with the caret
  after `#task `; promote, the `#task` snippet, Task Split, and project seed write a
  valid `created_at` beside the `created` they add; the date marks show `+ 19:15`.
- A local Done or Cancel, the cancel batch (decay Drop, relation cancel, recommended
  roll, counted cancel, offer-close cancel), offer-close Done, and relation complete
  write a valid `closed_at` from the gesture's one clock; a reopen strips it.
- Ctrl+Enter at 19:42 leaves `[closed_at:: …T19:42]` beside Tasks' `[completion::]`;
  completing a recurring task stamps only the closed occurrence, and the next one has no
  companion.
- Recurring lines never get `created_at`; local writes never stamp a recurring line;
  other-day dates, kept dates, reconstructions, and a missing ledger-tools stay
  date-only and byte-identical to today.
- Every shared fixture still matches bob-cli master byte for byte, and the parity tests
  pass.
- `npm test`, both docs checks, the bundle budgets, and `bob plugins sync` pass;
  `docs/task-instants.md` §Rollout lists every plugin writer.
