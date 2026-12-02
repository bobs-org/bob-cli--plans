---
tier: epic
title: Move capture Go To to backslash and the item-start hash alias to slash
goal: 'A whole-draft `\` opens Go To (`\\` opens Go To Notes), a `/` at an empty item
  start types `#` like every other `/` alias position, and Bob Mac Capture follows
  bob''s reported sigils so mixed bob/Mac versions degrade safely.

  '
decisions:
  lone_escape_goto:
    ask: Should a lone escaped token such as `\#fix` open Go To like any other one-token
      `\` draft?
    choices:
      goto: 'Mirror the `/` rule: lone `\#fix` opens Go To; add a second word to capture
        it'
      escape: Escaped sigils after `\` (`#%&*~<>`) stay captures; Go To queries cannot
        start with them
    default: goto
    why: One predicate; the picker never drops mid-query; one-word escaped captures
      are rare
    answer: goto
  memory_glossary:
    ask: Correct the capture, capture-alias, and capture-panel glossary strands for
      the new sigils?
    memory:
    - glossary:capture-alias
    - glossary:capture-panel
    - glossary:capture
    default: true
    corrects: 'It also works without capturing: Go To (`/` tasks, `//` notes) and
      event note mode'
    answer: true
phases:
- id: bob_grammar
  title: 'bob-cli: Go To on `\` and `\\`, item-start `/` types `#`'
  size: medium
  depends_on: []
  description: 'bob_grammar: move the Go To claims, picker descriptor, and grammar
    revision to `\`/`\\`; move the item-start `#` alias and tip to `/`; update help,
    docs, tests, and the three glossary strands.'
- id: mac_capture
  title: 'Mac Capture: follow Bob''s Go To sigils and the item-start `/` alias'
  size: medium
  depends_on:
  - bob_grammar
  description: 'mac_capture: read Go To sigils and continuation keys from bob, arm
    the item-start restore from bob''s stamp key, regenerate fixtures, rework tests
    and docs, and pass macOS CI.'
proposed_by: bbugyi200.apollo.h2
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-02 07:34:05
status: wip
bead_id: bob-cli-sz
---

- **PROMPT:** [prompts/202612/backslash_goto_slash_item_start.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/backslash_goto_slash_item_start.md)
- **BEAD:** [bob-cli-sz](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-sz/README.md)

# Move capture Go To from `/` to `\`, and the item-start `#` alias from `\` to `/`

## Goal

Today, a whole-draft `/` opens the Go To · Tasks picker (and `//` opens Go To Notes).
Typing `\` at an empty item start types `#` and opens the task-type menu
(`hash_item_start`). Everywhere else, `/` is the `#` alias (`hash_menu`).

After this epic:

- **Go To · Tasks** is a whole-draft `\query` and **Go To Notes** is a whole-draft
  `\\query`. A second `\` on the empty Tasks filter escalates to Notes. `Command-\` then
  `\` searches tasks from any app.
- **`/` types `#` at an empty item start**, so `/` is the `#` alias everywhere a `#`
  menu opens. The blank-draft `/` opens the task-type menu, and accepting a type with a
  configured lead types the lead (`decisions:capture-type-expansion-types-the-lead`).
- `\` keeps only its `%` directive alias (`Buy milk \` → `Buy milk %`). It no longer
  types `#` anywhere.
- Whole-draft `/query` and `//query` become ordinary prose and capture as tasks. This is
  a breaking CLI and JSON contract change.

Go To Notes has to move with Go To · Tasks. Once a blank `/` becomes `#`, the Mac
double-tap turns `/` `/` into one literal `/`, and `//` could then only be reached with
a third key. `\\` keeps the one-key escalation from Tasks to Notes.

This reverses `plan:202611/backslash_hash_item_start_alias.md` (epic `bob-cli-s0`). That
plan moved Go To from an app-local blank-draft `\` to `/` so that `\` could type `#`.
This time bob owns the Go To sigil itself. The Mac needs no app-local alias.

## Governing decisions

- `decisions:mac-capture-is-a-thin-client`: bob alone defines the Go To claim, the
  alias, the picker descriptor, and its continuation keys. The bob phase lands first.
  The Mac reads sigils from bob's responses (`picker.kind`, `scope_token`,
  `action_continuation_keys`, the alias stamp's `key`) instead of hardcoding `/` or `\`.
  That is also what keeps version skew benign.
