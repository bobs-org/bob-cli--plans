---
tier: epic
title: Make the review walk open the next note at once
goal: "Answering a row in the morning review walk opens the next note right away,
  because Obsidian no longer repaints every open tab for reports that did not change.

  "
decisions:
  speed_target:
    ask: How fast must the next note appear after the roll notice?
    choices:
      half_second: Median under 0.5 s and worst under 1 s; a miss gets a follow-up
      one_second:
        Median under 1 s and worst under 2 s; easier to pass, hides small slowdowns
    default: half_second
    why:
      The athena prototype landed in 0.54 s from the keypress itself, with less than
      this plan builds
    answer: half_second
  report_age:
    ask: How old may a report get before a note switch refetches it?
    choices:
      five_minutes:
        A switch refetches a report older than 5 minutes; window focus still refetches
      one_minute:
        Fresher bank data, but most walk steps after a pause start bob processes again
      focus_only: Switches never refetch by age; only writes and window focus do
    default: five_minutes
    why:
      Only bank data changes outside the vault, and coming back to Obsidian already
      refreshes it
    answer: five_minutes
  overnight_followup:
    ask:
      If the Mac is still slow after a night left open, open a separate memory
      investigation?
    default: true
    why:
      Memory pressure is the likely multiplier that morning, and these fixes stand
      without it
    answer: true
  failure_backoff:
    ask: Should this epic also make failing bob commands back off (bob-cli-p2)?
    default: false
    why: Same files, but a separate problem that did not cause this stall
    answer: false
  record_speed_budget:
    ask: Record the walk's speed target as a decision in memory?
    default: false
    memory:
      - decisions
    answer: true
phases:
  - id: landing-hold
    title: Hold background refreshes until the walk lands
    depends_on: []
    size: medium
    description:
      "landing-hold: add a bounded refresh hold to bob-ledger-tools, take it from every
      walk landing and answer, and keep the review walk locked until its landing
      finishes."
  - id: quiet-reports
    title: Recheck the vault reports quietly
    depends_on: []
    size: medium
    description:
      "quiet-reports: areas, projects, notebooks, and albums keep their last good report
      on screen, refetch only when needed, and notify only when something shown changed."
  - id: quiet-bank
    title: Recheck bank data quietly
    depends_on:
      - quiet-reports
    size: small
    description:
      "quiet-bank: apply the same refetch, compare, and notify rules to the bank data
      service and its badges, cards, and period panels."
  - id: cheap-repaints
    title: Repaint only visible tabs and make the inbox check instant
    depends_on: []
    size: medium
    description:
      "cheap-repaints: skip hidden editors when property cards refresh, catch them up
      when they are shown, and replace the inbox check's vault scans with direct
      lookups."
  - id: landing-proof
    title: Prove it with five open tabs
    depends_on:
      - landing-hold
      - quiet-reports
      - quiet-bank
      - cheap-repaints
    size: medium
    description:
      "landing-proof: add count tests with five open tabs, an in-memory landing timer,
      and a real Obsidian before-and-after run on athena."
  - id: mac-rollout
    title: Deploy to the Mac and check the build
    depends_on:
      - landing-proof
    size: small
    expect_commit: false
    description:
      "mac-rollout: deploy the landed plugins to the Mac and confirm they match. It only
      runs commands and records results, so it makes no commit."
proposed_by: bbugyi200.apollo.research.bob-cli-17p.plan
proposed_with: claude/opus
parent_bead: bob-cli-17p
decided_by: reviewer
decided_via: tui
create_time: 2026-12-26 08:04:49
status: wip
---

- **PROMPT:**
  [prompts/202612/review_walk_landing_speed_1.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/review_walk_landing_speed_1.md)

# Plan: Make the review walk open the next note at once

## Why

In Bryan's recording, one Alt+P answer took about 10 seconds to open the next note.
Obsidian was not waiting for `bob`. It was repainting.

Each answer writes to the note. That write marks four reports (areas, projects,
notebooks, albums) out of date, and every property card in every open tab repaints. The
cards repaint again when the refetch starts and when it finishes, even if nothing
changed. Opening the next note waits in line behind all of it. The switch itself then
starts the same round again.

This plan builds the six changes in
`research:202612/obsidian_walk_landing_stall/obsidian_walk_landing_stall__final.md`
(snapshot `file:explicit:945592abaeeb2013faa8fbf8`). Prototypes of four of them cut a
landing from 3.7 s to 0.54 s on athena.

