---
tier: tale
title: Finish Gap Note following and close bob-cli-tv
goal:
  Gap Notes follow only their own remaining stretch, preserve authored bytes, and meet
  the capture cost contract; verify and close bob-cli-tv.
size: medium
proposed_by: bbugyi200.athena.bob-cli-tv.land
proposed_with: codex/gpt-6-astra
bead: bob-cli-tv
create_time: 2026-12-03 15:53:25
status: done
---

- **PARENT:**
  [202612/gap_notes_follow_their_stretch.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/gap_notes_follow_their_stretch.md)
- **BEAD:**
  [bob-cli-tv](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-tv/README.md)

# Finish Gap Note Following and Close bob-cli-tv

## Outcome and scope

Finish the remaining correctness and verification work for epic `bob-cli-tv`, then close
that epic in this coding turn. This tale has no land agent. Its final step owns the epic
close, symbol cleanup, and original plan status update; none of those steps waits for
this work's commit SHA, push, or CI run.

The approved contract is `plan:202612/gap_notes_follow_their_stretch.md`. All three
phases are closed, but the landing source audit found gaps in the implementation. This
is bounded repair of `gap_notes/follow.rs`, `gap_notes/write.rs`, their capture/CLI
callers, and focused regression coverage. Do not redesign Gap Notes or change the
accepted product rule.

## Evidence inherited from the landing audit

The lander read the epic, both notes on every phase, the approved plan, its governing
decisions, the actual engine/writer/capture/CLI/reconcile code, and epic commits
`dad913291`, `00dae03b3`, and `19fa60964`. The audited tree is `834b97481`, equal to
fetched `origin/master`. Findings below are source-proven; the lander did not run a
fresh Rust build or claim runtime reproductions.

1. `ledger_proven` rejects only `attached.contains(&destination)`. The attached set
   contains pins, not ownership of the destination gap. With sessions 08:00–09:00 and
   11:00–12:00, covered pin 08:30 and attached pin 09:30, repair proposes 08:30 → 09:00.
   The 09:30 note already owns the gap head, so that move steals its time. The same
   defect applies to a live tail with a later pin.
2. The exact rule tests `info.end - end` against five minutes. That uses the pre-write
   stretch end rather than the actual post-write slice. A pre-write 11:55–13:00 gap with
   pin 11:55, followed by sessions 11:55–12:10 and 12:12–13:00, incorrectly permits a
   move to a two-minute 12:10–12:12 gap. The live-tail exemption also checks only the
   old live edge, so it can exempt a destination that the write turned into a short
   closed gap.
3. `move_pin` formats a new row using parsed `hit.text`, whose parser trims whitespace.
   Thus moving `- **08:45**  coffee  ` loses authored spacing after the pin and the
   trailing spaces. It also sets `buf.trailing = true`, changing a file that had no
   final newline. The contract promises a pin replacement and subtree move with authored
   bytes preserved.
4. `apply_follow` computes before/after day spans, but `apply_moves` then calls
   `join_for(&updated, policy)` unconditionally, including when there are no moves. That
   reparses and recomputes the same ledger. It contradicts the promised zero additional
   DaySpan work. The phase-1 note and commit explicitly benchmarked the same installed
   binary on both sides, so their numbers do not establish the changed implementation's
   cost.
5. `check_findings` emits clear commands for covered/outside rows without checking
   whether that exact row is writable in the first section. A row in a duplicate section
   can therefore get a no-op command, or a command acting on an earlier row with the
   same pin. The fix-command helpers also omit a supplied `-b` vault. Exact runnable
   hints must target the inspected row and vault.

The original fixture tests the already-noted destination only with a note pinned at the
gap start; it misses mid-gap ownership. Its writer vectors use canonical spacing and
final newlines. Add the missing cases rather than treating existing green vectors as
proof of those boundaries.

## Governing decisions

- `decisions:gap-notes-follow-their-stretch`: exact and proven ledger moves, five-minute
  floor with a genuine live-tail exception, and spent prose kept.
