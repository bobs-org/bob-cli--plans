---
tier: epic
title: Book chapter cabinets, navigation, and queue progress
goal: Complete bob-cli-wa.7 with a truthful Chapters cabinet, chapter source opening,
  and one-row-per-book progress in Reading Board and Bob Refs.
phases:
- id: book_data
  title: Book detail service and Reading Board progress
  description: 'book_data: preserve book rollups, load bounded chapter detail outside
    paint, expose a shared read-only API, and add Reading Board kickers.'
  size: medium
  depends_on: []
- id: cabinet
  title: Ref Card Chapters cabinet and stored-callout fallback
  description: 'cabinet: absorb the stored Chapters catalog into the first Ref Card
    cabinet, with a proportional spine, state labels, and fail-open rendering.'
  size: medium
  depends_on:
  - book_data
- id: chapter_actions
  title: Chapter mark and source-opening gesture
  description: 'chapter_actions: paint the chapter task identity and route Cmd+Enter
    through the shared book detail service to a physical PDF page or Listen target.'
  size: medium
  depends_on:
  - book_data
  - cabinet
- id: mac_rows
  title: Bob Refs chapter progress captions
  description: 'mac_rows: decode optional book rollups into the native reference queue,
    add one-row-per-book captions, and verify Swift on macOS.'
  size: medium
  depends_on: []
proposed_by: bbugyi200.athena.bob-cli-wa.7
proposed_with: codex/gpt-6-astra
parent_bead: bob-cli-wa.7
create_time: 2026-12-09 23:58:43
status: wip
bead_id: bob-cli-wa.7.1
---

- **PROMPT:** [prompts/202612/book_chapter_surfaces.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/book_chapter_surfaces.md)
- **PARENT:** [202612/books_as_chaptered_projects.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/books_as_chaptered_projects.md)
- **BEAD:** [bob-cli-wa.7.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-wa/bob-cli-wa.7.1.md)

# Book chapter surfaces for bob-cli-wa.7

## Scope and ownership

This child epic implements only phase `plugins` of
`plan:202612/books_as_chaptered_projects.md`, assigned bead `bob-cli-wa.7`. The result
is a usable Chapters cabinet on Obsidian Ref Cards, chapter source navigation, and
chapter progress text on the Reading Board and native Bob Refs queue.

The assigned phase has no prior-work notes. Its state and catalog dependencies are
closed. Inspection found the Rust book contract already present, but neither linked
client implements these chapter surfaces. Do not rebuild the outline, book birth, state,
catalog, promotion, or move machinery. Re-check current source before coding; retain any
intervening implementation that satisfies these requirements.

This is an epic because it has four independently verifiable implementation units: the
shared asynchronous data service, the cabinet ownership/rendering lifecycle, the
navigation gesture and identity mark, and the Swift queue integration. The cabinet and
gesture phases are sequenced to avoid concurrent edits to plugin registration,
source-fragment manifests, generated entrypoints, and styles. The Mac phase has no code
dependency on them because it consumes the already-landed Rust rollup.

All phase workers close only their own assigned child phase. The child epic's land agent
verifies the integrated result and closes the original `bob-cli-wa.7` phase. It must not
close `bob-cli-wa` or any ancestor above the assigned phase. Do not create task beads;
record discoveries on the worker's assigned phase with `PROPOSED FOLLOW-UP:` for
land-agent triage.

## Fixed decisions and boundaries

The parent epic's decisions are final: `finishing=explicit`, `project_stem=book_prefix`,
and `unnumbered_units=yes`. Glossary and decision-record work belongs to the parent
epic's docs work; this child epic edits no memory notes. Do not re-ask these decisions.

Governing records:

- `decisions:cabinets-absorb-catalogs-at-render-time`: preserve the stored catalog byte
  for byte; hide its rendered region only while a working replacement owns it.
- `decisions:album-tracks-are-stored-projections`: the parent's Chapters design adopts
  the same stored-projection boundary; the CLI remains the catalog writer.
- `decisions:card-editors-cover-authored-type-fields`: add no authored metadata;
  `source_chapters` remains derived and read-only.
- `decisions:task-lanes-are-sticky` and `decisions:unblocked-tasks-are-offered`: display
  and source navigation never change a task lane, finish a book, or link a successor.
