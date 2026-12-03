---
tier: epic
title: 'Areas re-root: the six top-level areas hang from root.md'
goal: 'The six top-level areas (body, cash, dev, gtd, job, love) take parent "[[root]]".
  root.md, found by its exact path, becomes the area-graph sentinel and hosts the
  bob-owned ## Areas catalog. The Root Card''s Areas cabinet goes live, and area.md
  becomes a pure type note. Hues, Ready caps, root-parent attribution, @routes, and
  Stats roots do not change.

  '
decisions:
  areas_root_record:
    ask: Record decisions:areas-hang-from-the-vault-root and mark the theme-hue record
      as partly superseded by it?
    memory:
    - decisions:areas-hang-from-the-vault-root
    - decisions:theme-hue-is-config-pin-exempt-area-hash
    corrects: a key equal to a top-level area note's stem (parent `[[area]]`) wears
      that area's resolved hue
    default: true
    answer: true
  glossary_updates:
    ask: Fix glossary:area-note for the [[root]] parent and note the live Areas cabinet
      in glossary:root-card?
    memory:
    - glossary:area-note
    - glossary:root-card
    corrects: Its `parent` names the area it sits under (`"[[area]]"` for a top-level
      area)
    default: true
    answer: true
phases:
- id: cli-sentinel
  title: bob-cli roots the area graph at root.md
  depends_on: []
  size: medium
  description: 'cli-sentinel: make exact root.md the area-graph sentinel and catalog
    host, accept legacy [[area]] top-level parents for one train with a soft area_parent_legacy_root
    finding, move the theme-hue top-level rule, keep the vault root out of breadcrumbs,
    add the areas-vault-root host probe, and update docs and tests (a ! commit).'
- id: plugins-reroot
  title: Plugins and config follow the re-rooted tree
  depends_on: []
  size: medium
  description: 'plugins-reroot: give top-level areas a real up stop to root.md under
    a "Top level" ring, keep the vault root out of crumbs, move the areas-report fallback
    and the JS area-hue map to the vault root, prove the live Areas cabinet on the
    Root Card in isolated Obsidian, add the bob-areas-vault-root-v1 marker, and open
    root Areas by default in Bryan''s chezmoi config.'
- id: vault-reroot
  title: Gate on hosts, re-parent the six areas, and record the decision
  depends_on:
  - cli-sentinel
  - plugins-reroot
  size: medium
  description: 'vault-reroot: wait until bob-host-currency shows every host current,
    then rewrite the six parents in one pass, remove the orphaned catalog from area.md,
    update root.md''s paragraph, run bob areas sync, verify against baselines, write
    the accepted memory changes, and record follow-ups.'
proposed_by: bbugyi200.athena.bob-cli-t6.8
proposed_with: claude/opus
parent_bead: bob-cli-t6.8
decided_by: auto
create_time: 2026-12-02 20:20:51
status: done
bead_id: bob-cli-t6.8.1
---

- **PROMPT:** [prompts/202612/areas_reroot.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/areas_reroot.md)
- **PARENT:** [202612/vault_root_card.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/vault_root_card.md)
- **BEAD:** [bob-cli-t6.8.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-t6/bob-cli-t6.8.1.md)

# Plan: Areas re-root — the six top-level areas hang from `root.md`

## Why and sources

Bead `bob-cli-t6.8` is phase `reroot` of epic `bob-cli-t6`
(`plan:202612/vault_root_card.md`). That epic already shipped `root.md`: an untyped,
parentless, taskless vault root identified by its exact path, with a Root Card. It left
one fork open for Bryan: should the six top-level areas re-parent from `area.md` to
`root.md`? **Approving this plan is Bryan's explicit yes.** If he rejects it, record the
rejection on `bob-cli-t6.8` and close that bead. v1 then stands complete as shipped.

The case comes from `research:202612/root_card/root_card.md`: the section "The one real
disagreement over the Areas re-root", lead correction 4, and "Phase D". Read it with
`sase artifact read` before starting any phase.

- **For.** `area.md` currently does two jobs. It is the type note for
  `type: "[[area]]"`, and it is also the place where the area forest hangs. That mixes
  up _what a note is_ with _where it lives_. After the re-root, the vault reads as root
  → life (areas), time (periods), kinds (types). Chains get shorter (`dev → root`
  instead of `dev → area → type → root`), and Ctrl+- on a top-level area lands on a
  place instead of a type note. The Root Card gains its natural centerpiece: the stored,
  bob-owned `[!areas]` catalog, absorbed by the Areas cabinet that `card-cabinets`
  already built.
