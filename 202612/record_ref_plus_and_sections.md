---
tier: epic
title: Record refs as +stem (alias ,), record section bullets, and the Links cabinet
goal: "In capture, `+` plus a few letters on a record note links a sibling record in the
  same album (`,` types the `+`), and the record stores an ordinary titled wikilink. On
  a record, `- #Section` (or `- /`) picks the H2 section the nested notes go under.
  Every record card shows its same-album outbound and inbound links in a live Links
  cabinet. bob-cli-w9 stays closed and is linked as superseded by this epic.

  "
decisions:
  record_sections:
    ask:
      Should `#` and `/` on record items become full H2 section bullets (menu plus
      commit; the epic's one `!`)?
    choices:
      full:
        "Typed `- #Slug` with nested notes files under that H2; the menu inserts the
        bold form"
      menu_only:
        "Only the menu lists record sections; typed `- #word` commits as today; no `!`"
    default: full
    why:
      "A typed `- #Draft` should mean what the menu inserts; menu-only leaves two
      meanings"
    answer: full
  plus_non_ref:
    ask:
      Should non-ref `+` tokens in record note text (`+1`, `+1.5`, a lone `+`, `+$5`)
      commit as plain text?
    choices:
      prose: Commit literally and never resolve, even if a numeric stem exists later
      refuse: Keep today's `record_marker_unsupported` refusal for them
    default: prose
    why: '"+1 for the view" is ordinary prose; refusing it teaches nothing'
    answer: prose
  cross_album_ref:
    ask: How should a cross-album `+album/stem` in record note text behave?
    choices:
      refuse:
        Refuse with copy that points at `[[album/stem`; the spelling stays reserved
      resolve: Resolve against that album's records and write its titled wikilink
    default: refuse
    why: The Links cabinet is same-album, and `[[` already reaches other albums
    answer: refuse
  section_catalog:
    ask: "Which section names should the record `- #` menu list?"
    choices:
      record_only:
        This record's H2s, then Notes, then a create row; no other bodies read
      album_wide:
        Also sibling records' H2 names from a new warm cache; heavier section phase
    default: record_only
    why: An album-wide list needs every record body per keystroke without a new cache
    answer: record_only
  memory_record_capture:
    ask:
      Update memory for record refs and sections (two decision records, Record Link
      term, five glossary strands)?
    memory:
      - decisions
      - glossary
      - glossary:capture-alias
      - glossary:record-note
      - glossary:task-drawer
      - glossary:record-card
      - glossary:cabinet
    default: false
    answer: true
phases:
  - id: w9-lineage
    title: Link this epic to the superseded bob-cli-w9
    depends_on: []
    size: xsmall
    description:
      "w9-lineage: add the typed bead supersedes link from this epic to bob-cli-w9,
      check the plan-level supersedes link, and leave successor notes on bob-cli-w9 and
      bob-cli-wb without reopening or re-closing anything."
  - id: record-link-index
    title: Record Link index model (bob-plugins)
    depends_on: []
    size: medium
    description:
      "record-link-index: build the synchronous, read-only, same-album Record Link index
      in bob-ledger-tools with content-aware invalidation and a cold/warm state, plus
      the Record links rule in bob-cli docs/records.md."
  - id: links-cabinet
    title: Links cabinet on record cards, Walk footer rename, and the chezmoi threshold
    depends_on:
      - record-link-index
    size: large
    description:
      "links-cabinet: add the derived `links` cabinet kind to record cards (new extras
      hosting in the record foot), show hidden-only and broken-only cabinets, rename the
      record footer to Walk, and set `open_up_to: 10` in Bryan's chezmoi Bob config."
  - id: record-ref-grammar
    title: +stem record refs in capture grammar (bob-cli, additive)
    depends_on: []
    size: medium
    description:
      "record-ref-grammar: lex `+stem` in record note text, resolve it exact-or-refuse
      against one album snapshot, write `[[album/stem|Title]]`, report `record_ref`
      spans and `record.links` JSON, and bump the grammar revision with no `!`."
  - id: record-ref-completion
    title: record_ref completion, the record_ref comma alias, and the wrong-menu fixes
    depends_on:
      - record-ref-grammar
    size: medium
    description:
      "record-ref-completion: claim `record_ref` for `+` on record note text before
      task_parent, give `,` its own `record_ref` alias id, and stop the task-type, `/`,
      and `=` relation menus from opening on record note text."
  - id: record-section-bullets
    title: Record H2 section bullets (absorbs bob-cli-wb)
    depends_on:
      - record-ref-completion
    size: medium
    description:
      "record-section-bullets: make `- #Section` and `- /` on record items open a record
      section menu and file nested notes under that H2 at commit, guard duplicate H2s,
      and fix bob-cli-wb so plain notes after a bold group land stamped in Notes."
  - id: mac-record-capture
    title: Bob Mac Capture record_ref and record_section rows, spans, tip, and preview
    depends_on:
      - record-ref-completion
      - record-section-bullets
    size: medium
    description:
      "mac-record-capture: render bob's `record_ref`, `record_tag`, and `record_section`
      rows, spans, the completion-list comma tip, and the preview Links row as a thin
      client, with version-skew checks and the exact-SHA macOS CI watch."
proposed_by: bbugyi200.athena.research.6d.plan
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-09 12:07:32
status: wip
---

- **PROMPT:**
  [prompts/202612/record_ref_plus_and_sections.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/record_ref_plus_and_sections.md)

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                                                            | Why                                                                                                                                                      |
| ------------ | ----------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| derives-from | research:202612/record_ref_plus_and_sections/record_ref_plus_and_sections__final.md | Lead report that picked +stem / , for record refs, gave # / / the record H2 section job, and carried over w9's index and cabinet phases with corrections |
| supersedes   | [plan:202612/record_links.md][1]                                                    | Same feature; + sigil, record H2 routing, tag policies dropped                                                                                           |

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/record_links.md

<!-- sase:links:end -->

# Plan: Record refs as `+stem`, record section bullets, and the Links cabinet

## Source and verdict

This epic implements the recommended solution of the lead research report
`research:202612/record_ref_plus_and_sections/record_ref_plus_and_sections__final.md`
(verdict **build**). It supersedes the closed epic `bob-cli-w9` and its plan
`plan:202612/record_links.md`. That plan stays the design ancestor for the index and
cabinet phases. The report's recommended design and its adjustments A1–A13 are this
plan's baseline and are not relitigated here. In short:

- `+stem` (typed with `,`) links a sibling record in the same album.
- `#` (typed with `/`) at a record bullet's start picks the H2 section.
- The vault stores ordinary titled wikilinks.
- Record items keep record context on every capture surface: parse, complete, rewrite,
  preview, and commit.

The teachable rule across capture becomes: **`@` says where, `#` picks a place inside
it, `+` names an existing item, `%` says how.** On a record, `+` picks an existing
sibling record, the same way it already picks an existing task elsewhere. This _extends_
`decisions:capture-sigils-say-where-what-how`; unlike w9's `#stem`, it does not partly
supersede it.

