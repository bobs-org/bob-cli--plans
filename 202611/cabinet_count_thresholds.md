---
tier: epic
title: Cabinet count thresholds and a child-Prose cabinet
goal: "Each property-card cabinet can start open based on how many items it holds, using
  `{ open_up_to: N }` rules in Bob's config.yml. The rule is decided once per session,
  so a cabinet never snaps shut while it is being read. Bryan's chezmoi config ships
  considered defaults. Area, project, and prose cards gain a derived Prose cabinet that
  lists their direct child prose notes.

  "
decisions:
  records_threshold:
    ask: Which open threshold should the Records cabinet get in the chezmoi config?
    choices:
      five:
        "open_up_to: 5; no album opens today (smallest holds 12), future tiny albums
        open"
      twelve:
        "open_up_to: 12; movies (12 records) opens, matching the record group-fold
        constant"
    default: five
    why: Keeps Records folded as Bryan left it, and the 23-106 record walls stay shut
    answer: five
  memory_glossary:
    ask:
      Update the cabinet, area-card, project-card, and prose-card glossary strands for
      thresholds and Prose?
    memory:
      - glossary:cabinet
      - glossary:area-card
      - glossary:project-card
      - glossary:prose-card
    corrects:
      Above it come content cabinets (Areas, Projects, Notebooks, and Albums on an
      [[area-card]] or [[project-card]], Records on an [[album-card]], Outline on a
      prose card)
    default: true
    answer: true
  memory_decision_record:
    ask:
      Add a decision record saying count thresholds latch once per session and derived
      cabinets hide nothing?
    memory:
      - decisions
    default: false
    answer: false
phases:
  - id: counts
    title: Trustworthy cabinet counts and the applied.count contract
    depends_on: []
    size: medium
    description:
      "counts: first make the bob-plugins cabinet suite green by fixing bob-cli-rq's
      stale assertion. Then the stored host-catalog counter stops counting 🧩
      owner-group bullets and stops calling Closed projects nested. The Projects header
      leads with the open count. Every content provider returns `count`, the number its
      closed header leads with, and Records parses its count from the `[!records]` head."
  - id: thresholds
    title: open_up_to grammar and the per-session default latch
    depends_on:
      - counts
    size: medium
    description:
      "thresholds: the `cabinets:` loader parses `{ open_up_to: N }` into tagged rule
      descriptors and evaluates only the most-specific matching rule against the painted
      count. A latch keyed by config fingerprint keeps an automatic default stable for
      the whole session. Count is passed at both IsOpen sites. Covers the boundary,
      precedence, and latch tests, the cabinets.md grammar docs, and the bob-cli
      configuration reference row."
  - id: prose_cabinet
    title: Outline router fix and the derived Prose cabinet
    depends_on:
      - thresholds
    size: medium
    description:
      "prose_cabinet: fixes the semantic toggle so Outline routes to its delegated prose
      fold. Adds a rank-45 `prose` cabinet kind and a read-only navGroupsTree child
      accessor with a built notification. Adds a passive provider that lists direct
      child prose notes on area, project, and prose cards and repaints affected cards
      when parents change. Also covers its tests and the plugin docs for the new `_`
      behavior."
  - id: rollout
    title: Chezmoi defaults, real-Obsidian acceptance, and memory
    depends_on:
      - prose_cabinet
    size: medium
    description:
      "rollout: writes the considered `cabinets:` block to the chezmoi bob config and
      applies it. Checks that bob-cli still loads the config. Extends the real-Obsidian
      cabinets e2e and reviews screenshots of the named vault notes. Applies only the
      accepted memory decisions, then regenerates the bob-cli glossary and decisions
      docs and deploys the plugins."
proposed_by: bbugyi200.athena.1hs
proposed_with: claude/opus
decided_by: reviewer
decided_via: telegram
create_time: 2026-11-29 06:21:00
status: wip
---

