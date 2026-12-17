---
tier: epic
title: Open the producing agent from a Bob reference and its PDF
goal:
  One click in Obsidian or Highlights opens the synthesis agent's hosted page, with a
  readable name when no page exists.
decisions:
  capture_cli:
    ask:
      Which short flags should bob ref create use, and should it reject a URL without an
      agent name?
    choices:
      lower_strict: Use -g and -u and exit 2 for a lone URL
      upper_strict: Use -G and -u and exit 2 for a lone URL
      lower_warn: Use -g and -u and warn and discard a lone URL
      upper_warn: Use -G and -u and warn and discard a lone URL
    default: lower_strict
    why:
      Both lowercase flags are free. A required name catches broken callers before they
      write.
    answer: lower_strict
  pdf_credit:
    ask: How should the agent appear below the PDF title?
    choices:
      pill:
        Use the soft blue return-link palette and a vector robot with a generous tap
        target
      text: Use a centered line of type without a border or icon
    default: pill
    why:
      A familiar shape makes the page easy to open in Highlights without adding a
      repeated footer.
    answer: pill
  mac_refs:
    ask: Include Bob Refs on Mac as the last phase?
    default: true
    why:
      The same optional fields support Inspector, Open and Copy without delaying the two
      main surfaces.
    answer: true
  history:
    ask: Should this release include a preview of historical backfill?
    choices:
      prospective:
        Leave existing references alone and credit new captures and recaptures
      preview:
        Also provide an opt-in, read-only preview of possible credits for older chat
        references
    default: prospective
    why:
      Old reports need reliable attribution evidence. Rewriting saved PDFs risks
      existing annotations.
    answer: prospective
  delegation:
    ask:
      Add a local Agent Note chip or propose the immutable report_artifact flag here for
      sase-1yx.8?
    choices:
      separate: Defer the local chip and leave the flag to sase-1yx.8
      local: Show a chip for an exact cached note match and leave the flag to sase-1yx.8
      contract:
        Defer the chip and propose the flag contract here for handoff to sase-1yx.8
      both: Show an exact-match chip and propose the flag contract here for handoff
    default: separate
    why:
      Hosted links work independently of delegation. The delivery workflow owns
      immutable report identity.
    answer: separate
phases:
  - id: producer
    title: Preserve the producer pair through sync and expose it to readers
    depends_on: []
    size: medium
    description:
      "producer: Own Bob's validated producer model, marker and note projection, derived
      roles and library JSON."
  - id: hosted
    title: Resolve hosted agent pages in SASE and export them to hooks
    depends_on: []
    size: medium
    description:
      "hosted: Share local resolution between file hook dispatch and the agent url
      command. Test replay and session identity."
  - id: create
    title: Carry the effective producer through every reference creation route
    depends_on:
      - producer
    size: medium
    description:
      "create: Wire both CLI inputs, inheritance, replacement, previews, marker
      composition and history in bob-cli."
  - id: card
    title: Make the producer a readable, accessible Ref Card byline
    depends_on:
      - producer
    size: medium
    description:
      "card: Update the bob-plugins model, DOM, styles, Managed drawer, fixtures and
      mounted documentation."
  - id: pdf
    title: Render the page-one credit and preserve authored link positions
    depends_on:
      - create
    size: medium
    description:
      "pdf: Use the resolved pair in both Markdown render paths. Verify real PDFs and
      catalog fallback."
  - id: hook
    title: Credit the synthesis lead when the research hook publishes a report
    depends_on:
      - hosted
      - pdf
    size: small
    description:
      "hook: Unify the chezmoi adapter's create arguments and handle missing metadata
      and mixed host versions."
  - id: acceptance
    title: Verify publication through capture and both reading surfaces
    depends_on:
      - hook
      - card
    size: medium
    description:
      "acceptance: Add a repeatable scratch-vault acceptance case and verify the
      integrated behavior and rollout."
  - id: mac
    title: Finish the Bob Refs compatibility check and optional Mac interface
    depends_on:
      - acceptance
    size: medium
    description:
      "mac: Add JSON compatibility fixtures and, by default, implement and test the Mac
      actions."
proposed_by: bbugyi200.apollo.research.9n.plan
proposed_with: codex/gpt-6.3-astra
decided_by: reviewer
decided_via: tui
create_time: 2026-12-17 10:21:20
status: wip
---

