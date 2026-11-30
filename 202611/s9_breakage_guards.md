---
tier: tale
title: Guard against breakage from the bob-cli-s9 epic
goal:
  The s9 epic's landed gaps are fixed and its unstarted phases carry explicit,
  test-backed guard requirements before their workers start.
size: medium
decisions:
  dataview_pills:
    ask:
      Turn Dataview's Live Preview pills back on (s9.4 turned them off) so Bob's repair
      flags return?
    choices:
      restore:
        Chips and dashed repair flags return; the rest of s9.4's indexer trim stays
      keep_off:
        Live Preview keeps raw inline-field text; non-canonical stamps get no repair
        flag
    default: restore
    why:
      s9.4 removed a documented ledger-tools feature by accident; the epic puts
      correctness first
    answer: restore
proposed_by: bbugyi200.athena.1ib
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-11-30 11:32:15
status: wip
---

# Plan: Guard against breakage from the bob-cli-s9 epic

## Context

Epic `bob-cli-s9` (`plan:202611/bob_obsidian_mac_latency.md`) is landing quickly. Two
reviews, `research:202611/bob_cli_s9_breaking_change_review.md` and
`research:202611/bob_cli_s9_breaking_change_review_followup.md`, listed guards the epic
needs. A re-check at 11:25 ET on 2026-11-30 found **no guard notes on any s9 bead**. Two
phases have since landed in bob-cli **without** their guards, and five phases that still
need guards have not started.

| Item                                                            | Phase       | State now                                             | What this tale does                         |
| --------------------------------------------------------------- | ----------- | ----------------------------------------------------- | ------------------------------------------- |
| `bench_scans --cold` wipes the real `~/.cache/bob-cli`          | s9.1        | Landed in `36a3ef60`, unguarded                       | Fix (step 3)                                |
| Lock-free precheck takes git's optional `index.lock`            | s9.5        | Landed in `2bdc8265`, unguarded                       | Fix (step 2)                                |
| Precheck rewrites the whole status record without the lock      | s9.5        | Landed, unguarded                                     | Fix (step 2)                                |
| No SSH keepalive on the multiplexed GitHub master               | s9.3        | Landed in chezmoi `74807555`; athena applied it today | Fix after s9.3 finishes (step 5)            |
| Tick gate can skip an ended off-clock meeting's settle          | s9.12       | Agent WAITING                                         | Regression test now (step 4) plus bead note |
| Cache keyed on the version string, not the build                | s9.9, s9.10 | Agents WAITING                                        | Bead notes                                  |
| Hidden-window minute ticker has no catch-up tick                | s9.14       | Agent WAITING                                         | Bead note                                   |
| `metadataCache` prefilter can miss ids bob just wrote           | s9.16       | Agent WAITING                                         | Bead note                                   |
| Dataview Live Preview pills off, which drops Bob's repair flags | s9.4        | Live in the vault                                     | Decision `dataview_pills` (step 6)          |

**What the re-check verified:**

- **The bench wipe.** `scripts/dev/bench_scans` `clear_cli_cache()` runs `shutil.rmtree`
  on the cache directory named by the caller's own `XDG_CACHE_HOME`/`HOME`. That
  directory holds `scripts/`, `drawers/`, `themes/`, `relations/`, `archive-pairs/`,
  `log-history/`, and `gkeep/state.json`, which tick, the plugins, and Mac Capture use
  live.
- **The optional lock.** The precheck's `git status --porcelain=v1 -z -uall`
  (`working_tree_status`) and the task-loss scan's git calls run under `ob::child_env()`
  with no `GIT_OPTIONAL_LOCKS=0`. That env is a plain `Vec<(OsString, OsString)>`.
  - The precheck can therefore hold `.git/index.lock` while another process's locked
    cycle runs `git add` or `git commit`.
  - Only the fast-forward merge retries on lock contention (`is_lock_contention`).
