---
tier: tale
size: medium
title:
  Stop the Track Card's album subscription from refreshing editors on unrelated writes,
  then land bob-cli-s9.19.7 and its ancestors
goal:
  Unrelated vault writes no longer refresh any editor through the Track Card's
  album-data subscription, so bob-cli-s9.19.4 and bob-cli-s9.19.5 close, epic
  bob-cli-s9.19.7 closes, and the landing chain closes bob-cli-s9.19 and bob-cli-s9
  while each remains complete.
proposed_by: bbugyi200.athena.bob-cli-s9.19.7.land
proposed_with: claude/opus
bead: bob-cli-s9.19.7
status: done
---

- **PARENT:**
  [202612/s9_closeout.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/s9_closeout.md)
- **BEAD:**
  [bob-cli-s9.19.7](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-s9/bob-cli-s9.19.7.md)
- **AGENTS:**
  - [bbugyi200.athena.bob-cli-s9.19.7.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.19.7.land.md)
- **COMMITS:**
  - [be0a265](https://github.com/bobs-org/bob-plugins/commit/be0a265130e6e141efe30db324d23a28a161e8eb)
    — fix(ledger-tools): gate Track Card album refreshes on open leaf and visible key

# Plan: Finish the Track Card refresh gap and land bob-cli-s9.19.7

## Context

Epic `bob-cli-s9.19.7` ("Finish the MacBook latency landing and close bob-cli-s9",
`plan:202612/s9_closeout.md`) has five closed phases. Its land agent verified them; read
the epic's `LAND AUDIT + FOLLOW-UP TRIAGE` note with
`sase bead read bob-cli-s9.19.7 -r "<why>"` before starting. Every phase is complete
except one gap in phase `card-refresh` (`bob-cli-s9.19.7.4`, bob-plugins `0fd09b57`).

The epic goal says the Track Card stops refreshing on unrelated vault writes. Phase
spec: "Refresh only when a track page is open in some leaf". The phase measurement
(`file:explicit:6a3801a08d516d4a814c175c`; read it with `sase artifact read`) shows
Track Card editor refreshes falling only from 3 to 2 on a 20-note unrelated burst. Phase
note #2 attributes the rest to the album-data bus.

**Mechanism** (bob-plugins, plugin `bob-ledger-tools`, current `src/`):

- `249zf4-track-card-lifecycle.js` `trackCardOnSetup` subscribes with
  `this.apiAlbumSubscribe((state) => { trackCardClearSyncedEpisodes(state); scheduleTrackCardRefresh(); })`.
  This callback is unconditional. The Track Card's `changed`/vault listeners in the same
  file are already gated by `trackCardPathIsRelevant` and `trackCardHasOpenLeaf`; the
  album path is not.
- The album service (`241m-plugin-album-data-service.js`) treats every non-hidden `.md`
  as relevant (`albumRelevantPath` in `241l-plugin-album-data.js`). So every unrelated
  write calls `apiAlbumInvalidate`. That runs `albumNotify` once. Then
  `albumScheduleRevalidate` (300 ms) runs `albumStartListFetch`, which notifies again
  when the flight starts and when it settles.
- The Track host's refresh (`240c` `refresh()`, then `controller.refreshEditors()`, then
  `240d` `propertyCardHostRefreshEditors`) dispatches a refresh effect to **every open
  markdown editor**. So every unrelated write burst rebuilds every open editor through
  the Track Card, even when no track page is open.
- `scripts/test-ledger-tools-card-refresh.cjs` stubs `apiAlbumSubscribe` as a no-op, so
  this path was never tested.

