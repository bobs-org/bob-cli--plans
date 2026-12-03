---
tier: epic
title: Return capture Go To to slash and make dot the item-start hash alias
goal: 'A whole-draft `/` opens Go To Tasks and `//` opens Go To Notes again, a `.`
  at an empty item start types `#` and opens the task-type menu instead of `@`, Bob
  Mac Capture gives that alias its usual escapes, and the superseded backslash Go
  To epic bob-cli-sz is closed with its follow-ups triaged.

  '
decisions:
  memory_glossary:
    ask: Correct the capture-alias, capture-panel, and capture glossary strands for
      `/` Go To and the item-start `.` alias?
    memory:
    - glossary:capture-alias
    - glossary:capture-panel
    - glossary:capture
    default: true
    corrects: whole draft, a single `\` opens Go To Tasks, and a second one opens
      Go To Notes.
    answer: true
  memory_decision_record:
    ask: Add a decisions record that Go To owns `/` and `//` and that `.` is the item-start
      `#` alias?
    memory:
    - decisions
    default: false
    answer: false
phases:
- id: bob_grammar
  title: 'bob-cli: Go To back on `/` and `//`, item-start `.` types `#`, close epic
    bob-cli-sz'
  depends_on: []
  size: medium
  description: 'bob_grammar: restore grammar-41 Go To claims and descriptors, route
    the item-start `#` alias through `.` and retire the item-start `@`, update tips,
    help, docs, search smoke, bench draft, tests, and glossary memory, then close
    bob-cli-sz.2 and bob-cli-sz as superseded.'
- id: mac_capture
  title: 'Mac Capture: item-start `.` opens the type menu with its escapes'
  depends_on:
  - bob_grammar
  size: medium
  description: 'mac_capture: arm the item-start restore from bob''s echoed alias key,
    keep the fast `..` literal after `#`, regenerate fixtures, rework alias tests
    and mounted docs, and land through macOS CI.'
proposed_by: bbugyi200.athena.1jd
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-03 06:42:48
status: done
bead_id: bob-cli-tk
---

- **PROMPT:** [prompts/202612/slash_goto_dot_hash_alias.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/slash_goto_dot_hash_alias.md)
- **BEAD:** [bob-cli-tk](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-tk/README.md)

# Return capture Go To to `/` and make `.` the item-start `#` alias

## Goal

Today, on bob-cli master (grammar 42):

- A whole-draft `\query` opens Go To · Tasks, and `\\query` opens Go To Notes.
- A `/` at an empty item start types `#` and opens the task-type menu
  (`hash_item_start`).
- A `.` at an item start types `@` (`route_item_start`).

After this epic:

- **Go To · Tasks is a whole-draft `/query` again, and Go To Notes is `//query`.** This
  is exactly grammar 41's behavior, which Bob Mac Capture master still implements.
  Whole-draft `\query` and `\\query` go back to being ordinary capture text and escapes.
- **`.` at an empty item start types `#`** and opens the task-type menu, with the same
  guards, stamp id, and escapes the item-start `#` alias has today. It no longer types
  `@` there.
- **Every other `.` alias is unchanged.** That covers spaced `.` → `@`/`&`, `.` → `^`,
  the Move bullets, `x=` past segments, Work Log stars, separator toggles, record-field
  opacity, and the fast `..` literal.
- **`/` keeps its `#` alias everywhere except at a line start**, as in grammar 41
  (`Buy milk /` → `Buy milk #`). `\` keeps only its `%` directive alias.

This reverses epic `bob-cli-sz` (`plan:202612/backslash_goto_slash_item_start.md`). It
also absorbs whatever is still relevant from
`plan:202612/finish_backslash_goto_epic.md`; see the triage below.

## Governing decisions

- `decisions:mac-capture-is-a-thin-client`: bob alone defines the Go To claims, the
  alias, and the tip. bob lands first, and the Mac only applies bob's answers. The Mac
  keys its item-start restore on the `alias.key` that bob echoes back, never on a
  hardcoded key.
- `decisions:capture-sigils-say-where-what-how`: the meaning of `#` does not change. The
  item-start `.` types a free `#` only where bob's completion grammar opens `task_type`.
  The Go To sigil is a whole-draft claim.
