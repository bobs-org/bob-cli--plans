---
tier: tale
title: Glossary terms for Task Template and Task Chip
goal:
  Agents and readers can look up "task template" and "task chip" in the glossary, with
  text that matches what shipped.
size: small
decisions:
  task_template_term:
    ask: Add the Task Template glossary term?
    default: false
    memory:
      - glossary:task-template
    answer: true
  task_chip_term:
    ask: Add the Task Chip glossary term?
    default: false
    memory:
      - glossary:task-chip
    answer: true
proposed_by: bbugyi200.apollo.bob-cli-19q
proposed_with: claude/opus
bead: bob-cli-19q
decided_by: reviewer
decided_via: tui
create_time: 2026-12-28 17:06:11
status: wip
---

- **BEAD:**
  [bob-cli-19q](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-19q/README.md)

# Plan: Glossary terms for Task Template and Task Chip

**Please switch both decisions on before you approve.** They start off only because the
plan checker looks for the request in the chat, and yours is in a bead. Requirement 4 of
`bob-cli-18s` says: "As a part of this change, we should add an excellent new glossary
term for "task chip" and "task template"!" The last plan left them off, nobody reviewed
it, and so the terms were never added. With both off, this plan does nothing.

This work is for `bob-cli-19q`, which settles `bob-cli-19m`.

## The two entries

The texts come from `bob-cli-19m`. Planning checked each sentence against
`docs/task-templates.md`, the Mac shelf page, the Bob Chips page and the deployed plugin
(0.19.0). That led to these changes:

- **Task Template:** a closed or archived task counts as existing, so it is not added
  again.
- **Task Template:** Recent templates are on the capture panel's shelf. The old text
  said "on each machine".
- **Task Chip:** a chip on a closed task adds nothing.
- **Task Chip:** the link goes to the Task chips section of the Bob Chips page.

`decisions:task-chips-name-a-template` governs both entries: a chip names a template and
never holds task text.

> [!decision] task_template_term

Add the strand `glossary:task-template`:

```markdown
---
keyword: Task Template
aliases:
  - named template
---

A named [[capture]] draft under `task_templates` in Bob's config. It stands for tasks
you create again and again, such as a week review and the day summary it starts after.
Date names such as `{yesterday}` and `{last-week.sunday}` are filled in when the
template is used.

A block ID with a date in it means once per date: `^day-{yesterday}` exists once per
day. Using the template again adds only what is missing, and a closed or archived task
counts as existing. A task without a block ID is new every time. The tasks can carry
`#agent`, a [[sase-block]] and [[task-relation]]s like any captured task.

Use one with `bob templates add <id>`, Ctrl+T in Obsidian, the Control-T shelf of the
[[capture-panel]], or a [[task-chip]]. `bob templates check` finds mistakes.

Not a `%t` template, which fills one shape from rows you type and is listed under
**Recent templates** on the shelf. Not a Copy card template (`copy.templates`), and not
a [[recipe]]. See `docs/task-templates.md`.
```

> [!decision] task_chip_term

Add the strand `glossary:task-chip`:

```markdown
---
keyword: Task Chip
aliases:
  - add chip
---

An inline code span in an Obsidian note that starts with `add:` (or `add[LABEL]:`) and
names one [[task-template]], such as `add: week-review`. It never holds task text
([[decisions:task-chips-name-a-template]]).

The `bob-chips` plugin draws it as a pink ＋ capsule with the number of missing tasks.
`⌘↵` or a click adds them. When every task exists the chip shows ✓, and the same press
opens the last one. ✓ means the tasks exist, not that their work is done. Using a chip
never completes the task it sits on.

Tasks go to the note the template names, or else to the chip's own note. `⌘↵` counts
task chips and [[command-chip]]s together. Shift+Click previews the template, and
`Mod+Shift+Y` makes or edits a chip. It adds nothing on mobile, on a closed task, or in
`mail/`, `ref/`, `ref_history/`, `.bob/` and `_conflicts/` notes.

Not a [[copy-chip]], and not a [[task-link]], which points at one task that exists. See
[Bob Chips](https://bobs-org.github.io/reference/plugins/bob-chips/#task-chips).
```

If only one term is on, write its links to the other term as plain words.

## Steps

1. Use `/sase_memory_write`, then create the strand for each decision that is on. Edit
   no other note by hand.
2. Run `sase memory init --no-commit`. It adds the terms to the roster in
   `sase/memory/glossary.md`, `sase/memory/README.md`, `AGENTS.md` and `CLAUDE.md`. The
   flag leaves the commit to the end of the turn, so everything lands together.
3. Run `uv run --project tools/docs bob-docs gen`. It adds the entries to
   `docs/reference/glossary.md`. This is the part of `just docs-gen` that reads memory;
   the other part rebuilds the CLI help pages, which don't change here.
4. Read the diff. It should hold the new files and the generated files above, and
   nothing else. In a trial copy the glossary page gained 42 lines and lost none.

## Checks

- `sase memory read glossary:task-template glossary:task-chip -r "<why>"` prints both
  entries, and `sase memory init --check` names no unresolved link in them. Its warnings
  about `decisions` are older. It also reports new files as untracked until they are
  committed.
- `just docs-check` passes. It includes the check that generated pages are current. The
  docs lint and that check already passed on a trial copy.
- `sase tool run check` is not needed. It tests Rust code, and this change has none.

The disk was more than 90% full during planning, and `bob-plugins` could not be cloned.
The docs tools worked without that clone. If `just docs-check` runs out of space, report
that and don't delete other files to make room.

## Close

1. Record the return with `sase bead return bob-cli-19q`. Use `-e` with this plan's ref,
   because the commit does not exist yet.
   - **Both terms added:** `-o done`. SASE then closes `bob-cli-19m`, so don't close it
     yourself.
   - **One term added, or none because nobody reviewed the plan:** `-o partial`, and
     name what is left. `bob-cli-19m` stays open and already holds the texts, so file no
     new bead.
   - **Bryan reviewed the plan and left both off:** `-o declined`.
2. Run `sase bead close bob-cli-19q --note "<what you verified>"`.
