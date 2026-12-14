---
tier: epic
title: Name the exact bob and Mac Capture build in the capture panel
goal: 'The capture panel shows the bullet-b glyph plus the exact bob-cli and bob-mac-capture
  builds that are running, and every clean installed build of either program has a
  version string that names its commit, without touching release-train version numbers.

  '
decisions:
  title_labels:
    ask: How should the panel title say which version is which?
    choices:
      cli_app: '`CLI 0.8.0+… · APP 0.1.0+…`; each number says which program it names'
      cli_mac: '`CLI 0.8.0+… · MAC 0.1.0+…`; same layout, the app half is labelled
        MAC'
      unlabelled: Two bare versions, bob first; you learn the order, Settings spells
        it out
    default: cli_app
    why: Two unlabelled numbers are a puzzle, and the glyph cannot label both halves
    answer: cli_app
  title_warnings:
    ask: Which builds should show amber text in the title?
    choices:
      every: 'Anything that does not name one clean commit: dirty, unstamped, unknown,
        not found'
      dirty_missing: Only dirty builds and a missing bob; unstamped and unknown stay
        grey
      hide_dirty: As `every`, but dirty never shows in the title; only Settings reveals
        it
    default: every
    why: Amber then has one meaning, and a silent dirty build is how bug reports go
      wrong
    answer: every
  sha_length:
    ask: How many commit characters should a version carry?
    choices:
      nine: '`g9b60a310a`; matches SASE and stays unique across the whole history'
      seven: '`g9b60a31`; GitHub''s length, about 24 pt narrower in the title'
    default: nine
    why: It fits the 620 pt minimum panel, so the shorter form buys nothing
    answer: seven
  mark_breaking:
    ask: Mark the new `bob --version` output as a breaking change with `!`?
    default: false
    why: Tagged builds print the same bytes; `!` would make the next release 0.9.0
    answer: false
  record_stamp_decision:
    ask: Record the build-stamp rule as a decision so nobody later moves it into build.rs?
    default: false
    memory:
    - decisions:installed-builds-name-their-commit
    answer: false
phases:
- id: host-currency
  title: Teach bob-host-currency to read commit-stamped versions
  depends_on: []
  size: small
  description: 'host-currency: parse stamped versions, answer --commit by ancestry,
    and add the tool''s first offline test.'
- id: cli-stamp
  title: Stamp bob --version with the built commit
  depends_on:
  - host-currency
  size: medium
  description: 'cli-stamp: add scripts/build-version, stamp just install and release
    binaries through BOB_BUILD_VERSION, and update tests and docs.'
- id: mac-stamp
  title: Stamp the Mac app bundle with its commit
  depends_on: []
  size: small
  description: 'mac-stamp: add Scripts/build-version, write the identity into the
    copied Info.plist before signing, and assert it in macOS CI.'
- id: mac-title
  title: Redesign the capture-panel title
  depends_on:
  - mac-stamp
  size: medium
  description: 'mac-title: drop the BOB wordmark and show the glyph with both versions,
    per-side accents, honest states, and reviewed renders.'
- id: mac-settings
  title: Show and copy both versions in Settings
  depends_on:
  - mac-title
  size: small
  description: 'mac-settings: add two selectable version rows and a Copy Versions
    button, then update the settings docs.'
proposed_by: bbugyi200.apollo.research.97.plan
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-13 15:54:34
status: done
bead_id: bob-cli-xr
---

- **PROMPT:** [prompts/202612/version_identity.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/version_identity.md)
- **BEAD:** [bob-cli-xr](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-xr/README.md)

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                                                                     | Why                                                                                                   |
| ------------ | -------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| derives-from | [research:202612/capture_panel_version_identity/capture_panel_version_identity__final.md][1] | The lead report's recommended design, requirement adjustments, and defaults are this plan's baseline. |

[1]:
  https://github.com/bobs-org/bob-cli--research/blob/main/202612/capture_panel_version_identity/capture_panel_version_identity__final.md

<!-- sase:links:end -->

# Name the exact bob and Mac Capture build in the capture panel

## Outcome

```text
today:   ● ● ●        [b•]  B O B  (0.8.0)
after:   ● ● ●        [b•]  CLI 0.8.0+130.g9b60a310a · APP 0.1.0+926.gca8f86cf8
```

This plan covers the vault task `^better-versions` in `bob.md`:

1. Remove the `BOB` wordmark and keep the bullet-b glyph.
2. Show both the bob-cli and the bob-mac-capture version.
3. Make each version unique for a commit, in the style SASE uses.

