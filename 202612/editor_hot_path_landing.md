---
tier: tale
size: medium
title: Finish the editor hot-path landing
goal:
  Bob editor typing is no more expensive than before epic bob-cli-s9.15.1, its CPU gates
  hold on every athena Node runtime and time the full historical composition, a fresh
  checkout names npm ci, and the epic and its parent phase close.
decisions:
  runtime:
    ask:
      Should the editor CPU ceilings be calibrated to hold on both athena Node runtimes?
    choices:
      both:
        One ceiling from the slower of Node 22.14.0 and 20.19.2; same gate in every
        shell
      pin22:
        Pin Node 22 via .nvmrc/engines; preflight refuses other majors; calibrate on 22
        only
    default: both
    why:
      Agents reach either runtime today; one honest ceiling avoids a runtime-only test
      block
    answer: both
proposed_by: bbugyi200.athena.bob-cli-s9.15.1.land
proposed_with: claude/opus
bead: bob-cli-s9.15.1
decided_by: auto
status: done
---

- **PARENT:**
  [202612/plugin_editor_hot_path.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/plugin_editor_hot_path.md)
- **BEAD:**
  [bob-cli-s9.15.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-s9/bob-cli-s9.15.1.md)
- **AGENTS:**
  - [bbugyi200.athena.bob-cli-s9.15.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.15.1.land.md)
