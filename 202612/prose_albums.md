---
tier: epic
title:
  "Prose Albums: bind an album to the post it feeds, and work its beats in story order"
goal: "An ordinary album can name the one prose note it feeds. Its records then carry an
  explicit role, host, cue and order that survive being placed, every generated list
  follows the story, and Bryan can see, place, park, re-host and reorder beats from
  inside the post without bob ever writing a byte of it. `sase_blog_zettel` drives
  `sase_blog_contents` this way, migrated with every existing note intact.

  "
decisions:
  capability_name:
    ask: Which name and YAML key should this capability get?
    choices:
      prose_album:
        Prose Album, with a `prose:` block; reuses two glossary nouns and fits any long
        prose
      writing_album:
        Writing Album, with a `writing:` block; plainer, but adds a brand-new noun
      zettel_album:
        Zettel Album, with a `zettel:` block; your wording, but ties the tool to one
        record noun
    default: prose_album
    why:
      It names what the album is bound to, and "zettel album" stays as a glossary alias
    answer: prose_album
  sections_six_seven:
    ask: How should the migration treat the five beats behind the drafted §6 and §7?
    choices:
      split_and_place:
        §6 gets its own section choice, and its 3 beats plus §7's 2 start as Placed
      split_only:
        §6 gets its own section choice, and all 5 beats start as To write for you to
        mark
    default: split_and_place
    why:
      Both sections are already written, and one choice per heading keeps alignment
      exact
    answer: split_and_place
  retire_arrow_lines:
    ask:
      Delete the 71 hand-kept arrow lines from the post once the Beats sheet replaces
      them?
    default: true
    why: They leak into proof PDFs, and by then order and hosts live on the records
    answer: true
  card_glossary_fixes:
    ask:
      Fix the Prose Card and Cabinet glossary entries that the new Beats cabinet makes
      wrong?
    memory:
      - glossary:prose-card
      - glossary:cabinet
    default: true
    corrects: With no child prose cabinets, the details fold is the one rung.
    answer: true
  prose_album_memory:
    ask:
      Add the Prose Album glossary entry your task asks for, plus two decision records,
      to memory?
    memory:
      - glossary:prose-album
      - decisions:prose-albums-bind-one-authored-note
      - decisions:placement-facts-live-on-the-record
    default: false
    answer: true
phases:
  - id: prose_binding
    title: The `prose:` binding, the pure beat plan, checks and JSON
    depends_on: []
    size: medium
    description:
      "prose_binding: parse and validate the album's `prose:` block, build the one pure
      narrative plan every later phase consumes, report findings and heading alignment,
      and publish it in `bob albums list -f json`."
  - id: record_batch
    title: One guarded envelope that updates several records
    depends_on: []
    size: medium
    description:
      "record_batch: let `bob records update -i` change several records of one album in
      a single guarded transaction with exact inverse ops, leaving every single-record
      caller unchanged."
  - id: prose_rules
    title: Structural rules on typed writes, and `bob records reorder`
    depends_on:
      - prose_binding
      - record_batch
    size: medium
    description:
      "prose_rules: refuse typed writes that would strand a fold or break a host, add
      the `order.move` op and `bob records reorder`, and apply the same rules to capture
      and `bob records new`."
  - id: prose_schema_op
    title: The `prose.set` album op, scaffolding and contract locks
    depends_on:
      - prose_binding
    size: medium
    description:
      "prose_schema_op: bind, rebind and unbind through `bob albums update`, scaffold
      missing contract fields in the same preview, lock them while bound, and return
      exact inverses."
  - id: narrative_order
    title: Story order in the index, tracks and PDF editions
    depends_on:
      - prose_binding
    size: medium
    description:
      "narrative_order: render a prose album's index, tracks and editions from the beat
      plan, nest folds under their anchors on section tracks, and prove every other
      album stays byte-identical."
  - id: prose_cues
    title: "`bob prose cues`, the terminal view of the plan"
    depends_on:
      - prose_binding
    size: small
    description:
      "prose_cues: add the read-only `bob prose cues NOTE` report, in color for people
      and JSON for agents."
  - id: beats_cabinet
    title: The album pill and the Beats cabinet on the Prose Card
    depends_on:
      - prose_binding
    size: medium
    description:
      "beats_cabinet: paint the placed-count pill and a passive Beats cabinet on a bound
      Prose Card, from bob's computed plan only."
  - id: record_beats
    title: Carries, host chips and the anchor picker on the Record Card
    depends_on:
      - prose_rules
    size: medium
    description:
      "record_beats: show derived Carries and host chips on the Record Card, pick hosts
      from same-album anchors, and build the shared sheet that resolves a move that
      would strand folds."
  - id: schema_prose_row
    title: The Prose row and lock badges on the Schema Card
    depends_on:
      - prose_schema_op
    size: medium
    description:
      "schema_prose_row: make every authored key of the `prose:` block editable from the
      album card editor, and badge the contract fields that are locked while bound."
  - id: beats_sheet
    title: The Beats sheet, opened on the section you are writing
    depends_on:
      - beats_cabinet
      - record_beats
    size: medium
    description:
      "beats_sheet: add the keyboard-first modal that opens from anywhere in the post on
      the caret's section, places, parks and cuts beats optimistically, and undoes
      exactly."
  - id: beats_arrange
    title: Reorder, re-host, move and triage from the Beats sheet
    depends_on:
      - beats_sheet
    size: medium
    description:
      "beats_arrange: add sibling reordering, re-hosting, section moves, seed triage and
      cue editing to the Beats sheet, plus the live-app end-to-end proof."
  - id: migrate_pilot
    title: Migrate sase_blog_zettel on the live vault
    depends_on:
      - prose_rules
      - prose_schema_op
      - narrative_order
      - prose_cues
    size: medium
    description:
      "migrate_pilot: wait for every host to be current, then bind and migrate the live
      album through previewed typed operations, with saved inverses and zero lost notes."
  - id: finish
    title: Retire the arrow lines, settle memory, accept on the live vault
    depends_on:
      - migrate_pilot
      - beats_arrange
      - schema_prose_row
    size: medium
    description:
      "finish: prove the deployed workbench on the live post, retire the arrow lines as
      the plan decision allows, apply the accepted memory decisions, and hand off with
      measured budgets."
