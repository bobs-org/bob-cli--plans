---
tier: epic
title: Type @ from an item-start backslash
goal: 'In Bob Mac Capture, an unshifted `\` typed at an empty capture-item start becomes
  `@` and opens route completion, so `\eat/` starts a record route. A second `\` or
  Undo puts the literal backslash back, and a typed `@` there teaches `\`.

  '
decisions:
  scope:
    ask: Where should an unshifted `\` type `@`?
    choices:
      item: At every empty capture-item start, like the item-start `.` → `#` alias
      draft: Only at the draft's first item; `\` at later blank-line items stays literal
    default: item
    why: Matches the item-start `.` alias, and one draft can edit several record notes
    answer: item
  memory_glossary:
    ask: Update the Capture Alias glossary strand with the item-start `\` → `@` alias
      and its escapes?
    memory:
    - glossary:capture-alias
    default: true
    corrects: Never at an item start, glued to a word, or after another `\`.
    answer: true
phases:
- id: bob_alias
  title: 'bob-cli: item-start backslash types @'
  depends_on: []
  size: medium
  description: 'bob_alias: add the `\` → `@` rewrite at an empty item start with alias
    id `route_item_start` and its tip, then update help, docs, the glossary strand,
    and tests, bench the rewrite lane, and land on bob-cli.'
- id: mac_escape
  title: 'Mac Capture: double-backslash escape and docs for the @ alias'
  depends_on:
  - bob_alias
  size: small
  description: 'mac_escape: widen the same-key literal arm and the fast probe so a
    second `\` after `\` → `@` restores `\`, refresh the fixtures, tests, and mounted
    docs, and land after macOS CI.'
proposed_by: bbugyi200.athena.1jz
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-04 09:34:19
status: wip
bead_id: bob-cli-ud
---

- **PROMPT:** [prompts/202612/backslash_item_start_route_alias.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/backslash_item_start_route_alias.md)
- **BEAD:** [bob-cli-ud](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-ud/README.md)

# Type `@` from an item-start backslash

## Goal

Today, on bob-cli master (grammar 43), a `\` at an empty capture-item start stays
literal. `capture-rewrite` returns `rule: None` for `-c 1 -- '\'`. Mac Capture's docs
say this is on purpose: "A `\` at an empty item start stays literal, so a draft can
start with `\#fix`". To start a route you type Shift-2 for `@`. Record-note captures
always start that way (`@eat/ramen_nagi`), so Bryan wants an unshifted key for it.

After this epic:

- **`\` at an empty item start becomes `@`**, wherever a bare `@` there would open route
  completion. `\eat/` therefore types `@eat/`, and the album's `/` stays literal as it
  does today.
- **Every other `\` behavior is unchanged.**
  - `\` → `%` still fires where the directive menu opens (`Buy milk \`, `- \`).
  - A `\` typed in front of existing title text stays a literal escape (`\#fix`).
  - So does a `\` on a continuation line or after another `\`.
  - Pasted text, `bob capture`, and `capture-parse` keep every `\` literal.
- **Escapes:**
  - Undo restores `\`.
  - A second `\`, typed at any speed, leaves one literal `\` and closes the route list.
    So `\\#fix` still types `\#fix`.
