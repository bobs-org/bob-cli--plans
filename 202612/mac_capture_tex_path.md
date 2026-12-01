---
tier: tale
title: Mac Capture passes the macOS system PATH to bob so Meeting Notes finds xelatex
goal:
  Filing meeting notes from Bob Mac Capture renders with the installed BasicTeX xelatex
  instead of failing with render_failed.
size: medium
decisions:
  explain_path_miss:
    ask:
      Should bob also say when xelatex is installed but not on PATH, instead of telling
      you to install TeX?
    choices:
      explain:
        bob-cli render errors and the doctor row name the off-PATH xelatex and its
        directory
      skip: Only the Mac Capture PATH fix lands; bob keeps today's install-TeX wording
    default: explain
    why:
      Today's hint said to install TeX you already had, and Terminal doctor says xelatex
      is fine
    answer: explain
proposed_by: bbugyi200.apollo.h0.f0
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-01 13:10:34
status: wip
---

# Mac Capture: give `bob` the macOS system PATH so Meeting Notes can find xelatex

## Problem

In Bob Mac Capture, Meeting Notes mode (Command-M) fails to file clipboard notes. The
sheet shows:

> xelatex command not found; install a TeX distribution that provides xelatex (e.g.
> TinyTeX), then run `bob ref doctor` — `render_failed`

TeX is installed on the Mac. BasicTeX 2026 (Homebrew cask `basictex`) provides
`/Library/TeX/texbin/xelatex -> xetex`, and the installer registers that directory in
`/etc/paths.d/TeX`. An interactive shell finds it, so `bob ref doctor` run from Terminal
reports `xelatex: available`.

## Root cause (verified)

Bob Mac Capture starts every `bob` subprocess with the environment from
`BobEnvironmentBuilder.build()` (bob-mac-capture
`Sources/CaptureCore/BobEnvironment.swift`). It is used once, in
`AppDelegate.configureProcessClient()`, and `BobProcessClient` applies it to every `bob`
call. That builder hard-codes `PATH`:

```
/usr/bin:/bin:/usr/sbin:/sbin:/opt/homebrew/bin:/usr/local/bin:~/.local/bin:~/.cargo/bin:~/bin
```

`PATH` has no `/Library/TeX/texbin`, and the builder ignores the macOS system path
registry (`/etc/paths` plus `/etc/paths.d/*`, the files `/usr/libexec/path_helper` reads
for login shells). `bob ref meet` renders the dossier with pandoc and then xelatex
(bob-cli `src/native/meetings/profile.rs` → `render_profile_pdf` in
`src/native/highlights_ref/note_snapshot/profile.rs`). `xelatex_command()` checks
`BOB_XELATEX_COMMAND` and then `PATH` only. pandoc resolves from `/opt/homebrew/bin`,
but xelatex does not resolve, so the render fails with exactly the screenshot's message.

Reproduced read-only on the Mac with `bob 0.6.0`, using `env -i` and the app's exact
`PATH`:

```
pandoc: available (/opt/homebrew/bin/pandoc)
xelatex: warn (command not found)
latex_packages: skipped (no xelatex)
```

With the same `PATH` plus the `/etc/paths` and `/etc/paths.d/*` entries appended:

```
pandoc: available (/opt/homebrew/bin/pandoc)
xelatex: available (/Library/TeX/texbin/xelatex)
latex_packages: ok (30 checked)
```

The same failure hits every Mac-triggered render route that needs xelatex. Those include
note snapshots and Markdown or web-article `bob ref create` through pandoc's
`--pdf-engine=xelatex`. Every other tool bob shells out to on this Mac (`gog`, `sase`,
`pdftotext`, `rsvg-convert`, `node`, `mutool`) already sits in a directory on the fixed
list, so TeX is the only gap today.

## Governing decisions

- `decisions:mac-capture-is-a-thin-client`: the app owns process orchestration, and the
  environment it spawns `bob` with is part of that. bob stays the only semantic
  authority. The primary fix therefore lands in the app's environment builder, not as a
  Swift-side workaround of bob's behaviour. It also does not use a login shell: the docs
  promise "the app never invokes a login shell".
- `decisions:bob-cli-releases-ride-a-daily-train`: applies to the optional bob-cli step.
  Never edit `Cargo.toml` versions or `CHANGELOG.md`. A message-text change is not a CLI
  or JSON contract break, so the commit subject takes no `!`; the `render_failed` code
  and doctor status tokens stay unchanged.

