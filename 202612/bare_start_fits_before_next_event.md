---
tier: epic
title: A start you did not size fits before the next event
goal: 'A bare `=` (any Pomodoro start whose length was not typed) ends at the next
  open Event Task instead of running into it, and every client says so with a calm
  notice naming the cut and the `=5` escape, across bob-cli, Bob Mac Capture, and
  Obsidian `se<X>` + Tab.

  '
phases:
- id: cli-default-fit
  title: Default-fit rule, JSON contract, vectors, and docs in bob-cli
  depends_on: []
  size: medium
  description: 'cli-default-fit: implement the default-fit rule at every start site,
    add pomodoro_start.default_fit and the pomodoro_fits_before_event warning and
    human line, extend the shared meet_event_run vectors, retarget existing tests
    to counted lengths, and update capture docs and CLI help.'
- id: mac-fit-banner
  title: Calm fit banner and deduplicated warnings in Bob Mac Capture
  depends_on:
  - cli-default-fit
  size: medium
  description: 'mac-fit-banner: decode default_fit, present it as a teal arrow.right.to.line
    banner with a Full 25m chip, extend status and notification copy, and stop the
    start card from printing warnings twice or under their own banners.'
- id: obsidian-se-fit
  title: Mirror the default fit in Obsidian se<X> + Tab
  depends_on:
  - cli-default-fit
  size: medium
  description: 'obsidian-se-fit: copy the new shared vectors, fit empty-length se
    triggers before the next event with a pomodoro_fits_before_event Notice, keep
    the lineup clock on the fitted span, and update the ledger-tools docs.'
decisions:
  record_decision:
    ask: Should the bob-cli phase add a decisions-web record for the default-fit rule?
    memory:
    - decisions:bare-start-fits-before-next-event
    default: false
    answer: true
proposed_by: bbugyi200.athena.1ii
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-01 09:55:52
status: done
bead_id: bob-cli-sm
---

- **PROMPT:** [prompts/202612/bare_start_fits_before_next_event.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/bare_start_fits_before_next_event.md)
- **BEAD:** [bob-cli-sm](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-sm/README.md)

# A start you did not size fits before the next event

## Goal

Today a bare `=` always writes 25 minutes and, when that runs into a meeting, only warns
(`⚠ FIX 0910-0935 runs 5m into Swings! (0930-0945) · =fix4 ends at 0930`), so Bryan has
to retype the fit draft every time. After this epic, a start whose **length you did not
type** ends at the next event instead, and tells you so in a calm notice that names the
cut and the one-token escape:

```text
⇥ FIX 0910-0930 fits before Swings! (0930-0945) · 20m, not 25m · =fix5 for the full 25m
```

Source: the `^time-before-next-meet` task in the vault's `bob.md` (screenshot shows the
Mac start card with the orange run-past banner plus the same warning printed twice
underneath).

Governing decisions: `decisions:mac-capture-is-a-thin-client` (bob-cli owns the rule and
wording facts; the Mac app decodes and presents),
`decisions:event-buffers-widen-the-span` (fits end at the _occupied_ start, exactly like
today's fit drafts), and `decisions:bob-cli-releases-ride-a-daily-train` (no version or
CHANGELOG edits; the bob-cli commit is a contract change, see Phase cli-default-fit).

## The rule (one sentence, three guarantees)

> When a start-family write computes **fresh timing whose length was not typed**, and
> its default 25 minutes would run into an open Event Task, Bob writes exactly the fit
> draft instead and reports it.

1. **Intuitive** — the escape hatch is the thing you already know: type a length. `=`
   fits; `=5` runs 25 minutes and warns as today. Mnemonic for docs: _"Type a length to
   keep it."_
2. **Reliable** — the fitted write is byte-identical to typing the fit draft today's
   warning would have offered (`=4`, `=fix4`, `=4-2`, `=1+1`). There is one predicate
   (`event_span_conflicts`), one target rule (`fit_target`), and one spelling helper
   (`start_fit_token`) — no second implementation of conflict math.
3. **Beautiful** — the hazard (orange ⚠) is replaced by an informational notice (⇥ /
   teal `arrow.right.to.line` in Mac) that says what changed (`20m, not 25m`), why
   (`fits before Swings!`), and how to undo it (`=fix5 for the full 25m`). Nothing else
   on screen changes shape.

### Which starts qualify

