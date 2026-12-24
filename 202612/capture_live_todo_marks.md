---
tier: epic
title: Show task TODOs as you type in Mac Capture
goal: The draft and live preview match the idle agenda's TODO styling, each previewed
  task shows its own accurate count, and the Mac preview settles within 150 ms at
  p95 without changing editing or capture behavior.
phases:
- id: draft-marks
  title: Map task TODOs to the exact draft in capture-parse
  size: medium
  depends_on: []
  description: 'draft-marks: Add optional whole-input TODO marks from Bob''s existing
    editor parse and task detector. Own source mapping, parse fixtures and docs, and
    the parse benchmarks.'
- id: preview-marks
  title: Mark new task rows and final task diffs in capture previews
  size: medium
  depends_on: []
  description: 'preview-marks: Annotate staged task text and task headlines with the
    agenda''s marks and counts. Own preview contract tests, preview docs, and the
    dry-run benchmarks.'
- id: mac-paint
  title: Paint both surfaces in Mac Capture and verify the experience
  size: medium
  depends_on:
  - draft-marks
  - preview-marks
  description: 'mac-paint: Consume both contracts in bob-mac-capture with shared styling,
    real Bob fixtures, hosted editing and layout tests, visual review, before/after
    Mac timings, and both monitored CI gates.'
proposed_by: bbugyi200.athena.bob-cli-15e.w0--review
proposed_with: codex/gpt-6.3-astra
create_time: 2026-12-23 22:33:15
status: wip
bead_id: bob-cli-15n
---

- **PROMPT:** [prompts/202612/capture_live_todo_marks.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/capture_live_todo_marks.md)
- **BEAD:** [bob-cli-15n](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-15n/README.md)

# Show unfinished TODOs as you type in Mac Capture

Finish `bob-cli-15f`. The `bob-cli-15e` session filed this one follow-up, confirmed
across all bead statuses. Its completed work gives us the visual reference and the wire
types in bob-cli `7aa60b51` and bob-mac-capture `a9e58662`. Preserve the idle agenda's
appearance and leave `bob-cli-15e` closed. The two Rust phases can run independently.
One Mac phase integrates both against the same fixtures and handles the shared editor
and preview tests.

## What Bryan sees

Type this in the capture panel.

```text
Ship 🚀 TODO: pick [[host]] %o:agent
- [ ] TODO
```

As soon as the colon completes the title marker, **TODO:** becomes bold navy on gold.
Only _pick_ takes the warm italic ink. The link and tag keep their own colors. On the
second line the teal checkbox stays put and the bare **TODO** lights up because it fills
the requirement. Continue typing `TODO later` there and its gold disappears. Add the
colon after `TODO` and it comes back.

The preview shows the same marks on the actual lines Bob will file. A single small **⚠
TODO 2** capsule sits beside the task headline, still visible when its children fold.
Remove `%o:agent` and it becomes **TODO 2**. Resolve the last marker and the capsule
disappears without leaving a gap. The existing arming banner and confirmation still work
exactly as they do today.

Keep counts in the preview. A draft can add one note to a task with five older TODOs,
and only the staged task knows the total. Keep the editor entirely selectable, with the
same text, insertion point, line metrics, and undo history. No inline attachments, new
controls, motion, sounds, or additional warnings.

## Shared contract

Bob decides what counts. Swift paints only the marks and counts Bob supplies. Follow
`decisions:task-todos-ask-but-never-block`, `decisions:mac-capture-is-a-thin-client` and
`decisions:capture-keystrokes-have-latency-budgets`. Use `src/native/task_todos.rs`, its
`display.rs` and `docs/task-todos.md` as the authority. Keep `agent_todo`, its digest,
approval, completion, submission and written Markdown independent of display. Show marks
whether or not Bob asks about arming a task. No changes to the marker grammar, Obsidian,
or the vault.

Use the agenda's `TodoMark` and `TodoPill` unchanged. Every range is zero-based,
half-open, and measured in UTF-8 bytes of the string named here.

