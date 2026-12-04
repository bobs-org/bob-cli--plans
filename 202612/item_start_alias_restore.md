---
tier: epic
title: 'Restore . → @ and \ → # at an empty capture-item start'
goal: At an empty capture-item start, `.` types `@` and `\` types `#` again, while
  `/` and `//` stay whole-draft Go To and every mid-line alias is unchanged, in bob-cli
  and in Bob Mac Capture's docs, tests, and escapes.
phases:
- id: bob
  title: 'bob-cli: item-start . types @ and \ types #'
  depends_on: []
  size: medium
  description: 'bob: swap the item-start dispatch so `.` reaches route_item_start
    and `\` reaches hash_item_start, flip the tip candidates, help, docs, and the
    tests pinning the crossed mapping, and bench the capture-rewrite lane.'
- id: mac
  title: 'Mac Capture: make the restored item-start aliases the default'
  depends_on:
  - bob
  size: medium
  description: 'mac: flip fake-bob, fixtures, tests, comments, and mounted docs to
    the restored default while keeping grammar-43 compatibility, add Ctrl+[ to the
    modifier-alias opener restore, and apply the tip_reset ledger branch.'
decisions:
  prepend_guard:
    ask: Should item-start `.` also type `@` in front of existing spaced text (`.
      Buy milk` -> `@ Buy milk`), as grammar 41 did?
    choices:
      strict: Both keys keep the empty-line guard; `. Buy milk` stays literal
      prepend: '`. Buy milk` becomes `@ Buy milk` unless routed; `\` stays empty-line-only'
    default: strict
    why: Symmetric, already implemented and tested, and four of five researchers chose
      it.
    answer: strict
  tip_reset:
    ask: Should Mac Capture reset the learning state of the two moved lessons so tips
      for their new keys show right away?
    choices:
      reset: Reset both moved lessons once when Bob proves a new key; small Swift
        ledger change
      natural: No ledger change; a fluent lesson's new-key tip waits for several Shift-typed
        misses
    default: reset
    why: Fluency keyed only by lesson id hides the tip exactly when the item-start
      `#` key moves.
    answer: reset
  memory_glossary:
    ask: Update glossary:capture-alias so its item-start bullets and escapes describe
      `.` → `@` and `\` → `#`?
    memory:
    - glossary:capture-alias
    default: true
    corrects: '`\` → `@` at an empty item start wherever a bare `@` opens route completion'
    answer: true
  memory_decision_record:
    ask: Add decision record capture-item-start-aliases-follow-their-keys to pin the
      item-start key contract?
    memory:
    - decisions:capture-item-start-aliases-follow-their-keys
    default: false
    answer: false
proposed_by: bbugyi200.athena.research.68.final.w0
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-04 12:46:02
status: done
bead_id: bob-cli-uf
---

- **PROMPT:** [prompts/202612/item_start_alias_restore.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/item_start_alias_restore.md)
- **BEAD:** [bob-cli-uf](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-uf/README.md)

# Restore `.` → `@` and `\` → `#` at an empty capture-item start

## Goal

On bob-cli master today, the two item-start capture aliases are crossed:

| Key | At an empty item start (today)             | After body text          |
| --- | ------------------------------------------ | ------------------------ |
| `.` | `#` (`hash_item_start`)                    | `@` (`route_after_text`) |
| `\` | `@` (`route_item_start`)                   | `%` (`directive_menu`)   |
| `/` | whole-draft Go To Tasks (`//` Go To Notes) | `#` (`hash_menu`)        |

`.` types a different sigil depending on where the caret is, and so does `\`. `.` is
already Bryan's `@` key: `route_after_text` gets 100–180 hits a week in the Mac
typing-tips ledger. `/` cannot be the item-start `#`, because whole-draft `/` and `//`
open Go To Tasks and Go To Notes (grammar 42 tried moving Go To and was reverted within
a day).

After this epic, at an empty capture-item start:

- **`.` types `@`** (`route_item_start`, key `.`) wherever a bare `@` would open route
  completion. So `.eat/` types `@eat/` again.
- **`\` types `#`** (`hash_item_start`, key `\`) wherever a bare `#` would open the
  task-type menu. So `\` `f` Tab types a type lead (`#fix Fix ▌`).
