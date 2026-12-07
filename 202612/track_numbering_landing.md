---
tier: tale
size: medium
title: Finish and land the numbered track sections epic (bob-cli-va)
goal:
  Numbered track headings de-number exactly for every title bob escapes. The look is
  proven in real Obsidian across light/dark, wide/narrow, 200% zoom, print, and unload.
  The finished bob-ledger-tools is deployed to the vault. Then epic bob-cli-va closes.
bead: bob-cli-va
proposed_by: bbugyi200.apollo.bob-cli-va.land
proposed_with: claude/opus
create_time: 2026-12-06 22:43:19
status: done
---

- **PARENT:**
  [202612/track_section_numbering.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/track_section_numbering.md)
- **BEAD:**
  [bob-cli-va](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-va/README.md)

# Finish and land the numbered track sections epic (bob-cli-va)

## Context

Epic `bob-cli-va` (plan `plan:202612/track_section_numbering.md`) has all five phases
closed. The bob-cli side is verified on master `9645fe88`:

- schema key `e49923cd`, renderer `230c837f`, PDF editions `9645fe88`
- glossary `62d4efb5` and `fba71ef9`
- `just check` exits 0 (9144 lib tests and every integration suite)

The plugin side landed in bob-plugins as `9dfe01d1` (classifier and de-number) and
`e36818b2` (muted hanging look).

The land agent found remaining **epic-caused** plugin work. Every item below is in the
`bob-plugins` linked repo. Open it with `/sase_repo` (`sase repo open bob-plugins`) and
read its `AGENTS.md`/`CLAUDE.md` first. Edit `src/` fragments, run `npm run build`, and
never hand-edit a generated `main.js`.

1. **De-number misses multi-part escapes.** bob's `escape_leading_section_number`
   (`src/native/markdown/section_number.rs` in bob-cli) puts one backslash before the
   first `.` of any title that the token grammar recognizes: `1. Introduction` becomes
   `1\. Introduction`, `1.5 million users` becomes `1\.5 million users`, and
   `1.16.0 changelog` becomes `1\.16.0 changelog`. `trackCardDenumber`
   (`plugins/bob-ledger-tools/src/249ze1-track-card-numbering.js`) undoes only the
   `N\.` + whitespace form: its unescape regex is `^(\d{1,3})\\\.(?=[ \t]|$)`.
   Reproduced with node: `3. 1\.5 million users` returns `1\.5 million users`, a lede
   `1\.5 million users` stays escaped, and `2.1 1\.16.0 changelog` returns
   `1\.16.0 changelog`. Jump fragments, Edit Guard labels, member-row titles, and the
   Records cabinet therefore show a stray backslash for those titles. The epic plan's
   contract is that "strip-once plus unescape recovers the exact source title".
2. **Look e2e narrow step never ran.** In a real run on athena,
   `scripts/obsidian-track-card-look-e2e.cjs` passed every wide check:
   - Reading tokens
   - muted, tabular, normal-weight style
   - hanging gutter
   - Records cabinet de-numbered labels
   - Live Preview inline style

   It then timed out at `look-chapter-reading-narrow-light`. At the emulated 360 px
   width the left sidebar fills the window and the note pane is 64 px wide
   (`paneRect {left:344,right:408}`), so no `.bob-track-secno` tokens render. The 200%
   zoom, print, plugin-unload, and whole dark-theme steps never ran.

3. **Look fixtures fake the numbering.** The look suite hand-numbers generated pages
   with `numberedLeafTrackFixture`/`numberedChapterTrackFixture` in
   `scripts/obsidian-track-ui-e2e-lib.cjs`, applied in
   `scripts/obsidian-track-ui-e2e.cjs` around line 1173. That breaks the writer trailer,
   so the screenshots show the Track Card in its **EDITED BY HAND** / Restore / "✎
   edited" / "1 to sync" state. bob now numbers pages itself. Per
   `decisions:album-tracks-are-stored-projections`, the fixture should come from the one
   writer, `bob albums sync`.
