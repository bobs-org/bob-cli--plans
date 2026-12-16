---
tier: tale
size: small
title: Req date marks follow owner edits in Live Preview, then land bob-cli-z1
goal:
  In Obsidian Live Preview, a requirement's `+` birth-minute mark refreshes when its
  owner task line or an ancestor line changes, not only when the req line itself is
  edited. Then epic bob-cli-z1 (requirements carry their birth minute) is closed and its
  plan is marked done.
proposed_by: bbugyi200.apollo.bob-cli-z1.land
proposed_with: claude/opus
bead: bob-cli-z1
status: done
---

- **PARENT:**
  [202612/req_birth_minutes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/req_birth_minutes.md)
- **BEAD:**
  [bob-cli-z1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-z1/README.md)
- **AGENTS:**
  - [bbugyi200.apollo.bob-cli-z1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-z1.land.md)
- **COMMITS:**
  - [2d0f6b3](https://github.com/bobs-org/bob-plugins/commit/2d0f6b3b973ce7fa346edf496ec3f4d9a405524e)
    — fix(date-marks): refresh req marks on owner and parent edits in Live Preview

# Plan: Req date marks follow owner edits in Live Preview, then land bob-cli-z1

## Why this tale exists

Epic `bob-cli-z1` ("Requirements carry their birth minute only when it is news",
`plan:202612/req_birth_minutes.md`) has all seven phases closed. Its land agent verified
the epic against the code. A full `just check` on bob-cli `b425618d` passed except the
known `queued_names` flake, which is tracked on epic `bob-cli-z0`. Every
`PROPOSED FOLLOW-UP` was triaged (see the `LAND TRIAGE` note on `bob-cli-z1`). One
unresolved defect is caused by the epic, so it is epic work and must land before the
epic closes:

**The Live Preview req mark goes stale after an edit elsewhere in its task block**
(bob-cli-z1.4 note #2, confirmed by the lander). In bob-plugins `bob-ledger-tools`, the
date-mark provider (`src/266-plugin-date-marks.js`, `MarkPluginClass.update`) calls the
shared bounded updater `updateTaskMarkDecorations`
(`src/265b-task-marks-incremental.js`). That updater re-plans only dirty lines: changed
lines, selection lines, and viewport deltas, from `taskMarkDirtyLineNumbers`.

A req mark's plan depends on more than the req line's own text. Through
`dateMarkReqRowFor` → `dateMarkLiveLinePlan` → `dateMarkReqLivePlan` (`src/266c-…`,
`src/266b-…`, `src/136c-date-mark-reqs.js`), it also reads the line's req-forest row:

- whether the line is a req at all, and whether `row.createdAt` agrees;
- `row.ownerText`, which builds tooltip line 2 (`{lead} after the task`).

So when only the owner line (or a parent line) is edited, the unchanged req lines keep
their old widgets until something else dirties them. Examples:

- Changing the owner's `[created_at::]` leaves a stale "12m after the task" lead.
- Removing `#task` from the owner leaves a `+` mark on a line that is no longer a req.
- Adding `#task` to a plain parent leaves the child's valid field unrendered.

The req-state provider (`src/264-plugin-task-reqs.js`) does not have this bug, because
it rebuilds visible lines on every doc change (`rebuildVisibleOnDocChange: true`). The
req mark is the only date mark whose plan reads another line.

Governing decisions: `decisions:requirements-carry-their-birth-minute` (the mark is a
quiet sibling of the task's `+` mark, with tooltip `Added … · {lead} after the task`)
and `decisions:task-block-anatomy` (the twin and vector discipline is unchanged; this
fix touches no resolver or vectors).

## Step 1: refresh stale req marks on doc changes (bob-plugins)

Open the linked repo with `/sase_repo` (`sase repo open bob-plugins -r "…"`) and read
its `AGENTS.md` / `CLAUDE.md` first. Edit `src/` fragments only; never hand-edit
`main.js`.

1. Give the shared bounded updater an optional hook for providers whose plan reads other
   lines. For example, `options.extraDirtyLines(update, currentSet)` in
   `taskMarkDirtyLineNumbers` / `updateTaskMarkDecorations`
   (`src/265b-task-marks-incremental.js`) returns more visible line numbers to
   recompute. It is called only on `update.docChanged`, and only in the non-`full`
   branch, because a full rebuild already covers every line. Every other provider passes
   nothing and behaves byte-identically.
2. In the date-mark provider (`src/266-plugin-date-marks.js`), pass a hook that returns
   every visible line whose own text carries a field that could render a req mark:
   - first the cheap `REQ_INSTANTS_PRECHECK_RE` test;
   - then `reqBirth(text).minute !== null`, which already rejects task lines through the
     `created::`-partner rule.

   Re-planning those lines covers all three stale cases, because their plan then reads
   the current forest. A line that is no longer a req gets no row and loses its mark. A
   line that just became a req gains one. A changed owner minute relabels the lead. The
   builder already reads the forest once per build (`reqState`, carried model), so the
   extra cost is the precheck regex on visible lines plus a plan for each visible
   stamped req line.

3. Keep the hook cheap:
   - no forest build when no visible line passes the precheck (keep the existing "a
     plain note never builds the req forest" guarantee);
   - no work on selection-only or viewport-only updates;
   - no new per-keystroke work that scales with the note rather than the viewport.
4. Keep every hand-edited fragment at or below 1000 lines.
   `src/266-plugin-date-marks.js` is at 979, so put any helper body in
   `src/136c-date-mark-reqs.js` or `src/265b-…` and wire only a one-line option in
   `266`.

If the hook does not fit cleanly, an equivalent narrowly scoped approach is fine with
the same guarantees. One example is dirtying only visible stamped req lines inside a
changed line's task block. Rebuilding the whole viewport on every keystroke, as the
req-state provider does, is not.

## Step 2: tests (bob-plugins)

Extend `scripts/test-ledger-tools-date-marks-reqs.cjs`, which already has the LP harness
for req marks. Drive the incremental path through `updateTaskMarkDecorations` with a
doc-changing update, following the dirty-line patterns in
`scripts/test-ledger-tools-date-marks-minutes.cjs` ("every planned range reaches the
incremental additions", "the line attribute is replaced on dirty lines by the
incremental mapper"). Pin each case:

- **Owner minute edit.** Edit only the owner's `[created_at:: …T12:12]` → `…T12:20`. The
  unchanged req line's mark keeps its `+ 12:24` label, and its tooltip lead changes from
  `12m after the task` to `4m after the task`.
- **Owner loses `#task`.** The unchanged req line renders no req mark, and its field
  follows the existing non-req rendering (repair flag as today).
- **Parent gains `#task`.** A previously plain parent becomes a task, and its unchanged
  child checkbox line with a valid field now renders the req mark.
- **No extra work in a plain note.** An edit in a note with no visible stamped req line
  re-plans only the changed lines and never builds the req forest.
- **Other providers unchanged.** Calling the shared updater with no hook gives the same
  dirty set as before.

## Step 3: verify and ship (bob-plugins)

- Build: `npm run build`, then `npm run build:check`.
- Tests: `npm test` (full unit suite), plus
  `node --test scripts/test-editor-update-cpu-performance.cjs` and the date-mark test
  files. Known load-sensitive perf flakes are tracked: `bob-cli-w5`, `bob-cli-vq`, and
  `bob-cli-z7` (the api.taskLinks p95). A perf failure must reproduce on the base tree
  before you call it unrelated.
- Bundle size: if `scripts/plugin-bundle-budgets.json` trips for bob-ledger-tools,
  re-baseline that one ceiling to `ceil(1.05x)` of the new size, as z1.4 and z1.6 did.
- Docs: `npm run docs:check`. `docs/bob-ledger-tools.md` is at 6000/6000 words (tracked
  by `bob-cli-zb`). Add no net words there. If a behavior sentence is needed, put it in
  bob-cli `docs/date-marks.md` §Requirement marks ("the mark follows owner and parent
  edits in Live Preview"), then run `just docs-check` in bob-cli.
- Deploy: `bob plugins sync`. If sync refuses an overwrite, follow bob-plugins
  `CLAUDE.md` and `docs/develop/deployment.md`; never pass `-F` on your own.
- bob-cli check: if any bob-cli file changed (docs only is expected), run
  `just docs-check`. Run `just check` only if Rust changed. Never run `just check-full`.

## Step 4: land epic bob-cli-z1 (final step)

The lander already did these steps; do not redo them:

- Child notes, decisions, and commits were verified for all seven phases: bob-cli
  93f8d2b0, f503e0b7, 1ca8a2f5, 2e0f6277, 3fe83329, and b425618d; bob-plugins dc823b07,
  0e453ee7, 4d3394bd, and b1150904.
- Integration review is done. Task `bob-cli-yj` was closed as superseded by z1.1's fix,
  and no other post-start commit needs changes.
- Follow-up triage is recorded on the epic: new tasks bob-cli-z7, z8, z9, za, and zb;
  +1s on bob-cli-gz, w5, and rs; a DISCOVERED ISSUE note on bob-cli-z0; and four
  proposals declined with reasons.

Do this last:

1. Run `sase bead epic-symbols bob-cli-z1`. The lander saw none. If any entry appears,
   resolve it (wire it up, privatize it, add a non-test pragma, or delete it, per the
   Symvision epic-whitelist policy), or re-key its Justfile line to a still-open bead
   that needs the exemption.
2. Close the epic with one note covering the lander's verification and this tale's fix:

   ```bash
   sase bead close bob-cli-z1 --note "Verified all 7 phases against notes, DECISIONS (storage_key=created_at, two_minutes idle cap, no echo suppression, carry stubs keep the field, memory edits limited to decisions + glossary:task-requirement), and commits (bob-cli 93f8d2b0 f503e0b7 1ca8a2f5 2e0f6277 3fe83329 b425618d; bob-plugins dc823b07 0e453ee7 4d3394bd b1150904). Lander just check on b425618d: everything green except the z0-owned queued_names flake (passes alone). Integration: closed bob-cli-yj as superseded by z1.1; no other post-start commit needed changes. Follow-ups triaged per the LAND TRIAGE note. Remaining epic-caused defect fixed: Live Preview req marks now refresh on owner/ancestor edits (bob-plugins <sha>: <tests run and results>)."
   ```

   Replace `<sha>` and the test summary with this tale's actual commit and results.
   Never use `--force` to make the close succeed. If the close is refused, fix the cause
   it names and close again.

3. Run `just symvision` if the bob-cli justfile has that recipe (it currently does not).
   If it is missing, say so in your final report.
4. Set `status: done` in the frontmatter of the epic's plan file,
   `plan:202612/req_birth_minutes.md`. The `PLAN` path shown by
   `sase bead read bob-cli-z1 -r "Need the plan path"` is under the plans repo
   (`sase repo path plans`). It is currently `status: wip`.
5. `bob-cli-z1` has no `parent_bead`, so the landing ends here.