- `/` and `//` stay whole-draft Go To. Every mid-line alias is unchanged.

Mnemonic: `.` is `@` in every position, and the two slash keys type `#`. `/` does it
after text; `\` does it at an item start, the one position where Go To claims `/`.

This restores the mapping Bob shipped from Nov 29 to Dec 2 (`9b8ab39c` and `0b5ea0fd`,
epic `bob-cli-s0`). It is not a new design. Path dependence across three single-key
epics produced the crossed state: grammar 43 (`2cd09bff`, `bob-cli-tk`) gave `.` to `#`,
and `76cb3515` (`bob-cli-ud`) then put `@` on the leftover `\`. That epic, `bob-cli-ud`,
is already closed as superseded; this epic is its successor (see
[Epic disposition](#epic-disposition)).

Source research:
`research:202612/item_start_alias_restore/item_start_alias_restore__final.md`. It
consolidates five reports in the same directory. `__cld` has exact line numbers and the
census of failing tests from its prototype, `__gem` §5.1 has the full vector table, and
`__cdx` has the acceptance matrix. Read the final report before starting either phase.
Its line numbers are pinned to `76cb3515`. The only later commit (`2448cc67`, albums)
touches no capture file.

## Governing decisions

- `decisions:mac-capture-is-a-thin-client`: bob alone decides both aliases. The Mac
  applies bob's single edit natively, keys its escapes off bob's echoed `alias.key`, and
  keeps no alias table. bob lands first.
- `decisions:capture-sigils-say-where-what-how`: `@` still says where and a free `#`
  still names a type. Each alias fires only where bob's completion grammar opens `Route`
  or `TaskType`.
- `decisions:relation-equals-alias-and-flips` (precedent): aliases exist only while
  typing. `bob capture`, `capture-parse`, paste, and piped stdin keep the literal text.
- `decisions:capture-type-expansion-types-the-lead`: type leads now start from `\`. The
  lead and submit-guard contract does not change.
- `decisions:q-and-ctrl-bracket-mirror-esc`: Ctrl+[ must restore the item-start `.`
  opener just as Escape does. That is the Mac phase's Ctrl+[ fix.
- `decisions:capture-keystrokes-have-latency-budgets`: the lane is `capture-rewrite`.
  Its cost is unchanged in kind: one lexical tokenize plus one `completion_field_at`
  probe, with no vault I/O. `bob-cli-ud.1` measured about 5–6 ms p50. The `bob` phase
  benches before and after, and a regression over 20% blocks landing.
- `decisions:bob-cli-releases-ride-a-daily-train`: never edit `Cargo.toml` versions or
  `CHANGELOG.md`. **No `!`.** This is a rewrite-only change: the JSON shape, the alias
  ids, and the `alias.key` echo contract are unchanged, and clients follow the echoed
  key. The purely alias-layer commits `9b8ab39c`, `0b5ea0fd`, and `76cb3515` carried no
  `!`, and no tagged release ever shipped the crossed mapping.
- `decisions:decision-rules-are-read-at-planning-time`: these citations are the
  governing set.

## Behavior contract (bob `capture-rewrite --cursor`)

Both item-start lanes keep today's four-part proof:

1. `item_start_alias_position_ok`: only spaces or tabs precede the key on its physical
   line, and that line is `lines[0]` of its capture item. Scope is **item**: every item
   start, including later blank-line items and the item after a `@@route` line. Bullet
   markers and checkboxes are not stripped.
2. Only spaces or tabs follow the caret up to the end of the physical line. Child lines
   below are allowed.
3. The swapped sigil is not claimed by a wikilink (route lane) or other protected
   context.
4. `completion_field_at` on the candidate reports `Route` with replacement
   `(cursor, cursor)` for `@`, or `TaskType` with replacement `(start, cursor)` for `#`.

