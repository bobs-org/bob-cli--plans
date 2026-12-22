---
tier: epic
title: Make sync conflicts rare, impossible to miss, and one key to fix from the card
goal: "Sync keeps Bryan's tasks and edits through harmless overlaps. Servers queue
  dispatch and reading-task changes for the Mac. Anything sync still sets aside stays
  red in Obsidian and Mac Capture, with ]c and one key to restore a missing task.

  "
phases:
  - id: blocks
    title: Reconcile three versions of a Markdown note
    depends_on: []
    size: medium
    description:
      "blocks: Build the pure merge planner and synthetic fixtures in bob-cli,
      accounting for every authored change and returning explicit disagreements."
  - id: merge
    title: Merge notes by task block instead of dropping one side
    depends_on:
      - blocks
    size: medium
    description:
      "merge: Wire the planner into vault-sync, journal what was set aside in the merge
      commit, audit clean merges too and replay the 15 incidents."
  - id: record
    title: Record what sync set aside and list it with bob conflicts
    depends_on:
      - merge
    size: medium
    description:
      "record: Fold merge, clobber and loss records into read-only `bob conflicts`,
      status and repeat notifications, and publish the client contract and fixtures."
  - id: transaction
    title: Commit guarded file and journal changes together
    depends_on:
      - merge
    size: medium
    description:
      "transaction: Factor a lock-held, crash-recoverable write from vault_rewrite for
      answers and queue application, including binary files and ignored journals."
  - id: resolve
    title: Restore, dismiss and undo from one Bob command
    depends_on:
      - record
      - transaction
    size: medium
    description:
      "resolve: In bob-cli, add guarded `bob conflicts resolve` and `bob conflicts
      undo`, which put a change back where it belonged, keep the note as it is, or
      reverse the last answer."
  - id: card
    title: Build the Conflict Card, ]c and the red footer chip
    depends_on:
      - resolve
    size: medium
    description:
      "card: In bob-plugins, add a small bob-conflicts plugin with the footer alarm, the
      ]c and [c keys, the Conflict Card and an Obsidian URI, all drawn from Bob's
      report."
  - id: note
    title: Show set-aside changes where they belonged in the note
    depends_on:
      - card
    size: medium
    description:
      "note: In bob-conflicts, add the red banner on affected notes and read-only ghost
      rows at the exact place each change was lost, for any Markdown note."
  - id: capture
    title: Badge the menu bar and idle panel while a conflict is open
    depends_on:
      - card
    size: medium
    description:
      "capture: In bob-mac-capture, show a red menu-bar badge and an idle-panel band
      from Bob's conflict report, with one key that opens the Conflict Card in Obsidian."
  - id: queue
    title: Deliver queued note changes through vault-sync
    depends_on:
      - resolve
    size: medium
    description:
      "queue: Add the durable per-host queue, Mac enrollment, drain, held-item recovery
      and status to bob-cli. Test transport and retries without switching producers yet."
  - id: dispatch
    title: Queue dispatch writes without exposing a claimed request again
    depends_on:
      - queue
    size: medium
    description:
      "dispatch: Queue anchors, claims and refusal changes, project pending work into
      agent reads, and prove the dispatch contract through sleep, retry and
      supersession."
  - id: refs
    title: Queue reading tasks created on servers
    depends_on:
      - dispatch
    size: medium
    description:
      "refs: In bob-cli, route the reading task that `bob ref create` and server intake
      add to an area or project note through the note queue, keeping the reference
      itself filed at birth."
  - id: prove
    title: Drill a real conflict end to end and turn the queue on
    depends_on:
      - note
      - capture
      - refs
    size: medium
    description:
      "prove: Drill conflict recovery and delivery in three clones, stage the plugin and
      server config in a safe order, finish the docs and apply accepted memory
      decisions."
decisions:
  sync_note:
    ask:
      Correct the vault note's conflict bullet to describe block merges and bob
      conflicts?
    memory:
      - obsidian.md
    default: true
    corrects:
      supported conflicts keep the remote version in place and preserve local copies
      under
    answer: true
  queue_record:
    ask:
      Record that servers queue note changes, and mark the ingest-at-birth record partly
      superseded?
    memory:
      - decisions:servers-queue-note-writes
      - decisions:references-are-ingested-at-birth
    default: true
    corrects: Agents' creates commit to the vault, and parent-note merges rely on
    answer: true
  conflict_record:
    ask:
      Add decision records for block merges and for conflicts staying lit until
      answered?
    memory:
      - decisions:sync-merges-task-blocks
      - decisions:conflicts-stay-lit-until-answered
    default: false
    answer: true
  conflict_glossary:
    ask: Define Conflict, Conflict Card and Note Queue in the glossary?
    memory:
      - glossary:conflict
      - glossary:conflict-card
      - glossary:note-queue
    default: false
    answer: true
proposed_by: bbugyi200.athena.bob-cli-13q--review
proposed_with: codex/gpt-6.3-astra
parent_bead: bob-cli-13q
decided_by: reviewer
decided_via: tui
create_time: 2026-12-22 18:33:33
status: wip
---

- **PROMPT:**
  [prompts/202612/conflict_recovery.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/conflict_recovery.md)

# Make sync conflicts rare, impossible to miss, and one key to fix from the card

**bob-cli-13q** · Bryan lost tasks to sync conflicts. He asked for automatic flagging,
recovery in as few keypresses as possible in any note, an alarm he cannot overlook, and
far fewer of these conflicts in the first place.

## What actually happened

The replay covered all 15 both-modified conflicts in the sync log, each from its three
Git inputs.

| Finding                                                                 | Count                         |
| ----------------------------------------------------------------------- | ----------------------------- |
| Caused by `bob ref create` adding a reading task on a server            | 8 of 15                       |
| Caused by a sase-bob claim on athena or apollo                          | 4 of 15, all since Dec 21     |
| Where the _only_ disagreement was the generated `⚪ N open` counts line | 3 of 15                       |
| Task IDs dropped by today's policy                                      | 5, plus lost closes and edits |
| Prototype kept the expected task IDs without duplicates                 | **15 of 15**                  |

The prototype did not check every edit. One apparent deletion in a conflict hunk was a
move elsewhere in the same note. The other side claimed that ID-less task and gave it an
ID. A real deletion against that claim must still open a conflict.

So sase-bob is a newer, smaller cause than it looked. One refused hunk sets aside the
**whole** local note. The lost-task guard runs before the merge against cached
`origin/master` (falling back to HEAD), so it missed the new local IDs. `bob-cli-130`
records the same root cause.

The fix therefore has three layers, in order of value:

1. **Merge properly.** Most conflicts resolve with zero keypresses.
2. **One writer for the two main causes.** Servers queue those note changes and the Mac
   applies them, as Bryan suggested. Obsidian can still save during a sync.
3. **Show and restore.** Whatever is left is red everywhere until answered.

## What Bryan sees

**Normally, nothing.** No chip, no gap, no badge.

**When sync sets something aside:**

| Surface            | While open                                                                   |
| ------------------ | ---------------------------------------------------------------------------- |
| Obsidian footer    | solid red `⚠ 2 conflicts` chip, on every note                                |
| The affected note  | red banner at the top, and the lost lines as ghost rows where they belonged  |
| Menu bar           | red count badge on Bob's `b`                                                 |
| Idle capture panel | red band above the agenda naming the task and note                           |
| macOS notification | names the task, once at the start, then every 2 hours while anything is open |

**`]c` from any note** jumps to the place and opens the Conflict Card:

```text
⚠ Conflicts                                                    1 of 3
garden › Next & In Progress · set aside today 09:32 · remote copy kept

  LOST TASK
  + - [*] #task Order seed trays  ^order-seed-trays
  +     - Two sizes, 72 cells
    - [/] #task Water the beds                             ← goes above this
  Still linked from today's Pomodoros

  [ Restore task ⏎ ]   Leave it out x
  j/k move · a restore 2 missing · e compare · u undo · Esc close
