---
tier: epic
title: Bob beads become intent-complete, fail-closed mirrors of their Obsidian task
goal: "A bead drafted from a Bob task by dispatch, redo, or claim carries all of the
  task's authored content: structure, requirements, notes, drawers, checklists, code,
  links, relations, metadata, and every embedded attachment, video included. Each item
  is rendered by meaning or shown as a labelled placeholder. Anything the bridge cannot
  mirror safely holds the request with a typed reason instead of shipping a silent `·`.

  "
decisions:
  mirror_audience:
    ask:
      Should agent claims publish mirror attachments publicly on public_ok public
      stores, with no gate?
    choices:
      public_ok:
        Mirror attachments follow bead-store visibility for dispatch, redo, and claim
      host_only:
        Only host dispatch and redo publish; claims stay private with 117.1's publish
        gate
    default: public_ok
    why: Bryan's 10:19 task note asks for automatic public attachments with no gate
    answer: public_ok
  link_policy:
    ask:
      Should public bead mirrors keep link text, vetted https URLs, bead rewrites, and
      the task locator?
    choices:
      surgical:
        Keep display text, vetted https URLs, bead:<id> rewrites, locator; withhold the
        rest
      strip:
        Keep today's blanket stripping; relations and locator stay off beads (counts
        only)
    default: surgical
    why:
      Stripping deletes sentence meaning, and the local macro prompt already shows more
    answer: surgical
  over_cap_media:
    ask:
      Should a file over the public size cap hold the request instead of attaching
      privately?
    choices:
      hold: Request waits with a typed reason; nothing attaches until the file is fixed
      private: That one file attaches privately with a note; the rest stays public
    default: hold
    why: No current vault file is over cap, and a hold is honest about the miss
    answer: hold
  retired_reqs:
    ask: How should dropped, carried, met, and moot requirements appear in the mirror?
    choices:
      stubs: One marked historical line each under a Retired requirements heading
      count: One count line only, such as "2 retired requirements omitted"
    default: stubs
    why: Retired scope stays visible without looking like active scope
    answer: stubs
  media_scope:
    ask:
      Should audio and PDF embeds mirror in this epic alongside images, video, and
      clips?
    choices:
      all: Images, video, audio, PDF, and clips all mirror when this epic lands
      video_clips_first: Audio and PDF hold attachment_unsupported until a follow-up
    default: all
    why: The importer supports them once video lands, and the renderer is kind-generic
    answer: all
phases:
  - id: core-media-policy
    title:
      "sase-core: ISOBMFF/MP3 classification and the task-attachment import decision"
    depends_on: []
    size: medium
    description:
      "core-media-policy: in sase-core, route HEIC/HEIF/AVIF/M4A brands correctly in
      classify_magic, add MP3 magic, and add a Rust
      task_attachment_import_audience_decision (plus Python binding) that admits
      verified image, video, audio, PDF, and scan-Clean text for task mirrors. The
      trusted-host image table stays byte-identical."
  - id: bob-requests-rows
    title:
      "bob-cli: ordered rows, inline parts, attachments, and metadata in agents requests"
    depends_on: []
    size: medium
    description:
      "bob-requests-rows: add additive schema-2 fields to `bob agents requests`
      (snapshot.title_parts, rows, attachments, metadata) built from the existing
      anatomy classifier. Managed rows and the SASE fence stay excluded, and legacy
      title/reqs/notes/images stay byte-identical. Docs land in the same commit; no `!`
      and no version or CHANGELOG edits."
  - id: sase-attachment-import
    title: "sase: generalized task-attachment import entrypoints"
    depends_on:
      - core-media-policy
    size: medium
    description:
      "sase-attachment-import: add host and agent prepare_task_attachment_import
      entrypoints with per-class content verification (no new runtime dependency),
      core-decided audience, and synchronous remote confirmation. Move the sase-core CI
      pin. Existing image entrypoints stay strict and unchanged."
  - id: bob-requests-export
    title: "bob-cli: managed relations and guarded --attachment-index export"
    depends_on:
      - bob-requests-rows
    size: medium
    description:
      "bob-requests-export: add snapshot.relations (managed link lines with resolved
      target facts) and `--attachment-index/-a N`, which carries the same writer-pin,
      digest, path-safety, TOCTOU, and 16 MiB guards as `--image-index`. Update
      completion, generated CLI docs, and the JSON reference."
  - id: bob-sase-renderer
    title: "sase-bob: one canonical fail-closed renderer for every task projection"
    depends_on:
      - bob-requests-rows
    size: medium
    description:
      "bob-sase-renderer: parse the new bob fields and add one
      render_task_mirror(request, policy). Dispatch, redo, claim, and the #bob macro
      prompt all use it. Rows render in source order with req-owned notes, drawers,
      checklists, code, metadata, and attachment labels, with caps removed. Typed holds
      replace every silent drop, and a parity-oracle test proves nothing reported is
      lost. Link handling stays as today until bob-sase-links."
  - id: bob-sase-media
    title:
      "sase-bob: attachment lane through the generalized import, audience = bead store"
    depends_on:
      - bob-sase-renderer
      - sase-attachment-import
      - bob-requests-export
    size: medium
    description:
      "bob-sase-media: export every attachment through `--attachment-index` and import
      it through the new sase entrypoints. Host and agent uploaders take their audience
      from bead-store visibility under the mirror_audience decision. Retire the claim
      publish-gate reminder for mirror attachments, drop the Python MIME guessing and
      its image/png default, and scope draft_manifest_matches to the mirror's initial
      note."
  - id: bob-sase-links
    title:
      "sase-bob: link policy, Related section, locator header, and harvest leak trip"
    depends_on:
      - bob-sase-media
      - bob-requests-export
    size: medium
    description:
      "bob-sase-links: implement the link_policy decision across inline link parts and
      snapshot.relations. That covers display text, vetted https URLs, bead:<id>
      rewrites, labelled withheld placeholders, a Related section, and the locator plus
      residence header. Narrow harvest's privacy-leak trip to raw vault syntax and
      forbidden schemes."
  - id: mirror-tooling-proofs
    title:
      "sase-bob: sase bob mirror preview, persisted mirror digest, E2E proofs, and docs"
    depends_on:
      - bob-sase-links
    size: medium
    description:
      "mirror-tooling-proofs: add the read-only `sase bob mirror <locator>` preview with
      a parity report, and persist a per-request mirror digest for future sync. Prove
      the sase-21q reproduction and every policy edge end to end with a debug bob and
      real stores, rewrite the worker-facing docs, and record PROPOSED FOLLOW-UP notes
      for live sync and open-bead refresh."
