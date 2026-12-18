---
tier: epic
title: Choice-Field Rules and Root Albums
goal:
  Ship choice-field rules (`album_choice_rules_v1`), `FieldKind::Area`
  (`album_area_field_v1`), and root albums (`root_albums_v1`) across `bob-cli`,
  `bob-plugins`, `bob-mac-capture`, documentation, host-currency probes, and approved
  glossary strands.
decisions:
  area_field_root_only:
    ask:
      "Should `values: area` exclude inbox notes and stay restricted strictly to root
      albums in v1?"
    choices:
      strict_root_only:
        "Exclude inboxes and refuse `values: area` on non-root albums
        (`album_area_needs_root`)"
      allow_non_root:
        "Exclude inboxes and allow `values: area` on non-root albums while requiring it
        on root albums"
    default: strict_root_only
    why:
      Matches the literal task contract and keeps relaxing onto non-root albums purely
      additive.
    answer: strict_root_only
  root_album_area_tracks:
    ask:
      Should root albums generate stored Area Track pages
      (`<album>/tracks/area/<area>.md`) in v1?
    choices:
      choices_only_tracks:
        Keep `tracks:` Choices-only; Area Card title opens the album and slice chip
        opens first record
      generate_area_tracks:
        Mint `<album>/tracks/area/<area>.md` pages in `AreaGraph` pre-order when tracks
        are enabled
    default: choices_only_tracks
    why:
      Avoids duplicating records into area track pages before chapter-style reading
      pages are wanted.
    answer: choices_only_tracks
  memory_glossary_root_album:
    ask: Add `glossary:root-album` strand (listed in `bob.md#^root-albums`)?
    memory:
      - glossary:root-album
    default: false
    answer: true
  memory_glossary_album_note:
    ask:
      Update `glossary:album-note` for vault-root album parents and choice-field rules?
    memory:
      - glossary:album-note
    corrects:
      Its `parent` names an area or project, and its `summary` describes the collection.
    default: true
    answer: true
  memory_decision_records:
    ask:
      Add `decisions:album-choice-field-rules` and
      `decisions:root-albums-hang-from-vault-root`?
    memory:
      - decisions:album-choice-field-rules
      - decisions:root-albums-hang-from-vault-root
    default: false
    answer: true
phases:
  - id: choice-rules-schema-eval
    title: Parse, validate, and evaluate choice-field rules in bob-cli
    size: medium
    depends_on: []
    description:
      "choice-rules-schema-eval: add schema keys, static invariants, pure rules
      evaluator, record planning/update/check/show wiring, and editor coverage parity."
  - id: choice-rules-capture-and-album-ops
    title: Wire choice rules into capture, completion, and album update ops
    size: medium
    depends_on:
      - choice-rules-schema-eval
    description:
      "choice-rules-capture-and-album-ops: emit backward-compatible rule metadata in
      capture, run hypothetical evaluation in completion, extend album update ops with
      dry-run impact, and advertise album_choice_rules_v1."
  - id: root-albums-area-field-and-identity
    title: Add FieldKind::Area, root-album identity, create, and completion
    size: medium
    depends_on:
      - choice-rules-capture-and-album-ops
    description:
      "root-albums-area-field-and-identity: implement values: area validation, root.md
      parent invariants, bob albums create root scaffolding, area locks, and
      hierarchical area completion."
  - id: root-albums-walk-slices-and-probes
    title: Add automatic area walks, slice reports, CLI filters, and currency probes
    size: medium
    depends_on:
      - root-albums-area-field-and-identity
    description:
      "root-albums-walk-slices-and-probes: support walk_by: false and AreaGraph default
      walks, per-area JSON slices, Root CLI grouping with --area, capabilities, and
      bob-host-currency probes."
  - id: plugins-schema-and-record-cards
    title: Add choice rules, area picker, and area walks to Schema and Record Cards
    size: medium
    depends_on:
      - root-albums-walk-slices-and-probes
    description:
      "plugins-schema-and-record-cards: add Schema Card rule builder and always_sets
      controls, Record Card 1-digit area picker and rule cascade/lock/require flows, and
      area walk-group support in bob-ledger-tools."
  - id: plugins-area-cabinet-and-docs
    title: Add render-time ROOT album slices to Area Cards, marker, and plugin docs
    size: medium
    depends_on:
      - plugins-schema-and-record-cards
    description:
      "plugins-area-cabinet-and-docs: mount render-time ROOT slice rows in Area Card
      Albums cabinets, verify Root Card Branches, embed the host-currency plugin marker,
      and update plugin reference docs."
  - id: mac-capture-rules-and-area-ui
    title: Render rule-set fields and area candidates in Bob Mac Capture
    size: medium
    depends_on:
      - root-albums-walk-slices-and-probes
    description:
      "mac-capture-rules-and-area-ui: tolerantly decode rule_by and area candidate
      metadata in CaptureCore, render rule/area UI in RecordCardView, update fixtures,
      and pass latency and macOS CI gates."
  - id: cli-docs-and-memory
    title: Update bob-cli documentation and approved memory notes
    size: small
    depends_on:
      - root-albums-walk-slices-and-probes
      - plugins-area-cabinet-and-docs
      - mac-capture-rules-and-area-ui
    description:
      "cli-docs-and-memory: update docs/records.md, docs/capture.md, and docs/areas.md,
      apply approved memory decisions with sase memory init, and verify just docs-gen
      and just docs-check."
proposed_by: bbugyi200.apollo.research.9r.plan
proposed_with: agy/gemini-4-neon-xhigh
decided_by: reviewer
decided_via: tui
create_time: 2026-12-18 16:13:53
status: wip
---

- **PROMPT:**
  [prompts/202612/choice_field_rules_and_root_albums.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/choice_field_rules_and_root_albums.md)

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                                                                             | Why                                                                                                                                       |
| ------------ | ---------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| derives-from | [research:202612/choice_field_rules_and_root_albums/choice_field_rules_and_root_albums__final.md][1] | Consolidated design and architecture report for choice-field rules, FieldKind::Area, root albums, cross-surface UX, and vault migrations. |

