---
tier: tale
title: Number the SASE Blog Zettel Status track pages
goal:
  Every Status track page of the SASE Blog Zettel album (anchor included) carries the
  same page-local section numbers as its Section pages, written by bob albums sync.
size: small
proposed_by: bbugyi200.athena.1lg
proposed_with: claude/opus
create_time: 2026-12-09 07:25:48
status: wip
---

# Number the SASE Blog Zettel Status track pages

Task: `^fix-missing-track-sect-nums` in `~/bob/bob.md` — "Fix missing section numbers in
status (e.g. anchor) track note!" The screenshot shows
`sase_blog_zettel/tracks/status/anchor.md`, where the first record heading reads
`## Mayor vs Cockpit`. On every Section track page, the same record headings read
`## 1. …`, `## 5. Mayor vs Cockpit`, and so on.

## Root cause (verified at planning time)

1. **Numbering is a per-field opt-in, and Status never opted in.** Track numbering (epic
   `bob-cli-va`, `docs/records.md` → "Numbered track sections") applies only to pages of
   a Choices field whose schema carries `numbered: true`. The 2026-12-07 rollout (vault
   commit `81482816e`, `albums: update sase_blog_zettel.md (field.set section)`) set it
   on `record.fields.section` only, and its report said "Status track pages were not
   touched." Today `bob albums list -f json` reports
   `tracks.fields[status].numbered = false` and `[section].numbered = true`. The
   renderer works as designed, so bob-cli needs no code change.
2. **The example page is also hand-edited, so sync would skip it anyway.**
   `bob albums sync -d -f json` classifies `sase_blog_zettel/tracks/status/anchor.md` as
   `edited`. Mac vault commit `3eb810b5a` (2026-12-09 07:12, three minutes after the
   screenshot) deleted one blank line after the first record's last Notes bullet, just
   before `## SASE Is a Meta-Harness`. Sync never overwrites an `edited` page
   (`album_track_edited`), so turning numbering on alone would leave **this exact page**
   unnumbered. It must be regenerated first.

Baseline at planning time: 21 zettel track pages: 3 `current`, 17 `stale` (record edits
since the last sync, the normal stale window), and 1 `edited` (anchor). Status counts:
anchor 20, fold 51, cut 3; seed, placed, and later are empty. No zettel title starts
with a digit, so no `1\.`-style title escapes are expected.

## Interpretation (stated so review can redirect)

"Section numbers" means the same page-local, prose-style numbers that every numbered
track page already carries. Status is a flat field, so each Status page is a leaf, and
its records number `## 1.` … `## N.` in the page's existing order. Anchor will read
`## 1. Mayor vs Cockpit`, `## 2. SASE Is a Meta-Harness`, … `## 20. …`.

Rejected alternative: printing each zettel's position in the Section outline (e.g.
`2.5 Mayor vs Cockpit`) on Status pages. That number does not exist anywhere today,
because Section pages number page-locally (Mayor vs Cockpit is `5.` on `section/what.md`
and appears on no other numbered page). It would need a new album-wide numbering rule
spanning the renderer, PDF editions, Track Card de-numbering, and docs. That is a
bob-cli epic, not a fix. If that is what was meant, reject this plan with that feedback.

## Governing decisions

- `decisions:album-tracks-are-stored-projections`: `bob albums sync` is the only writer
  of track pages. Never hand-write or hand-patch anything under
  `sase_blog_zettel/tracks/`. Regenerating an `edited` page follows the documented
  recovery: delete the page, then sync. This is the same thing the Track Card's
  **Restore** button does.
- `decisions:album-subtracks-nest-by-choice-parent`: Status has no outline, so only the
  leaf rule applies. Nothing moves and no record is edited.
- `decisions:bob-cli-releases-ride-a-daily-train`: there is no bob-cli change, so
  nothing ships, and `Cargo.toml` and `CHANGELOG.md` stay untouched.

## Steps

All changes are to the Bob vault (`~/bob`) and go only through the installed `bob` CLI,
which already reports `album_track_numbers_v1`. Do not edit or commit anything in the
bob-cli repository.

### 1. Preflight (read-only)

- `git -C ~/bob status --short` is clean. `bob vault-sync status --json` shows local SHA
  = remote SHA. If either is not true, run `bob vault-sync` first and recheck.
