---
tier: tale
size: medium
title: Finish same-capture dependency gaps and land bob-cli-11x
goal:
  "Draft references work for every task the epic promised: an ID anywhere at the end of
  a task's line, and existing tasks as targets and owners. Previews show the final
  state, a draft makes one vault scan, Mac rows name their owning task, and epic
  bob-cli-11x is closed."
proposed_by: bbugyi200.athena.bob-cli-11x.land
proposed_with: claude/opus
bead: bob-cli-11x
status: done
---

- **PARENT:**
  [202612/same_capture_dependencies.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/same_capture_dependencies.md)
- **BEAD:**
  [bob-cli-11x](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-11x/README.md)
- **AGENTS:**
  - [bbugyi200.athena.bob-cli-11x.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-11x.land.md)
- **COMMITS:**
  - [73bb5e6](https://github.com/bobs-org/bob-mac-capture/commit/73bb5e6f0bb946e6af78f043ccc6ec8ee51bb463)
    — feat(capture): name the task that owns each relationship row of a project

# Finish same-capture dependency gaps and land `bob-cli-11x`

Epic `bob-cli-11x` (`plan:202612/same_capture_dependencies.md`) lets one capture link
the tasks it creates: `&-` for the previous task and `&^id` for a named one, plus the
`*`, `~`, and `~~` forms. All its phases landed. The landing review found the gaps
below, in bob-cli `2bd48e365` and bob-mac-capture `64eb0e17`. This tale fixes them and
closes the epic. Read the epic bead's final landing note first.

Governing decisions: `decisions:same-capture-dependencies`,
`decisions:task-deps-are-depends-on-links`,
`decisions:capture-star-blocks-existing-tasks`, `decisions:fresh-confirms-at-birth`,
`decisions:capture-keystrokes-have-latency-budgets`, and
`decisions:mac-capture-is-a-thin-client`.

## Rules

- The epic's reviewer decisions are final. Do not ask them again.
- The vault format does not change. JSON changes are additive. The grammar revision
  stays 54, because item 1 makes grammar 53 do what its docs already say.
- Do not edit memory notes, `Cargo.toml` versions, or `CHANGELOG.md`. Never touch
  `~/bob`; test in scratch vaults.
- Line numbers below are approximate. Find the named function.

## bob-cli changes

### 1. Recognise a trailing `^id` before modifiers

A standalone blank-line task (no inline `@route`) can end its text with `^id`. Today
that works only when `^id` is the last word of the whole item.

| Draft                                                              | Today                                      | Wanted         |
| ------------------------------------------------------------------ | ------------------------------------------ | -------------- |
| `Ship Mac Capture draft picker ^mac ~-\|"starts after"`            | `^mac` stays in the title                  | Named `^mac`   |
| `Go ^go ~home:milk`                                                | `^go` stays in the title, second ID minted | Named `^go`    |
| `Go &home:milk ^go`                                                | Saved as `^go-2`; JSON says `go`           | Saved as `^go` |
| `Go ^go` with child bullets, `%p1`, `#type` or `%sase: …` after it | Not recognised                             | Named `^go`    |

- **Cause 1.** `standalone_caret_id` (`capture_language/draft_refs.rs`, ~930) takes the
  last whitespace token of the item's whole raw text and needs the body to end with it.
  Look only at the parent line, and use the body's trailing token together with the
  line's existing token spans. `strip_trailing_task_id`
  (`capture_language/project_tasks.rs`, ~240) is the list-bullet rule to match: the ID
  may sit anywhere in the trailing run of markers.
- **Cause 2.** Phase two in `capture_language/draft.rs` (~1989) sets the kind to
  `TaskWithBlockId` but leaves `parsed.dependency_target.block_id` unset. The planner
  then mints `go-2`, because `go` is already reserved. Set both.
- `capture_language/editor_parse.rs` `attach_standalone_caret_ids` (~2153) shares the
  function. The editor and the planner must agree on every row above.
- **Keep:** `\^id`, a lone `^`, and an invalid ID stay prose; `^prj` still refuses;
  never read inside a `%sase:` payload; items with an inline `@route` do not change.
- `capture_complete/draft_candidates.rs` disables rows whose target is a standalone task
  with child bullets, because it could not take an ID. Those rows become enabled. The
  suggested ID goes at the end of the target's parent line, never after a child bullet.

### 2. Let existing tasks be targets and owners

The epic plan says a single-target existing-task item (`@route+id`, `^route:id`) has one
identity, "so it may hold `&-` or be its target". Both of these refuse today with
"staged identity cannot be proven":

```text
@home+x a note          @home+milk &^nn

Later @home &-          New one @home^nn
```

- **Record the identity.** The batch loop in `capture/plan.rs` (~1267) adds an entry to
  `DraftIdentities` only for newborn tasks. Also add one for single-target
  `task_dependency`, `sub_bullet`, `pomodoro_link`, and `task_toggle` results, marked as
  existing. Fan-out items stay out.
- **Keep the two kinds apart.** Check every reader of `DraftIdentities`. Existing
  entries must not reach `mark_draft_identities_in_summaries`,
  `refresh_settled_created_task_previews`, or any freshness or newborn shortcut.
  `in_draft` keeps meaning "this capture creates that task". Moves must still update
  both kinds through `rebind_moved_draft_identities`.
- **Forward edges.** `write_forward_edges` (~2540) always uses `star_new_blocker()` and
  `RelationOwnerKind::Staged`. For an existing owner use `star_existing_owner()` and
  `RelationOwnerKind::Existing`, as the backward path does. A cycle that runs through
  the vault must still refuse before any write.
- **Settled card.** An existing owner's card shows the status it ends with, for example
  `[ ] → [?] Buy milk`, when only Pass 2 changed it.
- **Error code.** `draft_identity_missing` (`capture/project_rows.rs`, ~373) should now
  be unreachable from valid drafts. Give it the code `local_ref_unproven` and document
  it.
- **Picker.** `is_targetable` (`capture_complete/draft_candidates.rs`, ~133) needs a
  non-empty body, so `@home+milk &` and `^home:x` neither open an **In this capture**
  group nor appear in one. Allow an empty body for existing-task modes and use the typed
  locator (`home:milk`) as the row's text. Use the same text for `resolved_text` and
  cycle messages. Do no vault reads for it.

### 3. Settle earlier preview cards completely

`refresh_settled_created_task_previews` (~2806) only ever inserts a DEPENDS ON row.

- **Stale rows.** `- A ^a &home:milk` then `- B *^a` shows two DEPENDS ON rows on A's
  card: the final one and the old one. A later dependency drop also leaves the old row.
  Replace the managed DEPENDS ON row with the final staged line, and remove it when the
  file no longer has one.
- **Missing BLOCKS row.** After `- A ^a` then `- B &^a`, A's card says nothing about the
  `🧱 **BLOCKS:**` line it gained. Add that line when it holds a link the item did not
  write itself. A task whose only blocked tasks come from its own `*` keeps today's
  card: its `🧱` line already says so, and ordinary single captures must not change.
- Leave every other row in place and in order. This applies to the terminal and to JSON
  `preview_rows`.

### 4. Say when the blocked task is in this capture

On a `blocked_task` update, `prerequisites[].in_draft` describes the item itself, so
nothing says whether the _blocked_ task is new. Add optional `dependent_in_draft` and
`dependent_draft_item` to `DependencyUpdateJson` (`capture/output.rs`, ~2199). Set them
in `mark_draft_identities_in_summaries` and omit them when false. In the terminal, print
`🧱 blocks "A" · this capture  [ ] → [?] Blocked` in place of the note and ID, as the
`⛓` line does.

### 5. Report the title as `resolved_span`

For an unnamed `&-` target, `resolved_span` covers the whole line, but the docs promise
the title. `capture_language/editor_parse.rs` (~1979) uses the item's start and end. Use
`line_title_range`, which already serves project headers and rows. List bullets need
`classify_authored_line`, as in `locate_draft_rows`. The Mac app already underlines
whatever range it receives.

### 6. Scan the vault once per capture (`bob-cli-12j`)

`DependencyGraph::build` (`capture/dependencies.rs`, ~1908) reads each note once, but
`over_notes` rescans every note for every edge, at about 20 ms each on 274 notes.

- Cache what comes from one note's bytes: its tasks, their status and schedule, and
  their unresolved links. Reuse a staged note's entry while its text is unchanged.
- Recompute whatever spans notes on each build: link resolution, whether a target
  exists, and project blocking. A note created earlier in the draft can change how links
  resolve.
- The resulting graph must equal today's. Test that against a fresh build, including
  after a note is created, changed, and moved within one draft.
- Add a counter guard: a batch with K vault edges scans each unstaged note once, for K =
  2 and K = 8, and the count grows linearly from N to 4N notes.
  `dependency_graph_counted` shows the pattern.

### 7. Docs

Read `sase memory read docs.md` first.

- `docs/capture.md`, the trailing `^id` paragraph (~2536): remove "parses today and
  refuses at capture time until the planner phases land", and say the ID may come before
  or after modifiers.
- `docs/capture.md`, "Dependencies within one capture" (~4482): the forward-blocked
  `:next` task is saved Blocked (`[?]`), not "born Next". Add existing tasks as targets
  and owners, and `local_ref_unproven`.
- `docs/capture.md` (~9408): the grammar revision is 54, not 53.
- `docs/reference/json-capture.md`: the two new fields, the title span, and the settled
  BLOCKS row.

## bob-mac-capture change

Open the repo with `/sase_repo` and follow its `AGENTS.md`.

A new project can carry relationship rows for several tasks, but the preview does not
say which task owns each one. In
`Sources/CaptureCore/CaptureRelationshipPresentation.swift`:

- When `capture.projectNote` is set, name the owner in each `⛓`, `🧱`, and `🪢` row,
  with the wording of Bob's terminal preview (`ProjectLineOwners` in bob-cli's
  `src/native/capture/output.rs`): `⛓ “Book hotel” depends on · …`. Add the owner's
  `^id` when two owners share a title. The owner is `dependent_text` for `⛓`,
  `prerequisites[0]` for `🧱`, and for `🪢` the source of `~` or the target of `~~`.
  Other captures keep their current text.
