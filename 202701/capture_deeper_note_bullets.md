---
tier: tale
title: Let capture notes nest as deep as you indent them
goal:
  A capture draft can hold a sub-sub-bullet, or any deeper one, under any note. The
  draft in Bryan's screenshot previews and saves with the same nesting he typed.
size: medium
decisions:
  depth_record:
    ask: Record that capture notes nest at any depth, replacing the two-level rule?
    default: true
    memory:
      - decisions:capture-bullets-mirror-the-task-block
      - decisions:capture-notes-nest-at-any-depth
    corrects: each under the two-level authored grammar
    answer: true
proposed_by: bbugyi200.apollo.bob-cli-1bv--review
proposed_with: codex/gpt-6.3-astra
bead: bob-cli-1bv
decided_by: reviewer
decided_via: tui
create_time: 2027-01-01 16:27:06
status: wip
---

- **BEAD:**
  [bob-cli-1bv](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-1bv/README.md)

# Plan: Let capture notes nest as deep as you indent them

## The problem

Bryan typed a third-level bullet in the capture panel and got this error:

> capture line 8 must be a column-zero bullet or a two-space nested bullet … deeper
> bullets nest only beneath a requirement (`- [ ] …`)

His draft was `@sase_bob+area-prj-sub-prj`, then `- **Benefits**`, a note under it, and
`    - foo` under that note.

This is a grammar rule in bob-cli, not a Mac bug. Grammar 29 let bullets go past two
levels only beneath a `- [ ]` requirement. The JSON and most writers already handle any
depth. New project notes need one fix for clipboard order.

The old rule also loses text. Each of these previews as OK today and drops the last line
without a word (checked with bob 0.11.0+3.g5bdc7df):

| Draft                                  | Lost          |
| -------------------------------------- | ------------- |
| `Task` / `- a` / `  - b` / `    - %c`  | the clipboard |
| `Task` / `- a` / `      - %c`          | the clipboard |
| `Task` / `- a` / `  - b` / `    - %p1` | the priority  |

## The new rule

**A bullet may sit at most one level below the bullet above it.** Each level is two more
spaces, up to the existing 64-level bound. Nothing else about depth matters.

Saving the screenshot's draft writes (stamps shortened):

```text
	- **Benefits**
		- *2027-01-01 16:00* — There are multiple sase memories … Some examples include:
			- foo
		- *2027-01-01 16:00* — The Glossary Memory Web
```

Only the note that Bob files gets a stamp. Bullets beneath it stay plain, as level-2
bullets do today.

### Where it applies

- New tasks, task lists, and Pomodoro-created tasks.
- Existing tasks: `@route+id`, `@route:id`, `^route:id`, a same-line note, a same-line
  requirement, `#drawer`, and `--drawer`.
- New project notes, under both task rows and sections.
- `@route#section` notes and note lists, `--section`, and `%n` Pomodoro notes.
- Notebook notes: `@nb note`, `@nb` lists, and `@nb+id`. They have their own child
  reader, `notebook_sub_bullets`, which needs the same rule.

### What stays at its own depth

These give each level a fixed meaning, so a deeper bullet has nowhere to go. Keep their
parsing and their error text: records, Work Logs (`x`, `x=`), question answers,
`- #Section` groups in notebooks and records, and notebook creation (`@parent^id@ %n`).

### Requirements do not change

The position checks stay, and now give the right reason at every depth. A checkbox under
a note is `req_parent`, and one in a drawer is `req_in_drawer`; at level 3 both were
`invalid_child_line`. Requirements still stop at 16 deep (`req_depth`).

## Governing decisions

- `decisions:capture-bullets-mirror-the-task-block`: the draft reads like the block it
  writes. Its "Reopens when" names this case: "Authored bullets gain a third level".
- `decisions:task-reqs-are-met-with-their-task`: what a checkbox means is unchanged.
- `decisions:capture-clip-is-line-owned`: `%c` lands where it is typed or is refused. It
  is never dropped.
- `decisions:existing-task-links-carry-notes` and
  `decisions:notebook-routes-write-notes`: the same bullets work on those routes.
- `decisions:drawers-keep-their-names` and
  `decisions:capture-task-directives-are-line-owned`: keep drawer names and check
  markers on the line that owns them.
- `decisions:duplicate-inserts-a-checked-copy`: copied drafts must still parse.
- `decisions:mac-capture-is-a-thin-client`: the change lives in bob-cli only.
- `decisions:capture-keystrokes-have-latency-budgets`: show the lane cost (see Checks).
- `decisions:bob-cli-releases-ride-a-daily-train`: do not touch the version or
  changelog.

