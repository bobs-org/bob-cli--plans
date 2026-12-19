---
tier: epic
title: Flagged bank row groups
goal: "Mark one or more bank rows across the bank month editor and Category Card, flag
  them in one atomic guarded `bob bank flag` write into an unstamped `NEW`
  morning-review task with bidirectional `|⚑` wikilinks, and derive resolved flag state
  at read time with zero rewrites back to `bank/YYYY-MM.md`.

  "
decisions:
  editor_trigger_key:
    ask: Which keymap should trigger the Bank Flag Card from the editor?
    choices:
      alt_f:
        Delegate Alt+F on bank notes via api.bank v3, paired with Alt+M mark and
        Category Card !
      alt_shift_f:
        Bind standalone Alt+Shift+F only, leaving Alt+F untouched on bank notes
      vim_gf:
        Bind gm and gF in obsidian_vimrc.md (Normal mode only; unavailable in Visual
        mode)
    default: alt_f
    why:
      Pairs with Alt+M, reuses macOS-safe KeyF capture, and mirrors Ctrl+Enter
      delegation.
    answer: alt_f
  default_destination_home:
    ask: How should the Bank Flag Card choose the initial destination task home?
    choices:
      fixed_cash:
        Always default to cash (bank.md parent) with kelly and recent homes one Tab away
      remember_last:
        Persist the last-used flag destination across sessions as the default on Enter
    default: fixed_cash
    why: Keeps fast Enter deterministic on cash while keeping kelly one Tab press away.
    answer: fixed_cash
  overlap_policy:
    ask: How should flagging handle a bank row already linked to an open inquiry task?
    choices:
      warn_allow_second:
        Refuse same-task duplicates; warn in Flag Card and allow a separate second
        inquiry if confirmed
      hard_refuse:
        Refuse marking or flagging any row that already belongs to an open inquiry task
    default: warn_allow_second
    why: Prevents double-flagging without trapping rows needing two distinct follow-ups.
    answer: warn_allow_second
  update_glossary_bank_row:
    ask: Update glossary:bank-row to document bob bank flag as a bounded row edit?
    memory:
      - glossary:bank-row
    corrects:
      Bob later only ticks a waiting row (`ack`) or appends `^bank-<hex>` to a typed row
      it matched.
    default: true
    answer: true
  add_flagged_bank_row_decision:
    ask:
      Add a decisions strand documenting the bidirectional read-time flagged bank row
      design?
    memory:
      - decisions:flagged-bank-rows-link-to-flag-tasks
    default: false
    answer: true
phases:
  - id: cli-read-and-import-guard
    title: Bank flag grammar, read-time task resolution, and import guard
    depends_on: []
    size: medium
    description:
      "cli-read-and-import-guard: exclude block and flag links from import learning,
      parse |⚑ links, resolve flag task status boundedly, add flag_tasks JSON, list -F,
      report navigation.flagged, and check lints."
  - id: cli-flag-writer
    title: Atomic bob bank flag writer and CLI command
    depends_on:
      - cli-read-and-import-guard
    size: medium
    description:
      "cli-flag-writer: implement bob bank flag with new-task and -a append planning,
      duplicate-ID and route guards, round-trip validation, guarded vault-locked writes,
      diffs, and undo write_images JSON."
  - id: plugin-basket-card-chips
    title: Session mark basket, Bank Flag Card, and live flag chips
    depends_on:
      - cli-flag-writer
    size: medium
    description:
      "plugin-basket-card-chips: add bob-ledger-tools session basket, Alt+M marking,
      cursor-persistent amber gutter rail, floating pill, BankFlagCardModal with guarded
      Undo, live/reading flag chips, and task-link-marks exclusion."
  - id: plugin-card-nav-and-cards
    title: Category Card marking, api.bank v3 Alt+F delegation, and bank cards
    depends_on:
      - plugin-basket-card-chips
    size: medium
    description:
      "plugin-card-nav-and-cards: wire Category Card ! marking and Alt+F handoff,
      api.bank v3 and bob-navigation-hotkeys Alt+F delegation, interactive Month/Queue
      Card flag affordances, and b Walker Footer marked hint."
  - id: docs-memory-e2e
    title: Documentation, accepted memory updates, and end-to-end verification
    depends_on:
      - cli-flag-writer
      - plugin-card-nav-and-cards
    size: small
    description:
      "docs-memory-e2e: update bob-cli and bob-plugins docs, apply any accepted memory
      decisions, and run all cross-repo end-to-end acceptance gates."
proposed_by: bbugyi200.apollo.research.9s.plan
proposed_with: agy/gemini-4-neon-xhigh
decided_by: reviewer
decided_via: tui
create_time: 2026-12-18 20:44:07
status: wip
---

- **PROMPT:**
  [prompts/202612/flagged_bank_row_groups.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/flagged_bank_row_groups.md)

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                                                       | Why                                                                                                                     |
| ------------ | ------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------- |
| derives-from | [research:202612/flagged_bank_row_groups/flagged_bank_row_groups__final.md][1] | Consolidated design, vault evidence, requirement adjustments, codebase traps, and defaults for flagged bank row groups. |

[1]:
  https://github.com/bobs-org/bob-cli--research/blob/HEAD/202612/flagged_bank_row_groups/flagged_bank_row_groups__final.md

