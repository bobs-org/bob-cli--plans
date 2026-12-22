---
tier: tale
size: medium
title: Keep the Mac Today mark beside a red badge and finish the Today walk rollout
goal:
  Suppress contradictory Today marks, verify the Obsidian deployment and finish
  bob-cli-129.1 and bob-cli-129.
decisions:
  athena_navigation:
    ask:
      Allow a forced sync of athena's bob-navigation-hotkeys 2.118.0 if all Task Card
      changes are proven preserved?
    choices:
      guarded:
        Keep the original no-force rule and require normal sync or verified deployment
        by the owner.
      recover:
        Back up and replace only this build with a clean descendant that includes its
        changes.
    default: guarded
    why:
      The approved rollout protects other agents' deployments and forbids forced
      overwrites.
    answer: guarded
proposed_by: bbugyi200.athena.bob-cli-129.1.land
proposed_with: codex/gpt-6.3-astra
bead: bob-cli-129.1
decided_by: auto
create_time: 2026-12-22 07:59:11
status: wip
---

- **PARENT:**
  [202612/today_walk_attention.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/today_walk_attention.md)
- **BEAD:**
  [bob-cli-129.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-129/bob-cli-129.1.md)

# Finish the Today walk landing

You are the final coder for **bob-cli-129.1**, sponsored by task **bob-cli-129**. This
tale has no further land agent. Keep the original epic and its linked plan open until
the remaining acceptance checks below are satisfied. The original memory decisions were
implemented and remain final. Do not change memory, CLI schemas, release versions, the
changelog, or vault notes.

The audit covered every child note and commit. Bob CLI `55bf1493e` shares the saved link
projection, plugin `d4fd1e04` drives the selector from its badge, Mac `64eb0e17` renders
the saved agenda mark, and `ff1522085` records the rule. The lander verified all 20
T1–T7 CLI steps, matching fixtures, 273 plugin tests, and green macOS run `51025867326`
for the original Mac commit. That run does not cover this repair. Read the audit and
triage notes with
`sase bead read bob-cli-129.1 bob-cli-129 -r "Check the remaining landing and task return"`.
Use `/sase_repo` to open bob-mac-capture, bob-plugins and plans. Follow their local
instructions, and use
`sase artifact read plan:202612/today_walk_attention.md "Check remaining Today acceptance"`
for the approved plan. Recheck later commits for overlap, especially the concurrent `a`
walk from bob-cli-12d.1. Preserve its order and API wherever it has landed.

## Keep the agenda mark consistent

In bob-mac-capture, `Sources/CaptureCore/CaptureAgendaPresentation.swift` currently
accepts any positive reported excess when the two meter values match. In an isolated
Swift replay of `makeTodayWalkMark`, a same-day attentive `t` with tier `over`, label
`Today`, and excess 2 still drew `t 2` with matching meters at 10/10 (magenta), 9/10
(orange) and 0/0 (unavailable). Normal Bob output already omits these contradictory
objects. An inconsistent optional field must leave the agenda usable and quiet.

1. Extend `Tests/CaptureCoreTests/TodayWalkAttentionTests.swift` with decoded same-day
   examples using `agendaObject` and `todayWalk`. Give both objects the same count and
   cap, with a contradictory positive excess. Include at cap, below cap, negative count
   and nonpositive cap. Show that the badge retains its tone or unavailable state, `t`
   is absent from marks and spoken text, and other marks survive. Run the focused tests
   before the fix and confirm the failure.
2. Require the actual saved badge tone to be `.red` in `makeTodayWalkMark`. Reuse
   `WorkBadgeTone(count:cap:)` from `WorkBadgeTone.swift`, the same classifier used by
   `TodayBadgePresentation`. Keep meter equality, date, availability, tier, label,
   positive count and family guards. Continue displaying Bob's excess verbatim,
   including the existing 12/10 with reported 7 test. Do not derive excess, add a
   request, consult the independent walks snapshot for `t`, or change refreshes.
3. Re-run the focused tests, `just portable-check` and `just docs-check`. Check both
   arrival orders, stale and absent walks, old Bob, red → changed red → at cap, and the
   combined title label. Preserve the fixed eye line, Keep and the current selector
   order including any newer family. Format touched lines only.

## Complete the outstanding verification

- The change costs one constant-time badge check on an idle presentation with a
  candidate mark, and no keystroke work. Verify that with the hosted no-typing-work
  test. The original phase measured presentation and layout within 20% but did not
  measure the 60 ms hotkey budget. Follow the capture performance runbook. Measure
  before and after on the same saved red agenda in isolated scratch Mac builds. Use the
  real panel show path, capture `panel-order` samples for that process and report sample
  count and p95 with `Scripts/capture-perf-report`. Compare against 60 ms and the 20%
  regression limit. Keep real user data, the installed app and Bryan's checkout
  untouched. Use synthetic inputs, clean up scratch files and distinguish a missing
  measurement from a pass. Investigate any miss before closing.
- Use the Mac repo's scratch bundle and `just typecheck-tests` procedure when reachable.
  Read tailnet memory before remote work. Run `Scripts/macos-ci-check` through
  `/sase_monitor` on the final working files before landing. Require a verified green
  result on those files, including the hosted tests. Follow the linked repo's after-push
  rule (`Scripts/macos-ci-check --landed` via `/sase_monitor` after a push),
  independently of closeout. No manual push or future commit is needed for closeout. Use
  `just check` for bob-cli verification, never `just check-full`. Use `/sase_monitor`
  for long gates.

