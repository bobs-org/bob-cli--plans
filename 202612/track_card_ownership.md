---
tier: epic
title: Make Track Card mounts and header ownership reliable
goal: Complete bob-cli-uc.2 with one locally identified Track Card in both desktop
  views, verified source-backed frontmatter and header ownership, and passing real-Obsidian
  acceptance without changing stored track bytes.
phases:
- id: harness-and-split
  title: Split the Track Card host and establish the real Obsidian harness
  size: medium
  depends_on: []
  description: 'harness-and-split: preserve behavior while splitting the 999-line
    Track Card host into ordered source fragments, then replace the staged-only e2e
    runner with an isolated real-bob, real-Obsidian runtime and passing baseline probes.
    Keep baseline evidence distinct from the ownership acceptance added by subsequent
    phases.'
- id: local-mounts
  title: Mount local-first Track Cards in Live Preview and Reading
  size: medium
  depends_on:
  - harness-and-split
  description: 'local-mounts: make report data optional, adopt the title slot in both
    views with a track recognizer and real source text, add the editor fallback widget,
    repair source-cache lifecycle and host defects, and extend the real harness with
    cold-cache and frontmatter ownership probes in both view orders.'
- id: header-ownership
  title: Absorb only verified track headers and prove the complete ownership contract
  size: medium
  depends_on:
  - local-mounts
  description: 'header-ownership: use one track-specific source recognizer for both
    stored header formats and both rendering paths, tie claims to live mounts and
    current source, prove fail-open behavior and navigation in the real harness, and
    complete the ownership documentation and deployment evidence for bob-cli-uc.2.'
proposed_by: bbugyi200.athena.bob-cli-uc.2
proposed_with: codex/gpt-6-astra
parent_bead: bob-cli-uc.2
create_time: 2026-12-04 06:24:07
status: done
bead_id: bob-cli-uc.2.1
---

- **PROMPT:** [prompts/202612/track_card_ownership.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/track_card_ownership.md)
- **PARENT:** [202612/track_card.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/track_card.md)
- **BEAD:** [bob-cli-uc.2.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-uc/bob-cli-uc.2.1.md)

# Make the shipped Track Card own its page reliably

This child epic implements only `own-the-page`, the work assigned to `bob-cli-uc.2` in
`plan:202612/track_card.md`. The result is exactly one Track Card in desktop Live
Preview and Reading, with native Properties and generated header chrome hidden only when
their replacements have valid ownership. A cold album report must not drop the card.
Stored Markdown remains intact and readable without the card.

## Verified starting point and sizing

The phase was read as `in_progress`, assigned to `bob-cli-uc.2`, with no prior-work
notes. At bob-plugins `cdefbc4d`, the existing implementation and earlier commits
already provide the species, Records cabinet, navigation, edit guard, and Restore. Reuse
them. Inspection confirms the remaining defects from the parent plan:

- `249zf-track-card-host.js` is 999 lines. Its editor builder constructs a card, never
  adopts a title slot or returns a widget, and returns `Decoration.none`.
- The editor ownership call uses the foot node; both Reading ownership calls pass empty
  source. Reading's source cache is only populated by the editor.
- `249ze-track-card-model.js` requires an album report capability and album entry.
- The track region delegates to the generic catalog scanner, whose row check rejects
  generated prose without wikilinks. The editor absorption StateField also calls that
  scanner independently, so a host-only parser replacement is insufficient.
- Reading claims currently share a `__reading__` key for a path. Multiple leaves must
  not release or reuse one another's claims.
- `obsidian-track-ui-e2e.cjs` has a `realRun()` that always throws. Its self-test can
  emit `UNRUN:` merely because `BOB_BIN` is unset, and its wrapper skips it. The probe
  also treats absence of a DOM node as the only sign of absorption.

This is an epic because the real runtime, mount lifecycle, and source-region ownership
are separate implementation and verification units. Three sequential `medium` phases
avoid concurrent edits to the same host and harness. There is no additional research or
product-design decision to settle.

