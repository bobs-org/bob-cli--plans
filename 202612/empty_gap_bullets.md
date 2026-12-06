---
tier: epic
title: "Empty gap bullets: track every noteworthy gap in ## Gaps"
goal: 'Every settled gap of at least gaps.note_prompt minutes on today''s daily note has
  a row in ## Gaps — an authored Gap Note or a Bob-owned empty gap bullet `- **HHMM**`
  that Bob keeps true to the ledger, flags quietly as "needs a note", and that Bryan
  turns into a Gap Note in place from the card, the CLI, Ctrl+Enter, Alt+G, or by
  typing.

  '
decisions:
  backfill:
    ask:
      After the hooks ship, backfill empty bullets for launch week (2026-12-03 to ship
      day)?
    choices:
      since_launch:
        One `bob gaps sync -r 2026-12-03..today` run adds about 4 bullets (5h 10m)
      none:
        Start clean on ship day; launch-week misses stay as ghost rows and in `bob gaps
        list -u`
    default: since_launch
    why: The four misses are the largest unnoted gaps, and those days already have
    answer: since_launch
  memory_decision_records:
    ask:
      Record decision empty-gap-bullets-track-unnoted-gaps and mark the two gap records
      partly superseded?
    memory:
      - decisions
      - decisions:gap-time-is-read-from-the-ledger
      - decisions:gap-notes-are-pin-keyed-annotations
    default: true
    corrects: Bob reads the ledger and writes no gap rows or counters.
    answer: true
  memory_gap_note_glossary:
    ask: Add the empty gap bullet concept to the Gap Note glossary entry?
    memory:
      - glossary:gap-note
    default: false
    answer: true
phases:
  - id: empty-rows
    title: bob-cli empty row kind, read-time join, JSON, and list/check
    depends_on: []
    size: medium
    description:
      "empty-rows: parse `- **HHMM**` as a pin-only Empty row, classify it in the join
      without touching any authored-note count, transform it in place on upsert, publish
      additive day_span and gaps JSON, bump the stats cache, and update the shared
      vectors and docs."
  - id: sync-engine
    title: bob-cli bullet sync planner, gaps.track_empty, and bob gaps sync
    depends_on:
      - empty-rows
    size: medium
    description:
      "sync-engine: add the pure idempotent planner that inserts, prunes, and re-pins
      childless empty bullets, the gaps.track_empty opt-out, the explicit `bob gaps
      sync` command, stale-bullet lint fixes, and Rust-only sync vectors."
  - id: sync-hooks
    title: bob-cli capture, reconcile, and gcal sync hooks
    depends_on:
      - sync-engine
    size: medium
    description:
      "sync-hooks: run the planner inside the atomic daily-note writes of capture, bob
      task reconcile (today, healing hand edits), and bob gcal sync (today and
      yesterday), with a capture bench before and after."
  - id: plugin-paint
    title: bob-plugins empty-row paint, flag layers, and ghost dedup
    depends_on:
      - empty-rows
    size: medium
    description:
      "plugin-paint: update the JS row/write twins from the shared vectors, paint empty
      and stale bullets in Live Preview and Reading view, add the quiet needs-note flag
      to the heading chip and Day Strip, show the live tail as an unflagged open row,
      and suppress duplicate ghosts."
  - id: plugin-keys
    title: bob-plugins Ctrl+Enter claim, Alt+G gap picker, and card fixes
    depends_on:
      - plugin-paint
    size: medium
    description:
      "plugin-keys: route Ctrl+Enter on a ## Gaps row through task-status-cycler to the
      Gap Note card, add Alt+G with a keyboard-first gap picker, and fix the card's
      kicker, prefill, and past-day fill button."
  - id: mac-flag
    title: Bob Mac Capture needs-note count on the idle ribbon
    depends_on:
      - empty-rows
    size: small
    description:
      "mac-flag: decode the additive empty_count and show a quiet needs-note count
      beside the noted count on the idle day ribbon, gated by the exact-SHA macOS CI
      run."
  - id: closeout
    title: Launch-week backfill and memory records
    depends_on:
      - sync-hooks
      - plugin-keys
      - mac-flag
    size: small
    description:
      "closeout: run the approved launch-week backfill and write the approved decision
      record, supersession marks, and glossary entry."
