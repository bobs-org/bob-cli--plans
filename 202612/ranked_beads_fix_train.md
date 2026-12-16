---
tier: epic
title: Fix the seventeen highest-impact task beads, one phase at a time
goal: "Seventeen verified task beads are fixed in ranked order by one agent at a time:
  the docs-check and proptest gates stop lying, unattended reconcile and direct cancel
  stop deleting authored text, the brief panic and the broken same-note Task Split are
  gone, close writers stop losing fields, the json-outputs page has headroom, and the
  most corroborated test flakes are fixed. The land agent alone verifies every fix on
  the integrated tree and closes each task bead with failing-before and passing-after
  evidence, plus the re-checked stale beads.

  "
decisions:
  direct_cancel_notes:
    ask:
      Should direct cancel, cancel labels, and project cancel keep authored notes, as
      reconcile does (bob-cli-xa)?
    default: true
    why:
      Direct cancel is the last writer that deletes notes, against the consumption
      decision
    answer: true
  cancel_clears_completion:
    ask:
      Should a Cancelled close strip a stale [completion::] in Rust and both JS twins
      (bob-cli-yl)?
    default: true
    why: Tasks and Dataview read the stale field as a done date on a cancelled task
    answer: true
  xd_mixed_line:
    ask:
      How should reconcile treat a duplicate completed link inside a line with other
      text (bob-cli-xd)?
    choices:
      strike: Strike that link in place; the sentence, other links, and children stay
      plain_text:
        Replace that link with the task's display text; the line and children stay
      untouched: Leave mixed lines alone; the duplicate link stays live
    default: strike
    why: Keeps the prose and the link target, and still retires the duplicate identity
    answer: strike
  close_stale_beads:
    ask:
      May the land agent close the verified-stale beads after re-running each one's
      check on the landing SHA?
    default: true
    why:
      Evidence-backed closes stop every research round from re-verifying the same beads
    answer: true
  perf_gate_retry:
    ask:
      May the shared perf helpers allow one calibration-scaled retry, capped at 2x,
      before failing?
    default: true
    why: Absorbs one-off host load while an injected 3x slowdown still fails
    answer: true
phases:
  - id: docs-check-isolation
    title:
      Isolate bob-plugins docs-check from the caller's cargo target and from concurrent
      runs
    depends_on: []
    size: small
    description:
      "docs-check-isolation: give the managed bob-cli cache clone its own per-run
      CARGO_TARGET_DIR and serialize or isolate its docs output, fixing bob-cli-wx and
      bob-cli-zw in bob-plugins scripts/docs-check.sh."
  - id: prose-rules-seeds
    title: Fix the albums prose_rules proptest on both saved seeds
    depends_on:
      - docs-check-isolation
    size: medium
    description:
      "prose-rules-seeds: replay the HostRequired and HostInvalid seeds of
      an_accepted_write_breaks_nothing, root-cause the property against
      ProseRules::check, fix it, and commit both seeds (bob-cli-zc)."
  - id: reconcile-keeps-prose
    title:
      Stop unattended reconcile from deleting prose lines and continuation paragraphs
    depends_on:
      - prose-rules-seeds
    size: medium
    description:
      "reconcile-keeps-prose: in task_status_hooks/structure.rs, delete duplicate
      completed links only on dedicated bullets and keep nonblank indented continuation
      text as authored notes (bob-cli-xd, bob-cli-xc), with docs and test updates."
  - id: cancel-keeps-notes
    title: Fix the cancel prune list-marker bug and make direct cancel keep notes
    depends_on:
      - reconcile-keeps-prose
    size: medium
    description:
      "cancel-keeps-notes: stop remove_token_and_normalize_gap from trimming into the
      list marker (bob-cli-xb) and, per direct_cancel_notes, give prune_daily's cancel
      callers the reconcile keep-notes rule (bob-cli-xa), syncing the cancel vectors to
      bob-plugins."
  - id: brief-char-boundary
    title: Stop bob periods brief from panicking on multi-byte Work Log leads
    depends_on:
      - cancel-keeps-notes
    size: small
    description:
      "brief-char-boundary: replace the byte slices in periods/brief.rs dated_entry_text
      with stamp parsing that cannot split a char, and audit sibling byte slices
      (bob-cli-xe)."
  - id: same-note-split
    title: Make same-note Task Split resolve its anchor instead of rolling back
    depends_on:
      - brief-char-boundary
    size: small
    description:
      "same-note-split: strip the staged task line's line ending with
      taskSplitStripEnding in applyTaskSplitSameNote and add a full-gesture regression
      through a settled write (bob-cli-ye)."
  - id: close-field-twins
    title: Stop close writers from losing fields on unclosed or stale close fields
    depends_on:
      - same-note-split
    size: medium
    description:
      "close-field-twins: fix the unclosed [cancelled:: scan (bob-cli-yk) and, per
      cancel_clears_completion, clear the stale opposite close field (bob-cli-yl) in
      Rust task_close_fields and both JS twins with shared vectors."
  - id: json-outputs-split
    title:
      Split the capture and protocol contracts out of the json-outputs reference page
    depends_on:
      - close-field-twins
    size: medium
    description:
      "json-outputs-split: move the capture and protocol helper family to its own
      reference page, keep every inbound anchor working, restore word headroom, and
      document the two missing capture contracts (bob-cli-s2)."
  - id: plugin-perf-gates
    title: Make the ranker CPU seam and dependency-stage growth gates deterministic
    depends_on:
      - json-outputs-split
    size: medium
    description:
      "plugin-perf-gates: add one shared warm-up and best-of-N measurement policy to the
      bob-plugins perf helpers, make the ranker CPU test thread-CPU-aware, and fix the
      200/400/1000 growth sampler without raising budgets (bob-cli-3w, bob-cli-m1)."
  - id: rust-test-isolation
    title:
      Isolate the flaky bob-cli tests from parallel siblings, ctime ticks, and the
      production deadline
    depends_on:
      - plugin-perf-gates
    size: medium
    description:
      "rust-test-isolation: move highlights_ref test temp dirs to unique tempdirs, make
      the warm_task_facts rewrite change size or mtime, and route unpinned __complete
      tests through bob_completion_command (bob-cli-s6, bob-cli-xo, bob-cli-gd)."