<!-- sase:links:end -->

# Plan: Flagged Bank Row Groups (`bob#^flagged-bank-row-groups`)

Implement end-to-end marking and flagging of single or multi-row bank transaction groups
across `bob-cli` and `bob-plugins` (`bob-ledger-tools` and `bob-navigation-hotkeys`).
One atomic guarded CLI command (`bob bank flag`) connects statement rows
(`[[<home>#^<flag-id>|⚑]]`) to an ordinary unstamped Ready `#task` carrying a Zone-5
`- **Flagged rows**` drawer, guaranteeing delivery into the `NEW` tier of the morning
`]s` GTD review and settling row status at read time when the task is closed or
cancelled with zero rewrites back to `bank/YYYY-MM.md`.

## Baseline, Governing Decisions, and Code Verification Deltas

- **Research baseline:**
  `research:202612/flagged_bank_row_groups/flagged_bank_row_groups__final.md` (verdict:
  **Build**). This plan adopts its consolidated solution and all seven called-out
  requirement adjustments:
  1. Single-row fast path (`Alt+F` with an empty basket flags the cursor row or active
     Visual selection; with ≥ 1 row marked, flags the exact marked basket).
  2. Compact `Bank Flag Card` confirmation before writing (no silent multi-file writes).
  3. Marking inside both the bank month editor (`Alt+M`) and the Monday `Ctrl+Enter`
     Category Card walk (`!`, staying on the row).
  4. Ordinary `#task` defaulting to `cash.md`, one-key switchable to `kelly.md` or any
     valid area/project (no `"bankroll"` type, no tasks in `bank.md`).
  5. Support for appending rows to an open flag task (`bob bank flag -a` / `Ctrl+Tab`),
     defaulting to `+ New task` mode so fast `Enter` never merges a new dispute into an
     unrelated open inquiry.
  6. Strict orthogonality with `[ ]` / `[x]` acknowledgment and `[cat::]` filing,
     preserving bare manual `⚑`/`!!` annotations until explicitly flagged (zero exist in
     the vault today) and naming the Zone-5 drawer `- **Flagged rows**` (accurate for
     inflows, refunds, and fees).
  7. Bidirectional `[[<home>#^<id>|⚑]]` wikilinks with read-time status derivation
     (`⚑ Title` → quiet `⚑ ✓` / `⚑ ✕`) and zero close-time writes back to
     `bank/YYYY-MM.md`.
- **Governing decisions cited:**
  - `decisions:bank-hub-is-path-canonical-never-area` (`bank.md` is untyped and
    taskless; default money task home is its `parent`, `cash.md`).
  - `decisions:q-and-ctrl-bracket-mirror-esc` (`BankFlagCardModal` wires `Esc`,
    `Ctrl+[`, and `q` outside text inputs through one layered close path via
    `bobCardWireCloseKeys`).
  - `decisions:task-block-anatomy` & `decisions:drawers-keep-their-names` (optional
    context note in Zone 4; `- **Flagged rows**` drawer in Zone 5; canonicalized via
    `canonicalize_new_task_block`).
  - `decisions:task-lines-carry-birth-and-close-minutes` (new flag tasks carry
    `[created_at::]` and `[created::]`; Zone-4 birth-minute notes stay unstamped).
  - `decisions:ready-is-freshness-gated`, `decisions:review-walk-is-tiered`,
    `decisions:recurring-occurrences-walk-when-due` (unstamped open Ready `#task` enters
    `NEW` automatically; no new `]s` tier).
  - `decisions:task-lanes-are-sticky` (appending to a stamped Ready task clears
    `[fresh::]`/`[keeps::]` to re-enter `NEW`; `Next` `[*]` and `In Progress` `[/]` keep
    their sticky lanes).
  - `decisions:off-clock-follows-tag-then-note-default` (new flag tasks never
    materialize an inherited `#off` tag).
  - `decisions:idle-capture-mirrors-walk-attention` (off-family `b` dot in
    `[[ s w n b ]]` stays strictly `bob walks` waiting count; session marks use the
    floating pill and `b` Walker Footer hint slot).
  - `decisions:project-cancel-takes-its-work` (read-time status handles cancelled flag
    tasks from any close or cascade path).
  - `decisions:vault-root-is-path-canonical` & `decisions:notebook-routes-write-notes`
    (`-r/--route` refuses `root.md`, notebooks, albums, prose, daily notes, and
    `bank.md`).
