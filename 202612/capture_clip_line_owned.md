---
tier: epic
title: "Line-owned %c: the clipboard lands where you type it"
goal: "`%c` files the clipboard beneath the line it is typed on, on every line that
  writes a block, so the screenshot draft (`@bob+gap-time` / `- [ ] Fix issue %c`) and
  every other note-bearing context just works. Every line that writes nothing refuses
  honestly and identically in the `%` menu, `capture-parse`, the dry-run preview, and
  the commit. Bob sends exact preview rows so Bob Mac Capture shows each clip, tinted,
  exactly where it will land.

  "
decisions:
  bare_close_clip:
    ask:
      When `%c` stands alone as a Work Log entry (`x %c`, `- %c` under `x`), should each
      clip line log as its own entry?
    choices:
      entries:
        Each clipboard line logs as its own stamped Work Log entry, like any `%c` slot
      refuse: Refuse with a rewrite that asks for entry text (`x <text> %c`)
    default: entries
    why: The slot rule already says a bullet that holds only `%c` becomes the clip lines
    answer: entries
  star_entry_clip:
    ask:
      When a `*` Work Log entry carries `%c`, should every worked task's copy of that
      entry get the clip?
    choices:
      every:
        Every copy nests the same clip bytes from one read, like multi-target fan-out
      first: Only the first worked task's copy carries the clip
    default: every
    why:
      The clip is part of the entry, and fan-out already puts one read at many targets
    answer: every
  record_checkbox:
    ask:
      When clipboard lines filed into a record note start with a checkbox, should Bob
      escape them so the capture succeeds?
    choices:
      escape:
        Escape to `\[ ]` so the capture succeeds and `bob records check` stays green
      refuse: Refuse with a teaching error, like notebooks' `notebook_holds_no_tasks`
    default: escape
    why: A copied excerpt should not block a record; imported content stays inert
    answer: escape
  memory_clip_decision:
    ask:
      Record a new decision that `%c` is line-owned, and mark the two older capture
      decisions it partly supersedes?
    memory:
      - decisions
    default: false
    answer: true
  memory_project_glossary:
    ask:
      Update the Project Note Capture glossary entry so it no longer says project drafts
      refuse every `%c`?
    memory:
      - glossary:project-note-capture
    default: false
    answer: true