- **PROMPT:**
  [prompts/202612/ref_agent_sidecar_links.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/ref_agent_sidecar_links.md)

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                                                       | Why                                                                                               |
| ------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------- |
| derives-from | [research:202612/ref_agent_sidecar_links/ref_agent_sidecar_links__final.md][1] | Adopts the lead's attribution rules, producer metadata, title treatment and compatibility checks. |

[1]:
  https://github.com/bobs-org/bob-cli--research/blob/HEAD/202612/ref_agent_sidecar_links/ref_agent_sidecar_links__final.md

<!-- sase:links:end -->

# Link a report to the agent that produced it

For `^link-ref-note-to-agent`, someone reopening a report should recognize the author at
a glance and reach the prompt and synthesis in one click. In a linked swarm the last
commit often belongs to the process that inserted media. Credit the lead when its
identity and page can be resolved.

| What arrived        | Obsidian byline               | First page of a Markdown PDF                              |
| ------------------- | ----------------------------- | --------------------------------------------------------- |
| Name and hosted URL | Robot, `research.9n.final ↗` | One centered clickable credit immediately below the title |
| Name only           | Muted robot and name          | Muted name badge, no arrow or URI                         |
| Neither             | No fact or separator          | No added space                                            |

SASE supplies the hosted URL. The hook chooses the producer. Bob accepts explicit values
and has no SASE dependency for this feature. Only hook-supplied values have host
provenance. A manually supplied name and URL are attribution, never authority to
dispatch work, bind an Agent Note, or establish a verified identity. No inference from
report text, YAML in the render input, a folder, or an ambient agent variable in Bob.

## Scope and ownership

Use `/sase_repo` to open `sase`, `chezmoi`, `bob-plugins` and, for the last phase,
`bob-mac-capture` as needed. Work only in the returned checkouts and follow their
instructions and relevant memory reads. Paths below are relative to each repository. Use
disposable fixtures, with no edits to the original task, research sidecar, or historical
library.

The first two phases are independent. Plugin work can start against the reader contract
while Bob's writers and PDF renderer land in sequence. Enable the adapter only with both
producer and consumer available. Mac work follows an independently usable Obsidian and
Highlights release.

- `decisions:references-are-ingested-at-birth` and
  `decisions:open-pdf-writes-are-coordinated` govern filing, locks, retries and
  coordinated saves. Keep the existing lock order (`bob_sync.lock` then `scan.lock`),
  pre-sync, scoped commit and local intake queue. No new PDF writer or polling.
- Under `decisions:reference-renames-keep-identity`,
  `decisions:reference-ids-follow-file-stems` and
  `decisions:reference-parent-is-projected-eagerly`, keep the pair independent of the
  reading task, embed, parent and stem-based ID. Never put the agent URL in
  `source_url`, `url`, `RefRow.urls`, matching or re-clip keys. Leave `origin`, record
  signatures, `bob agents`, task tags and delegation untouched.
- `decisions:bob-cli-releases-ride-a-daily-train` applies. Keep existing spellings and
  schema v1, use additive fields and the normal train, and leave versions and changelog
  alone. Read `cli_rules.md` and `docs.md` before Bob help or docs work. Run focused
  tests with each change, `just docs-gen` for help, `just docs-check` for docs and
  `just check` for Bob integration.

## 1. Producer data and readers · producer

In `bob-cli/src/native`, share a typed optional producer (required name, optional URL)
across import, projection and library readers. Validate explicit input before side
effects. For stored data tolerate older notes, omit unsafe links and preserve safe
name-only display. Never execute or fetch the URL.

- Trim surrounding spaces. Require 1–64 ASCII characters matching
  `[A-Za-z0-9][A-Za-z0-9._@+-]*` with at least one letter. Reject controls, line breaks,
  bidi controls and markup. Do not add a host prefix.
- Require an absolute HTTP(S) URL with a host, no userinfo, whitespace, controls, bidi
  overrides, backslashes or malformed percent escapes. Check the raw input as well as
  the parsed URL. Preserve case-sensitive path, query, valid escapes and fragment. The
  fetch cleaner in `highlights_ref/clip_url.rs` rewrites URLs and the link gate checks
  schemes, so neither alone implements this contract.
- Register `agent` and `agent_url` as strings after the source fields in
  `highlights_ref/mod.rs::COMMON_USER_FIELDS` and `stamp.rs::MARKER_EXTRA_ORDER`.
  Round-trip via the existing parser, marker hash/base and YAML emitters. Verify quoted
  names like `true`, legacy `highlights_marker_fields: [agent]`, standalone old
  `agent:`, and name plus independent article URL. Preserve previously note-only legacy
  values without scheduling a PDF write merely because the key became standard. Check
  `model.rs` projection and removal lists together.
