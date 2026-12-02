---
tier: epic
title: "Vault root: org.md becomes root.md, with a Root Card"
goal: "The Bob vault's parent tree ends at root.md: a modern, untyped, parentless,
  taskless hub identified by its path. Its new Root Card maps the vault (life, time,
  branches) calmly, reliably, and beautifully. org.md, every live link to it, and the
  converter path that could recreate it are gone. The Areas re-root has its own plan,
  waiting on Bryan's approval.

  "
decisions:
  glossary_updates:
    ask:
      Add glossary:root-card and fix the period-note, property-card, and cabinet strands
      it touches?
    memory:
      - glossary:root-card
      - glossary:period-note
      - glossary:property-card
      - glossary:cabinet
    requested:
      We should add an excellent new glossary term for "root card" as a part of this
      change.
    default: true
    answer: true
  vault_root_record:
    ask: Record the new decision decisions:vault-root-is-path-canonical?
    memory:
      - decisions:vault-root-is-path-canonical
    default: false
    answer: true
phases:
  - id: cli-root
    title: bob-cli learns the vault root
    depends_on: []
    size: medium
    description:
      "cli-root: one vault-root identity module; period notes expect [[root]]
      (temporarily also [[org]]); props NoteKind::Root with stray-key diagnostics; the
      @root capture refusal; docs and tests."
  - id: card-core
    title: Root Card species, title block, LIFE and TIME rows
    depends_on: []
    size: medium
    description:
      "card-core: register the path-canonical root species and its ringed medallion
      tile, then paint the title block, dek, lint chip, and LIFE and TIME rows behind
      the family's fail-open gate."
  - id: nav-root
    title: Open vault root, and Ctrl+- at the root
    depends_on: []
    size: small
    description:
      "nav-root: add the Open vault root command on Ctrl+Alt+-, and make Ctrl+- on
      root.md report that you are already at the vault root."
  - id: card-cabinets
    title: Branches cabinet and Areas absorption on the root
    depends_on:
      - card-core
    size: medium
    description:
      "card-cabinets: add the derived Branches cabinet with the exactly-once rule, let
      the Areas cabinet absorb a catalog stored on root.md, and register root and
      branches in the cabinet defaults."
  - id: vault-root
    title: Migrate the live vault from org.md to root.md
    depends_on:
      - cli-root
    size: small
    description:
      "vault-root: rename and rewrite the root note, move the zorg hubs under
      legacy_org, re-parent the root's children, retarget templates and links, delete
      the empty stray note, and remove org.zo from the converter manifest."
  - id: card-proof
    title: Real-app acceptance and visual review
    depends_on:
      - cli-root
      - nav-root
      - card-cabinets
    size: medium
    description:
      "card-proof: test the Root Card and root navigation in an isolated Obsidian with a
      disposable vault, inspect the light and dark screenshots, and fix drift until the
      result is GO."
  - id: finish
    title: Docs sweep, memory, and skew cleanup
    depends_on:
      - vault-root
      - card-proof
    size: medium
    description:
      "finish: sweep the docs in both repos, write the accepted memory changes, drop the
      temporary [[org]] acceptance once a release allows it, and record follow-ups."
  - id: reroot
    title: Plan the Areas re-root for Bryan's approval
    depends_on:
      - finish
    size: xlarge
    description:
      "reroot: author and propose a plan that re-parents the six top-level areas to
      root.md and moves the Areas catalog onto the Root Card; implement only what Bryan
      approves."
proposed_by: bbugyi200.athena.1j9
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-02 17:06:32
status: wip
---

- **PROMPT:**
  [prompts/202612/vault_root_card.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/vault_root_card.md)

# Plan: Vault root — org.md becomes root.md, with a Root Card

## Why and sources

The end of every parent chain in Bryan's vault is `~/bob/org.md`. (The request said
`~/org/org.md`, but `~/org/` is the retired zorg tree and holds only `org.zo`.) The most
traversed note in the vault is also its ugliest. It is a zorg fossil: converter-stamped
frontmatter, a body of `#`-commented jumper lines that render as a stack of H1s, no
`summary`, and no card. This epic replaces it with `~/bob/root.md`, a modern hub that is
untyped, parentless, and taskless and is identified by its path. A new **Root Card**
renders at the top of that note.

The requirements come from `research:202612/root_card/root_card.md`. Bryan accepted all
of its requirements (adjustments A1–A9 and the recommended design). The one exception:
memory changes happen only through this plan's memory decisions. Bryan asked the planner
to lead the design, so the research's open questions are settled below. The sibling
reports in the same directory hold the detailed evidence: `root_card__cld.md`
(exactly-once invariant, card mock), `__gem.md` (stray-child guard), `__grk.md`,
`__cdx.md` (exact-path hazards), and `__mus.md`. Before starting any phase, read the
consolidated report with `sase artifact read`. Read a sibling report when your phase
needs its detail.

The shape of this epic follows `plan:202611/bank_hub_demotion.md`, the precedent for a
path-canonical hub with one card owner, a capture refusal, and a vault phase.

## Design calls

