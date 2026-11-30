---
tier: tale
title: "Capture `%o`: tag a new task off-clock"
goal:
  "`%o` at either edge of a line that creates a new task writes the canonical `#off`
  after that task's text, byte-identical to a typed trailing `#off`, refuses everywhere
  else with teaching copy, and is offered by the `%` menu on the CLI, in shell
  completion, and in Bob Mac Capture."
size: medium
decisions:
  project_capture:
    ask:
      Should `%o` on a new-project capture (`@route^id@`, `@route:id@`) tag tasks with
      `#off` instead of refusing?
    choices:
      refuse:
        "Refuse in new-project captures and teach the note's `offclock: true`; liftable
        later, non-breaking"
      lines:
        "Tag line by line: the sealed line tags only `^prj`; a `- task :id` / `^id`
        bullet tags its task"
    default: refuse
    why:
      "`%o` on a project likely means 'project off-clock', a note default; tagging
      `^prj` alone won't"
    answer: refuse
  memory_decision_records:
    ask:
      Record a `%o` decision and mark `decisions:capture-reserves-clock-tags` superseded
      in part?
    default: true
    memory:
      - decisions
      - decisions:capture-reserves-clock-tags
    corrects:
      'Rejected alternatives: requiring `\\#off` to create the tag, or introducing a `%`
      directive for clock selection.'
    answer: true
proposed_by: bbugyi200.apollo.gi
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-11-30 04:05:53
status: wip
---

# Plan: capture `%o` — tag a new task off-clock

Today the only way to make a captured task off-clock is to type the clock tag itself
(`Walk the dog #off`). This tale adds `%o`, a line-owned **task directive** in the `%`
"how" family. It writes the canonical `#off` tag onto the new task its own line creates,
and it shows up in the `%` menu with the other task directives. `%o` is sugar for an
edge `#off` and nothing more. It adds no new clock rule, field, or JSON contract: once
written, the tag means exactly what a typed `#off` means under
`decisions:off-clock-note-defaults-filter-by-task-type`.

Template: the s3 epic's `%f` work (commit `4904aca6`, completion `6ddb94c9`, plan
`plan:202611/capture_percent_task_directives.md`). Thread `%o` through every seam `%f`
touches, in the same way, unless this plan says otherwise.

Governing decisions: `decisions:capture-task-directives-are-line-owned`,
`decisions:fresh-confirms-at-birth`, `decisions:capture-reserves-clock-tags` (this plan
supersedes part of it, see §7), `decisions:capture-sigils-say-where-what-how`,
`decisions:off-clock-follows-tag-then-note-default`,
`decisions:off-clock-note-defaults-filter-by-task-type`,
`decisions:off-clock-pomodoros-count-apart`,
`decisions:capture-bullets-mirror-the-task-block`,
`decisions:mac-capture-is-a-thin-client`,
`decisions:bob-cli-releases-ride-a-daily-train`.

## 1. Contract

| Token | Meaning                                                                     |
| ----- | --------------------------------------------------------------------------- |
| `%o`  | Write `#off` on the new task this physical line creates. Takes no argument. |

**Where `#off` goes.** The planner adds one space and `#off` to the end of the task's
text (trailing whitespace trimmed first). That puts it before the fields bob appends
after the text: `[created::]`, priority, `[scheduled::]`, the fresh stamp, and the block
ID. A `#type` field lands exactly where it lands for a typed trailing `#off` (today
`- [ ] #task Walk the dog [type:: FIX] #off [created::…]`). It goes there no matter
which edge `%o` was typed at:

```text
bob capture 'Walk the dog %o'          → - [ ] #task Walk the dog #off [created::2026-11-30]
bob capture '%o Lunch @love^lunch %s2' → - [?] #task Lunch #off [created::2026-11-30] [scheduled::2026-12-02] ^lunch
```

The rule is **parity**: for every new-task shape, `X %o` (or `%o X`) writes output
byte-identical to typing `X #off`. That includes the task line, JSON `text` and
`task_line`, the note postimage, human output, and dry-run. Three reasons for this
placement:

- A typed trailing `#off` already lands here.
- Synced Event Tasks use the same layout
  (`title [#off] [buffer::] [root::] [type::] ^id`, `src/native/gcal/render.rs`), and
  `clock_tags::strip_trailing_clock_tag` reads it back.
- The tag stays in the title text, where every vault reader already finds it.

`%o` always writes the canonical `#off`, never a deprecated alias.

**Line ownership.** `%o` follows the same edge and line rules as `%f` / `%s` / `%z` /
`%p`:

- It works at either edge of a physical line, with only other markers between it and the
  edge.
