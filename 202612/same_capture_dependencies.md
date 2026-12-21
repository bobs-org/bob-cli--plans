---
tier: epic
title: Same-capture dependencies with &- and &^id
goal: "One bulk capture can wire dependencies and relations between the tasks it
  creates: `&-` for the previous task and `&^id` for a named task in either direction.
  Mac Capture gets a draft-aware `In this capture` picker. Errors fail closed with
  teaching messages, previews show the final state, and the vault format stays
  unchanged.

  "
decisions:
  previous_token:
    ask: Which token should mean "the previous task in this capture"?
    choices:
      dash: "&- *- ~- ~~-; a bare &^ stays an incomplete, draft-only picker query"
      caret:
        "&^; one key shorter, but backspacing &^api to &^ silently binds the previous
        task"
    default: dash
    why: one symbol per concept, so no prefix of &^id ever means something else
    answer: dash
  blank_line_ids:
    ask:
      Let a standalone blank-line task take a trailing ^id (feat(capture)!, grammar 53)?
    default: true
    why:
      blank-line and @@route drafts then name tasks like list bullets; today ^id lands
      as prose
    answer: true
  unnamed_pick:
    ask: What should picking a non-adjacent draft task that has no ^id do?
    choices:
      splice: Append a suggested ^id to that task and insert &^id, as one undoable edit
      confirm: Show both edits on a confirm card first; Return applies them as one undo
      named_only:
        Disable the row ("name it with ^id first"); only &- and named rows insert
    default: splice
    why:
      the draft is unsaved text, so the edit is free to undo; a modal costs a key per
      pick
    answer: splice
  all_relation_sigils:
    ask: Ship draft-local targets for ~ and ~~ relations alongside & and *?
    default: true
    why:
      all four share one picker and mirrored scanners; without ~, = stays blind to draft
      tasks
    answer: true
  decision_record:
    ask: Record this design as a new decisions:same-capture-dependencies strand?
    memory:
      - decisions:same-capture-dependencies
    default: false
    answer: true
phases:
  - id: list-directives
    title: Fail closed on list-bullet directive errors
    depends_on: []
    size: small
    description:
      "list-directives: fix bead bob-cli-11u. Unknown, unfinished, and repeated item
      directives on @route list bullets must refuse in capture-parse, dry-run, and real
      capture alike."
  - id: born-together
    title: Born-together correctness and graph caching
    depends_on: []
    size: medium
    description:
      "born-together: make three fixes that need no new grammar. Newborn tasks are never
      fresh-stamped by * or dependency drops. Earlier preview cards show the settled
      end-of-batch state. DependencyGraph reads the vault once per capture, not once per
      dependency item."
  - id: draft-grammar
    title: Draft-local tokens, blank-line ^id, and draft diagnostics
    depends_on:
      - list-directives
    size: medium
    description:
      "draft-grammar: lex &- / &^id (plus *, ~, ~~ forms), allow a trailing ^id on
      standalone tasks, and build the DraftTargetTable with every local_ref_* diagnostic
      and the cycle check. Add the capture-parse draft_ref JSON, bump grammar to 53, and
      keep capture execution fail-closed for now."
  - id: backward-edges
    title: Execute backward draft edges
    depends_on:
      - draft-grammar
      - born-together
    size: medium
    description:
      "backward-edges: wire the DraftTargetTable into the batch planner. Reserve
      explicit IDs early, mint IDs for referenced tasks, and record each item's staged
      identity. Run backward edges through the unchanged writers, add the no-vault fast
      path and preview JSON, and prove byte-equivalence to explicit locators."
  - id: draft-complete
    title: Draft-aware capture-complete
    depends_on:
      - draft-grammar
    size: medium
    description:
      "draft-complete: add --draft-candidates. In this capture rows come first, with &-
      / &^id inserts and reparse-verified two-edit splices. Rows that would add a
      duplicate or a cycle show as disabled. &^ narrows the picker to draft rows only.
      Single-edit rows serve older clients and shell completion."
  - id: forward-edges
    title: Forward draft edges, link deferral, and user docs
    depends_on:
      - backward-edges
    size: medium
    description:
      "forward-edges: add Pass 2 for forward edges, defer Pomodoro links for
      forward-blocked :id items through the §13.5 guard, and remove the temporary
      forward refusal. Run the full 64-graph oracle and write the user-facing docs."
  - id: mac-picker
    title: Mac In this capture picker, single-undo splice, spans, previews
    depends_on:
      - draft-complete
      - forward-edges
    size: medium
    description:
      "mac-picker: in bob-mac-capture, add a grammar-53 gate for --draft-candidates and
      an In this capture section with above/below badges and a ^ filter. Apply
      draft_edits as one native undo, add draft_ref capsule spans and endpoint
      underlines, and show a this capture preview pill. The macOS CI run on the exact
      SHA must be green."
  - id: project-bullets
    title: Project-note bullet dependency parity
    depends_on:
      - forward-edges
      - draft-complete
    size: large
    description:
      "project-bullets: plan, then implement, &, *, ~, and ~~ on @area^slug@
      project-note bullets. This covers vault locators and draft-local &- / &^id, keeps
      the ^prj guards, and adds project bullets to the draft table and picker rows."
