---
tier: tale
title: Track Card Outline cabinet — the Records cabinet reborn as a prose-style outline
goal:
  'On every Track Card, the old Records cabinet is renamed Outline. It reads and feels
  like the Prose Card''s Outline: quiet numbered rows, faint right-aligned measures, and
  muted italic section ledes. It lists only sections and records; each record''s Notes
  sub-section becomes a faint "N notes" count. Rows jump to their headings, and the
  faint ↗ opens the source record. The cabinet never writes the vault and never spawns
  bob.'
size: medium
decisions:
  stack_slot:
    ask:
      Should the track Outline take the Prose Card's Outline slot, directly above
      Properties (-1)?
    choices:
      floor:
        Outline sits above Properties as on prose cards, so -1 opens it; Tracks moves up
        to -2
      top: Outline keeps Records' slot at the top of the stack (-2); Tracks stays -1
    default: floor
    why: One key opens every outline, and the stack order matches the Prose Card's
    answer: floor
  body_headings:
    ask:
      Should record-internal headings other than Notes (e.g. Draft) also stay out of the
      Outline?
    choices:
      hide:
        The Outline lists only sections and records; every record-internal heading stays
        out
      nest:
        Other record-internal headings stay as quieter rows nested under their record
    default: hide
    why: A row means a chapter member, and a record's insides are one jump away
    answer: hide
  memory_glossary:
    ask:
      Update the Cabinet and Track Card glossary strands to name the track Outline
      cabinet?
    memory:
      - glossary:cabinet
      - glossary:track-card
    default: true
    corrects: Records and Tracks on a [[track-card]]
    answer: true
proposed_by: bbugyi200.athena.1lm.w0.w1
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-09 14:38:12
status: wip
---

# Plan: Track Card Outline cabinet

Source task: `^better-track-records-cabinet` in the Bob vault's `bob.md`. It asks for
two things, plus "look and feel much more like the Outline prose note cabinet":

- Rename the cabinet to **Outline**.
- Stop showing "Notes" sub-sections. Instead, show a note count (when it is above 0)
  next to that record.

Governing decisions:

- `decisions:album-tracks-are-stored-projections`: the track page stays bob-owned and
  byte-for-byte. Everything here is render-time and derived from the metadata cache.
  bob-cli output does not change.
- `decisions:album-subtracks-nest-by-choice-parent`: the Outline mirrors the chapter.
  Own records come first, then each subtrack section with its records, recursively.
- `decisions:cabinets-absorb-catalogs-at-render-time`: the Outline stands in for no
  callout and claims nothing. The Track Card host still owns the `[!track]` header
  claim. Nothing hides without a working card.

## What is wrong today (from the task's screen recording)

The current Records cabinet on `sase_blog_zettel/tracks/section/what.md`:

- Every record and every `### Notes` heading is painted as a tall, full-width **gray
  pill**. The rows are `<button class="bob-track-records-link">`, and Obsidian's generic
  button chrome (`button:not(.clickable-icon)`: background, shadow, fixed height,
  padding) out-ranks the class rule that tried to make the rows transparent.
- `### Notes` / `#### Notes` (and any other record-body heading, such as `#### Draft`)
  becomes its own row. `trackCardMemberRows` (`249ze-track-card-model.js`) defaults any
  heading without a meta link to `kind: "record"`. A Notes heading whose bullets contain
  wikilinks even inherits a wrong ↗ target, `<other record>#Notes`.
- The header summary repeats the card's whole tally dek ("11 zettels · ⚓ 2 anchor · 📎
  8 fold · ✂️ 1 cut · 11 hidden notes"), right under the same numbers in the card's dek.

The Prose Card Outline (`249p-plugin-prose-note-card-outline.js`, CSS
`.bob-prose-note-card-outline-*` in `styles.css`) is the target look:

- Flat `<a role="link">` rows on a three-column grid: number · title · faint measure
  (`≈ 30 words`).
