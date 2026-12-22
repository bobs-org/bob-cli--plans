---
tier: epic
title: 'Capture panel see-through: frost always, Peek on demand'
goal: The capture panel hides as little of the screen as possible while its contents
  stay at least as readable as today. A behind-window frost is always on and reverts
  to opaque under Reduce Transparency. A self-reverting hold-Option Peek makes the
  page behind readable on demand. Geometry, eye line, hotkeys, focus, and latency
  budgets are unchanged.
decisions:
  ship_peek:
    ask: Ship hold-Option Peek as phase 2, so the page behind the panel is readable
      on demand?
    default: true
    why: Blur can't make covered text readable. Peek costs no lane time, and its toggle
      undoes it
    answer: true
  default_backdrop:
    ask: Which behind-window backdrop should ship as the default?
    choices:
      popover: NSVisualEffectView .popover, pinned active. Lightest frost; avoids
        the macOS 26 glass bugs
      hud_window: NSVisualEffectView .hudWindow. Darker, more separation; looks like
        a dark HUD in light mode
      glass: NSGlassEffectView, like Refs. Closest family match; exposed to the stale
        and foggy glass bugs
    default: popover
    why: Capture stays visible while not key and re-frames often, where Tahoe glass
      misbehaves
    answer: popover
  settings_toggles:
    ask: Add a Settings Appearance section with Translucent background and Hold Option
      to peek toggles?
    default: true
    why: 'Cheap insurance: a failing backdrop becomes a switch flip instead of a revert.
      No slider'
    answer: true
  peek_feel:
    ask: How should Peek arm and look?
    choices:
      glance: Option alone for 300 ms, fade to alpha 0.12 in about 140 ms, back in
        about 90 ms
      deliberate: Option alone for 450 ms, fade to alpha 0.2. Fewer accidental peeks;
        feels slower
    default: glance
    why: Option chords press their second key well under 300 ms, and bare Option is
      unbound on your Mac
    answer: glance
  record_frosted_decision:
    ask: 'Record a decisions strand: the capture panel is frosted, and see-through
      is a quasimode?'
    memory:
    - decisions
    default: false
    answer: false
phases:
- id: frost
  title: Frosted capture panel shell with accessibility fallbacks
  size: medium
  depends_on: []
  description: 'frost: In bob-mac-capture, replace the capture panel''s opaque window
    background with a behind-window frosted backdrop. It is installed as a SwiftUI
    background representable at the CapturePanelView root and never re-parents panel.contentView.
    It also adds the live Reduce Transparency and Increase Contrast fallbacks, 0.5
    pt well hairlines, shadow tracking on height changes, the Translucent background
    toggle, the hidden backdrop key, docs, hosted tests, and the lane-cost statement.'
- id: peek
  title: Hold-Option Peek quasimode
  size: medium
  depends_on:
  - frost
  description: 'peek: In bob-mac-capture, add a pure CapturePeekPolicy state machine
    in CaptureCore, testable on Linux. The controller wires it through the existing
    local event monitor so that holding Option alone fades the capture panel to a
    ghost, and every exit restores the panel instantly and idempotently. Also adds
    the Hold Option to peek toggle, Reduce Motion handling, keyboard and panel docs,
    and the conditional decision record.'
proposed_by: bbugyi200.apollo.research.9z.plan
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-21 15:29:42
status: done
bead_id: bob-cli-121
---

- **PROMPT:** [prompts/202612/capture_panel_see_through_1.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/capture_panel_see_through_1.md)
- **BEAD:** [bob-cli-121](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-121/README.md)

# Capture panel see-through: frost always, Peek on demand

This plan implements bob.md task `^transparent-capture-panel`: "Make the capture panel
slightly transparent, so I can see the window behind it!" The task's goal: hide as
little of the screen as possible while keeping the panel's contents highly readable.