- **Code verification deltas vs. the research report (code wins):**
  1. **Vault lock (`src/native/bank/cli.rs`):** `execute_ack` calls
     `write_staged_files_guarded` _without_ acquiring the vault maintenance lock
     (`ob::acquire_lock_waiting`). Because `bob bank flag` edits both `bank/YYYY-MM.md`
     and a task home (`cash.md`, `kelly.md`, etc.) that `bob task reconcile`,
     `projects sync`, and `vault-sync` lock, `bob bank flag` must acquire
     `ob::acquire_lock_waiting` with a bounded 5s wait before re-validating preimages
     and calling `write_staged_files_guarded`.
  2. **Disk-reload history guard
     (`bob-plugins: plugins/bob-navigation-hotkeys/src/182-reload-history.js`):**
     `182-reload-history.js` lives in `bob-navigation-hotkeys` (not `bob-ledger-tools`)
     and already registers a global CodeMirror 6 `transactionExtender` that keeps all
     disk reloads (`userEvent: "set"`) out of undo history automatically.
     `bob-ledger-tools` only needs to flush dirty panes (`view.save()`) before spawning
     `bob bank flag`.
  3. **`Alt+F` capture mode scope
     (`bob-plugins: plugins/bob-navigation-hotkeys/src/540-plugin-decay-picker-and-cancel.js:380`):**
     `handleReviewRefreshPhysicalKeydown` only intercepts `Alt+F` in Vim Normal mode
     (`isVimNormalModeEditor`). To support Vim Visual selection, Insert/non-Vim macOS
     `Option+F`, and `bank.md` Reading/Card focus cleanly, `bob-ledger-tools` also
     registers a bank-note capture handler for `Alt+F` that yields whenever
     `event.defaultPrevented` is true so Normal mode delegates cleanly via
     `bob-navigation-hotkeys` without double-firing.
  4. **Cursor-line decoration guard
     (`bob-plugins: plugins/bob-ledger-tools/src/241p-plugin-bank-marks.js:353`):**
     `Decoration.line` for bank rows currently sits inside
     `if (decorate && !cursor && BankAmountWidget)`. The amber gutter rail
     (`bob-bank-mark-staged`) must be emitted outside the `!cursor` guard so marking
     gives immediate visual feedback on the active cursor line.
  5. **`bob bank report` navigation & `print_list` empty guard
     (`src/native/bank/report.rs`, `src/native/bank/output.rs`):** `report::Navigation`
     currently carries only `waiting`, `first`, and `months`; Phase 1 adds
     `navigation.flagged: Option<NavTarget>` so Month Cards jump cleanly to the oldest
     actively flagged row even in `-s` summary mode. `output::print_list` currently
     short-circuits whenever `report.waiting == 0`; Phase 1 updates it so
     `bob bank list -F` (and `-a`) prints rows even when `waiting == 0`.
  6. **`192-bank-row-guard.js` location & version check
     (`bob-plugins: plugins/task-status-cycler/src/192-bank-row-guard.js:258`):** Lives
     in `task-status-cycler` and checks `Number(bank.version) >= 2`, so bumping
     `api.bank.version` to `3` in `241j-plugin-bank-data.js` and
     `241k-plugin-bank-actions.js` stays backwards-compatible.

## Decision Branch Guidance

> [!decision] editor_trigger_key = alt_shift_f Skip the `bob-navigation-hotkeys`
> `refreshTaskFreshness` delegation (`520-plugin-lane-links-and-review.js`) and
> `claimRowFlag` wiring in `plugin-card-nav-and-cards`; instead register a standalone
> `Alt+Shift+F` command and `event.code === "KeyF"`
> (`altKey && shiftKey && !ctrlKey && !metaKey`) capture handler in `bob-ledger-tools`,
> and update all footer, pill, card, and doc hint labels to `Alt+Shift+F`.

> [!decision] editor_trigger_key = vim_gf Skip the `Alt+M` / `Alt+Shift+M` capture
> listeners and `bob-navigation-hotkeys` `Alt+F` delegation; expose palette commands
> `Bank: mark row for flagging`, `Bank: flag rows`, and `Bank: clear marked rows` in
> `bob-ledger-tools` and document `gm` / `gF` mappings in `obsidian_vimrc.md` (keeping
> `!` inside the Category Card).