- Decode `dependent_in_draft` with `decodeIfPresent` and use it for the `🧱` row's
  `this capture` pill. Remove the `batch` matching that stood in for it. With an older
  Bob the `🧱` row just has no pill.
- Extend `Scripts/generate-draft-dependency-fixtures.sh` with a two-owner project
  preview, regenerate with `BOB_BIN` set to the new bob, and update
  `CaptureDraftDependencyTests` and `CaptureRelationshipPresentationTests`.
- Update `docs/capture-previews.md` ("Relationship rows").

## Tests

Extend the existing suites: `capture_language/tests/draft_refs.rs`,
`capture/tests/draft_backward.rs`, `capture/tests/draft_forward.rs`,
`capture_complete/tests/draft_candidates.rs`, and `tests/cli/capture/draft_refs.rs`.

- **Item 1:** every row of its table through `capture-parse` and `bob capture`, plus
  each case under "Keep". One picker test accepts a row whose target has child bullets.
- **Item 2:** `&`, `*`, `~`, and `~~`, backward and forward, with an existing task on
  each side. Each accepted draft writes the same bytes as its explicit-locator form.
  Each refusal leaves every file unchanged.
- **Item 3:** for a matrix of small drafts, a card's DEPENDS ON row equals the committed
  line. Include a later drop and the BLOCKS row.
