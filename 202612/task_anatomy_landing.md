---
tier: tale
size: medium
title:
  "Finish landing task anatomy: REOPEN/wire twin drift, Schedule-only pull-forward, and
  the bob-cli-sq closeout"
goal:
  "Close the gaps that epic bob-cli-sq left: pull-forward stops writing into a REOPEN
  LOG (by fixing bob-cli-ry), the bob-plugins split, promotion, and ledger req readers
  learn REOPEN LOG and Gmail wires as their Rust authorities already do, shared split
  and req vectors pin both, and the epic is closed."
decisions:
  pull_forward_scope:
    ask: How far should the pull-forward log lookup fix go?
    choices:
      schedule_only:
        Only a Schedule Log gets the entry (fixes bob-cli-ry; it closes here)
      exclude_reopen:
        Only REOPEN LOG stops matching; Work/Rotten stay wrong and bob-cli-ry stays open
    default: schedule_only
    why:
      Same two call sites; docs and the block-id-prompt twin already promise
      Schedule-only
    answer: schedule_only
proposed_by: bbugyi200.apollo.bob-cli-sq.land
proposed_with: claude/opus
bead: bob-cli-sq
decided_by: auto
status: done
---

- **PARENT:**
  [202612/task_anatomy_marks.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_anatomy_marks.md)
- **BEAD:**
  [bob-cli-sq](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-sq/README.md)
- **AGENTS:**
  - [bbugyi200.apollo.bob-cli-sq.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-sq.land.md)