proposed_by: bbugyi200.athena.research.6k.plan
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-13 18:15:06
status: wip
---

- **PROMPT:**
  [prompts/202612/prose_albums.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/prose_albums.md)

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                              | Why                                                                                               |
| ------------ | ----------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| derives-from | research:202612/zettel_albums/zettel_albums__final.md | The consolidated report whose recommended design and requirement adjustments this epic implements |

<!-- sase:links:end -->

# Prose Albums: bind an album to the post it feeds, and work its beats in story order

## Goal

Bryan's task `bob#^zettel-albums` wants `sase_blog_zettel` to drive the writing of
`sase_blog_contents`, in a way that works for the next long post too. Today the plan for
the post lives in three hand-kept places that drift:

- **`status`** holds `anchor` or `fold`, so marking a beat placed erases which one it
  was.
- **Dated notes** hold each fold's host.
- **71 `→ [[…]]` lines** inside the post hold the order, and leak into proof PDFs.

After this epic each fact has one home, on the record, and the post holds only Bryan's
words. While writing §3.2, one key opens §3.2's beats, `p` marks one placed, and Esc
returns to the same caret:

```text
📇 Beats · Why I built SASE                                  5 of 71 placed
───────────────────────────────────────────────────────────────────────────
▸ 1. What is SASE?                                                      0/6
▾ 3.2 Memory                                              you're here · 1/5
   ⚓ Memory Webs
      A glossary agents can query beats one they must remember.
 ❯    📎 Audited Reads — one clause: why reads are logged       📌  ⏭️  ✂️  ↗
      📎 AGENTS.md Is Not Enough — the before picture               ✓ placed
✓ 6. What's left for Software Engineers?                                3/3
Parked · 🌱 1 seed · ✂️ 3 cut
───────────────────────────────────────────────────────────────────────────
p place · P place all · l later · x cut · h host · J/K move · u undo · ? keys
```

(Titles and per-section counts in the mock-ups are illustrative.)

This plan implements `research:202612/zettel_albums/zettel_albums__final.md`, whose
verdict is **build, redesigned**. The report was written after this work was launched,
so Bryan has not reviewed it. Its changes to the task are called out next.

## What changes from the task as written

| The task asked for                                         | This epic builds                                                                                                             | Why                                                                                                  |
| ---------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| A "zettel album"                                           | A **Prose Album**: a capability any album can switch on. Records stay ordinary Record Notes.                                 | Albums already compose capabilities such as `tracks:` and `walk_by:`. A new species would fork them. |
| `zettel_prose_note:`                                       | A `prose:` block holding `note`                                                                                              | One block keeps its three settings together.                                                         |
| `zettel_section_field:`, default `section`                 | `prose.section_field`, default `section`                                                                                     | Kept, renamed.                                                                                       |
| An automatic, read-only `status`                           | Fields written visibly into `record.fields:`. Binding adds missing ones. The _schema keys_ lock; the _values_ stay editable. | A read-only status could never become Placed.                                                        |
| `placement_description`, required for anchors and folds    | `role` + `host` carry the structure. `placement` is an optional one-line cue.                                                | Bryan's 17:16 note guessed this. A required sentence makes marking a beat slower than skipping it.   |
| Anchor and fold as statuses                                | A `role` field that survives every status change                                                                             | Bryan's 17:05 note.                                                                                  |
| Headings generated from the section choices                | A read-only check that each choice has its heading                                                                           | The headings have already outgrown the labels, and prose notes are the author's.                     |
| Section bodies generated from `<prose>/<section>.md` files | **Rejected.** The post stays one file. `bob prose extract` covers focused work on one section.                               | It breaks `decisions:prose-notes-are-owned-prose` and needs write-back, the hard half of such tools. |
| Anchors and folds linked in order, with placed/cut/later   | `order`, story-ordered tracks, the Beats cabinet and the Beats sheet                                                         | Kept, made concrete.                                                                                 |

## The report's open questions

A plan takes at most five decisions, and two go to memory. So the three questions with
the most visible results are decisions above, and the rest use the report's default.
Change any of them with feedback.

| Report question                                              | Outcome                                                                    |
| ------------------------------------------------------------ | -------------------------------------------------------------------------- |
| 1. Name and key                                              | Decision `capability_name`                                                 |
| 4 and 5. Split `close`; mark the drafted beats placed        | Decision `sections_six_seven`                                              |
| 6. Delete the arrow lines                                    | Decision `retire_arrow_lines`                                              |
| 2. Status spelling                                           | `to_write`                                                                 |
| 3. Is `placement` enforced?                                  | Prompted in the sheet, warned in `check`, never refused                    |
| 7. Add `order`, reversing November's "no order field" ruling | Yes. The arrow lines were the order authority, and they are being retired. |
| 8. A `placed:` date field                                    | No. Dated notes and git already say when.                                  |
| 9. Folds without a host                                      | Valid only in a section with no active anchor (today, the two intro folds) |
| 10. `host:: +stem` in capture                                | Not in this epic                                                           |
| 11. Record walk follows the story                            | No. `[n` / `]n` keep title order.                                          |

> [!decision] capability_name = writing_album Read "Prose Album" as "Writing Album"
> everywhere, and `prose:` / `prose.set` / `prose_albums_v1` / `albums[].prose` as
> `writing:` / `writing.set` / `writing_albums_v1` / `albums[].writing`.
> `bob prose cues` keeps its name, because it reads a prose note. Nothing else changes.

> [!decision] capability_name = zettel_album The same substitution with "Zettel Album",
> `zettel:`, `zettel.set`, `zettel_albums_v1` and `albums[].zettel`.

## Where the code or the live vault corrects the report

1. **One record per update.** `bob records update` takes one record per call. Cutting an
   anchor with its folds, or undoing that, needs several in one transaction. Phase
   `record_batch` adds it.
