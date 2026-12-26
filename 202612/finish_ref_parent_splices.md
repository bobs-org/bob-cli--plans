---
tier: tale
title: Finish reference parent selection for pasted URL lists
goal:
  Bob accepts each File under edit and the final batch, hides inboxes on bare reference
  queries, and closes bob-cli-w6 after verification.
size: medium
proposed_by: bbugyi200.apollo.bob-cli-w6.land
proposed_with: codex/gpt-6.3-astra
bead: bob-cli-w6
create_time: 2026-12-26 10:41:56
status: wip
---

- **PARENT:**
  [202612/require_ref_capture_parent_1.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/require_ref_capture_parent_1.md)
- **BEAD:**
  [bob-cli-w6](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-w6/README.md)

# Make File under choices work on pasted URL lists and finish bob-cli-w6

One coder can finish this remaining work in bob-cli and the linked `bob-mac-capture`
repository. This tale owns the landing. Read
`sase bead read bob-cli-w6 -r "Need the renewed landing audit and decisions"`, its three
closed phases, and the approved plans via `sase artifact read` for
`plan:202612/require_ref_capture_parent_1.md` and
`plan:202612/ref_parent_landing_repairs.md`. Use `/sase_repo` for the Mac repo and read
its AGENTS.md. Keep the settled choices. The refusal applies everywhere, typed inbox
routes are legal, Return opens a filterable card, its first eligible target starts
selected, and there are no memory edits.

## Make Bob accept the draft its own insertion offsets produce

At bob-cli `04fbdb1f7`, create temporary `sase.md` and `books.md` area notes. Run
`bob capture -b "$vault" -d -f json` on this exact two-line draft.

```text
https://example.com/1
https://example.com/2
```

The write-free exit 2 reports `ref_parent_required` at UTF-8 offsets 21 and 43. Insert
` @sase` at 21. Bob now treats line 2 as an invalid child. Applying both choices in
descending order fails too. With a blank line between URLs it works. The Mac sends
precisely those edits. The Rust list test uses a global route to recover, and the Swift
test constructs a second picker without asking Bob.

1. Add failing round-trip cases to `tests/cli/capture/ref.rs`. Drive the actual JSON
   offsets. Choosing `sase` first must leave just item 2 at byte 49, and a second pick
   of ` @books` must yield two queued refs under the respective explicit parents.
   Applying one route to both original offsets in descending order must also work. Cover
   CRLF, a multibyte task separated from a URL block by a blank line, an excluded URL
   that stays a task, and `URL %l`. Check that the still-refusing batch writes neither a
   job nor any vault edits, including on real submit. Use isolated fixtures and a
   controlled worker.
2. Fix the shared Rust URL-list split at
   `src/native/capture_language/draft.rs::push_capture_item_elements`.
   `url_routing/intent.rs::is_url_list_line` accepts only a bare URL or `URL %l`. Allow
   a row with one ordinary leading or trailing parent where the existing reference
   grammar accepts it. Reuse the plain-route and URL classifiers from
   `capture_language/item.rs` and `url_routing`. Keep original physical lines and
   offsets. Keep the general URL helper strict where `sase_expand.rs` relies on it.
   Preserve column-zero, all-rows-required splitting and rejection of extra prose,
   malformed or doubled routes and attached selectors. No splitting on a bare
   interactive placeholder. Keep global routing, forced routes, list headers and note
   pulls, notebook, record and section ownership, duplicates, library hits, parent
   aliases, `-R`, Keep and parentless legacy workers intact.
3. Keep editor and execution in agreement. The original plan expected no parse changes,
   but the exact spliced list was already an error in `capture-parse`. Limit any changed
   parsing to these previously invalid routed lists. Preserve existing valid parse
   output, schema 1 and default parent reporting. Add range, source and negative tests
   in `capture_language/tests/ref_grammar.rs`. Do not roll back the live grammar (63 at
   audit). Treat this as repair of the existing splice contract. Follow
   `decisions:capture-sigils-say-where-what-how`,
   `decisions:notebook-routes-write-notes`,
   `decisions:capture-bullets-mirror-the-task-block` and
   `decisions:task-owned-sase-blocks`. Leave reference ingestion and residence alone per
   `decisions:references-are-ingested-at-birth`, `decisions:servers-queue-note-writes`
   and `decisions:reference-parent-is-projected-eagerly`.

## Apply reference filtering consistently

At the same revision, `capture-complete` hides inboxes for `URL @`, but `URL %l @` and
`%l URL @` list them. The incomplete parse can supply only an interactive placeholder
and a listen directive. In `src/native/capture_complete/directives.rs`, make the shared
reference predicate handle the existing listen forms with the same routing policy and
item bounds as the reference claim. Keep normal tasks, excluded hosts, extra prose,
typed `@mac` and aliases unchanged. In `shell.rs`, replace the unconditional false in
the route branch for a genuinely empty unscoped query. Reproduce with
`bob __complete zsh --protocol 1 -- bob capture -b "$vault" https://example.com/1 @`.
Respect routing-off and task-only flags, including `-R`, in the caller
`src/native/completion/capture_text.rs`. Preserve shell matching for typed queries. Test
both paths with direct inbox children and ordinary area rows.

