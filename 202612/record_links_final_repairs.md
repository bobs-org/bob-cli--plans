---
tier: tale
title: Finish Record Link latency, nested dates, and empty-list verification
goal:
  Repair the three remaining Record Link gaps and close bob-cli-wc.8.5 and its ready
  plan ancestors.
size: medium
proposed_by: bbugyi200.athena.bob-cli-wc.8.5.land
proposed_with: codex/gpt-6-astra
bead: bob-cli-wc.8.5
status: done
---

- **PARENT:**
  [202612/record_links_finish.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/record_links_finish.md)
- **BEAD:**
  [bob-cli-wc.8.5](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-wc/bob-cli-wc.8.5.md)
- **AGENTS:**
  - [bbugyi200.athena.bob-cli-wc.8.5.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wc.8.5.land.md)
- **COMMITS:**
  - [60faef8](https://github.com/bobs-org/bob-plugins/commit/60faef8dfd37222ae8868f1d6daf97c04009c2f6)
    — fix(ledger-tools): resolve record links across sibling bullets

# Finish the Record Link landing: bounded rewrite, nested dates, truthful empty-list test

Implement these three bounded corrections, verify the integrated tree, and finish the
landing of `bob-cli-wc.8.5`. This tale has no land agent: its coder owns the closeout
below, including ready plan ancestors. Do not wait for this work's final commit, push,
SHA, or post-push CI before performing the closeout.

## Verified starting point

Read the scope and every note on `bob-cli-wc.8.5` and its three phases with
`sase bead read <id> -r "Need landing evidence and current notes"`. Read the plans with
audited artifact access:

- `plan:202612/record_links_finish.md` — this epic's specification.
- `plan:202612/record_links_landing_fixes.md` — parent `bob-cli-wc.8`.
- `plan:202612/record_ref_plus_and_sections.md` — root `bob-cli-wc`.

The lander reviewed all three phase commits: bob-cli `9f3c0f2c`, bob-plugins `e50bf94f`,
and bob-mac-capture `2d41843e`. The normal comma/tip behavior, real exact-stem
completion, router-based Return/Tab tests, old string-group decoder, Bob-owned links
copy, mode-neutral jumps, frontmatter exclusion, eye-off icon, hidden-only notification
guard, and footer/ladder changes are implemented.

Integration reviewed through bob-cli `9f3c0f2c`, bob-plugins `2b335af0`, and
bob-mac-capture `2d41843e`: bob-cli's intervening `4aeec603` book overwrite change does
not overlap; the plugin's `72e83cbe`, `8e1970cd`, `02bf9dcf`, `3117155a`, `8c0366ac`,
and `2b335af0` chapter work shares cabinet hosting but leaves Record Link source
unchanged. Combined record-walk, Links, cabinet-chrome, and chapter tests passed (84
tests); `npm run build:check` passed. Preserve the chapter work when regenerating
`main.js`. Refresh the comparison for any subsequent commits.

Mac precommit snapshot `cffd18e66e65e86b0c6798628c5bbf32ed0856dd`, CI run 48501904537,
was independently confirmed green for Build, Test, Bundle, Launch, and Install. The
post-push run for `2d41843e`, 48507414144, was still running at review; do not describe
that master run as green without checking it.

The lander completed follow-up triage in the epic's LAND REVIEW / TRIAGE note: none of
its three children has a `PROPOSED FOLLOW-UP:` entry. All three gaps below are
epic-caused and remain epic work. No unrelated task is deferred to the coder. The
missing live Obsidian pass and Mac latency/end-to-end pass remain explicit conditional
checks under the existing plan, not newly invented blockers.

## Governing decisions and fixed choices

Read the cited decisions through `/sase_memory_read` before implementing.

- `decisions:capture-keystrokes-have-latency-budgets`: name the changed lane, preserve
  read-free task drafts, benchmark before/after, and do not land a greater-than-20%
  regression. Athena measurements are not Mac acceptance.
- `decisions:record-plus-names-a-sibling`: record comma and plus claim exactly the
  shared record grammar; task commas remain `parent_task`.
- `decisions:mac-capture-is-a-thin-client`: fixtures come from Bob; Swift renders Bob's
  alias proof, rows, and copy without inventing syntax.
- `decisions:capture-type-expansion-types-the-lead`: record refs never auto-apply.
- `decisions:cabinets-absorb-catalogs-at-render-time`: the Links cabinet remains derived
  and read-only; do not change stored note bytes.
- `decisions:album-tracks-are-stored-projections` and
  `decisions:tree-notes-walk-sibling-rings`: retain track exclusion and walk order.
- `decisions:bob-cli-releases-ride-a-daily-train`: do not edit Cargo versions or
  `CHANGELOG.md`; no JSON shape or grammar revision change is needed here.
- `decisions:decision-rules-are-read-at-planning-time`: consult governing decisions
  again if implementation changes behavior outside this plan.

Keep the accepted choices: `record_sections = full`, `plus_non_ref = prose`,
`cross_album_ref = refuse`, `section_catalog = record_only`. No memory change or new
policy exception is proposed.

## 1. Resolve the comma-rewrite latency regression in bob-cli

The `9f3c0f2c` commit and phase `bob-cli-wc.8.5.1` note 1 report warm Athena p95 for
`rewrite-record-comma` rising from 5.711 ms to 9.406 ms (+64.7%). The plan explicitly
blocks a regression over 20%; calling the read intentional does not waive that limit.
The accompanying completion lane was +6.7%.

Reproduce an A/B with equally built release binaries (before `9f3c0f2c`, and the current
tree), the same vault/drafts, private benchmark caches, warmup, and at least 30 samples.
Use `scripts/dev/bench_capture --only rewrite-record-comma,complete-record-ref`, its
repeatable `--bob` argument, and `--json`. Keep scratch builds within the workspace.
Preserve the original measurement; if the new result differs, explain the measured
difference rather than silently discarding it.

If confirmed, optimize the actual rewrite path. Relevant code:

- `src/native/capture_rewrite.rs`, `CaptureRewriteResult::new` loads
  `record_policy_for_draft` for the comma/plus preflight.
- `src/native/capture_record.rs`, `record_policy_for_draft` calls
  `RecordContext::resolve_route_head` for each candidate.
- `src/native/records/context.rs`, `resolve_route_head` reparses the album head through
  `route_album_identity`, resolves the owner chain, and builds breadcrumb presentation
  even though the rewrite response needs only grammar policy.
- `src/native/albums/registry.rs`, `resolve_route_head` already owns bounded
  schema/claim resolution.

Prefer sharing that authoritative claim/schema result while avoiding unused presentation
work on the rewrite lane. Do not invent a second grammar, skip invalid-album/path
confinement checks, weaken refusals, or add stale caches. If the existing shared policy
API needs a narrowly scoped construction mode, keep full metadata unchanged for
parse/completion/preview consumers. Verify multiple draft routes remain correctly
claimed and the cursor selects the right item.

Keep existing comma, glued-comma, task-parent comma, typed-plus tip, and no-route tests.
Add meaningful read-count/scaling coverage for the optimized path so ordinary drafts
perform no album read and unrelated vault size cannot change the cost. Re-benchmark both
lanes and record the original baseline, current-before, and final-after results with
host, revision, build mode, samples, and lane costs. Update
`docs/develop/capture-performance.md` only as needed, following `docs.md`. The final
comparison must satisfy the existing 20% rule; a persistent miss keeps the epic open and
requires explicit further resolution, never a silent exception.

## 2. Correct first-level stamp ownership in bob-plugins

Open `bob-plugins` with `/sase_repo` and read its `AGENTS.md`. Work in source fragments,
respect the 1000-line limit, and regenerate the committed bundle.

Reproduction against the current generated plugin helpers:

```text
- *2026-12-09 10:00* — root
  - first child
  - [[eat/b|Bravo]]
```

`recordLinkIndexMentionStamp(source, {line: 1})` returns `2026-12-09`, but `{line: 2}`
returns `null`. In `plugins/bob-ledger-tools/src/242ib-plugin-record-links-model.js`,
`recordLinkIndexFirstLevelBulletLine` stops when the previous bullet has the same
indent. A preceding sibling is not the first-level owner. Since this epic wired the
helper into real date collection, nested mentions still lose their date and may select
the wrong snippet.

Resolve the true first-level bullet through preceding sibling/deeper subtrees, without
crossing headings, fences, or unrelated top-level content. Reuse real Obsidian list
ancestry when appropriate, or correct the text walker with explicit boundary handling.
Keep `#hide` exclusion, frontmatter-only behavior, Markdown stripping, and
last-body-mention fallback.

Add regressions for a second and later sibling, nested grandchildren after a sibling
subtree, and a section boundary. Exercise both the exported helper and the real
`metadataCache changed(file, data)` -> index -> cabinet path using ListItemCache entries
with parent line numbers and no `original`. Assert the row date and correct newest-dated
snippet, not merely that rendering completes. Keep document-order ties consistent with
the existing contract.

## 3. Prove the settled empty-list restore case in bob-mac-capture

Open `bob-mac-capture` with `/sase_repo` and follow its `AGENTS.md`.

`testRecordNoteCommaRestoreAndA9StatesUseRealBobReplies` in
`Tests/BobMacCaptureTests/CaptureModifierAliasTests.swift` supplies
`record-complete-record-ref-empty.json` (query `zzzz`, cursor 22, replacement 17..22)
for the bare-plus draft `@eat/nagi\n- note +` (cursor 18). It waits only for rewritten
text and the opener arm, then immediately restores. This does not prove the specified
settled empty-list state using a matching real response.

Extend `Scripts/generate-record-fixtures.sh` with an isolated album containing only the
current record, so a bare plus truthfully returns zero sibling rows. Generate the
matching parse, comma rewrite, and bare-plus completion replies from the current built
Bob. Retain the existing `+zzzz` fixture for its own query. Update the fixture README
and fake-bob dispatch for the exact new draft.

For Space and Escape tests, wait for the matching current completion response, its
expected cursor/range and zero candidates, and the completion lane to settle before
routing the key. Assert the live alias arm, the exact restored text (`, ` or `,`),
cleared restore state, and no capture mutation. Keep a separate pre-response-window
test, and keep populated-list, fast `,,`, Parent Task comma, Undo, paste, stale-reply,
tip, Return, and Tab coverage. Fix production code only if the truthful settled-state
test exposes a defect. Never hand-edit fixture JSON to make these assertions pass.

## 4. Verify and integrate before closeout

Recheck later commits in all three repositories and preserve overlapping work.

- bob-cli: `just check`, benchmark harness self-tests, and `just docs-check` for changed
  docs/help. Do not run `just check-full`. A check-full-only infrastructure failure is
  not remaining epic work.
- bob-plugins: `npm ci`, `npm run build`, `npm run build:check`, focused record
  walk/Links/chrome/chapters suites, `npm test`, `npm run validate`, and
  `npm run docs:check`. `npm test` includes performance tests. The known tree-navigation
  timing flake is `bob-cli-vi`; follow task triage if independently reproduced, without
  broadening the product fix.
- Mac: `just portable-check`, `just docs-check`, best-effort scratch Mac compile, and
  the required `Scripts/macos-ci-check` against the final worktree snapshot. Use
  `/sase_monitor` for long commands and continue until their results are known. Never
  land uncompiled Swift. Preserve the requirement to watch post-push exact SHA CI, but
  do not order this tale's closeout after its own final commit or push; the precommit
  snapshot gate verifies its code before closing.

Deploy the integrated plugin with
`bob plugins sync --repo <opened-path> --no-pull -p bob-ledger-tools` and confirm it
reports synced. At review, an explicit list against the opened source reported
ledger-tools drift, with another checkout's dirty-deploy stamp at `e50bf94f`; current
source includes subsequent chapter fixes. Follow `docs/develop/deployment.md` if the
guard refuses. Do not force or overwrite an unlanded build. Establish the clean landed
baseline before editing if needed; same-checkout dirty iteration is supported after that
baseline. Use `/sase_final` for commits, not a manual commit to unlock closeout.
Complete the deployment runbook's applicable smoke checks. If a genuine external deploy
blocker remains, record it and leave the epic open.

If Obsidian is reachable, do the specified live Record Link pass. If a compatible Bob is
installed on the Mac, run the latency report and end-to-end record pass. Otherwise
retain the explicit pending limitations allowed by the original plan.

## 5. Finish this epic and all ready directly parented plans

Do this in the same turn as the final verified code; the host commits it after
`/sase_final`. This tale has no later lander that will return to do these steps.

1. Read `bob-cli-wc.8.5` and its children again; reconcile every note with the final
   code and verification. Include the lander's triage outcomes, the three repairs,
   post-start integration, deployment, test/bench evidence, and any explicitly permitted
   pending live checks in the close note.
2. Run `sase bead epic-symbols bob-cli-wc.8.5`. Resolve each symbol by wiring,
   privatizing, a justified non-test pragma, or deletion; re-key only when a named
   still-open later bead actually requires the exemption. Review found none, but rerun
   the command. Close normally:
   `sase bead close bob-cli-wc.8.5 --note "<the verified scope and evidence>"`. Resolve
   any rejection and retry normally. Never force a successful landing.
3. Run `just symvision` if that recipe is available (it was absent in bob-cli at review;
   record that explicitly rather than inventing a passing run). Set `status: done` in
   this epic's actual linked plan, currently `plan:202612/record_links_finish.md`,
   through its sidecar opened by `/sase_repo`.
4. Read `bob-cli-wc.8.5` for its current `parent_bead`. The known parent is the plan
   bead `bob-cli-wc.8`, not a phase. Read its previous landing note, every descendant
   and every note, and `plan:202612/record_links_landing_fixes.md`. Recheck source,
   post-child drift, descendant closure, linked-plan status/readiness, and all
   unresolved acceptance items. If fully complete, retire its entries from
   `sase bead epic-symbols bob-cli-wc.8`, then close with
   `sase bead close bob-cli-wc.8 --note "<what was rechecked>"`, run available
   `just symvision`, and mark its linked plan `status: done`.
5. Repeat that full parent-plan review for `bob-cli-wc`, whose linked plan is
   `plan:202612/record_ref_plus_and_sections.md`. Read its previous landing notes, all
   descendants/notes, accepted DECISIONS, source, plan readiness, and subsequent drift.
   Preserve the prior follow-up outcomes (including wg/wh/wi/wj, vi, s2, and w6); do not
   duplicate them. When fully complete, resolve `sase bead epic-symbols bob-cli-wc`,
   close normally with a verification note, run available `just symvision`, and mark its
   plan done. Check for any further directly parented plan and apply the same rules.
6. Stop at the first incomplete or ambiguous ancestor, append a precise blocker note to
   that parent, and report it. If a parent is instead a phase, verify the child plan
   satisfied its scope, close only that phase normally, and leave its containing epic to
   its waiting land agent. Never use `--force` to advance a successful nested landing. A
   genuinely canceled/superseded scope needs an intentional reason and resolution, not a
   force merely to make close succeed.
7. Finish through `/sase_final` with every changed repository declared for commit.
   Report exactly which epics closed and any remaining parent blocker.
