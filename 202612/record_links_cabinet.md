---
tier: tale
title: Record Links cabinet and Walk footer
goal:
  Complete bob-cli-wc.3 with a live derived record Links cabinet, Walk footer,
  configured threshold, docs, and authorized glossary corrections.
size: medium
proposed_by: bbugyi200.athena.bob-cli-wc.3
proposed_with: codex/gpt-6-astra
bead: bob-cli-wc.3
status: done
---

- **PARENT:**
  [202612/record_ref_plus_and_sections.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/record_ref_plus_and_sections.md)
- **BEAD:**
  [bob-cli-wc.3](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-wc/bob-cli-wc.3.md)
- **AGENTS:**
  - [bbugyi200.athena.bob-cli-wc.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wc.3.md)
- **COMMITS:**
  - [18a3f3d](https://github.com/bobs-org/bob-plugins/commit/18a3f3df21ccf6fefec17f6fa5f6726f24d9a2c2)
    — feat(record-links): derived Links cabinet and Walk footer on record cards

# Record Links cabinet, Walk footer, and personal threshold

## Outcome and scope

Complete phase `bob-cli-wc.3` of `bob-cli-wc`. Canonical record cards gain a derived
Links cabinet above Properties, with outgoing and incoming record links, private
hidden-row reveal, safe mention navigation, and lazy inbound snippets. The record footer
says `Walk`, and Bryan's config opens Links when its displayed row count is at most ten.
Finish by verifying and closing only `bob-cli-wc.3`.

This is one medium tale: the index, shared cabinet chrome, configuration, session state,
and keyboard ladder already exist. The remaining work is one provider and its
record-host integration, focused tests, two documentation pages, one config entry, and
two authorized glossary corrections. The phase has no earlier work notes or unfinished
implementation to split further.

The governing design is `plan:202612/record_ref_plus_and_sections.md`, especially its
Record Link contract and links-cabinet phase. `plan:202612/record_links.md` is its
design ancestor; the new plan's hidden-only/broken-only and cold-state corrections take
precedence. The accepted epic choices remain final: `record_sections=full`,
`plus_non_ref=prose`, `cross_album_ref=refuse`, `section_catalog=record_only`, and
`memory_record_capture=yes`. Capture and Mac implementation belongs to the other phases.

Use `/sase_repo` to open `bob-plugins` and `chezmoi`, then follow their `AGENTS.md`
files. All paths below are relative to the named repository. The primary `bob-cli`
checkout owns the memory updates.

## Verified starting point

- `bob-cli-wc.2` is closed. `bob-plugins` contains `dfd242eb` (Record Link index) and
  `54bf26bf` (grouped ordering and snippet underscore fix). Its completion note records
  focused tests, full `npm test`, docs checks, and deployment passing. Preserve that
  implementation; confirm these changes are present before coding against a refreshed
  checkout.
- `plugins/bob-ledger-tools/src/242ib-plugin-record-links-model.js` exposes
  `recordLinkIndexForPlugin`, `recordLinkIndexRead`, `recordLinkIndexSubscribe`,
  `recordLinkIndexReleasePlugin`, and `recordLinkIndexSnippet`; test exports live in
  `374k-exports-record-links.js`. Existing index fixtures and tests are in
  `scripts/test-ledger-tools-record-walk.cjs`.
- Read results are `{ state, out, in, broken, hiddenCount }`. Rows contain `path`,
  `title`, `statusEmoji`, `group`, `mutual`, `visibleCount`, `hiddenCount`,
  `newestDate`, `positions`, and `hiddenPositions`. Positions use zero-based `line` and
  `ch`; inbound positions refer to the source record. The index preserves bounded
  last-warm rows during cold windows and owns metadata/vault event listeners. It reads
  no bodies.
- There is no `links` cabinet kind/provider. The record foot already calls
  `propertyCardCabinetsAssemble`, but supplies neither a view nor a Reading scope. Its
  signatures currently carry only the Properties foot digest. Do not replace the working
  foot with another parallel stack.
- `240wo-plugin-cabinet-ladder.js` already chooses numbered extras instead of the
  compact details fold when extras exist. `240wn` accepts kinds from the registry,
  including future `links`; it already recognizes species `record`.
- The personal config's `cabinets:` block has `all`, `album`, and `track` entries, but
  no `record.links`. Chezmoi's `sase/sase.yml` already declares the after-commit hook
  `chezmoi update -a --force`.
- `sase bead epic-symbols bob-cli-wc.3` currently reports no entries. Recheck
  immediately before closure.

## Governing decisions

- `decisions:cabinets-absorb-catalogs-at-render-time`: use the standard stack without
  changing note bytes. This derived cabinet has no stored callout, absorption claim,
  Sync action, or section to hide.
- `decisions:album-tracks-are-stored-projections`: consume the index's canonical record
  membership; exclude track pages, nested files, and album indexes.
- `decisions:tree-notes-walk-sibling-rings`: preserve navigation and the rail below the
  cabinets. This phase changes the record footer label only.
- `decisions:card-editors-cover-authored-type-fields`: this adds no authored record
  field or editor operation; all cabinet state remains session-only.
- `decisions:bob-cli-releases-ride-a-daily-train`: no CLI release/version or
  `CHANGELOG.md` change is involved.

## Implementation

### 1. Derived provider and lifecycle

In `bob-plugins`, register
`links: { noun: "Links", role: "content", rank: 68, defaultOpen: false }` in
`240wa-plugin-cabinet-model.js`. Add focused provider/model and body fragments, for
example `241tg-plugin-cabinet-links.js` and a companion body fragment. Register them in
`src/fragments.json`, keep every fragment at or below 1000 lines, and add test exports
following `374k-exports-cabinet-prose.js`.

Model registration on `241tc-plugin-cabinet-prose.js`: `derived: true`, synchronous
`applies`, synchronous `paintKey`, and separately lazy `buildBody`. Register only for
canonical record hosts. Wire setup/teardown through `170-plugin-lifecycle.js`,
`170-plugin-lifecycle-teardown.js`, and `310-install-methods.js` as needed. Use the
shared per-plugin index rather than creating an index on every paint. Teardown releases
subscriptions, pending body work, the provider registration, and the owned index
controller.

Use one display projection for header counts, body rows, threshold count, and digest.
Deduplicate per neighbour per direction as the index already does; preserve its walk
order and groups. Visible lane counts exclude hidden-only neighbours; `×N` counts
visible mentions. Mutual neighbours remain one row in each lane. Hidden mentions and
broken targets have separate summary counts. The provider's `count` is the number of
displayed, deduplicated rows, not mention totals or the number of unique paths across
both lanes. It must agree with the body projection, including the session reveal choice.

Warm with no visible, hidden, or broken rows mounts nothing. Hidden-only and broken-only
results still mount a cabinet. A never-warm cold/unavailable host mounts nothing and is
never recorded as warm-empty. A previously warm mounted cabinet retains its rows during
a cold window with a quiet updating stamp. Do not invent a "No links" conclusion while
the state is unknown.

The paint key includes ordered row identity, title, status, group, mutual and mention
counts, date/positions, hidden/broken totals, warm-state indicator, reveal state, and a
content revision sufficient to invalidate changed snippets. Index notifications fire
even when a source sentence changes without changing links; do not let an unchanged
edge-only digest keep stale snippet text. Keep reads and repaint requests bounded and
coalesced.

### 2. Record card hosting and repaint

Extend `242kc-plugin-record-sheet-foot.js` and its Reading/Live Preview callers to pass
the actual view/scope/component through the existing stack assembly and mount registry.
Follow working shared adapter patterns in `240r-plugin-property-card-foot-adapter.js`
and `240wl-plugin-cabinet-stack.js`. Include the derived digest in both record signature
paths (`242i-plugin-record-sheet-model.js` and `242ia-plugin-record-sheet-identity.js`),
or incorporate it in their existing foot digest so both consume it.

Subscribe for each mounted record path even when it currently has no Links panel: this
is how a cold host or a warm-empty B gains its first inbound link when A changes. A
provider `onMounted` hook alone is insufficient for this case. Reconcile after stack
registration to avoid losing initial warm-up notifications. Release old subscriptions on
path changes, view teardown, replaced mounts, and plugin unload; do not accumulate one
subscription per repaint. Cover Reading and Live Preview, including multiple panes.

Links is the only numbered extra on a record: rung `1`, keycap `-1`, above Properties
`-0`. With Links mounted the details fold is not a ladder rung. Without Links the
existing details-only ladder and foot remain functional. Keep pick-preview copy,
screen-reader announcements, explicit session choices, and rail placement consistent
with the shared kit. Use `240wb`/`240wn` session state, so count changes do not fold an
open cabinet and attention chips never add an error-driven auto-open branch.

### 3. Body, snippets, and navigation

Use standard drawer-front/tray chrome and scoped styles in
`plugins/bob-ledger-tools/styles.css`.

- Header: `→ N · ← M`, optional `· K hidden`, and amber `⚠ N broken`. Lanes are labelled
  lists headed `LINKS TO · N` and `LINKED FROM · M`.
- Neighbour rows show status emoji, titled internal link, a group chip only for a
  different walk group, then `⇄`, `×N`, and the date for dated albums. Reuse existing
  internal-link binders for hover, Mod-click, and middle-click.
- Outgoing rows provide a labelled `↧` button to the first visible mention in the
  current record. Incoming rows provide a clickable muted snippet from their newest
  visible mention and jump to that source position. Use existing record source/open
  helpers, converting zero-based positions only at an API boundary that expects
  one-based lines.
- Broken targets render dotted with `· not in <Album>`. They have no action that can
  create a missing note. A safe source-mention jump may be offered.
- A session-only Show hidden control reveals hidden-only rows muted with an eye-slash.
  Mixed rows keep visible-only multiplicity. Show hidden changes presentation only;
  never write frontmatter or change the index's data. Hidden source text is never a
  snippet, including hidden descendants inside an otherwise visible bullet. A
  hidden-only row has no snippet read.

Read inbound source text with `vault.cachedRead` only after opening the cabinet. Reuse
`recordLinkIndexSnippet` for stripping/clamping, while selecting the newest visible
mention from the source's dated note bullets; use a deterministic source-order fallback
for undated mentions. The current index date derives from source frontmatter, so do not
assume it selects the newest dated bullet. Add a small pure helper or narrowly extend
the existing helper where needed; keep body reads out of the index and out of
`applies`/`paintKey`. Filter hidden subtree text before snippet extraction, preserving
source positions. Reserve snippet line height before filling it.

Bound and deduplicate pending reads by source revision. Guard async results against
closure, navigation, detach, content replacement, and unload so late reads cannot paint
a different record or restore stale text. Provide a quiet read-failure fallback without
dropping valid neighbour links.

Rows and controls have visible keyboard focus and targets at least 32px. Accessible
names say direction and action in words. Below 28rem hide/clamp snippets and group chips
first. Respect reduced motion and forced colors.

### 4. Footer, docs, config, and memory

In `124-links-walker-footer.js`, make record status text `Walk N/M` and `Walk ⟳`; update
its tooltip and accessible copy too. Preserve `Links` on other note types and preserve
all destinations, sync behavior, and counts. Audit composed footer strings as well as
`linksWalkerFooterRecordWalk`, including the fallback predicate that currently compares
against `"Links"`.

Update `bob-plugins/docs/record-card.md` with the Links cabinet, reveal and jump
behavior, ladder, threshold semantics, and the `Walk` label. Link to the existing
bob-cli Record links contract (`docs/records.md#record-links`) using the mounted-docs
link convention. Update `docs/cabinets.md` kinds/order and count tables, key lists, and
record details-fold description. Links occupies rank 68, and its count-table description
is "Displayed rows (deduped, both lanes)". The `record` card-type key already exists;
add `links` as a cabinet kind and illustrate `cabinets.record.links`.

In chezmoi's `home/dot_config/bob/config.yml`, add under `cabinets:`:

```yaml
record:
  links: { open_up_to: 10 } # counts displayed, deduplicated rows
```

Validate the parsed config with the plugin loader and leave other defaults intact.
Include chezmoi in the final declaration; its existing commit hook runs the required
`chezmoi update -a --force` after the commit. Verify the hook is still configured rather
than applying a stale primary checkout.

The epic's accepted `memory_record_capture=yes` already authorizes these two changes; do
not re-ask the inherited decision. Use `/sase_memory_write` and audited reads before
editing:

- `sase/memory/glossary/record-card.md`: replace the false `-1 toggles Records`
  statement with Links on linked records, describe the no-extra details fallback, and
  add the derived cabinet and `Walk N/M` footer.
- `sase/memory/glossary/cabinet.md`: add Links on Record Cards, its derived no-callout
  behavior, and hidden/broken/cold handling. Preserve generic session and ladder rules.

Run `sase memory init` after those corrections. Other glossary and decision changes
remain owned by their respective epic phases.

## Verification and delivery

Run `npm ci` in bob-plugins before tests after checkout. Add focused tests using the
existing Obsidian stubs, index fixtures, and cabinet DOM harnesses; register new suites
in `package.json` if needed. Test observable behavior:

1. Provider species gating, ordered summary/count/digest, mutual/deduplicated rows,
   visible-plus-hidden mentions, hidden-only and broken-only mounting, empty warm vs
   never-warm cold, and last-warm preservation.
2. Threshold boundaries 10/11, zero and unknown counts, explicit toggle precedence,
   count-change latching, reveal persistence across repaint, and broken attention
   without a special auto-open path.
3. Reading and Live Preview with/without Links: `-1`, `-0`, `--`, pick preview,
   screen-reader text, rail position, and unaffected details-only records.
4. A mounted warm-empty B gains an inbound link when A changes; an existing link changes
   multiplicity; a same-position source-text edit updates the snippet; cold-to-warm,
   rename/delete, view switches, and unload release subscriptions and prevent stale
   async paints.
5. Closed cabinets perform zero snippet body reads. Open ones deduplicate source reads,
   choose the newest visible dated mention, strip stamps and Markdown, preserve
   underscores, and exclude every hidden subtree. Test late reads after close/path
   switch, and read failures.
6. Hover/normal/modified/middle-click actions, accurate source-position jumps, and
   broken targets never creating notes. Footer tests assert records say Walk and
   non-records keep Links.

Run `npm run build`, the focused suites, `npm test`, `npm run validate`, and
`npm run docs:check`. `npm test` already runs `test:perf`; record that result instead of
repeating the unchanged perf suite. Existing cabinet performance guards are included in
the unit list; extend coverage for no closed body reads and bounded repaint/read work.
Run bob-cli `just docs-check` for mounted docs and the relevant memory verification
after regeneration. If a check is long, stage it through `/sase_monitor` rather than
ending with a live process.

Build generated entrypoints from fragments; never edit `main.js` by hand. Deploy using
`bob plugins sync --repo <opened-plugin-repo> --no-pull` after verification. Follow
`docs/develop/deployment.md` for a protected deploy refusal: fetch and reconcile
already-landed builds, without forcing an overwrite. Treat successful sync as required
delivery evidence.

If Obsidian is reachable, inspect Reading and Live Preview at wide/narrow widths, with
keyboard focus, reduced motion, and forced colors. On the known zettels, verify
`plan_mode_is_a_gate` opens with `← 8` and snippets, while `sase_is_a_meta_harness`
starts closed with `→ 6 · ← 10`, or explain changed live counts from current data.
Verify no walk-line occurrences, track pages, album indexes, or self-links leak into
rows; an authored body link to a walk neighbour still counts. If the live pass is
unavailable, state that explicitly.

Record genuinely separate findings only with
`sase bead note bob-cli-wc.3 'PROPOSED FOLLOW-UP: ...'`. Do not create beads. For
unrelated check failures, reproduce on the clean base and record the identical failure
and any existing tracking ID; such failures do not keep this phase open. Before closing,
rerun `sase bead epic-symbols bob-cli-wc.3` and resolve any entries or re-key them to a
still-open phase/parent. Close only `bob-cli-wc.3` with a note naming verification and
deployment evidence. Never close `bob-cli-wc` or any ancestor plan bead. Finish through
`/sase_final`, declaring the changes in every modified repository.