| Reply and location                                                               | Range basis for `todo_marks[]`                    | Where `todo` goes                                    |
| -------------------------------------------------------------------------------- | ------------------------------------------------- | ---------------------------------------------------- |
| `capture-parse` root                                                             | Whole unmodified `input`, even for multiple items | Nowhere                                              |
| `capture` item `preview_rows[]`                                                  | That row's exact `text`, indentation included     | On a task's own headline row only                    |
| Batch `task_blocks[].lines[]`                                                    | That line's final `text`, indentation included    | On each task's own headline, including a nested task |
| New task shown only through the standard fallback stack, e.g. a project's `^prj` | Item `task_line` via `task_line_todo_marks`       | On the item, only when it supplies that headline     |

The example's parse adds just this field, with no trailing newline in the example input.

```json
{
  "todo_marks": [
    { "header_range": [10, 15], "body_ranges": [[16, 20]] },
    { "header_range": [45, 49], "body_ranges": [] }
  ]
}
```

The preview headline adds `"todo": {"count": 2, "armed": true}`. Its ranges differ from
the draft's because Bob adds a checkbox, task tag, and metadata. Send `faded: true` only
for closed-task marks. Omit empty mark lists and unknown, closed, or zero pills. Decode
and render the two fields independently. A title can have a pill with no marks when only
its children contain TODOs. Keep all versions, grammar and terminal output unchanged.
Without decoration, the JSON must remain byte-identical. Older apps ignore the fields.
New apps with older Bob keep today's rendering.

Scope is authored task text and task blocks. Keep status and destination summaries,
picker rows, historical before-images, saved-recipe reference panes and generated link
captions as they are. Never go fetch a linked task to decorate a summary.

## 1. Draft marks · bob-cli

1. Add one optional display layer to `CaptureParseResult` in
   `src/native/capture_parse.rs`. Compute it from the editor items before they are
   collapsed to first-item fields. Skip all new work after a cheap negative check for
   `TODO`. Keep `spans` byte-for-byte intact. Swift's `validatedSpanRanges` rejects
   _all_ syntax on an overlap, and a recipe payload already occupies the bytes a TODO
   can cover.
2. Add a small pure projection beside the editor parser. Use the resolved
   `EditorItemParse`, `ReqHost::from_mode`, `classify_project_row`,
   `AuthoredSubBullet.source` and recipe payload ranges. Retain the actual body token
   coordinates at the point the parser strips directives, route, list prefix, IDs and
   relationship markers. See `LineEditorParse.body_tokens`, `line_title_range` and
   `with_line_clip`. Carry a map of copied slices to absolute input bytes across joins,
   escapes and whitespace normalization. Never locate a normalized body with a string
   search. Two identical lines can belong to different tasks.
3. Feed the detector an in-memory task block for each applicable item with structural
   prefixes and indentation supplied by its resolved shape. Use a synthetic open owner
   for notes on existing tasks. The editor marks what the user typed, while the preview
   resolves the saved owner's status. Use the existing in-memory Tasks defaults with the
   canonical task filter for this lexical projection. Use `NoteTodos::read` and `marks`
   on these lines, mapping the results back through the copied slices. No new vault
   lookups, clipboard reads, capture planning, or second marker recognizer. Preserve
   context through lines with no markers, including comments, checked ancestors and
   fences. Reset it at item boundaries. A valid recipe has its own comment scope.
4. Include plain, routed, list and Pomodoro task titles, existing-task notes and
   requirements, drawer contents, eligible checklist children, new project task rows and
   valid inline or fenced recipes, including recipe-only edits. Handle
   `EditorMode::TaskSaseBlock` explicitly via the parsed `sase_block` intent.
   `ReqHost::from_mode` returns `Ineligible` for that mode because it has no requirement
   host. Test `@work+ship %sase: TODO: verify` both alone and with a note. Use the
   resolved owner for each row. Exclude drawer names, moves, sections, standalone notes,
   records, notebooks, logs, answer rows and invalid recipes. Leave unresolved regions
   plain while preserving other proven marks. A title consisting only of `TODO` stays
   plain.
5. In `new_template`, reuse the existing masked definition, row parses and
   `TemplateInstance.source_map`. Mark directly attributable source only. A quoted
   field's source range includes its quotes and escapes, while expansion uses the
   decoded value. Map through the actual copied bytes or omit an unprovable range. Test
   a smart-quoted field with a multibyte character and an escape before the marker, plus
   a literal after escaped braces. Keep placeholders and syntax intact, coalesce
   repeated literal marks and omit ambiguous or assembled headers. Expanded task
   previews still get independent marks. On every path require a whole contiguous header
   and intersect bodies with surviving authored text. Never bridge consumed syntax or a
   line break. Emit sorted, non-overlapping ranges once per draft.
