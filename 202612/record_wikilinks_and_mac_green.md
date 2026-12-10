---
tier: tale
title:
  Restore record-note wikilink completion, return Mac master CI to green, and close the
  Record Link landing
goal:
  Record-note `[[` and `((` complete again in bob, the Mac record tests run against
  truthful fixtures and pass on macOS CI, and bob-cli-wc.8.5 plus its ready plan
  ancestors close.
size: medium
proposed_by: bbugyi200.athena.bob-cli-wc.8.5.land
proposed_with: claude/opus
bead: bob-cli-wc.8.5
create_time: 2026-12-10 10:24:35
status: done
---

- **BEAD:**
  [bob-cli-wc.8.5](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-wc/bob-cli-wc.8.5.md)

# Restore record-note wikilinks, green the Mac record tests, close the landing

This tale finishes the landing of epic `bob-cli-wc.8.5`. It has no land agent of its
own: its coder owns the closeout in section 5, including the ready plan ancestors
`bob-cli-wc.8` and `bob-cli-wc`. Do the closeout in the same turn as the final verified
code. Never wait for this work's own commit, push, SHA, or post-push CI before closing.

## What the lander verified

Read `bob-cli-wc.8.5` and its three phases with
`sase bead read <id> -r "Need landing evidence and current notes"`. The epic spec is
`plan:202612/record_links_finish.md`. The previous repair tale is
`plan:202612/record_links_final_repairs.md` (marked done, but its closeout never ran).
Read both with `sase artifact read <ref> "<why>"`.

Already complete; keep it as is:

- **bob-cli comma rewrite** (`9f3c0f2c`, perf `9b0ae173` + `c9d70c05`, docs `77bd7a41`
  - `7f47361e`). The final 30-run release A/B in `docs/develop/capture-performance.md`
    passes the 20% gate: `rewrite-record-comma` p95 6.318 ms against a 5.425 ms baseline
    (+16.5%). `complete-record-ref` improved.
- **bob-plugins nested stamp ownership** (`60faef8d`).
  `recordLinkIndexFirstLevelBulletLine` now skips preceding siblings and their subtrees.
  The record-walk (21) and cabinets-links (25) suites pass at `fed423cf`, and
  `npm run build:check` is clean.
  `bob plugins list --repo <opened bob-plugins> --no-pull` reports `bob-ledger-tools`
  **synced** (vault bytes match committed source), so no redeploy is needed unless you
  change the plugin.
- **Integration:** later bob-cli commits `983b5134`/`91f1a2dd` (route scopes and their
  auto-apply) and `7c020306` (type accelerators) auto-apply only album/notebook/prose
  scope rows and types. `record_ref` still never auto-applies. No epic-symbol entries
  exist for `wc.8.5`, `wc.8`, or `wc`. bob-cli has no `symvision` just recipe.

Still broken; this tale fixes it:

1. **Bob regression (unreleased).** Commit `21d00ce3` (phase `bob-cli-wc.5`, grammar 45)
   added a catch-all in `record_completion_at`
   (`src/native/capture_language/record_ref.rs`, the final
   `if item.start <= cursor && cursor <= item.end { return Some(NoMenu) }`).
   `records::try_complete` (`src/native/capture_complete/records.rs`, `NoMenu` arm) runs
   before the engine's wikilink claims (`engine.rs` `build_result_inner`:
   `capture_links::completion_field_at`, then
   `capture_task_wikilinks::completion_field_at`). So `[[` note/heading/block wikilinks
   and `((` Task Wikilinks on record note text now return
   `{"context":null,"candidates":[],"query":""}`.
   - Reproduced on a debug build of master `91f1a2dd` in the generator's scratch vault:
     `Ramen Nagi @eat/\n- See the [[d` returns empty, while `Buy milk [[d` returns
     `wikilink_note` with `dev]]`.
   - The grammar-43 fixtures at bob-mac-capture `2d41843e` carried real `wikilink_note`
     and `wikilink_task` rows for these drafts.
   - The commit's own scope was "stops task-type, /, and = menus on record note text";
     wikilinks were never meant to stop. The Mac ships `recordCardYieldsToEditorAssist`
     for exactly these lists.
   - No release tag contains `21d00ce3`; fix it before the train ships it.
