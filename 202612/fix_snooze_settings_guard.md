---
tier: tale
title: Fix %z captures failing with "config.yml is outside the vault"
goal:
  A %z snooze captures cleanly alongside closing-label, merge-label, merge-in, and
  transfer gestures, with settings still read-guarded.
size: small
decisions:
  human_relation_rows:
    ask:
      Should a `%z` capture's plain-text summary also print its relation rows (link,
      cancel, complete)?
    choices:
      include:
        Snoozed CLI summaries show their 🪢 / ⊘ / ✓ relation rows like any other capture
      skip:
        Fix only the failure; snoozed CLI summaries keep hiding relation rows (JSON
        unaffected)
    default: include
    why: else `%z` plus a closing label cancels or completes a task with no CLI mention
    answer: include
proposed_by: bbugyi200.apollo.j3
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-15 13:39:20
status: wip
---

# Fix `%z` captures failing with "config.yml is outside the vault"

## Problem

Bob Mac Capture's live preview fails as soon as a `%z<when>` snooze directive is added
to a draft that also carries certain relation gestures. Source: `bob.md` task
`^fix-z-capture` and its screen recording. The draft was

```
Make sure sase-bob epic is progressing! @sase:bob-is-progressing ~~dev:ref-beads1-watcher-failure-alerts|"superseded by" %z1500
```

Without `%z1500` the preview is correct: it links the relation and shows "would cancel
…". With it, bob refuses the whole draft:

```
capture item 1 starting on line 1: /Users/bbugyi/.config/bob/config.yml is outside the vault: prefix not found
```

This reproduces on the Linux CLI with a scratch vault and an out-of-vault
`BOB_CONFIG_FILE` (dry-run and commit fail the same way):

| Draft (config defines the labels)                                                             | Result                                                 |
| --------------------------------------------------------------------------------------------- | ------------------------------------------------------ |
| `N @sase:n ~~dev:old\|"superseded by" %z1500` (`cancel_labels` entry with `dependents: move`) | **fails**                                              |
| same with `"implemented by"` (`complete_labels`, `dependents: move`)                          | **fails**                                              |
| same with `"merged into"` (`merge_labels`)                                                    | **fails**                                              |
| same with a bare cancel label (no `dependents: move`)                                         | ok                                                     |
| same without `%z1500`                                                                         | ok                                                     |
| `N @sase:n ~~dev:old %z1500` (plain link)                                                     | ok, but the CLI summary leaves out the 🪢 relation row |

Bryan's real `~/.config/bob/config.yml` sets `superseded by` with `dependents: move`, so
the gesture in the recording hits the first row.

## Root cause

`plan_capture_batch_inner` (`src/native/capture/plan.rs`, around line 530) calls
`super::snooze::guard_settings` whenever any item has a snooze. `guard_settings`
(`src/native/capture/snooze.rs:38`) is meant to register commit-time **read guards** on
Bob's settings files: `config::config_path()`, the optional explicit config path, and
`<vault>/.obsidian/plugins/obsidian-tasks-plugin/data.json`. To read them, though, it
calls `planner.current_contents(&path)`. That goes through
`CaptureBatchPlanner::ensure_loaded` (`src/native/capture/batch.rs`), which **adds each
settings file to the batch's file table** (`files` / `by_path`).

Everything in that table counts as a batch note. `staged_snapshot()` returns all of it,
and `relations_merge::load_staged_snapshot`
(`src/native/capture/relations_merge.rs:292`) treats every entry as a vault overlay. It
calls `strip_prefix(bob_dir)` and turns a failure into
`"{} is outside the vault: {error}"`. That snapshot is loaded by:

- the relation-dependents path (closing labels with `dependents: move`),
- the relation-merge path (merge labels),
- `<` merge-in (`merge_in.rs`),
- the transfer path (`transfer.rs`).

So any snooze plus any of those gestures fails while the config lives outside the vault,
which is the normal setup. The other `staged_snapshot()` consumers (`dependencies.rs`,
`plan.rs` themes, `relations_dependents.rs`, `overlay_notebook_snapshot`) quietly skip
paths outside the vault. That is why other `%z` drafts work. The in-vault `data.json`
also leaks into those snapshots as a fake "note". It does no visible harm, but it is
wrong for the same reason.

The existing unit test `snooze_batch_guards_task_daily_membership_and_eligibility_reads`
puts its `bob.yml` **inside** the vault tempdir and uses no relation gesture, so it
never caught this.

## Change

### 1. Guard settings without loading them into the batch (`batch.rs`, `snooze.rs`)

