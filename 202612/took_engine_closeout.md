---
tier: tale
title: Preserve staged task identity and authored prose when recording Took time
goal:
  Settle both Took answers against capture's real staged notes without losing prose,
  verify attribution and reconcile stability, then close bob-cli-109.1.1 and its parent
  phase bob-cli-109.1.
size: medium
proposed_by: bbugyi200.apollo.bob-cli-109.1.1.land
proposed_with: codex/gpt-6.3-astra
bead: bob-cli-109.1.1
create_time: 2026-12-17 00:21:42
status: wip
---

- **PARENT:**
  [202612/took_record_engine.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/took_record_engine.md)
- **BEAD:**
  [bob-cli-109.1.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-109/bob-cli-109.1.1.md)

# Finish the Took engine and land bob-cli-109.1.1

The four implementation phases are closed. Finish the defects and missing evidence below
in one Rust change, then complete the landing yourself. The approved contracts are
`plan:202612/took_record_engine.md` and §5 and §7.1 of `plan:202612/took_card.md`. Read
them through `sase artifact read`. The land audit and both follow-up outcomes are on
`bob-cli-109.1.1`. It covers only the internal engine. Leave `-T`, output, submission,
offers, clients, docs and memory to the outer epic. Keep the settled decisions. Any open
timer suppresses Took, zero consumes, and the later clients default Enter to five
minutes and commit clean digits immediately.

## Use capture's actual staged inputs

In `src/native/capture/task_complete.rs`, `complete_existing_task` builds an absolute
completed set and `compute_link_statuses` resolves absolute paths. In
`capture/took/assemble.rs` the override is vault-relative. With capture's values the
membership check in `task_complete/retirement.rs` fails. Passing a relative set to
`compute_link_statuses` instead loses Done links. Today's assembly tests supply
handwritten relative maps and miss both failures.

- Give the internal settle path a tested adapter from the staged capture planner.
  Resolve statuses using the absolute set first, then normalize the completed set and
  all resolved status paths consistently at the Took boundary. Keep raw references,
  aliases and block IDs. Check membership by full identity. Keep the ordinary capture
  path unchanged. For already Done today use only the selected completed identity and
  leave other tasks and unrelated links alone. No recovery, offer or task writes.
- Use the full staged overlay for eligibility, inherited type and clock, and surviving
  open-entry agreement. The current two-note reconstruction drops staged policy and
  successor changes. Retain pre-close task facts separately from current post-successor
  text, including when the task lives in the daily note. Reuse the snapshot resolver and
  prepared scans. Reconfirm the unique live source on the current ledger before
  retirement. Keep previews independently callable and errors free of writes.
- In `capture/took.rs`, report other links as siblings. The current count includes the
  selected link. Pin zero for a sole link and one for the dev/job example. Align
  `tests/fixtures/took/eligibility.json` and document the counts and one-based lines
  versus zero-based half-open ranges in its README before the client mirror. Keep the
  task line, placeholder headline and moved bullet range distinct. Expose enough
  original placeholder metadata to identify its removal even under repeated names.
  Remove stale phase allowances or narrow them to pending consumers `bob-cli-109.2` and
  `bob-cli-109.3` as needed. Keep the justfile gates intact.

## Preserve the whole surviving entry

Add this regression for both a past answer and zero. The last line has two leading
spaces and no bullet marker.

```markdown
## Pomodoros

- [ ] () — READ
  - [[dev#^id]] remember the alumni list
```

After the selected link leaves, the empty-entry plan includes the entire header and
paragraph range. The override guard in `task_complete/retirement.rs` rescues only the
header. The lander reproduced the lost paragraph in an isolated Rust probe. Decide
whether to preserve the entry as a unit before deleting any of its lines. Match updated
entries to originals by ordinal and report original line numbers accurately even when
earlier removals shifted the entry. Test identical headers, an unrelated empty entry,
CRLF and no final newline through the whole settle. Keep ordinary retirement and
reconcile behavior unchanged.

Keep the reserved subtree separate in `task_status_hooks/structure.rs`. Share the
per-bullet keep-notes logic with blocked consumption for zero, preserving child
paragraphs and clean task text. Never run identity-wide consumption over prose. Check
that other completed identities still use the original fallback and that a stale source
cannot silently fall back. Preserve chronological filing, existing placement checks and
the ordinary named `x=` path.

## Prove the repaired paths

- Test the adapter with a real `CaptureBatchPlanner` and `compute_link_statuses` in a
  scratch vault. Include the absolute dev/job case, a second completion, a staged
  inherited clock or type override, and an inserted successor whose staged type differs
  from disk. Check the surviving entry's name and the new row's single marked link.
  Exercise already-Done zero with child notes and an existing `[closed_at::]` minute.
  Verify ledger-only settlement, no duplicate on retry, and no mutation on refusal.
