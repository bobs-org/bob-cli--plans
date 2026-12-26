---
tier: tale
title: Finish filing tasks from Ctrl+Shift+M
size: small
goal:
  A task filed under a heading never runs into the text around it, `bob task restore`
  knows a merged task under any merge label, and epic bob-cli-16l.1 is closed.
proposed_by: bbugyi200.apollo.bob-cli-16l.1.land
proposed_with: claude/opus
bead: bob-cli-16l.1
status: done
---

- **PARENT:**
  [202612/send_task_from_obsidian_1.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/send_task_from_obsidian_1.md)
- **BEAD:**
  [bob-cli-16l.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-16l/bob-cli-16l.1.md)
- **AGENTS:**
  - [bbugyi200.apollo.bob-cli-16l.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-16l.1.land.md)
- **COMMITS:**
  - [25c268b](https://github.com/bobs-org/bob-cli/commit/25c268ba109efc9ad276a78a226e8e40e9335e0f)
    — fix(capture): keep a filed bullet apart from the text beside it

# Finish filing tasks from Ctrl+Shift+M

## Why

All eight phases of epic `bob-cli-16l.1` are done, and the landing checks pass. The land
agent found two things that the epic's own `repair` commit (`2b756907c`) made worse.
This plan fixes them in bob-cli and then closes the epic. Nothing changes in
bob-plugins.

### 1. A filed bullet runs into the text next to it

`repair` moved merged bullets from the end of an area or project section to where plain
capture puts them. That place has no guard for text on the very next line, and Markdown
reads such a line as part of the bullet above it. Seen on `96d30e761`, with `/` between
lines and `(blank)` for an empty one:

| The note has          | Filing "New" writes                       | Obsidian then shows               |
| --------------------- | ----------------------------------------- | --------------------------------- |
| `## Ideas` / `Prose.` | `## Ideas` / (blank) / `- New` / `Prose.` | "Prose." as part of "New"         |
| `- One` / `Lazy.`     | `- One` / `- New` / `Lazy.`               | "Lazy." moved from "One" to "New" |

A blank line after the heading or the bullet avoids it, so most notes are fine. Plain
capture (`@dev#ideas New`) and prose notes have always done this. Records and notebooks
are correct already.

### 2. `bob task restore` reopens a merged task

`bob task merge` now writes the first entry of `relations.merge_labels`, but `restore`
only knows the words "merged into". With `merge_labels: [folded into]`,
`bob task restore -r` puts a merged task back as open. With the default label it
refuses, as it should. Bryan's config has the default, so nothing in the vault is
affected today.

The email question in capture has the same gap: `is_merge_retirement` in
`src/native/capture/mail_close.rs` treats a task merged under another label as a lost
email task.

## Decisions that apply

- `decisions:filing-a-task-goes-through-bob`: bob alone decides where a bullet goes, and
  one planner serves both `bob task merge` and capture `>`. So the fix belongs in the
  helper they share with plain capture.
- `decisions:prose-notes-are-owned-prose`: the author's own lines keep their bytes. The
  fix only adds a blank line next to the new bullet.
- `decisions:bob-cli-releases-ride-a-daily-train`: no version or changelog edits.

## Changes

### Placement, in `src/native/capture/sections.rs`

`plan_bullet_insertion` (plain capture, prose notes) and `bullet_slot_below_heading`
(merges into areas and projects) must keep agreeing. Give both this rule:

- Text directly below the heading: the bullet still goes right under the heading, now
  with a blank line between it and the text. The same holds for a table.
- An unindented text line directly after the last top-level bullet belongs to that
  bullet. The new bullet goes below it.
- Everything else stays byte for byte as it is: sections that are empty, that hold only
  bullets, or whose text follows a blank line. So do lines that start their own block,
  such as a heading, a list item, a quote, or a code fence.

The merge writes through `transplant::insert_fragments_at_byte`, which moves also use.
Do not change what moves write. The extra blank line uses the note's own line ending,
and `landing`, `retired`, and `target.line` must still name the right lines.

Leave task capture into `## Tasks` alone. It has the same defect, older than this epic,
and `bob-cli-17d` tracks it.

### Merge labels

- `merge_hold_keys` in `src/native/gmail/sync/archive_scan.rs` already returns the right
  set: every configured merge label plus "merged into". Move it next to
  `RelationsConfig` in `src/native/config/relations.rs`, and use it in all three places.
- `task_block_has_merge_tombstone` in `src/native/task_move/plan.rs` takes that set.
  Only a restore needs it. Without a readable config, it is just "merged into".
- `is_merge_retirement` reads the LINKS line the way `restore` does and checks the same
  set. The Cancel Log text `📥 merged into` is fixed and stays as it is.

`bob-cli-146` is another bug in that function: it uses a byte offset as a line index. Do
not take it on. If this change happens to fix its example, say so with
`sase bead note bob-cli-146`.

### Tests and docs

- Each fix gets a test that fails without it, next to MG57 to MG65 in
  `tests/cli/task_merge.rs` and in the capture section tests. For placement, cover an
  area and a prose note, by merge and by plain capture, with `\r\n` in one of them.
  Check that a second run is `unchanged` and that `landing` names the bullet.
- `docs/task-merge.md`: extend the section rule ("The bullet goes where…"), add the MG
  rows and their test names. `docs/capture.md`: the sentence "Within the chosen section
  the bullet is inserted…". `docs/task-archive.md#restore`: which labels count.

Run `sase tool run check` and `just docs-check`, plus `just docs-gen` if any help text
changed. Test only in scratch vaults, never in the live one.

## Close the epic

Do this in the same turn, once the checks pass. It does not wait for this work's own
commit, push, or CI. The follow-ups are already filed and noted on the epic.

1. Run `sase bead epic-symbols bob-cli-16l.1`. It listed nothing at landing. If an entry
   shows up, resolve it, or re-key its Justfile line to an open bead that still needs
   it.
2. Record the return on the parent task, which the epic's close needs:

   ```bash
   sase bead return bob-cli-16l -o done \
     -s 'Ctrl+Shift+M still moves tasks, and now files them as notes under any H2, new or existing, with Undo' \
     -v 'In Obsidian, put the cursor on a task, press Ctrl+Shift+M, type #ideas, press Enter. The bullet appears under ## Ideas in this note and the task is cancelled with a link. Undo puts it back.' \
     -e plan:202612/send_task_from_obsidian_1.md \
     -e file:explicit:128b3abd5a30ef467fbb6411
   ```

3. Close the epic normally, never with `--force`:

   ```bash
   sase bead close bob-cli-16l.1 --note "<verification>"
   ```

   In the note, give the evidence from the land agent's notes on the epic, plus the two
   fixes and tests from this plan.

4. bob-cli has no `just symvision` recipe, so skip that step and say so.
5. Set `status: done` in the frontmatter of the epic's plan file,
   `202612/send_task_from_obsidian_1.md` in the plans sidecar.
6. Read `bob-cli-16l`. The epic's close normally closes it too. If it is still open,
   close it with `sase bead close bob-cli-16l --note "<what you verified>"`. It has no
   parent.

## Not in this plan

The other follow-ups from the phases are separate tasks: `bob-cli-173` to `bob-cli-179`
and `bob-cli-17a` to `bob-cli-17d`.
