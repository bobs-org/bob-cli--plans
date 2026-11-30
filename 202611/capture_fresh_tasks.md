---
tier: tale
title: Capture fresh Next and Ready tasks with %f and %f0
goal:
  Complete bob-cli-s3.3 with canonical birth stamps, shared eligibility, additive
  output, and grammar 36.
size: medium
proposed_by: bbugyi200.apollo.bob-cli-s3.3
proposed_with: codex/gpt-6-astra
bead: bob-cli-s3.3
status: done
---

- **PARENT:**
  [202611/capture_percent_task_directives.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/capture_percent_task_directives.md)
- **BEAD:**
  [bob-cli-s3.3](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-s3/bob-cli-s3.3.md)
- **AGENTS:**
  - [bbugyi200.apollo.bob-cli-s3.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-s3.3.md)
- **COMMITS:**
  - [4904aca](https://github.com/bobs-org/bob-cli/commit/4904aca6219d8c09851515ff320d9c86f44649c6)
    — feat(capture): add %f/%f0 fresh task directives

# Capture fresh Next and Ready tasks with `%f` and `%f0`

Implement phase `fresh`, bead `bob-cli-s3.3`, of
`plan:202611/capture_percent_task_directives.md` (§§1 and 4). `%f` creates a
human-confirmed Next task; `%f0` creates a human-confirmed Ready task with no priority
level. Both use the canonical freshness writer and the existing capture transaction.

## Starting point and scope

The inspected tree contains `4757d508` (directive registry) and `98d476cc`
(`%s`/`%p`/`%z` migration). Grammar is 35. The registry has no fresh directive or fresh
intent, and existing capture freshness tests exercise rewrites of existing tasks.
`bob-cli-s3.3` is in progress with no previous implementation/remainder notes. Its
dependency `bob-cli-s3.2` is closed. Recheck these facts before implementation and
retain any work that has since landed.

This is a single medium tale: one optional intent threaded through established per-line
parsing and ordinary task creation, with shared eligibility checks and focused
regression coverage. The accepted `upkeep_birth_stamps = count` branch avoids a
cross-repository evaluator change. Completion menus, the handwritten documentation
sweep, memory publication, and Mac presentation remain the parent epic's subsequent
`complete`, `docs`, and `mac` phases.

The parent decisions are final:

- `upkeep_birth_stamps = count`: a `%f0` birth stamp counts toward `upkeep_today` and
  `rotten_daily_budget`. Preserve both existing counters and pin this with a test.
- `memory_glossary = yes` and `memory_decision_records = yes`: the parent `docs` phase
  owns the authorized corrections, including replacing glossary:task-freshness's
  "creation and automation never do" with the explicit human-capture exception. Keep
  this handoff in the completion note so the already-approved correction is delivered
  with the epic; do not re-ask these decisions here.

Governing records:

- `decisions:capture-sigils-say-where-what-how`, refined by the approved parent §1: one
  directive lexer, line-owned task directives, shared refusal copy.
- `decisions:ready-is-freshness-gated`: default creation stays unconfirmed; only the
  explicit new gesture adds a birth stamp.
- `decisions:task-lanes-are-sticky` and `decisions:today-is-read-from-the-ledger`:
  unlinked Next is valid, and freshness never manufactures Today membership.
- `decisions:review-walk-is-tiered` and `decisions:recurring-occurrences-walk-when-due`:
  use existing lane cadence, and refuse recurring and PRE/POST checklist tasks.
- `decisions:projects-block-from-prj-line`,
  `decisions:subprojects-inherit-project-blocking`, and
  `decisions:unblocked-tasks-resurface-as-ticklers`: derived Blocked wins; the stamp
  survives and allows normal TICKLER recovery.
- `decisions:task-decay-is-one-ladder`: a birth stamp creates no keep streak or decay
  event.
- `decisions:bob-cli-releases-ride-a-daily-train`: grammar becomes 36; optional JSON
  fields retain schema 1; version and changelog updates belong to the release train.

## 1. Extend the shared per-line directive model

Add a typed fresh intent (Next or Ready, with its source span) to `TerminalMarkers` and
`ParsedCaptureText` in `src/native/capture_language/model.rs`. Use `None` for all
existing constructors and preserve existing behavior in the absence of the intent.

In `capture_language/directive.rs`, add one Task-scope `%f` family to the registry.
Recognize exactly `%f` and `%f0`; malformed `%f` arguments use the existing invalid /
`unknown_directive` machinery. `%f1` through `%f9` teach that `%f` means fresh Next,
`%f0` means fresh Ready, and priorities use `%p<N>`. Other suffixes, including padded
zeroes, refuse rather than becoming task prose. `%F` remains unknown.

Retain the established edge, masking, protected-range, and escape behavior: tokens are
recognized at either physical-line edge, around route/other markers; a mid-line `%f`
stays prose, and `\%f` stays literal. Do not introduce another `%` recognizer.

Project intent through `apply_line_task_directives`, marker merging in `item.rs`,
`line.rs`, `target_runs.rs`, `sections.rs`, list lowering, and template expansion. Audit
every place that copies `scheduled_offset`/`priority_level`/`snooze` so fresh intent
cannot be silently lost or leak from a header/parent onto another task. An ordinary list
bullet can own the intent; a list header cannot.

Add `SpanKind::Fresh` to the editor model and wire its public name as `fresh`. Extend
editor duplicate tracking by family, preserving source offsets. Two complete fresh
markers, including `%f %f0`, produce `duplicate_capture_marker` on the second
occurrence. Incomplete/unknown neighboring directives keep their own diagnostics.

Validate conflicts after gathering the whole line so token order cannot change the
result. `%f` or `%f0` together with `%s`, `%p`, or `%z` refuses with registry-owned copy
that names the actual tokens: "`%f` and `%s3` both decide when this task returns — keep
one". Keep these conflicts line-local, including lists and template rows.

## 2. Share shape and destination eligibility across surfaces

Put fresh refusal reasons and rendered copy behind the directive registry interface.
Separate pure shape checks from read-only resolved-task facts so strict parsing, editor
diagnostics, capture execution, and the later completion phase use the same decision and
wording. A small dedicated fresh-policy module is appropriate; keep the lexer in
`directive.rs`.

Accepted shapes create exactly one ordinary task on the owning line, including ordinary
routed tasks and new tasks with an explicitly requested block ID or a new-task Pomodoro
link. Test compositions with `%c`, `%t`, `#type`, free clock tags, relations,
blocked-task `*` modifiers, prerequisites, and `<` merge-in. Body-bearing new-task links
must remain distinct from solo existing-task links.

Reject each unsupported writer with a reason naming what it actually writes:

- Existing-task selectors/edits (`@r+id`, solo `@r:id`/`^r:id`, toggle/close gestures)
  and session operations. The existing-task message is: "`%f` marks a new task fresh;
  this item edits an existing task — press Alt+F on it in Obsidian" (use the typed token
  for `%f0`).
