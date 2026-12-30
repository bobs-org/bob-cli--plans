---
tier: epic
title: Obsidian's task marks in the capture panel
goal: "Show the robot, state, machine and other fast Obsidian marks on capture panel
  task rows. Bob decides the marks and the app draws them. Keep capture within budget
  and make every new daily Task Link mark an explicit choice for the panel.

  "
phases:
  - id: core
    title: Task marks in bob and in the agenda JSON
    depends_on: []
    size: medium
    description:
      "core: write the marks contract, catalog, and vectors, build the one module in bob
      that computes a task's marks, and add them to the agenda JSON."
  - id: previews
    title: Marks in capture previews
    depends_on:
      - core
    size: medium
    description:
      "previews: add marks to ledger rows, task cards, task blocks, new tasks, and
      offers in the capture dry run, within the preview budget."
  - id: pickers
    title: Marks on picker and similar-task rows
    depends_on:
      - core
    size: medium
    description:
      "pickers: add agent marks to capture-complete and capture-related task rows from
      cached facts, with no extra task note reads per row."
  - id: mac_agenda
    title: Robot, mark view, and agenda in the Mac app
    depends_on:
      - core
    size: medium
    description:
      "mac_agenda: decode marks, draw the robot and the shared mark view, and show them
      on every agenda task row."
  - id: parity
    title: Keep Obsidian, bob, and the app in step
    depends_on:
      - core
    size: small
    description:
      "parity: run bob's vectors through the Obsidian plugin, fail its tests when a new
      link mark is not in the catalog, and write the decision record if approved."
  - id: mac_previews
    title: Marks in the app's previews
    depends_on:
      - previews
      - mac_agenda
    size: medium
    description:
      "mac_previews: draw marks around the link on Pomodoro block rows and after the
      title on preview cards, task blocks, and offers."
  - id: mac_pickers
    title: Marks in the app's pickers
    depends_on:
      - pickers
      - mac_agenda
    size: medium
    description:
      "mac_pickers: draw agent marks on picker rows and similar tasks, and keep agent
      names searchable."
  - id: planning_marks
    title: Unblocked and frees marks in bob walks
    depends_on:
      - parity
    size: medium
    description:
      "planning_marks: compute both marks from the walks snapshot and verify them
      against the plugin."
  - id: mac_planning_marks
    title: Planning marks on the agenda
    depends_on:
      - planning_marks
      - mac_agenda
    size: small
    description:
      "mac_planning_marks: merge same-day walks marks into the matching agenda rows
      without delaying the agenda."
decisions:
  record_direction:
    ask:
      Add a decision record that the capture panel leans toward Obsidian's task marks?
    default: false
    memory:
      - decisions:capture-leans-toward-obsidian-marks
    answer: true
proposed_by: bbugyi200.apollo.bob-cli-1ax--review
proposed_with: codex/gpt-6.3-astra
parent_bead: bob-cli-1ax
decided_by: reviewer
decided_via: telegram
create_time: 2026-12-29 23:10:04
status: wip
---

- **PROMPT:**
  [prompts/202612/capture_panel_task_marks.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/capture_panel_task_marks.md)

# Plan: Obsidian's task marks in the capture panel

## The problem

Obsidian shows which agent has a task, how it is doing and where it runs. Close and
start cards drop the agent link. Pomodoro blocks show a bare `[[bob#^fix]]`. Agenda
titles can leak the raw link (`🤖 bob-cli-1ax`). Today each new mark takes a separate
request, as in the deferred list in `docs/frees-marks.md`.

## What Bryan will see

In the agenda, marks follow the title, where the TODO pill already sits.

```text
BUILD                                                         2205–2230 · 25m
 1 ◐ Start showing little robot heads in the capture panel!  [robot •] @apollo
 2 ◐ Start allowing 0-length pomodoros                       [robot ✓] @athena
 3 ○ Better Roost  TODO 3
 4 ○ Add a new macro for Google Keep notes                   @apollo
```

