---
tier: epic
title: Finish bob-cli-wc - Record Link index and Links cabinet fixes, record_ref contract
  fixes, and Mac record capture fixes
goal: 'Record cards count every same-album link correctly, with #hide children hidden,
  frontmatter links included, and no Obsidian hang or vault-wide repaint, and the
  Links cabinet looks and reads the way bob-cli-wc specified. In Bob Mac Capture,
  Return submits after a +stem ref, a comma restores only where it should, and an
  older app still decodes new-bob record_ref rows.

  '
parent_bead: bob-cli-wc
phases:
- id: links-index-fixes
  title: Record Link index correctness (bob-plugins)
  depends_on: []
  size: medium
  description: 'links-index-fixes: fix the bob-ledger-tools Record Link index so #hide
    subtrees use Obsidian list parent line numbers with a cycle guard, frontmatter
    links count, metadata resolved events stay incremental and notify only changed
    records, snippets drop hidden text and italic stamps, and row dates come from
    mention stamps.'
- id: links-cabinet-fixes
  title: Links cabinet and Walk footer conformance (bob-plugins)
  depends_on:
  - links-index-fixes
  size: medium
  description: 'links-cabinet-fixes: bring the record-card Links cabinet and Walk
    footer up to the bob-cli-wc spec: content-only paint keys, newest-mention snippets,
    group chip only across groups, eye-slash and a two-way Show hidden toggle, labelled
    lanes and focusable rows, album-title broken rows, mode-preserving jumps, the
    Walk empty-state fallback, and ladder tests.'
- id: record-ref-contract-fixes
  title: record_ref Return, group shape, and links copy contract (bob-cli)
  depends_on: []
  size: small
  description: 'record-ref-contract-fixes: in bob-cli, stop the record_ref list from
    reselecting an already-complete +stem, send the record_ref walk group as a string
    plus group_key so older Mac apps decode the rows, add bob''s links success copy
    to the JSON, and align the record_ref tip docs with the copy bob sends.'
- id: mac-record-fixes
  title: Bob Mac Capture record_ref follow-through
  depends_on:
  - record-ref-contract-fixes
  size: medium
  description: 'mac-record-fixes: in bob-mac-capture, decode the new record_ref group
    shape, scope the comma restore to record_ref, render bob''s links copy and refusal
    messages, test the A9 input states against real bob fixtures, fix the #hide row
    hint and the stateless span color, update the docs, and watch exact-SHA macOS
    CI.'
proposed_by: bbugyi200.athena.bob-cli-wc.land
proposed_with: claude/opus
create_time: 2026-12-09 19:32:06
status: done
bead_id: bob-cli-wc.8
---

- **PROMPT:** [prompts/202612/record_links_landing_fixes.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/record_links_landing_fixes.md)
- **PARENT:** [202612/record_ref_plus_and_sections.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/record_ref_plus_and_sections.md)
- **BEAD:** [bob-cli-wc.8](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-wc/bob-cli-wc.8.md)

# Plan: finish bob-cli-wc (Record Link fixes, record_ref contract, Mac follow-through)

## Why this epic exists

This is the remaining work the land agent for epic `bob-cli-wc` found while verifying
it. `bob-cli-wc` implemented `plan:202612/record_ref_plus_and_sections.md`. Its seven
phases are closed, and the bob-cli grammar work (`+stem` refs, `record_ref` /
`record_tag` / `record_section` completion, record H2 section bullets) checks out
against the plan. But source review and reproduction found these epic-caused gaps:

- **bob-plugins (`bob-ledger-tools`):**
  - The Record Link index can hang Obsidian and misreads `#hide` subtrees.
  - It drops every frontmatter link.
  - It rebuilds and repaints on every vault edit.
  - The Links cabinet misses several items of its spec.
- **bob-cli:** `record_ref` completion keeps reselecting a finished `+stem`. Its rows
  send `group` as an object, which breaks older Mac decoders.
