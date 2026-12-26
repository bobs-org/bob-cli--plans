---
tier: epic
title: Require a named parent for queued capture references
goal: 'A `bob capture` item that would queue a new reference job must name its parent
  (`@route`, `@@route`, or `-r route`); otherwise the whole batch refuses with a coded,
  write-free `ref_parent_required` error. Bob Mac Capture asks for that parent with
  a picker that never offers an inbox and never takes Esc as permission to use the
  default. Google Keep pull, library hits, plain URL tasks, and a deliberately typed
  inbox route keep working as they do today.

  '
decisions:
  inbox_hatch:
    ask: How should a typed inbox route (`@mac_inbox`, `-r mac_inbox`, `@@mac_inbox`)
      be treated?
    choices:
      allow: Counts as a deliberate file-later parent; pickers and empty `@` completion
        stop offering it
      refuse: All five inbox notes refuse as reference parents; only -R (plain task)
        defers filing
    default: allow
    why: The bug is the silent default; refusing inboxes risks captures that get abandoned
    answer: allow
  cli_scope:
    ask: Where should the new refusal apply?
    choices:
      everywhere: Every `bob capture` refuses a bare queued URL; shipped as `feat(capture)!`
      panel: Only when the panel passes a hidden guard flag; terminal capture keeps
        `mac_inbox`
    default: everywhere
    why: No script or agent captures bare URLs, and one rule also closes the CLI hole
    answer: everywhere
  mac_picker:
    ask: How much Mac picker work should the panel get?
    choices:
      card: New filterable parent card opened on Return; typing filters and never
        edits the URL
      inline: Keep the inline File under list, opened on Return; no type-to-filter
    default: card
    why: Typing in the inline list edits the URL, a verified defect
    answer: card
  first_run:
    ask: With no remembered parent yet, which picker row should start selected?
    choices:
      first_target: First non-inbox target in capture-targets order; Return files
        there
      none: No row until the user types; Return on an empty filter does nothing
    default: first_target
    why: Keeps the one-chord path; it only matters until the first parent is remembered
    answer: first_target
  decision_record:
    ask: After landing, add a decisions record "Queued capture refs name their parent"?
    memory:
    - decisions
    default: false
    answer: false
phases:
- id: inbox-facts
  title: bob-cli additive inbox facts, ref-context route ranking, and listen hint
  depends_on: []
  size: small
  description: 'inbox-facts: add `is_inbox` to every `capture-targets` row; drop inbox
    rows from empty-query `@` route completion when the draft is a reference; drop
    `-P mac_inbox` from the unchanged-item listen hint when no route was typed; update
    the docs. Additive `feat(capture)`, no `!`.

    '
- id: mac-picker
  title: Bob Mac Capture parent picker that never offers or defaults to an inbox
  depends_on:
  - inbox-facts
  size: medium
  description: 'mac-picker: replace the auto-opening File under list with a parent
    picker opened on Return, from either an old bob''s queued-default dry run or a
    new bob''s `ref_parent_required` refusal. It hides `is_inbox` rows, never remembers
    an inbox parent, treats Esc as dismiss-only, splices at bob''s `insert_at` offsets
    for multi-URL drafts, and updates the Mac docs and tests.

    '
- id: ref-refusal
  title: bob-cli `ref_parent_required` planner refusal
  depends_on:
  - mac-picker
  size: medium
  description: 'ref-refusal: refuse the whole batch in the capture planner when a
    ref item would queue a job with a default parent source. Emit the fixed `ref_parent_required`
    JSON payload, invert the bare-URL happy-path tests, update the capture/ref docs
    and clap help, and ship as `feat(capture)!` on the train.'
proposed_by: bbugyi200.apollo.research.8t.plan
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-09 09:34:04
status: done
bead_id: bob-cli-w6
---

- **PROMPT:** [prompts/202612/require_ref_capture_parent_1.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/require_ref_capture_parent_1.md)
- **BEAD:** [bob-cli-w6](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-w6/README.md)

# Plan: Require a named parent for queued capture references

## Why