- `decisions:mac-capture-is-a-thin-client`: native clients present bob's facts; fields
  are additive and optional for older CLI output.
- `decisions:bob-cli-releases-ride-a-daily-train`: no version or changelog edits.

Books are identified by bob's `book` object, never by a `book_` filename guess or a new
frontmatter flag. Chapters never gain `#ref`. Finished and skipped remain different;
completing all chapters does not finish `^prj`. Legacy books, whole-book references, and
non-books retain their existing presentation when `book` is absent.

The parent's requirement that **Bob Refs** carry a kicker refers to `bob-mac-capture`,
not another Obsidian plugin. Its optional capture-panel subtitle is still out of scope.
The Mac phase below covers only the existing reference queue. Do not change its PDF
eligibility, ranking, queue identity, or capture protocol. The parent's live book
creation/promotion exercise remains its separate verify phase.

## Existing implementation and contract

Read linked repository instructions after opening each repo with `/sase_repo`. Use paths
relative to the checkout returned by that skill. The planning inspection used bob-cli
`7b19081e` and bob-plugins `ecb1474d`.

In bob-cli, `src/native/ref_library/row.rs` and
`src/native/ref_library/mod.rs::assemble_book_view` already emit:

```text
book: {
  project: <vault-relative project.md>,
  chapters: {
    total, read, skipped,
    current: null | { block_id, title, link, status_symbol, status_name },
    rows?: [{ block_id, title, link, locator, length, status_symbol, status_name }]
  }
}
```

`ref list` and `ref find` omit detail rows; `ref show` returns them under the version-1
success envelope's `refs` array. Empty arrays can be omitted, including zero-chapter
detail results. Locators are `{kind: pdf_page|audio_ms|authored, value}`; lengths are
`{kind: minutes|pages, value}`. The current row is selected by bob and must not be
reselected by a client. Counts are bob's totals, not annotation counts. `task` still
identifies the book's `^prj`; do not replace its ownership identity with the current
chapter simply to render progress.

Parts are deliberately not task rows in this JSON. Render grouping and the catalog's
links from its stored `[!chapters]` Markdown; join live detail by resolved project path
and block id. The cabinet must not invent a second chapter list from JSON or read
`.bob/ref-sources` directly. Existing task titles can include their length suffix: avoid
adding the same suffix twice in a row or header.

In bob-plugins:

- `241ak-plugin-ref-library-report.js` currently drops `book` during normalization.
  `241a-plugin-ref-library-report-service.js` exposes the shared list snapshot.
- `241-plugin-reading-board-data.js`, `242-plugin-reading-board-models.js`, and
  `243-plugin-reading-board-render.js` own Reading Board data, cards, and compact rows.
- `249s-plugin-ref-note-card-host.js`, `249t-plugin-ref-note-card-foot.js`, and
  `249u-plugin-ref-note-card-readouts.js` own the Ref Card host, floor, and readouts.
- `240wa` through `240wo` cabinet fragments provide kinds, providers, source-region
  validation, claims, Reading/Live Preview absorption, body caching, numbering,
  navigation, and session defaults. `241al-plugin-cabinet-host-catalogs.js` and
  `241te-plugin-cabinet-track-records.js` are existing adapters to study.
- Neither the cabinet kind registry nor region recognizer knows `chapters`. The generic
  managed-row recognizer rejects unlinked part headings, so adding only a callout name
  will not work.
- `138-task-tag-marks.js` and `264-plugin-task-tag-marks.js` own task identities.
  `677-plugin-ref-pdf-open.js`, `677b-ref-pdf-target-resolver.js`, and
  `677d-highlights-hints.js` own Cmd+Enter, physical-page opening, and passive hints.

In bob-mac-capture, `RefsCore/RefsDecoding.swift::RefRecord` and
`RefsCore/RefsModel.swift::RefItem` currently lack `book`. `RefsCore/RefsCaption.swift`
constructs the second line that `BobMacCapture/Refs/RefsRowView.swift` displays.
Propagating the rollup through those existing models should avoid changing row height or
requiring detail fetches for queue rendering.

## Phase book_data

