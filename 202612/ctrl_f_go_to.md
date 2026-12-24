---
tier: epic
title: Ctrl-F Go To search and one-meaning slash and backslash aliases
goal: Ctrl-F searches tasks from any capture draft, a second Ctrl-F flips to notes
  and back, and `/` always means `#` while `\` always means `%`, including at the
  start of a line.
decisions:
  backslash_start:
    ask: What should `\` type at an empty item start once `/` types `#` there?
    choices:
      percent: '`\` opens the `%` directive menu, the same as everywhere else'
      hash: '`\` keeps typing `#` there, so two keys open the type menu'
    default: percent
    why: The note asks for `%` "like it does elsewhere", and only `\` types `%` elsewhere
    answer: percent
  memory_glossary:
    ask: Correct the Capture Alias, Capture Panel, and Capture glossary strands for
      the new keys?
    default: true
    memory:
    - glossary:capture-alias
    - glossary:capture-panel
    - glossary:capture
    corrects: '`\` → `#` at an empty item start wherever a bare `#` opens the task-type'
    answer: true
  memory_goto_decision:
    ask: Record a new decision that Go To is an app gesture and not capture grammar?
    default: false
    memory:
    - decisions
    answer: false
phases:
- id: goto-flag
  title: Serve Go To rows through an explicit capture-complete flag
  depends_on: []
  size: medium
  description: 'goto-flag: Add `bob capture-complete -g/--goto tasks|notes` in bob-cli.
    It serves the existing Go To rows for a plain query, with no draft grammar. Purely
    additive.'
- id: mac-ctrl-f
  title: Open Go To with Ctrl-F over the untouched draft
  depends_on:
  - goto-flag
  size: medium
  description: 'mac-ctrl-f: In bob-mac-capture, make Ctrl-F open Go To Tasks over
    any draft and toggle Tasks and Notes, using `--goto`. Remove the slash-token entry,
    swap, and peel paths.'
- id: alias-flip
  title: Make slash always hash and backslash always percent
  depends_on:
  - mac-ctrl-f
  size: medium
  description: 'alias-flip: In bob-cli, remove the `/` and `//` Go To grammar and
    the line-start alias exceptions, bump the grammar to 55, and update Mac fixtures,
    docs, and accepted memory.'
proposed_by: bbugyi200.athena.bob-cli-12c
proposed_with: claude/opus
parent_bead: bob-cli-12c
decided_by: reviewer
decided_via: tui
create_time: 2026-12-21 22:15:43
status: done
bead_id: bob-cli-12c.1
---

- **PROMPT:** [prompts/202612/ctrl_f_go_to.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/ctrl_f_go_to.md)
- **BEAD:** [bob-cli-12c.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-12c/bob-cli-12c.1.md)

# Ctrl-F Go To search and one-meaning slash and backslash aliases

Sponsoring bead: `bob-cli-12c`.

## What Bryan gets

| Key                            | Today                                      | After                                                   |
| ------------------------------ | ------------------------------------------ | ------------------------------------------------------- |
| `Ctrl-F` in the capture editor | Native move-one-character-right            | Opens Go To · Tasks over the current draft              |
| `Ctrl-F` in Go To · Tasks      | Nothing                                    | Switches to Go To · Notes, keeping the filter text      |
| `Ctrl-F` in Go To · Notes      | Nothing                                    | Switches back to Go To · Tasks, keeping the filter text |
| `/` at an empty item start     | Opens Go To (whole draft) or stays literal | Types `#` and opens the type menu                       |
| `/` elsewhere                  | Types `#` where Bob opens a `#` menu       | Unchanged                                               |
| `\` at an empty item start     | Types `#`                                  | Types `%` and opens the directive menu                  |
| `\` elsewhere                  | Types `%` where Bob opens the `%` menu     | Unchanged                                               |

The main gain over a plain key swap: Go To stops being text in the draft. Today `/` only
works when the draft is empty, so a half-written capture must be stashed first. With a
chord, the draft is never touched, and it is still there after the task opens.

### How the request was read

The task note says "`/` should alias to `%` in that case like it does elsewhere". `/`
never types `%`; `\` does, and `\` is the key with a line-start exception today. The
sibling note also says to use `/` for `#` "everywhere". So this plan reads that `/` as a
typo for `\`. The `backslash_start` decision lets Bryan overrule that.

## Design

1. **Go To is an app gesture, not grammar.** `/` must become `#` at an empty item start,
   so a whole-draft `/` can no longer also mean Go To: the parse lane could open the
   picker before the rewrite lane answers. The app asks Bob for rows with an explicit
   flag instead. Bob still owns the rows, order, and scopes
   (`decisions:mac-capture-is-a-thin-client`).
