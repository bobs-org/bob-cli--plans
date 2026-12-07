---
tier: epic
title: Highlights ⌘S scans only the saved PDF
goal: 'Saving a library PDF in Highlights syncs just that PDF in about a second without
  freezing Highlights or forcing a reload of the open tab, and every remaining full
  bob ref scan stops rebuilding the whole-vault parent list per archived PDF.

  '
decisions:
  save_argv:
    ask: Should the Highlights ⌘S scan drop -a (keep -w) and flush editor_active holds
      when you leave Highlights?
    choices:
      drop_attended: No reload of the tab you just saved; a pending status change
        waits until you leave Highlights
      keep_attended: Imports at once, but a pending status change forces a save/reload
        of the open tab ~1 s after ⌘S
    default: drop_attended
    why: The only variant the report found freeze-free and clean under today's hold
      machinery
    answer: drop_attended
  unknown_path:
    ask: When neither FSEvents nor Accessibility names the saved PDF, should ⌘S skip
      the scan?
    choices:
      skip: Scan nothing; the 15-minute tick converges the note
      full_utility: 'Run today''s full-library scan at .utility QoS: fresher, but
        minutes of CPU'
    default: skip
    why: Rare case, and a full scan is the exact cost this epic removes
    answer: skip
  selector_spelling:
    ask: Which spelling should the repeatable bob ref scan PDF selector use?
    choices:
      pdf: '-p, --pdf PATH: names what it selects; -p means --prefer on the sibling
        ref sync'
      only: '-o, --only PATH: avoids reusing a short letter that differs on ref sync'
    default: pdf
    why: Options are per-subcommand, -p is free on scan, and spellings become permanent
    answer: pdf
  ax_read_timing:
    ask: Should the saved path come from FSEvents first, with one AX read after the
      settle window as fallback?
    choices:
      fsevents_first: Use library PDF paths seen while armed; read AX once after settle
        only if none arrived
      ax_after_settle: Always read AX once after the settle deadline and ignore FSEvents
        paths
    default: fsevents_first
    why: Both remove the AX walk at keyDown; FSEvents-first usually needs no AX at
      all
    answer: fsevents_first
  xlib_save:
    ask: When the saved PDF sits under xlib/, should ⌘S fall back to a full scan without
      -a?
    choices:
      full_scan: Full writing scan without -a, so queued intake still files from the
        Mac
      skip: Scan nothing; the host intake drain or the tick files it
    default: full_scan
    why: Rare, and the full scan is the only Mac path that files queued intake today
    answer: full_scan
phases:
- id: parent-once
  title: Resolve reading-task parents lazily, once per scan
  size: medium
  depends_on: []
  description: 'parent-once: cache read-only parent candidates per ScanContext, evaluate
    archive_source_open only on reopen, add a scaling guard, and measure the full-scan
    CPU drop.'
- id: scan-pdf
  title: Add a repeatable PDF selector to bob ref scan
  size: medium
  depends_on: []
  description: 'scan-pdf: add repeatable -p/--pdf to bob ref scan that plans, locks,
    and writes only named lib/ PDFs, skips hook and intake, and reports an additive
    scope envelope field.'
- id: mac-save-scope
  title: Scope the Highlights ⌘S scan to the saved PDF in Bob Mac Capture
  size: medium
  depends_on:
  - scan-pdf
  description: 'mac-save-scope: pass the saved path from FSEvents or a post-settle
    AX read, run a targeted scan without -a, flush editor_active holds on deactivate,
    and fall back for old bob.'
proposed_by: bbugyi200.apollo.research.8a.plan
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-06 21:42:26
status: done
bead_id: bob-cli-vf
---

- **PROMPT:** [prompts/202612/highlights_cmd_s_scoped_ref_scan.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/highlights_cmd_s_scoped_ref_scan.md)
- **BEAD:** [bob-cli-vf](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-vf/README.md)

# Highlights ⌘S scans only the saved PDF

Source report:
`research:202612/highlights_cmd_s_scoped_ref_scan/highlights_cmd_s_scoped_ref_scan__final.md`.
That label did not resolve from this project, so it was read through its recorded file
snapshot.

## Why

Today, ⌘S in Highlights waits for the save to settle and then runs a **full-library**
`bob ref scan -a -w -f json`. It does not run `bob ref sync`. On the Mac that scan takes
1.5–4 minutes and uses every core. It does no work on apollo or athena: chezmoi
`9ee5fd2a` retired the cross-host pre-scan hook on 2026-10-18, and receipts report
`hook: none`. A "skip remote work" flag would therefore change nothing, and this epic
does not build one.