- Child notes, drawers, requirements, records, notebook writes, references or `%l`,
  `%n`, transfers, Pomodoro starts, and new `^prj` project creation.
- List headers, with guidance to put the directive on each bullet.
- Recurring tasks, PRE/POST checklist rows, hidden tasks, canonical daily-note
  destinations, and excluded template/conflict destinations.

Use the freshness module's scope rules and the existing task/tag/path parsers. There is
no single reusable birth-scope predicate in the inspected tree: `state.rs` combines
scope with lane/Today state, while query visibility comes from the Dataview engine.
Factor the needed intrinsic eligibility into a helper owned by freshness, reusing its
existing predicates and preserving evaluator behavior. Do not copy scope rules into
capture, and do not use current walk membership as the eligibility test: approved
captures may be Blocked, linked to Today, or in a disabled Next review lane.

For `%f0`, reject a new-task `@route:id` link and any `*` modifier whose resolved Next
or WIP target would promote the new prerequisite to Next. Consult the existing
blocked-task/dependency planner facts, including its project handling, rather than
guessing from spelling or overwriting the promoted lane afterward. Use the parent copy:
"`%f0` keeps the task Ready, but this link makes it Next — use `%f`".

`capture-parse` currently wraps the lexical editor parser with optional vault-backed
annotations. Keep lexical parsing pure; add a narrowly gated read-only fresh eligibility
pass for resolved destination/target facts using the same policy and resolvers as
execution. Never run the mutation planner or read the clipboard just to produce editor
diagnostics. Report known refusals on the fresh token; unresolved draft targets retain
their ordinary needs instead of pretending eligibility is proven. For resolvable drafts,
assert identical refusal copy between parse and execution. Expose the policy for
`capture-complete` to consume in phase `complete`; preserve the existing completion
context routing in this phase.

Recheck after expansion/placement resolves the actual body and destination, including
template substitution, global/forced routing, and clipboard content. Execution uses the
batch overlay so earlier items' changes are visible and all new reads enter the existing
transaction guards. A later invalid item must leave the entire batch unwritten.

## 3. Write canonical freshness after ordinary construction