"Length not typed" means the `se<X>` duration digits are absent — the `[0-9]*` prefix of
`<X>` is empty. Decide it from the spec (add a small
`PomodoroStartSpec::length_is_default()` helper that checks `raw` has no leading ASCII
digit; do **not** add a serialized field — `capture-parse` JSON stays byte-identical).

| Fits (length not typed)                                                                  | Never fits                                                                                                                                        |
| ---------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| `=`, `=-`, `=+`, `=-2`, `=+2`, `=~2`                                                     | Any counted length: `=5`, `=3`, `=0`, `=2-1`, `=fix5`, `=5#deep-work`                                                                             |
| Named: `=fix`, `=#deep-work`, `=fix+2`, `=-2fix` (open match, again, or created)         | MEET sessions (`=meet`, an unnamed `=` that joins a meeting in progress, a created MEET) — they follow the event run or keep 25m exactly as today |
| Restart of the running session: `=`, `=-2`                                               | Kept-ledger swap (`=bugs` while another session runs: `override.ledger == "kept"`) — no fresh timing                                              |
| Fresh-timing swap: `=+bugs`, `=-2bugs`                                                   | `x=` past records (own fill rules), `+N`/`-N`/`++N`/`--N` operators                                                                               |
| Link and task starts: `@route:id=`, `^route:id=`, `^route:id#name=`, `Text @route:id=-2` |                                                                                                                                                   |
| The `=` of an `x =` chain                                                                |                                                                                                                                                   |

### How the fit is computed

1. `S` and `E₀ = S + 25` come from the existing start math
   (`compute_pomodoro_start_range` / `start_block_minute`:
   `S = ceil5(now − 5·earlier + 5·later)`).
2. Candidates are the same events today's warning considers: open Event Tasks on today's
   note, minus the started session's own lineup, through
   `event_span_conflicts(S, E₀, old = None, …)`. **The previous span is ignored**: a
   bare restart fits even if the old span already crossed the event (the "only new"
   filter exists to avoid re-warning, not to bless a new default length).
3. Take the earliest conflict (existing ordering). Its target is
   `fit_target(FitKind::Start, …)`: the meeting start for unbuffered events, the
   buffered start for buffered ones, and **none** when `S` is not before that start
   (inside a lead-in or lead-out).
4. `n = floor((target − S) / 5)`. If a target exists and `n ≥ 1`, write `n` units
   (`[S, S + 5n)`), keeping `earlier`/`later` exactly as typed. Otherwise keep 25
   minutes and today's `pomodoro_runs_past_event` warning path unchanged.
5. The fitted span cannot cross any later candidate (they sort at or after the target),
   so a fitted start never also raises `pomodoro_runs_past_event`.
   `pomodoro_starts_during_event` is independent and can still fire (S inside meeting A,
   fit before meeting B).
6. The clock key follows the existing counted-links rule unchanged: `[t:: 20m]` or
   `[off:: 20m]`.

Implementation shape (bob-cli): compute the fit **before** the start rewrite, once the
target entry is known, and re-run `compute_pomodoro_start_range(now, &fitted_spec)`
where `fitted_spec` is the typed spec with only `duration_units = n` (keep `raw` as
typed). Every downstream step — MEET rule, clock stamping,
`attach_start_event_conflict`, link endpoint `time_range`, `pomodoro_blocks` — then sees
the fitted span with no special cases, which is what makes guarantee 2 true by
construction. Put the helper beside the conflict code
(`src/native/capture/event_conflict.rs`, or a new sibling `default_fit.rs` if that file
would pass ~1200 lines) and call it from the five start sites in
`src/native/capture/pomodoro_start.rs` (`plan_pomodoro_start`,
`plan_pomodoro_start_item`, `plan_override_restart_item`, `plan_override_swap_item`
fresh-timing path only, `plan_named_pomodoro_start_item`) and the four in
`src/native/capture/pomodoro_link.rs`. The lineup exclusion works on the pre-move entry
index (`list_queued_links` reads direct children, which move with the entry); a created
entry has an empty lineup.

### Worked examples

Standup `**1200-1230**`, Lunch `**1200-1300** [buffer:: -30m +15m]` (on a separate day),
`- [ ] () — BOB` placeholder:

