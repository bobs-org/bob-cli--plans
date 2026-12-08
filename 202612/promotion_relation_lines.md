---
tier: tale
title: Fix Ctrl+Shift+Alt+N project promotion relation lines
goal:
  Promotion keeps LINKS on ^prj, drops generated mirrors, never fills Notes with
  relation lines, and always removes the source task.
size: medium
decisions:
  vault_cleanup:
    ask:
      Should the implementer also repair the vault damage left by the 2026-12-08
      sase_blog promotion?
    choices:
      repair:
        Delete the leftover duplicate ^v1-draft task and repoint the last link to it
      leave: Change only code and docs; the duplicate open task stays in sase_blog.md
    default: repair
    why: The leftover duplicates the new ^prj and only one stale link points at it
    answer: repair
proposed_by: bbugyi200.apollo.i7
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-08 12:03:51
status: wip
---

# Plan: Fix Ctrl+Shift+Alt+N project promotion relation lines and the leftover source task

Bob task: `bob#^fix-ctrl-shift-alt-n` ("Fix bug with `<ctrl+shift+alt+n>` keymap's
project promotion!"). Its screenshot shows a freshly promoted project note whose
`## Notes` section holds `🧱 **BLOCKS:** [[#^intro-v1]] • …` and
`🪢 **LINKED FROM:** [[#^mv-v1-draft-to-prj]] (💬 mentions)` bullets. Those links were
same-note links in the source note and are broken in the project note.

## What happened (evidence in the vault's git history)

Inspect the evidence with `git -C ~/bob show <sha> -- <path>`:

- `e65fa5d68:sase_blog.md` is the source before promotion. The open task
  `… Finish full v1 draft of blog post! … ^v1-draft` had three direct children in this
  order:
  `🧱 **BLOCKS:** [[#^intro-v1]] • [[#^ref-agentic-software-engineering]] • [[sase_blog_launch#^prj]] • [[sase_pre_blog#^prj]]`,
  `⛓️ **DEPENDS ON:** [[done/sase_blog_done#^write-introduction]] • …`, and
  `🪢 **LINKED FROM:** [[#^mv-v1-draft-to-prj]] (💬 mentions)`.
- `70b411c51:sase_blog_v1_draft.md` is the seeded project note. The BLOCKS and LINKED
  FROM lines were copied verbatim into `## Notes` as column-zero bullets, and their
  same-note links were not rebased. The DEPENDS ON line was handled correctly and
  appears on `^prj` in `e7f75f3f4`.
- `651be4cb7` shows that every link to `^v1-draft` that Obsidian indexes was rewritten
  to `sase_blog_v1_draft#^prj` (in `done/sase_blog_done.md`, `2026/2026-W49.md`, and
  `sase_blog.md` itself). In the same minute, the source task's LINKED FROM line was
  removed and a LINKED FROM line appeared on `^prj`. The source task was never removed:
  current `~/bob/sase_blog.md` still holds `^v1-draft` with its DEPENDS ON line. It is
  now an open duplicate of the project's `^prj`.

## Root causes

1. **Relation lines fall into Notes.** Code:
   `plugins/bob-navigation-hotkeys/src/667-plugin-project-promotion.js`,
   `createProjectNoteFromTask`. Only the Depends-On line
   (`collectProjectSourceDependencyBlock`) is filtered out of `sourceChildLines` before
   `buildProjectSeedFromChildBullets` runs. That function is the
   `111-project-seed-reqs.js` override, `buildProjectSeedFromChildBulletsReqs`. The
   seeder has no managed-link branch, so 🧱 BLOCKS, 🧱 MOVED, 🪢 LINKS, 🪢 LINKED FROM,
   and legacy 🧩 Sub-projects direct children reach its "Loose notes" branch. They are
   copied byte for byte into `## Notes`.
   - This breaks two contract rows in bob-cli `docs/task-dependencies.md`. BW18 says
     "project conversion forward / reverse: a BLOCKS line is never copied as a user
     child". MC16 says "conversion keeps LINKS with its task and drops LINKED FROM".
   - It also breaks `decisions:task-block-anatomy`: managed link lines are their own
     role and are never notes.
   - Reversal already follows the contract. See `splitProjectLifecycleChildren` in
     `src/212-project-conversion.js`: it drops BLOCKS, LINKED FROM, and Sub-projects,
     and keeps LINKS with the task.
2. **The source removal raced a mention courtesy write.** This is the most likely
   interleaving; it cannot be reproduced outside Obsidian.
   - `applyBlockIdLinkRewrites` (`src/660-plugin-project-notes.js`) rewrites the source
     note with its own `vault.process`. The source note is open in the active editor.
   - The editor receives that disk change as an un-annotated CM6 update. That arms the
     hand-edit mirror (`scheduleDependencyHandEditMirrorFromUpdate`, 400 ms debounce,
     `src/600-plugin-dependency-mirror.js`).
   - The mirror's §19 mention courtesy pass (`mirrorMentionHandEdit`) then removes the
     old task's LINKED FROM line through the editor.
   - The final `removeTaskBlockFromContent(content, sourceBlock)`
     (`src/110-project-seed.js`) requires every snapshot line to match byte for byte. It
     refuses ("Created project, but the source task changed and was not removed"), or
     the editor's buffer saves over the removal.
   - Either way, the gesture writes the source note twice, and that opens the window.
     The fix removes the window instead of tuning timing.

   A link-rewrite failure is ruled out. The only reference left unrewritten is a link
   embedded inside a frontmatter text value (`2026/20261205.md`
   `intentions: "Read [[sase_blog#^v1-draft]]!"`). Obsidian's backlink cache does not
   report a link that is only part of a property value, so promotion never saw it and
   reported no failure.

## Governing decisions and contracts

- `decisions:task-block-anatomy`: a task block's direct children have closed roles.
  Managed link lines (Depends-On, LINKS, and the generated BLOCKS and LINKED FROM
  mirrors, frozen MOVED, legacy Sub-projects) are never notes. Promotion maps the block
  one level out.
- `decisions:task-deps-are-depends-on-links` and
  `decisions:projects-block-from-prj-line`: Depends-On stays the first child of `^prj`
  and remains the source of truth. Its handling does not change.
- `decisions:bob-cli-releases-ride-a-daily-train`: the bob-cli side of this work is
  docs-only. Never edit the `Cargo.toml` version or `CHANGELOG.md`.
- Contracts:
  - bob-cli `docs/task-dependencies.md`: rows BW18 and MC16.
  - bob-cli `docs/task-relations.md`: §4 (LINKS slot), §7 (reconcile is the authority
    for LINKED FROM), and §8 (immediate writers).
  - bob-cli `docs/projects.md`: the "Create project note from task" paragraph and
    "Promotion successors".

Promotion **drops** the generated mirrors and **carries** LINKS, exactly as reversal
does. That is what BW18 and MC16 already say. Once inbound links point at
`<project>#^prj`, reconcile (`reconcile_blocks_lines` / `reconcile_relation_lines`) and
the nav courtesy writers regenerate BLOCKS and LINKED FROM on `^prj`. Live relation
chips render from the relation index in the meantime.

## Implementation (bob-plugins, `plugins/bob-navigation-hotkeys`)

Open the linked repo with `sase repo open bob-plugins` and read its `AGENTS.md` first.

Fragment rules apply:

- Edit `src/` fragments, run `npm run build`, and never hand-edit `main.js`.
- Each hand-edited fragment must stay at or below 1000 lines. `src/110-project-seed.js`
  (946 lines) and `src/667-plugin-project-promotion.js` (936 lines) are near that cap.
  Put the new code in new fragments registered in `src/fragments.json`, for example
  `212a-project-promotion-relations.js` and `667c-project-promotion-source-write.js`,
  and keep 110 and 667 changes to call sites.

### 1. Classify the source task's managed link lines before seeding

Add a pure helper that is the forward twin of `splitProjectLifecycleChildren` (the name
is up to you). It walks the **direct** children of the source task line. Use the same
direct-child detection as `collectProjectSourceDependencyBlock`
(`findNearestParentListItem` over `sourceBlock.lines`). Classify each direct child with
the anatomy twin `taskBlockClassifyChild` (`src/696-task-block-layout-twin.js`, kind
`managed-link`, link ∈
`depends-on | blocks | moved | links | linked-from | sub-projects`):

- `depends-on`: unchanged. It stays with `collectProjectSourceDependencyBlock` and
  `planDependencyEdit`.
- `links` (authored) and `moved` (a frozen closing-label record, §23): **carried**, each
  with its whole subtree, in source order.
- `blocks` and `linked-from` (generated mirrors) and `sub-projects` (legacy):
  **dropped**, each with its whole subtree.

In `createProjectNoteFromTask`, remove every managed-link line and its subtree from
`sourceChildLines` before calling `buildProjectSeedFromChildBullets`. A managed link
line must never reach the seeder. Requirements, drawers, notes, Gmail wires, and logs
keep today's paths.

### 2. Carry LINKS and MOVED onto `^prj`, rebased

- Rebase each carried line for the new note with
  `rewriteProjectDependencyLineForDestination` (`src/212-project-conversion.js`, which
  wraps `rewriteTaskMoveBlockLinks` with role `moved`). Pass:
  - `sourcePath`;
  - `destinationPath` = the created project path;
  - `movedBlockIds` = block ids of the child rows that become project residents
    (`childBlockIds`);
  - `sourceBlockIds` = ids that stay in the source note.

  A same-note `[[#^x]]` to a task that stays behind becomes `[[<source basename>#^x]]`.
  A link to a promoted child stays same-note.

- Normalize indentation to the `^prj` child indent the same way managed logs are
  normalized (`normalizeProjectManagedLogLine`).
- Seed the carried lines as direct children of `^prj` in the managed-links zone:
  directly under `^prj` and before any managed logs. After `planDependencyEdit` inserts
  Depends-On as the first child, the order is:
  1. `⛓️ DEPENDS ON`
  2. carried LINKS / MOVED lines, in source order
  3. Schedule / Work / Rotten / Reopen logs

  Add a seed option (for example `managedLinkLines`) with a result flag, mirroring how
  `managedLogLines` / `managedLogsInserted` work in `buildProjectContentFromTask`. Put
  the insert helper in the new fragment.

- If carried lines were given but not inserted, call
  `failBeforeReference("The task's relation lines could not be added")` before anything
  links to the new note.
- No mint and no LINKED FROM follow-up are needed. The LINKS targets' LINKED FROM
  entries name the source task, and the existing backlink rewrite repoints them to
  `<project>#^prj`. Reconcile canonicalizes their order.
- The receipt (`Promoted “{S}” · {t} tasks · {n} notes`) must not count relation lines
  as notes.

### 3. Write the source note once, and tolerate generated-mirror drift

- Split the `blockIdBacklinkRewrites` that remain after the ledger pass into the
  source-note entry and the others.
  - Apply the other files first with `applyBlockIdLinkRewrites`. Their failure semantics
    stay the same: the "… could not be updated; source task was kept" notice, and the
    source task is kept.
  - Then make **one** `vault.process` on the source file that removes the source block
    and applies the source note's own link rewrites to what remains
    (`rewriteBlockIdLinkOriginal` + `replaceLinkOriginalsInContent`). An original that
    occurred only inside the removed block is not a failure.
  - When the other files' rewrites failed, apply the source-note rewrites without
    removing the task (today's outcome), then show the existing notice.
- Replace the byte-exact block match with an identity match. This applies both to the
  revalidation check before references ("Source task changed while choosing") and to the
  final removal:
  - Find the source task line by exact text: at `sourceBlock.startLine` first, otherwise
    the unique match.
  - Take its **current** subtree.
  - Compare that subtree with the snapshot after filtering generated mirror lines (🧱
    BLOCKS and 🪢 LINKED FROM direct children, with their subtrees) out of both sides.
  - Remove the current subtree, including whatever mirror lines it has now.
  - Any authored difference still refuses with today's notices. Authored means the task
    line, notes, reqs, drawers, LINKS, Depends-On, or logs.
- Keep `removeTaskBlockFromContent`'s byte-exact behavior for its other callers. Grep
  them first, then add a new function or an opt-in option rather than changing its
  default.
- Do not cancel or suppress the hand-edit mirror. Once the source note is written in a
  single pass, its later courtesy write only adds the `^prj` LINKED FROM entry, which is
  the desired early mirror.

### 4. Tests

Use the existing node tests (`node --test --require ./scripts/hermetic-bob-env.cjs …`)
in `scripts/test-navigation-hotkeys-project-from-task.cjs`,
`scripts/test-navigation-hotkeys-forward-promotion.cjs`, and
`scripts/test-navigation-hotkeys-project-reversal.cjs`. If you add a new file, register
it in `package.json` `test:unit`.

- **Incident regression.**
  - Set up an area note whose source task (`^v1-draft`) has these direct children, in
    the incident's order:
    - `🧱 **BLOCKS:** [[#^intro-v1]] • [[other#^prj]]`
    - `⛓️ **DEPENDS ON:** [[done/x#^a]]`
    - `🪢 **LINKED FROM:** [[#^mv]] (💬 mentions)`
    - `🪢 **LINKS:** inspired by [[#^keep]]`
    - one plain note bullet
  - The same note holds a dependent with `⛓️ **DEPENDS ON:** [[#^v1-draft]]`, a task
    that mentions `[[#^v1-draft]]`, and `^keep`.
  - Promote through `createProjectNoteFromTask` in the harness, then assert:
    - The project note has no BLOCKS or LINKED FROM line anywhere, and no relation line
      under `## Notes`.
    - The direct children of `^prj` are, in order, DEPENDS ON and then
      `🪢 **LINKS:** inspired by [[<source basename>#^keep]]`.
    - The plain note is in `## Notes`, and the receipt counts exactly 1 note.
    - The source block is gone.
    - The dependent's and the mention's links point at `<project>#^prj`.
- **Carry details.**
  - A LINKS target that is itself a promoted child stays `[[#^child]]`.
  - A MOVED line is carried after LINKS in source order.
  - A legacy Sub-projects row is dropped.
  - CRLF sources keep CRLF.
- **Race.**
  - Inject an edit to the source note after the other files' rewrites but before the
    source write. Wrap the harness vault's `process` / `read` for that window, or mutate
    the in-memory file. Simulate the courtesy write by deleting the source task's LINKED
    FROM line. Assert:
    - the source block is still removed;
    - after the seed, the gesture writes the source note exactly once.
  - Variant: change an authored line (the task text or a note). Assert that promotion
    refuses with "… the source task changed and was not removed" and that the source
    note keeps its content.
- **Round trip.** Promote a task with DEPENDS ON and LINKS, then reverse the project
  with `convertProjectNoteToTask`. The restored task has DEPENDS ON first, then LINKS,
  with links rebased back to same-note. It has no BLOCKS or LINKED FROM line.
- Keep the forward-promotion, reversal, promotion-verdicts, req-guard, and drawer suites
  green.

### 5. Docs

- bob-cli `docs/projects.md`. Read the `docs.md` reference memory first with
  `/sase_memory_read`.
  - In the "Create project note from task" paragraph, after the Depends-On sentence,
    state the following:
    - An authored LINKS line and any frozen MOVED record move with the task as `^prj`
      children, after Depends-On, with same-note links rebased.
    - Generated BLOCKS and LINKED FROM mirrors and a legacy Sub-projects row are
      dropped, never filed into `## Notes`.
    - Reconcile regenerates those mirrors on `^prj`.
  - Make the "Unmarked children … become `## Notes`" sentence say that managed link
    lines are not unmarked children.
  - Under "No stale buffers", add that the source note is written once (its inbound-link
    rewrites and the removal together), and that generated mirror lines changing during
    the gesture do not block removal.
- bob-cli `docs/task-relations.md` §8: in the Ctrl+Shift+M / `bob task move` row, add
  project promotion. The LINKS line moves onto `^prj` and reconcile repairs the mirrors.
  BW18 and MC16 in `docs/task-dependencies.md` already state the rule; leave them
  unchanged unless you find them inaccurate.
- bob-plugins `docs/bob-navigation-hotkeys.md`, the "Create project note from task"
  paragraph (around line 345): add one sentence. LINKS travels with `^prj`; BLOCKS and
  LINKED FROM are dropped and regenerated, never copied into Notes.

### 6. Build, verify, deploy

- bob-plugins:
  1. Run `npm ci` if `node_modules` is stale.
  2. Run `npm run build` and `npm run build:check`.
  3. Run the targeted `node --test` files above.
  4. Run `npm test` and `npm run docs:check`.
  5. Run `bob plugins sync` to deploy to the vault. If sync refuses, follow `AGENTS.md`:
     never pass `-F` on your own.
- bob-cli: run `just docs-check`.

### 7. Vault repair (`vault_cleanup`)

> [!decision] vault_cleanup = repair
>
> - In `~/bob/sase_blog.md`, delete the open task line
>   `- [ ] #task Finish full v1 draft of blog post! … [id:: sase_blog__v1-draft] … ^v1-draft`
>   and its single child `⛓️ **DEPENDS ON:** …` line. Check the bytes first. If the task
>   is gone or now has other children, stop and report instead of editing.
> - In `~/bob/2026/20261205.md` frontmatter `intentions`, change
>   `"Read [[sase_blog#^v1-draft]]!"` to `"Read [[sase_blog_v1_draft#^prj]]!"`. That is
>   the one-to-one `#^prj` form that promotion's history rewrites use.
> - Leave `.bob/ref-sources/**` and `_conflicts/**` copies alone.
> - The prerequisites' BLOCKS lines (`done/sase_blog_done.md`, `sase_blog_drafts.md`)
>   already name only `sase_blog_v1_draft#^prj`, so no mirror repair is needed.
> - Do not git-commit in `~/bob`. The vault-sync service commits vault edits. Do not
>   close `bob#^fix-ctrl-shift-alt-n`; Bryan closes his own tasks.

> [!decision] vault_cleanup = leave Skip this step entirely.

## Acceptance criteria

- Promoting a task with BLOCKS, LINKED FROM, LINKS, MOVED, and Depends-On children:
  - never writes a managed link line into `## Notes`;
  - puts Depends-On first and then the carried LINKS / MOVED lines under `^prj`, with
    links rebased;
  - drops BLOCKS, LINKED FROM, and Sub-projects;
  - removes the source task.
- A courtesy edit to the source's generated mirror lines during the gesture no longer
  leaves the source task behind. Authored changes still refuse.
- Promotion followed by reversal restores DEPENDS ON and LINKS.
- All bob-plugins suites, `npm run docs:check`, and bob-cli `just docs-check` pass.
- The build is deployed with `bob plugins sync`.
- Under `vault_cleanup = repair`, `sase_blog.md` no longer holds `^v1-draft`, and no
  indexed vault note links to `sase_blog#^v1-draft`.

## Out of scope

- Links embedded inside a frontmatter text value are not reported by Obsidian's backlink
  cache, so no writer can find them. Promotion therefore cannot rewrite them in general;
  step 7 repairs the one instance found here.
- Gmail wire bullets keep today's promotion path into `## Notes`, as documented.
- Reversal (`convertProjectNoteToTask`) behavior is unchanged apart from the round-trip
  test.