- **Cost.** The change has real contract surface:
  - the area-graph sentinel;
  - the theme-hue rule's definition of a top-level area;
  - nightly `bob areas sync`;
  - the plugins' sentinels, crumbs, and tree-walk rings;
  - many test fixtures.

  This plan pays that cost in three phases. bob-cli lands first and accepts both
  spellings. The plugins work in either state. The vault changes last, only after every
  host runs the new bob.

## Target state

- `body`, `cash`, `dev`, `gtd`, `job`, and `love` have `parent: "[[root]]"`. No live
  note has `parent: "[[area]]"`.
- `root.md` keeps its frontmatter (`summary:`, `aliases: [org]`; no `type:`, `parent:`,
  or `created:`), its H1, and an updated paragraph. Below them, bob owns a `## Areas`
  section holding the whole-forest `[!areas]` callout. It still holds no tasks.
- `area.md` is a pure type note: no `## Areas` section, with one sentence saying that
  top-level areas hang from `[[root]]`.
- bob-cli:
  - `bob areas list -f json` reports
    `root: {path: "root.md", stem: "root", state: "found"}`, 18 areas, 6 top-level, and
    catalogs on `root.md` (kind `root`) plus `cash`, `gtd`, `inbox`, and `love`;
  - `bob areas check` is clean;
  - each theme's `hue` and `hue_source` match the baseline.
- bob-plugins:
  - the Root Card mounts the Areas cabinet (`-2`) above Branches (`-1`) and Properties
    (`0`), and Bryan's config opens it by default;
  - LIFE, the ring, and Branches are unchanged, because Branches already excludes
    `[[area]]`-typed children;
  - a top-level area's walk rail gains an `↑ root` stop, and its sibling ring still
    reads "Top level".
- Bob Mac Capture changes nothing.

## Design calls

- **Sentinel identity.** The area-graph sentinel is the snapshot file at the exact
  vault-relative path `root.md`, the same identity as `vault_root::VAULT_ROOT_PATH`. It
  is never found by resolving `[[root]]`. bob's `NoteIndex` falls back to unique
  basenames, so if `root.md` were absent, `[[root]]` would resolve to
  `_generated/tag_pages/topic/root.md`. An edge reaches the sentinel only when the
  parent resolves to exactly `root.md`.
- **One legacy train.** While `root.md` exists, a parent that resolves to exact
  `area.md` still counts as a top-level edge to the sentinel. It also raises a soft
  warning, `area_parent_legacy_root`:
  `top-level areas hang from the vault root; set parent to "[[root]]"`. When `root.md`
  is missing:
  - one `area_root_missing` warning on `root.md` covers it;
  - `[[root]]` and `[[area]]` parents get no per-area findings, as `[[area]]` parents
    get none today.
  - `area_root_ambiguous` retires, because an exact path cannot be ambiguous.

  Removing the legacy branch is a follow-up for after a published release contains
  `cli-sentinel` and every host is current.

- **The catalog moves itself.** Once a host runs the new bob, its first `bob areas sync`
  plans the root catalog on `root.md`. On athena that is nightly. The catalog uses the
  existing `BeforeFirstH2` placement and the existing cleanup rules. bob never touches
  an `[!areas]` callout on an untyped note that is not the sentinel, so `area.md`'s old
  region is orphaned: it stays frozen and stale. The vault phase removes it by hand,
  which keeps the window with two surfaces short.
- **Contract break.** `root.path` changes from `area.md` to `root.md`, and
  `area_root_ambiguous` disappears. The CLI commit carries `!`.
- **Theme hue.** A top-level area is an area note at the vault root directory whose
  parent target is exactly `root` or `root.md` with no folder, or, for the legacy train
  only, `area`. Rust (`pomodoro_themes/scan.rs`) and the JS mirror (`279`) change
  together. The note-defaults cache bumps its version, so a value cached under the old
  rule cannot stick.