**Source.** The lead-researcher report
`research:202612/capture_panel_see_through/capture_panel_see_through__final.md`. Its
verdict is **build, but build the goal, not the title.** A static, uniformly "slightly
transparent" window dims every glyph, syntax hue, and hold-dim cue. Contrast modeling
puts the agenda's link blue under the 4.5:1 floor at 90% window alpha. The HCI
literature (Harrison et al. CHI '95, Harrison & Kurtenbach UIST '95, Ishak & Feiner UIST
'04) says text-over-text transparency is the worst case. The recommended design splits
the two needs:

1. **Frost, always on (phase `frost`).** A native behind-window frosted backdrop
   replaces the opaque `windowBackgroundColor` slab. The page behind shows through as
   color, shape, and motion, and every line of capture text stays on the material wells
   it already sits on.
2. **Peek, on demand (phase `peek`).** Hold ⌥ Option alone for about 300 ms and the
   whole panel fades to a faint ghost, so the page behind becomes readable. Release,
   type, or click and it snaps back. It is a self-reverting quasimode that can't be left
   on.

All work lands in **bob-mac-capture** only. Open it with `/sase_repo`
(`sase repo open bob-mac-capture`) and read its `AGENTS.md` before editing. There are no
bob-cli code changes, no JSON contract changes, and no release-train interaction.
Transparency is pixels, and pixels belong to the app
(`decisions:mac-capture-is-a-thin-client`).

## Governing decisions

- `decisions:mac-capture-is-a-thin-client`: a presentation-only change. The app keeps
  rendering what bob returns, and nothing here touches grammar, previews, or writes.
- `decisions:capture-keystrokes-have-latency-budgets`: each phase states its lane cost
  and benches hotkey-to-panel (≤ 60 ms p95) before and after. A budget miss or a >20%
  regression blocks landing.
- `decisions:idle-capture-shows-ledger-agenda`,
  `decisions:idle-capture-shows-day-ribbon`,
  `decisions:idle-capture-mirrors-walk-attention`: the tall idle agenda, day ribbon, and
  walk marks stay exactly as they are. Frost makes that height polite instead of
  shrinking it. Fixed eye line, folds, and the hold-dim cues (agenda 0.35, preview 0.55)
  are untouched.
- `decisions:q-and-ctrl-bracket-mirror-esc`: Peek binds no key. `q`, `Ctrl+[`, and
  Escape keep their layering, and a keyDown during Peek restores the panel and is then
  delivered normally.

## Requirement adjustments

**Adopted from the report (baseline, not relitigated):**

1. _Reframed._ "Slightly transparent" means _frosted by default, see-through on demand_.
   Static uniform window `alphaValue` translucency is rejected as the resting state, and
   so is an opacity slider.
2. _Readability floor (added)._ No capture text ever sits on raw backdrop. Composited
   text must not read worse than today's opaque panel in any light/dark pairing. Under
   Reduce Transparency the panel is exactly as opaque as today.
3. _"See behind" is a gesture (added)._ Reading the covered page is Peek's job. Peek
   reverts itself and is never persisted.
4. _The system owns the ambient dial (added)._ No opacity slider, ever. At most two app
   toggles.
5. _Interaction otherwise identical (kept)._ Same geometry, eye line, hotkeys, focus
   behavior, and footer. No show fade, no click-through, no drag-anywhere.
6. _Scope (narrowed)._ The capture panel and the modes it hosts (event-note,
   meeting-note). Refs, the HUDs, and bob-cli are untouched.

**Planner adjustments (called out, each justified by the code or the execution model):**

- **A1. The phase-0 spike becomes a landed comparison key plus post-install
  acceptance.** The report's half-day spike happens on a scratch build "not landed",
  where Bryan picks the primitive by eye. Agents can't do that. bob-mac-capture's
  `AGENTS.md` forbids using Bryan's checkout or `just install` on the Mac, and CI can't
  sample behind a window. So phase `frost` ships the default backdrop (decision
  `default_backdrop`) behind a one-file `CapturePanelBackdrop` seam. It also reads a
  hidden `capturePanelBackdrop` key (`popover | hudWindow | glass`), so Bryan runs the
  spike in his own windows with
  `defaults write org.bobs.bob-mac-capture capturePanelBackdrop glass` and a relaunch.
  The report's spike checks become the post-install acceptance list below: stale
  backdrop under moving windows (forum 810314), non-key appearance (818901), corner
  fringes, text crispness, and live-resize smoothness.
- **A2. Peek arms only from rest.** The report says ⌥ held _alone_. The code makes this
  stricter. `isControlHeldAlone` only inspects the current flags, so releasing ⌘ out of
  a held ⌘⌥ chord would leave "Option alone" and arm a peek nobody asked for. A chord
  that ends while the panel becomes key would do the same. So Peek arms only when Option
  goes down while no other modifier (⌘ ⌃ ⇧) is held. A show or become-key that starts
  with any modifier held enters the chord-suppressed state until all modifiers lift.
- **A3. The "after" bench is owed after install.** Hotkey-to-panel is measured from the
  _installed_ app's `org.bobs.bob-mac-capture` signposts (`Scripts/capture-perf-report`
  over `log show`), and agents can't install the new build. Each phase captures the
  "before" numbers from the Mac's current signpost log (pull `log show` output over
  `ssh mac` and run `Scripts/capture-perf-report --input`) and states the lane cost. The
  "after" numbers are recorded as a `PROPOSED FOLLOW-UP:` on the phase bead for Bryan's
  first installed session, following the precedent of the `bob-cli-t1.15.3` in-app
  signpost follow-up. Never claim an "after" number that was not measured. If the
  installed bench later misses the budget or regresses more than 20%, the Translucent
  background toggle is the immediate rollback and the phase reopens.

