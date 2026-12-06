---
tier: tale
title: Restore Bob Ledger Tools load by installing the project lifecycle mixin
goal:
  Daily notes show the Day Card and Day Strip again on athena and the Mac, and an
  uninstalled mixin can never build again.
size: small
decisions:
  athena_force:
    ask:
      May the fix overwrite athena's protected bob-ledger-tools deploy with -F when sync
      refuses it?
    choices:
      force:
        Drops the uncommitted pre-rebase lifecycle build, which crashes too and is on
        master as abd6ffa9
      hold:
        Athena keeps the crashing build; its cards and strips break on the next Obsidian
        reload
    default: force
    why:
      Its bytes are in no commit and the fix holds all their work, the case
      deployment.md allows -F
    answer: force
  build_guard:
    ask:
      Should npm run build and build:check also refuse a fragment mixin that no install
      fragment lists?
    default: true
    why:
      The lifecycle phase's build:check and focused tests were green while the mixin
      guard test was red
    answer: true
proposed_by: bbugyi200.athena.1km
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-06 13:42:08
status: wip
---

# Restore Bob Ledger Tools load: install the project lifecycle mixin

## Symptom

On the Mac, `2026/20261206.md` renders native Obsidian Properties instead of the Day and
Period Card. Its `bob-plan` fence also renders as an empty, plain code block labelled
`bob-plan` instead of the Day Strip and badges. Both surfaces belong to
`bob-ledger-tools` in the `bob-plugins` linked repo. Task chips registered earlier in
`onload` (ROOT, FRESH, and dates) still paint.

## Root cause (verified)

Commit `abd6ffa9` "feat(ledger-tools): add project lifecycle API" (phase `bob-cli-ux.6`
of epic `bob-cli-ux`, serving `decisions:project-cancel-takes-its-work`) made three
changes:

- It added `class BobLedgerToolsProjectLifecycleMixin` in
  `plugins/bob-ledger-tools/src/177-plugin-project-lifecycle-api.js`.
- It added `projectLifecycle: this.projectLifecycleApi()` to the eager
  `this.api = Object.freeze({...})` literal in `src/170-plugin-lifecycle.js` `onload()`.
- It never added the mixin to the `installBobLedgerToolsMixins(...)` list in
  `src/310-install-methods.js`.

The mixin is exported only to test helpers, so its methods never reach
`BobLedgerToolsPlugin.prototype`. `onload()` throws
`TypeError: this.projectLifecycleApi is not a function` while it builds `this.api`.
Everything after that point never runs:

- the `bob-plan` and `bob-ready-notes` code-block processors (this is the Day Strip
  host),
- the title-slot Property Card mounts,
- `plugin.api` itself, which other Bob plugins consume.

Evidence gathered during planning:

- The Mac's deploy stamp shows clean `2c386ec2` (master HEAD), deployed at 13:29:49
  local. Its `main.js` sha256 is `06502296…`, identical to master. The screenshot was
  taken at 13:30.
- At master HEAD, `node --test scripts/test-ledger-tools-bank-badge-hosts.cjs` fails 12
  of 12 tests with that TypeError at `BobLedgerToolsPlugin.onload`.
- The existing guard in `scripts/test-plugin-build.cjs`, "every committed plugin
  installs each mixin class its fragments define", fails and names
  `BobLedgerToolsProjectLifecycleMixin`. It is the only one of 202 declared mixins that
  is not installed.
- An in-memory probe that installed the mixin's methods before `onload()` ran `onload`
  to completion. It registered `bob-plan` and set `api.projectLifecycle.version === 1`.
  None of the mixin's method names collide with existing prototype methods.
- The phase's own notes record only focused tests (4/4), `build:check`, and the docs
  check. It never ran `npm test`, and `bob-plugins` has no CI workflow.

Athena's vault carries the same bug. Its `bob-ledger-tools` stamp is a dirty deploy
(base `dcfbc0d`) made by the lifecycle phase before it rebased and landed. Those bytes
match `abd6ffa9` except for the track-card hunk from `84244d03`, so no commit holds
them. A dry-run `bob plugins sync -p bob-ledger-tools` from a master checkout already
refuses to overwrite them.

## Implementation (in the `bob-plugins` linked repo)

Open the repo with `/sase_repo` (`sase repo open bob-plugins`) and read its `AGENTS.md`.
Start with `git fetch` and
`git log --oneline HEAD..@{upstream} -- plugins/bob-ledger-tools`. If master already
installs `BobLedgerToolsProjectLifecycleMixin`, fast-forward to it and skip to Build and
verify. Run `npm ci` first, because the checkout has no `node_modules`.

1. **Install the mixin.** In `plugins/bob-ledger-tools/src/310-install-methods.js`, add
   `BobLedgerToolsProjectLifecycleMixin,` to the `installBobLedgerToolsMixins` list
   right after `BobLedgerToolsNotebooksMixin,`. Edit only `src/`; never hand-edit the
   generated `main.js`.

