---
tier: tale
title: Rename the Tailnet project to Fleet
goal:
  The repo, its sidecars, every machine's checkout, and the SASE project are named
  fleet, references follow, and a fleet area note exists.
size: medium
decisions:
  vault_note:
    ask: How should the new `fleet` note get into the vault?
    choices:
      gate:
        A gate shows Bryan the exact note and `dev.md` edits, and writes them once he
        approves
      draft:
        Bryan gets the exact text and instructions in the final reply to paste himself
    default: gate
    why:
      The bead bars agents from editing the vault, so Bryan should approve the exact
      text
    answer: gate
  old_name:
    ask: Should `tailnet` keep working as an alias of the `fleet` project?
    default: true
    why: Keeps old recipes working and lets the Fleet note accept the old Keep label
    answer: true
  dev_memory:
    ask:
      Change `tailnet` to `fleet` in the dev repo's `public_research_links.md` memory
      note?
    default: false
    memory:
      - public_research_links.md
    answer: true
  fleet_memory:
    ask:
      Change `tailnet` to `fleet` in the renamed repo's `fleet_alerting.md` memory note?
    default: false
    memory:
      - fleet_alerting.md
    answer: true
proposed_by: bbugyi200.athena.bob-cli-15w--review
proposed_with: codex/gpt-6.3-astra
bead: bob-cli-15w
decided_by: reviewer
decided_via: tui
create_time: 2026-12-24 12:51:47
status: wip
---

- **BEAD:**
  [bob-cli-15w](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-15w/README.md)

# Rename the Tailnet project to Fleet

## Goal

Rename the private repo `bbugyi200/tailnet` and its SASE project to `fleet` to make
their scope clear. They cover all of Bryan's machines. Track the work on `bob-cli-15w`.

## What the name covers

Rename the repo, sidecars, checkout directories, `+tag`, bead prefix, links and prose
that identifies the Tailnet project. Preserve the following uses.

- **The network.** "tailnet" meaning the Tailscale network is correct. That includes
  `~/.ssh/tailnet.conf`, its chezmoi sources and tests, the home memory note
  `tailnet.md`, `builtin@tailnet` in SASE config, `tailnet_view` and `_tailnet_ips` in
  the alerting code, and "tailnet address" in prose.
- **History.** Existing `tailnet-*` bead IDs, agent names, commit messages, dated
  records, GitHub Actions run links, `CHANGELOG`s, and Bob's notes about past agents.
- **Test fixtures** in `bob-cli`, `sase`, and `sase-core` that use `tailnet` as sample
  data.
- **The `fleet/` directory inside the repo.** `fleet/fleet/alertctl` reads oddly, but
  runbook URLs, root plans, and docs anchors depend on that path.

## Current state (checked 2026-12-24)

| Where      | State                                                                                                                                                     |
| ---------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| GitHub     | `tailnet` plus `--beads`, `--plans`, `--agents`, `--research`, `--attachments-private`, all private. All six `fleet` names are free.                      |
| athena     | Checkout `~/projects/github/bbugyi200/tailnet`, 12 numbered workspaces plus the primary at review, project key `gh_bbugyi200__tailnet`                    |
| apollo     | Same checkout and key, 7 numbered workspaces                                                                                                              |
| mac        | No checkout and no SASE project. Only chezmoi files apply.                                                                                                |
| Sidecars   | On both hosts, `beads`, `plans`, and `research` live under checkouts. `agents` and `attachments-private` live under the project key outside the checkout. |
| Workspaces | Numbered clones can borrow Git objects from the primary. A move breaks any remaining dependency on the old path.                                          |

Recheck live work before starting. The planner saw `tailnet-3v` on athena, the queued
`chop.refresh_docs.tailnet` agents, and epic `tailnet-3n.1` on apollo, whose
`tailnet-3n.1.7` monitor and waiting land agent were measuring the night that ended
2026-12-24 09:00.

## Approach

