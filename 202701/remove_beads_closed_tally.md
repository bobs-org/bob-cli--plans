---
tier: tale
title: Remove the "Beads closed" tally
goal:
  Daily and period notes, the Stats page, and overnight collection no longer include
  Beads closed.
size: small
proposed_by: bbugyi200.apollo.bob-cli-1bu
proposed_with: claude/opus
bead: bob-cli-1bu
create_time: 2027-01-01 15:10:17
status: wip
---

- **BEAD:**
  [bob-cli-1bu](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-1bu/README.md)

# Remove the "Beads closed" tally

- **Request:** Bob task `bob.md#^rm-beads-closed-tally`, bead `bob-cli-1bu`
- **Repo changed:** `chezmoi` only, one file: `home/dot_config/bob/config.yml`

## What changes for Bryan

The tinted band on day, week, quarter, and year notes shows Commits, Plans, and Beads
opened. Beads closed is gone from that band, from the Yesterday line on today's note,
and from the Stats page. Bob stops collecting it overnight. The Yesterday line reads
`21 beads opened` instead of `21 opened`, because no second "Beads" label is left to
share the word with.

## Why this is a config change

The tally exists only as an entry in `stats.numbers`. bob-cli, bob-plugins, and Bob Mac
Capture have no built-in knowledge of it; in bob-plugins the name appears only in test
fixtures, previews, and one comment.

I ran the current `bob` on apollo with a temporary copy of the config without the entry:

| Read-only check                     | Result                                                       |
| ----------------------------------- | ------------------------------------------------------------ |
| `bob stats show -a -r 7d -f json`   | `commits`, `plans`, `beads_opened`; no `beads_closed` metric |
| `bob periods show 2026-W53 -f json` | The same three                                               |
| `bob stats collect -n -f json`      | `ok: true`; collects only those three                        |

None of them printed a config error.

## Steps

1. **Edit the config.** Open `chezmoi` with `/sase_repo`, read its `AGENTS.md` as told,
   and bring the checkout up to date with `origin/master`. Delete this entry from
   `stats.numbers` in `home/dot_config/bob/config.yml`:

   ```yaml
   - id: beads_closed
     label: Beads closed
     from: beads
     value: /closed
     since: 2026-12-16
   ```

   Keep the `beads` source, because Beads opened still uses it. Keep every other entry
   as found, including any `capacity` tally (see "Overlap with dev-54.1").

2. **Check before landing.** Point `BOB_CONFIG_FILE` at the edited file and repeat the
   three commands in the table above. `beads_closed` must be absent, every other
   configured tally must still be there, and there must be no new warnings. These are
   read-only and independent, so run them at the same time.

3. **Tell dev-54.1.** Add one note to bead `dev-54.1` saying that Beads closed was
   removed on purpose under `bob-cli-1bu` and must not be restored.

4. **Land, then deploy.** The config reaches a machine only through
   `chezmoi update -a --force`, which needs the commit on `origin/master` first. Use
   `/sase_monitor` with a `--next` prompt to continue after `/sase_final` lands the
   commit, as the `/crontab` skill does. The continuation then runs that command on
   apollo, athena, and hypnos at the same time (the last two over SSH).
   - athena matters most: it does the overnight collection.
   - hypnos is the Mac that draws the band, and it may be asleep. If it cannot be
     reached, say so in the return. It picks up the change at its next `chezmoi update`.

5. **Verify the deployed result.** On each updated machine, `beads_closed` is absent
   from `~/.config/bob/config.yml`. On athena, `bob stats collect -n -f json` reports
   `ok: true` and no `beads_closed`.

6. **Close out.** Record `sase bead return bob-cli-1bu -o done …` with the chezmoi
   commit SHA as evidence, then close `bob-cli-1bu` with a note of what was verified.
   Bryan's check: reload Obsidian and open `2026/20261229`; the band has no Beads closed
   cell.

No Rust or plugin code changes, so no build or test suite is needed.

## Overlap with dev-54.1

Phase `dev-54.1.7` is in progress and adds a `capacity` tally to this same list. Its
plan expects "the four earlier tallies" to stay. The two edits touch different entries,
so either order works:

- If capacity has landed first, delete only the Beads closed entry.
- If it has not, its agent will find three counts instead of four. The note in step 3
  explains why.

On a merge conflict, keep the capacity entry and drop Beads closed.

## What stays

- **Numbers already saved.** 16 daily notes, starting with December 16, hold a
  `beads_closed` property. This task forbids agents from editing vault files, and the
  values are harmless history. They still appear under the folded Properties row, where
  they become editable because Bob no longer owns them. Restoring the config entry would
  bring the whole history back.
- **The `closed` count in `sase bob stats`.** It is part of that command's output. Bob
  just stops reading it.
- **Test fixtures, docs, and the Daily Tally glossary term.** They use bead counts as
  examples and stay correct.
