---
tier: tale
title: Add an obsoleted-by relation label that frees dependents
goal:
  Linking a task with "obsoleted by" cancels it and frees its dependents instead of
  moving them.
size: small
proposed_by: bbugyi200.apollo.bob-cli-15l
proposed_with: claude/opus
bead: bob-cli-15l
create_time: 2026-12-23 21:14:44
status: wip
---

- **BEAD:**
  [bob-cli-15l](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-15l/README.md)

# Add the "obsoleted by" relation label

## Goal

Add a configured task relation label, `obsoleted by`. Committing "S obsoleted by T"
cancels S and leaves S's dependents alone: they are freed, not handed to T. That is the
difference from `superseded by`, which cancels S and makes its dependents wait on T.

## Findings

Bryan's guess is right: the behavior needs only a chezmoi change. No code changes in
bob-cli, bob-plugins, Mac Capture, or sase-bob.

- `relations.cancel_labels` in chezmoi's `home/dot_config/bob/config.yml` already
  accepts a per-label `dependents: free | move` policy, and `free` is what this task
  asks for.
- I ran the installed `bob` against a scratch vault and a scratch copy of the config
  with the label added:
  - `bob relations list -a` showed `obsoleted by` as `⊘ cancels source`, with no
    `⛓ moves dependents`, and derived the inverse `obsoletes`.
  - `bob task relate -l "obsoleted by" -t dev:new dev:old` cancelled the source and
    unblocked its dependent. The dependent's Depends-On line still named the source, and
    no MOVED line was written. The same command with `superseded by` moved it.
  - Capture's `~~old|"obsoleted by"` and `@old ~new|"obsoleted by"` also cancelled the
    source and moved nothing.
- The Obsidian navigation plugin's own config parser accepts the entry without warnings,
  treats it as non-moving, and derives the same inverse.
- sase-bob reads only a relation's kind and targets, never a label policy.
- The one existing similar label in the vault, the hidden `Obsoletes?`, has a different
  key and is unaffected. Config changes never cancel tasks that are already linked.

## Governing decisions

- `decisions:relation-label-hide-is-suggestions-only`: config, not hiding, turns a
  label's effect on or off.
- `decisions:relation-label-prefs-live-in-per-host-journal`: the journal holds only hide
  and rename events, so an effect label belongs in `config.yml`.
- `decisions:project-cancel-takes-its-work`: when S is a project's `^prj` task, this
  label cancels the project's open work too, like every other cancel label.

No decision or glossary note becomes false, so there is no memory change.

## Changes

### 1. chezmoi: `home/dot_config/bob/config.yml`

Open the linked repo with `sase repo open chezmoi` and append to
`relations.cancel_labels`, after `superseded by`:

```yaml
- label: obsoleted by
  dependents: free
```

Use the long form so the contrast with its neighbors is visible. Add one or two comment
lines above the list on when to use which: `superseded by` when T replaces S, so tasks
waiting on S should wait on T; `obsoleted by` when T makes S unnecessary, so they are
freed.

### 2. bob-cli: `docs/task-relations.md`

The contract page states which labels chezmoi enables, so it would become wrong.

- **CL2 Config**: extend the status line to say chezmoi also enables `obsoleted by`,
  which frees dependents. Add the entry to the YAML sample, and add one sentence on
  choosing between `superseded by` and `obsoleted by`.
- **CP2 Config** and **MD2 Config**: add the entry to the `cancel_labels` block of each
  YAML sample. The MD1 and MD2 status lines list only moving labels and stay correct.

Leave the test fixtures alone. The free policy and the inverse rule already have shared
vectors, and this label adds no new case.

## Verification

1. Run `bob relations list -a` with `BOB_CONFIG_FILE` set to the edited chezmoi file.
   Expect no warnings, an `obsoleted by` row that cancels its source and does not move
   dependents, and the other labels unchanged.
2. In a scratch vault under `$TMPDIR`, never the real vault, run `bob task relate -o`
   with the new label on a source that has one open dependent. Set `BOB_DIR` and
   `BOB_CONFIG_FILE`. The vault must be a Git repo with today's daily note and a copy of
   the Tasks plugin's `data.json`; without those, dependents are not recovered. Expect
   the source `[-]`, the dependent `[ ]` with its Depends-On line unchanged, and no
   MOVED line.
3. Run `just docs-check` in bob-cli. This is a docs-only change there, so the Rust check
   is not needed.

## Landing

- Both repos get a commit through `/sase_final`: `feat(bob): ...` in chezmoi and
  `docs(task-relations): ...` in bob-cli.
- chezmoi's rules require `chezmoi update -a --force` after its commit lands. The commit
  lands after the turn ends, so put that command in the bead return's `-v` line as the
  step that makes the label live on each machine. Do not claim it is deployed.
- Record the return with `sase bead return bob-cli-15l -o done ...`, then close with
  `sase bead close bob-cli-15l --note "<what you verified>"`. Never edit vault files.
