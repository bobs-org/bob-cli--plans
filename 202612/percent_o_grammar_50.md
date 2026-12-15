---
tier: epic
title: Grammar 50 — the %o:<tag> directive and its retirements (child epic of bob-cli-yz.2)
goal: Land phase tag-directive-grammar of epic bob-cli-yz as four single-agent phases
  — a zero-behavior catalog plumbing refactor, one atomic feat(capture)! grammar-50
  break, coverage plus the mixed-order guard, and guide docs plus the authorized decision
  record — so phases tag-catalog-config and tag-menu can start from a shipped grammar
  50.
phases:
- id: catalog-plumbing
  title: TaskTagCatalog and its plumbing, with no behavior change
  depends_on: []
  size: medium
  description: 'catalog-plumbing: refactor(capture), grammar stays 49. Add TaskTagCatalog
    (six-tag built-in default, case-insensitive lookup, near names, Bob-owned blocklist
    with owners, name rule), thread it through CaptureParseOptions/EditorParseOptions
    and the capture-parse, capture, capture-complete, and capture-rewrite entry points,
    and move task_tag_policy and the line layer onto catalog entries. Byte-identical
    output; bench before and after.'
- id: grammar-break
  title: The grammar-50 break — %o:<tag> lexer, resolver, typed-order splice, wire
  depends_on:
  - catalog-plumbing
  size: medium
  description: 'grammar-break: feat(capture)!, GRAMMAR_REVISION 50, one atomic commit.
    The %o family lexer and retirement forms, the shared four-step resolver, typed-order
    splice, task_tag_sigil/task_tag spans with hue and tag, need task_tag, the new
    codes, the Stage-1 Tag row, CLI help plus regenerated reference pages, compatibility
    and json-outputs contract docs, every existing test migrated, core tests, and
    bench.'
- id: coverage-and-guard
  title: Edge-case coverage and the mixed-order guard
  depends_on:
  - grammar-break
  size: medium
  description: 'coverage-and-guard: test(capture) plus feat(capture). CLI-level coverage
    of every token-table row and the edge cases (UTF-8 after emoji, CRLF, nested /
    tags with a constructed catalog, escaped and mid-line forms, template-row rollback,
    conflict matrix, agent signer, capture-parse payloads), and the diagnostics-only
    "put the tag directive last" guard (descope freely). Bench the parse lane.'
- id: docs-and-records
  title: Guide docs and the %o:<tag> decision record
  depends_on:
  - coverage-and-guard
  size: medium
  description: 'docs-and-records: docs/capture.md (Directives table, a Tags (%o:)
    section, grammar log), the one %o:<tag> card in docs/reference/capture-syntax.md,
    search smoke, records.md, task-status-hooks.md, and a sweep of every remaining
    %a / bare-%o mention; then, through /sase_memory_write, the authorized strand
    decisions:capture-percent-o-tags-tasks and the superseded-in-part mark on decisions:capture-percent-o-writes-off,
    then sase memory init.'
proposed_by: bbugyi200.athena.bob-cli-yz.2
proposed_with: claude/opus
parent_bead: bob-cli-yz.2
create_time: 2026-12-15 11:05:31
status: done
bead_id: bob-cli-yz.2.1
---

- **PROMPT:** [prompts/202612/percent_o_grammar_50.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/percent_o_grammar_50.md)
- **PARENT:** [202612/percent_o_tag_family.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/percent_o_tag_family.md)
- **BEAD:** [bob-cli-yz.2.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-yz/bob-cli-yz.2.1.md)

# Plan: grammar 50 — the `%o:<tag>` directive and its retirements

## Context

This is the child epic for phase bead `bob-cli-yz.2` (phase `tag-directive-grammar`) of
epic `bob-cli-yz`, `plan:202612/percent_o_tag_family.md`. Every phase worker must read
that epic plan's "Design (shared by every phase)" section and its
`tag-directive-grammar` phase before starting. The research lead report it derives from
is at `research:202612/percent_o_tag_family/percent_o_tag_family__final.md`; if the
label does not resolve, read the snapshot `file:explicit:27d81cf0da7e65f1a8f48ca7` with
`sase artifact read`.

