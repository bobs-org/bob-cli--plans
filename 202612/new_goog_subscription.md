---
tier: tale
size: small
title: Track the Google Cloud charge as a Gemini API subscription
goal:
  Create a subscription record for the $20 Google Cloud (Gemini API auto-reload) charge,
  link its bank row, fix Google One's missed needle, refresh album tracks, and file the
  candidate-needle bug.
decisions:
  title:
    ask: What should the new subscription record be called?
    choices:
      gemini_api: Named for what the $20 buys; the Dec 7 row's payee becomes Gemini API
      google_cloud:
        Matches the statement text, but hides that the credits only pay for Gemini API
    default: gemini_api
    why:
      Credits only buy Gemini API, and records are named for products, like Google One
    answer: gemini_api
  status:
    ask: Which status should the new record start in?
    choices:
      to_decide: The monthly audit asks whether the Gemini API spend earns its keep
      active: Recorded as kept on purpose, since auto-reload was turned on deliberately
    default: to_decide
    why:
      The audit guide keeps unreviewed charges in to_decide, as does bank check's hint
    answer: active
  google_one:
    ask:
      Should this plan also fix Google One's unmatched Nov 16 charge and link its row?
    default: true
    why:
      Same matcher gap; without it, Google One's ledger stops at Oct 15 and check flags
      a dupe
    answer: true
proposed_by: bbugyi200.apollo.i2
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-08 09:30:11
status: wip
---

# Track the Google Cloud charge as a subscription (`cash#^new-goog-subscription`)

## Goal

Bryan's `cash.md` task `^new-goog-subscription` asks for a subscription record for the
unrecognized `$20.00 Google Cloud 4l2t4` bank row on Dec 7 (`bank/2026-12.md`,
`^bank-8b06d52a`). The work is all in the Bob vault (`~/bob`) and uses bob's own
writers. **No bob-cli source changes.**

When done:

- A new subscription record exists in the `subscriptions` album with needles that match
  every Google Cloud reload, not just this one.
- The Dec 7 row (and, when `google_one` is on, the Nov 16 Google One row) carries the
  `🔁` subscription link that import would have written.
- `bob bank check` no longer proposes the Google candidates.
- Album tracks are refreshed by `bob albums sync`.
- A follow-up bead records the candidate-needle defect found along the way.

## What the research established

**The charge.** The bank journal (`~/bob/.bob/bank/*.jsonl`) has two matching debits,
both exactly `$20.00`:

| Posted     | Raw description (masked)                                | Marker                          |
| ---------- | ------------------------------------------------------- | ------------------------------- |
| 2026-10-05 | `GOOGLE *CLOUD KLCW PURCHASE 10/03 g.co/helppay# …`     | purchase, `before_start`        |
| 2026-12-07 | `Google CLOUD 4L2T4 RECURRING PAYMENT 12/05 650-•••• …` | recurring, row `^bank-8b06d52a` |

There was no November charge. The token after `CLOUD` (`KLCW`, `4L2T4`) is a per-payment
ID: the Dec 5 receipt lists the payment ID as `CLOUD 4L2T4W`. So a needle must stop at
`CLOUD`.

**What it pays for.** Two Google Payments emails explain the charges:

- Oct 3, "Google Cloud Platform & APIs: Auto-reload is on".
- Dec 5, "Payment received … Payment for: Google Cloud".

Together they show prepaid **Gemini API credits** on Google Cloud. The account
auto-reloads $20 when the balance falls below $5, with a $40 monthly charging limit.
Credits can only be used with Gemini API and expire a year after purchase. So the charge
follows usage, not a fixed plan:

- `pricing: variable`.
- `cadence: monthly` is the closest allowed value, given the monthly cap and the
  usage-driven timing.

**Why the existing hint is wrong.** `bob bank check -f json` already emits a
`bank_subscription_candidate` with
`bob records new subscription 'Google Cloud 4l2t4' … -s 'match=Google Cloud 4l2t4'`.
That needle includes the per-payment ID, so it would miss the next reload. Do not paste
that hint.

**Google One gap.** The record `subscriptions/google-one.md` has needles
`GOOGLE *GOOGLE ONE` and `GOOGLE ONE`. The Nov 16 charge posted as
`Google GOOGLE*ONE RECURRING PAYMENT …`, which matches neither. As a result:

- `bob bank subscriptions` shows Google One's latest charge as Oct 15.
- `bob bank check` proposes a `Google Google*one` candidate.

**Baseline.** These were all true at planning time (2026-12-08):

- `bob albums sync -d` planned zero changes.
- `bob vault-sync status --json` was clean.
- The cash task is `[/]` (In Progress), linked from today's Pomodoro in
  `2026/20261208.md`.