2. **The Go To session never edits, sends, or submits the draft.** This is the main
   safety rule. A real draft now sits behind the picker, so no key in Go To may capture
   it.
3. **Safe order.** The flag lands first (additive), then the app adopts it, then the
   grammar flips. No step leaves the new app without a working search.
4. **Lane cost** (`decisions:capture-keystrokes-have-latency-budgets`). Opening Go To
   uses the warm task and note pools the app already keeps, and no longer waits for a
   parse and rewrite. Filtering stays local. Each phase reports the affected bench
   lanes.
5. **Closed scope is unchanged** (`decisions:task-pickers-toggle-closed-with-cmd-x`).
   Command-X still toggles Closed in Tasks and Archive in Notes.
6. `@route^id` (caret Go To, mode `task_goto`) is a different feature and does not
   change.

---

## Phase `goto-flag` (bob-cli)

Add `-g, --goto <SCOPE>` to `bob capture-complete`, with values `tasks` and `notes`.
Read `cli_rules.md` and `docs.md` memory first.

**Contract**

- With `--goto`, TEXT is a plain search query, not a draft. No capture grammar, template
  gate, or record logic runs. Slashes, spaces, `#`, and `@` are ordinary query text.
  TEXT may be empty.
- The query is `TEXT[..cursor]`. `--cursor` stays required and keeps its validation.
- `tasks` returns context `task_goto` from `task_goto_candidates`; `notes` returns
  context `note_goto` from `note_goto_candidates`, including the top-level `note_goto`
  object. Rows, order, warnings, and `initial_selection` match what `/query` and
  `//query` return today.
- `replacement`, `picker.marker_range`, and `picker.trigger_removal_range` all cover the
  whole TEXT. `picker.scope_token` is `tasks` or `notes`. `action_continuation_keys` is
  omitted.
- `--closed-tasks` works only with `tasks`, and `--archived-notes` only with `notes`;
  the other pairing is a usage error. `--all-tasks` is accepted and has no effect,
  because the app always sends it. `--goto` conflicts with `--links-only`,
  `--task-links`, `--source-note`, `--draft-candidates`, `--open-first`,
  `--next-missing-field`, and `--record-field`.
- Existing `/query` and `//query` behavior is untouched in this phase, and the grammar
  revision stays at 54.

**Where**

- `src/native/capture_complete/cli.rs` (argument in alphabetical order, help, examples),
  the `CompleteRequest` struct, and an early branch in
  `src/native/capture_complete/engine.rs` next to the `links_only` branch.
- `scripts/dev/bench_capture`: make the `complete-slash` lane send `--goto tasks` when
  the binary supports it and fall back to the sigil probe for older binaries. Keep the
  lane id so old reports still compare. Update `docs/develop/capture-performance.md`.
- `docs/capture.md` (`capture-complete` section) and generated CLI reference
  (`just docs-gen`).

**Tests** in `tests/cli/capture/task_goto.rs` and `note_goto.rs`: rows from `--goto`
equal the sigil rows for the same query (empty, one word, closed, archived); a query
with spaces, slashes, and multibyte text; mid-query cursor; each usage error.

**Done when** `just check` and `just docs-check` pass and the bench lane shows no
regression above 20%.

---

## Phase `mac-ctrl-f` (bob-mac-capture)

Open the repository with `/sase_repo` and follow its `AGENTS.md`: `just portable-check`,
a scratch typecheck on the mac, `Scripts/macos-ci-check` before landing, and the
exact-SHA macOS run watched to green afterwards. Mark the commit as breaking with `!`.

**Client.** Give `BobProcessClient.captureComplete` a `goto` scope parameter that sends
`--goto`. When Bob rejects the option, throw `unsupportedOption("--goto")` and remember
it per Bob identity, as `--links-only` does. The picker then shows **Update bob to
search tasks** (or **notes**).

**Opening.** In `CaptureKeyCommandRouter`, exact Control-F maps to a new command:

| Context                                                                  | Ctrl-F                                                       |
| ------------------------------------------------------------------------ | ------------------------------------------------------------ |
| Editor, with or without a draft, completion list, or focused similar row | Close the list and open Go To · Tasks                        |
| Go To · Tasks or Go To · Notes                                           | Toggle to the other scope                                    |
| Auto-repeat in any of the above                                          | Consume                                                      |
| IME composition active                                                   | Leave to the input method                                    |
| Any other picker, card, or prompt                                        | Unchanged (native text-field behavior)                       |
| Go To dispatch or a capture submit in flight                             | Consume; a submit announces "Wait for the capture to finish" |