2. **Regression test through the real `onload`.** In
   `scripts/test-ledger-tools-project-lifecycle.cjs`, add a test that builds the real
   plugin through `./ledger-tools-harness.cjs`, using the `makePlugin()` pattern from
   `scripts/test-ledger-tools-bank-badge-hosts.cjs` (`makeFreshnessApp` and
   `withMissingConfig`). The test calls `onload()` and asserts five things:
   - `onload()` does not throw,
   - `typeof LedgerToolsPlugin.prototype.projectLifecycleApi === "function"`,
   - `plugin.api.projectLifecycle.version === 1`,
   - `plugin.api.projectLifecycle` is frozen,
   - `plugin.codeBlocks["bob-plan"]` is a function.

   The existing tests in this file build the mixin prototype in isolation, which is why
   they stayed green.

3. **Build-time guard** (only when `build_guard` is approved).

   > [!decision] build_guard In `scripts/build-plugins.mjs` `validatePlugin()`, next to
   > the existing "fragments omitted from manifest" check, collect every
   > `^class (\w+Mixin)\b` that the plugin's manifest fragments declare. Also
   > concatenate the text of fragments whose basename matches `/install/i`, the same
   > rule the unit test uses. Throw
   > `[<id>] mixin classes no install fragment lists: <Name> (src/<fragment>)` for every
   > declared mixin that the install text never names as a whole word. Plugins that
   > declare no mixins are unaffected. `npm run build`, `npm run build:check`,
   > `npm test`, and `npm run validate` all fail on the bad state. In
   > `scripts/test-plugin-build.cjs`, add a fixture test that uses that file's existing
   > temp-repo fixture helpers, or a minimal temp repo if none exist. The test asserts
   > that `buildPlugins` rejects a plugin declaring an uninstalled mixin with that
   > message, and accepts it once an install fragment lists the mixin. Keep the existing
   > committed-tree test. Confirm that every opted-in plugin still builds.

   > [!decision] build_guard = no Skip this step; steps 1–2 alone fix the bug.

## Build and verify

- `npm run build`, then `npm run build:check`. The generated
  `plugins/bob-ledger-tools/main.js` must change only by the install-list line.
- Run the full `npm test`. The onload suites (for example
  `test-ledger-tools-bank-badge-hosts.cjs`) and the mixin-install test must now pass. A
  failure that this change did not cause, such as one from the concurrent gap-ghost
  commit `2c386ec2`, is not this plan's to fix. Record its exact output and file it
  through `/sase_new_task`.
- `npm run docs:check` (required by the repo's `AGENTS.md`).
- Run the real isolated Obsidian startup smoke, which detects plugin-load failures:
  `xvfb-run -a npm run smoke:obsidian -- --report /tmp/obsidian-smoke.json`.
  Prerequisites (`/snap/bin/obsidian`, `xvfb-run`, Node 22) are present on athena.
  Report its verdict and do not claim a pass if it is skipped.

## Deploy

- **athena:** `bob plugins sync --repo "$PWD" --no-pull --dry-run -p bob-ledger-tools`.
  If it refuses because of the dirty deploy described above, follow the decision.

  > [!decision] athena_force = force First confirm that the refusal still names the
  > uncommitted `dcfbc0d` build from 2026-12-06T18:13:56Z. If it names a different
  > deploy, stop and follow AGENTS.md's refusal procedure instead. If it matches, run
  > `bob plugins sync --repo "$PWD" --no-pull -p bob-ledger-tools -F`, then the
  > post-sync gate:
  > `npm run smoke:obsidian -- --deployed-vault ~/bob --report /tmp/obsidian-smoke.json`.

  > [!decision] athena_force = hold Do not force. Report that athena still carries the
  > crashing build and how to deploy over it.

- **Mac:** the Mac deploys from its own clean checkout, which pulls from origin, so it
  can only pick up the fix after it lands. Do not copy files to the Mac by hand. In the
  final report, tell Bryan to rerun `just install-all` on the Mac once the fix lands.
  That pulls master, deploys plugins, and restarts Obsidian. Alternatively, he can run
  `ssh mac 'bob plugins sync -p bob-ledger-tools'` and then reload Obsidian. The Mac's
  stamp is a clean ancestor, so no `-F` is needed there.

## Acceptance

- `BobLedgerToolsPlugin.onload()` completes in the harness. `bob-plan` is registered and
  `api.projectLifecycle` v1 is exposed.
- `npm run build:check` and `npm test` pass, or any remaining unrelated failures are
  filed and reported with their exact output.
- athena's vault runs the fixed bundle, or, under `athena_force = hold`, the report
  states why it does not.
- After Bryan refreshes the Mac, `2026/20261206.md` shows the Day Card in place of
  native Properties and the Day Strip inside `bob-plan`.

## Out of scope

- Making `onload()` fail open per API namespace, so that one missing factory cannot take
  down unrelated surfaces.
- Adding a CI or landing gate to `bob-plugins` that runs `npm test`.
- Teaching the deploy guard to recognize a dirty deploy that later landed through a
  rebase.

Mention these as possible follow-ups in the report; do not implement them.