- **PROMPT:**
  [prompts/202611/cabinet_count_thresholds.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202611/cabinet_count_thresholds.md)

# Plan: Cabinet count thresholds and a child-Prose cabinet

## Context

Bryan wants each cabinet's default expansion to depend on how many items it holds. For
example, Notebooks should start open iff it holds 1 to 5 notebooks. He also wants
considered defaults in his chezmoi config and a new cabinet that lists prose notes whose
parent is the current file. He accepted every requirement in the consolidated research
report
`research:202611/cabinet_thresholds_and_prose_children/cabinet_thresholds_and_prose_children.md`.
Read it with `sase artifact read`; its per-cabinet count table, latch rationale, and
pre-existing-bug list are the detailed spec behind this plan. The one exception is
memory edits, which happen only under the memory decisions below.

Governing decisions (read with `sase memory read decisions:<keyword>`):

- `decisions:cabinets-absorb-catalogs-at-render-time`: stored callouts stay
  byte-for-byte bob's, and nothing hides without a working cabinet. The Prose cabinet
  absorbs no catalog and hides nothing, so this decision is satisfied without being
  edited.
- `decisions:prose-notes-are-owned-prose`: never write machine-owned bytes into a prose
  note. That rules out a stored `## Prose` catalog; the cabinet is derived at render
  time.
- `decisions:tree-notes-walk-sibling-rings`: the navGroupsTree rings are the derived,
  never-written parent/child index the Prose cabinet reads.
- `decisions:bob-cli-releases-ride-a-daily-train`: bob-cli changes here are docs only.
  Do not edit Rust, the `Cargo.toml` version, or `CHANGELOG.md`. No CLI or JSON contract
  changes, so no `!`.
- `decisions:mac-capture-is-a-thin-client`: no Mac Capture impact.

### Repositories and hygiene

- **bob-plugins** (linked repo; open it with `/sase_repo` and read its `AGENTS.md`). All
  code is in `plugins/bob-ledger-tools/src/` fragments. Rebuild with `npm run build` and
  never hand-edit `main.js`. Each hand-edited fragment stays at or under 1000 lines. Add
  new fragments to `src/fragments.json` in source order. Bump the plugin version as
  recent commits do (for example `15c2410d` bumped
  `plugins/bob-ledger-tools/manifest.json`). Gate on `npm test` and
  `npm run docs:check`. Deploy with `bob plugins sync`, following its refusal protocol:
  never pass `-F` on your own.
- **chezmoi** (linked repo; open with `/sase_repo`, read its `AGENTS.md`, and follow its
  apply-after-commit rule). The file is `home/dot_config/bob/config.yml`; the current
  block is `cabinets: { album: { schema: open } }`.
- **bob-cli** (this repo): docs only. `docs/reference/plugins/*` is a gitignored copy of
  bob-plugins docs, so never edit it here. Gate on `just docs-check`.
- Invariants for every phase: painting, counting, latching, and toggling never write the
  vault, never spawn `bob`, and never build a provider body just to decide a default.
  Built-in plugin defaults stay closed, so hosts without the config, mobile, and broken
  configs behave exactly as today.

## Shared contract

### Grammar

A `cabinets.<type>.<cabinet>` value is `open`, `closed`, or a mapping with exactly one
key, `open_up_to`, whose value is a nonnegative YAML integer.

```yaml
cabinets:
  all:
    notebooks: { open_up_to: 5 } # open iff 1 <= header count <= 5
  album:
    schema: open # scalars keep their exact meaning
```

- Any other value drops that one entry with the existing once-per-fingerprint warning.
  That includes floats, negatives, quoted strings such as `"5"`, unknown or extra keys,
  operator strings, and bare integers. Other entries keep working.
- Semantics: a cabinet opens iff its count is a known integer and `1 <= count <= N`.
  Zero never opens, and `open_up_to: 0` means never auto-open. An unknown (`null`) count
  resolves closed.