proposed_by: bbugyi200.athena.research.7f.plan
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-21 08:39:29
status: wip
---

- **PROMPT:**
  [prompts/202612/same_capture_dependencies.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/same_capture_dependencies.md)

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                                                           | Why                                                                                     |
| ------------ | ---------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| derives-from | [research:202612/same_capture_dependencies/same_capture_dependencies__final.md][1] | Final swarm report; its grammar, planner, picker, and phasing are this epic's baseline. |

[1]:
  https://github.com/bobs-org/bob-cli--research/blob/HEAD/202612/same_capture_dependencies/same_capture_dependencies__final.md

<!-- sase:links:end -->

# Plan: Same-capture dependencies (`&-`, `&^id`, draft-aware pickers)

## Context

Bryan asked for `bob.md#^local-dep-capture-syntax`: capture syntax for depending on
tasks created in the same bulk capture. A research swarm answered with **Build**
(`research:202612/same_capture_dependencies/same_capture_dependencies__final.md`; the
planner read it through its file snapshot `file:explicit:b3846422b0e235c415350b41`, and
phase agents may read the same ref with `sase artifact read`).

The report's main finding: half of the vault's dependency edges (188 of 378) join tasks
created on the same day, and 91% of those dependents wait on exactly one prerequisite.
So the linear chain must need no invented IDs. Fan-in shapes need named anchors.

**Baseline adopted without relitigating:** report §4 (grammar, execution model, wire
contract) and requirement adjustments A1–A9:

- **A1:** pickers and text syntax ship together.
- **A2:** all four sigils.
- **A3:** named references work in either direction.
- **A4:** draft-only scope; never fall back to disk.
- **A5:** trailing `^id` on blank-line tasks.
- **A6:** born-together freshness semantics.
- **A7:** settled previews.
- **A8:** `%t` / `-E` equivalence.
- **A9:** project bullets come last.

The examples below show the target behavior:

```text
# Linear chain: no invented IDs; step 1 stays Ready, steps 2–3 are born [?] Blocked
@bob
- Design the parser :design-parser
- Implement the parser &-
- Write conformance tests &-

# Fan-in, cross-route blank-line batch, forward reference, relation
@@sase
Announce release @ops &^cli &^mac

Ship bob-cli grammar 53 ^cli

Ship Mac Capture draft picker ^mac ~-|"starts after"
```

Every draft-local token resolves at capture time into ordinary vault Markdown. The
dependent gets one managed `⛓️ **DEPENDS ON:**` child line, derived `[dependsOn::]` /
`[id::]` fields, and a `[?]` checkbox. The prerequisite gets a generated
`🧱 **BLOCKS:**` mirror. The vault stores nothing new
(`decisions:task-deps-are-depends-on-links`).

### Verified against the code (master `12682e39a`)

These report claims were checked and hold:

- `GRAMMAR_REVISION = 52` is defined in `src/native/capture_language/mod.rs:141`.
- `stamp_fresh` runs without a newborn guard in two places:
  `src/native/capture/dependencies.rs:3073` (`plan_existing_task_dependencies`, the path
  `*` takes) and `src/native/capture/dependency_drop.rs:206`.
  `CaptureBatchPlanner::task_was_created` (`src/native/capture/batch.rs:476`) already
  exists and is used by other writers (`sub_bullet.rs`, `transfer.rs`,
  `relations_merge.rs`).
- `needs_new_task_id` (`src/native/capture/plan.rs:4905`) mints an ID only for snooze,
  `*`, `~~`, or merge-in. Nothing mints one for a plain task that another item refers
  to.
- `DependencyGraph::build` (`src/native/capture/dependencies.rs:1760`) has 5 call sites
  (`dependencies.rs:2958`, `:3352`, `link_guard.rs:372`, `:631`, `relations.rs:185`).
  Each call reads and scans every catalog note that is not staged. The `graph_builds` /
  `snapshot_read_counts` test counters already exist.
- `resolve_item_scoped(...).ok()` (`src/native/capture_language/item.rs:876`) runs
  before the list-bullet branch and discards its errors. This is open bead `bob-cli-11u`
  (READY, small).
- `validate_note` (`capture_language/dependencies.rs:198`) already refuses the empty
  note in `&:id`.
- The `~/`, `~5m`, and `~~strike~~` guards live in
  `capture_language/relations.rs:300–335`. `*` is lexed in
  `capture_language/dependencies.rs`.