| Draft and clock                         | Writes                              | Notice                                                                                             |
| --------------------------------------- | ----------------------------------- | -------------------------------------------------------------------------------------------------- |
| `=` @ 11:50                             | `(**1150-1200** [t:: 10m]) — BOB`   | `⇥ BOB 1150-1200 fits before Standup (1200-1230) · 10m, not 25m · =5 for the full 25m`             |
| `=5` @ 11:50                            | `(**1150-1215** [t:: 25m])`         | unchanged: `⚠ BOB 1150-1215 runs 15m into Standup (1200-1230) · =2 ends at 1200`                   |
| `=+` @ 11:50                            | `(**1155-1200** [t:: 5m])`          | `… 5m, not 25m · =5+1 for the full 25m`                                                            |
| `=-2` @ 11:52                           | `(**1145-1200** [t:: 15m])`         | `… 15m, not 25m · =5-2 for the full 25m`                                                           |
| `=fix` @ 11:50 (no FIX open)            | created `FIX 1150-1200`             | `⇥ FIX 1150-1200 fits before Standup (1200-1230) · 10m, not 25m · =fix5 for the full 25m`          |
| `=` @ 11:30                             | `1130-1155` (25m fits)              | none                                                                                               |
| `=` @ 11:57 (`S` = 1200)                | `1200-1225`                         | unchanged run-past warning, no fit                                                                 |
| Lunch day, `=` @ 11:10                  | `(**1110-1130** [t:: 20m])`         | `⇥ BOB 1110-1130 fits before Lunch's −30m buffer (1200-1300) · 20m, not 25m · =5 for the full 25m` |
| Lunch day, `=` @ 11:40 (inside lead-in) | `1140-1205`                         | unchanged run-past warning, no fit                                                                 |
| `=`, blank line, `+2` @ 11:50           | start `1150-1200`, then `1150-1210` | fit notice on the start; the explicit `+2` warns `runs 10m into Standup` (no positive fit)         |

### Contract (bob-cli JSON and text)

`pomodoro_start.default_fit` — additive, omitted when no fit happened, so every
non-fitting payload stays byte-identical:

```json
"default_fit": {
  "default_minutes": 25,
  "minutes": 10,
  "full": "=5",
  "event": {"title": "Standup", "time_range": "1200-1230", "line": 2,
            "off_clock": false}
}
```

- `event` has the `event_in_progress.event` shape (title, meeting `time_range`, 1-based
  `line`, `off_clock`, optional `buffer` object `EventBufferJson`); it carries no
  deprecated `untracked` key.
- `full` is the token that runs the full default length, spelled by the same
  `start_fit_token` helper as `event_conflict.fit` (count 5 plus the typed offset sign
  and name): `=5`, `=5-2`, `=5+1`, `=fix5`, `=5#deep-work`. One spelling rule for both
  drafts.
- `minutes` equals `pomodoro_start.duration_minutes`; `end` is already
  `pomodoro_start.end`. Clients never compute clocks.
- `event_conflict` is absent on a fitted start (nothing conflicts).

Structured warning in `warnings[]`, code **`pomodoro_fits_before_event`**, harvested
next to `warning_from_item` / `in_progress_warning_from_item` in
`src/native/capture/plan.rs` (both item loops):

- `⇥ {name} {S}-{E} fits before {target} · {m}m, not 25m · {full} for the full 25m`
- `{target}` is `Title (HHMM-HHMM)` for unbuffered events,
  `Title's −30m buffer (HHMM-HHMM)` when the event has a lead-in (the fit ends at the
  buffered start), and `event_with_buffer_label` otherwise (`Lunch (1200-1300 +15m)`).
  Reuse `EventBufferJson::part_label` and `event_with_buffer_label`; name falls back to
  `session` like the other event messages. `⇥` (U+21E5) is single-width and never
  emoji-presented.

Human output (`src/native/capture/start_output.rs`): print the same line in the start
block, directly under the session line where the run-past line prints today, styled
`styler.cyan` (calm) instead of yellow. The generic `bob capture: warning:` stderr echo
follows the existing pattern for structured warnings; the start block must not print it
twice.

## Phases

### Phase cli-default-fit — the rule, contract, vectors, and docs in bob-cli

- id: `cli-default-fit`
- size: medium
- repo: bob-cli
- depends on: none

Work:

1. Implement the rule and `default_fit` exactly as specified above; add `DefaultFitJson`
   to `PomodoroStartSummary` (`src/native/capture/batch.rs`) with `skip_serializing_if`.