Row 1's agent is working on apollo. Row 2's green robot means ready for review. Row 4 is
armed for apollo and has no agent yet. The brackets stand for drawn glyphs.

A preview shows how the ledger will look after Return.

```text
+ - [ ] () — BUILD
+     - ◐ [[bob#^little-robot-cpan-icons]] [robot •] @apollo
+     - [[dev#^roost]] TODO 3
+     - [[love#^lunch]] (off)
```

## Design

### One rule

**A row about one task wears that task's marks, in Obsidian's order.** Skip ambiguous or
unresolved links. Leave prose alone. Apply the gates for each mark separately.

- **Cards** (close, start, toggle, link, complete) show the task just before that
  operation. A task about to finish still has its robot.
- **Ledger rows, task blocks and new tasks** show the final staged note. A task the
  draft finishes has no robot there.

### Bob decides, the app draws

Each row can carry an ordered `marks` list.

```json
{
  "marks": [
    {
      "kind": "agent",
      "place": "after",
      "order": 40,
      "glyph": "robot",
      "badge": "dot",
      "text": "@apollo",
      "hue": "orange",
      "label": "bob-cli-1ax · Running on apollo · since 22:31",
      "then": {
        "at": "2026-12-29T22:58:00.001-05:00",
        "badge": "dashed",
        "label": "bob-cli-1ax · Checking apollo · last seen 22:33"
      }
    },
    {
      "kind": "todo",
      "place": "after",
      "order": 50,
      "text": "TODO 3",
      "style": "todo",
      "label": "3 TODOs"
    }
  ]
}
```

| Field                | Meaning                                                                                  |
| -------------------- | ---------------------------------------------------------------------------------------- |
| `kind`, `order`      | Catalog name and numeric draw order, shared across reports                               |
| `place`              | `before` or `after` the link. Title rows put all marks after the title                   |
| `glyph`, `badge`     | App-drawn glyph and corner pip                                                           |
| `symbol`             | SF Symbol fallback for an unknown glyph                                                  |
| `text`, `hue`        | Short text and its MACHINE menu color                                                    |
| `text_warning`       | When true, use amber text with a dotted underline for an unknown machine                 |
| `tone`, `badge_tone` | `accent`, `good`, `warn` or `bad`. Default is quiet. The pip inherits the glyph tone     |
| `style`              | `pill`, `dashed`, `todo` or `todo_armed`. Default is plain                               |
| `label`              | Required hover and VoiceOver text. Use clock times so unchanged rows stay byte-identical |
| `then`               | At RFC 3339 `at`, replace only the supplied `badge`, `tone` and `label`                  |

New kinds can use existing drawing fields without an app release. Fall back from glyph
to symbol to text. Skip undrawable marks. Omit empty lists, keep schema versions and
legacy `todo`. Show and speak the old pill only if no usable `todo` mark replaces it.
Keep inline `todo_marks` and the agenda's existing event time chip.

### The agent mark

Follow bob-plugins' `docs/agent-chips.md`. Only open `#task` lines qualify. Ignore
missing, damaged, superseded (`next`), settled and unknown runs. In priority order, the
last link wins within each group.

| Group | State                                        | Robot                      | Pip           |
| ----- | -------------------------------------------- | -------------------------- | ------------- |
| 1     | `needs_you`                                  | accent, 14% accent capsule | `ask`         |
| 2     | `failed`                                     | red                        | `cross`       |
| 3     | `review`                                     | green                      | `check`       |
| 3     | `review_thin` or review with a missed change | green                      | amber `check` |
| 4     | `held`                                       | quiet                      | `ring`        |
| 5     | `claimed`, `queued`                          | quiet                      | `ring`        |
| 5     | `running`                                    | quiet                      | `dot`         |
| 5     | `running` but Checking                       | quiet                      | `dashed`      |

Checking means `observed_at` is over 25 minutes old, unreadable or over 5 minutes ahead.
An absent sighting stays Working. Set `then.at` for the first millisecond past 25
minutes on a fresh sighting.

