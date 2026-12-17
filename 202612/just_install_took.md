---
tier: tale
title: Restore just install after the capture --took integration
goal:
  Make the locked local install succeed and preserve task completion behavior by passing
  the full staged capture state to the Took engine.
size: small
proposed_by: bbugyi200.athena.1nf
proposed_with: codex/gpt-6.3-astra
create_time: 2026-12-17 06:35:47
status: wip
---

# Restore `just install` by passing the staged capture state to Took

## Diagnosis

The reported update from `cfd8810b` to `a0d333ee` added the production `capture --took`
caller. It initializes `TookSettleInput` with two fields that `81fe1996` had already
replaced with `capture: &TookCaptureState` in `src/native/capture/took/assemble.rs`. The
mismatch persists at `80b66db8`. Rust checks this code when compiling the library on
every platform, even if the user never passes `-T`. Both E0560 errors come from this one
initializer. The locked build reached rustc after Cargo warned about `pin-project-lite`.
Leave the lockfile, dependencies, install recipe and release files alone
(`decisions:bob-cli-releases-ride-a-daily-train`).

## Repair

1. In `src/native/capture/task_complete.rs`, find `apply_took_settlement`. Once the
   current staged day is available, replace the direct status lookup and both
   relative-path conversions with
   `let capture = super::took::assemble::took_capture_state(bob_dir, planner, &day_file, completed);`.
   Pass `capture: &capture` in place of the two invalid fields. Both `OpenClose` and
   `AlreadyDoneToday` already call this function.
2. Keep the selected identity vault-relative and pass the original absolute completion
   set to the adapter. It resolves links against those paths and includes the planner's
   full staged snapshot. The engine normalizes the completion and link paths together.
   Retain the pre-close task facts and post-successor day, including when both occupy
   the same file. Preserve the existing answer, recorded windows, receipts, rollback and
   ordinary completion path.
3. Remove the now-unused local `vault_rel`, `relative_completed` and
   `relative_link_statuses` helpers after checking references. Keep
   `compute_link_statuses` for the adapter and ordinary retirement. Leave the engine
   contract intact and avoid any duplicate scan or disk fallback.

Preserve link identity, notes and recorded time per
`decisions:consumption-keeps-notes-and-recorded-time`. Staged edits must inform
surviving entry names and clock selection under
`decisions:open-pomodoro-names-follow-task-links`,
`decisions:off-clock-follows-tag-then-note-default` and
`decisions:off-clock-note-defaults-filter-by-task-type`.

## Verification

- Run `cargo check --locked --lib`, `cargo test --locked --lib took` and
  `cargo test --locked --test cli capture::took`. Confirm the adapter test
  `staged_capture_adapter_uses_absolute_paths_and_full_overlay`, same-file case and
  failed-write rollback run. Check the CLI suite covers open and already-done tasks,
  zero duration, dry-run parity, refusals without writes and unchanged JSON without
  `-T`. Compilation catches a stale initializer directly. Reuse these tests and add a
  focused case only for uncovered behavior. Run `just fmt`, `just lint` and
  `git diff --check`.
- Exercise the real recipe with a fresh absolute temporary directory under `target/` as
  `$tmp`. Run
  `CARGO_INSTALL_ROOT="$tmp/root" XDG_STATE_HOME="$tmp/state" BOB_INSTALL_PROFILE=local-install just install zsh -n -t "$tmp/zfunc"`.
  This retains `--locked` and isolates completion files while skipping the live shell
  probe. Require exit zero, `$tmp/zfunc/_bob`, a working `"$tmp/root/bin/bob" --version`
  and `--took` in its `capture --help`.
- For `decisions:capture-keystrokes-have-latency-budgets`, only explicit `-T` submit and
  dry-run need the staged snapshot. Ordinary previews gain no work. Compare
  `scripts/dev/bench_capture --only dry-run-plain` on comparable pre-feature
  (`cfd8810b`) and fixed binaries with the same fixture. Report the before/after numbers
  and separately time the fixed `-T` dry run on the open-task fixture. The broken
  revision cannot supply a runnable `-T` baseline. Investigate budget misses or
  regressions over 20%.
