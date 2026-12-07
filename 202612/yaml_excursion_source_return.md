---
tier: tale
title: Never strand a note in raw Source after a YAML excursion
goal:
  Every way out of a property-editor YAML excursion returns the pane to its prior view,
  or keeps Done up.
size: medium
decisions:
  derived_warning:
    ask:
      Should props Done also warn when the hand edit changed a bob-derived value, such
      as a ref note's parent?
    choices:
      warn:
        Done shows bob's reason for the derived value in a notice, then finishes
        normally
      skip:
        Mode fix only; derived edits keep reverting silently on bob's next projection
    default: warn
    why: Bryan's parent edit was silently reverted about five minutes later
    answer: warn
proposed_by: bbugyi200.athena.1kr
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-06 20:41:13
status: wip
---

# Never strand a note in raw Source after a YAML excursion

Task: `^fix-weird-state` in `~/bob/bob.md`. Bryan changed `parent` from `[[bob]]` to
`[[sase_blog]]` on `ref/chat/sase_blog_zettel_anchor_fold_triage.md` through the
Property Editor's YAML route, and the note was left in a "weird state". This plan fixes
that in the **bob-plugins** linked repo (open it with `/sase_repo`; plugin
`bob-ledger-tools`). There are no bob-cli or vault changes.

## What happened (evidence)

- `bob props show` reports that note's `parent` row as `role: derived`, owner
  `reading task`, reason "Projected from where the reading task lives; move the task."
  The Property Editor locks derived rows, so the only route was `y` / Ctrl+E. That route
  is the **props YAML excursion**: the note switches to raw Source and a **Done** button
  appears under the pane header.
- The edit was saved (vault commit `f4c1096f9`, 20:22:42). The screenshot
  (`img/20261206_202358.png`, 20:23:58) shows the whole pane in raw Source with no Done
  button: visible `#`/`##` heading markers, the `![[bob#^ref-…]]` embed shown as text,
  raw frontmatter, and no Ref Card. Annotation (1) marks the raw frontmatter and (2)
  marks the edited value.
- The Mac's live `.obsidian/workspace.json` still has that tab at
  `{"mode": "source", "source": true}`. So the excursion record and its Done button were
  cleared, but the leaf stayed in raw Source. Nothing on screen offers a way back.
- Later, a bob rewrite of the note (commit `67dbc0015`, 20:27:28) put `parent` back to
  `[[bob]]`, as the derived role predicts. The reading task still lives in `bob.md`.

## Root causes (code paths in `plugins/bob-ledger-tools/src/`)

