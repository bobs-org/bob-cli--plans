---
tier: epic
title: Let `sase bob claim` mirror task images as private bead attachments
goal: '`sase bob claim` on a Bob task that embeds images attaches a bead that carries
  every image (as private attachments) instead of refusing with `image_refused`.'
phases:
- id: agent-private-import
  title: 'sase: agent-safe private task-image import'
  size: small
  depends_on: []
  description: 'agent-private-import: In the sase repo, add a supported `prepare_agent_task_image_import`
    entrypoint that imports one verified task image into the destination''s private
    attachment stores only, gated by the existing core attachment audience decision,
    so an agent process can mirror task images without the trusted-host table.'
- id: claim-private-mirror
  title: 'sase-bob: claim mirrors images through the agent-private import'
  size: medium
  depends_on:
  - agent-private-import
  description: 'claim-private-mirror: In the sase-bob repo, make every `sase bob claim`
    image mirror use an agent uploader backed by the new sase entrypoint, separate
    image audience from bead-store visibility, add a real-sase regression for the
    1oz failure, and fix the bob_claim skill''s locator wording.'
decisions:
  claim_image_publish:
    ask: Should image claims on public bead stores in public_ok offer a publish gate?
    choices:
      private: Keep images private and let you request publication separately
      gate: Ask the agent to offer publication through /sase_gate after attaching
        privately
    default: private
    why: The private copy completes the claim without interrupting work for a publish
      decision
    answer: gate
proposed_by: bbugyi200.athena.1p1--review
proposed_with: codex/gpt-6.3-astra
parent_bead: bob-cli-117
decided_by: reviewer
decided_via: tui
create_time: 2026-12-20 08:37:15
status: done
bead_id: bob-cli-117.1
---

- **PROMPT:** [prompts/202612/claim_private_image_mirror.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/claim_private_image_mirror.md)
- **BEAD:** [bob-cli-117.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-117/bob-cli-117.1.md)

# Let `sase bob claim` mirror task images as private bead attachments

## Problem

Agent `1oz` (sase project, 2026-12-20) was assigned the `^updates-stopwatch` task in
`~/bob/sase.md`. That task's notes embed a screenshot
(`![[img/20261218_155908.png|400]]`). Its
`sase bob claim sase:updates-stopwatch --mode auto --if-writer -f json` refused with
`reason: image_refused`, `message: image request refused`, so the work ran unbound and
the Bob task never got its tracking bead or Agent Card.

Root cause, reproduced on athena by calling sase-bob's own mirror path:

1. Claim requires a live root agent with `SASE_ARTIFACTS_DIR/agent_meta.json`.
   `resolve_launch` reads the agent name from `SASE_AGENT_NAME` or the metadata.
2. For an image task, `bob_sase.draft.prepare_task_mirror` builds a `HostUploader`
   (`bob_sase.store.host_uploader_for`). That calls sase's trusted-host
   `sase.bead.attachments.task_import.prepare_task_image_import`.
