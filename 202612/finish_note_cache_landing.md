---
tier: tale
size: medium
title: Finish the shared vault cache landing and close bob-cli-s9.10.1
goal:
  Close the remaining bob-cli-s9.10.1 gaps (warm envelope re-serialization, stats-facts
  test matrix, namespace docs, final benchmarks), then land the epic and its parent
  phase bob-cli-s9.10.
proposed_by: bbugyi200.athena.bob-cli-s9.10.1.land
proposed_with: claude/opus
bead: bob-cli-s9.10.1
status: done
---

- **PARENT:**
  [202611/remaining_note_caches.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/remaining_note_caches.md)
- **BEAD:**
  [bob-cli-s9.10.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-s9/bob-cli-s9.10.1.md)
- **AGENTS:**
  - [bbugyi200.athena.bob-cli-s9.10.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.10.1.land.md)
- **COMMITS:**
  - [a4635b3](https://github.com/bobs-org/bob-cli--plans/commit/a4635b35e0c3ed40ce9d0a1b0cfc73e39fcde2fe)
    — docs(plan): mark remaining_note_caches done after s9.10.1 landing

# Finish the shared vault cache landing and close bob-cli-s9.10.1

This tale completes and **lands** epic **bob-cli-s9.10.1**, "Finish the shared vault
cache and migrate remaining note scanners". The epic implements phase **bob-cli-s9.10**
of the outer epic bob-cli-s9. Its approved plan is
`plan:202611/remaining_note_caches.md`. Read it, including its section "Child-epic land
agent: combined acceptance and closeout". All eight phase beads (bob-cli-s9.10.1.1
through .8) are closed. Their code is on master: `4585fac7`, `3a7d4ab3`, `68f96b62`,
`fe35c8d7`, `4454c239`, `9f1db05d`, `d15e0a6d`, `e7d91c19`, `ac7ebee9`, `05944905`,
`7932d531`, plus the stats test-harness fixups. The land agent found four gaps, listed
below. No land agent resumes after this tale, so its final step closes the epic and its
parent phase.

## What the land agent already verified (do not redo)

- `just check` on master `7932d531` exited 0: 13,851 passed, 0 failed, 6 ignored. Cache
  suites in that run: `tasks_cache`, `snapshot_cache`, `projects_cache`, `ref_cache`,
  `gmail_list_cache`, `stats_cache`, `capture_cache`, `reconcile_cache`, and
  `vault_cache` unit tests.
- The clean-base failures recorded by phase .1 (moved_tests clippy, two docs tests) and
  phase .8 (`completion_is_read_only`, `gmail_list_cache` clippy) are fixed on master.
- Every child `PROPOSED FOLLOW-UP:` is triaged; the outcomes are in note #1 on
  bob-cli-s9.10.1. Task **bob-cli-sl** was created for task-link completion caching.
  **bob-cli-jg** received a +1 for the archive pair census. A note on **bob-cli-s9.10**
  routes the 50 ms related-lane miss to the outer epic. Do not refile them.
- Integration review of non-epic commits since the epic started found nothing that must
  move onto the cache. Reviewed: completion read-only `c207dda5`/`d3bb205c`/`1d05649c`,
  Gap Time periods `16c16f69`, reconcile membership `883e4d53`, tick dirty-input gates
  `b54acddf`, and dependent-moves writers. Tick gates hash their own stat-only inputs
  and the dependent-move writers need fresh reads.
- `sase bead epic-symbols bob-cli-s9.10.1` lists no entries.
- Release build of `7932d531` on athena against the real vault (read-only), private
  `XDG_CACHE_HOME`, `BOB_NOW="2026-12-01 12:00:00"`, 7 runs after 2 warmups, host load
  about 8–10:
  - `stats show -a -f json -r 4w`: warm 422 ms, bypass 488 ms.
  - `periods show -f json`: warm 403 ms, bypass 473 ms.
  - Warm and bypass stdout were byte-identical for both commands.
  - The `stats-facts.json` envelope is **20 MB**, mostly retained note `contents`.

## Governing decisions

- `decisions:bob-cli-releases-ride-a-daily-train`: no `Cargo.toml` version or
  `CHANGELOG.md` edits; no public CLI/JSON break.
- `decisions:mac-capture-is-a-thin-client`: no daemon or frontend cache.
- `decisions:today-is-read-from-the-ledger`, `decisions:task-status-is-derived`,
  `decisions:task-lanes-are-sticky`, and `decisions:gap-time-is-read-from-the-ledger`:
  cache authored facts and raw dates only. Do not persist today, lanes, urgency, date
  validity, spans, Gap Time, or other read-time judgments.
- `decisions:similar-tasks-are-a-settled-heads-up`: the 50 ms related-lane miss is
  already routed to the outer epic. Do not change capture-related behavior here.
- `decisions:decision-rules-are-read-at-planning-time`: these citations carry the
  constraints.

