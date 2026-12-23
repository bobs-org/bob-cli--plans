---
tier: tale
size: medium
title: Check the whole block address before offering a draft task link
goal:
  Enable a same-capture (( pick only when the inserted link is in live prose and names
  exactly one block. Suggest a repair only when it is unambiguous. Finish landing
  bob-cli-134.1 and its sponsoring Bob task.
proposed_by: bbugyi200.athena.bob-cli-134.1.land
proposed_with: codex/gpt-6.3-astra
bead: bob-cli-134.1
status: done
---

- **PARENT:**
  [202612/draft_task_links.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/draft_task_links.md)
- **BEAD:**
  [bob-cli-134.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-134/bob-cli-134.1.md)
- **AGENTS:**
  - [bbugyi200.athena.bob-cli-134.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-134.1.land.md)
- **COMMITS:**
  - [8a504ca](https://github.com/bobs-org/bob-cli/commit/8a504cafa8f7f2d5c1a230a9251b6c839afa9345)
    — fix(capture): offer a draft task link only when it opens that one task

# Finish the draft task link checks and land bob-cli-134.1

The three phases are closed. The land review at bob-cli master `1870c8747` found two
violations of the approved proof in `plan:202612/draft_task_links.md`. Fix these in Rust
in one pass. The Mac client already respects disabled rows and displays the warning
verbatim.

## Reproduce in scratch vaults

Give `home.md` and `work.md` an area header and a Tasks section. Use isolated config,
state and cache directories. Never use the live vault. The examples below use `|` for
the caret. Remove it and pass its UTF-8 byte offset to
`bob capture-complete -D -O -c OFFSET -f json`. Use blank lines between items.

- Put `> Existing ^buy` in home.md. In `Buy @home^buy` followed by `See ((|`, Bob
  enables `[[home#^buy]]`. With `Buy @home` it supplies the edit that creates the
  collision. Applying that pick and capturing leaves two anchors. Repeat with
  `- Existing ^BUY` and with the draft-only `((^` query. The preview already accepts
  both existing blocks for `[[home#^buy]]`.
- On either fixture, dry-run `See [[work#^buy]]` followed by `Buy @home^buy`. The
  warning suggests the ambiguous home link. Keep the missing-ID message and omit that
  suggestion.
- On a clean fixture try `Buy @home` followed by `See ((| and [[home#^BUY]]`. Bob names
  the task `buy`, silently changing the meaning of the other link. Also try
  `Buy @home^buy` with a second task in home carrying a child `- Note ^BUY`. For a move,
  put `- [ ] #task Pack ^pack` with an indented `- Child ^BUY` in home, then capture the
  three items `@home+pack > @work`, `Buy @work^buy` and `See ((|`. The enabled pick
  leaves both IDs in work.
- Try `See <!-- example ((| here -->`, `See %%example ((| here%%` and
  `See $example ((| here$`, each followed by `Buy @home`. The enabled pick actually
  edits the other item to name a task for a link inside a comment or math. Capture saves
  it, yet the warning scanner correctly ignores it.

## Implementation

1. Share the block-link interpretation used by `src/native/capture/unresolved_links.rs`
   with the draft link proof. Compare block IDs with ASCII case folded while preserving
   their original spelling in links and messages. Count occurrences, including quote and
   list blocks outside fences. An uncertain inventory cannot establish uniqueness. Keep
   discovery's existing task and relationship semantics. In
   `capture_dependency_tasks.rs`, `parse_dependency_task_file` already has
   `scan.markdown`. Cache any extra link facts there, versioning the namespace
   schema/input if the stored shape changes. Keep the existing `used_block_ids` contract
   for the other pickers. Avoid a new vault walk, per-row note scans or a full capture
   per pick.
2. In `capture_complete/draft_candidates/links.rs` use those facts for `free_in_vault`,
   `unclaimed`, `carries` and `avoided`. Cover addresses after moves, other draft tasks,
   authored anchors and IDs already named by links. Apply folding to the link branch of
   `Picker::suggested_id` before its exact-set lookup. Keep task identity and move
   selection distinct from link address comparisons. A named collision stays visible
   with a reason and no action. An unnamed one uses a free suggestion if available. The
   same ID in different notes remains legal.
3. In `SettledVault::moved_task_link` require a single matching block in the final bytes
   as well as the existing created-task and note checks.
   `note_tasks::scan().by_block_id` alone misses quotes and case variants. Cache each
   target's facts for the batch. Keep warnings nonblocking, deduplicated and silent on
   uncertain targets. Preserve the no-link fast path and zero extra walks on exact
   paths.
4. In `Picker::prove`, keep the shifted-range check and require that the exact insertion
   is live prose. `capture_links::is_block_link_at` handles syntax and code but misses
   comments and math. Reuse the protection logic from `live_block_links` with byte
   ranges, including multiline comments, escapes and SASE masking. A matching link
   elsewhere proves nothing about this occurrence. Disable unsafe draft rows with a
   reason and no edits. Leave vault-only and relationship completion behavior unchanged.

## Verification and constraints

- Extend `tests/cli/capture/draft_links.rs` and the unresolved link tests. Check cold
  and warm results, both named and unnamed rows, real saved targets for enabled picks,
  and dry-run/real warning parity. Include a fenced lookalike, a valid unique quote
  link, two notes sharing an ID, a live occurrence next to a protected one, and a unique
  repair as controls. Keep the one-discovery and walk-count tests. This work concerns
  picker proof and warning advice. General writer validation is tracked separately as
  `bob-cli-13x`. Leave unrelated picker changes to their owners.
- Run `just check`. Do not run `just check-full`. Compare p95 and payload bytes before
  and after for `(( -D -O` and plain, resolved and broken-link previews on the same
  tracked scratch vault with private caches. Preserve the Mac lane budgets (100 ms open,
  16 ms filter, 150 ms preview) and investigate any regression above 20% before closing.
  See `decisions:capture-keystrokes-have-latency-budgets`. The landed Mac reference run
  on 668 open tasks measured at most 95, 10 and 22.4 ms respectively, without window
  drawing. No Swift changes are needed.
- Follow `decisions:same-capture-dependencies`,
  `decisions:mac-capture-is-a-thin-client`,
  `decisions:task-pickers-toggle-closed-with-cmd-x`,
  `decisions:notebook-routes-write-notes` and
  `decisions:capture-sigils-say-where-what-how`. Keep plain links, Bob-owned edits, the
  Open scope, task eligibility and the existing grammar and schema. No memory edits
  (`decision_record = no`). No version or changelog changes per
  `decisions:bob-cli-releases-ride-a-daily-train`.

## Finish this landing in the same turn

1. Read `bob-cli-134.1` and `bob-cli-134` with `sase bead read` and a reason. Recheck
   drift since `1870c8747`. The lander reviewed all phases, commits and intervening
   changes. Rust commits `453140b9c` and `083ec0079` and Mac
   `300d4f8118b64ce68422130245204848909f13ce` implement the feature. GitHub Actions run
   51267252707 passed both jobs on that exact Mac SHA. Recheck the recorded example
   after the fix with PLAN configured, `relations.linked_from_mentions: true`, an open
   Pomodoro and area notes named sase_bob, mac_inbox and work. Use this draft with the
   caret after the opener.

   ```text
   #plan Plan ((

   Migrate ~/bob/agents/ to ~/bob/beads/! @sase_bob:bob-beads-dir

   Add new "bead card" property card
   ```

   Accept item 2, type another space and `((` at the returned cursor, then apply both
   item 3 edits in descending byte order. Capture and verify that both links resolve and
   both targets show the mention. On a fresh fixture change `@sase_bob:` to `@work:` in
   the edited draft. Expect one warning suggesting `[[work#^bob-beads-dir]]` and none
   after that fix.

2. Run `sase bead epic-symbols bob-cli-134.1`. Resolve every entry by wiring,
   privatizing, giving a justified non-test pragma or deleting. Re-key only if a
   still-open later bead needs the exemption. Record the sponsoring return before
   closing the epic if no return is present.

   ```sh
   sase bead return bob-cli-134 -o done -s 'The (( picker lists new tasks in this capture first, names unnamed targets in one undoable edit and warns about broken links.' -v 'In Mac Capture type two tasks separated by a blank line. Type (( in one, pick the other under In this capture, and press Command-Z once to undo both edits.' -e 453140b9c7aa4a6c9079a00c4f127ee425061445 -e 083ec0079dcb01c8d721cc7339a82701f1d67128 -e https://github.com/bobs-org/bob-mac-capture/actions/runs/51267252707
   ```

3. Close with `sase bead close bob-cli-134.1 --note "<verification>"`. Replace the
   placeholder with your test, integration and replay results, the exact Mac CI evidence
   and all ten triage outcomes from the lander's note. Phase 1 notes 1–3 went to
   `bob-cli-13x`, `bob-cli-13y` and `bob-cli-13z`. Phase 2 note 1 went to `bob-cli-13t`.
   Phase 3 notes 2, 3 and 8 went to `bob-cli-13u`, `bob-cli-13v` and `bob-cli-13w`.
   Phase 3 note 4 corroborated `bob-cli-qk`. Decline new tasks for notes 6 and 9 because
   Mac `ce274e64` fixed rate limits and CLI `01b2dac20` brought the configuration
   reference under budget. If rejected, resolve the named problem and retry normally.
   Never force a successful nested landing. Run `just symvision` if available (no recipe
   at review time). Use `/sase_repo` to open plans, then set only the frontmatter status
   of `202612/draft_task_links.md` to `done`.
4. Run `sase bead read bob-cli-134.1 -r "Need the parent link"` and verify the recorded
   return and delegated close of `bob-cli-134`. If still open, verify the original task
   is satisfied, supply the return above if missing, then run
   `sase bead close bob-cli-134 --note "Verified both draft picks, one Undo, mention mirrors and warning repair on the landed picker."`
   Finish through `/sase_final`. Do all closeout before the host commits this fix. No
   new SHA, push or CI result for this turn is needed to close.
