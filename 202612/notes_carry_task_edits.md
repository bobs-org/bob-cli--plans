---
tier: tale
title: Let %o and %sase share a capture item with notes for an existing task
goal:
  One `@route+id` capture item can file notes on an open task and also tag it with
  `%o:<tag>` or edit its SASE recipe, writing exactly what two separate items would.
size: medium
decisions:
  memory_notes_carry_edits:
    ask:
      Add a decision record for notes that carry task edits, and mark the two records
      that forbid them superseded in part?
    memory:
      - decisions:capture-notes-carry-task-edits
      - decisions:capture-tags-existing-tasks
      - decisions:capture-edits-sase-blocks
    default: true
    corrects:
      Task text, children, drawers, toggles, retypes, relationships, and other
      operations cannot share the item.
    answer: true
proposed_by: bbugyi200.apollo.bob-cli-153--review
proposed_with: codex/gpt-6.3-astra
bead: bob-cli-153
decided_by: reviewer
decided_via: tui
create_time: 2026-12-23 14:12:16
status: wip
---

- **BEAD:**
  [bob-cli-153](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-153/README.md)

# Let %o and %sase share a capture item with notes for an existing task

## Problem

Bryan's draft is refused:

```text
@bob+queued-answer-bullets %o:agent
- See the epic bead for context.
- Think hard about the most reliable, ...
```

> `%o:agent` tags a new task #agent; this item files under an existing task — press `g`
> on its Task Card (or edit the line) to add #agent

`%sase: <recipe>`, `%sase!`, and a child `sase` fence are refused beside notes too. An
existing task already accepts a recipe edit together with `%o:agent`.

The planner checked the installed `bob` in a scratch vault using editor commands and dry
runs. No build, test run, or committed capture verified these observations.

- **Two items already do the job.** `@foo+bar %o:agent %sase: #plan`, a blank line, then
  `@foo+bar` with notes, a drawer, and a requirement previews the right block. Swapping
  the two items gives the same previewed block. The tests below compare actual file
  bytes.
- **The editor and strict parsers disagree.** `bob capture-parse` shows no diagnostic
  for the draft above, and then capture refuses it.
- With bullets present, the TAGS menu disables every row, `%o:a` does not expand, and
  `%sa` does not expand.
- The preview of `bob capture --clip '@foo+bar %o:agent'` shows only the tag edit.
- An empty placeholder row under `@foo+bar %sase: #plan` shows an editor error, although
  strict capture accepts the draft.

## The rule

An item that files notes on an existing task through `@route+id` may also carry catalog
tags, one recipe edit, or both. For example, this arms the task, sets its recipe, and
files both notes in one capture.

```text
@foo+bar %o:agent %sase: #plan
- First note
- Second note
```

- It writes what two items would: first the tag and recipe edit, then the notes, in one
  atomic write. Any refusal writes nothing.
- Tags and the recipe belong to the **task**. Put `%o:agent` before `%sase:` or
  `%sase:<machine>`. The rest of that physical line is opaque recipe text, even
  `%o:agent` or `%c`. A standalone child `sase` fence or `%sase!` also counts as one
  edit.
- "Files notes" means every form that does so today: first-level bullets (plain notes,
  drawer bullets, requirements, nested rows), a same-line note (`Note @route+id`), a
  glued drawer with notes (`@route+id#drawer`), and clip notes (`%c`, `%c<N>`,
  `--clip`). A glued drawer alone still needs content.
- What the notes form already accepts beside the notes keeps working: a separate `#type`
  and the `&`, `*`, `~` relationships.
- Several adjacent `@route+id` targets each take the tag. A recipe still needs exactly
  one target.
- Without note text, authored children or a clip, keep marker-only behavior, including
  bare `@route+id` meaning Ensure Next. Empty placeholders supply no notes.

Unchanged refusals, each keeping its current code:

- `tag_conflict`, project-owned `#hide`, and any tag but `agent` beside a recipe edit;
- closed, missing, ambiguous, and non-task targets when a tag or recipe edit is present
  (`task_tag_closed`, `task_sase_block_closed`), even though notes alone may be allowed;
- `%s<N>` and `%p<N>` on several notes, and `%f`, `%z`, and `!` toggles;
- `%o` or `%sase` on a child line, two recipe edits in one item, and an empty `%sase:`
  on submit;
- `%sase!` while an armed task names a machine other than the default;
- `@route:id` and `^route:id` links, and `--task`, `--task-ref` or `--drawer` with `%o`
  or `%sase`;
- marker-only items with relationships and no notes (`@route+id &other:dep %o:agent`);
- a signed agent adding `#agent` or creating, changing, or removing a task recipe.

