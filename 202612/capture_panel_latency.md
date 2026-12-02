---
tier: epic
title: Make the capture panel's keystroke lanes fast and keep them fast
goal:
  Typing in Bob Mac Capture paints completion rows and settles previews within measured
  Mac p95 budgets. bob stops rebuilding vault-wide facts and running quadratic scans on
  every keystroke, commits stop deleting caches, and the panel holds the last good
  answer instead of blanking or killing slow lanes. A benchmark, CI counter guards, and
  one decisions record keep it that way.
decisions:
  updating_cue:
    ask: How should a held card or picker show that a newer answer is still computing?
    choices:
      dim:
        Held card dims with a header progress glyph; staleness is obvious, slow lanes
        pulse
      bar:
        Thin bar under the editor, card stays full strength; calmer but easier to
        misread
    default: dim
    why:
      The research wants an explicit updating state so an old plan never reads as
      current
    answer: dim
  latency_record:
    ask:
      Should accept write the capture-keystrokes-have-latency-budgets decision record?
    memory:
      - decisions
      - decisions:capture-keystrokes-have-latency-budgets
    requested:
      As a part of this change, we should add an excellent decision memory that helps
      make sure that future agents keep performance in mind when working on the capture
      panel.
    default: true
    answer: true
phases:
  - id: bench
    title: Capture lane benchmark, baseline, and performance runbook
    depends_on: []
    size: medium
    description:
      "bench: add a stdlib-Python capture-lane benchmark (fixed drafts per lane;
      p50/p95, peak RSS, and payload bytes; A/B across binaries; read-only on the vault;
      runs on athena and on the Mac over SSH). Record the athena and Mac baselines as
      artifacts, and start docs/develop/capture-performance.md with the provisional
      budgets."
  - id: mac-signposts
    title: Mac keystroke signposts and the capture-perf-report script
    depends_on: []
    size: small
    description:
      "mac-signposts: in bob-mac-capture, add the missing signpost spans (completion per
      context, token-start refetch, applyParse UI, picker index, keystroke-to-paint,
      preview settled, first parse after submit). Check in Scripts/capture-perf-report,
      which turns `log show` output into p50/p95 per span, and record the existing-span
      baseline from the Mac."
  - id: mentions
    title: Linearize the mention scan and scope mention mirrors to the edit
    depends_on:
      - bench
    size: medium
    description:
      "mentions: compute per-file derivations once in task_relations/mentions.rs
      (comment spans, target block-ID counts, malformed Depends-On owners) and fences
      once per note in dependency_graph. Scan only written notes as mention sources, and
      skip mention mirrors when the edit provably cannot change a mention pair. Prove it
      with byte-identical goldens, reconcile parity, and N-vs-4N scaling guards."
  - id: caches
    title: Patch, never delete, the drawer and relation-label caches
    depends_on:
      - bench
    size: medium
    description:
      "caches: replace whole-file cache deletion on capture commit and relation rename
      with patch-or-mark-stale of the touched paths. Load the drawer catalog in
      capture-parse only for drafts that can use it. Make TTL sweeps reread only changed
      files and write only on change, and hoist the theme catalog loads out of the
      split-candidate row loop. Counter guards cover plain and post-commit parses."
  - id: preview
    title: One shared request context for capture --dry-run
    depends_on:
      - mentions
      - caches
    size: medium
    description:
      "preview: make one capture --dry-run share a single theme Catalog (key-narrowed
      where possible), one Tasks-plugin settings read, one note catalog, and one
      link-resolver index across plan_budget's before and after CloseVaults, without
      changing the planner or skipping plan_budget. Counter guards pin the load counts."
  - id: task-facts
    title: Cached dependency-task facts and opt-in open-first task payloads
    depends_on:
      - mentions
    size: medium
    description:
      "task-facts: back capture_dependency_tasks::discover (&, ~, *, !, ((, closed Go
      To) with a per-note vault_cache namespace that capture-complete populates and bob
      __complete only reads, resolving bob-cli-sl. Build dependency_graph from those
      facts, skip done/ on open-only lanes, and add an opt-in open-first payload with a
      closed-history request, leaving the default bytes unchanged."
  - id: link-lanes
    title: Lean task-bearing target scans for +, :, /, @, and [[
    depends_on:
      - task-facts
    size: medium
    description:
      "link-lanes: give capture_link_tasks::discover and route completion a lean target
      scan that never opens record or notebook notes and takes bodies from the warm
      snapshot instead of rereading them. Move the [[ NoteIndex onto a vault_cache
      namespace. Warm/cold/bypass byte-identity tests and zero-open counters guard it."
  - id: related
    title: capture-related back under its 50 ms gate with counter guards
    depends_on:
      - link-lanes
    size: medium
    description:
      "related: make capture-related reuse the lean task-bearing scan, skip the corpus
      for record-only drafts, and bring the archive pair census under the shared vault
      cache (the bob-cli-jg remedy). Replace its flaky wall-clock test gates with
      counter guards (the bob-cli-bo remedy)."
  - id: mac-lanes
    title: Latest-wins lanes, zero-debounce alias handoff, one completion per gesture
    depends_on:
      - mac-signposts
    size: medium
    description:
      "mac-lanes: in bob-mac-capture, run lanes latest-wins (no SIGTERM merely because a
      newer draft exists) and split background completion work off the keystroke lane.
      Hand sigil-alias rewrites to analysis with zero debounce, fetch the token-start
      pool once instead of refetching at the ten sites, and queue a fast Return behind
      the current parse instead of dropping it."
  - id: mac-hold
    title: Hold the last good card and rows; never spinner-blank per keystroke
    depends_on:
      - mac-lanes
    size: medium
    description:
      "mac-hold: stop scheduleAnalysis from blanking the preview before the debounce.
      Keep the last good card and rows visible in an explicit updating state (styled per
      updating_cue) until the current draft's answer lands, never clear outputs on
      caret-only moves, and keep every stale-preview submit guard intact."
  - id: mac-main-actor
    title: Narrow the main-actor keystroke surface in CapturePanelModel
    depends_on:
      - mac-hold
    size: large
    description:
      "mac-main-actor: split the hot keystroke state (parse spans, completion and
      picker, preview) out of the 94-property CapturePanelModel into scoped observable
      sub-models so a keystroke stops invalidating every observed view. Move picker
      indexing and completion handling off the main actor behind generation guards."
  - id: mac-background
    title: Hidden-lazy refs refresh, staggered post-submit refreshes, cheaper panel show
    depends_on:
      - mac-signposts
    size: small
    description:
      "mac-background: make RefsLibrary and the note-goto watcher mark dirty while
      hidden and refresh on show, as the walk marks do. Stagger the post-submit
      refreshes, and skip the forced setFrame(display: true) on show when the content
      metrics are unchanged."
  - id: mac-snapshots
    title: App-memory snapshots for open-task pickers and type menus
    depends_on:
      - mac-main-actor
      - mac-background
      - task-facts
    size: medium
    description:
      "mac-snapshots: extend the CaptureTargetsCache/NoteGotoSnapshotStore pattern to
      the open-task picker pools (+, :, /) and the empty-query # and = catalogs, so
      pickers open from memory and bob stays authoritative. Opt into bob's open-first
      &/~/(( payloads with lazy closed history and an older-bob fallback."
  - id: accept
    title: Mac acceptance, session gate verdict, and the latency decision record
    depends_on:
      - bench
      - mac-signposts
      - mentions
      - caches
      - preview
      - task-facts
      - link-lanes
      - related
      - mac-lanes
      - mac-hold
      - mac-main-actor
      - mac-background
      - mac-snapshots
    size: medium
    description:
      "accept: rerun the benchmark and the signpost report on the Mac against the
      baselines, freeze the budgets in the runbook, and give the warm-session gate a
      verdict as a proposed follow-up. Per latency_record, write the
      capture-keystrokes-have-latency-budgets decisions record with the measured
      evidence, and regenerate the docs decisions page."
proposed_by: bbugyi200.athena.1j0
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-02 09:13:11
status: wip
---

- **PROMPT:**
  [prompts/202612/capture_panel_latency.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/capture_panel_latency.md)

# Plan: Make the capture panel's keystroke lanes fast and keep them fast

## Context

Source: `research:202612/capture_panel_latency/capture_panel_latency.md`, the lead's
synthesis of five independent swarm reports. The individual reports, the infographic,
and cld's measurement patch `capture_panel_performance__cld_measurement.diff` sit beside
it in the research sidecar; open that diff with `/sase_repo` (`research`). Bryan
accepted every requirement in the report and explicitly asked for the decision memory in
the planning prompt: "As a part of this change, we should add an excellent decision
memory that helps make sure that future agents keep performance in mind when working on
the capture panel."

"Completion and preview are slow" is four stacked problems, in descending measured cost.
Timings are from the 8 GB M1 Mac unless marked otherwise:

1. **Algorithmic pathologies in bob.**
   - The mention scan in `task_relations/mentions.rs` is quadratic three ways. It makes
     any preview touching a note that already contains block links (`@sase new`, any
     `@note+id` or `@note:task` draft) cost **1.0–1.7 s per keystroke**. cld's ~100-line
     patch took that preview from 3,386 ms to 156 ms on apollo, with byte-identical
     JSON.
   - Every capture commit deletes the whole drawer and relation-label caches, so the
     first parse after a commit pays **2.75 s**. Each new keystroke SIGTERMs that parse
     before it can rewrite the cache, which produced a measured **7.4 s livelock** (17
     kills).
2. **A per-keystroke world rebuild in bob.**
   - `+`, `:`, `/`, and `@` cost 134–201 ms.
   - `&`, `~`, `!`, `*`, `((`, and `[[` cost 250–837 ms and ship up to 2.75 MB of JSON
     (5,701 rows, mostly closed `done/` rows).
   - A `=name` start preview runs the budget engine: 146 ms.
   - `capture-related` measures 250–549 ms against its accepted 50 ms gate.
3. **Mac scheduling and presentation.**
   - The preview blanks to a spinner before the 50 ms debounce even starts.
   - Alias rewrites re-enter the debounce, a 125–144 ms dead gap.
   - Ten sites refetch the unfiltered pool at token start.
   - A newer draft SIGTERMs the in-flight lane, so slow lanes never land while typing.
   - A 60–90 ms `@MainActor` `applyParse` stall queues every result behind layout.
   - `panel-order` takes 186–303 ms.
   - `RefsLibrary` runs a 1.9–2.5 s sweep on vault writes while the panel is hidden.
4. **A performance rule already failed silently.**
   `decisions:similar-tasks-are-a-settled-heads-up` fixed a 50 ms Mac p95 gate on
   `capture-related`. That lane drifted 5–11× over, and nothing noticed. The new record
   must ship with mechanical guards and a benchmark, not prose alone.

**Not the problem:** process spawn (~7 ms), type and name menu computation in bob (10–17
ms), and decoding small JSON payloads.

### Corrections to the research found while planning

These were verified at bob-cli `a5d1823b` and bob-mac-capture `0c099dc0`.

- **The `bob-cli-sl` dilemma is smaller than recorded.** `CompletionReadOnlyGuard`
  (`src/native/ob.rs:46`) is entered only by shell completion, `bob __complete`
  (`src/native/completion/mod.rs:53,71`). `capture-complete` never takes it. The Mac's
  per-keystroke completion is therefore already a writable reader, and it can populate a
  new vault_cache namespace itself, while `bob __complete` stays read-only.
- **`bob-cli-sl` is about a different scan.** It covers dependency-task discovery
  (`capture_dependency_tasks::discover`: `((`, `&`, `*`), not
  `capture_link_tasks::discover` (`+`, `:`, `/`). The `task-facts` phase resolves it.
  The `link-lanes` phase handles the link-task scan.
- **A doc comment is stale.** `relations.linked_from_mentions` defaults to **true**
  (`config/relations.rs:66`), but the comment at `capture/dependencies.rs:304-308` says
  false. Mention mirrors therefore run on nearly every Pomodoro gesture.
- **Wall-clock CI gates flake under load.** That is `bob-cli-bo`, the `capture-related`
  500 ms gate. Every guard this epic adds is a counter or structural assertion. Any
  timing check compares paired relative runs; none is an absolute wall-clock bound.

## Governing decisions

- `decisions:mac-capture-is-a-thin-client`:
  - bob stays the only grammar, completion, and preview implementation.
  - The app may cache, filter, and rank what bob returned, but it never decides syntax.
  - JSON grows additively, and the app tolerates an older `bob`.
  - Its reopen clause ("spawn latency measured on the Mac breaks live preview") covers
    the transport only. This epic does not exercise it; see `accept`.
- `decisions:similar-tasks-are-a-settled-heads-up`:
  - The ~350 ms settle, held rows, calibrated bars, and Return semantics are unchanged.
  - Its 50 ms Mac p95 gate is restored, not redefined.
- `decisions:hidden-walk-marks-refresh-on-show`: the pattern `mac-background` copies for
  refs and note-goto.
- `decisions:idle-capture-shows-ledger-agenda` and
  `decisions:idle-capture-shows-day-ribbon`: the idle agenda's stale-while-revalidate
  store and its hidden refresh triggers are already sanctioned and stay as they are.
- `decisions:capture-expands-unique-type-prefixes` and
  `decisions:capture-type-expansion-types-the-lead`:
  - Type expansion stays bob-proposed, visible, parser-safe, and unique-prefix.
  - The zero-debounce type-expansion path, the type-ahead hold, and the Return grace
    must survive the scheduling rework.
- `decisions:relation-equals-alias-and-flips`: the alias handoff keeps the fast `==`
  literal escape and the `~`/`=` flips.
- `decisions:bob-cli-releases-ride-a-daily-train`:
  - Never edit `Cargo.toml` versions or `CHANGELOG.md`.
  - No phase plans a contract break; a `!` would mark one.
- `decisions:decision-rules-are-read-at-planning-time`: the new record joins the
  on-demand roster that capture planners must read. Never make it `type: core`.

## Accepted requirements

From the research's "Adjusted requirements":

1. **The metric is numeric Mac p95 budgets for whole interactions.** They are measured
   on the reference Mac (8 GB M1), with a release `bob` and the real vault. athena and
   apollo numbers are floors, never acceptance.
2. **Every keystroke lane is in scope**, not just `+`, `#`, `=`, and preview. That means
   `@ / : & ~ ! * (( [[ ^`, the alias handoff, the first parse after a commit, panel
   show, `capture-related`, and hidden background refreshes that compete for the same
   CPU and disk.
3. **The panel never replaces a valid card or rows with a spinner** while a newer answer
   computes. A held card never authorizes a stale submit or rewrite.
4. **One decisions-web record** holds budgets, structural invariants, and named CI
   guards. It is filed with measured evidence, never before (`accept`).
5. **Non-goals:**
   - no Swift grammar or ranking semantics;
   - preview stays the submit planner (no approximation, no skipping `plan_budget`);
   - type-expansion and similar-tasks semantics are unchanged;
   - JSON changes are additive only;
   - no version or changelog edits.
6. **A daemon, FFI, or warm session is a measured escalation behind a gate**, not a plan
   item. `accept` gives the verdict.

### Provisional Mac budgets

`bench` re-baselines these numbers, and `accept` freezes them.

| Interaction (Mac, warm, real vault, p95)               |                 Today |                                       Budget |
| ------------------------------------------------------ | --------------------: | -------------------------------------------: |
| Hotkey → panel painted (`panel-order`)                 |            186–303 ms |                                      ≤ 60 ms |
| Type or name menu keystroke → rows painted             |  ~70–260 ms perceived |                                      ≤ 50 ms |
| Picker first open → rows painted (vault-scale sigils)  |           230–470+ ms | ≤ 100 ms (goal ≤ 16 ms from a warm snapshot) |
| Picker filter keystroke (local)                        |              ~1 frame |                          ≤ 16 ms (unchanged) |
| Last edit → preview settled (ordinary, new task, link) | flicker + 70 ms–1.7 s |                                     ≤ 150 ms |
| First parse after a commit                             |              2,754 ms |                                      ≤ 25 ms |
| `capture-related` (settled)                            |            250–549 ms |                      ≤ 50 ms (existing gate) |
| Default completion payload                             |         up to 2.75 MB |            < 300 KB (with opt-in open-first) |
| Processes per keystroke per lane                       |   up to 2, plus kills |                             ≤ 1, latest-wins |

## Rules for every phase

- **bob-cli phases:**
  - Show the lane cost of the change. Run a release-build A/B with `bench` on athena
    (`BOB_DIR=~/bob`, the old binary versus the new one).
  - Record the per-lane p50/p95 and payload bytes in a phase bead note.
  - Add Mac numbers when `mac` is reachable (check `roost status`); otherwise say so.
- **Default output is byte-identical** unless the phase adds an explicit opt-in.
  - Prove it with the existing goldens and vectors, plus `cmp` on real-vault drafts.
  - New flags are additive `capture-*` protocol options, per `cli_rules`: frozen sibling
    names, options kept alphabetical, excellent `--help`.
  - Then run `just docs-gen` and `just docs-check`.
- **Guards are counters or structural assertions, never absolute wall-clock bounds**
  (`bob-cli-bo`).
  - Extend the existing pattern: `FULL_ROOT_SCAN_COUNT` (`pomodoro_themes/scan.rs`),
    `THEME_CATALOG_LOADS` (`capture/budget.rs`), and the
    `catalog_walks`/`graph_builds`/`snapshot_read_counts` counters on
    `PlannedCaptureBatch`.
  - Prefer vault-keyed counters, which are safe under parallel tests.
  - Scaling guards compare work counters for N against 4N inputs; a quadratic fails a <
    ~6× bound.
- **Every new cache follows `docs/develop/vault-cache.md`:**
  - a `BOB_NO_CACHE=1` bypass and `BuildIdentity`;
  - warm/cold/bypass byte-identity in `tests/capture_cache.rs` (harness:
    `tests/support/vault_cache.rs`);
  - a cross-binary invalidation test.
  - Never key a response cache on draft text alone.
  - Update that doc's namespaces table and its "Measured limitations" section when a
    limitation is fixed.
- **Never silently truncate a completion inventory.** A smaller payload must be an
  explicit opt-in whose omitted rows stay reachable.
- **The runbook grows with the work.** Each phase adds its guards and lanes to
  `docs/develop/capture-performance.md` (created by `bench`).
- **Mac phases** follow bob-mac-capture's `AGENTS.md`:
  - Compile everything. Run `just portable-check`; for `Sources/BobMacCapture*`, use a
    scratch rsync copy on `mac`, then `bundle.sh` and `just typecheck-tests`.
  - Never use Bryan's checkout or `just install` there.
  - Run `Scripts/macos-ci-check` before landing.
  - Watch the exact-SHA macOS run to green with `/sase_monitor` after every push.
  - Format only the lines you change.
  - Keep doc changes in that repo's `docs/`, then run `just docs-check`. bob-cli's
    `docs/reference/mac-capture/` mirror is owned by that repo.
  - Inject `debounceNanoseconds` and use fake `bob` scripts in hosted tests. Never await
    an untimed continuation.
- **Phase workers create no beads.**
  - Write `PROPOSED FOLLOW-UP:` notes on your own phase bead.
  - When a phase resolves an existing bead (`bob-cli-sl`, `bob-cli-jg`, `bob-cli-bo`),
    say so in a phase bead note so the land agent can close it.

## Phase details

### bench — benchmark, baseline, runbook (bob-cli)

- **Script.** Add `scripts/dev/bench_capture`: stdlib Python, modelled on
  `scripts/dev/bench_scans` and reusing its conventions:
  - `-b` repeated for A/B, plus `--runs`, `--warmup`, `--json`, and `--only`;
  - `BOB_DIR` is required;
  - a `git status` check before and after each command, so the bench is provably
    read-only on the vault;
  - a `DATE`-unset environment that matches the app's sanitized environment.

  A `capture` suite inside `bench_scans` is fine instead, if it stays readable.

- **Lanes, with drafts fixed in shape:**
  - `capture-parse`: plain, typed, and link drafts.
  - `capture-complete` for each sigil: `#`, `=`, `+`, `:`, `/`, `@`, `^`, `&`, `~`, `!`,
    `*`, `((`, `[[`. Mirror the app's argv: `--all-tasks --cursor N --format json`.
  - `capture-rewrite` for an alias.
  - `capture --dry-run`: plain, routed, typed, `=name` start, and a link to an existing
    task in a note that already holds `#^` links.
  - `capture-related` and `capture-targets`.
  - The first parse after a commit. Measure it by running against a throwaway copy of
    bob's cache directory (for example, a temp `XDG_CACHE_HOME` with the drawer and
    relation caches removed). Never touch the vault or the live caches.
- **Vault-specific ids.** Resolve them at run time from bob's own completion output, so
  the same suite runs on any vault.
- **Metrics:**
  - p50, p95, and max;
  - peak RSS of the child (`resource.getrusage(RUSAGE_CHILDREN)`, or `/usr/bin/time` per
    OS);
  - stdout bytes and row counts.
- **Hosts.**
  - Runs on athena.
  - Runs on `mac` over Tailscale SSH (`ssh mac`, best effort; check
    `roost status --json` first) by piping the script on stdin to `python3 -`. The Mac's
    installed `~/.cargo/bin/bob` is the baseline binary there.
- **Tests and baselines.**
  - Add a self-test beside `scripts/dev/test_bench_scans.py` and wire it into
    `just check-scripts`.
  - Register each baseline JSON with `sase artifact create -b <this phase bead>` (one
    for athena, and one for the Mac when reachable).
  - If the Mac is offline, file the athena baseline. Note on the phase bead that the Mac
    baseline is owed; `accept` must capture it from the still-installed release before
    measuring the new build.
- **Runbook: `docs/develop/capture-performance.md`**, added to the mkdocs nav next to
  "Vault fact cache". It holds:
  - how to run the bench on athena and on the Mac;
  - the budgets table, re-settled against the measured baseline, with any change called
    out;
  - a "Guards" catalog that later phases extend.

### mac-signposts — measurement in the app (bob-mac-capture)

- **New spans.** Add them through `CaptureSignpost`
  (`Sources/BobMacCapture/Signposts.swift`, subsystem `org.bobs.bob-mac-capture`):
  - completion tagged with its context and whether the analysis or the token-start
    refetch ran it;
  - `completion-refetch` around the token-start refetches (`CapturePanelModel` ~10823,
    11093, 11190, 11296, 11465, 11615, 11835, 11966, 12046, 12161);
  - `apply-parse-ui` around `applyParse` (~25159);
  - `picker-index` around `presentPicker` index construction (~12257);
  - `keystroke-to-paint` from the editor edit to rows or card painted;
  - `preview-settled` from the last edit to the applied dry-run;
  - `post-submit-first-parse`.

  Keep the existing span names stable.

- **Report script.** Add `Scripts/capture-perf-report`, stdlib Python. It runs
  `log show --last <window> --signpost --info --predicate 'subsystem == "org.bobs.bob-mac-capture"'`
  (the method gem used to extract 911 events), pairs begin and end events, and prints
  count, p50, p95, and max per span, both as a table and as JSON. Add parser unit tests
  to `just check-scripts`.
- **Docs.** Document both in the Mac repo's `docs/diagnostics.md` §Signposts.
- **Baseline.** Run the report over SSH on `mac` for the existing spans from Bryan's
  real use (`parse`, `completion`, `preview`, `rewrite`, `panel-order`,
  `capture-related`). Register the JSON as an artifact on this phase bead. The new spans
  only appear once Bryan installs a build containing them.

### mentions — linearize and scope the mention scan (bob-cli)

- **`src/native/task_relations/mentions.rs`:**
  - `comment_spans` (~348) rescans `lines[0..=line_index]` for every owned line. Compute
    `%%` comment spans once per file.
  - `id_counts_for` (~189) reruns `block_ids_in_markdown` per block link. Memoize it per
    target note.
  - `malformed_dependency_child` (~229, `continue` instead of `break` on a dedent) scans
    to the end of the file per task. Collect the malformed Depends-On owners in one
    pass.
- **`capture_dependency_tasks::dependency_graph` (~680, ~705):** split and fence each
  note once, not once per task.
- **`src/native/capture/relations_mentions.rs` `plan_mention_mirrors` (47):**
  - Only written notes are mention sources. `tracked_pairs` (~396) currently runs full
    `scan_mentions` over `extra_targets` and filters them out afterwards (~420), so stop
    scanning them. Targets are still read for block-ID resolution, once per image.
  - Add an edit-scope short-circuit. Skip mirror planning only when a per-written-note
    check proves the pair set cannot change:
    - no `#^`-bearing line was added, removed, or edited between the images; and
    - no inserted or removed line can change the owning task of an existing `#^`-bearing
      line.

    When in doubt, run the narrowed scan.

  - Narrow `staged_note_index` → `ctx.catalog()` (a full `NoteCatalog::walk`) if the
    mirror plan can resolve targets without it, keeping the existing results.

- **Fix the stale comment** at `capture/dependencies.rs:304-308`.
- **Equivalence.**
  - Mention vectors (`tests/fixtures/task_mentions/vectors.json`, used by `mentions.rs`
    tests and `tests/cli/task_status_hooks/relations.rs:94`).
  - Reconcile parity: `scan_mentions` is shared with `task reconcile` through
    `task_status_hooks/relations.rs:1120`.
  - Byte-identical `capture --dry-run --format json` on fixture link drafts.
  - A fixture or property test covering the short-circuit's capture shapes: a new task,
    a link, a project-note move, and a note bullet.
- **Guards.** Work counters for `scan_mentions`, `dependency_graph`, and a link dry-run
  must grow < ~6× from N to 4N tasks or lines.
- **Expected impact.** The link-bearing preview drops from ~1.7 s to roughly 75–100 ms
  on the Mac, and `task reconcile` (which holds `bob_sync.lock`) gets faster.
- **Reference.** cld's measurement diff is a correctness reference for the
  linearizations; land it properly with tests, not verbatim.

### caches — patch, never delete (bob-cli)

- **Stop deleting caches.**
  - `capture/commit.rs:91-92` calls `relation_labels::invalidate_scan` (`scan.rs:384`)
    and `capture_drawers::invalidate_drawer_catalog` (`capture_drawers.rs:378`). Both
    `fs::remove_file` the whole cache, as does `relation_labels/rename.rs:416,955`.
  - Replace them with patch-or-mark-stale of exactly the paths the mutator wrote. Use
    the post-write text already in memory when it is cheap; otherwise drop just those
    paths' fingerprints so the next load rereads only them.
  - No vault mutator may remove a whole-vault fingerprint cache.
- **Lazy drawer catalog.** `capture_parse.rs:141-142` loads the drawer catalog on every
  parse just to build `known_drawer_keys`. Load it only for drafts that can produce the
  drawer warning. Use a lexical preflight like `record_policy_for_draft` and
  `notebook_policy_for_draft` above it, and keep the parse JSON identical.
- **TTL sweeps** (`DRAWER_SNAPSHOT_TTL_SECS`, relations `SNAPSHOT_TTL_SECS`, and the
  theme `SWEEP_INTERVAL_SECS`):
  - An expired TTL costs a stat sweep plus rereads of changed files only, never a full
    reparse.
  - `cache_dirty` must not start `true`, so an unchanged sweep writes nothing.
  - The theme cache's `needs_sweep` path (`pomodoro_themes/cache.rs`, `mod.rs:954`
    `load_records`) must stop always rewriting `catalog-v1.json`,
    `completion-v1-*.json`, and `known-keys-v1.json`.
- **Theme catalog bugs.** Hoist the full `Catalog::load` out of the per-row loop in
  `pomodoro_split_base_candidates` (`capture_complete/pomodoros.rs:1283`), and share it
  with `split_type` (1585).
- **Guards:**
  - zero drawer-catalog loads on plain drafts;
  - the first parse after a capture commit rereads no file the commit did not write;
  - an unchanged TTL sweep performs zero cache writes;
  - split candidates load the catalog at most once per call;
  - the warm/bypass byte-identity of `capture-complete` drawer rows still holds.
- **Expected impact.** The first parse after a commit drops from 2.75 s to the
  plain-parse floor, which removes the kill-respawn livelock at its root.

### preview — one request context for `capture --dry-run` (bob-cli)

- **Settings reads.** Read the Tasks-plugin settings once per request. Today
  `capture/plan.rs:500,502` reads them twice, and they are reread in
  `DependencyContext::settings` (`dependencies.rs:137`), `pomodoro_link.rs:296`, each
  `LinkClockContext::new` (`capture_pomodoro_start.rs:326`), and `open_notes.rs:34`.
- **One theme `Catalog` per request,** shared by:
  - `task_theme.rs:1363` `load_catalog` (forced by `placement_for_task` at 1051 for bare
    task-link captures);
  - `plan.rs:1991` `apply_type_agreement`;
  - `budget.rs:111` `append_theme_refs` and `budget.rs:193`
    `append_unconfigured_theme_warnings`;
  - `capture/relations.rs:47`.

  Use `load_for_keys`/`scan_root_areas_for_keys` wherever the caller needs only known
  keys.

- **One `NoteCatalog` walk per request** (`dependencies.rs:151` `catalog()`).
- **`plan_budget`'s off-clock passes** (`off_clock.rs:76`) run twice per `=name` start,
  with `DiskCloseVault` before and `SnapshotCloseVault::from_staged` after. The several
  `SnapshotCloseVault::from_planner` instances in `pomodoro_start.rs`
  (1062/1098/1132/1364/1394) each build their own `VaultLinkResolver` basename index
  (`vault_links.rs:266`). Make all of them share one lazily built index.
- **Shape.** Prefer one small lazy request context threaded through the planner. It must
  preserve staged-batch overlays: anything read after a staged write must see the staged
  text.
- **Contracts unchanged.** Preview and submit stay one planner, `plan_budget` still runs
  on every preview that needs it, and dry-run JSON stays byte-identical.
- **Guards:**
  - per dry-run: ≤ 1 full theme catalog load, ≤ 1 settings read, ≤ 1 note-catalog walk,
    and ≤ 1 resolver index build;
  - `THEME_CATALOG_LOADS` becomes vault-keyed if it is touched;
  - a plain new-task preview opens no more files than today's 3.

### task-facts — cached dependency-task facts, open-first payloads (bob-cli)

- **New namespace.** Add a `vault_cache` namespace (for example `dependency-task-facts`,
  registered in the docs table) holding each note's `note_tasks::scan` rows and block
  IDs. That is everything `capture_dependency_tasks::discover` (~113) derives per note
  today, and it is currently read with `fs::read_to_string` on every `.md` file.
  - Load it with the lenient loader. `capture-complete` persists it as an ordinary
    writable reader. Under `bob __complete`'s guard, `try_admit_cache_write` refuses the
    write and the load stays in memory.
  - Capture writes (`capture/dependencies.rs`, `capture_task_id.rs`) keep fresh reads of
    the notes they write.
- **Per-call work.**
  - Mint ID suggestions (`suggest_ids_with_used`) only for rows a lane can return, or
    memoize them per note.
  - Call `note_tasks::read_settings` once.
- **`dependency_graph`.** Build it from the cached facts instead of rereading notes.
  `relation_candidates`' `task_links_catalog` (~2751) reuses the same facts, ending its
  roughly three reads per note.
- **Open-only lanes skip archives.** `*` (`blocked_task_candidates`) and `!`
  (`task_complete_candidates` via `capture_completable_tasks::discover`) never open
  `done/` or closed-only rows they will discard.
- **Opt-in open-first payload** for `&` (`dependency_candidates`, `candidates.rs:2231`),
  `~`/`~~` (`relation_candidates`, ~2533), and `((` (`capture_task_wikilinks.rs:308`).
  - Add a new `capture-complete` flag (name it per `cli_rules`) that returns open rows
    plus an additive field counting the omitted closed or archived rows.
  - A second request form returns the closed history, for example reusing the existing
    `--closed-tasks` meaning "closed rows" as Go To already does.
  - Without the flag, output is byte-identical to today.
  - Document the flag and fields in `docs/capture.md`, the generated CLI reference, and
    a phase bead note for `mac-snapshots`. The Mac repo owns the protocol doc row.
- **Guards:**
  - warm/cold/bypass byte-identity for every affected lane;
  - a cross-binary invalidation test;
  - zero note body reads on a warm, unchanged vault;
  - zero `done/` opens on `*` and `!`;
  - an open-first payload holds no closed rows, and its count equals the omitted rows.
- **Docs.** Update vault-cache.md's "Measured limitations" entry for `bob-cli-sl`, and
  note on the phase bead that `bob-cli-sl` is resolved.

### link-lanes — lean task-bearing scans (bob-cli)

- **Lean scan.** `capture_link_tasks::discover_at` (~108) runs `scan_capture_targets`.
  That runs `VaultSnapshot::load`, `AlbumRegistry::from_snapshot`, and
  `append_record_targets` (~713), whose `RecordCatalog` opens every record note's
  frontmatter. It then drops `Record | Notebook` targets (~121-125) and rereads every
  remaining body with `fs::read_to_string` (~128), even though `VaultSnapshot` already
  holds those bodies (`notebooks/snapshot.rs:412-419`). Add a lean task-bearing target
  scan for callers that discard records and notebooks:
  - no record catalog or album work;
  - bodies come from the snapshot.

  Callers: `+`/`:`/`/` (`task_parent_candidates`, `task_link_candidates`,
  `task_goto_candidates`).

- **`@` route completion** (`route_candidates`, ReadOnly policy) uses the lean scan
  where its output allows.
- **`^`** (`ActiveTask`) is fixed only if `bench` shows it over budget.
- **`[[`.** `capture_links::NoteIndex::read` (~217) walks and reads every note on every
  keystroke, plus `count_inbound_links`. Move its per-note facts (aliases, headings,
  blocks, outbound links) onto a `vault_cache` namespace, and derive inbound counts from
  those facts.
- **Guards:**
  - zero record, notebook, or `done/` body opens on these lanes;
  - a warm `[[` reads zero unchanged note bodies;
  - warm/cold/bypass byte-identity for `+`, `:`, `/`, `@`, and `[[`.

### related — `capture-related` back under its gate (bob-cli)

- **Corpus.** `capture_related/corpus.rs` `discover` (94) repeats the link-lane waste:
  `scan_capture_targets`, then discarding records, then rereading bodies (~116). Reuse
  the lean scan from `link-lanes`.
- **Record-only drafts.** `draft.rs` `draft_related` (24) runs the full corpus just for
  warnings (~77-78). Skip it.
- **Archive pairs.** `collect_from_archives` (~263) calls
  `ArchivePairIndex::read_vault_cached` (`collect_done/pair.rs:622`). That census has
  its own 60 s TTL cache, which ignores `BOB_NO_CACHE` and `BuildIdentity` and re-walks
  the vault on expiry. Bring the census under the shared vault cache (the `bob-cli-jg`
  remedy), keeping fresh censuses for every mutating consumer. `ref list` and `stats`
  should benefit too; say on the phase bead whether `bob-cli-jg` is fully or partly
  resolved.
- **Replace the wall-clock gates with counter guards** (the `bob-cli-bo` remedy):
  - `tests/cli/capture/related.rs` `draft_related_stays_under_the_debug_perf_gate`;
  - the paired-baseline gates in `src/native/capture_related/tests.rs` (~636, ~660);
  - new counters for vault walks, body opens, and census rebuilds per call;
  - keep the `tests/fixtures/capture_related/*.json` goldens byte-identical.
- **Target.** Mac p95 ≤ 50 ms. Measure on the Mac if reachable; otherwise record the
  athena floor and leave the Mac check to `accept`.

### mac-lanes — scheduling (bob-mac-capture)

- **Latest-wins in `BobProcessClient`** (`Sources/CaptureCore/BobProcessClient.swift`).
  `nextGeneration` (~2700) SIGTERMs the previous process in the lane, and task
  cancellation (`onCancel` ~2201) does the same. Replace that with latest-wins per lane:
  - send at once when the lane is idle;
  - while a request is in flight, keep only the newest pending draft;
  - let the in-flight request finish and apply it only if it still matches the current
    draft (generation guards `isCurrentAnalysis`/`isCurrentLivePreviewRequest`);
  - then run the newest.

  A lane may still terminate a superseded request that has outlived a lane-specific
  bound, so a runaway never blocks the newest draft. Explicit cancels (hide, discard,
  submit) still terminate.

- **Separate background completion work.** Give background completion work its own lane,
  apart from the keystroke `completion` lane: the `//` note prefetch, the relation-label
  catalog, and the pull-in link fetch. Background fetches and keystroke fetches must
  never kill each other.
- **Alias handoff with zero debounce.** `applyNativeRewrite`'s `scheduleAnalysis`
  (~23135), the non-native branch (~22873), and the probe apply paths (~22543, ~22769)
  pass `debounceNanoseconds: 0`.
  - Keep the alias escapes and holds: the fast `==`, and the meaning-changing `x`/`s`
    holds with their timeout copy.
  - Keep the type-expansion zero-debounce path and the type-ahead hold.
- **One completion request per gesture.** Today ten in-analysis sites (listed in
  `mac-signposts`) plus `openPickerFromChip` (~14840) refetch the unfiltered pool at
  token start after a caret-positioned call. When parse reports a picker need, request
  the token-start pool in the first call and filter locally with the existing
  `index.presentation(filter:)`. Keep the `snapshotIsPartial` fallback.
- **Queue a fast Return.** `submit(openAfterCapture:)` (~5705) drops Return when
  `!hasFreshAppliedParse`. Queue it behind the current draft's in-flight parse, with a
  bounded wait like `submitAfterCurrentAnalysis`. Unchanged:
  - the meaning-changing-alias timeout path ("Bob did not answer; press Return again");
  - every stale-preview guard (`currentPullInPreview`, `expectedPastWindows`,
    `closePendingText`).
- **Debounce.** A leading-edge send replaces the fixed 50 ms trailing debounce where
  latest-wins makes it safe. Update `docs/capture-panel.md` (the 50 ms text) and
  `docs/develop/architecture.md` §Lanes.
- **Tests.** Hosted tests with fake `bob` scripts that sleep cover:
  - a slow lane landing while typing continues;
  - at most one process per lane per keystroke;
  - no SIGTERM of an in-flight request merely because a newer draft arrived;
  - the alias handoff without a debounce gap;
  - one `captureComplete` per picker open;
  - a fast Return being queued, not dropped.

### mac-hold — hold, never blank (bob-mac-capture)

- **Stop blanking at schedule time.** `scheduleAnalysis` (~21960) sets
  `previewState = .loading` (~22029) and calls `clearPreviewOutputs()` (~22034, defined
  ~3472) before the debounce. Stop both.
  - The last good card and rows stay visible in an explicit updating state until the
    answer for the current draft lands, then swap in.
  - A spinner appears only when nothing valid has been shown yet for this draft session.
- **Updating cue,** per `updating_cue`. It appears only after a short grace (about
  100–150 ms; tune it with the new signposts), so a fast answer swaps with no visual
  churn.

  > [!decision] updating_cue = dim The held card and its rows dim, and the card header
  > shows a small progress glyph. The footer stays truthful.

  > [!decision] updating_cue = bar A thin indeterminate bar runs under the editor; the
  > card keeps full strength. The footer stays truthful.

- **Caret-only moves never clear outputs.** `editorSelectionDidChange` (~5312) still
  schedules what it needs (chips and caret goto), but never blanks.
- **Held-card truth.**
  - A held card never authorizes a write or a rewrite.
  - Footer actions and Return keep reading the current draft's freshness gates
    (`previewOutputsDraft == draft`, `analysisGeneration`), never the held card.
  - Previews with explicit-only semantics (explicit preview, past-window stale guard)
    keep their own state machine.
- **Docs.** Update `docs/capture-panel.md` and `docs/capture-previews.md`, which
  describe a spinner on every keystroke.
- **Tests.** Hosted tests cover:
  - no spinner per keystroke;
  - a caret move keeps the card;
  - a held card cannot submit stale pull-in or past-window data;
  - the cue appears only after the grace.

### mac-main-actor — narrow the keystroke surface (bob-mac-capture, large)

This phase plans first. Its starting points:

- **Today.** `CapturePanelModel` is `@MainActor final class … ObservableObject` (~793,
  26,832 lines, 94 `@Published`). `CapturePanelView.swift` (8,291 lines) has 14
  `@ObservedObject var model`, so any published change invalidates them all.
  `applyParse` (~25159) stalls main for 60–90 ms. `pickerNeed`,
  `handleCompletionResponse` (~10478), and picker index construction run on main because
  the analysis `Task {}` inherits the main actor.
- **Target.**
  - Split the hot keystroke state into scoped observable sub-models (parse and highlight
    spans, completion and picker, preview), observed only by the views that render them.
  - Compute picker indexes and response shaping off the main actor, under generation
    guards, and publish only the finished presentation.
  - Cache `plainDraft` instead of rebuilding it from `attributedDraft` on every access.
- **Constraints.**
  - Mechanical, behavior-preserving moves.
  - No change to grammar handling or bob calls.
  - The existing hosted tests stay green.
- **Proof.** `apply-parse-ui` and `keystroke-to-paint` (from `mac-signposts`) show the
  stall shrinking. Record before and after numbers from a scripted typing run on `mac`
  if Bryan can run a build; otherwise record the CI evidence and flag the gap.

### mac-background — hidden-lazy and calmer show (bob-mac-capture)

- **RefsLibrary.** `RefsLibrary.handleWatcherChange()` (`Refs/RefsLibrary.swift:479`)
  refreshes while every panel is hidden, as do its 10-minute Today timer and wake
  observer.
  - Copy `WalkAttentionStore`'s pattern: `isPanelVisible` plus `dirty`, `vaultDidChange`
    marking dirty while hidden, and refresh on show gated like
    `WalkAttentionRefreshPolicy.shouldRefreshOnShow`.
  - Visibility means "a panel that shows refs data is visible": the capture panel or the
    Refs panel.
  - Keep `refreshIfStale(maxAge: 60)`/`markStale()` and the open-time path.
- **Note-goto watcher hook.** `noteCatalogDidChange` (~9833) runs while hidden; make it
  mark dirty in the same way.
- **Stagger the post-submit refreshes.** `AppDelegate.handleCaptureSuccess()` (~1254)
  fires refs, agenda, and walks, and the templates refresh comes from Model ~21096. Run
  the agenda first, then the rest, in sequence or with small offsets. A hidden panel
  only marks refs dirty.
- **Panel show.**
  - `CapturePanelController.show()` (~542) forces `applyContentMetrics` via
    `replayLatestContentMetricsForPresentation` (~685) and `force: true`, which reaches
    `panel.setFrame(frame, display: true, animate: false)` (~788). Skip the forced frame
    when the metrics and the eye-line origin are unchanged.
  - Keep `agendaStore.refresh(.show)` inside the interval only if it is non-blocking.
- **Docs.** Update `docs/idle-agenda.md`, `docs/refs.md`, and `docs/diagnostics.md` as
  needed.

### mac-snapshots — warm app snapshots (bob-mac-capture)

- **Open-task picker pools.** Add a snapshot store following `CaptureTargetsCache` and
  `NoteGotoSnapshotStore`, for the `+`, `:`, and `/` pools. Bob returns those at token
  start.
  - Key it on bob identity, the pool's context kind, and the local day.
  - Refresh it on launch, on show (5 s window), after submit, and on filtered vault
    events. Mark it dirty while hidden, per `mac-background`.
  - Serve a picker open from memory only for contexts whose bob candidate pool does not
    depend on the rest of the draft. Prove that from bob's candidate builders.
  - For every other context, paint the snapshot as held rows (per `mac-hold`) and swap
    in bob's live answer.
  - Never key on draft text alone.
- **`#` and `=` menus.**
  - Cache the empty-query catalogs (`task_type`, `pomodoro_start_name`,
    `pomodoro_name`), so the menu paints rows the moment the sigil is typed.
  - Every filtered row set and every type-expansion proposal still comes from bob's
    per-keystroke answer (`decisions:capture-expands-unique-type-prefixes`).
- **Open-first payloads.** Opt into bob's open-first `&`/`~`/`((` payloads (from
  `task-facts`).
  - Fetch closed history lazily: when the filter has no open match, or on the existing
    Command-X-style closed toggle where the picker has one.
  - Keep the "Archived" relation rows (`DependencyPickerPresentation` ~445).
  - Fall back to today's full fetch when `bob` predates the flag, following the existing
    "Older Bob … Upgrade `bob`" capability pattern.
  - Add the capability row to `docs/protocol.md`.
- **Memory.** Measure the stores' resident size on the 8 GB Mac and keep it bounded.
- **Tests.** Store invalidation (watcher, submit, show, day change), the older-bob
  fallback, and identical rows whether a pool comes from the snapshot or a live fetch.

### accept — Mac acceptance, gate verdict, decision record (both repos)

- **bob lanes on the Mac.** Measure the bob lanes with `bench` on `mac` using a release
  build of the exact landed master SHA. Build it from a scratch rsync copy and run it
  from that scratch prefix. Never use Bryan's checkout, and never replace
  `~/.cargo/bin/bob`. Alternatively, use the installed `bob` if `bob --version` already
  contains every bob-cli phase. Compare against the `bench` baseline artifact; if that
  baseline was never captured, capture it from the old release first.
- **In-app numbers.** Use `/sase_questions` to ask Bryan to:
  - install the app build from the exact Mac SHA;
  - type the listed scripted drafts (`#`, `=`, `+`, `&`, `~`, a link preview, a commit
    followed by typing, and a hotkey show);
  - and confirm.

  Then run `Scripts/capture-perf-report` over SSH. If `mac` is unreachable, ask Bryan to
  open the lid or start a roost session. Never substitute athena numbers for acceptance.

- **Freeze the budgets.** Update the table in `docs/develop/capture-performance.md` with
  the measured p95s, and keep first-use, warm, and invalidated paths as separate rows.
  List every guard the phases added under "Guards".
- **Session gate.**
  - If a vault-scale lane still misses its budget **and** per-process setup (walk, stat,
    cache decode) explains the remainder, write a `PROPOSED FOLLOW-UP:` for a warm
    read-only `bob capture-session --stdio`. That would be a new frozen `capture-*`
    sibling carrying existing argv, returning exact CLI stdout bytes, read lanes only,
    with spawn fallback, a byte-parity suite, and submit kept a fresh `bob capture`. It
    would need its own decision partly superseding the thin-client record's "daemon
    judged premature" alternative.
  - Otherwise record "gate not met" with the numbers.
  - Treat any other budget miss (including whether the `=name` preview needs a settle
    lane) the same way: a proposed follow-up with evidence.
- **Decision record** (when `latency_record` is accepted). Use `/sase_memory_write` to
  create the decisions-web strand `decisions:capture-keystrokes-have-latency-budgets`,
  with frontmatter like its siblings: `keyword`, `summary`, and
  `metadata.status: accepted` plus `decided`. Base it on the research's draft record and
  replace every provisional value with a measured one. Write it in the house format:
  - **Applies to.** Bob Mac Capture's live loop (scheduling, presentation, lanes) and
    every bob-cli `capture-*` read lane it calls per keystroke or settle
    (`capture-parse`, `capture-complete`, `capture-rewrite`, `capture --dry-run`,
    `capture-related`, `capture-targets`), plus their caches and scanners, commit-time
    invalidation, and any future capture feature or transport on those lanes.
  - **Claim.**
    1. **Budgets.** The frozen Mac p95 table, measured by `scripts/dev/bench_capture`
       and `Scripts/capture-perf-report`.
    2. **Nothing per keystroke scales with the vault.** Vault-wide facts come from
       validated warm state (vault_cache namespaces, app snapshot stores), and scans
       never read record, notebook, or `done/` bodies they will discard.
    3. **Nothing scales with tasks × lines.** Per-file derivations are computed once per
       file.
    4. **Caches are patched, never deleted.**
    5. **Hold, never blank; never starve.** Latest-wins, at most one request per lane
       per keystroke, stale visuals never authorize a write, and hidden panels mark
       dirty and refresh on show.
    6. **Every capture change states its lane cost.** Plans name the lane and show bench
       before and after. A budget miss or a >20% bench regression blocks landing unless
       a new decision records the trade.
    7. **The boundary stays thin.** Speed comes from algorithms, warm state, and
       scheduling, never from a second grammar
       ([[decisions:mac-capture-is-a-thin-client]]).
  - **Why.** The measured causes, with the rejected alternatives: debounce-only tuning,
    a prose rule without guards (the `capture-related` drift is the counterexample),
    core placement, daemon or FFI first, and a Swift grammar.
  - **Cost.** The bench, counters, and scaling guards to maintain, a signpost check per
    capture change, and budgets that can block or reshape features.
  - **Reopens when.**
    - Budgets still miss after this epic (the session gate).
    - The reference Mac or the vault scale changes materially.
    - Bryan accepts a slower lane for a feature.
  - **Evidence.** The research ref, both baseline and acceptance artifacts, the phase
    commits, and the guard test names.

  Keep commands and thresholds in the runbook, linked from the record; a record is not a
  runbook. Link [[decisions:similar-tasks-are-a-settled-heads-up]] and
  [[decisions:hidden-walk-marks-refresh-on-show]], and supersede nothing. Then run
  `sase memory init` and `just docs-gen` (which regenerates
  `docs/develop/decisions.md`), then `just docs-check`.

## Risks

- **Apollo is not the Mac.** Acceptance numbers come only from `mac`, which is offline
  unless its lid is open or roost is active. `bench` and `accept` handle that
  explicitly.
- **Stale pickers.** Fingerprinted snapshots and app stores can briefly miss a task just
  captured elsewhere. Mitigations: filtered vault events, refresh after submit, and
  revalidation on show. Submit's stale-preimage abort remains the safety net.
- **Held-card truth.** Holding draft N's card while the editor shows N+1 is the main
  correctness risk of `mac-hold`. The updating cue and freshness gates exist for it.
- **Large Swift diffs.** `mac-main-actor` is a refactor of a 26 k-line model. It plans
  first and stays mechanical. Only macOS CI runs the tests.
- **Memory pressure.** Every resident store is measured on the 8 GB Mac. One-shot `+`
  peak RSS is already 54 MB.
- **Equivalence of the mention short-circuit.** Its proof obligation is the parity
  suites plus shape fixtures. When unsure, scan.

## Deferred and rejected

- **The warm `bob capture-session`** is deferred behind `accept`'s gate, as a proposed
  follow-up only.
- **Settle-gating the `=name` budget preview** is not planned. Preview stays immediate,
  and `accept` re-evaluates it against the measured budget.
- **Rejected** (from the research's "What not to do"):
  - porting grammar or ranking to Swift;
  - approximating the preview or skipping `plan_budget`;
  - tuning the debounce as the fix;
  - a daemon or FFI first;
  - keying response caches on draft text alone;
  - silently truncating completion inventories;
  - writing the memory as core;
  - editing versions or changelogs.
