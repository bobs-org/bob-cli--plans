---
tier: tale
title: Number a numbered parent track's own records
goal:
  On numbered track pages with subtracks, the page's own records carry section numbers
  (1., 2., …) and the subtrack sections continue the same counter, in stored pages and
  PDF editions alike.
size: medium
decisions:
  vault_refresh:
    ask:
      When should the real vault's stale track pages be rewritten with the new
      numbering?
    choices:
      train: After the release train; the first sync by an upgraded bob rewrites them
      now:
        Today with the workspace bob; un-upgraded hosts may flip pages back until
        upgraded
    default: train
    why: every host renders the same bytes, so no host flips the pages back
    answer: train
  memory_glossary_album_subtrack:
    ask: Correct the Album Subtrack glossary strand's unnumbered-lede sentence?
    memory:
      - glossary:album-subtrack
    default: true
    corrects:
      On a numbered chapter page, its sections read `1.`, `2.`, … after an unnumbered
      lede of its own records.
    answer: true
proposed_by: bbugyi200.athena.1l8
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-08 07:28:32
status: wip
---

# Number a numbered parent track's own records

## Problem

Bryan's task `^fix-numbered-sections` in `~/bob/bob.md` reads "Fix numbered sections for
some tracks (ones that have sub-tracks?)!". Its screen recording
(`~/bob/vid/20261208_071621.mp4`) shows two pages of the numbered `section` field in the
`sase_blog_zettel` album:

- Leaf track `sase_blog_zettel/tracks/section/what/automation.md`: every record heading
  is numbered (`## 1. Everything is a Plugin`, `## 2. Five Layers of YAML`).
- Parent track `sase_blog_zettel/tracks/section/what.md` (6 own records and 44 records
  in subtracks): its own records render bare (`## Breadth and Depth`,
  `## Mayor vs Cockpit`, … `## Why a TUI?`). Numbering only starts at the first subtrack
  (`## 1. 📜 Prompt language (macros)`, `### 1.1 Agent Control Flow`).

So a page with subtracks shows its first six sections unnumbered, which reads as broken.

## Root cause

The behavior comes from the epic `bob-cli-va`
(`plan:202612/track_section_numbering.md`), whose reviewer decision
`chapter_lede = lede` made a parent chapter's own root records "an unnumbered lede" that
consumes no counter. Bryan is now reversing that choice. The rule lives in two places
that must agree byte-for-byte on tokens:

- Stored pages: `src/native/albums/track_render.rs`. `render_track_with_cache` sets
  `let lede = numbered && is_parent;` and passes it to `render_own_records`, then to
  `render_member`, which emits `outline_heading(level, title, None)` for lede records.
- PDF track editions: `src/native/highlights_ref/note_snapshot/album_projection.rs`.
  `assign_track_section_numbers(direct_members, groups, is_parent)` numbers
  `direct_members` only when `!is_parent`.

## New rule

On a numbered page, **every** generated outline heading (member records and subtrack
sections) carries a number. A parent chapter's own records and its child sections share
the page's one depth-1 counter, in document order. Own records come first and take `1.`
… `N.`. Child sections continue at `N+1.`, `N+2.`, … in outline declaration order, still
including empty stubs. Everything under a section is unchanged relative to that section:
its records, then its grandchild sections, share one counter (`7.1`, `7.2`, …).

This is the rule a section already applies one level down: its records and then its
grandchild sections share one document-order counter. The page top level now follows the
same rule instead of being a special case.

Unchanged:

- A leaf page numbers its records `1.`, `2.`, `3.`, as before.
- A parent page with no own records ("all in subtracks") is byte-identical, still
  starting at `1.`.
- Body headings (`### Notes`) are never numbered.
- The past-H6 bold fallback stays unnumbered and consumes no number.
- Counters stay page-local and restart on every page.
- The N-T8 title escape (`1\. Introduction`) is unchanged.
- Pages of unnumbered fields stay byte-identical.
- `TRACK_VERSION` stays `1`. A page written under the old rule is a valid v1 page whose
  bytes differ, so `classify_track` reports it `Stale` (refreshed by sync), never
  `Edited`.

Specimen, the real `what.md` after sync:

```markdown
## 1. Breadth and Depth

## 2. Mayor vs Cockpit

…

## 6. Why a TUI?

## 7. 📜 Prompt language (macros)

### 7.1 Agent Control Flow

#### Notes ← body heading, never numbered

…

## 8. 🤖 Agent CLIs

### 8.1 Auto-Retry Agent Failure
```

Governing decisions (read and cited):

- `decisions:album-subtracks-nest-by-choice-parent`: parent tracks render own records
  first, then each subtrack as a section one heading level deeper. This plan keeps that
  order and changes only the number tokens.
- `decisions:album-tracks-are-stored-projections`: numbers live in stored bytes written
  only by `bob albums sync`; no render-time-only numbering, and no other writer touches
  track pages.
- `decisions:bob-cli-releases-ride-a-daily-train`: this is a `fix(albums)` change with
  no `!` (stored track bytes are not a CLI or JSON contract). Never edit `Cargo.toml`
  versions or `CHANGELOG.md`.

## Implementation (bob-cli)

### 1. Stored-page renderer: `src/native/albums/track_render.rs`

- Delete the `lede` concept. Remove `let lede = numbered && is_parent;` and the `lede`
  parameter from `TrackRenderCtx::render_own_records` and `render_member`. On numbered
  pages, `render_member` numbers every record whose level is ≤ 6 with
  `counter.next(level - 1)`. For depth-0 records this is `counter.next(1)`, the same
  counter the child sections continue from via `render_section(child, 1, …)`.
- Update the `outline_heading` doc comment: `number` is `None` only for past-H6 bold
  fallbacks.
- If `is_parent` (or any other binding) becomes unused in `render_track_with_cache`,
  remove it rather than silencing the warning.

### 2. PDF track editions: `src/native/highlights_ref/note_snapshot/album_projection.rs`

- `assign_track_section_numbers`: always number `direct_members` with `counter.next(1)`
  before `assign_group_section_numbers`, and drop the `is_parent` parameter and its
  call-site argument.
- A `-S/--section` selection still prints the full page's numbers for the selected
  subtree, so a selected subtrack carries the same token as on the stored page (for
  example `7.`). Keep that behavior. `assert_edition_matches_stored_tokens` is the guard
  that the two renderers agree.
- The numbered kicker branch of `assign_group_kickers` already omits ordinals. Leave it
  unchanged.

### 3. Tests and goldens

Stored pages (`track_render.rs` tests; `UPDATE_TRACK_GOLDENS=1` regenerates goldens):

- Regenerate `tests/fixtures/albums/tracks/chapter-what-numbered.golden.md`. Review the
  diff: only heading tokens may change, to `## 1. Breadth and Depth`,
  `## 2. 📜 Prompt language (macros)`, `### 2.1 Agent Control Flow`, and
  `## 3. 🛠️ Tools + Compute`. `chapter-macros-numbered` and every unnumbered golden
  (`zettel-memory`, `eat-liked`, `adventures-morning`, `chapter-what`, `chapter-macros`)
  must stay byte-identical.
- `numbered_chapter_and_leaf_match_numbered_goldens`: replace the "Lede stays
  unnumbered" assertions with the new tokens above.
- `numbered_parent_shares_counter_between_records_and_grandchildren` has no own records.
  Keep it as the "all in subtracks is unchanged" regression and fix its comment.
- Add `numbered_parent_numbers_own_records_before_sections`: a parent with two own
  records, one child section holding one record, and one grandchild section holding one
  record. Expect `## 1.`, `## 2.`, `## 3. <child>`, `### 3.1 <record>`,
  `### 3.2 <grandchild>`, and `#### 3.2.1 <record>`. Add an empty sibling stub that
  takes `## 4.`.
- Add (or extend `numbered_render_is_stable_and_classifies_unnumbered_stale`) an
  ownership check: a numbered parent page rendered under the old lede rule (build it by
  stripping the own-record tokens from a fresh render, and keep the trailer recomputed
  as the old writer would have) classifies `Stale` against the new render, never
  `Edited`. A second render is byte-identical (`Current`).
