---
tier: epic
title: Edit private event notes from bob gcal — slip guard, -e picker, browse walk
goal: "Fixing or adding a private event note from `bob gcal` takes seconds on any
  eligible event — acked, noted, unacked, owned, or orphaned. A bare route word like
  `love` can no longer silently become a bullet, and every save says what the note
  actually did.

  "
decisions:
  bare_note_tty:
    ask:
      Should bare `bob gcal note` on a TTY open the edit picker instead of printing the
      static list?
    default: false
    why:
      The bare form is the documented glance; the session lives on the -e flag Bryan
      already typed
    answer: false
  browse_n:
    ask: In the browse card, how should `n` treat a scope that already has a note?
    choices:
      append:
        Adds one line to the existing note; footer reads `n add a line`; `e` rewrites
      replace:
        Replaces the scope's note like ack's `n`, warning first that N lines will go
    default: append
    why:
      A return visit must not silently wipe a root and buffer because one more line was
      typed
    answer: append
  via_field:
    ask:
      Should new gcal.note journal records carry an additive `via` field naming the
      surface that wrote them?
    default: true
    why:
      The next forensic pass can tell picker, browse, ack, and JSON writes apart;
      readers ignore it
    answer: true
  decision_record:
    ask:
      Add a decisions record "Interactive note surfaces ask before a route name becomes
      prose"?
    memory:
      - decisions
    default: false
    answer: true
phases:
  - id: lookalike-guard
    title: Route-lookalike guard and the effect line
    depends_on: []
    size: medium
    description:
      "lookalike-guard: add the route_lookalike warning and shared [Y/n/e] TTY confirm
      on every interactive write surface, print an effect line naming the resulting root
      after every save, and make save_session_note forward grammar warnings and the real
      sync status."
  - id: note-truth
    title: Honest seeds, honest lists, honest orphans
    depends_on: []
    size: small
    description:
      "note-truth: propagate journal read errors on every seed/compare/write path (warn
      on read-only paths), fix the -a list header and unnoted scope label, and rewrite
      lookup_orphans over the folded NoteBook with latest-record-wins."
  - id: edit-picker
    title: bob gcal note -e with no selector opens a picker
    depends_on:
      - lookalike-guard
      - note-truth
    size: medium
    description:
      "edit-picker: on a TTY, -e without QUERY/-i/URL opens a day-grouped numbered
      picker (cooked input, identity carried to the writer, scope ruling 5), fixes the
      wrong-occurrence and EOF-chooses-row-1 bugs, adds unchanged/emptied-note editor
      guards, and adds discovery hints, help, and docs."
  - id: ack-keys
    title: Ack session repairs
    depends_on:
      - lookalike-guard
    size: small
    description:
      "ack-keys: parse escape sequences so arrows no longer quit bob gcal ack, add b to
      return to the previous card, a teach line above the Note prompt, and updated keys
      help and docs."
  - id: session-extract
    title: Shared session module, behavior-frozen
    depends_on:
      - ack-keys
    size: medium
    description:
      "session-extract: move the raw-key guards, input/key parsing, card renderer,
      prompts, and note persistence helpers out of ack.rs into gcal/session.rs with no
      output change, under the existing ack and PTY tests."
  - id: edit-guards
    title: Stale-write guard, enriched scissors, truthful receipts
    depends_on:
      - edit-picker
      - session-extract
    size: medium
    description:
      "edit-guards: refuse stale appends by comparing the seed snapshot before append,
      enrich the editor template below the unchanged scissors line, make clear and sync
      receipts truthful, and add the via journal field when that decision is yes."
  - id: browse-walk
    title: One card, two walks
    depends_on:
      - session-extract
      - edit-guards
    size: medium
    description:
      "browse-walk: turn the -e picker list into a browse walk whose raw-key card layer
      reuses the shared ack card plus a note block, with e/n/c/S/a/A/o/j/k/back/help
      keys and an effect line then a refreshed list after each write."
  - id: browse-undo-orphans
    title: Undo and orphan cards
    depends_on:
      - browse-walk
    size: small
    description:
      "browse-undo-orphans: add single-step u undo through the guarded write path, a
      final orphans group with clear-only cards, and the full browse-walk docs."
proposed_by: bbugyi200.apollo.research.9v.plan
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-20 10:56:32
status: wip
---

