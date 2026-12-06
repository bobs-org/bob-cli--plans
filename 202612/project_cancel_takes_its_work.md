---
tier: epic
title: Project cancel takes its work
goal: "Canceling a project's ^prj cancels every open task in its note and its open
  sub-projects in the same gesture, and each task says why. Reopening the project brings
  that work back exactly as it was, with no Bob log left behind, unless you have since
  given a task your own reason.

  "
decisions:
  live_cancel:
    ask: Who should do the live sase_blog_drafts cancel that the task asks for?
    choices:
      bryan:
        The agent rehearses on a vault copy, then you cancel ^prj with the Task Card
        yourself
      agent:
        The agent rehearses, then cancels sase_blog_drafts live with bob projects cancel
    default: bryan
    why: The Task Card gesture is the real acceptance test, and only you can drive it
    answer: bryan
  decision_record:
    ask:
      Should the plan record this policy as a new
      decisions:project-cancel-takes-its-work record?
    memory:
      - decisions
    default: false
    answer: true
phases:
  - id: planner
    title: Cascade and restore planner
    depends_on: []
    size: medium
    description:
      "planner: Build the pure Rust project_cancel module. It works out membership
      across the project tree, writes the cascade (status, cancelled date, Cancel Log
      entry, lane tail, Pomodoro link prune, recovery of outside dependents), recognizes
      untouched cascade entries, and plans the restore that runs on every sync pass,
      including re-deriving Blocked. It returns refusals with fixture tests."
  - id: sync
    title: bob projects sync cascades and restores
    depends_on:
      - planner
    size: medium
    description:
      "sync: Wire the planner into bob projects sync. Cascade when a ^prj turns
      canceled, restore on every run, and keep a refused project pending. Add JSON
      events and human lines, add -o/--offline, and rewrite the docs/projects.md cancel
      contract as a ! break."
  - id: guards
    title: Reconcile, archive, Gmail, and move guards
    depends_on:
      - planner
    size: medium
    description:
      "guards: Reconcile holds the residents of a project whose cascade is still
      pending. Archive skips rows that still carry an untouched cascade entry. Gmail
      reopen refuses a task canceled with a project that stays closed. bob task move
      refuses to move tasks into a closed project. Update the matching docs."
  - id: commands
    title: bob projects cancel and reopen
    depends_on:
      - sync
    size: medium
    description:
      "commands: Add bob projects cancel and bob projects reopen. Each one edits the
      ^prj line and runs the sync pipeline in a single guarded transaction, with an
      authoritative --dry-run preview, refusals, JSON with write_images, readable human
      output, help, and docs."
  - id: writers
    title: Rust cancel writers settle projects
    depends_on:
      - sync
    size: medium
    description:
      "writers: Stop recovering residents when a project is canceled (flip the locked
      tests). Capture cancel labels, capture offer verdicts, and bob task relate settle
      project lifecycles after they commit. bob task merge refuses a ^prj that still has
      open work. The ^prj cancel copy changes from 'stay open' to 'takes … with it', and
      the offer_close vectors move to match. This is a ! break."
  - id: lifecycle-api
    title: Ledger-tools project lifecycle API
    depends_on:
      - commands
    size: small
    description:
      "lifecycle-api: Add a desktop-only api.projectLifecycle to bob-ledger-tools
      (capability, preview, cancel, reopen, settle). It saves dirty editors, then spawns
      bob projects with -o -f json. Includes tests."
  - id: task-card
    title: Task Card project cancel
    depends_on:
      - lifecycle-api
    size: medium
    description:
      "task-card: In bob-navigation-hotkeys, Task Card x on a lone ^prj shows bob's
      cascade preview, needs a second ↵ for large or multi-note cascades, applies
      through bob, and ends with a notice that has a guarded Undo. Every other nav ^prj
      cancel writer settles. Relation-stage copy flips, the move picker drops terminal
      projects, and the mobile fallback still works."
  - id: cycler
    title: Cycler project cancel and reopen
    depends_on:
      - lifecycle-api
      - writers
    size: medium
    description:
      "cycler: In task-status-cycler, Alt+[ into Cancelled and Alt+] out of it on a ^prj
      go through bob. Ranges, transclusions, and rescues settle. Remove resident
      recovery on cancel, fix the local fallback so it adds and strips [cancelled::],
      copy the offer_close vectors, and stay within the bundle budget."
  - id: acceptance
    title: Rehearsal, docs pass, and live verification
    depends_on:
      - guards
      - writers
      - task-card
      - cycler
    size: small
    description:
      "acceptance: Install bob, deploy the plugins, rehearse the whole round trip on a
      disposable vault clone with the sase_blog_drafts topology, check idempotency and
      the docs, then do the live step chosen in the live_cancel decision."
proposed_by: bbugyi200.athena.1kg
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-06 09:02:21
status: wip
---

- **PROMPT:**
  [prompts/202612/project_cancel_takes_its_work.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/project_cancel_takes_its_work.md)

# Plan: Project cancel takes its work

`bob#^fix-project-cancel` asks for three things. Canceling a project's `^prj` should
cancel its child tasks at the same time. Reopening the `^prj` should reverse those
cancels and leave no cancel-log bullet behind. And every child should say clearly that
it was canceled because its project was. The consolidated research
(`research:202612/project_cancel_takes_its_work/project_cancel_takes_its_work__final.md`)
found that today's behavior is the opposite of what is wanted. Cancel reuses the Done
recovery path. That path strips `#prj_is_blocked` and unblocks residents, which then
come back as Ticklers. Bryan has cancelled every resident by hand after every project
cancel so far (8 projects).

This epic puts one rule into practice:

> Canceling a project cancels its open work with it, and each task says so; reopening
> the project brings that work back as it was, unless you have since given the task your
> own reason.

Bryan has accepted every requirement in the research report's §§4–7. This plan adopts
them, settles that report's §8 open questions, and changes one implementation choice:
instead of a JavaScript twin, the plugins hand the work to bob (see
[Architecture](#architecture-one-authority-no-twin)).

## Design (the shared contract for every phase)

### Architecture: one authority, no twin

- **bob-cli owns the only implementation.** A pure Rust planner
  (`src/native/project_cancel/`) decides membership, writes the cascade, recognizes
  Bob's cascade entries, and plans restores.
  - `bob projects sync` applies it as the always-on backstop.
  - `bob projects cancel|reopen` expose it as gestures.
  - The Rust cancel writers (capture, `bob task relate`) _settle_: they run the same
    sync core right after their own commit.
- **Plugins delegate on desktop and never plan a cascade.** They call bob through a new
  bob-ledger-tools API. The `api.taskRelate` / `api.taskMerge` delegation, with its
  guarded Undo, is the existing precedent.
- **Why not the research's JS twin.**
  - The cascade spans several notes, and restore is an invariant over the whole vault.
    Keeping two engines in lock-step through vectors is the drift risk that
    `decisions:task-block-anatomy` warns about.
  - task-status-cycler has about 2.5 KB of bundle headroom left.
  - A whole-vault `bob projects sync --dry-run` takes about 0.2 s on athena, which is
    fast enough for a gesture preview.
- **Without bob** (mobile, missing binary, older bob): plugins write the `^prj` line the
  way they do today and say that the open tasks follow on the next `bob projects sync`.
  The `bob tick` projects step runs every 15 minutes and finishes the cascade or
  restore.
- **Mac Capture needs no change** (`decisions:mac-capture-is-a-thin-client`). It already
  renders bob's completion and result strings. New capture JSON is additive only.

### Terms

- **Member.** The rows P's cascade covers. When project **P**'s `^prj` becomes canceled,
  P's members are:
  - every open `#task` (`[ ]`, `[*]`, `[/]`, `[?]`) resident in P's note at any nesting
    depth, other than the `^prj` line itself;
  - plus the open `^prj` of each direct child project of P. A direct child is one whose
    scalar `parent:` resolves to P under the existing rule in
    `project_dependencies::tree`.

  A child project's own residents are cancelled through that child's own edge, in the
  same pass (see below), so every cascade entry names the `^prj` of the note it sits in
  or of that note's parent.

- **Hidden rows, blocked rows, and recurring rows are still members.** Rows tagged
  `#hide`, rows with their own `dependsOn` or a future `scheduled`, and recurring rows
  are all included. Recurring rows are cancelled in place, and no next occurrence is
  created.
- **Never members:**
  - rows that are already closed (`[x]`, `[-]`);
  - requirement checkboxes (`decisions:task-reqs-are-met-with-their-task`);
  - note bullets and drawers;
  - transcluded targets (only the wrapper line is a resident);
  - Event Tasks;
  - `[root::]` attribution;
  - tasks in other notes;
  - child projects that are already Done or Canceled, together with their whole subtree.
- **Cascade entry.** A Bob-owned Cancel Log row. Its grammar is below.
- **Pristine cascade entry.** The task's newest Cancel Log entry (the first entry under
  its direct-child `❌ **CANCEL LOG**`) is pristine when all of these hold:
  - it matches the cascade grammar exactly, with a strict minute stamp;
  - its link resolves through the `NoteIndex` to the expected note: the task's own note
    for a resident entry, or the resolved `parent:` of the task's note for a `^prj`
    entry;
  - its kind matches the row: a resident entry sits on a non-`^prj` task, a parent entry
    on a `^prj`;
  - for a `[-]` row, `[cancelled:: D]` is present and D equals the date part of the
    entry's stamp.

  An entry that was edited, reworded, hand-moved, or sits under a newer entry is not
  pristine. "Your words win."

- **Pending cascade.** A project whose `^prj` is `[-]` while its frontmatter `status:`
  is not `canceled`.
  - Frontmatter `status` is Bob's memory of the last lifecycle state it acted on
    (`PrjTask::target_status` already compares the two), so this pair is the edge
    detector.
  - The cascade **fires once**, on that edge. This is the house cancel rule CL1,
    `docs/task-relations.md` §17.

### The cascade write

For each member, a cascade writes exactly the following and nothing else:

- Set the checkbox to `[-]`.
- Upsert `[cancelled:: D]` before any trailing `^id`, reusing
  `task_cancel::line::upsert_cancelled_date`.
  - **D comes from the cascade stamp's own date.** It is never taken from a separately
    computed "today", so the pristine date check always holds for Bob's own writes.
    (Sync uses a tick-boundary date, and the two could disagree around midnight.)
- Create the cascade entry, or prepend it to an existing Cancel Log.
  - The placement rules are those of `task_cancel::line::edit_source_create_log`: a new
    log becomes the first direct child, and an existing log gets the entry prepended,
    newest first.
  - Older log history is preserved byte for byte.
- Strip `#prj_is_blocked`. Restore derives it again when needed.

The cascade also has two side effects, both planned in the same result:

- **Today's Pomodoro links are pruned.** Live links to every cascaded identity under
  today's open Pomodoros are removed through `task_cancel::prune::prune_daily`, using
  the identity set. Authored notes and recorded time are kept
  (`decisions:consumption-keeps-notes-and-recorded-time`). Restore never rebuilds these
  links.
- **Outside dependents recover.** A task outside the cascaded set that depended on a
  cascaded task, or on the `^prj`, recovers through `plan_recovery_only`, exactly as any
  cancel recovers dependents today:
  - `[unblocked::]` follows the existing WRITE rules;
  - no successor offers are made (`decisions:unblocked-tasks-are-offered`);
  - the `cancelled_projects` set is empty, so no resident is recovered;
  - `dependsOn` bytes stay, so the next reconcile blocks those tasks again after a
    restore.

**One gesture or one sync run shares one stamp** across all of its entries
(`decisions:task-log-entries-are-stamped-at-write`).

**Descendants compose through edges.** Cancelling P cancels the `^prj` of each open
direct child C, writing the parent entry. C is then a pending cascade in the same
overlay, so in the same pass its residents get entries that name C, and its own open
children follow. The process works top-down to a fixed point and is bounded by the
existing depth limit of 16.

**Refusals and counts cover the whole closure up front.** The planner computes the full
closure before writing anything. Refusals are checked against that closure, and the
counts reported for a gesture are summed over it.

### Cascade entry grammar (a machine contract)

```text
- *YYYY-MM-DD HH:MM* — 📁 project canceled · [[NOTE#^prj|NOTE]]            resident row
- *YYYY-MM-DD HH:MM* — 📁 parent project canceled · [[PARENT#^prj|PARENT]]  a child's ^prj
```

- **The lane tail.** It is ` · was Next` when the row was `[*]` and ` · was In Progress`
  when it was `[/]`. No tail is written for `[ ]` or `[?]`. Ready is the default, and
  Blocked is derived again on restore.
- **Why a tail, and why only for these two lanes.** The tail is visible history, not a
  hidden previous-status field. Without it, a round trip would lower a live lane, which
  `decisions:task-lanes-are-sticky` forbids.
- **The link.** `NOTE` is the note's shortest unambiguous link target: its basename when
  that is unique, otherwise its vault-relative path without `.md`. The alias is the
  basename stem.

Full example:

```markdown
- [-] #task Draft the launch post [cancelled:: 2026-12-06] ^launch
  - ❌ **CANCEL LOG**
    - _2026-12-06 07:30_ — 📁 project canceled ·
      [[sase_blog_drafts#^prj|sase_blog_drafts]] · was Next
```

`📁` leads no other log entry in the vault. Rewording this grammar later needs a
migration that still accepts the old shape. The anatomy registry does not change,
because the row is an ordinary Cancel Log row (`decisions:task-block-anatomy`).

### The restore invariant (every sync run, and every reopen gesture)

The invariant runs over every live note, never `done/`. It checks each task whose newest
Cancel Log entry is pristine:

| Row                                     | Named project's `^prj`            | Action                                                    |
| --------------------------------------- | --------------------------------- | --------------------------------------------------------- |
| `[-]`                                   | open (`[ ]`, `[*]`, `[/]`, `[?]`) | **restore**                                               |
| `[-]`                                   | `[-]` or `[x]`                    | leave it; this is the correct state, and Done is not open |
| open (rescued by hand, Gmail, or Alt+]) | any                               | **clear the residue**                                     |
| `[x]`                                   | any                               | leave it                                                  |

