---
tier: tale
title: Day cards hide nav lines whose day links are bare
goal:
  Daily and week notes hide their authored nav and child-links lines and dock the card
  rail whether Obsidian wrote each day link folder-qualified or bare.
size: small
decisions:
  vault_links:
    ask:
      Should the bare day links Obsidian wrote into three vault notes be rewritten to
      the 2026/ form?
    choices:
      keep: Leave them as written; they stay live proof that the card accepts bare links
      repair:
        Rewrite the four links to 2026/YYYYMMDD form; nothing live exercises bare links
    default: keep
    why: Bare links are valid, and Obsidian writes them again after any rename.
    answer: keep
proposed_by: bbugyi200.athena.1lx
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-10 07:59:09
status: wip
---

# Fix daily nav lines that stay visible when their day links are bare

Task: `bob#^fix-next-prev-not-hidden` ("Fix next/prev links that are not hidden in some
daily files (for some reason)!").

## What is broken

On `2026/20261208.md` and `2026/20261209.md`, the Day card does not hide the authored
`prev · W50 · next` nav line, and the card has no docked `‹ Tue 8 · ↑ W50 · Thu 10 ›`
step row (only the `⏮ W49 … W51 ⏭` group row shows). Neighbouring dailies
(`20261207.md`, `20261210.md`) render correctly. The bug report's screen recording
(`vid/20261210_074803.mp4`, `]n` from Dec 7 to Dec 10) shows exactly this.

The broken notes differ from the working ones in one way: their `next` link is bare.

```text
20261207.md  [[2026/20261206|prev]] · [[2026/2026-W50|W50]] · [[2026/20261208|next]]   ← hidden
20261208.md  [[2026/20261207|prev]] · [[2026/2026-W50|W50]] · [[20261209|next]]        ← visible
20261209.md  [[2026/20261208|prev]] · [[2026/2026-W50|W50]] · [[20261210|next]]        ← visible
```

`2026/2026-W50.md` has the same shape in its child-links line
(`[[20261209|Wed 9]] · [[20261210|Thu 10]]`), so its children strip is also affected.

## Why the links are bare (the "for some reason")

Vault git history shows that both new daily notes were briefly renamed to a single
letter and then back:

- Dec 9: `2026/20261209.md` → `2026/k.md` (vault commit `2f229597a`) → back to
  `2026/20261209.md` (`379ce0727`).
- Dec 10: the new note lived as `2026/j.md` (`d0197a432`) → renamed to
  `2026/20261210.md` (`728b8f5a1`).

On each rename, Obsidian's link updater rewrote the inbound links. Going to `k` it wrote
`[[2026/k|next]]`. Going back it wrote the shortest unique form, `[[20261209|next]]`,
not the original `[[2026/20261209|next]]`. Those links are valid Obsidian links.
`]n`/`[n` and the Links footer still resolve them, because they use Obsidian's link
resolution.

The cause of the single-letter renames is not established. It is probably a stray vim
`j`/`k` typed into the inline title of a freshly created note. No Bob plugin code
focuses the title on creation. Investigating it is out of scope here; see step 6.

## Root cause in code

The Day card's title-range recognizer (`propertyCardDayTitleRecognizer`, bob-plugins
`plugins/bob-ledger-tools/src/240h-plugin-property-card-title-range.js`) accepts a
follower line only when `intentionCardIsNavigationLine` returns true. That function
(`plugins/bob-ledger-tools/src/296a-plugin-intention-card-model.js`) resolves each link
with `intentionCardLinkSubject` → `intentionCardLinkPath` →
`intentionCardSubjectForPath` and compares the result's `path` with
`subject.previous/parent/next.path`.

`intentionCardLinkPath` already expands Obsidian's bare period stems: `2026-W50` →
`2026/2026-W50.md` and `2026-Q4` → `2026/2026-Q4.md`. It has no rule for a bare day
stem, so `20261210` becomes `20261210.md`. `intentionCardSubjectForPath` only accepts
days as `YYYY/YYYYMMDD`, so it returns `null`. The path comparison fails, and the line
is not recognized as a nav line. As a result:

- the title range stops after the H1, so the nav line stays visible
  (`propertyCardTitleSourceRangeFromLines`);