This plan covers bob.md task `^require-target-file-for-url-capture`, built the way the
research lead's consolidated report recommends
(`research:202612/url_capture_ref_parent_requirement/url_capture_ref_parent_requirement__final.md`,
verdict "BUILD — but not as written"). Today a bare public URL in `bob capture` queues a
reference job filed under `mac_inbox` (`ref.parent.source == "default"`, preview
`· file it later`). The Mac's File under list is only a soft ask. A fast Return,
Esc-then-Return, any multi-URL batch, and the remembered `mac_inbox` row all still file
a link silently. A reference's parent controls where its reading task lives, which
affects lanes, caps, Today, and the failed-clip fallback
(`decisions:reference-parent-is-projected-eagerly`,
`decisions:references-are-ingested-at-birth`). Explicit routing is already the habit (44
of 45 recent web references), so asking at birth costs almost nothing.

## Requirements baseline (adopted from the report)

⚠️ marks a deliberate departure from the task as written ("require an `@foo` token with
URL captures from the capture panel").

- **R1 — The rule.** Consider each `bob capture` item with `kind: ref` and a queueable
  verdict (`not_found` | `legacy` | `unknown`). If its `RefParentSource` is `Default`,
  the **whole batch** refuses: nothing is written, no job is staged, and no worker
  launches. `--dry-run` and a real submit refuse identically.
- **R2 ⚠️ — Every `bob capture`, not just the panel** (decision `cli_scope`). Keep pull
  is exempt by construction because it never calls `bob capture`. This was verified: no
  CaptureRequest is built outside `src/native/capture/`.
- **R3 ⚠️ — Any existing parent spelling satisfies it.** Leading or trailing `@route`,
  draft-wide `@@route` (also a lone `@route` list header), or `-r route`. Aliases
  resolve as today. No new sigil (`decisions:capture-sigils-say-where-what-how`).
- **R4 ⚠️ — A typed inbox is a legal, deliberate hatch** (decision `inbox_hatch`).
  Pickers and empty-query ref-context completion stop _offering_ inboxes. Invalid routes
  keep their existing refusals.
- **R5 ⚠️ — No-op items are exempt.** `in_library`, `in_intake`, `clipping`, and
  in-draft `duplicate` verdicts never refuse. An explicit route on such an item is still
  validated: `plan_ref_item` already calls `resolve_parent` for every ref item, so keep
  that. The check applies to the item that actually queues. A route on a later duplicate
  does not repair an earlier bare item, and deduplication itself does not change.
- **R6 — Everything else stays the same:** Keep pull's `gkeep_inbox` ladder; plain URL
  tasks (excluded hosts, URL plus prose, Gmail URLs, `-R`); `%l`, which follows the same
  rule as its URL; notebook, record, and section routing
  (`decisions:notebook-routes-write-notes`, classified semantically, never by a regex
  for `http`); the job worker's legacy `parent.unwrap_or("mac_inbox")` spool fallback
  for pending jobs; and `bob ref create`.
- **R7 ⚠️ — Esc never authorizes the default.** Esc dismisses the picker and keeps the
  draft. The next submit meets the choice again.
- **R8 — Contract hygiene.** No `Cargo.toml` version or `CHANGELOG.md` edits. The
  breaking phase is marked `feat(capture)!` and rides the daily train
  (`decisions:bob-cli-releases-ride-a-daily-train`). No new subcommand or public flag.
  JSON changes are additive only. `capture-parse` stays byte-identical: grammar 43,
  `schema_version` 1, and `ref_parent.source` still `"default"` when no route was typed.
  Each phase states its keystroke-lane cost with before and after benches
  (`decisions:capture-keystrokes-have-latency-budgets`).
- **R9 (nit).** The task is typed `FIX`, but it is really a policy change.

## Where the code differs from the report (verified; follow the code)

1. **Ref-context route completion does not exist yet.**
   `route_candidates(bob_dir, query)` in `src/native/capture_complete/candidates.rs`
   gets no item context. The report's "stop ranking `mac_inbox` at row 0 in ref context"
   is new work, done in phase `inbox-facts` below. It reuses the editor item that
   `engine.rs` already computes (`editor_item_at_with`) and the same reference predicate
   as `stage_one_candidates` in `directives.rs` (`EditorMode::Ref`, a `RefUrl` span, or
   `bare_url_reference`). Factor that predicate into one shared helper rather than
   copying it.
2. **The Mac docs live in bob-mac-capture `docs/`** (`protocol.md`, `capture-panel.md`,
   `keyboard.md`, `pickers.md`). bob-cli's site mounts them, and bob-cli
   `docs/reference/mac-capture/` is an untracked build copy. Edit them only in the Mac
   repo.
3. **No hard-coded inbox route list in Swift.** The report's older-bob fallback ("drop
   `kind == "inbox"` plus known-inbox routes") would put inbox heuristics in the app,
   against `decisions:mac-capture-is-a-thin-client`. The fallback is `kind == "inbox"`
   only; an older bob may still show the four area-typed inboxes.
4. **Where the existing guard runs.** The precedent `require_inbox_route_choice` guard
   runs after planning, in `capture()` (`src/native/capture/mod.rs`). The new refusal
   goes inside the planner, right after `assign_ref_verdicts` (`plan.rs`, the
   `let mut ref_assignments = …` line). That is before move-choice prep, item planning,
   or job staging, so dry-run and submit share it, and every nested `plan_capture_batch`
   caller sees the same rule.
5. **The listen hint can drop `-P`.** `bob ref create <URL> -L` on an already-captured
   source runs its attach before requiring `-P` (`check_duplicate_before_parent` in
   `src/native/highlights_ref/create.rs`).
6. **The Mac has no release train.** It installs from source (`just install`, or bob-cli
   `just install-all`). "Mac ships first" therefore means the Mac phase lands on master
   before the bob `!` phase. Bryan should reinstall the Mac app before the train that
   carries `ref-refusal`. Old Mac plus new bob degrades safely: a visible coded refusal,
   never a silent inbox capture.

## Ship order (resolved here, not a decision)

The report's open question 4 changes the phase graph, so I resolved it here using the
report's own default. `ref-refusal` depends on `mac-picker`. The verified reason:
today's auto-open requires a dry run that _succeeds_ with `placement == "queued"`, so
once bob refuses, that trigger can never fire. The Mac must already understand the
refusal. Both phases may still land on the same train day.

## The `ref_parent_required` contract (fixed here; both repos code against it)

This is an exit-2 usage error (`CaptureError::usage_code` plus an `extra` map, like
`inbox_route_choice_required`). JSON form:

```json
{
  "ok": false,
  "error": "<teaching message>",
  "code": "ref_parent_required",
  "ref_parent_required": {
    "items": [
      {
        "item": 1,
        "url": "https://example.com/essay",
        "display": "example.com/essay",
        "verdict": "not_found",
        "line": 1,
        "insert_at": 25
      }
    ]
  }
}
```

- `items` lists every refusing item in draft order. `item` is the 1-based item number
  used in capture messages. `line` is the item's first source line.
- `insert_at` is a UTF-8 byte offset into the raw draft text: the end of that item's
  head line, before its line terminator. The defining property, which is tested:
  splicing ` @<route>` at `insert_at` makes that item's parent source `explicit`. When
  several offsets are spliced, apply them in descending offset order. `insert_at` is
  `null` for template-expanded rows (`template_row` is set). The Mac never splices into
  template text.
- Human copy follows the existing refusal style. One item: _"example.com/essay would
  become a reference, which needs a home — add `@<area-or-project>`, type `@mac_inbox`
  to file it later, or use `-R` to keep it a plain task"_. Several items: list them, and
  lead with _"`@@<route>` on its own line files them all"_. Never rewrite the draft to
  `@mac_inbox` automatically.

> [!decision] inbox_hatch = refuse Also refuse an _explicit or global_ parent that is an
> inbox note. Use `is_inbox_note` (`src/native/task_complete/successors.rs`) on the
> resolved parent, with the code `ref_parent_inbox_refused` and the same payload shape.
> The copy drops the "type `@mac_inbox`" clause and keeps `-R`. The Mac shows this
> refusal like `ref_parent_required`, and the card never offers inboxes.

> [!decision] cli_scope = panel Do not refuse unconditionally. Add a hidden
> `--require-ref-parent` guard flag to `bob capture`, modeled on
> `--require-inbox-route-choice`, including how it is hidden from help. Also add a
> positive capability advert, following the panel's existing `…CapabilityAdvertised`
> pattern: an older bob treats unknown flags as task text, as `BobProcessClient.swift`
> warns. Phase `mac-picker` passes the flag only when the advert is present. Terminal
> `bob capture '<URL>'` keeps today's `mac_inbox` default, and the change ships as a
> plain `feat(capture)` with no `!`. Docs describe the guard as panel-only.

## Phase `inbox-facts` — bob-cli additive inbox facts (small)

Keystroke lanes touched: `capture-targets` and `capture-complete` route completion.

1. **`is_inbox` on `capture-targets`.** Add `is_inbox: bool` to `CaptureTarget`
   (`src/native/capture_targets.rs`) and serialize it on every row of every scanner
   variant, including completion scans. It is true for the synthetic default `mac_inbox`
   target, for `inbox.md`, and for direct **area** children whose frontmatter `parent`
   resolves to `inbox`. Projects, untyped notes, and grandchildren are never inboxes.
   This mirrors `is_inbox_note` exactly. Derive it from facts the scan already holds
   (route, kind, `parent_raw` from the snapshot's lite facts), with **no extra file
   reads or index builds per target**. Add a parity test: in a fixture vault with all
   five real inbox notes (`inbox`, `mac_inbox`, `gkeep_inbox`, `gmail_inbox`,
   `meet_inbox`, each `type: [[area]]`; the latter four have `parent: "[[inbox]]"`),
   plus a project child of `inbox` and an area grandchild, the scan's `is_inbox` equals
   `is_inbox_note` for every note.
2. **Ref-context route ranking.** In `capture-complete`, route completion
   (`CompletionContext::Route` in `engine.rs`) gets a "reference item" flag. Compute it
   from the already-computed editor item using the shared predicate (see "Where the code
   differs", item 1). When the flag is set and the query is empty, omit `is_inbox`
   targets. Typed queries keep today's prefix, alias, and substring ranking, so `@mac`
   still finds the hatch. Non-reference drafts are unchanged; the existing test
   `route_completion_lists_every_target_for_an_empty_query` must still pass. Add tests
   for `https://example.com/essay @` (no inbox rows) and
   `https://example.com/essay @mac` (`mac_inbox` offered).
3. **Listen hint.** `listen_hint_for_unchanged` (`plan.rs`) omits ` -P <route>` when the
   item's ref parent source is `Default`, giving `bob ref create <URL> -L`. A typed
   route keeps `-P <route>`. Update its tests.
4. **Docs** (read `sase memory read docs.md` first): add `is_inbox` to the
   `capture-targets` row in `docs/reference/json-outputs.md`, and document it wherever
   `docs/capture.md` describes `capture-targets` fields and route completion ordering.
   No clap help changes are needed.
5. **Gates.** Run `just check` and `just docs-check`. Run `scripts/dev/bench_capture`
   before and after for the `capture-targets` and route-completion lanes, and report the
   numbers. Expect no measurable change; a regression over 20% blocks landing. Commit as
   `feat(capture): …` with no `!`.

## Phase `mac-picker` — Bob Mac Capture parent picker (medium)

Work in the linked `bob-mac-capture` repo: open it with `/sase_repo` and read its
`AGENTS.md`. The bob refusal alone closes every correctness hole; this phase is the UX
that makes the new rule cheap. Contracts it consumes: phase `inbox-facts`'s `is_inbox`
and the `ref_parent_required` payload above (decode both with `decodeIfPresent`, so an
older bob still works).

1. **Decode.** Add `isInbox: Bool?` to the Swift `CaptureTarget`. Decode the
   `ref_parent_required` failure payload on the capture failure type, next to
   `inboxRoute`.
2. **When the picker opens (Return-triggered, no auto-open).** Retire
   `maybeAutoOpenFileUnder` and the mid-typing auto-open. On Return, open the picker
   instead of submitting when the latest finished analysis **for this exact draft** is
   either:
   - (a) a new bob's dry-run refusal with code `ref_parent_required`, or
   - (b) an older bob's successful single-item dry run with `kind == "ref"`,
     `placement == "queued"`, `ref.parent.source == "default"`, and a queueable verdict.

   Also open it when a submit itself returns `ref_parent_required` (the fast-Return
   race), with the draft preserved. While bob reports `ref_parent_required` in the live
   preview, show it calmly as "needs a home — ↩ to choose", not as a red preview
   failure. Library hits and routed drafts never open it.

3. **Pool and order.** Cached `capture-targets` rows with kind `area` or `project` and
   `isInbox != true`. With an older bob that omits `is_inbox`, drop only
   `kind == "inbox"`. Order: last-used non-inbox parent, then cache order, matching
   aliases. Remove the `mac_inbox` pin from `CaptureRefFileUnder.orderedTargets`.
   First-run selection follows decision `first_run`.
4. **Filtering and accepting.** A dedicated filter field takes focus; typing filters
   with the existing `CaptureRefFileUnder.matches` ranking and **never edits the
   draft**. Build it on the panel's existing picker infrastructure
   (`CapturePickerState`, `CapturePickerFilterField`, `CapturePickerView`) as a new
   picker kind, modeled on `CaptureInboxRouteChoiceView` and `RefsReparentCard`. Return
   on a row splices ` @<canonical route>`: at the item's `insert_at` when bob reported
   one, otherwise at the end of the draft (older bob, single item). It then resumes the
   submit that opened the picker. If bob refuses again, for example because more items
   remain, the picker reopens for the next item. Any accept-without-submit chord follows
   the panel's existing picker conventions in `docs/keyboard.md`.
5. **Multi-URL drafts (new bob only).** Step through the payload's items in draft order,
   showing each display URL. Offer an apply-to-all-remaining action that splices the
   same route at every remaining offset, in descending order. Never insert a draft-wide
   `@@route` into a mixed draft, because it would reroute unrelated tasks. Items with
   `insert_at: null` (template rows) are not pickable: show bob's refusal text. An older
   bob's multi-item batches submit as they do today.
6. **Esc and memory.** Esc, `q` outside the filter field, and `Ctrl+[` dismiss without
   choosing (`decisions:q-and-ctrl-bracket-mirror-esc`). The draft is never cleared, and
   the next Return reopens the picker. `rememberRefParent` skips inbox parents
   (`isInbox == true`, or the route equals the `kind == "inbox"` target's route), and a
   stale persisted inbox value is ignored when read. Delete `fileUnderDismissedURL` if
   it becomes unused.
7. **Tests.** Invert `CaptureFileUnderPanelTests` (no auto-open on a bare URL; Esc no
   longer keeps the default) and update `CaptureRefFileUnderTests` and
   `CaptureRefReparentOrderTests` if they share ordering. Add tests for:
   - trigger (a) and trigger (b);
   - the submit-refusal trigger;
   - filter typing never changing the draft;
   - inbox rows absent, with and without `is_inbox`;
   - Esc then Return reopening the picker with the draft intact;
   - multi-URL stepping and apply-to-all splicing at the reported offsets (descending
     order);
   - `insert_at: null` items;
   - skew: old bob success path, stale target cache, Return before analysis settles;
   - `rememberRefParent` refusing inboxes.

   Async tests must never await untimed continuations.

8. **Docs** (Mac repo `docs/`, gate `just docs-check`): `protocol.md` (replace the File
   under paragraph: Return-triggered, inboxes omitted, Esc no longer keeps the default,
   the `ref_parent_required` and `is_inbox` requirements and their older-bob behavior),
   plus `capture-panel.md`, `keyboard.md`, and `pickers.md`.
9. **Gates.** Compile every Swift change; never skip compiling. Run
   `just portable-check` (on athena if `swift` is missing). Do a best-effort scratch
   typecheck on the mac (`bundle.sh` plus `just typecheck-tests`). Run
   `Scripts/macos-ci-check` before landing. After every push, watch the exact-SHA macOS
   run to green with `/sase_monitor`, and never close the phase while macOS Build is
   unverified. Latency: picker first open ≤ 100 ms and local filter ≤ 16 ms (the budgets
   in `decisions:capture-keystrokes-have-latency-budgets`). Format only changed lines
   (`.swift-format`).

> [!decision] mac_picker = inline Skip the new picker kind. Keep the synthesized inline
> File under list (`fileUnderCompletion`), opened by the same Return and submit-refusal
> triggers instead of auto-open, with the same inbox filtering, `rememberRefParent`,
> Esc, and `insert_at` rules. Typing still edits the draft (accepted limitation). Return
> accepts the row only; the next Return submits. Drop the multi-URL stepping UI:
> multi-item refusals show bob's text and the user types `@@route` or per-line routes.
> Tests and docs shrink to match. This phase is then closer to small.

> [!decision] first_run = none With no remembered parent, open with no selected row and
> an empty filter. Return does nothing until a row is selected or typed into view, so a
> double Return never files under an arbitrary first target.

## Phase `ref-refusal` — bob-cli planner refusal (medium)

Keystroke lane touched: `capture --dry-run`. A bare queued URL now returns early, so the
lane should get faster; bench it anyway.

1. **The refusal.** In `plan_capture_batch_inner` (`src/native/capture/plan.rs`), right
   after `assign_ref_verdicts`, collect every parsed item with
   `ref_source == Some(RefParentSource::Default)` whose assignment verdict is queueable.
   Use the same `matches!(verdict, "not_found" | "legacy" | "unknown")` test as
   `plan_ref_item`, factored into one helper both sites call. If any exist, return
   `CaptureError::ref_parent_required(…)`, a new constructor in `output.rs` that builds
   the payload above. Compute `insert_at` from the parsed item's `start` and head line,
   and use `null` when `template_row` is set. Keep `RefParentSource::Default` (it still
   describes no-op items and legacy jobs). Do not touch `capture-parse`.
2. **Human output.** `print_capture_error` prints the teaching message; for several
   items, also print the item list.
3. **Tests (`tests/cli/capture/ref.rs` and planner unit tests).** Invert the roughly 19
   `mac_inbox` happy-path expectations. Find every other bare-URL ref capture in the
   tests (grep for `"placement": "queued"`, `file it later`, and `source` `"default"`)
   and route or invert each one. Required cases:
   - a bare URL refuses in dry-run and real mode with the code and payload, no job file,
     and a byte-identical vault;
   - `URL @sase`, `@sase URL`, `@@sase` + URL, `-r sase`, and `URL @mac_inbox` all queue
     with the correct `source`;
   - all four no-op verdicts pass bare;
   - an explicit-route typo on an unchanged item still errors;
   - duplicate ordering: bare-then-routed refuses (item 1 listed); routed-then-bare
     passes;
   - a multi-URL batch refuses once, listing every item, and `@@route` fixes it;
   - a mixed task plus URL batch refuses as a whole;
   - `%l` follows the rule;
   - template-row URLs refuse with `insert_at: null`;
   - `-R` stays an inbox task, and `@nope` stays the resolver error;
   - splicing ` @route` at each reported `insert_at` turns the batch into a success;
   - legacy pending jobs without `parent` still drain to `mac_inbox`;
   - `gkeep` pull tests stay green, unchanged.
4. **Docs** (read `sase memory read docs.md` first):
   - `docs/capture.md`: the bare-URL table row, the "Saving links to your reading queue"
     section (the `mac_inbox` / `· file it later` happy path becomes the typed hatch
     line), the refusal-code list, and the verdict table.
   - `docs/guides/save-link-to-reading-queue.md`: its first example is now the refusing
     form.
   - `docs/reference/capture-syntax.md`: the bare-URL row and section; also fix the
     pre-existing `URL @route` sample that wrongly shows `work.md · file it later`.
   - `docs/reference/json-outputs.md`.
   - `docs/ref.md`: the "Save a bare public link quickly" row, and the URL-routing
     wording on `@@route` / `-r` for references wherever it contradicts the code.
   - Clap help in `src/native/capture/cli.rs`.

   Run `just docs-check`.

5. **Gates.** Run `just check` and bench the dry-run lane before and after with
   `scripts/dev/bench_capture`. Commit as `feat(capture)!: …`, which rides the next
   train. Edit no versions or changelog.

> [!decision] cli_scope = panel Instead of step 1's unconditional refusal, gate it on
> the hidden `--require-ref-parent` request flag. Add the capability advert, and leave
> the human CLI default and its tests unchanged (add guard-on tests instead). Commit as
> `feat(capture): …` with no `!`.

## Follow-ups (not in this epic)

- If decision `decision_record` is answered yes, phase `ref-refusal` (or the epic's land
  step) writes the decisions strand "Queued capture refs name their parent" through
  `/sase_memory_write`. It records R1–R7, the rejected alternatives (Mac-only check,
  hidden or opt-in flags, `needs: ["ref_parent"]`, auto-inserting last-used, banning the
  typed hatch, a new sigil, smarter silent defaults), the cost, and the reopen
  conditions. If answered no, follow the `/sase_memory_write` rules for declined
  changes; nobody writes the strand.
- If the hatch is abused (inbox-parented births become common), tighten to
  `ref_parent_inbox_refused`. That is a one-line `is_inbox_note` check.
