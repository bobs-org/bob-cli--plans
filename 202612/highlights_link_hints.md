---
tier: epic
title: Link hints (f / F) and background Chrome tabs for Highlights
goal: "Pressing f or F while reading a PDF in Highlights displays high-contrast dark
  keycap link hints over visible PDFKit link annotations without interfering with
  Hammerspoon or text input, opens chosen targets via foreground/GoTo/inactive Chrome
  tab transports, and confirms background tabs with a silent Liquid Glass toast.

  "
decisions:
  target_scope:
    ask: Should f hint all openable visible links while F hints only HTTP(S) web links?
    choices:
      mode_aware:
        f hints HTTP(S), app, GoTo, and GoToR links; F hints HTTP(S) only; broken links
        omitted
      web_only:
        Both f and F hint only HTTP(S) web links; internal GoTo and app links are
        excluded
    default: mode_aware
    why:
      Unlocks 76.8% GoTo and obsidian:// links on f while keeping F single-letter on 91%
      of pages
    answer: mode_aware
  single_link:
    ask: Should f and F still show the [S] badge when only one eligible link is visible?
    choices:
      show_badge:
        Paint the single [S] badge and destination preview capsule, confirmed via S or
        Return
      auto_jump: Dispatch the lone visible link immediately without painting an overlay
    default: show_badge
    why:
      Prevents an accidental bare f or F press next to g from launching a browser
      unexpectedly
    answer: show_badge
  chrome_active_tab:
    ask: Should F preserve Chrome's selected tab when opening a background tab?
    choices:
      preserve_tab:
        Append at the end of Chrome's frontmost normal window and restore active tab
        index
      select_new_tab:
        Append without activating Chrome, letting Chrome switch its own selected tab
    default: preserve_tab
    why:
      Matches Vimium F and keeps Chrome's visible tab intact on a second display or
      sidebar
    answer: preserve_tab
  chrome_cold_behavior:
    ask: How should F handle the link when Chrome is quit or has no normal window?
    choices:
      open_non_activating:
        Open via non-activating NSWorkspace (activates = false) with an "Opened in
        Chrome" toast
      refuse_with_toast:
        Refuse without launching Chrome and show an amber "Open a Chrome window to use
        ⇧F" toast
    default: open_non_activating
    why:
      Honors a deliberate two-key gesture without claiming a silent background tab when
      cold
    answer: open_non_activating
  goto_transport:
    ask:
      Should cross-page internal PDF GoTo jumps on f delegate to Hammerspoon when
      running?
    choices:
      hammerspoon_fallback:
        Use hammerspoon://bob-highlights-page when running for ⌃O history, else
        AXScrollBar
      ax_scrollbar_only:
        Always position Highlights' vertical AXScrollBar directly without calling
        Hammerspoon
    default: hammerspoon_fallback
    why:
      Preserves ⌃O/⌃I back-jump muscle memory with zero chezmoi edits or hard dependency
    answer: hammerspoon_fallback
phases:
  - id: core-engine
    title: Build portable RefsCore link-hints engine and Linux test suite
    size: medium
    depends_on: []
    description:
      "core-engine: implement the OS-independent Highlights link-hints coding,
      cropBox/rotation projection, URL hygiene, wrap coalescing, 2D collision layout,
      session state machine, and burst-toast model in bob-mac-capture's RefsCore with
      exhaustive Linux-runnable tests."
  - id: mac-spike-packaging
    title:
      Run Mac coexistence/Chrome spike, add Apple Events entitlements, and extend glass
      toast primitives
    size: small
    depends_on: []
    description:
      "mac-spike-packaging: execute the live Mac verification spike for non-activating
      panel Hammerspoon AX coexistence and Chrome AppleScript background tabs, add
      Hardened Runtime Apple Events packaging/CI checks, expose
      SettingsWindowController.isVisible, and add bottom-center backgroundTab toast
      support to GlassPanelHost and RefsGlassToastController."
  - id: reader-tap
    title:
      Implement Highlights AX/PDFKit viewport reader and tail-append CGEventTap monitor
    size: medium
    depends_on:
      - core-engine
    description:
      "reader-tap: build HighlightsLinkHintsReader (fail-closed two-layer focus guard,
      bounded 16-entry PDFDocument LRU cache, background PDFKit prewarm, commit-time
      freshness revalidator, AXScrollBar fallback) and HighlightsLinkHintsKeyMonitor
      (Highlights-frontmost tail-append CGEventTap) with unit tests behind protocol
      seams."
  - id: overlay-dispatch
    title:
      Build link-hints keycap overlay, multi-transport dispatcher, Settings toggle, and
      AppDelegate wiring
    size: medium
    depends_on:
      - core-engine
      - mac-spike-packaging
      - reader-tap
    description:
      "overlay-dispatch: build HighlightsLinkHintsPanel (Accessibility first responder,
      dark semantic keycap badges, target washes, Liquid Glass mode capsule, local key +
      global mouse/scroll monitors), HighlightsLinkHintsDispatcher (foreground, GoTo,
      Chrome osascript argv, burst glass toasts), Settings toggle, AppDelegate wiring,
      and tests/render fixtures."
  - id: docs-and-accept
    title:
      Update Mac Capture reference docs and run final docs, CI, and live Mac acceptance
      verification
    size: small
    depends_on:
      - overlay-dispatch
    description:
      "docs-and-accept: update keyboard, refs, permissions, and settings docs in
      bob-mac-capture, pass just docs-check and just check-scripts, verify exact-SHA
      macOS CI via Scripts/macos-ci-check, and run the live Mac acceptance matrix on
      Highlights."
proposed_by: bbugyi200.apollo.research.9o.plan
proposed_with: agy/gemini-4-neon-xhigh
decided_by: reviewer
decided_via: tui
create_time: 2026-12-18 07:58:09
status: wip
---

- **PROMPT:**
  [prompts/202612/highlights_link_hints.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/highlights_link_hints.md)

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                                                   | Why                                                                                                                                                                |
| ------------ | -------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| derives-from | [research:202612/highlights_link_hints/highlights_link_hints__final.md][1] | Consolidated Highlights link-hints research report specifying hybrid AX+PDFKit projection, dark keycaps, Hammerspoon coexistence, and Chrome AppleScript transport |