phases:
  - id: clip-agree
    title: One clip placement resolver behind every surface
    depends_on: []
    size: medium
    description:
      "clip-agree: add one pure clip placement resolver, shared by the item parser,
      `capture-parse`, and `%` completion, so the menu, editor, dry-run, and commit
      refuse the same `%c` contexts with the same coded, personalized sentence. Start
      the four-surfaces corpus test. Closes bob-cli-gk. Not breaking."
  - id: clip-bug-fixes
    title: Fix the live %c data-loss and notebook defects
    depends_on: []
    size: small
    description:
      "clip-bug-fixes: make `@route+id [ ] text %c` write its clip nested under the new
      requirement (bob-cli-so), stop notebook child bullets leaking a literal `%c`, and
      stop bodyless notebook clips writing an empty wrapper bullet (bob-cli-sp).
      Regression tests for all three."
  - id: preview-rows
    title: Exact preview rows on the capture JSON wire
    depends_on:
      - clip-agree
    size: medium
    description:
      "preview-rows: add an additive `preview_rows[]` ({text, depth, role}) to every
      capture item that writes a new block. The rows are a projection of the exact
      staged bytes, roles survive requirement canonicalization, and human output prints
      from them. This fixes today's requirement Notes-drawer preview drift."
  - id: mac-preview-rows
    title: Bob Mac Capture renders Bob's preview rows and refusals once
    depends_on:
      - preview-rows
    size: medium
    description:
      "mac-preview-rows: in bob-mac-capture, prefer `preview_rows` over stitching,
      render clip rows tinted at their real indentation, and show a coded Bob refusal
      once with Copy Diagnostic and no Retry (Retry stays for I/O failures). Gate the
      work on macOS CI."
  - id: clip-line-owned
    title: "Grammar 41: %c becomes line-owned"
    depends_on:
      - clip-agree
      - clip-bug-fixes
      - preview-rows
    size: large
    description:
      "clip-line-owned: the one `feat(capture)!` break. `%c` gets content scope; each
      physical line owns at most one clip site; marker-only bullets become slots. Child
      sites anchor under their own line, and the shared snapshot and per-site clip plans
      keep one read and atomic rollback. Adds per-site `clips[]` and capture-parse
      `anchor`, keeps every context that accepts `%c` today working, and bumps grammar
      to 41."
  - id: clip-existing-tasks
    title: Clips on existing tasks, links, and fan-out
    depends_on:
      - clip-line-owned
    size: medium
    description:
      "clip-existing-tasks: lift the `multi_note_marker` clip refusal so the screenshot
      draft, `@route+id#drawer` bullets, a header `%c` with bullets, non-close
      `@route:id` link notes, `@route+id &dep %c`, and multi-target bullets all place
      line-owned clips. Uses the shared resolver and the corpus."
  - id: clip-notebooks
    title: Clips throughout notebooks
    depends_on:
      - clip-line-owned
    size: medium
    description:
      "clip-notebooks: line-owned clips and slots in notebook notes, sub-notes, notebook
      lists and `#Section` bullets, plus notebook-creation seeding (`@parent^id@ Summary
      %n %c` and seed bullets). Keeps `notebook_holds_no_tasks`."
  - id: clip-projects
    title: Clips in project-note rows, section lists, and Pomodoro notes
    depends_on:
      - clip-line-owned
    size: medium
    description:
      "clip-projects: line-owned clips on project-note `## Tasks` rows, their nested
      lines, and bold sections, while the project parent line stays honestly refused.
      Also adds section-list slots and bodyless `%n %c` Pomodoro notes."
  - id: clip-worklogs
    title: Clips in Pomodoro-close and past Work Logs
    depends_on:
      - clip-line-owned
    size: medium
    description:
      "clip-worklogs: `%c` on `x` / `x=` inline entries, Work Log bullets, star bullets,
      and detail bullets nests under the stamped entry. Bare and star behavior follow
      the plan decisions; link closes and the `x=` all-link tail stay refused with
      rewrites."
  - id: clip-records
    title: Clips in record notes
    depends_on:
      - clip-line-owned
    size: medium
    description:
      "clip-records: `%c` on record create and update parent lines files into `##
      Notes`, on note bullets nests or slots, and on bold sections lands under `##
      <Section>`; `field::` values stay opaque. Clipboard checkbox lines follow the
      record_checkbox decision, and `--clip` is admitted the same way."
  - id: clip-expectation
    title: The clip you previewed is the clip you capture
    depends_on:
      - clip-line-owned
    size: small
    description:
      "clip-expectation: capture JSON reports `clip_sha256` over the clipboard values a
      run selected. `bob capture` accepts an expected digest and refuses with
      `clip_changed`, writing and staging nothing, when the clipboard changed since the
      preview. Mirrors the meeting-notes `--expect-sha256` precedent."
  - id: clip-destinations
    title: Every clip names its destination
    depends_on:
      - clip-existing-tasks
      - clip-notebooks
      - clip-projects
      - clip-worklogs
      - clip-records
    size: medium
    description:
      'clip-destinations: the `%c` menu row names where the clip will land ("→ under
      “Fix issue” · requirement"). Task, Pomodoro, and section block-diff rows that a
      clip wrote carry additive `clip` provenance, following the merge `origin`
      precedent. Human output tints them.'
  - id: mac-clip-destinations
    title: Bob Mac Capture clip targets, grouped cards, and clip_changed
    depends_on:
      - mac-preview-rows
      - clip-destinations
      - clip-expectation
    size: medium
    description:
      "mac-clip-destinations: in bob-mac-capture, decode `clips[]` and block-row `clip`
      provenance. Clip card headers name the target, several sites share one grouped
      card with thumbnails deduped by saved path, and in-place text is not repeated.
      Submit passes the previewed digest, and `clip_changed` refreshes the preview. Gate
      the work on macOS CI."
  - id: clip-memory
    title: Record the line-owned clip rule in memory
    depends_on:
      - clip-existing-tasks
      - clip-projects
    size: small
    description:
      "clip-memory: apply only the accepted memory decisions: add the new decision
      record with supersession marks, and correct the project-note glossary. File a
      `PROPOSED FOLLOW-UP:` note for each declined one."
proposed_by: bbugyi200.apollo.research.72.linker.w0
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-01 12:12:47
status: wip
---

- **PROMPT:**
  [prompts/202612/capture_clip_line_owned.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/capture_clip_line_owned.md)

# Plan: Line-owned `%c` — the clipboard lands where you type it

## Context

The 2026-12-01 screenshot shows this draft in Bob Mac Capture:

```text
@bob+gap-time
- [ ] Fix issue %c
```

The intent is clear: add the requirement "Fix issue" to `^gap-time`
(`decisions:task-reqs-are-met-with-their-task`) and put the copied evidence under it.
Instead, every surface disagrees:

- The `%` menu offers an enabled **Clip** row.
- `capture-parse` reports no diagnostic (bead `bob-cli-gk`).
- Only the dry-run refuses, with `multi_note_marker` and placeholder copy
  (`@foo+bar Call Morgan`).
- The Mac shows that sentence twice, with a Retry button that runs a real capture.
- The suggested rewrite would silently drop the typed `- [ ]`.

The research report `research:202612/capture_clip_line_owned/capture_clip_line_owned.md`
diagnoses the cause. Bryan has accepted every requirement it recommends, except memory
changes, which are gated on the memory decisions below. The diagnosis: `%c` is an
item-wide directive that only _looks_ line-placed. `directive::resolve`
(`src/native/capture_language/directive.rs`) folds every `%c` on any physical line into
one `ParsedCaptureText.clip` slot. That leaves three problems:

- A multi-note item cannot say which note owns the paste, so it refuses.
- A child-line `%c` under a new task silently lands under the parent.
- A marker-only `- %c` bullet is dropped (`EmptyOrPlaceholder`).

The research also confirmed three live defects:

- `@route+id [ ] text %c` reports the clip but writes none of it (`bob-cli-so`).
- Notebooks leak a literal `%c` and write an empty wrapper bullet (`bob-cli-sp`).
- The menu enables `%c` everywhere except templates (`capture_complete/directives.rs`
  `stage_one_candidates`).

`%c` is the last `%` directive that ignores its line.
`decisions:capture-task-directives-are-line-owned` already made `%s`/`%z`/`%p`
line-owned under the same edge rule.

Governing decisions (cite in commits and docs where relevant):

- `decisions:capture-sigils-say-where-what-how`
- `decisions:capture-task-directives-are-line-owned`
- `decisions:capture-bullets-mirror-the-task-block`: its rejection of _spreading_ one
  `%c` over every note stays in force. Line ownership is not spreading.
- `decisions:existing-task-links-carry-notes`
- `decisions:task-reqs-are-met-with-their-task`
- `decisions:notebook-routes-write-notes`
- `decisions:drawers-keep-their-names`
- `decisions:mac-capture-is-a-thin-client`: Bob computes every placement, label, and
  preview row, and the Mac only renders them.
- `decisions:bob-cli-releases-ride-a-daily-train`: never edit versions or
  `CHANGELOG.md`, and mark the one break `feat(capture)!`.

## The rule

> **`%c` files the clipboard beneath the line it is typed on. A bullet that holds only
> `%c` is a slot: the clipboard lines take its place.**

The `%` family now teaches as three scopes, one sentence each:

| Scope   | Tokens                   | Sentence                             |
| ------- | ------------------------ | ------------------------------------ |
| Item    | `%n` `%t` `%l`           | Shapes the whole item.               |
| Content | `%c` `%c<N>`             | Lands where you type it.             |
| Task    | `%f` `%s` `%z` `%p` `%o` | Configures the task its line writes. |

These lexing rules are unchanged:

- The edge rule, masking, `\%c`, and mid-line prose.
- `%c<N>` is a **count** (live value plus history, newest first), never an index. `%c0`,
  `%c01`, and overflow stay invalid.
- Completion keeps **Clip first in the Item group** of the `%` card, even though its
  scope becomes Content. The how-family research made reshuffling the card a binding
  lesson.

### Placement matrix (end state)

Clip lines indent as children of their anchor, using the target note's dominant indent
(the existing `child_indent_unit` / `clip_indent` plumbing). They come **after that
anchor's own authored children**. Slots splice at their own depth and position.

| Anchor line                                                                                                     | Clip lands                                                                                                                                   |
| --------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| New-task parent line `Fix thing %c`                                                                             | Under the task. Unchanged bytes; with requirements present it goes into `- **Notes**`, as the commit does today, and now the preview agrees. |
| Existing-task header `@route+id %c` / `@route+id#drawer %c` / non-close `@route:id %c`, with or without bullets | Clip notes directly under the task or drawer, after the authored notes. These are the note-less form's bytes, now also legal with bullets.   |
| Note bullet: a new-task child, multi-note note, link note, notebook note, or `%n` child                         | Nested under that note.                                                                                                                      |
| Requirement `- [ ] Fix issue %c` (child or same-line)                                                           | That requirement's notes: **the screenshot**.                                                                                                |
| Drawer title `- **Future Work** %c` / `- #future-work %c`                                                       | Entries of that drawer. A drawer holding only a clip is not empty, so capture still never creates an empty drawer.                           |
| Nested bullet `  - detail %c`                                                                                   | Under the detail. Clip lines are generated content, so the authoring depth limit does not apply to them.                                     |
| Slot `- %c` / `  - %c`                                                                                          | The clip lines replace the bullet at its depth and position. A slot takes no nested children.                                                |
| Project-note `## Tasks` row and its nested lines                                                                | Children of that row, or of the nested line.                                                                                                 |
| Work Log entry or detail (`x … %c`, `- 1 … %c`, `- * … %c`, `  - … %c`)                                         | Undated sub-bullets under that stamped entry or detail.                                                                                      |
| Record parent line, note bullet, or bold section                                                                | `## Notes`, under the note, or under `## <Section>`.                                                                                         |
| Multi-target fan-out                                                                                            | One read, the same bytes at every explicitly selected target.                                                                                |

