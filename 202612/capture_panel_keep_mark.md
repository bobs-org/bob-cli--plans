---
tier: epic
title: Google Keep mark in the capture panel
goal: 'The Mac capture panel shows a gold Keep bulb with a count in exactly the cases,
  and for the same reason, as the Obsidian footer''s Keep segment, because both follow
  one rule that bob owns and pins with conformance vectors.

  '
decisions:
  placement:
    ask: Where should the capture panel show the Keep mark?
    choices:
      title_row: Idle title row after the s/w/b marks; shows only while the draft
        is empty
      footer: Always-visible footer row; stays while typing but crowds the action
        buttons
    default: title_row
    why: the title row is already the panel's attention strip; the mark is noise while
      typing
    answer: title_row
  decision_record:
    ask: Add a decisions-web record for the Keep mark design once the Mac mark lands?
    memory:
    - decisions
    default: false
    answer: false
phases:
- id: bob-indicator
  title: bob computes keep.indicator with conformance vectors
  depends_on: []
  size: medium
  description: 'bob-indicator: add the additive keep.indicator block to bob gkeep
    status JSON, K1-K14 vector tests, goldens, and docs/gkeep.md.'
- id: footer-vectors
  title: Pin the Obsidian footer's Keep segment to K1-K14
  depends_on:
  - bob-indicator
  size: small
  description: 'footer-vectors: bob-plugins vector test for keepInboxViewModel, plus
    the singular-count and UTC-clock copy fixes it exposes.'
- id: mac-core
  title: Keep status decode, client, policy, tone, and presentation (CaptureCore)
  depends_on:
  - bob-indicator
  size: medium
  description: 'mac-core: CaptureCore models, the gkeep-status client lane, refresh
    policy, KeepMarkTone, presentation threading, and tests.'
- id: mac-mark
  title: KeepStatusStore, the Keep mark view, Settings, and docs (BobMacCapture)
  depends_on:
  - mac-core
  size: medium
  description: 'mac-mark: the presence-gated store, the title-row mark view and design
    renders, Settings diagnostic, docs, and the optional decision record.'
proposed_by: bbugyi200.apollo.i4
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-08 11:08:52
status: done
bead_id: bob-cli-vz
---

- **PROMPT:** [prompts/202612/capture_panel_keep_mark.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/capture_panel_keep_mark.md)
- **BEAD:** [bob-cli-vz](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-vz/README.md)

# Google Keep mark in the capture panel

## Goal

Bob Mac Capture's capture panel gets a small gold **Keep mark**: a lightbulb glyph plus
a count. It means the same thing as the gold bulb in the Obsidian footer: _this many
Google Keep notes are waiting for `bob gkeep pull`_. It appears in exactly the cases
where the footer's Keep segment appears, for the same reason. That guarantee comes from
one rule owned by bob. It does not depend on a second implementation that happens to
agree with the first.

## What the Obsidian footer does today (the rule we are matching)

bob-ledger-tools `plugins/bob-ledger-tools/src/292-keep-inbox-model.js`
(`keepInboxViewModel`, documented in bob-plugins `docs/bob-ledger-tools.md` § Keep inbox
indicator) reads `bob gkeep status -f json` (bob-cli `docs/gkeep.md` § Status). It
paints the Keep segment like this:

| Report                                                                                                                                | Footer Keep segment                                           |
| ------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------- |
| `configured: false`, no report yet, or an error document                                                                              | hidden                                                        |
| `keep.verified` is not `true` (any state)                                                                                             | hidden                                                        |
| `state: auth` (verified)                                                                                                              | dashed `lightbulb-off` pill with no count ("sign-in expired") |
| `state: ok`, not stale, and `checked_at` within the last 24 h, with `pull.total > 0`                                                  | gold **fresh** pill showing the count                         |
| `state: ok`, not stale, with total 0                                                                                                  | hidden (clear)                                                |
| `state: ok`, not stale, with `checked_at` missing, in the future, or more than 24 h old                                               | hidden (unknown)                                              |
| `stale: true` (pull invalidated it, or offline/locked/rate_limited/error with a prior count), `checked_at` within 24 h, and total > 0 | dashed **stale** pill showing the last-known count            |
| anything else                                                                                                                         | hidden (unknown)                                              |