- **bob-mac-capture:**
  - The comma restore leaks onto Parent Task commas.
  - The A9 input states are mostly untested.
  - Its fixtures were hand-written rather than taken from bob.
  - Its links copy is rebuilt in Swift instead of coming from bob.

When this epic lands, its land agent resumes the interrupted `bob-cli-wc` landing
through `parent_bead`. This plan does **not** close `bob-cli-wc`, run its symvision
pass, or mark its plan file done.

Lineage and earlier decisions stay as `bob-cli-wc` set them:

- `record_sections = full`;
- `plus_non_ref = prose`;
- `cross_album_ref = refuse`;
- `section_catalog = record_only`.

Do not re-ask them. The shared contracts (the Record Link rule and the record capture
tokens) are in `plan:202612/record_ref_plus_and_sections.md`. Read them with
`sase artifact read plan:202612/record_ref_plus_and_sections.md "<why>"`:

- "Shared contract: the Record Link rule";
- "Phase record-link-index";
- "Phase links-cabinet";
- "Phase mac-record-capture".

The cabinet sub-plan is `plan:202612/record_links_cabinet.md`.

### Governing decisions

- `decisions:cabinets-absorb-catalogs-at-render-time`: the Links cabinet stays derived,
  read-only, and hides nothing.
- `decisions:tree-notes-walk-sibling-rings`: the record walk is unchanged. Only the
  footer's record label and its empty-state copy are touched.
- `decisions:album-tracks-are-stored-projections`: track pages never contribute links.
- `decisions:record-plus-names-a-sibling`: the `+stem` contract is unchanged. This epic
  fixes only completion selection and the JSON row shape.
- `decisions:record-section-bullets-select-record-h2s`: unchanged. The Mac only renders
  `record_section` rows correctly.
- `decisions:mac-capture-is-a-thin-client`: bob owns copy, rows, spans, and alias
  proofs. The JSON grows additively, and older apps must still decode it (the `group`
  fix exists for this reason). Swift gains no grammar.
- `decisions:capture-keystrokes-have-latency-budgets`: the bob-cli phase names its lane
  (`capture-complete` on record items) and benches with `scripts/dev/bench_capture`
  before and after.
- `decisions:capture-type-expansion-types-the-lead`: record refs never auto-apply.
- `decisions:bob-cli-releases-ride-a-daily-train`: never edit `Cargo.toml` versions or
  `CHANGELOG.md`.
  - `record_ref` has not shipped yet: `v0.8.0` predates `21d00ce3`. So reshaping its
    `group` field is not a released-contract break and carries no `!`.
  - Re-check this with
    `git merge-base --is-ancestor 21d00ce3 $(git describe --tags --abbrev=0)`. If a
    release containing `21d00ce3` has shipped by the time you work, mark the commit `!`
    and name the change in its body.
- `decisions:decision-rules-are-read-at-planning-time`: phase workers re-read any
  decision above before changing governed behavior this plan does not spell out.

## Plugin lane (bob-plugins)

### Phase links-index-fixes — Record Link index correctness (bob-plugins)

Repository: `bob-plugins`, plugin `bob-ledger-tools`. Open it with `/sase_repo` and read
its `AGENTS.md` (fragment builds, `npm run build`, and the 1000-line fragment cap). The
index lives in `plugins/bob-ledger-tools/src/242ib-plugin-record-links-model.js` (986
lines, introduced by bob-plugins `dfd242eb`). Split it into a second fragment before you
add code: register the new fragment in `src/fragments.json` in manifest order and extend
the matching `374k-exports-*` test exports.

