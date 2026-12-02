---
tier: tale
title: Unique-prefix type expansion must not drop the type lead
goal:
  In the Mac capture panel, `\f` (or `#f`) on an empty new task reaches `#fix Fix ▌`
  again, and tests prove it end to end.
size: medium
decisions:
  lead_on_expansion:
    ask:
      When an expanded type row carries a lead, should the expansion itself type the
      lead?
    choices:
      expand:
        '`\f` lands `#fix Fix ▌` in two undo groups; Backspace peels lead, then marker'
      tab_hint: '`\f` stays `#fix ▌` with a Tab hint; Return at any pace types the lead'
    default: expand
    why: The screencast expects the lead after `\f`; lead research rejected Tab-to-keep
    answer: expand
  memory_lead_record:
    ask:
      Record the new lead behavior and mark capture-expands-unique-type-prefixes
      superseded in part?
    memory:
      - decisions:capture-expands-unique-type-prefixes
      - decisions
    default: true
    corrects: Expansion is marker-only.
    answer: true
proposed_by: bbugyi200.athena.1iw
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-02 06:32:22
status: wip
---

# Plan: Unique-prefix type expansion must not drop the type lead

## Context

Bryan's vault task `~/bob/bob.md ^fix-task-type-leads` ("Fix task type leads!") embeds a
screencast. In the screencast he opens an empty Mac capture panel and types `\`. The
type menu opens, and its rows preview their leads (`FIX  Fix…`). He then types `f`. The
draft becomes `#fix ▌`, the menu closes, and the preview fails with "`#fix` needs a
task". No `Fix` lead appears. He suspects that the single-key type expansion broke type
leads.

## Diagnosis

The suspicion is **confirmed**. The cause is the expansion's own design on the Mac. It
is not a Bob bug, a config problem, or a stale binary.

1. **Bob still sends the lead.** A live
   `bob capture-complete --all-tasks --cursor 2 --format json -- '#f'` against Bryan's
   config (`capture.type_leads` sets BUILD, FIX, PLAN, READ, and WRITE) returns
   `auto_apply.index: 0`. That index names the FIX row, and the row carries
   `lead: {text: "Fix", insert_at: 5, insertion: "Fix ", cursor_after: 9}`.
   `CaptureTypeExpansionPlan.make` (`Sources/CaptureCore/CaptureTypeExpansion.swift`)
   copies that lead into the plan.
2. **The Mac applies only the marker.** `applyTypeExpansionIfEligible`
   (`Sources/BobMacCapture/CapturePanelModel.swift`) splices `plan.replacementText`. It
   then dismisses the menu, which was the only surface that showed the lead, and parks
   `plan.lead` on `TypeExpansionArm`. Only `applyTypeExpansionTab` inserts the lead. Tab
   reaches it, and so does a Return inside `TypeExpansionTiming.returnGrace` (0.35 s). A
   Return after that window submits `#fix ` and gets the "needs a task" refusal. No key
   at all leaves `#fix ▌`, which is what the screencast shows.
3. **Before the expansion shipped, the flow kept the lead.** `\ f` left the menu open
   with FIX highlighted. Tab, Return, or a click then went through
   `acceptSelectedCompletion(includeLead: true)` → `applyTaskTypeLeadReplacement`, which
   produced `#fix Fix ▌`.
4. **The behavior is specified, not an implementation slip.**
   `decisions:capture-expands-unique-type-prefixes` says "Expansion is marker-only" and
   lists "Expand-with-lead" as a rejected alternative. As a result, every configured
   lead is now "Tab to keep". The type-lead research
   (`research:202611/capture_type_lead_words`) rejected exactly that pattern: "the
   config opt-in makes that the wrong default".
5. **No test could catch it end to end.** `Scripts/generate-task-type-fixtures.sh`
   configures no `capture.type_leads`, so no `auto-apply` fixture carries a `lead`.
   `testArmedTabInsertsTheLead` hand-injects one with `setTypeExpansionLeadForTests`.
   bob-cli's lead tests never assert that `auto_apply` and `lead` appear on the same
   row.

