---
tier: tale
size: medium
title:
  "Land line-owned %c (bob-cli-sr): one sentence per refusal, true targets, exact
  previews"
goal:
  Finish the line-owned `%c` work the bob-cli-sr landing audit found unfinished. Every
  refused `%c` row shows one coded sentence on all four surfaces. Every `clips[].target`
  matches the `%` menu's destination. Project bold-section clips land at the section's
  edge. Pomodoro close/past human output prints Work Log clip rows. The Mac
  capture-previews page is back under its word budget. Then close epic bob-cli-sr.
bead: bob-cli-sr
proposed_by: bbugyi200.apollo.bob-cli-sr.land
proposed_with: claude/opus
status: done
---

- **PARENT:**
  [202612/capture_clip_line_owned.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_clip_line_owned.md)
- **BEAD:**
  [bob-cli-sr](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-sr/README.md)
- **AGENTS:**
  - [bbugyi200.apollo.bob-cli-sr.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-sr.land.md)
- **COMMITS:**
  - [d9f1a04](https://github.com/bobs-org/bob-mac-capture/commit/d9f1a04ae88d6211deee0419f147ae963604fe94)
    — docs(capture): trim capture-previews page under 6000-word budget

# Land line-owned `%c` (bob-cli-sr)

## Context

Epic **bob-cli-sr** (`plan:202612/capture_clip_line_owned.md`) made `%c` line-owned. All
14 phases are closed, and both Mac phases are committed on bob-mac-capture master
(53155504, 4fedae8c). `sase bead epic-symbols bob-cli-sr` lists no entries. The land
agent checked master 159f5c36 with a built `bob` and fixture vaults. The epic's own
promises still fail in these places (epic notes #5, #10, #11, #12, sr.6 note #4, sr.13
note #1):

1. **Four-surface sentence agreement (shared invariant 3).** "The same coded sentence
   appears at parse, dry-run, and commit." It still fails for these rows:

   | Draft                         | parse / menu                                                    | dry-run / commit                                                |
   | ----------------------------- | --------------------------------------------------------------- | --------------------------------------------------------------- |
   | `@bob:gap-time=x %c`          | `invalid_pomodoro_link`                                         | same sentence, `code: null`                                     |
   | `@bob+gap-time! %c`           | `unsupported_explicit_toggle`                                   | same sentence, `code: null`                                     |
   | `@bob:gap-time %z2 %c`        | `invalid_snooze`                                                | same sentence, `code: null`                                     |
   | `https://example.com/a %l %c` | `directive_not_applicable`                                      | same sentence, `code: null`                                     |
   | `@dev %c` / `- a`             | `list_header_marker` "`@dev` heads a list, so it stands alone…" | `list_header_marker` "put `%c` on each bullet that should clip" |
   | `Fix thing %c %c`             | menu "`%c` may appear once per line." (trailing period)         | parse/dry-run/commit "`%c` may appear once per line"            |

   The corpus (`tests/cli/capture/clip_surfaces/mod.rs` `assert_four_surfaces`) has two
   gaps that hide these failures. Its refusal branch compares codes only, never the
   sentence. The toggle and link-close rows use `assert_four_surfaces_refuse`, which
   pins agreement-to-refuse only (`permanent.rs`, `worklogs.rs`).

2. **`clips[].target` disagrees with the `%` menu (sr.13 #1).** `clip_target_label`
   (`src/native/capture_language/clip_placement.rs`) keys off the item kind, not the
   anchor line. For example:
   - `@bob+gap-time` / `- [ ] Fix issue %c` reports `target: "notes on bob"`, but the
     menu says `→ under “Fix issue” · requirement`.
   - `@bob+gap-time %c` reports `"notes on bob"`, but the menu says
     `→ notes on ^gap-time`.

   The Mac renders `target` verbatim (`decisions:mac-capture-is-a-thin-client`), so its
   Clip card names the wrong place. The menu's `editor_clip_destination` (same file) is
   the correct label.

3. **Project bold-section clips sit one tab too deep (note #10).**
   `plan_project_note_capture` (`src/native/capture/project_note.rs`, the "Strip one
   leading tab" loop) strips one tab from every clip row. That fits `## Tasks` rows.
   Section notes, though, are written one level shallower
   (`nested_line(nested, owner_level + 1)` in
   `capture_project_note::render_project_note_with_clips`), so section clips keep one
   extra tab. Reproduced at 159f5c36, with the vault holding area note `cash.md` and
   clipboard `hello`:
   - `@cash^taxes@ Taxes 2026` / `- **Research** %c` writes `## Research` and then
     `\t- hello`, with no parent bullet.
   - `- **Research**` / `  - typed note %c` writes `\t\t- hello` (expected `\t- hello`).
   - `- **Research**` / `  - typed note` / `  - %c` writes `\t- hello` (expected
     `- hello`).

   Record bold sections already write `## Photos` then `- hello`. The corpus test
   `project_bold_section_clip_lands_under_the_section` only checks `contains`.

4. **The Pomodoro close/past human output omits Work Log clip rows (note #11).**
   `print_human_pomodoro_close_success` (`src/native/capture/output.rs`, via
   `typed_work_log_lines`) prints typed entries and details only. It never prints
   `CloseLogEntry.clip_lines` / `detail_clips[].clip_lines`, which
   `apply_close_log_clip_bodies` (`src/native/capture/pomodoro_close.rs`) fills. The
   JSON and the commit are correct. `x=` past output reuses the same close printing.

5. **The Mac page is over the docs budget.** sr.13 (4fedae8c) grew bob-mac-capture
   `docs/capture-previews.md` from 6000 to 6253 words, counted with bob-cli's
   `tools/docs` `bob_docs.markdown.count_words`. bob-cli `just docs-check` mounts it as
   `docs/reference/mac-capture/capture-previews.md`, and lint fails at the 6000-word
   `reference/` cap.

**Out of scope (already triaged and recorded on the epic; do not fix here).**

- Clippy deny errors and four failing lib tests on master: pomodoro_themes, prose ×2,
  and relation_labels. These come from the bob-cli-t1 perf epic and are recorded there.
- `docs/reference/configuration.md` and `vault-format.md` over budget. bob-cli-t2 owns
  these.
- The `tools/docs` token-coverage test. bob-cli-sz owns it.
- Tasks bob-cli-t3 (`%f`/`%o` multi-note), bob-cli-t4 (global-filter `#task` bullet),
  and bob-cli-t5 (the Mac fixture generator).

Because of these items, `just check` and `just docs-check` are red on master for reasons
this tale does not own. Verify with the targeted commands below, and compare any other
failure against a clean `git stash` tree before calling it pre-existing.

## Governing decisions

- `decisions:capture-clip-is-line-owned`: a line that writes nothing refuses with one
  coded, personalized sentence in the `%` menu, `capture-parse`, the dry-run preview,
  and the commit.
- `decisions:mac-capture-is-a-thin-client`: Bob computes every label, and the Mac
  renders `target` verbatim. No Swift change is needed.
- `decisions:capture-task-directives-are-line-owned`: same edge rule and refusal style.
- `decisions:bob-cli-releases-ride-a-daily-train`: never edit `Cargo.toml` versions or
  `CHANGELOG.md`. These are additive fixes: `fix(capture)` / `test(capture)` /
  `docs(...)`. Nothing here is a `!` break, because `target` is a display label and
  codes move from `null` to a value.

## Steps

### 1. One coded sentence per refused row

For each row in Context item 1, make the menu `disabled_reason`, the `capture-parse`
error diagnostic, and the dry-run and commit JSON agree:

- They share the same `code`.
- They share the same sentence. Compare it after stripping the
  `capture item N starting on line M: ` prefix.

Decide each code at its source instead of matching message strings:

- **Uncoded execution refusals** (link close, explicit toggle, link snooze, `%l %c`):
  thread the code the editor already uses (`invalid_pomodoro_link`,
  `unsupported_explicit_toggle`, `invalid_snooze`, `directive_not_applicable`) into the
  execution-side `CaptureItemParseError::coded` / coded `CaptureError`. Find each
  refusal where it is raised: `item.rs` (`refuse_clip_on_incompatible_kind` and the
  toggle path), `capture/plan.rs`, and `capture/snooze.rs` / `pomodoro_link.rs`. Do not
  add new entries to a substring `code_for_message` table.
- **List header:** use the resolver's `list_header_clip_error` meaning on every surface.
  Keep it personalized and teaching, in this suggested form: "`@dev` heads a list, so it
  takes no `%c`: put `%c` on each bullet that should clip". Make the editor
  (`list_header_marker_from_item` / `_from_resolved` in `item.rs`,
  `attach_list_header_marker_diagnostic` in `editor_parse.rs`) and the resolver
  (`clip_placement.rs`) return the identical string for `%c`. Keep the `%s`/`%p`
  list-header copy for those directives unchanged.
- **Same-line duplicate:** drop the menu's trailing period in
  `capture_complete/directives.rs` (the `has_other_clip_on_line` arm), or route it
  through `same_line_clip_duplicate_error()`.
- **Corpus:** extend `assert_four_surfaces`'s refusal branch to also assert this, for
  every refused row:

  ```
  menu disabled_reason == parse message == stripped dry-run error == stripped commit error
  ```

  Flip `permanent-toggle` and `link-close` to `assert_four_surfaces`, then delete
  `assert_four_surfaces_refuse` and its "codes are not unified yet" doc comment. Add
  `@bob:gap-time %z2 %c` and `https://example.com/a %l %c` rows to
  `clip_surfaces/permanent.rs`. Pin the list-header and duplicate rows with the
  sentence. Run the whole corpus. If the stronger assertion exposes another refused row
  whose sentence differs, unify it the same way. It is the same invariant.

- Update any `docs/capture.md` refusal-table copy that quotes a changed sentence.

### 2. `clips[].target` names the anchor, matching the menu

Make `clips[].target` equal the menu's destination for the same site: the menu `detail`
without the leading `→ ` and without the trailing `·`%cN` …` count hint. Examples:

- `under “Fix issue” · requirement`
- `notes on ^gap-time`
- `into **Future Work**`
- `## Research`
- `here, in place of this bullet`

Use one destination function for both surfaces, keyed by the anchor (kind, line text,
drawer or section title, existing-task block id). Do not keep two label tables. Replace
`clip_target_label`'s callers to do it:

- `clip_placement.rs` (resolver `target_label`)
- `capture/clip_sites.rs`
- `capture/pomodoro_close.rs` (Work Log sites: `Work Log · …`)

Extract the shared core of `editor_clip_destination` so the planner can call it with the
anchor it already has (`ClipAnchor` plus route and block id). Then delete
`clip_target_label` if nothing else needs it.

**Corpus:** in `assert_four_surfaces`'s accepted branch, assert for every site in draft
order:

```
clips[i].target == menu destination[i]
```

Do this on both the dry run and the commit. Cover the existing-task header, requirement,
drawer, note, slot, notebook, project row, section, record, and Work Log rows already in
the corpus modules. Document `target` in `docs/capture.md`'s JSON reference as "the same
destination the `%c` menu row names".

### 3. Project bold-section clips at the section's edge

In `plan_project_note_capture` / `render_project_note_with_clips`, strip the extra
leading tab from clip rows that land in a bold section: the owner's own `%c`, nested
lines' clips, and slots. Leave `## Tasks` rows unchanged.

Expected bytes (vault area note `cash.md`, clipboard `hello`):

- `@cash^taxes@ Taxes 2026` / `- **Research** %c` writes `## Research`, then `- hello`.
- `- **Research**` / `  - typed note %c` writes `- typed note` / `\t- hello`.
- `- **Research**` / `  - typed note` / `  - %c` writes `- typed note` / `- hello`.

Change `project_bold_section_clip_lands_under_the_section`
(`tests/cli/capture/clip_surfaces/projects.rs`) to assert the exact section bytes, and
add the nested and slot rows. `preview_rows` must still byte-equal the commit; the
corpus already asserts this.

### 4. Pomodoro close/past human output prints Work Log clip rows

In the human printer (`typed_work_log_lines` / `print_human_pomodoro_close_success`,
which `x=` past also reaches), print each typed entry's clip lines under it after its
details. Print each detail's clip lines under that detail. Indent them exactly as the
day note nests them, and tint them with the existing clip accent
(`styler.metric_hue("violet", …)`, as `preview_rows` clip rows do).

Do not change the JSON contract. Either:

- carry the lines on `PomodoroCloseTaskJson` through a `#[serde(skip)]` field filled
  from the expanded `CloseLogEntry`s, or
- render from `pomodoro_blocks` rows that carry `clip` provenance.

Slots that expanded into entries already print as entries.

Add CLI tests, modeled on the fixtures in `tests/cli/capture/clip_surfaces/worklogs.rs`
or `pomodoro_close_log.rs`. Run `bob capture --dry-run` (human format) with a running
Pomodoro linked to a task:

- `x Fixed the parser panic %c` prints the stamped entry and, beneath it, the clipboard
  line.
- `x Fixed` / `  - benchmark %c` prints the clipboard line beneath the detail.
- The `x=` past form prints the same.

### 5. Trim the Mac capture-previews page under budget

Open bob-mac-capture with `/sase_repo` (`sase repo open bob-mac-capture`) and read its
`AGENTS.md`. Then trim `docs/capture-previews.md` from 6253 to at most 6000 words, as
counted by bob-cli `tools/docs` `bob_docs.markdown.count_words`.

- Tighten prose. Keep every behavior sr.13 documented accurate: Clip-card target header,
  grouped card, saved-path dedupe, dropped repeated text, block-row clip tint,
  `--expect-clip-sha256`, and the `clip_changed` refresh.
- Docs only, with no Swift, so the macOS CI gate does not apply. Run the Mac repo's
  `just docs-check`.
- From bob-cli, confirm `uv run --project tools/docs bob-docs lint` no longer reports
  `docs/reference/mac-capture/capture-previews.md`. Only the out-of-scope
  `configuration.md` and `vault-format.md` budget errors may remain.
- Commit it in bob-mac-capture as `docs(capture): …`.

### 6. Verify

Run, from bob-cli:

- `cargo fmt --all -- --check`
- `cargo test --test cli clip_surfaces`
- `cargo test --test cli capture::`
- `cargo test -p bob-obsidian --lib native::capture`
- `uv run --project tools/docs bob-docs gen --check` (run `just docs-gen` first if clap
  help or generated references changed)
- `uv run --project tools/docs bob-docs lint`

Also run `cargo clippy --workspace --all-targets --all-features` and confirm the only
deny errors are the known out-of-scope bob-cli-t1 ones in `capture_drawers.rs`,
`relation_labels/scan.rs`, and `capture_complete/cli.rs`. Nothing may be in a file this
tale changed.

Then rerun the landing sweep with a freshly built `bob` against a scratch fixture vault
(`bob.md` with `^gap-time`, `dev.md`/`cash.md` area notes, `notes.md` with `## Ideas`).
Check every draft in Context item 1 for menu/parse/dry-run/commit code-and-sentence
equality. Check the drafts in items 2 and 3 for their target and bytes.

### 7. Close out epic bob-cli-sr (final step)

1. Run `sase bead epic-symbols bob-cli-sr`. It listed none at landing. If this tale's
   code added any `--epic-symbol` Justfile entry keyed to bob-cli-sr or a phase, resolve
   it: wire it up, privatize it, or delete it. No open bead needs an exemption.
2. Close the epic:

   ```bash
   sase bead close bob-cli-sr --note "<verification>"
   ```

   The `--note` must state:
   - steps 1-5 landed, with commit SHAs;
   - the four-surface sentence/code assertion now covers every refused corpus row;
   - `clips[].target` equals the menu destination on every accepted corpus site;
   - section bytes are exact;
   - close and past human output prints clip rows;
   - the Mac page is under budget;
   - which out-of-scope reds remain, and their owners (bob-cli-t1, bob-cli-t2,
     bob-cli-sz).

   Never use `--force` to make the close succeed. If the close is refused, fix the cause
   and close again.

3. Run `just symvision`. This repo has no such recipe, so record "no symvision recipe".
4. Set `status: done` in the frontmatter of the epic's plan file,
   `plan:202612/capture_clip_line_owned.md`. That is the PLAN path that
   `sase bead read bob-cli-sr` shows, under `sase/repos/plans/` in the workspace.
5. bob-cli-sr has no `parent_bead`, so the landing ends here.
