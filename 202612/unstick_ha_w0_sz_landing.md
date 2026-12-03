---
tier: tale
title: Unstick ha.w0 so bob-cli-sz.2 lands on its next verified chance
goal:
  ha.w0 stops discarding green macOS checks when origin moves, lands sz.2, and closes
  bob-cli-sz.
size: small
decisions:
  mac_ci_rule:
    ask:
      Add to Mac AGENTS.md that a green macos-ci-check stays valid across a
      conflict-free rebase?
    default: true
    why:
      ha.w0 has hit this loop twice, and nothing in AGENTS.md stops the next agent from
      repeating it
    answer: true
proposed_by: bbugyi200.apollo.he
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-03 05:53:05
status: wip
---

# Unstick `ha.w0`: let `bob-cli-sz.2` land on its next verified chance

## Goal

The SASE agent session `ha.w0` is finishing epic `bob-cli-sz` (backslash Go To) under
the approved plan `plan:202612/finish_backslash_goto_epic.md`. It has been live-locked
for about 19 hours: 12 continuation turns, 12 monitors, and about 8
`Scripts/macos-ci-check` runs, with no commit in either repository. Bryan's queued
follow-up `ha.w0.w0` (`%w:ha.w0`) cannot start until it finishes.

This plan does not touch `ha.w0`'s code or session. It writes Bryan's landing rule onto
`bob-cli-sz.2`, which every `ha.w0` continuation reads before deciding whether to close.
With that rule, the next verified chance lands the work instead of being discarded.

## Governing decisions

- `decisions:mac-capture-is-a-thin-client`: `bob-cli-sz.2` is the Mac half of a
  bob-first grammar change. This plan only changes when it lands, not what it does.
- `decisions:bob-cli-releases-ride-a-daily-train`: the bob-cli docs commit that `ha.w0`
  makes never edits `Cargo.toml` versions or `CHANGELOG.md`.
- `decisions:decision-rules-are-read-at-planning-time`: these citations are the
  governing set.

## Diagnosis (at planning time, 2026-12-03 ~04:30 EST)

- **Current wait.** Monitor `1461d35asr9f` (`ha.w0--mon-k`) polls until bob-mac-capture
  `origin/master` leaves `5b326c4f`. That is the t1.13 commit, and its exact-SHA run
  `47063060923` fails Build with
  `CapturePanelModel.swift:13671 argument 'omittedClosedTasks' must precede argument 'preservingBudget'`.
  After that, the monitor waits for the macos-26 runner to be idle.
- **The fix is owned and in flight.** Phase `bob-cli-t1.15.2` (mac-repair, running on
  athena) has already corrected the argument order. It added t1.13's owed tests and the
  lane-turn fix, and handed its portable check and macOS CI to a monitor. So this wait
  is legitimate and should clear soon.
- **The real defect is ha.w0's self-imposed close rule.** Its note #24 on `bob-cli-sz.2`
  says it closes "only after a green (or leftover-only) run against the then-current
  base". Mac master moved about 13 times in 19 hours. A check takes about 30 minutes on
  one shared runner. So ha.w0 keeps losing the race:
  - It discarded a leftover-only run on `666ebee8` (run `46969148031`) when origin
    moved.
  - At 03:07 EST it discarded a fully green run: snapshot `f510f98e` on origin
    `019c84f4` (run `47059244131`), with Lint, Build, Test, Bundle, smoke, and install
    all green. Origin had moved to `5b326c4f` during the check. ha.w0's rebase onto it
    was conflict-free.

  The approved plan never asked for this rule. Its acceptance already lets the exact-SHA
  run fail on steps that fail at the base SHA, and it makes the post-push exact-SHA
  watch the gate.

- **The work exists only in ha.w0's held workspace.** That is 57 dirty files in
  bob-mac-capture plus two in bob-cli. The green snapshot's `ci/precommit` branch is
  already gone.

## Step 1: read the current state

Run these before acting, because `ha.w0` may have moved on since planning:

- `sase agent list -a -j`, rows whose `agent_session` is `ha.w0`, plus the `ha.w0.w0`
  row;
- `sase bead read bob-cli-sz.2 -r "<why>"` and `sase bead read bob-cli-sz -r "<why>"`,
  especially the newest notes;
- `sase bead read bob-cli-t1.15.2 -r "<why>"`;
- bob-mac-capture `origin/master` and its exact-SHA run. Open the repo with
  `/sase_repo`.

Then branch:

- If `bob-cli-sz` is already closed, skip Step 2.
- If no `ha.w0` member or monitor is live and `bob-cli-sz` is still open, skip Step 2.
  Report this and ask Bryan with `/sase_questions` how to recover the session. Offer the
  options from `sase agent recover ha.w0`. Do not act on your own.
- Otherwise, do Step 2.

## Step 2: record Bryan's landing rule on `bob-cli-sz.2`