The footer's inbox-tray segment (open inbox-tree tasks) is **not** part of this feature.
The request is the Keep icon, and the tray depends on Obsidian's Tasks cache.

## Design

### Architecture: bob owns the rule, every client renders it

`bob gkeep status -f json` gains an additive `keep.indicator` block. It is bob's port of
the rule above, plus the footer's explanatory copy. A table of **Keep indicator
conformance vectors (K1–K14)** in `docs/gkeep.md` fixes the rule. Rust tests run those
vectors, the Obsidian footer's JS model is pinned to the same vectors, and the Mac panel
renders bob's block without re-deriving anything. This follows the precedent set by
`bob walks`, its S/W/B vectors, and the Mac s/w/b marks
(decisions:idle-capture-mirrors-walk-attention), and it keeps the Mac a thin client
(decisions:mac-capture-is-a-thin-client).

Rejected alternatives:

- **Port `keepInboxViewModel` to Swift.** That creates a second engine that can drift
  from the footer, which is exactly what the walk-marks decision rejected.
- **Have the Mac read bob's status cache file.** That couples the app to a private
  host-local format.
- **Move the Obsidian footer onto `keep.indicator` now.** The footer would then need a
  fallback for an older bob for a while. Pinning it to the vectors gives the same
  guarantee with a much smaller runtime change.

### The `keep.indicator` contract (schema_version stays 1, additive)

```json
"indicator": {
  "show": true,
  "tone": "fresh",
  "count": 3,
  "reason": "fresh",
  "label": "3 Google Keep notes to pull",
  "lines": [
    "Google Keep · 3 notes to pull",
    "1 new · 1 link → reading queue · 1 archive-only",
    "1 pinned stays in Keep"
  ]
}
```

- `reason` is always present. The shown values are `fresh`, `stale`, and `signin`. The
  hidden values are `clear`, `unknown`, `unverified`, and `unconfigured`.
- `tone` is equal to `reason` when `show` is true, and `null` when hidden.
- `count` is `pull.total` for `fresh` and `stale`, and `null` for `signin` and hidden.
- `label` is one spoken sentence with no relative age. Fresh:
  `3 Google Keep notes to pull` (singular `1 Google Keep note to pull`). Stale: the same
  sentence plus `, as of HH:MM`. Sign-in: `Google Keep sign-in expired`. Hidden: `null`.
- `lines` holds the facts behind the reason. It is ported from the footer's tooltip
  copy, without the footer's relative "Checked …" line or its click hints, and with all
  times in **bob's local clock** (`Clock::hhmm`). Hidden gives `[]`.
  - fresh: `Google Keep · N notes to pull` (singular `1 note to pull`), then the
    breakdown joined with `·` (`N new`, `1 link → reading queue` /
    `N links → reading queue`, `N revised`, `N archive-only`; omitted when empty), then
    stays joined with `·` (`1 pinned stays in Keep` / `N pinned stay in Keep`, the same
    for shared and empty; omitted when empty).
  - stale: `Google Keep · N notes to pull, as of HH:MM`, then the breakdown, then the
    state lines:
    - `ok`, invalidated by a pull:
      `A pull changed Keep since this count · rechecking soon`.
    - `offline`: `Offline since HH:MM · next try about HH:MM`, or the footer's partial
      forms when `error.since` or `next_check_at` is missing.
    - `locked`: `Can't read the Keep token without a passphrase prompt`, then
      `Run bob gkeep list in a terminal once to unlock`.
    - `rate_limited`: `Google asked Bob to slow down · next check after HH:MM`.
    - `error` or anything else: `Keep check failed: <first message line>`, then
      `Run bob gkeep doctor`.
  - signin: `Google Keep sign-in expired`, `Run bob gkeep login in a terminal`.
- Recency is decided with bob's clock at report time: `0 ≤ now − checked_at ≤ 24 h`.
- The `unconfigured` document carries `{show:false, reason:"unconfigured", …}`. An error
  document (`ok: false`, exit 2) carries no indicator, and clients hide.