## Resolved open questions

The report lists 12 open questions. A plan may carry at most five decisions, so the four
that most change what you get are frontmatter decisions. The rest take the report's
recommended default, which this plan fixes.

| #    | Report question                                | Resolution                                                                                                                                                                                                             |
| ---- | ---------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1, 2 | Shell primitive; `NSVisualEffectView` material | Decision `default_backdrop` (default `popover`). The hidden key (A1) lets you compare all three on device                                                                                                              |
| 3    | Agenda/preview material step                   | **Fixed: keep today's materials.** The ladder stays a post-install follow-up: agenda pane and preview step `.thinMaterial` → `.regularMaterial` together, then editor `.regularMaterial` → `.thickMaterial`, then stop |
| 4    | Ship Peek?                                     | Decision `ship_peek` (default yes)                                                                                                                                                                                     |
| 5, 6 | Peek modifier, delay, alpha, durations         | Decision `peek_feel` (default `glance`). Option alone is fixed, and Reduce Motion always gives zero durations                                                                                                          |
| 7    | Scroll-through while peeking                   | **Fixed: no.** `ignoresMouseEvents` stays false, so a click restores and never reaches the page                                                                                                                        |
| 8    | `isMovableByWindowBackground`                  | **Fixed: no**, matching Refs and `GlassPanelHost`                                                                                                                                                                      |
| 9    | Settings surface                               | Decision `settings_toggles` (default yes: two toggles, no picker, no slider)                                                                                                                                           |
| 10   | Backdrop corner radius                         | **Fixed: 0.** The titled frame clips it. Match the window corner only if fringes show on device (follow-up). Refs' 20 is a borderless silhouette                                                                       |
| 11   | Peek on the Ref Panel                          | **Fixed: deferred** (`RefsKeyRouter` already binds Option-modified keys)                                                                                                                                               |
| 12   | New decision record                            | Memory decision `record_frosted_decision`. It defaults to off because you didn't ask for a memory change                                                                                                               |

**Code vs report.** The report's load-bearing claims check out at bob-mac-capture
`a830ce43` (current `origin/master`):

- `makePanel()` never sets `isOpaque` or `backgroundColor`.
- `sizingOptions = [.minSize, .maxSize]` carries the centering-loss warning comment.
- `CapturePanelController.swift` has exactly 33 `panel.contentView` references.
- Hosted tests assign `.contentView` directly (for example `BlockIDFieldFocusTests`,
  `CaptureTaskTagHostedTests`, `RenderFixtureWriter`).
- The local monitor's `.flagsChanged` branch feeds `noteModifierFlagsChanged`.
- `isControlHeldAlone` masks `[.control, .shift, .option, .command]`.
- `HighlightsLinkHintsGlassCapsuleBackground` is a live `NSGlassEffectView`
  representable in a clear window.
- `RefsPanelView` draws its well hairline as
  `.stroke(.primary.opacity(0.08), lineWidth: 0.5)` and has the
  `reduceTransparencyOverride` test seam.
- Settings toggles flow `AppSettings @Published` → `AppDelegate` sink → model property
  (see `typingTipsEnabled`).
- `SnoozeWakeHUDController` takes injectable `reduceTransparency` / `reduceMotion`
  closures that respect `ProbeDisplayOverrides`.