> [!decision] default_destination_home = remember_last Persist the last-committed
> destination note path in `bob-ledger-tools` plugin settings (falling back to
> `bank.md`'s parent `cash` if unset or invalid) and pre-select that pill when opening
> `BankFlagCardModal`.

> [!decision] overlap_policy = hard_refuse Reject marking a row that already has an open
> `flag_tasks` entry (showing a quiet notice with an action to open the existing task)
> and have `bob bank flag` refuse rows with any open flag link
> (`bank_row_already_flagged`, exit `2`) instead of allowing a second inquiry.

## Phases

### `cli-read-and-import-guard`: Bank flag grammar, read-time task resolution, and import guard

Land the read-side grammar, bounded target-task status resolution, JSON/CLI read
extensions, `bob bank check` lints, and `bob bank import` learned-link guard in
`bob-cli`.

1. **Protect `bob bank import` from learning flag links
   (`src/native/bank/import_plan.rs`):**
   - Update `Planner::filtered_learned` to exclude wikilinks containing `#^` (block
     links) or `|⚑` (flag links) alongside `is_subscription_link`.
   - Add a regression test verifying that a flagged Amazon row
     (`[[kelly#^flag-a8c31f20|⚑]]`) does not propagate its flag link onto a subsequent
     Amazon import.
2. **Extend bank row grammar for `|⚑` flag links (`src/native/bank/grammar.rs`):**
   - Parse `[[<target>#^<id>|⚑]]` wikilinks in `parse_row_tail` into a dedicated
     `flag_links: Vec<FlagLink>` (`raw`, `target`, `block_id`) on `ParsedRow` while
     keeping `links` backwards-compatible (containing all wikilinks) and tracking
     `bare_flagged: bool` separately from `flag_links`.
   - Verify `clean_note` and `split_trailing_bank_id` remain exact when `|⚑` links sit
     before `— note` and `^bank-<hex>`.
3. **Add bounded target-task status resolution (`src/native/bank/flag_resolve.rs`,
   `src/native/bank/mod.rs`):**
   - Resolve all distinct `<target>` paths referenced by `flag_links` across scanned
     `bank/*.md` rows using strictly bounded reads (`O(distinct referenced notes)`,
     never a vault-wide scan, honoring `docs/bank.md`):
     - Check direct vault-relative `<target>.md` first (covering both active notes like
       `kelly.md` and archived notes like `done/kelly_done.md` in `O(1)`).
     - Fall back to stem resolution (`NoteIndex` / `vault_links`) only when `<target>`
       has no `/` and no direct `<target>.md` exists on disk.
   - Locate `#^<id>` in the target note using `note_tasks` / block-ID lookup and
     classify status as `"open"` (`[ ]`, `[*]`, `[/]`, `[?]`), `"done"` (`[x]`, `[X]`),
     `"cancelled"` (`[-]`), or `"missing"`, capturing resolved `path` and clean task
     `title`.
4. **Wire active `flagged` semantics and additive JSON (`src/native/bank/model.rs`,
   `src/native/bank/report.rs`, `src/native/bank/list.rs`, `src/native/bank/output.rs`,
   `src/native/bank/cli.rs`):**
   - Preserve `schema_version: 1` across `list`, `report`, and `import` JSON.
   - Attach `flag_tasks: Vec<RowFlagTask>` (`{ target, path, id, status, title }`) to
     `BankRow` and serialize `"flag_tasks"` in `row_json` (`[]` when none).
   - Set
     `BankRow.flagged = bare_flagged || flag_tasks.iter().any(|t| matches!(t.status, "open" | "missing"))`,
     so closing (`done`) or cancelling (`cancelled`) a flag task automatically clears
     active `flagged` counts in `report`, `list`, and Month Cards with zero bank-note
     writes.
   - Add `navigation.flagged: Option<NavTarget>` (oldest actively flagged row in the
     period) to `BankReport` (`src/native/bank/report.rs`) and its JSON output.
   - Add `-F, --flagged` to `bob bank list` (`cli.rs`, `list.rs`, `output.rs`, and
     completion in `src/native/completion/`) to list actively flagged rows oldest-first
     across months (`filter: "flagged"`). Update `output::print_list` so
     `filter == "flagged"` (and `-a` when rows > 0) renders rows and a clear empty
     message even when `waiting == 0`.
5. **Update `bob bank check` findings (`src/native/bank/check.rs`):**
   - Emit `bank_flagged` (`info`) for bare `⚑`/`!!` rows and rows with ≥ 1 `open` flag
     task (omitting rows whose flag tasks are all `done` or `cancelled`).
   - Emit `bank_flag_task_missing` (`warning`) when any `[[<target>#^<id>|⚑]]` link
     resolves to `"missing"`.
6. **Verify:**
   - Add unit and CLI tests in `src/native/bank/` covering `|⚑` grammar, active/`done/`
     archive resolution, `list -F` with `waiting == 0`, `report` active counts +
     `navigation.flagged`, `check` `bank_flagged` / `bank_flag_task_missing`, and
     `import` repeat-merchant non-propagation.
   - Run `just check`.

### `cli-flag-writer`: Atomic `bob bank flag` writer and CLI command

Implement `bob bank flag` in `bob-cli`: pure planner, new-task and `-a/--append`
workflows, preimage-guarded atomic multi-file commit under the vault maintenance lock,
CLI help/completions, and round-trip tests.

1. **Register `bob bank flag` CLI and completion (`src/native/bank/cli.rs`,
   `src/native/bank/mod.rs`, `src/native.rs`, `src/runner.rs`,
   `src/native/completion/tree.rs`, `src/native/completion/kinds.rs`):**
   - Add `NativeCommand::BankFlag` alphabetically in `BANK_MEMBERS` (`ack`, `check`,
     `config`, `ensure`, `flag`, `import`, `list`, `report`, `subscriptions`).
   - Build `build_cli_flag()` following `cli_rules.md` (alphabetical options, short
     alias for every public long option, rich `-h`/`--help` with examples):
     `bob bank flag [ID...] [-a TASK] [-b DIR] [-d] [-f human|json] [-i FILE] [-n NOTE] [-r HOME] [-t TITLE]`
   - Register completion kinds for every new argument in
     `src/native/completion/kinds.rs`.
2. **Implement pure planner and row-selection validation (`src/native/bank/flag.rs`):**
   - Accept row IDs (`^bank-hex`, `bank-hex`, `hex`, normalized case-insensitively),
     `bank/YYYY-MM.md:LINE` selectors for typed ID-less rows, and `-i FILE` (`-` for
     stdin) versioned JSON request envelope carrying `title`, `note`, `route`/`append`,
     `rows: [{ path, line, line_text, bank_id }]`, and optional destination `expect`
     hash.
   - Index scanned bank rows by `normalized_id -> Vec<&BankRow>` (fixing `ack.rs`'s
     single-value `HashMap` overwrite pattern) and refuse duplicate IDs with exit `2`
     (`bank_id_duplicate`) and zero bytes written.
   - Refuse unknown IDs, stale line preimages, non-bank lines, empty selections, and
     invalid option combinations (`-a` with `-r` or `-t`) with exit `2`.
3. **Destination home resolution, smart title generation, and task block synthesis
   (`src/native/bank/flag.rs`):**
   - Default `-r/--route` to `bank.md` frontmatter `parent:` target (typically `cash`).
     Validate destination using Bob's shared task-home refusal checks
     (`bank_holds_no_tasks`, `root_holds_no_tasks`, `prose_holds_no_tasks`, daily notes,
     notebooks, albums, missing notes), exiting `2` on refusal.
   - Build smart default titles strictly from sanitized vault row fields (`date`,
     formatted `cents`, `payee`, optional user `note`) — never raw QFX
     `MEMO`/`NAME`/`FITID`. For mixed inflow/outflow groups, never net amounts
     (`$X.XX out, +$Y.YY in`). Sanitize explicit `-t/--title` to single-line prose
     (refusing newlines, `#hide`, inline fields, or trailing block IDs with exit `2`).
   - Mint collision-checked `^flag-<8-hex>` block IDs verified unique across active
     vault notes and `done/` archives.
   - Create an ordinary unstamped Ready `[ ] #task` with
     `[created_at:: YYYY-MM-DDTHH:MM] [created::YYYY-MM-DD]` (no `[fresh::]`, no
     `[scheduled::]`, no `#hide`, no Today link, no materialized `#off`), optional
     Zone-4 unstamped context note bullet (`-n`), and Zone-5 `- **Flagged rows**` drawer
     holding chronologically ordered bullets
     (`[[bank/YYYY-MM#^bank-<hex>|Wed Dec 16 · $4.79 · Amazon Reta]]`, plus ` — <note>`
     when present; typed ID-less rows link to the canonical day heading
     `[[bank/YYYY-MM#Wed Dec 16|Wed Dec 16 · $12.50 · Payee]] — awaiting import`, never
     minting a row ID).
   - Canonicalize the new block with `canonicalize_new_task_block`
     (`src/native/task_block_layout/tidy.rs`) and insert at the top of the open
     `## Tasks` section.
4. **Implement `-a/--append` mode and bank-row tail editing
   (`src/native/bank/flag.rs`):**
   - Resolve target `<home#^id>` and refuse missing, done, or cancelled tasks (exit `2`)
     and rows already linked to that exact task (`bank_row_already_flagged_by_task`,
     exit `2`). Honor `overlap_policy` for rows already linked to a _different_ open
     flag task.
   - Append new row bullets into the target's Zone-5 `- **Flagged rows**` drawer
     (creating it if absent) and optional `-n` bullet into Zone 4.
   - Update the target task title's count/amount only when its existing title matches
     the deterministic generated title for its prior rows; leave hand-edited titles
     untouched.
   - If the target task is Ready (`[ ]`), unscheduled, and stamped `[fresh::]`, strip
     `[fresh::]` and `[keeps::]` using `src/native/freshness/placement.rs` so it
     re-enters `NEW`; leave `Next` `[*]` and `In Progress` `[/]` untouched
     (`decisions:task-lanes-are-sticky`).
   - On each touched bank row, insert `[[<home>#^<flag-id>|⚑]]` in the wikilink cluster
     before `— note` and trailing `^bank-<hex>`, upgrading any bare `⚑` or `!!` token in
     place while keeping checkbox, amount, payee, `[cat::]`, `[acct::]`, other links,
     `— note`, `^bank-<hex>`, and child bullets byte-identical.
5. **Atomic guarded write, dry-run diffs, round-trip checks, and JSON output
   (`src/native/bank/flag.rs`, `src/native/bank/cli.rs`, `src/native/bank/output.rs`):**
   - Run round-trip re-parse verification on every modified bank month note and
     destination task block before writing.
   - `-d/--dry-run` takes no lock, writes zero bytes, and emits unified diffs
     (`similar::TextDiff`).
   - Apply acquires `ob::acquire_lock_waiting` (5s bounded wait), re-verifies preimages,
     and commits via `crate::native::capture::write_staged_files_guarded` with full
     rollback on error.
   - Emit `schema_version: 1` JSON containing `ok`, `dry_run`, `changed`, `task`
     (`path`, `line`, `id`, `title`, `target`, `created`, `appended`), `rows`,
     `changes`, and `write_images: [{ path, before_sha256, after_sha256 }]` for guarded
     plugin undo.
6. **Verify:**
   - Add unit and integration tests covering new task creation,
     `bob freshness list -f json` confirming `tier: "new"`, `-a` append (Ready
     freshness/keeps reset, Next/Pending stickiness, generated vs. hand-edited title),
     duplicate-ID refusal, typed ID-less rows (day-heading link + subsequent
     `plan_append_id` preservation), bare `⚑`/`!!` upgrade, `-r` refusals (`bank.md`,
     `root.md`, notebook, prose, daily), `-d` diffs, `-i` preimage conflicts, and
     `bob task archive` link repair rewriting `[[kelly#^flag-...|⚑]]` →
     `[[done/kelly_done#^flag-...|⚑]]` while preserving resolved status.
   - Run `just check`.

### `plugin-basket-card-chips`: Session mark basket, Bank Flag Card, and live flag chips

Implement the session mark basket, editor marking (`Alt+M` / `Alt+Shift+M`),
cursor-persistent amber gutter rail, floating staging pill, `BankFlagCardModal` (with
guarded `[Undo]`), Live Preview + Reading state-aware `BankFlagChipWidget`, and
`task-link-marks` `|⚑` exclusion in `bob-plugins` (`bob-ledger-tools`).

1. **Open `bob-plugins` via `/sase_repo` and extend pure bank-row tokenization and
   decoding (`plugins/bob-ledger-tools/src/241o-plugin-bank-marks-model.js`,
   `241h-plugin-bank-decode.js`):**
   - Extend `bankParseRowTail` to parse `[[target#^id|⚑]]` links into
     `flagLinks: [{ raw, target, blockId, span }]` alongside `links` and `bareFlagSpan`,
     keeping `noteEditable === true` when `|⚑` precedes `— note`.
   - Extend `241h-plugin-bank-decode.js` to decode `flag_tasks[]` on rows and
     `navigation.flagged` on reports with backwards-compatible fallbacks.
2. **Add pure session-basket, smart-title, and flag-command model fragments
   (`plugins/bob-ledger-tools/src/fragments.json`, new fragments ≤ 1000 lines each):**
   - Implement an in-memory per-session mark store keyed by normalized `bank_id`
     (case-insensitive hex) or `path + line_text` for typed ID-less rows, preserving
     marking ordinal (`1/N`, `2/N`, …) across tabs, days, months, and live category/note
     edits.
   - Implement non-netted mixed-sign subtotal formatting (`$X.XX out · +$Y.YY in`) and
     smart title synthesis matching `bob bank flag`.
   - Implement `bob bank flag -i - -f json` envelope builder, response decoder, and
     postimage-verified undo planner (`write_images` SHA-256 check).
3. **Wire editor marking, cursor-persistent amber gutter rail, and floating staging pill
   (`plugins/bob-ledger-tools/src/241p-plugin-bank-marks.js`, new fragments,
   `styles.css`):**
   - Register palette commands: `Bank: mark row for flagging`, `Bank: flag rows`,
     `Bank: clear marked rows`.
   - Add a capture-phase physical `keydown` handler matching `event.code === "KeyM"`
     (`event.altKey && !event.ctrlKey && !event.metaKey`) so macOS `Option+M` never
     inserts `µ`: toggles cursor row, Visual selection (`V`), or Vim counted range
     (`N<Alt+M>`) on `bank/YYYY-MM.md`; `Alt+Shift+M` clears marks; bare `Esc` in editor
     never clears marks.
   - In `241p-plugin-bank-marks.js`, emit
     `Decoration.line({ class: "bob-bank-mark-staged" })` **outside** the `!cursor`
     guard so the `2px` warm amber left gutter rail and `7%` `--text-warning` wash
     (overriding `.bob-bank-mark-acked` `0.72` opacity) stay visible on the active
     cursor line; render off-cursor inline ordinal pills (`⚑ staged` or `⚑ 1/3`).
   - Render a passive, non-focus-stealing bottom-right floating staging bar in open
     `bank/YYYY-MM.md` and `bank.md` leaves whenever marks > 0
     (`⚑ N marked · $X.XX out (K months) [Alt+F Flag] [×]`), with expandable row
     preview.
4. **Build `BankFlagCardModal` (`bob-key-card` shell) with save-flush and guarded
   `[Undo]`:**
   - Render header with row count and non-netted subtotals, removable row list (`×`
     updates header and unedited title live; removing the last row disables submit
     without falling back to cursor row), and per-row open-inquiry warning badge
     (`Open existing` / `Remove from basket`) per `overlap_policy`.
   - Render `+ New task` / `↳ Add to existing · N` toggle (`Ctrl+Tab`, defaulting to
     `+ New task`), pre-selected Title input, Destination home pills (`cash` default +
     `kelly`/recent homes + `Other…` area/project picker per
     `default_destination_home`), and optional Note input wired to `nav.api.proseField`
     (`298j` pattern) for `[[` link completion.
   - Wire `Esc`, `Ctrl+[`, and `q` (outside text inputs) through `bobCardWireCloseKeys`
     (`241xc-plugin-card-close-keys.js`, `decisions:q-and-ctrl-bracket-mirror-esc`),
     preserving marks and draft title on cancel.
   - On `Enter` (stay) / `Shift+Enter` (jump with `<C-o>` return jump): flush
     `view.save()` on open editors for touched notes, detect divergent panes cleanly,
     spawn `bob bank flag -i - -f json` (refusing cleanly on mobile), clear committed
     marks, call `apiBankInvalidate("flag")`, and show Notice
     `⚑ Flagged N rows (…) → <home>.md [Open task] [Undo]` (where `[Undo]` checks
     `after_sha256` on every touched file before restoring exact preimages; external
     disk reloads stay out of editor undo history via
     `bob-navigation-hotkeys/src/182-reload-history.js`).
5. **Render state-aware `BankFlagChipWidget` and exclude `|⚑` from `task-link-marks`
   (`241p`, `241q`, `284`, `285`, `styles.css`):**
   - Replace `[[<home>#^<id>|⚑]]` in Live Preview (off cursor line) and Reading View
     (`241q`) with `BankFlagChipWidget` (modeled on `BankSubscriptionChipWidget`): amber
     `⚑ <title ≤ 18 chars>` (open), quiet muted `⚑ ✓` (done), quiet muted `⚑ ✕`
     (cancelled), dashed warning `⚑ missing?`, and bare `⚑` tooltip
     (`Manual flag — press Alt+F to create a follow-up task`). Click opens task
     (`⌘`-click new tab); mobile renders read-only via `metadataCache`.
   - Update `284-plugin-task-link-marks.js` and `285-plugin-task-link-marks-reading.js`
     to skip `|⚑` links on `bank/YYYY-MM.md` rows while `this.bankMarksEnabled()` is
     true (preventing `◯` + chip collision and falling back to `◯` when bank marks are
     toggled off).
6. **Verify:**
   - Add Node unit tests in `bob-plugins/scripts/` (registered in `package.json`
     `test:unit`) for mark basket persistence/ordinals, non-netted title/subtotal
     formatting, `|⚑` tokenization, `BankFlagCardModal` interactions + close-key
     parity + `[Undo]` postimage verification, Live Preview + Reading flag chips, and
     `task-link-marks` `|⚑` exclusion.
   - Run `npm run build`, `npm test`, and `bob plugins sync` in `bob-plugins`.

### `plugin-card-nav-and-cards`: Category Card marking, `api.bank` v3 `Alt+F` delegation, and bank cards

Integrate flagging across the Category Card walk, `api.bank` v3 +
`bob-navigation-hotkeys` `Alt+F` delegation, Month & Queue Cards, and the `b` Walker
Footer in `bob-plugins`.

1. **Category Card `!` marking, `Alt+F` handoff, and summary review
   (`plugins/bob-ledger-tools/src/247-plugin-bank-category-card-ui.js`,
   `248-plugin-bank-category-card-actions.js`,
   `245-plugin-bank-category-card-model.js`):**
   - Update `bankCategoryUiEventKey` (`247-plugin-bank-category-card-ui.js`) to
     recognize `Alt+F` and `Alt+M` via physical `event.code` (`KeyF`, `KeyM`) with exact
     `altKey && !ctrlKey && !metaKey` _before_ the `Mod+${event.key}` fallback so macOS
     `Option+F`/`Option+M` work without colliding with category hotkeys `f`/`m`.
   - Handle `!` inside the Category Card: toggle the current row in the session basket,
     update the card header (`⚑ N marked` / `⚑ staged`), and stay on the row so a single
     category key still files and advances.
   - Handle `Alt+F` inside the Category Card: open `BankFlagCardModal` over the staged
     set (or current card row if none staged) and return cleanly to filing afterward.
   - In the Category Card end-of-walk summary (`paintSummary`), when staged marks > 0,
     display the staged summary and bind `Enter` to open `BankFlagCardModal` with every
     row marked during the walk.
2. **Expose `api.bank` v3 and wire `bob-navigation-hotkeys` `Alt+F` delegation
   (`plugins/bob-ledger-tools/src/241j-plugin-bank-data.js`,
   `241k-plugin-bank-actions.js`,
   `plugins/bob-navigation-hotkeys/src/520-plugin-lane-links-and-review.js`,
   `540-plugin-decay-picker-and-cancel.js`):**
   - Bump `api.bank.version` to `3` in `241j-plugin-bank-data.js` and
     `241k-plugin-bank-actions.js` (keeping `task-status-cycler`'s `version >= 2` check
     compatible) and expose `claimRowFlag(editor, view)`,
     `toggleRowFlagMark(editor, view)`, and `stagedFlagSummary()`.
   - In `bob-navigation-hotkeys/src/520-plugin-lane-links-and-review.js`
     (`refreshTaskFreshness`), when `advance === false` and the cursor line is neither
     `isObsidianTaskAtLine` nor `parseLinkPickerTaskLink`, delegate to
     `api.bank.claimRowFlag(cm, view)` (feature-detected on
     `Number(bank.version) >= 3 && typeof bank.claimRowFlag === "function"`, and
     reachable on bank notes even if freshness API is unavailable) before showing
     `"Cursor is not on a task or Task Link"`. Leave `Ctrl+Alt+F` (`advance === true`)
     untouched.
   - In `bob-ledger-tools`, cover non-Normal-mode bank-note `Alt+F`
     (`event.code === "KeyF"`, `altKey && !ctrlKey && !metaKey && !shiftKey` — Vim
     Visual selection on `bank/YYYY-MM.md`, Insert/non-Vim macOS `Option+F`, or
     Reading/Card view on `bank.md` with staged marks) while honoring
     `event.defaultPrevented` so Normal mode never double-triggers.
   - Add a unit test verifying `Ctrl+Shift+M` task move
     (`plugins/bob-navigation-hotkeys/src/250-task-move.js`) rewrites
     `[[kelly#^flag-...|⚑]]` inside `bank/YYYY-MM.md` to the new task home cleanly.
3. **Upgrade Month Card, Queue Card, and `b` Walker Footer
   (`plugins/bob-ledger-tools/src/241l-plugin-bank-cards-model.js`,
   `241m-plugin-bank-cards.js`, `125-bank-walker-footer.js`):**
   - Month Card (`241m-plugin-bank-cards.js`): turn `N flagged` into an interactive
     button (matching `N waiting`) jumping to `navigation.flagged` (oldest actively
     flagged row in that month, disabled when `flagged === 0`).
   - Queue Card (`bank.md`): render compact live flag chips beside subscription chips on
     waiting rows.
   - `b` Walker Footer (`125-bank-walker-footer.js`): show `⚑ N marked · Alt+F flag` in
     the hint slot whenever `stagedFlagSummary().count > 0`, leaving the `[[ s w n b ]]`
     selector's off-family `b` dot strictly governed by `bob walks` (`waiting > 0`, per
     `decisions:idle-capture-mirrors-walk-attention`).
