---
tier: epic
title: Record-to-record links — Links cabinet and
goal: "Linking a record note to a sibling record in the same album takes a `#` and a few
  letters in capture, always stores an ordinary titled wikilink, and never mints an
  accidental tag; every record card shows its same-album outbound and inbound links in a
  beautiful, live Links cabinet.

  "
decisions:
  unknown_hash_word:
    ask:
      Should an unmatched `#word` in record note text refuse the capture with rewrites?
    choices:
      refuse:
        Refuse with up to 3 did-you-mean rewrites plus a Keep-as-text (`\#word`) rewrite
      prose:
        Write unmatched `#word` literally as today; Obsidian keeps reading it as a tag
    default: refuse
    why:
      Prose passthrough keeps minting the accidental tags already found in record notes
    answer: refuse
  clock_tag_spellings:
    ask:
      Should `#on`/`#off`/`#offclock`/`#off-clock`/`#untracked` in record notes follow
      the sibling-ref rule?
    choices:
      uniform:
        Only `#hide` stays reserved; clock spellings resolve to a sibling or refuse
      literal: Keep the five clock spellings as literal tags inside record note text
    default: uniform
    why: One rule beats five invisible exceptions that keep minting tags in records
    answer: uniform
  accept_insert_form:
    ask:
      What should accepting a record row in the `#` menu insert into the capture draft?
    choices:
      stem: The compact `#stem` token; commit expands it to the titled wikilink
      wikilink: The full `[[album/stem|Title]]` wikilink at accept time
    default: stem
    why: Keeps one-line drafts readable and stays correct under Mac/bob version skew
    answer: stem
  hidden_links:
    ask: How should the Links cabinet treat link mentions inside `#hide` notes?
    choices:
      exclude_reveal:
        Exclude by default, show a hidden count, offer a session-only reveal
      include_muted: Always list them as muted rows; hidden text is never a snippet
    default: exclude_reveal
    why: Follows the documented hidden-notes contract verbatim
    answer: exclude_reveal
  memory_record_links:
    ask:
      Update memory for record links (new decision record, Record Link term,
      Card/Cabinet/Alias strands)?
    memory:
      - decisions
      - glossary
      - glossary:record-card
      - glossary:cabinet
      - glossary:capture-alias
    default: false
    answer: true
phases:
  - id: record-link-index
    title: Record Link index model (bob-plugins)
    depends_on: []
    size: medium
    description: "record-link-index: pure, memoized per-album index of same-album
      record-to-record links from Obsidian's metadata cache (walk-line, track,
      album-note, self, and hidden filtering; broken detection; dedupe; walk order), its
      fixtures, and the documented Record Link rule.

      "
  - id: links-cabinet
    title: Links cabinet on record cards and the Walk footer rename (bob-plugins)
    depends_on:
      - record-link-index
    size: large
    description: "links-cabinet: new derived `links` cabinet kind hosted on record cards
      with the two-lane design, lazy inbound snippets, jumps, broken and hidden
      handling, liveness, accessibility, the `--` ladder, the record-card footer rename
      to Walk, docs, Bryan's `open_up_to: 10` chezmoi config, and `bob plugins sync`.

      "
  - id: record-ref-grammar
    title: "#stem record refs in capture grammar (bob-cli, grammar 44, !)"
    depends_on: []
    size: large
    description: "record-ref-grammar: lex `#stem` tokens in record note text, resolve
      them against the item's album, refuse unknown/self/title placements with rewrites,
      expand to titled wikilinks at commit, add record_ref spans and links arrays to the
      JSON, bump the grammar to 44, and document it; ships as one `!` commit.

      "
  - id: record-ref-completion
    title: record_ref completion context (bob-cli)
    depends_on:
      - record-ref-grammar
    size: medium
    description: "record-ref-completion: replace the wrong task-type menu on record
      items with a same-album record_ref menu (rows, groups, ranking, `#hide` utility
      row, no auto-apply), confirm the `/` alias, and hold the keystroke latency budgets
      with before/after benches.

      "
  - id: mac-record-refs
    title: Bob Mac Capture record_ref rows, spans, and preview Links row
    depends_on:
      - record-ref-grammar
      - record-ref-completion
    size: medium
    description:
      "mac-record-refs: render bob's record_ref completion rows, record_ref editor
      spans, and a display-only Links row on the Record Card preview as a thin client,
      with version-skew fallback checks and the exact-SHA macOS CI gate."
proposed_by: bbugyi200.athena.research.6b.plan
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-09 10:39:28
status: wip
---

- **PROMPT:**
  [prompts/202612/record_links.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/record_links.md)

