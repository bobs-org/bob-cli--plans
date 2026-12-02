---
tier: tale
size: medium
title: Land grammar 41 line-owned clips (bob-cli-sr.5.1)
goal:
  Fix the notebook child-line %c duplication the cutover left behind, finish the
  grammar-41 help and docs, then close epic bob-cli-sr.5.1 and its parent phase
  bob-cli-sr.5.
proposed_by: bbugyi200.apollo.bob-cli-sr.5.1.land
proposed_with: claude/opus
bead: bob-cli-sr.5.1
status: done
---

- **PARENT:**
  [202612/capture_clip_grammar_41.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_clip_grammar_41.md)
- **BEAD:**
  [bob-cli-sr.5.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-sr/bob-cli-sr.5.1.md)
- **AGENTS:**
  - [bbugyi200.apollo.bob-cli-sr.5.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-sr.5.1.land.md)
- **COMMITS:**
  - [aa8c801](https://github.com/bobs-org/bob-cli/commit/aa8c801a5e8692cbf6168501c53b982ad5b00a91)
    — fix(capture): stop notebook child-line %c duplicating onto the parent
  - [c9a7d72](https://github.com/bobs-org/bob-cli/commit/c9a7d72cec3e10302476debf6db04ac11c1d275d)
    — docs(capture): finish grammar-41 clip help and docs

# Land grammar 41: line-owned `%c` (bob-cli-sr.5.1)

## Context

Epic **bob-cli-sr.5.1** (`plan:202612/capture_clip_grammar_41.md`) implements phase
**bob-cli-sr.5** of the outer epic **bob-cli-sr**
(`plan:202612/capture_clip_line_owned.md`). All five epic phases are closed. Commits
`729ae779`, `cb610dd7`, `c02481d9`, `716b617a`, and `52db8a37` (the single
`feat(capture)!` grammar 40 → 41 cutover) carry the work. The epic's land agent verified
it and found two pieces of remaining epic work, below. This tale finishes them and then
performs the landing closeout. Nothing resumes this landing afterwards, so the final
step must close the epic and its parent phase.

**Verified by the land agent (no action needed):**

- `GRAMMAR_REVISION` is 41 with its doc comment. The grammar-40 ownership adapter is
  gone, `%c` is `DirectiveScope::Content`, and public parsing is line-owned. Real-CLI
  checks place clips in every accepted context: the `!` vector (`Fix thing` /
  `- child note %c` nests under the child), parent placement, requirements, drawers,
  slots, lists, sections, and existing-task single notes. Checkbox escaping at new
  anchors works. The new refusals fire before any clipboard read: same-line duplicate,
  textless requirement, slot with children, task-minting slot, and list header.
- `clips[]` and the legacy `clip` aggregate are correct, `preview_rows` match the
  committed bytes, and capture-parse anchors are present.
- Master CI on `52db8a37` (run 46819894733): lint is green and all 4523 CLI tests pass.
  The only failures are 15 `highlights_ref::create::meet_route` lib tests, which fail
  with "pandoc command not found". They predate the epic and are tracked as task
  **bob-cli-sy**.
- Bob Mac Capture gates on `grammar >= 15` and already renders `preview_rows`, so
  grammar 41 needs no Mac change. `clips[]` decoding is outer phase bob-cli-sr.13.
- Post-epic commits on master need no integration changes.
- Follow-up triage is done and recorded on bob-cli-sr.5.1. It created task bob-cli-sy
  and added four `DISCOVERED ISSUE` notes on bob-cli-sr. Do **not** re-triage those
  items or file beads for them.

Governing decisions: `decisions:notebook-routes-write-notes` (notebooks hold note
bullets only; keep `notebook_holds_no_tasks`),
`decisions:capture-bullets-mirror-the-task-block` (each authored line keeps its own
place), `decisions:capture-sigils-say-where-what-how` (sigils unchanged; only `%c`
ownership moved), `decisions:mac-capture-is-a-thin-client` (Bob owns anchors and preview
bytes), and `decisions:bob-cli-releases-ride-a-daily-train` (never edit `Cargo.toml`
versions or `CHANGELOG.md`; this tale is not a contract break, so use plain
`fix(capture):` / `docs(capture):` subjects, never `!`).

## Step 1: Fix the notebook child-line `%c` duplication (epic-caused bug)

**Defect.** In a notebook, a child-line `%c` also creates a spurious parent site, so the
clipboard is written twice. Reproduce it with a fixture vault holding notebook
`dev_tools.md`, set up as `vault_with_notebook` does in
`tests/cli/capture/notebook_notes.rs`, and a clipboard that prints `COPIED EVIDENCE`:

| Draft                                             | Today's bytes (wrong)                                                                 | Correct bytes                        |
| ------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------ |
| `@dev_tools Note title` / `- child note %c`       | `- Note title …` / `\t- child note` / `\t\t- COPIED EVIDENCE` / `\t- COPIED EVIDENCE` | no trailing `\t- COPIED EVIDENCE`    |
| `@dev_tools Note title` / `- %c` / `- b`          | slot rows, `- b`, then the clip **again**                                             | `\t- COPIED EVIDENCE` / `\t- b` only |
| `@dev_tools` / `- a` / `  - b %c` (notebook list) | clip under `b` **and** under `a`                                                      | only under `b`                       |

The JSON shows a `clips[]` site 0 anchored to the parent (`kind: note`, text
`Note title`) even though the parent line has no `%c`.

**Root cause.** `refuse_notebook_item_markers` in
`src/native/capture_language/notebook.rs` ends with `Ok(directives.clip)`. Here
`directives` comes from `directive::resolve_item_scoped(&collect_item(item))`, which
still folds _any_ line's `%c` into `directives.clip`. Every notebook claim path then
passes that value to `finish_notebook_claim` (and the editor-view builders) as the
**parent-line** clip, while `notebook_sub_bullets` also keeps the child's own clip. The
ordinary item path already does this correctly: `item.rs` uses
`clip_placement::clip_request_in_range` on the parent line's `raw.start..raw.end` (see
`finish_clip_ownership` and the `clip` binding near `resolve_item_scoped` in `item.rs`).

**Fix.** Make `refuse_notebook_item_markers` return only the first line's request:

```rust
Ok(item.lines.first().and_then(|parent| {
    super::clip_placement::clip_request_in_range(
        &occurrences,
        parent.raw.start,
        parent.raw.end,
    )
}))
```

Keep `resolve_item_scoped` for its `%n` / `%l` / duplicate / invalid-marker checks. In
every caller the note's own line is `item.lines.first()`: plain notes, forced notebook
routes, list members, section fan-out children, and sub-note fan-out children. The land
agent prototyped exactly this change. It fixed all three rows above and kept these
working: `@dev_tools %c` (bodyless direct clip), `@dev_tools+existing %c`,
`@dev_tools+existing` / `- sub a %c` / `- %c`, and `@dev_tools#Git` / `- a %c`. Existing
`cargo test --lib -- notebook clip` (315) and
`cargo test --test cli -- capture::notebook capture::clip` (94) still passed. Leave
`refuse_notebook_create_markers` alone; notebook creation still refuses any `%c` until
outer phase bob-cli-sr.7. Also audit the editor-view callers in the same file (the
`notebook_editor_*` / `NotebookEditorView` builders that call
`refuse_notebook_item_markers`). With a parent-only clip they must still report no
`notebook_note` need for a bodyless note whose only content is a child site or slot. Add
a unit test if one is missing.

**Tests (must fail before the fix and pass after).**

1. `tests/cli/capture/notebook_notes.rs::notebook_child_bullet_strips_consumed_clip_marker`
   is stale. Its message still says "clip should file as a sibling until line-owned
   clips", and its `contains("\t- COPIED EVIDENCE\n")` check also matches the nested
   line, so it passes either way. Rewrite it to pin the exact grammar-41 block,
   `- Note title [created::…]\n\t- child note\n\t\t- COPIED EVIDENCE\n`, and assert that
   `COPIED EVIDENCE` appears exactly once in the notebook.
2. Add CLI regressions in the same file (real fixture vault, `BOB_CLIPBOARD_CMD` script)
   for the slot row and the notebook-list nested row above. Assert exact committed
   bytes, exactly one copy of the clip, and dry-run `preview_rows` text joined equals
   the inserted block.
3. Add a structured assertion in `src/native/capture/tests/clip_sites.rs` (or the
   notebook parser tests) that a child-only notebook draft yields `parsed.clip == None`
   and a single `clips[]` entry anchored to the child.

## Step 2: Finish the grammar-41 help and docs (epic step 5 gaps)

The cutover phase updated only the directive table, slot sentence, grammar-revision
lines, and JSON references. Read `docs.md` with your `/sase_memory_read` skill first.
Describe only the contexts enabled today. Existing-task multi-note bullets, notebook
creation, project rows, records, and Work Logs still refuse. Do not present the outer
epic's future placement matrix as supported.

1. **`bob capture --help`** in `src/native/capture/cli.rs` (the `%` directive paragraph
   of the long help, around "Append a `%` directive at either edge"):
   - Replace "`%c` reads the clipboard into child bullets of this item" with the
     line-owned rule: `%c` files the clipboard beneath the line it is typed on (the new
     task, or that note, requirement, or drawer bullet), and a bullet holding only `%c`
     is a slot whose place the clipboard lines take.
   - Replace "Each directive appears at most once per item" with: `%n`, `%t`, and `%l`
     appear at most once per item; `%c` at most once per physical line.
   - Make the `--clip` sentence say it injects a parent-line `%c` only when no line of
     the item has `%c`.
   - Optionally tighten the short `clip_arg()` help to the same meaning. Then run
     `just docs-gen` to regenerate `docs/reference/cli/capture.md` and any help goldens.
2. **`docs/reference/capture-syntax.md` `### %c / %c<N> {#percent-clipboard}`**: add the
   line-owned rule, slot replacement, the once-per-line rule
   (`duplicate_capture_marker`), and the one meaning change since grammar 41. Keep the
   existing anchors and examples.
3. **`docs/capture.md`**:
   - In `### Directives (%)`, the prose still says the grammar "recognizes item
     directives … and task directives". Make it name all three scopes (item, content,
     task) to match the table.
   - In `### Clipboard`, open with the rule. Add a short list of where a site lands
     today: the new task (with requirements present, into `**Notes**`); a note bullet; a
     requirement (stays under it); a drawer title (becomes its entries); a nested
     bullet; a slot (in place); the same-line existing-task note and clipboard-notes
     forms; list bullets, section bullets, notebook notes and sub-notes, fan-out, and
     merge-in. Call out the one meaning change and its one-edit restore
     (`Fix thing %c`).
   - Change "every `%c` item sees the same live value" and "every `%c<N>` item takes" to
     say _site_.
   - In the `--clip` / `--no-clip` paragraph, say `--clip` adds nothing when any line
     already has `%c`, and that `--no-clip` dry runs report `not_read` for every site in
     `clips[]`.
