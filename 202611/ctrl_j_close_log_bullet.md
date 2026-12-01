---
tier: epic
title: Ctrl+J moves a close line's inline Work Log entry onto its own bullet
goal: 'In Bob Mac Capture, Ctrl+J at the end of an `x` / `x=` close line that holds
  one inline Work Log entry moves that entry onto its own `- ` bullet and opens a
  fresh `- ` row, so `x=build3 2 athena agent` becomes `x=build3` / `- 2 athena agent`
  / `- ` and the draft stays valid. bob computes the edit; the app only applies it.

  '
decisions:
  dangling_entry:
    ask: Should Ctrl+J also move a half-typed entry (`x 2`, `x *`) onto its own bullet,
      caret after the number or star?
    default: true
    why: Same gesture and intent; avoids the mixing error a plain `- ` row would cause
    answer: true
phases:
- id: bob_newline_edits
  title: bob capture-parse reports close-line newline edits
  depends_on: []
  size: medium
  description: 'bob_newline_edits: add the additive top-level `newline_edits` array
    to `capture-parse` JSON. Each entry moves a lone inline Work Log entry on a close
    or past line onto its own bullet. bob verifies every edit by re-parsing the edited
    draft. Includes tests, help text, and docs.'
- id: mac_ctrl_j
  title: Mac Capture applies newline edits on Ctrl+J
  depends_on:
  - bob_newline_edits
  size: medium
  description: 'mac_ctrl_j: decode `newline_edits` tolerantly, resolve the edit for
    a collapsed caret against a fresh parse, and apply it as one native Ctrl+J text
    edit. Otherwise Ctrl+J keeps its current behavior. Includes Swift tests, keyboard
    docs, and macOS CI.'
proposed_by: bbugyi200.apollo.gp.f0.f0
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-11-30 17:12:40
status: done
bead_id: bob-cli-sg
---

- **PROMPT:** [prompts/202611/ctrl_j_close_log_bullet.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202611/ctrl_j_close_log_bullet.md)
- **BEAD:** [bob-cli-sg](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-sg/README.md)

# Plan: Ctrl+J moves a close line's inline Work Log entry onto its own bullet

## Goal

A close line may carry one inline Work Log entry (`x 2 athena agent`,
`x=build3 2 athena agent`, `x * wired`). Several entries need child bullets, and an
inline entry plus any child bullet is an error. Today, pressing Ctrl+J at the end of
such a line in the capture panel inserts a plain `\n- ` row:

```text
x=build3 2 athena agent
- |
```