1. **`#hide` subtrees use line numbers.** Obsidian's `ListItemCache.parent` is the
   parent item's start **line number**. Root items carry a negative value.
   - `recordLinkIndexParentIndex` (~line 249) currently returns `parent` as an array
     index whenever `parent < items.length`. Resolve parents only by matching
     `position.start.line`.
   - Guard every ancestor walk (~lines 304-307) against cycles with a visited set or a
     step cap of `items.length`, so a malformed cache can never loop.
   - Rewrite the test fixtures so `parent` carries line numbers, as Obsidian does.
   - Regression tests:
     - a `#hide` bullet on line 8 with children on lines 9-12 hides lines 8-12;
     - a nine-bullet nested outline with `#hide` on a deep bullet terminates and hides
       only that subtree;
     - a cyclic or out-of-range `parent` terminates.
2. **Frontmatter links count.** `FrontmatterLinkCache` entries carry `key`, `link`, and
   `original`, but no `position`. `recordLinkIndexCollectMentions` (~line 339) drops
   every mention without a position.
   - Give frontmatter mentions a frontmatter location: the start of
     `cache.frontmatterPosition`, plus the key.
   - Skip only `parent` and `type`.
   - Never apply the walk-line or hidden filters to frontmatter mentions.
   - Add a fixture with no `position` field.
3. **Incremental `resolved`.** Obsidian fires `metadataCache` `resolved` with no file
   after edits anywhere in the vault. Today that triggers a full vault rescan, rebuilds
   every loaded album, and notifies every subscriber (~lines 738-774 and 879).
   - Process only the source paths queued by `changed`, `deleted`, and `rename` since
     the last flush.
   - Rebuild a whole album only when its membership changed.
   - Notify only subscribers whose record's rows, hidden count, broken count, or state
     actually changed.
   - Add a test: one `resolved` with no queued album paths does zero cache reads and
     sends zero notifications. An edit to a daily note does not notify a record
     subscriber.
4. **Cold-window snapshot.** A mounted card must keep its last warm snapshot while
   subscribed. Today the global 512-entry cache can evict it when a large album
   rebuilds. Pin the last warm snapshot per subscribed path and release it on
   unsubscribe.
5. **Snippet helper** (pure, ~lines 968-975):
   - exclude the lines of any `#hide` subtree, so hidden text is never a snippet;
   - strip bob's italic `*YYYY-MM-DD HH:MM* — ` stamp lead as well as the legacy bold
     stamp;
   - keep it Markdown-stripped and clamped.
6. **Row dates.** `newestDate` must be the newest stamped mention date: the italic stamp
   on the mention's first-level note bullet, in albums whose notes carry stamps.
   - It is not the source record's `created` or `date` (~lines 74-86 and 471-489).
   - Rows in albums without stamps carry no date.
   - Each mention exposes its own stamp date, so the cabinet can pick the newest visible
     mention.
7. Run `npm ci` if `node_modules` is missing, then `npm run build`, the focused suites
   (`scripts/test-ledger-tools-cabinets-links.cjs`, the record-links model tests, and
   `scripts/test-ledger-tools-record-walk.cjs`), and full `npm test`, then
   `bob plugins sync`.
   - A failure of `test-ledger-tools-nav-groups-tree-performance.cjs` under host load is
     the known flake `bob-cli-vi`. Do not fix it here.
8. Docs: if behavior described in bob-cli `docs/records.md` "Record links" or
   bob-plugins `docs/record-card.md` changes, update them and run `npm run docs:check`.
   bob-cli `docs/reference/json-outputs.md` already fails the word budget (`bob-cli-s2`)
   and is not this phase's to fix.

### Phase links-cabinet-fixes — Links cabinet and Walk footer conformance (bob-plugins)

Same repository and rules. The cabinet is `src/241tg-plugin-cabinet-links.js` (998
lines). Split it before adding code. The record foot is
`src/242kc-plugin-record-sheet-foot.js`, and the footer is
`src/124-links-walker-footer.js`.