## Scope and inherited decisions

Governing decisions:

- `decisions:album-tracks-are-stored-projections`: the plugin presents stored pages;
  `bob albums sync` is the sole projection writer. Preserve the existing single-flight
  sync and confirmed Restore flows. Painting adds no bob process or vault mutation.
- `decisions:cabinets-absorb-catalogs-at-render-time`: preserve stored bytes and reveal
  them whenever replacement ownership is absent or uncertain. The accepted parent design
  applies this rule to the track walk line and callout.
- `decisions:tree-notes-walk-sibling-rings`: keep the rail at the card floor below the
  cabinet stack, with live positions and unchanged navigation gestures.
- The parent also cites `decisions:bob-cli-releases-ride-a-daily-train`,
  `decisions:mac-capture-is-a-thin-client`, and
  `decisions:decision-rules-are-read-at-planning-time`. This child changes neither CLI
  contracts, release versions, nor Mac Capture.

The parent's final choices are `glossary_track_card=yes` and `decision_track_header=no`.
This child edits **no memory**. The outer epic's later phase owns the authorized
glossary changes. Do not create a decision note or re-ask either choice.

Leave `card-head` and later outer phases their divider tile, provenance slot,
capture/Schema actions, Tracks cabinet, duplicate-title jumps, body polish, and full
visual matrix. Until that work lands, stale/missing states have no misleading refreshing
pill, and the existing species icon is the no-emoji fallback. This child must support
both stored header shapes and reports with or without the additive `latest` and
`breakdown` fields; it does not wait for the CLI release train.

## Repository and execution rules

For each coding phase, open `bob-plugins` using `/sase_repo` with a specific reason, use
only the returned checkout, and read its `AGENTS.md`. Re-check history and phase notes
for work already landed. Run `npm ci` before tests. Edit source fragments and
`src/fragments.json`, regenerate with `npm run build`, and keep every hand-edited
fragment at most 1000 lines. Never edit generated `main.js` by hand.

Each phase runs its own real Obsidian probes on athena, then `npm test`,
`npm run docs:check`, and `bob plugins sync`. Follow the repository's deployment
instructions if sync refuses an overwrite; never force it. Use `/sase_monitor` before
long verification commands and retain the exact command, exit status, and report. Never
end a turn with a yielded foreground command still running.

The harness uses a fresh scratch vault/profile under `/tmp`, its own Electron process
and CDP port, and a real `BOB_BIN`. Every bob invocation, including initial capability
detection, uses the scratch vault environment. It must never inspect or modify the live
vault as part of test setup. Intentional deployment remains the separate
`bob plugins sync` step.

## Phase `harness-and-split`

1. Split `plugins/bob-ledger-tools/src/249zf-track-card-host.js` before behavior
   changes. Extract cohesive host core/build, source/ownership, Reading, editor, and
   lifecycle pieces as needed, preserving script scope and existing mixin
   registration/export behavior. Register fragments in dependency order. Keep the
   behavior-only split reviewable and run the existing Track Card, property-card host,
   and build checks before advancing. Do not strengthen or weaken old behavior
   assertions in this initial split.
2. Replace the stub `realRun()` using the established lifecycle in
   `scripts/obsidian-album-ui-e2e.cjs` and its helpers: isolated fixture/profile, plugin
   build copying, owned process launch, CDP target selection verified against the
   fixture vault, trust-dialog handling, mode changes, screenshots, bounded waits, and
   cleanup in `finally`. Reuse small shared helpers or extract bounded runtime helpers;
   do not copy the entire 3,000-line album scenario.
3. Keep `scripts/obsidian-track-ui-e2e-lib.cjs` for pure fixtures and assertions.
   Generate real tracks with `bob albums sync`, and confirm their report with
   `bob albums list -f json`. Expand fixtures to include a `turn` choice in a
   multi-field zettel album, an intentionally empty track, a single-choice field, and
   authored quote content. Preserve the existing escaped/untitled fixtures. Create
   edited-header and edited-body variants only after generation, preserving their
   trailers so normal edit classification can be tested later.