It implements the recommended design in
`research:202612/capture_panel_version_identity/capture_panel_version_identity__final.md`.
That report was written after this request was launched, and Bryan has not reviewed it.
Review this plan on its own terms.

**Why it is worth doing.** `bob --version` prints `bob 0.8.0` for every commit since the
last release, which is 130 commits today. The Mac app has no visible build number at
all: its `Info.plist` has said `0.1.0` / `1` for 926 commits. The panel title therefore
shows a trusted-looking number that cannot answer "which build am I running?".

## Design rules that hold in every phase

- **Two identities, kept apart.** The _publish_ version (Cargo.toml, crates.io,
  CHANGELOG, every JSON `bob_version`, `CFBundleShortVersionString`) stays as it is. The
  new _display_ version appears only in `bob --version`, the app's plist, the title, and
  Settings. No agent edits a Cargo.toml version or CHANGELOG.md
  (`decisions:bob-cli-releases-ride-a-daily-train`,
  `decisions:release-bumps-merge-back`).
- **Stamp at build time.** Neither binary ever runs `git`. A runtime probe would
  describe wherever the checkout has moved to, not what was installed.
- **The Mac stays a presenter.** It parses the string `bob --version` prints and reads
  its own plist. It computes nothing about bob
  (`decisions:mac-capture-is-a-thin-client`).
- **No keystroke cost.** The only lane involved is the existing `bob-version` lane,
  which runs at launch, on Recheck Bob, and on a panel show after the executable
  changed. No `capture-*` lane, cache, or scheduler changes, so there is no before/after
  bench to run (`decisions:capture-keystrokes-have-latency-budgets`). A phase that finds
  itself touching a measured lane has gone out of scope.

### Display-version grammar

Both repositories use this grammar.

| Build state                                                  | bob-cli                                                                | bob-mac-capture                        |
| ------------------------------------------------------------ | ---------------------------------------------------------------------- | -------------------------------------- |
| Clean, exactly at tag `v<base>`                              | `0.8.0`                                                                | no tags exist yet                      |
| Clean, past the tag                                          | `0.8.0+130.g9b60a310a`                                                 | `0.1.0+926.gca8f86cf8` (total commits) |
| Dirty                                                        | `0.8.0+130.g9b60a310a.dirty`, or `0.8.0+0.g781fa1724.dirty` at the tag | `0.1.0+926.gca8f86cf8.dirty`           |
| Count not knowable (shallow, tag missing or not an ancestor) | `0.8.0+g9b60a310a`                                                     | `0.1.0+gca8f86cf8`                     |
| No git, or stamping was bypassed                             | `0.8.0+unstamped`                                                      | `0.1.0+unstamped`                      |

The SHA is the identity; the count is a hint about how far past the release a build is.
`.dirty` is a warning, not a fingerprint: two different dirty trees on one commit share
a string. `+` is SemVer build metadata, so these strings never sort before their release
the way `git describe` output (`0.8.0-130-g…`) would.

> [!decision] sha_length = seven Use 7 characters wherever this plan shows 9. Parsers
> still accept 7 to 40 hex characters, so neither repository depends on the other's
> choice.

### The `build-version` script

Each repository gets its own small script, `scripts/build-version` (bob-cli) and
`Scripts/build-version` (Mac). It prints one line, always exits 0, and never fails a
build. I prototyped the bob-cli rules in scratch repositories and got the expected
string for each row; the Mac's total count and the explicit shallow check are new here:

- **Base.** Read it from the `[package]` version in `Cargo.toml`, or from
  `CFBundleShortVersionString` in `Resources/Info.plist`. Parse the plist with plain
  text tools, because the script's tests run on Linux where `PlistBuddy` does not exist.
- **Unstamped.** Print `<base>+unstamped` when git fails, there is no commit, or
  `git rev-parse --show-prefix` is non-empty. The last case is a source copy sitting
  inside some other checkout; it must not borrow that repository's commit.
- **SHA.** Slice the full `git rev-parse HEAD^{commit}`. Do not use `--short=9`: git
  lengthens it when ambiguous, which would give one commit two names on two machines.
- **Dirty.** Any tracked change, or an untracked non-ignored file under a build input:
  `src/` and `crates/` for bob-cli, `Sources/` for the Mac.
- **Count.** If `v<base>` is an ancestor of HEAD, count the commits after it. Otherwise
  bob-cli omits the count. The Mac uses the total commit count when the repository has
  no `v*` tag, and switches to tag distance by itself once one exists.