- No capture view paints an opaque root background, so clearing the window is not a
  silent no-op at the SwiftUI layer. The hosting view's layer still needs checking (see
  phase `frost`).

One gap the report did not mention: render fixtures are CI artifacts curated for docs
(`docs/develop/render-fixtures.md`), not pixel-compared tests. Hairlines change those
images on purpose, and no checked-in snapshot gate needs regenerating.

## Phase `frost`: frosted shell (medium)

**Backdrop seam.** Add `Sources/BobMacCapture/CapturePanelBackdrop.swift`. It must be
the only file that names a backdrop primitive.

- `enum CapturePanelBackdropStyle: String { case popover, hudWindow, glass }`, parsed
  from the defaults string. Unknown or missing values resolve to the `default_backdrop`
  choice.
- A non-interactive `NSViewRepresentable`:
  - `.popover` / `.hudWindow`: an `NSVisualEffectView` with
    `blendingMode = .behindWindow`, `state = .active` (never
    `.followsWindowActiveState`, because the panel stays visible while not key), and the
    matching material.
  - `.glass`: an `NSGlassEffectView` with `cornerRadius = 0`.
  - Hit-testing returns nil, and the view is accessibility-hidden.
- A `previewMode` / override input in the style of
  `RefsPanelView.reduceTransparencyOverride`. Render fixtures and design tests paint
  nothing there and keep compositing on their opaque base. Representables and
  `.glassEffect` blank `ImageRenderer` snapshots.
- The backdrop is square (radius 0). The titled window frame clips it.

**Install site (never re-parent).** Keep `panel.contentView == NSHostingView` and leave
`sizingOptions = [.minSize, .maxSize]` and its comment as they are. Attach
`.background { CapturePanelBackdrop(...).ignoresSafeArea() }` to `CapturePanelView`'s
outermost view (`eventNoteObservedContent`, the `ZStack` that also hosts
`GcalNotePickerView` and `MeetingNotesPanelView`), so event-note and meeting-note modes
inherit it. Show it only while translucency is _effective_.

**Effective translucency.** Effective means
`translucentBackground setting && !reduceTransparency`.

- Inject `reduceTransparency` and `increaseContrast` closures into
  `CapturePanelController` the way `SnoozeWakeHUDController` does: default to
  `NSWorkspace.shared.accessibilityDisplayShould…`, and have `AppDelegate` pass the
  `probeDisplayOverrides` variants.
- Read the state at `prewarm`/`makePanelIfNeeded`, then observe
  `NSWorkspace.accessibilityDisplayOptionsDidChangeNotification` on
  `NSWorkspace.shared.notificationCenter` and the setting's sink, so changes apply live
  while the panel is visible.
- On each change: set `panel.isOpaque = !effective`, set
  `panel.backgroundColor = effective ? .clear : .windowBackgroundColor`, publish one
  model flag the view reads, and call `invalidateShadow()`. Never touch
  `panel.alphaValue`, which phase `peek` owns.
- The show path does no new work.
- Make sure the hosting view's backing layer, if any, has no opaque `backgroundColor`
  while effective. A hosted test asserts this.

**Shadow.** In `applyContentMetrics`, after an applied content-height change actually
re-frames the panel, call `panel.invalidateShadow()` when translucency is effective. A
non-opaque window's shadow is derived from its content, and capture resizes on almost
every preview settle.

**Hairlines.** Add one small shared modifier (for example
`capturePanelWellHairline(cornerRadius:)`). It overlays
`RoundedRectangle(cornerRadius: r).stroke(.primary.opacity(c), lineWidth: 0.5)`, with
`c = 0.08` normally and `0.25` when `@Environment(\.colorSchemeContrast) == .increased`.

- Apply it to wells that sit directly on the backdrop: the editor well, the idle agenda
  pane (`CaptureAgendaView`), the live preview, and the top-level picker, card, and
  choice surfaces that use `.regularMaterial` / `.thinMaterial` with a rounded clip in
  `CapturePanelView.swift`. Match each site's own corner radius.
- Hairlines draw in both opaque and translucent modes, so the two panels share one
  visual grammar.
- Leave nested rows and capsules inside a well alone.

**Materials.** Change no material: the agenda and preview stay `.thinMaterial`, and the
editor, cards, and pickers stay `.regularMaterial`. The step ladder is a post-install
follow-up (see the resolved-questions table), so the device pass changes one variable at
a time.