proposed_by: bbugyi200.athena.research.61.plan
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-16 09:14:34
status: wip
---

- **PROMPT:**
  [prompts/202612/ranked_beads_fix_train.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/ranked_beads_fix_train.md)

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                                                     | Why                                                                                                                                                    |
| ------------ | ---------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| derives-from | [research:202612/ranked_beads_fix_train/ranked_beads_fix_train__final.md][1] | The research lead's consolidated report ranks these beads, sets the phase order, and supplies the lander contract and open questions this epic adopts. |

[1]:
  https://github.com/bobs-org/bob-cli--research/blob/HEAD/202612/ranked_beads_fix_train/ranked_beads_fix_train__final.md

<!-- sase:links:end -->

# Plan: Fix the seventeen highest-impact task beads, one phase at a time

## Why

Bryan asked for a ranked list of the highest-impact sase task beads for bob-cli and an
epic whose phases run one after another, with the land agent verifying the fixes and
closing the beads. The research lead's report
(`research:202612/ranked_beads_fix_train/ranked_beads_fix_train__final.md`) ranked
eighteen beads into ten sequential phases. This epic keeps that order. One bead
(`bob-cli-u1`) turned out to be fixed on master already, so it moves to the land agent's
stale-close list and the epic fixes seventeen.

| #   | Phase                   | Beads                                    | Repo                  |
| --- | ----------------------- | ---------------------------------------- | --------------------- |
| 1   | `docs-check-isolation`  | `bob-cli-wx`, `bob-cli-zw`               | bob-plugins           |
| 2   | `prose-rules-seeds`     | `bob-cli-zc`                             | bob-cli               |
| 3   | `reconcile-keeps-prose` | `bob-cli-xd`, `bob-cli-xc`               | bob-cli               |
| 4   | `cancel-keeps-notes`    | `bob-cli-xb`, `bob-cli-xa`               | bob-cli + bob-plugins |
| 5   | `brief-char-boundary`   | `bob-cli-xe`                             | bob-cli               |
| 6   | `same-note-split`       | `bob-cli-ye`                             | bob-plugins           |
| 7   | `close-field-twins`     | `bob-cli-yk`, `bob-cli-yl`               | bob-plugins + bob-cli |
| 8   | `json-outputs-split`    | `bob-cli-s2`                             | bob-cli docs          |
| 9   | `plugin-perf-gates`     | `bob-cli-3w`, `bob-cli-m1`               | bob-plugins           |
| 10  | `rust-test-isolation`   | `bob-cli-s6`, `bob-cli-xo`, `bob-cli-gd` | bob-cli tests         |