- A mid-line `%o` stays prose, and `\%o` is literal text.
- The grammar is lowercase-only, so `%O` is an unknown directive.
- On a list bullet, `%o` tags that bullet's task.
- On the template item of a `%t` draft, it tags every expanded row.
- `%o` never enters item-wide `directive::resolve()`.

**Composes** with everything a new task can carry:

- the other directives: `%f` / `%f0`, `%s`, `%p`, `%z`, `%c`, `%t`;
- `#type`, `@route^id`, `&` / `*` / `~` / `~~` modifiers, and `<` merge-in;
- a new-task `@route:id` Pomodoro link, and create-and-close `<text> @route:id=x…`.

`%o` is not a "when does this return" answer, so the `%f` conflict rule does not apply
to it. It has **no scope refusals**: recurring tasks, PRE/POST rows, `#hide` tasks,
daily-note and `_templates` destinations all accept it, because clock tags are valid on
any task line.

**Refuses.** All refusal copy comes from functions next to the registry in
`src/native/capture_language/directive.rs`, so parsing, execution, dry-run,
`capture-parse`, and completion `disabled_reason` print the same text.

| Case                                                                                                                                                                        | Code                                                                                         | Copy (shape)                                                                                                                                |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| Item edits an existing task: `@r+id …`, solo `@r:id` / `^r:id`, `!`, `!note:id`, `x` / `=` session operations, target runs, toggles                                         | `clock_tag_on_existing_task` (reused)                                                        | "`%o` tags a new task off-clock; this item edits an existing task — edit the task line to add #off"                                         |
| Item writes no task: note bullet, sub-bullet under an existing task, transfer, reference (bare URL or `%l`), record, notebook note or create, `%n` Pomodoro note, note pull | same code path and code that `%f`'s matching shape refusal uses                              | "`%o` tags a new task off-clock; this item <what it writes>", worded per shape like `fresh_policy::refuse_shape`                            |
| New-project capture (`@route^id@`, `@route:id@`)                                                                                                                            | same as above                                                                                | "`%o` tags a new task off-clock; this item creates a project — set `offclock: true` in the new project note to default its tasks off-clock" |
| Child line that adds a note, drawer, or requirement to the task above                                                                                                       | `unknown_directive` (the code `apply_line_task_directives` gives task-directive line errors) | "`%o` tags the task its own line writes — put it on the task's line"                                                                        |
| List header (`@work %o` + bullets)                                                                                                                                          | `list_header_marker` (existing generic path; confirm it covers `%o`)                         | existing copy                                                                                                                               |
| `%o %o` on one line                                                                                                                                                         | `duplicate_capture_marker`                                                                   | `duplicate_marker_error("directive (%o)")`                                                                                                  |
| `%o` and an off spelling (`#off`, `#offclock`, `#off-clock`, `#untracked`) in the text that line writes                                                                     | `duplicate_capture_marker`                                                                   | "`%o` writes `#off`, but this line already has `<tag>` — keep one"                                                                          |
| `%o` and `#on` in the text that line writes                                                                                                                                 | `off_clock_conflict` (new, additive)                                                         | "`%o` makes this task off-clock, but `#on` keeps it on the clock — keep one"                                                                |
| `%o` alone (no task text)                                                                                                                                                   | the existing directive-only error                                                            | existing copy                                                                                                                               |

> [!decision] project_capture = refuse `%o` anywhere in a new-project capture item (the
> sealed line and its bullets) refuses with the project copy above. Record the cut in
> §9.

> [!decision] project_capture = lines On the sealed `@route^id@` / `@route:id@` line,
> `%o` adds `#off` to the `^prj` task's text by the parity rule. On a `- <task> :<id>`
> or `- <task> ^<id>` bullet, it tags that bullet's task. Everywhere else in the item it
> refuses as a child line. Add parity tests against a typed `#off` for both line kinds.
> Also record in `docs/projects.md` that `#off` on `^prj` affects only the `^prj` task's
> own clock, and that `offclock: true` sets the project's default.

For the clock-tag conflict rows, check the text the line will actually write: its body
after markers are removed and escapes resolved. Use `clock_tags::line_clock_tag`, so the
check matches how the vault reads that line. Code spans and Markdown links stay ignored,
exactly as that parser ignores them. Check only the owning line, never child lines
(those become notes).

**Malformed forms.** They always refuse, never fall back to prose, and they are
recognized only where `%o` itself is: at a line edge.

- `%off`, `%offclock`, `%o1`, `%ox`, and any other `%o<suffix>` except `%on` refuse with
  code `unknown_directive`, copy "`<token>` is invalid: `%o` takes no argument and
  writes `#off`", and a `DiagnosticRewrite` to `%o`.
