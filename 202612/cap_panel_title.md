---
tier: tale
title: "Capture panel title: BOB (<version>)"
goal:
  Bob Mac Capture's capture panel shows a beautiful, always-truthful `BOB (<version>)`
  title in its empty titlebar strip, read from `bob --version` and refreshed whenever
  the installed bob changes, without moving the editor's eye line or touching any
  keystroke lane.
size: medium
decisions:
  update_highlight:
    ask:
      Should the title tint a changed bob version in the accent color the first time the
      panel shows it?
    choices:
      highlight:
        Tint a changed version in the accent color for one show; hiding acknowledges it
        (persisted)
      plain:
        The version always renders in quiet tertiary ink; no seen-version state, store,
        or tests
    default: highlight
    why:
      The title says which bob runs; marking a change once makes the daily release train
      visible
    answer: highlight
proposed_by: bbugyi200.athena.1lq
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-09 14:54:33
status: wip
---

# Capture panel title: `BOB (<version>)`

## Goal

Bob vault task `^cap-panel-title`: show a polished `BOB (<version>)` title at the top of
Bob Mac Capture's capture panel. "Version" means the installed **bob CLI** version, i.e.
the first line of `bob --version`, such as `bob 0.8.0`. The Mac app's own
`CFBundleShortVersionString` has been `0.1.0` since the first commit. It never changes,
so it would tell Bryan nothing.

Today the panel (`CapturePanelController.makePanel()`: a `.titled`,
`.fullSizeContentView` `NSPanel` with `titleVisibility = .hidden` and a transparent
titlebar) opens with about 60 pt of empty chrome above the editor:

- the titlebar safe-area strip, which holds the traffic lights;
- the 28 pt `CapturePanelLayout.titlebarDragInset` band below it.

The title goes in that strip, where every macOS window keeps its title. Using the strip
costs no height, so the editor's fixed eye line does not move.

## Design

```
 ●  ●  ●                    ◉b  B O B  (0.8.0)
 ╭──────────────────────────────────────────────────────╮
 │ Type to capture…                                      │
 ╰──────────────────────────────────────────────────────╯
```

**Placement**

- The title is centered horizontally on the panel's full width, like a native window
  title.
- It is centered vertically on the traffic lights' center line.
- At the 620 pt minimum width it stays well clear of the zoom button.
- It never truncates (`fixedSize`).

**Anatomy**, left to right, on one shared center line:

1. **Mark.** The menu-bar glyph, drawn by `StatusItemGlyph.image(for:)` as a template
   image at about 13 pt and tinted `.secondary`. It ties the panel to the menu-bar item
   the way a document proxy icon leads a native title.
   - The `.ready` variant is used while bob resolves.
   - The `.bobUnresolved` ("!") variant is used when there is no process client,
     mirroring the menu-bar item.
2. **Wordmark.** `BOB` at 11 pt, bold, widely tracked (about 2.4), in `.secondary`. The
   text uses the same small-caps family as the agenda's `HEADLINE` and `TODAY` labels,
   with wider tracking so it reads as a wordmark. Remove the trailing tracking after the
   last letter so the group is optically centered.
3. **Version.** `(0.8.0)` at 11 pt, medium weight, `.monospacedDigit()`, in `.tertiary`.
   It sits about 4 pt after the wordmark; the mark sits about 5 pt before the wordmark.
   - When the version is unknown, the parentheses are omitted entirely. There is no
     placeholder and no "unknown" text.
   - > [!decision] update_highlight = highlight On the first show after a version
     > change, the version renders in `Color.accentColor` at semibold for that whole
     > show. No timers are involved.
   - > [!decision] update_highlight = plain The version always renders in `.tertiary` at
     > medium weight.

**States and behavior**

- **Panel not key** (`controlActiveState != .key`): the whole title dims, like a native
  title.
- **Light and dark mode, Increase Contrast:** semantic colors only.
- **Version arrives or changes while visible:** fade it in with a 0.18 s opacity
  transition. With Reduce Motion, swap it instantly.

**Interaction and accessibility**

- **Hit testing:** the title never takes mouse events (`allowsHitTesting(false)`), so
  titlebar dragging is unchanged.
- **Accessibility element:** the title is one combined element with the header trait.
  - With a version: "Bob 0.8.0".
  - With `highlight` active: "Bob 0.9.0, updated".
  - No version: "Bob, version unknown".
  - Unresolved: "Bob, not resolved".
- **Window title:** `panel.title` mirrors the plain title (for example "Bob 0.8.0") so
  window lists and VoiceOver's window chooser name the panel. `titleVisibility` stays
  `.hidden`.
- **Panel modes:** the title is panel chrome. It stays in every mode: idle agenda,
  typing, pickers, Go To, event notes, and meeting notes.

**Out of scope:** the Refs panel, a hover tooltip, and any change to the Mac app's own
version.

## Reliability rules