Gate integrity goes first: until phase 1 lands, a green `just check` after a bob-plugins
`docs:check` can be testing master instead of the phase's code, and the `zc` seeds can
redden `just check` at random. Phases 3–7 are the data-loss, panic, and broken-gesture
core. Phases 8–10 pay down the tax every agent pays: the docs word cliff and the most
corroborated flakes. If the epic must shrink, cut from the bottom (10, then 9, then 8);
phases 1–7 are the core.

## What checking the code changed

Checked at bob-cli `93eeda0d4` and bob-plugins `b1814c0e` on 2026-12-16. All eighteen
report beads are still `ready` and unowned. Confirmed in code:

- `scripts/docs-check.sh` (bob-plugins) runs `just docs-check` inside the cache clone
  and inherits the caller's environment, including `CARGO_TARGET_DIR`. The cache lives
  at one shared `${XDG_CACHE_HOME:-~/.cache}/bob-plugins-docs/bob-cli`, with no lock.
- No `proptest-regressions/native/albums/` file exists. Only `prose/` and `ref_library/`
  seeds are committed.
- `plan_duplicate_line_removals` (`src/native/task_status_hooks/structure.rs:100`) never
  looks at `bullet.dedicated`. The cancelled-line pass at ~309 already does.
- `remove_token_and_normalize_gap` (`src/native/task_cancel/prune.rs:305`) turns
  `- [[a]], [[b]]` into `-, [[b]]`: the left-space trim eats the space after `-`, and
  the comma suffix has no leading space.
- `dated_entry_text` (`src/native/periods/brief.rs:2107`) slices `stamp[..4]` after a
  byte-length check only.
- `applyTaskSplitSameNote`
  (`plugins/bob-navigation-hotkeys/src/653-plugin-task-split.js` ~833) passes
  `stagedLines[...]` with its line ending to `navResolveSettledTaskAnchor`.
  `taskSplitStripEnding` is in `256-task-split-plan.js:470`.
- `docs/reference/json-outputs.md` measures 5999 words, and `capture-syntax.md` and
  `configuration.md` measure 6000, by `bob_docs.markdown.count_words`. The "Capture and
  protocol helpers" section runs from line 38 to line 440 of 614.
- `diagrams.rs` tests build `TempDir::new(name)` as `bob-cli-diagrams-{name}-{pid}`, so
  two tests with the same name in one process share and delete each other's directory.

Where the code disagrees with the report:

- **`bob-cli-u1` is already fixed.** The report puts it in the test-isolation phase
  because of a "pid+nanos" callouts temp dir. Commit `76cb35158` (2026-12-04,
  bob-cli-ud.1) replaced that helper with `tempfile::tempdir()`. The bead's only
  failures are on `5249f187` (12-03) and the ud.1 tree that found the fix. It is now a
  stale-close candidate for the land agent, not phase work.
- **The stale-close re-check commands live in researcher drafts that agents must not
  read.** The land agent works out each re-check from the bead itself (its repro, test
  node, or named fix commit) instead.
- **`bob-cli-vc` only reproduces on apollo** (CI skips that test). The land agent closes
  it only if it can run the check on apollo; otherwise it leaves a note.

## Rules for every phase

- Start with `sase bead read <bead...> -r "<why>"` for your beads and your phase bead.
  If a bead is already closed or another agent has claimed it, record that on your phase
  bead and do not redo the work. Line numbers here will drift; find the named function.
- Write the failing regression first and watch it fail on the parent commit. Then apply
  the smallest fix that meets the existing contract.
- **Do not close the task beads.** The land agent verifies and closes them. When you
  finish, add a note to **your phase bead** with: each bead ID, the fix commit SHA(s),
  the failing-before command and output, the passing-after command, and any decision
  branch you followed.
- Do not create beads. Record discovered work as `PROPOSED FOLLOW-UP:` notes on your
  phase bead.
- bob-cli gates: `just check` and `just docs-check`. bob-plugins gates:
  `npm run build:check`, `npm test`, `npm run docs:check`. Run `bob plugins sync` after
  any bob-plugins `src/` change and check the deployed bytes match. If an earlier phase
  of this epic broke a gate, fix that first. Name any other unrelated failure on your
  phase bead, and file it as a follow-up note.
