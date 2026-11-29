---
tier: epic
title:
  Capture `%` task directives — `%f` fresh, and `%s` / `%z` / `%p` replace `s:` / `z:` /
  `$`
goal: 'Capture answers every "how" question with one `%` sigil: `%f` / `%f0` create a
  task that is already reviewed (fresh Next, or fresh Ready P0) so it skips today''s GTD
  walk, and `%s<N>`, `%z<when>`, and `%p<N>` replace the trailing-only `s:<N>`,
  `z:<when>`, and `$<N>` markers with byte-identical behavior. Old spellings fail loudly
  with one-click rewrites, and the `%` menu teaches each directive with live,
  bob-computed descriptions on the CLI, in shell completion, and in Bob Mac Capture.

  '
decisions:
  upkeep_birth_stamps:
    ask:
      Should a `%f0` capture's birth stamp count toward the daily "✓ N today" upkeep
      meter?
    choices:
      count:
        Counts like any Ready stamp; no evaluator change in Rust or bob-ledger-tools
      exclude:
        Rows stamped on their created day stop counting; Rust and bob-ledger-tools both
        change
    default: count
    why: "%f0 is a human confirmation, and counting needs no second rule in two engines"
    answer: count
  memory_glossary:
    ask:
      Update glossary task-freshness, schedule-log, and snoozed-task for `%f`, `%p<N>`,
      and `%z`?
    memory:
      - glossary:task-freshness
      - glossary:schedule-log
      - glossary:snoozed-task
    corrects:
      Supported Bob keymaps, Alt+F, and `bob capture` edits of existing tasks stamp it;
      creation and automation never do.
    default: true
    answer: true
  memory_decision_records:
    ask:
      Record two decisions (line-owned `%` task directives; `%f` confirms at birth) and
      mark capture-sigils partly superseded?
    memory:
      - decisions
      - decisions:capture-sigils-say-where-what-how
    default: false
    answer: true
phases:
  - id: groundwork
    title: One directive registry and the three latent `%` bugs
    depends_on: []
    size: small
    description:
      "groundwork: add the single `%` directive registry every later phase extends, and
      fix the resolver mislabel, the SeenMarkers collision, and the hardcoded directive
      lists, with no grammar change."
  - id: migrate
    title: "`%s`, `%z`, and `%p` replace `s:`, `z:`, and `$`"
    depends_on:
      - groundwork
    size: large
    description:
      "migrate: lex the three line-owned task directives at either line edge into the
      existing TerminalMarkers fields, retire the old spellings with teaching errors and
      rewrites, sweep source copy and the bob-plugins snooze twin, migrate tests,
      grammar 35, breaking."
  - id: fresh
    title: "`%f` and `%f0` fresh capture"
    depends_on:
      - migrate
    size: large
    description:
      "fresh: create fresh Next (`%f`) or fresh Ready P0 (`%f0`) tasks through
      stamp_fresh, enforce the eligibility and conflict rules on every parse surface,
      add additive JSON and human output, grammar 36."
  - id: complete
    title: Two-stage `%` completion with live descriptions
    depends_on:
      - fresh
    size: large
    description:
      "complete: grouped Stage 1 `%` rows plus Stage 2 rows for `%f`, `%s`, `%z`, and
      `%p` with live dates, intervals, priority windows, and snooze times, chained by
      the existing continuation protocol and mirrored in shell completion."
  - id: docs
    title: Documentation sweep and memory
    depends_on:
      - complete
    size: medium
    description:
      "docs: rewrite every bob-cli doc page that teaches `s:`, `z:`, or `$` for the `%`
      family, fix the freshness who-stamps contract, add search-smoke coverage, and
      apply the accepted memory decisions."
  - id: mac
    title: Bob Mac Capture presentation
    depends_on:
      - complete
    size: small
    description:
      "mac: tint the new `fresh` span, render the Item/Task directive groups and row
      kinds, refresh fixtures and docs that quote the old spellings, and watch the
      exact-SHA macOS run to green."
proposed_by: bbugyi200.apollo.research.6t.linker.w0
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-11-29 14:26:37
status: wip
---

- **PROMPT:**
  [prompts/202611/capture_percent_task_directives.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202611/capture_percent_task_directives.md)

# Plan: Capture `%` task directives