- `capture-complete` receives the full draft plus `--cursor`. An `--open-first` option
  already exists (`capture_complete/engine.rs`), and the Mac retries without it when an
  older bob rejects it (`BobProcessClient.swift:1655–1720`).
- Mac gating uses `Sources/CaptureCore/CaptureGrammarGate.swift`, one
  `supportsX(grammar)` per revision.
- `CaptureNativeRewriteEdit` and `applyBlockIDSpliceNatively`
  (`CapturePanelModel.swift`) and `DependencyPickerIndex`
  (`DependencyPickerPresentation.swift`) exist as the report describes.
- `@area^slug@` project bullets parse through a separate path
  (`capture_language/project_tasks.rs`, `capture/project_note.rs`). That path has no `&`
  / `*` / `~` support today.

### Planner refinements to the report (called out)

1. **Forward-blocked items, defined precisely.** Every draft edge becomes a pair:
   (dependent, prerequisite). An item is _forward-blocked_ when it is the dependent of
   an edge that gets written after the item itself was staged. There are three cases:
   - it carries a forward `&`;
   - a later item's `*-` / `*^id` targets it;
   - an earlier item's forward `*^id` targets it.

   The report's definition missed the third case.

2. **No release can silently mis-execute.** Phases land on master and ride the daily
   train, so an unfinished feature must refuse rather than misbehave:
   - **draft-grammar:** valid draft refs refuse at `bob capture` with
     `local_ref_unsupported`.
   - **backward-edges:** lifts that refusal, but forward refs still refuse with
     `local_ref_forward_unsupported`.
   - **forward-edges:** lifts the forward refusal.

   Parse-time diagnostics stay final throughout.

3. **Settled previews move into `born-together`.** The stale-preview bug (report gap 6)
   already happens today with explicit `&route:id` locators.
4. **`capture-parse` also returns `resolved_span`** (the target's `^id` / `:id` token,
   or its title text for an unnamed `&-` target). The Mac can then underline the
   matching endpoint without computing ranges itself
   (`decisions:mac-capture-is-a-thin-client`).
5. **The Mac sends `--draft-candidates` only when bob reports grammar ≥ 53**
   (`CaptureGrammarGate`). If bob still rejects the flag, the Mac retries without it,
   the same way it handles `--open-first`.
6. **Docs ship with the behavior.** Each phase documents what it ships, instead of
   leaving all docs to the Mac phase.
7. **`project-bullets` is `large` (plan-first).** It is the least specified part of the
   report, and its parser path is separate from the main one.
8. **Two open questions are settled here, not as decisions** (plans allow at most 5
   decisions):
   - _Open question 5 (blocked `:id` dependents):_ keep the existing
     `docs/task-dependencies.md` §13.5 link guard. The dependent is born `[?]` and
     unlinked with `link_guard: not_linked`, and open Ready prerequisites rise to `[*]`.
   - _Open question 6 (project bullets):_ adopted as the final phase.

## Grammar (revision 53)

All draft-local tokens are recognized only where the matching vault locators
(`&note:id`, `*note:id`, `~note:id`, `~~note:id`) already are: the leading and trailing
modifier runs of parent task lines and eligible child tails. They follow the same
`[[wikilink]]`, `` `code` ``, and backslash-escape rules (`\&-`, `\&^id`, `\*-`, `\~-`,
and so on).

| Token                                                        | Class                            | Meaning                                                                                                                                                                                                  |
| ------------------------------------------------------------ | -------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `&-`                                                         | Complete, `DraftRef::Previous`   | This task depends on the previous task item.                                                                                                                                                             |
| `*-`                                                         | Complete, `DraftRef::Previous`   | The previous task item depends on this task. The `**` and `*text*` emphasis guards still apply.                                                                                                          |
| `~-[\|label]` / `~~-[\|label]`                               | Complete, `DraftRef::Previous`   | A directed relation (`To` / `From`) with the previous task item. The `\|\|label` one-off hide still applies.                                                                                             |
| `&^` / `*^` / `~^` / `~~^`                                   | Partial                          | An incomplete modifier. Its `needs` lists `task_dependency`, `blocked_task`, or `relation_target`. It narrows completion to draft rows, and submit refuses it.                                           |
| `&^<id>` / `*^<id>` / `~^<id>[\|label]` / `~~^<id>[\|label]` | Complete, `DraftRef::Anchor(id)` | Targets the one task created in this draft with an explicit `^<id>` or `:<id>`, earlier or later in the draft.                                                                                           |
| `text ^<id>` on a standalone task item                       | Sets the block ID (`!`)          | A valid trailing `^<id>` (per `is_block_id`; `prj` is reserved) names an ordinary blank-line task, keeping its `@@route` or default inbox routing. A lone `^` stays prose. `\^id` stays a literal `^id`. |

