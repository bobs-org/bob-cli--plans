---
tier: tale
title: Expand `.` to `*` at the start of a Work Log bullet
goal:
  In capture-rewrite, a `.` typed as the first token of a first-level Work Log bullet
  under `x`/`x=` becomes `*` (a star bullet).
size: medium
decisions:
  glossary_capture_alias:
    ask:
      Update the glossary `capture-alias` strand to list the new `- .` → `- *` Work Log
      star alias?
    memory:
      - glossary:capture-alias
    default: true
    corrects:
      only where that sigil would act at the caret by opening its picker or filling a
      close slot
    answer: true
proposed_by: bbugyi200.apollo.gp
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-11-30 12:05:43
status: wip
---

# Expand `.` to `*` at the start of a Work Log bullet

## Goal

Bob vault task `^dot-to-star-bulk-work` ("Expand `.` to `*` for bulk work logs!", in
`bob.md`) asks for a new capture alias. Its screenshot shows Bob Mac Capture with the
draft

```text
x=read2=!
- .
```

The preview logs a literal `.` Work Log entry. Typing `*` takes Shift, so the user wants
the unshifted `.` to become `*` in the same way `.` already becomes `@`, `^`, `&`, and
`~` elsewhere.

When the caret ends a `.` that is the first body token of a **first-level Work Log
bullet**, and the close above takes Work Log bullets (`x` and `x=` today), the
editor-only rewrite turns `.` into `*`. That makes the bullet a **star bullet**, which
logs the entry to every worked task that no other entry in this close already logs to
(`docs/capture.md`, the "A star bullet `- * <text>` logs…" paragraph).

```text
x\n- .            →  x\n- *
x=read2=!\n- .    →  x=read2=!\n- *
```

This is a typing assist only. `bob capture`, `bob capture-parse`, paste, templates, and
piped stdin keep the literal `.`, just like every other sigil alias.

Governing decisions:

- `decisions:mac-capture-is-a-thin-client`: bob alone decides whether the alias fires.
  The Mac app applies bob's single edit unchanged and gets no Swift change (see "Mac
  Capture" below).
- `decisions:bob-cli-releases-ride-a-daily-train`: this is additive (one new rewrite
  position and one new `alias.id` value), so the commit is a plain `feat(capture): …`
  with no `!`. Do not edit `Cargo.toml` versions or `CHANGELOG.md`.

## Current behavior (verified with the installed bob)

- `bob capture-rewrite -c 5 -f json -- $'x\n- .'` returns `changed: false`. Every `.`
  lane in `expand_sigil_alias` (`src/native/capture_language/rewrite.rs`) skips
  bullet-body starts: `spaced_alias_position_ok` strips the bullet marker and then sees
  an empty prefix, and `item_start_alias_position_ok` requires line 0 of the item.
- `bob capture-parse` on the swapped `*` already reads a star head in every close form
  that takes bullets. Spans are draft-absolute:
  - `x\n- *` → `interactive_placeholder` at (4,5), needs `pomodoro_close_log_text`.
  - `x\n- * did it` → `pomodoro_close_log_index` at (4,5).
  - `x=read2=!\n- *` → `interactive_placeholder` at (12,13).
  - `x=meal=* @love:lunch\n- *` (the `x=` link-tail form) → `interactive_placeholder` on
    the star.
  - `x =\n- *` (the `x` of a chain line) → top-level `interactive_placeholder` at (6,7).
  - `@love:lunch=x\n- *` (link-form close) → an error, with no star span.
  - `Buy milk\n- *` → no span.

## Design

### bob-cli: new `.` lane in `expand_sigil_alias`

Add `expand_dot_work_log_star_alias(raw_text, start, cursor)` in
`src/native/capture_language/rewrite.rs`. In the `alias == "."` branch of
`expand_sigil_alias`, call it right after `expand_past_segment_alias` and before
`expand_dot_block_id_alias`. Both of those lanes belong to the close family, and a close
item never opens the project-note Move picker, so the order cannot change any existing
rewrite. Update the doc comment above `expand_sigil_alias`, which lists the lane order.