Register `fleet` as a new SASE project and disable the old one, as was done for
`bob-sase` → `sase-bob`. Editing `PROJECT_NAME` alone leaves the old key in place. SASE
rebuilds `gh:owner/repo` from the project key, so a scheduled docs refresh would launch
`gh:bbugyi200/tailnet` and could clone the old path again. See `_project_workspace_ref`
in SASE's `src/sase/axe/_config_targets.py` and SASE
`decisions:project-labels-never-keys`. Use the exact old key for administration. Apollo
already reports a name collision for `tailnet`.

Local history of past tailnet agents stays with the disabled project. Its directory is
kept. Published agent pages, plans, beads, and research all move with the renamed
sidecar repos.

## Steps

### 1. Inventory the references

Open repos with `/sase_repo` and read their `AGENTS.md`. Keep this pass read-only. Make
the edits in step 4 from fresh checkouts under the new names. A monitor or gate handoff
can land pending edits before its successor starts (SASE
`decisions:handoffs-end-through-host-completion`). Search tracked files case
insensitively for `tailnet`, including hidden config, scripts and URLs. Read canonical
memory only via `/sase_memory_read`. Classify the matches using the exclusions above.

| Repo                    | Change                                                                                                                                                                                                                                                                                                                                                                                                                            |
| ----------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| renamed repo            | `README.md` title, intro ("Bryan's fleet of machines") and related projects. Update `fleet/README.md` and `fleet/alertctl-reference.md` (`FLEET_REPO`, new path), the `fleet/fleet.toml` runbook, six service `Documentation=` URLs and the URL assertions in `fleet/tests/{test_render,test_sentinel}.py`. Change golden files only if the render changes. Apply `fleet_memory` as selected.                                     |
| host files in that repo | Update bead URLs in `hosts/*/disk-sweep/README.md` and `mac/`, keeping the page IDs. Include `<tailnet>` paths in athena's load-hygiene and rfserver guides, apollo memory instructions, disk-sweep scripts and examples, Mac acceptance scripts and source comments in root-cron, tmpfiles, sysctl, Plex and launchd files. Leave historical markers intact. A comment edit alone does not call for reinstalling these services. |
| chezmoi                 | Update `home/bin/executable_alertctl` (`FLEET_REPO`, default path and messages), `tests/bash/alertctl_shim_test.sh`, the docs-refresh allowlist in `sase_athena.yml`, repo comments and both disk-sweep descriptions in `.chezmoidata.yaml`. Include the runbook reference in `home/bin/executable_macrec_ship` and disk guard attribution in `home/dot_cargo/config.toml.tmpl`.                                                  |
| `bbugyi200/dev`         | Update the `README.md` project table, private-repo note and "Choosing a project". The Bob note column becomes `~/bob/fleet.md` (mark it pending if still a draft). Apply `dev_memory` as selected, then regenerate if changed.                                                                                                                                                                                                    |
| `body`, `cash`, `love`  | One `+tailnet` line in each `README.md`                                                                                                                                                                                                                                                                                                                                                                                           |
| `bob-cli`               | Read `docs.md`. Update `docs/gkeep.md` and `docs/guides/launch-an-agent-from-your-phone.md` together, including route JSON and recipe output. A stem match `#+fleet` files to `fleet.md` without injecting `+fleet` into the recipe. Show alias injection with a real alias, using `tailnet` only if retained (`decisions:keep-notes-launch-one-agent`, `src/native/gkeep/route.rs`).                                             |
| `sase`                  | Change the `-p tailnet` example in `src/sase/macros/skills/sase_memory_read.md`. Regenerate provider copies in chezmoi only from the clean, landed SASE revision per `generated_skills.md`.                                                                                                                                                                                                                                       |

Two memory notes in other repos become false, so `dev_memory` and `fleet_memory` are
worth turning on. They default to off only because SASE cannot check quotes from another
repo's notes. The false lines are "originals stay in `+tailnet`" (plus the
`bbugyi200/tailnet` mentions beside it) and "Edit the manifest or fleet templates in the
tailnet checkout". If one stays off, leave that note alone and follow the
`/sase_memory_write` rules for declined changes.

