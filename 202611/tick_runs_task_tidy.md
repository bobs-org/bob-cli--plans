---
tier: tale
title: bob tick runs bob task tidy
goal:
  bob tick's new tidy step repairs open task blocks on its own cadence and never touches
  a note that is still being edited.
size: medium
decisions:
  cadence:
    ask: How often should tick's tidy step run by default?
    choices:
      quarter_hour:
        Drift is fixed 10–25 min after a note goes quiet, in the same pass as projects
        and tasks
      every_tick:
        Drift is fixed 10–15 min after a note goes quiet; every 5-min tick also locks,
        syncs, and scans
      hourly:
        Drift can linger up to 70 min after a note goes quiet; the safer period if
        settle is off
    default: quarter_hour
    why:
      Settle, not the period, keeps tidy off live edits; 15m is tick's existing upkeep
      pace
    answer: quarter_hour
  settle:
    ask:
      Should tidy leave notes edited in the last 10 minutes for a later run (new
      `--settle` flag)?
    default: true
    why: Writers already file children in zones, so drift sits in the note being edited
    answer: true
  decision_record:
    ask: Should the work add a decisions record that makes automatic task tidy policy?
    memory:
      - decisions
      - decisions:tick-tidies-quiet-task-blocks
    default: false
    answer: false
proposed_by: bbugyi200.apollo.gh
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-11-29 16:23:04
status: wip
---

# `bob tick` runs `bob task tidy`

## Goal

Add an eighth `bob tick` step, `tidy`, that runs `bob task tidy -a` on its own cadence
on the writer host (the Mac). Layout drift in open task blocks then gets fixed without
Bryan running the command by hand. The step must never reorder a block that Bryan is
still editing.

Background: research:202611/bob_tick_runs_task_tidy.md found that tick never runs tidy.
Tick runs a fixed seven-step catalog (`src/native/tick/catalog.rs`). `tick.steps`
rejects unknown names. The docs promise that nothing reorders a block in the background.
This plan reverses that promise on purpose and keeps the rest of the tidy contract.

Governing decisions: decisions:bob-cli-releases-ride-a-daily-train (never edit the
`Cargo.toml` version or `CHANGELOG.md`; this change is additive, so its subject has no
`!`) and decisions:decision-rules-are-read-at-planning-time.

## Choosing the period

These facts were measured while planning:

- **No deadline.** Block order is "never a validity rule" (`docs/task-requirements.md`
  §3), so nothing depends on it for correctness. Tidy is not like snooze, where minutes
  matter.
- **Drift comes from hand edits.** Every Bob writer (capture, gcal, gmail, gkeep, refs,
  reconcile, Mac capture, and the plugin twins) places a new child in its zone through
  `task_block_layout`. Drift therefore comes from hand edits in Obsidian (plus rare sync
  merges), which means it sits in the block Bryan is editing right now. That is the
  worst place for a background reorder. Any fixed period can land in the middle of an
  edit, so the period alone cannot make tidy safe.
- **Runs are cheap.** A full dry run (`bob task tidy -f json`) took 0.85 s on apollo for
  5,857 notes and 613 open tasks, and found 0 repairs (the vault is tidy today).
  `bob task tidy -a` always takes `bob_sync.lock` and runs one vault-sync pre-sync. It
  commits and post-syncs only when it repairs something. The Mac's LaunchAgent already
  runs `bob vault-sync -q` every 15 s (`docs/vault-git-sync.md`), which is 240 syncs an
  hour. A run every 15 minutes adds 4 an hour (about 1.7%), and a run every 5 minutes
  adds 12 (5%).
- **Placement.** Cron runs `bob tick` on the Mac every 5 minutes (`*/5`). snooze runs
  every 5 minutes, gcal and gmail hourly, and refs, projects, and tasks every 15
  minutes.

The plan therefore separates the two concerns:

- The settle guard (decision `settle`) keeps tidy out of any note whose file changed in
  the last 10 minutes. This removes the risk of moving lines while Bryan types, whatever
  the period.