[1]:
  https://github.com/bobs-org/bob-cli--research/blob/HEAD/202612/choice_field_rules_and_root_albums/choice_field_rules_and_root_albums__final.md

<!-- sase:links:end -->

# Choice-Field Rules and Root Albums

Implements the software, UX, test, probe, documentation, and memory work for
`~/bob/bob.md#^choice-field-rules` and `~/bob/bob.md#^root-albums` across `bob-cli`,
`bob-plugins` (`bob-ledger-tools`), and `bob-mac-capture`, following the consolidated
research report
`research:202612/choice_field_rules_and_root_albums/choice_field_rules_and_root_albums__final.md`.

Live vault migrations (`~/bob/sase_blog_zettel.md`, `~/bob/question.md`,
`~/bob/podcasts.md`) are intentionally split out as a **post-rollout follow-up** because
older installed `bob` binaries on `apollo`, `athena`, and Mac reject unknown keys in
`CHOICE_ENTRY_KEYS`, `FIELD_KEYS`, and `parse_field_kind` (`album_schema_invalid`), and
`bob-cli` ships through the daily release train
(`decisions:bob-cli-releases-ride-a-daily-train`, `decisions:release-bumps-merge-back`).
This epic ships every reader, writer, UI surface, doc page, bundle marker, and
`scripts/dev/bob-host-currency` probe so all three hosts can become current before any
live vault schema is edited.

## Governing Decisions

- `decisions:album-choices-carry-descriptions`
- `decisions:album-fields-carry-descriptions`
- `decisions:album-subtracks-nest-by-choice-parent`
- `decisions:album-tracks-are-stored-projections`
- `decisions:album-editor-reorders-stay-among-siblings-structure-changes-are-explicit`
- `decisions:areas-hang-from-the-vault-root`
- `decisions:vault-root-is-path-canonical`
- `decisions:cabinets-absorb-catalogs-at-render-time`
- `decisions:card-editors-cover-authored-type-fields`
- `decisions:placement-facts-live-on-the-record`
- `decisions:prose-albums-bind-one-authored-note`
- `decisions:mac-capture-is-a-thin-client`
- `decisions:capture-keystrokes-have-latency-budgets`
- `decisions:q-and-ctrl-bracket-mirror-esc`
- `decisions:bob-cli-releases-ride-a-daily-train`
- `decisions:release-bumps-merge-back`

## Verified Codebase Notes & Clarifications

All load-bearing claims in the research report were checked directly against `bob-cli`,
`bob-plugins`, `bob-mac-capture`, and the live vault (`~/bob/bob.md`, `question.md`,
`podcasts.md`, `sase_blog_zettel.md`, `root.md`). Six codebase facts refine the
implementation details:

1. **Shell completion `Kind` table (`src/native/completion/kinds.rs`, `providers.rs`):**
   `Kind::AreaNote` does not exist yet in `bob-cli`. Record `-s KEY=VALUE` completion
   runs through `Kind::RecordSet` (`record_sets()`), and `bob albums create <parent>`
   completes through `Kind::AlbumParent` (`album_parents()`). Phase 3 extends
   `record_sets()` with a `FieldKind::Area` arm and adds `"root"` to `album_parents()`;
   Phase 4 introduces `Kind::AreaNote` for `bob albums list -a/--area`, keeping the
   exhaustive `completion/kinds.rs` coverage tests passing.
2. **Duplicate `capabilities` arrays (`albums/report.rs`, `albums/sync.rs`):** Both
   files hardcode separate `"capabilities"` vectors (with `prose_albums_v1` /
   `prose_align_v1` only in `report.rs`). Phase 2 extracts a shared album capability
   helper/constant so `album_choice_rules_v1`, `album_area_field_v1`, and
   `root_albums_v1` stay aligned across `albums list`, `albums check`, and
   `albums sync`.
3. **`walk_by: false` protocol & fingerprint (`albums/mod.rs`,
   `albums/update/protocol.rs`, `albums/report.rs`):** `FrontmatterSelector` currently
   parses only `Absent | Valid(String) | Invalid`, and `WalkBySet` takes
   `Option<String>` (`string | null`). Supporting explicit `walk_by: false` (distinct
   from absent = automatic `area` walk on root albums) requires extending `walk_by`
   parsing to distinguish `Field(String) | Disabled | Absent | Invalid`, extending
   `walk_by.set` on the wire to accept `field: string | false | null`, and binding
   `Disabled` distinctly from `Absent` in `schema_fingerprint`.
4. **Shared record update planner (`src/native/records/plan.rs`):** `plan_update` is
   already shared by single-record `bob records update`, batch `update_batch.rs`, and
   `capture_record.rs`, so integrating `records/rules.rs` into `plan_fields` and
   `plan_update` guarantees uniform semantics across CLI, Record Card, and capture.
5. **Plugin docs and fragment constraints (`bob-plugins`):** Mounted plugin docs live at
   `docs/albums.md`, `docs/record-card.md`, `docs/area-and-project-cards.md`, and
   `docs/root-card.md` in `bob-plugins`. Every hand-edited fragment under
   `plugins/bob-ledger-tools/src/` must stay at or below 1000 lines, and `r` is verified
   unused across all `241y*.js` Schema Card handlers.
6. **Host-currency probes (`scripts/dev/bob-host-currency`):** Currency checks run named
   throwaway-vault `--probe <name>` scripts plus `--plugin <id>=<marker>` checks. Adding
   `choice-field-rules` and `root-albums` probes in `bob-cli` and embedding
   `bob-choice-rules-root-albums-v1` in `bob-ledger-tools` makes the follow-up vault
   migration gateable in one command.

## Architecture Summary

### Choice-Field Rules (`album_choice_rules_v1`)

- **Schema:** Single-value `FieldKind::Choices` entries accept mapping key
  `rules: { set: { <field>: <literal> }, require: [<field>, ...] }` inside
  `CHOICE_ENTRY_KEYS`; single-value `FieldKind::Choices` fields accept
  `always_sets: [<field>, ...]` inside `FIELD_KEYS`.
