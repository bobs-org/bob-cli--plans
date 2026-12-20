---
tier: tale
title: Publish Bob CLI memory for task-owned SASE blocks
goal:
  Bob CLI memory defines the shipped SASE Block, records the Zone 3 anatomy and grammar
  52 capture decisions, and marks the two contradicted records as superseded in part.
size: small
decisions:
  glossary_sase_block:
    ask:
      Add the originally requested `glossary:sase-block` strand defining the shipped
      SASE Block (see Step 1 quote)?
    default: false
    memory:
      - glossary:sase-block
    answer: true
  sase_block_decision_records:
    ask:
      Publish the two successor SASE decision records and mark their two predecessors as
      superseded in part?
    default: true
    corrects: Direct children sit in six zones
    memory:
      - decisions:task-block-anatomy
      - decisions:task-owned-sase-blocks
      - decisions:capture-tags-existing-tasks
      - decisions:capture-edits-sase-blocks
    answer: true
proposed_by: bbugyi200.athena.1ov
proposed_with: claude/opus
decided_by: reviewer
decided_via: telegram
create_time: 2026-12-20 05:31:05
status: wip
---

# Publish Bob CLI memory for task-owned SASE blocks

This tale is memory-only publication for the task-owned SASE blocks work (`dev-z.2.1`,
commissioned by `dev-z` / `^sase-macro-code-blocks`). The feature has already landed on
`master`; this plan only publishes durable memory for it. Do **not** change Rust, tests,
fixtures, hand-written docs, `Cargo.toml` versions, or `CHANGELOG.md`
(`decisions:bob-cli-releases-ride-a-daily-train`). Do **not** create, close, or modify
any SASE bead (`dev-z`, `dev-z.2`, `dev-z.2.1`, `dev-z.2.1.12` included). The only hand
edits are the four memory strands below. Everything else in the diff comes from the
generators.

Settled legend decisions (final, do not re-ask): `fence_syntax = bare` (canonical
writers emit bare tab-indented fences, tolerantly read direct-child bullet fences, and
normalize them in `bob task tidy`) and `bob_cli_decision_records = yes`.

## Governing records

- `decisions:task-block-anatomy`: superseded in part here by
  `decisions:task-owned-sase-blocks`.
- `decisions:capture-tags-existing-tasks`: superseded in part here by
  `decisions:capture-edits-sase-blocks`. Its own supersession of
  `decisions:capture-percent-o-tags-tasks` is the format to copy.
- `decisions:capture-percent-o-tags-tasks`: the house pattern for a `superseded-in-part`
  mark, with the roster phrase and the closing `Superseded in part by [[...]]: ...`
  line.
- `decisions:mac-capture-is-a-thin-client`: capture clients render the spans Bob
  returns. The new records must say Bob owns the recipe envelope while the payload stays
  opaque.
- `decisions:bob-cli-releases-ride-a-daily-train`: no version or changelog edits.

## Ground truth to cite (already on `master`, range `0fd86da8..ad825fff`)

Anatomy, transfers, and requests:

- `51269616` `feat(markdown): index fenced content and task-owned SASE blocks`
- `1222a218` `fix(tasks): keep fenced Markdown out of task and request discovery`
  (`tests/fixtures/task_reqs/vectors.json` `RQ29`–`RQ31`)
- `cb750e25` `feat(agents): protect task SASE blocks during signed Markdown writes`
- `a3ca2218` `feat(agents)!: version requests and bind claims to recipes` (requests
  `schema_version: 2`, `sase_block` with `sha256:` `revision`)
- `f2d47949`
  `feat(tasks)!: register the SASE block as a single child in the third writer zone`
- `6458194c` `feat(tasks): write bare SASE fences and normalize them in tidy`
  (`tests/fixtures/task_reqs/layout.json` `RL76`–`RL86`, `writes.json` `RW100`–`RW108`)
- `1a1354a9` `feat(tasks): preserve SASE recipes across task transfers`
- `0ef4e323` `feat(tasks)!: resolve SASE recipes during task merge` (`MG27`–`MG29`,
  `merge_sase_block_invalid`, `merge_sase_block_conflict`)

Capture:

- `b977061d`
  `feat(capture): isolate raw SASE block tails and child fences before marker parsing`
