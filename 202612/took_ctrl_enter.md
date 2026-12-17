---
tier: epic
title: Wire the Took card into Obsidian Ctrl+Enter
goal: Closing one eligible planned task asks for time before writing, records only
  that task after successors, and lets a same-day reopen undo an untouched record.
  Cancel leaves everything open.
phases:
- id: eligibility
  title: Expose a lossless Today snapshot and mirror Took eligibility
  size: medium
  depends_on: []
  description: 'eligibility: add a synchronous ledger-tools snapshot, a cycler predicate
    and tests against every applicable bob-cli vector.'
- id: ask
  title: Connect the Took card to a capability-checked capture preview
  size: medium
  depends_on:
  - eligibility
  description: 'ask: build the desktop capture bridge, read-only buffer checks, preview,
    cancellation and answer validation with fake-process tests.'
- id: settle
  title: Settle one closed identity safely and support same-day take-back
  size: medium
  depends_on:
  - ask
  description: 'settle: implement guarded saves, the ledger-only commit, strike-in-place
    fallback, receipts and conditional restore with race tests.'
- id: task_close
  title: Integrate Ctrl+Enter on task rows with walk and successor ordering
  size: medium
  depends_on:
  - settle
  description: 'task_close: wire command and Vim entry points, scope retirement, consume
    receipts, defer navigation and chain the supplied Gap Note offer.'
- id: link_close
  title: Handle selected Task Links and verify the complete gesture
  size: medium
  depends_on:
  - task_close
  description: 'link_close: cover single-target linked closes and reopens, prevent
    parent fallback, document the gesture and test with a locally built bob.'
proposed_by: bbugyi200.apollo.bob-cli-109.5
proposed_with: codex/gpt-6.3-astra
parent_bead: bob-cli-109.5
create_time: 2026-12-17 10:53:58
status: done
bead_id: bob-cli-109.5.1
---

- **PROMPT:** [prompts/202612/took_ctrl_enter.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/took_ctrl_enter.md)
- **PARENT:** [202612/took_card.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/took_card.md)
- **BEAD:** [bob-cli-109.5.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-109/bob-cli-109.5.1.md)

# Ask how long a planned task took on Ctrl+Enter

This child epic implements `bob-cli-109.5` under `plan:202612/took_card.md` §§5, 6.1,
6.3 and 7.5. At bob-cli `6b290975` the guarded capture flag and dry-run offer exist. At
bob-plugins `33dd1c6d` ledger-tools already renders the card. The cycler still closes
immediately. The phases are serial because they share the generated cycler entrypoint,
test list and deployment. Keep helpers dormant until their close and reopen callers can
ship together.

## Fixed scope