- Indentation comes from `data-depth` padding.
- Muted text that turns normal on hover or focus.
- An optional muted italic one-line summary under the title, with the full text in a
  tooltip.
- No inner scroll and no chrome.

## Where the work lives

All code and docs live in the **bob-plugins** linked repo (open it with `/sase_repo`;
read its `AGENTS.md`), in plugin `bob-ledger-tools`:

- It uses the committed fragment build. Edit `src/` fragments and `styles.css`, then run
  `npm run build`. Never hand-edit `main.js`. Every fragment must stay ≤ 1000 lines.
- Main files:
  - `src/241te-plugin-cabinet-track-records.js`: rows, body, jump.
  - `src/241tb-plugin-cabinet-records.js`: provider registration.
  - `src/240wa-plugin-cabinet-model.js`: kinds table.
  - `src/240wn-plugin-cabinet-defaults.js`: config rules.
  - `src/374h-exports-note-cards.js`: test exports.
  - `styles.css`.
- Leave `trackCardMemberRows` and `trackCardStrictHeadingKind` unchanged: the look
  fragments (`249ze2`, `249zf5`) and the UX fragment (`249zg`) depend on them. Build the
  outline on top of them.

bob-cli changes only its two glossary strands (see Memory). bob-cli's
`docs/reference/plugins/*` is a generated, git-ignored mirror; never edit it.

Identifiers, kind constants, exports, and CSS classes must say _outline_:
`trackOutline*` and `.bob-track-outline-*`, not `trackRecords*` and
`.bob-track-records-*`. Renaming the fragment files themselves is optional; if you
rename them, keep `src/fragments.json` in order.

## Design

### 1. Anatomy: the prose Outline row, verbatim

The Outline body is one flat list (`role="list"`). It has no nested group containers and
no left border rail. Each row is `<a role="link" tabindex="0">`. Bind it with
`propertyCardKitBindKeys` (Enter/Space), exactly as `proseNoteCardBindJump` does, so
that Ctrl+L link hints label every row. Each row uses a four-column grid:

| col | content                                                 | style (match the prose Outline values exactly)                                                  |
| --- | ------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| 1   | number, only on `section_numbers: true` pages           | prose number: tabular-nums, nowrap, muted                                                       |
| 2   | title; a section's lede goes on a second line           | prose title; lede = prose summary: muted italic 0.9em, one line, ellipsis, full text in `title` |
| 3   | measure (see 3)                                         | prose measure: `--text-faint`, 0.9em, tabular-nums, nowrap                                      |
| 4   | `↗` open link (`a.internal-link`, `data-href` = source) | faint; row hover lifts it to muted; its own hover/focus turns it accent                         |

- **Fixed grid placement.** Place every child on an explicit `grid-column` so the title,
  measure, and ↗ land in the same columns whether or not a number exists. On unnumbered
  pages, column 1 collapses to zero width.
- **Indentation.** `data-depth` is the row's outline depth: 1 for top-level rows, +1 per
  enclosing section. Reuse the prose padding steps (depth 2 → 1em, 3 → 2em, …).
- **Row tone.** The row is muted and turns `--text-normal` on hover or focus-visible.
  Use no underline, no background, and no box-shadow. The focus ring is the prose one
  (`2px solid var(--interactive-accent)`, offset −2px).
- **Sharing CSS with prose.** Where a track declaration block would be identical to a
  prose block (row tone and hover/focus, number, measure, summary), add the track
  selector to the existing prose selector list instead of copying values, so the two
  Outlines cannot drift. Put only the four-column grid and the ↗ column in track-only
  rules.
- **No button chrome.** No `<button>` remains in the rows. Add the unit CSS assertions
  in Tests.
- **Accessible name.** `aria-label` is "Jump to <number> <title>", plus ", N notes" when
  there are notes. The ↗ keeps "Open <title> in its source note".

### 2. Rows: only sections and records

