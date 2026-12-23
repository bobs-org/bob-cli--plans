---
tier: epic
title: Light the Today walk when TODAY is red
goal: Obsidian and idle Mac Capture flag an over-limit Today plan, show the link excess
  and clear at the cap without changing navigation.
phases:
- id: report
  title: Make Bob report Today link excess
  size: medium
  depends_on: []
  description: 'report: Share the saved TODAY budget projection across the walk report
    and idle agenda. Pin the additive contract, parity vectors, fixtures, help and
    docs in bob-cli.'
- id: selector
  title: Light the Obsidian t selector from the live TODAY budget
  size: medium
  depends_on:
  - report
  description: 'selector: Implement walkMode v9 and the cached red-only Today push
    in bob-plugins. Prove refresh, accessibility and light/dark selector layout, update
    plugin docs, build, verify and sync.'
- id: capture
  title: Show the excess beside t in the Mac idle agenda
  size: medium
  depends_on:
  - report
  description: 'capture: Render Bob''s saved Today mark in selector order in bob-mac-capture.
    Prove badge and mark change together, preserve other refreshes, update docs and
    pass macOS checks.'
- id: reference
  title: Verify parity and publish the approved terminology
  size: small
  depends_on:
  - selector
  - capture
  description: 'reference: Reconcile the final cross-client examples in bob-cli docs,
    verify fixtures and behavior against both landed clients, apply accepted memory
    decisions and regenerate the site.'
decisions:
  walk_glossary:
    ask: Update Today Walk and Walker Footer to explain the new red selector signal?
    memory:
    - glossary:today-walk
    - glossary:walker-footer
    default: true
    corrects: '`t` and `n` carry no selector attention'
    answer: true
  today_record:
    ask: Record the Today rule and mark the previous three-mark rule partly superseded?
    memory:
    - decisions:idle-capture-mirrors-walk-attention
    - decisions:today-walk-follows-the-badge
    default: true
    corrects: monospaced `s`, `w`, and `b` marks in that order, each with the report's
      tier hue dot.
    answer: true
proposed_by: bbugyi200.athena.bob-cli-129
proposed_with: codex/gpt-6.3-astra
parent_bead: bob-cli-129
decided_by: reviewer
decided_via: tui
create_time: 2026-12-21 21:58:27
status: done
bead_id: bob-cli-129.1
---

- **PROMPT:** [prompts/202612/today_walk_attention.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/today_walk_attention.md)
- **BEAD:** [bob-cli-129.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-129/bob-cli-129.1.md)

# Light the Today walk when TODAY is red

**bob-cli-129** · Bryan wants to spot an overfilled day from either walk indicator. At
**TODAY 12/10**, two counted links need to come off today's plan to reach the limit.
Show that **2** beside `t` in Capture and explain it in the Obsidian selector. At
**10/10** the badge is magenta and the signal disappears. Selecting `t` keeps the
warning visible without changing what the next bracket press does.

| Today's saved link meter     | Obsidian, another walk or none selected | Obsidian, `t` selected | Idle Capture with `s` and `b` also lit |
| ---------------------------- | --------------------------------------- | ---------------------- | -------------------------------------- |
| Missing, 0/10, 9/10 or 10/10 | ordinary `t`                            | ordinary selected `t`  | `s●4  b●1`                             |
| 11/10                        | red dot on `t`                          | readable red `t`       | `s●4  t●1  b●1`                        |
| 12/10                        | red dot on `t`                          | readable red `t`       | `s●4  t●2  b●1`                        |

Use the existing `over` treatment shared with `w`. A dot sits on the upper corner of the
letter. In Obsidian the selected letter takes the ink instead of the dot, retaining its
selection shape. Keep `[[ s t w n b ]]` fixed-width. The exact shared hover and spoken
label is `Today: 12/10 links · 2 over limit`. Obsidian adds ` — click to show` only off
`t`. The active footer already has a `12/10 links` meter. Preserve session hues,
positions and the walk's navigation. Use Capture's existing small monospaced letter and
aligned digits, with no empty slot or new control. A second red `w` is independent and
can sit alongside `t`.

## The fact both surfaces need

At inspection, bob-cli `6ba5590d` reports only `s/w/b`, the plugin's `walkMode` v8
rejects `setAttention("t", …)`, and Capture ignores unfamiliar families. The Today walk
itself has landed. Preserve its queue, origins, repeats, anchors, clicks and read-only
behavior. No new hotkey, notification, setting, task state, background job or change to
`n`. Only the current day's actual plan counts. Historical notes, proposed draft
changes, pull-in previews and the snooze forecast cannot light it.