- `decisions:capture-sigils-say-where-what-how`: the meaning of `#` does not change. The
  item-start `/` types a free `#` only where bob's completion grammar opens `task_type`.
  The Go To sigil is a whole-draft claim, not a where/what/how sigil.
- `decisions:relation-equals-alias-and-flips` (precedent): aliases exist only while
  typing. `bob capture`, `capture-parse`, paste, and stdin keep the literal text.
- `decisions:q-and-ctrl-bracket-mirror-esc`: the existing Space/Escape/Ctrl+[ restore of
  the item-start opener keeps working with `/` as the restored key.
- `decisions:capture-type-expansion-types-the-lead`: unique-prefix type expansion and
  lead typing work unchanged after a `/` opener (`/` `f` → `#fix Fix ▌`).
- `decisions:bob-cli-releases-ride-a-daily-train`: never edit Cargo.toml versions or
  CHANGELOG.md. Both commits change public contracts and carry `!`.

## Behavior contract

**Go To claims (bob).** Execution, the editor parse, and completion each call these
predicates in `src/native/capture_language/tokens.rs`. Nothing else re-derives them.

| Draft                                                         | Today                   | After                                         |
| ------------------------------------------------------------- | ----------------------- | --------------------------------------------- |
| `\`, `\fix`, `  \fix\n`                                       | `\` → `#` alias / prose | `task_goto`, query `""` / `fix`               |
| `\sase:deep-fix`                                              | prose                   | `task_goto`, query `sase:deep-fix`            |
| `\\`, `\\cash`, `\\prj\sase`                                  | prose                   | `note_goto`, query `""` / `cash` / `prj\sase` |
| `\\\`, `\\\x`                                                 | prose                   | prose (reserved for a future full-text mode)  |
| `\a\b` (second `\` not leading)                               | prose                   | prose                                         |
| `\a b`, `Buy \x`, `\x` + child line, `\x` + blank line + item | prose                   | prose                                         |
| `/`, `/fix`                                                   | `task_goto`             | prose (captures `/fix`)                       |
| `//`, `//cash`                                                | `note_goto`             | prose                                         |
| `\#fix` (lone escaped token)                                  | escaped capture         | per `lone_escape_goto`                        |

> [!decision] lone_escape_goto = escape Keep the claim off when the byte after the
> leading `\` is one of the sigils a backslash escapes in capture (`#`, `%`, `&`, `*`,
> `~`, `<`, `>`). Confirm that set against the grammar's escape sites
> (`dependencies.rs`, `relations.rs`, `directive.rs`, `merge_in.rs`, the `\#` type
> escape) before you encode it. Add both the claimed and the unclaimed vectors to the
> tests, and document the exception in the Go To sections.

All other Go To semantics stay the same: the refusal ordering (T3/T4 before any other
item parser), the error copy (it quotes the typed token, so
`` `\fix` opens the Go To picker… ``), `capture-parse` mode and spans, every
`capture-complete` field, the `-C`/`-A` flags, and the catalogs. The `task_goto` picker
descriptor reports `scope_token: "\\"`. When the token is exactly `\`, it also reports
`action_continuation_keys: ["\\"]`. The `note_goto` descriptor reports
`scope_token: "\\\\"`, and its `trigger_removal_range` (`token.start + 1 ..`) still
leaves exactly `\`.

**Rewrite (bob `capture-rewrite --cursor`).**

- A `/` typed at an empty item start becomes `#` where the swapped `#` opens
  `task_type`. This reuses today's `expand_item_start_hash_alias` guards unchanged: the
  `item_start_alias_position_ok` line-0 check, only spaces or tabs after the caret, and
  `replacement == (start, cursor)`. It covers the blank draft, `  /`, `\t/`, `/  `, `/`
  above a child bullet, and a later blank-line item's `/`. The stamp is
  `{id: "hash_item_start", key: "/", sigil: "#", where: "at an item start"}` with
  summary `Typed # for /`. Keep the id, which is the Mac lesson key.
- `/` stays literal at a continuation line start (`Buy milk\n/`), in front of existing
  title text (`/foo` with the caret at 1), after another `/`, with no cursor, in
  template drafts, and wherever `#` would not open `task_type`. Every existing
  `hash_menu` position (`Buy milk /`, `@errands/`, `- /` notebook bullets, wikilink
  headings) and literal position (`=/`, `[[folder/`, the album `@eat/`, Go To query
  text) is unchanged.