4. Implement baseline runtime probes: the generated files and report are real, the
   plugin loads in the owned vault, both view orders can be opened, Source mode exposes
   the generated bytes, and passive view changes leave fixture Markdown unchanged.
   Configure inline titles and native Properties visible so subsequent tests can prove
   they are hidden by ownership rather than by user settings.
5. Provide explicit incremental suites (`baseline`, `mounts`, `ownership`) through the
   test runner's options or existing test structure. Add suites only as their phase
   implements them. Reports name the suite actually run. Baseline success never claims
   that Track Card ownership passed; no expected-failure suppression may convert a
   broken mount into a passing ownership probe. The final runner's default will execute
   every suite.
6. Resolve bob from `BOB_BIN` or the installed executable; an unset override is not a
   missing dependency. Pure self-tests run offline without being skipped. Integration
   `UNRUN:` is allowed only for a genuinely absent executable (bob, Obsidian, or xvfb).
   Invalid output, incompatible capabilities, launch failures, timeouts, and failed
   assertions are failures. Unit-test those distinctions and accept both generated
   callout shapes instead of requiring `Every` on the title.
7. Run a real baseline suite under `xvfb-run -a`, saving JSON and screenshots. Run the
   common tests, documentation check, and deployment.

Done when the split preserves behavior, the harness actually launches and drives
Obsidian against real generated pages, baseline assertions pass without `UNRUN:`, and
the report clearly limits its evidence to that suite.

## Phase `local-mounts`

1. Refactor `trackCardModel` in `249ze-track-card-model.js` to build identity from the
   canonical path, track frontmatter, stored header, and album metadata already cached
   by Obsidian. Pass settled metadata/vault context from `trackCardModelFor` as the
   Notebook model does. Wrong types and non-track paths still return null; missing
   reports, missing album entries, or absent `album_tracks_v1` do not. Canonical path
   identity must not be redirected by contradictory frontmatter. Contradictory evidence
   never authorizes hiding unrelated content.
2. Treat a capability-bearing matching report as an optional patch. With no valid patch,
   keep the local label, album link, field label and stored tally; use `unknown` state
   and no pill. Do not invent zero members or a `1 of 1` ring when data is unknown.
   Report-only state, ring positions, and Restore remain gated. Remove the hardcoded
   `💿` fallback. For `stale` and `missing`, remove the false operation labels until the
   outer `card-head` phase implements truthful status.
3. Add a track title recognizer with `requireHeading: false`, following
   `242w-plugin-record-title-recognizer.js`. Tracks have no generated H1. Do not match
   or hide the first record H2 or an arbitrary authored heading. Inline-title ownership
   goes through the shared kit. Keep walk absorption fail-open until the complete region
   validation in `header-ownership` can vouch for it.
4. Port the established title adoption/fallback lifecycle from
   `249i-plugin-notebook-card-host.js` and `249s-plugin-ref-note-card-host.js` into the
   split editor host. On slot/onMount, pass the **card itself**, current editor text,
   and a live current-path function to frontmatter ownership. Otherwise return a real
   `WidgetType`/Decoration at the frontmatter boundary, release native Properties
   ownership, and avoid duplicate cards during slot promotion/demotion. Defer updates
   that would dispatch during CodeMirror's own update cycle.
5. Add `trackCardEnsureSource(path)` using `propertyCardFootAdapterEnsureSource`, as in
   `249j-plugin-notebook-card-foot.js`: deduplicate `vault.cachedRead` flights, remember
   confirmed text, then refresh. Reading must start this without a previous editor visit
   and pass real source on both ownership paths. Cache invalidation handles modify,
   rename, delete, unload, and stale async completions; pending reads must not supersede
   newer editor text or re-own a different file. Native Properties stay visible while
   source or `props_v1` evidence is insufficient.
