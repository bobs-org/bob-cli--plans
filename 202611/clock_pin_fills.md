---
tier: epic
title: Clock-pinned Gap Time fills
goal: Complete bob-cli-s8.3 with stable whole-gap clock pins, existing-task off-clock
  recordings, matching completion, and executable day-span fill tokens.
phases:
- id: clock-pin-placement
  title: Execute clock-pinned past recordings without consuming placeholders
  size: medium
  depends_on: []
  description: 'clock-pin-placement: add exact-minute clock-pin parsing, shared uncovered-stretch
    resolution, whole-stretch placement, teaching refusals, and fresh-row recording,
    with parser/editor and transaction regressions. Preserve every legacy x= path.'
- id: linked-past-recording
  title: Link existing tasks into past recordings and stamp their clock
  size: medium
  depends_on:
  - clock-pin-placement
  description: 'linked-past-recording: add an all-link parent-line tail to x= items,
    resolve and attach those tasks to the selected recording in the existing transaction,
    reuse close outcomes and counted-link clock stamping, and expose the clock in
    preview and result.'
- id: fill-completion
  title: Complete clock pins and existing-task fill lineups
  size: medium
  depends_on:
  - linked-past-recording
  description: 'fill-completion: add whole-gap picker rows from the shared resolver
    and existing task-link completion within x= link tails, including incomplete clock
    prefixes, suffix-only rewrites, caret ranges, and compatibility tests.'
- id: fill-token-contract
  title: Publish executable day-span fills and finish the capture contract
  size: medium
  depends_on:
  - fill-completion
  description: 'fill-token-contract: add day_span fill and open_hint fields, prove
    every emitted fill through vector-driven capture dry runs and representative writes,
    finish the docs, and supply full verification evidence to the child epic land
    agent.'
proposed_by: bbugyi200.apollo.bob-cli-s8.3
proposed_with: codex/gpt-6-astra
parent_bead: bob-cli-s8.3
create_time: 2026-11-30 06:42:02
status: done
bead_id: bob-cli-s8.3.1
---

- **PROMPT:** [prompts/202611/clock_pin_fills.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202611/clock_pin_fills.md)
- **PARENT:** [202611/gap_time.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/gap_time.md)
- **BEAD:** [bob-cli-s8.3.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-s8/bob-cli-s8.3.1.md)

# Clock-pinned Gap Time fills

## Scope and completion ownership

This is a child implementation epic for **bob-cli-s8.3**, the `clock-pin-fills` phase of
`plan:202611/gap_time.md` (parent **bob-cli-s8**). Attach the approved child epic
beneath bob-cli-s8.3. The four phases form one serial chain because they share capture
grammar, transaction, and completion code. Each phase is bounded work for one coding
agent; no phase replans the whole Gap Time feature.

The child epic's land agent verifies all four phases and closes bob-cli-s8.3 after their
completion, as requested by this phase's launch instructions. Child phase workers close
only their own assigned beads. Nobody working this child epic closes bob-cli-s8 or any
other ancestor. Before closing each assigned bead, run `sase bead epic-symbols <id>` and
resolve or re-key every outstanding entry to an appropriate still-open owner. At this
planning snapshot, `sase bead epic-symbols bob-cli-s8.3` reported no entries.

Discovered out-of-scope work becomes a `PROPOSED FOLLOW-UP:` note on the worker's
assigned bead, never a manually created task bead. Identical clean-base check failures
are recorded with evidence and do not prevent completion under the launch instructions.
Do not hand-set bead status.

## What has landed and what remains

The assigned bead is in progress and has no previous implementation notes. The checkout
includes `56e7e161` (pure day-span engine, vectors, and contract), `308a71e9` (its lint
fix), and `e9126cf4` (`%o` for new tasks). Do not recreate these changes. Recheck the
current tree and phase notes before implementation.

Current extension points:

- `src/native/day_span/{adapter,compute,catalog,schema}.rs` own normalized rows, union
  geometry, legacy numbering, and the shared JSON serializer.
  `tests/fixtures/day_span/vectors.json` and `day_span/vector_tests.rs` supply
  hand-derived expectations. `GapInfo.rank` identifies gaps of at least five minutes;
  `GapInfo.segment` is only the optional legacy catalog association.