1. **Content-only repaint.** Remove the per-notification counter from the cabinet's
   `paintKey` (~lines 153-162 and 672) and from the record card signature
   (`242kc-plugin-record-sheet-foot.js` ~lines 98-110).
   - `paintKey` digests displayed rows plus the hidden count, broken count, and state.
   - Test: a notification that leaves rows unchanged does not rebuild the card or
     re-read snippets. An open cabinet keeps keyboard focus.
2. **Snippet choice.** An inbound row's snippet comes from its newest visible mention,
   using the index's per-mention stamp dates, else the last mention in document order.
   It is not the last stored position (~lines 261-269).
3. **Dates.** Render `newestDate` as a short month-day (`Dec 8`) and only when present
   (~lines 453-461).
4. **Group chip.** Show the chip only when the neighbour's walk group differs from this
   record's group (~lines 420-431).
5. **Hidden rows and Show hidden.**
   - Revealed hidden-only rows show an eye-slash marker and muted styling (~lines
     394-397).
   - "Show hidden" becomes a session-only toggle that can hide again (~lines 349-373),
     with an `aria-pressed` state.
6. **Accessibility.**
   - Each lane list gets `aria-labelledby` pointing at its lane header.
   - Rows are focusable with a visible focus ring.
   - Each title link's accessible name states the direction ("Links to <Title>" or
     "Linked from <Title>").
   - Shedding the snippet and chip below 28rem uses a container query on the cabinet,
     not a viewport media query.
   - Keep the 32px targets, reduced motion, and forced colors.
7. **Broken rows** read `· not in <Album title>`, the album's display title, not its
   folder name.
8. **Jumps.** `↧` and snippet clicks open the mention in the leaf's current view mode,
   scrolled to the mention line. They do not force Source mode through
   `recordSheetOpenSource`. Mod-click and middle-click still open a new tab.
9. **Walk footer fallback.** A record whose walk is missing, stale, or damaged falls
   back to the label `Walk` (`124-links-walker-footer.js` ~line 138). But the
   empty-state check (~line 345) still matches `"Links"`, so the tooltip renders a
   dangling `⇄ Walk · `. Make the empty-state check label-agnostic, so records read
   `⇄ Walk · no ‹ / › links in this note` (or the equivalent existing copy). Add footer
   tests for record and non-record notes.
10. **Ladder tests.** Cover the record-card ladder with and without the Links cabinet:
    - the `-` pick preview text;
    - its screen-reader announcement;
    - the `-1` keycap;
    - the details fold as the lone `--` rung when there is no cabinet.
11. **Docs.** Make bob-plugins `docs/record-card.md` and `docs/cabinets.md` match the
    shipped behavior, then run `npm run docs:check`. Same `bob-cli-s2` caveat as the
    previous phase.
12. **Verify.**
    - Run `npm run build`, the focused suites, full `npm test`, `npm run validate`, and
      `npm run test:perf` if it covers cabinets.
    - Run `bob plugins sync`, then confirm the vault's
      `~/bob/.obsidian/plugins/bob-ledger-tools/main.js` matches the build.
    - If Obsidian is reachable, do a live pass:
      - `sase_blog_zettel/plan_mode_is_a_gate` shows its inbound links in walk order,
        with snippets.
      - `a_gate_never_blocks_an_agent` keeps its `#hide` children hidden.
      - Typing in a daily note does not repaint an open record card.
      - The footer reads `Walk N/M`.

      Otherwise state that the live pass is unverified.

## Capture lane (bob-cli, then bob-mac-capture)

### Phase record-ref-contract-fixes — record_ref Return, group shape, and links copy (bob-cli)

**Lane cost:** `capture-complete` on record items, plus additive fields on
`capture-parse` / `capture --dry-run` / commit JSON for record items. Task drafts pay
nothing new. Bench `+` on a record bullet (eat and zettel albums) with
`scripts/dev/bench_capture` before and after, and put the numbers in the commit body.

