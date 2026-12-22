---
tier: tale
title: Create the missing section for @route#Section captures
goal:
  Create a missing H2 for a named bullet or explain the refusal without writing. Only a
  bare marker can fall back above the first heading.
size: medium
decisions:
  create_row:
    ask:
      Should the capture `#` menu also offer a "new section" row when no heading
      matches?
    default: false
    why:
      The preview already shows the new heading, and the row needs a Mac change to read
      as new.
    answer: false
proposed_by: bbugyi200.athena.bob-cli-124--review
proposed_with: codex/gpt-6.3-astra
bead: bob-cli-124
decided_by: reviewer
decided_via: tui
create_time: 2026-12-21 20:43:21
status: wip
---

- **BEAD:**
  [bob-cli-124](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-124/README.md)

# Create the missing section for `@route#Section` captures

This tale covers task bead `bob-cli-124` (large, type `bob`).

## Problem

Yes, that bullet should have gone to a new `## Notes` section.

`@job_2026_paperclip#Notes` was captured when the note had no `## Notes`. bob wrote the
bullet above the first heading, directly under the frontmatter, and dropped the section
name without a warning. Vault history shows the capture at 18:32 (`388c0fe3f`) and
Bryan's manual move into a new `## Notes` at the end of the note at 18:34 (`241e2f415`).

In `src/native/capture/sections.rs`, the `None` arm of `target_bullet_section` sends
unmatched selectors to the section before the first heading. The installed bob
reproduced the fallback documented in `docs/capture.md` on a temp vault.

| Draft                                                                                                         | Today                                                  |
| ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------ |
| `jot it @p#Notes`, no such heading                                                                            | Bullet above the first heading, `ok: true`, no warning |
| `jot it` with `@p#Tasks`, `@p#Blocked`, `@p#work-log` or `@p#projects`, no eligible match or Projects catalog | Same silent misfile                                    |
| `jot it @new#Ideas`, `new.md` missing                                                                         | Creates `new.md` with the bullet and no `## Ideas`     |

Notebook routes, record section bullets, `@route+prj#section` and `@a+x > @b#section`
already create missing sections on demand.

## Behavior after the change

This applies to ordinary `CaptureKind::Bullet` items, both typed `@route#Section` and
`--route R --section TITLE`. Keep the existing parser and route checks.

1. **Existing matches do not change.** Resolve eligible headings first, in the current
   order of raw title, prose identity, whole slug and slug prefix, preferring non-H1s
   within each tier. Exact selectors skip prefixes and slugs. This preserves `#Bl`
   reaching `## Blog Ideas` past a generated `### Blocked`, and an authored `## Blocked`
   outside Tasks remains eligible.
2. **Create a missing named section if it passes the checks below.** Append `## Title`
   at the end of the note, then a blank line and the bullet. Separate the heading from
   existing text with a blank line, preserving any extra trailing blank lines. Start an
   empty or new file directly with the heading. Preserve the note's line endings.
   - Unquoted selectors use `format_notebook_section_create_title` (`#future-work` →
     `Future Work`, `#API-keys` → `API Keys`).
   - `#"Title"` and `--section Title` keep the authored spelling.
3. **Later items reuse it.** In one draft, the first item creates the heading and later
   items resolve to it, including the list form (`@p#Notes` with bullets below).
4. **Protect managed names on a miss.** Apply these checks in order before creating. Any
   refusal aborts the whole draft with zero writes.
   - Preserve the existing catalog refusals, including an unquoted prefix such as
     `#proj` when `## Projects` is present. Also compare the proposed title's
     `drawer_key` against `GENERATED_CATALOGS` even on an empty note. Return the
     existing `*_section_generated` code for Areas, Notebooks, Albums or Projects before
     the general structural check, which also covers those names.
   - For every spelling, including quotes and `--section`, reject a proposed title whose
     key satisfies `is_structural_h2_key` or `is_reserved_drawer_key` with
     `section_reserved`. For example, `#work-log` would create `Work Log`.
   - For unquoted selectors only, also return `section_reserved` on a prefix or one-edit
     miss of a skipped `Tasks` or generated status-group heading in this note. Use the
     same reserved line indexes as the matcher. Offer a quoted spelling such as `#"Bl"`
     only if that title is itself allowed.
