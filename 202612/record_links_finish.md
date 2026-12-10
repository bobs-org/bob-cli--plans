---
tier: epic
title: Finish bob-cli-wc.8 - record-note comma rewrite, live Record Link dates and
  cabinet fixes, and real-reply Mac record tests
goal: 'On a record note, bob''s capture-rewrite answers a typed comma with the record_ref
  alias, so Bob Mac Capture''s comma restore and record_ref tip work against real
  bob. Record cards show real mention dates, pick the right snippet, scroll jumps
  in every view mode, and are deployed to the vault. The Mac''s Return, comma, and
  A9 behavior is proven against real bob replies rather than hand-edited fixtures.

  '
parent_bead: bob-cli-wc.8
phases:
- id: record-comma-rewrite
  title: Record-note comma rewrite loads the record policy (bob-cli)
  depends_on: []
  size: small
  description: 'record-comma-rewrite: make bob capture-rewrite load the album record
    policy for a comma or + on record-note text, so it returns the record_ref alias
    and tip instead of parent_task. Add record lanes to scripts/dev/bench_capture
    and bench before and after. Correct the capture-rewrite help and the docs/capture.md
    tip sentence.'
- id: record-links-live
  title: Live Record Link dates, snippets, jumps, and deploy (bob-plugins)
  depends_on: []
  size: medium
  description: 'record-links-live: in bob-ledger-tools, derive mention stamp dates
    from note text so dates and newest-mention snippets work against the real ListItemCache.
    Pick fallback snippets in document order without frontmatter mentions, scroll
    jumps in Reading mode, keep in-flight snippets from sticking, and use an eye-off
    icon. Make the fixtures and tests realistic, correct the docs, then build, commit,
    and run bob plugins sync.'
- id: mac-record-real-replies
  title: Mac record_ref behavior proven against real bob replies (bob-mac-capture)
  depends_on:
  - record-comma-rewrite
  size: medium
  description: 'mac-record-real-replies: in bob-mac-capture, restore the real exact-stem
    fixture and make Return submit with bob''s open, unselected record_ref list. Prove
    comma restore and every A9 state against real bob rewrite replies, add a true
    pre-e65a72d decoder test, and make the fixtures reproducible. Fix the docs and
    the app-built Links text, then pass the macOS gate and an exact-SHA CI run.'
proposed_by: bbugyi200.athena.bob-cli-wc.8.land
proposed_with: claude/opus
create_time: 2026-12-10 00:54:49
status: done
bead_id: bob-cli-wc.8.5
---

- **PROMPT:** [prompts/202612/record_links_finish.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/record_links_finish.md)
- **BEAD:** [bob-cli-wc.8.5](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-wc/bob-cli-wc.8.5.md)

# Plan: finish bob-cli-wc.8 (comma rewrite, live Record Link fixes, real-reply Mac tests)

## Why this epic exists

The land agent for epic `bob-cli-wc.8` verified its four closed phases against source,
tests, and live `bob` output. Most of the work is real. These epic-caused gaps remain:

- **bob-cli:** `bob capture-rewrite` never loads the record policy for a comma.
  - Reproduced on master `7b19081e`: `@eat/30_burger` + `\n- note ,` with the cursor at
    the end returns `alias.id: "parent_task"`, while `capture-complete` at the same
    caret returns `context: "record_ref"`.
  - Cause: `src/native/capture_rewrite.rs` (~lines 486-522) loads `record_store` only
    for requirement or drawer markers and for an album `/`. So
    `capture_language::record_ref::record_completion_at` gets `policy: None` and returns
    `None`, and the `record_ref` branch of `expand_parent_task_comma_alias`
    (`src/native/capture_language/rewrite.rs` ~lines 1700-1716) never fires.
  - `sigil_alias_tip_with` likewise answers a typed `+` on record text with the
    `parent_task` tip.
  - Grammar 45 documented the `record_ref` alias, but the CLI never delivered it.
