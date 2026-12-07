---
tier: tale
title: Prove reference reparent gestures in real Obsidian and land bob-cli-vg.6.1
goal:
  A genuine real-Obsidian acceptance run proves every reference reparent gesture, any
  defects it exposes are fixed, and bob-cli-vg.6.1 plus parent phase bob-cli-vg.6 close
  in the same turn.
size: medium
proposed_by: bbugyi200.apollo.bob-cli-vg.6.1.land
proposed_with: claude/opus
bead: bob-cli-vg.6.1
status: done
---

- **BEAD:**
  [bob-cli-vg.6.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-vg/bob-cli-vg.6.1.md)
- **AGENTS:**
  - [bbugyi200.apollo.bob-cli-vg.6.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-vg.6.1.land.md)
- **COMMITS:**
  - [48c26af](https://github.com/bobs-org/bob-plugins/commit/48c26af1b5347927c5f3d677d0c96852e398f8bf)
    — feat(ref-reparent): repair refresh and acceptance coverage

# Prove reference reparent gestures in real Obsidian and land bob-cli-vg.6.1

## Ownership and scope

This tale finishes the landing of epic **bob-cli-vg.6.1**
(`plan:202612/ref_reparent_obsidian_gestures.md`). The reparent service, shared picker,
routing, and YAML offer exist in bob-plugins (2138f159, 630aa882, 6c104d40, the restyle
041e8f0c, and the guard repairs e1cd8c29). The previous landing tale repaired the guards
but never executed its acceptance runner. A second land audit ran it, and the run showed
the runner is not a real acceptance test. Making it real and running it is the remaining
epic work. So is any product defect the run exposes.

**The tale coder finishes the landing itself.** After verification, close
`bob-cli-vg.6.1`, mark its plan done, then close its parent **phase bob-cli-vg.6**.
Leave the containing epic **bob-cli-vg** to its waiting land agent. No step waits for
this tale's own commit SHA, push, or CI. Close in the same turn as the final code, then
declare every changed repository through `/sase_final`. Never use `--force` to advance
this successful nested landing.

Start by reading the epic and its notes, especially LAND AUDIT 2:
`sase bead read bob-cli-vg.6.1 -r "Need landing findings and dispositions"`. Read the
original plan through `sase artifact read`. Open bob-plugins through `/sase_repo` and
follow its AGENTS.md: edit `src/` fragments, register any new fragment in
`src/fragments.json`, keep each hand-edited fragment at or below 1000 lines, and
regenerate `main.js` with `npm run build`.

The inherited reviewer decisions remain final: `archive_transplant=yes`,
`stamp_freshness=yes`, `batch_form=yes`, `memory_glossary_fixes=yes`, and
`memory_reparent_record=yes`. The authorized `glossary:ref-card` correction already
landed in bob-cli 1ee82527, so no memory edit is planned. Keep the single-reference
online `ref reparent <note> <route> -f json` call, with `-d` for preview. The CLI stays
the writer of residence, freshness, task identity, and follow-ups. Mutate only scratch
vaults and scratch directories. The one exception is the required `bob plugins sync`
deployment. No live-vault acceptance and no PDF writes.

Governing decisions. Honor each one in fixes and assert it in acceptance:

- `decisions:reference-renames-keep-identity` and
  `decisions:reference-ids-follow-file-stems`: a reparent keeps the reference path, id,
  reading-task block ID, annotations, and lineage.
- `decisions:task-move-never-advances-the-walk`: an ordinary task's Ctrl+Shift+M keeps
  the JS mover, the destination focus, and walk parking. It never spawns `ref reparent`.
- `decisions:unblocked-tasks-are-offered`: the explicit-offer pattern. YAML Done and
  previews never imply consent to move.
- `decisions:q-and-ctrl-bracket-mirror-esc`: Esc, q, and Ctrl+[ reach one current-layer
  dismissal through the Obsidian scope. q still types in panel text controls.
- `decisions:ready-is-freshness-gated`: accept bob's freshness stamp and never duplicate
  it in JS.
- `decisions:open-pdf-writes-are-coordinated`: this feature does no PDF writes.
- `decisions:bob-cli-releases-ride-a-daily-train` (with `release-bumps-merge-back`): no
  Cargo version or CHANGELOG edits.

## Evidence baseline from LAND AUDIT 2

- e1cd8c29 left `build:check` red because `174e-plugin-ref-reparent-picker.js` grew to
  1095 lines. The lander fixed this by moving the save-views and related-paths helpers
  verbatim into the new fragment `174ea-plugin-ref-reparent-picker-paths.js`. That
  lander commit precedes this tale. After the fix, build:check and `npm run validate`
  pass and the focused reparent suites pass 88/88. The build was deployed with
  `bob plugins sync -p bob-ledger-tools`.
- `scripts/obsidian-ref-reparent-acceptance-e2e.cjs` was run on athena against a clean
  bob-cli clone and its debug bob. The verdict was **NO-GO**:
  - `FIXTURE_VAULT` resolves to `../../../tests/fixtures/ref_tasks/vault` relative to
    `scripts/`, which is outside every checkout (ENOENT). The fixture lives in the
    bob-cli checkout at `tests/fixtures/ref_tasks/vault`, which contains
    `ref/papers/live_sase.md`, `ref/papers/live_bob.md`, `sase.md`, and `bob.md`.
    Resolve it from `BOB_CLI_DIR`.
  - With the path patched locally, four flows failed: Ctrl+Shift+- opened no picker,
    managed-embed Ctrl+Shift+M opened no picker, the Lives under row opened no picker,
    and the old-binary flow failed with "exact reference without capability must consume
    the gesture". `writePlugin` installs only `bob-ledger-tools`, but
    `bob-navigation-hotkeys` owns both hotkey dispatchers.
  - The two passing flows test nothing. The YAML flow edits through `app.vault.modify`,
    never enters the props Source excursion, never presses Done, and asserts nothing.
    The delayed-apply flow sets an unused `window.__bobReparentDelayMs`, so no apply
    ever happens.
- `refReparentPickerRefresh` (174e) calls `plugin.apiBurstRefresh`, which exists nowhere
  in ledger-tools. Post-apply refresh therefore reaches only the property drawers and
  the Ref Card.
- Post-start drift: bob-plugins 0fd09b57 (burst-lane card-refresh filtering) does not
  touch reparent routing. Use its per-kind burst lanes if they are the right refresh
  path. bob-cli master e4db0e78 (bob-cli-vg.7.1.2) left `docs/reference/glossary.md`
  stale, so docs-check fails with generated drift. Its owner, active epic
  bob-cli-vg.7.1, carries that as a DISCOVERED ISSUE. Recheck it, and do not paper over
  it here.

## 1. Repair the dead post-apply refresh hook

Replace the `apiBurstRefresh` call in `refReparentPickerRefresh` with the existing
ledger-tools refresh that actually updates open task, lane, and dashboard surfaces after
an external bob write. Survey how other CLI-writing APIs refresh, and the burst-lane
scheduler (`burstRefreshScheduleLane`/`burstRefreshRunLane`). Prefer an existing lane
over a new mechanism. If Obsidian's own file-change events already cover every surface,
delete the dead call instead. In either case, add a unit assertion that the refresh hits
a real method. Also check the YAML offer's applied path (174g) for the same dead hook.

## 2. Make the reparent acceptance runner genuine

Rewrite `scripts/obsidian-ref-reparent-acceptance-e2e.cjs` and
`scripts/obsidian-ref-reparent-acceptance-e2e-flows.cjs`, reusing
`obsidian-record-card-e2e.cjs`, which provides provenance, `initScratchGit` with its
local bare `origin`, and the CDP helpers. Also reuse the Ref Card runner's shim pattern.

- Copy the fixture from `BOB_CLI_DIR/tests/fixtures/ref_tasks/vault`. Add anything the
  flows need, such as a frontmatter-owned ref, an ordinary task with a walk, a reading
  task's managed embed, and an arbitrary body embed, as scratch-only seeded files.
- Install and enable both `bob-ledger-tools` and `bob-navigation-hotkeys`, along with
  any plugin the default hotkey routes require. Wait until both are loaded and
  `props_ref_reparent_v1` is confirmed through the real catalog probe before driving any
  gesture.
- Add a reparent-specific bob shim. It must log every invocation, apply an optional
  file-flag delay to `ref reparent`, and hide `props_ref_reparent_v1` from the catalog
  for the old-binary case. Read 298v to see which command the capability probe parses.
  Successful mutations must reach the real bob. Never seed controller state or stub
  results.
- Drive real key events and rendered controls, then assert final disk bytes, editor
  state, focus, and the shim's invocation log:
  1. **Ctrl+Shift+-** on a task-owned ref: the picker opens, the user filters and
     selects, Enter applies, and the reference parent, reading task, and embed move
     together. Assert that the block ID, path, annotations, and an unrelated unsaved
     edit survive. Assert the real consequence/toast wording ("now lives under X"), that
     the scratch remote received the commit, and that the open source and destination
     panes show the moved task (this proves step 1).
  2. **Managed-embed Ctrl+Shift+M**: the same picker opens and the reference pane and
     cursor are retained. Ctrl+Shift+M on an arbitrary body embed does not take this
     route. Ctrl+Shift+M on an ordinary task uses the JS mover, parks the walk, and logs
     no `ref reparent`.
  3. **Lives under**: click the Ref Card row for both a task-owned and a
     frontmatter-owned ref. Show the disabled current residence, the eligible choices,
     and the preview consequence. Reading and File name keep their routes. Capture
     screenshots of the light-theme layout, review them yourself, and record the
     verdict.
  4. **YAML offer**: on a first-ever props Source excursion with no hand-seeded state,
     edit `parent:` in the editor, add an unrelated edit, and press Done. The offer must
     appear. Enter moves the reading task. In separate runs, Esc, q, and Ctrl+[ each
     restore exactly the old parent bytes while the unrelated edit survives. Exercise
     focus inside and outside the modal.
  5. **Fallbacks**: with the capability hidden, and separately with the ledger API
     missing or version-skewed (disable ledger-tools or mutate `api.openRefReparent`'s
     version), Ctrl+Shift+- on an exact ref shows guidance, writes nothing, and never
     reaches the generic parent writer or `bob props`.
  6. **Delayed apply**: with the shim delaying `ref reparent`, press Enter and then
     dismiss. Exactly one apply happens, a refresh happens, and no stale picker reopens
     or steals focus. One save-conflict case (two divergent panes on an affected path)
     refuses before any spawn.
- Keep the console.error and exception gates. Write a structured report with the bob and
  plugin source SHAs, the binary hash, per-check detail, the screenshots, and the visual
  verdict. Keep `scripts/test-obsidian-ref-reparent-acceptance-e2e.cjs` in `test:unit`
  and extend its offline self-test to cover the new shim, the fixture resolution, and
  the plugin install list.

Any flow failure that reveals a product defect is epic work. Fix it in the owning
fragment, add a unit regression, rebuild, and rerun until the verdict is **GO**. Do not
weaken an assertion to pass.

## 3. Run acceptance on athena

apollo has no xvfb or Obsidian. athena has `/usr/bin/xvfb-run`, node v20.19.2 (which
supports `--experimental-websocket`), and `/snap/obsidian/current/app/obsidian`, and is
reachable with `ssh athena` (see `tailnet.md` memory). Use one private scratch root on
athena, for example `~/.cache/<your-agent-name>-reparent-acceptance/`. Never use
athena's SASE workspaces or `~/bob`.

1. Run `git bundle create <tmp>/bob-cli.bundle HEAD` in your bob-cli checkout, copy the
   bundle with scp, and `git clone` it on athena. `findBobProvenance` requires a clean
   checkout and `BOB_BIN` equal to `<cargo target_directory>/debug/bob`. Then run
   `cargo build --locked --bin bob` (about 3 minutes).
2. Rsync the bob-plugins working tree, excluding `node_modules`, then run `npm ci`.
3. Run
   `BOB_BIN=<clone>/target/debug/bob BOB_CLI_DIR=<clone> TMPDIR=/tmp xvfb-run -a node --experimental-websocket scripts/obsidian-ref-reparent-acceptance-e2e.cjs --out <evidence> --report <evidence>/report.json`
   with an explicit timeout of at least 30 minutes. Copy the evidence back. Register the
   report and screenshots with `/sase_artifact`, so the close notes cite artifact refs.
4. Remove the athena scratch root when you are done.

Update `docs/develop/validation.md` only where the runner's invocation or its covered
scope changed.

## 4. Verify and deploy

In bob-plugins, run `npm ci`, `npm run build`, the focused reparent suites, the full
`npm test`, `npm run validate`, and `npm run docs:check`. In bob-cli, run
`just docs-gen`, `just docs-check`, and `just check` with an explicit long timeout, at
least 45 minutes. The previous coder's `just check` died at a 9-minute tool timeout. If
a command is killed by its timeout, rerun it with a larger one. Do not run
`just check-full`.

These failures may remain only with unchanged-base evidence and exact attribution:

- the bob-cli-vh write-safety rename/dead Done failure (`1 !== 0`);
- the bob-cli-um editor CPU budget failure;
- the bob-cli-vg.7.1 glossary drift, while e4db0e78 is still unregenerated on master.

Deploy the final builds with
`bob plugins sync --repo <opened-bob-plugins-path> --no-pull -p bob-ledger-tools -p bob-navigation-hotkeys`,
listing only the plugin IDs that changed. Follow the protected-deploy rules in AGENTS.md
and never pass `-F` on your own.

## 5. Close the epic and its parent phase in this turn

1. Re-read `bob-cli-vg.6.1`, every child and its notes, and the linked plan through the
   audited commands. Confirm that every acceptance obligation in the original plan's
   Integration section is now backed by the GO report.
2. Run `sase bead epic-symbols bob-cli-vg.6.1`. There were none at audit. Resolve or
   re-key any entry only to a still-open owner that needs it.
3. Run `sase bead close bob-cli-vg.6.1 --note "<verification>"`. The note records:
   - the verified source and commits: 2138f159, 630aa882, 6c104d40, 041e8f0c, e1cd8c29,
     the lander's 174ea split, and this tale's commit;
   - the GO acceptance report artifact and its screenshot verdict;
   - the gate results and the deployment evidence;
   - the follow-up dispositions:
     - .1 #1 and .3 #2: the pre-existing rename/dead Done defect. +1 was added to
       bob-cli-vh; no new task.
     - .1 #2 and .3 #3: the editor CPU budget issue. +1 was added to bob-cli-um, with a
       DISCOVERED ISSUE note on bob-cli-s9.19.7; no new task.
     - .2 #1: the scoped ScanContext compile break, already fixed by f159d8e1. Recorded
       on bob-cli-vf; the task was declined.
     - .2 #2 and .3 #1: real-Obsidian acceptance. External tasks were declined because
       this is epic work, and it is now done by this tale.
     - Land audit 2: the 174e line-limit break was fixed by the lander. The glossary
       drift from e4db0e78 was recorded as a DISCOVERED ISSUE on bob-cli-vg.7.1, with no
       task. The dead refresh hook was fixed in step 1.

   Never pass `--force`. If symbols or descendants block the close, finish them and
   retry.

4. Run `just symvision` if the recipe exists. `just --summary` currently has none, so
   record that it is unavailable. Open the plans repo through `/sase_repo` and set
   `status: done` in the frontmatter of the exact PLAN file shown by
   `sase bead read bob-cli-vg.6.1` (`202612/ref_reparent_obsidian_gestures.md`).
5. Run `sase bead read bob-cli-vg.6.1 -r "Need the parent link"` and
   `sase bead read bob-cli-vg.6 -r "Verify child completion fulfills parent phase"`. The
   parent is **phase bob-cli-vg.6**, plugin-gestures: Ctrl+Shift+- on ref notes,
   Ctrl+Shift+M on the managed embed, the capability-gated Lives under row, and the
   YAML-excursion offer through `refReparent`. Verify that the closed child covers all
   four. Run `sase bead epic-symbols bob-cli-vg.6` (none at audit), then run
   `sase bead close bob-cli-vg.6 --note "<verified child completion, the four entry points, guarded YAML offer, old-binary fallback, GO acceptance, deployment>"`.
   Leave **bob-cli-vg** and its plan to their waiting land agent. If the phase is
   incomplete or ambiguous, note the blocker on it and report it.
6. Finish through `/sase_final`, declaring commits for bob-plugins, the plans sidecar,
   and any bob-cli change. Do not run git commit manually.
