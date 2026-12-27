---
tier: tale
title: Fix the PROJECTS badge and its Projects page after the Active view rename
goal:
  The dash PROJECTS badge shows the number of active projects, and clicking it opens a
  page whose table lists exactly those projects.
size: small
decisions:
  vault_page:
    ask: How should the two-line fix to `dash_projects.md` get into the vault?
    choices:
      gate:
        A gate shows Bryan the exact diff, and its command writes it once he approves
      draft: Bryan pastes the two lines himself; the page stays broken until he does
    default: gate
    why: The bead bars agent vault edits, so Bryan should approve the exact text
    answer: gate
proposed_by: bbugyi200.apollo.bob-cli-18v--review
proposed_with: codex/gpt-6.3-astra
bead: bob-cli-18v
decided_by: reviewer
decided_via: tui
create_time: 2026-12-27 11:58:07
status: wip
---

- **BEAD:**
  [bob-cli-18v](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-18v/README.md)

# Fix the PROJECTS badge and its Projects page after the Active view rename

Bead: `bob-cli-18v` (Bob task `^fix-projects-badge`). The recording shows two failures
on `dash.md`: the PROJECTS badge reads `–`, and clicking it opens `dash_projects`, where
the table is replaced by `View "🚀 Active & Waiting" not found`.

## Root cause (verified)

The Bases file is right. The two things that name its view are out of date.

On 2026-11-24 the approved plan `plan:202611/area_project_cards.md` retired
`status: waiting`. It renamed the `projects.base` view `🚀 Active & Waiting` to
`🚀 Active` and changed its filter from `status.containsAny("wip", "waiting")` to
`status == "wip"` (vault commit `030cc1bf2`). It did not mention the two consumers:

1. **The badge.** `bob-ledger-tools` pins the old view name and the old filter. Its
   guard rejects the renamed view, so it shows `–`. Run against today's `projects.base`,
   the guard returns `projects.base Active & Waiting view is missing`. With the new name
   and filter it passes. REFERENCES already passes.
2. **The page.** `dash_projects.md` embeds `![[projects.base#🚀 Active & Waiting]]`. A
   scan of every `.base` embed in the vault found this to be the only broken one.

### A second bug behind the first

Changing only the name would still fail the filter guard. Updating the name, filter and
membership rule without honoring Excluded files would show **61** above a table of
**50**. The other 11 are sync-conflict copies in `_conflicts/`, which still say
`type: [[project]]` and `status: wip`.

A throwaway vault in real Obsidian 1.16.2 on athena, using the real `projects.base` and
the vault's Excluded files list, showed why:

| Check                                                   | Result                                                                                                |
| ------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| Embed `#🚀 Active & Waiting`                            | `not found`, as in the recording                                                                      |
| Embed `#🚀 Active`                                      | Table renders                                                                                         |
| Bases and Settings → Files and links → Excluded files   | Bases hides those notes (`_conflicts/`, `done/`, `_generated/`). They appear when the list is cleared |
| `vault.getMarkdownFiles()`, which the badge counts from | Includes those notes                                                                                  |
| `metadataCache.isUserIgnored(path)`                     | `true` for exactly the notes Bases hid                                                                |

So the badge must skip the notes that Obsidian excludes. `projects.base` needs no edit.

No decision record governs this badge. `decisions:projects-block-from-prj-line` rejects
`status: waiting` as a reason for blocking. `docs/projects.md` explicitly retires it.

## Changes

### 1. bob-plugins: `plugins/bob-ledger-tools`

Open the repo with `/sase_repo` and read `AGENTS.md`. Run `npm ci` after checkout. Edit
the JavaScript in `src/` and regenerate `main.js` with `npm run build`.

**`src/340-dashboard-views-and-plan-block.js`**

- Set `DASHBOARD_COLLECTION_PROJECTS_VIEW` to `🚀 Active`.
- Make `dashboardCollectionValidateProjectsBase` expect the single view filter
  `status == "wip"`. Require a one-element `view.filters.and` array containing that
  string. Check the raw length because `dashboardCollectionFilterList` silently drops
  nested clauses. Build its three view messages from the constant, for example
  `projects.base "🚀 Active" view is missing`, so the name is written once.