The phase is too large for one coding agent. It spans the lexer, a resolver shared by
four surfaces, the splice, the wire, the `%` menu, over 100 existing test lines across
six test files, CLI help, and contract docs. The grammar break must stay **one atomic
`feat(capture)!` commit**: a split break would cut a release with half a grammar, and
the epic allows only one `GRAMMAR_REVISION` bump. So the work splits around that commit.
Plumbing lands first with zero behavior change. Edge-case coverage and the guard follow
the break, and guide docs and the memory record land last.

`bob-cli-yz.1` (`tag-kind-unify`) has landed as `cb3b647af`. It already provides
`DirectiveKind::TaskTag { name }`, ordered `task_tags: Vec<TaskTagIntent>` intents, one
`src/native/task_tag_policy.rs`, one splice loop in `src/native/capture/plan.rs`, and
the five-entry `BUILTIN_TASK_TAGS` table in `src/native/task_tags.rs`. Grammar is still
49; span kinds are still `off_clock`/`agent_request`; tags are still written clock-first
whatever the typed order (`task_tags_in_group_order`).

### Final decisions inherited from epic `bob-cli-yz` (do not re-ask)

- `bare_percent_o = retire`: bare `%o` is incomplete. It never writes, and strict
  capture refuses it with a one-click `%o:off` rewrite.
- `seed_catalog = six_agent_a`: the built-in default is `agent` (accelerator `a`),
  `agent_plan`, `agent_research`, `off`, `on`, `hide`.
- `edge_configured_tag = teach`: belongs to `bob-cli-yz.3`; nothing here.
- `stage1_menu = one_tag_row`: one Tag row (`%o:`) replaces the Off-clock and Agent
  rows.
- `memory_decision_records = yes`: memory edits are authorized only for
  `decisions:capture-percent-o-tags-tasks`, `decisions:capture-percent-o-writes-off`,
  `decisions:task-tags-expand-unique-matches`, and
  `decisions:capture-expands-unique-type-prefixes`. This child epic writes **only the
  first two**. The other two belong to phase `tag-expansion` (`bob-cli-yz.5`). No other
  memory note may be edited.

### Governing decisions

- `decisions:capture-percent-o-writes-off`: superseded in part here (bare `%o` no longer
  writes `#off`). Its new-task-only and existing-clock-tag clauses stand.
- `decisions:capture-reserves-clock-tags`: free edge `#off`/`#on`, the deprecated
  aliases, and the agent request tags stay reserved task tags, never types.
- `decisions:capture-task-directives-are-line-owned`: `%o:<tag>` is line-owned at either
  edge. Retired spellings refuse with `DiagnosticRewrite`s, never silent aliases.
- `decisions:capture-sigils-say-where-what-how`: `%` says how; free edge `#` stays the
  type sigil.
- `decisions:off-clock-follows-tag-then-note-default`: unchanged; `%o:off`/`%o:on` only
  write the tags it reads.
- `decisions:capture-keystrokes-have-latency-budgets`: each phase that touches a lane
  records `scripts/dev/bench_capture` before and after. A >20% regression blocks
  landing. No per-keystroke vault I/O.
- `decisions:mac-capture-is-a-thin-client`: wire fields are additive; the Mac learns no
  grammar (its work is `bob-cli-yz.7`).
- `decisions:bob-cli-releases-ride-a-daily-train`: never edit `Cargo.toml` versions or
  `CHANGELOG.md`. Only `grammar-break` carries `!`. Every phase leaves master shippable.

### Rulings this child plan makes (where the epic left room)

1. **Catalog home.** `TaskTagCatalog` lives in `src/native/task_tags.rs` next to
   `BUILTIN_TASK_TAGS`, which stays the five _reserved_ names. `is_reserved(name)` means
   membership in that table and is never inferred from `origin`.
2. **`origin`.** It says where an entry came from. In the key-absent built-in default,
   all six entries (including `hide`) are `builtin`. `config` appears only once
   `bob-cli-yz.3` loads `capture.tags`.
3. **`tag_conflict` group.** `Diagnostic` has no per-code payload, so the wire carries
   code `tag_conflict` and the message names the group (`clock` or `agent`). No new
   `Diagnostic` field is added. `json-outputs.md` documents both groups under the one
   code.
4. **Intents on the wire.** No JSON surface exposes per-item directive intents today.
   `capture-parse` emits spans and diagnostics; the dry run emits the spliced
   `task_line`. So no `task_tags` intents field is added. The `task_tag` span's `tag`
   field carries the canonical spelling.
