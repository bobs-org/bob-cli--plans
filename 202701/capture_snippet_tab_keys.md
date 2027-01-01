---
tier: tale
title: Make Tab and Shift-Tab leave snippets alone once you have moved on
goal:
  In the capture panel, Tab and Shift-Tab walk a snippet's fields only while you are in
  that snippet, and otherwise indent or outdent the row, matching sase's prompt
  composer.
size: medium
decisions:
  first_field:
    ask:
      At a snippet's first field, should Shift-Tab outdent the row, as sase's prompt
      composer does?
    choices:
      outdent:
        An indented continuation bullet outdents and Tab still reaches the next field
      consume: Shift-Tab does nothing there, which is today's documented behavior
    default: outdent
    why:
      The request is to match the composer, and sase has a test that pins this fallback
    answer: outdent
proposed_by: bbugyi200.athena.bob-cli-1bw--review
proposed_with: codex/gpt-6.3-astra
bead: bob-cli-1bw
decided_by: reviewer
decided_via: tui
create_time: 2027-01-01 17:39:50
status: wip
---

- **BEAD:**
  [bob-cli-1bw](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-1bw/README.md)

# Make Tab and Shift-Tab leave snippets alone once you have moved on

Task bead: `bob-cli-1bw`. All code changes are in the linked repo `bob-mac-capture`.

## Is the suspicion right?

**Yes. Tab jumping instead of indenting is a bug.** The panel can keep a snippet live
after you have moved to another row. When Tab reaches the snippet handler, it follows
the old field even from that new row.

The planner replayed keystrokes through the panel's real session, Ctrl-J and
bullet-indent code in a scratch build. The bullets sit below a parent line. Where
another row follows, it reads `- next`. End means moving to the end of the current line.
`‸` is the caret.

| You do                                                    | Today                                        | Should be                                       |
| --------------------------------------------------------- | -------------------------------------------- | ----------------------------------------------- |
| `- cmd` Tab, `ls`, End, Ctrl-J, **Tab**, with a row below | Caret jumps back up to ``the `ls` command‸`` | New row indents                                 |
| `- fex` Tab, `x`, Ctrl-J, **Tab**, with a row below       | Caret jumps back up to `for example, x‸`     | New row indents                                 |
| The same two on the last row                              | It takes two Tabs to indent                  | New row indents                                 |
| `- rctx` Tab, `x`, click the next row, **Tab**            | Caret jumps up to field 2                    | That row indents                                |
| `  - cmd` Tab, `ls`, Tab, **Shift-Tab**                   | Row outdents                                 | Back to the field                               |
| `rctx` Tab, `my notes`, Tab, **Shift-Tab**                | `my‸ notes`                                  | `my notes‸`                                     |
| `can` Tab, `cmd` Tab, `ls`, **Tab**                       | Jumps past `?`                               | Stops after `command`, still in the outer field |

(`cmd` is ``the `$1` command``, `fex` is `for example, $1`, `rctx` is
`Review $1 for context and inspiration$2.`, `can` is `Can you $1?`.)

## Root causes

The replay covered causes 1 to 4. Causes 5 to 7 come from reading the code. Verify them
in the hosted tests below. The scratch build did not run AppKit.

1. **Moving out of a snippet leaves it active.** In sase, entering NORMAL mode clears
   the session. The panel has no such mode, and neither Tab handler checks whether the
   selection still belongs to the snippet.
2. **The last Tab is always swallowed.** `applySnippetAdvance` returns `true` even when
   no field is left. Sase falls through to indenting
   (`test_prompt_insert_tab_final_tabstop_falls_back_to_bullet_indent`).
3. **Reaching the exit ends the session at once** (`advanceForEditor`), so Shift-Tab
   cannot go back. It also skips a nested snippet's exit. Sase does neither.
4. **Edits are guessed from a text diff that ignores the caret.** Typing a character
   equal to its neighbor (a space before a space, a newline before a newline) is
   recorded one place too late, so fields drift. In a random test of 50,426
   repetitive-text edits, the diff was wrong 6,899 times. Using the caret to break ties
   made that 0.
5. **The session can lag the text.** SwiftUI reports edits through `.onChange`.
   Expansion reads the live text view, but navigation uses the last reported offsets.