- Never edit the `Cargo.toml` version or `CHANGELOG.md`
  (decisions:bob-cli-releases-ride-a-daily-train, decisions:release-bumps-merge-back).
  No phase in this epic changes a CLI or JSON contract shape. JSON changes stay
  additive. If a break is truly unavoidable, mark the commit with `!`.
- Read the `docs.md` reference memory before changing `docs/`, `mkdocs.yml`, or CLI
  help.
- Open bob-plugins only through `/sase_repo` and read its `AGENTS.md`. No phase touches
  bob-mac-capture.
- `bob-cli-z0` (universal note snapshots) is still landing. Do not touch its snapshot
  follow-up beads. Rebase onto the latest master before each phase.

## docs-check-isolation

**Beads:** `bob-cli-wx` (bug, +2), `bob-cli-zw` (flake).

`scripts/docs-check.sh` in bob-plugins refreshes a managed bob-cli clone and runs
`just docs-check` inside it. That step inherits `CARGO_TARGET_DIR`. When the caller is a
bob-cli workspace with a shared target dir, the clone's master build overwrites the
caller's artifacts. The next `just check` or `docs-gen` in that workspace can then see
fresh mtimes and run master code. Two reproductions exist, including one false-green
`just check`. Concurrent runs also race on the single cache clone and its `target/docs`
tree.

- In the subshell that runs `just docs-check`, set `CARGO_TARGET_DIR` to a target dir
  owned by the cache, for example `$cache_root/target`, never the caller's. Leave the
  caller's environment untouched.
- Serialize the cache refresh and the docs build with a lock (`flock` on a file under
  `$cache_root`), or give each run its own clone or worktree and docs output dir. Pick
  whichever keeps a warm cache rebuild fast, and say which on the phase bead.
- The local-checkout path (when docs-check is pointed at a real bob-cli checkout) is
  unchanged.
- Extend `scripts/test-docs-check.mjs`. Add a case that sets `CARGO_TARGET_DIR` to a
  sentinel and proves the sentinel is never written. Add a case that starts two runs at
  once and proves both finish without corrupting each other.

**Done when** the new tests pass, `npm run docs:check` passes, and a `just check` in a
bob-cli workspace run after `npm run docs:check` rebuilds that workspace's code. Show
this by touching an edited source file or comparing binary hashes, and record it.

## prose-rules-seeds

**Bead:** `bob-cli-zc` (ci, +1).

`albums::prose_rules::an_accepted_write_breaks_nothing`
(`src/native/albums/prose_rules.rs` ~1235) fails on two saved seeds. One shrinks to
`HostRequired` (`b`), the other to `HostInvalid` (`d`). Neither regression file is
committed, so any `just check` can draw a failing case.

- Recover both seeds from the bead's evidence. Write them to
  `proptest-regressions/native/albums/prose_rules.txt` and replay each.
- Decide which side is wrong: the property's model of an "accepted write" or
  `ProseRules::check`. Read decisions:prose-albums-bind-one-authored-note and
  decisions:prose-notes-are-owned-prose before changing what the checker accepts. Do not
  weaken the property to hide a real checker bug. If the checker is right, tighten the
  generator or the property's acceptance step and say why.
- Commit both seeds so they always replay.

**Done when** both seeds pass, the full proptest passes at its default case count three
times, and `just check` passes.

## reconcile-keeps-prose

**Beads:** `bob-cli-xd` (bug), `bob-cli-xc` (bug).

Unattended `bob task reconcile` (cron `bob tick` every five minutes) deletes text the
user wrote. decisions:consumption-keeps-notes-and-recorded-time and
decisions:task-block-anatomy govern.

- **`xd`: duplicate completed link in a prose line.** `plan_duplicate_line_removals` and
  the completed-link dedupe in `plan_structural_changes` delete a childless bullet whose
  links are all completed duplicates, without checking whether the bullet is a dedicated
  link. In the bead's reproduction, `- wrote it up in [[tasks#^done]]` is deleted and
  then the emptied `Later` Pomodoro is removed too. That can also drop a second live
  link on the same line.
  - Delete a whole line only when `bullet.dedicated` is true (the same test the
    cancelled-line pass uses).

> [!decision] xd_mixed_line = strike On a mixed line, strike only the duplicate link in
> place (`~~[[tasks#^done]]~~`). Keep the sentence, any other links, and all children.
> The entry is no longer emptied, so it stays.

