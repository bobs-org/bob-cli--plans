---
tier: epic
title: Link to tasks from the same capture with ((
goal: 'Typing (( in a capture draft lists the draft''s other new tasks first, under
  In this capture. Picking one inserts an ordinary Obsidian block link that resolves
  once the draft is captured, and Bob warns in the preview when a later edit breaks
  such a link.

  '
decisions:
  decision_record:
    ask: Record this design as a new decisions:draft-task-links-are-plain strand?
    memory:
    - decisions:draft-task-links-are-plain
    default: false
    answer: false
phases:
- id: draft-link-rows
  title: In-draft rows for the (( completion context
  depends_on: []
  size: medium
  description: 'draft-link-rows: make bob capture-complete --draft-candidates prepend
    the draft''s own new tasks to the wikilink_task context, each inserting a proven
    plain block link, with an oracle test, docs, and before/after bench numbers.'
- id: broken-link-warning
  title: Warn when a captured block link finds nothing
  depends_on: []
  size: medium
  description: 'broken-link-warning: add the non-blocking unresolved_block_link capture
    warning, in dry runs and real captures, for block links typed in the draft whose
    note or block ID does not exist in the settled result.'
- id: mac-picker
  title: In this capture section and link warnings on Mac
  depends_on:
  - draft-link-rows
  - broken-link-warning
  size: medium
  description: 'mac-picker: request draft rows for (( in Bob Mac Capture and render
    them as the In this capture section, with link-shaped locators, position badges,
    a single-undo splice, batch preview warnings, real-bob fixtures, docs, and a green
    macOS CI run.'
proposed_by: bbugyi200.athena.bob-cli-134--review
proposed_with: codex/gpt-6.3-astra
parent_bead: bob-cli-134
decided_by: reviewer
decided_via: tui
create_time: 2026-12-22 12:12:18
status: done
bead_id: bob-cli-134.1
---

- **PROMPT:** [prompts/202612/draft_task_links.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/draft_task_links.md)
- **BEAD:** [bob-cli-134.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-134/bob-cli-134.1.md)

# Plan: Link to tasks from the same capture with `((`

## Context

This plan delivers task bead `bob-cli-134`. The Bob Task asks for links to tasks defined
in the same capture to appear in the capture panel when `((` is used, as a complement to
same-capture dependencies (`&-`, `&^id`).

The attached recording shows the gap. The draft holds three tasks:

```text
#plan Plan ((

Migrate ~/bob/agents/ to ~/bob/beads/! @sase_bob:bob-beads-dir

Add new "bead card" property card
```

The **Link to Task** picker lists 707 vault tasks, and neither of the two tasks being
written right below the caret. The `&`, `*`, `~`, and `~~` pickers already list them
under **In this capture**, because `bob capture-complete --draft-candidates` prepends
`in_draft` rows to those four contexts. The `((` context (`wikilink_task`) takes its own
path in the engine and never adds them, and the Mac app never asks.

### What already works

The initial planner checked both cases with a debug build of `master` in a scratch
vault.

- A plain block link to a task in the same draft captures correctly today, whether the
  target is above or below, in another note, the new project's own `^prj` task, or a
  sibling bullet of a new project. An eligible task-to-task mention also updates
  `LINKED FROM` when mirrors are enabled. **No new capture grammar is needed.**
- A block link whose note or ID does not exist is captured silently. For example,
  `[[mac_inbox#^add-card]]` saves without a word when the task is really going to
  `sase_bob`. That matters more once links to unsaved tasks are one keystroke away.

## Design

### What Bryan sees

```text
Link to Task
┌──────────────────────────────────────────────────────────────────────────┐
│ IN THIS CAPTURE                                                          │
│ ▸ ☐ Migrate ~/bob/agents/ to ~/bob/beads/!  ↓ below                      │
│                                              sase_bob#^bob-beads-dir     │
│   ☐ Add new "bead card" property card       ↓ below                      │
│                                        mac_inbox ⊕ bead-card-property    │
│ IN PROGRESS                                                              │
│   …                                                                      │
├──────────────────────────────────────────────────────────────────────────┤
│ ↩ inserts [[sase_bob#^bob-beads-dir]]                                    │
└──────────────────────────────────────────────────────────────────────────┘
```

- In this draft, `((` then Return links the migration task. The rest of the picker keeps
  its usual order.
- Picking a task that has an ID replaces `((` with its link, exactly like a vault row.
- Picking a task without an ID also names it. Before Return the detail strip shows
  `↩ Inserts [[mac_inbox#^bead-card-property]] and names item 3 ^bead-card-property`.
  Keep the naming action visible even at minimum width. One Command-Z reverts both
  edits.
- The result is ordinary text. It is what the note will hold, so the draft, the preview,
  and the saved task all read the same.

### Rules

1. **Plain links only.** A row inserts `[[<note>#^<id>]]`. There is no draft-only link
   token, no grammar bump, and the draft still never stores `((`.
2. **Draft rows are tasks this capture creates.** Include task items, a new project's
   own task (for example `[[home_trip#^prj]]`), and that project's task bullets.
   - The task the caret is in is left out. A task cannot usefully link to itself.
   - Items that act on an existing vault task (`@bob+ship`) are left out too. The vault
     sections already list that task with its real text, so each task appears once.
3. **Order and position match the other pickers.** Show the previous task first, then
   earlier tasks nearest first, then later tasks.
4. **`((` works wherever it opens today.** A link needs no relationship owner, so rows
   appear in sub-bullets, `%n` notes, project notes, and records as well. Measure
   position from the caret's place in the draft.
5. **Every enabled draft row is proven.** Bob applies the edits in memory, reparses, and
   enables the row only if the link will land on that task. Otherwise the row stays
   visible, disabled, with a reason.
6. **Broken links get a non-blocking amber warning.** Changing a route or ID or deleting
   a task can leave its link unresolved. The preview can suggest a new link when one new
   task has that ID. Plain text carries no pick history, so Bob checks all authored
   block links. A title change alone keeps the link valid, and if another block takes
   the same address Bob cannot infer the original intent.
7. **Scope.** Open shows open tasks. Use `capture::row_born_open` with the discovery
   settings for project bullets with explicit checkboxes. A finished bullet stays out of
   `--open-first`. Closed (Command-X) lists vault history only. The successor reason
   editor (`--links-only`) and shell completion have no draft rows.

### Rejected alternatives

- **A draft-local link token** such as `((-))` or `((^id))`, resolved at capture. It
  survives a route change, but it adds grammar to every free-text context, and the draft
  would no longer show what gets saved. Rule 6 catches unresolved links while keeping
  ordinary Markdown throughout.
- **Rewriting stale links automatically at capture.** Bob would be changing prose the
  user typed. A warning that carries the fix is safer.
- **Named tasks only.** Most draft tasks have no ID. The accepted `unnamed_pick: splice`
  answer in `plan:202612/same_capture_dependencies.md` already settled this for the
  sibling pickers.

## Wire contract (additive, `schema_version` stays 1, grammar stays 54)

`bob capture-complete --draft-candidates`, context `wikilink_task`. Rows use the
existing in-draft shape plus the applicable wikilink fields below. Examples use the
recording's draft above with LF separators, no final newline and the suggested ID free.

A task that has an ID needs one edit:

```json
{
  "replacement": "[[sase_bob#^bob-beads-dir]]",
  "task_ref": "draft:2",
  "group": "in_draft",
  "requires_block_id": false,
  "in_draft": { "item": 2, "relation": "below" },
  "text": "Migrate ~/bob/agents/ to ~/bob/beads/!",
  "route": "sase_bob",
  "link_target": "sase_bob",
  "block_id": "bob-beads-dir",
  "cursor_after": 38
}
```

A task without one carries both edits:

```json
{
  "replacement": "[[mac_inbox#^bead-card-property]]",
  "task_ref": "draft:3",
  "group": "in_draft",
  "requires_block_id": false,
  "in_draft": { "item": 3, "relation": "below" },
  "text": "Add new \"bead card\" property card",
  "link_target": "mac_inbox",
  "block_id_suggestions": ["bead-card-property"],
  "draft_edits": [
    { "start": 112, "end": 112, "replacement": " ^bead-card-property" },
    { "start": 11, "end": 13, "replacement": "[[mac_inbox#^bead-card-property]]" }
  ],
  "final_cursor": 44,
  "action_summary": "Inserts [[mac_inbox#^bead-card-property]] and names item 3 ^bead-card-property"
}
```

Use the opaque `task_ref` (`draft:2.3` for a project bullet), distinct from a vault
row's `ref`. Keep `route` optional. `link_target` is Bob's resolved link spelling.
`requires_block_id` stays false on every draft row.

- A named row supplies `block_id` and `cursor_after`. Every unnamed row, even
  `previous`, needs an ID splice to become selectable. Send one suggestion and both
  edits, naming first. Apply in descending order of original UTF-8 byte offset.
  `final_cursor` lands after the link in the edited draft, including any shift from
  naming a task above. The replacement alone is insufficient for an unnamed row.
- Disabled rows have an empty `replacement` and a `disabled_reason`. Omit actionable
  edits, cursors, suggestions and summary. Keep the existing picker descriptor, query,
  null owner, warnings and vault-only `omitted_closed_tasks` count.
- Without `-D` or with `--closed-tasks`, preserve today's `((` bytes, even for `((^`.
  `--links-only --task-links` remains vault-only. Clap still rejects `-D --links-only`.
- With `-D` in an open or mixed pool, a leading `^` narrows `((^des` to matching draft
  tasks. Keep collision checks and splices here. Relationship queries like `&^` have
  their own single-edit, no-discovery rule that would be unsafe to reuse for links.

`bob capture [--dry-run] -f json` gains a structured `warnings[]` entry per distinct
unresolved link, shaped as `{"code": "unresolved_block_link", "message": "…"}`.

### Version skew

| Mac | bob                                | Result                                                                                                                                             |
| --- | ---------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| New | New                                | Open draft rows and batch warnings. The client omits `-D` if the argument cannot preserve UTF-8 bytes.                                             |
| Old | New                                | The old picker does not request draft links. New top-level warnings can be absent from its multi-item preview.                                     |
| New | Earlier build, grammar 53 or later | Bob may accept `-D` and still return just vault rows. Keep `BobProcessClient`'s retry without a rejected flag and remember that result per binary. |
| New | Grammar below 53 or unknown        | `supportsDraftRefs` keeps `-D` off. Without the `((` spans and descriptor the token stays plain.                                                   |

Older Bob builds without `unresolved_block_link` supply no such warning. Detect the new
rows and warnings from the response. Grammar 54 alone does not promise either.

## Rules for every phase

- **Vault.** Tests use scratch vaults only. Never touch `~/bob`.
- **Docs.** Use `/sase_memory_read` for `docs.md` before changing `docs/` or CLI help
  and for `cli_rules.md` before changing option help. In bob-cli, pass `just check` and
  `just docs-check`.
- **Releases.** Never edit the `Cargo.toml` version or `CHANGELOG.md`. Everything here
  is additive, so no commit needs `!` (`decisions:bob-cli-releases-ride-a-daily-train`).
- **Long commands** go through `/sase_monitor`.
- **Performance.** Compare before and after on the same tracked scratch vault with
  private caches. Report p95 and payload bytes. Mac acceptance uses Mac measurements. A
  budget miss or a regression over 20% blocks landing under
  `decisions:capture-keystrokes-have-latency-budgets`.
- **Memory.** Change memory only as the `decision_record` answer allows, and only
  through `/sase_memory_write`.

## Phases

### draft-link-rows — In-draft rows for the `((` completion context (medium)

**Where the code is.**

- `src/native/capture_complete/engine.rs`: `build_result_inner` calls
  `wikilink_task_result` before the `PickerDraft` logic. `lists_draft_rows`, `prepend`,
  and `only_draft` serve the four relationship contexts.
- `src/native/capture_complete/draft_candidates.rs`: `PickerKind`, `draft_tasks`,
  `rows`, and `Picker` (`row`, `prove`, `naming_edits`, `suggested_id`,
  `action_summary`).
- `src/native/capture_complete/model.rs` and `render.rs` handle the untagged
  `DraftAwareCandidate` variants and their human output. Preserve vault row shapes and
  omit wikilink-only fields on the four relationship contexts.
- `src/native/capture_task_wikilinks.rs`: `candidates` runs vault discovery internally.

**Rows.**

- Extend the existing draft-candidate module instead of writing a second one. The
  ordering, naming edits, slug choice, and `%t` rule (no two-edit rows on an unexpanded
  template) must stay shared with the sibling pickers.
- Filter `draft_tasks` to rule 2. The current `DraftTask` for a project carries its
  parent route and no ID. Use `DraftProject.note` and `prj` for its one-edit link. Keep
  structural bullets, moves and clipboard slots out via `not_a_task`.
- Keep the same notebook, URL, record and SASE interpretation in both parses.
  `build_result_inner` normally sets `record_policy: None` after record completion
  yields to `((`. Reuse the draft's record policy when classifying these items so a
  record never masquerades as a new task. Respect the template gate's
  `draft_splices_allowed` even when the directive has been masked.
- Find the task containing the caret separately from relationship ownership.
  `PickerDraft.owner` is absent on the project header and nested lines. Exclude `^prj`
  on its title and the enclosing task on a nested note under a task bullet (use the
  parser's first-level groups). Keep the other tasks in that same project. On ownerless
  prose such as a project section note, order by position with no `previous`. Never
  disable vault rows for lack of a relationship owner.

**Link target.**

- Use capture's destination helpers for the item's effective route (including `@@route`
  and list-header inheritance), the default inbox or the new project note.
- Run `capture_dependency_tasks::discover` once and share its index, settings and
  `used_block_ids` between the two row builders, even on `((^`. Extend the index once
  with notes the draft creates. Format via `task_dependencies::format::cross_note_link`
  and check the result with `NoteIndex::resolve_detailed`. An exact root path wins over
  a duplicate basename. A missing ID inventory on an unreadable destination cannot
  certify that an ID is free.
- Guard against shadowing in the opted-in pool. If a new `home_trip.md` would take over
  a vault row's `[[home_trip#^prj]]` for `old/home_trip.md`, preserve that vault target
  via `[[old/home_trip#^prj]]`. Disable a conflicting row if the final spelling cannot
  be guaranteed, including an ID prompt that would return the shadowed link.

**Proof.** Add a link variant of `prove`. After applying the edits, reparse and verify
all four conditions.

- The target is the same occurrence, with the same text and route, and now has the ID.
- The caret's item keeps its mode, route, ID and surrounding markers. The inserted
  wikilink occupies the exact shifted range in live prose and introduces no new errors.
  Do not check the link itself with `is_protected_markup_range`, which protects
  wikilinks too.
- Exactly one block claims that address. Check other authored anchors, including
  non-task blocks and IDs carried in by moves. Compare by destination and ID, so `^prj`
  in two different projects is valid.
- The draft has no known move that invalidates the address. For example, creating
  `Call @home^call` then moving it with `@home+call > @work` before the link is written
  can leave `[[home#^call]]` dead. Use the settled address when provable, otherwise
  disable that pick. Never run a full capture per row.

When a check fails, disable the row with a specific reason, for example
`^ship is already used in bob`. Suggested IDs must also avoid IDs that `[[note#^id]]`
links in the draft already name. If `suggested_id` finds nothing, show the reason
instead of silently dropping the task.

**Tests** (`tests/cli/capture/complete_wikilink_task.rs`, `draft_refs.rs`,
`mentions.rs`, `complete_relationship_owner.rs`, `complete_links_only_tasks.rs`).

- _Oracle._ Assert the expected draft keys, order and enabled states first. On a fresh
  fixture per enabled draft pick, apply its edits and capture. Resolve the saved link
  against the final files and verify the exact task, including duplicate titles. Check
  the mirror only for eligible task-owned mentions with mirroring enabled. Include
  blank-line items, `@route` lists, `@@route`, the inbox, a Pomodoro task, `%sase:`,
  projects with sibling and nested bullets, and targets above and below. Exercise the
  caret in a title, sub-bullet, `%n` note, record and project section.
- _Golden._ Preserve flagless, closed, prose and shell behavior and relationship picker
  JSON. Check `-D -O` with a finished bullet, `-D -C` with `((^` and human output.
- _Splice._ Check an unnamed immediate predecessor, `((^` filtering, multibyte text,
  trailing markers, masked templates and suggestions that would bind a dangling link.
- _Exclusions._ The caret's task, existing-task gestures, close items, records, notebook
  notes and `%n` notes are never targets.
- _Resolution._ Test a root note shadowing a nested basename, an existing non-task
  anchor, same-note draft duplicates, identical IDs in different notes, a moved target
  and a title with no suggested ID.

**Docs.** `docs/capture.md` (the `--draft-candidates` text, "Dependencies within one
capture", and the `((` section), `docs/reference/json-capture.md` (draft-aware capture
completion), and `docs/guides/link-related-tasks.md` if it describes `((`. Update the
`-D` clap help and regenerate the CLI reference with `just docs-gen`.

**Latency.** Run `scripts/dev/bench_capture` for `complete-wikilink-task` and
`complete-wikilink-task-open-first` before and after. Both stock lanes time a bare `((`
without `-D`. Also time equivalent requests on a four-task draft with and without `-D`
and `-O`, and state the numbers in the commit. Assert one discovery per request. The
known `-O` payload size is bead `bob-cli-12i` and stays out of scope.

### broken-link-warning — Warn when a captured block link finds nothing (medium)

**Behavior.** Check authored `[[note#^id]]` links that survive in newly written prose.
Warn only on proven absence of the note or ID. Keep the capture successful and the saved
text unchanged by this check.

| Case                               | Message                                                                       |
| ---------------------------------- | ----------------------------------------------------------------------------- |
| One new task elsewhere has that ID | `[[mac_inbox#^add-card]] finds nothing. Did you mean [[sase_bob#^add-card]]?` |
| The note lacks the ID              | `[[sase_bob#^nope]] finds nothing. sase_bob has no ^nope.`                    |
| No such note                       | `[[bob_trip#^prj]] finds nothing. There is no bob_trip note.`                 |

- Any block ID satisfies a link, including an ID on a quote or list block.
- Skip same-note `[[#^id]]` links, headings, non-Markdown targets, invalid paths,
  ambiguous names and uncertain reads. Report each distinct target and ID once in draft
  order, even across aliases. A false alarm is worse than a missed one.
- Suggest a replacement only after checking that the new task still owns the ID in its
  final note and the suggested spelling resolves uniquely. Never infer a match from a
  similarly titled task or a lone vault hit. Fall back to the missing-note or missing-ID
  message when uncertain.

**Where.** Emit `CaptureWarning::Structured` in the top-level `CaptureResult.warnings`
from `src/native/capture/plan.rs` after moves, `plan_mention_mirrors` and
`settle_capture_notes`, before `planner.into_staged_files()`. Run independently of the
mentions setting.

1. Collect authored occurrences in draft order. `block_link_spans` skips inline code
   only. Mask SASE payloads, fences and comments and exclude escaped examples. Verify
   occurrences against the corresponding newly written prose in the settled files. An
   old broken link elsewhere in a touched note, generated mirror text, clipboard content
   and a link already repaired by an inbox move must never trigger this check.
2. Prefer `planner.peek_text` for staged targets. Read other targets only by a safe
   vault-relative path. Resolve exact paths first, then use `resolve_detailed` on the
   staged index for basename fallback. A missing exact file alone proves nothing. Skip
   missing results on an incomplete catalog, unreadable files and ambiguous resolutions.
   `target_to_markdown_path` appends `.md` even to asset names, so guard non-note
   targets explicitly. Check `block_ids_in_markdown` once per target file.
3. For a possible fix use this batch's created task identities, including project
   bullets, and verify against final staged bytes. Exclude selected existing tasks.
   Account for `applied.moves` from `apply_inbox_routes`, which can change both path and
   ID after the earlier `rebind_moved_draft_identities` pass.

**Cost.** Exit before any extra scans or reads on drafts without block links. Share the
narrow exact-path lookup from `relations_mentions.rs` and the lazy `DependencyContext`
catalog on fallback. Guard zero new walks on exact hits and at most one shared catalog
walk on fallback, including repeated references to one note. Benchmark `dry-run-plain`
and `dry-run-link` before and after. Use `--link-draft` with resolved and missing block
links because the default link lane uses a task selector.

**Tests.** Cover each message, deduplication, uncertain and protected cases above,
mentions off, no-links byte parity, and equivalent dry-run and real results on fresh
fixtures. Forward, backward, `^prj`, unique basename, valid non-task and repaired links
stay quiet. Two new tasks with the same ID in different notes yield no suggested fix.

**Docs.** The warning in `docs/capture.md` and its code in
`docs/reference/json-capture.md`.

### mac-picker — In this capture section and link warnings on Mac (medium)

Open `bob-mac-capture` with `/sase_repo` and read its `AGENTS.md` first. Bob owns rows,
links, IDs and edits (`decisions:mac-capture-is-a-thin-client`).

**Request.** `CaptureDraftRefPresentation.wantsDraftCandidates` gains the
`wikilink_task_delimiter` and `wikilink_task_query` spans and the `wikilink_task` need
for generic placeholders, matching the open-first gate. Keep the grammar, transport and
Closed guards. In `CapturePanelModel.swift` cover all Open paths.

- The analysis request and `handleWikilinkTaskCompletion`'s `tokenStartPool` refetch.
- `startClosedTaskScopeFetch` currently requests draft rows only for `isRelation`.
  Include `isWikilinkTask` on Open fetches. This also covers chip refetches, since
  `supportsClosedTaskScope` returns before the generic `isRelationshipModifier` branch.
  Preserve the cached Open pool on a round trip and the chip's original query.

**Ranges.** The caret response owns the `((` marker range. `presentPicker` can clamp the
range at the caret, and a token-start fetch can return a shorter end for an unclosed
multiword query. For draft picks use the full Bob-proven range, including any closing
`))`. Accept draft rows from a refetch only when its range matches. On mismatch retain
the original caret response's proven draft rows for that snapshot and take only vault
rows from the wider pool. Never widen a draft edit beyond the range Bob verified or let
a partial response replace a valid full one.

**Picker** (`WikilinkTaskPickerPresentation.swift`). Follow
`DependencyPickerPresentation.swift` and share the common presentation helpers.

- An `inDraft` group, titled **In this capture**, above **This note**. Share one key
  function with `wikilinkTaskKey`. Use `candidate.draftTaskRef` for `task_ref`, since
  `candidate.taskRef` decodes vault `ref`. Project siblings share the item number.
- The `↑ above` / `↓ below` badge and the matching spoken detail for VoiceOver. Use the
  draft item and position in place of the fallback “Other” status.
- Show `sase_bob#^id` in wikilink colors, or the note, `⊕` and a dim suggested ID for an
  unnamed task. `locatorMarker` in `CapturePickerView.swift` switches to `^` for any row
  with a position. Keep `#^` for named `((` rows. Render a searchable splice suggestion
  without setting `pendingBlockID`, which enables the disk-writing prompt.
- The footer reads `↩ inserts [[…]]`, or Bob's `action_summary` on a two-edit row.
- With a filter, draft rows join the one ranked list, keep their badge, and win ties. A
  leading `^` narrows to them. A miss in that filter should say “No matching tasks in
  this capture” without offering closed history. When Bob sent no draft rows, `^`
  filters as it does today.
- Disabled rows show Bob's reason, insert nothing, and never open the ID prompt.

**Accepting.** A named draft row uses the one-edit path and Bob's `cursor_after`. For an
unnamed row require both valid edits and use `draftSplice` as one native undo. Reject
stale drafts, invalid byte boundaries, overlapping or incomplete edits without inserting
even the link. Never open **Add block ID** for any draft row.

In `acceptPickerRow` the splice branch currently refuses to submit whenever
`dependencyOwner` is nil. Restrict that check to relationship modifiers, as in the
ordinary path. Wikilinks have no owner. Return, Tab and click insert. Command-Return
also submits the edited draft once. Preserve Control-Return to capture and open and
Control-Shift-Return to capture and copy.

**Preview.** `CaptureResult` puts warnings on the batch. In `CapturePanelView.swift`,
`PreviewPane.previewContent` iterates `normalizedCaptures`. In a multi-item draft, those
children lack the batch warning. Show `unresolved_block_link` once per message above the
item stack using the existing amber and VoiceOver styles and Bob's verbatim text. Avoid
duplicating it in the single-item `CapturePreviewWarningRow.leftoverRows` path. Leave
unrelated warning presentation unchanged.

**Tests.** Record fixtures from a real `bob` with both CLI phases, following
`Scripts/generate-draft-dependency-fixtures.sh`.

- Core tests cover grouping, distinct keys for project siblings, order, locator, footer,
  `^` narrowing, ties, disabled rows and an older Bob with no draft rows.
- Hosted tests replay the recording, including one undo, all accept keys and their
  actual submit, open and copy effects, stale and malformed splices, a normal vault ID
  prompt, chip reopen, cached and refetched scope changes, mid-token `((foo))` and
  multiword tokens. Check the UTF-8 transport guard and fallback after an unsupported
  flag.
- Decode real single and bulk dry runs and check each warning appears exactly once. Fix
  the route and confirm the warning disappears from the settled preview.
- Extend `CapturePickerDesignTests.testRenderWikilinkTaskCardStatesToPNG` at 620 and 760
  points in light and dark appearance. Check long titles and IDs, the selected two-edit
  footer, filtered badges and a disabled reason. Include Increase Contrast where
  supported.

**Docs.** `docs/wikilink-completion.md` (Task wikilinks), `docs/relationship-pickers.md`
(In this capture), and, where they describe these rows, `docs/pickers.md`,
`docs/keyboard.md`, and `docs/protocol.md`.

**Verify.** Run `just portable-check` and `just docs-check`. Follow the Mac repo's
`AGENTS.md` for the best-effort scratch build and test typecheck. Check picker open,
local filtering and settled preview with `Scripts/capture-perf-report`. Run
`Scripts/macos-ci-check` before landing and `Scripts/macos-ci-check --landed` after
every push, both through `/sase_monitor`. Require green macOS CI.

## Landing

The land agent, after all three phases have landed:

1. Replays the recording's draft with a `bob` built from `master` in a scratch vault
   with mentions enabled. It accepts the `sase_bob` row, types a second `((` after the
   link, then accepts the unnamed row. It captures and confirms that both links resolve
   and both targets list the mention. Then it changes the first target's route in the
   pre-capture draft on a fresh fixture, confirms one visible preview warning with the
   suggested fix and verifies that correcting the link clears it.
2. Confirms the macOS CI run for the landed Mac commit is green.
3. Applies the `decision_record` answer.
4. Records the return **before** closing the epic:

   ```bash
   sase bead return bob-cli-134 -o done -s '<one line, at most 160 characters>' \
     -v '<how Bryan checks it, at most 240 characters>' -e <commit SHA or SASE ref>
   ```

   A good check line: type two tasks in the capture panel, type `((` in one, pick the
   other under In this capture, then press Command-Z once.

5. Closes the task bead with `sase bead close bob-cli-134 --note "<what was verified>"`.
   The epic's own close does not replace the return or this close.

> [!decision] decision_record Use `/sase_memory_write` to add the
> `decisions:draft-task-links-are-plain` strand. Its claim: a `((` pick of a
> same-capture task inserts an ordinary block link that Bob proves at pick time and
> re-checks at capture time, with no draft-only link token.

> [!decision] decision_record = no Write no memory. The docs carry the behavior.

## Governing decisions

- `decisions:same-capture-dependencies` — the row shape, the one-undo splice, and
  storing only ordinary links. This plan extends the picker to `((` and changes none of
  it.
- `decisions:mac-capture-is-a-thin-client` — the app renders and splices Bob's answer.
- `decisions:capture-keystrokes-have-latency-budgets` — Mac p95 at most 100 ms for
  picker open, 16 ms for local filtering and 150 ms from last edit to settled preview.
- `decisions:notebook-routes-write-notes` — notebook routes cannot supply task rows.
- `decisions:task-pickers-toggle-closed-with-cmd-x` — draft rows stay out of Closed.
- `decisions:capture-sigils-say-where-what-how` — no new sigil or token.
- `decisions:bob-cli-releases-ride-a-daily-train` — additive change, no version edits.

## Out of scope

- Draft rows in `[[` note, heading, or block completion.
- Links to notes or records that this capture creates and that are not tasks.
- Underlining a draft link's target in the editor when the caret rests on it.
- Shrinking the `((` completion payload (`bob-cli-12i`).