4. **Verify:**
   - Add Node unit tests in `bob-plugins/scripts/` (registered in `package.json`
     `test:unit`) for Category Card `!` / `Alt+F` / end-of-walk summary handoff,
     `api.bank` v3 + `refreshTaskFreshness` delegation (Normal/Visual/Insert/macOS
     `Option+F` and non-collision with `f`/`m` hotkeys), `Ctrl+Shift+M` bank-row link
     rewrite, interactive Month Card `N flagged` button, Queue Card flag chips, and `b`
     Walker Footer marked hint.
   - Run `npm run build`, `npm test`, `npm run validate`, and `bob plugins sync`.

### `docs-memory-e2e`: Documentation, accepted memory updates, and end-to-end verification

Update documentation in both repos, apply any accepted memory decisions via
`/sase_memory_write`, and execute the full cross-repo end-to-end verification suite.

1. **Update `bob-cli` documentation (`docs/bank.md`,
   `docs/guides/acknowledge-bank-transactions.md`):**
   - Update `docs/bank.md` sections: Row grammar (`[[<home>#^<id>|⚑]]` canonical
     placement and bare `⚑`/`!!`), Ownership (`bob bank flag` as third bounded machine
     edit), Commands (`bob bank flag`, `bob bank list -F/--flagged`), Findings
     (`bank_flagged` active semantics, `bank_flag_task_missing`), and JSON
     (`flag_tasks[]`, `navigation.flagged`, `bob bank flag` envelope).
   - Update `docs/guides/acknowledge-bank-transactions.md` to explain marking suspicious
     rows (`!` during Category Card filing or `Alt+M` in the editor) and flagging them
     into the morning `]s` review (`Alt+F`).
   - Run `just docs-gen` and `just docs-check`.