- `%on` refuses with code `unknown_directive`, copy "`%on` is not a capture directive:
  `%o` tags a new task `#off`; write `#on` to keep a task on the clock", and no rewrite.

**Wire.**

- `capture-parse` reports a new span kind, `off_clock`, for both complete and malformed
  `%o…` tokens, the same way `task_span_kind_for_raw` maps `%f…` to `fresh`. Task
  directives never produce `SpanKind::Directive`. An older Mac draws the span neutral.
- `capture-parse` `body` stays marker-free (no `#off`), like every other directive. The
  live preview (`bob capture --dry-run`) shows the `#off` because it runs the same
  planner.
- `schema_version` stays 1 for `capture`, `capture-parse`, and `capture-complete`.
  `capture` JSON gains no new field, since the tag is visible in `text` and `task_line`.
- `GRAMMAR_REVISION` becomes **37**. Add this doc-comment line: "Revision 37 adds the
  `%o` off-clock task directive, which writes `#off` onto the new task its line creates;
  previously `%o` was an unknown directive."
- Commit as non-breaking `feat(capture): …`. Do not edit `Cargo.toml` versions or
  `CHANGELOG.md` (`decisions:bob-cli-releases-ride-a-daily-train`).

## 2. Lexer, registry, and model (`src/native/capture_language/`)

- **Registry.** Append to `DIRECTIVE_SPECS`:
  `DirectiveSpec { token: "%o", name: "Off-clock", summary: "Tag this task #off", duplicate_label: "directive (%o)", scope: Task }`.
  The registry order becomes `%c %n %t %l %s %z %p %f %o`. The incomplete and unknown
  error copy then lists `%o` automatically; update the tests that pin that copy
  (`registry_tests` and any CLI assertions).
- **Classification.** `token_matches` claims every token that starts with `%o`.
  `classify_offclock` returns `Complete { kind: DirectiveKind::OffClock }` for exactly
  `%o`, and otherwise the malformed forms from §1. Extend the following with `%o` and
  family `"off_clock"`: `occurrence_family`, `duplicate_task_family_message`,
  `task_span_kind`, `display_token`, `is_task_occurrence`, and the
  `directive_discriminant` / `resolve` exhaustive matches. `SpanKind::OffClock`
  serializes as `off_clock`.
- **Model.** Add `off_clock: Option<OffClockIntent>` (span only, mirroring
  `FreshIntent`) to `TerminalMarkers` and `ParsedCaptureText`.
  `apply_line_task_directives` records it and reports same-line duplicates. Carry it
  through `AggregateMarkers` (`line.rs`), `apply_target_run_terminal_markers`
  (`item.rs`), list and template expansion, and every `ParsedCaptureText` construction
  site, just as `fresh` is carried. Every site that does not carry `%o` sets
  `off_clock: None`.
- **Line-level checks.** The child-line refusal and the clock-tag conflict rows need the
  owning line's writable text. Add one helper in `directive.rs` (for example
  `off_clock_line_error(body, occurrence, child_line)`) and call it wherever
  `apply_line_task_directives` runs: the strict path (`item.rs`, `line.rs`,
  `target_runs.rs`, `sections.rs`), the editor path (`editor_parse.rs`, including
  `SeenMarkers` and `terminal_marker_label`), and completion (`completion.rs`). This
  keeps one lexer and one set of copy for all three.
- **Existing-task refusal at parse time.** `%f` raises `fresh_existing_task_error` from
  `item.rs`. Raise the `%o` copy at the same sites, under code
  `clock_tag_on_existing_task`.

## 3. Shape policy and the planner splice

- **Shared shape map.** Move the `CaptureKind` → shape and `EditorMode` → shape mapping
  out of `src/native/freshness/fresh_policy.rs` (`reject_shape`, `reject_editor_shape`)
  into a directive-neutral helper that the `%f` policy and the new `%o` policy both
  call. `%f` behavior and copy must stay byte-identical: the existing
  `tests/cli/capture/fresh.rs` and completion suites must pass unchanged. The `%o`
  policy maps `NewTask` to accepted, `Project` to the decided branch, and every other
  shape to its §1 copy. It has no scope check and no promotion check.
