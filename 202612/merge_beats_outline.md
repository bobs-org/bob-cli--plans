---
tier: epic
title: Merge Beats into the Outline cabinet, with Align and album links
goal: "On a bound prose note, one Outline cabinet shows the authored heading tree with
  album section coverage and beats folded in. It links to its album, and the album links
  back. `gB` / `bob prose align` lines the album's section choices up with the post's
  headings in a previewed, undoable write that touches only the album, never the post.

  "
decisions:
  heading_stubs:
    ask:
      Should Align ever insert empty heading stubs into the post, after this album-only
      v1?
    choices:
      never:
        v1 and later stay album-only; album-only rows offer a jump and Copy heading
        skeleton
      follow_up:
        v1 stays album-only; align-sheet proposes a stub task gated on a new decision
        record
    default: never
    why:
      prose-albums-bind-one-authored-note rejects generated headings; no section lacks
      one today
    answer: never
  retire_beats:
    ask:
      Stop mounting the standalone Beats cabinet on hosts that can paint the merged
      Outline?
    default: true
    why:
      painting one spine twice is the bug; gb, the placed pill, and the Beats sheet all
      stay
    answer: true
  caret_beats:
    ask:
      Should opening Outline auto-expand the caret section's beats instead of a compact
      TOC?
    default: false
    why:
      a 10-beat auto-expansion breaks the one-line-per-section scan; rows expand on
      demand
    answer: false
  reorder:
    ask: May v1 Align reorder or reparent existing section choices to follow the post?
    default: false
    why:
      reparenting moves track pages; structure changes stay explicit Schema Card
      gestures
    answer: true
  glossary_update:
    ask:
      Update the Prose Card, Cabinet, and Prose Album glossary notes for the merged
      Outline?
    memory:
      - glossary:prose-card
      - glossary:cabinet
      - glossary:prose-album
    default: false
    answer: true
phases:
  - id: align-model
    title: Align planner and report contract (bob-cli)
    depends_on: []
    size: medium
    description: "align-model: add heading levels to PostOutline, a pure align planner
      beside match_sections, additive report fields (unmatched_headings, align pending
      and order drift, missing-section insert lines), and the shared heading-words
      fixture.

      "
  - id: align-cli
    title: bob prose align command and prose_align_v1 (bob-cli)
    depends_on:
      - align-model
    size: medium
    description: "align-cli: preview-by-default command with per-item action overrides,
      a guarded album-only write through the existing albums-update transaction, the
      capability, the Command Mode row, docs, and integration tests including
      idempotence and unchanged post bytes.

      "
  - id: heading-parity
    title: Plugin heading-words parity (bob-plugins)
    depends_on:
      - align-model
    size: small
    description: "heading-parity: make beatsHeadingWords byte-identical to Rust
      heading_words, tested against the fixture copied from bob-cli, and route every
      plugin heading-to-choice pairing through it.

      "
  - id: album-links
    title: Album link on Outline and the album's way back (bob-plugins)
    depends_on: []
    size: small
    description: "album-links: a Ctrl+L-hintable album link in the Outline cabinet
      header trail, a linked album title in the Beats sheet header, and an Album Card
      prose strip linking back to the post, all from existing prose_albums_v1 data.

      "
  - id: merged-outline
    title: Merged Outline cabinet (bob-plugins)
    depends_on:
      - align-cli
      - heading-parity
      - album-links
    size: medium
    description: "merged-outline: capability-gated Outline that paints headings,
      coverage states, and per-row beats in document order, keeps today's layout as the
      fallback, and retires the Beats cabinet on capable hosts with its config key kept
      as an alias.

      "
  - id: align-sheet
    title: Align sheet, gB, and Align entry points (bob-plugins + vault vimrc)
    depends_on:
      - merged-outline
    size: medium
    description:
      "align-sheet: keyboard-first Align sheet driving bob prose align, the gB mapping,
      palette and Command Mode entries, the Outline header and Album Card Align chips,
      Undo through inverse ops, docs, and the e2e extension."
proposed_by: bbugyi200.athena.research.6q.plan
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-14 20:28:07
status: wip
---