- Re-check `numbered_duplicate_titles_each_take_a_slot`,
  `numbered_depth6_bold_fallback_consumes_nothing`, and
  `numbered_titles_escape_tokens_but_leave_bare_numbers` for parent pages with own
  records. Update their expected tokens if they shift, and keep their intent.

PDF editions:

- `album_projection.rs`
  `numbered_parent_track_matches_stored_tokens_and_omits_kicker_ordinals`: own records
  now carry tokens (`eat/r1` → `1.`; the token-shaped title `eat/r6`, still titled
  `1. Introduction`, gets its document-order token). `macros` and its children shift by
  the own-record count. Rename the "lede" variables and expect messages.
- The test near the `deepest(...)` helper that asserts `own.section_number == None`
  should now expect `Some("1.")`, with the group tokens shifted.
- `src/native/highlights_ref/note_snapshot/profile.rs`, numbered track TeX test ("Lede
  Card"): the own record now prints with its author number (`1. Lede Card`), and
  `Macros` and its `x.1` tokens shift. Keep the assertions that body headings stay
  unnumbered and that no second automatic numbering pass (`\thesection`) appears.
- `src/native/highlights_ref/create.rs`
  `section_numbering_numbered_track_golden_prints_author_numbers_only` reads the
  regenerated golden. `Breadth and Depth` now prints with its `1.` author number in an
  unnumbered-by-pandoc heading. Replace the "lede stays unnumbered" assertions with "own
  record prints its author token once, and pandoc adds no number". Keep the `1. 1. `
  double-number guard.
- Grep for any remaining `lede` numbering wording in tests (`lede stays unnumbered`,
  `Own lede`, `unnumbered lede`) and update it. Do not touch the unrelated
  description-lede (`bob-lede`, `[!track]` italic lede) tests.

CLI tests: `tests/cli/albums_sync.rs` numbered assertions cover a leaf page and should
pass unchanged. Run them to confirm.

### 4. Docs (read `sase/memory/docs.md`; behavior change → contract/reference)

- `docs/records.md`, "Numbered track sections": replace "A parent chapter keeps its own
  root records as an unnumbered lede; its child sections number `1.`, `2.`, … in outline
  declaration order, including empty stubs." with the new rule: own records `1.`–`N.`,
  then child sections continue the same counter in outline declaration order, including
  empty stubs. Update the specimen block (`## 1. Breadth and Depth`, then
  `## 7. 📜 Prompt language (macros)` / `### 7.1 Agent Control Flow`, or a shortened
  equivalent that stays consistent).
- `docs/records.md` heading table, "Record heading" row's Number cell: say depth-0
  records take `1.`, `2.`, … and deeper records `1.1`, `1.2`, … (all records are now
  numbered).
- Grep `docs/` for other claims of an unnumbered own-record lede on numbered pages and
  fix only those. `docs/prose.md` N2 (prose preamble lede) is unrelated; leave it.
- Run `just docs-check`.

### 5. Memory (only under DECISION `memory_glossary_album_subtrack`)

> [!decision] memory_glossary_album_subtrack Through `/sase_memory_write`, edit
> `sase/memory/glossary/album-subtrack.md`, replacing its final numbering sentence with:
> "On a numbered chapter page, its own records and then its sections share one
> page-local counter: own records read `1.`, `2.`, … and the sections continue it." Then
> run `sase memory init`, and regenerate `docs/reference/glossary.md` with
> `just docs-gen` (commit only the glossary-related diff it produces, plus any generated
> output the gate requires). `glossary:album-track` stays true as written. Do not edit
> it.

### 6. Gate and commit

- `just check` green (pandoc ≥ 3.1.11 is needed for the TeX tests. If only known
  pandoc-version or load-budget reds remain, name them and their owning beads in the
  summary).
- Commit in bob-cli as `fix(albums): number a numbered parent track's own records`. Add
  the memory and glossary changes as a separate `docs(memory): …` commit when DECISION
  `memory_glossary_album_subtrack` is on.

## Implementation (bob-plugins linked repo)

Open it with `/sase_repo` (`bob-plugins`) and read its `AGENTS.md` / `CLAUDE.md`. No
plugin runtime code depends on the lede rule: `trackCardStrictHeadingKind`,
`trackCardDenumber`, and the Records cabinet number column treat every record or section
heading on a `section_numbers: true` page the same, numbered or not. Only test tooling
encodes the old rule:

1. `scripts/obsidian-track-card-look-e2e.cjs`: the zoom probe searches for the literal
   token `1.2.1` on `nested/tracks/section/root.md`. Under the new rule that page
   numbers its two root records `1.` and `2.`, so the deep record becomes `3.2.1`.
   Replace the literal with "the widest three-part token on the page"
   (`/^\d+\.\d+\.\d+$/`, longest text wins). The check then passes against both the
   installed and the new bob. Update the comment and the `assertCheck` condition to
   match.
2. `scripts/obsidian-track-ui-e2e-lib.cjs` `numberedChapterTrackFixture`: delete the
   `hasSections && heading.kind === "record" && heading.level === 2` skip and the
   matching `recordCount` exclusion, so the helper mirrors bob. Update
   `scripts/test-obsidian-track-ui-e2e.cjs` "numbered chapter look fixture…": expect
   count 5, sections 2, records 3, plus `## 1. Root record`, `## 2. Branch`,
   `### 2.1 Child record`, `### 2.2 Grandchild`, and `#### 2.2.1 Deep record`.
3. Leave unit fixtures that hand-write a bare `## Breadth and Depth` or `## Root record`
   on a numbered page (`scripts/test-ledger-tools-track-card*.cjs`). They prove the
   classifier tolerates unnumbered record headings, which is still correct.
   `docs/track-card.md` makes no lede claim and needs no change.
4. `npm test` green. Commit
   `test(ledger-tools): follow bob numbering a chapter's own records`. Then run
   `bob plugins sync` as the repo's CLAUDE.md requires, following its refusal procedure
   and never passing `-F` on your own.
5. Real-Obsidian proof: run the track look e2e (`npm run test:e2e:track-card-look`, or
   the look suite entry point the script documents) under `xvfb-run` on a host with the
   Obsidian snap (athena). Set `BOB_BIN` to the workspace-built bob
   (`cargo build --release`, then the absolute path of `target/release/bob`) so the
   scratch vault syncs with the new rule. Expect light and dark green. If the host
   cannot run it, say so plainly in the summary instead of claiming a pass.

## Vault rollout

- Always, read-only: run the workspace-built binary with `albums sync -d` against the
  real vault. Expect only `section`-field parent pages that have own records (at least
  `sase_blog_zettel/tracks/section/what.md`) as `stale` rewrites. Expect no `edited`
  page, and no change to leaf pages, all-in-subtracks parents, or other fields and
  albums. Report the list.

> [!decision] vault_refresh = train Do not write the vault with the unreleased binary.
> State in the summary that the pages refresh at the first `bob albums sync` by an
> upgraded bob, which is athena's 03:30 `bob nightly` or a plugin lazy refresh, once the
> release train ships the fix.

> [!decision] vault_refresh = now After the dry run is clean, run the guarded
> `albums sync` (no `-d`) with the workspace-built binary. Confirm `what.md` now reads
> `## 1. Breadth and Depth` … `## 7. 📜 Prompt language (macros)`. Note in the summary
> that an un-upgraded host may rewrite these pages back until the release train reaches
> it.

Do not edit `~/bob/bob.md` or close the `^fix-numbered-sections` task; Bryan closes it.

## Acceptance

- A numbered parent page with own records numbers them `1.`–`N.`, and its child sections
  continue at `N+1.` with nested tokens under them. The real `what.md` dry run shows
  exactly that.
- Leaf pages, numbered parents without own records, and every unnumbered page are
  byte-identical. All pre-existing goldens except `chapter-what-numbered` are unchanged.
- PDF track editions print the same tokens as the stored page
  (`assert_edition_matches_stored_tokens` green), and pandoc never double-numbers.
- Old-rule pages classify `Stale`, never `Edited`; re-sync is byte-identical.
- `docs/records.md` and (per decision) the Album Subtrack glossary state the new rule;
  `just docs-check` and `just check` are green.
- bob-plugins `npm test` is green, and the look e2e passes (or its non-run is stated
  plainly).