> [!decision] previous_token = caret The previous-task token is `&^` (`*^`, `~^`,
> `~~^`), and `&^` becomes Complete. Everything else stays the same. Disambiguation
> becomes the parser's job: `&^` followed by end of token means "previous". Completion
> on a bare `&^` then offers both "previous" and the named rows. The draft-grammar phase
> must add tests showing that shortening `&^<id>` to `&^` by backspacing changes the
> resolved target, and the Mac phase must not suppress the picker after `^`. `&-` is not
> lexed and stays an ordinary partial search query.

> [!decision] all_relation_sigils = no Ship only the `&` and `*` forms. `~-`, `~^`,
> `~~-`, and `~~^` stay what they are today (partial search queries or literals). The
> relation scanner is unchanged, and draft-complete returns no `In this capture` rows in
> `relation_to` / `relation_from` contexts. File a follow-up bead for relation parity.

> [!decision] blank_line_ids = no A trailing `^id` on a standalone blank-line task stays
> literal prose, and there is no `!` break. Blank-line items can be named only with
> `@route^id` / `@route:id`. In draft-complete, an unnamed non-adjacent standalone item
> with an explicit route marker gets its stamp as `@<route>^<slug>`. One without a route
> marker renders disabled ("give it @route^id first"). The draft-grammar commit becomes
> a plain `feat(capture)`.

**What does not change:**

- `&-foo` (a hyphen followed by more characters) stays an ordinary Partial search query.
- `~/path`, `~5m`, and `~~strike~~` keep their literal guards.
- `!-` and `!^id` refuse with "cannot complete a task created in the same capture".

**Which items can be targets:**

- **Anchors (`^<id>`).** An anchor target is a task created in this draft that carries
  an explicit `@route^id`, `@route:id`, list `- text ^id` / `- text :id`, or standalone
  `text ^id`. Two items may use the same explicit ID on different routes unless an
  unqualified `&^id` refers to it; that refuses as ambiguous. Two items requesting the
  same ID in the same destination note refuse with `duplicate_capture_block_id`.
- **Previous-task tokens.** `&-`, `*-`, and `~-` bind to item `i - 1`, which must be one
  task with a single, known identity. Capture refuses rather than skipping over any
  other kind of item:
  - notebook notes, records, and URL references;
  - Pomodoro session operators (`+2`, `x`);
  - `!` completions;
  - multi-target `@a+x @b+y` fan-out.

  A single-target existing-task item (`@route+id`, `^route:id`) has one identity, so it
  may hold `&-` or be its target.

- **Project-note items.** `&-` after an `@area^slug@` item resolves to
  `(<area>_<slug>.md, "prj")`. `&^slug` gets a targeted diagnostic explaining that
  `@area^slug@` names the note, whose task is `^prj`.
- **Templates.** Draft refs resolve after `%t` template expansion, so they behave
  exactly as `bob capture -E` would. A `&-` on row 1 refuses with
  `local_ref_no_previous`.

### Refusals

`bob capture-parse` reports these inline, with a `DiagnosticRewrite` where one is
listed. `bob capture` and `--dry-run` refuse before any write. The messages follow the
report's wording.

| Code                                                      | Trigger                                                                                                                                               |
| --------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| `local_ref_no_previous`                                   | `&-` / `*-` / `~-` on item 1                                                                                                                          |
| `local_ref_not_a_task`                                    | `&-` after a non-task item (message names item N and its kind, and teaches `^id` + `&^id`)                                                            |
| `local_ref_ambiguous_previous`                            | `&-` after a multi-target fan-out item                                                                                                                |
| `local_ref_unknown`                                       | `&^foo` matches no draft task. If `<note>.md` on disk has `^foo`, the message adds "write `&<route>:foo`"; otherwise it suggests a close draft `^id`. |
| `local_ref_ambiguous`                                     | `&^foo` matches two or more draft tasks on different routes                                                                                           |
| `duplicate_capture_block_id`                              | Two draft tasks request `^foo` in the same destination note                                                                                           |
| `local_ref_self`                                          | A self-reference (`&^foo` on the item that declares `^foo`, or `&- *-` on one item)                                                                   |
| `local_dependency_cycle`                                  | A cycle across draft edges. The message prints the cycle: `"A" -> "B" -> "A"`.                                                                        |
| `invalid_dependency` with a rewrite                       | `&:foo` or `&^note:foo`. Rewrites to `&^foo` when `^foo` is in the draft; otherwise teaches `&note:foo`.                                              |
| `local_ref_unsupported` / `local_ref_forward_unsupported` | **Temporary** execution-time refusals. Removed by `backward-edges` and `forward-edges` respectively.                                                  |

## Execution model (`capture/plan.rs`, `capture/batch.rs`)