- **Tip:** a typed `@` at an empty item start teaches `\`.

This brings back an item-start `@` alias, which grammar 43 retired along with its
`route_item_start` id when it handed the item-start `.` to `#`. This time the key is
`\`, which has not aliased at item starts since grammar 43. No other key's meaning
changes.

## Governing decisions

- `decisions:mac-capture-is-a-thin-client`: bob alone decides where `\` becomes `@`. The
  Mac applies bob's single edit natively and keeps no alias table. bob lands first.
- `decisions:capture-sigils-say-where-what-how`: `@` still says where. The alias types a
  free `@` only where bob's completion grammar opens route completion.
- `decisions:relation-equals-alias-and-flips` (precedent): aliases exist only while
  typing. `bob capture`, `capture-parse`, paste, and stdin keep a literal `\`.
- `decisions:capture-keystrokes-have-latency-budgets`: the affected lane is
  `capture-rewrite`. An item-start `\` used to return early. It now runs one lexical
  tokenize plus one `completion_field_at` probe, the same cost as the item-start `.`,
  with no vault I/O. `bob_alias` benches the lane before and after.
- `decisions:bob-cli-releases-ride-a-daily-train`: never edit `Cargo.toml` versions or
  `CHANGELOG.md`. This change is not breaking: the JSON shape is unchanged, and the
  `route_item_start` id is one the Mac lesson map already knows. That matches the
  earlier item-start alias commits (`9b8ab39c`, `0b5ea0fd`), which carried no `!` and no
  grammar bump.
- `decisions:decision-rules-are-read-at-planning-time`: these citations are the
  governing set.

## Behavior contract

**Rewrite (bob `capture-rewrite --cursor`).** The new lane is
`expand_item_start_route_alias`, in `src/native/capture_language/rewrite.rs`. It fires
only when all four guards hold:

1. `item_start_alias_position_ok(raw_text, start)` holds: only spaces or tabs come
   before the key on its physical line, and that line is `lines[0]` of its capture item.
2. Only spaces or tabs follow the caret up to the line end.
3. The swapped `@` is not inside a wikilink field (`wikilink_claims`).
4. `completion_field_at(&candidate, cursor)` reports context `Route` with
   `replacement == (cursor, cursor)`.

> [!decision] scope = draft

With `draft`, a fifth guard also applies: the item holding `start` must be
`split_capture_draft(raw_text).items[0]`. A later blank-line item's `\` then stays
literal, and every doc and help sentence says "at the start of the draft" instead of "at
an empty item start".

The stamp is
`AliasStamp::new(AliasId::RouteItemStart, "\\", '@').at("at an item start")`, so the
summary reads `Typed @ for \`. The caret stays where it is.

The `\` arm of `expand_sigil_alias` becomes `expand_item_start_route_alias(..)`, then
`.or_else(|| expand_directive_alias(..))`. The two guards cannot both match, because
`expand_directive_alias` already refuses any `\` that has only whitespace before it on
its line. Put the item-start lane first anyway, and say so in the doc comment.

Factoring a shared helper with `expand_item_start_hash_alias` is optional. Do it only if
neither function's behavior changes.

Expected vectors (byte offsets; in Rust, `"\\"` is one backslash):

| Draft                         | Cursor | Result                                               |
| ----------------------------- | ------ | ---------------------------------------------------- |
| `\`                           | 1      | `@`, alias `{route_item_start, "\\", '@'}`           |
| `  \` / `\t\`                 | 3 / 2  | `  @` / `\t@`                                        |
| `\` + `  ` (spaces after)     | 1      | `@  `                                                |
| `\` + `\n- child`             | 1      | `@\n- child`                                         |
| `Buy milk\n\n\`               | 11     | `Buy milk\n\n@` (with `scope = draft`: unchanged)    |
| `@@cash\n\n\`, `x\n\n\`       | end    | `@`, wherever the swapped `@` opens `Route` (pin it) |
| `\Buy milk`, `\#fix`          | 1      | unchanged (escape before title text)                 |
| `Buy milk\n\`                 | 10     | unchanged (continuation line)                        |
| `\\`                          | 2      | unchanged                                            |
| `- \`                         | 3      | `- %` (directive alias, unchanged)                   |
| `Buy milk \`                  | 10     | `Buy milk %` (unchanged)                             |
| `.`                           | 1      | `#`, `hash_item_start` (unchanged)                   |
| template draft, no `--cursor` | —      | unchanged                                            |

The output is idempotent: rewriting `@` at cursor 1 returns `rule: None`.

**Alias id and tip** (`src/native/capture_language/alias_tip.rs`):

- Re-add `RouteItemStart => "route_item_start"`, documented as "`\` -> `@` at an empty
  item start". Keep the id: the wire id names the alias's position and sigil, not its
  key, the same way `hash_item_start` kept its id when its key moved from `\` to `.`.
  The Mac lesson map already lists `route_item_start` with the completion-list host.
- Make `tipped()` return `true` for it.
- `CANDIDATES` for `@` becomes `&[".", "\\"]`.
- Tip vectors:
  - a typed `@` at an empty item start (`-c 1 -- '@'`, and the later-item draft) proves
    `{id: route_item_start, sigil: '@', keys: ["\\"], where: "at an item start"}`;
  - `Buy milk @` still teaches `["."]` (`route_after_text`);
  - an `@` before title text (`@Buy milk`, cursor 1) teaches nothing;
  - `#` at an item start still teaches `["."]`;
  - `Buy milk %` still teaches `["\\"]`.