- **Static invariants (errors hold the album cleanly without affecting siblings):**
  - `album_rule_source_invalid`: `rules` or `always_sets` on non-`Choices` or
    `list: true` fields. Rules never inherit across subtrack `parent` edges
    (`decisions:album-subtracks-nest-by-choice-parent`).
  - `album_rule_invalid`: empty or malformed `rules:` block (must contain non-empty
    `set` mapping and/or non-empty distinct `require` list).
  - `album_rule_target_unknown`, `album_rule_self_target`, `album_rule_redundant`:
    target must exist in `record.fields`, differ from source field, and not appear in
    both `set` and `require` on one choice.
  - `album_rule_require_already_required`: `require` targeting a field already
    `required: true` warns in `albums check` and refuses in `albums update`.
  - `album_rule_writer_conflict`, `album_rule_cycle`: at most one source field may `set`
    a given target field (multiple `require` rules may converge); no `set` graph cycle.
  - `album_rule_value_invalid`, `album_rule_area_missing`: every `set` literal passes
    the target field's validator (`0` and `false` count as non-empty; relative date
    tokens `today`/`yesterday` are rejected); for `FieldKind::Area`, registry validation
    verifies the literal resolves to a live non-inbox area note.
  - `album_rule_incomplete`: every choice of a field declaring `always_sets: [target]`
    must define `rules.set.<target>`.
- **Runtime evaluation (`src/native/records/rules.rs`, bullet-order independent):**
  - **Create / Capture:** Apply ordinary `default:` only to omitted inputs; active `set`
    beats target `default:`. Fill omitted `set` targets before computing missing fields.
    Accept explicit target equal to normalized `set` value; refuse contradicting
    explicit value or explicit empty with `record_rule_mismatch`.
  - **Completion (`capture-complete -n` / `-F`):** Evaluate the hypothetical draft after
    a candidate choice before computing `continuation` (`remaining_missing`),
    prioritizing unresolved controlling choice fields ahead of targets controlled by
    their `always_sets` or `set` rules.
  - **Update (`bob records update`, Record Card, capture update):** Changing a
    controlling choice with the target omitted auto-cascades the target in the same
    write and records the prior value in `inverse_ops` for atomic Undo; directly editing
    or clearing a locked `set` target while its source choice stays active refuses with
    `record_rule_locked`; clearing an optional source choice leaves the persisted target
    untouched.
  - **Drift (`bob records check`):** Evaluate stored YAML without simulating a fill,
    reporting `record_rule_mismatch` and `record_rule_field_required`. Unrelated
    note-only edits pass without rewriting fields.

### Root Albums & `FieldKind::Area` (`album_area_field_v1`, `root_albums_v1`)

- **Identity & invariant:** `parent: "[[root]]"` resolves strictly to exact `root.md`
  via `vault_root::is_vault_root_path` (never nested `*/root.md`) and requires a scalar
  `required: true`, `list: false`, no-`default:` field keyed `area` with `values: area`
  (`album_root_needs_area`).
- > [!decision] area_field_root_only = strict_root_only Enforce the strict
  > biconditional: any non-root album declaring `values: area` emits error
  > `album_area_needs_root` in both full-snapshot discovery (`analyze_direct_parent`)
  > and bounded `resolve_route_head`.
- > [!decision] area_field_root_only = allow_non_root Allow `values: area` on non-root
  > albums as well (still excluding inbox notes via `!is_inbox_note` and forbidding
  > `default:`), while keeping `album_root_needs_area` mandatory whenever `parent`
  > resolves to `root.md`.
- **Storage & validation:** `FieldKind::Area` uses `PropertyStorageKind::String`, writes
  canonical quoted wikilinks (`"[[dev]]"`), validates via `AreaGraph`
  (`src/native/areas/graph.rs`) against live `LiteKind::Area` notes excluding inbox
  files (`!is_inbox_note` → `record_area_inbox_forbidden`; projects/non-areas emit
  `<stem> is a project — pick an area`).
- **Storage vs render-time projection:**
  - `root.md` gets **no** stored `## Albums` callout and **no** separate `Albums`
    cabinet; the Root Card's derived `Branches` cabinet
    (`241td-plugin-cabinet-branches.js`) lists direct-child root albums automatically.
  - Area notes keep **only** structurally owned albums in their stored `[!albums]`
    callouts; `bob albums list -f json` emits per-area `slices[]` (direct area only, no
    ancestor roll-up, `sum(slice.count) + needs_area == records`), and Area Cards paint
    `🌳 ROOT` slice rows at render time whenever `slice.count > 0` (even when owned
    albums = 0).
- **Automatic `area` walk:**
  - `walk_by: <field>` (single-value `Choices` or scalar `FieldKind::Area`) →
    `walk_by_effective = Some(<field>)`, `walk_by_origin = "authored"`.
  - `walk_by: false` → `walk_by_effective = None` (flat title order),
    `walk_by_origin = "disabled"`.
  - `walk_by` absent → `Some("area")` (`walk_by_origin = "root_default"`) on a root
    album; `None` (`walk_by_origin = "none"`) on an ordinary album. Implicit
    `walk_by: area` is never written to YAML.
  - `FieldKind::Area` walks group by canonical `AreaGraph` outline pre-order, omitting
    empty areas, putting unresolved/missing values last under `⚠️ Needs area`, and
    sorting by title then path within each area.
- > [!decision] root_album_area_tracks = choices_only_tracks Keep `tracks:` restricted
  > to `FieldKind::Choices(_)` in `src/native/albums/tracks.rs`; root albums do not mint
  > `<album>/tracks/area/*.md` pages.
- > [!decision] root_album_area_tracks = generate_area_tracks Extend
  > `src/native/albums/tracks.rs` and `tracks_sync.rs` to allow `FieldKind::Area` in
  > `effective_track_fields`, minting `<album>/tracks/area/<area_stem>.md` chapters in
  > `AreaGraph` pre-order for occupied areas with clean orphan pruning on
  > `bob albums sync`.

---

## Phases

### Phase 1: `choice-rules-schema-eval`

- **Repository:** `bob-cli`
- **Size:** `medium`
- **Depends on:** none

**Objective:** Add schema parsing, static validation, schema JSON/fingerprint support,
and the shared pure rule evaluator for choice-field rules (`rules: { set, require }` and
`always_sets`), wired into record planning, updates, checking, and `records show`.