- Replace the substitutes in `capture/took/assemble.rs`. The test called
  `settled_day_survives_reconcile_twice` calls scoped retirement twice. Write the exact
  §1 postimage with matching Done dev and open job notes and real task settings to a
  temporary vault. Run production reconcile twice at a fixed date through
  `task_status_hooks::run` or its sync entry point. Assert no movement or duplicate on
  either pass. Pin an ordinary no-override reconcile snapshot using its actual dedupe
  setting of true. Replace the test-only `attribute_closed_minutes` arithmetic with
  `pomodoro_homes::counted_session_links` and `closed_session_task_credit` on the filed
  ledger. At 14:53 expect 1450–1455 READ, five minutes to dev alone, 10 FIX, 15 Worked
  and 55 Gap. Off-clock dev keeps the span and 55 Gap with 10 Worked and five off-clock
  minutes.
- Run `cargo test --lib took`, `cargo test --lib task_complete`,
  `cargo test --lib task_status_hooks`,
  `cargo test --lib native::capture::pomodoro_past`,
  `cargo test --test cli capture::pomodoro_past`,
  `cargo test --test cli capture::task_complete` and `just check`. Use the SASE monitor
  for long gates, carrying the remaining landing instructions forward. Compare suspected
  unrelated failures on a clean base and record the evidence. Do not run
  `just check-full`.
- Complete the unmeasured ordinary `capture --dry-run` comparison. Use warm release
  binaries before the engine (`fa73a6ed`, parent of `039b70a9`) and with the repair on
  the same fixture. Use `scripts/dev/bench_capture` for a shared dry-run baseline and
  its timing method for successful ordinary `!note:id` and `x=` drafts. Warm each
  binary's caches and interleave samples. Record host, sample counts and p50/p95 for
  both. Investigate and resolve reproducible regressions over 20% before landing. The
  Mac settled-preview budget is 150 ms p95. Label local results as local. No new
  per-keystroke call or vault walk per option.

## Governing decisions

Eligibility and staged timing follow `decisions:today-is-read-from-the-ledger`,
`decisions:event-task-links-close-by-the-clock`,
`decisions:task-reqs-are-met-with-their-task`,
`decisions:bob-owns-recurring-occurrence-spawn`,
`decisions:off-clock-follows-tag-then-note-default`,
`decisions:off-clock-note-defaults-filter-by-task-type` and
`decisions:off-clock-pomodoros-count-apart`. Regular recurring completion now spawns the
next occurrence. Took still excludes recurring tasks.

Preserve `decisions:consumption-keeps-notes-and-recorded-time`,
`decisions:task-lanes-are-sticky`, `decisions:open-pomodoro-names-follow-task-links`,
`decisions:pomodoro-names-are-configured-types`,
`decisions:unblocked-tasks-are-offered`,
`decisions:task-lines-carry-birth-and-close-minutes` and
`decisions:close-selections-list-explicitly`. Verify placement against
`decisions:gap-fill-tokens-pin-the-clock`, `decisions:gap-notes-follow-their-stretch`,
`decisions:gap-time-is-read-from-the-ledger` and
`decisions:named-clock-pins-record-their-placeholder`. Only Took selects by identity.
Apply `decisions:capture-keystrokes-have-latency-budgets` and
`decisions:bob-cli-releases-ride-a-daily-train`. Leave release files alone.

## Finish the landing in this turn

No land agent resumes after this tale. Close with the verified changes in the working
tree, without waiting for this work's commit, SHA, push or CI.

1. Recheck the four closed phases, audit notes and any new drift after `45f4f4f3`. Run
   `sase bead epic-symbols bob-cli-109.1.1`. Resolve every exemption or re-key it only
   to a still-open bead that needs it. Repeat until clear.
2. Run `sase bead close bob-cli-109.1.1 --note "<verification>"` with actual repair,
   integration, test and timing evidence. Include both proposal outcomes from audit
   note 1. Phase 3's lint was fixed in `e9a7bb4d` and phase 4's stale recurring
   assertion in `d7a2059d`. No new task is needed for either. Resolve any named
   unfinished descendants or remaining entries and retry normally. Never force
   successful nested closure.
3. Run `just symvision` if available and record its absence otherwise. Use
   `sase repo open plans` with a reason and update only the frontmatter status to `done`
   in `202612/took_record_engine.md` in that checkout. Verify the change.
4. Run `sase bead read bob-cli-109.1.1 -r "Need the parent link"` and read
   `bob-cli-109.1` again. Verify that the repaired engine meets §7.1 of
   `plan:202612/took_card.md`. The parent phase's unexplained no-commit note was from
   its planning handoff. Cite the child implementation and verification. Run
   `sase bead epic-symbols bob-cli-109.1`, resolve or legitimately re-key any entries,
   then `sase bead close bob-cli-109.1 --note "<what you verified>"` with that evidence.
   Leave `bob-cli-109` and its plan to the waiting outer land agent. Finish through
   `/sase_final`.
