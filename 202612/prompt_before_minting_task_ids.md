---
tier: epic
title: Prompt, pre-filled, before a gesture names an existing task
goal: 'Ctrl+Shift+B and every other interactive Depends-On, Blocks, and relation gesture
  stop silently appending a ^block-id to an existing task: they show nav''s New block
  ID stage pre-filled with the ID that would have been minted, ↵ writes it in the
  same transaction, and Esc cancels the whole gesture with nothing written.

  '
phases:
- id: mint-confirm-seam
  title: Planner overrides, mint reports, and the commit callback
  depends_on: []
  size: medium
  description: 'mint-confirm-seam: planners accept dependent/source ID overrides and
    report the mints they would make; every interactive commit path takes an optional
    confirmMintedIds callback (cancel writes nothing, no callback stays byte-identical).'
- id: dependency-gestures-prompt
  title: Depends-On and Blocks gestures ask first
  depends_on:
  - mint-confirm-seam
  size: medium
  description: 'dependency-gestures-prompt: add the picker''s mint-confirm stage pre-filled
    with the SB mint, wire every Depends-On and Blocks gesture to it, prove it in
    real Obsidian, update the dependency contract docs, and deploy.'
- id: relation-gestures-prompt
  title: Links and Linked-from gestures ask first
  depends_on:
  - dependency-gestures-prompt
  size: small
  description: 'relation-gestures-prompt: wire the Links-to, Linked-from, label, merge/move,
    and plain-tie relation gestures to the same prompt, update the relation contract
    docs, deploy, and propose the remaining silent paths as follow-ups.'
decisions:
  batch_accept:
    ask: When one gesture needs several pre-filled IDs, should one key accept all
      remaining suggestions at once?
    choices:
      each: Every id-less task gets its own prompt, answered one at a time with ↵
      bulk: Shift+↵ accepts this and every remaining pre-filled ID in one press
    default: each
    why: matches today's one-at-a-time target ID batches and "I should always be prompted"
    answer: each
proposed_by: bbugyi200.athena.1l7
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-08 07:14:15
status: done
bead_id: bob-cli-vu
---

- **PROMPT:** [prompts/202612/prompt_before_minting_task_ids.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/prompt_before_minting_task_ids.md)
- **BEAD:** [bob-cli-vu](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-vu/README.md)

# Prompt, pre-filled, before a gesture names an existing task

Bob task `^fix-id-auto-ctrl-shift-b` (in `~/bob/bob.md`): "Fix ID that is auto-added
when I use the `<ctrl+shift+b>` in Obsidian! I should always be prompted for an ID in
this case (and others like it). The ID that was auto-added should be pre-filled the
block ID prompt that displayed instead."

## The defect (confirmed, not yet fixed)

On 2026-12-07 Bryan pressed Ctrl+Shift+B on
`- [?] #task Add support for a new tag that hides a note bullet from tracks. …` in
`sase_blog.md` and picked a prerequisite that already had an ID. The Depends-On line was
written, and the dependent also silently gained `^add-support-new`. That ID exists only
so the prerequisite's generated `🧱 **BLOCKS:**` line can link back to the dependent. No
commit in bob-cli or bob-plugins since then touches this path.

Root cause: in bob-plugins
`plugins/bob-navigation-hotkeys/src/083-blocks-dependency-plan.js`,
`planBlocksForDependencyEdit` computes `mintNeeded` (the dependent has no `^id`, an edge
is added, the dependent is open and writable, blocks lines are on, and at least one open
writable owner remains). It then calls `mintDependentBlockId` (`082-blocks-mint.js`, the
SB pipeline) and appends the result with no prompt. The relation writer does the same
for a LINKS source: `applyRelationEdit` in `594-plugin-relation-edit.js` (around the
`needsMirror && !sourceBlockId` branch) mints the source silently so the target's
`🪢 **LINKED FROM:**` mirror can link back.

This is written down as a contract today, so the docs change with the code:

- bob-cli `docs/task-dependencies.md` §14.4 ("A dependent with no `^block-id` gets one
  appended"), §14.7 (nav Depends on stage row), and vector BW4.
- bob-cli `docs/task-relations.md` §5 ("The source needs a `^block-id` only for the
  mirror. It is minted silently …") and vectors LG1, LG7, and LG14.

Every ID prompt nav shows today is for the _link target_: the `＋ id` rows, plus the
modes `vault-single`, `vault-counted`, `counted-source`, `blocks-source`,
`relation-target`, and `tie-change` of `showBlockIdStage` in `400-picker-local-task.js`.
Only the _mirror-side_ identity (the dependent or the relation source) is minted
silently. That asymmetry is the bug.

## Behavior after this epic

**Rule.** An interactive nav gesture never adds a `^block-id` to an existing task line
without asking. When a Depends-On, Blocks, or relation gesture would mint a dependent's
or source's ID for a mirror line, nav first shows its existing **New block ID** stage.
The input is pre-filled with the exact ID that would have been minted:
`mintDependentBlockId(rawLine, used ∪ this gesture's reservations)`. It is not the
`suggestPromptBlockId` policy used for targets. The text starts selected, so ↵ accepts
it and typing replaces it.

- **↵** accepts after the usual grammar and uniqueness check (`validateBlockIdCandidate`
  against that task's own note plus the gesture's reservations). The chosen ID is
  written in the same transaction or batch the mint used, so undo grouping is unchanged
  (BW1 and LG1 still hold: one Ctrl+Z undoes the dependent's line, its ID, and same-note
  mirrors).
- **Esc** (also q and Ctrl+[, as the stage already maps them) cancels the **whole
  gesture**. It writes nothing: no Depends-On or LINKS edit, no target preparation, no
  mirror, no stamp, no lane change, no Pomodoro consumption, no inbox routing. Writing
  the edge without the ID is not an option, because reconcile would then mint silently
  later.
- **Order.** Target `＋ id` prompts come first, as today, then the mirror-side prompts,
  all before the first write. A gesture that names several id-less dependents or sources
  (counted, marked, Blocks, or Linked-from batches) asks one task at a time with
  `ID k of n`. Reservations carry across the queue, so later suggestions skip IDs
  already chosen.
- **Subtitle** says why the ID is needed and where it goes, for example
  `Name this task for its 🧱 BLOCKS link · line 58` or
  `… for its 🪢 LINKED FROM link · sase_blog · line 58`.

> [!decision] batch_accept = bulk The mint-confirm stage also binds Shift+↵. It
> validates the current input, then accepts every remaining queued suggestion unchanged.
> Each queued suggestion is re-validated against the growing reservation set. If any
> fails, the queue stops on that prompt instead of writing. The footer shows
> `⇧↵ accept all`. Tests cover a 3-task queue accepted with one Shift+↵ and a mid-queue
> collision that stops.

**Writers that stay silent (unchanged on purpose).** None of these has an interactive
gesture to prompt from, or each one names a task at its birth:

- `bob task-status-hooks` reconcile and every other bob CLI path; bob capture "never
  prompts".
- The nav hand-edit mirrors and the mention courtesy write. These fire when the cursor
  leaves a line, and reconcile would mint the same ID anyway.
- Project conversion and promotion, and task split (birth IDs).
- task-status-cycler successor and keep-moving picks.
- Capture `&` and Bob Mac Capture.

Phase 3 records the last two as a proposed follow-up instead of growing this epic.

## Architecture

One seam, used by every interactive writer:

1. **Pure planners take overrides and report mints.**
   - `planBlocksForDependencyEdit` accepts `dependentBlockId`. When `mintNeeded` and an
     override is given, it appends the override instead of minting.
   - Every plan reports
     `mintedDependent: { path, line, rawLine, suggestedId, reason: "blocks" } | null`.
   - `planDependencyEdit` (`080-dependency-identity.js`) threads the arg and surfaces
     the report.
   - The Blocks-stage planner (`084-blocks-stage-plan.js`, which calls
     `planDependencyEdit` per dependent) threads a per-dependent override map and
     aggregates `mintedDependents[]`.
   - The relation writer gains `sourceBlockIds` overrides and a pure pre-pass that lists
     the sources it would mint (`reason: "relation"`).
2. **Commit paths take an optional async `confirmMintedIds(requests)` callback.** It
   resolves to `Map<key, id>` or `null`.
   - Paths: `applyDependencyEdit` (`580-…`), `applyBlocksEdit` (`592-…`),
     `applyRelationEdit` (`594-…`), and the picker paths that call `planDependencyEdit`
     directly (`420-picker-counted-dependency.js`, `430-picker-vault-batch.js`,
     `270-counted-batches.js`, `087-plain-link-ties.js`, and the tie composition in
     `596-plugin-tie-change.js` / `596a-…`).
   - After the final plan and before any write (including target preparations and
     cross-note follow-ups), a plan that reports mints calls the callback.
   - `null` returns `{ ok: false, reason: "block-id-cancelled" }` with zero writes.
   - A Map re-plans from fresh reads with the overrides. The existing stale guards
     apply. If the re-plan mints anything not confirmed, or drops a confirmed ID, it
     refuses with `changed — reopen` rather than writing. Then it commits exactly as
     today.
   - **No callback means byte-identical output to today.** That is how hand-edit
     mirrors, conversion, promotion, and any future non-interactive caller keep their
     silent mint.
3. **The picker answers the callback.**
   - `showBlockIdStage` gains `mode: "mint-confirm"` and an `options.suggestedId`
     pre-fill override.
   - A promise bridge (for example `promptMintedBlockIds(requests)`) walks the queue,
     resolves exactly once, and resolves `null` on Esc or modal close.
   - Every interactive picker commit passes
     `confirmMintedIds: (requests) => this.promptMintedBlockIds(requests)`. The picker
     must still be open when the callback fires. Where a path closes the picker before
     committing, move the close after the commit settles.

The in-picker stage was chosen over `block-id-prompt`'s `api.blockIdNaming` v1 (being
built by epic `bob-cli-vt` for the Copy card). That API writes the ID as its own edit
and needs an open editor on that line. The mint must instead land inside the dependent's
own transaction (BW1 and LG1) and works on cross-note dependents.

## Constraints for every phase

- Work in the linked `bob-plugins` repo (open it with `/sase_repo`; read its
  `AGENTS.md`). Docs-contract edits land in bob-cli `docs/`. Read the bob-cli `docs.md`
  reference memory before touching `docs/`.
- `bob-navigation-hotkeys` uses the committed source build: edit `src/` fragments,
  update `src/fragments.json`, and run `npm run build`; never hand-edit `main.js`.
  Several touched fragments are at or near the 1000-line limit (`580-…` 999, `420-…`
  993, `426-…` 990), so put new code in new fragments (e.g. `083a-…`,
  `402-picker-mint-confirm.js`) rather than growing them.
- Gate: `npm run build:check`, `npm test`, `npm run docs:check`; then `bob plugins sync`
  (follow AGENTS.md if it refuses; never `-F` on your own).
- Never edit bob-cli `Cargo.toml` versions or `CHANGELOG.md`. No CLI or JSON contract
  changes are planned.
- Epic `bob-cli-vt` (Copy card) is landing in the same plugins. Rebase before
  committing. Expect a possible text conflict only in the
  `docs/bob-navigation-hotkeys.md` description sentence.

## Phases

### Phase 1 — `mint-confirm-seam`: planner overrides, mint reports, and the commit callback

Size: medium. No dependencies.

1. Add `dependentBlockId` override and `mintedDependent` reporting to
   `planBlocksForDependencyEdit`, and thread both through `planDependencyEdit`. The
   override is used only when the planner would have minted. An override is never
   applied to a line that already has an ID.
2. Thread a per-dependent override map and aggregate `mintedDependents[]` through the
   Blocks-stage planner in `084-blocks-stage-plan.js`.
3. Split the relation writer's source mint into a pure "would mint" pre-pass plus a
   `sourceBlockIds` override, keeping LG1's single transaction.
4. Add the optional `confirmMintedIds` callback to every commit path listed under
   Architecture §2, with the cancel, re-plan, and mismatch semantics described there.
   Request objects carry `{ key, path, line, rawLine, suggestedId, reason, note }`,
   where `key` is `path\0line`.
5. Tests (new `scripts/test-navigation-mint-confirm.cjs`, added to `test:unit`):
   - With no callback, BW1/BW4/BW9 and LG1/LG7 fixtures stay byte-identical, and every
     existing suite stays green.
   - An override is written in place of the mint.
   - `null` writes nothing across same-note and cross-note dependents, including target
     preparations.
   - A re-plan that would mint a different set refuses.
   - Reservations prevent two queued dependents in one note from colliding.
   - Removals and lines that already carry IDs never call the callback.

### Phase 2 — `dependency-gestures-prompt`: Depends-On and Blocks gestures ask first

Size: medium. Depends on `mint-confirm-seam`.

1. Add the picker's `mint-confirm` stage mode to `showBlockIdStage` (or a new mixin
   fragment):
   - the `suggestedId` pre-fill override;
   - the promise bridge;
   - `ID k of n` for queues;
   - the subtitle naming the mirror (`🧱 BLOCKS` / `🪢 LINKED FROM`) plus note and line;
   - footer hints;
   - exactly-once resolution on ↵, Esc/q/Ctrl+[, and modal close;
   - reservations shared with any pending target prompts.
2. Pass `confirmMintedIds` from every Depends-On and Blocks gesture:
   - single ↵ (same-note and vault-wide);
   - Tab-marked batches;
   - counted `N<Ctrl+Shift+B>` / `N<Ctrl+Shift+P>`;
   - the one-shot Ctrl+Shift+B and Task Card `b` dispatch;
   - tie chords (⌃B / ⌃⇧B);
   - the Blocks stage (Task Card ⇧B, Ctrl+Shift+Alt+B, BLOCKS chip ＋, counted, marked).

   Esc shows no error notice. It just closes, like Esc at a target prompt.

3. Unit and runtime tests in the existing dependency-stage harness
   (`scripts/navigation-dependencies-stage-harness.cjs`):
   - Each gesture family shows the prompt pre-filled with the SB mint.
   - ↵ commits with one undo entry.
   - A typed ID is honored and validated.
   - Esc writes nothing.
   - Target `＋ id` prompts still come first.
4. Real-Obsidian acceptance (pattern: `scripts/obsidian-*-e2e.cjs`): in a scratch vault,
   press Ctrl+Shift+B on an id-less open task and pick an ID'd open prerequisite.
   - The New block ID stage appears with the SB mint pre-filled (reproduce the
     `add-support-new` case).
   - ↵ writes the Depends-On line, `^id`, and the prerequisite's BLOCKS entry.
   - One Ctrl+Z restores all of it.
   - A second run with Esc leaves the note byte-identical.

   Screenshot the prompt and inspect it.

5. Docs:
   - bob-cli `docs/task-dependencies.md`: §14.4 (gestures prompt with the mint
     pre-filled; reconcile, capture, and hand edits still mint), the §14.7 Depends on
     and Blocks stage rows, BW4 rewritten, and new BW vectors for prompt, accept,
     override, Esc, and queue. Also touch §6.4/§6.5, so the key table's Esc row and the
     Block ids section cover mirror-side prompts.
   - bob-plugins `docs/task-card.md` and the `bob-navigation-hotkeys` manifest/doc
     description sentence.
6. Gate, deploy (`bob plugins sync`), and confirm in the live vault that Ctrl+Shift+B
   prompts.

### Phase 3 — `relation-gestures-prompt`: Links and Linked-from gestures ask first

Size: small. Depends on `dependency-gestures-prompt`.

1. Pass `confirmMintedIds` from every relation gesture that can mint a source:
   - Links-to stage ↵, ⌃↵ relabel, and Tab-marked batches;
   - counted `N<Ctrl+Shift+L>`;
   - Linked-from stage (Ctrl+Shift+Alt+L), whose picked sources each need an ID;
   - the merge and move label commits (`429a-…`, `429b-…`);
   - plain-link tie chords (⌃L / ⌃⇧L).

   Hand-edit and mention courtesy writes (`594a-relation-hand-edit.js`) pass no callback
   and stay silent.

2. Tests:
   - Each family prompts with the source's SB mint.
   - Escape writes nothing, LINKS edit included.
   - LG1's single transaction holds on accept.
   - The kill switch (`relations.linked_from_lines: false`) still mints and prompts
     nothing (LG14).
3. Docs in bob-cli `docs/task-relations.md`:
   - §5 replaces "It is minted silently" with the gesture-prompt rule and lists the
     silent writers.
   - Update LG1 and LG7, and add LG vectors for prompt, accept, and Esc.
   - Update the plugin doc sentence.
4. Gate, deploy, and confirm in the live vault that Ctrl+Shift+L prompts.
5. Record a `PROPOSED FOLLOW-UP:` note on this phase bead for the remaining
   interactive-but-silent paths: task-status-cycler successor and keep-moving picks
   (§12, KM1), and capture `&` on an explicit existing dependent (CLI and Mac Capture).

## Governing decisions

- [[decisions:task-deps-are-depends-on-links]]: `docs/task-dependencies.md` owns the
  identity and minting rules this epic rewrites. The Depends-On line stays the source of
  truth, minting still never adds `[id::]`, and reconcile keeps its silent mint.
- [[decisions:task-block-anatomy]]: `🧱 BLOCKS` and `🪢 LINKED FROM` remain generated
  managed link lines. Only the identity they point at gains a prompt, and the
  dependent's or source's task line changes by exactly the appended `^id`, as today.