- **Shallow clones.** Check `git rev-parse --is-shallow-repository` explicitly and omit
  any non-zero count. `git rev-list --count` does not fail in a shallow clone; it
  returns a small wrong number.
- Call git with `--no-optional-locks`, and stay compatible with the bash 3.2 that ships
  with macOS.

## Phase `host-currency`: read stamped versions (bob-cli)

`scripts/dev/bob-host-currency` extracts the version with
`^VERSION=bob \([0-9][0-9.]*\)$`, so it would report every stamped host as `unknown`.
This phase lands first so the tool never breaks, and it gets better at the same time: a
stamped host can answer `--commit` exactly.

Verdict for a host when `--commit` is given:

| Installed version                                         | Result                                                              |
| --------------------------------------------------------- | ------------------------------------------------------------------- |
| SHA found in this clone, every `--commit` is its ancestor | `current`                                                           |
| SHA found, at least one `--commit` is not its ancestor    | `behind`, naming the missing commits                                |
| SHA not in this clone                                     | `unknown`, with a hint to run `git fetch`                           |
| No SHA (tagged, unstamped, or an older bob)               | today's comparison of `<base>` with the earliest containing release |

- Accept every grammar row above with 7 to 40 hex characters, and mention `dirty` in the
  detail column.
- When no release contains the commits yet, a stamped host can still be `current`.
  Adjust the `Required release:` header so it does not imply otherwise.
- `--probe` keeps its meaning: probes decide and the release row is informational. Exit
  codes are unchanged.
- Update the help text. It currently says probes exist for hosts ahead of the newest
  release "whose bob --version still prints that release"; that is now true only for
  builds without a stamp.
- Add `scripts/dev/test_bob_host_currency.py`, the tool's first real test, and wire it
  into `just check-scripts`. Use a temporary git repository and a fake `ssh` on `PATH`;
  it must never reach a real host. Cover all four rows, a dirty build, and an old plain
  `bob 0.8.0`.

Done when `just check-scripts` passes. Commit with a type that does not trigger a
release, such as `chore(dev): …`: this is a maintainer tool, not part of the shipped
CLI.

## Phase `cli-stamp`: name the commit in `bob --version` (bob-cli)

**Mechanism.** The stamp enters through the environment variable `BOB_BUILD_VERSION` and
is read with `option_env!` **only in `src/main.rs`**. This is the key constraint. The
report measured a commit-only rebuild at about 1 s this way and about 49 s with a
git-aware `build.rs`, because a build script's output invalidates the whole library. I
checked the mechanism again on a small crate with this repository's `local-install`
profile: cargo recompiled only the bin target when the variable changed, was removed, or
was emptied. Reading it anywhere under the library brings the full rebuild back.

1. Add `scripts/build-version` with `scripts/dev/test_build_version.py`, which covers
   every grammar row plus untracked files inside and outside build inputs, annotated and
   lightweight tags, a linked worktree, a nested copy, and a tag that is not an
   ancestor. Isolate the tests from the user's git config and add them to
   `just check-scripts`.
2. `src/main.rs` picks the stamp, treating an empty value as absent, and falls back to
   `concat!(env!("CARGO_PKG_VERSION"), "+unstamped")`. It passes the string to
   `run_bob`, which stores it once for `build_cli()` (`src/runner.rs:2391`) to use in
   `.version(…)`. `build_cli()` has three callers plus a unit test, so a set-once value
   in `runner` is simpler than a new parameter on each.
3. `justfile` `install`: compute the stamp before the build and add
   `BOB_BUILD_VERSION="$stamp"` beside `RUSTC_WRAPPER=`. Afterwards run the script again
   and, if the answer changed, warn on stderr that the checkout moved during the build.
   The warning never fails the install.
4. `.github/workflows/release-binaries.yml`: before the upload action, compute the
   stamp, fail if it is not exactly `${TAG#v}`, and export it through `GITHUB_ENV`.
   After the build, run the built `bob --version` and fail on a mismatch. Two traps:
   - The `binaries_tag` retry runs today's workflow against an _old_ tag that has no
     `scripts/build-version`. When the script is missing, skip the stamp; that tag's bob
     already prints the bare version.
   - The action builds and uploads in one step, so the first check is the one that
     prevents a bad upload. Confirm the built binary's path from the pinned action
     rather than assuming it.

   Extend `tools/release/test_binaries_contract.py` to pin the stamp step, its order,
   and the final check.