**The one meaning change (the `!`):** `Fix thing` / `- child note %c` moves from "clip
under _Fix thing_, after the child" to "clip nested under _child note_". The old result
is one edit away (`Fix thing %c`), and the preview shows the new placement before
anything is written. The docs already promised this: "beneath the new task **or
bullet**".

**One `%c` per physical line, many lines per item.** A same-line duplicate refuses with
`duplicate_capture_marker` ("`%c` may appear once per line"). Different lines may carry
`%c` and `%c3`. All sites share one live read and one history read at the largest
requested count.

### What stays refused, honestly

These lines write no block, so they have no natural destination, and they keep refusing:

- session operators: `=`, `+N`, `++N`, `=/`, `=*`, and `x0`
- link closes: `@route:id=x…`, `^route:id=x…`
- task complete `!` and toggles `@route+id!`
- transfers `>` and existing-task snooze
- `%l` and templates (`template_clipboard`)
- list headers (`@dev %c` / `- a`, copy: "put `%c` on each bullet that should clip")
- record `field::` values, which stay literal text
- the project parent line `@route^id@ … %c`, whose home (`## Notes` vs `## Tasks`) is a
  deliberate deferral
- the `x=` all-link tail line (copy: "put `%c` on a Work Log bullet beneath it")
- task-minting slots (`@dev` / `- %c`, project `- %c`)
- `- [ ] %c` ("a requirement needs its own text")
- a slot with nested children

Each of these has the same three properties:

1. It shows as a **disabled** `%` menu row before you type it.
2. The same coded sentence appears at parse, dry-run, and commit, naming the user's own
   route and text, never `@foo+bar`.
3. It carries a `DiagnosticRewrite` wherever the rewrite is deterministic, for example
   `!bob:gap %c` becomes two items, `@bob+gap %c` ⏎⏎ `!bob:gap`.

## Shared invariants (every phase must preserve and test)

1. **One read.** Each invocation does one live read, plus one history read at the
   largest requested count across every site in the batch. A draft with only `%c` never
   reads history. Keep the 1.5 s agreement wait, the 5 s deadline, and the 16 MiB cap.
2. **Placed or refused, never dropped.** Every clip site is either placed by a planner
   or refused at parse. Refusals happen before any clipboard provider runs; test this
   with a `BOB_CLIPBOARD_CMD` script that writes a sentinel file. A planner that
   receives a site it cannot place returns an invariant `CaptureError::io`, never a
   silent drop. No context that accepts `%c` today may start refusing it. The only
   exceptions are the deliberate grammar-41 refusals listed above (a marker-only
   requirement, task-minting slots, and a slot with children), which ride the one `!`.
3. **Four surfaces agree.** For every corpus draft: menu `%c` row enabled ⇔
   `capture-parse` reports no error ⇔ `--dry-run` succeeds ⇔ the commit succeeds. Once
   `preview-rows` lands, the dry-run preview rows also byte-equal the committed bytes.
   - This covers grammar and placement refusals.
   - Refusals that depend on clipboard _content_ (short history, attachment limits,
     `notebook_holds_no_tasks`) can only fire once the clipboard is read. They are
     asserted at dry-run and commit only, and must agree there.
