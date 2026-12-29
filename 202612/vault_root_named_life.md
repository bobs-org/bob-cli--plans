---
tier: epic
title: 'Vault root: root.md becomes life.md, and config names the file'
goal: 'Bryan''s vault root is `life.md`. One key in Bob''s config, `vault.root_file`,
  names it for both bob and the Obsidian plugins, so a later rename needs no code
  change.

  '
decisions:
  vault_move:
    ask: Who renames root.md in the vault?
    choices:
      bryan: You press F2 in Obsidian and fix two templates from a checklist; no agent
        edits the vault
      agent: The cutover agent renames the file and edits the notes listed in this
        plan
    default: bryan
    why: The task bead forbids vault edits, so only your explicit choice should lift
      that.
    answer: agent
  glossary_updates:
    ask: Update the eight glossary strands that name root.md?
    default: true
    memory:
    - glossary:root-card
    - glossary:root-note
    - glossary:root-album
    - glossary:area-note
    - glossary:album-note
    - glossary:property-card
    - glossary:cabinet
    - glossary:period-note
    corrects: The [[property-card]] for the vault root, `root.md` (formerly `org.md`),
    answer: true
  decision_record:
    ask: Record that config names the vault root, and mark the four records it partly
      replaces?
    default: true
    memory:
    - decisions:vault-root-file-is-configured
    - decisions:vault-root-is-path-canonical
    - decisions:areas-hang-from-the-vault-root
    - decisions:root-albums-hang-from-vault-root
    - decisions:route-scopes-cover-task-homes
    corrects: '`root.md` is the vault''s one untyped, parentless, taskless'
    answer: true
phases:
- id: cli-name
  title: bob reads the vault root's file name from config
  depends_on: []
  size: medium
  description: 'cli-name: resolve `vault.root_file` in bob-cli, key three caches by
    the name, rehearse host mismatches and add a host probe.'
- id: plugins-name
  title: The Obsidian plugins read the same key
  depends_on: []
  size: medium
  description: 'plugins-name: replace the hard-coded root.md in bob-ledger-tools and
    bob-navigation-hotkeys with the configured name, and relabel the Root Card and
    its LIFE row.'
- id: cutover
  title: Rename the note, switch the config, and update memory
  depends_on:
  - cli-name
  - plugins-name
  size: medium
  description: 'cutover: wait for every host, move root.md to life.md, set `vault.root_file:
    life`, verify against a baseline, then update the glossary and decision records.'
proposed_by: bbugyi200.apollo.bob-cli-19o--review
proposed_with: codex/gpt-6.3-astra
parent_bead: bob-cli-19o
decided_by: reviewer
decided_via: tui
create_time: 2026-12-28 16:18:02
status: done
bead_id: bob-cli-19o.1
---

- **PROMPT:** [prompts/202612/vault_root_named_life.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/vault_root_named_life.md)
- **BEAD:** [bob-cli-19o.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-19o/bob-cli-19o.1.md)

# Plan: the vault root becomes `life.md`, and config names it

## Verdict: agree, with three conditions

**Why the rename is right.** "Root" has a precise meaning in Bob: a root note is an
area, or a project that reports for itself. `root.md` is neither, so its name points at
the wrong concept. The word is also used by root parents, `root: true`, `[root:: NOTE]`,
the `@5` root scope, and the ROOT pill. Renaming the file removes the one use that
contradicts the others.

`life` also says what the note holds. Ten of its 13 direct children are life content:
seven areas and three albums. `dev › life` reads naturally, and Bob's docs already call
areas "life areas".

There is a practical gain too. The vault has a second `root.md`, the generated tag page
`_generated/tag_pages/topic/root.md`, so a broken `[[root]]` link can open the wrong
note. Nothing in the vault is named `life`.

**What is wrong with it, and what the plan does.**

| Objection                                                                                                                                      | Response                                                                                                             |
| ---------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| The Root Card already has a **LIFE** row, meaning the top-level areas. A LIFE card with a LIFE row is a new ambiguity.                         | Condition 1: the row becomes **AREAS**.                                                                              |
| "Life" does not say "top of the tree", and `type.md`, `all_time.md`, and `legacy_org.md` are not life content.                                 | Condition 2: "vault root" stays the name of the role in docs, help, and errors, as in "life.md is the vault root".   |
| This is the second rename in four weeks (`org.md` became `root.md` on 2026-12-02), and that one took an epic because the name was compiled in. | Condition 3: ship config support first. Future moves still need link updates and a coordinated switch on every host. |
| The other uses of "root" remain.                                                                                                               | Accepted. They agree with each other.                                                                                |

**Alternatives.** `home.md`, `bob.md`, and `dash.md` already have other jobs. `top.md`
and `index.md` are clear about position but say nothing about content. Leaving `root.md`
and improving the docs would not fix the name Bryan sees every day.

## The config key

```yaml
vault:
  root_file: life # the note every parent chain ends at, without .md