The time goes to local, library-wide planning, and the scope is wrong: one save touches
one PDF but pays for all 863. `-a` also turns off the `editor_active` reading hold
during the one gesture that is guaranteed to fire while you are reading. So a pending
Obsidian→PDF status change forces a coordinated save and reload of the tab you just
saved.

The fix, adopted from the lead report:

1. Give `bob ref scan` a repeatable PDF selector that plans, locks, and writes only the
   named library PDFs.
2. Have Bob Mac Capture pass the saved path, drop `-a` on the save path, and flush any
   held paths when you leave Highlights.
3. Fix P2. Every scan rebuilds the whole-vault parent-candidate list for each archived
   PDF, even though only reopen plans read the result.

Expected effect: a ⌘S costs about 1–2.5 s of settle wait plus about 0.5–1.5 s of bob
work, and no coordinated reload runs while you read. Every remaining full scan (tick,
panel ⌘S) should use about 3× less CPU.

## Governing decisions

- `decisions:mac-capture-is-a-thin-client`: scoping semantics live in bob. The app only
  forwards a path it already reads and decodes the same envelope, with `decodeIfPresent`
  for the new field.
- `decisions:open-pdf-writes-are-coordinated`: unchanged. This epic changes only _when_
  coordinated writes fire. It never bypasses `.forMerging`, fresh-byte rechecks, or
  holds.
- `decisions:references-are-ingested-at-birth`: intake stays with each host's
  `--intake-only` drain and with full scans. A scoped scan never drains `xlib/` and
  never records intake health.
- `decisions:capture-keystrokes-have-latency-budgets`: the precedent that nothing a
  gesture triggers may scale with the vault. The P2 fix carries a scaling-guard test in
  that spirit.
- `decisions:bob-cli-releases-ride-a-daily-train` (with
  `decisions:release-bumps-merge-back`): the new option and the envelope field are
  additive. Agents never edit the `Cargo.toml` version or `CHANGELOG.md`, and commits
  carry no `!` marker.

## Verified against the code (bob-cli `9645fe88`, bob-mac-capture `c688111e`)

- `with_scan_args` (`src/native/highlights_ref/cli.rs:241-255`) has no PDF operand. Its
  short letters are `-a -b -d -f -i -j -l -n -r -v -w -x`, so `-p` is free. `ref sync`
  uses `-p` for `--prefer` (`prefer_arg`, cli.rs:377).
- P2 is real:
  - `plan_pdf_sync_v2` computes `archive_source_open` eagerly through
    `parent_notes::resolve_parent` (`src/native/highlights_ref/sync.rs:826-837`), and
    the resolver closure at `sync.rs:877-880` does the same.
  - `resolve_parent` calls `parent_candidates` →
    `capture_targets::scan_capture_targets`, which hard-codes
    `SnapshotCachePolicy::Writable` (`src/native/capture_targets.rs:388-393`).
  - The value is read only under `signal.reopen`
    (`src/native/highlights_ref/reading_plan.rs:687-690`).
  - `resolve_parent_in` already exists for scan-once reuse
    (`src/native/parent_notes.rs:252`).
  - `ScanContext` (`src/native/highlights_ref/model.rs:638-656`) is the natural owner of
    a cache.
- Without `-a`, a needed marker write while Highlights is frontmost and recently active
  holds the whole per-PDF sync as `editor_active` (`marker_write.rs:452-458`;
  `pdf_write_policy.rs:92-102`). Once Highlights is no longer frontmost, the policy
  reports `Away` and does not hold, so a flush on deactivate converges.
- `bob ref sync -w` uses `MarkerWriteSession::for_explicit_write()` (hold mode
  `Exempt`), takes no locks, and emits no envelope or receipt. That confirms the save
  path should not switch to `sync`.
- On the Mac:
  - `HighlightsSaveKeyMonitor.handle` reads the document path through
    `tabsSession.refresh()` (a full tabs AX walk) right at keyDown, checks only
    `lib/`/`xlib/`, and then discards the path.
  - An unknown path is "deliberately permissive" and scans anyway.
  - `onScan` calls `requestScan(origin: .highlightsSave)`.
  - `RefsFetching.scan()` always runs `ref scan -a -w -f json`, with `scanTimeout = 300`
    and a stale "347-PDF scan takes about 8 s" comment.
  - `RefsLibrary.requestScan` coalesces into one follow-up full scan.

