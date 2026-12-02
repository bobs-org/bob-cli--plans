---
tier: tale
title: Finish and close the backslash Go To epic
goal:
  Bob Mac Capture follows bob's backslash Go To sigils and item-start `/` alias, bob's
  docs gate is green for the epic, and bob-cli-sz with both phases is closed with every
  follow-up triaged.
size: medium
proposed_by: bbugyi200.apollo.ha.w0
proposed_with: claude/opus
create_time: 2026-12-02 13:00:35
status: wip
---

# Finish and close the backslash Go To epic (`bob-cli-sz`)

## Goal

Finish whatever remains of epic `bob-cli-sz` (plan
`plan:202612/backslash_goto_slash_item_start.md`), then close both phase beads and the
epic. The user asked for the epic to be closed. No land agent is running for it, so this
plan's coder closes `bob-cli-sz` at the end.

Read the epic plan file in full first (`sase bead read bob-cli-sz -r "<why>"` prints its
path). It is the behavior contract. This plan only records what is already done, what
remains, and what changed since the epic plan was written. The epic's DECISIONS are
final: `lone_escape_goto = goto`, and `memory_glossary = yes`. The three glossary
strands that decision authorizes are already corrected. No other memory note may be
edited.

## Governing decisions

- `decisions:mac-capture-is-a-thin-client`: the Mac reads every Go To sigil and
  continuation key from bob's replies. It never hardcodes `/` or `\` where bob reports
  them.
- `decisions:capture-sigils-say-where-what-how`: the item-start `/` types a free `#`
  only where bob opens `task_type`.
- `decisions:relation-equals-alias-and-flips`: aliases apply only while typing. Paste
  and `bob capture` keep the literal text.
- `decisions:q-and-ctrl-bracket-mirror-esc`: Space, Escape, and Ctrl+[ restore the
  item-start opener, which is now `/`.
- `decisions:capture-type-expansion-types-the-lead`: `/` `f` Tab still types the
  configured lead.
- `decisions:bob-cli-releases-ride-a-daily-train`: never edit Cargo.toml versions or
  CHANGELOG.md. Mark contract breaks with `!`.
- `decisions:decision-rules-are-read-at-planning-time`: these citations are the
  governing set.

## State at planning time (bob-cli master `1557aac1`; origin has since moved to `c45aaa5f`)

**Phase `bob-cli-sz.1` (bob grammar): landed, not closed.** It landed in commits
`a5d1823b`, `c4ae66b4`, and `3136a4c4`, with fixes in `0a404bec` and `1557aac1`.
Verified against a debug build of HEAD:

- `capture-complete -c 1 -- '\'` reports `task_goto`, `scope_token` `\`, and
  `action_continuation_keys` `["\\"]`. `-c 2 -- '\\'` reports `note_goto` with
  `scope_token` `\\` and a removal range of `1..2`.
- `capture --dry-run -- '\fix'` refuses with T3. `'/fix'` and `'//cash'` plan inbox
  tasks.
- `capture-rewrite --cursor 1 -- '/'` gives `#` with alias
  `{id: hash_item_start, key: "/", sigil: "#"}`. A bare `\` is unchanged, and
  `Buy milk \` gives `%`.
- The grammar is 42, and its `compatibility.md` entry exists. The tip `CANDIDATES` maps
  `#` to `["/"]`.
- The `docs/capture.md` anchors `going-to-a-task-with` and `going-to-a-note-with` are
  pinned. The glossary strands are updated, and the CLI regressions exist in
  `tests/cli/capture/task_goto.rs`.
- `cargo fmt --check` is clean. The rustfmt follow-up in sz.1 note #1 was fixed by
  `15eadfba`.
- The epic's DISCOVERED ISSUE notes are resolved. Note #1 (the `x foo \` alias test) was
  fixed by `0a404bec` and `1557aac1`. Notes #2 and #3 (E0425 on the
  `note_goto_query_token` and `task_goto_query_token` imports) were fixed by the import
  at `src/native/capture_language/draft.rs:8`.
- **One phase-caused failure remains.** `just docs-check` fails its search smoke: query
  `note_goto` is not findable under `/reference/capture-syntax/#double-slash-picker`.
  `3136a4c4` changed that smoke query to `note_goto` and also trimmed the word
  `note_goto` out of that section of `docs/reference/capture-syntax.md`.
