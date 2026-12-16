---
tier: tale
title: Restore the backslash alias and type leads before existing capture text
goal:
  Typing backslash then f before a separated task title inserts the FIX marker and lead
  while preserving the title, unfinished route and undo behavior.
size: medium
decisions:
  route_only:
    ask: Should a type lead also start a title before a lone trailing @route?
    choices:
      preserve: Keep the existing marker-only result for `#f @dev`
      insert: Allow `#fix Fix @dev` when the inserted lead makes @dev the destination
    default: preserve
    why: A lone @dev would change from title text to a destination when the lead lands.
    answer: preserve
  alias_glossary:
    ask: Update the Capture Alias glossary to cover a separated title after the caret?
    memory:
      - glossary:capture-alias
    default: true
    corrects: a continuation line or a backslash before title text stays literal.
    answer: true
proposed_by: bbugyi200.apollo.jc
proposed_with: codex/gpt-6.3-astra
decided_by: reviewer
decided_via: tui
create_time: 2026-12-16 11:36:58
status: wip
---

# Let a type lead precede an existing capture title

## Reproduce the reported edit

Vault task `bob.md#^fix-type-leads`, recording `vid/20261216_111916.mp4` (bob-cli
`9bcf38c`, Bob Mac Capture `5248f31`). The caret is **before an existing space**. At 0.7
s and 3.1 s the backslash stays literal. At 4.2–5.3 s Bryan types `#fix`, Space and
`Fix` by hand. With `FIX: Fix` in `capture.type_leads` and `f` resolving uniquely to
FIX, the panel should behave as follows.

| Step                                 | Draft with ▌ marking the caret                           |
| ------------------------------------ | -------------------------------------------------------- |
| Start                                | `▌ stranded escalations! @sase:`                         |
| Type `\` or a real `#`               | `#▌ stranded escalations! @sase:` with the type menu     |
| Type `f` or accept FIX from the menu | `#fix Fix ▌stranded escalations! @sase:`                 |
| Backspace after automatic expansion  | `#fix▌ stranded escalations! @sase:`                     |
| Backspace again                      | `#▌ stranded escalations! @sase:` with the menu reopened |

Read-only probes on installed bob `f029624` reproduce the guards, unchanged in these
modules at HEAD. `capture-rewrite -c 1` reports no change. At byte 2, `capture-complete`
on `#f stranded escalations! @sase:` already selects FIX via `auto_apply`, subject
`new`, but omits `lead`. The marker-only and hand-completed drafts both parse as
`incomplete` with route `sase`, need `pomodoro_id` and no diagnostics. Preserve that
pending choice. Nothing submits or fills the ID.

## Make both editor operations agree in bob-cli

1. In `src/native/capture_language/rewrite.rs`, change only the suffix check in
   `expand_item_start_hash_alias`. Allow the end of the physical line or a space/tab
   immediately after the key, regardless of later text. Keep
   `item_start_alias_position_ok` and require the swapped bare `#` to resolve to
   `TaskType` with the exact one-byte replacement. Preserve the cursor,
   `expand_sigil_alias`, `hash_item_start` and its reverse typing tip through the
   existing forward proof. No vault lookup. Keep `\word`, `\#fix`, doubled keys,
   continuations, templates and no-cursor input literal. Leave item-start dot, slash and
   the mid-line `\` → `%` rules alone.

2. In `src/native/capture_complete/task_types.rs`, relax `lead_anchor_line_end` for a
   separated suffix on the item's first physical line. Keep the leading marker, new
   subject, configured lead, allowed row and editor-only gates. Keep the current
   empty/whitespace-only and child-below cases intact. For a populated line, reuse the
   first existing space or tab after the accepted marker and insert the lead plus one
   space immediately after that separator. Preserve every authored byte outside the
   marker, including extra whitespace, other items and child lines. For the recording
   the range is `[0,2)`, replacement `"#fix"`, candidate `cursor_after: 4`. The lead
   uses the existing fields
   `{"text":"Fix","insert_at":5,"insertion":"Fix ","cursor_after":9}`. All offsets are
   absolute UTF-8 bytes in the appropriate draft.

3. In `probe_lead`, compare the same item after marker acceptance (D0) and after
   insertion (D1). The current Task-only and body-ends-in-lead checks both reject the
   example. Use the editor parser with the same policies for both drafts, retaining
   notebook and record resolution and reusing completion options from
   `capture_complete/engine.rs` where needed. Prove the lead became title text at the
   insertion point and removing that addition from the parsed body recovers the original
   words in order, including any leading clock tag. Avoid a loose substring test. Skip a
   row whose title already begins with that whole lead (case-insensitive, including
   multiword leads), so `#f Fix it` never doubles `Fix`.

   Admit ordinary new tasks and new `PomodoroTask` titles. Also admit a titled
   `Incomplete` item with a trailing new-task destination placeholder such as `@dev:`,
   `@dev^` or `@` only when its corresponding need, spans, route and mode survive. Never
   admit arbitrary incomplete modes. Require the accepted type span, stable destination,
   block ID, other marker meanings and outstanding needs, and no new diagnostic. Retain
   the existing empty-title exception for clearing `type_marker_needs_task`. Suppress
   the lead if a route would become prose (`#f @dev report`), or the edit would turn a
   link, Go To, existing subject, note, project, template, reference, directive-owned
   item or action into a task. Keep candidate ranking, refusals and `auto_apply`
   independent of the lead.

