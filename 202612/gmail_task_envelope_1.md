---
tier: tale
title: Gmail task envelope in the Obsidian status bar
goal:
  Obsidian's status bar shows, at a glance, how many email tasks are new or replied and
  how many are due again, vanishes when there are none, and one click lands on the task.
size: medium
decisions:
  due_segment:
    ask: What should the second, due-again count include?
    choices:
      resurfaced_and_rotten: Stale tasks plus follow-ups and deferrals that came due
      rotten_only: Stale tasks only; due follow-ups show only in the review footer
    default: resurfaced_and_rotten
    why: It matches the dash ROTTEN chip, and a due follow-up is email work for today
    answer: resurfaced_and_rotten
  blocked_replies:
    ask: Should a Blocked email task light the envelope when a newer reply arrives?
    default: true
    why: The row already wears its reply badge, and Alt+F clears both
    answer: true
  news_hue:
    ask: What color should the new-or-replied envelope be?
    choices:
      red: Same hue as the NEW review tier beside it
      blue: The usual unread-mail color, but it means TICKLER and READY in this bar
    default: red
    why: Blue already has a different meaning in this strip
    answer: red
  due_icon:
    ask: Which icon should mark the due-again count?
    choices:
      open_envelope: An opened envelope, so the count still reads as email when alone
      wilted_flower: A newly drawn wilted flower; says rotten but not email
    default: open_envelope
    why: The existing rotten glyph draws as a healthy sprout, so it cannot be reused
    answer: open_envelope
  lane_reply_followup:
    ask: File a task bead for same-day replies on Next and In Progress email tasks?
    default: true
    why: The gap is real, and a bead keeps it visible without changing sync now
    answer: true
proposed_by: bbugyi200.apollo.research.a5.plan
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-22 06:06:21
status: wip
---

# Plan: Gmail task envelope in the Obsidian status bar

## Outcome

This delivers the Bob task `^gmail-task-indicator`. A small pill appears in Obsidian's
desktop status bar between the review footer and the Keep bulb:

```text
[ review footer … ]   (✉ 2)›(◇ 1)   (💡 3)›(📥 4)   [agents]   [[ s t w n b ]]
                      new or  due      Keep, unchanged
                      replied again
only news:            (✉ 2)
only due again:       (◇ 1)
both zero:            nothing at all, and the gap closes
```

`✉` is a sealed envelope; `◇` stands in here for an opened one. The pill counts vault
facts that `bob tick` already syncs. It makes no Gmail call, starts no process, polls
nothing and writes nothing.

All product code is in the linked `bob-plugins` repo, plugin `bob-ledger-tools`. bob-cli
gets contract docs only, so there is no CLI, JSON or release impact.

## What the two counts mean

An **email task** is an open `#task` row (`[ ]`, `[*]`, `[/]`, `[?]`) wired to a saved
mail note. The wire is a link on the row itself or a direct, link-only child bullet.

| Count              | A task is in it when                                                                                              |
| ------------------ | ----------------------------------------------------------------------------------------------------------------- |
| **New or replied** | its freshness state is `new`, **or** the reply badge rule (`mailReplyBadgeShouldShow`) fires for any of its wires |
| **Due again**      | it is not in the first count, and its freshness state is `resurfaced` or `rotten`                                 |

- One task counts once, however many threads it is wired to. Two tasks on one thread
  count twice. The two counts are never added together or merged with Keep's.
- Excluded: closed rows, rows whose path contains `_conflicts` or `_templates`, `#hide`
  rows, and fenced or frontmatter lines.
- The word "unread" never appears in the UI. Bob records decisions, not reads, so
  opening or reading an email clears nothing. The copy says "new", "replied" and "due
  again".

> [!decision] due_segment = rotten_only Drop `resurfaced` from the due-again rule, its
> tooltip phrases and its test vectors.

> [!decision] blocked_replies = no Leave `[?]` rows out of both counts. The row badge
> keeps showing on them, and the contract doc names this as a place where the pill and
> the badge differ.

## Changes to the literal request

These come from the research report
`research:202612/gmail_task_envelope/gmail_task_envelope__final.md` and are adopted
here:

1. "Unread" means _never confirmed, or replied since you confirmed it_. It is not
   Gmail's unread flag, which Bob does not store and which reading on a phone clears.
2. "Unread/rotten" becomes two counts, because news and leftovers need different
   actions.
