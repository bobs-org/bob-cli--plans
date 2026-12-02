---
tier: epic
title: Complete line-owned clipboard capture in grammar 41
goal: Complete bob-cli-sr.5 with per-line clip placement, one shared clipboard snapshot,
  atomic multi-site persistence, exact preview and anchor output, and a single grammar-40-to-41
  cutover that preserves all previously supported contexts.
phases:
- id: clip-plan-storage
  title: Prepare plural clip storage and atomic persistence
  size: medium
  depends_on: []
  description: 'clip-plan-storage: replace the single planned clip with an ordered
    collection throughout capture, commit, and attachment-origin recording; preserve
    grammar 40 and all current bytes. Test reservation reuse and rollback across several
    plans.'
- id: clip-source-anchors
  title: Prepare line-owned parsing behind the grammar-40 adapter
  size: medium
  depends_on:
  - clip-plan-storage
  description: 'clip-source-anchors: introduce shared source anchors and per-line
    clip collection, including slots and coded refusals, for execution and editor
    parsing. Keep the public parser on grammar-40 ownership through one explicit compatibility
    adapter; test the line-owned representation directly without exposing new syntax.'
- id: clip-block-assembly
  title: Place clip sites in task and ordinary note blocks
  size: medium
  depends_on:
  - clip-source-anchors
  description: 'clip-block-assembly: make the task and ordinary-note planners consume
    effective clip sites and splice them after their anchor subtrees or in slots.
    Preserve requirement canonicalization, drawer identity, preview roles, and imported-data
    escaping. Grammar 40 still supplies only its existing effective parent site.'
- id: clip-context-adapters
  title: Finish existing notebook and fan-out paths and per-site output
  size: medium
  depends_on:
  - clip-block-assembly
  description: 'clip-context-adapters: adapt every currently accepted notebook, sub-note,
    clipboard-note, list, fan-out, and merge-in path to the shared site machinery.
    Add clips output and parse-span anchors from one model, retaining the legacy clip
    output. Keep public grammar-40 ownership and refusals until the cutover phase.'
- id: clip-grammar-cutover
  title: Activate grammar 41 and verify the complete public contract
  size: medium
  depends_on:
  - clip-context-adapters
  description: 'clip-grammar-cutover: remove the grammar-40 ownership adapter, make
    percent-c Content scoped, enable line-owned sites and slots, and bump grammar
    40 to 41 in one feat(capture)! commit. Complete the four-surface fixture corpus
    and update the help and docs. Preserve the outer epic''s later-phase refusals
    and run all required gates.'
proposed_by: bbugyi200.apollo.bob-cli-sr.5
proposed_with: codex/gpt-6-astra
parent_bead: bob-cli-sr.5
create_time: 2026-12-01 14:36:16
status: done
bead_id: bob-cli-sr.5.1
---

- **PROMPT:** [prompts/202612/capture_clip_grammar_41.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/capture_clip_grammar_41.md)
- **PARENT:** [202612/capture_clip_line_owned.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_clip_line_owned.md)
- **BEAD:** [bob-cli-sr.5.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-sr/bob-cli-sr.5.1.md)

# Grammar 41: complete bob-cli-sr.5

## Objective and boundaries

Implement the `clip-line-owned` phase of `plan:202612/capture_clip_line_owned.md`,
tracked by **bob-cli-sr.5**. `%c` belongs to its physical line; a bullet containing only
`%c` is a slot whose clipboard rows replace that bullet. Sites share the invocation's
clipboard snapshot, attachment reservations, and transaction. The public grammar changes
exactly once, from 40 to 41, in the last coding phase's `feat(capture)!` commit. Every
preceding commit remains shippable with grammar-40 behavior.

The assigned phase is in progress and has no notes describing a previous incomplete
implementation. Inspection found these prerequisites already landed:

- `a1668b17`: the common clip placement resolver and four-surface corpus.
- `c72086cb`: same-line requirement clip placement and notebook wrapper fixes.
- `ee2dd35e`: exact `preview_rows` and their initial provenance handling.