- `ca799e10` `feat(capture): plan Zone 3 SASE edits and dry-run metadata`
- `2ad24260` `feat(capture)!: publish grammar 52 SASE block contracts`
  (`GRAMMAR_REVISION = 52`)
- `59eb46b5`, `e6a05c9a`, `b034b4af`, `ad825fff`: payload isolation, dispatch-contract,
  claim, and clear verification (`tests/cli/agents_claim.rs`,
  `tests/cli/agents_refuse.rs`), search index, and reconcile-lock isolation. `0343c804`
  and `2fa74c4d` are the grammar 52 benchmark and syntax-reference commits.

Design: `plan:202612/bob_cli_sase_blocks.md` (its `records` section) and
`research:202612/sase_macro_code_blocks/sase_macro_code_blocks__final.md`, whose
explicit snapshot ref is `file:explicit:36a4181de244f1effd8b84b5`. Read both with
`sase artifact read`. Cite the `research:` ref in the strands. Use the research's "Why
alternative approaches lose", "Disagreements and the calls made", and "Justified
requirement adjustments" (R1) sections as the source for rejected alternatives.

Before you write each sentence, check it against the shipped docs, which are the
authority: `docs/task-anatomy.md` (zones, the `sase-block` row, the `< >` glyph path,
and the ink tier), `docs/task-requirements.md` §3 (Zone 3, tidy normalization,
`set_sase_block`/`clear_sase_block`, `sase_invalid`), `docs/task-move.md`,
`docs/task-archive.md`, `docs/task-split.md`, `docs/task-merge.md`, `docs/agents.md`
(requests schema 2 and `sase_block`), `docs/capture.md` `#sase-recipes` and the `%o`
existing-task section, and
`docs/reference/{capture-syntax,json-capture,json-outputs,compatibility}.md` (grammar 52
entry).

## Step 0: Read memory through the audited path

Use `/sase_memory_write` and record its use. Read `decisions:task-block-anatomy`,
`decisions:capture-tags-existing-tasks`, `decisions:capture-percent-o-tags-tasks`,
`glossary:copy-chip`, `glossary:command-chip`, `glossary:capture`,
`glossary:task-requirement`, `glossary:note-bullet`, and `glossary:task-drawer` with
`/sase_memory_read`. Also read `roster:decisions`. Then copy the frontmatter shape
(title, aliases, origin/scope metadata, and for the two older records `metadata.status`
and `superseded_by`) from the existing sibling files under `sase/memory/glossary/` and
`sase/memory/decisions/`. Do not invent new keys. If the strands are already published
(for example, a re-run), verify them against the criteria below instead of duplicating
them.

## Step 1: `glossary:sase-block`

> [!decision] glossary_sase_block

The original request read: “As a part of this change, we should add an excellent new
"sase block" glossary memory strand to the bob-cli project.” This planning run was
launched by an agent through LaunchApproval, so `sase plan validate` cannot verify that
quote against a human prompt in `bob-cli`. The decision therefore defaults to off, and
Bryan's explicit approval at plan review is the authorization. If the reviewer leaves
`glossary_sase_block` off, skip this step and file nothing, because a human turned it
off. If the reviewer turns it on, create `sase/memory/glossary/sase-block.md` with title
`SASE Block` and aliases `sase block`, `sase fence`, `sase code block`. Match the house
style of `glossary:copy-chip` and `glossary:command-chip`: tight definitional prose, a
`Not a …` contrast sentence, and no headings. Base the body on the research report's
section 7 draft, but replace the desktop-client sentence. The `bob-sase` Obsidian plugin
and Bob Mac Capture's resident `sase lsp` integration have **not** shipped, so describe
only `bob-cli`'s own shipped contracts. Target text (tighten wording if you like, but
keep every fact and verify each against the docs):