5. **Retired `%a` and `%<tagname>`.** Exact `%a` refuses with `retired_agent_marker`
   ("`%a` is now `%o:agent`") and rewrites to `%o:agent`. `%a` leaves the registry, so
   any other `%a<rest>` is just an unclaimed `%<word>` token. That gives the teaching
   rule below: `%agent_plan` rewrites to `%o:agent_plan`, `%apple` is
   `unknown_directive`, and `%A` stays unknown.
6. **`%<tagname>` teaching.** An edge `%<word>` that no registered directive claims (see
   `token_matches`: `%c<digits>`; exact `%n`/`%t`/`%l`; prefix `%s`/`%p`/`%z`/`%f`/`%o`)
   refuses as `unknown_directive`. When `<word>` names a catalog tag, it also gets the
   message "`%hide` is not a capture directive — write `%o:hide` to tag this task" and a
   rewrite. `%off` and `%on` are claimed by the `%o` prefix, but they get the same
   rewrite (`%o:off`/`%o:on`) from the `%o` family classifier.
7. **Deprecated clock aliases.** `%o:offclock`, `%o:off-clock`, and `%o:untracked`
   refuse with `tag_bob_owned`, naming them as deprecated `#off` spellings, and rewrite
   to `%o:off`. They are in the Bob-owned blocklist, so the resolver checks this case
   before the generic Bob-owned copy.
8. **Refusal precedence.** Grammar 49 checked clock tags first. Grammar 50 replaces that
   with typed order: the first typed `%o:<tag>` on a line reports first (existing-task
   copy, conflicts). `task_tags_in_group_order` is deleted.

## Phase `catalog-plumbing` (medium) — `refactor(capture)`, zero behavior change

The epic's phase-2 step 1 ("Catalog plumbing") ships on its own, the same way
`tag-kind-unify` did. That keeps the `!` diff about behavior.

1. **Type** (`src/native/task_tags.rs`):
   - `TaskTagEntry { name, tag ("#name"), description, accelerator: Option<char>, origin: TaskTagOrigin { Builtin, Config }, group: Option<TaskTagGroup>, hue: Option<Hue>, listed: bool }`.
   - `TaskTagCatalog { entries: Vec<TaskTagEntry> }`, with `TaskTagCatalog::builtin()`
     returning the six-tag default in the order `agent` (accelerator `a`), `agent_plan`,
     `agent_research`, `off`, `on`, `hide`. All six are listed with origin `builtin`.
     Hues: `agent*` violet, `on` green, `off` and `hide` none, reusing
     `BUILTIN_TASK_TAGS`.
   - `hide` gets group none and a description verified against how Bob treats `#hide`.
     Start from `capture_dependency_tasks::has_hide_tag` and the "hidden" fold in
     `docs/capture.md` (~L1656), for example "Hide this task from Bob's walks and agenda
     lists".
   - A shared `TaskTagCatalog::builtin_ref() -> &'static TaskTagCatalog` (`LazyLock`).
     When an options field is `None`, code uses it.