**Settings.**

> [!decision] settings_toggles

- Add `AppSettings.capturePanelTranslucent` (key `capturePanelTranslucent`, default true
  when unset, same load pattern as `typingTipsEnabled`).
- Add a new `Section("Appearance")` in `SettingsView`, directly after "Hotkey", with
  `Toggle("Translucent background", …)`. Its caption, shown only while Reduce
  Transparency is on: "macOS Reduce Transparency is on, so the panel stays opaque."
- Wire it through the `AppDelegate` sink to the model or controller.

> [!decision] settings_toggles = no

Add no Settings UI. Translucency is always requested, and Reduce Transparency is the
only way back to an opaque panel. Keep the internal `translucent` input so the hosted
tests can still drive both modes.

Either way, add `AppSettings.capturePanelBackdrop` (string, read at init, no UI) and
document it as a `defaults write` key that needs a relaunch, following the
`refsInspectorNotesPageSize` precedent in `docs/settings.md`.

**Docs (`just docs-check`).**

- `docs/capture-panel.md` §Panel gets an **Appearance** bullet: the frost, the Reduce
  Transparency and Increase Contrast behavior, the hidden key, and a sentence explaining
  that render fixtures stay on the opaque base _because_ CI can't photograph a
  behind-window blur, so nobody "fixes" them.
- `docs/settings.md` gets `## Appearance`, with a table in the house style.
- `docs/idle-agenda.md` changes only if materials step.
- `docs/develop/render-fixtures.md` gets a one-line note on why the fixtures stay
  opaque.

**Tests (hosted, `Tests/BobMacCaptureTests`).**

- New `CapturePanelTranslucencyTests`:
  - Translucent: the window is non-opaque, its background is `.clear`, and the backdrop
    is installed. Reduce Transparency override on, or the setting off: the window is
    opaque with `windowBackgroundColor` and no backdrop.
  - Toggling either input while visible flips the window live.
  - `alphaValue == 1` and `ignoresMouseEvents == false` in every mode.
  - `panel.contentView` is still the `NSHostingView`, and the hosting layer has no
    opaque fill.
- **Metrics invariance gate:** for a fixed compact height, `titlebarSafeAreaInset` and
  the eye-line top are identical with the backdrop on and off. A backdrop that insets
  the host silently moves the caret.
- Unit-test the style parsing (unknown → default).
- Keep `CapturePanelTitleLayoutTests`, `CapturePanelEyeLineTests`, the agenda-layout and
  publish suites, and the design and render-fixture tests green.

**Lane cost (state it in the commit and the final report).**

- Hotkey-to-panel: no added work on the show path. Translucency is applied at prewarm
  and on change, never per show.
- Keystroke lanes: zero subprocesses, zero model publications, and zero per-keystroke
  work.
- Applied-height lane: one `invalidateShadow()` per re-frame, plus WindowServer
  behind-window compositing during live resize. That compositing is the real risk on the
  8 GB M1, which is why live-resize smoothness is on the acceptance list.
- Bench as in A3.

**Gates.**

- `just portable-check` (run it on a host with Swift, such as athena, if this one has
  none).
- Scratch-typecheck on the Mac per `AGENTS.md`: rsync without `.build`/`.git`, run
  `bundle.sh` and `just typecheck-tests`, then delete the copy. If the Mac is offline,
  say the macOS targets are unverified.
- `Scripts/macos-ci-check` before landing.
- `just docs-check`.
- After the push, watch the exact-SHA macOS CI run to green with `/sase_monitor`.
- Format only changed lines (`.swift-format`, 100 columns).
- Never close the phase while the macOS Build is unverified.

**Exit.**

- CI is green on the exact SHA.
- The hosted translucency and metrics-invariance tests pass.
- The lane-cost statement and "before" bench are recorded.
- The post-install acceptance list below is attached to the phase bead as a
  `PROPOSED FOLLOW-UP:` for Bryan.

> [!decision] ship_peek = no

This phase also owns the decision-record step described at the end of phase `peek`. Run
it here, because phase `peek` lands nothing.

## Phase `peek`: hold-Option quasimode (medium, after `frost`)

> [!decision] ship_peek = no

This phase lands nothing. Its agent ends with a typed `NO_COMMIT_REASON` naming
`ship_peek = no`. Phase `frost` owns the decision-record step.