| Research question                   | Call                                                                       | Why                                                                                                                                                                                     |
| ----------------------------------- | -------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Areas re-root (Phase D)             | Planned in phase `reroot`, behind its own plan approval                    | See [the next section](#the-areas-re-root-and-how-bryan-says-yes)                                                                                                                       |
| `legacy_org.md` and `Untitled 3.md` | Move the 14 zorg hubs under a new `legacy_org.md`. Delete `Untitled 3.md`. | The vault already has twelve `legacy_*` notes. `Untitled 3.md` is an empty H1 with no inbound links, and git keeps it.                                                                  |
| Title                               | `# Bugyi’s Obsidian`                                                       | With the `ROOT` kicker, the card reads "ROOT / Bugyi’s Obsidian": the root of the vault, under its real name (bob = Bugyi's Obsidian). The stem stays `root` and the alias stays `org`. |
| Medallion ring                      | Yes                                                                        | One thin arc per top-level area, in that area's Bob-reported hue. The root contains every hue. The ring is the card's only ornament, and it falls back to neutral.                      |
| `^ch-jumper-keymaps`                | Leave it to Bryan                                                          | It is his GTD task. `vault-root` repoints its link to `[[legacy_org]]`, and `finish` records that **Open vault root** supersedes it.                                                    |
| `created:`                          | Omit it                                                                    | The note predates the vault. Add `root` to the kit's list of kinds whose missing `created` stays silent.                                                                                |

Additional calls:

- **Tree vocabulary.** The medallion carries Lucide `tree-deciduous` (fallback
  `compass`), the derived cabinet is **Branches**, and day and period tiles already use
  the `leaf` form. The card reads root → branches → leaves.
- **TIME reads down the tree.** The row is `All time › 2026 › Q4 › W49 › Wed 2 Dec` and
  ends on today's accented chip. LIFE and TIME both start at the root's children and
  read outward, like a breadcrumb that begins where you stand.
- **No KINDS row.** Type notes are one click away through Branches → `type`. A third
  chip row would crowd the card for navigation Bryan rarely needs.
- **`@root` rewrites to `@mac_inbox`.** The refusal's one-key fix sends the capture
  where a route-less capture would go anyway.
- **Branches starts closed.** Its closed header still names its rows, so v1 needs no
  config change.

## The Areas re-root and how Bryan says yes

The research's one real fork is whether the six top-level areas (`body`, `cash`, `dev`,
`gtd`, `job`, `love`) should re-parent from `area.md` to `root.md`. That would make the
root the area-graph sentinel and the host of the bob-owned `## Areas` catalog. The
planner leans **yes**, as the research's lead did. The re-root removes the
type-versus-place conflation on `area.md`. It also gives the Root Card its natural
centerpiece: the whole life forest as an absorbed Areas cabinet. But it touches the
area-graph sentinel, the theme-hue decision's definition of a top-level area, nightly
`bob areas sync`, and plugin sentinels. The research says it needs Bryan's explicit yes.

So the epic carries the re-root as one `xlarge` phase, `reroot`, which runs last. Its
worker authors and proposes its own plan. **Approving that plan is the explicit yes.
Rejecting it ends the re-root, and v1 stays complete.** Nothing in v1 depends on it. The
LIFE row reads top-level areas from the areas report whichever note is the sentinel.
`card-cabinets` already teaches the Areas cabinet to absorb a catalog stored on
`root.md`, so it lights up the moment the re-root lands.

## Target state

- `~/bob/root.md` exists. It has no `type:`, no `parent:`, no `created:`, no policy
  keys, and no tasks. It has `summary:` and `aliases: [org]`, a `# Bugyi’s Obsidian` H1,
  and one short authored paragraph. `org.md` and `Untitled 3.md` are gone.
- `all_time.md` and `type.md` have `parent: "[[root]]"`, and `legacy_org.md` hangs from
  the root. The 14 zorg hubs have `parent: "[[legacy_org]]"`. No live note links
  `[[org]]`.
- The vault paths `_conflicts/`, `_meta/migration/reports/`, and `.bob/ref-sources/`
  (write-once) are untouched. `_meta/migration/selected_sources.txt` no longer selects
  `org.zo`, so the zorg converter cannot recreate `org.md`.
- bob-cli:
  - It identifies the vault root by the exact path `root.md`.
  - Period notes expect `all_time`'s parent to be `[[root]]`.
  - `bob props show root.md` reports `note_kind: root`.
  - `bob capture "@root …"` refuses task writes with `root_holds_no_tasks` and a rewrite
    to `@mac_inbox`.
- bob-plugins:
  - Exactly one card, the Root Card, mounts on `root.md` in desktop Live Preview and
    Reading. It sits behind the bank-grade fail-open gate.
  - **Open vault root** (Ctrl+Alt+-) reaches it from anywhere, and Ctrl+- on it says
    "Already at the vault root".
- Bob Mac Capture changes nothing. It renders bob's refusal under its thin-client
  contract.

## The Root Card

```text
┌───────────────────────────────────────────────────────────────────┐
│  ╭─────╮  ROOT                                                     │
│  │ (♣) │  Bugyi’s Obsidian                                         │
│  ╰─────╯  Every note's parent chain ends here — life in areas,     │
│           time in periods, kinds in types.                         │
│                                                                    │
│  LIFE   ● body   ● cash   ● dev   ● gtd   ● job   ● love           │
│  TIME   All time › 2026 › Q4 › W49 › [Wed 2 Dec]                   │
│                                                                    │
│  ▸ Branches    · 2 notes · type, legacy_org                    1   │
│  ▸ Properties  · 2 keys                                        0   │
└───────────────────────────────────────────────────────────────────┘
  medallion: a circular tile with a tree glyph, ringed by thin arcs in the six area hues
```

| Part             | Spec                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Species          | Kind `root`, word `Root`, tile `medallion`, icon `tree-deciduous` (fallback `compass` if Obsidian's bundled Lucide lacks it), `temporal: false`. Claimed only by the exact vault-relative path `root.md` (after `\` and `./` normalization), checked before every exclusion and beside the bank check. `_generated/tag_pages/topic/root.md` (it exists) and any nested `*/root.md` never match. A stray `type:` never hands the note to another species.            |
| Tile             | Circular (`border-radius: 999px`) on neutral paper. The root never wears one area's hue and never gets a species hue. **Ring:** conic arcs, one per top-level area in LIFE order, using the same hue tokens the family already renders for Bob-reported hues. About 2px thick, with small gaps, no animation. It turns into a neutral ring while the areas report is cold, and into a plain `CanvasText` outline under `forced-colors`.                             |
| Kicker and title | `ROOT`. The accessible name is `Root: Bugyi’s Obsidian`. The title is the eligible first H1, else the first alias, else the stem; the matching H1 hides at render time, as on the other title-owning cards. No crumbs, no walk rail: their absence is the "you are at the top" cue (`decisions:tree-notes-walk-sibling-rings`).                                                                                                                                     |
| Dek              | Authored `summary:`, up to two lines. When it is missing, a `＋ Add summary` ghost opens the Property Editor on `summary`.                                                                                                                                                                                                                                                                                                                                          |
| Lint chip        | Reads local frontmatter only. A `type:` or `parent:` key on `root.md` shows one quiet warning chip in the title row ("root has a parent", "root has a type"). Clicking it opens the Property Editor on that key.                                                                                                                                                                                                                                                    |
| LIFE row         | One chip per top-level area, from the shared areas report service (`241ag`). It shows a hue dot from the area's reported `hue`, the area's link label, and the report's catalog order. Chips are real internal links: click opens the note, Mod+click opens a new tab, hover raises Obsidian's page preview, and Tab/Enter work. **When the report is cold or failed, the row is absent, never empty and never zero.**                                              |
| TIME row         | `All time › YYYY › Qn › Www › <Ddd D Mon>` for the local today, built from the existing ISO period helpers, so the Dec 29–31 and Jan 1–3 week-year edges come out right. Each chip opens its canonical note. A note that does not exist yet shows as a dashed, muted chip with `aria-disabled` and a tooltip naming the missing path; it opens nothing and creates nothing. Today's chip wears the family's temporal accent. The row repaints when the day changes. |
| Cabinets         | Top to bottom: **Areas** (only while `root.md` holds a stored `[!areas]` catalog, i.e. after the re-root), **Branches** (derived), **Properties** (`0`, always last). Numbering runs bottom-up, so Branches is `-1` and Areas is `-2`.                                                                                                                                                                                                                              |
| Branches         | Every direct child of `root.md` not shown in LIFE or TIME: `type` and `legacy_org` today, plus any strays. Each row shows a link label and the child's summary, or a `＋ Add summary` ghost. The header reads `Branches · N notes`, and its closed summary names the rows. A quiet `no summary +N` attention chip appears when children lack summaries. It stands in for no callout, hides nothing, has no Sync action, and never re-parents anything.              |
| Keys             | The family grammar, unchanged: `-` arms the pick, `-0`/`-1`/`-2` toggle cabinets, and `--` takes one ladder step. `=` focuses or adds `summary` through the `248m` dispatcher, and `+` opens the generic Property Editor. Esc / `q` / Ctrl+`[` keep their shared ladder (`decisions:q-and-ctrl-bracket-mirror-esc`).                                                                                                                                                |
| Gate             | Bank-grade: exact path, plus `props_v1`, plus source/cache agreement, plus working editor routing; otherwise native Properties and the H1 return. Source mode, embeds, hover popovers, canvas, print, mobile, damaged evidence, failed mounts, and unload all render natively.                                                                                                                                                                                      |
| Passive          | Painting never writes the vault, never spawns bob, and never scans the vault per paint. Its data comes from the shared warmed services: the metadata cache, the areas report subscription, and the tree and children index.                                                                                                                                                                                                                                         |

**The exactly-once invariant.** When warm, every direct child of the root appears on the
card exactly once: top-level areas in LIFE (after the re-root), `all_time` in TIME, and
everything else in Branches. While data is cold, a child may be absent but never appears
twice. Because template-default strays always surface in Branches, they cannot hide.

**Deliberately absent.** No Today, Ready, lane, or inbox counts (`dash.md` owns
operations). No note counts, stats strip, search box, recent-notes list, KINDS row,
`root:` config block, startup-homepage wiring, or "fix all parents" button. No
auto-creation of `root.md` or of missing period notes. No tree-health chip until a
scoped reach report exists to give that number a contract.

## Governing decisions

- `decisions:bank-hub-is-path-canonical-never-area`: the precedent for the whole shape.
  An untyped, taskless hub has one card owner, is identified by its canonical path, and
  refuses `@route` task captures. The root follows it exactly, and no `type:`, Area
  semantics, or Area Settings ever reach it.
- `decisions:cabinets-absorb-catalogs-at-render-time`: the Areas cabinet on the root
  absorbs a stored, bob-owned catalog and never rewrites it. Branches, like Prose,
  stands in for no callout and hides nothing. No vault-wide derived mirror of a catalog
  that another note stores.
- `decisions:tree-notes-walk-sibling-rings`: untyped notes have no sibling ring, so the
  root has no rail. Nothing is written.
- `decisions:theme-hue-is-config-pin-exempt-area-hash`: the LIFE dots and the ring
  render the `hue` Bob reports, and clients never hash or scan areas. Its definition of
  a top-level area ("parent `[[area]]`") is why the re-root needs its own plan and
  record.
- `decisions:bob-cli-releases-ride-a-daily-train`: the period-report JSON label change
  and the `@root` refusal are CLI/JSON contract breaks, so their commits carry `!`.
  Never edit the `Cargo.toml` version or `CHANGELOG.md`.
- `decisions:mac-capture-is-a-thin-client`: the refusal and its preview diagnostic live
  only in bob. The Mac renders them unchanged.
- `decisions:capture-sigils-say-where-what-how`: `@` names a place, and `@root` names a
  place that holds no tasks, as `@bank`, albums, and notebooks already do.
- `decisions:decision-rules-are-read-at-planning-time`: the `reroot` planner reads the
  roster and cites what governs its plan.

## Shared rules for every phase

- **Repos.** bob-cli is the primary checkout. Open bob-plugins with `/sase_repo`
  (`sase repo open bob-plugins`), use only the path it prints, and read its `AGENTS.md`
  first. Open Bob Mac Capture only where a phase says so, and only to read it.
- **The vault.** Before any vault work, read the `obsidian.md` reference memory with
  `/sase_memory_read`. Vault notes live in `~/bob/` and are edited in place; vault-sync
  owns their commits. Never open the live vault in an automated Obsidian UI run.
- **Code anchors drift.** The anchors below come from bob-cli `88a66f5a` and bob-plugins
  `8655c7f0`. Re-locate each symbol on current master before editing.
- **Identity.** The vault root is the exact vault-relative path `root.md`
  (`/`-normalized) in every repo. Never resolve it by basename: bob's `NoteIndex` and
  Obsidian's link resolver both fall back to unique basenames and would pick the
  `_generated/tag_pages/topic/root.md` tag page. Name things `vaultRoot*` in JS and
  `vault_root` in Rust. Never reuse the areas report's `kind: "root"`, the project
  `root: true` flag or its ROOT pill, or `[root:: NOTE]` vocabulary for this identity.
- **Fixtures.** Reserve `root.md` for the vault root. Where an existing test uses
  `root.md` as a generic parent and the new identity would change its meaning, rename it
  to `hub.md`. Known hits include bob-cli `tests/cli/props_contract.rs` and
  `tests/cli/capture/multi_target.rs`, plus several bob-plugins `scripts/test-*.cjs`
  suites (grep for them).
- **bob-plugins.** Edit fragment sources, never the generated `main.js`, and keep every
  hand-edited fragment at 1000 lines or fewer. For each plugin change:
  1. Bump the manifest per the repo convention.
  2. Run `npm run build`, `npm run build:check`, the focused suites, `npm test`, and
     `npm run docs:check`.
  3. Run `bob plugins sync` without `-F`. If it refuses an overwrite, follow `AGENTS.md`
     and `docs/develop/deployment.md`.
- **bob-cli.** Run `just check`. If you touch docs, also run `just docs-gen` and
  `just docs-check`. If a doc you edit is already over its word budget on the base, your
  net change must not grow it. Budget failures in untouched docs that reproduce on the
  clean base are recorded, not fixed.
- **Long commands and waiting.** Use `/sase_monitor` for long builds, real-app runs, and
  sweeps. Finish through `/sase_final`.
- **Beads.** Phase workers never create beads. Record `PROPOSED FOLLOW-UP:` notes on
  your own phase bead instead, including any baseline failure that reproduces on clean
  master (with exact commands and SHA). Run `sase bead epic-symbols <phase>` before
  closing.

## Rollout and version skew

- **Plugins may deploy at any time.** Without `root.md`, nothing claims the species. An
  old plugin with a migrated vault renders `root.md` as a plain note, which is still
  fully navigable from the authored paragraph.
- **`cli-root` lands before `vault-root`.** The vault phase verifies with a bob built
  from current master that includes `cli-root`. Build it in the bob-cli checkout with
  `cargo build --release` and call that binary explicitly. Never replace a host's
  installed bob; hosts track master on their own.
- **Old bob on a migrated vault is report-only.** Until a host updates, its
  `bob periods list -p` and nightly period check flag `all_time`'s parent, and its
  period JSON falls back to an `↑ org` label. An old bob would also accept an `@root`
  capture into `root.md`. `finish` checks that `root.md` holds no task lines.
- **New bob on an unmigrated vault.** For one train, the problems check accepts
  `[[org]]` or `[[root]]` as `all_time`'s parent, so the window between the two phases
  stays quiet. `finish` removes the `[[org]]` branch once a published release contains
  `cli-root`.

## Phase `cli-root`

1. **One identity module.** Add a small module (for example `src/native/vault_root.rs`)
   that owns the identity:
   - `VAULT_ROOT_STEM = "root"` and `VAULT_ROOT_PATH = "root.md"`;
   - `is_vault_root_path(relative)`, an exact match after separator normalization;
   - `is_vault_root_route(route)`, case-insensitive `root`, like `is_bank_hub_route`;
   - `LEGACY_VAULT_ROOT_STEM = "org"`, used only by the temporary problems acceptance.
2. **Periods** (commit as `feat(periods)!: …`):
   - `src/native/periods/problems.rs` (~line 168): the expected parent for `all_time` is
     `[[root]]`, and `[[org]]` is also accepted. Comment the acceptance as temporary and
     name `finish` as its owner. The `WrongParent` fix hint for `all_time` must say to
     set `parent: "[[root]]"`, because `bob periods migrate` does not rewrite
     `all_time`'s parent.
   - `scaffold.rs` (~lines 55 and 205): `parent: "[[root]]"` and the nav line
     `[[root|↑ root]]`.
   - `labels.rs` (~lines 144–149 and the test at ~230): `↑ root`.
   - `report.rs` (~line 759): the JSON fallback becomes
     `{"id":"root","path":"root.md","label":"↑ root"}`.
   - Update every period fixture and test that expects `org`.
3. **Props** (`src/native/props/roles.rs`):
   - Add `NoteKind::Root` with wire name `root`, matched by path beside the `bank.md`
     checks in both `resolve_note_context_without_discovery` and `resolve_note_context`,
     before any frontmatter classification.
   - Map it in `props/golden.rs`.
   - Role rules: `summary` and `aliases` stay loose. A `type` or `parent` key on the
     root keeps its value but carries a `diagnostic`: "root.md is the untyped vault
     root; identity is its path — remove `type:`" and "root.md is where every parent
     chain ends — remove `parent:`". Root has no settings, so `setting.*` ops refuse
     through the existing refusal for kinds without settings.
   - Check how each consumer handles an unknown `note_kind` (the bob-plugins Property
     Editor `298*` and the props contract readers). If any treats it strictly, mark the
     commit `!`. Otherwise it is additive.
   - Tests: an area-typed `root.md` is still `root`, `sub/root.md` is not, and the
     diagnostics appear.
4. **Capture refusal** (commit as `feat(capture)!: …`). Mirror the bank refusal
   everywhere it runs:
   - Add a `ROOT_HOLDS_NO_TASKS_CODE` constant (`root_holds_no_tasks`) beside
     `BANK_HOLDS_NO_TASKS_CODE`.
   - Add `root_holds_no_tasks_error()` in `capture_language/line.rs` with the message
     "root.md is the vault root and holds no tasks — capture to an area, a project, or
     @mac_inbox".
   - Add `root_task_home_refusal` beside `bank_task_home_refusal` in `capture/plan.rs`,
     with the same call sites and the same `is_album_guarded_task_kind` gate.
   - Add the live-preview diagnostic in `capture_parse.rs` beside the bank one. Its
     rewrite replaces `@root` with `@mac_inbox`, labelled "Capture to the inbox with
     @mac_inbox".
   - Identity is the route, whatever `root.md`'s frontmatter says and whether or not the
     file exists, so `@root` can never fall through to the tag page.
   - Tests: refusal with no write; `--dry-run` and `capture-parse` report the same code;
     an area-typed root is still refused; the rewrite span is correct.
5. **Mac Capture check.** Through `/sase_repo` (read only), confirm that Bob Mac Capture
   renders an unknown diagnostic code and its rewrite generically. Record a follow-up if
   it does not. Expect no Swift change.
6. **Docs.**
   - `docs/periods.md` (~lines 60 and 109–111): replace the `org` mentions.
   - `docs/reference/vault-format.md`:
     - fix the period table and the tree (~lines 775–835);
     - add a short **Vault root** contract: the path, untyped, parentless, taskless,
       `aliases: [org]`, every chain ends here, `@root` refused, identity by path.
   - `docs/capture.md`: the refusal.
   - `docs/props.md`: the `root` kind and its diagnostics.
   - `docs/reference/json-outputs.md`: the period fallback label.
   - Grep `docs/` and `src/` help text for `org.md`, `[[org`, and `↑ org`.
7. Run `just check`, `just docs-gen`, and `just docs-check`.

## Phase `card-core`

All paths are under `plugins/bob-ledger-tools/` in bob-plugins.

1. **Species** (`src/240f-plugin-property-card-species.js`): add `root` to
   `PROPERTY_CARD_KINDS` and the descriptor
   `{ kind: "root", word: "Root", tile: "medallion", icon: "tree-deciduous", band: "", temporal: false }`.
   Verify that the icon exists in Obsidian's bundled Lucide (`getIconIds()`) and fall
   back to `compass` if it does not.
2. **Precedence** (`src/240t-plugin-property-card-note-species.js`):
   - Add a pure `vaultRootIsPath(path)` that matches `root.md` exactly.
   - In `propertyCardNoteSpecies`, return `"root"` right after the bank check and before
     `noteCardPathExcluded`.
   - **Defensive single owner:** add `root.md` wherever `bank.md` is path-excluded, so
     no other species can ever mount on it. That includes `HOME_CARD_TYPE_NOTES` in
     `249b`, the nav-groups tree exclusions in `296h` (the `area.md` / `project.md` /
     `dash.md` lists), and the `noteCardPathExcluded` fallback. Grep `"bank.md"` across
     `src/` to find the rest.
3. **Registries.**
   - `240q` frontmatter ownership: root gates on `props_v1`, like bank.
   - The `240p` foot state, the `240c` host, and the title slot (`240e` / `240k`).
   - `240m` created: root joins the silent-missing kinds.
   - `240wn`: add `root` to `PROPERTY_CARD_CABINET_DEFAULT_TYPES`.
   - The `298*` Property Editor: map bob's `note_kind: root` to the generic editor with
     no settings, and show bob's per-row diagnostics. With an older bob that reports
     `note`, it is the same generic editor.
   - The `248m` `=` dispatcher: a root extension that focuses or adds `summary`.
4. **New fragments**, following the Notebook and Bank card pattern (`249g`–`249k`,
   `248cb`). Pick free names (for example `249x-plugin-root-card-model.js`, `-dom.js`,
   `-host.js`, `-foot.js`), register them in `src/fragments.json` and the `374*`
   exports, and keep each at 1000 lines or fewer.
   - **Model (pure).**
     - Inputs: path, frontmatter, confirmed source, an areas-report snapshot, the period
       helpers, a clock, and an injected exists-by-path function.
     - Output: a frozen spec with `title`, `dek`, `lint`, `life` (`[{label, path, hue}]`
       or `null`), `time` (`[{label, path, exists, today}]`), and `ring` (hues or
       `null`).
     - Top-level areas are the areas report's depth-1 areas (equivalently, the depth-0
       rows of its root catalog), whatever note the sentinel is.
     - Never throws.
   - **DOM.** The medallion and ring, kicker, title, dek or ghost, lint chip, and the
     LIFE and TIME rows. Row labels are small caps. Chips reuse the family's chip
     metrics and are rendered as internal links: Obsidian's `openLinkText` with
     `newLeaf` on Mod, and the `hover-link` event for page preview.
   - **Host.** Reuse the shared property-card host lifecycle and title-slot adoption, as
     the Notebook and Bank cards do. Subscribe to the areas report service (`241ag`),
     metadata changes for `root.md` and the period notes, and the existing day-change or
     minute ticker (`165`) for the midnight rollover.
5. **CSS** (`styles.css`): style the medallion tile, the conic ring (built from hue
   variables in JS), the rows, the chips, the dashed missing chip, and the today accent.
   Cover narrow-pane wrapping, light and dark themes, and `forced-colors`. Scope
   everything under `[data-card-kind="root"]`.
6. **Visual iteration.** Add root fixtures (warm, cold, missing week, stray `parent:`)
   to `scripts/preview-property-cards.cjs`. Render light/dark × narrow/wide, inspect
   every image, and iterate until the card reads calm and sits level with its sibling
   cards. Retain the final renders with `sase artifact create --bead`.
7. **Tests** (new focused suites beside `test-ledger-tools-notebook-card*.cjs`):
   - **Species precedence.**
     - `root.md` claims, and still claims when it carries `type: "[[area]]"`.
     - `sub/root.md` and `_generated/tag_pages/topic/root.md` never claim, with the
       canonical file both present and absent.
     - Bank stays first.
   - **Model.**
     - A cold or failed report gives no LIFE row and a neutral ring.
     - A missing week note gives a dashed chip.
     - The ISO edge dates (2026-12-28 → 2026-W53; 2027-01-01 → 2026-W53) are right.
     - Lint chips appear for `type:` and `parent:`.
     - The title falls back H1 → alias → stem.
   - **DOM**, plus a **host** fail-open matrix: Source, embed, hover, canvas, print,
     mobile, damaged evidence, and `props_v1` absent or pending.
   - **Passive:** no spawns, no vault writes.
8. **Docs** (bob-plugins `docs/`):
   - a new `root-card.md` plus its `nav.yml` entry;
   - the exclusion note in `area-and-project-cards.md`;
   - the root kind in `property-editor.md`;
   - the family list in the develop architecture page;
   - the `org.md` mention in `bob-ledger-tools.md` (~line 631).
9. Build, test, and sync per the shared rules.

## Phase `nav-root`

The work is in `plugins/bob-navigation-hotkeys/` in bob-plugins.

1. **Open vault root.** Add command `open-vault-root` ("Open vault root") beside
   `open-parent-note` in `src/490-plugin-lifecycle.js`.
   - It opens exactly `root.md` through `app.vault.getAbstractFileByPath("root.md")`,
     never through link resolution, which could pick the tag page. Leaf behavior matches
     `openParentNote`.
   - When the file is missing, it shows the Notice "No vault root yet — root.md is
     missing".
2. **Default hotkey: Ctrl+Alt+-.** It sits beside the Ctrl+- / Ctrl+= / Ctrl+Shift+-
   parent/child trio as "climb all the way".
   - Confirm it conflicts with neither the vault's `.obsidian/hotkeys.json` nor
     Obsidian's built-in defaults.
   - Confirm it can fire on macOS, where Option changes `event.key`, by checking how
     Obsidian's hotkey matcher handles Alt combos.
   - If it cannot fire reliably, ship the command unbound and say so in the docs.
3. **At the root.** In `openParentNote` (`src/630-plugin-vim-link-and-leaves.js`, ~line
   893), when the active file is exactly `root.md`, show "Already at the vault root"
   instead of "No parent link found".
4. **Tests:** the command opens the canonical file (not the namesake); the missing-file
   Notice; the at-root Notice; the hotkey registration.
5. **Docs:** `docs/bob-navigation-hotkeys.md`. Then build, test, and sync.

## Phase `card-cabinets`

All paths are under `plugins/bob-ledger-tools/` in bob-plugins.

1. **Branches provider.** Add a new fragment modeled on the derived Prose cabinet
   (`src/241tc-plugin-cabinet-prose.js`), registered through `240wc`.
   - **Where it applies:** only on the `root` species.
   - **Rows:**
     - Membership: every note whose `parent:` resolves to exactly `root.md`, through the
       shared tree and children index the Prose cabinet uses. Exclude:
       - `all_time.md` (it is in TIME);
       - notes whose local type is `[[area]]` (they belong to LIFE);
       - the shared path exclusions (`_templates/`, `_conflicts/`, `done/`).
     - Label: the nav-groups ring label rule (`title:`, else alias, else stem). Dek: the
       child's one-line `summary:`, or a `＋ Add summary` ghost that opens the Property
       Editor on that child's `summary`.
     - Order: by folded label.
   - **Header:**
     - `count` is the number of rows; `summary` reads `N notes · label, label…`
       (truncated).
     - The attention chip `no summary +N` appears when any row lacks a summary.
   - **Lifecycle:** keep the last warm snapshot during cold windows, like `241tc`. A
     host never seen warm gets no cabinet, never `0 notes`.
   - It makes no claim, hides nothing, has no Sync action, and never writes.
2. **Areas on the root.** Widen the host-catalog eligibility in `241al` (~line 226:
   `species !== "area" && species !== "project"`) to include `root`, but only when the
   areas report lists a catalog whose `path` is `root.md`. Absorption, Sync, and
   problems reuse the existing machinery (`240wg` / `240wh` / `240wj`). Before the
   re-root, no such catalog exists, so nothing changes.
3. **Stack order** on the root: Areas, Branches, Properties. Branches is the bottom-most
   content cabinet, below every catalog-backed one, and above configuration cabinets
   (the root has none).
4. **Defaults** (`240wn`): add the cabinet kind `branches` alongside the existing kinds.
   `all:` semantics stay unchanged. Branches has no `all:` entry in Bryan's config, so
   it starts closed.
5. **Tests:**
   - Extend the cabinet suites (`test-ledger-tools-cabinets-*.cjs`, `-prose.cjs` as the
     model).
   - **Exactly once:** a fixture with top-level areas as direct children, `all_time`,
     `type`, and a stray proves every direct child appears once across LIFE, TIME, and
     Branches when warm, and at most once when cold.
   - The no-summary chip and ghost.
   - The namesake tag page never becomes a child.
   - Areas absorption from a fake report naming `root.md`.
   - Keys `-1`, `-2`, and the `--` ladder.
   - Passive paint.
6. **Docs:** in `cabinets.md`, the Branches kind, the `root` card type, and the
   `cabinets: root:` keys; in `root-card.md`, the cabinets section. Then build, test,
   and sync.

## Phase `vault-root`

Read `obsidian.md` first. Use a bob built from current master that includes `cli-root`
(see the rollout section).

1. **Baseline.**
   - Confirm `bob vault-sync status --json` is healthy.
   - Check `git -C ~/bob status` for unrelated in-flight edits to the touched notes.
     Stop and record if there are any.
   - Save baselines of `bob periods list -p`, `bob areas list -f json`,
     `bob areas check`, and `bob props show all_time.md`.
   - Record `rg -n '\[\[org(\]\]|\||#)'` over `~/bob`, excluding `.bob/`, `_conflicts/`,
     and `_meta/`. Expect 20 files.
2. **Rename and rewrite the root.** `mv ~/bob/org.md ~/bob/root.md` (plain `mv`;
   vault-sync commits). Then replace its whole content with exactly:

   ```markdown
   ---
   summary:
     Every note's parent chain ends here — life in areas, time in periods, kinds in
     types.
   aliases:
     - org
   ---

   # Bugyi’s Obsidian

   The root of the Bob vault: every note's `parent:` chain ends here. Life is organized
   into [[area|areas]], time into [[all_time|periods]], and notes into [[type|types]];
   the zorg-era hubs rest in [[legacy_org]]. Day-to-day work happens on [[dash]].
   ```

3. **Create `legacy_org.md`.** Its frontmatter holds `parent: "[[root]]"`, then
   `summary: Zorg-era hub notes from the old org.zo root, kept for history.`, then the
   seven zorg provenance keys moved verbatim from the old `org.md`. Its body is
   `# Legacy org`, one sentence saying these hubs hung from the old `org.md` root and
   moved here on the migration date, and the old jumper table as a plain list
   (``- `0` [[horizon]] — Horizons of Focus`` …
   ``- `U` [[tick]] — Tickler Files (legacy)``), every row kept.
4. **Re-parent.** Make byte-careful frontmatter edits that touch only these lines:
   - `type.md`: `parent: "[[root]]"`, plus
     `summary: The kinds of Bob notes; each child is a type: value other notes point at.`
   - `all_time.md`: `parent: "[[root]]"` and its nav line `[[root|↑ root]]`.
     `bob periods migrate` does not rewrite this parent.
   - The 14 zorg hubs (`fake_zo_data`, `horizon`, `howto`, `log`, `math`, `maybe`,
     `nozo`, `projects`, `query`, `template`, `term`, `tick`, `ticktock`, `z_key`):
     change unquoted `parent: [[org]]` to `parent: "[[legacy_org]]"`.
5. **Templates.** In `_templates/new_note.md` and `_templates/new_prose.md`, replace
   `'[[org]]'` with `'[[root]]'`. New unfiled notes then surface in Branches with the
   no-summary chip, which is the intended nudge.
6. **Bryan's `bob.md` lines.** Make text-only edits, with no status, field, or date
   changes. Edit by hand, because a find-and-replace would turn the first line into
   "Migrate [[root]] to [[root]]".
   - `^migrate-org-root`: "Migrate org.md to [[root]]!"
   - `^ch-jumper-keymaps`: "(see [[legacy_org]])"
   - The 2026-06-07 note bullet: "instead of org.md".
7. **Delete `Untitled 3.md`** (empty, with no inbound links).
8. **Converter manifest.** Remove the `org.zo` line (~3886) from
   `_meta/migration/selected_sources.txt`. That file is the converter's input manifest;
   `skipped_sources.txt` is an output report and stays untouched.
9. **Verify.**
   - **Links:** the `rg` from the baseline returns nothing.
   - **Periods:** `bob periods list -p` reports no `all_time` parent problem.
   - **Areas:** `bob areas list` and `bob areas check` match the baseline.
   - **Props:** `bob props show root.md` reports `note_kind: root` with no diagnostics.
   - **Capture:** `bob capture --dry-run "@root Buy stamps"` refuses with
     `root_holds_no_tasks`.
   - **Idempotence:** a second pass of steps 2–8 changes nothing.
   - Diff every output against its baseline, and treat any unexplained change as a phase
     failure.
10. Let vault-sync commit, then confirm with `bob vault-sync status --json` that the
    change was published. Record before and after summaries on the phase bead. This
    phase changes no repository.

## Phase `card-proof`

**Setup.**

- Use a bob built from current bob-cli master, passed through `BOB_BIN` and the runner's
  `BOB_CLI_DIR` / provenance contract.
- Use an isolated Obsidian profile and process with a disposable Git vault. If the run
  uses another host, first read the tailnet reference memory.
- Extend `scripts/obsidian-home-cards-e2e*.cjs`, `scripts/obsidian-cabinets-e2e*.cjs`,
  and `scripts/obsidian-frontmatter-takeover-e2e*.cjs`; never manufacture ownership in
  tests.
- The fixture vault holds:
  - `root.md` exactly as `vault-root` writes it, `legacy_org.md`, `type.md`,
    `all_time.md`, and the current period chain;
  - six top-level areas with hues;
  - a stray child without a summary;
  - the `_generated/tag_pages/topic/root.md` namesake.

**Required evidence.**

| Concern            | Evidence                                                                                                                                                                                                             |
| ------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Normal takeover    | LP and Reading: exactly one card, one title, one foot, native Properties hidden, and the H1 hidden while the card is mounted.                                                                                        |
| Identity           | The namesake never mounts a card. `type: "[[area]]"` on `root.md` still yields only the Root Card, with the lint chip and bob's Property Editor diagnostic.                                                          |
| Data states        | A warm report gives LIFE chips and a hue ring. A cold or failed report gives no LIFE row and a neutral ring. A missing week note gives a dashed chip that opens nothing. The midnight rollover moves the today chip. |
| Cabinets           | Branches lists `type`, `legacy_org`, and the stray, with `no summary +1`. Exactly-once holds. Keys `-`, `-0`, `-1`, `--`, `=`, `+`, and Esc / `q` / Ctrl+`[` all work.                                               |
| Navigation         | Open vault root (command and Ctrl+Alt+-) opens the canonical file from deep notes. Ctrl+- on `root.md` shows the at-root Notice. LIFE and TIME chips open, Mod+click opens a tab, hover previews.                    |
| Native restoration | Source, embed, hover popover, canvas, print, mobile emulation, bad YAML, source/cache mismatch, a path change, a failed mount, and unload. Check each at the transaction or frame boundary.                          |
| Capability         | `props_v1` pending, absent, or failed; an old bob that reports `note` for `root.md`; stale or late replies.                                                                                                          |
| Passive            | Protected fixture hashes stay unchanged. Lifecycle probes are allowed; paint-, cabinet-, or resize-triggered subprocesses are not.                                                                                   |

**Screenshots.**

- Capture light/dark × narrow/wide in LP and Reading for the Root Card, cold and warm,
  beside a representative Area Card and Bank Card for family consistency.
- Inspect every image and record a verdict, size, and digest for each.
- Fix visual drift: ring crispness, tile alignment, chip wrapping, row-label baseline,
  and cabinet header rhythm.

**Evidence and repairs.**

- Retain the raw and inspected reports, screenshots, console logs, source, binary, and
  plugin hashes, and the exact commands, with `sase artifact create --bead`.
- Offline self-tests or a skipped real-app run are not acceptance.
- Repair defects this epic caused in bob-plugins (build, test, sync), then rerun the
  affected rows.
- The phase closes only on GO. Unrelated baseline failures become follow-ups with a
  reproduction on clean master.

## Phase `finish`

1. **Skew cleanup.** If a published bob-cli release already contains the `cli-root`
   commits, remove the temporary `[[org]]` acceptance and `LEGACY_VAULT_ROOT_STEM` in
   `periods/problems.rs`, with tests. Check the release-plz tag or crates.io against
   `git merge-base`. Otherwise record a `PROPOSED FOLLOW-UP:` to remove them after the
   next train.
2. **Vault guard.** Confirm `root.md` holds no `#task` lines, since an old bob could
   have accepted an `@root` capture. Confirm `rg -n '\[\[org(\]\]|\||#)'` over the live
   vault (same exclusions) is still empty.
3. **Docs sweep** in both repos.
   - `rg -n 'org\.md|\[\[org|↑ org'` over `docs/`, `src/` help text, and bob-plugins
     `docs/` should return only intentional history.
   - Cross-link `docs/reference/vault-format.md` (Vault root) and bob-plugins
     `root-card.md`.
4. **Memory.** Do this per the accepted decisions only, with `/sase_memory_write`. Write
   the text to match what actually shipped: re-read `root-card.md` and the landed code
   first. Then run `sase memory init`, `just docs-gen` (which regenerates the glossary
   page), and `just docs-check`.

   > [!decision] glossary_updates Edit the glossary web, one strand at a time:
   >
   > - **`glossary:root-card` (new).** Term **Root Card**, aka _vault root card_. Use
   >   the draft below, adjusted to the shipped behavior. Its first sentence must
   >   disambiguate it from the other meanings of "root".
   > - **`glossary:period-note`.** `all_time`'s parent becomes `root` (today it says
   >   "and `all_time`'s is `org`", which this epic makes false).
   > - **`glossary:property-card`.** Add `[[root-card]]` to the family list, plus one
   >   sentence: the path-canonical `root.md` vault root is untyped and taskless, its
   >   one Root Card gates on `props_v1`, and `=` focuses `summary`.
   > - **`glossary:cabinet`.** Add Branches on the [[root-card]] (derived direct
   >   children, summary ghost, no-summary chip, stands in for no callout) and Areas on
   >   the root card when `root.md` stores the catalog.

   > [!decision] vault_root_record Add `decisions:vault-root-is-path-canonical` in the
   > web's record format:
   >
   > - **Applies to:** bob-cli, bob-plugins, the vault, and Mac Capture via its
   >   thin-client contract.
   > - **Claim:** `root.md` is the vault's one untyped, parentless, taskless terminus,
   >   identified by its exact path, with one card owner, and `@root` refuses tasks.
   > - **Rejected:**
   >   - a `root` type;
   >   - the Area type;
   >   - `bob.md`, `home.md`, or `dash.md` as the root;
   >   - `=X` jumpers;
   >   - star topology;
   >   - a persistent `org.md` stub or symlink;
   >   - vault-wide rollup cabinets.
   > - **Cost:** "root" is overloaded, and `@root` refuses.
   > - **Reopens when:** a second vault exists, or the root must become configurable.
   > - **Evidence:** the research ref, this plan, and the landed commits.
   >
   > Without this decision, record nothing.

   Glossary draft (Root Card):

   > The [[property-card]] for the vault's one root note, `root.md` at the vault root
   > (formerly `org.md`), where every `parent:` chain ends. Like the [[bank-card]]'s
   > hub, it is identified by its exact path, never by a `type:`. It is untyped,
   > parentless, and taskless, and a stray `type:` never hands it to another card. A
   > medallion tile bearing a tree, ringed by one arc per top-level area in that area's
   > hue, and a `ROOT` kicker name the species. The title comes from the eligible H1,
   > first alias, or stem; there are no crumbs and no walk rail. The authored `summary:`
   > is the dek, with a `＋ Add summary` ghost when it is missing. LIFE shows each
   > top-level area as a hue-dot chip from the cached areas report. TIME walks down from
   > All time through this year, quarter, and week to today, opening only notes that
   > exist. Above the Properties [[cabinet]] foot sits Branches, a derived list of every
   > other direct child with its summary, so each direct child appears on the card
   > exactly once. When `root.md` stores the `[!areas]` catalog, an Areas cabinet
   > absorbs it. No Today, Ready, or lane counts appear; `dash` owns operations. `-`
   > arms the cabinet pick, `=` focuses `summary`, and `+` opens the Property Editor.
   > **Open vault root** (Ctrl+Alt+-) reaches it from anywhere. Painting reads local
   > metadata, confirmed source, and cached reports, and never writes or spawns bob.
   > Missing data stays absent, never zero, and uncertain evidence restores native
   > Properties. `@root` refuses task capture. Not a [[root-parent]], a `root: true`
   > project or its ROOT pill, a `[root:: NOTE]` field, the `area.md` type note, or
   > `dash.md`. See `docs/reference/plugins/root-card.md`.