[1]:
  https://github.com/bobs-org/bob-cli--research/blob/HEAD/202612/highlights_link_hints/highlights_link_hints__final.md

<!-- sase:links:end -->

# Plan: Link Hints (`f` / `F`) and Background Chrome Tabs for Highlights (`^high-link-hints`)

## Context & Scope

Implements `~/bob/bob.md#^high-link-hints` based on the consolidated research report
`research:202612/highlights_link_hints/highlights_link_hints__final.md` (archived
snapshot `file:explicit:dee8d25e4f29dbc4cb70fbe2`).

- **Target repository:** `bob-mac-capture` (configured linked repository; every phase
  worker MUST open it via `/sase_repo`: `sase repo open bob-mac-capture -r "<reason>"`
  and work strictly under the path it prints, reading `AGENTS.md` in that checkout
  first).
- **Out of scope / unchanged repos:** Zero `bob-cli` changes; zero `chezmoi` edits.
- **Core architecture:** Hybrid Accessibility viewport discovery (`AXDocument`,
  `AXScrollArea`, visible `AXPage` frames) + in-process `PDFKit` `/Subtype /Link`
  annotation projection (`0.00 pt` accuracy, `~3–5 ms` warm latency) hosted inside
  `BobMacCapture`, with high-contrast dark mechanical keycap badges over Highlights'
  yellow highlighter ink, a non-activating key `NSPanel` owning Accessibility
  `firstResponder` so Hammerspoon yields automatically, Chrome background tabs via
  `/usr/bin/osascript` `argv` with Hardened Runtime `apple-events` entitlement, and
  silent macOS 26 Liquid Glass confirmations via `RefsGlassToastController`.

### Governing Architecture Decisions

- `decisions:mac-capture-is-a-thin-client` — `bob-cli` remains the sole authority for
  capture grammar and vault mutation; `BobMacCapture` owns macOS presentation,
  Highlights shortcuts, and companion overlays. Reading live PDF annotations and AX
  frames touches neither capture syntax nor vault notes.
- `decisions:q-and-ctrl-bracket-mirror-esc` — The link-hints overlay closes via one
  shared dismiss route on `Esc`, `q`, and `Ctrl+[`; `q` is permanently excluded from the
  hint alphabet.
- `decisions:open-pdf-writes-are-coordinated` — PDF inspection is strictly read-only,
  caches `PDFDocument` keyed by `(canonicalPath, fileSize, mtime)` so coordinated
  `.forMerging` marker reloads invalidate automatically, and never synthesizes fake
  mouse clicks into Highlights.
- `decisions:code-copy-reads-render-time-catalog` — `bob ref code` and `bob ref links`
  stay the render-time whole-reference copy catalogs (`⌘B` / `⌘L`), while `f` / `F`
  provides spatial, viewport-scoped navigation on every open PDF (including third-party
  PDFs and HTML-table links).

### Requirement Adjustments Adopted From Research (`R1`–`R8`)

- **R1 (Mode-aware target filtering):** Controlled by `target_scope` (default
  `mode_aware`: `f` hints all valid openable links; `F` hints `http`/`https` web links
  only; schemeless relative paths, `javascript:`, `file:`, `Launch`, and unresolved
  `GoTo` destinations are omitted).
- **R2 (Single-link badge confirmation):** Controlled by `single_link` (default
  `show_badge`: still display `[S]` + destination preview, confirmable with `S` or
  `Return`).