```

- **Name.** `root_file` matches the task's own words. `vault_root` would read as the
  vault directory, which bob's help already calls the "Bob vault root". `root_note`
  would repeat the confusion this task is about.
- **Default.** An unset key means `root`. Existing vaults need no migration.
- **Valid values.** After trimming, require a string matching `^[a-z0-9_][a-z0-9_-]*$`
  with a letter. Reserve `area`, `project`, `type`, `bank`, `dash`, `all_time`, `inbox`,
  `mac_inbox`, `gmail_inbox`, `gkeep_inbox`, and `meet_inbox`. These have other jobs,
  including default write destinations. Both repos test the reserved names and these
  examples.

  | Valid                              | Invalid                                                                      |
  | ---------------------------------- | ---------------------------------------------------------------------------- |
  | `root`, `life`, `my_life`, `top-1` | empty, `Life`, `life.md`, `a/b`, `2026`, `bank`, `all_time`, `42` (a number) |

- **Identity stays an exact path.** Match top-level `<root_file>.md` after normalizing
  separators and leading `./`. Never fall back to a nested namesake. Keep route and
  link-target comparisons case-insensitive. Leave digit scopes intact.
- **Location.** Use Bob's `config.yml` on each host. Respect a nonblank
  `BOB_CONFIG_FILE` first, then `XDG_CONFIG_HOME/bob/config.yml`, then
  `~/.config/bob/config.yml`. Check that Obsidian and its bob subprocess read the same
  file.

**Role words do not change.** Keep `note_kind: root`, codes like `area_root_missing` and
`root_holds_no_tasks`, `cabinets.root`, **Open vault root** and its command id, and the
glossary terms Root Card and Root Album.

**JSON checks for both phases.** With `root_file: life`, keep the same keys and types.

| Report     | Follows the file                                                                                                            | Stays the same                                                                                                    |
| ---------- | --------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| Areas      | `root.path` and catalog `path` are `life.md`, `root.stem` and catalog `host` are `life`, direct area parents link to `life` | Catalog `kind: root`, depths and hues                                                                             |
| Root album | `parent` and `owner` are `life`                                                                                             | `parent_kind: root`, `root_album: true`, `root: null` and `walk_by_origin: root_default` for an omitted `walk_by` |
| Capture    | Direct area targets have `parent: life`. Root album targets and previews have `owner: life`                                 | Scoped `role: root`, album field `kind: root`, no vault root in breadcrumbs                                       |
| All time   | `links.parent.path` is `life.md` and its label is `↑ life`                                                                  | `links.parent.id` is `root`                                                                                       |

## Governing decisions

- `decisions:vault-root-is-path-canonical` and
  `decisions:areas-hang-from-the-vault-root` both reopen when "the root must become
  configurable". This plan is that reopening. The note stays untyped, parentless, and
  taskless, with one card owner.
- `decisions:root-albums-hang-from-vault-root` and
  `decisions:question-answers-file-under-their-root` keep the two album schemas.
  `values: root` means root parents. Under
  `decisions:album-tracks-are-stored-projections`, only `bob albums sync` writes track
  pages.
- `decisions:route-scopes-cover-task-homes` excludes the configured path from home rows.
  Keep `bank.md` separate under `decisions:bank-hub-is-path-canonical-never-area`.
- `decisions:theme-hue-is-config-pin-exempt-area-hash`: a top-level area is still one
  whose parent is the vault root, so hues must not move.
- `decisions:cabinets-absorb-catalogs-at-render-time` and
  `decisions:tree-notes-walk-sibling-rings`: the stored `[!areas]` callout moves with
  the file, and rings and the `↑` stop keep their behavior.
- `decisions:capture-keystrokes-have-latency-budgets`: `cli-name` touches the
  `capture-parse`, `capture-complete`, `capture-targets`, and `capture --dry-run` lanes,
  so it reports the bench before and after.
- `decisions:mac-capture-is-a-thin-client`: only fixtures in Bob Mac Capture mention
  `root.md`. No Swift change is expected. Check the installed Mac binary under
  `decisions:mac-bob-comes-from-ci-builds`. A successful install can trail master.
- `decisions:bob-cli-releases-ride-a-daily-train`: never edit the `Cargo.toml` version
  or `CHANGELOG.md`. Preserve the default CLI and JSON contracts. No `!` is expected.

## Shared rules

- Anchors come from bob-cli `c700874a2` and bob-plugins `d7f49fdd`. Re-locate each
  symbol before editing.
- Open bob-plugins and chezmoi with `/sase_repo`, and read each repo's `AGENTS.md`
  first.
- Read `docs.md` before editing help or documentation. Regenerate derived pages.
- Leave the legacy `[[area]]` and `[[org]]` allowances alone. `bob-cli-tj` and
  `bob-cli-tm` own their removal.
- Bead `bob-cli-19o` forbids vault edits. Use isolated fixtures and read-only checks.
  Only Bryan's explicit `vault_move = agent` choice allows the listed note edits in
  `cutover`. Never run live `bob capture` without `--dry-run`.
- Run long commands through `/sase_monitor`.
- Phase workers record `PROPOSED FOLLOW-UP:` notes on their own bead and create no
  beads.

## Phase `cli-name` (bob-cli)

1. **Config.** Add `src/native/config/vault.rs` and wire it into `config/mod.rs`. As in
   `day_timezone.rs`, a missing file or unparseable document means unset. Report other
   read errors. In valid YAML, reject a malformed `vault` block or invalid `root_file`
   with the key, value and file. Validate beside `validate_day_timezone`. Share one lazy
   parse with timezone. `bob __complete` bypasses that startup check in `src/runner.rs`,
   so resolve the same name on its worker and preserve quiet failure.
2. **Identity module** (`src/native/vault_root.rs`).
   - Replace the two constants with `stem()` and `path()`, resolved once per process,
     and add one helper for the display label (`life` gives `Life`).
   - `is_vault_root_path`, `is_vault_root_route`, and `is_vault_root_link_target` keep
     their signatures.
   - Unit tests must never read the developer's real config: under `cfg(test)` the name
     is `root` unless a scoped, thread-local override sets it.
3. **Call sites.** Use the identity module for the following paths, labels and messages.
   - `areas/graph.rs` (`is_root_target`, three messages) and `areas/output.rs`
   - `pomodoro_themes/scan.rs` (`root_area_hue`)
   - `highlights_ref/note_snapshot/transclusion.rs` (`parent_label`)
   - `completion/providers.rs` (`album_parents`)
   - `bank/flag.rs` (two checks)
   - `periods/{scaffold,problems,report,labels}.rs`
   - `albums/registry.rs` (parent path and owner), `albums/create.rs` (parent link and
     hints), `albums/update/ops.rs`, `albums/output.rs` (group heading and `🌳 ROOT`
     slice badge), and `albums/cli.rs` (use “vault root” in list and create help)
   - `records/root.rs`, `props/roles.rs`, `capture_language/line.rs` and
     `capture_parse.rs`. Both bare-album refusals currently suggest the owner as a task
     destination. Keep the owner in JSON, but never suggest tasks go to the taskless
     vault root.

   Audit
   `rg -i '"root"|root\.md|\[\[root|@root\b|↑ root|🌳 root|VAULT_ROOT_(STEM|PATH)' src`.
   Keep defaults, legacy names and roles. Fix stale comments about the configured file.

4. **Caches.** Three stored facts change even when only config changes. Include the stem
   in these cache inputs without flushing unrelated data.
   - `pomodoro_themes/defaults.rs` checks the saved stem alongside `VERSION` before
     reusing `area_hue`. The separate theme history and known keys do not store it.
   - `task_status_hooks/facts.rs` includes it alongside the existing Tasks settings
     fingerprint for `reconcile-facts` (`area_hue`).
   - `notebooks/snapshot.rs` uses the same augmented `SNAPSHOT_INPUT` for read-only and
     writable `snapshot-facts` loads (`retained_body`).
5. **The old name after a switch.** With `root_file: life`, `root` is an ordinary name.
   - A task at `@root` targets top-level `root.md` and can create it. Never redirect to
     `life.md` or the tag page. See `tests/cli/capture/routing.rs`.
   - With only the generated namesake, an otherwise valid `albums create` under `root`
     refuses. Give the configured path in both missing and unsupported parent hints.
6. **Host probe.** Add `vault-root-file` to `scripts/dev/bob-host-currency`. Give it a
   throwaway vault with `life.md` and one `[[life]]` area. Point `BOB_CONFIG_FILE` at a
   test config with `vault.root_file` set to `life`. Follow `areas-vault-root` for
   isolation. Require `root.path = life.md` and `counts.top_level = 1` in
   `bob areas list -f json`. Cover the probe in `scripts/dev/test_bob_host_currency.py`.
7. **Tests.** Keep default behavior fixtures. With `root_file: life`, test the shared
   JSON table, areas list/check/sync, album create/list/sync, props, period scaffolds
   and problems, breadcrumbs, hues, shell completion and bank flags. Include a decoy
   `root.md`, nested `sub/life.md` and the generated namesake. Test `@life` in
   `capture-parse` and dry run even with a stray area type or missing file. Check the
   `@mac_inbox` rewrite and configure `@5` for root roles. Compare the full registry
   with `records/context.rs` route previews. Test the validation table and flip only
   config between warm cache loads.

   Rehearse both directions of config mismatch in fixtures. Use both root album schemas,
   an automatic walk whose order differs from title order, and a Choices track. Compare
   `bob albums sync -d -f json` and valid record capture dry runs with matched controls.
   Check index, walk, track edits and removals separately. Record any proposed writes
   and refusals. Restore agreement and verify the original plans.

8. **Docs.**
   - `docs/reference/configuration.md`: the `vault` key.
   - `docs/reference/vault-format.md`: the Vault root section says config names the file
     and gives the rename steps (pause writers, move and retarget links, sync, set the
     key on each host, reload clients, verify). Warn that a stale `@root` can create a
     note.
   - The other pages that name `root.md` (areas, records, periods, capture, props, bank,
     snapshots, questions, ref, agents, task-types, `guides/ask-a-question.md` and
     `reference/capture-syntax.md`) say "the vault root" and mention the file name only
     where the reader needs it.
   - Run `just docs-gen` and `just docs-check`.
9. **Finish.** Run `scripts/dev/bench_capture` before and after. A budget miss or
   regression over 20% blocks landing. Run `sase tool run check`. Commit as
   `feat(vault): let config name the vault root note`.

## Phase `plugins-name` (bob-plugins)

1. **One identity fragment.** Register byte-identical copies in both
   `src/fragments.json` lists just after `011-shared-config-snapshot-twin.js`. Resolve
   the name at module load before any frozen tables are built. Reload Obsidian to pick
   up changes.
   - Read `vault.root_file` through `sharedConfigSnapshot`. Pass the explicit config
     override as `configPath` when set. The snapshot handles XDG and home defaults.
   - Apply the shared validation table. Expose `vaultRootPath()`, `vaultRootStem()`,
     `vaultRootLabel()` and `vaultRootIsPath()`. Move the existing path normalization
     and predicate from `249za` so each is defined once.
   - A missing, unreadable, or invalid value means `root`. An invalid value also logs
     one warning. Mobile cannot read the file, so it uses `root`.
   - It carries the marker `bob-vault-root-file-v1`.
2. **Replace the literals,** including the inline `"root.md"` fallbacks:
   - `bob-ledger-tools`: `174c`, `240q`, `240t`, `241af`, `241al`, `241td`, `249b`,
     `249za`, `249zc` (including `rootCardParentIsRoot`), `279-plugin-pomodoro-themes`
     and both tree scan paths in `296h`
   - `bob-navigation-hotkeys`: `630` (Ctrl+- and **Open vault root**)
3. **Labels.**
   - Set the species word in `240f` for the kicker and accessible name (`LIFE` and
     `Life: Bugyi’s Obsidian`). Preserve the authored title. Update the `249za` lint
     labels.
   - The LIFE row becomes **AREAS** under every name. Update the model and helper in
     `249za`, the DOM in `249zb`, `styles.css` and the path and helper exports in
     `374n`.
   - Change both the album slice model (`241oa`) and DOM fallback (`241p`) to `🌳 LIFE`
     for `life`. Keep `data-album-slice="root"` and the project ROOT pill
     (`root: true`).
   - Notices name the file: `Already at the vault root (life.md)`.
4. **Tests.** Keep default coverage, updating row and notice expectations. Add cases for
   `life` with `sub/life.md`, a decoy `root.md` and the tag page to the root card, areas
   data, cabinets, tree walk, theme hue, species, ref reparent and navigation suites.
   Assert twin equality and guard against `root.md` literals elsewhere in
   `plugins/*/src`.
5. **Isolated Obsidian.** Parameterize `scripts/obsidian-root-card-e2e*.cjs` and
   `scripts/obsidian-tree-walk-e2e.cjs`. Supply isolated config paths, note links and
   stub reports from the shared JSON table. Run with the default and with `life` without
   requiring a new installed bob. Inspect light and dark screenshots of the card.
6. **Docs.** Update `docs/root-card.md` and the other pages that name `root.md`.
7. **Ship.** Edit fragments, never `main.js`. Bump both manifests, run `npm ci`,
   `npm run build`, `npm test` and `npm run docs:check`. Commit the rebuilt bundles. Run
   `bob plugins sync` against an isolated vault with `-b`, `--repo` and `--no-pull`.
   Follow `docs/develop/deployment.md` for the startup and post-sync smoke checks. Give
   cutover the commit and both plugin markers. Never use `-F`.

## Phase `cutover` (vault, chezmoi, bob-cli memory)

**Keep writers idle during the switch.** A throwaway mismatch produced
`area_root_missing` and `area_parent_kind`, skipped the root catalog and held the album
index. That test did not cover tracks or captures. In `albums/report.rs` an invalid
album holds track edits but still plans its record walk. Losing the default grouping can
reorder that walk. Opening a track in Obsidian can launch `albums sync`. Check the
mismatch rehearsal results before starting.

1. **Gate.** Read `tailnet.md` before SSH and `obsidian.md` for sync. Run
   `scripts/dev/bob-host-currency --probe vault-root-file --plugin bob-ledger-tools=bob-vault-root-file-v1 --plugin bob-navigation-hotkeys=bob-vault-root-file-v1`.
   Use `/sase_gate` for host updates. Plugins are gitignored. Have Bryan deploy the
   landed builds with `bob plugins sync` on each host that needs them, without `-F`.
   Rerun the probe. Wait for athena, apollo and the Mac. A host Bryan explicitly defers
   through `/sase_gate` must stay isolated from writes until it passes and catches up.
2. **Baseline.** On each host check `bob vault-sync status --json` and save JSON from
   `bob areas list`, `bob types list`, `bob albums list`, `bob capture-targets`,
   `bob ready`, `bob periods list -p`, `bob periods show all_time` and
   `bob props show root.md` with `-f json`. Save `bob areas check`, `bob areas sync -d`
   and `bob albums sync -d`. Use read-only `bob query` to confirm the 13 children and
   backlinks, including piped and heading links. Stop on a name collision, unexpected
   links or a sync conflict.
3. **Prepare before moving.** Preview `vault.root_file: life` in chezmoi's
   `home/dot_config/bob/config.yml`. Keep the change unpublished. Check each effective
   config path and preview the apply for unrelated changes. Get approval through
   `/sase_gate` for the switch and rollback before starting the move.

   Pick a quiet window away from athena's `bob nightly`. Keep the Mac awake. Check
   scheduled writers including Mac `bob tick` via `/crontab`. Recheck readiness after
   any wait. At the start of the agreed window pause competing writes and capture. Close
   Obsidian except for Bryan's rename session. Keep tracks closed and quit Obsidian as
   soon as the edits are saved to avoid automatic album sync. Hold automatic vault sync
   on the editing host until the move is complete.

4. **Move the note.**

   > [!decision] vault_move = bryan Give Bryan this checklist in a time-limited
   > `/sase_gate` that verifies the move read-only when he confirms. Edit nothing in the
   > vault.
   >
   > 1. Check “Automatically update internal links” is on. Open top-level `root.md` in
   >    Obsidian, press F2 and name it `life`. Check the direct parents and `area.md`.
   > 2. In `_templates/new_note.md` and `_templates/new_prose.md`, change `'[[root]]'`
   >    to `'[[life]]'`. These sit inside Templater code, so do not count on Obsidian to
   >    find them.
   > 3. In `all_time.md`, make the link under the title read `[[life|↑ life]]`.
   > 4. Optional: add `root` to `aliases` in `life.md`, so the quick switcher still
   >    finds it.

   > [!decision] vault_move = agent Only with Bryan's explicit choice, edit these notes
   > in place. Vault sync owns the commit.
   >
   > 1. Rename `root.md` to `life.md` and add `root` to its `aliases`. Leave its text
   >    and its `## Areas` region alone.
   > 2. Set `parent: "[[life]]"` in its 13 children: `all_time`, `body`, `cash`, `dev`,
   >    `gtd`, `job`, `legacy_org`, `love`, `mind`, `podcasts`, `question`, `quotes`,
   >    and `type`. Re-query the list first.
   > 3. Change the link line in `all_time.md` to `[[life|↑ life]]`, the link in
   >    `area.md`, and the default parent in `_templates/new_note.md` and
   >    `_templates/new_prose.md`.
   > 4. In `done/bob_done.md`, change `[[root]]` to `[[life|root]]`, which keeps the
   >    wording.
   > 5. Leave `bob.md` alone: its two `[[root]]` links are Bryan's own task text. Tell
   >    him they remain.

   Either way, leave `.bob/`, `_conflicts/`, `_meta/`, and `_generated/` untouched.

5. **Switch the hosts.** Resume vault sync and confirm each participating host has
   `life.md`, its retargeted children and no top-level `root.md`. Now publish the
   chezmoi change. Follow its required post-commit `chezmoi update -a --force` on the
   committing host only if the full diff is approved. On the others pull the same
   revision and apply only `~/.config/bob/config.yml`. Check the effective value on
   each. Keep writers idle through verification.
6. **Verify on every host, against the baseline.**
   - `bob areas list`: the root is `life.md`; every area keeps its depth, top, hue, and
     hue source; `bob areas check` has no new finding.
   - `bob areas sync -d` and `bob albums sync -d` propose no new changes, including walk
     rewrites and track deletions. Check the shared JSON table, album counts and walk
     order, type hues, capture targets, Ready counts and period problems.
   - `bob props show life.md -f json` reports `note_kind: root` with no ownership
     diagnostics.
   - `bob capture --dry-run -f json "@life Buy stamps"` refuses with
     `root_holds_no_tasks`. Dry-run the same task at `@root` and check it targets
     `root.md` without writing.
   - Check old link targets again, including piped links and both templates. Allow only
     the two reported `bob.md` lines. Confirm healthy sync.
   - Reload Obsidian and restart Bob Mac Capture. Check **Open vault root**, the LIFE
     kicker, AREAS row and album slices. Check the `@life` refusal in Mac preview.
     Resume writers only on verified hosts. Verify every deferred host before landing.

   **On failure or timeout**, check what changed. Have the same person or authorized
   agent reverse the move and link edits, including templates and aliases. Resume vault
   sync, revert any published config change and restore each changed host. Reload
   clients and verify the baseline before resuming writers. Preserve unrelated edits.

7. **Memory.** Apply only approved toggles with `/sase_memory_write`. After changes run
   `sase memory init`, `just docs-gen` and `just docs-check`, then commit.

   > [!decision] glossary_updates `root-card` is the one strand that names the file: the
   > vault root is `life.md`, named by `vault.root_file` (default `root`), formerly
   > `root.md` and `org.md`. Fix its LIFE row and `ROOT` kicker text, and add the alias
   > `vault root`. The other seven strands say "the vault root" and link to `root-card`,
   > so the next rename edits one strand. In `root-note`, keep the distinction between
   > the vault root and a root note. Update the `cabinet` row name, `root-album` slice
   > badge and `period-note` all-time parent.

   > [!decision] decision_record Write `vault-root-file-is-configured`.
   >
   > - **Claim.** The vault root is the exact top-level note named by `vault.root_file`,
   >   default `root`; Bryan's is `life`. Role words in JSON, codes, and config stay
   >   `root`.
   > - **Why.** The critique at the top of this plan, with its rejected alternatives.
   > - **Cost.** Every host must carry the same value, and the name is read once per
   >   process and per Obsidian load.
   > - **Reopens when.** One host serves two vaults that need different names.
   >
   > Cite the landed changes. Mark `vault-root-is-path-canonical`,
   > `areas-hang-from-the-vault-root`, `root-albums-hang-from-vault-root` and
   > `route-scopes-cover-task-homes` as superseded in part. Preserve the accepted text
   > and existing successors. Set `metadata.status: superseded-in-part` and
   > `superseded_by`. Append a back-link covering the fixed path, route and badge where
   > applicable.

## Landing

The land agent checks the three phases' evidence and the `cutover` verification on all
hosts. Before closing this epic, it records the return on the sponsoring bead with
`sase bead return bob-cli-19o`, naming the bob-cli commit and telling Bryan to check it
by opening the vault root in Obsidian and running `bob areas list`.
