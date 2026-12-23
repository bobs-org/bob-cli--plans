---
tier: tale
title: Finish the leading capture aliases and explain the delay
goal:
  Typing `/` or `\` at the start of a capture opens Task Type or Capture As
  respectively, and the research sidecar explains the delay with evidence.
size: medium
decisions:
  memory_glossary:
    memory:
      - glossary:capture-alias
      - glossary:capture
    ask:
      Correct any stale alias keys, escapes and slash query examples in Capture Alias
      and Capture?
    default: true
    corrects: Never at a line start (an empty item start types `#`)
    answer: true
proposed_by: bbugyi200.athena.bob-cli-158--2
proposed_with: agy/gemini-4-neon-xhigh
bead: bob-cli-158
decided_by: reviewer
decided_via: tui
create_time: 2026-12-23 14:26:37
status: wip
---

- **BEAD:**
  [bob-cli-158](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-158/README.md)

# Finish the leading capture aliases and explain the delay

For `bob-cli-158`, make the first key in an empty Mac capture behave just as it does
after `Buy milk `. Deliver a postmortem in `bob-cli--research` even if the earlier
implementation lands in full. Keep Bryan's vault untouched.

| Typed key | Bob's single edit at byte 0 | Alias id          | Menu after the edit      |
| --------- | --------------------------- | ----------------- | ------------------------ |
| `/`       | `#`                         | `hash_item_start` | Task Type (`task_type`)  |
| `\`       | `%`                         | `directive_menu`  | Capture As (`directive`) |

## Evidence and ownership

The earlier assignment was `bob-cli-12c`, created December 21, 2026 at 21:51 EST. Read
`plan:202612/ctrl_f_go_to.md` via `sase artifact read` and the final decisions on
`bob-cli-12c.1.3`. The approved `backslash_start = percent` settles the ambiguous
wording. The CLI gained explicit `--goto` in `59e2e9850`. Mac `1171adc6` moved Go To to
a shortcut and ignores legacy Go To completions from the draft. Mac `14f946e8` then
restored caret movement with Ctrl-F over text. Keep Ctrl-F for empty drafts,
Ctrl-Shift-F over any draft and either chord to switch an open search.

In `bob-cli-158` attachment `video-1.mp4` the panel shows CLI `ef2a412` and app
`14f946e`. After Backspace, `/` at 2.277 s is still literal at 3.23 s. After another
Backspace, `\` at 3.708 s has opened `#` by 4.30 s. The planner reproduced both rewrite
results on CLI `0ad02d157`. Grammar 58 still claims `/` for Go To, and the app ignores
that completion.

There is also a Mac-side blocker. In `14f946e8` and `76b4b681`,
`CapturePanelController.noteSeparatorToggleIntentIfEligible` returns early for `/` on an
empty or whitespace-only draft. Bob never gets the alias request in that case.
`CaptureSeparatorToggleTests.testBlankDraftSlashRecordsNoRewriteAndOpensNoPicker`
explicitly expects zero rewrites. Check the failed CI revision separately before
attributing the test failures to this guard.

1. Read `sase_beads.md` and `sase_artifacts.md` through `/sase_memory_read`. Run
   `sase bead read bob-cli-158 -r "Need the task scope"` and reread any bead SASE
   reports changed before proceeding. Check `bob-cli-12c.1.3`, its agent session and
   both upstream histories again. Use `/sase_repo` for `bob-mac-capture` and
   `bob-cli--research`, follow their instructions and work only in the printed
   checkouts. Distinguish the two master branches from CI snapshots and locally
   installed builds.
2. If the phase is still active, collect the report evidence now and let its existing
   worker finish. At planning time `bob-cli-12c.1.3--2` was investigating red macOS
   tests. Avoid competing edits, new CI runs for its tree or changes to its bead. If the
   result is pending, use `/sase_monitor`'s prerequisite procedure on `bob-cli-158` (add
   the dependency once, zero-weight bounded wait on `bob-cli-12c.1.3`, resume to check
   resolution, owner and both tips). Reassess on failure or timeout. A canceled phase or
   a stopped worker proves nothing about landing.
