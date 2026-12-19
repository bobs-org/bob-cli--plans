---
tier: epic
title: Ship bob-snippets for Snipstop snippets in Obsidian
goal:
  Expand Snipstop snippets with nested tabstops, a Prose Guard, a searchable Picker, and
  zero-I/O Tab lookup in desktop Obsidian via a standalone bob-snippets plugin.
decisions:
  english_word_direct_tab:
    ask:
      How should direct Tab handle the 12 common English-word triggers (`as`, `can`,
      `fix`, `tab`, …)?
    choices:
      follow_snipstop:
        Honor snipstop's direct_tab with an empty denylist and 1-step Undo; tune locally
        in Settings.
      denylist_english:
        Pre-seed all 12 English words into directTabDenylist so they expand via the
        Picker only.
      suffix_only:
        Default Direct Tab mode to suffix-and-allowlist so word triggers use the Picker.
    default: follow_snipstop
    why:
      Keeps day-1 Capture/TUI parity while Vim-Insert gating, 1-step Undo, and Settings
      protect prose.
    answer: follow_snipstop
  ctrl_g_leader:
    ask: Enable the Ctrl+G S two-key Scope leader for the Snippet Picker by default?
    choices:
      enabled:
        Arm Ctrl+G → S/R in Markdown Insert/Normal modes (never Visual/modals);
        toggleable in Settings.
      disabled:
        Leave Ctrl+G off by default; open the Picker via command palette or a custom
        hotkey.
    default: enabled
    why:
      Matches Bob Mac Capture's Ctrl+G S muscle memory with zero conflicts in vault
      hotkeys or plugins.
    answer: enabled
  em_dash_coexistence:
    ask:
      Keep bob-ledger-tools lone `-` and bob-snippets attached `word--` both active on
      direct Tab?
    choices:
      coexist:
        Ledger keeps lone `-` → `— ` (Prec.highest); bob-snippets expands `word--` →
        `word—` (Prec.high).
      ledger_only:
        Pre-seed `--` into directTabDenylist so direct Tab keeps lone `-` and `--` lives
        in the Picker.
    default: coexist
    why:
      Zero parser overlap between isolated `-` and attached `word--`, preserving
      daily-note habits.
    answer: coexist
  reload_failure_policy:
    ask:
      Retain the last-good snapshot on reload errors and serve `--` → `—` when snipstop
      is missing?
    choices:
      retain_and_fallback:
        Keep last-good snapshot marked Stale on reload failure; serve built-in `--` →
        `—` if CLI missing.
      disable_on_error:
        Clear the catalog on strict-check/export failure and omit the built-in `--`
        fallback.
    default: retain_and_fallback
    why:
      Prevents half-saved snippets.yml edits from breaking Tab mid-sentence while
      surfacing status.
    answer: retain_and_fallback
  record_obsidian_decision:
    ask:
      Create a bob-cli decisions memory strand for Obsidian's warm snapshot and
      Prec.high Tab boundary?
    memory:
      - decisions:obsidian-snippets-use-warm-snipstop-snapshots
    default: false
    answer: true
phases:
  - id: core-engine
    title: Core catalog, session, Prose Guard, and snapshot store
    size: medium
    depends_on: []
    description:
      "core-engine: scaffold plugins/bob-snippets in bob-plugins and build the pure
      catalog model, UTF-16 nested session engine, Prose Guard, async strict snipstop
      snapshot store, vendored golden-vector suite, unit tests, initial bundle budget,
      and generated docs inventory."
  - id: cm6-editor-and-pill
    title: CodeMirror 6 Tab/Vim extension, decorations, and status pill
    size: medium
    depends_on:
      - core-engine
    description:
      "cm6-editor-and-pill: implement the CodeMirror 6 Prec.high Tab/Shift-Tab
      extension, Vim Insert/Normal two-stage Esc lifecycle with 1-char stepback grace,
      zero-shift tabstop decorations, expansion shimmer, idle-hidden status-bar capsule,
      and CM6 + bob-ledger-tools coexistence tests."
  - id: picker-settings-api
    title: Snippet Picker modal, Ctrl+G leader, Settings, and api.snippets v1
    size: medium
    depends_on:
      - cm6-editor-and-pill
    description:
      "picker-settings-api: build the fixed 5-row Snippet Picker modal with plain-DOM
      preview well and q/Ctrl+[ close parity, toggleable Ctrl+G S Scope leader, Settings
      tab, literal palette commands, frozen api.snippets v1 surface, and unit tests."
  - id: obsidian-e2e
    title: Headless Obsidian CDP E2E and startup smoke verification
    size: medium
    depends_on:
      - picker-settings-api
    description:
      "obsidian-e2e: add and run the headless real-Obsidian CDP E2E suite (Source & Live
      Preview, vimMode true/false, CM-Vim ranged default selection, bob-ledger-tools &
      bob-emoji coexistence, Ctrl+G S Picker) and startup smoke verification, fixing any
      real-Obsidian integration issues found."
  - id: docs-and-rollout
    title: Documentation, chezmoi sync config, and vault rollout
    size: small
    depends_on:
      - obsidian-e2e
    description:
      "docs-and-rollout: finish bob-plugins reference and developer docs, pass npm run
      docs:check, add bob-snippets to chezmoi plugins.sync and ~/bob
      gitignore/community-plugins, deploy via bob plugins sync, and apply the memory
      decision if enabled."
proposed_by: bbugyi200.athena.research.7a.plan
proposed_with: agy/gemini-4-neon-xhigh
decided_by: reviewer
decided_via: tui
create_time: 2026-12-19 10:25:27
status: wip
---

- **PROMPT:**
  [prompts/202612/bob_snippets_obsidian.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/bob_snippets_obsidian.md)

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                                                             | Why                                                                                               |
| ------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------- |
| derives-from | [research:202612/snipstop_obsidian_snippets/snipstop_obsidian_snippets__final.md][1] | Consolidated critique, architecture, Tab precedence, Prose Guard, and UX design for bob-snippets. |

[1]:
  https://github.com/bobs-org/bob-cli--research/blob/HEAD/202612/snipstop_obsidian_snippets/snipstop_obsidian_snippets__final.md

<!-- sase:links:end -->

# Plan: `bob-snippets` — Snipstop Snippets in Obsidian

## Goal & Provenance

Implement `~/bob/bob.md#^snipstop-snippets-obsidian` by shipping **`bob-snippets`**, a
dedicated desktop-only Obsidian plugin (`isDesktopOnly: true`) in `bob-plugins`, backed
by an asynchronous, strict-validated UTF-16 JSON snapshot from the installed `snipstop`
CLI (`snipstop check --scope obsidian --strict --json` +
`snipstop export --scope obsidian --format json --offsets utf16`).

This plan derives from the lead researcher's final report
`research:202612/snipstop_obsidian_snippets/snipstop_obsidian_snippets__final.md` (read
via audited snapshot `file:explicit:3f3985a09cc382fdb68744ee`) and adopts its
recommended architecture and explicit requirement adjustments (**A1–A8**) as the
baseline:

- **A1 (5-step deterministic `Tab` precedence ladder):** (1) open popup / IME /
  non-Insert Vim → native, (2) `bob-ledger-tools` at `Prec.highest`, (3) prose-guarded
  Snipstop trigger at `Prec.high` (nesting up to depth 8), (4) active Snipstop tabstop
  advance (even inside code fences), (5) native Obsidian `Tab`.
- **A2 (Catalog & zero `snipstop` CLI edits in v1):** Load
  `--scope obsidian --format json --offsets utf16` gated by
  `snipstop check --scope obsidian --strict --json` plus per-entry `#{...}` / `#[...]`
  quarantine, preserving all 111 Capture triggers plus multiline `cb`/`cbb` and any
  `scopes.obsidian` overlay without modifying the `snipstop` repo in v1.
- **A3 (Read-only consumption + Picker + hot-reload):** Read-only catalog consumption,
  searchable 5-row Snippet Picker, `Open snippets.yml` action, and atomic-rename-safe
  parent-directory `fs.watch` hot-reload (~250 ms debounce, zero polling timers).
- **A4 (Dedicated `bob-snippets` plugin):** Standalone `plugins/bob-snippets/`
  (`isDesktopOnly: true`, ~30–40 KB) rather than growing `bob-ledger-tools` (11.54 MB)
  or entangling its audited editor-update hotspots.
- **A5 (Em-dash coexistence):** Governed by `em_dash_coexistence` (default:
  `bob-ledger-tools` lone `-` → `— ` coexists with `bob-snippets` attached `word--` →
  `word—`).
- **A6 (Two-stage Vim-aware `Esc` / `Ctrl+[`):** Vim Insert `Esc` drops to Normal mode
  while keeping the session paused (with a 1-char line-local left-boundary grace); Vim
  Normal `Esc` (or non-Vim `Esc`) clears the session.
- **A7 (English-word safety):** Single-step `isolateHistory.of("full")` Undo,
  Vim-Insert-only gating, and Obsidian-local `Direct Tab mode` + `directTabDenylist`
  (governed by `english_word_direct_tab`).
- **A8 (v1 scope & Phase 2 seam):** Target desktop Markdown editors (Source mode & Live
  Preview) in v1 and expose a frozen `api.snippets` v1 runtime API; defer
  `bob-navigation-hotkeys` modal `proseField` wiring to Phase 2.

### Governing Decisions

- `decisions:mac-capture-is-a-thin-client` — Architectural precedent: Obsidian never
  parses YAML 1.2, resolves `#[call]` graphs, or duplicates `snipstop`'s template
  compiler; `snipstop` exports UTF-16 plans out-of-process and `bob-snippets` renders
  and navigates them.
- `decisions:capture-keystrokes-have-latency-budgets` — Architectural precedent: zero
  subprocesses or vault scans on a keystroke; synchronous sub-10 µs lookup over an
  immutable warm snapshot, and `O(1)` idle `StateField.update` cost.
- `decisions:q-and-ctrl-bracket-mirror-esc` — Snippet Picker modal must close/back out
  on `Esc`, `Ctrl+[`, and `q` through Esc's own dispatch (`q` types only inside the
  modal's text controls, `Ctrl+[` never types in fields, and `q` is never bound to
  another action).
- `decisions:decision-rules-are-read-at-planning-time` — Decisions roster was read prior
  to authoring and every governing decision is cited here.

### Load-Bearing Claims Verified Against Target Repositories

Direct inspection of `bob-plugins`, `bob-cli`, `bob-mac-capture`, `snipstop`, `chezmoi`,
and `~/bob` confirmed the report's core technical assumptions and surfaced six concrete
implementation constraints that phase workers must follow:

1. **`bob-ledger-tools` `Prec.highest` & `hasSingleCursor` confirmed:**
   `plugins/bob-ledger-tools/src/170-plugin-lifecycle.js:163` registers
   `Prec.highest(keymap.of([{ key: "Tab", run: (cmView) => this.expandFromActiveEditor(cmView) }]))`,
   which calls `expandEditorSnippetWithGapNotePrompt` → `expandFromEditor`.
   `300-plugin-vim-and-snippets.js:336–348` confirms `hasSingleCursor` checks
   `sameEditorPosition(selection.anchor, selection.head)` and returns `false` on any
   non-empty selection (so `${1:default}` ranged placeholders pass through to
   `bob-snippets` at `Prec.high`), and `241k-plugin-bank-actions.js:823` exposes
   `bankExpansionGuardTripped(editor, path)`.
2. **CodeMirror `devDependencies` in `bob-plugins`:** `bob-plugins/package.json`
   installs only `@codemirror/state` (`^6.7.6`) and `@codemirror/view` (`^6.44.2`);
   `@codemirror/language` and `@codemirror/commands` are provided by Obsidian at runtime
   and are **absent** in Node unit-test `node_modules`. Therefore `010-load.js` must
   defensively `try/catch` `require("@codemirror/language")` (for `syntaxTree`, matching
   `bob-emoji/src/010-load.js`) and `require("@codemirror/commands")` /
   `require("@codemirror/history")` (for `isolateHistory`, matching
   `task-status-cycler/src/199c-task-drawer-typing.js:390–401`), with test injection
   hooks.
3. **Static command scanner & generated docs in `bob-plugins`:**
   `scripts/docs-inventory.mjs` statically parses
   `addCommand({ id: "...", name: "..." })` calls and rejects non-literal `id`/`name`
   strings or spread objects; it also owns `PURPOSES`/`PAGE_DESCRIPTIONS` and enforces
   `<!-- BEGIN GENERATED: facts/commands/inventory -->` markers via
   `npm run docs:inventory:check` (part of `npm test` and `npm run validate`).
   Additionally, `bob-plugins/README.md` line 3 currently says
   `"twelve custom Obsidian plugins"` and must be updated to `"thirteen"`.
4. **Bundle budget gate fires as soon as `plugins/bob-snippets/main.js` exists:**
   `scripts/test-plugin-bundle-budgets.cjs` (part of `npm test`) fails immediately if
   any plugin with `manifest.json` + `main.js` lacks an entry in
   `scripts/plugin-bundle-budgets.json`. Phase 1 must register an initial ceiling
   (`ceil(bytes * 1.05)`), and Phases 2–5 must update it whenever `main.js` grows past
   the ceiling.
5. **Dual advance contract in `snipstop` golden vectors vs. interactive editor:** Live
   `snipstop 0.1.0` confirms `snipstop check --scope obsidian --strict --json` and
   `snipstop export --scope obsidian --format json --offsets utf16`
   (`schema_version: 1`, `profile: "obsidian"`, `225` entries including `cb`/`cbb`).
   `snipstop/fixtures/golden_vectors.json` `session_traces` calls raw `advance()` (which
   lands on `$0` as an active stop before a subsequent `advance()` deactivates), whereas
   interactive editor `Tab` requires `advanceForEditor()` (matching
   `bob-mac-capture/Sources/CaptureCore/CaptureSnippetSession.swift:417–434`: jumping to
   `exit` and deactivating immediately on a trailing `$0`, and skipping an inner nested
   `$0` straight to the outer stop). `030-session.js` must implement both.