## Changes

### 1. bob-mac-capture: append the macOS path registry to bob's PATH (required)

Before working there, open the repo with `/sase_repo` (`bob-mac-capture`) and read its
`AGENTS.md`.

`Sources/CaptureCore/BobEnvironment.swift`:

- Add a reader for the system path registry that mirrors `path_helper`:
  `public static func systemPathEntries(etcDirectory: URL = URL(fileURLWithPath: "/etc"), fileManager: FileManager = .default) -> [String]`.
  - Read `etcDirectory/paths`, then every regular file in `etcDirectory/paths.d`, sorted
    by file name (lexical, as `path_helper` does).
  - Split on newlines and trim whitespace. Keep only non-empty lines that start with
    `/`, in order.
  - A missing or unreadable file or directory contributes nothing and is never an error.
    That covers Linux `portable-check` and CI.
- Store the entries on the builder. Add an init parameter
  `systemPathEntries: [String]? = nil` and default it to `Self.systemPathEntries()`, so
  tests can inject entries and `AppDelegate`'s existing call site stays unchanged.
- In `build()`, `PATH` is the existing fixed list, unchanged and in the same order,
  followed by each registry entry not already present. The first occurrence wins.
  Appending keeps the precedence of every tool bob already resolves. The only effect is
  that newly visible directories (`/Library/TeX/texbin`, `/opt/X11/bin`, …) come last.
- Keep `HOME`, `LANG`, `LC_*`, `BOB_DIR`, and `preservedOverrideKeys` behaviour as they
  are.

A TeX install made while the app is running takes effect on the next launch, or on
**Recheck Bob** or a bob settings change, because `reconfigureBobClient()` calls
`configureProcessClient()`, which rebuilds the environment.

`Tests/CaptureCoreTests/BobEnvironmentTests.swift`:

- Existing tests pass `systemPathEntries: []` so they don't depend on the host's `/etc`.
  Keep their assertions.
- New test: with injected entries
  `["/usr/local/bin", "/Library/TeX/texbin", "/opt/X11/bin", "/Library/TeX/texbin"]`,
  `PATH` starts with the exact current fixed list. It ends with `/Library/TeX/texbin`
  and `/opt/X11/bin` once each, in that order. `/usr/local/bin` is not duplicated.
- New test for `systemPathEntries(etcDirectory:)` against a temp directory. Create
  `paths` with blank and whitespace-padded lines, plus `paths.d/TeX`, `paths.d/40-X`,
  and `paths.d/10-a`, one of them holding a relative entry. Assert lexical file order
  after `paths`, trimming, and that blanks and relative entries are dropped.
- New test: a nonexistent `etcDirectory` returns `[]`.