proposed_by: bbugyi200.athena.research.7d.plan
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-20 11:01:33
status: wip
---

- **PROMPT:**
  [prompts/202612/bob_bead_task_mirror.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/bob_bead_task_mirror.md)

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                                                 | Why                                                                                                        |
| ------------ | ------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------- |
| derives-from | [research:202612/bob_bead_task_mirror/bob_bead_task_mirror__final.md][1] | Consolidated four-researcher report whose recommended solution and adjustments A1-A11 this epic implements |

[1]:
  https://github.com/bobs-org/bob-cli--research/blob/HEAD/202612/bob_bead_task_mirror/bob_bead_task_mirror__final.md

<!-- sase:links:end -->

# Plan: Bob beads become intent-complete, fail-closed mirrors of their Obsidian task

This epic implements the BUILD recommendation of the consolidated research report
`research:202612/bob_bead_task_mirror/bob_bead_task_mirror__final.md`, which answers the
Bob task `sase_bob.md#^fix-sase-bob` ("Fix sase-bob integration so bob beads are full
mirrors of the Obsidian task!"). The report's adjustments A1–A11 are the baseline here,
and they are not reopened. Its six open questions became five Plan Decisions plus one
planner call (live sync, below).

## Why

Bead `sase-21q` was drafted from `sase#^fix-main-deck-2`, whose only substantive child
was `![[vid/20261220_080231.mp4|400]]`, the screen recording that _was_ the bug report.
The bead said only `Fix main deck flicker!` / `Notes:` / `- ·`. Four layers each dropped
the video:

1. bob-cli `src/native/agents/requests.rs` gates embed discovery on `IMAGE_EXTENSIONS`
   (verified: `.mp4` is absent), so `snapshot.images` is empty and the raw embed rides
   in `snapshot.notes[0].text`.
2. sase-bob `src/bob_sase/draft.py`: `_STRIPPED`/`clean_line` erase the embed,
   `_clean_note_text` replaces the empty note with `NEUTRAL_NOTE = "·"`, and the bead
   ships anyway. **This fail-open is the core defect.**
3. sase `src/sase/bead/attachments/task_import.py` needs a successful Pillow
   `probe_image`.
4. sase-core `note_attachment/task_import.rs` refuses `class != Image`
   (`NonImageMedia`).

The same projection also loses req-owned notes, retired requirements, nesting, inline
link text, managed relations, metadata, the locator, drawer titles, checklists, code
fences, and continuations. It truncates requirements at 12 × 240 characters and titles
at 160 (report gap inventory G1–G14). The generic attachment substrate already handles
non-images (public object extensions, optional dimensions, bead page rendering,
`sase bead attachment publish`), so all of this work stays in the task-mirror lane.

## Requirement baseline (adopted from the report, not reopened)

- **A1** "Full mirror" means all authored content, rendered by meaning in source order.
  Anything withheld gets a labelled placeholder or a typed hold, and nothing is dropped
  silently. It is not a byte copy and not two-way.
- **A2** Live sync after creation is out of scope. The projection is built diff-ready
  (stable ordered render plus a content digest).
- **A3** Managed and generated content stays out: Work/Rotten/Schedule/Cancel/Reopen
  logs, wires, `⚠️ AGENT:` refusal rows, `fresh::`/`keeps::`, decay state, and mail. The
  SASE fence crosses only as the existing opaque `sase_block` fields
  (`decisions:task-owned-sase-blocks`, `decisions:task-block-anatomy`,
  `decisions:task-log-entries-are-stamped-at-write`).
- **A4** (Bryan's 10:19 note) Mirror attachments are created automatically. Their
  audience follows bead-store visibility for dispatch, redo, and claim alike, with no
  gate. Hard refusals survive: `private_sources` targets, mail, secret-scan hits on
  text, caps, and unverifiable content. This supersedes bob-cli-117.1's reviewer
  decision `claim_image_publish = gate` **for bob task mirror attachments only**.
  > [!decision] mirror_audience = host_only Claims keep 117.1's private-plus-gate
  > behavior: the agent entrypoint stays private-only and the claim gate reminder stays.
  > Dispatch and redo still get public mirror attachments on public stores.
- **A5** A surgical link policy replaces blanket stripping, under `link_policy`.
- **A6** Media scope covers video (`mp4, mov, webm, mkv, m4v`), audio, PDF, and Bob
  clips (text, which needs a Clean secret scan before going public). Note transclusions
  and remote URLs never export automatically, and there is no generic attach-any-file
  importer.
- **A7** Fail closed, with zero silent drops, enforced by a parity-oracle test.
- **A8** The bead description gets a locator and residence header (under `link_policy`;
  see the corrections below).
- **A9** Lane changes in the vault never close or edit beads.
- **A10** No backfill of closed beads (`sase-21q` stays as evidence). An open-bead
  refresh command becomes a follow-up.
- **A11** The latent image-lane bugs get fixed along the way: ISOBMFF magic, SVG,
  title/req/checklist labels, the `image/png` default, and manifest-check scoping.

**Live sync (report open question 5), decided by the planner:** the final phase persists
a per-request mirror digest and records `PROPOSED FOLLOW-UP:` notes for a one-way
content-sync task and an open-bead refresh command. The landing agent files them. It is
not a reviewer decision because filing a follow-up is cheap and reversible.

## Where the code differs from the report (follow the code)

1. **bob-cli-117.1 has not fully landed.** Both of its phases are CLOSED, but the epic
   is still IN_PROGRESS. Its landing agent found remaining repair work in sase-bob's
   claim path, recorded in landing-audit note #1 on `bob-cli-117.1`:
   - an image audience is reported private while the bead store is public;
   - a crash-recovered reservation is adopted under the wrong mode;
   - the gate reminder offers later-added attachments and goes to research `.final` and
     `.linker`. Parent task `bob-cli-117` stays open for a repair tale. Every sase-bob
     phase must first `sase bead read bob-cli-117.1` and rebase on whatever has landed
     on sase-bob `master`. Where its own rewrite covers code the repair has not fixed
     yet, it must meet those audit findings itself and say so in a bead note (details in
     `bob-sase-media`). Do not touch bob-cli-118 (the unpublished in_progress
     transition).
2. sase-core `classify_magic` already maps the `qt  ` brand to `video/quicktime`. Only
   the HEIC/HEIF/AVIF/M4A brand routing and MP3 magic are missing.
3. bob-cli already exports structured `snapshot.reqs[]` (n, path, depth, all states,
   `created_at`) plus `locator`, `residence`, and `parent_chain`. G4 and G8 are losses
   in sase-bob's projection (`WorkerSnapshot.of` keeps only `pending` reqs, capped), not
   bob-cli export gaps.
4. Bob clips are **plain** wikilinks (`[[file/clip-<stamp>…]]`, written by
   `src/native/capture_clip/files.rs`), and other clipped files look like
   `[[file/document.pdf]]`. Attachment discovery must cover links that resolve into the
   capture-clip folder, not only `!` embeds.
5. The bead `external_ref` is `bob:req:<digest12>`, which deliberately hides the
   locator, so A8 is a privacy relaxation. It is tied to `link_policy` and lands in
   `bob-sase-links`, not the renderer.
6. sase consumes sase-core through `sase-core-revision.txt` (CI pin) and the PyPI
   `sase-core-rs` minor window. The "pin ratchet" means moving that file. release-plz
   owns sase-core versions.
7. The report's `sase bob mirror <locator> --dry-run` ships as a read-only
   `sase bob mirror <locator>` with no mandatory flag. A later refresh follow-up may add
   a writing flag.

## Shared contract: additive `bob agents requests` schema-2 fields

`bob-requests-rows` and `bob-requests-export` produce these fields, and every sase-bob
phase consumes them. All are additive inside `schema_version: 2`. Existing fields
(`title`, `reqs`, `notes`, `images`, `--image-index`) stay byte-identical so the
deployed sase-bob keeps working. Per `decisions:bob-cli-releases-ride-a-daily-train`
there is no `!`, no `Cargo.toml` version edit, and no `CHANGELOG.md` edit.

- **Parts** (`parts: [Part]`) are an inline token list in source order. They replace
  regex stripping downstream.
  - `{"t":"text","text":…}`
  - `{"t":"link","display":…,"target":Target}` for wikilinks and Markdown links to local
    notes. `display` is the alias, else the link text, else the target stem.
  - `{"t":"url","display":…,"url":…}` for bare URLs, `<…>` autolinks, and
    `[label](scheme:…)`, with `mailto:` included.
  - `{"t":"embed","attachment":N}` for `![[…]]`, `![alt](…)`, and plain links into the
    capture-clip folder. `N` indexes `attachments[]`.

  Tags, paren and inline fields, block IDs, agent links, and the birth-minute field
  never appear in parts. Per `decisions:requirements-carry-their-birth-minute`, the
  minute appears only as the row's `created_at`.

- **Target** is
  `{kind: "task"|"note"|"missing"|"ambiguous", path?, stem?, fragment_kind?: "heading"|"block", locator?, title?, lane?, chain_stems: [..], agent_stems: [..], mail: bool}`.
  - `locator`, `title`, `lane`, and `agent_stems` are present for task targets (a
    `#^block` that resolves to a task line). `agent_stems` lists the agent links on the
    target line, which lets sase-bob find bound beads.
  - `chain_stems` is the target note's parent chain, used for `private_sources` checks.
  - Vault paths are for local use only. sase-bob never renders them into a bead.
- **`snapshot.title_parts`** holds the task line's parts.
- **`snapshot.rows[]`** lists every authored row the task owns, in document order:
  `{id: "r<N>", parent: "r<M>"|null, role, depth, parts, …}`. Role-specific fields:
  - `req`: `req_n` (equals `reqs[].n`), `path`, `state`
    (`pending|met|moot|dropped|carried|excluded`), `created_at?`
  - `note`: `stamp?`, `signer?`
  - `drawer`: `name` (verbatim, per `decisions:drawers-keep-their-names`)
  - `checklist`: `checked`
  - `code`: `info` plus verbatim `text`, with no parts
  - `continuation`: parts, for a non-list continuation line attached to its owner row
  - `subtask`: a stub with `title`, `locator`, and `lane`; its children are not expanded

  `parent` captures ownership: a note under a req has that req as its parent, which
  fixes G3. **Excluded**, along with everything nested under them: the SASE fence,
  managed link lines (reported in `relations`), wires, log headers and entries, and
  agent refusal rows.

- **`snapshot.attachments[]`** has one entry per distinct target, ordered by first
  occurrence (title first, then rows; wiki and Markdown embeds interleaved by position,
  which fixes the G11 ordinal swap):
  `{n, kind: "image"|"video"|"audio"|"pdf"|"text"|"transclusion"|"remote"|"file", ext, status: "resolved"|"missing"|"ambiguous"|"unsupported"|"too_large"|"remote", path?, size_bytes?, owners: ["title"|"r<N>", …]}`.
  - Kinds follow the extension: `image` uses the existing `IMAGE_EXTENSIONS`; `video` is
    `mp4 mov webm mkv m4v`; `audio` is `mp3 m4a wav ogg flac aac`; `pdf` is `pdf`.
  - `text` is `.md`/`.txt` inside the capture-clip folder. A `.md` target outside it is
    a `transclusion` with status `unsupported`.
  - `remote` covers `://` embeds.
  - `file` covers any other extension, with status `unsupported`.
  - `too_large` means more than `MAX_REQUEST_IMAGE_BYTES` (16 MiB, unchanged; rename the
    constant to a kind-neutral name).
- **`snapshot.metadata`** is
  `{type?, priority?, created?, scheduled?, start?, due?, tags: [..]}`, read with the
  existing field parsers. `tags` holds the authored tags minus the global task filter,
  agent-family and mode tags (already in `mode`), and Bob-operational tags such as
  `#prj_is_blocked` and `#awaiting_reply`.
- **`snapshot.relations[]`** (`bob-requests-export`) is
  `{kind: "depends-on"|"blocks"|"links"|"linked-from", origin, targets: [Target + {display}]}`,
  one entry per managed link line on the task
  (`decisions:task-deps-are-depends-on-links`). `moved` and `subprojects` lines are
  excluded as generated.
- **`--attachment-index/-a N`** (`bob-requests-export`) reads `attachments[N-1]` when
  its status is `resolved` and its kind is image, video, audio, pdf, or text. It returns
  the same shape as the image read (`index, note, positions, size, sha256, base64`) plus
  `kind` and `ext`, and it runs on the configured dispatch writer only. It needs
  `--task`, `--expect`, and `-f json`, and it conflicts with `--image-index`.

## Phase `core-media-policy` (sase-core)

Open `gh:sase-org/sase-core` with `/sase_repo` and work only in the printed path. Read
its `AGENTS.md`: release-plz owns versions, commits use Conventional Commits, and this
change is additive, so no `!`. Under sase's `decisions:rust-core-required`, policy lives
here.

1. `crates/sase_core/src/note_attachment/extensions.rs` `classify_magic`: inspect the
   ISOBMFF `ftyp` major brand, plus compatible brands when they fit in `head`.
   - `heic heix hevc hevx` → `image/heic` (Image)
   - `mif1 msf1 heif heim heis` → `image/heif` (Image)
   - `avif avis` → `image/avif` (Image)
   - `M4A ` and `M4B ` → `audio/mp4` (Audio)
   - keep `qt  ` → quicktime; every other brand → `video/mp4`
   - add `audio/mpeg` for an `ID3` prefix or an MPEG frame sync. Order it after JPEG so
     `FF D8 FF` still wins.

   Add a canonical public-object extension for every MIME that lacks one. Add vectors to
   `tests/mod.rs`.

2. Add `task_attachment_import_audience_decision(facts) -> decision` in a new sibling
   module (`task_attachment_import.rs`) with its own `*Wire` types.
   - **Facts:** `caller` (host|agent), `purpose` (`task_mirror` | unknown default),
     `destination` (public|private|unknown), `owner_authorized`, `writer`, `path?`,
     `home`, `sase_home`, `extra_sensitive_patterns`, `size_bytes`, `public_max_bytes`,
     `class`, `content_verified`, `descriptor_valid`, `unreadable`, `scan?`.
   - **First-match rules:**
     1. Unknown purpose → refuse.
     2. Unknown destination → refuse.
     3. Blank writer → refuse.
     4. Host caller without `owner_authorized` → refuse. A public destination without
        `owner_authorized` → refuse.
     5. A sensitive path, a scan hit, an unreadable object, or an invalid descriptor →
        refuse.
     6. A class outside image, video, audio, pdf, and text → refuse `unsupported_media`.
     7. `!content_verified` → refuse `unverified_content`.
     8. Text, or `image/svg+xml`, with a scan outcome other than `Clean` → refuse.
        `Skipped` never passes for text.
     9. Public and over `public_max_bytes` → refuse `over_cap`.
     10. Private destination → private.
     11. Otherwise → public (`approved_public_mirror_import`).

     An agent caller is admitted only with `purpose == task_mirror`. Reasons stay
     generic and never carry a path, pattern, or value. Rule names use the
     `task_attachment_import_*` prefix.

     > [!decision] over_cap_media = private Rule 9 instead returns `private` with rule
     > `over_cap_private` when the destination is public.

   > [!decision] mirror_audience = host_only An agent caller with a public destination
   > refuses with rule `agent_caller`, so agents get private outcomes only.

3. Bind it in `crates/sase_core_py` next to the image decision, following `AGENTS.md`'s
   module-path import rule. Leave `task_image_import_audience_decision` and its tests
   byte-identical.
4. Tests cover every rule in order: agent plus task_mirror plus authorized public →
   public, agent with private → private, the class matrix, text with Skipped or Hit,
   SVG, and the over-cap branch. Run the repo's check recipe.

## Phase `bob-requests-rows` (bob-cli, this repo)

Read `cli_rules.md` and `docs.md` with `/sase_memory_read` first.

1. Build `title_parts`, `rows`, `attachments`, and `metadata` (shared contract above)
   from the anatomy rows `requests.rs` already computes (`owned`, `AnatomyRole`,
   `task_reqs`). Attach fenced and continuation lines, which `anatomy_for_note` skips,
   to their nearest owning row as `code`/`continuation` rows. Put the new projection in
   sibling modules (for example `requests_rows.rs` and `requests_parts.rs`) rather than
   growing the 2,355-line `requests.rs`.
2. One link resolver produces `Target` from `NoteIndex` plus the task-id facts. The next
   phase reuses it for relations. Reuse `line_links`, `mask_code_spans`, and
   `percent_decode`, and skip links inside code spans. Take the capture-clip folder from
   the constant used by `capture_clip/files.rs`, promoting it to a shared constant if it
   is inline.
3. Keep `images[]` and its order exactly as today. Build `attachments[]` alongside it.
4. The `agent_requests` facts cache fingerprint (`FACTS_INPUT`/`FACTS_SCHEMA`) only
   needs a bump if cached facts change shape. Verify that, and bump only if needed.
5. Tests in `requests_tests.rs`, with fixtures covering every `AnatomyRole`:
   - the `sase-21q` shape (an embed-only mp4 note), which gives one `video` attachment
     with `resolved` status and an embed part;
   - a req-owned note, a drawer, a checklist, a code fence, a continuation, and a
     subtask stub;
   - managed links, logs, wires, the SASE fence, and refusal rows all absent from
     `rows`;
   - `[[sase_podcasts]]` inline, which gives a link part with display text;
   - a clip link, a transclusion, a remote embed, a missing target, an ambiguous
     basename, and an over-cap file;
   - title, req, and checklist embeds with correct `owners`;
   - legacy fields byte-identical to a golden copy.
6. Docs: update the `bob agents requests` section of `docs/reference/json-outputs.md`
   and `docs/agents.md` (the snapshot description), then run `just docs-check` and the
   repo's lint and test gate.

## Phase `sase-attachment-import` (sase)

Open `sase` with `/sase_repo`. Read its `AGENTS.md` and, through `/sase_memory_read`
there, `docs_writing.md` and `lint_and_test.md`. Build against the source core per
`docs/rust_backend.md`, and move `sase-core-revision.txt` past the `core-media-policy`
commit.

1. In `src/sase/bead/attachments/` (a new sibling module if `toobig` would flag
   `task_import.py`), add `prepare_task_attachment_import(...)` (host) and
   `prepare_agent_task_attachment_import(...)` (agent). Both take
   `(destination_context, provenance, stream, *, expected_kind)`, and provenance gains
   `purpose="task_mirror"`.
   - The host variant keeps `_effective_caller`.
   - The agent variant always sends `caller="agent"`.
   - Both factor out the existing staging, CAS ingestion, placement, and audience
     metadata helpers from 117.1, including preserving earlier publish refusals on
     reimport.
2. **Per-class verification** (no new runtime dependency):
   - **Raster images:** the existing Pillow probe. Formats Pillow cannot decode
     (HEIC/HEIF, and AVIF without a plugin) verify by ISOBMFF box structure and carry no
     dimensions.
   - **SVG:** strict UTF-8, an `<svg` root, and a Clean secret scan.
   - **Video:** a well-formed ISOBMFF top-level box chain (`ftyp` and then sane boxes),
     or an EBML header whose DocType is `webm`/`matroska`.
   - **Audio:** ID3/MPEG frame sync, M4A, RIFF WAVE, `OggS`, or `fLaC`.
   - **PDF:** a `%PDF-` header and an `%%EOF` trailer.
   - **Text:** strict UTF-8, no NUL bytes, and a scan outcome of `Clean`.
   - The core class must match `expected_kind`. An mp4 submitted as an image refuses.

   Feed the result to the new core decision.

3. Generalize `upload_prepared_task_image`/`confirm_prepared_task_image`, or add
   attachment siblings, so a prepared attachment uploads to the selected tier and is
   confirmed remotely before returning. There are no local-only or queued fallbacks.
4. Leave `prepare_task_image_import` and `prepare_agent_task_image_import` behavior
   unchanged and add regression tests for both.
5. Tests extend `tests/test_bead/test_task_image_import.py`, or a new sibling, reusing
   its store fixtures:
   - a tiny generated mp4, webm, mp3, m4a, pdf, heic-brand header, svg, and clean text;
   - a text file with a synthetic credential, which refuses before staging into the
     shared store;
   - the agent public path (public remote holds the digest), and under
     `mirror_audience = host_only` the agent private-only path;
   - over-cap behavior per `over_cap_media`;
   - corrupt bytes;
   - errors that never carry paths, filenames, or bytes.
6. Docs: add a "Task-mirror attachment imports" paragraph to
   `docs/reference/work-units/bead-attachments.md`. Run `sase tool run check`.

## Phase `bob-requests-export` (bob-cli, this repo)

Read `cli_rules.md` and `docs.md` with `/sase_memory_read` first.

1. Add `snapshot.relations[]` (shared contract) from the managed `Link` anatomy rows,
   using the `link_kind_name` kinds and `LinkOrigin`. Resolve each target with the
   resolver from `bob-requests-rows`.
2. Add `--attachment-index` with short alias `-a`, keeping the options alphabetical.
   - Reuse `--image-index`'s guarded read path unchanged: writer pin, `--expect` digest
     re-check before and after reading, raw-target path safety, canonicalization, TOCTOU
     re-stat, bounded read, and the cap.
   - `--expect` must now require either index flag.
   - Refusal codes mirror the image ones (`attachment_index_invalid`,
     `attachment_not_found`, `attachment_unsupported`, `attachment_too_large`).
   - Update the about and after-help text, examples, and
     `src/native/completion/kinds.rs`.
3. Tests mirror the image-read tests, for one of each exportable kind and each refusal,
   and confirm `--image-index` output is unchanged.
4. Docs: `just docs-gen` for the CLI reference, plus `docs/reference/json-outputs.md`
   and `docs/agents.md`. Run `just docs-check` and the full gate.

## Phase `bob-sase-renderer` (sase-bob)

Open `sase-bob` with `/sase_repo`. First run `sase bead read bob-cli-117.1` and rebase
on sase-bob `master` (see correction 1). Tests use fixture JSON. For real-binary cases,
build `cargo build --locked --bin bob` in a bob-cli checkout opened with `/sase_repo`
that contains `bob-requests-rows`, and set `BOB_E2E_BIN` (`tests/e2e/README.md`). Run
`sase tool run check`.

1. `models.py`: parse the optional `title_parts`, `rows`, `attachments`, and `metadata`
   into frozen dataclasses. Add `AgentRequest.mirror_capable`, which is true only when
   all four are present and every `role`, `t`, `kind`, and `status` value is known.
2. Add a new `src/bob_sase/mirror.py` with
   `render_task_mirror(request, policy) -> MirrorRender(text, attachments, holds, parity)`.
   `MirrorPolicy.bead` never emits paths. `MirrorPolicy.local_prompt` may list vault
   paths for attachments, as `prompt.snapshot_text` does today.
   - **Layout:** first the title from `title_parts`; then a metadata line
     (`Type · Priority · Created · Due · Tags`, omitting empty fields); then
     `Requirements:` (every `pending` req in full, nested by `path`, with a quiet
     `+YYYY-MM-DD HH:MM` for `created_at` and req-owned rows nested under their req);
     then `Notes:` (task-owned rows in source order: drawers as `**<name>**` with their
     contents nested, checklists as `- [ ]`/`- [x]`, code rows re-fenced inside the
     outer quote, and continuations joined to their row).
   - Retired requirements (`met moot dropped carried excluded`) never render as active
     scope.
     > [!decision] retired_reqs = count Render one line,
     > `N retired requirements omitted`, instead of per-row stubs.
   - **Attachments:** each `embed` part becomes its label. Labels are `<kind>-<k>.<ext>`
     and number per kind in `attachments[]` order (`image-1.png`, `video-1.mp4`). An
     embed on the title, a req, or a checklist gets its label too (G11).
   - Transclusions render `[embedded note withheld]` and remote embeds render
     `[remote media withheld]`. These are placeholders, not holds.
   - **Links:** render like today (no display text) through one `LinkRenderer` hook that
     `bob-sase-links` replaces.
   - **Caps:** remove `SNAPSHOT_REQ_LIMIT`/`SNAPSHOT_REQ_CHARS` from the quoted body.
     Keep a 160-character cap only on the bead's compact title field.
3. **Typed holds** (A7), with no silent `·`. Route them through the same hold and Bob
   note plumbing as `image_capability`/`image_refused`.
   - `media_capability`: bob lacks the fields, or `mirror_capable` is false.
   - `attachment_not_found`: missing or ambiguous.
   - `attachment_too_large`.
   - `attachment_unsupported`: kind `file`. Until `bob-sase-media` lands, also any
     resolved non-image attachment. Images keep flowing through today's image lane, by
     mapping attachment paths to legacy `images[]` indexes.
   - A note row whose parts render empty is a parity failure in tests, never `·`.
     > [!decision] media_scope = video_clips_first After `bob-sase-media`, `audio` and
     > `pdf` attachments still hold `attachment_unsupported`.
4. Route `bead_description`, `bead_redo_description`, the claim projection, and
   `prompt.snapshot_text` (the `#bob` macro) through `render_task_mirror`. Remove
   `NEUTRAL_NOTE`, `_clean_note_text`, and `WorkerSnapshot.of`'s cap logic once nothing
   uses them. Keep `clean_line` for `enforcement.inert_reason`. Keep the initial-note
   wording for image manifests parseable so in-flight image reservations still recover.
5. **Parity oracle** test: across a fixture covering every role, part, and attachment
   kind, every `rows[].id` and every `attachments[].n` must appear in `parity` as
   rendered, placeholdered, or held. Add golden renders for the `sase-21q` shape (a
   `video` attachment that holds `attachment_unsupported` until the next phase) and for
   this task's own shape.
6. Docs: update `docs/bob-contracts.md` (the new fields consumed and the capability
   rule).

## Phase `bob-sase-media` (sase-bob)

Same preflight as the renderer: `sase bead read bob-cli-117.1`, rebase, a debug bob that
contains `bob-requests-export`, and a source sase that contains
`sase-attachment-import`, set up with the `Justfile`
`SASE_PYTHON_PATH`/`SASE_RUST_CORE_PATH`.

1. In `sase_api.py`, add lazy wrappers for the two new entrypoints and
   `task_attachment_import_available()`. In `bob_client.py`, add
   `export_attachment(locator, expect, index)` over `--attachment-index` and
   `attachment_export_available()`. If either capability is missing, the request holds
   `media_capability`.
2. `store.py`: `HostUploader` and the landed `AgentUploader` prepare through the new
   entrypoints with `expected_kind` from the attachment.
   - **Audience = bead-store visibility.** A public store maps to `destination="public"`
     with `owner_authorized` from `bob_sase.public_ok`, and a private store maps to
     private. Keep 117.1's split between attachment audience and bead-store visibility,
     along with every comparison site.
   - Delete `_image_mime`/`_isobmff_image_mime`. The MIME comes from the prepared
     import, which core classifies. A stored manifest with no MIME counts as a recovery
     mismatch instead of defaulting to `image/png`.
     > [!decision] mirror_audience = host_only `AgentUploader` stays private-only
     > through the existing agent path, and claims keep 117.1's gate reminder.
3. `draft.py`: generalize `ProjectedImage` into `ProjectedAttachment` and build the
   manifest from `MirrorRender.attachments`. Every exportable kind goes through
   `--attachment-index`, images included. Scope `draft_manifest_matches` to the mirror's
   own initial note so that later attachments never look like a mismatch. Lift the
   renderer's temporary `attachment_unsupported` for supported kinds.
4. `claim.py`/`reactions.py`: claims attach mirror attachments at bead-store visibility
   (A4).
   - Retire the publish-gate reminder for mirror attachments. Keep it for any non-mirror
     attachment, if one exists.
   - Re-check the 117.1 audit findings (an audience reported private on a public store;
     a reservation adopted under the wrong mode). If the repair has not landed, fix them
     here and record that in a bead note.
   - An over-cap file follows `over_cap_media`. Unverifiable content always holds
     (`attachment_unsupported`). Anything over bob's 16 MiB export cap always holds
     `attachment_too_large`.
     > [!decision] over_cap_media = private That file attaches privately, and the bead
     > note marks it 🔒 with the reason.
5. Tests:
   - extend `test_store.py`, `test_claim.py`, `test_draft.py`, and `test_reactions.py`;
   - add a real-sase store round trip that publishes an mp4 publicly for host dispatch
     and for an agent claim (A4 default), and a private store that yields private;
   - a clip carrying a synthetic credential refuses before upload;
   - SVG and HEIC images;
   - a recovered reservation from the old `image-N` wording.
6. Docs: update the claim bullet in `docs/commands.md` (it currently says claims mirror
   images as private attachments) and the attachment sections of `docs/dispatch.md`.

## Phase `bob-sase-links` (sase-bob)

Same preflight. This phase replaces the renderer's `LinkRenderer` for
`MirrorPolicy.bead`. `local_prompt` keeps raw locators.

1. **Inline parts** under `link_policy = surgical`:
   - **`link` parts.** A task target with a bound bead becomes `display (bead:<id>)`.
     Find the bead through `agent_stems` and the ledger. Other task and note targets
     keep `display` only. A target whose `chain_stems` meets `private_sources`, or whose
     `mail` is true, becomes `[private link]`. `missing`/`ambiguous` targets keep
     `display`.
   - **`url` parts.** Keep `display <url>` only for `https://` URLs that have no
     userinfo, are not IP literals, `localhost`, `*.local`, `*.ts.net`, or private
     hosts, and carry no credential-like query keys (`token`, `key`, `sig`, `secret`,
     `auth`, `code`). Every other URL keeps `display` plus `[link withheld]`. `mailto:`,
     `file:`, and `obsidian:` are always withheld.
2. **Related section** from `snapshot.relations`: `Depends on` / `Blocks` / `Links` /
   `Linked from`, each target rendered through the same target policy plus its lane.
   Bead-bound targets also get typed SASE artifact links to `bead:<id>` in the same
   draft commit, if `BeadDraft` supports links. If it does not, add a
   `PROPOSED FOLLOW-UP:` note.
3. **Locator header** (A8): `Task: <locator> · in <residence stem> ‹ <chain stems…>`,
   placed after the title and only for destinations that are not `private_sources`.
4. **Harvest** `_privacy_leak`: replace `leaks_links` with a narrowed check that trips
   on `[[`, `![[`, Markdown link syntax with a non-`https`/non-`bead:` target,
   `mailto:`, `file://`, `obsidian://`, and any rendered vault path. Prove that the
   surgical render passes and that each forbidden form still trips.
   > [!decision] link_policy = strip Keep today's stripping for inline parts (display
   > text dropped), render relations only as counts (`Related: 2 depends-on, 1 links`),
   > add no locator header, and leave the harvest check unchanged.
5. Tests: unit tests for each target class, URL class, and relation kind; golden renders
   for `Create [[sase_podcasts]] project!`, this task's own two relation lines, and a
   private-source link. Extend the harvest tests. Docs: `docs/dispatch.md` (link
   policy).

## Phase `mirror-tooling-proofs` (sase-bob)

Same preflight.

1. Add `sase bob mirror <locator> [-f json]` next to the other `sase bob` commands. It
   is read-only: it never anchors, never takes the ledger writer lock, and never writes
   the vault or the stores. It prints the bead render for the task's routed destination,
   the planned attachments (label, kind, size, audience), the holds, a parity table
   (each row and attachment: rendered, placeholdered, excluded-by-rule, or held), and
   the mirror digest. Its JSON follows the existing claim `--dry-run` privacy rules.
2. **Mirror digest:** sha256 over the canonical JSON of the ordered render plus the
   attachment content digests. Persist it on the ledger request row at draft and redo
   time through the ledger's existing schema-migration pattern, and show it in
   `sase bob mirror`.
3. **E2E proofs** (`tests/e2e`, real-binary lane with `BOB_E2E_BIN` from a bob-cli
   checkout at `master`, source sase/sase-core, and real Git stores):
   - The `sase-21q` reproduction ends with a public `video-1.mp4` at the public objects
     path, byte-identical to the vault file, and no `·` in the description.
   - A claim of the same task from a marked agent process yields the same attachment
     under the selected `mirror_audience`.
   - A clip with a synthetic credential refuses before upload.
   - An over-cap file behaves per `over_cap_media`.
   - HEIC, SVG, and title/req/checklist label cases.
   - A stale bob (fixture binary or JSON without the new fields) holds
     `media_capability`.
   - A privacy sweep finds zero raw vault syntax, vault paths, or private note names
     across bead descriptions, notes, ledger logs, gate bodies, and errors.
4. Run `sase bob mirror sase:fix-main-deck-2` and
   `sase bob mirror sase_bob:fix-sase-bob` read-only against the live vault with the
   debug bob, and paste the parity summaries (no task text) into a bead note. Never edit
   vault files.
5. Docs: rewrite "What the worker reads" in `docs/dispatch.md`, and document
   `sase bob mirror` in `docs/commands.md`.
6. Record `PROPOSED FOLLOW-UP:` notes on this phase bead for:
   - one-way live content sync (settle-windowed re-render on a digest change, an
     attributed delta note plus a description rewrite, history through bead events);
   - an idempotent open-bead refresh (`sase bob mirror --refresh` or similar, A10);
   - anything deferred by `media_scope` or `BeadDraft` link support.

## Rollout and cross-repo ordering

- `core-media-policy` and `bob-requests-rows` start at once. `sase-attachment-import`
  and `bob-requests-export` follow their dependencies, and `bob-sase-renderer` can run
  in parallel with both once `bob-requests-rows` lands. The three later sase-bob phases
  run in sequence so they never conflict in `draft.py`.
- bob-cli changes reach the host only through the daily release train
  (`decisions:bob-cli-releases-ride-a-daily-train`,
  `decisions:release-bumps-merge-back`). Until the installed bob carries the new fields,
  the deployed sase-bob holds new mirrors with `media_capability`, visibly and
  retryably, instead of shipping lossy beads. Both bob-cli phases land first, so that
  window should be short.
- sase-bob's CI builds sase from `master`, so `sase-attachment-import` must be on sase
  `master` before `bob-sase-media` is verified.

## Explicitly not in this epic

Live sync and open-bead refresh (follow-ups), backfilling closed beads, pointer-only
beads, a separate video-only Python parsing lane, raising byte caps, bead-status writes
from vault lane changes, and bob-cli-118. No SASE memory or agent-instruction file
changes: the `task-owned-sase-blocks` and `sase-block` records stay true because the
fence stays out of `rows`.
