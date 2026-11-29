---
tier: tale
title: Close out the shipped cabinet key swap
goal:
  Prove ^swap-cabinet-keymaps and its -- req already work on master and in the vault,
  changing nothing.
size: xsmall
decisions:
  acceptance_rerun:
    ask:
      Should you rerun the full real-Obsidian Cabinets suite to re-prove the key flows
      on master?
    choices:
      skip:
        Rely on the unit suites and 1i0's real-Obsidian run, where every key check
        passed
      rerun:
        About 8 minutes under xvfb; judge only the key rows, since 5 non-key checks
        still fail
    default: skip
    why: That run exercised key fragments identical to master and the deployed bundle.
    answer: skip
  stall_bead:
    ask:
      If 1i0 has ended without landing fixes for the 5 non-key Cabinets failures, file
      one bead?
    choices:
      file: One /sase_new_task bead naming the 5 checks, so they outlive 1i0's workspace
      skip: Leave the failures to Bryan; nothing is recorded
    default: file
    why: Otherwise the failures vanish when 1i0's workspace is recycled.
    answer: file
proposed_by: bbugyi200.athena.1i5
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-11-29 16:13:01
status: wip
---

# Close out ^swap-cabinet-keymaps: verify the shipped swap, change nothing

The `^swap-cabinet-keymaps` task in `~/bob/bob.md` ("Swap `-` and `_` cabinet keymaps!")
and its req ("`--` should close the top open cabinet or (if no cabinets are open) open
the bottom non-properties cabinet!") already shipped today. This plan is a verification
close-out. It makes no product, doc, or memory change unless the re-check in step 1
finds a regression in the key dispatch.

## What already shipped

- **bob-plugins `6f0a0751`** `feat(cabinets): swap property and cabinet keys`
  (2026-11-29 12:22 EST, SASE agent session `1i0`, from a plan Bryan approved with its
  defaults). In Live Preview Vim normal mode:
  - `-` routes the cabinets above Properties: with zero extras it folds the card
    details, with one it toggles that cabinet at once, and with two or more it arms the
    numbered pick.
  - `_` toggles Properties, including from an armed pick.
  - Armed `--` toggles the highest-numbered open extra cabinet. When none is open it
    opens cabinet `1`, the bottom one just above Properties. Properties never counts as
    open (approved decision 1 of 1i0's plan).
  - A lone `-` that acted at once starts a 350 ms guard that swallows one fast second
    `-`. So `--` changes state exactly once on a details fold or a one-cabinet card
    (approved decision 2).
  - Keycaps, tooltips, `aria-keyshortcuts`, the footer overlay
    (`… · _ Properties   esc`), the unit tests, the real-Obsidian scripts, and every
    bob-plugins doc page were updated.
- **bob-cli `5614bc7e`** `docs(glossary): document cabinet keymaps`. The glossary
  strands (`glossary:cabinet`, `property-card`, `area-card`, `project-card`,
  `bank-card`, `prose-card`, `notebook-card`, `record-card`, `ref-card`) and the
  generated `docs/reference/glossary.md` state the new keys.

## Evidence gathered while planning

| Req clause                                    | Shipped behavior                                   | Evidence                                                                                                                      |
| --------------------------------------------- | -------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| Swap `-` and `_`                              | `_` toggles Properties; `-` routes the cabinets    | `240wm-plugin-cabinet-pick.js`, `248m-plugin-schema-double-equals.js`; unit suite `test-ledger-tools-cabinets-keys.cjs` green |
| `--` closes the top open cabinet              | Armed `--` toggles the highest-numbered open extra | real-Obsidian `keys-*` rows pass                                                                                              |
| …else opens the bottom non-properties cabinet | Opens cabinet `1` when no extra is open            | `keys-double-dash-opens-number-one` and `threshold-sase-blog-contents-double-dash-opens-outline` pass                         |
| One cabinet or details fold                   | The 350 ms guard makes `--` act once               | `test-ledger-tools-schema-double-equals.cjs` green                                                                            |

- **Unit suites.** All five exit 0 on bob-plugins master `07010116`:
  `scripts/test-ledger-tools-{cabinets-keys,schema-double-equals,cabinets-chrome,property-card-fold,walker-footer}.cjs`.
- **Deploy.** The vault's `bob-ledger-tools/.bob-deploy.json` records a clean deploy of
  `07010116` (master HEAD, which contains `6f0a0751`). The vault's `main.js` is
  byte-identical to master's.
- **Real Obsidian.** Session 1i0's latest Cabinets acceptance run (monitor
  `d2bskcwnynjp`, 19:55 UTC) was NO-GO with 160 passes and 5 failures. Every key check
  passed. The five failures are not about keys:
  `threshold-prose-two-pane-same-parent-live`, `threshold-prose-child-metadata-refresh`,
  `find-strict-inside-reveals-stored-source`, `outline-pane-reveals-cabinet`, and
  `records-link-reveals-cabinet`.
- **Stale text.** No stale text remains: grepping both repos for the old meanings (`__`,
  "`-` toggles Properties", "`_` routes/arms/picks", `press _`, `(_)` on the details
  fold) finds only correct, current text.

## Still in flight

SASE agent session `1i0` is still running (step `1i0--7`, since 15:09 EST). It is
chasing those five non-key acceptance failures with uncommitted bob-plugins edits in its
own workspace. The edits touch the host catalogs, the tree-index warm, the Prose cabinet
provider, the absorb editor, the projects catalog DOM, and the cabinets E2E script. That
work is outside this task. This plan must not race it.

## Governing decisions

- `decisions:task-reqs-are-met-with-their-task`: the `--` req is met when its task
  closes. Never tick it, and never close the task: Bryan closes `^swap-cabinet-keymaps`
  himself.
- `decisions:q-and-ctrl-bracket-mirror-esc`: the armed pick still cancels on Esc, `q`,
  and Ctrl+`[` through Esc's dispatch. Nothing here changes that.
- `decisions:cabinets-absorb-catalogs-at-render-time`: open or closed stays render-only
  session state. The keys never write the vault.

## Steps

1. **Re-check on current master (read-only).** Open bob-plugins with `/sase_repo` and
   fast-forward it. Then confirm that:
   - `6f0a0751` is an ancestor of `origin/master`;
   - `npm run build:check` passes;
   - the five unit suites above exit 0;
   - `bob plugins list` reports `bob-ledger-tools` in sync.

   If a regression appears in the `-`/`_` dispatch, fix it in `src/` and nowhere else.
   The dispatch lives in `240wm-plugin-cabinet-pick.js`,
   `248m-plugin-schema-double-equals.js`, `240wk-plugin-cabinet-chrome.js`,
   `240s-plugin-property-card-fold.js`, `240wl-plugin-cabinet-stack.js`, and
   `122-walker-footer-host.js`. After a fix:
   - run `npm run build` and `npm test`;
   - deploy with `bob plugins sync`, following bob-plugins `AGENTS.md`'s refusal rules
     (never `-F`; if 1i0's deploy is protected and 1i0 is still running, wait for it to
     land).

2. **Real-Obsidian re-proof**, only when `acceptance_rerun = rerun`. Run the Cabinets
   acceptance from a clean bob-plugins checkout through `/sase_monitor`. Judge only the
   `keys-*` and `double-dash` rows, and report the non-key rows verbatim without fixing
   them.
3. **Leftover failures**, only when `stall_bead = file`. Check `sase agent list -a` for
   session `1i0`. If it has ended without landing fixes for the five checks, file one
   task bead through `/sase_new_task` (it dedupes and picks the type). Name the five
   check ids and monitor `d2bskcwnynjp`. If 1i0 is still running, or has landed fixes,
   file nothing.
4. **Report.** Give the commits, the suite results, the deploy stamp, and 1i0's state.
   Say plainly that `^swap-cabinet-keymaps` is ready for Bryan to close.

## Non-goals

- No change to the shipped key semantics. Bryan settled both open choices when he
  approved 1i0's plan.
- No edit to `~/bob/bob.md`: no req tick, no task close, no work-log entry.
- No fix for the five non-key acceptance failures, and no edits to files 1i0 is
  changing.
- No glossary or memory change: every strand already states the shipped keys.

## Acceptance

- Unless step 1 finds a key regression, bob-cli and bob-plugins end with no diff.
- The five unit suites and `npm run build:check` exit 0, and `bob plugins list` shows
  `bob-ledger-tools` in sync.
- The report carries the evidence above, plus step 2's results when it ran and any bead
  filed in step 3.