**One thing is unsettled.** The clip shows about 10 s, but the same work costs only 0.16
to 0.38 s per round on the Mac today. Something multiplied it that morning, probably
memory pressure. So the epic also ships a small timer that records real landings on the
Mac.

All code is in `bob-plugins`, except one sentence in `docs/freshness.md` in bob-cli.

## What Bryan will notice

- The next note opens almost as soon as the roll notice appears.
- Card badges such as `⚠ 1` on `body` stay put instead of blinking off and on.
- After an edit, a card shows its old count for a second or two, then the new one. Today
  it hides the count while it checks.
- A card says its data is out of date only after a refresh fails.

## Where the code changes the report's plan

These were checked at bob-plugins `fb6fde07`.

1. **`stale` must keep its strict meaning.** The report says to show "stale" only after
   a failure. But `stale` also protects writes: album YAML Done (`242e`), the schema
   card (`241y`), adding a subtrack (`241tf`), Track Card sync and restore (`249zg`),
   and bank setup (`248l`) all refuse to act on a stale report. The reports therefore
   gain separate display fields, and those guards stay as they are.
2. **One card needs every notification.** The schema card re-enables Apply when a report
   turns fresh, even with identical content. It opts in to all notifications.
3. **Only albums returns its raw output today.** The other decoders must return it too.
   On apollo, two runs of all four `list` commands and of `bob bank list`, `report`,
   `config`, and `subscriptions` were byte-identical, so comparing raw text is sound.
4. **Agents cannot run the report's Mac test.** Ten Alt+P answers would edit the live
   vault. Bryan's own morning walk supplies the numbers instead, through the timer.
5. **`536-plugin-review-advance.js` has 995 of its 1,000 allowed lines.** The lock moves
   to its own fragment.

## Governing decisions

Read the full record before changing what it governs:
`sase memory read decisions:<keyword> -r "<why>"`.

- `decisions:answering-advances-the-walk`: one answer, one advance, one toast. The 350
  ms settle window stays.
- `decisions:successor-jump-parks-the-walk` and
  `decisions:task-move-never-advances-the-walk`: those gestures park the walk. They
  still do, and they release any hold they took.
- `decisions:ready-is-freshness-gated`: a hold delays READY counts and never changes
  them.
- `decisions:cabinets-absorb-catalogs-at-render-time`: stored catalog text is untouched.
- `decisions:hidden-walk-marks-refresh-on-show` covers Mac Capture only. It is the
  precedent for "mark hidden, refresh on show", not a rule here.

## Rules for every phase

1. Open `bob-plugins` with `/sase_repo`, and read its `AGENTS.md` first.
2. Edit `src/` fragments and run `npm run build`. Never hand-edit a generated `main.js`.
   Keep every fragment at or below 1,000 lines.
3. Three phases run in parallel on the same bundles. On a rebase conflict in `main.js`
   or a manifest version, take the landed source, rebuild, and bump the version once
   more.
4. Run `npm test`, `npm run validate`, and `npm run docs:check`, then `bob plugins sync`
   on the host you are on. Never pass `-F`.
5. Never edit vault notes. Tests and profiles use scratch vaults.
6. Record discovered work as a `PROPOSED FOLLOW-UP:` note on your phase bead.

---

## Phase landing-hold — hold background refreshes until the walk lands

**Files:** `169-plugin-burst-refresh.js` and `170-plugin-lifecycle.js` in
bob-ledger-tools; `536-plugin-review-advance.js`, `541-walk-landing.js`, and a new lock
fragment in bob-navigation-hotkeys.

### The hold

The burst coordinator already queues refresh work while several notes change at once.
Give it an explicit hold with the same effect.

- `hold()` returns a release function that is safe to call twice.
- While any hold is live, `isActive()` is true and ordinary lanes queue. `bypass` and
  `continuation` lanes still run.
- The 2-second maximum flush does not drain the queue during a hold. A hold taken in the
  middle of a drain pauses the remaining slices.
- Overlapping holds share one deadline: 2.5 s after the first began. After that the
  queue drains even if a caller never released.
- The last release drains the queue one lane per task, as today. If a real burst is
  still running, its quiet timer decides instead.
- Unloading the plugin clears holds and timers.

Expose it as `api.landingHold` version 1 with `take()`. The root API stays version 3.
Navigation feature-detects it and carries on without a hold when the installed
bob-ledger-tools is older.