2. **Queries** (all `O(|catalog|)`, no I/O):
   - `lookup(raw)`: ASCII case-insensitive; returns the entry, so callers write
     `entry.name`/`entry.tag`.
   - `near_names(raw, limit)`: reuse `pomodoro_themes::similar::similar_to` or
     `note_tasks::bounded_levenshtein`, the type menu's helpers. Do not write a new
     edit-distance function.
   - `entries()` in catalog order.
   - `is_reserved(name)`.
   - A free function
     `bob_owned_tag(name) -> Option<BobOwnedTag { owner: &'static str, rewrite: Option<&'static str> }>`
     over `task`, `prj`, `prj_is_blocked`, `ref`, `chapter`, `awaiting_reply`,
     `unacked`, `now`, plus the deprecated clock aliases `offclock`, `off-clock`,
     `untracked` (rewrite `off`). Name each owning writer in user-facing terms ("capture
     writes `#task` on every task", "Gmail reply holds", …), and verify each against the
     writer module that emits it.
   - `valid_tag_name(name)`, the name rule: ASCII letters, digits, `_`, `-`, optional
     `/`-separated nonempty segments; at least one non-digit; no `#`, no whitespace.
   - `gtd`, `pre`, and `post` are allowed but not seeded.
3. **Threading.**
   - Add `task_tags: Option<&'a TaskTagCatalog>` to `CaptureParseOptions` and
     `EditorParseOptions` (`src/native/capture_language/model.rs`). `None` means
     `builtin_ref()`; document it like `route_scopes`. Update every struct literal,
     including `routing_off()` and the test helpers.
   - Build the catalog once per process next to the existing `load_route_scopes_config`
     call, and pass `Some(&catalog)`, in four places: `capture_parse.rs` (~L141),
     `capture/plan.rs` (~L301, strict and dry run), `capture_complete/engine.rs` (~L363)
     plus the directive request in `capture_complete/directives.rs`, and the
     `capture-rewrite` entry.
   - For now the construction line is `TaskTagCatalog::builtin()`. `bob-cli-yz.3` will
     swap in the loader there and nowhere else.
4. **Consumers.**
   - Thread the catalog to the line/item layer: the callers of
     `apply_line_task_directives` (`editor_parse.rs` ~L119/208, `item.rs` ~L100), the
     `task_tag_line_error` call (`editor_parse.rs` ~L306), `drawer_bullet.rs`/`item.rs`
     `first_existing_task_error`, and the `task_tag_policy::reject_*` callers in
     `capture/plan.rs` and `capture_complete/directives.rs`.
   - Switch those call sites from `task_tags::builtin(name)` / `&BuiltinTaskTag` to
     catalog lookups / `&TaskTagEntry`.
   - `classify_token` stays config-free (lexer purity).
   - With the built-in default, `off`/`agent` resolve exactly as before.
5. **Tests.**
   - Unit tests: order and accelerators of `builtin()`; `lookup("AGENT")` returns
     canonical `agent`; `lookup("#agent")` is `None`; `near_names("agnet")` includes
     `agent`; every blocklist name has an owner and only the aliases rewrite; the name
     rule accepts `a/b-c_1` and rejects `123`, `a//b`, `/a`, `a b`, `#a`; `is_reserved`
     covers exactly the five.
   - The existing `tests/cli/capture/task_tags.rs` parity suite and every other test
     must pass unchanged.
6. **Bench.** Run `scripts/dev/bench_capture` A/B on a release build, against the base
   and the change (parse-plain, parse-typed, complete-hash, rewrite-alias,
   dry-run-plain, dry-run-typed). Expect noise only, and paste the numbers into the
   commit body.

**Acceptance.**

- `just check` passes. The one exception is the known pre-existing `albums::prose_rules`
  proptest seed failure recorded on `bob-cli-yz.1`: if it reproduces identically on the
  clean base, note it and move on.
- No `.rs` test expectation changes.
- `capture-parse`, `capture-complete`, and `capture --dry-run` JSON is byte-identical
  for a handful of `%o`/`%a` drafts, compared base vs. change.
- Commit `refactor(capture): …`.

## Phase `grammar-break` (medium) — `feat(capture)!`, grammar 50, one commit

This is the epic's `tag-directive-grammar` steps 2–6, 9 (core), and 10, plus the
contract half of step 8. Everything below lands in **one** commit, so master is never
half grammar 50. After it lands, `%o:` shows no Stage-2 rows until `bob-cli-yz.4`, but
full names, rewrites, and refusals all work.

1. **Lexer** (`capture_language/directive.rs`). `classify_token` stays config-free.
   - The registry keeps one `%o` spec: name "Tag", summary "Add a tag to this task". The
     Stage-1 replacement is `%o:`, set in the completion row, not in the spec. `%a`
     leaves `DIRECTIVE_SPECS`.
   - `unknown_directive_error`/`incomplete_directive_error` list `` `%o:<tag>` `` in
     place of `` `%o` ``, `` `%a` ``.
   - The `%o` family classifier yields one of:
     - a complete `TaskTag` occurrence carrying the raw typed name (`%o:<name>`, any
       case);
     - an **incomplete task tag**: bare `%o` and `%o:`, with a flag distinguishing bare
       `%o`, which is the one that gets the `%o:off` transition rewrite;
     - `Invalid`: `%o;<x>` rewrites to `%o:<x>`, and `%o;` to `%o:`. `%off` and `%on`
       rewrite to `%o:off`/`%o:on`.
     - a syntactic "malformed tag" form carrying the remainder: `%o<rest>` with no
       colon, and `%o:#<rest>`. The resolver attaches the `%o:<tag>` rewrite only when
       the remainder names a catalog tag.
   - Model the incomplete form explicitly (for example
     `DirectiveKind::TaskTag { name: Option<TaskTagName>, bare: bool }`, or a dedicated
     occurrence). Do not copy `%z`'s Complete-then-editor-incomplete split.
   - Exact `%a` yields `retired_agent_marker` with the `%o:agent` rewrite.
   - An unclaimed `%<word>` stays `Unknown`. The resolver adds the teaching message and
     rewrite when `<word>` names a catalog tag (ruling 6).
   - `%s:3` keeps its existing teaching refusal.
   - `occurrence_family`, `task_directive_family`, `duplicate_task_family_message`,
     `task_tag_token`, `task_tag_letter_of`, `TASK_TAG_LETTERS`, and
     `task_tag_span_kind` stop special-casing letters. A tag's family is its catalog
     group, or the tag name itself for ungrouped tags.
2. **Resolver** (`task_tag_policy.rs`). One function, used by `capture-parse` (via the
   editor line layer), completion's disabled reasons, dry run, and commit. It asks the
   epic's four questions in order:
   1. **Name typed?** If not: incomplete.
      - The editor (`capture-parse`) reports `needs: ["task_tag"]` and no error.
      - For bare `%o` only, the editor also emits a `Severity::Info` diagnostic,
        `incomplete_task_tag`, whose `DiagnosticRewrite` is the one-click `%o:off`
        transition fix. Strict `CaptureError`s carry no rewrite field, so the editor is
        the only place that rewrite can live. `%o:` gets the need only.
      - Strict capture and dry run refuse both forms with `incomplete_task_tag`, for
        example "`%o` needs a tag — write `%o:<tag>` (`%o:off` keeps a task off the
        clock)".
   2. **In the catalog?**
      - Deprecated alias: `tag_bob_owned` with rewrite `%o:off`.
      - Bob-owned: `tag_bob_owned`, naming the owner.
      - Otherwise not found: `tag_not_configured`, with up to two near names. The
        rewrite goes to the best near name when there is exactly one.
      - Lookup ignores case, and the canonical name is what gets written.
   3. **New-task line?** If not, the existing shape refusals apply (`reject_shape`,
      `reject_editor_shape`, existing-task, child-line), parameterized by the typed
      token and the entry. Keep `capture_shape`. The off-clock and project-hint wording
      stays for `off`.
   4. **Conflict or guard?**
      - Same tag twice on a line refuses with `duplicate_capture_marker`.
      - Two tags from the same group on a line, whether `%o:off %o:on` or the line's
        typed `#on` against `%o:off` (read by `clock_tags::line_clock_tag`), refuse with
        `tag_conflict`. So does a typed `#agent_plan` (read by `agent_tags::line_tags`)
        against `%o:agent`. Grammar 49's `off_clock_conflict` is retired.
      - An ungrouped tag already typed on the line (for example `#hide`) refuses with
        `duplicate_capture_marker`. Detect it with a boundary-aware plain-tag reader
        that skips code spans and Markdown links. Generalize the pattern of
        `capture_dependency_tasks::has_hide_tag` and `agent_tags::line_tags`; don't add
        a third ad-hoc scanner.
      - Keep `agent_tags::refuse_added_for_agent` (`agent_request_refused`) on dry run
        and writes (`capture/mod.rs` ~L525).
   - Several distinct tags per line are allowed (R5).
   - All copy says "tag", never "Obsidian tag".