- `intentionCardRailModel` finds no nav line and returns `null`, so the step row
  disappears. A derived row is also suppressed because the body holds a written
  `prev`/`next` link;
- Reading mode's DOM sweep (`296b-plugin-intention-card-dom.js`, which resolves
  `data-href` through the same `intentionCardLinkSubject`) and `intentionCardPlacement`
  stop at the same line.

This was reproduced at planning time against the current Bob Ledger Tools build, using
the test harness's `helpers`, on `2026/20261209.md` with two blank lines after the
frontmatter:

- with `[[2026/20261210|next]]`, `intentionCardIsNavigationLine` returns `true`, the
  title range is lines 5–7, and a rail docks;
- with `[[20261210|next]]` it returns `false`, the range is lines 5–6 (the nav line is
  left out), and there is no rail;
- the `2026-W50.md` child-links line with two bare day links fails
  `intentionCardIsChildLinksLine`;
- `2026/20261231.md`'s `next.path` is `2027/20270101.md`, and
  `intentionCardSubjectForPath("2026/20261399.md")` is `null`.

`intentionCardLinkSubject` is the only caller of `intentionCardLinkPath`. All the
consumers above go through it, as does the group rail's `intentionCardTargetState` in
`296ca`. So one resolver fix repairs every surface.

## Governing decisions

No recorded decision governs daily nav-line recognition (decisions roster checked). The
fix changes render-time recognition only and never vault bytes. This matches the card
contract in bob-plugins `docs/intention-card.md`: "Note bytes never change".

## Changes (all in the `bob-plugins` linked repo — open it with `/sase_repo`)

Read bob-plugins `AGENTS.md` first. Bob Ledger Tools uses the committed source build:
edit `src/` fragments, run `npm run build`, and never hand-edit `main.js`.

### 1. Resolve bare day stems — `plugins/bob-ledger-tools/src/296a-plugin-intention-card-model.js`

In `intentionCardLinkPath`, beside the existing bare week/quarter rules, map a bare
8-digit day stem (with or without a trailing `.md`) to its year folder:

```js
const day = /^(\d{8})(?:\.md)?$/i.exec(path);
if (day) return day[1].slice(0, 4) + "/" + day[1] + ".md";
```

- Put it before the generic `.md` fallback. It must not change folder-qualified paths,
  `all_time`, bare years (`2026`), weeks, or quarters.
- Also let the existing bare week/quarter rules accept an optional trailing `.md`
  (`2026-W50.md` → `2026/2026-W50.md`). That way every bare calendar stem is treated the
  same whatever link form Obsidian wrote.
- Do not validate the date here. `intentionCardSubjectForPath` already rejects
  impossible dates (`20261399`) and folder/year mismatches through
  `intentionCardDateParts`, so no new false positives appear.
- Keep the function pure (no `app`/`metadataCache`). Accepted limitation, the same one
  weeks already have: if a second `YYYYMMDD.md` existed outside its year folder, the
  model would still read the bare link as the daily.
- Do not canonicalize rail targets. `intentionCardRailDayItem` keeps the authored link
  target (`20261210`); clicking still resolves through Obsidian, and the docs say
  "Targets come from the nav line's own links."

### 2. Regression tests

Add cases to `scripts/test-ledger-tools-intention-card-title-block.cjs` (the `census`
helper already builds the subject, recognizer, range, and rail):

1. **The real regression shape.** Mirror the head of the vault's `2026/20261209.md`:
   frontmatter, two blank lines, `# 2026-12-09 Wed`, a blank line, then
   `[[2026/20261208|prev]] · [[2026/2026-W50|W50]] · [[20261210|next]]`, then the
   `- [x] #task [[gtd_daily]] … ^gtd` line. Assert:
   - the range spans the H1 through the nav line and stops before the task line;
   - `rail.prev` / `rail.parent` / `rail.next` dock with labels `Tue 8` / `W50` /
     `Thu 10`;
   - `rail.next.target === "20261210"`, the authored target.
2. **Every bare variant on the existing `DAY` fixture.** Cover a bare `next`, a bare
   `prev`, all three links bare
   (`[[20261119|prev]] · [[2026-W47|W47]] · [[20261121|next]]`), a `.md`-suffixed bare
   stem, and the two-link `prev · next` form with bare links. Each must be recognized.