Dispatch uses `dispatch_host` or the default. Manual binds show only a configured
`host`. Resolve aliases. A winning run beats a request even without a machine. Otherwise
an armed `#agent` shows just its requested or default `@machine`. An invalid recipe
suppresses the request. Invalid machine settings suppress tags only. Labels name the
winner, count any other active runs and mention re-arming. Omit click hints.

### Which marks go where

This table becomes the catalog file. `parity` makes the tests enforce it.

| Mark                              | Agenda                         | Previews             | Pickers                     |
| --------------------------------- | ------------------------------ | -------------------- | --------------------------- |
| Event time                        | existing chip                  | ledger rows          | no                          |
| `#TYPE` disagreement or composite | later                          | later                | no                          |
| ◐ in progress                     | existing status                | ledger rows          | existing status             |
| Agent and machine                 | yes                            | yes                  | yes                         |
| TODO pill                         | yes                            | yes                  | later, needs a cached count |
| 🔓 unblocked, 🔑 frees            | yes                            | no, whole-vault cost | no                          |
| ⏭ keep-moving                    | later, needs successor planner | no                   | no                          |
| Off-clock chip                    | yes                            | ledger rows          | no                          |

Marks are display-only. One-off confirmation cards (email close, transfer, merge, TODO
question) and folded one-line Pomodoro groups keep today's look.

### Speed

Compare warm release builds on identical inputs. Use 20 runs so p95 differs in rank from
the maximum. Record p95, bytes and row counts in `docs/develop/capture-performance.md`.
Include marked rows, a close and an unmarked control. Use `scripts/dev/bench_capture`
for Bob and `Scripts/capture-perf-report` for app timing. Athena gives a floor. Mac
budgets apply on the Mac. A missed budget or a p95 regression over 20% blocks landing
under decisions:capture-keystrokes-have-latency-budgets.

| Lane          | Added work                                                                       | Check                                                                                      |
| ------------- | -------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| Agenda        | One read per distinct agent or uncached clock-policy note                        | New `agenda` lane                                                                          |
| Preview       | At most one extra read per distinct target, clock-policy or agent note per batch | `dry-run-link`, `dry-run-start`, `dry-run-note-edit`. Last edit to settled preview ≤150 ms |
| Pickers       | Use warm facts for unchanged notes                                               | Affected `complete-*`, first paint ≤100 ms, filter ≤16 ms, opt-in open-first <300 KB       |
| Similar tasks | Enrich final matches only                                                        | `capture-related` ≤50 ms                                                                   |
| Walks         | Index existing snapshot once                                                     | Time `bob walks --format json`                                                             |

The runbook's 39.9 ms is the median for a **whole preview** for a 1,014-line note edit
on athena. Group IDs by note. Reuse scans or batch the Markdown-aware lookup in
`note_tasks::unique_capture_task_line` into one pass. Count duplicate anchors, skip
fenced examples and reuse the note structure for recipes and TODOs.

### Governing decisions

- Bob owns meaning and byte ranges per decisions:mac-capture-is-a-thin-client.
- Keep refreshes independent per decisions:idle-capture-shows-ledger-agenda,
  decisions:idle-capture-mirrors-walk-attention and
  decisions:hidden-walk-marks-refresh-on-show.
- Follow decisions:machine-owns-agent-request and decisions:machine-is-known-by-its-row.
  Only direct recipes count under decisions:task-owned-sase-blocks and
  decisions:agent-log-keeps-earlier-runs.
- Preserve decisions:review-is-read-from-the-agent and
  decisions:agent-walk-counts-waiting-tasks. A run awaiting redo can still have a robot
  but never counts in `a`. Use decisions:task-text-stays-live-on-its-bead for missed
  changes.
- Use decisions:task-block-anatomy for subtask rows,
  decisions:task-todos-ask-but-never-block for counts and
  decisions:off-clock-note-defaults-filter-by-task-type for clocks.
