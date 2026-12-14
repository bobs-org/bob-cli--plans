---
tier: tale
title: "Finish Prose Snapshots: one reading task per version, and a fast sheet"
goal:
  A version never gets two reading tasks unless Bryan asks for another copy, the
  Snapshot sheet fills in its numbers within 300 ms on a vault the size of Bryan's, the
  extra reading copies the lander made by mistake are dealt with as Bryan chooses, and
  epic bob-cli-xt is closed.
size: medium
decisions:
  cleanup:
    ask:
      Undo the seven reading copies of your blog post that the lander made by mistake?
    choices:
      undo_all:
        Removes v5 and all seven PDFs, references and tasks; v1 to v4 stay as they were
      keep_one: Keeps v5 and its first reading copy and task; removes the six duplicates
      leave: Nothing is removed for now; seven open tasks stay in sase_blog.md
    default: leave
    why:
      Deleting synced vault files needs your explicit yes, so approving by default must
      not do it.
    answer: leave
proposed_by: bbugyi200.athena.bob-cli-xt.land
proposed_with: claude/opus
bead: bob-cli-xt
decided_by: auto
status: done
---

- **PARENT:**
  [202612/prose_snapshots.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/prose_snapshots.md)
- **BEAD:**
  [bob-cli-xt](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-xt/README.md)
- **AGENTS:**
  - [bbugyi200.athena.bob-cli-xt.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-xt.land.md)
