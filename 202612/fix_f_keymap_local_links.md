---
tier: tale
size: medium
title: Preserve vertical destination offset when f follows local PDF links in Highlights
goal:
  Make Highlights link hints (`f`) follow cross-page PDF GoTo links to their vertical
  destination (`normalizedY`). Verify the landing, preserve the reading position across
  `Ctrl-O` and `Ctrl-I`, and use the same document-relative coordinates for direct
  scrolling with a bounded number of Accessibility page reads.
proposed_by: bbugyi200.apollo.k1--review
proposed_with: codex/gpt-6.3-astra
create_time: 2026-12-19 10:35:01
status: wip
---

# Preserve vertical destination offset when `f` follows local PDF links in Highlights

## Outcome and evidence

For `bob.md#^fix-f-keymap` (follow-up to `bob.md#^fix-f-highlights` and
`plan:202612/fix_f_highlights.md`), following an internal PDF `/GoTo` link with `f` in
Highlights should land at the link's vertical anchor, keep Highlights frontmost, and
preserve Hammerspoon's `⌃O` / `⌃I` jump history.

The original investigation compared the silent recording (`vid/20261219_095819.mp4`, 4.1
s) with `~/bob/lib/chat/choice_field_rules_and_root_albums.pdf` using both `pypdf` and
macOS `PDFKit`.

1. Starting on Page 8
   (`3.7 Separate capture contradiction refusal from update cascade`), pressing `f`
   paints `[S]` over `Record Card^g` (`→ Page 13`).
2. In the PDF, that annotation is a `/GoTo` named destination `subsection.5.4` pointing
   to Page 13 (0-based index `12`, `cropBox` `0..612 × 0..792`, rotation `0`) at
   `point = (61.2, 227.16)` (`normalizedY = (792 - 227.16) / 792 ≈ 0.713182`), right
   above heading `5.4 Obsidian Record Card experience` (`pdf_y = 208.41`).
3. Pressing `s` jumps to the very top of Page 13 (`Create / Capture` through
   `5.3 Capture and Bob Mac Capture experience`) and alerts
   `Page 13 of 23 · ⌃O back to p. 8`. Section `5.4 Obsidian Record Card experience` is
   completely off-screen below the viewport.
4. `HighlightsLinkHintsReader.normalizedDestinationY` already computes this fraction.
   The same-page `f` → `d` jump in `vid/20261218_201959.mp4` uses the direct
   `AXScrollBar` route and lands below Highlights' translucent toolbar.

## Where the offset is lost

`HighlightsLinkHintsDispatcher.dispatchForeground` passes `normalizedY` to
`HighlightsHammerspoonPageJumper.jumpToPage`, which drops it when building the
cross-page URL. The receiver in chezmoi accepts just `path` and `page` and scrolls to
the top, always writing zero for Page 1.

Only about 29% of Page 13 remains below this anchor. Depending on zoom and window
height, a correct landing can put the viewport midpoint on Page 14. The recording shows
the old page-top landing on 13. Both the initial poll and the 0.4 s recheck must
recognize a correct anchor even if the title changes. Storing that title as the current
position would send `⌃I` to Page 14 or cause `⌃O` to skip a real Page 14 entry.

The direct Swift route separately calls `readAllPages`, reading role, frame and index
across the PDF within a shared 0.25 s deadline. This risks falling back to an
approximation and estimates document bounds from page extrema, losing outer margins.

## Governing decisions and compatibility

- Keep overlay dispatch in Bob Mac Capture (`decisions:mac-capture-is-a-thin-client`).
- Keep PDF access in `HighlightsLinkHintsReader` read-only
  (`decisions:open-pdf-writes-are-coordinated`).
- Leave render-time copy catalogs separate from link navigation
  (`decisions:code-copy-reads-render-time-catalog`).
- Preserve overlay dismissal parity for `Esc`, `q` and `Ctrl+[`
  (`decisions:q-and-ctrl-bracket-mirror-esc`).
