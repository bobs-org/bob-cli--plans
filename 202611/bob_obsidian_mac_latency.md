---
tier: epic
title: Make Bob operations in Obsidian fast on the 8 GB MacBook
goal: "Bob gestures in Obsidian on the MacBook stop paying for full-vault rescans,
  ungated plugin refreshes, subprocess storms, and lock waits: scanning bob commands run
  several times faster when the cache is warm, one save or note switch no longer
  triggers whole-vault work, the renderer stays within enforced performance budgets, and
  background sync and tick no longer hold the shared lock while idle.

  "
decisions:
  sync_interval:
    ask: How often should the Mac vault-sync LaunchAgent run?
    choices:
      s60: Every 60 s; other hosts see Mac edits up to about a minute later
      s120:
        Every 120 s; least background work, up to about two minutes of cross-host lag
      watcher: fswatch-driven; syncs ~5 s after a local edit, polls remote every 120 s
    default: s60
    why:
      Cuts idle git and network work fourfold while keeping cross-host lag near a minute
    answer: s60
  walk_marks_lazy:
    ask:
      Record a new decision making hidden-panel walk refresh lazy (refresh on show), and
      implement it in Mac Capture?
    memory:
      - decisions
      - decisions:idle-capture-mirrors-walk-attention
    default: false
    answer: true
phases:
  - id: bench-clock
    title: Scan benchmark harness and the DATE=gdate clock fix
    depends_on: []
    size: medium
    description:
      "bench-clock: add a stdlib-Python benchmark for read-only scanning bob commands
      (median/p95, A/B across binaries, DATE=gdate mode), then stop bob spawning a date
      process per clock read, memoize the configured timezone, and hoist per-item clock
      reads out of project parsing."
  - id: mail-observer
    title: Gate the Gmail receipt refresh and scope the Find-panel observer
    depends_on: []
    size: medium
    description:
      "mail-observer: in bob-plugins, stop the whole-vault gmail list refresh firing on
      every save and note switch, collapse its double editor redraw, replace the
      document-wide MutationObserver in the cabinet absorb editor with a scoped,
      record-driven, disconnecting one, and strip bare DATE command values from bob
      spawn environments."
  - id: mac-dotfiles
    title: Mac dotfiles for sync cadence, Hammerspoon, and SSH multiplexing
    depends_on: []
    size: small
    description:
      "mac-dotfiles: in chezmoi, set the vault-sync LaunchAgent cadence per the
      sync_interval decision with a reload script, slow the Hammerspoon ping to 10 s,
      run the Hammerspoon pomodoro bob calls without a login shell, and multiplex SSH
      for the vault's GitHub remote."
  - id: vault-config
    title: Audit and apply Obsidian indexer settings in the vault
    depends_on: []
    size: medium
    description:
      "vault-config: audit, then apply cold-tree exclusions and third-party indexer
      settings in the vault's tracked .obsidian config (Excluded files, Dataview, Tasks,
      Metadata Menu, Linter, community and core plugins), remove the stale
      bob-copy-chips enablement, and report the monster notes for Bryan to decide on."
  - id: sync-lock
    title: Lock-free vault-sync precheck and vault git tuning
    depends_on: []
    size: medium
    description:
      "sync-lock: make bob vault-sync run its read-only work check (recovery markers,
      git status, ls-remote) before taking bob_sync.lock and exit without the lock when
      there is no work, re-verifying under the lock otherwise, and idempotently enable
      the vault repo's untracked cache, commit graph, and macOS fsmonitor."
  - id: plugins-retire
    title: Retirement step for renamed or removed Bob plugins
    depends_on: []
    size: medium
    description:
      "plugins-retire: add a retired-plugins manifest to bob-plugins and teach bob
      plugins sync to back up and remove stamped retired plugin folders and their
      community-plugins.json entries, with dry-run preview, additive JSON, and updated
      help and docs."
  - id: dedupe-tasks
    title: One task index per command and aligned task-index exclusions
    depends_on:
      - bench-clock
    size: medium
    description:
      "dedupe-tasks: make plan evaluate its NEXT and PENDING lanes against one shared
      RichTaskIndex, remove the duplicate scan in projects list, and make the Tasks
      index path walk honor the shared always-excluded note directories."
  - id: dedupe-notes
    title: Remove repeated note scans in props, ref list, and gmail list
    depends_on:
      - bench-clock
    size: medium
    description:
      "dedupe-notes: make props show resolve roles without a vault-wide record discovery
      when frontmatter suffices and load its snapshot and capture targets once, merge
      ref list's three walks, make gmail list read each file once, and parallelize
      VaultSnapshot loading on the worker_threads pool."
  - id: cache-core
    title: Shared incremental vault cache with the Tasks index as first consumer
    depends_on:
      - dedupe-tasks
    size: large
    description:
      "cache-core: build one content-keyed per-file fact cache in the bob CLI cache
      directory (stat inventory, fingerprints, racy-entry rule, versioned namespaces,
      atomic best-effort writes, BOB_NO_CACHE bypass) and move the Tasks index onto it
      with differential tests proving cached equals uncached."
  - id: cache-notes
    title: Move the remaining scanning commands onto the shared cache
    depends_on:
      - cache-core
      - dedupe-notes
    size: large
    description:
      "cache-notes: extend the cache with note-level fact namespaces (frontmatter and
      roles, project scan, ref rows, gmail receipts, stats task records, capture
      targets) and migrate every benchmarked scanning command still well above the
      stat-walk floor."
  - id: reconcile-lock
    title: Shrink reconcile's lock window and make lock waits observable
    depends_on:
      - sync-lock
    size: large
    description:
      "reconcile-lock: record lock owner and hold time on bob_sync.lock, make task
      reconcile plan from a snapshot outside the lock and validate its whole read set
      under it, and replace full jittered sleeps on lock contention with short polling
      up to the same deadline."
  - id: tick-gates
    title: Dirty-input gates for no-change tick steps
    depends_on:
      - cache-core
      - reconcile-lock
    size: medium
    description:
      "tick-gates: let bob tick skip the projects and tasks steps when their input
      fingerprint is unchanged and no time boundary they read has passed, with date,
      config, settings, and a periodic full run invalidating the shortcut, and
      investigate the no-change refs full scan."
  - id: perf-harness
    title: Real-Obsidian profiling harness and plugin performance budgets
    depends_on: []
    size: large
    description:
      "perf-harness: in bob-plugins, profile real Obsidian under xvfb against a private
      scratch copy of the vault to attribute gesture cost by plugin, and add bundle-size
      ceilings and a synthetic-keystroke CPU budget to npm test."
  - id: plugin-background
    title: Plugin startup and background work
    depends_on:
      - mail-observer
      - perf-harness
    size: large
    description:
      "plugin-background: fix the relation index's per-chunk publish storm, route all
      synchronous config.yml reads through one mtime-keyed loader, stop always-on short
      timers, and defer refresh lanes while a vault write burst (sync or tick) is in
      progress."
  - id: plugin-editor
    title: Editor hot path in the Bob plugins
    depends_on:
      - mail-observer
      - perf-harness
    size: large
    description:
      "plugin-editor: viewport-scope the full-document ViewPlugins, stop rebuilding
      decorations on pure selection changes, and fold the per-line mark plugins into
      shared passes, guided by the harness attribution and enforced by its keystroke
      budget."
  - id: plugin-gestures
    title: Dependency gestures and the freshness memo
    depends_on:
      - mail-observer
      - perf-harness
    size: large
    description:
      "plugin-gestures: replace the serial full-vault cachedRead loops in
      dependency-edit gestures with prefiltered warm candidate notes, and make the
      freshness memo recompute only files that changed."
  - id: mac-walks
    title: Lazy hidden-panel walk refresh in Mac Capture
    depends_on: []
    size: medium
    description:
      "mac-walks: when walk_marks_lazy is accepted, record the superseding decision and
      make Mac Capture mark walk attention dirty on vault events while hidden and
      refresh on show; otherwise close without changes."
  - id: acceptance
    title: Before/after acceptance and follow-up triage
    depends_on:
      - bench-clock
      - mail-observer
      - mac-dotfiles
      - vault-config
      - sync-lock
      - plugins-retire
      - dedupe-tasks
      - dedupe-notes
      - cache-core
      - cache-notes
      - reconcile-lock
      - tick-gates
      - perf-harness
      - plugin-background
      - plugin-editor
      - plugin-gestures
      - mac-walks
    size: small
    description:
      "acceptance: rerun the CLI benchmark (released binary vs master build) and the
      Obsidian harness against their baselines, confirm the vault settings survived Mac
      Obsidian, and record follow-ups, including whether the deferred daemon option's
      reopen condition is met."