- **COMMITS:**
  - [22e43ec](https://github.com/bobs-org/bob-plugins/commit/22e43ec87696003f3328d43f1856f16899df8beb)
    — test(snapshots): time the Snapshot sheet against a full-size library

# Finish Prose Snapshots and close bob-cli-xt

## First: a mistake on the live vault

While timing previews, the land agent ran `bob ref create sase_blog_contents -f -n`
seven times on the live vault on 2026-12-14, between 11:24 and 11:26. It took `-n` for a
dry run. There, `-n` means `--no-audio`, and dry run is `-d`, so every run wrote:

- version v5 of the post, `2026-12-14_1124--c2e5f9a402d0`
- seven reading copies of that same text: `ref/notes/sase_blog_contents_261214.md` and
  `__v2` to `__v7`, with their PDFs and saved sources
- seven open tasks in `sase_blog.md`, `^ref-sase-blog-contents-261214` and `-v2` to
  `-v7`

All of it is in 15 pushed commits, `ae895f50a` to `62c7b0d23`. The commit before them is
`0e9e07e9e`. The post itself didn't change, and the commits hold nothing else. The
copies also moved where the next reading task would go by default, from
`sase_blog_v1_draft` to `sase_blog`.

Nothing has been removed yet, because the files are synced to every host and removing
them is Bryan's call. The lander recommends `undo_all`: the first new version was his to
make, and none of his own work is in these files. The default is still `leave`, because
this plan can be approved without anyone reading it.

## What the review found

The epic works and looks right. The plugin tests pass, and the live end-to-end script
passes 33 of 33 checks with the latest plugin code. Three things are left:

| Gap                                                      | Evidence                                                                                         |
| -------------------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| Two processes can file two reading tasks for one version | Reproduced in a scratch vault: `post_261214` and `post_261214__v2` were both filed, without `-a` |
| The sheet's numbers take over a second                   | 1,291 ms median on a clone of the live vault; the budget is 300 ms                               |
| A required test is missing                               | Nothing covers a saved version that doesn't read back correctly                                  |

## Governing decisions

- `decisions:prose-snapshots-are-archive-first`: kept text is never edited or deleted by
  bob. Step 4 is a one-time manual cleanup. Add no delete command.
- `decisions:reference-parent-is-projected-eagerly`: a reference's `parent:` always
  names the note that holds its reading task. Step 2 relies on this.
- `decisions:references-are-ingested-at-birth` and
  `decisions:reference-ids-follow-file-stems`: filing and naming stay as they are.
- `decisions:bob-cli-releases-ride-a-daily-train`: no version or `CHANGELOG.md` edits.
  No contract breaks, so no `!`.

No memory note changes.

## Step 1: one reading task per version

In `src/native/prose/snapshot_write.rs`, `finish_reading_copy` looks for an existing
copy, then takes the per-version lock, then prints. If another process files its copy
between the look and the lock, the second one prints again.

- After taking the lock, and unless `-a` was given, read the note's history again and
  repeat both checks: an attached reading copy, and a queued one or one made on another
  host. Report `exists`, `queued` or `elsewhere` and stop.
- Don't take the note lock for this. Match the version by id, because numbers can shift.

Tests in `tests/cli/prose_snapshot.rs`:

- **Finished while waiting.** Run an unchanged `-w` with a stub `git` first on `PATH`.
  On its first call the stub puts a matching reference and `code.json` in place, then
  runs the real git. Bob calls git between reading the history and taking the lock, so
  this hits the gap every time. Expect `exists`, with the renderers pointed at missing
  programs. Check that the test fails without the fix.
- **Still printing.** Process A prints with a stub pandoc that waits for a file. Process
  B gets `busy` and exits 1. Let A finish, and a third run reports the existing copy.

## Step 2: numbers within 300 ms

With changed text, `bob prose snapshot NOTE` builds the full reference index twice. Each
build takes about half a second on the live library.

| Run, on a clone of the live vault                         | Median   |
| --------------------------------------------------------- | -------- |
| Preview, as the sheet runs it                             | 1,291 ms |
| The same with `-P`, so no search for the last task's home | 736 ms   |
| Preview with `-m`                                         | 19 ms    |

- **Where the task goes.** `latest_prose_reading_parent` in
  `src/native/highlights_ref/create.rs` builds the whole index to find one note. The
  history scan already knows this note's reading copies, in time order. Take the newest
  one that isn't superseded, read that one reference, and use its `parent:`. Keep the
  fallback when that home is closed, and its warning.
- **The preview.** It also builds the index to plan a same-day name it never reports.
  Skip that for the preview only. It must still report `invalid_parent`,
  `missing_parent` and a note that can't be projected.
- **The write.** It keeps today's naming and builds the index at most once.
- The JSON shape doesn't change. Plain `bob ref create` keeps its behavior.

Tests and proof:

- Guard it without a clock: a test-only counter of index builds shows none for a preview
  and at most one for a write.
- On an isolated clone of the vault, with the post edited there, the preview is within
  300 ms at p95. A default `-w` is at most 200 ms slower than `bob ref create -f` on
  that clone. Record both in the close note.
- At `0e9e07e9e` the preview still names `sase_blog_v1_draft.md` as the task's home.
- `scripts/obsidian-prose-snapshots-e2e.cjs` in `bob-plugins` checks the same 300 ms
  budget, but on a nearly empty vault. Seed about 1,500 small reference notes so the
  check means something, update its section in `docs/develop/validation.md`, and run it
  live against the newly built bob.

**Safety.** Run every timing against a clone, never the live vault. Use
`git clone --shared --no-checkout`, leave out `lib/` and `img/`, and point `origin` at a
local bare repository. Set `BOB_DIR`, `HOME`, `XDG_STATE_HOME`, `XDG_CACHE_HOME`,
`BOB_CONFIG_FILE` and `BOB_VAULT_SYNC_LOCK_FILE` to scratch paths, and set
`BOB_REF_JOBS_KICK=off`. Check each flag with `--help` before using it.

## Step 3: the missing store test

In `src/native/prose/snapshots.rs`, use the `publish_with` checkpoint to change the
staged `original.md` before the read-back. Expect an error and no visible version.

## Step 4: clean up the live vault

Read `obsidian.md` with `/sase_memory_read` first.

> [!decision] cleanup = undo_all Remove everything the 15 commits added. Afterwards
> `bob prose snapshots sase_blog_contents` lists v1 to v4, plus anything Bryan has made
> since, and the seven tasks are gone from `sase_blog.md`.

> [!decision] cleanup = keep_one Keep v5, `sase_blog_contents_261214` and its task.
> Remove `__v2` to `__v7` with their PDFs, saved sources and tasks. If
> `sase_blog_v1_draft` is still open, move the remaining task there with
> `bob ref reparent`, previewing with `-d` first. That is where the post's earlier
> reading tasks went.

> [!decision] cleanup = leave Change nothing in the vault. Put the mistake at the top of
> the final message: what was made, that it is still there, and that Bryan can reply
> "undo all" or "keep one". Include the steps below so whoever does it needs no other
> context.

For a removal Bryan chose:

1. Check that Bryan hasn't used a copy. Its reference, PDF and saved source must be the
   same as in `62c7b0d23` in the current commit, and have no uncommitted edits. Its line
   in `sase_blog.md` must still be open and unedited. Keep any copy that fails this,
   with its task and v5, and report it.
2. Hold the vault sync lock. For `undo_all`, start from
   `git revert --no-commit 0e9e07e9e..62c7b0d23`. If it conflicts, or for `keep_one`,
   abort and remove the listed files and lines by hand.
3. Before committing, check that the change touches only files the 15 commits touched,
   and that `sase_blog_contents.md` isn't among them. Make one commit, release the lock,
   and run the normal vault sync.
4. Confirm that the removed files are gone on athena, apollo and the Mac, and that
   `bob ref doctor` has no new findings. If a host is offline, say so and go on.

## Step 5: verify and close the epic

1. `bob-cli`: run `just check`. Run `just docs-gen` and `just docs-check` if docs or
   help changed. Don't run `just check-full`.
2. `bob-plugins`: open it with `/sase_repo` and read its `AGENTS.md`. Run `npm ci` if
   asked, then `npm test` and `npm run docs:check`, then `bob plugins sync`. Never pass
   `-F`.
3. Run `sase bead epic-symbols bob-cli-xt`. It listed nothing at review time. Resolve or
   re-key anything it lists now.
4. Close the epic. Don't wait for this work's commit, push or CI:

   ```bash
   sase bead close bob-cli-xt --note "<verification>"
   ```

   In the note, give the two test results, the measured times, how `cleanup` went, and
   the follow-up outcomes already on the bead: `bob-cli-s2` got a +1, `bob-cli-y4` and
   `bob-cli-y5` were filed, and the xt.10 proposal was declined as already done. Never
   use `--force` just to make the close succeed.

5. Run `just symvision` if the repository has that recipe. It had none at review time.
6. Set `status: done` in the frontmatter of the epic's plan file, at the PLAN path shown
   by `sase bead read bob-cli-xt`. The epic has no parent bead.
7. Tell Bryan that each host needs a `just install` once this commit lands before the
   faster sheet and the duplicate fix reach it.

## Not doing

- Giving a second queued PDF on the same day its own name. That is `bob-cli-y5`.
- Settled reads for other commands. That is `bob-cli-y4`.
- A command that deletes versions.
