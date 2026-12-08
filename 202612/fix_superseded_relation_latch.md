---
tier: tale
title: Fix silent superseded-by relation commit when the source has dependents
goal:
  Moving close labels like "superseded by" commit from the Obsidian relation card, and ↵
  is never silently dropped.
size: medium
decisions:
  progress:
    ask:
      Should the relation card show a working state while a moving close waits on bob?
    choices:
      strip:
        Strip and footer read "checking with bob…" then "moving dependents…" until the
        Notice
      none:
        The card stays unchanged for the 5–10 s of bob calls, then the Notice appears
    default: strip
    why:
      On the Mac a moving close waits 5–10 s on bob; an unchanged card makes a working ↵
      look broken
    answer: strip
  e2e:
    ask:
      Should a real-Obsidian e2e drive the moving supersede through the real ⌃↵ and ↵
      handlers?
    choices:
      add:
        An xvfb/CDP e2e plus offline self-test; runs only where Obsidian exists (athena)
      skip:
        Only unit tests and the stricter DOM stub guard it; no real DOMTokenList check
    default: add
    why: The stub classList accepts any token, so only real Obsidian caught this bug
    answer: add
proposed_by: bbugyi200.apollo.i3--1
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-08 12:01:22
status: wip
---

# Fix: "superseded by" does nothing when the source task has dependents

Work item: `bob#^fix-superseded-relation` in the Bob vault (`bob.md`). The video
`vid/20261208_101314.mp4` shows the Task Card's "Link with a relation" stage on
`sase_blog#^ref-sase-blog-zettel-261206` → `^ref-sase-blog-zettel-261208` with
"superseded by" selected. The row reads "⊘ cancels · ⛓ moves dependents", the strip
reads "may move 1 dependent", and ↵ does nothing: no Notice, the card stays open,
nothing is written. Bryan confirmed that ↵ did nothing, including on a second press.

All work is in the **bob-plugins** linked repo (open it with `/sase_repo`:
`sase repo open bob-plugins`), mainly the `bob-navigation-hotkeys` plugin. bob-cli needs
no change. `bob task relate --dry-run` and a live apply on a copy of the vault from
10:13 both cancel 261206, move its one dependent (`sase#^ref-sase-sh-publish-runway`) to
261208, and write the MOVED and LINKS lines.

## Root cause (reproduced in real Obsidian)

Two bugs combine to latch the picker's `opening` flag, after which every ↵ is ignored
without any feedback:

1. **Spaced class tokens throw while rendering.** `renderRelationLabelItem`
   (`plugins/bob-navigation-hotkeys/src/426-picker-relation-stage.js`, the
   `addElementClasses(...)` call around lines 772–783) passes
   `"is-disabled is-relation-complete-disabled"` (and the `…-cancel-disabled` twin) as
   _one_ class name. `addElementClasses` (`src/210-rename-and-line-context.js`
   ~line 118) calls `el.classList.add(name)` per argument, and the real
   `DOMTokenList.add` throws `InvalidCharacterError` for a token containing whitespace.
   This was introduced on 10-28 (`6c73e84e`) but only throws on a **disabled**
   close-label row.
2. **On first render every moving row is disabled when the source has dependents.**
   Since `05cb6f08` (12-01, moving-close preview), `beginRelationMovePreviewStage` sets
   the capability to `pending` and resolves the `bob task relate --help` probe
   asynchronously. As a result `relationMoveStateForLabel`
   (`src/428c-relation-move-preview.js` ~684–687) returns the refusal "Checking bob task
   relate support…" whenever `needsCapability`, i.e. whenever the dependent estimate is
   not a verified zero. `428-picker-relation-label-vocabulary.js` ~730–736 then disables
   every moving label row, including "superseded by", "duplicate of" and "implemented
   by".