- The wire change is additive. Existing Obsidian and older Mac clients omit `y` and
  retain page-top navigation. The old Lua parser ignores extra keys, so a new Mac build
  with an old receiver still jumps by page. Both updates must be active for anchored
  handoffs. Prefer applying and reloading Hammerspoon first.

## Changes

Use `/sase_repo` to open `chezmoi` and `bob-mac-capture`. Read each repo's `AGENTS.md`
before editing and use `/sase_memory_read` for `docs.md` before changing docs. Leave
`bob-cli`, `bob-plugins`, the vault and PDFs untouched.

### 1. Receive and verify anchors in `chezmoi`

#### URL and adapter wiring

In `home/dot_hammerspoon/highlights_pages.lua`, extend `M.parse_page_request` after the
existing path and page validation. Treat absent or empty `y` as `nil`. Otherwise require
a string matching one of the Lua patterns `^%d+$`, `^%d+%.%d*$` or `^%.%d+$`. Use
separate `:match` calls joined by Lua `or` because `|` is literal in Lua patterns.
Require `tonumber` to give a value in `[0, 1]`, returning `nil, "invalid y"` on any
failure. Preserve explicit zero. Return `{ path = path, page = page, y = y }`.

In `home/dot_hammerspoon/highlights_tab_keys.lua` pass `y = request.y` through
`handle_page_url` to `dispatch_page`. Keep the already-decoded second callback argument,
path-free rejection logging, generation cancellation, foreground, file identity, idle,
PDF view and two stable title samples. Export `viewport_position` from
`make_real_adapter` and wire it into both the live `page_deps` and
`runtime._page_deps_for_tests`.

#### Scrollbar geometry in `highlights_tab_keys.lua`

Share one calculation between `scroll_to(page_number, y)` and `landed(page_number, y)`.
Use live, finite frames in the same screen coordinates with positive heights. For a page
with top `p` and height `h`, document top `d`, document height `D` and viewport height
`H`, compute the following in points.

```text
maxScroll = max(0, D - H)
anchor = p + (y or 0) * h
offset = 0 if page == 1 and (y or 0) == 0 else clamp(anchor - d, 0, maxScroll)
value = 0 if maxScroll == 0 else offset / maxScroll
```

This keeps the top margin for Page 1 while allowing positive offsets on that page. Treat
a thrown, nil or false AX setter result as a failed start. A successful setter still
requires verification.

- Keep `covers_midpoint or entirely_visible` for `landed(page_number, nil)`.
- For explicit `y`, reread the geometry. Require the anchor to be in the viewport and
  compare the **clamped** expected offset with the actual offset in points, allowing a
  small fixed rounding tolerance (e.g. 4 pt). Use `AXValue * maxScroll` for a valid bar
  value, falling back to `area_frame.y - d` if readback is missing. When the document
  fits, visibility suffices. At the bottom clamp the anchor may be well below the top.
  Avoid any standalone success test based on the top third of the view or a percentage
  of document length. Those can accept a missed scroll even 80 pt off target. Treat
  missing or invalid geometry as unverified.

#### Departure position and history

- Implement `viewport_position(info)` as the inverse using the same live document, area
  and scrollbar. Compute `top = d + AXValue * maxScroll`, find the page containing that
  top, and return `{ page = N, y = clamp((top - p) / h, 0, 1) }`. Use the runner's
  initial title page as a hint. Reuse one children snapshot and probe a fixed number of
  nearby indices, checking `AXPageIndex` (zero-based). Include the previous page for the
  13/14 case. Avoid calling the scanning fallback in `pdf_page_element` for each probe.
  Snap a gap to the next page at zero, handle the leading margin as `(1, 0)`, and keep
  the actual visible top at the bottom clamp. Stop on a match, gap or probe limit.
  Return nil on unusable or ambiguous geometry.
