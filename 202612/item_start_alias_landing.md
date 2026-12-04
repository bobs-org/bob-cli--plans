---
tier: tale
size: medium
title: Finish the item-start alias acceptance evidence and close bob-cli-uf
goal:
  Correct the remaining compatibility prose, verify persisted tip resets and p95
  latency, and close bob-cli-uf with its plan marked done.
proposed_by: bbugyi200.athena.bob-cli-uf.land
proposed_with: codex/gpt-6-astra
bead: bob-cli-uf
status: done
---

- **PARENT:**
  [202612/item_start_alias_restore.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/item_start_alias_restore.md)
- **BEAD:**
  [bob-cli-uf](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-uf/README.md)
- **AGENTS:**
  - [bbugyi200.athena.bob-cli-uf.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-uf.land.md)
- **COMMITS:**
  - [904f38d](https://github.com/bobs-org/bob-cli--plans/commit/904f38d1a695a5dd14e3b5894a4e3e8ad9922d96)
    — chore(plans): mark item-start alias restore and landing plans done

# Finish the item-start alias landing

Complete the remaining acceptance work for `bob-cli-uf`, then close that epic in this
tale's coding turn. The alias implementation has already landed. This tale has no
separate land agent; its coder owns the entire closeout below.

## Verified baseline

Read `bob-cli-uf` and both children with `sase bead read`, and read
`plan:202612/item_start_alias_restore.md` with `sase artifact read`. The original plan
is the behavior contract. Its final decisions remain binding: `prepend_guard = strict`,
`tip_reset = reset`, the Capture Alias glossary correction was authorized and is
complete, and the proposed decision record was declined. This remainder needs no memory
changes.

The land audit reviewed every child note and the actual source and commits:

- bob-cli `b6c3fdbb303fc5b1d06f8ed4f2fe692b3a82c5c4` restores item-start `.` -> `@` and
  `\` -> `#`, preserving both empty-line guards, completion proofs, other aliases,
  grammar 43, and the JSON shape. Unit and CLI tests pin whitespace, later items, both
  `@@cash` forms, child lines, negative boundaries, idempotence, and the reverse tips.
  Help and the authorized glossary agree.
- bob-mac-capture `36ddf4ed2102bfacf10700a7c8ed85faeb1d02cc` switches the fake Bob
  default, retains grammar-43 compatibility, adds Ctrl+[ restoration, and observes
  proven keys before tip eligibility and forward hit recording. Exact-SHA CI run
  `47402817333`, job `145285455751` (macOS 26 SwiftPM), is successful, including lint,
  build, tests, bundle, launch smoke, and install.
- Fetching bob-cli origin and opening bob-mac-capture on 2026-12-04 found no non-epic
  commits since the first epic commit in either repository. Repeat the drift check
  before closing, since other work may land during this tale.
- `sase bead epic-symbols bob-cli-uf` returned no entries. Neither repository's current
  justfile exposes `symvision`; check availability again at closeout.
- Both phase beads are closed, and `bob-cli-uf` has no parent bead.

## Governing decisions

The roster was read during landing. Apply:

- `decisions:mac-capture-is-a-thin-client`: Bob remains the grammar authority;
  compatibility documentation describes Bob's proven behavior and echoed keys.
- `decisions:capture-keystrokes-have-latency-budgets`: finish the before/after
  capture-rewrite evidence; a measured regression over 20% blocks acceptance.
- `decisions:q-and-ctrl-bracket-mirror-esc`: preserve the verified Ctrl+[ restoration
  behavior while documenting older clients accurately.
- `decisions:relation-equals-alias-and-flips`: aliases remain typing-only; literal
  capture/parse/paste behavior is unchanged.
- `decisions:capture-sigils-say-where-what-how` and
  `decisions:capture-type-expansion-types-the-lead`: keep the restored route/type
  mapping and existing type-lead contract.
- `decisions:bob-cli-releases-ride-a-daily-train`: no version or changelog edits,
  grammar/schema bump, or breaking-change marker for this acceptance work.
- `decisions:decision-rules-are-read-at-planning-time`: the original epic's decisions
  and the citations above govern this remainder.

## Remaining work

1. **Correct the remaining compatibility claim.** Open `bob-mac-capture` through
   `/sase_repo` and read its `AGENTS.md`. In `docs/typing-tips.md` near line 108, the
   retained row `43 or newer | older` still says item-start `.` becomes `#`. Current Bob
   is still grammar 43 but sends `@`, so that row contradicts the new rows and the
   original plan's version-skew table. Replace the broad range with concrete behavioral
   eras and client capability, or remove the redundant historical row. Preserve the
   pre-restore `.` -> `#` compatibility information without claiming grammar number
   determines today's mapping. Check the other changed Mac docs for equivalent stale
   current/default claims. Edit mounted documentation only in its source repository.

2. **Complete the persisted-ledger acceptance test.** Production reset logic appears
   correct. Current tests separately prove older JSON loads and an in-memory ledger
   resets, but do not exercise the original plan's persisted, already-fluent migration
   through `AliasTipLedgerStore`. Add focused portable coverage in
   `Tests/CaptureCoreTests/AliasTipLedgerStoreTests.swift`: seed old persisted state for
   both moved lessons, including weekly hits and misses and an unrelated fluent lesson;
   load through the store, observe the new proven key, reload, and assert the moved
   lesson is due with fresh learning state and the new key persisted. Verify weekly
   history and the unrelated lesson are unchanged, and that observing the same key after
   recording a new chance does not reset again. Cover a recorded old key as well as a
   missing key. Reuse existing store/policy helpers; change production code only if this
   exposes an actual defect. No AppKit behavior change is expected.

3. **Finish the performance evidence.** The original plan required a p50/p95 table in
   the commit body, but `b6c3fdbb` records only p50. Recover durable raw benchmark
   evidence if available, or rerun the small specified comparison: baseline `2448cc67`
   versus `b6c3fdbb` (and account for any later capture drift), release builds on
   athena, `scripts/dev/bench_capture` lanes `rewrite-alias` and `parse-plain` in both
   binary orders, plus item-start `\` rewriting. Report both percentiles, sample/warm-up
   counts, host, revisions and binary identities. Use isolated build outputs and bypass
   `sase-rustc-wrapper` and sccache for the build because phase `bob-cli-uf.1` reported
   stale baseline binaries. Before timing, assert base `.` returns `#` and changed `.`
   returns `@`; base `\` returns `@` and changed `\` returns `#`. Keep temporary
   worktrees under the current workspace, not in another agent's checkout. Use
   `/sase_monitor` for long builds. Register any new raw evidence with
   `sase artifact create` and append a concise p50/p95 table and its references to
   `bob-cli-uf`; include the table in the final commit message where practical. Do not
   rewrite the original commit. Athena timings are floors, not a claim of Mac runtime
   acceptance. Investigate a reproducible >20% regression before closing rather than
   accepting the p50-only summary.

4. **Validate the final tree and integrate new drift.** Run `just docs-check` in the Mac
   repo and the main repo for the mounted documentation, and `just portable-check` for
   the new store tests. Follow Mac `AGENTS.md`: compile any touched target and use
   `Scripts/macos-ci-check` before landing Swift changes; monitor long checks. The
   snapshot gate can validate the uncommitted final source. Run main-repo
   `sase tool run check` (`just check`) for file-change verification; do not run
   `just check-full`. Reuse the lander's check receipt only if it still covers the exact
   unchanged main source. Recheck both repositories' post-epic commits and integrate any
   alias conflicts. No new alias table or memory edits are authorized by this tale.

5. **Close `bob-cli-uf` in this turn.** The external follow-up is already triaged:
   `bob-cli-uf.1` note #1 became large bug task `bob-cli-ug`, now ready, to investigate
   stale Rust binaries across benchmark worktrees. Its root cause remains unconfirmed;
   wrapper/cache or shared Cargo freshness are hypotheses, not established attribution.
   No duplicate or causally related active epic was found. No other
   `PROPOSED FOLLOW-UP:` entries exist. Carry this outcome into the close note and do
   not wait for `bob-cli-ug`.

   Re-read the epic and both children, all notes, and the original linked plan; confirm
   the completed evidence and no new unresolved descendant. The lander has recorded a
   successor note on superseded `bob-cli-ud`; verify it exists without reopening or
   re-closing that superseded epic. Run `sase bead epic-symbols bob-cli-uf` immediately
   before closing. Resolve each listed symbol by wiring it up, privatizing it, adding
   the appropriate non-test pragma, or deleting it under the Symvision policy; re-key an
   exemption only to a still-open later bead that actually needs it. Then run:

   `sase bead close bob-cli-uf --note "<source and decision verification; integration drift review; tests and complete p50/p95 evidence; bob-cli-uf.1 follow-up routed to bob-cli-ug; symbol cleanup>"`

   After close, run `just symvision` wherever available; if unavailable, record that and
   the empty `epic-symbols` result. Use `/sase_repo` to open `plans` and set
   `status: done` in the frontmatter of `plan:202612/item_start_alias_restore.md`
   (repo-relative path `202612/item_start_alias_restore.md`, under the printed plans
   checkout). Use audited artifact reads for its contents. The epic's parent was
   verified null; re-read `sase bead read bob-cli-uf -r "Need the parent link"` and
   finish normally when it remains absent. If closing is rejected, resolve the named
   entries or unfinished work and retry. Never use `--force` to advance a successful
   landing. Closing and the plan status update occur before final commit submission;
   neither depends on this tale's own future commit SHA, push, or CI run. Submit
   `/sase_final` with all changed repositories. If a push occurs, watch its exact-SHA
   Mac CI as required, without making that future result a prerequisite for this
   same-turn epic close.
