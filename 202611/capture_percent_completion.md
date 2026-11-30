---
tier: tale
title: Complete two-stage capture percent completion
goal:
  Finish bob-cli-s3.4 with grouped directive menus, live value descriptions, and
  matching shell completion.
size: medium
proposed_by: bbugyi200.apollo.bob-cli-s3.4
proposed_with: codex/gpt-6-astra
bead: bob-cli-s3.4
create_time: 2026-11-29 20:49:01
status: wip
---

- **PARENT:**
  [202611/capture_percent_task_directives.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/capture_percent_task_directives.md)
- **BEAD:**
  [bob-cli-s3.4](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-s3/bob-cli-s3.4.md)

# Complete two-stage capture `%` completion

Implement the `complete` phase of `plan:202611/capture_percent_task_directives.md` and
finish assigned bead `bob-cli-s3.4`. A bare `%` should explain the available Item and
Task directives. Choosing a task directive should open its value picker, with
descriptions calculated from the current draft, configuration, destination, and clock.
Shell completion must expose the same enabled choices.

## Scope and evidence

The working baseline is `4904aca6`. The prerequisites have landed:

- `4757d508` centralizes the directive registry.
- `98d476cc` implements `%s`, `%p`, and `%z` and retires the old spellings.
- `4904aca6` implements `%f` and `%f0` and adds the shared freshness policy.

The phase has no earlier implementation/remainder notes. Inspection confirms the
completion work remains: `capture_complete/directives.rs` still skips every registry
entry except `%c`, `%n`, `%t`, and `%l`; its tests assert those old menus. `%z` already
routes to the snooze context and has event, relative, and used-today suggestions. Reuse
that work. One coding agent can complete this bounded change: it is a shared completion
builder, its JSON/human/shell adapters, and tests, with small extractions from existing
policy code as needed.

Implement only bob-cli. The parent epic's `docs` and `mac` phases own documentation,
memory, and Swift presentation. Do not change grammar revision 36, JSON schema version
1, capture write semantics, release versions, or the changelog. No memory edit is part
of this tale. The epic's final decisions remain `upkeep_birth_stamps=count`,
`memory_glossary=yes`, and `memory_decision_records=yes`; this phase neither revisits
nor performs their memory work.

Governing decisions:

- `decisions:capture-sigils-say-where-what-how`: one `%` grammar and registry; the
  approved parent epic extends its original directive inventory.
- `decisions:mac-capture-is-a-thin-client`: Bob owns choices, descriptions, eligibility,
  replacement bytes, and continuations; the client renders them.
- `decisions:ready-is-freshness-gated` and `decisions:review-walk-is-tiered`: describe
  existing freshness intervals and due dates, including a disabled Next walk, without
  changing the evaluator.
- `decisions:bob-cli-releases-ride-a-daily-train`: this is additive completion work; use
  an appropriate non-breaking commit and leave versioning to the train.

## Shared menu and eligibility

Start in `src/native/capture_complete/directives.rs`, extracting focused helper modules
if needed. Keep the recognition of spellings in
`src/native/capture_language/directive.rs`. Use its occurrences, scopes, semantic kinds,
and shared errors rather than a second token parser. The registry remains the owner of
fixed names and summaries; configuration supplies dynamic labels.

Resolve the physical line containing the completion field, the owning item, and its
effective destination once per request. Use the existing record, notebook, URL, and
global-destination parse policies, following the route-aware probe in
`capture_complete/task_types.rs`; the existing directive probe omits record policy and
is insufficient for deciding whether a route writes a task. Preserve list-bullet
ownership and template-row routing. Markers on another physical line must not disable
the current line's choices or alter its composition copy.

Use a read-only candidate probe that substitutes only the field's token range. Retain
the surrounding draft and parser offsets. For classification of a bare `%`, mask that
unfinished token without removing meaningful surrounding syntax. For each choice,
consult the shared parser and execution eligibility functions. Freshness gates live in
`freshness/fresh_policy.rs` (`reject_shape`, `reject_scope`, and
`reject_ready_promotion`); capture currently calls them from `capture/plan.rs`. Reuse
them and the registry refusal functions. Extract a small shared read-only eligibility
seam where a required check is private to a writer; do not reproduce its policy in
completion. For snooze, reuse existing shape/conflict and target-state checks as well as
the time resolver.

Refusals associated with the candidate must match execution's message bytes. Do not
disable a valid candidate because of an unrelated unfinished item later in the draft. Do
not invoke a capture command, run the full transaction planner, read the clipboard,
generate IDs, write files, or roll priority dates to build a menu. Resolve only the
routes, configuration, and task facts the menu needs.

On task-creating and task-selecting lines, show all four Task families; rejected
families remain visible and disabled. On non-task items (references, records, notebooks,
notes, and Pomodoro/session operations), omit Task rows from bare `%`. An explicitly
typed task family there must still produce its explanatory disabled row(s). A second
occurrence of a family on the same line is disabled with `already on this line`; editing
the occurrence under the cursor is allowed. Keep this menu-only duplicate explanation
distinct from execution's existing duplicate error. Every disabled row has an empty
replacement and no continuation.