**Where the code differs from the report.** The report says path canonicalization is
missing because `required_path` only expands `~`. In fact `ref sync` and `ref marker`
already go through `resolve_pdf_argument` and `rebase_onto_library`
(`src/native/highlights_ref/mod.rs:567-598`), which resolve against the cwd and rebase
symlinked directories onto `lib/`/`xlib/`. Reuse them; do not write new
canonicalization.

The report also names `scripts/dev/macos-ci-check`, but the Mac repo's `AGENTS.md` and
tree use `Scripts/macos-ci-check`.

## Out of scope

- A remote-work or "skip apollo/athena" flag. No such work exists on this path, and
  `-n/--no-hooks` already covers the hook seam.
- Full-scan performance (P1 hash passes, P3 marker cache, P4 retry and index caching)
  and the report's Phase 3 polish. See Follow-ups.
- Memory changes. No memory note becomes false: `glossary:ref-panel` describes the Refs
  **panel** ⌘S, which keeps `bob ref scan -a -w`.

## Phase `parent-once`: resolve reading-task parents lazily, once per scan (bob-cli)

Work in `src/native/highlights_ref/sync.rs`, `reading_plan.rs`, `model.rs`,
`src/native/parent_notes.rs`, and `src/native/capture_targets.rs`.

1. **Read-only candidates.** Add a read-only candidate scan, for example
   `parent_notes::parent_candidates_read_only(bob_dir)`, backed by a new
   `capture_targets::scan_capture_targets_read_only`. Model it on the existing
   `scan_capture_targets_for_completion`, which uses
   `scan_capture_targets_inner_with_cache_policy(.., SnapshotCachePolicy::ReadOnly)`.
   Leave the Writable `parent_candidates` and `resolve_parent` unchanged for their other
   callers (create, collection, intake, and meet code).
2. **Per-scan cache.** Give `ScanContext` a lazily filled
   `OnceLock<Vec<ParentCandidate>>` with an accessor such as
   `ctx.parent_candidates(&config.bob_dir)` that fills it from the read-only scan on
   first use. Every place that builds a `ScanContext` (`ScanContext::build`, the
   `invocation_date` branch, and `fresh_ctx` in `scan_plan.rs:1065-1100`) starts with an
   empty cache. A refresh or rebuild therefore sees fresh candidates.
3. **Lazy `archive_source_open`.** Change `ReadingTaskPlanInputs::archive_source_open`
   (`reading_plan.rs:552`) from `bool` to a lazily evaluated input, such as
   `&dyn Fn() -> bool`, and evaluate it only inside the `signal.reopen` branch
   (`reading_plan.rs:687-690`). At `sync.rs:826-837`, the closure keeps today's rule
   (archived V2 task with a residence → resolves its route) and sets `consulted_parent`
   only when it actually runs. Update the `reading_plan.rs:329` doc comment and the test
   helper at `src/native/highlights_ref/tests/reading_plan.rs:822-833`.
4. **Resolver closure.** At `sync.rs:877-880`, call
   `resolve_parent_in(&config.bob_dir, ctx.parent_candidates(..), hint)` instead of
   `resolve_parent`.
5. **Coherence.** `consulted_parent` now records a real dependency. Archived refs that
   do not reopen stop attaching every root note as an observation. This removes the
   report's false invalidation source, and it is intended. Existing coherence and
   refresh tests must still pass. Where a test encoded the old false dependency, fix the
   test only when the new behavior is the correct one, and explain why in the commit
   message.
6. **Tests:**
   - An archived terminal ref with no reopen plans without calling the resolver, and its
     `consulted_parent` observation is false.
   - Reopen still resolves an open source parent, and still falls back to the inbox when
     the parent is closed or missing.
   - Scaling guard: add a test-only counter on candidate scans (for example a
     `#[cfg(test)]` `AtomicUsize` beside the accessor). Planning N archived PDFs and 4N
     archived PDFs in one `ScanContext` scans candidates at most once each time.
   - A dry-run `bob ref scan` on a fixture vault leaves the vault snapshot cache files
     byte-identical.
   - The existing scan JSON golden and integration tests stay byte-identical.
7. **Measure.** If a live vault exists on the host, run
   `/usr/bin/time -v bob ref scan -d -f json` before and after the change. A dry run
   takes no locks, and after this phase it writes no cache. Record wall time, user/sys
   CPU, and max RSS in the bead notes. The report expects about 303 → about 101
   user-CPU-s.