> [!decision] ship_peek

Build everything below. This phase depends on `frost` because both phases edit the
Settings Appearance section, `AppSettings`, the `AppDelegate` wiring,
`docs/settings.md`, and `docs/capture-panel.md`. Functionally, Peek would also work on
an opaque panel.

**Policy (`Sources/CaptureCore/CapturePeekPolicy.swift`, portable, no AppKit).** Write
it as a pure value-type state machine in the style of `CaptureTypeAheadHold`, with
caller-supplied monotonic time and generations so timers are deterministic in tests.

- **States:** `readable`, `armed(generation)`, `peeking`, `suppressed`.
- **Inputs:**
  - `modifiersChanged(option:, others:)`: booleans, where `others` = any of ⌘ ⌃ ⇧ (Caps
    Lock and Function are ignored).
  - `keyDown`, `pointerDown`.
  - `armElapsed(generation)`.
  - `resignKey`, `hide`, `show(modifiersHeld:)`, `submit`, `panelSwitch`.
  - `markedTextBegan`, `setEnabled(Bool)`.
- **Outputs:** the target alpha plus a transition duration, and arm or cancel timer
  requests.
- **Rules:**
  - Arm only on an Option press from an all-modifiers-up state (A2), while enabled and
    with no IME marked text.
  - From `armed`, the delay elapsing goes to `peeking`. Option up or another modifier
    goes to `readable`. A keyDown or pointerDown goes to `suppressed`.
  - From `peeking`, Option up goes to `readable` with the return duration. A keyDown or
    pointerDown goes to `suppressed` with an instant restore. Another modifier,
    resignKey, hide, panelSwitch, submit, or disable goes to `readable` instantly.
  - `suppressed` leaves only when all modifiers are released.
  - `show` always starts `readable`, or `suppressed` if any modifier is held at show.
  - Restoring is idempotent.
- **Constants** come from `peek_feel`. Reduce Motion sets both durations to 0.
- **Ordering:** a key event always restores _before_ it is routed. The policy never
  swallows keys.

**Tests (`Tests/CaptureCoreTests/CapturePeekPolicyTests.swift`, run by
`just portable-check` on Linux).**

- A transition truth table covering every edge above.
- ⌘⌥ → release ⌘ never arms.
- An Option chord's second key within the delay never peeks, and key-repeat never
  flickers.
- Show with Option held starts suppressed.
- Disable while peeking restores.
- A stale `armElapsed` generation is ignored.
- Reduce Motion gives zero durations.

**Controller wiring (`CapturePanelController`).**

- In the existing local monitor (`installKeyMonitorIfNeeded`), feed `.flagsChanged` into
  the policy next to `model.noteModifierFlagsChanged`. Control-alone and
  Option-from-rest are mutually exclusive.
- `.keyDown`: restore first, then `return self.routeKeyDown(event)` unchanged.
- Mouse-down: restore, then the existing `noteMouseDownInPanel`.
- Call the restore inputs from:
  - `windowDidResignKey`
  - `hidePanel`, which also covers Escape, `q`, and `Ctrl+[` hides, plus the Ctrl+Tab
    path through `BobPanelCoordinator.switchPanels`
  - the submit path
  - the show path, which sets `alphaValue = 1` before ordering front
  - the setting's sink

  The monitor goes blind when the panel isn't key, which is why the resign and hide
  paths must restore.

- Apply alpha with `NSAnimationContext.runAnimationGroup` (ease-out, the policy's
  duration) on `panel.animator().alphaValue`. An instant restore must cancel an
  in-flight fade: run a zero-duration group and set the value, so a late animation frame
  can't leave the window ghosted.
- Run the arm timer as a `Task.sleep` with a generation check, like
  `openHintRevealTask`.
- Read the marked-text guard from the cached editor's `hasMarkedText()`.
- `ignoresMouseEvents` stays false. There is no scroll-through or click-through, and the
  Ref Panel gets no Peek in this epic (resolved questions 7 and 11).

**Settings.** Peek stays available under Reduce Transparency, because it is momentary
and user-initiated.

> [!decision] settings_toggles

Add `AppSettings.capturePeekEnabled` (key `capturePeekEnabled`, default true when unset)
and add `Toggle("Hold Option to peek")` under Translucent background in the Appearance
section. Wire it to the policy's `setEnabled`.