**Tasks:**

1. Extend `src/native/records/schema.rs`:
   - Add `"rules"` to `CHOICE_ENTRY_KEYS` and `"always_sets"` to `FIELD_KEYS`.
   - Model `ChoiceRules { set: BTreeMap<String, RecordValue>, require: Vec<String> }` on
     `RecordChoice` and `always_sets: Vec<String>` on `RecordField`.
   - Implement parsing and all static schema invariants (`album_rule_source_invalid`,
     `album_rule_invalid`, `album_rule_target_unknown`, `album_rule_self_target`,
     `album_rule_redundant`, `album_rule_require_already_required` warning,
     `album_rule_writer_conflict`, `album_rule_cycle`, `album_rule_value_invalid`
     rejecting relative dates `today`/`yesterday`, `album_rule_incomplete`).
   - Emit `rules` and `always_sets` in `RecordField::schema_json` (omitting keys when
     empty) and bind them into `album_schema_fingerprint` without changing existing
     fingerprints when absent.
2. Classify `("choice", "rules", Coverage::Op("choice.set"))` and
   `("field", "always_sets", Coverage::Op("field.set"))` in
   `src/native/props/editor_coverage.rs` so the parity guard
   (`decisions:card-editors-cover-authored-type-fields`) stays green.
3. Create `src/native/records/rules.rs` (exported via `src/native/records/mod.rs`)
   implementing the pure, bullet-order-independent evaluator:
   - `RecordRuleOrigin { field, field_label, choice, choice_label }`,
     `RecordPropertySource::Rule`.
   - Create/capture evaluation (`set` overrides target `default:`, fills omitted target,
     accepts normalized match, refuses explicit contradiction or explicit empty with
     `record_rule_mismatch`; `require` marks empty target required + missing).
   - Hypothetical choice evaluation helper for completion (`next_missing_field`
     ordering: controlling choice ahead of its controlled targets).
   - Update evaluation helper (controlling choice change with omitted target
     auto-cascades and flags cascaded fields for preview + `inverse_ops`; direct
     edit/clear of locked target refuses `record_rule_locked`; clearing optional source
     leaves persisted target untouched).
   - Stored-record check helper (`record_rule_mismatch`, `record_rule_field_required`)
     without simulating fills.
4. Integrate `records/rules.rs` into:
   - `src/native/records/plan.rs` (`plan_fields`, `plan_create_with_identity`,
     `plan_update`, `PlannedRecordProperty` & `PlannedUpdateProperty` carrying
     `rule_by`).
   - `src/native/records/update_batch.rs` (ensure cascaded target changes are included
     in rendered markdown, `changed`, dry-run preview, and `inverse_ops` for single-step
     Undo; preserve unrelated note-only edits on drifted records).
   - `src/native/records/check.rs` (emit `record_rule_mismatch` and
     `record_rule_field_required` findings on stored records).
   - `src/native/records/show.rs` (surface rules and `always_sets` in human and JSON
     output).
5. Add comprehensive unit and integration tests covering every static error/warning
   code, cycle detection, writer conflicts, create/update cascade/lock/undo, drift
   check, and fingerprint stability.

**Verification:**

- `just check` passes cleanly (`cargo fmt --check`, `cargo clippy`, full
  `cargo test --workspace`).

---

### Phase 2: `choice-rules-capture-and-album-ops`

- **Repository:** `bob-cli`
- **Size:** `medium`
- **Depends on:** `choice-rules-schema-eval`

**Objective:** Wire choice rules into capture parsing/execution, capture completion,
guarded `bob albums update` envelopes, and capability advertisement.

**Tasks:**

1. Update `src/native/capture_record.rs`:
   - Keep `CaptureRecordField.state` within
     `"set" | "default" | "missing" | "invalid" | "none"`.
   - Emit `source: "rule"` and additive
     `rule_by: { field, field_label, choice, choice_label }` (omitted when `None`), plus
     effective `required: true` when conditionally required.
   - Ensure capture create, dry-run, and update paths enforce `record_rule_mismatch`,
     conditional missing fields (fixing the `status:: to_write` → missing `role` dry-run
     blind spot), source-change cascade, and `record_rule_locked`.
2. Update `src/native/capture_complete/records.rs` (and `capture_complete/model.rs` as
   needed):
   - Evaluate the hypothetical draft after each choice candidate via `records/rules.rs`
     before computing `continuation` (`remaining_missing`).
   - Prioritize unresolved controlling choice fields ahead of targets controlled by
     their `always_sets` or `set` rules in `next_missing_field` and `-F`.
   - Attach additive rule gloss metadata on choice completion candidates so clients (Mac
     Capture, CLI) can preview `→ <value>` and `✦ <field>`.
3. Extend `src/native/albums/update/` (`protocol.rs`, `ops.rs`, `plan.rs`, `spans.rs`,
   `run.rs`):
   - Support `"rules"` in `choice.add` / `choice.set` (with `null` / unset clearing
     rules) and `"always_sets"` in `field.add` / `field.set` (with `null` / empty /
     unset clearing `always_sets`).
   - Emit exact `RestoreSpan` inverse ops so Undo restores prior bytes cleanly.
   - Enforce referential guards: refuse `field.remove` (`field_referenced_by_rule`),
     `choice.remove` (`choice_referenced_by_rule`), numeric `min`/`max` changes
     invalidating a `set` literal, `list: true` on a rule source, and `require`
     targeting an already `required: true` field (`album_rule_require_already_required`)
     unless the same envelope updates/clears the referencing rule.
   - Compute and include dry-run record impact (`newly_invalid` count of existing
     records that would fail `records check` under the proposed rules) in preview output
     without mutating record files.
4. Extract a shared album capability constant used by both `src/native/albums/report.rs`
   and `src/native/albums/sync.rs` and add `"album_choice_rules_v1"`.
5. Add capture parse, capture complete, capture execute, and album update
   round-trip/Undo/refusal tests. Run `scripts/dev/bench_capture` before and after to
   confirm zero latency regression
   (`decisions:capture-keystrokes-have-latency-budgets`).