### Conformance vectors (UTC clock, `now` = 2026-10-31T14:30:00Z unless noted)

| Id  | Report setup                                                                 | show · tone · count · reason       | `lines[0]`                                                                                                |
| --- | ---------------------------------------------------------------------------- | ---------------------------------- | --------------------------------------------------------------------------------------------------------- |
| K1  | `configured: false`                                                          | false · null · null · unconfigured | —                                                                                                         |
| K2  | configured, no observation, no failure                                       | false · null · null · unverified   | —                                                                                                         |
| K3  | not verified, `offline` failure                                              | false · null · null · unverified   | —                                                                                                         |
| K4  | ok, total 3 (1 new, 1 link, 1 pending), 1 pinned, checked 14:26              | true · fresh · 3 · fresh           | `Google Keep · 3 notes to pull`                                                                           |
| K5  | ok, total 1, checked 14:26                                                   | true · fresh · 1 · fresh           | `Google Keep · 1 note to pull`                                                                            |
| K6  | ok, total 0                                                                  | false · null · null · clear        | —                                                                                                         |
| K7  | ok, total 3, checked 25 h ago                                                | false · null · null · unknown      | —                                                                                                         |
| K8  | ok, total 3, invalidated by a pull, checked 14:02                            | true · stale · 3 · stale           | `Google Keep · 3 notes to pull, as of 14:02`                                                              |
| K9  | offline failure with a prior total 2, checked 14:02, since 14:05, next 14:45 | true · stale · 2 · stale           | `Google Keep · 2 notes to pull, as of 14:02` (lines contain `Offline since 14:05 · next try about 14:45`) |
| K10 | offline failure with a prior total 0                                         | false · null · null · unknown      | —                                                                                                         |
| K11 | verified, `auth` failure                                                     | true · signin · null · signin      | `Google Keep sign-in expired`                                                                             |
| K12 | rate_limited with a prior total 4, checked 30 h ago                          | false · null · null · unknown      | —                                                                                                         |
| K13 | locked with a prior total 2, checked 14:02                                   | true · stale · 2 · stale           | `Google Keep · 2 notes to pull, as of 14:02` (lines contain the two locked lines)                         |
| K14 | ok, total 3, `checked_at` 10 min in the future                               | false · null · null · unknown      | —                                                                                                         |

### Where the mark lives and how it looks

> [!decision] placement = title_row The mark sits at the far trailing end of the idle
> agenda's title row, after `WalkMarksView`, with an 8 pt gap. The walk marks are 4 pt
> apart, so the Keep mark reads as its own cluster. The resulting row reads
> `Today · Fri 28 Aug … 1 done · 30m s•16 w• b•3  [💡3]`. It shows whenever an idle
> title row shows, including while the agenda is loading, and never while a draft is
> being typed or while Settings › Agenda is off. The title row exists when only the Keep
> mark is present (the same `hasContent` rule as `walkMarks`).

> [!decision] placement = footer The mark sits at the leading edge of the persistent
> footer action row, vertically centered with the buttons. It stays visible in every
> panel state, including while typing and in the Go To and event-note modes. Every other
> point below (tones, help, accessibility, the store) is unchanged. The footer's
> existing minimum width must still fit, and the design renders add a narrow-width
> footer case.

Visual spec (the mark mirrors the footer pill so the same thing looks the same on both
surfaces):

- **fresh**: capsule about 15 pt tall, the same height as a walk-mark cell, with 5 pt
  leading and trailing padding and a 3 pt glyph-to-count gap. It uses SF Symbol
  `lightbulb.fill` (`.caption2`, semibold) and the count in `.caption.monospacedDigit()`
  semibold, both in Keep gold ink. The fill is the Keep gold at about 17% opacity (about
  22% in dark mode) and the stroke is a 1 pt hairline at about 30%.
- **stale**: `lightbulb` (outline) and the count in `.secondary` ink, transparent fill,
  and a dashed 1 pt stroke (`dash: [3, 2]`, the same as the off-clock chip) in the gold
  at about 45%. A last-known count reads quieter than a fresh one.
- **signin**: `lightbulb.slash` in `.secondary` with no count and the same dashed
  stroke.