Derive the outline rows in the cabinet fragment, for example
`trackOutlineRows(headings, links, frontmatter, listItems)`:

1. Start from `trackCardMemberRows(...)`. It is unchanged and still supplies
   title/number/line/level/occurrence/headingIndex/linkText.
2. Classify each heading with `trackCardStrictHeadingKind`, on **every** page, not only
   numbered ones. That is bob's generated meta line at heading line + 2, column 0:
   - a `/tracks/` link marks a **section**;
   - a `↗`-aliased link marks a **record**;
   - anything else is a **body heading**.
3. Only section and record rows become outline rows.

   > [!decision] body_headings = hide Body headings never become rows. A body heading
   > titled exactly `Notes`, one level below its record, feeds that record's note count.

   > [!decision] body_headings = nest A `Notes` body heading still only feeds its
   > record's count. Every other body heading becomes a quieter row (`data-kind="body"`,
   > `--text-faint`, no number, no ↗, no measure), nested one depth below its record and
   > jumping like any row.

4. **Fail open.** If the strict pass finds no section or record rows on a page that has
   member headings (a hand-edited or old-format page), fall back to today's loose
   `trackCardMemberRows` rows, minus headings titled exactly `Notes`. An odd page then
   still gets an outline rather than an empty cabinet.
5. Build the tree with a section stack, as `trackRecordsMemberTree` does today. Then
   emit the flat row list in document order, with depths.

### 3. Measures: notes on records, members on sections

- **Record rows: "N notes".** Count the top-level list items (Obsidian `listItems` with
  `parent < 0`) whose line falls after the record's `Notes` heading and before the next
  heading of any level. Render `1 note` / `N notes`. Render nothing at 0, so the column
  stays empty. The tooltip reads "N notes on this record".
  - This counts the notes the page shows. `#hide` notes are already left off the page by
    `bob albums sync` (the meta line says "· N hidden notes"). Leaving them out keeps
    the promise that a jump lands on what the count says.
  - Compute every record's count in **one linear merge** over the line-sorted headings
    and `listItems`. Never scan per record.
- **Section rows: "N <plural>".** Count the record rows beneath the section, nested
  subsections included (`1 zettel` / `8 zettels`, from the album's singular/plural nouns
  in `trackCardModel`). This matches how the prose Outline gives umbrella sections a
  measure.
- Measures are plain text in the measure column. Never use chips, badges, or emoji.

### 4. Header: the closed cabinet says what it holds, once

The noun is **Outline**. The summary leads with the count, as the provider contract
requires: `"<count> <plural>"`, plus `" · <S> subtracks"` when the page has section rows
(e.g. `11 zettels`, `37 zettels · 8 subtracks`).

- `count` stays the report member count when known, else the record-row count. Existing
  `open_up_to` semantics hold.
- The `✎ edited` attention stays.
- The full tally dek is no longer repeated; the card's dek already shows it.
- The cabinet is still omitted for empty tracks.

### 5. Stack slot and config

> [!decision] stack_slot = floor Register the track provider under the existing shared
> **`outline`** cabinet kind (noun "Outline", rank 60). No collision: the prose card
> claims `outline` through its fold before providers are asked, and the track provider
> returns null for every species except `track`. The stack becomes Tracks (`-2`),
> Outline (`-1`), Properties (`-0`), which is exactly the Prose Card's Prose → Outline →
> Properties shape.
>
> - Retire the `records` entry from `PROPERTY_CARD_CABINET_KINDS`; nothing else provides
>   it since the album Records cabinet was removed. Leave
>   `PROPERTY_CARD_CABINET_REGION_SPECS` (`[!records]` recognition) alone.
> - In `240wn`, extend the Track Card explicit-rule-only policy from
>   `["records","tracks"]` to `["outline","tracks"]`. Make `records` a legacy cabinet
>   key that normalizes to `outline` (as `article` → `prose` does for card types), so an
>   old `cabinets.track.records: open` keeps working.
> - Tests that borrow `records` as a generic sample kind (ladder, chrome, kit, defaults,
>   perf, records-provider tests) switch to another real content kind with the same
>   intent.

