---
tier: tale
title: Finish and land note stamps
goal:
  Stamping a note in Obsidian changes only that note and undoes in one step, a stamp
  never reaches a task title through project or book promotion, and epic bob-cli-xq is
  closed.
size: medium
decisions:
  stamp_project_bullets:
    ask:
      Should a note opened with o/O beside a bullet in a project note's section be
      stamped too?
    default: true
    why: The approved contract stamps these notes, and capture already does.
    answer: true
proposed_by: bbugyi200.athena.bob-cli-xq.land
proposed_with: claude/opus
bead: bob-cli-xq
decided_by: auto
status: done
---

- **BEAD:**
  [bob-cli-xq](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-xq/README.md)
- **AGENTS:**
  - [bbugyi200.athena.bob-cli-xq.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-xq.land.md)
- **COMMITS:**
  - [90bca34](https://github.com/bobs-org/bob-cli/commit/90bca341e13530f034499ec1241e42b5772b19a7)
    — fix(books): drop the note stamp when a requirement becomes a task

# Plan: Finish and land note stamps

## Context

Epic `bob-cli-xq` makes a note added to an existing task lead with
`*YYYY-MM-DD HH:MM* — `. Its three phases landed: bob-cli `2421dbf2` and `6b4b9054`,
bob-plugins `323972ab`. The land agent checked them. Capture, signing, backdating, Gmail
wires, same-draft creation, and `bob task split` all work in a throwaway vault, the
shared fixtures are byte-identical in both repos, and `npm test` is green in
bob-plugins.

Five problems remain. The first two were seen in a real, disposable Obsidian and are
live in Bryan's vault now.

1. **Stamping deletes the file's final newline.** `openLineJoin`
   (`plugins/task-status-cycler/src/199b-open-line-plan.js`) joins
   `taskReqDocument(contents).texts`, which has no entry for the final line ending. The
   resulting edit also spans from the note to the end of the file. Pruning an abandoned
   `o` or `Ctrl+Shift+O` scaffold uses the same helper and loses the newline too.
2. **One Undo removes the typed note along with the stamp.** The flush calls
   `cm.replaceRange(..., "bob.noteStamp")`. Obsidian's Vim adapter ignores that origin
   and dispatches `input.type.compose`, which CodeMirror always merges into the previous
   edit. The unit test only checks that the origin string was passed.
3. **Promoting a stamped note moves the cursor to the start of the title.**
   `getPromoteLineToObsidianTaskRewrite` (`030-task-toggles.js`) reports the whole body
   as replaced, and that range overlaps the `[created::]` insertion. For
   `- *2026-12-13 15:02* — Ping |Alice`, the cursor lands before `Ping`.
4. **Promotion leaks the stamp into a task title.** `Ctrl+]` keeps a note's stamp on the
   requirement it makes. Promoting that task to a project then writes
   `- [ ] #task *2026-12-13 15:02* — Ping Alice [created::…]`. Two writers do this:
   `buildProjectSeedReqTaskLine` in
   `bob-navigation-hotkeys/src/111-project-seed-reqs.js`, and bob-cli's
   `promote_task_line` in `src/native/highlights_ref/overwrite/book.rs`.
5. **`o`/`O` beside a project note's section bullet writes a plain note**, though the
   contract table in `docs/capture.md#task-note-stamps` says those notes are stamped.

### Governing decisions

- `decisions:task-log-entries-are-stamped-at-write`: one stamp per gesture, strict
  writers, tolerant readers, no backfill.
- `decisions:task-block-anatomy`: only rows Bob classifies as notes are stamped, and a
  project note's sections hold its `^prj` task's notes.
- `decisions:drawers-keep-their-names` and
  `decisions:books-are-read-chapter-by-chapter`: promotion keeps its mapping. Only the
  new task's title changes.
- `decisions:bob-cli-releases-ride-a-daily-train`: no `Cargo.toml` version or
  `CHANGELOG.md` edits, and no `!`, since no contract breaks.

No memory note changes.

## bob-plugins

Open it with `/sase_repo` and read its `AGENTS.md`: edit `src/` fragments, run
`npm run build`, and never hand-edit a generated `main.js`.

1. **Final newline.** Make `openLineJoin` restore the original's final line ending when
   the original had one and any line remains. This fixes stamping and pruning together.
   Cover LF, CRLF, a file with no final newline, and text after the task block.
2. **Own undo step, smallest edit.** In the note branch of `flushOpenLineScaffold`
   (`141-plugin-open-line.js`), apply the stamps as one CodeMirror 6 transaction:
   - one change per stamped line, touching only that line's lead (the insertion point,
     or the date-colon text it replaces);
   - the mapped cursor as the transaction's selection;
   - `userEvent: "bob.noteStamp"` and `isolateHistory.of("full")`, loaded the way
     `cyclerReqTypingLoadCodeMirror` in `199a-req-typing.js` does it.

   Have `planOpenLineNoteStamp` return those per-line changes beside `updated`. Find the
   view from `pending.editor.cm` or the adapter's `cm6`. Keep `replaceRange` only as the
   fallback when there is no CodeMirror 6 view.

3. **Promote cursor.** In both branches of `getPromoteLineToObsidianTaskRewrite`, report
   only the removed lead: start at the body, end where the stripped text begins, with
   empty replacement text. A cursor in the words must stay on the same character, and a
   cursor inside the stamp lands at the start of the title. Test with and without a
   trailing `^id`, for plain and checkbox bullets.