- **R3 (Preserve Chrome active tab on `F`):** Controlled by `chrome_active_tab` (default
  `preserve_tab`: keep Highlights frontmost and restore Chrome's `active tab index`).
- **R4 (Preserve `⌃O`/`⌃I` jump stack on cross-page `GoTo`):** Controlled by
  `goto_transport` (default `hammerspoon_fallback`: route cross-page `GoTo` through
  `hammerspoon://bob-highlights-page` when Hammerspoon is running; fall back to
  `AXScrollBar`).
- **R5 (Coalesce wrapped multi-line link annotations):** Merge consecutive line-wrapped
  annotations on the same page sharing the same resolved target into one badge
  (preserving all segment rects for target washes) while keeping separate occurrences
  distinct.
- **R6 (High-contrast dark keycaps & in-place burst toasts):** Dark keycap pills
  (`>13:1` over `#FFF55A` neon-yellow highlighter ink) with 3 semantic rim palettes;
  rapid `F` opens within `15 s` coalesce in place inside one silent
  `RefsGlassToastController` capsule (`Opened in background · N`).
- **R7 (Full 14-letter `<ctrl-l>` alphabet & session keys):**
  `S A D F J K L E W C M P G H`, `Esc`/`q`/`Ctrl+[` unified dismiss, `Backspace` peel,
  `Tab` live `f ↔ F` flip, `Return` 1-candidate confirm, zero timeout, immediate
  dismiss on scroll/zoom/click/resize/sheet/focus loss, and commit-time `> 2 pt`
  staleness check (`"Page moved · press f again"`).
- **R8 (`Settings › References` toggle & silent TCC):** Default-on toggle
  `"Link hints in Highlights (f / F)"` with `"Needs Accessibility"` indicator when
  untrusted; never prompts at launch or on bare keys; Chrome Automation `-1743` surfaces
  a quiet actionable amber glass toast.

### Codebase Verification Notes (Verified Against `bob-mac-capture`)

Every load-bearing integration point was verified directly against `bob-mac-capture`
before authoring this plan:

1. **`RefsCore` portability:** `Sources/RefsCore/RefsPanelGeometry.swift` imports
   `Foundation` and conditionally
   `#if canImport(CoreGraphics) import CoreGraphics #endif`. `CGPDFPage` does not exist
   on Linux, so `Sources/RefsCore/HighlightsLinkHints.swift` MUST implement
   `0°/90°/180°/270°` `cropBox` projection with pure portable math so
   `just portable-check` tests 100% of geometry on Linux.
2. **`SettingsWindowController` visibility:**
   `Sources/BobMacCapture/SettingsWindowController.swift` keeps `panel` private without
   an `isVisible` accessor. Phase `mac-spike-packaging` adds
   `var isVisible: Bool { panel?.isVisible == true }` so the focus guard can verify
   Capture, Refs, and Settings are all hidden.
3. **`GlassPanelHost` & `RefsCopyHUD` extensions:** `GlassPanelPlacement` currently has
   `.centered`, `.aboveFooter`, and `.topCenter`. Phase `mac-spike-packaging` adds
   `.bottomCenter(in:inset:)` and `RefsGlassToastStyle.backgroundTab`, handles empty
   `value` cleanly so one-line empty-viewport toasts render no blank second row, and
   honors Reduce Motion with `0` animation duration. `HighlightsLinkHintsController`
   owns its own `RefsGlassToastController` instance rather than sharing
   `RefsPanelController`'s private `glassToast`.
4. **Menu-bar chord safety:** `AppDelegate.makeAppMenu()` binds `⌘Q` (Quit) and `⌘H`
   (Hide). While `HighlightsLinkHintsPanel` is key, its local monitor MUST dismiss and
   consume (`return nil`) any non-`Ctrl+[` `Command`/`Control`/`Option` chord so
   pressing `⌘Q`, `⌘H`, or `⌘F` intended for Highlights never triggers `BobMacCapture`'s
   own menu actions.
5. **Signing & CI checks:** `Scripts/bundle.sh` currently signs the binary without
   `--options runtime` or `--entitlements` and signs the bundle without
   `--entitlements`. Phase `mac-spike-packaging` passes
   `--options runtime --entitlements "${package_root}/Resources/BobMacCapture.entitlements"`
   to both signing commands and adds plist + entitlement verification to
   `.github/workflows/ci.yml`'s `Verify plist and signature` step.
6. **Documentation coverage:** `docs/settings.md` tabulates every
   `Settings › References` control, and `docs/permissions.md` currently states
   Accessibility is passive-only for `⌘S` and never consumes keys. Phase
   `docs-and-accept` updates all four files (`docs/keyboard.md`, `docs/refs.md`,
   `docs/permissions.md`, `docs/settings.md`) and validates via `just docs-check`.

---

## Decision Branches

> [!decision] target_scope = mode_aware `f` admits `http`/`https`, `obsidian`, `mailto`,
> `tel`, `highlights`, internal PDF `GoTo`, and existing local `GoToR` targets (with
> Pine Teal keycaps for `GoTo` and Obsidian Espresso keycaps for external/vault links);
> `F` filters strictly to `http`/`https`. When `F` finds 0 web links on a viewport with
> `N > 0` valid internal/app links, the empty toast reads
> `"No web links visible · press f for N internal links"`.

> [!decision] target_scope = web_only Both `f` and `F` filter strictly to `http`/`https`
> web links (internal `GoTo`, `obsidian://`, `mailto:`, `tel:`, and `GoToR` targets are
> excluded from hint generation, and `HighlightsLinkHintsDispatcher` omits
> `GoTo`/`GoToR` dispatch paths). `Tab` still flips foreground vs. background tab mode
> on the same web-link set.

> [!decision] single_link = show_badge When 1 eligible link is visible, paint the `[S]`
> badge and the bottom destination preview capsule (`docs.paperclip.ing/…` or
> `→ Page N`); confirm with `S` or `Return`, dismiss with `Esc`/`q`/`Ctrl+[`.

> [!decision] single_link = auto_jump When 1 eligible link is visible at session start,
> skip painting the overlay and dispatch that lone target immediately after freshness
> validation.

> [!decision] chrome_active_tab = preserve_tab The `osascript` `on run argv` script
> records `set savedIndex to active tab index of targetWin` before
> `make new tab at end of tabs of targetWin with properties {URL:targetURL}` and
> restores `set active tab index of targetWin to savedIndex` afterward.

> [!decision] chrome_active_tab = select_new_tab The `osascript` `on run argv` script
> appends the new tab at the end of Chrome's frontmost `mode is "normal"` window without
> activating Chrome and without restoring `active tab index`.

> [!decision] chrome_cold_behavior = open_non_activating When Chrome is not running or
> has no `mode is "normal"` window, open the URL with
> `NSWorkspace.OpenConfiguration(activates: false)` targeting Chrome (falling back to
> the default browser if Chrome is not installed) and show an honest
> `"Opened in Chrome"` toast.

> [!decision] chrome_cold_behavior = refuse_with_toast When Chrome is not running or has
> no `mode is "normal"` window, do not launch Chrome; show a silent amber warning glass
> toast `"Open a Chrome window to use ⇧F"`.

> [!decision] goto_transport = hammerspoon_fallback When `targetPage != currentPage` and
> `org.hammerspoon.Hammerspoon` is running, open
> `hammerspoon://bob-highlights-page?path=<percent-encoded>&page=<1-based-page>` so
> Hammerspoon handles landing verification and pushes the departure page onto its
> `⌃O`/`⌃I` stack. Same-page anchors and hosts without Hammerspoon fall back directly to
> `AXScrollBar` positioning.

> [!decision] goto_transport = ax_scrollbar_only All internal `GoTo` targets position
> Highlights' vertical `AXScrollBar` directly to the normalized `(targetPage, destY)`
> offset without invoking Hammerspoon.

---

## Phase Breakdown

### Phase 1: `core-engine` — Portable `RefsCore` Engine & Linux Test Suite

- **Repo:** `bob-mac-capture`
  (`sase repo open bob-mac-capture -r "Implement RefsCore link-hints engine"`).
- **Files:**
  - Create `Sources/RefsCore/HighlightsLinkHints.swift`
  - Create `Tests/RefsCoreTests/HighlightsLinkHintsTests.swift`
- **Implementation details:**
  1. **Imports & portability:** Use `import Foundation` and
     `#if canImport(CoreGraphics) import CoreGraphics #endif` (same pattern as
     `RefsPanelGeometry.swift`). Keep all types `Equatable`, `Sendable`, and
     OS-independent.
  2. **Alphabet & prefix-free hint generator:**
     - Alphabet:
       `["S", "A", "D", "F", "J", "K", "L", "E", "W", "C", "M", "P", "G", "H"]` (`14`
       letters; `Q` permanently excluded per `decisions:q-and-ctrl-bracket-mirror-esc`).
     - Exact `<ctrl-l>` (`getLinkHintLetters`) formula for `N` items (`1...196`):
       `prefixCount = min(14, max(0, Int(ceil(Double(N - 14) / 13.0))))`; first
       `prefixCount` letters form 2-letter codes (`SA..SH`, `AA..AH`, …), remaining
       `14 - prefixCount` letters stay 1-letter codes.
     - Cap at `196` visible links in reading order; record
       `overflowCount = max(0, totalEligible - 196)` for the mode capsule
       (`"Showing first 196 links · zoom in"`).
  3. **Exact `cropBox` + `0°/90°/180°/270°` projection & viewport clipping:**
     - Normalize `rotation = ((rawRotation % 360) + 360) % 360`.
     - Transform raw PDF `cropBox` and annotation `bounds` (Y-up PDF user space) into
       display-oriented page space `(C, B)` for `0°`, `90°`, `180°`, and `270°`
       rotations using exact pure math.
     - Project onto `AXPage` Quartz global Y-down screen frame `P` before clipping to
       `AXScrollArea` frame `V`:
       `screenX = P.minX + ((B.minX - C.minX) / C.width) * P.width`,
       `screenY = P.minY + ((C.maxY - B.maxY) / C.height) * P.height`,
       `screenW = (B.width / C.width) * P.width`,
       `screenH = (B.height / C.height) * P.height`.
     - Intersect with `V`; discard clipped slivers with `width < 6` or `height < 5`.
     - Provide `appKitFrame(fromQuartz:primaryScreenHeight:)` helper
       (`appKitY = primaryScreenHeight - quartzRect.maxY`) for multi-display Quartz →
       AppKit conversion.
  4. **Target classification & strict URL hygiene:**
     - Model `HighlightsLinkTarget` (`.web(URL)`, `.externalApp(URL)`,
       `.internalGoTo(pageIndex: Int, normalizedY: CGFloat?)`,
       `.remotePDF(filePath: String, pageIndex: Int?)`).
     - URL validator rejects: empty/missing scheme, schemeless relative paths (e.g.,
       `foo__cdx.md`), `javascript:`, `file:`, embedded credentials
       (`url.user != nil || url.password != nil`), ASCII control characters
       (`0x00...0x1F`, `0x7F`), and empty/malformed host for `http`/`https`.
     - Respect `target_scope` decision (`mode_aware` vs `web_only`) when filtering for
       `.foreground` (`f`) vs `.backgroundTab` (`F`).
  5. **Wrapped-link coalescing & reading-order sort:**
     - Sort raw clipped annotations per page before coalescing; merge consecutive
       segments on the same page with identical resolved target when
       `next.minY - prev.maxY` is in `-2...14` and `next.minX < prev.midX`. Keep all
       segment rects in `highlightRects` (for target washes) and anchor the badge to
       `highlightRects[0]`. Keep separate occurrences elsewhere on the page distinct.
     - Sort final logical targets in reading order: `pageIndex` ascending,
       `floor(topY / 8.0)` ascending, `minX` ascending.
  6. **2D badge collision solver:**
     - Badge geometry: height `17.5 pt`, width `18 pt` (1 letter) or `25 pt` (2
       letters).
     - Default anchor: `(firstRect.minX - 3, firstRect.minY - 3)` clamped inside
       viewport `V` with `4 pt` margin on all edges.
     - Deterministic greedy 2D de-overlap pass with `minGap = 2 pt` (nudging colliding
       badges along candidate horizontal/vertical offsets inside clamped viewport);
       record `anchorPoint` and `needsLeaderTick` when displacement distance `> 5 pt`.
  7. **Session state machine (`HighlightsLinkHintsSession`):**
     - Holds immutable captured page snapshot (`allVisibleTargets`), current `mode`
       (`.foreground` / `.backgroundTab`), active hints, typed `prefix: String`,
       transient `feedback: String?`.
     - Handles key actions: hint character (unique match → `.dispatch(hint)`, prefix
       match → narrows without re-assigning badge letters or coordinates, unmatched
       letter → `.noMatch` with `"No match · ⌫ reset"` without dismissing), `Backspace`
       (peels prefix; no-op at root), `Tab` (flips `f ↔ F`, re-filtering the
       already-captured snapshot and resetting prefix), `Return` (dispatches when
       exactly 1 candidate remains), `Esc`/`q`/`Ctrl+[` (unified `.dismiss`).
     - Respects `single_link` decision (`show_badge` vs `auto_jump`).
     - Computes mode-capsule copy (including single-candidate sanitized destination
       preview and empty-viewport message differentiating filtered internal links vs
       zero links).
  8. **Burst-toast tracker & URL display formatter
     (`HighlightsBackgroundTabToastTracker`):**
     - Rolling `15 s` window with injectable clock: tracks `burstCount`
       (`"Opened in background"` for 1, `"Opened in background · N"` for `N ≥ 2`),
       strips credentials and query string to produce clean `host + path` value,
       sanitizes optional link text detail (collapsing whitespace, dropping empty or
       overly noisy text).
- **Verification:**
  - `just portable-check` (format lint + build + full `RefsCoreTests` on Linux: test
    sizes `1...210`, `q` exclusion, `0°/90°/180°/270°` crop/rotation accuracy
    `<= 0.001 pt`, sliver filtering, wrap merging vs distinct duplicates, dense
    `[60, 69, 73]` collision nudging + leader ticks, URL hygiene rejections, `Tab` flip,
    `Backspace` peel, `Esc`/`q`/`Ctrl+[` parity, `auto_jump` vs `show_badge`,
    burst-toast 15 s rolling window).
  - Run `Scripts/macos-ci-check` (via `/sase_monitor` profile `verify`, `--timeout 95m`)
    before landing and confirm exact-SHA macOS CI passes.

---

### Phase 2: `mac-spike-packaging` — Mac Verification Spike, Apple Events Entitlements, & Toast Primitives

- **Repo:** `bob-mac-capture`
  (`sase repo open bob-mac-capture -r "Run Mac spike, add Apple Events entitlements, and extend glass toast primitives"`).
- **Files:**
  - Create `Resources/BobMacCapture.entitlements`
  - Edit `Resources/Info.plist`
  - Edit `Scripts/bundle.sh`
  - Edit `.github/workflows/ci.yml`
  - Edit `Sources/BobMacCapture/GlassPanelHost.swift`
  - Edit `Sources/BobMacCapture/Refs/RefsCopyHUD.swift`
  - Edit `Sources/BobMacCapture/SettingsWindowController.swift`
  - Edit `Tests/BobMacCaptureTests/RefsCopyComponentsTests.swift` and
    `Tests/BobMacCaptureTests/SettingsWindowControllerTests.swift`
- **Implementation details:**
  1. **Live Mac Verification Spike (15-minute non-destructive check, best effort over
     `ssh mac` without modifying Bryan's checkout or installed app):**
     - **Probe A (Hammerspoon AX coexistence):** Run a tiny throwaway Swift snippet on
       the Mac that opens a `.borderless` + `.nonactivatingPanel`
       (`canBecomeKey = true`, `ignoresMouseEvents = true`) with an
       Accessibility-exposed `HighlightsHintKeyView` as `firstResponder`, and inspect
       system-wide `kAXFocusedUIElementAttribute` (and its PID/role) while Highlights is
       frontmost. Verify whether Hammerspoon's `focused_pid_and_role` sees the helper's
       PID (suppressing `g`/`G`/`1–9`/`\`). If a plain `NSView` with `.group` does NOT
       update system-wide `AXFocusedUIElement`, test the minimal fallback (e.g.,
       `NSControl` or hidden focusable responder) and record the exact verified working
       setup in a `sase bead note` on this phase bead so Phase `overlay-dispatch`
       implements the confirmed pattern directly.
     - **Probe B (Chrome AppleScript inactive tab):** With Chrome running a normal
       window (vertical tabs enabled), run `/usr/bin/osascript - <url>` `on run argv`
       targeting the first `window whose mode is "normal"`, saving/restoring
       `active tab index` (per `chrome_active_tab` decision), and returning
       `"OK:" & (id of newTab)`. Verify across consecutive runs: zero Chrome activation,
       zero Space switch, preserved active tab, and `"OK:<id>"` output. Record timing
       and results in a `sase bead note`. If Chrome exhibits an unfixable focus/Space
       activation bug, stop and flag the blocker clearly on the bead (referencing the
       MV3 extension contingency from the research report).
     - If the Mac is offline or screen-locked, record that fact explicitly in the phase
       bead note (never fabricate live probe results).
  2. **Hardened Runtime packaging & CI checks:**
     - Create `Resources/BobMacCapture.entitlements` with
       `com.apple.security.automation.apple-events = true`.
     - Add `NSAppleEventsUsageDescription` to `Resources/Info.plist`:
       `"Bob Mac Capture opens background reading tabs in Google Chrome when you use Shift+F link hints in Highlights."`
     - Update `Scripts/bundle.sh` signing lines to pass
       `--options runtime --entitlements "${package_root}/Resources/BobMacCapture.entitlements"`
       on both the `Contents/MacOS/BobMacCapture` executable and the `.app` bundle.
     - Update `.github/workflows/ci.yml` (`Verify plist and signature` step) to assert
       `NSAppleEventsUsageDescription` exists in `Info.plist` and
       `codesign -d --entitlements :- "${app}" 2>&1 | grep -q "com.apple.security.automation.apple-events"`.
  3. **Toast & panel primitives:**
     - Add `case bottomCenter(in: NSRect, inset: CGFloat)` to `GlassPanelPlacement` in
       `GlassPanelHost.swift`, horizontally centered on the host rect, sitting `inset`
       pt above `host.minY`, clamped horizontally/vertically inside `host` (symmetrical
       to `.topCenter`).
     - Add `case backgroundTab` to `RefsGlassToastStyle` in `RefsCopyHUD.swift` (symbol
       `"plus.square.on.square"`, sky-blue tint `#60A5FA` /
       `Color(red: 0.376, green: 0.647, blue: 0.980)`).
     - Add bottom-center presentation method on `RefsGlassToastController` (for
       `.backgroundTab`, `.warning`, and quiet neutral/info empty-viewport toasts) with
       `0.10 s` fade-in + `6 pt` rise, configurable `holdDuration` (default `1.5 s` for
       background tabs, `1.2 s` for empty viewport), `0.30 s` fade-out, instant (`0`
       duration, no rise) under `reduceMotion()`, and opaque fallback under Reduce
       Transparency. Update `RefsGlassToastView` to omit `Text(value)` when
       `value.isEmpty` so one-line toasts stay compact.
     - Expose `var isVisible: Bool { panel?.isVisible == true }` on
       `SettingsWindowController`.
     - Add macOS unit tests in `RefsCopyComponentsTests.swift` and
       `SettingsWindowControllerTests.swift`.
- **Verification:**
  - `just portable-check`
  - Mac scratch compile (`rsync` without `.build`/`.git`, `Scripts/bundle.sh`,
    `just typecheck-tests`, delete scratch copy)
  - `Scripts/macos-ci-check` (via `/sase_monitor` profile `verify`, `--timeout 95m`)
    confirming `Bundle`, `Verify plist and signature`, `Launch smoke test`, and
    `Install and reinstall` all pass with the new entitlements.

---

### Phase 3: `reader-tap` — Highlights AX/PDFKit Reader & Tail-Append `CGEventTap` Monitor

- **Repo:** `bob-mac-capture`
  (`sase repo open bob-mac-capture -r "Implement Highlights AX/PDFKit reader and link-hints CGEventTap monitor"`).
- **Files:**
  - Create `Sources/BobMacCapture/Refs/HighlightsLinkHintsReader.swift`
  - Create `Sources/BobMacCapture/Refs/HighlightsLinkHintsKeyMonitor.swift`
  - Create `Tests/BobMacCaptureTests/HighlightsLinkHintsReaderTests.swift`
  - Create `Tests/BobMacCaptureTests/HighlightsLinkHintsKeyMonitorTests.swift`
- **Implementation details:**
  1. **`HighlightsLinkHintsReader.swift`:**
     - Uses one dedicated serial `DispatchQueue`
       (`org.bobs.bob-mac-capture.highlights-link-hints`) for all Accessibility calls
       and the 16-entry `PDFDocument` LRU cache (keeping non-`Sendable` `PDFDocument`
       strictly queue-confined).
     - **Fail-closed two-layer focus guard** (`isPDFReadingFocused(expectedBundleID:)`
       with `0.20 s` AX messaging timeout; returns `false` on any
       error/timeout/ambiguity):
       - Layer 1: focused window of Highlights has no `AXSheet` child, exposes a local
         `file://` `.pdf` `AXDocument` path, and contains the PDF `AXScrollArea`
         (`AXSharedDocumentContainer` holding `AXPage` children).
       - Layer 2: system-wide `kAXFocusedUIElementAttribute` belongs to Highlights' PID,
         `AXUIElementIsAttributeSettable(focused, kAXValueAttribute)` is `false`,
         `AXRole` is not in
         `{AXTextField, AXSearchField, AXTextArea, AXComboBox, AXWebArea}`, and walking
         `AXParent` (up to depth 8 to window) finds no `AXWebArea`, `AXPopover`, or
         `AXSheet`.
       - Factor pure role/ancestor/settability evaluation so unit tests cover every
         typing context (Search bar, Notes `AXWebArea`, sticky-note `AXPopover`, save
         `AXSheet`, PDF canvas).
     - **Viewport snapshot & PDFKit annotation reader** (`captureSnapshot()`, `0.25 s`
       AX timeout):
       - Reads `AXDocument` → canonical local `URL`, `AXScrollArea.AXFrame` (`V`, Quartz
         global top-left), and visible `AXPage` elements (`AXVisibleChildren` first,
         falling back to `AXChildren` whose `AXFrame` intersects `V`), recording
         `(pageIndex, pageFrame)` and `currentPageNumber` (the visible page covering the
         viewport center).
       - Looks up `PDFDocument(url:)` in a 16-entry LRU cache keyed by
         `(canonicalPath, fileSize, mtime)`
         (`decisions:open-pdf-writes-are-coordinated`), returning empty on
         locked/unreadable PDFs.
       - Iterates each visible `PDFPage`'s `annotations` where
         `annotation.type == "Link"`, reading `cropBox`, `rotation`,
         `annotation.bounds`, action (`PDFActionURL`, `PDFActionGoTo` /
         `annotation.destination`, `PDFActionRemoteGoTo`), and clean link label from
         `page.selection(for: annotation.bounds)?.string`, then delegates projection,
         hygiene, coalescing, sorting, and collision layout to `RefsCore`'s
         `HighlightsLinkHints`.
     - **Background `PDFKit` prewarm:** `static func prewarmPDFKit()` runs in a detached
       `.utility` task after launch (initializing PDFKit framework off main thread
       without blocking `launch-complete`).
     - **Commit-time freshness guard:**
       `validateFreshness(for snapshot:selectedPageIndex:)` re-reads `AXDocument`,
       `AXScrollArea.AXFrame`, and the selected `AXPage.AXFrame` (`0.20 s` timeout);
       returns `false` if the document path changed or any frame edge drifted by
       `> 2 pt`.
     - **Direct `AXScrollBar` positioning helper:**
       `scrollToPage(_:normalizedY:totalPages:)` sets Highlights' vertical `AXScrollBar`
       `kAXValueAttribute` cleanly for same-page `GoTo` anchors or non-Hammerspoon
       fallback.
  2. **`HighlightsLinkHintsKeyMonitor.swift`:**
     - Follows `HighlightsSaveKeyMonitor.swift`'s injectable installer pattern
       (`HighlightsLinkHintsTapInstalling` + `HighlightsLinkHintsKeyEvent`).
     - Production installer creates an active `.cgSessionEventTap` at
       `.tailAppendEventTap` (`options: .defaultTap`, `keyDown` mask), attached to the
       run loop, auto-reenabling on `.tapDisabledByTimeout` and
       `.tapDisabledByUserInput`.
     - Lifecycle: observes `NSWorkspace` activate/deactivate/terminate notifications,
       settings changes, Highlights override app path changes, and Bob panel visibility;
       installs the tap ONLY while
       `enabled && frontmostBundleID() == expectedBundleID() && isTrusted() && !isAnyBobPanelVisible() && !isOverlayVisible()`.
       Never calls `AccessibilityTrust.requestPrompt()`.
     - Event matching:
       - Non-`f` keys, key repeats (`isARepeat`), or events with `Command`, `Control`,
         `Option`, or `Fn` pass through immediately in `< 1 µs` with zero AX calls.
       - Layout-resolved `f` (no modifiers) → `.foreground`; `Shift+F` (`Shift` only;
         `CapsLock` ignored) → `.backgroundTab`.
       - Runs the synchronous bounded fail-closed `isPDFReadingFocused()` check; returns
         event unchanged if `false`, consumes (`return nil`) and invokes
         `onTrigger(mode)` on `@MainActor` if `true`.
  3. **Tests:**
     - `HighlightsLinkHintsKeyMonitorTests.swift`: tap install/remove gating (frontmost,
       trust, setting, Capture/Refs/Settings/overlay visibility, override bundle ID),
       modifier/repeat pass-through (`⌘F`, `⌥⌘F`, `⌃⌘F`, `Fn+F`, held `f`), fail-closed
       focus guard pass-through vs consume for `f` and `Shift+F`.
     - `HighlightsLinkHintsReaderTests.swift`: synthetic `PDFDocument` (built in-test
       with `PDFPage`
       - `PDFAnnotation(bounds:forType:.link)` across `0°`/`90°` rotations and
         URL/`GoTo` actions), LRU cache hit & `mtime`/`fileSize` invalidation, freshness
         guard (`<= 2 pt` pass vs `> 2 pt` abort and document-change abort), and pure
         focus-guard classification cases.
- **Verification:**
  - `just portable-check`
  - Mac scratch compile (`bundle.sh` + `just typecheck-tests`)
  - `Scripts/macos-ci-check` (via `/sase_monitor` profile `verify`, `--timeout 95m`).

---

### Phase 4: `overlay-dispatch` — Overlay UI, Dispatcher, Settings Toggle, & AppDelegate Wiring

- **Repo:** `bob-mac-capture`
  (`sase repo open bob-mac-capture -r "Implement link-hints overlay panel, dispatcher, Settings toggle, and AppDelegate wiring"`).
- **Pre-implementation check:** Read `mac-spike-packaging`'s bead notes
  (`sase bead read`) first and adopt any verified macOS 26.5 `HighlightsHintKeyView` /
  Chrome AppleScript adjustments it recorded.
- **Files:**
  - Create `Sources/BobMacCapture/Refs/HighlightsLinkHintsPanel.swift`
  - Create `Sources/BobMacCapture/Refs/HighlightsLinkHintsDispatcher.swift`
  - Create `Sources/BobMacCapture/Refs/HighlightsLinkHintsController.swift`
  - Edit `Sources/BobMacCapture/AppSettings.swift`
  - Edit `Sources/BobMacCapture/SettingsView.swift`
  - Edit `Sources/BobMacCapture/AppDelegate.swift`
  - Create `Tests/BobMacCaptureTests/HighlightsLinkHintsPanelTests.swift`
  - Create `Tests/BobMacCaptureTests/HighlightsLinkHintsDispatcherTests.swift`
- **Implementation details:**
  1. **`HighlightsLinkHintsPanel.swift`:**
     - `HighlightsLinkHintsPanel: NSPanel`:
       `styleMask: [.borderless, .nonactivatingPanel]`, `canBecomeKey = true`,
       `canBecomeMain = false`, `level = .floating`,
       `collectionBehavior = [.fullScreenAuxiliary, .transient, .ignoresCycle]`,
       `isOpaque = false`, `backgroundColor = .clear`, `hasShadow = false`,
       `hidesOnDeactivate = false`, `isReleasedWhenClosed = false`,
       `ignoresMouseEvents = true` (or adjusted per spike findings), framed to the
       Quartz `AXScrollArea` rect converted via
       `appKitFrame(fromQuartz:primaryScreenHeight:)`.
     - `HighlightsHintKeyView: NSView`: installed as `panel.makeFirstResponder(keyView)`
       after `panel.makeKeyAndOrderFront(nil)` (never calling `NSApp.activate`), with
       `acceptsFirstResponder == true`, `isAccessibilityElement() == true`,
       `accessibilityRole() == .group`,
       `accessibilityLabel() == "Highlights link hints"` (or the exact responder
       subclass verified by `mac-spike-packaging`), overriding `keyDown(with:)` to
       suppress system beeps.
     - Active session monitors while visible:
       - Local `.keyDown` monitor gated on `panel.isKeyWindow`: routes hint letters,
         `Backspace`, `Tab`, `Return`, and unified `Esc`/`q`/`Ctrl+[`
         (`decisions:q-and-ctrl-bracket-mirror-esc`). Any other
         `Command`/`Control`/`Option` chord dismisses the overlay AND returns `nil`
         (never forwarding `⌘Q`/`⌘H` to `BobMacCapture`'s menu bar!).
       - Temporary global monitor for `.leftMouseDown`, `.rightMouseDown`,
         `.otherMouseDown`, and `.scrollWheel`: dismisses immediately on any click or
         scroll while allowing the pointer event to reach Highlights uninterrupted.
       - `onResignKey` + `NSWorkspace.didDeactivateApplicationNotification` observer:
         dismisses immediately on focus/app switch.
     - **SwiftUI overlay (`HighlightsLinkHintsOverlayView`):**
       - Subtle rounded target washes behind all coalesced `highlightRects` (warm gold
         `rgba(229,169,60,0.14)`, mint teal `rgba(45,212,191,0.12)`, sky blue
         `rgba(59,130,246,0.14)`).
       - `1 pt` leader tick from badge edge to target anchor when collision solver set
         `needsLeaderTick`.
       - Mechanical dark keycap badges (`17.5 pt` height, `minWidth: 18` / `25 pt`,
         `4.5 pt` radius, `SF Mono` `11.5 pt` bold uppercase, `+0.5 pt` tracking, `1 pt`
         semantic inner border, `0.5 pt` outer white hairline `rgba(255,255,255,0.45)`,
         shadow `0 1.5px 4px rgba(0,0,0,0.34)`):
         - `f` external/vault: `#1C1917` fill, `#E5A93C` rim & spent-prefix tint,
           `#FFFDF8` text.
         - `f` internal `GoTo`: `#0C2E2A` fill, `#38B2AC` rim, `#5EEAD4` spent-prefix
           tint, `#F0FDFA` text.
         - `F` background tab: `#0F2650` fill, `#60A5FA` rim, `#93C5FD` spent-prefix
           tint, `#F0F7FF` text.
       - Matched hint plays a `110 ms` tactile highlight flash before teardown (skipped
         under Reduce Motion).
       - Compact `NSGlassEffectView` mode capsule centered `14 pt` above the bottom of
         the panel (flipping to top-center when the lone remaining target sits beneath
         it; opaque fallback under Reduce Transparency): shows mode icon/copy
         (`↗ Open link · N links · ⇥ bg · esc` /
         `◫ Background tab · N web links · ⇥ fg · esc`), overflow notice when `N > 196`,
         single-candidate destination preview (`host/path` or `→ Page N`), or `0.9 s`
         `"No match · ⌫ reset"` flash.
  2. **`HighlightsLinkHintsDispatcher.swift` & `HighlightsLinkHintsController.swift`:**
     - Owns its own `RefsGlassToastController` + `HighlightsBackgroundTabToastTracker`
       (no conflict with `RefsPanelController`'s private toast).
     - Before dispatching any matched hint: calls `reader.validateFreshness(...)`. On
       drift `> 2 pt` or tab/document change, aborts and shows silent `.warning` glass
       toast `"Page moved · press f again"` anchored
       `.bottomCenter(in: scrollAreaAppKit, inset: 16)`.
     - Dispatches behind injectable seams (`URLOpening`, `ChromeBackgroundTabOpening`,
       `HighlightsPageJumping`):
       - `f` external (`http`/`https`, `obsidian://`, `mailto:`, `tel:`):
         `NSWorkspace.shared.open(url)`; warning toast `"Couldn't open link"` on
         failure.
       - `f` local `GoToR`: opens target `.pdf` in Highlights (`HighlightsLocator`).
       - `f` internal `GoTo`: follows `goto_transport` decision (`hammerspoon_fallback`
         default: cross-page + running `org.hammerspoon.Hammerspoon` →
         `hammerspoon://bob-highlights-page?path=<encoded>&page=<1-based>`, else direct
         `AXScrollBar`; `ax_scrollbar_only` → always direct `AXScrollBar`); warning
         toast `"Couldn't jump to page N"` on failure.
       - `F` `http`/`https`: checks
         `NSRunningApplication.runningApplications(withBundleIdentifier: "com.google.Chrome")`
         first; runs `/usr/bin/osascript` via `Process` passing `[url.absoluteString]`
         strictly as `argv` (never interpolated into source!) with `1.5 s` timeout,
         targeting first `window` whose `mode is "normal"`, honoring `chrome_active_tab`
         decision, returning `"OK:" & (id of newTab)`. Shows `.backgroundTab`
         burst-coalesced glass toast only after `"OK:<id>"` receipt. On TCC `-1743`
         denial, shows silent amber warning toast
         `"Allow Chrome control in System Settings › Privacy & Security › Automation"`.
       - `F` when Chrome is quit or has no normal window: honors `chrome_cold_behavior`
         decision (`open_non_activating` default:
         `NSWorkspace.OpenConfiguration(activates: false)` + honest `"Opened in Chrome"`
         toast; `refuse_with_toast`: amber `"Open a Chrome window to use ⇧F"` toast).
     - Empty viewport: shows `1.2 s` quiet glass toast anchored
       `.bottomCenter(in: scrollAreaAppKit, inset: 16)`.
     - Honors `single_link` decision (`show_badge` vs `auto_jump`).
  3. **Settings & `AppDelegate` wiring:**
     - `AppSettings.swift`: add `@Published var refsHighlightsLinkHintsEnabled: Bool`
       (default `true`, `UserDefaults` key `"refsHighlightsLinkHintsEnabled"`).
     - `SettingsView.swift`: add
       `Toggle("Link hints in Highlights (f / F)", isOn: $settings.refsHighlightsLinkHintsEnabled)`
       in `Section("References")` with `"Needs Accessibility"` indicator when
       `!highlightsTabsAllowed` and caption summarizing `f` / `F` and Chrome Automation
       permission.
     - `AppDelegate.swift`:
       - Prewarm `PDFKit` off main thread after launch
         (`HighlightsLinkHintsReader.prewarmPDFKit()`).
       - Construct `HighlightsLinkHintsController` and `HighlightsLinkHintsKeyMonitor`
         inside `configureRefsStack`, sharing the exact override-aware Highlights bundle
         ID closure and `isAnyBobPanelVisible` (`Capture || Refs || Settings`).
       - Observe `settings.$refsHighlightsLinkHintsEnabled` and
         `settings.$refsHighlightsAppPath` to re-sync the monitor live; dismiss any
         active hint overlay when Capture, Refs, or Settings opens or visibility
         changes; stop monitor and dismiss overlay in `applicationWillTerminate`.
  4. **Tests & Render Fixtures:**
     - `HighlightsLinkHintsPanelTests.swift`: asserts panel
       styleMask/level/collectionBehavior, `HighlightsHintKeyView` first responder & AX
       label/role, key handling (`S`/`A`, prefix narrow, `Backspace`, `Tab`, `Return`,
       `Esc`/`q`/`Ctrl+[`, `⌘Q` dismiss-and-consume), and writes synthetic
       `RenderFixtureWriter` PNGs for all 3 dark keycap palettes over simulated yellow
       highlighter ink, mode capsule, and `.backgroundTab` burst toast (light, dark,
       Reduce Transparency).
     - `HighlightsLinkHintsDispatcherTests.swift`: tests all dispatch transports,
       `osascript` `argv` contract & `"OK:<id>"` parsing, `-1743` TCC toast,
       cold/windowless Chrome branch, staleness abort, burst-toast coalescing,
       empty-viewport toast, and `AppSettings` default/persistence.
- **Verification:**
  - `just portable-check`
  - Mac scratch compile (`bundle.sh` + `just typecheck-tests`)
  - `Scripts/macos-ci-check` (via `/sase_monitor` profile `verify`, `--timeout 95m`).

---

### Phase 5: `docs-and-accept` — Documentation, Docs Gate, & Live Acceptance Verification

- **Repo:** `bob-mac-capture`
  (`sase repo open bob-mac-capture -r "Update docs and run final verification for Highlights link hints"`).
- **Files:**
  - Edit `docs/keyboard.md`
  - Edit `docs/refs.md`
  - Edit `docs/permissions.md`
  - Edit `docs/settings.md`
- **Implementation details:**
  1. **`docs/keyboard.md`:** Add `f` (in Highlights) and `Shift-F` (in Highlights) to
     the Bob Refs shortcuts table, plus a concise "Link hints keys" subsection covering
     the 14-letter home-row alphabet (`S A D F J K L E W C M P G H`), `Tab`,
     `Backspace`, `Return`, and `Escape` / `q` / `Ctrl-[`.
  2. **`docs/refs.md`:** Add a "Link hints in Highlights" section documenting mode
     filtering, dark keycap contrast, wrapped-link coalescing, `⌃O` back-jump
     integration, background Chrome tab behavior, staleness guard, and silent Liquid
     Glass toasts.
  3. **`docs/permissions.md`:**
     - Update the Accessibility section (and Privacy › Bob Refs on disk and in memory)
       to accurately state that Accessibility also reads Highlights focus/viewport
       geometry and actively intercepts bare `f` / `Shift-F` while PDF reading holds
       focus (still never storing or logging key text).
     - Add an **Automation (Google Chrome)** section documenting
       `com.apple.security.automation.apple-events`, `NSAppleEventsUsageDescription`,
       non-prompting launch behavior, and `-1743` System Settings recovery.
  4. **`docs/settings.md`:** Add `Link hints in Highlights (f / F)` (default `on`,
     `refsHighlightsLinkHintsEnabled`) to the `## References` table.
  5. **Full verification & live acceptance:**
     - Run `just docs-check` (setting `BOB_CLI_DIR` to the primary `bob-cli` workspace
       checkout so it uses local `bob-cli` tooling without cloning) and
       `just check-scripts`.
     - Run `just portable-check` and final `Scripts/macos-ci-check` (exact-SHA macOS 26
       CI green, inspecting the uploaded `render-fixtures` if helpful).
     - Best-effort live Mac acceptance check on scratch bundle (`bundle.sh` +
       `just typecheck-tests`, never overwriting Bryan's installed app or checkout):
       verify links under yellow highlights on `paperclip_readme.pdf` Page 5,
       Search/Notes typing safety, two-page spread / multi-monitor coordinates, `⌃O`
       return after `f` on `GoTo`, and burst `F` background Chrome tabs. Note explicitly
       in the final report any live interactive GUI checks that require Bryan's signed
       installed bundle (`just install`).
