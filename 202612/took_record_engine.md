---
tier: epic
title: Record past Pomodoros by task identity in bob-cli
goal: 'The internal Rust planner moves exactly one eligible task''s link and child
  notes to a new past session or consumes the link for zero, preserving all other
  retirement destinations and ordinary capture and reconcile behavior.

  '
phases:
- id: eligibility
  title: Recognize a single eligible planned task in staged notes
  size: medium
  depends_on: []
  description: 'eligibility: implement the Took predicate, effective type and clock
    lookup, and the shared Rust and Obsidian eligibility vectors.'
- id: retirement
  title: Give one completed identity a separate retirement destination
  size: medium
  depends_on: []
  description: 'retirement: extend scoped retirement and its structural planner to
    return one marked subtree for a fresh row or consume it for zero. Prove unchanged
    ordinary retirement and reconcile.'
- id: placement
  title: Share past placement and chronological insertion with the new row
  size: medium
  depends_on: []
  description: 'placement: share past preflight, overlap checks, trims and filing
    for one parsed member. Pin ordinary x= behavior and clock boundaries in tests.'
- id: assemble
  title: Compose and verify the identity-scoped Took planner
  size: medium
  depends_on:
  - eligibility
  - retirement
  - placement
  description: 'assemble: compose the staged ledger planner for both task states and
    both dispositions. Verify the bug fixture, isolation, refusals, reconcile stability
    and recomputed metrics.'
proposed_by: bbugyi200.apollo.bob-cli-109.1
proposed_with: codex/gpt-6.3-astra
parent_bead: bob-cli-109.1
create_time: 2026-12-16 16:06:49
status: done
bead_id: bob-cli-109.1.1
---

- **PROMPT:** [prompts/202612/took_record_engine.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/took_record_engine.md)
- **PARENT:** [202612/took_card.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/took_card.md)
- **BEAD:** [bob-cli-109.1.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-109/bob-cli-109.1.1.md)

# Record past time for one planned task

This child epic covers only `bob-cli-109.1`, the Rust engine in §7.1 of
`plan:202612/took_card.md`. On the inspected base `7909f7d2` there is no Took predicate,
fixture or override. The phase had no previous work notes. The three independent pieces
below have separate owners and tests. Assembly depends on all three because correctness
depends on which version of the day each piece sees.

## Contract and boundaries

An eligible close with a duration creates one new closed Pomodoro. Only the selected
link and its child notes go there. Zero consumes that link without recording time. The
ordinary fallback currently files the link under the last completed session, which can
charge a READ task to FIX. Keep that fallback for every other identity, including other
tasks completed by the same gesture.

The review choices are final. An open timed row suppresses Took, including an overdue
one. Enter defaults to five minutes and a clean digit commits immediately on the later
clients. Zero consumes. The outer epic owns publication of the two authorized decisions.
Make no memory changes here.

Keep the engine internal and callable directly by Rust tests. Leave public arguments,
token parsing, output, stale-window submission, commit and rollback plumbing,
documentation, the offer table and both clients to their assigned phases. In particular
`bob-cli-109.2` wires `-T` and owns capture's open and already-Done dispatch. No CLI,
grammar, JSON, release metadata or dependency changes here. Follow
`decisions:bob-cli-releases-ride-a-daily-train`.

Use typed inputs and results across the following boundaries. Names below are
illustrative. Keep the implementation compiled in normal builds. For helpers that only
tests can call until the next phase, scope any necessary
`#[cfg_attr(not(test), allow(dead_code))]` to the new unused items and cite their
consumer. Remove interim allowances as each caller lands. Keep the existing `justfile`
gates intact.

## Eligibility

Own `src/native/capture/took.rs`, its module registration, the queued-link scan adapter
if needed, and `tests/fixtures/took/`.

1. Accept the resolved task identity, staged task note and today's optional staged daily
   note with their paths, settings, pinned today and now, the snapshot resolver and the
   intended mode (open close or already Done today). Use `note_tasks` block lookup,
   configured status rules,
   `task_complete::{is_completable_status,is_recurring_task_line}`,
   `event_task::event_task_at` and exact tag checks. Require a real `#task` and reject
   Event Tasks, recurring rows, and `#gtd` with `#pre` or `#post`. A requirement, bank
   row, gap or unrelated checkbox cannot qualify. For already Done require a valid
   `completion` date equal to today via `task_fields`. A missing day or a day from
   another date cannot authorize a record. Check the ledger date independently of where
   the task lives.