2. **Update `bob-plugins` documentation (`bob-plugins/docs/`):**
   - Document the new `bob-ledger-tools` commands, hotkeys (`Alt+M`, `Alt+Shift+M`, `!`
     in Category Card, `Alt+F` bank-note delegation), Bank Flag Card, live flag chips,
     and `api.bank` v3 contract, plus `bob-navigation-hotkeys`'s bank-note `Alt+F`
     delegation.
   - Run `npm run docs:gen` and `npm run docs:check` in `bob-plugins`.
3. **Apply accepted memory decisions (through `/sase_memory_write`):**

> [!decision] update_glossary_bank_row Update `sase/memory/glossary/bank-row.md` via
> `/sase_memory_write` to state that Bob later ticks a waiting row (`ack`), appends
> `^bank-<hex>` to a matched typed row (`import`), or inserts `[[<home>#^<flag-id>|⚑]]`
> (`flag`), and republish with `sase memory init`.

> [!decision] add_flagged_bank_row_decision Author
> `sase/memory/decisions/flagged-bank-rows-link-to-flag-tasks.md` via
> `/sase_memory_write` documenting the bidirectional `|⚑` wikilink and read-time
> resolution contract, and republish with `sase memory init`.

4. **Run end-to-end acceptance verification across `bob-cli` and `bob-plugins`:**
   - Gate 1 (multi-month & identical-row group): mark two identical same-day charges
     (one `[x]`, one `[ ]`) plus one prior-month charge across editor and Category Card
     `!`; file one row after marking; commit via `Alt+F` → `Enter` into `kelly.md`;
     confirm `bob freshness list -f json` reports `tier: "new"`, non-flag tokens/journal
     stay byte-identical, and a simulated repeat QFX import for the same merchant
     inherits zero `|⚑` links.
   - Gate 2 (lifecycle & archive): complete `[x]` and cancel `[-]` flag tasks; confirm
     `bob bank report` active `flagged` drops to `0` with zero writes to
     `bank/YYYY-MM.md`, chips settle to `⚑ ✓` / `⚑ ✕`, and `bob task archive` +
     `Ctrl+Shift+M` rewrite `[[…#^flag-…|⚑]]` cleanly while keeping status resolved.
   - Gate 3 (safety & platform parity): confirm duplicate `^bank-` ID refusal, 12-hex
     IDs, typed ID-less rows, dirty/divergent panes, `[Undo]` postimage restore, Vim
     Normal/Visual/Insert modes, macOS `Option+M`/`Option+F` (`event.code`
     `KeyM`/`KeyF`), category hotkey `m`/`f` non-collision, and `Esc`/`Ctrl+[`/`q` modal
     layering.
   - Run `just check` and `just docs-check` in `bob-cli`, and `npm test`,
     `npm run docs:check`, and `bob plugins sync` in `bob-plugins`.