- **Tree walk.** A top-level area's ring is keyed by `root.md` and its label stays "Top
  level". Its `↑` stop opens `root.md` with the landing label `root` (the stem), never
  the `org` alias. `area.md` and `project.md` stay sentinels: a legacy-parented area
  keeps today's behavior, with no `↑` stop. `root.md` never becomes a ring member.
- **The vault root is never a crumb.** Plugin crumbs (`249b`), bob's note-catalog
  breadcrumbs, and the highlights transclusion parent label already omit the `[[area]]`
  sentinel. They omit the exact vault root the same way. Without this, a top-level area
  would newly print `root`.
- **Areas cabinet default.** Bryan's Bob config gains `cabinets: root: { areas: open }`.
  The forest has 18 rows, more than the `all: areas: { open_up_to: 5 }` rule opens, and
  the most specific entry wins.
- **Unchanged by construction:**
  - Ready caps (by residence and type);
  - root-parent attribution (an area at any depth names itself);
  - `@route`s (`capture-targets` reads root-level area notes by type);
  - Stats roots and area collisions (the outermost area on the chain);
  - off-clock defaults (neither `area.md` nor `type.md` carries offclock keys).

  The vault phase still verifies each one against a baseline.

## Governing decisions

- `decisions:vault-root-is-path-canonical`: identity is the exact path `root.md`, never
  a basename. Becoming the area-graph sentinel and catalog host does not make `root.md`
  an Area. It gains no `type:`, no Area Settings, and no tasks, and `@root` still
  refuses task captures.
- `decisions:theme-hue-is-config-pin-exempt-area-hash`: its "(parent `[[area]]`)" clause
  is exactly what this plan changes. Under `areas_root_record`, a new record partly
  supersedes it.
- `decisions:cabinets-absorb-catalogs-at-render-time`: `root.md`'s `[!areas]` callout is
  bob's bytes. The Areas cabinet absorbs it at render time and never mirrors it. The
  orphan on `area.md` is removed rather than left as a second surface for one catalog.
- `decisions:tree-notes-walk-sibling-rings`: the six top-level areas still form one
  derived ring, and nothing is written. The rail only gains a real parent stop.
- `decisions:bank-hub-is-path-canonical-never-area`: the precedent for path-canonical
  hubs. `bank.md` stays outside the Area graph.
- `decisions:bob-cli-releases-ride-a-daily-train`: the `cli-sentinel` commit carries
  `!`. Never edit the `Cargo.toml` version or `CHANGELOG.md`. Hosts install bob from
  master, ahead of the train.
- `decisions:mac-capture-is-a-thin-client`: the Mac renders the hues and routes bob
  reports, so no Mac change is expected.
- `decisions:decision-rules-are-read-at-planning-time`: the planner read the roster and
  cites the records above.

## Shared rules for every phase

- **Repos.** bob-cli is the primary checkout. Open bob-plugins, chezmoi, and the
  research sidecar with `/sase_repo` (`sase repo open <name> -r "<why>"`), use only the
  path it prints, and read that repo's `AGENTS.md` first. Open Bob Mac Capture only to
  read it.
- **Anchors drift.** The anchors below come from bob-cli `9ad2f2c8` and bob-plugins
  `a95fd8a3`. Re-locate each symbol on current master before editing it.
- **Identity.** Use `vault_root::{VAULT_ROOT_PATH, is_vault_root_path}` in Rust and the
  existing `vaultRootIsPath` helper in JS. Never reuse the areas report's
  `kind: "root"`, a project's `root: true`, or `[root:: NOTE]` vocabulary for this
  identity.
- **Fixtures.** Keep `root.md` for the vault root. Area fixtures that need a rooted
  graph gain an untyped `root.md` and use `parent: "[[root]]"`. Keep a few legacy
  fixtures (`area.md` plus `[[area]]` parents) to prove the legacy train.
- **bob-plugins.** Edit fragment sources, never the generated `main.js`, and keep every
  hand-edited fragment at 1000 lines or fewer. Bump the manifests per the repo
  convention. Run `npm run build`, `npm run build:check`, the focused suites,
  `npm test`, and `npm run docs:check`. Deploy with `bob plugins sync` without `-F`.
- **bob-cli.** Run `just check`. When you touch docs, first read the `docs.md` reference
  memory with `/sase_memory_read`, then run `just docs-gen` and `just docs-check`. A doc
  already over its word budget on the base must not grow. `just check` clippy denies and
  docs-check budget failures that reproduce identically on clean master were already
  recorded on `bob-cli-t6.7`. Cite them; don't fix them.