**Governing decisions.**

- `decisions:album-tracks-are-stored-projections`: `bob albums sync` is the only writer
  of `subscriptions/tracks/**`, and `bob records` never writes them. So run the sync
  after the record writes, and never hand-edit track pages.
- `decisions:task-block-anatomy`: task blocks are bob-classified. This plan leaves the
  `^new-goog-subscription` block (its LINKS line and WORK LOG) and today's Pomodoro
  untouched. Bryan closes the task through his own gesture.

## Steps

Run every command from outside the vault, with no `-b` flag (bob defaults to `~/bob`).
Stop and report instead of improvising if any precondition or expected output differs.

### 1. Preconditions

- `bob vault-sync status --json` shows no `last_error` and no conflicts.
- `git -C ~/bob status --porcelain` is empty or only lists unrelated in-flight notes. Do
  not commit or revert anything you did not write.
- `bob albums sync -d -f json` plans zero changes (`changes` is empty). If it plans
  changes, note which paths so step 4 can tell them apart.
- `grep -n 'bank-8b06d52a' ~/bob/bank/2026-12.md` shows exactly
  `- [x] $20.00 Google Cloud 4l2t4 [cat:: tech] ^bank-8b06d52a`.
- `ls ~/bob/subscriptions/` contains no `gemini-api.md` or `google-cloud.md`.

### 2. Create the record

Use the `title` decision for the title and stem. Use the `status` decision for
`status=`. Preview with `-d`, check the output, then run it again without `-d`.

```bash
bob records new subscription 'Gemini API' -S gemini-api \
  -s status=to_decide -s amount=20 -s cadence=monthly -s pricing=variable \
  -s 'match=GOOGLE *CLOUD' -s 'match=GOOGLE CLOUD' -s category=tech \
  -s url=https://console.cloud.google.com/billing \
  -n 'Seeded from the bank journal: 2 charges of $20.00 since Oct 2026, posted Oct 5 as GOOGLE *CLOUD KLCW (purchase) and Dec 7 as Google CLOUD 4L2T4 (recurring payment). The trailing code is a per-payment ID, so the needles stop at CLOUD.' \
  -n 'Google Payments mail (Oct 3 auto-reload notice, Dec 5 receipt): prepaid Gemini API credits on Google Cloud Platform & APIs. Auto-reload adds $20 when the balance falls below $5, capped at $40 a month; credits expire a year after purchase.' \
  -n 'Monthly cadence with usage pricing is a fit, not a plan: reloads follow Gemini API usage and came two months apart so far. Keep or cancel remains undecided.'
```

> [!decision] title = google_cloud Use `'Google Cloud' -S google-cloud` and link
> `[[subscriptions/google-cloud|🔁]]` wherever this plan says `gemini-api`. The record
> notes stay the same. In step 5, the Dec 7 payee becomes `Google Cloud`, and the review
> note opens with
> `The Google Cloud charges are now tracked as [[subscriptions/google-cloud|Google Cloud]]:`.

> [!decision] status = active Use `-s status=active`. Replace the last note's final
> sentence with `Kept on purpose: auto-reload was turned on deliberately on Oct 3.`

**Expected dry-run output:**

- The note has `parent: "[[subscriptions]]"`, `type: "[[record]]"`, `pricing: variable`,
  the two quoted needles, `category: "tech"`, and the URL.
- The walk line reads `‹ Dynalist · ↑ Subscriptions · GitHub Copilot ›` for Gemini API.
  For Google Cloud it falls between GoDaddy and Google One.
- The diff touches only the `[!records]` index in `subscriptions.md`, plus the two
  neighbours' walk lines.
- The new link uses the explicit `gemini-api` stem, not the default `gemini_api`.

Do not add `renews:`, because reloads are usage-driven.

### 3. Fix Google One's needles (only when `google_one` is on)

Repeated `-s match=` replaces the whole list, so repeat both existing needles. Preview
with `-d`, then run:

```bash
bob records update subscription google-one \
  -s 'match=GOOGLE *GOOGLE ONE' -s 'match=GOOGLE ONE' -s 'match=GOOGLE*ONE' \
  -n 'Added the GOOGLE*ONE needle: the Nov 16 charge posted as Google GOOGLE*ONE and went unmatched.'
```

> [!decision] google_one = no Skip this step, the Nov 16 row edit in step 5, and the
> Google One checks in step 7.

### 4. Refresh the album tracks

Run `bob albums sync -d`. The plan should touch only pages under
`subscriptions/tracks/`:

- `status/to_decide.md`, or `status/active.md` under `status = active`.
- `cadence/monthly.md`.
- `status/active.md` again when `google_one` is on, for Google One's new needle and
  note.