The renamed repo's `AGENTS.md` also names `tailnet_<N>` workspaces and
`tailnet--research`. Run `sase memory init --no-commit` there after the cutover whatever
the answers are. Check that the generated instructions say `fleet` and
`fleet--research`. Use the same command in dev if its memory edit is approved.

For the job descriptions read `crontab.md` and use `/crontab`. Before committing, run
`cronctl check --source <checkout>` and `cronctl diff <host> --source <checkout>`
against the edited chezmoi checkout on both servers. Expect only comment changes.

### 2. Drain and freeze

1. On athena and apollo, use `old=gh_bbugyi200__tailnet` and check
   `sase project show "$old" --json`, `sase agent list -p "$old"` and
   `sase workspace list -p "$old"`. Use a login shell on apollo. With `/sase_monitor`,
   let queued work, agents, monitors and their finalizers finish. If `tailnet-3n.1` is
   still open after 24 hours, ask Bryan. Never kill work or force a disable. Recheck the
   inventory on resumption.
2. Before disabling either project, confirm on both machines that the destination path,
   Fleet key, name and any needed `tailnet-old` label are free. Recheck the Mac for a
   checkout or registration. Check GitHub ownership, rename permissions and all six
   target names, recording each source repo's immutable ID and visibility. Capture
   `sase repo list -p "$old" --json` on each server, including every clone path and
   role. Check `sase repo list --all --json` for external consumers too.
3. **While enabled**, run `sase agent sync -p "$old"` on each host. Disabled projects
   are skipped (`agents_sync/targets.py`). Record athena's five previously retired
   requests without dropping them. Resolve new publication failures before moving. Run
   `sase project disable "$old"` on both hosts. If either refuses, restore any host
   disabled by this attempt and repeat the drain. Require both disabled with zero claims
   and no remaining writers before proceeding.
4. Check each primary, numbered clone and nested or machine-scoped repository for dirty
   files, local-only commits (including detached heads), stashes and ongoing Git
   operations. Verify against fresh remote refs. Bring clean primaries and sidecars up
   to date by fast-forward only. Stop on unpublished work or divergence. Record the six
   remote default branches and heads **after** publication. Save local heads, fetch and
   push URLs, Git configs, alternates, workspace registry, project spec and
   `.sase/sdd-store.json` in a dated private backup on each host.
5. While the old checkout still exists, preview
   `sase workspace cleanup -p "$old" --stale --dry-run`. Run without `--dry-run` only
   for a verified safe set. This removes only stale eligible clones. For every retained
   borrower, check space, claims and live occupants again under the project lock, then
   use SASE's `workspace_provider.git_objects.dissociate_checkout` for SASE-owned
   alternates (follow the eligibility checks in
   `workspace_handler_maintenance_repair.py`). Verify Git connectivity and that no
   alternate still points into the tree about to move. Stop on an unsafe dependency.
   Preserve clean remaining clones as inactive history with the old project.
6. On apollo, recheck the stray `~/.sase/projects/tailnet` the planner found. It should
   have only an empty goals store, no project spec or work. If so, move it into the
   backup before any name or alias operations. Stop on unexpected data. Verify the
   collision warning has cleared. Recheck both freezes before renaming.

### 3. Cut over

Keep a checklist of completed renames and host changes in the backup. Check the current
names and IDs before retrying any step. Never recreate an old name. GitHub redirects
cannot repair local paths or a partially renamed set.

1. Rename the primary with `gh repo rename fleet -R bbugyi200/tailnet --yes`, then each
   of the five sidecars to `fleet--<role>` with an explicit `-R`. Re-query the new name,
   ID, private visibility and branch head after each rename. Stop before moving
   directories unless all six match.
2. On athena, then apollo, move `~/projects/github/bbugyi200/tailnet` to its sibling
   `fleet` without clobbering or nesting into an existing destination. Update the
   primary's `origin` and every retained project and sidecar clone from the inventory,
   including any explicit push URLs. Preserve transport. Leave unrelated linked repos
   alone. Use SASE's `read_sdd_store_record` and `write_sdd_store_record` on the moved
   primary to update all matching `repo` and `remote_url` fields, including the nested
   sidecars. Preserve other metadata and read back the result. Until chezmoi lands, run
   the moved `fleet/alertctl` directly.
