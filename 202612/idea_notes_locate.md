---
tier: tale
size: medium
title: Find a task in either note
goal:
  "`@sase+id`, `&sase:id` and `sase:id` find a task in `sase.md` or in its idea note on
  every capture and task command, and `@sase_ideas` is refused as a place for new work."
research:
  - ref: research:202612/idea_notes_for_parked_tasks/idea_notes_for_parked_tasks__final.md
    why:
      Sets that the owner stays the only capture route and that owner+id reaches both
      notes
proposed_by: bbugyi200.apollo.bob-cli-1bq.1.4
proposed_with: claude/opus
bead: bob-cli-1bq.1.4
status: done
---

- **PARENT:**
  [202612/idea_notes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/idea_notes.md)
- **BEAD:**
  [bob-cli-1bq.1.4](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-1bq/bob-cli-1bq.1.4.md)
- **AGENTS:**
  - [bbugyi200.apollo.bob-cli-1bq.1.4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1bq.1.4.md)
- **COMMITS:**
  - [bef91be](https://github.com/bobs-org/bob-cli/commit/bef91be7ebcf27b38e21933547816ac48339473f)
    — feat(capture): find a task in either note of an idea note pair

# Find a task in either note

Phase `locate` (`bob-cli-1bq.1.4`) of `plan:202612/idea_notes.md`. The phase `pair`
already landed `idea_notes::idea_note_of` and `owner_of`, and has no caller for the
first. All work is in bob-cli. No vault note and no memory note changes.

## What changes for Bryan

- With `sase.md` naming `sase_ideas.md`, `@sase+wash-car` works wherever the task is. So
  do `&sase:wash-car`, `*`, `~`, `!`, `<`, `>`, and `bob task merge sase:wash-car …`.
- Links Bob writes name the real file: `[[sase_ideas#^wash-car]]`.
- `Buy milk @sase_ideas` is refused: `sase_ideas holds parked tasks; use @sase`.
- Notes without an `idea_note:` key behave exactly as today.

## The approach

The epic counted about 50 places that turn a route into a file. Most need no edit,
because in capture the parsed route decides both the file and the `[[route#^id]]` link.
So **one pass right after parsing** points each existing-task address at the note that
holds the task. The planners below it stay as they are, and `relative_target` is not
touched.

Commands that take `owner:id` outside capture go through a few shared lookups. Those
lookups use the same resolver.

## 1. The resolver

Add it to `src/native/idea_notes/`, in its own file, with no capture types.

Input: the note the caller's own rules already chose, and a block ID. Output: the note
to use, or a refusal.

| Owner has the ID | Idea note has it | Result                                             |
| ---------------- | ---------------- | -------------------------------------------------- |
| yes              | no               | the owner                                          |
| no               | yes              | the idea note                                      |
| yes              | yes              | refuse, naming both files                          |
| no               | no               | the owner, so today's "no task" error is unchanged |

- "Has the ID" means `NoteTaskScan::by_block_id` is anything but `Missing`. An ID on a
  requirement or a plain line counts, so those errors stay as good as they are now.
- It starts from the owner's key through `idea_note_of`. A note without the key costs no
  extra read. A paired note costs one: the idea note. It never scans the vault itself.
- Given an idea note, it answers that note. `sase_ideas:id` keeps working, even when the
  owner has the same ID.
- `^prj` always answers the owner, because it never moves.
- Refusal code `task_in_both_notes`:
  `^wash-car is in both sase.md and sase_ideas.md; rename one of them`.
- Callers pass their own reader, so a staged, queued, or snapshot text is used where the
  caller has one. Drop the `allow(dead_code)` on `idea_note_of`.

## 2. Capture

**The pass.** Run it in `plan.rs` just after `parsed_items` is known, before
`draft_local_pre_pass`, so every later step sees one address. It also covers the typed
items that `bob task relate` hands over.

- Rewrite `route` for the kinds that name an existing task: `TaskToggle`, `TaskTag`,
  `TaskSaseBlock`, `PomodoroLink`, `SubBullet` with a block ID, and the
  relationship-only owner. Keep `dependency_target` in step.
- Do the same for `--route` with `--task`.
- Do not rewrite kinds that create a task (`TaskWithBlockId`, `Pomodoro`). Keeping new
  IDs unique across the pair belongs to `gates`.
- An ID that an item of the same draft creates is in neither note, so it stays put.
- Transfer sources (`>`), a task or drawer destination, and `<` sources carry their own
  routes. Resolve those too, through `resolve_transfer_note`'s callers, including the
  two `*_pending.rs` readers.
- `fanout` duplicates must still collapse when one target is typed as `@sase+id` and
  another as `@sase_ideas+id`.

**Modifiers.** `&`, `*` and `~` resolve in `resolve_dependency_home` and
`relations.rs:445`. Whole-item `!note:id` resolves in `capture/task_complete.rs` and
`capture/question_answer.rs`. Add an ID-aware wrapper beside `resolve_prerequisite_note`
that reads staged text, and use it in each. `home`, once proven, still wins.

**Check by hand,** since these build a path from a route themselves:
`DependentRef::from_route`, `lookup_open_plus_task`, `existing_task_link.rs` (used by
`bob ref today`), and `pomodoro_past.rs`. Each must get a resolved route or call the
resolver.

**JSON.** `route`, `route_label`, `relative_target` and `target` name the real file, so
they agree with the link. No field is added. The `pickers` phase owns showing
`sase › ideas`.

## 3. Refuse the idea note as a route

- Code `idea_note_holds_no_captures`, message
  `sase_ideas holds parked tasks; use @sase`. When `parent:` gives no owner, say
  `fix its parent: link` instead of naming a route.
- Refuse everything that adds to the note: a task with or without an ID, a section
  bullet, a project note, a bare URL, a lone `@sase_ideas`, `@@sase_ideas`,
  `--route sase_ideas`, and `> @sase_ideas` with or without a section.
- **Allow an address of an existing task,** such as `@sase_ideas+id`. It adds no second
  route, and Bob's own JSON returns that route.
- Put the note-type check beside `taskless_home_refusal`, but keep the exemption above
  separate: the album guard also refuses existing-task kinds. `route_holds_no_tasks`
  must answer true for an idea note.
- `capture-parse` reports the same code and message, with a rewrite to `@sase`, beside
  the prose check at `capture_parse.rs:4646`. Transfer destinations get a third
  `TasklessNote` value, set in `capture_notebooks.rs`.
- `bob bank flag` already refuses it as "not a task home". Give it the clear message.

`bob task move` and `bob ref reparent` refusals belong to `gates`.

## 4. Task commands

| Where                                                                                   | Covers                                                                                      |
| --------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| `task_locator::resolve_task`, plus an ID-aware form of `resolve_note`                   | `bob task merge`, `move --to`, `demote`; `bob agents today`; `close-after`; `highlights -R` |
| `agents/requests.rs`: `resolve_task_indexed`, `resolve_guarded_task`, `located_request` | `bob agents requests`, `anchor`, `bind`, `refuse`, log; `bob questions`                     |
| `snooze/cli.rs`: add, drop, wake                                                        | `bob snooze`                                                                                |
| `task_split/command.rs`: `resolve_request`                                              | `bob task split`                                                                            |
| `relation_gesture.rs`: `resolve_relation_note` callers                                  | `bob task relate`                                                                           |
| `task_move/command.rs`: single-source mode with `-b`                                    | `bob task move sase dev -b id`                                                              |
| `bank/flag.rs`: `resolve_task_target`                                                   | `bob bank flag -a`                                                                          |
| `task_templates/lookup.rs`: `find`                                                      | Templates, so a parked task is not added twice                                              |
| `pomodoro_themes/suggest_cli.rs`                                                        | Type suggestions for one task                                                               |

- Look in the live pair before any `done/` archive.
- `move -b` with several IDs needs them all in one note. If they are split across the
  pair, refuse and name `bob task move --to`.
- Id-less keys (`sase@1a2b3c4d`) stay tied to the file they name.
- Search once more for `by_block_id`, `resolve_detailed(` and `route_label(` after the
  edits. List any place left alone, with the reason, in the closing note.

Left to `pickers`: `capture-complete`, `capture-drawers`, `capture-tasks`,
`capture-task-id`, `capture-targets`, and the Go To lists.

## 5. Tests

- **Resolver:** each row of the table, a requirement ID, `^prj`, no key, a one-way pair,
  a key that names a notebook, and a read counter showing no extra read without a key
  and one with it.
- **Capture** (`tests/cli/capture/`): for a task in the idea note, run toggle, `!`, tag,
  recipe edit, note, drawer note, `:` and `^` links, a link with a close, snooze and
  drop, `&`, `*`, `~`, `!note:id`, `>`, `<`, and a fan-out. Check the file written, the
  link text, and that `sase.md` keeps its bytes when nothing there should change.
- **One draft** that touches a task in each note, and one that creates `^new` and then
  uses it.
- **Both notes hold the ID:** refused in capture and in one command per row above, with
  nothing written.
- **Refusals:** every form in section 3, in `capture`, `capture --dry-run` and
  `capture-parse`.
- **Commands:** one test per row of section 4, in `tests/cli/idea_notes.rs`.
- **Unpaired vault:** existing capture tests pass unedited.

## 6. Speed

`decisions:capture-keystrokes-have-latency-budgets` asks for numbers before and after.

- Build a release `bob` from the base commit and one from the change. Run
  `scripts/dev/bench_capture --json` with both, on the same host, over the `dry-run-*`,
  `parse-*` and `complete-*` lanes. Include `-o dry-run-note-edit`.
- Also time an `@owner+id` dry run on a scratch vault with a large pair. The real vault
  has no pair yet.
- No lane may be more than 20% slower. Record both sets in
  `docs/develop/capture-performance.md` and on the bead.

## 7. Docs

- `docs/idea-notes.md`: add "Finding a task" and "Capture routes", and correct "What
  works today".
- `docs/capture.md` and `docs/reference/capture-syntax.md`: the lookup and the refusal.
- `docs/reference/json-capture.md`: the two codes, and that `route` names the real file.
- Command help changes only where it would now be wrong. If it does, run
  `just docs-gen`.

## Finish

Run `sase tool run check` and `just docs-check`. Then run
`sase bead epic-symbols bob-cli-1bq.1.4`, resolve anything it lists, and close only
`bob-cli-1bq.1.4` with a note of what was verified. Record follow-ups as
`PROPOSED FOLLOW-UP:` notes. Mac Capture should need no change; if it does, record that
too.

The commit is `feat(capture)`, with no `!`: no vault note has the idea note type yet, so
the new refusal breaks nothing that works today.

## Risks

- **A missed place** would say "no task" for a parked task. It could not write to the
  wrong note. The final search and one test per command guard against it.
- **`blocking` and `gates` are being built at the same time** and also touch capture's
  dependency code. Keep edits there small, and rebase before the final check.
- **The mover can move a task while a capture is planned.** The planner already refuses
  to write a note that changed after it was read, so the capture stops and can be run
  again.

## Governing decisions

- `decisions:capture-keystrokes-have-latency-budgets`: no vault-sized work per key, and
  numbers for every lane.
- `decisions:mac-capture-is-a-thin-client`: the lookup lives in Bob only.
- `decisions:notebook-routes-write-notes`: notebook routes do not change.
- `decisions:route-scopes-cover-task-homes`: unchanged; an idea note is not a home.