Today capture answers "how" in two dialects. `%c` / `%n` / `%t` / `%l` are edge
directives with a menu, but schedule (`s:<N>`), snooze (`z:<when>`), and priority
(`$<N>`) are trailing-only markers. `$2` gets expanded by the shell, `Pay Bob $3`
collides with prose, and none of the three appear in the `%` menu. There is also no way
to say "I triaged this at capture": a plain capture lands in NEW this morning. This epic
makes `%` the single "how" sigil, as `decisions:capture-sigils-say-where-what-how`
already intends, and adds `%f`.

Design source:
`research:202611/capture_percent_how_family/capture_percent_how_family.md`. Its
recommended requirements are adopted. The two places where this plan deliberately
differs are called out inline: **two grammar revisions** instead of one, and the **menu
visibility rule for non-task items**.

Governing decisions: `decisions:capture-sigils-say-where-what-how`,
`decisions:mac-capture-is-a-thin-client`,
`decisions:bob-cli-releases-ride-a-daily-train`, `decisions:ready-is-freshness-gated`,
`decisions:review-walk-is-tiered`, `decisions:recurring-occurrences-walk-when-due`,
`decisions:task-lanes-are-sticky`, `decisions:today-is-read-from-the-ledger`,
`decisions:unblocked-tasks-resurface-as-ticklers`,
`decisions:projects-block-from-prj-line`, `decisions:task-decay-is-one-ladder`,
`decisions:capture-bullets-mirror-the-task-block`,
`decisions:capture-reserves-clock-tags`, `decisions:note-ready-cap-counts-the-lane`,
`decisions:q-and-ctrl-bracket-mirror-esc`.

## 1. The grammar (shared contract for every phase)

**Two kinds of directive, one sigil, one lexer.**

- _Item directives_ (`%c %n %t %l`) shape the whole item. They are unchanged.
- _Task directives_ (`%f %s %z %p`) configure **the task that their own physical line
  writes**. They sit at either edge of that line under exactly the edge rule `%c` uses
  today: only other markers may stand between the token and the line edge. For a
  one-line capture, the most common case, the two scopes are the same.
- The grammar is lowercase-only (`%S3` is an unknown directive). `\%…` keeps literal
  text, and a mid-line `%…` stays prose, both exactly as today.
- `src/native/capture_language/directive.rs` is the **only** code that recognizes a `%`
  spelling. Masking, escapes, protected ranges, unknown-directive handling, and the menu
  stay one system. Task directives never enter item-wide `resolve()`. Each occurrence is
  attributed to its physical line, and its value lands in that line's existing
  `TerminalMarkers` fields (`scheduled_offset`, `priority_level`, `snooze`, plus the new
  `fresh`). The ~20 downstream planners that read those fields therefore keep working
  unchanged. The legacy extractor in `markers.rs` keeps recognizing the old spellings
  only so that it can refuse them.