- `capture_language/past.rs::lex_past_suffix` refuses every suffix with three or more
  digits. `model.rs::PastSegment` models only tail/index/head. Execution and editor
  parsing share this lexer, but construct past specs in `item.rs` and
  `editor_pomodoro.rs` separately.
- `capture/pomodoro_timeline.rs` uses the shared legacy catalog but still owns pins,
  layout, open-row walls, and the rounded legacy horizon.
  `pomodoro_past.rs::compute_pinned_preflight` requests 25 minutes for every untyped
  member. Its target resolver selects named or next placeholders.
- `capture/plan.rs` preflights an entire past stack against one staged snapshot, then
  records members. `record_one_member` closes an explicit row through
  `LedgerClosePolicy::Record` and files its block chronologically.
- `capture_complete/pomodoros.rs` currently emits only legacy segment rows.
  `capture_language/completion.rs::pomodoro_past_segment_field_at` requires a fully
  valid suffix, so unfinished three-digit clock prefixes need a separate editing-state
  path.
- A past item's parent-line tail is currently a Work Log. A tail consisting only of
  task-link tokens is refused by `close_log.rs`, which makes the new all-link tail
  additive without taking over existing valid log prose.
- `docs/gap-time.md` explicitly reserves fills for this phase; the serializer still
  omits `fill` and `display.open_hint`.

No runtime implementation changes precede proposal approval.

## Inherited decisions and constraints

The parent review is final: **offclock_fills = links**. Do not offer or implement the
task-free marker branch. An unlinked `x=lunch~1130` is Worked. Linking tasks whose
effective clock is off produces `[off:: Nm]` through the existing counted-links rule; a
mixed lineup is Worked. `%o` remains new-task-only.

Governing records:

- `decisions:capture-sigils-say-where-what-how`,
  `decisions:capture-reserves-clock-tags`, and `decisions:capture-percent-o-writes-off`:
  reuse existing route/link spellings; no new clock tag or directive semantics.
- `decisions:off-clock-pomodoros-count-apart`,
  `decisions:off-clock-follows-tag-then-note-default`, and
  `decisions:off-clock-note-defaults-filter-by-task-type`: resolve clocks at write time
  with normal tag, inherited-policy, and effective-type precedence.
- `decisions:capture-link-drops-blocking-deps`: share existing guarded prerequisite
  dropping for explicitly linked eligible tasks.
- `decisions:open-pomodoro-names-follow-task-links`,
  `decisions:consumption-keeps-notes-and-recorded-time`, and
  `decisions:task-log-entries-are-stamped-at-write`: reuse naming, close, history
  retention, and actual-write-time logging rules.
- `decisions:today-is-read-from-the-ledger`: compute spans at read time; never persist
  gap rows, counters, or fields.
- `decisions:mac-capture-is-a-thin-client`: syntax, ranges, replacements, and previews
  belong in bob-cli; reuse existing span and candidate kinds.
- `decisions:bob-cli-releases-ride-a-daily-train`: schema-1 additions only; no
  Cargo.toml version or CHANGELOG.md edits and no breaking-change marker.

This child epic edits **no memory notes**. The parent authorized specific memory changes
for its dedicated memory phase; these workers provide shipped behavior evidence for that
phase. Stats, agenda endpoints, periods, Obsidian, Mac ribbon, menu-bar integration, and
calendar settling remain sibling scopes.

## Observable contract

### Clock placement

`x=E~HHMM` and `x=E~HHMM+` accept exactly four ASCII digits, `0000` through `2359`, with
optional repair and close selections in their existing positions. The existing editor
`.` alias produces the same `~` spelling; do not invent a second CLI alias
implementation. Three digits, five or more, bad hours/minutes, duplicate suffixes, and
invalid trailing characters get useful teaching errors. One- and two-digit indices, `~`,
`~~`, names, literals, and their errors retain their existing meaning. Preserve raw
suffix bytes and the existing `pomodoro_past_segment` highlight kind; add optional clock
data to the lexical projection rather than overloading a legacy index.

Resolve a clock pin against the normalized uncovered stretches for today's ledger. One
shared pure helper in `day_span` must serve execution, completion, and fill-token
generation. It uses the engine's row eligibility and interval union, including
overdue/multiple running rows, canceled rows, overlaps, and overnight clamping. Keep the
legacy catalog and numbered-placement behavior unchanged. Do not derive clock stretches
solely from legacy numbered gaps: there can be a fillable gap immediately before a
running row without a `~n`.