- **Splice.** In `src/native/capture/plan.rs`, right after the `%f` eligibility block at
  the top of item planning:
  1. Refuse ineligible shapes.
  2. For an eligible item, rewrite `parsed.body` once to `<trimmed body> #off`.

  The splice must come before block-ID minting, type resolution, line formatting,
  Pomodoro linking and closing, and output. Everything downstream then sees exactly the
  typed-`#off` text, and parity holds by construction. Confirm that the new-task
  Pomodoro-link writer and the create-and-close (`<text> @route:id=x…`) writer read that
  same body. If either re-derives the text from source, route it through the same
  helper; do not append a second time. Put the helper next to `clock_tags::OFF_TAG` and
  use that constant, never a string literal.

## 4. Completion (`src/native/capture_complete/directives.rs`)

- **Stage 1 (bare `%`).** On task-directive targets, append a `%o` row to the Task group
  after `%p`, so the order is `%f %s %z %p %o`. It reads
  `%o  Off-clock  Tag this task #off`, with the detail "Writes `#off` after the task
  text — Pomodoros linked only to off-clock tasks stay off the work clock". Set
  `group: "task"` and `kind: "off_clock"`.
  - The row is disabled with the exact refusal copy when this item would refuse `%o`
    (existing-task targets, the project branch).
  - It is also disabled when the line already carries `%o`, `#off`, an alias, or `#on`,
    using the duplicate or conflict copy.
- **Query `o`.** Route `Some(b'o')` to a one-row `%o` candidate on every item. On items
  that write no task, the row appears disabled with its refusal copy, matching the
  visibility rule `%f` uses.
- **Accept.** The row inserts `%o` with no continuation, because there is no Stage 2.
  Add a trailing space exactly when item rows add one (a leading marker not already
  followed by whitespace). Keep UTF-8-safe cursor math. Never preselect a row.
- **Shell completion** (`shell.rs`). `%o` appears in the existing `directives` group
  without `nospace`. Disabled rows never appear there.

## 5. Help, generated docs, and hand-written docs

Read reference memory `docs.md` and `cli_rules.md` first.

- **Clap help** (`src/native/capture/cli.rs`): document `%o` in the same voice as `%f`,
  including the trailing placement and the new-task-only rule. Then run `just docs-gen`.