# Plan: Record-to-record links — Links cabinet and `#stem` capture refs

## Source and verdict

This epic implements the recommended solution of the lead research report
`research:202612/record_links/record_links__final.md` (verdict **BUILD**). The vault
already holds 161 hand-typed same-album record links in 66 of 74 `sase_blog_zettel`
records, all typed as full `[[sase_blog_zettel/<stem>|<Title>]]` wikilinks. The report's
recommended design, its explicit requirement adjustments (ADJ-1..ADJ-10 below), and its
open-question defaults are this plan's baseline; they are not relitigated here.

Shipping order: the two bob-plugins phases need no bob-cli change and light up the
existing 161 links on day one, so they can land before the capture grammar ships. The
bob-cli phases are independent of them and ride the daily release train; the Mac phase
follows the bob-cli phases.

### Verified against the code (and where the code differs from the report)

- `src/native/capture_language/completion.rs` (~line 2435; the report said 2445): on a
  record item a `#` marker opens `CompletionContext::TaskType`. Only an exact `#hide`
  candidate (`record::is_record_hide_tag_candidate`) returns `None` first.
- `src/native/capture_language/record.rs`: `refuse_record_markers` refuses configured
  `#TYPE` markers with `record_marker_unsupported`; `is_exact_hide_tag` holds the
  Tasks-style boundary rule; `is_addressable_update_stem` defines the addressable stem
  alphabet.
- `GRAMMAR_REVISION` is `43` in `src/native/capture_language/mod.rs`, and
  `src/native/capture_complete/cli.rs` help text names `grammar: 43`.
- `src/native/records/catalog.rs` `FolderIndex` is the lazy, per-invocation album index
  `record_target` completion reads. It already has `lookup_stem`, `nearest_stems` (a
  did-you-mean source), and `files_opened` counters for guards.
- **Correction:** record cards host **no** cabinet extras today. They have only the `-0`
  Properties foot (`242kc-plugin-record-sheet-foot.js`) plus a compact details fold, and
  that fold is the card's single `--` rung (`docs/cabinets.md`). The report's layout
  assumes a stack, so the links-cabinet phase must add extras hosting to the record card
  foot. The glossary Record Card strand's "`-1` toggles Records" line is stale, as the
  report noted.
- `240wa-plugin-cabinet-model.js` has no `links` kind. The plugin `cabinets:` validator
  (`240wn-plugin-cabinet-defaults.js`) accepts any kind in
  `PROPERTY_CARD_CABINET_KINDS`, and `record` is already a card type, so adding the kind
  is all the validator needs. bob-cli does not validate `cabinets:`.
- `124-links-walker-footer.js` renders the record footer label `Links 3/104` / `Links ⟳`
  (`docs/record-card.md` "Record walk position").
- Bryan's Bob config is chezmoi `home/dot_config/bob/config.yml`. Its `cabinets:` block
  has `all:` threshold rules for the catalog kinds (no `links`) and
  `album: { schema: open }`.
- Bob Mac Capture `Sources/CaptureCore/CompletionRowContent.swift` maps
  `"record_target"` → `.recordTarget` and has a `case nil` fallback for unknown
  contexts.

### Governing decisions

- `decisions:mac-capture-is-a-thin-client`: bob owns lexing, resolution, rows, spans,
  copy, and previews. There is no Swift or JS capture grammar.
- `decisions:capture-keystrokes-have-latency-budgets`: each capture phase states its
  lane cost and benches before and after. Nothing per keystroke scales with the vault.
- `decisions:capture-sigils-say-where-what-how`: partly superseded by this feature,
  because a free `#` in record note text now names a sibling record. The successor
  record is the memory decision below.
- `decisions:capture-type-expansion-types-the-lead` and
  `decisions:capture-expands-unique-type-prefixes`: record refs never auto-apply.
- `decisions:capture-reserves-clock-tags`: concerns task-item edges. Record note text is
  touched only through the `clock_tag_spellings` decision.
- `decisions:cabinets-absorb-catalogs-at-render-time`: the Links cabinet is derived. It
  stands in for no stored callout and hides nothing.
- `decisions:album-tracks-are-stored-projections`: track pages never contribute links.
- `decisions:card-editors-cover-authored-type-fields`: v1 adds no record field, so no
  editor-coverage obligation applies.
- `decisions:bob-cli-releases-ride-a-daily-train`: never edit `Cargo.toml` versions or
  `CHANGELOG.md`. The grammar phase's contract break is marked `!`.

### Requirement adjustments adopted from the report

1. **ADJ-1**: `#` is capture spelling only. The vault stores
   `[[<album>/<stem>|<Title>]]`, with the alias sanitized the same way `[!records]`
   index rows are. A later retitle never rewrites old notes; renames stay safe through
   Obsidian's `alwaysUpdateLinks`.
