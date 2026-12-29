---
tier: tale
title: Make block ID and task completion work in front of an inline recipe
goal:
  Typing a block ID or task link before an inline %sase recipe opens the same card it
  opens without one, and accepting a row never changes the recipe.
size: medium
proposed_by: bbugyi200.athena.bob-cli-19p--review
proposed_with: codex/gpt-6.3-astra
bead: bob-cli-19p
create_time: 2026-12-29 06:23:29
status: wip
---

- **BEAD:**
  [bob-cli-19p](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-19p/README.md)

# Make block ID and task completion work in front of an inline recipe

Task bead: `bob-cli-19p`.

## Problem

In the bead's recording, the capture panel holds this draft, with the caret at `‸`:

```text
#question What are … for context. @sase_bob:‸ %o:agent %sase:mac Make sure … #research %m:@xlarge
```

Typing `@sase_bob:` should open the New ID card. Typing `~foo` in the same place should
list tasks to link. In both cases the status line names the need ("Pick a task or type a
new ID", "Pick a task to link"), but no card opens. The same draft works once the
`%sase:` text is removed.

## Cause

The fault is in bob-cli. `bob capture-parse` reports the right need and placeholder for
this draft, so the Mac app asks the right question. `bob capture-complete` answers with
`context: null` and no rows.

A capture marker completes only at the edge of its line.
`capture_language::completion::completion_field_at_with` does not know about inline
recipes, so it reads the recipe words as task text. `@sase_bob:` then looks like a word
in the middle of the line. The parser does not have this problem because it blanks the
recipe first (`sase_block::pre_scan_and_mask_item_tails`).

The same fault affects trailing `#type`, `@route`, `@route#section`, `@route+task`, `&`,
`*`, `~`, `~~`, relation labels, `+task`, and `%` directives. The draft splitter already
removes child `sase` fences. The separate `[[` and `((` scanners need no line edge, but
can still read delimiters from the recipe.

Checking the neighbouring code turned up four more faults.

1. **An ID can be written into the recipe today.** In `@note` /
   `- Ship import %sase:mac Do it` / `  - Why :‸`, accepting the suggested ID gives
   `- Ship import %sase:mac Do it :ship-import`. The task gets no ID and the recipe
   changes. The card's text and suggestions also include recipe words.
2. **`- ^‸ %p1` crashes `bob capture-complete`** under a `@note^id@` project draft. The
   engine calls `.expect("project_task_move field has matching detail")`. Any directive
   or `#type` after the caret does it. Fixing only the reported fault would let recipe
   drafts such as `- ^‸ %o:agent %sase: …` reach this crash.
3. **`- task ^‸ %p1` and `- task :‸ %o:agent` offer no ID prompt**, although an ID
   before a directive is valid there. A list bullet that carries an agent tag and a
   recipe needs this fixed too.
4. **Accepting a row can delete the recipe even when the menu opens.** In
   `Fix #"que‸ %sase:mac keep ☃`, an unfinished quoted type owns the rest of the
   physical line. Choosing `#question` leaves just `Fix #question`. In
   `Owner ((fir‸ %sase:mac keep )) word`, the task-link scanner sees a closing `))` in
   the recipe and includes everything through it in the replacement. An unfinished
   quoted drawer or section can also add a nested line. Capping only the replacement
   would move the recipe onto that line.

## Governing decisions

- `decisions:capture-edits-sase-blocks` keeps the payload opaque. Preserve the existing
  machine menu in the slot glued to `%sase:`.
- `decisions:nested-ids-are-obsidian-block-ids` gives a nested `^` to the row itself. A
  nested `:` still names the owning task.
- Under `decisions:same-capture-dependencies`, naming another draft task and inserting
  the reference must remain one verified, undoable action.
- Under `decisions:mac-capture-is-a-thin-client`, bob owns the grammar and edit ranges.
  The Mac tests exercise the panel's use of those ranges.
- `decisions:capture-keystrokes-have-latency-budgets` requires timing the affected lanes
  before and after the change.
- `decisions:recipe-completion-has-one-contract` still governs completion inside a
  recipe.
- Keep the existing bullet meanings under `decisions:drawers-keep-their-names`,
  `decisions:notebook-routes-write-notes` and
  `decisions:record-section-bullets-select-record-h2s`.
- Preserve `decisions:capture-task-directives-are-line-owned` and the reparse proof in
  `decisions:task-tags-expand-unique-matches`.

The grammar revision stays 65 and `schema_version` stays 1. The fix restores missing
rows and corrects edit ranges within the current response format. The commit is
`fix(capture): …` with no `!`.

## Design

### 1. One blanked view for completion

Add `mask_inline_tails(raw: &str) -> Cow<'_, str>` to
`src/native/capture_language/sase_block.rs`, beside `before_sase_tail`. It replaces each
inline `%sase:` marker and its recipe with spaces, using `split_physical_lines` and
`scan_sase_tail_in_line`. The result has the same length and line endings, so every byte
offset still indexes the draft. It borrows when the draft has no `%sase:`.

**Split the original draft first.** `draft.rs` recognizes list headers before the parser
blanks tails. Blanking first turns `@note %sase:mac word` into a list header and changes
who owns the next bullet. For item-based scans, use `sase_block::masked_item_view` on
the original split so item boundaries, list membership and physical line ends survive.
Reuse the view across probes where possible.

Use the blanked text for these lexical checks.

- `completion.rs`: `completion_field_at_with`, `relation_label_token_at`,
  `merge_in_completion_role`, `transfer_completion_role`, `transfer_completion_sources`,
  `project_task_block_id_detail`, `work_log_completion_field_at`, and the selector scans
  in `notebook_section_bullet_completion_at` and `drawer_bullet_probe`
- `type_marker.rs`: `completion_at_raw`
- In `capture_complete/engine.rs`, the draft calls to
  `capture_links::completion_field_at` and `capture_task_wikilinks::completion_field_at`
  run ahead of the marker classifier. Hide inline tails there too so a recipe's `[[`
  cannot displace the active opener and its `))` cannot close a task link. Leave
  plain-prose `--links-only` and `--goto` alone.

**The view is for reading positions only.** Text that goes back into the draft must be
sliced from the original. A prototype that built the ID splice from the view replaced
the whole recipe with spaces.

Keep `row_id_prompt` on the original at both call sites. Its editor parse already
isolates recipes and determines the row's destination and used IDs. Keep the drawer
target lookup and `detect_colon_intent` on the original for the same reason. Keep inline
tails visible to whole-item checks without changing how they treat type markers or
ordinary directives. In particular, `claimed_task_complete_tokens` must not count an
invalid `!note:id %sase:mac keep` as a selection that disables a later pick. Preserve
the whole-item `!` check in `completion_field_at_with` and the earlier-session check in
`pomodoro_start_override_at`.

**Keep `caret_browse_route_at` on the original draft.** It decides whether `@note^‸`
also lists Go To rows (`block_id.goto`). `docs/capture.md` allows that only when the
whole draft is one `@route^id` token, and any directive already turns it off. A recipe
turns it off today for the same reason. On the blanked view the recipe would vanish and
`@note^‸ %sase:mac Do it` would start offering to leave a draft that holds a recipe.

Leave `build_result_for`'s `cursor_in_sase_block` check first and unchanged. Do not mask
the request itself. The `%` menu, the auto-apply proofs, and the draft-task rows need to
see that a recipe exists.

**Bound the edit as well as the scan.** Spaces preserve the physical line end. Lexers
for unfinished quotes can still return that end as the replacement end. Use the original
caret line's `before_sase_tail` boundary to cap ordinary replacement ranges before the
separator whitespace and the real marker. Only shorten ranges that would cross that
boundary. A request at the start of a token still replaces the whole token. Do this
before building candidates, picker ranges, continuations, auto-apply proposals or
`draft_edits`, so they all use the same safe range. Keep UTF-8 boundaries and never
offer an edit that would join the marker to the preceding word. This fixes fault 4.

Compute drawer and section continuations from the **bounded** token end and the
**original** physical line end. Both probes run again in `engine.rs` to decide whether
to append ` -`. An unfinished quote reaches the end even on the blanked view, so
shortening only the main field misses this second decision.

Apply the same boundary to early returns from `question_answer.rs` and `records.rs`.
They run before the ordinary marker path. In particular, bound record section spans
before deciding on a continuation, and bound value probes before building rows or
`record.edit`. Use the line of the edit itself, since `--record-field` can target a
different line from the caret. If a safe range cannot be formed, return an empty
success. Keep existing refusals for misplaced recipes.

### 2. Block ID card

- `capture_block_ids::build_block_id_field_with_notebooks`: parse with
  `sase_blocks: true`, so `body` and `suggestions` come from the task's words only.
- Bound `marker_token_range` at the same separator. Its ASCII-only whitespace check can
  currently include `%sase:mac` in the highlighted ID marker after an em space.
- `project_task_block_id_detail`: also blank type markers and directives before finding
  the ID token, as `completion_field_at_with` does. Move that existing block into a
  small shared helper instead of copying it. This fixes fault 3.
- `project_task_splice` needs the original draft. Slice the owner's original line by its
  byte offsets, since the item's `raw.text` may already be blanked. For a new ID from a
  nested `:`, use the end of `before_sase_tail(line).trim_end()` relative to that line's
  start when a tail exists. Otherwise keep today's position. Replace an existing owner
  ID in place even when a directive follows it. Both cross-line paths must copy the
  intervening bytes from the original into `splice.after`, retaining the recipe,
  spacing, line endings and nested text. This fixes fault 1.

Expected results for `- Ship import %sase:mac Do it` / `  - Why :‸` with the ID `my-id`:

| Owner line before                    | Owner line after                       |
| ------------------------------------ | -------------------------------------- |
| `- Ship import %sase:mac Do it`      | `- Ship import :my-id %sase:mac Do it` |
| `- Ship import ^old %sase:mac Do it` | `- Ship import :my-id %sase:mac Do it` |

### 3. Move bullets

The grammar refuses anything after `- ^id`: a directive, a type, or a recipe. In
`build_result_inner`, return the ordinary empty success when `project_task_move_detail`
finds nothing, instead of calling `.expect`. Do not give `project_task_move_detail` the
blanked view, so `- ^‸ %sase: …` stays empty as it is today. This fixes fault 2.

### 4. Words

- `docs/capture.md`, SASE recipes, at "Bob's completion stops where the recipe text
  starts": explain that the recipe no longer hides the preceding block ID or task link
  menu and accepting a row preserves the recipe.
- `docs/reference/json-capture.md`, the `bob capture-complete` row, and the long help in
  `src/native/capture_complete/cli.rs`: the same point in one short sentence. Then run
  `just docs-gen`.

No memory note becomes false, so none changes.

## Tests in bob-cli

Write the failing tests first.

- **Parity table** in `src/native/capture_complete/tests/before_recipe.rs`, registered
  in the adjacent `mod.rs`. Give `note.md` a heading and a task
  `- [ ] #task Foo target ^id`. Use `result_with_config` with `QUESTION: auto` under
  `types` for the type tests. The default `result` isolates config and offers no
  selectable `#question` row. Start trailing markers after task text so a leading marker
  cannot pass by accident. Assert the expected context on the control before comparing
  serialized replies. Two empty successes would hide a regression. Pair these endings so
  that only the recipe differs:
  - two spaces, and ` %sase:mac Make it great. #research %m:@xlarge`
  - ` %o:agent`, and ` %o:agent %sase: Say @dev ~x now`

  Cover `#`, `#ques`, `@`, `@no`, `@note:`, `@note:fo`, `@note^`, `@note^fo`, `@note+`,
  `@note#`, `~`, `~foo`, `~~foo`, `&foo`, `*foo`, `+fo`, `~note:id|`, `%p`, `%s`, `%z`,
  `%o:`, `> @no`, `< +fo`, list and project bullets, a second batch item, non-ASCII text
  before the caret, and CRLF. Also ask with the caret at the start of `~foo`, `&foo`,
  `*foo`, and `+fo`, which is how the Mac app fetches a list. For the recorded `~foo`
  case require `relation_to` at both cursor positions, an empty query at the token
  start, a replacement covering exactly `~foo`, and a selectable matching row. Apply
  that row and compare the whole draft, including `%o:agent` and the recipe.

  Test recipe-sensitive results separately. Require `Fix %‸` to offer `%sase:` at line
  end and to open the menu without that row before a recipe. With a writer and two
  machines configured, require `Fix %o:a‸` to expand to `%o:agent` in both cases.
  Require the recipe lead only at line end. Apply the proposal before the recipe and
  check the full draft. Keep the refused move case below.

  Check ownership across lines. After `@note %sase:mac word`, `- #WH‸` still opens the
  drawer menu and `- task :‸` offers no list-task ID. The same bullets after a plain
  `@note` header have the opposite results. Both headers give an ID card for `- Why ^‸`,
  so check its route too. Expect `mac_inbox` after the recipe line and `note` after the
  plain header.

  Require no task-completion picker for `!note:id‸ %sase:mac keep`. A second item `!‸`
  must list that task as selectable after this invalid first item and as
  `already_selected` after a valid `!note:id`.

  Drawer and notebook section rows append a nested ` -` line only when their token ends
  the physical line. Pin that `Fix @note` / `- #WH‸` and a notebook's `- #Id‸`, each
  before a recipe, return rows without that line, as they do today. Repeat with
  unfinished `- #"WH‸` and `- #"Id‸`. Apply a row in each case and compare the whole
  draft. Without a suffix or existing child the same rows must still append the nested
  line.

- **Range regressions** for fault 4. Apply a selectable row to each unfinished `#"que`,
  `~"fo`, `~note:id||"fo` and `@note#"` before ` %sase:mac keep ☃`. Check the full
  result, including both pipes for the one-off label. Check that the replacement ends
  before the separating space, including when asking at the start of the relation. Try a
  U+2003 em space before `%sase:mac` after `@note:` and `((foo`. The ID `marker_range`
  and the task-link replacement and picker ranges must stop before it. Test
  `Fix [[no‸ %sase:mac see [[x` against its no-recipe control. Keep the existing
  protection for a _closed_ `[[… %sase: …]]`, where there is no recipe.
- **Early returns** in `capture_complete/tests/records.rs`. Reuse the `RecordVault`
  setup with `## Evidence` from the record section menu test. Under `@eat/nagi`,
  choosing Evidence for `- #"Evi‸ %sase:mac keep` must retain the suffix on that line.
  Under `Ramen @eat/`, choosing `liked` for `- status:: lik‸ %sase:mac keep` must
  replace only `lik`. Also request `--record-field status` from the first line and check
  that both `replacement` and `record.edit.replacement_range` cover only `lik`.
- **Draft picks** in `capture_complete/tests/draft_candidates.rs`. With
  `--draft-candidates`, put `First @note %sase:mac keep` in item one and the
  `Owner ((fir‸` example from fault 4 in item two. Check the task link at the caret and
  immediately after `((`, where the Mac requests its unfiltered list. Also test
  `Owner ~‸` before a recipe with a middle item so picking the first task must name it.
  Require a selectable first-task row with two edits. Apply both in reverse offset
  order, check each recipe byte for byte and reparse to verify the new ID and reference.
- **Mask unit tests** (`capture_language/tests/sase_block.rs`): same length, multi-byte
  text, CRLF, several lines, `%sase!` untouched, and `%sase:` inside backticks or
  `[[…]]` untouched.
- **CLI tests** in `tests/cli/capture/complete_block_id.rs`. For the recorded draft
  shape require new intent for `:` and `^`, clean `body` and nonempty `suggestions`. For
  both nested `:` examples in the table, require `body` to be `Ship import` and compare
  suggestions with the corresponding recipe-free owner. Apply both rows with
  `apply_block_id_splice` and compare the whole draft. Include an owner with
  `^old %o:agent`, a multibyte payload and CRLF. Reparse to check the owner got `my-id`.
  For `@note^‸ %sase:mac Do it` and `@note^fo‸ %sase:mac Do it`, require no `goto`, an
  empty `body` and no suggestions. The same drafts without the recipe must still return
  `goto`. Check that `@note:‸ %sase:mac Do it` has new intent and `@note:‸` alone has
  link intent. A nested `Why ^‸` must still name only `Why`. Require a task ID card and
  working splice for `- task ^‸ %p1` on a project bullet and for `- task :‸ %o:agent`
  and `- task ^‸ %o:agent %sase: …` in a task list.
- **CLI test** (`tests/cli/capture/complete_project_task_move.rs`): `- ^‸` before `%p1`,
  `#bug`, and a recipe exits 0 with an empty success.
- Existing tests for silent recipe payloads, child fences and the machine slot must pass
  unchanged.

## Tests in bob-mac-capture

No change to `Sources/` is expected. Open the repository with `/sase_repo` and add a
regression for the panel itself, using the existing block ID prompt suite:

- Run `Scripts/generate-block-id-prompt-fixtures.sh` with `BOB_BIN` set to the bob built
  from this change. Have it record parse and completion for these drafts and the states
  immediately before typing `:` and `~`. Keep only the new fixtures if regenerating
  touches unrelated ones.
  - `Answer the gate! @file:‸ %o:agent %sase: Sort it. #research` at bytes 23 and 22,
    both read by the caret table.
  - `Answer the gate! @file ~‸ %o:agent %sase: Sort it. #research` and the same draft
    with `~ta‸`. Use the script's `related` options at the caret and at byte 23 for
    each. The hosted test requests the bare `~` draft.
- `Tests/Fixtures/fake-bob`: add those drafts to `block_id_prompt_fixture`.
- `CaptureCompletionCursorTests`: add the `:` draft to the caret table, which also pins
  the `answer-gate` suggestion, and check that `~ta` asks at its own start.
- `CaptureBlockIDPromptHostedTests`: typing `:` before the recipe opens the New ID card,
  and Return inserts the ID with the recipe unchanged. Type `~` in a fresh editor,
  verify the Links To picker contains the fixture's Target task, pick it and check that
  the resulting draft keeps the entire suffix.

If a hosted test shows that the app also blocks one of these cards, fix that in the app
as part of this work and say so in the bead note.

## Verification

1. Run the focused bob-cli tests while working. Then run `just docs-check`, and run
   `sase tool run check` through `/sase_monitor`. Start independent commands together.
2. Run the recorded draft through the built `bob capture-complete` against the real
   vault, which it only reads. `@sase_bob:` must give `pomodoro_block_id` with
   suggestions from the question's words. `~foo` must give `relation_to` with the same
   number of rows as the draft without its recipe, with and without `--open-first`.
3. Bench release builds of the parent commit and this change with
   `scripts/dev/bench_capture --json` using `--bob` twice. Include `complete-colon`,
   `complete-caret`, `complete-tilde`, `complete-at`, `complete-hash`,
   `complete-percent`, `complete-machine-menu`, `complete-wikilink-note-query`,
   `complete-wikilink-task`, `complete-relation-label`, `complete-field-key` and
   `complete-tag-chain`. Report before/after timings and apply the frozen Mac p95
   budgets and 20% regression limit in
   `decisions:capture-keystrokes-have-latency-budgets`. The bare `:` and `^` lanes
   exercise other menus, so also time the recorded draft with and without its recipe on
   the new build for both `@sase_bob:` and `~foo`. The prototype's debug build took 528
   ms and 519 ms for `~foo`.
4. In bob-mac-capture, run `just portable-check` and follow its `AGENTS.md` for the
   best-effort scratch Mac build and test typecheck. Run `Scripts/macos-ci-check` before
   landing and `Scripts/macos-ci-check --landed` after the push, both through
   `/sase_monitor`. Verify both gates before closing.
5. Record the return with `sase bead return bob-cli-19p`, then close the bead with a
   note that lists what was verified. The check for Bryan: update bob on the Mac, then
   type `@sase_bob:` and `~foo` in front of `%o:agent %sase:mac …` and see both cards
   open.

## Evidence so far

**Current code.** All four faults were reproduced again on `7191b1995`; the commits
since do not touch capture. On the real vault, the recorded draft returns
`context: null` for both `@sase_bob:` and `~foo`. Without the recipe, it returns the New
ID prompt and `relation_to` rows (399 with `--open-first`, which the app uses).

**Prototype.** An earlier throwaway prototype, since deleted, compared 213 replies with
and without a recipe. Master matched on 61 and the prototype on 206. The other seven are
correct: three are the `%` menu, one is the refused move bullet, and three come from a
test recipe whose `]]` closed an unfinished `[[` before the caret. On the real vault,
the recorded draft gave the New ID prompt and 396 open rows for `~foo`; the vault has
gained three since.

**What it missed.** Review found both deletions in fault 4 on the baseline and the
prototype. A later check found the Go To rows described in the design. The 213
comparisons caught neither, so the tests above name them. The prototype did not run the
existing test suites.

## Out of scope

`@4` (a configured route scope) opens its filtered list only when it is the first or
last word of the line, so any directive after it turns the scope off. `capture-parse`
has the same rule, so changing it is a grammar decision. File it with `/sase_new_task`.
