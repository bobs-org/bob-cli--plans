---
tier: tale
size: medium
title:
  Finish landing bob-cli-104 — isolate the docs-check cache build dir, prove same-note
  Task Split in real Obsidian, and close the epic
goal:
  The bob-plugins docs-check cache clone never writes into the caller's cargo build dir,
  a same-note Task Split is confirmed once in real Obsidian, bob-cli-wx and bob-cli-ye
  close with evidence, and epic bob-cli-104 closes with its plan marked done.
proposed_by: bbugyi200.athena.bob-cli-104.land
proposed_with: claude/opus
bead: bob-cli-104
status: done
---

- **PARENT:**
  [202612/ranked_beads_fix_train.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ranked_beads_fix_train.md)
- **BEAD:**
  [bob-cli-104](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-104/README.md)
- **AGENTS:**
  - [bbugyi200.athena.bob-cli-104.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-104.land.md)
- **COMMITS:**
  - [1a01273](https://github.com/bobs-org/bob-plugins/commit/1a01273b7fe9aa9a34d42428448d94e3c6d17fcd)
    — fix(docs-check): isolate cache clone CARGO_BUILD_BUILD_DIR

# Finish landing bob-cli-104

## Why

The bob-cli-104 land agent verified 15 of the epic's 17 task beads on the integrated
tree and closed them, each with its own evidence. It also closed the re-checked stale
beads, triaged every phase follow-up, and committed a `just docs-gen` refresh so
`just docs-check` passes on master. Two beads are left, and this tale finishes both and
then closes the epic. Nothing resumes the landing after this tale, so its last step is
the epic closeout.

- **`bob-cli-wx` is only half fixed.** bob-plugins `7af52d31` (phase 1) points the cache
  clone's build at `CARGO_TARGET_DIR=$cache_root/target`. SASE shells also export
  `CARGO_BUILD_BUILD_DIR` (a per-workspace path under
  `~/.cache/sase/tmp/cargo-targets/<ws>/build`), and that env var overrides cargo's
  build dir. So the cache clone's intermediates still land in the caller's build dir:
  `deps/libbob_cli-*.rlib`, `.fingerprint/`, and `incremental/`. Evidence:
  `~/.cache/bob-plugins-docs/target/debug/` holds only `bob`, `bob.d`, and `examples/`,
  with no `deps/` and no `.fingerprint/`. The `bob_cli` metadata hash does not depend on
  the checkout path: a second bob-cli checkout at another path built the same
  `bob_cli-9dd953f8ee601e57` test artifact. A master build from the cache clone can
  therefore overwrite the caller's artifacts and look Fresh to the caller, which is
  exactly the wx failure mode. The existing sentinel test only covers
  `CARGO_TARGET_DIR`. See the land agent's note on `bob-cli-wx`.
- **`bob-cli-ye` needs its live check.** bob-plugins `1d551c94` fixes the anchor. The
  gesture test failed on LF with the fragment reverted and passes 26/26 now, and the
  deployed nav-hotkeys bundle contains the fix. The epic plan's land contract still asks
  for one confirmation of a same-note Task Split in **real Obsidian**. athena can run
  real Obsidian under `xvfb-run` through CDP with an owned scratch vault and profile, as
  the existing `scripts/obsidian-*-e2e.cjs` checks do.

Governing decisions: decisions:bob-cli-releases-ride-a-daily-train and
decisions:release-bumps-merge-back (never edit the `Cargo.toml` version or
`CHANGELOG.md`). Nothing here changes a CLI or JSON contract.

## Steps

### 1. Give the docs-check cache build a cache-owned build dir (bob-plugins, `bob-cli-wx`)

Open bob-plugins with `/sase_repo` and read its `AGENTS.md`.

1. In `scripts/test-docs-check.mjs`, extend the "cache clone build ignores the caller's
   CARGO_TARGET_DIR" coverage, or add a sibling test next to it. Have the stub `just`
   (see `stubJust`) also log `CARGO_BUILD_BUILD_DIR`. Run the cache path with
   `CARGO_BUILD_BUILD_DIR` set to a sentinel directory. Assert that the logged value is
   the cache-owned dir and that the sentinel stays empty. In the "user-owned checkouts
   keep the caller's CARGO_TARGET_DIR" test, also assert that `CARGO_BUILD_BUILD_DIR`
   passes through unchanged for user-owned checkouts. Run
   `node --test scripts/test-docs-check.mjs` and record that the new cache assertion
   fails before the script change.
2. In `scripts/docs-check.sh` `run_just_in_cache`, export
   `CARGO_BUILD_BUILD_DIR="$cache_target"` next to the existing
   `export CARGO_TARGET_DIR="$cache_target"`. With build dir equal to target dir, cargo
   uses its default single-dir layout, fully owned by the cache, whatever the caller's
   env or `~/.cargo/config.toml` `build.build-dir` says. Leave `run_just_in` (the
   `BOB_CLI_DIR` and sibling paths) untouched. Update the header comment near the
   "managed cache clone builds with CARGO_TARGET_DIR under the cache root" lines to name
   both variables.
3. Gates: `node --test scripts/test-docs-check.mjs` (all pass), `npm run build:check`,
   and `npm run docs:check`.
4. Live isolation proof from a SASE shell, where `CARGO_BUILD_BUILD_DIR` is exported:
   run `npm run docs:check` in cache mode (no `BOB_CLI_DIR`). Expect the first run after
   the change to be a cold build in the cache target. Then show:
   - `~/.cache/bob-plugins-docs/target/debug/` now has `deps/` and `.fingerprint/`.
   - `grep -l bob-plugins-docs/bob-cli "$CARGO_BUILD_BUILD_DIR"/debug/deps/*.d` finds
     nothing.
   - The caller workspace's `$CARGO_TARGET_DIR/debug/bob` hash and mtime are unchanged.

   If cache-mode `docs:check` stops on generated drift that a newer bob-cli master
   commit introduced, say so. Run the gate with
   `BOB_CLI_DIR=<a bob-cli checkout> npm run docs:check` instead, and still record the
   build-dir evidence from whatever the cache run built.

5. This is a `scripts/` change with no bundle change. Run `bob plugins sync --dry-run`
   to confirm nothing would copy. Never pass `-F`. The vault currently holds another
   workspace's uncommitted builds; follow bob-plugins `AGENTS.md` if a sync is refused.

### 2. Confirm a same-note Task Split once in real Obsidian (`bob-cli-ye`)

1. Add `scripts/obsidian-task-split-e2e.cjs` to bob-plugins. Model it on an existing
   real-Obsidian CDP check, for example `scripts/obsidian-task-anatomy-e2e.cjs` and the
   harness it builds on (`scripts/obsidian-task-reqs-e2e.cjs`), or
   `scripts/obsidian-vim-yank-flash-e2e.cjs`. Follow their conventions:
   - an owned scratch vault and profile; never open the live vault
   - repo plugins installed into the scratch vault
   - `-e/--executable` (default `/snap/bin/obsidian`), `-h/--help`, `-r/--report`, and
     an offline `-s/--self-test`
2. In the scratch vault, write one LF note that ends with a final newline, the shape
   that failed before `1d551c94`. It holds a task block whose bullets can be split into
   tasks. Drive the same-note Task Split through Obsidian. The command is
   `split-bullets-into-tasks` in
   `plugins/bob-navigation-hotkeys/src/653-plugin-task-split.js`; use whichever
   invocation that fragment and its gesture test use. Let the settled write finish.
   Assert that the note now holds the new task(s) with their block IDs and no rollback.
   In particular, no "Split task anchor could not be resolved; the split was rolled
   back" notice may appear. Write the report JSON.
3. Run it on athena:
   `xvfb-run -a node scripts/obsidian-task-split-e2e.cjs -r /tmp/bob-task-split-e2e.json`.
   Also run its `--self-test`. Commit the script if it passes. It is not wired into
   `npm test`. If the repo lists real-Obsidian checks somewhere (for example
   `docs/develop/deployment.md` or an inventory that `npm run docs:inventory:check`
   enforces), add it there so `npm run docs:check` stays green.
4. If real Obsidian cannot be launched on athena (missing snap or Xvfb, or CDP refused),
   do not fake it. Record the exact failure on `bob-cli-ye`, leave `ye` open, and say so
   in the epic close note.

### 3. Close the two task beads

Read the `sase_beads.md` reference memory first, then close each bead on its own.

- `sase bead close bob-cli-wx --note "Verified on bob-cli <sha> / bob-plugins <sha>: <failing-before> -> <passing-after>"`.
  Failing-before (already recorded by the lander): with `7af52d31^` `docs-check.sh`,
  "cache clone build ignores the caller's CARGO_TARGET_DIR" failed. Add your own
  failing-before for the build-dir assertion, then your passing-after test run and the
  step 1.4 build-dir evidence.
- `sase bead close bob-cli-ye --note "..."`, only if step 2 passed in real Obsidian.
  Failing-before (recorded on the bead): with `653-plugin-task-split.js` reverted and
  rebuilt, the gesture test failed "lf: Split task anchor could not be resolved; the
  split was rolled back" (25/26). Passing-after: 26/26, plus the real-Obsidian report.

### 4. Close epic bob-cli-104 (final step)

1. Run `sase bead epic-symbols bob-cli-104`. At planning time it printed
   `No --epic-symbol entries for bob-cli-104.` For any entry that appears, resolve the
   symbol: wire it up, privatize it, add a non-test pragma, or delete it, per the
   Symvision epic-whitelist policy. Re-key a Justfile line to a still-open bead only if
   that bead truly needs the exemption.
2. Close the epic. Never use `--force`; every phase bead is already closed. Pass this
   note, adding step 1–3 results and your SHAs:

   `sase bead close bob-cli-104 --note "<verification>"`

   The note summarizes the lander's verification as follows:
   - Integrated gates:
     - bob-cli `e9a7bb4dd` plus the landing docs-gen commit: `just check` passed 16,361
       / 0 failed, and `just docs-check` passed all gates.
     - bob-plugins `104d39dd`: `npm run build:check` passed. Three consecutive
       `npm test` runs each had test:perf 53/53 and 12,710 unit passes. The only unit
       failures were three non-epic tests: two bob-ref protocol tests (recorded on
       `bob-cli-10a`) and the nav-hotkeys bundle ceiling (filed as `bob-cli-10b`).
       `npm run docs:check` with `BOB_CLI_DIR` on the integrated tree passed.
   - Failing-before: every Rust regression for xd, xc, xb, xa, xe, yk, and yl failed on
     a tree with the product fixes reverted. The JS cancel vectors, close-field twins,
     docs-check, and split-gesture tests also failed with their fixes reverted.
   - A combined day file (cancellation, blocked consumption, completed prose duplicate,
     closed timed row) through `bob task reconcile` behaved correctly: dry-run equals
     live, the second run is byte-stable, notes and recorded time are kept, and there
     are no duplicate live identities.
   - 15 of 17 epic beads closed individually, plus wx and ye from this tale.
   - Stale beads closed on re-check: hs, tf, fo, vh, rq, s4 (superseded), s7, sc, x6,
     ss, t0, u1, l6, and z7 (superseded as a duplicate of pg). Left open with notes: vc
     (apollo only), ej, and rh.
   - Follow-up triage recorded on the epic: `bob-cli-10b` and `bob-cli-10c` filed, a
     DISCOVERED ISSUE recorded on `bob-cli-10a`, and the rest declined as resolved.
   - The Took fail-closed override that 104.10 changed in
     `task_status_hooks/structure.rs` matches the bob-cli-109 plan ("never the
     last-completed dump") and is left to that epic's lander.

3. Run `just symvision` if the bob-cli justfile has that recipe. At planning time it did
   not (`just --list` shows none). In that case, say in your final response that it was
   unavailable.
4. Set `status: done` in the frontmatter of the epic's plan file, the PLAN path that
   `sase bead read bob-cli-104` shows (`plan:202612/ranked_beads_fix_train.md`). Change
   nothing else in that file.
5. `bob-cli-104` has no `parent_bead`, so nothing further cascades.

## Verification

- bob-plugins: `node --test scripts/test-docs-check.mjs`, `npm run build:check`,
  `npm run docs:check`, the step 1.4 build-dir evidence, and the real-Obsidian Task
  Split report.
- `sase bead read bob-cli-104` shows CLOSED, and `bob-cli-wx` and `bob-cli-ye` are
  closed or carry notes explaining why not.