Work in bob-plugins. Deliver the read-only data dependency plus one complete visible
consumer, the Reading Board.

1. Add defensive, optional normalization for the book rollup. Preserve missing, loading,
   invalid, and valid-zero states instead of converting all of them to zero. Validate
   finite nonnegative integer counts, identities, known locator/length shapes, and
   unique detail block ids. An invalid optional book payload must not destroy an
   otherwise valid reference row. Keep unknown task marks displayable without treating
   them as completed.
2. Add a shared per-reference detail service for
   `bob ref show <exact-ref-path> -f json`. Reuse the existing spawn adapter, timeout,
   output bound, snapshot conventions, and schema checks. Expose a synchronous cached
   read, subscription, and explicit asynchronous request method, plus
   project-to-reference lookup from the list snapshot for the later navigation phase.
   Document this internal API in its source. Export it through the established plugin
   API/test seams, not globals shared accidentally across plugins.
3. Load only visible/active book references (or their project) from lifecycle events,
   and on an explicit source-opening action. Coalesce in-flight requests and debounce
   relevant ref/project changes; use generation checks so a late response cannot repaint
   a renamed, unmounted, or switched note. Refresh on the book project as well as the
   reference path. Clear listeners and pending ownership on teardown. Retain a validated
   last-good snapshot on refresh failure with an unavailable/stale signal. Painting,
   scrolling, cursor movement, cabinet folding, and dry hints must never start
   subprocesses. No all-library N-times-detail hydration.
4. Provide one pure presentation helper for rollup text and one for joined detail
   states. Queue text is `4/17 · next <current title>` using bob's current object; show
   skipped separately when nonzero. If current is null, omit `next` rather than
   inventing a chapter. Zero-chapter books do not acquire a misleading progress
   fraction. All-read books can show `17/17` while their project remains open.
5. Carry the rollup through Reading Board normalization and both card and compact row
   renderers. Add a concise, accessible kicker without changing queue membership or
   creating chapter rows. Preserve existing navigation/actions and non-book output.

Verification: extend the shared report and Reading Board tests and add focused
detail-service tests with injected spawn/events. Cover old JSON without `book`, zero
chapters, mixed read/skipped/current/blocked rows, no current, unknown lengths, bad
payloads, duplicate ids, stale responses, rename, teardown, coalescing, and a chapter
completion event refreshing the displayed count. Assert no spawn from repeated cached
reads, painting, folding, or hints. Record the API and test commands for the dependent
phases. Build and deploy as described below.

## Phase cabinet

Work in bob-plugins after book_data. Add the Ref Card's first content cabinet by reusing
the existing cabinet kit; avoid a separate fold/key/ownership implementation.

1. Register the `chapters` kind and its source-region spec (`Chapters` H2 and titled
   `[!chapters]` head). Recognize the writer's linked chapter rows, indented part
   grouping, and any canonical non-task rows without relaxing other catalogs' guards.
   Preserve authored content outside the managed callout. Duplicate/malformed regions,
   uncertain ownership, or unmatched chapter links fail open.
2. Integrate the provider, Ref Card floor, paint signature, live/reading claim and
   disposal paths, heading reveal, and shared key ladder. Chapters is cabinet `1`,
   Properties remains `0`; `--`, `-1`, and `-0` use the common controller. Non-book Ref
   Cards retain their compact-details behavior. The content cabinet starts closed unless
   existing `cabinets.ref.chapters` session-default rules open it; count-based defaults
   use total chapters, not a string parsed from a caption.
3. Render the stored catalog's rows, grouping, links, and hover/open behavior. Enrich
   matched rows with cached bob state and a spine/header. Do not hide the original until
   the replacement body is ready and its ownership claim is valid, even if the cabinet
   starts closed. Body failure, cold/incomplete detail, invalid matching, plugin unload,
   Source mode, mobile, embed, hover, and print restore or keep the stored catalog. No
   render-time write or detail fetch.
4. Header example:
   `Chapters · 4 of 17 read · up next 5. <title> · 17 min · 3 h 41 min left`. Show a
   separate skipped count when applicable. Suppress missing facts; never claim a
   percentage. Remaining length is the full length of chapters still open, including the
   current chapter, not a playback-position estimate. Sum only when every relevant
   length is known in the same unit; PDFs use pages, audio minutes. Unknown/mixed
   lengths omit the total. Keep the closed header useful on narrow panes.
