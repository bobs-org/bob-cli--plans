---
tier: tale
title: Ask how long it took even while a Pomodoro is running
goal:
  Closing a task that is planned in today's Pomodoros opens the Took card on Ctrl+Enter
  whether or not a timer is running, with time slots that are true for the moment and
  never overlap the running Pomodoro.
size: medium
decisions:
  running_links:
    ask:
      Should the card also open for a single link under an open timed Pomodoro, even a
      future one?
    default: false
    why:
      A running Pomodoro already clocks that work, so recording it again risks double
      counting
    answer: false
  running_zero:
    ask: What should `0` do while a timer is running?
    choices:
      join: The struck link joins the running row when safe, otherwise it is consumed
      consume: The link leaves today's plan, the same as `0` with no timer running
    default: join
    why: Keeps today's result one key away and leaves a trace of when the work happened
    answer: join
  memory_took_decision:
    ask:
      Record the new rule as a decision and mark the old no-card rule superseded in
      part?
    default: true
    memory:
      - decisions:took-card-opens-while-a-timer-runs
      - decisions:closing-a-planned-task-asks-how-long-it-took
    corrects: When any timed row is open, no card opens
    answer: true
  memory_took_glossary:
    ask:
      Correct the Took Panel glossary entry, which says the card needs no running timer?
    default: true
    memory:
      - glossary:took-panel
    corrects:
      task with a single dedicated link under an open `()` [[pomodoro]] today and no
      running
    answer: true
proposed_by: bbugyi200.apollo.bob-cli-1a4--review
proposed_with: codex/gpt-6.3-astra
bead: bob-cli-1a4
decided_by: reviewer
decided_via: tui
create_time: 2026-12-29 11:23:14
status: wip
---

- **BEAD:**
  [bob-cli-1a4](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-1a4/README.md)

# Plan: Ask how long it took even while a Pomodoro is running

## The suspicion is confirmed

An open timed Pomodoro suppresses the Took card by design. Both `check_eligibility` in
bob-cli and `checkTookEligibility` in Obsidian refuse with `running_session` as soon as
any open Pomodoro has a time range, before they look for the task's link.
`decisions:closing-a-planned-task-asks-how-long-it-took` accepted that for version one
and named "running-session closes need earlier slots" as a reason to reopen it.

The reported close shows it. On 2026-12-29 at 10:30, `(1025-1050) — PLAN` was running
and `sase_bob#^q-dev-3l-and-dev-3m` was planned under `() — QUESTION`. Closing it opened
no card and moved the struck link into PLAN.

The rule rested on "zero relocations into a running row since 2026-11-16". That no
longer holds. The vault's Git history from 2026-12-17 to 2026-12-29 shows at least these
closes of planned tasks while a timer was open, leaving out two Event Tasks:

| What happened                                                                                     | Count              |
| ------------------------------------------------------------------------------------------------- | ------------------ |
| The link silently joined the running PLAN Pomodoro                                                | 4 closes           |
| The link was struck under its `()` Pomodoro, with no time recorded                                | 1 close            |
| The work was recorded in a past Pomodoro before the running one, which only a typed `x=` could do | 4 writes, 13 tasks |

So the time before the timer is where this work usually goes. The timer had already run
out in one of the four silent joins and in two of the four typed records.

## What changes for Bryan

Pressing `Ctrl+Enter` on a planned task while a timer runs opens the usual card. The
keys stay the same. Bob offers time around the timer.

| Situation                                                             | First slot, used by `Enter` and digits                                                    | Other slots                   |
| --------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------- |
| No timer                                                              | ending now (unchanged)                                                                    | unchanged                     |
| Timer overlaps the rounded five-minute window                         | `before PLAN 1025`, ending where the timer starts                                         | open gaps, newest first       |
| Timer ran out and the rounded window is clear                         | ending now                                                                                | `before PLAN 1025`, then gaps |
| Timer overlaps that window and follows a closed Pomodoro back-to-back | `before PLAN 1025`, trimming the previous Pomodoro on confirmation if it can be shortened | open gaps                     |

For the reported close, the card would offer 10:20–10:25. That gap has the Gap Note
"Late swings and dilly dallying", so the first `1` shows the note and the second `1`
records.

`0` adds no minutes. The footer says what will happen to the link.

> [!decision] running_zero = join For the reported close the footer reads
> `0 no new session · joins PLAN`. If there is no safe destination (step 3), the footer
> says `0 no session` and Bob consumes the link.

> [!decision] running_zero = consume The footer keeps `0 no session`. The link is
> consumed as it is without a timer.