> [!decision] route_only = insert Make one explicit exception for a sole, ordinary
> `@dev` after the marker. D0 currently reads `@dev` as body text. Require D1 to parse
> as a plain new task with exactly the configured lead as body and that same token as
> its only destination, with no diagnostics. Change the `#f @sase` regression and
> document that exception. Never extend it to `@dev:id`, `@dev^id` or a bare unfinished
> link.

> [!decision] route_only = preserve Retain the lead-free `#f @sase` test since inserting
> a title would change the role of the token. A title with a trailing route remains
> eligible.

## Verify the client against Bob's edits

Use `/sase_repo` to open `bob-mac-capture` and follow its `AGENTS.md`. Generate focused
parse, rewrite and completion fixtures with the changed `BOB_BIN` in the scratch vault
of `Scripts/generate-task-type-fixtures.sh`. Use a separate FIX config with a unique `f`
or explicit accelerator, since the shared fixture also defines FIXUP. Wire the actual
cursor positions into `Tests/Fixtures/fake-bob`. Exercise direct `#`, the live alias and
menu acceptance in `CaptureHashAliasTests`, `CaptureTaskTypeLeadHostedTests` and
`CaptureTypeExpansionHostedTests`. Use bounded waits and check text, caret and zero
writes. Include literal restore by second backslash, Escape and Space, stale replies, a
multibyte earlier item and a lead-free row.

In `CapturePanelModel.swift`, the shared insertion plan already distinguishes marker
caret 4 from insertion offset 5. The native Backspace handler in
`CapturePanelController.swift` puts the caret at the deletion start (5), which can
disarm the parked marker at 4. For a matching automatic expansion whose lead deletion
restores the exact parked draft, return and restore the parked UTF-16 caret with the
deletion range. Preserve the normal deletion caret otherwise, including the child-below
case. Check second Backspace, Tab reinsertion, and two independent ⌘Z edits back to `#f`
with the suffix. Keep existing movement/IME guards, one absorbed Space, submit keys
consumed while the expanded lead is untouched, and modified menu acceptance skipping the
lead. Swift applies Bob's bytes without parsing the suffix.

## Regression tests, documentation and gates

- Start with failing tests in `src/native/capture_language/tests/{rewrite,alias_tip}.rs`
  and `tests/cli/capture/{rewrite,complete_task_types}.rs`. Move the spaced `\ Buy milk`
  and both `\ foo` counterexamples into positive coverage. Test the exact sequence by
  applying the JSON edits, checking the reverse tip at cursor 1, then reparsing D1.
  Cover plain, routed, incomplete and completed new-task titles, bulk offsets, tabs,
  Unicode, duplicate leads, an ambiguous prefix with manual acceptance, trailing
  `title #f`, children, protected contexts and unchanged shell, paste, parse and write
  behavior. Compare a completed draft with hand-typed capture in an isolated vault.
- Update `docs/capture.md` (typing, alias, tips, completion), CLI help in
  `src/native/capture_rewrite.rs` and related stale comments. Use generic examples.
  Update the linked repo's `docs/capture-panel.md` and `docs/keyboard.md` at source.

> [!decision] alias_glossary Use `/sase_memory_write` to update `glossary:capture-alias`
> with the new space/tab boundary for `\` and the remaining glued escape and
> continuation cases. Republish with `sase memory init`.

- Regenerate with `just docs-gen`, review the relevant golden and generated pages, run
  `just docs-check` in both repositories and `just check` in bob-cli. Use
  `/sase_monitor` for long checks.
- Measure warm release builds before and after with
  `scripts/dev/bench_capture --json --only rewrite-alias,complete-hash` and both `-b`
  paths. Also time the exact mid-line probes, since the stock rewrite lane uses dot. For
  orientation, Apollo installed bob, two warmups then 20 runs, gave p95 7.60 ms for
  backslash, 7.89 ms for the tip, 35.44 ms for bare `#` and 36.95 ms for `#f`. Report
  matched p50/p95, distinguishing CLI from Mac paint. Use the warm Mac and
  `Scripts/capture-perf-report` per `docs/develop/capture-performance.md`. No extra
  subprocess, per-row I/O or vault scan. A budget miss (type menu p95 over 50 ms) or
  regression over 20% blocks landing.
- Compile and test Swift. On Linux use `just portable-check` (athena if needed). Best
  effort on macOS, build a clean scratch copy excluding `.git` and `.build` with
  `Scripts/bundle.sh` and `just typecheck-tests`, then remove it. Run the linked
  `Scripts/macos-ci-check` before landing and watch each push's exact SHA to green via
  `/sase_monitor`. Report any unavailable Mac verification explicitly. Leave live
  drafts, vault notes, versions, grammar, JSON schema and capture execution unchanged.

## Governing decisions

- `decisions:mac-capture-is-a-thin-client` and
  `decisions:capture-keystrokes-have-latency-budgets` govern ownership and cost.
- `decisions:capture-expands-unique-type-prefixes`,
  `decisions:type-accelerators-claim-one-letter`, `decisions:theme-hide-is-recent-only`
  and `decisions:capture-type-expansion-types-the-lead` govern selection and editing.
- `decisions:capture-sigils-say-where-what-how`,
  `decisions:capture-reserves-clock-tags`, `decisions:capture-percent-o-tags-tasks`,
  `decisions:capture-bullets-mirror-the-task-block`,
  `decisions:notebook-routes-write-notes` and
  `decisions:record-section-bullets-select-record-h2s` preserve the other meanings.
