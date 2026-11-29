---
tier: tale
title: Alias `.` to `~` after `<M>` in `x=<M>=<N>` past captures
goal:
  Typing `x=build1.` in Bob Mac Capture becomes `x=build1~` everywhere the `-`
  past-segment alias already fires.
size: medium
decisions:
  mac_hold:
    ask:
      Should Bob Mac Capture also hold later keys and Return after a glued `.` on an
      `x=` line, as it does for `-`?
    default: true
    why:
      A fast `x=build1.` then Return would otherwise capture a literal `BUILD1.`
      session.
    answer: true
  memory_capture_alias:
    ask:
      Should the capture-alias glossary strand list `.` as a second `x=` past-segment
      alias for `~`?
    memory:
      - glossary:capture-alias
    default: true
    corrects:
      Aliases that change meaning (`x`/`s`, and `-` in `x=`) hold later edits and Return
      until bob answers.
    answer: true
proposed_by: bbugyi200.apollo.gg
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-11-29 16:13:25
status: wip
---

# Alias `.` to `~` after `<M>` in `x=<M>=<N>` past captures

## Goal

In Bob Mac Capture, typing `x=build1.` should give `x=build1~` with the caret after `~`.
That turns the draft into "record a 5-minute BUILD session starting where the last
closed Pomodoro ended" and opens the segment picker. Today the `.` stays literal, and
bob reads it as part of a bare Pomodoro name. The vault task `^tilde-capture-alias`
("Add `.` capture alias for `~` after `x=<type><N>`!") includes a screenshot of that
failure: the draft `x=build1.` offered a new `BUILD1.` Pomodoro and failed with "would
take all of CHORE 1515-1525".

The new rule matches the existing past-segment dash alias exactly. Anywhere `-` becomes
`~` inside the time part `<M>` of an `x=<M>=<N>` token, `.` does the same.

## Current behavior (verified against the installed `bob 0.6.0`)

| `bob capture-rewrite -f json --cursor <end> -- …` | Result                                                                                   |
| ------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `x=build1-`                                       | `x=build1~`, rule `expand_sigil_alias`, alias `{id: past_segment, key: "-", sigil: "~"}` |
| `x=build1.`                                       | unchanged (no rule)                                                                      |
| `x=.`, `x=~.`, `x=#deep.`                         | unchanged (no rule)                                                                      |

`bob capture-parse 'x=build1.'` reports `mode: pomodoro_past`, name `BUILD1.`, and 5
blocks. Bare past names may contain `.` (they end only at `!`, `=`, `@`, `~`, `*`, `-`,
or whitespace). No other `.` alias fires inside a line-leading `x=` token today, so the
new rule takes over no existing alias.

## Governing decisions

- `decisions:mac-capture-is-a-thin-client`: bob decides the alias. The Mac app already
  applies any single-edit `expand_sigil_alias` reply generically, so it needs no grammar
  work. Its only change is an optional latency hold, which is a heuristic and makes no
  syntax decision.
- `decisions:relation-equals-alias-and-flips`: `=` remains the only relation alias for
  `~` under the Links To gate, and that record keeps the past-segment `-` alias. This
  plan adds a second key for the past-segment `~`, which is a different gate
  (`pomodoro_past_segment`). It leaves the relation alias alone.
- `decisions:bob-cli-releases-ride-a-daily-train`: do not edit the `Cargo.toml` version
  or `CHANGELOG.md`. This is an additive editor assist. Earlier alias additions shipped
  as plain `feat(capture):` commits, so this one needs no `!`.

## Rule (bob-cli, `bob capture-rewrite --cursor` only)

A `.` typed inside an `x=` past token becomes `~` only where the swapped text opens the
`pomodoro_past_segment` completion field at the cursor. The field must start at the
swapped byte, or at the prior `~` for the doubled form. These are the same gate and the
same examples as the `-` alias:

| Typed (caret at end) | Becomes           |
| -------------------- | ----------------- |
| `x=.`                | `x=~`             |
| `x=2.`               | `x=2~`            |
| `x=build.`           | `x=build~`        |
| `x=build1.`          | `x=build1~`       |
| `x=fix2.`            | `x=fix2~`         |
| `x=#"DEEP WORK".`    | `x=#"DEEP WORK"~` |
| `x=~.`               | `x=~~`            |
| `x=2~.`              | `x=2~~`           |

In each of these positions the `.` stays literal, just as `-` does:

- after a plain `#name`, where `.` is name content (`x=#deep.`, `x=#sase.`)
- after an index (`x=~2.`)
- after the repair `!` (`x=2!.`)
- in the close part after the second `=` (`x=2=.`)
- in `=2.` starts, chain tokens, and prose (`buy milk.`)
- inside an unclosed quote (`x=#"deep.`)

