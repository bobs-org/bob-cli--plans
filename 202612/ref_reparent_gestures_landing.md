---
tier: tale
title: Finish safe reference reparent gestures and land bob-cli-vg.6.1
goal:
  Reference reparent gestures preserve edits and settle safely, pass real Obsidian
  acceptance, and close bob-cli-vg.6.1 and parent phase bob-cli-vg.6.
size: medium
proposed_by: bbugyi200.apollo.bob-cli-vg.6.1.land
proposed_with: codex/gpt-6-astra
bead: bob-cli-vg.6.1
status: done
---

- **PARENT:**
  [202612/ref_reparent_obsidian_gestures.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ref_reparent_obsidian_gestures.md)
- **BEAD:**
  [bob-cli-vg.6.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-vg/bob-cli-vg.6.1.md)
- **AGENTS:**
  - [bbugyi200.apollo.bob-cli-vg.6.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-vg.6.1.land.md)
- **COMMITS:**
  - [e1cd8c2](https://github.com/bobs-org/bob-plugins/commit/e1cd8c297ae61a2f693f70ff4e687692804f8a53)
    — feat(ref): finish safe reparent gesture guards and acceptance harness

# Finish safe reference reparent gestures and land bob-cli-vg.6.1

## Ownership and scope

Implement the remaining work from the landing audit of epic **bob-cli-vg.6.1**,
`plan:202612/ref_reparent_obsidian_gestures.md`. This is one bounded repair and
acceptance pass over the existing controllers, not a replacement reparent feature. The
service, shared picker, routing, and YAML offer already exist. One coding agent can fix
their identified lifecycle/write guards and extend the existing acceptance harness
directly; use this medium tale without another planning round.

**The tale coder finishes the landing itself.** After verification, close
`bob-cli-vg.6.1`, mark its linked plan done, then close its parent **phase
bob-cli-vg.6** normally. Leave containing epic **bob-cli-vg** to its waiting land agent.
No step depends on this tale's own commit SHA, push, or CI result: close in the same
turn as the final code, then declare all changed repositories through `/sase_final`.
Never use force to advance this successful nested landing.

Read the epic's LAND AUDIT, POST-START INTEGRATION, and FOLLOW-UP TRIAGE notes with
`sase bead read bob-cli-vg.6.1 -r "Need landing findings and dispositions"`. Read the
original plan through `sase artifact read`; open bob-plugins through `/sase_repo` and
follow its AGENTS.md. Source fragments own generated main.js; keep hand-edited fragments
at most 1000 lines and regenerate bundles.

Inherited reviewer decisions remain final: `archive_transplant=yes`,
`stamp_freshness=yes`, `batch_form=yes`, `memory_glossary_fixes=yes`, and
`memory_reparent_record=yes`. The child epic's authorized Ref Card glossary correction
is already in bob-cli **1ee82527**; no further memory change is planned. Keep
single-reference online `ref reparent <note> <route> -f json` with `-d` for preview. The
CLI remains the writer of residence, freshness, task identity and follow-ups. Mutate
only scratch vaults except for the explicitly required `bob plugins sync` deployment. No
live-vault acceptance or PDF mutation.

Governing decisions, read before implementation:

- `decisions:reference-renames-keep-identity` and
  `decisions:reference-ids-follow-file-stems`: preserve reference path/id, reading-task
  block ID, annotations and lineage during reparent.
- `decisions:task-move-never-advances-the-walk`: ordinary task moves retain the existing
  JS writer, destination focus and walk parking.
- `decisions:unblocked-tasks-are-offered`: the inherited explicit-offer pattern; YAML
  Done and previews do not imply consent to move.
- `decisions:q-and-ctrl-bracket-mirror-esc`: one current-layer dismissal handler reached
  by Esc, q and Ctrl+[ through the Obsidian scope, with q typing in panel text controls.
- `decisions:ready-is-freshness-gated`: accept bob's stamp, never duplicate it in JS.
- `decisions:open-pdf-writes-are-coordinated`: no PDF writes in this plugin feature.
- `decisions:bob-cli-releases-ride-a-daily-train`: no Cargo version or changelog edits.

## Evidence and integration baseline

The lander read every note on .1, .2 and .3, their source and commits: **2138f159**
service, **630aa882** picker/routing, **6c104d40** YAML offer in bob-plugins;
**1ee82527** glossary/generated docs in bob-cli. Both repositories were clean and equal
to fetched origin/master at audit completion.

Post-start changes were inspected from epic creation, 2026-12-07T08:40:43Z: bob-cli
**e2753506** adds scoped scans and preserves `parent_reverts` beside `scope`;
**95e69689** adds lazy read-only parent candidates per ScanContext without changing the
reparent/capture-targets contracts; **f159d8e1** repairs the two scoped ScanContext
constructors. Plugins **2e957a1d** fixes Gaps ghost-row fixture seeding and does not
touch reparent routing. There was no pending PR/base merge. Recheck any newly landed
drift before final close; preserve these integrations.

After `npm ci`, the four new reparent test files plus
`scripts/test-ledger-tools-property-editor-write-safety.cjs` passed **84/85**; only the
known rename/dead Done assertion (`1 !== 0`, line 648) failed. Passing reparent tests do
not prove the guards below: existing fixtures artificially initialize lifecycle state
and use simplified reports/stubbed results. The lander ran probes using each existing
test file's harness definitions before its first `test(...)`, loading the real generated
plugin. Their results are recorded below. No fresh full suite or `just check` was
claimed during the audit.

## 1. Complete the controllers' write and lifecycle guards

Start with behavioral regressions against the current generated code, then repair the
smallest shared seams. Preserve the service decoder and its nonzero-exit partial-success
semantics.

### Shared picker and affected buffers

In `plugins/bob-ledger-tools/src/174e-plugin-ref-reparent-picker.js`:

- `refReparentPickerSaveViews` currently saves divergent copies of one note sequentially
  and reports success. A probe with two different editor texts on the same path returned
  `{ok:true,saved:2}`. Detect conflicting copies before any save; refuse with useful
  feedback. Verify saves and fail closed when a relevant view cannot be saved. Reuse
  established excursion save/conflict helpers where suitable.
- `refReparentPickerRelatedPaths` reads nonexistent envelope-level `repaired_files`. The
  real schema stores it per reference. Live task destination `task.to` is a route, while
  archived endpoints can be full Markdown paths; normalize to actual vault paths using
  the real report. A preview with repaired source, destination and daily files yielded
  only `[ref/papers/attention.md, reading, sase_blog]`. Include every affected path from
  the landed preview, not just the reference. Read
  `src/native/highlights_ref/reparent/report.rs` and `plan.rs` in bob-cli; use actual
  CLI preview fixtures to avoid encoding a guessed wire shape.
- Revalidate the note identity, current parent, selected route, picker generation,
  capability/bob path, and preview after awaited saves, immediately before applying.
  Currently parent validation precedes the save await. A changed source or selection
  must require a new preview rather than authorizing the old choice.
- Closing during an already-started apply cannot cancel the CLI. Process its result and
  refresh affected data even when the modal closed, without reopening a stale modal or
  stealing focus. A deferred-apply probe followed by `cancelPicker()` recorded **one
  apply and zero refreshes**. Keep uncertainty distinct from success; never offer a
  silent retry or local restore after an applied/unknown result.

### YAML offer and excursion recovery

Repair `174g-plugin-ref-yaml-reparent-offer.js`, its span helper
`174f-plugin-ref-yaml-parent-span.js`, and the `298m`/`242e` excursion integration:

- Initialize lifecycle state in production, with consistent generation checks.
  `refYamlOfferSeq` is assigned only during teardown. `propertyEditorYamlOfferAfterDone`
  defaults an absent value to zero, then `refYamlPresentOffer` compares undefined with
  zero and returns stale. Removing the fixture's artificial `plugin.refYamlOfferSeq = 0`
  produced `stale-excursion` and **no modal** on first Done. Test first use through real
  setup and the actual Done entrypoint.
- One offer session must have mutually exclusive apply and put-back operations.
  `queuePutBack` currently runs while `session.committing`; a deferred apply plus
  dismissal restored the old span and settled the offer as put-back before the move
  result arrived. All dismissal paths, including Modal.close/backdrop/native Esc, must
  honor the mutation state. Never restore after an applied or uncertain result.
- Before Enter starts a mutation or dismissal writes a span, verify the current leaf,
  excursion record, generation, note identity and changed parent preimage. Apply
  currently checks only file existence: changing the parent after offering still invokes
  the CLI. Use the common affected-buffer protection for preview/apply; YAML Done's
  reference-only save does not protect source/destination task notes. Revalidate after
  every relevant await, including navigation, a replacement excursion and unload.
  Dispose stale callbacks without writing or reopening.
- Honor the offer outcome in `propertyEditorYamlDoneAttempt`. It currently checks only
  `offered.handled`, then clears the excursion even when `ok:false` indicates a conflict
  or failed put-back. Keep the exact original span and retry/repair path on failure;
  show the reason. Suppress the generic derived-parent warning only when this flow
  actually accounts for the parent; preserve warnings for other fields.
- Keep put-back an atomic, guarded parent-span edit, not an unguarded whole-note
  overwrite after an async read. Preserve unrelated edits and exact quoting, comments,
  CRLF and absent/list baselines. Reject ambiguous/malformed keys and unsupported source
  shapes without losing recovery state. Include malformed quote, duplicate key, removed
  frontmatter, concurrent body/parent edits and failed-save cases. Use a vault
  preimage-checked writer and verify the saved result.

### Routing and keys

In navigation `641b-plugin-ref-reparent-dispatch.js` and `682-plugin-parent-change.js`:

- Once an exact library reference is detected, missing/incompatible ledger APIs,
  unavailable capability, or failed opener must consume the gesture with guidance; they
  must never fall through to the generic local parent writer. The probe with no ledger
  API currently records `genericOpened=1`, and one test expressly pins that incorrect
  fallback. Correct the test and cover unavailable/version-skew/error branches; ordinary
  non-reference parent editing remains unchanged.
- Managed-embed dispatch must verify a resolvable reading-task relationship, not just a
  Markdown target file. The detector accepts an intro embed to
  `memory.md#^arbitrary-non-task` when that file exists. Reuse available task/ref facts,
  failing closed on stale/unresolved evidence. Test unrelated and missing block IDs as
  well as managed versus arbitrary body embeds. Preserve real-task, counted-task,
  Pomodoro and requirement dispatch behavior.
- Both new modals currently rely on DOM keydown listeners. Route Esc/q/Ctrl+[ through
  the Obsidian modal scope and one current-layer handler, including focus outside the
  panel. Preserve q text input, prevent duplicate handling from event bubbling, and
  restore invoking focus appropriately. Verify the Lives under transition does not leave
  focus in the closed Property Editor.

## 2. Add and run real Obsidian acceptance

This is required epic work, not an external follow-up. Extend the existing Ref Card
acceptance runner or add a sibling `scripts/obsidian-ref-reparent-acceptance-e2e.cjs`
with reusable flows alongside `obsidian-ref-card-acceptance-e2e-flows.cjs`. Reuse its
isolated profile/vault, CDP and subprocess logging infrastructure. Use a current
workspace-built bob, real plugin lifecycle, a scratch Git vault and local bare remote so
normal online reparent succeeds without accessing Bryan's vault. Do not stub the
successful mutation or seed internal controller state to bypass setup.

Drive actual hotkeys and rendered controls; assert final disk bytes and editor state,
not only the returned controller object:

1. Ctrl+Shift+- moves a reference/task/embed/parent together, preserves identity,
   annotations and unrelated edits, and reports the real consequence.
2. Managed-embed Ctrl+Shift+M keeps the reference pane/cursor; arbitrary embeds do not
   take that route. Ordinary task Ctrl+Shift+M still uses the JS mover and parks the
   walk, without invoking `ref reparent`.
3. Lives under opens the same picker for task-owned and frontmatter-owned refs, shows
   disabled current residence, eligible choices and preview consequence; Reading and
   File name keep their existing routes. Inspect its visible layout.
4. First-ever Source/Done opens the YAML offer without hand-seeded state. Enter moves;
   separate Esc/q/Ctrl+[ runs restore only the exact old parent while an unrelated edit
   survives. Exercise focused controls and focus outside the modal.
5. Old-binary/absent-capability and missing ledger API show guidance and never write
   through generic props/parent routes. A logging wrapper may selectively remove the
   capability for fallback testing; successful mutation cases must use real bob.
6. Cover delayed apply/dismissal and stale/save-conflict cases deterministically in unit
   tests, with at least one real delayed-response lifecycle smoke. Assert no stale card
   reopening and refresh after apply/sync failure/uncertainty.

Wire meaningful harness self-tests into normal tests. Record executable invocation,
source versions, structured verdict and any reviewed screenshots. For a new runner, the
documented Linux invocation should be runnable from bob-plugins with `BOB_BIN` pointing
at the freshly built bob and `BOB_CLI_DIR` at its opened checkout:
`xvfb-run -a node --experimental-websocket scripts/obsidian-ref-reparent-acceptance-e2e.cjs --out <evidence-dir> --report <report.json>`.
Preserve console.error and exception gates. Use audited SASE artifact creation for
durable acceptance evidence; do not claim unexecuted acceptance passes.

## 3. Verify, document and deploy the finished work

Run `npm ci`, regenerate with `npm run build`, run the behavioral regressions and the
existing service/picker/YAML/dispatch/capability/entrypoint/album-excursion tests, then
the integrated `npm test`, `npm run validate`, and `npm run docs:check`. Keep mounted
plugin documentation owned by bob-plugins. Update only instructions made inaccurate and
document the runnable acceptance command, after reading `docs.md` memory. In bob-cli run
`just docs-gen`, `just docs-check`, and **`just check`**. Do not run `just check-full`.
A `just check` pass with a separate full-gate failure is test-infrastructure work, not
missing epic implementation.

The known failures below may remain only with unchanged-base evidence, exact attribution
and no new failure concealed. Do not weaken tests or raise CPU budgets to land this
feature. Use `/sase_monitor` for long-running commands; its successor must continue this
exact tale through closeout, without waiting for this tale's own commit. Deploy final
generated builds with `bob plugins sync --repo <opened-bob-plugins-path> --no-pull`
selecting changed plugin IDs. Follow the repository's protected-deploy runbook; never
force another checkout's unlanded deployment.

Follow-up triage is already complete; carry every disposition into the close note:

- .1 note #1 and .3 note #2: one pre-existing rename/dead Done defect, **+1 added to
  bob-cli-vh** with the fresh focused log; no new task.
- .1 note #2 and .3 note #3: one pre-existing editor CPU budget issue, **+1 added to
  bob-cli-um** with relayed phase measurements and a DISCOVERED ISSUE note on active
  owner **bob-cli-s9.19.7** (phase .5); no new task.
- .2 note #1: compile error from scoped ScanContext literals already fixed in
  **f159d8e1**; corroborating resolution recorded on **bob-cli-vf**, separate task
  declined. Final compile/docs gates must confirm the current tree.
- .2 note #2 and .3 note #1: required real-Obsidian acceptance retained in this tale;
  external tasks declined because this is unfinished epic work.

## 4. Finish this epic and its parent phase in the same turn

After the corrections, acceptance, integration recheck, verification and deployment:

1. Re-read `bob-cli-vg.6.1`, every child and its notes, and its linked plan through the
   audited commands. Confirm all original acceptance obligations and these findings are
   addressed. Recheck descendants and plan readiness. If this tale is linked as a
   descendant, finish and normally close the verified tale bead before closing its
   ancestor; do not wait for its finalizer/commit to make that possible.
2. Run `sase bead epic-symbols bob-cli-vg.6.1`. Resolve each exemption by wiring,
   privatizing, adding a justified non-test pragma or deleting it, or re-key only to a
   still-open later owner that actually needs it. At audit time there were none.
3. Run
   `sase bead close bob-cli-vg.6.1 --note "<verified source and integration, repaired guard failures, actual gate and acceptance results, deployment evidence, and all follow-up dispositions above>"`.
   Do not force. If symbols or unfinished descendants reject close, finish them and
   retry normally. Canceled/superseded work needs a deliberate documented outcome, never
   force for successful landing.
4. Run `just symvision` if the recipe is available; currently `just --summary` has none,
   so record unavailability if unchanged. Through `/sase_repo`, open the plans repo for
   mutation and set **`status: done`** in the frontmatter of the exact PLAN file for
   `plan:202612/ref_reparent_obsidian_gestures.md` (the read currently resolves to
   `sase/repos/plans/202612/ref_reparent_obsidian_gestures.md`). Use the audited
   artifact interface for reading sidecar contents.
5. Read `sase bead read bob-cli-vg.6.1 -r "Need the parent link"` and
   `sase bead read bob-cli-vg.6 -r "Verify child completion fulfills parent phase"`. Its
   parent is **phase bob-cli-vg.6**, whose whole scope is these reference-side gestures.
   Verify that scope and notes against the completed child. Run
   `sase bead epic-symbols bob-cli-vg.6` and resolve/re-key any entries (none at audit),
   then close only that phase with
   `sase bead close bob-cli-vg.6 --note "<verified child completion, three entry points, guarded YAML offer, compatibility, acceptance and deployment>"`.
   Leave **bob-cli-vg** and its plan status to its already-waiting land agent. If the
   parent phase is incomplete or ambiguous, record its precise blocker and stop ancestor
   closure; report it honestly.
6. Finish through `/sase_final` with commit declarations for every repository changed,
   including the plans sidecar. Do not manually invoke git commit, and do not defer
   these closes for this turn's future SHA, push or CI.