6. **Multi-repo rollout & `bob plugins sync` gating:**
   `bob-cli/src/native/plugins/sync.rs:107` skips any plugin omitted from `plugins.sync`
   in `~/.config/bob/config.yml` (sourced from `chezmoi`'s
   `home/dot_config/bob/config.yml`, currently 12 plugins), and warns when
   `.obsidian/plugins/<id>/` is absent from `~/bob/.gitignore` or `<id>` is absent from
   `~/bob/.obsidian/community-plugins.json`. Phases 1–4 do **not** deploy unfinished
   `bob-snippets` into `~/bob`; Phase 5 adds `chezmoi` + `~/bob` wiring and performs the
   clean first deploy, and `chezmoi/AGENTS.md` requires running
   `chezmoi update -a --force` once the `chezmoi` commit lands.

---

## Decision Branches

> [!decision] english_word_direct_tab = follow_snipstop Default settings set
> `directTabMode: "follow"` and `directTabDenylist: []`. Direct `Tab` honors
> `entry.direct_tab` from `snipstop export --scope obsidian`.
>
> [!decision] english_word_direct_tab = denylist_english Default settings set
> `directTabMode: "follow"` and
> `directTabDenylist: ["as", "can", "fix", "git", "hard", "help", "hi", "im", "key", "keys", "pan", "tab"]`.
> Users can edit the denylist in Settings, and all 12 remain available in the Snippet
> Picker.
>
> [!decision] english_word_direct_tab = suffix_only Default settings set
> `directTabMode: "suffix-and-allowlist"` and `directTabDenylist: []`, so direct `Tab`
> expands only `match: "suffix"` entries (`--`) and explicitly allowlisted triggers
> until changed in Settings.

> [!decision] ctrl_g_leader = enabled Default settings set `enableCtrlGLeader: true`.
> `080-picker-modal.js` arms the `Ctrl+G` → `S` / `R` Scope prefix in Markdown
> Insert/Normal modes (excluding Visual mode and open modals) with a >250 ms delayed
> whisper hint.
>
> [!decision] ctrl_g_leader = disabled Default settings set `enableCtrlGLeader: false`.
> The `Ctrl+G` Scope prefix code still ships behind the Settings toggle so users can opt
> in at any time, while out-of-the-box access uses `Bob Snippets: Insert snippet…`.

> [!decision] em_dash_coexistence = coexist `bob-snippets` keeps `--` enabled for direct
> `Tab` under the attached-prose suffix guard (`word--` → `word—`; bare `--`, `--3`,
> `---`, `<!--` vetoed) while `bob-ledger-tools` continues owning isolated `-` → `— ` at
> `Prec.highest`.
>
> [!decision] em_dash_coexistence = ledger_only Include `"--"` in Obsidian's default
> `directTabDenylist` (merged with any denylist from `english_word_direct_tab`) so
> direct `Tab` does not expand `word--` by default, while `--` remains selectable from
> the Picker and re-enableable in Settings.

> [!decision] reload_failure_policy = retain_and_fallback On missing `snipstop` binary
> or missing config file, load the built-in `--` → `—` fallback snapshot (when Direct
> Tab is enabled). On failed strict check or malformed export during reload, retain the
> last-good snapshot and mark status `stale` (`Stale · reload failed`) without popping
> typing-time `Notice` toasts.
>
> [!decision] reload_failure_policy = disable_on_error On missing `snipstop`
> binary/config or failed strict check/export during reload, install an empty snapshot
> (no built-in `--` fallback) and mark status `error`, keeping `Tab` purely native until
> a clean reload succeeds.

> [!decision] record_obsidian_decision In Phase 5 (`docs-and-rollout`), author
> `sase/memory/decisions/obsidian-snippets-use-warm-snipstop-snapshots.md` in `bob-cli`
> documenting Obsidian's warm `--scope obsidian` snapshot boundary, `Prec.high`
> precedence below `bob-ledger-tools`, and zero-subprocess keystroke rule, linking
> `[[decisions:mac-capture-is-a-thin-client]]` and
> `[[decisions:capture-keystrokes-have-latency-budgets]]`, then run `sase memory init`.
>
> [!decision] record_obsidian_decision = no Do not create or modify any files under
> `sase/memory/` in `bob-cli`; leave companion decision records to sibling task
> `~/bob/sase.md#^snipstop-decisions`.

_(Note on Q6 nesting overflow: per the report's defended safeguard, `030-session.js`
refuses a 9th nested expansion cleanly at `MAX_SESSION_DEPTH = 8`, keeping the active
field and all 8 outer sessions intact rather than silently evicting unfinished outer
stops.)_

---

## Repository & Build Rules

- All plugin source, fixtures, tests, bundle budgets, and plugin docs live in the linked
  `bob-plugins` repo. Every phase worker must open `bob-plugins` via `/sase_repo`
  (`sase repo open bob-plugins -r "<reason>"`) and read its `AGENTS.md` before editing.
- Keep every source fragment in `plugins/bob-snippets/src/` at or below **1,000 lines**
  (`scripts/build-plugins.mjs` enforces this limit). Never hand-edit generated
  `plugins/bob-snippets/main.js`; regenerate it via `npm run build`.
- Never log or display raw snippet bodies in notices, console errors, or Settings
  diagnostics (only counts, revisions, triggers, and error categories).
- Keep all unit test runs hermetic (`npm ci` once per fresh checkout, then
  `npm run build`, `npm test`, `npm run validate`). Never open or mutate `~/bob` during
  automated tests or E2E runs.

### Planned Fragment Layout (`plugins/bob-snippets/src/fragments.json`)

1. `010-load.js` — Defensive requires (`obsidian`, `@codemirror/state`,
   `@codemirror/view`, `@codemirror/language`, `@codemirror/commands` /
   `@codemirror/history`, desktop-guarded Node `child_process`, `fs`, `os`, `path`),
   constants, default settings (honoring accepted plan decisions).
2. `020-catalog-model.js` — Schema v1 validation, CRLF normalization, UTF-16
   surrogate-pair bounds validation, `#{...}` / `#[...]` quarantine filter, immutable
   indexes (`wordMap`, longest-first `suffixEntries`, `maxTriggerLen`, `canonicalRows`),
   built-in `--` → `—` fallback snapshot, and Capture-parity 3-tier Picker ranker.
3. `030-session.js` — Pure UTF-16 nested session engine (`planRich` + continuation-line
   indent shifting, `expandRich`, `advance`, `advanceForEditor`, `retreat`, `applyEdit`,
   16-entry undo checkpoint ring, `fieldIndicator` + nested breadcrumb model).