- A typed `\` never becomes `#`. The blank-draft `\` returns `rule: None`, because it is
  Go To. A `\` at any other line start stays literal. The `\` → `%` directive alias is
  unchanged.
- In the typing tip, `#` has the single candidate key `/`: `CANDIDATES` gets
  `('#', &["/"])`. A typed `#` at an empty item start proves `hash_item_start` with
  `keys: ["/"]`.

**Mac Capture.** A blank-draft `\` opens Go To · Tasks. A second `\` on its empty filter
opens Notes. Backspace on the empty Notes filter peels back to `\`. A `\` on the empty
Notes filter is consumed, and `/` inside either filter is ordinary text. A blank-draft
`/` goes through the ordinary hash-alias path: bob answers `#`, a same-key double-tap
leaves one literal `/`, and Space/Escape/Ctrl+[ on the still-empty menu restore `/ ` or
`/`. `Command-\` (open Capture globally, today's Pomodoro in the panel) is unchanged. Go
To drafts keep their stash exception.

**Version skew.** The Mac derives every sigil it can from bob's replies, so mixed
installs degrade to the other side's behavior rather than to wrong writes. Verify these
expectations in the Mac phase and document what you observe:

- **New bob, old Mac.** `\` opens Go To, because bob claims it. The old Mac skips the
  rewrite for a blank `/`, so `/` stays a literal prose `/`.
- **Old bob, new Mac.** The new Mac sends a blank `/` to the rewrite. Old bob leaves it
  unchanged and still opens Go To through `task_goto`. The Notes continuation follows
  old bob's advertised `/`. A blank `\` stays literal, and the `\\` warm Notes prefetch
  misses.

## Phase `bob_grammar`: bob-cli grammar, rewrite, docs, and memory

Work in the bob-cli workspace checkout. Read the `docs` reference memory before you edit
docs or help (`sase memory read docs.md`), and `cli_rules.md` for the help-text
conventions.

1. **Claims.** In `src/native/capture_language/tokens.rs`, switch
   `task_goto_query_token` to a leading `\` with exactly one `\`, and switch
   `note_goto_query_token` to a leading `\\` whose third byte is not `\`. Apply
   `lone_escape_goto`. Update their doc comments, plus `markers.rs` T3/T4 comments, the
   `notebook.rs` exemption comment, and any other `/query` / `//query` prose that
   `rg -n "Go To|task_goto|note_goto|'/'|\"//\"" src` turns up (for example
   `capture_link_tasks.rs`, `note_catalog/mod.rs`, `capture/pomodoro_adjust.rs`,
   `record.rs`).
2. **Descriptor.** In `src/native/capture_complete/engine.rs` (around lines 1862–1900),
   emit `scope_token` `\` / `\\`, and emit `action_continuation_keys: ["\\"]` when the
   token is exactly `\`. Check `records.rs` and `shell.rs` for sigil assumptions.
3. **Grammar revision.** Bump `GRAMMAR_REVISION` in `capture_language/mod.rs` to the
   next value (42 at planning time). Its comment says the revision claims whole-draft
   `\query` as `task_goto` and `\\query` as `note_goto`, and that whole-draft `/query`
   and `//query` are prose again. Add the matching entry to
   `docs/reference/compatibility.md`.
4. **Rewrite.** In `src/native/capture_language/rewrite.rs`, route the `\` arm of
   `expand_sigil_alias` to `expand_directive_alias` only. Route the `/` arm to
   `expand_item_start_hash_alias(..).or_else(|| expand_hash_alias(..))`, with the stamp
   key `/`. Rewrite the stale doc comments: `expand_item_start_hash_alias`,
   `expand_hash_alias` ("a blank-draft `/` keeps opening Go To…"),
   `expand_directive_alias`, the alias overview above `collapse_global_destination`, and
   `RewritePolicies`. Confirm `bullet_sigil_may_need_notebook_policy` and
   `slash_route_may_need_album_policy` still skip a line-start `/`, so the new rule adds
   no vault I/O.
5. **Tip.** In `src/native/capture_language/alias_tip.rs`, make the `HashItemStart` doc
   "`/` -> `#` at an empty item start" and set `CANDIDATES` `#` to `&["/"]`.
6. **Help.** Update the clap help in `src/native/capture_rewrite.rs` (the item-start and
   `\` sentences near lines 160–205, and the tip key list),
   `src/native/capture_parse.rs` (near lines 467–474), and
   `src/native/capture_complete/cli.rs` (near line 322). Then run `just docs-gen`.
7. **Docs.** Edit `docs/capture.md`:
   - Retitle "Going to a task with '/'" and "Going to a note with '//'". Inside quotes,
     `\'` is a Markdown escape, so write the sigils as inline code, for example
     ``### Going to a task with `\` {#going-to-a-task-with}``. Pin today's anchors
     (`going-to-a-task-with`, `going-to-a-note-with`) explicitly so links from the Mac
     docs keep resolving, and update the table of contents entries.
   - Flip every vector table and prose example in both sections to the contract table
     above.
   - Update the `@route^id` section's "`/` searches when you remember words" line, the
     Sigil alias paragraph, the "Type leads" sentence ("type `/` to open the menu"), and
     the Typing tips paragraph (candidate keys, and the closing "`/` types `#`…"
     sentence).
   - Also update `docs/reference/capture-syntax.md` (the T3/T4 examples, so `/queue` →
     `\queue` and `//cash` → `\\cash`).
   - Grep for remaining `/fix`, `//cash`, and "Go To" sigil mentions outside the mounted
     `docs/reference/mac-capture/` (the Mac phase owns those).
8. **Tests.** Flip and extend:
   - `src/native/capture_language/tests/{goto,note_goto,rewrite,alias_tip}.rs`,
     `src/native/capture_complete/tests/`, and
     `tests/cli/capture/{task_goto,note_goto,rewrite}.rs`.
   - Pin every row of the contract table, the descriptor fields and continuation key,
     the `/` positive and literal rewrite vectors with idempotence, `\` blank →
     unchanged, `Buy milk \` → `%`, `Buy milk /` → `#`, and the `#` tip `keys: ["/"]`.
   - Add a CLI regression that `bob capture --dry-run -- '/fix'` and `'//cash'` now plan
     an inbox task.
   - Watch the escaping in Rust string literals (`"\\"` is one backslash).
9. **Memory.** Apply the accepted `memory_glossary` decision with `/sase_memory_write`:
   - In `sase/memory/glossary/capture-alias.md`, drop "Never at a line start" from the
     `/` bullet in favour of the item-start rule (blank draft and later blank-line item
     examples, literal at continuation lines, before title text, and after another `/`).
     Remove the `\` → `#` bullet, and keep the `\` → `%` bullet.
   - In `sase/memory/glossary/capture-panel.md`, name `\` tasks and `\\` notes.
   - In `sase/memory/glossary/capture.md`, change `/fix` to `\fix`.
   - Then run `sase memory init` and `just docs-gen`, which regenerates
     `docs/reference/glossary.md`.
10. **Gate and commit.** Run `just fmt`, `just lint`, `just check`, and
    `just docs-check`. Commit as
    `feat(capture)!: open Go To with backslash, type # from an item-start slash`.
    Explain the retired `/` and `//` Go To drafts in the body.

## Phase `mac_capture`: follow Bob's sigils in Bob Mac Capture

Depends on `bob_grammar`. Open `bob-mac-capture` with `/sase_repo` and read its
`AGENTS.md`. Use `fde82116` (the old `\` Go To gesture), `f3f21d67`, `cce38f8f`, and
`df08e6f5` as the map, but keep the generic hash-alias double-tap and pending-reply
machinery. No app-local alias comes back: the draft text is the real sigil.

1. **Router** (`Sources/BobMacCapture/CaptureKeyCommandRouter.swift`, around lines
   1588–1604).
   - On an empty Tasks filter, a typed key in `pickerOperatorContinuationKeys` continues
     to Notes.
   - The repeated Tasks sigil without an advertised continuation shows the upgrade hint.
   - On an empty Notes filter, consume the final character of the Notes descriptor's
     `scope_token`, replacing the hardcoded `/`.
   - Leave `Command-\` and the Similar-tasks band's `/` Open key alone.
2. **Rewrite intent** (`CapturePanelController.swift`, around line 1422). A blank-draft
   `\` is now the Go To trigger: skip its capture-rewrite probe, as the blank `/` is
   skipped today. A blank-draft `/` takes the ordinary hash-alias path.
3. **Model** (`CapturePanelModel.swift`).
   - Arm the `hash_item_start` restore from bob's stamp (`response.alias?.key` equal to
     the typed trigger, arm `key` = that trigger) instead of the hardcoded `"\\"`
     (around line 23087).
   - Replace the `key == "/"` Notes continuation check (around line 14243) with the
     advertised keys.
   - Key the `scopeToken == "//"` guards (around lines 9792, 11264, 11300, 12662,
     and 14903) on `descriptor.kind == "note_goto"`.
   - Warm-prefetch Notes with `captureComplete("\\\\")` (around line 9784). Older bob
     simply misses the prefetch.
   - Update the test helpers' default `/` and `//` drafts (around lines 9974 and 10005).
4. **Presentation.** Take the leading sigil from the picker descriptor's `scope_token`,
   falling back to `\` and `\\`, in `TaskLinkPickerPresentation.swift` (line 85),
   `NoteGotoPickerPresentation.swift` (line 38), and `CapturePickerPresentation.swift`
   (lines 300–302). Show the advertised continuation key in the footer keycap
   (`CapturePickerView.swift` line 1538, `CapturePanelView.swift` line 972). Check how
   the stash exception recognizes a Go To draft.
5. **Fixtures and tests.** Regenerate `Tests/Fixtures` JSON from the phase-1 bob, using
   `cargo run -- …` from the bob-cli checkout if the installed bob predates it:
   - the item-start rewrite and `#` tip fixtures for `/`;
   - the `task_goto` and `note_goto` completion replies;
   - the `fake-bob` cases keyed on `/` and `//` drafts.

   Rework `CaptureHashAliasTests`, `CaptureNoteGotoPanelTests`,
   `CaptureNoteGoto{Archive,Recent}PanelTests`, `CaptureSeparatorToggleTests`,
   `TaskGotoPickerPresentationTests`, `NoteGotoPickerPresentationTests`,
   `CaptureAliasTipDecodingTests`, and any router tests. Cover:
   - blank `/` → `#`, then a lead via `/` `f` Tab;
   - `/` `/` → one literal `/`;
   - Space and Escape/Ctrl+[ restore `/ ` and `/`;
   - blank `\` → Go To, and `\` `\` → Notes;
   - Backspace peels to `\`, and `\` is consumed on the empty Notes filter;
   - `/` types into a Go To filter;
   - `Command-\` then `\`;
   - an old-bob fixture (`scope_token` `/`, continuation `["/"]`) still opens Go To and
     continues to Notes.

   Use bounded async waits.

6. **Docs** (mounted into Bob's site).
   - `docs/keyboard.md`: the `\ or /` row, the Go To Notes rows and footer note, and the
     "Going to a task from any app" section, which becomes `Command-\` then `\` (keep
     its anchor).
   - Also update `docs/task-pickers.md`, `docs/go-to-notes.md`, `docs/pickers.md`,
     `docs/capture-panel.md` (the Go To swap, the stash exception, and the alias line),
     `docs/install.md`, and `docs/settings.md`.
   - In `docs/typing-tips.md`, set the `hash_item_start` key to `/` and replace the
     Compatibility table with the observed skew above.
   - Run `just docs-check`.
7. **Verify** per `AGENTS.md`. Never land uncompiled Swift.
   - Run `just portable-check`, on athena if `swift` is missing.
   - Compile a scratch copy on the mac (`bundle.sh` and `just typecheck-tests`), then
     delete it. If the mac is offline, report the macOS targets as unverified.
   - Run `Scripts/macos-ci-check`.
   - Commit as
     `feat(mac-capture)!: open Go To with backslash, type # from an item-start slash`.
   - After any push, watch the exact-SHA macOS run to green with `/sase_monitor`.

## Acceptance

- `bob capture-complete -c 1 -f json -- '\'` reports context `task_goto` with
  `picker.scope_token` `\` and `action_continuation_keys` `["\\"]`. With `'\\'` at
  `-c 2`, it reports `note_goto`.
- `bob capture --dry-run -- '\fix'` refuses with T3. `bob capture --dry-run -- '/fix'`
  plans an inbox task.
- `bob capture-rewrite --cursor 1 -f json -- '/'` returns `text: "#"` and
  `alias.id: "hash_item_start"` with `key: "/"`. `'\'` returns unchanged. `Buy milk \`
  still becomes `Buy milk %`.
- In Mac Capture, `Command-\` then `\` opens Go To, and `\` `\` opens Notes. A blank `/`
  opens the type menu and types configured leads. `/` `/` leaves one literal `/`.