- In `highlights_pages.lua` extend `M.push_jump` and `M.pop_jump` for mixed stacks.
  Retain integer entries for legacy or unknown positions. Store measured positions as
  `{ page = N, y = Y }`, including measured zero so restoring it verifies the top. Use
  one position comparison for adjacent deduplication, skipping the current position and
  detecting a new anchor. Compare page and fraction within `1e-3`, treating a legacy
  integer as page top for comparison. Preserve small nonzero fractions such as `0.005`.
  Keep `MAX_JUMPS` and per-document isolation. Return `page, y` from `pop_jump` with the
  integer first.
- In `M.run` capture departure once before popping or scrolling. Use the existing
  protected `call` wrapper for optional `deps.viewport_position(info)`. Fall back to
  integer `info.page` for an absent, throwing or invalid result. Pop against this
  departure, and take `target_y` from the popped entry or `command.y`. Keep
  `result.from` numeric for `M.message`. Use the departure page for anchored jumps and
  preserve the existing title-based alert for plain page requests.
- Record history once, on final success. A plain `goto` retains the existing
  `target ~= info.page` condition. For an anchored `goto` compare departure with
  `(target, target_y)`. On a new jump push departure and clear this PDF's forward stack.
  Back and forward push departure to the opposite side. On failure restore the popped
  entry including its fraction and leave the opposite stack intact. Ordinary line and
  half-page scrolling creates no history.

#### Poll and delayed recheck in `M.run`

- Pass `(target, target_y)` to the scrollbar attempt. For `target_y ~= nil` require a
  successful protected `deps.landed(target, target_y) == true`, even if the title
  already equals the target. Retain the existing poll interval and deadline.
- If the write fails or times out, allow the existing `scroll_to_visible(target)`
  recovery. Only this fallback and plain page jumps use the page-level poll (title match
  or `deps.landed(target)`). Keep the fallback log and `via` so a page-only recovery
  remains distinguishable from a verified anchor.
- For URL requests recheck once after `PAGE_REQUEST_RECHECK_SECONDS` (0.4 s). For an
  anchored scrollbar landing reuse the anchor predicate. For page-level success retain
  the existing title check. A same-document miss calls `run_attempts(false)` once with
  the original target, offset and departure. Reuse the inode-aware `same_document` check
  before accepting a poll or issuing another write. If the PDF changes while waiting for
  the initial landing, fail without mutating the new PDF's history. If it changes after
  a verified landing, preserve the existing recheck behavior of completing without
  another write. Ensure every exit releases `runtime.page_running` through a single
  completion.

Update the page-key history paragraph and “Open at a page from Obsidian” in `README.md`.
Explain page-top commands, optional top-to-bottom `y=<0..1>` from Mac link hints, and
`⌃O` / `⌃I` restoring measured positions for verified jumps.

### 2. Send anchors and align direct scrolling in `bob-mac-capture`

#### `Sources/BobMacCapture/Refs/HighlightsLinkHintsDispatcher.swift`

- Add `normalizedY: CGFloat? = nil` to
  `hammerspoonPageJumpURL(path:pageNumber:normalizedY:)`. Keep `URLComponents` with the
  existing path and one-based page items. For finite values append exactly one `y` item.
  Clamp to `0...1`, canonicalize nonpositive values including negative zero to positive
  zero, and format the Double with
  `String(format: "%.6f", locale: Locale(identifier: "en_US_POSIX"), clamped)`. Omit `y`
  for nil, NaN and either infinity.
- Forward `normalizedY` from `HighlightsHammerspoonPageJumper.jumpToPage`. Keep unknown
  current index on the cross-page route. For a cross-page jump with Hammerspoon running,
  return the result of one `openNonActivating(url, applicationURL: nil)`. A rejected
  open keeps the existing failure toast. Leave verification to the receiver after an
  accepted open. Never race or retry the handoff with a direct scroll.
- Retain direct `scrollToPage` for same-page links and when Hammerspoon is absent. Keep
  freshness checks, overlay dismissal, PDFKit destination extraction and rotation
  handling, external URLs, remote PDFs and `Shift-F` unchanged.

#### `Sources/BobMacCapture/Refs/HighlightsLinkHintsReader.swift`