### Where the walk takes it

- **An answer commits:** at the start of `continueReviewWalkAfter`, before its first
  `await`, and in `advanceReviewWalkAfterAnswer`, which the `fromAdvance` and snooze
  paths reach directly. Release on every exit: stay, stop, stale, park, or error.
- **A walk lands:** in `landOnWalkEntry`, which the review, lane, today, agent, and bank
  walks share. For another note, release after `settled` resolves and the note has
  painted: two animation frames, with a 100 ms fallback timer because hidden windows get
  no frames. For the same note, release at once.

### The lock

Today `REVIEW_GESTURE_LOCK_MS` frees the walk after 3 s even if the landing is still
running, so a second key can start a second landing.

- Move `reviewWalkBusy`, `takeReviewWalkLock`, and `settleReviewWalkLock` into the new
  fragment.
- `advanceReviewWalkAfterAnswer` takes a landing token. The walk is busy while that
  token is live, whatever the clock says.
- Success, failure, and cancel release the token, then the usual settle window applies.
  A 10-second limit is the last resort.
- A landing whose token expired must not open a note late, record a landing, or show a
  second toast.
- Gestures that wait on a card keep the 3-second gesture lock.

### Tests and docs

- **Coordinator:** queueing, the shared deadline, a double release, a hold during a
  drain, a hold inside a burst, and unload.
- **Walk:** each of the five walks takes and releases a hold, every early exit releases
  it, and an older bob-ledger-tools still lands.
- **Lock:** a landing slower than 3 s still swallows the next key, and an expired
  landing changes nothing.
- **Docs:** the `landingHold` row in `docs/develop/plugin-apis.md`, and one sentence in
  bob-cli's `docs/freshness.md` §6: walk keys are ignored until a landing finishes. Read
  `docs.md` with `/sase_memory_read` first and run `just docs-check`.

---

## Phase quiet-reports — recheck the vault reports quietly

**Files:** the areas (`241ag`), projects (`241ab`), notebooks (`241a`), and albums
(`241m`) data services, their decoders, their display consumers, and one new shared
fragment.

### Shared rules

Put the rules in one small fragment that all four services use.

| Moment                             | Today                               | After                                                                                 |
| ---------------------------------- | ----------------------------------- | ------------------------------------------------------------------------------------- |
| Note switch                        | Refetch every time                  | Refetch only if a write made it out of date, the last try failed, or it is too old    |
| Vault write                        | Notify at once, refetch after 0.3 s | Do not notify; refetch once, 1 s after the last write and at most 5 s after the first |
| Refetch starts                     | Notify                              | Notify only if there is no report yet or an error is showing                          |
| Identical result                   | Notify                              | Do not notify                                                                         |
| Changed result, error, or recovery | Notify                              | Notify                                                                                |
| Window focus                       | Refetch                             | Refetch, compared the same way                                                        |

- **Explicit refreshes stay prompt.** Retry, Sync, a card opening, and the direct
  `api…Invalidate` calls after Bob's own writes keep today's short delay. A passive
  write never pushes one of those later.
- **Holds and bursts are respected.** Start passive refetches and send passive
  notifications through `burstRefreshRunLane`. It already queues while the coordinator
  is active, so the hold from `landing-hold` applies with no further change.
  User-started sync and apply states bypass the queue.
- **Do not skip a write because its frontmatter is unchanged.** Projects and areas
  reports carry task counts.
- **Day changes still notify.**

"Too old" is one constant that all five services share. The `report_age` decision sets
it to 5 minutes or 1 minute.

> [!decision] report_age = focus_only Drop the age test. A switch then refetches only
> after a write or a failure.

> [!decision] failure_backoff After a failed refetch, passive triggers wait 30 s,
> doubling to 10 minutes. A success, Retry, or Sync resets the wait. The land agent then
> also closes `bob-cli-p2`.

> [!decision] failure_backoff = no A switch after a failure retries once, as today, and
> `bob-cli-p2` stays open.

### Two kinds of state

- `stale`, `refreshing`, `generation`, and `reportGeneration` keep their exact meaning
  for the write guards listed above.
- Add `outdated`: a report is on screen and the last refresh failed.
- Add `checking`: a fetch is running and there is no report, or an error is showing.
- A notification goes out only when one of these changed since the last one: the report
  object, availability, `outdated`, `checking`, the error, the day, or the sync state.