- A start pin belongs to `[stretch.start, stretch.end)` and records forward from its
  clock minute. An end pin belongs to `(stretch.start, stretch.end]` and records
  backward to its clock minute. Thus an end pin exactly at the next session's start can
  fill the preceding gap without claiming that session.
- Untyped clock members consume the remaining stretch in the placement direction,
  including non-multiples of five minutes. Typed counts stay multiples of five and use
  existing overlap/repair rules: `!` may trim an allowed closed edge; erasing,
  splitting, or overlapping an open row refuses.
- Head stretches end at the first timed row; internal stretches end at the next occupied
  interval; the open tail ends at the current minute or an earlier running wall. No
  timed rows means no bounded default stretch; refuse with teaching copy rather than
  guessing that the whole day is a session.
- Clock fills use the **exact current minute** supplied to the day-span engine. Legacy
  `x=` and `~n` retain their existing `ceil5(now)` horizon. This resolves the parent's
  simultaneous requirements that emitted fills match the reported open gap and that new
  clock fills never record past now: a 09:00–09:13 open gap produces 13 minutes, not the
  legacy 15. Reject pins at or beyond this clock horizon; a valid start pin's resulting
  interval may end at the horizon.
- A pin inside occupied time refuses even with `!`. Name the blocking session and offer
  the nearest executable gap token(s), only when they exist. An old copied token stays
  anchored to its clock; after intervening edits it either resolves the remaining
  stretch there or refuses, never retargets by index.
- Preserve the one-suffix-per-stack rule: start suffix on the first member, end suffix
  on the last. Layout all members against the pre-stack snapshot, in typed order.
  Untyped members take the remaining stretch at their cursor; a later member with no
  room makes the entire capture fail atomically.

Every member of a **clock-pinned run** gets a fresh recording row, including members
without their own suffix. An unnamed member creates an unnamed closed row even with no
planned placeholders; a named member creates its own row even if the name matches a
planned or running session. Neither target selection nor recording borrows a
placeholder's children. Actual temporal conflicts still refuse. Legacy past recordings
keep their existing target selection.

### Existing-task lineups

The new spelling is an `x=` token followed by whitespace and **only** one or more
existing-task link tokens:

```text
x=lunch~1130 @love:lunch
x=lunch~1130=* @love:lunch
x=~1130 @love:lunch ^love:errands
x=2build=1!2 @bob:first @bob:second
x=lunch~1130=* @love:lunch
  - 1 Ate before the school run
```

Each link uses the existing `@route:block-id` or `^route:block-id` parser and
route/alias resolution. The `x=` token supplies the session name, placement, repair
flag, and close outcomes. Refuse link-local `#name`, start/close suffixes, snooze
modifiers, new-task text, or tag/directive markers with a rewrite that puts session
behavior on `x=`. Link-only tails work with unpinned, indexed, and clock-pinned past
recordings. Existing no-link inline Work Logs remain valid.

This is deliberately an all-link parent tail. A tail containing prose remains with the
legacy Work Log lexer, including valid log text that mentions a link; do not silently
reinterpret it as a lineup. When that lexer already refuses mixed text ending in a
task-link token, enhance the teaching copy to put the lineup alone on the parent and the
log in child bullets. Children remain the established Work Log syntax, not another
task-link or new-task syntax. Use one shared tail lexer for execution and editor
parsing. Quoted names in the `x=` token and existing route-token quoting rules remain
respected.

Resolve and deduplicate links by task identity, preserving first-typed order. That order
appends to any existing lineup on a **legacy** target; clock-pinned targets start empty.
Close indices refer to the resulting actual lineup. Default close outcomes and explicit
`=X` behavior stay the existing rules; `=*` parks the recorded tasks without creating a
carried continuation, so it is the recommended standing-life-task recipe.

Stage lookup, link guards, allowed prerequisite/schedule changes, link insertion, close
outcomes, logs, and the ledger in `CaptureBatchPlanner`. Reuse shared task facts and
close machinery, but attach links to the recording's explicit row handle: the normal
link planner's implicit future-session selection must not redirect the operation or move
links out of other placeholders. Reject a missing/ambiguous/non-linkable task or
unresolved guard before committing any file; never silently omit a requested link.
Existing explicit close effects still apply to the selected tasks.