1. **Cheap lexical precheck, before any parse:**
   - The bytes from the physical line's start up to `start` must be optional blanks,
     then exactly one `-`, `*`, or `+` marker, then one or more spaces or tabs.
   - The byte at `cursor` must be end of text, `\n`, or a space or tab, so the swapped
     `*` would be its own whitespace-separated token.
   - The line must not be line 0 of its capture item (find it with
     `split_capture_draft`, the same way `item_start_alias_position_ok` does). A parent
     line `- .` is never a Work Log bullet.

   Anything else returns `None`.

2. **Grammar proof:**
   - Build `candidate` by replacing `start..cursor` with `*`.
   - Parse the whole candidate draft with the shared editor parser:
     `super::editor_parse::parse_for_editor_with(&candidate, &EditorParseOptions::routing_off())`,
     the same entry point `expand_drawer_marker` uses.
   - Fire only when `parsed.spans` holds a span exactly at `(start, cursor)` whose kind
     is `SpanKind::InteractivePlaceholder` (a dangling `- *` head) or
     `SpanKind::PomodoroCloseLogIndex` (a complete `- * text` entry). The draft-level
     parse is required: chain closes (`x =`) report their star span only at that level.
   - On a `*` byte at a first-level child-bullet start, those two kinds come only from
     the shared close-log lexer (`close_log::lex_close_log_bullets_with_all`). bob's
     grammar therefore decides every case, with no close-family list in the alias.
3. **Result:** call
   `finish_sigil_alias(raw_text, &candidate, start, cursor, AliasStamp::new(AliasId::WorkLogStar, ".", '*').at("at a Work Log bullet start"))`.
   The summary is `Typed * for .` and the caret stays just past `*`.

What follows from the proof (and needs tests, below):

- The alias fires under a whole-item `x` with any selection (`x`, `x2`, `x!1,2`, sized
  `2x`), under the `x` of a chain line (`x =`), and under `x=` past tokens in both the
  plain form and the link-tail form. It fires whether or not other bullets come first:
  numbered, unnumbered, or star, because star bullets never fix the list's numbering
  kind.