Keep the final batch checks in `capture/mod.rs`. After the signed-agent guard, Bob asks
before newly arming a task with unfinished TODOs, including those in the new notes or
recipe. Approval covers the reported markers.

This narrows `decisions:capture-tags-existing-tasks` and
`decisions:capture-edits-sase-blocks`, which let nothing else share the item. It keeps
`decisions:task-owned-sase-blocks`, `decisions:machine-owns-agent-request`,
`decisions:capture-bullets-mirror-the-task-block`,
`decisions:existing-task-links-carry-notes`, `decisions:capture-clip-is-line-owned`,
`decisions:capture-clip-modifiers-say-file-and-now`,
`decisions:same-capture-dependencies`, and `decisions:task-todos-ask-but-never-block`.

## Work in bob-cli

### 1. Strict parser (`src/native/capture_language/`)

- In `item.rs`, keep the existing notes checks in `resolve_sub_bullet_kind_with_sase`
  for an explicit `SubBulletTarget::BlockId` with notes. Carry the tag intents and let
  recipe finalization attach the edit. Preserve drawer and multi-note validation. After
  `apply_execution_reqs` drops empty placeholders, pass the actual child emptiness to
  the second call (currently `!sase_active`). Apply the marker-only relationship guard
  to the final kind, including a reclassified `TaskTag` or `TaskSaseBlock`.
- `item.rs`, `needs_text_modifiers`: stop treating `%o` as needing task text when the
  item files notes, so `@route+id &other:dep %c %o:agent` works.
- In `sase_block.rs`, extend both set and clear in `finalize_strict_sase_block` to
  explicit plus targets with notes. Keep the agent-only tag check and the target-run
  refusal in `draft.rs`. Only a closed, empty inline tail permits a dry-run preload. A
  machine-only tail is a real edit that keeps the payload. A payload-only tail keeps the
  machine. A fence replaces both.
- Drop only the tag refusal from `drawer_bullet.rs`'s `multi_note_marker_message`.
  Update its callers in `item.rs`, `clip_placement.rs`, and `capture/plan.rs`.
- `src/native/task_tag_policy.rs`: accept the `@route+id` notes shape in `reject_shape`
  and `reject_editor_shape`. `CaptureShape::SubBullet` is shared with the `%f` policy,
  which must go on refusing, so change the tag policy and not the shape. Links and
  forced targets keep a refusal, and any copy that still says a tag edit must be alone
  needs rewording.

### 2. Planner (`src/native/capture/plan.rs`)

- Extract one helper from `plan_existing_task_tag_item` and
  `plan_existing_sase_block_item` that edits tags and recipe on an open plus target:
  closed check, `#hide` lane warning, machine-clear guard, summary, and block refs. Both
  marker-only planners call it and keep their output unchanged.
- Run the helper once before the notes planner reads the staged text. Keep one draft
  item so relative references such as `&-` still refer to the previous item. Preserve
  the note result across the single-note, multi-note, and unread clip return paths, with
  `previous_task_line` from before the edit and warnings from both.
- Give `TagEdited` and `SaseBlockEdited` refs the final parent coordinates from the
  matching `SubBullet` ref. A same-file relationship can move the parent.
  `task_blocks.rs`'s `merge_or_start` groups by file and line, so stale edit positions
  can report a second or unrelated block.
- In the tag loop of `plan_capture_item_inner`, skip `line_conflict` and the body splice
  for this form. Otherwise the tag would land on the note text, and a note that mentions
  `#agent` would be refused as a duplicate.
- Convert `TaskTag` or `TaskSaseBlock` with `--clip` to the notes form **before** the
  forced-clip refusal and early marker-only returns in `plan_capture_item_inner`. Reuse
  the normal parent clip injection only when no line has an explicit site.
- `reject_existing_sase_mix` still guards the marker-only planner.

### 3. Output (`src/native/capture/output.rs`)

- Keep `kind: "sub_bullet"` and every field that form reports today.
- Include `task_edit` on a notes item that requests tags or a recipe edit, even if the
  task already matches. Omit it on plain notes and marker-only results.

  ```json
  "task_edit": {
    "summary": "would add #agent and update SASE block on `@foo+bar`",
    "added_tags": ["#agent"],
    "sase_block": "updated"
  }
  ```

  `added_tags` lists only actual additions. `sase_block` is `updated`, `removed`,
  `unchanged`, or `preloaded`, and is omitted when the draft names no recipe edit. Keep
  `block_id`, `inferred_route`, and the original `existing_sase_block` in dry runs so
  the Mac can match previews to targets.