```

| Goal                             | Keys                                         |
| -------------------------------- | -------------------------------------------- |
| Restore one lost task            | `]c` `⏎`                                     |
| Restore all safe additions shown | `]c` `a`                                     |
| Acknowledge without restoring    | `]c` `x`                                     |
| Change my mind                   | `u` in the card, or `]c` `u` after it closes |

After an answer the card moves to the next conflict. After the last one it closes with
the cursor on the restored line when there is one. A short receipt offers Undo.

## Rules

**A conflict is one change that sync set aside and that is still missing.** This
includes a proposed deletion and a queued write Bob could not safely apply. It stays
open until Bryan restores it, leaves it out, or the content turns up again by any other
route. It works for every Markdown note in the vault, because the merge and the report
work on any outline: tasks, bullets, paragraphs, code blocks and properties. A daily
note was in one of the 15. Canvas, Base and binary files appear as one whole-file
conflict.

**Deleting a task on purpose is not a conflict.** The guard has logged 31 removed tasks
with no links left, and many were deliberate. Lighting those would teach Bryan to ignore
the alarm. They go to a quiet **Recently removed** list in the same card (`r`),
restorable for 14 days, never red. A removed task that something still links to is red.

**Every choice has a sensible default.** Safe missing content defaults to Restore. For
competing edits, proposed deletions and file replacements, show what actually survived
and default to keeping it. A destructive choice needs an explicit selection and preview.
Never silently restore a live `#agent` trigger. Bob labels the consequence.

