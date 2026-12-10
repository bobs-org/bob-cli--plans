---
tier: tale
title: Finish book chapter surfaces and close bob-cli-wa.7.1
goal:
  Book cabinets and source opening prove current ownership, pass visual acceptance, and
  close bob-cli-wa.7.1 and parent phase bob-cli-wa.7.
size: medium
proposed_by: bbugyi200.athena.bob-cli-wa.7.1.land
proposed_with: codex/gpt-6-astra
bead: bob-cli-wa.7.1
status: done
---

- **PARENT:**
  [202612/book_chapter_surfaces.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/book_chapter_surfaces.md)
- **BEAD:**
  [bob-cli-wa.7.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-wa/bob-cli-wa.7.1.md)
- **AGENTS:**
  - [bbugyi200.athena.bob-cli-wa.7.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wa.7.1.land.md)
- **COMMITS:**
  - [02bf9dc](https://github.com/bobs-org/bob-plugins/commit/02bf9dcfd0ff4b850cc264f4860438d48b4000fb)
    — feat(cabinets): harden book chapter ownership and lifecycle

# Finish book chapter surface correctness and land bob-cli-wa.7.1

## Scope

Finish the remaining work in epic `bob-cli-wa.7.1`, whose approved design is
`plan:202612/book_chapter_surfaces.md`. Its parent is **phase `bob-cli-wa.7`** in epic
`bob-cli-wa`. This is one bounded plugin repair and acceptance task for one coder.
Finish this tale by closing `bob-cli-wa.7.1` and then only parent phase `bob-cli-wa.7`;
leave outer epic `bob-cli-wa` to its waiting land agent.

Read this epic and all four child beads with `sase bead read`, including the lander's
audit/triage note, and read the linked design through `sase artifact read`. Open
`bob-plugins` and `bob-mac-capture` through `/sase_repo` and follow their `AGENTS.md`.
Paths below are relative to the named repository. Recheck current source and intervening
commits before editing, retaining fixes already landed.

Work is primarily in bob-plugins. Keep the existing Rust contract and Swift caption
implementation. Do not redo outline extraction, project birth, overwrite, state
selection, catalog writing, or rename/reparent. No version, changelog, live book
mutation, memory, or new public CLI work belongs here. The outer epic owns documentation
and its live book exercise.

## Governing decisions

The approved choices remain `finishing=explicit`, `project_stem=book_prefix`, and
`unnumbered_units=yes`. Client display and navigation do not finish projects, change
lanes, add `#ref` to chapters, or create Today links.

- `decisions:cabinets-absorb-catalogs-at-render-time`: preserve the stored catalog bytes
  and leave them visible whenever a working replacement cannot own them.
- `decisions:album-tracks-are-stored-projections`: retain the adopted projection
  boundary; bob writes Chapters and clients render those stored rows.
- `decisions:card-editors-cover-authored-type-fields`: add no authored metadata; derived
  book/source facts remain read-only.
- `decisions:task-lanes-are-sticky` and `decisions:unblocked-tasks-are-offered`: opening
  or displaying a chapter never changes its lane or links a successor.
- `decisions:mac-capture-is-a-thin-client`: use bob's counts/current identity; retain
  optional book decoding and one queue row per reference.
- `decisions:bob-cli-releases-ride-a-daily-train`: no manual release changes.

## Verified baseline and concrete gaps

The lander reviewed every child note, the approved design, Rust book JSON, plugin source
and commits `5c8cb6e6`, `7823f4f7`, `62c9da97`, `72e83cbe`, `8e1970cd`, and Mac commit
`1dfe4995`. After `npm ci --ignore-scripts`, `npm run build:check` and the eight focused
suites listed below passed (182 tests). Passing existing tests do not cover the
following reproduced or source-confirmed defects:

1. In `plugins/bob-ledger-tools/src/241ti-plugin-cabinet-chapters-model.js`,
   `cabinetChaptersJoin` joins only by block id. A stored link `book_other#^ch-01`
   receives the Done state from `book_one.md/ch-01` and returns `match: valid`. It also
   returns `match: valid` for cold/loading detail. `241tk-plugin-cabinet-chapters.js`
   accepts those snapshots and claims the catalog. Its body builder can fall back to a
   previously accepted snapshot after fresh validation fails. The approved design
   requires project-plus-id proof, and cold/incomplete or invalid ownership must keep
   the stored catalog.
2. The Chapters provider sets `deferWhileHidden: true`, but the generic mount claim can
   hide the original before a closed cabinet body has been built.
   `cabinetChaptersReleaseSubscription` has no runtime caller; subscriptions persist
   until whole-plugin teardown. Its `onStackMounted` is called for every cabinet stack
   and unconditionally subscribes the path, even for non-book cards. This violates
   visible-book-only loading and per-mount cleanup.
3. In `241ak-plugin-ref-library-report.js`, project lookup returns the first of multiple
   reference owners. The probe with two valid rows for `book.md` returned `ref/one.md`
   instead of refusing ambiguity. In
   `plugins/bob-navigation-hotkeys/src/677g-chapter-target.js`, explicit chapter opening
   cannot hydrate a cold list index: it returns "No book reference owns this project"
   without any request. It also accepts retained detail marked `stale: true`,
   `error.code: identity-changed`, with a different `book.project`; the probe opened
   `old.pdf` at page 42 for the mismatched project.
4. `677-plugin-ref-pdf-open.js::openHighlightsTarget` handles audio before
   setting/resetting the existing launch guard. Two concurrent audio calls produced two
   opens with the guard false. The chapter Listen resolver also duplicates Ref Card
   source handling; preserve validated source/path handling when repairing this path
   rather than widening what can be opened.
5. `241tj-plugin-cabinet-chapters-dom.js` changes each proportional segment's flex
   weight to `Math.max(percent, 2)`. For lengths 1 and 999, rendered weights become 2
   and 99.9 rather than the declared 0.1 and 99.9. Unknown lengths should use equal
   segments, but known positive lengths must remain proportional.
6. Phase `bob-cli-wa.7.1.2` note #3 acknowledges that the mandatory real-Obsidian
   synthetic book screenshots were never added or inspected. The existing
   `scripts/obsidian-cabinets-e2e-lib.cjs` still uses `ref/attention.md` as a
   Properties-only fixture and its refusing bob shim supplies no book contract.

The Mac source is already verified: CI run
`https://github.com/bobs-org/bob-mac-capture/actions/runs/48481619082` passed on landed
commit `1dfe49957f1fb8702d39cd5547b3ef814e0f1283`. The phase's prelanding run
`48477455225` passed Build/Test/Bundle and the other required steps on
`f465622728adda552badfd9798bcd5793740c639`; fetching that commit and comparing it to
`1dfe4995` gave an empty diff. Preserve that evidence unless Swift changes.

## 1. Repair book ownership and mounted detail lifecycle

Work in the existing `241ak`, `241ti`, `241tj`, and `241tk` fragments and the Ref
Card/cabinet lifecycle seams, splitting fragments if necessary to stay under 1000 lines
each. Keep generated `main.js` output generated by `npm run build`.

- Resolve every stored chapter link using the existing Obsidian link/path resolver and
  prove that its resolved project, block id, and detail identity agree. Canonical
  extensionless links must work. Reject duplicate, foreign, unresolved, incomplete, and
  stale-identity sets before absorption; compare the complete stored/detail membership,
  not just a subset. Recognize valid zero books, whose Rust JSON may omit `rows`,
  without fabricating a fraction.
- Keep stored content visible during cold/incomplete detail, invalid matching,
  rename/delete, and body failure. Remove stale-snapshot fallbacks that bypass current
  ownership proof. Validate/build the replacement even when initially closed before
  granting its hide claim. Keep authored siblings and unsupported
  Source/mobile/embed/hover/print views visible. Source bytes never change.
- Own subscriptions by mounted book views, with shared/refcounted per-reference work
  when two views show one book. Subscribe only for actual visible/active book
  candidates. A cold candidate must be able to request its bounded detail outside paint
  even while its stored catalog remains visible. Unmount, note switch, rename, and
  unload release listeners and pending refresh ownership; other remaining views must
  keep working. Reuse the common mount registry and lifecycle instead of adding another
  fold or keyboard controller.
- Keep coalescing, debounce and generation guards. Reject ambiguous project lookup
  instead of returning the first owner. Provide an explicit asynchronous index/detail
  acquisition route for navigation, while cached reads and dry hints remain
  synchronous/no-spawn at their existing seams. Keep validated last-good data after a
  transient failure with an observable unavailable/stale signal; identity-invalid data
  cannot authorize hiding or opening.
- Preserve total/read/skipped/current and unknown-state semantics. Remove the
  flex-weight floor that distorts known positive lengths; make the equal-width
  unavailable mode explicit. Preserve existing ring glyphs, accessible labels, count
  defaults, chapter rung 1, Properties rung 0, and shared `--` behavior.

Add focused regressions exercising provider assembly/claim/disposal, not only calling
pure joins: cross-project id collisions, missing/extra/duplicate rows, cold-to-ready and
error transitions, closed-body failure, two views and last-view unmount, non-book
stacks, project rename during a request, chapter completion refresh, and 1:999 length
proportions. Repeated paint, fold, scrolling, cached read, and dry hint operations must
start zero subprocesses.

## 2. Make source opening prove current identity and honor the guard

Use the existing shared service in `677g-chapter-target.js`. On an explicit Cmd+Enter,
acquire a cold/stale index through the bounded asynchronous route, then resolve a unique
owner and its detail. After every await, revalidate the selected chapter/project and
current reference ownership; reject a changed, ambiguous, malformed, or unavailable
identity instead of using stale locators or falling through to another link. Cover both
direct tasks and supported links or embeds. Dry hints remain cached-only and never
launch, mutate, or scan the vault.

Move audio opening under the same launch-active and cooldown/finally guard as PDF
opening. Reuse safe existing source resolution for saved audio/Listen URLs, including
vault-relative path validation and allowed URL schemes. Preserve the accepted
Audible/default-position behavior and do not invent timestamp seeking. Keep physical
one-based PDF pages, command-chip precedence, non-Mac PDF notices, ordinary reference
gestures, and exact chapter tag/code exclusions unchanged.

Add regressions for cold first use, duplicate owners, project/reference rename during
requests, stale retained detail, unsafe/missing audio sources, two overlapping audio
keypresses, failure release/cooldown, and no vault/task/Today writes. Retain the
already-working chapter mark implementation.

## 3. Complete synthetic Obsidian acceptance and integrated verification

Extend the existing cabinet/Ref Card real-Obsidian harness, preserving its
Properties-only non-book fixture. Add a small synthetic book/project and a controlled
bob response adapter for list/show with uneven lengths, part labels,
read/current/blocked/skipped rows, and a zero/unknown-length variant. Exercise actual
mounted subscriptions, ownership and event refresh, rather than manually planting the
final DOM. The existing refusing shim must remain effective for unexpected commands. Add
offline harness inventory/fixture tests too.

Run the real runner under `xvfb-run` on athena, using
`/snap/obsidian/current/app/obsidian` and an isolated synthetic vault/profile. Follow
`docs/develop/validation.md` and the runner's CLI. Inspect and retain screenshots for
Reading and Live Preview, light/dark, narrow/wide, forced colors, reduced motion, and
plugins-off fallback. Check useful closed headers, all state glyphs/text, accessible
proportional spine, keys, unchanged stored bytes, restoration on failure/unload, and
close/reopen/skipped refresh. Record the structured result and screenshot evidence via
audited artifacts; never include private book PDFs. Fix feature-caused failures before
closure.

Integration review must retain intervening record-link commit `e50bf94f` (shared
generated ledger bundle and cabinet behavior) and its descendants. In bob-cli,
`4aeec603` added protected/surviving chapter catalog projection and authored Markdown
fallback; ensure the consumer accepts these current generated shapes, including unknown
lengths and changed chapter sets. `9f3c0f2c` changes record comma rewriting and needs no
book consumer. Refresh the drift review against current master before final
verification; do not overwrite another feature's generated output.

Run `npm ci` after checkout/lock changes, then `npm run build`, focused tests,
`npm test`, `npm run validate`, and `npm run docs:check` in bob-plugins. The lander used
these focused suites with `node --test --require ./scripts/hermetic-bob-env.cjs`:

- `scripts/test-ledger-tools-ref-library-report.cjs`
- `scripts/test-ledger-tools-cabinets-chapters.cjs`
- `scripts/test-ledger-tools-reading-board-data.cjs`
- `scripts/test-ledger-tools-reading-board-models.cjs`
- `scripts/test-ledger-tools-reading-board-block.cjs`
- `scripts/test-ledger-tools-task-tag-marks.cjs`
- `scripts/test-navigation-hotkeys-ref-pdf-page.cjs`
- `scripts/test-navigation-highlights-hints.cjs`

Include the changed lifecycle/absorption/harness suites. Run `bob plugins sync` from the
opened linked checkout and follow its deploy-ownership recovery docs on refusal; never
force another deploy. Keep existing passing Mac evidence when its source remains
identical. If Swift must change, follow its AGENTS compile and macOS gate requirements,
including `just portable-check` and `Scripts/macos-ci-check` before landing; never close
with unverified macOS Build.

If bob-cli source files change, file-change verification is **`just check`**. Do not run
`just check-full`; a check-full-only failure is infrastructure, not remaining epic work.
Use `/sase_monitor` for long verification commands and wait for staging commands
themselves to exit. This tale's required closeout runs in its coder/completion turn and
must not depend on that turn's own future commit SHA, push, or CI result.

## 4. Close this epic and its parent phase in the completion turn

This tale has no land agent and the original lander will not resume. Once repairs and
verification are complete, perform all of the following yourself before finishing
through `/sase_final`:

1. Re-read `bob-cli-wa.7.1` and its descendants/notes and confirm the approved
   acceptance is now met. The two proposed follow-ups from `bob-cli-wa.7.1.2` were
   already triaged: note #2 (documentation) is assigned to parent docs phase
   `bob-cli-wa.8` and recorded on that phase and epic `bob-cli-wa`; no duplicate
   standalone task was created. Note #3 (screenshots) is required epic acceptance and is
   completed by this tale, not deferred. Include both outcomes and the actual
   verification evidence in the close note.
2. Run `sase bead epic-symbols bob-cli-wa.7.1`. Resolve every listed entry by wiring,
   privatizing, a valid non-test pragma, or deletion under Symvision policy; re-key only
   when an identified still-open later bead needs it. No entries existed at this landing
   audit. Finish any currently open repair descendants through their normal workflow
   before attempting ancestor close.
3. Close normally:
   `sase bead close bob-cli-wa.7.1 --note "<verified repairs, every child-note outcome, integration drift, test/visual/deploy and Mac evidence>"`.
   If rejected for symbols, clean them and retry. If named phases are incomplete, finish
   or reopen them. Never use `--force` merely to succeed or to advance a successful
   nested landing; cancellation/supersession is a deliberate different outcome, not this
   completion path.
4. Run `just symvision` if available; record absence if the recipe is unavailable (the
   bob-cli justfile had none at audit). Open the plans sidecar through `/sase_repo` and
   set **`status: done`** in the frontmatter of **`202612/book_chapter_surfaces.md`**,
   resolved from `plan:202612/book_chapter_surfaces.md`. Use the path printed by that
   workflow; do not invent or copy an agent workspace path.
5. Read `sase bead read bob-cli-wa.7.1 -r "Need the parent link"`, confirming its parent
   is phase **`bob-cli-wa.7`**. Re-read that phase and verify this child completed its
   Chapters cabinet, source opening, mark, and two queue-kicker requirements. Run
   `sase bead epic-symbols bob-cli-wa.7` and resolve/re-key any entries. Close only that
   phase normally with
   `sase bead close bob-cli-wa.7 --note "<verified complete book surfaces and child close, integration, tests, visual acceptance, deployment and Mac CI>"`.
   Do not close `bob-cli-wa`, do not mark its plan done, and do not wait for its
   docs/live-verification phases; its land agent owns the outer landing. If the parent
   phase is incomplete or ambiguous, note the concrete blocker there and report it
   instead of forcing closure.
6. Submit `/sase_final` for all repositories changed, including the plans sidecar. The
   host commits after the turn; the closeout above must not wait for that commit.