- With that guard in place and runs this cheap, the period only sets how long drift
  lingers. The recommended default is `15m` (decision `cadence`). It joins the
  quarter-hour upkeep pass right after `tasks`, so a note is tidied about 10–25 minutes
  after its last edit. The 5-minute ticks between those passes stay snooze-only.
- `5m` would also work, but it makes every tick take the lock, sync, and scan the vault
  to save at most 10 minutes.
- `1h` only earns its slower pace when there is no guard.
- `1d` is not offered: drift would stay visible all day, and a daily pass belongs in
  `bob nightly`.

The accepted `cadence` sets one constant: `quarter_hour` is `Interval(15)` / `15m`,
`every_tick` is `Interval(5)` / `5m`, and `hourly` is `Interval(60)` / `1h`. Use that
value everywhere this plan writes `15m` for tidy (the catalog, help row, docs, config
reference, tests, and the decisions record).

> [!decision] settle = no Skip Step 3 and the `--settle` parts of Steps 4–6. The argv
> becomes `task tidy -a -f json`, and the docs say that a tidy run can reorder a block
> you are editing. Choose `cadence = hourly` with this branch.

## Step 1: the `tidy` step in the tick catalog

In `src/native/tick/catalog.rs`, append a `STEPS` entry after `tasks`, so tidy runs
last:

- name `tidy`
- not intake
- default `Cadence::Interval(15)` (decision `cadence`)
- ceiling 10 minutes, the same as `projects`, which uses the same `run_locked` lifecycle
- argv `["task", "tidy", "-a", "--settle", "10m", "-f", "json"]`
- `no_gate`
- `adapters::tidy`

Tidy does not depend on today's daily note, so it gets no readiness gate. Tidy runs last
so that it sees the vault after every other step has written. The argv is static, so
`bob tick tidy` and `bob tick -a` also keep the settle guard. `bob task tidy -a` stays
the way to repair everything right now.

## Step 2: tidy keeps its own cadence

Today `run.rs` treats every non-intake step as a derive step:

- An intake run that starts pulls it forward (`follows_intake`).
- The step gets `follow_up_pending`.

Tidy must not follow intake. Intake writers place children in their zones, so new intake
never creates drift. Following intake would also make the cadence meaningless: tidy
would run after every hourly gcal and gmail run and every refs scan.

Add `follows_intake: bool` to `StepSpec`, set as follows:

- `true`: `snooze`, `projects`, `tasks` (behavior unchanged)
- `false`: the four intake steps and `tidy`

Use the field everywhere `run.rs` now uses `!step.intake` / `!s.intake` for derive
logic:

- the `derive` argument of both `schedule::decide` calls
- the `pending_before` filter
- the follow-up-pending reset after a started run

The checks that mean "this step is intake" (`intake_ran`, setting and rolling back
pending flags) keep using `intake`. A tidy row's run reasons are therefore only `due`,
`never_ran`, `named`, or `all`.

## Step 3: `bob task tidy -s/--settle DURATION` (decision `settle`)

In `src/native/task_tidy/command.rs`:

- Add `-s, --settle DURATION`, keeping the options alphabetical. Help text: "Leave notes
  changed within DURATION (e.g. 10m, 1h) for a later run".
- Accept `<N>m` or `<N>h`, from 1 minute to 24 hours. Any other value is a clap usage
  error (exit 2).
- In `plan_vault`, compare each selected note's file mtime with the current system time.
  A note that changed within the window still counts in `notes_scanned` and is still
  planned with `tidy_note`, but it is never edited. Treat an mtime in the future as
  recent. When the plan for such a note would repair something, record its path in
  `context.settling`.
- The filter runs in both the dry run and `-a`. In `-a` it applies to the replan after
  pre-sync, so a note that the pre-sync just pulled waits for a later run.
- JSON (additive; `schema_version` stays 1):
  - top-level `settle`: the given duration string, or `null`
  - `counts.notes_settling`
  - `settling`: a sorted list of vault-relative paths
