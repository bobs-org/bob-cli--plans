---
tier: tale
title: Finish linked-fill acceptance and close the clock-pin epic
goal:
  Verify linked past recordings, correct their contract, and close bob-cli-s8.3.1 and
  parent phase bob-cli-s8.3.
size: medium
proposed_by: bbugyi200.apollo.bob-cli-s8.3.1.land
proposed_with: codex/gpt-6-astra
bead: bob-cli-s8.3.1
status: done
---

- **PARENT:**
  [202611/clock_pin_fills.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/clock_pin_fills.md)
- **BEAD:**
  [bob-cli-s8.3.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-s8/bob-cli-s8.3.1.md)
- **AGENTS:**
  - [bbugyi200.apollo.bob-cli-s8.3.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-s8.3.1.land.md)
- **COMMITS:**
  - [07e03f7](https://github.com/bobs-org/bob-cli/commit/07e03f79c97c3b03f381453932e00db582c5c91e)
    — fix(capture): complete clock-pinned past fill contract

# Finish clock-pinned fill acceptance and land bob-cli-s8.3.1

## Scope and ownership

Finish only the remaining work found by the landing audit of epic **bob-cli-s8.3.1**,
linked plan `plan:202611/clock_pin_fills.md`. Its parent is phase **bob-cli-s8.3**,
within the still-running outer epic **bob-cli-s8**. This is one bounded coding task:
finish the linked-recording acceptance matrix, correct the affected help/reference
contract, and perform the nested closeout. The tale coder owns that closeout; no later
land agent resumes this tale.

Read those two beads and the linked plan with audited SASE commands. Consult the epic's
landing and follow-up-triage notes before editing. Read the parent contract with
`sase artifact read plan:202611/gap_time.md`, especially `clock-pin-fills`. Recheck
changes after audit baseline **392d62ed** for relevant drift.

The core implementation is already present in 86600313 (clock pins), 5f053ae0 (linked
recordings), e726d467 (completion), and 392d62ed (serialized fills). Keep it. The audit
read all four phase beads and every note, the approved plans, governing decisions,
commits, and implementation. It confirmed shared stretch resolution, fresh recording
rows, explicit-row linking, shared close/clock machinery, completion ranges, and
vector-driven fills. It did not establish a new runtime defect or run a fresh full Rust
gate.

The actual remaining gaps are:

- `src/native/capture_parse.rs` help says `pomodoro_past.links[]` carries source spans,
  but `PomodoroPastTaskLink` serializes only `route`, `block_id`, and optional `active`.
  The existing top-level `spans` array holds the ranges.
- `docs/reference/json-outputs.md` documents the links and retained-link clock, but
  omits the new clock segment projection because the page is exactly at its 6000-word
  cap. The approved phase explicitly requires affected shapes there.
- `tests/cli/capture/pomodoro_past_links.rs` has five tests covering explicit `#off`,
  mixed/case-variant links, dropping a link, one missing target, and human dry-run copy.
  The required inherited-clock, guard, legacy-target append, selection-index, late-stack
  rollback, and written-log cases are not exercised through the new linked-past entry
  point. Shared helpers' tests do not prove their composition into this transaction.

## Governing decisions

The parent decision **offclock_fills = links** is final. Preserve these records:

- `decisions:capture-sigils-say-where-what-how`,
  `decisions:capture-reserves-clock-tags`, `decisions:capture-percent-o-writes-off`:
  existing link spellings and new-task-only `%o`; no task-free clock override or new
  syntax.
- `decisions:off-clock-pomodoros-count-apart`,
  `decisions:off-clock-follows-tag-then-note-default`,
  `decisions:off-clock-note-defaults-filter-by-task-type`: final retained links
  determine the stamp, with tag/type/inherited policy precedence; unlinked and mixed
  sessions remain Worked.
- `decisions:capture-link-drops-blocking-deps`: guarded local prerequisite removal and
  permitted schedule pull-forward happen in the same transaction.
- `decisions:open-pomodoro-names-follow-task-links`,
  `decisions:consumption-keeps-notes-and-recorded-time`,
  `decisions:task-log-entries-are-stamped-at-write`: preserve task types, recorded
  history, authored notes, and one actual-write-minute log stamp.
- `decisions:today-is-read-from-the-ledger` and
  `decisions:mac-capture-is-a-thin-client`: bob owns read-time geometry, syntax,
  completion, and transaction behavior.
- `decisions:bob-cli-releases-ride-a-daily-train`: preserve schema 1 and grammar 39; do
  not edit package versions or CHANGELOG.md.

No memory changes, new CLI options, client feature work, or outer Gap Time surface
implementation belong to this tale.

## 1. Prove the linked-recording transaction

Extend the existing CLI suite with compact fixture helpers and substantive before/after
assertions, reusing established task/dependency fixtures. Use a pinned `BOB_NOW` and
isolated vaults. Read the relevant shared close tests first to reuse their fixtures and
avoid copying their entire matrix.

Cover the following distinct composition risks through `bob capture`:

1. An untyped whole-gap fill with a task inheriting `offclock: true` writes the
   exact-minute `[off::]` range; `#on` overrides it; effective type plus
   `offclock_types` selects the clock without retyping the task. Verify JSON and the
   ledger, plus an unlinked named fill remaining Worked. Preserve other planned rows and
   their children byte-for-byte.
2. Unpinned and numbered past recordings still choose their legacy target; append
   requested links after that target's existing lineup. Pin the actual close indices and
   complete/park/drop outcomes. Deduplicate genuinely aliased route identities, not only
   upper/lower case. Include an off-clock link being dropped so the stamp is based on
   retained links, and the zero-retained case.
3. Eligible local dependency removal and schedule pull-forward work through this entry
   point; an inherited/project guard and ambiguous/non-linkable task refuse atomically.
   In a two-member stack, make the second member fail after the first would have changed
   a task, log, and ledger. Assert every fixture file is unchanged, not just the daily
   note. Dry runs must also preserve all bytes.
4. Linked child Work Logs commit to the selected tasks and use the actual capture minute
   rather than the historical end minute. Assert human committed output as well as
   dry-run output identifies Worked/off-clock.

The post-start capture changes e5cffa40 (dot-to-star Work Log alias) and 1f5a298e
(inline star logs) already use shared parser paths. Add a focused integration case for a
star child log on an `x=... @route:id` fill and the dot rewrite to that child star;
retain the existing inline-star regression for legacy past recordings. Do not turn the
all-link parent tail into mixed link-plus-log syntax. Relation/MOVED and reconcile
changes already meet this feature through shared helpers; no speculative relation or
locking rewrite is needed.

If these tests expose a failure of the approved contract, repair the narrow composition
in `capture/pomodoro_past.rs`, `capture/pomodoro_link.rs`,
`capture_task_toggle/ledger.rs`, or the shared parser as appropriate. Keep all mutations
inside `CaptureBatchPlanner` and preserve exact-now clock fills versus legacy ceil5
placement. Do not weaken tests to preserve a defect.

## 2. Finish the documentation contract

Read `docs.md` through `/sase_memory_read` before changing help or docs.

Correct the help in `src/native/capture_parse.rs`: link identity fields live in
`links[]`; source ranges live in the top-level semantic `spans` array. Keep the existing
wire structure. Regenerate `docs/reference/cli/capture-parse.md` with `just docs-gen`
and inspect generated changes.

Compact a little existing prose in `docs/reference/json-outputs.md` without losing
contracts, then document the parsed clock segment's `raw`, `kind: clock`, `edge`, and
`clock`, with links to the authoritative capture and Gap Time contracts. Distinguish
this parsed projection from execution's resolved segment window. Keep the page within
its 6000-word cap. The engine's fill/open_hint contract already lives in
`docs/gap-time.md`; do not claim that pending stats or agenda producers emit it yet.

## 3. Verify and preserve the completed triage

Run the focused past/link/clock/parse/completion/fill and new log-integration suites,
then **`just check`** and **`just docs-check`**. Never run `just check-full`. Use
`/sase_monitor` for long verification when needed, with explicit instructions to finish
this tale's closeout after the result. A monitor must not require a commit, push, or CI
SHA before closeout.

All nine child `PROPOSED FOLLOW-UP:` entries were triaged before this proposal; copy
these dispositions into the epic's eventual close note:

- s8.3.1.1 #1 and s8.3.1.2 #1: meetings date issue duplicates **bob-cli-s7**; 0ce0766a
  already adds `guard_now()`. No new task or corroboration needed.
- s8.3.1.3 #1: **bob-cli-sb**, fixed by dbe9d0c7. #2: **bob-cli-sc**, fixed by
  ba7339f2's mounted idle-agenda URL. Declined new reports as resolved.
- s8.3.1.3 #3: optional semicolon alias filed as **bob-cli-sf**, medium, ready. It is
  independent of the required `:query` completion and is not a blocker.
- s8.3.1.3 #4: false help promise stays epic work in step 2.
- s8.3.1.4 #1: timing comparison already fixed by 94dcc0dc; the test normalizes
  `lock.waited_ms`, `attempts`, and `held_ms`. Confirmed against s9.11.1/.4 notes and
  added a supplementary note to **bob-cli-s9.11.1**. No new flake task.
- s8.3.1.4 #2: focused pytest still fails the README contract-table hash on 392d62ed
  (actual `b312ee997621c35207ee87fef793c1b911cc5959ee1c56b0456df809bd187b55`, expected
  `cdb8f61718143f1225f9b30927e8b6347fea00620b67f32a6be024ba1c9e3b2c`). Added a
  verified-after-close +1 to duplicate **bob-cli-hs**, and a `DISCOVERED ISSUE` to
  active **bob-cli-sd**, whose aeb79b84/sd.1 changed the table. This unrelated docs
  failure is not remaining clock-fill work.
- s8.3.1.4 #3: added a factual note to existing **bob-cli-s2**: the page is at 6000
  words, not over budget. Narrow compaction for the epic's required shape stays in step
  2; no separate headroom task was created.

Do not refile these reports. If an unrelated gate failure remains, reproduce it on the
unmodified incoming source and record precise evidence, following the approved plan's
clean-base exception. Any failure caused by this tale or epic must be fixed before
closure. A passing `just check` with a failing `just check-full` would be test
infrastructure, not epic scope; do not run the latter to investigate. Recheck newer
commits for relevant integration and record the range reviewed. Baseline master and
origin/master were both 392d62ed.

## 4. Complete the landing in this coder's turn

After implementation and checks, finish any separately assigned tale bead normally
before closing its ancestor, if the host created one. Re-read **bob-cli-s8.3.1**, all
four children and their notes, plus any newly attached descendants. Confirm all
descendants are complete and the linked plan is ready. Do not create a dependency on
this work's own future commit, SHA, push, or CI.

1. Run `sase bead epic-symbols bob-cli-s8.3.1`. Resolve every listed symbol by wiring
   it, privatizing it, applying a justified non-test pragma, or deleting it; re-key only
   when a still-open later bead needs that exemption. The audit found no entries, but
   recheck. Complete the cleanup before closing.
2. Run `sase bead close bob-cli-s8.3.1 --note "<verification>"`. The note must identify
   the reviewed phase commits, actual final checks, new acceptance coverage, contract
   corrections, intervening integration review, and all follow-up dispositions above. If
   closure names unfinished phases or symbols, finish them and retry normally. Never use
   `--force` to make a successful nested landing advance.
3. Run `just symvision` if available; the audit found no such recipe. Record
   availability accurately. Open the plans sidecar with `/sase_repo`, use its returned
   path, and set **`status: done`** in frontmatter of **`202611/clock_pin_fills.md`**
   (the epic's PLAN path is `sase/repos/plans/202611/clock_pin_fills.md`). Audit
   artifact reads with `sase artifact read`; do not edit memory.
4. Run `sase bead read bob-cli-s8.3.1 -r "Need the parent link"`. Its parent is phase
   **bob-cli-s8.3**. Re-read that phase, verify its `clock-pin-fills` requirements and
   final `offclock_fills = links` decision are satisfied, audit and resolve any
   `sase bead epic-symbols bob-cli-s8.3` entries, then run
   `sase bead close bob-cli-s8.3 --note "<verified child implementation, exact-minute fills, retained-link clock, completion, JSON, and checks>"`.
   Close only that parent phase. Leave containing epic **bob-cli-s8** and
   `202611/gap_time.md` for its waiting land agent. If the parent is unexpectedly
   incomplete or ambiguous, record the concrete blocker on it and report it.

Finish through `/sase_final`, declaring this repository and the plans sidecar if edited.
Closing the epic alongside the final source changes, before the host creates their
commit, is the intended successful completion.