2. Scan today's `## Pomodoros` with `capture_pomodoros::scan`. Reject **any** open timed
   entry, even with no children, multiple timers or an elapsed end. Require `Open`,
   `placeholder` and no time range. Use the direct-child
   `capture_pomodoro_start::list_queued_links` rule from Today, factoring a
   prepared-scan variant to share line and fence tables. Match plain, embedded and
   aliased links. Exclude struck links, prose, mentions, deeper notes, fences,
   Depends-On, LINKS, LINKED FROM and closed history. Count live occurrences before
   deduplication, including repeats in one placeholder.
3. Resolve with `SnapshotCloseVault` using the day as the referring file. Compare
   vault-relative path plus block ID. The capture completed set and snapshot resolver
   currently use absolute paths. Convert consistently at that boundary, including local
   links, staged files and unique basenames. Treat ambiguous targets as unresolved. Map
   the selected ledger line to `task_status_hooks::scan_pomodoros` for its exact bullet
   subtree.
4. Return the identity, 1-based source line, optional name, sibling link count,
   zero-based half-open bullet range, effective type with catalog spelling, and clock.
   Use `pomodoro_themes::suggest::effective_type_key` with the staged home resolver and
   plan defaults. It handles closed rows where `suggest_for_task` declines. Use
   `pomodoro_homes::effective_clock` and the existing counted-links rule for this one
   task. No writes or successor effects.
5. Return a typed refusal with stable strings `not_task`, `canceled`, `event_task`,
   `recurring`, `checklist`, `not_today`, `running_session`, `no_placeholder_link` or
   `duplicate_link`. Pin precedence on overlapping cases in the vectors. Already Done
   still requires one live, unstruck link.

Create `tests/fixtures/took/eligibility.json` and a README following
`tests/fixtures/event_task_close/`. Give each case a name, paths and note texts, fixed
date/time, identity, mode, any needed settings and expected facts or reason. The Rust
harness executes every case. The later Obsidian mirror copies the file byte-for-byte and
runs every case except explicit `rust_only` cases. Document indexing and what requires a
Rust-only resolver. Exercise every reason and exclusion above, named and unnamed
placeholders, both modes, same ID in another note, aliases resolving to one task, no
day, wrong completion day, inherited types, explicit clock tags and typed defaults.

Apply `decisions:today-is-read-from-the-ledger`,
`decisions:event-task-links-close-by-the-clock`,
`decisions:task-reqs-are-met-with-their-task`,
`decisions:off-clock-follows-tag-then-note-default` and
`decisions:off-clock-note-defaults-filter-by-task-type`.

## Retirement

Own `src/native/task_complete/retirement.rs`, its exports and tests, and
`src/native/task_status_hooks/{structure,model,pomodoro}.rs` as needed.

1. Extend `retire_completed_links` and `plan_structural_changes` with an optional
   override, keeping ordinary callers on the no-override path via wrappers or explicit
   `None`. Carry one resolved identity, validated source range and destination
   (`FreshRow` or `Consume` with clean task text). Check the range and link identity
   against the current model. Fail closed on a missing, changed, struck or non-dedicated
   source. Require that the identity belongs to the retirement set. Never silently fall
   back.
2. Keep the fresh row **outside the ledger until retirement finishes**. The current
   structural plan has one `target_entry` and one destination dedupe set. Reserve the
   selected subtree before ordinary move selection. Route it to a separate returned
   block and remove its source exactly once. Compute ordinary destinations and dedupe
   from the original entries, excluding the reserved move. Avoid processing descendants
   twice or sending other occurrences of the selected identity through fallback. Sibling
   links and prose, including references to the same task, stay out of the new row.
   Preserve normal move, strike, dedupe and cleanup reporting for other tasks.