- **`just lint` is red, but not because of this epic.** There are five clippy errors
  from `bob-cli-t1` commits:
  - `collapsible_if` at `src/native/capture_drawers.rs:491,648` and
    `src/native/relation_labels/scan.rs:224,490` (from `cbf6980a`);
  - `items_after_test_module` at `src/native/capture_complete/cli.rs:580` (from
    `c8974a5f`).

  CI's lib tests also fail outside capture. The `meet_route` failures are tracked by
  `bob-cli-sy`. The `prose`, `relation_labels`, and `pomodoro_themes` tests also fail.
  The `tests/cli` binary passes: 4582 tests.

**Phase `bob-cli-sz.2` (Mac Capture): not started.** bob-mac-capture has no commit for
it, and no agent is assigned or waiting. Its macOS CI has been red since `bb977022` and
`1210957e`, where the Test step hits the 20-minute watchdog. Those are `bob-cli-t1` perf
commits, and the last green run was `b5393e28`. `bob-cli-t1` is also actively editing
`CapturePanelModel.swift` (phases t1.9, t1.10, t1.11, and t1.13).

## Step 1: finish and close `bob-cli-sz.1` (bob-cli)

1. Sync onto the latest bob-cli `origin/master`.
2. In `docs/reference/capture-syntax.md`, start the
   `### \\<query> {#double-slash-picker}` paragraph with `` `note_goto` picker; ``,
   mirroring the `#slash-picker` entry above it, so the `note_goto` case in
   `docs/_meta/search_smoke.yml` resolves under that anchor. Keep the section's other
   sentences, and keep both anchors. Read the `docs` reference memory first
   (`sase memory read docs.md -r "<why>"`).
3. Re-run the acceptance commands above with a freshly built bob. Then run `just fmt`,
   `just docs-check`, `cargo test --lib native::capture_language`, and
   `cargo test --test cli capture::`.
4. Run `just lint` and `just test`, which together make `just check`. They take tens of
   minutes, so start them with `/sase_monitor`.
   - Any failure in capture-language or Go To code is this epic's to fix.
   - Do not fix the five `bob-cli-t1` clippy errors or the unrelated lib-test failures
     unless they turn out to be caused by this epic.
   - If they still reproduce, use `/sase_new_task` to check for duplicates. Record a
     clippy failure as a `DISCOVERED ISSUE:` note on epic `bob-cli-t1`, since an active
     epic caused it. For the lib tests, cite `bob-cli-sy` or another existing bead
     instead of filing a duplicate.
5. Run `sase bead epic-symbols bob-cli-sz.1`, then
   `sase bead close bob-cli-sz.1 --note "<what you verified>"`. List the acceptance
   vectors, the docs-check fix, and the resolved notes cited above.

## Step 2: implement `bob-cli-sz.2` (Bob Mac Capture)

Open `bob-mac-capture` with `/sase_repo` and read its `AGENTS.md`. Implement the epic
plan's **Phase `mac_capture`** section and its **Mac Capture** and **Version skew**
contracts. That section's line numbers are stale, so locate code by these symbols at
your base:

- **Router** (`CaptureKeyCommandRouter.swift`, the `context.pickerFilterIsEmpty` block
  that matches `event.characters == "/"` just before the `switch event.keyCode`):
  - Generalize this block. On the empty Tasks filter, a key in
    `pickerOperatorContinuationKeys` returns `.continuePickerOperator(key)`.
  - Typing the Tasks sigil again, the last character of its `scope_token`, without an
    advertised continuation returns `.showNoteGotoUpgradeHint`.
  - On the empty Notes filter, consume the last character of the Notes `scope_token`.
    Add whatever router-context field that needs.
  - Leave `/` inside either filter as ordinary text. Leave `Command-\` and the
    Similar-tasks `/` Open key untouched.
- **Rewrite intent** (`CapturePanelController.swift`, the `characters == "\\"` /
  `characters == "/"` branches with the comment "A blank-draft `/` is the Go To
  trigger"): move that blank-draft skip to `\`. A blank `/` takes the ordinary
  hash-alias rewrite path.
- **Model** (`CapturePanelModel.swift`):
  - The `hashItemStartRestoreArm` creation requires `response.alias?.key == "\\"` and
    `key: "\\"`. Key both on the typed trigger that bob echoed back.
  - Change `opensNotesFromTaskGoto … key == "/"` to the advertised continuation keys.
  - Change every `descriptor.scopeToken == "//"` guard to `kind == "note_goto"`. There
    are five at planning time.
  - Warm the Notes prefetch with `\\` (Swift literal `"\\\\"`) instead of `"//"`.
  - Update the test-helper default drafts from `/` and `//`.