3. "Rotten" also covers follow-ups and deferrals that came due.
4. The icon is hidden at zero instead of always present.
5. Clicking goes to the task. The bar never writes.
6. The reply badge on task rows learns child-bullet wires in the same change, so the
   pill never counts a reply that the row does not show.

## Where the code differs from the report

The report's claims were checked against current source. Follow these corrections:

- **Child bullets are not in memory.** Tasks' cached rows hold only the task line, and
  `metadataCache` has positions but no text. The pill needs a small background
  child-wire index (step 2).
- **Filtering `metadataCache` events to mail notes is not enough.** Adding or removing a
  child wire changes only the task's note and may not change the Tasks row. That note
  must trigger a recount too.
- **Do not call `freshnessEnsureMemo()` from the pill.** It rebuilds the freshness memo
  synchronously. Read the published `this.freshnessMemo` and request a background build
  when it is stale.
- **`--bob-anatomy-glyph-rotten` is not a wilted stem.** Rendered, it is an upright
  two-leaf sprout. It is also defined only under `body.bob-task-anatomy-marks`, so it
  disappears when that toggle is off. Use the `due_icon` answer instead.
- **`mail-unread` is not relied on.** Use Lucide `mail`.
- **The Reading view badge sweep reads the wrong line.** It treats
  `getSectionInfo().text` as if it began at the row, but Obsidian returns the whole
  note's text there. Prove this with a failing test, then map each `li` with the
  existing `taskReqReadingSectionLine`.
- **Visibility regain needs no new listener.** The shared minute ticker already runs a
  catch-up when Obsidian becomes visible again.
- **The report's "Open oldest unread" menu label breaks its own copy rule.** The labels
  below replace it.

## Work

Do the steps in order. Open `bob-plugins` with `/sase_repo`, read its `AGENTS.md`, and
run `npm ci` first. Fragments are capped at 1,000 lines and `350-exports.js` is already
at the cap, so test exports go in a new fragment. Register every new fragment in
`src/fragments.json` and every new mixin in `310-install-methods.js`.

### 1. One wire rule, shared by the badge and the pill

Add a pure fragment `142q-gmail-task-wires.js`:

- `gmailTaskWires(line, children, resolve)` returns the ordered, de-duplicated mail
  notes wired to a row: links on the line first, then direct link-only child bullets.
- Mirror the predicate half of the existing mail-close twin
  (`bob-navigation-hotkeys/src/061-mail-close-model-twin.js`). Embeds, inline code,
  struck links, prose mentions, nested bullets and checkbox children never wire.
- Test mail notes with the existing `blockMarkIsMailFrontmatter`. Resolve through
  `metadataCache`, refusing an ambiguous bare basename as navigation does.
- `gmailTaskReplyWire(line, wires, today)` returns the first wire for which
  `mailReplyBadgeShouldShow` is true. The badge and the pill both use it.

Run all `P-*` predicate vectors in bob-cli's `tests/fixtures/mail_close/vectors.json`
through this fragment, using `scripts/bob-cli-checkout.cjs` as the other twins do.

Then switch the reply badge (`271e`, `271f`) to that wire:

- A wire on the row keeps the badge at that link's closing `]]`.
- A child-bullet wire puts the badge at the end of the task row, like the archive chip.
- There is at most one badge per row.
- The no-reply pill and the "Also replied" tooltip line keep reading the row's own first
  mail link. Say so in the contract.

### 2. Child-wire index

Add a background index to the indicator mixin:

- A note is a candidate only if it holds an open `#task` row and its cached links
  include one, on another list line, that resolves to a mail note.
- Read candidates once with `vault.cachedRead`, off the paint path. Store the child
  wires per task line, skipping fenced lines and frontmatter.
- Refresh a note on `changed`, `deleted` or `rename`. Re-check candidates when a mail
  note appears or disappears. Drop a read that a newer change has overtaken.
- The first paint waits until the first round of candidate reads settles. During later
  reads the pill keeps its last complete view, never a partial total.

### 3. Pure model

Add `295a-gmail-tasks-model.js`. It takes the published memo's rows, tasks and evaluated
states, the wires, today's date and `now`. It returns one immutable snapshot holding
both ordered lists, the counts, the tooltips, the accessible names and a paint key.
Counts and click targets always come from the same snapshot.

- **New or replied order:** oldest `turn_since` first, then created date, then path and
  line.
- **Due again order:** the `]s` walk order from `memo.rank`, then path and line.
- **Tooltip:** a summary line, then up to three rows, then `+N more`. Example rows are
  `↩ Ada · 9d — job`, `New · Ada — job`, `Follow-up due · Ada — job`,
  `Returned today · Ada — job` and `Stale 2d · Ada — job`.