Use the same available `links` meter that paints TODAY. For a real Pomodoros section,
nonnegative integer count and positive integer cap, use `excess = max(0, count - cap)`.
Light exactly when excess is positive. The plan budget counts distinct on-clock link
pairs in open, nonexempt entries. It can include unresolved and prose links, and it can
exclude walkable off-clock tasks. The queue length, Today task count, session count,
overall plan warnings and lane pressure would all give wrong answers. Keep the existing
cap, deduplication, clock rules and fallback behavior of each badge.

Two timing details matter. Ledger tools already caches `budgetSummary` even when no
Today walk is selected. Use it without a cursor-time queue build. On Mac, the agenda and
the whole-vault walk report complete independently. Let Bob emit the **same Today fact**
with the saved agenda at negligible extra cost, so a cached 12/10 warning can never be
paired with a fresh 10/10 badge. The other three marks stay on their existing
independent refresh path. This is the narrow extension to the three-mark rule in
`decisions:idle-capture-mirrors-walk-attention`. Both reports use one Rust projection
and one label. Swift does no budget arithmetic.

## report · bob-cli

1. In `src/native/walks/mod.rs` add a Today family body and pure builder from the
   existing plan meter. An available example follows.

   ```json
   {
     "family": "t",
     "name": "today",
     "available": true,
     "attention": true,
     "tier": "over",
     "label": "Today: 12/10 links · 2 over limit",
     "counts": { "links": 12, "cap": 10, "excess": 2 }
   }
   ```

   Calm means zero excess with null tier and label. Unavailable means false attention,
   null tier and label, a reason and no invented counts. Keep the version-1 `walks`
   array exactly `s,w,b` as documented and tested. Add the family object as an optional
   top-level `today_walk` field in `bob walks -f json`. This preserves positional
   clients as well as installed Macs that require schema 1. Human output orders the four
   lines `s t w b`, reusing `over` red, NO_COLOR, `Today within limit` and the existing
   unavailable style.

2. Reuse `load_plan_config`, `pomodoro::day_file_for`, the relative day key and
   `plan_budget::off_clock::compute_for_daily_in_vault` with `DiskCloseVault` as in
   `src/native/capture_pomodoros.rs`. Use the report's local day and pinned test clock.
   Reject a mismatched dated override for today's mark. Missing daily note, no section,
   unreadable ledger or failed plan config give an unavailable `t`. A valid empty
   section is calm. Preserve `s/w/b` failure isolation including `w`'s existing config
   dependency. A failed freshness scan alone need not disable a valid Today meter. No
   second freshness scan, nested command, full plan report, or note creation.
3. In `capture-pomodoros --tasks` emit the same optional `today_walk` object alongside
   `plan_budget` for a lit meter, directly from that already computed budget for the
   same local day. Omit it otherwise. Keep the existing budget shape, request without
   `--tasks`, preview contracts, and schemas intact. This needs no additional ledger
   read or walks scan on the agenda path. Test byte-equivalent family values from both
   reports for the same saved ledger.
4. Update `docs/walks.md` including T vectors, `docs/plan.md`, the saved agenda contract
   in `docs/capture.md` (describe the actual links-only budget, removing the obsolete
   themes meter there), `docs/reference/json-capture.md`,
   `docs/reference/json-outputs.md`, `docs/_meta/contracts.yml`, help in
   `src/native/walks/cli.rs` and `src/runner.rs`, and the catalog keywords. Regenerate
   affected help, CLI and docs goldens. Cover the matrix below in `tests/cli/walks.rs`
   and `tests/cli/capture/pomodoros_agenda.rs`. Publish a deterministic small over-cap
   agenda and matching walk output for client tests. Keep existing three-family examples
   as compatibility inputs. Check real CLI output, unavailable reasons, stable repeated
   reads, and unchanged synthetic vault contents. Run `cargo test --test cli walks`,
   `cargo test --test cli pomodoros_agenda`, relevant unit and help tests,
   `just docs-gen`, `just docs-check` and `just check`.

## selector · bob-plugins

Open with `/sase_repo` and follow its `AGENTS.md`. Edit source fragments (each ≤1,000
lines) and manifests using the repo's versioning convention. Build generated entrypoints
from source.

- In navigation `482-walk-mode-nav-api.js`, raise only `api.walkMode` to v9. Accept `t`
  in the existing validated per-family set/clear path, keep `n` rejected, and add Today
  fallback text in `547a-bracket-mode-view.js`. Use the existing DOM title, aria label,
  view key and `data-attention-tier="over"` styling. Switching family transfers dot to
  ink and removes the click hint. Updating or clearing `t` must leave `s/w/b`, persisted
  selection, navigation, focus and the walk-mode event alone.
