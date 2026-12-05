---
tier: epic
title: "Described album choices: the meaning beside every name"
goal: "Every album choice carries one short, plain-text description that says what
  qualifies and where its boundary with its neighbours lies. New choices are born
  described; legacy gaps warn without ever holding an album. The description appears on
  the choice's stored track page and Track Card, and beside the choice in every menu
  that offers it: the Record Card `=` picker, the Schema Card, the Bob Mac Capture
  Record Card, and zsh completion. All 82 live choices in the vault are backfilled with
  reviewed copy. The work runs beside `bob-cli-uj` without changing its plan, and waits
  for an in-flight uj phase only where both touch the same surface.

  "
decisions:
  tv_watched:
    ask: How should TV ✅ Watched be defined in the backfilled copy?
    choices:
      run:
        The run we set out to watch is done (one season counts); Watching means partway
      series:
        Every season released so far is done; a caught-up show waiting on more stays
        Watching
    default: run
    why: Matches how we actually stop shows; Dropped already covers abandoning one
    answer: run
  decision_record:
    ask: Record the contract as a new decisions:album-choices-carry-descriptions strand?
    memory:
      - decisions:album-choices-carry-descriptions
    default: false
    answer: true
  glossary_strands:
    ask: Teach glossary:album-note and glossary:track-card about choice descriptions?
    memory:
      - glossary:album-note
      - glossary:track-card
    default: false
    answer: true
phases:
  - id: contract
    title:
      "bob-cli contract: parse, warn, fingerprint, report, and advertise descriptions"
    depends_on: []
    size: medium
    description:
      "contract: parse choice and field `description`, add the three warning families,
      keep undescribed fingerprints byte-stable, add JSON keys and the
      `album_choice_descriptions_v1` capability, document the writing guide, and record
      the coordination edges and notes on bob-cli-uj."
  - id: update_ops
    title: "`bob albums update` reads and writes descriptions, byte-safe and undoable"
    depends_on:
      - contract
    size: medium
    description:
      "update_ops: accept `description` on choice.add, field.add choices, choice.set,
      and field.set; patch YAML spans in place; fix parent-clear compaction; make every
      inverse restore descriptions exactly."
  - id: completion_payloads
    title: Capture completion and zsh menus carry descriptions
    depends_on:
      - contract
    size: small
    description:
      "completion_payloads: add `description`, `depth`, and `record.field_description`
      to capture-complete record-value rows, the zsh description column, and
      before/after bench numbers."
  - id: plugin_data
    title: "Plugin data layer: normalizers and report models keep descriptions"
    depends_on:
      - contract
    size: small
    description:
      "plugin_data: carry choice and field descriptions through every bob-plugins
      normalizer and report model, plus one shared lookup helper that later card phases
      call."
  - id: stored_pages
    title: Stored track pages, chapters, and editions open with the definition
    depends_on:
      - contract
    size: medium
    description:
      "stored_pages: after bob-cli-uj.4 and bob-cli-uj.6 close, project `summary:` into
      track frontmatter, add the italic callout lede, add chapter-section and
      edition-group ledes, and keep undescribed pages byte-identical."
  - id: mac_choice_list
    title: "Bob Mac Capture: the Record Card's vertical choice list"
    depends_on:
      - completion_payloads
    size: medium
    description:
      "mac_choice_list: replace the Record Card's horizontal choice strip with a
      two-line, depth-indented vertical list that shows each description and breadcrumb,
      and put descriptions on the fallback row's wrapping line."
  - id: track_card
    title: "Track Card: the definition under the headword"
    depends_on:
      - plugin_data
      - stored_pages
    size: medium
    description:
      "track_card: after bob-cli-uj.9 and bob-cli-uj.10 close, paint the description as
      the Track Card subtitle, accept the stored lede and `summary:`, style
      chapter-section ledes, show the add-description ghost, and add render-time
      tooltips to the cabinet, rail, and `[!records]` headings."
  - id: record_picker
    title: "Record Card `=` picker: two-line choice rows and the field rule"
    depends_on:
      - plugin_data
    size: small
    description:
      "record_picker: after bob-cli-uj.11 closes, render two-line choice rows with the
      field rule above them in the Record Card picker, and add description tooltips to
      the record sheet's choice chips."
  - id: schema_editor
    title: Schema Card authoring, then bob requires a description on new choices
    depends_on:
      - plugin_data
      - update_ops
    size: medium
    description:
      "schema_editor: after bob-cli-uj.11 closes, add the Description and How-to-choose
      inputs, the Nearby context, the undescribed marks, and the attention chip; deploy
      them; then land the `!` bob-cli commit that refuses undescribed new choices."
  - id: backfill
    title: Backfill the vault's 82 choices and accept every surface
    depends_on:
      - update_ops
      - stored_pages
      - track_card
    size: medium
    description:
      "backfill: once every host runs the described build, re-enumerate the live schema,
      apply the approved copy one guarded envelope per album, sync once, prove no
      warnings remain and nothing else changed, and hand off."
proposed_by: bbugyi200.apollo.research.7y.final.w0
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-05 12:34:51
status: wip
---

- **PROMPT:**
  [prompts/202612/album_choice_descriptions.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/album_choice_descriptions.md)

# Described album choices: the meaning beside every name

## Goal

Bryan wants every album choice to carry a description: the `section` and `status` fields
of `sase_blog_zettel`, and every other choice in the vault. Descriptions must appear on
the choice's Track Card and beside the choice in every completion menu. This plan
implements the consolidated research
`research:202612/described_album_choices/described_album_choices__final.md`. Bryan
agreed with all of its requirements except memory changes, which happen only through
this plan's memory decisions.