- **PROMPT:**
  [prompts/202612/gcal_private_note_editing.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/gcal_private_note_editing.md)

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                                                           | Why                                                                                                                                                           |
| ------------ | ---------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| derives-from | [research:202612/gcal_private_note_editing/gcal_private_note_editing__final.md][1] | Lead consolidation for ^ez-event-task-note-edits; its verdict, rulings, R1–R7 requirement adjustments, and two-phase recommendation are this epic's baseline. |

[1]:
  https://github.com/bobs-org/bob-cli--research/blob/HEAD/202612/gcal_private_note_editing/gcal_private_note_editing__final.md

<!-- sase:links:end -->

# Plan: Edit private event notes from `bob gcal`

Task: `bob.md#^ez-event-task-note-edits` — _"Make it way easier to edit event task notes
with `bob gcal`!"_ (it absorbed the superseded `^edit-acked-events`, so acked events are
in scope, including acked events with no note yet).

This epic implements the research lead's consolidated recommendation
(`research:202612/gcal_private_note_editing/gcal_private_note_editing__final.md`):
**build**, in two layers, inside `bob-cli` only. Its rulings and requirement adjustments
R1–R7 are the baseline and are not relitigated here.

## What "event task note" means here

The **private event note** (`decisions:private-event-notes-beat-google-per-field`):
Bob-only, journaled description text keyed by the Google event, layered this event → all
events → Google per field. Not the Event Task's projected bullets in the daily note
(`decisions:gcal-root-follows-google-until-edited` — the session never writes
`## Events` rows), and not Google's own event (`^gcal-add-edit-from-cli` stays a
separate, blocked sibling under `decisions:bob-gcal-is-read-only-and-proposes-once`).

## Why this shape (evidence, verified at `746677ae1`)

- The Nov 30 clip: `bob gcal note --edit` → exit 2 `missing_event`
  (`src/native/gcal/note.rs` `inner`, the `writing && !has_id && … query.is_empty()`
  branch).
- Journal forensics: 12 `gcal.note` records, all meant to set a root; the 3 newest are
  bare `love`, `love`, `kelly`, saved as prose bullets during `bob gcal ack` while the
  root fell through to `meet_inbox`. Zero edits ever. Prevention plus a visible effect
  beats editing alone.
- Verified defects this epic fixes:
  1. `warn_prose` (`note/write.rs`) warns on `#unknown`, bare `@`, and buffer
     lookalikes, never on a prose line that _is_ a valid route.
  2. `normalize()` enters directive parsing only when the first token is a directive, so
     `love -30 Drive` becomes one prose bullet including `-30`.
  3. `save_session_note` drops `note.warnings` and the `apply_if_possible` status
     (`let (_, _, _, sync_warnings) = …`).
  4. Ack session: `KeyRead::Byte(b'q') | KeyRead::Byte(0x1b)` quits, so an arrow key
     (`ESC [ A`) quits the session.
  5. `journal::load_notes(vault).unwrap_or_default()` in `fetch_candidates`,
     `lookup_exact`, `lookup_orphans`, `clear_live_series_no_occurrence`,
     `clear_by_key`, `current_scope_text`, `show_one` (`note.rs`) and `write_one`,
     `preview` (`note/write.rs`; `preview` also defaults `load_acks`): an unreadable
     journal seeds an existing note as empty.
  6. `print_list_human`: `count = listed.len()` labels every `-a` row a "private note",
     and unnoted rows print scope `this event`.
  7. `lookup_orphans` re-parses raw journal lines; `seen.contains` keeps the _first_
     record per key and a note re-created after a clear is never listed.
  8. `show_from_query` filters by title, then `select_from_group` returns the _group's_
     soonest occurrence, not the matching one — the wrong instance opens.
  9. Existing pickers treat EOF as a choice: `pick_group_owned` and `pick_scope` map EOF
     to row 1 / This event via `read_line()?.unwrap_or_default()`.

**Where the code differs from the report.** Success-path JSON `warnings` is an array of
plain strings; `NoteIssue.kind` serializes only in invalid-note `errors`. So the
report's "one additive JSON warning kind" lands as one more human-readable string in the
existing `warnings` array (schema 1 byte-identical in shape), while `route_lookalike` is
the internal `NoteIssue` kind. A structured Mac fix-it would need a schema addition and
is a follow-up. Likewise, bob cannot tell Bob Mac Capture from any other `-f json`
caller, so the report's `via: mac` is recorded as `via: json`.

