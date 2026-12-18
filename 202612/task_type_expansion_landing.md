---
tier: tale
title: Finish Task Card type expansion and land bob-cli-10t
goal:
  Share Rust and JavaScript matching tests, prevent stale type commits, correct the
  picker and batch previews, and close bob-cli-10t.
size: medium
proposed_by: bbugyi200.apollo.bob-cli-10t.land
proposed_with: codex/gpt-6.3-astra
bead: bob-cli-10t
status: done
---

- **PARENT:**
  [202612/obsidian_task_type_expansion.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/obsidian_task_type_expansion.md)
- **BEAD:**
  [bob-cli-10t](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-10t/README.md)
- **AGENTS:**
  - [bbugyi200.apollo.bob-cli-10t.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-10t.land.md)
- **COMMITS:**
  - [6564c6b](https://github.com/bobs-org/bob-plugins/commit/6564c6bc1efe75cbb1024e753f7f3b292d2e75a9)
    — feat(navigation-hotkeys): land Type-stage expansion with invalidation guard

# Finish configured type expansion and land bob-cli-10t

Complete the existing implementation in one turn and close the epic. Read
`sase bead read bob-cli-10t -r "Need the landing audit and approved decisions"`. Use
`/sase_repo` to open `plans` and `bob-plugins`, then read the approved
`202612/obsidian_task_type_expansion.md` under the returned plans path and the plugin
repo's `AGENTS.md`. Work from the current tips. The audit covered `1766b7f7` in bob-cli
and `7ec3d311` and `37abe688` in bob-plugins. Recheck later changes in both repositories
for overlap before finishing.

Keep the five approved choices. Rewrite the input on expansion, gate New type on the
configured vocabulary, select the first ranked row for ordinary filters and pastes, keep
the Type modal top-anchored, and make no memory or AGENTS edits. Keep existing
persistence, catalog API v1, the CLI and JSON contracts, and single-task write and
relocation paths. Leave other pickers, Mac Capture and Property Cards alone. Do not edit
Cargo versions or CHANGELOG.md (`decisions:bob-cli-releases-ride-a-daily-train`).

## Complete the shared matching contract

Phase 1 wired only three name-only examples. Phase 2 already has a JavaScript mirror and
richer local test cases. Use them to finish the approved parity work from bob-cli-10t.2
note 1.

1. Extend `src/native/pomodoro_themes/type_expansion.rs` in place. Share the pure claim,
   prefix, and task-type accelerator logic with
   `src/native/capture_complete/auto_apply.rs`, including the currently separate
   `claimed_by_other` and `name_has_prefix` rules. Sanitize normalized configured keys
   and active claims. Clear hidden, invalid, absent-from-slug, reserved clock and
   conflicting active claims. Use existing config validation and tag predicates. Keep
   capture's Today collision checks for Pomodoro prefixes, visibility, replacement
   safety, reparse, overtype and peel behavior intact.
2. Implement the pure task-type resolver returning key, display name, kind (claimed or
   prefix) and display accelerator. Permit at most one initial `#`, reject empty,
   composite, whitespace, straight or curly double quotes and backslash inputs.
   ASCII-fold and prefer a valid claimed letter. Match unique slug or normalized key
   prefixes across the full configured set. Hidden rows still compete and never expand.
   Block clock prefixes and exact agent tags. Derive the active claim or shortest
   eligible prefix for each visible row. Add the display range in character offsets,
   matching a case-insensitive leading prefix or the first occurrence of a single
   letter. Keep display-only test support test-scoped where Rust has no production
   consumer. Use shared production matching logic in the tests.
3. Require a nonempty `type_expand` suite in
   `tests/fixtures/pomodoro_themes/vectors.json` and run the same cases in Rust and
   `scripts/test-ledger-tools-pomodoro-themes.cjs`. The latter already understands
   `configured`, `query`, `expected`, `accelerators`, `ranges` and `range_checks`, but
   silently skips a missing suite. Preserve coverage of the old three cases. Assert
   whole results or null, row shortcuts, and ranges. Cover BUILD, CHORE (c), CLEAN (l),
   FIX, MEET, PLAN, READ, TEST, WRITE, each shortcut, cl/cle/clean/ch/cho, LEARN
   competing with l, hidden competitors, invalid and duplicate claims, OPS with op, all
   reserved clock spellings and prefixes, exact agent/agent_plan/agent_research versus a
   and agents, #l/#b/##l/#, rejected characters, an empty catalog and unclaimed
   CHORE/CHAT ambiguity. Copy the fixture byte-for-byte to both
   `scripts/fixtures/pomodoro_themes/vectors.json` and
   `plugins/bob-ledger-tools/scripts/fixtures/pomodoro_themes/vectors.json` in
   bob-plugins. Reconcile any discrepancy with the existing `279a` mirror.

Apply `decisions:type-accelerators-claim-one-letter`,
`decisions:capture-expands-unique-type-prefixes`,
`decisions:capture-reserves-clock-tags` and `decisions:theme-hide-is-recent-only`. Title
leads apply only in capture (`decisions:capture-type-expansion-types-the-lead`).

## Fix four reproduced Type-stage defects

Use the existing `plugins/bob-navigation-hotkeys/src/` fragments and add regressions in
`scripts/test-navigation-task-card-view.cjs` and
`scripts/test-navigation-task-card-theme-edit.cjs`. The existing 177 focused tests
passed despite these failures.

1. **Prevent an invalidated shortcut from writing a different type.** With
   `expansionThemeHarness`, copy DEFAULT_TYPE_CATALOG into a mutable catalog, leave
   fetch pending, type c, splice out CHORE, and call `notify()`. The input still shows
   CHORE, the selected row becomes CLEAN, and Enter writes CLEAN. In
   `352-picker-task-card-theme-stage.js`, use the result of revalidation for the input,
   ranking, and render. Remove the stale query assignment after `renderAll`. In `352a`
   and the pure `315a` helpers, return to the typed literal on invalidation, clear armed
   chrome and prevent implicit Enter from applying a replacement until a fresh edit or
   deliberate selection. Keep this protection through repeated background repaints.
   Cover removal, hiding and reassignment through fetch and onChange, including
   immediate Enter/Ctrl+Enter/Cmd+Enter with zero editor, vault or ledger writes. Retain
   same-key Recent-to-Today promotion, deliberate navigation, ordinary first-row
   filtering, Ctrl+D and the single-flight commit latch.
2. **Strip one hash across the whole path.** Live `##l` currently becomes CLEAN because
   `taskCardThemeExpansionLiveKey` strips a hash before the API strips another. Reject a
   second hash or pass the raw query once. Test actual live typing, keeping `#l`,
   redirect, full-word absorption, peel, literal paste and IME behavior.
3. **Give rendered options real IDs and labels.** In
   `352a-picker-task-card-theme-expansion.js`, `syncTaskCardThemeStageResults` treats
   DOM HTMLCollection children as empty. Iterate the array-like collection or assign
   attributes during row rendering. Test with non-Array children, verify the shortcut
   label and that aria-activedescendant points to a rendered option on expand and arrow
   navigation and clears on empty results and exit.
4. **Count matching links accurately.** In `315a`, one already-matching link plus one
   unlinked task currently says “no live links”. Correct the test that expects this.
   With no relocations and at least one matching link, report that all live links
   already match. Reserve the no-links text for zero links. Keep relocation counts and
   exact single-target copy. Exercise a mixed counted/Task Link preview through the
   stage with no writes.

Preserve `decisions:pomodoro-names-are-configured-types` for New type,
`decisions:task-card-tags-toggle-catalog` for guarded batches,
`decisions:open-pomodoro-names-follow-task-links` for commit-time relocation and
`decisions:q-and-ctrl-bracket-mirror-esc` for dismissal and typing q.

## Verify and deploy

Run `cargo test pomodoro_themes`, `cargo test capture_complete` and the
`tests/cli/capture/complete_themes.rs` cases, then `just check` in bob-cli. Never run
`just check-full`. In bob-plugins run `npm ci`, `npm run build`, `npm run build:check`,
the three focused tests with
`node --test scripts/test-{ledger-tools-pomodoro-themes,navigation-task-card-theme-edit,navigation-task-card-view}.cjs`,
`npm test` and `npm run docs:check`. Check all three fixture copies with cmp. Keep each
source fragment within 1,000 lines and regenerate main.js through the build. Deploy with
`bob plugins sync` following the linked repo's overwrite safeguards, without forcing.
Resolve any failures caused by the epic. The unrelated api.taskLinks typed p95 failure
is already corroborated on bob-cli-pg.

## Land bob-cli-10t in this same turn

The land agent has finished follow-up triage. Recheck readiness and all descendants. The
three phases were closed done and the epic has no parent. Run
`sase bead epic-symbols bob-cli-10t` and resolve every entry by wiring, privatizing,
adding an appropriate non-test pragma, or deleting the symbol. Re-key only for a
still-open later bead that actually needs the exemption. Then run
`sase bead close bob-cli-10t --note "<verification>"`, replacing the placeholder with
actual verification, drift review, and both outcomes (bob-cli-10t.2 #1 completed in
scope and bob-cli-10t.3 #1 corroborated on bob-cli-pg). If refused, fix the cause and
retry normally. Never force a successful landing. After close run `just symvision` if
available, then set only `status: done` in the frontmatter of the epic's PLAN
`202612/obsidian_task_type_expansion.md` under the opened plans repo. Run
`sase bead read bob-cli-10t -r "Need the parent link"` to confirm that there is no
parent. Finish through `/sase_final`. Close out with the final edits in this turn
without waiting for their commit SHA, push or CI.