2. **ADJ-2**: exact-or-refuse, never a tag (see `unknown_hash_word`). No closest-match
   guessing at commit and no auto-apply.
3. **ADJ-3**: refs live only in note text. That means note bullets (first-level, nested,
   and inside bold groups) and an update's parent-line text. A create title refuses with
   `record_ref_in_title`. `key:: value` values stay opaque. Code spans, `\#` escapes,
   comments, wikilink interiors, link destinations, autolinks, and URLs are protected. A
   glued `#` (`C#`, `##`) stays prose.
4. **ADJ-4**: `#hide` stays reserved. It appears as a utility row in the menu while the
   query prefixes `hide`. A record stemmed `hide` is reachable only via `[[`.
   Parent-line `#hide` keeps today's refusal.
5. **ADJ-5**: self refs refuse with `record_ref_self`. The menu never offers the current
   record, and the cabinet excludes self-links, including the 13 legacy eat self-links.
6. **ADJ-6**: the open threshold is config. Bryan's chezmoi config ships
   `cabinets.record.links: { open_up_to: 10 }`; the built-in default stays closed.
7. **ADJ-7**: a record with zero links gets no cabinet.
8. **ADJ-8**: scope stays same-album, and matching is item-local in bulk drafts. Task
   items keep `#type`.
9. **ADJ-9**: the record card's `n` footer reads `Walk 3/104` (and `Walk ⟳`) so the
   cabinet owns the word "Links". Keys and behavior are unchanged.
10. **ADJ-10**: added beyond the request: inbound context snippets, mention jumps,
    broken-link surfacing, and a capture-preview Links row.

### Settled defaults (report open questions not embedded as Plan Decisions)

Plan Decisions are capped at five, so these report defaults are adopted directly.
Reviewer feedback can change any of them; each is local to one phase.

- **Threshold:** `open_up_to: 10`, counted on displayed, deduplicated rows across both
  lanes. Only one zettel hub (16 rows) starts closed today. Raising Bryan's config to 20
  opens hubs with no code change.
- **Outbound snippets:** none. Outbound rows get a `↧` jump to the first mention in this
  note instead, because the outbound sentence is already on the card.
- **Footer rename scope:** record cards only in v1. Other note types keep `Links`; that
  copy is a follow-up.
- **Cabinet name:** **Links**, with **Record Link** as the term for the derived edge.
- **Zettel `host` link field:** stays prose in v1 (follow-up question for Bryan).
- **Mac rollout gating:** additive JSON plus neutral-fallback rendering, verified on CI
  and hardware. A negotiated capability flag is added only if the fallback proves
  unusable.

## Shared contract: the Record Link rule

The record-link-index phase implements this rule, and both docs cite it. A later CLI
surface must implement the same rule against the same fixtures.

A **Record Link** is a resolved internal link from record A to record B where:

- A and B are distinct canonical records, meaning immediate Markdown children of the
  same album folder identified by the plugin's existing record identity model (not a
  directory-prefix check). The album note, `tracks/**`, and nested files are excluded.
- The link is a wikilink, Markdown internal link, or embed in A's body, or a link-valued
  frontmatter property of A other than identity/managed keys (`parent`, `type`). Heading
  and block suffixes resolve to the record. An embed counts once and is never followed
  recursively.
- The occurrence is not on A's recognized generated walk line. This is filtered by
  occurrence position, so an authored body link to a walk neighbour **does** count.
- An occurrence inside a `#hide` note root (the tagged bullet and its indented subtree)
  is a **hidden** mention, handled per `hidden_links`.

A **broken** outbound link is an unresolved link whose explicit path is under `<album>/`
(and not `<album>/tracks/`). A bare unresolved name is never guessed to be a sibling.

Rows deduplicate per neighbour per direction. Each row has a visible-mention count (`×N`
when N > 1), a hidden-mention count, and the newest mention date where the album's note
bullets carry stamps. A mutual pair is one row in each lane, marked `⇄`. Lanes are in
album walk order: `walk_by` groups in outline pre-order, then title order, the same
order `]n` walks.

## Phase record-link-index — Record Link index model (bob-plugins)

Repository: `bob-plugins`, plugin `bob-ledger-tools`. Open it with `/sase_repo` and read
its `AGENTS.md` first: it uses fragment builds, `npm run build`, and fragments of at
most 1000 lines. bob-cli is touched only for docs.

1. **New model fragment(s)** (for example `242x-plugin-record-links-model.js`), added to
   `src/fragments.json` in manifest order, with test exports following the
   `374k-exports-*` pattern. Keep it synchronous, never throwing, never writing, and
   never spawning bob.
