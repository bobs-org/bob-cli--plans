---
tier: tale
title: Land the just install recovery that was built but never committed
goal:
  Running just install again after a killed compile installs bob, instead of failing at
  the link step every time.
size: small
proposed_by: bbugyi200.apollo.bob-cli-189--review
proposed_with: codex/gpt-6.3-astra
bead: bob-cli-189
create_time: 2026-12-27 11:29:41
status: wip
---

- **BEAD:**
  [bob-cli-189](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-189/README.md)

# Plan: Land the `just install` recovery that was built but never committed

Bryan already approved this fix in `plan:202612/just_install_unfinished_build.md`, and
it was written and passed every check. It never reached `master`. This plan lands the
rescued patch with two small corrections and a faster test of the real failure.

## Where things stand

- **The fix was lost before its commit.** The first run left it uncommitted while a
  monitor ran a full-size drill. The drill's script was in a temporary directory that
  was gone by the time the monitor started, so the drill failed. The checkout was later
  reset for another run.
- **SASE rescued the diff.** All five files are saved as
  `file:explicit:7f95d77619db321791e7e56a`. The patch applies cleanly to `21e50e823`,
  and none of those files has changed since it was written.
- **`just install` works on apollo today, but can break again.** Two installs succeeded
  on 27 December, after new commits landed. I did not find out what cleared the damage;
  the shell history has no `cargo clean`. The current build still shares its LTO keys
  file with the previous one, which is what lets a killed compile damage both.

## Cause, reproduced again

rustc before 1.100 rewrites files that a finished incremental build shares with the next
one. Killing rustc while it rewrites those files for `bob_cli` can damage the last good
build too. Cargo then keeps linking the damaged library, so every retry fails with
`undefined hidden symbol: … (.llvm.<number>)`.

A new 30-second drill shows this with the real `install` recipe, real Cargo 1.95.0, and
a small stand-in crate. It sends `SIGTERM` to rustc at the moment it rewrites the shared
file:

| Recipe          | Install after the kill                             | Install after that       |
| --------------- | -------------------------------------------------- | ------------------------ |
| Without the fix | Fails with Bryan's `undefined hidden symbol` error | Not run                  |
| With the fix    | Prints the note, cleans, and succeeds              | Succeeds without a clean |

## Steps

### 1. Apply the rescued patch

Read the approved plan, patch and drill with `sase artifact read <ref> "<reason>"`. Use
`sase artifact path` to pass the two saved files to the commands below.

```bash
git apply --index "$(sase artifact path file:explicit:7f95d77619db321791e7e56a)"
```

It changes these files and nothing else:

| File                                         | Change                                                                                  |
| -------------------------------------------- | --------------------------------------------------------------------------------------- |
| `scripts/lib/bob_shell.sh`                   | Adds `bob_drop_unfinished_build` and `bob_mark_build_finished`                          |
| `justfile`                                   | Calls them before and after the compile in `install`, only when it compiles from source |
| `scripts/lib/ci_build/tests/support.py`      | Teaches the fake Cargo about `metadata`, `clean`, and failed compiles                   |
| `scripts/lib/ci_build/tests/test_install.py` | Adds seven `UnfinishedBuildTests`, and checks that Mac downloads run neither command    |
| `docs/start/install.md`                      | Explains the note and the one-time rebuild                                              |

Read the diff against the approved plan before testing it. If `master` has moved and the
patch no longer applies, use `git apply --3way` and resolve by hand.

Make these two edits to `bob_drop_unfinished_build` after applying the patch. Keep the
artifacts unchanged.

- **Check for surviving build files.** Missing fingerprints alone don't rule out a
  damaged incremental session. Replace the first-build condition with
  `[[ ! -e "$dir/.fingerprint" && ! -e "$dir/incremental" && ! -e "$dir/deps" ]]`. If
  fingerprints are missing but build files remain, the existing scan cannot confirm
  success, so clean. Add an `UnfinishedBuildTests` case that creates only
  `local-install/incremental/bob_cli-x` under `self.build`, expects one clean before
  installation, then none on the next install. Keep the empty-cache test.
- **Bypass the configured compiler wrapper for the clean.** Change `cargo clean` to
  `RUSTC_WRAPPER= cargo clean`, keeping its arguments, redirection and error handling.
  Cargo 1.95 probes `rustc -vV` through the wrapper even for this clean. A failing
  wrapper stops recovery with exit 101 although the install already bypasses it. Have
  fake Cargo's `clean` fail unless `RUSTC_WRAPPER` is set to the empty string. Pass
  `RUSTC_WRAPPER="/bin/false"` on the retry that expects a clean in
  `test_an_interrupted_compile_is_cleaned_once`.