If it would touch anything outside `subscriptions/` that the step 1 baseline didn't
already show, stop and report. Otherwise run `bob albums sync`. It makes its own scoped
`albums: sync (N notes)` commit.

### 5. Hand-edit the bank rows and the album's review notes

Use exact-string edits. If a line no longer matches byte for byte (because Bryan edited
it), skip that line and report it. Change only these lines.

- `~/bob/bank/2026-12.md`. This sets the payee to the record title and adds the link,
  which is what import tier 2 writes for a matched row:
  - Before: `- [x] $20.00 Google Cloud 4l2t4 [cat:: tech] ^bank-8b06d52a`
  - After:
    `- [x] $20.00 Gemini API [cat:: tech] [[subscriptions/gemini-api|🔁]] ^bank-8b06d52a`
- `~/bob/bank/2026-11.md` (only when `google_one` is on):
  - Before: `- [x] $19.99 Google Google*one [cat:: tech] ^bank-a3c203e3`
  - After:
    `- [x] $19.99 Google One [cat:: tech] [[subscriptions/google-one|🔁]] ^bank-a3c203e3`
- `~/bob/subscriptions.md`: append one bullet to the end of the authored
  `## Review notes` list. Do not edit the earlier 2026-11-15 note that omitted Google
  Cloud; it is history. Do not touch the bob-owned `[!records]` callout.
  - `- 2026-12-08: Google Cloud is now tracked as [[subscriptions/gemini-api|Gemini API]]: the Oct 5 and Dec 7 $20 charges are Gemini API prepaid-credit auto-reloads ($20 below a $5 balance, $40 monthly cap), so the earlier "single charge" omission no longer holds. Google One gained a GOOGLE*ONE needle after its Nov 16 charge went unmatched.`
  - When `google_one` is off, drop the last sentence.

Then commit these hand edits:

```bash
bob vault-sync run -m "bank: link Google subscription rows (cash#^new-goog-subscription)"
```

The apollo background service may commit them first with a generated message. That is
fine. Either way, confirm with `git -C ~/bob log --oneline -5 --stat` and
`bob vault-sync status --json` (no `last_error`, no conflicts, no `task_losses`).

### 6. Leave the task alone

Do not touch:

- The `^new-goog-subscription` line or its children in `cash.md`.
- Today's Pomodoro in `2026/20261208.md`.
- `bob.md#^create-and-link-bank-subs`. The bank-row-panel feature is separate plugin
  work that this manual fix motivates; it does not replace it.

Bryan closes the cash task himself.

### 7. Verify

- `bob bank check -f json`:
  - No `bank_subscription_candidate` whose title starts with `Google Cloud` or
    `Google Google*one`.
  - No new `bank_subscription_match_invalid`, `bank_subscription_overlap`,
    `bank_subscription_category_unknown`, or row-grammar findings on the edited lines.
  - The Wispr and Walgreens candidates may remain. They are out of scope.
- `bob bank subscriptions -f json`:
  - The new record sits in the chosen status group with `charges.count == 2`.
  - Its latest charge is `2026-12-07`, `journal_only: false`, path `bank/2026-12.md`.
  - Only when `google_one` is on: Google One shows `charges.count == 7`, with latest
    `2026-11-16` on `bank/2026-11.md`.
- `bob records check subscription` and `bob albums check` report no new errors or
  warnings. `bob albums sync -d` plans zero changes.
- `git -C ~/bob status --porcelain` shows none of the files this plan touched.

### 8. File the discovered bob-cli defect

Use `/sase_new_task` to file a `bug` task bead (it checks for duplicates). Write the
description from this evidence:

- **What happens.** `bob bank check` subscription candidates use the whole cleaned payee
  as the proposed `match` needle. This is `candidate_needle` in
  `src/native/bank/check_subscriptions.rs`: it returns the title whenever
  `validate_needle` accepts it.
- **Why it's wrong.** For Google Cloud the payee keeps a per-payment ID
  (`Google Cloud 4l2t4`), so the paste-ready `bob records new` hint would create a
  needle that misses every later reload.
- **A related gap.** Candidate grouping keys on the journal merchant, so the same
  subscription's earlier charge (`GOOGLE *CLOUD KLCW`) lands in a separate group.
- **Size.** Suggest `medium`. The root cause is known; choosing which tokens count as
  volatile is the open design question.

## Out of scope

- Any bob-cli, bob-plugins, or bob-mac-capture code change. The defect is filed, not
  fixed.
- The `create-and-link-bank-subs` bank-row-panel feature.
- The Wispr and Walgreens candidates.
- Changing Google Cloud billing or auto-reload settings. No provider account is touched.