- **The status race.** `write_no_work_status` re-reads the status record, then rewrites
  it, clearing `pending_task_losses`, `task_losses`, `clobbers`, and `last_error`. Here
  is how that loses data:
  1. Process A's locked cycle pushes a commit that removed a task id.
  2. Process B's precheck then diffs against the advanced `origin/master`
     (`vault_task_loss::sync_base`), finds no candidates, and proves "no work".
  3. A writes `pending_task_losses: [X]`.
  4. B overwrites the record and clears X.

  The settle-window recheck (`vault_task_loss.rs`, the `old_pending` loop) never sees X
  again, so a real task loss goes unreported.

- **SSH multiplexing.**
  - athena already has `~/.ssh/github.conf` applied (`Host github-bob github.com`,
    `ControlPath ~/.ssh/cm-%n-%C`, `ControlPersist 10m`, no keepalive). Every agent's
    `git@github.com` traffic on athena now shares one master.
  - A 20-way parallel `git ls-remote` showed GitHub refuses more than 10 sessions per
    connection. OpenSSH then falls back to a direct connection: all 20 succeeded, each
    fallback printing two stderr lines. So the scope is safe, but a hung master would
    stall every agent.
  - The Mac has multiplexed bare `github.com` from an unmanaged block since before the
    epic (its socket dates from 09:51, and its vault remote is `git@github.com`). It has
    no keepalive either and has not applied `github.conf` yet.
  - Keepalives therefore harden an existing exposure and the new athena blast radius.
    They do not undo a new Mac regression.
- **The phase specs.** `plan:202611/bob_obsidian_mac_latency.md` confirms each gap:
  - cache-core's namespace key is "the bob version and schema";
  - tick-gates' `next_boundary` list omits event ends;
  - plugin-background's ticker "idles while the window is hidden" with no catch-up;
  - plugin-gestures prefilters from `metadataCache` with no fallback.
- **No build identity exists in bob-cli today.** Only `CARGO_PKG_VERSION` and
  hand-bumped `CACHE_VERSION` constants. The closest precedent is `runner.rs`, which
  keys materialized scripts on version plus `embedded_assets_hash()`.

**Governing decisions:**

- `decisions:ended-off-clock-events-settle`: reconcile settles ended off-clock Event
  Tasks, and the periodic run is the reason no gesture is needed.
- `decisions:event-buffers-widen-the-span`: "ended" means the buffered end,
  `end + after`.
- `decisions:bob-cli-releases-ride-a-daily-train`: never edit the `Cargo.toml` version
  or `CHANGELOG.md`. Nothing here breaks a CLI or JSON contract.

**Coordination.**

- Agents `bob-cli-s9.3` (chezmoi) and `bob-cli-s9.1--1` (bench run) were still running
  at planning time. Fetch and rebase before each repo's step.
- Do not edit `tests/cli/tick.rs` or `src/native/tick/`, which belong to s9.12. Do not
  touch any s9 bead's status.

## Step 1: post guard notes on the waiting beads (do this first)

This step is time-sensitive. s9.7 starts when s9.1 closes, then s9.9, then s9.12.

- Use `sase bead note <id> "<text>"` only.
- Start each note with `GUARD (breakage review):` and cite the research refs above.
- Workers read their bead at launch, so the note must state the requirement and the test
  that proves it.

1. **`bob-cli-s9.9` (cache-core):**
   - Every namespace's inputs fingerprint must include a **build identity**. Two
     different bob binaries with the same `CARGO_PKG_VERSION` must never trust each
     other's facts.
   - Why: the installed `~/.cargo/bin/bob`, master/dev builds, and
     `bench_scans --bob A --bob B` all run against `~/bob` with one version string, and
     the train bumps it at most daily.
   - Suggested default: the stat identity of `std::env::current_exe()` (size,
     `mtime_ns`, and inode where available). That costs one stat per run. Precedent:
     `runner.rs` keys scripts on version plus `embedded_assets_hash()`.
   - Add a differential test: facts written by the test binary are rebuilt, not trusted,
     when read by a copy of that binary at another path.