2. **Mac master CI red since `916b3f7b`.** Every master run from `916b3f7b` through
   `b7f41204` fails Test on the same five tests (for example run 48551027544; the last
   green is `2d41843e`, run 48507414144). The previous tale caused all five:
   - `def43782` regenerated record fixtures against the regressed bob. Wikilink and
     task-wikilink replies became empty, and the README lost the `single` album lines
     that the generator still builds.
   - `e900eb07` then deleted the record-note link tests
     (`testRecordNoteLinkReturnInsertsWithoutCapturingAndRestoresCard`,
     `testRecordNoteLinkTabInsertsWithoutCapturing`,
     `testRecordNoteListKeepsItsSlotWhileAnalysisRestarts`,
     `testRecordNoteLinkEscapeRestoresCardThenDismissesIt`). It replaced them with
     `testRecordNoteEmptyWikilinkReply*`, and rewrote CaptureCore
     `testEditorListsOwnTheSlotWithoutARecordCompletionSnapshot` to enshrine "Bob 0.8.0
     returns an empty reply". Those tests wait for `completionResponse`, which never
     publishes an empty reply, so they time out.
   - `testRecordTaskPickerShowsAddBlockIDAndCancelsBackToPicker` and
     `testRecordTaskPickerYieldsToChipThenRestoresCard` time out because the `((`
     fixtures are now empty.
   - `testRecordNoteCommaRestoreAndA9StatesUseRealBobReplies` (from `916b3f7b`) has two
     faults:
     - It switched **every** subcase to `@single/only`. The populated-list, doubled,
       undo, paste, stale, and tip subcases need `@eat/nagi`'s sibling list and the
       `@eat/nagi\n- note +` tip rewrite that fake-bob only answers for `@eat/nagi`.
     - Its settled-empty wait requires `completionResponse` non-nil with zero
       candidates. `CapturePanelModel` (~line 12229,
       `published = completion.candidates.isEmpty && ... ? nil : completion`) never
       publishes an empty reply. The fake-bob call log in run 48570018999 shows the
       rewrite and the `capture-complete --all-tasks --cursor 21` call happened, so only
       the wait condition is wrong.
   - Unrelated CI noise: the SnoozeWakeHUD countdown miss is known flake `bob-cli-vo`;
     the CaptureCore background-lane expiry is `bob-cli-v4`; "no steps reported" runner
     failures are `bob-cli-wf`. Rerun on those; do not file duplicates.

Follow-up triage is complete. No child has a `PROPOSED FOLLOW-UP:` entry, both items
above are epic-caused, and the lander filed nothing new. Its note on `bob-cli-wc.8.5`
records these outcomes.

## Governing decisions and fixed choices

Read each through `/sase_memory_read` before changing governed behavior.

- `decisions:record-plus-names-a-sibling`: record note text owns `+stem`, mid-line `#`,
  and the comma alias. Wikilink interiors stay prose for `+`. This tale only lets
  `[[`/`((` editor assists answer again. It must not reopen task-type, `/`, `=`, task
  parent, or drawer menus on record text.
- `decisions:record-section-bullets-select-record-h2s`: first-level `- #`/`- /` stays
  the record section menu.
- `decisions:capture-keystrokes-have-latency-budgets`: name the lane (`capture-complete`
  with the caret in `[[`/`((` on record note text). Bench before (empty success) and
  after, compare against the same binary's plain-task `[[d` lane, and keep task drafts
  read-free.
- `decisions:mac-capture-is-a-thin-client`: fixtures come from Bob through
  `Scripts/generate-record-fixtures.sh`; never hand-edit fixture JSON. Swift gains no
  grammar.
- `decisions:capture-type-expansion-types-the-lead`: record refs never auto-apply.
- `decisions:bob-cli-releases-ride-a-daily-train`: no `Cargo.toml` version or
  `CHANGELOG.md` edits. No JSON field changes, so no `!`.
  - This restores grammar-43 behavior that grammar 45 dropped by accident. Do not bump
    `GRAMMAR_REVISION` unless the repo's grammar policy (docs/reference) requires it for
    a completion-behavior fix. If it does, also update `CaptureGrammarGate` expectations
    on the Mac.
- `decisions:decision-rules-are-read-at-planning-time`: consult the roster again if the
  fix spreads beyond this scope.

Keep the epic's accepted choices: `record_sections = full`, `plus_non_ref = prose`,
`cross_album_ref = refuse`, `section_catalog = record_only`. No memory change is
planned.

## 1. bob-cli: let `[[` and `((` answer on record note text

1. In `record_completion_at`, on a `RecordClaim::Note` item, decline the record claim
   when the caret sits in a `[[` note/heading/block wikilink field or a `((` Task
   Wikilink field. The engine's existing claims then answer with the item's current note
   path.
   - Decline only after the create-title, field-value, `+` ref, bare-`+`, mid-line `#`,
     and bullet-start `#`/`/` checks.
   - Every other caret keeps `NoMenu`.
   - Create titles and field values still open nothing. Link-list values such as
     `companions:: [[k` keep the record value menu that already claims them first.
   - `capture_language` is lexical and does no vault I/O. If the wikilink field helpers
     live outside it, add a dedicated `RecordCompletionClaim` variant (for example
     `EditorAssist`) that `records.rs` maps to `Ok(None)`. Do not import native modules
     into the lexer.
   - Check every other caller of `record_completion_at`, including capture-rewrite and
     `record_probe_menu`, so behavior outside completion is unchanged.