2. **Inputs:** `metadataCache.getFileCache` (`links`, `embeds`, `frontmatterLinks`,
   `listItems`, `tags`, `sections`), `resolvedLinks` / `unresolvedLinks`, and
   `getFirstLinkpathDest`. Reuse the existing record identity model
   (`242ia-plugin-record-sheet-identity.js`, `296g-plugin-nav-groups-records.js`) for
   album membership. Reuse the record walk model (`242t-plugin-record-walk-model.js`) to
   recognize the walk line's line range and to produce walk order, including `walk_by`
   groups.
3. **Output per record path:**
   `{ state: "warm" | "cold" | "unavailable", out, in, broken, hiddenCount }`. Each row
   carries the neighbour path, display title, status emoji, group `{ key, label }`,
   `mutual`, `visibleCount`, `hiddenCount`, `newestDate`, and mention positions (line/ch
   in the source file) for jumps. Outbound rows store positions in A; inbound rows store
   positions in the source record.
4. **Memoization:** build one pass per album, keyed by a membership fingerprint. Expose
   an invalidation API driven by `metadataCache` `changed` / `resolved` / `deleted` and
   vault `rename` events for paths under the album folder. Remove old edges before
   adding new ones. While the cache is cold, serve the last warm snapshot (the Prose
   cabinet's `cabinetProseWarmChildren` pattern, bounded). Never report "no links" when
   the cache is unavailable.
5. **Snippet helper (pure):** given source text and a mention position, return the
   containing note bullet as one line, with its stamp removed and Markdown stripped,
   clamped for display. The cabinet calls it lazily. The index itself never reads
   bodies.
6. **Tests (fixtures):**
   - Walk-line link excluded; an authored body link to a walk neighbour counted.
   - The album note, `tracks/` pages, nested files, and self-links excluded.
   - An embed counts once.
   - Heading and block suffixes resolve to the record.
   - A frontmatter link property counts; `parent` and `type` do not.
   - Mentions inside a `#hide` subtree count as hidden. A pair with one visible and one
     hidden mention keeps its row with `visibleCount` 1.
   - An explicit `<album>/missing` link is broken; a bare unresolved name and a
     `tracks/` path are not.
   - Mutual pairs are marked; rows are deduplicated with `×N` counts.
   - Walk order with and without `walk_by`.
   - Scaling guard: an N vs 4N album does one index pass per album, reads no bodies, and
     grows roughly linearly.
7. **Docs:** add a "Record links" section to bob-cli `docs/records.md` (next to "Hidden
   notes") stating the rule above. Read the `docs.md` reference memory first. The plugin
   UI docs land in links-cabinet.
8. Run `npm run build`, `npm test`, and `bob plugins sync`. The model is inert until the
   cabinet uses it, but sync keeps the vault build current.

## Phase links-cabinet — Links cabinet on record cards and the Walk footer rename

Repositories: `bob-plugins` (main work) and `chezmoi` (Bryan's config). Open both with
`/sase_repo` and read their `AGENTS.md` files.

1. **Cabinet kind:** add
   `links: { noun: "Links", role: "content", rank: 68, defaultOpen: false }` to
   `PROPERTY_CARD_CABINET_KINDS`. That rank sorts it after every existing content kind
   and directly above config/properties. On a record card it is the only extra, so its
   keycap is `-1`.
2. **Derived provider:** model it on `241tc-plugin-cabinet-prose.js` and register it
   through `propertyCardRegisterCabinetProvider` for species `record`.
   - `applies` is synchronous from the index snapshot and returns `summary` plus `count`
     = displayed rows (out + in). It returns `null` for zero links (ADJ-7) and for a
     cold, never-warm host.
   - `buildBody` is lazy, and `paintKey` is a digest of rows plus hidden and broken
     counts.
   - No absorption claim, no Sync action, no writes, and no bob spawns.
3. **Record card hosting:** extend the record sheet foot
   (`242kc-plugin-record-sheet-foot.js`) and the shared stack/foot adapter
   (`240wl-plugin-cabinet-stack.js`, `240r-plugin-property-card-foot-adapter.js`) so a
   record card mounts the cabinet stack with the Links extra above Properties.
   - A record with no links keeps today's foot exactly, including the details fold as
     its lone `--` rung.
   - A linked record uses the standard ladder: Links is rung `1`, and the details fold
     stops being a rung, as on area and project cards with extras.
   - Verify the `-` pick preview text, its screen-reader announcement, and the `-1`
     keycap.
4. **Look.** Use standard cabinet chrome (drawer front plus tray). The design to build:

   ```text
   ▾ Links                  → 2 · ← 8                                   -1
     LINKS TO · 2
     → ⚓ Host-owned Completion    🧰 Agent Workbench   ⇄   ×2   Dec 8   ↧
     → ⚓ Agents Are Single-Turn   🔁 Turn, Session…         Dec 8      ↧
     LINKED FROM · 8
     ← 📎 A Gate Is an OR of ANDs                        ×2   Dec 8
          Fold → to do the gate's anatomy in one sentence: OR names …
     ← 📎 Bead Lifecycle           🔮 Future Work             Dec 8
          Alternative host: Plan Mode is a Gate, where the post …
   ▸ Properties · 11 keys                                               -0
   ```

   - **Closed header:** `→ N · ← M`, plus `· K hidden` when relevant and an amber
     `⚠ N broken` chip when relevant.
   - **Lanes:** `LINKS TO · N` then `LINKED FROM · M`. The direction glyph is accent `→`
     or muted `←`, and the lane header and accessible name say the direction in words,
     never by color alone.
   - **Row:** status emoji and title as an internal link, with hover preview and
     Mod-click/middle-click for a new tab. Show a group chip only when the neighbour's
     walk group differs from this record's. Then `⇄` for mutual pairs, `×N`, and the
     newest-mention date in dated albums.
   - **Outbound rows** end with a `↧` button that jumps to the first mention in this
     note.
   - **Inbound rows** carry one muted snippet line from the newest visible mention. It
     is read lazily with `vault.cachedRead` only while the cabinet is open, into a
     reserved line height so filling never shifts layout. Clicking the snippet jumps to
     the mention in the source record.
   - **Broken rows** render dotted with `· not in <Album>`. They never create notes on
     click, and problems never auto-open the cabinet.

5. **Hidden mentions:** apply the `hidden_links` decision.

   > [!decision] hidden_links = exclude_reveal
   >
   > Rows and counts use visible mentions only. The header and lane footers show a quiet
   > `K hidden` count, and a session-only "Show hidden" control reveals hidden-only
   > rows, muted with an eye-slash. Hidden text is never used as a snippet.

   > [!decision] hidden_links = include_muted
   >
   > Hidden-only rows always list muted with an eye-slash, and no reveal control exists.
   > Hidden mentions add to `×N`, but hidden text is never used as a snippet. The
   > threshold count includes these rows.

6. **Defaults:** the threshold count is displayed rows. Open state stays session-latched
   through the existing `240wn` / `240wb` machinery: explicit toggles win, and a live
   count change never folds an open cabinet.
7. **Liveness:** subscribe to the index invalidation. A capture commit that adds a link
   from A to B repaints a mounted card for B without reopening it.
8. **Accessibility and responsiveness:** labelled lists per lane, focusable rows with
   visible focus, at least 32px targets, clamping below 28rem (the snippet and chip shed
   first), reduced motion, and forced colors.
9. **Footer rename (record cards only):** in `124-links-walker-footer.js`, the record
   label becomes `Walk 3/104` / `Walk ⟳` and the tooltip copy follows. Other note types
   are unchanged. Update the footer tests.
10. **Docs:**
    - bob-plugins `docs/record-card.md`: a new "Links cabinet" section linking bob-cli
      `docs/records.md` "Record links", and the "Record walk position" copy updated to
      `Walk`.
    - `docs/cabinets.md`: a kinds-table row `Links | Links | content | Record cards`, a
      count-table row "Displayed rows (deduped, both lanes)", and `links` in the
      card-type/kind key lists.
    - Run `npm run docs:check`.
11. **Config:** in chezmoi `home/dot_config/bob/config.yml`, under `cabinets:`, add
    `record: { links: { open_up_to: 10 } }` with a one-line comment saying it counts
    displayed, deduplicated rows. Apply it per the chezmoi repo's conventions.
12. **Verify:**
    - Run `npm run build`, `npm test`, `npm run validate` (and `npm run test:perf` if
      perf suites cover cabinets), then `bob plugins sync`.
    - Provider tests: applies, summary, count, and paintKey; threshold open/closed at 10
      and 11 rows; ladder plans on record cards with and without links; footer label;
      hidden handling; broken rows.
    - If Obsidian is reachable, do a live pass: `plan_mode_is_a_gate` opens with `← 8`
      in walk order with snippets; `sase_is_a_meta_harness` starts closed with
      `→ 6 · ← 10`; no record shows walk neighbours, track pages, the album index, or
      itself. Otherwise say the live pass is unverified.

## Phase record-ref-grammar — `#stem` record refs in capture grammar (bob-cli)

Lane cost: `capture-parse` and `capture --dry-run`/commit on record items only. The
item's album `FolderIndex` is already loaded for record items, and task drafts pay
nothing new.

1. **New module** `src/native/capture_language/record_ref.rs` holds the lexer and
   resolution, called from `record.rs`.
2. **Token:** a `#` at a Tasks-style left boundary (line-text start, whitespace, `(`,
   `[`, `{`), followed by a maximal `[\p{L}\p{N}_/-]+` run. Trailing punctuation and
   apostrophes stay prose (`(see #first_watch).`, `#first_watch's`).
   - A run containing `/` refuses with a Keep-as-text rewrite only, since it would be a
     nested tag.
   - An all-digit `#123` resolves if a stem matches; otherwise it stays literal, since
     it is not an Obsidian tag.
   - Protected regions reuse the shared lexer's rules that `type_marker::collect_item`
     and `is_exact_hide_tag` rely on: code spans, `\#` escapes, `%%…%%` and HTML
     comments, wikilink interiors, link destinations, autolinks, and URLs.
3. **Placement (ADJ-3/4):**
   - Refs live only in note bullets (first-level, nested, and inside bold groups) and an
     update's parent-line text.
   - A tag-shaped token in a create title refuses with `record_ref_in_title` ("put the
     link on a bullet", plus a Keep-as-text rewrite).
   - Field values stay opaque, and exact `#hide` on a note bullet stays reserved.
   - In note text, the `#TYPE` branch of `refuse_record_markers` gives way to ref
     resolution, so a configured type name has no special meaning there. Every other
     marker (`%` directives, `&`, `*`, `~`, …) keeps `record_marker_unsupported`.
4. **Resolution:** resolve against one album snapshot per transaction. Dry-run and
   commit produce identical bytes, and any refusal fails the whole batch with no partial
   writes. Bulk drafts resolve each record item against its own album; task items are
   untouched.
   - Match case-insensitively among addressable sibling stems
     (`is_addressable_update_stem`). An exact-case match wins; several case-fold matches
     refuse and list the candidates.
   - A ref to the current record refuses with `record_ref_self`. For an update that is
     the target stem; for a create, the new stem.
   - Unknown tokens follow the `unknown_hash_word` decision.

   > [!decision] unknown_hash_word = refuse
   >
   > An unmatched token refuses with `record_ref_unknown` through capture's existing
   > refusal-rewrite mechanism (the one the trailing `s:` / `z:` / `$` teaching rewrites
   > use). It offers at most three did-you-mean rewrites (`FolderIndex::nearest_stems`
   > plus title/alias matches) and a final "Keep as text" rewrite to `\#word`.

   > [!decision] unknown_hash_word = prose
   >
   > An unmatched token is written literally, as today, and only resolved tokens expand.
   > `capture-parse` still marks the span `unknown` so clients can warn, and
   > `record_ref_unknown` is never raised. The grammar change remains `!` because
   > matching tokens change meaning.

   > [!decision] clock_tag_spellings = uniform
   >
   > `#on`, `#off`, `#offclock`, `#off-clock`, and `#untracked` in record note text get
   > no exception. The changelog-visible `!` commit body names this compat change.

   > [!decision] clock_tag_spellings = literal
   >
   > Those five exact spellings bypass resolution in record note text and stay literal,
   > preserving today's behavior. Add a test for each.

5. **Expansion:** write `[[<album_dir>/<stem>|<Title>]]`. The title follows the album's
   title rule, and the alias is sanitized with the same helper that renders `[!records]`
   index rows (find it under `src/native/records/` or `src/native/albums/`).
   `bob records new|update` envelopes are unchanged.
6. **JSON (additive):**
   - `capture-parse` gains `record_ref` spans with
     `state: resolved | unknown | self | in_title`, plus target `path` and `title` when
     resolved.
   - Parse, dry-run, and commit payloads gain `record.links` and `note_files[].links`
     arrays of `{ stem, path, title, span }`.
   - Human success copy appends `· +N links → <Title>[, <Title>…]`.
7. **Grammar:** set `GRAMMAR_REVISION = 44` with a doc-comment paragraph and update the
   `grammar: 43` mention in `capture_complete/cli.rs` and any grammar golden tests.
8. **Out of scope:** quoted titles, `|alias` syntax, cross-album `#`, forward refs to
   records created in the same draft, and creating records from unmatched refs.
9. **Docs:** update `docs/capture.md` and `docs/records.md`. In `docs/records.md`, the
   record-note marker paragraph (~line 1169) and the "Hidden notes" cross-reference must
   describe record refs. Read the `docs.md` reference memory first.
10. **Tests** (`capture_language/tests`, `tests/cli/capture/` record cases):
    - `- complements #plan_mode_is_a_gate` writes the aliased wikilink.
    - Case-insensitive match; exact-case tie-break.
    - Unknown, self, and title refusals with rewrites, writing nothing.
    - `#hide` stays reserved; field values and code spans stay inert; `C#`, `##`, and
      `\#x` stay prose.
    - `(see #stem).` keeps its punctuation.
    - Nested `/` refuses; all-digit fallthrough.
    - Bulk drafts with two albums; task items keep `#type`.
    - Dry-run/commit byte parity; the JSON span and links arrays.
11. **Bench and guards:** run `scripts/dev/bench_capture` before and after for the parse
    and dry-run lanes on a record draft and on a plain task draft. Add a file-open
    counter guard that a task draft opens no album files, plus an N vs 4N album scaling
    guard. Record the numbers in the commit body.
12. **Commit:** `feat(capture)!: ...` (one `!` commit carrying the refusal change and
    grammar 44). No `Cargo.toml` version or `CHANGELOG.md` edits.

## Phase record-ref-completion — `record_ref` completion context (bob-cli)

Lane cost: `capture-complete` (and `capture-rewrite` for `/`) on record items. Budgets:
the `#` menu keystroke ≤ 50 ms, picker first open ≤ 100 ms, and local filter ≤ 16 ms
(Mac p95).

1. **Context:** add `CompletionContext::RecordRef` (`record_ref`). In `completion.rs`,
   claim it before the `TaskType` branch when the item is a syntactic record route and
   the caret is on a `#` token in note text, using the record-ref-grammar lexer. In a
   create title or a field value, `#` opens no menu: neither record nor type. Task items
   are unchanged.
2. **Candidates:** read the same `FolderIndex` `record_target` uses
   (`capture_complete/records.rs`). Never offer the current record. Rows reuse the
   `record_target` row shape plus:
   - `replacement` and `cursor_after` per `accept_insert_form`;
   - `group { key, label }` from `walk_by`;
   - `detail` = the first suggested text field;
   - an `already_linked` badge (still selectable), computed from the current record's
     body for updates only, with no other bodies read;
   - a `#hide` utility row while the query prefixes `hide`;
   - an album header (`Link a zettel · 📇 SASE Blog Zettel`);
   - `initial_selection: "none"` on a bare `#`, so Space restores the alias.

   Rows never `auto_apply`.

   > [!decision] accept_insert_form = stem
   >
   > Accept inserts `#stem` with `cursor_after` right after the stem and no trailing
   > space. Commit expands it.

   > [!decision] accept_insert_form = wikilink
   >
   > Accept inserts the final `[[<album_dir>/<stem>|<Title>]]` (with the same alias
   > sanitizer) and places the caret after `]]`. Commit-time `#stem` resolution still
   > ships for typed or pasted tokens.

3. **Ranking:**
   - An empty query lists the current record's group first, then walk order.
   - Typed queries rank in tiers: exact stem or title-slug, then stem/title-word prefix,
     then alias prefix, then subsequence/substring.
   - Ties go same-group-first, then walk order. There is no popularity boost.
4. **Stale responses:** echo the draft revision, caret, and album snapshot the way
   existing lanes do, so the client keeps the latest response and a held Enter can never
   accept and submit.
5. **`/` alias:** add tests that `capture-rewrite --cursor` (`expand_sigil_alias`) turns
   `/` after a space on a record bullet into `#` and that the next completion is
   `record_ref`. A `/` right after `@album/` stays literal.
6. **Performance:** bench `#` on a record bullet for the 107-record eat album and the
   zettel album, before and after (`scripts/dev/bench_capture`). If the per-invocation
   `FolderIndex` load misses budget, serve candidates from validated warm state (a
   vault_cache namespace patched on change) instead of re-walking the album per
   keystroke.
   - Guards: file-open counters, N vs 4N scaling, and zero record-index cost for plain
     task drafts.
   - Payload: keep it bounded (eat is ~32 KB today).
   - Record the numbers in the commit body.
7. **Docs and contract:** update `docs/capture.md` (completion contexts, the `/` alias
   on record notes) and the `capture-complete` help text. The JSON is additive (new
   context, new fields), so no `!` is needed.

## Phase mac-record-refs — Bob Mac Capture record_ref rows, spans, and preview Links row

Repository: `bob-mac-capture`. Open it with `/sase_repo` and follow its `AGENTS.md`
exactly: compile everything, `just portable-check`, a best-effort scratch typecheck on
the mac, `Scripts/macos-ci-check` before landing, and an exact-SHA macOS CI watch to
green with `/sase_monitor` after every push. This is a thin client: no grammar in Swift.

1. **Rows:** map `"record_ref"` → a new `.recordRef` case in
   `Sources/CaptureCore/CompletionRowContent.swift`, reusing the `.recordTarget` row
   surface. Add the group label, the `linked` badge, the dim `#stem` badge, and the
   `#hide` utility row. Honor `initial_selection: "none"` and never auto-apply.
2. **Editor spans:** add a `record_ref` span category, rendered by state (resolved,
   unknown, self, in_title).
3. **Preview:** the Record Card preview (`CaptureRecordPresentation.swift`) gains one
   display-only row, `🔗 Links → ⚓ <Title>[, …]`. It turns amber with refusal chips
   when bob reports unknown or self refs. Success copy shows bob's text verbatim.
4. **Version skew:** verify on hardware or CI that an older app renders new-bob
   `record_ref` rows usably through the `case nil` fallback (document the result). A new
   app with an older bob never sees the context. If the fallback is unusable, stop and
   record a `PROPOSED FOLLOW-UP:` for a negotiated capability flag rather than inventing
   one.
5. **Tests:** CaptureCore and BobMacCapture tests with fixture JSON taken from the
   bob-cli phases' real output (rows, spans, links arrays, refusals).
6. **Docs:** update `docs/capture-panel.md` and `docs/keyboard.md` (`#` and `/` on
   record notes) and run `just docs-check`.
7. **End-to-end:** once a bob build with grammar 44 is installed on the Mac (via the
   release train), create a record with two refs, find it from an inbound row, jump to
   the sentence, rename a target, and delete a source. If no such build is installed
   yet, say the end-to-end pass is pending.

## Memory

> [!decision] memory_record_links
>
> Each change happens in the phase that makes it true, followed by `sase memory init`:
>
> - **record-ref-grammar:** add the decisions record "In A Record Note, `#` Names A
>   Sibling Record". Mark `decisions:capture-sigils-say-where-what-how`
>   superseded-in-part with a back-link, and note the `clock_tag_spellings` outcome.
> - **links-cabinet:** add the glossary term **Record Link**. Update the Record Card
>   strand (Links cabinet, `-1` Links, `Walk 3/104` footer, and a fix for the stale
>   "`-1` toggles Records") and the Cabinet strand (Links on record cards).
> - **record-ref-completion:** update the Capture Alias strand (`/` → `#` opens the
>   record menu on record note text).

> [!decision] memory_record_links = no
>
> No memory edits. Each of those three phases records its change as a
> `PROPOSED FOLLOW-UP:` note on its own phase bead.

## Follow-ups (not in this epic)

Ranked, from the report's phase 3 plus items this plan defers:

1. An Obsidian-side `#` suggester in record bodies via
   `capture-complete --links-only --record-refs -S <record>`.
2. A same-album boost for native `[[` completion inside record notes.
3. Draft-local targets ("In this draft") for linking records created in the same
   capture.
4. A zettel `host` link field as a typed relation (a question for Bryan; editor coverage
   per `decisions:card-editors-cover-authored-type-fields`).
5. `bob records links <album/stem> -f json` and a `record_link_broken` finding in
   `bob albums check`, sharing the Record Link fixtures.
6. Album-level in-degree and orphan triage on the album Records cabinet.
7. Unlinked-mention suggestions (explicit acceptance only).
8. Rename the `n` footer `Links` label on other note types, and the glossary "links
   footer" alias.

## Acceptance (epic)

- Links cabinet:
  - `plan_mode_is_a_gate` opens by default with `← 8` in walk order and snippets.
  - `sase_is_a_meta_harness` (16 rows) starts closed with header `→ 6 · ← 10`.
  - No record lists walk neighbours, track pages, the album index, itself, or the legacy
    eat self-links.
  - `--` steps Links on linked records and still folds details on unlinked ones.
  - The record footer reads `Walk 3/104`.
- Capture:
  - Committing `- complements #plan_mode_is_a_gate` writes the aliased wikilink, an
    already-open target card gains the inbound row live, and the success copy names the
    link.
  - `/` after a space on a record bullet opens the record menu. `#fi` no longer proposes
    `#fix`, and `#h` offers `#hide`.
  - An unknown `#plan_mode_gate` follows `unknown_hash_word`. Create-title and self refs
    refuse. Field values and code spans stay inert.
- Performance and gates:
  - Benches stay inside the frozen Mac p95 table, with no album-body reads on ordinary
    task keystrokes; cold-open and N vs 4N scaling are tested with file-open counters.
  - Mac changes are gated on the exact-SHA macOS CI run.
