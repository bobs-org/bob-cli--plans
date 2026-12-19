---
tier: tale
title: Keep Highlights frontmost when f follows a link to another page
goal:
  Internal PDF links land on the previewed page without losing focus or breaking back
  and forward history.
size: small
proposed_by: bbugyi200.apollo.jy
proposed_with: codex/gpt-6.3-astra
create_time: 2026-12-18 20:31:18
status: wip
---

# Keep Highlights frontmost when `f` follows a link to another page

## Outcome and evidence

For `bob.md#^fix-f-highlights`, confirming an internal PDF link should leave the same
PDF active in Highlights, land on the previewed physical page, and preserve
Hammerspoon's per-document back and forward history. One agent can fix the caller and
cover it in the linked `bob-mac-capture` repository.

In the task's silent recording `vid/20261218_201959.mp4`, `f d` scrolls to the diagram
on page 14. Around 11–12 seconds on page 8, `f` puts the lone `S` badge on “Record Card”
and previews page 13. After `s`, the window dims and stays on page 8. Around 20–22
seconds Hammerspoon says “Couldn't jump to page 13: the PDF didn't come to the front”.
The correct destination reached the receiver. The earlier “No links visible” appears on
a different viewport.

The likely cause is the URL open at dispatch. In
`Sources/BobMacCapture/Refs/HighlightsLinkHintsController.swift`, `production(reader:)`
connects the page jumper to `urlOpener.open`. In `HighlightsLinkHintsDispatcher.swift`
that method uses a default `NSWorkspace.OpenConfiguration`.
[Apple documents that activation defaults to true](https://developer.apple.com/documentation/appkit/nsworkspace/openconfiguration/activates).
Opening the Hammerspoon URL can therefore take focus away from Highlights. The recording
shows focus loss without identifying which app took focus.

The receiver in chezmoi's `home/dot_hammerspoon/highlights_tab_keys.lua`
(`handle_page_url`) and `highlights_pages.lua` (`page_request_step`) waits up to eight
seconds for frontmost Highlights, the matching PDF, an idle reader and two stable page
readings. It verifies the landing and owns history. Keep those checks intact. The
Obsidian caller already sends this request with `open -g` in
`plugins/bob-navigation-hotkeys/src/677-plugin-ref-pdf-open.js` in bob-plugins.

## Change

1. Use `/sase_repo` to open `bob-mac-capture`, read its `AGENTS.md`, and work only
   there. Read `docs.md` with `/sase_memory_read` before editing the mounted docs. In
   `HighlightsHammerspoonPageJumper`, replace the generic `openURL` closure with the
   existing `HighlightsLinkURLOpening` dependency. Pass the controller's shared
   `WorkspaceHighlightsLinkURLOpener` directly. Keep the running-app check and reader
   scroll closure injectable. Put the choice of opening method inside the real jumper so
   tests cover production behavior.
2. For a cross-page `.internalGoTo` with Hammerspoon running, send exactly one request
   through `openNonActivating(_:applicationURL:)` with a nil application URL. This uses
   the registered scheme handler with `activates = false`. Keep the existing URL
   builder, canonical path, and single conversion from zero-based target index to
   one-based page. Preserve the existing treatment of an unknown current page as
   cross-page. Pass the open result back unchanged. A rejected open keeps the existing
   page-specific warning. An accepted request leaves verification to Hammerspoon. Do not
   race it with a second scroll, retry on a timer, force focus back, or reopen the PDF.
3. Retain the existing direct Accessibility scrollbar path for same-page anchors and
   when Hammerspoon is absent, including `normalizedY` and page count. Keep dismissal
   before dispatch and the freshness check on the source page. Leave ordinary foreground
   URL opens, other-file `GoToR`, and `Shift-F` Chrome handling alone. Clarify the
   background handoff and scope of the scrollbar fallback in `docs/refs.md` under “Link
   hints in Highlights”.

This preserves the transport choice in `plan:202612/highlights_link_hints.md`. Under
`decisions:bob-mac-capture-is-a-thin-client` the Mac app owns this interaction. Keep PDF
access read-only (`decisions:open-pdf-writes-are-coordinated`), keep viewport navigation
separate from copy catalogs (`decisions:code-copy-reads-render-time-catalog`), and
preserve the shared Esc, `q`, and `Ctrl+[` dismissal
(`decisions:q-and-ctrl-bracket-mirror-esc`). No capture keystroke lane changes, CLI
changes, plugin deployment, Lua edits, or vault writes are needed.

## Regression and acceptance

- In `Tests/BobMacCaptureTests/HighlightsLinkHintsDispatcherTests.swift`, use the real
  jumper with `FakeURLOpener`, a controlled running check and a scroll spy. Existing
  URL-builder tests and `FakePageJumper` alone miss this bug. Exercise the recorded case
  with current index 7, target 12, 23 pages and a PDF path containing spaces and `&`.
  Assert one nonactivating request, no activating open or scroll, scheme `hammerspoon`,
  host `bob-highlights-page`, exact decoded path and `page=13`. Switching back to `open`
  must fail this test.
- Verify a rejected handoff returns failure without a second action, a stale internal
  hint does nothing except the existing stale warning, and same-page and
  Hammerspoon-absent jumps each scroll exactly once with the original arguments and no
  URL open. Keep the existing external, remote and Chrome tests green. Use bounded async
  tests with no real app launches.
- On an available interactive Mac with the fixed build and Hammerspoon running, replay
  the page 8 “Record Card” jump in the recorded PDF or an equivalent multi-page fixture.
  Confirm with `s` and repeat with Return. Check that Highlights stays active, page 13
  lands without a click or delayed timeout, `Ctrl+O` returns to 8 and `Ctrl+I` goes
  forward to 13. Check a same-page diagram and a return link. If the timeout persists,
  check the frontmost bundle, PDF identity and title stability against the receiver's
  conditions before claiming success. Report any unrun GUI checks separately from CI.

## Verification before landing

From the linked Mac repo, format only touched Swift lines. Run `just docs-check` with
`BOB_CLI_DIR` set to the primary checkout. On a host without Xcode run
`just portable-check` (on athena if Swift is missing). Read `tailnet.md` via
`/sase_memory_read` before remote work. Best effort on the Mac, rsync a fresh scratch
copy excluding `.build` and `.git`, run `Scripts/bundle.sh` and `just typecheck-tests`,
then remove the scratch copy. Leave Bryan's checkout and installed app alone. Record if
the Mac was offline.

Portable tests do not compile the AppKit targets. Run `Scripts/macos-ci-check` from the
Mac repo via `/sase_monitor` before landing and require green macOS build and tests
including the dispatcher suite. Watch each subsequent push's exact SHA to green with
`/sase_monitor` per the linked repo instructions.
