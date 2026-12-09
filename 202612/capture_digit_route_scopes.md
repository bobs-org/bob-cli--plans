---
tier: epic
title: Digit route scopes for capture completion (@1 albums, @2 notebooks, @3 prose)
goal: "With capture.route_scopes configured, typing @<digit> in a capture route slot
  opens a route menu filtered to one note kind (album, notebook, or prose). With
  capture.route_scope_expand set to unique, a provably unique word-boundary query
  expands at once, so @1z, @1sa, and .1z all become @sase_blog_zettel/ with the record
  menu open. Unconfigured vaults behave exactly as before, an unresolved scope token
  never creates a note, and prose routes refuse task items.

  "
phases:
  - id: prose-refusal
    title: Refuse task items on prose routes
    depends_on: []
    size: small
    description:
      "prose-refusal: bob-cli fix(capture)! adding a prose_holds_no_tasks refusal that
      mirrors the album and root task-home refusals and teaches @<prose>#section; gated
      by prose_refusal."
  - id: scope-grammar
    title: Route-scope config, parse span, and unresolved-scope refusal
    depends_on: []
    size: medium
    description:
      "scope-grammar: bob-cli config loader for capture.route_scopes and
      route_scope_expand, route_scope parse span with needs route, zero-write refusal,
      grammar 46, docs and bench."
  - id: scope-menus
    title: Scoped route candidates in capture-complete
    depends_on:
      - scope-grammar
    size: medium
    description:
      "scope-menus: bob-cli album, notebook, and prose scoped domains from the warm
      route scan, rule-B ranking tiers, album dir/ and prose stem# replacements with
      continuations, route_scope response object."
  - id: scope-expand
    title: Rule-B unique route-scope auto-apply
    depends_on:
      - scope-menus
    size: medium
    description:
      "scope-expand: bob-cli auto_apply scope branch with full-domain word-boundary
      uniqueness, destination-proof reparse, peel, notebook overtype, accelerators, and
      the gated sibling decision record."
  - id: mac-scope-menus
    title: Mac defers scoped routes to bob and presents scoped menus
    depends_on:
      - scope-menus
    size: medium
    description:
      "mac-scope-menus: bob-mac-capture cachedRouteCompletion defers on route_scope
      spans, decodes route_scope, shows kind header, empty state, prose badge, and
      continuations behind the grammar gate."
  - id: mac-scope-expand
    title: Mac applies route-scope expansions
    depends_on:
      - scope-expand
      - mac-scope-menus
    size: medium
    description:
      "mac-scope-expand: bob-mac-capture extends the expansion allowlist to scoped route
      responses, reuses arm, peel, undo, and Return grace, absorbs notebook overtype,
      underlines accelerators."
  - id: chezmoi-config
    title: Enable route scopes in Bryan's bob config
    depends_on:
      - scope-expand
      - mac-scope-expand
    size: small
    description:
      "chezmoi-config: add route_scopes 1 album, 2 notebook, 3 prose and
      route_scope_expand unique beside capture.type_leads, deploy, and smoke-check @1z
      and @1sa."
decisions:
  prose_refusal:
    ask:
      Should this epic make capture refuse task items on prose routes and teach
      `@<prose>#section` instead?
    default: true
    why:
      "Prose notes hold no #task lines (glossary, decision); @3 puts that bug one key
      away"
    answer: true
  prose_continuation:
    ask: What should accepting a prose row from the @3 menu insert?
    choices:
      section:
        "`stem#` and open the section menu; the text you type becomes a section bullet"
      bare: Bare `stem`; the item stays a task, which prose_refusal then refuses
    default: section
    why: Section bullets are the only legal prose capture and already ship
    answer: section
  overtype:
    ask:
      Which expanded route rows should absorb the leftover stem letters you keep typing?
    choices:
      notebook:
        Notebook rows only; albums and prose absorb nothing because a menu opens after
        them
      none: No rows absorb letters; fast typing after @2py can leave @pythonth
    default: notebook
    why:
      After an album/prose expansion, typed letters are a new menu query and must not
      vanish
    answer: notebook
  memory_scope_decision_record:
    ask:
      Add a sibling route-scope decision record and mark
      capture-expands-unique-type-prefixes superseded in part?
    memory:
      - decisions
      - decisions:capture-expands-unique-type-prefixes
    default: true
    corrects:
      Capture completion may offer an additive `auto_apply` proposal only for
      `task_type`, `pomodoro_start_name`, and `pomodoro_past_name`
    answer: true
  memory_route_scope_glossary:
    ask:
      Add a Route Scope glossary term and a capture-alias line noting that .1z rides the
      item-start dot alias?
    memory:
      - glossary
      - glossary:capture-alias
    default: false
    answer: true