6. Test byte slices in `tests/cli/capture` and the parser. Cover the example, multi-byte
   owners, decomposed accents, CRLF, repeated words, extra spaces, list headers, global
   routes, mixed batches, templates, multiple headers, stubs turning into prose, and
   incomplete input. Exercise nested exclusions, inline code, URLs, fields, links,
   comments, and valid and invalid recipes against
   `tests/fixtures/task_todos/vectors.json`. Verify the old response after removing the
   new field, including diagnostics and completion ranges. Document the parse field in
   the parse section of `docs/capture.md` and the parse entry in
   `docs/reference/json-capture.md`.

Respect `decisions:capture-bullets-mirror-the-task-block`,
`decisions:task-reqs-are-met-with-their-task`, `decisions:drawers-keep-their-names`,
`decisions:existing-task-links-carry-notes`, `decisions:capture-notes-carry-task-edits`,
`decisions:capture-edits-sase-blocks`,
`decisions:capture-task-directives-are-line-owned` and
`decisions:notebook-routes-write-notes`.

## 2. Preview marks · bob-cli

1. Add serde-omitted annotations in `capture/output.rs` (`PreviewRowJson` and fallback
   `CaptureItemResult`) and `capture/block_diff.rs` (`BlockLineJson`). Populate them on
   successful JSON previews and the corresponding committed result alike, before
   `CaptureResult` clones the first item. Keep ordinary item order, text, depth, role,
   clip provenance and existing coverage.
2. For a newly created task or Pomodoro task, use the **settled** rows from
   `capture/plan.rs`, after canonicalization and
   `refresh_settled_created_task_previews`. A normal new task has no `task_blocks` and
   often no ID. Map its complete ordered block by row ordinal, skipping any section
   prefix. Include reordered requirements, the Notes drawer, recipe, and actual
   clipboard lines. Use `NoteTodos` with the planner's task settings. Scan the block
   alone only when it has the same context as the staged note. A comment can start
   before the task and hide a marker inside it (shared vector `TT26`). In that case use
   the staged note's shared index and the task's insertion position forwarded through
   later edits. Test this with an ID-less task and check that marks and the pill agree
   with the saved note. Avoid scans for unmarked blocks. Never manufacture a diff card
   or an ID to get a count.
3. For tasks also touched later in the batch, prefer the final staged owner located by
   target and stable identity or forwarded line. Use the final owner for the whole count
   and armed state, even if later rows are absent from an earlier card. For the fallback
   project headline use its staged `^prj` block alone. Never count the project's other
   tasks or Notes section. Attach marks only where the source row and displayed bytes
   can be proven to correspond. Omit uncertain annotations and suppress a duplicate pill
   when the same task's final diff owns it. Test the case where a later edit contributes
   the only TODO even though the first item contains no marker.
4. In `TaskBlockTracker::finish` in `capture/task_blocks.rs`, reuse each target's
   grouped `final_scan` and `final_text`. Reuse the same display index across cards on
   that snapshot, including new tasks that need note context. Avoid calling `peek_text`
   or `loaded_texts` per task, as both clone note contents. Gate the index on marker
   presence in the displayed blocks, so unrelated TODOs elsewhere in a large note don't
   slow every edit. Walk from `final_start` as merge origins do. Removed rows neither
   consume an after-line nor receive marks. Changed rows decorate only their final text.
   Count hidden rows, keep nested tasks separate, and leave removed/old text in its
   existing dim diff treatment. Shared line types must leave ledger and section rows
   alone.
5. Test the new-task path without an ID or task block, type and route variants, a task
   whose only marker is in a child, a clipboard stub, a folded run, an edited recipe,
   identical siblings around a deletion, moved and closed tasks, project fallback, a
   later same-draft edit and a created merge target. Compare JSON to detector records on
   the actual written synthetic notes at fixed time. Check first-item parity,
   dry-run/write parity, no writes on preview, and unchanged `agent_todo` prompts,
   refusals and digests. Add counters for one display index per relevant final note and
   zero extra file opens. Cover many tasks in one note to catch tasks-times-lines
   regressions.
