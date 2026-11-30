---
tier: tale
title: Always separate the property card from the ^prj task with a blank line
goal:
  Every project note, new or existing, has one blank line between its closing
  frontmatter fence and its ^prj task.
size: medium
decisions:
  enforce_in_sync:
    ask:
      Should bob projects sync also insert the blank line in every project note,
      backfilling existing notes?
    choices:
      enforce:
        Sync spaces the ~86 existing notes on its next tick and repairs any future drift
      template_only:
        Only new notes are born spaced; the ~86 existing notes stay flush until
        hand-edited
    default: enforce
    why: The task says "always", and sync already owns ^prj hygiene every 15 minutes.
    answer: enforce
proposed_by: bbugyi200.apollo.gk.1
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-11-30 09:39:07
status: wip
---

# Always separate the property card from the `^prj` task with a blank line

Bob task: `^blank-before-prj-task` in `~/bob/bob.md` ("Start always adding a blank line
between property cards and `^prj` tasks!", type FIX). Its screen recording shows Bryan
opening the freshly created `abby_connect_four.md` and adding the blank line between the
closing frontmatter `---` (rendered as the Project Card) and the `^prj` task by hand.

Governing decisions: `decisions:projects-block-from-prj-line` (the `^prj` line is the
project's interaction point, and `bob projects sync` owns its machine-managed hygiene)
and `decisions:bob-cli-releases-ride-a-daily-train` (no `Cargo.toml` version or
`CHANGELOG.md` edits; this change is additive, so it carries no `!`).

## Root cause (already investigated)

- **Where the bad bytes come from.** `abby_connect_four.md` was born at 07:35:43 from
  Bob Navigation Hotkeys' _Create project note from task_. That command runs Templater
  on the vault file `~/bob/_templates/new_project.md`, and the template's closing `---`
  is immediately followed by
  `- [ ] #task #prj (REPLACE WITH PROJECT COMPLETION CRITERIA) #hide ^prj`, with no
  blank line. The plugin deliberately preserves template bytes (see bob-plugins
  `plugins/bob-navigation-hotkeys/src/660-plugin-project-notes.js` and the "creation
  preserves template bytes" test in
  `scripts/test-navigation-project-creation-bytes.cjs`). The seeder
  (`110-project-seed.js` `buildProjectContentFromTask`) then replaces the placeholder in
  place. So the missing line is inherited from the template.
- **The canonical shape already has the blank line.** `bob capture` project-note
  creation (`src/native/capture_project_note.rs`, `contents.push_str("---\n\n")`) writes
  the blank line, and the documented example in `docs/capture.md` ("This creates
  `cash_goog_exit.md`") shows it. No other bob-cli or bob-plugins code builds a project
  note's head.
- **The vault is inconsistent today.** 86 live project notes have `^prj` directly under
  the closing `---`, and 22 have a blank line between them.
- **A blank line is safe for every reader.** The Project Card locator (bob-plugins
  `plugins/bob-ledger-tools/src/249b-plugin-home-card-model.js` `homeCardPrjTask`),
  project reversal (`210-rename-and-line-context.js`, which skips blank lines), and the
  bob-cli scan (`src/native/projects/scan.rs`) all search the whole body. The 22 spaced
  notes already render and sync correctly.

No bob-plugins code change is needed.

## Change 1: fix the vault template (both decision branches)

Edit `~/bob/_templates/new_project.md` so exactly one empty line separates the closing
frontmatter `---` from the `^prj` placeholder line. Change nothing else: the Templater
`<% … %>` expressions, the `## Tasks` section, and the trailing newline stay
byte-identical. Make the edit with an exact one-occurrence replacement of
`"---\n- [ ] #task #prj"` with `"---\n\n- [ ] #task #prj"` (not a regex over the
Templater code), then confirm with `cat -A`. Do not run git in the vault: the vault-sync
service commits and propagates the change on its own. After this, both Obsidian creation
paths (_Create project note_ and _Create project note from task_) produce the spaced
shape at birth.

## Change 2: `bob projects sync` inserts the missing blank line

> [!decision] enforce_in_sync = template_only Skip this whole section. The work is just
> Change 1 plus the "Verify" steps that apply to it.

### Rule

When a project note's single valid `^prj` task is the first line after the closing
frontmatter fence, sync inserts one empty line between them. More precisely:

- It applies to every project note that sync can plan: the note passes `parse_project`
  with no file issues, so it has exactly one valid `^prj`. That covers any project
  status, because spacing is layout, not lifecycle. Notes under `done/`, `_templates/`,
  and the other paths the scan skips stay out of scope.
- It applies only when the line right after the closing `---` _is_ the `^prj` task line,
  at top level, not inside a fence. It never removes or collapses blank lines, and it
  leaves alone any note where other content (an H1, a nav line, prose, or anything else)
  sits between the frontmatter and `^prj`.
- It inserts exactly one line ending, matching the closing fence line's own ending
  (`\r\n` for CRLF notes, `\n` otherwise). Every other byte stays identical: BOM, YAML,
  the `^prj` line, and the final-newline state.
- It is idempotent: the rewritten note plans no further spacing change, so
  `verify_projects_current` stays green.

### Implementation sketch (in `src/native/projects/`)

- `sync.rs`: add a `ProjectChange` variant (suggested name `SpacePrjFromProperties`) and
  a matching `SyncEvent` variant (suggested `PrjSpacing { project_name }`). Wire
  `ProjectChange::event`.
- The planner needs to know whether `^prj` hugs the fence. Record that during
  `parse_project` in `scan.rs`, either as a boolean on `Project` or as the frontmatter
  `body_start_line` (the closing fence's 1-based line number) compared against the
  `^prj` `ProjectTaskLine::line_number`. Then push the change from
  `plan_project_sync_at` after all the existing changes, so its event prints last for
  that project. Do not gate it on the status or terminal checks that gate hoisting.
- `edits.rs` `apply_project_changes`: emit the insertion as a zero-width `TextEdit` at
  the byte offset where the `^prj` line starts (the closing fence span's `next_start`).
  Check that it composes with `prj_line_edit` (which replaces that same line when
  `#hide` or a hoisted schedule changes) and with `remove_frontmatter_scheduled_key`.
  With the current sort, a zero-width edit at the `^prj` start sits after the line
  replacement and does not trip the overlap check, but pin it with a test (below). If it
  gets fiddly, an acceptable alternative is a final post-pass on the edited output that
  re-locates the fence.
- `sync_engine.rs`:
  - JSON: add `lifecycle_event_json` arm `{"kind": "prj_spacing", "project": …}`. This
    is an additive event kind with no `schema_version` bump. Nothing in bob-plugins
    matches on sync event kinds; this was checked.
  - Human: add a `render_lifecycle` arm using the existing prefix and cell styling:
    `would add blank line above ^prj  property card spacing` on dry runs,
    `added blank line above ^prj  property card spacing` on live runs.
  - Summary: add a count helper and append ` · N ^prj lines spaced` only when it is
    nonzero, mirroring how `schedules hoisted` is appended. Leave the legacy fixed
    counts untouched.

### Tests

- Unit (`src/native/projects/tests/sync.rs`, `tests/edits.rs`), covering:
  - the planner emits the change for a flush `^prj` and not for an already-spaced one;
  - no change when an H1 or prose line sits between the fence and `^prj`;
  - no change for a fenced example `^prj`;
  - it applies to a `status: done` project;
  - CRLF preservation, and BOM plus no-final-newline preservation;
  - one combined run where the same note also hoists a leftover frontmatter `scheduled`
    and toggles `#hide`, producing exactly one correct postimage;
  - idempotence: plan, apply, re-plan gives no changes.
- CLI (`tests/cli/projects/sync.rs`): one dry-run case asserting the human line and
  summary suffix, one `-f json` case asserting the `prj_spacing` event, and one live run
  asserting the written bytes plus the scoped commit.
- Fixture fallout: many existing fixtures put `^prj` flush against the frontmatter
  (about 30 files under `src/` and `tests/`). Only tests that run projects sync
  (directly, through `bob tick`, or through `bob nightly`) and assert exact bytes,
  events, or "no changes" can change behavior. Run the full suite. For each failure that
  is not about spacing, change that fixture's input to the spaced shape so the test's
  intent is unchanged. Do not rewrite expected outputs to absorb spacing events, and do
  not mass-edit fixtures that never reach sync.

### Docs and help

- `docs/projects.md`:
  - Add a "Sync Rules" bullet stating the rule above (what triggers it, insert only,
    line-ending and byte preservation, the reported line).
  - Mention the spacing in the intro sentence that lists what `sync` writes.
  - Show the canonical spaced note head in "Project Notes".
  - Add a sample `would add blank line above ^prj` row to the "Examples" output block.
- `bob projects sync` clap `long_about` (`src/native/projects/mod.rs` `sync_command`):
  add one sentence for the rule. Optionally add a clause to the parent `projects`
  `long_about` that lists what sync does.
- Run `just docs-gen` (help text changed) and `just docs-check`.
- No decision record is needed: this is a layout normalization under the existing sync
  ownership, and no memory note becomes false.

## Verify

1. `cat -A ~/bob/_templates/new_project.md` shows `---$`, then `$`, then the `^prj`
   placeholder line, with the rest unchanged.
2. _(enforce)_ `cargo fmt`, `cargo clippy` with the repo's gates, and the full test
   suite all pass. Use the `justfile` recipes the repo already uses for CI.
3. _(enforce)_ Read-only preview against the real vault with the dev build:
   `bob projects sync --dry-run -b ~/bob`. Expect roughly 86 spacing events, each diff
   showing only one inserted blank line. Any other planned change must be one that the
   installed release would also report (compare against the installed
   `bob projects sync --dry-run`). Do **not** run a live sync with the dev build: the
   backfill lands through the normal tick once the daily release train ships this
   change.
4. Commit through the normal SASE flow in bob-cli only. bob-plugins is untouched, so no
   `bob plugins sync` is needed.