3. **Splice** (`capture/plan.rs` ~L3440).
   - Write tags in **typed order**, canonical spelling, after the title, byte-identical
     to hand-typed trailing tags. Delete `task_tags_in_group_order`.
   - Body-dependent freshness checks keep seeing the projected body.
   - A refusal on any template row still leaves the whole batch unwritten.
4. **Wire.**
   - `SpanKind::TaskTagSigil` (`task_tag_sigil`) covers `%o:`, or bare `%o`.
     `SpanKind::TaskTag` (`task_tag`) covers the name. Retire `SpanKind::OffClock` and
     `AgentRequest`, and fix the old kinds' uses in `editor_parse.rs` (~L408, ~L477),
     `target_runs.rs` (~L424), and the directive duplicate labels.
   - Add `hue: Option<Hue>` and `tag: Option<String>` to `CaptureParseSpan`
     (`#[serde( skip_serializing_if = "Option::is_none")]`). They are set only on
     `task_tag` spans whose name resolves, and `hue` serializes the way `ThemeRef.hue`
     does.
   - Add `Need::TaskTag` (`task_tag`).
   - New codes: `tag_not_configured`, `tag_bob_owned`, `incomplete_task_tag`,
     `retired_agent_marker`, and `tag_conflict`. Codes that stay:
     `duplicate_capture_marker`, `agent_request_refused`, and `unknown_directive` for
     malformed spellings. Each gets its `DiagnosticRewrite` where the token table gives
     one.
   - Set `GRAMMAR_REVISION = 50` (`capture_language/mod.rs`).