- Add a `CaptureBatchPlanner` method next to `guard_merge_read`, for example
  `guard_input_file(&mut self, path: &Path) -> Result<(), CaptureError>`. It reads the
  file straight from disk: `fs::read_to_string`, with `NotFound` mapped to `None` and
  any other error mapped through the existing `CaptureError::io` / `fs_error` style. It
  then calls `self.guard_merge_read(path, text)`. Its doc comment should say it is for
  planning inputs that are **not** batch notes (settings, plugin data). It must never
  touch `files` / `by_path`, so `staged_snapshot()` and every overlay stay note-only.
- Rewrite `snooze::guard_settings` to call that method for each deduplicated path,
  instead of `planner.current_contents(&path)?` followed by `guard_merge_read`. Keep the
  path list and its sort and dedup unchanged.
- The read-guard semantics must not change. `BatchReadGuards::validate` still refuses
  the commit with `NoteChanged` if a settings file changes between planning and commit.
  `guard_merge_read`'s first-read-wins `or_insert` behaviour stays.
- Add a one-line doc note on `ensure_loaded` / `current_contents`: they load a batch
  **note**, and non-note inputs use the new guard method. This keeps the mistake from
  coming back.
- Do not loosen `load_staged_snapshot`'s outside-the-vault error. A staged _write_
  outside the vault is still a real bug that should fail loudly. The fix is to stop
  putting non-notes in the table.

### 2. Print relation rows for snoozed items in the human output (`output.rs`)

> [!decision] human_relation_rows = include In `print_human_item_success`
> (`src/native/capture/output.rs`, the
> `if let Some(snooze) = &result.snooze && snooze.action != "link_now"` branch, around
> line 4603), call the existing
> `print_human_relation_updates(result, &styler, reqs.take())` after the two snooze
> lines and before the early `return`. That prints the 🪢 link, ⊘ cancel-label, ✓
> complete-label, and moved/stayed dependent rows exactly as a normal capture does. Do
> not add consumed-link rows: the snooze `add` already owns its link consumption. JSON
> output is unchanged; it already carries `relation_updates` for snoozed items.

> [!decision] human_relation_rows = skip Leave `output.rs` untouched.

## Tests

- **CLI regression** in `tests/cli/capture/snooze.rs`. Its `Fixture` already keeps
  `bob.yml` _outside_ the vault (`temp/bob.yml` vs `temp/vault`). Add a way to append a
  `relations:` block to the fixture config, or a sibling constructor that does. Then,
  for each of
  - a `cancel_labels` entry with `dependents: move`,
  - a `complete_labels` entry with `dependents: move`,
  - a `merge_labels` entry,

  capture a new task in `jobs.md` that carries `%z<time>` plus a `~~jobs:<id>|"<label>"`
  relation to an existing open task. Run it both dry-run and for real. Assert that the
  run succeeds, that the JSON `snooze.action` is `"add"` with a snoozed row in the day
  file, and that the relation outcome landed: the source is cancelled, completed, or
  merged, and the LINKS / LINKED FROM lines are written. Each case must fail on `master`
  with "is outside the vault". Add one `<` merge-in or transfer case with `%z` if the
  fixture makes that easy.

- **Read-guard drift** in the `snooze.rs` unit test module. Move the fixture config out
  of the vault (a second tempdir) and add a `"config"` drift case to
  `snooze_batch_guards_task_daily_membership_and_eligibility_reads`: rewrite the config
  between `plan_capture_batch` and `write_staged_files_guarded(... validate ...)`, then
  assert the commit refuses with `CaptureFailureKind::NoteChanged`. This proves the
  settings guard is still registered after leaving the file table.
- **Human output** (if `human_relation_rows = include`): a CLI test without `-f json`
  asserts that a snoozed `%z` capture with a cancel label prints both the
  `snoozed until` header and the ⊘ cancel row.
- Run the touched suites (`cargo test --test cli capture::snooze` plus the
  `native::capture::snooze` unit tests), then the repo's standard pre-push checks.

## Governing decisions

- `decisions:capture-task-directives-are-line-owned`: `%z<when>` stays a line-owned task
  directive. This fix does not touch grammar, so there is no `GRAMMAR_REVISION` bump.
- `decisions:mac-capture-is-a-thin-client`: the fix lands only in bob-cli. Bob Mac
  Capture renders bob's preview JSON and needs no change. Its preview starts working
  once the new bob is installed.
- `decisions:bob-cli-releases-ride-a-daily-train`: commit as a plain `fix(capture): …`,
  with no `!` because no CLI or JSON contract breaks. Do not touch `Cargo.toml` versions
  or `CHANGELOG.md`.

## Out of scope

- Any change to `load_staged_snapshot`'s error, or to other `staged_snapshot()`
  consumers.
- Docs: documented behaviour is unchanged (`%z` with closing or merge labels was always
  meant to work).