A spaced `.` such as `x=3 .` keeps today's behavior and never produces a `past_segment`
alias.

- Stamp: `alias: {"id": "past_segment", "key": ".", "sigil": "~"}`, with summary
  `Typed ~ for .`. Reuse `AliasId::PastSegment` and add no new id. The tip machinery
  already supports an id with several keys: `sigil_alias_tip_with` groups proved keys by
  id. `PastSegment` stays untipped, and the tip `CANDIDATES` table does not change.
- `bob capture`, `bob capture-parse`, paste, and piped stdin keep the literal text.
  `x=build1.` still parses as `BUILD1.`. The way to name a dotted session while typing
  is `#`, as in `x=#sase.md` (the vault holds a `SASE.MD` session).
- The JSON stays additive: there is a new `key` value for an existing id, and
  `schema_version` is unchanged.

## Steps

### 1. bob-cli rewrite (`src/native/capture_language/rewrite.rs`)

- Rename `expand_past_segment_dash_alias` to
  `expand_past_segment_alias(raw_text, start, cursor, key: &str)`. Keep its token
  search, plain-`#name` guard, `wikilink_claims` check, completion-field gate, and
  `expected_start` logic unchanged. Generalize the comments from "dash" to "`-` or `.`".
  Stamp `AliasStamp::new(AliasId::PastSegment, key, '~')`.
- In `expand_sigil_alias`, keep `"-"` routing to it. Inside the existing `alias == "."`
  branch, call `expand_past_segment_alias(…, ".")` first, right after the
  `in_record_field_value` guard and before `expand_dot_block_id_alias`. Return its
  rewrite when it fires and otherwise fall through unchanged. Update the doc comment
  above `expand_sigil_alias` to mention the new `.` lane.
- In `alias_tip.rs`, change the `PastSegment` doc comment to "`-` or `.` -> `~` inside
  an `x=` past token". `tipped()` stays `false`.

### 2. bob-cli tests

- `src/native/capture_language/tests/rewrite.rs`: add a
  `rewrite_draft_expands_past_segment_dot_alias` test, or parametrize the dash test over
  both keys. It should cover every row in the table above and assert one edit replacing
  `"~"` at `cursor - 1`, an unchanged cursor, the summary `Typed ~ for .`, and
  idempotence. Add the literal-position cases for `.` to the stays-literal test (rule
  `None`, text unchanged). For `x=3 .`, assert that no `past_segment` alias is produced.
- `src/native/capture_language/tests/alias_tip.rs`: add
  `("x=build1.", AliasId::PastSegment)` to `FORWARD_FIXTURES`.
- `tests/cli/capture/rewrite.rs`: add `("x=build1.", "past_segment", ".", "~")` to the
  alias-stamp table.
- `tests/cli/capture/pomodoro_past_segment.rs`: add a
  `run_rewrite_json( "x=build1.", 9)` check next to the existing `x=2-` one, and assert
  that `capture-parse` of `x=build1.` still reports the name `BUILD1.`.
- Confirm that the existing `.` alias suites (route, dependency, block-ID toggle, move
  bullets, `@@` collapse) and the tip negative corpus still pass unchanged.

### 3. bob-cli docs and help

- `src/native/capture_rewrite.rs` long help: replace "The past-session dash alias still
  works inside x= tokens, such as 'x=2-' to 'x=2~'." with a sentence saying that inside
  `x=` tokens both `-` and `.` become `~` where the segment picker opens, for example
  'x=2-' to 'x=2~' and 'x=build1.' to 'x=build1~'.
- `docs/capture.md`:
  - In the past-session typing paragraph (around "Typing `x=2-` becomes `x=2~`"), add
    the `.` form. State that a `.` after a plain `#name` stays name content and that a
    dotted name is spelled `x=#sase.md`.
  - Extend the "Sigil alias" paragraph that begins "Typing `-` inside an `x=` past token
    aliases `~`" to cover `.`, with `x=build1.` → `x=build1~` and `x=~.` → `x=~~`.
  - Adjust "The past-session dash alias remains inside `x=` tokens" so it mentions both
    keys.
- Run `just docs-gen`, which regenerates `docs/reference/cli/capture-rewrite.md` and,
  after step 5, `docs/reference/glossary.md`. Then run `just docs-check`.

### 4. Bob Mac Capture hold (`mac_hold`)

> [!decision] mac_hold Open `bob-mac-capture` with `/sase_repo` and read its `AGENTS.md`
> first.