1. **No reselect loop.**
   - Today `bob capture-complete` at the end of a complete
     `- see +agents_are_single_turn` on `@sase_blog_zettel/plan_mode_is_a_gate` returns
     `context: record_ref` with one exact row and no `initial_selection`. So a client
     that re-requests completion after accepting a row keeps re-accepting it, and Return
     never submits.
   - In `src/native/capture_complete/engine.rs` (the initial-selection rules near the
     `RecordRef` branch), return `initial_selection: "none"` for `record_ref` whenever
     the query case-folds equal to a candidate's stem and the caret sits at the token's
     end.
   - Make `continuation` optional on `RecordRefCandidate`
     (`src/native/capture_complete/model.rs` ~line 1234, `records.rs` `record_ref_menu`)
     and omit it on `record_ref` rows, because nothing follows a ref.
   - Tests:
     - an exact typed stem opens with `"none"`;
     - a strict prefix keeps today's selection;
     - `record_ref` rows carry no `continuation`.
2. **Older-app-safe `group`.**
   - Every other completion row family sends `group` as a string, and Bob Mac Capture
     before `e65a72d` decodes `group` as `String` with `decodeIfPresent`. So the
     object-valued `record_ref` `group` (`RecordRefGroup { key, label }`) makes the
     whole response undecodable there.
   - Serialize `record_ref` rows as `group: "<label>"` plus `group_key: "<key>"`.
   - Update `docs/reference/json-outputs.md` and the tests.
3. **Links copy in JSON.**
   - `links_success_copy` (`src/native/capture_language/record_ref.rs` ~line 1123) feeds
     only human output today. Add it as an additive string field next to every
     `record.links` / `record_note.links` array in the parse, dry-run, and commit JSON,
     for example `links_copy`. The field is omitted when there are no links.
   - Then the Mac can show bob's copy verbatim.
4. **Tip copy.**
   - The `record_ref` alias stamp's position phrase is `"on a record note"`
     (`src/native/capture_language/rewrite.rs` ~line 1719).
   - `docs/capture.md` (~line 10847) claims the tip reads "link a record".
   - Bob owns the copy: correct the doc to describe what bob sends, and keep the phrase
     true.
5. **Grammar.** Bump `GRAMMAR_REVISION` by exactly one from the value you find, with a
   doc-comment paragraph naming the `record_ref` exact-stem selection and row-shape
   change. Update the `grammar: N` help text and goldens the same way earlier phases
   did.
6. **Docs budget.** Read the `docs.md` reference memory first. `json-outputs.md` is
   already over its 6000-word cap (6005, tracked by `bob-cli-s2`).
   - Pay for the words you add by tightening the `record_ref` / `record_section` text
     `bob-cli-wc` added there.
   - If `just docs-check` then passes, add a note to `bob-cli-s2` saying so.
7. **Verify** with `just check` and `just docs-check`.
   - `just check` currently fails one lib test,
     `planning_each_template_matches_planning_its_expansion`. That failure was caused by
     `5e5a1b0d` and is recorded on epic `bob-cli-w6`. It is not this phase's to fix;
     report it as pre-existing if it still fails.
   - Commit `feat(capture): ...`; see the release-train note above about `!`.

### Phase mac-record-fixes — Bob Mac Capture record_ref follow-through

Repository: `bob-mac-capture`. Open it with `/sase_repo` and follow its `AGENTS.md`
exactly:

- run `just portable-check`;
- run the best-effort scratch typecheck on the Mac;
- run the macOS pre-landing gate;
- after every push, watch the exact-SHA macOS CI run to green with `/sase_monitor`.

This is a thin client: Swift gains no grammar.

1. **Decode the new shape.** Read `record_ref` `group` (a string label) and `group_key`.
   Also tolerate the object form while unreleased dev bobs still send it.
   - Update `docs/protocol.md`'s version-skew rows: an app before `e65a72d` now decodes
     new-bob `record_ref` rows through its generic row. Show this with a test that uses
     the pre-`e65a72d` decoding shape.
   - State the real result for `record_tag` and `record_section` too.
