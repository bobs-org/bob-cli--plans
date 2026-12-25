---
tier: tale
size: medium
title: Stop gate answers from hanging in Obsidian
goal:
  Find the gate quickly, show that the answer is being sent, and tell you when SASE
  confirms it.
decisions:
  after_answer:
    ask: What should the Agent Card do when the gateway confirms your answer?
    choices:
      close: The window goes away and a short notice appears
      stay: The window waits, locked, until the task's note updates
    default: close
    why:
      Nothing is left to do in the window, and closing it is the clearest sign that the
      answer worked
    answer: close
proposed_by: bbugyi200.apollo.bob-cli-15y--review
proposed_with: codex/gpt-6.3-astra
bead: bob-cli-15y
decided_by: reviewer
decided_via: tui
create_time: 2026-12-24 20:35:33
status: wip
---

- **BEAD:**
  [bob-cli-15y](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-15y/README.md)

# Plan: Stop gate answers from hanging in Obsidian

## What went wrong

Your approval in the screenshot did go through. SASE recorded it, with your one changed
decision, and started the coder. The window never made that clear.

| Time (Dec 24, EST) | What happened                                                              |
| ------------------ | -------------------------------------------------------------------------- |
| 13:31:19           | apollo's gateway receives the approval. The buttons fade.                  |
| 13:32:43           | SASE accepts it, 84 seconds after the request arrived.                     |
| 13:32:54           | The answer is recorded.                                                    |
| 13:33:22           | The coder is launched.                                                     |
| 13:33:24           | The gateway replies. The window says "Answered. Waiting for harvest."      |
| 13:34 to 13:36     | The agent's note moves on to queued, then running. The window stays as is. |

Two bugs made the window look stuck.

1. **SASE is slow to accept an answer.** To find one notification, it builds a row for
   every stored notification, and each row reads the pending-action file again. apollo
   has 2,097 notifications. Sharing one read cut a 40-row sample from 1,985 ms to 10 ms
   with the same states. Building all 2,097 rows that way took 728 ms.
2. **The window never unlocks.** The Agent Card only watches its note when ordinary card
   actions are on. Even then, only Accept, Drop and Request changes ask it to refresh.
   After a gateway answer, "Waiting for harvest" stays until you close the window, even
   when the note has moved on.

The pressed button also keeps its old text while it waits, so it looks dead.

## What changes for Bryan

- The button you press in the reader says **Sending…** at once. On the card itself, the
  buttons already give way to **Answering…**.
- The long lookup goes away. The reply can still take tens of seconds. In this run, 41
  seconds passed between acceptance and the reply, including the coder launch. After 10
  seconds the window reminds you that you can close it.
- When the gateway confirms your answer, a notice says "Answered bob-cli-15x. Its task
  updates in a few minutes." The window closes by default. You can choose to keep it
  open.
- If SASE refuses the answer, the window stays open with your decisions and feedback.
- "Waiting for harvest" is gone from the card, the reader, and the notices.

## Part 1: make SASE accept answers quickly (`sase` repo)

Open the repo with `/sase_repo` (`sase repo open sase`). Read its `AGENTS.md` and its
`lint_and_test.md` note first. Change only how the Python bridge reads the data in
`src/sase/integrations/_mobile_notification_snapshot.py`.

- `resolve_mobile_notification_detail` finds the notification by its exact ID in
  `read_current_notification_snapshot(include_dismissed=True)` and builds only that row.
  Dismissed and silent rows must still be found.
- After filtering and limiting the list, `read_mobile_notification_snapshot` reads the
  pending-action store once with `read_pending_action_store(include_legacy=True)` and
  passes it to every row. Skip the read for an empty list.
- `_bridge_row` takes an optional `store` and hands it to
  `action_state_for_notification`. A call without it works as before, because a test
  uses it that way.

Question answers use the same lookup. Leave prefix resolution, gate checks and
settlement alone. The gateway's detail GET reads the stores in Rust separately.

Add tests in `tests/mobile_notifications_bridge_reads.py` and import them in
`tests/test_mobile_notifications_bridge.py`, including its `__all__`, so pytest collects
them. Count calls in the tests.

- With several notifications, a detail lookup builds one row and reads the store at most
  once.
- A snapshot of several rows reads the store once, including legacy entries. Count the
  underlying load so a read inside `action_state_for_notification` counts too.
- A lookup still finds dismissed and silent rows, and returns `None` for an unknown ID.
- Row states match the old ones for available, already handled, and stale gates.

Run `sase tool run check` in the SASE repo. Time a detail lookup on a similar-sized
fixture in an isolated `SASE_HOME` under `$TMPDIR`. The current snapshot can expire
snoozes, so keep it off the live inbox. Never answer or cancel a real gate to test this.

## Part 2: make the window tell the truth (`bob-plugins` repo)

Open the repo with `/sase_repo`. Edit the `bob-ledger-tools` source fragments, never
`main.js`. `271l` is at 940 of 1,000 lines, so put new code in the gateway fragments.

**Show that the answer is being sent.** In `AgentPlanPanel` (`271mb`), remember which
option is being sent, including feedback by Cmd+Enter or Ctrl+Enter. Only its button
reads "Sending…". Restore the label, including the changed decision count, and clear
`aria-busy` when the request ends. Today `answer()` returns early on success with
`sending` still true. Keep a confirmed panel locked separately.

**Wait for confirmation.** Only a successful POST confirms this submission. A detail GET
can say `already_handled` because another device answered, the gate was cancelled or the
notification was dismissed. It has no key tying it to this POST. A conflict can take
longer than five seconds to arrive.