6. **Some Bob completions drop the session.** The ordinary path in
   `applySelectedCompletionReplacement` and several picker paths call `setPlainDraft`,
   which always clears it. Native splices and SASE completion take other paths.
7. **Inside a SASE recipe the order is reversed.** Tab advances before it tries to
   expand. Its comment calls this "the sase order", but sase expands first.

## New rules

These rules apply when the key reaches the draft editor's snippet handlers. Keep the
existing priority for composition, cards, pickers, type expansion and completions.

- **Tab** expands a trigger, then tries the next field, then a saved recipe at an empty
  tail, then bullet indentation. Stop at the first action.
- **Shift-Tab** goes to the previous field, else outdents the bullet (see
  `first_field`).
- **A snippet ends when you leave it.** Check the selection on the next editor key.
  Typing past the snippet's end or starting a new row there also ends it. Ordinary
  typing in a numbered field at the end still fills that field. Leaving just the inner
  snippet resumes the outer one.
- **A stop that would not move the caret or selection never uses up a key.**
- **A Tab or Shift-Tab that meets a live snippet never leaves the editor,** even when
  there is nothing to indent.

Ending on leave and skipping identical selections are panel choices. Sase checks whether
a target exists. Clicking away and straight back with no key in between keeps the
snippet. Retaining the draft with Escape, Ctrl-[ or Ctrl+Tab keeps the session.

Keep capture grammar in Bob (`decisions:mac-capture-is-a-thin-client`) and the visible
recipe menu's priority and pending accepts intact
(`decisions:recipe-completion-has-one-contract`). Keep `advance`, `retreat`, `applyEdit`
and `expandRich` byte-for-byte unchanged so the shared snipstop and sase traces still
agree.

## Changes

### 1. `Sources/CaptureCore/CaptureSnippetSession.swift` (portable, tested on Linux)

Delete `advanceForEditor` and add the methods below. A scratch version of this logic
passed every row above. `tab` and `shiftTab` return the range to select, or `nil` when
the caller should indent or outdent.

- In `leave(outside selection: NSRange)`, while the innermost span does not contain the
  selection (both ends inclusive), call `removeSession` on it.
- Implement `tab(selection:) -> NSRange?` in three steps.
  1. Call `leave(outside:)`. Return `nil` if no session is left.
  2. Loop `advance()`. Return the first stop whose range differs from `selection`.
  3. When no stop is left, the session is empty. If the finished stop was a default
     still fully selected, return its end as a caret. Otherwise return `nil`.
- `shiftTab(selection:) -> NSRange?` calls `leave(outside:)` on the real session first.
  Try `retreat()` on a copy until a different range appears. Commit the copy only then.
  If none appears, return `nil` and keep any session that survived the leave check.
- Give `reconcile(oldText:newText:)` an optional `caret: Int? = nil` argument.
  1. Work in UTF-16 units throughout. Skip identical input. Compute the longest common
     prefix `p` and suffix `s` independently. Start with `x = p` and let `m` be the
     shorter length. If `p + s > m`, set `x` to `caret - max(0, newLength - oldLength)`
     clamped to `m - s ... p`, keeping `p` if the post-edit caret is unknown. **Reset
     `s = m - x` in this case**, even without a caret, so the two ends never overlap.
  2. For a pure insertion at `x`, while the innermost span ends there, remove that
     session unless the current stop belongs to it, is numbered, ends at `x`, and the
     inserted text does not start with `\n` or `\r`.
  3. Call `applyEdit` over `x ..< oldLength - s` with `newLength - s - x` units
     inserted.

### 2. `Sources/BobMacCapture/CapturePanelModel.swift`

- Add `settleSnippet(text:caretUTF16:)`. When the editor is ahead, reconcile the active
  session against its live text once. Update `snippetObservedDraft` so the matching
  SwiftUI callback cannot apply the edit again. Only sync a selection into an
  `attributedDraft` that matches the text used to compute it.
- Guard the reverse case too. When `setPlainDraft` preserves a snippet, the model can be
  ahead of the view. Track the replacement until the view catches up. Never treat the
  old view as an undo, drop a session from its stale selection, or select a new offset
  in the old text. An immediate Tab must act once on the accepted draft. Clear pending
  state on draft replacement. Keep `finishProgrammaticSnippetEdit` the sole owner of its
  edit, including snippet picker and SASE accepts.
- From `editorTextDidChange`, convert the reported caret (or the matching collapsed
  selection) from UTF-8 to UTF-16 in the changed text. Pass nil when unknown. Keep the
  undo-checkpoint branch first, even when the last Tab has ended the session.
- Replace `advanceSnippetSession` and `retreatSnippetSession` with thin wrappers over
  `tab` and `shiftTab`. Wrap `leave` too. Refresh the field indicator after each,
  including when the result is nil.
- Let `setPlainDraft` clear by default. Opt in to preserving fields for edits of the
  current draft in `applySelectedCompletionReplacement`,
  `commitRouteCompletionOnAcceptKey`, `applyCompletionEdit`, `applyDraftSplice`, picker
  insertions and their ID or label follow-ups, and `applyCaptureRewrite`. Check what
  each caller edits. `suppressedCompletionAcceptanceDraft` also appears on cancellations
  and can be nil on a fallback. Discard, stash, template, duplicate, swap and submit
  keep clearing.
- Use the known replacement range and inserted length when available. Bob can put the
  caret somewhere other than the end of the edit. For a multi-edit `CaptureDraftSplice`,
  map the actual edits right to left, including token widening and trailing text. Its
  single undo range can cover untouched fields between edits. Keep native and fallback
  results alike and apply each edit only once.

### 3. `Sources/BobMacCapture/CapturePanelController.swift`

- Use this order in `applyTabEditorAssist` at every caret position.
  1. Return `false` first if a SASE menu is visible, as now.
  2. Note whether a session is active (`hadSnippet`). Then settle with the live text and
     caret, and call `leave(outside:)`. Leaving first lets a trigger typed in the outer
     field nest in the outer snippet.
  3. Try expansion with the existing scope and trigger guards.
  4. Try `tab` through `applySnippetAdvance`. Return `false` from that helper on nil so
     fallback can run. On a range, select, scroll and sync.
  5. In a SASE payload, try the empty-tail preload. Keep the unselected machine menu's
     shortcut to edit a stored recipe.
  6. Indent the bullet.
  7. Return `true` if anything acted or `hadSnippet`.
- In `applySnippetRetreat`, note `hadSnippet` and settle, then try `shiftTab`, then
  `applyBulletIndentation(.decrease)`. Return `true` if either acted or `hadSnippet`.
- Call `model.dismissCompletion()` when either key moves to a field, so no menu is left
  open at the old caret.
- In `routeCaptureKeyDown`, after the replay queue and `holdOrFlushTypeAheadKey`, settle
  and call `leave(outside:)` for a key reaching the focused draft editor. Both paths
  through `routeKeyDown` reach here, with or without a SASE store. A buffered key counts
  only when delivered. Leave cards, picker keys, marked text and shortcuts that hide the
  panel alone. Skip Tab and Shift-Tab here so their handlers can remember `hadSnippet`.
  Check for an active session before reading the text.
- Correct the two Tab-order comments. `CaptureKeyCommandRouter` needs no routing change.

> [!decision] first_field = outdent Build `applySnippetRetreat` as written above. On an
> indented continuation bullet, test that Shift-Tab at field 1 outdents by two spaces
> and the next Tab finds field 2 two spaces earlier, as in
> `test_prompt_insert_shift_tab_first_tabstop_falls_back_and_remaps_session`.

> [!decision] first_field = consume When `shiftTab` finds no earlier field and the
> session is still active, return `true` without outdenting. Test that the bullet and
> selection stay put and Tab still finds field 2. A caret outside the snippet still
> outdents.

### 4. Docs in `bob-mac-capture`

- In `docs/keyboard.md`, reflect the approved first-field choice in the Tab and
  Shift-Tab rows and the paragraph that starts "The editor turns off macOS autocorrect".
- In `docs/capture-panel.md` under Snippets, say when a snippet ends.
- In `docs/sase-recipes.md`, give the new Tab order of completion, expansion, next
  field, saved recipe and indentation.

## Tests

**CaptureCore** (`CaptureSnippetGoldenVectorsTests.swift` or a new sibling file)

- Every table row at engine level. Supply the text and selection after the edit and
  check the returned range or nil. The controller tests own actual indentation.
- `leave`, including inner-only leave.
- Skipped no-move stops in both directions, and an untouched default collapsing to its
  end.
- A Shift-Tab with no earlier field leaving the session equal to what it was.
- Check a space before a space, a newline before a newline, Backspace in repeated text,
  emoji, CRLF, and a nil caret. Compare the resulting stops and spans with applying the
  known edit. With no caret, expect the rightmost valid placement.
- Replace `testAdvanceForEditorCompletesTrailingExit`. The golden-vector digest and
  traces must pass unchanged.

**BobMacCapture** (`CaptureSnippetSessionIntegrationTests.swift` and hosted tests)

- Run the first four table rows through `routeKeyDown` with a fixed catalog. Check text,
  caret and indicator. Also test both fallbacks on a continuation bullet with room to
  move. Tab at the final numbered stop indents immediately and ends the session.
  Shift-Tab at the first field follows the approved choice above.
- Type in field 1 and press Tab before SwiftUI reports the edit. Check field 2 in both
  view and model after the callback. Repeat with a held key replayed after a rewrite. No
  double shift, even with the SASE store absent.
- Type on another row, then return. Tab indents. Clicking away and back without a key,
  hiding and reopening, and keys in a picker leave the fields intact.
- Accept a Bob completion in field 1 and press Tab while the view still has the old
  text. Verify field 2 when both copies agree. Cover a picker splice through native and
  fallback paths, with an untouched stop between two edits. Replacing the whole draft
  still clears the session.
- With a current parse, a recipe-only trigger in a live field expands before Tab
  advances. Visible completions still win. Keep the stored-recipe preload test green.
- With an active session on row 1, a final Tab keeps focus. With no session and no
  applicable assist, the existing focus traversal still works.
- Expand, type, press Ctrl-J and Tab in the real SwiftUI editor
  (`usesPanelEditor: true`).
- In `testNestedExpansionAdvancesRetreatsAndUndoRestoresPriorSession`, both inner and
  outer fields select `{0, 5}`. Shift-Tab finds no different target. The next Tab goes
  straight to `{6, 3}`. Keep both undo checks. Test a real retreat separately with the
  `cmd` exit in the table.

## Verify and finish

1. Before editing, open `bob-mac-capture` with `/sase_repo` and read its rules through
   `sase memory read -p bob-mac-capture AGENTS.md -r "Implement the snippet key fix"`.
   Never build on the MacBook.
2. Run `just portable-check` and `just docs-check`. Ask for a worker slot first if the
   host notice requires it.
3. Check `decisions:capture-keystrokes-have-latency-budgets`. Compare the same warm Tab
   and typing cases before and after. Keep `snippet-tab` and `snippet-paint` signposts,
   with no new subprocesses or vault reads. Keep the test for selection sync without
   reconstructing the draft. Label portable timings separately from Mac measurements. A
   budget miss or regression over 20% blocks landing under that decision.
4. Run `Scripts/macos-ci-check` through `/sase_monitor` before landing. Linux cannot
   compile AppKit. Require the whole check, including Build and both Test steps. Once
   green, stage `Scripts/macos-ci-check --landed` through `/sase_monitor` with a
   follow-up to verify the push and finish the bead. Then explicitly commit through
   `/sase_final` with the bead kept open so the monitor runs after the push. Always run
   the landed check after every push, even after a clean rebase.
5. Only after that passes, record the return and close the bead.

   ```bash
   sase bead return bob-cli-1bw -o done -s '<what changed, at most 160 characters>' \
     -v 'In Capture, put "- cmd" below a parent and above "- next". After cmd press Tab, type ls, move to line end, then Ctrl-J and Tab. The new bullet indents.' \
     -e <commit SHA>
   sase bead close bob-cli-1bw --note "<what you verified>"
   ```

Never edit vault files.

## Out of scope

- Sase's composer, snipstop, and the Obsidian plugins.
- Which words expand. With `tab_mode: all`, Tab right after a word such as `tab` or
  `key` still expands it, as in sase.
- How deep Tab may indent a bullet.