6. Remove the second `propertyCardCabinetsAssemble` invocation in
   `trackCardBuildMounted` so one stack and its keycaps survive. Add `track` to
   `240m-plugin-property-card-created.js`'s silent kinds. Add `scheduleTrackCardRefresh`
   to the capability-confirmed boot refresh hook in
   `240q-plugin-property-card-frontmatter-ownership.js`. Remove the broad track surface
   CSS that hides every `[!quote]` title; authored quotes keep their title.
7. Replace unit assertions that require a capability-gated null model or false
   refreshing labels. Test cold reports and later patches, missing entries, invalid
   path/type, source-read failures/races, the exact card ownership mount, widget
   fallback, slot promotion, disposal, and one assembled cabinet stack. Preserve
   existing navigation and edit-guard tests.
8. Extend the real harness with the `mounts` suite in both initial view orders,
   separately cold source and report caches, and report capability absence followed by
   arrival. Confirm one visible card, hidden inline title, native Properties hidden only
   after confirmed source plus `props_v1`, no `no created date`, no authored quote title
   loss, and a visible source/Properties fallback on forced mount failure. Verify Source
   mode and disable/re-enable cleanup.
9. Update `docs/track-card.md` for the identity and state behavior now implemented,
   after `/sase_memory_read` of `docs.md`. Run the common checks and deployment.

Done when cold Reading-first and Live-Preview-first both mount one card reliably,
frontmatter ownership uses current source and the whole card, and report arrival patches
the mounted view without a native-Properties flash or lost focus.

## Phase `header-ownership`

1. Add one pure track-region recognizer near the split ownership code. Starting after
   frontmatter and permitted blank lines, recognize the generated walk line made solely
   of wikilinks/separators, followed by the `[!track]` callout and its contiguous quote
   lines. Validate the generated tally, membership sentence, provenance sentence, and
   relevant local identity conservatively. Recognize both:

   ```text
   > [!track] {tally} Every {noun} in [[album|Album]]
   > whose {Field} {is|includes} {Label}{ending}
   > Generated by `bob albums sync` — edit the {plural}, not this page.
   ```

   ```text
   > [!track] {tally}
   > Every {noun} in [[album|Album]] whose {Field} {is|includes} {Label}{ending}
   > Generated by `bob albums sync` — edit the {plural}, not this page.
   ```

   Accept the writer's existing empty-track instruction, single-choice walk line, group
   tallies, and normal newline forms. Return exact line/offset bounds and a fingerprint
   from current source. Do not absorb a later callout in a record body, a fenced
   example, extra authored quote lines, malformed/ambiguous headers, or unrelated
   adjacent text. Do not require the whole-page digest to be valid: body edits with an
   intact generated header still absorb. Shape validation is not a claim to detect every
   possible edit that preserves the exact generated grammar.

2. Route both the host plan and the Live Preview StateField's revalidation through that
   recognizer. In particular, `240wg-plugin-cabinet-absorb-editor.js` currently invokes
   `propertyCardCatalogRegionForHide` independently. Introduce a narrow track-kind
   dispatch at the region-plan boundary, or a supported plan resolver used by both
   consumers. Do not loosen generic catalog row checks for other kinds. Preserve
   fingerprint and document-change revalidation, range/selection reveal behavior, and
   claim generation checks.
3. Hide the walk line and callout only after a connected card in that exact view has
   accepted ownership. Coordinate the title recognizer with the region plan so a
   malformed header cannot lose just its walk line through a second mechanism. In
   Reading, validate source-position correspondence before tagging exact DOM blocks;
   never hide an entire ancestor that contains record content. Key claims by the actual
   leaf/scope, not a shared Reading sentinel. Invalid plans must release previous valid
   claims immediately, including the current early-return case in
   `trackCardClaimRegion`.
4. Release claims on edited source, stale reads, wrong paths, failed/detached mounts,
   mode switch, disable/unload, and leaf disposal. Source, mobile, embeds, hover, and
   print/PDF contexts show stored Markdown and native Properties. A print stylesheet
   must restore hidden header nodes if necessary. Cold reports alone must not revoke
   confirmed local source ownership.
