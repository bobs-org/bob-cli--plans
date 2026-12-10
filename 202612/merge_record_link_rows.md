---
tier: tale
title: Fix duplicate rows in the record Links cabinet
goal:
  Each same-album neighbour appears on one single-line Links row with a clear
  direction-and-count pill.
size: medium
decisions:
  summary:
    ask:
      Should the closed Links header count rows by direction (⇄ 2 · → 1 · ← 1) instead
      of keeping per-direction totals?
    choices:
      partition:
        Header reads ⇄ N · → N · ← N; zero segments drop and the segments sum to the
        rows shown
      totals: Header keeps today's → N · ← M; a two-way neighbour counts on both sides
    default: partition
    why: Each segment names rows the open body shows, so header and body never disagree.
    answer: partition
  order:
    ask:
      Should merged rows be grouped by direction (⇄ rows, then → rows, then ← rows)
      instead of one album walk order?
    choices:
      direction:
        ⇄ rows, then → rows, then ← rows, walk order inside each; the index is untouched
      walk:
        One album walk order across rows; the record-link index gains a per-row walk
        rank
    default: direction
    why:
      The direction pills read as three clean blocks and the per-direction index stays
      untouched.
    answer: direction
proposed_by: bbugyi200.athena.1ls
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-10 06:58:59
status: wip
---

# Fix duplicate rows in the record Links cabinet

## Goal

Bryan's FIX task `^fix-duplicate-record-links` in the Bob vault's `bob.md` (it arrived
in the newest vault sync commit, so `~/bob` may need a pull before it is visible locally
— never edit the vault for this work) says:

> Each linked to/from record in a record's "Links" cabinet should be listed on a single
> line, but we should make it very clear (in a visually appealing way) which direction
> the links are going in and how many there are (i.e. show counts).

His screenshot (`img/20261209_212149.png` in the vault) shows the record "A Gate Is an
OR of ANDs": `LINKS TO · 2` and `LINKED FROM · 2` list the **same two records** ("Plan
Gates Have Five Outcomes", "Plan Mode is a Gate"), each wearing `⇄`. It shows two visual
defects as well:

- The inbound snippet for "Plan Mode is a Gate" wrapped onto its own line as a
  full-width grey pill whose text is clipped on **both** sides ("te Is an OR of ANDs,
  …").
- The `↧` jump buttons and the snippet render as large grey Obsidian buttons instead of
  the cabinet's transparent styling.

Done means: each same-album neighbour appears on exactly one single-line row, with a
direction-and-count pill that makes `→` (this record links to it), `←` (it links to this
record), and two-way links obvious at a glance, plus per direction mention counts; the
header and threshold counts agree with the merged rows; and snippets and jump buttons
render as intended.

## Root cause

All code lives in the linked repo **bob-plugins** (open it with
`sase repo open bob-plugins`, read its `AGENTS.md`). No bob-cli code changes.

- `plugins/bob-ledger-tools/src/242ib-plugin-record-links-model.js` (the shared
  record-link index) correctly returns one row per neighbour **per direction**:
  `{ state, out, in, broken, hiddenCount }`, rows carrying
  `path, title, statusEmoji, group, mutual, visibleCount, hiddenCount, newestDate, positions, hiddenPositions`.
  It stays per-direction.
- `plugins/bob-ledger-tools/src/241tg-plugin-cabinet-links.js` renders those two lists
  verbatim as two lanes (`cabinetLinksProjectionFor` → `cabinetLinksBuildBody` →
  `cabinetLinksBuildRow`). The original design (`plan:202612/record_links_cabinet.md`,
  bob-plugins `18a3f3df`) deliberately chose "Mutual neighbours remain one row in each
  lane"; this task reverses that choice.
- CSS (`plugins/bob-ledger-tools/styles.css`, the `Links cabinet` block near line
  18143): `.bob-cabinet-links-row` uses `flex-wrap: wrap`, so a long snippet wraps to
  its own line. `.bob-cabinet-links-snippet` and `.bob-cabinet-links-jump` are
  specificity (0,1,0) and lose to Obsidian's `button:not(.clickable-icon)` (0,1,1). That
  rule makes buttons `inline-flex` + `justify-content: center` (centred overflow clips
  both ends and defeats `text-overflow: ellipsis`) with a grey fill, shadow, and fixed
  height. The stylesheet already beats that rule elsewhere; see the comments near
  styles.css lines 10764, 11208, and 11519.

Governing decisions: `decisions:cabinets-absorb-catalogs-at-render-time` (Links is a
derived cabinet that stands in for no callout; unchanged here) and
`decisions:record-plus-names-a-sibling` (defines which links are Record Links;
unchanged). The glossary entries for Cabinet, Record Card, and Record Link still
describe the cabinet accurately ("lists same-album outgoing and incoming record links"),
so no memory change is needed.

## Constraints

- `241tg-plugin-cabinet-links.js` is **998 lines**; the build caps hand-edited fragments
  at 1000 (`MAX_FRAGMENT_LINES` in `scripts/build-plugins.mjs`). Split it before growing
  it (step 1).
- Edit `src/` fragments only, run `npm run build`, never hand-edit the generated
  `plugins/bob-ledger-tools/main.js`.
- Keep every existing invariant of the cabinet: never throws, never writes, never spawns
  bob; `applies`/`paintKey` stay synchronous and read no bodies; snippets load lazily
  only after open with one cached read per source and the late-read guards; warm-empty
  mounts nothing while hidden-only and broken-only results still mount; a never-warm
  cold host mounts nothing and a previously warm mount keeps its rows with the quiet
  `updating` stamp; the session-only Show hidden reveal; the per-path subscription
  machinery.
- Keep exported helper names working: tests import them via
  `plugins/bob-ledger-tools/src/374k-exports-cabinet-links.js`. Add any new helper there
  too.

## Steps

### 1. Split the body DOM into its own fragment

Create `plugins/bob-ledger-tools/src/241th-plugin-cabinet-links-dom.js` and list it
directly after `241tg-plugin-cabinet-links.js` in
`plugins/bob-ledger-tools/src/fragments.json`. Fragments share one script scope, so move
these functions verbatim first (same names), then change them in step 3:
`cabinetLinksNewestVisiblePosition`, `cabinetLinksFirstVisiblePosition`,
`cabinetLinksBuildBody`, `cabinetLinksRowLabel`, `cabinetLinksBuildRow`,
`cabinetLinksBuildBroken`, `cabinetLinksFillSnippets`, and `cabinetLinksReadSource`.
Give the new fragment a short header comment in the style of 241tg's. Both fragments
must end at or below 1000 lines.

### 2. Merge the projection into one row per neighbour (241tg)

Extend `cabinetLinksProjectionFor` so the projection carries `rows`, the merged
neighbour list. Keep `out`, `in`, `broken`, `state`, `reveal`, `revision`, `cold`, and
`hiddenCount` as today.

- **Displayed half.** A direction half is displayed when its index row has
  `visibleCount > 0`, or when Show hidden is on (unchanged rule).
- **Merged row.** For each neighbour path with at least one displayed half, build
  `{ path, title, statusEmoji, group, direction, out, in, hiddenOnly, newestDate }`.
  `out` and `in` are the displayed index rows or `null`. `direction` is `"both"`,
  `"out"`, or `"in"` and is derived from the **displayed** halves; do not use the
  index's `mutual` flag, because it also counts hidden edges. `hiddenOnly` is true when
  every displayed half has `visibleCount <= 0`. `newestDate` is the newer of the
  displayed halves' dates. Title, emoji, and group come from whichever half exists (same
  member).
- **Order** follows decision `order`. See the callouts below.
- **Counts.** `count = rows.length` (unique displayed neighbours). This is what
  `applies().count` and the `cabinets.record.links` `open_up_to` threshold use.
  `hiddenOnly` becomes the number of **unique neighbours with at least one hidden-only
  half** (`visibleCount <= 0` in either direction): the neighbours that Show hidden
  would add or change. It feeds `· K hidden` and `Show hidden (K)`.
- **Digest.** Keep the current digest inputs. Direction and order are derived from the
  per-lane digests, so the paint key still changes whenever the merged body would.
- The mount rules stay exactly as today and are expressed with `rows` instead of the two
  lanes: no rows, no broken, and `hiddenOnly === 0` means no cabinet.

> [!decision] order = direction Build `rows` without any index change: first the `out`
> rows (in index order) whose path also has a displayed `in` half (`both`), then the
> remaining `out` rows (`out`), then the `in` rows with no displayed `out` half (`in`).
> Each block keeps the index's walk order.