- Identical raw output keeps the same report object, as albums already does.
- `api…Subscribe(fn, { transitions: true })` receives every notification. The schema
  card uses it.

### Consumers to move

Search for every read of `.stale` and `.refreshing` on these four states. Move display
code to `outdated` and `checking`, and leave write guards alone. Known display readers:

- `homeCardLiveUsableState` in `249f`, plus `249i` and `249k`
- the projects, areas, notebook, and album catalog models and DOM (`241ac`, `241ad`,
  `241ah`, `241ai`, `241aj`, `241b`, `241c`, `241d`, `241o`,
  `241p-plugin-album-catalog-dom`)
- the cabinet hosts (`241al`, `241te`, `241ti`, `241tk`)

Paint keys such as the `241al` signature must stop including `generation`,
`reportGeneration`, `stale`, and `refreshing`. Otherwise an identical report still
repaints.

### Tests and docs

- `test-ledger-tools-albums-data.cjs:676` asserts that an identical result still
  notifies. Flip it on purpose.
- For each service: no fetch on an unchanged switch, one refetch for a run of writes,
  the 5-second limit, no notification for identical output, one for changed output, and
  one each for failure and recovery.
- A card keeps its badge and counts while a recheck runs, and shows the right count
  after an edit.
- Each write guard still refuses while a report is behind a write.
- Correct `docs/area-and-project-cards.md`, which says a stale snapshot hides the live
  parts.

---

## Phase quiet-bank — recheck bank data quietly

**Files:** `241j-plugin-bank-data.js`, its decoder `241h`, and the bank display
consumers.

Bank data has its own service: several mounts, each with several cached commands. Apply
the rules above without merging the services.

- A switch refetches a mounted command only when it is behind a write, failed, or too
  old.
- `apiBankInvalidate` from a vault event does not notify. Direct calls after a bank
  action (flag, acknowledge, config) keep today's immediate notification.
- A delivery notifies a mount only when something it shows changed. Identical raw output
  keeps the cached report object.
- Add the same `outdated` and `checking` fields. Move badges, cards, period panels, and
  the bank walk footer to them, so nothing dims during a normal recheck.
- Bank setup and config writes keep reading `stale`.

> [!decision] failure_backoff Bank commands use the same backoff.

**Tests:** no `bob` process on an unchanged switch, an aged report refetches once,
identical output leaves every mount alone, one changed command notifies only the mounts
that show it, and a flag or acknowledge still updates at once.

---

## Phase cheap-repaints — repaint only visible tabs, and make the inbox check instant

**Files:** `240c` and `240d` in bob-ledger-tools; `655-plugin-inbox-route.js` in
bob-navigation-hotkeys.

### Visible tabs only

`propertyCardHostRefreshEditors` updates every open Markdown editor, once per card type.
With five tabs, four of every five updates go to tabs nobody can see.

- Skip an editor that is not shown, and remember which card types it missed.
- An editor counts as shown when its element is displayed. Every visible split and every
  pop-out window counts. If visibility cannot be read, treat the editor as shown.
- When a remembered editor is shown again, update it before it paints, in one dispatch
  that carries every missed card type. Listen to `active-leaf-change` and
  `layout-change` once for all card types.
- Forget an editor when it closes.
- A hidden editor whose own text changes still updates itself, as today.
- Reading view is unchanged. `landing-proof` counts it.

### The inbox check

`isInboxNotePath` scans about 7,900 notes twice per call, and cards call it hundreds of
times per gesture. Look both notes up with `getAbstractFileByPath` instead.

- Keep today's path cleanup, the Markdown-only rule, and the `parent` field rule.
- Keep the scan only as a fallback when the lookup is missing.

### Tests

- With 1, 4, and 8 tabs in one group, one refresh updates one editor per card type.
- Both visible splits and a pop-out window update.
- A hidden tab catches up when shown, exactly once, with current content.
- A closed hidden tab leaves nothing behind.
- The inbox check gives the same answers as before for the inbox, its children, other
  notes, missing files, and odd path spellings, and it never calls `getMarkdownFiles`.

---

## Phase landing-proof — prove it with five open tabs

### Count test

Add one test to `npm run test:perf` that loads both built plugins with five open tabs
and answers a row whose next row is in another note. Counts are steadier than times.
Assert:

- no `bob` process on a switch when nothing changed
- no repaint when a report comes back identical
- no update to a hidden editor
- no refresh lane between an answer's write and its landing
- all queued lanes run after the landing
- correct task counts on project and area cards after an edit

