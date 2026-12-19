---
tier: tale
size: medium
title:
  Finish Choice-Field Rules and Root Albums cross-repo defects and close bob-cli-10v
goal:
  Fix the remaining cross-repo contract and UI defects uncovered during bob-cli-10v land
  verification in bob-plugins and bob-mac-capture, verify both repositories (including
  pre-commit macOS CI), deploy bob-ledger-tools, and close out epic bob-cli-10v.
proposed_by: bbugyi200.apollo.bob-cli-10v.land
proposed_with: agy/gemini-4-neon-xhigh
bead: bob-cli-10v
status: done
---

- **PARENT:**
  [202612/choice_field_rules_and_root_albums.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/choice_field_rules_and_root_albums.md)
- **BEAD:**
  [bob-cli-10v](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-10v/README.md)
- **AGENTS:**
  - [bbugyi200.apollo.bob-cli-10v.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-10v.land.md)
- **COMMITS:**
  - [4bc50ed](https://github.com/bobs-org/bob-plugins/commit/4bc50ed518b5e7367c2fccc8f6b40bc606f18a21)
    — fix(ledger-tools): omit empty choice-rule ops and match real areas JSON

# Finish Choice-Field Rules and Root Albums (`bob-cli-10v` Closeout)

Land verification of epic `bob-cli-10v` confirmed that `bob-cli` phases 1–4 and 8
(schema rules, evaluator, capture/completion, `FieldKind::Area`, root-album
biconditional under `strict_root_only`, `choices_only_tracks`, automatic `area` walks,
`slices[]`, `--area` filtering, host-currency probes, docs, and authorized memory
strands) and `bob-plugins` phase 6 (Area Card `🌳 ROOT` slices, Root Card `Branches`,
marker `bob-choice-rules-root-albums-v1`, plugin docs) are complete and aligned.

However, cross-repo code audit uncovered five real defects caused by `bob-cli-10v.5` and
`bob-cli-10v.7` that break real-vault behavior and must be resolved before closing
`bob-cli-10v`:

1. **Schema Card rule ops emit empty `set: {}` / `require: []`, rejected by
   `bob albums update` (`bob-plugins`, `bob-cli-10v.5`):** `albumSchemaRuleOps` in
   `plugins/bob-ledger-tools/src/241yz-plugin-album-choice-rules.js` always returns
   `{ set, require }`, even for set-only (`require: []`) or require-only (`set: {}`)
   rules. `bob-cli` (`src/native/records/schema.rs`) rejects empty `rules.set` and empty
   `rules.require` with `album_rule_invalid`, so every set-only or require-only rule
   edit from the Schema Card fails on apply.
2. **Area picker models mismatch real `bob areas list -f json` (`bob-plugins`,
   `bob-cli-10v.5`):** Both `albumSchemaRuleAreaChoices` (`241yz`) and
   `recordCardAreaChoices` (`242x`) assume `area.link` is already bracketed
   (`"[[dev]]"`) and top-level life areas have `depth === 0`. In real
   `bob areas list -f json` (`src/native/areas/graph.rs`), `area.link` is bare (`"dev"`,
   no `[[...]]`) and top-level life areas (direct children of `root.md`) have `depth: 1`
   (sub-areas `depth >= 2`, unplaced areas `depth: null`). Because `Number(null) === 0`
   in JS, only unplaced areas enter `roots`, real top-level areas fall into `children`
   interleaved with sub-areas, and bare `"dev"` fails to match `"[[dev]]"` in Schema
   Card `<select>` values, Schema Card browse pills, and Record Card rule glosses.
3. **Schema Card async browse repaint, Record Card locked-row label, and sub-area
   breadcrumbs (`bob-plugins`, `bob-cli-10v.5`):**
   - `241yz` repaints only `"stage"` after async `apiAreasReport` resolves, leaving
     browse-mode choice rule pills displaying raw `[[dev]]` until a stage opens.
   - `242o-plugin-record-card-dom.js` renders `` `from ${target.ruleBy.label}` `` (field
     name, e.g. `from Status`) instead of `` `from ${target.ruleBy.choice}` `` (choice
     label, e.g. `from Working`, matching the epic spec and Mac Capture).
   - `242o-plugin-record-card-dom.js` hides sub-area breadcrumbs (`ancestorLabels`)
     whenever the filter box is empty, even though nested sub-areas are listed flat
     below top-level life areas in the area picker.
   - Pressing `r` on a choice with zero existing rules targets missing `"ruleMode0"`
     instead of focusing the rule-add control (or seeding a row), and clicking
     `+ Add rule` does not trigger a dry-run preview.
4. **Root-album area walk rail/group row has no area hue tint (`bob-plugins`,
   `bob-cli-10v.5`):** On a root-album record (`parent: "[[podcasts]]"`, `podcasts.md`
   with `parent: "[[root]]"`, `area: "[[dev]]"`), `notebookHostHueName` walks `parent`
   to `root.md` and returns `null`. Neither `242t` nor `242va` resolves the record's
   `area` field hue, so the walk rail and group row stay untinted instead of adopting
   the area's hue while preserving stored walk line bytes.
5. **Rule-filled required fields falsely show an orange `required` badge in Bob Mac
   Capture (`bob-mac-capture`, `bob-cli-10v.7`):**
   `CaptureRecordRow.isConditionallyRequired` in
   `Sources/CaptureCore/CaptureRecordPresentation.swift` checks
   `isRuleFilled && required` without checking `state == "missing"`. Any field that is
   already filled by `rules.set` and happens to be `required: true` in the schema (such
   as `area` on every root album, or `category` in
   `Tests/Fixtures/record-parse-rule-filled.json`) renders both `from <Choice>` and an
   orange `required` pill; conversely, a missing `rules.require` row reads
   `"Filled by rule from <Choice>"` in VoiceOver.

All non-epic follow-up items from `bob-cli-10v`'s phases have already been triaged by
the land agent (recorded on `bob-cli-10v`: `bob-cli-10v.4` declined as already fixed by
`bob-cli-10y`; `bob-cli-10z`, `bob-cli-110`, and `bob-cli-111` created and marked
ready).

## Governing Decisions

- `decisions:album-choice-field-rules`
- `decisions:root-albums-hang-from-vault-root`
- `decisions:card-editors-cover-authored-type-fields`
- `decisions:areas-hang-from-the-vault-root`
- `decisions:vault-root-is-path-canonical`
- `decisions:mac-capture-is-a-thin-client`
- `decisions:capture-keystrokes-have-latency-budgets`
- `decisions:q-and-ctrl-bracket-mirror-esc`
- `decisions:bob-cli-releases-ride-a-daily-train`

## Implementation Steps

### 1. Fix `bob-plugins` (`bob-ledger-tools`) choice-rule ops, area picker, and area walk hue

Open `bob-plugins` with
`sase repo open bob-plugins -r "Fix bob-cli-10v Schema/Record Card and area walk defects"`
and read its `AGENTS.md` before editing. Keep every hand-edited fragment under
`plugins/bob-ledger-tools/src/` at or below 1000 lines.

1. **Omit empty `set` / `require` keys in Schema Card rule ops
   (`plugins/bob-ledger-tools/src/241yz-plugin-album-choice-rules.js`):**
   - Update `albumSchemaRuleOps` and `albumSchemaRuleCanonical` so `set` is included
     only when non-empty and `require` is included only when non-empty (returning `null`
     when both are empty).
   - When `rule-add` adds a new row, call `this.schemaQueueStagePreview(false)` so
     dry-run preview refreshes immediately.
   - When `r` opens a choice with zero existing rules (and eligible target fields
     exist), focus `[data-schema-action="rule-add"]` or seed a rule row so the user
     lands directly in the rule builder rather than an absent `ruleMode0`.
   - When async `apiAreasReport` resolves inside `onOpenRuleAreas`, repaint both browse
     body and stage (`this.paintSchemaCard?.()`) so browse-mode choice pills resolve
     `[[dev]]` to `Dev` immediately.
2. **Match real `bob areas list -f json` shape in both area pickers
   (`241yz-plugin-album-choice-rules.js` and `242x-plugin-record-card-area-rules.js`):**
   - Normalize area values to canonical wikilinks: wrap bare `area.link` (or
     `area.stem`) as `` `[[${raw}]]` `` when not already bracketed (`[[...]]`).
   - Identify top-level life areas strictly by
     `Number.isInteger(area?.depth) && area.depth === 1` (never
     `Number(area.depth) === 0`, which conflates `depth: null` unplaced areas with
     roots), nested sub-areas by `Number.isInteger(area?.depth) && area.depth > 1`, and
     any non-inbox unplaced areas (`area?.depth == null`) last.
   - Preserve `[...roots, ...children, ...unplaced]` ordering in **both**
     `recordCardAreaChoices` (`242x`) and `albumSchemaRuleAreaChoices` (`241yz`),
     keeping `inbox.md` and all inbox descendants excluded.
3. **Fix Record Card locked-row attribution and sub-area breadcrumbs
   (`242o-plugin-record-card-dom.js`):**
   - Render `` `from ${target.ruleBy.choice || target.ruleBy.label}` `` on
     `.bob-record-card-rule-lock` (and mirror in `aria-label` when helpful) so locked
     rows show the controlling choice (e.g. `from Working` / `from Paperclip`).
   - Show `choice.ancestorLabels` breadcrumbs on area choices (`Boolean(choice.hue)`)
     even when `filtering` is false so nested sub-areas listed below top-level areas
     always carry their `Love › Fun` context.
4. **Tint area-walked Record Walk rail and group row with the record's area hue
   (`242t-plugin-record-walk-model.js`, `242u-plugin-record-walk-rail-dom.js`,
   `242va-plugin-record-walk-group-rail.js`, `styles.css` as needed):**
   - In `recordWalkModel`, when the effective walk field has `kind === "area"` (or on a
     root album where `notebookHostHueName(path)` is empty and the record carries a
     scalar area link in `activeFrontmatter[group.field]`), resolve the area wikilink to
     its vault note via `pomodoroHomeResolveFile` and compute its hue via
     `notebookHostHueName` (keeping stored walk line bytes completely unchanged).
   - Expose that hue on `walk.group.hue` (and fallback `walk.album.hue`), carry
     `groupHue` on `recordWalkGroupRailFrom` + `recordWalkGroupRailSignature`, stamp
     `data-root-hue` on `.bob-record-walk-rail` (`242u`) and
     `.bob-record-walk-group-row` (`242va`) when present, and ensure
     `.bob-record-walk-group-row` inherits the tinted accent token cleanly.
5. **Update and strengthen `bob-plugins` unit tests:**
   - Update `scripts/test-ledger-tools-album-schema-card-shell.cjs` and
     `scripts/test-ledger-tools-record-card.cjs` to use the real
     `bob areas list -f json` shape (`link: "body"` without brackets,
     `parent: "root.md"`, `depth: 1` for top-level areas, `depth: 2` for sub-areas, plus
     an unplaced `depth: null` area verified to sort after rooted areas rather than as
     digit `1`).
   - Assert set-only `choice.add` / `choice.set` ops omit `require` completely, and
     require-only ops omit `set` completely (matching `bob albums update` validation).
   - Assert browse-mode Schema Card pills resolve `[[body]]` → `Body` after
     `apiAreasReport` settles, Record Card locked row displays `from Working`, and
     unfiltered area picker shows sub-area breadcrumbs.
   - Add a test in `scripts/test-ledger-tools-record-walk.cjs` (or group-rail test)
     verifying that an area-walked root-album record resolves the area hue onto the walk
     rail / group row while keeping canonical walk lines unchanged.
6. **Build, test, docs-check, and deploy `bob-plugins`:**
   - Run `npm run build`, `npm run build:check`, `npm test` (rerun any load-sensitive
     editor-CPU/perf test serially if host load spikes, per `bob-plugins` practice), and
     `npm run docs:check`.
   - Deploy via `bob plugins sync` (following `bob-plugins/AGENTS.md` and
     `docs/develop/deployment.md` if sync reports a prior deploy; never blindly pass
     `-F`). Confirm `bob-choice-rules-root-albums-v1` remains present in the built and
     deployed `bob-ledger-tools/main.js`.

### 2. Fix `bob-mac-capture` conditional-required pill and VoiceOver copy

Open `bob-mac-capture` with
`sase repo open bob-mac-capture -r "Fix rule-filled required pill and VoiceOver copy for bob-cli-10v"`
and read its `AGENTS.md` before editing.

1. **Distinguish rule-filled (`state == "set"`) vs conditionally required
   (`state == "missing"`) in `Sources/CaptureCore/CaptureRecordPresentation.swift`:**
   - Update `CaptureRecordRow.isConditionallyRequired` so it returns `true` only when
     `source == "rule" && required && state != "set"` (specifically `state == "missing"`
     or non-set rule-required state), NOT when the field is already filled
     (`state == "set"`).
   - Keep `ruleAttribution` returning `"from <Choice>"` for `source == "rule"` rows when
     `ruleBy` has a non-empty `displayChoice`.
2. **Fix VoiceOver accessibility copy in `Sources/BobMacCapture/RecordCardView.swift`:**
   - When `row.isConditionallyRequired` is true, label the attribution capsule
     `"Required by rule \(attribution)"` instead of `"Filled by rule \(attribution)"`,
     and avoid duplicating the orange `"required"` pill on already-filled `set` rows
     like `category` or root-album `area`.
   - Format only changed lines per `.swift-format`.
3. **Update `Tests/CaptureCoreTests/CaptureRecordTests.swift`:**
   - Assert directly against `record-parse-rule-filled.json` that `category`
     (`state == "set"`, `required == true`, `source == "rule"`) has
     `ruleAttribution == "from Liked"` and `isConditionallyRequired == false`, while
     `location` (`state == "missing"`, `required == true`, `source == "rule"`) has
     `ruleAttribution == "from Liked"` and `isConditionallyRequired == true`.
4. **Verify `bob-mac-capture` BEFORE epic closeout (no post-push wait):**
   - Run `just portable-check` (on `athena` if `swift` is unavailable locally).
   - Best-effort scratch-compile on `mac` (rsync without `.build`/`.git`, run
     `bundle.sh` and `just typecheck-tests`, then delete the scratch copy; never touch
     Bryan's checkout or run `just install`).
   - Run `Scripts/macos-ci-check` from `bob-mac-capture` (via `/sase_monitor` so it does
     not block the turn) and confirm the pre-commit macOS GitHub Actions run passes with
     exit 0 **before** closing `bob-cli-10v`. Because `Scripts/macos-ci-check` verifies
     the exact working tree on a throwaway `ci/precommit/*` branch before commit, epic
     closeout does not wait for this turn's final commit SHA or push.

### 3. Final Verification & Epic Closeout (`bob-cli-10v`)

After Steps 1 and 2 are complete and verified (including green `bob-plugins` tests/sync
and green `bob-mac-capture` `portable-check` + `Scripts/macos-ci-check`):

1. Run `just check` and `just docs-check` in `bob-cli` if any `bob-cli` file was touched
   (or confirm `bob-cli` remains clean on HEAD). Do not run `just check-full`.
2. Run `sase bead epic-symbols bob-cli-10v` and confirm no `--epic-symbol` entries
   remain (if any appear, resolve or re-key them per the Symvision epic-whitelist policy
   before closing).
3. Close epic `bob-cli-10v` normally (never pass `--force`):
   ```bash
   sase bead close bob-cli-10v --note "<concise summary of verified phases 1-8, cross-repo fixes in bob-plugins and bob-mac-capture, bob plugins sync, pre-commit macOS CI pass, and triaged follow-ups bob-cli-10z / bob-cli-110 / bob-cli-111>"
   ```
4. Run `just symvision` if the recipe exists in `Justfile` (note: currently absent in
   `bob-cli`; confirm clean if present).
5. Look up the epic plan file path via
   `sase bead read bob-cli-10v -r "Need epic plan file path to mark status done"` (at
   `sase/repos/plans/202612/choice_field_rules_and_root_albums.md`) and set
   `status: done` in its YAML frontmatter.
6. Confirm via `sase bead read bob-cli-10v` that `bob-cli-10v` has no `parent_bead` (it
   is a top-level epic, so no parent phase/task/plan closeout is needed).
7. Finish through `/sase_final`, declaring a `commit` decision for every modified
   repository (`bob-cli`, `bob-plugins`, `bob-mac-capture`) with valid Conventional
   Commit messages and `bead_action: "close"` on the primary repository when the tale's
   assigned bead is complete.