1. **Lexical pre-pass** (no disk I/O). Build the `DraftTargetTable` over the expanded
   items and resolve every reference to a target item. Run every refusal above,
   including a DFS cycle check over all draft edges, normalized to (dependent,
   prerequisite) pairs. Then compute:
   - `locally_referenced` — the items any draft edge targets;
   - `explicit_ids_by_dest` — explicit IDs, reserved on `DependencyContext` before any
     ID is minted, so an earlier minted ID can never take a later item's authored `^id`;
   - `forward_blocked` — as defined in refinement 1.
2. **Pass 1** stages items in draft order.
   - Every `locally_referenced` item mints one deterministic `^id` at birth through
     `mint_staged_block_id`, even when `dependencies.blocks_lines` is off.
   - The planner records each item's staged identity,
     `occurrence → (canonical relative path, block_id)`, and keeps it correct through
     `remap_created_task` and inbox routing. If an identity cannot be proven, capture
     refuses.
   - Backward edges (both endpoints already staged) are rewritten to a pre-resolved
     target that skips basename catalog lookup. They then go through the unchanged
     `plan_new_task_dependencies` / `plan_blocked_task_writes` / `plan_relation_writes`.
   - A `forward_blocked` item that carries a Pomodoro `:id` gets no Task Link in Pass 1.
     Its link intent is recorded instead.
3. **Pass 2** runs only when forward edges exist. It writes them against the staged
   notes, then settles any deferred link intent through the §13.5 link guard
   (`not_linked`, plus open Ready prerequisites rising to `[*]`).
4. **Settled previews.** Every created task whose staged line changed after its birth
   has its `task_line`, `task_blocks`, and human preview re-derived from its final line.
   Then the existing commit runs: preimage-checked, all or nothing.
5. **Freshness.** A newborn task is never `stamp_fresh`-ed by `*`, by forward `&`, or by
   a same-batch dependency drop. A `%f` / `%f0` written on the task's own line still
   applies (`decisions:fresh-confirms-at-birth`).

### Latency (`decisions:capture-keystrokes-have-latency-budgets`)

Each phase that touches a lane runs `scripts/dev/bench_capture` before and after its
change and puts the table in its commit body. A miss of a frozen budget, or a regression
over 20%, blocks landing.

| Lane                | Budget               | Expected delta        | Guard                                                                                                        |
| ------------------- | -------------------- | --------------------- | ------------------------------------------------------------------------------------------------------------ |
| `capture-parse`     | ≤ 25 ms post-commit  | < 0.1 ms              | In-memory table and linear DFS; no file I/O                                                                  |
| `capture-rewrite`   | ~17 ms               | 0                     | `.` / `;` / `=` aliases unchanged                                                                            |
| `capture-complete`  | ≤ 100 ms picker open | < 0.5 ms              | Reuses `discovered.used_block_ids`; `&^` skips vault discovery                                               |
| `capture --dry-run` | ≤ 150 ms settled     | Net speedup on chains | One vault graph pass per capture (`born-together`); none for chains of newborn tasks only (`backward-edges`) |

## Wire contract (additive; `schema_version` stays 1)

- **`capture-parse -f json`.** Entries in `dependencies[]`, `blocked_tasks[]`, and
  `relations[]` keep `note` / `block_id` optional and add optional fields:
  - `draft_ref` — `{"kind":"previous"}` or `{"kind":"anchor","block_id":…}`;
  - `resolved_item`, `resolved_text`, and `resolved_span`.

  A new span kind, `SpanKind::DraftRef` (`"draft_ref"`), covers the `-` / `^<id>` tail.
  The sigil keeps its existing span kind, so older Mac apps still highlight it.

- **`capture-complete -f json --draft-candidates`.** Prepends `In this capture` rows
  with these fields:
  - `"group": "in_draft"` and `"task_ref": "draft:<item>"`;
  - `"requires_block_id": false`;
  - `"in_draft": {"item": N, "relation": "previous"|"above"|"below"}`;
  - optional `"draft_edits": [{start,end,replacement}…]` plus `"final_cursor"`, and an
    action summary.

  Without the flag, a bare sigil returns no draft rows. An explicit `&^` / `*^` / `~^`
  query returns only single-edit rows (`&-` and named `&^id`).

- **`capture [--dry-run] -f json`.** `PrerequisiteJson` / `RelationUpdateJson` gain
  optional `in_draft: true` and `draft_item`. `captures[k].task_line` / `task_blocks`
  report the settled state.

## Rules for every phase

- **Docs.** Read `sase memory read docs.md` before changing `docs/`, `mkdocs.yml`, or
  CLI help. Read `sase memory read cli_rules.md` before adding an option. Pass
  `just check` (fmt, lint, test) and `just docs-check`.
- **Releases.** Never edit the `Cargo.toml` version or `CHANGELOG.md`. Mark a CLI/JSON
  or grammar break with `!` (`decisions:bob-cli-releases-ride-a-daily-train`).
- **Lane costs.** State the lane cost and the bench before/after (see Latency).
- **Vault.** Tests use scratch vaults only. Never touch `~/bob`.

## Phases