- **Restore** does all of the following in the same write:
  - remove the entry, and remove the `❌ **CANCEL LOG**` header too if it now has no
    children;
  - remove the `[cancelled::]` field;
  - set the lane from the tail (`*` or `/`), otherwise `[ ]`;
  - **re-derive Blocked** with reconcile's own predicates (see the next bullet).

  `[fresh::]`, `[keeps::]`, and every other field stay. Long-stale rows therefore come
  back as ROTTEN, which is right, because reopening is a fresh commitment.

- **How Blocked is re-derived.** The predicates are reconcile's own:
  `project_dependencies::{ProjectTree, effective_block_reasons}`, plus the dependency
  states computed over the post-restore overlay, the same machinery the successor
  planner already builds.
  - A row with any reason becomes `[?]`. When the reason comes from a project, the row
    also gets `#prj_is_blocked`, and its lane tail is dropped, because lanes don't
    survive Blocked.
  - Restore **never writes `[unblocked::]`.** Nothing moves from Blocked to Ready, so
    there is no flood of Ticklers.
- **Clearing the residue** removes the pristine entry, and its header when empty. It
  also removes a `[cancelled::]` whose date equals the stamp date, so an open row never
  carries Bob's stale "project canceled" note. This also closes the research's same-day
  hole:
  1. cancel the project;
  2. rescue a child;
  3. hand-cancel that child the same day without a reason;
  4. reopen the project, which would wrongly restore the child.
- **Trees restore top-down in one pass.** Reopening P restores each child `^prj` whose
  parent entry names P. That child is then open, so its residents qualify in the same
  pass. Reopening only a child restores only its own subtree.
- **Restore is exact per task block.** Pruned Pomodoro links are not rebuilt.
  Reconcile's Tasks-section grouping may still move blocks between generated headings,
  as it does for any status change. Restore is idempotent: a second run plans nothing.

### Who writes what

| Path                                                                                                                                                                                                     | Cascade                                                     | Restore                                                   |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------- | --------------------------------------------------------- |
| `bob projects sync` (tick, every 15 min; nightly; ledger-tools catalog refresh)                                                                                                                          | on the pending-cascade edge                                 | every run                                                 |
| `bob projects cancel P` / `bob projects reopen P`                                                                                                                                                        | the `^prj` edit, then the sync pipeline, as one transaction | the same                                                  |
| Task Card `x` on a lone `^prj`; cycler Alt+[ into Cancelled on a `^prj` line (desktop)                                                                                                                   | delegated to `bob projects cancel`                          | —                                                         |
| Cycler Alt+] out of Cancelled on a `^prj` line (desktop)                                                                                                                                                 | —                                                           | delegated to `bob projects reopen`                        |
| Other plugin `^prj` cancel writers (counted or Task Link sessions with several targets, decay Drop, roll cancels, relation-writer cancel labels, `api.cancel`/picker ⊘, cycler ranges and transclusions) | JS write as today, then **settle** (`bob projects sync -o`) | settle when a write reopens a `^prj` or a `📁`-logged row |
| Rust writers (capture `~` cancel labels, capture offer verdicts ⊘, `bob task relate`)                                                                                                                    | own commit, then settle in-process                          | the same                                                  |
| Hand edits, Tasks checkbox, mobile, older builds                                                                                                                                                         | next `bob projects sync`                                    | next `bob projects sync`                                  |