- Honor the approved choices. Enter defaults to five minutes, a clean digit commits
  immediately, dirty choices keep the card's confirmation guard, `0` consumes the link
  without recording time and any open timed row suppresses the card. Esc, q and Ctrl+[
  cancel through the existing card dispatch, including its raw text field rules
  (`decisions:q-and-ctrl-bracket-mirror-esc`).
- Only desktop Ctrl+Enter on a single eligible open task can ask. Keep bank, gap,
  requirement, PRE/POST, Event Task, recurring, mobile, bulk and other-day ledger
  actions unchanged. Leave Pomodoro completion, cycles, checkbox clicks, API-only closes
  and successor pick writes alone. Preserve `decisions:ctrl-enter-leaves-pre`,
  `decisions:event-task-links-close-by-the-clock`,
  `decisions:close-selections-list-explicitly`,
  `decisions:task-reqs-are-met-with-their-task`,
  `decisions:task-deps-are-depends-on-links` and `decisions:task-lanes-are-sticky`.
- Per the phase note and `decisions:bob-owns-recurring-occurrence-spawn`, leave
  recurring dispatch in `181-plugin-task-recur-close.js`. A refusal by
  `api.taskRecur.commitClose` is handled. Never fall through to Tasks, a local writer,
  or Took on any recurring route.
- Use the landed contract in bob-cli `docs/reference/json-capture.md` and
  `docs/capture.md`. Bob owns placement, time, name, clock, hue and consumption. Send
  only a selected answer, window guard and identity. Never submit the manual draft. The
  identity exception to `decisions:named-clock-pins-record-their-placeholder` leaves
  ordinary `x=` unchanged. Keep `decisions:consumption-keeps-notes-and-recorded-time`,
  `decisions:open-pomodoro-names-follow-task-links`,
  `decisions:pomodoro-names-are-configured-types`,
  `decisions:off-clock-note-defaults-filter-by-task-type`,
  `decisions:theme-hue-is-config-pin-exempt-area-hash`,
  `decisions:gap-fill-tokens-pin-the-clock`,
  `decisions:gap-time-is-read-from-the-ledger` and
  `decisions:gap-notes-follow-their-stretch`. No Mac, grammar, release or memory edits.
  The two approved decision records belong to the outer epic's land agent. Follow
  `decisions:bob-cli-releases-ride-a-daily-train`.

## 1. Eligibility

In bob-plugins extend the frozen ledger-tools `api.took` additively with a synchronous
read-only snapshot of the current daily path, day and ledger text, or null if unready or
stale. Reuse the Today rebuild in `290-plugin-today-and-location.js` and the cached text
in `279-plugin-task-theme-api.js`. Verify freshness on rollover. Keep `open` compatible.
Do not infer eligibility from `todayKeys` or `todayLinkDetails`. They deduplicate
repeated links and omit timers with no links. `todayRunningEntryLine` also returns null
for multiple timers. Preserve existing Today behavior
(`decisions:today-is-read-from-the-ledger`).

In task-status-cycler add a pure predicate over the snapshot, task text, settings, clock
and injected resolver. Mirror `src/native/capture/took.rs::check_eligibility` including
refusal precedence, custom status, already-Done-today mode for parity, and unique
(vault-relative path, block ID) resolution. Require exactly one live direct dedicated
plain, embedded or aliased bullet under today's open untimed placeholder and zero open
timers, including overdue timers. Exclude history, strikes, prose, nested mentions,
managed lines and fences. Reuse scanners, task type and clock helpers. No vault-wide
scan.

Copy `tests/fixtures/took/eligibility.json` byte-for-byte to
`plugins/task-status-cycler/scripts/fixtures/took/`. Pin the source commit in its README
(currently `81fe1996cb816d1a580e5b855f3a8408fdfccf4b`, verify at implementation). Model
the runner on `scripts/test-task-status-cycler-event-task-close.cjs`. Check all expected
facts and reasons for every case except `rust_only` (44 of 45 today), including ranges,
sibling counts, ordinals, inherited type and clock. Test actual snapshot production,
duplicates in one entry, timers without children, rollover and missing API.

## 2. Ask before any write

Build one injectable capture runner following `162-plugin-completion-restore.js`. Use
desktop-only `execFile`, bounded output and timeout, `BOB_DIR`, `NO_COLOR`, and handle
ENOENT, process errors and unversioned capture JSON including nonzero exits. Format one
`!note:id` argv after `--` using the full nested path without the .md suffix, with
capture quoting and escaping where required. Pin the resolved executable to the request.
Cache only capability by executable identity, invalidating on replacement or path
change.

- Check all open Markdown views of both task and day, including splits and popouts. The
  map in `130-plugin-references.js` collapses views by path. Inspect them before
  deduplication. Prefer an agreed live buffer, and bypass Took before asking if
  divergent, unverifiable or unsafe to save. No pre-card save, mutation or ID minting.
- For eligible gestures run `bob capture --dry-run -f json -- '!note:id'`. Unknown
  support waits for this result. Require explicit `past_record.supported` and matching
  eligible task identity. Missing or incompatible plugin, mobile, old or missing bob,
  inconclusive probe or ineligible result uses the unchanged ordinary path without a
  live `-T` call. Never cache a transient error as permanent lack of support.
- With known support call `api.took.open({provisional, offer, validateRaw})` immediately
  using the cached model and the new offer promise. Let ledger-tools paint the ribbon.
  Retain Bob's exact option `window` and `manual` by answer. Validate raw edits via
  `--dry-run -T` with inline teaching errors and retain `took.row.window`. Accept a
  provisional digit without a second press, validate it against Bob before handing off,
  and never silently upgrade it to a trim. No guessed window or hand-built manual. `0`
  needs no window. Prevent late responses from acting after cancellation or switching
  files, tasks, day, vault or executable. Recheck the live target before a write.
- Return distinct bypass, handled cancellation and accepted-answer results. Once the
  user cancels, no fallback may close anything. Test cold and warm paths, old binaries,
  replacement, stale offers, early input, raw corrections, cancel with a pending
  preview, split views and quoted paths with injected process and card fakes.

## 3. Settle and take back

Create a testable helper that receives the accepted choice after successor work. Recheck
the day and all relevant views, await safe saves of the task and daily note (deduplicate
the same file) and verify disk matches. Confirm the exact task really is Done today
before spawning. An open task on disk would make capture run a second close pipeline.
Read the daily preimage **after** the picker and saves. Run one real
`bob capture -T ANSWER -f json --expect-past-windows HHMM-HHMM -- '!note:id'` using the
pinned executable. For `-T 0` omit the window. Require an appropriate `already_done`
result and `took` receipt. For success refresh only unchanged open buffers from the new
disk contents, protecting intervening edits. Return the receipt and optional top-level
`gap_note.offer` for presentation. Never issue a second success write.

- Retry only a proven daily-note changed-on-disk abort, once, after rereading,
  rechecking and safely saving again. Capture a fresh preimage and keep the original
  window guard. Never overwrite an external change with stale editor text. Never retry a
  stale window, an ambiguous timeout or an eligibility refusal.
- After a committed task close, any failure keeps the task Done. Re-resolve the original
  eligible bullet on fresh text, strike it in place under a preimage guard and leave
  siblings, children and history alone. Never relocate it to the last session. If it was
  already retired, changed, doubled or cannot safely be written, avoid a blind edit.
  Show Bob's error and a copy chip for the chosen Bob-supplied `manual` when available.
  Do not invent a draft for zero or an option without one.
- Keep a session-only receipt keyed by vault, day and task identity for recorded and
  consumed writes. Store the day path, verified before/after bytes and display details.
  Consume once on successful same-day Ctrl+Enter reopen, before ordinary reference
  restoration or successor take-back changes the ledger. Restore only on exact match in
  disk and all live views with a guarded write. Account for a task in the daily note
  itself by comparing before the reopen edit and preserving that edit through restore.
  On mismatch reopen normally and report e.g. “READ 14:50–14:55 stays recorded (edited
  since)”. Expire stale receipts. No later ordinary reopen deletes recorded time.
- Test actual byte changes, user edits during saves and subprocess execution, retry
  success and exhaustion, malformed replies, missing bob after preview, timeout,
  `took_not_applicable`, `pomodoro_past_windows_changed`, duplicate protection, fallback
  copy, zero, same-file reopen, next-day reopen and successor receipt coexistence.

## 4. Task row integration

Wire `140-plugin-vim.js` and `160-plugin-completion.js` into one Ctrl+Enter lifecycle.
Pass an explicit gesture marker. The Mail checkbox-click path also calls
`toggleActiveCheckboxOpenDoneAndPropagate` and must stay outside Took. Keep command
checking synchronous and side-effect-free. Capture any walk origin once. Swallow the
opening chord through key-up and repeats while busy, including during Mail, preview,
picker and settle. Release guards on every exit, including exceptions.

1. Preserve existing bank, Gap, requirement, checklist and recurrence routing. Confirm
   Gmail via `187-mail-close-guard.js` first. Only `y` continues. Ask once for the
   explicit task before the first mutation. On cancellation consume the key, return no
   write, and settle the captured walk with null.
2. Run the established Tasks command, witnessed `closed_at` follow-up, transclusion
   propagation, editor settle, resident recovery and `finalizeClosedTasks` exactly once.
   Keep the close minute independent of the recorded window
   (`decisions:task-lines-carry-birth-and-close-minutes`). No Took write for a failed
   close. Preserve recovery, requirement choices and picked successor links under the
   still-live placeholder (`decisions:unblocked-tasks-are-offered`).
3. Pass the accepted identity and today path through finalization. Filter only that pair
   at retirement in `130-plugin-references.js`, for both open-editor and vault
   transforms. Keep the full identity set for recovery, other paths, other identities
   and snooze cleanup. Use the existing return mode for successor jumps so no pin lands
   inside finalization. Serialize settlement against reference mutations and avoid
   nesting an awaited queue operation inside its own queue. Consume the reopen receipt
   before the current restore and `136-plugin-successor-receipt.js` cleanup.
4. Settle, present the recorded or no-session receipt or failure, then await navigation.
   Advance once for an actual landed close including a close whose time recording
   failed. Preserve notice and exclusion data. Ctrl+J follows its pin after writes and
   parks a landed walk. Off-landing gestures never advance. Use `reviewWalk.continue`'s
   promise since `continueReviewWalkSilently` currently discards it
   (`decisions:answering-advances-the-walk`, `decisions:successor-jump-parks-the-walk`).
   Only then call `api.gapNotes.open({offer})` once if Bob supplied `gap_note.offer`.
   Never call `offerForLine` for Took or infer an offer locally.

Test ordering with deferred promises on both entry points, including mail decline,
cancel and stale target, no-op command, held/repeated key, successor choice before
record, delayed walk, pin and missing nav. Assert the exact call counts and that
retirement still processes other identities and other notes. Inject both present and
absent Gap Note offers. At `6b290975`, `gap_note.rs::gestures_from_items` misses
standalone Took records. This shared producer issue is recorded on 109.5 and 109.6 for
outer-epic triage. Keep the client contract conditional on the actual response.

## 5. Selected links, documentation and acceptance

In `161-plugin-completion-links.js` resolve the selected target before deciding. Apply
the same lifecycle to single-target plain and embedded Task Link closes after the
applicable Mail guard. Preserve root-only versus recursive semantics, bulk exemptions,
protected dependency/relation lines and closed-entry history. No second card for
propagated children. Keep genuine unresolved-link behavior. A canceled or busy resolved
close returns `{resolved: true, changed: false}` so the Vim caller cannot complete the
owning Pomodoro. Keep the selected occurrence strike for unrelated links, suppress it
for the bullet handed to Bob. Defer the jump using `137c-successor-jump.js`. On linked
reopen run the same guarded take-back before reference restore or selected-link
unstrike. Test all of these through the public routes, including recurring success and
refusal with no Tasks fallback.

Read `docs.md` via SASE memory before docs work. Update the plugin references
`docs/task-status-cycler.md`, `docs/bob-navigation-hotkeys.md` and the Took API in
`docs/develop/plugin-apis.md` for eligibility, keys, Mail ordering, error recovery,
take-back, walk and compatibility. Preserve generated inventory sections.

Build bob locally with `cargo build --bin bob` and exercise the real plugin bridge in an
isolated scratch vault with pinned clock, following `tests/cli/capture/took.rs`. Prove a
READ close at 14:53 leaves FIX and the sibling in place, writes one 14:50–14:55 READ row
with the selected link and its children, and preserves the Tasks close minute. Check a
picked successor, zero with notes, an off-clock record, cancel, edited and untouched
reopen, and legacy fallback. Verify the vector mirror with `cmp`. Run the existing
Ctrl+Enter, link, walk, recurrence, Mail, successor, reference, Took and gap suites with
the new tests. The complete plugin gate includes `npm run validate`, `npm test` and
`npm run docs:check`. Run the mounted `just docs-check` from bob-cli.

## Delivery for every phase

Use the SASE repo skill to open `bob-plugins` and read its `AGENTS.md` first. After
checkout run `npm ci`. Edit source fragments, register new fragments and mixins, and add
each test script to `package.json`'s explicit unit list. Both `130` and `160` already
have 1,000 lines. Extract focused methods so every fragment remains within the limit.
Regenerate with `npm run build`, check with `npm run build:check` and run the relevant
hermetic Node tests and docs checks. Include generated bundles. Run `bob plugins sync`
after changes, following the repository's protected deploy instructions without forcing.
Never edit deployed plugins directly.

Each phase worker closes only its assigned child after checking its epic symbols. The
child epic land agent verifies the combined build, tests, sync and follow-ups, checks
`sase bead epic-symbols bob-cli-109.5` again and closes `bob-cli-109.5` with
verification evidence after child work is complete. Leave `bob-cli-109` to its own land
agent. Record further discoveries as `PROPOSED FOLLOW-UP:` notes.
