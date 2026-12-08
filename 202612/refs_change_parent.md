---
tier: epic
title: Change Parent in Bob Refs
goal: Bob Refs can preview and apply a reference parent change through Bob's existing
  command, refresh the selected reference, and offer an offline move-back action.
phases:
- id: reparent-core
  title: Reparent protocol, destination ranking, and card state
  size: medium
  depends_on: []
  description: 'reparent-core: add portable Refs reparent JSON and transport contracts,
    optional capability detection, parent-aware destination ranking, and a tested
    pure card state machine for preview, apply, and move-back.'
- id: reparent-panel
  title: Wire Change Parent into Bob Refs and verify it on macOS
  size: medium
  depends_on:
  - reparent-core
  description: 'reparent-panel: integrate the card with the shared target cache, menu
    and keyboard routing, debounced previews, a serialized mutation lane, refresh
    and move-back; update docs and the already-authorized Ref Panel glossary, and
    verify macOS CI.'
proposed_by: bbugyi200.apollo.bob-cli-vg.7
proposed_with: codex/gpt-6-astra
parent_bead: bob-cli-vg.7
create_time: 2026-12-07 03:43:13
status: done
bead_id: bob-cli-vg.7.1
---

- **PROMPT:** [prompts/202612/refs_change_parent.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/refs_change_parent.md)
- **PARENT:** [202612/ref_reparent_residence_rule.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ref_reparent_residence_rule.md)
- **BEAD:** [bob-cli-vg.7.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-vg/bob-cli-vg.7.1.md)

# Change Parent in Bob Refs

## Assignment and scope

This is the implementation child epic for **bob-cli-vg.7**, the `mac-change-parent`
phase of **bob-cli-vg**, governed by `plan:202612/ref_reparent_residence_rule.md`. The
child epic's land agent completes and closes bob-cli-vg.7 after the two phases and final
integration checks pass. Child phase workers close only their own assigned beads; nobody
in this child epic closes bob-cli-vg or any other ancestor. Use the SASE runtime for
claims and status transitions, and record discoveries as `PROPOSED FOLLOW-UP:` notes on
the assigned phase rather than creating task beads.

The visible result is a **Change Parent…** action between Rename and Link to Today in
the Refs ⌘K menu, also available on **⌘⇧M**. It opens a destination picker whose
consequences come from Bob's dry-run. Return applies the move offline; the completion
banner offers **⌘Z move back** when Bob supplies a reverse command.

Two medium phases separate the portable contract and reducer from AppKit lifecycle
integration. Each phase has a bounded coding surface and tests. The original phase has
no previous-attempt notes or recorded remainder, but inspection found that Refs
currently has neither a reparent command nor target-cache/capability plumbing. A single
card-view patch would not cover the work.

## Verified starting point

- bob-cli HEAD at inspection was `e0af0904`. The command is already implemented in
  `src/native/highlights_ref/reparent/`, including archived-task support. Do not redo
  that work. `tests/cli/ref_library/reparent.rs` and `reparent_archive.rs` exercise the
  shipped shapes and outcomes.
- `src/native/catalog/assemble.rs` exposes schema/protocol 1 from
  `bob __catalog --protocol 1`; `entries` includes id `ref-reparent` with path
  `["ref", "reparent"]`. `capture-targets` already emits optional canonical `parent`
  routes. These are additive contracts, independent of release versions.
- bob-mac-capture HEAD at inspection was `c688111e`. No reparent implementation exists
  in `Sources/RefsCore` or `Sources/BobMacCapture/Refs`.
- Reuse `RefsRename.swift`, `RefsTodayLinkCard.swift`, `RefsFetching.swift`,
  `RefsLibrary.swift`, `RefsPanelModel.swift`, `RefsPanel.swift`, `RefsPanelView.swift`,
  and the Rename/Today view and test patterns.
- `CaptureRefFileUnder` supplies eligible kinds and canonical/alias filtering. Its
  current empty-query order is last-used, mac_inbox, then cache order; preserve that
  existing Capture behavior. `CaptureTarget` in `CaptureCore/CaptureModels.swift`
  currently lacks `parent`.
- `AppDelegate` owns `CaptureTargetsCache` and the refresh gate, but currently publishes
  target snapshots only to the Capture model. Reuse this cache for Refs.
- `RefsKeyRouter` has no M or Z binding. Its Rename shortcut is ⌘⇧R. Add the new
  bindings without stealing native text undo when no move-back banner is active.
- `sase bead epic-symbols bob-cli-vg.7` reported no outstanding entries.