4. **Imported content stays data.**
   - Clipboard bytes never re-enter the capture parser. A copied `%c`, `@route`,
     `#task`, `^id`, or `**Bold**` must not create an operation, task, requirement, or
     drawer.
   - `defuse_drawer_header` keeps applying at every anchor.
   - At every _new_ anchor, a clipboard line that would read as structure (a leading
     checkbox) is escaped with `task_text_escape::escape_bullet_start_checkbox`.
   - The grammar-40 parent-line placement keeps today's documented bytes, including its
     checkbox behavior.
5. **Atomic.** Every staged clip file is rolled back on any failure. Byte-identical
   attachment or snippet content reserves one vault path once, and the origin journal
   logs one event per saved path.
6. **Unchanged contracts.**
   - Completion never reads the clipboard.
   - `--no-clip` makes a dry run report `not_read` per site and makes a real run refuse
     `clip_not_read`.
   - `--clip` injects a parent-line `%c` only when the item has no `%c` on any line.
   - Content classification is unchanged: inline, flat lines, attachments (with their
     limits and guards), or a `file/clip-…md` snippet.

## Wire contract (end state, all additive)

- **`preview_rows[]`** (phase `preview-rows`), on every capture item that writes a new
  block:
  - Each row is `{text, depth, role}`. `text` is the verbatim written line with its
    indentation; `depth` is computed as in `BlockLineJson`.
  - `role` is one of `parent`, `authored`, `clip`, `log`, `managed` (a line Bob
    generated that the draft did not type, such as a canonicalization `- **Notes**`
    header or a Depends-On line).
  - Rows are omitted for items that only edit existing blocks; those render through
    `task_blocks` / `pomodoro_blocks` / `section_blocks`.
  - The joined `text` equals the exact bytes inserted.
- **`clips[]`** (phase `clip-line-owned`), per item, one entry per site in draft order:
  - `{site, anchor: {line, kind, text}, target, clip}`.
  - `kind` is one of `task`, `note`, `requirement`, `drawer`, `existing_task`, `slot`,
    `work_log`, `record_section`, …. `target` is Bob's display label. `clip` is today's
    `ClipOutput`.
  - The legacy `clip` stays byte-identical for a single site. For several sites it is a
    truthful aggregate that keeps `status` and `mode` decodable by today's Mac. All
    lines appear in draft order and attachments are deduped by saved path.
- **capture-parse clip spans** (phase `clip-line-owned`) gain
  `anchor: {line, kind, text}`. It is the identical object that `clips[].anchor`
  carries, using capture-parse's existing line-numbering convention. Grammar revision
  is 41.
- **Block-diff rows** (phase `clip-destinations`): rows in `task_blocks` /
  `pomodoro_blocks` / section blocks that a clip site wrote gain `clip: {item, site}`.
- **`clip_sha256`** plus an expected-digest submit argument and the `clip_changed` code
  (phase `clip-expectation`).
- **Mac decoding.** The Mac decodes every new field with `decodeIfPresent`, so older
  `bob` binaries keep working. It never parses `%c` itself.

## Beauty (what Bryan sees)

- **While typing:** the `%c` row says where the clip will go, the way `%n` names its
  Pomodoro: "→ under “Fix issue” · requirement", "→ here, in place of this bullet", "→
  notes on ^gap-time". A refused context shows a dimmed row carrying the commit's own
  sentence.
- **In the preview:** each clip appears exactly where it will land, at its real
  indentation, with the existing Clip-card tint and a small clipboard glyph on the first
  row of each site. This covers both the item stack and the existing-task block-diff
  card.
- **The Clip card:** it becomes provenance plus media. "Clipboard · 1 image → Fix
  issue", history provenance, and thumbnails deduped by saved path. It no longer repeats
  text the preview already shows in place. Several sites share one grouped card.
- **Refusals:** each refusal appears once, in the preview pane, with Copy Diagnostic and
  no Retry. Retry stays for I/O and transport failures, where retrying can help.
- **CLI:** human output prints the exact block once, with clip rows in a muted accent.

## Phase: clip-agree

Not breaking; ships first.

1. **Resolver.** Add a pure resolver module
   `src/native/capture_language/clip_placement.rs`.
   - Input: a small shape descriptor. That is the item's `CaptureKind`, the list-header,
     template, multi-note, and forced-clip flags, and one entry per physical line,
     giving the line's role (parent, note, requirement, drawer, nested, slot, move
     bullet, task row, Work Log, record field…), depth, and clip occurrence.
   - Output:
     `Result<Vec<ClipSitePlacement>, ClipRefusal { code, message, span, rewrite }>`.
   - Both `item.rs` and `editor_parse.rs` build that descriptor, so neither re-derives
     the rule. In this phase the resolver encodes **today's** rules exactly.
2. **Route every `%c` refusal through it.**
   - `refuse_clip_on_incompatible_kind` (`item.rs`). It currently returns uncoded
     `generic` errors; give it codes matching the editor's `invalid_pomodoro_*`,
     `invalid_task_complete`, `invalid_project_note`.
   - The `%c` arms of `resolve_sub_bullet_kind`, and the planner backstop in
     `plan_multi_note_sub_bullet_item`.
   - The editor's `attach_clip_incompatible_kind` (`editor_parse.rs`). It also gains the
     missing `PomodoroPast` arm and the missing `multi_note_marker`, which closes
     `bob-cli-gk`.
   - The remaining `%c`-specific refusals: snooze, relationship, notebook create, and
     the record `--clip` / `%c` refusal in `plan.rs`.
3. **Menu.** Gate `%c` in `capture_complete/directives.rs` through `probe_refusal`, as
   `%n`/`%t`/`%l` already are, plus a same-line check. Every context the commit refuses
   then shows a disabled row whose `disabled_reason` is the commit's sentence.