- Preserve decisions:task-pickers-toggle-closed-with-cmd-x and
  decisions:similar-tasks-are-a-settled-heads-up.

## Phases

Document capture JSON in `docs/capture.md` and walks JSON in `docs/walks.md`. Run
`sase tool run check` in bob-cli. Follow linked repos' `AGENTS.md`, including plugin
tests and sync. Mac phases run `just portable-check`, `just docs-check`, a scratch build
and typecheck when the Mac is awake and, through `/sase_monitor`, both
`Scripts/macos-ci-check` before landing and `Scripts/macos-ci-check --landed` after each
push. Record leftovers as `PROPOSED FOLLOW-UP:` notes on the phase bead.

### core

Repository: bob-cli.

1. Add "In the capture panel" to `docs/task-link-marks.md` with the rule, fields and
   tables. Document agenda `marks` beside `todo`.
2. Add two shared fixtures under `tests/fixtures/task_link_marks/`.
   - `catalog.json` listing daily Task Link marks in draw order, their plugin renderers
     and `drawn`, `later` or `no` per surface. Require a reason for each deferral or
     omission.
   - `vectors.json` with note texts, config, clock, winning state and expected drawing
     fields. Cover the shared TR, TP and TM cases from bob-plugins'
     `docs/agent-chips.md`, the exact time boundaries, aliases, missed changes and
     pending redo.
3. Build `src/native/task_link_marks`. Cache facts per task **and note version**, then
   apply the surface and ledger row rules. Test kinds and order against the catalog.
   - Extend `AgentNotes` in `walks/agents.rs` with `origin`, `host`, `dispatch_host`,
     `observed_at`, `reason` and missed-change facts. Keep the `a` and REVIEW rules
     intact.
   - Use `MachineRouting`, `agents.machines`, `effective_clock` and `NoteTodos`. A
     failed lookup omits only the affected mark.
4. Add `marks` to resolved items, visible subtask lines and Later today rows in
   `bob capture-pomodoros --tasks`. Strip agent links only from display titles,
   including `build_one_line`. Use `clean_title` on raw bodies and `strip_agent_links`
   on cleaned descriptions. Compute `todo_marks` against the cleaned text. Test
   multibyte titles.
5. Keep `each_note_reads_once_per_filter_mode` at 8 task reads. Count agent reads
   separately with `AgentNotes::reading_with`. Expect one attempt per distinct valid
   path, even for shared or missing notes. Count inherited clock reads separately. Add
   the `agenda` lane to `scripts/dev/bench_capture`.

Cover every state in `agenda-task-marks.json` and compare today's machines on the real
vault.

### previews

Repository: bob-cli.

1. On dedicated `pomodoro_blocks[].lines[]` Task Links send `marks` with `link_range`, a
   half-open UTF-8 byte pair in `text`. Include surrounding `~~`. Exclude `🍅` and the
   trailing ` #`. Skip removed rows, embeds, prose and deeper bullets. Test aliases and
   same-note links.
   - ◐ requires an unstruck link under today's open Pomodoro and a `[/]` task. Event
     times and off-clock chips also apply to struck links and closed sessions. Follow
     `docs/event-link-times.md` and `docs/off-clock-link-chips.md`.
   - A link pill says `TODO N`. Reserve `⚠` for the armed task itself.
2. Capture pre-change facts before each close, start, toggle, link or completion mutates
   the task. Attach marks to those card rows, project links, unblocked rows and offers.
3. After moves and settle, use final staged text for ledger rows, `task_blocks` and
   `preview_rows`. Cover the item-level `task_line` fallback when a new task has no
   rows. Follow `todo_rows.rs` for placement and deduplication. Reuse batch reads and
   consult disk only for untouched notes. Keep marks out of writes and confirmation
   digests.
4. Test a close where the card keeps its robot, a completed task loses it and a carried
   task keeps it. A new `#agent` task shows its machine immediately. Preserve offer
   choices under decisions:unblocked-tasks-are-offered.