- Precedence is unchanged: (type, cabinet), then (type, `all`), then (`all`, cabinet),
  then (`all`, `all`), then built-in closed. Precedence picks the winning rule before it
  is evaluated, and **a matched rule is final**. A failing `album.records` threshold
  stays closed even if `all.records: open` exists.
- The grammar is accepted for every kind. In v1, only the collection cabinets are
  evaluated with counts: areas, projects, notebooks, albums, records, and prose.
  Fold-owned or foot-owned kinds (outline, schema, setup, properties) pass no count, so
  a threshold on them resolves closed. Document this explicitly.
- Problems never open a cabinet, and a session toggle always wins. Both are unchanged.

### When the rule is evaluated (latch)

An automatic default must not snap a cabinet shut under the reader when a sixth notebook
arrives mid-session. Resolution order in `propertyCardCabinetIsOpen`:

1. An explicit session choice (the existing manual map) wins.
2. Otherwise, reuse a latch for `(path, kind)` if its config fingerprint matches the
   current one.
3. Otherwise resolve the winning rule. Scalars and the built-in closed are
   count-independent and need no latch. A threshold with a known count latches
   `1 <= count <= N`. A threshold with an unknown count returns closed and **does not
   latch**, so the first warm paint can still resolve it.

The latch map is separate from the manual-choice map and never seeds it. Its fingerprint
is the loader's config stat key, so editing config.yml re-resolves every untouched
cabinet on its next paint, as the docs already promise. Latches are carried on rename,
pruned on delete, and cleared on plugin release and test reset, like the manual map. The
latch key is never derived from the count. Counts belong in provider paint keys.

### What each cabinet counts

The threshold compares the number the closed header leads with, so the header always
explains the state. Summary and count come from one source snapshot per paint. Never mix
stored and report sources, never parse localized strings, and never inspect DOM.

| Cabinet                               | `count`                                                                       |
| ------------------------------------- | ----------------------------------------------------------------------------- |
| Areas                                 | rows listed, direct + nested (stored `[!areas]` bytes, else report rows)      |
| Projects                              | open rows only (outside the Closed fold), direct + nested                     |
| Notebooks / Albums                    | member rows, direct + nested, excluding 🧩 owner-group bullets                |
| Records                               | leading integer of the stored `[!records]` head, else its `[[…]]` record rows |
| Prose (new)                           | direct child prose notes (navGroupsTree ring length)                          |
| Outline / Schema / Setup / Properties | `null` in v1                                                                  |

## Phase counts: trustworthy counts and `applied.count`