The meanings already exist, scattered: in `eat.md`'s body prose, in a highlighted
reference PDF (the zettel status ladder), and in a research report (the Adventures
statuses). None of them reach the point of choice. Bryan's open vault task
`bob_better_type_descs.md#^report-field-value-descs` ("These should be surfaced in
capture app and Obsidian!") is this work. Descriptions also serve the agents that file
records every day: they pick from definitions instead of bare labels.

**Live inventory** (2026-12-05): 8 albums, 17 Choices fields, 82 choices, and no
descriptions. The blog's `slop` and `tools` keys no longer exist. The backfill always
re-enumerates the live schema; it never trusts a hard-coded list.

## Coordination with `bob-cli-uj`: needed, but narrow

The two epics share one seam, the mapping-form choice parser and its writers. Their
surfaces overlap only where `bob-cli-uj` is restructuring a surface that this epic
decorates. So coordination is **sequencing, not merging**: this epic never folds into
`bob-cli-uj`, never reopens its closed phases, and never changes its plan or beads
beyond notes and dependency edges that point at them.

| Lane                             | Files                                                                      | Overlap with live `bob-cli-uj`                                                         | Start                       |
| -------------------------------- | -------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | --------------------------- |
| `contract`                       | `records/schema.rs`, `albums/mod.rs`, `report.rs`, `RecordChoice` literals | uj.1 and uj.5 are closed; no open phase owns these files                               | **Now**                     |
| `update_ops`                     | `albums/update/*`                                                          | uj.2 is closed                                                                         | After `contract`            |
| `completion_payloads`            | `capture_complete/*`, `completion/providers.rs`                            | uj.7 is closed                                                                         | After `contract`            |
| `plugin_data`                    | bob-plugins `241l`, `241u`, NH `551`                                       | uj.8 is closed; no open phase owns them                                                | After `contract`            |
| `mac_choice_list`                | bob-mac-capture only                                                       | None. It also fixes uj.7's invisible Mac breadcrumb.                                   | After `completion_payloads` |
| `stored_pages`                   | `track_render.rs`, edition renderer                                        | **uj.4** rewrites the callout and adds chapter sections; **uj.6** nests edition groups | When uj.4 and uj.6 close    |
| `track_card`                     | `249z*`, `241te`, `241tf`, `241r`, `241s`                                  | **uj.9** (Track Card outline), **uj.10** (`[!records]` outline)                        | When uj.9 and uj.10 close   |
| `record_picker`, `schema_editor` | `242i`, `242n`, `242o`, `241w`, `241x`, `241y*`, `242c`                    | **uj.11** builds the tree picker and parent picker in exactly these files              | When uj.11 closes           |
| `backfill`                       | `~/bob` album notes, then one sync                                         | uj.12 writes the blog's schema                                                         | Last, behind the host gate  |

Why wait instead of racing where lanes overlap: each gated lane decorates the output its
uj phase is still shaping (a chapter section's lede, a tree-picker row's second line, a
crumbed Track Card's subtitle). Racing would mean writing against a moving target and
then redoing the work.

**Mechanics.**

- The `contract` worker adds one dependency edge from each gated phase bead of this epic
  to its uj gate, with `sase bead dep add <this-phase> <uj-phase>`:
  - `stored_pages` → uj.4 and uj.6;
  - `track_card` → uj.9 and uj.10;
  - `record_picker` → uj.11;
  - `schema_editor` → uj.11.
- Every gated phase also checks its gate first, in case the scheduler ignores cross-epic
  edges. It runs `sase bead read <uj-phase> -r "<why>" -f json -N`. If the bead is not
  closed, it hands a polling wait to `/sase_monitor`. The poll uses
  `sase bead list -s all -n 0 -f json` and selects the id; it never calls `bead read` in
  a loop. When the bead closes, the worker pulls, rebases, and continues. If a gate bead
  is canceled or its epic is abandoned, ask Bryan with `/sase_questions`.
- The `contract` worker posts this hand-off agreement as one `sase bead note` on
  `bob-cli-uj` and on each of its still-open phases:
  1. `RecordChoice` gains `description: Option<String>`. Add `description: None` to any
     new struct literal when you rebase.
  2. `description` is a sibling of `label` and `parent` in the choice mapping. The
     capture `detail` field keeps its exact uj.7 breadcrumb meaning.
  3. Clearing a parent keeps every other key. An entry compacts to `key: label` only
     when `label` is its sole remaining key. This lands in `update_ops`.
  4. `bob albums check` reports `album_choice_description_missing` warnings on every
     album until the backfill. They are not regressions for "no new findings" or
     zero-change proofs, and they never reach stored bytes.
  5. No `description:` reaches the vault until uj.4 and uj.6 have finished their
     live-vault zero-change proofs, because `backfill` waits on `stored_pages`, which
     waits on them. The blog's description write takes a separate guarded envelope from
     uj.12's outline write.
  6. Capture breadcrumbs become visible in the Mac Record Card when `mac_choice_list`
     lands. uj.12's acceptance should not block on that.

## Governing decisions

- `decisions:album-tracks-are-stored-projections`. `bob albums sync` stays the only
  writer of track pages. The lede and `summary:` are projected bytes, never authored on
  the page. A description edit stales that choice's page and its ancestor chapters
  through the ordinary sync path.
- `decisions:cabinets-absorb-catalogs-at-render-time`. Tooltips and card subtitles are
  render-time only. The stored callouts and catalogs stay byte-for-byte bob's, and
  undescribed pages render byte-identical to today.
- `decisions:mac-capture-is-a-thin-client`. bob emits `description`, `depth`, and
  `field_description`, and the Mac only paints them, decoding with `decodeIfPresent`.
  The Mac never reads album schemas.
- `decisions:capture-keystrokes-have-latency-budgets`. `capture-parse` (the
  per-keystroke lane) is untouched. `capture-complete` carries the new keys from the
  already-parsed schema with no new reads, and states its bench cost before and after.
- `decisions:bob-cli-releases-ride-a-daily-train`. No `Cargo.toml` version or
  `CHANGELOG.md` edits. Every JSON addition is additive and unmarked. Exactly one commit
  carries `!`: the `schema_editor` phase's bob-cli commit, which makes `choice.add` and
  `field.add` refuse an undescribed new choice. The train is also why the backfill waits
  for every host.
- `decisions:q-and-ctrl-bracket-mirror-esc`. Every new Schema Card stage and input backs
  out with Esc, `q`, and Ctrl+`[`.
- `decisions:decision-rules-are-read-at-planning-time`. No existing record governs
  choice descriptions. The `decision_record` memory decision offers to mint one.

## Design principles (Claude leads design)

1. **Name, then meaning.** The label is the scannable headword. The description sits
   directly under it, one step quieter: smaller, muted, never bold. The breadcrumb says
   _where_ a choice lives and the description says _what it means_, so they never share
   a line. This one rule holds on every surface: page, card, picker, editor, and Mac.
2. **One sentence, plain text.** Aim for 100 characters or fewer. Over 140 warns.
   Multiline or blank text is refused when authored through bob. No Markdown, links, or
   HTML anywhere: `inert_text` on stored pages, `textContent` in plugins, plain `Text`
   in SwiftUI. A description states the membership test and the boundary with the
   nearest neighbour ("Charged every 28 days, so 13 times a year, not monthly"). It
   never restates the label.
3. **Born described, then flagged; never invalid.** Writers refuse a new undescribed
   choice. Readers treat a missing description as a warning that never damages the
   index, never blocks sync, never refuses capture, and never deletes a page. A missing
   sentence is a schema-quality defect, not a record-value defect.
4. **Descriptions are metadata, not behaviour.** They never change matching, defaults,
   lifecycle rules, walks, or bank calculations.
5. **Redesign only where there is no room.** The Mac Record Card's one-line capsule
   strip is the one surface without space, so it becomes a vertical list. Every other
   surface already has a slot (the Track Card subtitle) or is being rebuilt by uj.11
   anyway (the pickers).
6. **Quiet when absent.** Undescribed choices show no filler text. A repair affordance
   appears only where the choice can be fixed: the Track Card ghost and the Schema Card.
   Capture never nags.

## The contract

### Schema shape

```yaml
record:
  fields:
    status:
      required: true
      description:
        Climb Seed → Draft → Ready → Placed as it earns it; Later and Cut are parking.
      values:
        seed:
          label: 🌱 Seed
          description: A title and a real one-sentence claim; no prose yet.
        macros:
          label: 📜 Prompt language (macros)
          parent: what
          description:
            "Prompts as a language: macros, alternations, waits, and deterministic
            control flow."
```

- **Choice.** A choice may carry `description` in the uj.1 mapping form.
  - `RecordChoice` gains `description: Option<String>`.
  - The string form `key: label` stays legal and means "no description".
  - The canonical key order is `label`, `parent`, `description`.
  - Children never inherit a parent's description.
- **Field.** A field of any kind may carry an optional `description`, its "how to
  choose" rule.
  - Add `description` to `FIELD_KEYS`, and add `RecordField.description`.
  - It is never required and never warned missing.
  - v1 paints it above choice menus, in the Record Card's typed stages, and in the
    Schema Card.
- **Normalization on read.** Collapse whitespace runs to single spaces and trim, so
  folded scalars read as one line.
  - Blank or `null` counts as absent.
  - A non-string value, or a literal block with interior newlines, is invalid. Treat it
    as absent for JSON and the fingerprint, and warn.
  - Mirror the invalid-parent sentinel pattern, or derive these findings from the raw
    YAML; either way, never raise an `Error`.
- **Unknown keys stay refused.** Today's bob rejects `description:` with "has unknown
  key …; expected label and parent". So an old bob holds every described album, and that
  is why the backfill waits for every host. Update that message to "expected label,
  parent, and description".

### Findings (all `Warning`; modeled on `summary_findings`, with `key_path` and line)

| Code                                                               | Scope                                                                                    | Message (teaches the fix)                                                                                                                               |
| ------------------------------------------------------------------ | ---------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `album_choice_description_missing`                                 | one per Choices field with any undescribed choice; `key_path` `record.fields.<f>.values` | `field "status" has 3 choices without a description (draft, ready, cut); add one sentence each: what qualifies, and how it differs from its neighbours` |
| `album_choice_description_long`                                    | one per choice over 140 chars; `…values.<key>.description`                               | `keep the description of "seed" to one short sentence (at most 140 characters; aim for 100)`                                                            |
| `album_choice_description_invalid`                                 | non-string, or multiline                                                                 | `the description of "seed" must be one line of plain text`                                                                                              |
| `album_field_description_long` / `album_field_description_invalid` | the field rule, the same way                                                             | analogous                                                                                                                                               |

`bob albums check` still exits 0 when only warnings are present. These findings never
touch the index, the catalogs, the walks, or the tracks.

### Fingerprint, JSON, and capability

- **Fingerprint.** An undescribed choice keeps today's `[value, label]` or
  `[value, label, parent]` tuple. A described choice encodes as the 4-tuple
  `[value, label, parent|null, description]`. A field appends a tenth element only when
  it is described.
  - Pin a test that hard-codes today's fingerprint for an undescribed fixture album, so
    flat and undescribed albums never churn.
  - Description edits then ride the normal `expect` concurrency guard.
- **JSON (additive, `skip_serializing_if` None, no `!`).** Add `description` to
  `fields[].choices[]` and to `fields[]`, through the shared `RecordField::schema_json`.
  That covers album reports and `bob records show` alike.
- **Capability.** Add `album_choice_descriptions_v1` to the capabilities that
  `bob albums list|check|sync` already advertise. Clients gate _authoring_ on it, and
  always decode _reading_ tolerantly.

### Writing: `bob albums update` (`update_ops`, then the `!` flip in `schema_editor`)

- **The ops.**
  - `choice.add` and each `field.add` choice draft accept `description`: a string, or an
    explicit `null`.
  - `choice.set` accepts `set.description`: a string replaces it, and `null` removes the
    line.
  - `field.set` accepts `set.description` and `unset: ["description"]`.
  - **Omitting the key on an edit preserves the description; it never clears it.**
- **Authoring validation.** Trim. A blank result is `choice_description_blank`, and any
  newline is `choice_description_multiline`. Over 140 characters writes, but warns in
  the report.
- **The span writer** patches or inserts the `description:` line in place, preserving
  comments, order, quoting style, and every untouched byte (the uj.2 discipline). It
  quotes with `yaml_string_scalar`.
  - Adding a description to a `key: label` entry converts it to block mapping form.
  - Flow-style values follow the uj.2 precedent for adding `parent`.
- **Compaction.** An entry compacts back to `key: label` only when `label` is the sole
  remaining key. Today's parent-clear compaction must change, so that clearing a parent
  never discards a description (regression test first).
- **Inverses** restore descriptions exactly, so apply followed by its inverse returns
  the original bytes.
  - A removed undescribed choice restores through a `choice.add` with
    `"description": null`. This explicit null is a deliberate, visible opt-out, and Undo
    needs it once the `!` flip lands.
  - `field.remove` restores carry the choice and field descriptions.
- **The `!` flip (end of `schema_editor`).** `choice.add` and every `field.add` choice
  must carry the `description` key, either as a nonblank one-line string or as an
  explicit `null`.
  - A missing key refuses with `choice_description_required`:
    `choice.add needs "description": one sentence saying what makes a <noun> "<label>" and how it differs from its neighbours (or null to add it undescribed)`.
  - This is the one commit marked `!`.

### Capture and shell completion (`completion_payloads`)

- **`capture-complete` record-value rows** gain two keys:
  - `description` (string, omitted when absent);
  - `depth` (outline depth for nested Choices; omitted at depth 0, on flat fields, and
    on held outlines).
- **`RecordCompletionMeta`** gains `field_description`.
- **`detail` keeps its exact uj.7 breadcrumb meaning.** Matching stays on key and label;
  description search is a named non-goal for v1. Every value comes from the
  already-parsed schema, with no new reads per keystroke.
- **`capture-parse` is untouched.**
- **zsh** (`completion/providers.rs` `record_sets`): the description column becomes
  `label — description` when a description exists.

## The design, surface by surface

### Stored track pages, chapters, and editions (`stored_pages`)

A described track page opens like a dictionary entry:

```markdown
---
parent: "[[sase_blog_zettel]]"
type: "[[track]]"
album: "[[sase_blog_zettel]]"
track_field: status
track_value: seed
title: 🌱 Seed
summary: A title and a real one-sentence claim; no prose yet.
aliases:
  - SASE Blog Zettel · Status · 🌱 Seed
---

[[…/cut|‹ ✂️ Cut]] · [[sase_blog_zettel|↑ SASE Blog Zettel]] · [[…/draft|✍️ Draft ›]]

> [!track] 69 zettels _A title and a real one-sentence claim; no prose yet._
>
> Every zettel in [[sase_blog_zettel|SASE Blog Zettel]] whose Status is 🌱 Seed.
> Generated by `bob albums sync` — edit the zettels, not this page.
```

- **`summary:`** sits right after `title:` and is quoted by `yaml_string_scalar`. It is
  the property-card kit's existing subtitle channel: album notes already paint their
  `summary` in exactly that slot. It also gives Bases and Dataview the meaning, and
  serves as the Track Card's fallback.
- **The lede** is the callout's first paragraph. It is italic, made safe by
  `inert_text`, and separated from the unchanged membership sentence by a `>` blank
  line. The lede survives Source mode, GitHub, and PDF readers, where frontmatter is
  invisible.
- **Chapter pages** (uj.4's anatomy). Each described child section carries its own lede:
  a blank line, then `*<inert description>*` as its own paragraph directly under the
  section's `↓ <Field>` meta line. Bryan's blog chapter 🧱 What is SASE? then reads as a
  table of contents with one-line abstracts. The lede is derived from the album schema,
  never by opening the child page. Own records get no lede.
- **Empty tracks** keep the lede. The definition is exactly what helps fill an empty
  track.
- **PDF editions** (uj.6's renderer). Every choice-group heading whose choice is
  described gets the same italic lede paragraph beneath it, flat or nested. Undescribed
  groups render byte-identical.
- **Undescribed choices render byte-identical to today.** Goldens pin this for flat,
  nested, list, empty, and chapter pages, and for editions.

### Track Card (`track_card`): the definition under the headword

```text
 ▌🌱 │ TRACK · 📇 SASE Blog Zettel · Status
     │ 🌱 Seed
     │ A title and a real one-sentence claim; no prose yet.        ← subtitle
     │ 69 zettels · …                                              ← dek
```

- **The subtitle** is the kit's existing `bob-property-card-subtitle` slot, today passed
  `""`.
  - Its text comes local-first from the album note's cached schema: the same source, and
    the same moment, as the title label. The fallback is the page's own `summary:`.
  - The album report patches it only when the report is current.
  - It clamps to 2 lines with CSS line-clamp, and puts the full text in `title`.
  - Painting never spawns bob or writes the vault.
- **Missing description.** A quiet `＋ Add description` ghost fills the subtitle slot,
  muted and dotted-underlined like the kit's other ghosts. It opens the Schema Card at
  this choice with Description focused.
  - Render it only when the Schema Card exposes `albumSchemaOpenChoiceDescription`
    (added by `schema_editor`) and the report advertises `album_choice_descriptions_v1`.
    Otherwise leave the slot empty, as today.
- **The stored header.** The header-region recognizer (`249zf0`, and its Live Preview
  twin `249zf3`) accepts the optional lede paragraph inside `[!track]` and hides it with
  the rest of the header. `summary` joins `TRACK_CARD_MANAGED_KEYS`.
- **Chapter pages.** The section-lede paragraph under a `↓` meta line gets a
  `bob-track-section-lede` class, styled muted, at body size, with no box, in Reading
  and Live Preview. In the Records cabinet, each section row shows the child's
  description as a muted second line (1-line clamp, full text in the tooltip), so the
  cabinet reads as a table of contents with abstracts.
- **Render-time tooltips** use the form `🌱 Seed — <description> · 69 zettels`. An
  undescribed choice drops the middle part. They go on:
  - the Tracks-cabinet chips, on both the Track Card and the Album Card (`241tf`);
  - the rail's prev and next arms;
  - the Album Card's `[!records]` group headings (`241r`/`241s`).

### Record Card `=` picker (`record_picker`, after uj.11)

```text
  Status
  [ Filter choices                                  ]
  Climb Seed → Draft → Ready → Placed as it earns it; Later and Cut are parking.
  1  🌱 Seed                                                    69
     A title and a real one-sentence claim; no prose yet.
  2  ✍️ Draft                                                    0
     At least 150 unedited words in its Draft section; get it down before…
```

- **Grid rows.**
  - Row 1 is `kbd · label · count`. While filtering, uj.11's dimmed breadcrumb rides
    line 1.
  - Row 2 is the description, aligned under the label column. It is muted, at
    `--font-ui-smaller`, with a 2-line clamp.
  - uj.11's depth indentation applies to both lines.
- **Uniform geometry.** When any choice of the field is described, every row uses
  two-line geometry, so a mixed field never jumps. A field with no descriptions keeps
  today's compact rows.
- **The field rule** is one muted line (2-line clamp) between the filter and the list.
  The typed text, date, and link stages show the field rule the same way.
- **Unchanged behaviour.** The selection highlight covers both lines. Digit codes,
  filtering (key and label only), and accept are unchanged.
- **Accessibility.** Rows are `role="option"`; the label is the accessible name, and the
  description is attached with `aria-describedby`. No interactive descendants go inside
  options (the W3C APG listbox pattern).
- **Record sheet.** The choice chips (`242i`) get a description tooltip.

### Schema Card (`schema_editor`, after uj.11)

- **The Description input.** The choice edit and choice-add stages gain a Description
  input under Label and Emoji, beside uj.11's Parent picker. It is a two-row soft-line
  field (`241xd`), so Enter saves and newlines are impossible.
  - Placeholder: `What makes a <noun> <label>? One sentence.`, for example "What makes a
    zettel 🌱 Seed? One sentence."
  - A quiet counter (`86/100`) sits in `--text-faint`. It turns `--text-warning` past
    100, and past 140 it adds "Long — aim for one line".
- **Nearby context.** Under the input, the previous and next sibling (in outline or
  declared order) show faintly, one line each: `Nearby · ✍️ Draft — At least 150…`.
  Authors then write boundaries, not slogans.
- **Required on add** (when the capability is present). A save with a blank Description
  shows an inline error under the input: "Add one sentence: what makes a zettel this?"
  The error never appears on an untouched field.
  - Clearing an existing description through `choice.set {description: null}` is
    allowed. The warning will nag.
- **`field.add` (choices kind).** Each initial choice row gains its own Description
  input, under the same rules.
- **The field edit stage** gains the optional "How to choose" input, with the
  placeholder `How do you pick a <field label>? Optional, one sentence.`. It sends
  `field.set` set or unset.
- **Chips** stay compact for scanning. An undescribed chip wears a small hollow `○` in a
  muted amber. Every chip's tooltip is its description, or "No description yet".
- **The attention chip.** The Schema cabinet or card header carries `N undescribed`,
  using the missing-summary chip pattern. Clicking it opens the first undescribed
  choice's stage with Description focused.
  - Expose that flow as `albumSchemaOpenChoiceDescription(albumPath, field, value)` for
    the Track Card ghost.
- **Capability.** Without `album_choice_descriptions_v1` in the report, hide every
  description input, mark, and chip. An older bob would refuse the key.
- **Dismissal.** Esc, `q`, and Ctrl+`[` back out of every new stage.

### Bob Mac Capture Record Card (`mac_choice_list`): the one real redesign

Today the active Choices row paints a horizontal, one-line capsule strip
(`RecordCardView.valueScroller`). That strip never reads `detail`, has no room for a
description, and cannot show an outline. For **every Choices field** whose value menu is
open, replace it with a **choice well**: a vertical list directly beneath the active
row. Text, date, and link fields keep the strip.

```text
 ✓ Title      Breadth and Depth
 ● Section    mem▏
   ╭─────────────────────────────────────────────────────────────────────╮
   │ Pick the section whose argument the zettel makes, not every topic…   │  field rule
   │▍🧠 Memory                                     in 🧱 What is SASE?    │  label · crumb
   │   How agents remember: memory webs for glossary and decisions,…     │  description
   ╰─────────────────────────────────────────────────────────────────────╯
 ○ Status     🌱 Seed  ✍️ Draft  ✅ Ready  …
```

- **Placement.** The well spans the card's width, inset only by the state-symbol column
  (about 560 pt of text at the 620 pt minimum panel). The active row's value area shows
  the typed query or current value, as the `.display` mode does today.
- **Field rule.** When `field_description` is present, it is the well's first line, in
  `.caption` and `.secondary`, one line, with the full text in the help tooltip.
- **Row line 1.** The label in `.callout` (semibold when selected), indented by
  `depth × 14 pt`. The `detail` breadcrumb trails in `.caption` and `.tertiary`, and
  only while the query is non-empty, because indentation already shows ancestry
  unfiltered.
- **Row line 2.** The description in `.caption` and `.secondary`, with `lineLimit(2)`.
- **Geometry.** Rows are fixed two-line rows when any candidate is described, and
  compact one-line rows otherwise, so arrow movement never changes the height. Up to 5
  rows are visible, and the list scrolls the selection into view.
  - `RecordCardHeightPolicy` adds the well's height.
  - Under height pressure, the well keeps at least 3 rows before the field list shrinks
    below its minimum.
- **Selection** uses today's fill (primary at 0.10, or 0.18 with increased contrast),
  rounded 6 pt. Keyboard (↑↓, ↩, ⇥), the accept path, and the replacement text are
  unchanged. A click accepts.
- **VoiceOver** reads "label, breadcrumb, description", with the selected trait.
- **The generic fallback row** (`CompletionRowContent` `.recordValue`, shown when no
  Record Card is up). `detail` stays `secondaryText` (the 46-character path renderer is
  built for breadcrumbs). The description rides the existing wrapping `detailText` third
  line.
- **Uj.7 fix.** This makes uj.7's breadcrumb visible on the primary path for the first
  time.

## Rollout and live-vault barriers

1. **Code lands while no vault note carries `description:`.** Every bob-cli phase that
   touches projections proves it with a live-vault `bob albums sync -d` that reports
   zero changes.
2. **Clients ship tolerant of skew in both directions.** They decode with
   `decodeIfPresent` and tolerant normalizers, and gate authoring on the capability.
   Plugins deploy immediately through `bob plugins sync`; bob rides the daily train.
3. **Host gate (`backfill`).** Before any `description:` is written, every host must run
   a release that contains the `stored_pages` and `update_ops` commits: apollo, athena,
   and the Mac's capture `bob`, including scheduled jobs.
   - Check that `bob albums list -f json` advertises `album_choice_descriptions_v1`, and
     that `bob --version` is a release tag for which
     `git tag --contains <stored_pages sha>` holds.
   - Check that the deployed bob-ledger-tools carries `track_card`.
   - Otherwise two hosts would render track bytes differently and churn the vault, or an
     old bob would hold every described album.
4. **The baseline-proof window is satisfied by construction.** `backfill` depends on
   `stored_pages`, which waits for uj.4 and uj.6 to finish their zero-change proofs.
5. **The blog is written last.** It goes in its own guarded envelope with a fresh
   fingerprint, and aborts and retries on a stale `expect`.
   - If `bob-cli-uj.12` is open and its agent is running (`sase agent list`), wait for
     it with `/sase_monitor` before the blog envelope.
   - Never run a sync concurrently with the pilot's sync. The shared vault lock
     serializes them, so do not fight it.
6. **No safe downgrade.** Once a described vault is synced, downgrading any host to an
   old bob is not a safe rollback, because it holds every described album. Prefer
   forward fixes. Undo of the copy is the kept inverse envelopes.

## Budgets

| Measure                                                                 | Budget                                                   |
| ----------------------------------------------------------------------- | -------------------------------------------------------- |
| `capture-complete` record-value keystroke (`scripts/dev/bench_capture`) | no regression beyond bench noise; state before and after |
| `capture-complete` payload growth on the largest field                  | ≤ 2 KB                                                   |
| `bob albums sync -d` on the live vault before the backfill              | within noise of the pre-epic number                      |
| Track corpus growth from the backfill                                   | about +20 KB; report the real number                     |

## Phases

Every phase reads this whole plan first.

- **bob-cli phases.**
  - Finish with `just check`.
  - Before touching `docs/`, read the `docs.md` reference memory with
    `/sase_memory_read`. Read `cli_rules.md` before changing CLI help or options.
  - Commit subjects follow the train rules; only the flip in `schema_editor` carries
    `!`.
- **bob-plugins phases.**
  - Open the repo with `/sase_repo` and read its `AGENTS.md`.
  - Edit `src/` fragments, never the generated `main.js`. Keep each fragment at or under
    1000 lines, and split new fragments in `src/fragments.json`.
  - Bump the touched manifests, and regenerate the docs inventory (`npm run docs:gen`).
  - Finish with `npm run build`, `npm test`, `npm run docs:check` (with `BOB_CLI_DIR`
    set), and `bob plugins sync`.
- **bob-mac-capture.** Open it with `/sase_repo`. Gate with `Scripts/macos-ci-check`
  before landing, or watch the exact-SHA macOS run to green with `/sase_monitor` after
  pushing.
- **Gated phases.** Run the gate check from "Coordination" before editing anything.
- **The vault.** No phase before `backfill` writes `description:` into any vault note. A
  phase may install its build (`just install`) to run read-only dry runs against
  `~/bob`.

### Phase `contract` (bob-cli)

- **Coordination first.**
  - Add the dependency edges.
  - Post the hand-off agreement note on `bob-cli-uj` and its open phases (see
    "Coordination").
- **Parser** (`src/native/records/schema.rs`).
  - Choice `description` and field `description`, with normalization, invalid handling,
    and the updated unknown-key message.
  - Add `description` to `RecordChoice` and `RecordField`, and update every constructor:
    `walk.rs`, `grouping.rs`, `index.rs`, `create.rs`, `capture_parse.rs`,
    `records/{init,render,choice_outline}.rs`, `bank/subscriptions/registry.rs`, and the
    tests.
  - Grep for every raw-YAML reader of `values:` in `src/`. A reader that only extracts
    labels must keep working when a `description:` line is present.
- **Findings** (`src/native/albums/mod.rs`, beside `summary_findings` and
  `outline_invalid_findings`). Add the five codes, with `key_path` and physical lines
  from `key_line_map`, falling back to the field line for flow style.
- **Fingerprint, JSON, and capability.** Implement them as specified, and pin today's
  undescribed fingerprint with a hard-coded constant.
- **`bob albums create`.** Its post-create teaching example (`create_run.rs`) becomes
  block style with a described choice.
- **Tests.**
  - A parser matrix: scalar and mapping; with and without `parent`; Unicode; folded `>`;
    literal `|` multiline; blank; `null`; a number; a mapping; an unknown key.
  - The findings, with their lines.
  - Warnings never damage the index, and a described album syncs and captures normally.
  - Fingerprint stability (undescribed) and distinctness (described).
  - JSON from `bob albums list -f json` and `bob records show`.
- **Proof.** A live-vault `bob albums sync -d` with this build reports zero changes, and
  `bob albums check` shows only the new missing warnings.
- **Docs** (`docs/records.md`).
  - Under § Schema, add a "Choice descriptions" subsection: the shape, the field rule,
    the writing guide (from the Appendix preamble), the findings table, and the rollout
    rule (upgrade every host before writing one).
  - Update `docs/reference/json-outputs.md` for the new keys and the capability.

### Phase `update_ops` (bob-cli)

- **The ops.** Implement "Writing" without the `!` flip, across
  `albums/update/{protocol,ops,spans,plan,run}.rs`: the `description` fields on
  `ChoiceDraft`, `Op::ChoiceAdd`, `choice.set`, and `field.set`; validation; the span
  writer; compaction; and inverses that emit an explicit `null` for undescribed choices.
- **Tests.**
  - Each op on fields that mix string and mapping entries, in block and flow styles,
    with comments, keeps every untouched byte.
  - `choice.set` label, emoji, and parent keep the description.
  - Clearing a parent on a described choice keeps the mapping (regression first).
  - Setting and clearing a description with `null`.
  - Omitting the key preserves the description.
  - `field.set` set and unset.
  - Every refusal, with its message.
  - Undo round-trips: apply an envelope, then its inverse, and get the original bytes,
    including the remove-then-restore of described and undescribed choices.
  - A description edit invalidates a stale preview's `expect`.
  - A described album's update preview still lists the right consequences.
- **Docs.** Update `docs/records.md` "Updating an album schema" (the op fields,
  refusals, and the explicit-null rule) and the wire examples in the module doc comment
  of `albums/update/mod.rs`.

### Phase `completion_payloads` (bob-cli)

- **Bench first.** Before changing anything, run `scripts/dev/bench_capture` on the
  record-value lane and record the numbers.
- **Implementation.**
  - In `capture_complete/{records,model}.rs`, add `description` and `depth` to
    `RecordValueCandidate`, and `field_description` to `RecordCompletionMeta`.
  - `choice_suggestions` fills them from the parsed field. `depth` comes from
    `ChoiceOutline` nodes when the field has nesting.
  - The plain (flat or held) path fills `description` too.
  - In `completion/providers.rs` `record_sets`, the zsh description becomes
    `label — description`.
- **Tests.**
  - Replacement, offsets, matching, and ordering are unchanged.
  - The breadcrumb and description stay separate.
  - The keys are omitted when absent.
  - Golden JSON for a described nested field.
- **Bench after.** Run the bench again and record both numbers in the phase bead. The
  budget blocks landing.
- **Docs.** Update `docs/capture.md` (the record value completion section) for the new
  keys, and say that `detail` stays the breadcrumb.

### Phase `plugin_data` (bob-plugins)

- **Normalizers.** In `plugins/bob-ledger-tools/src/241l-plugin-album-data.js`:
  - `albumChoiceEntry` returns `{ label, parent, description }`, normalized the same way
    bob normalizes it: a non-string value becomes `null`.
  - `albumChoiceShape` and `albumFieldShape` accept an optional string `description`.
  - Add the helpers `albumChoiceDescription(albumFrontmatterOrReport, fieldKey, value)`
    and `albumFieldDescription(…)`. They read local-first from the album note's cached
    frontmatter and patch from a current report.
- **Report models.** `241u-plugin-album-header-model.js` `albumHeaderChoiceModel` and
  the field model carry `description`. The Record Card picker already consumes them.
- **Navigation hotkeys.** NH `551-plugin-album-schema-fallback.js` tolerates and carries
  the key.
- **Audit.** Grep both plugins for `.values` and choice readers, so that no surface
  renders `[object Object]` or drops the key. Leave `249ze`'s `trackCardChoiceEntry` to
  `track_card`, because uj.9 owns that file now.
- **Tests.** Mixed string and mapping entries, with and without descriptions; a
  non-string description; report fixtures from a master `bob albums list -f json` built
  with `contract`.

### Phase `stored_pages` (bob-cli; gated on bob-cli-uj.4 and bob-cli-uj.6)

- **Before any change.** Rebase onto uj.4's chapter anatomy and uj.6's edition nesting.
  Record a live `bob albums sync -d` timing.
- **Implementation.**
  - In `track_render.rs`, add the frontmatter `summary:`, the callout lede, and the
    chapter-section ledes, all exactly as in the design.
  - In `highlights_ref/note_snapshot/` (`album.rs`, `album_projection.rs`, `view.rs`,
    and the templates if needed), carry each group's description and render the edition
    lede.
- **Tests.**
  - Goldens: undescribed pages byte-identical (flat, list, nested, empty, chapter); a
    described flat page; a described empty page; a described chapter whose sections mix
    described and undescribed children; a list-field page; and an edition with group
    ledes.
  - Properties: `render(tidy(x)) == render(x)`; a description-only schema edit changes
    exactly that choice's page and its ancestor chapters; a second sync is a no-op;
    hostile text (`*`, `[[`, `#tag`, `|`, `<b>`) stays inert.
- **Proof.** A live-vault `bob albums sync -d` reports zero changes, and
  `bob ref create sase_blog_zettel -d` succeeds. Measure the projected corpus growth on
  a scratch copy of `~/bob` with the Appendix applied, and record it.
- **Docs.** Update `docs/records.md` § Album tracks (the `summary:` key, the lede, and
  chapter ledes) and the edition docs.

### Phase `mac_choice_list` (bob-mac-capture)

- **Decoding.** Decode `description` and `depth` on `CaptureCompletionCandidate`, and
  `field_description` on the record meta, with `decodeIfPresent`.
- **The view.** Implement the choice well in `RecordCardView.swift`, the height policy,
  and the fallback-row mapping in `CompletionRowContent`.
- **Fixtures.** Regenerate truthful Record Card fixtures with
  `Scripts/generate-record-fixtures.sh` against a bob built from master after
  `completion_payloads`. Extend its scratch inputs with:
  - a described flat field;
  - a described nested field with a depth-2 child;
  - a field with one undescribed choice.

  Keep an older-bob fixture with no description, depth, or field description. It must
  render compact one-line rows with no layout jump.

- **Tests.**
  - Height-policy unit tests.
  - Hosted keyboard tests (↑↓ across two-line rows, ↩, ⇥, a filtered breadcrumb).
  - Render fixtures at 620 pt and 760 pt in light, dark, and increased contrast.
  - Accessibility labels.
  - A `CompletionRowContent` unit test that keeps `detail` and `description` on separate
    lines.
- **Gate.** Run `Scripts/macos-ci-check`, or the exact-SHA CI watch through
  `/sase_monitor`.
- **Docs.** Update the Mac docs that describe the Record Card.

### Phase `track_card` (bob-plugins; gated on bob-cli-uj.9 and bob-cli-uj.10)

- **Implementation.** Implement "Track Card" on top of uj.9's crumbed card and uj.10's
  nested index:
  - `249ze`: `trackCardChoiceEntry` keeps `description`, and `summary` becomes a managed
    key.
  - `249zf1`: the subtitle and the ghost.
  - `249zf0` and `249zf3`: the lede in the header region, and the section-lede class.
  - `241te`: the second line on section rows.
  - `241tf`: chip tooltips.
  - The rail-arm tooltips.
  - `241r` and `241s`: the `[!records]` heading tooltips.
  - `styles.css`.
- **E2E.** Build bob-cli from master (it includes `stored_pages`) and point `BOB_BIN` at
  it. Extend `scripts/obsidian-track-ui-e2e.cjs` with a described fixture album:
  - a flat described track;
  - an undescribed track (expect the ghost only when the Schema Card exposes its API,
    and no ghost otherwise);
  - a nested chapter with described sections.

  Assert the subtitle text and its clamp, the hidden lede, the styled section ledes, the
  tooltips, and zero vault mutation. Take light and dark screenshots.

- **Docs.** Update `docs/track-card.md`, the cabinets reference, and `docs/albums.md`
  (the index tooltips).

### Phase `record_picker` (bob-plugins; gated on bob-cli-uj.11)

- **Implementation.** Implement the "Record Card `=` picker" on top of uj.11's tree
  picker:
  - `242n`: the model carries `description` and `fieldRule`.
  - `242o`: the two-line grid rows and the field-rule line.
  - `242q` and `242r`: the field rule in the typed stages.
  - `242i`: chip tooltips.
  - `styles.css`.
- **Tests.**
  - Uniform geometry for mixed fields.
  - Compact rows when nothing is described.
  - The filtered breadcrumb and description coexist.
  - Digit codes are unchanged.
  - `aria-describedby` wiring.
  - Hostile text stays text.
- **Docs.** Update `docs/record-card.md`.

### Phase `schema_editor` (bob-plugins, then bob-cli; gated on bob-cli-uj.11)

1. **Plugins.**
   - Implement the "Schema Card" design on top of uj.11's Parent picker, across `241w`,
     `241x`, `241y*`, `242c`, and `241xd` reuse.
   - Each op carries `description` only when the report advertises
     `album_choice_descriptions_v1`.
   - Expose `albumSchemaOpenChoiceDescription`.
   - Tests: required-on-add with the inline error (and never on an untouched field), the
     counter thresholds, the Nearby neighbours at outline edges, the attention-chip
     count and navigation, capability-off hiding, `field.add` rows, and
     Esc/`q`/Ctrl+`[`.
   - One e2e step adds a described choice in a temp vault and sees `description:` land
     through `bob albums update`.
   - Update `docs/` for the Schema Card.
   - Then run `bob plugins sync`.
2. **bob-cli (`!`).** Only after the plugin deploy, land the flip described in "Writing"
   with its refusal and teaching message.
   - Update `docs/records.md`.
   - Add a test that every inverse envelope still applies under the flip.
   - Use a subject such as
     `feat(albums)!: require a description on every new album choice`.

### Phase `backfill` (live vault)

1. **Host gate.** Read the `tailnet.md` reference memory with `/sase_memory_read`, then
   check barrier 3 on apollo, athena, and the Mac. If any host lags, do not touch the
   vault. Hand a polling wait for the next release train to `/sase_monitor`, and resume
   when every host passes.
2. **Baseline.** On `~/bob`, `bob albums sync -d` must report zero changes. Record the
   timing, and snapshot `bob albums list -f json`.
3. **Re-enumerate and join.** Join the live `(album, field, key)` set to the Appendix,
   using the `tv_watched` branch the reviewer selected.
   - A live key that the Appendix lacks stays undescribed; list it for Bryan, and never
     invent copy.
   - An Appendix key that is gone is skipped; never recreate a key.
   - A label that has drifted gets a note for Bryan, while the description still
     applies.
4. **Apply, one guarded envelope per album.**
   - Use a fresh `expect`, then `choice.set {description}` for each choice, plus
     `field.set {description}` for the four field rules.
   - Preview with `-d`, then apply. That makes one scoped commit per album.
   - Skip descriptions that are already correct, so a resumed run is idempotent.
   - Save every inverse envelope as an artifact with `/sase_artifact`.
   - The blog goes last, per barrier 5.
5. **Sync.** Review `bob albums sync -d`. Each track page should gain only `summary:`
   and its lede, and each chapter only its section ledes. Then run `bob albums sync`
   once.
   - Edited or protected tracks go through the existing restore flow, never a forced
     replacement.
   - A second sync must be a no-op.
6. **Verify.**
   - `bob albums check` shows zero description warnings.
   - Against the snapshot, keys, labels, parents, order, defaults, record values, and
     counts are unchanged.
   - `bob ref create sase_blog_zettel -d` succeeds.
   - Measure the corpus growth and the sync timing.
7. **Accept every surface.**
   - Track Card screenshots through the track e2e harness's read-only mode: `eat`
     `status/liked`, the blog's `status/seed`, and the blog's `section/what` chapter.
   - A real `bob capture-complete` sample for a `@sase_blog_zettel/` draft at
     `section::` shows descriptions and depth.
   - The pickers and the Mac pick the copy up as their phases land. Their acceptance
     lives in those phases.
8. **Memory.** Apply only the accepted memory decisions, through `/sase_memory_write`.
   - Read each strand fresh, since uj.12 may have edited `glossary:track-card`.
   - Regenerate the published glossary (`just docs-gen`, `just docs-check`).
   - For a decision that is off and not reviewed by a human, record a
     `PROPOSED FOLLOW-UP:` note on this bead instead.
9. **Hand-off.** Give Bryan:
   - the commits and the numbers;
   - any key that was left undescribed;
   - where to look: the Track Card, the `=` picker, the Schema Card, and the Mac Record
     Card.

   Tell him that `bob_better_type_descs.md#^report-field-value-descs` is ready for him
   to close. Do not close his in-progress task yourself.

## Appendix: the copy (approved with this plan)

**Writing guide** (it ships in `docs/records.md` and shapes the Schema Card
placeholder):

- Write one sentence from the chooser's point of view: what qualifies, plus the boundary
  with the nearest neighbour.
- Use the present tense, aim for 100 characters or fewer, and never exceed 140.
- Never restate the label or emoji.
- Lifecycle values state their entry condition; verdicts state the bar.
- Describe the category, not its outline position, so the copy survives reparenting.
- Plain text only.

**Grounding.**

- The base draft is cld's Appendix A. Its sources are Bryan's highlighted zettel-status
  guide, the Adventures album plan, `eat.md`'s body, and `docs/bank.md`, the last
  re-verified here for the subscription rows.
- It was re-verified against the live 82-choice schema (with `slop` dropped) and against
  the current zettel claims for `what`.
- Every line is under 100 characters.
- **Voice:** "we" is Bryan and Kelly, except in `adventures`, where it is Bryan and
  Abby. `podcasts` and the blog use "I".

**Field rules** (field `description`):

| Field                      | Rule                                                                             |
| -------------------------- | -------------------------------------------------------------------------------- |
| `adventures.status`        | One status covers progress and verdict; Tried is the honest default when unsure. |
| `eat.category`             | Pick what we go there for, not everything on the menu; a cuisine beats a format. |
| `sase_blog_zettel.status`  | Climb Seed → Draft → Ready → Placed as it earns it; Later and Cut are parking.   |
| `sase_blog_zettel.section` | Pick the section whose argument the zettel makes, not every topic it mentions.   |

**`adventures`**

| Field · key           | Description                                                                         |
| --------------------- | ----------------------------------------------------------------------------------- |
| status · `to_try`     | An idea we haven't tried with Abby yet.                                             |
| status · `loved`      | In the rotation; Abby asks for it by name.                                          |
| status · `liked`      | Good, and worth repeating now and then.                                             |
| status · `tried`      | Done, with no strong verdict remembered; the honest default for backfilled outings. |
| status · `later`      | Didn't land or she's too young for it; retry when Abby is older.                    |
| status · `not_for_us` | Researched or tried, and ruled out for good.                                        |
| category · `park`     | Public parks and playgrounds, where running around outside is the point.            |
| category · `play`     | Play spaces, arcades, rec fields, and scheduled classes or sports.                  |
| category · `animals`  | Zoos, farms, nature centers, and trails, where animals or nature are the draw.      |
| category · `books`    | Libraries, bookstores, and storytimes.                                              |
| category · `treats`   | An outing for a treat, like boba, ice cream, or a bakery stop.                      |
| category · `shops`    | Exploring a store for fun, like a toy aisle or a new shop; never an errand.         |
| category · `sights`   | Going to watch something: trains, murals, lights, and other sights.                 |
| category · `seasonal` | Dated or seasonal events, like holiday lights, train shows, or a festival.          |
| category · `home`     | An adventure we set up at home, like a movie night, fort, or bath-time lab.         |
| slot · `morning`      | Fits the short morning slot before the day gets going.                              |
| slot · `evening`      | Works in the 7 pm hour: open then, and fine in the dark.                            |
| slot · `daylight`     | Needs daytime hours or light, so weekends and longer days only.                     |
| setting · `indoor`    | Fully indoors; good for rain, cold, or dark evenings.                               |
| setting · `outdoor`   | Fully outdoors; needs decent weather and usually daylight.                          |
| setting · `mixed`     | Part inside, part outside; iffy weather still works.                                |

**`eat`**

| Field · key            | Description                                                                   |
| ---------------------- | ----------------------------------------------------------------------------- |
| status · `to_try`      | Somewhere we want to eat but haven't been yet.                                |
| status · `liked`       | We've eaten here and would happily go back.                                   |
| status · `not_liked`   | We've eaten here and wouldn't choose it again.                                |
| category · `coffee`    | Drinks and sweets: coffee shops, bakeries, ice cream, and dessert.            |
| category · `breakfast` | Morning meals: bagels, diners, delis, and brunch spots.                       |
| category · `salad`     | Healthy fast-casual: salads, grain or acai bowls, smoothies, and juice.       |
| category · `sandwich`  | Subs, hoagies, and cheesesteaks we go to for a lunch sandwich.                |
| category · `burger`    | Burgers, hot dogs, wings, and other American fast-casual.                     |
| category · `pizza`     | Pizzerias and Italian of any kind, from a slice to a sit-down dinner.         |
| category · `mexican`   | Tacos, burritos, and Mexican or Latin American cooking.                       |
| category · `asian`     | Any Asian cuisine, like sushi, Chinese, Thai, or Korean, whatever the format. |
| category · `dinner`    | Sit-down dinners with no cuisine bucket, plus bars and breweries.             |

**`movies`**

| Field · key          | Description                                                                  |
| -------------------- | ---------------------------------------------------------------------------- |
| status · `to_watch`  | On our list but not seen yet; a tip, trailer, or recommendation put it here. |
| status · `watched`   | We finished it; add a verdict and the date while it's fresh.                 |
| verdict · `loved`    | We'd happily rewatch it and recommend it without being asked.                |
| verdict · `liked`    | Glad we watched it, but we won't seek it out again.                          |
| verdict · `meh`      | Fine while it was on, forgotten by the next day.                             |
| verdict · `disliked` | Not worth the time; we'd warn a friend off it.                               |

**`podcasts`**

| Field · key             | Description                                             |
| ----------------------- | ------------------------------------------------------- |
| status · `to_try`       | Spotted or recommended; I haven't heard an episode yet. |
| status · `subscribed`   | In my feed; I listen to new episodes.                   |
| status · `unsubscribed` | Was in my feed, and I dropped it on purpose.            |

**`sase_blog_zettel`**

| Field · key                | Description                                                                           |
| -------------------------- | ------------------------------------------------------------------------------------- |
| status · `seed`            | A title and a real one-sentence claim; no prose yet.                                  |
| status · `draft`           | At least 150 unedited words in its Draft section; get it down before polishing.       |
| status · `ready`           | Revised, fact-checked against current SASE, and links resolved; usable, not promised. |
| status · `placed`          | Pasted into the article spine; from now on, edit the article, not this zettel.        |
| status · `later`           | Kept for a future post, not this one.                                                 |
| status · `cut`             | Dropped from this post, but kept on record.                                           |
| section · `intro`          | Why SASE exists: the software factory, the paper behind it, and what came before.     |
| section · `what`           | SASE as a whole: a meta-harness of many abstractions, and the bets behind its shape.  |
| section · `macros`         | Prompts as a language: macros, alternations, waits, and deterministic control flow.   |
| section · `the_agent_cli`  | Living with the agent CLIs SASE wraps: installs, usage limits, costs, and retries.    |
| section · `memory`         | How agents remember: memory webs for glossary and decisions, beyond AGENTS.md.        |
| section · `turn`           | SASE's units of agent work, from one provider turn up to swarms, forks, and hijacks.  |
| section · `gate`           | Human checkpoints that end a turn: gate anatomy, answer inputs, and plan gates.       |
| section · `plan`           | Durable agent output: plans, beads, artifact links, and audited reads.                |
| section · `project`        | The workbench around agents: workspaces, commit tags, tool runs, and the machine.     |
| section · `automation`     | How SASE is configured and extended: YAML layers, plugins, jobs, and mentors.         |
| section · `how_i_use_sase` | My own workflow, from research swarms to the kinds of tokens I spend.                 |
| section · `not_ready`      | Honest limits: complexity, slop, and what still keeps SASE from being ready.          |
| section · `future`         | What comes next: evals, goals, remote machines, and features worth deleting.          |
| section · `close`          | Where I land: software factories, tree shaking, and an open call to steal the ideas.  |

**`subscriptions`**

| Field · key             | Description                                                                        |
| ----------------------- | ---------------------------------------------------------------------------------- |
| status · `to_cancel`    | Decided to cancel but not done yet; Bob flags charges that keep coming.            |
| status · `to_decide`    | Still charging and not yet reviewed; decide whether it earns its keep.             |
| status · `active`       | Reviewed and worth it; we keep paying on purpose.                                  |
| status · `cancelled`    | Done with it; set the ended date so Bob flags any charge after it.                 |
| cadence · `monthly`     | Charged once each calendar month.                                                  |
| cadence · `four_weekly` | Charged every 28 days, so 13 times a year, not monthly.                            |
| cadence · `quarterly`   | Charged once every three months.                                                   |
| cadence · `yearly`      | Charged once a year; set renews so the charge isn't a surprise.                    |
| pricing · `fixed`       | Charged the same amount each time; Bob flags a new amount as a price change.       |
| pricing · `variable`    | Billed by usage; Bob averages the last three months and never flags price changes. |

**`tv`**

| Field · key          | Description                                                 |
| -------------------- | ----------------------------------------------------------- |
| status · `to_watch`  | On our list but not started yet.                            |
| status · `watching`  | See the `tv_watched` callouts below.                        |
| status · `watched`   | See the `tv_watched` callouts below.                        |
| status · `dropped`   | Started, then stopped on purpose; we don't plan to go back. |
| verdict · `loved`    | We'd rewatch it and push it on friends.                     |
| verdict · `liked`    | Glad we watched it, but we won't go back to it.             |
| verdict · `meh`      | Watchable but forgettable; it only filled time.             |
| verdict · `disliked` | Not worth the time; we'd warn a friend off it.              |

> [!decision] tv_watched = run
>
> - `watching`: Started and partway through the run we mean to finish.
> - `watched`: Finished the run we set out to watch, even if that was one season; add a
>   verdict.

> [!decision] tv_watched = series
>
> - `watching`: Started and not yet through every released season.
> - `watched`: Finished every season released so far; add a verdict.

**`word_of_the_day`**

| Field · key       | Description                                           |
| ----------------- | ----------------------------------------------------- |
| status · `to_use` | A candidate we haven't used as a word of the day yet. |
| status · `used`   | Already a word of the day; set the date we used it.   |

## Memory

All memory edits happen in `backfill`, through `/sase_memory_write`, and only as the
accepted decisions allow.

> [!decision] decision_record Add `decisions:album-choices-carry-descriptions`.
>
> - **Applies to:** bob-cli albums and capture completion, bob-plugins, Bob Mac Capture,
>   and the vault.
> - **Claim:**
>   - every album choice carries one plain-text description, as a sibling of `label` and
>     `parent`;
>   - a field may carry an optional how-to-choose rule;
>   - writers refuse undescribed new choices (explicit `null` is the Undo opt-out);
>   - readers only warn, and never damage the index;
>   - stored tracks project `summary:` and an italic lede;
>   - capture's `detail` stays the breadcrumb;
>   - descriptions never change behaviour.
> - **Rejected:** parse-time errors; definitions crammed into labels; overloading
>   `detail`; prose authored on track pages; a sibling `descriptions:` map; optional
>   with no nag; folding into `bob-cli-uj`.
> - **Costs:** an old bob holds described albums, so every host upgrades first; track
>   pages rewrite once.
> - **Reopens when:** description search is wanted, long-form definitions are wanted, or
>   strict mode is wanted.
> - **Evidence:** this plan, the research report, and the landing commits.

> [!decision] glossary_strands Two additive strand edits, neither correcting a false
> claim.
>
> - **`glossary:album-note`.** After "defines the record noun, label, date policy, and
>   ordered fields", add: each Choices value carries a one-sentence `description` (what
>   qualifies, and its boundary with its neighbours), required when bob writes a new
>   choice and warned when missing; and any field may add an optional how-to-choose
>   `description`.
> - **`glossary:track-card`.** Make the title sentence say the kicker leads "the
>   choice-label title, the choice's description as its subtitle, and a tally dek".
>   Mention the `＋ Add description` ghost on undescribed choices.

## Non-goals

- **Description search or matching** in pickers, capture, or zsh. It is a measured
  follow-up once the copy exists.
- **Long-form definitions, per-choice examples, or a separate tooltip field.**
- **Descriptions for open-vocabulary `suggest: true` text fields.**
- **A strict mode that turns missing descriptions into errors.**
- **Any behaviour change driven by descriptions**: no lifecycle enforcement, and no bank
  calculations.
- **Changing `bob-cli-uj`'s plan, reopening its phases, or widening them.**
