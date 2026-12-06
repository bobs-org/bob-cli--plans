---
tier: epic
title: "Described album fields: every field says what belongs in it"
goal: "Every new album field is born with a one-sentence description of what belongs in
  it and how to decide it; legacy gaps warn without ever holding an album; every surface
  that asks someone to fill or read a field shows that sentence; and all 44 live fields
  in the vault are described.

  "
phases:
  - id: contract
    title:
      "bob-cli: field.add carries a description, legacy gaps warn, menus and records
      show say it"
    depends_on: []
    size: medium
    description:
      "contract: let field.add carry a field description and emit it from field.remove
      inverses, warn album_field_description_missing, advertise
      album_field_descriptions_v1, add the description to capture's field-key menu, zsh,
      bob records show, and the create teaching example, and post the coordination notes
      on bob-cli-uk."
  - id: display
    title: "bob-plugins: field descriptions on every read surface"
    depends_on: []
    size: medium
    description:
      "display: paint the field description where Obsidian shows a field label: Record
      Card and record sheet labels, the = picker's described-by wiring, the Track Card
      field crumb, the Tracks cabinet, and the Album Card Schema cabinet's second lines."
  - id: schema_card
    title: Schema Card authoring, then bob requires a description on every new field
    depends_on:
      - contract
    size: medium
    description:
      "schema_card: add the required Description input to Add field, rename How to
      choose, mark and count undescribed fields, make the Track Card ghost actually open
      the Schema Card, deploy, then land the bob-cli ! flip refusing undescribed
      field.add."
  - id: mac
    title: "Bob Mac Capture: the field list and every active field show their rule"
    depends_on:
      - contract
    size: medium
    description:
      "mac: decode field-key descriptions, give the Record Card field list two-line
      rows, paint the field rule under every active non-choice field, extend fixtures
      and tests, and update the Mac docs."
  - id: backfill
    title: Describe the vault's 40 remaining fields and accept every surface
    depends_on:
      - contract
      - display
      - schema_card
    size: medium
    description:
      "backfill: after bob-cli-uk.10 closes, apply the approved field copy one guarded
      envelope per album, prove zero field warnings and zero stored-page churn, accept
      the surfaces, apply the accepted memory decisions, and hand off."
decisions:
  field_decision_record:
    ask:
      Record the rule as decisions:album-fields-carry-descriptions and mark the choice
      record superseded in part?
    memory:
      - decisions:album-fields-carry-descriptions
      - decisions:album-choices-carry-descriptions
    default: true
    corrects:
      An optional field description explains how to choose; it does not replace the
      choice descriptions.
    answer: true
  album_note_glossary:
    ask: Correct glossary:album-note so it says every new field needs a description?
    memory:
      - glossary:album-note
    default: true
    corrects:
      A choice may include a short plain-text description beside its label and parent;
      an optional field description says how to choose.
    answer: true
proposed_by: bbugyi200.apollo.ht
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-06 03:36:42
status: wip
---

- **PROMPT:**
  [prompts/202612/described_album_fields.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/described_album_fields.md)

# Described album fields: every field says what belongs in it

## Goal

Bryan wants field descriptions to be **required for new album fields**, the way
`bob-cli-uk` made choice descriptions required for new choices, and wants them painted
in every UX location where they belong. Claude leads the design: intuitive, reliable,
and beautiful.

Today a field description is optional and silent:

- `field.add` cannot even carry one. Its parser rejects a `description` key, so a field
  can only be described by a later `field.set`, and the Schema Card's Add field stage
  has no input for it.
- Nothing warns when a field is undescribed, and the Schema Card's `N undescribed`
  attention chip counts choices only.
- Only two surfaces paint the field description: the Record Card `=` picker stages and
  the Schema Card field edit stage ("How to choose"). Capture's field-key menu, zsh,
  `bob records show`, the Mac Record Card's non-choice fields, field labels on record
  notes, the Track Card's field crumb, and the Album Card's Schema cabinet never show
  it.

### Where `bob-cli-uk` stands on existing choices

Bryan asked whether `bob-cli-uk` describes every existing choice. **It does.** Its last
phase, `bob-cli-uk.10`, backfills all 82 live choices across 8 albums with reviewed
copy, and writes 4 field rules (`adventures.status`, `eat.category`,
`sase_blog_zettel.status`, `sase_blog_zettel.section`). It is in progress but **held**:
no release tag yet contains the stored-pages commit, athena's bob 0.6.0 lacks
`album_choice_descriptions_v1`, and the plugin deploy needs a clean sync. It resumes on
its own after the release train. New choices are already refused without a description
(`d6c9cb37`). So choices need nothing from this plan except a closing check.

**Fields do.** The vault has **44 fields**: 17 Choices fields and 27 text, date, url,
and number fields. `bob-cli-uk.10` describes 4. This plan describes the other **40**
(Appendix), after `bob-cli-uk.10` closes.

## What a field description is

> One sentence telling whoever files a record (Bryan, Kelly, or an agent) **what belongs
> in this field and how to decide it**.

`bob-cli-uk` called it a "how-to-choose rule", which only fits Choices fields. Requiring
it for every kind needs a meaning that fits every kind:

| Kind    | The sentence answers                                                    | Example (`eat`, `movies`, `subscriptions`)                                       |
| ------- | ----------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| choices | Which choice wins when two seem to fit? (Members carry their own test.) | Pick what we go there for, not everything on the menu; a cuisine beats a format. |
| text    | What to write, and the spelling that keeps suggestions grouped.         | The town it's in, reusing an earlier spelling so places group together.          |
| date    | Which day, and what happens on a repeat.                                | The most recent day we ate here; move it forward after each visit.               |
| number  | What it counts, and the unit.                                           | One posted charge, tax included, as the bank shows it for a single cycle.        |
| url     | Which page, and which pages not to use.                                 | The restaurant's own site or menu page, else a maps or search link.              |
| link    | Which note it points at.                                                | (no live link field yet)                                                         |