3. **The ⌃↵ handler latches before the throw.** In `src/450-picker-keydown.js` (~lines
   136–160) the Links ⌃↵ handler runs
   `this.opening = true; Promise.resolve(this.chooseRelationTask(item, { withLabel: true }))…finally(() => { this.opening = false; })`.
   `chooseRelationTask` → `showRelationLabelStage` → `renderAll` are synchronous, so the
   `InvalidCharacterError` escapes **before** `Promise.resolve` wraps it. `.finally` is
   never attached and `opening` stays `true`. The stage has already switched, the
   capability probe resolves about a second later, and the card re-renders cleanly, so
   it looks normal. From then on `openItemAtIndex` (`src/200-filtered-picker-modals.js`
   ~356) returns at `if (this.opening) return;` for every ↵ and every row click.

**Why "when the src task has deps".** A source with no open dependents gets a
verified-zero estimate, so `needsCapability` is false, no row is disabled, nothing
throws and `opening` resets. Bryan's earlier "superseded by" on `^tasks-groups` and the
10:47 "implemented by" on `sase#^ref-winter-launch-window` both took this path.

**Evidence.**

- _Real Obsidian, athena:_ Obsidian 1.15.1 under xvfb, the deployed build `2a28b6a3`,
  and a scratch copy of vault commit `3065c7fa4`, with every key sent through the real
  `picker.handleKeydown`.
  - ⌃↵ on 261208 threw
    `InvalidCharacterError: … token provided ('is-disabled is-relation-complete-disabled') contains HTML space characters`,
    from `addElementClasses` ← `renderRelationLabelItem` ← `renderResults`.
  - Straight after that throw, `stage === "relation-label"`, `opening === true` and the
    capability was still `pending`. One second later `opening` was still `true`.
  - Typing "super" and pressing ↵ on "superseded by" entered only `openItemAtIndex`.
    `commitRelationLabel` never ran, there was no Notice, and the vault did not change.
  - Control: setting `picker.opening = false` and pressing ↵ again went
    `commitRelationLabel` → `commitRelationMoveLabel` and landed
    `bob task relate: "…261206…" superseded by "…261208…"`.
  - Control: a source with no dependents did not throw, and `opening` reset within 1 s.
- _Vault history:_ there has never been a `bob task relate:` commit, which fits a moving
  close from the Obsidian card never having worked since it shipped.
- _Mac:_ the deployed `bob-navigation-hotkeys` is `2a28b6a3` (bob-plugins HEAD).
  Obsidian restarted at 09:26:40 EST after that deploy, and the Mac runs bob 0.8.0.

The unit suites missed this because the shared DOM stub (`scripts/modal-harness.cjs`,
`ElementStub.classList`) accepts any string.

## Governing decisions

- `decisions:relation-card-tab-accepts-ctrl-d-hides`: relation-card state is the query
  plus a `selectedKey`, and selection is by key. Nothing here changes key handling or
  selection; only rendering and latch release change.
- `decisions:answering-advances-the-walk`: a short gesture lock swallows double presses.
  `opening` is that lock and it stays. The fix only guarantees it is always released,
  including after a synchronous throw.

## Changes (bob-plugins)

Edit only `src/` fragments, never the generated `main.js`. Each hand-edited fragment
must stay at or below 1000 lines. Read the bob-plugins `AGENTS.md` first.

### 1. Never pass a spaced class token to `classList`

- `src/426-picker-relation-stage.js`, `renderRelationLabelItem`: pass `"is-disabled"`
  and `"is-relation-complete-disabled"` / `"is-relation-cancel-disabled"` as separate
  arguments. Keep the same classes and the same conditions.
- `src/210-rename-and-line-context.js`, `addElementClasses`: split each argument on
  whitespace and drop empties before `classList.add`, so a future spaced token can never
  throw. Check the other `addElementClasses` / `classList.add|remove|toggle` call sites
  for multi-token strings. The audit found only the two above; `createDiv({ cls })`
  strings are fine.

### 2. Always release the picker latch, and never fail silently

- Add one small helper in an existing appropriate fragment, for example
  `runPickerLatchedGesture(picker, run, { onError })`, that:
  - sets `picker.opening = true`;
  - runs the gesture as `Promise.resolve().then(run)`, so a synchronous throw becomes a
    rejection;
  - closes the picker when the result is `=== true` and the picker is still open,
    exactly as today;
  - on error, calls `console.error` with a `[bob-navigation-hotkeys]` prefix and shows
    one Notice, e.g. "Could not open the relation field — see the console";
  - always sets `opening = false` in `finally`.