3. **Year boundary.** `2026/20261231.md` with `[[20270101|next]]` docks a rail, so the
   bare stem resolves into `2027/`.
4. **Still rejected.** These must stay visible with no rail: a bare stem naming the
   wrong day (`[[20261122|next]]` on Nov 20), an impossible date (`[[20261399|next]]`),
   and the legacy `prev | day | next` shape (existing census case).
5. **Week children.** A week note whose child-links line mixes `2026/YYYYMMDD` and bare
   `YYYYMMDD` targets (the `2026-W50.md` shape) is recognized as the children line, and
   `rail.children` has all 7 chips.

In `scripts/test-ledger-tools-intention-card.cjs`, add an `intentionCardPlacement` case.
It should show the card's insert line skipping a bare-link nav line. Optionally, if the
harness makes it cheap, add a Reading-mode DOM case: the existing "Reading mounts …
hides the H1 and nav" test, with a `data-href="20261121"` link.

### 3. Docs — `docs/intention-card.md`

In "Docked rail", add one sentence: nav-line links are recognized in any link form
Obsidian writes for the same note. That covers folder-qualified (`2026/20261121`), bare
(`20261121`, as Obsidian writes after a rename), and an optional `.md`. Keep the
existing note that unrecognized shapes (`prev | day | next`) stay visible.

### 4. Version bump and generated docs

Patch-bump `plugins/bob-ledger-tools/manifest.json` (read the current version; it was
`1.187.19` at planning time). Then run `npm run docs:gen` so `docs/bob-ledger-tools.md`
and `docs/index.md` pick up the new version.

### 5. Build, validate, deploy

From the bob-plugins checkout:

```bash
npm ci                     # only if node_modules is missing or the lockfile changed
npm run build
node --test --require ./scripts/hermetic-bob-env.cjs \
  scripts/test-ledger-tools-intention-card-title-block.cjs \
  scripts/test-ledger-tools-intention-card.cjs \
  scripts/test-ledger-tools-property-card-title-ownership.cjs
npm run test:unit
npm run validate
npm run docs:check
bob plugins sync           # follow AGENTS.md if sync refuses; never pass -F on your own
```

All must pass before you finish. Report any failure you did not cause verbatim, and do
not paper over it.

### 6. File the rename follow-up

Use `/sase_new_task` to file one `bug` task bead (size `large`, root cause unknown). In
it, record that new daily notes were renamed to a single letter right after creation:
`2026/k.md` on 2026-12-09 (vault commits `8633f90c1` → `2f229597a` → `379ce0727`) and
`2026/j.md` on 2026-12-10 (`d0197a432` → `728b8f5a1`). Each rename makes Obsidian
rewrite inbound day links to the bare form. Suspected cause: a vim `j`/`k` keypress
landing in the focused inline title of a freshly created note. Investigate which
creation path focuses the title.

> [!decision] vault_links = repair After the fix is deployed, rewrite the four bare
> links back to the folder-qualified form: `[[20261209|next]]` in `2026/20261208.md`,
> `[[20261210|next]]` in `2026/20261209.md`, and `[[20261209|Wed 9]]` /
> `[[20261210|Thu 10]]` in `2026/2026-W50.md`. Edit only those link targets and keep
> their labels. Follow the Bob vault note conventions in the `obsidian` reference memory
> (read it with `/sase_memory_read`) for how vault edits are synced.

## Verification

- The census tests in step 2 use the exact text of the broken vault note, so they
  reproduce the bug before the fix and pass after it. Run them once against the unfixed
  resolver and confirm the new regression cases fail there.
- After `bob plugins sync`, confirm the deployed `bob-ledger-tools` manifest in the
  vault shows the bumped version. Bryan's visual check on the Mac should show:
  `2026/20261208.md` and `2026/20261209.md` have no visible nav line, with the
  `‹ Tue 8 · ↑ W50 · Thu 10 ›` step row docked like `20261207.md`; `2026/2026-W50.md`
  hides its child-links line and shows all seven day chips.

## Out of scope

- bob-cli. No Rust code recognizes daily nav lines. The daily template and bob-cli's
  period migration already write folder-qualified links.
- Preventing or reverting Obsidian's shortest-path link rewrites. That is Obsidian
  behaviour; the card now tolerates it.
- The single-letter rename itself (filed in step 6).