## Boundaries

- **bob decides, clients draw.** Bob computes conflicts, labels, defaults and writes.
  The plugin and Swift never parse a note or diff text
  (`decisions:mac-capture-is-a-thin-client`).
- **No walk family.** `]c` opens a card and is not part of `[[ s t w a n b ]]`, so the
  selector, `]]` repeats and `bob walks` stay as they are
  (`decisions:review-attention-follows-the-walk`,
  `decisions:idle-capture-mirrors-walk-attention`).
- **Esc parity.** `q` and `Ctrl+[` follow Esc in the card
  (`decisions:q-and-ctrl-bracket-mirror-esc`).
- **Task anatomy holds.** Merged and restored blocks keep the seven child zones and
  append-only logs (`decisions:task-block-anatomy`, `decisions:task-owned-sase-blocks`,
  `decisions:task-log-entries-are-stamped-at-write`).
- **Request ownership holds.** Queueing changes where a claim is written, never which
  machine may make it (`decisions:machine-owns-agent-request`).
- Releases ride the train: no version or changelog edits, and `!` on a contract break
  (`decisions:bob-cli-releases-ride-a-daily-train`).
- Use `/sase_repo` for linked repos. Agents never edit the vault. Run drills and plugin
  sync tests in scratch vaults. The real-vault replay is read-only and reports counts.
  Vault text is private, so commit only synthetic fixtures.
- Cross-host alerting for a halted server stays in `bob-cli-9x`, and reused daily-note
  IDs in `bob-cli-11f`.

## blocks · bob-cli

Build a pure three-way planner beside `src/native/vault_merge_union.rs`. Read the
Conflict policy in `docs/vault-git-sync.md`. Return the merged bytes and one recoverable
entry per disagreement, or refuse the whole note when ownership is unclear.

1. **Match across the entire note.** Keep exact source spans for frontmatter, headings,
   paragraphs, fences and list subtrees. Use `note_tasks` and `task_anatomy` for nested
   tasks and their children. Match a unique `^id` within its note. For a base task that
   gains an ID, require a unique correspondence from the base, using unchanged content,
   surroundings and known writer transformations. Title or occurrence alone cannot
   distinguish twins. Align other edits against base spans, including replaced text.
2. **Merge content and position separately.** Apply a one-sided change once, including
   deletion of an unchanged block. Coalesce identical edits. Preserve untouched bytes.

   | The two sides…                                     | Result                                                         |
   | -------------------------------------------------- | -------------------------------------------------------------- |
   | changed independent blocks                         | both                                                           |
   | moved a task within the note / edited it           | the edit and children in the new place                         |
   | inserted next to a changed line                    | the insertion and the edit                                     |
   | changed independent prose spans or distinct fields | both, only with unambiguous boundaries and compatible meanings |
   | added distinct children or log entries             | both in their zones, newest logs first under one header        |
   | inserted at the same place                         | both if outline-safe, including the following child            |
   | changed generated Tasks badges or group headings   | rebuild owned slots with `task_status_groups`                  |
   | made competing edits or moves                      | keep the preferred version and record the other                |
   | deleted a block / edited or moved it               | keep the changed block and record the proposed deletion        |

   Treat each link, field, fence and YAML value as a unit. Never splice a recipe, split
   a claim (tag, lane, link, ID and pickup), double a singleton child or mix a close
   with a competing lane change. Keep authored dependency links distinct from derived
   mirrors, which belong to reconcile (`decisions:task-deps-are-depends-on-links`,
   `decisions:task-lanes-are-sticky`). Use the existing insertion checks, with a stable
   tie-break when both orders work. Different additions claiming one ID conflict.

3. **Prove the result.** Account for every authored change from each side, including
   child edits and deletions, either in the result or in the set-aside entries. Check
   task identity and parentage, no new duplicate block IDs, balanced fences, valid
   frontmatter without duplicate keys and no conflict markers. Refuse ambiguous matches
   or half-applied gestures. Property-test identical inputs, task ID conservation except
   for verified deletions, and swapping sides while keeping the same preference. Cover
   twins, competing moves, nested and fenced examples, and both the move and the genuine
   deletion against a claim that mints an ID.