> [!decision] prepend_guard = prepend Only the `.` lane changes, and guard 2 does not
> apply to it. Item-start `.` → `@` also fires when a space follows the caret and title
> text comes after it (`. Buy milk` at cursor 1 → `@ Buy milk`), but never when the item
> is already routed (`alias_item_is_routed`). That prevents a duplicate route on
> `. Buy milk @cash`. A glued `.Buy milk` stays literal. `\` keeps all four guards. Docs
> must then describe the two keys separately rather than saying "at an empty item start"
> for both.

Expected vectors (byte offsets; in Rust `"\\"` is one backslash):

| Draft                                             | Cursor | Result                                                                                 |
| ------------------------------------------------- | ------ | -------------------------------------------------------------------------------------- |
| `.`                                               | 1      | `@`, alias `{route_item_start, ".", '@'}`, summary `Typed @ for .`, `at an item start` |
| `  .` / `\t.`                                     | 3 / 2  | `  @` / `\t@`                                                                          |
| `.` + `  ` / `.` + `\n- child`                    | 1      | `@  ` / `@\n- child`                                                                   |
| `Buy milk\n\n.`                                   | 11     | `Buy milk\n\n@` (later item)                                                           |
| `@@cash\n.`, `@@cash\n\n.`, `x\n\n.`              | end    | `@` wherever the swapped `@` opens `Route` (pin what bob proves)                       |
| `\`                                               | 1      | `#`, alias `{hash_item_start, "\\", '#'}`, summary `Typed # for \`, `at an item start` |
| `  \` / `\t\`                                     | 3 / 2  | `  #` / `\t#`                                                                          |
| `\` + `  ` / `\` + `\n- child`                    | 1      | `#  ` / `#\n- child`                                                                   |
| `Buy milk\n\n\`                                   | 11     | `Buy milk\n\n#` (later item)                                                           |
| `@@cash\n\`, `@@cash\n\n\`, `x\n\n\`              | end    | `#` wherever the swapped `#` opens `TaskType` (pin it)                                 |
| `.Buy milk`, `\Buy milk`, `\#fix`, `\ Buy milk`   | 1      | unchanged (key before title text)                                                      |
| `. Buy milk`                                      | 1      | unchanged (with `prepend_guard = prepend`: `@ Buy milk`)                               |
| `Buy milk\n.`, `Buy milk\n\`                      | end    | unchanged (continuation line)                                                          |
| `\\`, `..`                                        | 2      | unchanged (the Mac owns these escapes)                                                 |
| `- .`, `- [ ] .`                                  | end    | unchanged                                                                              |
| `Buy milk .` / `Buy milk @foo:bar .`              | end    | `@` (`route_after_text`) / `&` (`dependency`), unchanged                               |
| `Buy milk /`                                      | end    | `Buy milk #` (`hash_menu`), unchanged                                                  |
| `Buy milk \` / `- \`                              | end    | `%` (`directive_menu`), unchanged                                                      |
| `@eat.`, `x .`, `x\n- .`, `x=build1.`             | end    | `^`, `*`, `*`, `~`, unchanged                                                          |
| `/`, `//`, `/fix`                                 | end    | unchanged (Go To)                                                                      |
| template draft, no `--cursor`, record field value | —      | unchanged                                                                              |

Idempotence: rewriting `@` or `#` at cursor 1 returns `rule: None`.

**Typing tips** (`alias_tip.rs`, proved by running the forward rewrite):

- `CANDIDATES`: `'@' → ["."]` and `'#' → ["/", "\\"]` (keep `/` first). `'%'` stays
  `["\\"]`.
- A typed `@` at an empty item start (cursor 1, and the later-item draft) teaches
  `{route_item_start, keys: ["."], where: "at an item start"}`.
- A typed `#` there teaches `{hash_item_start, keys: ["\\"]}`.
- `Buy milk @` still teaches `["."]`, `Buy milk #` still teaches `["/"]`, and
  `Buy milk %` still teaches `["\\"]`.