3. Refresh the clean checkouts after the wait. Verify what actually landed, including
   any newer fixes. If the pair passes and the supporting work is complete, the only
   commit needed here is the postmortem. If the earlier effort has stopped without
   finishing or a defect remains on master, complete only the missing work below.
   Preserve any work already merged. Leave the other sponsor, epic and phase to their
   owners. Route distinct out-of-scope discoveries through `/sase_new_task` identifying
   `bob-cli-158`.

## Verify the pair and close any gap

- Build `bob` from the revision being tested. Run
  `bob capture-rewrite -c 1 -f json -- '/'` and
  `bob capture-rewrite -c 1 -f json -- '\'` with that binary. Require `changed: true`,
  `expand_sigil_alias`, one edit over `[0,1)`, the key, id and sigil above, and
  cursor 1. Pass the returned `text` and byte `cursor` to `capture-complete` against a
  test vault. Verify the menu context and replacement range. At an item start, typed `#`
  must teach only `/` and `%` only `\`, both with `where` set to `at an item start`.
  Repeat at an indented or later item after a blank line, with a separated title and
  after body text. Preserve UTF-8 ranges, suffixes and the existing mid-line ids.
- If needed, in `src/native/capture_language/rewrite.rs` route slash through
  `expand_item_start_hash_alias` before its normal hash path. Send backslash to
  `expand_directive_alias`. Remove its blanket line-start exclusion, make the
  previous-byte check optional at byte zero (`start.checked_sub(1)?` would still exit),
  and update `directive_alias_stamp` to stamp `"at an item start"` when
  `item_start_alias_position_ok` holds (keeping `"after a word"` after body text and no
  phrase on a continuation line or bare bullet). Keep the exact replacement-range and
  menu probes. On an empty continuation line, `/` stays literal and `\` becomes `%`
  wherever the directive menu opens. Match the tip candidates in `alias_tip.rs`.
  Exercise these cases in `tests/cli/capture/rewrite.rs` and the native alias tests.
  Keep `.` → `@`, template and quoted text, glued escapes such as `\#fix`, album routes,
  paths, and paste or no-cursor input intact.
- Verify `/fix` and `//cash` as pasted text through parse, completion and dry-run
  fixtures. Neither should launch a search or be refused as an unfinished picker.
  Preserve `@route^id` and `capture-complete --goto tasks|notes` with existing scopes.
  If the grammar transition is missing, follow the approved alias phase to retire only
  slash query claims and their picker errors. Advance the grammar once to the next free
  revision (59 on the observed base). Keep the schema stable. Mark a contract break with
  `!` and leave versions and changelog to the release train.
- In the Mac editor, verify the event reaches Bob. If the blank-draft slash guard
  remains, remove that exception while preserving native insertion, modifier, selection
  and marked-text checks. Update the obsolete no-rewrite test. Drive each key through
  the controller on a fresh draft and assert one `capture-rewrite` call with the typed
  key and cursor 1, followed by the expected edit and menu. Compare the actual
  `Tests/Fixtures/fake-bob` dispatch to the built CLI for both keys and keep legacy
  replies isolated. Bob owns the syntax.