- **Rescue.** A hand rescue of one child while the project stays canceled is respected,
  because the cascade fires once. The `note_ready_in_terminal_project` lint
  (`docs/plan.md`) keeps nagging until the child moves out.
- **Archive.** While a project is canceled, nightly archive's finished-project skip
  already keeps its whole note in place. Restore therefore never has to reach into
  `done/`.

### Refusals (never a silently truncated cascade)

A managed cancel refuses, writing nothing, with an actionable message when its closure
has any of the following:

- a malformed or duplicate `^prj` in any member note;
- an active descendant project note with no `^prj`;
- a project-parent cycle that touches the closure;
- depth greater than 16;
- a `parent:` that would join the closure only through an ambiguous basename;
- a recurring `^prj` on P itself.

In `bob projects sync` a refused tree:

- gets no edits;
- **keeps its pending status**: the status flip is suppressed, so the cascade retries
  after the fix;
- emits a `project_cancel_refused` warning (sync exits 1, as it already does for project
  issues).

The `guards` phase makes reconcile hold that project's residents until the tree is
fixed.

### Copy (exact strings shared by every surface)

`P` is the project name. `N` and `M` come from bob's plan.

**Suffix for cancelling a `^prj`.** This covers relation stage, capture completion, and
the offer ⊘ verdict:

- `· takes its 1 open task with it` / `· takes its N open tasks with it`
- with open sub-projects: `· takes its N open tasks and M sub-projects with it`

These keystroke-time surfaces count same-note residents plus open child projects. They
read the child projects from the note's own bob-owned `## Projects` catalog (Rust) or
from the plugin's `metadataCache` children map (JS), never from a vault scan
(`decisions:capture-keystrokes-have-latency-budgets`). Complete-label copy is unchanged
("stays open").

**Task Card stage, lone `^prj`:**

- title: `Cancel project`
- subtitle: `<From> → Cancelled · takes N open tasks with it · nothing written yet`
- preview rows (above the existing reason rows):
  - `📁 Takes N open tasks with it`, with detail `2 In Progress · 3 Next · 30 more`. In
    Progress and Next appear only when nonzero, and they are always called out.
  - `🧩 Across M sub-projects`, with the names as detail, only when M > 0.
  - `Each logs 📁 project canceled · P`, with detail `Alt+] on ^prj restores them all`.
  - Amber caveats, only when they apply:
    - `✉ K Gmail tasks · asks before archiving their threads`
    - `📚 K reading tasks · their refs become abandoned`
- arming: the first ↵ only arms when the cascade crosses into sub-project notes or takes
  more than 15 open tasks; the hint then reads
  `↵ again to cancel N tasks across M sub-projects`, or `↵ again to cancel N tasks`.
- a refusal shows bob's message as an error row, and ↵ stays disabled.

**Notices:**

- `⊘ Cancelled P · N tasks with it · Alt+] on ^prj restores them`
  - chips: `2 In Progress`, `3 Next`, `M sub-projects`, `removed K Pomodoro links`,
    `unblocked K dependents`
  - a `↺ Undo` action: a guarded restore of bob's `write_images`
- `↺ Reopened P · N tasks restored · K still Blocked`
- rescue nudge:
  `Reopened inside canceled P · move it out (Ctrl+Shift+M) or reopen the project`
- fallback chip, without bob: `its open tasks follow on the next projects sync`

**Sync and command human lines.** Colored through `Styler`; the exact layout is left to
the phase:

- `⊘ P  canceled · took N open tasks with it (2 In Progress · 3 Next)`
- `↺ P  reopened · restored N tasks · K still Blocked`
- `· P  cleared K rescued tasks' project-cancel entries`

### JSON contracts (additive; schema versions unchanged)

- **`bob projects sync -f json` events** add `cascade_canceled`, `cascade_restored`, and
  `cascade_cleared`, each carrying `project_name`, `path`, the counts, and the rows. A
  refused tree adds a `project_cancel_refused` warning.
- **`bob projects cancel|reopen -f json`** returns:
  - `ok`, `dry_run`, `action`;
  - `project {name, path, from, to}` and `stamp`;
  - for a cancel, `cascade {tasks, in_progress, next, subprojects[], notes, rows[]}`.
    Each row has `path`, `line`, `block_id`, `text`, `lane`, `project`, `gmail`, and
    `ref`;
  - for a reopen, `restore {tasks, still_blocked, rows[]}`;
  - `pomodoro_links_removed`, `dependents_unblocked`;
  - `refusal {code, message, hint}` or null;
  - `write_images` in `bob task relate`'s `{path, before_sha256, after_sha256}` shape;
  - `commit` and `warnings`.
- **Capture and `bob task relate` JSON** add a `project_cascades` array that repeats
  their settle's summaries.

### Out of scope (each phase records leftovers as `PROPOSED FOLLOW-UP:`)

- Grouping cascaded cancels in the period brief's _Dropped_ list, and a Stats
  `dropped_with_project` count.