5. Extend `capture/tests/preview_context.rs`. A plain draft still does no snapshot read.
   No relevant rows means no extra reads. Repeat N then 4N links with the same target
   and agent notes. Mark reads and structural scan counts must stay flat.

### pickers

Repository: bob-cli.

1. Read `bob-cli-1aq` first. Preserve its search fields, row identity, replacements and
   ranking inputs when stripping agent links from display titles.
2. Add agent marks to `capture-complete` task rows (link, active, complete, dependency,
   blocked, relation, wikilink, parent, project move and Go To) and `capture-related`.
3. Cache agent links and request facts in `dependency-task-facts` and other affected
   caches. Bump their schemas. Reuse live lines where available. For returned open tasks
   only, share validated agent facts by path and file fingerprint. Resolve machines and
   time-sensitive pips at response time.
4. Count extra body opens. Expect zero on unchanged warm inputs, one per distinct
   changed agent note at most. Change only the agent note in a fixture and verify both
   replies refresh. Test shared agents, closed rows, warm versus cold output and sparse
   payloads.

### mac_agenda

Repository: bob-mac-capture.

1. Decode `marks` in `CaptureCore`. Test old Bob, an unknown kind and a malformed mark
   between two good ones. Keep the row, both good marks and exactly one TODO pill.
2. **Draw.** Add one `TaskMarksView` that every surface shares.
   - The robot is a `Shape` with the geometry of `--bob-task-link-agent-glyph` and its
     pips in bob-plugins' `styles.css`. Use a 20 × 16 box with the pip in a round notch
     at the lower right. It fills a 1.25 × 1 em box in every state, so a state change
     moves nothing.
   - `@machine` is semibold at 0.8 em, 2 pt after the robot, in `taskTagInk(hue:)`.
     Marks are 5 pt apart.
   - Marks never add height, never animate, and are never selected or copied. The title
     wraps or truncates first. When space is still short, the agent mark drops its text
     and keeps the robot. An armed task keeps `@machine`, because it is all there is.
   - Glyphs keep 3:1 contrast and text 4.5:1, in light, dark, and increased contrast.
3. Put marks where the TODO pill is on full, one-line, duplicate and Later today rows,
   and after subtask titles. Include them in measurement keys. In `CapturePanelModel`,
   preserve `agendaExpanded` across mark-only updates. Test ordinary resets and folds.
4. Use one visible-panel timer for the next future `then.at`. Recheck on show, wake,
   clock change and snapshot replacement. Test with a fake clock. Keep existing refresh
   triggers and add no Bob calls.
5. Use each `label` as help and in the row's VoiceOver label.
6. Record a fixture from Bob. Inspect light, dark, narrow and increased-contrast renders
   of every state beside Obsidian. Document the marks in `docs/idle-agenda.md`.

### parity

Repositories: bob-plugins, and bob-cli for the record.

1. Copy both fixtures byte for byte using the existing canonical-copy check. Run
   resolution cases through the plugin resolver and state cases through
   `taskLinkAgentMarkModel`. Compare winner, state, pip, tones, machine and color. Allow
   elapsed times in Obsidian tooltips.
2. Discover daily Task Link widgets from `src/fragments.json` and their source, then
   compare with the catalog. Test that injecting an unlisted provider fails with
   instructions to classify the mark on each surface. Test combined draw order too.
3. Update only the Mac entry under "Deferred" in `docs/agent-chips.md`.

> [!decision] record_direction **I recommend yes.** The default stays off because Bryan
> asked to consider a record. The test catches new marks in Obsidian. A roster entry
> also reaches planners adding new panel surfaces. The record gives them a starting
> point.
>
> 1. When Obsidian shows something beside a link to a task, start from the idea that the
>    capture panel shows it too, with the same meaning, order and shape.
> 2. Bob computes it and sends it in `marks`. The app only draws.
> 3. Leaving it out is fine when it would cost a keystroke lane its budget, crowd the
>    row, or mean nothing there. Say why in the catalog.
>
> It names the cost (each mark has a second home and a catalog line) and what would
> reopen it (marks crowd the rows, or the app stops being a thin client). It is the new
> strand `decisions:capture-leans-toward-obsidian-marks`, written with
> `/sase_memory_write` after the core commit exists to cite.

