---
tier: tale
title: Install bob on the Mac from a CI build
goal:
  On an Apple silicon Mac, `just install` downloads the newest CI-built bob for this
  checkout in seconds instead of compiling it for 8 to 43 minutes.
size: medium
decisions:
  failed_download:
    ask: If the CI lookup, download, or verification fails, what should just install do?
    choices:
      stop: Keep the installed bob, exit 1, and print the command that compiles here
      compile: Start the 8 to 43 minute compile on the Mac without asking
    default: stop
    why: a network blip should not start the compile this work exists to avoid
    answer: stop
  train_record:
    ask: Should the decision records say that per-commit Mac builds are not versions?
    memory:
      - decisions:bob-cli-releases-ride-a-daily-train
      - decisions:mac-bob-comes-from-ci-builds
    default: true
    corrects: bob-cli ships only through the scheduled release train
    answer: true
proposed_by: bbugyi200.athena.bob-cli-12a--review
proposed_with: codex/gpt-6.3-astra
bead: bob-cli-12a
decided_by: reviewer
decided_via: tui
create_time: 2026-12-21 22:20:43
status: wip
---

- **BEAD:**
  [bob-cli-12a](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-12a/README.md)

# Install bob on the Mac from a CI build

Sponsoring task bead: `bob-cli-12a`.

## Outcome

On an Apple silicon Mac, `just install` and `just install-all` download a `bob` that
GitHub Actions already built from `master`. Linux keeps compiling as it does today.

Compiling `bob_cli` needs about 8.7 GB of memory and the Mac has 8 GB, so it swaps
(`research:202612/mac_install_compile_time/mac_install_compile_time.md`).

When CI is catching up, show the gap and the workflow status on a second line.

```text
  ✓ CI build 0.10.0+141.gd68ca21 · 32 MB · 9s
  – 2 newer commits are missing · Mac build running (started 9m ago)
```

## Why a rolling prerelease

On 2026-12-21 the Mac had no working `gh` login over SSH. Public release assets work
with plain `curl`. One anonymous API request returns the asset names, sizes and SHA-256
digests (60 requests per hour).

Repacking the four v0.10.0 binaries together with a 192 MiB xz dictionary shrank the 146
MB gzip package to 32 MB. Python 3.9 and 3.12 each unpacked it on the Mac in about 2.5 s
and `bob` ran. The last two Mac release builds took 23 minutes each.

## Shared contract

CI and the installer share a Python 3.9+ standard library package in
`scripts/lib/ci_build/`.

- Use one prerelease with a fixed tag `mac-builds`. Each
  `bob-<40-character sha>-aarch64-apple-darwin.tar.xz` contains `bob`, `bob_pomodoro`,
  `bob_notify` and `tmux_bob_pomodoro` at its root.
- Compare `Cargo.toml`, `Cargo.lock`, `rust-toolchain.toml`, `src`, `crates`,
  `scripts/build-version` and the scripts in `Cargo.toml`'s `include` list. Test that
  this covers every positive entry except README, CHANGELOG and LICENSE.
- Consider only uploaded assets for the target commit or its ancestors. Prefer equal
  build inputs, then the fewest missing commits.
- Resolve clean `bob --version` stamps through a unique Git commit prefix (`+N.g<sha7>`
  or `+g<sha7>`) or the tag `vX.Y.Z` for a bare version. Dirty, ambiguous and unstamped
  versions cannot prove a match.

## CI in `.github/workflows/mac-build.yml`