## merge · bob-cli

1. In `resolve_conflicts` and `try_union_merge`, plan both-modified Markdown from index
   stages 1/2/3. Add `notes.servers` as a list of `hostname_slug` labels. When set,
   prefer local on the Mac and remote on a listed server, including insertion ties.
   Unset keeps today's remote fallback and local-first insertion order. Label sides
   local/remote unless provenance is known. Git's remote can itself be a server. On
   refusal keep one complete version and quarantine the other. Keep whole-file handling
   for both-added and non-Markdown conflicts. File delete/modify keeps the existing file
   and records a proposed deletion in either direction.
2. **Journal before committing.** Use `pref_journal` mechanics for
   `_conflicts/journal/<host>.jsonl`. Each `opened` event has a stable incident and
   change ID, cause, path, exact base and side blob references (including absence),
   anchors, chosen result and the alternative. Preserve a complete copy of the side set
   aside, both if needed. Force-add copies, journal and readable `sync_conflicts.md` log
   with the resolution. A fully merged note needs no copy. Merge concurrent log appends
   without opening conflicts about conflicts. Never quarantine away journal or queue
   events. Refuse unreadable or divergent records visibly.
3. **Audit the staged result of every true merge**, including Git-clean merges. Use
   `--no-commit` on divergence and retain both parent SHAs and the base. Compare task
   blocks on changed paths against both parents. Check moves and archives across paths
   before declaring loss. Flag an edit stranded by a cross-note move even if the ID
   survived. A fallback copy must expose its missing tasks individually. A new task
   missing from the result is red even without links. Separate intentional one-sided
   removals from set-asides. Deduplicate against the journal and loss guard. Guard
   against an intervening save before writing or staging. Test interruption, retry,
   dry-run and a rejected push without losing evidence or doubling an item. Leave
   fast-forwards and ahead-only histories free of merge commits.
4. **Verify.** Rebuild from Git history read-only. Use synthetic two-clone fixtures for
   each distinct shape, including the daily outline, counts alone, counts with a real
   edit, a capture beside a pickup, and closes or cancellations moving past another
   pickup. Assert complete expected notes and set-asides. Replay the 15 incidents and
   merges where Git merged shared Markdown cleanly. Report counts and explain
   differences. Update the Conflict policy and Lost content sections. Give the land
   agent fixture names for `bob-cli-130`.

## record · bob-cli

Read `cli_rules.md` and `docs.md` first.

1. **Other sources.** Record the clobber guard's actual quarantined worktree bytes and
   kept HEAD blob. Keep `vault_task_loss`'s 30-second settling, move, archive and link
   checks. Confirmed linked losses are red. Only ordinary unlinked removals of open
   tasks go to Recently removed, with the original block from the base commit. A merge
   loss outranks either report. Start with new incidents, leaving historical copies for
   the landing review.
2. **One answer per change.** Fold `opened`, `answered` and `reopened` by ID and
   referenced prior event. Deduplicate retries. Never let concurrent different answers
   silently overwrite one another. For a manual fix, verify the actual missing change in
   context, including a deletion or a moved task. An ID's presence alone cannot settle a
   lost edit. Hide confirmed fixes immediately and persist that answer at the next sync
   so later edits do not relight them. Missing evidence stays visible with a reason and
   a Keep action.
3. **Never miss the first event.** Force-stage new journal paths even for answers
   created outside a merge. Test with an ignore-by-default vault, a second clone,
   malformed records and a crash before commit.
4. **`bob conflicts`** (bare means `list`; read-only; `-f json`, schema 1). Membership
   covers changes set aside by sync and confirmed task losses. `-r/--removed` includes
   the Recently removed rows.

   ```json
   {
     "ok": true,
     "schema_version": 1,
     "counts": { "open": 1, "tasks": 1, "edits": 0, "files": 0, "removed": 3 },
     "sync": { "state": "ok" },
     "revision": "…",
     "undo": null,
     "items": [
       {
         "id": "c-4f1a90b2",
         "kind": "task",
         "path": "garden.md",
         "title": "Order seed trays",
         "where": "Next & In Progress",
         "line": 41,
         "at": "2026-12-22T09:32:09-05:00",
         "from": "local",
         "kept": "remote",
         "note_revision": "…",
         "copy": "_conflicts/garden.copy.md",
         "bulk_safe": true,
         "rows": [
           { "mark": "+", "text": "- [*] #task Order seed trays ^order-seed-trays" }
         ],
         "linked_from": ["2026/20261222.md"],
         "choices": [
           { "key": "restore", "label": "Restore task" },
           { "key": "keep", "label": "Leave it out" }
         ],
         "default": "restore"
       }
     ],
     "removed": []
   }
   ```

   Include both sides, changed spans, context, copy or inspection target, nullable
   1-based location and available actions. Include a revision covering the displayed
   choices, membership and all target versions. Separate `sync.state: halted` for a
   local `halted_merge_head` from transient network errors. Show the reason and runbook
   even at zero conflicts. Only a successful recovery clears the halt.