- **bob commands.** Learn options with `bob help <command>`. `bob capture` treats any
  text it does not recognize as a task to write. Only ever run it with `--dry-run`.
- **The vault.** Read the `obsidian.md` reference memory before any vault work. Edit
  notes under `~/bob/` in place; vault-sync owns their commits. Never open the live
  vault in an automated Obsidian UI run.
- **Long commands and waiting.** Use `/sase_monitor`, and finish through `/sase_final`.
- **Beads.** Phase workers never create beads. Record `PROPOSED FOLLOW-UP:` notes on
  your own phase bead, and run `sase bead epic-symbols <phase>` before closing it.

## Rollout and version skew

- **CLI first.** New bob on an unmigrated vault attaches the legacy `[[area]]` parents
  to `root.md`, with one teaching warning per top-level area. Its first sync writes
  `root.md`'s catalog, and the Root Card's Areas cabinet lights up even before the vault
  phase.
- **Plugins any time.** Every plugin change works with either report and either parent
  spelling.
- **Vault last.** An old bob on a re-rooted vault is report-only, but it is ugly:
  - six `area_parent_kind` errors;
  - no LIFE row on that host;
  - types named after an area fall back to hash hues.

  An old `bob areas sync` never touches `root.md`, because to it that is an untyped note
  that is not the sentinel. It would only strip `area.md`'s orphan, which the vault
  phase removes anyway. So the vault phase waits for the host gate.

## Phase `cli-sentinel` (bob-cli)

1. **Sentinel** (`src/native/areas/graph.rs`, `build_area_graph` and `resolve_edge`):
   - Set `AreaRoot` from the snapshot's exact `root.md`. Delete the
     `index.resolve_detailed(None, "area")` lookup. When `root.md` is missing, emit one
     `area_root_missing` warning with path `root.md` and the message
     `the vault root root.md does not exist`.
   - Retire `RootState::Ambiguous` and `area_root_ambiguous`. `root.state` becomes
     `found` or `missing`.
   - Edges:
     - A parent that resolves to exact `root.md` is a root edge.
     - While the root is found, a parent that resolves to exact `area.md` is also a root
       edge, plus the `area_parent_legacy_root` warning on that area's parent line.
     - While the root is missing, targets `root`/`root.md` and `area`/`area.md` get no
       per-area finding.
     - A parent that resolves to any other `root.md` (the tag page, `sub/root.md`) is
       judged like any other note: `area_parent_kind` unless it is an area.
   - Never classify the exact `root.md` as an area, even if it has a stray area type.
     Keep the existing rule that `area`-stem files are never areas.
   - Reword `area_parent_kind` to "parent is neither the vault root nor an area note".
2. **Snapshot** (`src/native/notebooks/snapshot.rs`): retain the bytes of the exact
   vault root, which is now the catalog host. Drop the `area`-stem retention once
   nothing reads it, and fix the module comment.
3. **Catalog planner** (`src/native/areas/catalog.rs`): no logic change. Prove with
   tests:
   - `HostKind::Root` is `root.md`;
   - a legacy `area.md` with an owned region is never a candidate and is never edited;
   - `root.md` gets `## Areas` before its first H2, or at the end when it has none.
4. **Props contract** (`src/native/props/contract/issues.rs`, `from_area_codes`): add
   `area_parent_legacy_root`, so the Area Card lint chip teaches the fix during the
   legacy train.
5. **Theme hue** (`src/native/pomodoro_themes/scan.rs`, `root_area_hue`): accept a
   parent target that is exactly `root` or `root.md` with no folder, plus legacy `area`.
   Bump `VERSION` in `src/native/pomodoro_themes/defaults.rs` from 2 to 3, with a doc
   comment saying why.
6. **No vault root in breadcrumbs:**
   - `src/native/note_catalog/mod.rs` `breadcrumb_for` drops the exact vault root
     (vault-relative `root.md`) as it drops `area`. Fix its doc comment.
   - `src/native/highlights_ref/note_snapshot/transclusion.rs` `parent_label` treats a
     `root`/`root.md` target with no folder like `area`: never printed.