2. **Cue booklets follow the index, not the tracks.** `bob ref create <album> -S` prints
   the album edition, which uses the index's grouping order. So the index must follow
   the story too, not only the tracks.
3. **A long cue would hide the claim.** Tracks feature only the first long Text field
   (80+ characters) and drop the others from the meta line. Contract fields must sit
   outside that rule, with the cue on its own line.
4. **`role` creates tracks.** The pilot has no `tracks:` key, so every Choices field
   gets pages. `tracks/role/{anchor,fold}` appear, and `tracks/status/{anchor,fold}` go
   away.
5. **No label needs rewording.** Comparing words only, 14 of 15 section choices match
   their heading today, including `Turn, Session, …` against `Turn < Session < …`. Only
   the unheaded intro needs an override, and only `## 6` has no choice.
6. **The host evidence is clean.** The arrow lines' indentation already encodes hosts.
   All 49 dated `📎 Fold →` verdicts agree with it, and the other 2 folds are the
   hostless intro ones. Zero conflicts on 2026-12-13.
7. **Migration cannot be one commit.** Schema and record writes are separate guarded
   commands. It becomes four previewed steps, each with a saved inverse.
8. **Keys belong in a modal, not the cabinet.** Cabinet bodies are passive, and in Live
   Preview Vim owns `p`, `x`, `J` and `u`. Every keyboard editor in this family is a
   modal. So the cabinet gets pointer actions, and the keys live in a **Beats sheet**.
   It also opens from anywhere, so marking §3.2 never means scrolling to the top. This
   absorbs the report's optional Phase 4 "cues modal".
9. **"To write" is taken on the Prose Card.** `N to write` already counts stub sections
   there. The pill therefore says only `5/71 placed`.

## Governing decisions

- `decisions:prose-notes-are-owned-prose`: bob writes zero bytes into the bound note.
  The one authored-note edit, retiring the arrow lines, is an agent edit that Bryan's
  plan answer authorizes.
- `decisions:album-tracks-are-stored-projections`: `bob albums sync` stays the only
  track writer, and no track ever writes back.
- `decisions:album-subtracks-nest-by-choice-parent`: the section field's choices are the
  only outline. `prose.sections` holds heading exceptions, never structure.
- `decisions:cabinets-absorb-catalogs-at-render-time`: the Beats cabinet is derived. It
  hides nothing, stores nothing, and has no inner scroller.
- `decisions:album-editor-reorders-stay-among-siblings-structure-changes-are-explicit`:
  `J`/`K` move only among siblings. Host and section changes are separate, named
  gestures.
- `decisions:card-editors-cover-authored-type-fields`: each new authored key is editable
  from its card's `=` editor (`record_beats`, `schema_prose_row`).
- `decisions:album-fields-carry-descriptions` and
  `decisions:album-choices-carry-descriptions`: everything scaffolded arrives described.
- `decisions:capture-keystrokes-have-latency-budgets` and
  `decisions:mac-capture-is-a-thin-client`: the capture grammar does not change, checks
  add no reads per keystroke, and Bob Mac Capture needs no change.
- `decisions:record-plus-names-a-sibling`: unchanged. Stored hosts use its
  `[[album/stem|Title]]` form.
- `decisions:tree-notes-walk-sibling-rings`: unchanged.
- `decisions:q-and-ctrl-bracket-mirror-esc`: the Beats sheet and its pickers close with
  Esc, `q` and Ctrl+`[`.
- `decisions:bob-cli-releases-ride-a-daily-train`: every CLI and JSON change is
  additive, so no `!`. Never edit the `Cargo.toml` version or `CHANGELOG.md`. The train
  is why the migration waits for every host.

## Design principles

1. **Intuitive: the plan sits where the writing happens.**
   - The sheet opens on the section under the caret.
   - Vocabulary is what Bryan already uses: anchor, fold, placed, later, cut, beat.
   - Marking a beat is one key. Anything that touches more records says which, first.
2. **Reliable: no gesture can strand a beat.**
   - One pure function computes the plan, and every surface reads it. The plugin never
     recomputes order, nesting or validity.
   - Typed writes are refused for what _they_ break, never for what was already broken.
     Hand edits warn and name the fix.
   - Every write is guarded by fingerprints and returns exact inverse ops.
   - Albums without a `prose:` block keep byte-identical output, proven by goldens and
     by a live dry run.
3. **Beautiful: it gets quieter as the post gets written.**
   - A placed beat dims to one line. A finished section folds to a tick.
   - One hue, the note's own. No progress bar and no score.
   - Cues and claims are the loudest text on an open beat, because they are what Bryan
     writes from.

## The contract

### The binding

```yaml
prose:
  note: "[[sase_blog_contents]]"
  section_field: section # optional; this is the default
  sections: # optional; only for choices whose heading can't be matched
    intro: preamble # the unheaded opening
```

- `note` must resolve to exactly one `[[prose]]` (or legacy `[[article]]`) note.
- Two albums naming the same note are both held, and each finding names the other.
- The prose note gets no back-pointer. Reports derive it.
- `section_field` must name a single-value Choices field.
- A `sections` value is `preamble` or the words of one heading. Unknown choices warn.
- An invalid block **holds only the prose behavior**. The album keeps working exactly as
  an unbound one, and a finding names the fix.

### The fields

| Field       | Kind              | Values and rule                                                                                                                                                                                       |
| ----------- | ----------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `status`    | Choices, required | `seed → to_write → placed`, or `later` / `cut`. Active means `to_write` or `placed`, and both need a `role`. No schema default (the parser refuses one).                                              |
| `role`      | Choices           | `anchor` earns its own beat. `fold` is a sentence or three inside a host's beat. It survives every status change.                                                                                     |
| `host`      | Link              | The anchor a fold lives in: same album, same section, `role: anchor`, not itself, and no fold-to-fold chains. Stored as `[[album/stem\|Title]]` and compared by target, so a stale alias is harmless. |
| `placement` | Text              | The one-line cue: the job this beat does. Over 140 characters warns.                                                                                                                                  |
| `order`     | Number            | Story position among siblings: anchors in one section, folds under one host, or hostless folds in one section. Bob-managed in steps of 10. Unset sorts last, then by title.                           |