**Verification:**

- `just check` passes cleanly.
- `scripts/dev/bench_capture` shows no keystroke-lane regression.

---

### Phase 3: `root-albums-area-field-and-identity`

- **Repository:** `bob-cli`
- **Size:** `medium`
- **Depends on:** `choice-rules-capture-and-album-ops`

**Objective:** Implement `FieldKind::Area` (`values: area`), root-album
`parent: "[[root]]"` identity and invariants, `bob albums create root <stem>`, `area`
update locks, and hierarchical area completion in capture and shell completion.

**Tasks:**

1. Extend `src/native/records/schema.rs`:
   - Add `FieldKind::Area` (`values: area`, `kind_name() == "area"`,
     `PropertyStorageKind::String`, canonical `"[[stem]]"` wikilink normalization).
   - Forbid `default:` on `FieldKind::Area` fields.
   - Include `FieldKind::Area` in `schema_json`, `album_schema_fingerprint`, and
     `render_album_record_schema` (also emitting `description` in
     `render_album_record_schema` so scaffolded `area` fields carry their required
     sentence per `decisions:album-fields-carry-descriptions`).
2. Wire `AreaGraph` + `!is_inbox_note` validation:
   - Load `VaultSnapshot::load_read_only` + `build_area_graph` lazily **only** when a
     schema actually contains a `FieldKind::Area` field (zero overhead on ordinary tasks
     and non-root albums per `decisions:capture-keystrokes-have-latency-budgets`).
   - Validate `FieldKind::Area` values in `records/plan.rs`, `records/update_batch.rs`,
     `records/check.rs`, and `albums/registry.rs` (`rules.set` literals →
     `album_rule_area_missing`): must resolve to a live `LiteKind::Area` note with
     `!is_inbox_note`; refuse inbox notes with `record_area_inbox_forbidden` and
     non-areas with `<stem> is a <kind> — pick an area`.
3. Update `src/native/albums/registry.rs`:
   - Accept exact vault root (`vault_root::is_vault_root_path`, never nested
     `*/root.md`) in `analyze_direct_parent` with `parent_kind = Some("root")`,
     `owner = Some("root")`, `root = None`, and clean breadcrumb.
   - Enforce `album_root_needs_area` (`parent` resolves to `root.md` without scalar
     `required: true`, `list: false` `area: { values: area }`) and, under
     `area_field_root_only = strict_root_only`, `album_area_needs_root` (non-root album
     declaring `values: area`) in **both** `AlbumRegistry::from_snapshot` and bounded
     `resolve_route_head`.
4. Update `src/native/albums/create.rs`, `create_run.rs`, and `albums/cli.rs`:
   - Allow `root` as `<parent>` in `bob albums create root <stem>` (resolving strictly
     to `root.md`, bypassing the area/project owner catalog-row requirement since
     `root.md` stores no `## Albums` catalog, and scaffolding a described required
     `area: { values: area }` field plus `<stem>.base` in one guarded transaction).
5. Update `src/native/albums/update/` (`protocol.rs`, `ops.rs`, `plan.rs`):
   - Lock the `area` field against removal, making optional, or setting `list: true`
     while `parent` is `root.md` (`root_album_area_locked`).
   - Ensure `field.add` validates `kind == "area"` against the active
     `area_field_root_only` policy.
6. Update completion:
   - `src/native/capture_complete/records.rs`: complete `FieldKind::Area` values in
     canonical order — top-level life areas in `root.md` forest order first, then
     non-inbox nested sub-areas in `AreaGraph` outline pre-order with breadcrumb
     (`Love › Fun`), hue metadata, summary, and album usage counts, filterable by stem,
     title, alias, or breadcrumb.
   - `src/native/completion/providers.rs`: add a `FieldKind::Area` arm inside
     `record_sets()` (`Kind::RecordSet`) and add `"root"` (`"vault root (root album)"`)
     inside `album_parents()` (`Kind::AlbumParent`).
7. Add tests for `FieldKind::Area` validation, inbox refusal, root-album biconditional
   in both full-snapshot and bounded `resolve_route_head`, `bob albums create root`,
   `root_album_area_locked`, and hierarchical completion.

**Verification:**

- `just check` passes cleanly.
- `scripts/dev/bench_capture` confirms zero regression on non-root and root capture
  lanes.

---

### Phase 4: `root-albums-walk-slices-and-probes`

- **Repository:** `bob-cli`
- **Size:** `medium`
- **Depends on:** `root-albums-area-field-and-identity`

**Objective:** Implement automatic `area` walk grouping and `walk_by: false`, per-area
`slices[]` in `bob albums list -f json`, CLI Root grouping + `-a/--area` filtering,
capability flags, and `bob-host-currency` probes.

**Tasks:**

1. Extend `walk_by` semantics (`src/native/albums/mod.rs`, `walk.rs`, `grouping.rs`,
   `update/protocol.rs`, `update/ops.rs`, `update/plan.rs`, `records/show.rs`):
   - Represent authored `walk_by` as `Field(String) | Disabled | Absent | Invalid`
     (`walk_by: false` → `Disabled`; `walk_by: true` → `album_walk_by_invalid`).
   - Resolve effective walk: authored `<field>` (single-value `Choices` or scalar
     `FieldKind::Area`) → `origin = "authored"`; `walk_by: false` → `effective = None`,
     `origin = "disabled"`; absent → `Some("area")` (`origin = "root_default"`) on a
     root album, else `None` (`origin = "none"`). Never write implicit `walk_by: area`
     to YAML.
   - Extend `walk_by.set` in `albums/update/` to accept `field: string | false | null`
     with exact `RestoreSpan` Undo, and bind `Disabled` distinctly from `Absent` in
     `schema_fingerprint`.
   - Extend `walk::project_walk` to group `FieldKind::Area` records in canonical
     `AreaGraph` outline pre-order (omitting empty areas, placing unresolved/missing
     links last under `⚠️ Needs area`, sorting by title then path inside each area)
     while keeping stored walk lines (`‹ · ↑ · ›`), `[!records]` index grouping
     (`index_group_by` / auto-`status`), and `tracks:` (under default
     `root_album_area_tracks = choices_only_tracks`) independent.
   - Apply the `root_album_area_tracks` decision in `src/native/albums/tracks.rs` /
     `tracks_sync.rs` if `generate_area_tracks` is chosen.
