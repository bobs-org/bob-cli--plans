---
tier: tale
title: Finish scoped Highlights scans and close bob-cli-vf
goal:
  Scoped scans skip xlib inventory, held saves converge across deactivation and fallback
  responses, and bob-cli-vf closes with verified integration and triaged follow-ups.
size: medium
proposed_by: bbugyi200.apollo.bob-cli-vf.land
proposed_with: codex/gpt-6-astra
bead: bob-cli-vf
status: done
---

- **PARENT:**
  [202612/highlights_cmd_s_scoped_ref_scan.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/highlights_cmd_s_scoped_ref_scan.md)
- **BEAD:**
  [bob-cli-vf](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-vf/README.md)
- **AGENTS:**
  - [bbugyi200.apollo.bob-cli-vf.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-vf.land.md)
- **COMMITS:**
  - [936179e](https://github.com/bobs-org/bob-mac-capture/commit/936179e7d174c558a577b895f348fbb08dbd401c)
    — fix(mac-capture): settle held-save retries across deactivate races

# Finish scoped scan isolation and held-save convergence, then close bob-cli-vf

One coding agent can finish these bounded Rust and Swift corrections and the landing.
This tale owns the final closeout: no land agent resumes after it. Close the epic in the
same implementation turn after verification; its close must not depend on this work's
eventual commit SHA, push, or post-push CI.

## Accepted scope and audit baseline

Read `sase bead read bob-cli-vf -r "Need landing audit and triaged follow-ups"` and
`sase artifact read plan:202612/highlights_cmd_s_scoped_ref_scan.md "Need accepted contract"`.
All three original phases are closed. The landing audit reviewed every phase note, Rust
commits `e2753506` and `95e69689`, Mac commit `5cdf1490`, the actual implementations and
tests, and non-epic commits since the epic began. It found the remaining gaps below.

The reported cross-phase compilation failure is already fixed by `f159d8e1`: both scoped
contexts use `ScanContext::build_on`. Preserve that fix. Parent candidates are lazy,
read-only and cached once per context; no-reopen, reopen/fallback, N-vs-4N and
snapshot-cache tests already exist. Preserve their guarantees and the measured full-scan
CPU reduction from 291–312 to 92–98 user seconds.

Final reviewer choices remain binding: `save_argv=drop_attended`, `unknown_path=skip`,
`selector_spelling=pdf`, `ax_read_timing=fsevents_first`, `xlib_save=full_scan`. Keep
panel scans attended, save scans `-n -w -p`, unknown paths skipped, FSEvents preferred
to one post-settle AX read, and xlib/old-bob fallback full scans without `-a`.

Governing decisions:

- `decisions:mac-capture-is-a-thin-client`: Rust owns scanning and mutation; Swift only
  schedules requests and reads Bob's receipts.
- `decisions:open-pdf-writes-are-coordinated`: preserve bounded `.forMerging`, fresh
  marker checks, holds, and the complete PDF write inside coordination.
- `decisions:references-are-ingested-at-birth`: scoped scans do not walk or drain xlib
  and do not update intake health.
- `decisions:capture-keystrokes-have-latency-budgets`: retain parent-scan scaling guards
  and keep AX work off keyDown. This tale does not change capture lanes.
- `decisions:bob-cli-releases-ride-a-daily-train` and
  `decisions:release-bumps-merge-back`: no Cargo version or changelog edits; these
  corrections preserve the additive CLI/JSON contract.

Open the linked `bob-mac-capture` and `plans` repositories with `/sase_repo` before
reading or editing them. Read each applicable AGENTS.md. Use audited artifact reads for
plan content. Do not edit memory or deploy/install the Mac app.

## 1. Make scoped evidence collection actually exclude xlib

At Rust baseline `f159d8e1`, `prepare_scoped_from_inputs_once` calls
`capture_pre_scan_evidence` and `capture_scan_evidence`. Both call
`capture_shared_inventory`, which unconditionally calls `collect_lib_membership` and
`collect_xlib_membership` (scan_plan.rs around 1924–1966). The later
`apply_scoped_membership_override` clears their results only after those walks have
already happened. The same pattern recurs in classification and subset refresh. Thus
unrelated unreadable xlib directories can fail a selected-library-PDF scan, and every
pass pays for the intake inventory the contract says it skips.

Thread `ScanScope` or an explicit membership policy down to evidence collection. For
`Pdfs`, membership must be the selected paths and xlib membership empty from the outset.
Do not call the xlib collector or the full lib/audio inventory and erase its result
afterward. Keep the full library name-only output-collision check; it must still detect
a selected output colliding with an unselected library PDF. Keep the shared Markdown and
source-store evidence and RefTaskIndex where coherence requires them. Preserve selected
PDF/companion fingerprints, removals, lock order, refresh/rebuild budget,
pending-overwrite safety, receipts and scan-finished signaling. Use the same scoped
collector in initial preparation, classify, refresh, and rebuild.

Add regressions alongside `tests/cli/highlights/scan_pdf.rs` and the existing scan_plan
test seams:

- A selected dry-run and write succeed with an unreadable xlib subtree while a full scan
  still detects the problem. Restore permissions in cleanup and skip only when the host
  can read mode-000 paths. A collector counter/test seam can additionally prove zero
  xlib enumerations independent of permission behavior.
- Force subset refresh and full rebuild with the existing pause seams. Scope must remain
  selected-only throughout; no unselected PDF bytes or companions are opened, xlib is
  neither inventoried nor moved, and intake-health bytes are unchanged.
- Extend bad-selector coverage with a seeded receipt and a hook sentinel: outside,
  missing, non-PDF and xlib selectors leave both untouched. The current test only
  asserts the error envelope, despite its name claiming before-lock/hook safety.
- Preserve full-scan golden bytes and the scope-bearing writer receipt. Cover the
  name-only output collision so narrowing evidence cannot weaken it.

## 2. Settle held-save retries across the deactivate/receipt race

At Mac baseline `5cdf1490`, `HighlightsSaveKeyMonitor.sync()` invokes
`onHighlightsInactive` only on the frontmost-to-inactive edge. The library's
`flushHeldEditorActiveScans()` drains only holds already in its set. If a save scan has
decided to hold but its response reaches `runScanPass` after that edge, the flush saw an
empty set, `rememberEditorActiveHolds` adds the hold later, and no retry is queued until
another activation/deactivation cycle. Existing tests cover only receipt-then-deactivate
ordering.

Track the activation/deactivation generation or an explicit pending inactive flush
across an in-flight save scan, and consume it when that scan's response arrives. Queue
one coalesced targeted retry for newly reported editor_active PDFs when the deactivation
still applies. Handle termination too. A later activation must prevent an unwanted retry
while reading. A retry that holds again must remain remembered; do not create an
immediate unbounded retry loop. Keep watcher and panel coalescing, and preserve the rule
that a request during a running full scan queues a follow-up. Wire state through the
monitor/model/library boundary rather than polling vault files.

Also use the response's actual scope when deciding a full scan cleared the set.
Currently `rememberEditorActiveHolds` switches only on requested origin: an old-bob
fallback returns a full response (`scope == nil`) for a nonempty targeted origin and
therefore fails to clear prior holds outside that request. Successful full responses
must clear the full set, including that fallback. Failed responses must not discard
outstanding holds. Keep optional-scope backward-compatible decoding and scoped
editor_active notice suppression.

Add deterministic, bounded fake-fetcher tests for deactivate before response, normal
receipt before deactivate, terminate before response, reactivation before response,
multiple held PDFs and coalescing, a retry that holds again, old-bob full fallback, and
a failed full response. Use controllable response gates, not timing sleeps.

## 3. Integrate and verify

Recheck drift since Rust `1ee82527` and Mac `5cdf1490` before editing shared files. The
final landing fetch included `1ee82527`, a Ref Card glossary/docs correction for the
reparent surface; it changes no scan behavior and needs no scoped-scan adaptation. The
concurrent reparent epic added `parent_reverts`, parent target metadata and Mac Change
Parent contracts (`e0af0904`, Mac `5408dc51`); the scoped commits currently retain them.
Keep that integration. Add a selected-PDF parent-revert case using the existing reparent
scan fixtures: only the selected PDF emits/executes a revert and its envelope carries
both `scope` and `parent_reverts`. Do not rewrite the residence rule or the new Mac
reparent protocol. The numbered-track fix `2d96ff35` is unrelated.

Run the meaningful regressions first, then `just check` in bob-cli. Do not run
`just check-full`; a failure unique to it is a test-infrastructure issue, not epic work.
Run docs checks only in repositories whose docs/help changed. On the Mac repo, run
`just portable-check`, best-effort scratch `bundle.sh` and `just typecheck-tests` on the
Mac per AGENTS.md, and `Scripts/macos-ci-check` before landing. Never land uncompiled
Swift or waive the macOS build gate. Use `/sase_monitor` for long commands, preserving
this tale's closeout instructions in any monitor successor.

The original Mac snapshot gate passed (run 47815973913); exact-SHA run 47815776517
attempt 1 failed the known completion-lane flake, and attempt 2 built successfully but
failed the unrelated HUD countdown assertion. The landing notes record separate triage
for both (`bob-cli-v4` and `bob-cli-vo`, failure excerpt
`file:explicit:e81a3826873d5d901389e232`). Do not change unrelated tests just to turn
this epic green; investigate new failures and retain honest evidence. After the final
push, watch the exact-SHA Mac CI through `/sase_monitor` as required; arrange that
observation after closeout, not as a dependency of the close that precedes this turn's
final commit.

If a live fixture measurement is available, record scoped wall time after narrowing
inventory. Do not claim the original two-second goal is met without a measurement: vf.2
measured 34.31 seconds. Vault-wide Markdown/index optimization, critical-section work
and other explicit performance follow-ups are outside this repair tale.

## 4. Finish this tale and close bob-cli-vf

Re-read the epic, all descendants and all notes. The preceding land agent completed
follow-up triage and recorded every disposition in the epic's landing notes; carry those
outcomes into the close note. Triage only genuinely new discoveries through
`/sase_new_task`. Do not turn the repairs here into external follow-ups.

The existing follow-up dispositions to preserve are:

- vf.1 #2: decline separate tasks for the two pre-existing advisory test warnings
  (duplicate test attribute and noop str clone); neither breaks a gate or product
  contract, and the closed mechanical-lint task bob-cli-v is not reopened for them.
- vf.2 #2: decline the stale docs word-budget report; vf.2 #5 records a successful
  docs-check after replay. Reopen only on fresh failing evidence.
- vf.3 #2: corroborated bob-cli-u9 for residual full-scan profiling/optimization and
  bob-cli-ne for persistent per-PDF reuse; no duplicate performance umbrella.
- vf.3 #3: new ready tasks bob-cli-vk (coordinated critical section), bob-cli-vl
  (full-scan utility QoS), bob-cli-vm (safe tick fingerprint settlement), and bob-cli-vn
  (skip proven no-op targeted snapshot refresh). The needs_persist audit and panel
  timeout remain profiling questions noted on u9, not standalone tasks: no cache
  ping-pong reproducer or justified replacement timeout exists yet.
- vf.3 #4: note-first deferral remains declined pending observed post-landing lag, as
  the original plan requires; it is not the receipt-ordering repair in this tale.
- vf.3 #5: corroborated existing completion-lane flake bob-cli-v4.
- vf.3 #7: filed ready flake bob-cli-vo for the HUD countdown test, with preserved
  exact-SHA log evidence. No active epic causally owns these unrelated follow-ups.

After verification, inspect the assigned bead identity. If the host created a distinct
child plan bead for this tale, normally close that completed child with evidence so that
`bob-cli-vf` has no open descendant. If this tale inherits `bob-cli-vf` itself, leave it
open until the explicit epic close below. Confirm every descendant is closed and its
linked plan ready; never close an ancestor early to bypass readiness.

Run `sase bead epic-symbols bob-cli-vf` (the preceding audit found none). Resolve every
returned exemption by wiring it, privatizing it, adding a justified non-test pragma or
deleting it, or re-key its Justfile line only to a still-open later bead that genuinely
needs it. Then run:

```sh
sase bead close bob-cli-vf --note "<all-phase verification, scope and hold-race fixes, post-start integration, gates, and every follow-up disposition>"
just symvision
```

Run `just symvision` if the recipe exists. If close rejects symbol entries, clean them
up and close normally again. If it names unfinished descendants, finish or reopen that
work; never use `--force` to advance a successful landing. A deliberately
canceled/superseded branch alone may use `--force --reason ... --resolution ...`.

Set `status: done` in the original epic plan's frontmatter at
`plan:202612/highlights_cmd_s_scoped_ref_scan.md` (repo-relative path
`202612/highlights_cmd_s_scoped_ref_scan.md` in the opened plans repo), after its close.
Mark this tale's linked plan done through the normal completion flow too.

Finally run `sase bead read bob-cli-vf -r "Need the parent link"`. The audited epic has
no parent, so finish normally. If that link has changed, stop and record the unexpected
parent relationship rather than guessing an ancestor's readiness. Finish through
`/sase_final` with commit decisions for every changed repository. The epic's normal
close and original-plan status update happen before that final declaration.
