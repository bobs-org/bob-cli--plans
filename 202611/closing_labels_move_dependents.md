---
tier: epic
title: Closing labels that move dependents
goal:
  Let a configured cancel or complete relation label hand the source task's open
  dependents to the target before the source closes, record every move on the closed
  source as a frozen MOVED line, and enable it for superseded by, implemented by, and
  verified by.
decisions:
  duplicate_of:
    ask: Should `duplicate of` also move dependents in the first enablement?
    default: true
    why:
      Research R5 and case D show the same false unblock; a closed canonical target is a
      no-op
    answer: true
  memory_decision_record:
    ask: Should the plan add the decisions record closing-labels-can-move-dependents?
    memory:
      - decisions:closing-labels-can-move-dependents
    default: false
    answer: false
  memory_glossary_task_relation:
    ask:
      Should the plan update the Task Relation glossary strand for dependents move and
      MOVED lines?
    memory:
      - glossary:task-relation
    default: false
    answer: true
phases:
  - id: contract
    title: Docs contract and shared vectors for moving closes
    size: medium
    depends_on: []
    description:
      "contract: write the §23 Moving dependents contract, amend CL2/CL4/CP2/CP4, §4
      slots, §19 M2, §21 ML2, the dependency registry and §14 MOVED grammar, config and
      JSON references, and author tests/fixtures/dependent_moves/vectors.json plus
      README."
  - id: config
    title: Long-form close labels in Rust config and label surfaces
    size: medium
    depends_on:
      - contract
    description:
      "config: parse string-or-mapping entries with dependents free|move, expose
      DependentsPolicy, and emit moves_dependents on relations list, capture-complete
      rows, and capture-parse spans, passing the config vectors."
  - id: moved-line
    title: MOVED managed line in Rust grammar and registry
    size: medium
    depends_on:
      - contract
    description:
      "moved-line: add the frozen 🧱 MOVED line parser, formatter, and slot; join it to
      the managed-line registry so Task Link, tree-close, mentions, drawer, tidy, slot,
      and rebasing code treat it like BLOCKS; pass moved_line vectors and MC rows."
  - id: planner
    title: Shared dependent-move planner extracted from task merge
    size: large
    depends_on:
      - moved-line
    description:
      "planner: extract merge's dependent re-pointer into src/native/dependent_moves
      with cycle and missing-id policy knobs, add stay-and-free fates, target
      eligibility, fan-out, and MOVED records; keep bob task merge byte-identical; pass
      rule vectors."
  - id: capture
    title: Capture composes moving closes before cancel and complete
    size: large
    depends_on:
      - config
      - planner
    description:
      "capture: run the planner for moving closing edges before the cancel and complete
      writers in one staged batch, report dependents rows and copy in JSON and human
      output, add the capture-complete estimate, and prove the six invariants."
  - id: relate
    title: bob task relate explicit relation gesture command
    size: large
    depends_on:
      - capture
    description:
      "relate: add bob task relate with the merge shell (lock, sync, retry, guarded
      writes, one commit, dry-run parity) reusing capture's relation and close
      composition byte-for-byte, with pull-in picks, JSON, docs, and completion."
  - id: mac
    title: Mac Capture presents moving closes
    size: small
    depends_on:
      - capture
    description:
      "mac: decode moves_dependents and dependents rows tolerantly, add the
      moves-dependents capsule and badge, render bob's moved and stayed rows and
      submit-hint suffix, regenerate fixtures from a real bob, and gate on macOS CI."
  - id: plugins-lines
    title: MOVED line across Obsidian recognisers and chips
    size: medium
    depends_on:
      - contract
    description:
      "plugins-lines: teach every JS managed-line recogniser and twin about MOVED,
      exempt it from mentions and Task Link scans, render the frozen moved chip in Live
      Preview and Reading view, add the reopen-notice clause, and copy moved_line
      vectors."
  - id: plugins-nav
    title: Obsidian config, cue, and bob task relate delegation
    size: large
    depends_on:
      - relate
      - plugins-lines
    description:
      "plugins-nav: parse long-form labels in nav and cycler, show moves-dependents row
      meta and consequence strip, and delegate moving closes through a new ledger
      api.taskRelate with preview, offers, guarded undo, walk settle, and mobile
      refusal."
  - id: enable
    title: Enable moving labels in chezmoi and verify end to end
    size: small
    depends_on:
      - capture
      - relate
      - mac
      - plugins-lines
      - plugins-nav
    description:
      "enable: after every surface ships, switch superseded by, implemented by, verified
      by (and duplicate of when accepted) to dependents: move in chezmoi, apply it,
      verify each surface on a scratch vault, and land accepted memory changes."
proposed_by: bbugyi200.athena.1ic
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-11-30 13:04:32
status: wip
---

- **PROMPT:**
  [prompts/202611/closing_labels_move_dependents.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202611/closing_labels_move_dependents.md)

# Closing labels that move dependents

## Why this exists

Today a closing label frees everything that waited on its source.
`docs/task-relations.md` §17 CL4 step 4 says a cancel-label commit performs "no
successor offers and no dependency transfer", and §18 CP4 composes the same recovery for
complete labels. So when S is _superseded by_, _implemented by_, or _verified by_ T,
every open task waiting on S is unblocked even though the work it waited for has not
happened yet. The vault shows Bryan patching this by hand twice in the last week: case A
(Roost, `verified by`, 11-30) and case B (WhisperFlow, `superseded by`, 11-25). This
epic closes that false unblock.

Read the research before starting any phase:

```bash
sase artifact read research:202611/closing_label_dependent_handoff/closing_label_dependent_handoff.md "Accepted design for closing labels that move dependents"
```

Bryan accepted every requirement in that report (R1–R8 and the swarm resolutions),
except memory changes, which this plan gates behind its memory decisions. Where this
plan is more specific than the report, this plan wins. Each departure is called out
under "Design calls this plan makes".

Governing decisions (read each with `sase memory read decisions:<keyword> -r "<why>"`
before changing the behavior it governs):

- `decisions:task-deps-are-depends-on-links`: Depends-On is the only stored edge; BLOCKS
  is a projection that is never read back. A move rewrites Depends-On lines and nothing
  else stores an edge.
