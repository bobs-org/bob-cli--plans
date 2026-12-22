---
tier: epic
title: GMAIL review group, walked before NEW
goal: "Email tasks that are due for review walk together in a GMAIL group, right after
  PRE and before NEW, in `]s`, the review footer, `bob freshness`, `bob walks` and Bob
  Mac Capture. No task becomes due or stops being due, every answer key does what it did
  before, and the envelope in the status bar stays as it is.

  "
decisions:
  stale:
    ask: Should an email task that is only stale (ROTTEN today) also walk in GMAIL?
    choices:
      gmail:
        Every due email task is in one place; stale ones become commitments, not
        optional upkeep
      rotten:
        Stale email tasks stay in ROTTEN near the end; GMAIL holds new, replied and
        returned ones
    default: gmail
    why: The envelope already counts stale email tasks, so the group and the icon agree
    answer: gmail
  lanes:
    ask: When should a due Next or In Progress email task walk in GMAIL?
    choices:
      replied:
        Only when a newer reply is waiting; otherwise it stays in its daily lane review
      always: Every due one, so the daily Next and WIP review loses its email tasks
      never: Never; a reply on a Next task shows only on the row and the envelope
    default: replied
    why: A reply is news, while a daily lane check is about your commitment
    answer: replied
  memory_walk_record:
    ask:
      Add a decision record for the GMAIL group, and mark the two records that list nine
      groups superseded in part?
    memory:
      - decisions:gmail-tasks-walk-in-their-own-group
      - decisions:recurring-occurrences-walk-when-due
      - decisions:review-attention-follows-the-walk
    default: true
    corrects: "The shared freshness walk is nine tiers: PRE → NEW → PROJECTS →"
    answer: true
  memory_glossary:
    ask:
      Correct the group order and the Alt+P chip rule in the two glossary entries that
      describe them?
    memory:
      - glossary:task-freshness
      - glossary:morning-gtd-review-footer
    default: true
    corrects:
      The `]s` walk visits one shared queue in tiers PRE → NEW → PROJECTS → PENDING →
      NEXT → RECURRING → TICKLER → ROTTEN → POST
    answer: true
phases:
  - id: contract
    title: GMAIL contract, Rust evaluator, bob freshness and bob walks
    depends_on: []
    size: medium
    description:
      "contract: write the GMAIL rules and shared GM vectors, add the Rust overlay,
      order, counts and schema 17 output to bob freshness, and teach bob walks and the
      docs the tenth group."
  - id: nav
    title: Navigation Hotkeys understands GMAIL rows
    depends_on:
      - contract
    size: small
    description:
      "nav: teach the walk, group jumps, notices and keep rules about gmail rows and
      their base group, before anything produces such rows."
  - id: mac
    title: Bob Mac Capture paints the GMAIL mark
    depends_on:
      - contract
    size: small
    description:
      "mac: give the gmail tier the NEW red in the idle agenda walk marks, with tests
      and a verified macOS CI run."
  - id: ledger
    title: Ledger Tools evaluator, live mail facts and review footer
    depends_on:
      - contract
      - nav
    size: medium
    description:
      "ledger: apply the GMAIL overlay in the Obsidian queue, keep it current as mail
      changes, paint the footer group, and publish freshness namespace v15."
  - id: rollout
    title: Memory records, deploy and live check
    depends_on:
      - ledger
      - mac
    size: small
    description:
      "rollout: make the accepted memory edits, confirm the deployed versions, compare
      Rust with Obsidian on real data, and write the check steps for Bryan."
proposed_by: bbugyi200.apollo.bob-cli-13d
proposed_with: claude/opus
parent_bead: bob-cli-13d
decided_by: reviewer
decided_via: tui
create_time: 2026-12-22 14:21:29
status: wip
---

- **PROMPT:**
  [prompts/202612/gmail_review_group.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/gmail_review_group.md)

# Plan: GMAIL review group, walked before NEW

## Outcome

This delivers the Bob task `^gmail-gtd-review-group` (bead `bob-cli-13d`). Today email
tasks are scattered across the morning review: mostly NEW and TICKLER, sometimes ROTTEN,
PENDING or NEXT. They get one group of their own:

```text
PRE → GMAIL → NEW → PROJECTS → PENDING → NEXT → RECURRING → TICKLER → ROTTEN → POST
```

What Bryan sees in Obsidian (`✉` is a small drawn envelope):

```text
footer, off a row   ⟳ Review 17 due · 12 commitments   ✉ GMAIL 3 · NEW 4 · TICKS 5 │ ROTTEN 5
footer, on a row    ⟳ Review 1/17 · ✉ GMAIL 1/3   ↩ Ada · 9d        NEW 4 · TICKS 5 │ ROTTEN 5
landing notice      Review 1/17 · GMAIL 1/3 · ↩ Ada · 9d
```

And in the terminal:

```text
GMAIL 3
  job.md:12     Lease renewal     ↩ Ada · 9d · fresh 2026-12-10
  house.md:8    Paint quote       New · Bo · created 2026-12-21
  house.md:20   Roof follow-up    Follow-up due · Cy · fresh 2026-12-14
```

GMAIL comes after PRE because the PRE chores include reading and importing mail, so the
group is up to date when the walk reaches it.

## The rules

An **email task** and its **reply** keep the definitions in `docs/mail-link-marks.md`:
the wire rule and the reply badge rule. Nothing here invents a second definition.

1. **GMAIL regroups; it never adds.** First work out a row's group by today's rules.
   That is its **base group**. If the base group is NEW, PENDING, NEXT, TICKLER or
   ROTTEN, and the envelope would count the row, it walks in GMAIL instead.
2. In practice: every due Ready email task moves, and a due Next or In Progress email
   task moves only when a newer reply is waiting.
3. PRE, POST, PROJECTS and RECURRING rows never move. Their answers work differently.
4. **Answers follow the base group.** Keep counting, decay, lane release, the Alt+P chip
   and action hints all behave as if the row were still in its old group. Only position,
   label and color come from GMAIL.
5. `state`, `bucket`, `due`, `walk`, the dash sections and chips, and the upkeep budget
   do not change. The total due is the same with and without the overlay.
6. GMAIL is a commitment group. It sits before the "Commitments done" line.

> [!decision] stale = rotten A row whose base group is ROTTEN moves only when a newer
> reply is waiting. The vectors and docs say so, and the envelope can then count a stale
> task that GMAIL does not hold.

> [!decision] lanes = always A due PENDING or NEXT row with any wire moves. The docs
> state that the daily lane groups exclude email tasks.

> [!decision] lanes = never PENDING and NEXT leave the list in rule 1.

**Order inside GMAIL.** New and replied rows come first, oldest `turn_since` first
(unknown last), then created date (missing last), path and line. Rows due again follow:
TICKLER before ROTTEN, then due date, path and line. This matches the envelope's own
order. The existing note grouping then applies as in other groups, so a note's email
tasks stay together.

**Row wording.** Use the envelope tooltip's phrases everywhere: `↩ Ada · 9d`,
`New · Ada`, `Follow-up due · Ada`, `Returned today · Ada`, `Stale 2d · Ada`. A lane row
adds `in NEXT` or `in WIP`, because Alt+N applies there. Without a known sender, drop
the name.

**Where GMAIL and the envelope differ.** The envelope also counts a reply on a row that
the walk skips: Blocked, planned today, snoozed, recurring, or in a daily note. It also
counts PRE, POST and project rows, which stay in their own groups. The docs list these
cases, so a mismatch has an explanation.

**Look.** GMAIL uses the same red as the envelope and NEW. Every other palette color
already has a meaning in this bar. The envelope glyph and the label tell it apart from
NEW beside it. The glyph is decorative and hidden from screen readers.

## Phase `contract` (bob-cli)

- **Contract.** Update `docs/freshness.md`: the evaluation rules, order table, counts,
  ritual, CLI output, surfaces, schema history and rollout log. Add GM vectors as one
  shared JSON fixture that both languages run, following the
  `tests/fixtures/freshness_stages` precedent. Update `docs/walks.md`: the commitment
  sum, ten groups, the label, and new `s` vectors for GMAIL first and GMAIL with POST.