It is the same YAML key `bob-cli-uk` already parses (`record.fields.<key>.description`),
the same plain-text, one-line, at-most-140-characters rule, and the same JSON
(`fields[].description`). Nothing about storage changes; only the requirement, the
warning, and the surfaces do.

**UI name.** Everywhere a person types it, the input is called **Description**, the same
word the choice input uses. "How to choose" is retired. Read-only surfaces never label
it; the sentence speaks for itself in a quieter voice under or beside the field's label.

## Governing decisions

- `decisions:album-choices-carry-descriptions`. This plan extends its contract from
  choices to fields: born described (or explicit `null`), legacy gaps warn, never an
  error, descriptions never change behaviour. Its sentence "An optional field
  description explains how to choose" stops being true; the `field_decision_record`
  memory decision records the successor.
- `decisions:album-tracks-are-stored-projections`. Field descriptions are **never
  projected** into track pages, chapters, editions, or index callouts (verified: only
  choice descriptions reach `track_render.rs` and `note_snapshot/`). So describing a
  field churns zero stored bytes and needs no sync, and every phase proves it.
- `decisions:cabinets-absorb-catalogs-at-render-time`. Every Obsidian field-description
  surface paints at render time from the cached album schema; the stored callouts stay
  byte-for-byte bob's.
- `decisions:mac-capture-is-a-thin-client`. bob emits `description` on field-key
  candidates and the existing `field_description` on every value response; the Mac only
  paints them and never reads album schemas.
- `decisions:capture-keystrokes-have-latency-budgets`. `capture-parse` (the
  per-keystroke lane) stays untouched. `capture-complete` adds one optional string per
  field-key row from the already-parsed schema, with no new reads, and states its bench
  before and after.
- `decisions:bob-cli-releases-ride-a-daily-train`. No `Cargo.toml` version or
  `CHANGELOG.md` edits. JSON additions are additive and unmarked. Exactly one commit
  carries `!`: the `schema_card` phase's flip that refuses an undescribed `field.add`.
- `decisions:q-and-ctrl-bracket-mirror-esc`. The new Schema Card input backs out with
  Esc, `q` (outside text controls), and Ctrl+`[` like every other stage.
- `decisions:decision-rules-are-read-at-planning-time`. The roster was read; no other
  record governs field descriptions.

## Design principles

`bob-cli-uk`'s six principles hold unchanged (name then meaning; one plain sentence;
born described, then flagged, never invalid; metadata, not behaviour; redesign only
where there is no room; quiet when absent). Three more make them concrete for fields:

1. **Say it where the decision happens.** The sentence must be on screen at the two
   moments someone decides something about a field: when **picking which field** to fill
   (capture's field-key menu, zsh, the Mac field list) and when **filling it** (the `=`
   picker stage, the Mac active row). Everywhere else a field label merely appears, the
   sentence waits one hover away (a tooltip), never adding height.
2. **Field rule above, member meaning below.** On a Choices field, the field's sentence
   sits once above the list and each choice's sentence sits under its own label. The two
   never merge or repeat.
3. **One mark, one chip, one path to fix.** An undescribed field wears the same hollow
   `○` as an undescribed choice, counts in the same `N undescribed` chip, and the chip
   walks fields and choices in schema order. Repair lives only in the Schema Card.
   Capture and read surfaces never nag.

## The contract (`contract`, then the flip in `schema_card`)

### `field.add` carries `description`

```json
{
  "op": "field.add",
  "label": "Visited",
  "kind": "date",
  "description": "The most recent day we ate here; move it forward after each visit."
}
```

- **Accepted values.** A nonblank one-line string, or an explicit `null` (an undescribed
  field: the Undo opt-out). Validation is exactly `field.set`'s:
  `validate_description_text` with subject `"field"`, which trims, refuses blank
  (`choice_description_blank`) and newlines (`choice_description_multiline`), and
  normalizes whitespace; over 140 characters writes and warns. Keep those existing
  codes; do not rename them.
- **Stored position.** The new field mapping writes `description:` directly after
  `label:`, quoted with `yaml_string_scalar`, the same canonical order the docs and
  Appendix show (`label`, `description`, then the rest).
- **Inverses.** `field.remove`'s inverse `field.add` carries the removed field's
  description itself (or an explicit `null` when it had none). The trailing `field.set`
  stops carrying `description`; it still restores `required`, `default`, bounds, and the
  absent label. Apply followed by its inverse keeps today's round-trip guarantees; add
  described and undescribed remove-then-Undo tests.
- **In `contract`, omitting the key still means undescribed.** The requirement lands
  only with the flip.

### The `!` flip (end of `schema_card`, after the plugin deploy)

`field.add` without the `description` key refuses with `field_description_required`,
including restorations (every inverse bob emits already carries the key):

```text
field.add needs "description": one sentence saying what belongs in a restaurant's "Visited" and how to decide it (or null to add it undescribed)
hint: pass "description": "..." or "description": null on the new field
```

`<noun>` comes from `record_noun_for_message` (falling back to "record"), and the
error's `field` is the field label. The choices of a choices-kind `field.add` keep their
own `choice_description_required` rule; a field and its choices are checked field first.
Subject: `feat(albums)!: require a description on every new album field`.

### The warning

| Code                              | Scope                                                                          | Message (teaches the fix)                                                                                                      |
| --------------------------------- | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------ |
| `album_field_description_missing` | one per album with any undescribed field; `key_path` `record.fields`, its line | `3 fields have no description (location, visited, url); add one sentence each: what belongs in the field and how to decide it` |