- **`docs/capture.md`:**
  - the "`%` says how" sentence (task directives `%f`, `%s`, `%z`, `%p`, `%o`);
  - a grammar-glance row for `%o`;
  - the clock-tags paragraph ("`%o` writes the same `#off` without typing it; new tasks
    only; an existing task still needs a line edit");
  - the directive table;
  - the malformed-forms paragraph;
  - both grammar-revision paragraphs (37).
- **`docs/reference/capture-syntax.md`:** the directive table and picker rows, and a new
  `### %o {#percent-offclock}` section with examples. Also update the bare-`%` menu
  description so its task rows include `%o`.
- **`docs/reference/compatibility.md`:** grammar 37.
- **`docs/_meta/search_smoke.yml`:** a `%o` query →
  `/reference/capture-syntax/#percent-offclock`.
- **`docs/pomodoro-homes.md`:** only where it teaches how to make a task off-clock, add
  a one-line pointer to capture `%o`.

Finish with `just docs-check` green.

## 6. Bob Mac Capture presentation

Open `bob-mac-capture` with `/sase_repo` and follow its `AGENTS.md`. This is
presentation only; bob stays the grammar authority
(`decisions:mac-capture-is-a-thin-client`).

- `Sources/CaptureCore/CompletionRowContent.swift`: add
  `CaptureSemanticCategory.offClock` and map span kind `off_clock` to it. Directive rows
  tint through `captureSemanticCategory(forSpanKind: candidate.kind)`, so the `%o` badge
  picks up the same category. Update every exhaustive switch over the category.
- `Sources/BobMacCapture/CaptureEditorPalette.swift`: give `.offClock` a muted hue that
  reads as "off the clock". Do not reuse a hue that already has a different role, and
  pass the existing light and dark contrast tests.
- `Sources/BobMacCapture/CapturePanelModel.swift`: add `"off_clock"` to
  `completionSpanKinds`, so a caret inside `%o` re-asks `capture-complete` and shows the
  row and any disabled reason.
- Tests in `Tests/CaptureCoreTests/CaptureDirectiveWireTests.swift`, beside the `fresh`
  cases: decode an `off_clock` span and an `off_clock` directive candidate.
- Verification:
  1. Run `just portable-check` (on athena if `swift` is missing).
  2. Type-check the `BobMacCapture` targets on the mac as `AGENTS.md` describes.
  3. Run `Scripts/macos-ci-check`.
  4. After pushing, watch the exact-SHA macOS run to green with `/sase_monitor`.

  If the mac is offline, say so in the final report.

## 7. Memory (only as the accepted `memory_decision_records` answer allows)

Use `/sase_memory_write` before touching any note.

> [!decision] memory_decision_records Write one record in the decisions web, for example
> `decisions:capture-percent-o-writes-off`.
>
> - **Applies to:** bob-cli capture and Bob Mac Capture.
> - **Claim:** `%o` is a line-owned task directive that writes canonical `#off` after
>   the new task's text, byte-identical to a typed trailing `#off`. It is new-task only.
>   It refuses with an existing clock tag on its line. It adds no clock rule.
> - **Why:** one `%` menu teaches every "how" answer, while the free edge clock tags
>   keep working.
> - **Rejected alternatives:** a field instead of the tag; writing a deprecated alias;
>   adding the tag to existing tasks.
> - **Cost:** grammar 37 and the `%o` refusal matrix.
> - **Reopens when:** capture should edit clock tags on existing tasks, or `%o` should
>   set note defaults.
> - **Evidence:** this plan and the landing commit.
>
> Then mark `decisions:capture-reserves-clock-tags` with
> `metadata.status: superseded-in-part` and `superseded_by` the new record. Add a
> back-link in its body stating that the rejection of a `%` clock directive is retired,
> and that the free edge clock tags and the existing-task refusal stand. Run
> `sase memory init`, then run `just docs-gen` again, because
> `docs/develop/decisions.md` is generated from the decisions web.

> [!decision] memory_decision_records = no Leave the decisions web untouched, and follow
> `/sase_memory_write`'s declined-change rule for any follow-up.

No other memory note changes. The glossary's Off-Clock Pomodoro and Capture strands stay
true as written.

## 8. Tests

**Parity (`tests/cli/capture/offclock.rs`, new).** Compare `--dry-run` JSON `task_line`
and `text`, plus a real write's note postimage, between `%o` drafts and the typed
trailing `#off` draft for:

- a plain task; leading and trailing `%o`, on both sides of a route;
- `@route^id`, `#type`, `%s3`, `%p2`, `%z1530` (new-task snooze), `%f`, `%f0`;
- `&prereq` (Blocked), `*target`, `~relation`, `<` merge-in;
- list bullets (only the marked bullet gains `#off`);
- `%t` template rows sharing the tag;
- a new-task `@route:id` Pomodoro link.

**Clock effect.** In a vault with a running timed Pomodoro and no other Task Links,
`%o Walk the dog @dev:walk=x` closes the session with `[off:: Nm]`. In an
`offclock: false` area, the `%o` task still resolves off-clock.

**Refusals.** Cover every §1 row: the code and the exact copy, both token orders for
each conflict, and `capture-parse` diagnostics (code, span, rewrite) for:

- malformed forms;
- `%o %o`;
- `Walk #off %o`;
- `%o Walk #offclock`;
- `Walk #on %o`;
- the existing-task item;
- the child note line;
- the list header.

**Lexing.** Cover:

- `%off` (rewrite to `%o`), `%o1`, `%ox`, `%on`, and `%O`;
- `\%o` stays literal;
- mid-line `Walk %o the dog` stays prose;
- `%o` alone;
- the new registry copy, and the `off_clock` span kind;
- grammar 37 from `capture-parse` and `capture-complete`.

**Completion** (`src/native/capture_complete/tests/directives.rs`,
`tests/cli/capture/complete_directives.rs`). Cover:

- Stage 1 order `%f %s %z %p %o` on a new task;
- disabled copy on existing-task items, taken from the registry functions;
- the Task group omitted on non-task items for a bare `%`;
- the query-`o` disabled row on a non-task item;
- disabled rows for a line that already has `%o`, `#off`, or `#on`;
- accept inserting `%o ` at a leading edge on a multibyte draft;
- no continuation;
- shell listing `%o`;
- `schema_version` 1.

**`%f` regression.** All existing fresh tests pass unchanged after the shape-map
extraction.

## 9. Verification, commits, and out of scope

- **bob-cli:** `just check` (fmt, clippy, the whole test suite) and `just docs-check`
  green. The known `bob-cli-s7` meetings time-bomb is not caused by this work; report it
  if it is still red.
  - Commit `feat(capture): add %o off-clock task directive`.
- **bob-mac-capture:** commit `feat(capture): tint %o off-clock directive`, verified as
  in §6.
- **Out of scope** (each can be added later without a breaking change):
  - `%o` on existing tasks (capture still cannot edit their clock tags);
  - an `#on` counterpart directive;
  - live effective-clock detail in the menu ("already off-clock via love.md");
  - making `#off` / `#type` tokens transparent to the directive edge rule;
  - under `project_capture = refuse`, `%o` in new-project captures.
