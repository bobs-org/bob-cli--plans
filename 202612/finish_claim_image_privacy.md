---
tier: tale
title: Finish image-claim privacy checks and land bob-cli-117.1
goal:
  Preserve the authorized store visibility through claim recovery and offer only the
  assigned worker a gate for publishing mirrored task images.
size: medium
proposed_by: bbugyi200.athena.bob-cli-117.1.land
proposed_with: codex/gpt-6.3-astra
bead: bob-cli-117.1
status: done
---

- **PARENT:**
  [202612/claim_private_image_mirror.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/claim_private_image_mirror.md)
- **BEAD:**
  [bob-cli-117.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-117/bob-cli-117.1.md)
- **AGENTS:**
  - [bbugyi200.athena.bob-cli-117.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-117.1.land.md)
- **COMMITS:**
  - [94d0d9a](https://github.com/bobs-org/sase-bob/commit/94d0d9a49f60be2b4dbeaf39f02d5e06624ef26c)
    — fix(claim): enforce authorized visibility and worker-only publish gate

# Finish image-claim privacy checks and land bob-cli-117.1

Complete the landing in this turn. The approved epic is
`plan:202612/claim_private_image_mirror.md`, with the final reviewer choice
`claim_image_publish = gate`. Both phases are closed. The private import in sase
e786a8d86dc81775e63c51779fb967afc6b71f1f and the claim integration in sase-bob
96e585ede4410e14ada67cc7a5504f100bbbd0da already work for the original screenshot. Keep
both. The remaining work is in sase-bob and the landing records.

Use `/sase_repo` to open `sase-bob`, `sase` and `plans` with a reason and use their
printed paths. Read any checkout instructions. Review the epic landing notes with
`sase bead read bob-cli-117.1 -r "Check remaining landing work"` and the original plan
with
`sase artifact read plan:202612/claim_private_image_mirror.md "Verify landing scope"`.
Check for intervening changes to the affected paths. Use `/sase_memory_read` for bead
and artifact rules. Leave Bob vault files and live claims alone.

## 1. Enforce the visibility that authorized the claim

In sase-bob, `src/bob_sase/claim.py::_resolve_route_and_privacy` resolves the effective
mode and explicit output stores, including SASE block routes.
`draft.py::prepare_task_mirror` currently calls `directory.visibility(project)` again
after the fresh bead-store lookup. This uses direct mode without the block's output
stores. A fresh probe can also change the resolver's cached answer. A private decision
can therefore admit a public bead and expose the task text even while the image stays
private.

- Remove that second mode lookup. Use `target.store.visibility` from the original
  authorization in `_prepare_claim_mirror`, either comparing it with the captured
  `PreparedMirror.store_visibility` there or passing it explicitly to the agent
  preparation branch. With images, refuse a private authorization and public bead store
  as `destination_changed` before a new reservation, upload or adoption. Keep
  `store_unknown` for unproven stores. Preserve the current fresh comparison before
  upload and preflight adoption.
- Protect a resumed claim too. An existing private reservation must not be adopted or
  advanced onto public beads just because the new invocation resolves public and the
  project is in `public_ok`. Check the saved `req.visibility` as well as the new
  authorization before proceeding with that image mirror, including when the prepared
  mirror came from the pre-lock probe. Keep the ledger, Bob claim and successful result
  consistent about the request's mode visibility. Never rewrite the saved scope to make
  a retry succeed. Preserve the valid case where another output makes the mode public
  and the beads are private.
- In `tests/test_claim.py` use `ClaimHarness`, `MemoryUploader` and an anchored image
  task. With no `public_ok`, have a block analyzer return
  `output_stores=("beads", "agents")`, have the resolver report private for those
  explicit stores and public for a bare lookup, and return public from `beads_store`. On
  96e585e this attaches as private with one upload and one bead. Assert refusal and zero
  reservations, uploads, bead creates, vault claims or turn bindings. Exercise this with
  `SaseDirectory` and the real `VisibilityResolver` cache. Give the project beads,
  agents and plans sidecars. Stub only `_lookup` to report private except for fresh
  probes of the beads slug, which report public. I reproduced an incorrect attach in
  both plan mode and the explicit block case while ordinary direct mode correctly
  refused. All three should refuse. Keep the SASE block opaque in the quoted task per
  bob-cli `decisions:task-owned-sase-blocks`.
- For recovery, set `crash_after_create` on a private claim. Retry with both mode and
  bead store public and `public_ok` enabled. This currently adopts, returns public and
  writes private to Bob. Assert safe refusal, the reserved row intact, no adoption or
  further upload, and successful idempotent recovery when the private store returns.
  Cover unknown or changed fresh visibility on the matching-draft path. Preserve
  manifest and remote confirmation checks.

## 2. Restrict publication offers to the worker's mirrored task images

`claim.py::_publishable_private_attachment_names` iterates the whole roster.
`sase_api.py::_stored_attachments` folds every note by name. Replaying even a text-only
claim after adding a private `later-report.txt` currently offers a publish command for
that file. In research, both the assigned `.final` worker and the `.linker` receive the
offer.

- On attach and `_replay_launched`, require the actual owning worker
  (`caller.facts.agent == target.worker_agent` and the existing ownership check) for
  image offers. Preserve normal linker delivery and binding. Keep the fresh public
  bead-store and owner `public_ok` checks. Use the request's destination for these
  checks. Suppress offers on uncertainty.
- Identify images from the stored generated initial note and its attachment descriptors.
  Reuse the format from `draft.py::_initial_bead_note` and `image_label` with canonical
  extensions. Preserve initial-note attachment identity in the read adapter if needed.
  Intersect with the current roster by name and digest and require current private image
  visibility. Ignore unrelated notes, arbitrary names, later additions including other
  PNGs, replaced digests and already public entries. Keep full-roster comparisons for
  draft recovery. Never interpolate arbitrary note prose or filenames into commands.
- Offer each qualifying generated name once as a human option through `/sase_gate` using
  `sase bead attachment publish <id> <generated-name> --yes`. Claim must never execute
  it. Replay uses stored evidence without image export or another upload. Keep the
  approved human approval path and SASE `decisions:gates-never-block`.
- Extend the harness, fakes and real-store adapter tests as needed. Include text-only
  replay with a later private file, image replay with unrelated attachments, a replaced
  or published image, and a research swarm in which only the assigned worker sees the
  offer. Verify legitimate offers for CLI, skill and macro claims, one bead and one
  upload per distinct image across recovery and replay. Check the second-image failure
  test also asserts no worker binding. Keep tick and redo store-selected and the agent
  path private-only. Leave the core policy and host refusal intact per SASE
  `decisions:rust-core-required`.

## 3. Verify the repair

Use current SASE source with the agent API and matching Rust bindings. If needed, open
`sase-core` via `/sase_repo` and use the sase-bob Justfile's `SASE_PYTHON_PATH` and
`SASE_RUST_CORE_PATH` source setup. Run focused claim, store, SASE API and related
tests, including the real private Git PNG round-trip and marked-host refusal. Run
`sase tool run check` in sase-bob (the guarded `just check` per SASE
`decisions:guarded-recipes` and `decisions:check-full-is-explicit`). Skip `check-full`.
Investigate new failures. The three research tests in bob-cli-11a failed on the original
baseline without the research macro. Keep that independent issue separate and record the
actual check result.

The lander verified the original live task by preparation only. If repeating that check,
use `BobClient.request_for_task("sase:updates-stopwatch")`, resolve its route and call
`prepare_task_mirror(caller="agent", ...)` under the agent marker. Expect private
`image-1.png` and its matching note token if still present. Never upload live bytes,
create a live claim or change the vault for verification.

## 4. Finish the landing in the same turn

There is no further land agent. After verifying the changes, finish these steps before
finalization. Do not wait for this turn's SHA, push or CI.

1. Recheck both completed phases, the landing notes and any post-audit drift. Run
   `sase bead epic-symbols bob-cli-117.1` and resolve every listed entry by wiring,
   privatizing, removing, or using a justified non-test pragma. Re-key only if an
   identified still-open later bead actually needs the exemption. Recheck until empty.
2. Read `sase bead read bob-cli-117 -f json -r "Verify parent return and rollup"`.
   Parent task bob-cli-117 requires a return and delegated child close. Verify the
   complete task mirror and record this before closing the epic, unless a valid done
   return is already present.

   ```sh
   sase bead return bob-cli-117 -o done \
     -s "Bob claims mirror task notes with private images. Only the assigned worker can offer the task images for human-approved publication." \
     -v "Run the sase-bob claim and store tests. Check that the bead has the image reference and private attachment, and replay offers only that image without another upload." \
     -e e786a8d86dc81775e63c51779fb967afc6b71f1f \
     -e 96e585ede4410e14ada67cc7a5504f100bbbd0da \
     -e plan:202612/claim_private_image_mirror.md
   ```

3. Run `sase bead close bob-cli-117.1 --note "<verification>"` with the actual
   verification, integration and all follow-up outcomes. Include the two phase commits,
   derived-store and retry checks, worker-only replay, private PNG and host refusal,
   check results and symbol audit. Phase 117.1.1 #2 was resolved by pointing Symvision
   at the opened plugin, so no URI fix was needed. Its #3 is bob-cli-119. Phase 117.1.2
   #1 is bob-cli-11a. The unrelated stopwatch lint is bob-cli-11b. Neither phase had a
   NO COMMIT entry. If refused, fix remaining symbols or finish missing work and retry
   normally. Never force a successful landing.
4. Run `just symvision` wherever the recipe exists. In sase set
   `SYMVISION_EXTERNAL_REPO_PATHS` to the opened sase-bob path and distinguish
   bob-cli-11b from any new failures. The bob-cli and sase-bob checkouts currently have
   no such recipe. Set only the original plan's frontmatter `status: done` in
   `202612/claim_private_image_mirror.md` under the opened plans checkout. Verify the
   status. Keep unrelated plans unchanged.
5. Run `sase bead read bob-cli-117.1 -r "Need the parent link"` then reread bob-cli-117
   to confirm that delegated close recorded done. If still open, verify the task is
   satisfied, record the required return above if missing, then run
   `sase bead close bob-cli-117 --note "<what you verified>"` normally. Finish through
   `/sase_final` with the completed repair and plan status accounted for.