5. Leave every other `CARGO_PKG_VERSION` use alone: script cache directory, HTTP
   User-Agent, vault cache, catalog, completion reports and receipts, source store. This
   also keeps private SHAs out of requests to third parties.
6. `tests/cli/help.rs`: derive the expected line from the same `option_env!` rule so the
   test passes stamped or not, and assert that the base is still the crate version.
   Update its comment about the Mac parser.
7. Docs (`just docs-check`):
   - `docs/reference/releases.md`, "Check your version": explain the forms above, and
     say that the part before `+` is what to compare with GitHub Releases.
   - `docs/guides/install-a-tagged-release.md`: archives print `bob X.Y.Z`, while
     `cargo install --git --tag` prints `bob X.Y.Z+unstamped`, and both are fine.
   - `docs/guides/install-everything.md`: show a stamped sample.

**Verify** with a real install into a temporary root:
`cargo install --path . --locked --profile local-install --root <tmp>` with the variable
set, then again with a different value. Confirm the output changes and only the `bob`
bin recompiles. Do not run `just install` for this; it would replace the host's bob and
its shell completion. Then run `just check`, `just check-scripts`,
`just check-release-tools`, and `just docs-check`, using `/sase_monitor` for the long
ones.

> [!decision] mark_breaking = no Commit as
> `feat(cli): name the built commit in bob --version`. Release builds print the same
> bytes as before, the line is still `bob <semver>`, and the deployed Mac parser already
> accepts it.

> [!decision] mark_breaking = yes Commit as `feat(cli)!: …` with a `BREAKING CHANGE:`
> footer describing the `+` suffix on builds that are not at a release tag.

> [!decision] record_stamp_decision Write the record through `/sase_memory_write` in
> this phase: installed builds name their commit; the stamp enters through the
> environment and only the bin crate reads it; release numbers and JSON contracts stay
> with the train. Cite the rebuild measurement.

This phase is useful alone: the Mac app already installed accepts the new string and
will show `BOB (0.8.0+130.g9b60a310a)`.

## Phase `mac-stamp`: stamp the bundle (bob-mac-capture)

1. Add `Scripts/build-version` with `Scripts/test_build_version.py`. Wire the test into
   `just check-scripts` and the "Check scripts" step of `.github/workflows/ci.yml`.
2. `Scripts/bundle.sh`: compute the identity before the build. After copying
   `Info.plist` and **before** `codesign`, use `/usr/libexec/PlistBuddy` on the copy
   only:
   - add `BobDisplayVersion`, the display string;
   - add `BobGitCommit`, the full SHA, when there is one;
   - set `CFBundleVersion` to the total commit count when it is knowable, otherwise
     leave `1`.

   Warn when the checkout moved during the build. Send every message to stderr: stdout
   must stay the app path, because `Scripts/install.sh` and CI read it.

3. `CFBundleShortVersionString` stays `0.1.0`. Apple allows only digits and periods
   there, and the snooze wake claim writes that value
   (`SnoozeWakeNotifierClaim.swift:43`). `Resources/Info.plist` is not edited.
4. The scratch copy that this repository's AGENTS.md tells agents to build (rsync
   without `.git`) must still bundle, as `0.1.0+unstamped`.
5. `ci.yml`: set `fetch-depth: 0` on the checkout. Extend "Verify plist and signature"
   to require a clean, counted `BobDisplayVersion` equal to what the script prints, an
   integer `CFBundleVersion`, and an unchanged short version. If CI reports `.dirty`,
   find what modified the tree; never strip the marker.
6. Docs: describe the stamp in `docs/develop/build.md`, and in `docs/install.md` show
   how to read the installed build with `PlistBuddy`.

## Phase `mac-title`: the title (bob-mac-capture)

### What it looks like

One line, centred on the traffic lights, exactly where the title is now.

| Element       | Treatment                                                                               |
| ------------- | --------------------------------------------------------------------------------------- |
| Glyph         | Existing code-drawn bullet-b, 13 → 14 pt, secondary; its `!` form when bob is not found |
| `CLI` / `APP` | About 9.5 pt uppercase, tertiary                                                        |
| Version       | 11 pt medium, monospaced digits, secondary                                              |
| Separator     | A middot, tertiary, with even space on both sides                                       |
| Just updated  | That half's version in accent colour, semibold, for one panel show                      |
| Warning token | `.dirty`, `+unstamped`, `unknown`, `not found` in the app's warning orange              |