- `@Buy milk` and `#Buy milk` at cursor 1 teach nothing.
- No tip may name the opposite key (`\` for `@`, `.` for `#`).

**Mac escapes** (already implemented at Mac `afe398d`; the `mac` phase promotes their
tests to current-default coverage):

- `.` → `@`: Undo restores `.`. A fast second `.` (350 ms) types one literal `.`. Space,
  Escape, or (after the `mac` phase) Ctrl+[ on the still-empty route list restores `.`.
- `\` → `#`: Undo restores `\`. A second `\` at any speed, even before bob replies,
  leaves one literal `\`, so `\\#fix` types `\#fix`. Space, Escape, or Ctrl+[ on the
  still-empty type menu restores `\`.

**What does not change:** the alias ids `route_item_start` and `hash_item_start`. They
name a position and a sigil, not a key. Also unchanged: `GRAMMAR_REVISION` (stays 43),
the `capture-rewrite` schema, `capture-parse`, `bob capture`, and every mid-line alias.
`expand_directive_alias` already refuses a line-start `\`, so `\` → `#` and `\` → `%`
never overlap.

## Phase `bob` — bob-cli (size medium)

Edit forward from HEAD. **Do not `git revert 76cb3515`.** That commit also holds the
unrelated pandoc tempdir flake fix in `src/native/highlights_ref/callouts.rs`.

1. **Dispatch** in `src/native/capture_language/rewrite.rs`, `expand_sigil_alias`:
   - The `\` arm calls `expand_item_start_hash_alias(raw_text, start, cursor, "\\")`,
     then `.or_else(|| expand_directive_alias(..))`.
   - The `.` arm calls `expand_item_start_route_alias(raw_text, start, cursor, ".")`
     where it calls the hash lane today. Keep it after the record-field, past-segment,
     Work Log star, and block-ID lanes, and before the routed/unrouted route/dependency
     fallbacks.
   - Give `expand_item_start_route_alias` a `key: &str` parameter for its stamp, as
     `expand_item_start_hash_alias` already has. Factoring the shared guards into one
     helper is optional, and only if neither lane's behavior changes.
   - With `prepend_guard = prepend`, apply the `.`-lane guard change described in the
     callout above.
2. **Tips**: update `CANDIDATES` and the `RouteItemStart` / `HashItemStart` doc comments
   in `src/native/capture_language/alias_tip.rs`.
3. **Stale prose in source**: update the doc comments on `expand_sigil_alias`,
   `item_start_alias_position_ok` (it says "`.`"; make it "the key"), both item-start
   helpers, `expand_hash_alias`'s trailing `\` paragraph, `expand_directive_alias`,
   `RewritePolicies`, and the grammar-43 sentence in the `GRAMMAR_REVISION` comment in
   `capture_language/mod.rs`. That sentence should say the item-start keys are
   rewrite-only and are now `.` → `@` and `\` → `#`, with no revision bump.
4. **CLI help**:
   - `src/native/capture_rewrite.rs`: the Sigil alias paragraph (`.` at an empty item
     start becomes `@`; `\` there becomes `#`; a line-start `\` never becomes `%`), the
     Typing tips key list (`'.' for '@'`, `'/' or '\\' for '#'`), and the `-c 1 -- '\'`
     / `-c 1 -- '.'` examples.
   - `src/native/capture_parse.rs:218`: "At an empty task-item start, `.` types `@` and
     `\` types `#`; `/` is not an item-start alias."
5. **Docs**, changing only claims that become false:
   - `docs/capture.md`: the Type leads paragraph (open the menu with `\`), the Records
     sentence at about line 7544 (`.eat/` starts the route without Shift), the
     grammar-43 note, and the Sigil alias and Typing tips sections of
     `bob capture-rewrite`.
   - `docs/reference/capture-syntax.md`: the `#` picker and `@` route editor-alias
     sentences, and the `\#fix` note (type `\\#fix`, or Undo the `#`).
   - `docs/reference/compatibility.md:73`: the grammar-43 sentence "An empty task-item
     start's `.` types `#`" becomes history. Say that the item-start alias keys are
     rewrite-only, name today's keys, and point to the Sigil alias section.
   - Then run `just docs-gen` to regenerate `docs/reference/cli/*.md`.
   - Grep `docs/` and `src/` for `route_item_start`, `hash_item_start`, "item start",
     `\eat/`, "teaches", and "never becomes `#`". Mounted `docs/reference/mac-capture/`
     pages are not edited here; the `mac` phase edits them at their source.
6. **Tests**:
   - Flip the 11 tests that pin today's mapping, enumerated in `__cld`:
     - unit tests in `src/native/capture_language/tests/alias_tip.rs` and
       `tests/rewrite.rs`, including the tail of
       `rewrite_draft_keeps_record_field_values_literal`;
     - CLI tests in `tests/cli/capture/rewrite.rs`.
   - Rename any test whose name would now lie, for example
     `rewrite_draft_expands_item_start_backslash_route_alias`,
     `rewrite_draft_expands_item_start_dot_hash_alias`,
     `rewrite_draft_never_uses_backslash_as_the_item_start_hash_alias`,
     `item_start_at_teaches_backslash_not_dot`, and the two
     `capture_rewrite_json_expands_*` item-start tests.
   - Cover every row of the vector table, the tip bullets, and both idempotence checks,
     including the single- and double-newline `@@cash` forms for both keys.
   - Keep every literal and boundary vector that exists today.
7. **Memory**: apply only the accepted memory branches in [Memory](#memory).
8. **Bench**: run `scripts/dev/bench_capture` on athena release builds of the base
   commit and the change, in both binary orders:
   - `rewrite-alias` (draft `.`, which now measures `route_item_start` instead of
     `hash_item_start`);
   - `parse-plain` as a control;
   - an item-start `\` rewrite timed on both binaries (a short loop or hyperfine is
     fine).

   Put the p50/p95 table in the commit body. A regression over 20% blocks landing. These
   athena numbers are floors, not Mac acceptance.

9. **Gates**: `just fmt`, `just docs-check`, `just lint`, `just test`. Run the long ones
   through `/sase_monitor`.
10. **Commit**:
    `feat(capture): type @ from an item-start dot and # from an item-start backslash`.
    No `!`, no grammar bump, no `Cargo.toml` or `CHANGELOG.md` edits. The body states
    that `route_item_start`'s key returns to `.` and `hash_item_start`'s to `\`, and
    carries the bench table.

Acceptance:

- `cargo run -- capture-rewrite -c 1 -f json -- '.'` returns `@` stamped
  `route_item_start`/`.`.
- `-c 1 -f json -- '\'` returns `#` stamped `hash_item_start`/`\`.
- The vector table and tip bullets are pinned by tests, and all gates are green.

## Phase `mac` — Bob Mac Capture (size medium; depends on `bob`)

Open the repo with `/sase_repo` (`bob-mac-capture`) and read its `AGENTS.md`. No Swift
logic is needed for the restore itself: Mac `afe398d` already accepts both restored
aliases with all their escapes. This phase makes them the documented, tested default.

1. **Preflight**: confirm Mac `origin/master` has no `bob-cli-ud.2` work. That work
   widened `hashAliasLiteralArm` and the `HashAliasProbe` fast path to accept `@`.
   Master was `afe398d` with none of it at planning time. If any has landed since,
   revert only that widening.
2. **Keep grammar-43 compatibility**:
   - Keep `(".", "#")` in `modifierAliasOpeners` and `"#"` in `expectedSigils` for `.`.
   - Keep the `hash_item_start` restore keyed off bob's echoed `alias.key`.
   - Add no alias table in Swift.
3. **Ctrl+[ parity** (`decisions:q-and-ctrl-bracket-mirror-esc`):
   - Make `relationEqualsOpenerRestoreCommand` in `CaptureKeyCommandRouter.swift`, and
     the matching modifier-alias arm filter in `CapturePanelController.swift`, accept
     `KeyCode.leftBracket` with modifiers exactly `.control`, as
     `hashItemStartOpenerRestoreCommand` already does. Space and Escape still require
     empty modifiers.
   - This covers every modifier-alias opener (`.`, `=`, `;`, `,`), not just the item
     start.
   - Add tests: Ctrl+[ on the empty route list from item-start `.` restores `.`, and a
     non-item-start opener restores its key too.
4. **fake-bob and fixtures**:
   - Flip `Tests/Fixtures/fake-bob` so its default answers like current bob: item-start
     `.` → `@` (`route_item_start`), item-start `\` → `#` (`hash_item_start` keyed `\`),
     and the matching tips.
   - Replace `FAKE_BOB_GRAMMAR_41_ITEM_START=1` with an opt-in grammar-43 switch, where
     `.` → `#` and `\` stays literal. Keep one compatibility test on that switch.
   - Regenerate the item-start `capture-rewrite` fixtures from a bob built at or after
     the `bob` phase commit (`cargo run -- capture-rewrite …` in bob-cli, never the
     installed `bob`, which lags master), and confirm they match the existing "older
     Bob" fixtures.
5. **Tests**:
   - Promote the "older Bob" cases in `CaptureDotRouteAliasTests` and
     `CaptureHashAliasTests` to current-default coverage, renaming labels that would
     lie:
     - `.eat/`;
     - fast `..` typing a literal `.`;
     - Space/Escape restore of `.`;
     - any-speed `\\` typing `\`, and `\\#fix` typing `\#fix`;
     - Space/Escape/Ctrl+[ restore of `\`;
     - `\` `f` typing the type lead.
   - Update `CaptureAliasTipDecodingTests` and `CaptureAliasTipPanelTests` as needed.
6. **Comments and labels**: flip the "older Bob only" framing:
   - in `Sources/CaptureCore/CaptureAliasTip.swift`: `routeItemStart` is current with
     key `.`; `hashItemStart` is `\` on current bob and `.` on grammar-43 bob before the
     restore;
   - in `CapturePanelModel.swift`: the comments near `modifierAliasOpeners` and the hash
     item-start restore arm.
7. **Docs** (mounted into bob's site):
   - `docs/keyboard.md`: the `.`, `..`, `\ or /`, and Escape/Ctrl+[ rows. Fix the claim
     that a line-start `\` stays literal.
   - `docs/capture-panel.md`.
   - `docs/typing-tips.md`: the lesson table, the fading section, and the compatibility
     table. That table currently lumps "43 or newer" together; split its rows by
     behavior:
     - grammar ≤41 and current bob: `.` → `@`, `\` → `#`;
     - grammar 43 before `76cb3515`: `.` → `#`, `\` literal;
     - `76cb3515` only: `.` → `#`, `\` → `@` with no `\\` escape. Upgrade bob.
   - `docs/protocol.md`, `docs/task-pickers.md` (a blank-draft `\` now types `#`), and
     `docs/relationship-pickers.md`.
   - Run the docs check the repo's `AGENTS.md` names.
8. **Typing-tips ledger**: with `tip_reset = reset`, add the ledger change below.
   Otherwise change nothing in the ledger.

> [!decision] tip_reset = reset
>
> - Give each `AliasTipLessonState` an optional recorded key, decoded with
>   `decodeIfPresent` so older ledgers still load.
> - Bob proves a lesson's key in two places: a forward alias's echoed `alias.key`, and a
>   tip's `keys`. When a proven key differs from the recorded one, reset that lesson's
>   learning state (recent window, fluency, gap, tips shown, misses since tip) to a
>   fresh lesson's, then record the new key.
> - Never touch the lesson's weekly hit and miss history or any other lesson.
> - A missing recorded key counts as a change only for `route_item_start` and
>   `hash_item_start`, the two lessons whose keys this epic moves. Every other lesson
>   just records its key.
> - The reset therefore happens when the new mapping is actually observed, whichever of
>   bob and the Mac upgrades first. It is never inferred from a grammar revision.
> - Tests:
>   - an already-fluent persisted ledger starts teaching the moved key;
>   - unrelated lessons and weekly history stay intact;
>   - a repeated observation of the same key does not reset again.
>
> Document the behavior in `docs/typing-tips.md`.

9. **Gates** per the Mac `AGENTS.md`:
   - `just portable-check`.
   - A best-effort scratch compile on the Mac for every touched `Sources/BobMacCapture*`
     or `Tests/BobMacCapture*` file (`bundle.sh` plus `just typecheck-tests`; never in
     Bryan's checkout). If the Mac is offline, say the macOS targets are unverified.
   - `Scripts/macos-ci-check` before landing.
   - After pushing, watch the exact-SHA macOS CI run to green with `/sase_monitor`.
   - Never close the phase while its macOS Build is unverified.
10. **Commit**: `feat(mac-capture): document and test item-start . for @ and \ for #`
    (no `!`; grammar-43 bob keeps working).

Acceptance:

- Fixtures regenerated from the new bob drive the default tests.
- Every escape listed in the behavior contract is pinned, including Ctrl+[ on the `.`
  opener.
- The mounted docs no longer claim item-start `.` types `#` or that a line-start `\` is
  literal.
- macOS CI is green on the exact pushed SHA.

## Version skew

| bob                           | Mac               | Behavior                                                                                      |
| ----------------------------- | ----------------- | --------------------------------------------------------------------------------------------- |
| after `bob`                   | `afe398d` (today) | Full parity, except Ctrl+[ on the `.` route opener, which awaits `mac`                        |
| after `bob`                   | after `mac`       | Full parity                                                                                   |
| grammar 43 before `76cb3515`  | after `mac`       | `.` → `#` with all escapes (opener kept); `\` literal                                         |
| `76cb3515` (crossed)          | any               | `\` → `@` with no `\\` escape: the state this epic retires; upgrade bob                       |
| installed `bob` (lags master) | any               | Whatever that build shipped. Verify which bob the Mac talks to before judging escapes by hand |

## Epic disposition

`bob-cli-ud` and `bob-cli-ud.2` are already CLOSED as superseded, and `bob-cli-ud.1`
stays CLOSED (done). Do not reopen or re-close them. Re-closing is a no-op, and a
conflicting reason is refused. When landing, the land agent adds
`sase bead note bob-cli-ud` naming this epic as the successor that restores `.` → `@`
and `\` → `#`.

## Memory

> [!decision] memory_glossary In `sase/memory/glossary/capture-alias.md`, via
> `/sase_memory_write`:
>
> - Replace the `.` → `#` item-start bullet with `.` → `@` at an empty item start
>   wherever a bare `@` opens route completion (`.` → `@`, `.eat/` → `@eat/`). Only
>   spaces or tabs may follow it on that line (adjust if `prepend_guard = prepend`), and
>   a continuation line or a dot before title text stays literal.
> - Replace the `\` → `@` bullet with `\` → `#` at an empty item start wherever a bare
>   `#` opens the task-type picker (type leads).
> - In the `\` → `%` bullet: "Never at a line start (an empty item start types `#`)".
> - In the escape sentence: "a second `\` after the item-start `#` leaves one `\`, so
>   `\\#fix` types `\#fix`", and "the item-start `.` restores `.`" on Space/Escape.
>
> Then run `sase memory init` and `just docs-gen`, which regenerates
> `docs/reference/glossary.md`. Done in phase `bob`.

> [!decision] memory_decision_record Write
> `sase/memory/decisions/capture-item-start-aliases-follow-their-keys.md` in phase `bob`
> via `/sase_memory_write`, in the house record shape, with these sections:
>
> - **Applies to:** bob-cli capture-rewrite and Bob Mac Capture.
> - **Claim:** whole-draft `/` and `//` are Go To. At an empty capture-item start (item
>   scope), `.` types `@` wherever route completion opens and `\` types `#` wherever the
>   type menu opens. After text, `.` → `@`/`&`, `/` → `#`, and `\` → `%` are unchanged.
> - **Why:**
>   - `.` is the where-family key and the ledger's strongest habit.
>   - Grammar 43's "rarely uses item-start `@`" premise fell to record routes within a
>     day.
>   - `\` mirrors `/` and covers exactly the position Go To claims.
>   - The Mac already supports every escape.
> - **Rejected:**
>   - the crossed `bob-cli-tk` plus `bob-cli-ud` layout;
>   - `\` as Go To (`bob-cli-sz`);
>   - no item-start `#` alias;
>   - `/` as the item-start `#` (grammar 42);
>   - a third key, or configurable mappings.
> - **Cost:**
>   - the more frequent item-start sigil (`#`, about 6:1 in W49) gets the farther key;
>   - `\` stays split by position;
>   - literal `\\#fix` and fast-`..` escapes.
> - **Reopens when:**
>   - `hash_item_start` misses stay at or above 30% two weeks after landing;
>   - empty-draft type-first capture is measured dominant;
>   - Go To leaves `/`;
>   - the keyboard layout changes.
> - **Evidence:** this plan and the final research report.
>
> Run `sase memory init` afterwards.