````markdown
A task-owned fenced code block with info string `sase`, sitting as a direct child of a
`#task` in Zone 3 (after managed links, before [[task-requirement|requirements]]). It
holds the reusable SASE launch recipe for that task: an optional leading project
override (`+project`), directives (`%m:`, `%e:`, `%q:`, `%dispatch:`), macros and macro
swarms (`#plan`, `#research_swarm`, `#commit`, `#pr:`), `{{ bead_id }}` Jinja
expressions, and framing instructions. The task's title, requirements, and notes stay
quoted literal data. Bob writes the block as a bare tab-indented fence with lowercase
`sase` and a fence run longer than any inside the payload. A hand-typed `- ```sase`
bullet fence reads the same way, and `bob task tidy` normalizes it.

A task owns at most one direct SASE block. `bob-cli` treats its payload as opaque UTF-8.
It imports no SASE code and excludes the fence from quoted note snapshots.
`bob agents requests` (schema 2) reports the block as `sase_block` with an exact
`sha256:` revision over the payload bytes. The revision is never whitespace-normalized
and also feeds the request digests. A duplicate or unclosed direct block reports
`invalid`. Bob carries the block byte for byte through `bob task tidy`, `move`, and
`archive`. On `split`, the block stays on the original task. On `merge`, the target
keeps or adopts one recipe, and distinct payloads refuse. Bob refuses any signed agent
(`agent.name_env`) that tries to add, edit, or remove the block. A SASE block without
`#agent` is an inert draft that creates no bead and launches nothing. `bob agents bind`
consumes `#agent` on claim and keeps the SASE block intact for inspection and redos.

In [[capture]], a trailing `%sase: <text>` writes a single-line SASE block, and a child
`sase` fence writes a multi-line block. `%sase!` clears an existing block on an explicit
open `@route+id` target. `%o:agent` placed before the recipe arms the task in the same
write. `bob capture-parse` reports the payload as `sase_block_payload` byte spans.
`bob capture --dry-run` reports the target's `existing_sase_block` and `inferred_route`.
Clients edit recipes through these contracts without learning SASE grammar.

Not an ordinary fenced code block inside a [[note-bullet]] or [[task-drawer]] (depth ≥ 2
stays inert prose), not the `#agent` trigger tag, and not a [[copy-chip]] or
[[command-chip]].
````

Every `[[...]]` target must resolve in `bob-cli`. They all exist today as glossary
slugs: `task-requirement`, `capture`, `note-bullet`, `task-drawer`, `copy-chip`, and
`command-chip`. Confirm with `sase memory init`, which must emit no unresolved-link
warning, and with `just docs-check`.

## Step 2: `decisions:task-owned-sase-blocks` (successor to `decisions:task-block-anatomy`)

> [!decision] sase_block_decision_records