5. **Stage-1 `%` menu** (`capture_complete/directives.rs`).
   - One Task-group Tag row replaces `OFF_CLOCK_ROW`/`AGENT_REQUEST_ROW` and their
     Stage-2 `tag_directive_candidates` path. The row has replacement `%o:` with no
     trailing space, `cursor_after` at its end, and row kind `task_tag`.
   - Its detail previews the first few listed catalog names: "Writes a tag after the
     task text — #agent, #agent_plan, #agent_research, …".
   - Its disabled reason comes from the resolver's shape step.
   - Typing `%o` filters to the Tag row, and accepting it inserts `%o:`. At `%o:` and
     `%o:<partial>`, completion returns no rows and no stray context; check that `:`
     does not fall into a route or type-colon context. `bob-cli-yz.4` adds the TAGS
     context.
6. **CLI help and generated pages.**
   - In `capture/cli.rs`, replace the `%o` (~L148) and `%a` (~L159) paragraphs with one
     `%o:<tag>` paragraph (catalog, typed order, new-task only, conflicts, retirements).
   - Replace the `'%o', '%a'` lists (~L74, ~L190, ~L245) with `'%o:<tag>'`.
   - Check the `capture-parse`/`capture-complete` help for the same text.
   - Read `sase memory read docs.md cli_rules.md` first. Run `just docs-gen`, which also
     refreshes `docs/reference/cli/capture*.md` and their `grammar: 50` lines.
7. **Contract docs.**
   - `docs/reference/compatibility.md`: a grammar-50 entry. Bare `%o` no longer writes
     `#off` (write `%o:off`). `%a` retired before it ever shipped in a release.
     `%o:<tag>` is added. Spans `off_clock`/`agent_request` are replaced by
     `task_tag_sigil` + `task_tag`. The new need and codes.
   - `docs/reference/json-outputs.md`: span kinds and their `hue`/`tag` fields, the
     need, codes (including the `tag_conflict` groups), the Stage-1 row kind, and every
     `"grammar":49` example becomes 50.
   - Run `just docs-check`.
8. **Tests.** `cargo test` must pass.
   - Migrate every existing `%o`/`%a` test to grammar 50:
     `tests/cli/capture/offclock.rs`, `agent_tags.rs`, `task_tags.rs`,
     `complete_directives.rs`, `birth_minutes.rs`,
     `src/native/capture_complete/tests/directives.rs`, and the unit tests in
     `directive.rs`, `task_tag_policy.rs`, `task_tags.rs`, and `editor_parse.rs`.
     Rewrite expectations to the new grammar. Folding `offclock.rs` and `agent_tags.rs`
     into `task_tags.rs` is welcome.
   - Core new tests:
     - byte parity on a frozen minute with full-line compares: `%o:off` ≡ grammar 49
       `%o`; `%o:agent` ≡ grammar 49 `%a`; `%o:off %o:agent` ≡ grammar 49 `%o %a`;
       `%o:agent %o:off` writes `#agent #off`;
     - `%o:AGENT` writes `#agent`;
     - `%o:hide` writes `#hide`;
     - one test per token-table form: incomplete editor need vs. strict refusal plus the
       `%o:off` rewrite, `%o;agent`, `%oagent`, `%o:#agent`, `%off`, `%on`,
       `%o:offclock`, `%o:agnet`, `%o:ref`, `%a`, `%agent_plan`, `%hide`;
     - `tag_conflict` for `%o:off %o:on` and for a typed `#on`;
     - the agent-signer refusal;
     - the Stage-1 Tag row payload;
     - one full `capture-parse` payload pinning spans, `hue`, `tag`, and `grammar: 50`.
   - Leave the remaining edge-case matrix to `coverage-and-guard`.
