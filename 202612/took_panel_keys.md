---
tier: tale
title: Restore keyboard control of the Took Panel in Obsidian
goal:
  Make h, l and duration digits work without a click through every card redraw, and
  define the Took Panel for both Obsidian and Mac Capture.
size: medium
decisions:
  memory_took_panel:
    ask: Add the Took Panel glossary strand covering both clients?
    memory:
      - glossary:took-panel
    default: true
    requested:
      Can you help me complete the work associated with the ^fix-h-l-and-nums task in
      the ~/bob/bob.md file?
    answer: true
proposed_by: bbugyi200.apollo.jz
proposed_with: codex/gpt-6.3-astra
decided_by: reviewer
decided_via: tui
create_time: 2026-12-18 21:19:30
status: wip
---

# Restore keyboard control of the Took Panel in Obsidian

For `bob.md#^fix-h-l-and-nums`, make the first keystroke work without a click and keep
the keyboard working through offer arrival, selection changes and warnings. The duration
keys already exist. Restore their delivery and keep the meaning of each key.

## Evidence and scope

In the attached `vid/20261218_205729.mp4`, desktop Obsidian opens “How long did it
take?” with Ctrl+Enter from the daily ledger. The ready card stays at ① 5m and `x=fix1`
after `l`, `l`, `2`. Clicking ② changes it to 10m and `x=fix2`. Reproduce on a clean
offer where those keys should highlight 10m, highlight 15m, then accept the 10m answer
exactly once.

Use `/sase_repo` to open `bob-plugins` and read its `AGENTS.md`. Work in that checkout
for the plugin and its reference. The only planned bob-cli change is the approved
glossary work below. One agent can implement and verify the fix together.

- In `plugins/bob-ledger-tools/src/249zd-plugin-took-card-api.js`, `api.took.open` opens
  a provisional `TookCardModal` and then accepts a resolved or promised offer. In
  `249zc-plugin-took-card-modal.js`, the ordinary key listener lives on `contentEl`.
  `acceptOffer` replaces the initially focused slot and keycaps. Clicks and warning
  renders also replace controls. In the existing modal harness, focus falls to BODY on
  offer arrival, all three keys miss the listener, and refocusing a keycap restores
  movement. Direct `handleKey` tests bypass this failure.
- Follow `decisions:closing-a-planned-task-asks-how-long-it-took` and
  `decisions:q-and-ctrl-bracket-mirror-esc`. Use the existing Mac
  `CaptureTookKeyMapper`, `CaptureTookSelectionState` and hosted panel tests as the
  reference for movement, digits and deliberate confirmation. The reported failure is in
  Obsidian. Leave Swift and the CLI/JSON contract unchanged per
  `decisions:mac-capture-is-a-thin-client`.
- Keep Bob's `past_record` answers opaque. Preserve the cycler's eligibility,
  early-answer validation, cancellation, guarded `-T` settle and take-back paths.
  `decisions:took-record-carries-only-closed-task-links` and
  `decisions:consumption-keeps-notes-and-recorded-time` govern link and note handling.
  No new ledger calculations, per-key subprocesses or vault writes in the modal.

## Implementation and regression coverage

