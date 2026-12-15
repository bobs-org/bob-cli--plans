---
tier: tale
title: Make ref primary-match ordering a total order
goal:
  bob ref show, find, and every other primary-match sort stop panicking because
  compare_primary is a true total order. Reading families sort as one contiguous block,
  newest reading first. The research-highlights hook can create ref notes again.
size: medium
proposed_by: bbugyi200.athena.1mt
proposed_with: claude/opus
create_time: 2026-12-14 20:48:01
status: wip
---

# Plan: Make ref primary-match ordering a total order so `bob ref show` stops panicking

This plan implements task bead `bob-cli-y8`. Close it once the fix lands, after reading
the `sase_beads.md` reference memory for close and resolution semantics. Governing
decision: `decisions:bob-cli-releases-ride-a-daily-train` (ship as an ordinary
`fix(ref): ...` commit; never touch the `Cargo.toml` version or `CHANGELOG.md`). This is
not a CLI or JSON contract break. No fields change; only the relative order of rows from
different families moves. So no `!` marker.

## Problem

`bob ref show <query>` panics with
`user-provided comparison function does not correctly implement a total order` (std
`slice::sort` smallsort check) when a title-candidate search collects certain rows.
Backtrace:
`resolve::title_candidates <- resolve_query <- show::resolve_show <- show::run_show`.

The SASE research-highlights file hook (`bob_research_capture`) calls
`bob ref show <stem> -f json` before every `bob ref create`. When `show` panics, the
hook exits 1 with "empty JSON from bob ref show", and no ref note or Highlights PDF is
created. So far, three research reports have silently missed capture:
`bob_sase_delegation_design` (sase), `bob_task_agent_delegation` (bob-cli), and
`bob_sase_agent_loop` (dev, 2026-12-14). Any later report whose title tokens overlap a
mixed-state reading family will fail the same way.

## Root cause

`compare_primary` (`src/native/ref_library/resolve.rs`) is not transitive. It orders two
rows by reading number (newest first) only when both rows are in the same reading family
and both carry `reading`. Every other pair it orders by `(reading_state_rank, path)`.
Any family whose newer reading has a later-ranked state than an older one therefore
forms a cycle with an unrelated third row. A live-vault example (all three rows score 17
on the title query):

- A = an unrelated note, no family, `queued` (rank 2)
- B = family X `__v3`, reading 3, `dropped` (rank 3)
- C = family X root, reading 1, `finished` (rank 0)

A<B by rank, B<C by family reading, and C<A by rank, so A<B<C<A. The regression came
from 16f86b7d ("feat(ref): reading families in the library read model"). Every caller of
`compare_primary` is exposed: `sort_primary` (exact, URL, path, and name hits),
`title_candidates` (score first, then primary), and `show::resolve_show`'s
`exact.sort_by`.

## Design

Replace the pairwise special case with one per-row sort key. Every row then has a fixed
key, so lexicographic comparison is a total order by construction. A reading family
sorts as one contiguous block:

```
(superseded_by.is_some(), family_rank, family, Reverse(reading), reading_state_rank, path)
```

- `family_rank` is a new per-row value: the `reading_state_rank` of the family's newest
  reading (highest reading number). For a family of one it is the row's own rank.
- `family` is already the root member's path. For a family of one it equals the row's
  own path.

Effects:

- **Rows outside families:** the key reduces to the old `(superseded, rank, path)`, so
  their order is unchanged.
- **Rows inside one family:** the order is the old one: newest reading first, then rank,
  then path.
- **Rows from different families:** a family is placed by its newest reading's state,
  then its root path. The newest reading is the family's primary match (docs/ref.md:
  "Within one reading family the newest reading is primary"), so its state represents
  the family. Older readings now sit right after their newest sibling, not at their own
  rank. That cost is inherent: no total order can keep both the old in-family rule and
  per-row cross-family ranking.

Precompute `family_rank` in the index rather than per sort. That keeps `compare_primary`
a plain two-row comparator, usable from all three call sites and from
`title_candidates`' score-first composite, with no caller changes.

## Changes

1. **`src/native/ref_library/row.rs`:** add `family_rank: u8` next to `family`, with
   `#[serde(skip_serializing)]`. Its doc comment says it is the reading-state rank of
   the family's newest reading, read only by primary-match ordering.
2. **`src/native/ref_library/mod.rs` `build_row`:** initialize `family_rank` to
   `status::reading_state_rank(outcome.reading_state)`, the family-of-one value, so rows
   that never pass through `apply_families` still carry a coherent key.
3. **`src/native/ref_library/lineage.rs` `apply_families`:** for each component, take
   the newest member, which is `by_reading.last()` (the sort is ascending by reading
   number, then path). Compute `reading_state_rank(&rows[newest].reading_state)` once
   and assign it to every member's `family_rank` in the existing per-member loop.
   `reading_state` is set in `build_row`, before `apply_families` runs, in both
   `build_index` and `rows_for_notes`. Fix the stale "Newest-first" comment on
   `by_reading`: it is ascending.
