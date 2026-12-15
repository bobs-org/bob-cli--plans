---
tier: tale
title: Make ref primary-match order a total order
goal:
  bob ref show and find never panic on reading families, and the two missed research
  reports get their ref notes.
size: medium
decisions:
  recapture:
    ask:
      Re-run the research capture for the two reports that missed their ref notes once
      the fix passes?
    choices:
      run:
        Create both missing ref notes and Highlights PDFs now with the fixed workspace
        build
      skip:
        Leave the vault alone; the summary lists the exact commands to run after
        installing
    default: run
    why:
      The hook would already have made both notes; re-running only fills the panic's gap
    answer: skip
proposed_by: bbugyi200.apollo.research.9c.linker.f0.f0
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-14 20:48:01
status: wip
---

# Make ref primary-match order a total order

## Problem

`bob ref show <stem> -f json` panics with
`user-provided comparison function does not correctly implement a total order` for some
queries against the live vault. Examples are `bob_sase_delegation_design` and
`bob_task_agent_delegation`. The SASE research-highlights file hook
(`bob_research_capture`) runs that `show` before every `bob ref create`. When `show`
panics, the adapter exits 1 and no ref note or Highlights PDF is created. Two research
reports have already missed capture:

- sase project, `202612/bob_sase_delegation_design/bob_sase_delegation_design.md`
- bob-cli project, `202612/bob_task_agent_delegation/bob_task_agent_delegation.md`

This plan resolves bead `bob-cli-y8`. Read it with
`sase bead read bob-cli-y8 -r "<why>"` for the full reproduction.

## Root cause

`compare_primary` in `src/native/ref_library/resolve.rs` is not transitive.
`title_candidates`, `sort_primary`, and `show::resolve_show` all sort with it.

- Two rows in the same reading family (same `family`, both with `reading`) sort by
  reading number, newest first.
- Every other pair sorts by `(superseded, reading_state_rank, path)`.

A family whose newer reading has a later-ranked state than an older one closes a cycle
through any third row. Live example (all three score 17 for the query):

- A = `ref/chat/pypi_release_reliability_design_and_work_split.md` (no family, queued,
  rank 2)
- B = `ref/notes/sase_blog_zettel_section_close_261209__v3.md` (reading 3, dropped,
  rank 3)
- C = `ref/notes/sase_blog_zettel_section_close_261209.md` (reading 1, finished, rank 0)

A<B by rank, B<C by family reading, C<A by rank. The common reread shape (v1 finished,
v2 queued or started) forms the same cycle with any third row that falls between them.
Rust's driftsort detects the violation only on some inputs (the merge path for more than
20 elements). That is why the panic depends on how many title candidates a query
collects. The comparator dates from `16f86b7d` (feat(ref): reading families in the
library read model). No other ref comparator mixes per-pair rules. `list::compare_rows`
and the `apply_supersession` sorts are plain lexicographic chains.

## Design

Replace the per-pair special case with one lexicographic sort key per row. A reading
family sorts as one contiguous block, placed where its newest reading would sort on its
own. Within the block, readings go newest first:

```text
(superseded_by.is_some(), family_rank, family, Reverse(reading), reading_state_rank, path)
```

- `family_rank` is a new derived field: the `reading_state_rank` of the family's newest
  reading. A family of one carries its own rank.