6. Update the preview sections of `docs/capture.md` and
   `docs/reference/json-capture.md`, plus “What you see” in `docs/task-todos.md`.

Follow `decisions:task-block-anatomy`, `decisions:task-owned-sase-blocks`,
`decisions:questions-file-before-done`, `decisions:capture-clip-is-line-owned`,
`decisions:capture-clip-modifiers-say-file-and-now`,
`decisions:capture-percent-o-tags-tasks` and `decisions:same-capture-dependencies`.

## 3. Mac Capture

Open `bob-mac-capture` with `/sase_repo` and read its `AGENTS.md`. Work from a build of
bob-cli containing both phases. Generate deterministic fixtures from an isolated
synthetic vault with a fixed clock, beside `Scripts/generate-agenda-todo-fixture.sh`.
Include parse and dry-run JSON for the same drafts and register the generator in the
existing fixture checks.

**One rendering treatment.** In `CaptureModels.swift`, decode the optional fields on
`CaptureParseResponse`, `CapturePreviewRow`, `CapturePomodoroBlockLine` and
`CaptureCommandSuccess` with `CaptureTodoMark.swift`'s tolerant helpers. Preserve
default initializers and `Codable`. The agenda types currently only decode, so add
symmetric encoding of byte pairs and pills where needed. Validate bounds, order and
character boundaries against the exact source, using `CaptureTextRanges`. Malformed
decoration can lose paint only. Never lose syntax, a row, a preview, or a parse. Skip
range work on an empty list.

Share the agenda's attribute helpers, `TodoMarkTone`, `TodoMarkPalette` and
`CaptureTodoPillView`. Keep navy `#00005F` on `#FFD700`, italic body `#8A5200` in light
and `#E8B765` in dark, and the muted 24% gold wash on closed headers. Preserve existing
strong emphasis. Reuse the orange ring and text warning glyph for armed tasks. Keep all
current type sizes and baselines.

**Editor.** Paint in `CapturePanelModel.applyHighlighting` inside the current
selection-preserving `editor.transformAttributes`. Require matching generation, client
and byte-identical `parse.input`, draft and live text. Compare UTF-8 with
`elementsEqual` because Swift string equality accepts canonically equivalent text with
different byte offsets. Keep the existing range-selection deferral. Also check the live
editor snapshot (`readSaseEditor`) when available. Defer the transform during marked
text or a live range selection, including late language-server paints. Verify repaint
with the current parse on composition end or selection collapse. Clear inherited
attributes on the next paint, even when the last marker was erased. Keep syntax chips,
links, placeholders, and diagnostics intact. Inside a payload, paint the TODO header
over base ink, keep explicit LSP token colors in the body and preserve diagnostic
underlines. Test late LSP repaint and picker wash removal. Respect
`decisions:recipe-completion-has-one-contract`. Never put marks into `paintedSpanRanges`
or trigger analysis from painting.

**Preview.** Carry the metadata through `CapturePreviewRowPresentation` to
`PreviewBlockStackView` in `CapturePanelView.swift` and through
`CaptureTaskBlockPresentation` and `CaptureBlockDiffRow` to `BlockDiffCard`. Use the
existing coverage rules. Preserve exact selectable characters. The agenda's
delimiter-stripping parser would change them. Shift marks by the exact leading bytes
trimmed in diffs with `CaptureTodoMark.marks`. For marked stack rows use the
byte-preserving `CapturePomodoroLineTokens.tokenizeTaskRow` to protect tags such as the
generated `#agent` inside a body range. Intersect ranges with token runs in source order
before splitting at a requirement checkbox. Retain code, field, tag, link, ID, strike
and gutter styles, including clip and diff washes. Keep the existing plain fallback for
unannotated rows. Paint a fallback headline only on its own `task_line`.

Keep the pill beside its title with the agenda's spacing and width priority. Let the
text wrap first, without clipping the ring or shifting the gutter. Use the pill's
accessibility label once in the **combined** item or task summary, including the armed
wording. Update `previewSpokenLines` and
`CaptureTaskBlockPresentation.accessibilitySummary` since the outer labels override
individual row labels. Preserve clipboard prefixes and fold actions. Include decoration
in presentation equality and any size caches. Held previews keep their own marks until
replaced. Never apply old ranges to fresh text or use held state to authorize a write.