- **Item 4:** `*` onto a draft task and onto a vault task, in JSON and the terminal.
- **Item 5:** `resolved_span` for a blank-line task, a list bullet, and a line with
  modifiers.
- **Missing from phase `born-together`** (its commit `c3725ff3` added no tests): a task
  born in the draft is not stamped `[fresh::]` by a later `*` (`bob-cli-11v`) or by a
  same-batch dependency drop; `%f` and `%f0` on its own line still stamp it.

## Latency

| Lane                                 | Budget | Expected change                            |
| ------------------------------------ | ------ | ------------------------------------------ |
| `capture-parse`                      | 25 ms  | None; no file reads added                  |
| `capture-complete`                   | 100 ms | None; draft rows still read no vault files |
| `capture --dry-run`, 0–1 vault edges | 150 ms | None                                       |
| `capture --dry-run`, 8 vault edges   | 150 ms | Faster; 176 ms p95 before, on 274 notes    |

Measure release builds of the base commit and of the change: `scripts/dev/bench_capture`
with both binaries, plus the eight-edge draft described in `bob-cli-12j` on a scratch
vault. Put the table in the bob-cli commit body. A missed budget or a regression over
20% blocks landing.

## Checks

- bob-cli: `just check` and `just docs-check`. Do not run `just check-full`.
- bob-mac-capture: `just portable-check` and `just docs-check`, then
  `Scripts/macos-ci-check` before landing. If the change reaches a `BobMacCapture*`
  target, such as the `batch` argument in `CapturePanelView.swift`, also type-check a
  scratch copy on the mac.
- Use `/sase_monitor` for long commands. Format only the Swift lines you change.

## Close the epic (final step)

Do this in the same turn as the final code. It does not wait for this work's own commit,
push, or CI run. Follow-up triage is already recorded on the epic, so do not repeat it.

1. Close the graph bug:
   `sase bead close bob-cli-12j --note "<scan counts and before/after timings>"`.
2. Run `sase bead epic-symbols bob-cli-11x`. It listed nothing at review time. Resolve
   any entry that has appeared, or re-key it to a bead that is still open and needs it.
3. Run `sase bead close bob-cli-11x --note "<what you verified, per item above>"`. Never
   use `--force`. If the close is refused, fix the cause and close again.
4. Run `just symvision` if the recipe exists. The justfile had none at review time; if
   that is still so, say it in the final report.
5. Set `status: done` in the frontmatter of `plan:202612/same_capture_dependencies.md`,
   at the PLAN path that `sase bead read bob-cli-11x` prints.

The epic has no parent bead, so nothing else needs closing. Finish through
`/sase_final`. In the final report, say that the exact-SHA macOS run still has to be
watched after the push.