1. **Truth source.** Read the version from bob only
   (`decisions:mac-capture-is-a-thin-client`): run `bob --version`, take the first
   non-empty stdout line, and expect exit 0.
   - Accept `bob <v>` or a bare `<v>`.
   - `<v>` must match `^[0-9]+\.[0-9]+(\.[0-9]+)?([-+][0-9A-Za-z.+-]+)?$` and be at most
     32 characters.
   - Anything else, a nonzero exit, or a timeout means "unknown". Never show a garbled
     string.
2. **Keyed by executable identity.** Cache the version together with the
   `BobProcessClient.identityToken` it was read from (path, device, inode, size, mtime).
   - A panel show re-reads only when that token changed, or when the last read failed.
   - Reinstalling bob while the app keeps running therefore updates the title on the
     next show. Today bob-cli installs often leave the app running.
   - Launch prefetches the version.
   - Recheck Bob and bob setting changes (`AppDelegate.reconfigureBobClient()`) reset
     the cache and re-read.
3. **Hold, never blank, never lie.** While a re-read for a new identity is in flight,
   keep showing the old value; the read takes milliseconds. If the read fails, clear the
   version and show the wordmark alone.
   - Drop results from a replaced process client using a generation check, as in
     `KeepStatusStore`.
   - Keep at most one read in flight; coalesce further requests into it.
4. **Lane cost** (`decisions:capture-keystrokes-have-latency-budgets`).
   - **New lane:** `bob-version`, non-cancelling, 5 s timeout. It spawns
     `bob --version`, which takes about 4 ms on athena and never touches the vault.
   - **When it spawns:** only at launch, on Recheck Bob or a settings change, and on a
     show whose identity changed or whose last read failed.
   - **Hotkey path:** none of this work runs there. `show()` renders the cached value,
     and the identity stat and any spawn run in a background task after the panel orders
     front.
   - **No keystroke lane is touched.** Neither is any bob-cli lane, so
     `scripts/dev/bench_capture` is unaffected.
   - **Rendering isolation:** the title view observes only the version store, never the
     whole `CapturePanelModel`, so typing never re-evaluates it.
5. **Zero layout change.** The title is an overlay on the panel's root view that ignores
   the top safe area.
   - Leave `CapturePanelContentHeightPolicy`, the measured editor, auxiliary, and footer
     heights, `CaptureAgendaBudget`, and the eye-line placement untouched.
   - The existing eye-line and full-height suites must stay green unchanged.
6. **Version semantics.** The title shows bob's `CARGO_PKG_VERSION`, which only the
   release train bumps (`decisions:bob-cli-releases-ride-a-daily-train`). A bob built
   from master between releases therefore reads as the last released version. Say this
   in the docs. Never edit `Cargo.toml` versions or `CHANGELOG.md`.

## Implementation

All Swift work is in the linked `bob-mac-capture` repo. Open it with `/sase_repo` and
read its `AGENTS.md` first. Follow `.swift-format`: 4-space indentation, 100-column
lines, and format only the lines you change.

### 1. CaptureCore (portable, pure, tested on athena)

- **`BobVersion.swift`**
  - `BobVersion.parse(stdout:) -> String?` implements rule 1.
  - `BobProcessClient.bobVersion() async throws -> String?` runs `--version` on the new
    `bobVersionLane` (`cancelsPreviousInLane: false`, `timeout: 5`). It returns nil on a
    nonzero exit or unparseable output.
- **`CapturePanelTitlePresentation`** is a value type built from the version, the
  resolved flag, and the updated flag. It exposes:
  - the wordmark text;
  - the optional version text, including parentheses;
  - the emphasis (quiet or updated);
  - the glyph state;
  - the accessibility label;
  - the plain window-title string.
- **`BobVersionAcknowledgement`** (`highlight` only) is a pure state machine:
  - Inputs: `publish(version:)`, `panelShown()`, `panelHidden() -> String?`. The
    `panelHidden()` return value is the version to persist.
  - Starts from the persisted last-acknowledged version.
  - First run with nothing persisted: acknowledge silently.
  - Same version: never updated.
  - Changed version: updated until a show that presented it ends.
  - A change that arrives while hidden stays updated until it has been shown.
  - A nil version is never updated and leaves the acknowledged value alone.

### 2. BobMacCapture

- **`BobVersionStore`** (`@MainActor`, `ObservableObject`, modeled on
  `KeepStatusStore`):
  - Publishes `presentation` and a `settingsLabel`: `bob 0.8.0`, `Unknown`, or
    `Not resolved`.
  - Has a `processClient` property whose `didSet` retires in-flight work.
  - Provides `refresh(reason: .launch | .show | .recheck)`, `reset()`, and
    `panelVisibilityDidChange(_:)`, wired like the Keep store's visibility hook.
  - Computes the identity token off the main actor.
  - `highlight` only: persist the acknowledged version in `UserDefaults`, injected for
    tests.