1. **Green the suite first (bob-cli-rq).**
   `scripts/test-ledger-tools-cabinets-chrome.cjs` ("album Schema is closed when healthy
   and still resurfaces on problems") still fails on master. Under the current contract,
   problems never open a cabinet, so update the assertion: Schema stays closed and the
   problem surfaces in the closed header's chip, summary, and Sync action. Then add a
   `sase bead note` on bob-cli-rq naming the fix, so its owner can close it.
2. **Stored counter (`241al`, `propertyCardCabinetHostSourceCounts`).** Make it
   kind-aware and return `{ direct, nested, closed }`.
   - Skip 🧩 owner-group bullets, mirroring the painters (`241ad`, `241p`).
   - For `projects`, a top-level `- **Closed**` bullet starts the closed section, and
     every row under it counts as `closed`, never `nested`. Today `bob.md` reads "8
     projects · 4 nested" and `sase.md` reads "61 projects · 38 nested".
3. **Projects header** leads with the open count, for example `4 open · 4 closed`. Add
   ` · K nested` only for nested _open_ rows; the open total includes them. `sase.md`
   becomes `23 open · 38 closed`, and a 0-open host becomes `0 open · 1 closed`. The
   report path uses `projectsCardPartition`'s open/closed lengths. Leave the report
   tally meta (`N open · M blocked · K closed`) as it is. Areas, Notebooks, and Albums
   keep their `N <noun>s · K nested` shape, with corrected numbers.
4. **`applied.count`.** `propertyCardCabinetHostApply` returns `count` (integer or
   `null`), taken from the same `counts` object the summary used. Records (`241tb`,
   `cabinetRecordsAppliesFor`) returns `count` as in the table above. Its head title
   comes from `cabinetRecordsHeadTitle`, for example `106 restaurants · 🔖 12 to try`
   gives 106. Document `count` in the provider contract comment in `240wc`.
5. **Tests**: add unit coverage in `test-ledger-tools-cabinet-host-catalogs.cjs` and
   `test-ledger-tools-cabinets-records.cjs`, using fixtures shaped like the vault:
   - a `dev.md`-shaped notebooks region with 🧩 groups and nested rows
   - `bob.md` (4 open plus a Closed section of 4)
   - `sase.md`-scale open/closed partitions and a 0-open/1-closed host
   - a records head with and without a leading integer
   - the report-only fallback
6. Update any plugin doc that shows the old Projects header shape (grep `docs/` for
   `projects ·` and `nested`). Build, bump, `npm test`, `npm run docs:check`, and
   `bob plugins sync`.

## Phase thresholds: grammar and latch

1. **Loader (`240wn`).**
   - Normalize each value into a frozen descriptor: `{ type: "fixed", open }` or
     `{ type: "upTo", max }`, per the grammar above. Keep the per-entry warning
     behavior.
   - Expose the snapshot's `fingerprint`: the stat cache key, or the config path when
     stat is unavailable.
   - Add `propertyCardCabinetConfiguredRule(species, kind, options)`, which returns the
     winning descriptor (or `null`) under the unchanged precedence.
   - Rewrite `propertyCardCabinetConfiguredOpen(species, kind, options)` to evaluate
     that rule against `options.count`.
2. **Model and state (`240wa`, `240wb`).**
   - `propertyCardCabinetDefaultOpen(kind, options)` forwards `count`.
   - Add the latch map and the resolution order above to `propertyCardCabinetIsOpen`.
   - Extend `propertyCardCabinetRenamePath`, `propertyCardCabinetReleasePath`,
     `propertyCardCabinetStateReleasePlugin`, and
     `propertyCardCabinetStateResetForTests` to carry, prune, and clear latches.
3. **Stack (`240wl`, `propertyCardCabinetBuildProviderPanel`).** Pass
   `count: applied.count` to both `propertyCardCabinetIsOpen` calls: the initial open
   state and the `onToggle` previous-state read. Grep every other `IsOpen` and
   `DefaultOpen` caller, and pass a count wherever an `applied` object is in hand. Fold
   owners (`241v`, `248c`, `249n`, `240p`) stay count-free in v1.
4. **Exports**: export the new rule accessor beside the existing cabinet exports
   (`374k`) if tests or other plugins need it.
5. **Tests** (`test-ledger-tools-cabinet-defaults.cjs` plus a state or stack suite):
   - inclusive boundaries at counts 0, 1, N, and N+1, plus `open_up_to: 0`
   - unknown then known count, with no latch from the unknown paint
   - each invalid value warns and drops only its own entry
   - every precedence rung, and a matched threshold that never falls through to a
     broader `open`
   - manual choice beats the latch, and the latch beats the rule
   - a count change alone never re-folds; a config stat change re-resolves
   - rename carries the latch, delete prunes it, release clears it
   - a threshold on outline, schema, setup, or properties resolves closed
   - mobile, missing, and broken configs resolve closed
6. **Docs.**
   - bob-plugins `docs/cabinets.md`, "Defaults" and "Configuring defaults": add the
     grammar, the per-kind count table, the latch semantics ("the rule decides a
     cabinet's first paint each session; it does not re-fold an open cabinet when the
     count later changes"), and a warning never to set
     `all: { all: { open_up_to: … } }`, because it would pry open Properties and short
     Outlines. Also add the v1 note that fold-owned kinds ignore thresholds.
   - bob-cli `docs/reference/configuration.md`, `cabinets` row: the type becomes `open`,
     `closed`, or `{ open_up_to: N }`, and the CLI still ignores the block. Add a short
     example.
   - Run `just docs-check` in bob-cli. Then build, bump, `npm test`,
     `npm run docs:check`, and `bob plugins sync`.

## Phase prose_cabinet: Outline routing and the Prose cabinet

1. **Fix Outline's semantic toggle (`240we`) first.** `propertyCardCabinetToggle` sends
   content-role kinds to a registered provider, but `outline` is content-role, has no
   provider, and is a delegated fold (`PROPERTY_CARD_CABINET_FOLD_KINDS.prose`). The
   delegated-fold branch is gated on `role === "config"`, so the toggle returns false.
   Route any kind that is a delegated fold value through its fold registration, whatever
   its role, before the provider check. Add a keys test
   (`test-ledger-tools-cabinets-keys.cjs`) covering:
   - `propertyCardCabinetToggle(view, "outline")` toggles the prose fold
   - `_` with Outline as the only extra toggles it
   - on a prose card with Prose and Outline, `_` arms the pick, `1` or `__` toggles
     Outline, and `2` toggles Prose
2. **Kind.** Add
   `prose: { noun: "Prose", role: "content", rank: 45, defaultOpen: false }` to
   `PROPERTY_CARD_CABINET_KINDS`. That puts it after Albums (40) and before Records (50)
   and Outline (60), so `__` stays Outline on prose cards.
   - Keep the cabinet kind `prose` distinct from the species-keyed fold key `prose`.
     `propertyCardCabinetKindForFold("prose")` must still return `outline`, and no code
     may treat `data-cabinet-kind="prose"` and `data-card-fold="prose"` interchangeably.
   - The loader picks up the new kind automatically. Document that
     `cabinets.prose.prose` means "the Prose cabinet on prose cards".
3. **Tree accessor (`296i`).** Add two read-only methods. Both are synchronous, never
   throw, never write, and never spawn.
   - `navGroupsTreeChildrenOf(kind, parentPath)`: if `navGroupsTreeTablesFresh()` is
     false, call `navGroupsTreeScheduleWarm()` and return `null`. Otherwise return a
     frozen snapshot of the `navGroupsTreeRingKey(kind, null, parentPath)` ring as
     `{ path, label }` rows, or `[]`. Reuse the index's parent resolution, exclusions
     (`done/`, `_templates/`), legacy `[[article]]` classification, list-parent and
     cycle rejection, and ring order. Do not build a second resolver.
   - `navGroupsTreeOnBuilt(listener)`: fires after `navGroupsTreeEnsureBuilt` actually
     rebuilds. The existing `navGroupsTreeOnChange` fires on the generation bump, before
     the tables are rebuilt.
4. **Provider.** Create a new fragment, for example `241tc-plugin-cabinet-prose.js`,
   listed after `241tb` in `fragments.json`. Register it the way
   `cabinetRecordsRegisterProvider` is, and export it like `374k`.
   - `applies(context)`: return `null` unless the species is `area`, `project`, or
     `prose` and a path is present. Read
     `plugin.navGroupsTreeChildrenOf("prose", path)`. A cold index (`null`) or an empty
     ring returns `null`: no cabinet, no flash, nothing latched. Otherwise return
     `{ summary: "1 prose note" | "N prose notes", count: N }` and remember the child
     digest painted for that path.
   - `paintKey(path)` includes the child digest, so a changed membership rebuilds the
     body.
   - `buildBody` renders one row per child from the same snapshot. The label follows the
     prose card's rule (`title:`, else the first alias, else the stem); reuse the ring
     label if it already follows that rule. Add an optional one-line `summary:` dek from
     the metadata cache. Use plain text nodes, internal links with hover preview, and
     click or Mod-click open, reusing the helpers existing catalog bodies use. No
     per-paint computed chips. A stale async build must never attach after a note
     switch.
   - Subscribe once at registration and release on plugin unload.
     `navGroupsTreeOnChange` schedules a warm. `navGroupsTreeOnBuilt` walks registered
     cabinet mounts on eligible hosts and calls `propertyCardCabinetRequestRepaint`
     wherever the current child digest differs from the last painted one (treat an
     unpainted or cold host as empty). Creating, renaming, or reparenting a prose note
     therefore repaints both the old and the new parent cards, and a cold first paint
     gains its cabinet once the index warms.
   - No absorption claim, no Sync action, nothing hidden. Extracted children's authored
     stubs in the parent stay visible and untouched.
5. **Tests** (new `scripts/test-ledger-tools-cabinets-prose.cjs`, added to `test:unit`):
   - direct children only, never grandchildren
   - legacy `[[article]]` children
   - duplicate basenames
   - missing, list, self, and cyclic parents
   - excluded `done/` and `_templates/`
   - ring order
   - empty ring and cold index give no cabinet, then the cabinet mounts after warm
   - reparenting repaints both parent cards
   - species gating (no cabinet on notebook, ref, or day cards)
   - `count` feeds the latch, so `open_up_to: 5` opens a card with 1 to 5 children and
     stays open after a sixth arrives
6. **Docs (bob-plugins).**
   - `docs/cabinets.md`: add Prose to "Kinds and order". In "Absorption and fail-open",
     state next to the absorb rule that Prose is a derived cabinet with no stored
     catalog, so nobody later "fixes" it with a generated one.
   - `docs/area-and-project-cards.md`, "Child catalog cabinets": add Prose.
   - `docs/prose-card.md`, "Keys": with child prose notes, `_` arms the numbered pick
     and `__` is still Outline.
   - Document the `_` change on leaf-project cards that previously had no extras: `_`
     now toggles Prose when children exist.
   - Then build, bump, `npm test`, `npm run docs:check`, and `bob plugins sync`.

## Phase rollout: defaults, acceptance, memory

1. **Chezmoi defaults.** Replace the block and its comment in
   `home/dot_config/bob/config.yml`:

   ```yaml
   # Property-card cabinets (bob-ledger-tools; "Defaults" in bob-plugins
   # docs/cabinets.md). Cabinets start closed; a manual toggle always wins for
   # the session. `{ open_up_to: N }` opens a cabinet on its first paint in a
   # session iff its header count is 1..N, and the choice holds for that session.
   # Unknown counts stay closed. The most specific entry wins, and a matched rule
   # is final. Never use `all: { all: ... }`. bob-cli ignores this block.
   cabinets:
     all:
       areas: { open_up_to: 5 }
       projects: { open_up_to: 5 } # counts open projects; the Closed fold is excluded
       notebooks: { open_up_to: 5 }
       albums: { open_up_to: 5 }
       prose: { open_up_to: 5 }
       records: { open_up_to: 5 }
     album:
       schema: open # Bryan's existing choice, unchanged
   ```

   > [!decision] records_threshold = five `records: { open_up_to: 5 }` opens no album
   > today; the smallest holds 12.

   > [!decision] records_threshold = twelve Write `records: { open_up_to: 12 }` with the
   > comment "matches the record group-fold constant; opens movies (12)". Acceptance
   > then expects `movies.md` Records open and `eat.md` (106) closed.

   Why these defaults: the vault is bimodal. Most hosts hold 1 to 5 children, nothing
   holds 6 to 8 on the cabinets that matter, and the hubs start at 18. Any threshold
   from 4 to 7 behaves the same, and 5 matches Bryan's example and the
   `plan.max_ready_per_note` default. Outline, Setup, and Properties stay closed by
   omission; a blanket threshold would open Properties on most cards. The worst case is
   `love.md`, with Areas 5 and Notebooks 4 open (about a third of a laptop viewport).
   Follow the chezmoi apply-after-commit rule. Then confirm bob-cli still loads the
   config by running one config-reading command (for example `bob ready`) and checking
   that it reports no config error.

2. **Real-Obsidian acceptance.** Extend `scripts/obsidian-cabinets-e2e.cjs`
   (`npm run test:e2e:cabinets`). Run it as `docs/develop/validation.md` prescribes: on
   athena's Obsidian against a clean vault copy, with a config holding the block above.
   Never touch the live vault. Assert and screenshot:
   - `love.md`: Areas and Notebooks open
   - `dev.md`: 18 notebooks folded; Projects and Albums open
   - `sase.md`: the corrected `23 open · 38 closed` header, folded, with its notebook
     open
   - `bob.md`: Projects open, with the Closed fold collapsed
   - `sase_blog.md`: Prose open with `sase_blog_contents`
   - `movies.md` and `eat.md`: the Records policy chosen above
   - `sase_blog_contents.md`: `_` arms the pick and `__` toggles Outline
   - latch: add a sixth notebook to a 5-notebook host mid-session; it stays open, and a
     plugin reload starts it closed
   - a config edit re-resolves an untouched cabinet

   Inspect every PNG and the report. `--self-test` is not acceptance.

3. **Memory** (only what the decisions below accept). Edit the canonical `sase/memory/`
   strands in bob-cli and author `[[…]]` links, then run `sase memory init`. Then run
   `just docs-gen` to regenerate `docs/reference/glossary.md` and
   `docs/develop/decisions.md`, and `just docs-check`. For each decision that is off,
   record a `PROPOSED FOLLOW-UP:` note on this phase's bead instead of editing.

   > [!decision] memory_glossary Correct four glossary strands. Each is currently made
   > false by this work:
   >
   > - `glossary:cabinet`: add Prose to the content-cabinet list (direct child prose
   >   notes on area, project, and prose cards, derived from `parent:` keys; it stands
   >   in for no callout and hides nothing). Reword the starting-open sentence: a
   >   cabinet starts closed unless the `cabinets:` block opens it for that card type,
   >   outright or when its header count is within `open_up_to`, decided once per
   >   session.
   > - `glossary:area-card` and `glossary:project-card`: the child cabinets become
   >   Areas, Projects, Notebooks, Albums, and Prose. Each starts closed unless Bob's
   >   `cabinets:` config opens it. This replaces "each starting closed".
   > - `glossary:prose-card`: when the card has child prose notes, `_` arms the numbered
   >   pick and `__` is still Outline. This replaces "`_` or a `to write` chip opens a
   >   bounded outline".

   > [!decision] memory_decision_record Add one decisions strand, for example
   > `cabinet-counts-latch-per-session`. Count thresholds decide first paint and latch
   > per `(path, kind)` per session, keyed by config fingerprint. Derived cabinets
   > absorb nothing and hide nothing. Cite the research report and the phase commits,
   > and link to `decisions:cabinets-absorb-catalogs-at-render-time` without editing it.

4. Run a final `bob plugins sync` and confirm the deployed bob-ledger-tools version
   matches the last phase's build.

## Out of scope

- A stored `## Prose` catalog, `bob prose sync`, or any bob-cli Rust change.
- Prose cabinets on notebook, ref, record, period, or intention cards. Those feet do not
  thread the provider context yet, so this is a follow-up.
- Thresholds evaluated for Outline, Schema, Setup, or Properties. This also defers
  fold-owner count plumbing and its first-press toggle fix.
- `min` bounds, operator strings, cross-cabinet row budgets, per-note overrides,
  cross-session persistence, and a cabinet-key alias `articles`.
- bob-cli-rj (bare "Records · Records" head) and bob-cli-ri (catalog services spawn
  `bob … list` per file-open). They are adjacent but not blocking.
