---
tier: tale
size: medium
title:
  "Track Card landing: fix the verified head and floor defects, then close bob-cli-uc"
goal:
  The Track Card truthfully meets every Head and Floor rule of plan:202612/track_card.md
  (full new-shape tally, local noun, unwrapped kicker, outcome announcements, operable
  narrow rail, one provenance message, trailer hidden only while owned), real-Obsidian
  suites pass, and epic bob-cli-uc is closed with its plan marked done.
proposed_by: bbugyi200.athena.bob-cli-uc.land
proposed_with: claude/opus
bead: bob-cli-uc
status: done
---

- **PARENT:**
  [202612/track_card.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/track_card.md)
- **BEAD:**
  [bob-cli-uc](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-uc/README.md)
- **AGENTS:**
  - [bbugyi200.athena.bob-cli-uc.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-uc.land.md)
- **COMMITS:**
  - [cbbf8a3](https://github.com/bobs-org/bob-plugins/commit/cbbf8a3939144c9d44a63a53497e69db7205ceb8)
    — feat(track-card): implement approved landing plan

# Track Card landing: fix the verified defects, then close bob-cli-uc

## Context

Epic `bob-cli-uc` (plan `plan:202612/track_card.md`) has all five phases closed:
`track-bytes`, `own-the-page` (through the nested epic `bob-cli-uc.2.1`), `card-head`,
`card-floor`, and `acceptance`. The land agent read every bead note and checked the
current bob-plugins source against the plan's **Head** and **Floor** design. It found
the defects below. Each was confirmed in code, and each was introduced by this epic's
own commits (`e96f8811`, `bd0b546c`, `ce4d7528`, `9ff8e387`). The land agent's audit,
integration, and follow-up outcomes are recorded as a note on `bob-cli-uc`; read it with
`sase bead read bob-cli-uc -r "<why>"`. Follow-up triage is already finished. Do not
re-file the task-link-marks timing flake: it was corroborated onto `bob-cli-rh`.

The land agent already made one integration fix in bob-cli and committed it before this
tale started: `docs/reference/glossary.md` was regenerated from the glossary memory web,
because the uc.5 glossary split never regenerated it. Do not redo it. Just confirm
`just docs-check` passes.

Governing decisions (read the rules, do not re-litigate):
`decisions:album-tracks-are-stored-projections` (painting never writes the vault or
spawns bob except through the existing single-flight sync and Restore),
`decisions:cabinets-absorb-catalogs-at-render-time` (stored bytes stay bob's; uncertain
or fallback states show stored content), `decisions:tree-notes-walk-sibling-rings` (the
rail is the card floor, painted live), and
`decisions:decision-rules-are-read-at-planning-time`. No memory note or decision record
changes in this tale.

## Where the work happens

All code changes are in the **bob-plugins** linked repo. Open it with `/sase_repo`
(`sase repo open bob-plugins -r "<why>"`) and read its `AGENTS.md`. Run `npm ci` first.
Edit `plugins/bob-ledger-tools/src/*.js` fragments and the hand-edited
`plugins/bob-ledger-tools/styles.css`. Then run `npm run build`; never hand-edit
`main.js`. Keep every hand-edited fragment at or below 1000 lines. `src/350-exports.js`
is already exactly 1000 lines, so do not add lines there. If a new helper needs a test
export, use `src/374h-exports-note-cards.js`.

Line numbers below are approximate, taken at bob-plugins `9ff8e387`.

## Fixes

### 1. The new-shape tally must survive the word "every" (`249ze-track-card-model.js`, `trackCardDekFromSource` ~258–279)

The parser cuts the stored `[!track]` title at `/\sEvery\s/i` for both byte shapes. In
the new split shape the whole title line is the tally, so a tally such as
`3 subs · 🔁 2 Every day · 🌱 1 seed` comes out as `3 subs · 🔁 2`.

- Fix: treat the title as the legacy inline shape only when it contains `[[`. A tally
  never contains a wikilink. Only then cut at the last `\sEvery\s` that precedes the
  first `[[`. Otherwise keep the whole title line, still stripping the trailing period
  of an empty-track instruction.
- Unit tests (`scripts/test-ledger-tools-track-card.cjs`):
  - a new-shape title whose group label contains `Every` or `every` keeps the full
    tally;
  - the legacy inline shape still yields the text before `Every … in [[…]]`;
  - the empty-track shapes still yield `No <plural>`.

### 2. The noun never trims a trailing `s` (`249ze` `trackCardEntrySingular` ~188–200, `trackCardTallyText` ~281–290, `trackCardModel` ~566–606; `249zg-track-card-ux.js` ~368–376)

The plan says the noun uses `entry.singular`, never `plural.replace(/s$/, "")`. On a
cold report, though, the model passes `null` and ignores the album note's local
`record.noun`, so plural `glass` gives `＋ Glas` and `on a glas`.

- Resolve the singular in this order: report `entry.singular`, then `entry.noun`, then
  the album note's local `record.singular`, then `record.noun`, then `record`.
- Delete the `replace(/s$/, …)` fallbacks:
  - `trackCardTallyText` takes the resolved singular for a count of 1;
  - the edit-guard notice in `249zg` uses `model.singular`.
- `grep -n 'replace(/s\$/' plugins/bob-ledger-tools/src/249z*.js` must come back empty.
- Unit tests:
  - a cold report with local `record: { noun: "glass", plural: "glasses" }` gives
    `＋ Glass` and `on a glass`;
  - a warm report still prefers `entry.singular`.

### 3. Empty-track strip casing (`249ze` ~603–606)

Lowercase the field label in the `in this <field>` position. Keep its original case
after `Set`. The design text reads:
`No zettels in this section yet. Set Section to 🔁 Turn… on a zettel, or press ＋ Zettel.`
Update the pinned unit tests and any e2e string that asserts the strip.

### 4. The kicker never wraps (`styles.css`, Track Card head block ~16748–16760)

Only the album crumb has `white-space: nowrap`. The species word, separators, and field
part can shrink and wrap, so a multi-word field label breaks onto a second line.

- Fix: give every kicker child except `.bob-track-card-kicker-crumb` `flex-shrink: 0`
  and `white-space: nowrap`, so that only the crumb truncates with its ellipsis.
- Extend the acceptance narrow-pane probe (360px) with a long multi-word field label (or
  reuse the long-title track). Assert two things:
  - the kicker's `getBoundingClientRect().height` equals one line;
  - the field part is not truncated.

### 5. A persistent live region announces refresh outcomes (`249zf1-track-card-build.js` ~225–250 and the Refresh/Retry/sync wiring ~116–129, ~251–333)

`aria-live="polite"` sits on the provenance slot, which every repaint rebuilds
(`propertyCardAdoptPatch` swaps child nodes). No outcome text is ever written, so "a
small polite live region announces refresh outcomes" is not implemented.

- Fix: one visually hidden `aria-live="polite"` region per mounted Track Card that keeps
  its node identity across repaints and patches. Place it outside the patched subtree,
  or re-attach the same node. Remove `aria-live` from the rebuilt slot.
- Write to the region only when a sync flight settles for an item that was stale or
  missing when the flight started:
  - success: `<Label> refreshed`;
  - failure: `Couldn't refresh <Label>`.
- Never write on ordinary repaints. Clean the region up on unmount and unload.
- Unit tests:
  - the region node survives a model repaint and patch;
  - it announces exactly once per settled outcome;
  - an ordinary repaint writes nothing.

### 6. The writer trailer hides only while the header is owned (`249zf3-track-card-editor.js` `trackCardBodyLineDecorations` ~37–75 and its callers ~107–200; `249zf2-track-card-reading.js` ~130–150)

- **Off-by-one.** `headerPlan.trailerLine` is 1-based (`249zf0` sets `last + 2`), while
  `trackHeaderBodyStyleLines().trailerLine` is a 0-based index. The empty-track guard
  `headerPlan?.trailerLine !== styles.trailerLine` therefore never matches. Compare
  against `styles.trailerLine + 1`, or normalize both values to one base with a comment.
- **Fallback.** When Live Preview mounts the fallback widget (no title slot; the header
  claim is released), add no `bob-track-card-writer-trailer` class. The stored header
  and trailer must show exactly as Source does. Body styling for record H2s, meta lines,
  and featured quotes may stay.
- **Reading fallback consistency.** Today the fallback adds the surface class but no
  body tags. Make it consistent with Live Preview: either tag the body there too, or
  skip the surface class. Pick whichever keeps one H2 border and the scoped quote rules
  correct.
- Unit tests, using the real empty-track fixture bytes:
  - the empty-track trailer gets no trailer class, because the header owns it;
  - a populated track gets the class only in slot mode, never in fallback mode.

### 7. The narrow rail keeps working prev/next arms (`styles.css` Track rail narrow block ~16975–16990; group row ~15554)

At ≤375px the container query sets `display: none` on prev and next. The `‹`/`›` are
then `::before`/`::after` decorations on the album link, so clicking `‹` opens the
album.

- Fix: at the narrow breakpoint, keep the prev and next items as real links that show
  only their `‹`/`›` glyphs. Hide the wide labels visually but keep the full accessible
  names. The center album link shows `k/n` with no decorative arrows. Remove the
  `::before`/`::after` arrows.
- Keep the controls at least 24×24 and never scroll horizontally.
- Use one breakpoint for the step row and group row. Prefer the plan's `28rem` container
  width for both, unless that breaks the shared property-card rail; in that case
  document the chosen width.
- Extend the floor e2e narrow probe (`scripts/obsidian-track-ui-e2e-floor.cjs`). At
  360px:
  - prev and next are visible, at least 24×24, and carry full accessible names;
  - activating `›` opens the next track in the ring;
  - the center reads `k/n`.

### 8. The two-field arm reads `⇄ <Field>` (`249zf1-track-card-build.js` ~66–80)

With exactly two tracked fields, `wraps: prev.wraps || next.wraps` is always true, so
`240l` appends a visible `↺`. A two-field toggle has no direction to wrap, so set
`wraps: false` for the single arm. Update the unit test, and update the floor e2e
two-field rail check so it asserts that no `↺` is shown.

### 9. One provenance message: the Records cabinet stops claiming a sync (`241te-plugin-cabinet-track-records.js` ~100–116)

Whenever an item is stale or missing, the Track Card's Records cabinet shows a
`↻ syncing` attention and a `↻ Sync` action, even when no flight is running. That is the
same false label the plan removed from the header. It also contradicts the single
provenance slot, which already owns Refresh and Retry.

- Remove the stale and missing attention and the Sync action from this cabinet. Keep the
  truthful `✎ edited` attention.
- Return `null`, so the cabinet is omitted, when the cabinet would have zero rows and
  the model has no positive report count. Today a damaged or cold page with no H2s still
  gets an empty Records cabinet.
- Update `docs/cabinets.md` and `docs/track-card.md` if either mentions the badge.
- Unit tests cover both changes.

### 10. Forced-colors current chip (`styles.css` ~17026–17035)

`.bob-cabinet-tracks-chip.is-current` loses its fill in forced colors. Add a
forced-colors rule that marks it, for example `border: 2px solid Highlight` or
`CanvasText`, in line with `.bob-property-card-rail-chip.is-current` at ~15298.

### 11. Docs (`docs/track-card.md`)

- Line ~193 says the rail comes "from the stored walk line". The rail is built from the
  album report's field ring, and it is absent on a cold report. Fix the wording.
- Document:
  - the narrow rail (`‹ k/n ›` with working arms);
  - the two-field arm with no wrap glyph;
  - the live-region outcome announcements;
  - the Records cabinet carrying no sync badge;
  - the trailer hiding only while the header is owned.
- Keep `docs/cabinets.md` consistent.
- Run `npm run docs:check` and `npm run docs:inventory:check`.

## Verification (bob-plugins)

1. Run `npm run build`, `npm run build:check`, and `npm test`. Known unrelated flakes
   are `bob-cli-rh` (task-link-marks viewport CPU) and `bob-cli-3w` (stage ranker). If
   one of them fails under full-suite load, rerun that file in isolation on the
   unchanged tree and record the result. They are not this tale's work.
2. Run the real-Obsidian harness on athena. `UNRUN:` is a failure here, because
   Obsidian, `xvfb-run`, and `bob` all exist. Run long commands in the foreground with a
   large explicit timeout.

   ```sh
   BOB_BIN="$(command -v bob)" xvfb-run -a node --experimental-websocket \
     scripts/obsidian-track-ui-e2e.cjs -e /snap/obsidian/current/app/obsidian \
     -r /tmp/track-card-landing.json -o /tmp/track-card-landing-shots
   ```

   Run it once in full (every suite, light theme). Then run `--suite floor` and
   `--suite acceptance` again with `--theme dark`. Every check must pass. Attach the
   reports and the narrow-pane screenshots to `bob-cli-uc` with
   `sase artifact create ... --bead bob-cli-uc`.

3. Run `bob plugins sync`. If it refuses an overwrite, follow the bob-plugins
   `AGENTS.md` rule (no `-F` on your own).
4. In bob-cli, run `just docs-check`, which must pass. Run `just check` only if you
   change bob-cli files. This tale should not change them.

## Closeout (final step, same turn as the final code)

This tale is the landing of epic `bob-cli-uc`. Nothing resumes the landing after you, so
finish it yourself.

1. Run `sase bead epic-symbols bob-cli-uc`. For every listed `--epic-symbol` entry,
   either resolve the symbol (wire it up, privatize it, add a non-test pragma, or delete
   it per the Symvision epic-whitelist policy), or re-key the Justfile line to a
   still-open later bead that needs the exemption. At planning time there were none.
2. Close the epic: `sase bead close bob-cli-uc --note "<verification>"`. The note should
   state:
   - the land audit (phases and notes verified, decisions honored, glossary docs regen);
   - the follow-up outcomes (task-link flake corroborated to `bob-cli-rh`; the orphan
     concern declined because orphans never appear as `tracks.items[]`);
   - each fix above, with its bob-plugins commit;
   - the unit, docs, and real-Obsidian results (suite counts, both themes) and the
     `bob plugins sync` result.

   If the close is rejected for leftover epic symbols, finish that cleanup and close
   again. Never use `--force` merely to make the close succeed.

3. Run `just symvision` if the recipe exists in bob-cli or bob-plugins, and confirm the
   whitelist is clean. If no recipe exists, say so in your final report.
4. Set `status: done` in the frontmatter of the epic's plan file `202612/track_card.md`,
   at the PLAN path shown by `sase bead read bob-cli-uc` (it lives in the plans repo).
5. `bob-cli-uc` has no `parent_bead`, so no ancestor needs closing. Confirm with
   `sase bead read bob-cli-uc -r "Need the parent link"`, then finish normally through
   `/sase_final`.
