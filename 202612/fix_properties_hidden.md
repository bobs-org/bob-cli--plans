---
tier: tale
title: Keep Task Card tags from splitting freshness and creation marks
goal:
  Adding a tag preserves the compact freshness, keep count and creation date display in
  Live Preview.
size: medium
decisions:
  repair_example:
    ask:
      Should the implementation also correct the field order on the one open task shown
      in the screenshot?
    choices:
      repair:
        Move the existing tokens on that row only if the known misplaced sequence is
        still present
      leave: Prevent future bad insertions and keep all vault notes untouched
    default: repair
    why: The existing row can keep showing repair pills even after Bob tidies it.
    answer: repair
proposed_by: bbugyi200.apollo.jk
proposed_with: codex/gpt-6.3-astra
decided_by: reviewer
decided_via: tui
create_time: 2026-12-17 07:38:44
status: wip
---

# Keep Task Card tags from splitting freshness and creation marks

## What broke

`bob.md#^fix-properties-hidden` embeds `img/20261217_072807.png`. The two callouts point
to Dataview's KEEPS and CREATED_AT pills on the nearby WIP task
`bob.md#^ctrl-shift-p-to-space`. FRESH also shows as a raw pill. The tag itself should
remain visible. The task above shows the expected compact marks.

I removed `#agent_plan` in memory and added it back with the current
`taskLineTagsApply`. That reproduced the pictured line byte for byte. These synthetic
examples show the bad order followed by the intended order.

```text
- [/] #task Draft [fresh:: 2026-12-17] #agent_plan [keeps:: 1] [created_at:: 2026-12-16T12:26] [created::2026-12-16] [id:: example] ^draft
- [/] #task Draft [fresh:: 2026-12-17] [keeps:: 1] [created_at:: 2026-12-16T12:26] #agent_plan [created::2026-12-16] [id:: example] ^draft
```

Rust's `src/native/task_line_tags.rs::insertion_slot` and the navigation plugin's
`taskTagsInsertionSlot` skip only `fresh` and `created_at` when finding the first field
boundary. A trailing tag starts the Tasks suffix. Inserting before `keeps` strands it
and the minute inside that suffix. The same failure occurs with `refresh` or
`unblocked`. The line signature checks field bytes and order, so it misses a tag
inserted between unchanged fields.

`bob freshness list -f json` and Ledger Tools agree on `fresh_misplaced` and
`task_time_misplaced`. In Live Preview, `130-freshness-marks.js` declines the freshness
mark and `081-task-instants.js` rejects the minute. With the intended order the same
readers return a mark with one keep and a valid 12:26 minute. Keep those checks, the
dashed repair styling and the normal source reveal. No frontmatter, CSS, capture
grammar, review semantics or renderer changes.

## Implementation

One implementer can change both copies of this rule and verify them against the same
examples. Use `/sase_repo` to open `bob-plugins`, follow its `AGENTS.md`, and work in
the returned checkout. Use synthetic test text.

1. Add failing `apply` cases in `tests/fixtures/task_line_tags/vectors.json`. Mirror the
   file byte for byte into the plugin repo under
   `plugins/bob-navigation-hotkeys/scripts/fixtures/task_line_tags/`. Cover the WIP
   example, each omitted key independently, the combined group, a line without a minute,
   and the two minute fields together at the pure helper level. Include an existing
   trailing tag, multiple additions, a normal Tasks field and block ID, and verify exact
   spaces, CRLF and Unicode. Preserve the existing capture round trip and protected and
   foreign tags.
2. Fix the insertion boundary in Rust and
   `plugins/bob-navigation-hotkeys/src/018-task-line-tags-twin.js`. Use the complete set
   from `src/native/freshness/placement.rs` for fields that extend the trailing run
   without starting the Tasks suffix. Reuse `is_run_extending_key` with crate visibility
   in Rust where practical and mirror the set locally in the standalone JS writer.
   Preserve the tag editor's ASCII case handling and the strict readers' current
   grammar. The canonical order, with absent fields omitted, is
   `fresh → refresh → keeps → unblocked → closed_at → created_at`, then the trailing
   tags and Tasks fields. Insert after this intact group and any existing tag cluster,
   retaining earlier boundaries for unrelated fields, emoji markers and block IDs. Keep
   existing token removal, in-place group replacement, no-op, ownership and refusal
   rules. Do not rewrite or stamp metadata to add a tag. Keep non-task checkbox edits
   working.