> [!decision] stack_slot = top Keep the provider on the `records` kind (rank 50, `-2`,
> above Tracks), change only that kind's noun to "Outline", and keep the config key
> `cabinets.track.records`. The explicit-rule-only policy stays as it is.

Open/closed stays session-only view state. Bryan's config has no track Outline rule, so
the cabinet starts closed. Do not add one.

### 6. Interaction (unchanged behavior, new rows)

- **Click or Enter on a row.** In Reading, scroll to that exact heading level and
  occurrence (`trackRecordsScrollReading` logic). In Live Preview, move the cursor to
  the heading's source line (`trackRecordsJumpLive` logic).
- **↗.** Opens the source record (or the subtrack, for a section) through
  `trackCardOpenTarget`, with `stopPropagation` so the row does not also jump.
- **Paint key.** Include each row's kind, line, and note count, so a regenerated page
  with new notes repaints the open Outline.
- **Passive.** The cabinet never writes the vault or spawns bob. Its only data is the
  metadata cache (`headings`, `links`, `listItems`), track frontmatter, and the cached
  album report.

### Non-goals

- No bob-cli rendering changes. The page's bytes, `### Notes` headings, and meta lines
  are unchanged.
- No per-record field glyphs (⚓/📎/✂️) in rows.
- No scroll-spy or current-row highlight; the Track Card does no work while scrolling.
- No change to the Prose Card's Outline behavior. The only change there is that shared
  CSS selector lists may gain the track selectors.

## Tests (bob-plugins)

Update `scripts/test-ledger-tools-track-card.cjs`, which currently holds the Records
tests, and add focused cases. Use the fake DOM helpers already in that file.

- **Rows.**
  - A flat page whose records each have a `### Notes` heading with bullets: rows are
    records only, each with the right `N notes`. A record with no notes gets no measure.
  - Nested bullets under a note are not counted.
  - A Notes bullet holding a wikilink to another record produces no row and no stray ↗.
  - A chapter page (own records, then sections with H3 records and `#### Notes`):
    sections carry `N <plural>` counting nested records, depths are right, and numbers
    are right on a `section_numbers: true` page and absent otherwise.
  - A `#### Draft` body heading: absent (`hide`) or a nested quiet row (`nest`), per the
    accepted `body_headings`.
  - Fail-open: a page whose meta lines lack the strict markers still yields loose rows
    without `Notes` rows.
- **DOM.** Rows are `a[role=link][tabindex="0"]`. No `button` appears inside the list.
  The ↗ is a separate `a.internal-link` whose click does not trigger the row jump.
  Enter/Space on a row jumps. `aria-label` includes the note count.
- **Header.** The summary is `11 zettels` (flat) or `37 zettels · 8 subtracks`
  (chapter); `count` is unchanged; `✎ edited` attention is kept; the cabinet is still
  omitted for an empty track.
- **Kind and config.** Per `stack_slot`:
  - The track provider is found under the chosen kind. It returns null for prose and
    other species.
  - On a mixed stack, a prose card still shows its own fold Outline.
  - Numbering gives Tracks `-2` / Outline `-1` (`floor`), or Outline `-2` / Tracks `-1`
    (`top`).
  - Under `floor`, `cabinets.track.records: open` opens the track Outline (legacy
    alias), and broad `all` rules still do not open it.
- **CSS.** The existing selector-presence test checks the new `.bob-track-outline-*`
  selectors. It also asserts that the row rule sets `background: transparent`,
  `border: 0`, and no fixed height, that the depth padding steps exist, and that the
  measure uses `--text-faint`.
- **Paint key.** It changes when a record's note count changes.
- **Perf.** `npm run test:perf` stays green, including
  `test-ledger-tools-track-card-ux-performance.cjs`.

### Real-Obsidian acceptance