2. Ensure `src/native/albums/catalog.rs` never plans a `## Albums` region for `root.md`
   and never writes record-dependent root-album rows into area notes.
3. Extend `src/native/albums/report.rs` & `sync.rs`:
   - Emit additive fields on `AlbumReportEntry` JSON: `root_album: bool`,
     `walk_by_effective`, `walk_by_origin`, `needs_area: usize`, and
     `slices: [{ area_path, area_stem, area_title, count, last_record, lead, first_record_path }]`
     (direct area only, `count > 0`, `sum(slice.count) + needs_area == records`, `lead`
     scoped strictly to that area's slice with `{ value, label, count, peek }`,
     `first_record_path` in effective walk order).
   - Add `"album_area_field_v1"` and `"root_albums_v1"` to the shared album capabilities
     list.
4. Update `src/native/albums/cli.rs`, `output.rs`, and `src/native/completion/`
   (`kinds.rs`, `providers.rs`):
   - Render a **Root** group in `bob albums list` human output (showing root albums
     cleanly rather than under `"invalid / unowned"`).
   - Keep `-r / --root <root>` structural; add `-a / --area <area>` (sorted
     alphabetically per `cli_rules.md`, backed by new `Kind::AreaNote` in
     `completion/kinds.rs` + `providers.rs`) to display owned albums plus root-album
     slices for that area.
   - Run `BOB_UPDATE_GOLDENS=1 cargo test --test cli docs_reference` so CLI reference
     goldens stay in sync.
5. Extend `scripts/dev/bob-host-currency` and `scripts/dev/test_bob_host_currency.py`:
   - Add two read-only throwaway-vault probes: `choice-field-rules` (verifies
     `bob albums check` / `bob capture-parse` accepts `rules: { set, require }` and
     `always_sets` cleanly) and `root-albums` (verifies `bob albums list -f json`
     reports a `parent: "[[root]]"` album with `values: area`, `root_album: true`,
     `walk_by_effective: "area"`, and `slices[]`).
   - Add offline tests in `scripts/dev/test_bob_host_currency.py`.

**Verification:**

- `just check` and `just check-scripts` pass cleanly.

---

### Phase 5: `plugins-schema-and-record-cards`

- **Repository:** `bob-plugins` (open via `/sase_repo`)
- **Size:** `medium`
- **Depends on:** `root-albums-walk-slices-and-probes`

**Objective:** Add capability-gated choice-field rule authoring/display, `area` field
support, 1-digit life-area picker, rule glosses/cascade/locked-row/require-stage UX, and
`area` walk-group support to `bob-ledger-tools` Schema Card and Record Card.

**Tasks:**

1. **Album Schema Card (`plugins/bob-ledger-tools/src/241w*`, `241x*`, `241y*`,
   `241yg*`, plus new modular fragments keeping every fragment ≤ 1000 lines):**
   - Capability-gate on `album_choice_rules_v1`, `album_area_field_v1`,
     `root_albums_v1`.
   - Browse mode: render compact inline rule pills on choice rows (`→ ● Dev`,
     `✦ Placement`), `Always sets: Area` badge on fields with `always_sets`, `area`
     field kind display (locked indicator on root albums), and
     `Walk by: Area (root default)` / `Walk by: Flat (disabled)` indicator.
   - Extend `241yg-plugin-album-schema-walk-by.js` (`w`) so scalar `area` fields are
     eligible walk targets and root albums can toggle between explicit field,
     `walk_by: false` (flat), and `null` (root default `area`).
   - Add compact **When selected** rule builder accessible inside Add Choice (`c`), Edit
     Choice (`Enter`), and browse hotkey `r` (verified unused): pick `Set value` or
     `Require field`, pick an eligible target field by digit (`1`–`9`), use the target
     field's native typed picker (including 1-digit `Area` picker) for `Set value`, and
     auto-include the target picker step during Add Choice whenever `always_sets` is
     active on the field (one Save, one Undo).
   - Add `always_sets` editor control on single-value `Choices` fields (honoring
     `decisions:card-editors-cover-authored-type-fields`).
   - Show dry-run `N existing records would need review` consequence line before Save
     when a rule edit affects populated choices, without mutating records. Preserve
     `Esc` / `q` / `Ctrl+[` back-out parity (`decisions:q-and-ctrl-bracket-mirror-esc`).
2. **Record Card & Record Walk (`plugins/bob-ledger-tools/src/242n*`–`242t*`,
   `242va*`):**
   - Add 1-digit life-area picker for `kind === "area"` fields: top-level life areas
     (`1`–`6` in `root.md` forest order) with area hue dots, titles, summaries, and
     album usage counts, plus filterable non-inbox sub-areas with breadcrumbs
     (`Love › Fun`).
   - Render compact right-aligned rule glosses on choice rows (`📎 Paperclip  → ● Dev`,
     `📎 Fold  ✦ Placement`).
   - Selecting a choice with a `set` rule previews and commits both fields atomically
     (`Topic → Paperclip · Area → Dev`) with single-step Undo (`u`).
   - Render rule-locked target rows with a muted `from <Choice>` badge; pressing `Enter`
     on a locked target jumps focus to the controlling choice field with an inline
     explanation instead of opening a dead-end input.
   - Selecting a choice whose `require` target is currently empty transitions inline
     into that target's stage in the same sheet (generalizing
     `242sb-plugin-record-card-beats.js`'s `fold → host` multi-step flow) and saves
     once.
   - Update `242t-plugin-record-walk-model.js` to accept `field.kind === "area"`
     (consuming Bob's `walk.groups` order instead of rejecting non-`choices` fields at
     line 67) and tint `242va-plugin-record-walk-group-rail.js` with the area's hue
     while preserving stored walk line bytes.
3. Add unit tests under `bob-plugins` covering Schema Card rule builder / `always_sets`
   / `walk_by` root-default & false, Record Card area picker / cascade / locked-row jump
   / inline `require` stage, and `area` walk model.