3. `_effective_caller()` in that module returns `"agent"` whenever
   `agent_marker_present()` is true. The sase-core table
   `task_image_import_audience_decision` then refuses with rule `agent_caller` ("agent
   caller cannot import a task image"). sase-bob maps that `TaskImagePolicyError` to
   `image_refused` / "image request refused".

The refusal is deliberate in sase-core: the trusted-host table is the owner-authorized
path that publishes images to a public `attachments` store, and agents may never widen.
The core module's own doc says agent and stdin imports "keep going through
`attachment_audience_decision`, which normally fails them private". The bug is in
sase-bob: claim reuses the host-only uploader in a process that can never be the host.
In a marked agent process this refusal happens before reserving a new request or
creating a bead. The image claim tests in `tests/test_claim.py` inject `MemoryUploader`,
so they never exercise the real policy. The real-sase claim e2e case has no image task.
The host round-trip test in `tests/test_store.py` clears the agent markers.

## Chosen fix

Bryan's rule for this task: **all data from the Obsidian task must reach the bead.**
Dropping or deferring images is ruled out. So is bypassing the agent check (scrubbing
agent env vars, or passing `caller="host"` from an agent), because that would let any
agent publish arbitrary bytes publicly. The fix:

- **sase** gains an agent-safe, private-only import entrypoint. It reuses the
  trusted-host import's verified staging, placement, upload, and remote confirmation,
  but takes its audience from the existing core `attachment_audience_decision`. That is
  the same table `sase bead note` stdin attachments use. With no path, a clean,
  under-cap image on a public bead store gets `private` by rule `fail_private`. Earlier
  rules can also require private storage. Under sase's `decisions:rust-core-required`,
  core owns that policy and Python only composes it with a private-only guard. No
  sase-core change is needed.
- **sase-bob** claim always mirrors images through that entrypoint. The bead gets every
  image as a 🔒 private attachment, even when the bead store is public and the project
  is in `public_ok`. The bytes go to the project's `attachments-private` (or `large`)
  store and are confirmed there before the claim attaches. The claim engine also handles
  the enforcement-enabled `#bob(...)` macro on the writer
  (`macro_steps._bind_via_claim`, `source="macro"`). Its images follow the same rule as
  CLI and skill claims. The scheduled dispatch tick and redo continue to use
  `prepare_dispatch_mirror` and the host policy. Only a public **bead store** with owner
  authorization and passing host checks gets public images.
- Never attach an incomplete mirror. Preparation can populate the local CAS, and an
  upload failure can leave a retryable reservation and earlier private objects. Create
  or adopt the bead only after confirming every distinct image remotely.
- A human may later run `sase bead attachment publish <id> <name>` for an eligible
  image. `cli_attachment_publish.py` checks the bead store, size, local metadata and
  current scan. A private store, an over-cap image or a known secret blocks publishing.

Alternatives rejected:

- A host tick that uploads images after the claim. The agent works against an incomplete
  bead, and it breaks "an incomplete mirror is never claimed."
- Changing the sase-core trusted-host rule to admit agents. The generic core table
  already encodes "agents can only narrow."
- Composing sase private modules (`_task_import_stores`, `upload.transfer`) directly
  from sase-bob. That makes the plugin depend on sase internals instead of a supported
  entrypoint.

No bob-cli code changes: `bob agents requests --image-index` already exports the bytes
correctly. No bob-cli decision record governs claim or bead attachments. The bob-cli
release-train rule does not apply because bob-cli is untouched.

## Phase `agent-private-import` (sase repo)

Open the sase repo with `/sase_repo` (`sase repo open sase -r "<why>"`) and work only in
the printed path. Read its `AGENTS.md` and use `/sase_memory_read` there for
`docs_writing.md` before editing docs and `lint_and_test.md` before verification. Run
`sase tool run check` in that checkout per sase's `decisions:guarded-recipes` and
`decisions:check-full-is-explicit`.

1. In `src/sase/bead/attachments/task_import.py`, add and export
   `prepare_agent_task_image_import(destination_context, provenance, stream) -> PreparedTaskImageImport`.
   - **Private only.** Require `provenance.destination == "private"`. Anything else
     (`public`, `unknown`, `None`) raises `TaskImagePolicyError`, with a generic reason
     and a distinct rule such as `agent_private_only`. It must work with or without an
     agent marker. Never consult `_effective_caller` or the trusted-host table, and
     ignore `owner_authorized`.
   - **Stores.** Resolve the destination with `resolve_destination_project_and_ctx` and
     pick stores with `select_destination_stores(dest_info, dest_ctx, "private")`.
     Unpack the returned `(resolved_dest, stores)` and require a private destination
     with only private tiers (`git`, `large`). No usable private tier raises
     `TaskImageStoreError`. A disabled Git role alone need not rule out a configured
     large store. Never fall back to public, local-only, or queued uploads.
   - **Bytes.** Stage, verify, magic-classify, and probe exactly as the host import
     does. Explicitly reject unreadable objects, failed image probes or invalid
     descriptors with `TaskImageValidationError` before real CAS ingestion. The generic
     audience table does not check the host's `image_probed`, `descriptor_valid` or
     `unreadable` facts.
   - **Audience.** Pass the verified size, class and scan to
     `audience.gather_audience_facts` with `source_path=None`, `requested="auto"`,
     `actor="agent"` and `public_max_bytes=dest_info.public_max_bytes`. Require
     `decide_audience(facts)` to return outcome `private`. Raise `TaskImagePolicyError`
     for any other outcome. The helper reads bead visibility from the current checkout,
     so keep store selection bound to the explicit destination. Follow
     `_authoring_audience.stream_attachment_wire` for
     `write_audience_metadata(..., explicit=False)` with the actual rule and reason.
     Metadata is local and keyed by digest. On reimport, preserve any existing publish
     refusal (`sensitive_path` or known-value `scan_hit`, as checked by
     `cli_attachment_publish._metadata_refuses_publish`) so a pathless import cannot
     erase that restriction. Keep reasons out of wires and bead records.
   - **Wire and placement.** Ingest into the real local CAS. Call `finish_wire` with
     `visibility="private"`. Run `placement_tiers(..., audience="private")` and
     `split_wires_by_tier`, keeping the existing private tier assertions. Return a
     `PreparedTaskImageImport` with `visibility="private"`.
   - **Shared code.** Factor the shared staging, probe, and placement code into one
     private helper that both entrypoints call, rather than duplicating it. A new
     private sibling module is fine if `toobig` would flag `task_import.py`. Leave
     `prepare_task_image_import` behavior byte-for-byte unchanged: it still refuses
     agent callers.
   - `upload_prepared_task_image` and `confirm_prepared_task_image` must accept the
     result unchanged.
2. Tests, extending `tests/test_bead/test_task_image_import.py` and reusing its store
   fixtures (see `test_private_import_never_routes_to_public_store`):
   - With `SASE_AGENT_NAME` set, a private import succeeds. It routes only to the
     private tier, then uploads and confirms. Inspect the private remote for the digest
     and assert the public remote remains empty.
   - A `public`, `unknown`, or `None` destination refuses with `TaskImagePolicyError`,
     and nothing is staged into the shared store.
   - With no other private tier, a missing or disabled private store raises
     `TaskImageStoreError`. Also reject a private clone pointing at a public remote. A
     local-only write must fail remote confirmation, as in
     `test_upload_requires_remote_confirmation_and_rejects_local_only`.
   - Corrupt and non-image streams raise `TaskImageValidationError`.
   - Force a non-private audience outcome and expect refusal before real CAS ingestion
     or upload, even with host provenance and owner authorization.
   - Check the stored `rule`, `reason` and `explicit: false`. With public bead
     visibility and a clean small PNG, require `fail_private` and `no public evidence`
     so the helper's `audience decision unavailable` fallback cannot pass the test.
     `widenable` belongs to the core decision only. Check that a previously blocked
     digest remains blocked.
   - Error messages carry no source paths, filenames, or bytes.
   - Regression guard: under the same agent marker, `prepare_task_image_import` still
     refuses with rule `agent_caller`.
3. Docs: in `docs/reference/work-units/bead-attachments.md`, next to "Trusted-host
   task-image imports", add a short "Agent task-image imports" paragraph. It should say
   that agents use the private-only entrypoint, the audience comes from the generic
   table, the result is always private, and later human publishing remains subject to
   the existing `sase bead attachment publish` checks.

## Phase `claim-private-mirror` (sase-bob repo)

Open the sase-bob repo with `/sase_repo` (`sase repo open sase-bob -r "<why>"`) and work
only in the printed path. sase-bob CI builds sase from `master`, so this phase depends
on `agent-private-import` having landed there. Verify against a sase build containing
the new API. If the default PyPI install predates it, use the `Justfile` source setup
with `SASE_PYTHON_PATH` and `SASE_RUST_CORE_PATH` from `/sase_repo`, as CI does. Run
`sase tool run check` (lint and tests) before finishing.

1. `src/bob_sase/sase_api.py`: add a lazy `prepare_agent_task_image_import` wrapper next
   to `prepare_task_image_import`. Add `agent_task_image_import_available() -> bool`,
   which checks for a callable on `sase.bead.attachments.task_import` and handles a
   missing module or symbol. Keep sase imports lazy and confined to `sase_api.py` for
   the uploader. Extend the helper contract in `tests/test_sase_api.py`.
2. `src/bob_sase/store.py`:
   - Add `AgentUploader`, shaped like `HostUploader`. `prepare` calls the agent
     entrypoint and requires the requested audience, prepared visibility and wire
     visibility all to be `private`. Cache the prepared import by digest for `upload`
     and `verify`, reusing `upload_prepared_task_image` and
     `confirm_prepared_task_image`. Map errors to safe reasons through
     `_map_host_prepare_error` / `_map_host_upload_error`, or renamed shared mappers.
   - Add `agent_uploader_for(project)`. It builds a provenance with `caller="agent"`,
     `destination="private"`, `owner_authorized=False`, and `writer=machine_name()`.
   - Split `PreparedMirror.visibility` into the image audience (what every wire carries)
     and the bead-store visibility captured at preparation. Update
     `manifest_from_projection`, `_check_wire`, and every comparison site. Today those
     are `claim.py` (`actual_vis != prepared.visibility` in
     `_draft_or_recover_claim_bead`), `reactions.py` (~line 654), and `draft.py` (~lines
     911 and 930). Compare fresh `beads_store_fresh` results to the captured bead-store
     visibility. Keep wire and recovered-manifest comparisons on image audience. The
     `HostUploader.prepare` comparison in `store.py` is on sase's
     `PreparedTaskImageImport.visibility` and stays intact. Dispatch keeps
     `audience == store visibility`.
3. `src/bob_sase/draft.py` `prepare_task_mirror`: add a keyword
   `caller: Literal["host", "agent"] = "host"`.
   - Host keeps today's path exactly.
   - Agent still resolves the project and explicitly rejects unknown bead-store
     visibility with `store_unknown`, even with an injected uploader. This check
     previously lived in `host_uploader_for`. Use
     `image_uploader or agent_uploader_for(project)` with image audience `private`.
   - Text-only mirrors skip the image API and capability check.
4. `src/bob_sase/claim.py` `_prepare_claim_mirror`: pass `caller="agent"`. All three
   call sites go through it: the ledger-less probe, the locked attach, and the drive
   pipeline.
   - For image tasks without an injected uploader, check the sase capability before
     constructing provenance or reserving a new request. Return `refused` /
     `image_capability` with a safe message and a hint to update sase. Handle this
     explicitly in `_prepare_claim_mirror`. Its generic `StoreError` filter rewrites
     unlisted reasons to `image_refused`, and the existing `BobImageUnavailableError`
     branch tells the user to update **bob-cli**. Preserve that separate Bob hint.
   - Preserve `_resolve_route_and_privacy` and its `private_source` and `public_ok`
     checks. A private mode-wide result requires every store to be private. If
     preparation now finds a public bead store, refuse `destination_changed` before
     reserving or adopting. The inverse is valid because another output can make the
     mode public. Keep mode visibility on the ledger, Bob note and claim result.
   - In `_draft_or_recover_claim_bead`, run the fresh store recheck for image tasks
     before either uploading or adopting a matching draft. The current early return on a
     preflight match skips it. Require the existing manifest and remote-byte checks on
     recovery. Never drop images or attach text-only on failure.

   > [!decision] claim_image_publish = private Leave delivery instructions unchanged.
   > Document the human publish command.

   > [!decision] claim_image_publish = gate Only for the owning worker with private task
   > images on a public **bead store** in `public_ok`, add a reminder to
   > `_delivery_instructions` on both attach and `_replay_launched`. Use the stored task
   > attachments on replay without reuploading. Offer
   > `sase bead attachment publish <id> <generated-name> --yes` only as a human approval
   > option via `/sase_gate` (the gate has no TTY). Claim never runs it. Test that a
   > public mode with private beads gets no reminder.

5. Tests:
   - `tests/test_store.py`:
     - `AgentUploader` is private-only, with `sase_api` monkeypatched.
     - Each sase error class maps to a safe reason.
     - Messages never leak paths.
     - `PreparedMirror` keeps audience and store visibility separately.
   - `tests/test_claim.py`:
     - An image task routed to a public bead store in `public_ok` attaches with public
       claim visibility and private wires. Exercise crash-after-create recovery and
       `already_attached` replay without a second upload or bead. Cover the macro source
       as well as CLI and skill callers.
     - A private mode followed by a fresh public store refuses. Unknown or changed
       bead-store visibility on recheck prevents upload or adoption. A public mode with
       private beads still succeeds in `public_ok`.
     - Without an injected uploader, claim builds `AgentUploader` and never calls
       `host_uploader_for`. Monkeypatch `host_uploader_for` to fail the test if called.
     - Missing sase support yields `image_capability` with the sase hint and no
       reservation, bead or binding for an anchored task. Keep the older Bob test and
       verify text-only claims still work.
     - With two distinct images, fail confirmation of the second. Assert no bead, vault
       claim or agent binding, then retry the reservation and verify both images are
       attached once.
   - Real-sase regression for the 1oz failure in the ordinary `just test` suite. Reuse
     `tests/test_store.py::_private_image_destination` with its real private Git remote
     and a valid PNG. Set `SASE_AGENT_NAME` in `os.environ` with monkeypatch **after**
     fixture setup, which clears agent markers. A claim harness's env mapping alone
     cannot trigger `_effective_caller`. Use the fixture project key in the directory.
     Drive `prepare_task_mirror(caller="agent")` without an injected uploader, then
     `upload_all` and verify the private digest remotely. The host path under that same
     marker must still refuse with `image_refused`. Keep this test independent of
     `BOB_E2E_BIN`. If the real-sase e2e claim world can host a private store cheaply,
     also add an image task to `tests/e2e/real_sase_claim.py` and assert `attached` with
     one private attachment.
6. Docs:
   - `docs/commands.md`, claim step 3: claim runs as the agent, so it mirrors task
     images as 🔒 private attachments, confirmed in the private store before attaching,
     even on a public store in `public_ok`. Mention the policy checks for later human
     publication. A sase without the agent entrypoint refuses `image_capability`.
   - `docs/dispatch.md`, the image-visibility paragraph: add one sentence contrasting
     tick and redo (store-selected visibility) with claim (always private), including
     the writer's enforcement-enabled `#bob(...)` claims.
7. Skill `src/bob_sase/skills/bob_claim.md`: the "Claim" step passes `"<locator>"`, but
   the eligibility list includes the prose form `"the ^id task in the <path> file"`,
   which the CLI rejects as `invalid_locator` (1oz's first attempt). Add one instruction
   to turn prose or a bare `^id` into a note-qualified locator when the note is known.
   Never pass a bare ID or guess an ambiguous note. For example,
   `the ^x task in the ~/bob/sase.md file` → `sase:x`, and a nested note becomes
   `[[<vault-relative path without .md>#^x]]`. Keep the `--source skill` flag. Do not
   deploy generated skill copies from an unlanded tree; they refresh on the next skill
   generation from the landed revision.

## Verification

- In sase, `sase tool run check` passes. The tests prove private agent imports succeed
  and host imports under an agent marker still refuse.
- In sase-bob, lint and tests pass, including the real-sase regression.
- After both changes are available on athena, smoke-test preparation only. Read
  `sase:updates-stopwatch` via `BobClient.request_for_task`, resolve its destination and
  call `prepare_task_mirror(caller="agent", …)` under an agent marker. If the original
  screenshot is still present, expect a private `image-1.png` wire and
  `@attachment:image-1.png` in the initial note. Allow local CAS and metadata writes. Do
  not upload, claim a live task or create a bead for this check.

## Out of scope

- Changing host dispatch image visibility or the sase-core trusted-host table.
- A `--dry-run` image preflight. The existing dry run skips image preparation.
- The bead-store publish warning seen while claiming this task. Publishing the claim
  transition failed against another workspace's dirty `beads` checkout, which left the
  bead `OPEN`. That is a bead-store ownership issue, tracked as task bead `bob-cli-118`.
