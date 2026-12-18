---
tier: epic
title: Automatic task type expansion in Obsidian Task Card Type stage
goal: 'Obsidian''s Task Card Type stage expands configured task-type accelerators
  and unique configured-type prefixes cleanly in 0 ms using Bob''s catalog rules,
  while preserving Enter as the explicit commit gate before writing [type:: ...] and
  relocating live Pomodoro Task Links.

  '
decisions:
  input_expansion_mode:
    ask: Rewrite the search input on expansion, or keep the literal query with a side
      pill?
    choices:
      rewrite: Replace input with CLEAN via shadow-literal redirect, 1-key peel, and
        1-row confirmation
      side_pill: Keep literal query with a trailing -> CLEAN pill while selecting
        CLEAN at row 0
    default: rewrite
    why: Fulfills expansion at the caret, hides noisy rows, and handles cl, full-word,
      and peel cleanly
    answer: rewrite
  closed_vocab_new_type:
    ask: Suppress New type rows for unconfigured names in configured types vaults?
    default: true
    why: Matches Pomodoro pickers under decisions:pomodoro-names-are-configured-types
    answer: true
  non_expanding_selection:
    ask: Select the top ranked row on non-expanding multi-row or pasted queries?
    choices:
      first_row: Highlight row 0 when ranked rows match; leave empty state inert on
        Enter
      manual_arrow: Leave no row active until expansion proves one target or the user
        arrows down
    default: first_row
    why: Empty unmatched queries stay safe while multi-row menus keep standard Obsidian
      picker Enter
    answer: first_row
  top_anchor_modal:
    ask: Top-anchor the Task Card modal while the Type stage is open?
    default: true
    why: Prevents vertical input jump when visible rows collapse from ten to one
    answer: true
  memory_decision_record:
    ask: Record a new SASE decision strand for Task Card Type expansion?
    memory:
    - decisions:task-card-type-expands-configured-types
    default: false
    answer: false
phases:
- id: cli-type-expand-vectors
  title: Shared Rust type-expansion helpers and vectors
  depends_on: []
  size: small
  description: 'cli-type-expand-vectors: extract pure configured-type expansion and
    accelerator helpers out of capture_complete into pomodoro_themes, pin them with
    vectors.json tests, and handle the optional decision strand.'
- id: ledger-tools-type-expand-api
  title: Ledger Tools JS mirror, persisted cache, and api.themes helpers
  depends_on:
  - cli-type-expand-vectors
  size: medium
  description: 'ledger-tools-type-expand-api: decode accelerator in bob-ledger-tools,
    persist the last-good themes report, implement the vectors-pinned JS mirror, expose
    additive api.themes v1 methods, test, and sync.'
- id: nav-task-card-type-expansion
  title: Task Card Type-stage expansion, ranking, polish, and docs
  depends_on:
  - ledger-tools-type-expand-api
  size: medium
  description: 'nav-task-card-type-expansion: wire the Type-stage expansion state
    machine, single-pass identity ranker, closed-vocabulary New type gate, batch link
    summary, visual/ARIA polish, docs, tests, and sync.'
proposed_by: bbugyi200.apollo.research.9q.plan
proposed_with: agy/gemini-4-neon-xhigh
decided_by: reviewer
decided_via: tui
create_time: 2026-12-18 14:10:13
status: done
bead_id: bob-cli-10t
---

- **PROMPT:** [prompts/202612/obsidian_task_type_expansion.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/obsidian_task_type_expansion.md)
- **BEAD:** [bob-cli-10t](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-10t/README.md)

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                                                                 | Why                                                                                                                   |
| ------------ | ---------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| derives-from | [research:202612/obsidian_task_type_expansion/obsidian_task_type_expansion__final.md][1] | Consolidated design, catalog audit, and requirement adjustments for Obsidian Task Card Type-stage automatic expansion |

[1]:
  https://github.com/bobs-org/bob-cli--research/blob/HEAD/202612/obsidian_task_type_expansion/obsidian_task_type_expansion__final.md

<!-- sase:links:end -->

# Plan: Automatic Task Type Expansion in Obsidian Task Card Type Stage

Bring Bob's configured task-type shortcut contract (`capture.type_accelerators` plus
unique configured-type prefixes) to Obsidian's **Task Card -> Type stage** (`Space` ->
`t`) for single, Task Link, and counted batch targets, while keeping `Enter` as the
explicit commit gate before writing `[type:: ...]` and relocating live Pomodoro Task
Links.

**Research basis:**
`research:202612/obsidian_task_type_expansion/obsidian_task_type_expansion__final.md`
(target task `~/bob/bob.md#^automatic-task-type-expansion`, screencast
`~/bob/vid/20261218_095201.mp4`).

## Governing Decisions

- `decisions:type-accelerators-claim-one-letter`: `capture.type_accelerators` claims a
  single letter inside the type name (`c` -> `CHORE`, `l` -> `CLEAN`); a claimed letter
  beats competing prefixes and can never prefix-expand another type.
- `decisions:capture-expands-unique-type-prefixes`: unique configured-type prefix
  expansion, hidden-competitor blocking, reserved clock-tag/agent-tag guards,
  live-typing-only expansion (paste stays literal), and per-row shortest-prefix
  `accelerator` derivation.
- `decisions:capture-type-expansion-types-the-lead`: title leads belong only to new-task
  capture drafting, never to retyping an existing task in the Task Card.
- `decisions:theme-hide-is-recent-only`: hidden configured types still compete in prefix
  uniqueness, never expand, never claim a letter, and earn no accelerator underline.