`bob-cli-s9.19.4` (card-refresh) and `bob-cli-s9.19.5` (editor-gate, work complete per
its note #1) are phases of `bob-cli-s9.19`. Their phase agents could not close them
because the assigned-bead guard refused. This tale closes them, then lands the chain.

## Governing decisions

- `decisions:album-tracks-are-stored-projections`: no track page or album note is
  written; the Track Card still frames stored pages.
- `decisions:cabinets-absorb-catalogs-at-render-time`: card output stays byte-identical;
  only when it refreshes changes.
- `decisions:bob-cli-releases-ride-a-daily-train`: no bob-cli source, `Cargo.toml`, or
  `CHANGELOG.md` change.
- `decisions:decision-rules-are-read-at-planning-time`: re-read the roster
  (`sase memory read roster:decisions -r "<why>"`) before any design choice a record
  might govern.
- Epic decision `burst_bar = matched_control` is already satisfied (phase `.3`); do not
  revisit it.

## Rules

- Open bob-plugins and the `plans` sidecar with `/sase_repo`, use the printed paths, and
  read bob-plugins `AGENTS.md`. Never edit `~/bob` directly.
- Edit `src/` fragments only, regenerate with `npm run build`, and keep each hand-edited
  fragment at or below 1,000 lines. Deploy with `bob plugins sync`, never `-F`. If sync
  refuses, follow `AGENTS.md` and `docs/develop/deployment.md`.
- Use `/sase_monitor` for long commands. Run real-Obsidian samples under `xvfb-run -a`
  on athena, on a scratch vault copy.
- Registered artifacts carry counts and allowlisted identifiers only: no note names,
  paths, or note content.
- Record follow-ups not caused by this work with `/sase_new_task`.

## Step 0: base check

`git fetch` bob-plugins and rebase onto `origin/master`. At planning time master
`48c26af1` (from `bob-cli-vg.6.1`, not this epic) changed `src/174e-...` without
regenerating `main.js`, so `npm run build:check` is red. This is recorded as a
`DISCOVERED ISSUE` on `bob-cli-vg.6.1`.

- If that landing has since fixed it, build on top of the fix.
- Otherwise your `npm run build` regenerates that bundle too. Say so in your commit
  message and add a one-line note on `bob-cli-vg.6.1` saying your build deployed its
  `174e` change.

Run `npm ci`.

## Step 1: gate the Track Card album subscriber

In `249zf4-track-card-lifecycle.js`:

1. Keep `trackCardClearSyncedEpisodes(state)` on every notification. It is state
   maintenance, not a refresh.
2. Call `scheduleTrackCardRefresh()` only when both hold:
   - `trackCardHasOpenLeaf(this)` is true;
   - the Track-Card-visible album key differs from the key at the last notification that
     scheduled a refresh.
3. Build the key from what the card renders:
   - `state.report` object identity, read by `trackCardReport()` in `249zf`;
   - the error as `code` + `message`, not object identity, because each failed list
     builds a new error object;
   - `this.trackCardSyncSnapshot()` (`"running"` / `"failed"` / `"idle"`, `249zf1`).
4. While no track leaf is open, clear the remembered key. The first notification after a
   track page opens then refreshes. Opening the page is already refreshed by the host's
   leaf and layout events, which render from `albumReportState()` at render time.
5. Put the helper in this fragment, or a new small fragment registered in
   `src/fragments.json` if 249zf4 would pass 1,000 lines.

## Step 2: keep the album report identity when its content is unchanged

A revalidation after an unrelated write returns a newly decoded report even when nothing
changed, so the identity key alone would still refresh once per burst. In `241l`/`241m`,
keep the existing `albumReport` object when the new list output is identical:

1. Carry the raw stdout text from `albumDecodeListReport` on the ok result.
2. In `albumStartListFetch`, when that text equals the stored text of the current
   report, keep `this.albumReport` as is. Still update `albumReportGeneration`,
   `albumReportStale`, `albumReportError`, and `albumRememberStems`, and still notify.
   Subscribers see the same state as today except for a stable report identity.
3. First confirm that `bob albums list` output is deterministic for an unchanged vault:
   run it twice with no changes. The decoded report has no timestamp field today. If the
   output is not stable, compare a canonical form that drops only the volatile fields.
4. Do not change the invalidation triggers, the revalidation debounce, or the spawn
   cadence. `bob-cli-ri` owns those service-level spawns.

## Step 3: tests

In `scripts/test-ledger-tools-card-refresh.cjs`, replace the no-op `apiAlbumSubscribe`
stub with one that captures the subscriber. Assert:

- with no track leaf open, several notifications schedule 0 refreshes, and
  `trackCardClearSyncedEpisodes` runs for each;
- with a track open, a pure invalidation (same report object, stale flag or generation
  change, list flight start and end) schedules 0;
- a changed report object schedules exactly 1;
- a sync snapshot of idle, then running, then idle schedules one refresh per change;
- a repeated identical error schedules 1, not one per notification;
- after a track leaf closes and reopens, the next notification refreshes;
- unload releases the subscription (the release is registered).

In `scripts/test-ledger-tools-albums-data.cjs`:

- identical list output keeps the report object identity and still updates generation
  and stale and notifies;
- changed output replaces the report;
- a failed list keeps the old report and sets the error, as today.

These suites stay green: `test-ledger-tools-track-card*.cjs`,
`test-ledger-tools-albums-data.cjs`, `test-ledger-tools-album-catalog.cjs`,
`test-ledger-tools-album-records.cjs`, the walker-footer tests (the links walker footer
also subscribes), `test-ledger-tools-card-refresh.cjs`, and
`scripts/test-editor-update-cpu-performance.cjs`.

## Step 4: verify, build, deploy

- Run `npm run build`, `npm test`, and `npm run validate`, plus `npm run docs:check` if
  docs change.
- The only known pre-existing `npm test` failure is the property-editor write-safety
  test tracked by `bob-cli-vh`. Report any other failure as a failure.
- Deploy with `bob plugins sync`. Confirm that the vault `bob-ledger-tools/main.js` hash
  matches the build.

## Step 5: real-Obsidian remeasure

Reproduce the phase-4 scenario on a scratch copy of the vault under `xvfb-run -a` on
athena:

- Set `BOB_BIN` to a working `bob`, so `bob albums list` succeeds and the revalidation
  really runs.
- Baseline: the current master bundle. Candidate: your build.
- A scratch probe is fine. Commit it only if it fits an existing e2e runner.

Measure:

1. **Track page and Root Card open.**
   - Create 20 unrelated notes in one burst.
   - Wait until the album list flight has settled after the last write, plus the 2.2 s
     settle.
   - Count Track host `scheduleRefresh` calls, Track editor refresh dispatches, Root
     editor refresh dispatches, and `property-card-track` lane runs with attributed Long
     Tasks (`--lane-trace` instrumentation or the profiler buckets).
   - Target: **0 Track editor refreshes** (baseline 2).
2. **Only a daily note open** (no track page): the same burst gives 0 Track editor
   refreshes.
3. **Relevant writes still refresh.**
   - Modifying the open track page refreshes once.
   - A change to that track's album report (for example, an album-note frontmatter edit
     followed by its sync) refreshes.