3. **Change the bead prefix once, before new launches.** On athena resolve
   `store = sase.sdd.store.resolve_sdd_store(moved_primary, 0)` and compare
   `beads_dir = store.kind_root("beads")` with the inventoried clone after the move.
   Require a clean `bbugyi200/fleet--beads` at the recorded head and a tracked
   `config.json`. On retry, recognize a verified prefix commit, finish any pending
   publication and resume from that head. The implementing Bob agent's own
   `SASE_SDD_BEADS_DIR` belongs to bob-cli.
   - Hold `sase.bead.sync.bead_store_write_lock(beads_dir)` across the read, write and
     commit. Require a successful lock and recheck the head under it. Use
     `sase.bead.config.load_config` and `save_config`. Require `tailnet` and change only
     `issue_prefix` to `fleet`, preserving `next_counter`, owner and all other keys.
   - Check the one-field diff and commit only that path with
     `sase.sdd.files.commit_sdd_store_files` on the resolved store, passing
     `paths=[beads_dir / "config.json"]`, `auto_commit_type="beads"`,
     `already_locked=True` and `push_after_commit=False`. Require a commit. After
     releasing the lock, use `sase.bead.sync.push_bead_work_launch(beads_dir)` and
     verify the commit on the remote. `sase bead sync` only stages changes. Fast-forward
     apollo's beads clone to the same commit and verify both configs. New IDs use
     `fleet-*`. Never rewrite old events, page paths or IDs.
4. Resolve the alias choice below. Preview `sase project add gh:bbugyi200/fleet --check`
   on both hosts before applying on either. Require the existing moved checkout, key
   `gh_bbugyi200__fleet`, name `fleet` and no conflicts. Include the selected alias flag
   in both preview and apply. Apply with `--yes` on each host. Registration enables
   launches. If human setup is required, use `/sase_gate`.
5. Check `sase repo list -p fleet --json` for all five roles. Materialize `agents` and
   `attachments-private` under the **new** key through SASE from the renamed remotes.
   Keep the disabled key's local history and clean caches separate. Confirm no active
   clone depends on an old path or a GitHub redirect.

> [!decision] old_name On each host, first ensure `tailnet-old` is free. Use
> `sase.project_aliases.ensure_project_name_locked` with the disabled key and
> `tailnet-old` to release the display name. Verify the result by key. Pass
> `--alias tailnet` to both `project add` commands so the alias is checked before
> enabling Fleet. Confirm `sase project show tailnet` resolves to the new key.

> [!decision] old_name = no Keep the old display name on the disabled record. Omit the
> alias flag. Explicit `+tailnet` recipes will need updating. Existing bead IDs remain
> readable in Fleet.

### 4. Land and deploy

1. Reopen `fleet` with `/sase_repo` and make the step 1 changes. Verify the working
   clones' origins and base revisions. Run each repo's checks, including the Fleet
   README checks, the shim tests, and `sase tool run check` and `just docs-check` for
   `bob-cli`. Land changes via the host finalizers. Use a post-commit `/sase_monitor`
   handoff for `cronctl apply athena apollo` as `/crontab` specifies. Carry the
   remaining deployment, verification and bead return into the follow-up.
2. Verify the landed revisions. Fast-forward **both** clean Fleet primaries to the
   landed commit before rendering alerts. Regenerate the skill copies per step 1,
   confirm they landed, and apply the updated chezmoi source promptly with
   `chezmoi update -a --force` on athena, apollo and the Mac if reachable. Verify
   `cronctl status athena apollo` and the installed shim's default checkout on each
   server. Report a pending Mac update if offline.
3. Read Fleet's `fleet_alerting.md`. Run `alertctl check`, then `alertctl plan athena`
   and `alertctl plan apollo`. Review both before applying. Allow only runbook and
   documentation URL changes. For each nonempty plan, submit its JSON through
   `/sase_sudo` with `--expect-plan <hash>`. Verify each result before continuing. Stop
   on unrelated drift. Skip an already converged host.