## Additive contract and stage dispatch

In `capture_complete/model.rs`, make `DirectiveCandidate.name` and `.summary` owned
`String`s. Add optional serialized fields:

- `group`: `item` or `task`;
- `kind`: `directive`, `fresh`, `schedule`, `snooze`, or `priority`;
- `continuation`: the existing `CandidateContinuation` structure.

Populate the group and kind on the appropriate rows, and update human rendering for
owned strings and disabled descriptions. Keep all existing response keys.
`capture-complete.schema_version` stays 1.

Bare `%` is Stage 1. Return Item rows in existing order `%c`, `%n`, `%t`, followed by
URL-only `%l` when applicable, then Task rows `%f`, `%s`, `%z`, `%p` in that order.
Preserve current clipboard/template restrictions, Pomodoro-note detail, listening
configuration checks, and `%n` notebook-creation behavior.

Accepting an enabled Task row inserts the bare token without a trailing space. Set its
continuation cursor to `replacement.start + replacement.len()` in the post-splice draft,
with `next_missing_field: false`. `%f`, `%s`, and `%p` are valid defaults; their
re-request opens Stage 2. `%z` opens the existing snooze context. Put the caret
immediately after the token even at the leading edge. Stage 2 rows settle the chosen
value and have no continuation, avoiding a loop.

Keep `%f…`, `%s…`, and `%p…` in the directive context. Dispatch these families before
the old generic letter-prefix filter. Keep `%z…` in the snooze context, ahead of generic
directive handling in `capture_language/completion.rs`. Preserve escaped, protected,
mid-line prose, and lowercase-only recognition. Do not manufacture an enabled value from
a malformed token such as `%f1`, `%s01`, or `%p0`; use the shared teaching error where
appropriate.

Set `initial_selection: "none"` for every directive menu, including filtered Stage 2
rows, and every task-directive snooze picker. Return continues to submit the typed
draft; Tab accepts a choice. Preserve whole-token replacement ranges when the caret is
inside a token and all UTF-8 byte-offset guarantees.

## Live Stage 2 rows

Read one local clock snapshot per request through the existing Bob environment and
timezone helpers. Use checked calendar arithmetic and deterministic date formatting.
Reuse the capture date calculation and freshness interval helpers, extracting their pure
portions where necessary. Do not hardcode today's date or configured priority levels.

### Fresh

For `%f`, return `%f` (Fresh Next) and `%f0` (Fresh Ready). `%f0` narrows to its
matching choice. Next says when it returns to NEXT using `freshness.next_interval`
(default 1), with weekday and date; when false, say `Next isn't walked`. Ready describes
P0, the quiet interval, and its ROTTEN due date. Resolve the routed note's
`task_refresh` through the existing parser and the evaluator's interval precedence,
falling back to `freshness.interval` and its default 7. Preserve any supported
task-level interval precedence rather than inventing a second freshness evaluator. Honor
invalid-note-value fallback; do not silently present a fabricated cadence after a
genuine config load error.

Stage 1 Fresh summarizes reviewed-now behavior and the effective Next cadence. Each
Stage 2 row uses its own eligibility: a new-task link may allow `%f` while refusing
`%f0`. Blocked destinations must not be promised an unconditional NEXT/ROTTEN return if
the existing policy says a prerequisite controls visibility.

### Schedule

For `%s`, list tomorrow as `%s`, then `%s2` through `%s7`, `%s14`, and `%s30`, with
weekday and exact date. For a valid typed day count, prepend its exact spelling and
evaluated date as an echo row, deduplicating that choice from the remaining matching
presets. `%s1` is valid and retains the typed spelling; `%s0` appears only when typed
and describes today's scheduling semantics. Filter remaining presets by the value query.
Overflow and malformed counts use shared refusal copy rather than panicking or
truncating.

When `%p` is already on this physical line, explain that the explicit date wins and no
roll occurs. Stage 1 Schedule describes its default tomorrow date.

### Priority

Load `config::load_priority_property` once. Enumerate the actual configured levels using
their existing getters: `%p1` through the configured level count, each with its label,
value, min/max day window, exact calendar window, and Schedule Log explanation. Show no
sampled or seeded random date. `%p` opens all levels; numeric queries filter them. A
missing or invalid priority config produces one disabled explanatory row, without
suppressing other families. An invalid/out-of-range typed level retains the execution
teaching error.

When `%s` is already on the same physical line, explain that the priority is set while
that exact schedule token keeps its date, with no roll or Schedule Log. Stage 1 Priority
describes the first configured level and its window, or the same configuration refusal.

### Snooze