- **bob-plugins (`bob-ledger-tools`):**
  - Mention stamp dates are always null in production.
    `recordLinkIndexMentionDateFromCache` (`src/242ib-plugin-record-links-model.js`
    ~line 360) reads `listItems[].original`, which Obsidian's `ListItemCache` does not
    have.
  - `recordLinkIndexMentionStamp` has no runtime caller; only tests use it.
  - So no row date ever renders, and the newest-mention snippet always falls back.
  - The fallback takes the last _stored_ position. Positions are stored as links, then
    embeds, then frontmatter, not in document order, so a frontmatter mention can win
    and render the "Open source mention" placeholder.
  - Jumps call `editor.setCursor` / `scrollIntoView`, which likely do not scroll the
    preview in Reading mode.
  - Every notification bumps a revision counter that discards in-flight snippet reads
    even when the cabinet does not repaint, so snippets can stick at "…".
  - The hidden marker is a "⊘" glyph, not an eye-slash.
  - The tests hide these gaps:
    - the date fixture adds `original`;
    - the repaint test never sends a real subscribed notification;
    - the ladder test uses hand-built data;
    - the album-title test cannot tell a title from a folder name.
  - `docs/record-card.md` claims behavior that production lacks.
  - Phase `bob-cli-wc.8.2` was never deployed. The vault's `main.js` matches `92431b3a`,
    not `ecb1474d`.
- **bob-mac-capture:**
  - The Return-submits test passes only because commit `055f3b21` hand-edited
    `Tests/Fixtures/record-complete-record-ref-exact.json` to `candidates: []`.
    - Real bob returns the exact row with `initial_selection: "none"`.
    - The original test asserted "list visible, nothing selected, Return submits", and
      it failed on macOS CI.
  - Five of the six A9 input-state tests do not exist.
  - The positive comma-restore test was deleted.
  - The "pre-e65a72d" decoding test uses today's tolerant decoder.
  - The fixture generator and README were not updated.
  - `record-complete-record-tag.json` holds a `record_section` reply.
  - `RecordCardView` still builds its own Links text.

When this epic lands, its land agent resumes the interrupted `bob-cli-wc.8` landing
through `parent_bead`, then the `bob-cli-wc` landing. This plan does **not** close
`bob-cli-wc.8` or `bob-cli-wc`, run their symvision pass, or mark their plan files done.

Earlier choices stay final; do not re-ask them:

- `record_sections = full`;
- `plus_non_ref = prose`;
- `cross_album_ref = refuse`;
- `section_catalog = record_only`.

The shared contracts are in `plan:202612/record_ref_plus_and_sections.md`. The epic this
finishes is `plan:202612/record_links_landing_fixes.md`. Read either with
`sase artifact read <ref> "<why>"` when a phase needs the original spec.

### Governing decisions

- `decisions:record-plus-names-a-sibling`: the `+stem` contract is unchanged. The comma
  rewrite must claim `record_ref` exactly where `capture-complete` does.
- `decisions:capture-keystrokes-have-latency-budgets`: the `record-comma-rewrite` phase
  adds one bounded album-head read to the `capture-rewrite` lane on record routes. It
  names that lane, adds record lanes to `scripts/dev/bench_capture`, and benches before
  and after. A regression over 20% blocks landing.
- `decisions:capture-type-expansion-types-the-lead`: record refs never auto-apply.
- `decisions:mac-capture-is-a-thin-client`: bob owns copy, aliases, rows, and links
  text. The Mac renders `links_copy` and bob's alias phrase verbatim, and Swift gains no
  grammar.
- `decisions:cabinets-absorb-catalogs-at-render-time`: the Links cabinet stays derived
  and read-only.
- `decisions:tree-notes-walk-sibling-rings`: the record walk is unchanged.
- `decisions:album-tracks-are-stored-projections`: track pages never contribute links.
- `decisions:bob-cli-releases-ride-a-daily-train`: never edit `Cargo.toml` versions or
  `CHANGELOG.md`.
  - `record_ref` has not shipped: `v0.8.0` predates `21d00ce3`. Re-check with
    `git merge-base --is-ancestor 21d00ce3 $(git describe --tags --abbrev=0)`.
  - This plan changes no JSON field, so no commit needs `!`.
- `decisions:decision-rules-are-read-at-planning-time`: re-read any decision above
  before changing governed behavior this plan does not spell out.