proposed_by: bbugyi200.apollo.research.8u.plan
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-09 15:38:52
status: wip
---

- **PROMPT:**
  [prompts/202612/capture_digit_route_scopes.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/capture_digit_route_scopes.md)

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                                                        | Why                                                                                                                |
| ------------ | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| derives-from | research:202612/capture_digit_route_scopes/capture_digit_route_scopes__final.md | Consolidated BUILD report whose recommended solution, requirement adjustments, and open questions this epic adopts |

<!-- sase:links:end -->

# Plan: Digit route scopes for capture completion

This epic implements vault task `^album-nbook-prose-file-cmpl` (`~/bob/bob.md`). It
follows the consolidated research report
`research:202612/capture_digit_route_scopes/capture_digit_route_scopes__final.md`, whose
verdict was **BUILD**. Its recommended solution and the adjusted requirements it called
out are the baseline here and are not reopened. Where the current code differs from the
report, this plan follows the code; see
[Code differs from the report](#code-differs-from-the-report).

## Context

Today, `@sa` matches 38 of the 109 mixed routes (45 projects, 38 notebooks, 17 areas, 8
albums, 1 inbox), so the one album you want is buried. A digit scope cuts the domain to
8 albums, 38 notebooks, or 2 root prose notes. In those smaller domains one or two
characters are usually unique. The design is a **config-gated, kind-scoped overlay on
`@` route completion**. bob proves everything and the Mac only applies the bytes bob
sends. It reuses the shipped `auto_apply`, peel, and arm machinery instead of building a
new subsystem.

Governing decisions (read with `sase memory read decisions:<keyword>` before you start a
phase):

- `decisions:mac-capture-is-a-thin-client`: bob owns grammar, candidates, uniqueness,
  and replacements. The Mac decodes new fields with `decodeIfPresent`, renders them, and
  applies bob's bytes.
- `decisions:capture-expands-unique-type-prefixes`: this task is the "different eligible
  contexts or ambiguity rules" that its reopen clause names. Types keep their stricter
  prefix-only rule. Route scopes get a **sibling** rule; the type rule is not weakened.
- `decisions:capture-type-expansion-types-the-lead`: route scopes have **no lead**.
  Otherwise the armed-state reflexes are reused as-is.
- `decisions:capture-keystrokes-have-latency-budgets`: name the lane, bench before and
  after, never scale per keystroke with the vault, and treat a >20% regression as
  blocking.
- `decisions:prose-notes-are-owned-prose` and `glossary:prose-note`: prose notes hold no
  `#task` lines.
- `decisions:notebook-routes-write-notes`: notebook rows insert the ordinary notebook
  route, which keeps its existing note-writing forms.
- `decisions:capture-sigils-say-where-what-how`: `@` still says where. The digit only
  narrows which "where" the menu offers. No new sigil.
- `decisions:vault-root-is-path-canonical`: precedent for a typed "holds no tasks" route
  refusal (`root_holds_no_tasks`).
- `decisions:bob-cli-releases-ride-a-daily-train`: never edit the `Cargo.toml` version
  or `CHANGELOG.md`. Mark CLI or JSON contract breaks with `!`.

## Adopted requirements (from the report)

| #   | Requirement                                                                                                                                                                                                                                                                                                                 |
| --- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| A1  | Digits live **only** in config (`capture.route_scopes`). Nothing is hardwired in bob. When the key is unset, behavior is byte-identical to today (`@1` still substring-matches `sase_blog_v1_draft`).                                                                                                                       |
| A2  | Expansion uses word-boundary uniqueness (rule B below), proved by bob against the full pre-truncation scope domain. It is opt-in via `capture.route_scope_expand: unique` and never fires on a bare digit, paste, deletion, undo, or caret move.                                                                            |
| A3  | Prose rows insert `stem#` and open the section menu. Task items on a prose route are refused. Both are gated by Plan Decisions.                                                                                                                                                                                             |
| A4  | A scope token can only be resolved through the picker. Parse reports `needs: ["route"]`. `bob capture` and `--dry-run` refuse an unresolved scope with zero writes (today `@1sa test` dry-runs as `placement: "created"` → `1sa.md`). The grammar revision is bumped.                                                       |
| A5  | A scope key fires only when its digit is configured **and** the next character is not a digit. `@10`, `@10:00`, and `@2024` stay ordinary routes. `x@2` close-glue and `@route:id` are untouched. `--route` remains the CLI escape hatch.                                                                                   |
| A6  | Accepting an album row gives `@stem/`: **no trailing space**, caret right after `/`, and the existing `record_target` menu as the continuation.                                                                                                                                                                             |
| A7  | The scoped menu reports a kind header (for example "Albums"), an empty state, and a per-row `accelerator` (the shortest query that would fire).                                                                                                                                                                             |
| A8  | Reuse `auto_apply`, peel, arm, ⌘Z, and the Return grace verbatim, with **no lead**. A scope completion deliberately changes the item's mode. The type branch proves "applying the replacement keeps the mode"; the scope branch instead proves "the replacement parses to the selected destination with no new diagnostic". |

Out of scope: new sigils; fuzzy or subsequence matching; prose notes as
`capture-targets` rows (that list feeds other consumers); any `note_goto` involvement; a
new prose write mode; bob-plugins changes (bob-plugins never calls `capture-complete`);
and scopes in `@@`, transfer, `&`, `~`, `*`, `[[…]]`, or `@route:id` positions.

## Code differs from the report

Verified on 2026-12-09 against bob-cli `master` (`21d00ce3`), bob-mac-capture `master`,
and the chezmoi `capture:` block:

1. **Grammar revision.** `GRAMMAR_REVISION` is **45**
   (`src/native/capture_language/mod.rs`), not 43. Revisions 44 and 45 were the `+stem`
   record-ref work. `scope-grammar` bumps it to **46**. If another bump lands first, use
   the current revision + 1 and give the Mac gate that same number.
2. **`^remove-trailing-space` has not landed.** An athena agent is working it in
   parallel. `capture-targets` already reports album routes as `dir/`
   (`sase_blog_zettel/`), and unscoped record rows currently replace with
   `format!("{} ", route)` plus a `next_missing_field` continuation
   (`capture_complete/candidates.rs`). This epic therefore **does not depend on the
   sibling task**. Scoped album rows define their own `dir/` replacement (no space) with
   the `record_target` continuation. Unscoped album rows stay untouched and belong to
   the sibling. If the sibling has landed when `scope-menus` starts, reuse its helper
   instead of duplicating it.
3. **The prose refusal is a contract break.** Capture input that used to write now
   refuses, so the commit is `fix(capture)!:`, not the report's `fix(capture):`.
   Precedent: the `@root` refusal shipped under `!` in `496add7b`.
4. **The prose domain is already warm.**
   `scan_capture_targets_with_notebooks_for_completion` already loads the
   `snapshot-facts` cache (`notebooks/snapshot.rs`, `type_names` per root file) for
   every root entry. Prose rows come from that same snapshot through
   `projects::scan::is_prose_type_name`. `prose::vault::discover_prose` reads every
   Markdown file in the vault and must **never** be used on a keystroke lane.
5. **Decision cap.** The plan validator allows at most five decisions. The three most
   consequential open questions from the report are Plan Decisions; the rest are fixed
   below at the report's own defaults.

## Fixed choices (the report's remaining open questions)

- **Scope positions:** ordinary local route slots only, at either edge of an item
  (leading `@1sa Title` and trailing `Title @1sa`). This includes the item-start `.`
  alias. When `.` is typed into an empty item it rewrites to `@` before `1z` is typed,
  so `.1z` needs no rewrite work. A pasted `.1z` stays literal.
- **Match keys:** stems only. The key is the route without its trailing `/`. Titles,
  summaries, and breadcrumbs are display-only row detail.
- **Config names:** `capture.route_scopes` and `capture.route_scope_expand`.
- **Key range:** single digits `1`–`9`. `0`, multi-digit keys, and unknown kinds are
  skipped with a warning.
- **Album accept coupling:** independent of `^remove-trailing-space` (see above).
- **Enablement order:** chezmoi changes come last (`chezmoi-config`), after the
  expansion phases. Either order is safe in practice: older bob ignores unknown
  `capture` keys, and older Macs reject `auto_apply` in the `route` context.

## Shared contract

All phases implement against this contract. bob-cli lands first; the Mac decodes it
after.

**Config** (bob-cli loader, independent tolerant warn-and-skip like `capture.type_leads`
in `src/native/config/capture.rs`; both keys are off when unset):

```yaml
capture:
  route_scopes: # digit → kind; single digits 1–9; closed kind set
    1: album
    2: notebook
    3: prose
  route_scope_expand: unique # off (default) | unique
```

YAML integer keys and quoted-string keys are equivalent. A bad entry warns and is
skipped, and never breaks other capture config. If two digits map to the same kind, both
work.

**Lexing.** In an ordinary local route slot, `@<d><rest>` is a **route scope** only when
`<d>` is a configured digit and `<rest>` does not start with a digit. The scope's query
is `<rest>`, up to the route token's normal end. Parse reports an additive span
`kind: "route_scope"` over the token, carrying the digit and kind, with
`needs: ["route"]`. `capture-complete` with the caret in that span answers in the
`route` context and adds an additive top-level `route_scope: {key, kind, label}` object.
The labels are "Albums", "Notebooks", and "Prose notes".

**Domains.**

| Scope    | Rows                                                               |
| -------- | ------------------------------------------------------------------ |
| album    | `capture-targets` rows of kind `record`                            |
| notebook | rows of kind `notebook`                                            |
| prose    | root notes whose snapshot `type_names` are prose or legacy article |

Prose rows reuse the existing route candidate row shape. A new additive
`RouteCandidateKind` value (`prose`) is allowed, because older Macs decode unknown kinds
tolerantly. Verify this in `mac-scope-menus`.

**Matching (rule B).** A row **matches** when the case-insensitive query is a prefix of
the stem, or a prefix of any `_`- or `-`-delimited segment of the stem.

Ranking: exact, then stem prefix, then segment (boundary) prefix, then plain substring.
Substring rows are shown in a lower tier for discoverability but never count as matches.
Ties keep the scan's stable order, and each row reports its tier in `match_kind`.

**Uniqueness.** Auto-apply requires all of the following:

- the query is nonempty, unquoted, and unescaped;
- **exactly one** row in the scope's full domain matches;
- `route_scope_expand: unique` is set.

bob proves uniqueness; a visible-row count is never proof. A bare `@1` never fires. When
the query is an exact stem that is also a prefix of another stem (`dog` and `dog_x`, or
`vim` and `vim_plugins`), nothing fires. The menu puts the exact row first, and Tab or
Return accepts it.

**Replacements.**

| Kind     | Replacement                                | Continuation             |
| -------- | ------------------------------------------ | ------------------------ |
| album    | `dir/`, no trailing space, caret after `/` | the `record_target` menu |
| notebook | `stem`                                     | none                     |
| prose    | `stem#`                                    | the section menu         |

> [!decision] prose_continuation = bare Prose rows insert bare `stem` with no
> continuation. Everything else is unchanged.

**Auto-apply proposal.** Bob returns the existing additive `auto_apply` shape: the
target row index, `peel`, and `overtype`.

- `peel` is the scope token minus its last character (`@1z` peels to `@1` and reopens
  the menu).
- `overtype` holds the remaining stem letters. It is set only on notebook rows reached
  by a stem-prefix match. It is `null` on album and prose rows and on segment
  (non-prefix) matches.
- Every scoped row whose shortest unique rule-B prefix passes the same gates reports it
  as its `accelerator`.

> [!decision] overtype = none `overtype` is always `null` for route-scope proposals.

**Destination proof (A8).** Reparse the draft with the replacement applied. The proof
passes when all of these hold:

- the item no longer carries a `route_scope` span;
- its route resolves to the selected row (an album `record_route` on `dir/`, the
  notebook route, or a prose route plus `#`);
- the only diagnostics gained are the destination's expected `needs`, such as a record
  title or a section.

**Refusal.** `bob capture` and `--dry-run` refuse any item that still carries a
`route_scope`, with zero writes. Use a stable error code (suggested
`route_scope_unresolved`) and a teaching message such as "`@1sa` is an album scope: pick
an album from the `@1` menu". Name the kind and the digit.

**Worked acceptance examples** (config as above, live vault):

- `@1` gives the album menu (8 rows) and does not fire.
- `@1z` and `@1sa` give `@sase_blog_zettel/` with the record menu. `.1z` gives the same
  through the alias.
- `@1s` gives a menu (`sase_blog_zettel`, `subscriptions`).
- `@10` is an ordinary route query.
- `@2py` gives `@python`.
- `@2vim` gives a menu (`vim`, `vim_plugins`).
- `@3s` gives `@sase_blog_contents#` with the section menu.
- An unexpanded `@1sa test` submitted with Return is refused, writes nothing, and
  creates no `1sa.md`.
- `#f` type expansion is unchanged.
- A pasted `.1z` stays literal.
- With no `capture.route_scopes`, every example above behaves as it does today.

## Phases

### prose-refusal

bob-cli, `fix(capture)!:`. Capture refuses a task item routed at a prose note.

- Mirror `album_task_home_refusal` / `root_task_home_refusal` in
  `src/native/capture/plan.rs`. Cover the same item kinds that
  `is_album_guarded_task_kind` guards, and cover leading, trailing, and `@@` global
  routes.
- Determine prose identity from the destination note's frontmatter with
  `projects::scan::frontmatter_is_prose`, or the snapshot facts. Use a bounded lookup of
  the one destination only, never a vault scan.
- Add a stable code `prose_holds_no_tasks` with a message that teaches
  `@<stem>#<section> <text>`.
- Section bullets (`@prose#section …`), note Go To, and other non-task kinds keep
  working.
- Live preview (`capture --dry-run`) must show the refusal the same way the album and
  root refusals do.
- Update the refusal tables in `docs/capture.md` and `docs/prose.md`. Read
  `sase/memory/docs.md` with `/sase_memory_read` before touching `docs/`.
- Tests: CLI tests beside `tests/cli/capture/root_home.rs` for leading, trailing, and
  global routes, plus a section bullet that still writes.

> [!decision] prose_refusal = no Make no code change. Record a `PROPOSED FOLLOW-UP:`
> note on this phase's bead that describes the confirmed bug
> (`bob capture --dry-run '@sase_blog_contents test idea'` appends `- [ ] #task …` to a
> prose note), then close the phase.

### scope-grammar

bob-cli, `feat(capture):`, additive. Grammar only, no completion rows yet.

- **Config loader.** Load `capture.route_scopes` and `capture.route_scope_expand` beside
  `capture.type_leads` in `src/native/config/capture.rs`, using the same independent
  warn-and-skip loading with bounded warnings that surface where type-lead warnings do.
  Document both keys in `docs/reference/configuration.md`.
- **Parse options.** Thread the resolved scope map through `EditorParseOptions`
  (`capture_language/model.rs`, the same pattern as `priority_level_count`) and through
  the strict capture parse path, so `capture-parse`, `capture-complete`,
  `capture-rewrite`, and `capture` all agree. `EditorParseOptions::routing_off()` and
  every other constructor default to no scopes.
- **Lexing.** Implement the lexing rule from the shared contract in ordinary local route
  slots only. Emit the `route_scope` span with `needs: ["route"]`. With the map unset,
  every parse must stay byte-identical; add a test that proves this.
- **Refusal.** Add the zero-write refusal to `capture` and `--dry-run`.
- **Grammar revision.** Bump `GRAMMAR_REVISION` to 46 (or current + 1). Add the
  revision's doc comment and update every test that pins `grammar`.
- **Docs.** Add a "Route scopes" section to `docs/capture.md` (grammar table row, lexing
  rule, refusal, collision rules from A5, the `--route` escape). Document the new span
  in the JSON output docs.
- **Tests.** Unit and CLI coverage for `@1sa` (span plus refusal, no `1sa.md`), `@10`,
  `@10:00`, `@2024`, `x@2`, `@route:id`, an unconfigured digit, `@@1…` (not a scope),
  and the unset map.
- **Bench.** Lane: `capture-parse` per keystroke. Run `scripts/dev/bench_capture` before
  and after, and put the numbers in the commit body.

### scope-menus

bob-cli, `feat(capture):`, additive. Scoped candidate rows in `capture-complete`.

- **Context.** When the caret is in a `route_scope` span, answer in the `route` context
  from the scoped domain. Build it from the same
  `scan_capture_targets_with_notebooks_for_completion` call. Albums are `record` rows
  and notebooks are `notebook` rows. Prose rows are root entries whose snapshot
  `type_names` are prose, taken from that scan's already-loaded snapshot.
- **Ranking and output.** Apply the ranking tiers and `match_kind` from the contract.
  Return the additive `route_scope` object (key, kind, label). An empty domain or empty
  match set returns the object with zero rows (the empty state), never an error.
- **Replacements.** Implement the album, notebook, and prose replacements and their
  continuations. Unscoped album rows stay as they are (see
  [Code differs from the report](#code-differs-from-the-report) item 2).
- **Docs.** Document the wire additions in `docs/capture.md` (the completion section)
  and the JSON output docs.
- **Tests.**
  - Each scope against a fixture vault with albums, notebooks, nested notebooks, and two
    root prose notes.
  - The ranking tiers.
  - The worked examples that need no auto-apply.
  - Album acceptance parses to `record_route` with the caret after `/`.
  - Prose acceptance opens the section menu.
- **Bench.** Lanes are the `capture-complete` route keystroke (≤ 50 ms Mac p95) and
  picker first open (≤ 100 ms). Before and after: `@`, `@1`, `@1z`, `@2py`, `@3s`. A
  scoped response must not be slower than the unscoped `@` response it filters.

### scope-expand

bob-cli, `feat(capture):`, additive. Rule-B auto-apply.

- **Scope branch.** Add a route-scope branch in
  `src/native/capture_complete/auto_apply.rs`, gated on `route_scope_expand: unique`.
  Keep the existing `eligible_context` type rule unchanged. Add a separate predicate for
  `CompletionContext::Route` with a `route_scope`.
- **Gates.** Implement the uniqueness gates over the full pre-truncation domain, the
  adapted destination proof (A8) instead of the mode-equality check, `peel`,
  notebook-only `overtype`, and per-row `accelerator` values.
- **Never fire on:** a bare digit, a quoted or escaped query, or a replacement that
  would not change the draft.
- **Docs.** Document expansion in the `docs/capture.md` "Route scopes" section, as a
  sibling of the type-expansion rules.
- **Tests.** Every worked example: `@1z`, `@1sa`, `@1s`, `@2py`, `@2vim`, `@3s`, and the
  exact-but-ambiguous `dog`/`vim` cases. Also a domain larger than the visible
  truncation, to prove a hidden competitor blocks expansion. Also prove `#f` type
  expansion byte-identical.
- **Bench.** Same lanes as `scope-menus`, before and after.
- **Memory** (only under `memory_scope_decision_record = yes`). Use `/sase_memory_write`
  to add a new decision strand in the `decisions` web (roughly "Route Scopes Expand
  Unique Word-Boundary Matches"). It is a sibling of
  `capture-expands-unique-type-prefixes` and must state:
  - where it applies;
  - the claim (the contract above, including no-lead and the notebook-only overtype);
  - why rule B beat prefix-only, tiered, and substring-anywhere: measured on the live
    vault, the tiered rule misfired 12 times among notebooks; substring had zero
    misfires but more competitors, so it was slower; prefix-only fails `.1z`;
  - the cost;
  - what would reopen it;
  - evidence: this plan, the research label, and the commits.

  Then mark `capture-expands-unique-type-prefixes` with
  `metadata.status: superseded-in-part` and `superseded_by` pointing to the new record,
  plus a `[[...]]` back-link saying that its "only for `task_type`,
  `pomodoro_start_name`, and `pomodoro_past_name`" clause no longer covers route scopes.
  Then run `sase memory init`.

> [!decision] memory_route_scope_glossary Also use `/sase_memory_write` to add a
> `glossary` strand "Route Scope" (a configured `@<digit>` that narrows the route menu
> to one note kind). Add one line to `glossary:capture-alias` noting that `.1z` reaches
> a scope through the existing item-start `.` → `@` alias, with no new alias rule. When
> this decision is off, record each skipped glossary change as a `PROPOSED FOLLOW-UP:`
> note on this phase's bead.

### mac-scope-menus

bob-mac-capture. The Mac shows scoped menus. Open the repo with `/sase_repo`, and read
its `AGENTS.md` first.

- **Defer to bob.** `cachedRouteCompletion`
  (`Sources/BobMacCapture/CapturePanelModel.swift`) must return `nil` when the parse
  carries a `route_scope` span covering the caret, using the same pattern as the
  existing `global_route` and whole-draft `record_route` deferrals. Without this, bare
  `@1` keeps answering locally with `sase_blog_v1_draft`.
- **Decoding.** Decode `route_scope` on completion responses and the new span kind with
  `decodeIfPresent`. Confirm that an unknown `RouteCandidateKind` such as `prose`
  decodes.
- **Presentation.**
  - Show the kind header and the empty state.
  - Give prose rows an icon or badge.
  - After accepting an album row, keep the caret after `/` and open the record menu.
  - After accepting a prose row, open the section menu after `#`. Follow bob's
    continuation; do not decide the syntax yourself.
- **Grammar gate.** Gate route-scope presentation on `CaptureGrammarGate` with the
  revision that `scope-grammar` shipped (46 unless it moved).
- **Version skew.** It is safe both ways. An older bob reports no span, so nothing
  changes. An older Mac finds no local match for `@1z`, asks bob, and shows bob's rows
  without a header.
- **Tests and CI.** Add hosted tests next to the existing deferral and route tests.
  Agent hosts have no Swift toolchain, so GitHub Actions is the gate. Run
  `scripts/dev/macos-ci-check` before pushing, or after every push watch the exact-SHA
  macOS run to green with `/sase_monitor`.

### mac-scope-expand

bob-mac-capture. The Mac applies route-scope expansions.

- **Allowlist.** Extend the expansion allowlist
  (`Sources/CaptureCore/CaptureTypeExpansion.swift`) with a separate predicate:
  `context == "route"` **and** the response carries `route_scope`. Bare `route` stays
  rejected; keep that existing test.
- **Reuse the shipped machinery unchanged:**
  - zero-debounce analysis after one live typed character;
  - draft, caret, and generation checks;
  - the expansion as its own undo group;
  - Backspace peels to bob's `peel` and reopens the menu without re-expanding;
  - ⌘Z restores the typed text;
  - Tab is consumed while armed;
  - Return within ~350 ms, or a Return held while bob answers, acts as Tab;
  - the in-flight submit guard.
- **No lead.** Route-scope rows have no lead.
- **Overtype.** Absorb `overtype` letters case-insensitively only when bob sent them
  (notebook rows).
- **Accelerators.** Underline each scoped row's `accelerator` exactly as for type rows.
- **Race tests.** Delayed and reordered replies, a held Return, and the rapid
  `.`-then-`1z` sequence.
- **CI.** Same gate as `mac-scope-menus`.

### chezmoi-config

chezmoi. Turn the feature on for Bryan. Open the repo with `/sase_repo` and follow its
`AGENTS.md`.

- In `home/dot_config/bob/config.yml`, next to `capture.type_leads`, add
  `route_scopes: {1: album, 2: notebook, 3: prose}` and `route_scope_expand: unique`.
- Add a comment in the style of the type-leads comment: what `@1`/`@2`/`@3` do, that
  `.1z` works through the dot alias, and that older bob builds ignore these keys.
- Deploy as that repo's instructions say.
- Confirm on this host: with the deployed config, `bob capture-complete` on `@1z`
  returns the `sase_blog_zettel/` proposal, and `bob capture --dry-run '@1sa test'`
  refuses.

## Latency

Every bob phase names its lane and includes `scripts/dev/bench_capture` numbers from
before and after in its commit body:

- `capture-parse` keystroke (`scope-grammar`);
- `capture-complete` route keystroke ≤ 50 ms p95, and picker first open ≤ 100 ms
  (`scope-menus`, `scope-expand`).

The scoped domains are subsets of the existing route scan. Prose adds no reads beyond
the snapshot the scan already loads, and `note_goto` is never consulted.

Mac acceptance must be measured on the Mac; athena floors never qualify. If no phase can
run a Mac session, the phase records that as a `PROPOSED FOLLOW-UP:` on its bead rather
than claiming the budget is met.

## Risks

- **Fast-typing races.** Covered by the shipped generation guards and latest-wins lanes,
  plus the race tests in `mac-scope-expand`.
- **Vocabulary drift.** A new album starting with `p` takes the one-key `podcasts`
  shortcut. This fails safe to the menu, and the accelerator underline shows the change.
- **Residual shadowing.** With `1` configured, a route literally named `1sa` cannot be
  reached from the panel. `--route` is the escape; no such route exists today.
- **`@3` is thin today** (two prose notes). It costs almost nothing once the machinery
  exists, and it grows with the prose corpus.

## Follow-ups (not in this epic)

- A title-matching flag for scoped menus. Measured today, titles make `sa` and `ne`
  ambiguous.
- Archive the 12 `legacy_*` notebooks (average keys drop from ~2.9 to ~2.1) and retire
  the `word_of_day` prose stub. These are vault choices for Bryan.
- The Mac-measured bench for the new lanes, if no phase could run it.