- **Keep gold**: derived from the footer's `--bob-keep-ink`, which is oklch L 0.52
  (light) / 0.80 (dark), chroma ≤ 0.16, on Obsidian's yellow hue. Pin it as sRGB hex
  constants in a `KeepMarkTone` (light, dark, Increase Contrast). The count ink must
  reach at least 4.5:1 against the panel's thin material in both appearances. Increase
  Contrast raises the fill to about 28% and strokes with `Color.primary` at 35%, as the
  walk dots do. Do not bundle a Google logo asset. The bulb is Bob's shared Keep glyph
  (💡 in bob's human output, the lucide lightbulb in Obsidian, and the agenda's icon
  links).
- **Motion**: appearing and disappearing use the walk marks' transition (opacity plus
  scale 0.6 anchored top-trailing, 0.16 s ease-out). A count change uses
  `.contentTransition(.numericText(value:))`. Nothing pulses. Background checks never
  animate, which matches the footer's rule. Reduce Motion turns all of this off.
- **Help and accessibility**: on hover, help shows bob's `lines`, then `Checked HH:MM`
  (fresh only, from `keep.checked_at` in local time; absolute, so it never goes stale
  while shown), then `Run bob gkeep pull to bring them in` for fresh and stale. The mark
  itself is `accessibilityHidden`. The combined title row label appends bob's `label`
  after the walk-mark labels.
- **Read-only**: the mark is not a button. Keyboard focus never leaves the editor, so
  pulling and checking stay in the terminal or Obsidian. Clicking it does nothing in v1.
  A click action (for example a forced check or a pull preview) is a possible follow-up
  and is out of scope here.

### Refresh lane (`KeepStatusStore`)

- It is an independent `gkeep-status` process lane. It never shares a lane with or
  delays the agenda, walks, or capture lanes, and it is **non-cancelling**. A `-r` check
  that gets SIGTERMed mid-snapshot would spend a check and record nothing. Its timeout
  is **60 s**: bob's never-prompting token read (10 s) plus the 30 s snapshot deadline,
  with slack. The default 20 s would kill legitimate checks. One request is in flight at
  a time with at most one follow-up (`CaptureAgendaRefreshState`). Byte-identical output
  publishes nothing.
- **Presence-gated network checks**, matching the footer's rule that unattended checks
  wait for input. Only a panel show, a human gesture, sends `-r`. bob's gates
  (`check_interval` 30 m, 60 s floor, single flight, backoff, 48 per day) decide whether
  Keep is actually contacted, and a gated `-r` is a cheap cache read.
  - Launch, Recheck Bob, or a `bob` executable or directory change runs a cache-only
    `bob gkeep status -f json` (no `-r`), so the first show paints the last-known state
    at once.
  - Show runs `bob gkeep status -f json -r` when the policy allows. It is allowed when
    the store is dirty or has never read, or when the last read is at least 10 s old (10
    min while `unconfigured`). It is never allowed while the store is `unsupported`;
    only Recheck Bob clears that.
  - While visible, one timer fires at bob's `next_check_at` (clamped to at least 10 s
    from now) and sends `-r`. Hiding cancels it. Nothing runs while the panel is hidden.
  - Wake, unlock, and clock change only mark the store dirty. A day change also drops
    the cached indicator. No vault watcher is needed, because the Keep facts live in
    bob's host cache, not the vault.
- **Holds, never blanks.** The cached same-day indicator paints in the first frame
  (stale-while-revalidate). A failed refresh keeps the last good same-day indicator and
  reports the error in Settings. A snapshot from another local day is never painted.
- **Older bob.** If the report has no `keep.indicator`, or if `gkeep status` is unknown,
  the store goes `unsupported`: no mark and the Settings hint "Upgrade bob for the Keep
  mark". Nothing else changes.
- **Lane cost** (decisions:capture-keystrokes-have-latency-budgets): zero work per
  keystroke, and no keystroke lane is touched. It costs one `bob gkeep status` spawn per
  show, at most every 10 s, dispatched after the show transaction the way `walks` is, so
  the hotkey-to-panel budget (≤ 60 ms p95) is untouched. A gated `-r` costs one cache
  read plus one `gkeep_inbox.md` read.