- **Accessible names:** "2 new or replied email tasks" and "1 email task due again",
  with correct singulars.
- Sender names come from email. Reuse the existing `who` cleaner and render text only.

### 4. Pill and lifecycle

Add `295b-gmail-tasks-render.js` (DOM, no listeners) and `295c-gmail-tasks-indicator.js`
(mixin). In `setupStatusBarItems()`, mount the new item after the review footer and
before Keep, in its own `try` block.

Look, in `styles.css` beside `.bob-keep-inbox`:

- Keep's pill geometry: interface font, 12px, tabular numerals, 999px capsule, 1px
  border, 1.05em icon, 600-weight count. The item never flexes, so the review footer
  still shrinks first.
- **New or replied:** Lucide `mail` with a 15% `--color-red` wash, a 30% border and
  Keep's `oklch` ink formula. Ink lightness is 0.50 light and 0.78 dark, for at least
  4.5:1.
- **Due again:** Lucide `mail-open`, `--color-orange` ink, dashed 45% border and no
  wash. Shape, border and icon all differ, so color never carries the meaning alone.
- A faint chevron joins the two only when both show, as in Keep.
- The only motion is a 240ms fade when a count changes, removed under
  `prefers-reduced-motion`. Forced colors and the focus ring follow Keep.

> [!decision] news_hue = blue Use `--color-blue` for the new-or-replied pill and recheck
> its ink contrast. Everything else stays the same.

> [!decision] due_icon = wilted_flower Draw a drooping flower in Lucide's stroke style
> as a mask scoped to this item. Confirm in the preview that it reads as wilted at 12px.

States:

| Situation                                                                | What shows                                          |
| ------------------------------------------------------------------------ | --------------------------------------------------- |
| Tasks not `Warm`, Today not ready, or child reads not settled at startup | nothing                                             |
| Both counts are zero                                                     | nothing (`display: none`)                           |
| Memo is being rebuilt                                                    | the last complete view                              |
| A recount fails after an earlier success                                 | a muted `✉ –` named "Email task count unavailable" |

Recount from one debounced (150ms) burst lane named `gmail-tasks-status-bar`. It is
triggered by `freshnessAnnounceMemo`, `scheduleLiveWidgetRefresh`, relevant metadata and
vault events, layout-ready, and the shared minute tick, which covers midnight. Cursor
movement never triggers it. Skip the paint when the paint key is unchanged. Clear
timers, the index and in-flight reads in the teardown fragment.

### 5. Actions

- **Click, Enter or Space** on a segment goes to its first task. Clicking again goes to
  the next one and wraps. If the last target has left the list, start from the first.
- **Before jumping**, take the current snapshot and find the row again in the live note,
  by block ID or else by exact line. If it moved out of the list or is gone, refresh and
  show "Gmail tasks changed — try again". Never land on a different line silently.
- Reuse an open tab, center the row and focus the editor, using the helpers behind
  `jumpToDailyNoteLine`. A missing note shows a Notice and creates nothing. One jump
  runs at a time.
- **Right-click menu:** "Go to oldest new or replied task", "Go to first task due
  again", "Hide until restart". Omit an entry whose count is zero.
- **Commands:** `go-to-next-gmail-task` ("Go to next Gmail task to review") cycles
  through both lists, works while hidden, and says "No Gmail tasks to review" at zero.
  `toggle-gmail-task-indicator` ("Toggle Gmail task indicator") lasts for the session
  and is on by default.

No action stamps freshness, changes a lane, advances the `]s` walk or opens Gmail.

### 6. Docs, version and follow-up

- **bob-cli `docs/mail-link-marks.md`** (the contract): update the badge rule, the "One
  lookup, three surfaces" principle and the source list. Add badge vectors ML11 onward
  for child wires, a second wire on the line, and two firing wires. Add a "Gmail task
  indicator" section with the rules above and vectors GI1 onward.
- **bob-cli `docs/gmail.md`:** a short "See the count in Obsidian" pointer under Watch.
- **bob-plugins `docs/bob-ledger-tools.md`:** a "Gmail task indicator" section after
  Keep.
- State the known limit in the contract. `[fresh::]` has only a date, so a reply that
  arrives later on the day you confirmed a Next or In Progress task stays dark until
  that lane's next review. The badge has the same limit today.