`docs/install.md` (Requirements, right after "The app never invokes a login shell to
find `bob`."):

- Add one or two sentences saying `bob` runs with a fixed `PATH` (list the directories)
  followed by the entries in `/etc/paths` and `/etc/paths.d`, the same registry macOS
  login shells read. That is how MacTeX/BasicTeX's `/Library/TeX/texbin/xelatex` reaches
  Meeting Notes and reference rendering. Newly installed tools appear after relaunch or
  Recheck Bob.
- Optional: one line in `docs/meeting-notes.md` saying filing renders a PDF, so bob
  needs xelatex, with a link to that install section. Only add it if it fits the page's
  existing structure.

### 2. bob-cli: name an off-PATH xelatex instead of "install TeX"

> [!decision] explain_path_miss = explain Do this step in this repository (bob-cli).

> [!decision] explain_path_miss = skip Skip this step entirely; bob-cli gets no change.

In `src/native/highlights_ref/render_tex.rs`, add one shared helper:

- `pub(super) fn xelatex_off_path() -> Option<PathBuf>`. It returns `None` when
  `crate::native::env::find_on_path("xelatex")` finds xelatex. Otherwise it returns the
  first executable `xelatex` among well-known TeX bin directories: `/Library/TeX/texbin`
  (MacTeX/BasicTeX), `$HOME/Library/TinyTeX/bin/universal-darwin`,
  `$HOME/.TinyTeX/bin/x86_64-linux`, and `$HOME/.TinyTeX/bin/aarch64-linux`. Use
  `crate::native::env::home_dir()` and `is_executable_file`, following the `resolve_uv`
  / `resolve_gog_from_path_or_fallback` pattern. Factor a pure inner function that takes
  the candidate list, so tests can inject temp directories.
- A message builder used by all three sites below. When an off-PATH install exists, the
  wording is, approximately:
  `xelatex is installed at <path> but <dir> is not on the PATH bob runs with; add <dir> to that PATH, then run \`bob
  ref doctor\` from the same environment`. When none exists, keep today's install-TeX
  wording exactly.

Wire it into three sites:

1. `note_snapshot/profile.rs` `render_profile_pdf`. This is the not-found error used by
   `bob ref meet` and note snapshots. Keep the `xelatex command not found` prefix and
   swap the hint. The error class and the `render_failed` code stay unchanged.
2. `render_tex.rs` `render_failure_hint`, the `"xelatex not found"` branch that the
   legacy pandoc `--pdf-engine=xelatex` route surfaces. It uses the same off-PATH
   wording when an install is found.
3. `render_tex.rs` `append_tex_doctor_rows`. Keep the token `xelatex: warn`, and make
   the detail `(not on PATH; found <path>)` when found off-PATH. The pushed warning
   carries the add-to-PATH hint. Leave the existing `(command not found)` text
   otherwise.

Do not add any fallback that _runs_ the off-PATH binary. The PATH owner (the Mac app in
step 1) is the fix; bob's part is to describe the miss accurately.

Tests: unit tests in `render_tex.rs` for the pure candidate resolver (found, not found,
non-executable skipped) and for both message variants. Extend the existing
`render_failure_hint_for_missing_xelatex` test so the no-install wording stays
byte-identical.

Docs: in `docs/highlights-create.md`, in the paragraph that describes the `pandoc`,
`xelatex`, and `latex_packages` doctor rows, add one sentence. It says that when xelatex
is not on `PATH` but sits in a well-known TeX directory, the row reads
`xelatex: warn (not on PATH; found …)` and the fix is to add that directory to `PATH`.
Run `just docs-check`.

## Verification

bob-mac-capture (from its `AGENTS.md`; never land Swift you have not compiled):

1. `just portable-check` on a host with Swift. This host has none, so use athena. The
   changed code and tests are in the portable `CaptureCore` / `CaptureCoreTests`
   targets, so they really run there.
2. `just docs-check` for the `docs/` change.
3. `Scripts/macos-ci-check` before landing. After every push, watch the exact-SHA macOS
   run to green with `/sase_monitor`. If the run turns red, fix it and repeat.
4. Best effort: compile a scratch copy on the Mac: rsync without `.build`/`.git`,
   `bundle.sh`, `just typecheck-tests`, then delete the copy. Never touch Bryan's
   checkout and never run `just install` there. If the Mac is offline, say in the final
   report that the macOS targets are unverified.
5. Read-only end-to-end check on the Mac (`ssh mac`). Run
   `env -i HOME=$HOME PATH="<new builder PATH>" LANG=en_US.UTF-8 ~/.cargo/bin/bob ref doctor`
   with the fixed list followed by `/etc/paths` and `/etc/paths.d/*`, and confirm
   `xelatex: available (/Library/TeX/texbin/xelatex)`. Never run `bob ref meet` for
   real: it writes and commits to the vault.

bob-cli (only under `explain_path_miss = explain`): `just check` or the repo's standard
fmt, clippy, and test gate, plus `just docs-check`. Optionally, on the Mac or with a
temp-dir fake TeX bin, confirm `bob ref doctor` under the old app `PATH` prints
`xelatex: warn (not on PATH; found /Library/TeX/texbin/xelatex)`. Doing that on the Mac
needs a built bob there; skip it if that's impractical and rely on the unit tests.

Final report: tell Bryan to rebuild and reinstall Mac Capture (`just install` in his own
checkout) or to wait for his usual install path, then use Recheck Bob or relaunch and
retry Command-M.

## Out of scope

- Inheriting the user's login-shell `PATH` (slow, has side effects, and contradicts the
  documented no-login-shell rule).
- Adding `BOB_XELATEX_COMMAND` or other tool overrides to `preservedOverrideKeys`. GUI
  apps don't receive shell exports, so this would not help.
- Changing which `bob` executable the app resolves (`BobExecutableResolver`).
- Any change to `bob ref meet` matching, filing, or JSON contracts.