Keep the exemptions for recurring tasks, Event Tasks
(`decisions:event-task-links-close-by-the-clock`), PRE/POST rows, duplicate placeholder
links, bulk closes and mobile. An embedded task tree still gets only its root's card.

> [!decision] running_links = no A task whose link is already under an open timed
> Pomodoro also closes as it does today.

> [!decision] running_links A single link under an open timed row opens the card too.
> Recording moves the link into the new past record. `0` follows `running_zero` in
> step 3. The timed row always stays open, even when that was its only link.

## Before starting

Use `/sase_repo` to open bob-plugins. The 20 GiB free-space floor blocked the clone on
2026-12-29. If it still does, do not clone by hand or delete anything. Use
`sase repo open bob-plugins -w 0 -r "<reason>"` for reading only. The bob-cli half can
be built first, but keep the bead open until the plugin work is complete.

Work in this order: bob-cli, then bob-plugins. The plugin must keep working against an
older `bob` (see step 5), because `bob` ships on the daily train
(`decisions:bob-cli-releases-ride-a-daily-train`).

## bob-cli

### 1. Eligibility (`src/native/capture/took.rs`)

Replace the blanket refusal. After the day and status checks:

1. Collect live dedicated links to the task under open `()` placeholders, as today.
2. Collect them under open timed Pomodoros with the same scan and path resolution.
3. Apply the chosen rule below. For the remaining candidates, no match is
   `no_placeholder_link`, one is eligible and several are `duplicate_link`.

> [!decision] running_links = no Any match in step 2 refuses `running_session`, even
> alongside a placeholder match. Point `not_applicable_carries_reason` at a task linked
> under the timer itself.

> [!decision] running_links Count both sets together, including two timed matches.
> Replace the `running_session` assertion in `not_applicable_carries_reason` with a
> mixed-source duplicate and remove the unused reason from both implementations and
> docs. In `task_complete/retirement.rs` exempt the timed source from Took's empty-entry
> deletion and removal list before applying the plan.
> `plan_empty_pomodoro_removals_with_options` would otherwise delete it. Test recording
> and `0` with a sole child. Derive `source.removed` from that source, even if a
> different placeholder was removed. Leave ordinary cleanup unchanged.

Update the shared vectors in `tests/fixtures/took/eligibility.json`:

- `elapsed-open-timer-with-no-children-blocks` and `multiple-open-timers-block` become
  eligible. Rename them to say so and give them full eligibility facts.
- `running-session-precedes-no-link` becomes `no_placeholder_link`. Rename it.
- Add links under one timed row, two timed rows, and both a timed row and a placeholder.
  Cover a future timed row both as the source and beside an eligible placeholder.

### 2. Slots (`src/native/capture/took/offer.rs`)

For slots, use valid nonempty spans from `adapt_contents`. An open row counts as
_running_ when its start is strictly before the current minute, even if overdue.
`uncovered_stretches` extends such rows to now. A start at or after now gives no
`before_running` slot (clock pins must precede now). Keep the planner's overlap checks
on every option, including future rows inside the rounded window.

- **`now`**: omit it only if any running row's span through its planned end overlaps
  `[ceil5(now) - 5, ceil5(now))`. For an open 1025–1050 timer, omit `now` at 10:50 but
  offer 1050–1055 at 10:51.
- **`before_running`** (new `key` and `kind`): always present when a row is running,
  right after `now` when both exist. With several running rows, use the earliest start.
  - `label` is `before PLAN 1025`, or `before 1025` for an unnamed row. `edge` is the
    row's start and `rounded` is 0.
  - When free time touches the row's start, answers are `N~1025+`, and `gap` carries
    that stretch and its Gap Note so an annotated gap asks twice. This includes the
    stretch before the day's first Pomodoro (`decisions:gap-fill-tokens-pin-the-clock`).
  - With no gap, use `N~1+` only if `Timeline` segment 1 is a closed Pomodoro ending
    exactly at that start. Let `build_option` find `!` and return `trim` or `refuse`.
    Taking all of a five-minute predecessor would erase it and must refuse.
  - Otherwise keep the `N~1025+` form. Every option comes back `refuse` with the
    planner's own message, so the card still opens and `0` still works.
- **Gap slots**: skip the matching middle gap only at exactly five minutes. For a
  1022–1025 gap, `1~1022` cuts to three minutes at the timer while `1~1025+` needs a
  trim or refuses. Keep both choices and the six-slot cap.
- **`default`**: on timer days use slot 0, `n: 1` and its answer including any `!`. If
  refused, use the attempted plain token as the nonempty `default.answer` that Mac's
  `CaptureTookOffer.isUsable` requires. The refused option still has no answer, window
  or manual draft. Enter respects the verdict. Keep idle defaults unchanged.