5. **Cost.** With nothing open, read local status and the journal without scanning the
   vault. Defer removed-block detail until requested. Record timing on the real vault.
6. **Notify** with the task and the key, for example
   `Sync set aside "Order seed trays" in garden. Press ]c in Obsidian.` Repeat every 2
   hours while anything is open. Include items pulled from another host and quiet cycles
   that take the no-work shortcut. Persist the reminder clock locally, coalesce today's
   separate notices and respect `BOB_VAULT_SYNC_NOTIFY=0` and dry-run.
7. Add `docs/conflicts.md` as the contract, with shared JSON fixtures for the clients.
   Cover zero, halted, removed, deletion, whole file, held queue change and undo. Show
   open conflicts in `bob vault-sync status`.

## transaction · bob-cli

Factor the guarded write and scoped commit out of `vault_rewrite` for callers already
holding `bob_sync.lock`. Its `run` takes that lock and syncs again, `FileRewrite` holds
strings, and its post-write journal rollback covers only `.bob/relations`. Include exact
byte images for files and journal changes in the durable intent, with scoped force-add
for ignored journal files. Validate vault-relative paths, reject escapes and symlink
traversal, and recheck preimages immediately before each write. Roll back only unchanged
outputs. Test binary, create, delete, stale, crash at each boundary and
commit-despite-error, preserving existing callers' behavior.

## resolve · bob-cli

1. `bob conflicts resolve -i ID [-c CHOICE]` answers one item, repeating `-i` for more.
   `-A` restores only the listed `bulk_safe` additions. Show how many will remain.
   Exclude replacements, deletions, live request tags, queue holds, uncertain identities
   and Recently removed. `-d` previews. Require the displayed `-R REVISION` for batches,
   destructive choices and client writes. Refuse writes during an unfinished merge.
   Recheck under lock. A changed list or newly occupied destination refuses the whole
   selection with `stale_note`.
2. Restore to the original parent and lane, after the nearest surviving neighbor above,
   else before the one below, else at the top of that lane. Use capture placement only
   for an ordinary top-level task in a valid home. Refresh owned counts. For prose,
   nested blocks or properties use their own anchors. If a block has moved, an ID is
   occupied or placement is ambiguous, show the match or compare manually. Never guess
   which links to redirect. Route missing Google Event Tasks to the documented day-reset
   preview (`decisions:gcal-force-resets-the-day`).
3. Reapply an edit against the kept version with the merge planner, preserving later
   edits. Offer an explicit delete for a rejected deletion, and an exact byte restore
   for a file. Never replace a changed file or reintroduce a clobber by default. Refuse
   unsafe application with a reason, Compare and Keep still available.
4. Commit the change, answer and recoverable undo data together under the vault lock via
   `transaction`. Preserve unrelated dirty and staged work. Let normal sync publish the
   commit. `bob conflicts undo` targets the last local answer by receipt, a whole batch
   included. Reverse only untouched changes and reopen their items, including a Keep
   with no note write. Refuse a superseded receipt or overlapping edit with a reason.
5. Agents may list but cannot answer or undo. Use `agent_refused` as `bob agents accept`
   does. Test every kind, a batch across notes, stale previews, byte-exact undo after
   restart and a later unrelated edit. Verify sync neither flags the same loss again nor
   immediately quarantines a reviewed restore.

## card · bob-plugins

Create `plugins/bob-conflicts` from source fragments, following `bob-sase`. Keep it
separate so the alarm still works when a larger plugin fails to load. Desktop only.

1. **Source.** Run `bob conflicts -f json` on load, on focus, when `_conflicts/journal/`
   changes and after an affected note is saved. Refresh both clients once a minute even
   at zero to catch a halt, recovery or missed event. One request at a time, newest
   wins. Retain the last report with a stale warning on failure and retry. An
   unsupported command on an older Bob logs one hint.
2. **Footer chip.** Solid red with an icon and words, hidden when healthy and clear. It
   reads `⚠ 1 conflict`, `⚠ 2 conflicts`, or `⚠ Sync stopped` with any open count. Click
   opens the card. During a halt show the runbook and Refresh, disable writes and never
   offer to dismiss the halt.
