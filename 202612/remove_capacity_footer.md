---
tier: tale
title: Remove the machine capacity item from the Obsidian footer
goal:
  Obsidian's footer no longer shows machine capacity and Obsidian stops polling for it,
  while the Mac menu bar and the Task Card's machine count keep working.
size: medium
decisions:
  drop_panel:
    ask: Also remove the "Show machine capacity" command and the panel it opens?
    default: true
    why:
      The Mac menu lists the same rows, and clicking the footer item was the main way in
    answer: true
  record_decision:
    ask: Record in the decisions web that Obsidian's footer shows no capacity?
    memory:
      - decisions:capacity-glance-shows-room
      - decisions:capacity-stays-out-of-the-footer
    default: true
    corrects:
      "`%sase:` machine menu, Bob Mac Capture's menu bar item and menu rows, the
      Obsidian footer"
    answer: true
proposed_by: bbugyi200.apollo.bob-cli-1a5
proposed_with: claude/opus
bead: bob-cli-1a5
decided_by: reviewer
decided_via: tui
create_time: 2026-12-29 12:13:52
status: wip
---

- **BEAD:**
  [bob-cli-1a5](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-1a5/README.md)

# Plan: Remove the machine capacity item from the Obsidian footer

Delivers task bead `bob-cli-1a5`. Bryan's reason: the Mac menu bar already shows the
same numbers whatever window is open, so the footer copy wastes space.

## What you will see

```text
before   … [[ s t w a28 n b ]]   athena 0 · apollo 2 · mac 1 free
after    … [[ s t w a28 n b ]]
```

The review footer gets that width back.

| Surface                                       | After this plan                        |
| --------------------------------------------- | -------------------------------------- |
| Footer item, its hover text and its click     | Gone                                   |
| "Show machine capacity" command and its panel | Gone, unless you turn `drop_panel` off |
| Task Card, Agent stage: `@apollo · 1 free`    | Stays                                  |
| Mac menu bar digits, menu rows, `%sase:` menu | Stay, untouched                        |
| `bob agents capacity`                         | Stays, untouched                       |

## The one trap

The footer item is also what feeds the Task Card. The item asks `bob agents capacity`
once a minute, and the Task Card reads the result through `api.machineCapacity`.
Deleting the footer code outright would silently blank the Task Card's count.

So the reader stays, without a display, and changes when it asks: **only while something
is listening**. Today the Agent stage is the only listener. Obsidian then runs no
capacity process at all until a Task Card's Agent stage opens. That follows
`decisions:hidden-walk-marks-refresh-on-show`: nothing refreshes for a surface nobody
sees.

## Work in `bob-plugins`

Open it with `/sase_repo` and read its `AGENTS.md` first. The item came in with commit
`36f40096`, and the Task Card count with `e58ba042`. **Do not revert `36f40096`**,
because the Task Card needs part of it.

### 1. Turn the item into a reader (`plugins/bob-ledger-tools/src/`)

- `295h-machine-capacity-indicator.js`: rename it to `295g-machine-capacity-reader.js`.
  Remove the status bar item, the tooltip, the click, the command, the `ResizeObserver`,
  the footer refit, the focus and visibility handlers, and the forced (`-r`) request.
  State must no longer hang on `machineCapacityEl`. Keep the desktop-only guard.
- `295g-machine-capacity-render.js`: delete.
- `295f-machine-capacity-model.js`: keep decoding, rows, expiry and the change key.
  Delete the view, tooltip, age, detail and "Updated" helpers, which then have no
  caller.
- `399a-machine-capacity-exports.js`, `310-install-methods.js` and `fragments.json`:
  match.
- `294-keep-inbox-indicator.js`: drop the `setupMachineCapacity` call. Keep the teardown
  call in `170-plugin-lifecycle-teardown.js`.

`api.machineCapacity` stays version 1 with the same `rows()` and `onChange()`. New
rules:

1. The **first** listener starts one request and joins the shared minute ticker. The
   ticker already skips hidden windows and catches up when the window shows again. Each
   tick first rechecks which numbers have run out, then asks.
2. That first request starts **after** the stage has painted (a zero-delay timer is
   enough). The stage has a 50 ms paint budget, and `decisions:task-card-agent-stage`
   says it paints from local data first.
3. The **last** unsubscribe leaves the ticker and clears the expiry timer. An answer
   still on its way is kept for the next opening, but starts no timer.
4. Keep these as they are: one request at a time, the 2-second coalescing, and a failed
   request leaves the last answer up until `stale_at`. Drop the 10-minute idle rule,
   since nothing polls all day any more.
5. **On the first subscription, reset the "last told" key to the rows as they hold right
   then.** With no listener, no timer notices a number running out. Without the reset, a
   reading that expired and came back unchanged would look like "no change", and the
   Task Card would stay blank.

> [!decision] drop_panel = no Keep the command, `MachineCapacityPopover`, the model
> helpers and the styles it uses, and the forced request. The panel subscribes while it
> is open and asks with `-r` when it opens. Keep the panel's cases in the capacity e2e,
> opened by the command, and cut `docs/machine-capacity.md` down to the command and its
> panel instead of deleting it.

### 2. Styles, manifest and build

- `styles.css`: delete the `Machine capacity (bob-capacity)` block.
- **Keep** the `.status-bar:has(> .bob-freshness…) { max-width: 100vw; }` rule from the
  same commit. It stops the review footer from running off the left edge, with or
  without this item.
- Bump the `bob-ledger-tools` minor version. Take "and free agent room" out of the
  manifest description. Run `npm run build`, and never hand-edit `main.js`.
- `bob-navigation-hotkeys` needs no code change.

### 3. Tests

- `scripts/test-ledger-tools-machine-capacity.cjs`: drop the painter, view and hover
  tests. Keep the decoding and stale-row tests. Rewrite the refresh tests around
  listeners:
  - no listener means no request, over several minute ticks;
  - the first listener asks once, a second adds nothing, and the last one to leave
    removes the tick and the timer;
  - a hidden window asks nothing, then catches up;
  - a failure keeps the numbers until `stale_at`, then tells the listener once;
  - expire with nobody listening, subscribe again, get the same numbers: the listener
    **is** told (rule 5);
  - bob is called with exactly `agents capacity -f json`.
- `scripts/test-ledger-tools-freshness-footer.cjs`: the mount counts go back to 3 and 5,
  and the reloaded footer to `els[3]`. `scripts/test-ledger-tools-agents-dash.cjs`:
  remove the two `setupMachineCapacity` stubs.
- `scripts/machine-capacity-fixture.cjs` stays, because the Task Card tests use it.
- `scripts/obsidian-machine-capacity-e2e.cjs`: remove it, but keep its check of the
  100vw rule. Move the cramped walk footer case, without the capacity item, into a small
  `scripts/obsidian-review-footer-width-e2e.cjs`: at 480, 600, 800, 990, 1010 and 1400
  pixels the footer is not clipped and the bar stays inside the window. Do not put it in
  `obsidian-walker-footer-e2e.cjs`, which already fails for another reason
  (`bob-cli-p5`).
- `scripts/obsidian-task-card-agent-e2e.cjs`: add a `capacity` group with a stand-in
  `bob` that logs its calls. It checks that there is no `.bob-capacity` in the status
  bar, that bob is not asked before the stage opens, that the stage shows `· 1 free`,
  that `@` moves to `· 0 free`, and that closing the card ends the calls. Nothing tests
  this path in a real Obsidian today.
- `package.json`: update the script names and the unit list.

### 4. Docs

- Delete `docs/machine-capacity.md` and its entry in `docs/nav.yml`.
- `docs/bob-ledger-tools.md`: remove the "Machine capacity" section. The command table
  and the facts are generated.