- **`zero`** (new on every eligible offer): `{disposition, label, guard?}`, so clients
  print Bob's words. Idle offers say `consumed` and `no session`.

Dry runs in throwaway vaults with bob 0.10.0+353 confirmed the placement answers: at
10:30 with PLAN 1025–1050 open, `x=question1~1025+` plans 1020–1025; with BUILD ending
at 1025, `x=question1~1+!` trims it to 1000–1020 and plans 1020–1025; at 11:10,
`x=question1` plans 1105–1110. `-T` accepts the same clock and numbered end-pin forms.

### 3. Settling (`src/native/capture/took/assemble.rs`, `task_complete.rs`, `output.rs`)

Keep recording through `plan_member` and `file_completed_block`. Move only the selected
bullet and its children into the fresh closed row above the open rows. Leave unrelated
timers untouched. On consumption, retain notes as clean text
(`decisions:consumption-keeps-notes-and-recorded-time`). Keep agreement and clock
restamping for rows whose children change
(`decisions:took-record-carries-only-closed-task-links`,
`decisions:open-pomodoro-names-follow-task-links`).

> [!decision] running_zero = join Share one destination helper between `zero` and
> `settle_zero`. Select exactly the first `open && timed && has_child` entry in document
> order as in `task_status_hooks/structure.rs`. Match its line to a running span from
> step 2. If that fails, consume. Never skip a future target to find another or fall
> back to a closed row. From a placeholder, move the struck bullet and its children,
> preserving destination deduplication. From a timed source, strike in place only if the
> source is that target, otherwise consume.
>
> Keep the identity and range checks and prose protection of the Took override for
> joins. Passing `None` would bypass them. Other completions retire normally. Add
> `TookDisposition::Joined`, `disposition: "joined"` and `joined: {name?, window}`. Keep
> `outcome: "skipped"` and omit `row`. Print `✓ Done · joined PLAN 10:25–10:50`. Include
> the window in the footer for unnamed or ambiguous names.
>
> A timer can change between offer, close and retry. `--expect-past-windows` ignores
> `0`. Return an opaque `zero.guard` for the disposition and destination (day, name and
> span, distinguishing duplicate rows). Accept it via an optional hidden
> `--expect-took-zero` on `-T 0`. Follow `--expect-past-windows` through the flag guard,
> completion kinds and confirmation command. Refuse a mismatch on the staged day before
> writing. Unguarded callers still use the current ledger.

> [!decision] running_zero = consume Keep `settle_zero` consumption for all sources,
> including timed links. Test the existing `skipped` / `consumed` receipt even beside a
> running row with children. Omit the join guard, joined receipt, notices and their
> tests in both repositories.

### 4. Tests and docs

- In `tests/cli/capture/took_offer.rs` replace `running_session_is_ineligible`.
  Parameterize `check_offer_day`'s fixed clock, first slot, default and refused tokens
  (including `N~HHMM+` vs `N~1+`). Cover annotated and short gaps, back-to-back trim and
  refusal, first row including midnight, expiry, out-of-order timers, a future row and a
  childless timer. Assert slot order and exact windows.
- Replay every `ok` and `trim` through `-T` and every `manual` draft through `x=`. Test
  a running namesake. `resolve_member_target` can reject a named `x=` for an unplaced or
  numbered answer even when `-T` works. Never offer a known-invalid manual draft or
  change `x=` targeting (`decisions:named-clock-pins-record-their-placeholder`).
- Settle (`tests/cli/capture/took.rs`): the reported ledger, recorded with a digit and
  with `0`, for both an open task and one already Done today. Run `bob task reconcile`
  twice afterwards and check neither pass changes the ledger.
- Idle offers and receipts stay byte-identical apart from the added `zero`.
- Docs: `docs/capture.md` (Took section, which says "A running timed row refuses in this
  version"), `docs/reference/json-capture.md` (applicable refusal reasons, slot kinds,
  `default`, `zero`, receipts). Run `just docs-gen` and `just docs-check`.
- Run `sase tool run check` and build the local `bob` for step 7.

> [!decision] running_zero = join Assert the footer, receipt and actual target agree
> with two timers in reverse start order, a future target first, and a childless timer
> beside a closed fallback. Cover sibling prose, a struck copy already at the
> destination and a stale guard that refuses without writes.

## bob-plugins

### 5. Obsidian (`task-status-cycler`)

