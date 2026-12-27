---
tier: tale
title: Rename "The Goal" drawers to "Goals" across the vault
goal:
  Every task drawer titled "The Goal" in the Bob vault is titled "Goals", in one
  bob-made commit, with nothing else changed.
size: small
expect_commit: false
proposed_by: bbugyi200.apollo.bob-cli-18u
proposed_with: claude/opus
bead: bob-cli-18u
create_time: 2026-12-27 11:29:35
status: wip
---

- **BEAD:**
  [bob-cli-18u](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-18u/README.md)

# Rename "The Goal" drawers to "Goals" across the vault

## Summary

Bryan's guess was right: `bob task rename-drawer` already covers this. No bob code
changes. The work is one run of the existing command, plus checks before and after:

```bash
bob task rename-drawer 'The Goal' 'Goals' -a
```

**Approving this plan authorizes that one command to write to the vault.** The bead says
never to edit vault files, so the agent makes no hand edits and runs no other command
that writes notes. `expect_commit` is false because the only commit is the one bob makes
in the vault; the bob-cli repo does not change.

## What the dry run shows

A dry run on 2026-12-27 (it takes no lock and writes nothing) planned 17 renames in 6
notes: 3 open tasks, 4 closed, 10 archived.

| Note                    | Tasks                                                                                                                           |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| `bob.md`                | `^q-area-to-root`                                                                                                               |
| `sase.md`               | `^sase-telegram-for-all` (open), `^strip-research-name` (open), `^bead-change-agent-nudges`                                     |
| `sase_bob.md`           | `^attach-existing-bead` (open, the one in the screenshot), `^auto-agent-task-link`, `^bob-task-link-mirroring`                  |
| `done/bob_done.md`      | `^snoozed-tasks`, `^album-nbook-prose-file-cmpl`, `^zettel-albums`, `^flagged-bank-row-groups`, `^snooze-chip-and-review-badge` |
| `done/sase_bob_done.md` | `^configured-default-model`, `^bob-bead-task-field`, `^on-apollo`                                                               |
| `done/sase_done.md`     | `^coders-must-commit-or-var`, `^pretty-sase-text-vars`                                                                          |

- **Nothing is missed.** A plain text search finds the same 17 bold `The Goal` headers
  in live and archived notes.
- **No side cases.** There are 0 merges, refusals, project sections, link repairs and
  template hits. No task has a `Goals` drawer yet, so nothing can be combined by
  accident.
- **Nothing recreates the old name.** The bob config, `bob-plugins`, `chezmoi`,
  `bob-mac-capture` and `sase-bob` only mention it in test fixtures and doc examples,
  which stay as they are.

The new title is stored exactly as typed, in bold
(`decisions:drawers-keep-their-names`), and each drawer keeps its place and its notes
(`decisions:task-block-anatomy`).

## Steps

1. **Preview again.** Run `bob task rename-drawer 'The Goal' 'Goals' -f json`. Tasks may
   have been added, archived or edited since, so the count may differ a little. Continue
   if every change is a `The Goal` drawer and `merges`, `refused`, `template_hits`,
   `unresolved_links` and `io_errors` are all empty or 0. Otherwise stop and ask Bryan
   through `/sase_questions`, showing the difference.
2. **Check sync.** `bob vault-sync status --json` should show no `last_error` and no
   `open_conflicts`. If it does not, stop and report it.
3. **Apply once.** Run the command with `-a -f json` and keep the output. Bob takes the
   vault lock, syncs, plans again, writes, verifies, commits and syncs. If it fails,
   report the error and do not fix notes by hand.
4. **Verify**, all read-only:
   - The same preview now reports 0 changes.
   - The reverse preview, `bob task rename-drawer 'Goals' 'The Goal' -f json`, lists as
     many drawers as step 3 renamed. Never apply it.
   - The vault commit, `bob task rename-drawer: THE GOAL → Goals (N notes)`, changes
     only drawer header lines: one removed and one added for each drawer.
   - `bob vault-sync status --json` is still clean and the commit is pushed.
5. **Close the bead.** Record the return, then close:

   ```bash
   sase bead return bob-cli-18u -o done \
     -s 'Renamed every "The Goal" drawer to "Goals" with bob task rename-drawer' \
     -v 'Open sase_bob.md at ^attach-existing-bead: its drawer now reads Goals' \
     -e <vault commit SHA>
   sase bead close bob-cli-18u --note "<what was verified>"
   ```

   If the vault SHA is not accepted as evidence, use `-n` with the SHA and commit
   subject in the reason.

No test run is needed because no code changes; the existing rename tests already cover
apply, rerun and refusal.

## Side effects

- **Three running agents may get a short note.** `sase-25a`, `sase-25o` and `sase-25r`
  work on the three open tasks. SASE mirrors task text to their beads, and a new drawer
  title counts as a section change. Their instructions do not change.
- **Closed beads keep the old heading** in their copied task text.

## Left alone

- `- THE GOAL: Make it clear…` under the Tailnet to Fleet task in `bob.md`. It is a
  one-line note, not a drawer.
- `## Goals` headings in old daily notes, and the saved copies under `_conflicts/`.

## Undo

Running the rename the other way with `-a` restores the old title, as long as no new
`Goals` drawer has been added since.