## Verify the Obsidian rollout

On athena the last dry run refused bob-navigation-hotkeys 2.118.0, a dirty build based
on `36acd181` with the Task Card legacy-tag retirement. That work landed rebased as
`913e9ca8` after `f146a96b`. The protected bundle has no byte-identical ancestor. It has
walkMode v8 and cannot render the Today mark. The shared guard issue is tracked as
bob-cli-mv. Do not change the guard, invent history, or edit stamps.

- Check for intervening deployments first. Use a clean, current bob-plugins master that
  contains the Task Card work, Today and any newer Agent walk work. Follow
  `docs/develop/deployment.md` and AGENTS.md, including `npm ci`, `npm run build:check`,
  isolated Obsidian startup smoke and the post-sync deployment check. Check
  `bob plugins list --repo "$PWD" --no-pull -f json` and dry-run each relevant plugin
  with `bob plugins sync --repo "$PWD" --no-pull --dry-run -p <id>` from that checkout.
  Prefer ordinary targeted sync for bob-navigation-hotkeys and bob-ledger-tools if
  needed. Re-fetch and follow the documented protection procedure on refusal. Coordinate
  with any newer active deployer.
- Verify the actual deployed plugins support the feature. Exercise the live-cache and
  selector tests with the real nav API, showing the off-family dot, selected red ink,
  label and clearing at cap. Confirm no stale `t` after rollover. The pre-existing
  list-item fence count discrepancy belongs to bob-cli-12r. Keep this mark tied to the
  local badge and leave the shared parser to that task.

> [!decision] athena_navigation = guarded Never force. If ordinary sync is still
> blocked, record the refusal and use the documented owner recovery path. Recheck the
> deployed build before closing.

> [!decision] athena_navigation = recover Only Bryan's explicit authorization for this
> exception permits a single targeted `-F` for bob-navigation-hotkeys on athena. Recheck
> the stamp, version and all three managed files against `36acd181` plus the navigation
> patch of `913e9ca8` in scratch space. Verify the clean source includes that change and
> later work, with no unexplained vault edits or other retirements. Only for that exact
> match, use the documented sync with backups and verify the backup. Any other protected
> build stays protected. Never edit deployed files by hand.

Governing records are `decisions:today-walk-follows-the-badge`,
`decisions:today-is-read-from-the-ledger`,
`decisions:idle-capture-mirrors-walk-attention`,
`decisions:mac-capture-is-a-thin-client`, `decisions:idle-capture-shows-ledger-agenda`,
`decisions:hidden-walk-marks-refresh-on-show`,
`decisions:capture-keystrokes-have-latency-budgets`,
`decisions:review-attention-follows-the-walk`, `decisions:w-count-reads-lane-excess` and
`decisions:bob-cli-releases-ride-a-daily-train`. The existing clock rules remain
`decisions:off-clock-pomodoros-count-apart`,
`decisions:off-clock-follows-tag-then-note-default` and
`decisions:off-clock-note-defaults-filter-by-task-type`.

## Finish the landing in this coding turn

Use existing landed evidence and the working-file checks above. Never wait for this
repair's own commit SHA, push or post-push CI. Return and close before the host commits
your changes. Use `/sase_memory_read` for the bead and artifact rules.

1. Recheck `sase bead read bob-cli-129.1.. -r "Check descendants and final notes"` and
   the linked plan. Run `sase bead epic-symbols bob-cli-129.1`. Resolve every entry by
   wiring, privatizing, adding a justified non-test pragma or deleting it. Re-key only
   to a still-open later bead that needs it. Repeat until empty.
2. Before closing the child, record the required sponsoring task return. Both
   `close_requires_return` and `close_on_delegated_child` are true.

   ```sh
   sase bead return bob-cli-129 -o done \
     -s 'The Today walk lights when TODAY is red. Idle Capture shows how many links are over the cap.' \
     -v 'At TODAY 12/10 look for a red dot on t, red ink when selected, and t with 2 in idle Capture. At 10/10 all three cues clear.' \
     -e 55bf1493ee4c767cce0453f3bdd04b0b703325f5 \
     -e https://github.com/bobs-org/bob-plugins/commit/d4fd1e04cfe1f2e4ae518c0bbe16cc7b466c0cff \
     -e https://github.com/bobs-org/bob-mac-capture/commit/64eb0e172eb612e2c911260389f69e19adda5ac0
   ```

3. Run `sase bead close bob-cli-129.1 --note "<verification>"`. Replace the placeholder
   with the original audit, drift review, actual test, timing, CI and deployment
   results, and the lander's triage outcomes with reasons from the epic notes. Fix any
   rejected symbol or unfinished phase and retry normally. Never force a successful
   close. After close run `just symvision` if available (currently no recipe) and set
   only `status: done` in the frontmatter of `202612/today_walk_attention.md` in the
   plans checkout.
4. Run `sase bead read bob-cli-129.1 -r "Need the parent link"` and
   `sase bead read bob-cli-129 -r "Verify task return and delegated close"`. Verify the
   task request and recorded return. If already closed, leave it closed. If open, add
   the required return above if missing and run
   `sase bead close bob-cli-129 --note "<verified transitions, deployment, checks and macOS run>"`
   with the actual evidence. Finish through `/sase_final`.