7. **Human output** (`src/native/areas/output.rs`): the tree header prints the root's
   stem (`root`). Drop the `"area"` fallback.
8. **Host probe.** Add `areas-vault-root` to `scripts/dev/bob-host-currency`. It builds
   a throwaway vault under the host's temp directory with an untyped `root.md` and
   `probe.md` (`type: "[[area]]"`, `parent: "[[root]]"`). It passes only when
   `bob areas list -b "$vault" -f json` reports a `root` whose `path` is `root.md` and
   `"top_level":1`. Update the usage text, the known-probe list, and `probe_detail`,
   then pass `just check-scripts`.
9. **Mac check (read-only).** Open Bob Mac Capture with `/sase_repo` and use `rg` to
   confirm it holds no area-sentinel or top-level-area logic (`area.md`, `[[area]]`
   parents). Record the result on the bead. Expect none.
10. **Tests:**
    - Move the `areas` module fixtures (`tests.rs`, `report.rs`, `sync.rs`) to `root.md`
      plus `[[root]]`.
    - Add:
      - a legacy vault (`area.md` plus `[[area]]` parents plus `root.md`) that is
        rooted, with one `area_parent_legacy_root` per top-level area, the catalog on
        `root.md`, and `area.md` untouched;
      - `root.md` missing: one finding and no per-area noise;
      - `root.md` missing with the tag page `_generated/tag_pages/topic/root.md`
        present: the tag page is never the sentinel;
      - a nested `sub/root.md` that is never the sentinel;
      - theme hue for new, legacy, and nested parents, and the cache-version bump;
      - breadcrumb and transclusion omission;
      - the props lint code.
    - Other modules whose fixtures need a rooted area graph (for example the
      `note_catalog` depth tests) gain a `root.md`.
11. **Docs:**
    - `docs/areas.md`: "The root" section, the hosts wording, the findings table (add
      `area_parent_legacy_root`, drop `area_root_ambiguous`), and the JSON example with
      `root.md`.
    - `docs/reference/vault-format.md`: the area example uses `parent: "[[root]]"`, and
      the root paragraph now names `root.md`.
    - `docs/task-types.md` PT5: "an area whose `parent` is `[[root]]`".
    - `docs/reference/json-outputs.md`, if it lists area codes.
    - Then `just docs-gen` and `just docs-check`.
12. **Commit** with `!`, for example
    `feat(areas)!: root the area graph at the vault root root.md`. Run `just check`.

## Phase `plugins-reroot` (bob-plugins, chezmoi)

1. **Areas data** (`241ag-plugin-areas-data-service.js`, `241af-plugin-areas-data.js`):
   - While the report is cold, the root-path fallback is the vault root path, not
     `area.md`.
   - `areasRelevantPath` treats the exact vault root as relevant before the report names
     it. Keep the `area`-stem relevance through the legacy train.
   - Confirm `241ag` takes `root.path` from the report.
2. **JS area hues** (`279-plugin-pomodoro-themes.js`, `pomodoroThemesAreasMap`): an area
   at the vault root whose parent target is exactly `root` (or `root.md`) is top-level,
   plus legacy `area`. Update the comment to match PT5.
3. **Tree walk** (`296h-plugin-nav-groups-tree-model.js`,
   `296ha-plugin-nav-groups-tree-answer.js`):
   - A parent that resolves to exactly `root.md` is a ring parent whose group, center,
     and tour labels read "Top level".
   - The `↑` stop opens `root.md` with the landing label `root`.
   - `area.md` and `project.md` stay sentinels with no `↑` stop. `root.md` stays
     excluded as a member.
   - The root-parented group sorts first in `]N`, as the sentinel group does today.
4. **Crumbs** (`249b-plugin-home-card-model.js`): a provided `ancestors` list drops the
   exact vault root as it drops `area.md`. The walk already stops at the untyped
   `root.md`; test that.
5. **Areas cabinet on the root** (`241al-plugin-cabinet-host-catalogs.js`): no logic
   change expected. Prove with a re-rooted fake report (`root.path: root.md`, a
   `kind: root` catalog at `root.md`, six depth-0 rows) that:
   - the cabinet mounts as `-2`, absorbs, Syncs, and shows problems;
   - LIFE still lists the six;
   - the exactly-once rule still holds across LIFE, TIME, and Branches.