- `decisions:pomodoro-names-are-configured-types`: configured `types:` vaults restrict
  user-authored names to the vocabulary (`navigationPomodoroMintableName` /
  `api.isVocabularyName`).
- `decisions:open-pomodoro-names-follow-task-links`: live-link relocation and open
  Pomodoro agreement run only on explicit commit (`Enter` / `Ctrl+D`), never during
  typing.
- `decisions:q-and-ctrl-bracket-mirror-esc`: `q` types normally in the focused Type
  filter `<input>`; `Escape` and `Ctrl+[` clear stage state and close without writing.
- `decisions:task-card-tags-toggle-catalog`: Task Card sub-stages share guarded commits,
  counted/link batch semantics, and `bob-ledger-tools` plugin-data snapshot persistence
  patterns.
- `decisions:bob-cli-releases-ride-a-daily-train`: zero `bob-cli` JSON or CLI contract
  break; never edit `Cargo.toml` versions or `CHANGELOG.md`. Installed
  `bob types list -a -f json` (`src/native/pomodoro_themes/cli.rs`) already emits
  `configured_themes[]`, `themes[].hidden`, and active `themes[].accelerator`.

## Verified Codebase Corrections vs. Research Report

Direct codebase verification surfaced five load-bearing details that this plan follows:

1. **Two byte-identical `vectors.json` files in `bob-plugins`:** The report named only
   `scripts/fixtures/pomodoro_themes/vectors.json`, but
   `scripts/test-ledger-tools-pomodoro-themes.cjs` explicitly asserts byte-for-byte
   equality between `scripts/fixtures/pomodoro_themes/vectors.json` and
   `plugins/bob-ledger-tools/scripts/fixtures/pomodoro_themes/vectors.json`. Phase 2
   updates both copies from `bob-cli`'s `tests/fixtures/pomodoro_themes/vectors.json`.
2. **1,000-line fragment ceiling in `bob-ledger-tools` as well as
   `bob-navigation-hotkeys`:** `bob-plugins/AGENTS.md` enforces `<= 1000` lines per
   hand-edited fragment. In `bob-ledger-tools`, `279-plugin-task-theme-api.js` is
   already **986 lines** and `279-plugin-pomodoro-themes.js` is **904 lines** (while
   `352-picker-task-card-theme-stage.js` is **974 lines**). New mirror, persistence,
   expansion, and modal helper code must live in dedicated sibling fragments registered
   in `fragments.json` and installed via `310-install-methods.js` /
   `460-install-picker-mixins.js` so no fragment exceeds 1,000 lines.
3. **`apiThemesSnapshot()` return shape:** Unlike `apiTaskTagsSnapshot()` (which returns
   `{ report, source, fetchedAt }`), `apiThemesSnapshot()` in
   `279-plugin-pomodoro-themes.js` returns a `ListReport` object directly. Persisted
   last-good snapshot restoration must preserve that direct `ListReport` return shape
   for all existing callers.
4. **Top-anchoring Obsidian's `.modal-container`:** Obsidian vertically centers modals
   on `.modal-container` (`align-items: center`), not on `.modal` alone. When
   `top_anchor_modal` is enabled, the Type stage toggles `bob-task-card-theme-stage` on
   **both** `this.containerEl` and `this.modalEl` (mirroring `setQuickRollPendingClass`
   in `457-picker-quick-roll.js`) and cleans it up in `clearTaskCardThemeStage`,
   `returnToTaskCard`, and `onClose`.
5. **Existing unit-test contracts on `taskCardThemeStageItem` and `.bob-cnp-hl`:**
   `scripts/test-navigation-task-card-theme-edit.cjs` asserts exact `deepEqual` on
   `taskCardThemeStageItem(row)` and `scripts/test-navigation-task-card-view.cjs`
   asserts `flattenText(byClass(rowFor("build"), "bob-cnp-hl")[0]) === "BUI"`. The
   single-pass ranker ranks strictly by identity fields without changing
   `taskCardThemeStageItem`'s unconfigured shape, and `.bob-cnp-acc` underline spans
   compose inside outer `.bob-cnp-hl` highlight spans so contiguous highlight text and
   `flattenText(pill)` remain intact.

## Requirement Adjustments (Adopted Baseline)

- **ADJ-1 (Bare canonical name + `#` tolerance):** Expand to canonical `CLEAN` (no `#`),
  because `[type:: CLEAN]` and `taskCardThemeCanonicalName` reject `#`. Strip at most
  one optional leading `#` during expansion and ranking (`#l` -> `CLEAN`).
- **ADJ-2 (Claimed accelerators + unique prefixes, no Capture leads):** Expand both
  explicit `capture.type_accelerators` (`c` -> `CHORE`, `l` -> `CLEAN`) and unique
  configured-type prefixes (`b`, `f`, `m`, `p`, `r`, `t`, `w`, plus multi-letter
  prefixes), obeying hidden competitors and reserved `clock_tags` / `agent_tags` guards.
  Never insert Capture title leads or block `Enter`.
- **ADJ-3 (Shadow-literal expansion state machine):** Under
  `input_expansion_mode = rewrite`, track a pure `{ armed, suppressedLiteral }` buffer
  on live single-char `keydown` (caret collapsed at end, no modifiers/repeat/IME),
  absorbing full-word typing, seamlessly redirecting `c` -> `CHORE` + `l` -> `CLEAN`,
  disarming cleanly on ambiguity/typo/paste/mid-caret edits, and peeling in one
  `Backspace` without re-expanding.