4. **Acceptance numbered check has a stale expectation.**
   `scripts/obsidian-track-ui-e2e-acceptance.cjs` (about lines 270–310) takes the first
   H2 matching `^1\. ` on the numbered liked page and expects the guard label
   `Open A One` and the target `eat/a-one#A One`. In the real run the first numbered
   record is `1. A bracket title` (fixture `eat/a-two.md`, title `A [bracket] title`,
   sorts first). The plugin correctly produced `Open A bracket title`. The test picks
   the wrong heading, and the open-record check after it never ran.
5. **Not deployed.** The vault's `bob-ledger-tools` is at `drift`: stamped `5b22721e`,
   while repo HEAD contains `e36818b2`. Phase bob-cli-va.4 skipped `bob plugins sync`
   because its real-Obsidian run could not happen on apollo.

Out of scope, owned elsewhere (do not fix here):

- **bob-cli-v5 landing tale** (`plan:202612/subtrack_schema_card_landing.md`):
  - `track_page_signature` omits `numbered`
  - the choice-pickers `Parent` label test
  - the prose-field-roles `241yh` lint
  - the `bob-ledger-tools.md` 6002/6000-word docs budget
- Separate beads:
  - bob-cli-vh: property-editor write-safety
  - bob-cli-um: editor-update CPU perf
  - bob-cli-vi: nav-groups tree-index CPU perf
  - bob-cli-uv and bob-cli-uw: Track Card floor and acceptance scroll e2e reds that
    predate this epic

Governing decisions:

- `decisions:album-tracks-are-stored-projections`: numbered bytes come only from
  `bob albums sync`.
- `decisions:prose-notes-are-owned-prose`: tracks borrow prose's token grammar and look
  by copying, never by importing bob-articles code.
- `decisions:bob-cli-releases-ride-a-daily-train`: this tale needs no bob-cli change. If
  one turns out to be needed, never edit `Cargo.toml` versions or `CHANGELOG.md`.

## Steps

### 1. Exact escape recovery in `trackCardDenumber`

In `plugins/bob-ledger-tools/src/249ze1-track-card-numbering.js`, make
`trackCardDenumber` the exact inverse of bob's escape:

1. Strip at most one leading token with `TRACK_CARD_SECTION_NUMBER`, as today.
2. If the remaining title starts with `\d{1,3}\\\.`, build the candidate with that one
   backslash removed (`title.replace(/^(\d{1,3})\\\./, "$1.")`).
3. Return the candidate only when `TRACK_CARD_SECTION_NUMBER` matches it. Otherwise
   return the title unchanged.

Under this rule `1\.x`, `30 Burger`, `2024 taxes`, and every title on an unnumbered page
stay untouched. `trackCardSectionNumber` and the look's token range code need no change:
escaped lede titles never yield a token, so they are never wrapped.

Add unit cases in `scripts/test-ledger-tools-track-card.cjs` beside the existing
`trackCardDenumber` asserts (about line 857):

- `3. 1\.5 million users` → `1.5 million users`
- `1\.5 million users` (lede) → `1.5 million users`
- `2.1 1\.16.0 changelog` → `1.16.0 changelog`
- `1\.x` unchanged
- the existing `1. 1\. Introduction`, `30 Burger`, and `2024 taxes` cases still pass

Add one case in `scripts/test-ledger-tools-track-card-ux.cjs`: on a `section_numbers`
page, a numbered record heading `### 1.1 1\.5 million users` yields the link text
`<record>#1.5 million users` and the label `1.5 million users`. Run `npm run build` and
`npm run build:check`.

### 2. Real numbered fixtures for the look suite

In `scripts/obsidian-track-ui-e2e-lib.cjs`, have the fixture note builder author
`numbered: true` on the look suite's numbered fields: the `ledger` album's `status`
field and the `nested` album's `section` field (see the `ledger.md`/`nested.md`
`albumNote({...})` entries near lines 200–215). Thread a look-only option the way
`floor`/`acceptance` options are threaded. In `scripts/obsidian-track-ui-e2e.cjs`, drop
the look branch's calls to `numberedLeafTrackFixture`/`numberedChapterTrackFixture` so
the pages stay exactly as real `bob albums sync` wrote them.