## Phase record-comma-rewrite — record-note comma rewrite (bob-cli)

**Lane cost:** `capture-rewrite` on a `,` or `+` keystroke inside a draft whose item
routes to a record album gains one bounded read of that album's head. It reads the same
policy `capture-complete` already loads. Drafts with no candidate record route still
read nothing.

1. **Load the policy.**
   - In `src/native/capture_rewrite.rs`, load `record_store` through
     `super::capture_record::record_policy_for_draft(&bob_env::bob_dir(), &input)` when
     all of these hold:
     - the cursor is present;
     - the byte before the cursor is `,` or `+`;
     - `capture_language::candidate_dirs(&input)` is non-empty.
   - The `+` case covers the sigil tip. Prefer a small predicate in `capture_language`
     (next to `slash_route_may_need_album_policy`) over inline logic.
   - Keep every other path read-free.
   - Do not change `GRAMMAR_REVISION`. This makes grammar 45's documented behavior true
     and changes no row shape.
2. **CLI tests** (`tests/cli/capture/`, temp vault with an album and two records):
   - a comma after whitespace on record-note text returns `text` with `+` and
     `alias: {id: "record_ref", key: ",", sigil: "+"}` with the `on a record note`
     phrase;
   - a glued comma (`hello,`) stays literal;
   - a Parent Task comma on a task draft still returns `parent_task`;
   - the sigil tip after a typed `+` on record text is the `record_ref` tip, not
     `parent_task`;
   - a draft with no record route performs no record-policy read (reuse an existing read
     counter if one exists, or assert through the help-documented contract).
3. **Bench.**
   - Add lanes to `scripts/dev/bench_capture` and `scripts/dev/test_bench_capture.py`:
     - `rewrite-record-comma`, the comma on a record note;
     - `complete-record-ref`, the `+` on a record note, using the first record album in
       the tracked vault.
   - Run them A/B:
     - "before" is a build of master from before this phase;
     - "after" is this phase's build.
   - Put the numbers in the commit body.
4. **Help and docs.** Read the `docs.md` reference memory first.
   - Update the `capture-rewrite` long help: its "two bounded vault reads" sentence and
     its "Every other rewrite never opens the vault" list must name the record-note
     comma and `+` read. Regenerate the CLI reference and goldens the way earlier
     capture phases did.
   - In `docs/capture.md` (~line 10847), the sentence ends "the app presents its 'link a
     record' tip". Bob Mac Capture has no such copy: it shows bob's position phrase.
     Rewrite the sentence to say bob sends alias id `record_ref` with the phrase "on a
     record note" and the Mac shows that tip on the completion list.
5. **Verify** with `just check` and `just docs-check`. Commit
   `fix(capture): load the record policy for record-note comma rewrites`.

## Phase record-links-live — live dates, snippets, jumps, and deploy (bob-plugins)

Repository: `bob-plugins`, plugin `bob-ledger-tools`. Open it with `/sase_repo` and
follow its `AGENTS.md`:

- fragment builds and `npm run build`;
- the 1000-line fragment cap: `242i-plugin-record-sheet-model.js` is already at exactly
  1000, so split before adding code anywhere near the cap;
- the protected-deploy rule: `bob plugins sync` refuses an uncommitted tree.

Files:

- the index: `src/242ib-plugin-record-links-model.js` and
  `src/242ic-plugin-record-links-index.js`;
- the cabinet: `src/241tg-plugin-cabinet-links.js` and
  `src/241th-plugin-cabinet-links-body.js`;
- the footer: `src/124-links-walker-footer.js`;
- the tests: `scripts/test-ledger-tools-record-walk.cjs` and
  `scripts/test-ledger-tools-cabinets-links.cjs`.

1. **Real stamp dates.**
   - Derive each mention's stamp date from note text, since real `ListItemCache` has
     only `position`, `parent`, `task`, and `id`. Find the italic
     `*YYYY-MM-DD HH:MM* — ` lead on the mention's first-level note bullet with
     `recordLinkIndexMentionStamp`.
   - Use the text the cabinet already reads with `cachedRead` for snippets, or the
     `data` argument of `metadataCache` `changed`. Add no per-keystroke or vault-wide
     reads.
   - The row's date is the newest visible stamped mention. Rows in albums without stamps
     show no date.
   - Delete the `listItems[].original` path, or keep it only as a test-free fallback.
   - Rewrite the date fixtures so list items carry no `original`. A test must fail if
     dates come only from `original`.