Do not redo those changes. Re-read the assigned phase and inspect current source before
implementing, since adjacent work can advance. The current model remains
`ParsedCaptureText.clip: Option<ClipRequest>` and
`PlannedCaptureItem.clip_plan: Option<ClipPlan>`; `GRAMMAR_REVISION` is 40.

This is a child epic because parsing, block assembly, notebook adapters, and transaction
persistence are separate substantial changes. Its five serial phases each fit one coding
agent. The single compatibility adapter described below makes those phases independently
green without shipping partial line ownership. There are no new reviewer choices and no
additional public flag or grammar dialect.

This child epic preserves all final outer-epic choices: `bare_close_clip=entries`,
`star_entry_clip=every`, `record_checkbox=escape`, and both accepted memory choices.
Work Log and record enablement, new notebook creation/list support, project-row support,
digest verification, block-diff provenance, destination presentation, and Mac UI changes
belong to the outer epic's later phases. This child epic adds only the shared seams
those phases need. Memory edits belong to the outer epic's `clip-memory` phase; this
plan changes no memory files.

## Governing decisions

- `decisions:capture-sigils-say-where-what-how`: retain sigils and edge rules; the
  approved outer design supersedes only `%c`'s item ownership.
- `decisions:capture-task-directives-are-line-owned`: preserve task-directive semantics,
  masking, and physical-line edge recognition.
- `decisions:capture-bullets-mirror-the-task-block`: each authored line retains its own
  place; one `%c` never spreads over unrelated authored notes.
- `decisions:task-reqs-are-met-with-their-task`: requirement descendants stay within
  that requirement; a task's loose notes move into its Notes drawer.
- `decisions:drawers-keep-their-names`: preserve bold true-case drawer titles and
  shortcut resolution; copied bold text never becomes a drawer.
- `decisions:existing-task-links-carry-notes`: keep existing link-note behavior;
  admitting clips on currently refused links is the next outer phase's work.
- `decisions:notebook-routes-write-notes`: notebooks contain notes, with their existing
  rendered-block checkbox guard preserved.
- `decisions:mac-capture-is-a-thin-client`: Bob owns anchors and preview bytes; new JSON
  is additive and older clients can still decode `clip`.
- `decisions:bob-cli-releases-ride-a-daily-train`: one breaking subject; never edit
  Cargo versions or `CHANGELOG.md`.

## Shared implementation contract

Use `capture_language/clip_placement.rs` for source-site identity and placement
decisions, not a second parser in the planner. A site records its request, source
span/line, semantic anchor, and stable per-item ordinal in draft order. Keep source
coordinates distinct from final vault line numbers. The wire anchor is exactly
`{line, kind, text}` and uses capture-parse's existing line numbering. `kind` names the
semantic owner (`task`, `note`, `requirement`, `drawer`, `existing_task`, or `slot` for
this phase); `text` is that owner's display text with consumed markers removed. Use the
same anchor object for parse spans and capture output.

`ParsedCaptureText.clip` remains the parent-line request in the final model.
`AuthoredSubBullet` gains its own `clip: Option<ClipRequest>` plus source identity
needed to distinguish siblings with identical text. Do not key placement or provenance
solely by text. A slot is a structural variant/flag, not an ordinary empty note that
downstream filtering can erase.

During preparation, retain one named internal grammar-40 adapter at the parsing
boundary. It lowers accepted input to the old single effective parent clip and retains
existing duplicate/refusal behavior. The new line-owned representation and resolver can
be exercised directly in tests. Production planners always consume effective sites, so
their eventual activation needs no second placement engine. Do not use an environment
variable, CLI option, runtime feature flag, or scattered `if grammar == 40` checks. The
cutover removes this adapter and its obsolete tests. The directive registry remains
publicly Item scoped until that cutover.