- `projection.rs::merge_projection_changes` currently merges individual keys. Merge both
  producer fields as a unit, surface conflicting edits through existing
  conflict/preference handling and test divergent edits to opposite halves. Keep
  independent edits to other fields mergeable. A scan may synchronize metadata, never
  re-typeset existing pages.
- Classify both keys only for references in `props/roles.rs` as `Role::Derived` owned by
  `reference importer`. Verify audit and editor coverage per
  `decisions:card-editors-cover-authored-type-fields`. Add optional string fields to
  `ref_library/row.rs::RefRow` and populate in `ref_library/mod.rs`. Follow existing
  null conventions in list/show, test schema 1, add an Agent row to
  `show.rs::metadata_rows` when present, and document in `docs/ref.md` and
  `docs/highlights-ref-sync.md`.

## 2. Hosted URLs · hosted

In `sase`, use thin Python wiring around existing identity and hosted-link services.
Follow SASE's `decisions:rust-core-required`, `decisions:agents-sync-publish-only` and
`decisions:project-labels-never-keys`. Keep the project display name exported today.
Resolve ownership from the event's repo root or the CLI directory via
`sdd/checkout_anchor.py::resolve_checkout_anchor`, including a research sidecar nested
in a workspace. Use the owning primary root and project with `resolve_sdd_store` and
`hosted_link_resolver`. A missing or ambiguous owner yields no URL. Do not use the
dispatcher's process directory as an event fallback.

1. Share a local-only lookup that snapshots the display registry once per resolver/batch
   and calls `HostedLinkResolver.agent_url`. Let it handle owners, branches, sessions,
   member names and legacy redirects. Avoid commit-tag projection, URL substitution,
   clones, pulls, network checks and waits for publication. Contain lookup errors and
   timeouts here.
2. In `src/sase/file_hooks/dispatch.py::_batch_payload`, resolve only named matched
   runs, caching identical contexts within the batch. Persist optional `agent_url`
   beside `agent_name`. Leave `CapturedFileEvent` and `_batch_id` intact because the
   latter hashes `asdict(event)`. A replay consumes the stored URL. A reconciliation
   finding the batch already created must never dispatch again.
3. In `file_hooks/runner.py` clear both inherited `SASE_FILE_HOOK_AGENT` and
   `SASE_FILE_HOOK_AGENT_URL` from the child environment first. Set only the persisted
   nonblank name and, with it, a valid hosted URL when available. Older runs can lack
   either key. Log the resolved URL when present. Keep trust checks, project export,
   command arguments and status semantics.
4. Register `sase agent url NAME [-C DIR|--cwd DIR]` in `main/parser_agent.py`
   (including subcommand order) and `main/agent_handler.py`. Default to current
   directory. Emit only one HTTPS URL and newline on success, quietly return nonzero for
   unavailable hosting. Keep argument errors diagnostic. Document the command and
   exports, including `docs/reference/config/prompts-and-tools.md` and
   `docs/contribute/plugin-api.md`.
5. Test in `tests/file_hook_engine` and CLI/resolver tests with local fakes. Cover solo,
   reserved session before publication, existing session/family files, members, foreign
   owners, aliased project, nested sidecar with different process cwd, absent
   branch/remote/owner, errors and unmatched commits. Prove identical batch identity as
   hosting changes, one execution, no inherited values and no network. Follow SASE's
   `lint_and_test.md` and `docs_writing.md`, using `sase tool run check` there per
   `decisions:guarded-recipes` and `decisions:check-full-is-explicit`.

After approval, use the SASE bead workflow in that project to append one coordination
note to `sase-1yx.8`. Summarize the selected flags, hook exports, lead attribution,
derived fields, schema 1 and unchanged bindings. Suggest reuse of `agent_url` if Agent
Notes later need it. Do not change status or dependencies.

> [!decision] delegation = separate Keep the local chip for a possible follow-up after
> `sase-1yx.8`. That workflow owns the immutable `report_artifact` flag and registered
> file identity.

> [!decision] delegation = contract Include a concrete handoff proposal for a separate
> immutable `file:explicit:…` argument in the coordination note. Specify the published
> artifact for a linked swarm and the sole final artifact otherwise. Defer the local
> chip.

> [!decision] delegation = both Include the same immutable argument proposal and the
> optional local chip described in phase 4.

No answer adds a dependency on the in-flight delegation work or asks Bob to infer
artifact identity from an agent URL.

