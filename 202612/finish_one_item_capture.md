---
tier: tale
size: small
title: Finish and land one-item capture
goal:
  Control-G Return refuses when sending an agent task early would change today's
  Pomodoros, the last two untested exits have tests, and epic bob-cli-1ar.1 and task
  bob-cli-1ar are closed.
proposed_by: bbugyi200.apollo.bob-cli-1ar.1.land
proposed_with: claude/opus
bead: bob-cli-1ar.1
create_time: 2026-12-31 06:56:27
status: wip
---

- **PARENT:**
  [202612/capture_one_item.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_one_item.md)
- **BEAD:**
  [bob-cli-1ar.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-1ar/bob-cli-1ar.1.md)

# Plan: Finish and land one-item capture

Epic `bob-cli-1ar.1` (`plan:202612/capture_one_item.md`) is built, pushed and works as
planned. The landing review found one bug, two missing tests and one stale sentence.
This tale fixes them and closes the epic. All follow-ups are already triaged on the epic
bead.

## The bug

`bob capture-split` lets an agent task leave ahead of a change to today's ledger. For
this day and draft it answers OK for item 2:

```text
## Pomodoros
- [*] (09:30 - 10:30) — WORK
- [ ] () — FIX
```

```text
=fix

@work^ship Ship it %o:agent        ← caret, `work` is a FIX note
```

- **Whole draft:** `=fix` starts the FIX session, and the agent link goes under the next
  untimed FIX.
- **Agent task first:** the link goes under the untimed FIX, then `=fix` starts that
  session with the link inside it.

`decisions:agent-tasks-land-in-today` says an automatic link never goes into a running
session. `src/native/capture_split/reach.rs` treats a tag as never touching Pomodoros,
so the order check misses it.

## Changes in bob-cli

1. **`src/native/capture_split/reach.rs`.** Record on `Reach` whether the item tags a
   task `#agent`. Mirror `agent_needs::tags_agent`, which reads the strict parse: the
   tag can be typed in the body or a child bullet (`task_todos::is_tagged`), or be a
   `SpanKind::TaskTag` span that spells `agent` in any case.
2. **The rule in `order`.** Refuse when either item is an agent item and the other may
   touch Pomodoros. Reuse the message `both may change today's Pomodoros`. Two agent
   items do not refuse each other: only the order of their links differs, which
   `docs/capture.md` already says can happen, and refusing would block the common draft
   with several agent tasks.
3. **Tests.** In `src/native/capture_split/tests.rs`, cover both refusals: the caret on
   an agent item below `=fix`, and the caret on `=fix` below an agent item. Use
   `%o:agent` and a typed `#agent`, on a new and on an existing task
   (`@work+ship %o:agent`). These still split: the upper item of either pair, since it
   runs first anyway, two agent items, and an agent item beside plain text. In
   `tests/cli/capture/agent_links.rs`, whose vault has FIX Pomodoros and runs without an
   agent name, add the day and draft above: the split exits 1 with `split_order`, and
   the whole draft keeps the link out of the running session.
4. **`docs/capture.md`**, the `split_order` row: say that a task tagged `#agent` counts,
   because its link goes into today's note.
5. **`docs/develop/capture-performance.md`**, "Splitting off one capture": the panel
   asks for a split when you press Ctrl-G, not Ctrl-G Return, and never while you type.

The command stays additive and its JSON does not change, so `GRAMMAR_REVISION` and the
schema version stay as they are. Splits run once per gesture
(`decisions:capture-keystrokes-have-latency-budgets`), so no keystroke benchmark is
needed. `decisions:one-item-leaves-through-bobs-split` already covers this refusal, so
no memory note changes.

## Changes in bob-mac-capture

Tests only. Open the repo with `/sase_repo` and read its `AGENTS.md` first. Add both to
`Tests/BobMacCaptureTests/CaptureOneItemHostedTests.swift`:

1. **Restart waits for the write.** Start from `writeInFlight()`. Give an `AppDelegate`
   the hosted model and an `AppRelauncher` whose `spawn` and `terminate` only record
   calls, as in `AppRelauncherTests`. Send `restartApp` through its selector. Nothing
   spawns while the write is held. After `release("write")`, it spawns once and then
   terminates once. `stashDraftForTermination()` then stashes only
   `Fix one\n\nFix three`, and Bob wrote `Fix two` once.
2. **A saved template keeps its link while rows remain.** Send one row of a `%t` draft
   whose `templateOrigin` is set. The rest still has the template lines, the other rows
   and the same `templateOrigin`. `applyParse` clears the link when a parse has no
   `template`, so `one_item` in `Tests/Fixtures/fake-bob` must answer `parse` and
   `split` for a `%t` draft the way real `bob` does. Copy the shapes from real
   `bob capture-parse` and `bob capture-split` output.

If either test finds a bug, fix it here.

## Checks

- bob-cli: `sase tool run check` and `just docs-check`. On apollo, set
  `RUST_TEST_THREADS=8` if `september_shaped_vault_finishes_fast` (`bob-cli-gz`) fails.
- bob-mac-capture: `just portable-check` on Linux, then `Scripts/macos-ci-check` through
  `/sase_monitor`. It must pass on the final files before the closeout. Do not build on
  `hypnos`.
- Do not wait for a push or for `Scripts/macos-ci-check --landed` before the closeout.
  If a later turn runs after the push, run `--landed` there.

## Closeout

Do this in the same turn as the final code, once the checks above pass.

1. Run `sase bead epic-symbols bob-cli-1ar.1`. It listed nothing at review. Resolve or
   re-key anything it lists now.
2. Record the return for the parent task before closing the epic. The three listed
   commits are already on `origin/master`:

   ```bash
   sase bead return bob-cli-1ar -o done \
     -s 'Ctrl-G Return captures only the item at the caret and keeps the rest of the draft open' \
     -v 'After just install-all, type 3 items with the last one ending in @+. Put the caret in item 2 and press Ctrl-G, then Return. Item 2 is captured with a notification, 2 stay open, and Cmd-Z does not bring it back.' \
     -e 18778a709e5e5302ff134d30138d1001eee62411 \
     -e https://github.com/bobs-org/bob-mac-capture/commit/0da1bdfd9542bd92aaa60972ece6c981ea8eb41e \
     -e https://github.com/bobs-org/bob-mac-capture/commit/aff4a3d8d51b94e75df18944a879bee1a9e49a01
   ```

3. Close the epic:
   `sase bead close bob-cli-1ar.1 --note "<what the landing review and this tale verified, and the outcome of each follow-up from the LAND TRIAGE note>"`.
   Never use `--force`.
4. Run `just symvision` if the recipe exists. bob-cli had none at review.
5. Set `status: done` in the frontmatter of the epic's plan file, the PLAN path that
   `sase bead read bob-cli-1ar.1` shows (`202612/capture_one_item.md` in the plans
   sidecar).
6. Read `bob-cli-1ar`. If closing the epic did not close it, check that its request is
   met (the item leaves the panel, a notification is sent, the other items stay
   editable), then run `sase bead close bob-cli-1ar --note "<what you verified>"`. It
   has no parent bead, so stop there.