proposed_by: bbugyi200.athena.1i8
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-11-30 10:21:59
status: wip
---

- **PROMPT:**
  [prompts/202611/bob_obsidian_mac_latency.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202611/bob_obsidian_mac_latency.md)

# Plan: Make Bob operations in Obsidian fast on the 8 GB MacBook

## Context

Source: `research:202611/bob_obsidian_mac_latency/bob_obsidian_mac_latency.md` (the
lead's consolidated report). Bryan accepted every requirement in it. This plan turns the
agent-doable items into phases. Items only Bryan can do (memory relief on the Mac,
DevTools traces, Spotlight, sidebars, one-time git repack) are listed in
[Bryan's checklist](#bryans-checklist-not-phases). The conditional item 15 is
[deferred](#deferred-and-rejected).

Why Bob feels slow, in brief:

- **The Mac is memory-starved.** 4.4–4.6 GB of swap is in use, and every gesture pays
  page-ins first.
- **The renderer is overloaded.** There is ~17 MB of Bob plugin JS: ~86 ViewPlugins, 32
  post-processors, 100+ listeners, a document-wide MutationObserver, and a Gmail refresh
  that runs a whole-vault `bob gmail list -a` on every save and every note switch. Four
  third-party full-vault indexers have no exclusions, and 67% of `#task` lines sit in
  `done/`.
- **Scanning bob subprocesses re-read the whole vault.** Each one reads ~6–7 k files,
  often 2–3× per invocation, with no shared cache. Spawn itself costs only 6–15 ms.
  `DATE=gdate` makes bob spawn `gdate` per clock read (~210× per `bob projects list`).
  The 15-second vault-sync LaunchAgent holds `bob_sync.lock` through its network
  `ls-remote`, and contended reconciles waited up to 76.7 s.

Verified code sites (bob-cli at `86600313`; the explorers re-checked them this turn):

- **Clock:**
  - `src/native/env.rs:468-498` `current_datetime()` falls through to
    `date_command_datetime()` (`env.rs:637-664`) for any non-timestamp `DATE`.
  - `configured_timezone()` (`env.rs:503`) re-parses `config.yml` on every call.
  - `src/native/projects/scan.rs:139` calls `bob_env::current_datetime()` per project.
- **Duplicate scans:**
  - `src/native/plan_budget/mod.rs:553-583` `count_lanes()` runs two independent
    full-vault queries.
  - `src/native/props/cli.rs:483-517`: `load_roles()` runs `RecordContext::discover`,
    then `load_contract()` runs `contract::Context::load` (`VaultSnapshot::load` +
    capture targets).
- **Exclusions:** `src/native/dataview/tasks/index.rs:144-179`
  `collect_markdown_paths()` skips only dot-dirs and `_conflicts`. The shared helper is
  `crate::native::is_always_excluded_note_directory_name` (`src/native.rs:3-16`). The
  native Tasks engine honors the vault's Tasks `globalQuery`
  (`src/native/dataview/tasks/parse.rs:403`).
- **Shared index:** `RichTaskIndex` (`src/native/dataview/tasks/mod.rs:130`) is already
  shared by freshness (`src/native/freshness/scan.rs:180`). This is the precedent for
  sharing one index.
- **Cache precedent:** `src/native/log_history/scan.rs` keys per-note work by
  `(mtime_ns, size)` under `bob_env::bob_cli_cache_dir()`. It took `bob logs list` from
  6,234 ms cold to 70 ms warm.
- **Locks:**
  - `src/native/vault_sync.rs:250` `run_cycle()` takes the lock first.
  - `fetch_if_needed()` (`vault_sync.rs:1364`) runs `ls-remote` under it.
  - `src/native/task_status_hooks/sync.rs:318-322` takes the maintenance lock before
    reading any input.
  - Backoff lives in `src/native/task_status_hooks/retry.rs` (ceilings 2/4/8/16/30 s,
    upper-half jitter).
  - The lock primitive is `src/native/ob.rs:189-215`.
- **Tick:** `src/native/tick/catalog.rs` (steps). `src/native/tick/gates.rs:167`
  `refs_gate` is the existing fingerprint-gate precedent.

## Governing decisions

Phase workers must read the full decision record before changing the behavior it
governs: `sase memory read decisions:<keyword> -r "<why>"`.

- `decisions:bob-cli-releases-ride-a-daily-train`
  - bob-cli phases ship only through the daily train.
  - Never edit the `Cargo.toml` version or `CHANGELOG.md`.
  - Mark CLI/JSON contract breaks with `!`.
  - Plugin, chezmoi, vault, and Mac Capture changes do not ride the train.
- `decisions:mac-capture-is-a-thin-client`
  - The cache keeps the subprocess model, and no phase adds a daemon or a second
    grammar.
  - Its reopen clause is keyed on measured latency, so the `acceptance` phase reports
    against it.
- `decisions:today-is-read-from-the-ledger`, `decisions:task-lanes-are-sticky`,
  `decisions:task-status-is-derived`
  - Caching and gating may never store Today, lanes, or derived statuses.
  - Every time-dependent judgment is computed after load.
- `decisions:cabinets-absorb-catalogs-at-render-time`
  - Plugin work keeps the stored callouts byte-for-byte and paints from render-time
    data.
- `decisions:idle-capture-mirrors-walk-attention` and
  `decisions:idle-capture-shows-ledger-agenda`
  - They fix Mac Capture's refresh cadence, including the 10-second hidden debounce.
  - That cadence changes only under the `walk_marks_lazy` decision.
  - `decisions:review-attention-follows-the-walk` and
    `decisions:w-count-reads-lane-excess` still govern what the marks show.
- `decisions:similar-tasks-are-a-settled-heads-up`
  - Its 50 ms related-lane budget must still hold; re-measure it when capture scanning
    changes.
- `decisions:open-pdf-writes-are-coordinated`
  - Keep `.forMerging` coordination; no phase trades it for speed.
- `decisions:unblocked-tasks-resurface-as-ticklers` and
  `decisions:gmail-reply-wait-is-a-tagged-hold`
  - Date-driven recoveries and hold expiries are time boundaries that `tick-gates` must
    never skip.
- `decisions:decision-rules-are-read-at-planning-time`
  - Large phases that plan first re-read the roster and cite what governs them.

## Rules for every phase

1. **Open other repos with `/sase_repo`.** Do this before touching `bob-plugins`,
   `chezmoi`, or `bob-mac-capture`, and use the path it prints. The vault (`~/bob`) is
   touched only by `vault-config`, by `bob plugins sync` deploys, and by read-only
   benchmark runs.
2. **Measure before and after.** Every performance phase reports before/after numbers in
   its final message and on its bead: median and p95, plus first-use versus steady state
   where it applies.
   - bob-cli phases use `scripts/dev/bench_scans` from `bench-clock`.
   - Plugin phases use the `perf-harness` tools once they exist.
   - Name the host. Numbers from athena are valid evidence, and Mac numbers are
     best-effort over `ssh mac` (it is often offline).
3. **Correctness over speed.** A faster path must produce byte-identical output to the
   slow path on the same inputs, proven by tests. A cache or gate that can serve stale
   facts is a bug, not a trade-off.
4. **Keep the gates green.**
   - bob-cli: `just check`, plus `just docs-check` and `just docs-gen` when help or docs
     change. Follow the `cli_rules.md` and `docs.md` reference memory for any CLI or
     docs change.
   - bob-plugins: `npm run build`, `npm test`, and `npm run validate`, then
     `bob plugins sync` to deploy on this host.
   - bob-mac-capture: `just portable-check` locally, then watch the exact-SHA macOS CI
     run to green with `/sase_monitor`.
   - chezmoi: the repo's own checks.
5. **No memory edits except under an accepted memory decision.** Only `mac-walks` may
   edit memory, and only when `walk_marks_lazy` is accepted.
6. **Report follow-ups on the bead.** Phase workers record discovered follow-ups as
   `PROPOSED FOLLOW-UP:` notes on their own bead and do not create beads.

## Bryan's checklist (not phases)

These items need Bryan's hands on the Mac. They are ordered by when to do them.

1. **Today, before any code lands:**
   - Restart Hammerspoon (786 MB).
   - Trim Chrome tabs, and quit Wispr Flow when you are not dictating.
   - Restart Obsidian once a day until its heap shrinks.
   - Plug in for Bob-heavy sessions.
   - In Activity Monitor, watch the Memory Pressure graph (pressure and swap _rate_),
     not used swap.
2. **Today, a 10-minute baseline trace.**
   - In Obsidian DevTools → Performance, record `]s` ×3, one Ctrl+Enter close, and a
     typed sentence in the daily note. Note the self-time by plugin URL and any Long
     Tasks over 50 ms.
   - Repeat once in Restricted Mode.
   - Turn on Tasks `recordTimings` for one session.
   - Save the traces. The `acceptance` phase compares against them if you attach them to
     its bead.
3. **Spotlight:** add `~/bob/.git` and `~/bob/old_lib` under System Settings → Spotlight
   → Privacy.
4. **One-time git housekeeping on the Mac vault**, while plugged in:
   1. Pause sync: `launchctl bootout gui/$(id -u)/com.bbugyi.bob-vault-sync`.
   2. Run `git -C ~/bob gc --prune=now && git -C ~/bob commit-graph write --reachable`.
   3. Resume sync:
      `launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.bbugyi.bob-vault-sync.plist`.

   After `sync-lock` ships, vault-sync keeps the untracked cache, commit graph, and
   fsmonitor settings in place by itself.

5. **After `vault-config` lands:**
   - Wait for the next sync, then fully quit and reopen Obsidian on the Mac so it
     reloads the edited `.obsidian` files.
   - Close the all-properties, backlinks, outgoing-links, and tags sidebars and any
     stray `.base` tabs. Workspace layout is per-device.
   - Decide on the monster notes the phase lists.
6. **After `mac-dotfiles` lands:** run `chezmoi update` on the Mac. Its run script
   reloads the vault-sync LaunchAgent.
7. **After each plugin phase:** run `bob plugins sync` on the Mac. Until
   `plugins-retire` ships, disable `bob-copy-chips` and delete
   `~/bob/.obsidian/plugins/bob-copy-chips/` by hand.
8. **When the daily train ships the bob-cli phases:** update `bob` on the Mac.
   Optionally run `scripts/dev/bench_scans` there and attach the numbers to the
   `acceptance` bead.

## Deferred and rejected

- **Resident `bob serve` daemon (item 15a): deferred.**
  - All five research reports measured scan cost, not spawn cost.
  - A daemon costs memory on this 8 GB machine and reopens
    `decisions:mac-capture-is-a-thin-client`.
  - `acceptance` records whether the reopen condition is met after the cache lands.
- **Untracking `_generated/` from git (15b): deferred.** It changes the sync contract
  and needs its own decision record first.
- **Buying a 16 GB+ Mac (15c): Bryan's call** if pressure-correlated stalls persist
  after this epic.
- **Rejected: skipping `done/` and past-year trees in open-task queries.** Dependency
  resolution reads ids from archived tasks, so skipping them risks wrong Blocked
  judgments. The shared cache already makes those files cost a stat each.
- **Rejected: adding `done/` to the Tasks `globalQuery`.**
  - The Tasks plugin still indexes every file; `globalQuery` only filters results.
  - bob's native engine honors `globalQuery`, so this would silently change `bob query`,
    stats, and dependency results.
- **Rejected: plugin minification and binary strip/LTO.** Measured as startup-only or
  ≤0.08 s.

---

## Phase bench-clock — scan benchmark harness and the DATE=gdate clock fix

**Repo:** bob-cli.

**Benchmark harness.** Add `scripts/dev/bench_scans`: an executable, stdlib-only Python
3 script that also runs on the Mac's system Python. Follow the existing `scripts/dev`
pattern of an executable plus a `test_*.py`, and wire it into whatever
`just check-scripts` runs.

- **Command set.**
  - It runs a fixed set of read-only scanning commands against `BOB_DIR`: `plan`,
    `walks -f json`, the stats and periods report the Obsidian day strip spawns,
    `ref list`, `props show <a representative project note>`, `projects list`,
    `gmail list -a -f json`, `capture-pomodoros --tasks`,
    `task reconcile --dry-run -f json`, and `logs list`.
  - Confirm the exact argv each client uses from bob-plugins and bob-mac-capture, and
    confirm that each command is read-only and offline.
- **Options:**
  - `--bob PATH`, repeatable, for A/B comparison of binaries.
  - `--runs`/`--warmup`.
  - `--cold`, which empties bob's CLI cache directory before each run; it never drops OS
    caches.
  - `--date-env gdate`, which reproduces the Mac's `DATE=gdate`.
  - `--only`.
  - `--json`.
- **Output:** median, p95, and min per command per binary.
- **Safety:**
  - Refuse to run when `git -C $BOB_DIR status --porcelain` changes across the run, and
    report the offending command.
  - Never pass write flags.
  - Run options must follow `cli_rules.md` where they apply: sorted options, short
    aliases, excellent `--help`.

Record an athena baseline of the released binary and the current master build, with and
without `--date-env gdate`, on the bead. Try `ssh mac` best-effort for a Mac baseline,
copying the script to a temp dir; skip quietly if the Mac is offline.

**Clock fix.**

1. **Skip the date subprocess.** In `current_datetime()`, treat a `DATE` value that is a
   bare command name whose basename is `date` or `gdate` (no arguments) as the live
   clock, and skip the subprocess. Any other command string keeps today's subprocess
   behavior, and `BOB_NOW` still wins first.
2. **Memoize the timezone.** Memoize `configured_timezone()` so a call that finds the
   config unchanged skips the YAML parse.
   - Key it by config path plus a cheap change check, such as unchanged bytes or
     `(len, mtime_ns)`.
   - In-process tests that rewrite the config or switch `TestEnvGuard` paths must still
     see the new zone; add a test for exactly that.
3. **Hoist the clock read.** Pass `today` into project parsing instead of calling
   `bob_env::current_datetime()` per project (`projects/scan.rs:139`).
4. **Hoist other hot clock reads.** Audit `rg -n 'current_datetime\(\)' src/native` for
   other per-item calls inside loops over notes or tasks, and hoist those as well.

**Tests and acceptance.**

- Unit tests cover:
  - The bare-name fast path for `date`, `gdate`, and `/opt/homebrew/bin/gdate`.
  - A command with arguments still spawning.
  - Timezone memo invalidation.
  - Byte-identical `projects list` output.
- On athena, `bob projects list` with `DATE=gdate` should improve roughly 2×, measured
  at 770 → 350 ms, and spawn no `gdate`. Verify with `strace -f -e trace=execve -c`.

## Phase mail-observer — gate the Gmail receipt refresh and scope the Find-panel observer

**Repo:** bob-plugins. Line numbers are as of `460476d8`.

**Gmail archive-receipt refresh**
(`plugins/bob-ledger-tools/src/271e-plugin-mail-link-marks.js` and
`plugins/bob-mail/src/055-plugin-archive-banner.js`, `046-archive-banner.js`,
`020-mail-core.js`):

- **Stop refreshing on unrelated changes.**
  - `metadataCache.on("resolved")` carries no file, so drop the unfiltered `resolved`
    subscriptions (L92-93 and L154).
  - Instead, remember whether a `changed` event since the last refresh passed
    `mailArchiveReceiptRelevantFile` (L181-193), and refresh on `resolved` only when one
    did.
  - Gate the mark refresh's own `changed` subscription by the same relevance test, or by
    "the changed file is open in an editor" when the marks are per-file.
- **Use a freshness TTL for activation.** `active-leaf-change` (L168) uses a TTL: reuse
  a snapshot younger than 60 s and refresh with the normal delay. It no longer uses the
  explicit 0 ms path. Startup, undo, and sync stay explicit.
- **Route api refreshes through the gate.** `api.refresh` (bob-mail L146) goes through
  the same 60 s freshness gate as other reasons. Only user-explicit actions (undo, sync,
  a manual refresh command) bypass it.
- **Keep the last good snapshot visible.** Stop marking the snapshot stale and clearing
  the cache on every schedule call (L198, L202). Keep the last good snapshot visible
  until the new one arrives, so chips do not flash "unavailable".
- **Redraw once.** Collapse the two editor redraw rounds into one: bob-mail's
  `notifyChanged` → `mailArchiveRefreshLiveEditors` and ledger-tools' `.then` →
  `refreshMailLinkMarksEditors`. Redraw only editors whose marks changed when that is
  cheap to know.

**Find-panel observer**
(`plugins/bob-ledger-tools/src/240wg-plugin-cabinet-absorb-editor.js` L413-476):

- Observe only the claimed views' containers, not `document.documentElement`. If
  Obsidian or CodeMirror exposes search-panel open/close signals, prefer those.
- Decide from the mutation records' added and removed nodes instead of a full-DOM
  `querySelector` per batch.
- Coalesce with `requestAnimationFrame`.
- Register cleanup so the observer disconnects on unload and a plugin reload never leaks
  a second observer.
- Audit the five sibling observers for scope (`142g`, `240b`, `240i`, `240q`, `240e`)
  and fix any that observe wider than their view.

**Spawn environments.** Strip `DATE` when it is a bare `date`/`gdate` command name from
the env built by `bobSpawnJson` (`236-plugin-stats-data.js:533-550`) and the four
copies: `bob-mail/src/020-mail-core.js:80-94`, `bob-articles/src/030-plugin.js:755-785`,
`task-status-cycler/src/162-plugin-completion-restore.js:195-239`, and
`bob-project-tasks/main.js:262-293`. This gives the Mac the clock fix before the train
ships `bench-clock`.

**Docs.** If the bob-cli docs page `docs/mail-link-marks.md` (or the plugin reference
under `docs/reference/plugins/`) states the refresh cadence, update it in bob-cli in the
same change.

**Tests and acceptance.**

- Unit tests:
  - A non-mail save and a note switch within the TTL spawn no `gmail list`.
  - A mail-note change does refresh.
  - One redraw round runs per refresh.
  - The observer ignores unrelated DOM mutations and disconnects on unload.
  - `DATE` stripping.
- Add every new test file to `package.json`'s lists.
- Deploy with `bob plugins sync`.

## Phase mac-dotfiles — Mac dotfiles for sync cadence, Hammerspoon, and SSH multiplexing

**Repo:** chezmoi. Read the `crontab.md` and `tailnet.md` reference memory first.

> [!decision] sync_interval = s60 Set `StartInterval` to 60 in
> `home/Library/LaunchAgents/com.bbugyi.bob-vault-sync.plist`.

> [!decision] sync_interval = s120 Set `StartInterval` to 120.

> [!decision] sync_interval = watcher Replace the interval job with a darwin counterpart
> of `home/bin/executable_bob_vault_sync_watch`.
>
> - Use `fswatch` (Homebrew) on `~/bob`, excluding `.git` and the same paths as the
>   Linux script.
> - After a local change, wait about 5 s and run `bob vault-sync -q`.
> - Run at least every 120 s to pull remote changes.
> - Keep the LaunchAgent as a `KeepAlive` supervisor of the watcher.
> - Fail loudly in the log if `fswatch` is missing.

**LaunchAgent reload.** Today no script reloads the LaunchAgent. Add a darwin-only
`run_onchange_after_` script, keyed on the plist hash, that reloads
`com.bbugyi.bob-vault-sync` (`launchctl bootout` and `bootstrap` on `gui/$(id -u)`).

**Hammerspoon.**

- In `home/dot_hammerspoon/ping_window.lua:10`, change `INTERVAL_SECONDS` from 2 to 10.
- Stop re-reading the config and state file on every tick in `ping_indicator.lua`
  (~L932-972); cache them by mtime.
- In `init.lua` (~L708-725, L871), run the pomodoro indicator's
  `bob pomodoro --show-stale --worked --last` and `bob themes list -a -f json` with
  `hs.task` on the absolute `bob` path.
  - Use a minimal env allowlist: `HOME`, a fixed `PATH`, `LANG`, `BOB_DIR`. This mirrors
    bob-mac-capture's `BobEnvironmentBuilder`.
  - Do not use `/bin/zsh -lc` and do not set `DATE`.
- Re-audit the overlays for canvas or layer leaks; the explorers found none. If
  `ssh mac` works, sample `footprint -p Hammerspoon` twice about ten minutes apart and
  report any growth.

**SSH multiplexing.** The vault remote is `github-bob:bobs-org/bob.git`, and
`~/.ssh/config` is not chezmoi-managed.

- Add a chezmoi-managed include for `Host github-bob github.com` with
  `ControlMaster auto`, `ControlPath ~/.ssh/cm-%C`, and `ControlPersist 10m`. Put it
  first via the same include mechanism as
  `run_onchange_after_ensure_ssh_tailnet_include.tmpl`, so these options win while the
  unmanaged blocks keep `HostName` and `IdentityFile`.
- Do not duplicate apollo's existing `Host github.com` block in
  `private_tailnet.conf.tmpl`.
- Verify with `ssh -G github-bob` on athena, and on the Mac if reachable.

Leave `DATE="gdate"` in `dot_profile`, because shell scripts use it.

## Phase vault-config — audit and apply Obsidian indexer settings in the vault

**Target:** the tracked `.obsidian` files in the vault. This is the only phase that
edits the vault.

**Prepare.** Run `bob vault-sync` first so the copy is current, and check that Obsidian
is not running on this host.

**Audit, and record the results on the bead:**

1. **Wikilinks and embeds.** Count those from live notes into `old_lib/`, `_generated/`,
   `_meta/migration/`, `done/`, and `ref_history/`. Excluded files stay linkable but
   leave Search, Graph, and the quick switcher.
2. **Dataview queries.** Find `dataview` and `dataviewjs` fences and inline queries that
   read those trees or completed tasks.
3. **What each setting really skips.** From each plugin's bundled `main.js`, establish
   what Obsidian `userIgnoreFilters`, Dataview `excludedFolders`, and Metadata Menu
   `fileIndexingExcludedFolders` actually skip.
4. **Metadata Menu use.** Look for fileClass usage or other Metadata Menu workflows.
5. **Linter.** List the enabled Linter rules.
6. **Core plugins.** Find core plugins with no use in the vault, for example Canvas with
   no `.canvas` files or Publish with no publish config.
7. **Monster notes.** List notes over 300 KB, with each one's owner (bob gmail, gkeep,
   import, or Bryan).

**Apply only what the audit shows is safe:**

- **`app.json`:** add `userIgnoreFilters` for the existing cold trees above. `done/` is
  included unless the audit finds that Bryan relies on searching it.
- **Dataview:**
  - Mirror the safe folders in `excludedFolders`.
  - Set `prettyRenderInlineFieldsInLivePreview: false` and `refreshInterval: 30000`.
  - Set `enableDataviewJs: false` only when no `dataviewjs` fence exists.
- **Tasks:**
  - Set `autoSuggestMinMatch: 2`.
  - Extend `globalQuery` with `path does not include _generated` and `_templates` (and
    `old_lib` if it holds tasks). This matches what `dedupe-tasks` does to bob's native
    index. Never add `done/`; see [Deferred and rejected](#deferred-and-rejected).
- **Metadata Menu:**
  - Remove it from `community-plugins.json` when no workflow needs it.
  - Either way, set its indexing exclusions and turn off auto-calculation and the
    explorer, backlinks, search, and properties overlays in its `data.json`, so
    re-enabling it stays cheap.
- **Linter:** set `lintOnSave: false`.
- **`community-plugins.json`:** remove `bob-copy-chips`.
- **`core-plugins.json`:** disable only the core plugins the audit proved unused.

**Commit and verify.**

- Commit through `bob vault-sync -m "chore(obsidian): trim indexer work"`. Keep each
  file's JSON formatting and key order so the diff stays minimal.
- In the final message, give Bryan the post-sync steps (checklist item 5) and the
  monster-note list with a suggested action per note. Content moves stay Bryan's call,
  because bob-owned notes may be regenerated or re-linked.
- On the bead, record the commit SHA and the exact JSON keys changed, so `acceptance`
  can check that a running Mac Obsidian did not write them back.

## Phase sync-lock — lock-free vault-sync precheck and vault git tuning

**Repo:** bob-cli (`src/native/vault_sync.rs`, `src/native/ob.rs`).

**Lock-free precheck.**

- Before `run_cycle()` takes `bob_sync.lock`, run a read-only work check. It finds no
  work only when all of these hold:
  - No pending overwrite intent, vault rewrite, interrupted merge, or fast-forward
    markers; these are the cheap file checks that the recovery steps already read.
  - `git status --porcelain` (with untracked files) is empty.
  - No task-loss or clobber candidates.
  - `ls-remote` master equals cached `origin/master`, which equals `HEAD`.
- **No work:** exit 0 without the lock. Keep `bob vault-sync status --json` truthful:
  update the attempt and success timestamps with an atomic temp+rename write. First
  check who reads those fields, for example `scripts/dev/bob-host-currency` and the
  status consumers.
- **Any work:** take the lock and run today's full cycle unchanged. It re-verifies
  everything under the lock.
- Callers that already hold the lock (`run_cycle_with_existing_lock*`: nightly, reroll)
  keep their behavior.

**Repo tuning.** In a locked cycle, idempotently set any missing local git config in the
vault repo:

- `core.untrackedCache=true`.
- `fetch.writeCommitGraph=true`.
- `core.fsmonitor=true`, on macOS only.

Log each change once.

**Docs and tests.**

- Document the precheck and the tuning in `docs/vault-git-sync.md`.
- Tests:
  - A clean, current repo exits without taking the lock; assert it via
    `BOB_VAULT_SYNC_LOCK_FILE` being held by the test.
  - Each work signal takes the full path.
  - A race where the tree changes between the precheck and the lock is still handled
    under the lock.
  - Tuning is idempotent.

## Phase plugins-retire — retirement step for renamed or removed Bob plugins

**Repos:** bob-plugins (manifest) and bob-cli (`src/native/plugins/`).

**Manifest.** Add `retired-plugins.json` at the bob-plugins root, for example
`[{"id": "bob-copy-chips", "replaced_by": "bob-chips", "retired": "2026-11-19"}]`. Use
the real date from git history. Document it in that repo's `docs/develop/deployment.md`.

**`bob plugins sync` behavior.**

- Read the manifest from the resolved repo root.
- For each retired id present in the vault:
  - Remove a folder that has a `.bob-deploy.json` stamp, after copying it to the
    existing backup dir.
  - Warn about an unstamped folder and leave it in place.
  - Remove the id from `.obsidian/community-plugins.json`, under the same
    dirty-vault-file guard that already protects managed files (`--force` overrides).
  - Warn when a retired id is still listed in `plugins.sync`.
- `--dry-run` previews all of it.
- Human output gets a retired row, and JSON gets an additive `retired` array. Add a
  RETIRED state to `plugins list` if it fits.
- The long help currently says sync "never ... edits the vault config". Reword it for
  the retirement exception, keep the help excellent per `cli_rules.md`, then run
  `just docs-gen` and update `docs/plugins.md`.

**Tests.** Cover stamped removal with backup, unstamped refusal, the
`community-plugins.json` edit and its dirty guard, dry-run, JSON shape, and idempotence.
Run `bob plugins sync --dry-run` on athena to show `bob-copy-chips` retiring.

## Phase dedupe-tasks — one task index per command and aligned task-index exclusions

**Repo:** bob-cli.

- **Share one index in `plan`.** `count_lanes()` (`plan_budget/mod.rs:553`) evaluates
  `NEXT_QUERY` and `PENDING_QUERY` against one `RichTaskIndex`.
  - Better still, reuse the index `plan` already builds for freshness, threading it in
    the way `freshness/scan.rs:180` shares one.
  - Use `strace -f -e trace=openat -c` to show that each `.md` file opens once per
    `bob plan`.
- **Single scan in `projects list`.** Find and remove its second full scan, as the
  research measured.
- **Honor the shared exclusions in the Tasks index.** `collect_markdown_paths()`
  (`dataview/tasks/index.rs:144`) uses
  `crate::native::is_always_excluded_note_directory_name`, so it stops reading
  `_generated/` and `_templates/`.
  - Before changing it, count `#task` lines in Bryan's `_generated/` and `_templates/`
    and check every consumer of the native Tasks engine (`bob query`, plan, walks,
    freshness, ready, stats, reconcile) for anything that expects those tasks.
  - Update `docs/dataview.md` (and any contract page) to state the scope.
  - Judge whether this changes a documented contract; if so, mark the commit with `!`
    per `decisions:bob-cli-releases-ride-a-daily-train`.
- **Tests and acceptance.** Output stays byte-identical on fixtures without excluded
  trees, and a fixture with `_templates/` tasks shows them excluded. Use the
  `bench_scans` before/after for `plan`, `walks`, and `projects list`.

## Phase dedupe-notes — remove repeated note scans in props, ref list, and gmail list

**Repo:** bob-cli.

- **`props show`.** In `props/cli.rs`, `load_roles()` skips `RecordContext::discover`
  when the target's own frontmatter resolves its note kind and roles.
  - When discovery or the contract is needed, load `VaultSnapshot` and capture targets
    at most once and share them between `load_roles()` and `load_contract()`.
  - Target: about 1.45 s → tens of ms for common notes, with 18,882 opens dropping to
    one pass.
- **`ref list`.** Merge its three vault walks into one, under `ref_library/list.rs` and
  its callers.
- **`gmail list -a`.** Read each file once (`gmail/vault_walk.rs`, `gmail/list.rs`); the
  research measured about 2.4 reads per file.
- **Parallel `VaultSnapshot::load`.** Parallelize it on the `worker_threads` pool
  (`src/native/worker_threads.rs`, which honors `BOB_MAX_THREADS`). There are two
  `VaultSnapshot` types (`notebooks/snapshot.rs`, `task_move/plan.rs`); do whichever the
  scanning commands use. Results must keep a deterministic order.
- **Tests and acceptance.** Byte-identical outputs on existing tests and goldens, open
  counts via strace, and `bench_scans` before/after.

## Phase cache-core — shared incremental vault cache with the Tasks index as first consumer

**Repo:** bob-cli. This phase plans first, and its plan must cover every requirement
below.

**Module.** Add a new `src/native/vault_cache/`, generalizing the `log_history/scan.rs`
precedent.

- **Inventory.**
  - A stat-only walk of the vault honoring dot-dirs and
    `is_always_excluded_note_directory_name`.
  - Each `.md` path gets a fingerprint: `(mtime_ns, size)`, plus inode and `ctime_ns`
    where the platform provides them.
  - Measure the walk's floor; the research measured 68–99 ms on the Mac.
- **Racy entries.** An entry whose mtime falls within a small window of the moment its
  bytes were read (as in git's racy-index rule) is never trusted on the next run and is
  re-read.
- **Namespaces.**
  - Each fact kind has a name and a version.
  - Each kind has an inputs fingerprint: the Tasks settings hash for the task kind, plus
    the bob version and schema.
  - A mismatch invalidates only that namespace.
- **Storage.**
  - Store under `bob_env::bob_cli_cache_dir()`, keyed per canonical vault, using
    `ensure_bob_cli_cache_dir`'s checks.
  - Write atomically (temp + rename, sweeping stale temps).
  - Writing is best-effort: a run with no changes writes nothing.
  - A corrupt, partial, or foreign cache silently triggers a rebuild, never an error.
  - The cache is never written while holding `bob_sync.lock`, and a reader never waits
    on another process.
  - Choose and measure the serialization format; adding a crate is fine. A warm load
    must cost far less than the scan it replaces.
- **Bypass.** `BOB_NO_CACHE=1` bypasses the cache (read and write) for debugging and
  differential tests. Document it.

**First consumer: `TaskIndex::read`** (`dataview/tasks/index.rs`).

- Cache each file's parsed tasks keyed by fingerprint.
- Anything that depends on `now` is computed after load and never stored. The known case
  is `calculate_urgency` (`task.rs:924`); audit `parse_file` for others.
- `apply_dependencies` stays a post-load, cross-file pass.
- Every `RichTaskIndex` user gets the cache for free: plan, walks, freshness, ready, and
  `bob query`.

**Correctness rules** (`decisions:today-is-read-from-the-ledger`,
`decisions:task-lanes-are-sticky`): cached facts are pure functions of file bytes,
settings, and version. Today, lanes, and derived statuses are never cached.

**Tests.**

- A differential test proves that cached and uncached results are equal after scripted
  sequences of:
  - edits, including same-size rewrites inside the racy window;
  - creates, deletes, and renames;
  - settings changes and version bumps;
  - a corrupt cache file;
  - a date change for urgency.
- Concurrency test: two processes writing at once leave a valid cache.

**Acceptance and docs.**

- `bench_scans --cold` vs warm on athena for plan, walks, and
  `task reconcile --dry-run`.
- Docs: a developer page under `docs/develop/` covering cache location, invalidation,
  and `BOB_NO_CACHE`.

## Phase cache-notes — move the remaining scanning commands onto the shared cache

**Repo:** bob-cli. This phase plans first.

**Pick consumers by data.** Start from `bench_scans` after `cache-core` and
`dedupe-notes`. Migrate each benchmarked command whose warm time is still well above the
stat-walk floor, by adding fact namespaces. Likely namespaces:

- frontmatter and note-kind/role facts for `VaultSnapshot` loaders (props contract,
  projects sync engine, notebooks);
- the projects scan (`projects/scan.rs`) for `projects list`;
- ref rows for `ref list`;
- gmail receipt facts for `gmail list -a`;
- `StatsTaskParser` records for stats and periods;
- capture targets for `capture-complete` and `capture-pomodoros --tasks`.

**Same rules as `cache-core`.**

- Facts are pure functions of bytes, settings, and version.
- Time-dependent judgments are computed after load.
- Every migrated consumer gets a differential test.

**Budgets.** Re-measure the related-lane budget from
`decisions:similar-tasks-are-a-settled-heads-up` (50 ms) on athena when touching capture
scanning.

**Target.** Every benchmarked interactive command runs at least 3× faster warm than at
the `bench-clock` baseline on athena. Record any command that misses, and why.

## Phase reconcile-lock — shrink reconcile's lock window and make lock waits observable

**Repo:** bob-cli. This phase plans first.

**Instrumentation.**

- After acquiring `bob_sync.lock` (`ob::try_acquire_lock`), write an owner record into
  the lock file: pid, host, the command's first argv words, and `acquired_at`. Clear it
  on release. Writing through the locked fd is safe.
- On contention, every waiter reads the record to report the owner and held-for time,
  and treats a dead pid's record as stale.
- `bob task reconcile -f json` gains an additive lock summary: waited ms, attempts, and
  held ms. The tick receipt shows it where receipts already show step detail.

**Plan outside the lock.**

- In `task_status_hooks/sync.rs` (~L318), read inputs and compute the write plan without
  the lock.
- Then take the lock and validate the whole read set before applying. The read set is
  every captured input snapshot: the daily note, task and project notes, settings, and
  anything else the plan read.
- Reuse and extend `apply_plan`'s `preflight` preimage checks
  (`task_status_hooks_write/apply.rs`). Follow the reference scan's existing
  snapshot-then-validate model.
- Any mismatch is the existing retryable "changed vault" outcome.
- Exclusive writes, preimage checks, recovery records, and `--dry-run` behavior stay
  intact.

**Bounded wake-up.**

- When an attempt fails only on lock contention, poll `try_lock` every ~100–200 ms until
  the same jittered deadline instead of sleeping through it, so a waiter acquires the
  lock soon after release.
- Other retryable reasons keep full backoff.
- If live writers use a separate fixed wait (~3 s), route them through the same polling
  helper.

**Tests and acceptance.**

- Deterministic tests through `RetryEnv`.
- A test where the vault changes between plan and apply.
- Owner-record and stale-pid tests.
- Measure reconcile's lock hold time before and after on athena.

## Phase tick-gates — dirty-input gates for no-change tick steps

**Repo:** bob-cli (`src/native/tick/`).

**Gate inputs.** Add `projects` and `tasks` gates modeled on `refs_gate`. Each gate
fingerprints its inputs:

- the vault inventory from `cache-core` (paths plus fingerprints of the `.md` files the
  step reads);
- the Tasks settings;
- `config.yml` bytes;
- today's date in Bob's day zone.

**Time boundaries.**

- To make skipping safe for time-dependent behavior, `projects sync` and
  `task reconcile` report an additive `next_boundary` in their JSON output. It is the
  earliest future instant at which their result could change with no file edits:
  scheduled dates, `[unblocked::]` recoveries, hold expiries, and pomodoro or snooze
  times they read.
- A gate skips only when its fingerprint is unchanged and `now < next_boundary`.
- Force a full run at least every 6 hours, as `refs_gate` does.
- Named and `--all` triggers always run.
- Before building this, enumerate every `now` dependency in both commands, and cite
  `decisions:unblocked-tasks-resurface-as-ticklers` and
  `decisions:gmail-reply-wait-is-a-tagged-hold`.

**Skipped steps.** A skipped step writes a receipt with outcome `skipped` and reason
`unchanged`, reusing the receipt vocabulary.

**Refs full scan.** Investigate why the 6-hour full scan took 171 s on the Mac and
changed nothing. Gate it only if the fingerprint covers everything the full scan exists
to catch. Otherwise, record the finding as a `PROPOSED FOLLOW-UP`.

**Tests.** Cover:

- an unchanged vault skipping;
- each invalidator forcing a run;
- a boundary crossing forcing a run;
- the 6-hour safety run.

## Phase perf-harness — real-Obsidian profiling harness and plugin performance budgets

**Repo:** bob-plugins. This phase plans first.

**Profiling harness.**

- Build on the real-Obsidian e2e infrastructure (`scripts/obsidian-*-e2e.cjs`,
  `scripts/obsidian-startup-smoke-lib.cjs`, `xvfb-run`). Launch Obsidian with remote
  debugging against a scratch vault:
  - a copy of the live vault's Markdown and `.obsidian` config (no PDFs, `old_lib/`, or
    `.git`);
  - placed in a private `0700` temp dir and deleted afterwards;
  - with the current plugin builds installed. Vault content and raw profiles never enter
    the repo.
- Script these gestures:
  - open today's note;
  - `]s` ×3;
  - one Ctrl+Enter close;
  - type a sentence;
  - switch notes;
  - save.
- Record a CPU profile and report:
  - self time by script URL (per plugin);
  - Long Tasks over 50 ms;
  - counts of listeners, observers, and ViewPlugins.
- Make three runs:
  1. All plugins.
  2. Without `metadata-menu` and `bob-copy-chips`.
  3. Third-party plugins only.
- Save the JSON and Markdown summary with `sase artifact create`, and summarize it on
  the bead. The three plugin phases start from this attribution.

**Guardrails in `npm test`.** bob-plugins has no CI, so `npm test` is the gate.

- **Bundle ceilings:** a checked-in per-plugin `main.js` byte ceiling file and a test
  that enforces it. Set each ceiling at the current size plus about 5%.
- **Keystroke CPU budget:** a synthetic per-keystroke test.
  - Drive the registered editor extensions through the existing harnesses
    (`scripts/ledger-tools-harness.cjs`, `scripts/cpu-work-perf-support.cjs`) over a
    realistic large daily-note fixture.
  - Measure CPU per keystroke and per cursor move, and set the budget from the baseline
    plus headroom.
  - Add it to `test:perf`.
- Later phases lower these numbers as they improve them.

## Phase plugin-background — plugin startup and background work

**Repo:** bob-plugins. This phase plans first, starting from the `perf-harness`
attribution.

- **Relation index.** In `171-relation-index-lifecycle.js`, publish once after the
  initial scan, or at most once per animation frame, instead of once per 24-file chunk
  (L607-747). Listeners such as `282-plugin-relation-render.js` then refresh once.
- **One config loader.**
  - Add one mtime-keyed `config.yml` loader with one path resolver, and route all 18
    synchronous `readFileSync` sites through it. Those sites are in ledger-tools
    (`090:520`, `171:51`, `236:197`, `240wn:128`, `265:316`, `320:332`, `320:411`),
    navigation (`020:35/70/113/153`, `021:97`, `022:159`, `063:212`, `102:74`), and
    task-status-cycler (`087:937/993`, `089e:212`).
  - Include the uncached `statsReadConfigValue` (`236:179`).
  - Navigation already reaches ledger-tools APIs. Choose per plugin between a shared
    fragment and an API, and keep the four path resolvers' semantics identical.
- **Timers.**
  - Make `bob-command-mode`'s always-on 250 ms interval (`090-plugin.js:310`)
    event-driven, or run it only while its UI is open.
  - Fold the ~15 per-feature 60 s intervals into one shared minute ticker that idles
    while the window is hidden.
  - Keep the 5 s timers only where the research found them cheap or conditional.
- **Vault-busy gate.**
  - When vault modify events arrive in a burst (a sync checkout or a tick pass), defer
    the expensive refresh lanes until the vault is quiet for a short window, then run
    each lane once.
  - Single-file user edits must not be delayed.

**Acceptance.** Use the harness before/after for startup and idle CPU, tighten the
budgets, and confirm the existing e2e and acceptance tests pass.

## Phase plugin-editor — editor hot path in the Bob plugins

**Repo:** bob-plugins. This phase plans first, starting from the attribution.

**Viewport scoping.**

- Scope the full-document ViewPlugins to `view.visibleRanges`, with an incremental
  update when the document changes.
- The top offenders the explorer found:
  - `291-plugin-gcal-events.js` (L572/630);
  - `271i-plugin-gmail-open-hint.js` (L186/222/267);
  - `279-plugin-pomodoro-theme-chips.js` (L309/334);
  - `264-plugin-task-reqs.js` (L103/142);
  - `241p-plugin-bank-marks.js` (L208/284);
  - `268-plugin-ledger-type-marks.js` (L81/237);
  - `271e`'s `doc.toString().split` on every viewport change (L440);
  - `bob-chips/src/050-live-preview.js` (L628).
- Where a feature truly needs whole-document facts, compute them once per document
  change, not per update.

**Selection changes.** Stop rebuilding decorations on pure `selectionSet` updates (~25
plugins) unless the decoration depends on the cursor line. When it does, rebuild only
the old and new cursor lines.

**Shared per-line passes.**

- Fold the per-line mark plugins into shared passes: one per-line fact scan per update
  that the mark providers consume.
- Rendered DOM and marks stay identical. Existing tests and e2e acceptance probes must
  pass unchanged (`decisions:cabinets-absorb-catalogs-at-render-time`).

**Acceptance.** Use the harness keystroke budget before/after, then lower the budget and
the bundle ceilings to the new levels.

## Phase plugin-gestures — dependency gestures and the freshness memo

**Repo:** bob-plugins. This phase plans first.

- **Dependency stage.**
  - `bob-navigation-hotkeys/src/590-plugin-dependency-stage.js:91-103` reads every file
    serially with no prefilter. Eight gestures call it: `600b:31`, `420:261/557`,
    `580:467`, `592:328`, `570:505`, `430:627`, and `600:327`.
  - Also `590:697-710` and `427:226-239/461-469`.
  - Prefilter candidate notes from `metadataCache` (list items and block ids) and keep a
    warm candidate set invalidated by `changed` events, following the cycler's
    warm-candidate pattern. Find it in task-status-cycler.
  - Read only candidates, in parallel.
- **Status cycler.** Apply the same treatment to task-status-cycler's
  `120-plugin-dependency-ids.js` (L238-248, L279-301, L471-480), `130` (L363-369,
  L910-929), and `135` (L273-279).
- **Freshness memo.** Make ledger-tools' freshness memo recompute only files that
  changed since the last pass, not the whole vault.

**Acceptance.** Gesture results stay identical; existing tests cover dependency edits,
so extend them. Tighten `test-navigation-dependencies-stage-performance.cjs`, and use
the harness before/after for a dependency gesture.

## Phase mac-walks — lazy hidden-panel walk refresh in Mac Capture

**Repo:** bob-mac-capture.

> [!decision] walk_marks_lazy **Decision record.** Use `/sase_memory_write`, under this
> accepted memory decision, to author a new `decisions` record. Cite the research and
> this epic as evidence.
>
> - The record states that while the panel is hidden, relevant filtered vault events
>   only mark walk attention dirty.
> - The panel refreshes on show when the snapshot is dirty, missing, or at least 60 s
>   old. Stale-while-revalidate keeps the last good marks in the first frame.
> - Launch, submit, wake, unlock, day or clock change, and Recheck Bob still refresh
>   immediately.
>
> **Supersession.** Mark `decisions:idle-capture-mirrors-walk-attention`
> `superseded-in-part` with a back-link that retires only the 10-second hidden debounce.
> Then run `sase memory init`.
>
> **Implementation.**
>
> - `Sources/CaptureCore/WalkAttentionRefreshPolicy.swift`: retire `hiddenDebounce`
>   (L20) and keep `shouldRefreshOnShow` (L26-38).
> - `Sources/BobMacCapture/WalkAttentionStore.swift` `panelVisibilityDidChange`
>   (L96-108) and `scheduleVaultRefresh` (L227-242).
>
> **Tests and docs.**
>
> - Update `WalkAttentionRefreshPolicyTests` and `WalkAttentionStoreTests`.
> - Update `docs/reference/mac-capture/idle-agenda.md` in this repo, and the mounted
>   copy in bob-cli if it is generated from it.
> - Run `just portable-check`, then watch the exact-SHA macOS CI run to green with
>   `/sase_monitor`.
>
> The agenda lane (`capture-pomodoros --tasks`) keeps its current cadence.

> [!decision] walk_marks_lazy = no Close this phase with no changes and no follow-up.
> Bryan turned the record off.

## Phase acceptance — before/after acceptance and follow-up triage

**Repo:** bob-cli. This phase is mostly measurement.

**CLI.**

- Run `scripts/dev/bench_scans` on athena, comparing the latest released `bob` with a
  master build, with `--date-env gdate`, both cold and warm.
- If `ssh mac` works, run it on the Mac against the installed binary and compare with
  the `bench-clock` Mac baseline.

**Obsidian.**

- Rerun the `perf-harness` profile and compare per-plugin self time and Long Tasks with
  its first artifact.
- If Bryan attached DevTools traces, compare those too.

**Vault settings.** Use `git log -p` on the keys `vault-config` changed, and confirm
that no later Mac commit reverted them.

**Report.**

- Write a short before/after table with medians and p95, as an artifact and on the bead.
- Record `PROPOSED FOLLOW-UP` notes for:
  - any command or gesture that missed its target;
  - whether the measured interactive latency now meets the reopen condition of
    `decisions:mac-capture-is-a-thin-client` (the deferred daemon);
  - the deferred untracking of `_generated/`, if sync churn still shows up in the
    numbers.