4. Build, verify, and deploy: `npm run build`, `npm test`, and `bob plugins sync`.

**Verification:**

- `npm run build:check` and `npm test` pass in `bob-plugins`.
- `bob plugins sync` succeeds cleanly.

---

### Phase 6: `plugins-area-cabinet-and-docs`

- **Repository:** `bob-plugins` (open via `/sase_repo`)
- **Size:** `medium`
- **Depends on:** `plugins-schema-and-record-cards`

**Objective:** Paint render-time `🌳 ROOT` album slices in Area Card Albums cabinets
(including areas with zero owned albums), verify Root Card `Branches` behavior, embed
the host-currency plugin marker, and update plugin reference docs.

**Tasks:**

1. **Area Card Albums Cabinet
   (`plugins/bob-ledger-tools/src/241al-plugin-cabinet-host-catalogs.js`,
   `241o-plugin-album-catalog-model.js`, `241p-plugin-album-catalog-dom.js`,
   `241l`/`241m` data models, CSS):**
   - Index root-album `slices[]` by normalized `area_path` in the album report data
     model (`241l`/`241o`), keeping cold-report behavior honest (omit slice rows rather
     than painting fake zeros).
   - Update `241al-plugin-cabinet-host-catalogs.js` so Area Cards mount the **Albums**
     cabinet whenever `ownedCount + sliceCount > 0`, including areas with zero
     structurally owned albums and no stored `## Albums` section (e.g., `gtd.md`), while
     omitting zero-count slices.
   - Update the cabinet summary header (e.g. `3 albums · 2 root` or `2 root albums` when
     owned = 0).
   - Render owned album rows (from the absorbed `[!albums]` callout, untouched per
     `decisions:cabinets-absorb-catalogs-at-render-time`), a quiet divider when both
     owned and root slices are present, and `🌳 ROOT` slice rows:
     - Album's own emoji + title + quiet outlined `🌳 ROOT` badge.
     - Area-hued tabular local count + muted total denominator (`11 in Dev / 15`) with
       accessible label (`"Podcasts, root album, 11 records in Dev of 15 total"`).
     - Slice-scoped lead group chip, 3-record hover/focus peek, and slice-scoped age
       chip.
     - Clicking the album title opens the album note; clicking the local count or lead
       chip opens `slice.first_record_path`.
2. **Root Card Branches verification (`241td-plugin-cabinet-branches.js`):**
   - Add a unit test verifying that a `type: "[[album]]"` note with `parent: "[[root]]"`
     appears automatically in the Root Card's `Branches` cabinet (even with 0 records)
     and never requests a stored `root.md` catalog.
3. **Host-currency bundle marker:**
   - Embed stable comment marker `bob-choice-rules-root-albums-v1` in `bob-ledger-tools`
     source (following `249za-plugin-root-card-model.js`'s `bob-areas-vault-root-v1`
     convention) so
     `scripts/dev/bob-host-currency --plugin bob-ledger-tools=bob-choice-rules-root-albums-v1`
     verifies deployment across hosts.
4. **Plugin documentation (`bob-plugins/docs/`):**
   - Update `docs/albums.md`, `docs/record-card.md`, `docs/area-and-project-cards.md`,
     and `docs/root-card.md` (covering `r` Schema Card rule builder, `always_sets`,
     `area` picker, `🌳 ROOT` Area Card slices, automatic `area` walk, and Root Card
     `Branches`).
5. Run `npm run build`, `npm test`, `npm run docs:check`, and deploy via
   `bob plugins sync`.

**Verification:**

- `npm run build:check`, `npm test`, and `npm run docs:check` pass in `bob-plugins`.
- `bob plugins sync` deploys `bob-ledger-tools` with marker
  `bob-choice-rules-root-albums-v1` present in the built bundle.

---

### Phase 7: `mac-capture-rules-and-area-ui`

- **Repository:** `bob-mac-capture` (open via `/sase_repo`)
- **Size:** `medium`
- **Depends on:** `root-albums-walk-slices-and-probes`

**Objective:** Decode and present rule-filled fields (`source == "rule"`, `rule_by`),
conditional requirements, and `FieldKind::Area` candidates in Bob Mac Capture under its
thin-client and latency-budget contracts.

**Tasks:**

1. Update `Sources/CaptureCore/CaptureRecordPresentation.swift` (and completion
   candidate models):
   - Tolerantly decode (`decodeIfPresent`) additive
     `rule_by: { field, field_label, choice, choice_label }` on `CaptureRecordField` and
     additive rule gloss / area hue + breadcrumb metadata on
     `CaptureCompletionCandidate`.
   - Keep `CaptureRecordField.state` decoding backward-compatible
     (`"set" | "default" | "missing" | "invalid" | "none"`).
   - Expose presentation helpers for `from <Choice>` attribution on `source == "rule"`
     rows and conditional-requirement hints when `required && source == "rule"`.
2. Update `Sources/BobMacCapture/RecordCardView.swift` (and `CapturePanelView.swift` /
   `CapturePanelModel.swift` as needed):
   - Render rule-filled rows cleanly (e.g., `● Dev · from Paperclip`),
     conditional-requirement cues, choice rule glosses (`→ Dev`, `✦ Placement`), and
     area candidate hue dots + breadcrumbs (`Love › Fun`).
   - Honor `Esc` / `q` / `Ctrl+[` panel rules
     (`decisions:q-and-ctrl-bracket-mirror-esc`) and zero grammar logic in Swift
     (`decisions:mac-capture-is-a-thin-client`).
3. Update `Scripts/generate-record-fixtures.sh` / committed JSON fixtures and add
   `CaptureCoreTests` unit tests covering tolerant decoding (old `bob` omitting
   `rule_by`, new `bob` supplying `source: "rule"` and `area` candidates).
4. Follow `bob-mac-capture/AGENTS.md` verification strictly:
   - Run `just portable-check`.
   - Scratch-compile on the Mac (`bundle.sh` + `just typecheck-tests`) if reachable
     (removing the scratch copy afterward; never touch Bryan's checkout or run
     `just install`).
   - Run `Scripts/capture-perf-report` and verify keystroke-lane p95 budgets
     (`decisions:capture-keystrokes-have-latency-budgets`).
   - Run `Scripts/macos-ci-check` before landing and watch the exact-SHA macOS GitHub
     Actions run to green via `/sase_monitor` after push.

