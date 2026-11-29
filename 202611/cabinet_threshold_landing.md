---
tier: tale
title: Finish cabinet threshold acceptance and land bob-cli-rz
goal:
  Stored Closed projects fold by default, every Prose view refreshes its visible
  children, and bob-cli-rz closes with verified evidence.
size: medium
proposed_by: bbugyi200.athena.bob-cli-rz.land
proposed_with: codex/gpt-6-astra
bead: bob-cli-rz
status: done
---

- **PARENT:**
  [202611/cabinet_count_thresholds.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/cabinet_count_thresholds.md)
- **BEAD:**
  [bob-cli-rz](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-rz/README.md)
- **AGENTS:**
  - [bbugyi200.athena.bob-cli-rz.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-rz.land.md)
- **COMMITS:**
  - [b6f6dc9](https://github.com/bobs-org/bob-plugins/commit/b6f6dc96ecd1cea452d4f8845520253540ec4ede)
    — fix(cabinets): fold stored Closed group and refresh Prose cabinets per view and
    metadata

# Finish cabinet threshold acceptance and land bob-cli-rz

Complete the remaining work in epic `bob-cli-rz`, then close that epic in this
implementation turn. This tale has no separate land agent. Its closeout must not wait
for this work's commit SHA, push, or CI: closing the epic with the final code still in
the working tree is the normal landing; `/sase_final` commits afterward.

## Scope and inherited decisions

Read `bob-cli-rz` and its landing notes, plus `plan:202611/cabinet_count_thresholds.md`
with `sase artifact read`. The four phases are already closed. The land audit verified
counts, grammar, latch lifecycle, Outline routing, the derived Prose provider, rollout
config, and the four authorized glossary updates. Do not reimplement those features. Fix
only the three gaps below.

Keep the epic's settled reviewer choices: Records uses `open_up_to: 5`; the approved
glossary changes already landed; the human reviewer declined the new decision record.
The derived Prose cabinet still applies only to area, project, and prose cards. Its rank
stays 45, and `__` still toggles Outline on prose cards. Preserve the separate
manual-choice map and config-fingerprint latch, including cold-first-paint behavior.

Governing decisions, already read by the lander and binding on this work:

- `decisions:cabinets-absorb-catalogs-at-render-time`: stored catalogs remain
  byte-for-byte unchanged; hide rendered content only behind working controls, with the
  existing fail-open behavior.
- `decisions:prose-notes-are-owned-prose`: Prose remains derived and writes no
  machine-owned catalog or authored stub changes.
- `decisions:tree-notes-walk-sibling-rings`: use the existing read-only tree index for
  membership, parent resolution, labels, exclusions, and ordering.
- `decisions:bob-cli-releases-ride-a-daily-train`: no Rust or CLI contract change, Cargo
  version edit, or CHANGELOG edit.
- `decisions:mac-capture-is-a-thin-client`: no Mac Capture change is required.

Use `/sase_repo` to open `bob-plugins` and read its `AGENTS.md`. All plugin source
changes belong in fragments, never directly in generated `main.js`; keep fragments at or
below 1000 lines, rebuild, update the plugin version and generated inventory as that
repo requires, and deploy through `bob plugins sync` without bypassing its overwrite
protection. Read `docs.md` through `/sase_memory_read` before editing documentation.
Open the plans sidecar through `/sase_repo` before the final plan status edit; use
`sase artifact read` for its content.

## Audit evidence and integration baseline

The lander read every note of `bob-cli-rz.1` through `.4`, the epic plan and accepted
research, and actual source/commits. Relevant bob-plugins commits are `a89017b2`
(counts), `68bed1f5` (thresholds/latches), `9350c152` (Prose/Outline), and rollout
commits through `4d6d8ee2` (derived card signatures and warm snapshots). bob-cli commits
`921a6f26`, `830c83f2`, and `ce120843` contain config docs and only the four authorized
glossary strands plus generated documentation. Chezmoi `c43a3d3c` has the approved six
thresholds of 5 and the retained `album.schema: open`.

The lander fetched the three repositories and found each checkout at its upstream head.
Non-epic changes since the first epic commit are bob-cli `976fa79f` (inbox route docs),
bob-plugins `1bfff624` (inbox routing by identity), `74bb5f64` and `2341515a`
(task-status-cycler open-line behavior), and chezmoi `c88332ef` (generated skill
manifest). Their touched files and implementation paths do not need cabinet integration.
Recheck any commits that arrive after this baseline before closing.

The existing nine focused cabinet suites passed unchanged at bob-plugins `4d6d8ee2`; the
new failures below were reproduced separately using the real plugin helpers and the
existing Prose harness. The rollout report attached to `bob-cli-rz.4` note #4
(`bob-cli-rz4-e2e-run7.json.gz`, SHA256 prefix `ab12a32d2cfa0e7e`) reports 146 passing
checks, three old failures, and 78 reviewed screenshots. That is evidence for the
completed work, not evidence that these gaps are fixed.

## 1. Meet the stored Closed-group acceptance

The approved rollout explicitly requires `bob.md`: Projects open, Closed fold collapsed.
`projectsPaintCallout` in
`plugins/bob-ledger-tools/src/241ad-plugin-projects-catalog-dom.js` marks stored rows as
seen and calls `projectsPaintClosed` only for unlisted closed rows. Thus the real
`- **Closed**` group renders all four closed rows and has no disclosure. The latest
rollout commit replaced `threshold-bob-closed-fold-collapsed` with
`threshold-bob-closed-group-outside-open-count`, which asserts that all four closed rows
are visible. Restore the approved behavior rather than this weakened test.

Add a render-only disclosure for the stored Closed group inside the Projects cabinet.
Reuse the existing Closed fold state and toggle handler, defaulting folded, with the
existing bounded two-row peek where applicable. Preserve the stored row order, links,
decorations, and group membership; do not reconstruct the stored catalog from report
data or duplicate rows in a generated group. The header remains `4 open · 4 closed`,
with four open rows visible and at most the two-row Closed peek until the user expands
it. Expanding exposes all four closed rows; collapsing restores the bounded view. The
control must have accurate `aria-expanded`, preserve focus, and survive cabinet repaint.
A failed enhancement must leave the stored group visible. Keep this change confined to
cabinet rendering unless shared code requires a documented adjustment to the inline
painter.

Add regression coverage with a bob-shaped stored callout, including repaint and toggle
behavior, zero-open/all-closed input, and source byte preservation. Restore the real
runner's collapsed-fold assertion and test expand/collapse in both Live Preview and
Reading. Do not make the runner depend on a standalone catalog anchor.

## 2. Refresh every mounted Prose parent view

In `241tc-plugin-cabinet-prose.js`, `cabinetProseHandleBuilt` iterates mounts but reads
and writes `cabinetProseLastDigests` by path inside that loop. The first mount updates
the path digest, so later mounts of the same parent see no change and skip their
repaint. A failed first repaint also consumes the shared digest.

Reproduction using helpers in `scripts/test-ledger-tools-cabinets-prose.cjs`: create a
warm `Areas/work.md` with one prose child, register the provider and call
`cabinetProseAppliesFor`; register two connected stacks with different views for that
same parent; add a second child, call `navGroupsTreeHandleChanged` and
`navGroupsTreeEnsureBuilt`. The repaint log is only `["pane-a"]`, but must contain both
panes. No Obsidian mock-only production branch is involved.

Track reconciliation success at the mounted view/stack level, or use an equivalent
design that cannot let a sibling mount or synchronous repaint acknowledge another
mount's state. Determine affected mounts before callbacks mutate state. Cover a late
mount that first rendered while cold, failed repaint retry, replacement of a stack, and
release/unload cleanup. Preserve the warm-snapshot behavior introduced by rollout: a
previously warm parent keeps its cabinet through a cold index window, while a genuinely
cold first paint has none until warm. Preserve manual open/closed choices during these
refreshes.

Add tests demonstrating both same-path panes refresh on add, removal, and reparent,
while the existing two-different-parent test remains green. A repeated built event with
no visible change must not schedule an endless repaint loop.

## 3. Invalidate Prose bodies when visible child metadata changes

`cabinetProseDigestOf` currently includes child paths only. Updating a child `title`,
first alias, or `summary` leaves `cabinetProsePaintKeyFor` and the host's
`cabinetDigest` unchanged even though the warmed tree has the new label. The host
signature therefore reuses the old rendered card/body. The lander reproduced this with
the same harness: change `kid.md` from title `Kid`/summary `Old dek` to
`Renamed title`/`New dek`, rebuild the tree, and compare
`homeCardFootExtra("Areas/work.md", null).cabinetDigest`; it is unchanged.

Include the visible label and one-line dek, along with ordered child paths, in the
derived presentation snapshot/digest. Use the existing ring label and metadata helpers;
do not add a second parent resolver or any subprocess/vault write. Keep header count,
body rows, and paint key coherent, with bounded warm-cache storage. Ensure
title/alias/summary edits update mounted area, project, and prose hosts without needing
an edit to the parent or a manual cabinet toggle. Count changes must still not re-fold
an automatically opened cabinet in the same session.

Add regression tests for a same-path title change that preserves ring order, an alias
fallback change, summary-only changes and removal, and unchanged effective display
metadata. Assert both signature invalidation and actual rendered link/dek content,
including two views of the same parent. Keep existing cold/warm, reload, reparent,
species-gating, and Outline keyboard tests green.

## 4. Verify, deploy, and retain evidence

Run the focused cabinet suites first; then the required plugin build and validation
(`npm run build`, `npm run build:check`, `npm test`, `npm run docs:check`). Update the
cabinet/area-project documentation only as needed to describe the stored Closed
disclosure and live Prose refresh. File-change verification is `just check` from
bob-cli, plus `just docs-check` for its documentation integration. Do not run
`just check-full`. Use `/sase_monitor` for long commands; when a named tool run
escalates, join that same run instead of restarting it.

Run real Obsidian acceptance on athena with a scratch vault and the approved threshold
config, following bob-plugins `docs/develop/validation.md`. Keep the live vault
untouched by acceptance. The existing runner is `npm run test:e2e:cabinets`; add
concrete same-parent/two-pane and child-metadata refresh checks alongside the restored
Closed fold check. Review every captured PNG, retain the report and screenshot evidence
on the epic, and verify no new passive writes/spawns or console/runtime errors.

The three pre-existing checks below are already causally owned by `bob-cli-qq`:
`find-strict-inside-reveals-stored-source`, `outline-pane-reveals-cabinet`, and
`records-link-reveals-cabinet`. Do not remove them or label an aggregate NO-GO as GO. If
they persist identically, record the exact results and ownership; they are not remaining
`bob-cli-rz` work. Every rz-specific assertion and every new regression must pass, and
any new failure caused by these changes must be fixed here.

Deploy with `bob plugins sync` and follow its normal overwrite-refusal procedure.
Confirm the deployed version/build matches the verified plugin. No new commit SHA or CI
result is a prerequisite for the next step.

## 5. Close bob-cli-rz in this tale

The lander already completed all three proposal outcomes from `bob-cli-rz.4`:

1. Note #1, new memory decision record: declined, no task. The human reviewer explicitly
   left `memory_decision_record=false`; `/sase_memory_write` says to file nothing for a
   human-declined change.
2. Note #2, stored Closed fold: retained as this epic's approved acceptance work,
   completed by step 1. `bob-cli-qv` is an adjacent old standalone-anchor test issue,
   not a duplicate to close or a reason to weaken this acceptance.
3. Note #3, old Find/Outline/Records failures: a `DISCOVERED ISSUE` corroboration was
   added to active epic `bob-cli-qq`, after task search, weekly sweep, and reads of qq
   and its causal phases. No duplicate task was created. `bob-cli-rp` is the separate
   Ctrl+J/K navigation task.

These outcomes are recorded in the epic's `FOLLOW-UP TRIAGE` note. Carry all three
outcomes into the close note. Recheck the four phase statuses and any new notes, the
epic's own notes, and post-audit commits on each relevant upstream branch; resolve any
newly discovered epic-caused issue before closing.

Run `sase bead epic-symbols bob-cli-rz`. The lander's result was empty, but check again.
Resolve every listed exemption by wiring, privatizing, adding a justified non-test
pragma, or deleting the symbol per Symvision policy; re-key only when an identified
still-open later bead needs it. Then close normally:

```sh
sase bead close bob-cli-rz --note "Verified all four phase scopes and notes, approved decisions, source and epic commits; integrated post-start changes; completed stored Closed folding and per-view/metadata Prose refresh; verified targeted and required checks plus real-Obsidian acceptance with the three unchanged qq-owned failures documented; recorded all rz.4 follow-up outcomes; no stale epic symbols. [Include exact test/evidence results.]"
```

Replace the bracketed instruction with actual evidence. If close rejects stale symbols,
clean them and retry. If it names incomplete phases, finish or reopen them and close
normally. Never force merely to get a successful close, and never use force to advance a
successful nested landing. Do not reopen an already completed phase merely to avoid
doing this tale's closeout.

After the close, run `just symvision` if available to confirm whitelist hygiene. Set
`status: done` in the YAML frontmatter of the epic's exact plan,
`plan:202611/cabinet_count_thresholds.md` (repo-relative
`202611/cabinet_count_thresholds.md` in the plans sidecar; use the PLAN path returned by
an audited bead read, never another checkout's path).

Run `sase bead read bob-cli-rz -r "Need the parent link"` after closing. The lander
verified `parent_id: null` and no ancestors, so there is currently no parent to close;
`bob-cli-qq` is related work, not a parent. If a parent link has legitimately been added
meanwhile, follow the landing prompt's parent-phase/parent-plan readiness rules and stop
with a blocker note at the first incomplete ancestor. Finish through `/sase_final`,
committing every repository changed by this tale.
