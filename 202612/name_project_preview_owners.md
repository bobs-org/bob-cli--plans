---
tier: tale
title: Name the task on each relationship line of a project preview
goal:
  The terminal preview of a new project says which of its tasks each dependency and
  relation line belongs to, and epic bob-cli-11x.8.1 is closed.
size: small
proposed_by: bbugyi200.athena.bob-cli-11x.8.1.land
proposed_with: claude/opus
bead: bob-cli-11x.8.1
status: done
---

- **PARENT:**
  [202612/project_bullet_relationships.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/project_bullet_relationships.md)
- **BEAD:**
  [bob-cli-11x.8.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-11x/bob-cli-11x.8.1.md)
- **AGENTS:**
  - [bbugyi200.athena.bob-cli-11x.8.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-11x.8.1.land.md)
- **COMMITS:**
  - [49007e4](https://github.com/bobs-org/bob-cli--plans/commit/49007e489d99375315cc2f3c57f7aa8931ceb00e)
    — chore(plans): mark the project bullet relationships epic done

# Name the task on each relationship line of a project preview

This tale finishes epic `bob-cli-11x.8.1`. Its land agent reviewed all six phases at
`70f7281d6` and found one gap that the epic caused. Everything else is verified and
triaged in the landing note on that bead. Do not redo that review.

## Problem

`bob capture` prints one line per dependency or relation. That was clear while a capture
had one owner. A new project can now carry lines for several tasks, and they do not say
which:

```text
[dry-run] ok would capture  1/2  home_trip.md
  - [ ] #task #prj Plan trip #hide ^prj
  6 tasks · sections —
  ⛓ would depend on "Buy milk"  home.md ^milk  [ ] Ready
  🧱 would block "Old work"  work.md ^old  [ ] → [?] Blocked
  🪢 would link to "Call bank" · related to   home.md ^bank
  🪢 "Pack bags" would now link here · after   work.md ^old
```

The last line has a second, older fault that affects ordinary items too. For `~~`, the
line quotes the new task, although the other task is the one that now links here. The
note and ID at the end already belong to that other task. The Mac docs show the right
form, `🪢 "source" now links here`, in `docs/reference/mac-capture/capture-previews.md`.

## Change

The change belongs in `src/native/capture/output.rs`: `print_human_dependency_updates`,
`print_human_blocked_task_line`, `print_human_dependency_line`,
`print_human_relation_updates` and `human_relation_line`.

When the result has a `project_note`, start each line with the owning task's quoted
title:

```text
  ⛓ "Book hotel" would depend on "Buy milk"  home.md ^milk  [ ] Ready
  🧱 "Book hotel" would block "Old work"  work.md ^old  [ ] → [?] Blocked
  🪢 "Pack bags" would link to "Call bank" · related to   home.md ^bank
  🪢 "Old work" would now link to "Pack bags" · after   work.md ^old
```

| Line                       | Owning task                                         |
| -------------------------- | --------------------------------------------------- |
| `⛓` (role `dependent`)     | `dependent_text`, `dependent_block_id`              |
| `🧱` (role `blocked_task`) | `prerequisites[0]`; each `*` update has exactly one |
| `🪢` from `~`              | `source`                                            |
| `🪢` from `~~`             | `target`, named at the end of the phrase as shown   |

- If two owning tasks in the project have the same title, add the ID after the title on
  their lines: `⛓ "Same" ^same-2 would depend on …`. Otherwise leave the ID out.
- Keep the ` · this capture` suffix, the status arrows, the live wording (`depends on`,
  `blocks`, `links to`, `now links to`) and the order of the lines.
- The `already tied by a dependency` line names its owner in the same way.
- For every other capture, change only the `~~` line, so that it quotes the source:
  `🪢 "Old work" would now link here · after   work.md ^old`. `human_relation_line` is
  also called from `relation_gesture.rs`, which gets the same correction.
- Leave the JSON output, schema, grammar and error codes alone. JSON already names both
  ends of every edge.

## Tests

- In `tests/cli/capture/project_relationships.rs`, update the preview lines asserted in
  `a_project_built_from_picks_saves_what_its_preview_showed`. Add one test whose project
  has all four modifiers on different bullets, plus two bullets with the same title.
  Compare whole lines, in a dry run and in a live capture.
- In `tests/cli/capture/relations.rs`, the two `would now link here` assertions should
  check the whole line, including the source's title.
- Check that an ordinary item's `⛓`, `🧱` and `~` lines did not change.

## Docs

Read `docs.md` with the memory skill first. In `docs/capture.md`:

- Under "Relationships on a new project's tasks", show the new lines next to the `⛔`
  example, and state the rule for tasks with the same title.
- In the relation "Human output" section, say that a `~~` line names the task that now
  links here.

## Verify

Run `just check` and `just docs-check`. Both were green at `70f7281d6`, so treat any
failure as new until shown otherwise. This changes printed text only, so no benchmark is
needed. Do not edit versions or the changelog, and do not mark the commit with `!`.

## Decisions

- `decisions:same-capture-dependencies`: previews show the final state of the draft.
- `decisions:mac-capture-is-a-thin-client`: the Mac card reads the JSON, which does not
  change. Its own missing owner names are recorded on `bob-cli-11x`. Do not edit the Mac
  repository here.
- `decisions:bob-cli-releases-ride-a-daily-train`: no version or changelog edits.

## Close the epic

Do this last, in the same turn as the code. Do not wait for the commit, push or CI.
Never use `--force`. If a close is refused, read the reason and fix that.

1. Run `sase bead epic-symbols bob-cli-11x.8.1`. It listed nothing at `70f7281d6`. If an
   entry appears, resolve that symbol before going on.
2. Close the epic:

   ```bash
   sase bead close bob-cli-11x.8.1 --note "<what you verified>"
   ```

   Say in the note that the landing review and the outcome of every proposed follow-up
   are in the epic's own LANDING REVIEW note, that the filed tasks are bob-cli-12j,
   bob-cli-12k and bob-cli-12l, and that the preview now names each owning task. Give
   your `just check` and `just docs-check` results.

3. The justfile has no `symvision` recipe today. Run `just symvision` only if one exists
   by then.
4. In the epic's plan file, `202612/project_bullet_relationships.md` in the `plans`
   sidecar (`sase bead read bob-cli-11x.8.1` prints its path), change the frontmatter
   from `status: wip` to `status: done`.
5. The parent, `bob-cli-11x.8`, is a phase bead and needs no `sase bead return`. Its
   scope was `&`, `*`, `~` and `~~` on `@area^slug@` bullets, with vault and draft-local
   targets, the `^prj` guards kept, and project bullets in the draft table and picker.
   The landing review confirmed each part. Close only that phase:

   ```bash
   sase bead close bob-cli-11x.8 --note "<what you verified>"
   ```

6. Leave `bob-cli-11x` open. Its own land agent is waiting on this phase and will handle
   the issues noted there.