2. Message builder + structured warning + harvest + human line as above. Unit-test the
   message for unbuffered, lead-in-buffered, after-buffer-only, unnamed (`session`), and
   named spellings in `event_conflict.rs`'s test module style.
3. Shared vectors `tests/fixtures/meet_event_run/vectors.json` (the Rust/Obsidian
   contract):
   - Change `signed-later-fit-draft-keeps-plus` to token `=5+` (still `0755-0820`,
     `expected_fit` `=1+1`): a counted length keeps pinning the run-past fit draft.
   - Add cases (ids are suggestions): `default-fits-before-the-next-event` (`=` @ 11:50
     → `1150-1200`, 10m), `counted-length-runs-into-the-event` (`=5` @ 11:50,
     `pomodoro_runs_past_event`, fit `=2`), `signed-later-default-fits-before-the-event`
     (`=+` @ 07:50 → `0755-0800`), `earlier-offset-default-fits` (`=-2` @ 11:52 →
     `1145-1200`), `named-default-fits` (`=bob` on the BOB placeholder),
     `default-fits-before-a-lead-in` (buffered lunch, `=` @ 11:10 → `1110-1130`),
     `default-inside-a-lead-in-keeps-its-length` (`=` @ 11:40 → `1140-1205`, run-past
     warning), and `default-fit-keeps-the-off-clock-key` (BOB linked to an `#untracked`
     lunch 1200-1300, an unlinked 1120-1130 event, `=` @ 11:02 →
     `(**1105-1120** [off:: 15m])`).
   - New optional field `expected_default_fit_minutes` (number); fit cases set
     `expected_warning: "pomodoro_fits_before_event"`. Extend
     `tests/cli/capture/meet_event_run.rs` to assert `default_fit.minutes` when the
     field is present and `default_fit` absence otherwise.
   - Update `tests/fixtures/meet_event_run/README.md`: document the new field and move
     the pin to "the bob-cli commit that adds the default-fit cases".
4. CLI tests (`tests/cli/capture/event_start_warnings.rs`, plus a new
   `tests/cli/capture/default_fit.rs` if clearer): existing tests that use a bare
   `=`/`=+`/`=bob`/`@…=` to pin run-past behavior switch to counted lengths (`=5`,
   `=5+`, `=bob5`, `@sase:work-item=5`) so they keep pinning what they named. New
   coverage:
   - byte-identity: for each fitting case, the bare token and its fit draft (`=2`,
     `=bob2`, `=3-2`, `=1+1`) leave identical day files;
   - restart: bare `=` fits even when the running span already crossed the event; `=5`
     restart keeps today's no-rewarn behavior;
   - kept-ledger swap never fits; fresh-timing swap fits;
   - link start `Work @sase:work-item=` fits (`full` `=5`); `@sase:work-item=5` warns as
     today;
   - `x =` chain fits; `=` + `+2` chain matches the worked example;
   - MEET exempt (event run and created MEET unchanged);
   - several upcoming events: fits before the earliest, nothing else reported;
   - mid-meeting start plus a later event: `event_in_progress` and `default_fit`
     together;
   - `--dry-run` reports the same object and writes nothing;
   - human output contains the `⇥` line exactly once on stdout.