Register the sanitized before/after table with
`sase artifact create --bead bob-cli-s9.19.4`.

## Step 6: closeout (finish the landing in this same turn)

Never use `--force` to make a close succeed or to advance the chain. If a close is
refused, record the refusal as a note on that bead, stop the chain there, and report it.

1. **Close `bob-cli-s9.19.4`:** `sase bead close bob-cli-s9.19.4 --note "<evidence>"`.
   Name commits `0fd09b57` and yours, artifacts `file:explicit:6a3801a08d516d4a814c175c`
   and your new one, and the 0-refresh result.
2. **Close `bob-cli-s9.19.5`:** `sase bead close bob-cli-s9.19.5 --note "<evidence>"`.
   Include:
   - commit `cb36bb34`;
   - ceilings typing 73, cursor+scroll 54, selection 3.5, viewport 55 ms/op;
   - the Gaps per-op costs from its note #1;
   - gate 12/12 on athena and apollo, rechecked 12/12 on athena by the land agent at
     `48c26af1`;
   - the coverage guard;
   - follow-ups `bob-cli-vp` and `bob-cli-vq`.
3. **Close epic `bob-cli-s9.19.7`.**
   - Run `sase bead epic-symbols bob-cli-s9.19.7`; none were listed at planning time.
     Resolve or re-key any entry that appears.
   - Run `sase bead close bob-cli-s9.19.7 --note "<verification>"`. Summarize:
     - the land audit note;
     - your Track Card fix and its measurement;
     - the closes of `.19.4` and `.19.5`;
     - the triage outcomes already recorded on the epic: `bob-cli-vh` +1, `bob-cli-ri`
       +1, new `bob-cli-vp` and `bob-cli-vq`, the `bob-cli-vg.6.1` discovered issue, and
       `bob-cli-um` closed as fixed.
   - Run `just symvision` in bob-cli if the recipe exists. It did not at planning time;
     record that.
   - Open the `plans` sidecar with `/sase_repo` and set `status: done` in the
     frontmatter of `202612/s9_closeout.md`.