- `decisions:gap-notes-are-pin-keyed-annotations`: pins remain the stored identity;
  ownership is derived from the existing join, including the first pin's head.
- `decisions:gap-time-is-read-from-the-ledger`: notes and moves never change sessions,
  span, tracked time, Gap Time, coverage, or Worked.
- `decisions:gap-fill-tokens-pin-the-clock` and
  `decisions:named-clock-pins-record-their-placeholder`: retain clock placement and
  placeholder reuse; follow the final ledger the writer actually produces.
- `decisions:settled-events-fill-their-buffers`: reconcile continues to follow settled
  events using the composed before/after ledger.
- `decisions:capture-keystrokes-have-latency-budgets`: reuse day-span computation,
  measure the changed dry-run lane, and investigate a budget miss or >20% regression.
- `decisions:mac-capture-is-a-thin-client`: keep JSON additive and dry-run `gap_note`
  omission; frontend behavior continues to derive from the corrected file.
- `decisions:bob-cli-releases-ride-a-daily-train`: no version or changelog edits.

The epic's authorized memory decisions were implemented: the new follow decision, the
old decision's supersession metadata/back-link, and the Gap Note glossary sentence are
present. This tale requires no further memory edits.

## Implementation

### 1. Make the pure planner respect actual destination ownership

Use the post-write `DaySpan` and join as the shared source of geometry. A ledger repair
must reject any destination gap with attached notes anywhere inside it, including a
later first pin that owns its head and any notes in the live tail. Retain the
latest-qualifying-covered-pin rule, duplicate-pin/section exclusions, and
stacked-session refusal.

For write-basis moves, determine the slice the candidate would actually own after the
write: bound it by the next session and next attached pin as well as the pre-write
stretch end. Require five minutes of that slice. Exempt only a candidate continuing the
original live-edge stretch into the actual post-write live tail. Never skip a short gap
to reach a later one or move past the old stretch. Keep write-basis decisions
authoritative when combining them with ledger repairs, and ensure two accepted moves
cannot claim one destination.

Add Rust-only conformance vectors for mid-gap destination ownership (settled and live),
the two-minute split example, a formerly live stretch now split into a short closed gap,
a valid sub-five-minute continuing tail, and idempotence. Keep the shared JavaScript
`vectors.json` untouched. Extend the existing CLI tests to prove check/list and
reconcile agree that the mid-gap-owned destination is not movable; preserve capture's
spent warning when a write cannot follow.

### 2. Preserve authored bytes and make diagnostic actions exact

In `write::move_pin`, replace only the bold clock token and move the original
row/subtree bytes to the existing sorted slot. Preserve the suffix after the closing
bold marker, children, CRLF/LF, and original final-newline state. Keep
missing/taken/no-op behavior and first-section ownership. Add writer vectors and one CLI
regression with noncanonical accepted time spelling, extra spaces, trailing spaces,
children, and no final newline.

Before emitting a move/clear fix, check that the command can address the exact finding.
For duplicates or later-section rows that cannot be addressed safely, omit `fix` and
give line-specific hand-edit guidance. Preserve existing codes and severities. When
`-b/--bob-dir` was supplied, include that same vault in the fix command with correct
shell quoting (test a path with spaces); retain date qualification for non-today notes.
Test that copying the hinted command changes only the intended fixture row, and that
ambiguous rows offer no destructive fix.

### 3. Reuse the ledger and supply real performance evidence

Refactor move application to reuse the already-computed post-write `DaySpan`. Pin moves
do not alter sessions; reparse/rejoin only the note rows needed for final line/slice
receipts. Skip postimage work for an empty move set. Preserve capture's shared
before/after warning computation, same-batch atomicity, `-g` ordering, dry-run preview,
and omission of `gap_note` from dry-run JSON. Ensure reported move lines describe the
final staged file, including a combined `-g`.

Add a meaningful counter or equivalent focused guard that verifies the follow stage
introduces no additional day-span computation on no-move and moving capture paths.
Remove temporary phase-only dead-code suppressions/comments now that CLI and reconcile
callers exist; delete the unused `_date` placeholder and keep test-only helpers
test-only. Update the stale `CoveredNote` comment that says covered pins are never
moved.