5. **Follow-ups.** Record these as `PROPOSED FOLLOW-UP:` notes:
   - the scoped "every note reaches root" report (research Phase E) and its single quiet
     chip;
   - Bryan may close `^ch-jumper-keymaps` as superseded by Open vault root;
   - `^migrate-org-root` is ready for Bryan to close.

## Phase `reroot`

This phase plans first and implements nothing before approval.

1. Read the decisions roster (`sase memory read roster:decisions`), the research's
   re-root section and lead correction 4, and this epic's landed state.
2. Author and propose a plan, most likely an epic, through `/sase_plan`. Approval of
   that plan is Bryan's explicit yes. If he rejects it, record the rejection on this
   bead and close it; v1 stands complete.
3. The plan must cover at least:
   - **bob-cli.**
     - `areas/graph.rs` resolves the sentinel as exact `root.md` rather than the bare
       `[[area]]` link.
     - It accepts legacy `[[area]]` top-level parents for one train, with a soft
       `area_parent_legacy_root` teaching finding.
     - Update the `notebooks/snapshot.rs` root candidates.
     - Update the theme-hue top-level-area resolution (`pomodoro_themes/hue.rs` and its
       inputs).
     - `bob areas sync` moves the `## Areas` catalog onto `root.md`. Bob never touches
       callouts on untyped non-sentinel notes, so the plan removes the orphaned section
       on `area.md` by hand.
   - **Sequencing.**
     - Athena runs nightly `bob areas sync`, so the vault edit waits until athena's
       installed bob includes the CLI change.
     - Check apollo and the Mac through the tailnet route.
   - **bob-plugins.**
     - `296h` gives top-level areas a real `↑ root` stop.
     - `249b` keeps dropping the sentinel from crumbs.
     - Confirm `241ag` reads the root path from the report.
     - The Areas cabinet on the root (built in `card-cabinets`) goes live.
     - Bryan's chezmoi config gains `cabinets: root: { areas: open }` (open with
       `/sase_repo`).
   - **The vault.**
     - Rewrite the six parents in one pass, then run `bob areas sync`.
     - Update `root.md`'s paragraph.
     - Verify that area hues, Ready caps, root-parent attribution, `@route`s, and Stats
       roots are unchanged.
   - **Memory decisions**, authored with `/sase_memory_write`:
     - a new `decisions:areas-hang-from-the-vault-root` that partly supersedes
       `decisions:theme-hue-is-config-pin-exempt-area-hash` (its "(parent `[[area]]`)"
       clause);
     - `glossary:area-note` (top-level parent and root catalog host);
     - `glossary:root-card` (Areas cabinet live).