2. **Snippet choice.**
   - The inbound row snippet comes from the newest-dated visible mention.
   - Otherwise it comes from the last body mention in document order: sort by line, then
     column.
   - Frontmatter mentions never supply a snippet. A row whose only mentions are
     frontmatter shows no snippet line, never the "Open source mention" placeholder.
   - Test a row with a frontmatter link plus body links.
3. **Jumps in every mode.**
   - `↧` and snippet clicks scroll to the mention line in the leaf's current mode:
     Reading, Live Preview, or Source.
   - Use Obsidian's mode-neutral path (`openFile(file, { eState: { line } })` or the
     view's `setEphemeralState({ line })`) instead of moving only the hidden source
     editor.
   - Mod-click and middle-click still open a new tab.
   - Test with a fake Reading-mode view that records the ephemeral state.
4. **In-flight snippets.**
   - A notification that does not repaint the cabinet must not discard an in-flight
     snippet read. Bump the snippet guard only when the painted rows change.
   - Test: a hidden-only change during a pending read still fills the snippet.
5. **Hidden marker.** Revealed hidden-only rows use Obsidian's `eye-off` icon through
   `setIcon` (keep a text fallback for tests), plus the existing muted styling.
6. **Footer.**
   - Make the empty-state check truly label-agnostic: check for an empty ring, not a
     literal `"Links"` or `"Walk"`.
   - Keep the record and non-record footer tests.
7. **Test realism.**
   - Repaint test: subscribe a real record card. Send a notification whose rows are
     unchanged, for example an edit to a source that does not change this record's rows.
     Assert no rebuild, no `cachedRead`, and that focus is kept.
   - Ladder test: build the ladder from a real record card with and without Links
     (`propertyCardCabinetLadderSnapshot`) and assert the rendered `-1` keycap.
   - Broken-row test: the album title differs from its folder name.
   - Pin test: unsubscribing drops the pinned snapshot.
   - Cycle tests: assert what is hidden, not just that the walk terminates.
8. **Docs.**
   - `docs/record-card.md` and `docs/cabinets.md` must describe exactly what ships:
     dates, snippet choice, jumps, and the eye-off marker.
   - Run `npm run docs:check`.
9. **Verify and deploy.**
   - Run `npm ci` if `node_modules` is missing, then:
     - `npm run build` (a `--check` must come back clean);
     - the focused suites;
     - full `npm test`;
     - `npm run validate`;
     - `npm run test:perf`.
   - `main.js` may also pick up fragments that other committed work left unbuilt (for
     example the in-progress book-progress phase). Rebuild from committed sources and
     keep those changes.
   - A failure of `test-ledger-tools-nav-groups-tree-performance.cjs` under host load is
     the known flake `bob-cli-vi`.
   - Commit, run `bob plugins sync`, and confirm the vault's
     `~/bob/.obsidian/plugins/bob-ledger-tools/main.js` and `styles.css` match the
     build.
   - If Obsidian is reachable, do a live pass on `sase_blog_zettel`:
     - inbound rows show month-day dates and stamped snippets;
     - `#hide` children stay hidden;
     - typing in a daily note does not repaint an open record card;
     - `↧` scrolls in Reading mode.

     Otherwise state that the live pass is unverified.

## Phase mac-record-real-replies — Mac record_ref proven against real bob (bob-mac-capture)

Repository: `bob-mac-capture`. Open it with `/sase_repo` and follow its `AGENTS.md`
exactly:

- run `just portable-check`;
- run the best-effort scratch typecheck on the Mac;
- run `scripts/dev/macos-ci-check` before every push;
- after every push, watch the exact-SHA macOS CI run to green with `/sase_monitor`.

Never push a commit known to be red. Build `bob` from bob-cli master once
`record-comma-rewrite` has landed, and generate every fixture from it. This is a thin
client: Swift gains no grammar.