Measure `scripts/dev/bench_capture` with identified baseline and modified binaries built
with the same profile/toolchain, same vault inputs, warmup, and sample count. Include
the original pre-follow revision `dad913291^` as the baseline when establishing the
epic's added lane cost, and compare the repaired tree to the pre-repair tree as useful.
Use actual different builds, not two runs of the installed executable. Record
revision/build identity, command, sample count, and per-lane median/p95 in the epic note
and final commit description. Include a noted-gap dry-run case alongside ordinary lanes.
Fix a measured regression rather than weakening the existing budget. Attribute
host-specific floors honestly; do not label Linux timings as Mac acceptance.

### 4. Verify implementation and intervening integration

Run focused follow/move vectors and the capture Gap Note, gaps-check, task-reconcile Gap
Note, tick summary, and start-now regression suites. Run `just check` for file-change
verification and `just docs-check`; never run `just check-full`. No gate can be reported
as passing if it did not pass. Epic-caused failures remain this work. If the separately
tracked baseline Clippy failures still stop `just check` before its test stage, record
their exact attribution and run the relevant tests independently; do not silently
suppress the lint or classify it as a new epic defect. Use the available SASE
verification workflow for known baseline failures and long-running checks.

The lander already compared all commits from `dad913291^` through `834b97481`:
`768d74129` changes PDF callouts, `3d1908e6f`/`1d4b7e0d0` change record restamps, and
`4a36fbfe9` integrates album PDFs; none consumes Gap Note follow behavior. `834b97481`
changes start-now projection to use final writer timing. Capture still calls
`apply_follow` after constructing the complete batch, so it sees that writer's actual
ledger; keep that ordering and metric invariance. Recheck commits landed after
`834b97481` before closing and integrate any new applicable caller. Read docs memory
before editing user-facing docs; correct any examples made inaccurate by these fixes and
regenerate CLI references only if help changes.

Follow-up triage is already complete and recorded on `bob-cli-tv`: phase notes #1 from
`tv.1`, `tv.2`, and `tv.3` all duplicate `bob-cli-tf` for the three pre-existing
collapsible-if sites. The lander added one attributed +1. The additional needless-borrow
proposal from `tv.2` was declined because `00dae03b3` already fixed that epic-caused
error. Do not create duplicates.

### 5. Close bob-cli-tv in this turn

After verification, read
`sase bead read bob-cli-tv -r "Need final descendant and parent readiness"` and confirm
every child is complete. The landing audit found no `parent_bead` on `bob-cli-tv`, so
there is no ancestor to close.

Run `sase bead epic-symbols bob-cli-tv`. For every entry, resolve the symbol by wiring,
privatizing, deleting, or an appropriate non-test pragma; re-key only to a still-open
later bead that actually needs the exemption. This audit returned no entries, but
recheck after implementation. Do not defer that judgment.

Close normally with `sase bead close bob-cli-tv --note "<verification>"`. The note must
state the audited phases/notes/commits, repairs and regression results, real benchmark
evidence, post-start drift integration, exact gate outcomes, and all follow-up
dispositions above. If symbols block closing, clean them and retry. If a named phase is
incomplete, finish/reopen it; never force a successful landing or force merely to make
the command succeed. Only a deliberate canceled or superseded outcome may use
`--force --reason ... --resolution canceled|superseded`.

After closing, run `just symvision` when available and confirm the whitelist is clean.
The audited justfile currently has no symvision recipe; if still absent, record that
explicitly along with the empty epic-symbol result. Use `/sase_repo` to open the plans
repository before editing its files, resolve the original
`plan:202612/gap_notes_follow_their_stretch.md` PLAN path through SASE, and set
`status: done` in that plan's frontmatter. Do not edit a numbered workspace path copied
from another turn. Finish through `/sase_final`, committing all changed repositories.
The epic close happens before finalization; do not wait for this work's own commit,
push, or CI to perform it.