### list-directives — Fail closed on list-bullet directive errors (small)

First read the bead: `sase bead read bob-cli-11u -r "..."`. If it is already closed, end
with `NO_COMMIT_REASON`. Otherwise fix it, following the `sase_beads` memory for the
bead lifecycle.

The bug is in `parse_capture_item_with_sase` (`capture_language/item.rs` ~876):
`resolve_item_scoped` errors are discarded with `.ok()`. They must reach the
`masked_item.list.is_some()` branch, so that unknown, unfinished (bare `%`), and
repeated (`%n %n`) directives on `@route` list bullets refuse:

- with the same codes as blank-line items;
- in `capture-parse` and in `bob capture` (both `-n` and real runs).

Add regression tests that reproduce the bead's case in a scratch vault, and keep valid
list-bullet directives working (`%n`, `%t`, `%c` slots). This phase changes no lane
cost.

### born-together — Born-together correctness and graph caching (medium)

1. **Freshness guard.** At `capture/dependencies.rs:3073` and
   `capture/dependency_drop.rs:206`, skip `stamp_fresh` when
   `planner.task_was_created(&abs, block_id)` is true. Tests:
   - `- Ship ^ship` then `- Build *bob:ship` under `@bob`: `Ship` stays unstamped `NEW`.
   - A same-batch dependency drop on a newborn task stays unstamped.
   - `%f` / `%f0` authored on the newborn's own line still stamps.
2. **Settled previews.** After the batch is planned and before commit, re-derive
   `captures[k].task_line`, `task_blocks`, and the human preview for every created task
   whose staged line changed after its birth. That covers `[ ]→[*]` promotion, `[?]`,
   `🧱 BLOCKS:` mirrors, and later drops. Test: `- Design ^d` / `- Impl :i &bob:d` →
   card 1 reports `[*]` plus its BLOCKS line, in both JSON and human output. Cost: one
   scan of each affected staged note; no vault reads.
3. **One vault pass per capture.** `DependencyGraph::build` builds its scans of unstaged
   notes once per `DependencyContext`, lazily, preferring `SharedNoteBytes` prefiltering
   where it applies. Each later call rescans only the notes in
   `planner.staged_snapshot()`, and the resulting graph is identical to today's. Guards:
   - add an N-vs-4N scaling test beside `dependency_graph_counted`: a K-item `&` batch
     makes one vault pass, not K;
   - keep the existing preview-context load counters green.

   Bench the `&` / `*` / `~` dry-run lanes before and after.

### draft-grammar — Draft-local tokens, blank-line ^id, and draft diagnostics (medium)

- **Lexer.** Lex the tokens in the Grammar table:
  - `&` and `*` forms in `capture_language/dependencies.rs`;
  - `~` and `~~` forms in `capture_language/relations.rs`.

  Carry `DraftRef::{Previous, Anchor(String)}` on the dependency, blocked-task, and
  relation markers. Every guard and escape in "What does not change" needs a unit test.

- **Blank-line `^id`.** Trailing `^<id>` on standalone `CaptureKind::Task` items, per
  `blank_line_ids`. The planner already honors explicit block IDs, so execution needs no
  planner change. Add a test that `Sketch ^sketch` under `@@bob` writes `… ^sketch` as
  the block ID, not as prose.
- **`DraftTargetTable`.** Put it in a new `capture_language/draft_refs.rs`. Build it
  from both ordinary drafts and `%t` expansions, recording for each item:
  - its occurrence index;
  - its effective destination route;
  - its explicit ID;
  - whether it can be a target.

  It resolves references and produces every Refusals code, including the DFS cycle
  check. `capture-parse` (through `editor_parse.rs`) and `bob capture` share it.

- **Temporary refusal.** Until `backward-edges` lands, `bob capture` and `--dry-run`
  refuse every valid draft ref with `local_ref_unsupported`.
- **Teaching rewrites.** `&:id` and `&^note:id` get `DiagnosticRewrite`s.
- **Parse JSON.** Add `draft_ref`, `resolved_item`, `resolved_text`, `resolved_span`,
  and `SpanKind::DraftRef`.
- **Grammar.** Bump `GRAMMAR_REVISION` to 53. Commit as `feat(capture)!` (the blank-line
  `^id` change).
- **Docs.** Update the `docs/reference/capture-syntax.md` grammar entries, the
  capture-parse section of `docs/reference/json-capture.md`, and the blank-line `^id`
  text in `docs/capture.md`. Mark execution as arriving with the planner phases.
- **Tests.**
  - One test per refusal code.
  - Equivalence between a `%t` template expansion and `-E` (`{0} @bob^{1} {2} %t`).
  - Cross-route anchors and same-route duplicates.
  - `&-` after an `@area^slug@` item resolves to `^prj`.
- **Lane.** Bench `capture-parse`.

### backward-edges — Execute backward draft edges (medium)