Break each fix once locally to confirm that its assertion fails.

### Landing timer

The report could not measure the Mac, and about 1.2 s between the key and the write in
the clip is still unexplained. Record it from normal use.

- Navigation keeps the last 50 landings in memory: the time of day, whether the note
  changed, the number of open tabs, and the milliseconds from the key to the answer, the
  open, and the paint.
- It stores no note names or text, writes nothing to disk, and clears on reload.
- Expose it as `reviewWalk.timings()` and raise that namespace to version 4. Existing
  members do not change.
- Wrap the timing so a failure can never affect a landing.

### Real Obsidian run

Run on athena, which has Obsidian, Xvfb, and `bwrap`. Apollo does not.

- Reuse the profiler's private read-only vault snapshot and sandbox.
- Open five tabs and answer ten rows that lead to other notes. Do this once with the
  plugins at `fb6fde07` and once with the finished build.
- Report the median and worst time from the notice to the next note, plus `bob`
  processes and editor updates per landing, including Reading view.
- Keep the driver's own work to about a minute per build. Snapshot indexing is extra.
- Put the numbers and the host name on the phase bead.

Judge the finished build by the accepted `speed_target`. If it misses, find the largest
remaining cost and record it as a follow-up. Do not widen this phase to fix it.

### Docs

Describe the run in `docs/develop/profiler.md`, because `editor-performance.md` is
already over its 8,000-word budget. Update the `reviewWalk` row in
`docs/develop/plugin-apis.md`.

> [!decision] record_speed_budget Write one decision record for the chosen target
> through `/sase_memory_write`, citing this phase's measurements.

---

## Phase mac-rollout — deploy to the Mac and check the build

1. Read `tailnet.md` with `/sase_memory_read`. If the Mac is asleep, wait for it with
   `/sase_monitor` for at most two hours, then record that the deploy is still to do.
2. Run `ssh mac 'bob plugins sync'`, which updates the Mac's own checkout first.
3. Compare the deployed `main.js` hashes for both plugins with the landed commit.
4. Do not restart Obsidian, switch its tabs, or answer rows. The new build loads when
   Bryan next restarts it.
5. Record the hashes, and whether Obsidian still needs that restart, on the phase bead.

---

## Landing this epic

The land agent does these in order.

1. Confirm every phase's checks and the athena before-and-after numbers.
2. Close `bob-cli-ri` as done and cite the `quiet-reports` and `quiet-bank` commits. It
   describes the refetch on every note switch and the write path that these phases fix.
3. File one task bead through `/sase_new_task` and snooze it for two mornings: read
   `reviewWalk.timings()` on the Mac with `obsidian eval`, once from a fresh session and
   once from one left open overnight. Compare both with the speed target, and report how
   long the key-to-answer step takes.
4. Record the sponsoring bead's return **before** closing this epic:

   ```bash
   sase bead return bob-cli-17p -o done \
     -s "<concise summary>" \
     -v "Restart Obsidian on the Mac, open five tabs, and press Alt+P on rows that lead to other notes: each opens at once and body's ⚠ 1 badge stays put." \
     -e <this plan's ref or URL> \
     -e research:202612/obsidian_walk_landing_stall/obsidian_walk_landing_stall__final.md
   ```

   If the `research:` label does not resolve, use
   `file:explicit:945592abaeeb2013faa8fbf8`.

5. Close `bob-cli-17p`, then this epic. Closing the epic alone does not deliver that
   bead.

> [!decision] overnight_followup The snoozed bead also says to open a memory
> investigation if only the overnight session misses the target. That investigation
> starts from the 8 GB Mac's swap use and Obsidian's 2.4 GB renderer.

## Not in this plan

- **Loosening the save before a switch.** It stops one note's text from overwriting
  another, and landings with it on took about 0.3 s.
- **Freshness rebuilds, link-index gating, and blocked-task checks.** Each costs about
  0.1 s or less. Take them up only if the Mac timings point there.
- **A faster Alt+P before the write.** The timer measures it first.
- **A faster `bob albums list`, and the heavy disk writes macOS flagged on 22
  December.** Neither is tied to this stall. The land agent files each through
  `/sase_new_task` if no bead covers it.

## Until this ships

Closing spare tabs before the morning review should help. Reloading Obsidian first may
help too, but that is a guess.
