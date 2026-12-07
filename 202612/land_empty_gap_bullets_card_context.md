---
tier: tale
size: small
title:
  "Land empty gap bullets: give every {date, pin} Gap Note card its gap context and
  prefill, then close bob-cli-v3"
goal:
  Every Gap Note card opened by {date, pin} shows the full kicker, the neighbour
  mini-ribbon, and the existing note text. That covers the Day Strip, the Stats Dash
  Add/Edit note chip, ghost rows, the row claim, and the picker. Then the epic
  bob-cli-v3 closes.
proposed_by: bbugyi200.apollo.bob-cli-v3.land
proposed_with: claude/opus
bead: bob-cli-v3
status: done
---

- **PARENT:**
  [202612/empty_gap_bullets.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/empty_gap_bullets.md)
- **BEAD:**
  [bob-cli-v3](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-v3/README.md)
- **AGENTS:**
  - [bbugyi200.apollo.bob-cli-v3.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-v3.land.md)
- **COMMITS:**
  - [4ae06d9](https://github.com/bobs-org/bob-plugins/commit/4ae06d91675627b8769f60eabaee8cc5b0d14b43)
    — feat(gap-notes): resolve card kicker, ribbon, and prefill for pin opens

# Plan: Finish the bob-cli-v3 landing: Gap Note card context for every {date, pin} open

## Context

The land agent for epic `bob-cli-v3` (plan `plan:202612/empty_gap_bullets.md`) checked
all seven closed phases against the source. Every phase is done except one requirement
of the `plugin-keys` phase, card fix #4:

> opened by `{date, pin}`, show the full kicker `GAP · 08:35–11:30 · 2h 55m` and the
> neighbour mini-ribbon, using `bob gaps list -D DATE -f json`; prefill existing text
> when editing.

Commit `62be6526` (bob-plugins) did part of this. `GapNoteModal` (`249y`) now renders
`request.start/end/display/before/after` and `request.initialText`, and hides the
`x=~HHMM` fill chip on past days for every open path. But the context and the text are
only fetched at two new call sites: `gapNoteClaimRow` (Ctrl+Enter/Alt+G on a `## Gaps`
row, `249z`) and the Alt+G picker (`249zh`). The older openers still call
`gapNotesOpen({ date, pin })` with nothing else, so their card shows a bare
`GAP · HH:MM`, has no mini-ribbon, and opens with an empty input when editing:

- Stats Dash Add/Edit note chip: `239-plugin-stats-span-panels.js` around line 221. Its
  pin comes from `statsSpanPinFor`, which is the authored note's pin when the gap is
  noted.
- Day Strip / day ribbon note click: `239-plugin-day-ribbon-render.js` around line 176,
  through `handlers.openGapNote`, which reaches `gapNotesOpen`.
- Ghost-row clicks: `gapSectionOpenGhost` in `278e-plugin-gap-section-paint.js` around
  line 82, called from both `278e` (Live Preview) and `278f` (Reading view).

This leaves task bead `bob-cli-v0` partly live. Its item 1 (fill chip on past days) is
fixed. Items 2 (no prefill when editing) and 3 (bare kicker) still reproduce through
these openers. `bob-cli-v0` itself says the `^all-gaps-in-section` card work subsumes
it, so this tale finishes that work and closes the bead.

Governing decisions (read each with `sase memory read decisions:<keyword> -r "<why>"`):

- `decisions:empty-gap-bullets-track-unnoted-gaps`: geometry is read-time from bob, and
  empty bullets are transformed in place.
- `decisions:gap-notes-are-pin-keyed-annotations` (partly superseded): a note's identity
  is its pin, so the card must write to the pin it was opened for.
- `decisions:gap-time-is-read-from-the-ledger`: clients never recompute interval math.
  The plugin must take gap geometry from `bob gaps list` and never derive it.
- `decisions:gap-fill-tokens-pin-the-clock`: the past-day fill-chip gate already landed;
  keep it.
- `decisions:bob-cli-releases-ride-a-daily-train`: no bob-cli code changes, and no
  `Cargo.toml` or `CHANGELOG.md` edits.

The installed `bob` may predate the epic (0.7.0 has no `gaps sync`). Feature-detect and
degrade the way the existing code does. An older bob must keep today's card behavior.

## Step 1: bob-plugins: resolve context for bare `{date, pin}` opens

Open the repo with `/sase_repo` (`sase repo open bob-plugins -r "..."`) and read its
`AGENTS.md`. Edit `src/` fragments in `plugins/bob-ledger-tools` only. Never edit the
generated `main.js` by hand, and keep every fragment at or under 1000 lines. `249x` has
about 420 lines and `249z` about 333, so there is room.

1. **Pure matcher** (`249x-plugin-gap-note-card-model.js`): add
   `gapNoteMatchReportPin(report, pin)`. It takes the report decoded by
   `gapNoteListDecodeReport` and a pin in any form `gapNotesParsePin` accepts. Return
   `{ gap, text }` or `null`:
   - `gap` is `gapNoteGapContext(report, entry)` for the `report.gaps[]` entry that
     holds the pin. Use the same comparison as `gapNoteClaimMatchReport`: parse
     `entry.start` and `entry.end` with `gapNotesParsePin`, and match
     `start <= pin < end`. Also match an entry whose `notes[].at` or `empty.at` equals
     the pin, which covers the open-tail and edge cases.
   - `text` is the trimmed `text` of the authored note in that entry whose `at` equals
     the pin **exactly**. Otherwise it is `""`. Never prefill another pin's text: saving
     writes `bob gaps note -D DATE -a <request pin>`, so text from a different pin would
     duplicate that note.
   - Return `null` when nothing matches or the shape is invalid. Never throw.
   - Export it next to the other card helpers in `393-gap-notes-exports.js` so the tests
     can reach it.
2. **Open path** (`gapNotesOpen` in `249z-plugin-gap-note-card-api.js`): after the
   support check passes, enrich a request only when all of these hold: `request.kind` is
   not `"offer"`, it has no gap context (no `start`/`end`), and it has no `initialText`.
   - Fetch with
     `this.gapNotesSpawnFetch(["gaps", "list", "-D", request.date, "-f", "json"], gapNoteListDecodeReport, "bob gaps list")`.
   - Match with `gapNoteMatchReportPin`.
   - Rebuild the request with
     `gapNoteOpenRequest({ date, pin, gap: match.gap || undefined, initialText: match.text || undefined })`.
     The request is frozen, so build a new one.
   - On any failure (spawn error, a decode that is not `ok`, no match, or a thrown
     error), open the original bare request exactly as today. The card must always open.
   - Do not refetch when the caller already supplied context. `gapNoteClaimRow` and the
     picker already do.
   - The `onDone` and offer-dismissal wiring stays unchanged.
   - Read `request.date` and `request.pin` from the fields `gapNoteOpenRequest` actually
     sets; check the code rather than assuming names.
3. **Callers**: no change should be needed in `239-plugin-stats-span-panels.js`,
   `239-plugin-day-ribbon-render.js`, `239-plugin-day-strip-render.js`, `278e`, or
   `278f`. Confirm each one still reaches `gapNotesOpen` with `{ date, pin }`. Also
   confirm the Stats Dash Edit chip's pin is the authored note's pin, so the prefill
   matches. If it is the gap start while the note sits mid-gap, pass the note's pin
   there.
4. **Tests** (`scripts/test-ledger-tools-gap-note-card.cjs`, extending its existing
   harness):
   - Matcher cases:
     - a pin at the gap start with no note returns geometry and empty text;
     - a mid-gap authored note's pin returns that note's text;
     - a different pin in a noted gap returns geometry but empty text;
     - an empty-bullet pin returns geometry and empty text;
     - a pin outside every gap returns `null`;
     - a malformed report returns `null`.
   - Open-path cases, using a stubbed `gapNotesSpawnFetch` and `gapNotesSupported`:
     - a bare `{date, pin}` open renders the full kicker built from `display`, plus the
       mini-ribbon, and prefills the input;
     - a fetch failure opens with the bare `GAP · HH:MM` kicker and an empty input;
     - a past date still hides the `record it x=~HHMM` chip;
     - a request that already carries `gap`/`initialText` spawns no fetch.
5. **Docs**: in `docs/bob-ledger-tools.md`, in the Gap Note card section, state that
   every card open resolves the gap's kicker, mini-ribbon, and existing note text from
   `bob gaps list -D DATE -f json`, falling back to the bare pin kicker on older bob.
   The openers are the row claim, the Alt+G picker, the Day Strip, the Stats Dash
   Add/Edit chip, and ghost rows.
6. **Gates**: run `npm run build`, then
   `node --test --require ./scripts/hermetic-bob-env.cjs` on
   `scripts/test-ledger-tools-gap-note-card.cjs`,
   `scripts/test-ledger-tools-gap-section.cjs`,
   `scripts/test-ledger-tools-day-ribbon.cjs`,
   `scripts/test-ledger-tools-stats-span.cjs`, and
   `scripts/test-task-status-cycler-gap-note-prompts.cjs`. Then run
   `npm run build:check`, `npm run test:unit`, and `npm run docs:check`. Run `npm ci`
   first if `node_modules` is missing.
   - Two `test:unit`/`test:perf` failures are known on clean plugin master and are not
     yours:
     - `scripts/test-ledger-tools-choice-pickers.cjs` "Parent action and p key ..."
       (recorded on epic `bob-cli-v5`);
     - the `test-editor-update-cpu-performance.cjs` budget (task `bob-cli-um`).
   - Anything else that fails is yours to fix.
   - Then run `bob plugins sync` to deploy to the vault.

## Step 2: close `bob-cli-v0`

After step 1 is committed-ready and its gates pass, run:

`sase bead close bob-cli-v0 --note "Fixed by epic bob-cli-v3: 62be6526 hides the x=~HHMM fill chip on past days for every open path, and gapNotesOpen now resolves the kicker, mini-ribbon, and exact-pin note prefill from bob gaps list for every {date, pin} open (Day Strip, Stats Dash Add/Edit, ghost rows, row claim, picker). <name the tests that prove it>"`

## Step 3: close out epic bob-cli-v3 (final step)

The land agent already verified everything else. Record it in the close note.

1. Run `sase bead epic-symbols bob-cli-v3`. At planning time it listed none. If any
   entry appears, resolve it per the Symvision epic-whitelist policy: wire it up,
   privatize it, add a non-test pragma, or delete it. Re-key a Justfile line only to a
   still-open later bead that needs the exemption.
2. Close the epic: `sase bead close bob-cli-v3 --note "<verification>"`. The note must
   state:
   - All 7 phases were verified against their source and commits:
     - bob-cli `34b936ca`, `ca29d5f0`, `93fc009e`, `d2c2d053`;
     - bob-plugins `f99fe6f1`, `62be6526`, plus this tale's commit;
     - bob-mac-capture `c688111e`, green on macOS CI run 47702432943.
   - The shared vectors are byte-identical between bob-cli and bob-plugins.
   - Launch-week backfill pins are in the vault: 2026-12-03 has `0655`, `0730`, and
     `1745`; 2026-12-06 has `1410`.
   - The closeout memory records are present: the new decision
     `decisions:empty-gap-bullets-track-unnoted-gaps`, two partly-superseded decisions,
     and the Gap Note glossary entry.
   - No bob-cli commit that landed during the epic touches gaps, day_span, gcal, or
     reconcile. The integration found the `{date, pin}` card gap, which this tale fixed,
     and closed `bob-cli-v0`.
   - The local `just check` had 14,746 passing tests and 1 failure,
     `code_catalog_preserves_source_and_maps_rendered_pages`, filed as `bob-cli-vc`.
   - Full CI run 47722674269 on `d2c2d053` was green: lint, ubuntu test, macOS test, and
     package.
   - Follow-up triage outcomes are recorded in the `bob-cli-v3` notes. Never use
     `--force` to make the close succeed. If the close is refused, fix the cause and
     retry.
3. Run `just symvision` in bob-cli and confirm the whitelist is clean.
4. Set `status: done` in the frontmatter of the epic's plan file. That is the PLAN path
   shown by `sase bead read bob-cli-v3 -r "<why>"`, `plan:202612/empty_gap_bullets.md`.
   Currently it reads `status: wip`.
5. `bob-cli-v3` has no `parent_bead`, so nothing climbs further.

## Verification

- The bob-plugins gates in step 1.6 pass, apart from the two known pre-existing failures
  named there.
- `bob plugins sync` succeeds.
- `sase bead read bob-cli-v0` and `sase bead read bob-cli-v3` both show CLOSED.
- `just symvision` is clean.
- The epic plan file has `status: done`.
- No bob-cli source changes are expected. If one turns out to be needed, run
  `just check` and make no `Cargo.toml` or `CHANGELOG.md` edits.