**Proof.** Add portable decoding, range, token and VoiceOver tests. Extend hosted
editor, preview row, hold and height tests for rapid edits and deletes, selection,
paste, undo, IME composition, stale replies, unchanged copy text, and a pill-only
update. No untimed async waits. Use `RenderFixtureWriter.writeHosted` so the native
editor appears in the PNGs. Render the draft and preview together at normal and minimum
widths in light and dark modes, including increased contrast. Inspect actual CI PNGs
beside the agenda, including an armed long title, teal requirement, faded task, folded
note, and a gold mark on a tinted diff. Verify the editor font really shows bold and
italic. Update the Mac `docs/capture-panel.md`, `docs/capture-previews.md` and
`docs/agent-todos.md`.

## Performance and delivery

- Before editing each lane, retain a release build of the untouched base and measure it.
  Repeat with the candidate on the same warm vault and hardware. Use
  `scripts/dev/bench_capture --json -w 2 -r 20 -b BASE -b CANDIDATE` per
  `docs/develop/capture-performance.md`. Use `--only` for
  `parse-plain,parse-typed,parse-link,parse-after-commit` or
  `dry-run-plain,dry-run-typed,dry-run-routed,dry-run-link`. Also run
  `--only parse-link,dry-run-link --link-draft "$draft"` with the example, a long
  multiline draft and an existing-task note edit. Confirm each run actually exercises
  its intended payload. Record revisions, samples, p50/p95 and bytes before and after in
  phase notes. The negative path adds a substring check, the positive path scales with
  input and relevant staged text. Keep one latest-wins request per lane, no new
  processes or vault walks.
- Mac phase owns paired reference Mac timings with both changes together. Use the same
  warm real vault read-only, with private builds and caches. Pair the pre-feature app
  and CLI, then the candidate app and CLI. Repeat the CLI benchmarks on the Mac,
  including `parse-after-commit` for the **≤25 ms** first-parse budget. This uses
  private caches without a vault write. For the app, give
  `Scripts/capture-perf-report --input LOG --format json` signposts from one process,
  session and scenario per log (see `docs/diagnostics.md`). The report pairs edits by
  generation, which can repeat across launches. Record counts, p50 and p95 for
  `apply-parse-ui`, `keystroke-to-paint` and `preview-settled`. For new and edited tasks
  separately, measure 20 settled edits per build, including corrections and the last
  edit of rapid bursts. Check that each intended final edit actually settled. Superseded
  keystrokes may have no sample. Mac p95 from last edit to `preview-settled` must stay
  **≤150 ms** for each case. A missed budget or regression over 20% blocks landing under
  the latency decision. Investigate and remeasure. CLI timings and athena floors alone
  cannot establish Mac app latency.
- Read `docs.md` via `/sase_memory_read` before docs edits. Run bob-cli
  `sase tool run check` and `just docs-check`. Land the additive bob-cli contracts
  first. Preserve versions and changelog under
  `decisions:bob-cli-releases-ride-a-daily-train` and
  `decisions:mac-bob-comes-from-ci-builds`. Use `/sase_monitor` for long commands. Use
  only synthetic vaults for writes.
- Follow the Mac repository's formatting and compile rules. Run `just portable-check`,
  `just docs-test` for the fixture script and `just docs-check`. Read `tailnet.md`
  before Mac access. Best-effort compile a disposable Mac copy without Git or build
  products via `Scripts/bundle.sh` and `just typecheck-tests`, then remove it. Never
  install or change Bryan's checkout. Run `Scripts/macos-ci-check` before landing Swift
  and `Scripts/macos-ci-check --landed` after **every** push through `/sase_monitor`.
  Only the script's verified match can finish early. Inspect every failed step. Do not
  close with unverified macOS CI.
- The land agent checks both pushed revisions, the visual review and performance
  results. Read `sase_beads.md` again before closing. Explicitly close the standalone
  feature with
  `sase bead close bob-cli-15f --note "<both SHAs, CI, measured Mac p95 and how to check the example>"`
  once all work is verified. Handle the epic's own close separately. If verification is
  outstanding, leave the feature open and say exactly what remains. Tell Bryan both
  updated builds are needed to see the marks.