Align the text on a shared baseline and centre the glyph on the line. The wordmark, its
tracking constant, and the parentheses go away.

Colour the **warning token** rather than the whole half. A freshly installed dirty build
can then show an accent-coloured `0.8.0+130.g9b60a310a` followed by an orange `.dirty`:
both facts stay visible and neither colour has to win.

> [!decision] title_labels = cli_mac Use `MAC` instead of `APP` in the title. VoiceOver
> says "Mac".

> [!decision] title_labels = unlabelled Omit both labels, keep bob first, and keep the
> middot. VoiceOver still names each half.

> [!decision] title_warnings = dirty_missing `+unstamped` and `unknown` use the normal
> version colour.

> [!decision] title_warnings = hide_dirty Drop `.dirty` from the title text only.
> VoiceOver, Settings, and the copied text keep it.

### States

| Situation                                | Title                                                     |
| ---------------------------------------- | --------------------------------------------------------- |
| Both known and clean                     | `CLI 0.8.0+130.g9b60a310a · APP 0.1.0+926.gca8f86cf8`     |
| bob is a tagged release                  | `CLI 0.8.0 · APP …`                                       |
| First read still running                 | `CLI … · APP 0.1.0+926.gca8f86cf8` (tertiary, no spinner) |
| `bob --version` failed or was unreadable | `CLI unknown · APP …`                                     |
| bob not found                            | `!` glyph, `CLI not found · APP …`                        |

Neither half ever disappears. A refresh keeps showing the last good version until the
new read finishes, as today.

### How to build it

- **`CaptureCore` (portable, tested on Linux).** Add a small value type that splits a
  display version into base, count, SHA, dirty, and unstamped. Raise
  `BobVersion.maxLength` from 32 to 64. Rework `CapturePanelTitlePresentation` into two
  halves, each with a state (pending, known, unknown, not found), its text, its warning
  token, and its own updated flag. Keep the warning rule and all spoken text here so
  they are testable without a Mac.
- **App identity.** Read `BobDisplayVersion` once at launch and keep it for the life of
  the process: the running app must report the build it is, even after a newer bundle
  replaces it on disk. Without the key, show `<short version>+unstamped`; without a
  usable plist (tests, `swift run`), show `unknown`. Inject the value so tests never
  read the test runner's bundle.
- **Updated accent.** Reuse `BobVersionAcknowledgement`, one instance per half. Keep the
  `bobVersionAcknowledged` key for bob and add a separate key for the app. A Mac rebuild
  must tint only `APP`, and a bob install only `CLI`. The machine accepts the first
  value it ever sees silently, so `APP` does not tint on its first launch after this
  lands; `CLI` does, once, because its string changed.
- **Pending is new.** `BobVersionStore` starts with `lastReadFailed = true` and today
  shows the same thing for "still reading" and "failed". It needs a distinct first-read
  state.
- **Window title and VoiceOver** still say Bob. Window title:
  `Bob · CLI 0.8.0+130.g9b60a310a · APP 0.1.0+926.gca8f86cf8`. VoiceOver:
  `Bob, CLI 0.8.0 plus 130 commits, updated; App 0.1.0 plus 926 commits`. Speak
  "unstamped build", "uncommitted changes", "version unknown", and "not found" in words,
  and never spell out a hash.
- **Unchanged:** `.allowsHitTesting(false)`, `.lineLimit(1)`, `.fixedSize()`, 50%
  dimming when inactive, Reduce Motion, and panel metrics. No popover, tooltip, or
  clickable title.

### Prove it

- Hosted layout tests at 760 and 620 pt: the title stays centred, clears the zoom
  button, and leaves the eye line and content metrics identical in **every** state
  above. Add a worst case with both halves dirty, plus a longer future one such as
  `0.10.12+1234.g9b60a310a.dirty`. If only the future case collides at 620 pt, drop the
  counts from both halves when space is short. Never truncate and never drop a SHA.
- Store tests: each half acknowledges independently, pending becomes known or unknown,
  the last good value holds during a recheck, and a missing bob still shows the app
  half.
- Render the title through `RenderFixtureWriter` in light and dark at both widths:
  normal, updated CLI, updated APP, dirty, unstamped, unknown, not found, pending.
  Download the CI `render-fixtures` artifact, **look at the images**, and adjust size,
  spacing, and contrast until the line reads calmly. Passing tests alone do not finish
  this phase. Save the final light and dark renders with `/sase_artifact`.
