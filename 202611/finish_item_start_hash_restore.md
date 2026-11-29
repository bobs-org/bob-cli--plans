---
tier: tale
title: Finish item-start backslash restoration and land bob-cli-s0
goal:
  Restore the literal backslash on empty-menu Space or Escape, correct compatibility
  docs, verify the result, and close bob-cli-s0.
size: medium
proposed_by: bbugyi200.apollo.bob-cli-s0.land
proposed_with: codex/gpt-6-astra
bead: bob-cli-s0
status: done
---

- **PARENT:**
  [202611/backslash_hash_item_start_alias.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/backslash_hash_item_start_alias.md)
- **BEAD:**
  [bob-cli-s0](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-s0/README.md)
- **AGENTS:**
  - [bbugyi200.apollo.bob-cli-s0.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-s0.land.md)
- **COMMITS:**
  - [cce38f8](https://github.com/bobs-org/bob-mac-capture/commit/cce38f8f06f86a2bb72fe11ea4ff86391ee67a54)
    — feat(mac-capture)\!: restore item-start backslash menu keys

# Finish item-start backslash restoration and land bob-cli-s0

## Outcome and scope

Complete the remaining contract in `plan:202611/backslash_hash_item_start_alias.md`,
then finish its epic's landing in this tale. After Bob rewrites an item-start `\` to
`#`, Space on the still-empty task-type menu must restore `\ ` and Escape must restore
`\`, close completion, and leave the panel open. Ctrl+[ follows Escape; `q` remains text
in the editor. Restoration is one native undoable edit and must not cause Bob to rewrite
the restored key again.

This is bounded Mac presentation/state work plus regression tests, documentation,
verification, and closeout; one coder can finish it. The Rust alias, lesson, double-tap,
and removal of the old Go To shortcut already landed. Keep the epic's settled
`scope = item_start` choice, including later blank-line items. There is no new grammar
or JSON schema change and no memory edit in this tale.

## Governing decisions

- `decisions:mac-capture-is-a-thin-client`: arm restoration from Bob's successful
  `hash_item_start` response; do not infer capture syntax in Swift.
- `decisions:capture-sigils-say-where-what-how`: the alias opens Bob's task-type
  completion; do not change the meaning or eligibility of `#`.
- `decisions:relation-equals-alias-and-flips`: use native edits and stale-state guards
  for restoration; aliases affect typed keys only, never paste or capture grammar. The
  existing modifier-alias restoration is a useful implementation precedent, not
  permission to change its semantics.
- `decisions:q-and-ctrl-bracket-mirror-esc`: route Ctrl+[ through the same restore
  dispatch as Escape; keep the editor's text exception for `q`.
- `decisions:bob-cli-releases-ride-a-daily-train`: do not edit Cargo versions or
  CHANGELOG.md. The original epic explicitly required a breaking Mac commit for retiring
  backslash Go To; its actual Mac commit omitted `!`. Use
  `feat(mac-capture)!: complete item-start backslash restoration` for the final Mac
  repository declaration and explain the retired Go To gesture in its body. Do not
  rewrite the already-landed commit.

## Landing audit already completed

Read the epic, both phases, and every note again before implementation. The lander
reviewed the approved plan, decisions, real source, and these epic commits:

- bob-cli `0b5ea0fd`: item-start forward rewrite, `hash_item_start` stamp and tip,
  positive/literal/idempotence tests, help, docs, and Capture Alias glossary.
- bob-cli `5858e607`: removal of the glossary's app-local Go To claim.
- bob-mac-capture `f3f21d67`: removal of the Go To interception and its state, new
  lesson and fixtures, native double-tap test, router and decoding tests, and six
  updated documentation pages.

Mac CI run `46301091018` succeeded through lint, build, tests, bundle, launch, and
install/reinstall. Its snapshot `b47e08abceb7660b736729ea3db449f11a85c844` and Mac
`f3f21d67` have identical tree `1878ac9e76aaea74dd572d0b640961c6a9795f4d`. That proves
the existing source compiled, but its tests omitted the restoration contract below.

The source gap is concrete: `CapturePanelModel.applyNativeRewrite` arms
`hashAliasLiteralArm` for the response, but only the `=`, `.`, and `;` modifier aliases
arm `equalsGestureArm` for Space/Escape. The router only consumes the hash arm for a
repeated matching alias key. Space falls through to native typing and leaves `# `;
`.escape` in `CapturePanelController` merely dismisses completion and leaves `#`. There
are no item-start Space/Escape tests.

There is also a documentation inversion in Mac `docs/typing-tips.md` under Version skew:
its `bob = new, Mac = old` row describes an old Bob/new Mac, and its
`bob = old, Mac = new` row describes a new Bob/old Mac. Correct those rows to match the
original epic's explicit version-skew contract.

The lander inspected all commits since epic creation (2026-11-29T16:33:09Z), including
those before the first s0 commit, and fetched the base branch. bob-cli master was
`e3933f25`; Mac master was `f3f21d67` with no later commits. The intervening Gmail,
requirements, prose-summary, cabinet glossary, and Highlights documentation changes
require no alias integration. Recheck drift before close, especially if the concurrent
percent-directives epic `bob-cli-s3` has since changed shared Mac completion code;
preserve its behavior.

Follow-up triage is complete: the sole proposal is `bob-cli-s0.2` note #1, the 6012/6000
`docs/reference/json-outputs.md` budget already tracked by `bob-cli-s2`. Task search,
the recent CI-task sweep, active-epic inspection, and the actual budget functions showed
that `b35b52f2` introduced the overage and `ba3abf84` reduced it to 5994 words;
`e3933f25` remains 5994 with no budget finding. A supplementary note was recorded on s2.
Decline a new task and a new corroboration/promotion for this resolved historical
failure. Carry that outcome into s0's final close note; do not require unrelated s2
closure for this landing.

`sase bead epic-symbols bob-cli-s0` returned no entries at audit time. The epic has no
`parent_bead`. No source changes or verification gate run occurred in the lander's
planning turn.

## Implementation

1. Open `bob-mac-capture` through `/sase_repo` and read its `AGENTS.md`. Read the
   original plan through `sase artifact read`, and open the plans sidecar through
   `/sase_repo` for the final status edit. Use only the paths those tools return. Read
   the current epic and child notes and account for any intervening changes.

2. Add a Bob-proved, stale-safe restore path for `hash_item_start` in
   `Sources/BobMacCapture/CapturePanelModel.swift`, `CapturePanelController.swift`, and
   `CaptureKeyCommandRouter.swift`. Reuse `CaptureNativeRewriteEdit` and the native
   restoration machinery where practical. Keep the existing any-speed hash double-tap
   and pending-reply machinery intact; the generic equals fast-second timing must not
   become the backslash timing policy. An independent opener record or a carefully
   factored shared restore helper is preferable to conflating those gesture policies.

   Arm only after Bob proves this alias. Restore only while the editor's current text,
   caret, and completion context still match that unchanged empty opener. Validate the
   live NSTextView, not just the asynchronously updated model. Typing a query, accepting
   a type/lead, moving the caret or selection, editing, submitting, marked text, or an
   unrelated modal must prevent stale restoration. Navigation that leaves the empty
   opener unchanged must not turn the next Escape into an unrelated action. A refused
   native edit leaves the key on its normal path without partially changing model state.

   Space restores the literal key plus a single space; Escape/Ctrl+[ restore only the
   key. Clear the relevant alias and tip state, suppress another rewrite of that
   programmatic restoration, and dismiss completion. Directly typed `#`, pasted text,
   older Bob responses that do not apply this alias, existing slash hash aliases,
   directive aliases, and Go To retain their current behavior.

3. Add behavioral regression tests in
   `Tests/BobMacCaptureTests/CaptureHashAliasTests.swift` and the existing router or
   native-editor test seams. Drive Bob's fixture response and the actual restoration
   dispatch, rather than asserting only synthetic state:
   - blank item `\` then Space -> `\ `, Escape/Ctrl+[ -> `\`, completion closed, panel
     retained, exact caret and one native undo group;
   - a later blank-line item and a multibyte prefix to prove UTF-8/UTF-16 ranges;
   - typed query, type/lead acceptance, changed selection/caret, marked text, stale
     response/native-edit refusal, and modal precedence;
   - existing slow/fast double-tap, pending replies, slash Go To, Command-\, literal
     typed/pasted `#`, and old-Bob fallback stay intact. Exercise the complete `\`, `f`,
     Tab path with a configured type lead so the new arm cannot undo an accepted type.
     Use bounded async waits. Generate any added Bob JSON fixtures using the current
     bob-cli source.

4. Read the docs reference memory and update the Mac-owned `docs/capture-panel.md` and
   `docs/keyboard.md` with the empty item-start menu's Space/Escape behavior, next to
   its existing double-tap instructions. Fix `docs/typing-tips.md` Version skew: **new
   Bob / old Mac** intercepts blank-draft `\` as Go To and applies later-item `#`
   without the unknown lesson; **old Bob / new Mac** leaves blank-draft `\` literal
   while existing aliases keep working. Its fading section should match the repaired
   restore. Keep the documented Go To sequence Command-\ then `/`. Do not edit unrelated
   memory: the approved Capture Alias glossary correction already landed.

## Verify, then finish the landing

5. Verify the final source before close. Follow the Mac repo's compile policy:
   `just portable-check` (on athena if Swift is unavailable locally), best-effort
   scratch-copy `bundle.sh` and `just typecheck-tests` on the Mac, and
   `Scripts/macos-ci-check` for the full exact-source macOS gate. Never skip compiling
   Swift. Use `/sase_monitor` for long commands and carry this tale's remaining closeout
   into the successor prompt. The precommit snapshot gate supplies source verification
   before the tale's final commit. Use `just check` for bob-cli file-change verification
   and run `just docs-check` for mounted documentation. Do not run `just check-full`.
   Distinguish unrelated failures from regressions; a check-full-only failure is test
   infrastructure, not epic work. After any explicit push, observe exact-SHA macOS CI
   with `/sase_monitor`.

6. **Finish bob-cli-s0's landing in this tale.** There is no separate tale land agent
   and no waiting s0 lander to resume. Do not defer or order closeout after this tale's
   own final commit SHA, push, or postcommit CI. Complete the source gates above and
   close in the same turn as the final code:
   - Re-read s0 and its descendants/notes and original linked plan, and inspect commits
     landed since this audit. Account for newly relevant integration; do not claim the
     old Mac CI covers changed source.
   - Run `sase bead epic-symbols bob-cli-s0`. Resolve every listed exemption by wiring,
     privatizing, adding a valid non-test pragma, or deleting the symbol; re-key only
     when a named still-open later bead genuinely needs it. Apply the same check to this
     tale's assigned bead if it owns exemptions.
   - If this tale is tracked as an open descendant of s0, close its own completed bead
     normally first and mark its linked plan done, so s0's descendant check can pass. Do
     not wait for the finalizer to close it after the parent.
   - Close normally with `sase bead close bob-cli-s0 --note "<verification>"`. Include
     review of both original phases and decisions; the completed native restores and new
     tests; drift/integration results; actual gate evidence; the historical s0.2
     proposal/s2 outcome above; the breaking Mac declaration; and the clean epic-symbol
     result. If close rejects leftover symbols or an incomplete named phase, resolve
     that work and retry normally. Never use `--force` merely to succeed or to advance a
     successful nested landing.
   - Run `just symvision` if available and confirm the whitelist is clean. In the opened
     plans repo, set `status: done` in `202611/backslash_hash_item_start_alias.md`
     (canonical ref `plan:202611/backslash_hash_item_start_alias.md`, the PLAN path on
     s0).
   - Read s0's parent link again; this audit found no parent, so finish normally when
     that remains true. If a parent was added, follow the original landing prompt's
     phase-vs-plan ancestor procedure and stop with a note at any incomplete/ambiguous
     ancestor; never force it closed.
   - Finish through `/sase_final` with commit decisions for every changed repo,
     including the plans sidecar and the breaking Mac subject above. Report s0 closed
     only after its close and plan-status update actually succeed.