In `src/native/capture/plan.rs`, choose the ordinary new-task base status before
`capture_task_status`: `*` for `%f`, space for `%f0`, and the current default otherwise.
Preserve the existing derived schedule/prerequisite/project blocking passes and their
`?` status; do not force a lane after those passes.

Apply `freshness::placement::stamp_fresh` as the final transformation of the newly
created root task line after its fields, identity, type/clock, dependencies, merge-in,
and derived status are settled. Update both the staged postimage and result line. Use
the planner's already-resolved `today`, shared by every template row and batch item.
Treat a stamp refusal as a capture refusal, not silent success.

The simplest example on a fixed date is:

```text
Fix sink %f  -> - [*] #task Fix sink [fresh:: 2026-11-29] [created::2026-11-29]
Fix sink %f0 -> - [ ] #task Fix sink [fresh:: 2026-11-29] [created::2026-11-29]
```

The gesture adds no Task Link, ID, priority, refresh interval, keep streak, or Rotten
Log of its own. Explicit link/ID/dependency markers retain their existing effects. With
`%f` plus a new-task link, the link owns Next/Today and the fresh stamp persists after
unlink. With a prerequisite or blocked project, the line remains Blocked and stamped and
normal recovery can mark it TICKLER.

## 4. Publish additive results and grammar 36

Add optional `fresh: "YYYY-MM-DD"` and `fresh_lane: "next" | "ready"` fields to
`CaptureItemResult` in `capture/output.rs`, omitted when no fresh gesture was applied.
`fresh_lane` records the requested lane even when the actual line is Blocked. Keep the
values per task in batches, and preserve single-item flattening and schema 1. Populate
the fields only after successful stamping; existing unrelated freshness rewrites must
not accidentally acquire fresh-capture fields.

Add a dim human suffix following `format_placed_type_suffix`'s conventions:
`· fresh Next`, `· fresh Ready`, or `· Blocked · fresh`, determined from the final line.
Cover dry-run and committed result formats.

Document `%f`/`%f0` in `capture/cli.rs` help. Set `GRAMMAR_REVISION` to 36 with the
parent's explanation: revision 36 adds the fresh task directives, which previously were
unknown. Update grammar assertions and generated CLI reference via `just docs-gen`.
Handwritten contract/glossary rollout stays coordinated with `docs` as scoped above.

## 5. Verification and phase completion

Add focused grammar/editor tests and `tests/cli/capture/fresh.rs` (registered in the
capture test module), reusing existing temporary-vault and fixed-clock fixtures. Extend
freshness evaluator tests only where they prove observable new behavior.

Required coverage:

- Leading/trailing forms, both sides of routes, multibyte spans, escaping/protected
  text, malformed suffixes, duplicates, and conflicts in both token orders.
- Per-line list behavior, no parent/header leakage, template expansion with one date,
  and post-expansion refusals; representative clipboard and merge-in composition.
- Byte-exact task lines from the canonical stamp helper, no extra links/IDs/priority
  metadata, type/clock preservation, and unchanged ordinary capture output.
- Every unsupported writer/scope family, `%f0` promotion conflicts, and strict/editor/
  dry-run agreement, including vault-dependent facts and forced destinations.
- `%f` quiet on capture day, due in NEXT tomorrow by default, due after a configured
  interval, and never walked with `next_interval: false`.
- `%f0` fresh until the note/config interval (default 7), then ROTTEN; its birth stamp
  counts in `upkeep_today` and toward the daily budget. A `%f` lane stamp retains the
  existing lane exclusion from upkeep.
- Prerequisite and blocked-project captures stay stamped Blocked and recover to TICKLER
  through the existing recovery path. A linked `%f` task stays confirmed after unlink.
- Dry-run purity and whole-batch rollback when a later item or expanded row fails.
- Optional fields absent for ordinary capture and present per fresh item, JSON schema 1,
  grammar 36, semantic fresh spans, and all three human suffixes.

Run targeted capture/freshness tests during implementation, then `just docs-gen`,
`just docs-check`, and the canonical `just check` gate. Use `/sase_monitor` for long
verification commands and wait for the staging command itself to exit. If a check fails
identically on the clean base, record the evidence as a `PROPOSED FOLLOW-UP:` note on
`bob-cli-s3.3` and follow the user's instruction to close after the assigned work is
verified; do not create task beads.

Before closure run `sase bead epic-symbols bob-cli-s3.3`. The planning inspection found
none; resolve or re-key any new leftovers to a still-open epic/later phase. Close only
`bob-cli-s3.3` with a note stating the verified behavior/checks and the policy interface
available to `complete`, plus the accepted glossary handoff to `docs`. Leave ancestor
closure to the epic's land agent.
