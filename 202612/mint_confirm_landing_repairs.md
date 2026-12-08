---
tier: tale
size: medium
title: Finish mint confirmation and land bob-cli-vu
goal:
  Preserve every confirmed task ID, refuse stale gestures before any write, verify real
  interactions, and close bob-cli-vu.
proposed_by: bbugyi200.athena.bob-cli-vu.land
proposed_with: codex/gpt-6-astra
bead: bob-cli-vu
status: done
---

- **PARENT:**
  [202612/prompt_before_minting_task_ids.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/prompt_before_minting_task_ids.md)
- **BEAD:**
  [bob-cli-vu](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-vu/README.md)
- **AGENTS:**
  - [bbugyi200.athena.bob-cli-vu.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-vu.land.md)
- **COMMITS:**
  - [461e8c1](https://github.com/bobs-org/bob-plugins/commit/461e8c1e95430e34b5e2e8ab4519c0bc446771fd)
    — fix(navigation): revalidate mint-confirm writes

# Finish mint confirmation and land bob-cli-vu

Repair only the remaining work in epic **bob-cli-vu**. Its three phases are closed, but
the landing audit reproduced two correctness defects and found missing acceptance
evidence. One coder can repair this bounded confirmation seam and finish the landing in
the same turn. This tale has no land agent; **its final step closes bob-cli-vu and marks
the original plan done**. Do not wait for this work's own commit, SHA, push, or CI
result before closeout.

## Context and constraints

- Read `sase bead read bob-cli-vu -r "Need the landing audit and follow-up outcomes"`
  and its three children. Read the original plan through
  `sase artifact read plan:202612/prompt_before_minting_task_ids.md "Need the approved mint-confirm contract"`.
- Open `bob-plugins` and `plans` with `/sase_repo`; use the paths it returns and read
  bob-plugins `AGENTS.md`. Edit source fragments, regenerate `main.js` with
  `npm run build`, and keep hand-edited fragments at or below 1000 lines.
- Final reviewer decision remains **batch_accept = each**: one prompt per task; no
  Shift+Enter accept-all branch. Target ID prompts come before mirror ID prompts.
- Governing decisions: `decisions:task-deps-are-depends-on-links` keeps Depends-On
  authoritative and reconcile silent; `decisions:task-block-anatomy` keeps managed lines
  and task structure intact; `decisions:q-and-ctrl-bracket-mirror-esc` requires
  close-key parity, with q typing in text controls.
- No memory changes, CLI/JSON contract changes, Cargo version edits, or changelog edits.
  Capture and cycler naming extensions are separate tasks, below.
- Do not replace the staged callback with Copy card's `api.blockIdNaming.nameLine`: that
  API immediately writes an ID and would violate cancellation and undo grouping.

## Evidence already collected

Audited plugin commits `cac0be20` (seam), `b8ead910` (dependency UI), `cd663b5b`
(relation UI), plus CLI docs commits `aab29d2a` and `6d80ef6a`. All child notes were
reviewed. The current 142 focused mint-confirm and Copy card model/view tests pass;
`npm run build:check` passes. These passing tests do not cover the following defects.

1. **Confirmed IDs get lost when relation sources shift.** In
   `594-plugin-relation-edit.js`, requests are keyed by original `path\0line`, but the
   write loop looks up `sourceOverrides` using the relocated `sourceLine` after earlier
   sources add LINKS/mirror rows. For three lines First source / Second source / Target
   `^target`, choose `chosen-1` and `chosen-2`: the writer returns success but stores
   `^chosen-1` and silently minted `^second-source`. The existing counted test checks
   link count, not the chosen IDs. Audited runnable reproduction:
   `file:explicit:3376c692993a264dbaeeb745`.
2. **Confirmation reuses stale snapshots and can partially write on refusal.**
   `083a-mint-confirm-seam.js` re-plans the old `ctx.content`/`ctx.files`; Blocks and
   relation checks likewise reuse pre-prompt snapshots. With Source.md containing an
   ID-less source and Target.md containing `- [ ] #task Target ^target`, change the
   source editor while the callback is awaiting. `applyDependencyEdit` returns
   `stale-editor`, but Target.md has already gained `[id:: Target__target]`. Audited
   runnable reproduction: `file:explicit:3b020387628076d7a6769b8d`. Read artifacts with
   `sase artifact read`; run their extracted scripts from the opened bob-plugins
   checkout or set `BOB_PLUGINS_DIR` to that checkout.
3. **Acceptance is incomplete.** `scripts/obsidian-mint-confirm-e2e.cjs` directly
   invokes picker methods and `confirmBlockId`, only asserts a nonempty suggestion, and
   covers dependency gestures only. Phase vu.3 note 6 explicitly reports an older Mac
   bundle and no live Ctrl+Shift+L exercise. Athena file hashes alone are not proof of
   the loaded plugin or the live gesture.

Integration was checked against all non-epic changes since the first epic commit: plugin
`7cb8d5b3` fixes empty Copy card titles and `632c54e9` adds naming to Copy card; startup
commit `45e1ac8c` was also reviewed. They coexist with the deliberately separate staged
seam. Fetched CLI master had no additional non-epic commits. Refresh this comparison
before closeout and integrate any new relevant drift.

## Implementation

1. **Keep confirmation identities stable through planning.** Carry an original request
   identity separately from a relocated write position. Apply every accepted override to
   its intended task even after earlier edits insert/remove lines. Audit relation,
   Blocks, counted-local, counted-vault, marked, and tie composition paths (`083a`,
   `084`, `087`, `270`, `420`, `430`, `580`, `592`, `594`, `596/596a`). Requests shown
   to users must name the task's real pre-write note/line. Verify that each confirmed ID
   was consumed once, no confirmed task disappeared, and no new mint slipped in; refuse
   changed scope instead of silently falling back. Preserve byte-identical no-callback
   behavior. Distinguish null cancellation from a Map with missing/extra keys; malformed
   confirmation maps are stale/refused results.

2. **Revalidate after the last prompt, before the first write.** Read affected live
   editor/vault contents and relevant configuration again, re-run existing task,
   eligibility, target-preparation, cycle and closure guards, and validate each chosen
   ID against its own current note and the gesture's reservations. Rebuild from these
   reads with the confirmed overrides. If sources, needed mint set, IDs, targets or
   eligibility changed incompatibly, return `changed — reopen` with no gesture writes
   anywhere. A changed input must be noticed before cross-note target preparation,
   source preparation, stamps, lane changes, consumption or routing. Keep the existing
   preimage guards at the final write boundary as well. Use a bounded restart/replan
   seam, not recursive re-prompting or a second write stage. Audit direct local/count
   and picker-bypass commits as well as the three main writers; the fix must not merely
   move the stale-editor check in one caller.

3. **Add regressions that fail on the audited tree.** Extend the existing suites:
   - Two and three same-note relation sources with distinct custom IDs, including a
     target above sources; verify all task IDs and mirror destinations, one undo group,
     and cancellation after accepting an earlier queued ID with zero writes.
   - Equivalent multi-dependent Blocks/count batches; target and mirror prompt
     reservations must prevent collisions without losing chosen IDs as lines shift.
   - While confirmation is pending, change a source, add a conflicting block ID,
     remove/add a required mint, change a target, or disable mirrors. Assert either a
     valid fresh plan honoring the unchanged confirmation scope or a stale refusal with
     every gesture-owned note unchanged. In particular reproduce the cross-note `[id::]`
     partial preparation above. Exercise dependency, Blocks and relation writers, not
     just the pure helpers.
   - Preserve callback-free fixtures, existing-ID/no-mint cases, kill switches,
     target-before-mirror order, Esc/Ctrl+[/q-outside-input and modal-close behavior,
     and exactly-once resolution. Cover dispatch through marked/count, Task Card,
     plain-tie and merge/move relation branches that can mint; existing target-name
     branches must not silently gain another source mint.

4. **Finish real acceptance and deployment.** Extend the existing isolated Obsidian
   runner to exercise the actual registered Ctrl+Shift+B and Ctrl+Shift+L gestures, row
   selection, Enter and Escape through keyboard dispatch. Setup/inspection can use CDP,
   but do not bypass the interaction under test with direct commit methods. Assert the
   exact `add-support-new` suggestion for the original dependency case, selected input
   text, custom ID replacement, all edge/mirror bytes, a single undo restoring the note,
   and cancellation restoring byte-identical notes. Add a multi-source relation case
   with custom IDs. Capture and inspect screenshots. Run on an available real Obsidian
   Electron host; offline self-test is not a pass. After code changes, run
   `bob plugins sync` from the opened repo and follow its protected-deploy
   reconciliation instructions without `-F`. Confirm the loaded live-vault bundle is
   current and verify both live gestures using a controlled temporary fixture; clean up
   the fixture. Do not send blind keys into Bryan's active note. If observable live
   control is unavailable, use the supported SASE gate/question workflow for the
   narrowly required user-assisted check and keep the epic open until that evidence
   exists.

## Verification and triage already settled

Run `npm ci`, `npm run build:check`, relevant regression suites and `npm test` in
bob-plugins. Run `npm run docs:check` with `BOB_CLI_DIR` set to the current bob-cli
checkout so it does not clone an unrelated repository. Run **`just check`** for file
changes; never `just check-full`. Use `/sase_monitor` for long verification commands and
carry a concrete continuation through final closeout. Do not describe a known unrelated
failure as a passing gate; record its existing owner and confirm there are no new
failures caused by these repairs.

The lander completed all PROPOSED FOLLOW-UP triage, recorded on bob-cli-vu:

- vu.2 #1 empty-bullet Copy card failure: declined as resolved by `7cb8d5b3`; current
  model suite passes. vu.3 #3 naming API test failure: declined as not reproducible;
  current view suite passes.
- vu.2 #2 live deploy deferral: retained as epic rollout work, covered above.
- vu.3 #1 successor/keep-moving: **bob-cli-vv**, ready large feature task. vu.3 #2
  capture `&` / Mac naming consent: **bob-cli-vw**, ready large feature task. Both are
  explicit original-plan exclusions; do not implement them in this tale.
- vu.3 #4 docs budget: **bob-cli-rs** corroborated (+1 with captured log), and
  `DISCOVERED ISSUE` added to active **bob-cli-vt**, whose repair tale already owns the
  cap crossing. Current failure is navigation 6026/6000; API page warns at 8166/8000.
  Preserve that ownership and incorporate landed fixes; no duplicate task.

## Final step: close bob-cli-vu in this implementation turn

Once the repairs and required acceptance are complete, re-read bob-cli-vu, all
children/notes, and the original linked plan; confirm all descendants are closed and no
newly landed work conflicts. Record verification, exact test outcomes, live evidence,
intervening integration, and **every triage outcome above** in the close note.

1. Run `sase bead epic-symbols bob-cli-vu`. Resolve every listed exemption by wiring,
   privatizing, adding a justified non-test pragma, or deleting it under the Symvision
   policy. Re-key only to a still-open later bead that actually needs it. The audit
   found none; check again. Do not leave cleanup for another agent.
2. Close normally with
   `sase bead close bob-cli-vu --note "<the verified repair, acceptance, integration, and follow-up outcomes>"`.
   If symbols or unfinished phases reject the close, finish/reopen the required work and
   retry. Never force merely to succeed or advance a successful nested landing.
   Canceled/superseded work needs a deliberate reason and the corresponding non-done
   resolution.
3. Run `just symvision` if available; currently bob-cli has no such recipe. If it exists
   at execution time, its whitelist check must pass after closing.
4. Set `status: done` in the original epic plan's frontmatter, at
   `202612/prompt_before_minting_task_ids.md` under the plans checkout returned by
   `/sase_repo` (artifact `plan:202612/prompt_before_minting_task_ids.md`).
5. Run `sase bead read bob-cli-vu -r "Need the parent link"`. The landing audit
   confirmed `parent_id: null` and no ancestors, so no parent close is expected. If that
   link changed, follow the root landing instruction: close only a verified parent
   phase, or fully re-audit plan ancestors before normal closure; stop and record an
   incomplete or ambiguous ancestor.

Finish through `/sase_final`, declaring commits for every edited repository. The host
commits after the turn; absence of this work's final SHA does not postpone the epic
close or plan-status update.