**Mac Capture.**

- An item-start `\` goes to bob as it does today; the Mac sends every `\` keystroke. Bob
  answers `@`, and the Mac applies the edit natively and requests completion, so the
  route list opens.
- A second `\`, slow or fast (before bob replies), replaces the `@` with one literal `\`
  and closes the list. This reuses the existing `CaptureHashAliasArm` literal arm and
  the `HashAliasProbe` fast path. Today both accept only an edit whose replacement is
  `#` or `%`; they must also accept `@`.
- Undo restores `\`.
- The tip shows on the first frame of the route list through the existing
  `route_item_start` lesson.

**Version skew.**

- **New bob, today's Mac:** the alias fires, the route list opens, Undo works, and the
  tip shows. A second `\` leaves `@\` until `mac_escape` lands.
- **Older bob, new Mac:** an item-start `\` stays literal, as it does today. A bob from
  grammar 41 or earlier still sends `route_item_start` for an item-start `.`, and that
  lesson keeps working.

## Phase `bob_alias`

Work in the bob-cli workspace. First read the `docs` and `cli_rules` reference memory
(`sase memory read docs.md cli_rules.md -r "<why>"`) and the glossary strand
(`sase memory read glossary:capture-alias -r "<why>"`).

1. **Rewrite.** Implement the contract above in `rewrite.rs`.
   - Add `expand_item_start_route_alias` and wire it into the `\` arm.
   - Update the doc comments that the change makes stale:
     - `expand_sigil_alias`;
     - `expand_directive_alias`, whose comment says a line-start `\` "keep[s] their
       escape" — that now holds only before title text or on continuation lines;
     - `expand_hash_alias`, whose trailing paragraph is about `\`;
     - the `RewritePolicies` doc comment, which lists which aliases need no policy.
   - The new lane must do no vault I/O. Confirm that no preflight in
     `src/native/capture_rewrite.rs` (`req_marker_…`, `drawer_marker_…`,
     `bullet_sigil_…`, `slash_route_…`) starts reading for a `\` key.
2. **Alias id and tip.** Implement the `alias_tip.rs` contract. The
   `AliasId::ALL`-driven tests then cover the new id automatically.
3. **CLI help** (`src/native/capture_rewrite.rs`).
   - In the Sigil alias paragraph, add one sentence after the `\` → `%` sentences: at an
     empty item start, `\` becomes `@` where the swapped `@` opens route completion;
     spaces or tabs may follow the caret; a continuation line or a `\` before existing
     title text stays literal, so `\#fix` keeps its escape.
   - Change "A '\' at a line start does not become '%'" so it still reads true next to
     the new sentence.
   - In the Typing tips paragraph:
     - the candidate list becomes `'.' or '\' for '@'` (keep `'.'` for `^` and `&`);
     - add "A typed '@' at an empty item start teaches '\'".
   - Add the example `bob capture-rewrite -c 1 -f json -- '\'`.
4. **Stale capture-parse help** (adjacent fix in `src/native/capture_parse.rs`). The
   long help still describes grammar 42: a whole-draft `\` token as `task_goto` ("This
   includes a lone escaped sigil such as `\#fix`") and `\\` as `note_goto`. The code
   (`tokens.rs` `task_goto_query_token` / `note_goto_query_token`) claims `/` and `//`.
   This is false today, and it would contradict the new alias.
   - Restore grammar 41's `/` and `//` sentences from
     `git show a5d1823b^:src/native/capture_parse.rs`.
   - Make sure the whole-draft `@route^id` `task_goto` sentence that sat between them is
     still in the help somewhere; restore it if the grammar-42 edit dropped it.
