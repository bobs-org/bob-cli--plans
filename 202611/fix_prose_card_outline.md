---
tier: tale
title: Fix the empty Prose Card Outline
goal:
  The Prose Card Outline always fills with Bob Prose's sections, or says plainly why it
  cannot.
size: medium
decisions:
  failure_reason:
    ask:
      Should the Prose Card say why Bob Prose could not read a note once its retries run
      out?
    choices:
      show: Bob Prose keeps a final failed snapshot; the card shows bob's error message
      generic:
        API statuses stay as is; the card says "No outline yet" and the error goes to
        the console
    default: show
    why: A silent failure is exactly what hid this bug; one honest line costs little
    answer: show
proposed_by: bbugyi200.athena.1hv.4
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-11-29 11:08:28
status: wip
---

# Fix the empty Prose Card Outline

Task `^fix-prose-card-outline` in `~/bob/bob.md` (screen recording
`vid/20261129_072853.mp4`): on `sase_blog_contents.md` (a prose note with 14 sections),
the Prose Card shows no measure row, and `_` opens the Outline cabinet as an **empty
drawer**. It stays empty.

## Root cause (reproduced in real Obsidian)

Reproduced on athena in a scratch vault holding a copy of the real note, with
bob-ledger-tools, bob-navigation-hotkeys, and bob-articles (Bob Prose) from bob-plugins
master `65c9b9a5`. The vault used the live vault's plugin load order and a debug `bob`
built from bob-cli master.

1. **Bob Prose drops a failed outline plan and never retries. This is the bug in the
   recording.** `articleEnsureOutline` → `articleRefreshOutlineFromBuffer` →
   `articleRunPlan("format", …)` → `articleSpawnBob` runs with the 1.5 s
   `ARTICLE_BOB_TIMEOUT_MS`. On any `!result.ok` result it returns silently. Nothing
   plans that path again until the user switches notes or edits.
   - **Repro:** making only the first `prose format` call take 2 s reproduced the
     recording pixel for pixel. The card settled with no snapshot, so the measure row
     was `display: none`. `_` then opened an empty Outline drawer that stayed empty.
   - **Why it fits the Mac:** at startup, Obsidian spawns many bob reports at once
     (about 60 bob calls per launch in the scratch run), so one slow `prose format` call
     there is plausible. When idle, the Mac's own bob returns the 14-section outline in
     0.13–0.6 s.
2. **Bob Prose plans a buffer that has not loaded yet.** Opening a prose note in a new
   tab (`getLeaf("tab").openFile`) makes `articleEnsureOutline` read
   `view.editor.getValue()` before the file is in the editor. bob receives empty stdin
   and answers `skipped / not-article`. The card then shows "not a prose note; run
   `bob prose adopt`" and an empty Outline until the next edit.
3. **The card misses Bob Prose reloads.** `proseNoteCardBindProviderEvents` listens for
   `app.plugins` `plugin-loaded` and `plugin-unloaded`, but Obsidian never emits those
   events: neither string exists in the app bundle. Suppose Bob Prose loads (or is
   disabled and re-enabled) after the card painted. The card keeps a dead or missing
   subscription and stays identity-only until something else repaints it.
4. **The card hides its own state.**
   - `proseNoteCardSignature` leaves out `snapshotPending`, so the change from pending
     to settled never repaints. The measure row stays at `waiting`: invisible, but still
     taking up height.
   - An expanded Outline with no rows and no findings paints an empty drawer instead of
     saying why.

Ruled out:

- **The `_` router.** `propertyCardCabinetToggle` → prose fold →
  `proseNoteCardSetExpanded` works. Whenever a snapshot exists, `_` shows all 14 rows.
- **The CLI.** `bob prose format` returns the correct outline on both athena and the
  Mac.
- **Same-tab link navigation.** It plans the right text.

## Governing decisions and rules

- `decisions:cabinets-absorb-catalogs-at-render-time` (related): "nothing hides without
  a working cabinet". The Outline cabinet must never show an empty body; it says why it
  is empty.
- `decisions:prose-notes-are-owned-prose`: wire vocabulary keeps the legacy names, so
  the new event is named with the `bob-articles` plugin id.
- The passive-card rule (`docs/cabinets.md`, `docs/prose-card.md`, and the glossary
  entries Prose Card and Cabinet): painting and toggling never spawn bob or write the
  vault.
  - So the card must **not** ask Bob Prose to plan a note. All re-planning stays inside
    Bob Prose's own triggers.

## Changes

All changes are in the **bob-plugins** linked repo; open it with `/sase_repo` and read
its `AGENTS.md`. Rules from that file:

- Edit the `src/` fragments, then run `npm run build`; never hand-edit a generated
  `main.js`.
- `styles.css` is hand-edited.
- Each hand-edited fragment must stay at or below 1000 lines.