- **Pre-pass and Pass 1.** Implement the pre-pass and Pass 1 from the Execution model:
  - plumb the table into `plan_capture_batch_inner`;
  - reserve `explicit_ids_by_dest` early;
  - extend `needs_new_task_id` (`plan.rs:4905`) with `locally_referenced`;
  - record the occurrence → identity map on `CaptureBatchPlanner` (`batch.rs` ~471–498);
  - rewrite backward edges for all enabled sigils to pre-resolved targets.
- **Refusals.** Lift `local_ref_unsupported`. Forward refs now refuse with
  `local_ref_forward_unsupported`.
- **Links.** Leave Pomodoro `:id` link deferral to `forward-edges`. A backward `*` onto
  an earlier `:id` item keeps today's link-consumption behavior here.
- **Fast path.** Edges whose two endpoints are both newborn draft tasks never trigger a
  vault `DependencyGraph` build. They cannot cycle through disk, and the lexical DFS
  already covered them. Batches that need the graph anyway (vault locators, link guards,
  existing-task endpoints) use the `born-together` cache. Counter test: a 5-item `&-`
  dry-run makes zero vault graph passes.
- **Output.** Add capture JSON `in_draft` / `draft_item`. Human preview rows read
  `⛓ depends on · <Title> · this capture`, and each minted `^id` is shown beside its
  item's destination.
- **Oracle (backward subset).** Every accepted backward draft-local spelling, using the
  same explicit IDs, commits byte-identical files to its explicit-locator control. Every
  refused draft leaves every file byte-identical.
- **Lane.** Bench `capture --dry-run` on chains and mixed batches.

### draft-complete — Draft-aware capture-complete (medium)

- **Option.** Add `--draft-candidates` to `bob capture-complete`, with help text and
  examples.
- **Rows.** In `task_dependency`, `blocked_task`, `relation_to`, and `relation_from`
  contexts, when the draft has at least one other task item, prepend the
  `In this capture` group:
  - the previous task first (preselected on an empty filter, `relation: previous`);
  - then earlier items, nearest first (`above`);
  - then later items (`below`).
- **What a row inserts.**
  - A named target inserts `<sigil>^<id>`.
  - An unnamed previous task inserts `<sigil>-`.
  - An unnamed non-adjacent task follows `unnamed_pick`. The default splice returns
    `draft_edits`: append ` ^<slug>` to the target's task line, then insert
    `<sigil>^<slug>` at the cursor, plus `final_cursor` and a summary
    (`Inserts &^<slug> and names item 1 ^<slug>`).
- **Splice safety.** The slug comes from `capture_block_ids::suggest_ids_with_used`,
  avoiding `discovered.used_block_ids`, the draft's explicit IDs, and any dangling
  `&^name` tokens. A row is offered only after a reparse of the edited draft (in memory)
  proves that both the token's owner and its target keep their identity. No multi-edit
  rows are offered on an unexpanded `%t` draft.
- **Filters.** `&^` (or a leading `^` in the filter) narrows to draft rows and skips
  vault discovery.
