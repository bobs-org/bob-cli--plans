---
tier: tale
title: Finish the Keep mark and land bob-cli-vz
goal:
  Correct Keep mark styling and report lifecycle behavior, verify the integrated tree,
  and close bob-cli-vz.
size: medium
proposed_by: bbugyi200.apollo.bob-cli-vz.land
proposed_with: codex/gpt-6-astra
bead: bob-cli-vz
status: done
---

- **PARENT:**
  [202612/capture_panel_keep_mark.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_panel_keep_mark.md)
- **BEAD:**
  [bob-cli-vz](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-vz/README.md)
- **AGENTS:**
  - [bbugyi200.apollo.bob-cli-vz.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-vz.land.md)
- **COMMITS:**
  - [ab6dc1c](https://github.com/bobs-org/bob-mac-capture/commit/ab6dc1cb34b5443de60e535a83211ec17edefd3c)
    — fix(mac-capture): finish Keep mark styling, read-day validity, presence gating,
    typed errors

# Finish the Keep mark and land bob-cli-vz

## Outcome and scope

Fix the remaining Mac Keep-mark defects, including Bryan's explicitly requested styling
correction, verify the integrated tree, and close epic `bob-cli-vz` yourself. This is a
bounded, single-agent tale. It has no separate land agent; do not stop after the code or
wait for the original lander to resume.

The accepted scope is `plan:202612/capture_panel_keep_mark.md`. Its reviewer chose
`placement = title_row` and `decision_record = no`. Keep those choices. No memory files,
version numbers, or changelog need changing. The Rust indicator and Obsidian footer
already implement the agreed K1–K14 contract; do not port their visibility rules into
Swift.

Open `bob-mac-capture`, `bob-plugins` (read-only comparison), and `plans` through
`/sase_repo`; use the returned paths. Read each repository's instructions. Read the
original plan through `sase artifact read`, not directly from the plans sidecar.

## Completed landing audit

The lander read every note on `bob-cli-vz` and phases `.1` through `.4`, reviewed their
implementation and commits, and checked subsequent changes on master:

- bob-cli `880368ed`: additive `keep.indicator`, unchanged schema version and human
  output, full K1–K14 assertions, five seeded goldens, CLI assertions, and docs.
- bob-plugins `ed12f37b`: K1–K14, local clock formatting, singular copy, generated
  bundle and deployment. The vector test passed again during landing. Subsequent
  navigation promotion and relation-picker changes do not affect the Keep model.
- bob-mac-capture `de1b6526`, `7418f43a`, `4a407736`, and subsequent phase-tagged
  compilation/test repairs through `3ab49ed9`: decode, independent non-cancelling
  60-second lane, store, title row, Settings, docs, and design renders. All five copied
  JSON goldens are byte-identical to Rust's. Exact-SHA CI run `48238530093` for
  `3ab49ed962c684e93a08b705fabbada8cf47dc67` was independently confirmed successful.
- Post-start work: Audible intake changes only affect reference routing and pull
  receipts; hidden-note changes do not alter the status contract; copy-text changes
  coexist in the client, model, controller, and docs. The copy-intent integration and
  test fixes already landed. Preserve those changes.

The only `PROPOSED FOLLOW-UP:` is `.4` note #1, the missing `copy-task-text.md` in an
intentionally older Mac docs base. It was triaged with `/sase_new_task` and declined as
already resolved: Mac `06f4d017` added the page, bob-cli `982ae298` links it, and `.4`
note #2 records current docs-check passing. This outcome is recorded on the epic. No new
task was created; repeat this disposition in the final close note. The explicitly
declined decision record gets no follow-up.

There were no `sase bead epic-symbols bob-cli-vz` entries at audit time. All four phases
are closed with resolution done. `parent_id` is null; there is no ancestor to close.
Recheck for drift at final closeout.

## Governing decisions

- `decisions:mac-capture-is-a-thin-client`: render Bob's indicator, including valid
  observations from yesterday; the app's cache lifetime is a separate concern.
- `decisions:idle-capture-mirrors-walk-attention`: retain the title-row location,
  independent lane, same-day app-cache guard, failure hold, and upgrade diagnostic.
- `decisions:hidden-walk-marks-refresh-on-show`: defer hidden work to the next show.
- `decisions:capture-keystrokes-have-latency-budgets`: zero new work on keystroke lanes;
  preserve deferred show work, single flight, and existing latency budgets.
- `decisions:bob-cli-releases-ride-a-daily-train`: no manual version/changelog edits.

## 1. Correct the style shown in Bryan's screenshot

Epic note #1 requires fixing `bob.md#^fix-gkeep-cap-icon-style`. The task says "Fix the
look/styling of the Google Keep icon in the capture app!" and attaches
`img/20261208_144323.png`. Open `gh:bobs-org/bob` with `/sase_repo` and inspect that
image using an image viewer. The vault is evidence only; make no vault edits.

The screenshot circles the Mac title-row mark and the Obsidian footer mark. The Mac uses
a heavy filled bulb and muddy ochre capsule, while the footer uses a fine outline bulb
on a light yellow tint. The implementation explains the mismatch:

- `Sources/BobMacCapture/CaptureAgendaView.swift`, `KeepMarkView`, uses `lightbulb.fill`
  for fresh and derives both fill and stroke from the dark ink.
- The footer's `292-keep-inbox-model.js` uses `lightbulb` for fresh. Its `styles.css`
  uses `--bob-keep-ink` for text but `--color-yellow` for the translucent fill and
  border; these are different roles.

Use an outline SF `lightbulb` for fresh, with a deliberate size/weight that stays
legible at the existing roughly 15-point capsule height. Separate the yellow surface and
border color from the dark gold text ink in `KeepMarkTone`; match the footer's light
tint without sacrificing count contrast. Retain stale/sign-in semantics, compact
monospaced count, no click action, help, accessibility, Reduce Motion, and Increase
Contrast. Keep the 8-point separation after walk marks. This localized correction
implements Bryan's later request and supersedes the original filled-fresh-glyph detail.

Extend the existing render matrix with counts 1 and 12, in addition to fresh/stale/
sign-in, walks present/absent, light/dark, narrow 533-point and 760-point widths.
Inspect actual renders for alignment, unclipped glyphs/counts, tint, and title-first
truncation. Retain render evidence and comparison notes. Keep the original 4.5:1 count
contrast requirement against the composed chip/panel backgrounds.

## 2. Separate report-read freshness from Keep observation age

`KeepStatusSnapshot` currently sets `localDay` from `checked_at`, and both
`CaptureAgendaKeepMark.make` and `KeepStatusStore.publish` reject another day. This adds
a visibility rule Bob does not own: at 00:05 a fresh or stale count checked at 23:55 is
hidden despite Bob's inclusive 24-hour rule. Verified auth may have an old or absent
observation timestamp, but Bob and the footer show the sign-in mark.

Track the local day on which the app successfully reads the report separately from
`checkedAt`. Inject the read clock/day at the client/store boundary for deterministic
tests. Preserve `checkedAt` for help, never as a second visibility predicate. Only paint
a cached report validated on the current app day; a new successful read today must honor
Bob's `indicator.show` even if its observation is from yesterday or absent. Do not add a
public JSON field just to support this app-local cache lifetime.

On day rollover, discard the previous day's visible cached mark without starting hidden
work. A subsequent successful read, including byte-identical stdout, must renew its
read-day validity. A failed read must never revive yesterday's app cache. Handle a
request that starts before midnight and completes after midnight explicitly.

Add regression tests for cross-midnight fresh/stale reports, auth with old/absent
`checked_at`, same-day failure hold, next-day failure hiding, and unchanged successful
read after rollover. Correct the existing day-change test, which currently codifies the
observation-day bug. Keep Rust/JS K1–K14 semantics unchanged.

## 3. Preserve presence gating and avoid redundant publications

`KeepStatusStore` loses the trigger intent when `CaptureAgendaRefreshState` queues a
follow-up. Both completion paths call `.followUp`, which unconditionally sets
`refreshBob = true` and does not check visibility. For example: start launch read, show
while it is in flight, hide, finish launch; the queued request starts `-r` while hidden.
A queued cache-only lifecycle request can also become a network refresh.

Preserve enough pending intent to distinguish cache-only reads from visible refreshes.
At completion, recheck presence before starting any queued network work; retain dirty
state for the next show if hidden. Let an already-started request finish without
cancellation. Coalesce to at most one follow-up, and preserve wake/clock/day dirtying
that happens during a request rather than clearing it unconditionally on completion.

The `.unchanged` path currently calls `publish(lastGoodSnapshot)` every time;
`$snapshot.combineLatest($status)` then rebuilds the agenda despite identical output.
Update read timestamps/diagnostics as needed, but suppress equal visual publications.
Preserve the stale-error recovery fixed by `4a407736`: a successful unchanged read must
clear the error, restore a legitimately hidden/current-day mark when needed, and rearm
the visible timer. Do not animate background updates.

Test show/hide during an in-flight launch, a queued refresh hidden before completion,
cache-only follow-up intent, lifecycle dirtying during a request, one-flight/one-pending
limits, no-op visual emission counts, and unchanged recovery from failure. Tests must
use bounded waits. Keep the non-cancelling 60-second lane intact.

## 4. Preserve Bob's structured error diagnostics

`BobProcessClient.keepStatus` rejects nonzero exits before inspecting JSON stdout.
Consequently a real exit-2 `ok:false` document loses its error kind/message/hint in
Settings. The existing error-fixture test merely asserts generic `processFailed` and
does not prove the contract's typed Bob error decoding.

Reuse the client's existing structured-error conventions, or add a narrowly scoped typed
Keep status error, so valid exit-2 Bob error documents preserve actionable details. Keep
unknown-subcommand detection distinct for the upgrade hint, and keep a generic process
error fallback for malformed/non-JSON failures. Test an actual exit-2 JSON failure with
empty stderr, unsupported-command stderr, and malformed output. The store must continue
holding only the last good same-day indicator on failure.

## 5. Verify the integrated result before closeout

Review commits since the audit heads above, including base-branch drift, and integrate
only changes relevant to these fixes. Update Mac `docs/idle-agenda.md` to distinguish
read-day cache validity from observation age and describe the corrected glyph/tint only
where needed. Read `docs.md` reference memory first.

Run relevant Keep model/client/store/presentation tests and render tests, then the
required repository gates. Run `just check` for file-change verification in bob-cli;
never run `just check-full` for this tale. Use `just portable-check` for Swift, on
athena if Swift is unavailable locally. For macOS-only sources use a scratch Mac copy,
`Scripts/bundle.sh`, and `just typecheck-tests` per AGENTS.md; never install into
Bryan's checkout. Run `just docs-check` with both linked docs mounts pinned to the
opened source checkouts (`BOB_CLI_DIR` for the Mac wrapper).

Before landing Swift, run `Scripts/macos-ci-check` through `/sase_monitor` from the Mac
repository. This validates a temporary snapshot of the working tree before the final
commit and prints the exact tested SHA; inspect its full required macOS steps and retain
the successful result. Inspect fresh render artifacts from the corrected tree. No
compiled/tested evidence from the old `3ab49ed9` tree substitutes for this. For lane
acceptance, compare the existing show/keystroke performance measurements before and
after on the same Mac with the same fixtures, respecting the 60-ms p95 show budget
and >20% regression guard. The expected lane cost is zero new keystroke work, no new
lanes, and fewer redundant agenda rebuilds.

Use `/sase_monitor` for long checks, with continuation instructions to finish this tale
and close `bob-cli-vz`. Do not create another implementation plan merely to wait for
verification. Do not order closeout after the final code commit, its push, or CI on that
final commit: use the precommit snapshot gate, then close in the same turn as the
verified final code and finalize normally. If a push is made during implementation, obey
the repository's exact-SHA watch requirement before proceeding.

## 6. Close bob-cli-vz; this is the tale's final work step

1. Re-read `bob-cli-vz` and every child with `sase bead read ... -r ...`; check all
   descendants and linked plans are complete, no note is unaddressed, and no relevant
   drift appeared. Include the already-completed follow-up disposition above in the
   final note. Resolve any newly discovered epic-caused issue as epic work. Do not defer
   these fixes as independent task beads.
2. Run `sase bead epic-symbols bob-cli-vz`. Resolve every entry keyed to the epic or its
   phases: wire it, privatize it, use a justified non-test pragma, or delete it per
   Symvision policy. Re-key only when a still-open later bead truly needs it. If this
   tale has been registered as an open descendant, complete and close that descendant
   normally before closing the epic; do not rely on finalizer auto-close.
3. Run `sase bead close bob-cli-vz --note "<verification>"`. State the audited phase
   commits and notes, style correction against Bryan's screenshot, midnight/ auth
   parity, hidden-follow-up and publication fixes, structured error behavior,
   integration review, passing tests/render/CI evidence, and resolved docs follow-up.
   Never use `--force` to make a successful landing advance. If a close reports an
   unfinished phase or symbol, resolve that specific issue and retry normally.
4. Run `just symvision` if the recipe is available; check the primary and edited
   repository recipes. This was not available in bob-cli's audited justfile, so record
   unavailability if still absent rather than inventing a passing result.
5. Set `status: done` in the frontmatter of `plan:202612/capture_panel_keep_mark.md`, at
   the PLAN path returned by the bead read, through the opened plans sidecar. Do not
   mark the original plan done early.
6. Recheck `sase bead read bob-cli-vz -r "Need the parent link"`. Its audited parent is
   null, so no parent closure is expected. If that link changed, handle an actual phase
   parent by verifying and closing only that phase; handle a plan parent only after
   rechecking its previous landing note, all descendants/notes, linked plans, drift, and
   symbols. Stop and record a blocker on any incomplete/ambiguous parent.
7. Finish through `/sase_final`, declaring every changed repository, including the plans
   sidecar. Report the epic's final status and any actual remaining blocker.
