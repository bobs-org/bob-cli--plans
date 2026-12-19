---
tier: tale
size: medium
title: Fix flagged bank row bugs, add missing tests, and land bob-cli-10y
goal:
  Resolve the remaining bugs and test gaps discovered during bob-cli-10y land
  verification across bob-cli and bob-plugins, rebuild and sync plugins, run
  verification gates, and close out epic bead bob-cli-10y cleanly.
proposed_by: bbugyi200.apollo.bob-cli-10y.land
proposed_with: agy/gemini-4-neon-xhigh
bead: bob-cli-10y
status: done
---

- **PARENT:**
  [202612/flagged_bank_row_groups.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/flagged_bank_row_groups.md)
- **BEAD:**
  [bob-cli-10y](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-10y/README.md)
- **AGENTS:**
  - [bbugyi200.apollo.bob-cli-10y.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-10y.land.md)
- **COMMITS:**
  - [345dbd2](https://github.com/bobs-org/bob-plugins/commit/345dbd24f442ac615c76465aff08eb7a8f85f395)
    — fix(ledger-tools): guard Alt+F bank claims, Category Card repaint, and footer
    refresh

# Plan: Fix Flagged Bank Row Bugs, Add Missing Tests, and Land `bob-cli-10y`

Land verification of epic `bob-cli-10y` (`plan:202612/flagged_bank_row_groups.md`)
confirmed that all five phases landed cleanly against the five accepted reviewer
decisions (`editor_trigger_key = alt_f`, `default_destination_home = fixed_cash`,
`overlap_policy = warn_allow_second`, `update_glossary_bank_row = yes`,
`add_flagged_bank_row_decision = yes`), that concurrent commits since the epic started
(`bob-cli-10v` root albums/cards and `sase-1yx` agent notes/dash) do not conflict with
bank flagging, and that the one `PROPOSED FOLLOW-UP` on `bob-cli-10y.4` has already been
triaged (corroborating `bob-cli-pg` and `bob-cli-w5`, declining `bob-cli-vq` as a
distinct feature bead).

However, code inspection uncovered four real bugs caused by the epic plus missing Phase
2 automated test coverage. This tale fixes only those remaining issues and finishes the
`bob-cli-10y` closeout in the same turn.

## Governing Decisions

- `decisions:flagged-bank-rows-link-to-flag-tasks`: bidirectional `|⚑` links, read-time
  status resolution, `Alt+F` bank-note delegation via `api.bank` v3, fixed `cash`
  default, and `warn_allow_second` overlap policy.
- `decisions:bank-hub-is-path-canonical-never-area`: `bank.md` is untyped and taskless;
  default money task home is its `parent` (`cash.md`).
- `decisions:task-lanes-are-sticky`: appending (`-a`) to a stamped Ready task clears
  `[fresh::]`/`[keeps::]` to re-enter `NEW`, while `Next` (`[*]`) and `In Progress`
  (`[/]`) keep their sticky lanes and fields untouched.
- `decisions:idle-capture-mirrors-walk-attention`: the `b` Walker Footer hint shows
  staged flag marks while the `[[ s w n b ]]` off-family `b` dot stays strictly driven
  by `bob walks` (`waiting > 0`).
- `decisions:q-and-ctrl-bracket-mirror-esc`: `BankFlagCardModal` keeps `Esc`, `Ctrl+[`,
  and `q` (outside text inputs) wired through `bobCardWireCloseKeys`.

## Scope and Concrete Changes

Open `bob-plugins` first via `/sase_repo`:
`sase repo open bob-plugins -r "Fix remaining bob-cli-10y bank flag bugs and rebuild plugins"`.
Read its `AGENTS.md` before editing files there.

### 1. Scope `Alt+F` delegation to bank notes (`bob-plugins`)

**Problem.** `plugins/bob-navigation-hotkeys/src/520-plugin-lane-links-and-review.js`
(`refreshTaskFreshness`) unconditionally returns `bank.claimRowFlag(cm, view) === true`
whenever `!advance && !isTask && !isLink`, and
`plugins/bob-ledger-tools/src/241k-plugin-bank-actions.js` wires `claimRowFlag` straight
to `this.bankFlagOpenModal(editor, view)`. On any non-bank note (`cash.md`, daily notes,
project notes), pressing `Alt+F` on a non-task, non-Task-Link line either emits
`"Bank: mark a bank row or put the cursor on one first"` (making
`"Cursor is not on a task or Task Link"` unreachable) or opens the Bank Flag Card from
outside Bank whenever the session basket is non-empty.

**Changes.**

1. In `plugins/bob-ledger-tools/src/241oc-plugin-bank-flag-mixin.js`, add
   `bankFlagClaimRow(editor, view)` on `BobLedgerToolsBankFlagMixin`:
   - Resolve `activePath = this.bankActiveFilePath(view)`.
   - If `bankMonthFromPath(activePath) !== null`: invoke
     `this.bankFlagOpenModal(editor, view)` (opening the Flag Card on staged marks or
     the cursor bank row, or showing `"Bank: put the cursor on a bank row first"` on a
     non-row line) and return `true` so the bank-month keypress is claimed without
     double-firing the freshness notice.
   - Else if `bankIsHubPath(activePath)` and `this.bankFlagStagedSummary().count > 0`:
     invoke `this.bankFlagOpenModal(editor, view)` and return `true`.
   - Else (any non-bank note, or `bank.md` with zero staged marks): return `false`
     quietly with zero notices.
2. In `plugins/bob-ledger-tools/src/241k-plugin-bank-actions.js`, wire
   `claimRowFlag: (editor, view) => this.bankFlagClaimRow(editor, view)`.
3. In `plugins/bob-navigation-hotkeys/src/520-plugin-lane-links-and-review.js`
   (`refreshTaskFreshness`), only return early when
   `bank.claimRowFlag(cm, view) === true`; if `claimRowFlag` returns `false` or throws,
   fall through to `this.requireFreshnessApi()` and the normal
   `"Cursor is not on a task or Task Link"` path.
4. Update and expand tests in `scripts/test-ledger-tools-bank-flag-cards.cjs` and
   `scripts/test-ledger-tools-bank-flag.cjs`:
   - On a non-bank note (`Area.md`, heading/prose line) with an empty OR non-empty
     `bankFlagBasket`, `claimRowFlag` returns `false` with zero bank notices and
     `refreshTaskFreshness` falls through to the freshness API /
     `"Cursor is not on a task or Task Link"` path.
   - On `bank/2026-12.md` with a bank row or staged marks, `claimRowFlag` opens the Flag
     Card and returns `true` even without the freshness API.
   - On `bank/2026-12.md` on a non-row line with an empty basket, `claimRowFlag` emits
     `"Bank: put the cursor on a bank row first"` and returns `true` (avoiding a
     duplicate freshness notice).
   - On `bank.md`, `claimRowFlag` opens the Flag Card and returns `true` when staged
     marks > 0, and returns `false` quietly when staged == 0.
   - When `claimRowFlag` returns `false` or throws, `refreshTaskFreshness` falls through
     rather than swallowing the keypress.
   - Preserve existing `Ctrl+Alt+F` (`advance: true`), `#task`, Task Link, and bank v2
     tests.

### 2. Fix Category Card summary text, `Alt+F` fallback context, and Flag Card close sync (`bob-plugins`)

**Problems.**

1. `plugins/bob-ledger-tools/src/247-plugin-bank-category-card-ui.js` (`paintSummary`)
   builds `stagedText = "⚑ N marked"` and then appends `` ` · ${summaryText}` `` where
   `bankFlagStagedSummary().text` already begins with `"⚑ N marked · "`
   (`bankFlagStagingPillModel`), producing
   `"⚑ 2 marked · ⚑ 2 marked · $X.XX out (1 month)"`.
2. `BankCategoryCardModal.openCardFlagModal()` calls
   `this.pluginRef.bankFlagOpenModal(this.editor, this.view)` without passing
   `this.context` as fallback row when the basket is empty, and when triggered from
   `this.summary` leaves the finished summary modal open underneath.
3. `bankFlagModalClosed(modal)` in `241oc-plugin-bank-flag-mixin.js` never repaints or
   refreshes an open `this.bankCategoryModal`, leaving stale staged chips (and stale
   `capture.lineText` on an ID-less row if the active card row was flagged before
   filing).

**Changes.**

1. In `plugins/bob-ledger-tools/src/247-plugin-bank-category-card-ui.js`
   (`paintSummary`), when `summaryText` already starts with `"⚑"`, use `summaryText`
   directly instead of prefixing `${stagedText} · ` again (keep the
   `${stagedText} · ${summaryText}` fallback when `summaryText` does not start with
   `"⚑"`).
2. In `BankCategoryCardModal.openCardFlagModal()`, pass
   `{ fallbackContext: this.context }` to
   `this.pluginRef.bankFlagOpenModal(this.editor, this.view, ...)`; when `this.summary`
   is active and `openCardFlagModal()` returns `true`, close the finished summary
   `BankCategoryCardModal` (`this.close()`).
3. In `plugins/bob-ledger-tools/src/241oc-plugin-bank-flag-mixin.js`:
   - Accept optional `options = {}` in `bankFlagOpenModal(editor, view, options = {})`.
     When `this.bankFlagBasket.count() === 0` and `options.fallbackContext` names a bank
     row, build the single-row entry from `options.fallbackContext` if the editor cursor
     line is not on that row (or prefer the valid `fallbackContext` row directly).
   - In `bankFlagModalClosed(modal)`, if
     `this.bankCategoryModal && !this.bankCategoryModal.closed`, refresh
     `this.bankCategoryModal.context` from the editor at `context.row.line` via
     `this.bankCategoryContextAt(...)` when available and call
     `this.bankCategoryModal.paint()`.
4. Add unit tests in `scripts/test-ledger-tools-bank-flag-cards.cjs` covering:
   - `paintSummary` with a real `bankFlagStagingPillModel` `summaryText`
     (`"⚑ 2 marked · $9.58 out (1 month)"`) contains `"⚑ 2 marked"` exactly once.
   - `openCardFlagModal` from `this.summary` closes the summary card after opening the
     Flag Card.
   - `openCardFlagModal` on an active row with an empty basket forwards
     `fallbackContext` so the displayed row is flagged even if the cursor is elsewhere,
     and closing `BankFlagCardModal` refreshes and repaints an open
     `BankCategoryCardModal`.

### 3. Refresh `b` Walker Footer on every basket mutation (`bob-plugins`)

**Problem.** `bankFlagToggleAtEditor` (`Alt+M`), `bankFlagClearMarks` (`Alt+Shift+M`),
`bankFlagCommit`, floating staging bar preview `×`, and `BankFlagCardModal.removeRow`
all update `refreshBankStagingBars()`, but only `bankFlagToggleFromContext` calls
`this.updateFreshnessStatusBar?.()` (which drives `bankWalkerFooterRequest(this)`).
Marking, removing, clearing, or committing marks outside Category Card leaves the `b`
Walker Footer hint stale.

**Changes.**

1. Call `try { this.updateFreshnessStatusBar?.(); } catch (_) {}` whenever the mark
   basket changes — inside `refreshBankStagingBars()` (or via a single
   `bankFlagNotifySurfaces()` helper called from `bankFlagToggleAtEditor`,
   `bankFlagToggleFromContext`, `bankFlagClearMarks`, `bankFlagCommit`, staging bar
   preview `×`, and `BankFlagCardModal.removeRow`). Be careful not to cause recursion
   with `updateFreshnessStatusBar` (which calls `bankWalkerFooterRequest`, not
   `refreshBankStagingBars`).
2. Add a unit test in `scripts/test-ledger-tools-bank-flag-cards.cjs` or
   `scripts/test-ledger-tools-bank-flag.cjs` asserting `updateFreshnessStatusBar` runs
   on editor `Alt+M`, `Alt+Shift+M`, and `BankFlagCardModal.removeRow`.

### 4. Fix `bob bank flag` append bug, harden read/list helpers, and close Phase 2 test gaps (`bob-cli`)

**Problems.**

1. In `src/native/bank/flag.rs` (`append_to_task`), lines computing `context` slice
   `&inserted[block_start..block_end.min(inserted.len())]` using
   `current_task.block_end` (a byte offset from pre-insert `updated`). When appending
   (`-a`) with `-n "..."` to a task whose drawer contains multi-byte UTF-8 (`·`, `—`),
   `current_task.block_end` can land inside a multi-byte UTF-8 character in `inserted`
   and panic. Even when it lands on a char boundary, `inserted` already contains the
   newly inserted `  - {note}` line, so `context` picks up the new note instead of the
   prior task's note and fails to match `current_task.description == generated_before`.
   Also, replacing the generated title searches specifically for `" [created_at::"`
   before `" ^"`, missing tasks whose first inline field is another metadata field such
   as `[created::`.
2. In `src/native/bank/flag_resolve.rs` (`attach_flag_tasks`), `let bare = row.flagged;`
   makes repeated invocation non-idempotent; it should read
   `let bare = row.bare_flagged;`.
3. In `src/native/bank/output.rs` (`print_list`), the footer prints
   `"Tick them in <path>, or: bob bank ack -D <date>"` even when `report.waiting == 0`
   (for example, `bob bank list -F` showing acknowledged flagged rows).
4. Several Phase 2 acceptance scenarios from the epic plan lack automated tests.

**Changes.**

1. In `src/native/bank/flag.rs` (`append_to_task`):
   - Compute `context` from the pre-insert block `&updated[start..end]` (before
     inserting `note` or `row_additions`) rather than slicing `inserted` with
     `current_task.block_end`.
   - When rewriting the generated root title in `inserted`, compute `suffix` from the
     earliest `task_fields::all_inline_fields(&root)` start after `marker` (falling back
     to `root[marker..].find(" ^")` then `root.len()`).
2. In `src/native/bank/flag_resolve.rs`, change `let bare = row.flagged;` to
   `let bare = row.bare_flagged;`.
3. In `src/native/bank/output.rs` (`print_list`), guard the `"Tick them in …"` footer
   with `if report.waiting > 0`.
4. Add unit/integration tests in `src/native/bank/flag.rs` (and/or
   `src/native/bank/tests.rs` / `tests/cli/bank.rs`) covering all remaining Phase 2
   acceptance cases:
   - `-a` append WITH `-n` context note on an auto-titled task with multi-byte UTF-8
     (`·`, `—`): no panic, Zone-4 note inserted above `- **Flagged rows**`, and
     generated title updated cleanly.
   - `-a` append on a hand-edited task title leaves the title untouched.
   - `-a` append on `Next` (`[*]`) and `In Progress` (`[/]`) tasks carrying
     `[fresh:: ...]` keeps their sticky lane and freshness/keeps fields intact.
   - Newly created flag task surfaces as `tier: "new"` in `bob freshness list -f json`.
   - Typed ID-less row flagged via `bank/YYYY-MM.md:LINE` keeps its `|⚑` link through a
     subsequent `plan_append_id` / import match.
   - Bare `⚑` and `!!` rows upgrade in place to `[[<home>#^<id>|⚑]]` while preserving
     other tokens, `— note`, and `^bank-<hex>`.
   - `-r/--route` refuses notebook, prose, and album (including a root album with
     `parent: "[[root]]"` and `area:`) notes with exit `2`.
   - `-d/--dry-run` emits unified diffs and writes zero bytes.
   - `bob task archive` rewrites `[[kelly#^flag-...|⚑]]` →
     `[[done/kelly_done#^flag-...|⚑]]` in `bank/YYYY-MM.md`, and read-time resolution
     (`flag_resolve` / `bob bank report`) clears active `flagged` for the archived
     done/cancelled task.
   - `attach_flag_tasks` is idempotent when called twice on the same rows.
   - `bob bank list -F` with `waiting == 0` omits `"Tick them in"` from human output.

### 5. Rebuild, verify, sync, and close out epic `bob-cli-10y`

1. **In `bob-plugins`:**
   - Run `npm run build` (keep every hand-edited fragment ≤ 1000 lines and never
     hand-edit `main.js`).
   - Run `npm test` (`build:check`, `docs:inventory:check`, `test:unit`, `test:perf`),
     `npm run validate`, and `npm run docs:check`. (If a known load-sensitive perf gate
     from `bob-cli-pg` or `bob-cli-w5` flakes under high host load, rerun that test file
     isolated to confirm pass on this tree.)
   - Run `bob plugins sync` (without `-F`) to deploy the updated plugins to `~/bob`.
2. **In `bob-cli`:**
   - Run `just check` and `just docs-check`. (Do not run `just check-full`.)
3. **Close out epic `bob-cli-10y` in this same turn** (do not wait for SHA, push, or CI;
   never use `--force`):
   - Run `sase bead epic-symbols bob-cli-10y` and confirm zero `--epic-symbol` entries
     remain (resolve or re-key any found).
   - Confirm `bob-cli-10y` has no `parent_bead` with
     `sase bead read bob-cli-10y -r "Confirm no parent_bead and get epic plan path"`.
   - Close the epic with:
     `sase bead close bob-cli-10y --note "<concrete verification summary covering the fixes above, all test/docs/sync gates run, and noting that bob-cli-10y.4's PROPOSED FOLLOW-UP was triaged onto bob-cli-pg and bob-cli-w5>"`.
   - Check `just symvision` only if a `symvision` recipe exists in `justfile` (currently
     absent; `sase bead epic-symbols bob-cli-10y` is the check).
   - Set `status: done` in the frontmatter of the epic's plan file
     (`plan:202612/flagged_bank_row_groups.md`, at
     `$(sase repo path plans)/202612/flagged_bank_row_groups.md`).
4. **Finish through `/sase_final`:** declare `commit` for every edited repository
   (`bob-cli`, `bob-plugins`, and the plans repo if surfaced as an obligation) with
   appropriate Conventional Commit messages.