- `Sources/BobMacCapture/CapturePanelModel.swift`:
  - Extend `isMeaningChangingAlias` so a `.` is held only when the byte before the typed
    `.` is not a space or tab, and the caret's line, after leading spaces and tabs,
    starts with `x=`. Pass the intent's expected caret (`intent.expectedCursorUTF8`)
    into the predicate. Leave the `-` and `x`/`s` clauses as they are.
  - Map `"."` to `"~"` in `meaningChangingAliasReplacement`.

  Keep this heuristic narrow: it leaves every spaced or item-start `.` (the `@`/`&`
  aliases and their fast `..` escape probe) on today's unheld path.

- `Scripts/generate-pomodoro-past-fixtures.sh`: record
  `capture-rewrite --format json --cursor 9 -- 'x=build1.'` to
  `rewrite-segment-dot.json`, assert that it is `expand_sigil_alias` → `x=build1~`, and
  persist it as `Tests/Fixtures/pomodoro-past-rewrite-segment-dot.json`.
  - Run the script with `BOB_BIN` set to the bob-cli workspace build from steps 1–3
    (`cargo build`, then `target/debug/bob`).
  - Commit only the new fixture. Restore any unrelated fixture the run rewrote.
- `Tests/Fixtures/fake-bob`: route draft `x=build1.` to the new fixture, honoring
  `FAKE_BOB_PAST_SEGMENT_REWRITE_DELAY_SECONDS` and
  `FAKE_BOB_PAST_SEGMENT_REWRITE_UNCHANGED` like the `x=2-` branch.
- Tests, next to the dash tests in `CaptureRelationEqualsAliasTests.swift`:
  - The dot alias applies, and Undo restores `x=build1.`.
  - A fast Return after `x=build1.` submits exactly one `-- x=build1~` write.
  - An unchanged reply replays the literal `.` and Return.
  - A regression test: a spaced `.` in a draft that also contains an `x=` line is not
    held.
- Docs (mounted into Bob's site):
  - `docs/keyboard.md`: `.` and `-` rows.
  - `docs/capture-panel.md`: the "Bob rewrites past-segment `x=2-`" sentence and the
    meaning-changing hold sentence.
  - `docs/relationship-pickers.md`: the `x=2-` mention, if it still reads as the only
    key.

  Run `just docs-check` in that repo.

- Verify:
  - Run `just portable-check`.
  - Because `Sources/BobMacCapture*` and `Tests/BobMacCapture*` change, do the
    best-effort scratch compile on the mac described in its `AGENTS.md` (rsync,
    `bundle.sh`, `just typecheck-tests`, then delete the copy).
  - Run `Scripts/macos-ci-check` before landing.
  - After the commit is pushed, watch the exact-SHA macOS run to green with
    `/sase_monitor`.
  - If the mac is offline, say in the final report that the macOS targets are
    unverified.
- Compatibility: with an older bob, the held `.` gets an unchanged reply and replays
  literally. With an older Mac, the new bob alias still applies; only the Return hold is
  missing.

> [!decision] mac_hold = no Skip step 4 entirely and leave the hold sentence in the
> glossary strand as it is. Update only its alias bullet in step 5.

### 5. Memory (`memory_capture_alias`)

Use `/sase_memory_write`. In `sase/memory/glossary/capture-alias.md`:

- Change the bullet "`-` → `~` inside an `x=` past token (`x=2-` → `x=2~`); a spaced `-`
  stays literal." to cover both keys, for example "`-` or `.` → `~` inside an `x=` past
  token (`x=2-` → `x=2~`, `x=build1.` → `x=build1~`); a spaced `-` or `.` keeps its
  other meaning."
- When `mac_hold` is true, change "(`x`/`s`, and `-` in `x=`)" to "(`x`/`s`, and `-` or
  a glued `.` in `x=`)".

Then run `sase memory init` and `just docs-gen` so `AGENTS.md` and
`docs/reference/glossary.md` match.

## Verification (bob-cli)

- `just fmt`, `just lint`, `just test` (or `just check`), and `just docs-check` all
  pass.
- Manual check with the workspace build:
  - `capture-rewrite -f json --cursor 9 -- 'x=build1.'` returns `x=build1~` with alias
    key `.`.
  - `--cursor 4 -- 'x=~.'` returns `x=~~`.
  - `--cursor 8 -- 'x=#deep.'` stays unchanged.
  - `capture-parse 'x=build1.'` still names `BUILD1.`.

## Non-goals

- Teaching the alias through `sigil_alias_tip`. `PastSegment` stays untipped, as
  `alias_tip.rs` defers past-segment lessons.
- Any change to `=name` starts, the close part after the second `=`, chains, or the
  parse grammar for bare names.
- Retiring or changing the `-` alias.