### Settings

The Settings › Agenda diagnostics gain one transient line next to the walks line:

- `Keep mark refreshed 14:32 · Keep checked 14:03`
- `Loading Keep mark…`
- `Keep mark couldn't refresh: <error>`
- `Google Keep isn't set up on this host — run bob gkeep login` (unconfigured)
- `Keep mark hidden: <reason>` (unverified/unknown, for debuggability)
- `Upgrade bob for the Keep mark`

## Phases

### Phase `bob-indicator`: bob computes `keep.indicator` with conformance vectors

- **repo**: bob-cli

1. Add `src/native/gkeep/indicator.rs` (keep `status.rs` from growing). It is a pure
   `Indicator::build(configured, &KeepView facts, &Clock) -> IndicatorView` that
   implements the contract above: reasons, tones, counts, labels, lines, the 24 h
   recency window, and local `Clock::hhmm` times. Wire it into `View::build` and
   `unconfigured_view` as `keep.indicator` (serde field `indicator`). Human output is
   unchanged.
2. Add table-driven unit tests running K1–K14 verbatim with a fixed UTC `Clock`. Assert
   `show`, `tone`, `count`, `reason`, `label`, and the complete `lines` for K4, K8, K9,
   K11, and K13.
3. Add goldens under `tests/fixtures/gkeep_status/` (`fresh.json`, `stale-offline.json`,
   `signin.json`, `unverified.json`, `unconfigured.json`). They are complete status
   documents serialized by a unit test from seeded `CacheDoc`s and a fixed `Clock`; the
   test compares them byte-for-byte (regenerate with an env var, as other fixture tests
   do). The Mac phase copies these files.
4. Extend `tests/gkeep_status.rs` so the CLI's JSON carries `indicator` for the
   unconfigured, unverified, and fresh cache states.
5. Docs in `docs/gkeep.md` § States and the JSON document: add `indicator` to the
   example and field list, add a `### Keep indicator` subsection (the rule, the copy,
   and the fact that it is the one rule both the Obsidian footer and the Mac capture
   panel follow), and add `### Keep indicator conformance vectors` with the K1–K14
   table. Change "It exists for status bars (the Obsidian footer reads its Keep count)"
   so it also names the Mac capture panel. Run `just docs-check`.
6. Run `cargo fmt`, `cargo clippy`, and the gkeep test suites. Use commit type
   `feat(gkeep)`. The change is additive, so do not mark it `!`. Never touch the
   `Cargo.toml` version or `CHANGELOG.md`
   (decisions:bob-cli-releases-ride-a-daily-train).

### Phase `footer-vectors`: pin the Obsidian footer's Keep segment to K1–K14

- **repo**: bob-plugins (linked; open it with `/sase_repo`)

1. Add `scripts/test-ledger-tools-keep-indicator-vectors.cjs`, modeled on
   `scripts/test-ledger-tools-walk-attention-vectors.cjs`. For each of K1–K14, build the
   status report and call `keepInboxViewModel({status, now, tasksReady: false})`. Assert
   that `keep.visible === show`, that `keep.tone` matches `tone` (with `hidden` ↔
   `null`), that `keep.text === String(count)` (or `""` for signin), and that the first
   tooltip line equals bob's `lines[0]`. Register the test in `package.json`
   `test:unit`. Run it with a pinned `TZ`.
2. Fix the two copy defects the vectors expose in `292-keep-inbox-model.js`:
   - The singular `1 notes to pull` should read `1 note to pull`.
   - `keepInboxClockText` and `keepInboxFullDateText` format with `getUTC*`, so the
     footer's `as of` / `Offline since` / `next try about` times currently show UTC.
     Switch them to local time, matching bob's `Clock::hhmm`, and update the existing
     keep-inbox tests to pin `TZ`.
3. In `docs/bob-ledger-tools.md` § Keep inbox indicator, add one sentence saying that
   the Keep segment follows bob's Keep indicator rule and is pinned to the K1–K14
   vectors in bob-cli `docs/gkeep.md`.
