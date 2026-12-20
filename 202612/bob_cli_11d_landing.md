---
tier: tale
size: medium
title:
  Land bob-cli-11d — prove the Bob task mirror in sase-bob's unit and real-binary
  suites, then close the epic
goal:
  sase-bob's source-backed check and real-binary E2E suite pass on the epic's final
  behavior, with the sase-21q video mirroring publicly and every privacy proof matching
  link_policy = surgical, and epic bob-cli-11d is closed with its plan marked done.
proposed_by: bbugyi200.athena.bob-cli-11d.land
proposed_with: claude/opus
bead: bob-cli-11d
status: done
---

- **PARENT:**
  [202612/bob_bead_task_mirror.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/bob_bead_task_mirror.md)
- **BEAD:**
  [bob-cli-11d](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-11d/README.md)
- **AGENTS:**
  - [bbugyi200.athena.bob-cli-11d.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-11d.land.md)
- **COMMITS:**
  - [490f3ba](https://github.com/bobs-org/sase-bob/commit/490f3ba8d5c2a87dab4e6216b08cad7bcd2ec6bb)
    — fix(mirror): match attachment previews and recovery to the verified draft

# Land bob-cli-11d: make sase-bob's suites prove the task mirror, then close the epic

Epic `bob-cli-11d` ("Bob beads become intent-complete, fail-closed mirrors of their
Obsidian task", plan `plan:202612/bob_bead_task_mirror.md`) has all eight phases closed.
Its code landed in sase-core `50ef7144`, bob-cli `430bab8b` + `7b267c78`, sase
`76a9dce932`, and sase-bob `0b03780`, `47fe0d3`, `aa39db5`, `15ad1bf`. The land agent
verified the product code is there. Phase `bob-cli-11d.6` changed product behavior
without updating or running tests, and `bob-cli-11d.8` added real-binary proofs that
never ran. The phase agents called the resulting red suites "environmental", but they
were not. sase-bob `main` is red on its own epic, and this tale finishes that work and
closes the epic. **You are this epic's landing.** Nothing resumes it after you, so the
final section's closeout is mandatory and happens in this same turn.

Read first: `sase bead read bob-cli-11d -r "<why>"`. Its notes include the land audit
and the follow-up triage, and the triaged tasks are already filed, so do not refile
them. Then read `sase bead read bob-cli-11d.6`, `.7`, and `.8` for phase context.

## Final decisions this work must honor (not reopened)

The epic's reviewer decisions are final:

- `mirror_audience = public_ok`: mirror attachments follow bead-store visibility for
  dispatch, redo, and claim alike. Agent claims on a `public_ok` public store attach
  publicly, and the claim publish-gate reminder is retired for mirror attachments.
- `link_policy = surgical`: keep link display text, vetted `https://` URLs, `bead:<id>`
  rewrites, and the `Task: <locator> · in <residence stem> ‹ <chain…>` header. Withhold
  everything else as `[private link]` / `[link withheld]`. The header is omitted when
  any chain stem is in `private_sources`.
- `over_cap_media = hold`, `retired_reqs = stubs`, `media_scope = all` (video, audio,
  PDF, clips).

Also honor `decisions:task-owned-sase-blocks` and `decisions:task-block-anatomy`: the
SASE fence and managed rows never enter `rows`. No bob-cli edit should be needed. If one
is, follow `decisions:bob-cli-releases-ride-a-daily-train` (no `Cargo.toml` version or
`CHANGELOG.md` edits).

**Never weaken an assertion to get green.** A test is stale only when it encodes
behavior the epic deliberately replaced. Then rewrite it to prove the new behavior with
at least the same strength. When a failure shows that production violates the plan or
the decisions above, fix production.

## Setup (all repos through `/sase_repo`)

1. Open `sase-bob`, `sase`, `gh:sase-org/sase-core`,
   `gh:sase-org/sase-research-artifacts`, and `chezmoi` with
   `sase repo open … -r "<why>"`. Use only the printed paths, and read each opened
   repo's `AGENTS.md`.
2. Build a debug bob from bob-cli `master` with `cargo build --locked --bin bob` in your
   bob-cli checkout. The binary is at `$CARGO_TARGET_DIR/debug/bob` when that variable
   is set, else `target/debug/bob`.
3. In sase-bob, build the **source-backed** venv. Never use the default PyPI venv,
   because PyPI sase/sase-core-rs lack the APIs main calls (tracked as `bob-cli-11m`):
   `SASE_PYTHON_PATH=<sase> SASE_RUST_CORE_PATH=<sase-core> just install-venv`. It takes
   about 15 minutes, so give it an explicit 40-minute tool timeout. Then run
   `uv pip install --python .venv/bin/python --no-deps <sase-research-artifacts>`.
4. Baseline (the lander measured these on `15ad1bf` + the lander's edits below):
   - Unit: `.venv/bin/pytest -q -p no:cacheprovider` → 42 failed / 1564 passed / 80
     skipped. The failures are 31 in `tests/test_store.py`, 9 in `tests/test_claim.py`,
     1 in `tests/test_config.py`, and 1 in `tests/test_reactions.py`.
   - Real-binary E2E (about 27 minutes, so give it a 60-minute timeout):
     `BOB_E2E_BIN=<abs debug bob> BOB_E2E_RESEARCH_CAPTURE=<chezmoi>/home/bin/executable_bob_research_capture SASE_PYTHON_PATH=<sase> SASE_RUST_CORE_PATH=<sase-core> .venv/bin/pytest -m e2e -q -p no:cacheprovider`
     → 15 failed / 59 passed / 6 skipped without the capture variable. Those 3 capture
     nodes only need `BOB_E2E_RESEARCH_CAPTURE`. Run single files while iterating.

The lander already committed these sase-bob edits. Keep them:

- `mirror_proofs` added to the allowed modes in `tests/e2e/real_sase_driver.py`.
- `_mp4_bytes`/`_m4a_bytes` in `tests/e2e/real_sase_mirror_proofs.py` now declare a
  20-byte `ftyp` box. The old 24-byte declaration over 20 bytes was correctly refused by
  sase's ISOBMFF check.
- The "flicker task was not drafted" assertion now reports request state and reason.

## Work

### 1. Unit suite: 42 stale or regressed tests

Reconcile each test with the epic's final behavior. The lander's triage of the causes:

- **`test_store.py` (31).** `ProjectedImage(mime_type=…)` became
  `ProjectedAttachment(kind, ext)` with no MIME, because the MIME comes from the
  prepared import, which core classifies. Several tests monkeypatch the retired
  `sase_api.prepare_task_image_import` or `agent_task_image_import_available`, but
  production now calls `prepare_task_attachment_import` /
  `prepare_agent_task_attachment_import` (keyword `expected_kind`) and
  `task_attachment_import_available` / `agent_task_attachment_import_available`. As a
  result, the real importer ran and refused (`image_refused`,
  `cannot resolve task attachment destination`, `missing writer`). Repoint the fakes,
  and keep the error-mapping matrix: transient `store_unavailable`, permanent
  `store_unknown`, everything else `image_refused`, and no path or filename in any
  message. Tests asserting an agent is private-only encode bob-cli-117.1's rule. Rewrite
  them to `mirror_audience = public_ok`: a public store plus `public_ok` gives a public
  audience with `owner_authorized`, and a private store gives private. Keep the
  separation between attachment audience and store visibility, plus the
  `destination_changed` checks. Confirm production passes a non-blank `writer` and an
  explicit destination. A blank writer reaching sase is a product bug.
- **`test_claim.py` (9).**
  - The publish-gate reminder (`sase bead attachment publish … --yes`) is retired for
    mirror attachments, so assert it is absent and the attachment is public on a
    `public_ok` public store.
  - The capability probes are renamed (`attachment_capability`).
  - The signature is now `agent_uploader_for(project, store_visibility, config)`.
  - Video (`mirror_flicker.json`) is supported now. The modern case must stop expecting
    `attachment_unsupported`: give the fake the import capability and assert the claim
    proceeds. Keep a hold case using an unsupported `file`-kind attachment.
- **`test_reactions.py` (1).** A flicker redo now drafts generation 2 with `video-1.mp4`
  instead of holding. Prove that, and keep a hold case with a genuinely unsupported
  kind.
- **`test_config.py` (1).** The `public_ok` schema description changed to "…bob task
  mirrors and verified attachments. private bead stores keep attachments private…".
  Assert the new wording.

### 2. Real-binary mirror proofs (`tests/e2e/test_real_sase_mirror.py`, new in 11d.8)

These proofs never ran before. After the lander's fixes the flicker task drafts. The
next failure is `sase bead read gh_e2e-org__sase-lab-1 … issue not found`: refresh the
store first with `refresh_bead_store(mixed.sase_beads_dir)`, as
`run_mirror_acceptance_proofs` does. Then drive every proof in
`run_mirror_tooling_proofs` to green:

- the sase-21q flicker video lands public and byte-identical, with no `·`;
- the marked-agent claim gets the same public attachment;
- a secret-bearing clip refuses before upload;
- an over-cap file holds;
- HEIC/SVG and title/req/checklist labels;
- the digest persisted (ledger v11) and shown by `sase bob mirror`;
- the privacy sweep.

Fix product bugs these proofs expose.

### 3. Real-binary privacy proofs (`tests/e2e/test_real_sase_privacy.py`, 2 nodes)

- `test_real_privacy_sentinels_cover_return_redo_grants_and_logs` (epic note #1). The
  privacy helper's allowed Bob-input leaf set lacks the schema-2 snapshot input leaves:
  `snapshot.title_parts[].text`, `snapshot.rows[].parts[].text`/`display`,
  `snapshot.attachments[].path`, and the relation target display/path. Allow them only
  on Bob's own CLI response surfaces (`shared.bob_cli[*].response.request(s)[*]…`),
  exactly as `sase_block.text` and the legacy task leaves are allowed. Do not widen any
  output surface.
- `test_real_privacy_mirror_acceptance_covers_notes_jpeg_pages_and_mixed_vis` fails with
  "two-notes read leaked a source path". `areas/sase-two-notes.md` comes from the
  decided `Task: <locator>` header. Allow the residence path only inside that exact
  header line, keep failing on any other occurrence, and keep failing on
  `img/mirror-two.png` anywhere. Then finish the rest of that proof.

### 4. Fake-SASE E2E harness (`tests/e2e/harness.py`, `tests/e2e/privacy.py`)

This covers 5 `test_crash_suite.py` nodes and 4 `test_privacy_timing.py` nodes. Their
sentinel expectations predate `link_policy = surgical`.

- `ZX9Q_AncestorPrivate` (the note's frontmatter parent, not in `private_sources`) now
  appears in the `Task:` header chain. Allow it only inside that header line on
  description/snapshot surfaces. Add a case that puts the ancestor stem in
  `private_sources` and proves the header and the marker are both absent.
- `https://zx9q.example.invalid/n` is a vetted https URL, so it is allowed only on
  description snapshot surfaces. Add a withheld-URL case (`http://`, userinfo,
  `*.local`, or a `token=` query) that proves `[link withheld]`.
- Every other sentinel stays forbidden: child task, sibling, image filename, mail lease,
  and the linked note's target name. Only the `secret` display text crosses.
- `test_worker_read_is_the_cleaned_snapshot`: the title is now `Water the ferns secret`
  because the link display text is kept.
- `test_video_only_note_holds_before_drafting`: an embed-only resolved mp4 now drafts
  with `video-1.mp4` and no `·` (the sase-21q fix). Rename and rewrite the test to prove
  that. Keep a fail-closed hold proof elsewhere, such as a stale bob giving
  `media_capability` or an unsupported `file` kind.

### 5. Gates

- In sase-bob, `sase tool run check` (ruff, ruff format, mypy --strict, pytest with
  coverage) must pass in the source-backed venv. The 5 CI-only pre-epic nodes
  (`bob-cli-11a`, `bob-cli-11p`, `bob-cli-11q`) pass locally with the research provider
  installed. If any fails locally, show it also fails on `15ad1bf` before calling it
  pre-existing.
- The full real-binary E2E run (with `BOB_E2E_RESEARCH_CAPTURE`) must have 0 failures.
  Record the counts.
- Update `docs/dispatch.md` / `tests/e2e/README.md` only where the proofs' documented
  behavior changed.
- Commit the sase-bob changes as Conventional Commits, for example
  `test(mirror): prove surgical links, public mirror attachments, and the sase-21q video end to end`.
  Do not wait for sase-bob CI. It stays red on the pre-epic nodes tracked above, and
  this closeout never waits on this work's own SHA, push, or CI.

## Final step: close epic bob-cli-11d (mandatory, same turn)

1. Run `sase bead epic-symbols bob-cli-11d`. At landing time it listed no entries. If
   any appear, resolve each (wire it up, privatize it, add a non-test pragma, or delete
   it per the Symvision epic-whitelist policy). Re-key one only to a still-open later
   bead that truly needs it.
2. `sase bead close bob-cli-11d --note "<verification>"`. The note states: the
   unit-suite and E2E counts before and after; which tests were rewritten as stale
   versus which product bugs were fixed (with commit SHAs); that the lander's
   integration review found nothing to integrate; and that follow-ups bob-cli-11i…11q
   and the bob-cli-jn +1 were filed by the lander. Never use `--force` to make the close
   succeed. If it is refused, fix the cause.
3. Run `just symvision` in the bob-cli checkout if the recipe exists, and confirm the
   whitelist is clean.
4. Set `status: done` in the frontmatter of the epic's plan file. That is the `PLAN`
   path `sase bead read bob-cli-11d` prints for `plan:202612/bob_bead_task_mirror.md`
   (currently `status: wip`).
5. `bob-cli-11d` has no `parent_bead`, so there is no parent to roll up.