The fix lives in **bob-mac-capture**. The Mac stays a thin client
(`decisions:mac-capture-is-a-thin-client`): Bob already proves the lead's eligibility
and bytes with `probe_lead`, against the same post-replacement draft that the expansion
produces. The Mac only chooses which key applies those bytes. bob-cli gets a contract
test, docs, and the decision record. Its wire, grammar, and JSON schema do not change,
so it needs no `!`, and Cargo.toml and CHANGELOG.md stay untouched
(`decisions:bob-cli-releases-ride-a-daily-train`).

Read `docs.md` reference memory before you edit bob-cli `docs/`. Read the Mac repo's
`AGENTS.md` before you edit Swift there. Open the Mac repo with
`sase repo open bob-mac-capture`.

## Mac change (bob-mac-capture)

> [!decision] lead_on_expansion = expand

**Apply marker plus lead.** In `applyTypeExpansionIfEligible`, when the context is
`task_type` and `plan.lead` is non-nil, follow the marker edit with the lead edit:

- The marker edit uses `closeUndoGroupAfter: true`. The lead edit is its own undo group.
- Extract the two-edit geometry from `applyTaskTypeLeadReplacement` into one shared
  helper so the menu accept and the expansion cannot drift. The geometry covers the
  `lead.insertion.hasSuffix(lead.text + " ")` check, the `insert_at` and `cursor_after`
  offsets, and the UTF-16 peel range.
- If the lead edit is declined, keep today's marker-only arm.

Expansions whose row has no lead stay byte-for-byte as they are today. That covers CHORE
and MEET, `=` and `x=` names, trailing markers, existing subjects, and route or child
cases where Bob omits `lead`. Menu acceptance stays unchanged.

**Armed state after a lead lands.** Arm `TypeLeadPeel` for the lead. Keep the
marker-only `TypeExpansionArm` parked instead of letting `disarmTypeExpansionIfStale`
drop it on the lead draft. Model this as a lead-applied flag or phase on the arm, whose
match accepts either the lead draft and caret or the marker-only draft and caret. While
the lead is untouched (draft and caret are exactly as the lead left them):

- **Backspace** removes the lead in one native edit through the existing
  `deleteTypeLeadInEditableTextView` path, leaving `#fix ▌`. The marker-only arm is then
  live again: Tab re-inserts the lead, the Return grace is spent, and a second Backspace
  peels to `#` and reopens the menu without re-expanding.
- **⌘Z** first undoes the lead group, leaving `#fix ▌` with the marker-only arm live, as
  after Backspace. A second ⌘Z restores the literal `#f` with today's one-shot
  suppression.
- **Tab** is consumed, so focus never escapes.
- **Return, Control-Return, and Command-Return** (without Shift or Option) are consumed
  at any pace and never submit. A Return held while the expansion reply is in flight
  (`holdSubmitKeyForTypeExpansion` / `resumeHeldTypeExpansionReturn`) lands the marker
  and lead, then is consumed. A slow old-reflex Return must never mint a one-word "Fix"
  task.
- **One immediate Space** is absorbed, because the lead already ends in a space. Letters
  type normally.
- Any other edit or caret move disarms both arms, as today.

Route the consumed keys through `CaptureKeyCommandRouter` the way `.typeExpansionTab` is
routed today (for example a lead-applied arm flag on `CaptureKeyRoutingContext`). Keep
`absorbTypeExpansionOvertypeIfNeeded` for the Space.

> [!decision] lead_on_expansion = tab_hint

Keep marker-only expansion. While a live `TypeExpansionArm` carries a lead:

- Show a hint naming the lead in the panel's existing status/footer line (for example
  `⇥ types “Fix”`). This is not an NSTextView ghost-text overlay. Clear the hint when
  the arm disarms.
- Return, Control-Return, and Command-Return (without Shift or Option) insert the lead
  at any pace, through `applyTypeExpansionTab`. Submitting a lead-eligible marker-only
  draft could only refuse "needs a task", so these keys lose nothing. Arms without a
  lead keep the 350 ms grace exactly as today.

Tab, Backspace, ⌘Z, and the Space rule stay as today.

**Fixtures (both branches).** Extend `Scripts/generate-task-type-fixtures.sh` with a
second scratch config pass that adds `capture.type_leads` (at least `WRITE: Write`), so
every existing fixture stays byte-identical. Generate new truthful fixtures from a
landed bob with `BOB_BIN`:

- `#w` leading, which expands to WRITE with lead `Write`;
- route-first `@sase #w`;
- `#w` above a child bullet, where the marker has no trailing space and the lead
  insertion carries its own leading space;