5. Docs (read `sase memory read docs.md` first; behavior change → contract/reference
   plus guide steps made incorrect):
   - `docs/capture.md`: new subsection "A start you did not size fits before the next
     event" (next to "Running into an event") with the rule, qualifying table, worked
     examples, JSON, warning, human line, and the Obsidian `se` mirror; update the
     lifecycle table row for `=` ("`=` is 25 minutes, or ends at the next event when 25
     would run into it"), the Recognition paragraph's "`=` is 25 minutes", the "Grammar
     at a glance" `=<X>` row ("empty is 25 minutes"), and the "Running into an event"
     intro (counted lengths warn; uncounted lengths warn only when no fit exists).
   - `docs/getting-started.md` ("bare `=` means 25 minutes") and
     `docs/reference/capture-syntax.md` (the `=`/`=-2`/`=+2` sentence).
   - CLI help strings that say "empty is 25 minutes" / "empty duration means 25 minutes"
     (source of `docs/reference/cli/capture.md`); then `just docs-gen` and
     `just docs-check`.
6. Gates: `just check` (or the repo's full fmt/clippy/test recipe) green. Commit as
   `feat(capture)!: fit a bare = start before the next event` — the documented `=`
   default changes and `event_conflict` disappears for starts that now fit, so it is a
   CLI/JSON contract change per `decisions:bob-cli-releases-ride-a-daily-train`. Never
   edit `Cargo.toml` versions or `CHANGELOG.md`.

> [!decision] record_decision Memory record: add the decisions-web strand
> `decisions:bare-start-fits-before-next-event` through `/sase_memory_write` (applies to
> bob-cli, bob-plugins, Bob Mac Capture; claim = the rule sentence above; rejected
> alternatives: warning-only with a fit draft (today; forces a retype every time),
> fitting counted lengths too (overrides an explicit choice), fitting to the meeting
> start inside a lead-in (contradicts `decisions:event-buffers-widen-the-span`), a
> minimum-length floor (hides a real 5-minute gap); cost: a bare restart cuts a span the
> user had already let cross a meeting, and 5-minute sessions can appear; reopens when a
> fit should consider the old span or a configured default length lands; evidence: this
> plan and `docs/capture.md`), then run `sase memory init`.

Out of scope (record a `PROPOSED FOLLOW-UP:` note on the phase bead if still true after
the work): named link starts spell `fit`/`full` as a whole-item token (`=fix2`) rather
than the `=<X>` suffix the link token needs; this phase keeps one spelling rule for both
drafts.

### Phase mac-fit-banner — present the fit calmly in Bob Mac Capture

- id: `mac-fit-banner`
- size: medium
- repo: bob-mac-capture (open with `/sase_repo`; read its `AGENTS.md`)
- depends on: `cli-default-fit`

Work (presentation only — no clock math, no token composition beyond Bob's fields, per
`decisions:mac-capture-is-a-thin-client`):

1. Decode `pomodoro_start.default_fit` with `decodeIfPresent` in
   `Sources/CaptureCore/CaptureModels.swift` (`PomodoroStartSummary`) so an older `bob`
   still decodes.
2. Add `CaptureDefaultFitPresentation` in
   `Sources/CaptureCore/CapturePomodoroStartPresentation.swift`, beside
   `CaptureEventConflictPresentation`:
   - `headline`: `FIX fits before Swings!`, or `BOB fits before Lunch's −30m buffer`
     when `event.buffer.before_minutes
     > 0`(reuse the existing`partLabel`).
   - `detail`: `20m, not 25m · Swings! 09:30–09:45` (en dash clock range via the
     existing `eventClockRange`; a buffered event appends its buffer label,
     `Lunch 12:00–13:00 −30m`).
   - `fullLabel` `Full 25m` and `fullToken` = Bob's `full`.
   - `accessibilityText`:
     `FIX fits before Swings! at 9:30, 20 minutes instead of 25. Type =fix5 for the full 25 minutes.`
   - Expose it as `start.defaultFit`; append ` · fits before Swings!` to `statusText`
     (footer: `Would start FIX 0910-0930 (20m) at line 39 · fits before Swings!`) and to
     `notificationBody` (`09:10–09:30 (20m) · fits before Swings! · Nothing queued`),
     and add the accessibility sentence to `accessibilitySummary`.
3. View (`Sources/BobMacCapture/CapturePanelView.swift`, start card, at the slot where
   the `eventConflict` banner renders — the two never describe the same event): a **calm
   banner** with the exact geometry of `eventWarningBanner` (8pt padding, 8pt continuous
   corner radius, 0.12 fill, 0.4 stroke) tinted `Color.teal`, leading SF Symbol
   `arrow.right.to.line` (the CLI's ⇥), semibold headline, caption secondary detail, and
   a chip row `Full 25m` + monospaced semibold token chip in teal (mirroring the orange
   `Fit draft` chip). Tint the duration in the right-aligned session text (`(20m)`) teal
   so the eye ties the cut to its reason. Restart and swap cards get the same banner.
4. Fix the doubled warning lines (visible in the task screenshot): the start card
   concatenates `CaptureRelationCancelPresentation.startCardWarningRows` and
   `CaptureRelationCompletePresentation.startCardWarningRows`, and each returns _every_
   non-theme warning, so every generic warning prints twice. Build the start card's rows
   in one pass (cancel and complete styling both applied, each warning at most once),
   and skip a warning whose dedicated banner on this card already shows it:
   `pomodoro_fits_before_event` (when `defaultFit` renders), `pomodoro_runs_past_event`
   (when `eventConflict` renders), `pomodoro_starts_during_event`,
   `pomodoro_clock_mixed`, and `pomodoro_event_run_later` (when their banners render).
   Warnings from other items of a multi-item draft still list.
5. Tests in `Tests/` for decoding (with and without `default_fit`), presentation copy
   (unbuffered, lead-in buffered, named, restart), status and notification strings, and
   the one-pass/skip warning rows.
6. Docs: the start-card section of `docs/capture-panel.md` (mounted as
   `docs/reference/mac-capture/capture-panel.md` in bob-cli's site) describes the fit
   banner and its `Full 25m` chip; run `just docs-check`.
7. Gates per `AGENTS.md`: `just portable-check`; compile a scratch copy on the mac
   (`bundle.sh`, `just typecheck-tests`) or state that macOS targets are unverified; run
   `Scripts/macos-ci-check`, and after the push watch the exact-SHA macOS CI run to
   green with `/sase_monitor`.

### Phase obsidian-se-fit — mirror the fit in Obsidian `se<X>` + Tab

- id: `obsidian-se-fit`
- size: medium
- repo: bob-plugins (open with `/sase_repo`; read its `AGENTS.md`/`CLAUDE.md`)
- depends on: `cli-default-fit`

`docs/bob-ledger-tools.md` promises `se<X>` + Tab mirrors `bob capture`'s `=<X>`, pinned
by the shared `meet_event_run` vectors, so the rule must land here too.

1. Copy `tests/fixtures/meet_event_run/vectors.json` from the bob-cli commit of phase
   `cli-default-fit` to
   `plugins/bob-ledger-tools/scripts/fixtures/meet_event_run/vectors.json` (and its
   README note).
2. In `applyEventRunToExpansion` (`plugins/bob-ledger-tools/src/035-meet-event-run.js`),
   non-MEET branch: when the trigger's duration digits are absent (expose whether the
   duration was typed from `parseTrigger` if it does not already), compute crossings
   with `old = null`, take `eventRunFitTarget(first, "start")`, and when
   `n = floor((target − S)/5) ≥ 1` rewrite the expansion to `n` units, push
   `{code: "pomodoro_fits_before_event", message: "⇥ BOB 1150-1200 fits before Standup (1200-1230) · 10m, not 25m · se5 for the full 25m"}`
   (same target wording as `eventRunConflictTarget`/the Rust message, `se` spelling of
   `full` like the existing `se2` fit drafts), and skip the run-past notice for that
   start. The lineup clock rewrite below must use the fitted span (it currently formats
   from `base.startMinutes`/`base.endMinutes`). Counted triggers keep today's behavior.
   `035-meet-event-run.js` is ~830 lines and fragments are capped at 1000: put the new
   helpers in a new fragment registered in `src/fragments.json` after it.
3. `scripts/test-ledger-tools-meet-event-run.cjs`: assert `expected_default_fit_minutes`
   (written span minutes) when present; the existing `expected_warning` / empty-codes
   assertions cover the notice code. Add focused unit tests for the notice text
   (unbuffered, lead-in, restart-from-running-range).
4. Docs: update "Calendar-aware starts" in `docs/bob-ledger-tools.md` (one short
   paragraph: empty-length `se` fits before the next event; `se5` keeps 25 minutes). Run
   `npm run build`, `npm test`, `npm run docs:check`, then `bob plugins sync` (follow
   `CLAUDE.md` if sync refuses an overwrite).

## Verification (epic done when)

- `bob capture --dry-run -f json '='` against a day with Standup 1200-1230 at
  `BOB_NOW=… 11:50` reports `1150-1200`, `default_fit.minutes = 10`, `full = "=5"`, one
  `pomodoro_fits_before_event` warning, and no `event_conflict`; `'=5'` reports today's
  run-past warning unchanged.
- bob-cli and bob-plugins both pass the same `meet_event_run` vectors.
- The Mac start card for the task's scenario shows one teal banner
  (`FIX fits before Swings!` / `20m, not 25m · Swings! 09:30–09:45` / `Full 25m =fix5`),
  the session line `0910–0930 (20m)`, and no duplicated orange lines; macOS CI is green
  on the pushed SHA.
