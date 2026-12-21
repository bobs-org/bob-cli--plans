---
tier: tale
title: Remove the CLEAN and CHORE title leads from chezmoi
goal:
  "Keep #c and #l expanding to their task types without adding Buy or Remove to the
  title."
size: small
proposed_by: bbugyi200.athena.bob-cli-120
proposed_with: codex/gpt-6.3-astra
bead: bob-cli-120
create_time: 2026-12-21 14:29:48
status: wip
---

- **BEAD:**
  [bob-cli-120](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-120/README.md)

# Keep the CLEAN and CHORE shortcuts without inserting title words

For bob-cli-120, typing `#c` or `#l` at the start of a new task should still select
CHORE or CLEAN and leave the title empty. At chezmoi revision `597a9a41`, both settings
are still present. I reproduced the extra words `Buy` and `Remove` with
`bob capture-complete` against the tracked config.

## Change

1. Run
   `sase bead read bob-cli-120 -r "Confirm the approved work and return requirements"`.
   Use `/sase_repo` and
   `sase repo open chezmoi -r "Remove the two capture leads for bob-cli-120"`. Read its
   `AGENTS.md`, check the current diff and confirm which entries remain.
2. In that checkout's `home/dot_config/bob/config.yml`, delete only `CHORE: Buy` and
   `CLEAN: Remove` under `capture.type_leads`. Preserve the six other leads, both
   `capture.type_accelerators` entries and the entire `types` mapping. Leave the Bob
   vault, Bob code, client and test fixtures untouched.

Under `decisions:capture-expands-unique-type-prefixes` and
`decisions:type-accelerators-claim-one-letter`, Bob selects the marker independently of
its title lead. Under `decisions:capture-type-expansion-types-the-lead` and
`decisions:mac-capture-is-a-thin-client`, the client inserts a lead only when Bob
supplies one. The two YAML deletions suffice.

## Verify

- Run `git diff --check` in chezmoi and review the two deletions. Parse the previous and
  edited YAML with `yaml.safe_load`. Remove just these two keys from the previous
  mapping in memory and assert equality with the edited config.
- From bob-cli, export `BOB_CONFIG_FILE` as the absolute path of the edited source. Run
  `bob capture-complete -b tests/fixtures/capture_type_marker -c 2 -f json -- '#c'` with
  each draft below. Inspect `candidates[auto_apply.index]` on each response. The fixture
  keeps these checks away from the live vault.

| Draft | Name  | Accelerator | Replacement | Lead   |
| ----- | ----- | ----------- | ----------- | ------ |
| `#c`  | CHORE | `c`         | `#chore `   | absent |
| `#l`  | CLEAN | `l`         | `#clean `   | absent |
| `#f`  | FIX   | `f`         | `#fix `     | `Fix`  |

## Finish

Use the linked repo's configured after-commit hook in `sase/sase.yml` to run
`chezmoi update -a --force` when the commit lands. Distinguish source verification from
deployment in the report.

After verification, record the required return before closing the sponsoring bead. Use
the actual commit SHA if available or the tracked config URL as evidence.

```sh
sase bead return bob-cli-120 -o done \
  -s 'Removed the CHORE and CLEAN title leads from chezmoi while preserving both shortcuts.' \
  -v 'With updated dotfiles, start separate empty drafts with #c and #l. Expect #chore and #clean without Buy or Remove. #f should still insert Fix.' \
  -e https://github.com/bbugyi200/dotfiles/blob/master/home/dot_config/bob/config.yml
sase bead close bob-cli-120 --note "Verified that only two YAML leads were removed. #c and #l still select CHORE and CLEAN without leads, and #f retains Fix."
```

Use `/sase_final` for the linked chezmoi commit with `bead_action: keep` on that repo.