Keep every grammar-40 accepted context working. Coverage must include new tasks, routed
task-list rows, named/id-bearing and Pomodoro-linked new tasks, section bullets,
body-bearing `%n` notes with children, existing-task same-line notes and requirements,
clipboard-only task/drawer notes, notebook notes/sub-notes, fan-out, and merge-in.
Preserve forced-route modes and their literal-token rules.

The screenshot's currently refused multi-note existing-task family remains the outer
`clip-existing-tasks` phase's work. Likewise keep current refusals for new project and
record contexts, notebook creation, Work Logs, and unsupported session operators. Do not
accidentally admit those by checking only parent `.clip` once a child can carry a site.
An unsupported site must refuse before clipboard I/O; an accepted site that reaches a
planner without a placement is an invariant `CaptureError::io`, never a silent drop.

## Phase: clip-plan-storage

Primary files: `src/native/capture/plan.rs`, `commit.rs`, `attachments.rs`, all
`PlannedCaptureItem` constructors, and the existing `capture_clip/` model/persistence
tests. Keep this phase a storage and transaction refactor.

1. Replace `clip_plan` with ordered `clip_plans`, converting old producers to zero or
   one element and updating all constructors, including planners that never accept
   clips. Provide a common way to iterate effective requests; at this point it only sees
   the existing request. Preserve single-site output bytes.
2. Save every plan with shared `ClipReservations`. On a later clip save, reference job,
   or staged note-write failure, clean up every newly created clip artifact while
   retaining pre-existing reused files and unrelated external edits.
3. Deduplicate attachment origins by saved path, using a deterministic source
   attribution when several sites share that destination. Append origins only after
   successful note commit; snippets remain outside attachment origins.
4. Add meaningful multi-plan persistence tests using existing failure-injection hooks
   (`RENAME_FAIL_TARGET`, guarded staged writes). Exercise two plans sharing one
   attachment/snippet path and failure after an earlier save succeeds.

Exit: all existing CLI fixtures and grammar-40 behavior pass, with transaction tests
proving plural storage works before the parser emits plural sites.

## Phase: clip-source-anchors

Primary files: `capture_language/model.rs`, `directive.rs`, `item.rs`,
`editor_parse.rs`, `editor_model.rs`, `clip_placement.rs`, `notebook.rs`, and the
authored-line/drawer helpers they already use.

1. Build per-physical-line requests from the existing offset-preserving lexer. Extend
   the shared resolver descriptor with line role, depth, source identity, and site
   occurrence. Both editor and execution parsing use those facts.
2. Prepare the line-owned parser: parent-only `.clip`, child clips, preservation of
   marker-only bullets through both `EmptyOrPlaceholder` paths, and duplicate checks
   local to a physical line. Different lines can request `%c` and `%c3`.
3. Prepare the new coded refusals: same-line duplicate `duplicate_capture_marker` with
   "`%c` may appear once per line"; a textless requirement; a slot with nested children;
   task-minting slots; and a clip on a list header. List headers teach placing `%c` on
   each desired bullet. Keep permanent and not-yet-enabled-context refusals in the
   common resolver, with deterministic rewrites only when lossless.
4. Preserve literal `\%c`, mid-line prose, protected code/wikilinks, numeric count
   validity (`%c1` is live, `%c0`/`%c01`/overflow refuse), `%n`/`%t`/`%l` item scope,
   and task-directive ownership. A clip-only drawer is nonempty.
5. Install the single compatibility adapter and test both its unchanged public
   grammar-40 answers and the new internal line-owned answers, including Unicode spans,
   blank lines, list expansion, and repeated equal-text child anchors.

Exit: structured fixtures express all final sites and refusals, while public grammar,
registry, emitted vault bytes, and accepted syntax remain unchanged.

## Phase: clip-block-assembly

Primary files: `capture/plan.rs` and focused helpers for clip planning/assembly,
`capture_clip/render.rs`, task requirement/drawer formatting, and preview roles.