- **Disabled rows.** Self, already added / blocked / linked, and would-create-a-cycle
  rows (found with the table's DFS) are disabled with bob's reason.
- **Without the flag.** Behavior is as in the Wire contract, and
  `capture_complete/shell.rs` gets the single-edit rows.
- **Docs and lane.** Update the completion section of `docs/reference/json-capture.md`
  and the completion text in `docs/capture.md`. Bench the `&` / `*` / `~` picker open.

> [!decision] unnamed_pick = confirm Multi-edit rows carry `"confirm": true`. The Mac
> shows both edits on a confirm card, and Return applies them as one undo. Shell
> completion never offers these rows.

> [!decision] unnamed_pick = named_only No `draft_edits` are emitted. An unnamed
> non-adjacent row is disabled with "name it with ^id first", and the Mac phase skips
> the multi-edit splice entirely.

### forward-edges — Forward draft edges, link deferral, and user docs (medium)

- **Pass 2 and links.** Implement Pass 2 and the `forward_blocked` Pomodoro link
  deferral (refinement 1). Deferred links settle through the §13.5 guard, as
  `link_guard.rs` does today. Lift `local_ref_forward_unsupported`.
- **Tests.**
  - `- Ship &^impl` above `- Implement ^impl`.
  - A `:id` item that becomes forward-blocked ends with no Task Link and no emptied
    Pomodoro entry. JSON reports `link_guard.not_linked`, and the prerequisite is
    promoted.
  - A forward `*^id` onto a later `:id` item.
- **Full oracle.** For every directed-edge subset of 3 ordered, unlinked tasks with
  explicit IDs (64 subsets), the control is the all-backward spelling with explicit
  locators.
  - All 25 acyclic graphs: every draft-local spelling commits byte-identical files to
    the control. That covers `&` vs `*`, forward vs backward, and `-` vs `^id`.
  - All 39 cyclic graphs: refuse with `local_dependency_cycle` and leave every file
    untouched.
- **User docs.**
  - `docs/capture.md`: a new "Dependencies within one capture" section with the token
    table, examples, refusals, and settled previews.
  - `docs/task-dependencies.md`: capture authoring, plus a §13.5 note.
  - `docs/guides/add-prerequisites.md`.
  - The capture output fields in `docs/reference/json-capture.md`.
- **Lane.** Bench `capture --dry-run`.

### mac-picker — Mac In this capture picker, single-undo splice, spans, previews (medium)

Open `bob-mac-capture` with `/sase_repo` and read its `AGENTS.md` first.

- **Gate.** Add `CaptureGrammarGate.draftRefRevision = 53` and `supportsDraftRefs`. Pass
  `--draft-candidates` only when bob supports it. If bob rejects it anyway, retry
  without it, as `BobProcessClient.swift` does for `--open-first`. Decode every new
  field with `decodeIfPresent`.
- **Picker** (`DependencyPickerPresentation.swift`):
  - an `In this capture` group above `This note`, keyed `draft:<item>`;
  - `↑ above` / `↓ below` badges with `N · <route>` detail;
  - the previous row preselected on an empty filter;
  - a leading `^` in the filter narrows to draft rows;
  - disabled rows show bob's reason;
  - the action footer shows bob's summary before Return.

  So `. ↵` types `&-`.

- **Splice.** Apply `draft_edits` after checking the draft generation and UTF-8
  boundaries. Apply edits in descending offset order, as one `CaptureNativeRewriteEdit`
  through the `applyBlockIDSpliceNatively` bridge, so one ⌘Z reverts both lines.
- **Editor** (`CaptureEditorPalette`). Paint a capsule wash behind complete `draft_ref`
  spans: alpha 0.13, or 0.24 with Increase Contrast, on the sigil's hue. While the caret
  rests on a `^id` or `&^id`, underline the matching `resolved_span`.
- **Preview.** Show a `this capture` pill on relationship rows that have
  `in_draft: true`.
- **Docs.** Update `docs/relationship-pickers.md`, plus `docs/keyboard.md` /
  `docs/pickers.md` where they describe the picker.
- **Verify.**
  - CaptureCore unit tests on fixture JSON, for both an older bob (no new fields) and a
    grammar-53 bob.
  - `Scripts/macos-ci-check`.
  - After every push, watch the macOS CI run on the exact SHA until it is green, with
    `/sase_monitor`.
- **Lane.** Local filter ≤ 16 ms, and no extra process per keystroke.

### project-bullets — Project-note bullet dependency parity (large, plan-first)

Plan this phase as a tale (or a child epic if it proves bigger). Scope:

- `@area^slug@` project-note `## Tasks` bullets (`capture_language/project_tasks.rs`,
  `capture/project_note.rs`) accept `&`, `*`, `~`, and `~~`. That covers both vault
  locators and draft-local `&-` / `&^id`.
- The bullets join the `DraftTargetTable` and the `In this capture` rows.
- `^prj` self-dependency and resident-dependency guards stay intact
  (`decisions:projects-block-from-prj-line`,
  `decisions:subprojects-inherit-project-blocking`).

The Mac is a thin client, so it should need no change. If new row shapes do need Mac
work, record it as a `PROPOSED FOLLOW-UP:` note.

> [!decision] decision_record When this is on, the `forward-edges` phase also authors
> `decisions:same-capture-dependencies` through `/sase_memory_write`, citing the report
> and the governing decisions below, then runs `sase memory init`. When it is off and no
> human reviewed the plan, the phase records a `PROPOSED FOLLOW-UP:` note instead.

## Governing decisions

- `decisions:task-deps-are-depends-on-links`
- `decisions:capture-star-blocks-existing-tasks`
- `decisions:capture-link-drops-blocking-deps`
- `decisions:fresh-confirms-at-birth`
- `decisions:capture-sigils-say-where-what-how`
- `decisions:capture-task-directives-are-line-owned`
- `decisions:capture-bullets-mirror-the-task-block`
- `decisions:projects-block-from-prj-line`
- `decisions:unblocked-tasks-are-offered`
- `decisions:relation-equals-alias-and-flips`
- `decisions:relation-card-tab-accepts-ctrl-d-hides`
- `decisions:mac-capture-is-a-thin-client`
- `decisions:capture-keystrokes-have-latency-budgets`
- `decisions:bob-cli-releases-ride-a-daily-train`

## Out of scope

- `bob.md#^successor-deps` (adding dependencies from successor offers).
- `bob.md#^numbered-capture-refs` / `^ranked-task-links`. This epic leaves digits after
  sigils untouched on purpose (`&1` is rejected).
- Positional indices and implicit `1. / 2. / 3.` chaining, which the report rejects.