Stamp `[t::]` or `[off::]` after final close selection, using the links actually
retained. Reuse inherited type/clock facts from the staged snapshot. Do not retype a
task just to make it match the typed recording name. Normal closed-name settling remains
authoritative. Expose the resolved clock using existing close summary fields where
possible, with an additive past clock field if necessary. Human dry-run and execution
output both say **Worked** or **◌ off-clock** for the recording, including an unlinked
fill.

### Completion and serialized fills

Keep existing segment rows in their existing relative order. Add a whole-tail clock row
adjacent to its legacy tail, then whole-gap clock rows adjacent to their gap rows in
newest-first order. Include eligible current gaps without a legacy row in chronological
placement order. Preserve legacy head/session choices, but do not add automatic
whole-head fill suggestions.

Example label: `~1130 gap 1130-1255 · whole 1h 25m`; replacement: `~1130`. Use existing
candidate kinds, edge/start/end/minutes fields, and `needs_repair: false`. No clock
candidate inserts `!`. Digits prefix-match both legacy indices and four-digit clocks,
including leading-zero prefixes. Recognize incomplete `~0`, `~08`, and `~113` as editing
states for completion without accepting them as executable clock pins. Existing `~n+`
end choices remain; a clock end choice must refer to the actual far-edge clock with `+`,
never a zero-room `start+`. Suffix replacement preserves count, name, repair, close
selection, task links, child logs, and all unrelated draft bytes.

Inside an all-link tail, reuse `task_link` for `:query` and the existing route/block-ID
and active-task completion for `@...` / `^...`. Completion changes only the link/query
under the caret and supports subsequent links. An unresolved query is an incomplete
editor state and a commit refusal. After accepting a candidate, parse and dry-run must
agree on the same item. Log children and existing no-link inline logs retain their
completion behavior.

The one day-span serializer adds:

- `segments[].fill = "x=~HHMM"` for each executable **today** gap of at least five
  minutes. Eligibility follows gap size/rank, not the optional legacy `segment` field.
  Every such gap must be fillable through the shared resolver.
- `live.fill` for a positive-length open gap today, even below five minutes. Omit it for
  a zero-minute tail, a running session, or a day without a span.
- `display.open_hint = "x=~HHMM fills it"` for an executable open gap of at least 15
  minutes. Omit the field below that threshold.

Past days and short internal slivers omit fill fields. Never manufacture an unexecutable
token merely to fill a JSON field. No schema-version bump, producer I/O, whole-vault
lookup, or new command is needed.

## Phase work and evidence

### clock-pin-placement

Implement the clock suffix model/lexer and editor/parse wire projection, shared stretch
resolver, stack placement, targeted errors, and fresh-row recording. Likely files are
`capture_language/{past,model,item,editor_pomodoro, draft}.rs`, `capture_parse.rs`,
`capture/{pomodoro_timeline,pomodoro_past, plan,output}.rs`, and a small `day_span`
helper. Use an explicit layout mode for whole-stretch defaults rather than an
artificially huge block count.

Tests must cover 85-minute and 17-minute gaps, start/end/interior/head/tail boundaries,
00:00, 23:59, now at 09:13, invalid hours and digit lengths, quoted names, alias
rewriting, repair/close suffixes, multiple running rows, overdue walls,
overlapping/canceled/overnight rows, stacks in both directions, and all-or-nothing
failure. Compare both dry-run windows and the actual written range/credit. Verify
planned rows and child notes stay byte-identical for named, unnamed, and stacked clock
fills. Keep the existing past/segment tests green. Update the clock-pin portion of
`docs/capture.md` alongside the implementation.

### linked-past-recording

Implement the shared all-link-tail grammar, optional parsed link data, accurate editor
spans, transaction resolution/insertion, retained-link clock verdict, and preview/result
clock copy. Relevant existing helpers live in
`capture_language/{tokens,close_log,completion}.rs`,
`capture/{pomodoro_link,dependencies,task_theme,pomodoro_close}.rs`,
`capture_pomodoro_close/`, and `capture_link_tasks.rs`. Extract small reusable helpers
where necessary; do not call a future-placement command as a subcapture.