- Human output prints that summary as one line under the notes.

### 4. Editor parser, completion, and rewrite

- In `editor_parse.rs`, use authored children instead of `item.lines.len() == 1` and
  handle the post-requirement placeholder pass (currently gated by `!has_sase_op`).
  Complete notes items stay `sub_bullet`. Marker-only drafts keep `task_tag` or
  `task_sase_block`. A half-typed `- #` must not turn a valid recipe into an error.
- In `sase_block.rs`, update `finalize_editor_sase_block`'s set and clear checks. Keep
  the single-target restriction even when the first member is a valid `SubBullet`.
  Preserve `incomplete` with a `sase_payload` need for an empty tail.
- `capture_complete/`: enable the TAGS rows, the Tag row, the one-letter tag expansion,
  and the `%sa` expansion for a resolved `@route+id` notes item (`auto_apply.rs`,
  `task_tags.rs`, `directives.rs`). `sase_expand.rs` proves its edit by reparsing, so it
  should follow the parser; cover it with a test.
- Skip conflicts against note prose in both the editor's `task_tag_line_error` call and
  the TAGS menu's `resolver_refusal`. Preserve new-task checks, sibling conflicts, and
  raw edge-tag refusals. With a recipe on this existing task, only `%o:agent` can be
  eligible. Keep payload text out of the sibling scan in `directive.rs`
  (`other_task_tag_names_on_line` currently uses `scan_line` without SASE).
- `capture_complete/machines.rs`, `agent_lead`: count the notes form as an existing task
  so the lead carries `requires: {"existing_sase_block": "absent"}`. Withhold the lead
  when the item has a same-line note, because released Mac builds read that text as a
  new task and would skip the check.
- Direct typing and `%sa` can still open the MACHINE menu on a same-line note. For that
  case, reuse the `machine_lands` reparse in `menu_at` to return
  `initial_selection: "none"` for an untouched slot and a matching footer. This prevents
  Return on older clients from silently choosing the default. Preserve explicit machine
  choices and existing defaults on new tasks.
- Add no stored-task reads to completion. Keep the parse, completion, rewrite, and
  dry-run lanes within `decisions:capture-keystrokes-have-latency-budgets`.

### 5. Grammar 59

- Raise `GRAMMAR_REVISION` from 58 to 59 with a doc comment, and update the grammar
  literals in tests, fixtures (`tests/fixtures/capture_sase/parse.json`), and docs.
  Commit `9425a709c` made the previous bump and shows the set of files. If another
  change takes 59 first, use the next number.
- Keep `schema_version` at 1. Mark the commit `feat(capture)!:` and document the
  `--clip` migration. An already successful `--clip '@foo+bar %o:agent'` now files
  clipboard content and changes JSON `kind` from `task_tag` to `sub_bullet`. Omit
  `--clip` for a tag-only edit. See `docs/reference/releases.md`. Do not touch
  `Cargo.toml` versions or `CHANGELOG.md`
  (`decisions:bob-cli-releases-ride-a-daily-train`).

### 6. Help and docs

- Help text in `capture/cli.rs`, `capture_parse.rs`, and `capture_complete/cli.rs`; run
  `just docs-gen` for the generated CLI pages.
- `docs/capture.md`: Tags, SASE recipes, "Several notes at once", "Clipboard notes", and
  grammar history. Lead with Bryan's draft as the example.
- `docs/reference/capture-syntax.md`, `compatibility.md`, `json-outputs.md` (grammar
  example), and `json-capture.md` (`task_edit` and the `--clip` change).
- `docs/develop/capture-performance.md`: the lane cost, measured before and after.

## Work in bob-mac-capture

The app can submit Bryan's draft once Bob accepts it. It checks a minimum grammar and
ignores unknown JSON keys. One presentation rule becomes wrong, though.
`SaseStoredRecipe.atCaret` (`Sources/CaptureCore/SaseMachinePresentation.swift`) treats
an item with body text as a new task. For `Note @foo+bar %sase:` it would report no
stored recipe, bypassing the app's protection against moving a saved recipe.

- Recognise an existing target by Bob's spans: a `sub_bullet_block_id` or
  `task_toggle_block_id` span inside the item. The parse mode cannot tell, because an
  unfinished `%sase:` reports `incomplete`. This keeps the app out of the grammar
  (`decisions:mac-capture-is-a-thin-client`).
- Cover single-item and bulk parses in CaptureCore. For both a same-line note and
  bullets, expect `.unknown` until a preview matches the route and block ID, then
  `.present` for a stored recipe or `.absent` for a confirmed empty target. Include a
  different route with the same ID. `Note @foo^bar %sase:` stays `.absent`.