2. Tests (`src/native/capture_complete/tests/` or `tests/cli/capture/`, a temp vault
   with an album, two records, and a note `dev.md` holding an ID-bearing and an ID-less
   `#task`). For create (`Ramen Nagi @eat/\n- See the [[d`) and update
   (`@eat/nagi\n- See the [[d`):
   - `[[d` returns `wikilink_note` with `dev]]`;
   - `[[dev#` returns heading rows;
   - `((` with `--all-tasks` returns `wikilink_task` rows, the ID-less row carrying
     `requires_block_id`;
   - unchanged and asserted: bare `+` stays `record_ref` with `initial_selection: none`;
     mid-line `#` stays `record_tag`; `- #` stays `record_section`; a plain note gap
     stays the empty success; the create title and a field value open nothing;
     `companions:: [[k` keeps its value menu.
3. Bench: add or reuse a `scripts/dev/bench_capture` lane for record-note `[[d`. Report
   p50/p95 for it and the plain `[[d` lane on one release binary (host, revision,
   samples) in the commit body. The record lane may exceed the plain lane only by the
   record-policy read it already paid before this fix.
4. Docs and help (read the `docs.md` reference memory first):
   - In `docs/capture.md` (~line 7914), "A caret anywhere else in a claimed record item
     is an empty success …" must say that `[[` note/heading/block wikilinks and `((`
     Task Wikilinks keep completing on record note text.
   - Fix any `capture-complete` long-help sentence that says otherwise, and regenerate
     the CLI reference and goldens the way earlier capture phases did.
5. `just check` and `just docs-check`; do not run `just check-full`. Commit
   `fix(capture): keep wikilink completion on record note text`.

## 2. bob-mac-capture: truthful fixtures and restored record tests

Open the repo with `/sase_repo` and follow its `AGENTS.md`. Rebase onto the latest
`origin/master` first; route-scope work (`ccf7b47d`, `ccc1f814`, and any newer
`bob-cli-we`/`bob-cli-wm` commits) must stay intact.

1. **Regenerate fixtures.** Build bob from the section-1 tree (a debug build in
   `$CARGO_TARGET_DIR` is fine) and run
   `BOB_BIN=<built bob> BOB_COMMIT="bob-cli <sha>" Scripts/generate-record-fixtures.sh`.
   - Confirm `record-complete-{create,update}-{note,note-filtered,task}.json` carry
     `wikilink_note`/`wikilink_task` rows again, and the parse fixtures match.
   - Restore the README lines `def43782` dropped: the `single` album (`item`, one
     current record, no siblings), `single/only.md`, and the bare-plus
     parse/complete/rewrite fixtures. Record the bob identity.
   - Value-suggestion tie order can shift between freshly generated vaults. Tests must
     pick rows by value, not by index; replace `ad102494`'s `selectNextCompletion()`
     with a value lookup.
2. **Restore the link tests.** Bring back the four `CaptureRecordPanelTests` methods
   deleted by `e900eb07` from `2d41843e`, and delete the two
   `testRecordNoteEmptyWikilinkReply*` methods.
   - Restore CaptureCore `testEditorListsOwnTheSlotWithoutARecordCompletionSnapshot` to
     its `record-complete-{create,update}-note.json` `wikilink_note` form, without the
     "Bob 0.8.0 returns an empty reply" block.
   - Keep the genuinely updated counts (`eat.count`, `· N` label) at whatever the
     regenerated fixtures say.
   - Keep `b7f41204`'s Bob-call diagnostics only where they help.
3. **Task Wikilink picker tests.** Both `testRecordTaskPicker*` tests must pass against
   the regenerated `((` fixtures. Fix production code only if a truthful fixture exposes
   a real defect.
4. **Repair `testRecordNoteCommaRestoreAndA9StatesUseRealBobReplies`.**
   - Use `@single/only` only for the settled-empty Space and Escape subcases. Restore
     `@eat/nagi` drafts for doubled `,,`, populated list, Undo, paste, stale reply, and
     tip, as at `2d41843e`.
   - Detect the settled-empty state without `completionResponse`. Wait until:
     - the text is the plus draft and the opener arm is live;
     - the fake-bob log holds the `capture-complete … --cursor 21` call for that draft;
     - `analysisSettledForTesting` is true.
   - Then assert:
     - `completionResponse == nil`, since an empty reply is never published;
     - `relationEqualsOpenerRestorable`;
     - the exact restored text (`pre + ", "` for Space, `pre + ","` for Escape);
     - the arm is cleared and no capture mutation happened.
   - If `latestCompletionContextForTesting` is not set for empty replies, add one narrow
     `ForTesting` accessor that records the last received (pre-publish) completion
     response, and assert its `record_ref` context, cursor 21, and replacement 20..21.
   - Keep `testRecordNoteCommaRestoreWorksBeforeTheEmptyCompletionSettles` as the
     separate pre-response test.