Trigger on pushes to `master`, `workflow_dispatch`, and
[`workflow_run`](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#workflow_run)
for `Release` with `types: [completed]` and `branches: [master]`. The train's
`GITHUB_TOKEN` push
[doesn't trigger push workflows](https://docs.github.com/en/actions/how-tos/write-workflows/choose-when-workflows-run/trigger-a-workflow#triggering-a-workflow-from-a-workflow).
Gate jobs on `refs/heads/master`. Pin actions by SHA. Use workflow concurrency group
`mac-build` with `cancel-in-progress: false` so a running build finishes and one run can
wait.

| Job       | Runner and permissions                 | Work                                                                                                                                                                                                                                                                                                               |
| --------- | -------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `needed`  | Ubuntu, `contents: read`               | Check out current `master` with full history, including any merge-back. Pass that SHA to both jobs below. Skip if an eligible build has identical inputs.                                                                                                                                                          |
| `build`   | macos-latest, `contents: read`, 60 min | Check out that SHA with full history and tags. Use `rust-cache`, export `BOB_BUILD_VERSION` from `scripts/build-version`, run `cargo build --locked --release --bins`, and require `bob --version` to print `bob <stamp>`. Pack in one xz stream with a 192 MiB dictionary and upload a one-day workflow artifact. |
| `publish` | Ubuntu, `contents: write`              | Create the prerelease if missing (`--prerelease --latest=false`), upload, then retain the newest 30 builds.                                                                                                                                                                                                        |

On retry, remove a matching
[incomplete upload](https://docs.github.com/en/rest/releases/assets#upload-a-release-asset)
(`starter`) before uploading again. Never overwrite a completed asset.

These builds run independently of the often-cancelled test workflow. Keep the train
workflow unchanged. It alone ships versions and writes `v*` tags and changelogs, per
`decisions:bob-cli-releases-ride-a-daily-train` and
`decisions:release-bumps-merge-back`.

**Protect the daily guard.** In rehearsal mode `tools/release/train_guard.py` takes the
newest GitHub Release `createdAt`, including prereleases. Exclude only `mac-builds` in
`parse_gh_releases_json` so the first upload cannot cost a release day. Read `tag_name`
(REST) or `tagName` (add to `gh release list` fields). Test both forms with a newer Mac
prerelease. Keep drafts, other prereleases and the crates.io check unchanged.

## Installer

Share the offline mode check between the `install` recipe and `scripts/install_all`.
Keep Bash 3.2 compatibility. Detect Python independently of `BOB_INSTALL_UI=0`, which
turns off the UI and digest.

| Situation                                                                                                                                     | Action              |
| --------------------------------------------------------------------------------------------------------------------------------------------- | ------------------- |
| `BOB_INSTALL_FROM=ci` outside Darwin arm64, or an unknown `BOB_INSTALL_FROM`                                                                  | Exit 2              |
| Outside Darwin arm64, or no Python 3.9+                                                                                                       | Compile as today    |
| `BOB_INSTALL_FROM=source`, or `BOB_INSTALL_PROFILE` set                                                                                       | Compile             |
| Build inputs changed locally (including staged or untracked files), commits touching them outside `origin/master`, or missing `origin/master` | Explain and compile |
| Otherwise                                                                                                                                     | Use CI              |

1. **Choose.** Use `curl` to fetch the `mac-builds` release by tag and select for
   `HEAD`. If the release returns 404 or a valid list has no eligible build, explain and
   compile. Timeouts, rate limits and invalid responses follow the decision below.
2. **Check ownership** of all four destinations before running or replacing anything.
   Accept Cargo’s `bob-obsidian` files or files matching a CI receipt in the install
   root (full SHA and file hashes). Preserve the legacy path/Git migration and registry
   refusal. Refuse foreign files even if a stale receipt exists.
3. **Reuse** a complete install when its clean commit equals the chosen build or
   descends from it and is contained in `HEAD`. Never downgrade to repair a missing
   shim.
4. **Download** into private staging on the destination filesystem. Bound retries and
   timeouts, show terminal progress and require matching size and SHA-256. Extract only
   the four expected regular files, once each. Require the staged `bob --version` to
   resolve to the chosen commit.
5. **Install.** With Cargo available, run `bob_prepare_install_root` only now. It can
   uninstall legacy `bob-cli`. Rename files into place, `bob` last. Restore the previous
   files and receipt if a rename or receipt write fails.
6. **Report** gaps against the commit actually installed or kept. When build inputs
   differ from `HEAD`, check the latest `master` run of `mac-build.yml` once. Show
   queued or running status. Otherwise warn and link to the workflow. A status lookup
   failure is nonfatal.

> [!decision] failed_download = stop A failed lookup, download, or verification exits 1,
> keeps `bob`, and prints `BOB_INSTALL_FROM=source just install` as the way to compile
> here.

> [!decision] failed_download = compile The same failures print the reason and continue
> into the Cargo path.

On the Cargo path, use `--force` only for a verified CI install that Cargo does not
track. Clear the receipt after a successful Cargo install. Keep shell completion in both
modes, including shell arguments and quiet mode under `install-all`.

## `just install-all`

- Have `scripts/install_all` pass a temporary result file to the recipe even with the UI
  disabled. Use the returned SHA and lag message in `cli_detail` for both the step and
  summary. Add build warnings to `cli_warning` alongside pull warnings.
- After completion succeeds, pass the same full SHA through `install_ui_mark_installed`
  to `mark-installed -S/--sha SHA`, including standalone installs. Keep the default for
  source installs. Missing commits then reappear in the next “What’s new”.
- In `print_plan` replace Cargo with `--aux bob-cli-ci` in CI mode. Record actual
  downloads with matching step and phase so the median stays separate. Omit the estimate
  when no required build step remains (`plan` requires a `--step`).

## Docs

| Page                                                         | Change                                                                               |
| ------------------------------------------------------------ | ------------------------------------------------------------------------------------ |
| `docs/start/install.md`, `docs/guides/install-everything.md` | CI builds on Apple silicon, `BOB_INSTALL_FROM`, and what to do when a download fails |
| `docs/reference/releases.md`                                 | What the `mac-builds` prerelease is and why it is not a version                      |
| `docs/develop/ci.md`                                         | The new workflow                                                                     |
| `docs/develop/releases/reference.md`                         | The rehearsal guard ignores `mac-builds`                                             |
| `README.md`                                                  | One sentence under Install                                                           |

Read `docs.md` and `cli_rules.md` memory first.

## Memory

> [!decision] train_record Add `mac-bob-comes-from-ci-builds` covering the claim,
> rejected alternatives (Actions artifacts, compiler flags, compiling locally), the
> cost, and what would reopen it. Mark `bob-cli-releases-ride-a-daily-train` superseded
> in part, only for its "ships only through" claim. Keep the existing merge-back pointer
> and add the supersession link to the new decision. Republish with `sase memory init`.

`sase/memory/gotchas.md` repeats that claim, but the plan validator does not accept an
always-loaded note in a memory decision. Do not edit it here. File a `memory` task bead
for it through `/sase_new_task`.

## Tests

Add offline `scripts/lib/ci_build/tests/` to `just check-scripts`. Use temporary
repositories, fixture API responses and fake binaries. Exercise the real `just install`
recipe as well as the `install_ui` sandbox, which stubs the recipe.

- Cover every mode, a tagged release, a merge-back, code changes, no ancestor, missing
  release, incomplete upload and retry, docs-only skip in `needed` and pruning to 30.
- Round-trip the archive. Test equal, newer, older, dirty and unstamped installs,
  missing shims, stale receipts, foreign binaries and switching back to Cargo.
- Test lookup errors, missing or wrong digest, unsafe or duplicate entries, wrong
  version and failed rename. Check the selected failure policy, including an intact
  previous install on stop and no legacy uninstall before verification.
- Check the installed and reused SHA in the summary and watermark, retry digest, warning
  totals, UI disabled, timing isolation and unchanged Linux behavior.

Run `just check-scripts`, `just check-release-tools`, `just docs-check` and
`just check`.

## Live check and finish

1. Land the change and follow `mac-build.yml` with `/sase_monitor`. If the queued run is
   replaced, follow the build containing the change. Record the Mac job duration against
   the 60-minute budget. Confirm public download and that the prerelease stays out of
   Latest.
2. Run
   `python3 tools/release/train_guard.py --explain --paused-value false --repo bobs-org/bob-cli`.
   Check the New York date against the newest qualifying release. Reject a degraded
   lookup.
3. On the Mac over SSH, time `just install` in a temporary clone at the built SHA.
   Isolate `CARGO_INSTALL_ROOT`, home, completion targets and state as in
   `install-smoke`. Verify `bob --version` and no second archive download. Leave Bryan’s
   checkout, install and vault untouched. Clean up. Report an offline Mac in the return.
4. Record `sase bead return bob-cli-12a`, then close it with
   `sase bead close bob-cli-12a --note "<what you verified>"`. Bryan's check is to run
   `just install-all` on the Mac and see a `CI build` line instead of a compile.

## Not in this plan

- Splitting `bob_cli` into crates, which is the lasting fix for its memory use.
- CI builds for Linux or Intel Macs.
- An option to wait for the build of the newest commit.
- Deleting the Mac's 12 GB `target/` directory. It is only needed for local compiles, so
  mention it to Bryan.