- Check `CaptureHashAliasTests`, `CaptureHashAliasDoubleTapTests` and
  `CaptureAliasTipPanelTests`. Require a hosted replay of the recording’s edit sequence,
  Undo and a second identical key before and after the reply leaving one literal. For
  the empty Task Type menu opened by `/`, Escape or Ctrl-[ restores `/`, Space restores
  `/ ` with its trailing space, and `q` still types as completion query text. Verify
  that typing `f` after the rewrite yields `#f` in the query fixture, while a delayed
  reply cannot overwrite newer text or restore over an accepted type lead.
- For remaining behavior changes, read `docs.md` first, reconcile `docs/capture.md`, any
  affected secondary docs (`docs/agents.md`, `docs/task-instants.md`,
  `docs/reference/compatibility.md`, `docs/reference/capture-syntax.md`), CLI help and
  the affected Mac keyboard, panel and tip references. Preserve the newer Capture Panel
  key descriptions and keep `keyboard.md`, `capture-panel.md` and `task-pickers.md`
  within the 6,000-word `docs-check` reference cap. Use `/sase_memory_write` for any
  accepted corrections still needed after the previous phase, run `sase memory init`
  after edits and regenerate affected references with `just docs-gen`.

> [!decision] memory_glossary Only where still outdated, update `glossary:capture-alias`
> to match both keys, double-tap escapes and shortcut-based Go To. Remove `/fix` and
> `//cash` from the refused examples in `glossary:capture` if still present.

Apply `decisions:capture-sigils-say-where-what-how`,
`decisions:mac-capture-is-a-thin-client`,
`decisions:capture-type-expansion-types-the-lead`,
`decisions:q-and-ctrl-bracket-mirror-esc`,
`decisions:task-pickers-toggle-closed-with-cmd-x`,
`decisions:bob-cli-releases-ride-a-daily-train` and
`decisions:mac-bob-comes-from-ci-builds`.

## Verification and postmortem

Check existing evidence on the exact landed revisions. For new work, run the focused
regressions and `just check`, `just docs-check` and `just check-scripts` as applicable.
Under `decisions:capture-keystrokes-have-latency-budgets` the phase reported athena
item-start p95 6.3 → 5.7 ms and rewrite-alias 6.7 → 6.0 ms. For lane changes measure
before and after with `scripts/dev/bench_capture` plus the item-start pair, parse and
affected completions. Keep one request per lane and no new scans. A budget miss or over
20% regression blocks landing. Keep Mac acceptance and Linux measurements separate.

For Mac changes follow `AGENTS.md`, compile, run `just portable-check`, and for Mac-only
targets attempt the scratch bundle and test typecheck per the repo instructions. Read
`tailnet.md` before using the Mac. Run `Scripts/macos-ci-check` before landing Swift and
`Scripts/macos-ci-check --landed` after every push via `/sase_monitor`. Only a verified
file match allows early success. Require green hosted evidence covering the landed
files. Keep this bead open through any intermediate commits and monitors.

Write a concise dated report at
`202612/capture_alias_postmortem/capture_alias_postmortem.md` in the research sidecar.
Explain what Bryan saw, the intended keys, the timeline in Eastern time, why earlier
green work left this gap, what finally fixed it and how to prevent a repeat. Cite the
recording by bead and timestamps, prior decisions, phase notes, actual commit ids, CI
links and final checks. Use `/sase_chats` for the earlier agents and cite their names
and transcript basenames. Verify these starting points and include subsequent recovery
events.

- `bob-cli-12c.1.2` note 9 places the Mac shortcut landing and its green run before the
  dependent alias work. `bob-cli-12c.1.3` notes 1 and 4 describe local checks while the
  paired changes were uncommitted.
- [Run 51346158042](https://github.com/bobs-org/bob-mac-capture/actions/runs/51346158042)
  exhausted five attempts without a Mac.
  [Run 51383519711](https://github.com/bobs-org/bob-mac-capture/actions/runs/51383519711)
  reached one on attempt five. Job `158815370270` failed Test (2/2) with ten alias
  tests, including literal `/f` where `#f` was expected. See the monitor chats ending in
  `__mon-20261223083828` and `__mon_0-20261223113458`.
- Separate the shipped behavior, queue delay, later test failures and eventual
  resolution. Attribute the test cause only to verified evidence. Include a concrete
  prevention check such as checking the controller’s recorded rewrite calls for both
  keys alongside the fixture comparisons. Distinguish landed, installable and personally
  exercised builds. Omit unrelated private screen contents.

Check links, identifiers and reproduction commands, run `git diff --check` in changed
repositories and register the finished report with
`sase artifact create -p <report> -l "Capture alias postmortem" --bead bob-cli-158`.
Confirm the evidence resolves using `sase artifact read`. Once both outcomes are
verified on landed revisions, record this task's own
`sase bead return bob-cli-158 -o done -s '<summary>' -v '<how to check both keys in a fresh panel>' -e <report-ref> -e <fix-SHA>`
citing the report ref and landed fix SHA(s) (160 and 240 character limits respectively),
then run `sase bead close bob-cli-158 --note "<what you verified>"` naming both
revisions, checks and report. Finish as the last action through `/sase_final`, declaring
commits for every changed repository including the research checkout. Never reopen
`bob-cli-158` or edit the vault.