## 3. Creation and recapture · create

In `bob-cli/src/native/highlights_ref` add alphabetized clap options `-g, --agent NAME`
and `-u, --agent-url URL` in `create.rs`. Keep `-a` audio, `-A` author and `-U`
show-hidden. Apply input validation before recovery, fetch, render or writes, including
the early collection branch. Name alone is valid. Reject malformed supplied inputs with
exit 2.

> [!decision] capture_cli = lower_strict Use `-g/-u` and reject `--agent-url` without
> `--agent` with exit 2.

> [!decision] capture_cli = upper_strict Use `-G/-u` everywhere including the hook,
> examples and tests. Keep the same refusal.

> [!decision] capture_cli = lower_warn Use `-g/-u`. Warn on stderr and ignore a
> well-formed URL supplied alone, applying normal omission rules.

> [!decision] capture_cli = upper_warn Use `-G/-u` and the same warning and omission
> behavior.

Resolve one effective pair after final family selection, before any preview, marker or
rendering. Pass it through `CreateOptions`, route-specific options and the render plan.
Keep it separate from the per-key carry of aliases, topics and research.

| Operation      | No flags                                                   | Explicit name, with or without URL                  |
| -------------- | ---------------------------------------------------------- | --------------------------------------------------- |
| First capture  | Omit both                                                  | Store exactly the supplied pair                     |
| `-f` reread    | Inherit from the newest reading                            | Use the new pair only on the new `__vN`             |
| `-f=overwrite` | Inherit from the selected reading, including explicit `-N` | Replace together, clearing any old URL when omitted |

- Carry defaults through `recapture.rs`, including queued members from their markers,
  and `overwrite.rs::OverwritePreflight`. Use the existing preimage/recheck protection.
  Copy both old fields in `render_frozen_note` for authored and annotated archives.
  Verify staged marker and live note agree after `overwrite/execute.rs`, including
  recovery. Earlier readings keep their own credits.
- Use one helper to add both scalar extras. Cover `compose_markdown_marker`,
  re-composition in `stamp_marker_for_outcome`, `stamp_overwrite_source` and the
  initially empty overwrite render plan. Also cover `pdf_target.rs`, vault snapshots
  including `-M`, `clip.rs` (separate web overwrite), `collection.rs` (separate option
  constructors), and `create/{podcast_route,audiobook_route}.rs`. Preserve explicit
  output and listen behavior. An audio-only attach to a filed reading does not rewrite
  its provenance. `bob ref meet` is a separate command.
- The report assumes uniform preview support. Here `emit_json_dry_run` serves only some
  routes, `ClipOptions` lacks JSON state, and
  `overwrite/local.rs::print_dry_run_with_source` uses JSON only for book cases. For
  attributed previews ensure `-d` shows each effective key once, `-d -j` emits one clean
  object with top-level `agent` and `agent_url` plus existing fields and
  `writes: "none"`. Carry JSON state through the diverging paths, keeping existing
  no-producer output, book payloads and diagnostics intact. Exercise human and parsed
  JSON previews without writing.
- Test the matrix in `tests/cli/highlights` with local source and adapter fixtures,
  including redirected/collection identity, queued intake, explicit output, replacement
  with and without history, invalid values and unchanged no-flag captures. Update
  `docs/highlights-create.md` with examples, limitations and recovery behavior and
  regenerate CLI docs.

## 4. Ref Card · card

Work in `bob-plugins/plugins/bob-ledger-tools`. In `src/249q-…` replace the plain
`agent report · …` fact with a name, nullable href and host. Read the cached note,
including legacy name-only credits. The existing `refNoteCardSourceUrl` checks scheme
and hostname only. Validate raw producer values before normalization, reject credentials
and bad escapes, and degrade a bad link to text. Keep source handling independent. Store
both raw keys under Managed with `byline` placement in `249q` and `249t`.

- In `249r` use DOM text nodes. Keep author, source and date ordering, with the producer
  as a distinct fact. Use a real external anchor (`target="_blank"`,
  `rel="noopener noreferrer"`), accessible name “Open SASE agent <name> on <host>” and
  full name and URL tooltip. A span has no arrow or tab stop. No shell, render-time
  process, new cabinet or Markdown injection. Preserve identifiers, reading-task embed
  and all cabinet keys per `decisions:cabinets-absorb-catalogs-at-render-time` and
  `decisions:snapshots-top-the-cabinet-stack`.