- **`AppDelegate`:**
  - Create the store next to the Keep and walk stores and hand it to the panel model or
    view.
  - Call `refresh(reason: .launch)` at launch.
  - Set `processClient` and call `reset()` in `reconfigureBobClient()`.
  - Mirror `settingsLabel` into `AppSettings` the way `keepDiagnostic` is mirrored.
- **`CapturePanelTitleView`:**
  - It is a small view observing only the store and rendering the design above.
  - Attach it in `CapturePanelView` as a top overlay on the root view
    (`eventNoteObservedContent`), so it spans every mode.
  - Set `.ignoresSafeArea(edges: .top)`, `.allowsHitTesting(false)`, and
    `.accessibilityAddTraits(.isHeader)`.
- **Vertical alignment:**
  - In `CapturePanelController`, publish the close button's center measured from the
    content view's top, as `model.titlebarControlsCenterY`. Use
    `standardWindowButton(.closeButton)` converted to window coordinates.
  - Assign it only on a change, next to `updateTitlebarSafeAreaInset()`.
  - When the button is absent, fall back to half of `titlebarSafeAreaInset`.
  - The overlay centers the title on that value.
- **Window title:** keep `panel.title` in sync with the presentation's window-title
  string.
- **Settings › Bob:** add a read-only `LabeledContent("Version", …)` row under "Resolved
  path". It reads the same store, so the panel and Settings can never disagree.

### 3. Docs (bob-mac-capture `docs/`, mounted into Bob's site)

Read the `docs.md` reference memory with `/sase_memory_read` before editing.

- **`docs/capture-panel.md` › Panel:** add a "Title" bullet covering:
  - placement and anatomy;
  - the bob-only version source and identity-keyed refresh;
  - the unknown and unresolved states;
  - the `highlight` behavior when chosen;
  - the note that master builds show the last released version.
- **`docs/settings.md` › Bob table:** add a `Version` row.
- **`docs/protocol.md` › Optional commands:** add `--version`: the first line is
  `bob <version>`; it is read on its own 5 s lane and hidden on failure.

### 4. bob-cli contract test (this repo)

Add an integration test in `tests/cli/help.rs` asserting that `bob --version` prints
exactly `bob {CARGO_PKG_VERSION}\n` with exit 0. Add a one-line comment saying Bob Mac
Capture's panel title parses it. Commit it as `test(cli): …`. It changes no behavior, so
it needs no `!`.

## Tests

**Portable** (`CaptureCoreTests`; `just portable-check` on athena, where Swift 6 is
installed):

- Parser cases:
  - `bob 0.8.0\n`
  - pre-release and build suffixes
  - a bare version
  - empty output, `bob` alone, and an error line
  - extra tokens
  - over 32 characters
  - output whose first non-empty line comes after blank lines
- `bobVersion()` against `Tests/Fixtures/fake-bob`. Add a `--version` branch that honors
  `FAKE_BOB_VERSION_OUTPUT` and `FAKE_BOB_VERSION_EXIT`, then test:
  - success
  - nonzero exit
  - garbage output
  - its lane does not cancel a concurrent default-lane request
- Every `CapturePanelTitlePresentation` state, with its accessibility label and window
  title.
- `highlight` only: every `BobVersionAcknowledgement` transition listed above.

**Hosted** (`BobMacCaptureTests`; macOS CI):

- The title's midY equals the close button's midY within 1 pt.
- The title is horizontally centered within 1 pt at the default width (760) and the
  minimum width (620), and never intersects the zoom button.
- Content metrics and `panel.frame.maxY` are identical with no version, `0.8.0`, and
  `0.8.0` updated. The eye line does not move.
- Store behavior:
  - a show with an unchanged identity spawns nothing;
  - a changed identity spawns exactly one read;
  - a failure clears the version and retries on the next show;
  - client replacement drops a late result;
  - Recheck forces a re-read.
- `show()` performs no synchronous identity stat or spawn for the version.
- `panel.title` and the Settings label match the store.

## Verification and landing

1. Run `just portable-check` in bob-mac-capture on athena.
2. Run `just docs-check` in bob-mac-capture.
3. Run the bob-cli test (`cargo test --test cli help`, or the matching target) and the
   repo's usual lint.
4. Compile on the Mac (best effort): rsync a scratch copy without `.build` and `.git`,
   run `bundle.sh` and `just typecheck-tests`, then delete the copy. Never use Bryan's
   checkout or `just install`.
   - If the Mac is offline, say so in the final report.
   - Never skip compiling.
5. Run `Scripts/macos-ci-check` before landing.
6. After every bob-mac-capture push, watch the exact-SHA macOS run to green with
   `/sase_monitor`.
7. The final report states the lane cost from rule 4. If no Mac `capture-perf-report`
   `panel-order` sample was run, it says so plainly.

No SASE memory note becomes false: the glossary's Capture Panel entry stays accurate, so
no memory change is planned.