6. **Marker.** Add
   `// Marker searched by the areas re-root epic: bob-areas-vault-root-v1` to
   bob-ledger-tools.
7. **Tests:** extend
   - `test-ledger-tools-nav-groups-tree.cjs`
   - `test-ledger-tools-tree-walk-rail.cjs`
   - `test-ledger-tools-areas-data.cjs`
   - `test-ledger-tools-areas-catalog.cjs`
   - `test-ledger-tools-root-card.cjs`
   - the cabinet suites
   - the pomodoro-theme hue suite

   Cover both the re-rooted and the legacy vault.

8. **Isolated Obsidian.** Extend `scripts/obsidian-root-card-e2e.cjs` and
   `scripts/obsidian-tree-walk-e2e.cjs` with a re-rooted disposable vault: `root.md`
   with a stored `[!areas]` callout, six `[[root]]`-parented areas, and a nested area.
   Check:
   - the Areas cabinet at `-2`, with the `--` ladder;
   - the LIFE chips;
   - the `↑ root` stop and the "Top level" ring on a top-level area;
   - no crumb for root.

   Inspect light and dark screenshots, and fix drift until the result is GO. Run it
   under `/sase_monitor`.

9. **Docs:**
   - `docs/root-card.md`: the Areas cabinet is live, and the top-level areas are
     `root.md`'s children.
   - `docs/cabinets.md`: a `cabinets: root: { areas: open }` example.
   - `docs/bob-navigation-hotkeys.md` and the tree-walk docs: the `↑ root` stop and the
     "Top level" ring.
   - `docs/area-and-project-cards.md`: crumbs never show the vault root.
   - Check the `area.md` wording in `docs/develop/validation.md`.
10. **Config.** Open chezmoi with `/sase_repo` and read its `AGENTS.md`. In the Bob
    `config.yml` source, add `root: { areas: open }` under `cabinets:`, with a one-line
    comment. Commit and apply per that repo's rules; other hosts pick it up on their
    next `chezmoi update`.
11. **Ship.** Bump, build, test, and deploy as in the shared rules.

## Phase `vault-reroot` (vault, bob-cli memory)

0. **Gate.** Run
   `scripts/dev/bob-host-currency --probe areas-vault-root --plugin bob-ledger-tools=bob-areas-vault-root-v1`.
   Change nothing in the vault until it passes.
   - **Requirements.** athena must be current, because its nightly runs
     `bob areas sync`. apollo and the Mac must be current too, or Bryan must excuse them
     through `/sase_gate`. Their skew is report-only (see Rollout).
   - **A host's bob is behind.** Propose its update through `/sase_gate`, using that
     host's usual install path (`docs/guides/install-everything.md`). Never replace a
     host's bob yourself.
   - **A host lacks the marker.** Propose `bob plugins sync` there through `/sase_gate`.
   - **The Mac is offline.** Check `roost status`, then ask Bryan through `/sase_gate`.
   - **Waiting.** Wait with `/sase_monitor`, bounded at 36 h.

   Record the passing table in a bead note.

1. **Baseline.** Using the gated, installed `bob`:
   - Confirm `bob vault-sync status --json` is healthy, and check `git -C ~/bob status`
     for unrelated in-flight edits to the touched notes. If there are any, stop and
     record them.
   - Save:
     - `bob areas list -f json` and `bob areas check`;
     - `bob types list` in JSON (hue and `hue_source` per type);
     - `bob ready -f json`;
     - `bob capture-targets --format json`;
     - a `bob stats` view with root-parent and area totals for this week;
     - `bob props show` for the six areas and `root.md`;
     - `bob periods list -p`.
   - Note whether `root.md` already holds `## Areas` (written by a nightly run with the
     new bob).
2. **Re-parent in one pass.** In the six notes, change `parent: "[[area]]"` to
   `parent: "[[root]]"` (quoted) and touch nothing else.
3. **Clean up `area.md`.** Delete its `## Areas` heading and the whole `> [!areas]`
   callout. After "[[project]]s and sub-areas use their `parent` property to point at
   the area they belong to.", add: `Top-level areas hang from [[root]].`