5. **Guard against typos.** After a miss, an unquoted selector one edit from an eligible
   heading returns `section_near_miss`. Name the existing heading and show how to quote
   the intended new title. Exact selectors bypass typo checks.
6. **Verify the new heading before staging.** Reject a blank formatted title or one
   containing CR or LF with `section_unwritable`. Check this before fuzzy matching so an
   empty key cannot match every prefix. Rescan the proposed text in memory. Require an
   H2 with the same title at the appended line and require the original selector to
   resolve back to it. Otherwise return `section_unwritable`. This catches unclosed
   fences or frontmatter, stripped closing hashes (`Title ##`, while `C#` is valid), and
   spellings like `#future--work` that format to `Future Work` but cannot select it
   again. Keep existing parser errors for invalid input.
7. **Bare `@route#` does not change.** Take the first eligible non-H1, then the first
   eligible H1, otherwise use the preamble after any frontmatter.

## Implementation

### 1. Resolver and writer (`src/native/capture/sections.rs`, `batch.rs`)

- Add one planning function that takes the contents, block, selector, `exact`, and a
  label for messages. It returns the updated text, the `Placement`, and the created
  heading title if any, or a coded `CaptureError`. It replaces the separate
  `reject_generated_catalog_selector` + `insert_bullet_line` calls in
  `plan_capture_to_target`. Update the resolver's doc comments.
- Keep `target_bullet_section` as the only matcher. A result with `heading_end: None`
  and a supplied selector takes the create/refuse path **before** scanning for existing
  bullets in the preamble. `section_completion_rows` must keep round-tripping through
  the read-only matcher. Preserve duplicate block-ID checks.
- Use the same case-folded plain and hyphen-as-space keys as `^prj` and section merges.
  `find_key_near_duplicate` checks strict prefixes too and picks the earliest line. Use
  it for skipped task headings. For eligible headings, check those keys with
  `bounded_levenshtein` at limit 1 and suggest the first one-edit match in document
  order. Keep the existing catalog codes and messages in one place.
- Move the "append an H2 at EOF" text logic into one helper in `sections.rs`. Call it
  from here, from `append_section` in `task_merge/containers.rs`, and from the `^prj`
  arm of `ensure_drawer` in `capture_drawers.rs`. Those two callers must stay
  byte-identical. Both use the same line-ending rule. Preserve the existing separator
  calculation and return text ending in exactly `## {title}{ending}`. Leave validation,
  rescanning and payload spacing to each caller. The bullet writer can use
  `empty_section_insertion_text` at the new EOF for the blank line and block.
- In the missing-file branch of `plan_capture_to_target`, run the same checks against
  empty contents and write the heading before the block. `Placement` stays `Created`.
- Creating a section in an existing note reports `Placement::Appended`.

### 2. Preview (`batch.rs`, `plan.rs`, `output.rs`)

- Return the optional created title alongside `CaptureWritePlan` from
  `plan_capture_to_target`. Only two call sites in `plan.rs` need the result. Keep
  unrelated constructors in the Pomodoro, toggle and sub-bullet planners unchanged.
- Add `PreviewRowRole::Section` in `output.rs`. After `preview_rows_after_reorder` and
  target planning, prepend `## Title` and an empty string to the creating item's rows,
  both with depth 0 and role `section`. Preserve the other rows, depths and roles,
  including clip-only rows without a parent. Keep `task_line`, `sub_bullets` and
  `open_notes` based on the bullet. Joining row text with LF reconstructs the logical
  block from the heading through the last payload line, excluding the separator above it
  and the final line ending.
