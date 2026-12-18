---
tier: tale
size: small
title: "Land Took card: standalone Gap Note offers and reconcile test isolation"
goal:
  Restore standalone -T/--took Gap Note offers with x= parity, isolate XDG_STATE_HOME in
  settled_day_survives_production_reconcile_twice, verify with just check and just
  docs-check, then close bob-cli-109 and mark plan:202612/took_card.md done.
proposed_by: bbugyi200.apollo.bob-cli-109.land
proposed_with: agy/gemini-4-neon-xhigh
bead: bob-cli-109
status: done
---

- **BEAD:**
  [bob-cli-109](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-109/README.md)
- **AGENTS:**
  - [bbugyi200.apollo.bob-cli-109.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-109.land.md)
- **COMMITS:**
  - [e4fcad5](https://github.com/bobs-org/bob-cli/commit/e4fcad51d36e2c4e694cd61ab0b10a84efcc799d)
    — feat(capture): land standalone took gap-note offers with x parity

# Plan: Land Took card (`bob-cli-109`)

## Context

All six phases of `bob-cli-109` (`plan:202612/took_card.md`) and their three nested
child epics (`bob-cli-109.1.1`, `bob-cli-109.5.1`, `bob-cli-109.6.1`) are closed `done`
across `bob-cli`, `bob-plugins`, and `bob-mac-capture`. During `bob-cli-109.land`,
cross-repo integration and follow-up triage were completed (`bob-cli-10r` corroborated
`+1` for the deferred paired Mac benchmark), and the two accepted Took decision records
authorized by `memory_took_decisions = yes`
(`decisions:closing-a-planned-task-asks-how-long-it-took` and
`decisions:took-record-carries-only-closed-task-links`) were published and regenerated.

Two remaining `bob-cli` defects caused by this epic must be fixed before `bob-cli-109`
can close:

1. **Standalone `-T/--took` Gap Note offers** (`bob-cli-109` note #5, `bob-cli-109.5`
   note #2, `bob-cli-109.6` note #1; `plan:202612/took_card.md` §§5.4 & 8).
2. **Hermetic `XDG_STATE_HOME` isolation in
   `settled_day_survives_production_reconcile_twice`** (`bob-cli-109` note #4;
   `src/native/capture/took/assemble.rs:1640-1649`).

No changes are required in `bob-plugins` or `bob-mac-capture`: Obsidian
(`164a-plugin-completion-took-settle.js`, `164b-plugin-completion-took-lifecycle.js`)
and Mac Capture (`CapturePanelModel.swift` -> `presentGapNoteOffer`) already consume
`gap_note.offer` from `bob capture -T` commits, and all nine Mac Took fixtures are
generated with `--dry-run` (which continues to omit `gap_note`).

## Governing decisions

- `decisions:closing-a-planned-task-asks-how-long-it-took` — unplaced `-T` records keep
  `x=` Gap Note offer parity while placed records and `0` stay silent.
- `decisions:took-record-carries-only-closed-task-links` — `-T` writes one fresh
  identity-scoped row without placeholder reuse.
- `decisions:gap-notes-follow-their-stretch` — Gap Note offers and following stay
  ledger-driven and parity-matched with unplaced `x=` tail records.
- `decisions:bob-cli-releases-ride-a-daily-train` — changes are additive; never edit
  `Cargo.toml` versions or `CHANGELOG.md`, and do not use `!`.

## Step 1: Restore standalone `-T/--took` Gap Note offers (`x=` parity)

### Root cause

`src/native/capture/gap_note.rs::gestures_from_items` inspects only
`item.pomodoro_start`, `item.pomodoro_close`, and unplaced `item.pomodoro_past`
(`past.segment.is_none()`). A standalone `-T/--took` capture sets `item.took` and leaves
`item.pomodoro_past` empty, so `offer_from_batch` returns `None` (no `gap_note.offer`,
no human dim hint, and `-g/--gap-note` refuses with `gap_note_unasked`).

### Implementation

1. In `src/native/capture/output.rs`, add an unserialized field on `TookJson`:

   ```rust
   #[serde(skip)]
   pub(super) tail_recorded: bool,
   ```

   Serialized `TookJson` stays byte-identical.

2. In `src/native/capture/task_complete.rs::took_json_from`, set `tail_recorded` to
   `true` if and only if:
   - `settlement.filed_row.is_some()` (`outcome == "recorded"`, never `-T 0`), AND
   - `matches!(request.took, Some(super::took::TookAnswer::Past(ref spec)) if spec.segment.is_none())`
     (unplaced tail records such as `-T 1`, `-T 3`, `-T 3!`, `-T fix2`; never placed
     records such as `-T 1~` or `-T 1~1245`, matching `docs/gap-notes.md` § "Offer
     rule").

   This covers both `TookMode::OpenClose` (Mac capture) and `TookMode::AlreadyDoneToday`
   (Obsidian settle) because both go through `apply_took_settlement` ->
   `took_json_from`.

3. In `src/native/capture/gap_note.rs::gestures_from_items`, push
   `Gesture::TailRecorded` for unplaced recorded Took rows:

   ```rust
   if let Some(took) = item.took.as_ref()
       && took.tail_recorded
       && let Some(row) = took.row.as_ref()
   {
       touched.push((row.line, Gesture::TailRecorded));
   }
   ```

   Verify `finish_gap_note` still omits `gap_note` on `--dry-run` and `stage_gap_note`
   accepts `-g/--gap-note` against the offered pin.

4. Add CLI integration tests in `tests/cli/capture/took.rs`:
   - **Open-task `-T 1` after a noteworthy bracketed gap** (`FIX` `1345-1355`, `now`
     `14:53`, `-T 1` records `READ` `1450-1455`, leaving a 55m gap `13:55–14:50`):
     commit JSON includes `gap_note.offer` with `pin: "1355"`, `start: "13:55"`,
     `end: "14:50"`, `minutes: 55`, `open: false`, and human output prints the dim
     `bob gaps note` hint.
   - **Already-Done-today `-T 1`** (Obsidian settle path) on the same day returns the
     same `gap_note.offer`.
   - **`-T 1 -g "lunch"`** stages `- **1355** lunch` under `## Gaps`, returns
     `gap_note.written` (`at: "13:55"`, `text: "lunch"`), and clears `gap_note.offer` to
     `null`.
   - **`-T 0`** stays silent (`gap_note` omitted) on the same 55m gap.
   - **Placed `-T 1~` and `-T 1~1245`** stay silent (`gap_note` omitted), matching `x=`
     placement rules.
   - **`--dry-run -T 1`** omits `gap_note` in JSON.

5. Read reference memory `docs.md` via `/sase_memory_read` before editing user
   documentation:
   - `docs/gap-notes.md` § "Offer rule": include unplaced `-T/--took` in the
     `Unplaced tail record` row and placed `-T ...~...` / `-T 0` in the `Never` row.
   - `docs/capture.md` § "Recording a past Pomodoro with -T/--took": document `x=`
     parity for `gap_note` offers and `-g/--gap-note` (unplaced records offer; placed
     records and `0` stay silent).

## Step 2: Isolate `XDG_STATE_HOME` in `settled_day_survives_production_reconcile_twice`

In `src/native/capture/took/assemble.rs` around lines 1640–1649,
`settled_day_survives_production_reconcile_twice` invokes `task_status_hooks::run` with
`--retry-timeout 0` without isolating `XDG_STATE_HOME`, causing full-suite
`cargo test --lib` runs to fail with
`'another Bob vault maintenance run is already active'` against the host's shared
`maintenance.lock`.

1. Create isolated `.state`, `.config`, and `.cache` subdirectories inside `vault.path`
   plus an empty vault-local `config.yml`.
2. Pass `XDG_STATE_HOME`, `XDG_CONFIG_HOME`, `XDG_CACHE_HOME`, and `BOB_CONFIG_FILE`
   alongside `BOB_NOW` and `BOB_DAY_FILE` in `TestEnvGuard::set`.
3. Audit the rest of `src/native/capture/took/` to confirm no other test touches host
   state or config without isolation.

## Step 3: Verification and `bob-cli-109` closeout

Do **not** run `just check-full`; file-change verification is `just check`. Do **not**
wait for this commit's SHA, push, or CI before closing `bob-cli-109`: closing the epic
in the same turn as the final code is the normal landing.

1. Run focused tests and full gates:
   - `cargo test --lib took`
   - `cargo test --test cli took`
   - `just docs-check`
   - `just check`
2. Run `sase bead epic-symbols bob-cli-109`. Resolve or re-key any listed entry if one
   exists (expected: none).
3. Run
   `sase bead read bob-cli-109 -r "Confirm no parent bead and get PLAN path before closing"`
   to confirm `bob-cli-109` has no `parent_bead` (none exists; no parent closeout is
   needed) and locate its linked plan file (`plan:202612/took_card.md`, relative path
   `sase/repos/plans/202612/took_card.md`).
4. Close `bob-cli-109` normally (never pass `--force`):

   ```bash
   sase bead close bob-cli-109 --note "<verification summary covering standalone -T Gap Note parity + CLI tests + docs, assemble.rs XDG_STATE_HOME isolation, just check + just docs-check pass, clean epic-symbols, and prior bob-cli-109.land audit, follow-up triage (bob-cli-10r +1), and published decision records>"
   ```

5. Check whether `just symvision` is available (`just --list`); if absent (no
   `symvision` recipe in `justfile`), note it as unavailable.
6. Set `status: done` in the frontmatter of `sase/repos/plans/202612/took_card.md`
   (changing `status: wip` to `status: done`).
7. Finish through `/sase_final`, declaring `commit` for every modified repository (both
   `main` and `plans` once `took_card.md` is updated), and set `bead_action: "close"` on
   the primary repository if the final context includes an `assigned_bead`.