1. **Done trusts an unverified restore.** `propertyEditorYamlDoneAttempt` (`298m`) does
   `await leaf.setViewState(record.viewState)`. It then clears the record, removes Done,
   and reopens the editor. The album (`242e`), record (`242pa`), bank (`248l`), and
   intentions (`297e`) Done paths do the same.
   - In Obsidian 1.15.1 (checked in the Mac's app bundle), `WorkspaceLeaf.setViewState`
     is wrapped in `if(!this.working){…}`. A call that arrives while the leaf is busy
     with another view change **resolves without doing anything**.
   - `MarkdownView.setState` is not guarded. It applies `source` itself: when the
     boolean differs, it calls `editMode.toggleSource()`.
   - The record-sheet and intention-card _entry_ jumps already work around a related
     problem ("reopening the same file can retain its current editor") by calling
     `leaf.view.setState(…, {history:false})` explicitly. No _exit_ path does this.
   - The unit fakes only record `leaf.workspaceState`, so they cannot see a dropped
     restore. The real-Obsidian check "Done restores Live Preview"
     (`scripts/obsidian-property-editor-e2e-surfaces.cjs`) only covers an unedited round
     trip on a plain note.
2. **Exits other than Done remove the Done button without restoring the mode.**
   - Navigation: `albumYamlExcursionHandleFileOpen` clears the record when the excursion
     leaf moves to another note. Obsidian keeps raw Source for the next note. It also
     records the raw-Source state in the tab history, so Back returns to the original
     note in raw Source with no Done button.
   - Plugin unload/redeploy: `teardownAlbumYamlExcursion` clears every record without
     restoring.
   - Starting a second excursion: `albumYamlExcursionBegin` drops the existing record.
     The caller has just captured the _current_ raw-Source view as the "prior" state.
     Example: reopen the editor from the palette mid-excursion and press `y` again. Done
     then faithfully restores raw Source.
   - Rename/delete (`propertyCleanupStalePropsExcursion`, `298d`) does restore, but
     through `leaf.setViewState` from inside a vault event, so it has the same drop
     risk.
3. **The props entry is missing the explicit switch.** `propertyEditorYamlJump` lacks
   the explicit `leaf.view.setState({mode:"source", source:true})` that the record and
   intention jumps use.

The screenshot alone cannot pin down which path Bryan hit. The fix closes all of them,
and step 1 reproduces the failure in real Obsidian first.

No recorded decision governs the YAML excursion lifecycle. The decisions roster was
checked; the nearest records are about cards and albums, not excursions.

## Steps

1. **Reproduce first (real Obsidian).** Extend the YAML round trip in
   `scripts/obsidian-property-editor-e2e-surfaces.cjs`. Run it before the fix and record
   which checks fail. The run command is in `docs/develop/validation.md` under the
   Property Editor runner; it needs a disposable bob build through `BOB_BIN` /
   `BOB_CLI_DIR`. Add these cases:
   - **Edited round trip:** `y`, change the key's line in the Source editor, then Done.
     Assert `view.getState().source === false` and that no `[data-album-yaml-done]`
     element is left.
   - **Busy leaf at Done:** start a non-awaited `leaf.openFile(sameFile)` or
     `setViewState` on the excursion leaf, then trigger Done straight away. Assert Live
     Preview afterwards; this is the dropped-restore reproduction.
   - **Navigate away and back:** open another note in the excursion leaf, then go Back
     through leaf history.
   - **Ref note (preferred):** if the fixture vault can host a `type: "[[ref]]"` note
     under `ref/`, run the exact scenario there: `+`, select `parent`, `y`, edit, Done.
     `scripts/obsidian-ref-card-acceptance-e2e*.cjs` already builds ref fixtures.
   - If the harness cannot run here, say so in the final report. Never mark these checks
     as passing without running them.
2. **Add a shared verified restore in `242e-plugin-album-yaml-excursion.js`.**
   - Add a pure helper `albumYamlViewModeMatches(priorState, currentState)`. It compares
     the Obsidian `{mode, source}` pair, treating a missing `source` as `false`. Export
     it through the existing exports fragment for tests.
   - Add an async mixin method `albumYamlExcursionRestoreView(leaf, record, path)`:
     1. Call `leaf.setViewState(prior)`, with the file pinned to `path`, as today.
     2. Read `leaf.view.getState()`. If the mode differs from the prior one, call
        `leaf.view.setState({...current, mode: prior.mode, source: prior.source}, {history:false})`.
     3. Read the state again. Return `{ok:true}` or
        `{ok:false, reason:"restore-unconfirmed"}`.
   - Keep `record.restoring = true` around the whole call.
3. **Make every Done path use it and stay up when the restore is unconfirmed.** Replace
   the inline restore in the props, album, record, bank, and intentions Done paths. On
   `restore-unconfirmed`:
   - keep the record and the Done button mounted;
   - show a Notice: "Couldn't leave Source — press Done again";
   - do not reopen the card;
   - return `{ok:false, reason:"restore-failed"}`.

   Route the rename/delete cleanup in `298d` through the same helper as well, deferred
   until the vault event has finished.

4. **Re-entry keeps the original prior state.** In `albumYamlExcursionBegin`, when the
   leaf already has a record for the same note, carry forward that record's `viewState`
   instead of `details.viewState`. The pre-excursion view stays the one Done returns to.
5. **Leaving the note parks the excursion; coming back resumes it.** In
   `albumYamlExcursionHandleFileOpen`, when the excursion leaf moves to another note:
   - Unmount Done. Mark the record `parked` instead of deleting it.
   - Once the leaf has finished opening, restore the prior mode on the new note through
     `leaf.view.setState`. Do this only if the leaf is still in the raw Source the
     excursion caused, so a Source toggle Bryan made himself is never overridden.
   - When a parked leaf shows the original note again in raw Source (Back), remount Done
     and resume the record.
   - When the parked leaf shows the original note in its prior mode, drop the record.
   - Closing the leaf drops the record, as the prune does today.
6. **Unload restores.** `teardownAlbumYamlExcursion` makes a best-effort,
   fire-and-forget `view.setState` back to the prior mode for every leaf still on its
   own note, then clears the records.
7. **Entry parity.** After its `openFile`, `propertyEditorYamlJump` (`298m`) also calls
   `leaf.view.setState({...getState(), mode:"source", source:true}, {history:false})`,
   as `recordSheetOpenSource` and `intentionCardJumpSource` already do.
8. **Derived-edit notice**
   > [!decision] derived_warning = warn
   - In `propertyEditorStartYamlExcursion`, store a compact snapshot on the record of
     the rows the pre-excursion report marks `derived` (key, occurrence, value, bob's
     `reason`). The report is already fetched there.
   - After a successful Done, compare that snapshot with the `apiPropertyShow` reread.
   - For each derived value that changed, show one Notice:
     `“<key>” is derived — <bob reason> Bob will restore it.` Done still reopens
     normally.
   - Under `skip`, leave this step out.
9. **Unit tests** (`node --test`). Add a fake leaf that models Obsidian: a `working`
   guard that drops concurrent `setViewState`, a `view.getState()` that reflects
   `source`, and a `view.setState` that applies it. Cover:
   - a dropped `setViewState` is recovered through `view.setState`, then the record
     clears and the editor reopens;
   - an unconfirmed restore keeps Done with a notice and does not reopen;
   - re-entry keeps the original prior state;
   - park, restore on the other note, resume on Back, drop on prior-mode return, and
     drop on leaf close;
   - teardown restores the mode;
   - under `warn`, one notice per changed derived value and none for loose edits.

   Change the existing "Done saves, restores the leaf mode…" test to assert the _view's_
   `source:false`, not only `workspaceState`. Files:
   - `scripts/test-ledger-tools-property-editor-entrypoints.cjs`
   - `scripts/test-ledger-tools-album-yaml-excursion.cjs`
   - the record, bank, and intention Done tests
     (`scripts/test-ledger-tools-record-card.cjs`,
     `scripts/test-ledger-tools-bank-setup.cjs`, and the intention-card suite).

10. **Docs.**
    - Update "YAML escape and recovery" in `docs/property-editor.md`: Done checks that
      the pane really left Source and stays up if it did not; leaving the note parks the
      excursion and restores your mode; Back resumes it. Under `warn`, also describe the
      derived-value notice.
    - Make the matching one-line updates where the other excursions describe Done:
      `docs/albums.md`, `docs/bob-ledger-tools.md`, `docs/intention-card.md`.
11. **Ship.**
    - Run `npm run build` (never hand-edit `main.js`), `npm test`, and
      `npm run docs:check`.
    - Bump the `bob-ledger-tools` manifest patch version. Re-baseline
      `scripts/plugin-bundle-budgets.json` only if the bundle gate asks, as recent
      commits do.
    - Rerun the step 1 real-Obsidian checks; they must now pass.
    - Run `bob plugins sync`, following the AGENTS.md rules if it refuses an overwrite.
    - Keep every hand-edited fragment at or below 1000 lines.

## Out of scope

- Moving the ref under `sase_blog`. That means moving its reading task
  (`^ref-sase-blog-zettel-anchor-fold-triage`) to `sase_blog.md`. It is Bryan's call,
  and the derived-row reason already points there.
- Rewriting Obsidian's tab history entries.
- Any bob-cli change. The derived role and its reason already come from
  `bob props show`.