- Human output: one line after the summary, for example
  `! 1 note changed in the last 10m left for a later run: bob.md`. List up to 5 paths,
  then `…`.
- A ROUTE that names a settling note is reported as settling, not refused.
- Update the `long_about` and `after_help` examples to mention `-s 10m`.

## Step 4: the `adapters::tidy` adapter

In `src/native/tick/adapters.rs`, follow the shape of `projects` and `tasks`.

On nonzero exit, check in this order:

1. `contention_wait`: `lock_busy` becomes a `vault_busy` wait that does not consume the
   interval.
2. `offline_wait`: a pre-sync `sync_failed` with `kind: network` becomes `offline`.
3. A tidy-only mapping: error code `stale_note` (a note was edited between plan and
   write) becomes `Waiting`, reason `inputs_changed`, summary
   `notes changed during tidy · retrying`, and it consumes the interval. This matches
   the documented `inputs_changed` rule.
4. `generic_ok`: anything else fails.

Do not add `stale_note` to the shared `contention_wait`, because that would change how
`projects` behaves.

On exit 0, build the summary with `counts()` from `counts.tasks_changed` (`task tidied`
/ `tasks tidied`), `counts.notes_settling` (`note settling`), and the number of
`warnings` (`warning`), for example `2 tasks tidied · 1 note settling`. With nothing to
report, the summary reads `no changes`. The outcome is `Ok`, and the run consumes the
interval. Warnings (an unsafe planned repair left unchanged, or a post-sync warning)
stay `Ok` so they do not mail every 15 minutes, but the count stays visible in
`bob tick -s`.

## Step 5: tick CLI surface

In `src/native/tick/mod.rs`:

- Add `tidy` to the STEP `value_parser`.
- Add `→ tidy` to the `about` chain.
- Add this `AFTER_HELP` row:
  `tidy      bob task tidy -a    15m · 10m  repair task blocks in notes quiet for 10m`.