- Update its `docs/sase-recipes.md` and `docs/task-tags.md` with the notes form.
- Read that repository's `AGENTS.md` first. Run `just portable-check` (on athena if
  Swift is missing locally) and `just docs-check`, then `Scripts/macos-ci-check` before
  landing and `Scripts/macos-ci-check --landed` after the push, both through
  `/sase_monitor`.

Land bob-cli and its capture contract first, then the Mac presentation change
(`decisions:mac-capture-is-a-thin-client`).

## Memory

> [!decision] memory_notes_carry_edits Follow `/sase_memory_write` for the three records
> below. If this is declined, follow that skill's declined-change rule.

- Add the strand `decisions:capture-notes-carry-task-edits` with the rule above, why it
  beat the alternatives (two items, tagging the note text, a new sigil), its cost, and
  what would reopen it (links, closed tasks, or several targets for one recipe).
- In `capture-tags-existing-tasks` and `capture-edits-sase-blocks`, add the new record
  to `superseded_by` (both already have an entry, so it becomes a list) and add one
  back-link sentence. Do not reword the accepted text.
- Run `sase memory init`, then regenerate `docs/develop/decisions.md` with
  `just docs-gen`.

## Tests

- **Oracle.** Run one item and the equivalent two items on identical scratch fixtures
  with the clock and clipboard fixed. Compare file bytes for plain bullets, nested
  bullets, drawer bullets, requirements, a glued drawer with notes, a same-line note
  with and without bullets, header `%c`, a `#type`, and a relationship. Cross these with
  `%o:agent`, a recipe tail, a machine, a child fence where applicable, `%sase!`, and
  tag plus recipe. Place fences before, between, and after bullets.
- Bryan's draft, as a dry run and a commit: `#agent` on the task line, both notes filed,
  one `task_blocks` entry with the tag and note roles. Repeat with `%sase: #plan` on the
  header. Check all three roles, one recipe, `task_edit` and the pre-edit line. Include
  a mirror inserted above the owner in the same file.
- **Agreement.** Compare editor and strict refusals for complete, text-decidable drafts.
  Check incomplete states separately, including an empty `%sase:` that previews the
  notes and stored recipe but refuses submit. Cover `- ` and empty requirement
  placeholders, with and without real children.
- Check the refusals above and unchanged files. Include an invalid stored recipe
  (`sase_invalid`), a failing note or drawer after staging both edits, a conflicting
  second target, and a later item failure. Exercise signed-agent refusal on preview and
  submit for tag and recipe edits separately (`agent_request_refused`).
- Matching tags and recipes still file notes. A new TODO asks before newly arming
  `#agent`. Verify confirmation writes everything together.
- Cover CRLF, multiple targets with a tag, and `--clip` parity with a header `%c`. A
  child clip or saved clip suppresses extra injection. A clipboard failure rolls the
  edit back. Check `--dry-run --no-clip` with an explicit live `%c`.
- Exercise completion and rewrite with bullets below the caret, including the lead's
  `requires`, no lead for same-line prose, and no default selection there after `%sa` or
  direct `%sase:`. A literal `%o:agent` in the payload must neither arm the task nor
  disable the real agent row before the tail.
- Update the now-valid cases in `src/native/capture_language/tests/sase_block.rs`,
  `src/native/capture/tests/sase_blocks.rs`, `src/native/task_tag_policy.rs`,
  `src/native/capture_complete/tests/task_tags.rs` and `tests/cli/capture/task_tags.rs`.
  Keep unrelated refusals. For the multiline expansion test, put the caret at the end of
  the header token, since `raw.len()` would test the child line.

## Finish

1. Run `scripts/dev/bench_capture` with the old and new release binaries as
   `docs/develop/capture-performance.md` describes. Record the before and after times
   for parse, tag and machine completion, recipe rewrite, and dry-run preview. Resolve a
   budget miss or a regression over 20% before landing unless a new decision accepts the
   tradeoff.
2. Run `just docs-gen`, `just check`, and `just docs-check` in bob-cli.
3. Repeat Bryan's draft and the combined example with the newly built
   `bob capture --dry-run` in a scratch vault. Never edit files in the Bob vault.
4. Land both repositories, then record the return and close the bead:

   ```bash
   sase bead return bob-cli-153 -o done -s '<what changed, up to 160 chars>' \
     -v '<how Bryan checks it, up to 240 chars>' -e <bob-cli commit SHA>
   sase bead close bob-cli-153 --note "<what you verified>"
   ```

   If SASE says the bead changed, read it before continuing. The close is refused
   without the return.
