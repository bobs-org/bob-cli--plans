---
tier: epic
title: "Open by default, Closed on ⌘X: one scope contract for every Bob task picker"
goal: "Every closed-capable Bob task picker in Obsidian and Mac Capture opens on open
  tasks only and switches to newest-first closed history (Done, Cancelled, done/) with
  one ⌘X / Mod+X. Pickers never merge history in silently, every surface uses the same
  copy and visual cue, and the verified `~~` / relation scope bugs are fixed.

  "
phases:
  - id: cli-relation-closed
    title: bob-cli relation closed scope, vectors, and contract docs
    depends_on: []
    size: medium
    description: "cli-relation-closed: `~` / `~~` `-C` order newest close first with
      additive `closed` / `closed_at`. `~~ -C` admits editable closed living-note
      sources. Add closed-scope parity vectors, the Task picker scope docs section, and
      bench.

      "
  - id: obsidian-scope-core
    title: Shared JS scope helpers, the (( modal, and api.taskLinks v2
    depends_on:
      - cli-relation-closed
    size: medium
    description: "obsidian-scope-core: add a twin fragment of pure scope, date, and
      Mod+X helpers, and mirror the vectors. Give the Obsidian `((` modal its Open ⇄
      Closed scope, and add `api.taskLinks` v2 `scope` ranking.

      "
  - id: obsidian-links-stage
    title: Task Card Links to / Linked from scope
    depends_on:
      - obsidian-scope-core
    size: medium
    description: "obsidian-links-stage: add Open ⇄ Closed scope to `l` / `⇧L` with
      invariant CURRENT, scoped RESULTS and TIED rows, and preserved marks and flips.
      Linked from Closed offers editable closed sources. Add the LG vectors.

      "
  - id: obsidian-prose-band
    title: (( LINK band scope for every proseField host
    depends_on:
      - obsidian-links-stage
    size: small
    description: "obsidian-prose-band: give each prose `((` token its own Open ⇄ Closed
      scope through `api.taskLinks` v2, with the band header, pill, keycap, and empty
      copy, falling back cleanly on v1.

      "
  - id: mac-relation-scope
    title: Strict ⌘X for ((, ~, ~~; silent merge deleted; scope bugs fixed
    depends_on:
      - cli-relation-closed
    size: medium
    description: "mac-relation-scope: delete the silent zero-match merge, extend ⌘X to
      `~` / `~~`, gate ⌘X on a collapsed selection, and fix the fetch, index, flip,
      chip-reopen, and `.relation` allowClosed bugs. Add close badges and
      zero-subprocess empty states.

      "
  - id: mac-scope-presentation
    title: Unified copy, Closed capsule, and the session snapshot cache
    depends_on:
      - mac-relation-scope
    size: medium
    description: "mac-scope-presentation: Closed / Open copy and Done / Cancelled
      badges, the amber archivebox capsule button, a session snapshot cache for 0 ms
      return toggles, failure states, and VoiceOver announcements.

      "
  - id: mac-pullin-scope
    title: "Pull-In reason (( band: Open by default, ⌘X for Closed"
    depends_on:
      - mac-scope-presentation
    size: small
    description: "mac-pullin-scope: the Pull-In `((` band fetches `-O` by default and
      toggles `-C` with ⌘X per token, resetting when the caret leaves the token, with an
      old-bob fallback and a payload bench.

      "
  - id: scope-contract-sweep
    title: Cross-surface copy and docs reconciliation
    depends_on:
      - obsidian-prose-band
      - mac-pullin-scope
    size: small
    description: "scope-contract-sweep: walk CS1–CS10 against the shipped docs in all
      three repos, fix copy drift, run every docs gate, and handle the optional decision
      record per record_scope_decision.

      "
decisions:
  depends_on_scope:
    ask: Which scope should Depends On pickers (Mac `&`, Obsidian `b`) offer?
    choices:
      open_only: Both stay open-only with no ⌘X; `~` and `l` own links to history
      cmd_x_both: Both gain the ⌘X Closed scope too; adds work to three phases
    default: open_only
    why: DEPENDS ON models live blockers; a closed prerequisite never blocks
    answer: open_only
  scope_copy:
    ask: Which word should task-scope chrome use for Done plus Cancelled history?
    choices:
      closed: Closed / Open everywhere; row badges still say Done or Cancelled
      completed: Keep Completed on Mac `/` and `((`, and use Completed in Obsidian
    default: closed
    why: 15% of closed tasks are Cancelled, so Completed mislabels them
    answer: closed
  linked_from_archives:
    ask:
      How should Linked From Closed scope treat read-only done/ and daily-note sources?
    choices:
      omit: Omit them; the zero-match state explains archived tasks are read-only
      disabled: List them disabled below editable rows (~5,000 dead rows on the Mac)
    default: omit
    why: Matches Obsidian ⇧L today; they can never take a LINKS line
    answer: omit
  cut_on_selection:
    ask:
      Should ⌘X / Mod+X do a native Cut instead of toggling while filter text is
      highlighted?
    default: true
    why: Typing keeps the caret collapsed, so ⌘X still toggles; Cut never breaks
    answer: true
  record_scope_decision:
    ask: Record the Open ⇄ Closed picker contract as a new decisions web strand?
    memory:
      - decisions:task-pickers-toggle-closed-with-cmd-x
    default: false
    answer: true
proposed_by: bbugyi200.apollo.research.9y.plan
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-21 10:35:35
status: wip
---

- **PROMPT:**
  [prompts/202612/task_picker_closed_scope.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/task_picker_closed_scope.md)

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                                                         | Why                                                                                                                                                                               |
| ------------ | -------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| derives-from | [research:202612/task_picker_closed_scope/task_picker_closed_scope__final.md][1] | Lead research for bob.md#^links-closed-tasks; its audit of four contradictory closed-task models, six verified bugs, and the A1-A8 Open/Closed contract are this plan's baseline. |

[1]:
  https://github.com/bobs-org/bob-cli--research/blob/HEAD/202612/task_picker_closed_scope/task_picker_closed_scope__final.md

<!-- sase:links:end -->

# Plan: Open by default, Closed on ⌘X: one scope contract for every Bob task picker

Work `bob.md#^links-closed-tasks`. In Bryan's vault 90% of `#task` lines are history
(668 open vs 6,063 closed or archived). Because pickers rank by score across the whole
pool, closed twins outrank live work. Yet at least 24 authored `🪢 **LINKS:**` edges
point at tasks that had already closed, so history must stay one deliberate keystroke
away rather than disappear. Today the three repos run four contradictory models: a
strict `⌘X` toggle (Mac `/`), a toggle plus a silent zero-match merge (Mac `((`), a
silent merge with no toggle (Mac `~`, `~~`, `&`), and always-mixed by score (every
Obsidian picker and the Mac Pull-In `((` band).

This epic adopts the lead report's recommended solution and its adjustments A1–A8 as the
baseline: **one binary, session-local Open ⇄ Closed scope**. The report's open questions
are the `decisions:` above.

Governing decisions: `decisions:mac-capture-is-a-thin-client` (bob-cli owns partition,
order, and wire fields; the Mac decodes additively),
`decisions:capture-keystrokes-have-latency-budgets` (lane costs below; hold, never
blank), `decisions:relation-equals-alias-and-flips` (scope survives `~` / `=` flips),
`decisions:relation-card-tab-accepts-ctrl-d-hides` and
`decisions:relation-label-hide-is-suggestions-only` (the label card never claims ⌘X),
`decisions:q-and-ctrl-bracket-mirror-esc` (Esc, `q`, and Ctrl+[ unchanged),
`decisions:task-deps-are-depends-on-links` (Depends On stays a live-blocker picker),
`decisions:task-lines-carry-birth-and-close-minutes` (same-day `closed_at` tie-break),
`decisions:similar-tasks-are-a-settled-heads-up` (unchanged), and
`decisions:bob-cli-releases-ride-a-daily-train` (all bob-cli JSON changes are additive:
no `!`, `schema_version` stays 1, never touch `Cargo.toml` versions or `CHANGELOG.md`).

Linked repos (`bob-plugins`, `bob-mac-capture`) are opened only through `/sase_repo`.
Read each repo's `AGENTS.md` before editing it.

## Verified against the code (where this plan departs from the report)

- **Pull-In `((` needs no bob-cli change.** `wikilink_task_result` in
  `src/native/capture_complete/engine.rs` already passes `open_first` / `closed_tasks`
  for `--links-only --task-links` prose. The fix is Mac-only. bob-cli adds just a
  regression test.
- **bob-cli docs currently prescribe the silent merge.** `docs/capture.md` says: "When
  the query has no open match, refetch with `-C`/`--closed-tasks` to load closed/archive
  history." Phase `cli-relation-closed` rewrites it.
- **`api.taskLinks` v2 keeps v1 behaviour when options are omitted.** The report
  defaults an omitted scope to `"open"`. Instead, `session.rank(query)` without options
  keeps today's mixed v1 ranking, so a caller that hasn't been updated never loses
  closed tasks between phases. v2 callers always pass `scope` explicitly. Once the epic
  lands, users see exactly what the report specifies.
- **No `~~ -C` capability marker.** Rows describe themselves (`disabled_reason`). On an
  older `bob`, the Mac's `~~` Closed list falls back to today's honest list of disabled
  read-only rows. A probe would add contract surface for a short window of mismatched
  installs.
- The `~~` source filter lives in `relation_picker_order`
  (`src/native/capture_complete/candidates.rs`, ~L3262–3276), not at the line numbers
  the report cites. The bug itself is confirmed: the filter keeps only
  `is_editable_open_task || is_relation_source_read_only`, and then `-C` keeps only
  closed rows, so every editable closed source is lost.
- The Mac silent merge (`loadClosedTaskHistoryIfNeeded`) is gated on
  `dependencyDirection != nil || isWikilinkTask`, so it nominally covers `*` too. `*`
  never sends `-O`, though, so `omittedClosedTasks` is nil and the merge never fires
  there. Deleting the merge removes it everywhere.
- Report open question 5 (collapse recurring chains into one `×N` row) is decided here,
  not embedded: **no for v1**, listed under Follow-ups. Its alternative would need chain
  identity across three repos, which is not a local change.

## The scope contract (every phase implements this)

**Eligible pickers (Open default ⇄ Closed on ⌘X):**

- Obsidian Task Card `Links to` (`l`, Ctrl+Shift+L, Space on LINKS, `+` chip, counted
  open) and `Linked from` (`⇧L`, Space on LINKED FROM)
- Obsidian `((` Task Wikilink Modal (non-Pomodoro)
- Obsidian `((` prose LINK band (every `proseField` host)
- Mac `/` Go To · Tasks, `((` Draft Task Wikilink, `~` / `=` Links To, `~~` Linked From
- Mac Pull-In reason `((` band

**Open-only (no toggle, no silent merge):**

- Mac `&` and Obsidian `Depends on` (`b`); see the callout below
- Mac `*`, `:`, `^`, `!`, `+`, `@route+`, `Similar tasks`
- Obsidian `⇧B` Blocks, Pomodoro `((`, `[[note^^`, and the successor card (its Ctrl+X
  stays Done)
- Mac `//` keeps its own `⌘X Show Archive` / `Show Notes`.

> [!decision] depends_on_scope = cmd_x_both Mac `&` joins `supportsClosedTaskScope` in
> `mac-relation-scope`, with chip reopen keeping its scope. bob-cli
> `dependency_candidates` under `-C` orders with `order_closed_for_picker` and gains the
> same additive `closed` / `closed_at` fields in `cli-relation-closed`. Obsidian `b`
> gains the same scope state, pill, and footer in `obsidian-links-stage`. Closed rows
> carry a quiet `never blocks` note.

**Partition.** `closed = !open || in done/`. Open scope shows the rest. The two scopes
never overlap and together cover the whole catalog. An unchecked task inside `done/` is
Closed and wears `Archived`.

**Closed order** (bob's `order_closed_for_picker`, mirrored in JS):

1. Fuzzy score, descending (a typed query only).
2. `#hide` rows last.
3. Dated rows before undated ones.
4. Close date, newest first (`[completion::]` for Done, `[cancelled::]` for Cancelled).
5. Same-day `closed_at`, newest first; rows with a minute before rows without one.
6. `note_path`, then `line`.

An empty filter uses the same order. Obsidian `Links to` keeps LG28: foreign daily-note
Event Tasks are omitted on an empty filter in both scopes.

**Key chord.**

- `⌘X` on macOS (Mac Capture and macOS Obsidian). In Obsidian off macOS it is `Mod+X`,
  shown as `Ctrl+X`.
- The modifier set must be exact. The toggle ignores auto-repeat, IME composition or
  marked text, and stages that never claim it: Relation Label, Add Block ID / name, the
  successor card, and open-only pickers.
- Every scope chip and footer hint is also a focus-safe click target that never steals
  focus from the text field.

> [!decision] cut_on_selection When yes, a non-collapsed text selection
> (`selectionStart !== selectionEnd`, or a non-empty field-editor selection on the Mac)
> routes ⌘X to native Cut. The toggle fires only with a collapsed caret. When no, ⌘X
> always toggles inside eligible pickers.

**Session lifecycle.**

- Every fresh trigger starts Open.
- ⌘X is the only transition. Typing, backspace, and zero matches never change scope.
- Scope is preserved, along with filter text and caret, across:
  - `~` / `=` direction flips
  - entering and leaving Relation Label (⌃↵) and Add Block ID
  - Esc clearing a non-empty filter
  - background index or badge refreshes
  - a Mac reopen chip on the same token (a new token starts Open)
- A toggle moves the selection to the first selectable **candidate** row, never onto a
  CURRENT row.
- Obsidian Tab marks (`markedLines`) survive toggles, so one `↵` can link open and
  closed rows together. A toggle disarms LG31's single-row `⇄` confirm.
- CURRENT rows (existing LINKS, LINKED FROM, `💬` mentions) show in both scopes.
  Empty-filter TIED BY A DEPENDENCY rows follow the scope.

**Visual contract.** Open scope keeps today's calm chrome plus one footer hint. Closed
scope adds an unmistakable warm-archival cue:

| Element           | Open                                                | Closed                                                                                                                                                                                           |
| ----------------- | --------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Scope chip        | none                                                | amber `✓ Closed` pill (Obsidian: `color-mix(in srgb, var(--color-orange) 14%, transparent)`, 38% border; Mac: `Color.orange.opacity(0.14)`, `0.30` under Increase Contrast, `archivebox` symbol) |
| Mac capsule title | `Go To · Tasks` etc.                                | `Go To · Closed`, `Link to Task · Closed`, `Links To · Closed`, `Linked From · Closed`                                                                                                           |
| Obsidian subtitle | `searching 668 open tasks`                          | `searching 6,063 closed tasks · newest first`                                                                                                                                                    |
| Footer hint       | `⌘X show closed` (Obsidian), `⌘X Show Closed` (Mac) | `⌘X show open` / `⌘X Show Open`                                                                                                                                                                  |
| Row badge         | unchanged                                           | `Done Dec 14`, `Cancelled Nov 30`, `Cancelled Oct 3, 2025` (prior year), bare `Done` / `Cancelled` when undated; quiet `Archived` on `done/` rows                                                |
| Prose band header | `🔗 LINK · tasks`                                   | `🔗 LINK · closed tasks` + compact pill + clickable keycap                                                                                                                                       |

- Selectable closed rows stay full contrast and are never struck through (LC3). Dimming
  is reserved for rows that genuinely can't be selected.
- Success green is never used, because Closed includes Cancelled.
- Scope changes are announced to assistive tech ("Showing closed tasks, N matches")
  through `aria-live="polite"` or `AccessibilityNotification.Announcement`.

> [!decision] scope_copy = completed Replace every `Closed` / `closed` scope word in the
> table with `Completed` / `completed`. Keep Mac `/` and `((` as they are today and use
> `Completed` in Obsidian. Row badges still name Done or Cancelled. bob-cli's wire
> `group: "completed"` is untouched either way.

**Zero-match states.** These are non-selectable rows. Clicking the `⌘X …` part toggles
the scope.

- Obsidian counts the inactive partition in memory, and only when the active one is
  empty (<1 ms, no I/O):
  - `No open tasks match “q” · ⌘X shows 2 closed`
  - `No closed tasks match “q” · ⌘X shows 1 open`
  - `No tasks match “q”` when neither scope matches
- Mac zero-match states spawn **zero subprocesses**:
  - `No open tasks match “q” · ⌘X Show Closed`, only when `omitted_closed_tasks > 0`. It
    shows an exact count only when the closed snapshot is already cached.
  - `No closed tasks match “q” · ⌘X Show Open`
- Linked From Closed miss:
  `No editable closed tasks match “q” · archived tasks are read-only (~ flips to Links To)`.
- Prose bands: `No open tasks match — ⌘X for closed, or esc` and its mirror.

**Lane costs** (`decisions:capture-keystrokes-have-latency-budgets` claim 6):

- **bob-cli `capture-complete` relation lanes.** Flagless and `-O` JSON stay
  byte-identical. `~ -C` / `~~ -C` run once per toggle, not per keystroke, and are
  benched before and after. `~~ -C` shrinks: about 5,000 `done/` rows that could never
  be selected are dropped.
- **Mac Pull-In `((` lane** (per debounced edit). The payload drops from ~3.36 MB
  (unflagged) to ~311 KB (`-O`).
- **Mac picker local filter** (≤16 ms). The first Open → Closed press makes one
  latest-wins `-C` request while the current rows stay on screen. Return toggles make
  zero subprocesses (cache). A zero-match miss no longer starts a background ~3.2 MB
  `-C` fetch.
- **Obsidian.** Partitions live in memory. Inactive-partition counts run only on zero
  matches.
- **Pre-existing.** The `((` `-O` payload (~311 KB) is slightly above the <300 KB
  budget. `cli-relation-closed` measures it and files a task bead if it is still over.
  It is not fixed here.

## Phases

### cli-relation-closed — bob-cli relation closed scope, vectors, and contract docs

1. **Closed pool and order** (`relation_candidates` in
   `src/native/capture_complete/candidates.rs`). Under `closed_tasks`, build the pool
   with `capture_dependency_tasks::order_closed_for_picker(&discovered.tasks, query)`
   instead of `relation_picker_order`.
   - For `RelationDirection::From`, keep only rows where
     `!is_relation_source_read_only(bob_dir, task)`. That means editable Done and
     Cancelled tasks in living notes. `done/`, daily notes, and read-only files are
     omitted.
   - Flagless and `-O` responses keep `relation_picker_order` exactly as it is.
   - Self, duplicate-ID, malformed-LINKS, and ID-less-archive guards apply unchanged.

   > [!decision] linked_from_archives = disabled Keep read-only closed `~~` sources
   > instead, disabled with `read-only note` and ordered after every editable closed row
   > (two closed-order passes, concatenated).

2. **Wire fields** (`RelationCandidate` in `src/native/capture_complete/model.rs`). Add
   `closed: Option<String>` and `closed_at: Option<String>`, both
   `skip_serializing_if = "Option::is_none"`. Populate them only under `closed_tasks`,
   from the task's close date and minute, exactly as `((` and `/` closed rows do.
   - The change is additive: `schema_version` stays 1 and the commit subject gets no
     `!`.

3. **Help text and contract docs.**
   - Update the `-C` / `-O` clap help in `src/native/capture_complete/cli.rs` so it
     names `~~`'s editable-source pool, then run `just docs-gen`.
   - In `docs/capture.md`:
     - Document `~` / `~~` `-C` ordering, `closed` / `closed_at`, and the `~~ -C` pool.
     - Replace the "When the query has no open match, refetch with `-C`" sentence with
       the client scope contract: Open by default, `-C` only on an explicit user toggle,
       never an automatic merge.
     - Add a short **Task picker scope** section that states the contract above
       (eligible vs open-only pickers, partition, order, lifecycle, CS vectors). Later
       phases link to it.
   - Update the `docs/reference/json-capture.md` row and the list of contexts carrying
     `closed_at` in `docs/task-instants.md#json`.
   - Run `just docs-check`.

4. **Shared parity vectors** (`tests/fixtures/task_wikilinks/vectors.json`). Add an
   optional per-vector `scope: "open" | "closed"`; absent means today's flagless
   behaviour. Add closed-scope vectors covering:
   - Done vs Cancelled close-date sources
   - same-day `closed_at` ordering, and untimed after timed
   - undated rows last, and `#hide` last
   - an unchecked task in `done/` counting as Closed
   - score-first ordering for a typed query

   Teach the Rust harness in `src/native/capture_task_wikilinks.rs` to honor `scope`. Do
   not edit bob-plugins. Its mirror is hash-pinned and is refreshed in
   `obsidian-scope-core`.

5. **Tests** (`src/native/capture_complete/tests/relations.rs`). Cover `~` and `~~`
   across flagless, `-O`, and `-C`:
   - `-C` orders newest close first.
   - `closed` / `closed_at` appear only under `-C`.
   - `~~ -C` admits editable closed living-note sources and omits `done/` and daily
     sources.
   - Flagless and `-O` JSON match the pre-change bytes.
   - `bob capture --dry-run` accepts a `~~note:closed-id` picked from that list.
   - `-L -T -O` / `-C` regression for prose `((`.

6. **Bench.** Run `scripts/dev/bench_capture` before and after, adding `~ -C` / `~~ -C`
   cases if they are missing, and put the numbers in the commit body.
   - Measure the `((` `-O` payload against the 300 KB budget. If it is over, file a task
     bead via `/sase_new_task` instead of fixing it here.

Satisfies the bob-cli half of CS7.

### obsidian-scope-core — shared JS scope helpers, the `((` modal, and `api.taskLinks` v2

Repo: bob-plugins (`plugins/block-id-prompt`, plus a twin copy in
`plugins/bob-navigation-hotkeys`).

1. **Twin fragment of pure helpers.** block-id-prompt owns the fragment and
   bob-navigation-hotkeys copies it byte for byte, enforced by a twin-copy test in the
   style of `scripts/test-task-close-fields-twin.cjs`. The helpers:
   - **close-date extraction.** Done reads `[completion::]` and Cancelled reads
     `[cancelled::]`. `[closed_at::]` counts only when its date equals the close date
     (check `docs/task-instants.md`). Reuse `016-task-close-fields-twin.js` readers
     where they exist.
   - `isClosedOrArchivedTask`
   - `compareClosedTasksNewestFirst`, which must equal bob's order exactly
   - `formatCloseBadge(status, isoDate, now)`
   - `isClosedScopeToggleKeydown(event, inputEl)`: Mod is meta on macOS and ctrl
     elsewhere, with no extra modifiers, `!event.repeat`, and `!event.isComposing`, plus
     the `cut_on_selection` collapsed-selection rule.
   - a platform hint-label helper

   Keep every fragment ≤1,000 lines.

2. **Vector mirror.** Refresh `scripts/fixtures/task_wikilinks/vectors.json` from
   bob-cli, update `EXPECTED_FIXTURE_SHA`, and make the JS model honor `scope` so the
   closed vectors pass.

3. **`((` Task Wikilink Modal** (`031`, `032`, `087`, `088`):
   - Add `showClosed` scope state. A fresh modal is Open. Pomodoro `((`
     (`pomodoroContext != null`) stays open-only and shows no hint.
   - Partition the pool before scoring and slicing, and sort Closed with the comparator.
   - Retire the trailing `Completed history` group.
   - Keep the scope through the Add Block ID sub-stage (`pickerState()`).
   - Add the pill and footer hint, the `Done Dec 14` / `Cancelled Nov 30` / `Archived`
     badges, the counted zero-match row, and the live-region announcement.

4. **`api.taskLinks` v2** (`132`, `132a`):
   - Bump `version` to 2.
   - `session.rank(query, { scope })` takes `"open" | "closed"`. It caches per
     `(scope, query, revision)` and returns
     `{ rows, total, openCount, closedCount, scope, indexing }`.
   - `rank(query)` with no options keeps v1's mixed ranking (see Verified).

5. **Docs and gates.**
   - Update `docs/block-id-prompt.md` and any keyboard reference, then run
     `npm run docs:check`.
   - Run `npm run build`, `npm test`, and `npm run validate`, then `bob plugins sync`.

Satisfies CS1, CS2, CS4, and CS9 for the Obsidian `((` modal.

### obsidian-links-stage — Task Card `Links to` / `Linked from` scope

Repo: bob-plugins (`plugins/bob-navigation-hotkeys`: `304`, `304a`, `305`, `306`, `410`,
`426`, `426b`, `427`, `450`).

1. **Scope state.** Thread `scope: "open" | "closed"` through `planRelationStageView` /
   `planLinkedFromStageView`. Every fresh entry is Open.
2. **RESULTS and CURRENT.**
   - RESULTS follow the scope. Retire the trailing CLOSED section that appears on an
     empty filter.
   - CURRENT shows in both scopes. Dedupe RESULTS against every CURRENT key before
     filtering.
   - Empty-filter TIED BY A DEPENDENCY follows the scope.
   - Closed sorts with the twin comparator. LG28 is kept in both scopes.
3. **Linked from Closed.** Offer editable closed tasks in living notes only: no `done/`
   and no daily notes (LG29). This matches bob-cli `~~ -C`. Use the Linked-From
   zero-match copy from the contract.

   > [!decision] linked_from_archives = disabled Also list read-only `done/` sources,
   > disabled, below the editable closed rows, in step with bob-cli.

4. **Preservation.**
   - Scope survives `~` / `=` flips, Relation Label (⌃↵) and back, Add Block ID and
     back, and background cache or badge refreshes (`relationStageShowClosed` or its
     successor).
   - `markedLines` survive toggles. The subtitle notes `N marked` and the footer reads
     `↵ apply N`.
   - A toggle disarms LG31 `⇄` arming and focuses the first candidate row.
5. **Key ownership.** Claim Mod+X only in the list stage. Never claim it in
   relation-label, blockid/name, the successor card, `Depends on` (`b`), or `⇧B`.

   > [!decision] depends_on_scope = cmd_x_both Give `b` (`290`, `300`) the same scope
   > state, pill, footer, and Closed sort. CURRENT already keeps closed prerequisites.

6. **Visuals.** Subtitle counts, the amber pill, the footer hint (Ctrl+X off macOS), and
   zero-match copy exactly as in the contract.
7. **Docs and tests.**
   - In bob-cli `docs/task-relations.md`, rewrite LG24 for the scope. Add LG vectors for
     CS1–CS6 and CS10 and link the `docs/capture.md` Task picker scope section.
   - Update bob-plugins `docs/bob-navigation-hotkeys.md` and the task-relations plugin
     reference.
   - Update `scripts/test-navigation-relation-stage-render.cjs` (LG24) and add tests for
     every new vector.
8. **Gates.** The bob-plugins gates, then `bob plugins sync`.

Satisfies CS1–CS7 and CS10 for Obsidian.

### obsidian-prose-band — `((` LINK band scope for every `proseField` host

Repo: bob-plugins (`plugins/bob-navigation-hotkeys`: `189c`, `189d`, `189e`).

- Give each `((` token its own scope. A new token starts Open, and leaving the token
  resets to Open.
- Handle Mod+X in `stage === "list"` before the Meta early-return.
- Rank through `api.taskLinks` v2 with an explicit `scope`. Against a v1
  block-id-prompt, show no toggle and keep today's ranking.
- Render the header, pill, clickable keycap, and empty-band copy from the contract.
  Every modal host that embeds the band (Work, Schedule, Rotten, Cancel, Bank, Record,
  Property, Intention, Mail, Article) inherits it.
- Add band-model tests, update the prose-field docs, then run the gates and
  `bob plugins sync`.

Satisfies CS9 for Obsidian.

### mac-relation-scope — strict ⌘X for `((`, `~`, `~~`; silent merge deleted; scope bugs fixed

Repo: bob-mac-capture.

1. **Delete the silent merge.** Remove `loadClosedTaskHistoryIfNeeded`,
   `cancelClosedTaskHistoryLoad`, `dependencyClosedHistoryTask`,
   `CapturePickerState.closedHistoryLoaded`, and their call sites. Update
   `CaptureCompletionSnapshotPanelTests` and `CaptureWikilinkTaskPanelTests` to assert
   that a zero-match filter sends no `-C` request.
2. **Eligible sources.** `CapturePickerSource.supportsClosedTaskScope` covers
   `.taskGoto`, `.wikilinkTask`, `.linksTo`, and `.linkedFrom`. `.dependency` and
   `.blockedTask` stay open-only, and `&` chip reopen sends `-O`.
3. **Router** (`CaptureKeyCommandRouter`). ⌘X (exactly `.command`, no auto-repeat)
   toggles only for an eligible source, and only when the field editor has no marked
   text and, under `cut_on_selection`, a collapsed selection. Otherwise it is native
   Cut.
4. **Scope bug fixes** (`CapturePanelModel.swift`):
   - `startClosedTaskScopeFetch` sends `openFirst: !includesClosedTasks` for `((`, `~`,
     and `~~`.
   - `taskCatalogIndex` uses `dependencyPickerIndex(direction:)` for relation sources
     and keeps `dependencyOwner`.
   - `handleRelationLiveFlip` carries `includesClosedTasks`.
   - Chip reopen keeps the chip's scope for scoped sources.
   - The `.relation` Add Block ID arm passes `allowClosed` for editable Done and
     Cancelled rows.
5. **Rows.** Decode relation `closed` / `closed_at` with `decodeIfPresent`. `~` / `~~`
   closed rows reuse the close-date badge `/` and `((` already render. Local filtering
   keeps bob's order for ties.
6. **Empty states.** The zero-subprocess Mac states from the contract, with the `⌘X`
   part clickable.
7. **Older bob.** `~~` Closed renders whatever bob returns, with no probe.
8. **Gates.**
   - `just portable-check`, then the scratch-copy typecheck on the Mac (best effort, per
     `AGENTS.md`).
   - `Scripts/capture-perf-report` before and after for `~` open and the first ⌘X.
   - `Scripts/macos-ci-check` before landing.
   - After the push, watch the exact-SHA macOS CI run to green with `/sase_monitor`.
   - Update `docs/relationship-pickers.md` and `docs/keyboard.md`, then run
     `just docs-check`.

Satisfies CS1–CS4 and CS6–CS8 for the Mac.

### mac-scope-presentation — unified copy, Closed capsule, and the session snapshot cache

Repo: bob-mac-capture (`CapturePickerPresentation.swift`,
`CaptureClosedTaskScopeState.swift`, picker presentations, panel views).

1. **Copy.** Capsule titles, footer hints, and row badges exactly as in the contract
   table, across `/`, `((`, `~`, and `~~`. `//` keeps Archive/Notes, and the wire
   `group: "completed"` is untouched.
2. **Capsule.** The amber tint and `archivebox` symbol from the contract, as a
   focus-safe button that toggles. The footer hint is clickable too.
3. **Session snapshot cache** (adjustment A8). `CaptureClosedTaskScopeState` holds
   `cachedOpenSnapshot` and `cachedClosedSnapshot`, keyed by draft snapshot, replacement
   range, source, direction, and bob identity.
   - The first Open → Closed press makes one latest-wins `-C` request while rows stay
     visible, with a `Loading closed tasks…` subtitle. Activation is gated against a
     stale swap, and ⌘X during the request supersedes it.
   - Return toggles use the cache and spawn no subprocess. Any change to the key
     invalidates the cache.
   - A failure reverts the scope with `Couldn't load closed tasks · ⌘X Retry`. An older
     bob without `-C` support shows `Update bob to show closed tasks`.
   - Exact zero-match counts appear only from the cache.
4. **Accessibility.** Announce scope changes with
   `AccessibilityNotification.Announcement`.
5. **Bench.** `Scripts/capture-perf-report`: a return toggle must stay within the ≤16 ms
   local-filter budget, and the first Closed fetch within the ≤100 ms picker-open p95.
6. **Docs and gates.** Update `docs/task-pickers.md`, `docs/wikilink-completion.md`,
   `docs/pickers.md`, and `docs/keyboard.md`, then run `just docs-check`. Run the same
   Swift gates and exact-SHA CI watch as `mac-relation-scope`.

Satisfies CS2's 0 ms return toggle and the Mac half of the visual contract.

### mac-pullin-scope — Pull-In reason `((` band: Open by default, ⌘X for Closed

Repo: bob-mac-capture (`CapturePanelModel.swift` `schedulePullInLinkFetch`,
`PullInLinkState.swift`, `CapturePullInLinkBand.swift`).

- `PullInLinkState` gains a per-token scope. The fetch sends
  `openFirst: !includesClosedTasks` / `includeClosedTasks` for the active `((` token.
- ⌘X toggles when `pullInLink.isTasks && !pullInLink.isNaming`, under the same router
  rules as the pickers. Leaving the token resets to Open.
- Render the header, pill, keycap, and empty-band copy from the contract.
- If an older bob rejects the flags, fall back to today's unflagged request.
- Bench the per-edit payload (~3.36 MB → ~311 KB) with `Scripts/capture-perf-report`.
- Update the docs, then run the Swift gates and the exact-SHA CI watch.

Satisfies CS9 for the Mac.

### scope-contract-sweep — cross-surface copy and docs reconciliation

Repos: bob-cli, plus the bob-plugins and bob-mac-capture docs.

- Walk CS1–CS10 against the shipped docs in all three repos and fix any wording that
  drifted from the contract table.
- Make sure the `docs/capture.md` Task picker scope section links to each surface's
  reference.
- Run `just docs-check` in bob-cli (the site mounts the sibling docs),
  `npm run docs:check` in bob-plugins, and `just docs-check` in bob-mac-capture.

> [!decision] record_scope_decision When yes, write
> `decisions:task-pickers-toggle-closed-with-cmd-x` through `/sase_memory_write`. It
> should state the binary contract, eligible vs open-only pickers, the Cut rule,
> invariant CURRENT, no silent fallback, and the rejected alternatives (open-first mixed
> lists, an Open → Closed → All cycle, `is:closed` query syntax, persisted scope). Cite
> the research label, this plan, and the landed commits. When no, and no human reviewed
> the plan, record a `PROPOSED FOLLOW-UP:` note on this phase bead instead.

## Acceptance vectors

| ID   | Scenario                                                          | Expected                                                                                                                                                                        | Owners                                                                                |
| ---- | ----------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| CS1  | Open `l`, `((`, prose `((`, Mac `/` / `((` / `~` / `~~`           | Starts Open; no closed or `done/` candidate rows; footer shows the ⌘X hint                                                                                                      | all surface phases                                                                    |
| CS2  | Query whose best fuzzy match is closed (old LG24)                 | Open shows only open matches or the zero-match state, never auto-loading history. ⌘X shows the closed match first with its Done/Cancelled badge; ⌘X again restores Open in 0 ms | obsidian-scope-core, obsidian-links-stage, mac-relation-scope, mac-scope-presentation |
| CS3  | Owner already links a closed task                                 | It stays in CURRENT in Open scope, and `↵` unlinks it; a toggle never lands on CURRENT                                                                                          | obsidian-links-stage, mac-relation-scope                                              |
| CS4  | Highlight filter text, press ⌘X                                   | Native Cut and no toggle (`cut_on_selection`); with a collapsed caret, the toggle keeps query and caret                                                                         | obsidian-scope-core, obsidian-links-stage, mac-relation-scope                         |
| CS5  | Obsidian `Links to`: mark an open row, ⌘X, mark a closed row, `↵` | Both link in one batch; LG31 arming was disarmed                                                                                                                                | obsidian-links-stage                                                                  |
| CS6  | `~` / `=` in Closed scope                                         | Direction flips, filter kept, still Closed                                                                                                                                      | obsidian-links-stage, mac-relation-scope                                              |
| CS7  | Linked From Closed + ID-less editable closed task                 | Lists editable closed living-note tasks newest first, with no `done/` or daily sources; accepting mints a `^id` (`allowClosed`)                                                 | cli-relation-closed, obsidian-links-stage, mac-relation-scope                         |
| CS8  | Mac `&`, Obsidian `b`, zero open matches                          | Stay open-only: no merge, no toggle; `&` chip reopen sends `-O` (per `depends_on_scope`)                                                                                        | mac-relation-scope, obsidian-links-stage                                              |
| CS9  | Pull-In `((` and every Obsidian prose `((` band                   | Open by default (`-O` / v2 `scope: "open"`); ⌘X shows `LINK · closed tasks` for that token                                                                                      | obsidian-prose-band, mac-pullin-scope                                                 |
| CS10 | Empty filter in Closed scope                                      | Newest close first; Obsidian `Links to` keeps LG28                                                                                                                              | obsidian-links-stage, cli-relation-closed                                             |

## Follow-ups (not in this epic)

- **`×N` collapse of recurring occurrence chains** on an empty Closed filter. Revisit
  only if recurring chores feel noisy in daily use.
- **The `((` `-O` payload vs the <300 KB budget.** `cli-relation-closed` measures it and
  files a bead if it is over.
- **A `~~ -C` capability probe**, only if the degraded old-bob rows confuse in practice.