- Use it at every latched site in `src/450-picker-keydown.js` that currently does
  `this.opening = true; Promise.resolve(this.X(...))` or calls the gesture synchronously
  before chaining:
  - the Links ⌃↵ `chooseRelationTask(item, { withLabel: true })` (~147);
  - `confirmScheduleReview()` (~228);
  - `commitMarkedDependencies()` (~350);
  - `commitScheduledDateItem(item, { skipReason: true })` (~451). Keep each site's
    `if (this.opening) return;` guard, `preventDefault` / `stopPropagation`, and
    close-on-`true` behavior.
- Relation-label stage commit: wrap the stage's
  `openItem: (item) => this.commitRelationLabel(item)` (`426-picker-relation-stage.js`,
  `showRelationLabelStage` options) so a thrown or rejected commit logs and shows one
  Notice ("Could not link — see the console") and returns `false`. Today it is an
  unhandled rejection with no feedback. Leave the base `openItemAtIndex` unchanged; it
  already releases `opening` in `finally`.

### 3. Working state while a moving close runs (decision `progress`)

> [!decision] progress = strip In `commitRelationMoveLabel`
> (`src/429b-relation-move-commit.js`):
>
> - Set a picker field, e.g. `relationMoveInFlight = "preview"`, right after
>   `beginRelationMoveTransaction`.
> - Set it to `"apply"` immediately before `applyRelationMove`.
> - Clear it in the existing `finally`, guarded by the same
>   `relationMoveTxnId === txn.id` check that releases `relationMoveBusy`.
> - At each phase change, call `refreshRelationConsequenceStrip()` inside try/catch.
>
> `relationMoveCloseConsequenceText` / the strip refresh
> (`src/428c-relation-move-preview.js`) render "⛓ checking with bob…" or "⛓ moving
> dependents…" while the field is set. `relationMoveFooterEnterLabel` gets a `working`
> detail that renders the ↵ hint as "working…". A second ↵ during the commit is still
> swallowed by the existing latches (`opening` / `relationMoveBusy`), and the strip
> already says the commit is running. Every existing exit and refusal Notice is
> unchanged.

> [!decision] progress = none Skip this section. The card stays as it is until the
> success or refusal Notice.

### 4. Tests

- `scripts/modal-harness.cjs`: make `ElementStub.classList.add/remove/toggle/contains`
  validate tokens like `DOMTokenList`:
  - a token containing whitespace throws an `Error` whose `name` is
    `"InvalidCharacterError"`;
  - an empty token throws one whose `name` is `"SyntaxError"`.

  Run the whole suite. Fix any real call site this exposes; do not loosen the stub. If a
  test suite has its own DOM stub for the relation-label render path (for example
  `scripts/test-navigation-relation-stage-render.cjs`), give that stub the same rule.

- Regression tests, in a new `scripts/test-navigation-relation-label-latch.cjs` or by
  extending the relation-stage render and move-commit suites:
  1. Rendering a disabled moving cancel row and a disabled moving complete row adds
     separate `is-disabled` and `is-relation-…-disabled` classes and does not throw.
  2. The bug scenario through the real handlers:
     - Links stage for a source with one open dependent, with the move capability still
       `pending`.
     - ⌃↵ through `handleKeydown` → `stage === "relation-label"` and `opening === false`
       after the microtask queue settles.
     - Query "super", select "superseded by", wait for the capability to become `ready`,
       then ↵ through `handleKeydown` → `commitRelationMoveLabel` is entered. The
       `taskRelate` API may be stubbed.
  3. Each of the four `450-picker-keydown.js` latched sites releases `opening` and shows
     one Notice when its gesture throws synchronously.
  4. If `progress = strip`: the strip and footer show the preview and apply states
     during a commit with a slow stubbed `taskRelate`, and clear on success, on a
     refusal and on a `stale()` exit.
- Register any new test file wherever the repo's `test:unit` script collects suites.