Create the new `decisions:task-owned-sase-blocks` strand in the decisions web. Suggested
title: **A Task Owns At Most One SASE Block, In Zone 3**. Add aliases such as
`sase block zone`, `seven zones`, and `task-owned sase fence`. Use the record anatomy
the web requires: **Applies to.** (bob-cli writers and readers; bob-plugins and Bob Mac
Capture draw from bob's classification), **Claim.**, **Why.**, **Rejected
alternatives.**, **Cost.**, **Reopens when.**, **Evidence.**, then a closing
`Supersedes in part [[decisions:task-block-anatomy]]: ...` line. The claim must cover:

- **Seven writer zones.** Cancel Log; managed links; **SASE block**; requirements;
  authored rows; drawers; logs. Zone order stays a writer rule plus `bob task tidy`,
  never a validity rule.
- **The new direct fenced role.** `sase-block` (`TaskChildKind::SaseBlock`,
  `AnatomyRole::SaseBlock`) at depth 1. Only the opener line gets a row; body and closer
  lines get none. Bullet and bare openers are equivalent. Exact fence extent: the block
  is the opener through its matching closer, and it moves as one unit.
- **Glyph.** The paired angle brackets `< >` monochrome stroke glyph in the shared
  stroke family (`16×16` viewBox, `stroke-width="1.75"`), with the `sase-block` ink
  tier. Copy the exact path and ink values from `docs/task-anatomy.md`.
- **Bare canonical syntax.** Writers emit a bare child-indented fence with lowercase
  `sase` and a dynamic fence length longer than any run in the payload. A direct-child
  bullet fence is read tolerantly and normalized by `bob task tidy`. Empty blocks are
  omitted. Conflicting or unclosed candidates refuse writes with `sase_invalid`. Fences
  at depth ≥ 2 (under a req, note, drawer, or log) stay inert prose, and fenced content
  never yields tasks, reqs, links, or drawers.
- **Transfers.** `bob task move` and `archive` carry the block byte for byte. `split`
  never offers it as a candidate and leaves it on the original task. `merge` into a task
  keeps the target's recipe or adopts one source recipe in Zone 3, coalesces
  byte-identical payloads, refuses distinct payloads (`merge_sase_block_conflict`) or
  invalid ownership (`merge_sase_block_invalid`) before any write, and leaves source
  recipes on tombstones. Drawer and section destinations never receive a recipe. Signed
  agents (`agent.name_env`) cannot create, edit, or remove the block.
- **What stands.** State explicitly that only note bullets keep Obsidian's default dot
  and that the three note homes are unchanged.

For **Rejected alternatives**, include at least: the list-bullet `- ```sase` as the
canonical form (CommonMark closing-fence bugs and mixed indentation, against the
`bob-copy`/`bob-run` bare-fence precedent); placement after requirements or in a drawer
(the recipe would hide below long checklists, and tidy or first-req scoop would file it
into Notes); YAML drawers or inline fields (a second config dialect); sidecar prompt
files (they drift across move, split, and merge); and treating the whole task body as
prompt (it would make quoted literal data executable). For **Cost**, note the new
registry role, vectors, and glyph every plugin twin must mirror, and that canonical tidy
rewrites bullet fences. For **Reopens when**, include: a task needs more than one
recipe, Bryan wants the recipe somewhere other than Zone 3, or CommonMark or Obsidian
fence handling breaks the bare form. For **Evidence**, cite the design refs, the docs
listed above, `tests/fixtures/task_anatomy/vectors.json`,
`tests/fixtures/task_reqs/{vectors,layout,writes}.json`, the relevant test files named
in the commits (for example `src/native/note_tasks/sase_blocks/tests.rs`,
`tests/cli/task_move.rs`, `tests/cli/task_split.rs`, `tests/cli/task_merge.rs`), and the
commits `51269616`, `1222a218`, `cb750e25`, `f2d47949`, `6458194c`, `1a1354a9`, and
`0ef4e323` (add `a3ca2218` for the requests contract).

## Step 3: `decisions:capture-edits-sase-blocks` (successor to `decisions:capture-tags-existing-tasks`)

Create the new `decisions:capture-edits-sase-blocks` strand in the decisions web.
Suggested title: **Capture Edits A Task's SASE Block Through An Explicit Plus Target**.
Use the same record anatomy, then a closing
`Supersedes in part [[decisions:capture-tags-existing-tasks]]: ...` line. Describe
**only** the approved exception and grammar 52:

- A resolved, open, marker-only `@route+id` item may set or replace the target's Zone 3
  SASE block with a trailing `%sase: <text>` or a standalone child `sase` fence, or
  clear it with `%sase!`. It may optionally add `%o:agent` before `%sase:`, or on the
  header with a child fence, to arm `#agent` in the same atomic write. Nothing else may
  share the item. The edit skips Ensure Next and preserves lane, status, dates, links,
  and the daily ledger. `%sase!` leaves any request tag in place. One tail or one fence
  per item is allowed, and combining them refuses. An empty tail previews the current
  recipe but refuses on submit. The payload is raw: Bob skips at most one separating
  space and never interprets marker-looking text in the payload.
- New tasks may carry the same `%sase:` tail or child fence as a draft recipe.
- Grammar 52 (`GRAMMAR_REVISION = 52`, `feat(capture)!`). `bob capture-parse` emits
  `sase_block_payload` spans (zero-based half-open UTF-8 byte offsets over payload bytes
  only) with `sase_payload_source`. `bob capture --dry-run` reports
  `existing_sase_block` (`absent`/`present`/`invalid`) and `inferred_route`. Existing
  edits report exact before/after `task_blocks` diff rows. `schema_version` stays 1.
- **What stands.** Tag-only `%o:<tag>` behavior, `tag_conflict` group checks (with Task
  Card Tags as the swap gesture), refusal of every other operation on the item, and bare
  `@route+id` Ensure Next all remain exactly as `decisions:capture-tags-existing-tasks`
  states.

For **Rejected alternatives**, include at least: treating bare `@route+id` as a recipe
edit (it already means Ensure Next); per-option tags such as `#agent_plan` (the
combinatorial growth `decisions:capture-percent-o-tags-tasks` rejected, and `bind`
strips them); recipe editing only through Obsidian or a mouse-only modal (Capture is
keyboard-first); and letting `bob-cli` parse SASE grammar (it would couple Bob to SASE
and break `decisions:mac-capture-is-a-thin-client`). For **Cost**, cite the breaking
grammar bump, the client gate, and raw-payload carving ahead of `%s` directive and draft
splitting. For **Reopens when**, include: recipe edits are needed on colon-linked or
closed tasks, a client needs Bob to interpret SASE payload, or measured preview latency
breaks `decisions:capture-keystrokes-have-latency-budgets`. For **Evidence**, cite the
design refs, `docs/capture.md`,
`docs/reference/{capture-syntax,json-capture,json-outputs,compatibility}.md`,
`tests/fixtures/capture_sase/parse.json`, `tests/cli/capture/sase_blocks.rs`,
`tests/cli/agents_claim.rs`, `tests/cli/agents_refuse.rs`, and the commits `b977061d`,
`ca799e10`, `2ad24260`, `59eb46b5`, `e6a05c9a`, `b034b4af`, and `ad825fff`.

## Step 4: Supersession marks on the two older records

Edit only the frontmatter and add one closing line to each older strand. Leave every
existing body sentence byte-identical:

- `decisions:task-block-anatomy`: set `metadata.status: superseded-in-part` and
  `superseded_by` to `[[decisions:task-owned-sase-blocks]]`, in whatever target form the
  sibling records use. Append
  `Superseded in part by [[decisions:task-owned-sase-blocks]]: direct children now sit in seven writer zones, with a task's single direct SASE block in Zone 3 between managed links and requirements; the roles, note homes, and dot rule otherwise stand.`
- `decisions:capture-tags-existing-tasks`: same keys pointing at
  `decisions:capture-edits-sase-blocks`. Append
  `Superseded in part by [[decisions:capture-edits-sase-blocks]]: a marker-only @route+id item may also set, replace, or clear the task's SASE block, optionally arming #agent with %o:agent; every other operation still cannot share the item.`

Keep each roster phrase short. Each successor's closing `Supersedes in part [[...]]`
line is the forward link.

## Step 5: Regenerate and verify

1. `sase memory init`. This regenerates `AGENTS.md`, provider shims, and
   `sase/memory/README.md`, and resolves the links. Fix any unresolved-link or
   supersession warning it reports for these four strands.
2. `just docs-gen` regenerates `docs/develop/decisions.md` and
   `docs/reference/glossary.md`. Inspect `git diff --stat` and `git diff`. If unrelated
   mounted inventories changed (anything other than these generated pages, the memory
   files, and the instruction files), restore them and report what happened.
3. Read back `roster:decisions`, `decisions:task-block-anatomy`,
   `decisions:capture-tags-existing-tasks`, `decisions:task-owned-sase-blocks`,
   `decisions:capture-edits-sase-blocks`, and `glossary:sase-block` with
   `/sase_memory_read`. Confirm that the roster shows the two `partly superseded by`
   marks, that both older bodies are unchanged apart from the closing line, and that the
   glossary renders with resolved links.
4. `just docs-check` and `git diff --check` must both pass.
5. Commit through the normal finalizer as
   `docs(memory): publish SASE block glossary and decision records` (no `!`, since no
   CLI or JSON contract changes), then finish through `/sase_final`.

## Acceptance criteria

- `glossary:sase-block` exists with title `SASE Block` and the three aliases. It covers
  Zone 3 ownership, the one-per-task rule, inert depth ≥ 2 examples, opaque UTF-8 with
  no SASE imports, exclusion from snapshots, exact `sha256:` revisions in request
  digests, the signed-agent guard, `#agent` arming versus claim preservation, both
  capture forms, `%sase!` on an explicit open `@route+id`, and the three-way contrast.
  It claims no unshipped client integration, and all links resolve.
- `decisions:task-owned-sase-blocks` and `decisions:capture-edits-sase-blocks` exist
  with full record anatomy, link their predecessors, and cite design, docs, fixtures,
  tests, and commits.
- Both older records carry `superseded-in-part`, `superseded_by`, and one back-link
  line, with otherwise byte-identical bodies.
- The generated `AGENTS.md`, shims, memory README, `docs/develop/decisions.md`, and
  `docs/reference/glossary.md` are regenerated. `just docs-check` and `git diff --check`
  pass. No code, test, fixture, hand-written doc, version, changelog, or bead changed.