- `063-took-eligibility.js`: mirror step 1. Copy the vector file byte for byte.
- In `164-plugin-completion-took.js`, an older `bob` returns `supported: true` even on a
  `running_session` refusal. Opening early on that evidence alone can cancel every
  close. If the editor or saved day has any open timed row, including childless and
  future rows, open early only if this executable identity has already returned a
  matching eligible offer with `zero`. Reset that proof on replacement. Otherwise await
  the fresh probe before opening. On `eligible: false` recheck `stillCurrent()` and
  bypass to ordinary close only while current. Esc and stale gestures always cancel.
- While waiting with a timer open, pass a neutral provisional label. Resolve an early
  digit or Enter by `n` in Bob's default slot. Send its actual answer (e.g. `1~1025+`)
  only for a clean option. Reopen on the loaded offer for a trim, noted gap, refusal or
  missing choice. Keep raw `=` edits separate.
- Keep the existing order for task rows and selected links (`161`). Exclude only the
  handed identity from ordinary retirement, settle after successor picks and keep the
  window guard on recordings. Same-day take-back restores only an untouched postimage.
  Edited ledgers stay put.

> [!decision] running_zero = join Pass the original offer's `zero.guard` when present on
> `0` validation, commit and any retry. Never refresh it silently. In `164a` / `164b`
> validate the `joined` receipt and retain the disposition and destination in the
> take-back receipt. Test the notice, walk notice
> (`Done · joined PLAN · no new session`), successful take-back and edited-since
> messages. Keep `consumed` working for fallback and old Bob.

### 6. The card (`bob-ledger-tools`)

- In `249zb` preserve the provisional label and decode `zero.label`. In `249zc` use
  `checking today's times` for both the pending slot and its announcement on timer days.
  Refresh the footer on `acceptOffer` with Bob's label, falling back to `no session` for
  older offers. Bob supplies all windows and answers.

### 7. Tests, docs, deploy

- Update the "older executable and an open timer" case in
  `test-task-status-cycler-took-links.cjs`. Exercise task and link gestures with an old
  `bob` cold, warm from an idle offer, and after a prior timer refusal. Each closes once
  without a card or `-T`. Test executable replacement, the new card, early keys, Esc,
  footer refresh and the shared eligibility vectors.
- Add the reported ledger to the "local bob" cases. Pin `BOB_NOW` to 10:30 on the
  fixture day and have the stub return the offered answer for `1`, since literal `-T 1`
  overlaps PLAN. Exercise `0` too. Reopen each, using the task line if the link was
  consumed. Set `BOB_TOOK_TEST_BIN` to the binary from step 4.
- Docs: `docs/task-status-cycler.md` ("Any open timer suppresses the card") and the Took
  section of `docs/develop/plugin-apis.md` ("and no open timer").
- Run `npm ci` after checkout. Edit plugin code in `src/` fragments only. Run
  `npm run build`, `npm test`, `npm run validate` and `npm run docs:check`. Deploy with
  `bob plugins sync`, never with `-F`.

## Bob Mac Capture

No code change. Under `decisions:mac-capture-is-a-thin-client` its card renders Bob's
slots for one `completed` close and accepts `skipped` for `0` without checking the
disposition. It keeps its generic skip label.

## Memory

> [!decision] memory_took_decision Add `took-card-opens-while-a-timer-runs` with the
> approved source, slot and `0` rules. Cite this plan's evidence and explain the
> rejected choices, including the unselected answers for `running_links` and
> `running_zero`. Mark `closing-a-planned-task-asks-how-long-it-took` with
> `metadata.status: superseded-in-part`, `superseded_by` and a one-sentence `[[...]]`
> back-link. Do not reword its body.

> [!decision] memory_took_glossary In `took-panel`, update the eligible sources and
> "initially five minutes ending now". Explain when the first slot moves before the
> timer and when ending now is still available. Link the new decision if it was added.

After either edit run `sase memory init` and `just docs-gen`, which rebuilds the
published decision and glossary pages.

## Done when

- With a Pomodoro running, `Ctrl+Enter` on a task planned under a `()` Pomodoro opens
  the card from both the task line and its link in the daily note, and `1`, a gap slot,
  `0`, and `Esc` each leave the ledger as described.
- With no open timed row, nothing about the card has changed.
- With an older `bob`, closing during a timer works as it does today.
- Both repositories' checks pass and the plugins are synced.

Then record the return and close the bead. Say in the summary that the suspicion was
right. For Bryan's check: start a Pomodoro, press `Ctrl+Enter` on a task planned under a
later `()` Pomodoro, and see the card offer the time just before the timer.

```bash
sase bead return bob-cli-1a4 -o done -s '<one line>' -v '<how Bryan checks>' -e <commit SHA>
sase bead close bob-cli-1a4 --note "<what you verified>"
```