4. Run `just docs-check`. If a word budget trips on a page you touched, tighten your own
   prose rather than deleting unrelated content.

## Step 3: Verify

- Focused: `cargo test --lib -- notebook clip` and
  `cargo test --test cli -- capture::notebook capture::clip`, then the full
  `cargo test --test cli -- capture::clip_surfaces`.
- Gates: `just check` (fmt, clippy, every test binary) and `just docs-check`. Do **not**
  run `just check-full`. Hand long commands to `/sase_monitor` or run them in the
  foreground with a generous timeout. Never end the turn waiting.
- If a failure also reproduces identically on a clean checkout of the pre-change tree
  (for example bob-cli-sy's pandoc-dependent `meet_route` tests on a host without
  pandoc), it is not this work. Record the exact evidence with
  `sase bead note bob-cli-sr.5.1 "..."`, and do not block the closeout on it. A failure
  this tale causes must be fixed.
- Commit with plain `fix(capture):` / `docs(capture):` subjects. No `!`, and no
  `Cargo.toml` or `CHANGELOG.md` edits.

## Step 4: Close out epic bob-cli-sr.5.1, then parent phase bob-cli-sr.5

Perform this in the same turn as the final code. It must not wait for this work's own
commit SHA, push, or CI result.

1. Run `sase bead epic-symbols bob-cli-sr.5.1`. For each listed `--epic-symbol` entry,
   resolve the symbol per the Symvision epic-whitelist policy: wire it up, privatize it,
   add a non-test pragma, or delete it. Re-key the `justfile` line to a still-open bead
   only when that later bead genuinely still needs the exemption. (The land agent saw
   none, but recheck.)