Example draft:

```text
@sase_blog_zettel/plan_mode_is_a_gate
- #Draft
  - Complements +agents_are_single_turn.
```

It commits to the following (dated albums add their normal write-minute stamp):

```markdown
## Draft

- Complements [[sase_blog_zettel/agents_are_single_turn|Agents Are Single Turn]].
```

Task items do not change at all: `+` / `,` still open the parent picker, `#` still opens
types, and `- #` still opens drawers.

### Shipping shape

- **Plugin lane** (`record-link-index` → `links-cabinet`): needs no bob-cli change, and
  on day one it lights up the 161 hand-typed same-album links already in 66 of 74
  zettels.
- **bob-cli lane** (`record-ref-grammar` → `record-ref-completion` →
  `record-section-bullets`): runs serially because all three phases edit
  `capture_language/record.rs`, `capture_complete/records.rs`, and
  `capture_language/rewrite.rs`. These phases ride the daily release train.
- **Mac phase**: follows the bob-cli lane.
- **`w9-lineage`**: a one-shot bookkeeping phase that runs at once.

### Verified against the code (bob-cli `c3340e04`, bob-plugins `a20290fe`, bob-mac-capture `1c3bfbaf`)

The report's load-bearing claims hold. The code adds these details, and the plan follows
the code:

- `GRAMMAR_REVISION` is `43` in `src/native/capture_language/mod.rs`. The `grammar: 43`
  help text appears in `src/native/capture_parse.rs` (~line 216) and
  `src/native/capture_complete/cli.rs` (~line 322). Past alias-only changes bumped the
  revision (revisions 42 and 43), so each bob-cli phase below bumps it.
- **Why every wrong menu opens.** In `capture_complete/records.rs`, `Session::complete`
  handles field values, field keys, and record targets. For every other note-text caret
  it returns `Ok(None)`. Completion then falls through to the generic engine in
  `capture_complete/engine.rs`, which runs the policy-free
  `capture_language::completion_field_at_with`. That function claims:
  - `drawer_bullet_probe` for `- #` (the phantom `mac_inbox` drawer menu);
  - `TaskType` for a mid-line `#` (around `completion.rs:2436`; only an exact `#hide` is
    exempt, via `record::is_record_hide_tag_candidate`);
  - `TaskParent` for `+`.

  The fix point is the record session plus a record-policy-aware lexical claim.

- **The rewrite lane cannot see records today.** In `capture_language/rewrite.rs`,
  `expand_parent_task_comma_alias` (`,` → `+`, `AliasId::ParentTask`),
  `expand_relation_equals_alias` (`=` → `~`), and the `expand_hash_alias` type branch
  (`/` → `#`) all ask the policy-free `completion_field_at`. `RewritePolicies` already
  carries `record: Option<&RecordRoutePolicy>`, but today it is used only to keep
  `@eat/` literal. The phases below route that policy into each lane.
- `capture_language/section_bullet.rs` is the shared notebook `- #Section` lexer
  (`scan_leading`, `SectionBulletHit`). The record section phase reuses it.
  - **Small difference from the report:** notebook section accept keeps `#Selector` in
    the draft, while drawer accept inserts `**Title**`. The report asks records to
    insert the bold form, which is drawer parity, and this plan follows the report.
- `capture_language/record.rs`:
  - The note-grouping loop (~lines 870–1030) reuses the open bold-header group through
    `current_group.get_or_insert_with`. That confirms `bob-cli-wb`'s root cause.
  - `refuse_record_markers` (~line 1402) raises `record_marker_unsupported`.
  - `is_addressable_update_stem` (~line 493) defines the addressable stem alphabet.
- `src/native/records/render.rs` `append_section_bullets` matches the **first** H2 whose
  normalized title matches (`.find`). The duplicate-H2 guard is therefore real work.
- `src/native/records/catalog.rs` `FolderIndex`:
  - `lookup_stem` returns `StemLookup::Ambiguous` on case-fold ties.
  - `nearest_stems` supplies did-you-mean candidates.
  - `files_opened` counters exist for guards.
- The wikilink alias sanitizer that `[!records]` index rows use is the private
  `alias_text` in `src/native/albums/index.rs` (~line 282). Expose it as `pub(crate)`
  and reuse it rather than copying it.
- bob-plugins:
  - `240wa-plugin-cabinet-model.js` has no `links` kind. Ranks run Branches 65 and
    Schema 70, so `links` at rank 68 fits between them.
  - `242kc-plugin-record-sheet-foot.js`, `241tc-plugin-cabinet-prose.js`,
    `242t-plugin-record-walk-model.js`, and `124-links-walker-footer.js` exist.
  - Record cards host no cabinet extras today; the details fold is their one `--` rung.
- bob-mac-capture:
  - `Sources/CaptureCore/CompletionRowContent.swift` maps `record_target` and has a
    `case nil` fallback.
  - `Sources/CaptureCore/CaptureAliasTip.swift` hosts `parent_task` in `.picker`, and
    unknown alias ids show no tip.
  - `CaptureModels.swift` opens the Parent Task picker from a `kind == "parent_task"`
    descriptor. So bob must not emit that descriptor for record items: `record_ref` rows
    live in the completion list.
- Nothing from w9 landed on any master. The killed `bob-cli-w9.1` and `bob-cli-w9.3`
  agents' transcripts can be read with `/sase_chats` **as reference only**. Never copy
  their uncommitted work without this epic's own review.

### Governing decisions

- `decisions:capture-sigils-say-where-what-how`: extended (not superseded). Glued `#`
  still names a place, now including a record's H2 section, and `+` names an existing
  item.
- `decisions:capture-bullets-mirror-the-task-block`,
  `decisions:drawers-keep-their-names`, `decisions:notebook-routes-write-notes`: record
  section bullets join the first-level `- #` family:
  - The menu inserts the true-case bold title.
  - Commit matching is exact and case-folded.
  - Sections are created on demand.
  - An empty selector refuses.
- `decisions:mac-capture-is-a-thin-client`: bob owns lexing, resolution, rows, spans,
  copy, alias proofs, and previews. Swift and JS hold no capture grammar.
- `decisions:capture-keystrokes-have-latency-budgets`: every bob-cli phase names its
  lane, benches with `scripts/dev/bench_capture` before and after, and adds file-open
  counter guards and N-vs-4N scaling guards.
  - Budgets (Mac p95): menu keystroke ≤ 50 ms, picker first open ≤ 100 ms, local filter
    ≤ 16 ms, settled preview ≤ 150 ms.
  - A budget miss or a regression above 20% blocks landing.
- `decisions:relation-equals-alias-and-flips`: `=` aliases `~` only where the Links To
  picker would open. On record note text that picker never opens, so the alias stops
  firing there. This applies the decision; it does not change it.