- **ADJ-4 (Single-pass identity-only ranker):** Eliminate the double
  `historyRows(query)` + `fuzzyMatchesText` prose filter. Source the full configured
  catalog (`historyRows({ query: "", limit: 100, exclusions })`) and rank strictly by
  type identity: Claimed -> Exact -> Prefix -> `Use default` prefix (`"default"` /
  `"use default"`) -> Substring -> `New type`. Empty query preserves today's exact
  layout (`Use default` -> `inherited-unknown` -> `Today` -> `Recent`).
- **ADJ-5 (`New type` closure gate):** Controlled by `closed_vocab_new_type` (default
  `true`: gate on `navigationPomodoroMintableName(api, validated.name)`).
- **ADJ-6 (Persisted last-good snapshot):** Persist the last-good decoded
  `bob themes list -a -f json` report in `bob-ledger-tools` plugin data so accelerators
  work at 0 ms on Obsidian cold start and mobile.
- **ADJ-7 (v1 scope & batch consequence accuracy):** Scope this epic to Task Card ->
  Type stage (`Space` -> `t`, single, Task Link, and counted batches), including
  aggregating live-link relocation consequences across all actionable targets in
  multi-task batches (`actionable.length > 1`, keeping exact single-task wording when
  `actionable.length === 1`). Leave Pomodoro pickers and Themes Manager unchanged; see
  Follow-ups for Area/Project Property Card `task_type`.

---

## Phases

### Phase 1: `cli-type-expand-vectors`

- **Repo:** `bob-cli`
- **Goal:** Factor pure configured-type expansion and shortest-prefix/accelerator
  helpers out of `src/native/capture_complete/auto_apply.rs` into
  `src/native/pomodoro_themes/` so `capture_complete` and cross-repo vector tests
  execute one authoritative Rust implementation, with zero CLI/JSON schema changes.

#### Deliverables