2. **`bob-cli-s9.10` (cache-notes):** the same build-identity rule applies to every
   namespace it adds, with the same cross-binary test per consumer.
3. **`bob-cli-s9.12` (tick-gates):**
   - `next_boundary` from `task reconcile` must include each open off-clock Event Task's
     **buffered end** (`end + after`, `decisions:event-buffers-widen-the-span`).
     `decisions:ended-off-clock-events-settle` depends on the periodic run.
   - The pre-landed test `tests/cli/tick_time_boundaries.rs` (step 4) pins this and must
     pass **unmodified**.
   - Also add a unit test that fails when a reconcile or projects-sync clock read has no
     matching boundary kind.
4. **`bob-cli-s9.14` (plugin-background):**
   - If the shared minute ticker idles while the window is hidden, it must fire **one
     immediate catch-up tick** when the window becomes visible or focused again.
   - That tick covers the Today, snooze, and freshness rollover in
     `bob-ledger-tools/src/170-plugin-lifecycle.js` (the minute `registerInterval`),
     plus the midnight `bob periods ensure` in `292b-plugin-period-notes.js`
     `periodNotesWatchMidnight`.
   - Prove it with a fake-timer test: hide before midnight, show after, and expect the
     rollover and the periods ensure to run exactly once, immediately.
5. **`bob-cli-s9.16` (plugin-gestures):**
   - The `metadataCache` prefilter lags writes made outside Obsidian: capture, tick,
     reconcile, and vault-sync pulls.
   - When the prefilter yields no candidate for a requested id or block, the dependency
     stage must fall back to today's full read in `590-plugin-dependency-stage.js` (open
     buffers first, then `vault.cachedRead`). The same applies to the cycler's
     `120`/`130`/`135` paths.
   - Prove it with a test: an id present in file contents but absent from a stale
     `metadataCache` mock still resolves, and the gesture still writes.
6. **`bob-cli-s9.18` (acceptance):** verify these and record each result.
   - The bench uses a private cache. The precheck uses `GIT_OPTIONAL_LOCKS=0` and
     compare-and-skip.
   - The chezmoi keepalives are effective (`ssh -G github.com` and `ssh -G github-bob`
     show them).
   - `tick_time_boundaries.rs` passes. The s9.14 catch-up and s9.16 fallback tests
     exist.
   - The Dataview pill setting matches decision `dataview_pills`.
   - Also note the s9.4 items still waiting on Bryan (Excluded files; the 738 KB mail
     note).
7. **Epic `bob-cli-s9`:** one `DISCOVERED ISSUE:` note per landed gap: s9.1 `--cold`
   wipe, s9.5 optional lock, s9.5 status lost update, and s9.3 missing keepalive.
   - Each note states that a separate breakage-guard tale fixes it, so the land agent
     needs no follow-up task unless this tale reports a failure.

## Step 2: harden the s9.5 precheck (bob-cli, `src/native/vault_sync.rs`)

1. **No optional locks.**
   - In `run_cycle`, build the precheck's env as `child_env.clone()` plus
     `GIT_OPTIONAL_LOCKS=0`.
   - Pass it to `no_work_precheck` and everything that function calls:
     `verify_bob_worktree`, the marker checks, `interrupted_fast_forward_pending`,
     `working_tree_status`, `vault_task_loss::scan`, `ls_remote_master`, `rev_parse`,
     and `git_tuning_needed`.
   - The locked cycle keeps the unchanged env, because it owns the index.
2. **Compare-and-skip status write.**
   - `no_work_precheck` already reads the status record. Keep that snapshot: the raw
     file bytes, or "absent".
   - Return the snapshot with the SHA.
   - `write_no_work_status` re-reads the file immediately before writing. If the bytes
     differ from the snapshot, it writes nothing and tells `run_cycle` to fall through
     to the existing locked cycle, which re-evaluates against the newer record.
   - Otherwise its clearing semantics stay exactly as landed.