4. `040-prose-guard.js` — Pure AST + line-lexical + word/suffix boundary + multiline
   standalone-line + table + Bank Month Row guard.
5. `050-store.js` — Executable & config path resolvers, paired async `check --strict` +
   `export` runner (stat race guard, 5 s / 4 MiB bounds, single-flight + 1 queued
   refresh, monotonic generation counter), and parent-directory `fs.watch` (250 ms
   debounce, zero polling timers).
6. `060-cm6-extension.js` — `snippetSessionField` (`StateField`), `Prec.high`
   `Tab`/`Shift-Tab` keymap, Vim Insert gate, two-stage `Esc`/`Ctrl+[` with 1-char
   stepback grace, `isolateHistory.of("full")` dispatch, `O(1)` idle fast path,
   zero-shift tabstop decorations, and optional 180 ms expansion shimmer.
7. `070-status-pill.js` — Idle-hidden status-bar session capsule with nested
   breadcrumbs, Vim Normal pause state, click-to-exit, and `aria-live="polite"`.
8. `080-picker-modal.js` — Fixed 5-row Snippet Picker modal, plain-DOM text-node preview
   well, uppercase alias auto-flip & `Shift+Enter`, preimage-checked insertion, `Ctrl+E`
   open config, `decisions:q-and-ctrl-bracket-mirror-esc` close routing, and toggleable
   `Ctrl+G` → `S` / `R` Scope prefix with >250 ms delayed whisper hint.
9. `090-settings.js` — `PluginSettingTab` (_Settings → Bob Snippets_).
10. `100-plugin.js` — `BobSnippetsPlugin` lifecycle, literal commands, frozen
    `api.snippets` v1 surface, and `bob-snippets:api-changed` events.
11. `110-exports.js` — CommonJS `module.exports` default plugin + `__test__` / helper
    exports for unit suites.

---

## Phase Details

### Phase 1: `core-engine` (`size: medium`, `depends_on: []`)

**Scope & Deliverables (in `bob-plugins`, plus read-only open of `snipstop` via
`/sase_repo`):**

1. Open `snipstop` via
   `sase repo open snipstop -r "Vendor fixtures/golden_vectors.json for bob-snippets parity tests"`
   and copy `fixtures/golden_vectors.json` byte-for-byte into
   `bob-plugins/scripts/fixtures/snipstop-golden-vectors.json`.
2. Scaffold `plugins/bob-snippets/`:
   - `manifest.json`:
     `{ "id": "bob-snippets", "name": "Bob Snippets", "version": "0.1.0", "minAppVersion": "1.8.7", "description": "Expand Snipstop text snippets with nested tabstops and a searchable picker in Obsidian.", "author": "Bryan", "isDesktopOnly": true }`.
   - `styles.css`: empty placeholder stylesheet with header comment (required by
     `copyPlugin` / `bob plugins sync` conventions).
   - `src/fragments.json` listing `010-load.js`, `020-catalog-model.js`,
     `030-session.js`, `040-prose-guard.js`, `050-store.js`, `100-plugin.js`,
     `110-exports.js`.
3. Implement `010-load.js`:
   - Defensive `try/catch` requires for `obsidian`, `@codemirror/state`,
     `@codemirror/view`, `@codemirror/language` (`syntaxTree`), `@codemirror/commands` /
     `@codemirror/history` (`isolateHistory`), and desktop-guarded Node `child_process`,
     `fs`, `os`, `path`.
   - Default settings object reflecting accepted plan decisions (`executablePath: ""`,
     `configPath: ""`, `directTabMode`, `directTabDenylist`, `directTabAllowlist: []`,
     `enableCtrlGLeader`, `skipTables: true`, `showTabstopHints: true`,
     `showExpansionShimmer: true`).
4. Implement `020-catalog-model.js`:
   - Strict validator for
     `snipstop export --scope obsidian --format json --offsets utf16`
     (`schema_version === 1`, `profile === "obsidian"`, string `revision`, array
     `entries`).
   - Normalize/reject CRLF (`\r\n` / `\r`) before validating stop offsets; verify every
     `stop.location`, `stop.length`, and `exit_utf16` is a finite non-negative integer
     within `[0, text.length]` and never splits a UTF-16 surrogate pair (high surrogate
     `0xD800..0xDBFF` followed by low surrogate `0xDC00..0xDFFF`).
   - Quarantine any entry whose exported `text` matches
     `/#\{[A-Za-z_][A-Za-z0-9_]*\}|#\[[^\]]*\]/`, recording `skippedCount` without
     logging bodies.
   - Build immutable frozen snapshot: `wordMap` (`Map<string, Entry>`), `suffixEntries`
     (sorted longest-first), `maxTriggerLen`, `canonicalRows` (grouped by `canonical`
     with `capitalizedEntry` pairing matching `CaptureSnippetPickerRanker.swift`),
     `revision`, `tabMode`, `source` (`"cli" | "fallback" | "empty"`), `skippedCount`.
   - Implement `buildFallbackSnapshot()` (single `--` → `—` suffix entry, honoring
     `reload_failure_policy`) and `rankPickerRows(canonicalRows, query)` (3-tier: exact
     trigger → prefix trigger → case-insensitive body/description substring,
     alphabetical tie-break on `canonical`, uppercase first-char query auto-flip via
     `displayEntry(row, query, { forceCapitalized })`).
5. Implement `030-session.js`:
   - Port `snipstop-core/src/session.rs` (`plan_rich_snippet_expansion`, `expand_rich`,
     `advance`, `retreat`, `apply_edit`, `remap_sticky_right`, `remap_sticky_left`) and
     `CaptureSnippetSession.swift` (`advanceForEditor`, `fieldIndicator`) in pure UTF-16
     JS.
   - Continuation-line indentation helper `applyContinuationIndent(entry, lineIndent)`:
     for multiline `text` containing `\n`, prefix every continuation line after `\n`
     with `lineIndent` (`[ \t]*`) and shift each stop's `location`, `length` (when
     spanning `\n`), and `exit_utf16` by
     `newlinesBeforeUtf16(before, offset) * lineIndent.length`.
   - Enforce `MAX_SESSION_DEPTH = 8` by refusing a 9th nested expansion cleanly (keeping
     the current field and all 8 outer sessions intact; `golden_vectors.json` only nests
     to depth 2 so 100% vector parity is preserved).
   - Implement a bounded 16-entry undo checkpoint ring storing pre-expansion session
     snapshots keyed by document revision/edit metadata for clean Undo restoration.
   - Expose `sessionBreadcrumb(session)` returning active stack segments
     (`[{ current, total, trigger }]`) for the status pill.