5. Add unit/integration coverage for both byte shapes, empty/grouped tracks, malformed
   and appended header text, body-only edits, stale fingerprints, same-path multiple
   leaves, mount failures, and teardown. Assert actual visible ranges/DOM and cleanup,
   including the editor StateField path; checking only a parser return object is
   insufficient. Existing non-track cabinet tests must remain green.
6. Finish the real `ownership` suite and make the default harness run all suites. Test
   both byte shapes and both view orders with cold caches. Check exactly one visible
   card and that native Properties, inline title, walk line, and callout are hidden
   before the first record H2. Determine visibility with computed style, ancestors, and
   geometry rather than requiring nodes to disappear from the DOM. Test an edited header
   remaining visible, an edited body with intact header absorbing, and unchanged
   underlying bytes while painting. Enable Vim and send real `]n` and `]N` keys,
   checking resulting file paths, including single-choice and empty cases. Confirm no
   `no created date`, Source restoration, denied contexts, and unload cleanup. Save
   screenshots of `turn` in both views and fallback cases, plus structured assertion
   results.
7. Finish `docs/track-card.md` with the local-first rule, ownership prerequisites,
   dual-format header absorption, full fail-open list, and reproducible harness
   invocation. Keep this page scoped to behavior already delivered; later phases update
   the visual design. Run the common checks and deployment.

Done when the complete real harness passes on athena without skips, and `turn` shows one
card with no duplicate native/header chrome above its first record.

## Validation, evidence, and landing

Use actual dependencies and the built plugin. Relevant focused checks include
`test-ledger-tools-track-card.cjs`, `test-ledger-tools-track-card-ux.cjs`,
`test-ledger-tools-property-card-frontmatter-ownership.cjs`, title adoption tests,
cabinet absorption tests, and `test-obsidian-track-ui-e2e.cjs`, followed by the
repository gates. Do not count the offline wrapper as real-Obsidian acceptance.

Invoke the final harness from the linked repository with a resolved real bob executable,
for example:

```sh
BOB_BIN="$(command -v bob)" xvfb-run -a node --experimental-websocket \
  scripts/obsidian-track-ui-e2e.cjs \
  -e /snap/obsidian/current/app/obsidian \
  -r /tmp/track-card-ownership-report.json \
  -o /tmp/track-card-ownership-shots
```

Use `/sase_monitor` for this long run. Persist passing/failing reports and selected
screenshots through audited SASE artifacts and record references on the current bead,
since `/tmp` is not durable evidence. The harness records the plugin source
revision/build identity, bob version, tested header shapes and suite, and each assertion
result. A final report must cover the final combined tree.

Each child phase closes only its own assigned bead after checking
`sase bead epic-symbols <its-id>`. Resolve its symbols or re-key them to a still-open
owning bead. Record discovered unrelated work only as
`PROPOSED FOLLOW-UP: <summary — evidence>` notes; create no task beads. If a gate fails
identically on the clean base, record the exact reproduction and any existing tracking
bead, then close the completed phase as instructed by the outer work prompt. A genuine
ownership acceptance failure remains in scope and must be fixed.

The **child epic's land agent** verifies all three phases and the full acceptance,
checks deployment and final docs, and prepares the closure evidence for the original
assigned phase. The user authorized this child epic's land agent to close `bob-cli-uc.2`
once its scope is complete. Immediately before that close, run
`sase bead epic-symbols bob-cli-uc.2` again (none existed at planning time), resolve any
remaining symbols, then use
`sase bead close bob-cli-uc.2 --note "<final verification and artifact references>"`
when descendant-close ordering permits. The child's own completion follows normal host
workflow. Child phase workers must not close ancestors. Never close the outer epic
`bob-cli-uc` or another outer phase. Leave visual-polish/glossary work and its final
decisions to their assigned outer phases.
