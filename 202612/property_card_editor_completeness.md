---
tier: epic
title: Property-card = editors cover authored type-specific fields
goal: "The Album Schema Card edits `numbered` and shows only settings bob accepts
  (Minimum/Maximum on Number fields only). A bob-cli parity test fails CI when an
  authored property-card key has no recorded editor route, and an accepted decision
  records the rule.

  "
phases:
  - id: schema-kind-gating
    title: Album Schema Card kind gating
    depends_on: []
    size: medium
    description:
      "schema-kind-gating: in bob-plugins, render bounds only on Number fields as two
      blank-means-unset inputs, hide Default on status, show Initial choices only for
      Choices, and reword the migration copy."
  - id: numbered-toggle
    title: Numbered track sections from the Schema Card
    depends_on:
      - schema-kind-gating
    size: medium
    description:
      "numbered-toggle: in bob-plugins, add the album_track_numbers_v1 gate,
      authored-presence model, an n toggle fragment, a field-stage checkbox, hints,
      tests, and docs in both repos."
  - id: coverage-parity-test
    title: bob-cli editor-coverage parity test
    depends_on: []
    size: medium
    description:
      "coverage-parity-test: in bob-cli, classify every authored property-card key
      family (introducing an album top-level key list) and reclassify walk_by as a Card
      role."
  - id: coverage-decision
    title: Card-editor coverage decision record
    depends_on:
      - schema-kind-gating
      - numbered-toggle
      - coverage-parity-test
    size: small
    description:
      "coverage-decision: write decisions:card-editors-cover-authored-type-fields citing
      the research, this plan, and the phase commits."
decisions:
  coverage_guard_now:
    ask: Should this epic build the editor-coverage parity test in bob-cli now?
    choices:
      now: A new authored key fails CI until someone records where it is edited
      defer:
        No test; the parity phase only records a follow-up and the decision drops its
        enforcement line
    default: now
    why:
      Five of the last seven album keys shipped YAML-only; a prose rule alone did not
      stop it
    answer: now
  numbered_key:
    ask:
      Should the Album Schema Card toggle numbered track sections with plain n in browse
      mode?
    choices:
      plain_n: "`n`, a free plain letter that matches the `s` and `w` toggles"
      hash: "`#`, also free but needs a Shift chord on most layouts"
    default: plain_n
    why: All 241y* browse bindings were checked; n only appears as Ctrl+N inside pickers
    answer: plain_n
  choice_resolves_to_field:
    ask:
      Should n on a selected choice row (as after = from a Track Card) toggle its owning
      field?
    choices:
      resolve: "`n` on a choice toggles its owning field; one key from a Track Card"
      refuse: "`n` on a choice shows a hint to select the field row first"
    default: resolve
    why:
      Track Card = lands on the choice row, and the numbered page is where Bryan just
      was
    answer: resolve
  deferred_backends:
    ask:
      Should record title.set and the Prose/Notebook contracts stay behind the album
      top-level ops?
    choices:
      defer:
        Both stay follow-ups in vault-usage order; title and prose keys stay Deferred
      title_first:
        Record title.set becomes the first follow-up; Prose/Notebook stay last
      both_first:
        Record title.set, then Prose/Notebook, both ahead of the album top-level ops
    default: defer
    why:
      No retitling friction yet, and the focus-a-row shims cover 39 notebook and 3 prose
      notes
    answer: defer
  memory_coverage_decision:
    ask:
      Should phase coverage-decision write
      decisions:card-editors-cover-authored-type-fields as drafted?
    memory:
      - decisions:card-editors-cover-authored-type-fields
    default: true
    requested:
      I want to complete the work associated with the ^property-card task in the
      ~/bob/bob.md file
    answer: true
proposed_by: bbugyi200.apollo.research.8q.plan
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-09 08:12:18
status: wip
---

- **PROMPT:**
  [prompts/202612/property_card_editor_completeness.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/property_card_editor_completeness.md)

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                                                                      | Why                                                                                                                 |
| ------------ | --------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| derives-from | research:202612/property_card_editor_completeness/property_card_editor_completeness__final.md | Lead research verdict (BUILD, narrowed) whose solution, adjustments R1-R6, and open questions this epic implements. |