Gates: `just` check recipes the repo uses for Rust (fmt, clippy, tests).

## Phase `scan-pdf`: add a repeatable PDF selector to `bob ref scan` (bob-cli)

Read `cli_rules.md` and `docs.md` with `sase memory read` before editing.

**CLI** (`src/native/highlights_ref/cli.rs`): add `pdf_select_arg()` =
`-p, --pdf <PATH>` (spelled per decision `selector_spelling`) with `ArgAction::Append`,
an OsString value parser, and `conflicts_with("intake-only")`. Insert it alphabetically
in `with_scan_args`, between `no_hooks_arg` and `ref_dir_arg`. Help text: "Scan only
this library PDF (repeatable); skips the pre-scan hook and xlib/ intake". Keep help
consistent with siblings.

**Resolution** (`mod.rs`): factor the per-path logic of `resolve_pdf_argument` into a
helper that takes a path, and apply it to each value.

- Each path must end up under the configured `lib_dir`, be an existing regular file, and
  have a `.pdf` extension. Dedupe after resolution.
- Any other path fails the whole run before any lock or hook with coded error
  `pdf_not_in_library` and exit 1. The JSON coded error envelope must not touch the
  receipt.
- The message distinguishes outside the library, under `xlib/` (hint: queued intake is
  filed by `bob ref scan` or `bob ref scan -i`), missing, and not a PDF.

**Pipeline.** Introduce `ScanScope { Library, Pdfs(Vec<PathBuf>) }`.

- Thread it from `run_scan` through `scan_library` / `scan_library_json` →
  `apply_full_scan` → `prepare_full_scan_with_retry` → `prepare_from_inputs` /
  `prepare_from_inputs_once`.
- Store it on `PreparedFullScan` so `refresh_prepared_once`, `full_rebuild_prepared`,
  overwrite-recovery rebuilds, and lock revalidation keep it.

With `Pdfs`:

- **Hook.** Skip `configured_pre_scan_hook` / `run_hook`. The envelope `hook` reports
  `skipped` the same way `-n` does.
- **No intake.** `intake` is empty, `xlib/` is not walked (`xlib_members` empty), and
  `queued_xlib_count` and `record_scan_status` are skipped. A scoped run never updates
  intake health.
- **Membership.** Lib membership is the selected PDFs (stat only), so
  `capture_pre_scan_evidence`, `capture_shared_inventory`,
  `snapshot_pdf_companion_states`, `refresh_evidence_pdf_hashes`, and
  `complete_comparison_evidence` see only those PDFs and their companions.
  Output-collision validation must still catch a selected PDF whose ref note collides
  with another library PDF. Listing `lib/` names for that check is fine, but reading
  other PDFs' bytes is not. Confirm `validate_output_collisions` reads names only, or
  give it the name listing.
- **Hard requirement:** a scoped scan never opens or hashes an unselected PDF's bytes.
- **Markdown evidence.** The vault-Markdown baseline (`snapshot_vault_md_states`) and
  `RefTaskIndex::build` stay vault-wide when narrowing them would weaken coherence; task
  resolution genuinely needs the index. Measure their share and record it in the bead
  notes. Narrowing them belongs to the full-scan follow-up.
- **Unchanged:** pending-overwrite recovery; the lock-free no-work return; the
  `bob_sync.lock` → `scan.lock` order and the 120 s wait; the typed coherence check and
  refresh budget; hold evaluation (`-a` still selects `Exempt`, and without it
  `Evaluate`); the receipt written while the writer lock is held; and the Darwin
  `scan-finished` notification.

**Envelope** (`scan_json.rs`): add `scope: Option<ScanJsonScope>` to
`ScanReportEnvelope` and `ScanErrorEnvelope`, right after `write_pdfs`, with
`skip_serializing_if = "Option::is_none"`.

- A scoped run emits `"scope":{"kind":"pdfs","pdfs":["lib/…/x.pdf",…]}` with
  vault-relative paths from `scan_vault_relative`.
- A full scan omits the field, so its output stays byte-identical. Absence means full
  library, which is also true of every older bob.
- `summary.pdfs` counts the scoped PDFs.
- Update the "field order is the contract" doc comments. The change is additive, so no
  `!`.

**Human output:** full-scan output stays byte-identical. A scoped run may add a single
` (scoped)`-style qualifier to its summary line.

**Docs:**

