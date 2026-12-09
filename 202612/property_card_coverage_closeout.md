---
tier: tale
title: Complete the coverage guard and land bob-cli-w4
goal:
  Classify deferred Prose and Notebook settings, regenerate decision docs, verify, and
  close bob-cli-w4.
size: small
proposed_by: bbugyi200.apollo.bob-cli-w4.land
proposed_with: codex/gpt-6-astra
bead: bob-cli-w4
status: done
---

- **PARENT:**
  [202612/property_card_editor_completeness.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/property_card_editor_completeness.md)
- **BEAD:**
  [bob-cli-w4](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-w4/README.md)
- **AGENTS:**
  - [bbugyi200.apollo.bob-cli-w4.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-w4.land.md)
- **COMMITS:**
  - [d7b490e](https://github.com/bobs-org/bob-cli--plans/commit/d7b490efc4c2471a6f381a87aa55022854db602e)
    — chore(plans): mark property-card coverage epic and closeout done

# Complete the coverage guard and land bob-cli-w4

Finish two omissions from epic `bob-cli-w4`, then close that epic in this same coding
turn. The approved parent plan is `plan:202612/property_card_editor_completeness.md`.
This tale needs one coding agent; it has no separate land agent. It must not wait for
its own commit, push, SHA, or CI result before closing the epic.

## Verified landing baseline

The lander read the epic and all four closed phases and every note, the approved plan,
governing decisions, and the implementation commits. Plugin commits `4690a5e1` and
`0d01a738` implement Number-only bounds, status Default suppression, Choices-only
initial choices, migration teaching, capability-gated plain `n`, choice-to-owning-field
resolution, stage checkbox diffs, preview, and hints. The three focused
kind-gating/numbered/header suites passed 66 tests on `0d01a738`, and
`npm run build:check` passed. Phase .2 already reported the full unit/performance suites
and deployment passing. No plugin modification is needed for this tale.

CLI `965e61c3` added the coverage guard, production-consumed album/choice key
inventories, and the album `walk_by` Card role. `e19d7dcb` updated the numbered sections
recipe. `a77f43fa` added the accepted coverage decision. The lander checked both
repositories' history from epic creation (2026-12-09 13:12 UTC), including the period
before the first epic commit. The only unrelated CLI commit was `3e99c5f8`, a
Control-Shift-Return help correction in `docs/reference/mac-capture/index.md`; it does
not overlap this feature. There were no unrelated intervening plugin commits. CLI
origin/master was `a77f43fa`. The plugin Property Editor already groups Card rows and
hands album-owned rows to the album editor; Mac Capture has no props-role consumer. Its
intervening `481b3fd3` changes the copy-text key and has no integration dependency here.
The lander's focused Rust coverage test passed, demonstrating that the current guard is
green despite the omitted legacy families described below.

The approved decisions remain final: coverage guard now; plain `n`; selected choices
resolve to their field; deferred backend work remains deferred; the coverage decision
was authorized and has been written. Do not reopen those choices or implement the seven
backend follow-ups from the original plan.

## 1. Include the explicitly deferred Prose and Notebook settings

In `src/native/props/editor_coverage.rs`, `families()` currently includes only
album/record-declaration/field/choice families and Area, Project, and Reference
settings. `prose-notebook-contracts` occurs only in `FOLLOW_UPS`; no actual key is
classified against it. The original phase `coverage-parity-test`, seed classifications
step 4, explicitly requires Prose and Notebook settings to be
`Deferred("prose-notebook-contracts")` until their typed contracts exist.

Add explicit legacy setting families and classifications for the existing authored
settings:

- Prose: `title`, `summary`, `parent`, `section_numbers`.
- Notebook: `summary`, `parent`.

Use `Deferred("prose-notebook-contracts")` for those current gaps. A generic Property
Editor `prop.set` route is not the species-specific typed settings contract promised by
this decision. The Prose numbering command exists, but it does not provide the missing
validated settings transaction with dry-run and exact inverse; do not claim an accepted
album/props op for it.

Keep these legacy inventories explicit and documented while there is no
`settings::for_kind` contract for either species; they must be enumerated by
`families()` and checked by the existing exactly-one, no-stale-entry, and deferred slug
checks. Keep the authoritative production-backed inventories for the other families.
Explain this legacy inventory boundary in the module so adding a contract later means
replacing that inventory with the contract's keys. Do not add empty production settings
contracts solely to satisfy the test.

Evidence for the current keys and routes:

- `src/native/prose/marker.rs::parse_options` / `parse_section_numbers` reads `title`
  and `section_numbers`; `src/native/prose/summary.rs::read_note_summary` reads
  `summary`.
- `src/native/notebooks/snapshot.rs` reads `parent` and `summary` for the note graph;
  the Prose and Notebook cards use these ancestry/scope values.
- In linked bob-plugins, `249l-plugin-prose-note-card-model.js` and
  `249n-plugin-prose-note-card-host.js` show the title, summary, ancestry and
  section-numbering routes. `249g-plugin-notebook-card-model.js` and
  `249i-plugin-notebook-card-host.js` show the Notebook scope and parent routes. Open
  this repo with `/sase_repo` only if additional source inspection is needed.
- Notebook's displayed title is opening H1, then alias/stem; it is not an authored
  Notebook `title:` setting. Generic `created`, `aliases`, `tags`, and `template` remain
  generic, and generated extraction metadata is not a new authored setting. Document
  exclusions rather than expanding this into a fourteen-species audit.

Verify that the guard fails if one of these classifications is removed and passes when
restored. Prefer a small semantic assertion that these two families are actually
included so dropping a whole legacy family cannot silently erase coverage. Keep the
existing accepted-op checks and role behavior intact.

## 2. Regenerate the decision documentation and verify

The lander ran `npm run docs:check` in bob-plugins against CLI `a77f43fa`. Lint passed,
but generated drift failed with:

```text
out of date: docs/develop/decisions.md (run just docs-gen)
```

The new decision was published by phase .4 without regenerating that derived page. Read
the `docs.md` reference memory through `/sase_memory_read`, run `just docs-gen`, and
inspect the generated diff. Include the new accepted coverage decision in
`docs/develop/decisions.md`. Do not hand-edit memory or the generated decision page, and
do not change Cargo.toml versions or CHANGELOG.md.

Run the focused coverage test, `just check`, and `just docs-check`. Use
`sase tool run check` for the canonical `just check` when the named tool is available;
follow `/sase_monitor` if it escalates. Do not run `just check-full`. A passing
`just check` with an unrelated `check-full` failure is infrastructure work, not
unfinished epic work. No new backend ops, capabilities, plugin runtime changes, vault
writes, or memory revisions are part of this tale.

## 3. Finish the epic landing in the coding turn

After verification, reread `bob-cli-w4` and all descendants with `sase bead read` and
read its linked plan via `sase artifact read`. Check for any new notes or post-audit
commits and resolve feature integration if needed. Reconfirm all named phases are
complete and the linked plan requirements are met. Carry the lander's follow-up triage
into the final close note; it is already recorded on the epic:

- `bob-cli-w4.1` note #1 is the only proposed follow-up. Its taskLinks timing failures
  duplicate `bob-cli-pg`; the lander appended attributed evidence there. No duplicate
  task or additional independent-reproduction +1 was needed.
- Its legacy synthetic editor cursor 7.39 ms > 6.5 ms is distinct from `bob-cli-vq`
  (expanded host normalization) and `bob-cli-um` (closed expanded 34.5 ms ceiling).
  Those duplicate mappings were declined. New task `bob-cli-w5` records this separate
  investigation and the passing lander serial rerun, with related links to both
  neighbors. It is unrelated to this epic and must not block its close.
- The original plan's seven backend/editor feature areas remain explicitly deferred;
  this tale records existing legacy coverage, not their implementation.

If the approved tale has its own open plan bead under `bob-cli-w4`, finish and close
that assigned tale bead normally once steps 1–2 and the verification above are done,
before closing the containing epic. Mark the tale's own plan done as appropriate. This
avoids trying to close an epic while its completing descendant is still open; do not
defer this to a post-commit finalizer.

Then perform these concrete closeout actions:

1. Run `sase bead epic-symbols bob-cli-w4`. It was empty at the landing audit. Resolve
   every current entry by wiring it, privatizing it, adding an appropriate non-test
   pragma, or deleting it under the Symvision policy. Re-key an entry only to a
   still-open later bead that actually needs it. Do not leave entries keyed to the epic
   or its closed phases.
2. Close normally with `sase bead close bob-cli-w4 --note "<verification>"`. The
   concrete note must cover the four audited phases and their notes, the selected
   decisions, the two repairs in this tale, relevant commit-drift review, passing
   checks, and every follow-up outcome listed above. If closure reports leftover
   symbols, resolve them and retry. If a named phase is unfinished, finish or reopen it.
   Never use `--force` merely to make closure succeed, and never use `--force` to
   advance successful nested landing. Cancellation or supersession may use force only
   for a deliberate documented abandonment with `--reason` and
   `--resolution canceled|superseded`.
3. Run `just symvision` if the recipe is available; if absent, record that fact.
4. Open the plans sidecar with `/sase_repo`, use its returned path, and set
   `status: done` in the frontmatter of `202612/property_card_editor_completeness.md`,
   the file resolved by `plan:202612/property_card_editor_completeness.md`. Keep other
   frontmatter.
5. Run `sase bead read bob-cli-w4 -r "Need the parent link"` after closing. This epic
   has no parent bead as audited on 2026-12-09, so no ancestor closure is expected. If a
   parent was newly attached, follow the user's parent rules: close only a verified
   parent phase normally; for a parent plan recheck its prior landing notes, every
   descendant and note, linked-plan readiness, and drift before retiring its symbols,
   closing normally, checking Symvision and marking its plan done. Repeat only for fully
   complete direct plan ancestors; stop and note the blocker on the first incomplete or
   ambiguous parent.

Finish with `/sase_final` so all changed repositories, including the plans sidecar, are
committed by the host. The closeout is complete before that commit; there is no
dependency on a SHA that this very turn has yet to create.

## Governing decisions

- `decisions:card-editors-cover-authored-type-fields`: record every scoped authored
  setting's route, preserving the approved legacy deferral boundary.
- `decisions:prose-notes-are-owned-prose`: Prose is the canonical species; keep legacy
  article spellings and wire compatibility.
- `decisions:album-tracks-are-stored-projections`: keep `bob albums sync` as the only
  track writer; this tale does not change the numbered control.
- `decisions:reference-parent-is-projected-eagerly`: keep the existing reference parent
  Identity classification and reparent route intact.
- `decisions:vault-root-is-path-canonical` and
  `decisions:bank-hub-is-path-canonical-never-area`: do not add fake settings contracts
  or note types to the path-owned hubs while completing coverage.
- `decisions:bob-cli-releases-ride-a-daily-train`: leave versions and the changelog to
  the release train. No CLI or JSON contract break is needed.
- `decisions:decision-rules-are-read-at-planning-time`: this plan follows the roster and
  relevant decisions read by the lander.