- Add a pure
  `HighlightsLinkHintsViewport.scrollBarValue(pageIndex:targetPageFrame:normalizedY:documentFrame:viewportHeight:)`
  using the Lua formula above with zero-based indices and standardized frames. Clamp
  finite `normalizedY` and use zero when absent or non-finite. Validate geometry before
  use, and ensure the final value is finite and in `0...1`.
- Replace the sole `readAllPages` call in `scrollToPageOnQueue` and remove its unused
  private helper. Use `container.documentContainer` for the document frame,
  `container.scrollArea` for the viewport and `readPage(at:in:timeout:deadline:)` for
  the target. Request a single `kAXChildrenAttribute` element at `pageIndex` with
  [Apple's AXUIElementCopyAttributeValues](https://developer.apple.com/documentation/applicationservices/1462060-axuielementcopyattributevalues)
  (`maxValues = 1`). Check bounds, success, element type, `AXRole == "AXPage"` and
  matching `AXPageIndex` before reading its frame. Fetching all children and then
  indexing or scanning them would still scale with document length.
- Keep the serial reader queue, AX messaging timeout and shared deadline. Check the
  deadline around the indexed read and before writing. For unavailable, mismatched or
  unusable geometry within budget, call the existing proportional
  `scrollBarValue(pageIndex:normalizedY:totalPages:)` with the sanitized fraction and
  default empty pages. Keep the existing overload and its tests. On deadline expiry
  return failure without a late write. Leave `readVisiblePages` and `extractPages` for
  snapshot and freshness checks alone.

Update “Transports & toasts” in `docs/refs.md` to describe
`hammerspoon://bob-highlights-page?path=…&page=…&y=…`, the optional fraction, the need
for both updates, Hammerspoon history and the direct route's shared geometry. Direct
jumps bypass Hammerspoon history.

## Tests and acceptance

### `chezmoi`

In `tests/hammerspoon/highlights_pages_spec.lua` extend `run_fake` to inject
`viewport_position`, exercise `same_document` and record the actual arguments and
attempt counts. Keep the existing integer and no-offset tests green.

- Accept omitted and empty `y`, `"0"`, `"0.000000"`, `"1"`, `"1."`, `".5"` and
  `"0.713182"`. Reject `"."`, `"0.1.2"`, `"+0.5"`, `"-0.1"`, `"1.01"`, `"abc"`,
  `"1e-3"`, `" 0.5 "`, `"nan"`, `"inf"` and non-strings with `"invalid y"`.
- Verify mixed stack deduplication, distinct same-page offsets, preserved `0.005`,
  missing or throwing position reads, and restoration of failed back and forward
  entries. Jump from `(14, 0)` to `(13, 0.713182)` with title 14 at both ends. `⌃O` must
  still return to 14. Check that a new anchor clears forward history and a repeated
  position leaves it alone.
- For `origin = "url"`, simulate title 13 before the anchor arrives, followed by title
  14 with correct geometry. Check that the first poll waits and the 0.4 s recheck
  succeeds without another write. Simulate a late restore to the wrong offset on the
  **same** page. Expect two total scrollbar writes with the same `y`, one completion and
  one original departure in history.
- Cover both refused and ignored writes, timeout, page-only fallback with no `y` passed
  to `scroll_to_visible` or its landing check, and no retry into a different PDF. Retain
  the existing inode alias and URL cancellation tests.

In `tests/hammerspoon/highlights_tab_keys_spec.lua` add an opt-in midpoint title to
`make_pdf_view`. Keep the default title logic for existing specs. Count bar writes and
`AXScrollToVisible` calls. Use `request_page` with the real adapter, a matching decoded
path, 23 pages, 800 pt page height, 20 pt gaps and a 600 pt viewport. Share these
numbers with Swift tests.

- Start at `7 * 820 + 0.12 * 800` (Page 8). Send `page = "13", y = "0.713182"`. Assert
  `state.offset ≈ 10410.5456`, title page
  `floor((offset + area_h / 2) / 820) + 1 == 14`, one bar write, no fallback after
  draining timers and `Page 13 of 23 · ⌃O back to p. 8`. Verify `⌃O` and `⌃I` restore
  both offsets within point tolerance.
- With `ignore_bar` set and Page 13 at its top, `landed(13, 0.1)` must be false despite
  the anchor being visible. Check an inter-page gap, a missing frame and a large title
  discrepancy without an unbounded page walk.
- Check Page 1 with `y = "0.6"` and with explicit zero. Page 23 at `"0.9"` should clamp
  to `AXValue = 1` and pass verification. Its actual viewport top is `(23, 0.25)`, which
  must restore the same bottom position. Page 4 without `y` retains page-top behavior.
  An invalid `y` logs the reason without a path or scroll.

### `bob-mac-capture`

- In `Tests/BobMacCaptureTests/HighlightsLinkHintsDispatcherTests.swift` test omission,
  non-finite inputs, negative zero, clamping and exact POSIX output. Extend
  `testPageJumperUsesNonActivatingHandoffForCrossPageJump` with the real jumper,
  `FakeURLOpener` and scroll spy. Use indices 7 → 12 of 23, the path with spaces and
  `&`, and `normalizedY = 0.713182`. Assert one non-activating URL, correct scheme,
  host, decoded path, `page=13`, `y=0.713182`, nil application URL, no activating open
  and no scroll. Cover nil offset, unknown current page, rejected handoff with no second
  action, and same-page or Hammerspoon-absent calls carrying the original arguments
  exactly once without opening a URL.
- In `Tests/BobMacCaptureTests/HighlightsLinkHintsReaderTests.swift` verify the pure
  formula against `10410.5456 / 18240` for index 12. Translate document and target
  frames together to negative screen coordinates and assert the same value. Include
  outer padding, Page 1 at zero and halfway down, bottom clamp, a document fitting the
  viewport, and missing or invalid geometry. Use a small injected lookup or equivalent
  test seam to check a high index costs one child request, mismatched role or index
  takes the proportional fallback, and expiry prevents writing. Use synthetic fixtures
  without launching Highlights.

## Verification before landing

1. In `chezmoi` format only touched Lua and Markdown using the `Justfile` settings. Run
   `stylua --check` on those Lua files, `just test-hammerspoon` and `just check`.
   Exercise `just test-hammerspoon-lua54` with a Lua 5.4 interpreter when available or
   confirm the separate Lua 5.4 CI job. The regular check omits that job.
2. In `bob-mac-capture` format only changed Swift lines (4 spaces, 100 columns). Run
   `just docs-check` with `BOB_CLI_DIR` set to the primary `bob-cli` checkout. Run
   `just portable-check` on a host without Xcode, using `athena` if Swift is missing
   locally. Read `tailnet.md` via `/sase_memory_read` before remote work. If the Mac is
   available, rsync a fresh scratch copy excluding `.build` and `.git`, run
   `Scripts/bundle.sh` and `just typecheck-tests` there, then delete the copy. Never
   touch Bryan's checkout or run `just install`. Report any skipped scratch check and
   any unverified macOS targets.
3. Use `/sase_monitor` for `Scripts/macos-ci-check` from `bob-mac-capture` before
   landing. Require the complete workflow to pass, including macOS lint, build, both
   link hint test suites, bundle, smoke and install checks. After each push, monitor the
   exact-SHA macOS run to green. An offline Mac only skips the scratch check.
4. After the chezmoi commit, apply `chezmoi update -a --force` locally per its
   `AGENTS.md`. Include the Mac apply and Hammerspoon reload in rollout instructions.
   With both updates active on an interactive Mac, replay Page 8 `f` → `s` on
   `Record Card^g` in `choice_field_rules_and_root_albums.pdf` and repeat with Return.
   Confirm Highlights stays frontmost, `5.4 Obsidian Record Card experience` is readable
   near the top below the toolbar and stays put past 0.4 s, `⌃O` returns to `3.7` and
   `⌃I` returns to `5.4`. Judge the visible heading independently of the title. Report
   unrun GUI checks separately from CI.