Verify one and multiple links, duplicate identities via aliases, absent and ambiguous
targets, blocked and schedule guards, a late-failing member's rollback, and an already
queued task whose placeholder remains intact. Pin close indices, park/complete/drop
behavior, kept-link clock classification, mixed lineups, explicit `#on`, explicit
`#off`, inherited `offclock`, `offclock_types`, and no retained links. A named unlinked
lunch is Worked; a parked off-clock task fills coverage without adding Worked minutes.
Exercise child logs and literal inline log regressions. Document the link-tail grammar
as it becomes executable.

### fill-completion

Implement whole-stretch clock candidates and existing-task completion in linked past
items, reusing the preceding phases' resolver and tail lexer. Adjust
`capture_language/{completion,rewrite,editor_pomodoro}.rs` and
`capture_complete/{pomodoros,model}.rs` only as needed, retaining existing wire
candidate kinds. Recognize partial clock prefixes before full validation.

Test tail/gap ordering, gaps before a running row, leading-zero and three-digit
prefixes, suffix-only byte ranges, caret positions, both pin directions, multiple link
choices, `^` active filtering, child log suppression, complete parse/complete/rewrite
round trips, and stale tokens after intervening recording. Run the existing
completion/parse past suites and add focused fixtures rather than broad unrelated golden
churn. Update completion contract examples.

### fill-token-contract

Populate fill metadata through the shared helper and serializer. Extend the day-span
vector schema with expected fill strings and hints. Unit assertions must compare actual
serialized fields to those hand-derived expectations. An integration test must
materialize each vector as a fixture vault at its pinned `BOB_NOW` and feed every
expected, serializer-verified token through `bob capture --dry-run -f json`. Assert
exact start/end/minutes, fresh target, and no disk changes. This joins the private
engine and public CLI through one fixture without adding a production test-only endpoint
or public API.

Past/no-span/running/zero-tail vectors assert required absence. Add missing vectors for
non-five-minute open tails and a gap before a running row. Include representative
committed fills and recompute geometry to prove internal gap minutes shrink by exactly
the recorded length; an open-tail fill extends span and tracked together without
inventing internal Gap Time. Re-run against every eligible vector rather than testing
only tokens assembled in a separate helper.

Finish `docs/capture.md` suffix table, timeline diagram, reserved-suffix and
teaching-error rows; replace the old `x=2~0800` refusal. Add “Filling gaps” with
standing meals/family/errands/commute/rest tasks in an off-clock area, the
`x=lunch~1130=* @love:lunch` recipe, counted-link caveats, exact-minute behavior, and
preserved placeholders. Finish `docs/gap-time.md` Fills and fill/hint contract text;
update `docs/reference/capture-syntax.md` and `docs/reference/json-outputs.md` where
they enumerate the affected shapes. Describe only these shipped producer changes, not
sibling surfaces still pending. Run `just docs-gen` and review generated changes.

## Verification and land acceptance

Each worker runs relevant Rust unit and CLI suites, formatting, and the docs gate for
changed documentation. Before handoff to the land agent, run `just check` and
`just docs-check`. Use `/sase_monitor` for checks that need a long-command handoff; wait
for the staging command to exit and do not leave live subprocesses at turn end. Record
exact results in phase notes.

The child land agent checks the resulting tree against the complete parent
`clock-pin-fills` section, including the final `links` branch, and verifies:

1. Every emitted fill executes for its reported minute interval without a placeholder,
   on the same snapshot and clock; token identity survives index changes and never
   shifts to an unrelated interval.
2. Legacy grammar, placement, close outcomes, and logs still pass their suites; new
   syntax adds no task-free clock override or phantom future minutes.
3. One off-clock linked fill preserves the planned ledger and stamps the right key from
   retained links; human preview and result identify its clock.
4. Picker and task-link completion work with existing kinds/ranges, and all additions
   remain schema 1 with absent optional fields when inapplicable.
5. Required checks pass, or failures reproduce identically on the clean base and have
   the prescribed evidence/follow-up notes. No stale epic symbols remain.

Then record concrete evidence on bob-cli-s8.3 and close only that assigned parent phase
through the child epic land workflow. Include the implemented syntax, JSON fields,
exact-minute rule, tests, and commits so the outer epic's land and memory agents can
consume the result without redoing this work.