Extend `capture_complete/snooze.rs` rather than replacing its working generator. Keep
`context: snooze` and existing candidate `replacement` and `label` fields for older
clients. Add optional disabled metadata needed for explanatory rows; keep internal
filter aliases private. Preserve meeting-end, relative-offset, and used-today ordering
and minute deduplication, including merged aliases on an event-labelled row. These
remain ordered source groups, not Item/Task group values on the legacy snooze shape.

Validate a complete typed value with `snooze::when::parse_snooze_when` and the same
clock used for presets. Prepend its resolved time and time-until-wake description,
deduplicating the resolved minute; keep full `%zHHMM` replacements. A partial query
retains matching suggestions. A rejected value adds a disabled explanatory row, with the
exact capture refusal and `%s1` guidance for a past/next-day time. Preserve same-day,
midnight, and DST rules. Apply candidate eligibility to typed and preset rows alike.

The current shared `WhenRefusal::message()` still contains retired `s:` copy; that
preexisting migration gap is recorded in a `PROPOSED FOLLOW-UP:` note on `bob-cli-s3.4`
for the land agent to coordinate with the JavaScript twin. Reuse the execution refusal,
including capture's current `%s1` suffix, rather than creating a competing
completion-only error. Consume the coordinated correction if it has landed before
implementation.

## Shell and integration

Update `capture_complete/engine.rs`, `render.rs`, and `shell.rs` together. JSON, human
output, and shell rows use the same computed candidates and refusal decisions. Export
all four pickers through the existing shell `directives` group. Omit disabled and
empty-replacement rows. Set `nospace` on Stage 1 continuation rows so the next Tab can
open Stage 2; preserve full-token snooze replacement and its existing no-space behavior.
Settled non-snooze Stage 2 values need no continuation. Preserve the shell adapter's
prefix, word-boundary, and suffix guards. `%p2` must remain a literal unquoted
completion value.

Do not change Swift or the completion protocol to accomplish this. Record the final
optional fields and representative responses in the phase completion note so the
dependent Mac and docs phases can consume the contract.

## Verification and completion

Use isolated vault/config fixtures and a fixed `BOB_NOW` and timezone. Configured tests
should call the engine directly: the existing `tests::result` helper intentionally
overrides `BOB_CONFIG_FILE` to a missing path.

Add focused coverage in `capture_complete/tests/directives.rs` and `tests/snooze.rs`
(split family tests into small modules if useful), the shared language completion tests,
and `tests/cli/completion/capture_text.rs`. Add CLI JSON coverage under
`tests/cli/capture/` for the serialized contract. Prove:

1. Stage 1 ordering/group/kind fields for a new task and an existing-task selector; bare
   non-task menus omit Task rows, while explicit families show the shared refusal.
   Include routed records/notebooks, URL, session, child note/requirement, and
   list/task-line cases.
2. Both Fresh choices, independent eligibility, default/custom/false Next cadence,
   destination Ready interval, malformed interval fallback, and freshness conflict copy.
   Same-line duplicates disable; other lines do not.
3. Schedule presets, `%s10` echo, `%s0`, date rollover/overflow, configured priority
   labels/windows, bad config, and both directions of `%s`/`%p` composition. A changed
   random seed does not alter menu dates.
4. `%z` handoff, `%z3p` and relative typed values, past/midnight/DST refusal, existing
   event ordering and alias deduplication, and hidden disabled shell rows. Compare
   representative disabled messages byte-for-byte to the shared policy and
   execution/dry-run errors, rather than merely matching substrings.
5. Splice a Stage 1 candidate into a multibyte draft, re-request at its continuation
   cursor, and verify Stage 2 and full-token ranges. Cover a leading marker with
   following prose and a cursor inside a token. All directive pickers remain unselected
   and Stage 2 acceptance cannot loop.
6. Schema 1 and existing snooze keys survive; optional metadata is additive. Shell Stage
   1 has `nospace`, disabled choices are absent, `%p2` completes literally through the
   zsh protocol, and quoted text preserves prefix offsets.
7. Completion has no mutation/clipboard side effects; use existing fixture facilities to
   compare vault bytes and a failing clipboard command.

Run focused completion tests during development, then `cargo fmt --all` and the required
`just check` (format, clippy, complete workspace tests). This tale does not require docs
changes; if implementation must touch CLI help or docs, read the docs memory first and
run `just docs-gen`/`just docs-check` as required. Use `/sase_monitor` for long
verification rather than ending with a live command. If a failure reproduces identically
on the clean base, record the evidence and any existing tracker as `PROPOSED FOLLOW-UP:`
on this phase, and follow the user's instruction to finish the phase rather than leaving
it open for that unrelated failure. Do not create task beads.

Before closing, re-run `sase bead epic-symbols bob-cli-s3.4` (planning found none),
resolving each remaining symbol or re-keying it to a still-open bead. Once the scope is
complete and verified, close only `bob-cli-s3.4` with
`sase bead close bob-cli-s3.4 --note "<implemented contract and checks>"`. Never reopen
this assigned phase, manually change its status, or close the parent epic. Finish the
implementation turn through `/sase_final`.