Add one note to `bob-cli-sz.2` with `sase bead update bob-cli-sz.2 --notes "..."`. Start
it with `USER DECISION (approved plan; supersedes note #24's close rule):`. Then state
the rule in these terms:

1. While origin's Build is red because of another bead whose fix is in flight, keep
   waiting. Today that is t1.13's argument-order break, owned by `bob-cli-t1.15.2`. Do
   not fix it in sz, and do not push onto a red base.
2. Once origin builds, rebase both trees onto it. Run exactly one
   `Scripts/macos-ci-check` once the runner is idle.
3. Commit and push if that check's Lint and Build pass and Test fails only cases that
   also fail on its base SHA's master run. Use the commit message
   `feat(mac-capture)!: open Go To with backslash, type # from an item-start slash`.
   - If origin moved during the check, rebase again.
   - A conflict-free rebase does not need another check. Only a rebase conflict in a
     Swift file earns one more check.
4. After the push, watch the exact-SHA run with `/sase_monitor`, and compare any failure
   with the parent commit's run.
   - A failure that also fails at the parent belongs to its owner. Record it on that
     bead.
   - A new failure belongs to sz. Fix it forward with a follow-up commit: no revert, and
     no new pre-landing loop.
5. For the bob-cli half, origin `b246aedf` already has the `note_goto` sentence in
   `docs/reference/capture-syntax.md`, so take origin's version of that file on rebase.
   Keep the two new `docs/_meta/search_smoke.yml` entries only if the `just docs-check`
   search smoke passes them. Word-budget failures on pages this change does not touch
   are pre-existing. Commit them as a `docs(capture):` commit.
6. In two cases, ask Bryan with `/sase_questions` instead of arming another wait:
   - origin's Build turns red and no bead is fixing it;
   - a second landing attempt is lost to causes outside sz.
7. Then finish Step 3 of `plan:202612/finish_backslash_goto_epic.md`: triage the
   follow-ups and close `bob-cli-sz.2` and `bob-cli-sz`.

Add a one-line pointer note on `bob-cli-sz` that names this `bob-cli-sz.2` note.

## Step 3: leave `ha.w0`'s session alone

- Do not kill, hijack, restart, or dismiss any `ha.w0` member.
- Do not run `sase monitor stop` on its monitor, and do not release its workspace. That
  workspace is the only copy of the Go To work.
- Do not touch `ha.w0.w0`. It starts on its own when `ha.w0` finishes.

## Step 4: codify the rule in bob-mac-capture

> [!decision] mac_ci_rule

Any push to bob-mac-capture `master` starts a full macOS run on the single macos-26
runner. It also moves origin under every agent that is mid-check. So edit `AGENTS.md`
only when all of these hold at implementation time:

- `bob-cli-sz` is closed;
- `bob-cli-t1.15.2` is closed;
- no `ci/precommit/*` run is queued or in progress.

If any of them fails, do not edit the file. Instead, use `/sase_new_task` to file a
`small` task bead carrying the paragraph below and this timing condition, and stop
there.

When it is safe, open bob-mac-capture with `/sase_repo` and read its `AGENTS.md`. Under
`## After you push`, after the existing "Before landing Swift changes…" paragraph, add
one paragraph with this meaning, in house prose and under 70 words:

> A pre-landing `Scripts/macos-ci-check` stays valid when origin moves during it.
> Rebase, and if the rebase is conflict-free, push without re-running the check; re-run
> it only after resolving a conflict in Swift. The exact-SHA watch is the gate. A
> failure that also fails at the parent commit belongs to its owner; a new one is yours
> to fix forward.

Commit it as `docs(agents): keep a green macos-ci-check valid across a clean rebase`.
Push, then watch the exact-SHA run with `/sase_monitor`. The change has no Swift, so it
needs no pre-landing check.

> [!decision] mac_ci_rule = no

Skip this step.

## Step 5: report

Report:

- which `ha.w0` member or monitor is live, and what it is waiting on;
- whether `bob-cli-t1.15.2` has landed;
- the note IDs written;
- the `AGENTS.md` outcome, either the commit SHA with its run, or the task bead ID;
- that `ha.w0.w0` is still queued behind `ha.w0`.

## Out of scope

- Fixing t1.13's Build break; `bob-cli-t1.15.2` owns it.
- Any `bob-cli-sz.2` code, rebase, or `macos-ci-check` run; `ha.w0` does those.
- Bryan's queued `/`-back-to-Go-To follow-up, `ha.w0.w0`.
- Memory edits: none are needed.

## Acceptance

- Unless `bob-cli-sz` was already closed, `bob-cli-sz.2` carries the USER DECISION note.
  `bob-cli-sz` carries its pointer note.
- No `ha.w0` member, monitor, or workspace was stopped or released.
- With `mac_ci_rule` on, one of these holds:
  - the `AGENTS.md` paragraph is on bob-mac-capture `master`, and its exact-SHA run was
    watched to green or fails only steps that fail at its parent;
  - a task bead carries the paragraph and its timing condition.