Then keep the existing `numbered-track-fixture`/`numbered-chapter-fixture` records by
counting numbered section and record headings in the synced bytes. Add a check that the
synced pages carry `section_numbers: true` and still verify as bob-owned. Use the
existing trailer/head helpers; the Track Card must not show the edited state.

The runner must report the look suite as **unrun** with a clear reason when `BOB_BIN`'s
`bob albums list -f json` capabilities lack `album_track_numbers_v1`. Keep the offline
`--self-test` and `scripts/test-obsidian-track-ui-e2e.cjs` green; update them for the
new fixture path.

Leave the acceptance suite's hand-numbered liked page as it is (step 3 only fixes its
expectation). Keep `numberedLeafTrackFixture` if the acceptance suite still uses it.

### 3. Fix the acceptance numbered expectation

In `scripts/obsidian-track-ui-e2e-acceptance.cjs`, select the numbered H2 whose title
de-numbers to `A One`, for example `/^\d{1,3}\. A One$/` on `cache.headings`, instead of
the first `^1\. ` heading. Then the existing assertions apply to the intended record:

- guard label `Open A One`
- open-record target `eat/a-one#A One`
- opened path `eat/a-one.md`

Do not weaken those assertions.

### 4. Make the narrow, zoom, and print steps measurable

In `scripts/obsidian-track-card-look-e2e.cjs`, collapse the left and right sidebars
before the narrow (360 px) step, for example
`app.workspace.leftSplit?.collapse?.(); app.workspace.rightSplit?.collapse?.()` through
`client.evaluate`, then wait one layout frame. Keep them collapsed through the zoom and
print steps. Before the probe, assert that the note pane is at least 300 px wide so a
layout problem fails with a clear message instead of a token timeout.

The narrow check must still prove the inline fallback (`position: static`) at the narrow
width. If 360 px cannot get Obsidian's note pane below prose's 46rem container
breakpoint, say so in the commit message and choose the smallest emulated width that
does. Keep the breakpoint at 46rem with a 0.85rem gap unless the screenshots show a
multi-digit token clipping. Move toward 54rem only then, and say so in the commit
message.

### 5. Real-Obsidian acceptance on athena

apollo has no Obsidian or xvfb. athena (`ssh athena`) has
`/snap/obsidian/current/app/obsidian`, `xvfb-run`, and node v20, which needs
`NODE_OPTIONS=--experimental-websocket` because the look wrapper spawns the runner
without that flag. athena's installed bob is 0.7.0 and lacks numbering, so supply a bob
built from current bob-cli master:

1. Build with `cargo build --bin bob` in the bob-cli checkout. The binary lands in
   `$CARGO_TARGET_DIR/debug/bob`.
2. Shrink it before copying: `strip -o bob.stripped …` then `zstd -19 -T0`. The raw
   debug binary is about 395 MB and scp times out.
3. Copy it to a fresh `/tmp/<dir>` on athena and decompress it. athena's glibc 2.41 is
   newer than apollo's 2.39, so the binary runs.

Copy the bob-plugins working tree, including uncommitted changes and excluding
`node_modules`, to a fresh `/tmp` directory on athena. For example:
`tar --exclude=node_modules --exclude=.git -cf - . | ssh athena 'tar -x -C /tmp/<dir>'`.
The runners need only node builtins.

Run:

```bash
BOB_BIN=/tmp/<dir>/bob NODE_OPTIONS=--experimental-websocket \
  node scripts/obsidian-track-card-look-e2e.cjs \
  -e /snap/obsidian/current/app/obsidian -r /tmp/<dir>/look.json -o /tmp/<dir>/shots
BOB_BIN=/tmp/<dir>/bob xvfb-run -a node --experimental-websocket \
  scripts/obsidian-track-ui-e2e.cjs --suite acceptance \
  -e /snap/obsidian/current/app/obsidian -r /tmp/<dir>/acc.json -o /tmp/<dir>/acc-shots
```

Required result:

- Look: every check passes in **both** `look-light.json` and `look-dark.json`.
- Acceptance: every `acceptance-numbered-*` check passes. Any other acceptance red must
  reproduce on bob-plugins `5b22721e` (pre-look) or match bob-cli-uw; record it as
  pre-existing rather than fixing it here.