4. **Copy and codes.**
   - Personalize the `multi_note_marker` family (`drawer_bullet.rs`
     `multi_note_marker_error` and the `--clip` copy in `plan.rs`) with the user's route
     and line text, and drop the `@foo+bar Call Morgan` template.
   - For `%s`/`%p` on a note or requirement, give per-line category copy ("a note can't
     be scheduled — `%s2` schedules a task; put it on a task line") with a
     `DiagnosticRewrite` where deterministic.
   - The `%c` multi-note copy is transitional, because `clip-existing-tasks` lifts it.
     Keep it short and non-lossy, and never suggest dropping the typed `- [ ]`.
   - `code_for_message` currently matches this copy by substring. Replace that with
     typed codes returned by the resolver, so copy edits can't break codes.
   - Give the permanent refusals (operators, task complete, toggles, transfers,
     existing-task snooze) a `DiagnosticRewrite` wherever the split is deterministic.
     For example, `!bob:gap %c` becomes `@bob+gap %c` ⏎⏎ `!bob:gap`.
5. **Corpus.** Create the corpus harness under `tests/cli/capture/clip_surfaces/`.
   - Give it one module per area, so later phases add rows without merge conflicts.
   - For each draft, check the `%c` menu row, run `capture-parse`, `--dry-run` with a
     scripted `BOB_CLIPBOARD_CMD`, and a real commit in a fixture vault, then assert
     invariant 3.
   - Seed it with the research probe table: works, misplaced, refused, and the
     permanently refused rows, including the screenshot draft, refused for now.
6. **Docs.** Update the refusal tables and copy in `docs/capture.md` and in the
   capture-parse and completion references. Read the `docs.md` reference memory first.
7. **Close bead.** Close `bob-cli-gk` with a note naming the corpus rows that prove it.

## Phase: clip-bug-fixes

Not breaking. Each fix gets a fixture-vault CLI test that asserts the vault bytes, not
just the JSON.

1. **`bob-cli-so`.** `render_same_line_req_block` (`plan.rs`, the `ReqHost::SameLineReq`
   branch) never sees `clip_plan`. Render the clip lines nested under the new
   requirement:
   - `- [ ] Fix issue`
   - `\t- <clip>`

   Also make sure an attachment clipboard never stages files that end up unlinked.

2. **`bob-cli-sp` (1).** `notebook_sub_bullets` (`capture_language/notebook.rs`) copies
   `authored.body` verbatim. Strip the consumed `%c` from the body. The clip keeps
   today's item-wide filing until `clip-line-owned`.
3. **`bob-cli-sp` (2).** Bodyless `@nb %c` / `@nb#Section %c` / `@nb+id %c` render an
   empty `- ` wrapper (`capture/notebook_note.rs`). File the clip lines directly, with
   no wrapper:
   - top-level stamped notes for `@nb`
   - unstamped sub-note bullets for `@nb+id`

   This matches the task-route clipboard-notes form.

4. **Close beads.** Close `bob-cli-so` and `bob-cli-sp` with verification notes.

## Phase: preview-rows

Additive; no grammar change.

1. **Rows.** Add `preview_rows: Vec<PreviewRowJson>` to `CaptureItemResult`
   (`src/native/capture/output.rs`, skipped when empty).
   - Fill it from the same final string the commit writes, after
     `canonicalize_new_req_block` (`plan.rs`, near `assemble_capture_block`). Never
     re-stitch it from `task_line` / `sub_bullets` / `clip.lines`.
   - Cover every item kind whose result writes one new contiguous block: new tasks
     (plain, `^id`, `:id`/Pomodoro), list and section bullets, `%n` notes, notebook
     notes, and any other kind the Mac stitches today. Enumerate them by probing.
2. **Roles.** Roles must survive canonicalization, which moves loose notes into
   `- **Notes**`.
   - Track per-line provenance through the reorder. The merge-origin forwarding in
     `task_blocks.rs` (`track_merge_origins` / `forward_merge_origins`) is the
     precedent.
   - Bob-inserted lines are `managed`.
3. **Human output.** Print each item's block from `preview_rows`, with clip rows in a
   muted accent from the existing output palette, so the CLI shows the exact block once.
4. **Corpus.** Add the byte-equality assertion (dry-run `preview_rows` text == committed
   bytes) to the `clip-agree` corpus for every row that writes a new block. Today's
   `Fix thing %c` / `- [ ] Req` case must show the clip inside `- **Notes**`.
5. **Docs.** Document the field in the capture JSON reference (`docs/capture.md` and the
   `docs/reference/` capture output page) as the preview authority clients should
   prefer.

## Phase: mac-preview-rows

Repo: `bob-mac-capture`. Open it with `/sase_repo` (`sase repo open bob-mac-capture`)
and read its `AGENTS.md`. Swift is CI-gated: run `Scripts/macos-ci-check`, then watch
the exact-SHA macOS run to green with `/sase_monitor`.

1. **Decode.** `CaptureModels.swift`: decode `preview_rows` with `decodeIfPresent`.
   `CaptureCommandSuccess.previewBlockLines` prefers it and keeps today's stitch as the
   fallback for older `bob`.
2. **Render.** Render rows by role in `CapturePanelView.swift` `standardPreviewItem`:
   - Keep the indentation.
   - Give `clip` rows the Clip-card tint as a soft band, with a clipboard glyph on the
     first row of each contiguous clip run. Reuse `BlockDiffCard`'s gutter-glyph
     pattern.
   - `log` rows are secondary. `managed` drawer headers are drawn as headers.
   - VoiceOver says "clipboard:" before clip rows.
3. **Coverage.** The coverage checks that hide the verbatim stack
   (`CaptureTaskBlockPresentation.covers`) must still work when rows come from Bob.
4. **One refusal.** When a preview or submit failure carries a Bob `code` (a
   deterministic refusal), show the sentence once, in the preview pane, with Copy
   Diagnostic and **no Retry**. Keep the red block with Retry for transport and I/O
   failures (`errorCode == nil`). The screenshot's doubled message and real-capture
   Retry go away.
5. **Tests.**
   - Model tests: rows preferred over the stitch, and fallback without them.
   - Presentation and hosted tests: clip tint, one-refusal layout, light and dark.
   - Regenerate fixtures with `Scripts/generate-directive-fixtures.sh` against a `bob`
     built from bob-cli master.
6. **Docs.** Update `docs/capture-previews.md` ("Preview stack" and "Clip card").

## Phase: clip-line-owned

`feat(capture)!`, `GRAMMAR_REVISION` 40 → 41, with a doc comment in
`src/native/capture_language/mod.rs`. Plan before implementing. If the worker splits it,
the release must still cross one grammar boundary in one commit, and the tree must be
green at every commit.

1. **Parser.**
   - Add `DirectiveScope::Content` for `%c`, and take `%c` out of the item-wide
     `directive::resolve` fold.
   - Collect at most one `ClipRequest` per physical line. A same-line duplicate refuses
     as described under "The rule" above.
   - Add `clip: Option<ClipRequest>` to `AuthoredSubBullet`, and keep a marker-only
     bullet as a slot instead of dropping it. That means changing the
     `EmptyOrPlaceholder` paths in `item.rs` and in `editor_parse.rs`.
   - `ParsedCaptureText.clip` becomes the parent-line site only, so the `--clip` and
     clipboard-notes forms stay stable.
   - The resolver from `clip-agree` now returns per-site anchors and the new slot,
     list-header, and requirement-text refusals.
2. **Planner.**
   - `ClipSnapshot::for_batch` scans every site for the maximum history count.
   - Replace `PlannedCaptureItem.clip_plan` with per-site `clip_plans` built against the
     shared `ClipReservations`. `commit.rs` `save_clip_plans` saves them all and rolls
     all of them back on failure, and `attachments.rs` dedups origins by saved path.
   - Block assembly splices each site's lines after its anchor's subtree, and slots in
     place. That covers new-task children, requirements (a clip under a requirement
     stays in its subtree; a parent-line clip with requirements still goes to
     `**Notes**`), drawer titles, nested bullets, and slots.
   - Fan-out replicates per-site plans.
   - Apply invariant 4's escaping at new anchors.
3. **Coverage of today's contexts.** Every context that accepts `%c` at grammar 40 gets
   line-owned placement in this phase, so nothing starts refusing:
   - new tasks and `@route` list bullets
   - section bullets and `%n` notes with children
   - notebook notes and sub-notes with child `%c` (which now nest under the child)
   - clipboard-notes `@route+id %c` / `#drawer %c`
   - fan-out and merge-in

   Contexts that refuse today keep refusing, with honest copy, until their phase.

4. **Wire.** Add `clips[]` and the legacy `clip` aggregate described under "Wire
   contract". Add the capture-parse clip span `anchor`. `preview_rows` must show nested
   clips at their real rows.
5. **Corpus.** Flip the corpus expectations to the line-owned answers. Add these cases:
   - the `!` vector, and the parent-line clip with children (unchanged)
   - requirement, drawer, nested, and slot placements
   - two sites sharing one live read and one `N=3` history read
   - identical attachments reserving one path
   - rollback when a write failure is injected
   - empty clipboard or short history making no partial writes
   - inert clipboard bytes (routes, checkboxes, `%c`, bold titles) in every new nesting
     context
   - `\%c` and a mid-line `%` staying literal
   - `--dry-run --no-clip` reporting `not_read` per site
6. **Docs.** In `docs/capture.md`:
   - Change the directives table scope to `content`, and fix the "any physical line" vs.
     "item scope" contradiction.
   - Rewrite the Clipboard section around the rule and the placement matrix, with the
     `!` called out.

   Also update the capture-syntax and completion references, and the clap help for
   `--clip`.

## Phase: clip-existing-tasks

Additive: refusals become successes.

1. **Screenshot family.** Remove the `%c` refusal in `resolve_sub_bullet_kind` and
   `plan_multi_note_sub_bullet_item`. Each note, requirement (via
   `render_existing_req_groups` / `plan_insert_reqs_capture`), drawer bullet, and slot
   places its own sites.
   - The header `%c` with bullets files clip notes under the task, or the glued drawer,
     after the authored notes.
   - `%s`/`%p` on notes keep refusing with the per-line copy from `clip-agree`.
2. **Links.** Non-close `@route:id` / `^route:id` (including named and start forms)
   leave the incompatible-kind refusal. They link first, then route bullets through the
   same multi-note path (`plan_link_note_bullets`). A header `%c` files clip notes on
   the linked task. Link closes stay refused.
3. **Relationships and fan-out.**
   - `@route+id &dep %c` adds the prerequisite and files the clip notes.
   - Multi-target bullets with per-line sites keep fan-out byte identity.
4. **Corpus.** Add the existing-task corpus module, covering the screenshot draft with
   text, multi-line, image, snippet, `%c3`, and `--dry-run --no-clip` clipboards. The
   `task_blocks` preview must show each clip at its row.
5. **Docs.** Update Clipboard notes, multi-note, and link-notes sections.

## Phase: clip-notebooks

Additive. First probe today's behavior in each notebook form, then make every remaining
refusal or misplacement follow the placement matrix:

- notebook lists `@nb` / `- %c`
- `#Section` bullets, `@nb` / `- #Git` / `  - %c`
- sub-note slots
- notebook creation `@parent^id@ Summary %n %c`, which seeds top-level notes; seed
  bullets `- Tip %c`, `- %c`, and `- **Keys**` / `  - %c` attach or splice into the new
  notebook

Requirements:

- Notebook creation must use the shared `ClipSnapshot` and `ClipReservations`; today
  `notebook_create.rs` passes `clip_plan: None`.
- Keep `notebook_holds_no_tasks` guarding the rendered block.
- Follow `decisions:notebook-routes-write-notes`.
- Add the notebook corpus module and update the docs' notebook sections.

## Phase: clip-projects

Additive. Admit sites on project-note drafts (`@route^id@` and `@route:id@`):

- On a `## Tasks` row, the clip becomes children of that row. If the row also owns
  requirements, it is canonicalized into the row's `**Notes**` via
  `canonicalize_task_row`.
- On that row's nested requirements and notes, the clip nests under them or splices at a
  slot.
- On a bold section, written `- **Research**` / `  - %c` or `- **Research** %c`, the
  clip lands under `## Research`.

These stay refused, with honest copy and the parent-line rewrite where deterministic:

- the parent line `@route^id@ Title %c` and `--clip`
- move bullets (`- ^a %c`, `- :a %c`, `- ^^ %c`)
- first-level task-minting slots

`project_note.rs` currently refuses `parsed.clip` and `forced_clip` up front. Keep those
two refusals, but plan per-row sites.

Also admit:

- section-list slots `@notes#Ideas` / `- %c`, if they still refuse after the core phase
- bodyless `%n %c`, which writes the clip lines directly as Pomodoro notes with no
  wrapper

Add the corpus module and update the docs' Project notes and Pomodoro-note sections.

## Phase: clip-worklogs

Additive. Covers Pomodoro close `x` and past `x=` Work Logs
(`capture_language/close_log.rs`, `capture/pomodoro_close.rs`,
`capture/pomodoro_past.rs`, `capture_work_log.rs`).

1. **Inline entries and bullets.** For inline entries (`x Fixed parser %c`,
   `x 2 Fixed parser %c`, `x * Reviewed %c`) and entry bullets (`- 1 Fixed %c`,
   `- Fixed %c`, `- * Reviewed %c`), the clip lines become undated sub-bullets under the
   stamped entry, after its authored details. Like details, they never count in
   `+N Work Log`.
2. **Details.** On a detail bullet (`  - benchmark %c`), the clip nests under the
   detail. A detail slot `  - %c` becomes detail bullets of the owning entry at that
   position.

> [!decision] bare_close_clip = entries Bare `x %c`, `x 1 %c`, `- 1 %c`, and `- * %c`
> are entry slots. Each classified clipboard line logs as its own stamped Work Log entry
> on the entry's task or tasks, as literal text. A clipboard line `1 fixed it` never
> becomes a numbered entry. `x0 %c` and drop-only closes refuse through the existing
> no-worked-task guard.

> [!decision] bare_close_clip = refuse A Work Log entry needs its own text. Bare `x %c`
> / `- 1 %c` / `- * %c` refuse (`clip_entry_needs_text`) with a rewrite placing the
> cursor for text before `%c`. The menu row is disabled with that sentence.

> [!decision] star_entry_clip = every A star entry with `%c` nests the same clip bytes
> under every worked task's copy of that entry, from one read, with snippet and
> attachment paths reserved once.

> [!decision] star_entry_clip = first A star entry with `%c` nests the clip only under
> the first worked task's copy. The preview and docs say so.

3. **Chains and refusals.**
   - Session chains (`+2 x Fixed %c =`) must work through the existing chain split.
   - The `x=` all-link tail line refuses with "put `%c` on a Work Log bullet beneath
     `x=`"; its child bullets accept `%c`.
   - Link closes stay refused.
4. **Corpus and docs.** Add the Work Log corpus module, and update "Logging work while
   closing" and "Recording a past Pomodoro".

## Phase: clip-records

Additive. Covers record create (`@dir/`, `@dir/^stem`) and update (`@dir/stem`), in
`capture_language/record.rs`, `capture_record.rs`, and `capture/record_note.rs`.

- A parent-line `%c` files the clip lines as ordinary bullets in `## Notes`, dated when
  `dated_notes: true`.
- A note bullet `- Great broth %c` nests the clip; `- %c` splices into `## Notes`.
- A bold section (`- **Photos**` / `  - %c`, or `- **Photos** %c`) lands the clip under
  `## Photos`.
- `field::` values stay opaque literal text, and frontmatter is never touched.
- Thread the shared snapshot and reservations into `plan_record_create_item` and
  `plan_record_update_item`.
- Replace the blanket refusal in `plan.rs` ("record notes do not support task clipboard
  modifiers"). `--clip` is admitted as a parent-line `%c`.

> [!decision] record_checkbox = escape Clipboard lines with a leading checkbox are
> escaped with `escape_bullet_start_checkbox`, so the capture succeeds and
> `bob records check` stays green. Test both create and update.

> [!decision] record_checkbox = refuse A clipboard line with a leading checkbox refuses
> the whole capture before any write, with a teaching error modeled on
> `notebook_holds_no_tasks`. That error is a clipboard-dependent commit refusal, so the
> corpus row asserts it at dry-run and commit only.

Add the record corpus module and update `docs/records.md` and the Record notes section.

## Phase: clip-expectation

Additive.

1. **Digest.** Capture JSON (dry run and real) reports a batch-level `clip_sha256`
   whenever the run read the clipboard. It is a SHA-256 over a canonical serialization
   of the values the batch selected: the live value, then the history values used, in
   order.
2. **Expected digest on submit.** `bob capture` accepts the expected digest, mirroring
   the meeting-notes `--expect-sha256` / `notes_changed` precedent in `highlights_ref`.
   - After the snapshot reads and before any file is staged, a mismatch refuses with
     `clip_changed` and writes nothing.
   - Without the argument, behavior is unchanged.
   - Read the `cli_rules.md` reference memory first. A public option gets a short alias
     and sorted, excellent help. If it is a hidden protocol argument for the Mac, follow
     the existing hidden-flag precedent.
   - Path clipboards hash the path values. Say so in the docs.
3. **Tests and docs.** Test a match, a mismatch with zero writes and zero staged files,
   and an absent clipboard read. Document it in the Clipboard section and the CLI
   reference.

## Phase: clip-destinations

Additive.

1. **Menu.**
   - The `%c` row's `detail` names the resolver's destination, in the `%n` style
     (`pomodoro_target_label`):
     - "→ under “Fix issue” · requirement"
     - "→ under “child note” · note"
     - "→ into **Screenshots**"
     - "→ notes on ^gap-time"
     - "→ here, in place of this bullet"
     - "→ Work Log · 2 Fixed parser"
     - "→ ## Photos"
   - Keep the `%c3` count hint short, after the destination.
   - Compute everything with zero I/O beyond what completion already does.
2. **Block provenance.** Rows of `task_blocks`, `pomodoro_blocks`, and section blocks
   that a clip site wrote carry additive `clip: {item, site}` on `BlockLineJson`. Record
   the positions where the planner inserts clip lines, and forward them through later
   same-note edits exactly as merge `origin` is forwarded.
3. **Human output.** Block previews tint clip rows with the same accent as
   `preview_rows`.
4. **Corpus.** Each corpus module asserts the destination detail and block-row
   provenance for its anchor kinds.
5. **Docs.** Completion reference and capture JSON reference.

## Phase: mac-clip-destinations

Repo: `bob-mac-capture` (open it with `/sase_repo`; macOS CI as in `mac-preview-rows`).

1. **Decode.** Decode `clips[]`, block-row `clip`, and `clip_sha256`, all with
   `decodeIfPresent`.
2. **Clip card.** `CaptureClipPresentation.swift` / `ClipCardView.swift`:
   - The header names the target: "Clipboard · 1 image → Fix issue".
   - Several sites render as one grouped card listing each target with its count.
   - Thumbnails and video posters are deduped by saved path.
   - When the preview rows or block rows already show the text in place, the card keeps
     the provenance and media but drops the repeated text list.
3. **Tint.** `BlockDiffCard` tints rows carrying `clip`, with the same band and glyph as
   the preview rows.
4. **Expected digest.** Submit passes the digest of the preview the user saw. On
   `clip_changed`, the panel stays open, refreshes the preview, and shows a quiet
   notice: "Clipboard changed since the preview — review and capture again". The draft
   text is never lost.
5. **Tests and docs.**
   - Presentation and hosted tests: target header, grouped card, dedup, the
     `clip_changed` refresh, light and dark, VoiceOver.
   - Regenerated fixtures.
   - `docs/capture-previews.md`.

## Phase: clip-memory

Apply only accepted memory decisions, through the `/sase_memory_write` skill, then run
`sase memory init`. For any decision that is off, record a `PROPOSED FOLLOW-UP:` note on
this phase bead with the exact proposed change.

> [!decision] memory_clip_decision Add strand `decisions/capture-clip-is-line-owned.md`,
> "Capture Clip Lands On The Line It Is Typed On". It gives the rule, the three scopes,
> and the slot rule. It states why line ownership beat an allowlist, the minimal
> one-bullet interim, and the grammar-40 status quo. It records the cost (the grammar-41
> `!` and the menu, parse, preview, and commit agreement work) and what would reopen it
> (history indexing, a project parent-line home, or Bryan restoring item scope). It
> cites the research report, this epic, and the grammar-41 commit.
>
> Then mark `decisions:capture-bullets-mirror-the-task-block` and
> `decisions:capture-sigils-say-where-what-how` with
> `metadata.status: superseded-in-part` plus `superseded_by` and a one-line back-link.
> Each back-link states what it retires: multi-note items no longer refuse `%c`, and
> `%c` is no longer an item-edge item directive. Do not edit
> `decisions:existing-task-links-carry-notes`; nothing in it becomes false.

> [!decision] memory_clip_decision = no Leave the decisions web untouched. Record the
> proposed strand and the two supersession marks as a follow-up note.

> [!decision] memory_project_glossary In `glossary/project-note-capture.md`, change the
> refusal sentence so a project draft's parent-line `%c` and `--clip` are still refused,
> while `%c` on a `## Tasks` row or its nested lines clips beneath that line.

> [!decision] memory_project_glossary = no Leave the glossary untouched. Record the
> proposed sentence as a follow-up note.

## Release and verification notes

- **One break.** `clip-line-owned` carries the only `!`. Every other phase is additive,
  and each leaves master green and shippable on the daily train.
- **Mac ordering.** Bob emits `preview_rows` before grammar 41, so the Mac can adopt
  them first. Older Macs fall back to stitching and keep decoding the legacy `clip`.
- **Checks.**
  - Every bob-cli phase runs `just all` (fmt, lint, test), plus `just docs-check` when
    docs change.
  - Every Mac phase runs the macOS CI gate described in `mac-preview-rows`.
- **Fixtures, not unit tests alone.** Use fixture vaults with deterministic
  `BOB_CLIPBOARD_CMD` / `BOB_CLIPBOARD_HISTORY_CMD` scripts throughout. The bugs this
  epic fixes all cross the parser/planner boundary.

## Memory decision defaults

Bryan asked that memory changes happen only with his approval, so both memory decisions
default to off. Turning one on authorizes exactly the change described in its callout.

## Out of scope

- History-slot indexing (a specific history entry per bullet).
- A home for a project parent-line `%c`.
- Templates with `%c`.
- Any new `%c` spelling (`%C`, `%c>`, a Mac-only paste); see
  `decisions:capture-sigils-say-where-what-how`.
