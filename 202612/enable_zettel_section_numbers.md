---
tier: tale
title: Turn on numbered sections for the SASE Blog Zettel section field
goal:
  Every sase_blog_zettel section track page carries the bob-cli-va section numbers
  (the_agent_cli.md reads "## 1. Auto-Retry Agent Failure"), written by bob's guarded
  album writers, with status pages and every other album byte-identical.
size: small
proposed_by: bbugyi200.athena.1l3
proposed_with: claude/opus
create_time: 2026-12-07 08:31:46
status: wip
---

# Plan: Turn on numbered sections for the SASE Blog Zettel `section` field

## Goal

Bring the SASE Blog Zettel track pages to the numbered look that epic `bob-cli-va`
(`plan:202612/track_section_numbering.md`) built. For example, `the_agent_cli.md` should
read `## 1. Auto-Retry Agent Failure` … `## 4. Usage Limits and API Costs`, and the
`what.md` chapter should read `## 1. 📜 Prompt language (macros)` …
`## 9. 🎮 TUI and Telegram`. To do this, run the epic's still-pending rollout step
through bob's guarded writers. No code change is needed.

## Diagnosis (root cause)

The code works. The feature is switched off for this album.

- The epic made numbering **opt-in per Choices field** (`numbered: true`, absent = off;
  adjustment A2 and resolved question 2). It also left enabling it as a **manual rollout
  step** that runs after every host reports `album_track_numbers_v1`. An older bob
  rejects the unknown key and holds the album
  (`decisions:album-subtracks-nest-by-choice-parent`). See the epic plan's "Rollout
  (after the epic; not a phase)" section and `docs/records.md` → "Numbered track
  sections" → "Enable numbering manually after every host upgrades".
- That step was never run. The vault's `sase_blog_zettel.md` has no `numbered:` key
  under `record.fields.section`, and `git log -S numbered -- sase_blog_zettel.md` finds
  nothing. No album in the vault has ever authored it. `bob albums list -f json` reports
  `tracks.fields[]` `{key: "section", numbered: false}`, so every `bob albums sync`
  keeps writing unnumbered pages. Those pages are valid and `current`: no
  `section_numbers: true` frontmatter and no number tokens. The Track Card therefore
  shows them as "generated · current", as in the screenshot.
