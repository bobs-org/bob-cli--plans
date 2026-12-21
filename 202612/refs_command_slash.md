---
tier: tale
title: Restore Command-/ for Bob Refs
goal:
  Move the global Bob Refs alias to Command-/ and free Command-] for Forward in other
  apps.
size: small
decisions:
  ref_panel_glossary:
    ask:
      Update the Ref Panel glossary entry and its generated documentation to show
      Command-/?
    memory:
      - glossary:ref-panel
    default: true
    corrects: Control-Shift-Command-O or `Command-]` toggles
    answer: true
proposed_by: bbugyi200.athena.bob-cli-11z
proposed_with: codex/gpt-6.3-astra
bead: bob-cli-11z
decided_by: reviewer
decided_via: tui
create_time: 2026-12-21 11:49:17
status: wip
---

- **BEAD:**
  [bob-cli-11z](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-11z/README.md)

# Restore Command-/ for Bob Refs

For `bob-cli-11z`, free Command-] for Forward in browsers and Finder. With the Refs
alias enabled, Command-/ must toggle Bob Refs from any app and Command-] must reach the
foreground app. Keep the independent Control-Shift-Command-O shortcut and the user's
existing alias preference.

## Scope and ownership

Read the task with
`sase bead read bob-cli-11z -r "Verify the scope and return requirements"`. Use
`/sase_repo` to open `bob-mac-capture`, read its AGENTS.md, and check for intervening
changes. At `e706c641`, the app still uses the binding introduced in `bcc49e10`. That
commit replaced the original slash preset from `6888589d`. Use the old change as a
reference and preserve subsequent edits. Bob CLI `c06fb5b2` also advertises the bracket
in two guides and the generated glossary.

Per `decisions:mac-capture-is-a-thin-client`, the Mac app owns the global shortcut and
its settings. Leave the CLI, JSON, plugins and vault alone. The change adds no work to
capture's live loop (`decisions:capture-keystrokes-have-latency-budgets`) and preserves
panel dismissal (`decisions:q-and-ctrl-bracket-mirror-esc`).

## Changes

1. In the Mac repository's `Sources/BobMacCapture/HotKeyRegistry.swift`, replace
   `refsCommandRightBracket` with `refsCommandSlash` using `UInt32(kVK_ANSI_Slash)`,
   `UInt32(cmdKey)` and display name `Command-/`. Use it in
   `RefsAliasHotkeyRegistration.swift` for registration and conflict messages and in
   `AppDelegate.swift` for active shortcut diagnostics. Update the References toggle,
   warning and stale comments in these files and `SettingsView.swift`. Remove the
   bracket registration entirely, including on conflict. Keep `.refsAlias` at ID 9, the
   existing toggle dispatch, default-on `refsAliasHotkeyEnabled` and live
   re-registration. Leave Capture's Command-\, plain slash input and Highlights
   shortcuts intact.
2. Update `Tests/BobMacCaptureTests/HotKeyRegistryTests.swift` and
   `RefsAliasHotkeyRegistrationTests.swift` for the new preset, exact Carbon key and
   modifiers, displayed name, ID and collision checks. Strengthen the fake registrar's
   failure case to assert the message names Command-/ and the primary binding stays
   live. Preserve disable and re-enable coverage and persisted opt-out tests in
   `RefsEntryPointsTests.swift`.
3. Update the Mac `docs/{keyboard,permissions,refs,settings}.md` and bob-cli
   `docs/guides/{recover-bob-refs,resolve-mac-capture-hotkey-conflict}.md`. Cover both
   text and glyph forms. Replace Forward and Indent warnings with the effect on editors'
   Toggle Comment. Explain how to turn the alias off under Settings › References to
   restore Command-/ to other apps. Distinguish local shortcuts from another global
   owner causing a registration failure.

> [!decision] ref_panel_glossary Use `/sase_memory_write` and `/sase_memory_read` for
> `glossary:ref-panel`. Change only the alias in the canonical strand. Run
> `sase memory init` and `just docs-gen`, then verify the generated
> `docs/reference/glossary.md` reflects the new binding.

## Verification and delivery

- Follow `/sase_memory_read` for `docs.md`, `sase_beads.md` and `tailnet.md` before the
  corresponding work. Open the `bob-plugins` docs dependency via `/sase_repo`. Run
  bob-cli's `just docs-check` with `BOB_DOCS_BOB_MAC_CAPTURE_DIR` and
  `BOB_DOCS_BOB_PLUGINS_DIR` set to the opened paths. Check both diffs for stale
  shortcut references, unrelated generated changes and whitespace errors.
- Format only touched Swift lines. On a host without Xcode run `just portable-check` in
  the Mac repo. Follow its AGENTS.md for a best-effort scratch compile on `mac` (exclude
  .git and .build, run the bundle script and `just typecheck-tests`, clean up, never
  install or touch the user's checkout). Report any unavailable scratch check. Run the
  linked repo's `Scripts/macos-ci-check` before landing Swift. Use `/sase_monitor` for
  long checks and watch the exact-SHA macOS run after each push. Require green macOS
  build and tests including the three suites above before closure.
- Smoke check on the updated app when available. With both shortcuts enabled, navigate
  back in a browser, press Command-] to go forward and confirm Refs stays hidden. Press
  Command-/ twice to show and hide Refs. Disable the alias and confirm Command-/ is
  released, Control-Shift-Command-O still works and the disabled setting survives
  relaunch. Restore the prior setting. Distinguish manual instructions from checks
  actually run.
- After successful verification record
  `sase bead return bob-cli-11z -o done -s "<summary>" -v "<how to check>" -e <evidence>`
  with a one-line summary (≤160 characters), one-line check (≤240 characters) and actual
  commit SHA or passing CI URL. Then run
  `sase bead close bob-cli-11z --note "<what you verified>"`. Never edit the vault.