- A "cancel the leftovers too?" offer when a project is closed as Done. Done never
  cascades.
- Reconcile's removal of cancelled links still drops authored notes. This is
  pre-existing, in `task_status_hooks/structure.rs`.
- Mac rendering of `project_cascades`.

### Governing decisions

- `decisions:projects-block-from-prj-line`
- `decisions:subprojects-inherit-project-blocking` (tree resolution, depth, cycle rules)
- `decisions:task-lanes-are-sticky` (lane tails)
- `decisions:task-log-entries-are-stamped-at-write` (one stamp)
- `decisions:task-block-anatomy` (Cancel Log rows; no new row kind)
- `decisions:consumption-keeps-notes-and-recorded-time`
- `decisions:unblocked-tasks-are-offered` and
  `decisions:unblocked-tasks-resurface-as-ticklers` (outside dependents recover; restore
  writes no `[unblocked::]`)
- `decisions:task-reqs-are-met-with-their-task`
- `decisions:mac-capture-is-a-thin-client`
- `decisions:capture-keystrokes-have-latency-budgets`
- `decisions:gmail-reply-wait-is-a-tagged-hold` (Gmail reopen)
- `decisions:bob-cli-releases-ride-a-daily-train` and
  `decisions:release-bumps-merge-back` (never edit the `Cargo.toml` version or
  `CHANGELOG.md`; mark the contract breaks with `!`)
- `decisions:decision-rules-are-read-at-planning-time`

Every bob-cli phase passes `just check` and runs `just docs-gen` / `just docs-check`
when it changes help or `docs/`. Every bob-plugins phase reads that repo's `AGENTS.md`
first and follows these rules:

- keep fragments at 1000 lines or fewer, and add new ones to `src/fragments.json`;
- register new `scripts/test-*.cjs` files in `package.json` `test:unit`;
- run `npm test`;
- respect `scripts/plugin-bundle-budgets.json`;
- run `bob plugins sync` when done.

## Phase planner: Cascade and restore planner

Add the pure module `src/native/project_cancel/`, split into files such as `mod.rs`,
`membership.rs`, `entry.rs`, `cascade.rs`, `restore.rs`, and `tests.rs`. Each file stays
small; nothing in this phase does I/O. It is not yet wired to any command.

- **`entry`**
  - `format_cascade_entry(kind, link, alias, lane)`.
  - A strict recognizer that returns the parsed stamp, kind, link, and lane for the
    newest Cancel Log entry of a task line index.
  - A link formatter that produces the shortest unambiguous target.
  - Reuse `task_dependencies::blocks::{direct_child_lines, is_cancel_log}` and
    `task_log_stamp`. `gcal/lifecycle.rs` `is_bob_cancel_entry` is the shape precedent.
- **`membership`**
  - Work out direct members and the full closure over a snapshot.
  - Use the project-tree resolution and `ProjectContext::is_resident` semantics (fenced
    lines excluded).
  - Return `Result<Closure, Refusal>` covering every refusal listed in Design.
- **`cascade`**
  - `plan_cascade(input) -> Result<CascadePlan, Refusal>`. Inputs are the snapshot, the
    `NoteIndex`, the tasks and note settings, the daily path and text, the stamp, and
    the root project paths. It may also take an optional pre-edit of the `^prj` line,
    which the `commands` phase supplies.
  - Compose `task_cancel::line`, `task_cancel::prune::prune_daily`, and
    `plan_recovery_only` (empty `cancelled_projects`).
  - Return per-path postimages, rows with lane, gmail flag (from the anatomy wire role),
    and `#ref` flag, and the counts, all over one final overlay.
- **`restore`**
  - `plan_restore(input) -> RestorePlan`, covering both restore and residue clearing.
  - Blocked is derived again over the post-restore overlay, using the same FileScan,
    dependency-state, and `ProjectTree` machinery as `task_complete::successors` and
    reconcile.
  - Never writes `[unblocked::]`.
- **Tests**
  - Table cases live in `tests/fixtures/project_cancel/` and are Rust-only; no plugin
    plans the cascade.
  - Model the fixtures on the `sase_blog_drafts` shape:
    - a `[?]` `^prj` with prerequisites;
    - wave-chained residents;
    - `[*]` and `[/]` rows;
    - a two-level sub-project tree, including one Done child;
    - a resident that already has its own Cancel Log;
    - a transclusion wrapper, a recurring resident, and a Gmail-wired resident;
    - a Pomodoro link with an authored note;
    - an outside dependent.
  - Assert all of the following:
    - grammar round trips;
    - the stamp-date guard holds;
    - an edited entry or a hand-moved task stays canceled;
    - restore is exact per block, and lanes return or are dropped under Blocked;
    - residue is cleared;
    - a second plan is idempotent;
    - every refusal fires;
    - no `[unblocked::]` is written on restore.

## Phase sync: bob projects sync cascades and restores

- **Stage 0 in `sync_engine::pure_plan`.** Before the lifecycle stage, run cascades for
  every pending edge, ancestors first, then the restore pass, all over the overlay. Use
  one stamp for the run.
  - Then parse the projects again from the overlay and run the existing
    lifecycle/hide/schedule/catalog stages, so status flips, `#hide`, and `## Projects`
    rows see the post-cascade state.
  - For a refused tree, apply no edits and suppress that project's status flip.
- **Writes outside project notes.** Sync's guarded transaction now also writes the daily
  note (link prune) and the notes of outside dependents. Extend the read dependencies
  and `verify_projects_current` so they cover every written path.
- **Reporting.** Add the JSON events and human lines from Design. `-f json` stays schema
  1, because the change is additive. The tick adapter and ledger-tools'
  `241aa-plugin-projects-data.js` must keep parsing it.