- **Mail facts.** Reuse `gmail::close_guard::predicate` and its scan helpers. Two
  changes are needed before a vault scan can use them:
  - A struck link on the task's own line must not wire here, as the wire rule already
    says. Keep the close guard and `bob gmail sync` behavior unchanged.
  - `linked_mail_notes` recomputes the fenced lines for every line it checks and reads
    each mail note twice. Compute the fenced set once per note, cache mail facts per
    scan, and look only at rows that could move and have a link on the row or in its
    block.
- **Evaluator.** Add `Tier::Gmail` between `Pre` and `New`, and a base tier beside
  `tier`. Apply the overlay after the base tier, `decide` and the other overlays are
  known. Rust must match the plugin's reply rule, including the same-day
  `[unblocked:: today]` tie and using `turn_since`'s calendar date as written.
- **`bob freshness list`.** Move to schema 17: `by_tier.gmail`, `gmail_due`, `base_tier`
  on every row, and on GMAIL rows a `mail` object with `note`, `who`, `turn_since` and
  `reply` (null on other rows). Add the header count and the GMAIL section shown above.
  Sender names come from email, so strip control characters and print them as plain
  text. The seed envelope takes the new schema number with no other change.
- **`bob walks`.** Add `gmail` to the first group, commitment sum, `GMAIL` label and red
  hue. Its schema stays 1, because a new tier value is additive.
- **Other docs.** Fix the group order wherever it is listed: the morning review guide,
  getting started, the freshness concept page, vault format, `bob freshness` help and
  its generated CLI page. In `docs/mail-link-marks.md` and `docs/gmail.md`, explain how
  the group and the envelope relate. In `docs/stats.md`, note that a replied lane row
  answered in GMAIL is outside the PENDING and NEXT keep rate, which measures the daily
  lane check.
- Mark the commit as a JSON contract break with `!`. Do not edit the version or
  changelog.

**Done when** the GM and S vectors, `tests/cli/freshness.rs`, `tests/cli/walks.rs` and
the docs check pass. A test must prove that turning the overlay off changes no `walk`,
`due`, state count or `decide` value.

## Phase `nav` (bob-plugins, `bob-navigation-hotkeys`)

This lands before `ledger`, so a deploy between the two never meets rows it cannot
handle.

- Recognize `gmail` as a group: between `pre` and `new` in the `[S` / `]S` ring, and as
  a commitment group for the "Commitments done" notice.
- Add one helper that returns a row's answer group: its base group when present, else
  its group. Use it wherever a group decides what a key does: `rottenKeepIsDueRung`,
  `matchFreshStampExactEntry`, lane action hints and the Alt+P preview gate.
- Landing notices use the shared entry view, with a matching fallback for an older
  ledger.
- The review journal records `gmail` as the group.
- Tests cover each base group: Alt+F, Ctrl+Alt+F, Alt+N, Ctrl+Enter, Alt+P and group
  jumps give the same result as the same row outside GMAIL. Rows from an older ledger,
  with no base group, behave as they do today.

## Phase `mac` (bob-mac-capture)

- In `WalkAttentionTone`, map `gmail` to the same light and dark red as `new`. Extend
  the tone tests and add one presentation test with a `gmail` first group.
- Update the idle agenda docs if they list groups.
- Follow that repo's `AGENTS.md`: run `Scripts/macos-ci-check` before landing and
  `Scripts/macos-ci-check --landed` after pushing, both through `/sase_monitor`.

An older app paints an unknown group in the accent color, so nothing breaks before this
ships.

## Phase `ledger` (bob-plugins, `bob-ledger-tools`)

- **One rule for the group and the envelope.** The overlay calls the envelope's existing
  `gmailTasksClassify`. A test asserts that every GMAIL row is in the envelope's
  snapshot.
- **Apply it when the freshness memo is assembled**, only to rows with a movable base
  group. The per-note evaluation cache then stays valid when only mail changes. Queue
  entries gain `baseTier` and `mail`.
- **Free the child-bullet index from the status-bar item.** It is desktop only and
  exists only with the pill. The walk needs it everywhere, including on mobile and while
  the pill is hidden.
- **Keep it current.** Add a mail generation to the memo inputs, everywhere the other
  generations are compared. Bump it only when a mail note's relevant frontmatter or a
  row's child wires really change. A reply that arrives mid-walk moves its row to GMAIL,
  and the walk reaches it when it wraps.