> [!decision] xd_mixed_line = plain_text On a mixed line, replace only the duplicate
> link with the task's display text. Reuse `kept_notes_display_text`, with the block ID
> as fallback. Keep the sentence, other links, and children.

> [!decision] xd_mixed_line = untouched Leave mixed lines byte-for-byte alone. Only
> dedicated link-only rows are deleted. Document that the duplicate stays live.

- Keep `removed_duplicate_lines[]` true: it lists only real deletions. If preserved
  edits need reporting, add an additive field (for example `edited_duplicate_lines[]`).
  Do not change the meaning of the existing field.
- This changes the documented rule in `docs/task-status-hooks.md` (~141–161). Update
  that page, its JSON example, and the tests that expect whole-line deletion together.

- **`xc`: indented continuation paragraphs.** The cancelled-link pass and blocked-link
  consumption keep a link-only bullet only when a child _list item_ survives. An
  indented continuation paragraph is not a list item, so it is deleted with the bullet.
  - In both passes, treat any nonblank indented line the pass would delete as an
    authored note. Remove the bullet only when blank lines are all that is left. This
    follows decisions:consumption-keeps-notes-and-recorded-time directly, so the plan
    decides it rather than asking.
  - Update the rule table in `docs/task-status-hooks.md`.
- `src/native/task_complete/retirement.rs` shares this planner, so test the completion
  path too.
- Regression shapes: the `xd` reproduction from the bead, including the variant with a
  second live link on the line; a continuation paragraph under a cancelled link and
  under a blocked link; a blank-only subtree (still removed); CRLF and no-final-newline
  day files.
- Run reconcile twice on each fixture and require identical bytes after the second run.

**Done when** the regressions pass, `--dry-run` predictions match the writes, and both
gates pass.

## cancel-keeps-notes

**Beads:** `bob-cli-xb` (bug), `bob-cli-xa` (bug, medium).

- **`xb` (always lands).** `remove_token_and_normalize_gap`
  (`src/native/task_cancel/prune.rs:305`) trims the space after the list marker when the
  removed token is first on the line, so `- [[a]], [[b]]` becomes `-, [[b]]` and the
  surviving `[[b]]` no longer counts toward Next. Normalize so the list marker and its
  space are never touched and a separator left behind by the removed token is dropped
  (`- [[b]]`). Cover leading, middle, and trailing tokens and `, ` / ` ` / `·`
  separators.

> [!decision] direct_cancel_notes `prune_daily` deletes a dedicated link bullet with its
> whole authored subtree. Reconcile keeps that subtree since `c137627bd`. Give the
> direct cancel callers the same keep-notes rule: if child list items or nonblank
> continuation text survive, the bullet stays and the link becomes the task's plain
> display text (`kept_notes_display_text`). The callers are Task Card cancel and cancel
> labels (`src/native/task_cancel/mod.rs`) and the project-cancel cascade
> (`src/native/project_cancel/cascade.rs`, decisions:project-cancel-takes-its-work).
> Leave `src/native/task_merge/plan.rs` alone. Recorded time and closed timed rows stay.
> Only an entry this pass empties is removed. In bob-plugins, pass `keepNotes` and the
> display text at the JS cancel call sites that consume the vectors. Keep the plugin
> deferral prune as it is, and record whether it should keep notes as a
> `PROPOSED FOLLOW-UP:`. Update the documented difference in `docs/projects.md` and
> `docs/task-status-hooks.md`, which now agree.

> [!decision] direct_cancel_notes = no Land `xb` only. Leave a note on the phase bead
> that `xa` stays open as documented behavior.

- Add vectors for every new case to `tests/fixtures/task_cancel/vectors.json`. Copy the
  file byte for byte to bob-plugins and run
  `scripts/test-navigation-task-cancel-vectors.cjs` there. The existing
  `dedicated-bullet-with-children` vector pins the old behavior, so update it under the
  `yes` branch.
- `src/native/capture/project_deps.rs` shares a caller. If this phase changes that path,
  record the capture lane cost with a bench before and after
  (decisions:capture-keystrokes-have-latency-budgets). A regression over 20% blocks the
  phase.

**Done when** the Rust and JS vector suites pass on the same bytes, both repos' gates
pass, and `bob plugins sync` deploys the bob-plugins change.