- Human output prints `preview_rows`, so it shows `## Notes` with no extra code. Bob Mac
  Capture renders unknown roles as plain rows (`CapturePreviewRowPresentation.swift`),
  so its live preview shows the heading without a Mac change.
- Output for a bullet that lands in an existing section must stay byte-identical.
- Leave `GRAMMAR_REVISION` unchanged because no draft parses differently.

> [!decision] create_row The editor calls `section_candidates_with_raw` in
> `capture_complete/candidates.rs`. Gate the ordinary route branch from `engine.rs`,
> excluding transfers and merges before `scope_transfer_sections` runs. Reuse the
> writer's resolution on the note already read. For a nonempty query, append one
> `SectionCandidate` only on a create outcome, with `creates: true`, `group: "new"` and
> a consequence such as `Creates ## Notes at the end of p.md`. Even a prefix match
> suppresses creation. Warn on refusal. Keep existing read-failure handling. Test that
> accepting the replacement creates the advertised title, preserves any `^id`, and
> leaves an existing match or transfer menu unchanged. Document the row in the
> completion contract and time this `capture-complete` query before and after. Bob Mac
> Capture shows this row like an existing H2 until it gains a "New" badge, so file that
> change through `/sase_new_task`.

### 3. Tests

Exercise the fallible planner through the test wrapper in
`src/native/capture/tests/mod.rs` and the direct calls in `placement.rs`. Update the
following cases.

- In `src/native/capture/tests/placement.rs`, update
  `unmatched_prefix_falls_back_to_zeroth_section`,
  `generated_group_prefix_without_authored_match_falls_back`,
  `forced_section_does_not_target_generated_blocked_group`,
  `zeroth_section_insertion_after_frontmatter`,
  `exact_bullet_section_no_match_falls_back_to_zeroth_section`,
  `exact_selector_never_slug_matches` and
  `non_article_numbered_heading_keeps_raw_title_matching`.
- In the same file, migrate all four
  `explicit_*_selector_refuses_instead_of_falling_through` tests. They currently allow
  absent catalog names. Use a prefix for the fenced Albums example to prove the fence is
  ignored, and separately assert the full catalog name is protected even when absent.
  Keep the eligible-neighbor cases.
- `src/native/capture/tests/clip_sites.rs` has an exhaustive `preview_roles` match. Add
  the new variant and check the section and clip roles in order.
- Update `capture_non_article_numbered_heading_keeps_raw_title_matching` in
  `tests/cli/capture/sections.rs`.
- `tests/cli/capture/batch.rs` expects a bare bullet in a new `notes.md` in
  `capture_batch_json_is_ordered_and_keeps_legacy_top_level`. Expect the H2 too. In
  `tests/cli/capture/lists.rs`, strengthen the quoted `Missing` case to check the actual
  heading as well as list/batch equality and update its fallback comments.

Keep fallback coverage for the bare marker. Add these checks.

- A project note with `^prj`, `## Tasks`, and status groups gets `## Notes` at EOF, and
  nothing above `^prj` changes.
- Cover slug, quoted and `--section` titles, `#section^id`, a list with two bullets, two
  separate items in one draft and a bodyless `%c` slot.
- Pin exact append bytes for empty text, no final newline, one and multiple trailing
  line endings, and CRLF. Check both existing callers still append the same bytes.
  Include a note with a preamble bullet and a missing file.
- Assert each refusal code in dry run and commit. Cover exact reserved names, `#Bl`
  beside generated Blocked, a one-edit typo like `#Notess` beside Notes, a successful
  quoted override and the read-back failures above. A later refusal must leave earlier
  targets unchanged and missing files absent.
- For a plain bullet compare dry-run and real-run JSON apart from `dry_run`, check the
  joined preview against the inserted block, and verify `open_notes` lands on the
  bullet. For a bodyless `%c` slot keep the empty `task_line` and optional landing. In a
  list, only the first item shows the heading. Check the legacy top-level first item,
  `captures[]` and human output.

