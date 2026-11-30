---
tier: epic
title: Make backslash the item-start alias for hash
goal: 'Typing `\` at the start of an empty capture item types `#` and opens the task-type
  menu, so type leads apply with one unshifted key; bob decides the alias and Bob
  Mac Capture drops its blank-draft `\` -> `/` Go To gesture.

  '
phases:
- id: bob_rewrite
  title: bob-cli item-start backslash-to-hash alias and tip
  depends_on: []
  size: small
  description: 'bob_rewrite: add the hash_item_start forward alias, its typing tip,
    tests, CLI help, capture docs, and the glossary bullet.'
- id: mac_capture
  title: Retire the blank-draft Go To alias and adopt hash_item_start
  depends_on:
  - bob_rewrite
  size: medium
  description: 'mac_capture: route blank-draft backslash through bob''s alias path,
    drop the Go To arm, add the lesson, fixtures, tests, docs, and macOS CI.'
decisions:
  scope:
    ask: Should `\` become `#` at the start of every empty capture item, not only
      at the very start of the draft?
    choices:
      item_start: Fires on the blank draft and on every empty blank-line item of a
        bulk draft
      draft_start: Fires only on the draft's first item; later items keep a literal
        line-start `\`
    default: item_start
    why: type leads already apply to any bulk-draft item, and `.` -> `@` uses the
      same item-start rule
    answer: item_start
  memory_capture_alias:
    ask: Correct the glossary Capture Alias strand for the item-start `\` alias and
      the retired Go To alias?
    memory:
    - glossary:capture-alias
    default: true
    corrects: The only app-local alias is a blank draft's `\` → `/`, which opens Go
      To.
    answer: true
proposed_by: bbugyi200.apollo.gd
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-11-29 11:33:01
status: done
bead_id: bob-cli-s0
---

- **PROMPT:** [prompts/202611/backslash_hash_item_start_alias.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202611/backslash_hash_item_start_alias.md)
- **BEAD:** [bob-cli-s0](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-s0/README.md)

# Make `\` the item-start alias for `#`

## Goal