- **COMMITS:**
  - [2cceb14](https://github.com/bobs-org/bob-plugins/commit/2cceb14b608e1c575b60706fde1663eba8b008da)
    — fix(nav): treat REOPEN LOG and Gmail wires as managed split lines

# Plan: Finish landing task anatomy (bob-cli-sq)

## Why

Epic `bob-cli-sq` (`plan:202612/task_anatomy_marks.md`) has all seven phases closed. Its
land agent checked every phase claim against source and found them accurate: the Rust
classifier knows REOPEN LOG and Gmail wires (`ca6cc4f1`), the TA vectors and
`docs/task-anatomy.md` landed (`48f51a6b`, `895b74e0`, `c1cc6eb3`), the bob-plugins
twins, anatomy forest, and log/link marks landed (`6ed82c08`, `c239fe98`, `b3c3bfc3`,
`38f5880c`), and the memory strands are published (`5b458653`). The TA and `task_reqs`
fixture copies are byte-identical, the plugin anatomy tests pass, and
`sase bead epic-symbols bob-cli-sq` is empty.

Two problems that the epic caused are still open. This tale fixes them and then closes
the epic.

1. **Pull-forward now writes into a REOPEN LOG.** The plan said "Do not widen
   `capture::ManagedTaskLogKind` ... leave pull-forward behavior unchanged". Phase
   `classifier-gaps` (`ca6cc4f1`) added `ManagedTaskLogKind::Reopen` anyway. Both
   pull-forward planners in `src/native/capture_task_toggle/task_update.rs`
   (`plan_task_next` near line 96 and `plan_task_link` near line 200) find their log
   with `capture::sub_bullet::first_direct_managed_log_start`, which matches any kind.
   As a result, a Gmail Task that has a `📬 **REOPEN LOG**` and no Schedule Log (or has
   the REOPEN LOG first) now gets
   `_STAMP · FROM → TODAY_ — 🍅 pulled into today's Pomodoro` written under its REOPEN
   LOG. That is bead `bob-cli-ry`'s bug (already wrong for Work and Rotten logs),
   widened by the epic. `docs/capture.md` ("When the task already owns a direct-child
   `🗓️ **SCHEDULE LOG**` ... No Schedule Log is created for a task that does not already
   have one") and the block-id-prompt twin (`findScheduleLogMarker` in
   `plugins/block-id-prompt/src/040-editor-pomodoro-and-logs.js`) already behave
   Schedule-only.
2. **The JS mirrors of the Rust readers that `ca6cc4f1` changed were never updated.**
   Phase `classifier-twins` updated only the drawer, req-lines, and layout twins. It
   recorded the rest as a `PROPOSED FOLLOW-UP` (bob-cli-sq.2 note #1). In bob-plugins:
   - `bob-navigation-hotkeys` `src/010-requires-and-config.js` and
     `src/030-bullet-blocks-and-logs.js` `parseManagedTaskLogParentBullet`. Its comment
     says it mirrors Rust `parse_managed_task_log_marker`, but it still has no Reopen
     kind. Its callers are split (`256`) and project promotion (`110-project-seed.js`,
     `111-project-seed-reqs.js`, `667-plugin-project-promotion.js`). Today promotion
     files a REOPEN LOG into `## Notes`, which is bob-cli-rt's bug in JS. A split also
     offers the REOPEN LOG as a candidate.
   - `bob-navigation-hotkeys` `src/256-task-split-plan.js` `taskSplitClassifyChild`
     returns `authored` for a Gmail wire. Rust `task_split::plan::collect_candidates`
     never offers `TaskChildKind::Wire`.
   - `bob-navigation-hotkeys` `src/259-task-split-req-carry.js` builds its cursor
     refusal list with `raw.includes(...)`. The list has no REOPEN LOG and no wire. Rust
     `select_candidates` refuses both with `split_managed_line`.
   - `bob-ledger-tools` `src/139-task-reqs.js` `taskReqIsStructuralContainer` has no
     REOPEN LOG and no Gmail wire. Rust `task_reqs::is_structural_container` has both.
     So a link-only mail bullet nested under a req becomes a req note in Ledger Tools
     but not in Rust. The anatomy forest (`264-plugin-task-anatomy-model.js`) composes
     this forest.

   The shared `tests/fixtures/task_split/vectors.json` and `task_reqs/vectors.json` pin
   none of these cases, so the drift passes CI.

**Governing decisions.** `decisions:task-block-anatomy` (one classifier, copied by every
plugin reader through shared vectors; split, merge, move, and promotion carry notes and
logs byte for byte), `decisions:gmail-reply-wait-is-a-tagged-hold` (the wire must stay a
direct child), `decisions:task-log-entries-are-stamped-at-write`,
`decisions:rotten-keeps-are-logged`, and
`decisions:bob-cli-releases-ride-a-daily-train`. For that last one: never edit
`Cargo.toml` versions or `CHANGELOG.md`. Nothing here breaks a CLI or JSON contract, so
no `!`. Read the bob-plugins `AGENTS.md` before you edit there. Open bob-plugins with
`/sase_repo`.

## Step 1 — Rust: pull-forward writes only under a Schedule Log (bob-cli-ry)

> [!decision] pull_forward_scope = schedule_only

- In `src/native/capture/sub_bullet.rs`, add a Schedule-only sibling of
  `first_direct_managed_log_start`, or give it a kind filter, and use it in both
  pull-forward planners. A log counts only when
  `parse_managed_task_log_marker(line) == Some(ManagedTaskLogKind::Schedule)` and it is
  a direct child. If the task has no such log, skip the entry; the scheduled field is
  still retired. Leave `first_direct_managed_log_start` and its other caller
  (`capture_drawers::drawer_insertion`) unchanged. Captures landing above a REOPEN LOG
  is correct (zone 6).
- Add tests beside the existing pull-forward tests, for both `plan_task_next` and
  `plan_task_link`:
  - a task with only a `📬 **REOPEN LOG**`: the future `[scheduled::]` is removed, no
    log entry is written, and `schedule_log` is `None`;
  - a `🛠️ **WORK LOG**` before a `🗓️ **SCHEDULE LOG**`: the entry lands under SCHEDULE
    LOG;
  - only a `🥀 **ROTTEN LOG**`: no entry.
  - Also cover one end-to-end `bob capture` path in `tests/cli` if pull-forward already
    has a CLI test there.
- If you choose `exclude_reopen`, do only the REOPEN carve-out and leave `bob-cli-ry`
  open, with a note.
- Run `cargo test --lib capture_task_toggle` and any capture tests you touched.

## Step 2 — bob-cli: shared vectors pin REOPEN LOG and wires

Follow each fixture README's provenance rules. Compute every expected byte, ID, and
message with the real Rust planner (a throwaway `cargo test --lib` probe printout).
Never guess.

- `tests/fixtures/task_split/vectors.json`. Add cases after SP52:
  - cursor on a direct `- 📬 **REOPEN LOG**` → `split_managed_line`;
  - cursor on a direct wire `- [[mail/2026/thread.md|✉️ Reply thread]]` →
    `split_managed_line`;
  - a count or line-range split on a task with a REOPEN LOG (with one entry), a wire,
    and two notes. Only the notes move. The REOPEN LOG subtree and the wire stay on the
    owner byte for byte.
  - Update `tests/fixtures/task_split/README.md` (the case range and the section table)
    and make sure the Rust vector runner in `src/native/task_split/tests.rs` passes
    them.
- `tests/fixtures/task_reqs/vectors.json`. Add the next RQ case(s):
  - a checkbox nested under a REOPEN LOG entry is not a req (probe `is_req: false`);
  - a req whose child is a link-only `[[mail/…|✉️ …]]` bullet does not list that bullet
    in its `notes`, because `is_structural_container` treats it as a wire.
  - Update `tests/fixtures/task_reqs/README.md`. Run `cargo test --lib task_reqs`.
- `docs/task-split.md` §5.1: the `split_managed_line` row currently lists "Depends-On,
  BLOCKS, LINKS, LINKED FROM, any log". Name the Gmail wire there too. Read
  `sase/memory/docs.md` with `/sase_memory_read` first, then run `just docs-check`.

## Step 3 — bob-plugins: carry REOPEN LOG and wires into the remaining JS readers

All fragments of one plugin share one script scope. Check that every new global name is
unique within its plugin. Nav already has `TASK_REQ_REOPEN_LOG_EMOJI` in `694`, and
ledger already has `TASK_ANATOMY_REOPEN_LOG_EMOJI` in `264`, so pick distinct names.
Keep every hand-edited fragment at or below 1000 lines.

1. **Nav managed-log grammar.** In `010-requires-and-config.js`, add the Reopen emoji
   (`📬`), the canonical `REOPEN LOG` label and the legacy `Reopen log` label, a
   `REOPEN_LOG_PARENT_RE` built with `buildManagedTaskLogParentRe`, and
   `MANAGED_TASK_LOG_KIND_REOPEN = "reopen"`. In `030`, make
   `parseManagedTaskLogParentBullet` return the reopen kind under the same
   emoji-must-agree rule as the other kinds, so that it matches Rust
   `parse_managed_task_log_marker` exactly (see `MANAGED_TASK_LOG_LABELS` and the
   accepted/rejected lists in `src/native/capture/tests/assembly.rs`
   `recognizes_plugin_compatible_managed_log_markers`). Then audit every caller:
   - `findManagedTaskLogParents` filters by kind, so it is unaffected;
   - `planManagedTaskLogEntry` is never called with reopen, so keep it that way;
   - project promotion (`110` near line 162, `111` near lines 367/452/581) now keeps a
     REOPEN LOG as a managed log instead of filing it into `## Notes`;
   - `667`'s `movedLogKinds` notice needs a display label for `reopen` wherever kinds
     map to words.

   Add a promotion test with a REOPEN LOG, mirroring the existing Rotten/Work Log
   promotion tests.

2. **Nav split.** `256` `taskSplitClassifyChild` must return `managed` for a Gmail wire.
   Reuse the nav wire predicate that `classifier-twins` added
   (`taskReqIsGmailWireBullet` in `694-task-reqs-lines-twin.js`, or the layout twin's
   wire path in `696`) with the same folder threading those twins use (configured folder
   when known, else `mail`). In `259`, extend the cursor refusal so a REOPEN LOG and a
   wire both return `split_managed_line`. Prefer the classifier calls over more
   `raw.includes(...)` checks, but keep the existing refusals' behavior.
3. **Ledger req forest.** In `139-task-reqs.js` `taskReqIsStructuralContainer`, add the
   REOPEN LOG (optional `📬`, `REOPEN LOG`/`Reopen log`, optional colon) and the Gmail
   wire (one link-only wikilink under the mail folder; Ledger Tools uses the canonical
   default `mail`, as `264` does). Use a local helper in or before `139` rather than
   calling a `264` function. Confirm that every TA vector still reproduces, since `264`
   composes this forest.
4. **Fixture copies.** Copy the updated `task_split/vectors.json` (and its README) byte
   for byte to `plugins/bob-navigation-hotkeys/scripts/fixtures/task_split/`. Copy
   `task_reqs/vectors.json` (and its README) to all four plugin copies
   (`block-id-prompt`, `bob-ledger-tools`, `bob-navigation-hotkeys`,
   `task-status-cycler`). Keep `scripts/test-task-reqs-twin-copies.cjs`,
   `test-navigation-task-split-vectors.cjs`,
   `test-task-status-cycler-task-reqs-vectors.cjs`, and the Ledger anatomy vector/copy
   tests green.
5. Run `npm run build`, `npm test`, and `npm run docs:check`, then `bob plugins sync`
   (follow the AGENTS.md refusal rules; never `-F` on your own). Known pre-existing
   failure: `scripts/test-editor-update-cpu-performance.cjs` can miss its 14 ms cursor
   budget on a loaded host. It fails identically on a clean HEAD, and bob-cli-s9.15.1.8
   owns it. If it fails, show that it reproduces on clean HEAD and move on. Do not touch
   that gate.

## Step 4 — Verify bob-cli

Run `just check`. At planning time (origin/master `5b458653`) it was red for two reasons
outside this work, both recorded on their active epics:

- `cargo fmt --all -- --check` fails in `tests/cli/task_relate.rs` (from `7a8834c7`,
  recorded on `bob-cli-sd.9.1`);
- 10 lib tests and 2 CLI tests fail with `pomodoro_name_not_configured` (from
  `e812f1b1`, recorded on `bob-cli-su`): `native::capture::tests::assembly::*named*`,
  `completed_multiword_reuse_keeps_spelling`,
  `exact_name_literal_creates_exact_spelling`,
  `native::capture_pomodoro_name::tests::*`,
  `capture::plan_budget::capture_stale_strict_key_allows_session_starts`, and
  `capture::task_toggle::capture_task_toggle_batch_uses_staged_snapshots_and_rolls_back`.

Rebase onto the latest master first; they may already be fixed. If `fmt` still stops
`just check`, check that your own files are formatted (`cargo fmt --all -- --check`
reports only `tests/cli/task_relate.rs`). Then run the remaining check steps yourself:
the gated
`cargo clippy --workspace --all-targets --all-features -- <rustc_gate> <clippy_gate>`
(from `just --evaluate`), then
`RUST_TEST_THREADS=16 cargo test --workspace --no-fail-fast`. Accept only the failures
listed above. Any other failure is yours to fix. Do not run `just check-full`.

## Step 5 — Close out bob-cli-ry and epic bob-cli-sq

Do this in the same turn as the final code. Do not wait for this tale's own commit,
push, or CI.

1. `sase bead close bob-cli-ry --note "<commit(s), the Schedule-only lookup, and the tests you added>"`
   (only under `schedule_only`).
2. `sase bead epic-symbols bob-cli-sq`. It was empty at planning time. Resolve any entry
   that has appeared, by wiring it up, privatizing it, adding a non-test pragma, or
   deleting it per the Symvision epic-whitelist policy, or re-key it to a still-open
   bead that still needs it.
3. Close the epic. Never use `--force`.

   ```bash
   sase bead close bob-cli-sq --note "Lander verified every phase against source: classifier-gaps ca6cc4f1, anatomy-contract 48f51a6b, classifier-twins 6ed82c08, anatomy-forest c239fe98, log-marks b3c3bfc3/895b74e0, link-marks 38f5880c/c1cc6eb3, memory 5b458653; TA and task_reqs fixture copies byte-identical, plugin anatomy vector/copy/marks/e2e-contract tests 15/15, clippy clean, bob-cli-rt/sn closed, epic-symbols empty. Post-epic drift (bob-cli c56a1203..7a8834c7, bob-plugins 52934af1..e1922019) adds no task-child classifier and does not conflict; Mac decodes the new agenda log 'reopen' as .other. Landing tale fixed: <pull-forward Schedule-only commit (bob-cli-ry)>, <nav managed-log grammar/split/promotion + ledger 139 REOPEN/wire commit>, new SP/RQ vectors <ids>. Follow-ups: see the triage note on this bead."
   ```

4. `just symvision`. bob-cli has no such recipe at planning time. If it is still
   missing, say so in your final response.
5. Set `status: done` in the frontmatter of `plan:202612/task_anatomy_marks.md` (the
   PLAN path that `sase bead read bob-cli-sq` shows).
6. `bob-cli-sq` has no `parent_bead`, so there is no parent to close.

## Out of scope

- Gmail wires under project promotion. Rust has no promotion authority and no shared
  vector, so leave promotion's wire handling unchanged.
- The editor CPU gate's task-anatomy coverage, the anatomy forest's `doc.toString()`
  cache check, and the cursor budget. The active editor-perf epic owns all three
  (`bob-cli-s9.15.1.3` / `.8`); see the note on `bob-cli-s9.15.1`.
- Mac parity (`bob-cli-sw`), default-collapsed logs (`bob-cli-sx`), and the Reading-view
  relation/blocks chips bug (`bob-cli-sv`).

## Acceptance

- Pull-forward never writes under a Work, Rotten, or Reopen log. It writes under a
  direct-child Schedule Log or nowhere, and Rust tests prove each case.
- On a task with a REOPEN LOG and a wire, nav split refuses both at the cursor and never
  offers them as candidates. Promotion keeps the REOPEN LOG as a log. The Ledger req
  forest never treats the REOPEN LOG or a wire as a req or a req note.
- The new SP/RQ vectors pass in Rust and in every plugin copy, and the copies are
  byte-identical.
- `npm test` is green except the known cursor CPU budget, and `npm run docs:check` and
  `just docs-check` pass. `just check` is green except the listed pre-existing failures.
  The plugins are synced.
- `bob-cli-ry` (under `schedule_only`) and `bob-cli-sq` are closed, and the epic plan
  file says `status: done`.