5. Put a slim spine above ringed rows. With known positive comparable lengths, segment
   widths are proportional. Otherwise use equal segments and explicitly identify that
   lengths are unavailable; never mix invented lengths into a proportional chart. Filled
   = read; teal outline = bob's current chapter; dim hatch = blocked; `⊘` = skipped.
   Ready/Next/In Progress and unknown states retain truthful labels. Every state has
   text and a glyph, with color supplementary. Use existing tokens, focus treatment,
   forced-colors and reduced-motion patterns. Part labels use small caps. Avoid nested
   scroll areas.
6. Add `[!chapters]` fallback CSS. Preserve and verify the existing task-link ring
   painter for both the stored callout and cabinet links: done disc, Next dot, blocked
   red `⊖`, and skipped `⊘`. Any necessary hook must reuse the ring rules, not fork
   task-state interpretation or write markers into Markdown.

Verification: add provider and ownership tests using real generated-catalog shapes,
including part headings and uneven lengths. Cover both Reading and Live Preview,
keyboard numbering, default-open rules, completion/reopen refresh, missing or stale
detail, renamed projects, failed body builds, unload, and restoration. Assert source
bytes never change and nothing unrelated to the owned region hides. Use the existing
Obsidian cabinet/Ref Card harness for a synthetic book in light/dark and narrow/wide
views; inspect the resulting screenshots. Test forced-colors/reduced-motion and
plugins-off fallback. Keep fixtures synthetic and small. Build and deploy.

## Phase chapter_actions

Work in bob-plugins after the shared data and cabinet work.

1. Extend the existing task-tag mark model/renderers with a recognizable bookmark
   identity for exact `#chapter` on a tracked task. Canonical `#task #chapter` gets the
   chapter mark with the accessible name `Chapter task` and a source-opening tooltip.
   Reuse toggle, editing reveal, Reading/Live Preview, and cleanup behavior. Do not
   match `#chapters`, `#chapter/sub`, prose, or code, and preserve existing
   reference/project/checklist marks and inherited task-type display.
2. Add chapter recognition to the existing Cmd+Enter target resolver. Resolve the
   selected task's actual project and block identity, then use the book index and shared
   detail service to prove its reference and retrieve the matching row. Do not assume a
   `book_` path, parse PDF contents, or read the source bundle. Reuse existing
   block-link resolution for supported task-link/embedded targets.
3. `pdf_page` is a physical, one-based PDF page. Send the validated integer and
   reference `source_pdf` through the existing safe Highlights opener/page URL. For
   audio, use the reference's existing Listen-target resolution (saved audio or
   permitted Audible/source URL), without inventing unsupported timestamp seeks. An
   authored/no locator may open the known source at its default position, clearly
   without claiming a page; missing source, ambiguous ownership, malformed detail, or an
   invalid page produces the existing style of informative refusal. A known chapter
   failure must not fall through and open an unrelated link.
4. Preserve command-chip precedence, ordinary reference/highlight behavior, the launch
   reentry guard, and non-Mac PDF messaging. The explicit command may request detail;
   `dry: true` hint resolution may consult cached detail only and must never spawn,
   launch, mutate, or cause a per-keystroke vault scan.

Verification: extend mark and PDF-target/opening tests for exact tags, code exclusions,
chapter completion states, direct tasks and supported linked targets, physical page
offsets, paths with spaces/unicode, invalid page/path values, audio fallback, missing
detail and source, stale replies, non-book tasks, and repeat keypresses. Assert zero
vault writes, no automatic Today link, and unchanged ordinary reference gestures. Build
and deploy.

## Phase mac_rows

Open bob-mac-capture with `/sase_repo` and follow its `AGENTS.md`. The Rust rollup is
already landed, so this phase does not wait for plugin data or change the protocol.

1. Add optional Codable/Equatable/Sendable book-summary models to `RefsCore` and
   preserve the value in `RefRecord`, `RefItem`, cache encode/decode, and every item
   copy/rebuild path. An older CLI or saved snapshot lacking `book` still decodes. Do
   not require detail rows, spawn `ref show` per queue item, or enumerate chapters as
   queue items.
