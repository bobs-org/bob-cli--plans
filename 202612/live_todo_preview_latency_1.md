---
tier: epic
title: Finish live TODO previews within the Mac latency budget
parent_bead: bob-cli-15n
goal: Mac Capture paints only the current draft's TODOs and settles new and edited
  task previews within 150 ms at p95, including large notes, with unchanged task counts,
  editing and capture behavior.
phases:
- id: preview-index
  title: Reuse each capture note's structure across task previews
  depends_on: []
  size: medium
  description: 'preview-index: Remove repeated whole-note work from Rust diff and
    TODO annotations, prove output parity and add a reproducible large-note measurement.'
- id: mac-settle
  title: Keep TODO paint current and settle previews within 150 ms on the Mac
  size: medium
  depends_on:
  - preview-index
  description: 'mac-settle: Guard deferred and restored marks, profile and fix scheduling
    with the optimized CLI, and prove paired end-to-end Mac timings and hosted behavior.'
proposed_by: bbugyi200.athena.bob-cli-15n.land
proposed_with: claude/opus
create_time: 2026-12-24 10:29:22
status: wip
bead_id: bob-cli-15n.4
---

- **PROMPT:** [prompts/202612/live_todo_preview_latency_1.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/live_todo_preview_latency_1.md)
- **BEAD:** [bob-cli-15n.4](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-15n/bob-cli-15n.4.md)

# Finish live TODO previews within the Mac latency budget

This is the remaining work from landing `bob-cli-15n`. The draft and both preview paths
are already implemented in bob-cli `380623569` and `d3f6c2a63` and bob-mac-capture
`97f43478`. Preserve their behavior. Read `plan:202612/capture_live_todo_marks.md`
through `sase artifact read` and the landing notes on `bob-cli-15n` for the original
contract. The standalone feature is `bob-cli-15f`.

This plan was first staged at 08:25 on 2026-12-24, but a SASE update broke the land
agent before the proposal reached review. A second landing pass at 10:30 confirmed the
code gaps below in bob-cli `2f94598b8` and bob-mac-capture `f2189e95` and timed the CLI
case again. It did not repeat the Mac timings. Mac master CI run 51594005430 is green on
`f2189e95`, which contains `97f43478`.

The 8 GB M1 measured these **last edit to settled preview** times in ms, from
`bob-cli-15n.3` note 1. The old pair was app `a9e58662` with CLI `7209b3c03`. The first
TODO pair was app `97f43478` with CLI `a34896292`.

| Warm real vault        | Old p50 / p95 | TODO p50 / p95 |
| ---------------------- | ------------: | -------------: |
| New task, all runs     |     120 / 153 |      122 / 186 |
| Note edit, 45 lines    |     128 / 188 |      133 / 305 |
| Note edit, 335 lines   |     155 / 307 |      157 / 358 |
| Note edit, 1,014 lines |     163 / 351 |      171 / 438 |

Even the fastest new-task pair had just 5 ms of headroom. There are two independent
costs. The CLI repeats work for every sibling in a note. The app also spends about 110
ms outside the preview process and has occasional 100–250 ms subprocess intervals on
short notes. The second phase needs the first phase's release binary to separate these
costs.

## 1. Reuse the note structure in bob-cli

1. Keep an untouched release build. Reproduce a dry run with
   `bob capture --dry-run --no-clip -f json -- '@work+ship TODO: verify'`. In an
   isolated synthetic vault use a Tasks-enabled area `work.md` containing
   `- [ ] #task Ship ^ship` and unique roughly 95-byte sibling task lines. Compare 45,
   335, 1,014 and 1,500 lines with an equivalent number of plain child bullets, and
   repeat with `TADO`. On athena `f354f4a1e` the 1,500-line edit took about 353 ms with
   siblings, 342 ms with the near miss and 46 ms with bullets. The second pass measured
   the medians below there, in ms. A 2,500-line run had 24 of 25 sampled stacks inside
   `TaskBlockTracker::finish` in `block_diff::drawer_line_map`, so the TODO marks are
   not the main cost.

   | Lines | Sibling tasks, `TODO` | Sibling tasks, `TADO` | Plain bullets, `TODO` |
   | ----: | --------------------: | --------------------: | --------------------: |
   |    45 |                    17 |                    17 |                    15 |
   |   335 |                    44 |                    41 |                    18 |
   | 1,014 |                   182 |                   178 |                    29 |
   | 1,500 |                   355 |                   352 |                    41 |