- **Never block or guess.** While child bullets are still being read at startup, such a
  row walks in its base group. If mail lookup fails, every row stays in its base group.
- **Projected answers.** `freshnessProjectAnswered` derives `new`, `resurfaced` and
  `rotten` from group counts. Derive them from row states, or answering a GMAIL row
  would skew them.
- **Footer.** Add the group, its label, the row wording, and the red hue in the ledger
  and navigation styles. Draw the envelope as a CSS mask before the label in the group
  list and the current group. The Alt+P answer chip follows the base group, so returned
  email tasks keep it. Dropping groups in a narrow bar must account for the glyph's
  width.
- **API.** Publish freshness namespace v15 with `gmailTier: true`. Every public count
  fallback includes `gmail`.
- Tests run the GM and S vectors, both decision defaults, memo invalidation, startup
  with unread child bullets, a failed lookup, and the failure fallbacks. Extend
  `scripts/preview-walker-footer.cjs` and look at light, dark and narrow renders with
  GMAIL beside NEW.
- Bump both plugin versions as needed, update their docs, then run `npm run build`,
  `npm test`, `npm run validate` and `npm run docs:check`. Run `test:perf` alone,
  because it measures CPU time. Deploy with `bob plugins sync`, never with `-F`.

## Phase `rollout`

- Make only the accepted memory edits, through `/sase_memory_write`, then regenerate the
  docs built from memory:
  - `memory_walk_record`: add the record. It says that GMAIL regroups due email tasks
    before NEW, answers follow the base group, and the envelope stays. Its rejected
    alternatives are a separate Gmail walk, a config switch, new due rules for replies,
    and a ninth hue. Mark the two older records superseded in part, only for their list
    of nine groups.
  - `memory_glossary`: put GMAIL in the group order in Task Freshness. In Morning GTD
    Review Footer, say that returned email tasks in GMAIL also show the Alt+P chip, and
    that GMAIL shares NEW's red and wears an envelope.
- Confirm the installed `bob` and the deployed plugins carry the change. If the
  installed `bob` is behind, say which version will have it.
- Run `bob freshness list -f json` and `bob walks` on the real vault, read-only. Check
  the plugin evaluator against the same files: groups, order and totals must match. The
  vault may hold no due email task that day, so also compare on a scratch vault with one
  row per base group.
- Record any live Obsidian check that could not be run here as not done, and give Bryan
  these steps:
  1. Label an email `bob` and let it sync. `]s` lands on it in GMAIL, after PRE and
     before NEW.
  2. Press Ctrl+Alt+F. The row leaves GMAIL, and the envelope count drops by one.
  3. Let a reply arrive on a Next email task you confirmed on an earlier day. It walks
     in GMAIL, and Alt+N still releases it.
  4. `[S` and `]S` stop at GMAIL.

If both memory decisions are declined, this phase changes no files and ends without a
commit.

## Landing

Before closing this epic, the land agent records the return on the sponsoring bead with
`sase bead return bob-cli-13d`, giving the outcome, the one-line check above and a
commit, and then closes `bob-cli-13d` with a note of what was verified.

## Out of scope

- The envelope's counts, order, clicks and menu.
- Replies on Blocked, snoozed or planned-today tasks joining the walk.
- The known gap where a reply later on the same day you confirmed a lane task stays
  dark.
- A setting to turn the group off. With no due email tasks, GMAIL does not appear.

## Governing decisions

- `decisions:recurring-occurrences-walk-when-due` and `decisions:review-walk-is-tiered`:
  the group order this extends, due-only groups, and groups never feeding buckets or
  chips.
- `decisions:review-attention-follows-the-walk`: the `s` mark takes the first occupied
  group, now possibly GMAIL.
- `decisions:unblocked-tasks-resurface-as-ticklers` and
  `decisions:gmail-reply-wait-is-a-tagged-hold`: how a reply makes a held task due, and
  why a keep on that row does not count.
- `decisions:task-decay-is-one-ladder` and `decisions:answering-advances-the-walk`:
  answers that must not change.
- `decisions:task-block-anatomy`: a direct link-only child bullet is a Gmail wire.
- `decisions:mac-capture-is-a-thin-client`: the app only paints the group `bob` reports.
- `decisions:bob-cli-releases-ride-a-daily-train`: the `!` mark and no version edits.