As soon as anything is typed on that row, bob refuses the draft with the mixing error
(``an inline Work Log entry can't be combined with Work Log bullets; for several entries, put this one on its own bullet too: `- 2 athena agent` ``).

After this epic, the same Ctrl+J performs the move the error asks for:

```text
x=build3
- 2 athena agent
- |
```

(`|` is the caret.) The result is valid and means exactly what the one-line form meant.
The user can then type a second entry on the fresh row.

## Governing decisions

- `decisions:mac-capture-is-a-thin-client`: bob is the only grammar implementation.
  Which lines qualify, where the entry starts and ends, how a trailing session chain
  (`x wired it =`) is reordered, and whether the bullet form means the same thing are
  all grammar questions, so **bob computes the whole edit** and reports it in
  `capture-parse` JSON. The app only checks that the caret sits in bob's caret window,
  then applies bob's replacement. New behavior lands in bob-cli and `docs/capture.md`
  first (phase `bob_newline_edits`), and the app then decodes and applies it (phase
  `mac_ctrl_j`). The JSON grows additively, so an older bob omits the field and Ctrl+J
  keeps today's behavior.
- `decisions:bob-cli-releases-ride-a-daily-train`: the change adds a JSON field and
  leaves the grammar alone (the same drafts parse and execute exactly as before), so
  bob-cli commits as `feat(capture): …` with no `!` and **no grammar revision bump**.
  The language admits nothing new; only an editor hint is added. Never edit `Cargo.toml`
  versions or `CHANGELOG.md`.

## Current behavior (verified)

These were checked with the installed `bob` (grammar 39) and the current source. Grammar
40, on master, adds the inline star `x * <text>`.

- `capture-parse 'x=build3 2 athena agent'` reports mode `pomodoro_past`,
  `pomodoro_past.close.log = [{"index":2,"text":"athena agent"}]`, and spans
  `pomodoro_close_log_index` (9..10) and `pomodoro_close_log_summary` (11..23). It
  reports no entry range object, and a summary span is omitted for text containing `[[`,
  so spans are not a reliable entry range.
- `x=build3 2 athena agent` plus `\n- ` parses clean: a marker-only row is a harmless
  placeholder. Typing `- more` there gives the mixing error above.
- The bullet forms parse to the same close:
  - `x=build3\n- 2 athena agent\n- ` gives the same log, with no needs or diagnostics.
  - `x =\n- wired it\n- ` gives the same two chain items, with the entry on the `x`
    item.
  - `x=build3 x=fix2\n- 2 foo\n- ` attaches the entry to the second past item, like the
    inline form.
- An unnumbered inline entry reports a lexical index (`x wired it` → `"index":1`). Its
  bullet form is positional and has no index (`x\n- wired it` → `{"text":"wired it"}`).
  `docs/capture.md` ("One entry on the close line" and "Several entries on bullets")
  already promises they execute alike: a single unnumbered bullet logs to the first
  worked task, matching the inline default.
- Inline and bullet forms are **not** always equivalent. In `x foo = x`, the entry `foo`
  belongs to the first `x`, but `x = x\n- foo` attaches the bullet to the _last_ `x`.
  Any edit bob offers must be verified, not assumed.
- A dangling inline number or star (`x 2`, `x *`) reports mode `incomplete` needing
  `pomodoro_close_log_text`, and so does `x\n- 2 ` (and `x\n- * ` on grammar 40).
- Mac Capture's Ctrl+J (`CaptureKeyCommandRouter` → `.insertBulletNewline` →
  `CapturePanelController.insertBulletNewlineInEditableTextView`) tries, in order:
  1. a plain `\n` in Bob-parsed templates;
  2. the Bob-authorized drawer-title edit (`model.drawerTitleNewlineEdit`);
  3. the local `CaptureBulletNewlineEditResolver` (`\n<indent>- `, plus prefix and
     placeholder handling).

  Parse-gated newline behavior already exists. `listHeaderNewlineInsertion` and
  `drawerTitleNewlineEdit` act only when `lastAppliedParseDraft == plainDraft`, that is,
  when bob's (50 ms debounced) parse is for the exact current draft.

## Contract: `newline_edits`