3. **Keys.** `]c` and `[c` in Vim normal mode, registered by the plugin as `]a` is, plus
   palette commands. Respect existing mappings. Open the first or last item, revealing
   its location when available. With nothing open show `No conflicts` and keep `r` and
   `u` reachable when available. Offer Recent removals and Undo in the palette.
4. **Card.** The layout above. Lost tasks come first, then edits, then files, newest
   first. Same-word edits show both versions with the changed words marked. Set all note
   text with `textContent`. Mark added and removed lines with `+` and `−` as well as
   color. Respect reduced motion, forced colors and both themes.
   - `⏎` applies the highlighted choice, `Tab` changes it, `x` keeps the current
     version, `a` restores the displayed safe set, `r` opens Recently removed and `u`
     undoes. `e` compares the live note and copy, or shows Bob's read-only evidence for
     items without two files. Never execute or render active content.
   - Save affected dirty buffers before answering. Pass the displayed revision. On
     `stale_note`, refresh and keep the card open with a one-line reason.
   - Ignore key repeat and block a second press through the post-write refresh.
5. **URI.** `obsidian://bob-conflicts` with an optional `id` opens the card. It never
   takes an action or file path. A stale ID refreshes the list.
6. Unit-test decoding, ordering, keys, stale and failure paths. Add a preview script for
   light, dark, narrow and long-text renders. Document the plugin, then build, validate
   and sync without force. Include `bob-conflicts` in the scratch vault's `plugins.sync`
   allowlist. An ordinary sync skips unlisted plugins.

## note · bob-plugins

1. **Banner.** A CodeMirror top panel in Live Preview and Source, and a matching element
   in Reading view: `⚠ Sync set aside 1 task and 1 edit here · 09:32   Review ]c`.
2. **Ghost rows.** Show each set-aside block at its `line` as a read-only block widget:
   a dashed red rail, faded text and a small `set aside 09:32` tag. The document bytes,
   cursor motion, folding and copy never see it. Click opens the card on that item. Fold
   long blocks to three lines.
3. Map positions through edits, and hide a ghost rather than guess when its anchor is
   gone or the note revision differs at first paint. The banner stays.
4. Cover split panes, pop-out windows, embeds, very long notes and property cards.
   Measure editor cost with nothing open and with ten items open, using the repo's
   performance test.

## capture · bob-mac-capture

1. Add a `ConflictStatusStore` with its own lane for `bob conflicts -f json`, decoded
   leniently. Refresh on launch, wake, show, journal and affected-note changes via
   `VaultTargetWatcher`, plus the same fallback and failure rules as the card. Include a
   halt even at zero, with a distinct `!` and runbook access. It never triggers a
   `bob walks` scan while hidden (`decisions:hidden-walk-marks-refresh-on-show`) and
   adds no keystroke work (`decisions:capture-keystrokes-have-latency-budgets`).
2. **Menu bar.** A red count badge at the lower right of the glyph, clear of the amber
   snooze badge, so both can show. Add a **Review conflicts…** menu item.
3. **Idle band.** One red row above the agenda:
   `⚠ Lost in sync: Order seed trays · garden` with the review key, or
   `⚠ 3 changes set aside by sync`. The agenda folds one row to make room, and the
   editor's eye line does not move (`decisions:idle-capture-shows-day-ribbon`).
4. The key and the click open `obsidian://bob-conflicts`. Choose a chord that is free in
   `docs/keyboard.md` and list it there. Add VoiceOver text and a visible CLI fallback
   for anyone who has not enabled the plugin.
5. Update `fake-bob`, fixtures and docs. Compare capture timings before and after.
   Follow the repo's `AGENTS.md` for the portable check, scratch Mac compile,
   `macos-ci-check` and `--landed`.

## queue · bob-cli

`decisions:references-are-ingested-at-birth` rejected an outbox as unneeded “unless real
cross-host collisions appear”. They have.

1. **One applier.** `notes.servers` names producers. Enroll only the Mac, using a stable
   local installation ID per vault because its host label drifts (`bob-cli-ew`). Publish
   that ID and supported operation versions through sync. Never infer authority to drain
   from absence on the list. Refuse competing enrollments visibly. Require publication
   and a successful round trip before the first drain.