2. In `src/native/capture/block_diff.rs` the task loop calls `capture_drawers::drawers`,
   which builds line spans and a Markdown index from scratch every time. Use
   `drawers_in` with shared spans and `scan.markdown`, as the drawer catalog already
   does and as `2f94598b8` did for `recognize_drawer_header_in`. Keep H2 drawers. In
   `capture/task_blocks.rs`, build the needed line offsets and annotation maps once per
   relevant original, moved origin or final snapshot and reuse them across cards. Avoid
   per-card whole-note clones and rebuilding `task_block_line_range` from byte zero.
   Preserve the before side for removed rows and the after side for other rows,
   including requirements, answers, merge origins and clip marks. Keep the section and
   ledger paths separate.
3. In `capture/todo_rows.rs` group `mark_new_tasks` by target. Reuse one verified final
   snapshot and detector per relevant note. Eliminate the full-string comparison and
   prefix walk in `note` and `task_block_text` per marked task. Use indexed byte
   boundaries and precompute card coverage from non-removed lines once per target.
   Preserve ID-less line forwarding, unique block identities, nested owners, the project
   fallback and the one-pill rule. Keep uncertain matches plain. Check the draft path
   too. The linear `copied_lines.iter().find` in `capture_language/todo_marks.rs`
   repeats for every marked child. Use the parser's ordered line starts for direct or
   binary lookup while preserving the parent and template source mapping.
4. Extend `capture/tests/preview_todos.rs` and the relevant parser and diff tests. Count
   structural passes and file opens as well as detector reads over many new tasks and
   many cards in one note. Include identical lines, CRLF, no final newline, a comment
   above an ID-less task, a moved task and a later edit. Verify byte-equivalent JSON and
   human output at a fixed time, dry-run/write parity, and unchanged arming and digest
   behavior. Retain the transfer of a marked task into a notebook (faded source, plain
   destination), a described relation and shared Keep warning vector TT41. Add a task
   that holds one of Bob's warning rows, which `2f94598b8` made the managed kind
   `TaskChildKind::Warning`. Those rows never count as TODOs.
5. Add a repeatable existing-task note edit case to the benchmark using
   `scripts/dev/bench_capture`'s controlled `--link-draft` support. Check the selected
   target size and whether the response actually contains the expected task card and new
   note. Cover it in `scripts/dev/test_bench_capture.py` and document the invocation in
   `docs/develop/capture-performance.md`. Keep real names and note contents out of
   reports. Leave unrelated cache seeding and cleanup to `bob-cli-13t` and `bob-cli-xk`.
   Then time the case in `bob-cli-147`, a dry run of `@work+ship %o:agent` in a
   1,500-task note, if agent restrictions on arming allow it. Record the result as a
   note on your own phase bead. That bead stays open for the land agent to judge.

Follow `decisions:task-block-anatomy`, `decisions:drawers-keep-their-names`,
`decisions:task-reqs-are-met-with-their-task`, `decisions:questions-file-before-done`,
`decisions:capture-bullets-mirror-the-task-block`,
`decisions:capture-notes-carry-task-edits`, `decisions:existing-task-links-carry-notes`,
`decisions:task-owned-sase-blocks`, `decisions:capture-edits-sase-blocks`,
`decisions:capture-task-directives-are-line-owned`,
`decisions:capture-percent-o-tags-tasks`, `decisions:capture-clip-is-line-owned`,
`decisions:capture-clip-modifiers-say-file-and-now`,
`decisions:same-capture-dependencies` and `decisions:notebook-routes-write-notes`. Read
`docs.md` via `/sase_memory_read` before docs changes. Run `sase tool run check`,
`just check-scripts` and `just docs-check`.

## 2. Keep Mac paint current and meet the end-to-end budget

Open `bob-mac-capture` with `/sase_repo`, read its `AGENTS.md` and read `tailnet.md` via
`/sase_memory_read` before Mac access. Keep an untouched app build. Use disposable
source copies, private release builds, caches and isolated app state. Leave the
installed app and Bryan's checkout alone.

1. In `Sources/BobMacCapture/CapturePanelModel.swift` require the current analysis
   generation when applying TODOs. `todosToPaint` currently accepts any non-nil applied
   generation, `paintDeferredHighlighting` can reuse `latestParse` after invalidation
   and `clearPickerMarkerHighlight` restores cached headers by draft bytes alone. Bind
   restoration to the accepted generation and client, and compare exact UTF-8 bytes
   including the live editor. During selection or marked text defer attribute mutation
   until a current paint is possible. Avoid losing the deferred repaint on collapse.
   Preserve syntax, diagnostics, LSP body ink, caret, undo and line height. Add bounded
   hosted tests for a deferred paint across invalidation followed by the same bytes,
   client replacement during a picker wash, stale replies after rapid edit/delete, and
   successful fresh repaint. Use the current generation when injecting an accepted parse
   in tests. Verify that a selection-only refresh can still restore gold when its
   current parse lands.