2. Add `4/17 · next <title>` to the existing second-line caption, with the same
   zero/missing/current-null/skipped rules as book_data. Place it early enough to be
   useful in a narrow row. Retain matched-text character ranges, missing-PDF wording,
   dates, and VoiceOver readability. Preserve the two-line geometry, row identity, PDF
   eligibility, selection, sorting, and Tabs/search behavior. Avoid AppKit/SwiftUI
   changes when the existing caption path already provides the desired rendering.
3. Add decoding round-trip, model propagation, and caption tests for representative book
   and legacy rows. Verify one input reference still yields one queue item and updates
   change that item's caption rather than multiplying rows. Cover search highlight
   offsets after inserting the kicker, null current, skipped chapters, all-read-but-open
   projects, and missing `book`.

Run `just portable-check`. If any `Sources/BobMacCapture*` or `Tests/BobMacCapture*`
files change, attempt the prescribed scratch-copy Mac build and `just typecheck-tests`;
read tailnet memory first and never use Bryan's checkout or install there. **Never land
uncompiled Swift.** Run `Scripts/macos-ci-check` before landing, through `/sase_monitor`
for the long-running gate. After every push, watch the exact-SHA macOS run to green with
`/sase_monitor`. A missing/offline Mac does not waive CI and the phase must not close
with macOS Build unverified. Follow the repo's changed-lines-only formatting rule. No
app installation is requested.

## Shared verification, deployment, and land

Every plugin phase must follow `AGENTS.md`: run `npm ci` after checkout/lockfile
changes, edit `src/` fragments and register them in `src/fragments.json`, keep each
hand-edited fragment at or below 1000 lines, then generate with `npm run build`. Never
hand-edit generated `main.js`. Run focused tests while coding, then the repo's
`npm test`, `npm run validate`, and required `npm run docs:check`. Use `/sase_monitor`
for long-running commands and wait for the handoff command to exit. No new docs or
memory work is assigned here; record UI contracts and screenshots for the parent docs
and verify workers via bead notes.

After every plugin phase's changes, run `bob plugins sync` from the opened linked
checkout so the edited source is deployed. Follow the repo's deploy-ownership recovery
instructions on refusal; never force over another agent's deploy. The final child land
agent verifies the combined plugin tests and deployed build and confirms the Mac phase's
passing macOS evidence covers its landed source. Repeat checks only when integration
changes invalidate earlier evidence. No private book PDFs belong in fixtures or commits.

Acceptance for the whole assigned phase:

- A synthetic book with uneven chapter lengths and all four principal states has a
  truthful, readable Chapters cabinet and accessible spine; its stored catalog remains
  intact and reappears whenever the replacement cannot safely own it.
- Closing/reopening/skipping a chapter updates the card and queue kicker after the
  normal event refresh, without a navigation/repaint subprocess loop.
- Cmd+Enter on a chapter opens the matching physical PDF page or Listen source and
  changes no task status, dependencies, or Today links.
- Reading Board and Bob Refs each keep one queue entry per book with the requested
  kicker. Older CLI payloads and non-books retain usable existing behavior.
- Plugin build/test/deploy evidence and native compile/CI evidence are recorded.

Before any phase closure run `sase bead epic-symbols <assigned-phase-id>` and resolve or
re-key every remaining `--epic-symbol` to a still-open owner. The original
`bob-cli-wa.7` had no entries when planned; check again at land time. Record unrelated
check failures that reproduce identically on a clean base as `PROPOSED FOLLOW-UP:` with
evidence and any existing tracker id, as instructed by the assignment; they are not a
reason to strand an otherwise completed phase. This exception does not substitute for
the Mac repository's required successful Build verification.

Once all child phases and integrated verification are complete, the child land agent
runs `sase bead epic-symbols bob-cli-wa.7`, resolves any leftovers, and closes only the
original assigned phase with
`sase bead close bob-cli-wa.7 --note "<implemented surfaces, verification and deployment evidence>"`.
The host/child land workflow handles the child epic itself; no child phase worker may
close an ancestor. Leave the outer `bob-cli-wa` epic to its own land agent.