6. Implement `040-prose-guard.js`:
   - Match resolution `resolveTriggerAt(snapshot, lineText, caretCh, context)`: checks
     `wordMap` and longest-first `suffixEntries` (no fallback to a shorter suffix if a
     longer suffix matched and was vetoed), applies `directTabMode`,
     `directTabDenylist`, `directTabAllowlist`, and `entry.direct_tab`.
   - Word boundaries (matching `CaptureSnippetProseGuard.swift`): exact case-sensitive
     ASCII word token; left neighbor must be line start, whitespace, `(`, `"`, `'`, `—`,
     `–`, or single `[` (not `[[`); right neighbor must be line end, whitespace, or
     non-word punctuation (blocking `_`, Unicode `\p{L}`, `\p{N}`).
   - Suffix boundaries: for `--`, left neighbor must exist, be non-whitespace, and not
     be `-` or `<!`; right neighbor must not be `-` or ASCII digit `0–9`; line must not
     be standalone `--` or `--<digits>`.
   - Multiline body guard: when `entry.text.includes("\n")`, direct `Tab` requires
     `linePrefix` (`lineText.slice(0, triggerStart)`) to match `/^[ \t]*$/` and
     `lineSuffix` (`lineText.slice(caretCh)`) to be empty.
   - AST check via injected/loaded `syntaxTree(state).resolveInner(pos, -1)` at both
     `triggerStart` and `caretPos`: veto ancestor node names containing `frontmatter`,
     `code`, `formatting-code`, `math`, `comment`, `url`, `link`, `tag`, or (when
     `skipTables` is true) `table`.
   - Line-lexical fallback: odd unescaped backticks before `triggerStart`; unclosed
     `[[…]]`, `((…))`, `[k:: v]`, `(k:: v)`, or `<!-- … -->` enclosing trigger;
     whitespace-delimited token starting with `@`, `#`, `%`, `/`, `^`, `~`, `&`, `*`,
     `=` or containing `/` or `://`.
   - Bank Month Row guard: call
     `app?.plugins?.plugins?.["bob-ledger-tools"]?.bankExpansionGuardTripped?.(editor, path)`
     when loaded, with a pure standalone `bank/YYYY-MM.md` transaction/stub/amount line
     fallback when unloaded.
7. Implement `050-store.js`:
   - `resolveExecutable(override, env, fs)` matching
     `SnipstopExecutableResolver.swift` + `bob-command-mode/src/030-bob-env.js`:
     validated absolute override after `~` expansion (never read from vault notes, never
     pass `--project-dir`), then `~/.cargo/bin/snipstop`, `~/.local/bin/snipstop`,
     `~/bin/snipstop`, `/opt/homebrew/bin/snipstop`, `/usr/local/bin/snipstop`, then
     `snipstop` on `PATH` with candidate dirs prepended.
   - `resolveConfigPath(override, env, home)`: explicit override → `$SNIPSTOP_CONFIG` →
     `${XDG_CONFIG_HOME:-~/.config}/snipstop/snippets.yml`.
   - Async `reload()` runner using `execFile` (no shell, `timeout: 5000`,
     `maxBuffer: 4 * 1024 * 1024`): stat config `(dev, ino, size, mtimeMs)` before →
     `snipstop check --scope obsidian --strict --json` (with `--config <path>` when
     overridden) → `snipstop export --scope obsidian --format json --offsets utf16` →
     stat config after (retry once on mid-save mismatch). Enforce single-flight + at
     most 1 queued refresh with monotonic generation IDs. Honor `reload_failure_policy`
     on errors/missing CLI.
   - Parent-directory `fs.watch` on the deepest existing ancestor of `configPath` with
     250 ms debounce and zero polling timers; re-root watcher when `snipstop/` is
     created; expose `checkOnFocus()` coalesced `stat` check when initially absent; tear
     down cleanly in `dispose()`.
8. Minimal bootstrap `100-plugin.js` & `110-exports.js` so `main.js` compiles and
   exports all core modules cleanly.
9. Write unit test suites and register them in `package.json` `test:unit`:
   - `scripts/test-bob-snippets-catalog.cjs` — schema validation, surrogate-pair bounds
     rejection, CRLF handling, `#{...}`/`#[...]` quarantine, fallback snapshot, and
     3-tier Picker ranker + uppercase flip.
   - `scripts/test-bob-snippets-session.cjs` — 100% parity against every UTF-16
     `expansion` and `session_traces` vector in
     `scripts/fixtures/snipstop-golden-vectors.json` (`🧭`, `👩‍💻`, `👨‍👩‍👧‍👦`, `$2 / $1`,
     trailing `$0` coalescing, nested push/retreat/advance), plus `advanceForEditor()`,
     indented multiline `cb`/`cbb`, depth-8 overflow policy, and 16-entry undo
     checkpoint ring.
   - `scripts/test-bob-snippets-prose-guard.cjs` — positive/negative matrix covering AST
     nodes, line-lexical fallbacks, wikilinks, block refs, Dataview fields, Bob sigils,
     tables, `bank/YYYY-MM.md` rows (with and without `bob-ledger-tools`), `-` vs
     `word--` vs `--` vs `--3` vs `---` vs `<!--`, multiline standalone line rule,
     Unicode word neighbors, and denylist/mode toggles.
   - `scripts/test-bob-snippets-store.cjs` — executable/config resolution, paired
     `check --strict` + `export` execution (stubbed `execFile`), stat-race retry,
     single-flight coalescing, broken YAML retention / error policy, missing CLI
     fallback, and parent-dir `fs.watch` debounce/teardown without polling timers.
10. Add initial `bob-snippets` budget entry (`ceil(bytes * 1.05)`) to
    `scripts/plugin-bundle-budgets.json`, run `npm run build`, `npm run docs:gen`,
    `npm test`, and `npm run validate` until all pass.

---

### Phase 2: `cm6-editor-and-pill` (`size: medium`, `depends_on: [core-engine]`)

**Scope & Deliverables (in `bob-plugins`):**