<!-- sase:links:end -->

# Property-card `=` editors cover authored type-specific fields

This epic completes the `^property-card` task in Bryan's `bob.md` vault note. Its
subtasks: add `numbered` support to the album card; record the rule as a decisions
memory strand; remove Minimum/Maximum unless they are truly useful. The lead research
report
`research:202612/property_card_editor_completeness/property_card_editor_completeness__final.md`
returned **BUILD, with the headline requirement narrowed**. Its recommended solution and
requirement adjustments are the baseline here.

## Requirement adjustments adopted from the research (called out)

- **R1 – scope.** "Every field" means **authored, species-specific** keys of a
  property-card species. That includes the untyped, path-canonical hubs `bank.md` and
  `root.md`. Derived keys (track pages, project `status`), identity keys (album
  `title`/`parent`, ref `id`), and migration keys (`record.noun`, field keys/kinds,
  choice values) appear read-only with their owner and route, never as in-place edits
  (`decisions:album-tracks-are-stored-projections`,
  `decisions:reference-parent-is-projected-eagerly`,
  `decisions:vault-root-is-path-canonical`,
  `decisions:bank-hub-is-path-canonical-never-area`).
- **R2 – what "editable from `=`" means.** The species' `=` editor edits the key through
  a typed bob op with validation, dry-run preview, and exact inverse. A modal control,
  chip, or gesture counts (`!`, `s`, `w`, the prose `§`). A raw focused row in the
  generic `+` editor does not.
- **R3 – `numbered`.** Add a Choices-only control, gated on `album_track_numbers_v1`,
  that keeps authored presence and has preview and undo. Field creation stays two-step
  (`field.add` deliberately refuses `numbered`; protocol test
  `field_add_does_not_take_numbered`).
- **R4 – Minimum/Maximum are kept.** Both Number fields in the vault use bounds
  (`movies.year` `{min: 1888, max: 2100}`, `subscriptions.amount` `{min: 0}`). The
  screenshot shows a kind-gating bug: the six bound controls render on every field kind,
  but bob refuses bounds on anything except Number. Fix: render them only on Number
  fields, as two inputs where a blank input means unset. Deleting bounds would strand
  live data and be a `!` break for no gain.
- **R5 – decision strand plus a mechanical guard.** The rule is recorded as a decision
  and enforced by a bob-cli coverage parity test. A key may still ship YAML-first, but
  only with a filed task bead and a read-only "not yet editable here" row (the deferral
  valve).
- **R6 – phasing.** The real backend gaps need new bob-cli update ops. They become
  follow-ups (listed below) instead of being folded into this epic.

## Code checks (bob-cli `e26c249b`, bob-plugins `origin/master` `7209b9eb`)

Every load-bearing claim was re-checked. Most hold:

- `schema.rs` refuses min/max on non-number kinds ("min and max are only valid for
  number fields"), refuses `numbered` on non-Choices fields, and refuses a `default` on
  `status`.
- `RecordField::to_json` (schema.rs ~480) emits `numbered` only when authored, so the
  album report keeps absent / `false` / `true` apart.
- `241u-plugin-album-header-model.js:181` flattens this to `field?.numbered === true`.
  Its capability list has `record_walk_groups_v1`, the description capabilities, and
  `album_subtracks_v1`, but not `album_track_numbers_v1`.
- `241y-plugin-album-schema-card.js` is 977 lines (the fragment limit is 1000).
  `241yg-plugin-album-schema-walk-by.js` (72 lines) is the model for a self-wiring
  toggle fragment.
- Browse mode binds `a c ! s y u w p C > <`, digits, arrows, j/k, and Alt/Ctrl chords.
  `n` is free.
- `openAlbumSchemaCard(model, path, {field, choice})` (241y ~945) selects the choice row
  when a Track Card opens the card (`241tf-plugin-cabinet-tracks.js:499`).
- Hint strip and `⋯` All actions: `albumSchemaCardHintItems` /
  `albumSchemaCardAllActions` in `241ycb-plugin-album-schema-card-status.js`.
- The field-edit stage (242c ~417-437) and its op builder (241y `schemaBuildStageOp`
  ~375-395, `unset-*` actions ~726) carry the min/max trio and Default controls on every
  field. The field-add stage renders Initial choices for every kind.
- The plugin Property Editor already treats the `card` role as a group (298e, 298w).

The code differs from the report in three places, and this plan follows the code:

1. The report says to "keep `s` and the checkbox on all kinds". The field-edit stage has
   **no** Suggest checkbox. Only field-add has "Suggest existing values", plus the
   browse `s`. Neither is gated, and this plan adds no gating.
2. The report treats "the album top-level selector keys" as an existing key list. There
   is none. `src/native/albums/mod.rs` reads `parent`, `emoji`, `created`, `index_by`,
   `walk_by`, `index_group_by`, `summary`, `title`, `tracks`, and the facets ad hoc. The
   parity phase must create an authoritative list for them (see that phase).
3. The browse keymap also binds `p` and `C` (241yh/241yk), which the report's inventory
   missed. `n` is still free.

## Phase graph

```
schema-kind-gating ──► numbered-toggle ──┐
                                         ├──► coverage-decision
coverage-parity-test ────────────────────┘
```

The two plugin phases run in sequence because they edit the same stage builder and op
builder. The bob-cli parity test can run in parallel with them. The memory record comes
last so it can cite the commits as evidence.

## Phase: schema-kind-gating

**Goal.** The Album Schema Card field stages show only settings bob accepts. This
answers subtask 3 (Minimum/Maximum).

**Repo.** bob-plugins (open with `/sase_repo`; read its `AGENTS.md`). Plugin
`bob-ledger-tools` uses the fragment build. Edit `src/` fragments only, never `main.js`.
Each fragment must stay at or below 1000 lines.

**Changes.**

1. **Bounds only on Number fields.** In `albumSchemaStageBuildEl`
   (`242c-plugin-album-schema-edit.js`, field branch), render bounds only when
   `field.kind === "number"`. Replace the six controls ("Use minimum", "Minimum", "Unset
   minimum", and the maximum trio) with two optional number inputs, **Minimum** and
   **Maximum**, where a blank input means unset.
   - In 241y:
     - Remove `minPresent` and `maxPresent` from the stage-draft seed.
     - Remove the `unset-minimum` and `unset-maximum` branches from `schemaAction` (keep
       `unset-default`).
     - Rewrite the bounds loop in `schemaBuildStageOp`:
       - blank input with an authored bound → `unset`;
       - nonblank finite value that differs → `set`;
       - `"0"` is the real bound 0, not blank;
       - never emit `NaN`, which serializes as JSON `null`. An unparsable entry surfaces
         the way the stage surfaces other invalid input.
   - `schemaBuildStageOp` must **never** emit `min`/`max` for a non-number field, even
     from a stale draft.
   - Never clamp or rewrite existing records client-side. bob stays the validator and
     reports records that become invalid.
   - Net effect: 241y gets shorter.
2. **No Default on `status`.** Hide "Use a default", the value input, and "Unset
   default" when `field.key === "status"`. The op builder never emits `default` for
   `status`.
3. **Initial choices only for Choices.** The field-add stage renders the Initial-choices
   rows and "Add initial choice" only when `newFieldKind === "choices"`. Changing the
   kind select must repaint the stage. Check whether the existing draft-capture/repaint
   path (241yi ~600 already treats `newFieldKind` as field metadata) does this, and wire
   it if not. The op builder already sends `choices` only for the Choices kind; keep
   that.
4. **Do not gate Suggest.** `albums/grouping.rs:459` uses `field.suggest` on any kind as
   an index-facet tie-breaker, so the setting matters on every kind.
5. **Identity copy.** Rewrite the three "Edit … in YAML (y) or wait for the migration
   flow" notes (242c ~409 album noun, ~419 field key/kind, ~522 choice value). New
   meaning: "<thing> needs a migration (not yet supported)". Still offer `y`, with a
   short warning that renaming keys or values in YAML orphans existing record values.
6. **Docs.** Update the field-stage description in `docs/albums.md` (bob-plugins) if it
   mentions the bound or default controls. Run `npm run docs:check`.

**Tests.** Add a test file such as
`scripts/test-ledger-tools-album-schema-kind-gating.cjs`, modeled on the existing
`scripts/test-ledger-tools-album-schema-*.cjs` DOM-harness tests. Register it in the
explicit `test:unit` list in `package.json`. Cover:

- no bound inputs on text, choices, date, link, or url fields;
- Number fields show exactly two inputs;
- blank-means-unset diffs: an authored bound cleared → `unset`; an unchanged bound → no
  op; `0` stays a set bound;
- `subscriptions.amount`-style `{default: 0, min: 0}` round-trips with no op when
  untouched and writes `{min: 0}` when re-entered;
- a stale draft carrying bounds on a Choices field emits no bound op;
- no Default controls or op on `status`;
- Initial choices appear only for kind `choices`, and switching kinds repaints.

Update any existing test that asserts the old six-control layout.

**Done when.** `npm run build`, `npm run build:check`, and `npm test` pass in
bob-plugins. Then run `bob plugins sync`, following AGENTS.md's refusal procedure if
sync refuses. No bob-cli source changes are needed.

## Phase: numbered-toggle

**Goal.** The `numbered` flag on Choices fields can be edited from the Album Schema Card
(`=`) through typed `field.set` ops with preview and undo. This answers subtask 1.

**Repo.** bob-plugins (`bob-ledger-tools`) for code and `docs/albums.md`; bob-cli for
the `docs/records.md` recipe only.

**Changes.**

1. **Model** (`241u-plugin-album-header-model.js`).
   - Add `trackNumbersCapable = capabilities.includes("album_track_numbers_v1")` next to
     the other capability booleans, and return it on the model.
   - In `albumHeaderFieldModel`, keep `numbered` as the effective flag (`=== true`) and
     add `numberedAuthored`: `true`, `false`, or `null` when the key is absent.
   - Leave the existing "numbered" pill in `241w-plugin-album-schema-model.js`
     unchanged.
2. **New fragment** `241yn-plugin-album-schema-numbered.js`, modeled on
   `241yg-plugin-album-schema-walk-by.js`. List it in `src/fragments.json` after the
   fragments whose `schemaBuildStageOp` / `schemaAction` / `schemaOnKeyDown` wrappers it
   must compose with. Check the wrapper chain order (241ye, 241yha, 241yi, and 241yk all
   wrap `schemaBuildStageOp`).
   - `schemaNumberedEligible(field)`: `field.kind === "choices"`.
   - `schemaToggleNumberedSelected(event)`:
     - Use the same session/fresh/applying guards as `schemaToggleWalkSelected`.
     - Resolve the target:
       - a field row is the target;
       - a choice row resolves to its owning field (per decision
         `choice_resolves_to_field`; under `refuse`, show a hint instead);
       - any other kind, or a non-Choices field, refuses through `schemaFieldJumpMiss`
         with a teaching hint.
     - Ops:
       - effective on → `{op: "field.set", field, set: {}, unset: ["numbered"]}`;
       - effective off (authored absent or `false`) →
         `{op: "field.set", field, set: {numbered: true}}`.
     - Check the `field.set` envelope (`src/native/albums/update/protocol.rs` ~970;
       `docs/records.md` op table) to see whether `set` may be omitted. Send the minimal
       valid shape.
   - Wire `schemaAction("toggle-numbered")` and a browse-mode `n` keydown (the key is
     `n`, or `#` if decision `numbered_key` = `hash`) with the same guards as `w`: no
     stage, no hint mode, no pending arrangement, not applying, no modifiers, not typing
     into a text control.
   - `n` is inert when `trackNumbersCapable` is false, as `w` is when `walkEditable` is
     false.
3. **Field-edit stage checkbox.** Add **"Number track sections"** to the field stage,
   rendered only when `field.kind === "choices"` and `trackNumbersCapable`.
   - Seed the draft value from the effective flag.
   - Merge the flag into the stage's single `field.set` (wrap `schemaBuildStageOp` in
     the new fragment; 241y has no room):
     - untouched or unchanged → nothing;
     - checked from off → `set.numbered = true`;
     - unchecked from authored `true` → `unset` includes `"numbered"`. An authored
       `false` that stays unchecked emits nothing, which preserves authored YAML
       exactly.
   - The checkbox may live inline in 242c (it has room) or be injected by the fragment.
4. **Discoverability** (`241ycb-plugin-album-schema-card-status.js`).
   - On an eligible field, or a choice that resolves to one, when capable: add a hint
     strip item `n` "number" / "unnumber".
   - Add an All-actions entry "Number track sections" / "Stop numbering track sections",
     inserted next to `toggle-walk`.
5. **Preview and teaching.**
   - Keep the guarded dry-run preview as the confirmation. It already lists affected
     track pages.
   - Dry-run a toggle on `sase_blog_zettel` (read-only: `bob albums update` with `-d`)
     to see how bob reports pages it will hold because they were edited by hand. If the
     card's preview does not already name those pages, add a line that does, so the
     toggle does not look broken. The `status/anchor.md` symptom is the sibling task
     `^fix-missing-track-sect-nums`; do not fix it here.
   - Hint or stage copy teaches the consequence: section numbers follow title order
     unless the field also groups the walk.
6. **Docs.**
   - bob-plugins `docs/albums.md`: add `n` and the stage checkbox to the keyboard
     paragraph and field-stage description.
   - bob-cli `docs/records.md` "Numbered track sections": make the Schema Card (`n` or
     the checkbox) the primary route in the enablement steps, and keep YAML as the
     fallback.
   - Before the bob-cli docs edit, read the `docs` reference memory with
     `/sase_memory_read`. Run `npm run docs:check` in bob-plugins and the bob-cli docs
     checks it names.

**Tests.** Add `scripts/test-ledger-tools-album-schema-numbered.cjs`, modeled on
`scripts/test-ledger-tools-album-schema-walk-by.cjs`, and register it in `test:unit`.
Cover:

- `n` on/off/no-op across authored absent, `false`, and `true`;
- the exact op shapes;
- capability-absent hosts show no hint, action, or checkbox, and `n` queues nothing;
- `n` on a non-Choices field refuses with a hint;
- choice → owning-field resolution;
- stage checkbox diffs, including an untouched authored `false` that emits no op;
- guards: stage open, arrangement pending, applying;
- the hint strip and All-actions entries.

Extend `scripts/test-ledger-tools-album-header.cjs` for `numberedAuthored` and
`trackNumbersCapable`.

**Done when.** `npm run build`, `npm run build:check`, and `npm test` pass in
bob-plugins, and `bob plugins sync` has deployed the build. The bob-cli docs change
passes its docs checks. No bob-cli source, `Cargo.toml` version, or `CHANGELOG.md` edits
(`decisions:bob-cli-releases-ride-a-daily-train`).

## Phase: coverage-parity-test

**Goal.** A new authored key on a property-card species fails CI until someone records
where it is edited. This is the mechanical half of subtask 2.

> [!decision] coverage_guard_now = defer Make no code changes in this phase. Record one
> `PROPOSED FOLLOW-UP:` note on the phase bead describing this test, then close the
> phase.

**Repo.** bob-cli.

**Changes.**

1. **Test module.** Add a `#[cfg(test)]` module, for example
   `src/native/props/editor_coverage.rs`, wired from the nearest `mod.rs`. It defines

   ```rust
   enum Coverage {
       Op(&'static str),
       Derived(&'static str),
       Identity(&'static str),
       Migration,
       Generic,
       Deferred(&'static str),
   }
   ```

   and one `(family, key) → Coverage` table. The arguments are, in order:
   - `Op`: the typed update op, such as `"field.set"` or `"walk_by.set"`;
   - `Derived`: the owner;
   - `Identity`: the route;
   - `Deferred`: a follow-up slug from this plan's Follow-ups list.

2. **Key families.** Each family is read from its authoritative list:
   - `FIELD_KEYS` and `ALBUM_RECORD_KEYS` (`src/native/records/schema.rs`; widen to
     `pub(crate)` as needed);
   - the choice-entry keys (find their parser; add a const if none exists, and make the
     parser use it);
   - the album top-level frontmatter keys. No list exists today (see Code checks). Add
     one, for example `pub(crate) const ALBUM_FRONTMATTER_KEYS`, that the readers in
     `src/native/albums/mod.rs` actually use. If that refactor is too invasive, the test
     may scan the source for the `top_level_string` / `frontmatter_selector` /
     selector-reading calls instead. Either way, a newly read key must fail the test;
   - every `keys` entry in the props contract `SETTINGS`
     (`src/native/props/contract/settings.rs`), per species.
   - `RECORD_KEYS` is the config-level record-type list. Include it only if it is
     authored on a property-card species; otherwise state in the module why it is
     excluded.
3. **Assertions.**
   - Every key in every family has exactly one classification.
   - No classification names a key absent from its family, so stale entries fail.
   - Every `Op(name)` names an op the album update protocol (`protocol.rs` op-name
     match) or the props contract actually accepts.
   - Failure messages teach the fix: "classify `<family>.<key>`: give it a typed `=`
     editor op, or mark it Deferred with a filed task bead and a read-only row; see
     decisions:card-editors-cover-authored-type-fields".
4. **Seed classifications.**
   - Field `numbered`, `min`, `max`, `default`, `label`, `required`, `suggest`, and
     `description` → `Op("field.set")`.
   - `values` → the choice ops.
   - Field key and kind, and `record.noun` → `Migration`.
   - `walk_by` → `Op("walk_by.set")`.
   - Album `label`, `plural`, and `dated_notes` → `Op("album.set")`.
   - Album `summary` and `emoji` → `Deferred("album-summary-emoji-ops")`.
   - `index_group_by` → `Deferred("album-index-group-by-op")`.
   - `tracks` → `Deferred("album-tracks-op")`.
   - `index_by` and `index_facets` → `Deferred("album-index-by-facets-ops")`.
   - Album `title` and `parent` → `Identity(...)`.
   - `created` → `Generic`.
   - Props settings keys: classify each by checking its species' `=` editor.
   - Prose and notebook settings → `Deferred("prose-notebook-contracts")`, unless they
     already have a typed contract.
   - Do not trust this seed blindly: confirm each classification against the code.
5. **`walk_by` role.** `w` is already its typed `=` editor. Before changing anything,
   grep every consumer of the props roles: bob-cli `props` JSON golden tests, and the
   bob-plugins Property Editor (298e/298w), Mac Capture if it reads roles, and so on.
   Then classify album `walk_by` as `card("album")` in `src/native/props/roles.rs`, with
   a unit test beside the existing role tests. Update any golden or contract test it
   moves. If a consumer depends on `walk_by` staying `loose`, stop and record a
   `PROPOSED FOLLOW-UP:` instead.

**Done when.** `cargo test` (or the repo's `just` test target) and clippy pass. No
`Cargo.toml` version or `CHANGELOG.md` edits, and no `!`: this adds a test and changes
one additive role, which is not a contract break
(`decisions:bob-cli-releases-ride-a-daily-train`).

## Phase: coverage-decision

**Goal.** Record the rule as an accepted decision. This answers subtask 2.

> [!decision] memory_coverage_decision = no Write nothing. Close the phase with a note
> on its bead that the decision record was declined.

**Changes.** Use `/sase_memory_write`; the accepted memory decision authorizes the note.
Create the new strand `decisions:card-editors-cover-authored-type-fields` in the
existing strand format: `summary:` frontmatter, `# Title`, `*Accepted · project*`, then
**Applies to**, **Claim**, **Why** (with rejected alternatives), **Cost**, **Reopens
when**, and **Evidence**. Then run `sase memory init`. Base the claim on this wording:

> Every authored type-specific key of a property-card species — top-level or nested
> (album field and choice attributes included) — is edited from that species' `=` editor
> through a typed bob op with validation, preview, and exact inverse; chips and gestures
> the editor owns count. Controls render only where bob accepts the setting (kind- and
> capability-gated). Derived, identity, and migration keys appear read-only with their
> owner and route, never as in-place YAML edits. A new authored key ships with its
> editor control in the same epic, or ships YAML-first only with a filed task bead and a
> read-only "not yet editable here" row. Generic keys (`created`, `tags`, `aliases`,
> `template`) stay on `+`. Enforced by the coverage parity test.

- If `coverage_guard_now = defer`, drop the "Enforced by…" sentence and say the
  enforcement test is a follow-up.
- Rejected alternatives to record, all from the research report:
  - the literal "every field" rule, which builds writers that fight owners;
  - a rule in prose alone (it did not prevent the `numbered` omission);
  - an unconditional co-ship rule with no valve (adds 10–30% to every schema-key epic);
  - a runtime coverage-inventory JSON;
  - a universal schema-to-form framework.
- Evidence:
  - the research label;
  - this plan;
  - the phase commits in bob-plugins (kind gating, numbered toggle) and bob-cli (parity
    test).
- Link related decisions with `[[decisions:...]]`:
  - `album-tracks-are-stored-projections`;
  - `reference-parent-is-projected-eagerly`;
  - `decision-rules-are-read-at-planning-time`. Do not mark any existing record
    superseded; this decision is new.

**Done when.** The strand passes `sase memory init` with no new warnings, and
`sase memory read decisions:card-editors-cover-authored-type-fields` prints it.

## Follow-ups (not in this epic)

Each needs new additive bob-cli ops and capabilities on the daily release train, with no
`!` expected. The slugs match the parity test's `Deferred(...)` entries. They are in
vault-usage order. Decision `deferred_backends` may move items 5 and 6 up:

1. `album-summary-emoji-ops`: `album.set` support or new ops for `summary` and `emoji`
   (8/8 albums use them).
2. `album-index-group-by-op`: `index_group_by.set`. This closes the documented "there is
   no `index_group_by` update op" gap.
3. `album-tracks-op`: `tracks.set`, with a preview of created and retired track pages.
   `bob albums sync` stays the only writer.
4. `album-index-by-facets-ops`: `index_by` / `index_facets` ops.
5. `record-title-op`: record `title.set` with walk and index replanning.
6. `prose-notebook-contracts`: a typed Prose settings contract (`section_numbers` must
   renumber body headings atomically) and a Notebook parent picker.
7. `bank-account-edits`: editing an existing Bank account's `kind`, `start`, and `alias`
   from the card (the ops exist).

The existing Deferred album keys are grandfathered by the parity test. Each follow-up
owns its own `=` UI, so this epic adds no read-only rows for them.

## Out of scope

- Deleting `min`/`max`.
- Per-page numbered toggles or any Track Card write-back
  (`decisions:album-tracks-are-stored-projections`).
- Auto-refusing `numbered` on unordered fields (Bryan already opted in on `status`).
- `field.add` accepting `numbered`.
- Gating Suggest.
- The sibling tasks `^record-to-record-links` and `^fix-missing-track-sect-nums`.
- A 14-species YAML audit, or any universal schema-to-form framework.
- Editing the vault task note itself.

## Governing decisions

- `decisions:album-tracks-are-stored-projections`
- `decisions:cabinets-absorb-catalogs-at-render-time`
- `decisions:album-fields-carry-descriptions`
- `decisions:album-choices-carry-descriptions`
- `decisions:album-editor-reorders-stay-among-siblings-structure-changes-are-explicit`
- `decisions:album-subtracks-nest-by-choice-parent`
- `decisions:reference-parent-is-projected-eagerly`
- `decisions:q-and-ctrl-bracket-mirror-esc`
- `decisions:decision-rules-are-read-at-planning-time`
- `decisions:bob-cli-releases-ride-a-daily-train`
- `decisions:vault-root-is-path-canonical`
- `decisions:bank-hub-is-path-canonical-never-area`