1. **Real exact-stem reply; Return submits.**
   - Regenerate `Tests/Fixtures/record-complete-record-ref-exact.json` from bob: the
     exact `+stem` row with `initial_selection: "none"` and no `continuation`.
   - Through the key router (`CaptureKeyCommandRouter`), not direct `recordReturn()`
     calls, test:
     - with that list open and nothing selected, Return submits the draft;
     - accept a row, then Return submits;
     - a hand-typed full stem, then Return, submits.
   - If the app fails these with the real reply (it failed on CI before `055f3b21`), fix
     the code so an open `record_ref` list with no selected row lets Return submit.
   - Tab on an open `record_ref` list still accepts the row, also through the router.
2. **Comma restore, both ways, from real replies.** Generate a real `capture-rewrite`
   `record_ref` reply for `@<album>/<stem>` + `\n- note ,` from the new bob.
   - It arms Space/Escape restore and the fast `,,` literal.
   - The existing real `parent_task` reply on a task draft does not, and its Space,
     Escape, and `,,` behave as before.
3. **A9 input states**, each driven by real bob rewrite and completion replies:
   - Undo restores `,` in one step;
   - paste stays inert;
   - on an empty alias-opened list, Space restores `, ` and Escape restores `,`;
   - accepting a row never submits on the same Return;
   - a stale response never authorizes a write;
   - the `record_ref` tip, bob's phrase, shows on the completion list.
4. **True older-app decode.**
   - Add a test-local decoder that mirrors `e65a72d^`'s strict row decoding (`group` via
     `decodeIfPresent(String.self, ...)`).
   - Show that it decodes the real new-bob `record_ref`, `record_tag`, and
     `record_section` replies.
   - In `docs/protocol.md`, give the real result for each of the three contexts
     separately, including what a pre-`e65a72d` app loses (for example, Tab on a generic
     list).
5. **Reproducible fixtures.**
   - Update `Scripts/generate-record-fixtures.sh` and the record-fixtures README so one
     command regenerates every record fixture from a given `bob` (album, records,
     titles, and the Evidence heading the fixtures use).
   - Replace `record-complete-record-tag.json` with a real `record_tag` reply
     (`- note #hi`). Keep the `record_section` reply under a `record_section` name.
   - Add a real dry-run fixture that carries `links_copy`, and drive the preview tests
     from it.
6. **Thin-client copy.**
   - `RecordCardView` (~line 405) shows bob's `links_copy` instead of building "🔗 Links
     → …".
   - Refusal chips show bob's full message without truncation: wrap, or carry it in a
     help tooltip.
7. **Docs.**
   - `docs/keyboard.md` documents `+` and `- #` on record notes.
   - `docs/typing-tips.md` (~line 45) uses bob's phrase "on a record note".
   - The one-step Undo claim in `docs/capture-panel.md` is backed by item 3's test.
   - Run `just docs-check`.
8. **Pending checks.**
   - The Mac latency report (`Scripts/capture-perf-report`) and the end-to-end record
     pass need a bob with grammar 48 plus `record-comma-rewrite` installed on the Mac.
     Run both if one is installed.
   - Otherwise say plainly in your bead note that both are pending.

## Acceptance (this epic)

1. `bob capture-rewrite` returns the `record_ref` alias and tip for a record-note comma
   and `+`. Task drafts keep `parent_task`, drafts with no record route read no files,
   and the bench shows the lane cost.
2. Record cards in the live vault show month-day mention dates and stamped snippets from
   real Obsidian caches. Frontmatter-only rows show no placeholder, jumps scroll in
   Reading mode, and snippets never stick at "…".
3. The deployed vault plugin matches the committed build.
4. The Mac's Return-submits, comma-restore, and A9 tests run against real bob replies,
   and the older-app decode test uses the old decoder.
5. Delivery:
   - bob-cli `just check` and `just docs-check`;
   - plugin build, `npm test`, `npm run validate`, `npm run test:perf`,
     `npm run docs:check`, and `bob plugins sync`;
   - Mac `just portable-check`, the macOS gate, and a green exact-SHA CI run;
   - no `Cargo.toml` version or `CHANGELOG.md` edits.