- `decisions:relation-equals-alias-and-flips` (precedent): aliases exist only while
  typing. `bob capture`, `capture-parse`, paste, and stdin keep a literal `.`.
- `decisions:q-and-ctrl-bracket-mirror-esc`: Space, Escape, and Ctrl+[ on the
  still-empty item-start menu restore the opener. The opener is now `.`.
- `decisions:capture-type-expansion-types-the-lead`: `.` `f` Tab still types the
  configured lead (`#fix Fix ▌`).
- `decisions:capture-keystrokes-have-latency-budgets`: the affected lanes are
  `capture-rewrite` (the item-start `.` now probes `task_type` instead of route
  completion) and the `capture-complete` / `capture-parse` Go To claim, where only the
  sigil changes. Each phase benches its lanes before and after.
- `decisions:bob-cli-releases-ride-a-daily-train`: never edit Cargo.toml versions or
  CHANGELOG.md. The bob commit changes public CLI and JSON contracts, so it carries `!`.
- `decisions:decision-rules-are-read-at-planning-time`: these citations are the
  governing set.

## What remains of `finish_backslash_goto_epic.md` (confirmed at planning time)

Planning was done on 2026-12-03 at about 06:30 EST, at bob-cli `9a592c46` and Mac
`73e49c0a`.

- **Step 1 (finish and close `bob-cli-sz.1`) is done.** The bead closed 2026-12-02 with
  verified notes, and bob-cli master serves grammar 42 (`\` Go To).
- **Step 2 (`bob-cli-sz.2`, the Mac `\` Go To) never landed, and this epic makes it
  moot.**
  - Mac `origin/master` has no `open Go To with backslash` commit. It still opens Go To
    on a blank `/` and continues to Notes on `/`, which is where bob returns.
  - Agent session `ha.w0` held the only copy of the work: 57 dirty Mac files. Its last
    verification snapshot, `95bd5fae` (base `73e49c0a`), was cancelled at 11:20Z.
  - At planning time, no `ha.w0` or `ha.w0.w0` member or monitor is listed on athena or
    apollo. Bryan's queued `ha.w0.w0` was the "`/` back to Go To" follow-up that this
    epic carries out.
  - One idea from sz.2 still applies here, and the `mac_capture` phase ports it: arm the
    `hash_item_start` restore from bob's echoed `alias.key` instead of the hardcoded
    `\`.
  - The rest of sz.2 is not ported: reading `scope_token` and continuation keys from
    bob, and the `kind == "note_goto"` guards. It only made sense while the sigil was
    moving. The close note records snapshot `95bd5fae` in case anyone wants it later.
- **Step 3 (triage and close) is still owed**, and phase `bob_grammar` does it.
  - The epic's notes #1–#4 and #6 are already resolved.
  - Notes #5 and #7 (`test_capture_token_coverage` fails because the `#slash-picker` /
    `#double-slash-picker` headings lack a literal search query) are a live master
    regression. This epic fixes them by restoring the literal `/<query>` and `//<query>`
    smoke cases.
  - The `bob-cli-t0` status note is also still owed.
- **Live skew today.** athena's installed bob is grammar 42, while Mac master is
  `/`-based. Wherever the Mac runs a grammar-42 bob, a blank `/` does not open Go To.
  The bob phase alone restores Go To on the current Mac.

Planning-time probe with grammar-42 bob: every item start where `.` → `@` fires today is
also an item start where a swapped `#` opens `task_type`. That covers the blank draft,
`  .`, a later blank-line item, after an `@@cash` header line, after a close item, and
above a child bullet. A continuation line stays literal for both. So dropping the
item-start `@` costs nothing beyond the `@` itself, and no fallback is needed.

## Behavior contract

**Go To claims (bob).** Restore grammar 41 exactly. Use the predicates at `a5d1823b^` in
`src/native/capture_language/tokens.rs` as the reference. Execution, the editor parse,
and completion keep calling only `task_goto_query_token` and `note_goto_query_token`.

| Draft                                                   | Grammar 42 (today)        | Grammar 43 (after)                                     |
| ------------------------------------------------------- | ------------------------- | ------------------------------------------------------ |
| `/`, `/fix`, `  /fix\n`                                 | prose                     | `task_goto`, query `""` / `fix`                        |
| `//`, `//cash`, `//prj/sase`                            | prose                     | `note_goto`, query `""` / `cash` / `prj/sase`          |
| `///`, `/a/b`, `/a b`, `Buy /x`, `/x` plus a child line | prose                     | exactly grammar 41's answer for each                   |
| `\`, `\fix`, `\\`, `\\cash`, `\#fix`                    | `task_goto` / `note_goto` | exactly grammar 41's answer (prose or escaped capture) |

The `task_goto` descriptor reports `scope_token: "/"`. When the token is exactly `/`, it
also reports `action_continuation_keys: ["/"]`. The `note_goto` descriptor reports
`scope_token: "//"`, and its `trigger_removal_range` leaves exactly `/`. Everything else
stays as it is today: the T3/T4 refusals and their copy (which quote the typed token),
`-C`/`-A`, and the catalogs. The sz.1 ordering, which runs the Go To claims before the
other item parsers, may stay if every grammar-41 vector still holds. Otherwise restore
grammar 41's ordering.

**Rewrite (bob `capture-rewrite --cursor`).**

- **`.` at an empty item start becomes `#`** where the swapped `#` opens `task_type`.
  Reuse today's `expand_item_start_hash_alias` guards unchanged:
  `item_start_alias_position_ok`, only spaces or tabs after the caret on that line, and
  `replacement == (start, cursor)`. Pass the key in rather than hardcoding `/`.
  - The stamp is
    `{id: "hash_item_start", key: ".", sigil: "#", where: "at an item start"}`, with
    summary `Typed # for .`. Keep the id: it is the Mac lesson key.
  - In `expand_sigil_alias`'s `.` arm, try it after the past-segment, Work Log star, and
    block-ID lanes, and before the routed or unrouted route/dependency lanes.
- **`.` at an item start never becomes `@`.** Remove the item-start branch of
  `expand_dot_route_alias` and the `AliasId::RouteItemStart` variant, so
  `route_item_start` is no longer emitted. Where `#` would not open `task_type`, the
  item-start `.` stays literal. Every non-item-start `.` vector is byte-identical to
  today.
- **The `/` arm is `expand_hash_alias` only.** That function already refuses any `/`
  with only whitespace before it on its line. A blank-draft `/` returns `rule: None`
  because it is Go To. A later item-start `/` stays literal, and `Buy milk /` still
  gives `#`. Every other `hash_menu` and literal position is unchanged.
- **The `\` arm is unchanged** (`expand_directive_alias` only). A blank `\` returns
  `rule: None`, and `Buy milk \` still gives `%`.
- **Tip.** `CANDIDATES` maps `#` to `&["/", "."]`. A typed `#` at an empty item start
  proves `hash_item_start` with `keys: ["."]`. A typed `#` after `Buy milk ` proves
  `hash_menu` with `keys: ["/"]`. A typed `@` at an item start proves nothing any more.

**Mac Capture.**

- Go To is unchanged from Mac master: a blank `/`, `//`, the Backspace peel, the stash
  exception, and `Command-\`.
- An item-start `.` goes to bob as it does today (`394b3442`). Bob answers `#`, and the
  type menu opens. From there:
  - a fast `..` (350 ms) leaves one literal `.`, so typing `.bashrc` still works;
  - Space on the still-empty menu restores `. `;
  - Escape or Ctrl+[ restores `.` and keeps the panel open;
  - Undo restores `.`;
  - `.` `f` Tab types the configured lead.
- The `hash_item_start` restore arm accepts bob's stamp whenever `alias.key` equals the
  typed trigger. A `\` stamp from an older bob keeps working too.
- The Mac keeps its `route_item_start` lesson id for older bob.

**Version skew.**

- **New bob, today's Mac:** Go To on `/` works again. An item-start `.` becomes `#`, but
  until the Mac phase lands, a fast `..` leaves `#.` and Space/Escape do not restore.
- **bob ≤ 41 (the v0.6.0 release), new Mac:** the item-start `.` → `@` and its escapes
  behave as today, and an item-start `\` → `#` restores through the echoed key.
- **bob 42, new Mac:** Go To on `/` stays broken, as it is today. Upgrade bob.

## Phase `bob_grammar`

Work in the bob-cli workspace. Read the `docs` and `cli_rules` reference memory first
(`sase memory read docs.md cli_rules.md -r "<why>"`).

1. **Confirm the state of the old epic.**
   - Run `sase agent list -a -j` on athena and on apollo
     (`ssh apollo zsh -lc 'sase agent list -a -j'`).
   - Run `sase bead read bob-cli-sz.2 -r "<why>"`.
   - Open bob-mac-capture with `/sase_repo` and run
     `git log origin/master --grep 'Go To with backslash'`.
   - Then act on what you found:
     - If an `ha.w0` member or monitor is live, ask Bryan with `/sase_questions` before
       going further.
     - If the sz.2 Mac commit has landed, record that on this phase bead. The Mac phase
       then reverts its `\` parts.
     - Never stop, release, or edit `ha.w0`'s workspace.
2. **Claims.** In `tokens.rs`, restore grammar 41's `task_goto_query_token` and
   `note_goto_query_token`, together with their doc comments. Fix the comments that sz.1
   rewrote for `\`:
   - the T3/T4 comments in `markers.rs`;
   - the escaped-query comments in `draft.rs`, `item.rs`, `editor_parse.rs`, and
     `completion.rs` (from `c4ae66b4`);
   - any others that `rg -n "Go To|task_goto|note_goto|\\\\\\\\query|backslash" src`
     finds.

   Use `git diff a5d1823b^ HEAD` on the Go To sources and tests as the map. Revert only
   the sigil, not later unrelated work.

3. **Descriptor.** In `src/native/capture_complete/engine.rs`, emit `scope_token` `/`
   and `//`, plus `action_continuation_keys: ["/"]` on exactly `/`. Check `records.rs`
   and `shell.rs` for sigil assumptions.
4. **Grammar revision.** Bump `GRAMMAR_REVISION` to 43. Its comment should say three
   things:
   - whole-draft `/query` and `//query` are Go To again, and `\query` and `\\query` are
     prose;
   - an empty item start's `.` types `#`;
   - `/` and `\` never alias at a line start.

   Add the matching entry to `docs/reference/compatibility.md`.

5. **Rewrite.** Implement the rewrite contract in
   `src/native/capture_language/rewrite.rs`. Give `expand_item_start_hash_alias` a key
   parameter, route the `.` arm through it, and drop it from the `/` arm. Remove the
   item-start branch of `expand_dot_route_alias`.
   - Rewrite the stale doc comments: `expand_sigil_alias`,
     `expand_item_start_hash_alias`, `expand_dot_route_alias`, `expand_hash_alias`,
     `expand_directive_alias`, the alias overview, and `RewritePolicies`.
   - Confirm that the new `.` path performs no vault I/O. `completion_field_at` on a
     line-start `#` must not consult the notebook or record policies.
6. **Tip.** In `alias_tip.rs`:
   - delete `RouteItemStart` from the id macro and from `tipped()`;
   - document `HashItemStart` as "`.` -> `#` at an empty item start";
   - set `CANDIDATES` `#` to `&["/", "."]`.
7. **Help.** Update the clap help in `src/native/capture_rewrite.rs` (the item-start
   sentences and the tip key list), `src/native/capture_parse.rs`, and
   `src/native/capture_complete/cli.rs`. Then run `just docs-gen`.
8. **Docs.**
   - In `docs/capture.md`:
     - Retitle the Go To sections
       ``### Going to a task with `/` {#going-to-a-task-with}`` and
       ``### Going to a note with `//` {#going-to-a-note-with}``. Keep both anchors and
       the table of contents entries.
     - Flip every vector table and example to the contract above.
     - Update the `@route^id` section's "`/` searches…" line, the Sigil alias paragraph,
       the "Type leads" sentence (type `.` to open the menu), and the Typing tips
       paragraph.
   - In `docs/reference/capture-syntax.md`, update the token index rows to `/<query>`
     and `//<query>`, the `#slash-picker` and `#double-slash-picker` sections, and the
     T3/T4 examples.
   - In `docs/_meta/search_smoke.yml`, restore the literal `/<query>` and `//<query>`
     cases at those two anchors. Keep the `task_goto` / `note_goto` cases only if
     `just docs-check` passes them.
   - Grep for leftover `\fix`, `\\cash`, `route_item_start`, and "item start" alias
     prose outside the mounted `docs/reference/mac-capture/`, which the Mac phase owns.
   - Docs must not name bead IDs.
9. **Bench script.** In `scripts/dev/bench_capture`, set `REWRITE_DRAFT` to `.` so the
   `rewrite-alias` lane keeps measuring the item-start `#` alias, and update
   `scripts/dev/test_bench_capture.py`.
10. **Tests.** Flip and extend:
    - `src/native/capture_language/tests/{goto,note_goto,rewrite,alias_tip,completion}.rs`,
      `src/native/capture_complete/tests/`, and
      `tests/cli/capture/{task_goto,note_goto,rewrite,parse}.rs`.
    - Pin every row of the claim table, the descriptor fields and continuation key, and
      the `.` positive vectors with idempotence (each row of the probe above).
    - Pin the literal vectors: a continuation-line `.`, `.` before title text, a
      template draft, and no cursor.
    - Pin: blank `/` unchanged, later-item `/` literal, `Buy milk /` → `#`, blank `\`
      unchanged, `Buy milk \` → `%`.
    - Pin that every non-item-start `.` lane is unchanged.
    - Pin the tips: `#` at an item start teaches `["."]`, `#` mid-line teaches `["/"]`,
      and `@` at an item start teaches nothing.
    - Add CLI regressions:
      - `bob capture --dry-run -- '/fix'` refuses with T3;
      - `'//cash'` refuses with T4;
      - `'\fix'` plans grammar 41's capture.
    - Watch the escaping in Rust literals (`"\\"` is one backslash).
11. **Memory.** Apply the accepted memory decisions with `/sase_memory_write`.
    `memory_glossary` covers three strands:
    - `sase/memory/glossary/capture-alias.md`:
      - the `.` → `@` bullet loses "or at an item start";
      - add a `.` → `#` empty-item-start bullet, including its escapes;
      - the `/` bullet loses "including an empty item start" and says "never at a line
        start";
      - the `\` bullet's whole-draft sentence becomes "As a whole draft, `/` opens Go To
        Tasks and `//` opens Go To Notes; those are picker actions, not sigil aliases",
        and that sentence moves to the `/` bullet;
      - the escape list names the item-start `.` restore.
    - `sase/memory/glossary/capture-panel.md`: "Go To (`/` tasks, `//` notes)".
    - `sase/memory/glossary/capture.md`: use `/fix` and `//cash` in the refused
      picker-query examples.
    - > [!decision] memory_decision_record

      If accepted, add one record under `sase/memory/decisions/` stating that Go To owns
      `/` and `//` and that `.` is the item-start `#` alias. Record why (Bryan wants `/`
      for task search and rarely uses `.` → `@` at an item start), the rejected `\` Go
      To (epic `bob-cli-sz`), the rejected `\` item-start alias (epic `bob-cli-s0`), the
      cost (no item-start `@` alias), and what would reopen it. Cite this epic's plan as
      the evidence. Follow the web's record format.

    - Then run `sase memory init` and `just docs-gen`.

12. **Bench and gates.**
    - On athena, run `scripts/dev/bench_capture` for `rewrite-alias`, `complete-slash`,
      `complete-hash`, and `parse-plain`, against the pre-change binary and against the
      new one. A budget miss or a regression over 20% blocks landing.
    - Run `just fmt`, `just docs-check`, and
      `uv run --project tools/docs pytest tools/docs/tests/test_capture_token_coverage.py`.
    - Run `just lint` and `just test` through `/sase_monitor`. A failure that also fails
      at the base SHA belongs to its owning bead: record it there through
      `/sase_new_task`, and do not fix it here.
    - Commit as
      `feat(capture)!: return Go To to slash and type # from an item-start dot`. In the
      body, explain the retired `\query` / `\\query` Go To drafts and the retired
      `route_item_start` id, and include the bench table.
13. **Close the old epic.**
    - Add a note on `bob-cli-t0` saying whether its halves still reproduce. The rustfmt
      half was fixed by `15eadfba`, and the Mac compile half by `0c099dc0`. Do not close
      it.
    - Close `bob-cli-sz.2` with `-R superseded` and a note that records:
      - that sz.2 never landed;
      - snapshot `95bd5fae` (base `73e49c0a`) as the only pushed copy of `ha.w0`'s
        sigil-reading work;
      - that this epic restored `/` Go To;
      - this phase's commit.
    - Triage every `PROPOSED FOLLOW-UP:` and `DISCOVERED ISSUE:` note on `bob-cli-sz`
      and its phases. A resolved note gets a sentence in the close note citing its
      fixing commit. Anything still open goes through `/sase_new_task`.
    - Confirm that `sase bead epic-symbols bob-cli-sz` is clean. Then run
      `sase bead close bob-cli-sz -R superseded` with a summary that names this epic's
      bead.

## Phase `mac_capture`

Depends on `bob_grammar`. Open bob-mac-capture with `/sase_repo` and read its
`AGENTS.md`. Rebase onto the latest `origin/master` first, because the `bob-cli-t1.15`
phases are editing `CapturePanelModel.swift`. If the sz.2 commit had landed (see phase 1
step 1), revert its `\` behaviors here too. Keep its sigil-reading code only if it
already sits on master.

1. **Restore arm** (`CapturePanelModel.swift`, where `hashItemStartRestoreArm` is
   created inside the `\`/`/` literal-arm branch). Create the arm whenever:
   - bob's stamp is `hash_item_start`;
   - its `alias.key` equals `triggeredCharacter`;
   - the edit replaces exactly the trigger byte with `#`;
   - the caret ends after it.

   Set the arm's `key` to that trigger. This must also work for `.`, which never takes
   the `\`/`/` literal-arm branch.

2. **Fast `..`.** Make a fast second `.` after an item-start `.` → `#` leave one literal
   `.`, for example by adding `(".", "#")` to `modifierAliasOpeners`. Give Space,
   Escape, and Ctrl+[ on that empty type menu exactly one owner: the `hash_item_start`
   restore arm and its `task_type` guards. Check that the item-start prefilter from
   `394b3442` still arms the pending fast key before bob replies.
3. **Tests and fixtures.**
   - Regenerate the item-start fixtures from a bob built in the bob-cli checkout
     (`cargo run -- …`); the installed bob may predate grammar 43. That covers the `.`
     rewrite at the blank draft and at a later item, the `#` tip with `keys: ["."]`, and
     the `fake-bob` cases.
   - Rework `CaptureDotRouteAliasTests` and `CaptureHashAliasTests` (item-start cases
     move from `\` to `.`), plus `CaptureAliasTipDecodingTests` and
     `CaptureAliasTipPanelTests`.
   - Cover:
     - blank `.` → `#` with the type menu;
     - later-item `.` → `#`;
     - fast `..` → `.`, including `.bashrc`;
     - Space → `. `;
     - Escape and Ctrl+[ → `.` with the panel still open;
     - Undo → `.`;
     - `.` `f` Tab → the lead;
     - an older-bob `route_item_start` fixture still opening route completion with its
       escapes;
     - an older-bob `\` `hash_item_start` fixture still restoring `\`;
     - blank `/` still opening Go To, and `//` Notes.
   - Use bounded async waits only.
4. **Docs.** These are mounted into bob's site.
   - `docs/keyboard.md`: the `.`, `..`, `\ or /`, and `Escape / Ctrl-[` rows.
   - `docs/capture-panel.md`: the alias paragraph near "item start".
   - `docs/typing-tips.md`: the lesson table (`hash_item_start` key `.`;
     `route_item_start` is older bob only), the hit list, and the restore sentence.
     Replace the Compatibility table with the skew observed above.
   - `docs/task-pickers.md` (the blank-draft `\` sentence), `docs/protocol.md` (the
     rewrite rows), and `docs/relationship-pickers.md` if it names the item-start `.`.
   - Run bob-cli's `just docs-check` from a bob-cli workspace.
5. **Verify and land** per `AGENTS.md`. Never land uncompiled Swift.
   1. Run `just portable-check`.
   2. If the mac answers SSH, compile a scratch copy there (`bundle.sh` and
      `just typecheck-tests`), then delete it.
   3. Run one `Scripts/macos-ci-check` through `/sase_monitor` once the runner is idle.
      Bryan's landing rule from `bob-cli-sz.2` applies:
      - wait while origin's Build is red with a fix in flight;
      - push when Lint and Build pass and Test fails only cases that also fail on the
        base SHA's master run;
      - a conflict-free rebase needs no new check, and only a Swift conflict earns one
        more;
      - ask Bryan with `/sase_questions` if origin's Build is red with no fix bead, or
        if a second landing attempt is lost to causes outside this phase.
   4. Commit as `feat(mac-capture)!: type # from an item-start dot`.
   5. After the push, watch the exact-SHA run with `/sase_monitor`. A failure that also
      fails at the parent belongs to its owner. A new one is fixed forward.

## Out of scope

- Porting sz.2's sigil-reading generalization from snapshot `95bd5fae`.
- Renaming the `#slash-picker` and `#double-slash-picker` anchors, which become accurate
  again.
- The `bob-cli-t1` and `bob-cli-sy` red gates. Record them; do not fix them.
- Releasing or editing `ha.w0`'s held workspace.

## Acceptance

- `bob capture-complete -c 1 -f json -- '/'` reports `task_goto` with `scope_token` `/`
  and `action_continuation_keys` `["/"]`.
- `-c 2 -- '//'` reports `note_goto`, and `bob capture --dry-run -- '/fix'` refuses with
  T3. `'\fix'` behaves as grammar 41.
- `bob capture-rewrite --cursor 1 -f json -- '.'` returns `#` with
  `alias {id: hash_item_start, key: "."}`.
- `'/'` and `'\'` come back unchanged, `Buy milk /` gives `#`, `Buy milk .` gives `@`,
  and `Buy milk \` gives `%`.
- No answer carries `route_item_start` any more.
- `just docs-check` and `test_capture_token_coverage.py` pass. `just lint` and
  `just test` show no failure caused by this epic, and the bench shows no lane over
  budget or regressed by more than 20%.
- In Mac Capture:
  - a blank `/` opens Go To, and `/` `/` opens Notes;
  - a blank `.` opens the type menu;
  - a fast `..` types `.`;
  - Space and Escape/Ctrl+[ restore `. ` and `.`;
  - `.` `f` Tab types the lead;
  - the macOS run is green, or fails only on steps that already fail at the base,
    recorded with their owners.
- `bob-cli-sz.2` and `bob-cli-sz` are closed as superseded, with every follow-up
  triaged.