**Session.** Reuse `presentPicker` with sources `.taskGoto` and `.noteGoto`:

- `draftSnapshot` is the untouched draft, and `replacementRange` is an empty range at
  the caret used only as a session key. Paint no marker highlight for these sources.
- Render the warm pool at once (`completionSnapshotStore` for tasks,
  `noteGotoSnapshotStore` for notes) and revalidate with `--goto`. With no warm rows,
  show the existing quiet loading or unavailable card.
- Every Go To fetch, including closed, archive, and background prefetch, sends an empty
  query through `--goto`, never the draft. Validate context and descriptor kind; do not
  compare replacement ranges with the draft.
- A late analysis result for the draft must not close or replace an open Go To card.
  Check the record-completion path, which closes pickers today.

**Toggle.** Keep the card mounted, the panel height, and the filter text. Keep each
scope's Closed or Archive setting until the session ends. Announce the new scope with
its count, as the swap does today. Notes fetches must not write the Recent list.

**Leaving**

| Action                                                        | Result                                                                                                             |
| ------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| Return, Tab, click, Command-Return, Control-Return on a row   | Open in Obsidian. On success hide the panel and keep the draft, as Command-\ does. On failure keep the picker open |
| Any submit key with no selected row, and Control-Shift-Return | Consume. Never capture the draft                                                                                   |
| Escape or Control-[                                           | Clear a nonempty filter first; then close and restore the caret or selection                                       |
| Backspace on an empty filter                                  | Close, same as the second Escape                                                                                   |
| Control-C                                                     | Same as in the editor: stash a nonempty draft and close                                                            |

There is no reopen chip, because the draft holds no token to reopen.

**Remove** the slash-only machinery: the `/` branch at the top of `pickerCommand`,
`continueTaskGotoToNotes`, `peelNoteGotoToTasks`, `taskGotoContinuationKeys`,
`showNoteGotoUpgradeHint`, the target-draft fields of `GotoScopeSwapState`, the `/` and
`//` query slicing, and the `lastAnalysisNeedsTaskGoto` / `lastAnalysisNeedsNoteGoto`
flags. Narrow `draftIsReadOnlyGoto` to caret Go To so a real draft is always stashed on
Control-C and on quit. Ignore a `task_goto` or `note_goto` completion that arrives from
draft analysis (an older Bob). `/` typed in either filter is plain filter text.

**Presentation.** The scope capsule shows `⌃F` with the Tasks or Notes caption. The
footer shows `⌃F Notes` or `⌃F Tasks`. Update help and accessibility text that names `/`
or `//`.

**Docs:** `keyboard.md` (add a Ctrl-F row and rewrite the Go To Notes table; keep the
`going-to-a-task-from-any-app` anchor and make it Command-\ then Ctrl-F),
`go-to-notes.md`, `pickers.md`, `capture-panel.md`, `protocol.md`, `diagnostics.md`,
`install.md`, `copy-task-text.md`.

**Tests.** Port `CaptureTaskGotoPanelTests`, the three `CaptureNoteGoto*PanelTests`, and
`Scripts/generate-note-goto-fixtures.sh` to `--goto`, and teach
`Tests/Fixtures/fake-bob` the flag. Add router and hosted tests for:

- opening on an empty, a one-line, a multi-item, and a selected-text draft, with the
  draft byte-identical after Escape, after opening a task, and after a failed open;
- no `capture` process for every submit key, with and without a selected row;
- two toggles returning to Tasks with the filter and Closed setting kept;
- Control-C and quit stashing the real draft while Go To is open;
- an older Bob without `--goto` showing the update message.

**Done when** the exact-SHA macOS run is green, including the tests above.

---

## Phase `alias-flip` (bob-cli, then bob-mac-capture fixtures and docs)

Mark the bob-cli commit as breaking with `!`. Do not edit `Cargo.toml` versions or
`CHANGELOG.md` (`decisions:bob-cli-releases-ride-a-daily-train`).

**Remove the Go To grammar.** Delete `task_goto_query_token`, `note_goto_query_token`,
their completion fields, editor-parse items, strict-capture refusals
(`task_goto_picker_error`, `note_goto_picker_error`), the notebook guard that calls
them, and `Need::TaskGoto` / `Need::NoteGoto` with their uses in
`capture_task_wikilinks.rs`. `/query` and `//query` become ordinary capture text
everywhere, as grammar 42 had them. Keep `EditorMode::TaskGoto` for `@route^id`, and
keep both completion contexts for `--goto`. Remove the bench script's sigil fallback
only if no recorded baseline needs it. Set `GRAMMAR_REVISION` to 55 with a history
comment, and update the pinned tests and fixtures.

**Aliases** in `src/native/capture_language/rewrite.rs`:

- `/` at an empty item start types `#` through `expand_item_start_hash_alias`, under the
  same position rules `\` has today (end of line, or a space or tab next). Everywhere
  else `/` keeps `expand_hash_alias`. Literal cases stay literal: glued to a word,
  doubled, `@album/`, `=/`, wikilink paths, and record note text.
- `\` drops the line-start guard in `expand_directive_alias` and types `%` wherever a
  bare `%` opens the directive menu, including an empty continuation line. `\#fix` and
  other glued escapes stay literal, and a second `\` still leaves one literal `\`.
- Lesson ids: keep `hash_item_start`, now with key `/`. `\` reports `directive_menu` at
  every position, with the phrase "at an item start" there. In `alias_tip.rs`, `#`
  proposes only `/`, and `%` proposes only `\`.

> [!decision] backslash_start = hash Skip the `\` bullet above. `\` keeps typing `#` at
> an empty item start, and the `#` tip there offers `/` first, then `\`.

**bob-mac-capture follow-up.** The app already takes the restored key from Bob's reply,
so Space, Escape, and Control-[ on an empty type menu should restore `/` with no logic
change. Regenerate the alias fixtures from the new bob, update `CaptureHashAliasTests`
and `CaptureHashAliasDoubleTapTests` for both keys at an item start (including fast `//`
leaving one `/`), and update `keyboard.md`, `capture-panel.md`, and `typing-tips.md`.
The same landing and exact-SHA CI rules apply.