> [!decision] settings_toggles = no

Peek is always enabled, with no Settings UI.

**Docs (`just docs-check`).**

- `docs/keyboard.md`: a new `## Peeking behind the panel (hold Option)` section with the
  trigger, every exit, and the notes that it never swallows a key and never clicks
  through.
- `docs/capture-panel.md` §Panel: one Peek sentence.
- `docs/settings.md` §Appearance: the toggle.
- No footer pixels or hint chips.

**Lane cost.**

- Zero subprocesses, zero model publications, and zero per-keystroke work. A keyDown
  adds one O(1) policy step, and alpha is WindowServer compositing.
- Bench and gates as in phase `frost`.
- A hosted test drives synthetic `flagsChanged`, keyDown, resign, and hide events
  through the controller. It asserts that `alphaValue` returns to 1 on every exit path
  and that the keyDown still reaches the editor.

**Decision record.**

> [!decision] record_frosted_decision

Use `/sase_memory_write` to author one `decisions` strand in bob-cli's
`sase/memory/decisions/`, worded as in the research report's "Afterwards, record the
decision" section:

- **Applies to:** Bob Mac Capture.
- **Claim:** frost at full window alpha, Peek as the only see-through (drop Peek if
  `ship_peek = no`), no slider, and Reduce Transparency and Increase Contrast fallbacks.
- **Why:** the HCI and contrast evidence. Cite the research label and this plan.
- **Cost:** the glass can't be snapshot-tested, and there is no ambient read-through.
- **Reopens when:** Apple fixes or deprecates the relevant APIs, or Peek goes unused
  while Bryan still asks for ambient see-through.

Then run `sase memory init`.

> [!decision] record_frosted_decision = no

Change no memory. Leave a `PROPOSED FOLLOW-UP:` note on the phase bead with the proposed
strand wording.

**Exit.**

- The policy tests are green under `portable-check`.
- CI is green on the exact SHA.
- The docs are updated.
- The post-install acceptance list is extended with the Peek checks.

## Post-install acceptance (Bryan, on the Mac, after each phase lands)

CI can't see behind a window, so the final visual call happens on hardware. Check the
panel in light mode and in dark mode, each over:

- a white article
- a dark page
- Obsidian in the opposite theme
- a saturated image
- a playing video

The checks:

- Editor syntax spans and washes are as legible as today. Agenda title, day ribbon, walk
  marks, and de-emphasized rows are legible. No ghost text in any well.
- **Stale-backdrop probe:** scroll a page and move a window beneath the panel. The frost
  must update live (forum 810314; run it with `capturePanelBackdrop glass` too).
- **Non-key probe:** click the page behind. The panel must not turn foggy or flat (forum
  818901).
- **Left/right block test:** you can tell which side of the page a wide colored block is
  on through the frost. If you can't, the frost is decorative and should be toggled off.
- Typing grows the preview with the eye line fixed and the shadow following. A width
  resize keeps the title line. Typing over dense backdrops causes no wrong selection,
  and live resize while typing through agenda → preview → picker stays smooth.
- Corners show no clear fringes at the square backdrop. Text is as crisp as the Refs
  content well.
- Event-note and meeting-note modes each get a glance.
- Toggling Reduce Transparency and Increase Contrast live while the panel is visible
  works. Check with a full-screen app behind. The hotkey show still feels immediate.
- **Peek:** 13 pt body text behind the panel becomes readable, and every exit (Option
  up, any key, click, ⌘-Tab away, Escape, Ctrl+Tab, submit) restores. An ⌥-arrow or
  ⌥-Return burst never flashes the panel.
- Run `Scripts/capture-perf-report` for hotkey-to-panel and keystroke-to-paint and
  compare against the phase's recorded "before" numbers.

If a backdrop fails here, switch it with the hidden key or turn off Translucent
background, then file a follow-up. Material ladder steps and corner matching are
one-constant changes in a follow-up.

## Follow-ups (not scheduled)

Each needs demonstrated need after real use:

- the material-ladder step, if agenda or preview text competes with the backdrop
- matching the backdrop to the window corner radius, if fringes show
- scroll-through while peeking
- Ref Panel Peek parity
- drag-anywhere (`isMovableByWindowBackground`)
- removing the hidden backdrop key once Bryan has picked a backdrop
