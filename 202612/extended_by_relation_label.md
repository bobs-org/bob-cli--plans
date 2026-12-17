---
tier: tale
title: Enable the “extended by” task relation
goal:
  Committing “extended by” completes the source after transferring eligible open
  dependents to the target, including a task created in the same capture.
size: small
proposed_by: bbugyi200.apollo.jl
proposed_with: codex/gpt-6.3-astra
create_time: 2026-12-17 08:09:10
status: wip
---

# Complete E2 and move its dependents to E3 with “extended by”

## Outcome

For `bob.md#^extended-by-relation-label`, let Bryan create E3 and finish E2 in one
capture. In the attached example E2 has a satisfied prerequisite and blocks a separate
integration task. After `E3 @work ~~work:e2|"extended by"`, E2 is Done, E3 is open, and
integration still waits, now on E3. E2 keeps its own prerequisite and history. The
example uses synthetic task IDs. Leave the vault and the tracking task untouched.

## Enable the existing policy

1. Use `/sase_repo` to open `chezmoi` and read its `AGENTS.md`. In
   `home/dot_config/bob/config.yml`, append this mapping immediately after `verified by`
   under `relations.complete_labels`, preserving the other entries.

   ```yaml
   - label: extended by
     dependents: move
   ```

   A bare string would free dependents. Register only the forward phrase.
   `src/native/config/relations.rs` already combines completion and movement, Obsidian
   reads the same policy, and `src/native/task_relations/inverse.rs` already derives
   “extends”. A read-only trial with the proposed YAML confirmed both flags in the
   catalog and capture parser. Keep Bob's empty defaults, clients, grammar and JSON
   contracts unchanged.

2. In `docs/task-relations.md` update §18 CP2 and §23's introduction, MD2 and YAML to
   match the managed list. Show the reverse capture above in CP3 and explain why `~~`
   makes the existing E2 the source. Distinguish the managed mappings from bare-string
   examples. Only an explicit add or relabel into the policy triggers it. Preserve §23's
   eligibility, cycle, already-closed and unchanged-edge rules. No migration or replay.

## Prove the handoff

- In `tests/cli/capture/relations_dependents.rs` add a focused temporary-vault case
  combining the existing moving completion and reverse new-target cases. Supply the
  mapping in the fixture. Give E2 a closed prerequisite and put the blocked integration
  task in a second note. Reuse `capture_json` to compare dry run and commit and prove
  the preview leaves the vault byte-identical.
- Assert one `relation_completes` entry for E2 with the dependent moved to E3's minted
  ID. Check E2's completion, LINKS, retained prerequisite and MOVED record, E3's open
  status and BLOCKS mirror, and integration's new Depends-On link and derived field. It
  stays Blocked without an unblocked stamp or successor offer. Verify a clean reconcile
  dry run.
- Run `cargo test --test cli relations_dependents`, `just docs-check` and `just check`.
  Follow the docs memory and open any needed mounted sources through `/sase_repo`.

## Check the actual configuration and apply it

Point `BOB_CONFIG_FILE` at the edited chezmoi source. Run
`bob relations list -a -q "extended by" -f json` and
`bob capture-parse -f json -- 'E3 @work ~~work:e2|"extended by"'`. Require one matching
catalog entry even at zero uses, inverse `extends`, and both `completes_source` and
`moves_dependents` true on the entry and label span. Parsing `extends` alone as the
label must set neither flag.

Commit both repositories through SASE. Arrange the chezmoi-required
`chezmoi update -a --force` after the commit lands, then repeat the two read-only checks
with the default config. Use a post-finalization monitor with explicit commit
declarations if the host commits at turn end.

## Governing decisions

- `decisions:task-deps-are-depends-on-links` and `decisions:unblocked-tasks-are-offered`
  govern dependency ownership and recovery. Moving the edge before Done keeps
  integration out of recovery.
- `decisions:relation-equals-alias-and-flips` and
  `decisions:mac-capture-is-a-thin-client` preserve direction and Bob's authority over
  capture.
- `decisions:relation-label-hide-is-suggestions-only` and
  `decisions:relation-label-prefs-live-in-per-host-journal` keep preference history
  independent of effect configuration.