2. **Return submits.** With bob's new `record_ref` rows (no `continuation`, `"none"` on
   an exact stem), accepting a row and then pressing Return submits the draft. Test both
   cases:
   - accept, then Return;
   - a hand-typed full stem, then Return.
3. **Comma restore scope.** The `(",", "+")` entry in the modifier-alias openers
   (`Sources/BobMacCapture/CapturePanelModel.swift` ~line 25190) arms Space/Escape
   restore and the fast `,,` literal for every `,`→`+` rewrite. Arm it only when bob's
   `response.alias?.id == "record_ref"`, so Parent Task commas keep their previous
   behavior. Test both.
4. **A9 input states,** driven through bob's real rewrite replies rather than hand-built
   restore state:
   - Undo restores `,`;
   - paste stays inert;
   - on an empty alias-opened list, Space restores `, ` and Escape restores `,`;
   - accept never submits on the same Return;
   - a stale response never authorizes a write;
   - the `record_ref` tip shows on the completion list.
5. **Real fixtures.** Regenerate the `record_ref`, `record_tag`, `record_section`, span,
   links, and refusal fixtures from the bob-cli phase's build (`bob capture-complete`
   and `bob capture-parse` on a temp vault).
   - For example, `record_section` create rows are `kind: "record_section"`, `level: 2`,
     `creates: true`.
   - The `#hide` row inside a `record_section` list gets its own hint, not "Files a note
     in this record section." (`Sources/CaptureCore/CompletionRowContent.swift` ~line
     1372).
6. **Preview.**
   - Show bob's new links copy field verbatim in `CaptureRecordPresentation.swift`
     instead of rebuilding it (~line 328).
   - Refusal chips show bob's diagnostic message, not the raw code (~line 336). They are
     scoped to the current record item's diagnostics, not every diagnostic in the draft
     (~lines 795 and 816).
7. **Rows and spans.**
   - The `record_ref` row's spoken label starts with "Link record <Title>".
   - A `record_ref` span with no state renders neutral, not link-blue.
   - If Tab on an open `record_ref` list on an active Record Card moves to a field
     instead of accepting the row, make Tab accept the row. Test it.
8. **Docs.**
   - `docs/keyboard.md` and `docs/capture-panel.md` document `+` / `,` and `- #` / `/`
     on record notes.
   - Fix the ambiguous "Undo restores it in one step" sentence (`capture-panel.md` ~line
     230).
   - Run `just docs-check`.
9. **Pending checks.** The Mac latency report (`Scripts/capture-perf-report`) and the
   end-to-end record pass need a bob carrying these grammar revisions installed on the
   Mac. Run them if one is installed. Otherwise say plainly in your bead note that both
   are pending.

## Acceptance (this epic)

1. A `#hide` root's children are hidden in counts and never appear in snippets.
   Frontmatter link properties count. No outline shape can loop the index.
2. Editing an unrelated note neither rescans the vault nor repaints record cards.
3. The Links cabinet matches the `bob-cli-wc` look-and-feel spec:
   - newest-mention snippets and month-day dates;
   - group chip only across groups;
   - eye-slash rows and a two-way Show hidden toggle;
   - labelled lanes and focusable rows;
   - album-title broken rows;
   - mode-preserving jumps.

   The record footer's empty state reads cleanly.

4. On a record note, Return submits after accepting or fully typing a `+stem`.
5. An older Mac app decodes new-bob `record_ref` responses. The Mac shows bob's links
   copy and refusal messages verbatim.
6. Delivery:
   - plugin rebuild, `npm test`, and `bob plugins sync`;
   - bob-cli `just check` (except the known `bob-cli-w6` test) and docs checks;
   - Mac `just portable-check`, the macOS gate, and an exact-SHA CI watch;
   - no `Cargo.toml` version or `CHANGELOG.md` edits.