2. Profile the app with the optimized CLI before changing scheduling. Separate the wait
   before parsing, parse subprocess, presentation, main-thread apply, preview launch,
   process execution, pipe drain, decode and apply. Use metadata-only timings. Check
   actual waits first. The model's default `debounceNanoseconds` is zero.
   `startQueuedAnalysisIfIdle` normally begins after SwiftUI draws and awaits
   `previewTask` before taking queued work. `beginRecipeParse` demonstrates early
   off-main launch.
3. Remove the measured waits. For idle eligible requests, overlap parse with drawing the
   key and start the preview promptly once the same generation's parse and picker
   decision permit it. Check lane waiting, launch priority and termination delivery in
   `Sources/CaptureCore/BobProcessClient.swift` if process tails persist. Preserve one
   in-flight request and the newest waiting request per lane, timeouts, concurrent
   drains, cancellation and stale-result rejection. Never speculate about clipboard
   permission, bypass rewrite or picker gates, reuse a held preview to submit, or move
   the settle signpost before application. Test the slow-child and burst cases with a
   bounded fake process. Exercise the existing live TODO, held-preview, composition,
   completion, clipboard and submission suites. Include a marked draft that refreshes
   after leaving the relation label prompt added in Mac `f2189e95`. Keep its
   confirmation and focus behavior.
4. Follow `decisions:mac-capture-is-a-thin-client`,
   `decisions:recipe-completion-has-one-contract`,
   `decisions:similar-tasks-are-a-settled-heads-up` and
   `decisions:idle-capture-shows-ledger-agenda`. Keep the shared visual treatment.
   Compare hosted renders of the armed example, folded note and closed task to the
   previous green run 51579217889. The unrelated syntax contrast report is
   `bob-cli-15s`.
5. Run `just portable-check`, `just check-scripts` (includes `docs-test`) and
   `just docs-check`. Best effort on a disposable Mac copy without Git or build
   products, run `Scripts/bundle.sh` and `just typecheck-tests`, then remove the copy.
   Use `/sase_monitor` for `Scripts/macos-ci-check` before landing Swift and
   `Scripts/macos-ci-check --landed` after every push. Only the script's verified
   identical-file match can end the wait early. Check every failed step and record the
   exact tested tree and CI results.

## Evidence required from both phases

Keep `decisions:task-todos-ask-but-never-block` and
`decisions:capture-keystrokes-have-latency-budgets` intact. Bob owns grammar, task
detection, confirmation and writes. No new per-key processes, vault walks, schema or
grammar changes. Preserve versions and changelog per
`decisions:bob-cli-releases-ride-a-daily-train` and
`decisions:mac-bob-comes-from-ci-builds`. Use synthetic vaults for writes, read-only
real-vault measurements, and `/sase_monitor` for long commands.

- Record exact revisions, sample counts, p50, p95 and output bytes for matching release
  builds with `scripts/dev/bench_capture --json -w 2 -r 20 -b BASE -b CANDIDATE`.
  Compare plain, typed, link and after-commit parse lanes, plain, typed, routed and link
  dry runs, and controlled short, multiline and existing-task drafts. Use private caches
  and the same warm vault on both sides. Respect agent restrictions on arming even in
  dry runs.
- Phase 2 repeats the CLI comparison on the reference Mac and verifies the app with both
  fixes against the pre-feature pair. Alternate builds under matched conditions. Use
  `Scripts/capture-perf-report --input LOG --format json` with a separate log per
  process, session and scenario. Include at least 20 intended settles per build per
  scenario, corrections and final keys of bursts. Account for every intended final edit.
  Record sample counts and p50/p95 for `apply-parse-ui`, `keystroke-to-paint` and
  `preview-settled` per scenario. Include the new task and edits in short, medium and
  long notes comparable to the table above. Report all runs and investigate tails.
- **Acceptance** requires Mac `preview-settled` p95 **≤150 ms for each case**,
  `parse-after-commit` p95 **≤25 ms**, and no benchmark regression over 20%.
  Investigate, fix and remeasure a miss. A slow baseline or a selected quiet pair cannot
  waive the gate. Record outstanding blockers honestly if any measurement or gate
  remains unverified. If a case still misses after both fixes, record where its time
  goes, step by step, and leave the phase open. Only Bryan can accept a slower lane,
  through a new decision record.
- The Mac is reachable over SSH only while its lid is open or a roost session runs.
  Check `roost status --json` first. If it is away, keep the phase open rather than
  close it on athena numbers.
- Epic `bob-cli-15o.1` is changing records, walks and the Mac preview at the same time.
  Rebase before the final measurements and keep its preview rows intact.