9. **Bench.** Run `scripts/dev/bench_capture` A/B on release builds (parse-plain,
   parse-typed, complete-hash, complete-colon, dry-run-plain, dry-run-typed). A >20%
   regression blocks landing. Paste the numbers into the commit body.

**Acceptance.**

- `just check` and `just docs-check` pass, apart from the known pre-existing proptest
  seed.
- `bob capture-parse -f json -- 'Fix it %o:agent'` reports `grammar: 50`, the spans
  `task_tag_sigil` + `task_tag` (`hue: "violet"`, `tag: "#agent"`), and `needs: []`.
- `bob capture --dry-run -- 'Fix it %o'` refuses `incomplete_task_tag`, and its message
  names `%o:off`.
- `bob capture-parse -f json -- 'Fix it %o'` reports `needs: ["task_tag"]` and one Info
  `incomplete_task_tag` diagnostic with the `%o:off` rewrite.
- Commit `feat(capture)!: …`, with the `!` and a BREAKING CHANGE paragraph naming bare
  `%o` and `%a`.

## Phase `coverage-and-guard` (medium)

1. **Coverage** (`tests/cli/capture/task_tags.rs` plus unit tests). Add what
   `grammar-break` left:
   - UTF-8 offsets of `task_tag_sigil`/`task_tag` spans after an emoji title;
   - CRLF items;
   - nested `/` tags, unit-level with a constructed `TaskTagCatalog` holding
     `area/sub-tag`, passed through the options field;
   - escaped `\%o:agent`, mid-line `50%o:x`, and a code span all staying literal;
   - a template-row rollback, where one failing `%o:<tag>` row leaves the batch
     unwritten;
   - the full conflict matrix against typed line tags (clock, agent family, deprecated
     aliases, ungrouped `#hide`, code-span and link immunity);
   - the existing-task refusal for `@route:id %o:agent`;
   - child-line refusals;
   - `capture-parse` payload snapshots for every token-table row, including diagnostics
     and rewrites.
2. **Mixed-order guard** (diagnostics only; descope freely if it grows).
   - When a `%o:` token falls to prose _only_ because raw reserved tags (`#off`, `#on`,
     the deprecated aliases, the agent family) sit between it and the line edge, as in
     `Review %o:agent #off`, refuse with a ranged "put the tag directive last"
     correction. The `DiagnosticRewrite` moves the token to the edge.
   - Use code `misplaced_task_tag`, documented in `json-outputs.md`.
   - Do not change the transparency predicate (`is_trailing_transparent`). The guard
     runs the same on `capture-parse`, dry run, and commit.
   - If it is descoped, record a `PROPOSED FOLLOW-UP:` on this phase bead.
3. **Bench.** If the guard landed, run `bench_capture` parse-plain/parse-typed/
   dry-run-plain A/B.

**Acceptance.** `just check` passes and `just docs-check` passes if docs changed.
Commits: `test(capture): …`, plus `feat(capture): …` for the guard.

## Phase `docs-and-records` (medium)

1. **Guide docs.** Read `sase memory read docs.md` first.
   - `docs/capture.md`:
     - The Directives table gets one `%o:<tag>` row.
     - A new "Tags (`%o:`)" section covers the catalog and the six seeded tags, typed
       order, new-task only, conflicts and groups, the retirements with their rewrites,
       and the Bob-owned list. It also covers the `gtd`/`pre`/`post` caveat: they are
       allowed, but they belong in the lead slot, which v1 does not write.
     - Add the mixed-order guard if it landed.
     - Add the grammar-50 log entry if the page keeps one.
     - Note that the TAGS menu and `capture.tags` arrive in later phases. Leave a short
       "until then, type the full name" line that `bob-cli-yz.3`/`bob-cli-yz.4` will
       rewrite.
   - `docs/reference/capture-syntax.md`: merge the `%o` and `%a` cards into one
     `%o:<tag>` card.
   - `docs/_meta/search_smoke.yml`: the `%a` query becomes `%o:`; keep the `%o` query
     meaningful.
   - `docs/records.md` and `docs/task-status-hooks.md`, wherever they name `%a` or bare
     `%o`.
   - Then sweep with
     `git grep -nE "(^|[^a-zA-Z0-9%])%[ao]([^a-z:]|$)" -- docs README.md` and fix every
     remaining capture mention. Ignore strftime `%a`.
   - Run `just docs-gen` and `just docs-check`.