> [!decision] order = walk In `242ib-plugin-record-links-model.js`, add a numeric `rank`
> (the member's walk index from `state.order`, or `null` when unranked) to each row, set
> in `recordLinkIndexProject` and copied by `recordLinkIndexRowClone`. Keep the fragment
> at or below 1000 lines. Merge `out` and `in` by `rank`, then title, then path: the
> same comparator `sortRows` uses. Add a `scripts/test-ledger-tools-record-walk.cjs`
> assertion that ranks follow the walk order. The existing deep-equal assertions there
> do not compare whole rows, so they stay valid.

### 3. One single-line row per neighbour (241th)

`cabinetLinksBuildBody` renders one `ul.bob-cabinet-links-list` of merged rows with **no
lane headings** (drop `LINKS TO · N` / `LINKED FROM · M`; the header summary already
counts). The `BROKEN · N` section, the Show hidden button,
`propertyCardCabinetBindBodyLinks`, and the lazy snippet fill stay as they are.

Row anatomy, left to right, all on one line:

1. **Direction pill**: `span.bob-cabinet-links-dir` with `data-direction="both|out|in"`,
   fixed width, two slots in fixed positions: out slot
   `span.bob-cabinet-links-count.is-out` reading `→ N`, then in slot
   `span.bob-cabinet-links-count.is-in` reading `← M`. An absent direction renders an
   empty placeholder slot (`.is-empty`, `aria-hidden`, invisible but width-preserving)
   so titles align down the list. `N`/`M` are the half's `visibleCount`, shown even
   when 1. A revealed hidden-only half shows its `hiddenCount` with `.is-hidden` (muted,
   dashed) and a title of "hidden mentions". The pill has `role="img"` plus an
   `aria-label`/`title` in words, for example "Links both ways: this record links to it
   2 times; it links here 1 time", "This record links to it 2 times", or "It links to
   this record 1 time".
2. Status emoji, then the titled `a.internal-link` (unchanged attributes), then the
   group chip (only for a different walk group, as today), then the date for dated
   albums.
3. **Inbound snippet** whenever the row has a displayed `in` half with a visible
   position (`both` and `in` rows): same `button.bob-cabinet-links-snippet` with
   `data-links-snippet`, lazy fill, and click-to-source as today, rendered as muted
   single-line text that fills the remaining width and ellipsises.
4. **`↧` jump** whenever the row has a displayed `out` half with a visible position
   (`both` and `out` rows): same behaviour and aria-label as today, placed last as a
   compact icon button.

Retire the `⇄` glyph after the title and the `×N` multiplier; the direction pill now
carries both. The row is `li.bob-cabinet-links-row.bob-cabinet-links-row-<direction>`
and keeps `data-links-hidden="true"` when the merged row is `hiddenOnly`.

### 4. Header summary (241tg `cabinetLinksSummaryFor`)

Follow decision `summary`. The `· K hidden` and `· updating` suffixes, the broken
attention chip, and `links-broken:N` problems are unchanged.

> [!decision] summary = partition Tally merged rows by `direction`: `⇄ a · → b · ← c`,
> omitting zero segments, so `a + b + c === count`. When no row is displayed
> (hidden-only or broken-only mounts) the lead is `none`, for example `none · 1 hidden`.

> [!decision] summary = totals Keep `→ N · ← M` exactly as today, where `N`/`M` count
> displayed `out`/`in` halves (a two-way neighbour counts on both sides). Only the body
> changes.

### 5. CSS (`plugins/bob-ledger-tools/styles.css`, Links cabinet block)

- `.bob-cabinet-links-row`:
  `display: flex; flex-wrap: nowrap; align-items: center; gap: 0 0.5em; min-width: 0;`
  keep `min-height: 32px`.
- Title link:
  `flex: 0 1 auto; min-width: 0; overflow: hidden; text-overflow: ellipsis; white-space: nowrap`.
- Snippet: use a selector of at least (0,2,1), such as
  `.bob-cabinet-links-row button.bob-cabinet-links-snippet`, so Obsidian's
  `button:not(.clickable-icon)` cannot win. Set
  `display: block; flex: 1 1 0; min-width: 0; text-align: left; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; background: transparent; box-shadow: none; height: auto; padding: 0 0.25em;`
  with muted colour and a hover underline or tint.
- Jump: give it the same specificity bump. Make it a transparent compact icon button
  (keep the 32px hit target), tinted on hover and focus-visible.
- Direction pill: `flex: none`, a two-column inline grid,
  `font-variant-numeric: tabular-nums`, a pill radius, and a fixed min-width so every
  row's pill is the same width. `[data-direction="both"]` gets an accent-tinted joined
  capsule (e.g. `color-mix` with `--interactive-accent`) so two-way rows stand out. Out
  and in slots get distinct quiet hues; `.is-hidden` slots are muted and dashed.
- Keep the `< 28rem` rule that hides snippet and group chip, and update the
  `prefers-reduced-motion` and `forced-colors` rules to cover the pill
  (`border: 1px solid ButtonText`). Check that the result reads well in both light and
  dark themes using theme variables only.

### 6. Docs (bob-plugins)

- `docs/record-card.md` "Record Links cabinet": describe one row per neighbour, the
  direction pill (`→ N`, `← M`, two-way capsule), the header summary per the chosen
  decision, snippets on rows linked from the neighbour, `↧` on rows this record links
  to, and the removal of the lane headings, `⇄`, and `×N`. The threshold sentence now
  counts displayed neighbours (one row each).
- `docs/cabinets.md` count table: Links → "Displayed neighbours (one row each)". Reword
  any other lane wording found by grepping for `lane`, `⇄`, and `LINKS TO`.
- Run `npm run docs:check`.

### 7. Tests (`scripts/test-ledger-tools-cabinets-links.cjs`)

Update the fixture and assertions. In today's `linksWorld`, `eat/a` links `eat/b` twice
(visible), `eat/c` once visibly and once hidden, `eat/d` hidden-only, and `eat/missing`
(broken), and `eat/b` links back to `eat/a`. Add one record that links to `eat/a`
visibly with no back link, giving an `in`-only row, and one neighbour pair whose `in`
half is hidden-only while its `out` half is visible. Then assert:

- Projection for `eat/a`: neighbour paths are unique; `eat/b` is `direction: "both"`
  with `out.visibleCount === 2` and `in.visibleCount === 1`; `eat/c` is `out`; the new
  record is `in`; the block order matches the chosen `order` decision;
  `count === rows.length`; `hiddenOnly` counts unique neighbours with a hidden-only
  half; `applies().count === projection.count`; the summary string matches the chosen
  `summary` decision exactly.
- Reveal: Show hidden adds `eat/d` as a muted `out` row and turns the hidden-half
  neighbour into `both` with an `.is-hidden` in-slot; the count grows accordingly; the
  paint key changes.
- Body: no `LINKS TO` / `LINKED FROM` text; exactly one `li.bob-cabinet-links-row` per
  neighbour (unique `data-href`); the `eat/b` row's pill text contains `→ 2` and `← 1`
  with `data-direction="both"`; `↧` only on rows with an out half and snippet buttons
  only on rows with an in half; no `⇄` or `×` glyph text; `BROKEN · 1`, `not in eat`,
  and `Show hidden (K)` still render; every button and pill has an aria-label naming the
  direction in words.
- Existing snippet, late-read, subscription, threshold, cold-window, footer, and hosting
  tests keep passing; adjust only their lane-specific expectations.
- CSS guard: read `plugins/bob-ledger-tools/styles.css` and assert the Links block sets
  `flex-wrap: nowrap` on rows, and that the snippet and jump rules use the (0,2,1)+
  selectors from step 5. This regression-guards the wrap and centred-clip defects that
  DOM tests cannot see.

### 8. Build, verify, deploy

In the bob-plugins checkout:

```bash
npm ci            # only if node_modules is missing or stale
npm run build
npm run build:check
node --test --require ./scripts/hermetic-bob-env.cjs \
  scripts/test-ledger-tools-cabinets-links.cjs scripts/test-ledger-tools-record-walk.cjs
npm test
npm run docs:check
bob plugins sync
```

Follow bob-plugins `AGENTS.md` if `bob plugins sync` refuses an overwrite: never pass
`-F` on your own. Commit the bob-plugins change as a `fix(record-links): …` stitch. If
any unrelated test fails on an unchanged tree, report it with output rather than masking
it.

## Out of scope

- The record-link index's per-direction contract (except the `rank` field under
  `order = walk`), Record Link resolution rules, and the bob-cli docs.
- A new real-Obsidian look e2e for the Links cabinet. The existing record card e2e needs
  a provenance-pinned `BOB_BIN` and its fixtures feed album sync checks. Bryan reviews
  the deployed look on his Mac after `bob plugins sync`.
- Snippets for rows this record links to (the mention is already in the open note), and
  the date semantics of the `out` half.