4. **Project promotion.** Strip the lead with `stripNoteStamp` in
   `buildProjectSeedReqTaskLine`, for requirements only. A body that already has `#task`
   and every nested or loose note keep their bytes. Do the same in the older
   `buildProjectTaskLineFromChildBullet` (`100-yank-and-paths.js`), which is still
   exported. Cover pending, dropped, signed, and `^id` requirements in
   `test-navigation-hotkeys-project-from-task.cjs`.
5. > [!decision] stamp_project_bullets
   >
   > In a note that owns a `^prj` task, when `o` or `O` starts on an unindented,
   > checkbox-free bullet under a `##` section, arm a `note` scaffold instead of a
   > `legacy` one. Skip sections where `drawer_is_structural_h2_key` is true, such as
   > `## Tasks`. Widen `openLineNoteStampInProjectNotes` from `## Notes` to those same
   > sections. Nested bullets, notebook notes, Pomodoro notes, and lists in other notes
   > stay plain. The inserted bullet itself does not change.

   > [!decision] stamp_project_bullets = no
   >
   > Change no code here. Say in `docs/task-status-cycler.md`, and in the Obsidian part
   > of the bob-cli contract, that `o`/`O` on a project section bullet stays plain while
   > `Ctrl+Shift+O` on the `^prj` line stamps.

6. **Real Obsidian test.** Extend `scripts/test-obsidian-task-settle-undo.cjs` with a
   note fixture that ends in a newline. Press `o` on an existing note, type with
   `Input.insertText`, and leave with Esc. Repeat with `flushOpenLineScaffold("leaf")`
   in place of Esc, and with `Ctrl+Shift+O` on the task line. Assert each time that:
   - the stamped note is right and the rest of the file is unchanged, final newline
     included;
   - one Undo gives back exactly the typed text, and one Redo restores the stamp;
   - an abandoned scaffold leaves the original bytes.
7. **Docs and versions.** In `docs/task-status-cycler.md`, say that the stamp is its own
   undo step and that only the note's line changes. In `docs/bob-navigation-hotkeys.md`,
   add that project promotion drops the stamp from the new task's title. The epic's
   links to the capture contract (in `block-id-defaults.md`,
   `bob-navigation-hotkeys.md`, and `task-status-cycler.md`) open the top of that page,
   because they landed before the contract did. Point them at
   `https://bobs-org.github.io/capture/#task-note-stamps`. Bump `task-status-cycler` and
   `bob-navigation-hotkeys` the way recent plugin commits do, and refresh the docs
   inventory.
8. **Gate and deploy.** Run `npm run build:check`, `npm test`, `npm run docs:check`, and
   `npm run test:e2e:task-settle-undo`. Then run `bob plugins sync`, following the
   repo's rules if it refuses. If only the nav-groups tree-index 30 ms budget fails
   under load, rerun it alone; `bob-cli-vi` already tracks that flake.

Commit subject: `fix(task-notes): stamp only the note and keep its undo step`.

## bob-cli

1. In `promote_task_line`, strip the lead with `strip_note_stamp` when the bullet has no
   `#task`. Extend `classic_promotion_maps_owner_anatomy_one_level_out`, or add a test
   beside it, with a stamped requirement that has a trailing `^id`, a signed one, and a
   stamped loose note that must keep its bytes.
2. Docs, stated once in `docs/capture.md#task-note-stamps` and linked elsewhere:
   - the stamp is also dropped when a requirement becomes a task through project or book
     promotion; add one linking sentence to `docs/task-requirements.md` §8 and to the
     promotion paragraph in `docs/projects.md`;
   - Obsidian shows the stamp as a shorthand, linking to `date-marks.md#stamps`, which
     landed while this epic was open;
   - under the backdating table, a one-line capture that starts with a typed
     `*YYYY-MM-DD HH:MM*` lead needs `\*`, because a leading `*` opens the blocked-task
     picker. As its own bullet under `@route+id` it needs no escape.
3. Run `just docs-gen`, `just docs-check`, and `just check`. Do not run
   `just check-full`.

Commit subject: `fix(books): drop the note stamp when a requirement becomes a task`.

## Closeout

Do this in the same turn as the code. Do not wait for a commit SHA, a push, CI, or a
docs publish.

The land agent already triaged both proposed follow-ups and recorded the results on the
epic:

- The tree-index performance flake from `bob-cli-xq.3` is a duplicate of `bob-cli-vi`,
  which now has that evidence.
- The `#stamps` docs-check failure from `bob-cli-xq.2` is obsolete. `just docs-check`
  now passes every gate on bob-cli `6b4b9054`, so no bead was filed.

1. Run `sase bead epic-symbols bob-cli-xq`. It was empty at planning time. If an entry
   appears, wire the symbol up, make it private, or delete it. Re-key it only to a
   still-open bead that needs it.
2. Run `sase bead close bob-cli-xq --note "<verification>"`. Say what was verified: the
   land agent's checks from the Context above, the five fixes here with their test
   results, the real-Obsidian run, the deployed plugin versions, the integration with
   date-mark shorthands, and both follow-up outcomes. Never use `--force` to make the
   close succeed.
3. Run `just symvision` and confirm it is clean.
4. Set `status: done` in the frontmatter of the epic's plan file,
   `plan:202612/note_bullet_datetimes.md`. Use the PLAN path that
   `sase bead read bob-cli-xq -r "Need the plan path to mark it done"` prints.

The epic has no parent bead, so the landing ends there.

## Done when

- Every gate above passes in both repos, and the fixed plugins are deployed.
- In Obsidian, `o` or `Ctrl+Shift+O`, some text, then Esc changes one line, and one Undo
  removes only the stamp.
- Promoting a task with a stamped requirement gives a clean `#task` title in both a
  project and a book project.
- `bob-cli-xq` is closed and its plan file says `status: done`.
