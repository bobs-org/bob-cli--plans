---
tier: tale
title: Stop x closes from leaving empty Pomodoro placeholders
goal:
  Closing today's last Pomodoro with `x` never leaves an empty `- [ ] () — NAME` stub,
  while `x =` chains keep working.
size: medium
decisions:
  standalone_start:
    ask:
      Should a later, separate bare `=` start the closed session again when no
      placeholder is planned?
    choices:
      refuse:
        Only same-capture `x =` chains restart it; a later separate `=` still refuses
      restart:
        A bare `=` with no open placeholder restarts the latest closed non-MEET session
    default: refuse
    why:
      '`=` keeps meaning "start what is planned"; its error already teaches `=<name>`'
    answer: refuse
  obsidian_close:
    ask:
      Should Obsidian's Ctrl+Enter close also stop leaving the empty stub on the last
      entry?
    choices:
      capture_only:
        Only bob capture changes; Ctrl+Enter keeps the stub its cursor lands in
      both:
        Ctrl+Enter also stops creating it; adds a bob-plugins change and plugins sync
    default: capture_only
    why: The task names `x`/`x=`; in the editor the cursor lands in that stub
    answer: both
  decision_record:
    ask:
      Add a decisions record stating that a close creates a continuation only when links
      carry?
    memory:
      - decisions
    default: false
    answer: false
proposed_by: bbugyi200.athena.1ln
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-09 12:57:24
status: wip
---

# Fix `x` closes so they never leave an empty Pomodoro

Bead/task: `~/bob/bob.md` `^fix-x-empty-poms` — "Fix `x`/`x=` captures so empty pomodoro
are never left in the daily file!" ("This seems to happen when closing the last task
that has a task link in today's daily file.")

## Root cause (reproduced)

On 2026-12-09 the running `- [ ] (**1230-1255** [t:: 25m]) — PLAN` was the **last**
entry in `## Pomodoros`. Closing it with `x* apollo research (single agent)` (park the
one link, log one entry) left:

```markdown
- [x] (**1230-1235** [t:: 5m]) — PLAN
  - 🍅 [[sase_blog_v1_draft#^plan-next-step]]
    - apollo research (single agent)
- [ ] ## () — PLAN
```

Replaying that draft with `bob capture` (bob 0.8.0, `BOB_NOW=2026-12-09T12:35:30-05:00`)
against a scratch copy of the vault at the pre-close snapshot reproduces it exactly, in
the same write. The human output says
`next: PLAN (created) at line 76 · carries 0 links`. Plain `x` (link carried) is fine.
The empty case is a close of the last entry where nothing carries (all links parked,
completed, dropped, or no links).

The code is `plan_ledger_close_with_parked` in
`src/native/capture_pomodoro_close/ledger.rs`:

```rust
let should_create = !carried_lines.is_empty() || later_entry.is_none();
...
if carried_lines.is_empty() { output_lines.push(EMPTY_SUB_BULLET.to_string()); }
```

`docs/capture.md` states the same contract: "created iff something is carried or no
later entry follows; with nothing carried the placeholder gets a `\t- ` stub."

Facts that shape the fix:

- **`x=` is already correct.** The record path (`LedgerClosePolicy::Record` →
  `plan_record_ledger_close`, same file) creates a continuation only when links carry,
  and the docs say "when nothing carries, Bob leaves no empty replacement placeholder."
  It needs only regression coverage.
- **One planner serves every capture close.** `plan_pomodoro_close` →
  `plan_pomodoro_close_for_entry(…, LedgerClosePolicy::Ordinary)` in
  `src/native/capture_pomodoro_close/linked_tasks.rs`. Its callers in
  `src/native/capture/pomodoro_close.rs` are `plan_pomodoro_close_item` (whole-item `x`,
  `Nx`, the `x0` close branch), `plan_pomodoro_close_link_item` (`@route:id=x`), and
  `plan_pomodoro_close_task_item`. One rule change covers all of them.
- **The stub has exactly one real consumer: the session-switch chain.** `x =` (or `x`,
  blank line, `=`) is a documented idiom, and the start-override warnings teach "capture
  `x =` to close it first". When the closed entry was last, that `=` starts the stub.
  Without it, a bare start refuses:
  `no future Pomodoro to start: today's ledger … has no open - [ ] () placeholder`
  (`plan_pomodoro_start_item`, `src/native/capture/pomodoro_start.rs`, the
  `unnamed_start_target_with(...) else` branch).
- **Other gestures don't need the stub.** Link and task captures with no open entry
  already create a typed `— T` entry (verified: `→ new Pomodoro CHORE · default type`).
  Successor picks already create the same-name continuation when needed (§12.3; see
  `decisions:unblocked-tasks-are-offered`).