4. **`src/native/ref_library/resolve.rs`:**
   - Add a private
     `primary_key(row) -> (bool, u8, &str, Reverse<Option<u32>>, u8, &str)`.
   - Reimplement `compare_primary` as `primary_key(left).cmp(&primary_key(right))`.
   - Rewrite its doc comment to state the block rule above.
   - Keep the function name and signature; `show.rs` and `mod.rs` re-export it.
5. **Hand-built `RefRow` literals:** add `family_rank` to each. Use the row's own state
   rank, or `4` (unknown) where `reading_state` is a placeholder. The literals are in
   `highlights_ref/source_store.rs` (~1563), `highlights_ref/reference_mutation.rs`
   (~560), `ref_library/coverage.rs` (~461), `ref_library/blocked_by.rs` (~579),
   `ref_library/output.rs` (~1083), and `ref_library/show.rs` (~1942). Let the compiler
   find any others.
6. **Unit tests** (`src/native/ref_library/tests.rs`, or a `#[cfg(test)]` module in
   `resolve.rs`):
   - **Regression:** build the A/B/C rows above (same family key and `family_rank` = 3
     for B and C). Assert `compare_primary` orders them A, B, C, and that all three
     pairwise results agree with that order.
   - **Property test** (proptest is already a dev-dependency; follow an existing
     `proptest!` user such as `src/native/albums/walk.rs`):
     - Generate 3–48 rows with:
     - arbitrary `superseded_by` presence;
     - a family key from a small pool, with `family_rank` drawn once per family key (the
       invariant `apply_families` guarantees);
     - an `Option<u32>` reading;
     - a state drawn from `finished/started/queued/dropped/unknown`;
     - unique paths.
     - Assert antisymmetry and transitivity over all triples.
     - Assert `sort_by(compare_primary)` does not panic.
     - Assert that rows sharing `(superseded, family)` are contiguous in the sorted
       output and appear in reading-number order, newest first.
   - **Builder:** add a `RefRow` test builder only if none exists. Reuse an existing
     sample-row helper where one fits.
7. **CLI regression** (`tests/cli/ref_library/show.rs`; reuse the `family_vault` pattern
   from `tests/cli/ref_library/find.rs`):
   - Build a vault with a two- or three-reading family whose newest reading is `dropped`
     (or `queued`) and whose root is `finished`.
   - Add unrelated `queued`/`started` notes whose titles share a token with the family,
     enough rows (≥ 21) that the title sort can detect the violation. At 20 or fewer
     elements, std's stable sort uses insertion sort, which never detects order
     violations.
   - Run `bob ref show <shared-token query that names no note> -f json`. Assert:
     - the normal miss error (`no reference note matches ...` with `hint:` candidates);
     - no `panicked` in stderr;
     - family members adjacent in the hints whenever several appear.
   - Before landing, confirm the fixture panics on the pre-fix comparator (temporarily
     revert `resolve.rs`). If no deterministic fixture reproduces the panic, keep the
     test as a no-panic guard and say so in its doc comment.
8. **Existing tests:**
   - Run the whole ref suite.
     `find_ranks_the_newest_reading_first_with_reason_aware_also` should still pass
     unchanged: the family block, ranked `queued` at root path `attention.md`, still
     sorts before `attention_copy.md`.
   - If any expectation changes, confirm the new order follows the block rule before
     updating it. Never weaken an assertion just to make it pass.
9. **Docs** (`docs/ref.md`):
   - Before editing, read the docs reference memory with
     `sase memory read docs.md -r "<why>"`.
   - Update the `bob ref find` paragraph that defines primary-match order ("Within one
     reading family the newest reading is primary, ahead of reading state ..."). It must
     say that a family sorts as one block, placed by its newest reading's state and its
     root path, newest reading first within the block.
   - Check the `bob ref show` resolution paragraph for wording that implies the old
     per-row cross-family rank, and fix it if found.

## Verification

- `just check` (fmt, clippy gate, and the full test suite) passes.
- `cargo test` for the new unit, property, and CLI tests passes. A full `just check` can
  exceed the default command timeout, so run it with a generous explicit timeout.
- **Manual smoke check:** in a scratch fixture vault (never the live vault), run the CLI
  test's query by hand with the workspace build:
  `cargo run -- ref show <query> -b <fixture> -f json`.

## Out of scope

- **Backfill of the missed captures.** Once every Bob host runs a `bob` with this fix
  (`scripts/dev/bob-host-currency --commit <sha>`), Bryan or a follow-up agent reruns
  `bob_research_capture <report.md>` for the three reports listed under Problem. That
  step mutates the live vault and depends on the release train, so it is not part of
  this change.
- **Surfacing file-hook failures.** Making file-hook failures visible beyond
  `~/.sase/file_hooks/runs/*.log` is SASE/chezmoi work and does not belong here.