## Changes in bob-cli

All paths are under `src/native/` unless noted.

### 1. One admission rule (`capture_language/req_bullets.rs`)

- Reduce `LevelGate` to the level of the last admitted bullet, starting at 0. It admits
  a line when `level <= last + 1`. Drop the checkbox tracking and the free-level
  argument. In a split list the item is level 0. Count its children after `shallower()`.
  Update the gate only when keeping a bullet or slot. A skipped row neither supplies a
  parent nor resets the level. Keep the ancestor stack in `resolve` for checkbox roles.
- Delete `FREE_LEVELS` and `LIST_FREE_LEVELS`, and the `free_levels` parameters of
  `resolve`, `apply_to_execution`, and `apply_to_editor`.
- In `role_for`, remove the "parent is a requirement, or a note of one" test. Keep the
  jump check. In the `Ineligible` arm of `resolve`, refuse only jumps.
- Keep `admitted_authored_lines` in step for completion, selectors, type markers,
  directives, dependencies, and typing aliases. A dependency-only row must stay visible
  to the scanner without becoming a parent. Keep `is_orphaned_line` and
  `child_bullet_cap`.

### 2. Both parsers (`item.rs`, `editor_parse.rs`)

There are four loops: the ordinary and the list loop in each file. They must agree.

- Check for a missing first-level owner before the gate in ordinary items. In both
  `list.ownerless` branches before the loops, use `is_nested()` instead of matching
  exactly level 2. A list item with an owner but no intervening level has a jump.
- Send `%c` slots through the gate too. A slot that skips a level is refused.
- In `draft.rs` recognize bare and spaced placeholders (`    -` and `   -`, also `*` and
  `+`) up to the classifier's cap. Then delete `is_deep_placeholder_row` and its match
  arms. Run the usual checks after masking so a deep `- %c` files and a deep `- %p1`
  fails as at level 2. Rows beyond a host's cap stay `Invalid`. In
  `group_list_blocks_elements`, keep deep placeholders under an owner until its reader
  can apply its cap, so `#Section` still sees them.
- Check `orphaned_nested_bullet` and `empty_child_after_markers` in `capture-parse`.
  Ordinary `capture` gives only the error text for these today.

### 3. Error text (`line.rs`, `req_bullets.rs`)

Both keep the code `invalid_child_line`, and `code_for_message` maps both:

- Skipped level:
  `capture line 8 skips a level; indent it at most two spaces past the bullet above it`
- Malformed line:
  `capture line 8 must be a bullet using "-", "*", or "+" followed by a space or tab, indented two spaces per level, or be left blank`

Keep today's `invalid_child_line_error` sentence for the hosts that stay at two levels.
Remove the "deeper bullets nest only beneath a requirement" hint, and with it
`nests_reqs` and `provisional_req_host`, which exist only to choose that hint.

### 4. Helpers that still stop at two levels

Go through every `TWO_LEVEL_CAP` use. Most only look for a first-level bullet or belong
to a host that stays at two levels, so leave those. These need the full depth:

- `completion.rs`, `project_task_owner_index` and `task_bullet_line`: keep the project
  ` ^` / ` :` ID picker working after a deep row. The owner scan must also accept any
  admitted nested level where it matches exactly `AuthoredDepth::NESTED` today.
- `directive.rs`, `scan_template_line`: templates must see `%t` and saved clips at the
  start of a deep line.
- `rewrite.rs`, `deletion_line_context`: removing the only token on a deep line should
  remove the line, as at level 2.

Keep `type_marker.rs`'s `marker_only_child_lines` capped. The new loops skip a masked
deep `#fix` as a placeholder. Removing the row earlier hides it from the Work Log
reader.

### 5. Notebook notes (`capture_language/notebook.rs`)

- Apply the gate in `notebook_sub_bullets` for notes. Shift list children and slots by
  one level with `shallower()`. Preserve the two-space orphan case. Keep creation and
  `#Section` groups on their capped paths.
- A lone `@nb+id` above bullets calls `fanout_notebook_plus`. It strips each parent
  bullet but leaves its children indented and sets `list: None`. Check for jumps before
  splitting, including before the first parent. Count children one level shallower for
  directive scans and writing. Preserve source offsets and the raw 64-level limit. Leave
  `@nb+id text` unshifted.
- In `editor_view_for_item`, report note and list errors from `notebook_sub_bullets`
  instead of swallowing them with `unwrap_or_default()`. `capture/notebook_note.rs`
  already indents by depth.