- Bump the `bob-ledger-tools` minor version and description, then run
  `npm run docs:gen`.

> [!decision] lane_reply_followup Use `/sase_new_task` to file a feature bead: let
> `bob gmail sync` mark a same-day counted reply on unheld Next and In Progress rows.
> Note that it narrows `decisions:unblocked-tasks-resurface-as-ticklers` and needs its
> own decision record and Bryan's approval.

## Tests

Add `scripts/test-ledger-tools-gmail-tasks.cjs`, extend
`scripts/test-ledger-tools-mail-link-marks.cjs`, and list the new file in `test:unit`.
The GI vectors, mirrored in the contract doc, cover:

| Case                                               | Expected                     |
| -------------------------------------------------- | ---------------------------- |
| Unconfirmed Ready task, any `turn`                 | new or replied               |
| Reply on a later day than the stamp                | new or replied, not also due |
| Same-day reply with `[unblocked:: today]`          | new or replied               |
| Same-day reply after the stamp, no marker          | dark (the known limit)       |
| The marked same-day reply, seen the next morning   | due again                    |
| Overdue `#awaiting_reply`, or a deferral due today | due again                    |
| Past its freshness interval                        | due again                    |
| `[?]` with a strictly newer reply                  | new or replied               |
| `[?]` with a future hold, or no news               | dark                         |
| Next or In Progress due only for its daily review  | dark                         |
| Direct child wire                                  | counted                      |
| Checkbox child, nested bullet, prose mention       | dark                         |
| Two wires on one task                              | 1                            |
| Two tasks on one thread                            | 2                            |
| Closed row, `_conflicts/`, `#hide`, fenced         | dark                         |

Also pin these behaviors:

- On every open row that is not excluded above, the pill counts a reply exactly when the
  row's badge shows.
- Nothing flashes while caches are cold, and no partial total shows during child reads.
- Editing only a child bullet, or only a mail note's `turn`, updates the count.
- The count and the first target come from one snapshot. Stale targets are refused.
- Clicks cycle and wrap.
- No vault write, network call or subprocess happens. Cursor movement causes no recount.
- Unload leaves no timers.

## Verification

1. In bob-plugins: `npm run build`, `npm test`, `npm run validate`,
   `npm run docs:check`. In bob-cli: `just docs-check`. Run `test:unit` and the docs
   checks in parallel, but run `test:perf` alone because it measures CPU time.
2. Extend `scripts/preview-walker-footer.cjs` to paint the real pill beside the footer
   and Keep in light and dark, for news only, due only, both, and zero. Look at the
   screenshots: spacing and height match Keep, ink is at least 4.5:1, zero leaves no
   gap, and the footer still shrinks first in a narrow bar.
3. Run `bob plugins sync` as that repo's `AGENTS.md` describes, never with `-F`.
4. Compare the model's answer with a read-only count of the live vault. On 2026-12-22
   there were six open email tasks, all already confirmed and with no newer reply, so
   the correct pill that day was no pill.

The planning host has no Obsidian. If yours has one, also run
`scripts/obsidian-walker-footer-e2e.cjs`. Otherwise report the live-app check as not
done and give Bryan these four steps:

- A newly filed email shows `✉ 1`, Alt+F clears it, and a reply on a later day relights
  it.
- A due follow-up shows the open envelope, and clicking lands on its row.
- A future `#awaiting_reply` hold shows nothing.
- "Hide until restart" lasts until Obsidian restarts, and Keep never shifts.

## Settled without a question

A plan can carry only five decisions. The report's other open questions use its
recommended answers:

- Newly filed automated alerts count. They already light the reply badge, and one Alt+F
  clears them.
- There is no picker window. Clicking cycles and the tooltip lists the tasks.
- The menu has no Gmail sync actions, and there is no new config key.
- The badge change ships with the pill, and the UI never says "unread".

Also out of scope: reading Gmail's own unread label, a new bracket walk, a mobile pill,
and showing the count in Bob Mac Capture.

## Governing decisions

- `decisions:gmail-reply-wait-is-a-tagged-hold` — a deliberate wait stays dark.
- `decisions:unblocked-tasks-resurface-as-ticklers` — the same-day reply marker.
- `decisions:ready-is-freshness-gated` and `decisions:review-walk-is-tiered` — the
  states counted, and why due again includes ticklers.
- `decisions:review-attention-follows-the-walk` — unchanged; the pill adds no walk
  attention.
- `decisions:task-block-anatomy` — a Gmail wire is a direct link-only child bullet.
