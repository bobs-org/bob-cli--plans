---
tier: tale
title: Make just install recover from an interrupted build
goal:
  Running just install again after a killed or failed compile installs bob, instead of
  failing at the link step every time.
size: small
proposed_by: bbugyi200.apollo.bob-cli-189--review
proposed_with: codex/gpt-6.3-astra
bead: bob-cli-189
create_time: 2026-12-26 17:29:52
status: wip
---

- **BEAD:**
  [bob-cli-189](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-189/README.md)

# Plan: Make `just install` recover from an interrupted build

Bead: `bob-cli-189`. Bryan's `just install` on apollo fails at the link step with
`undefined hidden symbol: … (.llvm.<number>)`, and running it again does not help.

## Cause

This was read from apollo's install logs and build directory, then reproduced on a small
crate.

1. **16:29 UTC**: the last good install. It left a finished incremental session.
2. **21:33 UTC**: the next install failed because rustc was killed with `SIGTERM` in the
   middle of compiling `bob_cli`. The likely sender is `earlyoom`, which picks rustc
   first when memory runs low. Its log needs root, so this is not confirmed.
3. rustc shares files between incremental sessions through hard links, and versions
   before 1.100 rewrite two kinds in place: `thin-lto-past-keys.bin` and `*.pre-lto.bc`.
   The killed compile had therefore already changed the 16:29 session. On apollo both
   sessions still point at one inode for the keys file.
4. **21:52 UTC**: the next install trusted those keys and reused old object files. All
   137 `.llvm.<number>` suffixes that its objects need and lack exist only in the 16:29
   session.
5. **22:04 UTC**: Cargo now considers the bad `libbob_cli` up to date, so each retry
   only repeats the failed link.

Upstream: rust-lang/rust#81280 (open) reports the symptom. rust-lang/rust#159287,
milestone 1.100.0, stops reusing the old session directory.

Results on the small crate, with the same profile settings:

| Tried on the damaged build                                   | Result                                   |
| ------------------------------------------------------------ | ---------------------------------------- |
| Run the build again (rustc 1.95.0)                           | Fails the same way                       |
| Delete `thin-lto-past-keys.bin`                              | Still fails                              |
| Delete `incremental/`                                        | Still fails; Cargo keeps the bad library |
| `cargo clean -p <crate> --profile local-install`, then build | Works                                    |
| Same interruption with rustc 1.100.0                         | The next build works                     |

## Change

Before it compiles, `just install` checks that the last build here finished. If it
cannot tell, it cleans Bob's own crates first. Dependencies stay compiled.

### 1. Two helpers in `scripts/lib/bob_shell.sh`

Put them next to `bob_prepare_install_root`, and keep them safe for bash 3.2 and BSD
`find`.

- **`bob_drop_unfinished_build PROFILE`** runs before the build.
  - Run `cargo metadata --no-deps --offline --format-version 1` once. Extract
    `build_directory` with `sed` so the recipe still works without Python. It can differ
    from `target_directory`. If the command fails or the path cannot be read reliably,
    treat the directory as unknown and go straight to the clean.
  - For a known directory, let `dir` be `<build_directory>/<profile>` and set a local
    `stamp` to `$dir/.bob-install-finished`. Print only that path to stdout, even on the
    first build. Leave stdout empty if the directory is unknown.
  - Skip the clean if the known directory has no `.fingerprint` yet. Otherwise trust the
    build only if the stamp is a file and `find "$dir/.fingerprint" -newer "$stamp"`
    succeeds and prints nothing. A failed scan cannot confirm the build finished.
  - When cleaning, print one line to stderr in the style of the existing `–` notes,
    `  – can't confirm the last build finished; compiling bob from scratch`. Then run
    `cargo clean --quiet --locked -p bob-obsidian -p bob-obsidian-assets --profile "$profile"`.
  - Send any output from the clean to stderr. If it fails, explicitly return its status
    so the install stops before it can link the damaged library.
- **`bob_mark_build_finished STAMP_PATH`** touches the saved path after a successful
  build. Skip an empty path and return success even if `touch` fails.

Add a short comment that gives the reason (rustc before 1.100, with the two upstream
links) and says the helpers can go once the pinned toolchain is 1.100 or newer.

Why `.fingerprint`: Cargo writes `invoked.timestamp` there whenever it starts compiling
a crate, so anything newer than the stamp means a compile started after the last
finished install. These outcomes were checked with real `cargo install` runs:

| Last run                                                          | Next install     |
| ----------------------------------------------------------------- | ---------------- |
| Finished, or had nothing to do                                    | Trusts the build |
| Failed before compiling, such as when dependencies do not resolve | Trusts the build |
| rustc killed                                                      | Cleans first     |
| Compile error                                                     | Cleans first     |

`cargo clean -p` waits for Cargo's build lock, so a second install cannot delete files
under a running one.

### 2. The `install` recipe in `justfile`

In the `from == source` branch only:

- After `bob_prepare_install_root` and the assignment to `profile`, set
  `finished_stamp="$(bob_drop_unfinished_build "$profile")"`. Keep the existing `stamp`
  variable for the version from `scripts/build-version`.
- Call `bob_mark_build_finished "$finished_stamp"` right after `install_ui_run`
  succeeds, before `ci_build_forget` and shell completion.

The CI download path on Apple silicon must run neither, because it has to work without
Cargo (`decisions:mac-bob-comes-from-ci-builds`). `just install-all` calls this recipe,
so it needs no change.

### 3. Tests

Extend the recipe tests in `scripts/lib/ci_build/tests/`, which run the real `justfile`
against fake tools.

- In `support.py`, handle `metadata` and `clean` in `FAKE_CARGO` before the code that
  writes binaries. Neither command receives `--root`.
  - Have `metadata` report distinct temporary paths for `build_directory` and
    `target_directory`. Log `clean` without deleting files. Let either command fail on
    request.
  - Have `install --path` write `.fingerprint/bob-obsidian-x/invoked.timestamp` under
    the selected profile in the build directory. Let it fail before or after that write.
- In `test_install.py`, update the exact command list in
  `test_linux_compiles_exactly_as_before` and cover these cases.
  - The first install skips cleaning and writes the stamp. A second skips cleaning too.
  - Start with a successful install. If the next attempt fails before writing the
    timestamp, the retry skips cleaning.
  - Start with a successful install again. If the next attempt fails after writing the
    timestamp, the old stamp stays unchanged. The retry prints the note and runs the
    exact clean command above once before `install --path`. The following install skips
    cleaning.
  - Existing fingerprints without a stamp trigger a clean, as on apollo. Check that
    `BOB_INSTALL_PROFILE=release` uses its own stamp and cleans only that profile.
  - If metadata fails, clean and build without writing a stamp at a guessed path.
  - If cleaning fails, propagate the exit code without running `install --path`.
  - A successful CI download runs neither `metadata` nor `clean`.

Set file times explicitly where order matters, so the tests do not depend on clock
resolution.

### 4. Docs

In `docs/start/install.md`, under "Everywhere else", update the first-build explanation.
When `just install` cannot confirm that the last build finished, including the first run
with an existing cache but no stamp, it says so and rebuilds Bob's two crates. An
interrupted rustc can leave files that no longer link. The clean keeps third-party
dependencies.

## Verify

- `sase tool run check`, `just check-scripts`, and `just docs-check` pass.
- Run one real drill on apollo from the implementing checkout, through `/sase_monitor`:
  1. Use temporary directories under `$TMPDIR` for `HOME`, `XDG_STATE_HOME`,
     `CARGO_INSTALL_ROOT`, `CARGO_TARGET_DIR` and `CARGO_BUILD_BUILD_DIR`. Keep the same
     paths for all runs. Point `CARGO_HOME` and `RUSTUP_HOME` at the real ones. Set
     `SHELL=/bin/bash` and point `BASH_COMPLETION_USER_DIR` into the temporary home so
     completion stays there too. Unset `CARGO_INCREMENTAL`, which agents get as `0`, to
     exercise the incremental `local-install` profile.
  2. Start only when at least 13 GiB of memory is available, because this recipe skips
     apollo's compile queue.
  3. Run `just install`. Confirm it succeeds and writes the stamp.
  4. Temporarily change `src/lib.rs`, arranging to restore it even if the drill fails.
     Run `just install` again. Send `SIGTERM` only to this run's
     `rustc --crate-name bob_cli` once its fingerprint is newer than the stamp. Confirm
     the install fails and the stamp has not advanced.
  5. Restore the file and run `just install`. Check that it prints the note, rebuilds
     both Bob packages while reusing third-party dependencies, and succeeds. Run
     `"$CARGO_INSTALL_ROOT/bin/bob" --version` to check the new binary.

Then record the return and close the bead:

- `sase bead return bob-cli-189 -o done -s "<what changed>" -v "<how to verify>" -e "<commit-sha>"`.
  If the host will land the commit after the turn and there is no evidence ref yet, use
  `-n "<reason>"` in place of `-e`. Bryan can run `git pull && just install` on apollo.
  With the existing cache it should print the note once and install.
- `sase bead close bob-cli-189 --note "<what was verified>"`.

## Effects to know about

- No manual cleanup is needed on apollo. Its build has no stamp, so the first install
  with this change repairs it.
- Every host that compiles Bob gets one full `bob` compile on its first install, since
  none has a stamp yet.
- After a failed or interrupted compile, the next install is a full `bob` compile.

## Not in this plan

- **The compile queue.** `just install` skips apollo's rustc queue on purpose; the
  dotfiles docs say it is "meant to stay that way". A build can still be killed when
  memory runs low, but running it again now works.
- **The toolchain.** Moving the pin from 1.95.0 to 1.100 or newer fixes the cause in
  rustc, but it affects CI, lints, and the Mac builds, and `bob-cli-140` warns of code a
  later Rust will reject. File a follow-up task bead with `/sase_new_task` to move the
  pin and then remove these helpers.