| Token         | Meaning                                                                                    | Default and validity                                                    |
| ------------- | ------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------- |
| `%f`          | **Fresh Next**: `[*]` plus `[fresh:: today]`, with no Today link and no minted block ID    | Takes no argument                                                       |
| `%f0`         | **Fresh Ready (P0)**: `[ ]` plus `[fresh:: today]`, with no priority field                 | `0` means P0 (Ready, no level), never "zero days"                       |
| `%s`, `%s<N>` | Schedule N days out (today's `s:<N>` semantics)                                            | `%s` is `%s1`; `%s0` stays valid for parity                             |
| `%z<when>`    | Snooze until later today (today's `z:` value grammar)                                      | Bare `%z` is incomplete (`incomplete_snooze`) and opens the time picker |
| `%p`, `%p<N>` | Configured priority level N, with a rolled date and a Schedule Log (today's `$` semantics) | `%p` is `%p1`                                                           |

Malformed task directives always refuse with teaching copy, never prose. They reuse the
`unknown_directive` / invalid machinery and its `DiagnosticRewrite` quick-fix where a
rewrite exists:

- `%f1`–`%f9`: "`%f1` isn't a fresh lane: `%f` is fresh Next, `%f0` is fresh Ready — for
  a priority write `%p1`".
- `%s01`, `%p01`: zero padding refuses, mirroring `invalid_clip_count_error`.
- `%s:3`, `%p:2`, `%z:1530`: colon typos refuse, with a rewrite to `%s3` / `%p2` /
  `%z1530`.
- `%sx`, `%px`: refuse with copy saying the directive expects a day count or a level.
- `%p0`: "P0 means no priority level — drop `%p0`, or write `%f0` for a fresh Ready
  task".

**Retired spellings.** These are teaching errors, never silent aliases or
reinterpretations. They follow the `p:` precedent and are recognized **only in their
formerly valid position**, the trailing marker region where today's extractor claims
them:

| Old                                                              | Code                      | Rewrite                                                                 |
| ---------------------------------------------------------------- | ------------------------- | ----------------------------------------------------------------------- |
| `s:<N>`                                                          | `retired_schedule_marker` | `%s<N>`                                                                 |
| `z:<when>`, bare `z:`                                            | `retired_snooze_marker`   | `%z<when>` (bare `z:` becomes `%z`)                                     |
| bare `$`, and `$<N>` for N within the configured priority levels | `retired_priority_marker` | `%p<N>` (`$` becomes `%p`)                                              |
| `p:<N>` (already retired)                                        | `retired_priority_marker` | re-pointed from `$<N>` to `%p<N>`, so nobody learns a two-hop migration |

- `$<N>` above the configured range (for example `Pay Bob $50`), `$0`, and decimals such
  as `$19.99` become plain prose from day one. To make that possible, the configured
  priority-level count is threaded into `CaptureParseOptions` and `EditorParseOptions`.
  When it is unavailable (config error, or tests using `routing_off()`), every
  digits-only `$` token refuses, which never loses intent. The `\$` / `\$<N>` escape
  keeps working for the covered range.
- A leading `s:3` or a mid-line `z:` stays prose exactly as today. Bare `s:` never
  becomes valid.
- Copy shape: "`s:3` is retired — write `%s3` (3 days out; `%s` alone is tomorrow)".
  Every retirement carries a `DiagnosticRewrite`, so the Mac can offer the fix inline.

**Conflicts on one line.**

- Two of one family (`%s1 %s2`, or `%f %f0`) is a `duplicate_capture_marker` labelled
  with the real directive. It never silently lets the last one win.
- `%s` together with `%p` composes, as today: the explicit date wins, there is no roll,
  and no Schedule Log is written.
- `%z` keeps every conflict and existing-task behavior `z:` has today, including the
  parent-line-only rule (a `%z` on a child line refuses: "`%z` snoozes the item's task —
  put it on the first line"), and its conflicts with `%s`, `%p`, Pomodoro names, session
  operations, and `!`.
- `%f` / `%f0` together with `%s`, `%p`, or `%z` refuses. All of them answer the same
  question: how does this task leave today's walk? The copy is clock-free and names both
  roles: "`%f` and `%s3` both decide when this task returns — keep one". This is a
  reversible v1 cut, because allowing the pair later is non-breaking.

**Wire contracts.**

- Spans use semantic kinds: `%s…` is `schedule`, `%p…` is `priority`, `%z…` is `snooze`,
  and `%f` / `%f0` get a new `fresh` kind (an older Mac draws it neutral). Task
  directives never produce `SpanKind::Directive`.
- JSON `schema_version` stays 1 for `capture`, `capture-parse`, and `capture-complete`.
  Every new field is additive.
- `GRAMMAR_REVISION`: **35** for the migration (the `!` break) and **36** for `%f`.
  _Deviation from the research's single revision 35:_ the release train
  (`decisions:bob-cli-releases-ride-a-daily-train`) can ship `migrate` without `fresh`,
  and one revision number must never mean two grammars. `%f` is additive, since it was
  an `unknown_directive` error before, so the break still ships exactly once.
- Commits: `migrate` is `feat(capture)!:`. The other phases are non-breaking `feat` /
  `fix`. No phase edits `Cargo.toml` versions or `CHANGELOG.md`.

**One source of copy.** The registry from `groundwork` owns each directive's token,
scope (item or task), display name, summary, and refusal copy. Parsing, execution,
dry-run previews, `capture-parse` diagnostics, and completion `disabled_reason` all read
the same functions, so no two surfaces can ever disagree.

## 2. Phase `groundwork` — the directive registry and latent bugs

These three bugs are latent today and become everyday states once two `%` tokens per
item are normal (for example, `Fix sink %f %` while typing).

1. `directive::resolve()` (the block after the per-kind duplicate scan) reports any
   second marker that is incomplete, unknown, or invalid as a hardcoded duplicate
   `"directive (%c)"`. Fix: report a non-complete marker's own error (incomplete,
   unknown, or invalid) on its own span. Reserve `duplicate_capture_marker` for a
   repeated complete kind, labelled by that kind.
2. `editor_parse.rs` `SeenMarkers::absorb_terminal_spans` maps every
   `SpanKind::Directive` span onto the single `clip` flag. Fix: key directive tracking
   by directive kind.
3. `record.rs` hardcodes `matches!(token, "%c" | "%n" | "%l")`. Any similar hardcoded
   `%` spelling list (search `capture_language/` for `"%c"`) must ask the directive
   module instead.

Add the registry: one ordered table of directive specs (token or letter, `Item` / `Task`
scope, name, summary) in `capture_language` that `classify_token`, the
incomplete/unknown error copy (which lists the valid directives), duplicate labels, and
`capture_complete/directives.rs` all read. This phase holds only `%c %n %t %l`, so
behavior and copy are byte-identical except for the fixed mislabels. No grammar revision
bump.

Tests: `Fix sink %c %` reports `incomplete_directive` on `%`; `%c %x` reports
`unknown_directive` on `%x`; `%c %c` still reports a duplicate labelled `%c`; editor
diagnostics for `%n %c` raise no false duplicate; record claiming is unchanged.

Every phase that changes bob-cli finishes with `just check` (fmt, clippy, and the whole
test suite) green, plus `just docs-check` when it touched clap help or docs.

## 3. Phase `migrate` — `%s`, `%z`, `%p` replace `s:`, `z:`, `$`

- **Lexer.** Add `Task`-scope entries for `%s`, `%z`, and `%p` to the registry, and
  classify their argument forms and malformed forms as described in §1. Task-directive
  occurrences are masked like every directive. Each is attributed to its physical line,
  and its value is delivered to that line's `TerminalMarkers`. The strict path
  (`item.rs`, `line.rs`, `target_runs.rs`, `sections.rs`), the editor path
  (`editor_parse.rs`), and completion (`completion.rs`) must all receive the same
  per-line values. Pick the seam that keeps one lexer, rather than teaching
  `extract_terminal_markers` a second `%` grammar.
- **Leading edge.** `%s3 Buy milk @home` and `@home %p2 Buy milk` work, and route
  recognition is unchanged: masking preserves offsets, so the leading-route rule still
  sees `@home` first. Trailing forms work on either side of a trailing route, as `s:`
  did.
- **Retirements.** Retire the old spellings as specified in §1, with codes and rewrites,
  on the strict, editor, and completion paths. Thread the priority-level count into the
  parse options. Re-point the `p:` error.
- **Spans.** Produce the semantic kinds `schedule`, `priority`, and `snooze` for the new
  spellings, and keep the `SeenMarkers` duplicate detection honest across both edges.
- **Snooze completion stays alive.** The `%z<partial>` completion field must return the
  existing snooze time candidates, rewritten as full-token `%z<HHMM>` replacements
  without a trailing space. It must not route into a directive-name query: the generic
  directive check in `completion.rs` runs before the snooze check. The `z:` completion
  field goes away along with its spelling. The richer `%z` menu arrives in `complete`.
- **Copy sweep in source.** Every user-facing string that teaches an old spelling moves
  to the new one. Include clap help (`capture/cli.rs`); plan-budget warnings ("queue it
  with ^ or defer with
  $<N>" becomes "…defer with %p<N>"); the snooze refusal copy in
  `snooze/when.rs` ("same-day only — Schedule (s:) defers to another day" becomes
  "…Schedule (%s)…"); `pomodoro_*` refusals; and model/editor doc comments. Find them
  with `rg -n -F -e 's:<N>' -e '$<N>'
  -e 'z:<' -e '(s:)' -e '`s:' -e '`z:' -e '`$' src`, then review each hit. Bank currency
  `$` is **not** capture syntax; never touch it.
- **bob-plugins twin.** Open `bob-plugins` with `/sase_repo` and change
  `plugins/bob-navigation-hotkeys/src/743-snooze-card-model.js` to the same "Schedule
  (%s)" copy, so the Rust/JS twin stays byte-identical. Run that plugin's tests, then
  `bob plugins sync`. Commit both repos.
- **Grammar 35.** Bump `GRAMMAR_REVISION` and add its doc-comment line: "Revision 35
  replaces the trailing `s:<N>`, `z:<when>`, and `$<N>` markers with line-owned `%s<N>`,
  `%z<when>`, and `%p<N>` task directives at either line edge; the old spellings refuse
  with `retired_*_marker` rewrites."
- **Generated docs.** Run `just docs-gen` so the CLI reference matches the new clap
  help, and keep `just docs-check` green. The hand-written docs sweep belongs to `docs`.

**Tests.** Migrate every test that uses an old spelling. Run
`rg -n ' s:[0-9]| z:[0-9+]| \$[0-9]?["\s]' tests src`; there are about 400 hits across
about 80 files, and bank `$` must be excluded. Rewrite the **input** spelling only, and
keep each expected postimage byte-for-byte. That is the parity proof that `%s2` / `%p2`
/ `%z1530` behave exactly like `s:2` / `$2` / `z:1530`, including Schedule Log bullets,
rolled dates under fixed seeds, and snoozed rows. Add new coverage for:

- leading and trailing edges, on both sides of a route;
- `%s3 Buy milk @home`;
- a leading `s:1`, which stays prose;
- `Pay Bob $50` and `$19.99`, which stay prose, while `$2` and bare `$` refuse with a
  rewrite;
- `\$2`;
- `\%s3`, which is literal;
- `%S3`, which is unknown;
- every malformed form from §1;
- duplicates in both token orders;
- per-line semantics on list bullets and multi-line items, matching today's per-line
  `s:`;
- `%z` on a child line refusing;
- `capture-parse` span kinds and diagnostics with rewrites.

## 4. Phase `fresh` — `%f` and `%f0`

**What it writes.** For a line that creates one ordinary new task, pick the base status
before `capture_task_status` (`plan.rs`): `"*"` for `%f` and `" "` for `%f0`. A derived
schedule or prerequisite still yields `"?"`. Then apply
`freshness::placement::stamp_fresh(&line, today)` as the **last** line transformation,
never hand-formatted. The result is the exact line shape new-task snooze already writes,
for example `- [*] #task Fix sink [fresh:: 2026-11-29] [created::2026-11-29]`. `%f` adds
no Task Link, no block ID (unless another marker on the line needs one), no
`[refresh::]`, no keep streak, and no Rotten Log. Today stays the colon link's job
(`decisions:today-is-read-from-the-ledger`), and an unlinked `[*]` is a normal sticky
lane (`decisions:task-lanes-are-sticky`). One run resolves one local date, which
template rows share. Eligibility is re-checked after template expansion. A failed batch
item leaves the whole transaction unchanged, and a dry-run writes nothing.

**Cadence (verify with an evaluator test, then surface it in completion copy).**

- `%f`: quiet today, and due in NEXT after `freshness.next_interval` days (default 1, so
  tomorrow). With `next_interval: false`, Next is not walked at all.
- `%f0`: fresh Ready until its interval (the destination note's `task_refresh`, else
  `freshness.interval`, default 7), then ROTTEN.

**Composes.**

- `%c`, `%t`, `#type`, free clock tags, `~` / `*` relations, and `<` merge-in all
  compose. The one created task is stamped.
- `%f` plus a new-task `@route:id` link: the link owns Next and Today, and `%f` adds the
  stamp, so a later unlink does not drop the row into NEW.
- `%f` / `%f0` plus `&prereq`, or a destination inside a blocked project: the derived
  Blocked `[?]` wins and the stamp stays. Recovery returns the task as TICKLER instead
  of NEW (`decisions:unblocked-tasks-resurface-as-ticklers`).
- A `%f` / `%f0` on a list bullet applies to that bullet's task, and on template rows to
  each expanded row.

**Refuses.** Each refusal is per kind, with copy that names what the item writes
instead, from the registry:

- On an existing-task item (`@r+id`, solo `@r:id` / `^r:id`, `!`, `x` / `=` session
  operations): "`%f` marks a new task fresh; this item edits an existing task — press
  Alt+F on it in Obsidian".
- On a child line that writes a note, drawer, or requirement; on a record, notebook,
  reference (or `%l`), `%n`, transfer, or Pomodoro start; on a list header ("put `%f` on
  each bullet"); on a new `^prj` project (v1).
- On a task the walk never reviews: recurring tasks, PRE/POST checklist rows, and
  destinations outside freshness scope such as canonical daily notes, `_templates`, or
  hidden tasks. Use the freshness module's own scope predicate; do not copy it.
- `%f0` plus a new `@route:id` link, or `%f0` plus `*` onto a Next or WIP target: "`%f0`
  keeps the task Ready, but this link makes it Next — use `%f`".
- `%f` / `%f0` plus `%s`, `%p`, or `%z` (see §1).

The strict path, `capture-parse` diagnostics, and dry-run previews must all agree.

**Output.**

- The `capture` JSON item result gains additive `fresh: "YYYY-MM-DD"` and
  `fresh_lane: "next" | "ready"`. Both are absent otherwise, and they appear per task in
  batches.
- The human success line gains a dim suffix in the style of `format_placed_type_suffix`:
  `· fresh Next`, `· fresh Ready`, or `· Blocked · fresh`.
- `capture-parse` emits the `fresh` span kind.
- Clap help documents `%f` / `%f0` in the same voice as the other directives.
  `GRAMMAR_REVISION` becomes 36 ("Revision 36 adds the `%f` / `%f0` fresh task
  directives; previously they were unknown directives"). Run `just docs-gen`.

> [!decision] upkeep_birth_stamps = count Leave `upkeep_today` alone. A `%f0` capture
> ticks the `✓ N today` meter and the `rotten_daily_budget` like any human Ready stamp.
> Add one test that pins this so a later change is deliberate.

> [!decision] upkeep_birth_stamps = exclude A row whose `[fresh::]` equals its
> `[created::]` date, both today, stops counting toward `upkeep_today` and the budget.
> Change both Rust sites, `freshness::state::counts` and
> `freshness::scan::upkeep_today`, and the bob-ledger-tools JavaScript twin
> (`plugins/bob-ledger-tools/src/` freshness queue/footer, opened with `/sase_repo`).
> Add matching vectors to both sides. Run plugin tests, then `bob plugins sync`.
> `refreshed_today` is unchanged.

**Tests.** Cover:

- line shapes for `%f` and `%f0`, compared byte-for-byte against a `stamp_fresh`
  fixture;
- an evaluator proof (no NEW/NEXT row today, NEXT tomorrow under the default, NEXT never
  walked under `next_interval: false`, and `%f0` ROTTEN at the interval);
- prerequisite and blocked-project rows (Blocked, stamped, TICKLER on recovery);
- every refusal kind, and every conflict in both token orders;
- `%f %f0` reported as a duplicate;
- template expansion sharing one date;
- batch atomicity and dry-run purity;
- the JSON fields with `schema_version` 1, and the human suffix.

## 5. Phase `complete` — two-stage completion with live descriptions

**Model.** In `capture_complete/model.rs`, `DirectiveCandidate.name` and `.summary`
become owned `String`s, because priority labels come from config. It also gains three
additive optional fields:

- `continuation`, reusing `CandidateContinuation`;
- `group`: `"item"` or `"task"`;
- `kind`: the semantic span kind the row inserts (`directive`, `fresh`, `schedule`,
  `snooze`, or `priority`), used for badge tinting.

An un-updated Mac renders every row acceptably, and the current Mac binary already
chains continuations: it splices the replacement, moves the caret to
`continuation.cursor`, and re-asks `capture-complete`
(`decisions:mac-capture-is-a-thin-client`, with no Swift grammar work).

**Stage 1 — bare `%`.** On an item that writes a task, item rows come first in their
current order, so muscle memory is preserved. `%l` appears only on bare URLs.

```text
ITEM
%c   Clip            Paste clipboard content
%n   Pomodoro note   Add a note to a Pomodoro          12:00–12:30 RUNNING
%t   Template        Expand this draft once per row
TASK
%f   Fresh           Reviewed now — skip today's walk   Next · back tomorrow, Mon Nov 30
%s   Schedule        Defer by days                     %s is tomorrow, Mon Nov 30
%z   Snooze          Later today                       pick a time
%p   Priority        Set a priority level              %p is P1 · high · rolls Dec 1 – Dec 6
```

Accepting `%f`, `%s`, or `%p` inserts the already-valid default token with a
`continuation` cursor right after it, which opens Stage 2. Accepting `%z` inserts `%z`
with no trailing space, and the incomplete token opens the time picker.

> **Visibility rule (refines the research).** On items that create or select a task,
> every Task row shows. A row this item would refuse stays visible but disabled,
> carrying exactly the copy execution prints. On items that write no task at all
> (references, records, notebooks, notes, Pomodoro and session operations), the Task
> group is omitted from the bare-`%` listing, which keeps those menus calm. When the
> query names a task directive's letter there (`%f`), its row still appears disabled
> with its refusal copy, so the user learns why. A directive already used on this line
> shows disabled with "already on this line". Completion never offers what execution
> refuses, and disabled rows never appear in shell completion.

**Stage 2 rows.** Every description is computed live by bob. The examples assume Sun
Nov 29.

- `%f…`: two rows.
  - `%f  Fresh Next  Back in NEXT tomorrow · Mon Nov 30`
  - `%f0  Fresh Ready  Ready (P0) · quiet 7 days · ROTTEN Sun Dec 6`

  They read the routed note's `task_refresh`, `freshness.interval`, and
  `freshness.next_interval`. When `next_interval` is `false` the `%f` row reads "Next
  isn't walked". When the item cannot take `%f` the rows are disabled, as described
  above.

- `%s…`: weekday-labelled presets.
  - `%s` Tomorrow · Mon Nov 30, then `%s2`…`%s7`, `%s14`, and `%s30`.
  - A typed value such as `%s10` gets a synthesized first row echoing it with its exact
    weekday and date.
  - `%s0` appears only when typed, and is described exactly as the evaluator treats it.
  - When `%p` is on the line, the row says the date wins and no roll happens.
- `%p…`: one row per **configured** level, for example
  `%p1  P1 · high  rolls 2–7 days · Dec 1 – Dec 6 · Schedule Log`.
  - Show the window, never a dry-run's random date.
  - When `%s` is on the line: "sets P1 · `%s3` keeps its date, no roll".
  - Missing or invalid priority config gives one disabled explanatory row.
- `%z…`: `capture_complete/snooze.rs` candidates (meeting ends, relative offsets, times
  used today), mapped to full-token replacements such as
  `%z1300  13:00 · after <meeting>` and `%z1242  +30m`.
  - They are grouped meetings, then relative, then used today.
  - A typed value is validated live through the existing `parse_snooze_when` boundary,
    for example `%z3p` gives "Today at 15:00 · wakes in 42m". A past time gives a
    disabled row teaching `%s1`.

**Contracts preserved.**

- The directive context never preselects (`initial_selection: none`), so Return submits
  what was typed and earns an honest diagnostic. Tab accepts, and Esc dismisses.
- Replacements own the whole token span, with UTF-8-safe cursor math.
- `capture-complete` `schema_version` stays 1.

**Shell completion** (`capture_complete/shell.rs`) gains all four pickers through the
existing `directives` group, plus `nospace` on continuation rows. Prove that `%p2`
tab-completes without quoting.

**Tests.** Cover:

- Stage 1 order and groups on task, existing-task, and non-task items;
- both `%f` rows on the `%f` query;
- config-driven `%p` labels and windows, including bad config;
- `%s` presets with the echo row, and `%s` / `%p` composition copy;
- the `%z` context handoff, a typed value, and a past time;
- disabled reasons matching the execution copy byte-for-byte (assert they come from the
  registry functions);
- continuation cursors on multibyte drafts;
- shell `nospace`;
- the additive JSON fields with `schema_version` 1.

## 6. Phase `docs` — documentation sweep and memory

Read `docs.md` and `cli_rules.md` reference memory first. Rewrite, in one consistent
voice, every bob-cli page that teaches the old spellings, and add the `%f` story:

- `docs/capture.md`: grammar glance, scheduling and priority, snooze, the directive
  table split into Item and Task, and a short "retired forms" table.
- `docs/reference/capture-syntax.md`, `docs/snooze.md`,
  `docs/guides/snooze-task-for-later-today.md`, and `docs/projects.md`.
- `docs/reference/vault-format.md`, `docs/reference/configuration.md`, and
  `docs/reference/compatibility.md` (grammar 35 and 36, plus the additive JSON fields).
- `docs/getting-started.md`, `docs/task-dependencies.md`, `docs/task-merge.md`,
  `docs/ref.md`, and `docs/highlights-create.md`.
- Any other page that `rg -n 's:[0-9<N]|z:[0-9<]|\$<N>|\$[1-4]\b' docs` turns up as
  capture syntax. Bank and currency `$` stay.
- `docs/freshness.md`: §1 and §5 gain the explicit exception. Creation stamps only on
  the human `%f` / `%f0` gesture and on the pre-existing new-task `%z` snooze;
  automation still never stamps. This fixes §5's already-false claim that `bob capture`
  never stamps "new tasks on any route". Also record the `upkeep_birth_stamps` outcome
  in the upkeep wording.
- `docs/_meta/search_smoke.yml`: token-coverage entries for `%f`, `%f0`, `%s`, `%z`, and
  `%p`.

Mounted Mac pages (`docs/reference/mac-capture/…`) are owned by bob-mac-capture and
change in `mac`. Run `just docs-gen` and `just docs-check`.

**Memory.** Use `/sase_memory_write` before touching any note, and edit only what an
accepted memory decision covers. Then run `sase memory init`, and `just docs-gen` again,
because `docs/reference/glossary.md` is generated from the glossary web.

> [!decision] memory_glossary Edit three glossary strands:
>
> - `glossary:task-freshness`: replace "creation and automation never do" with the
>   exception. A new task is stamped at birth only by capture's `%f` / `%f0` and by a
>   new-task `%z` snooze, and automation never stamps.
> - `glossary:schedule-log`: the capture trigger becomes `%p<N>` instead of `$<N>`.
> - `glossary:snoozed-task`: "`z:` in capture" becomes "`%z<when>` in capture".

> [!decision] memory_decision_records Write two records in the decisions web, each
> citing the research report and the landing commits:
>
> 1. **Capture task directives are line-owned `%` markers.** `%s` / `%z` / `%p` replace
>    `s:` / `z:` / `$`, teaching-error retirement, and selective `$`.
> 2. **`%f` confirms a task at birth.** Fresh Next by default, `%f0` fresh Ready,
>    refusal of other "return" answers, and derived Blocked wins. Link it to
>    `decisions:ready-is-freshness-gated`, whose spirit survives because default capture
>    stays unstamped.
>
> Mark `decisions:capture-sigils-say-where-what-how` `superseded-in-part` by the first
> record, with a back-link naming the retired part (its directive list).

> [!decision] memory_decision_records = no Write no decision records and leave
> `decisions:capture-sigils-say-where-what-how` untouched; follow `/sase_memory_write`'s
> declined-change rule for any follow-up note.

## 7. Phase `mac` — Bob Mac Capture presentation

Open `bob-mac-capture` with `/sase_repo` and read its `AGENTS.md`. All of this is
additive presentation; bob stays the grammar authority.

- `Sources/CaptureCore/CompletionRowContent.swift`: map span kind `fresh` to a new
  semantic category. Its tint should read as "reviewed": reuse the palette's freshness
  or confirm hue if one exists, otherwise pick one that passes the existing contrast
  tests in light and dark. Leave `schedule`, `snooze`, and `priority` as they are.
- Decode the additive `group` and `kind` fields on directive candidates with
  `decodeIfPresent`. Render "Item" / "Task" section headers in the style other grouped
  completion lists use, and tint each row's badge by its `kind`. An older bob without
  these fields renders the flat list unchanged.
- Confirm, with a test, the end-to-end continuation chain for `%f` → Stage 2, and that
  `%z` opens time rows. No new protocol is needed.
- Refresh fixtures and docs that quote old spellings: the `defer with $<N>` fixtures
  under `Tests/Fixtures/`, `docs/capture-panel.md` (the trailing-marker paragraph and
  the `$<N>` roll note), and `docs/protocol.md` (the snooze row, plus the additive
  directive fields). Remove dead `z:` comments.
- Push, then watch the exact-SHA macOS GitHub Actions run to green with `/sase_monitor`,
  or gate first with `scripts/dev/macos-ci-check`. Agent hosts have no Swift toolchain.

## 8. Out of scope and risks

**Out of scope (deferred, each non-breaking to add later):**

- `%f` with `%s` / `%p` / `%z`;
- `%f` on list headers and on new `^prj` lines;
- a live Next-lane count in the `%f` row;
- lifting the `$` teaching error so that `Pay Bob $3` becomes prose;
- any config default that makes captures fresh.

**Risks:**

- _Fresh-washing._ Reflexive `%f` erodes NEW's safety net. It stays a per-item gesture,
  and `%f`'s one-day leash bounds the damage.
- _Churn._ This is the third priority spelling in six weeks. The teaching errors,
  rewrites, and one docs sweep cover it.
- _Copy drift._ The registry is the single owner of copy, and the `complete` tests
  assert that disabled reasons come from it.