5. **Docs.** Change only claims that become false, plus one line in the records guide.
   - `docs/capture.md`:
     - In the `bob capture-rewrite` Sigil alias text, the "Typing `\` never becomes
       `#`…" paragraph gains the item-start `@` rule. It also states the lesson id
       `route_item_start` with `key: "\\"`, and that Undo or a second `\` in the editor
       restores the backslash. The "backslash at a line start does not become `%`"
       sentence stays.
     - In the Typing tips paragraph: the candidate keys become `.` or `\` for `@`, the
       tipped-id list gains `route_item_start`, and the closing sentence says `\` types
       `@` at an empty item start.
     - In the "Record notes" guide section, next to the existing Mac Capture `@eat/`
       sentence, add: "In Bob Mac Capture, `\` at an empty item start types `@`, so
       `\eat/` starts the route without Shift."
   - `docs/reference/capture-syntax.md`:
     - the Block IDs editor-alias sentence (add item-start `\` → `@`);
     - the `#hash-picker` section's "`/` and `\` do not alias at a line start" (now only
       `/`; `\` types `@` at an empty item start);
     - the whole-draft `\#fix` escape example (note that in the editor you type
       `\\#fix`, or Undo the `@`);
     - one sentence under `@route` (`#at-route`).
   - Grep `docs/` and `src/` (outside the mounted `docs/reference/mac-capture/`, which
     `mac_escape` owns) for other claims that an item-start or line-start `\` stays
     literal or that `route_item_start` is retired, and fix them. Docs must not name
     bead IDs.
   - Run `just docs-gen`.
6. **Tests.**
   - `src/native/capture_language/tests/rewrite.rs`: every row of the vector table,
     including idempotence, plus the template-draft and no-cursor cases.
   - `src/native/capture_language/tests/alias_tip.rs`: every tip vector.
   - `tests/cli/capture/rewrite.rs`: the JSON for `-c 1 -- '\'`, including `alias.id`,
     `key`, `sigil`, and the cursor; the later-item vector; the tip on `-c 1 -- '@'`;
     and the unchanged `- \` → `- %` and `Buy milk \` → `%`.
   - The existing `\#fix` capture tests must pass unchanged.
7. **Memory.**

   > [!decision] memory_glossary

   Use `/sase_memory_write`.
   - In `sase/memory/glossary/capture-alias.md`:
     - add a bullet: `\` → `@` at an empty item start wherever a bare `@` opens route
       completion (`\` → `@`, `\eat/` → `@eat/`); only spaces or tabs may follow it on
       that line; a continuation line or a backslash before title text stays literal;
     - in the `\` → `%` bullet, "Never at an item start" becomes "Never at a line start
       (an empty item start types `@`)";
     - in the escape list, note that a second `\` after the item-start `@` leaves one
       `\` (`\\#fix` types `\#fix`).
   - Then run `sase memory init` and `just docs-gen`, which regenerates
     `docs/reference/glossary.md`.