1. **Pure Rust module `src/native/pomodoro_themes/type_expand.rs`** (wired as
   `pub(crate) mod type_expand;` in `src/native/pomodoro_themes/mod.rs`):
   - Define
     `ConfiguredTypeEntry { pub name: String, pub key: String, pub hidden: bool, pub accelerator: Option<char> }`
     (reused directly by `capture_complete::auto_apply`).
   - Extract and share the pure configured-type rules currently private in
     `src/native/capture_complete/auto_apply.rs` (`accelerator_target`,
     `claimed_by_other`, `unique_type`, `name_has_prefix`, task-type `shortest_prefix`):
     - `sanitize_configured_types`: normalize keys via `normalize_component`, clear
       `accelerator` when `hidden == true`, non-ASCII-alphabetic, absent from
       `selector_slug(name)`, matching `clock_tags::is_reserved_prefix`, or duplicated
       across two active configured types (conflicted claims fail closed).
     - `resolve_task_type_expansion(configured, raw_query) -> Option<TypeExpansion>`:
       strip at most one leading `#`; reject empty strings or queries containing `+`,
       whitespace, `"`, `“`, `”`, or `\`; lowercase ASCII; check Step 1 claimed 1-letter
       active non-hidden target, Step 2 block claimed letter from prefix-matching
       another type, Step 3 unique prefix over all configured entries (hidden entries
       compete and cannot be selected) gated by `!clock_tags::is_reserved_prefix` and
       `!agent_tags::is_reserved_type_name`. Return
       `{ key, name, kind: "claimed" | "prefix", accelerator }`, where `accelerator` is
       the target's resolved display accelerator.
     - `configured_type_accelerator(target, configured) -> Option<String>`: active
       claimed letter if valid, else shortest `selector_slug(target.name)` prefix that
       resolves uniquely to `target` under the same rules.
     - `accelerator_char_range(text, accelerator) -> Option<(usize, usize)>`:
       character-offset range matching `bob-mac-capture`'s `completionAcceleratorRange`
       (case-insensitive leading prefix `0..acc.len()`, else for 1-char claim its first
       case-insensitive character occurrence in `text`).
   - Refactor `src/native/capture_complete/auto_apply.rs` to delegate its pure
     configured-type matching, claimed-letter lookup, and task-type shortest-prefix
     logic to `pomodoro_themes::type_expand` while preserving all Capture-only gates
     (Today-name blockers for Pomodoro contexts, editor reparse `replacement_is_safe`,
     `peel`, `overtype`).

2. **Shared vector fixture `tests/fixtures/pomodoro_themes/vectors.json` + Rust tests
   (`src/native/pomodoro_themes/tests.rs`):**
   - Add a `type_expand` section to `tests/fixtures/pomodoro_themes/vectors.json`
     covering:
     - All 9 live configured types (`BUILD`, `CHORE`, `CLEAN`, `FIX`, `MEET`, `PLAN`,
       `READ`, `TEST`, `WRITE` with `CHORE: c`, `CLEAN: l`): every single-letter query
       (`b`, `c`, `l`, `f`, `m`, `p`, `r`, `t`, `w`), multi-letter redirects (`cl`,
       `cle`, `clean`, `ch`, `cho`), and every row's expected `accelerator` +
       `accelerator_range`.
     - Claimed-letter blocking (e.g., `LEARN` alongside `CLEAN` claiming `l`: `l` ->
       `CLEAN`, `LEARN` gets shortest prefix `le`).
     - Hidden configured competitors (hidden type blocks sibling prefix uniqueness,
       never expands, never claims a letter, gets `null` accelerator).
     - Duplicate / invalid / reserved-clock-letter claims failing closed.
     - Reserved `clock_tags` prefixes (`o`, `of`, `off`, `on`, `offclock`, `off-clock`,
       `u`, `untracked`) blocking non-claimed prefix expansion and derived accelerators
       (e.g., `OPS` gets `"op"`, not `"o"`).
     - Exact reserved `agent_tags` names (`agent`, `agent_plan`, `agent_research`)
       returning `null` while shorter prefixes (`a`) or longer names (`agents`) expand.
     - Leading `#` tolerance (`#l` -> `CLEAN`, `#b` -> `BUILD`, `##l` -> `null`, `#` ->
       `null`), plus whitespace / `+` / quotes / `\` rejection.
     - Empty configured catalog returning `null` expansion and empty accelerators.
     - Prefix-sharing ambiguity without claims (`CHORE` + `CHAT` on `c` and `ch` ->
       `null`; `cho` -> `CHORE`, `cha` -> `CHAT`).
   - Wire `type_expand` assertions into `src/native/pomodoro_themes/tests.rs` alongside
     existing `components`, `hue`, `fold`, `rank`, and `similar` vector tests.
   - Verify no `Cargo.toml` version, `CHANGELOG.md`, or `bob types list` JSON schema
     changes occur.

3. **Optional memory decision record:**

> [!decision] memory_decision_record Follow `/sase_memory_write`: create
> `sase/memory/decisions/task-card-type-expands-configured-types.md` recording the
> Obsidian Task Card Type-stage expansion contract (shared catalog resolution pinned to
> `bob-cli`, input expansion mode per `input_expansion_mode`, closed-vocabulary
> `New type` gate per `closed_vocab_new_type`, explicit `Enter` commit preserving
> live-link preview, and `bob-cli` zero-break catalog authority), link governing
> decisions (`[[decisions:type-accelerators-claim-one-letter]]`,
> `[[decisions:capture-expands-unique-type-prefixes]]`,
> `[[decisions:pomodoro-names-are-configured-types]]`), and run `sase memory init` to
> regenerate `AGENTS.md` and shims.

> [!decision] memory_decision_record = no Do not create or edit any file under
> `sase/memory/` or `AGENTS.md`. If the epic decisions block indicates no human reviewed
> the plan, record a `PROPOSED FOLLOW-UP:` note on this phase bead per
> `/sase_memory_write` declined-changes rules; if a human reviewer turned the decision
> off, record nothing.

#### Verification

- `cargo test pomodoro_themes` and `cargo test capture_complete` pass, including all new
  `type_expand` vectors and existing `tests/cli/capture/complete_themes.rs`.
- `just check` passes cleanly.

---

### Phase 2: `ledger-tools-type-expand-api`

- **Repo:** `bob-plugins` (opened via `/sase_repo`)
- **Goal:** Upgrade `bob-ledger-tools` to preserve `accelerator` from
  `bob themes list -a -f json`, persist the last-good decoded report in plugin data for
  0 ms cold-start/mobile warm accelerators, implement the pure JS expansion mirror
  pinned byte-for-byte to `vectors.json`, and expose additive `api.themes` v1 methods
  while keeping every source fragment `<= 1000` lines.

#### Deliverables

1. **Sync both `vectors.json` fixture copies from `bob-cli`:**
   - Copy `bob-cli`'s `tests/fixtures/pomodoro_themes/vectors.json` byte-identically to
     both:
     - `scripts/fixtures/pomodoro_themes/vectors.json`
     - `plugins/bob-ledger-tools/scripts/fixtures/pomodoro_themes/vectors.json`

2. **Preserve `accelerator` in `pomodoroThemesDecodeReport`
   (`plugins/bob-ledger-tools/src/279-plugin-pomodoro-theme-mirrors.js`):**
   - In `sanitizeTheme(entry)`, preserve sanitized single-ASCII-letter lowercase
     `accelerator` (when `typeof entry.accelerator === "string"` matching
     `/^[a-zA-Z]$/`, else omit/null — never break reports from older `bob` builds
     lacking the field).

3. **New pure mirror & persistence fragment
   (`plugins/bob-ledger-tools/src/279a-plugin-pomodoro-theme-expansion.js`):**
   - Register in `plugins/bob-ledger-tools/src/fragments.json` right after
     `279-plugin-pomodoro-theme-mirrors.js` (keeping `279-plugin-pomodoro-themes.js` at
     `<= 960` lines and `279-plugin-task-theme-api.js` at `<= 995` lines).
   - Pure mirror functions (zero spawns, zero vault I/O, matching Rust `type_expand.rs`
     byte-for-byte):
     - `pomodoroThemeIsReservedClockPrefix(prefix)` mirroring
       `clock_tags::is_reserved_prefix` (`off`, `on`, `offclock`, `off-clock`,
       `untracked`).
     - `pomodoroThemeIsReservedAgentTypeName(name)` mirroring
       `agent_tags::is_reserved_type_name` (`agent`, `agent_plan`, `agent_research`).
     - `pomodoroThemeSanitizeConfiguredEntries(report, journalPrefs)`: builds normalized
       configured-type entries from `report.configured_themes` joined by normalized key
       with `report.themes` (`hidden`, `accelerator`) and journal-folded `hidden`
       overrides when provided; rejects invalid/hidden/reserved-clock/duplicated claims
       (failing closed). Returns `null` when `configured_themes` is absent or empty.
     - `pomodoroThemeResolveExpansion(configured, rawQuery)`: mirrors Rust
       `resolve_task_type_expansion` (`#` strip, ASCII lowercase, claimed 1-letter ->
       claimed block -> unique prefix with hidden competitors and clock/agent guards ->
       `{ key, name, kind, accelerator }` or `null`).
     - `pomodoroThemeRowAccelerator(target, configured)`: mirrors Rust
       `configured_type_accelerator`.
     - `pomodoroThemeTypeAccelerators(configured)`: returns a key ->
       `{ key, name, accelerator, claimed }` map (or empty map when unconfigured).
     - `pomodoroThemeAcceleratorRange(text, accelerator)`: mirrors
       `completionAcceleratorRange` / Rust `accelerator_char_range` -> `{ start, end }`
       or `null`.
   - Mixin class `BobLedgerToolsPomodoroThemeExpansionMixin` (installed in
     `plugins/bob-ledger-tools/src/310-install-methods.js`):
     - Persisted last-good snapshot helpers under plugin-data key `"pomodoroThemes"`
       using `loadLedgerToolsPluginData()` / `saveLedgerToolsPluginDataPatch()`
       (mirroring `279c-plugin-task-tags-api.js:530-592`):
       - `pomodoroThemesRestorePersisted()`: reads stored `pomodoroThemes.report`,
         re-validates `schema_version === POMODORO_THEMES_SCHEMA_VERSION` and array
         shapes via defensive sanitization (ignoring unknown schema versions so newer
         `bob` builds never poison restore).
       - `pomodoroThemesPersistReport(report, fetchedAt)`: best-effort save after every
         successful `themesSpawnFetch()`.
     - Update `apiThemesSnapshot()` and `apiThemesFetch()` in
       `279-plugin-pomodoro-themes.js` (minimal ~25-line hook delegating to the new
       mixin) so:
       - `apiThemesSnapshot()` still returns a `ListReport` object directly: live
         `this.pomodoroThemesCache.report`, else `this.pomodoroThemesPersisted.report`,
         else kicks off one background `pomodoroThemesRestorePersisted()` (which sets
         `this.pomodoroThemesPersisted` and calls
         `this.themesNotifyChanged("persisted")` if live cache is still empty) and
         returns `pomodoroThemesEmptyReport()`.
       - `apiThemesFetch()` persists live fetches via
         `void this.pomodoroThemesPersistReport(result.report, fetchedAt)` and falls
         back to persisted snapshot on mobile or fetch failure when no live cache
         exists.
       - Also kick off persisted restore on startup in `170-plugin-lifecycle.js` (before
         the 3 s debounced `schedulePomodoroThemesFetch("startup")`) so the first
         `Space` -> `t` right after Obsidian launches already has warm accelerators.
     - `apiThemesTypeAccelerators()` and `apiThemesResolveTypeExpansion(query)` mixin
       methods reading `this.apiThemesSnapshot()` + `this.pomodoroThemesJournalPrefs()`
       and never throwing.