1. **Reproduce through the real event path first.** Extend
   `scripts/test-ledger-tools-took-card.cjs` with a small scope double attached before
   opening, following `scripts/test-ledger-tools-bank-category-card-ui.cjs`. Use
   `scripts/modal-harness.cjs` to open the card, resolve an initially pending offer, and
   send keys through the registered scope and normal event propagation from the actual
   focused element. Its `pressKey` helper redirects outside focus to `contentEl`, so
   explicitly cover a body or underlying editor target. Include a resolved offer and a
   clean ② fixture (the existing sample's ② is a trim). Demonstrate failure on the
   current bundle. Keep assertions on rendered state and the result, beyond checking
   registration.
2. **Route keys once for the modal's lifetime.** In `249zc-plugin-took-card-modal.js`,
   follow the modal scope pattern in `247-plugin-bank-category-card-ui.js`. Register one
   `this.scope.register(null, null, …)` on open, delegate to a single synchronous
   handled/pass-through dispatcher, consume handled events and return `false` to
   Obsidian. Keep a removable DOM fallback when scope registration is unavailable. Avoid
   parallel raw-input and content handlers processing the same event. Release
   registrations on every close, including native Escape and dismissal. Preserve the
   one-shot result and ignore late offers. Keep unbound keys, unrelated modified
   shortcuts and IME composition out of the action path. Use only modal-local listeners.
3. **Keep focus and state coherent.** After replacing a focused control, restore focus
   to the live selection, with the selected radio visible, checked and tabbable.
   Consolidate redundant renders so nothing replaces the node just focused. Preserve raw
   input focus, caret and text when the offer arrives. Keep intentional provisional
   duration movement when still available, otherwise use Bob's default. If Enter
   precedes the offer, send the highlighted digit through the existing early-digit
   handoff for validation (initially `1`). Keep clicks as highlights and keep the
   message, live announcement, manual token and ribbon in sync with the chosen slot and
   duration.
4. **Protect confirmation.** Reuse the existing offer lookup and dirty-window predicate
   in `249zb-plugin-took-card-model.js`. A clean `1`–`9` immediately returns that
   option's answer in the current slot. A trim or annotated gap first explains the
   consequence and requires a deliberate second press of the same digit. Neither a held
   key, duplicate dispatch nor Enter may complete an armed digit. For a trim or noted
   gap first selected via movement, Enter should warn before accepting a second
   deliberate confirmation, as in Mac Capture. Clear stale confirmation on selection,
   slot or edit changes. Refused or missing answers stay open with feedback. Keep the
   raw editor's native typing and route raw Enter through validation once.
5. **Explain the controls.** In `bob-plugins/docs/task-status-cycler.md` under
   “Recording time with the Took card”, distinguish highlighting via `h`/`l` or arrows
   from accepting via Enter or a digit. Mention the confirmation rule. Keep the footer
   concise and consistent with the numbered buttons.

## Took Panel glossary

The task's explicit checklist item reads “As a part of this change we should add an
excellent new glossary memory strand for the term "took panel." Make it clear in that
term's definition that this panel is shown in Obsidian and in the capture panel.”

> [!decision] memory_took_panel = yes Use `/sase_memory_write` for the new project
> strand `sase/memory/glossary/took-panel.md` with keyword **Took Panel** and alias
> **Took card**. Use the glossary web's strand format. Suggested body follows.

> The **Took Panel** is Bob’s “How long did it take?” prompt before an eligible task
> closes. It appears in **desktop Obsidian** after Ctrl+Enter on the task or its planned
> [[task-link]], and inside **Bob Mac Capture’s [[capture-panel]]** after Return on a
> `!note:id` close. It asks where to record work already done. The usual case is one
> task with a single dedicated link under an open `()` [[pomodoro]] today and no running
> timer.
>
> Choose a time slot and duration from Bob’s offer. Enter accepts the highlighted choice
> (initially five minutes ending now). `h` and `l` move the highlight. A clean `2`
> accepts ten minutes immediately. A trim or annotated gap asks for confirmation. `0`
> completes the task without recording a session. Canceling leaves the task open. See
> [[decisions:closing-a-planned-task-asks-how-long-it-took]].

With that decision accepted, run `sase memory init` to regenerate the roster and
instruction files. Verify the canonical name and alias resolve via
`sase memory read glossary:took-panel -d 0 -r "Verify Took Panel definition"` and a read
of `glossary:Took card`. Check the generated diff for unrelated changes.

## Verification and delivery

- In `bob-plugins`, run `npm ci` after checkout and `npm run build` after source edits.
  Commit the generated `plugins/bob-ledger-tools/main.js` with its fragment. Keep
  fragments under the repository's 1,000-line limit. Run
  `node --test --require ./scripts/hermetic-bob-env.cjs scripts/test-ledger-tools-took-*.cjs scripts/test-task-status-cycler-took-*.cjs`.
- Cover `l l 2` without a mouse, `h` and arrow reversal, 1/9 bounds, slot cycling with
  Tab/Shift-Tab, `~` and up/down, clicking then pressing keys, clean digits 1–9,
  highlighted Enter and `0`. Assert no result during navigation, no leakage to the
  editor and exactly one result on acceptance. Test trim, annotated gap, refusal, repeat
  events and disarming. Verify `=` lets `h`, `l`, digits and `q` type, validation errors
  allow retry, and Escape, Ctrl+[ and non-text `q` cancel without a write. Include
  teardown, late offers and the fallback path.
- Run `npm run build:check`, `npm run validate`, `npm run docs:check` and `npm test` in
  the plugin repo, plus `just docs-check` in bob-cli for the mounted docs. Where a real
  Obsidian runner is available, replay the clip's keys in an isolated fixture vault with
  a delayed clean offer and verify one ten-minute answer. Report any unavailable live
  check separately from automated results.
- Deploy the verified plugin with `bob plugins sync` from the linked checkout. Follow
  its protected-deploy instructions if sync refuses. Leave the original vault task and
  recording untouched.