- Update the module doc comment in `src/native/task_block_layout.rs` (line 15, "never a
  silent reorder").

Run `just docs-gen` to regenerate `docs/reference/cli/tick.md`, the task tidy reference
page, and any help snapshots.

## Step 6: contracts and docs

- **`docs/tick.md`:**
  - Add tidy to the intro list.
  - Add table row 8: `tidy` · `bob task tidy -a --settle 10m` · `15m` · 10m.
  - Extend the order paragraph: tidy runs last, and intake never pulls it forward.
  - Add `tidy: 15m` to the config example.
  - Add a short paragraph under "Scheduling and gates" covering the 10-minute settle
    window, `stale_note` → `inputs_changed`, that done and cancelled tasks and `done/`
    are never touched, and that `bob task tidy -a` repairs everything right now.
  - Add a "Task block tidying" link under "Related command contracts".
- **`docs/task-requirements.md`:**
  - In §3, rewrite "Order is a writer rule plus an explicit `bob task tidy`. It is never
    a validity rule and never a silent reorder." as: order is a writer rule plus
    `bob task tidy`, which runs on request and from bob tick's `tidy` step; it is never
    a validity rule.
  - In §3, rewrite "Hand edits in Obsidian are never reshuffled. `bob task tidy` fixes
    drift on request." as: hand edits are never reshuffled while they are fresh; tick
    tidies a note once it has been quiet for 10 minutes, and `bob task tidy` fixes drift
    on request.
  - In §3.4, replace "Nothing else ever reorders a block: no writer, no
    `bob task reconcile`, and no background pass." with: tick's `tidy` step is the only
    background caller; no writer and no `bob task reconcile` ever reorders a block.
  - In §3.4, document `--settle`, `settle`, `counts.notes_settling`, and `settling`.
- **`docs/reference/configuration.md`:** add the row `tick.steps.tidy` | Cadence |
  `15m`.
- **`docs/reference/json-outputs.md`:** in the `bob task tidy` row, add the settle
  fields.
- **`docs/vault-git-sync.md`:**
  - In "Mac scheduled maintenance", update the step chain and the cadence sentence.
  - Add `bob task tidy -a` to the list of commands that share `bob_sync.lock`.

## Step 7: decisions record

> [!decision] decision_record Skip this step unless the decision was accepted.

Use `/sase_memory_write` to create
`sase/memory/decisions/tick-tidies-quiet-task-blocks.md` with
`metadata.status: accepted`, `decided:` set to the landing date, and the Applies to /
Claim / Why / Cost / Reopens when shape. Then run `sase memory init`.

- **Applies to:** bob-cli and the vault.
- **Claim:** tick's `tidy` step runs `bob task tidy -a` on the writer host every 15
  minutes and leaves notes changed in the last 10 minutes for a later run. It is the
  only background reorder. Writers and reconcile still never reorder a block.
- **Why:**
  - On-request tidy left drift in place indefinitely.
  - Drift comes only from hand edits, so a fixed period alone cannot avoid the note
    being edited.
  - A run costs about one vault-sync on a Mac that already syncs every 15 s.
  - Cite research:202611/bob_tick_runs_task_tidy.md and this plan.
- **Cost:**
  - Automatic tidy can hide a writer that files children out of zone; that shows up only
    as a tick summary count.
  - A note pulled from another host waits at least 10 minutes.
  - The vault gets one more `bob_sync.lock` holder every 15 minutes.
- **Reopens when:**
  - Tick summaries show Bob's own writes being tidied.
  - Tidy moves lines that Bryan is still working on.
  - Obsidian stops updating mtimes on save.

Adjust the period and settle wording to match the accepted `cadence` and `settle`
answers.

## Tests

- **`src/native/tick/config.rs`:**
  - `tidy` defaults to `Interval(15)`.
  - `tick.steps.tidy: off`, `manual`, and `1h` parse.
- **`src/native/tick/adapters.rs`:**
  - Add `tidy` to the `lock_busy`, `inputs_changed`, and offline loops.
  - `stale_note` → `inputs_changed` wait that consumes the interval.
  - A summary from a real tidy JSON shape (`2 tasks tidied · 1 note settling`;
    `no changes`).
  - `verify_failed` fails.
- **`tests/cli/tick.rs`:**
  - The fake `step.py` maps argv `task tidy` to `tidy` and `task reconcile` to `tasks`.
    Today it keys on `argv[1]` alone.
  - The cadence walk expects `tidy` after `tasks` at every quarter hour.
  - A test that intake never pulls tidy forward: with `tick.steps.tidy: 1d`, a refs run
    pulls projects and tasks forward but not tidy, and tidy has no `follow_up_pending`.
  - `FAKE_JSON_TIDY` summaries.
  - Help and completion list `tidy`.
  - Refresh the `tests/fixtures/tick/*.txt` snapshots.
- **`tests/cli/task_tidy.rs`:**
  - `--settle 10m` skips a drifted note whose mtime is now and reports it in `settling`
    and `counts.notes_settling`.
  - It repairs the same note once its mtime is an hour old. Set it with
    `std::fs::File::set_modified`; no new dev-dependency is needed.
  - It applies in both the dry run and `-a`.
  - Bad durations (`0m`, `25h`, `10`, `10s`) exit 2.
  - Without `--settle`, output is byte-identical to today apart from `settle: null`,
    `counts.notes_settling: 0`, and `settling: []`.

## Verification

1. `just check` and `just docs-check` pass.
2. `bob task tidy --settle 10m -f json` against the real vault on apollo is read-only.
   It should report 0 repairs and no failures. Note any `settling` entries.
3. `BOB_DIR=<scratch copy> bob tick -d -f json` shows a `tidy` row with cadence `15m`
   and `would_run: true` on the first run.
4. Do not edit the Mac crontab. Cron already runs `bob tick`. The new step starts once
   the Mac's `bob` is rebuilt from master.

## Out of scope

- Changing the `bob task tidy -a` lock/pre-sync lifecycle.
- Changing snooze's follow-up behavior.
- Adding a tidy step to `bob nightly`.
- Making the settle window configurable in `tick:`.
