---
tier: tale
title: Album route completion at item start keeps the caret after the slash
goal:
  Accepting an album route at the start of a capture item inserts `@dir/` with no
  trailing space, leaves the caret right after `/`, and opens the album's
  existing-record menu, in both bob-cli and Bob Mac Capture.
size: medium
decisions:
  scope:
    ask:
      Should every item led by an album route get the no-space record list, not only a
      route-only draft?
    choices:
      item_start:
        Any item led by the album route, batch items too; the Mac widens its record-list
        guard
      whole_draft:
        Only a draft that is just the route; batch items keep the space and the field
        walk
    default: item_start
    why:
      A batch item starts a capture just like the first item, so it should behave the
      same way
    answer: item_start
proposed_by: bbugyi200.athena.1lr
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-09 14:54:11
status: wip
---

# Album route completion at item start: no trailing space, open the record list

## Problem

Bob task `^remove-trailing-space` (`~/bob/bob.md`, type FIX): _"Remove trailing space
when an album is completed at start of capture! The cursor should be directly to the
right of the `/` after expansion and the completion menu for that album's records should
be shown."_

Bryan's video (`~/bob/vid/20261209_143323.mp4`) shows the bug. He opens the panel, types
`.` (aliased to `@`), types `zet`, and presses Return on the `📇 New zettel · 74` route
row. The draft becomes `@sase_blog_zettel/ ` with the caret **after a trailing space**,
and the panel opens the new-record field card (Status / Claim / Section). He has to
press Backspace before Bob's `record_target` menu of existing zettels appears.

Root cause: accepting a record (album) route row always inserts `route + " "` and asks
for the first missing field (`continuation.next_missing_field: true`). This happens in
two places:

- **bob-cli**: `record_aware_route_candidate` in
  `src/native/capture_complete/candidates.rs` sets
  `replacement: format!("{} ", target.route)`. `annotate_record_route_continuations`
  (same file, called from `src/native/capture_complete/engine.rs` right after the
  `Replacement` is built for `CompletionContext::Route`) sets
  `continuation {cursor: start + replacement.len(), next_missing_field: true}`.
- **bob-mac-capture**: the panel usually builds route rows from its cached target list
  rather than calling Bob, for keystroke latency (`cachedRouteCompletion` in
  `Sources/BobMacCapture/CapturePanelModel.swift`). That path copies Bob's rule in
  `CaptureRecordRouteCache.insertion(for:)` (`target.route + " "`) and
  `CaptureRecordRouteCache.continuation(for:replacementStart:)`
  (`nextMissingField: true`) in `Sources/CaptureCore/CaptureRecordPresentation.swift`.
  The row in the video came from this cached path.