- **New `-o, --offline` flag** that skips the vault-git pre- and post-sync, for plugin
  settles. Follow `cli_rules.md`: alphabetical options and excellent help. Update the
  `long_about` text, which currently says only that "A canceled ^prj task sets status to
  canceled".
- **Expose the lock-holding core for reuse.** The `writers` and `commands` phases call
  it. A helper such as
  `projects::settle_lifecycles(vault, child_env, today) -> SettleReport` returns the
  cascade summaries.
- **Docs**
  - In `docs/projects.md`, replace the cancel half of the "Open residents stay open;
    recovery unblocks residents…" sentence in _Cancelling a task_.
  - Add a _Cancelling a project_ section to `docs/projects.md`. It carries the Design
    contract: membership, the grammar and example, the pristine rule, the restore table,
    the edge and fire-once rule, refusals, and the who-writes table.
  - Update the sync reference.
  - Mention in `docs/task-anatomy.md` that Bob's cascade entry is an ordinary Cancel Log
    row.
- **Commit.** Use a `!` subject, for example
  `feat(projects)!: cancel a project's open work with it`.
- **Tests**
  - A hand-edited `[-]` cascades.
  - A second run plans nothing.
  - A rescued child is not cancelled again (fires once).
  - A hand-reopened `^prj` restores on the next run.
  - A refusal keeps the status pending and exits 1.
  - Descendants compose in one run.
  - Today's daily link is pruned with its note kept.

## Phase guards: Reconcile, archive, Gmail, and move guards

- **Reconcile hold.**
  - **Scope:** the open residents of a pending-cascade project, and of the projects that
    inherit through it.
  - **What reconcile must not do to them:** transition their status, strip
    `#prj_is_blocked`, or stamp `[unblocked::]` because the project closed.
  - **What still happens:** everything else is reconciled as usual. Once sync cascades
    and flips the status, the hold ends by itself.
  - **The race it closes:** a manual `bob task reconcile` that runs before sync would
    otherwise revive today's bug.
  - **The `docs/task-dependencies.md` PDT4 row splits in two:**
    - _Done_: the tag is stripped from every open resident, unchanged.
    - _Canceled_: residents are cancelled by the cascade and held while it is pending.

    Adjust PDB4 to match.

- **Archive.** `bob task archive` (`collect_done`) never archives a row whose newest
  Cancel Log entry is pristine. This covers the late-night window between a hand reopen
  and the next sync. Document it in `docs/task-archive.md`.
- **Gmail reopen.** A `[-]` row with a pristine entry whose named project's `^prj` is
  not open is a permanent refusal in `gmail/sync/reopen_plan.rs`, like the `^prj` and
  recurring rows: one warning,
  `“<title>” was canceled with P · reopen the project or move the task out first`, and
  exit 1. Document it in `docs/gmail.md` _Reopen_.
- **Move-in.** `bob task move` refuses to move open tasks into a project note whose
  `^prj` is closed (Done or Canceled), matching the `capture-targets` terminal
  exclusion. The message hints to reopen the project first. Document it in
  `docs/task-move.md`.
- **Tests** for each guard, reusing the planner's recognizer.

## Phase commands: bob projects cancel and reopen

- **New subcommands.**
  `bob projects cancel PROJECT [-b DIR] [-d] [-f FMT] [-o] [-r REASON]` and
  `bob projects reopen PROJECT [-b DIR] [-d] [-f FMT] [-o]`. Help lists the subcommands
  alphabetically (cancel, list, reopen, sync). Every option has a short alias. Add
  completion, help fixtures, and `just docs-gen`.
- **PROJECT argument.** A vault-relative path or a unique note stem, resolved through
  the `NoteIndex`. A non-project note, a missing `^prj`, or an ambiguous stem
  (candidates listed) refuses.
- **Cancel.**
  - Apply the `^prj` edit in the overlay through `edit_source_create_log`: `[-]` and
    `[cancelled::]`, plus the reason in the `^prj`'s own Cancel Log only when `-r` is
    given.
  - Run the sync pure plan. It sees the edge and cascades, flips the status, and updates
    `#hide` and catalogs.
  - Install everything as one guarded transaction with one scoped commit:
    `projects: cancel P with N tasks`.
  - An already-canceled `^prj` is a no-op with exit 0 and a message. Refusals exit 1 and
    write nothing.
- **Reopen.**
  - Set the `^prj` to open: strip `[cancelled::]` / `[completion::]`, and clear its own
    pristine parent entry if it is the newest.
  - Derive the `^prj`'s own Blocked state.
  - Run the sync pure plan (restore pass and status `wip`), then commit
    `projects: reopen P, restoring N tasks`.
  - Reopening from Done is allowed. An already-open `^prj` is a no-op with exit 0.
- **`--dry-run`** runs the identical pipeline, writes nothing, and returns the full JSON
  as the authoritative preview. `-o` skips vault sync, as `bob task relate -o` does.
- **Human output.**
  - a header line (`⊘ P  Blocked → Cancelled · takes N open tasks with it`);
  - a counts line;
  - rows grouped by note, with lane tails;
  - the entry each row will log;
  - the restore hint `bob projects reopen P`;
  - a dry-run or commit footer.
- **Docs.** Add a CLI reference for both commands to `docs/projects.md`, plus a short
  guide step if a projects guide exists.
- **Tests.**
  - The JSON contract, including `write_images`.
  - Refusals.
  - No-op cases.
  - Dry-run equals the real-run plan.

## Phase writers: Rust cancel writers settle projects