- **Extra statuses.** A choice outside the five is allowed and counts as parked.
- **New groups.** When a write changes a record's section or host without placing it,
  bob clears its stale `order`, so it arrives at the end of its new group.
- **Parked records keep their facts.** Cutting a fold keeps its role, host, cue and
  order, so bringing it back restores its place.

### The beat plan

A pure module, `src/native/albums/prose_plan.rs`, turns the declaration plus the
already-indexed records into one ordered value:

```text
sections (outline pre-order)
  └ anchors, active, by (order, title)
      └ folds, active, by (order, title)
  └ loose: active records with no usable role or host
unsectioned: active records with no section
parked: seed, later, cut, other (each by section, then title)
attention: one notice per problem, naming a record listed above, with a code and a fix
counts: placed / active, per section and overall
```

- The first three groups together list every record exactly once. A property test proves
  it.
- A broken record is never dropped. It falls to `loose`, or to `other` when its status
  is unknown, and `attention` says what is wrong.
- Consumers: `bob albums check`, `bob records check`, the list JSON, the index, tracks,
  editions, `bob prose cues`, write validation and the plugin.

### Rules on typed writes

Checks run on the final state of the whole envelope. They cover only records the
envelope touches, and only when it sets `status`, `role`, `host` or the section field.
Editing a claim or adding a note is never refused for an old problem.

| Code                     | Refuses when                                                                                                         |
| ------------------------ | -------------------------------------------------------------------------------------------------------------------- |
| `prose_role_required`    | An active status has no role.                                                                                        |
| `prose_host_invalid`     | The host is missing, in another album, itself, or not an anchor.                                                     |
| `prose_host_on_non_fold` | A non-fold carries a host. The hint says to clear it in the same write.                                              |
| `prose_host_section`     | A fold and its host differ in section. The hint gives both fixes.                                                    |
| `prose_host_required`    | An active fold has no host in a section that has an active anchor.                                                   |
| `prose_anchor_has_folds` | An anchor is parked, demoted or moved while active folds outside this envelope still name it. `affected` lists them. |

Placing an anchor never cascades to its folds. The same conditions on hand-edited YAML
are warnings from `bob albums check` and `bob records check`. Heading drift and missing
cues are info.

### Heading alignment (read-only)

- Reuse the section model in `src/native/prose/`. Compare words only: drop the section
  number, inline markup, emoji, punctuation and case.
- Each section is `matched` (with its heading line), `preamble`, or `missing`.
- Two headings matching one choice is a finding. Extra authored headings are silent.

### Writing several records at once

The `bob records update` envelope grows, with version 1 unchanged:

```json
{
  "schema_version": 1,
  "expect_records": {
    "sase_is_a_meta_harness": "sha256:…",
    "auto_retry_agent_failure": "sha256:…"
  },
  "ops": [
    {
      "op": "field.set",
      "stem": "sase_is_a_meta_harness",
      "field": "status",
      "value": "cut"
    },
    {
      "op": "field.set",
      "stem": "auto_retry_agent_failure",
      "field": "status",
      "value": "cut"
    },
    {
      "op": "order.move",
      "stem": "model_alias_pools",
      "before": "installs_and_updates"
    }
  ]
}
```

- `stem` on an op targets a record of the same album. Without it, the op targets the
  command's `STEM`, as today.
- `STEM` may be omitted only with `-i`, and only when every op has a `stem`. Every
  touched record needs its fingerprint in `expect_records`.
- "Each field at most once" now applies per record.
- `order.move` takes one of `before`, `after`, `first` or `last`. It uses the gap when
  one exists, else renumbers that sibling group in tens.
- The response keeps today's keys for the command's `STEM`. It adds `records[]`, with
  the same shape per touched record, and one `inverse` envelope that undoes the whole
  write. On a prose album it also adds the fresh plan as `prose`.
- One stale record refuses the whole envelope and returns its current state. Nothing is
  written in part. One envelope is one commit.

### JSON and CLI surface

- **`albums[].prose`** in `bob albums list -f json`, only for bound albums:
  - `note`, `note_title`, `section_field`, `state` (`ready` or `held`), `counts`;
  - `sections[]`, with `value`, `label`, `depth`, `heading` (`state`, `text`, `line`),
    `placed`, `active`, `anchors[]` (each with `folds[]`) and `loose[]`;
  - `unsectioned[]`, `parked`, `attention[]`.