- Make `dashboardCollectionIsProjectMember` require `frontmatter.status === "wip"`, the
  same exact scalar rule REFERENCES uses.
- Delete `dashboardCollectionStatusContainsAny`, which then has no caller, and its line
  in `src/350-exports.js`.
- Change the tooltip to `N projects in Active (wip). Open Projects.`, matching the
  REFERENCES wording.
- Update the comments that describe the old view.

**`src/200-plugin-dashboard.js`**, in `dashboardCollectionsCountOnce`:

- Leave out of both counts every note for which `metadataCache.isUserIgnored(path)` is
  true. An excluded note with no cache entry must not turn the counts into
  `metadata pending`.
- Ask only about notes that would count or have no cache entry, so a refresh does not
  run the check on the whole vault.
- `isUserIgnored` is not in Obsidian's public typings. Feature-detect it and catch
  errors. When it is missing or throws, fall back to the existing
  `isConflictsNotePath(path)`.

Keep the `dashboardCollections` namespace at v1: its shape does not change. Bump the
patch version in `manifest.json` from whatever is current (1.227.0 when this was
written), then run `npm run docs:gen`. In `docs/develop/plugin-apis.md`, describe the
Excluded files rule for both counts and the `_conflicts/`-only fallback.

**`scripts/test-ledger-tools-dashboard-collections.cjs`**

- Start from a passing current Base fixture. Change one thing per rejection test (old
  name, old filter, extra nested filter) and check the corresponding reason. Update the
  view constant, zero-count tooltip and simulated failure message assertions.
- Keep the positive `[[project|P]]` alias case by switching its status to `wip`. Reject
  `waiting`, `WIP`, `wip-extra` and `["wip"]`. Drop the `containsAny` helper import and
  tests.
- Extend `stubApp` with an optional `isUserIgnored`. Alongside visible controls, exclude
  a conflict copy, a `wip` project in `done/` and a `next` note at `ref/hidden.md` via
  the stub. Assert both counts so a conflict-only check cannot pass. An ignored cache
  miss leaves both counts available. Keep the visible cache miss test for
  `metadata pending`. With the method missing or throwing, skip conflict copies and
  still count visible notes.

### 2. bob-cli docs

- `docs/dashboard.md`
  - Child pages: the `dash_projects.md` bullet describes active projects and embeds
    `![[projects.base#🚀 Active]]`.
  - Count scopes: PROJECTS counts the Active view, with the new tooltip.
  - Source and view contract guard: project status is exact equality with `wip`, and
    notes hidden by Excluded files count in neither badge. Document the same fallback
    here. Add one sentence for next time: renaming a view or changing its filter means
    changing the Base, the child page's embed, and the plugin's contract together.
- `docs/plan.md`, the `dash.md` row: `projects.base#Active & Waiting` becomes
  `projects.base#Active`.

This is a docs-only change in bob-cli. Do not touch `Cargo.toml` or `CHANGELOG.md`.

### 3. The vault page

This is the whole edit to `dash_projects.md`:

```diff
-Active and waiting projects: the larger collection behind the Dashboard Browse badge.
+Active projects: the larger collection behind the Dashboard Browse badge.

-![[projects.base#🚀 Active & Waiting]]
+![[projects.base#🚀 Active]]
```

Never edit the vault directly. Approving this plan does not authorize the write.

> [!decision] vault_page = gate After Finish step 1, create one human-only `/sase_gate`
> turn that shows this diff, with an apply option, a no-write option, and no automatic
> approval. The apply command writes only `~/bob/dash_projects.md`. It requires each old
> line to appear exactly once, otherwise it fails without writing. It replaces the file
> atomically, keeps every other byte, and makes no Git commit, because vault-sync owns
> that. Return the outcome and the exact diff applied (empty for no write). Send both
> choices and `branches.failed` to a follow-up for Finish steps 2–4. After staging the
> gate, explicitly declare both changed repos for commit via `/sase_final` with
> `bead_action: keep` if still dirty. Otherwise the handoff can carry uncommitted work
> and the Mac cannot pull the fix.

> [!decision] vault_page = draft Put the diff in the final reply for Bryan to paste, and
> say plainly that the page stays broken until then.

## Verify