- `docs/task-card.md`: point the "free agent room" link at
  `https://bobs-org.github.io/agents/#capacity`.
- `docs/develop/plugin-apis.md`: rewrite the `machineCapacity` v1 introduction. There is
  no footer item, `rows()` never starts a request, and `onChange` keeps the rows fresh
  while someone listens. `rows()` is `[]` until a first listener has had an answer.
- `docs/develop/validation.md`: replace the capacity e2e section with the footer width
  one.
- Regenerate the docs inventory. Afterwards, no doc may link to the removed page.

## Work in `bob-cli`

No code or hand-written docs change: nothing there mentions the footer item.

> [!decision] record_decision Through `/sase_memory_write`, add the strand
> `sase/memory/decisions/capacity-stays-out-of-the-footer.md`, "Capacity Stays Out Of
> The Obsidian Footer":
>
> - **Claim.** Obsidian's status bar shows no machine capacity. Bob Mac Capture's menu
>   bar item is the one that is always visible. Obsidian shows room only where a machine
>   is chosen, on the Task Card's Agent stage, and asks bob only while that is open.
> - **Why.** Bryan's reason above, from the bead.
> - **Rejected.** A setting to hide it (a second copy to maintain that nobody wants on),
>   and a narrower item with dots only (still a copy).
> - **Cost.** On a computer without Bob Mac Capture, no count is always on screen.
>   There, run `bob agents capacity`.
> - **Reopens when.** Bryan works in Obsidian on a computer without the Mac app, or
>   turns the menu bar digits off.
>
> Mark `capacity-glance-shows-room` as `superseded-in-part` by it and add one back-link
> line saying that only the footer item is retired. Leave the rest of that record alone.
> Then run `sase memory init` and `just docs-gen`.

## Checks before landing

1. In `bob-plugins`: `npm run build:check`, `npm run validate`, `npm run docs:check`,
   `npm run test:unit` and `npm run test:perf`. Known failures on the clean base are
   `bob-cli-18x`, `bob-cli-10f`, `bob-cli-12q` and `bob-cli-w5`. Compare against the
   base before calling anything else old.
2. In a real scratch Obsidian: the new footer width e2e, and the Task Card e2e with its
   new `capacity` group and its `speed` group. Look at a wide and a narrow screenshot.
3. In `bob-cli`, if the record is written: `sase tool run check`.
4. Run `bob plugins sync` and confirm the vault holds the new version. If it refuses an
   overwrite, follow `docs/develop/deployment.md` and never pass `-F`.

**Disk space.** On 29 December apollo had 20.1 GB free, and `sase repo open` refuses to
clone below 21.5 GB (`bob-cli-1a8` is the cause). If it still refuses, do not edit the
primary checkout and do not delete other runs' files. Ask Bryan through
`/sase_questions`.

## Closing the bead

Record the return, then close:

```bash
sase bead return bob-cli-1a5 -o done \
  -s "Removed machine capacity from the Obsidian footer; the Mac menu bar and the Task Card still show it" \
  -v "Reload Obsidian: the footer ends at the [[ s t w a n b ]] keys. On a task, open the Task Card, press a, then @: the count beside the machine still shows." \
  -e <bob-plugins commit SHA>
sase bead close bob-cli-1a5 --note "<what you verified>"
```

## Decisions that govern this plan

- `decisions:capacity-glance-shows-room`: its footer clause is what this plan retires.
  An untrusted number is still never shown as room.
- `decisions:bob-reads-capacity-from-the-gateway`: bob stays the only reader of the
  gateways, and Obsidian keeps asking bob.
- `decisions:task-card-agent-stage`: the count informs, only `Enter` launches, and the
  stage paints before anything is asked.
- `decisions:hidden-walk-marks-refresh-on-show`: no background work for a surface nobody
  sees.
- `decisions:mac-capture-is-a-thin-client`: the Mac app is unaffected.