- `bob albums list -f json`: the capabilities include `album_track_numbers_v1`. The
  `sase_blog_zettel` entry reports status `numbered: false` and section
  `numbered: true`. Record its current `schema_fingerprint` (the envelope `expect`).
  Every host already understands `numbered:`: the album has carried it on `section`
  since 2026-12-07, and an older host would already be holding the album. So no per-host
  capability survey is needed.
- `bob albums sync -d -f json`: list the per-track `state` values for `sase_blog_zettel`
  (`albums[].tracks.items[]`). Expect anchor `edited` and nothing else `edited`. If any
  other page is `edited`, stop and report it instead of deleting it.

### 2. Regenerate the hand-edited anchor page

- Confirm the edit is only the stray blank line.
  `git -C ~/bob log -p -- sase_blog_zettel/tracks/status/anchor.md` should show
  `3eb810b5a` as the only commit since the last `albums: sync (…)` commit to touch the
  page, and its diff should remove exactly one blank line. If the page has any other
  hand edit, stop and report it. Wanted content belongs in the source zettel, and only
  Bryan decides that.
- Delete `~/bob/sase_blog_zettel/tracks/status/anchor.md`. Its bytes stay recoverable
  from vault git history.
- Run `bob albums sync`. This is the one-writer refresh. It recreates anchor (still
  unnumbered) and refreshes the 17 already-stale pages, so the numbering change in step
  4 is isolated. Then `bob albums sync -d -f json` must report every zettel track
  `current`.

### 3. Turn on numbering for the Status field

Use `bob albums update`, the Schema Card's command, never a hand edit of the album note:

```sh
printf '%s' '{"schema_version":1,"expect":"<schema_fingerprint from step 1>","ops":[{"op":"field.set","field":"status","set":{"numbered":true}}]}' \
  | bob albums update sase_blog_zettel -d -f json
```

The dry-run must show `ok: true`, `0 newly invalid`, and exactly one change:
`sase_blog_zettel.md` gains `      numbered: true` right after the `status` field's
`description:` line. `tracks: null` is expected, because the tracks preview only covers
nested fields. Keep the returned `inverse_ops` for rollback. Then run the same command
without `-d`. It commits `albums: update sase_blog_zettel.md (field.set status)`.

### 4. Sync the Status pages

- `bob albums sync -d -f json` must plan exactly the six Status pages (`anchor`, `fold`,
  `cut`, `seed`, `placed`, `later`) as track `update`s, with none `edited`. There should
  be no Section page, `[!records]` index, record walk line, or catalog change. If
  anything else appears, stop and report it.
- Run `bob albums sync`. It commits `albums: sync (6 notes)`.

### 5. Verify

- `anchor.md`: frontmatter has `section_numbers: true` immediately before `aliases:`.
  The record headings read `## 1. Mayor vs Cockpit`, `## 2. SASE Is a Meta-Harness`,
  `## 3. Agent Control Flow`, … through `## 20. …`. Every record body `### Notes`
  heading stays unnumbered. The `<!-- bob:track v1 sha256:… -->` trailer is present.
- `fold.md` numbers `## 1.` … `## 51.` and `cut.md` numbers `## 1.` … `## 3.`. The empty
  `seed.md`, `placed.md`, and `later.md` carry the `section_numbers: true` gate with no
  numbered headings.
- `bob albums list -f json` reports status `numbered: true`. A second
  `bob albums sync -d -f json` is a no-op, with every zettel track `current`.
- `bob vault-sync status --json` shows local SHA = remote SHA after both bob commits.
  Run `bob vault-sync` if they have not been pushed yet.

### 6. Report

Name the vault commits, quote the first three anchor headings, and state the rollback:
the returned inverse (`field.set` status with `unset: ["numbered"]`) through
`bob albums update sase_blog_zettel`, then `bob albums sync`. Mention that the anchor
page had been hand-edited by `3eb810b5a` and was regenerated. If that page turns up
`edited` again after the restore (a recurring stray edit, not a one-off), file a bug
task bead through `/sase_new_task` rather than investigating here.

## Out of scope

- bob-cli code, docs, and memory. `docs/records.md`'s "Numbered track sections" and the
  `album-track` glossary entry already describe a per-field opt-in, and both stay true.
- Other albums (`eat`, `adventures`, movies). Their flat catalogs stay unnumbered.
- Closing `^fix-missing-track-sect-nums` in `bob.md`, and confirming the muted
  hanging-number look in Obsidian. Status pages take the same leaf-page path as the
  already-numbered `section/abstractions/macros.md`. Both are left to Bryan.