- In `styles.css` the shared `--bob-anatomy-glyph-agent` SVG is currently scoped to
  `body.bob-agent-chips`. Expose the mask to the byline even with chips disabled,
  leaving chip behavior gated. Match the source link's muted ink, hover underline,
  visible two-pixel accent focus ring and forced-color LinkText. Wrap between facts at
  narrow widths, with middle elision at 420px and below retaining `.final ↗` and the
  full accessible name.
- Update `scripts/test-ledger-tools-ref-note-card-kit.cjs` (currently asserts the
  literal prefix), DOM/drawer tests and acceptance fixtures. Check Live Preview and
  Reading view in both themes, forced colors, keyboard activation, long names, chips
  off, missing or unsafe properties and independent source links. Edit
  `docs/ref-card.md` in this repo, mounted as `reference/plugins/ref-card.md` on the
  site. Run `npm ci`, `npm run build`, `npm test` and `npm run docs:check`. Include the
  generated bundle and deploy with `bob plugins sync`, observing overwrite protection.

> [!decision] delegation = local Also offer a separate passive local chip only for one
> already indexed Agent Note with an exact matching agent field. Leave the immutable
> flag to `sase-1yx.8`.

For `local` or `both`, use cached metadata and existing internal-link navigation. Hide
the local chip for absent, ambiguous or unindexed matches. Test all three states and
never create, bind or scan notes while painting.

## 5. PDF credit · pdf

In `bob-cli` pass the effective pair to `create.rs::render_temp_pdf_from` for fresh,
reread and overwritten Pandoc Markdown, including plain `-M`. Extend the existing Pandoc
header setup with a small TeX include after `return_links.tex`. Append to the display
title inside `\maketitle`, keeping PDF Info title, TOC and bookmarks clean. Aim for the
lead's measured 19 pt gap beneath the title, before Contents. Omit the entire injection
without a name. Projected editions, web templates, dossiers and imported PDFs receive
marker metadata only, with no added page artwork.

> [!decision] pdf_credit = pill Use `\BobAgentPill` with the existing BobPillFill,
> BobPillRule, BobLinkInk and BobMuted colors, a small monochrome TikZ robot, monospaced
> label and external arrow. Wrap the whole linked pill in one `\href`. Keep the
> name-only badge muted.

> [!decision] pdf_credit = text Use one centered text line with the same link ink and
> arrow, muted when unlinked. Keep all placement, fit and annotation tests.

- Escape display text and URI separately, never interpolating raw TeX or reading
  producer metadata from the document. Middle-elide in Rust around 44 characters and
  constrain to `\linewidth`, preserving the suffix and full URI. Use existing packages.
  Exercise underscores and plus signs in names, `%2F`, `&` and `#fragment` in URLs. The
  report's `#` example belongs in URLs only, since the name grammar excludes it.
- Keep `source.md` byte-identical and leave `code_catalog.lua` body numbering and
  destinations alone under `decisions:reference-sources-are-preserved-write-once` and
  `decisions:code-copy-reads-render-time-catalog`. Creation uses the gate then anchored
  catalog construction. Fallback matching in `pdf_links.rs` is also called from
  `web_source.rs`, beyond the report's attach and recatalog examples. Identify the
  generated page-one link positively, for example by tagging its annotation in the
  scratch PDF before installation. At `ref_library/{attach,recatalog}.rs` exclude just
  that generated occurrence with the matching agent URL. Never skip by URL alone on
  legacy, imported or web PDFs. Preserve normal continuation handling.
- Run real Pandoc/XeLaTeX fixtures using the existing return-link render tests as a
  model. Inspect page-one text bounds and annotations after gating and stamping, with a
  wrapped title, 64-character name, no agent, name only, and return links enabled and
  disabled. Verify one clickable generated URI, no overflow or missing glyphs and
  unchanged unattributed layout. Compare create, attach and recatalog on a body citing
  that same URL on page four and on page one. Verify body pages, indices and exact copy
  bytes even after a save. Document the presentation in `docs/highlights-create.md`.

## 6. Capture adapter · hook

In `chezmoi/home/bin/executable_bob_research_capture` preserve target validation, report
filtering, required project, stable stem, family lookup and newest-reading eligibility.
Replace both argv blocks with one builder preserving `--include-id -N NAME -P PROJECT`
and existing force choices. Use argv arrays throughout.

1. With no usable `SASE_FILE_HOOK_AGENT` omit both flags. With a valid name, use it and
   any valid hosted `SASE_FILE_HOOK_AGENT_URL`. Discard unusable optional metadata
   before invoking Bob. Probe the selected binary's `ref create --help` once when
   attribution is possible. Require both option spellings, use a short timeout and omit
   flags on failure. Never retry a partially successful create.