1. In bob-plugins run `npm run build:check`, `npm test`, `npm run validate` and
   `npm run docs:check`. Set `BOB_CLI_DIR` to the current bob-cli root for the last
   command so it runs `just docs-check` against both edited trees. Hand long runs to
   `/sase_monitor`.
2. Run the built validator on the live `projects.base` and `refs.base`, read-only. Both
   must pass.
3. Repeat the throwaway-vault check on athena with the built plugin enabled, following
   the launch pattern in `scripts/obsidian-projects-ui-e2e.cjs`. Never open the live
   vault in Obsidian. In scratch use the current `projects.base`, `refs.base`, Excluded
   files list, a `project.md` link target and a copy of `dash_projects.md` with the diff
   above. Give the synthetic projects `type: "[[project]]"`. Include two visible `wip`,
   one `done`, one `waiting`, and one `wip` in each of `_templates/`, `_conflicts/` and
   `done/`. Once the Base contracts and metadata load, check that both
   `api.dashboardCollections.snapshot().projects.count` and the PROJECTS badge drawn by
   `renderChip` show 2. Click the badge and verify the page's embedded `🚀 Active` table
   lists exactly the two visible projects. Remove the scratch directory afterwards.
4. Cross-check the live count with the length of `paths` in this read-only query's JSON.
   It returned 50 on 2026-12-27. Native `bob query` skips `_conflicts/` but does not
   apply Obsidian's full Excluded files list. Check any discrepancy against the current
   exclusions and the rendered view.

   ```bash
   bob query -f json -q 'TABLE WITHOUT ID file.path AS p WHERE type = [[project]] AND status = "wip" AND !startswith(file.path, "_templates/")'
   ```

## Finish

1. For either page choice, follow bob-plugins `docs/develop/deployment.md`. Run the
   isolated `npm run smoke:obsidian` before sync. From the changed bob-plugins root run
   `bob plugins sync --repo "$PWD" --no-pull -p bob-ledger-tools --dry-run`, inspect the
   preview, then repeat without `--dry-run`. On both hosts check for unrelated removals
   before proceeding, since even `-p` processes `retired-plugins.json`. Follow
   `AGENTS.md` on refusal. Never pass `-F`. Run the post-sync
   `npm run smoke:obsidian -- --deployed-vault "$HOME/bob"` against the deployment. Use
   `xvfb-run -a` on Linux and save separate `--report` files under `$TMPDIR`. Report any
   skipped or failed gate, including unrelated plugin drift, without claiming rollout
   success or syncing unrelated plugins.
2. Once the bob-plugins commit has landed, preview the Mac update with
   `ssh mac 'bob plugins sync -p bob-ledger-tools --dry-run'`. A failed pull can leave
   sync using an older checkout. Verify the preview includes the fixed version, then run
   `ssh mac 'bob plugins sync -p bob-ledger-tools --no-pull'` and confirm the result.
   With `gate`, do this in the follow-up turn. If the Mac is unreachable, or with
   `draft`, give Bryan the preview and sync commands. Obsidian needs a reload either
   way.
3. On apply, compare the returned diff with the two lines above and read back the page.
   On a no-write choice or a failed command, leave the vault alone and report the
   outcome.
4. Record the return, then close the bead. Use the `done` example only after verifying
   the page edit. For `draft`, a declined edit or an unresolved failure, use
   `-o partial` and describe what remains in the summary and verification text. If the
   plugin commit is still pending host finalization, cite available SASE evidence or use
   `-n` with the reason when there is none.

   ```bash
   sase bead return bob-cli-18v -o done \
     -s 'PROJECTS badge counts active projects again, and its page shows the Active table' \
     -v 'Reload Obsidian on the Mac and open dash: PROJECTS shows a number, and clicking it lists that many projects' \
     -e <bob-plugins commit SHA>
   sase bead close bob-cli-18v --note "<what you verified>"
   ```

## Not in scope

- Renaming the view back. `waiting` is retired on purpose.
- Two existing differences between the badge and Bases: Bases also shows a project whose
  `status` or `type` is a one-item list, and one in a `_templates` folder below the
  vault root. No note in the vault is either of these.
- A general check for broken Base embeds. This was the only one.