- `decisions:unblocked-tasks-are-offered`: successor offers stay explicit picks. Moved
  dependents are never offered, and T is never auto-linked.
- `decisions:unblocked-tasks-resurface-as-ticklers`: dependents that stay are recovered
  and stamped exactly as today. Moved dependents never see a transient unblock.
- `decisions:projects-block-from-prj-line`: a `^prj` dependent moves once; residents
  inherit. Project-internal edges are never created.
- `decisions:relation-label-hide-is-suggestions-only`: hide is not disable. A hidden
  moving label still moves.
- `decisions:relation-label-rename-rewrites-history`: a rename never fires effects. It
  warns that a moving label's config needs updating.
- `decisions:mac-capture-is-a-thin-client`: the Mac renders bob's flags and strings and
  decides nothing.
- `decisions:capture-link-drops-blocking-deps`: precedent for capture rewriting
  Depends-On lines inside its staged batch.
- `decisions:bob-cli-releases-ride-a-daily-train`: never edit `Cargo.toml` versions or
  `CHANGELOG.md`. Every JSON change here is additive, so nothing is marked `!`.

## The design

### Configuration: long-form entries, `dependents: free | move`

```yaml
relations:
  cancel_labels:
    - label: duplicate of # decision duplicate_of
      dependents: move
    - label: superseded by
      dependents: move
  complete_labels:
    - label: implemented by
      dependents: move
    - label: verified by
      dependents: move
  successor_labels: [starts after]
  merge_labels: [merged into] # merges always move dependents
```

Grammar: each entry in any of the four lists is either a label string or a mapping with
a required `label`. In `cancel_labels` and `complete_labels` only, the mapping may also
have an optional `dependents: free | move`. A bare string means `dependents: free`, so
every existing config parses byte-for-byte as today. The flow style
`- {label: superseded by, dependents: move}` is the same YAML.

**Why this shape beats `{label: X, transfer_deps: true}`.** All five researchers
rejected `transfer_deps`, and so does this plan:

1. "deps" is directionally ambiguous. Six months from now it reads as S's own
   prerequisites, and moving those would silently block T on work it never owned.
2. "transfer" already names capture's `>` transfer lines, and "hand-off" already names
   the `hand_off` successor-offer group.
3. A boolean cannot grow, while the enum states the dependents' fate in Bob's own words:
   today's close _frees_ them, the new one _moves_ them, and the enum leaves room for
   `ask` later.

`dependents: move` matches the MOVED line and the "now waits on" copy, so config,
record, and cue speak one vocabulary.

Keeping the option inside the existing lists keeps everything about a label in one
place. It stays a strict superset of today's grammar and avoids the rename drift a
sibling `handoff_labels:` list would cause. A unified `relations.labels:` map is the
documented promotion path if a second per-label option ever appears. The long form is
that map partitioned by effect, so a later migration changes no semantics.

**Parse rules: fail toward fewer effects, never toward a silent close-and-free.**

- A bad mapping entry is skipped whole, with one warning that names the list, the
  1-based index, and the reason. Bad means:
  - a missing or illegal `label`;
  - an unknown key;
  - a `dependents` value other than exact `free` or `move`;
  - `dependents` in `merge_labels` or `successor_labels`.

  A skipped label only links: it must never close and free, because that is the outcome
  the flag exists to prevent.

- Duplicate keys in one list collapse and the first entry wins. Conflicting `dependents`
  values warn once.
- These rules are unchanged: the four-list overlap rule, the catalog overlay, hide is
  not disable, host-wide YAML, and "bob never edits config.yml".
- Rollout safety, verified at `src/native/config/relations.rs` `parse_effect_labels`:
  today's Rust and JS parsers skip any mapping with "expected a string". An outdated bob
  or plugin therefore makes a long-form label link-only. That is safe but inert, which
  is why chezmoi flips last.

### Semantics

> When an explicit relation gesture closes S through a label whose policy is
> `dependents: move`, every open task waiting on S waits on T instead, **before** S
> closes. A dependent that cannot wait on T stays on S and is freed by the close exactly
> as today. Nothing ever moves back.

- **What moves (R1).** Only S's open _dependents_: open tasks whose accepted Depends-On
  line names S. S keeps its own prerequisites, notes, dates, logs, and closed history.
- **When it fires (R7).** Once, at the commit of an explicit gesture, exactly like
  CL1/CP1:
  - capture `~` / `~~` (CLI and Mac);
  - the nav Links-to and Linked-from stages, including counted and marked batches;
  - the new `bob task relate`.

  It never fires on reconcile, `bob relations rename`, hand or agent edits of LINKS,
  unlink, relabel away, mirrors, vault sync, config changes, or an `Unchanged` re-add.
  It fires on relabel _into_ a moving label. An already-closed S gets the link only and
  moves nothing. Reopening S never pulls dependents back.

- **Order.** Moves land in the same staged batch as the close, before the close is
  planned, following merge's MG9. Recovery therefore never sees a moved dependent: there
  is no transient unblock, no `[unblocked::]`, and no TICKLER. Write order is T, then
  dependents, then S last, so a partial failure leaves S open: visible duplication,
  never a lost obligation.
- **S's own outcome is unchanged (invariant 6).** A moving label changes S's task line
  exactly as the plain label would. A dependent can never make a close fail.

**Target eligibility.** T can hold dependents only when it is open, writable (not the
previous daily note), not in `done/`, and not an Event Task. Otherwise the result is
`target_verdict` ≠ `accepts`, every dependent stays and is freed, and an amber caveat
names why.

**Per-dependent fates** (`stayed[].reason` codes are final):