- **A beat row** carries `stem`, `path`, `title`, `status`, `role`, `order`, `cue` (the
  placement), `lead` (the album's featured text, the claim here) and `fingerprint`. One
  report is enough to paint and to write.
- **Capabilities**: `prose_albums_v1`, and `record_batch_v1` for the envelope.
- **`bob albums update`** gains `prose.set`.
- **`bob records reorder TYPE STEM`** takes exactly one of `--after STEM`,
  `--before STEM`, `--first`, `--last`. It is sugar over `order.move`.
- **`bob prose cues NOTE`** is a read-only report.
- New options get short aliases that don't clash with `-b`, `-d`, `-f` or `-i`, per
  `cli_rules.md`.

## What generated pages look like

- **The index** (`[!records]`) keeps its exact line grammar and stays flat, so the
  plugin parser needs no change. Within each group, records follow the story: each
  anchor, then its folds, then loose folds, then parked records.
- **Section tracks** nest the story. An anchor keeps today's heading level and each of
  its folds sits one level deeper. Numbering, escaping and past-H6 behavior follow the
  existing rules.

  ```markdown
  ## 1. SASE Is a Meta-Harness

  [[sase_blog_zettel/sase_is_a_meta_harness|↗ Zettel]] · ✍️ To write · ⚓ Anchor

  _Cue — open on what a meta-harness is not._

  ### 1.1 Auto-Retry Agent Failure

  [[sase_blog_zettel/auto_retry_agent_failure|↗ Zettel]] · 📌 Placed · 📎 Fold

  _Cue — one clause: routing around an exhausted allowance._
  ```

  - `order` never prints. `host` prints only when the fold isn't nested under it.
  - The cue gets its own line, so the claim stays the featured text.
  - Parked records come last in their section, after a quiet _Not in this draft_ line,
    unnumbered.

- **Other tracks** of a prose album list records flat in story order, so
  `tracks/status/to_write.md` reads as "what's left, in order".
- **Editions** follow the index, so `bob ref create <album> -S <section>` prints a cue
  booklet in story order.
- **Walk lines** keep title order. The "chapter order equals walk order" test narrows to
  albums without a `prose:` block.

## The Obsidian experience

Everything here is desktop only, paints from the cached album report, and is absent on
an unbound note. Mobile, print, embeds and Source mode show clean authored Markdown.

### Prose Card: the pill and the Beats cabinet

- **Pill**, in the measures row: `📇 5/71 placed`. Its tooltip names the album. Clicking
  it opens the Beats sheet.
- **Cabinet.** A new kind `beats`, noun **Beats**, ranked between Prose and Chapters,
  closed by default. The closed header reads `5 of 71 placed`, with an attention chip
  only when `attention` is non-empty.
- **Body.**
  - Section rows in outline order with `placed/active`. A section's name jumps to its
    heading.
  - Opening the cabinet expands the caret's section and no other.
  - An anchor shows its title, its lead on one dim line, then its folds as
    `title — cue`.
  - Placed rows are one dim line with a tick. A finished section folds to `✓`.
  - The last row is `Parked · …`. Anything in `attention` shows in a labelled strip with
    its fix.
- **Actions** on row hover or focus: 📌 place, ⏭️ later, ✂️ cut, ↗ open. The header has
  **Open sheet**.

### The Beats sheet

A modal in the Record Card editor's style, sharing the cabinet's row renderer.

- **Opens** with `gb` in Vim normal mode ("go to beats", free today), **Open beats** in
  the palette and Command Mode, the pill, or the cabinet. It works in the bound post
  (landing on the caret's section), on any of its records (landing on that record) and
  on the album note.
- **Returns** you to the same caret and scroll position on close.

| Key                                | Does                                                                      |
| ---------------------------------- | ------------------------------------------------------------------------- |
| `j` / `k`, arrows, Ctrl+N / Ctrl+P | Move between beats                                                        |
| Tab / Shift+Tab                    | Next / previous section                                                   |
| `p`                                | Place it, or take it back to To write                                     |
| `P`                                | Place an anchor and all its to-write folds, after showing the count       |
| `l` / `x`                          | Later / cut. Again brings it back, to To write or, with no role, to Seed. |
| `J` / `K`                          | Move among its siblings                                                   |
| `h`                                | Pick a host. On a seed or an anchor, this makes it a fold.                |
| `a`                                | Make it an anchor                                                         |
| `m`                                | Move to another section. An anchor brings its folds.                      |
| `c`                                | Edit the cue in place                                                     |
| Enter                              | Close and jump to this section in the post                                |
| `o`                                | Open the record                                                           |
| `u`                                | Undo the last gesture                                                     |
| `/`, `?`                           | Filter; list the keys                                                     |
| Esc, `q`, Ctrl+`[`                 | Close                                                                     |

- **Every key has a visible button** on the focused row or in the footer.
- **Writes are optimistic.** The row changes in the next frame, then one envelope runs.
  A refusal puts the row back and shows bob's sentence. Gestures queue and run one at a
  time, each taking fingerprints from the previous response.
- **Stranded folds.** Parking, demoting or cutting an anchor that has active folds opens
  one small sheet naming them, with three choices: do the same to them, pick a new host,
  or cancel. It never picks for you.
- **Triage asks for a cue.** After `a` or `h` on a seed, the cue line opens for typing.
  Enter on an empty line skips it.

### Record Card and Schema Card

- **Anchor record**: a `Carries` line with a chip per fold, in order. It replaces the
  hand-kept `Carries:` notes, which stay as history.
- **Fold record**: a host chip, `in ⚓ SASE Is a Meta-Harness`.
- **Record Card editor** (`=`): `host` opens an anchor picker, same section first.
  `order` sits under Managed, read-only, pointing to the Beats sheet.
- **Schema Card**: a **Prose** row naming the bound note, with an editor for the note,
  the section field and the heading exceptions. Contract fields and their required
  choices wear a 🔒 whose tooltip says which note locks them. Labels and descriptions
  stay editable.

## Budgets

Record real numbers, before and after, in each phase's closing note.

| Surface                                               | Budget                                                                               |
| ----------------------------------------------------- | ------------------------------------------------------------------------------------ |
| `bob albums list -f json` on the live vault           | At most one extra file read per bound album; at most 40 KB more output (70 KB today) |
| Capture keystroke lanes (`scripts/dev/bench_capture`) | No change beyond noise                                                               |
| Card paint on an unbound prose note                   | No bob spawn and no added work past one map lookup                                   |
| A beat gesture                                        | Row repaints in the next frame. Report the p95 of the write behind it.               |
| `bob albums sync -d` with no bound album              | Zero changes                                                                         |

## Phases

Each phase agent reads this whole plan first. Shared rules:

- **bob-cli phases** finish with `just check`, update the docs they make wrong, and run
  `just docs-gen` and `just docs-check`. Read `cli_rules.md` and `docs.md` with
  `/sase_memory_read` before touching commands or docs.
- **bob-plugins phases** open the repo with `/sase_repo` and read its `AGENTS.md`. They
  edit `src/` fragments (at most 1000 lines, registered in `fragments.json`), never
  `main.js`. They finish with `npm run build`, `npm test`, the docs scripts, a manifest
  bump, then `bob plugins sync`. If that sync refuses to overwrite, stop and report.
  Never pass `-F`.
- Until `migrate_pilot` runs, no live album has a `prose:` block, so everything ships
  dark.

```text
prose_binding ─┬─ prose_schema_op ─┬──────────────── schema_prose_row ─┐
               ├─ narrative_order ─┼─ migrate_pilot ───────────────────┤
               ├─ prose_cues ──────┤                                   ├─ finish
               ├─ prose_rules ─────┴─ record_beats ─┐                  │
               └─ beats_cabinet ────────────────────┴─ beats_sheet ─ beats_arrange
record_batch ──── prose_rules
```

### Phase `prose_binding` (bob-cli)

- **Parse.** Add `Prose` to `define_album_frontmatter_keys!` in `albums/mod.rs`, and the
  parsed block to `AlbumDeclaration`. Duplicate-owner detection lives in the registry.
- **Plan.** Build `prose_plan.rs` as specified, from `GroupingRecord`s and the
  `ChoiceOutline`. Use no I/O. Take the parsed section list as an argument.
- **Findings.** Add `album_prose_*` codes to `bob albums check` and `bob records check`,
  each with a fix. Model them on `push_walk_findings`.
- **JSON.** Add `albums[].prose` and `prose_albums_v1`.
- **Fingerprint.** `album_schema_fingerprint` includes the block only when present, so
  every unbound album's fingerprint stays identical.
- **Parity table.** Add the `prose` row to `props/editor_coverage.rs`. If it can't name
  an op that doesn't exist yet, land the row in `prose_schema_op` and say so here.
- **Tests.**
  - Property: every record appears exactly once, and the order is total and
    deterministic.
  - Held states: missing note, wrong type, two owners, bad section field.
  - Alignment: the pilot's 15 labels, the preamble, duplicate headings.
  - A half-migrated album, with `status: anchor` under a binding, lists those records
    under `other` with a notice, and refuses nothing.
- **Proof.** On the live vault, check output and `bob albums sync -d` match the previous
  build exactly, and the list JSON differs only by the new capability.
- **Docs.** `docs/records.md` § "Prose albums", plus the JSON reference.

### Phase `record_batch` (bob-cli)

- **Protocol.** Extend `records/protocol.rs` and `execute_update_envelope` as specified,
  except `order.move`, which belongs to `prose_rules`.
- **Transaction.** Plan every record against one overlay, rebuild the index and walk
  once, and write through `write_staged_files_guarded`.
- **Compatibility.** Pin today's single-record request and response bytes with goldens.
- **Tests.** One stale record among many, a duplicate field on one record, a record from
  another album, the missing-`STEM` form, an inverse that restores original bytes
  (comments, quoting and key order included), an injected mid-write failure that leaves
  nothing changed, and a 75-record envelope.
- **Docs.** `docs/records.md` § "Updating with an envelope".

### Phase `prose_rules` (bob-cli)

- **Validation.** Check the plan before and after the envelope, and apply the rules
  table. Use one function for `bob records update` (flags and envelope),
  `bob records new`, and record capture.
- **Capture.** Use the `FolderIndex` capture already loaded. Run only when the item sets
  a contract field on a prose album. Bench before and after.
- **Ordering.** Add `order.move`, the clear-on-regroup rule and `bob records reorder`.
- **Response.** Return the fresh `prose` plan with every update on a bound album.
- **Tests.**
  - Each refusal, its hint and its `affected` list.
  - Each fix the hint suggests really passes.
  - An unrelated edit on an already-broken record succeeds.
  - Anchor plus all folds in one envelope succeeds.
  - Gap reuse, renumbering and exact inverses.

### Phase `prose_schema_op` (bob-cli)

- **Op.** `prose.set` takes `note` (or `null` to unbind), `section_field` and
  `sections`. It refuses a note that isn't prose, or one another album already names.
  `walk_by.set` is the template, across `update/{protocol,ops,spans,plan,run}.rs`.
- **Scaffold.** Binding adds whatever is missing, in the same preview and the same
  write, and lists it as `scaffolded[]`:
  - missing contract fields, after the section field, in the order `role`, `host`,
    `placement`, `order`;
  - missing status choices, each after the nearest contract choice before it;
  - the label and description text below.
- **Locks.** While bound, removing a contract field, a required choice or the section
  field refuses `prose_contract_locked` and names the note. Unbinding keeps all data and
  only unlocks.
- **Inverse.** Undoing a bind also removes what it scaffolded, when unused.
- **Tests.** Bind a bare album, an album with its own `status`, and a copy of the
  pilot's schema. Also rebind, unbind, undo to original bytes, and each lock.

| Key               | Label       | Description                                                                             |
| ----------------- | ----------- | --------------------------------------------------------------------------------------- |
| `status`          | Status      | Where this stands: triage each seed once, then mark it Placed when the piece covers it. |
| `status.seed`     | 🌱 Seed     | Not yet triaged for this piece.                                                         |
| `status.to_write` | ✍️ To write | Triaged and wanted; its prose isn't in the piece yet.                                   |
| `status.placed`   | 📌 Placed   | Covered by prose in the piece, not just linked; edit the piece from now on.             |
| `status.later`    | ⏭️ Later    | Kept for a future piece, not this one.                                                  |
| `status.cut`      | ✂️ Cut      | Dropped from this piece, but kept on record.                                            |
| `role`            | Role        | Whether this earns its own beat or lives inside another; choose Fold when torn.         |
| `role.anchor`     | ⚓ Anchor   | Earns its own 100–300 word beat because the piece or its folds lean on it.              |
| `role.fold`       | 📎 Fold     | Earns 1–3 sentences inside its host anchor's beat.                                      |
| `host`            | Host        | The anchor, in the same section, whose beat this fold lives in.                         |
| `placement`       | Placement   | One line saying the job this beat does where it lands.                                  |
| `order`           | Order       | Story position among its siblings; bob manages it, so move beats instead of typing it.  |

### Phase `narrative_order` (bob-cli)

- **First**, capture goldens of today's index, track, walk and edition bytes for albums
  without a binding.
- **Implement** "What generated pages look like" in `grouping.rs` (which also feeds the
  editions), `index.rs`, `tracks.rs`, `track_render.rs` and `projection.rs`. Contract
  fields leave the featured-text rule only on prose albums.
- **Tests.** A pilot-shaped fixture: a parent chapter with own records and child
  sections, loose folds, parked records, a depth that clamps, and an unset order. Also
  `render(sync(x)) == x`, and the narrowed walk-order test.
- **Proof.** A live `bob albums sync -d` shows zero changes. On a scratch copy of the
  vault, bind the pilot, sync, and attach the before and after `what` track and index to
  the closing note.
- **Docs.** Album tracks, numbering and index sections of `docs/records.md`.

### Phase `prose_cues` (bob-cli)

- `bob prose cues NOTE [-s SECTION] [-f json]` prints the plan for the album bound to
  NOTE. It writes nothing.
- Human output mirrors the Beats cabinet: headings as they read in the post, anchors
  with their lead, folds with their cue, placed rows dim.
- An unbound note exits 2 and says how to bind one. A section with no match lists the
  near ones.
- JSON returns the same object as `albums[].prose`, so agents have one shape to learn.

### Phase `beats_cabinet` (bob-plugins)

- **Data.** Read `prose` from the cached album report, indexed by the bound note's path.
  The decoder already accepts unknown keys. A missing capability or a held binding means
  no pill and no cabinet.
- **Cabinet.** Add the `beats` kind (`240wa`), its defaults (`240wn`), and a derived
  provider modelled on `241tc`. Put the pill in the Prose Card host (`249n`/`249m`).
  Build one row renderer, for the sheet to reuse.
- **Actions.** Place, later and cut are one-record envelopes through today's record
  update service. A refusal shows bob's sentence. `record_beats` adds the sheet that
  resolves one.
- **Tests.** Model, paint keys, numbering with and without the Prose cabinet, unbound
  notes unchanged, the caret's section, and fail-open on a malformed `prose` object.
- **Docs.** Prose Card and cabinets pages.

### Phase `record_beats` (bob-plugins)

- **Card.** Carries and host chips, from the report's plan. `242i` is already at the
  1000-line limit, so use new fragments.
- **Editor.** The anchor picker, with a filter, same section first, and lead text.
  `order` under Managed.
- **Batch writes.** Extend the record update service (`242l`) to send and decode
  `record_batch_v1` envelopes.
- **Stranded-folds sheet.** One shared component that takes a refusal's `affected` list
  and returns one batch envelope. Wire it into the Record Card editor. The cabinet gets
  it from whichever of `beats_cabinet` and this phase lands second.
- **Tests.** Each choice builds the right envelope, cancel writes nothing, and records
  on unbound albums look as they do today.
- **Docs.** Record Card page.

### Phase `schema_prose_row` (bob-plugins)

- **Prose row.** Show the note, section field and exceptions. Follow the `walk_by`
  toggle (`241yg`): dry-run, show what will be scaffolded, then save.
- **Pickers.** Prose notes; eligible single-value Choices fields; and per unmatched
  choice "the opening", one of the post's headings, or "leave unmatched".
- **Locks.** Badges and refusal text for `prose_contract_locked`.
- **Tests and docs.** A bind, rebind and unbind round trip; the albums page.

### Phase `beats_sheet` (bob-plugins)

- **Sheet.** The modal shell, opening rules, caret and scroll restore, navigation,
  filter, and the `p` `P` `l` `x` `u` `o` Enter `?` keys. Build on the Record Card
  editor's modal and session (`242m`).
- **Entry points.** The command, its Command Mode row, and the pill and cabinet links.
- **The `gb` key.** Map it in the vault's `obsidian_vimrc.md` next to `gy`. Re-check
  that it is still free.
- **Queue.** Optimistic overlay, serial writes, rollback on refusal, per-gesture undo.
- **Tests.** Rapid mixed gestures settle to bob's state, a stale record recovers, undo
  after `P` restores every record, and a close mid-write still finishes.
- **Docs.** A "Beats sheet" page in the plugin reference, with the key table.

### Phase `beats_arrange` (bob-plugins)

- **Keys.** `J` `K` `h` `a` `m` `c`, as specified, with pointer equivalents. Dragging is
  a follow-up, not part of this phase.
- **Explicit structure.** `h` and `m` name their destination and the folds that come
  along before they write.
- **End-to-end.** A new `scripts/obsidian-beats-e2e.cjs` on a temporary vault, with bob
  built from master. Cover bind, open on the caret's section, place, cut with folds,
  undo, reorder, re-host, and triage with a cue. Assert that the **prose note's bytes
  never change**, and take light and dark screenshots.
- **Review the screenshots** against the design principles and fix what reads as noisy.

### Phase `migrate_pilot` (live vault)

Everything goes through typed, previewed operations. There is no one-off migration tool.
Never edit a record file by hand.

1. **Hosts.** Read `tailnet.md`. Run `scripts/dev/bob-host-currency` with
   `--commit <sha>` for the landed commits of every phase this one depends on. The
   script also insists on one `--plugin <id>=<marker>`; any marker already deployed will
   do. An older bob on any host would re-sort the pages at its next sync. If a host
   lags, change nothing and wait with `/sase_monitor`.
2. **Baseline.** `bob albums sync -d` reports zero changes. Save copies of the album and
   all records outside the vault.
3. **Inventory again.** Recount statuses, arrow lines and `📎 Fold →` verdicts. On
   2026-12-13 these were 20 anchor, 51 fold, 3 cut, 1 seed, 71 unique arrow lines and 49
   verdicts with no conflicts. Never guess about a conflict: in step 5 that record
   becomes a `seed` with its `role` kept and no `host`, and goes on a review list for
   Bryan.
4. **Schema, part 1.** One `bob albums update`:
   - `prose.set` with the `intro: preamble` exception;
   - a new section choice before `close`, labelled
     `👷 What's left for Software Engineers?`, described as "The job engineers have left
     once agents write the code, and where that ends.";
   - the `status` field and choice descriptions from the table in `prose_schema_op`,
     which replace wording that tells Bryan to name hosts in dated notes.
   - Then add `role` to `index_facets` in YAML (no op covers that key), so rows still
     show ⚓ or 📎.
5. **Records.** One batch envelope, reviewed as a dry run first:
   - anchors and folds become `to_write` with their `role`;
   - `host` comes from arrow indentation, checked against the dated verdicts;
   - `order` comes from the arrow lines' top-to-bottom sequence, in tens per sibling
     group;
   - `placement` is condensed from each record's own accepted verdict (its "to …" phrase
     or `Job:` line) into one line of at most 140 characters, and left empty when there
     is none;
   - the three §6 records move to the new section;
   - cut and seed records change nothing.
6. **Schema, part 2.** Remove the unused `anchor` and `fold` status choices.
7. **Sync.** Preview, then run `bob albums sync`. A second run changes nothing.
8. **Verify.**
   - Every record's `## Notes` is byte-identical to the saved copy.
   - `bob prose cues` lists sections and beats in exactly the post's arrow order.
   - `bob albums check` has no new findings, and `sase_blog_contents.md` is
     byte-identical.
   - `bob ref create sase_blog_zettel -d` previews in story order, with and without one
     `-S <section heading>`.
   - No authored note links to the removed `tracks/status/anchor` or `fold` pages.
9. **Rollback.** Save each step's inverse envelope with `sase artifact create`. On any
   failed check, replay them in reverse and report.

> [!decision] sections_six_seven = split_and_place In step 5, the three §6 records and
> the two §7 records (_Tree Shaker Not a Jelly Maker_, _Out of Tokens_) are written as
> `placed`, with their role, host and order kept. First confirm that each section still
> holds finished prose, not a TODO.

> [!decision] sections_six_seven = split_only The three §6 records still move to the new
> section, but all five are written as `to_write`.

### Phase `finish` (live vault, all repos)

1. **Deployed.** `scripts/dev/bob-host-currency` passes on every host, with the bob-cli
   commits from `migrate_pilot` and a `--plugin bob-ledger-tools=<marker>` that only
   `beats_arrange` ships. Wait with `/sase_monitor` if not.
2. **Live check.** Open the real post in Obsidian. Confirm the pill, the cabinet, and
   the sheet on three sections. Place one beat, undo it, and confirm the record is
   byte-identical afterwards.
3. **Arrow lines.** See below.
4. **Memory.** Apply only the accepted memory decisions, through `/sase_memory_write`.
5. **Hand off.** Give Bryan the measured budgets, the migration's review list,
   screenshots, and the follow-ups below.

> [!decision] retire_arrow_lines Delete from `sase_blog_contents.md` exactly the lines
> that consist only of a `→` link to a record of this album, plus the blank lines that
> leaves doubled.
>
> - First compare them with `bob prose cues`. If a line names a beat the plan doesn't
>   have in that section, stop and report it. Bryan may have added lines since the
>   migration.
> - Where only the order differs, the records win, because `J`/`K` moved them later.
> - Check that removing those lines is the whole diff, that the file didn't change
>   underneath, and that `bob prose outline` reports the same sections.

> [!decision] retire_arrow_lines = no Leave the post untouched. Tell Bryan that the
> lines are now a second copy of the order, and that new proofs still print them.

## Memory

All memory edits happen in `finish`, through `/sase_memory_write`, and only as these
decisions allow. When one is off, record a `PROPOSED FOLLOW-UP:` note as that skill
directs.

> [!decision] card_glossary_fixes The Beats cabinet makes both entries wrong.
>
> - **`glossary:prose-card`** says "With no child prose cabinets, the details fold is
>   the one rung." A bound note now has a Beats cabinet even with no child prose. Add
>   the pill and the cabinet.
> - **`glossary:cabinet`** lists every content cabinet by card, and gives the prose card
>   only Prose and Outline. Add Beats.

> [!decision] prose_album_memory Bryan's task asks for "zettel album" and "zettel
> record" glossary entries, so a yes is the likely answer. It still defaults to off,
> because the request is in the task and not in the launch prompt, and additions to
> memory need an explicit yes. The two decision records are the report's proposal. They
> share this switch because a plan takes at most five decisions. To take only the
> glossary entry, say so in feedback.
>
> - **`glossary:prose-album`** (aka zettel album, zettel record, beat): an
>   [[album-note]] whose `prose:` block names the one [[prose-note]] it feeds. Define
>   anchor, fold, host, cue and story order in a sentence each. Say that bob never
>   writes the bound note, and that a zettel record is an ordinary [[record-note]] in
>   such an album. Not a Zettelkasten, a new note type, or a generated manuscript. Use
>   the name chosen in `capability_name`.
> - **`decisions:prose-albums-bind-one-authored-note`**: an album binds one way to one
>   author-owned prose note, and bob writes nothing into it. Rejected: generated
>   headings and section files, a managed block in the post, a new album species.
>   Reopens past about 20,000 words.
> - **`decisions:placement-facts-live-on-the-record`**: role, host, cue and order live
>   on the record and survive status changes, and generated lists follow them. This
>   replaces November's "no order field" ruling, which no decision record holds.
>   Rejected: anchor and fold as statuses, order kept in the post, a placed date.

## Follow-ups, not in this epic

- **`bob prose scaffold`**: one-time headings for an empty post. Useful at the start of
  the next post, not this one.
- **Same-section anchors first** when completing `host::` in capture, and
  `host:: +stem`.
- **Cue strips under headings**, and dragging in the Beats sheet, if the sheet alone
  proves not to be enough.
- **Snapshots and agent proofreading** from `^better-prose-notes`. They are separate
  ideas, so file them separately if still wanted.

## Non-goals

- Generating or assembling prose, or splitting the post into files.
- Guessing from the text whether a beat is covered. Only Bryan says so.
- One record feeding two posts, or one album feeding two.
- Changing capture grammar, the record walk, or Bob Mac Capture.
- Writing back from any generated page.

The post never waits on this epic. It stays one authored file from start to finish, so
Bryan can keep writing through every phase.