- **PROMPT:**
  [prompts/202612/merge_beats_outline.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/merge_beats_outline.md)

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                                          | Why                                                                                                                                                             |
| ------------ | ----------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| derives-from | research:202612/outline_beats_merge/outline_beats_merge__final.md | Consolidated five-report research for bob.md#^merge-beats-outline; its BUILD verdict, requirement reframing, and recommended solution are this plan's baseline. |

<!-- sase:links:end -->

# Plan: Merge Beats into the Outline cabinet

Task: `~/bob/bob.md` `^merge-beats-outline`. This plan builds what the consolidated
research report (`research:202612/outline_beats_merge/outline_beats_merge__final.md`)
recommends. It changes bob-cli (this repo), bob-plugins (linked repo), and one line of
the vault's `obsidian_vimrc.md`. Plugin phases open bob-plugins with `/sase_repo`
(`sase repo open bob-plugins`), read its `AGENTS.md`, edit `src/` fragments only, run
`npm run build`, `npm test`, and `npm run docs:check`, and finish with
`bob plugins sync` (following that repo's sync-refusal rules).

## The problem in one paragraph

On `sase_blog_contents`, the Prose Card shows the same 14-section spine twice. The
**Beats** cabinet has numbered sections, `placed/active`, and a parked footer. The
**Outline** cabinet has numbered sections, `to write`, and `≈ N words`. Neither shows
the other's facts: Beats has no word counts and hides post-only headings, and Outline
has no beats and drops the preamble. Neither links to the album. Keeping album section
choices in step with the post's headings is manual bookkeeping today: bob reports drift
but never fixes it, and `albums update` is a JSON-input command that Command Mode
excludes.

## Baseline adopted from the research (requirement adjustments, called out)

The report's verdict is **BUILD, with the requirements reframed**. This plan adopts its
adjustments as given and does not reopen them:

1. **Headings match album _section choices_, and records show up as per-section beat
   counts.** The task says "records". One heading is never one record: the album has 71
   active beats across 15 choices, and umbrella sections have 0 direct beats. Align
   never creates records and never marks a beat placed because a heading exists
   (`decisions:placement-facts-live-on-the-record`).
2. **"Sync" becomes "Align", previewed, and applied on Enter.** In this vault "sync"
   already means regenerating a bob-owned projection (`bob albums sync`). A run with
   nothing to change writes nothing.
3. **v1 writes the album only, and the post's bytes never change**
   (`decisions:prose-albums-bind-one-authored-note`: bob "writes zero bytes" into the
   note, and generated headings are a named rejected alternative). See `heading_stubs`.
4. **Post-only headings become data.** `match_sections` iterates album choices only, and
   `docs/records.md` says "Extra headings are never reported". Without this data the
   three-way mark the task asks for is impossible.
5. **Row states go beyond the task's three:** matched, preamble, post-only, album-only,
   matched umbrella with 0 direct beats (shown as a dimmed descendant rollup), and
   duplicate/ambiguous (flagged, never painted twice). Every state has a text label, not
   only a color.
6. **Only the Beats _cabinet_ retires.** `gb`, the Beats sheet, the `📇 N/M placed`
   pill, record-row actions, Undo, and the stranded-folds flow all stay. See
   `retire_beats`.
7. **Mismatches are quiet info, never warnings.** Planning a section before writing it
   is legitimate, and so is writing prose with no beats.
8. **No reorder or reparent of existing choices in v1.** Align only discloses drift. See
   `reorder`.
9. **The opening shows up as a `¶ Intro` row**, with words and beats.
10. **Rust owns matching and merged order; the plugin paints.** The plugin's
    `beatsHeadingWords` is fixed to byte-parity anyway, because it still finds headings
    in the live buffer.

## Where this plan departs from or sharpens the report

I verified every load-bearing claim against bob-cli `2f5437d2f` and bob-plugins
`22e43ec8`. The code matched the report. These are refinements, not reversals:

- **`PostHeading` has no heading level.** `post_outline` keeps only `(line, text)`.
  `section_model`'s `Heading` already carries `level`, so align-model adds it to
  `PostHeading`.
- **`bob prose` also has `list`** (the report omitted it). `align` still sorts first.
- **No `--stdin` live-buffer preview.** The sheet saves the post before it previews.
  Preview and write then read the same saved bytes, and the preview's `expect` token
  covers both the album schema fingerprint and the post hash. This removes the
  mixed-revision risk (report §6) instead of managing it.
- **Per-row choices travel to the CLI as `-a ID=ACTION` / `-d ID=TEXT`.** The plugin
  never composes album ops itself, so one implementation decides what each action
  writes.
- **Process-free painting.** The report carries the pending Align count, each post-only
  heading's inferred parent and depth, and each album-only section's insertion line, so
  the cabinet paints from caches and never spawns a process.
- **The capability ships with the command.** align-model adds the report fields
  additively but does not advertise anything. align-cli advertises `prose_align_v1` in
  the same change that adds `bob prose align`, so a daily-train cut between the two
  phases cannot promise a missing command.
- **Album-side links move earlier.** The header album link, the Beats-sheet title link,
  and the Album Card prose strip need only existing `prose_albums_v1` data, so
  album-links ships without waiting on the CLI. The task asks for the connection "from
  both ends".
- **Five-decision cap.** The plan schema allows five decisions, so four open questions
  are embedded and the rest are fixed below with the report's defaults.

## Fixed choices (open questions not embedded as decisions)

- **Record correspondence (Q2):** section choices plus beat counts satisfy
  "corresponding record note". All five research reports agreed.
- **No new `bob albums check` finding (Q4).** JSON, the cabinet badge, and the align
  preview already surface post-only headings. An info-level `album_prose_heading_extra`
  is a follow-up if check parity is wanted.
- **Description for a choice added from a heading (Q6):** the section's `> [!summary]`
  callout text if present (reuse the existing prose summary reader), otherwise an
  explicit `null`. `d` in the sheet edits it
  (`decisions:album-fields-carry-descriptions`,
  `decisions:album-choices-carry-descriptions`).
- **Names (Q8):** `bob prose align` and `gB` (verified free, Shift-sibling of `gb`).
- **`Ctrl+,` bound-pair hop (Q9):** skipped. The two header links give a one-gesture
  round trip.

## Governing decisions

| Decision                                                                                           | What it requires here                                                                                                                               |
| -------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| `decisions:prose-albums-bind-one-authored-note`                                                    | No bytes into the post and no back-pointer. Drift is fixed only on the album side.                                                                  |
| `decisions:prose-notes-are-owned-prose`                                                            | The post stays author-owned. Align never adds structure to it.                                                                                      |
| `decisions:placement-facts-live-on-the-record`                                                     | Coverage is never inferred from headings. Beat rows keep today's guarded record writes.                                                             |
| `decisions:album-subtracks-nest-by-choice-parent`, `decisions:album-tracks-are-stored-projections` | Choice parents are the one outline. New choices reach track pages only through the existing `bob albums update` → `bob albums sync` path.           |
| `decisions:album-editor-reorders-stay-among-siblings-structure-changes-are-explicit`               | Align never reparents or reorders existing choices (`reorder`).                                                                                     |
| `decisions:album-fields-carry-descriptions`, `decisions:album-choices-carry-descriptions`          | Every `choice.add` carries a description or an explicit `null`.                                                                                     |
| `decisions:cabinets-absorb-catalogs-at-render-time`                                                | The merged cabinet is a render-time view. Nothing hides without a working cabinet, and the fallback is today's exact layout.                        |
| `decisions:q-and-ctrl-bracket-mirror-esc`                                                          | The Align sheet closes on Esc, `q`, and `Ctrl+[`.                                                                                                   |
| `decisions:bob-cli-releases-ride-a-daily-train`, `decisions:release-bumps-merge-back`              | Additive contract with no `!`. Never edit the `Cargo.toml` version or `CHANGELOG.md`. Plugin work is capability-gated and never waits on the train. |

## The contract (bob-cli)

### Report additions (`albums[].prose`, only when `state: ready`)

- `unmatched_headings[]`: `{line, text, level, parent, depth, action}`, in document
  order. `parent` is the inferred choice key (or `null` at the root). `action` is the
  planner's default (`add` or `skip`).
- `sections[].heading.level` on matched sections. `sections[].heading.insert_line` on
  `missing` sections: the line before which a heading would go (computed, never
  written).
- `align: {pending, order_drift}`. `pending` counts items whose default action writes;
  it drives the `⇄ Align N` chip.
- Capability `prose_align_v1` (advertised in align-cli). `prose_albums_v1` keeps its
  meaning. There is no `schema_version` bump.

### Planner items

| Item (`id`)                              | When                                                                                                    | Default                                                                                                                                                                                                            | Alternatives                                                                                 |
| ---------------------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------- |
| Post-only heading (`h<line>`)            | heading at or above album depth                                                                         | `add` → `choice.add` (label = heading with its number and inline markup stripped; parent = nearest enclosing matched-or-added heading; position from document order among siblings; description per Fixed choices) | `skip`; `map:c:<key>`; `relabel:c:<key>`                                                     |
| Deep post-only heading (`h<line>`)       | level deeper than the deepest matched level (with no matches: deeper than the shallowest level present) | `skip`                                                                                                                                                                                                             | `add`                                                                                        |
| Rename pair (`p:<key>`)                  | exactly one post-only heading and one album-only choice in the same parent slot, adjacent in order      | `relabel` → `choice.set label` (key, emoji, records, and track paths unchanged)                                                                                                                                    | `map` (a `prose.sections` exception); `split` (add plus leave)                               |
| Album-only choice (`c:<key>`)            | no heading matches                                                                                      | `leave` (shows `insert_line`)                                                                                                                                                                                      | `preamble` (only if nothing else maps there); `remove` (only with 0 records and no children) |
| Stale or redundant exception (`x:<key>`) | a `prose.sections` entry whose words now equal the label, or name no heading                            | `clean`                                                                                                                                                                                                            | `leave`                                                                                      |
| Key collision (`h<line>`)                | the new label's path-safe key already exists                                                            | `skip` (cannot write)                                                                                                                                                                                              | `map:c:<key>`                                                                                |

Disclosures carry no action: `order_drift` (matched choices out of heading order or
nesting; the fix names the Schema Card), `duplicate_heading` (the later occurrence of
the same words), and `ambiguous_mapping`. Every `prose.sections` change folds into one
`prose.set` carrying the full resulting map. Parents are added before their children.

### `bob prose align NOTE`

- `NOTE` is the prose note (path or stem) or its bound album's stem. Options are sorted
  and each has a short alias: `-a, --action ID=ACTION` (repeatable),
  `-d, --describe ID=TEXT` (repeatable), `-e, --expect TOKEN`,
  `-f, --format human|json`, `-s, --section SECTION` (choice key or heading words;
  narrows to that subtree), `-w, --write`. Help has examples, and the human output is
  colored (`cli_rules.md`).
- **Preview by default.** `-w` re-reads the note and the album, refuses with
  `align_stale` if the `-e` token no longer matches, then sends one envelope
  (`{schema_version: 1, expect: <album fingerprint>, ops}`) through the existing guarded
  `albums::update::run::run_standalone` path. It reports that path's `inverse_ops`.
  Conflicting actions (two items claiming one choice) are refused with
  `align_action_conflict`.
- JSON:
  `{schema_version, ok, state: aligned|plan|applied|held|refused, album, note, expect, items[{id, kind, action, actions, summary, heading?, choice?, parent?, position?, description?, insert_line?}], disclosures[{code, message, fix, line?}], ops, update}`.
- Exit codes mirror `bob prose cues`: 0 for aligned, plan, or applied; 2 for a held or
  unbound note, a refusal, or a stale token.

## The plugin view

**Closed header:** `Outline · 14 sections · 5 of 71 placed`, then the album link
(`📇 <album title>`, in the header _trail_, because the noun sits inside the toggle
`<button>`), then `⇄ Align N` only when N > 0.

| Row state                         | Display                                                     | Actions                                                                                                    |
| --------------------------------- | ----------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| Matched, with beats               | `1. What is SASE? · to write · 0/10 ▸`                      | title jumps to the heading; the chevron or count expands existing `241tm` beat rows (guarded writes, Undo) |
| Matched umbrella, 0 direct beats  | dimmed descendant rollup `(0/40)`                           | children stay; no nudge                                                                                    |
| Preamble                          | `¶ Intro · ≈ 210 words · 0/2`                               | jumps to the opening                                                                                       |
| Post-only                         | `not in album` badge, `—` beat column                       | Align offers _Add section_; no warning hue                                                                 |
| Album-only                        | muted `no heading yet`, `◌` gutter, beat count plus chevron | beats stay workable; jump goes to `insert_line`; _Copy heading skeleton_                                   |
| Duplicate / ambiguous             | `⚠ needs matching` on the later occurrence                  | beats are never painted under both                                                                         |
| Held binding / cold or stale data | plain outline plus `⚠ held` / updating stamp                | never shows missing data as zero beats                                                                     |

**Open state:** a compact one-line-per-section TOC with a "you're here" accent on the
caret's section (`caret_beats`). The parked line (`Parked · 2 seeds · 3 cut`) routes to
the sheet. A `Needs a fix` strip appears when `attention` is non-empty, and prose
Findings stay last.

> [!decision] caret_beats On open, the caret section's beat rows start expanded. Every
> other row stays a one-line TOC entry, and the accent still marks the caret's section.

## Phases

### align-model — Align planner and report contract (bob-cli)

- Add `level` to `PostHeading` (`src/native/prose/post_outline.rs`) from
  `section_model`'s heading level. Update any `PostHeading` literals in tests.
- New pure module `src/native/albums/prose_align.rs`. Its inputs are the same as
  `PlanInput`, plus per-choice record counts and child lists. It reuses `match_sections`
  (expose which heading indices each match claimed: first plus repeats) and
  `heading_words`. It computes the items, disclosures, inferred parent and depth,
  sibling positions, and insertion lines described above, along with label→key
  pre-checks using the same key function `choice.add` uses. `choice.add` / `choice.set`
  / `prose.set` semantics (position meaning, whether `sections` replaces the whole map,
  whether a parent can be added earlier in the same envelope) must be read from
  `src/native/albums/update/` and honored, not assumed.
- Wire the additive report fields into `ProseProjection::to_json`
  (`src/native/albums/prose_report.rs`). Do **not** add a capability string yet.
- Add a shared fixture `tests/fixtures/prose/heading_words.json` (input → expected
  words). Cover section numbers, apostrophes (`'`, `’`, `ʼ`), markdown links, footnotes,
  wikilinks with and without aliases, trailing `^block-id`, inline code and emphasis,
  emoji with U+FE0F, keycap digits, an NFKC-only character such as `ﬁ`, non-Latin
  letters and combining marks, and an empty result. Add a Rust test that asserts
  `heading_words` against it.
- Unit tests: extra headings at and below album depth; parent and position inference
  (including a nested post-only under a post-only parent); duplicates; the rename-pair
  heuristic (it fires only for a lone pair); stale and redundant exceptions; key
  collisions; umbrella sections; a fresh album with no matches; the `sase_blog_contents`
  shape (all matched → zero pending).
- Done when `just` checks pass (fmt, clippy, tests) and the report JSON for a matched
  album is unchanged apart from the new additive keys.

> [!decision] reorder `order_drift` becomes one explicit `s:structure` item with default
> `skip`. When it is chosen, it emits `choice.move` (siblings) and `choice.set parent`
> ops that make choice order and nesting follow the headings. The preview names every
> destination and the track pages that move. The sheet shows it last, behind a confirm
> line.

### align-cli — `bob prose align` command and `prose_align_v1` (bob-cli)

- Add the `align` subcommand to `src/native/prose/cli.rs` with the contract above. The
  `-w` path goes through `run_standalone`; never write the post.
- Resolve `NOTE` as a prose note first, then as an album stem with a `prose:` block. A
  note fed by two albums is held, and so is the command.
- Advertise `prose_align_v1` in `src/native/albums/report.rs`.
- Command Mode: add a `reads(...)` row in `src/native/catalog/table.rs` ("Align outline
  (preview)", slots like `prose-cues`). Applying happens in the sheet or from a terminal
  with `-w`.
- Docs: update `docs/records.md` "Heading alignment" (drop "Extra headings are never
  reported"), "The `prose` object" (new keys), and the capability list. Regenerate CLI
  reference and help with `just docs-gen`, then run `just docs-check`.
- Integration tests (`tests/cli/albums_prose.rs` or a new `tests/cli/prose_align.rs`):
  preview JSON and human output; `-w` adds a section with parent, position, and
  description; **idempotence** (align, then align again, yields zero items and an
  unchanged album); **post SHA-256 unchanged** after every write; replaying
  `inverse_ops` through `bob albums update` restores the schema bytes exactly;
  `align_stale` after editing the post or the album between preview and write; `-a`
  overrides (skip, map, relabel, remove refused with records); `-s` narrowing; held
  binding and unbound note exit 2; album-stem target.
- No `Cargo.toml` version or `CHANGELOG.md` edits. The change is additive, so no `!`
  marker.

### heading-parity — Plugin heading-words parity (bob-plugins)

- Rewrite `beatsHeadingWords`
  (`plugins/bob-ledger-tools/src/241tl-plugin-beats-model.js`) to mirror Rust
  `heading_words` step for step:
  - strip section numbers with the same rule as `strip_section_number`
  - remove a trailing ` ^block-id`
  - replace `[text](url)` with its text and drop `[^n]`
  - strip inline markup and wikilinks the way `strip_inline_markup` does
  - use NFC (not NFKC)
  - apostrophes `' ‘ ’ ʼ` join words unless followed by U+FE0F or U+20E3
  - a character followed by U+FE0F or U+20E3 becomes a space
  - keep `[\p{Alphabetic}\p{N}]` (Rust `is_alphanumeric`; not `\p{L}`)
  - `toLowerCase()` (not locale-sensitive)
  - collapse whitespace
- Copy `tests/fixtures/prose/heading_words.json` from bob-cli into the plugin's tests
  with a header naming its source path, and assert every case.
- Find every other plugin place that pairs headings with choices by words, for example
  `beatsSectionLine` and the Schema Card prose model, and route it through the one
  function.
- Rebuild, test, and `bob plugins sync`.

### album-links — Album link on Outline and the album's way back (bob-plugins)

- In the Outline cabinet (`249p-plugin-prose-note-card-outline.js`, via the cabinet
  chrome `extras` → `.bob-cabinet-trail` in `240wk-plugin-cabinet-chrome.js`), add
  `<a class="internal-link bob-cabinet-album-link" href="<album path>" data-href="<album path>">📇 <album title></a>`
  when a `prose_albums_v1` album feeds the note. The link is visible while the cabinet
  is collapsed.
  - Clicks `preventDefault` and `stopPropagation` (no toggle) and open the album.
  - Mod-click opens a new tab, and hover preview works.
  - Keep `overflow: visible` on the head so `mrj-jump-to-link`'s badge (appended inside
    the `<a>`) is not clipped.
- Make the Beats-sheet header's album title the same kind of link.
- Album Card: add a compact prose strip above Schema:
  `📝 Feeds <note title> · 5/71 placed`, where the title is an `internal-link` to the
  post. It reads the same cached report the Schema Card's prose row uses.
- Tests: unit tests for DOM shape and click handling. Run an e2e or recorded manual
  check that Ctrl+L hints the header link in both Live Preview and Reading view. Update
  the plugin docs (`docs/prose-card.md`, `docs/beats-sheet.md`, the albums page).

### merged-outline — Merged Outline cabinet (bob-plugins)

- Gate: if the cached album report advertises `prose_align_v1` and the note's binding is
  ready, Outline paints the union. Otherwise it renders today's two-cabinet layout
  exactly, never a half-merge.
- Add a new model fragment (keep every hand-edited fragment ≤ 1000 lines) that joins:
  - the live-buffer Bob Prose outline snapshot (headings, words, summaries, lines)
  - the saved-file album report (sections, `unmatched_headings`, `insert_line`, counts,
    parked, attention) The join pairs by parity words (heading-parity), never by line
    numbers as identity. Order rows by line (album-only rows by `insert_line`, ties in
    pre-order), with the preamble first. Compute umbrella rollups from descendant
    counts. A heading edited but not saved yet pairs by words and stays painted.
    Refreshes coalesce. An inconsistent join shows the updating stamp and keeps the last
    usable rows.
- Rows, header, and open state as in "The plugin view". Reuse `241tm` beat rows and
  their guarded writes and Undo.
- With `retire_beats`, do not mount the Beats cabinet when merged. Accept
  `cabinets.beats` / `cabinets.prose.beats` quietly: when Outline has no rule of its
  own, a Beats open rule applies to Outline. Outline keeps rung `1`, and check the `--`
  ladder with one fewer cabinet.

> [!decision] retire_beats = no Both cabinets mount on capable hosts. Outline still
> gains coverage marks and beat counts, but not expandable beat rows (Beats keeps
> those), so beat rows still are not painted twice.

- Tests: extend `test-ledger-tools-cabinets-beats.cjs` (or add a merged-outline suite)
  for every row state, the fallback path, cold and held data, duplicate words, and the
  config alias. Update `docs/prose-card.md` (and the cabinet family page) for the merged
  cabinet.

### align-sheet — Align sheet, `gB`, and Align entry points (bob-plugins + vault vimrc)

- Add a plugin command **Align outline**, reachable from the palette, Bob Command Mode,
  the Outline header `⇄ Align N` chip, and an Align action on the Album Card prose
  strip. From the post, its album, or any of its records it resolves the post the same
  way `gb` does.
- Flow:
  1. Save the post if dirty.
  2. Run `bob prose align <note> -f json`.
  3. With zero items, show a Notice, "Outline and album agree ✓", and open no sheet.
  4. Otherwise open a sheet in the existing modal family.
- Sheet rows are pre-set to their defaults.
  - Keys: `j`/`k` (and arrows, Ctrl+N/P) move; `Space`/`Tab` cycle the row's action; `m`
    opens a match picker over the compatible items; `x` skips; `d` edits the
    description.
  - `Enter` runs `-w -e <token>` with `-a`/`-d` for every changed row.
  - `u` undoes by sending `inverse_ops` through the existing `bob albums update` path
    the Schema Card uses.
  - `Esc`, `q`, and `Ctrl+[` back out.
  - Refusals (`align_stale`, conflicts) re-preview with the existing refusal-recovery
    pattern.
  - The common case is `g B Enter`.
- Add `gB` to the vault's `~/bob/obsidian_vimrc.md` next to the existing `gb` line,
  using the same exmap/obcommand style. vault-sync carries it.
- Docs: a new `docs/align-sheet.md` (keys table), plus links from prose-card and
  beats-sheet. Extend `obsidian-beats-e2e.cjs`: post bytes unchanged, a choice added
  from a post-only heading, and Undo restoring the album schema bytes exactly.

> [!decision] heading_stubs = follow_up As the last step, record a `PROPOSED FOLLOW-UP:`
> note on this phase's bead. It proposes insert-only, previewed heading stubs for
> album-only sections, gated on a new superseding decision record that Bryan must accept
> first. align-model's `insert_line` is the input it needs.

## Release train and deployment

bob-cli phases land on master and ship with the daily train. The plugin phases never
wait for it: album-links needs only `prose_albums_v1`, and merged-outline and
align-sheet stay dormant until a host's bob advertises `prose_align_v1`. Verify the
plugin phases with fixture reports and, where an e2e needs the real CLI, a locally built
bob from current master. Each plugin phase ends with `bob plugins sync`.

## Out of scope / follow-ups

- Record Card `§ 3.2` chip and Track Card `in 📝 …` link. A beats column in
  `bob prose outline`.
- Fuzzy rename scoring, a structure-alignment item (reorder or reparent), and an
  info-level `album_prose_heading_extra` check finding.
- Heading-stub insertion (see `heading_stubs`) and any new decision record.
- Memory: the glossary notes `glossary:prose-card` ("a Beats cabinet, closed by default,
  lists the album's beats in story order above Outline"), `glossary:cabinet`, and
  `glossary:prose-album` describe the Beats cabinet that merged-outline retires. They
  change only under `glossary_update`. Otherwise merged-outline records a
  `PROPOSED FOLLOW-UP:` note naming those sentences.

> [!decision] glossary_update merged-outline rewrites the Beats bullets in those three
> notes to describe the merged Outline, `gB`, and Align, then runs `sase memory init`.
