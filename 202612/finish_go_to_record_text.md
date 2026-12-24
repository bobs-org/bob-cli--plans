---
tier: tale
size: small
title: Keep slash text in record notes and finish the Go To landing
goal:
  Accept /fix as literal text in a record, verify capture, and close bob-cli-12c.1 and
  bob-cli-12c.
proposed_by: bbugyi200.athena.bob-cli-12c.1.land
proposed_with: codex/gpt-6.3-astra
bead: bob-cli-12c.1
status: done
---

- **PARENT:**
  [202612/ctrl_f_go_to.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ctrl_f_go_to.md)
- **BEAD:**
  [bob-cli-12c.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-12c/bob-cli-12c.1.md)
- **AGENTS:**
  - [bbugyi200.athena.bob-cli-12c.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-12c.1.land.md)
- **COMMITS:**
  - [5148ca1](https://github.com/bobs-org/bob-cli/commit/5148ca1cc9a7ed0b40c2b6e186c2fc84e6dbe2e0)
    — fix(capture): keep single-slash words as text in record notes

# Keep slash text in record notes and finish the Go To landing

## What remains

The landing audit for `bob-cli-12c.1` found one remaining grammar rule. With the
restaurant fixture from `tests/cli/capture/record.rs`, try this draft.

```text
Ramen Nagi @eat/
- status:: liked
- category:: Ramen
- Try /fix
```

The installed `f4227af` (grammar 58) reported `record_marker_unsupported` for `/fix` in
`capture-parse` and exited 2 in `capture --dry-run`. Both accepted `//cash` and
`/usr/bin`. The relevant file is identical at `ee4d21a07` (grammar 60). Commit
`2cd09bffc` tied this test for a single slash to the old Go To grammar. The approved
plan retired that grammar everywhere.

## Repair and verify

1. Read
   `sase bead read bob-cli-12c.1 bob-cli-12c -r "Check landing notes, decisions and return"`.
   Review any changes since `ee4d21a07` that affect these paths. Save a baseline for the
   timing comparison in step 3 before changing the parser. In
   `src/native/capture_language/record.rs`, delete the `/query` branch in
   `classify_region_token`. This fixes both `is_edge_task_marker` and
   `refuse_record_markers`. Keep existing record route positions, opaque fields, quotes,
   escapes and genuine marker refusals. Correct the obsolete `//` description in
   `src/native/note_catalog/mod.rs` to name `capture-complete --goto notes`. This
   completes grammar 60 without a new wire shape. Keep the current grammar revision and
   leave versions, changelog, memory and Mac code alone.
2. In `src/native/capture_language/tests/record.rs` exercise strict and editor parsing
   with a configured album. Cover literal slash words in a title, a note, a nested note
   and an update's parent text. Compare with ordinary text at route edges. Keep `%n` or
   another real marker as a refusal control. In `tests/cli/capture/record.rs` use the
   temporary restaurant fixture above and check for `mode: record_note` without the
   marker error or a Go To claim, a dry-run with no write, and committed Markdown
   matching the preview with the literal text. Include the double slash and a path. Keep
   `@eat/`, `+stem`, the first-level `- /` section alias and `@route^id` intact.
3. Verify with `sase tool run check` (the `just check` gate). Do not run
   `just check-full`. Report before and after timings for parsing and previewing a valid
   record on the same isolated fixture and comparable builds. Removing this token check
   adds no processes, scans or I/O. Investigate any regression over 20% or budget miss
   before closing. The original CLI docs gate and Mac verification passed. The shortcut
   change requested in `bob-cli-14h` supersedes the original plan's nonempty-draft
   binding. Preserve Ctrl-F as native caret motion there and Ctrl-Shift-F as search over
   any draft.

The rules governing this fix are `decisions:capture-sigils-say-where-what-how`,
`decisions:record-plus-names-a-sibling`,
`decisions:record-section-bullets-select-record-h2s`,
`decisions:mac-capture-is-a-thin-client`,
`decisions:capture-keystrokes-have-latency-budgets` and
`decisions:bob-cli-releases-ride-a-daily-train`. Preserve the session-local Closed
toggle from `decisions:task-pickers-toggle-closed-with-cmd-x`.

## Finish the landing in the same turn

You own the closeout. Use the existing commits below as evidence before your own commit,
push or CI. No land agent resumes after this tale.

1. Run `sase bead epic-symbols bob-cli-12c.1`. The audit found none. Resolve any entries
   by wiring, privatizing, deleting or using a justified non-test pragma. Re-key only
   for an open later bead that still needs the exemption.
2. Task `bob-cli-12c` requires a return and closes with the delegated epic. Record this
   before closing the epic.

   ```bash
   sase bead return bob-cli-12c -o done \
     -s 'Ctrl-F opens Go To on empty input. Ctrl-Shift-F searches over any draft. Either switches tasks and notes. Slash types # and backslash types %.' \
     -v 'With both updates, try Ctrl-F on empty input. On a draft use Ctrl-Shift-F, filter, toggle twice with Ctrl-F, open a task and reopen Capture. Check the draft and try / and backslash at a new item.' \
     -e 59e2e985031e0717b390ae510bb6ad67f7b2b253 \
     -e ee4d21a071ea2c8e735dbe9dedd5289951509cf3 \
     -e 1171adc6222c13975729d528862e41978ddf0558 \
     -e 14f946e839b976b5493ca8ce1f89ecded385b1dc \
     -e dac3d8a3fdefd917b3af390062508f6740ab03e8
   ```

3. Close normally with the following note, adjusted for actual check results and any new
   drift. If refused, resolve the cited symbols or unfinished work and retry. Never use
   `--force` to advance a successful landing.

   ```bash
   sase bead close bob-cli-12c.1 --note "Verified all three phases, decisions and intervening changes across CLI and Mac. Preserved bob-cli-14h caret behavior and Ctrl-Shift-F over drafts, empty --goto queries, scope switching and draft retention. Grammar 60 gives slash and backslash their new aliases and preserves slash text including record notes. Record regression tests and just check passed. Corroborated bob-cli-12c.1.1 docs issues on bob-cli-zb and bob-cli-rs. No URL task needed after 9edcd7e5e. For bob-cli-12c.1.2, corroborated bob-cli-14r, declined a quota task after ce274e64 fixed it, and filed bob-cli-15j and bob-cli-15k for Undo and null-tip races. Corroborated the bob-cli-12c.1.3 meeting chooser failure on bob-cli-qk."
   ```

4. Run `just symvision` if available (no recipe at audit). Use `/sase_repo` to open
   `plans`, read
   `sase artifact read plan:202612/ctrl_f_go_to.md "Mark the verified epic done"` and
   change only the linked plan's frontmatter to `status: done` in
   `202612/ctrl_f_go_to.md`. Run
   `sase bead read bob-cli-12c.1 -r "Need the parent link"` and
   `sase bead read bob-cli-12c -r "Verify the task return and automatic close"`. If the
   task remains open, verify its scope, supply the return above if missing and run
   `sase bead close bob-cli-12c --note "Verified Go To, retained drafts and both aliases including record slash text."`
   Finish through `/sase_final`.