Typing `\` at the start of an empty capture item should type `#` and open the task-type
menu. Accepting a type there then applies its `capture.type_leads` lead (`\` `f` Tab →
`#fix Fix ▌`). Today the only line-start use of `\` is Bob Mac Capture's app-local
blank-draft `\` → `/` (Go To), and bob leaves every line-start `\` literal. The `/` →
`#` alias never fires at a line start because a whole-draft `/` is Go To. So the one
position where type leads matter most has no unshifted way to type `#`.

After this epic:

- bob's `capture-rewrite --cursor` owns a new forward alias: `\` → `#` at an empty item
  start. Its id is `hash_item_start`, and a typed `#` there gets a typing tip.
- Bob Mac Capture drops its app-local blank-draft `\` → `/` Go To gesture and sends that
  key through the ordinary bob-decided alias path. Go To stays one unshifted key away:
  `/` on a blank draft (so `Command-\` then `/` replaces `Command-\` then `\`).

## Governing decisions

- `decisions:mac-capture-is-a-thin-client`: bob decides the alias, the Mac app only
  applies bob's edit. bob-cli lands first, and the Mac phase decodes and presents. This
  also removes the last app-local alias.
- `decisions:capture-sigils-say-where-what-how`: a free `#` at an item edge names a task
  type. The new alias only types that sigil where bob's completion grammar opens the
  `task_type` menu. It adds no grammar.
- `decisions:relation-equals-alias-and-flips` (precedent): aliases exist only while
  typing. `bob capture`, `capture-parse`, paste, and stdin keep literal text. Version
  skew between bob and the app degrades to a literal key, never a wrong write.
- `decisions:bob-cli-releases-ride-a-daily-train`: never touch the Cargo.toml version or
  CHANGELOG.md. The bob-cli change is additive (same JSON shape and `schema_version`,
  plus one new alias id value), so its commit is `feat(capture): …` without `!`. The Mac
  change removes a documented gesture, so its commit is `feat(mac-capture)!: …`,
  following the repo's precedent `fde82116`.

## Behavior contract

**Forward alias (bob).** With `--cursor`, a just-typed `\` (the byte ending at the
cursor) becomes `#` only when all of these hold:

1. Every byte from its physical line start up to the `\` is a space or tab, and that
   line is `lines[0]` of the capture item containing it. This is the existing
   `item_start_alias_position_ok` guard that `.` → `@` uses.
2. Only spaces or tabs follow the caret on that physical line, so the title line is
   otherwise empty. Later lines of the item (child bullets) may exist.
3. In the swapped candidate, `completion_field_at(&candidate, cursor)` returns context
   `TaskType` with `replacement == (start, cursor)`.
4. The draft is not a template draft. `rewrite_draft_with` already returns unchanged for
   those.

> [!decision] scope = draft_start Add a fifth condition: the item holding the `\` is
> `draft.items[0]`. A line-start `\` on a later blank-line item stays literal. Tests,
> CLI help, docs, and the glossary say "at the start of the draft" instead of "at an
> item start".

The response is the ordinary sigil-alias rewrite: rule `expand_sigil_alias`, one edit
replacing the `\` with `#`, caret unchanged (just past `#`), summary `Typed # for \`,
and `alias: {id: "hash_item_start", key: "\\", sigil: "#"}`. Feeding the result back
through the rewrite is a no-op.

Stays literal (pinned by tests):

- a continuation line (`Buy milk\n\`)
- `\` typed in front of existing title text: `\ foo` with the caret at 1, and `\foo`.
  Glued and prefix-before-text cases also cover `\#fix` typed in front of an existing
  `#fix`.
- `\` after another `\`
- no `--cursor`
- template drafts
- any item start where the swapped `#` would not open `task_type`

The existing `\` → `%` directive alias is unchanged everywhere it fires today (`- \` →
`- %`, `Buy milk \` → `Buy milk %`). The two rules never compete, because the directive
alias already refuses a line-start `\`. The `/` → `#` alias is unchanged. The new rule
adds no vault I/O: a draft with neither a notebook bullet nor an album-route `/` or `#`
still reads no files.

**Typing tip (bob).** `CANDIDATES` gains `\` as a second key for `#`:
`('#', &["/", "\\"])`. A typed `#` at an empty item start now proves
`{id: "hash_item_start", sigil: "#", keys: ["\\"], where: "at an item start"}`. A typed
`#` everywhere else keeps today's `hash_menu` / `/` tip, because the swapped `\` there
becomes `%` (or nothing) and never reproduces the draft.

**Mac Capture.**

- A blank-draft `\` is no longer intercepted. It types natively and follows the same
  hash-alias key path as a non-blank `\` or `/`: ask bob, apply `expand_sigil_alias`,
  Undo restores `\`.
- A same-key double-tap types one literal `\` and closes the menu, so a draft can still
  start with `\#fix` (`\` `\` `#fix`).
- Space or Escape on the still-empty menu the alias opened restores the key.
- `Command-\` (today's Pomodoro and the global Capture alias) is unchanged.
- Go To opens with `/` as before. A `\` inside a Go To or Go To Notes filter is an
  ordinary query character.
- The `hash_item_start` lesson shows the "Next time" tip in the completion list.

**Version skew.** A new Mac with an older bob leaves a blank-draft `\` literal (no Go
To, no `#`), as with every other alias. An older Mac with a new bob still opens Go To
from a blank-draft `\`, because the app intercepts it before bob. A later item's
line-start `\` becomes `#` with no tip, because the unknown lesson id is ignored.

## Phases

### Phase `bob_rewrite`: bob-cli item-start `\` → `#` alias and tip

Work in the bob-cli workspace checkout.

1. `src/native/capture_language/alias_tip.rs`:
   - Add `HashItemStart => "hash_item_start"` to `alias_ids!`, with a doc comment "`\`
     -> `#` at an empty item start".
   - Classify it `tipped() == true`.
   - Change the `#` entry of `CANDIDATES` to `&["/", "\\"]`.
   - Update the module and `sigil_alias_tip_with` docs if they enumerate keys.
2. `src/native/capture_language/rewrite.rs`:
   - Add `expand_item_start_hash_alias(raw_text, start, cursor)` implementing conditions
     1–3 above. Reuse `item_start_alias_position_ok` and `completion_field_at`, and
     finish with `finish_sigil_alias` and
     `AliasStamp::new(AliasId::HashItemStart, "\\", '#').at("at an item start")`.
   - In `expand_sigil_alias`, make the `\` arm try it first:
     `expand_item_start_hash_alias(..).or_else(|| expand_directive_alias(..))`.
   - Rewrite the stale doc comments on `expand_hash_alias` (the "a blank draft keeps
     opening Go To" text near line 1707) and `expand_directive_alias` ("the blank
     draft's `\` belongs to the app's Go To gesture"). They must describe the new split:
     line-start `\` types `#` at an empty item start and stays literal elsewhere at a
     line start.
3. Tests:
   - `src/native/capture_language/tests/rewrite.rs`: add an expands test with vectors
     `"\\"`, `"  \\"`, `"\t\\"`, `"\\  "` (caret at 1, trailing spaces only),
     `"\\\n- note"` (caret at 1), and `"Buy milk\n\n\\"` (item_start). Assert edits,
     summary `Typed # for \`, cursor, the `alias` stamp, and idempotence. Add literal
     vectors: `"Buy milk\n\\"`, `"\\ foo"`@1, `"\\foo"`@1, `"\\\\"`, the template draft,
     and no-cursor.
   - In `rewrite_draft_leaves_backslash_directive_alias_literal`, move `"\\"`, `"  \\"`,
     and `"Buy milk\n\n\\"` out of the literal list (they now type `#`) and keep the
     rest.
   - `src/native/capture_language/tests/alias_tip.rs`: add `hash_item_start` to
     `the_tipped_classification_matches_the_v1_lessons`. Add tip vectors: `#` at an
     empty item start proves `["\\"]` / `hash_item_start` / "at an item start".
     `Buy milk #` still proves `["/"]` / `hash_menu`.
   - `tests/cli/capture/rewrite.rs`: rename and flip
     `capture_rewrite_json_leaves_a_line_start_backslash_literal`. It keeps
     `Buy milk\n\` literal and adds a JSON test that `\` (blank draft) rewrites to `#`
     with the `alias` object. Extend the tip table near line 1645 and the forward table
     near line 1750 with the `hash_item_start` rows.
4. CLI help and docs:
   - Update the `capture-rewrite` clap help text in `src/native/capture_rewrite.rs` (the
     `\` sentences near line 197, including "'\\#fix' keeps its escape", which must now
     say it holds when `\` is typed in front of existing text). Also update the
     typing-tips help that lists candidate keys.
   - Run `just docs-gen` to refresh `docs/reference/cli/capture-rewrite.md`.
   - In `docs/capture.md`, edit the "Sigil alias" paragraph: add the item-start `\` →
     `#` rule and replace "A `\` no longer types `#` anywhere…" with the precise split.
     Also update the "Typing tips" paragraph (the candidate keys for `#` are `/` and
     `\`, add `hash_item_start` to the tipped ids, and fix the closing "`/` types `#`
     and `\` types `%`" sentence).
   - In the "Type leads" paragraph of `docs/capture.md`, add one sentence: at an empty
     item start, type `\` to open the menu.
   - Read the `docs` reference memory before editing docs, and run `just docs-check`.
5. Memory (`memory_capture_alias` = true): with `/sase_memory_write`, edit
   `sase/memory/glossary/capture-alias.md`. Replace the `\` bullet's "Never at a line
   start" claim with the item-start `\` → `#` rule, giving the blank-draft and bulk-item
   examples and noting that it stays literal elsewhere at a line start. Then run
   `sase memory init`. Leave the app-local sentence to the Mac phase.
6. Gate: `just fmt`, `just lint`, `just check`, and `just docs-check`. Commit as
   `feat(capture): type # from an item-start backslash`.

### Phase `mac_capture`: retire the blank-draft Go To alias and adopt `hash_item_start`

Depends on `bob_rewrite`.

Open the linked repo with `/sase_repo` (`bob-mac-capture`) and read its `AGENTS.md`
first. Commit `fde82116` added the gesture being removed, and `13e2f48b` / `5bc9478f`
extended it. Use them as the map, but keep the generic hash-alias double-tap and
pending-reply machinery, which non-blank `\` and `/` still use.

1. `Sources/BobMacCapture/CaptureKeyCommandRouter.swift`:
   - Delete the blank-draft / bare-`/` `\` branch (around line 755) and the
     `openGotoFromBackslash` and `typeLiteralBackslash` commands.
   - Delete the Go To and Go To Notes `\` consumption branches (around line 1560) that
     exist only for the alias, so `\` there is an ordinary filter character.
   - Remove `backslashLiteralArmed`, and remove `draftIsBareGotoSigil` too if nothing
     else reads it. Keep `Command-\` → `openTodayPomodoro`.
2. `CapturePanelController.swift` and `CapturePanelModel.swift`:
   - Remove `insertGotoSigilForBackslashInEditableTextView`, `armBackslashLiteral`,
     `clearBackslashLiteralArm`, `takeBackslashLiteralArm`,
     `replaceGotoSigilWithLiteralBackslash`, and their call sites and context wiring.
   - Confirm that a `\` typed into a blank draft reaches the same
     `capture-rewrite --cursor` request path as a non-blank `\`. No blank-draft guard
     may skip it.
3. `Sources/CaptureCore/CaptureAliasTip.swift`: add `hashItemStart = "hash_item_start"`
   with host `.completionList` to `CaptureAliasLesson.all`.
4. Fixtures and tests:
   - Generate new `Tests/Fixtures` JSON with the phase-1 bob (run
     `cargo run -- capture-rewrite …` from the bob-cli checkout if the installed bob
     predates it). Cover a blank-draft `\` rewrite
     (`capture-rewrite-backslash-alias-item-start.json`) and a typed-`#` tip
     (`capture-rewrite-alias-tip-hash-item-start.json`).
   - Rework `Tests/BobMacCaptureTests/CaptureBackslashGotoTests.swift`, renamed if it no
     longer tests Go To. Drop the Go To alias tests. Keep or adapt the generic
     hash-alias double-tap, pending, marked-text, `Command-\`, and modal tests. Add
     tests that a blank-draft `\` routes like any hash-alias key, that a double-tap
     leaves one literal `\`, and that `/` still opens Go To.
   - Update `CaptureNoteGotoPanelTests.swift`, `CaptureAliasTipDecodingTests`, and
     `AliasTipPolicyTests` where they reference the removed state or the lesson list.
5. Docs (Mac repo; bob's site mounts them):
   - `docs/keyboard.md`: the `\ or /` editor row, the `\` row, the Go To Notes `\` rows,
     and the "Going to a task from any app" section. Retitle that section to `Command-\`
     then `/`, keep its `{#going-to-a-task-from-any-app}` anchor, and keep "a quick `\`
     `\` types one literal `\`".
   - `docs/task-pickers.md`: the Go To intro.
   - `docs/settings.md`: the **Also open Capture with Command-\\** row, which becomes
     "Press `/` right after it to open Go To".
   - Wherever the Mac docs describe type leads, mention the `\` opener.
   - Run `just docs-check`.
6. Memory (`memory_capture_alias` = true): with `/sase_memory_write`, edit the
   `glossary:capture-alias` strand (bob-cli's own memory). Remove the sentence "The only
   app-local alias is a blank draft's `\` → `/`, which opens Go To." and keep the rest
   of that paragraph. Then run `sase memory init`.
7. Verify per the Mac `AGENTS.md`:
   - Run `just portable-check`, on athena if `swift` is missing.
   - Compile a scratch copy on the mac (`bundle.sh`, then `just typecheck-tests`) and
     delete it afterwards. If the mac is offline, report the macOS targets as
     unverified.
   - Run `Scripts/macos-ci-check` before landing.
   - Commit as
     `feat(mac-capture)!: type # from a blank-draft backslash, retire backslash Go To`.
   - After the push, watch the exact-SHA macOS run to green with `/sase_monitor`.

## Acceptance

- `bob capture-rewrite --cursor 1 --format json -- '\'` returns `text: "#"`,
  `rule: "expand_sigil_alias"`, and `alias.id: "hash_item_start"`.
- `bob capture-rewrite --cursor 1 --format json -- '#'` returns a `sigil_alias_tip` with
  `keys: ["\\"]`.
- `Buy milk \` still becomes `Buy milk %`, and `Buy milk\n\` stays literal.
- In Mac Capture, `Command-\` then `\` opens the type menu. Accepting a type with a
  configured lead types the lead. `\` `\` leaves one literal `\`, and `/` opens Go To.
