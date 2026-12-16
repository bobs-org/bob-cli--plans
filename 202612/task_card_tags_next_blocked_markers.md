---
tier: tale
size: small
title: Let Task Card Tags edit Next and Blocked tasks, then land bob-cli-106
goal:
  The Task Card Tags stage writes catalog tags on Next `[*]` and Blocked `[?]` task
  lines in both the Rust contract and its JS twin, pinned by shared vectors, and epic
  bob-cli-106 is closed with its plan marked done.
proposed_by: bbugyi200.athena.bob-cli-106.land
proposed_with: claude/opus
bead: bob-cli-106
status: done
---

- **PARENT:**
  [202612/task_card_tags.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_card_tags.md)
- **BEAD:**
  [bob-cli-106](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-106/README.md)
- **AGENTS:**
  - [bbugyi200.athena.bob-cli-106.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-106.land.md)
- **COMMITS:**
  - [c855c07](https://github.com/bobs-org/bob-cli/commit/c855c073d7ff7a6cbb1bc849c42684236a40e399)
    — fix(tasks): accept Next and Blocked marks in the task-line tag contract

# Tale: Task Card Tags accept Next `[*]` and Blocked `[?]` lines, then close bob-cli-106

## Why

Epic `bob-cli-106` (plan `plan:202612/task_card_tags.md`) shipped the Task Card Tags
stage. All eight phases are closed and verified. The land agent's review found one
unresolved defect that the epic caused:

- The Rust contract's `checkbox_prefix` in `src/native/task_line_tags.rs` accepts only
  these checkbox marks: `' '`, `x`, `X`, `/`, `-`, and `!`. The JS twin's
  `taskTagsCheckboxPrefix` in
  `plugins/bob-navigation-hotkeys/src/018-task-line-tags-twin.js` (bob-plugins) has the
  same list.
- Bob's own checkbox vocabulary also includes Next `[*]` and Blocked `[?]`.
- `apply` therefore refuses every Next or Blocked line with `unfamiliar_layout` / "edit
  the line by hand". The land agent reproduced this in the JS twin: adding `#hide` to
  `- [*] #task Walk the dog [created:: 2026-12-01] ^abc123` refuses, while the same line
  with `[ ]`, `[/]`, `[x]`, or `[-]` works.

This breaks the approved `hide_on_next = yes` decision. Since the epic started, it has
also gotten worse. The recurring close planner (bob-cli `8f8412d15`,
`docs/recurring-tasks.md`) spawns every future-dated next occurrence as `[?]`, so no
waiting recurring task can be tagged from the card.

The stage model already expects these lines. In bob-plugins,
`317-task-card-tags-stage.js` `taskCardTagsTargetStatus` maps `*` to `next` and `?` to
`blocked`, and it builds the "stays Next · skips its daily lane review" and Blocked
agent clauses. Its test masks the bug: it injects `status: "next"` on a `- [ ]` line.
Phase `bob-cli-106.5` recorded this as a `PROPOSED FOLLOW-UP`. Because the epic caused
it, it is epic work rather than a task bead.

Everything else in the landing is already done. Do not redo it:

- The follow-up triage is recorded in a note on `bob-cli-106`.
- The deferred vault sync for `bob-navigation-hotkeys` already ran. The vault stamp is a
  clean deploy of bob-plugins `62d37d52`.
- The landing commit trimmed `docs/reference/configuration.md` back under its 6000-word
  budget, and `just docs-check` passes.

## Governing decisions

- `decisions:task-card-tags-toggle-catalog`: the card may add `#hide` to Next and WIP
  tasks with the lane-review warning. Project sync's `#hide` ownership still disables
  that edit where it applies. This tale makes the claim true for real `[*]` lines.
- `decisions:task-lanes-are-sticky`: Next `[*]` is a sticky lane, and Blocked `[?]` is
  derived. A tag edit never changes the checkbox, and the contract's equivalence proof
  already pins the checkbox run byte for byte.
- `decisions:recurring-occurrences-walk-when-due`: recurring occurrences wait as `[?]`
  until due. Tag edits on them must work, and the "carries to each next occurrence"
  clause stays accurate because the spawn keeps tags.
- `decisions:capture-percent-o-tags-tasks`: the vocabulary stays the closed `%o:`
  catalog. Nothing here changes the catalog or capture grammar.
- `decisions:bob-cli-releases-ride-a-daily-train`: never edit `Cargo.toml` versions or
  `CHANGELOG.md`. This change is additive (the contract accepts more lines), so it gets
  no `!`.

## Steps

### 1. Rust contract (bob-cli, this repository)

- In `src/native/task_line_tags.rs` `checkbox_prefix`, add `b'*'` (Next) and `b'?'`
  (Blocked) to the accepted marks. Keep the existing marks. Bob's marks are listed in
  `src/native/highlights_ref/overwrite.rs::task_status` and
  `src/native/task_status_hooks/model.rs::RankedStatus`. Don't touch the `*` **bullet**
  branch, which is separate: `* [*] …` must parse as a star bullet with a Next mark.
- Check every other use of the checkbox run in the module (`signature`, `is_task_line`,
  and Event Task row handling) so that the new marks flow through unchanged. A tag edit
  must never change the mark.
- `hide_owner` already goes through the projects scan, which treats any mark other than
  `x`/`X`/`-` as open. Confirm that with one test and don't change it.

### 2. Shared vectors (bob-cli)

Extend `tests/fixtures/task_line_tags/vectors.json` (keep `schema_version: 1`, and add
no new groups). Generate every expected value from the real Rust `apply`/`read` output:
for example, run the vectors test with a placeholder and copy the actual value out of
the failure diff. Then review by hand that only the target bytes changed. At minimum:

- `apply`: add `hide` to a `- [*] #task … [created::…] ^id` Next line, inserting before
  `[created::]`.
- `apply`: a clock swap (`#on` → `off`) on a `- [?] #task …` Blocked line with
  `[scheduled:: …]`. The swap must happen in place.
- `apply`: add `agent` to a `[?]` recurring occurrence shaped like the spawn output in
  `tests/fixtures/task_recur/spawn_vectors.json` (with `[repeat:: …]` and the start or
  scheduled fields). The tag goes before the inline fields.
- `apply`: a `* [*] #task …` star-bullet Next line, plus a no-op edit on a `[*]` line
  that returns the input bytes exactly (CRLF included).
- `read`: a `[?]` line reporting present, foreign, and protected tags as usual.
- `hide_owner`: one vector with a `[*]` or `[?]` task in a dated project. The result
  must match the projects model's real answer.

Run `cargo test --lib task_line_tags`. The vectors test must still reject unknown
groups.

### 3. JS twin (bob-plugins)

Open the linked repo with `/sase_repo` (`sase repo open bob-plugins`) and read its
`AGENTS.md`. Edit `src/` fragments only, and never hand-edit `main.js`.

- In `plugins/bob-navigation-hotkeys/src/018-task-line-tags-twin.js`
  `taskTagsCheckboxPrefix`, accept `0x2a` (`*`) and `0x3f` (`?`) as marks, mirroring
  step 1.
- Copy the canonical `tests/fixtures/task_line_tags/vectors.json` byte for byte to
  `plugins/bob-navigation-hotkeys/scripts/fixtures/task_line_tags/vectors.json`, then
  `cmp` the two files.
- In `scripts/test-navigation-task-card-tags-stage.cjs`, replace the masked case in "the
  preview and resolving hide consequence match the staged write". Use a real
  `- [*] #task Focus ^focus` target **without** an injected `status`, and assert:
  - `editPlan[0].after` contains `#hide`;
  - there is no refusal;
  - the "stays Next · skips its daily lane review" clause is present.

  Then add a `[?]` Blocked target case. Adding `agent` must plan an edit and show the
  Blocked agent clause from `317-task-card-tags-stage.js`.

- In `scripts/test-navigation-task-card-tags-commit.cjs`, add a commit of `+#hide` on a
  `- [*]` line through the open-editor transaction path. Assert the exact written line,
  one transaction, and an unchanged `[*]` mark.
- Run `npm run build`, then `npm run build:check` and these suites:
  - `node --test scripts/test-task-line-tags-twin-copies.cjs`
  - `node --test scripts/test-navigation-task-card-tags-stage.cjs`
  - `node --test scripts/test-navigation-task-card-tags-commit.cjs`
  - `node --test scripts/test-navigation-task-card-tags-stage-ui.cjs`
  - `node --test scripts/test-ledger-tools-task-tags.cjs`

  Use `npm test` if time allows. The twin-copies test must run its canonical bob-cli
  comparison rather than skip it.

- Run `bob plugins sync` without `-F`. The vault stamp is a clean deploy of an ancestor
  commit, so a clean descendant sync passes. If sync refuses, follow bob-plugins
  `AGENTS.md` and `docs/develop/deployment.md` exactly. Never pass `-F` on your own.

### 4. Verify bob-cli

Run `just check`, which is the file-change gate. Do not run `just check-full`. Run
`just docs-check` only if you touched docs.

Suggested commit subjects:

- bob-cli: `fix(tasks): accept Next and Blocked marks in the task-line tag contract`
- bob-plugins: `fix(navigation): let Task Card Tags edit Next and Blocked tasks`

### 5. Close out epic bob-cli-106 (final step)

Do not wait on this work's own commit SHA, push, or CI before these steps. Closing the
epic in the same turn as the final code is the normal landing.

1. Run `sase bead epic-symbols bob-cli-106`. It listed no entries at landing time. If
   any appear, resolve each one (wire it up, privatize it, add a non-test pragma, or
   delete it, per the Symvision epic-whitelist policy). Re-key one only to a still-open
   bead that needs it.
2. Close the epic: `sase bead close bob-cli-106 --note "<verification>"`. The note
   should summarize:
   - all eight phases verified against code and commits (bob-cli `1a8d76150`,
     `c7e885915`, `702041dc0`, `a1b3c963c`; bob-plugins `e0a4ba5e`, `89983f41`,
     `cd471020`, `e98c3931`, `cb4c3d13`);
   - the follow-up triage already noted on the epic;
   - the vault sync done by the land agent and the `configuration.md` budget trim;
   - this tale's Next/Blocked fix and its passing checks (`cargo test` focused,
     `just check`, the plugin suites, and `bob plugins sync`).

   Never use `--force` merely to make the close succeed. If the close is rejected for
   leftover `--epic-symbol` entries, finish that cleanup and close again.

3. Run `just symvision` if the recipe exists. This repository's `justfile` had none at
   landing time; if it's missing, say so in the close note rather than inventing a
   substitute.
4. Set `status: done` in the frontmatter of the epic's plan file, the PLAN path that
   `sase bead read bob-cli-106` prints (`plan:202612/task_card_tags.md`). Change only
   the `status: wip` line.
5. The epic has no `parent_bead`, so stop after the epic closes.

## Out of scope

- Moving Bob's ad-hoc tag splices onto `task_line_tags`, and a `bob task tag` writer.
  Both are listed as follow-ups in the epic plan.
- Literal-tag item-edge refusals in `src/native/capture_language/item.rs` (`#off`/`#on`
  and `#agent` on existing tasks). The epic plan deliberately left them as "edit the
  task line" copy.
- The `docs/develop/plugin-apis.md` over-budget warning, which predates the epic and is
  a develop-tier warning, not an error.