- **Presentation** (`CaptureCore`):
  - `TaskLinkPickerPresentation.swift`'s `.taskGoto` `leadingSigil`,
    `NoteGotoPickerPresentation.swift`'s `FuzzyQuery(…, leadingSigil: "//")`, and the
    `.taskGoto` / `.noteGoto` cases in `CapturePickerPresentation.swift` should take the
    sigil from the descriptor's `scope_token`, falling back to `\` and `\\`.
  - The footer keycaps should show the advertised continuation key:
    `CapturePickerView.swift`'s `keys: "/", action: "Notes"` and
    `CapturePanelView.swift`'s `noteGotoContinuationAvailable: …contains("/")`.
  - The stash exception (`draftIsReadOnlyGoto`) is keyed on the picker source, so only
    confirm it still holds.
- **Fixtures and tests**:
  - Regenerate the Go To and alias fixtures (`Scripts/generate-note-goto-fixtures.sh`
    and siblings, plus the `fake-bob` cases keyed on `/` and `//` drafts). Use a bob
    built from the bob-cli checkout, because the installed bob may predate grammar 42.
  - Rework every test the epic plan lists, plus `CaptureTaskGotoPanelTests`,
    `NoteGotoRecentPresentationTests`, and `BobProcessClientTests`.
  - Cover every vector in the epic plan's test list, including the old-bob fixture
    (`scope_token` `/`, continuation `["/"]`). Use only bounded async waits.
- **Docs**: edit the files the epic plan lists. Bob's `just docs-check` mounts this
  linked checkout, so run it from the bob-cli workspace too. Docs must not name bead
  IDs, because the docs lint rejects them. Keep the "Going to a task from any app"
  anchor.
- **Verify, per `AGENTS.md`**:
  1. Rebase onto the latest bob-mac-capture `origin/master` immediately before
     verifying. `bob-cli-t1` edits the same model file.
  2. Run `just portable-check`, on athena if `swift` is missing.
  3. Compile a scratch copy on the mac with `bundle.sh` and `just typecheck-tests`, then
     delete the copy. If the mac is offline, say the macOS targets are unverified.
  4. Run `Scripts/macos-ci-check` through `/sase_monitor`. If a step fails, compare it
     with the same step on the base SHA's master run. A watchdog hang or failure that
     already reproduces at the base is a `bob-cli-t1` issue: record it on that epic and
     continue. Anything else is yours to fix.
  5. Commit as
     `feat(mac-capture)!: open Go To with backslash, type # from an item-start slash`.
  6. After the push, watch the exact-SHA macOS run with `/sase_monitor`.
- Record what you observed for each version-skew direction in `docs/typing-tips.md`.
  Then close `bob-cli-sz.2` with a verified note.

## Step 3: triage and close the epic

1. Triage every `PROPOSED FOLLOW-UP:` and `DISCOVERED ISSUE:` note on `bob-cli-sz`,
   `bob-cli-sz.1`, and `bob-cli-sz.2`.
   - Resolved items get a sentence in the close note that cites the fixing commit.
   - Anything still open becomes a task bead through `/sase_new_task`, or a
     corroborating `+1` on an existing bead.
2. Add a note on `bob-cli-t0` saying whether both of its halves still reproduce. At
   planning time, the rustfmt half was fixed by `15eadfba` and the Mac compile half by
   `0c099dc0` (macOS run `b5393e28` was green). Do not close it; it is not this epic's
   bead.
3. Confirm `sase bead epic-symbols bob-cli-sz` is empty. Then run
   `sase bead close bob-cli-sz --note "<summary of what landed and was verified>"`.

## Out of scope

- The unrelated red gates named above: the `bob-cli-t1` clippy errors and Mac watchdog
  hang, and the `bob-cli-sy` lib-test failures. Record them; do not fix them.
- Renaming the now-misleading `#slash-picker` and `#double-slash-picker` anchors in
  `docs/reference/capture-syntax.md`.
- Any memory edit beyond the three glossary strands, which are already done.

## Acceptance

- bob-cli: `just docs-check` passes. The epic plan's bob acceptance commands pass at the
  final SHA. `just lint` and `just test` show no failure attributable to this epic.
- Mac Capture:
  - `Command-\` then `\` opens Go To, and `\` `\` opens Notes.
  - A blank `/` opens the type menu and types configured leads, and `/` `/` leaves one
    literal `/`.
  - Old-bob fixtures still open Go To and continue to Notes on `/`.
  - The macOS targets compile, and the exact-SHA macOS run is green, or fails only on
    steps already failing at the base SHA, recorded with the owning bead.
- `bob-cli-sz.1`, `bob-cli-sz.2`, and `bob-cli-sz` are closed with verified notes, and
  every follow-up is triaged.