3. **Tests** (`tests/cli/vault_sync.rs` and/or unit tests in `vault_sync.rs`):
   - With a tracked file whose mtime changed but whose content did not, a no-work
     precheck run leaves `.git/index` unmodified (same mtime and bytes). This proves no
     optional index refresh or lock.
   - Simulate the race:
     1. Take the precheck snapshot.
     2. Have another writer store a record with a `pending_task_losses` entry.
     3. Call `write_no_work_status` with the old snapshot.
     4. Assert the entry survives and the caller falls through.
   - All existing precheck tests still pass.
4. **Docs.** In `docs/vault-git-sync.md` (the precheck paragraph near the top), add one
   sentence: the precheck runs git without optional locks and defers to the locked cycle
   if the status record changed underneath it.
5. **Measure.** Measure precheck wall time on athena before and after (the existing
   no-work path, five runs, median), and report both numbers.

## Step 3: give `bench_scans` a private cache (bob-cli, `scripts/dev/bench_scans`)

1. **One private cache home per binary.**
   - Rebase first, in case `bob-cli-s9.1--1` touched the script.
   - Create one private cache home per benchmarked binary (`tempfile.mkdtemp`, mode
     `0700`).
   - Set `XDG_CACHE_HOME` to it for **every** invocation of that binary: the props
     sample discovery, warmups, and measured runs. A/B binaries then never share cache
     facts.
   - Remove all of them in a `finally`, including on `BenchError`.
2. **Scope `--cold` to the private cache.**
   - `--cold` clears only `<private home>/bob-cli`. Keep the existing symlink and
     inside-vault refusals as defense in depth.
   - Never compute or touch the caller's own cache directory.
   - This is safe for the benchmarked commands: they never resolve `uv` (only the clip
     and gkeep adapters do), so a private `XDG_CACHE_HOME` does not cold-start uv.
3. **Help and results.**
   - Update the help and epilog: "--cold empties a private per-binary Bob CLI cache;
     your own cache is never touched".
   - Record `cache: private-per-binary` in the results object and the text header.
4. **Tests** (`scripts/dev/test_bench_scans.py`, run by `just check`):
   - A sentinel file in the test's `$HOME/.cache/bob-cli` and `$XDG_CACHE_HOME/bob-cli`
     survives a `--cold` run.
   - Each binary's invocations see a distinct private `XDG_CACHE_HOME`.
   - The private directories are gone after both success and failure.

## Step 4: pin meeting settle across future tick gates (bob-cli, new test file)

1. **New file.** Add `tests/cli/tick_time_boundaries.rs` and register it in
   `tests/cli/main.rs`. Keep it out of `tests/cli/tick.rs`, which s9.12 will edit.
2. **Run real reconcile through `bob tick`.**
   - Do not set `BOB_TICK_STEP_EXE`.
   - Turn every step except `tasks` off with `tick: {steps: {<name>: off, ...}}`, as
     `named_all_off_and_follow_up_are_explicit` does. Use `timezone: UTC`.
   - Pin `BOB_NOW` and `BOB_TICK_NOW`, and point `XDG_STATE_HOME` and `XDG_CACHE_HOME`
     at the temp directory.
3. **Fixture.** A daily note that passes tick readiness (it has `## Pomodoros`). It
   holds the off-clock Event Task from
   `settle_after_buffer_delays_ended_until_buffer_passes`:
   `**1200-1300** ... #offclock [buffer:: +15m] [type:: MEET]`, under a
   `- [ ] () — MEET` placeholder.
4. **Sequence.**
   1. If needed, run one baseline `bob task reconcile` so the note is canonical.
   2. Tick at 13:05: the `tasks` step ran, nothing settled, and every `*.md` byte is
      unchanged. This precondition proves the inputs did not change.
   3. Make no edits, then tick at 13:25. Use a later time if the tasks cadence's jitter
      requires it. The `tasks` step ran (not `skipped`), and the note now shows the
      closed off-clock MEET and the `[x]` event row, with the same shape the settle test
      asserts.