## brief-char-boundary

**Bead:** `bob-cli-xe` (bug).

`bob periods brief` exits 101 with `byte index 4 is not a char boundary` on any Work Log
italic lead with a multi-byte char in its first four bytes. The cause is
`dated_entry_text` (`src/native/periods/brief.rs:2107`) slicing `stamp[..4]`.

- Validate the stamp with `parse_task_log_stamp`, as the Rotten Log reader does
  (decisions:task-log-entries-are-stamped-at-write: stamped and legacy date-only entries
  both stay valid). Non-stamp leads return `None`.
- Audit the rest of `brief.rs` and the other `periods/` readers for byte slices on
  authored text. Fix the ones that can panic, and list the ones you checked on the phase
  bead.
- Regression: a CLI test with leads such as `*é…*`, `*📌 …*`, and `*2026-12-1…*` cut
  inside a multi-byte char, plus a valid stamped lead that still renders.

**Done when** the CLI test passes and both gates pass.

## same-note-split

**Bead:** `bob-cli-ye` (bug).

Since 2026-11-25 every same-note Task Split rolls back with "Split task anchor could not
be resolved". `applyTaskSplitSameNote` passes the staged line with its trailing `\n` as
the anchor `text`, so it never matches the settled line. A file with no final newline
happens to work, which is why existing tests miss it.

- Pass `taskSplitStripEnding(stagedLines[stagedTaskLine])` (and derive the block ID from
  the stripped text). Check the other `taskSplit*` callers of
  `navResolveSettledTaskAnchor` for the same pattern.
- Extend `scripts/test-navigation-task-split-gesture.cjs` with a full same-note gesture
  through a settled write, on LF, CRLF, and no-final-newline files. The LF case must
  fail before the fix.
- Run `npm run build` (fragment source), the gates, and `bob plugins sync`.
- Confirm once in live Obsidian that a same-note split now lands, and record the result.
  If live Obsidian cannot be reached from your host, say so on the phase bead; the land
  agent owns the final live check.

**Done when** the gesture test passes and the deployed plugin bytes match.

## close-field-twins

**Beads:** `bob-cli-yk` (bug), `bob-cli-yl` (bug, medium).

The close-field writers have three copies:
`plugins/task-status-cycler/src/022-task-close-fields-twin.js`, the navigation copy
`plugins/bob-navigation-hotkeys/src/016-task-close-fields-twin.js`, and Rust
`task_close_fields`. decisions:task-lines-carry-birth-and-close-minutes governs the
`[closed_at::]` companion.

- **`yk`.** Done on a line with an unclosed `[cancelled:: oops` strips through the next
  `]`. That drops the new completion date, the authored text, and even a following
  field. An unclosed bracket field is authored text: leave it, and write the new close
  field as if it were absent. Never scan past the line or into the next field.

> [!decision] cancel_clears_completion A Cancelled close removes an existing
> `[completion::]` (and its `[closed_at::]` companion when it belongs to the
> completion). A Done close over `[cancelled::]` already clears that field; make both
> engines do this the same way.

> [!decision] cancel_clears_completion = no Land `yk` only. Leave a note on the phase
> bead that `yl` stays open.

- Add shared vectors for every case and keep all three engines on the same bytes. Run
  `scripts/test-task-close-fields-twin.cjs` and the Rust close-field tests.
- `npm run build`, both repos' gates, and `bob plugins sync`.

**Done when** the twin harness and the Rust tests pass on the same vectors in both
repos.

## json-outputs-split

**Bead:** `bob-cli-s2` (ci, +13, reopened once).

`docs/reference/json-outputs.md` is at 5999/6000 words. The cap is a hard
`just docs-check` error, so every JSON contract addition starts with an emergency trim.
Read the `docs.md` reference memory first.

- Move the "Capture and protocol helpers" family (about 65% of the page) to a new
  reference page under `docs/reference/`. Add it to `mkdocs.yml` next to json-outputs,
  and leave a short pointer section on json-outputs.
- Keep every explicit anchor (`{#capture-snooze}`, `{#record-notes}`, …). Update all
  inbound links: about 13 files and 18 `json-outputs.md#…` anchors in `docs/` and `src/`
  help text. `just docs-check` must report no broken links.
- Restore at least 300 words of headroom on both pages.
- Then add the two capture contracts that bob-cli-yz.3 left undocumented. The bead names
  them; confirm the shapes from the code.