4. Run `npm run build` (never hand-edit `main.js`), `npm test`, and
   `npm run docs:check`, and follow the repo's manifest-version convention for a runtime
   change. Then run `bob plugins sync` and follow `CLAUDE.md` if sync refuses.

### Phase `mac-core`: decode, client, policy, tone, and presentation (CaptureCore)

- **repo**: bob-mac-capture (linked; open it with `/sase_repo`)

1. Add `Sources/CaptureCore/KeepIndicatorModels.swift`. It decodes the status document
   (`schema_version == 1`, otherwise an error). It decodes `configured`, `keep.state`,
   `keep.checked_at`, `keep.next_check_at`, and `keep.indicator` with `decodeIfPresent`.
   The result is
   `KeepStatusSnapshot { localDay, configured, indicator: KeepIndicator?, checkedAt, nextCheckAt, reason }`.
   A missing `indicator` on a configured report means `unsupportedIndicator`. An
   `ok: false` document becomes a typed bob error. Tolerance rules: an unknown `tone`
   string, a `show` without a valid tone, or a negative count decodes as hidden. Unknown
   keys are ignored.
2. In `BobProcessClient`, add
   `keepStatus(refresh: Bool, previous: Data?) async throws -> KeepStatusFetch`
   (`.unchanged` or `.changed(snapshot, bytes)`). It runs
   `["gkeep", "status", "-f", "json"]` plus `-r` when refreshing, on lane
   `gkeep-status`, with `cancelsPreviousInLane: false` and `timeout: 60`. Exit 2 with a
   JSON error document decodes as a bob error. Unknown-subcommand stderr throws
   `BobClientError.unsupportedCommand("gkeep status")`. Model this on `walkAttention`.
3. Add `KeepStatusRefreshPolicy` (pure):
   `shouldRefreshOnShow(dirty:lastRead:now: configured:)` (10 s, or 600 s while
   unconfigured) and `visibleCheckDelay(nextCheckAt: now:)` (at least 10 s, or `nil`
   when there is no `next_check_at`).
4. Add `KeepMarkTone` with light, dark, and Increase Contrast sRGB hexes for the ink,
   fill opacity, and stroke opacity, following the visual spec.
5. Presentation: add `CaptureAgendaKeepMark { tone, count, label, help }`, built from a
   same-day snapshot (help = `lines` + `Checked HH:MM` for fresh + the pull hint). Under
   `placement = title_row`, thread `keepMark` through `CaptureAgendaPresentation` the
   way `walkMarks` is threaded (title-row `hasContent`, fit-planner passthrough, and the
   accessibility label appended after the walk labels). Under `placement = footer`,
   expose it as a footer presentation value instead.
6. Tests in `Tests/CaptureCoreTests`:
   - decoding: copy the bob-cli goldens into `Tests/Fixtures/keep-status-*.json`, plus
     an older-bob document without `indicator` and an error document;
   - the client: arguments, lane, timeout, and unsupported detection;
   - the policy;
   - presentation: present and absent, the date guard, accessibility order, and help
     lines;
   - tone: a contrast of at least 4.5:1, like `WalkAttentionToneTests`.
7. Run `just portable-check` (on athena if `swift` is missing) and
   `Scripts/macos-ci-check`. After pushing, watch the exact-SHA macOS run to green with
   `/sase_monitor`. Never land Swift that has not been compiled.

### Phase `mac-mark`: the store, the mark, Settings, and docs (BobMacCapture)

- **repo**: bob-mac-capture (linked; open it with `/sase_repo`)

1. Add `Sources/BobMacCapture/KeepStatusStore.swift`, a `@MainActor ObservableObject`
   modeled on `WalkAttentionStore`, that implements the refresh-lane section exactly:
   launch and Recheck use a cache-only read, show uses `-r` when the policy allows, a
   visible `next_check_at` timer fires, hide cancels, wake, unlock, and clock changes
   only mark dirty, a day change drops the indicator, failures hold the last good
   same-day snapshot, and an older bob goes `unsupported`. Add a `diagnosticLine()` with
   the Settings copy above.