The Mac download path must keep working without Cargo
(`decisions:mac-bob-comes-from-ci-builds`), so both calls stay in the source branch. Do
not edit the version or `CHANGELOG.md`
(`decisions:bob-cli-releases-ride-a-daily-train`).

### 2. Verify

Stage the edits, check that `git diff --cached` covers exactly the five files above and
confirm `git diff --exit-code` is clean. Record the tree ID from `git write-tree` so a
follow-up can identify the tested code. Run the numbered steps in order. Commands within
a step can run together.

1. The install tests and the drill:
   - `PYTHONPATH=scripts/lib python3 -B -m unittest ci_build.tests.test_install`
   - `bash "$(sase artifact path file:explicit:9485292724ad5f2ee18a90d4)" . "$(mktemp -d "$TMPDIR/install-drill.XXXXXXXX")"`

   The drill must end with `DRILL PASSED`. If an `interrupted` or `plain retry` line
   differs, inspect the logs in the reported directory. Retry in a fresh directory if
   the kill missed its moment. With a confirmed interruption and a failing control, a
   wrong `helped retry` or `helped again` line is a real failure.

2. `just check-scripts` and `just docs-check`. Finish `docs-check` before the next step:
   it waits for the same Cargo lock as `check` and gives up after 10 minutes
   (`bob-cli-141`).
3. `sase tool run check`, alone. It typically takes about 38 minutes on apollo.

### 3. Land it as soon as verification passes

If `check` escalates, use `/sase_monitor` to join the printed run with
`sase monitor start -J <run-id> -p verify -n "<instructions>"`. Include the tree ID and
tell the follow-up to inspect the result, address failures and complete step 3 on
success. Wait for the command to exit with `Staged`, then finish the handoff through
`/sase_final` with the bead still open. Do not start a second check or a separate drill
monitor.

In the turn that sees all checks pass, confirm the staged tree ID still matches and
there are no unstaged edits. If the tree changed, reconcile it and repeat verification.
Step 1 recovers both the saved patch and the two edits.

1. Record the return with
   `sase bead return bob-cli-189 -o done -s "<what changed>" -v "<how to check it>" -n "<reason>"`.
   Use `-n` because the host makes the commit after the turn ends.
2. If the final declaration controls `bob-cli-189`, set `bead_action` to `close` on the
   primary commit so the host closes it with the commit. Otherwise run
   `sase bead close bob-cli-189 --note "<what was verified>"` after the return.
3. As the last action, submit the `/sase_final` commit decision for bob-cli with
   `fix(install): recover from an interrupted build`.

## What Bryan will see

- The first `git pull && just install` on apollo prints
  `– can't confirm the last build finished; compiling bob from scratch` once, because
  the current build has no record that it finished. That install is a full `bob`
  compile; recent long compiles there took 8 to 10 minutes. Later installs are
  incremental again.
- The clean removes only Bob's own two crates. A dry run on apollo's real build
  directory listed no third-party dependency.
- After a failed or interrupted compile, the next install rebuilds Bob. This assumes
  successive installs in apollo's native `local-install` or `release` layout. The stamp
  tracks `<build_directory>/<profile>`, so it cannot certify overlapping builds or
  fingerprints under a separate target triple.

## Changed from the approved plan

The full-size drill is gone. It needed three installs of the real `bob` and 13 GiB of
free memory. Its planned kill at compile start could come too early to cause the damage.
The small drill hits the shared file rewrite and also proves that the recipe fails
without the fix. It has no third-party crates, so the dry run above is the evidence for
what the clean removes. Bryan can check the real binary with `bob --version` after his
install.

## Not in this plan

- **Bryan's own checkout and installed `bob`.** Leave both alone; he runs the install.
- **A newer Rust.** Version 1.100 fixes the cause, but it also affects CI, lints, and
  the Mac builds. `bob-cli-18i` tracks that move and the removal of these helpers.
- **What killed rustc.** The approved plan traces `SIGTERM` to the 21:33 UTC build.
  Bryan's attachment shows the later linker failure. `earlyoom` is active on apollo and
  is the likely sender, but its log needs root, so this is not confirmed.