- Regenerate any generated docs that `just docs-check` reports as drifted.

**Done when** `just docs-check` passes, both pages have ≥300 words of headroom, and no
anchor resolves to a missing target.

## plugin-perf-gates

**Beads:** `bob-cli-3w` (flake, +36, reopened twice), `bob-cli-m1` (flake, +13).

These are the two most corroborated gates in the project. Make them deterministic
without loosening what they protect.

- **Shared policy.** Put it in the perf support helpers
  (`scripts/cpu-work-perf-support.cjs` or a sibling): warm-up runs, then best-of-N CPU
  measurement. Perf-sensitive nodes run only in the serial `test:perf` stage
  (`--test-concurrency=1`), not in the parallel unit stage. Failure messages include the
  raw samples and host load.

> [!decision] perf_gate_retry The helper may take one calibration-scaled retry before
> failing, with the budget scaled by measured host speed and capped at 2×. The retry and
> its samples appear in the output.

> [!decision] perf_gate_retry = no No retry: warm-up plus best-of-N only.

- **`3w`.** The ranker CPU seam test charges a 50 ms `Atomics.wait` park through
  process-wide `process.cpuUsage()` when `process.threadCpuUsage` is missing. Use thread
  CPU when it exists. On the fallback, skip the absolute assertion or assert
  `parkedCpu < spinCpu`. Move the 16 ms per-keystroke `dependencyStageRank` timing to
  the serial stage with warm-up.
- **`m1`.** Replace cold single-shot `hrtime` samples in the 200/400/1000-task growth
  check with warmed best-of-N. Keep the candidate counts, the absolute budgets, and the
  growth assertion.
- **No blind budget raises.** Prove each gate still fails on an injected 3× slowdown,
  and record that run.
- If the same helper makes the ledger-tools viewport node of `bob-cli-ej` / `bob-cli-rh`
  deterministic, apply it there too and record the evidence. Otherwise leave them alone.

**Done when** full `npm test` passes three times in a row on a loaded host and the
injected-slowdown runs fail. Run `bob plugins sync` if any plugin `src/` changed.

## rust-test-isolation

**Beads:** `bob-cli-s6` (flake, +3), `bob-cli-xo` (flake, +1), `bob-cli-gd` (flake, +5).
Test-only changes. Do not change product code to satisfy a test.

- **`s6`.** The `diagrams.rs` test `TempDir::new(name)` builds
  `bob-cli-diagrams-{name}-{pid}` and removes it first. Both `swap_native` callers can
  share one directory and delete each other's `results.json`. Switch it to
  `tempfile::tempdir()` (callouts already does this since `76cb35158`). Sweep the other
  `highlights_ref` test-only helpers that build a dir from pid alone (`web_source.rs`,
  `duplicate.rs`, `source_store.rs`, `table_layout.rs`, `arxiv.rs`, `sources.rs`,
  `return_links.rs`, `tests/mod.rs`, `stamp.rs`, `listen.rs`, `listen_feed.rs`,
  `recapture.rs`, `collection.rs`, `overwrite.rs`, `queued_names.rs` test code). Leave
  product temp paths (`io.rs`, `reference_mutation.rs`, `workdir.rs`) alone.
- **`xo`.** `warm_task_facts_rehydrate_clock_and_dependency_state` rewrites `A.md` at
  the same size and restores the old mtime, so only ctime (4 ms kernel ticks) shows the
  change. Make the rewrite change the size, or set a different mtime.
- **`gd`.** `stats::completion_includes_worked` and the other `__complete` CLI tests
  that use `bob_command()` run on the 150 ms production `COMPLETE_DEADLINE`. Route every
  such call through `bob_completion_command()` (`tests/cli/support.rs:156`). Leave the
  production default alone. Grep for every `__complete` built from `bob_command()`.
- `bob-cli-z0` may still be landing and also touches `highlights_ref` and snapshot
  tests. Rebase on the latest master first and keep your diff test-only so it merges
  cleanly.
- Run each touched module alone and under `just check`, and run the `s6` module 20 times
  under `--test-threads=16`. Record the pass counts.

**Done when** `just check` passes three times in a row and the loops above are clean.

## Land agent

The land agent alone verifies the integrated fixes and closes the original task beads.
Use the evidence notes on each phase bead as the starting point, then re-prove each fix
on the landing tree.

