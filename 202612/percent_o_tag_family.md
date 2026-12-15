---
tier: epic
title: "%o:<tag> — one capture directive for the task-tag family"
goal:
  Replace the per-tag %o (#off) and %a (#agent) capture directives with one line-owned
  %o:<tag> directive backed by one ordered tag catalog (five always-parsing built-ins
  plus chezmoi-configured capture.tags), with a TAGS completion menu, unique-match
  expansion, a %o; editor alias, teaching rewrites for every retired spelling, and a Mac
  presentation, shipped as one grammar-50 break on the daily release train.
decisions:
  bare_percent_o:
    ask:
      Should bare `%o` retire (incomplete; refuses at commit with a one-click `%o:off`
      rewrite) instead of writing `#off`?
    choices:
      retire:
        Bare `%o` opens the tag menu and never writes; off-clock becomes `\o;of` (5
        keys)
      keep_off:
        Bare `%o` keeps writing `#off`; a Return mid-way to `%o:agent` silently writes
        `#off`
    default: retire
    why:
      Every tag gesture passes through `%o`, so a complete bare `%o` makes a hurried
      Return a wrong tag
    answer: retire
  seed_catalog:
    ask:
      Which tags and accelerators should the built-in default and the chezmoi
      `capture.tags` block seed?
    choices:
      six_agent_a:
        agent (a), agent_plan, agent_research, off, on, hide; off-clock is `\o;of`
      six_agent_a_off_o:
        The same six plus `off` claiming `o`; off-clock is `\o;o`, and `o` stops
        reaching `on`
      five_agent_a:
        Only the five built-ins, agent (a); `#hide` stays untypeable at a capture edge
    default: six_agent_a
    why:
      "`#hide` is the most common hand-typed task tag; word-boundary matching reaches
      the rest in 1 key"
    answer: six_agent_a
  edge_configured_tag:
    ask:
      Should an edge `#word` that names a configured tag (not a type) refuse with a
      rewrite to `%o:<word>`?
    choices:
      teach:
        "`#hide` refuses as a type and teaches `%o:hide`; draft meaning never depends on
        config"
      reserve:
        Configured tags become reserved edge hashes like `#off` and block type-prefix
        expansion
    default: teach
    why:
      Reserving configured names repeats the failure
      decisions:capture-reserves-clock-tags records
    answer: teach
  stage1_menu:
    ask:
      Should the bare `%` menu show one Tag row (`%o:`) in place of the Off-clock and
      Agent rows?
    choices:
      one_tag_row:
        One Tag row chains into the TAGS menu; the `%` menu fits the Mac's 9-row layout
        again
      tag_row_plus_agent:
        The Tag row plus a direct `%o:agent` row; one more row, one fewer key for
        dispatch
    default: one_tag_row
    why: One row per directive keeps the `%` menu a list of gestures, not a list of tags
    answer: one_tag_row
  memory_decision_records:
    ask:
      Should the epic add decision records for the `%o:` family and `task_tag` expansion
      and mark the two older records?
    memory:
      - decisions:capture-percent-o-tags-tasks
      - decisions:capture-percent-o-writes-off
      - decisions:task-tags-expand-unique-matches
      - decisions:capture-expands-unique-type-prefixes
    default: false
    answer: true
phases:
  - id: tag-kind-unify
    title: Collapse %o and %a into one internal task-tag kind
    depends_on: []
    size: medium
    description:
      "tag-kind-unify: refactor(capture) with no grammar, wire, copy, or byte change.
      One DirectiveKind::TaskTag, ordered task_tags intents in place of the
      off_clock/agent_request booleans, one task_tag_policy.rs, one splice, and a static
      built-in tag table. Prove parity with byte-for-byte tests."
  - id: tag-directive-grammar
    title: Grammar 50 — the %o:<tag> directive and its retirements
    depends_on:
      - tag-kind-unify
    size: large
    description:
      "tag-directive-grammar: feat(capture)! grammar 50. Add the %o: lexer family, a
      TaskTagCatalog with the built-in default plumbed through every surface, a resolver
      shared by capture-parse, dry run, and commit, retirement rewrites, multi-tag lines
      in typed order, task_tag_sigil/task_tag spans with hue, a Stage-1 Tag row, docs,
      tests, and a bench."
  - id: tag-catalog-config
    title: capture.tags configures the tag catalog
    depends_on:
      - tag-directive-grammar
    size: medium
    description:
      "tag-catalog-config: feat(capture). A lenient per-entry capture.tags loader that
      drives menu membership, order, descriptions, and accelerators; the built-ins
      always parse; Bob-written and type-colliding names are refused; edge
      #<configured-tag> type refusals teach %o:<tag>; docs/configuration.md."
  - id: tag-menu
    title: The TAGS completion menu, %o; alias, and zsh group
    depends_on:
      - tag-directive-grammar
    size: medium
    description:
      "tag-menu: feat(capture). A task_tag completion context (opened by %o, %o:, %o;)
      with catalog-only rows, ranking, initial_selection rules, and disabled reasons;
      the Stage-1 Tag row chains into it; a %o;→%o: rewrite alias with its own AliasId;
      a zsh tags group with nospace; bench before and after."
  - id: tag-expansion
    title: Tags expand as soon as one is unique
    depends_on:
      - tag-menu
      - tag-catalog-config
    size: medium
    description:
      "tag-expansion: feat(capture). An additive auto_apply on the task_tag context,
      proved over the full catalog: claimed accelerator → unique full-name prefix →
      unique _/-// segment prefix. No trailing space, overtype absorption, and peel;
      reparse proves the edit. Bench, docs, and the optional decision record."
  - id: tag-chezmoi-catalog
    title: Seed capture.tags in the chezmoi bob config
    depends_on:
      - tag-catalog-config
    size: xsmall
    description:
      "tag-chezmoi-catalog: open the chezmoi linked repo with /sase_repo, add the
      commented capture.tags block to home/dot_config/bob/config.yml, and verify bob
      loads it with no warnings."
  - id: tag-mac-capture
    title: Bob Mac Capture presents tags (grammar ≥ 50)
    depends_on:
      - tag-expansion
    size: medium
    description:
      "tag-mac-capture: in bob-mac-capture, decode the task_tag rows, span hue, and
      auto_apply; reuse the TypeExpansionArm stack; paint the two-part spans; render a
      compact, bounded, scrollable TAGS menu; retire the off_clock mapping; gate on
      grammar ≥ 50; watch the exact-SHA macOS CI run to green."
proposed_by: bbugyi200.athena.research.6u.plan
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-15 09:44:59
status: wip
---

- **PROMPT:**
  [prompts/202612/percent_o_tag_family.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/percent_o_tag_family.md)

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                                            | Why                                                                                                                                                           |
| ------------ | ------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| derives-from | research:202612/percent_o_tag_family/percent_o_tag_family__final.md | Lead synthesis of five research reports for vault task ^o-tag-directive; its recommended solution and requirement adjustments R1-R8 are this plan's baseline. |

<!-- sase:links:end -->

# Plan: `%o:<tag>` — one capture directive for the task-tag family

## Why and sources

Vault task `~/bob/bob.md#^o-tag-directive` asks for:

- `%o:<tag>` as the capture directive for any supported tag, including `#agent`, so `%a`
  migrates to `%o:agent`;
- tags configured in the chezmoi repo;
- `%o:` (or `%o;`) opening a completion menu of every supported tag;
- the tag fully expanding as soon as enough characters identify it uniquely.

The research swarm answered with **build, now**. Read the lead report before you start
any phase:
`sase artifact read research:202612/percent_o_tag_family/percent_o_tag_family__final.md "<why>"`.
If the label does not resolve, use the linker's `…/percent_o_tag_family.md` or the
snapshot ref `file:explicit:27d81cf0da7e65f1a8f48ca7`. Its argument in short:

- The per-tag pattern has already cost about 3.3k lines (`%o` `e9126cf44`, `%a`
  `8e9839b5f`) and has already drifted: the Mac never painted `agent_request`.
- `%a` has never shipped. `git merge-base --is-ancestor 8e9839b5f v0.9.1` is false; the
  planner re-verified this at `c1cbd7b82`, and v0.9.1 is still the newest tag. So
  retiring `%a` breaks no released contract. `%o` has shipped, in v0.9.0 and v0.9.1.
- Letters don't scale: ten `%` letters are already claimed, and `#hide`, `#agent_plan`,
  `#agent_research`, and `#on` have no gesture.
- A closed vocabulary turns the silent `#agnet` typo into a parse-time refusal with a
  near-name rewrite.

This plan adopts the report's recommended solution and requirement adjustments as the
baseline:

- **R1** CHANGED: bare `%o` stops writing `#off`. It is incomplete, opens the menu, and
  refuses at commit with a one-click `%o:off` rewrite. See decision `bare_percent_o`.
- **R2** "Supported" means a closed catalog: the five always-parsing built-ins plus
  `capture.tags`. It is never scraped from the vault and never free-form.
- **R3** `%o;` is an editor rewrite alias only.
- **R4** "Expand when unique" uses the existing `auto_apply` contract, extended to a
  `task_tag` context.
- **R5** One line can hold several distinct `%o:<tag>` tokens.
- **R6** v1 is new-task-only.
- **R7** `%a` retires with a teaching rewrite.
- **R8** The seed catalog has six tags, including `hide`.

The report was generated after this request launched. Nothing here claims Bryan has
reviewed it; plan approval is his review.

### Report questions: embedded vs. settled

The report closes with eight open questions. The validator allows five plan decisions,
so the four with real preference or design weight are embedded: `bare_percent_o`,
`seed_catalog` (which folds in the accelerator question), `edge_configured_tag`, and
`stage1_menu`. The other four are settled here at the report's recommended default. Flag
any of them in review to change it.

- **Existing-task tagging: deferred.** v1 refuses `@route:id %o:<tag>` with the
  existing-task copy, as `%o` and `%a` do today. Including it would reopen
  `decisions:capture-reserves-clock-tags` and `decisions:capture-percent-o-writes-off`,
  and it needs the guarded task-edit path, which would change this epic's phase graph.
  It is follow-up 1.
- **Mixed-order raw-tag guard: included,** diagnostics-only. Descope it freely if it
  grows.
- **Config key: `capture.tags`.** It is an ordered sequence of strings or
  `{tag, description, accelerator}` maps. Revisit a top-level `tags:` block when a
  second consumer exists.
- **Accelerators:** folded into `seed_catalog`.

`memory_decision_records` defaults to **false**. The report proposed the two new
decision records, and the original request did not ask for memory changes, so this
companion's contract keeps them out of scope unless a reviewer says yes. **The
consequence matters:** if R1 ships and the toggle stays off,
`decisions:capture-percent-o-writes-off` still reads "`%o` … writes canonical `#off`", a
rule future planners would read as binding. Each phase that would have written a record
then logs a `PROPOSED FOLLOW-UP:` naming the stale claim. Answer yes to record the
family and expansion decisions as part of this epic.

### Governing decisions

| Decision                                                                                                                                                                                                  | How it governs this plan                                                                                                                                    |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `decisions:capture-percent-o-writes-off`                                                                                                                                                                  | Superseded in part by R1 (see `memory_decision_records`). Its free-edge-hash and existing-task clauses stand.                                               |
| `decisions:capture-reserves-clock-tags`                                                                                                                                                                   | Free edge `#off`/`#on`/deprecated aliases stay reserved task tags; the existing-task refusal stands.                                                        |
| `decisions:capture-task-directives-are-line-owned`                                                                                                                                                        | `%o:<tag>` is line-owned at either edge; retired spellings refuse with `DiagnosticRewrite`s, never silent aliases.                                          |
| `decisions:capture-sigils-say-where-what-how`                                                                                                                                                             | `%` says how; free edge `#` stays the type sigil, so `#hide` is not overloaded (see `edge_configured_tag`).                                                 |
| `decisions:capture-expands-unique-type-prefixes`, `decisions:type-accelerators-claim-one-letter`, `decisions:route-scopes-expand-unique-word-boundary-matches`, `decisions:route-scopes-cover-task-homes` | Gates and Mac reflexes reused for the `task_tag` context: Bob proves uniqueness over the full domain, the reparse proves the edit, and claimed letters win. |
| `decisions:capture-type-expansion-types-the-lead`                                                                                                                                                         | Tags have no lead; that clause does not apply.                                                                                                              |
| `decisions:mac-capture-is-a-thin-client`                                                                                                                                                                  | The Mac decodes and presents; it learns no grammar or tag vocabulary.                                                                                       |
| `decisions:capture-keystrokes-have-latency-budgets`                                                                                                                                                       | Each lane-touching phase names its lanes and records `scripts/dev/bench_capture` before and after; zero vault I/O per keystroke.                            |
| `decisions:off-clock-follows-tag-then-note-default`                                                                                                                                                       | Unchanged: `%o:off`/`%o:on` only write the tags it reads.                                                                                                   |
| `decisions:bob-cli-releases-ride-a-daily-train`                                                                                                                                                           | Never edit `Cargo.toml` versions or `CHANGELOG.md`; mark the grammar break `!`.                                                                             |

### Where the code differs from the report (follow the code)

The planner verified the load-bearing claims at `c1cbd7b82`. These hold:
`GRAMMAR_REVISION = 49` (`capture_language/mod.rs:129`); `classify_offclock`/
`classify_agent_request` in `directive.rs`; the twin `offclock_policy.rs` (76 lines) and
`agent_request_policy.rs` (89 lines); the two splices in `capture/plan.rs` near
L3433–3503; the tolerant per-key loaders in `config/capture.rs`; the
`expand_semicolon_colon_alias` precedent in `rewrite.rs`;
`agent_tags::refuse_added_for_agent`; `clock_tags::line_clock_tag`; and the optional
per-span fields on `CaptureParseSpan`. Three adjustments:

1. **Hue.** The `Hue` palette (`pomodoro_homes/palette.rs`) has no gray. Tag hue reuses
   that enum: `agent*` → `violet`, `on` → `green`. For `off`, `hide`, and every personal
   tag the field is **omitted**, and the Mac paints its muted tag ink. This mirrors how
   `ThemeRef.hue: Option<Hue>` expresses mutes.
2. **Bare-is-incomplete.** The report cites `%z` as the precedent, but bare `%z`
   classifies as `Complete { Snooze { raw: "" } }` in the lexer. Its incompleteness
   lives in `editor_parse.rs` (~L240). Bare `%o`/`%o:` should be modeled explicitly
   instead of copying that split: the lexer returns a `TaskTag` occurrence with no name;
   the editor reports `needs: ["task_tag"]`; strict capture refuses.
3. **Write order today.** The current splices always write `#off` before `#agent`,
   whatever order the user typed. Phase `tag-kind-unify` keeps that fixed order for
   parity; phase `tag-directive-grammar` switches to typed order. Only the
   `%o:off %o:agent` ≡ `%o %a` parity is required.

## Design (shared by every phase)

### Token forms (grammar 50)

| Typed at a line edge                            | Result                                                                                                                                                                                                           |
| ----------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `%o:agent`                                      | Writes `#agent` after the title. Complete even though `agent` prefixes two longer names.                                                                                                                         |
| `%o:AGENT`                                      | Same. Matching ignores ASCII case; the canonical configured spelling is written.                                                                                                                                 |
| `%o:hide`                                       | Writes `#hide` while `hide` is in the catalog.                                                                                                                                                                   |
| `%o` · `%o:`                                    | Incomplete. The editor reports `needs: ["task_tag"]` with no error, and the menu opens. Strict capture/dry run refuses with `incomplete_task_tag`; bare `%o` also carries a transition rewrite to `%o:off` (R1). |
| `%o;agent` (CLI or paste)                       | Invalid; rewrites to `%o:agent`. In the editor, `;` becomes `:` live (phase `tag-menu`).                                                                                                                         |
| `%oagent` · `%o:#agent` · `%agent_plan`         | Invalid; rewrites to `%o:<tag>` when the remainder names a catalog tag. No rewrite is offered for a remainder that isn't a tag.                                                                                  |
| `%off` / `%on`                                  | Invalid; rewrites to `%o:off` / `%o:on`.                                                                                                                                                                         |
| `%o:offclock` · `%o:off-clock` · `%o:untracked` | Invalid (deprecated aliases); rewrites to `%o:off`.                                                                                                                                                              |
| `%o:agnet`                                      | `tag_not_configured` with a near-name rewrite (edit distance, as the type menu does).                                                                                                                            |
| `%o:ref` · `%o:task` · `%o:prj` …               | `tag_bob_owned`, naming which writer owns the tag.                                                                                                                                                               |
| `%a` (and `%a<rest>`)                           | `retired_agent_marker`: "`%a` is now `%o:agent`", with a rewrite.                                                                                                                                                |
| Edge `#hide` (configured, not a type)           | The type refusal teaches `%o:hide`, with a rewrite (phase `tag-catalog-config`).                                                                                                                                 |
| Mid-line `50%o:x` · `\%o:agent` · inside code   | Prose or literal, unchanged.                                                                                                                                                                                     |
| `%s:3`                                          | Keeps its teaching refusal. The colon separates _named_ arguments only; numeric directives stay glued.                                                                                                           |

Bob-owned tags, refused as catalog entries and as `%o:` names: `task`, `prj`,
`prj_is_blocked`, `ref`, `chapter`, `awaiting_reply`, `unacked`, `now`, and the
deprecated clock aliases `offclock`, `off-clock`, `untracked`. Each has a writer with
invariants. `gtd`, `pre`, and `post` are allowed but not seeded: they belong in the lead
slot for checklist glyphs, which v1 does not write. Docs note that caveat.

**Name rule.** ASCII letters, digits, `_`, `-`, and optional `/`-separated nonempty
segments. At least one non-digit; no `#`; no whitespace.

### One resolver, four surfaces

`capture-parse`, completion's disabled rows, `capture --dry-run`, and commit ask the
same questions in the same order:

1. Was a name typed? If not: incomplete.
2. Is the name in the catalog? If not: `tag_not_configured` with near names.
3. Is this a new-task line? If not: a shape refusal from `task_tag_policy`, saying what
   the item writes instead.
4. Is there a conflict or a guard? If so, refuse.

Only a clean pass writes. Conflict codes:

- `duplicate_capture_marker` (kept);
- `tag_conflict {group: clock|agent}`, replacing `off_clock_conflict`;
- `agent_request_refused` (kept, via `agent_tags::refuse_added_for_agent` on dry run and
  writes).

New codes: `tag_not_configured`, `tag_bob_owned`, `incomplete_task_tag`,
`retired_agent_marker`.

Conflicts read the owning line the way the vault reads it: `clock_tags::line_clock_tag`,
`agent_tags::line_tags`, and a boundary-aware plain-tag reader that skips code and
Markdown links. So a typed `#on` in the title conflicts with `%o:off`, and a typed
`#agent_plan` conflicts with `%o:agent`.

Groups:

- `clock` = {off, on}. At most one per line, and it conflicts with any typed clock tag
  (or deprecated alias).
- `agent` = {agent, agent_plan, agent_research}. At most one agent mode per task.
- Everything else is ungrouped; only exact duplicates conflict.

**Lexer purity.** The lexer stays syntactic. It yields `DirectiveKind::TaskTag` with the
raw name (or none). Catalog resolution happens in the line/item layer, where config is
available, so `classify_token` never needs config.

### Catalog

`TaskTagCatalog` is built once per process and passed to the strict, editor, completion,
and dry-run paths. Its entries are ordered. Each entry has:

- `name` (canonical spelling)
- `description`
- `accelerator` (`Option<char>`)
- `origin` (`builtin` | `config`)
- `group` (`clock` | `agent` | none)
- `hue` (`Option<Hue>`)
- `listed` — menu membership. Unlisted built-ins still parse and still compete for
  uniqueness, but they are never an expansion target, per the hidden-type rule in
  `decisions:capture-expands-unique-type-prefixes`.

Built-in default (key absent), per `seed_catalog` (default `six_agent_a`): `agent`
(accelerator `a`), `agent_plan`, `agent_research`, `off`, `on`, `hide`. The same choice
sets the chezmoi block, so the default and Bryan's config agree. The five reserved
built-ins (`agent`, `agent_plan`, `agent_research`, `off`, `on`) always parse, even when
a configured list leaves them out.

### Wire (JSON `schema_version` stays 1; fields are additive)

- **Span kinds:** `task_tag_sigil` (`%o:`) plus `task_tag` (the name), with an additive
  `hue` and an additive `tag` (canonical `#name`) on the `task_tag` span. The
  `off_clock` and `agent_request` span kinds retire.
- **Need:** `task_tag`.
- **Completion context:** `task_tag`. Rows carry `tag`, `name`, `summary`,
  `description`, `origin`, `accelerator`, `hue`, `disabled_reason`, `replacement` (the
  whole `%o:…` token), and `cursor_after`.
- **Intents:** `task_tags: [{name, tag, origin}]` wherever intents are exposed.

### Keystrokes on the seed catalog (`\` is the unshifted `%` alias, `;` the unshifted `:`)

| Goal              | Keys    | Why it works                                                                  |
| ----------------- | ------- | ----------------------------------------------------------------------------- |
| `#agent`          | `\o;a`  | `agent` claims accelerator `a`                                                |
| `#agent_plan`     | `\o;p`  | unique segment `plan`                                                         |
| `#agent_research` | `\o;r`  | unique segment `research`                                                     |
| `#off`            | `\o;of` | `o` is ambiguous with `on`; `of` is unique (`\o;o` under `six_agent_a_off_o`) |
| `#on`             | `\o;on` | exact name; Return submits                                                    |
| `#hide`           | `\o;h`  | unique prefix                                                                 |

### What "beautiful" means concretely

- **Draft.** The token reads as two parts: `%o:` in a receded directive tint, and the
  name in Bob's `hue`. The token stays `%o:agent` until commit, because rewriting it to
  `#agent` mid-draft would break spans and Backspace. The dry-run preview shows the real
  spliced `#agent`.
- **Menu.** The header is **TAGS**, with compact rows: a hue-tinted `#name`, a one-line
  summary ("Tag this task #agent"), and the accelerator letter underlined at its
  boundary. Disabled rows stay visible, greyed, with their reason ("#on — #off is
  already on this line"; "#agent — agents cannot request agents"). Rows carry no vault
  data, so the menu opens instantly.
- **Vault.** Tags land at the end of the title, byte-identical to a hand-typed trailing
  tag.
- **User-facing copy.** Say "Tag". Don't say "Obsidian tag": everything Bob writes is
  Obsidian. The wire says `task_tag`.

## Phases

### Phase `tag-kind-unify` (medium) — refactor, zero behavior change

Make the per-tag pattern generic before the grammar changes, so the `!` commit is small
and its diff is about behavior.

- `capture_language/directive.rs`: replace `DirectiveKind::OffClock` and
  `DirectiveKind::AgentRequest` with `DirectiveKind::TaskTag { name: TaskTagName }`.
  `%o` lexes as `off` and `%a` as `agent`. `occurrence_family`,
  `has_other_task_family_on_line`, and `duplicate_task_family_message` key off the tag
  group instead of two literal families, but produce today's exact copy for `%o`/`%a`.
- `model.rs`, `item.rs`, `editor_parse.rs`, `editor_model.rs`, `line.rs`: replace the
  two `Option<…Intent>` fields in `TerminalMarkers`/`SeenMarkers` (and their mirrors)
  with ordered `task_tags: Vec<TaskTagIntent>`, each with its span. Audit every consumer
  of the old flags, including:
  - `clip_placement.rs`, `drawer_bullet.rs`, `notebook.rs`, `record.rs`,
    `target_runs.rs`, `draft.rs`, `tokens.rs`;
  - the planners in `capture/` (`note_pull.rs`, `project_note.rs`,
    `relation_gesture.rs`, `meet_event_run.rs`, `output.rs`, `budget.rs`).

  (`git grep -n 'off_clock\b\|agent_request\b' src/native/capture*` lists them all.)
  Keep span kinds `off_clock`/`agent_request` on the wire for now.

- Create one `src/native/task_tag_policy.rs`, replacing `offclock_policy.rs` and
  `agent_request_policy.rs`. Its shape refusal is parameterized by token and tag, and
  its message table yields today's exact strings for `%o` and `%a`. Keep the
  `capture_shape` mapping.
- `capture/plan.rs`: one validated splice loop over `task_tags` replaces the two suffix
  splices. Keep the fixed `#off`-then-`#agent` order and every current refusal path and
  message.
- Add `src/native/task_tags.rs`: a static built-in table of the five reserved names
  (name, group, hue, description). `clock_tags.rs`, `agent_tags.rs`, and
  `reserved_tags.rs` stay the vault readers; reference their constants rather than
  duplicating strings.

**Acceptance.**

- `cargo test` passes with no expectation edits outside unit tests of moved private
  helpers.
- New byte-parity tests run on a frozen minute with full-line compares: `%o`, `%a`,
  `%o %a`, and `%a %o` produce today's bytes.
- `capture-parse`, `capture-complete`, and `capture --dry-run` JSON for a fixture set of
  `%o`/`%a` drafts is unchanged.

Commit as `refactor(capture): …`. Record `scripts/dev/bench_capture` before and after
(expect noise only).

### Phase `tag-directive-grammar` (large) — `feat(capture)!`, grammar 50

1. **Catalog plumbing.** Add a `TaskTagCatalog` type (fields above) with
   `TaskTagCatalog::builtin()`, the six-tag default per `seed_catalog`. Thread it
   through `capture-parse`, `capture` (strict and dry run), `capture-complete`, and
   `capture-rewrite`, built once per process next to the existing type-config load. It
   gives:
   - lookup that ignores ASCII case and returns the canonical name;
   - near-name suggestions (reuse the type menu's near-name helper);
   - the Bob-owned blocklist with each tag's owning writer;
   - group and hue.

   Phase `tag-catalog-config` only swaps in a loader.

2. **Lexer** (`directive.rs`). Replace the `%o`/`%a` prefix branch with the `%o` family
   classifier and the retirement forms in the token table. The registry keeps one `%o`
   spec: name "Tag", summary "Add a tag to this task", replacement `%o:`. `%a` leaves
   the registry and becomes a retired form (`retired_agent_marker`). `%<tagname>`
   teaching rewrites apply only to tokens no registered directive claims.
3. **Resolver** in `task_tag_policy.rs`, run in the shared order above on every surface:
   - several distinct tags per line (R5);
   - duplicates refuse with `duplicate_capture_marker`;
   - `tag_conflict {group}` against the other directive tokens _and_ the line's typed
     tags;
   - the new-task-only shape refusal (settled: existing-task tagging is deferred);
   - the `agent_tags::refuse_added_for_agent` check kept on dry run and writes.
4. **Splice.** Write tags after the title in typed order, using the canonical spelling,
   byte-identical to hand-typed trailing tags. Body-dependent freshness checks see the
   projected body.
5. **Wire.**
   - Spans: `task_tag_sigil` plus `task_tag` with `hue`/`tag`; `off_clock` and
     `agent_request` retire.
   - Need: `task_tag`.
   - Diagnostics codes as listed above, each with its `DiagnosticRewrite` where the
     table gives one.
   - `GRAMMAR_REVISION = 50`.
6. **Stage-1 `%` menu** (`capture_complete/directives.rs`). Per `stage1_menu`, one
   Task-group Tag row (`%o:`, no trailing space, `cursor_after` at the end) replaces the
   Off-clock and Agent rows; its detail previews the first few catalog names. The
   chaining into Stage 2 arrives in phase `tag-menu`; until then `%o:` shows no rows,
   and typing the full name works.
7. **Mixed-order guard** (settled: include, descope freely if it grows).
   `Review %o:agent #off` refuses with a ranged "put the tag directive last" correction.
   Diagnostics only; no transparency-predicate change.
8. **Docs** (read `sase/memory/docs.md` first; run `just docs-gen` and
   `just docs-check`):
   - `docs/capture.md`: the Directives table, a new "Tags (`%o:`)" section, and the
     grammar log entry for 50;
   - `docs/reference/capture-syntax.md`: the `%o` and `%a` cards become one `%o:<tag>`
     card;
   - `docs/reference/compatibility.md`: bare `%o` no longer writes `#off`, `%a` retired
     before ever releasing, `%o:<tag>` added;
   - `docs/reference/json-outputs.md`: new span kinds, need, codes, and intents;
   - the generated `docs/reference/cli/capture*.md` pages;
   - `docs/_meta/search_smoke.yml`: `%a` → `%o:`;
   - `docs/records.md` and `docs/task-status-hooks.md` where they name `%a`.
9. **Tests** (extend `tests/cli/capture/offclock.rs` and `agent_tags.rs`, or fold them
   into a new `task_tags.rs`):
   - byte parity: `%o:off` ≡ old `%o`; `%o:agent` ≡ old `%a`; `%o:off %o:agent` ≡
     `%o %a`;
   - every token-table row, including `%s:3` still teaching `%s3`;
   - conflicts against typed line tags, and the agent-signer refusal;
   - UTF-8 offsets after emoji, CRLF items, nested `/` tags (unit-level, with a
     constructed catalog), and escaped `\%o:`;
   - template-row rollback: a failing row leaves the batch unwritten;
   - capture-parse span and need payloads.
10. **Bench.** Run `scripts/dev/bench_capture` before and after for the `capture-parse`,
    dry-run, and `capture-complete` lanes. A >20% regression blocks landing
    (`decisions:capture-keystrokes-have-latency-budgets` claim 6).
11. **Follow-ups.** Record `PROPOSED FOLLOW-UP:` notes on this phase's bead: tagging
    existing tasks from capture, and the other report follow-ups listed below.

> [!decision] bare_percent_o = keep_off Bare `%o` stays `Complete` and writes `#off`,
> with byte parity to v0.9.1. `%o:` is the only incomplete form. The Stage-1 menu keeps
> an Off-clock row (`%o`) beside the Tag row (`%o:`), and docs describe `%o` as
> shorthand for `%o:off`. The `incomplete_task_tag` transition rewrite to `%o:off` is
> not needed, and the `memory_decision_records` family record then extends
> `decisions:capture-percent-o-writes-off` instead of superseding its claim.

Under `memory_decision_records = true`, after the code lands, add the strand
`decisions:capture-percent-o-tags-tasks` through `/sase_memory_write`. It states:

- Applies to: bob-cli capture and Bob Mac Capture.
- Claim: one catalog directive; the built-ins always parse; bare `%o` and `%a` are
  retired with rewrites; new-task-only.
- Why, with the rejected alternatives: per-tag letters, overloading edge `#`, `%#tag`,
  glued `%otag`, free-form tags, and keeping bare `%o`.
- Cost: grammar 50, and 4-key off-clock.
- Reopens when: existing-task tagging, or a second vocabulary consumer.
- Evidence: this plan, the research label, and the commit.

Then mark `decisions:capture-percent-o-writes-off` `superseded-in-part` with
`superseded_by` and a `[[…]]` back-link that states what was retired. Run
`sase memory init`. Under `false`, record a `PROPOSED FOLLOW-UP:` naming the stale
claim.

### Phase `tag-catalog-config` (medium) — `capture.tags`

- `config/capture.rs`: add a `load_task_tags_config`, independent of sibling keys and
  tolerant like the `route_scopes`/`type_accelerators` loaders. It parses an ordered
  sequence whose entries are a bare string or a map `{tag, description, accelerator}`.
  Per-entry validation warns and skips, never dropping the list. It warns on:
  - a bad name (name rule);
  - a Bob-owned name (naming its writer);
  - a duplicate name (case-insensitively);
  - an accelerator that isn't one ASCII letter occurring in the name;
  - a duplicate accelerator;
  - a name that equals a configured type name, ignoring case, in either direction. The
    tag entry is skipped and the warning names both.
- Semantics:
  - Absent key → `TaskTagCatalog::builtin()`.
  - Present key → authoritative for menu membership, order, descriptions, and
    accelerators.
  - The five built-ins always parse. When unlisted they are `listed: false`: they still
    compete for uniqueness, but they are never an expansion target or a menu row.
  - Personal tags get origin `config` and no hue (`color:` is a follow-up).
- Warnings surface wherever existing capture-config warnings surface (`warnings` on
  `capture-complete`/`capture-parse`, stderr on `capture`). Older bob builds ignore the
  key.
- Edge-tag teaching, per `edge_configured_tag`: when an edge `#word` fails as a type
  (`type_not_configured` in `capture_complete/task_types.rs` and the parse/commit type
  refusal) but names a catalog tag, the refusal teaches "`#hide` is a tag, not a task
  type — write `%o:hide`", with a rewrite that replaces the `#word` token. Configured
  names never become reserved edge hashes.
- Docs: `docs/configuration.md` (a `capture.tags` entry with the example block), the
  "Tags" section of `docs/capture.md`, and the `gtd`/`pre`/`post` lead-slot caveat.
- Tests:
  - loader unit tests for every warning;
  - an end-to-end personal tag via a fixture config;
  - an unlisted built-in still parsing;
  - a type collision;
  - edge `#hide` teaching;
  - old-build-style config without the key.

  Bench: the parse lane, before and after.

### Phase `tag-menu` (medium) — the TAGS menu

- `capture_complete/`: add a `task_tag` completion context, wired like `snooze`
  (`model.rs` `Candidates::TaskTag`, `engine.rs` dispatch, a new `task_tags.rs` rows
  module). `%o`, `%o:`, and `%o;` (before the rewrite lands) open it, and bare `%o`
  replaces itself with `%o:` on accept.
- **Rows** are config-only (no vault reads), with the wire fields above.
  - Empty query: catalog order, with `initial_selection: "none"` (matching bare `#`,
    `%`, `%z`). Also use `"none"` when the query is already an exact complete tag at the
    token end, so Return submits instead of re-accepting.
  - Typed query ranks: accelerator → exact → prefix → segment → substring. Substring
    rows are listed but never count as proof.
  - Disabled rows stay visible with their resolver reason (duplicate, `tag_conflict`,
    agent guard, shape).
- **Stage-1 chaining.** Accepting the Tag row inserts `%o:` with its `cursor_after` and
  opens the `task_tag` context on the next completion call. Follow the existing
  chained-menu precedent (the `%z` → snooze-values chain).
- **Rewrite alias** (`capture_language/rewrite.rs`, `alias_tip.rs`): add
  `AliasId::TaskTagColon` (`;` → `:`), firing only where the swap yields the `task_tag`
  context at the token end. Mirror `expand_semicolon_colon_alias`'s allowed-context
  check. Protect `@route;`, lone `;`, record values, and every existing `;` alias.
  Include its alias tip.
- **Shell.** `capture_complete/shell.rs` gets a zsh `tags` group with `nospace`
  continuation on `%o:`.
- Docs: the `docs/capture.md` "Tags" menu and alias text, the `json-outputs.md`
  candidate fields, and the generated `capture-complete`/`capture-rewrite` pages.
- Tests:
  - completion payloads and both `initial_selection` rules;
  - disabled reasons;
  - Stage-1 → Stage-2 chain;
  - alias firing and non-firing cases;
  - shell `nospace`.

  Bench `capture-complete` and `capture-rewrite` before and after; expect sub-ms per
  lane.

### Phase `tag-expansion` (medium) — expand as soon as unique

- `capture_complete/auto_apply.rs`: make `task_tag` an eligible context with its own
  proof. Competitors are the **full** catalog, including unlisted built-ins and disabled
  rows:
  1. a claimed `accelerator` letter;
  2. else a unique full-name prefix;
  3. else a unique `_`/`-`/`/` word-boundary segment prefix (route-scope rule B, plus
     `/` for nested tags);
  4. else the menu stays.

  Reuse the existing helpers: `segment_starts`, `letters_after_match`, `peel`, and
  `reparse_matches`.

- Gates carried over:
  - a nonempty, unquoted, unescaped query at the token end;
  - a target row that is visible, enabled, and listed;
  - a replacement that changes the draft;
  - a reparse that adds no diagnostic and yields a complete `task_tag` naming the
    target.

  Tag-specific rules:
  - **No trailing space.**
  - `overtype` carries the rest of the name, so continued letters are absorbed: `%o:a` →
    `%o:agent`, then `_p` → `%o:agent_plan`, and typing `%o:agent_plan` in full both
    work with zero Backspaces.
  - `peel` is the token minus its last character.
  - Expansion never submits.
  - Submission always revalidates the exact canonical name, so a stale or pasted `%o:r`
    never means research.

- Rows report `accelerator` as the claimed letter, or the shortest proving query, for
  the underline.
- Docs: `docs/capture.md` "Tag expansion", with the keystroke table above.
- Tests:
  - the accelerator beats a shared prefix;
  - segment matches;
  - an exact name that prefixes longer names stays a menu at `%o:agent`, with initial
    selection `none`;
  - drift fails safe: adding `hint` turns `h` back into a menu;
  - unlisted and disabled rows compete;
  - overtype and peel payloads.

  Bench `capture-complete` before and after.

- Under `memory_decision_records = true`, add
  `decisions:task-tags-expand-unique-matches` through `/sase_memory_write`, and mark
  `decisions:capture-expands-unique-type-prefixes` superseded in part (its eligible
  contexts clause) with a back-link. Under `false`, record a `PROPOSED FOLLOW-UP:`.

### Phase `tag-chezmoi-catalog` (xsmall)

Open the `chezmoi` linked repo with `/sase_repo` and follow its own agent instructions.
Inside `capture:` in `home/dot_config/bob/config.yml`, next to
`type_accelerators`/`route_scopes` (~L253–279), add:

```yaml
# Tags the %o:<tag> capture directive can write (docs/capture.md "Tags").
# Order here is the %o: menu order. Names omit '#'; quote "off"/"on" for
# YAML 1.1 readers. `accelerator` claims one letter of the name for instant
# expansion even when another tag shares the prefix. The built-ins (agent,
# agent_plan, agent_research, off, on) always parse when typed; listing them
# sets their menu position. bob refuses tags it writes itself (task, prj,
# ref, …). Older bob builds ignore this key.
tags:
  - tag: agent
    accelerator: a
  - agent_plan
  - agent_research
  - "off"
  - "on"
  - hide
```

Apply `seed_catalog`: drop `hide` under `five_agent_a`; write `off` as `- tag: "off"`
with `accelerator: o` under `six_agent_a_off_o`. Verify against a bob built from master:
`bob capture-complete --format json 'x %o:'` lists the rows in this order and reports no
warnings. Commit through that repo's workflow.

### Phase `tag-mac-capture` (medium) — bob-mac-capture

Open `bob-mac-capture` with `/sase_repo`. The Mac only decodes and presents; it gets no
grammar (`decisions:mac-capture-is-a-thin-client`). The symbol names below come from the
report; verify them in that repo.

- Gate on bob `grammar ≥ 50`. Decode the `task_tag` candidate fields and the span
  `hue`/`tag` with `decodeIfPresent`.
- Add `task_tag` to `CaptureTypeExpansionContext` and `absorbableOvertype`. A tag
  absorbs letters and `_`, and no trailing Space.
- Add `task_tag`/`task_tag_sigil` to `completionSpanKinds`, painting `%o:` in the
  receded directive tint and the name in Bob's hue (muted when absent). Retire the
  `off_clock` mapping.
- Reuse the whole `TypeExpansionArm` stack: undo group, peel, ⌘Z restore, overtype, and
  the ~350 ms Return grace.
- Render the TAGS menu as compact ~38 pt rows: hue-tinted `#name`, a secondary summary,
  the accelerator underlined at its boundary, and disabled rows greyed with their
  reason. Give the Stage-2 stack its own bounded, scrollable layout, tested with 6, 20,
  and 100 entries.
- Keep mixed versions degrading gracefully: older bob gets the old menu; newer bob on an
  older app falls back to `label ?? replacement`, and rewrite chips still work.
- Add fixtures for arm, peel, undo, absorption, Return grace, and mixed-version
  behavior.
- Gate first with `scripts/dev/macos-ci-check`. After every push, watch the exact-SHA
  macOS run to green with `/sase_monitor`. Mac acceptance is Mac-measured; athena floors
  never qualify.

## Cross-cutting rules for every phase

- Release train (`decisions:bob-cli-releases-ride-a-daily-train`): never edit
  `Cargo.toml` versions or `CHANGELOG.md`. Only `tag-directive-grammar` carries `!`.
  Every phase leaves master shippable, because the train may cut a release between
  phases. In particular, after `tag-directive-grammar` lands, `%o:` has no Stage-2 rows
  until `tag-menu`; full names, rewrites, and refusals must already work.
- Keystroke lanes stay config-sized: O(|catalog|) rows, zero vault I/O, and one
  in-memory reparse for a proposed expansion. Each lane-touching phase pastes
  `scripts/dev/bench_capture` before and after into its commit body or phase notes.
- Update bob on every host before advertising the shortcut: a grammar-49 bob suggests
  the wrong fix for `%o:` drafts.
- Docs follow `sase/memory/docs.md` (contracts and references own exact behavior) and
  `sase/memory/cli_rules.md`. Run `just docs-gen` and `just docs-check` in every phase
  that touches docs.

## Follow-ups (not this epic; phases record them as `PROPOSED FOLLOW-UP:` notes)

1. Tag existing tasks from capture (`@route:id %o:agent`). It needs its own decision
   record and the guarded task-edit path.
2. `slot: lead` for identity tags (`gtd`/`pre`/`post` and stage tags), so checklist
   glyphs render.
3. Per-tag `color:` in config, and an Obsidian mark for `#agent`.
4. An Obsidian "toggle tag" picker and/or a read-only `bob tags list -f json` that
   shares the vocabulary.
5. Recent unconfigured tags below the catalog, only if the closed menu feels limiting.
6. If the delegation settle rule ships, key it on capture provenance, never on the
   retired `%a` token.
7. Drop the bare-`%o` transition rewrite after a few release trains (under
   `bare_percent_o = retire`).