4. **Additive `api.themes` v1 exposure & helper exports:**
   - Add `typeAccelerators: () => this.apiThemesTypeAccelerators()`,
     `resolveTypeExpansion: (query) => this.apiThemesResolveTypeExpansion(query)`, and
     `acceleratorRange: (text, accelerator) => pomodoroThemeAcceleratorRange(text, accelerator)`
     to `pomodoroThemesApi()` in
     `plugins/bob-ledger-tools/src/279-plugin-task-theme-api.js` (3 lines added -> 989 /
     1,000 lines).
   - Export the new pure helpers from `plugins/bob-ledger-tools/src/350-exports.js` for
     unit tests.

5. **Unit & parity tests (`scripts/test-ledger-tools-pomodoro-themes.cjs`):**
   - Assert every `fixture.type_expand` case passes against
     `pomodoroThemeResolveExpansion`, `pomodoroThemeRowAccelerator`, and
     `pomodoroThemeAcceleratorRange`.
   - Test `pomodoroThemesDecodeReport` preserving valid `accelerator` and stripping
     malformed/non-alpha values while staying backward-compatible with reports lacking
     `accelerator`.
   - Test plugin-data persistence: live fetch saves under `pomodoroThemes`, cold start
     restores persisted snapshot before `bob` spawns and fires
     `onChange(..., "persisted")`, unknown `schema_version` is ignored safely, and
     `apiThemesSnapshot()` continues returning a direct `ListReport`.
   - Test `api.themes.typeAccelerators()` and `api.themes.resolveTypeExpansion(query)`
     including hidden journal overrides and unconfigured vaults.

#### Verification

- In `bob-plugins`: run `npm ci` if needed, `npm run build`, `npm run build:check`,
  `npm test` (confirming `test-ledger-tools-pomodoro-themes.cjs` and byte-identical root
  vs plugin `vectors.json` check pass, and every fragment is `<= 1000` lines).
- Run `bob plugins sync` following `bob-plugins/AGENTS.md` overwrite-protection rules.

---

### Phase 3: `nav-task-card-type-expansion`

- **Repo:** `bob-plugins` (opened via `/sase_repo`)
- **Goal:** Implement the Task Card Type-stage expansion state machine, single-pass
  identity ranker, closed-vocabulary `New type` gate, batch live-link consequence
  summary, visual/accessibility polish, docs, and comprehensive tests in
  `bob-navigation-hotkeys`, then build, verify, and deploy.

#### Deliverables