2. Close the epic: `sase bead close bob-cli-sr.5.1 --note "<verification>"`. The note
   must cover: the land agent's verification above (single grammar 40→41 boundary in
   `52db8a37`, adapter removed, `%c` content-scoped, line-owned placement and refusals
   checked on real CLI drafts, `clips[]` / legacy `clip` / anchors / `preview_rows`
   correct, CI on `52db8a37` green except bob-cli-sy, Mac compatible, no integration
   changes needed, follow-up triage recorded on the epic); the notebook duplication fix
   and its regression tests; the help/docs completion; and this tale's `just check` /
   `just docs-check` results. Never use `--force` to make the close succeed. If it is
   rejected for leftover `--epic-symbol` entries, finish that cleanup and close again.
3. Run `just symvision` and confirm the whitelist is clean.
4. Set `status: done` in the frontmatter of the epic's plan file. That is the PLAN path
   `sase bead read bob-cli-sr.5.1 -r "Need the PLAN path to mark it done"` prints for
   `plan:202612/capture_clip_grammar_41.md`. Change nothing else in that file.
5. Parent phase **bob-cli-sr.5** (a phase of the outer epic bob-cli-sr). Re-read it with
   `sase bead read bob-cli-sr.5 -r "Verify the child plan completed the phase"`. Confirm
   its description is fully delivered: `%c` content scope, one site per physical line,
   slots, child anchors, a shared snapshot with per-site plans and atomic rollback,
   per-site `clips[]`, the capture-parse `anchor`, every grammar-40 context still
   accepted, and grammar 41. Run `sase bead epic-symbols bob-cli-sr.5` and resolve any
   entry as in sub-step 1. Then close **only** that phase:
   `sase bead close bob-cli-sr.5 --note "<what you verified>"`. Do **not** close, note,
   or otherwise advance the outer epic **bob-cli-sr** or any of its other phases
   (bob-cli-sr.6 … bob-cli-sr.14); its own land agent owns them. Do not edit
   `plan:202612/capture_clip_line_owned.md`.