3. Use the existing token edits and indentation helpers to return one direct child
   `🍅 ~~[[…]]~~` with its original target, alias and authored children. For this move
   strip the embed and force the single marked retired token. Ordinary marker provenance
   deliberately leaves embeds unmarked. Preserve that behavior outside this override.
   Never dedupe the fresh record against a previous session containing the same task.
4. For zero, reuse the blocked consumption logic with `keep_notes`, `only_emptied` and
   `kept_notes_display_text`. Limit the helper to the selected bullet, since its normal
   identity-wide pass can strip prose. Replace a parent link with clean text when it has
   notes, otherwise delete it. Return no record block. Never also strike or relocate the
   link.
5. Run only-emptied cleanup against aligned entry ordinals before insertion. Preserve
   sibling notes, nonblank indented prose, unrelated empty entries and recorded time.
   Guard the selected source when only prose remains, since `has_child` counts list
   items. Return explicit source removal information by line, independent of repeated
   identical headings.

Test both destinations with aliases, embedded links, child notes and continuations,
same-name placeholders, a prior same-task record, a live sibling and another completed
identity. Test ordinary fallback both with and without an existing destination. Pin a
no-override reconcile snapshot and run existing structure, retirement and consumption
tests unchanged. Keep the actual dedupe argument in `sync.rs` (currently true) despite
the old retirement comment. Apply `decisions:consumption-keeps-notes-and-recorded-time`
and `decisions:task-lanes-are-sticky`.

## Placement

Own `src/native/capture/pomodoro_past.rs` and its focused tests. Keep the existing `x=`
orchestration in `capture/plan.rs` in its original order.

1. Expose a side-effect-free single-member planner on an already parsed
   `PomodoroPastSpec`, the staged day, today/now and windows already recorded in the
   batch. Use the existing stack metadata and `compute_preflight` or
   `compute_pinned_preflight` (including `compute_clock_preflight` and
   `pomodoro_timeline`), then `preflight_overlaps`. Return window, pin, trims and errors
   suitable for execution and later offer previews. Keep rounded five-minute arithmetic,
   both clocks, occupied time through now, future rows, same-batch guards, and all
   existing repair restrictions. A clock pin identifies the gap edge even after row
   numbering changes.
2. Factor a pure text transformation from `stage_trim_plans` for use before retirement.
   Keep trim line numbers stable. Share the insertion logic in `file_recorded_block`
   using `ledger_place::closed_insert_at` on the remaining ledger. Accept a completed
   block for direct insertion and return its filed line. Preserve CRLF, final newline,
   ties, continuation remapping and existing `x=` error ordering. No selection of a
   placeholder by name or position and no `record_one_member` close effects in this
   mode.
3. Test ending now, tail placement, a `~HHMM` gap, `!` trim versus refusal, occupied
   on/off-clock windows, protected earlier batch windows, a valid `2355-0000` and
   refusal before midnight. Test insertion before, between and after completed blocks
   and into a ledger with only open entries. Run the unchanged past, clock, segment and
   link suites.

Apply `decisions:gap-fill-tokens-pin-the-clock` and
`decisions:gap-notes-follow-their-stretch`. Preserve
`decisions:named-clock-pins-record-their-placeholder` for ordinary `x=`. The explicit
Took identity is the approved exception to placeholder reuse.

## Assemble and verify the planner

Compose the three pieces in `capture/took.rs` or a submodule. Add direct Rust tests.
Keep the staged link resolver in `capture/task_complete.rs` shared by exposing or
factoring `compute_link_statuses` as needed.

1. Accept zero or one parsed past answer. Keep eligibility and window planning
   independently callable for previews. For an open task retain the pre-close facts. At
   application use the current post-successor day with all completed identities and live
   inserted links. Reconfirm the unique source by identity and derive fresh coordinates
   before moving anything. The already-Done-today path handles only this identity and
   the ledger, without rerunning recovery, offers, task closes or task writes. A second
   settle with no live link cannot add a row.