2. **Durable delivery.** A server appends versioned operations to
   `.bob/note-queue/<host>.jsonl`. Give each a stable retry ID, source, sequence,
   prerequisite IDs, target, preconditions and typed payload. The Mac records outcomes
   by ID in its own stream. Preserve producer order and dependencies, independent of
   clock skew. Validate paths and payloads before use. The read-only precheck must
   notice missing enrollment and ignored new journals. Force-add only under lock.
3. **Apply inside vault-sync.** The Mac LaunchAgent specifies 60 seconds, versus five
   minutes for `bob tick`. Sync already holds the lock and has the incoming changes.
   Drain after `reconcile_origin_master` on **every** push attempt, including
   fast-forward, equal tips and retry. Runnable work bypasses the no-work shortcut. Use
   `transaction` to commit each effect and outcome together before pushing. After a
   rejected push verify the effect survived reconciliation or open a conflict. Never
   reacquire a held maintenance or scan lock, recurse into sync, or mutate on dry-run.
4. **No silent stalls.** Retry transient failures. Hold an unsafe change and its
   dependents as one actionable conflict without blocking unrelated work. Offer guarded
   retry after repair or explicit dismissal, recording the outcome with the answer. An
   unsupported version stays pending with upgrade instructions. Show enrollment,
   capabilities, pending count, oldest age, holds and last error in `vault-sync status`.
   Surface stale delivery as a distinct warning with the next step, including when the
   Mac downgrades or stops draining. Never time out an operation into a direct write.
5. Before first compatible enrollment use the current direct path. Once queued, keep
   projecting pending work through sleep, configuration changes and rollback. Never fall
   back to direct writes over pending work on the same target. Disable new enqueues
   first, drain and sync outcomes to all hosts before downgrading any reader. Test three
   clones with ignored paths, mixed versions, a sleeping Mac, interrupted writes,
   duplicate delivery, failed push, missing config and rollback.

## dispatch · bob-cli

1. Queue `agents anchor`, dispatch `bind` (including `--supersedes`) and `refuse` (add,
   replace and clear). Anchor is a separate write before claim. Preserve
   `docs/agents.md`'s owner check under lock at enqueue. Persist the minted ID, request,
   bead, generation, agent link, pickup stamp and exact intended task changes. Keep
   agent-note creation, `dispatch_host`, prior-note `next` and enqueue recoverable as
   one operation before returning success. Keep the commands' no-commit contract.
   Recover interrupted writes before another dispatch read or sync can publish half.
2. **One pending view.** Project operations in memory on every host that sees them. Use
   it for request discovery (including cached facts), locator reads, guarded
   attachment/image reads, anchor, bind, manual adoption and refuse. Return the
   projected locators, digests and revisions with additive `queued: true`. Preserve
   physical note-line selection for `--note --line`. Never flush a projected note
   wholesale. Check the actual bridge command sequence against fixtures before enabling.
3. **Apply exactly once.** Revalidate the original owner, task and generation. Use
   `path#^id` and the request guards (`intent_digest`, revision and twin occurrence for
   ID-less tasks). Never match on title alone. Reuse the task planner with the original
   stamp and ID, without claiming as the Mac or rewriting later agent progress. Apply
   consumption of `#agent`, the lane, link and Work Log together. An exact retry must
   not add a second pickup or agent note. A verified move needs the agent note's
   residence repaired too. Hold deleted, closed, ambiguous, changed-intent or rerouted
   targets for review without consuming a different request.
4. A pending or held claim must suppress rediscovery of the same request even after a
   failed projection. Refuse conflicting claims. Dismissing a failed claim must record
   the consumed generation even if its tag remains on disk. Preserve genuinely new
   intent. Test requests → anchor → guarded read → claim → update with the Mac asleep,
   process restarts, twins, machine-only edits, adoption, supersession and retries
   before and after apply. Assert one claim, one link and one pickup per generation.

Mac-local agents still write directly. Other server writers such as `bob capture` still
rely on `merge`.

## refs · bob-cli

1. Route server intake's `ReadingTaskAction::Insert` through the queue for
   `bob ref create`, the ref-jobs worker, `bob gkeep pull` and intake drains. Split
   planning from writing in `highlights_ref/reading_execute.rs` and
   `ref_tasks/insert.rs`. Carry the complete reading block, warning and meeting
   children, birth time, reference identity, reading number and preferred ID. Keep
   `BookBirth`'s project `^prj` path intact
   (`decisions:books-are-read-chapter-by-chapter`).
2. Keep `bob_sync.lock` then `scan.lock`. Include the queue entry with the PDF and
   reference note in `intake.rs`'s scoped commit. In `guard.rs` remove the destination
   from the write set only if nothing else writes it. Never filter out an ignored queue
   path. Recover an interrupted intake before publishing a partial birth. A failed
   filing must never produce an orphan task. Keep local `xlib/` retry semantics.