1. **New pure logic fragment
   `plugins/bob-navigation-hotkeys/src/315a-task-card-theme-expansion.js`** (registered
   in `plugins/bob-navigation-hotkeys/src/fragments.json` right after
   `315-task-card-theme-stage.js`, exported via a new small export fragment
   `761-task-card-theme-expansion-exports.js`):
   - **Single-pass identity ranker
     (`rankTaskCardThemeItems(items, rawQuery, options)`):**
     - When `rawQuery.trim()` is empty, preserve today's exact order (`Use default` ->
       `inherited-unknown` -> `Today` -> `Recent`).
     - For non-empty queries, strip at most one leading `#` (`effectiveQuery`),
       lowercase ASCII, and rank strictly on type identity (never `"Today"`, `"Recent"`,
       or `"inherited from ..."` prose):
       - **Tier 0:** Claimed 1-letter accelerator match
         (`accMap[item.themeKey]?.claimed && accMap[item.themeKey]?.accelerator === q`).
       - **Tier 1:** Exact `themeKey` or `navigationPomodoroThemeSlug(themeName)` match.
       - **Tier 2:** Prefix match on `themeKey` or
         `navigationPomodoroThemeSlug(themeName)`.
       - **Tier 3:** `Use default` row **only** when `"default"` or `"use default"`
         starts with `q`.
       - **Tier 4:** Substring match on `themeKey` or
         `navigationPomodoroThemeSlug(themeName)`.
       - **Tier 5:** `New type` row (`themeKind === "new"`).
     - Stable tie-break within each tier preserves existing catalog/Today/Recent
       ordering.
   - **Expansion state-machine helpers:**
     - Pure state object
       `{ armed: null | { targetKey, targetName, literal, peelLiteral, accelerator }, suppressedLiteral: null | string }`
       and pure transition functions for live printable key, `Backspace` peel,
       paste/mid-caret disarm, and background catalog revalidation.
   - **Accelerator + query highlight renderer
     (`appendHighlightedWithAccelerator(el, text, query, acceleratorRange)`):**
     - Composes `<span class="bob-cnp-hl">` and `<span class="bob-cnp-acc">` using DOM
       helpers only (never `innerHTML`), nesting `.bob-cnp-acc` inside `.bob-cnp-hl`
       when the highlight covers the accelerator character so
       `flattenText(byClass(row, "bob-cnp-hl")[0])` stays contiguous and
       `flattenText(pill)` stays exact.
   - **Batch live-link consequence aggregator (`taskCardTypeBatchConsequence(...)`):**
     - When `actionable.length === 1`, preserve exact single-task wording. When
       `actionable.length > 1`, inspect all actionable targets against `built.details` /
       `api.planRelocation`: count targets with a live link whose relocation changes the
       ledger vs already-matching live links, returning concise batch copy (e.g.,
       `"2 live links relocate"`, `"1 live link relocates"`,
       `"no live links · ledger unchanged"`, or `"all live links already match"`).

2. **Full-catalog sourcing & `New type` gate
   (`plugins/bob-navigation-hotkeys/src/315-task-card-theme-stage.js`):**
   - Pass `""` (instead of `trimmedQuery`) to
     `taskCardThemeStageRecentRows(api, "", exclusions)` when building stage rows so
     `buildTaskCardThemeStageModel` never drops Today/Recent candidates before
     `rankTaskCardThemeItems` runs (fixing the double-filtering bug).
   - Strip at most one leading `#` before validating a typed `New type` candidate
     (`trimmedQuery.replace(/^#/, "")`).
   - Keep `taskCardThemeStageItem(row)` compatible with existing unit tests
     (`test-navigation-task-card-theme-edit.cjs:504-514`).

> [!decision] closed_vocab_new_type In `buildTaskCardThemeStageModel`, emit the
> `kind: "new"` row only when
> `validated.valid && navigationPomodoroMintableName(api, validated.name) && remember(validated.key)`.
> In configured `types:` vaults, `L`, `C`, and `CL` never produce bogus `New type` rows;
> in open-vocabulary vaults (where `api.isVocabularyName` returns `true` or is absent),
> `"Brand New"` stays offered.

> [!decision] closed_vocab_new_type = no Keep the existing
> `validated.valid && remember(validated.key)` check in `buildTaskCardThemeStageModel`
> without gating on `navigationPomodoroMintableName`.

3. **Type-stage modal controller & keystroke integration
   (`plugins/bob-navigation-hotkeys/src/352-picker-task-card-theme-stage.js` + sibling
   mixin `plugins/bob-navigation-hotkeys/src/352a-picker-task-card-theme-expansion.js`
   wired in `460-install-picker-mixins.js` so `352` stays `<= 1000` lines):**
   - Gracefully fall back to ranked filtering without expansion when an older
     `bob-ledger-tools` lacks `api.themes.resolveTypeExpansion` / `typeAccelerators`.
   - Wire `taskCardTypeBatchConsequence` into `taskCardTypeConsequenceForSelection` when
     `actionable.length > 1`.