**bob-cli docs:** `docs/capture.md` (grammar table rows, the Go To Tasks and Go To Notes
sections, the sigil alias section, the grammar number; keep the published anchors),
`docs/agents.md`, `docs/task-instants.md`, `docs/reference/compatibility.md`, and the
`capture-parse`, `capture-complete`, and `capture-rewrite` help text.

**Memory.** Use `/sase_memory_write`, change only what an accepted decision covers, then
run `sase memory init`. `memory_glossary` covers the first three:

- `glossary:capture-alias`: the `/` and `\` bullets, the Go To sentence, and the escape
  paragraph.
- `glossary:capture-panel`: Go To opens with Ctrl-F over the retained draft.
- `glossary:capture`: drop `/fix` and `//cash` from the refused examples.
- `memory_goto_decision`, only if accepted: a new `decisions` strand saying Go To is an
  app chord served by `--goto`, never a draft token, and that a Go To session never
  edits or submits the draft.

**Tests**

- Rewrite: `/` and `\` at an empty first item, a later item, with trailing title text
  after a space, on a continuation line, in a bullet, in a template draft, doubled, and
  glued.
- Parse, complete, and strict capture: `/fix`, `//cash`, and `/usr/bin is full` are
  plain text; `@route^id` is unchanged.
- Tips: typed `#` and `%` at an item start teach `/` and `\`.

**Done when** `just check` and `just docs-check` pass in bob-cli and the exact-SHA macOS
run is green.

---

## Risks

- **Capturing the hidden draft by accident.** Go To can now cover a real draft, and
  today Return with no matching row submits. The consume rule and its tests cover this.
- **Ctrl-F no longer moves the caret right in the editor.** The arrow keys still do, and
  Ctrl-L still moves by word.
- **Mixed versions.** Bob and the app install separately. New app with old Bob: Ctrl-F
  shows the update message and `/` opens nothing. Old app with new Bob: `/` types `#`
  and Go To is missing until the app updates. Install Bob first, then the app.
- **Pasted `/query` text** is now captured as written instead of refused.

## Out of scope

Ctrl-F in Bob Refs, in Obsidian, and in the other capture pickers.

## Landing

The land agent checks the behavior table at the top against both landed repositories,
then records the sponsoring bead's return **before** closing this epic:

```bash
sase bead return bob-cli-12c -o done -s '<one line>' -v '<how Bryan checks it>' -e <commit SHA>
```

Bryan's check, after installing both: type a half-finished capture, press Ctrl-F,
search, press Ctrl-F twice, open a task, and reopen the panel to find the draft intact.
Then on an empty draft, `/` opens the type menu and `\` opens the directive menu.