## Invariants (every phase)

- No new crates, no alternate-screen TUI, no `fzf`, no Google writes, no change to the
  note grammar, precedence, storage keys, or JSON schema 1 (additive warning strings
  only; `bob gcal note -l -a -f json` stays byte-identical — it is the Mac contract,
  `decisions:mac-capture-is-a-thin-client`).
- Off a TTY and in `-f json`, nothing prompts and nothing is rewritten: warn, never
  reinterpret.
- Prompts go to stderr (`Styler::detect_stderr()`); command results stay on their
  current stream. Respect `NO_COLOR`; truncate by display width.
- Close keys follow `decisions:q-and-ctrl-bracket-mirror-esc`: in raw-key layers, Esc,
  `q`, and Ctrl-[ back out exactly one layer, then quit.
- Never force-reset a day to make an edit appear
  (`decisions:gcal-force-resets-the-day`); a note changed after a row's birth may not
  reach badges (`decisions:event-buffers-widen-the-span`) — receipts must say so, not
  hide it.
- Release train (`decisions:bob-cli-releases-ride-a-daily-train`): never touch
  `Cargo.toml` versions or `CHANGELOG.md`; conventional commit subjects; nothing here
  breaks a CLI or JSON contract, so no `!` unless `bare_note_tty` is answered yes.
- Each phase updates the docs its behavior changes (`docs/gcal-notes.md`,
  `docs/gcal-acks.md`, `docs/guides/plan-events-you-dont-own.md`), the clap help in
  `src/native/gcal/cli.rs`, runs `just docs-gen` when help changed, and passes
  `just docs-check` and `just check`.
- Tests: `tests/gcal_note_cli.rs` and `tests/gcal_ack.rs` drive prompts with
  `BOB_GCAL_ASSUME_TTY=1` plus the fake gog in `tests/gcal_support`;
  `tests/gcal_ack_tty.rs` is the real-PTY pattern for raw-key behavior and termios
  restoration.

## Settled in-plan (report open questions not offered as decisions)

- **Alternate-screen workbench** (report Q3): no. The scrolling-card house style is
  kept; re-evaluate only if the browse walk proves insufficient in use.
- **`-n` window flag for `note`** (Q4): no new flag; `-D` narrows, `-a` widens.
- **Ship both layers** (Q7): yes. The first four phases fix the clip; the browse walk
  makes return visits (buffers added later, orphan sweeps) fast.
- **Mac Capture fix-it for `route_lookalike` and orphan clearing in Command-E** (Q6):
  not this epic. The `lookalike-guard` phase records it as a `PROPOSED FOLLOW-UP:` note
  on its own phase bead.

## Phase graph

```text
lookalike-guard ─┬──> ack-keys ──> session-extract ──┐
                 │                                   ├──> edit-guards ──> browse-walk ──> browse-undo-orphans
note-truth ──────┴──> edit-picker ───────────────────┘
```

`lookalike-guard` and `note-truth` can run in parallel, and `ack-keys` /
`session-extract` can run in parallel with `edit-picker`. `edit-guards` waits for both
branches because it threads the seed snapshot through the session helpers that
`session-extract` moves.

## Phase `lookalike-guard`: Route-lookalike guard and the effect line (R1, R2)

Files: `src/native/gcal/note/write.rs`, `src/native/gcal/note.rs`,
`src/native/gcal/ack.rs`.

1. **Predicate.** In `note/write.rs::validate` (it already has the vault, day, and
   resolver path), add a `route_lookalike` `NoteIssue` warning that fires only when the
   note has no `@route` yet and a prose line is either (a) exactly one token, or (b) a
   leading token followed by a directive token (`love -30 Drive`, `job #off`), where
   that token exact-resolves to a valid route for the day via
   `parent_notes::resolve_parent` + `root::validate_root_candidate`. Message:
   `` `love` is a route · save it as @love? ``; `suggestions = ["love"]` (the resolved
   route). Never fires for `love you`, `Call Kelly about dinner`, or a route invalid
   that day. Grammar, `normalize()`, and precedence stay unchanged.
2. **Pure fix helper.** `lookalike_fix(text) -> Option<(token, rewritten_text)>`
   rewrites that line's leading token to `@route`; the rewritten text re-runs
   `normalize` + `validate` before any save.
3. **Shared TTY confirm** `` `love` is a route · save it as @love? [Y/n/e] ``:
   Return/`y` saves the rewritten text, `n` keeps the bullet, `e` opens the editor with
   the draft, EOF/`q` cancels without saving. Wire it into: ack `n` and the ack editor
   save (`do_note_line`, `save_after_editor`, via the session's own `confirm`); the `-e`
   editor loop in `present_candidate`; one-shot TEXT writes in human format on a TTY (in
   `write_one`, before `append`). Dry runs, JSON, and off-TTY writes only carry the
   warning string.
4. **Effect line** after every save, built from the rebuilt candidate's effective fields
   versus the pre-save candidate:
   `✓ Lenny's Birthday · this event · ● love (was meet_inbox) · lands Mon Dec 21`, or
   `✓ … · ≡ 1 bullet · root stays ● meet_inbox (default) · lands …` when the root did
   not change. An all-events save names the next occurrence's day. Off the writer host
   it ends `saved · applies on the next sync on <writer>`. It replaces the `✓ Noted · …`
   line in `print_result` (human only) and the `✓ Noted … scope` lines in ack's
   `persist_note`.
5. **`save_session_note`** forwards `note.warnings` messages and returns the real
   `apply_if_possible` state/detail plus what the effect line needs (scope, root
   before/after, lands day, bullet count) in `SessionNoteSave`.
6. Decisions record for the guard (memory decision `decision_record`).

> [!decision] decision_record If yes, add a decisions-web record through
> `/sase_memory_write`: interactive note surfaces ask before a route name becomes prose
> (rejected: a grammar change, a silent warning, a hard refusal; evidence: the three
> bare-word journal slips and this epic's commits). If no, write no memory. 7. Record a
> `PROPOSED FOLLOW-UP:` note on this phase's bead for a Mac Capture `route_lookalike`
> fix-it (needs an additive structured-warning field first).

Tests: predicate units (positives `love`, `kelly`, `love -30 Drive`, `job #off`, an
alias, a capitalized form if `resolve_parent` accepts it; negatives above); note CLI
under `BOB_GCAL_ASSUME_TTY`: TEXT `love` → `⏎` saves `@love`, `n` keeps the bullet;
off-TTY and `-f json` save the bullet unchanged with the warning string; ack piped
session `n love ⏎ ⏎` saves `@love`, `n love ⏎ n` keeps the bullet; effect-line text for
root change, root-stays, and off-writer-host.

## Phase `note-truth`: Honest seeds, honest lists, honest orphans (R6 part, defects 5–7)

Files: `src/native/gcal/note.rs`, `src/native/gcal/note/write.rs`.

1. **Seed honesty.** Every path that seeds, compares, clears, or writes (`write_one`,
   `preview`, `current_scope_text`, `clear_by_key`, `clear_live_series_no_occurrence`,
   and the `load_acks` read in `preview`) propagates a journal read error as runtime
   `journal` (exit 1) and writes nothing. Read-only paths (`fetch_candidates`,
   `lookup_exact`, `show_one`, list) keep going but add the warning
   `could not read the private-note journal: <error>` instead of silently showing no
   notes. Apply the same rule to `load_series_roots` where it feeds a write decision.
2. **List truth** (human only; JSON untouched): with `-a`, the header counts noted
   events separately (`✎ 3 private notes · 41 events · next 90 days`); unnoted rows
   print scope `—`.
3. **Orphans.** Rewrite `lookup_orphans` over the folded `NoteBook` (expose a
   crate-visible iterator over live event/series notes if needed): latest record wins
   per key, cleared keys excluded, a note re-created after a clear is listed,
   newest-first under the existing 25-lookup cap with a warning naming how many were
   left unchecked.

Tests: a directory named like a journal file under `.bob/gcal/` (unreadable journal)
blocks `-e`, TEXT, and `-c` with exit 1 and no append, while `bob gcal note` lists with
the warning; `-a` header and `—` scope; orphan latest-wins, clear-then-recreate, and
newest-first cap; `-l -a -f json` byte-identical to a golden.

## Phase `edit-picker`: `bob gcal note -e` with no selector opens a picker (R3, R6 part)

Files: `src/native/gcal/note.rs`, `src/native/gcal/cli.rs`, `src/native/gcal/ack.rs`
(empty-queue hint only), docs.

1. **Entry.** In `note.rs::inner`, when `-e` is given in human format on a TTY with no
   QUERY, `-i`, or URL, branch before `missing_event` into the picker. `-c`/`-A` without
   a selector, `-e -f json`, and off-TTY keep exit 2; the off-TTY hint becomes
   `use a title query or -i <event-id>, or run bob gcal note -e in a terminal to pick one`.
   `-e -l` is a usage error.
2. **Fetch once** via `resolve_day_filter` / `window_range` / `fetch_candidates` behind
   the existing `src/native/spinner.rs` `Spinner` on stderr; skip `run_list` and
   `lookup_orphans`. Eligibility stays `note::is_eligible`.
3. **Membership** (ruling 4): default = today (ended events dimmed) + the next 6 local
   days with every eligible event, noted or not, then a `Later notes` group with every
   later noted event in the 90-day window. `-D DAY` shows only that day (past days
   allowed); `-a` shows every eligible event in the window; `-C` narrows by calendar.
4. **Rows** (stderr, beautiful and scannable): bold day headers (`Today · Sun Dec 20`),
   then `  3  13:00–13:30  Lenny's Birthday   from Kelly · ✓ · ✎ this event ● love −30m`
   — reuse `display_title`, `answer_chip`, `note_summary`, `ui::hue_dot`,
   `buffer_label`; add an unreviewed-ack chip from the ack evidence fold; sanitize
   control characters in external titles; truncate by display width to
   `style::terminal_width()` so 48- and 80-column output stays aligned.
5. **Prompt** `Open which? number · words filter · q quits › `: a number opens that row;
   words filter titles locally (`matches_query`) and reprint renumbered rows; empty
   Return reprompts (no default row); `q` quits exit 0; EOF cancels exit 0 and never
   means row 1; Ctrl-C exits 130; no candidates exits 2; transport failures 1.
6. **Identity carried, scope resolved** (ruling 5): the picked `NoteCandidate` goes
   straight to `present_candidate` with `related_days = series_days(...)` from the same
   fetch — never back through title search or series grouping. One-offs use This event.
   For a repeat: explicit `-s` wins; if exactly one scope holds a note, use it and print
   a dim `editing all events' note · -s event for this one`; otherwise `pick_scope` with
   This event as the Return default.
7. **Fix the existing paths too:** `select_from_group` prefers the occurrences that
   matched the query (then `-D`, then soonest matching) — defect 8; EOF in
   `pick_group_owned` and `pick_scope` cancels instead of choosing — defect 9.
8. **Editor guards in `present_candidate`** (shared by the picker and `QUERY -e`): an
   edit equal to the seed writes nothing (`✓ Unchanged · nothing was saved`); emptying
   an _existing_ note asks `Clear this event's private note? [y/N]` (EOF = no); emptying
   a new note cancels.
9. **Discovery:** bare `bob gcal note` on a human TTY ends with a dim
   `edit: bob gcal note -e`; an empty `bob gcal ack` queue prints
   `Nothing to review · change any event's note: bob gcal note -e`. Help: describe the
   no-selector picker and add `bob gcal note -e` / `bob gcal note -e -D tomorrow`
   examples. Docs: picker in `docs/gcal-notes.md`; one paragraph in
   `docs/guides/plan-events-you-dont-own.md`.

> [!decision] bare_note_tty If yes, bare `bob gcal note` on a human TTY opens this
> picker (`-l` keeps the static list), the dim footer is dropped, guide step 2 is
> rewritten, and the commit subject is marked `!` as a TTY-behavior contract change.

Tests (`tests/gcal_note_cli.rs`, fake gog, scripted `VISUAL`): picker lists the
membership above and edits by **event id**, not title; two same-title events stay
distinct; a renamed or moved series exception opens the chosen occurrence (defect 8
regression through both the picker and `QUERY -e`); one-noted-scope default; empty
Return reprompts; EOF and `q` write nothing; unchanged edit writes nothing; emptied
existing note confirms; off-TTY exit 2 with the new hint; `-f json -e` unchanged; bare
`note` still prints the catalog; `-l -a -f json` byte-identical.

## Phase `ack-keys`: Ack session repairs (R5)

Files: `src/native/gcal/ack.rs`, `tests/gcal_ack_tty.rs`, `tests/gcal_ack.rs`,
`docs/gcal-acks.md`.

1. **Escape sequences.** `SessionInput` returns a key enum instead of raw bytes for
   sequences: on `0x1b`, poll ~30 ms with `has_data`; `[`/`O` continuations are read to
   their final byte (0x40–0x7E) and mapped to Up/Down/Left/Right/Other. Only a lone Esc
   quits (Ctrl-[ is the same byte). Arrows and unknown sequences in the ack session
   print the existing `press ? for the session keys` hint. Keep `drain_repeats` intact.
2. **`b` back.** Keep a history of shown cards; `b` re-opens the previous card as
   Pending showing its refolded note, so a just-saved slip is fixable in place (ack's
   `n` keeps its replace semantics there). On the first card: `no previous card`.
3. **Teach line** above `Note › `, dim:
   `@route sets the root · -30 / +15 buffers · #off #on · anything else is a bullet`.
4. `render_keys` / `render_help` and the docs keys table gain `b`; the `q`, Esc row
   notes arrows no longer quit.

Tests: PTY — `ESC [ A` does not quit and the session continues; a lone Esc quits and
restores termios exactly; `b` returns to the previous card and a corrected `n @love`
replaces the slip; piped `BOB_GCAL_ASSUME_TTY` coverage for `b` at the first card.

## Phase `session-extract`: Shared session module, behavior-frozen

Files: new `src/native/gcal/session.rs`, `src/native/gcal/ack.rs`,
`src/native/gcal/mod.rs`.

Move `InterruptGuard`, `RawGuard`, `SessionInput` and its key enum, `session_wrap` /
display-width helpers, the card renderer (`render_card` and its chip helpers), the
cooked-line / confirm / scope prompts, and the ack-independent note persistence and
editor helpers (`persist_note`, `run_editor`, `save_after_editor` cores) into
`session.rs` as `pub(crate)` items with narrow signatures; `ack.rs` keeps its queue, key
dispatch, and summary. Move the in-module PTY unit tests with the code. No output byte
changes: `tests/gcal_ack.rs`, `tests/gcal_ack_tty.rs`, and the moved unit tests pass
unmodified. Commit as a `refactor(gcal):` change.

## Phase `edit-guards`: Stale-write guard, enriched scissors, truthful receipts (R6)

Files: `src/native/gcal/note.rs`, `src/native/gcal/note/write.rs`,
`src/native/gcal/journal.rs`, `src/native/gcal/session.rs` and `ack.rs` (call sites
only), docs.

1. **Stale-write guard.** Capture a seed snapshot (the scope's winning record identity
   and text) when an editor or one-line draft is seeded; thread it to `write_one`
   (editor paths) and `save_session_note`. Immediately before `append`, reload and
   compare the winning record for that scope; on mismatch do not append — on a TTY print
   `this note changed since you opened it` and offer to reopen the editor with the draft
   above the scissors and the fresh text below it as context; otherwise fail with exit 1
   and keep the draft in the message. If the gcal journal append already runs under a
   lock (check `ob::MaintenanceLock` usage), compare-and-append inside it and release
   before any prompt, network call, or sync; do not add a new lock kind. Local writers
   only; cross-host merges stay last-writer.
2. **Enriched scissors** in `edit_text`: seed exactly the selected scope's canonical
   text; below the unchanged `EDITOR_SCISSORS` line show the scope (`THIS EVENT` /
   `ALL EVENTS`), the identity line, the sibling scope's text and inherited directives
   as read-only context, the effective result (root, clock, buffers), a short summary of
   Google's description, the day's valid top-level routes, and the existing grammar
   cheat sheet. Sanitize control characters in external text.
3. **Receipts that tell the truth:** a clear names the cleared scope and what still
   applies (`all events still sets ● job −15m`) instead of always
   `Google's description decides again`; "kept your edited bullets" comes from the sync
   plan's keyed kept flag, never from parsing warning text; a sync failure after a
   successful save says the note is saved and names the retry command.
4. **`via` field.**

> [!decision] via_field If yes, `journal::append_note` writes an additive `via` on new
> `gcal.note` records: `note` (human `bob gcal note`, including the picker), `browse`
> (the browse walk, wired in `browse-walk`), `ack` (`bob gcal ack` session and
> one-shot), `json` (any `-f json` write). Readers ignore it (`parse_note_record` reads
> named fields only) and no JSON output exposes it. If no, skip item 4.

Tests: a scripted `VISUAL` that appends a competing journal record before exiting → the
draft is kept and nothing stale is appended; same for the ack editor path; enriched
template content and exact delimiter; a series note still supplying values after an
event-scope clear is named in the receipt; `via` present on new records and old records
still fold.

## Phase `browse-walk`: One card, two walks

Files: new `src/native/gcal/note/browse.rs` (or similar), `src/native/gcal/note.rs`,
`src/native/gcal/session.rs`, docs.

The `edit-picker` list becomes the list layer of a browse walk; opening a row enters a
raw-key **card layer** built from the shared `session.rs` card plus:

- a **note block** — the selected scope's canonical text through the existing span
  colors (`canonical_display_lines`), the sibling scope dimmed, the time rail, and the
  dim `lands as` preview from `write::preview`;
- a footer showing only the keys that apply:
  `e edit · n add a line · c clear · S scope · a ack · A adopt · o open · j/k · q back · ? help`.

Keys: Return/`e` edit in `$EDITOR` (enriched scissors, stale guard); `n` one line
(lookalike confirm; warn when it adds a second, different `@route`); `c` clear with
`[y/N]`; `S` toggles This event / All events on repeats (`s` keeps no second meaning);
`a` ack, only on unreviewed cards; `A` adopt, only on fragile-directive cards with an
empty scope; `o` open the event link; `j`/`k`/Down/Up next/previous row in the current
filtered order; Esc/`q`/Ctrl-[ back to the list; Ctrl-C exits 130; `?` help. From the
list, `q`/EOF quit. After a save or clear: the effect line, then the refreshed list —
re-layer notes over the already-fetched Google events, no refetch, no auto-advance (this
is a catalog, not a queue). Scope on open follows ruling 5 from `edit-picker`. Writes
pass `via: browse` when `via_field` is yes.

> [!decision] browse_n = append `n` appends to the scope's existing note
> (`existing + "\n" + line`) and the footer reads `n add a line`. Ack's `n` keeps its
> first-write replace semantics.

> [!decision] browse_n = replace `n` replaces the scope's note, first printing
> `replaces N lines · e to edit instead` when the scope already has text; the footer
> reads `n new note`.

Tests: piped `BOB_GCAL_ASSUME_TTY` round trips for edit, `n` (per `browse_n`), clear
confirm, `S` toggle, `a` only on unreviewed, `j`/`k`; PTY — arrows move, Esc backs to
the list then `q` quits, termios restored; an acked event with no note gains one; the
list refreshes after a save without a second gog call (fake-gog call count).

## Phase `browse-undo-orphans`: Undo and orphan cards

Files: `src/native/gcal/note/browse.rs`, `src/native/gcal/note.rs`, docs.

1. **`u` undo**, in-memory and single-step: re-applies the previous scope text (or a
   clear when the undone save was the first note) through the same guarded write path. A
   first-note undo prints `this event stays reviewed (note history)` because any
   persisted nonempty note counts as an Event Ack.
2. **Orphans group** last in the list, from the fixed `lookup_orphans`, run once at walk
   start behind the spinner. Orphan cards are clear-only — no editor, no rail — with `c`
   clearing by key (`clear_by_key`) and `u` armed after a clear.
3. Docs: the full browse walk (layers, keys, undo, orphans) in `docs/gcal-notes.md`;
   help mentions the walk.

Tests: undo of an edit restores the prior text; undo of a first note appends a clear and
prints the reviewed notice; orphan card clears by key and undoes; orphan cards refuse
`e`/`n` with a one-line explanation.

## Out of scope and follow-ups

- Parallel calendar fetches (report B2): measure cold start on the real calendar first;
  propose only if the spinner wait is long.
- Mac Capture `route_lookalike` fix-it and orphan clearing (recorded as a follow-up by
  `lookalike-guard`).
- `^gcal-add-edit-from-cli` (editing Google's own events) stays blocked and separate.

## Immediate remediation (Bryan, on the Mac writer host — not a phase)

Two upcoming events still carry this morning's bare `love` notes and will land with a
stray bullet and root `meet_inbox`:

```sh
bob gcal note -i b5g9a277620821njvq7gmge2p0 -- @love   # Lenny's Birthday · Mon Dec 21
bob gcal note -i tkbtcl86ce782ut6p7n0r0u914 -- @love   # Christmas Eve party · Thu Dec 24
```
