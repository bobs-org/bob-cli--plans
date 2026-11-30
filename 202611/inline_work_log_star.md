---
tier: tale
size: medium
title: Inline `*` Work Log star entry on the close line
goal:
  Let a whole-item close (`x`, `Nx`, `x=`, or a chain's close) take its one inline Work
  Log entry as a star entry, `x * <text>`, that logs the same entry to every task the
  close works, exactly like `x` plus a lone `- * <text>` bullet.
decisions:
  inline_dot_alias:
    ask:
      Should typing `.` right after the close on its own line (`x .`) also become `*`?
    default: true
    why:
      The `.` alias exists so a star never needs Shift; the inline form would still need
      it.
    answer: true
  mac_star_pending_row:
    ask:
      How should Bob Mac Capture's misleading pending row for a dangling star (`x *`, `-
      *`) be handled?
    choices:
      bead: File a follow-up task bead; this plan changes no Swift
      fix: Fix it here with a small Swift change and tests, gated on the macOS CI run
    default: bead
    why: The bug predates this change (`- *` shows it), and Swift adds a macOS CI gate.
    answer: bead
  glossary_capture_alias:
    ask:
      Update the glossary `capture-alias` strand to list the inline `x .` → `x *` alias?
    memory:
      - glossary:capture-alias
    corrects:
      only where that sigil would act at the caret by opening its picker, filling a
      close slot, or starting a Work Log star bullet.
    default: true
    answer: true
proposed_by: bbugyi200.apollo.gp.f0
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-11-30 13:28:52
status: wip
---

# Inline `*` Work Log star entry on the close line

## Goal

Today a close line takes at most one inline Work Log entry, and that entry logs to one
task: `x wired the lexer` logs to the first worked task, and `x 2 athena agent` logs to
task 2. To log one entry to **every** worked task you need a child star bullet:

```text
x!
- * wrapped up the release
```

The user wants the star on the close line itself, when it is the close's only Work Log
entry:

```text
x! * wrapped up the release
x=read2 * paired with Ana
x * fixed CI =
```

`x * <text>` must execute byte for byte like `x` plus the single bullet `- * <text>`.
With only one entry, "every worked task no other entry logs to" is every worked task
`W`, so:

- plain `x` / sized `Nx`: every top-level worked Task Link of the running session;
- explicit lists (`x2,3`, `x1*2!3`): the lexical `W = sorted(<N> ∪ *<P> ∪ !<M>)`
  (`decisions:close-selections-list-explicitly`);
- wildcards (`x!`, `x*`, `x1*`): the staged lineup's top-level worked links;
- `x=` past tokens: the recorded session's worked links, as for `x=` star bullets today.

The inline star stays a single entry: an inline star plus any child bullet fails with
the existing mixing error, now suggesting `- * <text>`.

Governing decisions:

- `decisions:capture-star-blocks-existing-tasks`: a bare `*` opens the Blocks picker
  only as the last token after other text, with guards for list markers, park operators,
  and the like. This plan adds one guard: the `*` that heads a close's inline entry is
  the Work Log star, never a Blocks partial. A close can never own a relationship anyway
  (`dependency_unsupported_target`), so no valid capture loses meaning.
- `decisions:mac-capture-is-a-thin-client`: bob alone decides the grammar; Mac Capture
  needs no Swift change for the new form (see "Bob Mac Capture" below).
- `decisions:task-log-entries-are-stamped-at-write`: the expanded copies share the
  close's one stamp, exactly like star-bullet copies.
- `decisions:bob-cli-releases-ride-a-daily-train`: additive grammar (a refused form is
  now admitted, plus grammar revision 40), so commit as `feat(capture): …` with no `!`.
  Never edit `Cargo.toml` versions or `CHANGELOG.md`.

## Current behavior (verified with the installed bob 0.6.0)

- `bob capture-parse 'x * wired'` reports `invalid_pomodoro_close` at the `*`:
  ``drop the stray `*` before the Work Log entry: `x wired` ``. The same error fires for
  `x2 * wired`, `2x * wired`, `+2 x * wired`, `x * wired =`, `x= * wired`,
  `x=3 * wired`, `x=build=*3 * wired`, and `x=build x=fix * wired`. The rule is step 4
  ("A lone marker before the entry is stray") of `lex_close_inline_entry_with_all` in
  `src/native/capture_language/close_log.rs`.
- `bob capture-parse 'x *'` is worse. It reports the stray error **and**
  `dependency_unsupported_target`, plus `needs: ["blocked_task"]`, so Mac Capture opens
  the Blocks picker. The parent line's lone trailing `*` is claimed as a Blocks partial
  by `scan_item_dependencies` (`src/native/capture_language/dependencies.rs`). In
  execution, the same scan rejects `x *` with the incomplete-Blocks error before the
  close parser runs (`src/native/capture_language/item.rs`, the
  `item_dependencies.has_partial_tokens()` gate).
- `x* wired` (glued) is the park-all wildcard plus the inline entry `wired`, and must
  stay so. `x *2 foo` gets the no-spaces hint for `x*2`, and must stay so.
- Star bullets (`- * <text>`) already lex to
  `CloseLogEntryLex { all: true, index: None, index_range: Some(star) }`, convert to
  `CloseLogEntry { all: true, origin: StarBullet }`, and expand at execution in
  `resolve_close_log_entries` (`src/native/capture_pomodoro_close/selection.rs`).
  `capture-parse` keeps the entry unexpanded (`"all": true`, no `index`); the human
  `close` line already prints `* "text"` for any `all` entry (`format_pomodoro_close`),
  and `bob capture` JSON already reports each expanded copy with its `index` and
  `"all": true`.

## Design

### 1. Lexer: `CloseInlineLex` learns the star (`close_log.rs`)

Mirror the bullet representation so every caller can treat inline and bullet stars
alike:

- `CloseInlineLex::Entry` gains `all: bool`. A star entry is
  `Entry { index: None, index_range: Some(<the * token>), text, text_range: <text after *>, all: true }`.
- `CloseInlineLex::Dangling { index }` becomes `index: Option<u32>`; `None` is a
  dangling star head (`x *`), as in `CloseLogDanglingBullet`.

In `lex_close_inline_entry_with_all`, remove `*` from the step-4 stray set (`-`, `+`,
`--`, `++` stay stray) and add a star step right there, before the step-5 no-spaces hint
(otherwise `*` would be hinted as `x*`). Only the exact whitespace-separated token `*`
counts; `*2`, `*bold*`, and `**` keep their current paths. For a star head:

1. **No task to log to.** When `default_log_index_with_all(..)` is `None` and neither
   wildcard is set (for example `x0 * foo`, `x0~2 *`), fail with the existing
   `close_inline_no_default_error` over the whole entry. This runs before the dangling
   check, matching "loggability before dangling".
2. **Dangling.** A lone `*` returns `Dangling { index: None, index_range: <star> }`.
3. **Text.** Everything after the star is entry text, with no index parsing:
   `x * 2 bugs fixed` logs `2 bugs fixed`, like `- * 2 bugs fixed`. Apply step 9 (never
   ends with a Task Link) and step 10 (`check_inline_text`: fences, block links) to the
   text tokens.

Leave the rest of the step order alone: step 3's reorder error still fires for `x = *`
(and its suggested fix `x * =` is now a valid incomplete draft).

Update the module and function doc comments (the inline-entry rules and the stray list).

### 2. Model: an inline-star origin (`model.rs`, `close_log.rs`)

- Add `CloseLogOrigin::InlineStar { close_token: String }`, documented as "the close
  line's own `* <text>` entry; it logs to every worked task".
- `log_entry_from_inline` maps a star `Entry` to
  `CloseLogEntry { index: None, all: true, details: [], origin: InlineStar { close_token } }`
  and keeps today's mapping for everything else. Its `explicit` flag must keep meaning
  "typed a task number", so do not derive it from `index_range` for a star.
- Fix the `CloseLogEntry.all` doc comment ("Always matches `origin == StarBullet`") to
  name both star origins.

### 3. Editor and execution call sites

Each site that matches `CloseInlineLex` handles the star. The sites are
`editor_pomodoro.rs` (whole-item close, `x=` past, and both branches of
`cursor_in_close_log_text`) and `item.rs` (whole-item close and `x=` past):

- **Mixing with bullets.** A star `Entry` suggests `- * <text>`; a dangling star
  suggests `- *`. Check `all` before the existing unnumbered/numbered suggestion logic,
  which keys on `index_range.is_none()` and would otherwise produce `- 1 <text>`.
- **Spans.** A star `Entry` gets a `pomodoro_close_log_index` span over the `*`, as star
  bullets do, plus the usual `pomodoro_close_log_summary` span over the text (when it
  has no `[[`). A dangling star gets an `interactive_placeholder` span over the `*` and
  mode `incomplete` with need `pomodoro_close_log_text`, exactly like `x 2`.
- **Execution dangling error.** `bob capture 'x *'` fails with
  `` `x *` is incomplete: type the Work Log text after `*` `` (head is the typed close
  token plus ` *`, for example `` `x=3 *` ``). Add a builder beside
  `close_inline_dangling_error` in `markers.rs`; the plain-close `x2` spacing hint does
  not apply to a star.
- **`cursor_in_close_log_text`.** Starts at the star for both `Entry` and `Dangling`, so
  marker completion stays suppressed inside the entry, as for numbered entries.

### 4. The Blocks scan must not claim the inline star head

In `scan_item_dependencies` (`dependencies.rs`), which both the execution gate and the
editor's `attach_operator_dependency_rejection` use, skip a bare-`*` Blocks partial when
it is the first entry token of the parent line's inline close. Use the shared splitter
`split_inline_close_tokens` (`draft.rs`): when it returns a split and
`tokens[owner_index + 1]` is exactly `*`, that token is the Work Log star head. Only
that one position changes:

- `x *`, `x * =`, `= x *`, `x= *`: no `blocked_task` need, no dependency diagnostic. The
  close lexer's incomplete state wins in the editor, and its dangling error wins in
  execution.
- `X *`, `Buy milk *`, `x foo *`, and `x 2 *` keep today's behavior. The last two keep
  the trailing `*` as a Blocks partial after entry text, which is not this change.
- Complete `*note:id` modifiers on close lines (`x *job:cleanup`) keep their refusal.

As a result, `capture-complete` at the end of `x *` returns no Blocks candidates:
`completion_field_at_with` bails out through `cursor_in_close_log_text`.

### 5. Execution expansion and wording (`capture_pomodoro_close/selection.rs`)

`resolve_close_log_entries` already expands any `all` entry against `W`, so the inline
star needs no new expansion code. Add `InlineStar` arms wherever `CloseLogOrigin` is
matched, with entry-not-bullet wording. Suggested wording (keep the existing tails):

- `LogOutOfRange`, `LogDeferred`, `LogDropped`, `LogNested`: lead with
  ``the `*` Work Log entry on `<close_token>` logs to task <n>, but …``. For example:
  ``the `*` Work Log entry on `x2` logs to task 2, but task 2 `[[bob#^cap]]` is nested under another bullet, so the close can't write its Work Log; move it to the top level of CAPTURE``.
  In `validate_close_log_entries`, treat `InlineStar` like the bullet origins: no
  `worked` suggestion.
- `LogPositionalNone` speaks of "Work Log bullets". When the close's only entry is an
  inline star, say "its `*` Work Log entry" instead. Example:
  ``the running Pomodoro has no numbered Task Links to log the `*` Work Log entry on `x` to``,
  or
  ``…so its `*` Work Log entry has none to log to; list one in `<N>` or `!<M>` to log to it``.
  Add whatever small flag that needs.
- `LogStarCovered` cannot fire for a lone inline star; no change.

### 6. `.` → `*` on the close line

> [!decision] inline_dot_alias

Extend `expand_dot_work_log_star_alias` (`src/native/capture_language/rewrite.rs`) with
a parent-line branch next to the bullet branch. Keep the lane order in
`expand_sigil_alias`. Keep the lexical precheck that the byte at `cursor` is end of
text, `\n`, space, or tab. For the parent line (`line_index == 0`), also require that
the byte before the `.` is a space or tab. Without that, a glued `x=.` past segment or a
word could reach this branch; the past-segment lane runs first anyway.

The grammar proof is the same candidate swap and
`parse_for_editor_with(&candidate, &EditorParseOptions::routing_off())`. On the parent
line, fire only when one of these sits exactly at `(start, cursor)`:

- a `PomodoroCloseLogIndex` span (a complete inline star), or
- an `InteractivePlaceholder` span **whose owning item's `needs` contains
  `Need::PomodoroCloseLogText`**.

The need check is required: on an ordinary task line a swapped bare `*` is a Blocks
partial, which also reports a placeholder, and must never become a Work Log star.

Stamp it with the same `AliasId::WorkLogStar` (untipped; no `alias_tip.rs` change except
docs), using `.at("at a Work Log entry start")` for this branch. Results:

- Fires: `x .`, `x2 .`, `x! .`, `2x .`, `+2 x .`, `x . =` (caret after `.`), `= x .`,
  `x= .`, `x=read2=! .`, `x=build x=fix .`, and `x . wired` (caret after `.`, which
  proves through the complete-entry span).
- Literal: `x wired .`, `x 2 .`, `x0 .` (the star would error), `X .`, `Buy milk .`
  (still becomes `@` through its earlier lane), `x .gitignore` (caret after `.`, glued),
  `x=.` (past segment, unchanged), and link-form closes (`@r:id=x .`).

Mac Capture needs no Swift change. `CapturePanelModel.isMeaningChangingAlias` holds keys
for a `.` only when the byte before it is not a space or tab and the line starts with
`x=`, so a spaced `x .` never holds, and the fast `..` escape keeps typing one literal
`.`.

> [!decision] inline_dot_alias = no

Skip this section and all of its tests and docs; `x .` stays literal.

### 7. Grammar revision 40

Bump `GRAMMAR_REVISION` to 40 in `src/native/capture_language/mod.rs`, with a doc line:
"Revision 40 admits the inline Work Log star `x * <text>` (and the incomplete `x *`) on
close and past lines; previously a leading `*` was a stray-marker error and a lone
trailing one opened the Blocks picker." This follows the 38 and 39 precedent of bumping
when a refused form is admitted. Update every literal `39` pin. To find them, grep
`grammar` together with `39` under `src/`, `tests/`, and `docs/`; the last bump
(`5f053ae0`) shows the usual set.

## Implementation steps

### 1. bob-cli code

- `close_log.rs`, `model.rs`, `markers.rs`, `editor_pomodoro.rs`, `item.rs`,
  `dependencies.rs`, `capture_pomodoro_close/selection.rs`, and `mod.rs`, as designed
  above.
- `rewrite.rs`, if `inline_dot_alias` is on.

### 2. bob-cli tests

Follow the existing style in each file.

- **`close_log.rs` unit tests** (the `lex_inline` helper):
  - `x * wired the lexer` → star `Entry` with `index_range` over `*` and text
    `wired the lexer`.
  - `x2 * foo`, `x! * foo`, and `x * 2 bugs fixed` (text `2 bugs fixed`).
  - `x *` → `Dangling { index: None }`.
  - `x0 * foo` and `x0 *` → the no-default error.
  - `x * foo ^bob:ready` → the Task Link error; a fence after `*` → the fence error.
  - `x - foo` and `x + foo` still stray.
  - `x *2 foo` still gets the no-spaces hint.
- **Editor grammar tests** (`src/native/capture_language/tests/`, for example
  `bare_close.rs`, `chain.rs`, `past.rs`, `sized_close.rs`):
  - Spans, mode, `pomodoro_close.log` (`all: true`, no index), and needs for: `x * foo`,
    `x *`, `x * foo =`, `x * =`, `+2 x * foo`, `2x * foo`, `x2,3 * foo`, `x= * foo`,
    `x=3 * foo`, `x=build=!2 * foo`, and `x=build x=fix * foo` (the star on the second
    item).
  - `x *` has no `blocked_task` need and no `dependency_unsupported_target`.
  - Mixing: `x * foo` + `- bar` suggests `- * foo`; `x *` + `- bar` suggests `- *`.
  - Unchanged: `X *`, `x foo *`, `x* foo`.
  - Completion: a test that the end of `x *` yields no completion field.
- **Execution** (`capture_pomodoro_close/selection_tests.rs`):
  - An inline-star entry expands to every top-level worked link (plain `x`).
  - It expands to the lexical `W` (`x2,3`) and under a wildcard (`x!`).
  - Duplicate targets dedupe like star bullets.
  - The `InlineStar` wording for a nested explicit target.
  - The `LogPositionalNone` wording.
- **CLI** (`tests/cli/capture/pomodoro_close_log.rs`;
  `tests/cli/capture/parse_pomodoro_past.rs` for `x=`):
  - `bob capture 'x * wired the lexer'` on a fixture with two worked links writes the
    stamped entry under both and reports two `log` copies with `"all": true`.
  - `bob capture 'x *'` fails with the new dangling message and writes nothing.
  - `bob capture 'x * foo' + '- bar'` fails with the mixing error.
  - An `x=` recording with `* <text>` logs to its worked links.
  - `bob capture-parse -f json 'x * foo'` JSON shape and the human `close` line
    `x (* "foo")`.
- **Rewrite**, if `inline_dot_alias` is on:
  - In `src/native/capture_language/tests/rewrite.rs`, the firing and literal cases from
    design section 6, via `assert_alias_applied` (text, cursor, the one edit, summary
    `Typed * for .`, idempotence). Keep the existing bullet cases green.
  - In `tests/alias_tip.rs`, add the forward fixture `("x .", AliasId::WorkLogStar)` and
    assert that `tip_at_end("x *")` is `None`.
  - In `tests/cli/capture/rewrite.rs`, `bob capture-rewrite -c 3 -f json -- 'x .'`
    returns `x *` with alias `{id: "work_log_star", key: ".", sigil: "*"}`.
- **Grammar pins**: update every test that pins revision 39.

### 3. bob-cli docs and help

- `docs/capture.md`:
  - The `x[<N>]…` table row ("one Work Log entry may sit on the close line…"): say the
    one entry may be a star (`x * <text>` logs it to every worked task).
  - The examples table (near the `x 1` / `x` + `- *` rows): add `x * wired the lexer`
    (every worked task; same as `x` + `- * wired the lexer`), `x *` (incomplete, with
    the message and `pomodoro_close_log_text`), and the contrast `x* wired` (park all,
    log to the first worked task) versus `x * wired`.
  - **One entry on the close line**: add an example
    (`bob capture 'x! * wrapped up the release'`) and a paragraph covering the star
    rules from design sections 1 and 3:
    - a leading `*` token makes the entry a star;
    - text after it is literal, with no index parsing;
    - a lone `x *` is incomplete;
    - a close that works no task fails;
    - to log text starting with `*`, write `x 1 * foo` (or `x * * foo` for every task).
  - **Several entries on bullets**: in the star-bullet paragraph, add one sentence: the
    close line takes the same star when it is the only entry. In the mixing paragraph,
    note that a star suggests `- * <text>`.
  - **Recording a past Pomodoro** table: add a row such as `x=build * paired with Ana`.
  - The diagnostics list ("a bad inline entry (stray marker, …)"): the stray set no
    longer includes `*`.
  - The grammar-revision paragraph: grammar 40, prepended as the other revisions are.
  - **Sigil alias**, if `inline_dot_alias` is on: extend the Work Log star paragraph
    with the close-line position (`x .` → `x *`, `x= .` → `x= *`) and its literal cases.
- `docs/reference/compatibility.md`: the `grammar:` revision paragraph (40).
- Long help:
  - `src/native/capture_parse.rs`: `grammar: 40`; the inline-entry sentences gain the
    star and the dangling `x *`; drop `*` from the stray examples if any are listed.
  - `src/native/capture/cli.rs`: the `bob capture` close and Work Log help.
  - `src/native/capture_complete/cli.rs`: any grammar mention.
  - `src/native/capture_rewrite.rs`, if `inline_dot_alias` is on: extend the Work Log
    star sentence and add `bob capture-rewrite -c 3 -f json -- 'x .'` to the examples.
- Run `just docs-gen`, then `just docs-check`. `docs-gen` also refreshes
  `docs/reference/cli/*.md` and, after the memory step, `docs/reference/glossary.md`. If
  `docs-gen` refreshes unrelated generated pages, keep only this change's pages. A
  `docs-check` failure on the pre-existing `/idle-agenda/` generated link is tracked by
  task `bob-cli-sc`; report it rather than fixing it here.

### 4. Memory: `glossary:capture-alias`

> [!decision] glossary_capture_alias

Only when `inline_dot_alias` is on (otherwise the strand stays true; skip this step).
Use the `/sase_memory_write` skill and edit only the `glossary:capture-alias` strand:

- Widen the opening clause to "…filling a close slot, or starting a Work Log star bullet
  or inline star entry".
- Extend the Work Log bullet alias line: "`.` → `*` as the first token of a first-level
  Work Log bullet under `x` / `x=` (`x` then `- .` → `- *`), or right after the close on
  its own line (`x .` → `x *`), where bob reads a bare `*` as a Work Log star…".
- Leave the "Aliases that change meaning … hold later edits" list unchanged: this alias
  does not hold.

Then run `sase memory init` and `just docs-gen`. If the decision is `false`, skip this
step; file a `memory` task bead through `/sase_new_task` only if the decisions block
says no human reviewed the plan.

### 5. Bob Mac Capture (linked repo `bob-mac-capture`)

Open the repo with `/sase_repo` and read its `AGENTS.md`.

- **Docs, always:** in `docs/capture-panel.md`, extend the sentence "Text on the `x`
  line itself still takes an inline entry (`x wired the lexer` logs to task 1)" with the
  star form: `x * wired the lexer` logs it to every worked task.
- **Docs, if `inline_dot_alias` is on:**
  - `docs/keyboard.md`, the `.` row: add "or right after the close on its own line
    (`x .` → `x *`)" next to the `- .` → `- *` clause.
  - `docs/capture-panel.md`: extend the sentence "At a first-level Work Log bullet under
    `x`/`x=`, `.` becomes `*` without holding later edits…" the same way. The `..` row
    stays true.

> [!decision] mac_star_pending_row = bead

Make no Swift change. File one task bead with `/sase_new_task` (type `bug`, size
`small`) for Bob Mac Capture. The bug: `CapturePanelModel.closePendingTrim` treats any
dangling `*` placeholder as a close-list separator, so a dangling Work Log star (`x *`,
`x\n- *`, whose need is `pomodoro_close_log_text`) shows "Type a task number after _ —
Close is disabled". The fix is to distinguish a `needsLog` scope and show a Work Log
prompt (for example "Type the Work Log entry after _"), stripping the trailing space as
for a log index.

> [!decision] mac_star_pending_row = fix

Implement that fix in this plan:

- `closePendingTrim` reports whether the removed placeholder belongs to a
  `pomodoro_close_log_text` scope. A `*` there is a log star, not a list separator:
  strip trailing whitespace as for a log index.
- Add `CapturePomodoroClosePresentation.pendingLogStarText()` returning
  `Type the Work Log entry after *`, and use it at the pending-row call site in
  `CapturePanelModel`.
- Add tests in `Tests/CaptureCoreTests/CapturePomodoroClosePresentationTests.swift` and
  a model test for `x *` and `x\n- *` trims (fixture JSON from the new bob's
  `capture-parse`).
- Never land uncompiled Swift. Run `just portable-check`, then compile a scratch copy on
  the mac per `AGENTS.md` (`bundle.sh`, `just typecheck-tests`; best effort, and say so
  if the mac is offline). Run `Scripts/macos-ci-check` before landing.
- Update `docs/capture-previews.md`'s dangling-bullet sentence to describe the star row.

**Either branch:** run `just docs-check` in that repo, commit as `docs(capture): …` (or
`fix(capture): …` with Swift), and per its `AGENTS.md` watch the exact-SHA macOS run to
green with `/sase_monitor` after the push.

### 6. Validation (bob-cli)

- `just fmt`.
- `cargo test capture_language`, `cargo test capture_pomodoro_close`, and the touched
  CLI test files while iterating.
- `just lint`. Two `collapsible_if` findings in `src/native/env.rs` and
  `src/native/ob.rs` predate this change and are tracked by `bob-cli-sb`; if they still
  fail, report them and leave them alone.
- The full `just test`. It takes about 12 minutes, so stage it through `/sase_monitor`
  rather than waiting in the foreground.
- Manual checks with the built binary:
  - `bob capture-parse -f json -- 'x * wired'` shows `log: [{text, all: true}]` and
    spans `pomodoro_close`, `pomodoro_close_log_index` (2,3), and
    `pomodoro_close_log_summary`.
  - `bob capture-parse -f json -- 'x *'` shows mode `incomplete`, needs
    `["pomodoro_close_log_text"]`, and no diagnostics.
  - `bob capture-parse -f json -- 'x= * wired'` shows mode `pomodoro_past` with the star
    entry.
  - If the alias is on, `bob capture-rewrite -c 3 -f json -- 'x .'` returns `x *`.
- Commit as `feat(capture): take a Work Log star entry on the close line`. Do not touch
  versions or the changelog.

## Out of scope

- An inline star alongside other entries. Several entries still need child bullets, and
  the mixing error teaches `- * <text>`.
- Nested details under an inline entry (details still need bullets).
- `;` → `*` on the close line, and any typing tip for the star.
- Treating a trailing `*` after inline entry text (`x foo *`) as anything but today's
  Blocks partial.