- **Today's `x =` chain leaves noise of its own.** The started session keeps the stub's
  blank child: `- [ ] (**1235-1300** [t:: 25m]) — PLAN` + `\t- `, and that blank bullet
  survives under the row after it closes. A fresh `=plan` writes a childless started
  row.
- **Mac Capture needs no change.** It decodes `pomodoro_close.next_pomodoro` with
  `decodeIfPresent`, so a `null` next session is already supported
  (`decisions:mac-capture-is-a-thin-client`).

## Design

### 1. A close creates a continuation only when links carry

In `plan_ledger_close_with_parked`, drop the `|| later_entry.is_none()` trigger:
`should_create = !carried_lines.is_empty()`. Then `carried_lines` is never empty when
creating, so remove the `EMPTY_SUB_BULLET` branch and the now-unused constant. Keep
everything else as it is: MEET last-placement (`meet_continuation_anchor_end`), names
(R6 narrow/shed), deferred carry, and later-entry reporting.

When no later entry exists, nothing carried, and the old rule would have created one,
`next_pomodoro` is `None`. JSON then reports `pomodoro_close.next_pomodoro: null`, and
the human `next:` line is omitted. Both paths already exist, for `x=`.

This leaves `plan_ledger_close_with_parked` and `plan_record_ledger_close` differing
only in MEET last-placement. Do not merge them in this change; a short comment noting
the remaining difference is enough.

### 2. Same-capture chains keep working: a skipped continuation, materialized on demand

When rule 1 skips a continuation that the old rule would have created (no later entry,
nothing carried), record what would have been written:

- Add `skipped_continuation: Option<String>` to `LedgerClosePlan`. It holds the exact
  headline `format_named_placeholder_line(name)` or `- [ ] ()`. Thread it through
  `PomodoroClosePlan`/summary as needed.
- After each ordinary close item stages its plan, store it batch-scoped on
  `CaptureBatchPlanner` (`src/native/capture/batch.rs`), keyed by the day file:
  `set_skipped_continuation` / `take_skipped_continuation`. A later skipping close
  overwrites it. It is never written on its own and is dropped at batch end.
- In `plan_pomodoro_start_item`, check the hint before returning the
  `no future Pomodoro to start` error. This covers the unnamed whole-item start (`=`,
  `=<X>`, `=~K`). If the planner holds a skipped continuation for this day file:
  1. Take it.
  2. Insert the headline line alone, with no `\t- ` child, directly after the last
     completed entry's block in the staged day text. Since the closed entry was last,
     that is the slot the old continuation occupied.
  3. Re-scan, then continue down the existing unnamed start path unchanged: drop plan,
     `start_existing_pomodoro_entry`, MEET rule, default fit.

  No type-vocabulary check runs: bob is re-emitting its own continuation name, not
  minting one (`decisions:pomodoro-names-are-configured-types` governs user-authored
  mints).

- Report the materialized entry as created by the start item. Set
  `created_pomodoro: true` and push a created `Started` block ref. Mirror how the
  named-start create path reports it
  (`PomodoroBlockRef::created(PomodoroBlockRole::Started, …)` near
  `pomodoro_start.rs:2094`). The batch `pomodoro_blocks` then reports one created,
  started block, as it did before, without the old `next` role.

Net effect: `x =` on the last entry writes `- [ ] (**1235-1300** [t:: 25m]) — PLAN` with
**no** blank child. That matches a fresh `=plan` start and drops today's blank bullet.
With a later entry, `x =` behaves exactly as before.

Unnamed `x=` (`resolve_member_target` in `src/native/capture/pomodoro_past.rs`) does
**not** consume the hint. After a last-entry `x` in the same capture, it now refuses
with its existing `no future Pomodoro to record; name one: x=build`. Recording the
just-closed name again from a phantom placeholder was accidental. Document this.

> [!decision] standalone_start = restart Also handle the case with no hint. When a bare
> start finds no open untimed placeholder and the planner holds no skipped continuation,
> find the latest-ending completed **non-MEET** entry in today's ledger. Insert
> `- [ ] () — NAME` (or `- [ ] ()` when it is unnamed) after the last completed block
> and start it through the same path. Report it as created. Apply the same
> configured-types check that an `=name` again start applies (refuse with that error
> when it fails). If no qualifying completed entry exists, keep today's refusal.
> Document this in the bare-start sections of `docs/capture.md` and
> `docs/reference/capture-syntax.md`. Add CLI tests: separate `x` then `=` restarts the
> name; the MEET-only ledger refuses; a mixed name outside the configured types refuses.