### 6. New project clips (`capture_project_note.rs`)

In both loops in `render_project_note_with_clips`, put a nested note's `%c` after all
its children, before its next sibling. Today it lands immediately after the note. Use
`assemble_rows_with_sites` in `capture/clip_sites.rs` as a guide. Slots still replace
their row.

### 7. Copying a task into a draft (`capture_draft/source.rs`)

`bob capture-draft` moves notes up to fit the old limit. Use the parent row's depth plus
one, capped at `AuthoredDepth::MAX_LEVEL`. Requirements still clamp at 16, and `raised`
still counts what moved.

### 8. Grammar 70

Raise `GRAMMAR_REVISION` to 70 with a doc comment. Update current revision numbers in
tests, help and docs, including `docs/reference/json-capture.md`. Keep historical 69s.
`sub_bullet_depths` already carries any level. Document the formerly dropped rows above
in the compatibility entry. Use `feat(capture):` for an additive change. Check existing
`@nb+id` output before ruling out a CLI contract break, which requires `!`.

## No change in Bob Mac Capture

Its editor supports the draft and its grammar gate is a minimum. Task and Pomodoro
previews cap visual indentation at eight levels. Bryan gets the fix when he updates
`bob` on the Mac.

## Tests

Flip the tests that pin the old rule:
`capture_language/tests/{reqs,reqs_lexical,draft, list_children}.rs`,
`capture_draft/tests.rs`, and
`tests/cli/capture/{parse_reqs,reqs_lexical,reqs_refusals,routing}.rs`. Then add:

- **The screenshot's draft**, as a CLI test on an existing task. Check the exact vault
  text, and that `capture-parse` and the dry run agree with the save.
- **Every host listed under "Where it applies"**: three and four levels, exact output.
- **New project tasks and sections**: a level-2 `note %c`, its child, the clip, then a
  sibling, in that order.
- **Notebook lists and `@nb+id`**: check child indentation, a deep `%c` and a jump in
  both preview and save.
- **Hosts that keep their depth**: a third level still fails with today's text,
  including `    - #fix` in a Work Log.
- **Skipped levels**: test both parsers after a dedent, after a placeholder, in a list
  and for a `%c` slot. Check level-3 orphans in ordinary drafts and ownerless lists.
- **No silent loss**: each draft in the table above files its content or is refused.
- **Checkboxes** at level 3 under a note and in a drawer: `req_parent`, `req_in_drawer`.
- **Editor help on a deep line**: pickers, typing aliases, and `#fix` act as at level 2.
  The project ID picker works on a row after a deep one.
- **`capture-draft`**: a task with four note levels copies with `raised: 0`.

## Docs

- `docs/capture.md`: the authored-bullet rule, "Requirement bullets" (replace the
  paragraph on levels 1 and 2), task lists, `sub_bullet_depths`, the
  `invalid_child_line` entry, the completion rule for nested lines, `capture-draft`
  limits, and grammar 70.
- `docs/reference/compatibility.md`: a grammar 70 entry. Leave the history below it.
- `docs/task-requirements.md` and `docs/notebooks.md`: only the lines that state a
  depth.
- Help text in `capture/cli.rs`, `capture_complete/cli.rs`, and `capture_parse.rs`, then
  `just docs-gen`.

## Memory

> [!decision] depth_record Add one record, `decisions:capture-notes-nest-at-any-depth`.
> Claim: a capture bullet may sit at most one level below the bullet above it, at any
> depth, wherever capture files notes; records, Work Logs, answers, section groups, and
> notebook creation keep their own depth. Say why: the draft should read like the block
> it writes, and the cap dropped text. Rejected: a cap of three levels, which only moves
> the wall, and allowing it only under existing tasks.
>
> In `capture-bullets-mirror-the-task-block.md`, add the new record to `superseded_by`
> and one back-link paragraph. Change nothing else in its body. Then run
> `sase memory init`.

## Checks

1. `sase tool run check` and `just docs-check` pass.
2. Compare the old and new binaries with `scripts/dev/bench_capture -b <old> -b <new>`,
   and report the parse, complete, rewrite, and dry-run lanes. A budget miss or a
   slowdown over 20% blocks landing. Only Mac measurements establish Mac p95.
3. With the built `bob`, dry-run the screenshot's draft against a scratch vault. Never
   write to Bryan's vault.

## Finish

Record the return on `bob-cli-1bv` with the commit, then close it with a note of what
was verified. Bryan checks it by updating `bob` on the Mac and typing a third-level
bullet under a note in the capture panel.