1. **Integrated gates.** On the final combined SHAs: `just check` and `just docs-check`
   in bob-cli, and `npm run build:check`, three full `npm test` runs in a row, and
   `npm run docs:check` in bob-plugins. Confirm `bob plugins sync` parity: the deployed
   bytes for the plugins changed in phases 4, 6, 7, and 9 match. Confirm CI passed on
   the exact final bob-cli commit.
2. **Per-bead verification.** For each of the seventeen beads, check that the regression
   test is on master and fails on the fix commit's parent. Re-run the passing command on
   the landing SHA. For phases 3–4, also run one day file that combines cancellation,
   blocked consumption, and a completed duplicate. Compare `--dry-run` with the writes,
   run reconcile twice, and require stable bytes, true receipts, kept recorded time, and
   no duplicate live identities. For `same-note-split`, confirm the gesture once in real
   Obsidian.
3. **Close each verified bead on its own.**
   `sase bead close <id> --note "Verified on bob-cli <sha> / bob-plugins <sha>: <failing-before> → <passing-after>"`.
   Read the `sase_beads.md` reference memory before closing. If a decision branch left a
   bead open (`xa` under `direct_cancel_notes = no`, `yl` under
   `cancel_clears_completion = no`), or the work is partial or unverified, leave the
   bead open with a note on what is missing. Never close in bulk.
4. **`bob-cli-ej` / `bob-cli-rh`.** Close only if `plugin-perf-gates` provably fixed the
   viewport node: three loaded full-suite runs pass and an injected-slowdown run fails.
   Otherwise leave them open; `rh` recurred after mitigation and has no known cause.

> [!decision] close_stale_beads Re-check each of these against the landing SHA. Work out
> the check from the bead itself: its repro command, its failing test node, or the fix
> commit it names. Close only the beads the check proves fixed, and quote the command
> and result in the close note: `bob-cli-hs`, `bob-cli-tf`, `bob-cli-fo`, `bob-cli-vh`,
> `bob-cli-rq`, `bob-cli-s4`, `bob-cli-s7`, `bob-cli-sc`, `bob-cli-x6`, `bob-cli-ss`,
> `bob-cli-t0`, `bob-cli-vc` (apollo only; if you cannot run it on apollo, leave a note
> instead), and `bob-cli-u1` (fixed by `76cb35158`; run the callouts test module 20
> times under `--test-threads=16`). Close `bob-cli-z7` as a duplicate of `bob-cli-pg`
> (same taskLinks keystroke node), using the resolution the `sase_beads.md` memory gives
> for duplicates. If a re-check is cheap and passes, also close `bob-cli-tp`,
> `bob-cli-mv`, `bob-cli-l6`, `bob-cli-pu`, `bob-cli-j7`. These are optional and must
> not delay the landing. Leave a note on any bead whose re-check fails.

> [!decision] close_stale_beads = no Add one note to each bead in that list saying what
> to re-check. Close none of them.

5. Triage every `PROPOSED FOLLOW-UP:` note from the phase beads through
   `/sase_new_task`.

## Not in this epic

Next round, roughly in priority order:

- The `bob-cli-z0` snapshot follow-ups (`zn`, `zo`, `zl`, `103`, `101`, `zz`, `zy`,
  `zp`, …), as soon as z0 closes.
- `bob-cli-ul` and `bob-cli-uq` (apollo pandoc and `pdftotext`). Re-check on apollo
  first.
- The remaining flakes under the phase-9 policy: `gz`, `hr`, `rf`, `vi`, and `pg`. `fz`
  (Chromium hangs) needs its own epic.
- Product bugs: `y4` (Obsidian save-gap race), `ri`/`p2` (subprocess spawns per note
  switch), `yn` (`bob query` UTC vs local dates), `xm`/`xn`, `xf`, `xz`/`y0`, `y1`,
  `xg`/`xh`/`xj`, `o7`/`o8`, `ym`/`yo`.
- Docs headroom: `rs` first (nav-hotkeys page at 5991/6000), then `wt`/`x4` (Mac pages,
  need the macOS CI watch), `zb`, and capped pages with no bead.
- Large investigations: `xp`, `jg`/`tg`, `wo`, `sv`/`gi`, and the real-Obsidian e2e
  campaign.
- Host and vault operations: `cd`, `ew`, `36`, `gy`, `jj`, and the sase-upstream beads.