- **Retire resident recovery on cancel.**
  - `task_cancel::recovery::recover_cancelled_source`, `task_complete/offer_close.rs`,
    and `capture/offer_verdicts.rs` stop seeding `cancelled_projects`.
  - Delete `prepare_cancelled_project_contexts` and the cancelled-project recovery mode
    once nothing uses them.
  - Dependents of the cancelled `^prj` still recover.
  - Flip `cancelled_project_without_id_recovers_only_eligible_residents` and
    `cancelling_a_project_does_not_reconcile_its_descendant_tree` in
    `src/native/task_cancel/tests.rs`. Each cancel plan must now leave residents
    untouched, because the settle does the cascade.
- **Settle after commit.**
  - **Who settles:** `bob capture` (cancel labels via `capture/relations_cancel.rs`, and
    offer verdict ⊘ on a `^prj`) and `bob task relate`.
  - **When:** right after their own commit, whenever their plan turned a `^prj` `[-]` or
    reopened one.
  - **How:** each calls the `sync` phase's settle helper under the correct vault lock.
    The `nightly`'s `sync_with_existing_lock` use is the precedent.
  - **Reporting:** fold the result into `project_cascades` and a human line.
  - **On failure:** the gesture is never rolled back. It warns with a
    `run bob projects sync` hint.
  - **Finding other callers:** grep the callers of `plan_task_cancel` and of
    `set_task_line_status(.., '-')` for any other Rust writer that closes a `^prj`.
- **Merge.** `bob task merge` refuses an open `^prj` source whose project still has open
  residents or open sub-projects: "cancel the project first (it takes its work with it)
  or move its tasks out".
- **Copy.**
  - Use the ^prj cancel suffix from Design in `capture_complete/cancel.rs` (sub-project
    count from the note's `## Projects` catalog) and in the ⊘ verdict in
    `task_complete/offer_close.rs`.
  - Split the cancel scope note from the complete one, for example with an additive
    `cancel_scope_note`.
  - Update `tests/fixtures/offer_close/vectors.json` so that `cycler` can copy it
    byte-identically.
  - Complete-label copy stays the same.
- **Docs.** Update `docs/task-relations.md` §17 (rows such as the `^prj` `cancels`
  verdict and its suffix; CL1 stays), the ⊘ outcome copy in `docs/task-dependencies.md`,
  and `docs/capture.md` wherever it quotes this copy.
- **Commit.** Use a `!` subject.
- **Tests.**
  - Capture `~` cancel label on a `^prj` cascades in the same `bob capture` run.
  - `bob task relate` does the same.
  - The ⊘ verdict copy.
  - The merge refusal.
  - Settle failure warns but keeps the gesture.

## Phase lifecycle-api: Ledger-tools project lifecycle API

The work is in bob-plugins (open it with `/sase_repo`), in `bob-ledger-tools`. It
mirrors `174b-plugin-task-relate-api.js`.

- **The API object.** `api.projectLifecycle` is a frozen object with `version: 1`:
  - `capability()`;
  - `preview(path)`, which runs `bob projects cancel <path> -d -f json`;
  - `cancel(path, reason)`, which runs with `-o -f json [-r reason]`;
  - `reopen(path, {dryRun})`;
  - `settle()`, which runs `bob projects sync -o -f json`.
- **Capability.** It is desktop-only. It probes once per session whether the installed
  bob supports `projects cancel` and caches the answer. A missing command maps to
  `{ok:false, code:"unsupported"}`, so callers take the fallback.
- **Before every real run.** Save dirty open Markdown views to disk, following the
  `snapshotVaultDiskPaths(…, {save:true})` precedent. Return the parsed report
  unchanged.
- **Housekeeping.** Bump the plugin API version per convention, add `scripts/test-*.cjs`
  coverage with a stubbed spawn, update the plugin docs, and run `bob plugins sync`.

## Phase task-card: Task Card project cancel

This work is in `bob-navigation-hotkeys`. Pointers:

- row: `230-schedule-review.js` `describeCancelTaskRow`
- stage: `380-picker-cancel-and-lane.js`
- apply: `540-plugin-decay-picker-and-cancel.js` `applyTaskCancelFromPicker`
- link sessions: `550-…`
- effects: `551-post-cancel-effects.js`
- notices: `280-notices-and-dates.js`
- guarded undo: `654-task-undo-notice.js`

Work items:

- **A lone `^prj` target** (the single cursor target, or a Task Link session with
  exactly one `^prj`), when the capability is ok:
  - the stage opens with `preview()`, shows the copy from Design, and requires the
    second ↵ to arm when needed;
  - if the preview has Gmail rows, run the existing `confirmMailCloseForPlugin` once for
    the whole cascade before applying; `n` aborts;
  - apply runs `cancel(path, reason)`;
  - the notice comes from bob's report, with `↺ Undo` through `showGuardedUndoNotice`
    over `write_images`.

  There is no editor transaction for `^prj`, so Ctrl+Z cannot half-undo a cascade. The
  documented undos are the notice action and Alt+].

- **Every other nav writer that cancels a `^prj`** keeps its JS write, then settles once
  through the shared post-cancel chokepoint and adds bob's cascade chip to its notice.
  This covers counted and Task Link sessions with several targets (their stage shows a
  per-`^prj` preview row), decay Drop, roll cancels, relation-writer cancel labels, and
  `api.cancel` used by picker ⊘.
- **The fallback** (no capability, or a settle failure) is today's JS path, with the
  fallback chip.
- **Copy.** In `305-relation-stage-copy.js` and `428c-relation-move-preview.js`, switch
  to the cancel suffix from Design, with sub-projects counted from
  `buildProjectChildrenMap`. `428-…:387` currently counts same-note residents only.