2. Only for `^(research\.[^.]+)\.linker$` with a sibling `<target-stem>__final.md`, run
   `sase agent url <prefix>.final --cwd <target-parent>` with a three-second timeout.
   Accept exactly one safe HTTPS URL on success. Substitute the lead name and resolved
   URL together. On timeout, missing executable, bad output or nonzero exit keep the
   original linker pair. No URL string surgery. Solo and unlinked final producers pass
   straight through.
3. Extend `tests/bash/bob_research_capture_test.sh` with stub help and SASE commands and
   assert argv, lookup count, working context, spaces, first capture, overwrite, reread,
   missing sibling, all fallback cases and old binaries. Ensure one create and propagate
   its real exit code. Run `just test-bash`. Follow the checkout's post-commit
   `chezmoi update -a --force` procedure once the change has landed.

## 7. Integrated acceptance · acceptance

Add a repeatable, isolated integration fixture and verification steps to the Bob test
suite and reference docs. Keep normal Bob CI independent of sibling checkouts. Use
recorded hook inputs for its regression test and run the full chain separately from the
opened checkouts. Use local fixture hooks and report files with a linked media
publication and known hosted coordinates. Separate the real post-rollout check from the
deterministic suite.

1. Drive the linked publication through dispatch, runner and adapter to the new Bob
   binary. Compare the exact resolved `research.<id>.final` name and URL with the
   marker, frontmatter, list/show JSON, Ref Card href and final PDF annotation. Repeat
   for direct final, solo, unhosted, absent agent and older binaries.
2. Cover normal filing and `-k` plus a busy-lock retry. Remove hook context, drain with
   `bob ref scan`, run `bob ref sync` and repeat to prove idempotence. Rename while
   eligible, reparent, save a Highlights annotation, rescan and recatalog. Confirm one
   reading task, correct new ID, unchanged original source URL, source digest, credit,
   body citation pages and preserved annotation. Check manual overwrite, name-only
   replacement and reread against the matrix.
3. Confirm the lead page opens from both Obsidian modes and the first page in macOS
   Highlights on a linked image or audio report after publication. Check name-only and
   absent layouts visually. Record fixture results and actual platform checks
   separately, identifying any unverified app behavior. Do not block capture on a
   temporarily unpublished page.
4. If rollout exposes a defect, disable argument forwarding first. Existing optional
   fields remain readable, and no rollback rewrites notes or PDFs.

> [!decision] history = prospective Leave historical notes and PDFs untouched. Existing
> name-only notes gain the new byline when displayed.

> [!decision] history = preview Also supply a read-only preview tool for explicitly
> supplied historical chat note metadata and research commit footer evidence. Test
> exact, ambiguous and missing matches on fixtures. Report candidates and skips only. A
> writing migration needs separate review.

## 8. Mac client · mac

Under `decisions:mac-capture-is-a-thin-client` verify schema-1 fixtures with neither
field, name only, a valid pair, a malformed optional URL, and simultaneous source and
agent URLs.

> [!decision] mac_refs In `bob-mac-capture` decode optional fields in
> `Sources/RefsCore/RefsDecoding.swift`. Validate URLs without losing the row. Propagate
> through `RefsModel.swift` into `RefItem` including duplicate-title reconstruction. In
> `RefsInspectorView.swift` show the same name and safe external link. Add **Open Agent
> Page** after **Open Source URL** to ⌘K in `RefsActionsMenu.swift` and dispatch via
> `RefsPanelModel.swift`. Add independent **Agent page** and **Agent name** copy rows to
> ⌘Y in `RefsCopy.swift` and `RefsCopyCardView.swift` with unused, tested keys. Omit
> unavailable actions and keep existing source actions unchanged.
>
> Cover decoding, mapping, menu, inspector and copy behavior in core and app tests and
> update the Mac refs docs. Run `just docs-check`, `just portable-check` and the
> checkout's scratch Mac compilation and test type-check procedure. Use
> `Scripts/macos-ci-check` before landing, and `/sase_monitor` after every push to
> confirm the exact SHA's macOS run is green before closing. Portable checks alone
> cannot verify the AppKit targets.

> [!decision] mac_refs = no Commit the schema compatibility vectors in Bob’s
> reference-library tests, and exercise them against the existing decoder without
> changing the client. Leave Inspector, Open and Copy enhancements as a follow-up.