All paths below are relative to the repository explicitly named. Open `bob-mac-capture`
through `/sase_repo`, use its returned checkout, and read its `AGENTS.md`. Recheck
landed code and bead notes before implementing.

## Governing decisions and inherited approvals

- `decisions:mac-capture-is-a-thin-client`: Swift ranks and renders Bob's results; Bob
  alone resolves parents, computes consequences, and mutates the vault.
- `decisions:capture-keystrokes-have-latency-budgets`: reuse warm snapshots, filter
  locally, hold valid presentation during refresh, and serialize latest-wins preview
  work. Stale preview content never authorizes a write.
- `decisions:q-and-ctrl-bracket-mirror-esc`: all three close keys use the same layer
  dispatch; q types in text controls, Ctrl+[ never types.
- `decisions:reference-renames-keep-identity` as amended by
  `decisions:reference-ids-follow-file-stems`: reparent does not rename or re-key
  anything. Preserve note selection and app-local Seen/open history by note path.
- `decisions:open-pdf-writes-are-coordinated`: this feature does not write PDFs or
  trigger a scan as a substitute for reparenting.
- `decisions:bob-cli-releases-ride-a-daily-train`: leave package versions and
  CHANGELOG.md to the release train. The Mac changes are additive.

The parent epic's reviewer answers are final: `archive_transplant=yes`,
`stamp_freshness=yes`, `batch_form=yes`, `memory_glossary_fixes=yes`, and
`memory_reparent_record=yes`. Do not ask them again. This phase consumes Bob's
ownership/stamping behavior unchanged and sends single-reference operations. The
inherited memory approval explicitly covers **glossary:ref-panel**: add Change Parent
(`bob ref reparent`) to its card list when the feature lands. Use `/sase_memory_write`
and `sase memory init`. The Ref Card glossary and the new residence decision are owned
by other original-epic phases.

## Phase reparent-core

Work in bob-mac-capture's portable CaptureCore/RefsCore targets and their tests.

1. Add optional `parent: String?` to `CaptureTarget`'s initializer, Codable
   implementation, and coding keys. Old payloads continue to decode. Add a
   reparent-specific ordering entry point beside `CaptureRefFileUnder`'s helpers:
   eligible inbox/area/project targets only; direct child projects of the current parent
   first, siblings sharing its non-nil parent next, last-used next, then the remaining
   cache order. Deduplicate routes, do not treat two absent parents as siblings, and
   keep the current parent selectable for Bob's repair/no-op behavior. Feed this
   ordering through existing canonical-prefix/alias-prefix/ substring matching; preserve
   bucket order among equally matching rows. Store the reparent last-used route
   separately from Capture's File-under choice.

2. Add `RefsReparent` response types based on the actual Rust `report.rs`: schema 1,
   command, mode, ok/changed/applied/committed; `references[]` with
   path/title/outcome/ownership, optional from and task, to, note,
   follow_ups.moved/stayed, marker, repaired_files, **relocated: Bool**,
   needs_reconcile, related_family, undo `{label, argv}`, and undo_hint; top-level
   commit, sync, warnings, error, applied_paths, deferred_paths, recovery. Decode
   added/absent presentation fields tolerantly; validate required identity and command
   fields before authorizing apply or move-back. Reject unsupported schema. Reparent's
   sync object is not Rename's pre/post string object. Model refusals and nonzero exits
   with a decodable report rather than throwing away applied/committed information.

3. Extend `RefsFetching` and `BobRefsFetcher` with test-compatible defaults and direct
   process argv for preview, apply, move-back, and capability discovery. Use
   `decodeReport`, expected schema 1. Forward apply as
   `["ref", "reparent", "-o", "-f", "json", "--", notePath, route]`; preview adds `-d`.
   Use separate `refs-reparent-preview` and `refs-reparent` lanes; apply/move-back set
   `cancelsPreviousInLane: false` with a bounded 120-second mutation timeout. Preview
   uses the read timeout.

   Query `__catalog --protocol 1` on an independent read lane. Decode only the catalog
   fields needed to recognize the exact ref-reparent entry. Cache support per
   `BobProcessClient.identityToken`, with an explicit Recheck reset and protection
   against an old process completing after executable replacement.
   Unknown/unsupported/malformed capability keeps the action hidden; ordinary transient
   errors can retry on the next explicit refresh. Do not infer support from version
   strings or from `parent` appearing in capture-targets.

   The current Rust `undo.argv` starts with `bob ref reparent` and includes `-b <vault>`
   and `-r <ref-dir>`; it omits offline and JSON flags. Retain the returned locator,
   destination, and configuration flags, validate the expected command prefix, remove
   only the executable token, and add `-o -f json` before direct execution through the
   configured Bob client. Never invoke a shell or manufacture a reverse destination.
   Missing/malformed undo means no move-back affordance, with Bob's undo_hint shown when
   available.

4. Add a pure card state machine and presentation values. Freeze the reference's note
   path, display title, and current parent from the existing RefRecord/RefItem snapshot;
   do not derive residence from note text. Track destination by route, query, preview
   revision, preview request identity, and phase. Support loading, ready, preview
   pending, refused/failed, and applying states. Selection/query changes invalidate
   authorization immediately while retaining the previous consequence strip as stale.
   Return submits only an eligible selected route with a matching successful dry-run and
   no in-flight mutation. Repeated Return produces one apply effect. Include a
   generation for card reopen/dismiss.

   The consequence strip reports from/to, task versus frontmatter-only/archive behavior,
   repair/no-op, stayed follow-ups, warnings, and Bob's refusal/hint. It never predicts
   legality or promises an exact undo. Follow-ups remain behind by default; this card
   does not add an escort toggle.

5. Test old/new target decode, hierarchy order and aliases, missing parents, route
   stability, representative reparent reports (including archived and frontmatter-only),
   malformed/schema errors, partial apply, undo normalization, argv/lane/timeouts,
   capability identity changes, and reducer sequences for stale preview, cancellation,
   refusal, double Return, and move-back failure. Use bounded async fake-runner tests.
   Compile and run `just portable-check`. Before landing Swift, run
   `Scripts/macos-ci-check` via `/sase_monitor`; after every push watch the exact pushed
   SHA's macOS run to green. This phase can land as an unused tested foundation without
   exposing an incomplete action.

## Phase reparent-panel

Depends on reparent-core. Wire the tested state and transport into the app.

1. Publish the existing target cache to Refs from `AppDelegate`, including initial
   snapshot, successful refresh, stale error, Recheck, and vault/client changes. Card
   open reads cached targets immediately and requests at most one refresh through the
   existing gate when needed. A query edit never runs capture-targets. Clear cross-vault
   state and last-used associations on configuration changes. Probe capability at
   configuration/Recheck/identity change, not per keystroke.

2. Add `.changeParent` between Rename and Link to Today in `RefsActionsMenu`,
   conditional on positive support. Route ⌘⇧M to the same guarded model action. Add a
   focused filter and compact rows/consequence strip in a `RefsChangeParentCardView`,
   following Rename/Today design tokens and narrow/wide panel placement. Wire state
   through panel model/view/controller. Keep one card open, freeze its reference,
   respect unavailable placeholders, and preserve list/search/scope state. Test focus
   and accessibility identifiers, arrow and Ctrl-N/P navigation, Return, Esc/q/Ctrl+[,
   Caps Lock, IME composition, and Ctrl+Tab. q remains literal while editing the filter.

3. Debounce selected-destination previews (100 ms initial delay). Retain at most one
   in-flight preview and the latest pending selection; do not kill and respawn on every
   arrow/query edit. Drop results after selection, reference, card, executable, or vault
   identity changes. Dismissal cancels pending read work. Keep targets and consequences
   visible while settling, marking stale state and disabling apply. Supply an injectable
   scheduler for deterministic race tests.

4. Add reparent/move-back to `RefsLibrary` mutation coordination. Both use one
   non-cancelling lane and an explicit in-flight guard. Prevent overlap with scan,
   Rename, and Link to Today; integrate watcher/pull/queued-scan deferral so one final
   refresh observes completed writes. Do not cancel an applied operation when the window
   hides or switches panels; prevent duplicate submit/reentry and publish its
   completion/error on return. Input and card-dismiss commands are consumed while
   applying, consistent with existing mutation cards.

   On success, refresh reference and Today snapshots, invalidate the selected
   inspector's cached data, and reselect the unchanged note path. Do not rename
   Seen/open-history entries. Partial apply/committed-with-error also refreshes and
   presents Bob's truthful result; it must not invite a blind automatic retry.
   Invalidate target/snapshot consumers through the existing refresh hooks.

5. Render a completion banner: `Now lives under X · ⌘Z move back` only when a successful
   move returned valid undo. Repair/no-op outcomes have accurate wording and no invented
   reverse action. Store the returned undo with reference identity and vault/executable
   scope. While its banner is active and no editor or other card owns undo, ⌘Z executes
   that argv once on the same mutation lane. Else preserve native text undo.
   Esc/q/Ctrl+[ dismiss the banner through the existing layer ladder. Dismiss/invalidate
   obsolete offers after configuration changes, a later move, or reference
   rename/removal; do not persist across app restarts. Move-back failure stays visible
   with Bob's error/hint and only explicit user retry; successful move-back
   refreshes/reselects like apply.

6. Add bounded hosted/model tests for capability-hidden menus and chord, cache
   publication, picker design, preview A/B races, hide/reopen, scan/write races,
   duplicate Return/⌘Z, partial apply, stale inspector refresh, retained selection, and
   move-back versus native undo. Cover the lifecycle through fake clients; use a scratch
   vault for any subprocess-backed acceptance. Never mutate ~/bob.

7. Update bob-mac-capture `docs/protocol.md` (optional command, schema and old-Bob
   behavior, optional target.parent, preview/apply lanes), `docs/refs.md` (menu,
   shortcut, preview/refusal, offline apply and move-back), and the relevant keyboard
   table if it repeats Refs bindings. Read `docs.md` and `cli_rules.md` through
   `/sase_memory_read` first. Run `just docs-check` in the linked repo. Update bob-cli's
   **glossary:ref-panel** through `/sase_memory_write` under the inherited accepted
   memory decision and run `sase memory init`.

## Performance and verification

The query lane adds zero processes per keystroke: local ranking over one cached target
set. Card open adds no process for a warm cache/capability verdict. Settled destination
changes add at most one dry-run plus one latest pending request; each explicit apply or
move-back adds one mutation process and coalesced refreshes. The existing Capture
File-under ranking behavior and hot loops stay unchanged.

Record before/after Mac timing for the reused File-under/filter path and the new picker
using representative synthetic target sets (including a 4× set). Check the frozen
local-filter p95 ≤16 ms and warm first-open goal ≤16 ms (first-open ceiling 100 ms). Use
the existing signpost/report infrastructure for hosted measurements where applicable;
add focused picker/preview spans if needed. Record preview-settle timing separately from
explicit mutation latency. A >20% regression on an existing capture lane or a frozen
budget miss blocks landing under `decisions:capture-keystrokes-have-latency-budgets`.
Linux timings are diagnostic, not a substitute for the Mac measurements. Do not add
full-vault scans to improve ranking or fake passing performance evidence when the Mac is
unavailable.

Follow bob-mac-capture `AGENTS.md`: never land uncompiled Swift. Run
`just portable-check` locally, or in an isolated scratch copy on athena if Swift is
unavailable; read tailnet memory before remote access. For changes in
`Sources/BobMacCapture*` or `Tests/BobMacCapture*`, make a best-effort isolated scratch
copy on the Mac, excluding .git/.build, run `Scripts/bundle.sh` and
`just typecheck-tests`, then delete that scratch copy. Do not use Bryan's checkout or
install the app. An offline Mac waives only that scratch typecheck, not CI.

Run `Scripts/macos-ci-check` from the linked repo **before landing**, through
`/sase_monitor` because it is long-running. It snapshots the exact tree to a temporary
CI branch and verifies Build, Test, Bundle, and the rest of the selected workflow. After
every push, use `/sase_monitor` to watch that exact pushed SHA. Read the later steps
after any formatting failure; skipped Build is unverified. Do not close a child phase or
bob-cli-vg.7 with an unverified macOS Build. Record identical clean-base failures as
`PROPOSED FOLLOW-UP:` with evidence, consistent with the assigned-phase prompt, rather
than leaving the phase open for an unrelated failure; this does not convert skipped
macOS Build coverage into a pass.

## Child epic land-agent acceptance

Check the final integrated diff, docs, inherited glossary correction, portability, macOS
evidence, and performance record. Verify an older Bob hides both entry points; supported
Bob previews and applies a scratch reference move; a second same-parent operation
reports repair/no-op accurately; move-back uses returned argv offline; refusal and
partial-apply paths remain reviewable without retrying automatically. Recheck that no
parent/identity/PDF semantics were ported to Swift.

Before closing bob-cli-vg.7, run `sase bead epic-symbols bob-cli-vg.7` and resolve any
leftovers or re-key them to an appropriate still-open bead. After the child phases are
closed, the child land agent settles and closes its own child epic, then closes this
original phase using
`sase bead close bob-cli-vg.7 --note "<verified behavior and exact CI evidence>"`; this
order satisfies the non-cascading descendant guard. The original parent epic bob-cli-vg
remains for its original land agent. Finish every root turn through `/sase_final`,
declaring all repositories changed in that turn.