**Verification:**

- `just portable-check`, `Scripts/capture-perf-report`, `Scripts/macos-ci-check`, and
  exact-SHA macOS GitHub Actions run are green.

---

### Phase 8: `cli-docs-and-memory`

- **Repository:** `bob-cli`
- **Size:** `small`
- **Depends on:** `root-albums-walk-slices-and-probes`, `plugins-area-cabinet-and-docs`,
  `mac-capture-rules-and-area-ui`

**Objective:** Update `bob-cli` behavior contracts and CLI documentation, regenerate
site indexes and memory pages, and apply any approved SASE memory decisions.

**Tasks:**

1. Update `bob-cli` documentation following the project's documentation rules:
   - `docs/records.md`: document choice-field rules (`rules: { set, require }`,
     `always_sets`, static invariants, create/capture/update/check semantics),
     `FieldKind::Area` (`values: area`), Root Albums (`parent: "[[root]]"`
     biconditional, `bob albums create root`, `walk_by: false` & automatic `area` walk,
     `bob albums list --area`, JSON `slices[]` & `walk_by_effective` / `walk_by_origin`,
     capabilities `album_choice_rules_v1`, `album_area_field_v1`, `root_albums_v1`).
   - `docs/capture.md`: document rule-filled fields, conditional required prompts, and
     `values: area` completion.
   - `docs/areas.md`: note render-time root-album slices in Area Cards with zero writes
     to stored area notes.
2. Apply only the approved memory decisions via `/sase_memory_write` and run
   `sase memory init` to republish `AGENTS.md`, provider shims, and memory README:
   - > [!decision] memory_glossary_root_album Create the `glossary:root-album` strand
     > defining **Root Album** (`root album`) with `[[album-note]]`, `[[record-note]]`,
     > `[[area-note]]`, `[[area-card]]`, `[[cabinet]]`, and `[[root-parent]]` links,
     > matching the report's proposed strand.
   - > [!decision] memory_glossary_album_note Update the `glossary:album-note` strand so
     > its `parent` sentence covers an area, project, or the vault root (`root.md` —
     > linking `[[root-album]]`), and briefly notes choice rules (`rules` /
     > `always_sets`).
   - > [!decision] memory_decision_records Create `decisions:album-choice-field-rules`
     > (recording `rules: { set, require }` + `always_sets`, materialized YAML, and
     > capture-vs-update cascade/lock semantics) and
     > `decisions:root-albums-hang-from-vault-root` (recording `parent: "[[root]]"` ⇔
     > required scalar `values: area`, render-time Area Card slices, Root Card
     > `Branches`, and automatic `area` walk), citing
     > `research:202612/choice_field_rules_and_root_albums/choice_field_rules_and_root_albums__final.md`
     > and the landing commits.
   - For any unapproved memory decision turned off by default with no human review,
     record a `PROPOSED FOLLOW-UP:` note on the phase bead per `/sase_memory_write`.
3. Run `just docs-gen` (rebuilds CLI reference goldens, generated glossary/memory pages,
   and mounted plugin inventory) and `just docs-check`.

**Verification:**

- `just docs-check` and `just check` pass cleanly in `bob-cli`.

---

## Follow-Up (Post-Rollout): Host-Currency Gate & Live Vault Migrations

Do **not** execute live vault schema edits inside this epic. Once this epic's `bob-cli`
commits have rolled out to `apollo`, `athena`, and Mac (via `just install` or the daily
release train) and `bob-ledger-tools` is synced, propose and run one guarded follow-up
tale (embedding the two migration-specific open questions from the report as that tale's
`decisions:`):

1. **Host-currency gate (must exit 0 before editing any file in `~/bob/`):**
   ```bash
   scripts/dev/bob-host-currency \
     --probe choice-field-rules \
     --probe root-albums \
     --plugin bob-ledger-tools=bob-choice-rules-root-albums-v1
   ```
2. **Migration A (`~/bob/sase_blog_zettel.md`):** Add
   `status.to_write → require: [role]`, `status.placed → require: [role, placement]`,
   and `role.fold → require: [placement]` via `bob albums update sase_blog_zettel`;
   verify `bob records check sase_blog_zettel` reports 0 errors/warnings across all 76
   live zettels.
3. **Migration B (`~/bob/question.md`, 0 records):** Apply `parent: "[[root]]"`,
   required `area: { values: area }`, and `topic` with `paperclip`
   (`label: "📎 Paperclip"`, `rules: { set: { area: "[[dev]]" } }`) replacing the 7
   unused area choices. Report open question 1 (recommended default): keep
   `topic: required: true`, `always_sets: [area]`, and `walk_by: topic` (alternative:
   make `topic` optional and omit `walk_by` for the automatic `area` walk). Run
   `bob albums sync` to remove `question` from `dev.md`'s stored `[!albums]`, prune the
   7 unused `question/tracks/topic/{body,cash,dev,gtd,ideas,job,love}.md` files, and
   mint `question/tracks/topic/paperclip.md`.
4. **Migration C (`~/bob/podcasts.md`, 15 live records):** Atomically stage
   `parent: "[[root]]"`, required `area: { values: area }` (leaving `walk_by` absent for
   the automatic `area` walk and preserving
   `category: { required: true, suggest: true }`), and backfill `area` across all 15
   live records (`dev`: `ai_daily_brief`, `corepy`, `java_pub_house`, `practical_ai`,
   `programming_throwdown`, `python_bytes`, `talk_python`, `techmeme`, `the_changelog`,
   `the_stackoverflow_podcast`, `twit`; `gtd`: `gtd_podcast`, `productivity_cast`;
   `fun`: `the_pete_and_sebastian_show`; plus `ted_radio_hour` — report open question 2,
   recommended default `"[[fun]]"`, alternatives `"[[dev]]"` or `"[[love]]"`), then run
   `bob albums sync`, `bob albums check`, and `bob records check`.