1. Factor one site planner around `read_capture_clipboard` and shared reservations.
   `ClipSnapshot::for_batch` computes the largest history request across every effective
   parent/child site in the batch. One live read and at most one history read serve all
   sites, retaining the 1.5-second agreement wait, 5-second deadline, and 16-MiB cap.
   Current-only drafts do not consult history.
2. `--clip` injects a parent request only when no explicit site exists anywhere in that
   item. `--no-clip` dry runs retain a `not_read` output for every site; real captures
   refuse `clip_not_read` without calling a provider.
3. Assemble authored rows and clip rows with source provenance. A site's output follows
   its anchor's complete authored subtree; a slot splices at its own position/depth,
   leaving no empty wrapper. Respect the destination's indentation and do not apply
   authored depth limits to generated clipboard rows.
4. Support task parents, ordinary notes, requirements (including the repaired same-line
   existing requirement), true-case/shortcut drawers, nested children, and slots in
   currently accepted task and ordinary-note contexts. Preserve the existing
   clipboard-only task/drawer-note path and old parent-line bytes.
5. Feed requirement canonicalization and `preview_rows` the same assembled rows. Parent
   clips on tasks with requirements go into Notes; requirement clips stay below their
   requirement. Preserve `parent`, `authored`, `clip`, `managed`, and `log` roles
   through reorder, even when several rows have identical text.
6. At new anchors escape leading checkbox text with
   `task_text_escape::escape_bullet_start_checkbox`; continue `defuse_drawer_header`.
   Clipboard bytes never re-enter capture parsing. Retain historical parent-site
   checkbox behavior where the approved design requires it.

Exit: direct structured-plan tests prove line-owned placement and exact preview rows;
the still-active adapter makes public grammar-40 fixtures byte-identical.

## Phase: clip-context-adapters

Primary files: `capture/notebook_note.rs`, `capture_language/notebook.rs`,
fan-out/list/merge-in adapters in `capture/plan.rs` and `capture_language/item.rs`,
`capture/output.rs`, `capture_parse.rs`, and `capture_language/editor_model.rs`.

1. Route existing notebook note/sub-note producers through the common site planner and
   assembler. Preserve notebook checkbox validation, bodyless direct clip rows,
   named-note identity, and the prior fix removing consumed marker text. Child clips
   nest beneath that child when given a line-owned structured input.
2. Audit list expansion, forced destinations, fan-out, and merge-in for copied or
   discarded source metadata and parent-only checks. Preserve site identity when cloning
   selected targets. Explicit fan-out uses the same snapshot and saved paths; later note
   moves/canonicalization retain the correct inserted rows.
3. Add per-item `clips[]` in source order, each
   `{site, anchor: {line, kind, text}, target, clip}`. Add the identical anchor to
   capture-parse clip spans. Preparation may publish the additive fields for the current
   effective grammar-40 parent site; do not claim line-owned behavior yet.
4. Keep legacy `clip` byte-identical for one site. Implement and test an aggregate for
   multiple sites using only existing decodable status/mode values, preserving all lines
   in source order and deduplicating attachments by saved path. Preserve each site's
   history/snippet provenance in `clips[]`; do not invent a new legacy mode or
   misleading single-snippet value. Document the chosen aggregate rule.
5. Add internal plural-site fixtures for every currently accepted adapter and regression
   fixtures for its public grammar-40 behavior. Update JSON reference docs for any
   additive fields emitted in this phase after reading `docs.md`.

Exit: all current writer paths can handle line-owned structured input; the final phase
needs only parser activation, surface verification, and user-facing docs.

## Phase: clip-grammar-cutover

1. Remove the compatibility adapter, change `%c`'s registry scope to
   `DirectiveScope::Content`, and make public parsing emit the tested per-line
   representation. Update `GRAMMAR_REVISION` to 41 with its explanatory comment and
   adjust grammar assertions. These changes ship together in one breaking commit. No
   transitional adapter remains afterward.