Update every e2e reference to the track `[data-cabinet-kind="records"]` panel and to
`-2/-1/-0` keycap order: `scripts/obsidian-track-ui-e2e-floor.cjs`, `-acceptance.cjs`,
`-lib.cjs`, `scripts/obsidian-track-card-look-e2e.cjs`, and the track-card checks in
`scripts/obsidian-cabinets-e2e.cjs`.

Make sure the generated fixtures include:

- a record with several notes;
- a record whose only notes are `#hide`d;
- a record with a `## Draft` body heading.

The **look** suite must open the Outline on the numbered nested chapter and on the
88-record leaf, in light and dark themes. It asserts:

- no `Notes` row;
- a visible `N notes` measure;
- computed row background is transparent;
- no horizontal overflow at the narrow width or 200% zoom.

It saves screenshots of the open Outline. Look at them next to a Prose Card Outline and
fix anything that does not read as the same family.

Run on athena, giving each command a generous timeout:

```sh
npm ci   # only if node_modules is missing or stale
npm run build && npm test && npm run docs:check
BOB_BIN="$(command -v bob)" xvfb-run -a node --experimental-websocket \
  scripts/obsidian-track-ui-e2e.cjs -e /snap/obsidian/current/app/obsidian \
  -r /tmp/track-outline-report.json -o /tmp/track-outline-shots   # all suites
npm run test:e2e:track-card-look   # light + dark
```

If the look suite reports _unrun_ because the installed bob lacks
`album_track_numbers_v1`, say so in the final report. Do not skip it silently.

## Docs (bob-plugins `docs/`)

- **`track-card.md`.**
  - Frontmatter `description`: "Records cabinet" → "Outline cabinet".
  - Replace `## Records cabinet` with `## Outline cabinet`, describing: the rows; the
    note-count and member-count measures; that Notes and body headings are not rows;
    jump and ↗; the header summary; the keycap from the chosen `stack_slot`; and closed
    by default.
  - Fix the later mentions: the empty-track sentence, the Tracks-cabinet config
    paragraph, Numbered headings, and the `floor`, `acceptance`, and `look` suite
    bullets.
- **`cabinets.md`.**
  - The cabinet table: under `floor`, drop the Records row and make Outline "Prose cards
    and the Track Card".
  - The count table: Outline now counts on Track Cards; the prose Outline still has no
    count.
  - The cabinet-key list: under `floor`, add `records` as the legacy spelling of
    `outline`.
  - The "On Track Cards, … ignore the `all` and other broad defaults" paragraph.
  - The absorption paragraph's "On a track page the Records cabinet follows…".
- Run `npm run docs:check`, and the docs inventory regeneration if it reports drift.

## Memory (bob-cli `sase/memory/glossary/`)

Use `/sase_memory_write`, then run `sase memory init`.

> [!decision] memory_glossary Make two edits and change nothing else:
>
> - `glossary/cabinet.md`: change "Records and Tracks on a [[track-card]]" to "Outline
>   and Tracks on a [[track-card]]". Merge the following "Outline on a prose card" into
>   the same clause only if that reads cleaner.
> - `glossary/track-card.md`: change "Records (nesting a section per subtrack on a
>   chapter), Tracks, and read-only Properties cabinets" so that it names an Outline
>   cabinet (sections and records only, with per-record note counts) and lists the stack
>   in the order the accepted `stack_slot` produces.

## Deploy and finish

1. In bob-plugins, run `npm run build`, `npm test`, `npm run docs:check`, and the e2e
   runs above.
2. Run `bob plugins sync` to deploy to the vault. If it refuses an overwrite, follow
   bob-plugins `AGENTS.md`; never pass `-F` on your own.
3. Final report:
   - which `stack_slot` and `body_headings` branches you built;
   - test and e2e results, including any _unrun_ suite;
   - the paths of the light and dark Outline screenshots.

Both repos are committed by the host (bob-plugins for code and docs, bob-cli for the
glossary).