2. **Decision record.** Use `/sase_memory_write`; authorization is the epic's inherited
   `memory_decision_records = yes`.
   - Add strand `decisions:capture-percent-o-tags-tasks` with these parts:
     - **Applies to:** bob-cli capture and Bob Mac Capture.
     - **Claim:** one line-owned `%o:<tag>` directive over one closed, ordered catalog.
       The five reserved built-ins always parse. Bare `%o` and `%a` are retired with
       rewrites. v1 is new-task only. Tags are written after the title in typed order.
     - **Why:** cover the rejected alternatives — per-tag letters, overloading edge `#`,
       `%#tag`, glued `%otag`, free-form tags, and keeping bare `%o`.
     - **Cost:** grammar 50, and off-clock now takes 4–5 keys.
     - **Reopens when:** existing-task tagging is wanted, or a second vocabulary
       consumer appears.
     - **Evidence:** `plan:202612/percent_o_tag_family.md`, this child plan, the
       research label, and the `grammar-break` commit SHA.
   - Mark `decisions:capture-percent-o-writes-off` `superseded-in-part`, with
     `superseded_by` the new strand and a `[[…]]` back-link stating what was retired:
     bare `%o` writing `#off`. Its new-task-only and existing-clock-tag clauses stand.
   - Run `sase memory init`. Touch no other memory note.

**Acceptance.** `just docs-check` passes. The sweep finds no stale capture
`%a`/bare-`%o` mention. `sase memory read decisions:capture-percent-o-writes-off` shows
the mark. Commit `docs(capture): …`, plus the memory change, through the normal
workflow.

## Cross-cutting rules for every phase

- **Lanes.** Rows, lookups, and resolution are `O(|catalog|)`, with zero vault I/O per
  keystroke.
- **Releases.** Never edit `Cargo.toml` versions or `CHANGELOG.md`. Only `grammar-break`
  carries `!`.
- **Follow-ups.** Each worker records discovered follow-up work as `PROPOSED FOLLOW-UP:`
  notes on its own phase bead and creates no beads.
- **Pre-existing failure.** The `albums::prose_rules` proptest seed failure recorded on
  `bob-cli-yz.1` is pre-existing. If it reproduces identically on the clean base, note
  it and proceed.
- **Leave sibling scope alone.** Do not implement `bob-cli-yz.3` (the `capture.tags`
  loader, edge `#hide` teaching), `bob-cli-yz.4` (the TAGS context, `%o;` alias, zsh
  group), or `bob-cli-yz.5` (auto_apply, the two expansion memory records).

## Landing (this child epic's land agent)

1. Verify the four commits are on master:
   - `bob capture-parse -f json -- 'x %o:agent'` reports grammar 50 and the
     `task_tag_sigil`/`task_tag` spans;
   - `just check` passes, apart from the known pre-existing proptest seed;
   - `just docs-check` passes.
2. Copy every `PROPOSED FOLLOW-UP:` from the four child phase beads onto `bob-cli-yz.2`
   with `sase bead note bob-cli-yz.2 'PROPOSED FOLLOW-UP: …'`. Then add the epic's
   follow-ups that this phase owns:
   1. tagging existing tasks from capture (`@route:id %o:agent`; needs its own decision
      record and the guarded task-edit path);
   2. `slot: lead` for identity tags (`gtd`/`pre`/`post`);
   3. per-tag `color:` and an Obsidian mark for `#agent`;
   4. an Obsidian toggle-tag picker and/or `bob tags list -f json`;
   5. recent unconfigured tags below the catalog;
   6. key any delegation settle rule on capture provenance, never on the retired `%a`;
   7. drop the bare-`%o` transition rewrite after a few release trains.
3. Run `sase bead epic-symbols bob-cli-yz.2` and resolve or re-key any leftover
   `--epic-symbol` Justfile entries to a still-open bead.
4. Close `bob-cli-yz.2` with a note summarizing what was verified. Do **not** close epic
   `bob-cli-yz` or any other ancestor. Closing `bob-cli-yz.2` unblocks `bob-cli-yz.3`
   and `bob-cli-yz.4`.
