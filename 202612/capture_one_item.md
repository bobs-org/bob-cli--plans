---
tier: epic
title: Capture just the item at the caret with Ctrl-G Return
goal: 'In a bulk draft, Ctrl-G then Return captures only the item under the caret,
  sends the usual notification, and leaves the panel open on the other items, ready
  to edit. No text is ever lost and no other item changes meaning.

  '
decisions:
  record_decision:
    ask: Record why Bob splits and the panel submits one item through its normal path?
    default: false
    memory:
    - decisions:one-item-leaves-through-bobs-split
    answer: true
  mark_thin_client:
    ask: If the new record is approved, mark the thin-client record superseded in
      part?
    default: true
    memory:
    - decisions:mac-capture-is-a-thin-client
    corrects: and the panel hides only after `bob` reports success for the whole draft.
    answer: true
  fix_glossary_terms:
    ask: Correct three glossary entries that say the panel always submits the whole
      draft and then hides?
    default: true
    memory:
    - glossary:bulk-capture
    - glossary:capture
    - glossary:capture-panel
    corrects: which submits the whole draft as exactly one `bob capture` call and
      hides only
    answer: true
phases:
- id: split-command
  title: bob capture-split takes one item off a draft
  depends_on: []
  size: medium
  description: 'split-command: add the read-only bob capture-split command, which
    finds the item at a byte offset, returns that item and the remaining draft as
    two standalone drafts, and refuses when either would change meaning.'
- id: held-draft
  title: Split client and lossless draft recovery
  depends_on:
  - split-command
  size: medium
  description: 'held-draft: in bob-mac-capture, add the split client and a testable
    held draft that can rejoin edits safely or preserve both parts through stash and
    restore.'
- id: one-item-submit
  title: Ctrl-G Return submits one item and keeps the rest
  depends_on:
  - held-draft
  size: medium
  description: 'one-item-submit: in bob-mac-capture, route Ctrl-G Return through bob
    capture-split and the existing submit path, hold the other items safely, and restore
    them on success, cancel, hide, stash, and quit.'
- id: spotlight
  title: Spotlight, steady hand-off, and the waiting row
  depends_on:
  - one-item-submit
  size: medium
  description: 'spotlight: in bob-mac-capture, light the aimed item and dim the others,
    hold the picture steady while one item is sent, show the waiting row when Bob
    asks something, and add the Edit menu item and docs.'
- id: record-and-prove
  title: Memory, guides, and an end-to-end check
  depends_on:
  - spotlight
  size: small
  description: 'record-and-prove: apply the accepted memory changes, update the bob-cli
    guides, and prove split-then-capture against the real bob and the Mac app.'
proposed_by: bbugyi200.apollo.bob-cli-1ar--review
proposed_with: codex/gpt-6.3-astra
parent_bead: bob-cli-1ar
decided_by: reviewer
decided_via: tui
create_time: 2026-12-30 01:31:16
status: done
bead_id: bob-cli-1ar.1
---

- **PROMPT:** [prompts/202612/capture_one_item.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/capture_one_item.md)
- **BEAD:** [bob-cli-1ar.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-1ar/bob-cli-1ar.1.md)

# Plan: Capture just the item at the caret with Ctrl-G Return

This epic delivers task bead `bob-cli-1ar`. Its land agent must run
`sase bead return bob-cli-1ar …` (outcome, how Bryan checks it, commit SHA) before
closing this epic.

## What Bryan sees

A bulk draft with the caret in the second item:

```text
Buy milk @errands
                                     ← dim
Call the bank about the wire @cash %p1
- ask for the reference number       ← full ink: this one
                                     ← dim
Fix the bike @+
```

1. **Ctrl-G aims.** The item at the caret keeps its full colour and the others dim. The
   footer reads
   `⌃G · ⏎ capture 2 of 3 · U toggle line case · S insert snippet · T new snippet · esc cancel`.
2. **Return sends it.** The picture holds still while the footer says
   `Capturing 2 of 3…`. Then that item is gone, the others return to full colour, the
   normal capture notification appears, and the footer adds `· 2 left`. The caret is at
   the end of the item that took its place, or of the one above if it was last. Typing
   continues at once.
3. **Pressing Ctrl-G Return again sends the next one.** With one item, the normal submit
   and close rules apply.