2. Wire it in `AppDelegate`: create the store, set `processClient`, refresh on launch,
   `reset()` on Recheck Bob and executable changes, and bind the Settings diagnostic.
   Wire it in `CapturePanelModel`: subscribe, forward `panelVisibilityDidChange`, and
   feed the snapshot into the agenda presentation build (or into the footer under
   `placement = footer`).
3. View: add a `KeepMarkView` in `CaptureAgendaView.swift` after `WalkMarksView` in
   `titleView` (or in the footer row under `placement = footer`), implementing the
   visual spec (`fixedSize`, `layoutPriority(1)`, `help`, `accessibilityHidden`, the
   transitions, and the numeric content transition).
4. Design renders: extend `CaptureAgendaDesignTests` (or the footer design test) with
   Keep-mark cases. The cases are fresh, stale, and signin; with and without walk marks;
   light and dark; and 760 pt and a narrow width. Check that the title text truncates
   first and that nothing overlaps. Keep the render artifacts for review. If the default
   agenda render changes, refresh `docs/images/capture-agenda*.png` through
   `Scripts/docs-media.sh` with provenance.
5. Store tests in `Tests/BobMacCaptureTests/KeepStatusStoreTests.swift`:
   - show gating (the 10 s and 10 min floors, dirty, unsupported);
   - no spawn while hidden;
   - the timer is armed while visible and cancelled on hide;
   - hold on failure;
   - day rollover;
   - the Recheck reset;
   - the non-cancelling, 60 s lane. Async tests must never await an untimed
     continuation.
6. Docs:
   - `docs/idle-agenda.md`: a new `## Keep mark` section after Walk attention covering
     what it means, the tones, help, refresh, the older-bob behavior, and the fact that
     it shows in the same cases as the Obsidian footer because both follow bob's
     `keep.indicator`;
   - `docs/protocol.md`: add `gkeep status -f json` (`keep.indicator`) to the optional
     commands and fields lists, plus a degradation-table row "No Keep mark, nothing else
     changes | Upgrade `bob`";
   - `docs/settings.md`: the diagnostics row;
   - run `just docs-check`.
7. Compile on the Mac when it is reachable (scratch copy, `bundle.sh`, and
   `just typecheck-tests`, following `AGENTS.md`). Then run `Scripts/macos-ci-check`
   before landing and watch the exact-SHA macOS run to green with `/sase_monitor`. If
   the Mac is offline, say that the macOS targets are unverified.

> [!decision] decision_record After the mark lands, use `/sase_memory_write` to add
> `sase/memory/decisions/keep-mark-reads-bobs-indicator.md` to bob-cli: accepted,
> applies to bob-cli `bob gkeep status`, bob-ledger-tools, and Bob Mac Capture. The
> claim is that bob's `keep.indicator` owns the Keep visibility rule, both surfaces are
> pinned to K1–K14, and the Mac mark is read-only, presence-gated, and lives where
> `placement` chose. The record lists the rejected alternatives above, cites evidence
> (this plan, the commits, and the docs), and links
> decisions:idle-capture-mirrors-walk-attention and
> decisions:mac-capture-is-a-thin-client. Then run `sase memory init`.

> [!decision] decision_record = no Make no memory change. If no human reviewed this
> decision, leave a `PROPOSED FOLLOW-UP:` note on this phase bead suggesting the record;
> if a reviewer turned it off, file nothing.

## Governing decisions

- decisions:mac-capture-is-a-thin-client: bob owns the rule, and the Mac decodes it
  additively and renders it.
- decisions:idle-capture-mirrors-walk-attention: the title-row attention strip, the
  independent lane, the same-day guard, holding on failure, and the older-bob hint.
- decisions:hidden-walk-marks-refresh-on-show: nothing runs while hidden, and the next
  show refreshes.
- decisions:capture-keystrokes-have-latency-budgets: the lane cost stated above, with no
  keystroke lane touched.
- decisions:bob-cli-releases-ride-a-daily-train: no version or changelog edits, and an
  additive `feat`.

## Out of scope

- The footer's inbox-tray count in the panel.
- Any click action on the Mac mark.
- Pulling from the Mac app.
- Moving the Obsidian footer's runtime onto `keep.indicator`.
- The Refs panel.