5. Verify:
   - `just portable-check` and `just docs-check`;
   - the best-effort scratch Mac typecheck per `AGENTS.md`;
   - `Scripts/macos-ci-check` against the final worktree snapshot, through
     `/sase_monitor`. It must pass Lint, Build, Test, Bundle, Verify, Launch smoke, and
     Install.
   - Never land uncompiled Swift or a known-red snapshot.
   - The post-push exact-SHA watch stays required by `AGENTS.md`, but do not order the
     closeout after this tale's own push; the precommit snapshot gate verifies the code.

## 3. Integration recheck

- Before closing, `git fetch` all three repositories and review commits that landed
  after `91f1a2dd` (bob-cli), `fed423cf` (bob-plugins), and `b7f41204` (Mac). Update
  anything that now overlaps record completion, record fixtures, or the Links cabinet.
- If you changed bob-plugins, run `npm ci`, `npm run build:check`, the record-walk and
  cabinets-links suites, `npm test`, `npm run validate`, and `npm run docs:check`. Then
  run `bob plugins sync --repo <opened path> --no-pull -p bob-ledger-tools` per its
  `CLAUDE.md` refusal rules, and never `-F`.
- If Obsidian is reachable, do the live Record Link pass from the epic plan. If a
  grammar-48 bob is installed on the Mac, run `Scripts/capture-perf-report` and the
  end-to-end record pass. Otherwise record both as the plan-permitted pending checks.

## 4. Acceptance

1. On record note text, `[[`/`((` complete through bob exactly as on task text. Every
   other record-owned caret behaves as before. Tests, bench numbers, and docs cover the
   lane.
2. Mac fixtures are regenerated from the fixed bob, the README matches the generator,
   the deleted link tests are back, and the five failing tests pass.
3. `Scripts/macos-ci-check` passes every required step on the final snapshot; bob-cli
   `just check` and `just docs-check` pass.
4. No `Cargo.toml` version or `CHANGELOG.md` edits.

## 5. Close `bob-cli-wc.8.5` and its ready plan ancestors (same turn)

1. Reread `bob-cli-wc.8.5` and its phases. Reconcile every note with the final code and
   evidence. The close note must cover:
   - the earlier repairs (perf gate pass, plugin nesting fix, deploy state);
   - this tale's Bob fix and Mac repair;
   - the integration review;
   - the gate runs (precommit run URL);
   - the lander's triage outcome (no proposals; `bob-cli-vo`, `bob-cli-v4`, and
     `bob-cli-wf` cover the CI noise);
   - the pending live checks.
2. Run `sase bead epic-symbols bob-cli-wc.8.5`. Resolve any entry by wiring,
   privatizing, a justified non-test pragma, or deletion; re-key only to a still-open
   bead that needs it. Then `sase bead close bob-cli-wc.8.5 --note "<verification>"`.
   Resolve rejections and retry normally; never use `--force` to make a landing succeed.
3. Run `just symvision` if the recipe exists (absent at review; say so). Set
   `status: done` in `plan:202612/record_links_finish.md` through the plans sidecar
   opened with `/sase_repo`.
4. Parent `bob-cli-wc.8` (plan bead, plan `plan:202612/record_links_landing_fixes.md`):
   - Reread its landing note, all descendants and their notes, the linked plan, and
     post-child drift.
   - Its four phases are closed and its triage note's outcomes stand.
   - If it is fully complete, retire `sase bead epic-symbols bob-cli-wc.8` (none at
     review), then `sase bead close bob-cli-wc.8 --note "<rechecked>"`, run
     `just symvision` if available, and mark its plan `status: done`.
5. Root `bob-cli-wc` (plan `plan:202612/record_ref_plus_and_sections.md`): apply the
   same full review.
   - Preserve its prior outcomes; do not duplicate them: `bob-cli-wg`, `wh`, `wi`, `wj`,
     `vi`, `s2`, `w6`, and the already-closed `wb`/`w7`/`w8`.
   - Confirm the grammar-45 wikilink regression from this tale is fixed.
   - If it is fully complete, retire its epic symbols, close it with a verification
     note, run `just symvision` if available, and mark its plan done.
   - Then check for any further directly parented plan.
6. Stop at the first incomplete or ambiguous ancestor, add a precise blocker note to it,
   and report it. Never force a successful nested landing.
7. Finish through `/sase_final`, declaring every changed repository for commit. Report
   exactly which beads closed and any remaining blocker.