- In `agentGatewaySubmitAnswer` (`271m`), keep one POST, the double-tap lock and the
  three-minute timeout. Do not poll or resend. Keep the ten-second reminder.
- Keep the single detail check in `agentGatewayCheckAnswer` if the reply is lost. Today
  it turns `already_answered` into success. Return that locked view with `ok: false`
  instead. If the same gate and version are still open, keep the draft and allow a
  manual retry. Keep the existing checks for changed or missing gates.
- On `409 conflict_already_handled` or a handled detail, keep the window open. Say
  "Already handled" without claiming whose answer won. If the reply was lost, say "SASE
  didn't confirm your answer" even if the window was closed.

**After a confirmed answer.** Plans, questions and other gates all use
`agentGatewaySend`. Clear the slow timer, the sending flags and the sent draft. Merge
the two success notices into one. Show it once and return `true` even if you closed the
window while sending.

> [!decision] after_answer = close If still open, call `this.close()` on the card that
> sent the answer. The reader shares that window. `onClose` drops the reader, removes
> the listener and invalidates late loads. It shows no notice. Never close a newer card.

> [!decision] after_answer = stay If still open, paint the locked `answered` view. Keep
> the plan readable and follow the note as below.

On failure after a manual close, keep the existing recovery of unsent feedback. Give one
notice without quoting the feedback.

**Follow the note.** Both choices need this because you can reopen a card before its
note updates. When the desktop gateway section mounts, call `agentCardWatchMetadata`
even if `agent_card.actions` is off. Reuse the existing listener in `271l`. Keep its
ordinary action handling intact.

- Check the cache on changes to this note and immediately after painting `answered` or
  `already_answered`, in case the note changed while the request was running.
- Act only on an open card still showing that gate in one of those two states. Ignore
  missing or damaged cache entries, sends in progress and editable forms.
- Compare the note's `gate_id` with `model.gateId` (the notification ID). The ready
  view's `gateId` can be a different request ID, and the locked views have no ID. While
  the note still says `needs_you` for the same ID, leave the card alone.
- When the state moves on or the gate changes, call `agentCardRefreshFromCache` once.
  Invalidate old loads with `gateRequestSeq` and clear the old `gateView` so late
  results cannot repaint it. When the run moves on, keep an open reader's text and
  scroll position with its answers locked. If a new gate takes its place, never put its
  buttons beside the old plan.

**Wording.** Replace "Waiting for harvest." in the answered view, both already-handled
views (`142o`) and the notices. Use "Its task updates in a few minutes." on
confirmation. A notice may name the run, as the card does, but never include plan text.

### Tests

Extend the existing gateway, plan, panel, reader and card tests in `scripts/`.

- Check "Sending…" and the lock for clicks and keyboard feedback. A refusal restores the
  label, decisions and feedback. A slow answer shows the reminder and sends once.
- Delay a handled 409 past five seconds. It must never show success or close the card.
  Update the lost-reply tests in `test-ledger-tools-agent-plan.cjs`. Check one GET, no
  false success on handled or dismissed, and retry only on the same open version.
- Test the chosen behavior on confirmation, including one notice, no stuck busy state
  and no draft on reopen. With close, assert that the modal and reader are gone. With
  stay, assert that the plan stays readable with its answers locked.
- Close manually during a send, then open another card. A late success or refusal gives
  one notice, leaves the new card alone and retains only unsent feedback.
- With gateway answers on and ordinary actions off, reopen a handled gate. Use different
  notification and request IDs. An unchanged gate causes no refresh. A new state or gate
  refreshes once, even if the change came before the reply.

Run `npm ci`, `npm run build`, `npm test`, `npm run validate` and `npm run docs:check`.
Keep the existing bundle limit.

Update both feedback and slow approval in `scripts/obsidian-agent-plan-e2e.cjs`. For
slow approval the stub marks the gate handled immediately and replies after 15 seconds.
Check that the reader stays locked until the reply. With close, wait for the modal to
disappear and handle a null `LOOK` result. With stay, check the final status. Run it
after building if Obsidian is available on the host. Otherwise say so in the bead.

## Docs

- In `docs/agent-chips.md`, replace the old wording and explain what happens on
  confirmation, conflict and a lost reply. Keep the section within the word limit.
- In `docs/agent-plan-reader.md`, add one line on what happens after you answer.

## Decisions that govern this plan

- Under `decisions:agent-walk-counts-waiting-tasks`, the agent walk never answers or
  advances by itself. Closing the window moves no walk.
- Under `decisions:servers-queue-note-writes`, the note changes only through its normal
  path. The plugin still writes nothing to the vault.
- In SASE, `decisions:rust-core-required` keeps store behavior in Rust. The bridge
  reuses the existing reads. Follow `decisions:guarded-recipes` for the check and
  `decisions:host-owned-completion` for commits.

## Not in this plan

- Making SASE reply before it launches the next agent.
- Speeding up the agent note's own update, which takes a few minutes.

## Delivery

1. Implement and verify both parts. Neither depends on the other being deployed first.
2. Run `bob plugins sync` after Part 2, and follow the repo's rules if it refuses.
3. Record `sase bead return bob-cli-15y` before closing the bead. Give the verification
   steps and available evidence. If the host has yet to create the commits and there is
   no other evidence to link, use `-n` to explain why.

## After it lands: steps for Bryan

1. Update SASE on apollo and athena as usual. The gateway needs no extra restart,
   because it starts a fresh `sase` for each answer.
2. When the vault has synced to the Mac, reload Obsidian.
3. When you next answer a plan in the reader, look for "Sending…" right away. On
   confirmation you should see one notice. The window should close by default or, if you
   chose to keep it open, follow the note when it updates.