> [!decision] input_expansion_mode = rewrite Wire the unified shadow-literal state
> machine in `handleTaskCardThemeKeydown` (which runs in `450-picker-keydown.js:55`
> before empty-Backspace and Enter handlers) and the `input` disarm hook:
>
> - **Live single-char typing** (`event.key.length === 1`, no
>   `ctrlKey`/`metaKey`/`altKey`, `!event.isComposing`, `event.keyCode !== 229`,
>   `!event.repeat`, `event.target === this.inputEl`, caret collapsed at end
>   `selectionStart === selectionEnd === value.length`):
>   - From `Filtering` / `Suppressed`: compute `nextLiteral = currentValue + ch`,
>     `cleanLiteral = nextLiteral.replace(/^#/, "")`, clear `suppressedLiteral` if
>     changed, resolve via `api.resolveTypeExpansion(cleanLiteral)`. If resolved to a
>     visible row in the stage (`item.themeKey === target.key`), `preventDefault()` +
>     `stopPropagation()`, enter `Armed`
>     (`{ targetKey, targetName, literal: cleanLiteral, peelLiteral: cleanLiteral.slice(0, -1), accelerator: target.accelerator }`),
>     set `this.inputEl.value = target.name` (caret at end), collapse `visibleItems` to
>     the single confirmed row (`selectedIndex = 0`), update subtitle, footer
>     (`↵ Apply <NAME>`, `⌫ Undo expansion`, `^D Use default`,
>     `esc Close without writing`), hue-tinted
>     `.bob-cnp-search.is-type-expanded[data-type-hue]`, quiet trailing peel badge
>     (`${literal} → ⌫`, `aria-hidden="true"`), and trigger the 160 ms border pulse.
>   - From `Armed`: compute `nextLiteral = armed.literal + ch`, re-run
>     `api.resolveTypeExpansion(nextLiteral)`:
>     - Same `target.key`: `preventDefault()` + `stopPropagation()`, keep
>       `inputEl.value = armed.targetName`, advance `armed.literal = nextLiteral`,
>       preserve `armed.peelLiteral` (so `b-u-i-l-d` stays `BUILD` and peels to `""` in
>       one `Backspace`), refresh badge text.
>     - Different `target.key` (e.g. `c` -> `CHORE` then `l` -> `"cl"` -> `CLEAN`):
>       `preventDefault()` + `stopPropagation()`, redirect
>       `inputEl.value = target.name`, set
>       `armed = { targetKey: target.key, targetName: target.name, literal: nextLiteral, peelLiteral: armed.literal, accelerator: target.accelerator }`,
>       refresh hue tint, confirmation pulse, collapsed row, subtitle, footer, and
>       badge.
>     - `null` (typo `l` + `x` -> `"lx"` or prefix ambiguity `c` + `h` with
>       `CHORE`+`CHAT`): `preventDefault()` + `stopPropagation()`, disarm
>       (`armed = null`), set `suppressedLiteral = nextLiteral`, set
>       `inputEl.value = nextLiteral` (caret at end), remove `.is-type-expanded` / peel
>       badge, restore default footer, and run `rankTaskCardThemeItems`.
> - **`Backspace` from `Armed`:** intercept before `450-picker-keydown.js:293`;
>   `preventDefault()` + `stopPropagation()`; set `inputEl.value = armed.peelLiteral`,
>   `suppressedLiteral = armed.peelLiteral`, `armed = null`, clear armed chrome/badge,
>   and re-render (`l ⌫` -> `""` inside Type stage; second `⌫` returns to Task Card;
>   `c l ⌫` -> `"c"` showing `[CHORE, CLEAN]` without re-expanding).
> - **Paste / cut / mid-caret edit / IME:** any native `input` event disarms `armed`
>   (and clears `suppressedLiteral` if value differs) and runs `rankTaskCardThemeItems`
>   literally. While `event.isComposing === true || event.keyCode === 229`, suppress
>   expansion, `Enter`, and `Ctrl+D`.
> - **Background `api.fetch()` / `onChange` refresh while `Armed`:** revalidate
>   `api.resolveTypeExpansion(armed.literal)` against the refreshed catalog and stage
>   rows; if `target.key === armed.targetKey` and the row remains visible (even if
>   promoted from `Recent` to `Today`), keep `armed` intact and repaint
>   `inputEl.value = armed.targetName`; otherwise disarm cleanly so `Enter` cannot
>   silently target another row.

> [!decision] input_expansion_mode = side_pill Do not rewrite `this.inputEl.value` on
> typing. Instead, on every `input` / refresh, resolve
> `api.resolveTypeExpansion(cleanQuery)`:
>
> - Keep the user's literal input untouched (`l`, `cl`, `build`) and keep the full
>   ranked list from `rankTaskCardThemeItems` visible with the proven target placed at
>   row 0 (`selectedIndex = 0`).
> - Show a non-editable trailing confirmation pill (`→ CLEAN`) and hue-tinted
>   `.bob-cnp-search.is-type-expanded[data-type-hue]` while a unique target is proved,
>   plus dynamic footer (`↵ Apply CLEAN` · `^D Use default` ·
>   `esc Close without writing`).
> - `Backspace` uses normal native input editing; during IME composition suppress
>   `Enter` and `Ctrl+D`.

> [!decision] non_expanding_selection = first_row Keep `selectedIndex = 0` whenever
> `visibleItems.length > 0`. When `visibleItems.length === 0` (`"No matching types"`),
> `Enter` is a no-op via `FilteredPickerModal.openItemAtIndex`.

> [!decision] non_expanding_selection = manual_arrow When a non-empty query is not
> armed/proved to a unique expansion target (for example, pasted text or a multi-row
> ambiguous filter), set `selectedIndex = -1` so no row is active and `Enter` does
> nothing until the user presses `ArrowDown`/`ArrowUp`/`Ctrl+N`/`Ctrl+P` (adjusting
> selection clamping only for this Type stage so moving down selects row 0 and clicking
> a row still commits).

> [!decision] top_anchor_modal Toggle class `bob-task-card-theme-stage` on both
> `this.containerEl` and `this.modalEl` when `showTaskCardThemeStage` activates and
> remove it in `clearTaskCardThemeStage`, `returnToTaskCard`, and `onClose`. Style
> `.modal-container.bob-task-card-theme-stage` (with
> `.modal-container:has(.bob-task-card-theme-stage)` fallback) to
> `align-items: flex-start; padding-top: min(14vh, 110px);` (preserving mobile viewport
> margins under `@media (max-width: 700px)`).

> [!decision] top_anchor_modal = no Do not add top-anchoring container classes or CSS
> rules; keep Obsidian's default vertical modal centering.