5. **Doc comment.** It must say the test pins `decisions:ended-off-clock-events-settle`
   across s9.12's gates. A gate may skip only when `next_boundary` covers the buffered
   end.

The test passes on today's ungated tick. Confirm that before committing.

## Step 5: SSH keepalives (chezmoi, after s9.3 finishes)

1. **Wait for s9.3.** Open chezmoi with `/sase_repo` and fetch. If agent `bob-cli-s9.3`
   is still running (`sase agent list`), wait with `/sase_monitor` (a `sleep` loop, up
   to 60 minutes) and re-check. Build on its landed commit.
2. **Edit the block.** In `home/private_dot_ssh/private_github.conf`, add
   `ServerAliveInterval 15`, `ServerAliveCountMax 2`, and `ConnectTimeout 10` to the
   `Host github-bob github.com` block.
   - Keep s9.3's scope and `ControlPath`.
   - Extend the file's comment: a master whose TCP path died during sleep or a network
     change is now dropped in about 30–45 s. Before, it hung every multiplexed git call:
     vault-sync inside `bob_sync.lock` on the Mac, and every agent's fetch and push on
     athena.
3. **Test.** Extend s9.3's hook test (`tailnet_ssh_identity_test.sh`, which reads
   effective options with `ssh -G`). Assert `serveraliveinterval 15`,
   `serveralivecountmax 2`, and `connecttimeout 10` for both hosts.
4. **Check and apply.** Run the repo's `just check`, then follow the chezmoi repo's
   post-commit apply rule on athena.
   - Confirm `ssh -G github.com | grep -i serveralive` on athena.
   - Do not apply on the Mac or apollo from this tale. Report that they pick it up on
     their next `chezmoi update`.

## Step 6: Dataview Live Preview pills (vault)

> [!decision] dataview_pills = restore
>
> 1. Make a minimal edit to `~/bob/.obsidian/plugins/dataview/data.json`: set
>    `prettyRenderInlineFieldsInLivePreview` to `true`, preserve formatting, and leave
>    every other s9.4 setting alone.
> 2. Let vault-sync commit it, or run `bob vault-sync` once, and confirm the commit.
> 3. Running Obsidian windows keep the old in-memory value and can write `false` back if
>    Dataview settings are saved before a reload. The final report must tell Bryan to
>    reload Dataview, or restart Obsidian, on athena and the Mac.
> 4. Add a note to `bob-cli-s9.15` (plugin-editor) and `bob-cli-s9.13`: the pills are on
>    by Bryan's decision, so measure editor budgets with them on, and do not turn them
>    off as a perf lever without asking.

> [!decision] dataview_pills = keep_off
>
> No vault change. Note on `bob-cli-s9.18` that Bryan chose to keep the pills off, so
> the non-canonical-stamp repair flags stay unavailable in Live Preview.

## Out of scope (Bryan's calls, report only)

- **Excluded files.** Keep or undo s9.4's Excluded-files list. Search shows excluded
  results behind a toggle, and Quick Switcher and `[[` only downrank them.
- **The 738 KB mail note.** Answer the s9.4 audit's question about
  `mail/2025/250625_external_missed_appointment.md`.
- **Mac plugins sync.** Run `bob plugins sync` on the Mac to pick up s9.2.
- **Dataview upgrade.** Upgrading past 0.5.68 is already a s9.4 follow-up.

## Verification

- **bob-cli:** `just check` (which includes `test_bench_scans.py`), plus
  `just docs-check`, because `docs/vault-git-sync.md` changed.
  - Run `cargo test --test cli tick_time_boundaries` and the vault-sync tests on their
    own, and report them.
  - Do not edit the `Cargo.toml` version or `CHANGELOG.md`.
- **chezmoi:** `just check`, the new `ssh -G` assertions, and the athena spot check.
- **Beads:** `sase bead read` on each bead from step 1 shows its note. No bead status
  changed.
- **Vault (restore branch):**
  `git -C ~/bob log -1 -- .obsidian/plugins/dataview/data.json` shows the sync commit
  with the key set to `true`.