Keep explicitly selected home scopes and their full uniqueness domains per
`decisions:route-scopes-cover-task-homes` and
`decisions:route-scopes-expand-unique-word-boundary-matches`. Preserve record
continuations. After reading `docs.md` via `/sase_memory_read`, document the routed
URL-list example and working per-line choices in `docs/capture.md`. Keep the current
JSON reference split and existing word budgets.

## Verify the actual Mac picker path

At Mac `f2ee9c51`, the held-preview tests are in place. The missing panel coverage and
unsafe memory write are bounded to File under.

- In `Sources/BobMacCapture/CapturePanelModel.swift`, `rememberRefParent` treats a cache
  miss as evidence the route is safe. Store only a proven eligible parent from the
  current vault's target snapshot. Skip a missing row, an unavailable snapshot, an inbox
  parent or a default result without overwriting a good remembered choice. Reuse
  `CaptureRefFileUnder` helpers. Keep the older Bob fallback and first-row choice. Test
  missing and stale cache, area-typed inboxes, and a successful non-inbox choice.
- Honor `decisions:mac-capture-is-a-thin-client`. Bob owns the syntax and offsets. Never
  split URL lists in Swift or add a global route to a mixed draft. Make sure offsets
  cannot be applied to different bytes, including canonically equivalent text. Follow
  the current byte-identity guard in `todosToPaint` or the process client's existing
  argument check. If bytes cannot be trusted, preserve the draft and show the manual
  routing guidance. The general Mac argument-transport issue belongs to `bob-cli-12m`.
- In `CaptureFileUnderPanelTests` exercise the actual edit, reanalysis and resumed
  submit with a draft-sensitive fake Bob using the real CLI payloads. Assert a separate
  task survives, the second refusal refreshes offsets, and the correctly routed final
  batch succeeds with no early write. Cover same-text preview replacement by a library
  hit or unrelated refusal, client changes, and warm-cache empty versus typed queries
  with present and absent `is_inbox`. Defer ambiguous contexts to Bob. Keep held preview
  for both versions, submit refusal, apply-all, null template offsets, copy, alias-tip
  and question guards green. Keep Esc, Ctrl+[ and q outside the filter dismiss-only per
  `decisions:q-and-ctrl-bracket-mirror-esc`. Bound all asynchronous waits.

## Verify and land in this assignment

Follow `decisions:capture-keystrokes-have-latency-budgets`. No new scan per target or
subprocess lane. The lander's 7-run Apollo baseline with
`scripts/dev/bench_capture --note-vault 100 --only parse-plain,complete-at,capture-targets,dry-run-article -w 2 -r 7`
had p50/p95 of 16.4/42.3, 22.8/34.5, 19.4/24.1 and 32.5/50.3 ms respectively. Repeat
before and after on the same profile and fixture using repeated `-b` paths. Check the
changed URL-list cases too. Use Mac performance measurements for picker open (100 ms),
filter (16 ms) and preview (150 ms). A budget miss or a regression over 20% blocks
landing.

Run the focused Rust tests, `sase tool run check` for `just check`, and
`just docs-check` in both repositories. Do not run `just check-full`. Compile Swift as
required in the Mac instructions, including portable-check on a Swift host, best-effort
scratch Mac bundle and typecheck, and the pre-land `Scripts/macos-ci-check` gate through
`/sase_monitor`. Carry the remaining steps in any continuation. Never use the live Mac
checkout or install the app. Use pre-land results for closeout. After a Mac push run
`Scripts/macos-ci-check --landed` through `/sase_monitor` as required, outside the
closeout dependencies. Follow `decisions:bob-cli-releases-ride-a-daily-train`. Mark any
CLI or JSON break with `!`. Leave versions and CHANGELOG.md alone.

### Final step — close bob-cli-w6

Finish this in the same turn as the final code. No further land agent will run. Do not
wait for this work's own SHA, push or post-push CI to close.

1. Re-read w6 and every descendant with `sase bead read`, check the original linked plan
   and any newer notes, and review drift since the audited revisions. All three phases
   were closed done. If a new child exists, verify and finish it normally first. Do not
   force a close to bypass work or advance a successful nested landing.
2. Run `sase bead epic-symbols bob-cli-w6`. There were none at audit. Wire up,
   privatize, remove or use the appropriate non-test pragma for every entry. Re-key only
   to a still-open later bead that still needs it. Resolve any rejection before
   retrying.
3. Run `sase bead close bob-cli-w6 --note "<verification>"`. Replace the placeholder
   with source and post-start integration findings, round-trip, Mac, test and timing
   evidence, and the triage in w6 notes 4–5. Include w6.2 #3 fixed in bob-cli-wf, w6.2
   #9 covered within this epic, w6.3 #1 corroborated on bob-cli-s2 and fixed, no NO
   COMMIT notes, and the separate bob-cli-12m corroboration. The template failure in w6
   #3 was repaired by 28db1ef7f and 4962489f9.
4. Run `just symvision` if available (absent at audit). Open the plans repo through
   `/sase_repo`, then set `status: done` in the original epic's
   `202612/require_ref_capture_parent_1.md` at the PLAN path from the bead. Re-read
   `sase bead read bob-cli-w6 -r "Need the parent link"`. There is no parent_bead. The
   related recovery task bob-cli-17l is not a parent. Finish through `/sase_final`
   declaring the changed repositories.