- In ledger tools add a pure Today label and a guarded push alongside
  `walkerFooterPushLaneAttention`. Read only the ready, current-date and current-path
  `todayCache.budgetSummary` from `060-today.js`. Gate on
  `todayBadgeTone(budget) === "red"` from `075-work-badge-tone.js`. Match `bob-plan`
  even for fallback caps. Set `{tier: "over", label}` or clear with null. Feature-detect
  v9 and tolerate a missing or throwing peer. In `240-plugin-freshness-status.js` push
  before early returns, including review in flight, unset and links mode. Clear on
  invalidation, rollover and unload. A valid red budget remains meaningful while Tasks
  is indexing. The signal adds no disk access or `todayWalk.queue()` call to cursor
  paints.
- In `290-plugin-today-and-location.js` compare old and new meter availability, count
  and cap when rebuilding. Schedule a coalesced footer repaint even when keys and
  `detailsSignature` match. Cover link-only changes, cap and exemption changes
  (`checkReadyCapsAndDay`), relevant clock metadata changes and missing/replaced daily
  notes through existing debounced refresh hooks. Refresh the cached budget itself
  before republishing. Preserve generation guards and avoid reloading Tasks or
  triggering a refresh loop for a count. Keep `123a-today-walker-footer.js`'s over-limit
  meter visible even with zero walkable tasks and a red budget. Say `No walkable tasks`
  in that one case, keep the unresolved hint where applicable and preserve the ordinary
  empty states. Do not invent a landing.
- Extend the walk attention vectors, Today cache, footer, bracket-repeat, selector and
  Today navigation tests. Replace the explicit v8 refusal and attention-free assertions.
  Test simultaneous marks, v8 fallback, no stale titles, no extra walks, and selection
  at each transition. Update `scripts/preview-walker-footer.cjs` and its HTML template
  to exercise both red and calm data. Inspect light and dark previews at narrow and wide
  widths, checking stable selector bounds, unobstructed dots, readable selected ink,
  accessible labels and no overflow.
- Refresh `docs/bob-ledger-tools.md`, `docs/bob-navigation-hotkeys.md`,
  `docs/develop/plugin-apis.md` and generated inventory. Run `npm ci`, `npm run build`,
  `npm run docs:gen`, `npm run validate`, `npm test`, `npm run docs:check` and the
  walker preview with `--out` in scratch space. Use only the prescribed
  `bob plugins sync` deployment for built plugins, following the repo's protection
  procedure without forcing an overwrite. Never hand-edit any deployed files or change
  Bryan's vault notes.

## capture · bob-mac-capture

Open with `/sase_repo` and follow its `AGENTS.md`. In `WalkAttentionModels.swift`
recognize `.today` / `t`, using `counts.excess` like lanes. Decode the optional
`today_walk` in `CaptureAgendaModels.swift` tolerantly, reusing `WalkAttention`. A
missing, malformed or unknown addition must leave the agenda usable. In
`CaptureAgendaPresentation.swift` combine only a same-day saved agenda's valid `t` with
independent same-day `s/w/b` in `makeWalkMarks`. Require an available, attentive `t`,
`over`, nonempty label and positive excess, with a matching saved links meter. Decode
the reported link count and cap for equality with `plan_budget.links` and use the
reported excess verbatim. Scope the existing nil and date guard for the walks snapshot
to its three families. A red agenda still shows `t` if walks is loading, absent, stale
or failed. Merge in explicit `s t w b` order. Keep a single `t` even if a future walks
array sends one. Never use a late separate walks refresh to overwrite the agenda's `t`.
A pending agenda without a badge has no `t`. A retained same-day stale agenda retains
the pair together. An older Bob omitting the addition displays exactly the old UI.

Keep `WalkAttentionStore`, day guards, hidden dirty-on-show, debounce, retries, process
count and editor eye line intact. Reuse `WalkMarksView` in `CaptureAgendaView.swift`,
the existing `over` mapping in `WalkAttentionTone`, the measurement key, help and one
combined VoiceOver label. Preserve reduced motion, increased contrast and the adjacent
Keep mark. Check both 620 and 760 pt with all four marks, multi-digit counts, off-clock
summary and stale caption. The marks must stay intact on one baseline with no clipping
or new row. Allow the existing secondary title text to truncate first.