> [!decision] standalone_start = refuse No change beyond the hint. A later, separate
> bare `=` refuses with today's message. Pin that with a CLI test, and say so in the
> docs next to the close contract.

### 3. Leave everything else alone

- `x0` reset (un-start a note-free session) stays as it is: it deliberately keeps the
  session planned.
- User-authored empty placeholders (the daily template's `- [ ] ()`, an Obsidian stub)
  are never touched. Capture removes only what it would have created.
- Reconcile, gcal, and other writers are unchanged; none of them writes stubs.
- Do not edit the live vault: Bryan already deleted the 2026-12-09 stub.

### 4. Obsidian Ctrl+Enter (per `obsidian_close`)

> [!decision] obsidian_close = both In bob-plugins, open the repo with `/sase_repo`
> (`plugins/task-status-cycler/src/060-pomodoro.js`, the close planner around
> `const isLastPomodoro = nextPomodoroLine === null;`). Set
> `shouldCreatePomodoro = copyableBulletLines.length > 0`, keep MEET placement, and
> leave `cursorTargetLine` on the closed row when nothing is created. Drop the
> now-unused `EMPTY_POMODORO_SUB_BULLET_LINE` use there only if nothing else needs it
> (`getPomodoroBulletToggle` still does). Update that plugin's tests and docs. Then run
> `npm run build`, `npm test`, `npm run docs:check`, and finally `bob plugins sync`,
> following the repo's CLAUDE.md sync-refusal rules.

> [!decision] obsidian_close = capture_only No bob-plugins change. In `docs/capture.md`,
> next to the close contract, note that Obsidian's Ctrl+Enter still creates its editor
> stub on the last entry.

## Implementation steps

1. **Ledger rule.** Edit `src/native/capture_pomodoro_close/ledger.rs` as in Design 1
   and 2: the `should_create` change, removing the `EMPTY_SUB_BULLET` path, and the new
   `skipped_continuation` field. Fix the module unit tests:
   - Rewrite `unnamed_empty_last_entry_creates_placeholder_and_stub` in
     `capture_pomodoro_close/tests.rs` so it asserts no placeholder is written, with
     `skipped_continuation == Some("- [ ] ()")`.
   - Update `selection_tests.rs` (e.g. the `next.expect("next")` / `created` assertion
     near line 1224) wherever it pins a created empty continuation.
2. **Batch hint.** Add the planner field and accessors in `src/native/capture/batch.rs`.
   Set the hint in the three close items in `src/native/capture/pomodoro_close.rs` after
   their plan stages. Do not set it when successor logic created the continuation
   (`name_successor_continuation` / `closing_context_for`), because an open placeholder
   then exists.
3. **Start fallback.** Edit `plan_pomodoro_start_item` in
   `src/native/capture/pomodoro_start.rs` as in Design 2: materialize, re-scan, start,
   and report as created. Implement the `standalone_start` branch you were given.
4. **Obsidian.** Only if `obsidian_close = both`; see section 4.
5. **Docs** (contract and reference pages, per `docs.md` memory: behavior changes go to
   the contract/reference plus any guide step made wrong):
   - `docs/capture.md`:
     - The close contract paragraph near "created iff something is carried or no later
       entry follows": rewrite it to "created iff something is carried". Explain that
       `next_pomodoro` is `null` when nothing carries and no later entry follows.
     - The `x =` / session-switch idiom text: a same-capture bare start re-creates and
       starts the closed session's continuation when nothing is planned, with no blank
       child.
     - The unnamed `x=` after a last-entry `x` refusal.
     - The `standalone_start` branch's behavior.
     - The `x0`/bare-start error tables, if they cite the stub.
   - `docs/reference/capture-syntax.md`: the `x`, `x =`, and `=` rows.
   - Grep `docs/` for `\t- \` stub`, `no later entry`, and `carries 0
     links`and fix any stale claims.`docs/task-dependencies.md`'s "a lone `\t- ` stub is
     replaced" stays: user stubs still exist.
   - Run `just docs-check`.
6. **Memory.** Only if `decision_record` is yes: use `/sase_memory_write` to add the
   `decisions` strand `close-leaves-no-empty-continuation`. Its content:
   - **Claim:** a close creates a continuation only when links carry; same-capture
     starts materialize the skipped continuation.
   - **Why:** the 2026-12-09 repro; `x=` already did this.
   - **Cost:** separate `=` after `x` behaves per the chosen `standalone_start` branch.
   - **Reopens when:** a gesture needs an empty planned slot again.
   - **Evidence:** this plan and the fix commit.

   Then run `sase memory init`.

## Tests (add or update; all must pass)

CLI tests live in `tests/cli/capture/pomodoro_close.rs` (and the start tests next to
it):

- **The bug, pinned.** Last entry with one link, `x*` (park) plus an inline log: the
  closed row is written and no `- [ ] () — NAME` follows. JSON
  `pomodoro_close.next_pomodoro` is `null`, and human output has no `next:` line.
- The same with `x!1` (complete the only link) and with a link-less running session
  (unnamed and named).
- **Unchanged when something carries.** Last entry with a carried link: the continuation
  holds the link, with no blank child. A deferred `#` link is carried the same way.
- **Unchanged with a later entry.** Nothing carries and a later placeholder exists:
  `next_pomodoro` reports that later entry, `created: false`.
- **Session-switch chain.** `x =` and `x` + blank + `=` on the last entry start
  `- [ ] (**HHMM-HHMM** [t:: 25m]) — NAME` with no child. `x =3` keeps its timing.
  `x =~1` on an empty continuation refuses exactly as dropping from an empty lineup does
  today; check today's behavior first and keep it.
- **Chain with an intervening typed placeholder.** `x`, then `@route:id Foo #fix`, then
  `=` starts FIX and leaves no PLAN stub behind.
- **Unnamed `x=` after a last-entry `x`** in one capture refuses with
  `no future Pomodoro to record; name one`.
- **Successor pick on a completing last-entry close** (`--pull-in`) still lands the
  successor in a created same-name continuation, with no blank child.
- **`x=` regression.** An `x=` that reuses the last placeholder and carries nothing
  leaves no continuation (likely already covered; extend if not).
- **The `standalone_start` branch tests** from Design 2.
- **Dry-run.** `bob capture -d -- 'x* log'` on the last entry previews no created next
  session.

Many existing expectations pin the old stub, especially in
`tests/cli/capture/pomodoro_close.rs`. Run the whole suite and update every expectation
whose only diff is one of these: an unclaimed `- [ ] () — NAME` + `\t- ` continuation
disappearing, `next_pomodoro` becoming `null`, the `pomodoro_blocks` "next" block
disappearing, or a chain-started row losing its blank `\t- ` child. Any other diff is a
regression to investigate, not to re-bless.

## Lane cost (required by `decisions:capture-keystrokes-have-latency-budgets`)

The change runs on the `capture --dry-run` lane for close and start drafts. It adds O(1)
batch state and one scan only on the refusal path, so the expected cost is nil. Prove
it:

- Build release binaries before and after.
- Run
  `scripts/dev/bench_capture -b <before> -b <after> -o dry-run-start,dry-run-plain,dry-run-link -r 5`
  with `BOB_DIR` set to the tracked vault.
- Time `bob capture -d -- x` and `bob capture -d -- 'x ='` (10 runs each, both binaries)
  on a scratch copy of the vault with a running last entry.
- Put the numbers in the commit body. A regression above 20% blocks landing.

## Verification

- Run `just fmt`, `just lint`, `just test`, and `just docs-check`, all green.
- Run a manual end-to-end check on a scratch copy of the vault (never the live vault):
  1. Recreate the 2026-12-09 pre-close state: day note, `sase_blog_v1_draft.md`, and
     `bob.md` from vault commit `280b75a1c`.
  2. Run
     `BOB_NOW=2026-12-09T12:35:30-05:00 bob capture -b <scratch> -- 'x* apollo research (single agent)'`.
     Confirm the ledger ends with the closed PLAN block and no placeholder.
  3. Run `'x* apollo ='` on a fresh copy. Confirm it starts `— PLAN` 1235-1300 with no
     child.
- **Release hygiene** (`decisions:bob-cli-releases-ride-a-daily-train`): never edit the
  `Cargo.toml` version or `CHANGELOG.md`. Use a `fix(capture)!:` subject, because
  `pomodoro_close.next_pomodoro` becomes `null` on a last-entry close, and a later bare
  `=` changes behavior under either `standalone_start` branch.
- No bob-mac-capture change. Its existing `decodeIfPresent` handling of `next_pomodoro`
  covers the `null` case (`decisions:mac-capture-is-a-thin-client`).

## Governing decisions

- `decisions:capture-keystrokes-have-latency-budgets`: lane cost with bench before and
  after.
- `decisions:mac-capture-is-a-thin-client`: behavior lands in bob; the Mac app needs no
  change.
- `decisions:unblocked-tasks-are-offered`: successor picks still create their
  continuation when needed.
- `decisions:pomodoro-names-are-configured-types`: the hint re-emits bob's own name
  without a mint check; the `restart` branch applies the `=name` again-start check.
- `decisions:named-clock-pins-record-their-placeholder`: `x=` placeholder reuse is
  untouched.
- `decisions:bob-cli-releases-ride-a-daily-train`: no version or changelog edits; `!`
  subject.