1. Implement `060-cm6-extension.js`:
   - Define `snippetSessionField` (`StateField`) storing
     `{ session, checkpoints, paused, shimmerRange, triggerNames }` or `null` when idle.
   - **Zero-cost idle invariant:** When `value === null` and the transaction carries no
     `setSessionEffect`, `StateField.update` returns `null` immediately (`O(1)`, zero
     `doc.toString()`, decorations provider returns `Decoration.none` by reference, zero
     layout/selection listeners).
   - **Transaction remapping:** When active and `tr.docChanged`, feed every
     `(fromA, toA, fromB, toB)` from `tr.changes.iterChanges(...)` directly into
     `session.applyEdit(fromA, toA, toB - fromB)` (never `ChangeSet.mapPos(pos, +1)`).
     Clear session on multi-cursor creation, full external document replacement, or
     selection moving outside `[outerStart, outer.end]` — applying the **1-character
     line-local left grace margin** `Math.max(line.from, outer.start - 1)` when in Vim
     Normal mode (`paused: true`) so Insert→Normal `Esc` stepback at offset 0 never
     kills the session!
   - **Undo / Redo handling:** Dispatch expansions with `isolateHistory.of("full")`
     (when available) and `userEvent: "input.complete"`. On `tr.isUserEvent("undo")`,
     check the 16-entry checkpoint ring to restore the pre-expansion parent session
     cleanly; on `tr.isUserEvent("redo")`, do not resurrect stale stop cursors.
   - **`Prec.high` keymap (`Tab`, `Shift-Tab`, `Escape`, `Ctrl-[`):**
     - `Tab`: check open suggest/completion popup (`.suggestion-container`,
       `.cm-tooltip-autocomplete`, `app.workspace.editorSuggest?.currentSuggest`), IME
       (`view.composing`), and Vim mode (`cm.cm.state.vim` / CodeMirror-Vim state: allow
       only when Vim is disabled or strictly
       `insertMode && !visualMode && !replaceMode`).
       - If single collapsed caret and prose-safe trigger matches (and if active,
         contained in innermost session span): expand via single CM6 transaction (with
         multiline continuation indentation for `\n` entries), push onto session stack,
         and return `true`.
       - Else if active session exists and selection is single collapsed caret or
         contained within the active stop (handling ranged `${1:default}` placeholders
         cleanly, even inside fenced code like `cb`): call `advanceForEditor()`, select
         next stop or place caret at `exit` & clear on trailing `$0`, and return `true`.
       - Else return `false` (yield to native Obsidian `Tab`).
     - `Shift-Tab`: if active session exists (same popup/IME/Vim-Insert gates), retreat
       to `index - 1` and reselect its mapped span; at `index === 0`, keep selection at
       stop 1 and return `true` without outdenting. Outside a session, return `false`.
     - `Escape` / `Ctrl-[`: when active session exists:
       - If Vim mode is enabled and currently in Insert mode: mark session
         `paused: true` and return `false` so Vim transitions cleanly to Normal mode.
       - If Vim mode is enabled and in Normal mode (no open modal/suggest and no pending
         operator/count): clear session and return `false` (or consume cleanly without
         disrupting Normal state).
       - If Vim mode is disabled: clear session and return `true`.
   - **Zero-shift tabstop decorations
     (`EditorView.decorations.from(snippetSessionField, ...)`):**
     - Active ranged/populated stop:
       `Decoration.mark({ class: "bob-snippets-stop-active" })`.
     - Upcoming ranged stops:
       `Decoration.mark({ class: "bob-snippets-stop-upcoming" })`.
     - Empty upcoming stops: zero-width `Decoration.widget` hairline tick (`0px`
       horizontal advance, `bob-snippets-stop-tick`).
     - Distinct `$0` exit stop: faint hairline tick (`bob-snippets-stop-exit-tick`).
     - Optional 180 ms expansion shimmer mark (`bob-snippets-shimmer`, cleared by
       timeout / next edit, disabled by setting or `prefers-reduced-motion: reduce`).
     - Invariant: zero placeholder bytes ever written to the document.
2. Implement `070-status-pill.js`:
   - Creates one Obsidian status-bar element (`this.addStatusBarItem()`) hidden
     (`display: none`) whenever no numbered tabstop session is active.
   - Renders `⇥ 1/2 · send` (`tabular-nums`, amber `⇥`, muted canonical trigger), nested
     breadcrumb `⇥ 1/1 · cmd › 1/2 · keys`, or dimmed `⇥ 1/2 · Esc clear` when paused in
     Vim Normal mode.
   - Updates `aria-live="polite"` region announcing `"Field k of N"` on stop
     transitions; clicking the capsule clears the active session and restores editor
     focus.
3. Add theme-native CSS to `plugins/bob-snippets/styles.css` using Obsidian variables
   (`--color-orange`, `--text-faint`, `color-mix`, `prefers-reduced-motion: reduce`),
   zero horizontal padding/shift on marks and widgets.
4. Wire `060-cm6-extension.js` and `070-status-pill.js` into `src/fragments.json` and
   `100-plugin.js` (`onload` registers CM6 extension immediately against fallback
   snapshot, runs initial async refresh inside `workspace.onLayoutReady()`, cleans up
   watchers/timers/pill on `onunload()`).