- a lead-less type for contrast, such as `#b` if BUILD stays lead-less in that config.

**Hosted tests (`Tests/BobMacCaptureTests/CaptureTypeExpansionHostedTests.swift`).**
Replace the `setTypeExpansionLeadForTests` injection with the real fixtures. Cover every
key path of the chosen branch:

- for `expand`: one typed key yields `#write Write ▌`; ⌘Z twice (lead, then literal);
  and Backspace twice (lead, then `#` with the menu and no re-expansion);
- Tab;
- Return inside and after the grace window, and Control- or Command-Return, with no
  writes under `expand`;
- the held in-flight Return, with `FAKE_BOB_CAPTURE_COMPLETE_DELAY_SECONDS`;
- the Space absorption, or the hint under `tab_hint`;
- the route-first and child-bullet fixtures;
- unchanged lead-less behavior.

Keep `CaptureTaskTypeLeadHostedTests` green, because it covers the menu path.

**Docs.** Update the type-lead and expansion bullets in `docs/capture-panel.md`. Update
the Return, Control-Return, Tab, and Backspace rows in `docs/keyboard.md`, plus a Space
note if needed. Update the `lead` row in `docs/protocol.md` so it names expansion as a
second consumer. Run `just docs-check`.

**Gates.**

- Run `just portable-check`, on athena if local Swift is missing.
- Run the best-effort scratch-copy typecheck on the Mac that the Mac repo's `AGENTS.md`
  describes.
- Run `Scripts/macos-ci-check` before landing.
- After pushing, watch the exact-SHA macOS run to green with `/sase_monitor`.

If the Mac is offline, say that the macOS targets are unverified.

## bob-cli change

- **Contract test.** In `tests/cli/capture/complete_task_types.rs`, add an assertion
  under `leads_fixture`. In that vocabulary `#f` is ambiguous (FIX and FIXUP), but `#w`
  is unique. Assert that the `#w` response's `auto_apply.index` names the WRITE row and
  that the row carries
  `lead: {text: "Write", insert_at: 7, insertion: "Write ", cursor_after: 13}`. Also
  assert that `#b` carries `auto_apply` with BUILD's `Build` lead. This pins the
  cross-repo contract the Mac now relies on.
- **Docs.** In `docs/capture.md`, update the "Type leads:" paragraph under "Typing tasks
  with `#<type>`" and the `auto_apply` paragraph. Say that a unique-prefix expansion
  delivers the target row's lead the way the chosen branch does: `#f` → `#fix Fix ▌`
  under `expand`, or Tab and Return under `tab_hint`. Keep the statement that shell
  completion and every write path stay lead-free.
- **Gates.** Run `just check` (fmt, lint, test) and `just docs-check`.

## Memory

> [!decision] memory_lead_record

Use `/sase_memory_write`.

- **New record.** Add a decisions-web record, `capture-type-expansion-types-the-lead`
  under `expand` or `capture-type-expansion-hints-the-lead` under `tab_hint`.
  - **Applies to:** Bob Mac Capture and bob-cli docs.
  - **Claim:** the chosen key behavior above.
  - **Why:** the screencast evidence, and the lead research's rejection of "Tab to keep"
    for opt-in leads.
  - **Rejected alternatives:** the other branch, and the marker-only status quo.
  - **Cost:** under `expand`, a Backspace when the lead is unwanted, and Return is inert
    on an untouched lead. Under `tab_hint`, one extra key on every lead.
  - **Reopens when:** Bryan wants per-type control.
  - **Evidence:** this plan, `~/bob/bob.md ^fix-task-type-leads`, and the lead research.
- **Old record.** Mark `decisions:capture-expands-unique-type-prefixes` with
  `metadata.status: superseded-in-part` and `superseded_by` naming the new record. Add a
  `[[...]]` back-link stating that its lead clause (marker-only expansion, Tab-for-lead,
  Return grace, and the rejected expand-with-lead) is retired. Make no other edit.
- **Republish.** Run `sase memory init`, then `just docs-gen` so
  `docs/develop/decisions.md` regenerates.

## Out of scope

- Changing which prefixes expand, accelerators, or the `=` / `x=` name behavior.
- Per-type lead opt-out.
- Any Bob wire or grammar change.