`capture-parse` JSON gains an additive top-level array, omitted when empty (so every
other draft's JSON stays byte-identical):

```json
"newline_edits": [
  {
    "rule": "close_log_entry_bullet",
    "caret_min": 23,
    "caret_max": 23,
    "range": {"start": 8, "end": 23},
    "replacement": "\n- 2 athena agent\n- ",
    "cursor": 28
  }
]
```

- Meaning: "If an editor's start-the-next-bullet key (Mac Capture's Ctrl+J) is pressed
  with a collapsed caret at any UTF-8 offset from `caret_min` through `caret_max`
  (**inclusive at both ends**), replace the half-open UTF-8 byte `range` with
  `replacement` and put the caret at `cursor`. `cursor` is a UTF-8 offset into the
  edited draft."
- `caret_min` is the end of the close line's last non-whitespace byte. `caret_max` is
  the end of the line's content, before its terminator. So the caret must end the line,
  with only spaces or tabs after it.
- `range` runs from the end of the owning close or past token (`x`, `2x!`, `x2,3`,
  `x=build3`) to the end of the line's content.
- `replacement` is `<trail><EOL>- <entry><EOL>- `, where:
  - `<entry>` is the entry's verbatim source text, from its index token, `*`, or first
    text token through its last text token (`2 athena agent`, `* wired`, `wired it`);
  - `<trail>` is the verbatim source between the entry's end and the line end, with
    trailing whitespace trimmed. This is the session chain that must stay on the head
    line (` =`, ` =bugs`), and it is empty when there is no chain;
  - `<EOL>` is `\r\n` when the draft contains `\r\n`, otherwise `\r` when it contains
    `\r`, otherwise `\n`. This mirrors Mac Capture's `preferredCaptureLineTerminator`.
- `rule` names the edit family. It is the only rule for now.
- Worked examples (caret at line end):

  | Draft                       | Result                                 |
  | --------------------------- | -------------------------------------- |
  | `x=build3 2 athena agent`   | `x=build3` / `- 2 athena agent` / `- ` |
  | `x wired it`                | `x` / `- wired it` / `- `              |
  | `x! * wrapped up`           | `x!` / `- * wrapped up` / `- `         |
  | `x wired it =`              | `x =` / `- wired it` / `- `            |
  | `-2 x wired it`             | `-2 x` / `- wired it` / `- `           |
  | `x=build3 x=fix2 2 foo`     | `x=build3 x=fix2` / `- 2 foo` / `- `   |
  | `x foo␠␠` (trailing spaces) | `x` / `- foo` / `- ` (window 5..7)     |

> [!decision] dangling_entry A dangling entry (`x 2`, `x *`, `x=build3 2`) also gets an
> edit with `replacement = <trail><EOL>- <token> ` (the index or `*`, then one space,
> and **no** extra placeholder row), and `cursor` at its end. So `x 2` becomes `x` /
> `- 2 |`, ready for the text. The edited draft stays `incomplete` needing
> `pomodoro_close_log_text`, exactly like the original.

> [!decision] dangling_entry = no Dangling entries get no edit. Ctrl+J after `x 2` keeps
> inserting a plain `\n- ` row.

## Phase `bob_newline_edits`: bob capture-parse reports close-line newline edits

Repository: bob-cli (this project's primary repo).

### Eligibility (bob decides)

bob emits one edit per capture item that meets all of these:

1. Its mode is `pomodoro_close` from a whole-item `x` close (sized, listed, wildcard, or
   chain member), or `pomodoro_past` from an `x=` token. Link-form `=x` closes never
   take inline entries and never qualify.
2. Its parent line holds a cleanly lexed inline entry, meaning
   `lex_close_inline_entry_with_all` returned `CloseInlineLex::Entry` (or `Dangling`,
   per the `dangling_entry` decision). Entries that lex to an error never qualify.
3. The item spans only its parent's physical line (`line_start == line_end`): no child
   bullets, **including** marker-only placeholder rows, so the edit never stacks a
   second placeholder.
4. The draft is not a template draft. `CaptureParseResult::new_template` never emits the
   field.
5. **Verification:** bob builds the edited draft, parses it with the same lexical editor
   parse and options (`capture_language::parse_for_editor_with`), and emits the edit
   only when all of these hold:
   - the edited parse has the same number of items with the same modes, in order;
   - the owning item (same index) has no error-severity diagnostics, and its `needs`
     equal the original item's;
   - its close selection is equal: `raw`, `size`, `in_progress`, `park`, `park_all`,
     `complete`, `complete_all`, and `drop`. For past items, the whole past spec is
     equal apart from `close.log`;
   - for a complete entry, its `log` holds exactly one entry with equal `text`,
     `details`, and `all`, and an equal `index` whenever the original typed one. An
     unnumbered inline entry becomes a positional bullet whose `index` is omitted; the
     docs already define that as equivalent;
   - for a dangling entry, its `log` is empty, as in the original.

   This rejects `x foo = x` (the bullet would land on the last `x`), lines with two
   inline entries, and any future grammar drift, without listing cases by hand.

### Implementation

- Add a pure builder, for example `src/native/capture_language/newline_edits.rs`,
  exposing roughly
  `newline_edits(input, &EditorParse, &EditorParseOptions) -> Vec<NewlineEdit>`.
- The builder needs each qualifying item's _entry site_: the owning token's end byte,
  the entry's start and end bytes, and whether it is dangling. The editor already lexes
  this in the `Entry` / `Dangling` arms of `parse_editor_close_item` and
  `parse_editor_past_item` (`src/native/capture_language/editor_pomodoro.rs`), and
  `cursor_in_close_log_text` re-derives the same tail for the cursor check.
  - Expose the site through one shared helper instead of a third copy of the
    token-and-selection logic.
  - Avoid widening `EditorItemParse` (about 37 struct literals). A helper that re-lexes
    from the item's token start and its close spec, as `cursor_in_close_log_text` does,
    is fine, and so is a crate-internal side channel if that proves simpler.
  - `cursor_in_close_log_text` should use the helper where it can, without changing its
    behavior.
- Wire the builder into `CaptureParseResult::new` (`src/native/capture_parse.rs`) as a
  `#[serde(skip_serializing_if = "Vec::is_empty")] newline_edits` field. Use plain
  `start` / `end` objects for `range`, like the existing `SourceRange`.
- Human output (`-f human`) is unchanged, and `bob capture` execution is unchanged.
- The cost is one extra lexical editor parse per qualifying item, and only when an
  inline entry exists. Ordinary drafts pay nothing.

### Tests

Add unit tests for the builder and CLI tests in `tests/cli/capture/`, next to
`parse_pomodoro_close.rs` and `pomodoro_close_log.rs`.

- Exact edits (rule, window, range, replacement, cursor) for every row of the worked
  examples table, plus `x 1 3 bugs fixed`, `2x wired`, `x2,3 3 fixed the flaky test`,
  `x=read2 * paired with Ana`, and a bulk draft whose close item is the second item.
  Offsets must be absolute.
- For every offered edit, apply it and assert bob's parse of the result. Also add one
  `bob capture --dry-run` comparison on the existing close-log fixture vault: the
  one-line draft and its edited form produce identical JSON writes.
- No edit for:
  - `x foo = x`, and `x foo = x bar`;
  - `x foo\n- bar`, and `x foo\n- ` (placeholder child);
  - `x2 3 foo` (invalid index), `x - foo` (stray marker), and `x 2 foo [[a#^b]]` (block
    link);
  - `x`, `x=build3`, `@r:id=x1`, `Buy milk`, and `Buy milk *` (Blocks partial);
  - a template draft.
- `dangling_entry`:
  - yes: `x 2` → `x\n- 2 ` (cursor 6), `x *` → `x\n- * `, and `x=build3 2`;
  - no: none of these emit an edit.
- Update exact-JSON expectations that now gain `newline_edits`. Inline-entry close
  fixtures in `parse_pomodoro_close.rs` and any docs JSON examples will.

### Docs and help

- `docs/capture.md`:
  - In "One entry on the close line", add one sentence: an editor can move the entry
    onto its own bullet, because `capture-parse` reports a `newline_edits` entry for the
    line, and Bob Mac Capture applies it on Ctrl+J.
  - In `## bob capture-parse`, add a paragraph that states the contract above: fields,
    inclusive caret window, eligibility, the re-parse guarantee, the omission rules, and
    that the grammar revision is unchanged.
- `docs/reference/json-outputs.md`: add `newline_edits` to the `bob capture-parse` row's
  list of additive fields.
- `capture-parse` long help (`build_cli` in `src/native/capture_parse.rs`): add one
  sentence after the inline-entry sentences. Then run `just docs-gen` so
  `docs/reference/cli/capture-parse.md` matches. `cargo test --test cli docs_reference`
  guards it.

### Verification

Run these and report the results:

- `cargo check`
- `just fmt`
- `just lint`
- `cargo test --lib capture_language`
- `cargo test --test cli capture`
- `cargo test --test cli docs_reference`
- `just docs-check`

Also run the manual
`cargo run -q -- capture-parse -f json -- 'x=build3 2 athena agent' | jq .newline_edits`.
Run full `just test` only if time allows, and say so either way. Commit as
`feat(capture): report newline edits that move an inline Work Log entry onto its own bullet`.

## Phase `mac_ctrl_j`: Mac Capture applies newline edits on Ctrl+J

Repository: the linked `bob-mac-capture` repo. Open it with `/sase_repo` and read its
`AGENTS.md` first. Swift must compile, and macOS CI is the gate. This phase depends on
`bob_newline_edits` for its JSON shape.

### Decode (`Sources/CaptureCore/CaptureModels.swift`)

- Add `CaptureNewlineEdit` (`rule`, `caretMin`, `caretMax`, `range: CaptureRange`,
  `replacement`, `cursor`).
- Add `CaptureParseResponse.newlineEdits: [CaptureNewlineEdit]`, decoded leniently:
  - a missing key (an older bob) gives `[]`;
  - a malformed element is dropped without failing the response.
- Update the memberwise `init` with a defaulted parameter, and update `CodingKeys`.

### Resolve (pure, in CaptureCore)

Add a small helper next to `CaptureListHeaderNewline` in `CaptureList.swift`, or in a
new `CaptureNewlineEdits.swift`. Given a parse, the draft, and a collapsed caret's UTF-8
offset, it returns the native edit (UTF-16 replacement `NSRange`, text, and resulting
UTF-16 caret) or `nil`.

- Return `nil` unless `parse.input == draft`.
- Pick the first entry whose inclusive window contains the caret.
- Convert offsets with the existing helpers in `CaptureTextRanges.swift`
  (`utf16Range(in:start:end:)`, `stringRange`, and so on). Map `cursor` into the edited
  draft.
- Return `nil` if any range is out of bounds or splits a character. Never adjust bob's
  replacement locally.

### Apply (`CapturePanelModel` + `CapturePanelController`)

- Add a model method, for example `inlineLogNewlineEdit(in:caretUTF8:)`, gated like
  `listHeaderNewlineInsertion`: `picker == nil`, `latestParse` present,
  `lastAppliedParseDraft == plainDraft`, and `plainDraft == text`.
- In `insertBulletNewlineInEditableTextView`, add the new branch **after** the template
  and drawer-title branches and **before** `CaptureBulletNewlineEditResolver.resolve`.
  It runs only when the selection is collapsed and there is no marked text. It then:
  1. dismisses completion;
  2. calls `breakUndoCoalescing()`;
  3. calls `insertText(replacement, replacementRange:)`;
  4. calls `breakUndoCoalescing()` again;
  5. sets the selection to the resolved caret and calls `scrollRangeToVisible`.

  The result is one native undo step, and IME and accessibility stay AppKit-owned.

- A stale or absent parse, or a caret outside every window, falls through to today's
  Ctrl+J unchanged. This includes a Ctrl+J pressed before the debounced parse of the
  last keystroke lands, which matches the list-header and drawer-title precedents.
  Template drafts keep their plain newline. No other key (Return, Shift-Return,
  Option-Return) changes.

### Tests

- CaptureCoreTests cover:
  - decoding a real-shape payload;
  - an absent key (older bob);
  - a malformed element;
  - resolver hits at `caret_min`, `caret_max`, and in between;
  - misses before the window, with a mismatched `input`, and with out-of-range offsets;
  - multibyte text before the line (UTF-8 versus UTF-16 offsets);
  - a CRLF draft.
- Prefer a real-bob fixture. Model it on `Scripts/generate-list-fixtures.sh` (for
  example a `Scripts/generate-newline-edit-fixtures.sh`). Build `bob` from the bob-cli
  workspace that contains phase `bob_newline_edits` with a clean tree, and record the
  revision in the fixture README. Hand-written JSON is fine for the malformed-element
  and older-bob cases.
- BobMacCaptureTests, following the existing `insertBulletNewline…` tests near
  `testInsertBulletNewlineRemovesPopulatedDashPrefixAndDismissesCompletion`, cover:
  - the edit is applied for the user's example, with the resulting text and caret;
  - completion is dismissed;
  - a stale parse falls back to `\n- `;
  - template drafts still get `\n`;
  - the drawer-title edit still wins on a drawer title.

### Docs

- `docs/keyboard.md`:
  - In the Ctrl-J table row, add "at the end of a close line with one inline Work Log
    entry, move it onto its own `- ` row".
  - In "Editing the draft", add one sentence with the `x=build3 2 athena agent` example
    and the fresh-parse fallback.
- The page sits near the 6000-word reference cap, so keep the addition short. Trim
  redundant wording on the same page if `just docs-check` (run in this repo, and in
  bob-cli for the mounted site) reports the budget.
- Leave `docs/capture-panel.md` alone; it is already at its budget.

### Verification

Follow the repo's `AGENTS.md`:

- Run `just portable-check`. apollo has no `swift`, so run it on athena over the
  tailnet.
- Best effort: compile a scratch copy on the mac (rsync without `.build` / `.git`, then
  `bundle.sh` and `just typecheck-tests`), then delete it.
- Run `Scripts/macos-ci-check` before landing, through `/sase_monitor`, because it waits
  on macOS CI.
- Format only the lines you change (`.swift-format`).
- If the mac is offline, say in the final report that the macOS targets are unverified.

Commit as `feat(capture): move an inline Work Log entry onto its own bullet on Ctrl+J`.

## Out of scope

- Return, Shift-Return, and Option-Return keep their current behavior. Only the
  start-the-next-bullet key uses `newline_edits`.
- A caret anywhere other than the end of the close line (for example mid-entry) keeps
  today's Ctrl+J.
- Close lines that already have child bullets (the mixing error) get no repair edit.
- Lines with two closes or two inline entries get no edit (the re-parse check refuses
  them).
- Mac Capture does not hold the key for a fresh parse when Ctrl+J beats the debounced
  parse.
- Other clients (Obsidian plugins, zsh) may adopt `newline_edits` later.
- No grammar revision bump and no `bob capture` execution change.
- The misleading Mac pending row for a dangling `- *` / `x *` is tracked separately
  (bead `bob-cli-se`).