| Dependent D                                                                                                                                    | Fate                                                                                                                                               | `reason`             |
| ---------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------- |
| Open, writable, accepted Depends-On, no cycle                                                                                                  | **moves**: S's link becomes T's canonical link and `[dependsOn::]` is rebuilt; D leaves S's BLOCKS line and joins T's; T gains `[id::]` if missing | —                    |
| D already waits on both S and T                                                                                                                | moves, deduplicated to one T edge, and still listed as moved                                                                                       | —                    |
| D **is** T (verification waits on implementation)                                                                                              | stays, freed                                                                                                                                       | `is_target`          |
| T already waits on D, directly or through a chain, against the whole proposed batch graph                                                      | stays, freed                                                                                                                                       | `cycle`              |
| The edge D → T would be project-internal (T is D's own `^prj` or one of its project descendants, or D is a `^prj` and T is inside its project) | stays, freed                                                                                                                                       | `project_internal`   |
| T cannot hold dependents (see eligibility)                                                                                                     | stays, freed                                                                                                                                       | `target_unavailable` |
| Malformed or uncertain Depends-On line, or links that do not match their spans                                                                 | untouched byte-for-byte; warned                                                                                                                    | `malformed_line`     |
| D in the read-only previous daily note                                                                                                         | untouched; warned                                                                                                                                  | `read_only`          |
| D has no `^block-id`                                                                                                                           | moves; an id is **minted** in the batch, as BLOCKS writers and capture `&` do                                                                      | —                    |
| Closed D                                                                                                                                       | never touched or listed                                                                                                                            | —                    |

**Further rules:**

- **Fan-out.** When one S is closed by moving edges to two targets, edges are processed
  in authored order and each proposal is cycle-checked against the graph that already
  includes earlier proposals. D waits on every target that can accept it.
- **Several sources** that move to one T deduplicate D to one T edge.
- **Plain links.** A moved (D, T) pair absorbs any plain LINKS entry between them, as
  MG21 does. Labelled relations stay.
- **Projects.** A `^prj` dependent's own S link moves once. Residents are never given
  manufactured T links.
- **S is a `^prj`.** Only authored incoming edges move, and residents keep today's close
  behavior.
- **Tree close.** For `!`-style tree completes, only S's own dependents move. Embedded
  subtasks free their dependents as today; this is a documented v1 limit.
- **`~~` with a new target.** Dependents move onto the task the capture creates.
  Multi-item drafts plan over earlier items' staged results, so a chain S1 → S2 → S3
  lands on S3.
- **What a move writes.** D's Depends-On line, D's `[dependsOn::]`, D's minted `^id`,
  T's BLOCKS line and `[id::]`, S's BLOCKS line, and S's MOVED line. That is all. A move
  never changes a status, lane, tag, freshness, schedule, priority, or Task Link.
- **Merge labels** always move dependents through the same planner, with merge's
  refusing policies (`merge_dependency_cycle`, `merge_dependent_missing_id`). Their
  bytes, JSON, and copy stay identical. They write no MOVED line in v1 and never carry
  `moves_dependents`.

### The record on S: one frozen `🧱 **MOVED:**` line per target

```markdown
- [-] #task Ship v1 via REST [cancelled:: 2026-11-30] ^rest
  - ⛓️ **DEPENDS ON:** [[#^api-design]]
  - 🧱 **BLOCKS:** [[#^rest-load-test]]
  - 🧱 **MOVED:** [[#^mobile-app]] • [[docs#^api-guide]] → [[#^graphql]]
  - 🪢 **LINKS:** superseded by [[#^graphql]]
```

The block reads top to bottom: what S waited on, what its close freed, what it handed
on, and why. The frozen BLOCKS line already means "was blocking, then freed" (its chip
says `✓ freed N`), so reusing it for moved tasks would lie. When every dependent moves,
S's BLOCKS line is removed by the move itself and only MOVED remains.

**Grammar** (`docs/task-dependencies.md` §14 family):

- **Writer form:** `<indent>- 🧱 **MOVED:** <dep> • <dep> → <target>`.
  - `🧱` is U+1F9F1 with no VS16.
  - `•` is U+2022 and `→` is U+2192, each with one space on both sides.
  - There is exactly one target per line. A fan-out writes one line per target, in
    authored order, each listing exactly the dependents that now wait on that target, so
    every line is always true.
- **Links:** canonical from S's note (`canonical_link`). Dependents are sorted in BK21
  order.
- **Reader tolerance:** `·` or `,` separators, `->` for `→`, and aliased, struck, or
  embedded links.
- **Not a line:** a lowercase label, or a fenced, nested, blockquoted, or marker-less
  row.
- **Malformed:** a missing arrow, an empty side, or prose after the links. A malformed
  line is still a managed line for exclusion purposes; every verdict except not-a-line
  counts.
- **Slot:**
  - after the last BLOCKS subtree;
  - else after the Depends-On subtree;
  - else the Depends-On slot (first child, or second after a first-child Cancel Log).

  A later line, from a fan-out or a reopen-and-re-close, goes after the last existing
  MOVED line. The LINKS slot rule (§4) extends to "after the last subtree of Cancel Log,
  Depends-On, BLOCKS, MOVED, or legacy Sub-projects". Existing lines are never moved.

- **Frozen:** written once by the closing commit. Reconcile and every writer leave it
  alone. `bob task archive`, `bob task move`, and Ctrl+Shift+M rebase its links like any
  managed line. `bob relations rename` never touches it, because it carries no label.
  The membership is a snapshot of the event: if T later hands off to U, S still says T.
- **Closed registry (§2.4).**
  - Rejected by Task Link and Pomodoro scanners, section titles, drawer detection, the
    plan budget, completable sightings, and the Depends-On, BLOCKS, LINKS, LINKED FROM,
    Sub-projects, Schedule, Work, Rotten, and Cancel Log parsers. Their parsers never
    claim it.
  - Tree close and strike/restore never touch it.
  - Mentions rule M2 exempts its links, so no dependent gains a phantom `(💬 mentions)`.
  - `!` or Ctrl+Shift+Enter on it is refused with
    `🧱 MOVED is a record of a closing label · it changes no dependencies`.
  - Ctrl+Enter or Alt+] on one of its links acts root-only.
- **Invariant 5:** deleting every MOVED line changes no blocking, promotion, offer,
  field, or edge. Nothing reads it as input.

**Chip** (bob-ledger-tools, frozen BLOCKS family, muted, no edit controls):

```text
🧱 moved  ( ? Mobile app )  ( ? API guide )  →  ( / GraphQL API )
```

- The status boxes are live, as on frozen BLOCKS chips.
- Each dependent chip's tooltip reads
  `Waited on “{S}” until {date} · now waits on “{T}”`. `{date}` is S's `[cancelled::]`
  or `[completion::]` value, omitted when absent.