### 5. Create the Obsidian note

Fleet is ongoing upkeep, so give it an area under `dev`. Only top-level areas hang from
`root` (`decisions:areas-hang-from-the-vault-root`). The proposed `fleet.md` at the
vault root contains the following text.

```markdown
---
parent: "[[dev]]"
type: "[[area]]"
summary:
  "My fleet of machines: athena, apollo, and the Mac. Config, monitoring, alerts, and
  upkeep."
project_name_aliases:
  - tailnet
---

Repo: [bbugyi200/fleet](https://github.com/bbugyi200/fleet) (private) · SASE project
`+fleet`

Related: [[athena]] [[mac]] [[linux]] [[networking]]

## Tasks
```

In `dev.md`, remove only the `tailnet` alias, clearing the setting if it was the last
entry. Set the summary to "My software projects (bob, SASE) and dev tooling." Omit the
entire alias field from `fleet.md` when `old_name` is false. Recheck both names, aliases
and the current summary with read-only `bob query` before preparing the diff. The bead
forbids agent vault edits. Plan approval alone does not authorize a write.

> [!decision] vault_note = gate Propose one human-only `/sase_gate` with the exact note
> and `dev.md` diff, a no-write option and no automatic approval. Only the command Bryan
> selects may write. Require an absent `fleet.md` and a matching guarded
> `bob props update` dry run. Remove the old alias before creating the new note
> exclusively. Use the guarded inverse if creation fails. Preview `bob areas sync -d`
> and apply only the expected catalog changes, then run `bob areas check`. Stop on
> drift. The follow-up verifies the result or delivers the draft if Bryan declines.

> [!decision] vault_note = draft Give Bryan the complete note and both `dev.md` edits in
> the final reply, with the order above and `bob areas sync` and `bob areas check` to
> run after pasting. State in the short bead return that the note still awaits manual
> creation.

Leave existing machine tasks in `dev.md`. List any open ones privately for Bryan,
keeping vault task details out of public bead text.

## Verify

- `gh repo view` shows the same six private repo IDs with the expected new names.
- On athena and apollo, `sase project show fleet --json` shows the new enabled key and
  checkout with no warnings. The old key is disabled, the old checkout path is gone, and
  `sase doctor` reports no name collision. Verify the selected alias behavior and the
  scheduled docs target `gh:bbugyi200/fleet`.
- `sase repo list -p fleet --json` shows all five `fleet--*` slugs on both hosts. Verify
  actual fetch and push URLs and that each remote is reachable. From Fleet, run
  `sase bead doctor` and `sase bead read tailnet-3u -r "Verify pre-rename history"`.
  Also check the old ID from bob-cli if the alias was selected.
- A small read-only `+fleet` agent launches, commits nothing, and finishes.
- `alertctl diff athena` and `alertctl diff apollo` are clean, and `alertctl status`
  works on both hosts.
- The step 1 search finds only the kept cases.
- After the approved vault command, verify `fleet` under `dev` in `bob areas list` and
  the selected alias on exactly one note or none via `bob query`.

Only the implementing agent records `sase bead return bob-cli-15w` with the actual
outcome, a one-line summary (160 characters maximum), verification (240 maximum) and
commit or URL evidence. Distinguish a draft from a created note. Then run
`sase bead close bob-cli-15w --note "<what you verified>"`. Report pending Mac updates,
retained workspaces and retired outbox items. Re-read the bead if SASE reports a change.

## Undo

Before new work lands, stop launches and disable any new Fleet registration by **key**
on both hosts, without force. Remove any new alias before restoring the old display
name. If the prefix commit was published, revert just that change through the same
locked flow and verify both hosts. Reverse only completed GitHub renames by recorded ID,
return moved directories, and restore the old remotes, store records and project
settings. Keep dissociated clones independent. Verify the original checkouts and stores
before `sase project enable gh_bbugyi200__tailnet`. After new work lands or a reviewed
deployment runs, preserve the new commits and resolve forward. Any alert rollback needs
its own reviewed plan.
