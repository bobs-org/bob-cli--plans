---
tier: tale
title: Correct the Track Card ownership reference and finish the nested landing
goal:
  The ownership reference matches both fallback paths, and bob-cli-uc.2.1 plus its
  parent phase bob-cli-uc.2 close with verified evidence.
size: small
proposed_by: bbugyi200.athena.bob-cli-uc.2.1.land
proposed_with: codex/gpt-6-astra
bead: bob-cli-uc.2.1
status: done
---

- **PARENT:**
  [202612/track_card_ownership.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/track_card_ownership.md)
- **BEAD:**
  [bob-cli-uc.2.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-uc/bob-cli-uc.2.1.md)
- **AGENTS:**
  - [bbugyi200.athena.bob-cli-uc.2.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-uc.2.1.land.md)
- **COMMITS:**
  - [701e128](https://github.com/bobs-org/bob-plugins/commit/701e128668a1598b3b760c2902f265dfa23e85dd)
    — docs(track-card): title-slot-only ownership with both fallback paths failing open

# Correct the Track Card ownership reference and finish the nested landing

The landing audit found one remaining defect in `bob-cli-uc.2.1`: the shipped reference
contradicts the implemented fallback ownership rule. Correct that reference, verify the
change, and close this epic and its directly parented phase `bob-cli-uc.2` in the same
implementation turn. This tale has no separate land agent.

## Verified scope and evidence

The lander read the epic and every note on its three closed children, the approved
`plan:202612/track_card_ownership.md`, and the parent `plan:202612/track_card.md`. It
inspected the implementation and epic commits in `bob-plugins`: `b896064b`, `6f0b6426`,
`af7ac7c4`, `512e65b9`, and `7f7abc5a`. The source has a local-first model, a single
header recognizer for both stored formats, view-scoped header leases following accepted
frontmatter ownership, independent Reading source loading, stale-flight rejection,
editor fallback widgets, and teardown/reveal paths. Stored bytes and the sole-writer
rule are preserved.

The `bob-cli-uc.2.1.3` note #1 attachment `track-card-ownership-report.json` reports
baseline 15/15, mounts 41/41, and ownership 101/101 (157 total, no failures or skips).
The lander inspected the report and confirmed its `mainJsSha256` equals the committed
`7f7abc5a` bundle: `f8c6c8e0abba51fb5e0db956f69ac84cedfa0b023459d8162e81bff76171debb`.
The report records the precommit tree as dirty at `512e65b9`; the matching build hash
establishes that the tests cover the committed implementation. Both stored header
shapes, both view orders, cold caches, edit/reclaim, navigation, fallback, Source,
embed, print, unload, and unchanged bytes are covered. Phase #3 also records passing
full `npm test`, `npm run docs:check`, and `bob plugins sync`.

The lander additionally ran `npm ci`, `npm run build:check`, and these focused files
with `node --test`: `test-ledger-tools-track-card.cjs`,
`test-ledger-tools-track-card-ux.cjs`, `test-ledger-tools-track-header-ownership.cjs`,
`test-ledger-tools-property-card-frontmatter-ownership.cjs`,
`test-ledger-tools-cabinets-absorption.cjs`, and `test-obsidian-track-ui-e2e.cjs`, all
under `scripts/`. All 120 tests passed with no skips.

Integration review fetched both repositories and found no unintegrated upstream commits
at bob-cli `e05de38ae` and bob-plugins `7f7abc5a`. Since this child began, the plugin's
unrelated `00a5cde2` property-editor row wrapping landed and is incorporated; it needs
no Track Card adaptation. Bob-cli `e05de38ae` (outer phase `bob-cli-uc.1`) adds
`latest`/`breakdown` and splits the stored header. The recognizer and tests support both
shapes; these additive fields are intentionally consumed by the later outer design work.
There is no PR branch or outstanding base-branch integration.

Follow-up triage is already complete; do not create duplicates:

- `bob-cli-uc.2.1.2` note #2: the ranker CPU-clock flake corroborated existing task
  `bob-cli-3w` (+1 with the phase's 31.92 ms / 16 ms evidence and passing retries).
- `bob-cli-uc.2.1.2` note #3 and `bob-cli-uc.2.1.3` note #2: duplicate reports of the
  visible writer trailer on populated tracks. Routed to active outer epic `bob-cli-uc`
  as a `DISCOVERED ISSUE`, with a note on body-polish phase `bob-cli-uc.4`. It is
  outside this child's header contract. Stored bytes must remain.
- `bob-cli-uc.2.1.3` note #3: the singleton ring correctly stays on its track but
  reports the generic notice. Filed ready small feature `bob-cli-ue`, linked to the
  proposing phase. This improves feedback, not ownership or navigation correctness.

## Governing decisions and constraints

- `decisions:album-tracks-are-stored-projections`: only `bob albums sync` writes
  projections; this is a documentation correction, with no stored-byte changes.
- `decisions:cabinets-absorb-catalogs-at-render-time`: hiding requires a working,
  verified owner; the reference must state the actual fail-open behavior.
- `decisions:tree-notes-walk-sibling-rings`: preserve rail placement and navigation.
- `decisions:bob-cli-releases-ride-a-daily-train`: no version or changelog edits.
- `decisions:mac-capture-is-a-thin-client`: no Mac Capture changes.
- `decisions:decision-rules-are-read-at-planning-time`: the planning-time roster and
  governing records were read for this tale.

Inherited reviewer decisions remain settled: `glossary_track_card=yes` belongs to the
outer acceptance phase, and `decision_track_header=no` prohibits a new decision note.
This tale edits no memory and does not take over outer phases `uc.3` through `uc.5`.

## Implementation and verification

1. Use `/sase_repo` to open `bob-plugins`; use only its returned path and read its
   `AGENTS.md`. Read `docs.md` through `/sase_memory_read`. Recheck current notes and
   repository drift since the audited SHAs, integrating any change relevant to this
   narrow correction. Read source before editing the reference:
   `plugins/bob-ledger-tools/src/249zf2-track-card-reading.js`,
   `249zf3-track-card-editor.js`, and `249zf0-track-card-header-region.js`.

2. Correct only the ownership contract in `bob-plugins/docs/track-card.md`:
   - The first prerequisite currently says a card can own the header "in Obsidian's
     title slot or as the Live Preview frontmatter widget". Both host implementations
     deliberately release frontmatter and header ownership on fallback. State that
     ownership requires the title-slot mount. Explain that the editor widget and Reading
     body insertion keep native Properties and the generated header visible.
   - Extend the corresponding fail-open bullet to cover both fallback paths instead of
     mentioning only Reading.
   - Make the recognizer description precise: it checks generated header grammar and
     local identity against the canonical path. It does not prove that every
     grammar-preserving edit was machine-generated, nor compare a field's display label
     or member count with an authoritative schema/report. Preserve the intact-header /
     edited-body distinction. Do not change runtime ownership to match the mistaken
     prose.

3. Run the documentation checks appropriate to the edit (`npm run docs:check` and
   `npm run docs:inventory:check` in the plugin checkout, `just docs-check` in bob-cli).
   Run `npm ci` first if this is a fresh checkout or the lock changed. No new test is
   needed for the prose correction. Reuse the existing acceptance evidence when runtime
   source/build is unchanged; if intervening runtime changes invalidate it, rerun the
   relevant focused tests and real suites. Run `just check` as the requested file-change
   gate before closing; never run `just check-full`. Use `/sase_monitor` before long
   commands and put the remaining closeout in its continuation. A `just check-full`
   infrastructure failure is not epic work.

4. Run `bob plugins sync` after the plugin repository edit as its instructions require.
   Follow that repository's deployment recovery recipe on an overwrite refusal; never
   force it. Documentation alone does not require regenerating `main.js`. Do not wait
   for this tale's commit SHA, a push, or CI to perform closeout.

## Final step: finish the epic and parent phase

This is required work of the tale, not a later handoff. Finish the following after the
correction and its checks, in the same turn as the final edits:

1. Re-read `bob-cli-uc.2.1` and all three children with `sase bead read` and a specific
   reason. Confirm every child is still closed, all notes remain addressed, the linked
   plan is complete after the reference correction, and no post-audit drift leaves
   ownership work unfinished. Include the triage outcomes above in the close note.
2. Run `sase bead epic-symbols bob-cli-uc.2.1` (the land audit found none). Resolve
   every entry by wiring it, privatizing it, adding a valid non-test pragma, or deleting
   it under Symvision policy; re-key only when a concrete still-open later bead needs
   the exemption. Never leave a closing bead's key in a Justfile.
3. Close normally with
   `sase bead close bob-cli-uc.2.1 --note "<verification of all phases, source/commit audit, integration, documentation correction, checks, and all follow-up outcomes>"`.
   If a live child or stale epic symbol blocks closure, finish that cleanup and retry.
   Never use `--force` for a successful nested landing or merely to make the command
   succeed; cancellation/supersession requires a genuine deliberate outcome and explicit
   reason.
4. Run `just symvision` if available to verify the whitelist; at audit time neither
   checkout has a symvision recipe. Record its absence if still unavailable. Open the
   plans repository using `/sase_repo`, read the artifact using
   `sase artifact read plan:202612/track_card_ownership.md "Need the completed plan before marking it done"`,
   and set `status: done` in that plan's frontmatter at `202612/track_card_ownership.md`
   under the returned plans-repository path. This is the PLAN path shown by the epic
   read, not the outer plan.
5. Run `sase bead read bob-cli-uc.2.1 -r "Need the parent link"` and re-read
   `bob-cli-uc.2`. Its parent link is the **phase** `bob-cli-uc.2`, whose `own-the-page`
   scope is exactly this completed child plan. Verify that scope against
   `plan:202612/track_card.md`, resolve any `sase bead epic-symbols bob-cli-uc.2`
   entries, and close only that parent phase normally with
   `sase bead close bob-cli-uc.2 --note "<verified own-the-page source, acceptance, integration, and completed child plan>"`.
   Do not close the containing epic `bob-cli-uc` or mark `plan:202612/track_card.md`
   done: its waiting land agent owns that, and its later design/acceptance phases remain
   open. If the parent phase is incomplete or ambiguous, leave it open and record the
   concrete blocker there.
6. Finish through `/sase_final`, declaring the documentation and plan-status changes for
   host commit. Closure is not conditional on this turn's resulting commit SHA.