4. **In-pill underlines, hue-tinted search bar, and ARIA semantics (`352` / `352a` /
   `410` / `styles.css`):**
   - Render configured row pills using `appendHighlightedWithAccelerator` with
     `<span class="bob-cnp-acc">` styled via
     `text-decoration: underline; text-underline-offset: 2px; text-decoration-thickness: 1.5px; text-decoration-color: color-mix(in srgb, currentColor 72%, transparent);`.
     Omit underlines on hidden/unconfigured/new rows and when no configured vocabulary
     exists.
   - Add `.bob-cnp-search.is-type-expanded[data-type-hue="<hue|none>"]` border (`48%`
     mix) and background (`10%` light / `16%` dark mix) using the existing `--bob-hue-*`
     custom properties, `.bob-task-card-type-peel-badge` (or confirmation pill), and a
     `160 ms` border pulse animation disabled under
     `@media (prefers-reduced-motion: reduce)`.
   - Sync W3C combobox/listbox attributes while the Type stage is active:
     `role="combobox"`, `aria-expanded="true"`,
     `aria-controls="bob-task-card-theme-listbox"`,
     `resultsEl.id = "bob-task-card-theme-listbox"`, stable
     `id="bob-task-card-theme-opt-<index>"` on rendered option rows,
     `aria-activedescendant` synced to the selected row ID (or removed when no row is
     selected), and configured row `aria-label` announcing the shortcut (e.g.,
     `"CLEAN, shortcut L, Recent"`). Clean up combobox attributes on `inputEl` in
     `clearTaskCardThemeStage`.
   - Verify `Enter` / `Ctrl+Enter` / `Cmd+Enter`, `Ctrl+D`, `Escape`, `Ctrl+[`, and `q`
     typing in `<input>` all preserve zero vault/editor writes prior to `Enter`/`Ctrl+D`
     and single-flight latched commit on rapid `Enter Enter`.

5. **Documentation (`docs/task-card.md`):**
   - Update the `t` row and Scope/previews prose in `docs/task-card.md` to document
     automatic configured-type expansion (claimed accelerators + unique prefixes, `#`
     tolerance, underlined pill shortcuts, peel/undo or confirmation pill per
     `input_expansion_mode`, closed-vocabulary `New type` behavior per
     `closed_vocab_new_type`, batch live-link consequence summary, and explicit `Enter`
     confirmation).

6. **Comprehensive tests (`scripts/test-navigation-task-card-theme-edit.cjs` &
   `scripts/test-navigation-task-card-view.cjs`):**
   - Test all 9 single-letter shortcuts (`b`, `c`, `l`, `f`, `m`, `p`, `r`, `t`, `w`)
     across `Today`/`Recent` permutations (explicitly including `CLEAN` in `Today` +
     `CHORE` in `Recent` where `c` still selects `CHORE` and `l` selects `CLEAN`).
   - Test full-word absorption (`b-u-i-l-d ↵`), seamless redirect (`c-l ↵` -> `CLEAN`,
     `c-l-e-a-n ↵` -> `CLEAN`), prefix-ambiguity drop (`CHORE` + `CHAT` on `c-h` ->
     2-row menu), typo un-expansion (`l-x` -> `"lx"`, 0 rows, `Enter` writes nothing),
     `#l ↵` tolerance, 1-key `Backspace` peel (`l ⌫` -> `""`, `l ⌫ ⌫` -> Task Card,
     `c l ⌫` -> `"c"` without re-expanding) under `rewrite` (or literal + side-pill
     assertions under `side_pill`).
   - Test paste literal ranking (does not rewrite input; ranks `CLEAN` at row 0),
     mid-caret edit disarm, IME composition guard (`isComposing` / `keyCode === 229`
     blocks expansion, `Enter`, and `Ctrl+D`), async `api.fetch()` / `onChange`
     revalidation (keeps armed on `Recent` -> `Today` promotion; disarms if
     invalidated), `Ctrl+D`, `Escape`, `Ctrl+[`, `q` typing in `<input>`,
     open-vocabulary `"Brand New"` preservation, closed-vocabulary `New type` gate,
     batch live-link consequence summary, pill underline + `.bob-cnp-hl` composition,
     top-anchored stage class lifecycle, and ARIA `aria-activedescendant` + row
     `aria-label`.
   - Assert zero vault/editor writes prior to `Enter` or `Ctrl+D`, and single latched
     commit on rapid `Enter Enter`.

#### Verification

- In `bob-plugins`: run `npm run build`, `npm run build:check`, `npm test`,
  `npm run docs:check`.
- Verify every modified/added fragment stays `<= 1000` lines.
- Run `bob plugins sync` following `bob-plugins/AGENTS.md` overwrite-protection rules so
  `~/bob/` receives the updated `bob-ledger-tools` and `bob-navigation-hotkeys` builds.

---

## Follow-Ups (Out of Scope for This Epic)

- **Area/Project Property Card `task_type` stage (`=` -> `task_type`):** Reuse Phase 2's
  `api.themes.typeAccelerators()` and `api.themes.resolveTypeExpansion(query)` (already
  preserving `clock_tags::is_reserved_prefix` so `o`/`of`/`off` stay clear of `off`) in
  `bob-ledger-tools`'s Property Card policy stage
  (`298ya-plugin-property-editor-policy-stages.js`).
- **Pomodoro pickers (`Ctrl+Shift+Enter`, `Ctrl+Shift+M`) & Themes Manager:**
  Intentionally untouched — Pomodoro pickers allow composite `BUILD + FIX`, `=split`,
  and Today session collisions, while Themes Manager searches all historical/hidden
  themes for administration.