4. **If Bob needs an answer** (a Pull-In card, a Took card, an override to review, an
   error to fix), the item stays alone in the editor with a row beneath it:
   `▤ 2 more waiting · Buy milk · Fix the bike            esc  Back to all`. Every
   existing card works there as it does for any single capture. Return finishes it and
   the others come back. Escape or Ctrl-[ backs out one layer at a time.
5. **If the item can't go alone,** nothing moves and the footer says why, for example
   `“Fix the bike” waits on this one (&-). Capture both together.`

An unrelated unfinished neighbour, like `Fix the bike @+` above, never blocks the send.

## Design

**Bob splits; the panel presents.** Finding an item, keeping `@@route`, a list header or
a `%t` template with it, and knowing whether the pieces still mean the same are grammar.
`decisions:mac-capture-is-a-thin-client` keeps grammar in bob, so a new read-only
command does it.

**The item borrows the whole submit path.** The panel swaps the draft for the one-item
draft, submits it normally, then puts the rest back. Parse, preview, guards, and every
card therefore run unchanged on an ordinary single-item draft. Two alternatives lost:

- _Capture a filtered item from the full draft_ (`bob capture --item 2`). The submit
  path checks the whole draft at each step, so an unfinished neighbour would block the
  item, and each of those checks would need its own exception. An older bob would also
  file the unknown flag as task text.
- _A separate quick path that skips the editor._ It would have to repeat the rules for
  when to ask, and a card added later could be skipped silently.

**The panel holds the original draft** until it knows what Bob wrote. Only confirmed
success removes the sent item.

Other governing decisions include `decisions:capture-keystrokes-have-latency-budgets`
(one split per gesture, none per edit), `decisions:same-capture-dependencies`,
`decisions:q-and-ctrl-bracket-mirror-esc`,
`decisions:capture-type-expansion-types-the-lead`,
`decisions:similar-tasks-are-a-settled-heads-up` and
`decisions:bob-cli-releases-ride-a-daily-train`.

Run checks through `sase tool run check` and `just docs-check` for docs. Each Mac phase
follows its `AGENTS.md` for compilation and scratch checks. Through `/sase_monitor` run
`Scripts/macos-ci-check` before landing and `Scripts/macos-ci-check --landed` after
every push. Verify both before closing the phase.

## Phase split-command: `bob capture-split` takes one item off a draft

Repository: bob-cli. Read `cli_rules.md` and `docs.md` memory first.

### Command

`bob capture-split -c BYTE [-b DIR] [-f human|json] [-h] [TEXT…]`, with TEXT or stdin
handled like `bob capture-parse`. It never writes the vault or reads the clipboard. It
builds the same parse policies as `capture-parse`; share that code rather than copy it.

Success, exit 0 (a new sibling command, so `GRAMMAR_REVISION` stays as it is):

```json
{
  "ok": true,
  "schema_version": 1,
  "grammar": 65,
  "count": 3,
  "item": {
    "index": 2,
    "range": { "start": 19, "end": 88 },
    "context": 0,
    "text": "Call the bank about the wire @cash %p1\n- ask for the reference number",
    "cursor": 14
  },
  "rest": { "text": "Buy milk @errands\n\nFix the bike @+", "cursor": 34, "count": 2 }
}
```

- Indices are one-based. Offsets are zero-based UTF-8 bytes, ranges half-open. Reject
  out-of-bounds or mid-codepoint cursors. Clamp a separator caret to the chosen item.
- In bulk, `item.text` is `context` bytes of lead lines then exactly `input[range]`.
  Each cursor is relative to its returned text. With one item, pass the input and caret
  through untouched with `rest: null`. This takes precedence over header rules.

Refusal, exit 1:
`{"ok": false, …, "count", "item": {index, range} | null, "code", "message"}`. Messages
are short sentences the footer can show as they are.

Human output prints `Item 2 of 3`, the item, `Rest`, and the rest, coloured on a
terminal.

### Which item

- The item whose text holds the caret. Between operators (`+2 x`) or template values on
  one line, the left one. At the next token's start, that token.
- On a blank line, the item above, or the first item when there is none.
- Refuse `split_no_item` on shared headers, template definitions and declaration-only
  `@@` lines, even inside an item's range. A lone `@file` parsed as `note_pull` is an
  item.

### Making the two drafts

| Shape                                      | One-item draft gets      | Rest                                                                                            |
| ------------------------------------------ | ------------------------ | ----------------------------------------------------------------------------------------------- |
| Blank-line item                            | Its own lines            | Its lines go, plus one blank run, so spacing stays as typed                                     |
| `@@route` declared outside the item        | A leading `@@route` line | Declaration stays                                                                               |
| `@@route` declared inside the item's lines | Its own lines            | A leading `@@route` line is added                                                               |
| List under `@file` / `@file#section`       | The header line          | The header goes too when its list is now empty                                                  |
| URL list, `+2 x` chain                     | The URL line or operator | The rest of the block or line                                                                   |
| `%t` template row                          | The template lines       | Template and other rows. Count rows only; `items[0]` of a template parse is the template itself |

Everything else in the rest stays byte-identical, including CRLF line endings and
Unicode. SASE fences and multi-target runs travel whole. Count source items, even when
one run yields several strict results. `rest.cursor` is the end of the next surviving
item, else the previous one.

### Refusals

- `split_linked`: a draft-local reference (`&-`, `&^id`, and the `*`, `~`, `~~` forms)
  joins this item to another, in either direction. Include explicit references to tasks
  created in this draft (`Build @work^build` then `Deploy &work:build`). Name the other
  item.
- `split_order`: sending this item first moves a change ahead of a read or vice versa.
  Check both directions for today's Pomodoros, including links, toggles, pulls, `%n`,
  session operators and suffixes. Moving a link before `x2` can change which task
  closes. Refuse members of one `x=` run too. Match kinds exhaustively and treat
  uncertainty as a possible change, even if an unfinished neighbour prevents a strict
  parse.
- `split_not_exact`: the proof fails or the chosen slice overlaps another item (e.g.
  `x =` with a child log under `x` spans the `=` too).

### Proof

After building both drafts, parse them again and compare with the original, mapping byte
offsets back through the kept slices:

- Require exactly one selected item and every survivor in order. Compare wire items,
  spans and diagnostics via `wire_item` and the parse result (`parse_items` omits
  ordinary singletons). Normalize only line, item, template row and list numbering.
  Remap `resolved_item` to its original target and require the same binding.
- When the original passes the strict parser, compare strict items too, including each
  expanded template row and target-run member.

For example, `@bob^prj` changes from `task` to `task_goto` when left alone. Refuse that
change on either side. Allow unchanged unfinished items.

### Wiring, docs, tests

- Register it the way `capture-draft` is registered: `src/native.rs`, `src/runner.rs`,
  completion kinds and tree, `mkdocs.yml`, help tests and fixtures. It takes free text,
  so it also needs a `capture_flag_guard` spec.
- Add a `docs/capture.md` contract section, a `docs/reference/json-capture.md` entry,
  and `just docs-gen` output.
- Unit tests for every table row and refusal, CRLF, Unicode, nested bullets, SASE fences
  with blank lines, `@@` between an item's own lines, quoted template values, an
  unfinished neighbour, and an unfinished item.
- A property test over mixed drafts and every caret position: putting the item back
  gives the original bytes, and each success passes the proof.
- In matching temporary vaults with fixed `BOB_NOW`, compare a whole capture with
  sending the first item then the rest. Avoid random dates (`item_roll_seed` depends on
  position even with a fixed seed). Use explicit `%s2` for priority fixtures.
- Run `scripts/dev/bench_capture` before and after to show the keystroke lanes did not
  move, and record the split's own cost in `docs/develop/capture-performance.md`.

## Phase held-draft: split client and lossless draft recovery

Repository: bob-mac-capture. Build and test this before binding any key.

- Add `BobProcessClient.captureSplit` on a separate `split` lane. Decode refusals on
  exit 1 and detect older bob as `captureRelated` does. Send exact UTF-8 via stdin
  (macOS can decompose argv, see `argumentKeepsItsBytes`). Preserve the same bytes
  through item parse, preview and write. Validate schema, counts, byte boundaries and
  the exact source slice before using a reply.
- A CaptureCore value holds original bytes, selection, template origin and split.
  Unchanged returns the original exactly. Empty returns the rest. For edits with an
  intact prefix, replace just `input[range]` with the bytes after `context`. On Back,
  split that candidate again and require the edited item and held rest byte for byte.
- Never guess at a changed prefix. A new list header can reroute later bullets and `%t`
  templates cannot nest. If rejoining is unproved, keep both parts, explain why and
  offer to fix or explicitly revert the item. Retain or stash such a pair as one
  recoverable entry, reopening it still isolated. Keep old stash entries readable.
- Test decoding, malformed replies, composed accents and emoji, rejoining an edited
  bullet, changed `@@`, list and template headers, and a pair restored at capacity one.
  Document the wire contract in `docs/protocol.md`.

## Phase one-item-submit: Ctrl-G Return submits one item and keeps the rest

Repository: bob-mac-capture.

### Keys

- `editorLeaderCommand` maps Return and keypad Enter to a new `.captureItemAtCaret`. It
  accepts Control still held from Ctrl-G, as T does. Command, Option, or Shift beep.
- On Ctrl-G with a nonempty draft, snapshot the live editor bytes and selection, convert
  the collapsed UTF-16 caret to UTF-8 and request one split. Repeats reuse it. Require a
  caret for this action and respect marked text and untouched type leads. Close
  completion without accepting a row.
- `takeEditorLeader` clears the leader before routing. Transfer the request to Return
  and consume even a stale or rejected Return. Set `heldKeyToSwallow` through repeats.
  Never fall through to whole-draft submit. Leave U, S and T alone.

### Flow

1. Return waits for that request. Guard against a competing submit and lock edits and
   repeat actions from Return through the first stop. Check gesture, live bytes,
   selection, client and vault again. On cancellation, refusal or error unlock with
   nothing sent. Show Bob's reason or `Update bob to capture one item with ⌃G ⏎`.
2. For one item call ordinary `submit`. Never nest a held draft. While isolated, check
   the current parse before sending. If edits made several items or a Go To, stop before
   bulk submit or `dispatchGoto` can discard the draft.
3. Otherwise hold the draft, install `item.text` at `item.cursor`, analyze without
   completion, then `submitAfterCurrentAnalysis`. At every swap invalidate old analysis,
   previews, rewrites and pending submits, even for identical text. Suppress the
   matching SwiftUI text and selection callbacks (`editorTextDidChange` can cancel the
   new submit).
4. A warning hidden behind the still picture is unseen. `matchingPreview.hasOverride`
   normally permits an override. Show the isolated warning and require a fresh Return
   first. Do the same if the previewed clipboard changed.
5. Release the lock on every stop, including failed or superseded analysis. A card,
   prompt, review or error leaves the item alone for the normal single-item flow.
6. On success, `completeSubmit` keeps its bookkeeping and notification, installs the
   rest at `rest.cursor`, restores `templateOrigin` while rows remain, analyzes afresh
   and adds `· N left`. Keep the panel open and focus the editor.

### Every way out

| Event while an item is alone                   | Result                                                                                                        |
| ---------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| Escape or Ctrl-[                               | Back out one layer, then rejoin and stay open. Mirror Esc with q outside text fields                          |
| Hotkey, Ctrl-Tab, window close or other hide   | Cancel pending work before dispatch, retain the full draft                                                    |
| Control-C, Quit, Restart                       | Stash all unsent text together. Respect capacity zero and warn before losing waiting text                     |
| Hide during a write                            | Keep the request and held draft locked even on reopen. Retain only the rest on success, both parts on failure |
| Timeout or lost write reply                    | Preserve both parts and warn to check the vault before retrying. Never retry automatically                    |
| Control-Return or a staged jump opens Obsidian | Panel hides and keeps the rest                                                                                |
| Discard                                        | Disabled, with help `Press Esc to bring back the other captures first`                                        |

Use one exit handler from `prepareForRetainedClose`, `prepareForDismissal` and both
stash paths, before `hasDraft` or Go To checks. After dispatch, defer rejoin, stash and
termination until the matching write settles. Cover `completeSubmit` refusals and
`failSubmit`. No hidden card or resubmit. Wait in `applicationShouldTerminate` and
before spawning the restart helper. Stash once, excluding any confirmed capture.

- **Undo.** Clear `CaptureDraftUndoManager` after each native text swap, including
  success. Undo and Redo must never resurrect the sent item.
- **Gap Note card.** While visible, keep the usual offer. Skip and the saved receipt
  return focus to the rest. **Record instead** appends `x=~HHMM ` as a new last item.
- Until spotlight lands, show `2 more waiting · esc back to all` without hiding errors.

### Tests

Update `testKeyRouterEditorLeaderFollowUps`, which expects Return to beep. Hosted
fake-bob tests cover both tables, fast and held Return, stale edits and selection, late
analysis, SwiftUI callbacks, older bob, Undo/Redo, card answers, unseen overrides,
delayed writes across hide, stash and quit, and repeated sends through the final item.
Assert one write of just the item, one notification and the caret after each success.
Update `docs/keyboard.md`, `docs/capture-panel.md` and `docs/gap-notes.md`.

## Phase spotlight: spotlight, steady hand-off, and the waiting row

Repository: bob-mac-capture.

- **Spotlight.** When the split answers while Ctrl-G is armed, dim everything outside
  `item.range` with an attribute-only paint through `CaptureEditorState`. It adds no
  undo step and never touches the text. Dimmed text stays readable in light, dark, and
  Increase Contrast. Cancelling, moving the caret, or any other key restores the
  colours. A one-item draft gets no spotlight.
- **Footer hint.** Build it from the split: `⏎ capture 2 of 3`, plain `⏎ capture` for
  one item or before the answer, and `⏎ can't send 2 of 3 alone` for a refusal. With no
  item show Bob's message. Update `CaptureEditorLeaderTests` and `docs/keyboard.md`
  together.
- **Steady hand-off.** Swapping the draft would make the panel shrink and grow within a
  fraction of a second. When Return is pressed, keep a still picture of the area above
  the footer and freeze the panel's height until the attempt settles. Then crossfade to
  the live content over about 120 ms, or switch at once with Reduce Motion. The eye line
  never moves. Hide the picture from accessibility and release it on cancellation or
  hide.
- **Waiting row.** Below the editor while an item is alone and settled: tray symbol,
  `2 more waiting`, first words from the matching original parse when available, and an
  `esc Back to all` button when Esc would rejoin. Measure and budget this one line with
  the editor like the spelling strip. It replaces the temporary status text.
- **VoiceOver.** Announce `Capturing 2 of 3`, then the capture result with `2 left`, or
  the question with `2 more waiting`.
- **Edit → Capture This Item**, next to **Insert Snippet…**, is enabled when Ctrl-G
  Return would work and requests the same split on invocation.
- Design renders at 760 and 620 points, light and dark, for the spotlight, a refusal,
  and the waiting row with a card. Inspect them before finishing. Add a short “Capture
  one item from a bulk draft” section to `docs/capture-panel.md`.

## Phase record-and-prove: memory, guides, and an end-to-end check

Repository: bob-cli, with a read-only look at bob-mac-capture. Use `/sase_memory_write`.

> [!decision] record_decision Add the decision record
> `one-item-leaves-through-bobs-split`: bob alone splits a draft and proves both parts.
> The panel submits the item normally and restores the rest. Linked or order-dependent
> items refuse. Include both rejected alternatives, cost, evidence and what reopens it.

> [!decision] mark_thin_client Only if the new record was added, mark
> `mac-capture-is-a-thin-client` `superseded-in-part` with `superseded_by` and a
> back-link retiring the whole-draft rule for this gesture. Leave the accepted body
> otherwise unchanged.

> [!decision] fix_glossary_terms
>
> - **Capture:** the panel submits the whole draft, or one item with Ctrl-G Return.
> - **Bulk Capture:** Ctrl-G Return submits one item of the draft and keeps the rest.
> - **Capture Panel:** the panel stays open on the remaining items after a one-item
>   capture.

- Run `sase memory init` after any accepted memory edits and `just docs-gen` after docs.
- Add the key to `docs/guides/capture-from-your-mac.md` where it helps the reader's
  goal.
- Compare real `bob` with the Mac fixtures. In identical temporary vaults send a
  deterministic mixed draft one item at a time in order and compare with a whole
  capture. For a middle item verify its write and untouched neighbours separately.
- If the Mac is reachable, follow bob-mac-capture's rules for a scratch build and never
  use Bryan's checkout or install there. Otherwise rely on green macOS CI and say so.
  List the short manual check for Bryan in the bead return.

## Out of scope

- Sending several chosen items at once, and Ctrl-G forms of Control-Return or copy.
- Rewriting `&^id` in the remaining items into a vault link after its target is
  captured. Refusing is safer, and capturing them together already works.
- Any change to plain Return, the capture grammar, or `bob capture`.