8. **Bench and gates.**
   - On athena, build release binaries for the base SHA and for the change.
   - Run `scripts/dev/bench_capture` for the `rewrite-alias` lane (draft `.`) and
     `parse-plain`, in both binary orders.
   - Time `bob capture-rewrite -c 1 -f json -- '\'` on both binaries the same way. For
     example, point a local, uncommitted `REWRITE_DRAFT` at `\`, or use an equivalent
     60-run loop.
   - A budget miss, or a regression over 20% on either draft, blocks landing.
   - Run `just fmt` and `just docs-check`, then `just lint` and `just test` through
     `/sase_monitor`. A failure that also fails at the base SHA belongs to its owner:
     record it with `/sase_new_task`, and do not fix it here.
   - Commit as `feat(capture): type @ from an item-start backslash`. In the body,
     include the bench table and say that `route_item_start` returns with key `\`.

## Phase `mac_escape`

Depends on `bob_alias`. Open bob-mac-capture with `/sase_repo`, read its `AGENTS.md`,
and rebase onto the latest `origin/master`.

1. **Literal arm and fast probe** (`Sources/BobMacCapture/CapturePanelModel.swift`).
   - Where `applyCaptureRewrite` creates `hashAliasLiteralArm`, the guard is
     `(edit.replacement == "#" || edit.replacement == "%")` with trigger `\` or `/`.
     Also accept `@` when the trigger is `\`.
   - Make the same change in `applyHashAliasProbeRewrite`'s guard.
   - Update the `CaptureHashAliasArm` field comments (`sigil`: `#`, `%`, or `@`).
   - Keep the `hash_item_start` restore arm and the `.` openers unchanged.
   - Do not add Space or Escape restores for the route list: `\` → `%` has none, and the
     route list keeps its usual keys.
2. **Lesson map** (`Sources/CaptureCore/CaptureAliasTip.swift`). Rewrite the
   `routeItemStart` comment: an item-start `\` types `@` on current bob, and an
   item-start `.` did so on bob grammar 41 and earlier. The id and host stay as they
   are.
3. **Fixtures and tests.**
   - Regenerate the item-start fixtures from a bob built in a bob-cli checkout at or
     after the `bob_alias` commit (`cargo run -- capture-rewrite …`). The installed bob
     may predate it. That covers:
     - `\` at a blank draft and at a later item;
     - the `@` tip with `keys: ["\\"]`;
     - any `fake-bob` cases.
   - In `CaptureHashAliasTests` / `CaptureHashAliasDoubleTapTests`, cover:
     - blank `\` → `@` with route completion requested;
     - a slow second `\` → `\` with the list closed;
     - a fast `\\` before bob replies → one `\`;
     - `\\#fix` → `\#fix`;
     - Undo → `\`;
     - `Buy milk \` → `%` with its double-tap unchanged;
     - an older-bob fixture where an item-start `\` stays literal.
   - In `CaptureAliasTipPanelTests` (and the decoding tests), cover the
     `route_item_start` tip with key `\` on the route list.
   - Use bounded async waits only.
4. **Docs.** These are mounted into bob's site.
   - `docs/keyboard.md`:
     - the `\\ or /` row (item-start `\` → `@`, with the same-key double-tap);
     - the "A `\` at an empty item start stays literal, so a draft can start with
       `\#fix`" sentence becomes "types `@`; a second `\` leaves one literal, so
       `\\#fix` starts a draft with `\#fix`".
   - `docs/capture-panel.md`:
     - the alias paragraph's `\` sentences;
     - "it holds a second only when that rewrite is `#` or `%`" (add `@`).
   - `docs/typing-tips.md`:
     - the `route_item_start` row: key `\`, phrase "at an item start", and a note that
       older bob sent it for `.`;
     - the hit list;
     - the Compatibility table, with the skew above.
   - `docs/protocol.md`, if it lists rewrite aliases.
   - Run bob-cli's `just docs-check` from a bob-cli workspace.
5. **Verify and land** per `AGENTS.md`. Never land uncompiled Swift.
   1. Run `just portable-check`.
   2. If the mac answers SSH, compile a scratch copy there and delete it afterwards.
   3. Run `Scripts/macos-ci-check` through `/sase_monitor` once the runner is idle.
   4. Commit as `feat(mac-capture): restore backslash after the item-start @ alias`.
   5. Push. Then watch the exact-SHA macOS run with `/sase_monitor`. A failure that also
      fails at the parent belongs to its owner; fix a new one forward.
   6. Check in the real app, if available, that a normal-speed `\eat/` keeps `@eat/`.

## Out of scope

- Space, Escape, or Ctrl+[ restores on the route list that `\` opens.
- Any change to `- \` (still `%`), to `.`, `/`, or `\` → `%` aliases, or to
  `bob capture` and `capture-parse` semantics.
- A grammar revision bump. The change is rewrite-only, and no Mac behavior gates on it.

## Acceptance

- `bob capture-rewrite -c 1 -f json -- '\'` returns text `@`, rule `expand_sigil_alias`,
  cursor 1, and `alias {id: route_item_start, key: "\\", sigil: "@"}`.
- `printf 'Buy milk\n\n\\' | bob capture-rewrite -c 11 -f json` gives `Buy milk\n\n@`.
  With `scope = draft`, it is unchanged.
- These stay as they are: `'\Buy milk'` and `'\#fix'` at cursor 1, the continuation-line
  `\`, `'- \'` (→ `- %`), `'Buy milk \'` (→ `%`), and `'.'` (→ `#`).
- `bob capture-rewrite -c 1 -f json -- '@'` reports `sigil_alias_tip` with id
  `route_item_start` and keys `["\\"]`.
- `bob capture-parse --help` no longer describes `\` or `\\` Go To.
- `just docs-check` passes. `just lint` and `just test` show no failure caused by this
  epic. The bench shows no lane over budget or regressed by more than 20%.
- In Mac Capture:
  - a blank `\` opens the route list on `@`;
  - `\eat/` gives `@eat/`;
  - a second `\` gives `\`, and `\\#fix` types `\#fix`;
  - Undo restores `\`;
  - a typed `@` at an item start can show the "Next time `\`" tip;
  - the macOS run is green, or fails only on steps that already fail at the base, with
    their owners recorded.
