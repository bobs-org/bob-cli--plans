---
tier: tale
size: medium
title: Finish queued-reference parent selection and land bob-cli-w6
goal:
  Repair the remaining inbox classification, cached completion, and stale parent-offer
  gaps, verify the integrated feature, and close bob-cli-w6 in the implementation turn.
proposed_by: bbugyi200.apollo.bob-cli-w6.land
proposed_with: codex/gpt-6-astra
bead: bob-cli-w6
status: done
---

- **PARENT:**
  [202612/require_ref_capture_parent_1.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/require_ref_capture_parent_1.md)
- **BEAD:**
  [bob-cli-w6](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-w6/README.md)
- **AGENTS:**
  - [bbugyi200.apollo.bob-cli-w6.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-w6.land.md)
- **COMMITS:**
  - [e48f96d](https://github.com/bobs-org/bob-mac-capture/commit/e48f96d9f0e1a8766a45a5b1074d161367184e4f)
    — fix(mac-capture): repair ref-parent landing warm-cache filter and offer lifecycle

# Remaining work and evidence

This is one bounded coding assignment spanning bob-cli and its linked `bob-mac-capture`
repository. It finishes the landing; there is no later land agent for this tale. Read
`sase bead read bob-cli-w6 -r "Need landing audit and decisions"` and its three closed
phases, then use the audited artifact command to read
`plan:202612/require_ref_capture_parent_1.md`. Open the Mac repository through
`/sase_repo` and obey its `AGENTS.md`.

The lander audited bob-cli `c3340e04` and `5e5a1b0d`, Mac `da24d762` and `40306559`,
every phase note, and intervening commits. The main planner refusal and Return-opened
picker are implemented. Preserve those changes. The approved choices remain: typed inbox
routes are allowed; the refusal applies everywhere; the Mac uses a filterable card;
first run selects the first eligible target; no memory edits.

Remaining defects are visible in the current source:

- `src/native/capture_targets.rs::with_parent` treats several literal inbox stems as
  inboxes regardless of their parent, and a parsed parent stem alone is not the
  canonical-resolution rule used by `task_complete::successors::is_inbox_note`. The
  original plan's required scanner/classifier parity test is missing.
- `capture_complete/engine.rs` and `directives.rs::stage_one_candidates` duplicate the
  reference-context predicate; the approved plan required one shared helper.
- Mac `CapturePanelModel.cachedRouteCompletion` ranks every cached target without the
  new reference-context inbox filter. This bypasses bob's correct filtering. Concurrent
  commit `367fe19c` also changed this function for item-leading record routes; retain
  that behavior.
- `noteRefParentOffer` clears its cached offer only when the draft changes. A later
  same-draft library-hit success or unrelated refusal leaves the old offer present, can
  replace the correct status with "needs a home", and can reopen the picker.
  `PendingRefParentOffer` records a generation that its consumer does not check.
- `CaptureFileUnderPanelTests` has immediate-Return-before-parse and apply-all coverage,
  but lacks an independently held live-preview test and a sequential two-URL
  refusal/reopen test with refreshed byte offsets.
- Documentation integration regressed: `f22e3139` repaired route-scope overages
  (configuration 5988 words, JSON reference 5995); w6.3 `5e5a1b0d` added 10 counted
  words and `just docs-check` now fails only JSON reference at 6005/6000. This is
  current epic work, even though w6.3's historical note described a base failure.

The lander's `cargo fmt --all -- --check` passed. It did not run `just check`.
`sase bead epic-symbols bob-cli-w6` returned no entries. The epic has no `parent_bead`
at audit time. Its plan is still `status: wip`.

# Governing decisions

Honor `decisions:mac-capture-is-a-thin-client`: Swift uses Bob's semantic facts and
never parses URLs or route grammar to identify reference drafts. Honor
`decisions:capture-keystrokes-have-latency-budgets`: use cached facts, no new per-target
reads/index builds, no extra per-keystroke request lane, and latest finished analysis
controls the offer. Preserve `decisions:q-and-ctrl-bracket-mirror-esc`,
`decisions:capture-sigils-say-where-what-how`, and
`decisions:notebook-routes-write-notes`. Keep reference birth and parent semantics from
`decisions:references-are-ingested-at-birth` and
`decisions:reference-parent-is-projected-eagerly` intact. Follow
`decisions:bob-cli-releases-ride-a-daily-train`: no version or changelog edits. Do not
restore the original plan's historical grammar 43 over concurrent grammar 47 changes;
this repair does not change capture grammar or existing parse output.

# Implementation

1. **Make inbox facts match the existing classifier.** Derive `is_inbox` from
   snapshot/index facts the capture-target scan already owns. The synthetic default
   inbox is true. Real notes follow `is_inbox_note`: root `inbox.md`, and only direct
   area children whose parent canonically resolves to it; project/untyped children and
   area grandchildren are false. Remove unconditional name-based classification of the
   four child inbox stems. Reuse a pure fact helper if useful, without building a new
   note index or reading each target again. Add parity fixtures for all five normal
   inboxes, a custom direct area child, a project child, an area grandchild, a familiar
   inbox stem with a different/missing parent, and supported parent link spellings.
   Exercise all scanner variants, including completion. Factor the full reference
   predicate into one helper used by route completion and directive candidates; keep
   ordinary task routes and typed `@mac` unchanged.

2. **Integrate the Mac cache with reference filtering.** Make empty-query `@` completion
   for a reference item omit inbox rows even on a warm target cache. Use Bob-authored
   mode/spans/item context, and `isInbox`; never classify the draft with a Swift URL
   regex. If incomplete semantic context cannot safely establish the answer, defer that
   context to `capture-complete` rather than synthesize a different list. Older Bob
   still uses the documented `kind == "inbox"` fallback. Keep ordinary empty `@`
   completion, typed `@mac`, record route continuations, multi-item item ownership, and
   any newly landed route-scope deferral working. Add warm-cache panel regressions for
   reference empty-query filtering versus typed inbox and ordinary task queries, with
   and without `is_inbox`.

3. **Retire stale offers and lock the async paths.** Every accepted, current analysis
   result must replace or clear the pending parent offer, even when its draft text is
   unchanged. Preserve process identity and generation freshness; stale results may
   neither clear a fresh offer nor authorize a picker. Test a same-draft transition from
   needs-parent to a library hit and to another refusal, plus editing/client-change
   invalidation. Keep Esc dismiss-only and Return reopen for a still-current
   needs-parent offer. Cover Return while a dry run is held independently of parse using
   `FAKE_BOB_CAPTURE_DRY_RUN_DELAY_SECONDS` (or a deterministic bounded gate), for both
   queued-default old Bob and the new coded refusal. Assert no premature write, no draft
   loss, and eventual picker opening. Add a sequential multi-URL test: choosing the
   first item resumes analysis/submit, the remaining refusal supplies updated offsets,
   the second choice preserves unrelated task text, and the final batch succeeds. Keep
   apply-all descending offsets, null template offsets, aliases, remembered-parent
   exclusions, and the alias-tip retirement repair green. Async tests must use bounded
   waits.

4. **Repair the documentation integration.** Read `docs.md` through `/sase_memory_read`;
   compact `docs/reference/json-outputs.md` below its existing cap while preserving both
   the route-scope and `ref_parent_required` contracts. Preserve published links. Do not
   raise caps or rewrite the documentation architecture. Update the stale opening
   comment in `tests/cli/capture/ref.rs` that still says bare links queue by default. No
   memory file changes.

5. **Verify the final tree and intervening drift.** Review commits added after bob-cli
   `5e5a1b0d` and Mac `e65a72d0` before concluding integration. Preserve record
   sections/refs, prose refusal, route scopes, book birth, and copy/alias behavior. Run
   focused Rust capture-target/completion/reference tests and the meaningful new Mac
   tests, then `just check` and both repositories' `just docs-check`. Do not run
   `just check-full`. A separate check-full failure after check passes is
   infrastructure, not remaining epic work.

   Compile every Swift change: `just portable-check` (athena if necessary), the
   best-effort scratch Mac bundle/typecheck prescribed by Mac `AGENTS.md`, and
   `Scripts/macos-ci-check` before closeout. Use `/sase_monitor` for long commands; its
   continuation must execute the rest of this tale. Do not use the live Mac checkout or
   install the app. Format only changed Swift lines. Use the pre-land snapshot gate so
   closeout does not depend on this work's final commit or push.

   Record before/after lane evidence for capture-targets, route completion, and dry-run
   using `scripts/dev/bench_capture` on the same fixture/build profile. Measure the
   affected Mac cached completion, picker-open and filter paths using the existing
   performance harness/signposts: picker open <=100 ms, local filter <=16 ms; a >20%
   regression blocks completion. Do not call an unrelated historic benchmark proof of
   this repair. Record any independent failure through `/sase_new_task`; epic-caused
   failures stay in this assignment.

# Follow-up triage already performed

- w6.2 note #3: independently reproduced hosted-runner cancellation being reported as
  exit 1. New small bug task **bob-cli-wf**, related to **bob-cli-th** (run discovery)
  and **bob-cli-ok** (test deadlines), owns it. It is not a prerequisite.
- w6.2 note #9: no separate task. The held-live-preview regression is required by the
  approved epic and is covered in step 3.
- w6.3 note #1: no separate task. `f22e3139` fixed the historical route-scope overages.
  The current JSON reference recurrence is caused by w6.3 and is repaired in step 4;
  corroboration is recorded on existing **bob-cli-s2**.
- The proposed decision record remains declined by the epic's explicit
  `decision_record = no`; do not edit memory. Tightening the deliberate inbox hatch is
  speculative and outside this work.

# Final step: complete this landing

After the preceding verification, finish the landing in the same turn as the final code.
Do not defer it until a final commit SHA, push, or post-push CI exists. Post-push Mac
exact-SHA watching remains required when a push occurs, through `/sase_monitor`, but
must not become a dependency of this closeout.

1. Re-read `bob-cli-w6` and every descendant with `sase bead read ... -r ...`, confirm
   all notes above are addressed, and recheck the linked original plan. If the host gave
   this tale its own child bead, close that completed child normally first so it does
   not block its parent; do not force any close.
2. Run `sase bead epic-symbols bob-cli-w6`. For every entry, wire it up, privatize it,
   add an appropriate non-test pragma, or delete it per Symvision policy. Re-key only to
   a still-open later bead that demonstrably needs the exemption. No judgment or stale
   w6 exemption may be left for another agent.
3. Close with `sase bead close bob-cli-w6 --note "<verification>"`, recording
   source/commit and post-start integration review, the actual test/benchmark outcomes,
   every triage disposition above, and the completed repair evidence. Retry only after
   resolving any rejected symbols or unfinished descendants. Never force merely to
   succeed or to advance a successful nested landing.
4. Run `just symvision` if that recipe is available (the audited bob-cli justfile
   currently has no such recipe). Open the plans repository with `/sase_repo`, use the
   PLAN path returned by `sase bead read`, and set `status: done` in
   `plan:202612/require_ref_capture_parent_1.md`.
5. Re-read the epic for its parent link. The audited epic has **no parent**, so no
   ancestor close is presently required. If one was added meanwhile, follow the landing
   contract: a parent phase is verified and closed normally by itself; a parent plan
   requires all-descendant/notes/linked-plan and post-child drift readiness, symbol
   cleanup, normal close, Symvision, and its plan status update. Continue only through
   complete directly parented plans; note and report the first incomplete or ambiguous
   ancestor. End through `/sase_final` with all edited repositories declared. No
   follow-up land agent is expected.