- `decisions:capture-type-expansion-types-the-lead`: record refs and record sections
  never auto-apply.
- `decisions:cabinets-absorb-catalogs-at-render-time`: the Links cabinet is derived,
  stands in for no stored callout, and hides nothing.
- `decisions:album-tracks-are-stored-projections`: track pages never contribute links.
- `decisions:card-editors-cover-authored-type-fields`: no record field is added, so
  there is no editor obligation.
- `decisions:tree-notes-walk-sibling-rings`: the record walk does not change; only its
  footer label is renamed.
- `decisions:bob-cli-releases-ride-a-daily-train`: never edit `Cargo.toml` versions or
  `CHANGELOG.md`. Only the section phase carries `!` (under `record_sections = full`).
- `decisions:decision-rules-are-read-at-planning-time`: phase workers re-read any
  decision above before changing governed behavior that this plan does not spell out.

### Requirement adjustments adopted from the report

- **A1:** the sigil is `+` and the alias is `,`. `/` stays the `#` alias. The alias
  reports a new id, `record_ref`, so the Mac tip reads "link a record".
- **A2:** `#` / `/` on record items become the H2 section selector (per
  `record_sections`).
- **A3:** the `+` ref phase is additive and carries no `!`. Only input that is refused
  today becomes valid. Compatibility tests still cover the `task_parent` → `record_ref`
  context change.
- **A4:** w9's tag-hygiene policies are dropped: `unknown_hash_word`, the clock-tag
  spellings, the nested and all-digit tag rules, and the ref-menu `#hide` row. `#` text
  in record notes keeps today's commit behavior.
- **A5:** non-ref `+` tokens become prose (per `plus_non_ref`).
- **A6:** strict token boundaries (see the shared contract below).
- **A7:** resolution is exact-or-refuse against one snapshot. Case-fold ties refuse
  through `StemLookup::Ambiguous`; there is no exact-case tie-break.
- **A8:** cross-album refs follow `cross_album_ref`. A ref to a record created in the
  same draft refuses.
- **A9:** a comma stays punctuation everywhere else:
  - Glued `word,` and `+stem,` are untouched.
  - The record_ref list has no `,` continuation alias.
  - Pasted text is inert.
  - Undo restores the typed key.
  - On an empty alias-opened list, Space and Escape restore a literal comma.
  - Accept never submits on the same Return.
- **A10:** the whole wrong-menu set on record items is fixed:
  - `+` → `record_ref`.
  - `- #` → sections.
  - A mid-line `#` offers only `#hide`.
  - `=` no longer aliases `~`.
  - A broken album route stays an album error and never falls through to `task_parent`.
  - **Planner addition:** a mid-line `/` on record note text stays literal, because no
    `#` menu worth aliasing opens there any more.
- **A11:** cabinet corrections:
  - Show hidden-only and broken-only cabinets.
  - Distinguish cold or unknown from empty.
  - Invalidate on content, not just membership.
  - Serve the menu from validated warm state if the per-invocation index misses budget.
- **A12:** the section phase absorbs `bob-cli-wb`.
- **A13:** success copy reads `🔗 N links → <Title>…`, never `+N links`.

### Settled defaults (carried over from w9, or report questions not embedded)

Plan Decisions are capped at five, so these are adopted directly:

- **Insert form:** accepting a ref row inserts the compact `+stem`, and commit expands
  it (w9's `accept_insert_form = stem`).
- **Hidden mentions:** rows and counts use visible mentions only. A quiet `K hidden`
  count plus a session-only "Show hidden" reveal handles the rest, and hidden text is
  never a snippet (w9's `hidden_links = exclude_reveal`).
- **Cabinet threshold:** Bryan's chezmoi config sets
  `cabinets.record.links: { open_up_to: 10 }`, counted on displayed, deduplicated rows.
  The built-in default stays closed.
- **Scope:** same-album only. The record footer `Links 3/104` becomes `Walk 3/104` on
  record cards only.
- **Mac rollout:** additive JSON with neutral `case nil` fallback rendering. A
  capability flag is added only if the fallback proves unusable.
- **`@album,`:** the existing `@album,` → `@album+` parent rewrite is unchanged (report
  question 5). It predates this feature, and record routes use `/`.
- **Obsidian-side `+` suggester:** stays the top follow-up (report question 6), not a
  phase.

## Epic disposition

`bob-cli-w9` and its five phases (`bob-cli-w9.1`–`.5`) were closed as **superseded** on
2026-12-09, with a note pointing at the lead report. Nobody reopens or re-closes them.

- `plan:202612/record_links.md` remains the design ancestor for `record-link-index` and
  `links-cabinet`.
- This plan's `links:` entry records `plan supersedes plan:202612/record_links.md` at
  proposal time.
- The `w9-lineage` phase adds the bead-level `supersedes` edge (the inverse
  `superseded-by` edges are automatic) and the successor notes.
- `bob-cli-wb` (a ready bug bead) is absorbed by `record-section-bullets`, which closes
  it once its fix lands.

## Shared contract: record capture tokens (bob-cli phases and the Mac)

**Record note text** means first-level note bullets, nested note bullets, lines inside
bold groups, and an update's parent-line text after the route. It is not:

- a create title (a `+stem` there refuses `record_ref_in_title` with a "put the link on
  a bullet" rewrite);
- a `key:: value` field value (opaque);
- a protected region.

**Ref token.** A ref is a `+` at a left boundary (line or bullet-text start, whitespace,
`(`, `[`, `{`) followed by a maximal stem run of Unicode letters, digits, `_`, and `-`
that contains at least one letter or underscore. Digit-leading stems such as
`+787_coffee` are valid refs.

These stay literal:

- glued forms: `C++`, `a+b`, `Ctrl+C`, `A+`, `++x`;
- trailing punctuation and apostrophes: `(see +beta).` and `+beta's` keep their
  punctuation as prose;
- escapes: `\+` writes a literal `+`;
- protected regions, through the shared masking that `type_marker::collect_item` and
  `is_exact_hide_tag` rely on: code spans, `%%…%%` and HTML comments, wikilink
  interiors, link destinations, autolinks, and URLs.

**Unsupported glued continuations** (`+beta.v2`, where a `.` is followed by a stem
character) refuse the whole token, with a Keep-as-text rewrite to `\+…` and a `[[`
rewrite. A `/` continuation (`+album/stem`) follows `cross_album_ref`.

> [!decision] cross_album_ref = refuse
>
> `+album/stem` refuses with `record_ref_cross_album`. Its copy points at
> `[[album/stem`, and it offers a Keep-as-text rewrite. The spelling stays reserved for
> a future form.

> [!decision] cross_album_ref = resolve
>
> When `album` is a configured album dir, `+album/stem` resolves exact-or-refuse against
> that album's `FolderIndex`, loaded only when such a token appears, and writes
> `[[album/stem|Title]]`. Completion and the Links cabinet stay same-album.
> `+notanalbum/x` refuses like an unsupported continuation.

**Non-ref `+` tokens**: all-digit or signed-numeric `+1`, `+5`, `+1.5`, a lone spaced
`+`, `+$5`.

> [!decision] plus_non_ref = prose
>
> These commit literally and are never refs, even if a numeric record exists later
> (`[[album/123]]` reaches it). Nothing about them depends on the data.

> [!decision] plus_non_ref = refuse
>
> These keep today's `record_marker_unsupported` refusal on record note text, with a
> Keep-as-text `\+` rewrite.

**Resolution** happens against one album `FolderIndex` snapshot per transaction, over
addressable stems (`is_addressable_update_stem`), matched case-folded:

- `StemLookup::Exact` resolves.
- `None` refuses `record_ref_unknown`, with at most three did-you-mean rewrites
  (`nearest_stems`, plus title matches) and a final Keep-as-text `\+word` rewrite. These
  go through the existing refusal-rewrite mechanism that the trailing `s:`/`z:`/`$`
  teaching rewrites use.
- `Ambiguous` refuses `record_ref_ambiguous`, listing the candidates.
- A ref to the current record refuses `record_ref_self`. For an update that is the
  target stem; for a create, the new stem.
- A ref to a record created in the same draft is unknown.

Commit revalidates target identity, so a stale menu row can never write a dangling link.
Dry-run and commit produce identical bytes. Any refusal fails the whole batch with no
partial writes. In bulk drafts each record item resolves against its own album, and task
items are untouched.

**Expansion** writes `[[<album_dir>/<stem>|<Title>]]`. The title follows the album's
title rule and the alias uses the shared `alias_text` sanitizer.
`bob records new|update` envelopes do not change.

## Shared contract: the Record Link rule (plugin phases)

A **Record Link** is a resolved internal link from record A to record B where all of the
following hold:

- **Same album.** A and B are distinct canonical records: immediate Markdown children of
  one album folder, identified by the plugin's existing record identity model, not by a
  directory-prefix check. The album note, `tracks/**`, and nested files are excluded.
- **Kind of link.** The link is one of:
  - a wikilink, Markdown internal link, or embed in A's body;
  - a link-valued frontmatter property of A other than `parent` and `type`.

  Heading and block suffixes resolve to the record. An embed counts once and is never
  followed.

- **Not the walk line.** The occurrence is not on A's recognized generated walk line.
  This is filtered by position, so an authored body link to a walk neighbour does count.
- **Hidden mentions.** An occurrence inside a `#hide` note root (the tagged bullet and
  its indented subtree) is a _hidden_ mention.

**Broken links.** A broken outbound link is an unresolved link whose explicit path is
under `<album>/` but not `<album>/tracks/`. A bare unresolved name is never guessed to
be a sibling.

**Rows.** Rows deduplicate per neighbour per direction. Each row carries:

- the visible-mention count (shown as `×N` when N > 1);
- the hidden-mention count;
- the newest mention date, in albums whose notes carry stamps.

A mutual pair is one row in each lane, marked `⇄`. Lanes follow album walk order:
`walk_by` groups in outline pre-order, then title order, the same order `]n` walks.
Self-links are excluded, including the 13 legacy eat self-links.

## Phase w9-lineage — link this epic to the superseded bob-cli-w9

Bookkeeping only. No repository files change.

1. Read your parent epic bead with `sase bead read <epic-id> -r "..."` to learn its id
   and its archived plan ref.
2. Run:

   ```sh
   sase artifact link add bead:<epic-id> supersedes bead:bob-cli-w9 \
     "Record refs respelled +stem (alias ,); # keeps record sections; cabinet phases carried over"
   ```

3. Confirm that `plan:<this plan> supersedes plan:202612/record_links.md` exists (this
   plan's `links:` entry recorded it at proposal). If it is missing, add it with the
   same command shape and the description "Same feature; + sigil, record H2 routing, tag
   policies dropped".
4. Leave the successor notes:
   - `sase bead note bob-cli-w9 "Successor: <epic-id> (<plan ref>)."`
   - `sase bead note bob-cli-wb "Absorbed by <epic-id> phase record-section-bullets."`
5. Never reopen, re-close, or edit `bob-cli-w9`, its phases, or `bob-cli-wb`'s status.
   If a link command reports an artifact-link store error, record it as a
   `PROPOSED FOLLOW-UP:` note on this phase bead instead of running repair or migration
   commands.

## Phase record-link-index — Record Link index model (bob-plugins)

Repository: `bob-plugins`, plugin `bob-ledger-tools`. Open it with `/sase_repo` and read
its `AGENTS.md` first. Note its fragment builds, `npm run build`, and the limit of 1000
lines per fragment. In bob-cli, only the docs are touched.

1. **New model fragment(s)**, for example `242x-plugin-record-links-model.js`:
   - Register them in `src/fragments.json` in manifest order.
   - Add test exports following the `374k-exports-*` pattern.
   - Keep the model synchronous, never throwing, never writing, and never spawning bob.
2. **Inputs:**
   - `metadataCache.getFileCache` (`links`, `embeds`, `frontmatterLinks`, `listItems`,
     `tags`, `sections`);
   - `resolvedLinks` / `unresolvedLinks`;
   - `getFirstLinkpathDest`.

   Reuse the record identity model (`242ia-plugin-record-sheet-identity.js`,
   `296g-plugin-nav-groups-records.js`) for album membership, and the record walk model
   (`242t-plugin-record-walk-model.js`) for the walk line's range and for walk order,
   including `walk_by` groups.

3. **Output per record path:**
   `{ state: "warm" | "cold" | "unavailable", out, in, broken, hiddenCount }`.
   - Each row carries the neighbour path, display title, status emoji, group
     `{ key, label }`, `mutual`, `visibleCount`, `hiddenCount`, `newestDate`, and
     mention positions (line and ch in the source file).
   - Outbound rows store positions in A; inbound rows store positions in the source
     record.
   - **A11:** hidden-only and broken-only neighbours are real output, never dropped. A
     warm record with no links of any kind is `out: [], in: [], broken: []`, which is
     different from `cold` or `unavailable`.
4. **Content-aware invalidation (A11).**
   - Keep per-source-file edge sets. On `metadataCache` `changed` / `resolved` /
     `deleted` and vault `rename` events for paths under an album folder, replace that
     source's edges: remove the old edges, then add the new ones.
   - A membership fingerprint alone is not enough, because it misses a new body link
     between two existing members.
   - Rebuild a whole album only when membership changes.
   - While the cache is cold, serve the last warm snapshot, bounded, using the Prose
     cabinet's `cabinetProseWarmChildren` pattern. Never report "no links" while the
     cache is unavailable.
   - Expose a subscription for the cabinet.
5. **Snippet helper (pure):** given source text and a mention position, return the
   containing note bullet as one line, with the stamp removed and Markdown stripped,
   clamped. The cabinet calls it lazily; the index never reads bodies.
6. **Tests (fixtures):**
   - The walk-line link is excluded; an authored body link to a walk neighbour counts.
   - The album note, `tracks/`, nested files, and self-links are excluded.
   - An embed counts once.
   - Heading and block suffixes resolve to the record.
   - A frontmatter link property counts; `parent` and `type` do not.
   - `#hide` subtree mentions are hidden. A pair with one visible and one hidden mention
     keeps `visibleCount` 1.
   - Hidden-only and broken-only records report non-empty output.
   - `<album>/missing` is broken; a bare name and a `tracks/` path are not.
   - Mutual pairs are marked, and `×N` dedupe works.
   - Walk order works with and without `walk_by`.
   - A new body link between existing members updates both lanes without a membership
     change.
   - Cold vs warm-empty are distinct.
   - Scaling guard: one pass per album for N vs 4N, roughly linear, with no body reads.
7. **Docs:** add a "Record links" section to bob-cli `docs/records.md` (next to "Hidden
   notes") stating the Record Link rule. Read the `docs.md` reference memory with
   `/sase_memory_read` first.
8. Run `npm run build`, `npm test`, and `bob plugins sync`.

## Phase links-cabinet — Links cabinet on record cards, Walk footer rename, chezmoi threshold

Repositories: `bob-plugins` (main work) and `chezmoi` (Bryan's config). Open both with
`/sase_repo` and read their `AGENTS.md` files. This phase is `large`: plan the work
against this section, then implement it.

1. **Cabinet kind:** add
   `links: { noun: "Links", role: "content", rank: 68, defaultOpen: false }` to
   `PROPERTY_CARD_CABINET_KINDS` in `240wa-plugin-cabinet-model.js`. The `cabinets:`
   validator (`240wn-plugin-cabinet-defaults.js`) accepts any listed kind.
2. **Derived provider:** model it on `241tc-plugin-cabinet-prose.js` and register it
   with `propertyCardRegisterCabinetProvider` for species `record`.
   - `applies` is synchronous from the index snapshot and returns `summary` plus `count`
     (displayed rows across both lanes).
   - **A11:** it returns `null` only when the snapshot is warm and visible, hidden, and
     broken are all empty. A never-warm cold host mounts nothing but is never cached as
     empty. A mounted cabinet whose index goes cold keeps its last warm rows with a
     quiet updating stamp.
   - `buildBody` is lazy. `paintKey` digests rows plus the hidden and broken counts.
   - No absorption claim, no Sync action, no writes, and no bob spawns.
3. **Record card hosting:** extend `242kc-plugin-record-sheet-foot.js` and the shared
   stack and foot adapters (`240wl-plugin-cabinet-stack.js`,
   `240r-plugin-property-card-foot-adapter.js`) so a record card mounts the cabinet
   stack with Links above Properties.
   - A record with no cabinet keeps today's foot exactly, with the details fold as its
     lone `--` rung.
   - A record with the cabinet uses the standard ladder: Links is rung `1`, and the
     details fold stops being a rung.
   - Verify the `-` pick preview text, its screen-reader announcement, and the `-1`
     keycap.
4. **Look.** Use standard cabinet chrome (a drawer front over a tray):

   ```text
   ▾ Links                  → 2 · ← 8                                   -1
     LINKS TO · 2
     → ⚓ Host-owned Completion    🧰 Agent Workbench   ⇄   ×2   Dec 8   ↧
     → ⚓ Agents Are Single-Turn   🔁 Turn, Session…         Dec 8      ↧
     LINKED FROM · 8
     ← 📎 A Gate Is an OR of ANDs                        ×2   Dec 8
          Fold → to do the gate's anatomy in one sentence: OR names …
   ▸ Properties · 11 keys                                               -0
   ```

   - **Closed header:** `→ N · ← M`, plus `· K hidden` and an amber `⚠ N broken` chip
     when they apply.
   - **Lanes:** `LINKS TO · N` and `LINKED FROM · M`. Direction is said in words in the
     lane header and the accessible name, never by color alone.
   - **Rows:** status emoji and title as an internal link (hover preview, and Mod-click
     or middle-click opens a new tab). Show a group chip only when the neighbour's walk
     group differs from this record's. Then `⇄`, `×N`, and the newest date in dated
     albums.
   - **Outbound rows** end with a `↧` jump to the first mention in this note.
   - **Inbound rows** carry one muted snippet from the newest visible mention. It is
     read lazily with `vault.cachedRead` only while the cabinet is open, into a reserved
     line height. Clicking the snippet jumps to the source mention.
   - **Broken rows** render dotted with `· not in <Album>`. They never create notes, and
     problems never auto-open the cabinet.
   - **Hidden-only rows** are revealed muted, with an eye-slash, by the session-only
     "Show hidden" control. Hidden text is never a snippet.

5. **Open state:** the threshold counts displayed rows. Open state stays session-latched
   through the `240wn` / `240wb` machinery: explicit toggles win, and a live count
   change never folds an open cabinet.
6. **Liveness:** subscribe to the index invalidation. A capture commit that adds a link
   from A to B repaints a mounted card for B without reopening it.
7. **Accessibility:**
   - labelled lists per lane;
   - focusable rows with visible focus;
   - targets of at least 32px;
   - below 28rem, the snippet and the chip shed first;
   - reduced motion and forced colors.
8. **Footer rename (record cards only):** in `124-links-walker-footer.js`, the record
   label becomes `Walk 3/104` / `Walk ⟳`, and the tooltip copy follows. Other note types
   are unchanged. Update the footer tests.
9. **Docs:**
   - bob-plugins `docs/record-card.md`: a "Links cabinet" section linking bob-cli
     `docs/records.md` "Record links", with the "Record walk position" copy updated to
     `Walk`.
   - `docs/cabinets.md`: a kinds-table row, a count-table row "Displayed rows (deduped,
     both lanes)", and `links` added to the card-type and kind key lists.
   - Run `npm run docs:check`.
10. **Config:** in chezmoi `home/dot_config/bob/config.yml`, under `cabinets:`, add
    `record: { links: { open_up_to: 10 } }` with a one-line comment saying it counts
    displayed, deduplicated rows. Apply it per the chezmoi repo's conventions.
11. **Verify:**
    - Run `npm run build`, `npm test`, `npm run validate`, and `npm run test:perf` if
      the perf suites cover cabinets, then `bob plugins sync`.
    - Provider tests:
      - applies, summary, count, and paintKey;
      - the threshold at 10 and 11 rows;
      - ladder plans with and without the cabinet;
      - hidden-only and broken-only mounting;
      - cold vs warm-empty;
      - the footer label.
    - If Obsidian is reachable, do a live pass:
      - `plan_mode_is_a_gate` opens with `← 8` in walk order, with snippets.
      - `sase_is_a_meta_harness` starts closed with `→ 6 · ← 10`.
      - No card shows walk neighbours, track pages, the album index, or itself.

      If Obsidian is not reachable, say the live pass is unverified.

## Phase record-ref-grammar — `+stem` record refs in capture grammar (bob-cli)

**Lane cost:** `capture-parse` and `capture --dry-run`/commit on record items only. The
album `FolderIndex` is already loaded for record items, and task drafts pay nothing new.

1. **New module** `src/native/capture_language/record_ref.rs` holds the lexer and
   resolution and is called from `record.rs`. The lexer is pure and policy-free, so the
   completion and rewrite phases reuse it without vault I/O.
2. **Token, placement, protection, and resolution:** follow the shared record-token
   contract exactly, including the `plus_non_ref` and `cross_album_ref` branches.
3. **Refusal change:**
   - In record note text, `refuse_record_markers` stops refusing `+` tokens that the
     lexer claims as refs; they resolve instead.
   - Non-ref `+` tokens follow `plus_non_ref`.
   - Every other marker (`%` directives, `&`, `*`, `~`, configured `#TYPE`, and so on)
     keeps `record_marker_unsupported`.
   - `#` text keeps today's behavior (A4).
4. **Expansion:** write `[[<album_dir>/<stem>|<Title>]]`, exposing
   `albums::index::alias_text` as `pub(crate)` for the alias.
5. **JSON (additive):**
   - `capture-parse` gains `record_ref` spans with
     `state: resolved | unknown | self | ambiguous | in_title | unsupported` (plus
     `cross_album` under `cross_album_ref = refuse`), and the target `path` and `title`
     when resolved.
   - Parse, dry-run, and commit payloads gain `record.links` and `note_files[].links`
     arrays of `{ stem, path, title, span }`.
   - The human success copy and the dry-run preview append
     `🔗 N links → <Title>[, <Title>…]` (A13).
6. **Grammar:** bump `GRAMMAR_REVISION` by exactly one from the value you find, with a
   doc-comment paragraph ("admits `+stem` record refs in record note text; previously
   refused"). Update the `grammar: N` help text in `capture_parse.rs` and
   `capture_complete/cli.rs`, plus any golden tests.
7. **Docs:** update `docs/capture.md` (record notes) and `docs/records.md` (the Notes
   and "Updating notes" marker paragraphs and the "Hidden notes" cross-reference). Read
   the `docs.md` reference memory first.
8. **Tests** (`capture_language/tests` and the `tests/cli/capture/` record cases):
   - `- complements +plan_mode_is_a_gate` writes the aliased wikilink.
   - Matching is case-folded; a case-fold tie refuses ambiguous.
   - Unknown, self, in-title, unsupported-continuation, and cross-album cases follow
     their decision branches and write nothing on refusal.
   - The literal matrix: `C++`, `a+b`, `Ctrl+C`, `A+`, `++x`, `\+x`, `(see +stem).`,
     `+stem's`, code spans, comments, wikilink interiors, URLs, and field values.
   - The `plus_non_ref` matrix.
   - Digit-leading stems resolve.
   - Context isolation in mixed bulk drafts: record `+` vs task `+`, `@route+id`,
     `#type`, session operators, and two albums.
   - A rename or delete between dry-run and commit refuses instead of dangling.
   - Dry-run and commit bytes are identical.
   - The JSON spans and links arrays.
9. **Bench and guards:**
   - Run `scripts/dev/bench_capture` before and after for the parse and dry-run lanes,
     on a record draft and on a plain task draft.
   - Add a file-open counter guard that a task draft opens no album files, and an
     N-vs-4N album scaling guard.
   - Record the numbers in the commit body.
10. **Commit:** `feat(capture): ...`, with no `!` (A3). No `Cargo.toml` version or
    `CHANGELOG.md` edits.

## Phase record-ref-completion — `record_ref` completion, comma alias, and wrong-menu fixes (bob-cli)

**Lane cost:** `capture-complete` and `capture-rewrite` on record items. Budgets: menu
keystroke ≤ 50 ms, first open ≤ 100 ms, local filter ≤ 16 ms (Mac p95).

1. **Record-aware lexical claim.** Add a record-policy-aware probe in `capture_language`
   (no vault I/O; record-ref lexer plus `RecordRoutePolicy`), the analogue of
   `notebook_section_bullet_completion_at`. It answers whether the caret's item is a
   claimed record item and, if so, which record field owns the caret:
   - a `+` ref token → `record_ref`;
   - a `#` token in record note text → `record_tag`;
   - anything else in record note text → none.

   The completion engine and the rewrite lane both use this probe, so they cannot
   disagree.

2. **`CompletionContext::RecordRef` (`record_ref`).**
   - Claim it in `capture_complete/records.rs` `Session::complete` before returning
     `Ok(None)`. That guarantees it runs before the engine's `task_parent`.
   - Candidates come from the same `FolderIndex` that `record_target` reads. The current
     record is never offered.
   - Rows reuse the `record_target` row shape plus:
     - `replacement` = `+stem`, with `cursor_after` right after the stem and no trailing
       space;
     - `group { key, label }` from `walk_by`;
     - `detail` = the first suggested text field;
     - an `already_linked` badge, still selectable, computed for updates from the
       current record's body only;
     - an album header (`Link a zettel · 📇 SASE Blog Zettel`).
   - Return `initial_selection: "none"` on a bare `+`.
   - Never `auto_apply`. Emit no `parent_task` picker descriptor and no `,`
     `action_continuation_aliases` (A9).
3. **Ranking:**
   - An empty query lists the current record's group first, then walk order.
   - Typed queries rank in tiers: exact stem or title-slug, then a stem or title-word
     prefix, then an alias prefix, then a subsequence.
   - Ties go same-group first, then walk order.
   - Echo the draft revision, caret, and album snapshot like the existing lanes, so a
     stale response or a held Enter can never accept and submit.
4. **`record_tag` (mid-line `#` on record note text).**
   - No `task_type` claim and no unique-prefix expansion.
   - While the query prefixes `hide` but is not yet exactly `hide`, return one `#hide`
     utility row in context `record_tag`. Otherwise return an empty success.
   - Create titles and field values open nothing, as today.
5. **Wrong-menu fixes (A10):**
   - On a claimed record item with a route error, return the album diagnostic. Never
     fall through to `task_parent`, `task_type`, or the drawer probe (extend
     `route_diagnostic_result` coverage).
   - `- #` keeps today's drawer probe until `record-section-bullets` replaces it in the
     next phase.
6. **Rewrite lane** (`capture_language/rewrite.rs`, using `RewritePolicies.record`):
   - **`,` on record note text after whitespace** → `+` with the new
     `AliasId::RecordRef` (`"record_ref"`, added to `alias_tip.rs` and tipped), only
     where the record probe claims `record_ref` at the swapped position.
     - On record note text `,` never yields `parent_task`.
     - Glued commas (`hello,`, `+stem,`) stay literal.
     - `@album,` is unchanged (settled default).
   - **`=` on record note text** never aliases `~`.
   - **A mid-line `/` on record note text** stays literal.
   - Add a `sigil_alias_tip` for `record_ref`.
7. **Tests:**
   - Claim order on record items: `+` → `record_ref`, never `task_parent`, including a
     bare `+` and a `+` after a route error.
   - Task items are unchanged: `+`/`,` parent picker, `#` types, `=` relations, and `/`
     types.
   - Rewrite cases: comma eligibility, glued commas, alias id and tip, `=` and `/`
     literal on record text.
   - The `record_tag` `#hide` row and the absence of type rows.
   - Stale-response echo.
   - A compatibility test recording the `task_parent` → `record_ref` context change on
     record items.
8. **Performance:** bench `+` on a record bullet for the ~107-record eat album and the
   zettel album, before and after.
   - If the per-invocation `FolderIndex` load misses budget, serve candidates from
     validated warm state (a `vault_cache` namespace patched on change). Per-process
     `RecordCatalog` memoization is not a keystroke cache.
   - Add file-open counter guards, N-vs-4N scaling, zero record-index cost for plain
     task drafts, and a bounded payload.
   - Record the numbers in the commit body.
9. **Grammar and docs:**
   - Bump `GRAMMAR_REVISION` by one with a doc-comment paragraph (record_ref claim,
     comma alias id, and record-text `#`/`/`/`=` changes) and update the help text.
   - Update `docs/capture.md` (completion contexts and "Sigil alias") and the
     `capture-complete` / `capture-rewrite` help text.
   - Commit `feat(capture): ...` with no `!`: the JSON is additive, and only refused or
     wrong-menu input changes.

## Phase record-section-bullets — record H2 section bullets (bob-cli)

**Lane cost:** `capture-complete`, `capture-rewrite`, `capture-parse`, and
`capture --dry-run`/commit on record items. The menu reads at most the current record's
body (one file), and only for updates.

1. **Fix `bob-cli-wb` first, as its own commit.** In the `record.rs` note-grouping loop,
   a whole-bold header's group holds only its nested bullets. A later plain first-level
   note closes that group and starts an unsectioned group. It lands in `## Notes` and,
   in dated albums, carries the write-minute stamp.
   - Reproduce first:
     `printf '@eat/787_coffee\n- **Source**\n  - extra\n- plain\n' | bob capture --dry-run`.
   - Add create and update regression tests, plus notebook parity.
   - After the fix lands, close the bead:
     `sase bead close bob-cli-wb --note "<commit and verification>"`.
2. **Section selector lexing.** Reuse `section_bullet::scan_leading` for a first-level
   `- #`, `- #slug`, or `- #"Title"` on a claimed record item. `\#` stays literal, and
   `#` plus a digit, `##`, and `#-` stay prose. `- #hide` stays a hidden-note root,
   never a section. An H2 literally named `hide` is reachable through `- #"hide"` or the
   bold form (test both).
3. **Completion (`CompletionContext::RecordSection`, `record_section`).**
   - Claim it in the record session and the record probe before the drawer probe. Record
     items never see the phantom `mac_inbox` drawer menu again.
   - Rows, in order:
     1. this record's `##` sections in document order (updates only);
     2. `Notes`;
     3. a create row for an unmatched name;
     4. a `#hide` utility row while the query prefixes `hide`.
   - Accept inserts the canonical whole-bold form `**Title**` plus a nested ` -` when
     none follows (drawer parity). It never auto-applies.
   - The section list follows `section_catalog`.

   > [!decision] section_catalog = record_only
   >
   > No other record body is read. An album-wide catalog is a follow-up.

   > [!decision] section_catalog = album_wide
   >
   > After this record's sections, list the H2 names used by sibling records, deduped
   > case-folded, most-used first. Serve them from a new validated warm-state
   > `vault_cache` namespace of per-record H2 name sets, patched on change. Never read
   > bodies per keystroke. Add file-open counter and N-vs-4N guards, and bench
   > first-open on the eat and zettel albums.

4. **Rewrite:** `/` at a first-level bullet start on a claimed record item → `#`, only
   where the record probe claims `record_section` (the `expand_hash_alias`
   allowed-contexts table gains `RecordSection`). It reports the existing
   `AliasId::HashMenu`.
5. **Commit semantics** (per `record_sections`):

   > [!decision] record_sections = full
   >
   > - `- #slug` (or `- #"Title"`) with nested bullets files them under the
   >   case-fold-matching `##` section (`normalize_project_section_title`), creating the
   >   section when it is absent. A quoted title is created verbatim.
   > - An unquoted slug that is a strict prefix of, or edit distance 1 from, an existing
   >   H2 refuses, using the drawer near-duplicate rules and copy shape.
   > - `- #slug text` refuses with the drawer-text error shape.
   > - A childless selector refuses (no empty sections).
   > - When the record has two H2s with the same normalized name, a selector or bold
   >   group that matches them refuses `record_section_ambiguous`. This replaces
   >   `append_section_bullets`' first-match `.find`. The same guard applies to bold
   >   groups.
   > - `capture-parse` reports `record_section` spans and needs; dry-run and commit
   >   bytes stay identical.
   > - Bump `GRAMMAR_REVISION` by one with a doc-comment paragraph. Commit
   >   `feat(capture)!: ...` with a body naming the compat change: `- #word` with nested
   >   bullets on a record was a literal tagged note and is now a section selector.

   > [!decision] record_sections = menu_only
   >
   > Typed `- #word` bullets commit exactly as today. Only the menu, the `/` alias, and
   > accept (the bold form) change. Still add the duplicate-H2 guard for bold groups.
   > Bump `GRAMMAR_REVISION` by one for the completion and rewrite claim, and commit
   > `feat(capture): ...` with no `!`.

6. **Tests:**
   - Placement plus links together: `- #Evidence` with nested `+beta` gives one note in
     `## Evidence` holding one titled wikilink, and the bold and shorthand forms agree
     (under `full`).
   - Claim order: `- #` → `record_section` on records and `drawer` on tasks;
     `NotebookSectionBullet` is unchanged.
   - The `/` alias at a bullet start, and staying literal mid-line.
   - `#hide` vs `#"hide"`; near-duplicate, text, childless, and duplicate-H2 refusals.
   - Mixed bulk drafts.
   - Byte parity between dry-run and commit.
7. **Bench and guards:** as in the earlier phases, with numbers in the commit body.
8. **Docs:** update `docs/records.md` (Body, Notes, Updating notes, Hidden notes) and
   `docs/capture.md` (record notes, `- #` and `/`). Read the `docs.md` reference memory
   first.

## Phase mac-record-capture — Bob Mac Capture rows, spans, tip, and preview

Repository: `bob-mac-capture`. Open it with `/sase_repo` and follow its `AGENTS.md`
exactly:

- compile everything;
- run `just portable-check`;
- run a best-effort scratch typecheck on the Mac;
- run the macOS pre-landing gate (`scripts/dev/macos-ci-check` from bob-cli or the
  repo's own gate, as its `AGENTS.md` says);
- after every push, watch the exact-SHA macOS CI run to green with `/sase_monitor`.

This is a thin client, with no grammar in Swift.

1. **Rows** (`Sources/CaptureCore/CompletionRowContent.swift`):
   - `record_ref` → a new `.recordRef` case that reuses the `.recordTarget` surface. Use
     corrected accessibility copy ("Link record <Title>", not "Update record"). Add the
     group label, the `linked` badge, and a dim `+stem` badge.
   - `record_tag` → a plain utility row for `#hide`.
   - `record_section` → reuse the notebook section bullet row surface.
   - Honor `initial_selection: "none"`. Never auto-apply. `record_ref` never opens the
     Parent Task picker.
2. **Alias tip:** in `CaptureAliasTip.swift`, add the `record_ref` lesson hosted in
   `.completionList`, with "link a record" copy using the comma glyph.
3. **Input state (A9):** test comma eligibility through bob's rewrite:
   - Undo restores `,`.
   - Paste stays inert.
   - On an empty alias-opened list, Space restores `, ` and Escape restores `,`.
   - Accept never submits on the same Return.
   - Stale responses never authorize a write.
4. **Editor spans:** add `record_ref` span categories rendered by state (resolved,
   unknown, self, ambiguous, in_title, unsupported, and cross_album when present), and
   `record_section` selector spans.
5. **Preview:** in `CaptureRecordPresentation.swift`, add one display-only row,
   `🔗 Links → ⚓ <Title>[, …]`. It turns amber with refusal chips when bob reports
   refused refs. Show bob's success copy verbatim.
6. **Version skew:**
   - Verify on hardware or CI that an older app renders new-bob `record_ref`,
     `record_tag`, and `record_section` rows usably through `case nil`, and document the
     result.
   - A new app with an older bob never sees those contexts.
   - If the fallback is unusable, stop and record a `PROPOSED FOLLOW-UP:` for a
     negotiated capability flag rather than inventing one.
7. **Tests:** CaptureCore and BobMacCapture tests with fixture JSON taken from the
   bob-cli phases' real output (rows, spans, links arrays, refusals, alias tips).
8. **Docs:** update `docs/capture-panel.md` and `docs/keyboard.md` (`+` and `,`, `- #`
   and `/` on record notes), then run `just docs-check`.
9. **Latency and end-to-end:**
   - If a bob build carrying these grammar revisions is installed on the Mac (via the
     release train), run `Scripts/capture-perf-report` for the `+` menu lanes against
     the frozen budget table.
   - Then create a record with two refs inside a `- #Draft` section, find it from an
     inbound cabinet row, jump to the sentence, rename a target, and delete a source.
   - Otherwise say both checks are pending.

## Memory

Memory edits are governed by `memory_record_capture`.

> [!decision] memory_record_capture
>
> Each change happens in the phase that makes it true, followed by `sase memory init`:
>
> - **record-ref-grammar:**
>   - Add the decisions record "On A Record Note, `+` Names A Sibling Record". Link it
>     to `decisions:capture-sigils-say-where-what-how` as _related/extended_, not
>     superseded.
>   - Update the Record Note strand for `+` refs.
>   - Add the glossary term **Record Link**.
> - **record-ref-completion:** update the Capture Alias strand (`,` → `+` on record note
>   text, with id `record_ref`; `=` and mid-line `/` stay literal there).
> - **record-section-bullets** (if `record_sections = full`):
>   - Add the decisions record extending
>     `decisions:capture-bullets-mirror-the-task-block` to record sections.
>   - Update the Task Drawer strand (records join the `- #` section family) and the
>     Record Note strand (`- #Section`).
> - **links-cabinet:** update the Record Card strand and the Cabinet strand:
>   - the Links cabinet;
>   - `-1` toggles Links on linked records;
>   - the `Walk 3/104` footer;
>   - Links on record cards;
>   - the fix for the stale "`-1` toggles Records" line.

> [!decision] memory_record_capture = no
>
> No memory edits. Each of those phases records its change as a `PROPOSED FOLLOW-UP:`
> note on its own phase bead. One item is already stale: the Record Card strand's "`-1`
> toggles Records" line is wrong today. Flagging it lets the land agent file one memory
> task bead.

## Follow-ups (not in this epic)

The land agent turns these into task beads from phase `PROPOSED FOLLOW-UP:` notes.
Ranked:

1. An Obsidian-side `+` suggester in record bodies. It is conflict-free, because
   Obsidian has no native `+` suggester.
2. An album-wide section catalog from warm state (if `section_catalog = record_only`).
3. A same-album boost for native `[[` completion inside record notes.
4. Draft-local targets, for linking records created in the same capture.
5. `bob records links <album/stem> -f json` and a `record_link_broken` finding in
   `bob albums check`, sharing the Record Link fixtures.
6. Cleanup of accidental `#word` tags in record notes (A4).
7. Renaming the `n` footer `Links` label on other note types.
8. A zettel `host` link field as a typed relation (a question for Bryan).

## Acceptance (epic)

1. **Cabinet:**
   - `plan_mode_is_a_gate` opens with `← 8` in walk order, with snippets.
   - `sase_is_a_meta_harness` starts closed with `→ 6 · ← 10`.
   - No card lists walk neighbours, tracks, the album index, itself, or the legacy eat
     self-links.
   - Hidden-only and broken-only records still mount a cabinet, and cold never reads as
     empty.
   - The record footer reads `Walk 3/104`.
2. **Refs:**
   - `- complements +plan_mode_is_a_gate` writes the aliased wikilink, the open target
     card gains the inbound row live, and the success copy names the link.
   - `,` after a space on a record bullet opens `record_ref` with the `record_ref` tip.
   - Unknown, self, ambiguous, in-title, and cross-album cases follow their branches.
   - The literal and protected matrix holds.
3. **Sections:**
   - `- #Draft` (or `- /Draft`) with nested notes lands under `## Draft` per
     `record_sections`.
   - No record item opens the drawer, task-type, parent-task, or relation menus.
   - `bob-cli-wb` is fixed and closed.
4. **Isolation:** mixed bulk drafts keep task items byte-identical to today.
5. **Performance:** benches stay inside the frozen Mac p95 table, with guards against
   album-body reads on ordinary task keystrokes. Mac-measured results are reported, or
   stated as pending.
6. **Delivery:**
   - plugin fragment rebuilds and `bob plugins sync`;
   - docs checks in every repo;
   - the Swift compile and the macOS gate, plus an exact-SHA CI watch;
   - no `Cargo.toml` version or `CHANGELOG.md` edits.
7. **Lineage:** `bob-cli-w9` stays closed as superseded.
   `bead:<epic> supersedes bead:bob-cli-w9` and
   `plan supersedes plan:202612/record_links.md` both exist.