- **COMMITS:**
  - [86b12ac](https://github.com/bobs-org/bob-plugins/commit/86b12ac3eef5112842200d68a1b4a90f058f057a)
    — perf(editor): optimize daily editor update hot paths

# Plan: Finish the editor hot-path landing

## Context

This tale is the remaining work of epic `bob-cli-s9.15.1` (plan
`plan:202612/plugin_editor_hot_path.md`), which is phase `bob-cli-s9.15` of epic
`bob-cli-s9`. Its land agent verified all eight phases and the real-Obsidian acceptance,
then found five unresolved epic-caused issues. Read these before starting:

- `sase bead read bob-cli-s9.15.1 -r "Need the land audit and triage notes"`. Notes #4
  (LAND AUDIT) and #5 (FOLLOW-UP TRIAGE) are the authority for this tale.
- `sase artifact read file:explicit:876e54b6a10120680a643d16 "Need the landing CPU A/B evidence"`.
  It holds the both-runtime gate results, the same-harness baseline A/B, the bisect,
  per-provider typing costs, and the CPU profile.
- `sase artifact read file:explicit:06185f69398eb2e4dda44b77 "Need the epic's original CPU calibration"`.

All code work is in the linked `bob-plugins` repository. Open it with `/sase_repo`
(`sase repo open bob-plugins -r "..."`), read its `AGENTS.md`, and use paths below
relative to it. Plugins with `src/fragments.json` are built from `src/` fragments; never
hand-edit generated `main.js`, and keep every hand-edited fragment at or below 1000
lines.

Binding decisions (read each with `sase memory read decisions:<keyword> -r "<why>"` if
you touch the behavior). This is performance and test-infrastructure work, so none of
these may change observable output:

- `decisions:task-reqs-are-met-with-their-task` and `decisions:task-block-anatomy`:
  requirement ownership, states, roles, and marks keep their meaning. No task bytes
  change.
- `decisions:drawers-keep-their-names`.
- `decisions:theme-hue-is-config-pin-exempt-area-hash`: cached facts never replace
  current hue/catalog inputs.
- `decisions:pomodoro-names-are-configured-types`: ledger-type marks keep resolving
  configured types exactly as today.
- `decisions:cabinets-absorb-catalogs-at-render-time`.
- `decisions:decision-rules-are-read-at-planning-time`: read any other governing record
  before an unexpected semantic change. Performance never authorizes one.

The epic's binding constraints still hold. Keep
`prettyRenderInlineFieldsInLivePreview = true`. Disable no feature, plugin, mark, or
pill to meet a budget. Add no persistent cache, daemon, timer, cross-plugin runtime
dependency, or user-visible option. Leave the background refresh lanes and gesture
writers alone. bob-chips keeps standalone loading. The pre-epic historical ceiling was
14 ms; no legacy ceiling may reach 14 ms or more.

Environment notes from the landing:

- `node` on athena's agent PATH is nvm Node v22.14.0. `/usr/bin/node` is Debian Node
  v20.19.2.
- `npm ci` is required in a checkout without `node_modules`.
- For `npm test` and `npm run docs:check`, build bob-cli with `cargo build`, then set
  `BOB_BIN=<bob-cli checkout>/target/debug/bob` and `BOB_CLI_DIR=<bob-cli checkout>`. A
  stale workspace binary fails the relate test (tracked by `bob-cli-l8`).
- Real-Obsidian runners need a short `TMPDIR` (for example `TMPDIR=/tmp/btmp`; see
  `bob-cli-np`) and `xvfb-run -a`.
- Run anything longer than a few minutes through `/sase_monitor`.

## Step 1: npm ci preflight (epic note #2)

`33b4bfe1` added `package-lock.json` and the `@codemirror/state` / `@codemirror/view`
devDependencies. Their only real `require`s are in
`scripts/test-editor-update-cpu-performance.cjs` and
`scripts/test-ledger-tools-daily-context-incremental.cjs`. A checkout without a fresh
`npm ci` fails with `MODULE_NOT_FOUND`, and several agents misreported that as a
pre-existing failure.

- Add a small preflight script (for example `scripts/test-preflight.cjs`). It exits
  nonzero with one actionable message naming `npm ci` when:
  - either `@codemirror` package cannot be resolved from the repo root, or
  - `node_modules/.package-lock.json` is missing or older than `package-lock.json`.

  It must not touch the network or install anything.

- Run it first in the `test`, `test:unit`, and `test:perf` package scripts.
  `npm run validate`, `build`, and `docs:*` need no CodeMirror dependency and stay as
  they are.
- Add a focused unit test. Inject a fake root, then cover: missing package, stale lock,
  current install, and the message text. Register it explicitly in `test:unit`.
- Document the `npm ci` setup step in `AGENTS.md` (keep `CLAUDE.md` identical if it
  mirrors `AGENTS.md`) and in `docs/develop/validation.md`.

## Step 2: time the full historical composition again

Since `22c3cf62`, `buildWorkload()` in `scripts/test-editor-update-cpu-performance.cjs`
filters `timedViewPlugins` before `settleChips()` pushes bob-chips' Live Preview
ViewPlugin. That silently dropped `chips:livePreview` from the historical typing,
cursor, selection, and viewport loops; the pre-epic loop timed it.

- Build the timed composition after chips settle. Drawer and anatomy stay excluded from
  the legacy loop; the expanded workload already times them under separate ceilings.
- Add assertions that the timed composition contains `chips:livePreview` and every
  `HISTORICAL_HOTSPOTS` label, and excludes nothing except drawer and anatomy.
- Correct the inventory and validation prose that describes the historical composition.

## Step 3: same-harness baseline A/B procedure

All typing and cursor comparisons in this tale use one harness on both trees. Reproduce
the landing's method and document it in `docs/develop/editor-performance.md`:

1. `git archive 52934af1650fbb01060701047cf6e42ec8239ffd` into a private temp directory
   outside every repo. `git init` and commit it there, because the harness reads
   `git rev-parse HEAD`. Copy in the current gate file and
   `scripts/cpu-work-perf-support.cjs` under non-colliding names; rewrite the helper
   `require` to the copied name. Copy `node_modules`.
2. Run only the legacy test
   (`--test-name-pattern='synthetic editor updates fit CPU budgets'`) on baseline and
   candidate, interleaved, for at least three rounds per runtime (`node` and
   `/usr/bin/node`). Record load, SHA (or scratch SHA plus a working-diff hash), typing
   best/median, and cursor best/median.

A tiny helper script is optional. If you add one, keep it outside `test:*` and document
it. Never commit baseline trees or profiles.

## Step 4: remove the legacy typing regression

On the identical harness, pre-epic typing best was about 9.2 ms on Node 22 and 11.7 ms
on Node 20. The candidate is about 11.7 ms and 13.9 ms. The regression entered with
`4a257f62` (daily-context) and `22c3cf62` (task-structure). Fix the causes without
changing any output:

1. **`015b-daily-context-incremental.js` `dailyContextDocState`.** For each new document
   it runs `Array.from(editorDocumentFacts(doc).lines())`, materializing per-line source
   facts for every line, then joins the full text. In the profile,
   `editorLineSourceFact` is the largest self-time, mostly through this path. Make the
   document state lazy:
   - Take whole text from CodeMirror's `doc.toString()`, or a cached string, only for
     consumers that need it.
   - Serve line text and offsets through the shared facts on demand.
   - Never build per-line source facts for unrequested lines.

   Check every caller (gcal 291, Pomodoro theme 279, home 273, ledger type 268, mail
   271e, Gmail hint 271i, no-reply 264b). Keep
   `scripts/test-ledger-tools-daily-context-incremental.cjs` and each family's suite
   green.

2. **`268-plugin-ledger-type-marks.js` `ledgerTypeMarkCachedLinks`.** It reruns
   `ledgerTypeMarkLinks(docState.text)` (`137-ledger-type-marks.js`, which walks
   `todayEachOpenEntry`) over the whole note on every keystroke. Reuse the previous
   document's link list when the transaction cannot change Pomodoro-entry structure or
   any link token. Otherwise rescan at most once per new document, with offsets mapped
   through the ChangeSet. Offscreen, same-note, and cross-note target resolution must
   stay identical. Add a differential test: incremental links versus a fresh
   `ledgerTypeMarkLinks` over an edit sequence that includes edits inside, above, and
   outside the Pomodoros section and newline inserts and deletes.
3. **`264-plugin-task-reqs.js` requirement model.** `taskReqModelForDoc` →
   `editorDocumentIndex` → `taskReqForest` rebuilds the full forest on every in-line
   edit. For a change whose touched old and new lines keep the same requirement-grammar
   classification, derive the new model from the previous one by mapping offsets and
   refreshing only the touched rows. Grammar classification covers list marker, indent,
   checkbox state, global filter/task tag, requirement token, and fence markers. Any
   other edit still rebuilds once per new document, and a structural edit never
   invalidates only the edited line when an offscreen owner can affect descendants. Keep
   model grammar, twins, and all vector fixtures unchanged. Add a differential test:
   incremental model versus full rebuild over random and hand-picked edit sequences,
   including offscreen owners, nested owners, dropped/carried/excluded states, fences,
   and undo.
4. Re-profile the legacy typing loop with
   `node --cpu-prof --test --experimental-test-isolation=none --test-name-pattern=...`.
   Bank marks fluctuated between 0.8 and 1.6 ms/op against a 0.77 base. If bank marks,
   block marks, or any other timed provider still costs more than its baseline, fix it
   the same way.

**Acceptance (Step 3 method, chips restored):** for each runtime, the candidate's mean
legacy typing best across interleaved rounds is at or below the baseline's. Cursor plus
scroll keeps at least a 30% improvement over baseline. Expanded typing does not rise
above its value before this tale. Keep the deliberately-expensive-update probe failing.

## Step 5: recalibrate the CPU ceilings

> [!decision] runtime = both Run three unchanged-tree calibration runs on each runtime
> (nvm Node 22.14.0 and `/usr/bin/node` 20.19.2). Each ceiling is max run-best across
> both runtimes × 1.25, rounded up to 0.5 ms. Record both runtimes in the gate comment
> and docs.

> [!decision] runtime = pin22 Add `.nvmrc` (22.14.0) and
> `"engines": {"node": ">=22 <23"}`. The Step 1 preflight also refuses other Node majors
> and names `nvm use`. Calibrate three runs on Node 22 only, and document that the gate
> is Node-22-specific.

- Wait for 1-minute load below 5 before each run. Use a `/sase_monitor` sleep/poll loop
  bounded to three hours. If the host never gets there, calibrate at the lowest load
  seen and disclose it.
- Calibrate on the final source. Use a scratch commit in a private clone (Step 6) so the
  SHA is stable, and record the scratch SHA and working-diff hash.
- The 13 ms / 4.5 ms legacy and 47 / 28 / 1.5 / 27 ms expanded ceilings are this epic's
  own Node-22-only, chips-less values. Recalibration may move them, provided both legacy
  ceilings stay below 14 ms and every change shows its measurements. If legacy typing
  would land at 14 ms or more, return to Step 4 and fix the hotspot; never raise
  past 14.
- Update the comment block and constants in the gate, the "Synthetic CPU calibration"
  section of `docs/develop/editor-performance.md`, and the CPU-budget prose in
  `docs/develop/validation.md`. Remove the cross-runtime claim that 13 ms is "below the
  prior 14 ms ceilings" unless it holds on the same runtime.
- Prove the gate is stable: run the full gate file three times on each runtime against
  the final source, with no failures. Report results under load separately from
  calibration.
- Publish a sanitized Markdown summary of the A/B, profiles (function names and
  percentages only), and calibration with `sase artifact create --bead bob-cli-s9.15.1`.

## Step 6: bundle ceiling provenance

`b39442f3` raised `scripts/plugin-bundle-budgets.json` bob-ledger-tools from 8,335,327 /
8,752,094 (sha `460476d8`) to 8,775,087 / 9,213,842 (sha `33490e2e`) without separating
epic growth from concurrent growth, which the epic plan required.

- For every commit in `460476d8..33490e2e` that changed
  `plugins/bob-ledger-tools/main.js`, record its byte delta. Classify it as epic (commit
  trailer `SASE_BEAD=[bob-cli-s9.15.1...`) or concurrent.
- Record the split in the bundle section of `docs/develop/validation.md`.
- After this tale's changes, run `scripts/test-plugin-bundle-budgets.cjs`. Change a
  ceiling only if this tale's own growth exceeds it, using the documented
  `ceil(current_bytes * 1.05)` policy and recording provenance. Never raise or tighten
  an unrelated plugin's ceiling.

## Step 7: verification, deployment, real-app parity

1. Run the focused suites:
   - preflight, CPU gate, and daily-context incremental;
   - ledger-type, task-requirement vectors/twins, and the
     task-structure/anatomy/drawer/bank suites;
   - gcal/event, Pomodoro theme/home, mail/no-reply/Gmail-hint, and the copy/command
     chip suites.
2. Run `npm run build`, `npm run build:check`, `npm run validate`, `npm run docs:gen`,
   `npm run docs:check`, and the full `npm test` with fresh `BOB_BIN` and `BOB_CLI_DIR`.
   Run the CPU gate file on both runtimes as in Step 5.
3. Real-app parity. `scripts/obsidian-editor-viewport-e2e.cjs` refuses dirty plugin
   source, and this tale's own commit happens only at finalization. So:
   - `git clone` the linked checkout into a private temp directory, apply the working
     diff, and make a throwaway local commit there (never pushed).
   - Copy `node_modules`, then run `npm run test:e2e:editor-viewport` from that clone
     twice through `/sase_monitor`.
   - Expect 27/27 rebuild comparisons matched, no coverage failures, and zero
     unsupported shim calls.
   - Record the scratch SHA and the working-diff hash. Never publish vault content or
     raw profiles.
4. Run `bob plugins sync`, following `docs/develop/deployment.md` and the repo's
   sync-refusal rules. Never pass `-F` on your own. Confirm each changed plugin's
   deployed `main.js` SHA256 equals the working tree's. Then run
   `xvfb-run -a node scripts/obsidian-startup-smoke.cjs -e /snap/bin/obsidian --deployed-vault ~/bob`
   and expect no exceptions.
5. If any bob-cli file changes, run bob-cli `just check`; otherwise say so. Never run
   `just check-full`.

## Step 8: close the epic and its parent phase

This is the final step and must not wait for this tale's own commit, push, or CI.

1. Run `sase bead epic-symbols bob-cli-s9.15.1`. Resolve every listed `--epic-symbol`
   entry (wire it up, privatize it, add a non-test pragma, or delete it per the
   Symvision epic-whitelist policy). Re-key a Justfile line only to a still-open bead
   that needs the exemption. None existed at landing.
2. Close the epic normally: `sase bead close bob-cli-s9.15.1 --note "<verification>"`.
   The note must state:
   - the five fixed items with before/after numbers per runtime, the new ceilings, and
     artifact refs;
   - the land audit's verified state (eight phases, child epic `bob-cli-s9.15.1.8.1`
     real-Obsidian acceptance, CLI-only drift needing no editor integration);
   - every follow-up outcome from epic note #5, repeated in full;
   - which checks ran.

   If the close is rejected for leftover epic symbols, clean them up and close again.
   Never use `--force` to make the close succeed.

3. Run `just symvision` in bob-cli if the recipe exists; at landing it did not, so
   record that.
4. Set `status: done` in the frontmatter of the epic's plan file. Use the PLAN path
   printed by `sase bead read bob-cli-s9.15.1 -r "Need the plan path"`.
5. Parent phase `bob-cli-s9.15` ("Editor hot path in the Bob plugins") belongs to epic
   `bob-cli-s9`. Confirm the closed child epic met that phase's description:
   - full-document ViewPlugins viewport-scoped;
   - no decoration rebuilds on pure selection;
   - shared per-line passes;
   - a keystroke budget enforced on every runtime;
   - Dataview pills on (phase note #1).

   Run `sase bead epic-symbols bob-cli-s9.15` and resolve any entries. Then close only
   that phase: `sase bead close bob-cli-s9.15 --note "<what you verified>"`. Do not
   close or modify epic `bob-cli-s9`; its land agent is already waiting. If the phase is
   not satisfied, leave it open, note the blocker on it, and report it.