Use the report phase's fixtures and an old three-mark fixture in decoding, presentation
and hosted agenda tests. Exercise red → changed red → at cap, both arrival orders,
stale/failed walks, nil or previous day, old Bob, unknown families, duplicate
prevention, count-only key changes and the accessibility string. Verify no per-keystroke
work and measure the affected idle presentation before/after on the same fixtures.
Follow the capture performance gates for the panel, including the 60 ms hotkey budget
and 20% regression threshold. Update `docs/idle-agenda.md` and any affected Settings
wording. Format only touched lines, run `just portable-check` and `just docs-check`. For
macOS targets do the prescribed scratch Mac bundle and `just typecheck-tests` when
reachable, then clean up. Never install into Bryan's checkout. Run
`Scripts/macos-ci-check` before landing and use `/sase_monitor` to watch the exact SHA's
macOS run after every push. Require green macOS Build and tests before closing this
phase. Scratch availability never waives CI.

## reference · proof across clients

Use synthetic inputs only. Compare the landed CLI fixture with the JS and Swift
expectations, then put the verified example and the user-facing explanation of why a
walk may be empty while TODAY is red into `docs/today-marks.md` and cross-link
`docs/walks.md`. Open the linked sources via `/sase_repo` for their docs and fixtures.
Check these cases end to end and retain concrete evidence for the land agent.

| Vector | Setup                                                        | Expected                                                                                   |
| ------ | ------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| T1     | Missing note or section, or wrong day                        | No mark, no fabricated zero or note creation                                               |
| T2     | Valid empty, under, exactly full                             | No mark, excess 0, including magenta at cap                                                |
| T3     | 11/10 → 12/10 → 10/10                                        | One, two, then clear, with updated label and no reselection                                |
| T4     | Custom cap 2, four counted links and a duplicate             | `Today: 4/2 links · 2 over limit`, one `t●2`                                               |
| T5     | Closed, exempt, struck, fenced, snoozed and off-clock links  | Follow the badge exclusions, including inherited clock rules. A forecast alone stays quiet |
| T6     | Counted unresolved or prose links only, over cap             | Red even when `]t` has zero stops. No false task count                                     |
| T7     | Same task keys, cap-only or clock-only change, then midnight | Both clients retire stale attention and use the next available day's budget                |
| T8     | All four lit, then clear only `t`                            | `s t w b` in Capture, stable `s t w n b` selector, `n` quiet, no sibling changes           |

Use `/sase_memory_write` for approved changes only.

> [!decision] walk_glossary Correct `glossary:today-walk` to describe the red budget
> signal and excess count. Preserve the distinction between the link meter and walk
> membership. Correct `glossary:walker-footer` to include `t` among dot and selected-ink
> families. Keep `n` quiet and retain read-only navigation.

> [!decision] today_record Create `decisions:today-walk-follows-the-badge` citing this
> request, the implementation and the T vectors. Explain the excess count and how using
> the saved agenda's projection prevents stale marks beside a fresh badge. Add the new
> record to the existing partial supersession of
> `decisions:idle-capture-mirrors-walk-attention`. Preserve all previous successors and
> the accepted body. Append a back-link retiring only the three-family restriction and
> specifying the Today transport.

Run `sase memory init` after approved memory edits. Run `just docs-gen` and
`just docs-check` and verify generated output is current.

## Constraints and landing

- `decisions:today-is-read-from-the-ledger`,
  `decisions:off-clock-pomodoros-count-apart`,
  `decisions:off-clock-follows-tag-then-note-default` and
  `decisions:off-clock-note-defaults-filter-by-task-type` govern membership and clocks.
- `decisions:review-attention-follows-the-walk` and
  `decisions:w-count-reads-lane-excess` preserve the existing marks and establish the
  dot, ink, count and shared label conventions.
- `decisions:idle-capture-mirrors-walk-attention`,
  `decisions:mac-capture-is-a-thin-client`,
  `decisions:idle-capture-shows-ledger-agenda`,
  `decisions:hidden-walk-marks-refresh-on-show` and
  `decisions:capture-keystrokes-have-latency-budgets` govern Bob-owned facts, fit and
  refresh.
- Follow `decisions:bob-cli-releases-ride-a-daily-train`. Leave versions in Cargo and
  the changelog to the train. Use `/sase_monitor` for long gates. Read `docs.md` through
  `/sase_memory_read` before help or docs changes.
- Phase workers close only their own verified phases. The child epic's land agent checks
  the integrated result and CI, then records the sponsoring bead's return **before
  closing the child epic**. Use
  `sase bead return bob-cli-129 -o done -s 'The Today walk lights when TODAY is red. Capture shows the number of links over the cap.' -v 'At TODAY 12/10, look for a red dot on t, red ink when selected, and t with 2 in idle Capture. At 10/10 all three cues clear.' -e <landed-SHA>`
  with actual CLI and linked implementation evidence. After closing the child epic, the
  land agent or the sponsoring task’s finishing worker must verify the return and run
  `sase bead close bob-cli-129 --note "<actual tests, observed transitions and macOS run>"`
  only after the feature is complete. A child close never substitutes for this.