4. **Update `root.md`.** Replace only the paragraph under the H1 with:

   ```markdown
   The root of the Bob vault: every note's `parent:` chain ends here. Life hangs from it
   as the top-level areas in the Areas catalog below, time as [[all_time|periods]], and
   kinds of note as [[type|types]]; the zorg-era hubs rest in [[legacy_org]]. Day-to-day
   work happens on [[dash]].
   ```

   Leave the frontmatter, the H1, and any bob-owned `## Areas` region untouched.

5. **Sync.** Run a standalone `bob areas sync`, which is locked, pre-synced, and
   committed. A second run must be a no-op.
6. **Verify against the baselines:**
   - **Areas:**
     - `root` is `root.md` and found;
     - the same 18 paths, `depth`, `top`, `hue`, and `hue_source`, with the six parents
       now `root.md`;
     - catalogs on `root.md`, `cash`, `gtd`, `inbox`, and `love`, all current;
     - no findings, and `bob areas check` is clean;
     - `rg -n '^parent:\s*"?\[\[area(\||\]\])'` over `~/bob`, excluding `.bob/`,
       `_conflicts/`, and `_meta/`, is empty.
   - **Unchanged:** type hues, Ready caps, capture targets, Stats root-parent and area
     totals, and `periods list -p`. Also run
     `bob capture --dry-run --format json "@dev probe"`, which must preview `dev.md` and
     write nothing.
   - **Props:**
     - `bob props show root.md` still reports `note_kind: root` with no diagnostics and
       no tasks;
     - the six areas show no contract issues beyond the baseline.
   - **Sync:** `bob vault-sync status --json` reports local equal to remote with no
     conflicts.
7. **Memory** (only the accepted decisions; use `/sase_memory_write`):
   - **`areas_root_record` = yes:**
     - Write `decisions:areas-hang-from-the-vault-root`:
       - **Applies to.** bob-cli, bob-plugins, the Bob vault.
       - **Claim.** The six top-level areas take `parent: "[[root]]"`. The exact path
         `root.md` is the area-graph sentinel and hosts the bob-owned root `## Areas`
         catalog. `area.md` is only the Area type note. A top-level area is an area
         whose parent is the vault root.
       - **Why.** It separates the type from the place. It is the research lead and
         planner lean. It gives the Root Card its absorbed Areas cabinet.
       - **Rejected:**
         - keep `area.md` as the sentinel (it conflates type and place);
         - mirror the catalog onto `root.md` (two surfaces for one catalog);
         - give `root.md` the Area type (`decisions:vault-root-is-path-canonical`).
       - **Cost.** One legacy train with `area_parent_legacy_root`, the `!` JSON change,
         and a host gate before the vault edit.
       - **Reopens when.** A second vault exists, or the root must become configurable.
       - **Evidence.** This plan, the research ref, the `cli-sentinel` and
         `plugins-reroot` commits, and the vault-sync commit.
     - Mark `decisions:theme-hue-is-config-pin-exempt-area-hash` with
       `metadata.status: superseded-in-part`, `superseded_by` the new record, and a body
       back-link stating that its "(parent `[[area]]`)" definition of a top-level area
       was retired.
   - **`glossary_updates` = yes:**
     - in `glossary:area-note`, top-level areas take `"[[root]]"`, and the vault root
       (`root.md`), not "the root area note", hosts the whole-forest catalog;
     - in `glossary:root-card`, say that the top-level areas are `root.md`'s direct
       children (shown in LIFE) and that the Areas cabinet absorbs its stored catalog.
   - Then run `sase memory init`, `just docs-gen`, and `just docs-check`, and commit.
   - When a memory decision is off, record a `PROPOSED FOLLOW-UP:` naming the skipped
     change only if no human turned it off.
8. **Follow-ups** (`PROPOSED FOLLOW-UP:` notes):
   - Once a published release contains `cli-sentinel` and every host is current, remove
     the legacy `[[area]]` top-level acceptance:
     - graph, `area_parent_legacy_root`, theme hue, and the JS hue map;
     - `241af`'s `area`-stem relevance;
     - `area.md` as a tree-walk sentinel, if nothing else parents it.
   - Any host the gate excused and still has to update.

## Landing

When all three phases are closed, the land agent confirms:

- the vault verification note;
- the deployed marker;
- `bob areas check` is clean.

It then closes `bob-cli-t6.8`, citing this epic. It never closes `bob-cli-t6`; that
epic's own land agent owns it.