- Docs: rewrite the Title bullet in `docs/capture-panel.md`, removing "Master builds
  report the last release", and the `--version` line in `docs/protocol.md`, which says
  "hidden on failure".

## Phase `mac-settings`: Settings › Bob (bob-mac-capture)

Replace the single `Version` row (`SettingsView.swift:34`) with two:

| Row             | Value                                                             |
| --------------- | ----------------------------------------------------------------- |
| Bob CLI         | `0.8.0+130.g9b60a310a`, or `Checking…`, `Unknown`, `Not resolved` |
| Bob Mac Capture | `0.1.0+926.gca8f86cf8`                                            |

Both are monospaced and selectable, and both come from the store behind the title, so
the two can never disagree. Recheck Bob refreshes the CLI row; the app row is fixed for
the running process. The CLI value loses its old `bob ` prefix because the label now
says it.

Add a **Copy Versions** button that briefly confirms the copy and writes:

```text
bob-cli 0.8.0+130.g9b60a310a
bob-mac-capture 0.1.0+926.gca8f86cf8
bob: ~/.cargo/bin/bob
```

The path is the executable the app actually resolved, with the home directory shortened
to `~`. Leave that line out when bob is not resolved, and say `unknown` or
`not resolved` on the first line when that is the truth. Never include the vault path or
the environment. Build the text with a pure `CaptureCore` function and test every case
on Linux.

Update the Bob table in `docs/settings.md`. Render the section in light and dark and
review the images as in `mac-title`.

Finish by recording the follow-ups below as `PROPOSED FOLLOW-UP:` notes on this phase's
bead.

## Rules for the Mac phases

Read that repository's AGENTS.md first. Run `just portable-check` and
`just check-scripts`, compile the macOS targets in a scratch copy on the Mac when it is
reachable, run `Scripts/macos-ci-check` before landing, and watch the exact-SHA macOS
run to green with `/sase_monitor` after pushing. Never use Bryan's checkout or
`just install` on that Mac. Edit the Mac docs in bob-mac-capture only: the copies under
`docs/reference/mac-capture/` in a bob-cli checkout are mounted from it. Run its
`just docs-check` after docs changes.

## Finished when

- `bob --version` from `just install` names the commit; from a release archive it prints
  exactly the tag's version.
- Installing any two clean commits of either repository shows two different strings.
- The title shows the glyph and both versions, no `BOB`, and an honest state for every
  row in the states table, with reviewed light and dark renders.
- Settings shows and copies both versions.
- `bob-host-currency --commit` answers correctly for stamped hosts.

Bryan sees the result after his next `just install-all` on the Mac. He closes the vault
task himself; no phase edits the vault.

## Where this plan departs from the report

I checked the report's claims against both repositories. Its anchors are right. The code
adds these corrections:

| Report                                                       | This plan                                                                           |
| ------------------------------------------------------------ | ----------------------------------------------------------------------------------- |
| Release job stamps through the script in the tagged checkout | Must also work for older tags that lack the script                                  |
| A failed count probe omits the count                         | In a shallow clone the probe succeeds with a wrong number, so check for shallowness |
| `git rev-parse --short=9` gives a fixed length               | It can lengthen, so slice the full SHA                                              |
| Update `bob-host-currency` in the same change as the stamp   | Land it first, with the test it never had                                           |
| Amber or accent colours a whole half                         | Amber colours only the warning token, so both can show                              |
| First stamped string tints once                              | True for `CLI`; the app half is silent on first sight by design                     |
| Untracked files under `src/` mean dirty                      | Also `crates/`, which is compiled too                                               |

The report's open questions without a decision above use its defaults, because the
difference is small or its alternative was already rejected there: parser limit 64,
`CFBundleVersion` set to the commit count, `+unstamped` for builds without git, no count
when it is unknowable, Copy Versions without full SHAs, and unchanged JSON `bob_version`
fields.

## Follow-ups, not part of this epic

- **Before the first live crates.io publish:** registry installs would print
  `+unstamped`. Add a `build.rs` that reads only `.cargo_vcs_info.json` and never runs
  git, so ordinary rebuilds stay cheap.
- `bob version --format json` for tools that want structured fields.
- Show the display version in Obsidian's Command Mode sheet, which prints the catalog's
  `bob_version` and so has the same stale number.
- `v*` tags for bob-mac-capture, if it ever gets a release rhythm.

Out of scope: update checks or "am I behind?" prompts, a fingerprint for dirty trees,
and any new versioning dependency.