Copy the reports and every PNG back, open and inspect each PNG, and record a one-line
visual verdict per image. Check in particular:

- muted hanging numbers on wide Reading
- inline numbers on narrow, Live Preview, and print
- no clipped `88.` at 200% zoom
- dark-theme contrast
- the card is not in the edited state

Retain the reports, the verdicts, and the screenshots with `/sase_artifact`.

### 6. Docs and gates

- `docs/track-card.md`: state that de-numbering undoes bob's one-backslash escape for
  any token-shaped title (`1\.5 million users`), and that the look suite builds its
  fixtures with real `numbered: true` sync and needs a bob reporting
  `album_track_numbers_v1`.
- If `docs/develop/validation.md` records acceptance runs for comparable suites, add one
  line naming this run (plugin commit, bob-cli SHA, check counts).
- Run `npm run docs:check`. The `bob-ledger-tools.md` 6002/6000-word overage is
  pre-existing and owned by the v5 landing tale; only that budget may stay red. Do not
  grow `bob-ledger-tools.md`.
- Run `npm ci` if `node_modules` is absent, then `npm test`.
  - Required green: `build:check`, docs inventory, and the track-card, track-card-ux,
    bob-articles, note-card-species, album-header, and `test-obsidian-track-ui-e2e`
    scripts.
  - Known reds that may remain: choice-pickers, prose-field-roles (v5 tale),
    write-safety (bob-cli-vh), editor-update and tree-index CPU budgets (bob-cli-um,
    bob-cli-vi).
  - Any other red must be shown to reproduce on clean HEAD before you call it
    pre-existing.
- Keep each hand-edited fragment at or below 1000 lines.

### 7. Deploy

Run `bob plugins sync` (bob-ledger-tools) from the bob-plugins checkout. If it refuses
to overwrite another checkout's deploy, follow that repo's `CLAUDE.md` procedure:

1. `git fetch`, then `git log --oneline HEAD..@{upstream} -- plugins/bob-ledger-tools`.
2. If the protected build has landed, follow "When sync refuses an overwrite" in
   `docs/develop/deployment.md`.
3. If it has not landed and its agent is still running (`sase agent list`, including
   `bob-cli-v5.land--code` on athena), wait for it rather than forcing.

Never pass `-F` on your own. Confirm with `bob plugins list` that bob-ledger-tools is
`synced`. Do not enable `numbered:` on any vault album; the rollout in the epic plan
stays a manual step for Bryan after every host reports `album_track_numbers_v1`.

### 8. Close the epic

1. Run `sase bead epic-symbols bob-cli-va`. The land agent saw no entries; resolve or
   re-key any that appear per the Symvision epic-whitelist policy.
2. Close the epic with a note that summarizes the land agent's verification and this
   tale's results:

   ```bash
   sase bead close bob-cli-va --note "<verification: bob-cli e49923cd/230c837f/9645fe88 + glossary 62d4efb5/fba71ef9 verified, just check green on 9645fe88; plugins 9dfe01d1/e36818b2 plus this tale's de-number fix, look/acceptance real-Obsidian results with artifact refs, bob plugins sync stamp; follow-up triage recorded in the epic's land-triage note>"
   ```

   Never use `--force` to make the close succeed.

3. Run `just symvision` in bob-cli and confirm the whitelist is clean.
4. Set `status: done` in the frontmatter of the epic's plan file,
   `plan:202612/track_section_numbering.md` (the PLAN path `sase bead read bob-cli-va`
   prints).
5. bob-cli-va has no `parent_bead`, so nothing else closes.

## Acceptance

- `trackCardDenumber` recovers the exact source title for every bob-escaped title,
  multi-part tokens included, and leaves unescaped and unnumbered text untouched. Unit
  tests prove it.
- The real-Obsidian look suite passes every check in light and dark, with sidebars
  collapsed for narrow/zoom/print, on bob-owned pages generated by real numbered sync.
  Every screenshot is reviewed and retained.
- Every acceptance numbered check (Edit Guard label, open-record) passes in real
  Obsidian.
- bob-ledger-tools is deployed (`synced`). bob-cli-va is closed, symvision is clean, and
  the epic plan reads `status: done`.