2. For a recording, gate a supplied name through the existing configured name check.
   Derive the row name with `agree::settle_closed` over just the selected task's worked
   type, using the supplied valid name or placeholder as the starting name and the
   placeholder as fallback. Handle an unnamed source, including a typed task under it.
   Apply trims to the same snapshot, retire with `FreshRow`, then file the new block
   using the member's canonical range and `set_ledger_clock`. For zero skip time
   planning entirely and retire with `Consume`.
3. Preserve capture's touched-entry agreement for surviving open entries through
   `apply_type_agreement` or the shared `agree_ledger_entries` applier. Return the
   proposed day text, ordinary retirement result, moved or consumed disposition, source
   metadata, optional filed row (line, name, clock, minutes and window) and trim
   information. Use local postimages so refusals leave the input unchanged. Leave task
   close dates and minutes with their existing owner, independent of the record window.

Use `decisions:open-pomodoro-names-follow-task-links`,
`decisions:pomodoro-names-are-configured-types`,
`decisions:off-clock-pomodoros-count-apart`,
`decisions:task-lines-carry-birth-and-close-minutes`,
`decisions:unblocked-tasks-are-offered`, `decisions:close-selections-list-explicitly`
and `decisions:gap-time-is-read-from-the-ledger`.

Pin the parent's §1 regression with the dev link initially live beside the job link
under READ. At 14:53 answer `1` must produce these exact ledger bytes.

```markdown
- [x] (**1345-1355** [t:: 10m]) — FIX
  - ~~[[sase#^fix-stranded-escalate]]~~
- [x] (**1450-1455** [t:: 5m]) — READ
  - 🍅 ~~[[dev#^ref-claude-reset-support-request]]~~
- [ ] () — READ
  - [[job#^ref-paperclip-founding-engineer]]
```

Reparse the result through the real ledger readers, day-span engine and task
attribution. Expect 15 Worked minutes, 55 Gap minutes, 10 FIX and 5 READ, with the five
credited to dev alone. Repeat with an off-clock dev task for `[off:: 5m]`, 10 Worked and
the same occupied span. Run reconcile twice on a matching temporary vault and check for
no duplicate or movement. Use real task settings and fixed dates. Include these
additional end-to-end cases in the direct tests.

- Sole link removes its source. Sibling prose or a newly linked successor keeps it.
  Child notes move intact. A simultaneous second completion follows the old fallback
  even when the new row would be last.
- Zero with and without notes, on both task paths, never writes a session. Already-Done
  settlement leaves task text and the gesture minute untouched.
- Exercise a trim, clock pin, midnight boundary, overlap refusal, and a changed or
  duplicate source. Prove no partial trim or removal on refusal.

## Verification and landing

The affected existing lane is `capture --dry-run`. There is no new per-key call in this
phase. Reuse prepared scans and staged lookups, with no vault walk per task or option.
Per `decisions:capture-keystrokes-have-latency-budgets`, compare before/after warm
release binaries on the same fixture for ordinary `!note:id` and `x=` previews. Use
`scripts/dev/bench_capture` for the shared dry-run baseline and its timing method for
these specific drafts. Record p50/p95, host and sample counts. Investigate any
regression over 20% before landing. The Mac settled-preview budget is 150 ms p95. Local
measurements cannot certify Mac acceptance. The outer offer phase measures the new lane.

Run focused Rust tests in each phase. At integration run `cargo test --lib took`,
`cargo test --lib task_complete`, `cargo test --lib task_status_hooks`,
`cargo test --test cli capture::pomodoro_past`,
`cargo test --test cli capture::task_complete` and `just check`. Use the SASE monitor
workflow for long gates. Compare any suspected existing failure on the clean base.
Record independently reproducible base failures and other discoveries as
`PROPOSED FOLLOW-UP:` notes on the assigned phase, including any existing tracking ID.
Create no task beads.

Each worker verifies and closes only its own assigned phase after checking its epic
symbols. The child epic's land agent verifies the combined result and records the
evidence for `bob-cli-109.1`. Before closing that assigned phase run
`sase bead epic-symbols bob-cli-109.1`, resolve any leftovers or re-key them to a
still-open bead, then use
`sase bead close bob-cli-109.1 --note "<verified checks and outcomes>"`. Leave
`bob-cli-109` and all other ancestor plan beads to their own land agents.