4. **Parent `bob-cli-s9.19`** (plan bead; plan `202612/s9_landing_remainder.md`).
   - Read the bead and every descendant's notes. Confirm:
     - phases `.1`, `.2`, `.3`, and `.6` and child epic `.3.1` are closed with passing
       evidence (`.3` matched_control 4/4);
     - `.4`, `.5`, and `.7` are now closed.
   - Recheck its goal against the plan: stats and periods are no slower; the burst
     coordinator has no lane Long Tasks; the editor gate passes on apollo; github.com
     multiplexing is Mac-only; later code uses cache-write admission, tick boundaries,
     burst lanes, and the editor gate.
   - Recheck drift since its phases closed (`git log` in bob-cli and bob-plugins).
   - Run `sase bead epic-symbols bob-cli-s9.19` and resolve any entries.
   - Run `sase bead close bob-cli-s9.19 --note "<what you rechecked>"`, then
     `just symvision` if present.
   - Set `status: done` in `202612/s9_landing_remainder.md`.
5. **Grandparent `bob-cli-s9`** (plan bead; plan `202611/bob_obsidian_mac_latency.md`).
   - Recheck its goal and its note #11 triage outcomes.
   - Triage the two `DISCOVERED ISSUE` notes added after #11, recording each outcome in
     the close note:
     - **#12, fsmonitor hides deletions.** Confirm it is resolved on bob-cli master by
       `f0e1dbca` ("vault sync never enables Git fsmonitor").
     - **#13, atomic no-clobber rename installs**, needed only to re-enable fsmonitor.
       Use `/sase_new_task` to file it as a feature or corroborate an existing task.
       Otherwise decline it with a reason.
   - Run `sase bead epic-symbols bob-cli-s9` and resolve any entries.
   - Run `sase bead close bob-cli-s9 --note "<what you rechecked>"`, then
     `just symvision` if present.
   - Set `status: done` in `202611/bob_obsidian_mac_latency.md`.
   - `bob-cli-s9` has no parent; the chain ends there.

Stop at the first ancestor that is incomplete or ambiguous. Record a note on it
describing the blocker, and report it in your final response.

## Acceptance

- Unit tests above pass; `npm test` has no failure other than `bob-cli-vh`;
  `npm run validate` passes; the build is deployed.
- Real-Obsidian: 0 Track editor refreshes on the 20-note unrelated burst with and
  without a track page open; relevant track writes still refresh; the new lanes have no
  attributed Long Tasks.
- `bob-cli-s9.19.4`, `bob-cli-s9.19.5`, and `bob-cli-s9.19.7` are closed normally and
  `202612/s9_closeout.md` is `status: done`.
- The landing chain closes `bob-cli-s9.19`, then `bob-cli-s9`, with their plan files
  done, or stops at a recorded blocker.