3. Reserve the ID against the destination, paired archive and pending inserts. The embed
   names that reservation until apply. Expose pending state to duplicate checks,
   `bob ref` reports, doctor and scans on all hosts. Do not create a second task, heal
   away the embed or pass a virtual line to a physical writer. Give actions that need a
   live line a clear pending result.
4. At apply, adopt an existing matching reading once, else recheck the destination and
   allocate against fresh bytes. If an ID or residence changes, write the task, embed
   and `parent:` together (`decisions:reference-parent-is-projected-eagerly`). Hold a
   missing or ambiguous destination for review. Dismissal must explain and settle the
   reference's missing-task state so the scan cannot silently recreate it.
5. Test create, reopen, duplicate create, book project, two servers reserving the same
   ID, interrupted filing, a scan before apply and a parent moved or renamed before
   apply.

## prove · bob-cli and chezmoi

1. **Drill** in three scratch clones. Race a capture with a claim and two count changes.
   Neither needs an answer. Exercise a same-word edit, delete against edit, a linked
   lost task, a queued claim and reading task through sleep, wake and a rejected push.
   Compare the actual CLI output with both clients' fixtures. Verify restore, dismiss,
   undo after the card closes, a manual fix, and halt and recovery at zero open items.
2. **Turn on in order.** After the plugin lands add `bob-conflicts` to `plugins.sync` in
   chezmoi's `home/dot_config/bob/config.yml`. Verify deployment after the allowlist
   takes effect. Confirm the Mac, athena and apollo run compatible builds before setting
   `servers: [athena, apollo]` under `notes`. Verify Mac enrollment and capabilities
   reach both servers via `bob vault-sync status`. If a host is asleep or still on an
   older release, leave delivery disabled and report what remains. Removing the key
   stops new enqueues. The enrolled Mac still drains pending work.
3. Rewrite the guide `resolve-vault-conflict-copy.md` around `]c`, keeping its URL and
   the halted-merge steps. Update the sync concept page, `docs/agents.md`, ref contracts
   and the runbook, including the LaunchAgent interval and rollback. Run `just docs-gen`
   and `just docs-check`.
4. Apply only the accepted memory decisions through `/sase_memory_write`.

> [!decision] sync_note Rewrite the **Conflicts** bullet in `obsidian.md`: notes merge
> by task block, real disagreements open in `bob conflicts`, and servers queue dispatch
> and reading-task changes.

> [!decision] queue_record Add `decisions:servers-queue-note-writes` with the replay
> counts and the rejected alternatives: direct server writes, applying from `bob tick`,
> and pinning the Mac by name. Mark the ingest-at-birth record superseded in part, for
> the reading task only.

> [!decision] conflict_record Add the block-merge record and the stay-lit record,
> covering why deliberate deletions stay quiet and why agents cannot answer.

> [!decision] conflict_glossary Define the three terms in the glossary's existing style.

## Done when

- All 15 past conflicts replay with every authored change accounted for and no answer
  needed except where both sides truly disagree.
- In the drill, `]c` `⏎` restores a lost task to its lane and clears every red mark on
  both apps. `]c` `u` brings the note back byte for byte and reopens the item.
- With healthy sync and nothing open, no surface shows a mark or gap. Editor and
  keystroke timings are unchanged.
- With `notes.servers` set, a claim and a reading task from a server reach the note
  through a commit made on the Mac.
- Older clients ignore additive data. A missing plugin leaves CLI recovery available. An
  older Bob without the command causes no recurring errors in either client.

## Landing

Tell Bryan to enable **Bob Conflicts** once in Obsidian's community plugins after
deployment. Report the verified rollout state. Recheck the two historical candidates
read-only for moves, renames and prior recovery. Identify any remaining copies for Bryan
privately and restore nothing for him.

Close `bob-cli-130` with the evidence from `merge`. Before closing the child epic,
record the sponsoring bead's return:

```bash
sase bead return bob-cli-13q -o done \
  -s 'Sync merges notes by task block, servers queue note changes, and conflicts stay red until answered with ]c' \
  -v 'Enable Bob Conflicts, press ]c when the red chip appears, and restore with Enter; bob conflicts lists the same items' \
  -e <landed commit SHA>
```

Then run `sase bead close bob-cli-13q --note "<what was verified>"`. File genuinely
separate follow-up through `/sase_new_task` and name `bob-cli-13q` in it.