- `family` is the existing family key (the root member's path). For a family of one,
  `apply_families` already sets it to the row's own path.
- For a row outside any family, the key reduces to `(superseded, rank, path)`. That is
  exactly the old order, so "outside families nothing changes" still holds.
- Within one family, the order is still newest reading first, then rank, then path. An
  identity query's first match is still the newest reading, as `docs/ref.md` promises.
- The key is a pure function of the row, and `path` is unique, so the order is a strict
  total order by construction.

What changes is where older family members sort relative to unrelated rows. They now
trail their newest reading instead of being placed by their own state. Any order that
keeps the within-family rule must give that up, because the cycle above has no other
consistent resolution. The bead's example orders as A (queued), then B (v3, dropped),
then C (v1, finished).

Considered and rejected: placing a family at its most-advanced state (the best rank
among its readings). That moves the newest reading away from the slot its own state
earns. It also breaks the reading of `find` and `show` that the newest reading is the
reference's face. Computing anchors per sort call from the hit set would also work. It
was rejected because the order would then depend on which members matched, and
`compare_primary` would lose its plain `(left, right)` signature.

## Steps

### 1. Derive `family_rank`

- `src/native/ref_library/row.rs`: add `#[serde(skip_serializing)] pub family_rank: u8`
  next to `family` and `has_later`. Doc it as the reading-state rank of the family's
  newest reading (own rank for a family of one), kept out of JSON and read only by
  primary-match order. JSON output must not change.
- `src/native/ref_library/mod.rs` `build_row`: initialize it to
  `reading_state_rank(outcome.reading_state)`. Rows that never pass through
  `apply_families` then behave as families of one.
- `src/native/ref_library/lineage.rs` `apply_families`: for each component, take the
  newest member as the last entry of the existing `by_reading` order (reading number,
  then path). Set every member's `family_rank` to that member's
  `reading_state_rank(&reading_state)`. Read the rank before the mutation loop to
  satisfy the borrow checker. `reading_state` is final before `apply_families` runs in
  both `build_index` and `rows_for_notes`, and nothing reassigns it afterward.
- Update every other `RefRow { .. }` literal; the compiler lists them. Today they are in
  `ref_library/{blocked_by,coverage,output,show}.rs` and
  `highlights_ref/{reference_mutation,source_store}.rs`. Use each fixture's own state
  rank (or `0` where the state is irrelevant).

### 2. Rewrite `compare_primary`

- `src/native/ref_library/resolve.rs`: implement `compare_primary` as
  `primary_key(left).cmp(&primary_key(right))`. `primary_key` returns the tuple above,
  using `std::cmp::Reverse`. Keep the `pub(crate)` signature, so `sort_primary`,
  `title_candidates`, and `show.rs` stay unchanged.
- Rewrite the doc comment to state the new rule: non-superseded first; each reading
  family as one block at its newest reading's state, then its root path; readings newest
  first within the block; rows outside families by state then path.

### 3. Tests

- **Regression unit test** (`src/native/ref_library/resolve.rs` test module or
  `src/native/ref_library/tests.rs`): build the bead's three rows, giving B an
  `earlier:` `Reading` entry for C. Run `lineage::apply_families` over them. It needs no
  disk for `Reading` entries, so any `bob_dir` works. Assert `compare_primary(A,B)`,
  `(B,C)` and `(A,C)` are all `Less`, and that sorting any permutation yields
  `[A, B, C]`. Add the common reread shape too: v1 finished, v2 queued, and an unrelated
  row X (started). The old comparator cycles here (v1<X<v2<v1). Assert the order is
  `[X, v2, v1]`: the family block sits at v2's queued rank, behind X's started rank.
  That pins the newest-anchored block.
- **Property test** (proptest is already a dev-dependency; follow the `proptest!` style
  in `src/native/meetings/tests.rs`): generate 2–9 rows with unique paths, random
  `reading_state` across all five ranks, and random `superseded_by` presence. Link them
  into random families through `earlier:` `Reading` entries, then run `apply_families`.
  Assert, over every pair and triple, antisymmetry (`cmp(a,b) == cmp(b,a).reverse()`),
  `Equal` only for the same row, and transitivity. Also assert the two documented rules.
  Same-family rows with the same supersession order by higher reading first. Rows that
  are both families of one order by `(superseded, rank, path)`.
- **CLI test** (`tests/cli/ref_library/show.rs`, using `inline_vault` and
  `run_show_json`): build a vault with a v1-finished/v2-dropped family, a dozen or more
  unrelated queued and started notes, and more than 20 title-scoring notes that share a
  title token with the query. Assert that
  `bob ref show <missing_stem_sharing_tokens> -f json` returns the `unknown_reference`
  error envelope and does not panic. Then stash only the `src/` fix and check whether
  the test fails against the old comparator. If a modest fixture reproduces the panic,
  keep that shape. If not, keep the test as a smoke test and say so in the final
  summary. The unit and property tests are the real guard.
- Existing ordering tests must pass unchanged, notably
  `find_ranks_the_newest_reading_first_with_reason_aware_also`,
  `show_collapses_an_all_one_family_hit_set_to_the_newest`, and the primary-match-order
  assertions in `tests.rs` and `tests/cli/ref_library/find.rs`. If one fails, it encoded
  an interleaved family order. Update it only after confirming the new expectation
  follows the newest-anchored block rule, and name it in the final summary.

### 4. Docs

Read `docs.md` reference memory first (`sase memory read docs.md -r "<why>"`). In
`docs/ref.md`, rewrite the `bob ref find` paragraph that says "Within one reading family
the newest reading is primary, ahead of reading state…". It must state that a reading
family sorts as one block at its newest reading's state, with readings newest first, so
an identity query's first match is the newest reading. Keep the rest of the paragraph
(`find` lists every copy, plus the `also` lines). No clap help or generated docs change.
Run `just docs-check`.

### 5. Verify against the live vault (read-only)

Run `cargo build --locked --bin bob`, then run the workspace binary directly (do not
`just install`; the global `bob` stays as it is):

```bash
target/debug/bob ref show bob_sase_delegation_design -f json
target/debug/bob ref show bob_task_agent_delegation -f json
target/debug/bob ref find "bob sase delegation design" -f json
```

Both `show` calls must exit without a panic and print the `unknown_reference` error
envelope with title candidates. `find` must succeed.

### 6. Re-run the missed captures

> [!decision] recapture = run Only after `just check`, the new tests, and step 5 all
> pass. Use `/sase_repo` to open bob-cli's `research` sidecar and the `sase` project's
> research sidecar, and confirm each report path above exists. For each report, from
> that sidecar's root (the directory the hook uses as its cwd), run the adapter with the
> workspace build first on `PATH`:
>
> ```bash
> PATH="<this checkout>/target/debug:$PATH" SASE_FILE_HOOK_PROJECT=sase \
>   bob_research_capture <sase research root>/202612/bob_sase_delegation_design/bob_sase_delegation_design.md
> PATH="<this checkout>/target/debug:$PATH" SASE_FILE_HOOK_PROJECT=bob-cli \
>   bob_research_capture <bob-cli research root>/202612/bob_task_agent_delegation/bob_task_agent_delegation.md
> ```
>
> Each run should log `mode=first-capture` and exit 0. Then confirm both with
> `target/debug/bob ref show <stem> -f json`. Per
> `decisions:references-are-ingested-at-birth`, `bob ref create` files and commits each
> reference into the vault itself. Do not hand-edit or hand-commit vault files. If a
> sidecar cannot be opened or a run fails, stop and report the exact command and output
> instead of retrying with other flags.

> [!decision] recapture = skip Do not touch the vault. End the final summary with both
> commands above, using `~/.cargo/bin/bob` once a fixed build is installed in place of
> the `PATH` override.

## Constraints

- `decisions:bob-cli-releases-ride-a-daily-train` and
  `decisions:release-bumps-merge-back`: do not edit the `Cargo.toml` version or
  `CHANGELOG.md`, and do not release. The fix ships with the next daily train.
- This is a bug fix with no CLI or JSON contract break. Use the commit subject
  `fix(ref): make primary-match order a total order`, with no `!`. Only the order of
  older family members relative to unrelated rows changes.
- `decisions:references-are-ingested-at-birth` governs the step 6 captures: the creating
  host (apollo) files and commits each reference itself.
- Out of scope: the `bob_research_capture` adapter (chezmoi) and SASE file-hook failure
  notifications. The adapter already fails loudly on empty `show` output, which is the
  correct behavior.

## Acceptance

- `just check` passes (fmt, clippy, all tests), as does `just docs-check`.
- The new regression and property tests fail against the old `compare_primary` and pass
  with the new one.
- Step 5's live-vault `show` commands no longer panic.
- Under `recapture = run`, both research reports have ref notes, and
  `bob ref show <stem> -f json` resolves them.