- The epic closed `done` on code, plugin, and e2e evidence. Its goal sentence ("Track
  pages of an **opted-in** Choices field carry …") was met, but nothing had opted in.

The rollout's preconditions are met today (checked 2026-12-07):

- athena, apollo, and mac each run a master build (`bob 0.7.0` version string, built
  after `230c837f`). Each lists `album_track_numbers_v1` in `bob albums list -f json` →
  `capabilities`.
- The vault's bob-ledger-tools bundle has the plugin phases: `main.js` contains
  `trackCardDenumber`, and `styles.css` contains `bob-track-secno`.
- `section` is the vault's only outlined Choices field, so no other album or field needs
  this step.

Diagnosis-time dry runs proved the fix:

- `bob albums update sase_blog_zettel -d` with `field.set section {numbered: true}` was
  `ok`, with no errors or warnings. Its diff adds exactly one line,
  `      numbered: true`, after the `section` field's `description:`. Its
  `tracks[0].rewrites` lists all 15 `sase_blog_zettel/tracks/section/**` pages.
- In a scratch copy of the album, a sync with the key set reported all 15 section pages
  as `stale` (none `edited`) and the 6 status pages as `current`. The rendered headings
  matched the epic's specimen.

## Governing decisions

- `decisions:album-tracks-are-stored-projections`: `bob albums sync` is the one writer
  of track pages. Never hand-edit a track page. The numbers come only from sync.
- `decisions:album-subtracks-nest-by-choice-parent`: additive schema goes into the vault
  only after every host understands it. That gate is now met (above).
- `decisions:prose-notes-are-owned-prose`: tracks borrow prose's numbers only. Never run
  `bob prose format` on a track page, and never add `type: "[[prose]]"` to one.
- `decisions:bob-cli-releases-ride-a-daily-train`: this tale changes nothing in bob-cli.
  It needs no `Cargo.toml` or `CHANGELOG.md` edits and no `!`.

## Steps

All commands run against the real vault (`~/bob`, the default `BOB_DIR`).

1. **Re-check preconditions.**
   - Run `bob albums list -f json` locally and over SSH (`apollo`, `mac`). Confirm each
     host lists `album_track_numbers_v1` in `capabilities`.
   - The mac is often asleep. If it is unreachable, check it with
     `ssh mac zsh -lc 'roost status --json'` and retry once. If it is still unreachable,
     go on: it reported the capability on 2026-12-07 and installs from local master
     builds.
   - If any reachable host lacks the capability, **stop** and report it. Never write the
     key while a host would reject it.
   - Confirm the plugin bundle markers above are still present in the vault.
2. **Preview the opt-in.**
   - Read the current `schema_fingerprint` for `sase_blog_zettel` from
     `bob albums list -f json`. Do not hardcode it; at diagnosis it was
     `sha256:bdb6224c…02ff65`.
   - Dry-run this envelope:
     `{"schema_version":1,"expect":"<fingerprint>","ops":[{"op":"field.set","field":"section","set":{"numbered":true}}]}`.
     Pipe it to `bob albums update sase_blog_zettel -d -f json`.
   - Expect `ok: true`, `error: null`, and no warnings. The only diff should add
     `numbered: true` to the `section` field. `tracks[0].rewrites` should list only
     `section` pages.
   - If the diff touches anything else, stop and report.
3. **Apply the opt-in.**
   - Run the same envelope without `-d`. Do not hand-edit the album note:
     `bob albums update` takes the vault lock, pre-syncs, validates, and makes one
     scoped `albums: update sase_blog_zettel.md (…)` commit.
   - Record its `inverse_ops` for rollback.
4. **Preview and run the track sync.**
   - Run `bob albums sync -d -f json`. For `sase_blog_zettel`, every `tracks.items[]`
     under `sase_blog_zettel/tracks/section/` should be `stale`, and every `status` page
     should be `current`.
   - If any section page is `edited` or `orphan`, or any other album's pages would
     change, stop and report. Do not delete or force anything. If plugin frontmatter
     auto-sync already refreshed the pages and they are `current`, skip to step 5.
   - Otherwise run `bob albums sync`. It makes the scoped `albums: sync (N notes)`
     commit.
5. **Verify the stored bytes.**
   - `bob albums list -f json` → `sase_blog_zettel` `tracks.fields[]` section has
     `numbered: true`. Counts should be `edited: 0`, `stale: 0`, `missing: 0`.
   - `sase_blog_zettel/tracks/section/what/the_agent_cli.md`:
     - its frontmatter has `section_numbers: true` immediately before `aliases:`;
     - its headings are `## 1. Auto-Retry Agent Failure`, `## 2. Installs and Updates`,
       `## 3. Microsoft CEO thinks model-agnostic architecture is good`, and
       `## 4. Usage Limits and API Costs`;
     - the body `### Notes` headings stay unnumbered.
   - `sase_blog_zettel/tracks/section/what.md`:
     - the lede records (`## Breadth and Depth` … `## Why a TUI?`) stay unnumbered;
     - the sections run `## 1. 📜 Prompt language (macros)` through
       `## 9. 🎮 TUI and Telegram`;
     - nested records read `### 1.1 Agent Control Flow`,
       `### 2.1 Auto-Retry Agent Failure`, and so on;
     - `#### Notes` stays unnumbered.
   - The `sase_blog_zettel/tracks/status/*.md` pages are unchanged (`git diff` of the
     two commits touches no status page).
   - A second `bob albums sync -d` is a no-op.
6. **Propagate.** Run `bob vault-sync`, or confirm that `bob vault-sync status --json`
   shows the two commits pushed. The other hosts then pick them up.

## Rollback

Undo the opt-in with the recorded `inverse_ops`: `field.set section` with
`unset: ["numbered"]`. Run it through `bob albums update sase_blog_zettel`, then run
`bob albums sync`. The pages refresh as `stale` back to their unnumbered bytes.

## Out of scope

- No bob-cli, bob-plugins, or memory changes. The glossary strands already describe
  numbered fields correctly, and enabling the field makes no memory claim false.
- Visual confirmation in Obsidian is for Bryan to do. The muted, hanging number styling
  already passed the epic's real-Obsidian look e2e in light and dark themes.
- Making numbering default-on for outlined fields stays the deferred one-line flip named
  in the epic.