- **Move picker.** The Ctrl+Shift+M destination picker (`250-task-move.js` /
  `640-…`/`650-…`) leaves out project notes whose `^prj` is closed. A typed destination
  of that kind refuses with the same hint as `bob task move`.
- **Docs and tests.** Update the docs (`docs/task-card.md` near the cancel row) and the
  manifest description. Add tests with stubbed API results: preview, arming, refusal,
  apply, the Undo restores, the settle chip, and the fallback. Check the fragment sizes
  and bundle budget, then run `bob plugins sync`.

## Phase cycler: Cycler project cancel and reopen

This work is in `task-status-cycler`.

- **Single-line cycles on a `^prj`.** The ring is `[?, " ", /, *, x, -]`, and `?` is
  skipped.
  - A transition **into** `-`, including from `[?]`, calls
    `projectLifecycle.cancel(path, "")`.
  - A transition from `-` to an open status calls `reopen(path)`.
  - `-` → `x` stays a local write followed by settle. It flips the status and restores
    nothing.
  - Show the notices from Design.
  - Without capability, write locally as today, plus the fallback notice.
- **Counted ranges** (`150-plugin-commands.js`) **and transcluded targets**
  (`160-plugin-completion.js`) that change a `^prj` into or out of `-` write locally,
  then call `settle()` once.
- **Rescue.** Alt+] that reopens a non-`^prj` row whose newest Cancel Log entry starts
  with `📁` calls `settle()`, which clears the residue, and shows the rescue nudge.
- **Remove resident recovery on the cancel path.** Stop calling
  `recoverProjectResidentsAfterPrjUnblock` / `planProjectResidentRecoveryEdits`
  (`088-project-blocking.js`, `180-plugin-editor-edits.js:940` callers at `145:24`,
  `150:853`, `160:811`) for transitions into Cancelled. Unblock paths out of `[?]` keep
  it. Update the pinned test `scripts/test-task-status-cycler-blocked-schedule.cjs`
  ("Alt+[ on a [?] ^prj to Cancelled recovers tagged residents").
- **Fix the local fallback** in `050-picker-and-links.js` (the status rewrite at about
  lines 580–603, which `180-plugin-editor-edits.js` and
  `rewriteTaskLineForTranscludedSource` both reach). Entering `-` now upserts
  `[cancelled:: today]`, and leaving `-` strips it. Today only `[completion::]` is
  handled.
- **Offer-close copy.** Copy bob-cli's updated `tests/fixtures/offer_close/vectors.json`
  byte-identically and update `089h-successor-offer-close-copy.js` for the ⊘ cancel
  suffix.
- **Bundle budget and docs.** Keep within `plugin-bundle-budgets.json`. If the ceiling
  truly must rise, follow that file's deliberate-review process and record the reason in
  the commit. Update the manifest description ("including when Alt+[ cancels ^prj") and
  `docs/task-status-cycler.md`, run `npm run docs:gen`, add tests, and run
  `bob plugins sync`.

## Phase acceptance: Rehearsal, docs pass, and live verification

1. **Set up.** Run `just install` in bob-cli, then confirm that
   `bob projects cancel --help` works and that `bob plugins sync` deployed the current
   plugin builds.
2. **Rehearse on a disposable clone, never the live vault.**
   - Make a temporary `git clone --local` of the vault and remove its remotes.
   - Pass `-b <clone>` and `-o` to every command.
   - Run research §7 there with `sase_blog_drafts` (do not hard-code its counts):
     1. `bob projects cancel sase_blog_drafts -d` reports the cascade.
     2. The real cancel writes `[-]` lines that share one stamp, one cascade entry per
        task, no `#prj_is_blocked`, **no `[unblocked::]`**, and `status: canceled`, and
        `sase_blog#^v1-draft` recovers.
     3. `bob projects reopen` restores every row with no log residue, and the wave chain
        and project prerequisites are Blocked again.
     4. A hand-edited `[-]` followed by `bob projects sync` gives the same result as
        step 2.
     5. A task that gets its own prepended reason stays canceled after a reopen.
     6. A second `bob projects sync` and `bob task reconcile --dry-run` plan no
        cascade-related change.
     7. Smoke-test the archive, Gmail, and move guards.
3. **Docs pass.** Run `just docs-check`, and check that `bob task reconcile --help` and
   `bob projects --help` read correctly.
4. **Follow-ups.** Record the out-of-scope items as `PROPOSED FOLLOW-UP:`.

> [!decision] live_cancel = bryan Do not touch the live vault. End by reporting the
> exact steps for Bryan: open `sase_blog_drafts.md`, put the cursor on `^prj`, press
> Ctrl+Shift+P, then `x`, check the preview, type a reason such as
> `Superseded by [[sase_blog#^plan-sase-blog-drafts]]`, press ↵ and ↵ again, and confirm
> the notice. Leave the `^fix-project-cancel` req bullet for Bryan.

> [!decision] live_cancel = agent After the rehearsal passes, run
> `bob projects cancel sase_blog_drafts -r "Superseded by [[sase_blog#^plan-sase-blog-drafts]]"`
> against the live vault. Verify step 2 there, leave the project canceled, and report
> the commit.

> [!decision] decision_record Use `/sase_memory_write` to author the new strand
> `decisions:project-cancel-takes-its-work`. It records:
>
> - the rule;
> - the rejected alternatives: the `#prj_is_canceled` tag, a managed provenance row,
>   continuous enforcement, same-note-only scope, reconcile as the backstop, and a JS
>   twin;
> - the costs: the entry text is a machine contract, and sync now writes checkboxes;
> - what reopens it: Bryan wants per-task triage, rescues become common, or projects get
>   multiple parents.
>
> Cite this plan, the research report, and the phase commits, then run
> `sase memory init`.