- `Warning` severity, modeled on `album_choice_description_missing` and emitted from
  `description_findings` in `src/native/albums/mod.rs`. Fields whose description is
  present but invalid are not "missing"; they keep `album_field_description_invalid`.
- `bob albums check` still exits 0 on warnings only. The finding never touches the
  index, catalogs, walks, tracks, or capture.

### Capability

Add `album_field_descriptions_v1` beside `album_choice_descriptions_v1` wherever bob
advertises it (`src/native/albums/report.rs` and `src/native/albums/sync.rs`). It means
"`field.add` accepts `description`, and undescribed fields warn". The Schema Card gates
its Add field Description input on it; an older bob refuses the key.

### Capture, zsh, and `bob records show`

- **`capture-complete` field-key rows.** `RecordFieldCandidate` gains `description`
  (string, omitted when absent), filled from the parsed field. This is the menu shown
  while typing a field key after `@album/`. The existing `record_value` meta
  `field_description` is already emitted for every kind; fix its doc comment ("field
  description", not "how-to-choose rule"). `capture-parse` is untouched.
- **zsh** (`completion/providers.rs` `record_sets`). A field key line becomes
  `Location · text — The town it's in, reusing…` when described; undescribed lines are
  unchanged.
- **`bob records show <type>` (human).** This is the schema view agents read before
  filing a record, and today it prints neither field nor choice descriptions. A
  described field prints its sentence on the line under its header, dimmed, at the
  choice indent. A field with any described choice lists its choices one per line,
  indented two more spaces per outline depth, as `key · label — description` with the
  description dimmed; an undescribed choice in such a list prints `key · label`. Fields
  with no descriptions anywhere print **byte-identical** to today (pin it). JSON is
  unchanged; it already carries both.

  ```text
  Fields
    ◉ Status (choices, required)
      Whether we've eaten here yet and, once we have, whether we'd go back.
        to_try · 🔖 To try — Somewhere we want to eat but haven't been yet.
        liked · 💚 Liked — We've eaten here and would happily go back.
        not_liked · 🚫 Not liked — We've eaten here and wouldn't choose it again.
    ◇ Location (text, required)
      The town it's in, reusing an earlier spelling so places group together.
  ```

  (Glyphs are whatever `field_label` prints today; the mock shows layout only.)

- **`bob albums create`.** The post-create teaching example (`create_run.rs`) gains a
  field description under `status:`, above `values:`.

## The design, surface by surface

### Capture field-key menu and zsh: choose the field by its meaning

The field-key menu is where an agent or person decides _which_ field a fact belongs in.
With descriptions it reads like a form's help column:

```text
  status::     Status                                              required
               Whether we've eaten here yet and, once we have, whether we'd go…
  location::   Location                                            required
               The town it's in, reusing an earlier spelling so places group…
  visited::    Visited
               The most recent day we ate here; move it forward after each visit.
```

### Record Card `=` picker (Obsidian): already right, finish the wiring

The rule line already paints between the filter and the list on Choices stages, and as
the first line of every typed stage (text, suggest, list, date, number, url, link, and
prose). `display` adds what is missing:

- The rule `<p>` gets a stable id, and the stage's input or listbox references it with
  `aria-describedby`, so a screen reader hears the rule when focus lands.
- `docs/record-card.md` says "every kind", not "text, date, and link".

### Record Card rows and the record sheet (Obsidian): the label explains itself

On a record note, every field label in the Record Card (`242o` rows) and in the record
sheet (`242j` `dt` labels) carries the field description as its tooltip (`title`) and as
`aria-description`. Ghost chips read `Add Visited — The most recent day we ate here…`,
and the missing-required pill reads `Location is required — The town it's in…`. No
height changes and nothing new paints until hover.

### Track Card and the Tracks cabinet: the crumb says what the field sorts by

The kicker's field crumb (`TRACK · 📇 SASE Blog Zettel · Status`) gets the kit's
text-part tooltip:
`Status — Climb Seed → Draft → Ready → Placed as it earns it; Later and Cut are parking.`
The Tracks cabinet's field row label (`241tf`) gets the same tooltip. The choice
subtitle stays the choice's own description (`bob-cli-uk.7`), so the card says the
field's rule on hover and the choice's meaning in print.

### Album Card Schema cabinet: the album reads like a data dictionary

The in-note Schema cabinet (`241x`) is the one read surface where a field's sentence
belongs in print: it is the album's spec. Each described field row gains a muted second
line (body-small, `--text-muted`, one-line clamp, full text in `title`). Undescribed
fields show nothing extra. Choice chips' tooltips grow from `Open 🌱 Seed track` to
`Open 🌱 Seed track — A title and a real one-sentence claim; no prose yet.` when the
choice is described.

```text
  Status · choices · required
  Whether we've eaten here yet and, once we have, whether we'd go back.
  🔖 To try   💚 Liked   🚫 Not liked
  Location · text · required · suggest
  The town it's in, reusing an earlier spelling so places group together.
  Visited · date
  The most recent day we ate here; move it forward after each visit.
```

### Schema Card (Obsidian): born described

**Add field stage.** A **Description** input sits under Label and Kind, above any
initial choice rows. It reuses the choice Description control (`241xd` two-row soft-line
field, so Enter saves and newlines are impossible) and its quiet counter (`66/100`,
`--text-faint`; `--text-warning` past 100; past 140 it adds "Long — aim for one line").
Its placeholder follows the kind and updates when Kind changes; `<noun>` is the record
noun and `<label>` the typed label (or "this field" while blank):

| Kind    | Placeholder                                                |
| ------- | ---------------------------------------------------------- |
| choices | `How do you pick a <noun>'s <label>? One sentence.`        |
| text    | `What goes in a <noun>'s <label>? One sentence.`           |
| date    | `Which day does <label> record? One sentence.`             |
| number  | `What does <label> count, and in what unit? One sentence.` |
| url     | `Which page should <label> open? One sentence.`            |
| link    | `Which note should <label> link to? One sentence.`         |

```text
  ADD FIELD
  Label        Visited
  Kind         date ▾
  Description  ┌──────────────────────────────────────────────────────────┐
               │ The most recent day we ate here; move it forward after…  │
               └──────────────────────────────────────────────────────────┘
                                                                     66/100
```

- **Required** when the report advertises `album_field_descriptions_v1`. A save with a
  blank Description keeps the stage open and shows "Add one sentence: what belongs in
  <label>?" under the input. The `field.add` op carries the trimmed text as top-level
  `description`. Without the capability, the input is hidden and the op is unchanged.
- **Errors appear only after a save attempt or after the input is focused and left
  blank, never while typing elsewhere.** Today the live preview's op builder marks a
  blank required description "touched", so the choice error flashes as soon as the label
  is typed. Fix that for the new field input, `choice-add`, and the `field-add` choice
  rows alike: preview builds never mark touched.

**Field edit stage.** "How to choose" becomes **Description** (aria "Field
description"), with the same kind-aware placeholder, no "Optional". Clearing an existing
description still sends `field.set` `unset: ["description"]`; bob warns.

**Field rows.** An undescribed field row wears the same small hollow `○` in muted amber
that undescribed choice chips wear. Every field label's tooltip and `aria-description`
is its description, or "No description yet".

**The attention chip** counts fields and choices together: `5 undescribed`, with aria "2
fields and 3 choices without a description". Clicking it walks schema order, each field
before its own choices: a field opens its edit stage with Description focused; a choice
opens its stage as today.

**Entry points that actually open.** `albumSchemaOpenChoiceDescription` today only
stores a pending request and returns `{ok: true, pending: true}`, so the Track Card's
`＋ Add description` ghost does nothing visible until the Schema Card is next opened
(its unit test injects a host method and hides this). Make it, and a new
`albumSchemaOpenFieldDescription(albumPath, field)`, store the request **and** open the
album's Schema Card through the plugin's existing open path that consumes it. Expose
both as plugin-instance methods so `this.albumSchemaOpen…` resolves. Test through the
real open path.

### Bob Mac Capture Record Card: the field list and every active field

**The field list** (`RecordCardFieldCandidateRow`, shown while typing a field key). Row
line 1 stays label plus the monospace replacement. Line 2 is the description in
`.caption` and `.secondary`, aligned under the label, `lineLimit(2)`, with `.help` for
the full text. Rows use fixed two-line geometry when any candidate is described and
today's compact rows otherwise, so arrowing never changes the height. VoiceOver reads
"label, description".

**The active non-choice field.** Choices fields keep the rule as the choice well's first
line (`bob-cli-uk.6`). Text, date, link, url, and number fields gain a **rule line**
directly beneath the active row, inset like the well, in `.caption` and `.secondary`,
`lineLimit(2)`, `.help` with the full text, VoiceOver "Field rule. <rule>". Its text is
`field_description` from the current `record_value` response for the active field, and
it shows even when that response has zero candidates (a filtered suggestion list must
not drop the rule). The row's existing value strip is unchanged.

```text
 ✓ Status     💚 Liked
 ● Location   Cranf▏        Cranford   Clark   Westfield
   The town it's in, reusing an earlier spelling so places group together.
 ○ Visited
```

- `RecordCardHeightPolicy` adds the rule line's height when the active non-choice field
  has a rule. Keep the auxiliary panel height in `CapturePanelView.swift` in sync; the
  two computations must agree.
- The generic fallback row (`CompletionRowContent` `.recordField`) shows the field-key
  description as its `detailText`.
- bob sends url, number, and non-suggest text fields one empty-insert row
  (`display: ""`). Verify how the strip paints it; if it renders an empty capsule, paint
  no capsule for it and leave its keyboard behaviour unchanged.

## Coordination with `bob-cli-uk`

Sequencing, not merging. This epic never edits `bob-cli-uk`'s plan, reopens its phases,
or widens them.

- The `contract` worker adds one cross-epic edge,
  `sase bead dep add <backfill phase bead> bob-cli-uk.10`, finding the phase bead id
  with `sase bead read` on this epic.
- The `backfill` worker still checks the gate itself first
  (`sase bead read bob-cli-uk.10 -r "<why>" -f json -N`). If it is not closed, hand a
  polling wait to `/sase_monitor` that selects the id from
  `sase bead list -s all -n 0 -f json` (never `bead read` in a loop). If `bob-cli-uk.10`
  is canceled, ask Bryan with `/sase_questions`.
- The `contract` worker posts one `sase bead note` on `bob-cli-uk` and on
  `bob-cli-uk.10`:
  1. bob now also warns `album_field_description_missing` on every album until this
     epic's `backfill`. `bob-cli-uk.10`'s "zero description warnings" check covers the
     `album_choice_description_*` codes and its own four field rules; the new field
     warning is not a regression for it.
  2. `field.add` now accepts `description`, and a later `!` commit will require it.
     `bob-cli-uk.10` only uses `choice.set` and `field.set`, so nothing changes for it.
  3. Field descriptions never reach stored pages, so this epic's writes need no sync and
     cannot disturb `bob-cli-uk.10`'s zero-change proofs.
- **`bob-cli-un`** (the schema-writer e2e counts warnings as failures) will trip on the
  new warning too. If it is still open when `schema_card` starts, that phase lands its
  documented fix first (assert no `severity: "error"` issues; keep the corrupt-source
  branch asserting issues surface) and records the commit as a note on `bob-cli-un`.

## Rollout

1. **Code lands while descriptions are optional.** `contract` is additive; the deployed
   Schema Card keeps working against both old and new bob.
2. **Clients gate authoring on `album_field_descriptions_v1` and read tolerantly.**
   Plugins deploy at once through `bob plugins sync`; bob rides the daily train.
3. **The flip lands after the plugin deploy.** The new Schema Card sends `description`
   on every `field.add` before bob starts requiring it.
4. **No new host gate for the copy.** Every bob that parses choice descriptions also
   parses field descriptions (both arrived in `3f839e72`), and `bob-cli-uk.10`'s gate
   already proves every host runs one. The `backfill` worker reconfirms it.
5. **Zero stored churn.** Describing a field changes the album fingerprint (a described
   field appends its tenth tuple element, so `expect` guards stay honest) and nothing
   else: no track page, chapter, edition, or index callout.

## Budgets

| Measure                                                                     | Budget                                                   |
| --------------------------------------------------------------------------- | -------------------------------------------------------- |
| `capture-complete` field-key keystroke (`scripts/dev/bench_capture`)        | no regression beyond bench noise; state before and after |
| `capture-complete` field-key payload growth on the largest album (9 fields) | ≤ 2 KB                                                   |
| `bob albums sync -d` after the backfill                                     | zero changes                                             |
| `bob records show` output for an album with no descriptions                 | byte-identical                                           |

## Phases

Every phase reads this whole plan first.

- **bob-cli phases.** Finish with `just check`; known environmental failures (pandoc
  `commonmark_x+alerts`, tracked as `bob-cli-ul`) are reported, not fixed. Before
  touching `docs/`, read the `docs.md` reference memory with `/sase_memory_read`; read
  `cli_rules.md` before changing CLI help or output. Only the flip carries `!`.
- **bob-plugins phases.** Open the repo with `/sase_repo` and read its `AGENTS.md`. Edit
  `src/` fragments, never `main.js`; keep every fragment at or under 1000 lines,
  splitting first where a fragment is near the cap (`242i` 993, `241yc` 989, `249ze`
  971, `241y-plugin-album-schema-card.js` 936) and registering splits in
  `src/fragments.json`. Bump the touched plugin manifests' patch versions, add new test
  files to `test:unit`, run `npm run docs:gen`, and finish with `npm run build`,
  `npm test`, `npm run docs:check` (with `BOB_CLI_DIR` set), and `bob plugins sync`
  (never `-F`; follow `docs/develop/deployment.md` on a refusal). `display` and
  `schema_card` may run concurrently in this repo: rebase before landing, and resolve a
  manifest version conflict by taking the higher version plus one patch.
- **bob-mac-capture.** Open it with `/sase_repo` and read its `AGENTS.md`. Never land
  uncompiled Swift. Gate with `Scripts/macos-ci-check` before landing, then watch the
  exact-SHA macOS run to green with `/sase_monitor`.
- **The vault.** No phase before `backfill` writes a field `description:` into any vault
  note. A phase may build bob from master for read-only dry runs against `~/bob`.

### Phase `contract` (bob-cli)

- **Coordination first.** Add the `backfill` → `bob-cli-uk.10` edge and post the notes
  (see "Coordination with `bob-cli-uk`").
- **Protocol and ops** (`src/native/albums/update/{protocol,ops}.rs`, and `spans.rs`
  only if field insertion needs it). `parse_field_add` accepts `description`
  (`optional_description`, preserving omitted versus explicit `null` as `ChoiceAdd`
  does); `Op::FieldAdd` gains `description: Option<Option<String>>`; `apply_field_add`
  validates and writes it after `label`; `apply_field_remove`'s inverse carries it.
  Update every `Op::FieldAdd` literal (ops, run, spans, tests).
- **Finding** (`src/native/albums/mod.rs`). Add `album_field_description_missing` as
  specified, with its line.
- **Capability.** Advertise `album_field_descriptions_v1` from `report.rs` and
  `sync.rs`; update the capability expectation tests.
- **Capture** (`src/native/capture_complete/{model,records}.rs`). Run
  `scripts/dev/bench_capture` on the field-key lane before changing anything; add
  `RecordFieldCandidate.description`; fix the `field_description` doc comment; bench
  again. Record both numbers in a note on this phase's bead; the budget blocks landing.
- **zsh** (`src/native/completion/providers.rs`), **`bob records show`**
  (`src/native/records/cli.rs` `print_show`), and **`bob albums create`**
  (`create_run.rs`), as specified.
- **Tests.**
  - `field.add` with a description, with explicit `null`, and omitted (still allowed
    here); blank and multiline refusals; the stored position after `label`.
  - Remove-then-Undo round trips for a described and an undescribed field.
  - The finding: one per album, its message lists keys in schema order, its line; absent
    when every field is described; invalid descriptions are not "missing".
  - Golden `capture-complete` JSON for a field-key menu with mixed described and
    undescribed fields (the key is omitted when absent); replacement, ordering, and
    matching unchanged.
  - zsh lines with and without a description.
  - `bob records show` human output: described field and choices, nested choices, and a
    pinned byte-identical undescribed album.
  - Track rendering is unchanged by a field description (render a fixture album before
    and after describing a field; bytes equal).
- **Proof.** With this build, a live-vault `bob albums sync -d` reports zero changes,
  and `bob albums check` adds only `album_field_description_missing` warnings.
- **Docs.**
  - `docs/records.md`: in § Schema, the `description` row says every field carries one
    (required when bob adds a field, warned when missing). Rename "Choice descriptions"
    to "Field and choice descriptions" and add the field meaning, the per-kind writing
    guide from the Appendix, and the new finding row. In "Updating an album schema",
    document `field.add`'s `description` (optional until the flip).
  - `docs/reference/json-outputs.md`: the capability and `RecordFieldCandidate`
    `description`.
  - `docs/capture.md`: the field-key menu's `description`, and that `field_description`
    covers every field kind.

### Phase `display` (bob-plugins)

- **Source of truth.** Read field descriptions local-first with the existing helpers
  (`albumFieldDescription` in `241l`, `recordCardFieldRule` in `242n`); never spawn bob
  and never write the vault while painting.
- **Implementation.** As designed in "Record Card `=` picker", "Record Card rows and the
  record sheet", "Track Card and the Tracks cabinet", and "Album Card Schema cabinet":
  - `242o`/`242q`: rule id plus `aria-describedby`; row label `title` and
    `aria-description`.
  - `242i`/`242j`: carry `description` into row and ghost models (split `242i` first),
    then the `dt`, ghost, and missing-pill tooltips.
  - `249ze`: the kicker field crumb's tooltip (split first if the change crosses the
    cap); `241tf`: the field row tooltip.
  - `241x`: the Schema cabinet's field second line and described choice-chip tooltips.
  - `styles.css`: the second-line style (muted, one-line clamp) in light and dark.
- **Tests.** Unit tests for every tooltip and `aria-description` (described,
  undescribed, and hostile text staying text), the `aria-describedby` id wiring on
  choices and typed stages, and the Schema cabinet second line (present, absent, and
  clamped). Extend `scripts/obsidian-track-ui-e2e.cjs`'s described fixture album with a
  described field and assert the crumb tooltip and zero vault mutation; take light and
  dark screenshots of the Album Card Schema cabinet.
- **Docs.** `docs/record-card.md` (every kind; label tooltips), `docs/track-card.md`
  (crumb tooltip), `docs/albums.md` and `docs/cabinets.md` (Schema cabinet second line,
  chip tooltips).

### Phase `schema_card` (bob-plugins, then bob-cli `!`)

1. **Plugins.**
   - If `bob-cli-un` is still open, land its fix first (see "Coordination").
   - Implement "Schema Card: born described" across `242c`, `241yi`, `241y*`, and
     `241yc` (split `241yc` first): the Add field Description input with kind-aware
     placeholders, the counter, required-on-add gated on `album_field_descriptions_v1`,
     the top-level `description` on `field.add`, the renamed edit-stage input, field `○`
     marks and tooltips, the combined attention chip and its schema-order walk, the
     no-early-error fix for fields and choices, and the two entry points that open.
   - Tests: required-on-add (error after a save attempt or a blank blur, never while
     typing the label, for the field input, `choice-add`, and `field-add` choice rows);
     the placeholder for each kind and its live update on Kind change; capability-off
     hiding (no input, op unchanged); the op payload; the edit-stage set and unset;
     counter thresholds; marks and tooltips; chip counts, aria text, and walk order
     (field before its choices); both entry points opening the card through the real
     open path; Esc, `q`, and Ctrl+`[`.
   - e2e: `scripts/obsidian-album-schema-writer-e2e.cjs` adds a described text field
     through the Schema Card in a temp vault and sees `description:` land under the new
     field through `bob albums update`, using a bob built from master after `contract`.
   - Docs: `docs/albums.md` Schema Card section (Description on Add field, required,
     placeholders, marks, chip, entry points).
   - Deploy with `bob plugins sync`.
2. **bob-cli (`!`).** Only after the deploy, land the flip with its refusal and teaching
   message. Tests: the refusal and message (noun fallback included), explicit `null`
   still adds, every inverse envelope bob emits still applies under the flip, and the
   CLI envelopes in `tests/cli/albums_update.rs` and `tests/cli/records.rs` carry
   descriptions. Update `docs/records.md` (the `field.add` row and the refusal) and the
   wire examples in `src/native/albums/update/mod.rs`. Subject:
   `feat(albums)!: require a description on every new album field`.

### Phase `mac` (bob-mac-capture)

- **Decoding.** `description` on field-key candidates, decoded tolerantly (a wrong-typed
  value becomes `nil` and never fails the candidate's decode).
- **The view.** The two-line field list, the active non-choice rule line, the height
  policy in both places, the fallback-row mapping, and the empty-insert row check, all
  as designed.
- **Fixtures.** Extend `Scripts/generate-record-fixtures.sh`'s scratch albums so every
  field is described except one deliberately undescribed text field; add a number field;
  and generate value fixtures for a url field, a number field, a non-suggest text field,
  and a suggest text field whose query matches nothing, plus a field-key list with
  descriptions. Regenerate against a bob built from master after `contract`. Keep the
  older-bob fixtures, which must render compact rows and no rule line.
- **Tests.** Decode tolerance; height policy with the rule line on and off and the
  three-row minimum intact; hosted keyboard tests (↑↓ across two-line field rows, ⇥,
  ↩); render fixtures at 620 pt and 760 pt in light, dark, and increased contrast; the
  VoiceOver labels "label, description" and "Field rule. <rule>"; the zero-candidate
  case keeping its rule.
- **Docs.** `docs/capture-previews.md` (the Record Card: choice well, the rule line on
  every kind, field-list descriptions) and `docs/protocol.md` (record_value
  `description`, `depth`, and `field_description`; record_field `description`).
- **Gate.** `Scripts/macos-ci-check`, then the exact-SHA watch through `/sase_monitor`.

### Phase `backfill` (live vault)

1. **Gate.** Check `bob-cli-uk.10` as in "Coordination"; wait if it is open. Then read
   the `tailnet.md` reference memory with `/sase_memory_read` and confirm apollo,
   athena, and the Mac's capture `bob` each advertise `album_choice_descriptions_v1` in
   `bob albums list -f json` (any such bob parses field descriptions). If a host lags,
   do not touch the vault; poll with `/sase_monitor` and resume when all pass.
2. **Baseline.** `bob albums sync -d` reports zero changes; snapshot
   `bob albums list -f json`.
3. **Re-enumerate and join.** Join the live `(album, field)` set to the Appendix.
   - A field that is already described is skipped, whatever its text (a resumed run is
     idempotent; `bob-cli-uk.10`'s four stay as written). List any description that
     differs from this Appendix for Bryan.
   - A live field the Appendix lacks stays undescribed; list it for Bryan and never
     invent copy. An Appendix field that is gone is skipped.
   - A label that drifted gets a note for Bryan; the description still applies.
4. **Apply, one guarded envelope per album.** A fresh `expect`, then one
   `field.set {set: {description}}` per field. Preview with `-d`, then apply: one scoped
   commit per album. Save every inverse envelope as an artifact with `/sase_artifact`.
5. **Verify** with a bob built from master (it contains `contract`):
   - `bob albums check` shows zero `album_field_description_missing` warnings, and
     `album_choice_description_missing` only for keys `bob-cli-uk.10` listed for Bryan
     (any other undescribed choice goes in the hand-off; never invent its copy).
   - `bob albums sync -d` reports zero changes, with no sync needed.
   - Against the snapshot, only `fields[].description` changed.
6. **Accept every surface.**
   - `bob records show eat` and `bob records show sase_blog_zettel` (human) print the
     field sentences.
   - Real `bob capture-complete` samples: the field-key menu after `@eat/ ` carries
     `description` on every row, and a `location::` value request carries
     `field_description`.
   - Obsidian, read-only through the track e2e harness: the Album Card Schema cabinet
     for `eat` (light and dark), the Track Card field crumb tooltip on `eat`
     `status/liked`, a Record Card label tooltip and the `=` text stage rule on an `eat`
     record, and the Schema Card for `eat` with no attention chip.
   - The Mac's acceptance lives in `mac`; note whether it has landed.
7. **Memory.** Apply only the accepted memory decisions, through `/sase_memory_write`,
   reading each strand fresh. Regenerate the published glossary (`just docs-gen`,
   `just docs-check`). For a declined decision that no human reviewed, record a
   `PROPOSED FOLLOW-UP:` note on this bead instead.
8. **Hand-off.** Give Bryan the commits, the numbers (fields described, warnings before
   and after), any field left undescribed or with differing copy, and where to look:
   `bob records show`, the Schema cabinet, the Schema Card, the `=` picker, and the Mac
   Record Card.

## Appendix: the field copy (approved with this plan)

**Writing guide** (it ships in `docs/records.md` and shapes the Schema Card
placeholders):

- Write one sentence from the filer's point of view: what belongs in the field and how
  to decide it.
- Choices: the rule for picking when two choices seem to fit; the choices carry their
  own membership tests.
- Text: what to write, and the spelling convention that keeps suggestions grouped.
- Date: which day, and what to do on a repeat.
- Number: what it counts, and the unit. URL and link: which page or note, and what not
  to use.
- Present tense; aim for 100 characters or fewer, never over 140; never restate the
  label; plain text only.

**Grounding and voice.** Each line was written against the live schema (2026-12-05), the
field's real values in the vault (towns like Cranford and Westfield, podcast topics like
`python` and `ai`, services like Apple TV+), and `docs/bank.md` for the subscription
fields (a posted charge includes tax; `match` needles are case-insensitive substrings
that may not contain a run of four or more digits). Every line is under 100 characters.
"We" is Bryan and Kelly, except in `adventures`, where it is Bryan and Abby; `podcasts`
and the blog use "I".

**Already written by `bob-cli-uk.10`** (kept as they are): `adventures.status`,
`eat.category`, `sase_blog_zettel.status`, `sase_blog_zettel.section`.

**`adventures`**

| Field (kind)           | Description                                                                  |
| ---------------------- | ---------------------------------------------------------------------------- |
| `category` (choices)   | Pick the main draw of the outing, not every activity on offer.               |
| `slot` (choices, list) | Every part of the day it fits into; pick all that apply.                     |
| `setting` (choices)    | Where the time is actually spent, so weather and dark can rule it in or out. |
| `location` (text)      | The town it's in, spelled like earlier outings so the suggestions group it.  |
| `visited` (date)       | The most recent day we went; move it forward after each visit.               |
| `url` (url)            | The page with hours and details, like the venue's site or event listing.     |

**`eat`**

| Field (kind)       | Description                                                             |
| ------------------ | ----------------------------------------------------------------------- |
| `status` (choices) | Whether we've eaten here yet and, once we have, whether we'd go back.   |
| `location` (text)  | The town it's in, reusing an earlier spelling so places group together. |
| `visited` (date)   | The most recent day we ate here; move it forward after each visit.      |
| `url` (url)        | The restaurant's own site or menu page, else a maps or search link.     |

**`movies`**

| Field (kind)            | Description                                                                |
| ----------------------- | -------------------------------------------------------------------------- |
| `status` (choices)      | Whether we've finished it yet; starting it doesn't count.                  |
| `year` (number)         | The original release year, which tells apart remakes that share a title.   |
| `service` (text)        | Where we can stream it, spelled like earlier entries, such as Disney Plus. |
| `recommended_by` (text) | Who put it on our list, by the name we already use for them.               |
| `verdict` (choices)     | Our shared take once we've finished it; leave it empty until then.         |
| `watched_on` (date)     | The day we finished it; for a rewatch, the most recent day.                |
| `url` (url)             | A page that identifies the film, like its IMDb or streaming page.          |

**`podcasts`**

| Field (kind)       | Description                                                                        |
| ------------------ | ---------------------------------------------------------------------------------- |
| `status` (choices) | Where the show stands in my feed right now, not how much I liked it.               |
| `category` (text)  | One lowercase topic word, reusing an existing one when it fits, like python or ai. |
| `url` (url)        | The show's home page or feed link, not a single episode.                           |

**`sase_blog_zettel`**

| Field (kind)   | Description                                                                         |
| -------------- | ----------------------------------------------------------------------------------- |
| `claim` (text) | The one sentence this zettel argues, stated as an assertion a reader could dispute. |

**`subscriptions`**

| Field (kind)         | Description                                                                       |
| -------------------- | --------------------------------------------------------------------------------- |
| `status` (choices)   | Our decision about the charge, from undecided to kept or cancelled.               |
| `amount` (number)    | One posted charge, tax included, as the bank shows it for a single cycle.         |
| `cadence` (choices)  | How often the charge posts, read from the bank history, not the plan's name.      |
| `pricing` (choices)  | Whether each charge should match the last; usage billing is variable.             |
| `match` (text, list) | Bank-statement text that names this charge, no long digit runs; add each variant. |
| `category` (text)    | The bank category its charges file under, like tech or media.                     |
| `url` (url)          | Where we manage or cancel it, usually the account's billing page.                 |
| `renews` (date)      | The next date it renews; set it for yearly plans before the charge lands.         |
| `ended` (date)       | The day we cancelled; Bob flags any charge that posts after it.                   |

**`tv`**

| Field (kind)            | Description                                                                   |
| ----------------------- | ----------------------------------------------------------------------------- |
| `status` (choices)      | Where we are with the show, from not started to finished or dropped.          |
| `service` (text)        | Where we stream it, spelled like earlier entries, such as Apple TV+.          |
| `recommended_by` (text) | Who put it on our list, by the name we already use for them.                  |
| `verdict` (choices)     | Our shared take once we've finished or dropped it; leave it empty until then. |
| `watched_on` (date)     | The day we finished the run we set out to watch.                              |
| `url` (url)             | A page that identifies the show, like its IMDb or streaming page.             |

**`word_of_the_day`**

| Field (kind)         | Description                                                         |
| -------------------- | ------------------------------------------------------------------- |
| `status` (choices)   | Move it to Used on the day we use it, and set that date too.        |
| `definition` (text)  | A short dictionary-style meaning in plain words, not the etymology. |
| `used_on` (date)     | The day we used it as the word of the day.                          |
| `inspired_by` (text) | Who or what gave us the word, like a person, a trip, or a book.     |

Total: 6 + 4 + 7 + 3 + 1 + 9 + 6 + 4 = **40** fields, plus the 4 from `bob-cli-uk.10`
for all **44**.

## Memory

All memory edits happen in `backfill`, through `/sase_memory_write`, and only as the
accepted decisions allow.

> [!decision] field_decision_record
>
> Add `decisions:album-fields-carry-descriptions`, and mark
> `decisions:album-choices-carry-descriptions` with
> `metadata.status: superseded-in-part`, `superseded_by` the new record, and one
> `[[...]]` back-link sentence saying the optional field description was retired. Do not
> otherwise edit its accepted body.
>
> - **Applies to:** bob-cli album schemas, capture completion, zsh, and
>   `bob records show`; bob-plugins; Bob Mac Capture; the vault.
> - **Claim:** every new album field carries one plain-text sentence saying what belongs
>   in it and how to decide it, whatever its kind; `field.add` refuses a missing
>   description (explicit `null` is the Undo opt-out); legacy gaps warn once per album
>   and never hold an album; field descriptions are render-time and menu metadata, never
>   projected into stored pages, and never change behaviour.
> - **Rejected:** keeping it optional (the gap stays invisible); requiring it only for
>   Choices fields (text, date, and number fields are where conventions like spelling,
>   unit, and which-day get lost); projecting it onto track pages (churn for a sentence
>   that is not about the choice); a separate help field per kind.
> - **Costs:** authors write one more sentence per field; `field.add` callers must send
>   the key; the warning shows on every album until the backfill.
> - **Reopens when:** descriptions fail to improve filing, long-form field help is
>   wanted, or a field kind needs structured guidance (examples, units) instead of
>   prose.
> - **Evidence:** this plan, `plan:202612/album_choice_descriptions.md`, and the landing
>   commits.

> [!decision] album_note_glossary
>
> In `glossary:album-note`, replace "an optional field description says how to choose"
> with: every field carries a one-sentence description of what belongs in it and how to
> decide it, required when bob adds a field and warned when missing. Extend the
> following sentence so missing descriptions on existing choices **and fields** warn
> without damaging the album, while new choices **and fields** require an explicit
> description or null, and link `[[decisions:album-fields-carry-descriptions]]` beside
> the existing decision link.

## Non-goals

- Projecting field descriptions into stored track pages, chapters, editions, index
  callouts, or Bases.
- Description search or matching in any menu.
- Field descriptions in `capture-parse` (the per-keystroke lane). The Mac learns the
  active field's rule from `capture-complete`, which it already calls.
- A strict mode that turns missing field descriptions into errors.
- Long-form help, per-field examples, units as structured data, or a separate tooltip
  field.
- Any behaviour driven by a field description.
- Changing `bob-cli-uk`'s plan, reopening its phases, or writing its choice copy.