### A. Bob Prose (`plugins/bob-articles/src`)

1. **Outline plans get their own timeout and retries.**
   - **Timeout.**
     - Add `ARTICLE_BOB_OUTLINE_TIMEOUT_MS = 5000` (`020-article-core.js`).
     - Pass an optional `timeout` through `articleRunPlan(action, path, text, options)`
       into `articleSpawnBob` (`030-plugin.js`).
     - Format-on-save, format-on-leave, and adopt keep the 1.5 s
       `ARTICLE_BOB_TIMEOUT_MS`, because they gate a user gesture.
   - **Retries in `articleRefreshOutlineFromBuffer` (`035-plugin-look.js`).**
     - Retry the transient failures `timeout`, `spawn-error`, `stdin-error`, and
       `bad-json`: at most 3 attempts in total, waiting about 1 s and then about 3 s
       between them.
     - Each attempt re-reads its text (see A2).
     - Stop retrying when:
       - the plugin has unloaded;
       - a newer request for the path has begun (`articleProseRequestIsCurrent`); or
       - no open markdown view still shows the path as a prose note.
     - Non-transient codes never retry: `bob-not-found`, `schema-mismatch`, `bad-shape`,
       and `output-too-large`.
     - Clear retry timers on unload and in `articleForgetPlan`.
   - **Audit `articleFireStaleHint`.** It bumps the request generation, so its early
     returns (`!settled.accept`, or the buffer changed) can supersede an in-flight
     outline plan and then store nothing. Make sure a superseded outline plan never
     leaves the path without a snapshot: either re-arm the hint or fall back to the
     outline refresh.

> [!decision] failure_reason = show After the last attempt fails, remember a frozen
> snapshot
> `{ status: "failed", outline: null, findings: [], refusal: { code, message }, numbering: null }`.
> Use the same generation and notify path as other snapshots. Never write it over a
> newer `ready` or `refused` plan.

> [!decision] failure_reason = generic Remember nothing. Call `console.warn` once per
> path with bob's code and message.

2. **Never plan a buffer that has not loaded.**
   - Add a helper (for example `articleOutlineText(view, file)`):
     - use the editor text when the view shows that file and the text is non-empty;
     - otherwise use `await this.app.vault.cachedRead(file)`.
   - Use the helper in `articleEnsureOutline` / `articleRefreshOutlineFromBuffer` and in
     every retry.
   - Suppose bob answers `skipped` with reason code `not-article`, but the metadata
     cache says the file is prose. Do not remember that refusal yet. Plan once more from
     `vault.cachedRead(file)` and remember that result instead.
3. **Announce the API.**
   - At the very end of `onload`, after `articleHandleActiveChange(true)`, call
     `this.app.workspace.trigger("bob-articles:prose-api-changed")`.
   - In `onunload`, trigger the same event right after `articleDisposeProseApi()` has
     deleted `api.prose`.
   - `api.prose` stays at version 1, and `snapshot()` still never starts bob.
4. Export the new constants and helpers through `050-exports.js` for tests.

### B. Prose Card (`plugins/bob-ledger-tools/src`)

1. **`249n-plugin-prose-note-card-host.js`.**
   - Replace the dead `plugin-loaded` / `plugin-unloaded` binding in
     `proseNoteCardBindProviderEvents` with
     `this.registerEvent(this.app.workspace.on("bob-articles:prose-api-changed", …))`.
     The handler calls `proseNoteCardEnsureApiSubscription()` and then
     `scheduleProseNoteCardRefresh()`.
   - Keep the lazy API re-check that already runs in `proseNoteCardSnapshot`.
2. **Signature and paint options.**
   - Add `snapshotPending` to `proseNoteCardSignature`.
   - In `proseNoteCardBuildMounted`, pass `proseApiAvailable` into the
     `proseNoteCardPaintSnapshot` options.