3. Exercise the actual Tags stage in `317-task-card-tags-stage.js` through
   `scripts/test-navigation-task-card-tags-commit.cjs`. Toggle `agent_plan` on the valid
   tag-free example. Check the preview and committed bytes, one undo back to the
   original, and unchanged checkbox, IDs and dates. In the Rust tests check the result
   with `read_freshness` and `task_instants`. Feed the JS result to Ledger Tools'
   `freshnessMarkSource` and `dateMarkInstantSources` with a fixed day. Verify the
   separated companion decoration using the existing date-mark minutes harness. The bad
   input must still trigger both diagnostics. A later removal of the newly inserted tag
   must restore the original canonical example.
4. In the plugin's `docs/task-card.md` Tags section, briefly explain where added tags
   land and how that preserves compact marks. Follow the existing contracts in
   `docs/freshness.md` §§2a and 3, `docs/task-instants.md` (Placement) and
   `docs/date-marks.md` (Minutes) in bob-cli.

## Existing example

> [!decision] repair_example = repair Open `gh:bobs-org/bob` via `/sase_repo`, read its
> instructions, check status and confirm the current upstream version before touching
> the note. Locate the unique open `^ctrl-shift-p-to-space` task by block ID. Require
> the exact dates, count, tag and field sequence above, or the known partial tidy result
> `fresh created_at #agent_plan keeps created` with those same values. For the former,
> move just the tag after the minute. For the latter, move just the keep field
> immediately after freshness. Preserve every other byte, including the tag spelling,
> IDs, task text, status, children and log. Check the preimage again at write time. Skip
> and report any ambiguity, concurrent edit, different state or already corrected row.
> Verify a one-line diff and the absence of both warnings on that task with
> `bob freshness list -b "$VAULT" -f json` against the opened checkout.

> [!decision] repair_example = leave Verify the corrected example in memory or a
> disposable fixture only. Report that existing malformed rows may still show repair
> pills.

The dry run of `bob task tidy bob` moves the minute alone and still leaves
`fresh_misplaced`. Do not apply tidy, run a vault-wide migration, remove and resubmit
the agent request, or mark either task complete.

## Verification and delivery

- Run `cargo test --lib task_line_tags` and the freshness placement and task instant
  unit suites. Run `just check` in bob-cli.
- In bob-plugins run `npm ci` after checkout and `npm run build` after editing source
  fragments. Include the regenerated navigation `main.js`. Run `npm run validate`,
  `npm test` and `npm run docs:check` with `BOB_CLI_DIR` pointing at this bob-cli
  checkout. Confirm `scripts/test-task-line-tags-twin-copies.cjs` runs the byte parity
  test without skipping it. Run `just docs-check` for the mounted docs.
- In a synthetic Live Preview note with the caret away, on 2026-12-17 the corrected
  example must show one freshness mark with one keep dot, visible `#agent_plan`, and a
  single `+ yesterday` with 12:26 in its tooltip. No separate FRESH, KEEPS or CREATED_AT
  pill. Check caret reveal and refolding, and that a mismatched minute remains visible
  for repair. Use a pinned clock in the harness for date-relative assertions.
- Deploy the verified plugin from its source checkout with `bob plugins sync`. Follow
  the repository's protected-deploy recovery instructions on refusal. Report the test
  results, deployment status and outcome of the chosen repair.

## Governing decisions

- `decisions:task-card-tags-toggle-catalog` and `decisions:capture-percent-o-tags-tasks`
  preserve the shared ordered catalog, guarded edit, unrelated bytes and capture parity.
- `decisions:task-lines-carry-birth-and-close-minutes` keeps valid minute companions
  left of the whole Tasks suffix and dates unchanged.
- `decisions:task-decay-is-one-ladder` and
  `decisions:unblocked-tasks-resurface-as-ticklers` preserve the existing streak and
  recovery marker. Tag edits never count as reviews.