- A malformed line renders as plain text, like a malformed BLOCKS line.

### Indication

Name the tasks, add one ⛓ clause to the existing ⊘/✓ sentence, and stay calm. ⛓ is
already merge's dependency glyph, and colour never carries meaning alone. Never say
"unblocked" or "freed" about a moved task. `{S}`, `{T}`, and `{D}` are task texts.
Plurals follow the count.

| Where                                                                                    | Copy                                                                                                                            |
| ---------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| Row meta (nav)                                                                           | `⊘ cancels · ⛓ moves dependents` / `✓ completes · ⛓ moves dependents`                                                           |
| `bob relations list` row / header                                                        | `⊘ cancels source · ⛓ moves dependents`; header adds `· N move`                                                                 |
| zsh label completion                                                                     | `N links · cancels source · moves dependents`                                                                                   |
| Mac capsule                                                                              | the existing effect capsule plus a second `moves dependents` capsule                                                            |
| capture-complete verdict suffix (estimate from S's BLOCKS line minus T; only when k ≥ 1) | `· ⛓ moves {k} dependent(s) to “{T}”`                                                                                           |
| Consequence strip (nav, cancel)                                                          | `⊘ Cancels “{S}” · ⛓ {k} dependent(s) now wait on “{T}” · removes its links from today's open Pomodoros`                        |
| Consequence strip (nav, complete)                                                        | `✓ Completes “{S}” · ⛓ {k} dependent(s) now wait on “{T}” · offers successors`                                                  |
| Stay suffixes                                                                            | `· 1 freed (it is “{T}”)` / `· {n} freed (“{T}” waits on it)` / `· {n} freed (shares a project with “{T}”)`                     |
| Target unavailable (amber)                                                               | `“{T}” is {Status} · nothing to wait on · {n} dependent(s) are freed` (Event Task: `“{T}” is a calendar event · …`)             |
| Capture row, moved (bob-authored)                                                        | `⛓ “{D}” now waits on “{T}”`; dry run `⛓ “{D}” would wait on “{T}”`                                                             |
| Capture row, stayed                                                                      | `🔓 “{D}” freed · it is “{T}”` / `🔓 “{D}” freed · “{T}” waits on it` / `🔓 “{D}” freed · it shares a project with “{T}”`       |
| Capture row, untouched (warning)                                                         | `⚠ “{D}” not moved · its DEPENDS ON line is malformed` / `· it is in the read-only previous daily note`                         |
| Summary clause on the ⊘/✓ row                                                            | `· moved {k} dependent(s) to “{T}”`; dry run `would move`                                                                       |
| Return hint (nav)                                                                        | `↵ link, move deps & cancel` / `↵ link, move deps & complete`                                                                   |
| Batch banner (nav)                                                                       | `⊘ Cancels {N} tasks · ⛓ moves {k} dependents — ↵ again to confirm` (the ✓ and mixed forms follow CP6)                          |
| Notice (nav)                                                                             | `🪢 {S} — {label} → {T} · ⊘ cancelled · ⛓ moved {k} to “{T}”`                                                                   |
| Reopen notice (cycler, task with MOVED lines)                                            | appends `· its {n} moved dependents keep waiting on “{T}”`                                                                      |
| Mobile refusal                                                                           | `⛓ moving dependents needs the desktop app`                                                                                     |
| Rename warning                                                                           | `“{label}” is a cancel label that moves dependents in config.yml — update relations.cancel_labels` (complete variant analogous) |
| Mac submit-hint suffix                                                                   | `· move {k} dependent(s)`                                                                                                       |

The contract phase may polish wording. It must then record the final strings in the
`copy` vectors, because those vectors, not this table, are what code is tested against.

### JSON (additive; every `schema_version` stays 1; omitted when inapplicable)

- **`capture-complete`, `relation_label` rows** gain `moves_dependents: true`.
  - `relation_cancel` and `relation_complete` gain `dependents_estimate: k` (only for a
    moving label), and their `message` gains the estimate suffix.
  - It still never scans the vault.
- **`capture-parse`:** relation-label spans gain `moves_dependents: true`.
- **`capture` (dry run and commit):** `relation_cancels[]` and `relation_completes[]`
  rows gain `dependents` when the label moves:

  ```json
  {"target_verdict": "accepts|closed|archived|event_task|read_only",
   "moved": [{"path", "line", "block_id", "text", "target": {"path", "block_id", "text"}, "minted_block_id": true?, "message"}],
   "stayed": [{"path", "line", "block_id", "text", "reason", "message"}],
   "moved_lines": ["<exact MOVED line text written on S>"],
   "message": "<summary clause>"}
  ```

  - `warnings[]` gains `{code: "relation_dependent_not_moved", message}` for
    `malformed_line` and `read_only`.
  - Task blocks for moved dependents use the new role `moved_dependent`. Never use
    `moved`, which the Mac treats as a transfer.

- **`bob relations list`:** rows gain `moves_dependents`, and the top level gains
  `moving_labels?` (a count).
- **`bob task relate`:** see the relate phase. Its relation rows reuse capture's row
  shapes exactly.

### Architecture

1. **One Rust planner** extracted from `src/native/task_merge/retirement.rs`:
   `find_open_dependents`, `validate_repoint_cycles`, `repoint_dependents`, the BLOCKS
   add and remove helpers, `stamp_target_dependency_id`, and plain-link absorption. It
   moves into `src/native/dependent_moves/` with policy knobs:
   - `on_cycle: Refuse | Stay`
   - `missing_id: Refuse | Mint`
   - `record: bool` (write MOVED lines)

   Merge uses `Refuse/Refuse/false` and stays byte-identical. Labels use
   `Stay/Mint/true`. Preview, counts, MOVED lines, and JSON all derive from this one
   plan.

2. **Capture** composes it in `src/native/capture/relations_close.rs` before
   `plan_relation_cancels` / `plan_relation_completes`, over the guarded staged snapshot
   (`load_staged_snapshot`, as `relations_merge.rs` does).
3. **`bob task relate`** is a scriptable, explicit relation gesture. It uses merge's
   command shell and reuses capture's relation and close composition. It is never a
   third implementation.
4. **Obsidian** keeps its JS cancel and complete paths for closes where nothing would
   move. When a moving label would move at least one dependent other than T, it
   delegates the whole gesture to `bob task relate`, mirroring the shipped merge-label
   delegation (`429a-relation-merge-commit.js` plus ledger `api.taskMerge`). Mobile
   refuses only that case.
5. **Mac** renders bob's flags and strings.
6. **Shared vectors:** `tests/fixtures/dependent_moves/vectors.json` (sections `config`,
   `rule`, `moved_line`, `copy`). bob-cli is authoritative and bob-plugins copies it
   byte-for-byte.

### Invariants (each is a test, in the phase named)

1. A moving close followed by `bob task reconcile --dry-run` reports zero changes
   (capture).
2. No moved dependent is ever transiently unblocked: no `[unblocked::]`, and its status
   stays Blocked (capture).
3. `--dry-run` equals the commit except for dry-run and commit fields, and an
   `Unchanged` re-run writes nothing (capture, relate).
4. On a closed S, the frozen BLOCKS line plus the MOVED lines list exactly S's open
   dependents at close (planner).
5. Deleting every MOVED line changes no blocking, promotion, offer, field, or edge, and
   reconcile stays a no-op (moved-line).
6. S's task-line bytes under a moving label equal those under the plain label (capture).

## Design calls this plan makes

These go beyond, or tighten, the research:

- **One target per MOVED line.** The report allowed `→ [[T1]] • [[T2]]`. One line per
  target keeps every line literally true when a dependent can move to only one of two
  targets, and it keeps the grammar single-arrow.
- **Stay reason `project_internal`** is added, because a D → T edge inside a project is
  excluded from the edge set. Moving it would silently free D anyway, so the plan says
  so honestly.
- **Nav re-confirms on a changed consequence.** On Return, nav previews through bob. If
  bob's authoritative moved count differs from the strip's reverse-index estimate (for
  example, a cycle stay), nav writes nothing and re-renders the strip with bob's named
  list for a fresh Return. This reuses the CL5 rule: "if the consequence changed, nav
  writes nothing".
- **`bob task relate` shape:** `bob task relate -t TARGET [-l LABEL] SOURCE...`. It
  mirrors `bob task merge -i TARGET SOURCE...`. Links-to batches with a moving label and
  more than one target are refused in nav
  (`⛓ moving dependents needs one target · relate them one at a time`), exactly as merge
  allows one target.
- **Delegated completes are capture Done.** A delegated complete uses `!` semantics,
  which strike scoped Task Links at once, where Ctrl+Enter leaves them for reconcile.
  §23 states this difference.
- **Merge stays byte-identical in v1.** No MOVED line on merge tombstones yet. It is
  listed as a follow-up candidate, not built.

## Phase details

Every phase works under these rules:

- Read `AGENTS.md`, and for a linked repo also that repo's own `AGENTS.md` after opening
  it with `/sase_repo`.
- Never hand-edit generated files.
- bob-cli phases run `just docs-check` when docs change. They also run the repo's normal
  Rust gates: `cargo fmt`, clippy, and the relevant `cargo test` targets.
- bob-plugins phases run `npm test`, bump the touched plugins' `manifest.json` versions,
  and deploy with `bob plugins sync`.
- The Mac phase follows that repo's macOS CI rule.

### contract

Docs and vectors only, no Rust behavior. Write the design above as the binding contract.

- **`docs/task-relations.md`**
  - New **§23 Moving dependents** with numbered rules:
    - MD1 the rule;
    - MD2 config;
    - MD3 target eligibility and fates;
    - MD4 what one commit writes, and write order;
    - MD5 the MOVED record;
    - MD6 indication (the copy table);
    - MD7 contracts (JSON);
    - MD8 architecture and atomicity, stated honestly per surface as CL8 does;
    - MD9 `bob task relate` (CLI, JSON, and exit codes; see the relate phase);
    - an MD vector index.
  - Amend CL2 and CP2 (long-form grammar and parse rules).
  - Amend CL4 step 4 and CP4: "…no dependency transfer, unless the label moves
    dependents (§23)".
  - Amend §4 (slot diagram and LINKS slot rule with MOVED), §16 relations list fields,
    §19.2 M2 (add MOVED), and §21 ML2 ("merges always move dependents; `dependents` is
    not accepted in merge_labels").
  - Add the explicit-gesture list entry for `bob task relate` to CL1 and CP1.
- **`docs/task-dependencies.md`**
  - Add a §2.4 registry row for MOVED.
  - Add a new §14 subsection "Moved lines" (grammar, slot, frozen, chip).
  - Add a §14.7 writer-table row: "moving closes write MOVED once; nothing else writes
    it".
  - Add §11.8 MC rows for MOVED, mirroring MC1, MC3–MC5, MC7, MC9, MC14, and MC17:
    - not a Task Link;
    - tree close skips it;
    - strike/restore skips it;
    - `!` refused;
    - recognisers never claim it;
    - archive qualifies its links;
    - move rebases them;
    - Ctrl+Enter acts root-only.
- **References.** Update the `relations.cancel_labels` and `complete_labels` rows in
  `docs/reference/configuration.md`, `docs/reference/json-outputs.md`, and the `~` /
  `~~` closing-label text in `docs/capture.md`. Follow `docs.md` reference memory:
  contracts own behavior, and references own exact facts.
- **`tests/fixtures/dependent_moves/vectors.json`** plus a `README.md` copied in spirit
  from `tests/fixtures/task_cancel/README.md` ("bob-plugins copies this file
  byte-for-byte; a behavior change edits bob-cli first").
  - `config`: YAML → effective keys, policies, and warning count. Cases:
    - bare string;
    - block and flow mappings;
    - `dependents: free`, `move`, `Move`, and `true`;
    - unknown key;
    - missing label;
    - `dependents` in merge and in successor;
    - duplicate keys with conflicting policies;
    - a mapping in two lists (overlap drop);
    - a sequence entry.
  - `rule`: small vault graphs (note texts) plus a gesture → expected moved and stayed
    (with reasons), `target_verdict`, MOVED lines, and post-image Depends-On and BLOCKS
    lines. Cover:
    - every fates-table row;
    - fan-out;
    - several sources;
    - a `^prj` dependent;
    - S as a `^prj`;
    - an id-less D (minted);
    - a closed or archived T, and an Event Task T;
    - an already-closed S;
    - `Unchanged` re-add;
    - vault cases A–E from the research.
  - `moved_line`: parse verdicts (accepted, malformed, not-a-line) and formatter bytes,
    including CRLF, the tab versus space indent, and slot placement next to Cancel Log,
    Depends-On, BLOCKS, LINKS, and an existing MOVED line.
  - `copy`: every string in the indication table, keyed by situation.

  Hand-author `config`, `moved_line`, and `copy` from this plan. Author `rule` expecting
  the planner phase to make it pass; mark any case the contract cannot settle in prose
  as a blocker rather than guessing.

### config

In `src/native/config/relations.rs`:

- Add `enum DependentsPolicy { Free, Move }` and a `dependents` field on the label
  struct (currently `CancelLabel`; rename it to `EffectLabel` if that reads better, with
  type aliases kept).
- Make `parse_effect_labels` accept string-or-mapping per the parse rules. Keep the
  per-entry `serde_yaml::Value` style, because serde untagged unions give weak
  diagnostics.
- Add `RelationsConfig::dependents_policy(key) -> Option<DependentsPolicy>`. It returns
  `Move` for merge labels and the configured policy for cancel and complete labels.
- Add a `moves_dependents(key)` helper that is true only for cancel or complete labels
  with `Move`. This is the flag the JSON surfaces show.

Surfaces:

- `bob relations list`: the JSON row `moves_dependents`, the top-level `moving_labels`,
  the human row clause, and the header `· N move`.
- `capture-complete`: relation-label rows. `capture-parse`: relation-label spans.
- The zsh completion description.
- The rename-warning copy for moving labels (`src/native/relation_labels/rename.rs`).

Tests: the `config` vectors, plus byte-identical output for configs with no mapping
entries. This phase must not change any close behavior yet: a moving label still closes
and frees until the capture phase lands. That is acceptable only because chezmoi flips
last.

### moved-line

- Add `src/native/task_dependencies/moved.rs`, next to `blocks.rs`, containing:
  - `MovedLine` parse verdicts;
  - `is_moved_line`;
  - `format_moved_line(indent, deps, target)`;
  - `moved_insert_slot`.
- Join MOVED to the registry through `is_managed_dependency_line` and
  `is_managed_link_line` (`src/native/task_dependencies/mod.rs`).
- **Audit every caller** (about 19, plus `task_children::classify_task_child`, the
  mentions `is_edge_line`, `capture_drawers::is_managed_drawer_line`, tidy ordering, and
  the plan budget). Fix any caller that treats those predicates as "this is an editable
  dependency line"; MOVED must be excluded, never parsed as an edge.
- Drawer detection must reject the managed MOVED row by its emoji and label shape. It
  must not reserve a plain user drawer titled "Moved".
- Extend the LINKS and LINKED FROM slot helpers (`src/native/task_relations/format.rs`)
  and tidy's managed-links zone so MOVED sits after BLOCKS and before LINKS.
- Confirm that the generic link rebasing in `bob task archive` / `move` covers MOVED
  links, and add tests for both MC rows.
- Prove invariant 5: reconcile ignores MOVED, and deleting it is a no-op for every
  engine.

### planner

Create `src/native/dependent_moves/` (`mod.rs`, a plan module, and tests), and move the
re-pointer helpers out of `task_merge/retirement.rs`, keeping their behavior.

Suggested API, adjust as needed:

```rust
pub(crate) struct MovePolicy { on_cycle: CyclePolicy, missing_id: MissingIdPolicy, record: bool }
pub(crate) fn plan_dependent_moves(staged: &mut BTreeMap<PathBuf, String>, request: &MoveRequest, ctx: &MoveContext<'_>) -> Result<DependentMovePlan, MoveError>
// MoveRequest { sources: ordered identities, targets: ordered identities }
// DependentMovePlan { per source: moved[], stayed[] (reason), target_verdict, moved_lines[], warnings[] }
```

The label policy (`Stay/Mint/true`) must:

- Evaluate target eligibility once per target. Event Task detection reuses the existing
  gcal or Event Task predicate.
- Check each (D, T) proposal against `merge_dependency_edges` plus every earlier
  accepted proposal, in authored order. A cycle means D stays (`cycle`), never a
  refusal.
- Classify project-internal edges with the same exclusion the BLOCKS membership and
  reconcile edges use (`project_internal`).
- Mint missing D ids with `mint_block_id` and this batch's reservations.
- Leave malformed and previous-daily dependents untouched with a warning.
- Remove moved D from S's BLOCKS line, dropping it when empty, and add D to T's BLOCKS
  line. Stamp T's `[id::]`.
- Absorb plain links (MG21).
- Write one MOVED line per target on S at the moved slot.

Merge calls the planner with `Refuse/Refuse/false`. Every existing `task_merge` test
must pass unchanged apart from import paths: MG5, MG7, MG9, MG21, and the rest. Add a
byte-identity test over a representative merge fixture.

Make the `rule` vectors pass, and prove invariant 4. Do not call `plan_task_merge` as a
shortcut, because merge copies notes and always cancels.

### capture

In `src/native/capture/relations_close.rs` `plan_relation_close_effects`, after
`plan_relation_writes` and the opposite-effect preflight, and **before**
`plan_relation_cancels` / `plan_relation_completes`:

- Collect cancel and complete closing edges whose `dependents_policy` is `Move`.
- Group them by source.
- Skip already-closed sources and `Unchanged` edges.
- Run the planner over the guarded staged snapshot, using `load_staged_snapshot` as
  `relations_merge.rs` does, so preimage checks cover every scanned note.
- Stage its writes.

The cancel and complete writers then plan against the staged batch, so recovery skips
moved dependents with no special casing. Keep T → dependents → S write order where the
batch writer orders writes.

Report:

- `dependents` on `RelationCancelJson` / `RelationCompleteJson`
  (`src/native/capture/output.rs`);
- the summary clause on the ⊘/✓ message;
- human rows, rendered once, with `would` in dry runs;
- `relation_dependent_not_moved` warnings;
- task blocks with role `moved_dependent`.

Add the capture-complete `dependents_estimate` and message suffix in
`src/native/capture_complete/cancel.rs` and its complete twin. Read S's BLOCKS line
only; never scan the vault.

Tests:

- capture `~`, `~~` (new target), multi-item chains, relabel into a moving label,
  relabel between moving labels on a closed S, and both effects refused as today;
- the vault cases A–E as end-to-end fixtures;
- invariants 1, 2, 3, and 6.

Update `docs/capture.md` examples if the contract phase left placeholders.

### relate

Add `bob task relate`, registered in the `bob task` group alphabetically, between
`reconcile` and `rename-drawer`. It joins the CL1/CP1 explicit-gesture list.

CLI (follow `cli_rules.md`: options sorted, every long option has a short alias,
excellent help):

```text
bob task relate [-d] [-f human|json] [-h] [-l LABEL] [-o] [-p PICKS] [-r SECONDS] -t TASK SOURCE...
  -d, --dry-run         Plan and print only; never lock, sync, or write
  -f, --format          human (default) or json
  -l, --label           Relation label; omit for a plain link
  -o, --offline         Skip both sync cycles; commit locally without pushing
  -p, --pull-in         all, none, or a comma list of offer numbers and keys
  -r, --retry-timeout   Lock wait and re-plan budget (default 60)
  -t, --to              The target task (note:block-id or [[note#^block-id]])
  SOURCE...             Source task locators in typed order
```

Semantics: each SOURCE gains (or is relabelled to) `LABEL → TARGET` on its LINKS line,
and every configured label effect fires exactly as capture `@SOURCE ~TARGET|"LABEL"`
would: cancel, complete, merge, moves, successor indications, mirrors, prune, recovery,
and offers.

**Hard constraint:** for any vault and edge set, relate's written bytes and relation
JSON rows equal capture's for the equivalent draft. Pin this with parity tests over
plain, cancel, complete, moving, and merge labels.

- Reuse capture's relation and close composition (`plan_item_relations` /
  `plan_relation_close_effects` and its staged batch). If those are too capture-coupled,
  extract a shared entry point that capture then also calls. Do not re-implement
  relation or close semantics.
- Shell: the `TaskCommandShell` pattern from `src/native/task_merge/command.rs`,
  covering the maintenance lock, pre-sync, the plan-retry loop, guarded staged writes,
  one commit (`bob task relate: “{S}” {label} “{T}”`, with `+N` for batches), post-sync,
  and the `--offline` / `not_a_worktree` modes.
- JSON: `schema_version: 1`, `dry_run`, `relation_updates[]`, `relation_cancels[]`,
  `relation_completes[]`, `merges[]`, `pull_in` (offers, numbered as capture numbers
  them), `warnings[]`, `commit`, `pre_sync`, `post_sync`, and
  `error {stage, code, message}`.
- Refusals: id-less source or target (`relate_missing_block_id`, because nav prompts for
  ids first), and every capture refusal code unchanged.
- Docs: `just docs-gen` (CLI reference and completion), MD9 in `docs/task-relations.md`,
  and `bob task --help` examples.
- The phase also adds a capability probe that plugins can use: either
  `bob task relate --help` exit 0, or the `bob __catalog --protocol 1` feature list if
  that is the established pattern (`led/298v-plugin-property-capability-routing.js` uses
  it).

### mac

In bob-mac-capture (open it with `/sase_repo`, read its `AGENTS.md`; Swift is gated by
macOS CI):

- Decode `moves_dependents` on `CaptureSpan` and `CaptureCompletionCandidate` with the
  tolerant `decodeIfPresent ?? false` pattern.
- Add a second capsule `moves dependents` in `relationRowContent`
  (`Sources/BobMacCapture/CapturePanelView.swift`) and a badge in
  `CompletionRowContent`.
  - Use an SF Symbol that reads as a hand-off, such as `arrow.turn.down.right`. Never
    use `link` (offers) or `arrow.triangle.merge`.
  - Add a VoiceOver part.
- Decode `dependents` on `CaptureRelationCancel` / `CaptureRelationComplete` with a new
  tolerant struct whose fields all decode with `try?`.
- In `CaptureRelationshipPresentation`, render bob's `dependents.message`, then each
  `moved[].message` and `stayed[].message` row in the cancel or complete tint. Stayed
  rows are muted, and `target_verdict` other than `accepts` is amber.
- Add the submit-hint suffix `· move {k} dependent(s)` when moved rows exist.
- The capture-complete verdict message already renders verbatim, so it needs no change.
- Regenerate fixtures with `Scripts/generate-relation-{cancel,complete}-fixtures.sh`
  against a bob built from this epic, and add moving-label fixtures.
- Update `docs/protocol.md` compatibility rows and `docs/capture-previews.md`.
- Gate: `just portable-check` locally, then `Scripts/macos-ci-check`, then watch the
  exact-SHA run to green with `/sase_monitor` after pushing.

### plugins-lines

In bob-plugins (open it with `/sase_repo`; the file names below come from a survey of
the current checkout):

- **Copy the vectors** byte-for-byte to
  `plugins/bob-navigation-hotkeys/scripts/fixtures/dependent_moves/vectors.json`, plus
  the cycler and ledger copies where used. Add a parity assertion against
  `../../../../../tests/fixtures/...` like the successor tests do.
- **Add MOVED to every recogniser:**
  - nav `081-blocks-line-grammar.js` (`isManagedDependencyLine` and friends);
  - the reqs twin `nav/694`, `cyc/194`, `bip/165`;
  - the layout and tidy twins `nav/696`/`697`, `cyc/196`/`197` (managed-links zone,
    after BLOCKS);
  - the drawer twin `nav/693a`, `cyc/193a`, `bip/164a`, `led/138a` (managed line, not a
    reserved title);
  - cycler `050-picker-and-links.js` and `051-relation-line-grammar.js`
    (`isTaskLinkExclusionLine`, which covers no strike, embed, tree close, or reformat);
  - block-id-prompt `060` and `061`;
  - ledger:
    - `145-relation-index-model.js` `mentionIsEdgeLine` (M2)
    - `050-plan-budget.js`
    - `148`/`285` task-link marks
    - `139-task-reqs.js`
  - nav callers in `070`, `086` (slot anchor), `160`, `180`, `212`, `256`, `259`, `500`,
    and `600`.

  Keep the twin-copy tests green.

- **`!` / Ctrl+Shift+Enter on MOVED** is refused with the contract notice.
- **Chip:** in `bob-ledger-tools`, add a MOVED model next to `blocksChipModel`
  (`141-blocks-model.js`) using `blocksBuildChip`, plus a widget in Live Preview
  (`152`/`272`), Reading view (`281`), and styles (`.bob-moved-row`, frozen family). The
  tooltip follows the contract. Write vector-style tests modelled on
  `test-ledger-tools-blocks-chips.cjs`.
- **Reopen notice:** the cycler appends the moved-dependents clause when the reopened
  task carries MOVED lines.
- Run the MC rows for MOVED in JS.

### plugins-nav

In bob-plugins:

1. **Config.** `nav/022-relations-close-labels.js` `parseList` and the cycler's
   `089e-successor-relation-policy.js` accept the long form and expose a `move` key set
   (`{keys, labels, move}`) with Rust's warning rules. Extend every test YAML parser:
   - `parseConfigYamlWithLists`
   - `parseYaml` (three copies)
   - `parseHarnessYaml`

   They must read block and flow mappings. Make the `config` vectors pass.

2. **Cue.**
   - Row meta in `426` `renderRelationLabelItem`.
   - Strip in `305` (`relationLabelCancelConsequenceStrip`,
     `relationLabelCompleteConsequenceText`, and the template
     `formatTaskMergeConsequenceStrip`), Return hint `relationCloseFooterEnterLabel`,
     and banner `relationCloseConfirmBanner`.
   - Count open dependents of S other than T synchronously. Prefer the Blocks-stage path
     (`buildVaultDependencyStage` plus `collectBlocksStageCurrent`). An additive ledger
     `api.dependents` v1 wrapping `blocksDependentsIndex` is acceptable.
3. **Delegation.** Add a new fragment `429b-relation-move-commit.js` (fragments must
   stay under 1000 lines; register it in `fragments.json` after `429a`) and a ledger
   `api.taskRelate` v1 (`led/174`-style, `bobSpawnJson`, `schema_version === 1`,
   `desktop_only`).
   - **When to delegate.** In `commitRelationLabel`, when a moving label would move at
     least one dependent other than T on desktop, delegate. Zero movers keep the current
     JS path byte-for-byte.
   - **Flow, mirroring `commitRelationMergeLabel`:**
     1. ID prompts for id-less S or T.
     2. Save editors.
     3. Preview (`relate --dry-run -f json`). If bob's moved count differs from the
        strip estimate, write nothing and re-render with bob's rows.
     4. The banner for two or more sources.
     5. The offer picker for completes (`pickSuccessorOffers` → `-p`).
     6. Capture preimages.
     7. Apply.
     8. A guarded Undo notice ("Undo relate").
     9. `settleReviewOrigin`, which advances the walk exactly once.
   - **Fixes and refusals.**
     - Fix the merge path's noted race where the post-image is read from a not yet
       reloaded editor buffer, by reading post-images from disk. Fix it in both paths.
     - Links-to with more than one target and a moving label refuses with the contract
       line.
     - Mobile refuses only when something would move.
   - **Capability.**
     - Missing ledger api: `Update Bob Ledger Tools to move dependents`.
     - bob without `task relate`: `Update bob to move dependents`.
     - In both cases the row is disabled and nothing closes. Never fall back to a plain
       close-and-free.
4. **Notices and copy** per the contract. Tests: a `test-navigation-relation-move.cjs`
   modelled on `test-navigation-relation-merge.cjs`, plus the copy vectors.

Update the plugin reference docs in bob-plugins' `docs/task-relations.md` (mounted into
the bob-cli docs site), bump the manifests, and run `bob plugins sync`.

### enable

**Preconditions:** every earlier phase is landed and released.

1. Confirm that the installed `bob` on athena supports the feature: with a scratch
   `BOB_CONFIG_FILE` containing one long-form moving label,
   `bob relations list -a -f json` reports `moves_dependents`, and
   `bob task relate --help` exits 0. Check the Mac host the same way if it is reachable
   (see the `tailnet` reference memory).
2. Confirm that the deployed Obsidian plugins are the plugins-nav versions.
3. If anything is missing, **do not flip**. Record the gap on this phase's bead and
   stop, because an old parser would make these labels link-only.

**Flip.**

- In chezmoi `home/dot_config/bob/config.yml`, open the repo with `/sase_repo`. Convert
  `superseded by`, `implemented by`, and `verified by` to
  `{label: …, dependents: move}`. Convert `duplicate of` too when decision
  `duplicate_of` is accepted.
- Rewrite the comment block to explain `dependents: move` in one or two lines, matching
  the CL2 sample.
- Commit, then run `chezmoi update -a --force` as that repo requires.

**Verify on a scratch copy of a small vault, never `~/bob`.** For each surface, one
`superseded by` close with a dependent moves it and writes MOVED:

- capture dry run and commit;
- `bob task relate`;
- `bob task reconcile --dry-run`, which must report zero changes;
- `bob relations list` (labels show `⛓ moves dependents`).

Report each result.

**Memory.** Implement only accepted memory decisions, each with `/sase_memory_write`:

- `memory_decision_record`: write `decisions:closing-labels-can-move-dependents`. Follow
  the web's record shape (applies to, claim, why with rejected alternatives, cost,
  reopens when). Cite the research, the October rejection
  (`research:202610/cancel_labels_for_task_relations/`), and this epic's commits.
- `memory_glossary_task_relation`: one or two sentences in `glossary:task-relation` on
  `dependents: move` and the MOVED line.

## Out of scope and follow-up candidates

- MOVED lines on merge tombstones.
- Offering T in S's Pomodoro slot after a moving close.
- `dependents: ask`.
- `successors_orphaned[]` warnings for cancelled S with `starts after` successors.
- Moving embedded subtasks' dependents on tree close.
- A JS twin of the planner (rejected: delegation keeps one engine).
- Migrating to a unified `relations.labels:` map.

Phase workers record such discoveries as `PROPOSED FOLLOW-UP:` notes on their own phase
bead.