No memory edits are part of this tale. Do not close bob-cli-s9 or bob-cli-s9.18. Use
real-vault runs (`BOB_DIR=~/bob`) only for read-only benchmarks. Before and after, check
that `git -C ~/bob status --porcelain` is unchanged. Never touch the user's normal
`~/.cache`; always use a private temporary `XDG_CACHE_HOME`. For release builds and
benchmark runs longer than a couple of minutes, use `/sase_monitor`, or run them in the
foreground with large explicit timeouts.

## Step 1 — Stop re-serializing unchanged warm envelopes (epic-caused, from .7 #4)

All three loaders in `src/native/vault_cache.rs` serialize the whole new envelope on
every writable warm run, only to compare it with the old bytes. The loaders are
`load_namespace_at`, `load_namespace_lenient_at`, and `load_namespace_captured_at`. On
the real vault that is ~6.9 MB for `snapshot-facts` and ~20 MB for `stats-facts`. Hits
also clone cached facts twice: once into the output and once into `entries`.

- Track whether the envelope changed instead of serializing to find out. It changed when
  any of these holds:
  - there was no valid old envelope;
  - a reread file's new `CacheEntry` differs from its cached entry in `fingerprint`,
    `content_sha256`, or `racy` (equal digests imply equal facts, because facts are
    reused from the cache when the digest matches);
  - a file was parsed with no cached entry;
  - a previously cached file is now missing from `entries` (compare entry counts after
    the loop, or track removals).
- Serialize and persist only when the envelope changed. Persistence still goes through
  `admit_cache_write`.
- Move cached entries out of a mutable old envelope (`files.remove`) so a pure stat hit
  clones its facts once, not twice.
- Keep these behaviors unchanged: an unchanged warm run never rewrites (existing test
  `warm_hit_avoids_parser_and_does_not_rewrite_cache`), racy rereads, bypass, read-only
  lenient loads (which already skip persistence), and captured-bytes semantics.
- Add `vault_cache` unit tests for these cases:
  - an unchanged warm load performs no envelope serialization (use a test-only counter
    or a seam on the serialize call);
  - deleting a cached file rewrites the envelope without it;
  - a racy entry that becomes stable flips `racy` and is persisted.
- Run `cargo test --lib vault_cache` and all eight `tests/*_cache.rs` suites.

## Step 2 — Complete the stats-facts test matrix (phase .6 gap)

`tests/stats_cache.rs` has only two tests. The phase plan required the coverage below.
Add it with the shared `tests/support/vault_cache.rs` `Harness`. Use the existing
`fixture`/`run_at` helpers and `BOB_NOW`/`BOB_CONFIG_FILE` pinning. Every case compares
warm output with a `BOB_NO_CACHE=1` run on the same inputs using `assert_same_output`.
Where a case claims warm facts were reused, prove it with a poisoned fact. Keep helpers
local to the test file; earlier fixups moved them there on purpose.

1. **Settings:**
   - A custom status setting changes the `stats-facts` input fingerprint, and the warm
     output follows the new settings.
   - A non-dataview `taskFormat` refuses with the same stderr and exit status in cold,
     warm, and bypass runs.
2. **Archive binding:** change or rename the source note bound to a `done/` archive note
   while leaving the archived task note untouched. Residence and attribution must match
   bypass.
3. **Parent-only edit:** edit only a parent note. Untouched child facts must give the
   new `parent_of` result (check through homes or attribution output).
4. **Clock default:** change only an area/project note's off-clock default. Worked and
   off-clock attribution for untouched task notes must follow it.
5. **Journal-only edit:** edit only the journal input that `read_journal` reads. The
   report changes immediately and matches bypass.
6. **Day spans:** use a daily note with span rows and an open timed entry. Check warm
   versus bypass parity, then advance `BOB_NOW` with warm facts and check that
   `open_timed` and open-past health change and still match bypass.
7. **Malformed and missing dates:** invalid and missing `created` values are counted
   identically.
8. **Common mutation matrix:** cover each of these:
   - an edit;
   - a same-size rewrite with restored mtime;
   - atomic replace by rename;
   - create, delete, and rename;
   - corrupt envelope bytes;
   - a namespace-schema mismatch in the envelope;
   - unwritable cache storage (results still correct, nothing persisted);
   - two vaults staying isolated.
9. **periods:** add a `periods brief` or `periods show` case. After a source edit, warm
   output must still match bypass, and a poisoned stats fact must change warm periods
   output, proving periods reads the namespace. The existing copied-binary test covers
   the namespace for both commands; note that in a comment.

If a case exposes a real parity bug, fix it in `src/native/stats/index.rs`. Keep raw
dates and authored statuses in the facts and recompute judgments after load. Run
`cargo test --test stats_cache`, the stats and periods lib suites
(`cargo test --lib native::stats`, `cargo test --lib native::periods`), and the CLI
stats/periods tests.

## Step 3 — Developer docs for every namespace

Before editing `docs/`, read the docs memory with `sase memory read docs.md -r "<why>"`.
Update `docs/develop/vault-cache.md` so it describes all eight namespaces. Today it
omits `gmail-list-facts` and `stats-facts`. Use a compact table or list with these
fields for each namespace:

- name and schema;
- input fingerprint (settings bytes, folder, and so on);
- membership policy (Tasks skips dot and excluded dirs; Gmail includes hidden mail
  directories, lowercase `.md` for the index, and case-insensitive Markdown for
  backlinks; stats includes ordinary Markdown the Tasks inventory may omit; refs apply
  their `.assets`/conflict rules; reconcile uses captured bytes);
- what is cached;
- what is recomputed after load. For stats: archive residence, parent resolution, date
  validity, journal state, day spans, and Gap Time. For Gmail: live archive and
  dead-link journals, account scoping, and link template.

Also document:

- the lenient, read-only, and captured-bytes loader variants;
- that completion is read-only for the cache;
- **Measured limitations**, from Step 4's numbers:
  - reconcile parsing is ~1–5% of its runtime; the rest is mandatory capture;
  - Gmail is near its floor;
  - the stats envelope retains note bodies (20 MB) for homes, archive pairing, and
    period briefs;
  - capture-related misses its 50 ms budget, routed to the outer epic;
  - task-link completion is uncached (bob-cli-sl);
  - the archive pair census sits outside the shared cache (bob-cli-jg).

Keep the existing storage/identity, revalidation, and bypass sections accurate. Run
`just docs-gen` and `just docs-check`.

## Step 4 — Final combined benchmarks and acceptance artifact

On athena, build `cargo build --release` from the final tree. Copy the binary to a
temporary path so later rebuilds cannot change it mid-run. Run
`BOB_DIR=~/bob scripts/dev/bench_scans -b <copy> -r 5 -w 2` for all 11 commands in three
modes:

- `--cold`;
- warm (default; the script uses a private per-binary cache);
- bypass, with `BOB_NO_CACHE=1` exported to the script.

Repeat with `--date-env gdate` if that matches the s9.1 table's conditions. Record the
stat-inventory floor with the ignored real-vault test
`measure_real_vault_task_cache_components` (in `src/native/dataview/tasks/index.rs`) or
an equivalent `find`/stat timing. Also record per-namespace envelope sizes from the
private cache directory after the warm runs. For `stats`, add a short component profile
of warm time (namespace decode versus post-load hydrate/homes), using temporary
instrumentation that you revert, or `perf`.

Write an aggregate-only Markdown report with no private vault content. It must cover:

- host, SHA, build mode, load average, file counts;
- cold/warm/bypass median and p95 per command;
- stat floor and cache sizes;
- a comparison with the core-ready baseline
  (`sase artifact read file:explicit:b3f9d617aa497d6ed39d5a7c -r "<why>"`) and with the
  optimized bench-clock table on bob-cli-s9.1
  (`sase bead read bob-cli-s9.1 -r "<why>"`), noting vault and build drift;
- the outer **3x warm** target per interactive command, with the named residual cost for
  every miss.

Register the report: read `sase_artifacts.md` with `sase memory read`, then use
`sase artifact create ... --bead bob-cli-s9.10.1`. Put the numbers into Step 3's
"Measured limitations".

## Step 5 — Verify

Run `just check` (not `check-full`), `just docs-check`, and `just symvision`. Fix
anything this tale or the epic introduced. A failure that reproduces identically on
clean master `7932d531` goes through `/sase_new_task`; record the outcome in the close
note.

## Step 6 — Closeout (final step)

1. Record target misses for the outer epic. For every benchmark command that misses the
   3x warm target, add one consolidated `PROPOSED FOLLOW-UP:` note on **bob-cli-s9.10**.
   Name each residual cost and reference the artifact. Per the epic plan, s9.18 triages
   these; do not create task beads for them.
2. Run `sase bead epic-symbols bob-cli-s9.10.1` and
   `sase bead epic-symbols bob-cli-s9.10`. Resolve every listed `--epic-symbol` entry:
   wire it up, privatize it, add a non-test pragma, or delete it. Re-key an entry only
   to a still-open bead that genuinely needs it.
3. Close the epic with `sase bead close bob-cli-s9.10.1 --note "<verification>"`. The
   note lists:
   - the integrated implementation (the eight namespaces and their commits);
   - this tale's envelope-serialization fix, stats matrix, and docs;
   - the parity and cross-binary tests;
   - the measurements and limitations, with the artifact ref;
   - the follow-up outcomes already recorded on note #1.

   Never use `--force`. If the close is refused, fix the reported cause and close again.

4. Run `just symvision` and confirm the whitelist is clean.
5. Set `status: done` in the frontmatter of the epic's plan file. That is the PLAN path
   shown by `sase bead read bob-cli-s9.10.1 -r "<why>"`,
   `202611/remaining_note_caches.md` in the plans repo.
6. The epic's parent is **phase bead bob-cli-s9.10**. Verify that this child epic
   completed that phase's scope: note-level namespaces for frontmatter/roles, project
   scan, refs, Gmail, stats, capture targets, and reconcile; every benchmarked scanning
   command migrated or justified with evidence; a cross-binary test for every consumer
   (its GUARD note #1). Then close only that phase with
   `sase bead close bob-cli-s9.10 --note "<integrated implementation, parity and build-guard tests, measurements and limitations, artifact ref>"`.
   Leave the outer epic bob-cli-s9 and bob-cli-s9.18 to their own agents.