### 5. Real-Obsidian e2e (decision `e2e`)

> [!decision] e2e = add Add `scripts/obsidian-relation-move-e2e.cjs` plus its offline
> self-test wrapper (`scripts/test-obsidian-relation-move-e2e.cjs`). Model them on
> `scripts/obsidian-mint-confirm-e2e.cjs` and `scripts/obsidian-startup-smoke-lib.cjs`:
> isolated scratch vault and profile, CDP, never opens the live vault, and a
> `--self-test` that needs no Obsidian.
>
> Fixture:
>
> - one note with an open source task `^src` that has a BLOCKS line, and a target
>   `^tgt`;
> - a second note with an open dependent whose DEPENDS ON line points at `^src`;
> - a scratch `XDG_CONFIG_HOME` whose `bob/config.yml` has `relations.cancel_labels`
>   with `{label: superseded by, dependents: move}`;
> - the scratch vault `git init`-ed and committed, because a live `bob task relate`
>   makes a scoped commit;
> - `BOB_VAULT_SYNC_LOCK_FILE` and `BOB_VAULT_SYNC_STATE_FILE` pointing into scratch,
>   and `bob` on `PATH`.
>
> Drive everything through the real `picker.handleKeydown` by dispatching keydown events
> on the picker's input; under xvfb, CDP `Input.*` key events do not reach the page:
>
> - open the Links stage on `^src`;
> - ⌃↵ on `^tgt`;
> - type "super", select "superseded by", ↵.
>
> Assert:
>
> - no exception, and `opening` back to `false` after ⌃↵;
> - a `bob task relate:` commit lands;
> - `^src` is `[-]`, with `🪢 LINKS: superseded by …` and `🧱 MOVED:` lines;
> - the dependent's DEPENDS ON now names `^tgt`;
> - the success Notice appears.
>
> Add a no-dependents control that takes the JS close path.
>
> Enable only the essential plugin set: dataview, obsidian-tasks-plugin,
> task-status-cycler, bob-ledger-tools, block-id-prompt, bob-navigation-hotkeys,
> bob-project-tasks. Under xvfb the full Mac plugin set froze Obsidian's renderer while
> plugins loaded.
>
> Obsidian and xvfb exist on athena, not apollo. If the current host lacks them, copy
> the built plugin files and the e2e script into a scratch directory on athena and run
> it there. Record the run (pass/fail and its report path) in the final summary.

> [!decision] e2e = skip Skip this section. The stricter stub plus the handler-level
> regression tests are the only guard.

### 6. Build, validate, deploy

- `npm ci` if needed, `npm run build`, `npm test`, `npm run validate`.
- Bump the `bob-navigation-hotkeys` manifest patch version, as recent fixes do.
- If a doc under `docs/` describes the relation-label strip, footer or the moving-close
  flow (check `docs/bob-navigation-hotkeys.md` and `docs/task-card.md`), update it for
  any visible change, then run `npm run docs:check`.
- Commit in bob-plugins, then run `bob plugins sync`. If sync refuses an overwrite,
  follow the bob-plugins `AGENTS.md` / `docs/develop/deployment.md` rules; never pass
  `-F` on your own.

## Acceptance

- In the Task Card "Link with a relation" stage, a source with open dependents plus ⌃↵
  then ↵ on "superseded by" cancels the source through `bob task relate`. It moves the
  dependents, writes the LINKS and MOVED lines, and shows the success Notice with Undo
  relate. Shown by the e2e, or by the handler-level test plus a manual retry on the Mac.
- Pressing ↵ never silently does nothing. Any failure while opening the relation field
  or committing shows one Notice and releases the latch.
- Disabled relation rows render with separate classes and no exception.
- Sources without dependents still take the JS close path, unchanged.
- `npm test` and `npm run validate` pass, and the plugin is deployed with
  `bob plugins sync`.
- Final summary tells Bryan to retry the original gesture
  (`sase_blog#^ref-sase-blog-zettel-261206` superseded by `…-261208`). 261206 currently
  carries a DEPENDS ON to `bob#^fix-superseded-relation`, which clears when this task
  closes.