- It stays literal in these cases:
  - Two-space nested detail bullets.
  - Parent lines.
  - A `.` glued to following text.
  - Checkbox bullets.
  - Link-form closes (`@r:id=x`, `^r:id=x`), which reject children.
  - Ordinary task, project-note, notebook, and record items. A sealed project-note `- .`
    must still become `- ^`.
  - Starts (`=`).
  - Any draft whose close lexer already errors. A swapped `*` that would itself be an
    error (for example a complete `- * b` after `x2` + `- a`, which leaves "no task
    left") also stays literal. A dangling `- .` there still fires; the error then
    teaches once the text is typed. That matches "fire only where the bare sigil acts".
- The result is idempotent: feeding `x\n- *` back in gives `rule: None`. The drawer rule
  is unaffected, because it keys on a typed `*` and close items never admit a drawer;
  `x\n- *` already returns unchanged today.

### Alias id and typing tip

In `src/native/capture_language/alias_tip.rs`:

- Add `WorkLogStar => "work_log_star"` to `alias_ids!`, with the doc comment
  ``/// `.` -> `*` at a first-level Work Log bullet start.``
- Classify it **untipped** in `AliasId::tipped()`, with the comment "Deferred: a star
  bullet opens no list or picker to host the lesson (R7)". The Mac shows a tip only
  inside the list or picker that the sigil opened (`CaptureAliasLesson.host`), and a
  star head opens neither.
- Leave `CANDIDATES` unchanged. An untipped id can never prove a tip, so a typed `- *`
  keeps reporting `sigil_alias_tip: null`.

### Mac Capture: no Swift change

Bob Mac Capture already sends every typed `.` to `bob capture-rewrite --cursor`.
`applyNativeSingleEditRewrite` applies any `expand_sigil_alias` single edit as one undo
group whatever the id, and unknown ids are ignored for tips
(`CaptureAliasLesson.isKnown`). The new alias therefore works with today's app.

Do **not** add this position to `CapturePanelModel.isMeaningChangingAlias`:

- The type-ahead hold buffers _every_ edit key until bob answers
  (`CapturePanelController.holdOrFlushTypeAheadKey`). A held second `.` would replay
  after the `*` and give `- *.`, which breaks the documented fast `..` escape. Today
  that escape is armed here, because the byte before the `.` is a space.
- bob answers in about 5 ms, and a reply that arrives after the caret has moved is
  dropped. In the worst case the `.` stays visibly literal, so nothing is silently
  rewritten.

The only Mac Capture change is docs.

## Implementation steps

### 1. bob-cli code (`src/native/capture_language/`)

- `rewrite.rs`: add the lane, the precheck, and the proof as designed above. Update the
  `expand_sigil_alias` doc comment.
- `alias_tip.rs`: add the `WorkLogStar` id and classify it untipped.

### 2. bob-cli tests

- `src/native/capture_language/tests/rewrite.rs`, positive cases. Follow
  `rewrite_draft_expands_past_segment_dot_alias` and use `assert_alias_applied`. Check
  the text, the cursor, the one edit `(cursor-1, cursor, "*")`, the summary
  `Typed * for .`, and idempotence. Cases:
  - `"x\n- ."`
  - `"x2\n- ."`
  - `"x!1,2\n- 1 wired\n- ."`
  - `"x\n- a\n- ."`
  - `"x=read2=!\n- ."`
  - `"x=meal=* @love:lunch\n- ."`
  - `"x =\n- ."`
  - `"x\n* ."`
  - `"x\n+ ."`
  - a mid-draft case with the caret not at the end: `"x\n- .\n- b"` with the cursor
    after the `.`
- Same file, literal cases (`rule == None`, or at least not `WorkLogStar`):
  - `"x\n- 1 a\n  - ."` (nested detail)
  - `"x\n- .gitignore"` with the cursor after the `.` (glued)
  - `"x\n- [ ] ."`
  - `"@love:lunch=x\n- ."`
  - `"Buy milk\n- ."`
  - `"=\n- ."` (a start, not a close)
  - `"x\n\n- ."` (a blank-line-separated item, so `- .` is its own parent line)
  - `"- ."` (parent line)
  - `"x\n- a ."` (a mid-body `.`, which is not a bullet start)
  - `"x2\n- a\n- . b"` with the cursor after the `.` (a complete star there errors)
- Keep the existing Move-bullet case firing as `MoveBulletCaret`:
  `"@cash^goog-exit@\n- ."`.
- `src/native/capture_language/tests/alias_tip.rs`:
  - Add the forward fixture `("x\n- .", AliasId::WorkLogStar)` to `FORWARD_FIXTURES`.
  - Leave the tipped set in `the_tipped_classification_matches_the_v1_lessons`
    unchanged.
  - Add a negative tip row: `tip_at_end("x\n- *")` is `None`.
- CLI coverage in `tests/cli/capture/pomodoro_close_log.rs` or
  `tests/cli/capture/rewrite.rs`, whichever already holds rewrite JSON helpers:
  - `bob capture-rewrite -c 5 -f json` on `x\n- .` returns `text` `"x\n- *"`, `rule`
    `"expand_sigil_alias"`, and `alias` `{id: "work_log_star", key: ".", sigil: "*"}`.
  - `x\n- *` returns `changed: false` and `sigil_alias_tip: null`.
  - `bob capture-parse` on `x\n- .` still reports the literal `.` entry, which shows the
    alias is editor-only.

### 3. bob-cli docs and help

- `src/native/capture_rewrite.rs` long help, "Sigil alias" paragraph:
  - Add one sentence near the `x`/`s` close-outcome sentence: typing `.` as the first
    token of a first-level Work Log bullet under a close that takes Work Log bullets
    (`x`, `x=`) becomes `*`, a star bullet, wherever bob's parser reads a bare `*` there
    as a star head (`x\n- .` → `x\n- *`). It stays literal on nested details, glued
    text, checkbox bullets, and link-form closes.
  - Narrow the existing claim "It stays literal at a later line of the same item, at a
    bullet-body or checkbox start…" so it no longer contradicts the new sentence, and so
    the sealed project-note `- .` Move rule stays accurate.
  - Add `printf 'x\n- .' | bob capture-rewrite -c 5 -f json` to `.after_help` examples.
  - Keep any `capture_rewrite.rs` help or JSON-shape unit tests green.
- `docs/capture.md`:
  - **Sigil alias** section (around the `x`/`s` close-outcome paragraph): add the same
    rule with examples (`x\n- .` → `x\n- *`; `x=read2=!\n- .` → `x=read2=!\n- *`), the
    literal positions, and the escape. To log text that starts with `.`, use Undo or Mac
    Capture's fast `..`. Fix the matching "stays literal … at a bullet-body or checkbox
    start" sentence there.
  - **Work Log bullets**, the star-bullet paragraph ("A star bullet `- * <text>`
    logs…"): add one sentence saying that in Mac Capture, typing `.` at a first-level
    bullet start types the `*` (see Sigil alias).
- Run `just docs-gen`. It regenerates `docs/reference/cli/capture-rewrite.md` from clap
  help and, after step 4, `docs/reference/glossary.md` from the glossary web. Then run
  `just docs-check`.

### 4. Memory: glossary `capture-alias` strand

> [!decision] glossary_capture_alias

Use the `/sase_memory_write` skill. Edit the `glossary:capture-alias` strand:

- Widen the opening "only where that sigil would act at the caret by opening its picker
  or filling a close slot" so a Work Log star head counts. For example: "…opening its
  picker, filling a close slot, or starting a Work Log star bullet".
- Add one alias bullet: "`.` → `*` as the first token of a first-level Work Log bullet
  under `x` / `x=` (`x` then `- .` → `- *`), where bob reads a bare `*` as a star
  bullet; nested details, glued text, and link-form closes stay literal."
- In the "Aliases that change meaning … hold later edits" sentence, keep the enumerated
  list exact. This alias does not hold (that keeps the fast `..` escape), so do not add
  it to that list.

Then run `sase memory init` and `just docs-gen`, so `docs/reference/glossary.md` picks
up the strand.

If the decision is `false`: skip this step, and file a `memory` task bead through
`/sase_new_task` with the proposed strand change, only if the plan's decisions block
says no human reviewed it.

### 5. Bob Mac Capture docs (linked repo `bob-mac-capture`)

Open the repo with the `/sase_repo` skill and read its `AGENTS.md`. Docs only; no Swift.

- `docs/keyboard.md`, the `.` row: add "On a first-level Work Log bullet under `x`/`x=`,
  `- .` → `- *` (star bullet: logs to every remaining worked task)." The `..` row stays
  true, so do not change it.
- `docs/capture-panel.md`, the alias paragraph: the sentence "Spaced `-`/`.` stays
  literal; in past `x=` tokens, both map to `~`" becomes false. Add the exception: a `.`
  starting a first-level Work Log bullet under `x`/`x=` becomes `*`. Also state that
  this alias does not hold later edits, so fast `..` still types one literal `.`. The
  "These aliases hold later edits…" sentence must still describe only `-`, the glued
  `x=` `.`, and `x`/`s`.
- Run `just docs-check` in that repo. Commit as `docs(capture): …`, and follow its
  AGENTS.md after-push rule: watch the exact-SHA macOS run to green with
  `/sase_monitor`.

### 6. Validation (bob-cli)

- `just fmt`, `just lint`, `just test`; if time is tight, at least
  `cargo test capture_language` plus the touched CLI test file, then the full
  `just test`.
- Manual check with the built binary. Each command must print `changed: true`, the
  expected text, and the `work_log_star` alias:
  - `target/debug/bob capture-rewrite -c 5 -f json -- $'x\n- .'`
  - `target/debug/bob capture-rewrite -c 13 -f json -- $'x=read2=!\n- .'`
- Commit as `feat(capture): type * from a dot at a Work Log bullet start`. Do not touch
  the version or the changelog.

## Out of scope

- `;` → `*` at the same position. The user asked only for `.`, and `;` is already the
  Blocks alias after text.
- Inline close-line entries (`x . text`). A star exists only as a bullet.
- Any new Mac hold, tip lesson, or fixture.