- `docs/highlights-ref-sync.md`: fix the `bob ref scan` synopsis (line ~146 already
  lacks `-a` and `-i`; add them and `-p`), add a short "Scoped scan" subsection with the
  semantics above, and document `scope` wherever the scan envelope fields are documented
  (grep `write_pdfs` under `docs/`).
- Run `just docs-gen` and `just docs-check`.

**Tests** (alongside the existing scan integration tests):

- Dry run and write of one and of two selected PDFs: only their notes change, and an
  unselected PDF with pending work stays untouched.
- `pdf_not_in_library` for an outside path, an `xlib/` path, a missing path, and a
  non-PDF: exit 1, coded envelope, receipt untouched.
- `-p` together with `-i` is a clap conflict and exits 2.
- A configured hook that would fail or touch a sentinel file does not run. Intake status
  and the `xlib/` queue stay untouched.
- `scope` is present for scoped runs and absent for full runs (full goldens unchanged),
  including in the receipt when the writer lock was acquired.
- With `BOB_REF_READING_PROBE=reading` and a needed marker write: without `-a`, the PDF
  holds as `editor_active`; with `-a`, it writes per config.
- No unselected bytes: chmod an unrelated library PDF to 000 (skip the test as root). A
  scoped scan succeeds, where a full scan would fail on that file.
- Lock contention behaves like a full scan (`lock_busy`).

**Measure:** on a live vault, if present, time
`bob ref scan -d -f json -p <one lib PDF>` and record the wall time. The target is about
2 s or less.

## Phase `mac-save-scope`: scope the Highlights ⌘S scan in Bob Mac Capture

This phase works in the linked `bob-mac-capture` repo (open it with `/sase_repo`). Read
its `AGENTS.md` first. Never land Swift you have not compiled.

Depends on `scan-pdf` for the contract. Because of the old-bob fallback, landing does
not wait for the release train.

0. **Doctor check (report default, adopted).** Run `bob ref doctor` on the Mac over
   tailnet SSH (read `sase memory read tailnet.md` first) and record its hook line in
   the bead notes. This rules out a stray `BOB_HIGHLIGHTS_PRE_SCAN_HOOK` override.
1. **Carry paths.** Give `RefsScanOrigin.highlightsSave` an associated set of absolute
   PDF paths, or add a parallel scan request type. Change `RefsLibrary.requestScan`
   coalescing:
   - A queued follow-up keeps the **union** of requested PDF sets.
   - A queued `.panelKey` full scan subsumes any queued targeted set.
   - A targeted request made while a full scan runs still queues, because the running
     scan may have planned before the save.
2. **argv per origin** (`RefsFetching`):
   - Panel ⌘S: unchanged, `ref scan -a -w -f json`, with today's `-a` fallback.
   - Highlights save: `ref scan -n -w -f json -p <abs>…` (decision `save_argv`; add `-a`
     only under `keep_attended`).
   - Full fallback, used for `xlib/` under `xlib_save=full_scan` and for an old bob:
     `ref scan -n -w -f json` without `-a`.
   - When bob exits 2 rejecting `-p`/`--pdf`, remember `pdfFlagKnownUnsupported` per
     executable, mirroring `attendedFlagKnownUnsupported` in
     `Sources/CaptureCore/BobProcessClient.swift`, and retry once as the full fallback.
   - Targeted scans use their own timeout of 150 s, above bob's 120 s writer-lock wait.
     The panel keeps 300 s. Replace the stale comment at `RefsFetching.swift:62-64`.
3. **No AX at keyDown** (`HighlightsSaveKeyMonitor`, `HighlightsSaveScanTrigger`):
   - keyDown only arms the trigger.
   - Under `ax_read_timing=fsevents_first`, the trigger collects library `.pdf` paths
     from the `VaultChangeBatch.paths` it already receives while armed.
   - When the deadline fires: if any such paths exist, use them. Otherwise run a single
     `readCurrentDocumentPath()` after the deadline; prefer a current-tab-only read if
     the reader supports one.
   - Classify each path with `HighlightsSaveScanScope`: `lib/` → targeted; `xlib/` →
     decision `xlib_save`; outside → skip; unknown → decision `unknown_path` (default
     skip). This replaces the "deliberately permissive" branch.
   - Keep the `refs-save-scan-*` signposts and add the skip reason.

   > [!decision] ax_read_timing = ax_after_settle Ignore `VaultChangeBatch.paths` for
   > path resolution, and always make the single `readCurrentDocumentPath()` call after
   > the settle deadline fires. The trigger keeps using batches only for its
   > quiet-period timing.