proposed_by: bbugyi200.apollo.research.84.final.w0
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-06 13:55:43
status: wip
---

- **PROMPT:**
  [prompts/202612/empty_gap_bullets.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/empty_gap_bullets.md)

# Plan: Empty gap bullets — track every noteworthy gap in `## Gaps`

## Context

This implements `~/bob/bob.md` `^all-gaps-in-section` ("Track all >=15m gaps in 'Gaps'
section!") using the stored-bullet design in
`research:202612/unnoted_gap_inventory/unnoted_gap_inventory__final.md`. Bryan accepted
every requirement it recommends: §4 A1–A9, the stored design in §5, the `Ctrl+Enter` +
`Alt+G` keymaps, settled gaps only, no automatic history backfill, quiet flagging, and
close-on-save for the card. The interim template heading (§5.5 P0) is skipped because
`bob gaps sync` now creates the section. Memory changes need Bryan's approval and are
limited to the closeout phase (see DECISIONS).

Why this is needed: since Gap Notes launched, Bryan has noted 27 of 31 settled
noteworthy gaps. The 4 he missed are the largest (5h 10m in total). They happened where
the offer engine never fires: a background `bob task reconcile` or `bob gcal sync`
settling an off-clock event, and a since-fixed Mac decode bug. Only a stored, visible
inventory survives both cases.

Governing decisions (read with `sase memory read decisions:<keyword>` before you change
behavior):

- `decisions:gap-time-is-read-from-the-ledger` and
  `decisions:gap-notes-are-pin-keyed-annotations` are partly superseded by this work,
  via the closeout phase. An empty bullet stores **only a pin**: no range, no duration,
  no counter. Span, tracked time, Gap Time, coverage, and Worked stay read-time and must
  be byte-identical whether or not bullets exist. Skipping a card still writes nothing.
  The bullet exists because the _gap_ is unnoted, and the ledger writers create it,
  never Esc.
- `decisions:gap-notes-follow-their-stretch` still owns how authored notes move. Empty
  bullets never follow; the sync planner re-pins or prunes them instead.
- `decisions:gap-fill-tokens-pin-the-clock`: the bullet pin is the same clock identity
  as `x=~HHMM`.
- `decisions:mac-capture-is-a-thin-client`: bob owns the bullet set, counts, and summary
  text; clients render what bob returns.
- `decisions:capture-keystrokes-have-latency-budgets`: the capture hook must state its
  lane cost, with a bench before and after.
- `decisions:start-now-shows-the-gap-it-brackets` and
  `decisions:idle-capture-shows-day-ribbon`: the live open tail stays a painted,
  read-time concept and is never stored.
- `decisions:album-tracks-are-stored-projections`: precedent for a Bob-owned stored
  projection with one writer path.
- `decisions:q-and-ctrl-bracket-mirror-esc`: the new gap picker closes on Esc, `q`, and
  `Ctrl+[`.
- `decisions:review-walk-is-tiered`: there is no `]s` or walk integration in v1.
- `decisions:bob-cli-releases-ride-a-daily-train`: every contract change is additive (no
  `!`), and agents never edit `Cargo.toml` versions or `CHANGELOG.md`.

## Vocabulary and invariants (all phases)

- **Empty gap bullet**: a column-0 `- **HHMM**` row in the first `## Gaps` section with
  nothing but whitespace after the closing bold. Colon pins (`**8:35**`) are read;
  writers emit four digits. It may have indented children.
- **Childless** empty bullets are Bob-owned scaffolding: Bob inserts, prunes, and
  re-pins them silently. An empty bullet **with children**, and any row with text, is
  human prose that Bob never deletes or moves.
- A bullet is **needs-note** (valid) when it is not a duplicate pin, its pin lies inside
  a **settled** gap segment (never today's live open tail), that gap is at least the
  threshold long, and the gap has no attached authored note. Every other empty bullet is
  **stale**, with one reason: `duplicate`, `noted`, `covered`, `open` (inside the live
  tail), `short`, or `outside` (before or after the span, future, or no span).
- Empty bullets never enter `attached`, `live`, `covered`, `outside`, `noted`,
  `noteworthy`, `noted_minutes`, slice assignment, offer suppression, `by_note`, or Log
  Recall. Offers and dismissals behave exactly as they do today.
- The threshold is `gaps.note_prompt` (default 15). When it is `off`, or
  `gaps.track_empty: false`, Bob writes no new bullets.
- Wording is "needs a note" / "unnoted". Never "missing", never red. Red is reserved for
  the Gap Time amount by `^worked-gap-time`.

## Phase empty-rows: bob-cli empty row kind, read-time join, JSON, and list/check

Files: `src/native/gap_notes/{parse,join,write,mod,cli,follow,vectors}.rs`,
`src/native/day_span/schema.rs`, `src/native/stats/index.rs`,
`src/native/log_history/parse.rs`, `tests/fixtures/gap_notes/vectors.json`, and
`tests/cli/gap_notes_*.rs`. Docs: `docs/gap-notes.md`, `docs/gap-time.md` (only where
now wrong), `docs/reference/json-outputs.md`, `docs/develop/vault-cache.md`.

1. **Grammar** (`parse.rs`): add `GapRowKind::Empty`. `parse_column_zero_row` currently
   returns `malformed` when the text after the bold pin is empty. Make that case an
   Empty row instead (valid pin, `text: None`, children subtree as usual). Struck,
   bad-pin, indented, and fenced rows keep their current classification. Duplicate pins:
   a Note always owns a pin over an Empty row, whatever the file order. Empty-vs-Empty
   goes by file order, and Note-vs-Note is unchanged.
2. **Join** (`join.rs`): add
   `empty: Vec<EmptyBullet { at, line, start, end, minutes, has_children }>` (needs-note
   bullets carry their gap's geometry) and
   `stale_empty: Vec<StaleEmpty { at, line, reason, has_children }>`. Put the classifier
   in one function that the sync planner reuses in the next phase. It must leave every
   existing `Join` field unchanged.
3. **Writer** (`write.rs`): `upsert(pin, text)` replaces an Empty row at `pin` in place
   and keeps its children (a Note at the same pin wins if both exist). Blank text is
   still refused. `clear(pin)` also removes an exact-pin Empty row, with the same
   heading-drop rule. `move_pin` accepts Empty rows. A childless Empty row at the
   destination never blocks a Note move: the move removes it. That way a following note
   is never spent because a stale bullet sits in its way. Make the follow engine
   (`follow.rs`) ignore Empty rows as sources.
4. **Stats and Log Recall**: `GapNoteFact` round-trips `kind: "empty"`; bump
   `STATS_CACHE_SCHEMA` from 2 to 3 and update the `stats-facts` row in
   `docs/develop/vault-cache.md`. `scan_gap_rows` skips Empty rows **without** counting
   `excluded.unparsed`.
5. **JSON** (`day_span/schema.rs`, additive): `day_span.gap_notes` gains `empty_count`,
   `empty: [{at, line, start, end, minutes}]`, and `stale_empty: [{at, line, reason}]`,
   each omitted when zero or empty. `gap_notes.display.summary` appends
   ` · N needs note` only when N > 0. `segments[].notes` and `live.notes` stay
   authored-only. Every existing golden without empty bullets must stay byte-identical.
   Days without a `## Gaps` section keep emitting no `gap_notes`.
6. **`bob gaps list`**: the human row of a gap holding a needs-note bullet shows a quiet
   `needs note` marker. Stale bullets appear under **Not on a gap** with their reason.
   JSON `gaps[]` entries gain `empty: {at, line}`, and the report gains `stale_empty`;
   both are additive and omitted when absent.
7. **`bob gaps check`**: needs-note bullets are counted in `counts.empty` and are not
   findings (exit 0). Today a bare `- **0835**` is a `malformed` error; it must stop
   being one. Each stale bullet is a `stale_empty` **warning** naming its reason. Its
   fix is the exact clear command for childless rows, or a hand edit for rows with
   children. The next phase switches childless rows to `bob gaps sync`.
8. **Vectors**: in the shared `vectors.json`, extend the existing `rows` and `write`
   groups and their `schemas` strings. Do **not** add groups, because the JS twin copies
   this file byte for byte. `rows` cases: bare pin, colon pin, trailing whitespace, with
   children, struck still malformed, and Note-over-Empty duplicate precedence in both
   orders. `write` cases: upsert transforms an empty bullet in place keeping children
   (LF and CRLF), and clear removes an empty bullet. The Rust-only `join` group gains
   `empty` and `stale_empty` in `expected`, defaulting to empty in the loader, with
   cases for each stale reason.

Tests: the 14/15-minute edge; a mid-gap authored note makes its gap's head bullet
`noted`; `noted`/`noteworthy`/`by_note`/Log Recall are unchanged when bullets are added;
every `day_span` numeric is byte-identical with and without bullets; offers are
unchanged when a gap holds an empty bullet; `-g`/`bob gaps note -a` on a bullet's pin
transforms it in place.

## Phase sync-engine: bob-cli bullet sync planner, gaps.track_empty, and bob gaps sync

1. **Planner** (new `src/native/gap_notes/sync.rs`, pure):
   `plan(contents, &DaySpan, settings) -> SyncPlan { updated, added: [{at, start, end, minutes}], pruned: [{at, reason}] }`.
   - **Desired pins**: the start of each settled gap segment that is at least the
     threshold long, has no attached authored note, and holds no human (with-children)
     empty bullet. The set is empty when tracking is off.
   - **Prune**: childless Empty rows in the first section whose pin is not desired. This
     covers stale, duplicate, and off-start rows; a re-pin is a prune plus an insert.
   - **Insert**: missing desired pins as `- **HHMM**`, in pin order, using the same
     `insert_index` and lazy `## Gaps` creation at end of file as `upsert`. Skip a pin
     any row already holds.
   - Drop the heading when prunes leave the section with no nonblank lines (the `clear`
     rule).
   - Never touch Note rows, malformed rows, Empty rows with children, or rows in later
     duplicate sections. Preserve CRLF/LF and the final-newline state.
   - It must be idempotent: `plan(plan(x).updated) == no-op`. It never creates a daily
     note.
2. **Config** (`src/native/config/gaps.rs`): `gaps.track_empty: true|false` (default
   true; an invalid value exits 2 naming the key). Document it in
   `docs/reference/configuration.md#gaps`. With `track_empty: false` or
   `note_prompt: off`, hooks write nothing new, and an explicit `bob gaps sync` only
   prunes childless bullets. That prune is the cleanup path for opting out. Read-side
   classification ignores `track_empty`.
3. **CLI**: `bob gaps sync [-b DIR] [-D DAY | -r RANGE] [-d] [-f human|json]` targets
   today by default, one day, or every _existing_ daily note in a Stats range. Today
   uses the today policy at now; past days use `DaySpanPolicy::past`. Each changed day
   is written with the same preimage-checked atomic write `bob gaps note` uses
   (`commit_note`, refusing `stale_note`).
   - Human output per day: `+ 08:35 needs note · 08:35–11:30 · 2h 55m` and
     `− 09:10 pruned (covered)`, then a summary. `-d` previews.
   - JSON `schema_version: 1`:
     `{ok, dry_run, days: [{date, path, changed, added, pruned}]}`.
   - Follow `sase/memory/cli_rules.md` (read it with `/sase_memory_read`):
     - add `sync` alphabetically to `GAPS_MEMBERS` in `src/runner.rs`;
     - add examples to `GAPS_AFTER_HELP`;
     - add a `gaps-sync` writes row with dry-run to `src/native/catalog/table.rs`;
     - update completion;
     - give every long option a short alias;
     - use colored human output;
     - run `just docs-gen`.
4. **Check**: stale childless bullets now offer `bob gaps sync [-b DIR] [-D DAY]` as the
   fix. Rows with children keep the hand-edit hint.
5. **Vectors**: add a Rust-only `sync` group to
   `tests/fixtures/gap_notes/follow_vectors.json` and teach `follow_vectors.rs` to load
   it (unknown groups are still rejected). Cases:
   - no-section day creates the section;
   - 14m vs 15m;
   - a mid-gap note means no head bullet;
   - a head fill re-pins;
   - a whole fill prunes and drops an emptied heading;
   - a bullet with children survives every change;
   - duplicate Empty rows;
   - the live tail is never stored;
   - tracking off prunes only;
   - idempotence;
   - CRLF.
6. **Docs**: add an "Empty gap bullets" section to `docs/gap-notes.md` covering grammar,
   lifecycle, the sync command, check, config, and the hooks table filled in by the next
   phase.

## Phase sync-hooks: bob-cli capture, reconcile, and gcal sync hooks

Run the planner inside writes that already rewrite the daily note, so the normal path
adds no extra commits.

1. **Capture** (`src/native/capture/gap_note.rs` and its caller): after `apply_follow`
   and `stage_gap_note`, when today's day file is staged and changed, run the planner on
   `updated_target`.
   - Reuse the post-write `DaySpan` that `apply_follow` already computes. Notes never
     change geometry, so refactor to carry that span forward instead of recomputing it.
   - Run it on dry runs too, so previews match.
   - Do not add capture JSON or human output: the `gap_note` envelope rules and goldens
     stay as they are, apart from the daily-note bytes.
   - An offered card that is skipped leaves the bullet on disk.
   - A `-g` note means no bullet.
   - **Lane cost**: run `scripts/dev/bench_capture` before and after, and record both in
     the commit body. Any regression over 20% on a capture lane blocks landing
     (`decisions:capture-keystrokes-have-latency-budgets`).
2. **Reconcile** (`apply_gap_note_follow` in `src/native/task_status_hooks/sync.rs`):
   - After the follow plan, for today only, run the planner on the composed daily text
     and mark the output structural.
   - Reconcile writes even when only bullets change, which re-inserts a hand-deleted
     bullet on an unnoted gap.
   - Report `gap_bullets_added` and `gap_bullets_pruned` additively beside
     `gap_notes_moved`, omitted when empty, plus one dim human line.
   - The existing `future_open_timed_row_start` tick boundary already wakes reconcile
     when a future row's start settles a gap; add a test proving the next run inserts
     that bullet.
3. **`bob gcal sync`** (`sync_day` in `src/native/gcal/sync.rs`): after every
   `plan_with_clock` (initial and locked re-plan), when `plan.changed` and the day is
   today or yesterday, apply the planner to `plan.contents` (today policy or past
   policy). The dry-run diff shows the change. An unchanged day never writes because of
   bullets. This catches evening born-done and settled off-clock MEETs.
4. **Golden churn**: tests whose today ledger has a settled gap of 15 minutes or more
   will gain bullets. Update those expectations deliberately; they document the
   behavior. Set `gaps.track_empty: false` only in fixtures whose subject is unrelated
   _and_ whose churn would be large, and say so in the commit.
5. **Tests**, end to end:
   - capture start settles a gap → bullet;
   - capture `-g` → no bullet;
   - reconcile settling an off-clock event (the 2026-12-06 Swings case) → bullet in the
     same write;
   - gcal sync today and yesterday;
   - past-day gcal (older than yesterday) untouched;
   - fill-instead prunes silently, with no `gap_note_covered` warning;
   - midnight rollover leaves no tail bullet.
6. **Docs**: complete the hooks table in `docs/gap-notes.md`. Touch `docs/capture.md`,
   `docs/gcal.md`, and `docs/tick.md` only where their text is now wrong.

## Phase plugin-paint: bob-plugins empty-row paint, flag layers, and ghost dedup

Repo: bob-plugins (open it with `/sase_repo`, and read its `AGENTS.md`). Edit `src/`
fragments in `plugins/bob-ledger-tools` and keep each one at or under 1000 lines. Split
into new fragments: `278d` (796 lines), `278e` (844), and `278f` (881) are near the cap.
Run `npm run build`, `npm test`, and `npm run docs:check`, then `bob plugins sync`.
Verify against a `bob` that includes the empty-rows phase. Older bob must keep today's
behavior.

1. **Twins**: copy bob-cli `tests/fixtures/gap_notes/vectors.json` byte for byte into
   `scripts/fixtures/gap_notes/`. Update `065-gap-notes-rows-twin.js` (the `empty` kind
   and duplicate precedence) and `066-gap-notes-write-twin.js` (upsert transforms an
   empty bullet in place) until the `rows` and `write` groups pass verbatim.
2. **Model** (`278d`, plus `239-plugin-day-ribbon-model.js`): decode `empty`,
   `stale_empty`, and `empty_count` from `day_span.gap_notes`, feature-detected. Never
   derive them from segments yourself.
3. **Paint** (`278e` Live Preview, `278f` Reading view, in parity):
   - Needs-note bullets get a quiet warning tint (theme warning variable, never red),
     plus a text affordance such as `needs a note · 08:35–11:30 · 2h 55m`. Text keeps it
     legible in forced colors.
   - Stale bullets get a muted reason, e.g. `covered · bob gaps sync`, and never nag.
   - The heading chip shows bob's `gap_notes.display.summary`, which now carries
     `· N needs note`.
4. **Ghosts**: draw no ghost for a gap that already holds an empty bullet. Ghosts stay
   the fallback for older bob, for `track_empty: false`, and for the minutes before the
   next reconcile writes a bullet after an Obsidian-side ledger edit.
   - Today's live open tail at or above the threshold now gets an **unflagged** "open"
     row. This closes the verified hole where `gapSectionGhosts` walks settled segments
     only.
5. **Day Strip**: put an above-the-fold caption (`· N needs note`) beside `◦ N noted`.
   Include `empty_count` in `dayRibbonDedupKey` so the strip repaints.
6. **Docs**: plugin reference (`docs/bob-ledger-tools.md`) for the new paint and flag.

## Phase plugin-keys: bob-plugins Ctrl+Enter claim, Alt+G gap picker, and card fixes

Same repo, build, and deploy rules as plugin-paint. This phase runs after it, so the two
never race on the generated `main.js`.

1. **API**: bump `GAP_NOTES_API_VERSION` and add `claimGapRow(editor, view)` to
   `gapNotesApi()` (`249z`). On a `## Gaps` row of a canonical daily note:
   - an empty bullet opens the card for `{date, pin}`, and saving transforms the row in
     place through `bob gaps note -D DATE -a HHMM -- TEXT`;
   - an authored note opens the card **prefilled** for editing;
   - a stale, covered, or outside row shows a Notice and makes no write;
   - anything else returns false.
2. **Ctrl+Enter**: task-status-cycler owns Ctrl+Enter. In `handleToggleOpenDoneCommand`
   (`160-plugin-completion.js`) and `handleVimTaskToggleOpenDone` (`140-plugin-vim.js`),
   claim the key right after the bank-row branch, before the req guard and the
   review-walk claim. Feature-detect `bob-ledger-tools` `api.gapNotes` at the new
   version, mirroring `cyclerBankClaimRowClose`. Fall through unchanged when the API is
   absent or declines.
3. **Alt+G**: add the command "Gap Notes: note a gap" with default hotkey `Alt+G`. It is
   free in `.obsidian/hotkeys.json`, and the plugins register only `Alt+F/N/P/Z`.
   - On a gap row it calls `claimGapRow`.
   - Anywhere else it opens a keyboard-first gap picker over
     `bob gaps list -D DAY -f json`: the active daily note's day, or today from a
     non-daily note. It lists needs-note and unnoted gaps first, then noted ones.
   - Keys: `Ctrl+N/P` and arrows move; Enter opens the card; Esc, `q`, and `Ctrl+[`
     close (`decisions:q-and-ctrl-bracket-mirror-esc`).
   - It works on past days with no section yet.
4. **Card fixes** (`249x`/`249y`), which apply under either architecture:
   - opened by `{date, pin}`, show the full kicker `GAP · 08:35–11:30 · 2h 55m` and the
     neighbour mini-ribbon, using `bob gaps list -D DATE -f json`;
   - prefill existing text when editing;
   - hide the `x=~HHMM` fill button when the date is not today (live bug);
   - Esc and blank Enter still write nothing;
   - the card closes on save (no sweep in v1).
5. **Docs**: plugin reference hotkeys and the Gap Note card section in
   `docs/bob-ledger-tools.md` and `docs/task-status-cycler.md`.

## Phase mac-flag: Bob Mac Capture needs-note count on the idle ribbon

Repo: bob-mac-capture (open it with `/sase_repo`, and read its `AGENTS.md`).

- Add `emptyCount` (`empty_count`, `decodeIfPresent`, default 0) to
  `CaptureAgendaDaySpan.GapNotes` in `Sources/CaptureCore/CaptureAgendaDaySpan.swift`.
- Where the idle ribbon renders `◦ N noted` (`CaptureAgendaDayRibbonView.swift`, and the
  text paths near `CaptureAgendaDaySpan.swift` lines 901 and 1017), append a quiet
  `· N needs note` when N > 0, using warning tone and never red.
- Add or extend fixtures (`Tests/Fixtures/agenda-day-ribbon-*.json`) and tests. Older
  bob must render unchanged.
- The Mac Gap Note card needs no change: `capture -g` already transforms the bullet
  through `upsert`.
- Agent hosts have no Swift toolchain. Gate with `scripts/dev/macos-ci-check` (in
  bob-cli) or push and watch the exact-SHA macOS run to green with `/sase_monitor`.

## Phase closeout: launch-week backfill and memory records

> [!decision] backfill = since_launch Once the installed `bob` includes sync-hooks, run
> `bob gaps sync -r 2026-12-03..today -d`, review it (expect about 4 bullets: three on
> 2026-12-03, one on 2026-12-06), then run it without `-d`. Report the added pins.

> [!decision] backfill = none Run no backfill.

> [!decision] memory_decision_records Use `/sase_memory_write`. Add the accepted record
> `decisions:empty-gap-bullets-track-unnoted-gaps`, covering:
>
> - **Applies to**: bob-cli, bob-plugins, Bob Mac Capture, and the vault.
> - **Claim**: pin-only, Bob-owned childless bullets for settled unnoted noteworthy
>   gaps, with geometry read-time; the hook set; no automatic backfill.
> - **Why**: the 27-of-31 evidence and the structural misses.
> - **Rejected**: painted-only ghosts; stored ranges or durations; storing the live
>   tail; auto backfill.
> - **Cost**: scaffolding rows in a prose section; drift windows until the next
>   reconcile; sync churn.
> - **Reopens when**: vault-sync conflicts appear in the first weeks, bullets feel like
>   homework, or Bryan wants `## Gaps` authored-only again.
> - **Evidence**: the research ref and the landed commits.
>
> Mark `decisions:gap-time-is-read-from-the-ledger` and
> `decisions:gap-notes-are-pin-keyed-annotations` with
> `metadata.status: superseded-in-part`, `superseded_by`, and a `[[...]]` back-link
> stating what is retired. Do not edit their bodies otherwise. Run `sase memory init`.

> [!decision] memory_gap_note_glossary Use `/sase_memory_write` to add a short "empty
> gap bullet" paragraph to `glossary:gap-note`. Adapt the draft in research §5.5 to the
> shipped behavior, then run `sase memory init`.

## Verification (every bob-cli phase)

`just check`, `just lint`, `just docs-check`, and `just docs-gen` when CLI help changed.
Make no `Cargo.toml` version or `CHANGELOG.md` edits. Use Conventional Commit subjects
without `!`.