### 4. Docs and help

- Update the route and list rows, "Section bullets", the `--section` paragraph and
  option list, the `preview_rows` roles and the refusal codes in `docs/capture.md`.
  Explain prefix priority, exact title and prose identity matching, and the bare marker
  fallback.
- Update the token index and section examples in `docs/reference/capture-syntax.md` and
  clarify which lines the preview includes in `docs/reference/json-capture.md`.
- Correct the "never create a heading" comparison in `docs/task-merge.md`. Ordinary
  bullets accept prefixes and eligible headings at any level. Merges still require an
  eligible H2 on an area or project note.
- In `src/native/capture/cli.rs`, update the section-bullet paragraph, the `--section`
  paragraph, and the `--section` option help. Run `just docs-gen` to refresh
  `docs/reference/cli/capture.md`.

## Governing decisions

- Under `decisions:capture-sigils-say-where-what-how` a glued `#` names a place. Keep
  the ordinary heading matcher and create only on a miss.
- Under `decisions:mac-capture-is-a-thin-client`, bob-cli supplies the preview and the
  Mac renders the additional rows.
- `decisions:capture-clip-is-line-owned` governs the `%c` slot and the exact preview
  rows. Keep the clipboard lines at the slot's depth with no wrapper.
- `decisions:areas-hang-from-the-vault-root` protects the root `## Areas` catalog.
  `decisions:prose-notes-are-owned-prose` preserves the legacy article alias and rules
  out reformatting the destination during capture.
- Preserve the writers and codes governed by
  `decisions:record-section-bullets-select-record-h2s` and
  `decisions:notebook-routes-write-notes`.
- `decisions:capture-keystrokes-have-latency-budgets` governs `capture --dry-run` and,
  if enabled, section completion. Limit the extra checks to a named miss on the
  in-memory target. No new vault scan or cache invalidation.
- Follow `decisions:bob-cli-releases-ride-a-daily-train`. Leave the version and
  `CHANGELOG.md` alone. Use `fix(capture)!:` for the changed fallback and new refusals.

## Verification

1. `just check` and `just docs-check` pass.
2. Replay the report privately. Use read-only history to copy `job_2026_paperclip.md` at
   `32ea95364` into a disposable vault outside the repo. Pass that directory explicitly
   with `--bob-dir` and set `BOB_NOW=2026-12-21`. Feed the original body from history
   with `@job_2026_paperclip#Notes` via stdin, suppress capture output and compare bytes
   silently with `241e2f415`. Expect equality. Remove the temp copy. Never put the
   private text into the repo, logs, plan, commit or bead.
3. Use the new release binary with `capture --dry-run` against the real vault with an
   unused section name. Confirm the preview shows the heading and the vault's Git status
   is unchanged. `-n` means `--no-clip` and still permits writes.
4. Save a release build of the starting revision before editing. Compare it with the new
   build using
   `BOB_DIR=~/bob scripts/dev/bench_capture -b "$before" -b "$after" -o dry-run-plain,dry-run-routed`.
   Also time the same missing-section dry run on each. Report warm p50 and p95, host and
   sample count. A budget miss or a p95 regression above 20% blocks landing. Follow
   `docs/develop/capture-performance.md` for Mac acceptance.

Never edit files in the Bob vault.

## Finish

Record the return before closing. Pass the commit SHA with `-e`, or use `-n '<reason>'`
if the commit does not exist yet.

```bash
sase bead return bob-cli-124 -o done -s '<one line>' -v '<how Bryan checks it>' -e <sha>
sase bead close bob-cli-124 --note "<what you verified>"
```

Bryan can run `bob capture --dry-run -- 'test note @job_2026_paperclip#Scratch'` with
the updated binary and confirm the preview shows `## Scratch` above the bullet.

## Out of scope

- The bare `@route#` fallback.
- Section matching on notebook, record, `^prj`, and transfer routes.
- Any Bob Mac Capture change.
