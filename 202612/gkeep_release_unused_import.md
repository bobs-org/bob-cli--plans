---
tier: tale
size: small
title: Stop release builds warning about an unused import in the Keep batch writer
goal:
  Installing or building bob in release mode prints no unused-import warning, and debug
  builds keep their Keep test hooks.
decisions:
  yanked_crate:
    ask:
      Should this change also clear the yanked `pin-project-lite` warning from the same
      install log?
    choices:
      leave: Only the unused import is fixed; installs still print the yanked-crate line
      update:
        One lockfile entry moves from 0.2.17 to 0.2.19, and the install log is clean
    default: leave
    why:
      the task names only the `unused_imports` warning, and a dependency bump is a
      separate change
    answer: update
proposed_by: bbugyi200.apollo.bob-cli-17v
proposed_with: claude/opus
bead: bob-cli-17v
decided_by: reviewer
decided_via: tui
create_time: 2026-12-26 10:11:00
status: wip
---

- **BEAD:**
  [bob-cli-17v](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-17v/README.md)

# Stop release builds warning about an unused import in the Keep batch writer

Bead: `bob-cli-17v` (from Bryan's Bob task "Fix `unused_imports` warning!").

## Problem

`just install` prints this warning:

```text
warning: unused import: `env as bob_env`
  --> src/native/gkeep/batch.rs:29:26
```

`src/native/gkeep/batch.rs` imports `env as bob_env` for the whole module, but only two
functions use it: `maybe_run_before_rename_hook` and `fail_if_injected`. Both are test
hooks under `#[cfg(debug_assertions)]`. Release builds compile their empty twins
instead, so nothing uses the import there.

`just lint` and `just check` deny unused code, but they only build with debug assertions
on, where the import is used. That is why the gate passes.

I reproduced it on master `04fbdb1f7` with
`cargo check --locked --profile local-install --lib --bins`. It reports exactly one
warning, this one.

## Change

In `src/native/gkeep/batch.rs`:

1. Remove `env as bob_env` from the `use crate::native::{…}` list.
2. In the two debug-only functions, call `crate::native::env::var(…)` by its full path.

`src/native/gkeep/sync.rs` (`vault_wait`) and `src/native/vault_rewrite/guarded.rs`
(`die_after`) already write their debug-only hooks this way. The path is compiled only
where it is used, so it cannot become an unused import in either build. An
`#[allow(unused_imports)]` or a `#[cfg(debug_assertions)]` import would also silence the
warning, but would leave a second line to keep in step with the hooks.

The hooks behave exactly as before: same variables, same thread-local test overrides,
and still nothing in release builds.

> [!decision] yanked_crate = update Also run `cargo update -p pin-project-lite` and
> commit the `Cargo.lock` change. A dry run moves only that package, 0.2.17 to 0.2.19.
> Confirm the lockfile diff touches nothing else. Only WebAssembly dependencies pull
> this crate in, so the binaries for Linux and macOS do not change.

## Not included

- No release-profile lint is added to `just lint`, `just check`, or CI. It would mean a
  second full type check of the crate in every run to catch a rare, harmless warning.
- No new test. The warning is a compiler diagnostic; the release check below covers it.
- No version or `CHANGELOG.md` edit; the release train owns both
  (`decisions:bob-cli-releases-ride-a-daily-train`). No CLI or JSON contract changes, so
  the commit is a plain `fix(gkeep): …` without `!`.

## Verification

The first two use different Cargo profile directories, so run them at the same time.

1. `cargo check --locked --profile local-install --lib --bins` finishes with no warning.
   The crate must actually recompile; the output shows `Checking bob-obsidian`.
2. `sase tool run check` passes. Its usual time is about 38 minutes, so run it through
   `/sase_monitor`. It includes `tests/gkeep_pull.rs`, `tests/gkeep_pull_images.rs`, and
   `tests/gkeep_sync.rs`, which drive both hooks (`BOB_GKEEP_TEST_BEFORE_RENAME` and
   `BOB_GKEEP_TEST_FAIL_AFTER_*`) and would fail if a hook stopped reading its variable.
3. `grep -n bob_env src/native/gkeep/batch.rs` finds nothing.

If the full check fails somewhere this change cannot reach, confirm the failure on an
unchanged tree and report it; do not widen this change to fix it.

## Finish

Record the return before closing the bead:

```bash
sase bead return bob-cli-17v -o done \
  -s 'Release builds no longer warn about the unused bob_env import' \
  -v 'Run `just install`; the unused_imports warning for gkeep/batch.rs is gone' \
  -e <commit SHA or SASE ref>
sase bead close bob-cli-17v --note "<what you verified>"
```

Never edit Bob vault files.