2. Keep Clip first in the completion card's Item group. Update the existing
   `probe_refusal` and same-line logic only as required to consume the common resolver;
   completion must never read the clipboard. Public editor, execution, dry-run, and
   commit now agree on ownership and all deliberate refusals.
3. Extend `tests/cli/capture/clip_surfaces/` and the focused clip/history fixtures. The
   current corpus probes only the first `%c`; extend it to probe every site's caret
   independently and compare anchors with `clips[]`. Assert the menu's disabled reason
   and parse/execute codes for grammar refusals, and prove their clipboard sentinel is
   untouched. Clipboard-content refusals are checked at dry-run and commit, since
   completion intentionally cannot read that content.
4. Cover the following behavior through real CLI fixture vaults, not only helpers:
   - `Fix thing\n- child note %c` nests under the child; moving `%c` to the parent
     restores the old bytes, including Notes canonicalization with requirements.
   - Requirements, drawers, nested notes, and slots insert after their own authored
     descendants; adjacent equal-text anchors remain distinguishable.
   - Multiple sites with `%c` and `%c3` across items/fan-out read once each for live and
     largest-count history; history stays newest-first, never indexed.
   - Identical attachments/snippets reserve one path, origins are deduplicated, and a
     late injected failure restores vault bytes and removes new artifacts.
   - Empty clipboard, short history, and an unsupported site leave no partial writes.
     Check classification modes: inline, flat lines, attachment, snippet.
   - Routes, block IDs, `%c`, `#task`, bold titles, and leading checkboxes remain data
     in every new anchor family. Escaped/mid-line source tokens stay literal.
   - `--no-clip` reports each site's `not_read`; a real no-clip invocation refuses;
     forced `--clip` does not add a parent when only a child has an explicit site.
   - Notebook, section, `%n`, list, existing single-note/requirement, clipboard-only,
     fan-out, and merge-in regression coverage proves no accepted context was lost.
   - Same-line duplicates, textless requirements, nested-child slots, task-minting
     slots, list-header sites, and all outer-phase deferrals refuse consistently.
   - Single-site legacy `clip` remains identical; plural aggregate and parse anchors are
     truthful; joined dry-run preview rows equal the exact committed block.
5. Update `docs/capture.md`, `docs/reference/capture-syntax.md`, capture-parse and
   completion references, and `--clip` help in the existing CLI definition. Explain
   Item/Content/Task scopes, the line-owned rule, slot replacement, the one meaning
   change, shared reads, and both JSON forms. Describe only contexts enabled now; do not
   present the outer epic's future matrix as already supported. Regenerate CLI docs with
   `just docs-gen` when help changes, following `docs.md`.

## Verification and landing

Each phase runs focused tests for its affected behavior plus **`just all`**, as required
by the outer design. Phases changing docs also run **`just docs-check`**. Use
`/sase_monitor` for long commands and fully stage any handoff before ending a turn.
Preserve a clean public grammar-40 baseline through the first four phases; the last
phase is not finished until the grammar-41 corpus and full gates pass. An identical
clean-base failure is recorded with exact evidence as a `PROPOSED FOLLOW-UP:` note
rather than leaving a finished phase open.

The child epic's land agent verifies every acceptance criterion, the single grammar
boundary, and all passed or independently attributed gate results. It closes
**bob-cli-sr.5** only after that scope is complete, as authorized by the initiating
request. Child coding workers close only their own assigned phase; closing an ancestor
is reserved for that land agent. Never close **bob-cli-sr** or any other outer phase. Do
not manually set status or reopen the assigned phase.

Before any assigned phase closes, run `sase bead epic-symbols <phase-id>` and resolve
its entries or re-key a still-needed line in `justfile` to a still-open owner.
`bob-cli-sr.5` had no entries at planning time; recheck it before its final close. Do
not add blanket unused allowances to land preparatory code; if a focused temporary
epic-symbol exemption is necessary, key it to the still-open cutover or child epic and
remove it at cutover. Discovered work is recorded only as `PROPOSED FOLLOW-UP:` notes on
the assigned phase; workers create no task beads.
