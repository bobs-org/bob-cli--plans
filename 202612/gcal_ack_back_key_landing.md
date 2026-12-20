---
tier: tale
size: medium
title:
  Finish bob gcal ack's b key so a just-saved slip is fixable, then land bob-cli-11c
goal: "In `bob gcal ack`, `b` reopens the card you just answered, showing its saved
  note, so a slip like a bare `love` bullet is fixed in place with `n @love`. The epic
  bob-cli-11c then closes.

  "
proposed_by: bbugyi200.apollo.bob-cli-11c.land
proposed_with: claude/opus
bead: bob-cli-11c
status: done
---

- **PARENT:**
  [202612/gcal_private_note_editing.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/gcal_private_note_editing.md)
- **BEAD:**
  [bob-cli-11c](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-11c/README.md)
- **AGENTS:**
  - [bbugyi200.apollo.bob-cli-11c.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-11c.land.md)
- **COMMITS:**
  - [1e5d02c](https://github.com/bobs-org/bob-cli--plans/commit/1e5d02cefeb064109a6d2b7ae4b220f37216ac93)
    — docs(plans): mark the private event note editing epic done

# Finish the ack `b` key, then land epic bob-cli-11c

This tale finishes the last unfinished piece of epic **bob-cli-11c** (plan
`plan:202612/gcal_private_note_editing.md`, phase `ack-keys`, bead `bob-cli-11c.4`) and
then closes the epic. The land agent checked every other phase against the source and
found it complete. It already triaged all `PROPOSED FOLLOW-UP:` notes: tasks
`bob-cli-11r`, `bob-cli-11s`, and `bob-cli-11t` were filed, and the outcomes are on the
epic as a `LAND TRIAGE` note. Do not refile them.

Governing decisions: `decisions:q-and-ctrl-bracket-mirror-esc` (raw-key layers: a lone
Esc quits, arrows do not),
`decisions:interactive-note-surfaces-ask-before-a-route-name-becomes-prose` (the
corrected `n` still goes through the lookalike confirm),
`decisions:private-event-notes-beat-google-per-field` (ack's `n` replaces the chosen
scope's note), and `decisions:bob-cli-releases-ride-a-daily-train` (never touch
`Cargo.toml` versions or `CHANGELOG.md`; conventional commit subject, no `!`).

## What is wrong today (verified at `15cde8c11`)

The `ack-keys` phase specified: _"`b` back. Keep a history of shown cards; `b` re-opens
the previous card as Pending showing its refolded note, so a just-saved slip is fixable
in place (ack's `n` keeps its replace semantics there). On the first card:
`no previous card`."_ It also specified a dim teach line above `Note › ` and PTY tests.
The shipped code:

1. `src/native/gcal/ack.rs` `run_session`, `KeyRead::Byte(b'b')`: `b` only `rposition`s
   an earlier card whose state is `CardState::Pending`. A card answered with
   `a`/`n`/`e`/`A` becomes `Done` (`Session::persist_note` / `persist_ack` in
   `src/native/gcal/session.rs`), so the card you just answered can never be reopened.
   That was the whole point of `b`. On the first card `b` silently does nothing.
2. `Session::refold` (`session.rs`) marks any non-`Done` card whose journal status is
   not `Unacked` as `Done` and counts it as series-covered. Naively setting a reopened
   card back to `Pending` would therefore flip it straight back to `Done` and inflate
   `covered`. Any persisted nonempty note counts as an Event Ack.
3. `Session::do_note_line` prints
   `Note text: prose or note directives; prefix route names with @ to set a root.`
   instead of the planned dim teach line
   `@route sets the root · -30 / +15 buffers · #off #on · anything else is a bullet`.
4. `docs/gcal-acks.md` documents `b` as "Return to the previous unanswered card."
5. No ack-session PTY tests were added for the phase. `tests/gcal_ack_tty.rs` has browse
   arrow tests but none for the ack walk.

## Implementation

### 1. Card history and reopen (`ack.rs` `run_session`, `session.rs` `Session`)

- Keep a history of shown card indices in display order. Push the index whenever a card
  is rendered and it differs from the last entry. `b` steps to the most recent earlier
  entry that is a different card, whatever that card's state (`Done`, `Skipped`, or
  `Pending`). With no earlier card, print `no previous card` to stderr and stay on the
  current card.
- Reopening shows the card as live and editable. The main loop must render the reopened
  card next, even though it is not `Pending`, or once it is set back to `Pending`, even
  though it sits before the cursor. Re-render with the card's candidate **re-layered
  from the current journal**, so the card's root, buffer, and rail show the saved note
  (the slip). Use `note::write::layer_candidate` with `draft: None` (widen it to
  `pub(crate)` if needed) or an equivalent existing helper. Do not refetch from Google.
- Keep each card's earlier answer so the tallies stay honest. Pick a data model, for
  example an `answered: Option<Answer>` on `SessionCard` or a dedicated `Revisit` state.
  It must meet these rules:
  - `refold` never marks a reopened card covered and never counts it in `covered`.
  - A new answer on a reopened card replaces its earlier answer in the totals; it never
    double-counts. An ack after a note moves one count from `noted` to `acked`; a second
    note counts once.
  - Leaving a reopened card without a new write keeps its earlier answer and state. This
    covers `b` again, `s`, `q`/Esc/EOF, Ctrl-C, and returning to the queue. So `s` on a
    reopened answered card moves on without counting a skip, and `remaining()` and the
    summary still count that card as answered.
  - A reopened `Skipped` card behaves like a normal pending card: answering it removes
    it from `skipped`.
  - The progress label never exceeds `total`.
- On a reopened card, `n` keeps ack's replace semantics. The fresh `note_book()` seed
  replaces the chosen scope's note with the new line, and the line still goes through
  the route-lookalike `[Y/n/e]` confirm and the stale-write guard. `e` seeds the editor
  with the saved scope text. `a` appends an ack receipt even though the card was already
  answered this session. Do not let `persist_ack`'s `state != Pending` check refuse a
  reopened card the user explicitly answers.
- After a new answer on a reopened card, the walk continues at the first still-`Pending`
  card after it, wrapping as today. It does not stay on the reopened card.

### 2. Teach line (`session.rs` `Session::do_note_line`)

Replace the `Note text: …` line with the planned teach line, dimmed through
`crate::native::style::Styler::detect_stderr()` so `NO_COLOR` is respected:
`@route sets the root · -30 / +15 buffers · #off #on · anything else is a bullet`. Print
it on stderr directly above `Note › `.

### 3. Help and docs

- `render_help` in `session.rs`:
  `b  return to the previous card (reopens an answered card to fix its note)`. Keep
  `render_keys` as is.
- `docs/gcal-acks.md` keys table: `b` returns to the previous card. An answered card
  reopens with its saved note, so `n` replaces a slip (for example `n @love`) and `e`
  edits it. `b` on the first card prints `no previous card`. Mention the teach line
  where the `n` key is described if the doc quotes the old prompt text.
- If any clap help text changes, run `just docs-gen`. Run `just docs-check` either way.

### 4. Tests

- `tests/gcal_ack.rs`, piped `BOB_GCAL_ASSUME_TTY=1` with the fake gog in
  `tests/gcal_support`. Follow the existing session tests' journal-wait pattern; do not
  add fixed sleeps.
  - `b` on the first card prints `no previous card`, and the session continues.
  - `n love ⏎ n` saves the prose slip (lookalike declined), then `b` reopens that card
    and `n @love ⏎` replaces it. The journal's latest record for that event key has text
    `@love`. The summary counts one noted, not two, and nothing is series-covered.
  - `s` on a reopened answered card keeps it answered: no skip in the summary and
    `remaining` unchanged.
  - The teach line text appears before `Note › `.
- `tests/gcal_ack_tty.rs`, real PTY:
  - `ESC [ A` on an ack card does not quit. The session still shows the card and then
    quits on `q` with termios restored exactly (compare `TermAttrs` before and after).
  - A lone Esc quits the ack session and restores termios exactly.
  - `b` returns to the previous card after an `n` save, and a corrected `n @love`
    replaces the slip.
- Keep every existing `gcal_ack`, `gcal_ack_tty`, and `gcal_note_cli` test passing.

### 5. Verify and commit

Run `just check`, not `just check-full`. Also run `just docs-check`. Commit with a
conventional subject such as
`fix(gcal): let b reopen an answered ack card to fix its note`.

## Final step: close out epic bob-cli-11c (do this in the same turn as the code)

Do not wait for or order this after this work's own SHA, push, or CI result.

1. Run `sase bead epic-symbols bob-cli-11c`. At landing time it reported none. Resolve
   any entry that appears now (wire it up, privatize it, add a non-test pragma, or
   delete it per the Symvision epic-whitelist policy). Re-key a Justfile line only to a
   still-open bead that truly still needs the exemption.
2. Close the epic. Never use `--force`, and never use it to advance a nested landing.

   ```bash
   sase bead close bob-cli-11c --note "<verification>"
   ```

   The note must say what was verified. Phases .1–.8 were checked against the plan and
   source by the land agent. The ack `b` reopen, teach line, docs, and the piped and PTY
   tests are in place (name the commit). `just check` and `just docs-check` passed. The
   follow-ups were filed as bob-cli-11r, bob-cli-11s, and bob-cli-11t (see the epic's
   `LAND TRIAGE` note). The three non-epic commits since the epic started needed no
   integration. epic-symbols are clean.

3. Run `just symvision` and confirm the whitelist is clean.
4. Set `status: done` in the frontmatter of the epic's plan file: the PLAN path that
   `sase bead read bob-cli-11c -r "Need the plan path to mark it done"` prints, for
   `plan:202612/gcal_private_note_editing.md`. Its current value is `status: wip`.
5. bob-cli-11c has no `parent_bead`, so there is no parent to close or return to.