4. **Deactivate flush.** When a Highlights-save targeted scan returns `held` rows with
   `reason == "editor_active"`, map their vault-relative `pdf` to absolute paths and
   remember them. When Highlights deactivates or terminates, request one targeted scan
   for the remembered set and then clear it. The monitor already observes those
   notifications; add an explicit callback rather than overloading `sync()`. A PDF that
   holds again is re-added. A completed full scan clears the set.
5. **Receipt `scope`.** Decode `scope` with `decodeIfPresent` in `RefsScanResponse`;
   absent means full. `RefsPDFUpdates` / `RefsPDFUpdatePresentation` add no busy
   notification or banner for `editor_active` holds in a receipt that carries `scope`,
   because only the save path issues scoped scans and step 4 retries those holds when
   you leave Highlights. Other hold reasons keep today's presentation. Without this,
   every ⌘S with a pending status change would announce a hold the app resolves by
   itself.

   > [!decision] save_argv = keep_attended Send `-a` on the targeted argv. A scan
   > running under `-a` never holds as `editor_active`, so drop step 4 (the deactivate
   > flush) and step 5's busy-notice suppression. Keep only the `scope` decode. Document
   > in `docs/refs.md` that a pending status change makes Highlights save and reload the
   > tab about 1 s after ⌘S.

6. **Copy and docs:**
   - `SettingsView.swift:169`, `docs/refs.md` (the "Scan after saving in Highlights"
     section; panel ⌘S lines stay), `docs/keyboard.md:29`, `docs/settings.md:49`.
   - `docs/protocol.md`: add the `ref scan -n -w -f json -p` row and its fallback.
   - Run `just docs-check`.
7. **Tests:**
   - `HighlightsSaveKeyMonitorTests`: no document-path read before the deadline;
     FSEvents path used without AX; unknown → skip; `xlib/` → full fallback.
   - `HighlightsSaveScanTests`: path collection while armed.
   - `RefsFetchingTests`: argv per origin, old-bob fallback, and targeted timeout.
   - Library/model tests: path-set coalescing and panel subsumption; the deactivate
     flush round trip.
   - Receipt tests: `scope` decode and busy suppression.
8. **Gates:**
   - Run `just portable-check`.
   - Run the scratch typecheck on the Mac per `AGENTS.md`. If the Mac is offline, say
     the macOS targets are unverified.
   - Run `Scripts/macos-ci-check` before landing.
   - After pushing, watch the exact-SHA macOS run to green with `/sase_monitor`.
9. **Follow-ups.** Record the epic's follow-ups below as `PROPOSED FOLLOW-UP:` notes on
   this phase's bead.

## Acceptance (Bryan, on the Mac, once a bob with `--pdf` and the new app are installed)

1. Save a library PDF in Highlights. The highlight lands in its note within about 2–4 s,
   and Highlights does not freeze.
2. Save with a pending status change. The receipt shows an `editor_active` hold with no
   busy notification, and the marker converges when you switch away (tick is the
   backstop).
3. Optionally, run `spindump Highlights` during any remaining stall.
4. Re-measure a full scan to confirm the P2 CPU drop.

## Follow-ups (recorded by `mac-save-scope`, not built here)

- **Full-scan performance** (report default, adopted: a separate plan reconciled with
  bob-cli-ne, whose per-PDF skip cache is narrower): P1 (consolidate the 8–10 SHA-256
  passes; stat-fingerprint change detection; de-duplicate `complete_comparison_evidence`
  while keeping removed-destination visibility; fix `assign_tree_owner`; shrink the
  `bob_sync.lock` revalidation window), P3 (persistent `pdf-marker-facts` cache), and P4
  (`RefTaskIndex` caching and read-only index builds during unlocked planning).
  Reconcile with bob-cli-ne.
- **Polish:**
  - Shrink the `NSFileCoordinator` critical section.
  - Run GUI-launched full scans at `.utility` QoS.
  - Refresh tick's refs fingerprint after a successful writing scan.
  - Audit the `vault_cache` `needs_persist` ping-pong.
  - Skip the post-scan `bob ref list` refresh when a targeted scan changed nothing.
  - Revisit the panel's 300 s timeout.
- **Note-first deferral split** (report default, adopted: defer). Record it only if
  held-save lag is reported after this epic lands. Under `save_argv=keep_attended` it is
  moot.