> [!decision] record_direction = no Write no record. The catalog and its test stand
> alone.

### mac_previews

Repository: bob-mac-capture.

1. Pass marks through `CapturePomodoroBlockPresentation` to `BlockDiffCard`. Place
   `before` and `after` marks around the link. Shift `link_range` by the UTF-8 bytes of
   stripped indentation. Split at valid character boundaries only. Test `🍅`, strikes
   and trailing ` #`. Invalid ranges leave the row unchanged. Keep copy and diff text
   exact.
2. **Cards.** Draw marks after the title on close, start, toggle, link, complete,
   project link, and offer rows. The locator on the right gives way first, as it does
   now.
3. Show marks beside task titles in blocks, new rows and the `task_line` fallback.
4. Today's lock, link, and forward badges on offered rows stay, ahead of the marks.
5. Include marks in each spoken summary. Inspect renders as in `mac_agenda`, including a
   close preview with two agents like the screenshot on `bob-cli-1ax`. Update
   `docs/capture-previews.md`.

### mac_pickers

Repository: bob-mac-capture.

1. Draw the agent mark after the title on picker rows and in the similar-tasks band. The
   row heights of 34 pt and 22 pt do not change.
2. Read `bob-cli-1aq` before changing search. Index agent labels once per snapshot,
   below title matches. Test that filtering by agent still finds the task and preserves
   selection, scope and insertion. Keep similar-task scores and actions unchanged.
3. Measure first paint and local filtering with the largest recorded payload. Update
   `docs/task-pickers.md`.

### planning_marks

Repositories: bob-cli and bob-plugins.

1. Add optional top-level `link_marks` to `bob walks`. Keep `walks` unchanged. Emit
   `{ledger_line, path, block_id, marks}` for eligible links in today's saved ledger.
   Match the agenda's 1-based line and exact vault-relative `relative_target`. Start
   with decisions:today-is-read-from-the-ledger and exclude embeds for these marks.
2. Carry the Tasks engine's ID, dependency IDs and done date through `RichTask`, which
   omits them today. Index `Snapshot.all` once, including done tasks. Read the ledger
   from `file_contents`. Follow decisions:task-deps-are-depends-on-links.
3. Add 🔓 and 🔑 to the shared vectors and refresh the plugin copy. Test both engines
   against `139-unblocked-glyph.js` and `docs/frees-marks.md` (FL and FC). Verify a
   prerequisite done today and a last blocker separately and together. Update
   `docs/frees-marks.md`. Keep ⏭ deferred and record the measured cost of the successor
   planner in a `PROPOSED FOLLOW-UP:` note.

### mac_planning_marks

Repository: bob-mac-capture.

1. Decode `link_marks` independently in `WalkAttentionSnapshot`. Merge by day, ledger
   line, path and block ID, sorted by Bob's `order`. Paint the agenda without waiting.
2. Test a plain link and an embed to the same task, repeated links, a moved row,
   wrong-day data and a missing or malformed list. Preserve the agenda's own marks,
   folds and the store's last-good same-day behavior. Update `docs/idle-agenda.md`.

## Finishing

The land agent checks the agenda, close preview and picker against the same running,
needs-you and review cases. Use real data read-only and fixtures for missing states.
Report any unavailable Mac measurements as unverified. Previews keep their snapshot
until the next edit, apart from timed changes Bob supplied.

This epic is sponsored by the Bob bead `bob-cli-1ax`. Before closing the epic, the land
agent records that bead's return:

```bash
sase bead return bob-cli-1ax -o done \
  -s '<what the capture panel now shows>' \
  -v '<open the panel on an empty draft, then preview a close with an agent on a task>' \
  -e <commit SHA>
```

Then `bob-cli-1ax` is closed with a note that says what was verified. No phase edits
vault files.