Bob already serves the menu Bryan wants. With the caret right after the `/` of an
item-leading `@dir/`, `bob capture-complete` returns context `record_target` (verified:
`-c 18 '@sase_blog_zettel/'`, `-c 23 $'Foo\n\n@sase_blog_zettel/'` and
`-c 18 '@sase_blog_zettel/ Ramen'` all return 74 `record_target` rows). The Mac sends a
whole-draft `@dir/` to Bob through the guard at the top of `cachedRouteCompletion` ("A
whole-draft `record_route` with the caret at its end is bob's record list").

## Governing decisions

- `decisions:mac-capture-is-a-thin-client`: bob-cli owns the completion rule and
  `docs/capture.md` documents it first. The Mac only mirrors Bob's server-authored row
  shape for its cached rows, and decides only from Bob-reported facts (parse spans and
  item ranges, the replacement range), never its own grammar.
- `decisions:capture-keystrokes-have-latency-budgets`: the lane cost is stated below and
  must be benched before and after.
- `decisions:bob-cli-releases-ride-a-daily-train`: do not edit the `Cargo.toml` version
  or `CHANGELOG.md`. This is a behavior fix inside the existing JSON shape (same fields,
  older clients keep working), so use `fix(capture): …` with no `!`.

## The rule (identical on both sides)

An **item-leading record route** is a route-completion replacement where all of these
hold:

1. the candidate is a record (album) row (`kind: record`);
2. the route's single `@` sigil is the first byte of its capture item, so
   `replacement.start == item.start + 1` (not `@@`; global routes never qualify);
3. the byte at `replacement.end` is the end of the draft, a newline, or ASCII
   whitespace. A glued marker such as `@|#sec` or `@|+id` keeps today's row.

For an item-leading record route:

- `replacement` is the bare route (`sase_blog_zettel/`), with **no trailing space**;
- `continuation` is
  `{cursor: replacement.start + route.len(), next_missing_field: false}`. The caret
  lands right after `/`, and the client makes an ordinary completion request there,
  which returns Bob's `record_target` list.

Every other record route row is unchanged. That includes title-first `Ramen Nagi @eat` →
`eat/ ` with `next_missing_field: true`, which still starts the guided field walk.

> [!decision] scope = whole_draft Rule 2 tightens to `replacement.start == 1`, and the
> rest of the draft after `replacement.end` must be empty. The Mac keeps its existing
> whole-draft guard unchanged (skip Mac step 2), and only the whole-draft tests below
> apply. Drop the batch-item and route-before-title tests.

## Implementation

### bob-cli (land first; it documents the contract)

1. `src/native/capture_complete/candidates.rs`: give
   `annotate_record_route_continuations` the information it needs. Either pass an
   `item_leading: bool`, or pass `raw_text` plus the item start and let it check rule 3
   itself. For record rows that qualify, set `row.replacement = row.route.clone()` and
   `continuation = {cursor: start + row.route.len(), next_missing_field: false}`. Leave
   `record_aware_route_candidate` alone: shell/zsh completion calls `route_candidates`
   directly and must keep its rows.
2. `src/native/capture_complete/engine.rs` (the
   `if field.context == CompletionContext::Route` block that calls the annotator):
   compute item-leading from the existing `editor_item` (`EditorItemParse.start`) and
   `raw_text`. This is constant work per response; add no scans.
3. Tests:
   - `src/native/capture_complete/tests/records.rs`
     `route_menu_offers_eat_with_new_label_and_continuation` completes `"@"` at cursor
     1, which is item-leading. Update it to expect `eat/`,
     `next_missing_field == false`, and `cursor == start + "eat/".len()`. Add unit
     cases:
     - title-first `"Ramen Nagi @"` keeps `eat/ ` with `next_missing_field: true`;
     - a second batch item (`"Buy milk\n\n@"`) is item-leading;
     - `"@e Ramen"` with the caret after `e` is item-leading, and the result has no
       double space;
     - a glued follower (`@|#…` or `@|+…`) keeps `eat/ `;
     - non-record rows in the same menus are untouched.
   - `tests/cli/capture/complete_records.rs`
     `capture_complete_record_route_offers_new_restaurant` (`"@"`, cursor 1): update it
     the same way, and add one title-first CLI case that pins the old behavior.
   - Run `rg -n '"eat/ "|/ \\"' src tests` to find any other assertion that pins the
     trailing space for an item-leading `@`.
4. Docs (behavior change → contract/reference text; see the `docs.md` reference memory):
   - `docs/capture.md` §Record notes: the paragraph saying a draft that is only `@eat/`
     lists the album's records becomes: an item that starts with `@eat/` lists the
     album's records, whether typed or accepted from the route menu. In §Guided fields,
     "Accept inserts `@eat/ ` with a trailing space and … `next_missing_field: true`"
     becomes: at an item start, accept inserts `@eat/` and asks for ordinary completion
     (the `record_target` list); after a title (`Ramen Nagi @eat`), it inserts `@eat/ `
     and asks for the first missing field.
   - `docs/reference/json-outputs.md` (the "`@` inserts `eat/ `" sentence near the
     `@eat#` example): describe both forms.
   - Clap help in `src/native/capture_complete/cli.rs` (the "accepting a route, create
     row, or value requests the next missing field" sentence): split it into the
     item-leading route (ordinary completion, caret after `/`) and the title-bearing
     route, create row, or value (next missing field). Then run `just docs-gen` so
     `docs/reference/cli/capture-complete.md` is regenerated, not hand-edited.
5. Gates: `just fmt`, `just lint`, the targeted `cargo test capture_complete` and
   `cargo test --test cli complete_records` (or the crate's equivalent filters), then
   `just test`, `just docs-check`.
6. Manual check with the built binary (`target/debug/bob` or `cargo run --`):
   - `capture-complete -f json -c 4 '@zet'` → the zettel row has
     `replacement: "sase_blog_zettel/"` and
     `continuation {cursor: 18, next_missing_field: false}`;
   - `-c 8 'Foo @zet'` still gives `"sase_blog_zettel/ "` with
     `next_missing_field: true`;
   - `-c 18 '@sase_blog_zettel/'` still gives `record_target`.

### bob-mac-capture (open with `/sase_repo`; read its `AGENTS.md` first)

1. `Sources/CaptureCore/CaptureRecordPresentation.swift` `CaptureRecordRouteCache`: add
   an `itemLeading: Bool` parameter to `insertion(for:)` and
   `continuation(for:replacementStart:)`. Item-leading record rows insert `target.route`
   with no space and return
   `CaptureRecordContinuation(cursor: start + route.utf8.count, nextMissingField: false)`.
   Every other case is unchanged. Update the doc comment that says record rows "keep
   Bob's trailing space".
2. `Sources/BobMacCapture/CapturePanelModel.swift` `cachedRouteCompletion`:
   - Compute `itemLeading` from Bob-reported facts only. The `@` sits at
     `replacement.start - 1`, and that offset is either 0 or some
     `parse.items[i].range.start`. The draft byte at `replacement.end` is the end of the
     draft, a newline, or a space. Global `@@` routes already return early. Pass
     `itemLeading` to both `CaptureRecordRouteCache` calls.
   - Widen the existing whole-draft `record_route` defer guard: with the caret at
     `span.end`, defer to Bob whenever the `record_route` span starts its item
     (`span.start == 0` or equals a `parse.items[i].range.start`), not only when the
     span covers the whole draft. This lets a later batch item's `@dir/` (typed or
     accepted) show Bob's `record_target` list instead of the cached `New …` row again.
     Title-first spans never start their item, so
     `testTitleBearingAlbumSlashStillUsesCachedRecordRoute` keeps passing unchanged.
   - No other change is needed. `applyCompletion` already requests ordinary completion
     when `continuation != nil && !nextMissingField`
     (`requestCompletion: continuation != nil`,
     `nextMissingRecordField: continuation?.nextMissingField ?? false`).
3. Tests (the macOS CI runs them; agent hosts cannot):
   - `Tests/CaptureCoreTests/CaptureRecordTests.swift`: cover `insertion`/`continuation`
     for item-leading vs. not; ordinary rows are unchanged.
   - `Tests/BobMacCaptureTests/CapturePanelModelTests.swift`, next to
     `testBareAlbumSlashSkipsCachedRouteAndListsRecordTargets`:
     - draft `@ea` with the `eatAlbumTarget()` cache → accept → draft `@eat/`, caret 5,
       no `--next-missing-field` in the record log, completion context `record_target`
       (fake-bob already maps `@eat/` to `record-complete-target-bare.json`);
     - a batch-item variant (`Buy milk\n\n@ea` → `Buy milk\n\n@eat/` → `record_target`).
       Add a `Tests/Fixtures/fake-bob` case and fixture for that draft, copied from real
       bob output if needed.
     - `testCachedRecordRouteAcceptsAndRequestsItsNextMissingField` and
       `CaptureRecordPanelTests`' `Buy milk @e` route-row tests are title-first. They
       must still pass unchanged.
   - Fixtures that record Bob's item-leading `@` response
     (`Tests/Fixtures/record-complete-route.json`, cursor 1): refresh the record rows to
     the new bob output (`"eat/"`, `next_missing_field: false`) and update their
     assertions (`CaptureRecordTests.swift` ~L443, `CompletionRowContentTests.swift` if
     affected). Title-first fixtures such as
     `capture-complete-alias-tip-route-filtered.json` stay as they are. The fake-bob
     `"@movies/ "` next-missing case becomes dead; delete it only if nothing references
     it.
4. Docs: `docs/capture-panel.md` "A draft of only `@eat/` lists that album's existing
   records" becomes: an item that starts with `@eat/` (typed or accepted from the route
   menu) lists that album's existing records, with the caret after `/`. Run
   `just docs-check` in that repo.
5. Gates (per the Mac `AGENTS.md`):
   - run `just portable-check` (on athena if `swift` is missing here);
   - compile a scratch copy on the mac: rsync without `.build`/`.git`, then `bundle.sh`
     and `just typecheck-tests`, then delete the copy;
   - run `Scripts/macos-ci-check` before landing. Run it in the foreground with a large
     timeout, or hand it to `/sase_monitor`;
   - format only the lines you changed;
   - after any push, watch the exact-SHA macOS run to green with `/sase_monitor`;
   - if the mac is offline, say that the macOS targets are unverified.

## Lane cost (`decisions:capture-keystrokes-have-latency-budgets`)

- **bob `capture-complete` route lane (`complete-at`)**: one constant-time check per
  route response, with no new reads or scans. Bench before and after with
  `scripts/dev/bench_capture -b <master bob> -b <new bob> -o complete-at,complete-field-key`
  (BOB_DIR set to the tracked vault) and include both tables in the final report. A >20%
  regression blocks landing.
- **Mac**: no new process per keystroke.
  - Accepting an item-leading album row now sends one ordinary `capture-complete` (the
    `record_target` request that typing `/` already makes) instead of one
    `--next-missing-field` request. That is the same lane and the same picker-first-open
    budget (≤ 100 ms) the whole-draft `@eat/` path already meets.
  - The wider guard only reroutes a later item's `@dir/|` caret from cached rows to that
    same request.

## Non-goals

- Title-first record routes, the `@eat#` section menu's explicit `record_create` row
  (`@eat/ ` with the field walk), `record_target` rows, and shell/zsh completion all
  keep today's behavior.
- The route row's `New <noun> · N` label is unchanged.
- No grammar revision bump: parsing is unchanged, only completion rows.

## Done when

- In Bob Mac Capture, typing `.zet` (or `@zet`) and pressing Return leaves
  `@sase_blog_zettel/` with the caret directly after `/`, no trailing space, and the
  album's existing-record menu open.
- With `scope = item_start`, the same holds for a later batch item.
- Title-first `Ramen Nagi @eat` still inserts `@eat/ ` and opens the first missing
  field.
- All bob-cli gates pass, the Mac exact-SHA macOS CI run is green, and the docs in both
  repos describe the new behavior.