3. **`249p-plugin-prose-note-card-outline.js`, `proseNoteCardPaintSnapshot`.**
   - When the Outline is expanded and its body would have no rows and no findings, paint
     one muted status line (`p.bob-prose-note-card-outline-empty`, `role="status"`, text
     nodes only) instead of nothing:

     | State                      | Line                                                                                                   |
     | -------------------------- | ------------------------------------------------------------------------------------------------------ |
     | API unavailable            | "Outline needs Bob Prose."                                                                             |
     | Snapshot pending           | "Reading the outline…"                                                                                 |
     | Settled, no snapshot       | "No outline yet — Bob Prose hasn't read this note."                                                    |
     | `refused`                  | "No outline — Bob declined this note." (Bob's message stays in the measure row)                        |
     | `failed` (decision `show`) | "Bob Prose couldn't read this note." (the measure row shows `refusal.message`, painted like `refused`) |
     | `ready` with zero sections | "No sections yet."                                                                                     |

   - Findings still follow the rows.
   - Under decision `generic`, drop the `failed` row.

4. **`styles.css`.** Add a muted, small, forced-colors-safe style for the status line.
5. **The card stays passive.** Paint and toggle never spawn bob, never write the vault,
   and never ask Bob Prose to plan.

### C. Tests

- **`scripts/test-bob-articles.cjs`.**
  - **Retries:**
    - a timeout followed by a success stores one `ready` snapshot;
    - three transient failures stop retrying (and, under `show`, store one `failed`
      snapshot);
    - a superseded request stops retrying;
    - unload clears pending timers.
  - Outline plans pass 5000 ms, while format still uses 1500 ms.
  - An empty buffer sends the `cachedRead` text.
  - A `not-article` refusal for a note the metadata cache calls prose re-plans from
    `cachedRead`.
  - The event fires at the end of load, and again on unload after the API is gone.
- **`scripts/test-ledger-tools-prose-note-card-stub.cjs`** (or a sibling test registered
  in `package.json` `test:unit`):
  - each status line in the table;
  - the signature changes when `snapshotPending` flips;
  - the workspace event re-subscribes and repaints;
  - no `plugin-loaded` binding remains;
  - `failed` renders as described (under `show`).
- **`scripts/obsidian-note-cards-e2e.cjs`** (real Obsidian). Add each new check id to
  the required list in `selfTest`:
  - `prose-outline-underscore-key`: in Live Preview Vim normal mode, `_` expands the
    Outline with rows on a fixture with 12 or more sections. Today's checks only click
    the fold.
  - `prose-outline-recovers-slow-plan`: a `bob` wrapper placed first on `PATH` makes the
    first `prose format` call sleep past `ARTICLE_BOB_OUTLINE_TIMEOUT_MS` (once, using a
    marker file). With no user input, the measure row must reach `ready` and `_` must
    show rows within about 15 s.
  - `prose-new-tab-plans-file-text`: opening a prose fixture with `getLeaf("tab")` never
    shows a `not-article` refusal, and the bob invocation log has no empty-stdin
    `prose format` call for that note.
  - `prose-articles-reload-resubscribes`: disabling and then re-enabling bob-articles
    while a prose note is open returns the measure row to `ready` without any repaint
    gesture.
  - `prose-outline-empty-states`:
    - with bob-articles disabled, the expanded Outline shows "Outline needs Bob Prose.";
    - `prose-no-headings.md`, expanded, shows "No sections yet.".
- **`scripts/obsidian-cabinets-e2e.cjs`** runs without Bob Prose. Where it asserts that
  the Outline is expanded, also assert that the body is non-empty (it should show the
  needs-Bob-Prose line).

### D. Docs (bob-plugins)

- `docs/prose-card.md`:
  - the empty-state lines;
  - recovery when Bob Prose loads or reloads;
  - the `failed` message (under `show`).
- `docs/bob-articles.md`:
  - the outline plan timeout and retries;
  - the saved-text fallback;
  - the `bob-articles:prose-api-changed` event;
  - the `failed` status (under `show`).
- `docs/develop/plugin-apis.md`, Bob Prose section: the event, plus the additive
  `failed` status under `show`. The API stays version 1.
- Run `npm run docs:gen` if the inventory changes, then `npm run docs:check`.

### E. Ship

- Bump the bob-articles and bob-ledger-tools manifest versions following repo
  convention, then run `npm run build`.
- Run `bob plugins sync`. If it refuses, follow the bob-plugins `AGENTS.md` procedure;
  never pass `-F` on your own.
- Obsidian on the Mac loads the new builds after a restart; say so in the final report.
- No bob-cli source changes.

## Verification

- In bob-plugins: `npm test`, `npm run validate`, and `npm run docs:check`.
- **Real Obsidian:**
  - Build a debug bob from a clean bob-cli checkout (`cargo build`).
  - Run
    `BOB_CLI_DIR=<that checkout> BOB_BIN=<its cargo target dir>/debug/bob xvfb-run -a node scripts/obsidian-note-cards-e2e.cjs`.
    It must report GO, including the new checks.
  - `npm run test:e2e:cabinets` must report GO with the same `BOB_*` variables.
- **The repro that matched the recording:**
  - Set up a scratch vault with a prose note of 12 or more sections, with plugins
    loading in the order ledger-tools → navigation-hotkeys → bob-articles.
  - Delay the first `prose format` call past the timeout.
  - Before the fix, the card keeps no measure row and `_` opens an empty drawer. After
    it, the outline fills in without user input.

## Out of scope

- Planning prose notes in non-active panes. Bob Prose keeps planning only the active
  note.
- A count summary on the Outline cabinet header (for example "14 sections").
- bob-cli `prose format`, which is correct on both hosts.