5. Write `scripts/test-bob-snippets-cm6.cjs` (registered in `package.json` `test:unit`):
   - Real `@codemirror/state` + `@codemirror/view` integration tests paired with
     `bob-ledger-tools`'s `Prec.highest` Tab keymap!
   - Verifies `se5`/`d0`/`ta`/lone `-` yield to `bob-ledger-tools`, while `word--`,
     `fe`, and `cb` expand via `bob-snippets`.
   - Verifies `d0<Tab>` typed inside an active Snipstop field expands via
     `bob-ledger-tools` while outer Snipstop stops remap accurately.
   - Verifies `${1:ta}` / `${1:default}` non-empty selection advances via `bob-snippets`
     (`bob-ledger-tools` `hasSingleCursor` returns `false`).
   - Verifies `cb<Tab>` tabstops `$1` and `$2` advance cleanly _inside_ fenced-code AST
     nodes and exit past closing ` ``` ` on final `Tab`.
   - Verifies `Shift-Tab` retreats preserving edited text and consumes at stop 1 without
     outdenting.
   - Verifies 1-step Undo restores trigger text and parent session checkpoint, Redo does
     not resurrect stale stops.
   - Verifies Vim Insert `Esc` preserves session across 1-char stepback at `outer.start`
     → Normal `Esc` clears session.
   - Verifies `O(1)` idle `StateField.update` returns exact `null` and `Decoration.none`
     reference without touching `doc.toString()`.
6. Update `scripts/plugin-bundle-budgets.json`, run `npm run build`, `npm test`, and
   `npm run validate`.

---

### Phase 3: `picker-settings-api` (`size: medium`, `depends_on: [cm6-editor-and-pill]`)

**Scope & Deliverables (in `bob-plugins`):**

1. Implement `080-picker-modal.js`:
   - **Fixed 5-row Snippet Picker modal** (`Modal` subclass, ~34rem max-width, fixed row
     viewport height so filtering never jitters):
     - Uses `rankPickerRows` over the warm snapshot's `canonicalRows`; empty query lists
       all canonical entries alphabetically.
     - Typing an uppercase-initial query (`Fe`) auto-flips row trigger and preview to
       its exported capitalized alias (`For example`); `Shift+Enter` inserts the
       capitalized variant even from a lowercase query.
     - Each row displays monospace trigger, single-line composed summary (with `↵` glyph
       for multiline and quiet `picker only` pill when `direct_tab === false`), and
       right-aligned `⇥ N` numbered stop count.
     - Below the 5 rows, a calm monospace **preview well** renders the full untruncated
       composed body using **plain DOM text nodes and spans only** (never
       `MarkdownRenderer`, preventing embed/transclusion side effects), painting
       warm-amber pill badges for `$1` / `${1:default}` and faint `$0`.
     - Header/footer shows quiet status pill when snapshot is `Stale · reload failed` or
       `Fallback`, plus concise keyboard legend.
   - **Origin capture & safe insertion:**
     - Captures
       `{ view, filePath, docLength, docSlicePreimage, selectionFrom, selectionTo, sessionSnapshot, catalogRevision }`
       on open.
     - On `Enter`, `Tab`, or row click: revalidates target view, file path, document
       length, and range preimage. Replaces explicit selection or inserts at saved caret
       (applying multiline continuation indentation and starting a tabstop session if
       the snippet has stops; bypassing `direct_tab: false` and `skipTables` while
       refusing frontmatter/fence-corrupting positions). If the underlying note changed
       while open, refuses cleanly with a quiet inline banner inside the modal without
       mutating the editor.
   - **Keyboard & `decisions:q-and-ctrl-bracket-mirror-esc` compliance:**
     - `ArrowUp`/`ArrowDown` and `Ctrl+N`/`Ctrl+P` navigate rows; `Enter`/`Tab` insert;
       `Shift+Enter` inserts capitalized alias; `Ctrl+E` opens `snippets.yml`.
     - `Esc` and `Ctrl+[` always close through Esc's dispatch and restore editor focus
       and any prior session.
     - `q` types normally inside the search `<input>` (and any
       `textarea`/`select`/`[contenteditable]` inside the modal) and closes through
       Esc's dispatch whenever focus leaves text controls; `q` is never bound to any
       other key or hint badge.
   - **Toggleable `Ctrl+G` → `S` / `R` Scope leader:**
     - Controlled by `settings.enableCtrlGLeader` (default governed by `ctrl_g_leader`).
     - Follows `bob-navigation-hotkeys/src/687-plugin-window-prefix.js` Scope +
       overlay-guard pattern: arms only in active Markdown views in Insert or Normal
       mode (never in Vim Visual/Visual-Line/Visual-Block mode, never when
       modals/prompts/menus/suggest popups/Bob cards are open).
     - Pressing `Ctrl+G` pushes a temporary `Scope`, shows a >250 ms delayed whisper
       hint (`⌃G · S insert snippet · R reload catalog`), dispatches `S` → open Snippet
       Picker, `R` → reload catalog with quiet status notice, and cancels cleanly on
       `Esc`, `Ctrl+[`, `q`, or any unbound key (consuming the key or cleaning up
       deterministically without leaking the Scope).
2. Implement `090-settings.js` (`BobSnippetsSettingTab` extending `PluginSettingTab`):
   - Read-only status banner showing catalog health
     (`113 snippets · obsidian · a1b2c3d4`, skipped quarantine count when > 0, or
     `Stale · reload failed` / `Fallback (-- only)` — never raw bodies), with **Reload**
     and **Open `snippets.yml`** buttons.
   - Controls for: `snipstop` executable path override, `snippets.yml` config path
     override, `Direct Tab mode` (`Follow snipstop config` / `Suffix & allowlist only` /
     `Picker only` / `Off`), `Local direct-Tab denylist` (comma-separated triggers),
     `Local direct-Tab allowlist` (shown/active for suffix-and-allowlist mode),
     `Enable Ctrl+G S leader`, `Skip direct Tab in Markdown tables`,
     `Show tabstop hints`, and `Show expansion shimmer`.
   - Changing path overrides or settings persists via `saveData` and refreshes
     store/decorations immediately.
3. Complete `100-plugin.js` & `110-exports.js`:
   - Register four command-palette commands with **static string literals** (required by
     `scripts/docs-inventory.mjs`):
     - `insert-snippet` — `"Insert snippet…"`
     - `expand-at-cursor` — `"Expand snippet at cursor"`
     - `reload-catalog` — `"Reload snippet catalog"`
     - `open-config` — `"Open snippets.yml"`
   - Expose frozen
     `this.api = Object.freeze({ snippets: Object.freeze({ version: 1, snapshot, status, resolveAt, rankPicker, openPicker, reload, onChange }) })`
     and trigger `app.workspace.trigger("bob-snippets:api-changed")` on `onload()` and
     `onunload()` (matching `docs/develop/plugin-apis.md`).
4. Add Picker, whisper hint, and Settings styles to `plugins/bob-snippets/styles.css`.
5. Write unit tests registered in `package.json` `test:unit`:
   - `scripts/test-bob-snippets-picker.cjs` — fixed 5-row rendering, plain-DOM text-node
     preview safety (verifying markdown/embed strings like `![[foo]]` render literally
     without `MarkdownRenderer`), uppercase query auto-flip, `Shift+Enter` capitalized
     insert, preimage mismatch refusal, `Up`/`Down`/`Ctrl+N`/`Ctrl+P`/`Ctrl+E`,
     `Esc`/`Ctrl+[`/`q` close parity (text input vs non-text focus), and `Ctrl+G` →
     `S`/`R` leader with Visual-mode & modal exclusions and >250 ms hint timer cleanup.
   - `scripts/test-bob-snippets-settings-api.cjs` — settings load/save defaults
     (honoring accepted plan decisions), path override reload trigger, status banner
     redaction (no bodies), and `api.snippets` v1 frozen contract + `onChange` /
     `bob-snippets:api-changed` lifecycle.
6. Update `scripts/plugin-bundle-budgets.json`, run `npm run build`, `npm run docs:gen`,
   `npm test`, and `npm run validate`.

---

### Phase 4: `obsidian-e2e` (`size: medium`, `depends_on: [picker-settings-api]`)

**Scope & Deliverables (in `bob-plugins`):**

1. Create `scripts/obsidian-snippets-e2e.cjs` (modeled on
   `scripts/obsidian-copy-chips-e2e.cjs`) and offline self-test wrapper
   `scripts/test-obsidian-snippets-e2e.cjs` (wired into `package.json` `test:unit`, plus
   `"test:e2e:snippets": "xvfb-run -a node scripts/obsidian-snippets-e2e.cjs"`):
   - Spins up an isolated `/tmp` scratch vault, scratch profile, and synthetic
     `SNIPSTOP_CONFIG` fixture (never opening `~/bob` or mutating the user's real
     `snippets.yml`).
   - Copies built `bob-snippets`, `bob-ledger-tools`, and `bob-emoji` into the scratch
     vault so real multi-plugin `Tab` precedence and suggest-popup coexistence are
     exercised live.
   - Supports `--self-test` (offline checks without launching Obsidian) and full CDP
     execution under `xvfb-run -a`.
2. Exercise and assert every real-Obsidian scenario in **Source mode AND Live Preview**,
   with **`vimMode: true` AND `vimMode: false`**:
   - Direct `Tab` expansion: `fe<Tab>` → `for example`, `Fe<Tab>` → `For example`,
     `word--<Tab>` → `word—`, bare `--<Tab>` / `---<Tab>` vetoed.
   - Nested 2-field expansion + `Tab` / `Shift-Tab` traversal (including `Shift-Tab`
     consuming at stop 1 without outdenting).
   - Multiline `cb<Tab>` → type language in `$1` → `Tab` inside newly inserted fenced
     code block → type body in `$2` → `Tab` exits past closing ` ``` ` and clears status
     pill (also verify indented `    cb<Tab>` preserves continuation indent).
   - **Critical `@replit/codemirror-vim` `${1:default}` probe:** Expand a snippet
     containing a ranged default `${1:placeholder}` in Vim Insert mode, type replacement
     text immediately, and verify the default is replaced cleanly without slipping into
     Vim Visual mode. If `@replit/codemirror-vim` enters Visual mode on a programmatic
     CM6 selection in Insert mode, fix the ranged-stop selection / first-keystroke
     handling in `plugins/bob-snippets/src/060-cm6-extension.js` and add a matching
     regression test until real Obsidian passes cleanly!
   - Two-stage Vim `Esc`: Insert `Esc` keeps session alive across 1-char cursor stepback
     (even when `$1` begins at `outer.start`, showing dimmed pill), Normal `Esc` clears
     session and hides pill.
   - Single-step Undo (`u` in Vim Normal / `Ctrl+Z` in non-Vim) reverts expansion
     cleanly in one step.
   - Coexistence: `[[` wikilink popup and `:` (`bob-emoji`) suggest popup beat
     `bob-snippets` on `Tab`; `bob-ledger-tools` `d0<Tab>` and lone `-<Tab>` beat
     `bob-snippets` on `Tab`.
   - Snippet Picker & `Ctrl+G S` (when enabled, or via command palette if
     `ctrl_g_leader = disabled`): open, filter, uppercase flip (`Fe`), insert, and
     dismiss via `Esc`, `Ctrl+[`, and non-input `q`.
3. Run the full real-Obsidian verification gates:
   - `xvfb-run -a node scripts/obsidian-snippets-e2e.cjs`
   - `xvfb-run -a npm run smoke:obsidian` (confirming `bob-snippets` loads cleanly
     alongside all 12 other Bob plugins with zero uncaught errors or heap regressions)
   - Update `scripts/plugin-bundle-budgets.json` if any CM-Vim fix changed bundle bytes,
     then run `npm run build`, `npm test`, and `npm run validate`.

---

### Phase 5: `docs-and-rollout` (`size: small`, `depends_on: [obsidian-e2e]`)

**Scope & Deliverables (across `bob-plugins`, `chezmoi`, `~/bob`, and optionally
`bob-cli` if `record_obsidian_decision = true`):**

1. **`bob-plugins` documentation & final gates** (opened via `/sase_repo`):
   - Add `"bob-snippets"` entries to `PURPOSES` and `PAGE_DESCRIPTIONS` in
     `scripts/docs-inventory.mjs`.
   - Author complete user reference in `docs/bob-snippets.md` preserving
     `<!-- BEGIN GENERATED: facts -->` and `<!-- BEGIN GENERATED: commands -->`,
     documenting `Tab`/`Shift-Tab` precedence, Prose Guard exclusions, multiline
     `cb`/`cbb`, Vim two-stage `Esc`, Snippet Picker & `Ctrl+G S`, Settings, and
     troubleshooting (`snipstop check --scope obsidian --strict`).
   - Add `Bob Snippets` (`bob-snippets.md`) to `docs/nav.yml` in alphabetical plugin
     order (after `Bob Project Tasks`).
   - Update `README.md` line 3 from `"twelve custom Obsidian plugins"` to
     `"thirteen custom Obsidian plugins"`.
   - Update `docs/develop/editor-performance.md` Production update inventory with
     `plugins/bob-snippets/src/060-cm6-extension.js` (documenting `StateField` /
     `Prec.high` keymap, `O(1)` idle return, zero `doc.toString()`, and
     `Decoration.none` reuse).
   - Update `docs/develop/plugin-apis.md` with a `## Bob Snippets` section documenting
     `bob-snippets.api.snippets` v1 (`snapshot`, `status`, `resolveAt`, `rankPicker`,
     `openPicker`, `reload`, `onChange`) and workspace event `bob-snippets:api-changed`.
   - Verify final `scripts/plugin-bundle-budgets.json` (`bytes`,
     `ceiling: ceil(bytes * 1.05)`, and `sha` for `bob-snippets`).
   - Run `npm run build`, `npm run docs:gen`, `npm test`, `npm run validate`, and
     `BOB_CLI_DIR=<bob-cli checkout> npm run docs:check`.
2. **`chezmoi` configuration** (opened via `/sase_repo`, read `chezmoi/AGENTS.md`
   first):
   - Add `- bob-snippets` to `plugins.sync:` in `home/dot_config/bob/config.yml`
     (alphabetically between `bob-project-tasks` and `bob-vim-surround`).
   - Apply the updated config to `~/.config/bob/config.yml` (matching the edited
     `dot_config/bob/config.yml`) so `bob plugins sync` recognizes `bob-snippets` on
     this host. (Note for epic landing: after the `chezmoi` commit lands on master, run
     `chezmoi update -a --force` per `chezmoi/AGENTS.md`.)
3. **Vault rollout (`~/bob`):**
   - Add `.obsidian/plugins/bob-snippets/` to `~/bob/.gitignore` (alphabetically between
     `bob-project-tasks` and `bob-vim-surround`).
   - Add `"bob-snippets"` to `~/bob/.obsidian/community-plugins.json`.
   - Run `bob plugins sync -n -p bob-snippets -r <opened bob-plugins checkout>` and
     confirm zero `vault_ignore` and zero `disabled_warning` messages in
     `bob plugins sync -n -d -p bob-snippets -r <opened bob-plugins checkout> -f json`.
     (Note for epic landing: re-run `bob plugins sync` after `bob-plugins` lands on
     master so `.bob-deploy.json` records the clean master commit.)
4. **Optional `bob-cli` memory strand (only when `record_obsidian_decision = true`):**
   - Follow `/sase_memory_write`: create
     `sase/memory/decisions/obsidian-snippets-use-warm-snipstop-snapshots.md`, link
     `[[decisions:mac-capture-is-a-thin-client]]` and
     `[[decisions:capture-keystrokes-have-latency-budgets]]`, and run
     `sase memory init`.
   - When `record_obsidian_decision = false` (default), make **no** memory edits in
     `bob-cli`; if the decisions block reports no human reviewed the plan, record a
     `PROPOSED FOLLOW-UP:` note on the phase bead per `/sase_memory_write`.

---

## Deferred Follow-Ups (Out of Scope for v1)

- **Phase 2 modal `<input>`/`<textarea>` prose fields:** Wire `bob-navigation-hotkeys`'s
  `proseField` controller
  (`plugins/bob-navigation-hotkeys/src/189b-prose-field-controller.js`) to consume
  `app.plugins.plugins["bob-snippets"]?.api?.snippets` v1 (~40 lines once v1 is live).
- **Upstream `snipstop --profile obsidian`:** Only needed later if Obsidian-specific
  `snippets.yml` policy diverges from `--scope obsidian` + strict check + `#{...}`
  quarantine.
- **Companion decision memory strands:** Tracked independently under
  `~/bob/sase.md#^snipstop-decisions` unless `record_obsidian_decision` is turned on
  during plan review.
