---
tier: epic
title: Reference-side reparent gestures in Obsidian
goal: Complete bob-cli-vg.6 with capability-gated reference reparent gestures, one
  shared home picker, and safe YAML parent-change offers.
phases:
- id: reparent-service
  title: Reference reparent service and residence picker model
  size: medium
  depends_on: []
  description: 'reparent-service: add the desktop ledger-tools refReparent API, capability
    availability, cached residence candidates, guarded report handling, and focused
    service/model tests.'
- id: reparent-surfaces
  title: Shared reference home picker and hotkey/card routing
  size: medium
  depends_on:
  - reparent-service
  description: 'reparent-surfaces: reuse the Lives under presentation for one reference
    home picker and route Ctrl+Shift+-, managed-embed Ctrl+Shift+M, and the Ref Card
    through it; document and test the surfaces.'
- id: yaml-reparent-offer
  title: Guarded YAML parent offer and final reference contract
  size: medium
  depends_on:
  - reparent-surfaces
  description: 'yaml-reparent-offer: capture the original parent span during property
    YAML excursions, offer an explicit reference reparent on return, restore it on
    dismissal without losing other edits, and finish lifecycle tests, docs, and the
    inherited Ref Card glossary correction.'
proposed_by: bbugyi200.apollo.bob-cli-vg.6
proposed_with: codex/gpt-6-astra
parent_bead: bob-cli-vg.6
create_time: 2026-12-07 03:40:38
status: wip
bead_id: bob-cli-vg.6.1
---

- **PROMPT:** [prompts/202612/ref_reparent_obsidian_gestures.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/ref_reparent_obsidian_gestures.md)
- **PARENT:** [202612/ref_reparent_residence_rule.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ref_reparent_residence_rule.md)
- **BEAD:** [bob-cli-vg.6.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-vg/bob-cli-vg.6.1.md)

# Reference-side reparent gestures in Obsidian

## Scope and completion owner

This child epic implements the complete remaining scope of `bob-cli-vg.6`, the
`plugin-gestures` phase of `plan:202612/ref_reparent_residence_rule.md`. Its land agent
verifies the integrated result and closes **bob-cli-vg.6 only among its ancestors**. It
must not close `bob-cli-vg` or another ancestor. Each child phase worker closes only its
own assigned phase; the child epic's ordinary completion is owned by its land agent.

There are no earlier-work notes on bob-cli-vg.6. Investigation found the prerequisite
CLI surfaces at bob-cli `e0af0904` and the JS residence rule at bob-plugins `610d7fe1`.
The opened plugin checkout was at `72a70271`. Recheck these implementations before
editing; do not rebuild the task-move rule. No `--epic-symbol` entries were attached to
bob-cli-vg.6 during planning.

Three serial phases keep the service contract, UI dispatch, and asynchronous YAML
restoration independently implementable. This is broader than one medium coding agent:
it crosses two plugins, a CLI transport with partial-success semantics, three entry
points, and the existing per-leaf Source excursion lifecycle. Every phase has a bounded
behavioral test gate, and the final land agent owns combined acceptance.

## Inherited decisions and boundaries

The parent epic's reviewer decisions are final: `archive_transplant=yes`,
`stamp_freshness=yes`, `batch_form=yes`, `memory_glossary_fixes=yes`, and
`memory_reparent_record=yes`. Do not ask them again. This work calls the existing
single-reference CLI form, accepts its archive and frontmatter-only ownership outcomes,
and leaves freshness, follow-ups, task identity, and transaction semantics to bob. Only
the already-authorized **glossary:ref-card** correction belongs to this child epic. The
Ref Panel correction belongs to the separate Mac phase, and the residence decision
record belongs to the original residence-rule phase.

Governing decisions:

- `decisions:reference-renames-keep-identity` and
  `decisions:reference-ids-follow-file-stems`: a reparent keeps the reference path, id,
  reading-task block ID, annotations, and lineage intact.
- `decisions:task-move-never-advances-the-walk`: real-task Ctrl+Shift+M retains the
  landed JS mover, editor behavior, and walk parking. Only the reference managed embed
  gets the new reference-addressed dispatch.
- `decisions:unblocked-tasks-are-offered`: use its explicit offer pattern for YAML
  parent changes; never infer consent to move a reading task.
- `decisions:q-and-ctrl-bracket-mirror-esc`: all new picker/offer layers share Esc's
  dispatch with q and Ctrl+[; q types in an actual text control.
- `decisions:ready-is-freshness-gated`: accept the CLI's approved freshness stamp,
  without implementing a plugin-side stamp.
- `decisions:open-pdf-writes-are-coordinated`: this feature performs no PDF writes.
- `decisions:bob-cli-releases-ride-a-daily-train`: do not edit bob-cli versions or
  CHANGELOG.md. Plugin version bumps follow the plugin repository's conventions.

Open bob-plugins through `/sase_repo` and read its AGENTS.md. Edit source fragments and
register new fragments/mixins/exports; generate main.js with `npm run build`. Keep each
hand-edited fragment at or below 1000 lines. Use scratch vaults and fixture data for
mutations. The only live-vault operation authorized here is plugin deployment through
`bob plugins sync`. This work adds no capture grammar, Reading Board action, Mac UI, or
CLI option.

## Phase reparent-service

### Implementation

1. Add `api.refReparent(notePath, route, {dryRun})` in ledger-tools, using
   `174-plugin-task-merge-api.js` as the subprocess/API registration precedent. Run argv
   `ref reparent <notePath> <route> -f json`, adding `-d` for previews, through
   `bobSpawnJson` with the existing resolved bob binary and vault environment. Follow
   the parent epic's normal online command behavior; do not copy task merge's `-o` flag
   implicitly. Desktop-only calls return a structured refusal on mobile. Never construct
   shell command strings.
2. Extend the per-bob-path capability machinery in
   `298v-plugin-property-capability-routing.js` with `props_ref_reparent_v1` and a
   synchronous availability accessor exposed to navigation. A successful catalog
   establishes presence/absence; transient failures stay unconfirmed and stale responses
   from another binary are discarded. Reuse lifecycle probes, not card rendering or
   per-keystroke probes.
3. Decode the **landed** schema in bob-cli
   `src/native/highlights_ref/reparent/report.rs`: schema 1, command `ref reparent`,
   `references[]`, `applied`, `committed`, `sync`, warnings, errors, and recovery paths.
   Preserve the full valid report even when `ok=false` or the process exits nonzero. In
   particular `applied` is a boolean here, and `relocated` is a boolean, unlike some
   older conceptual plan descriptions. The current `bobSpawnJson` failure path drops a
   full report and forwards `applied` only when it is an array; add narrowly compatible
   report forwarding or a reparent-specific decoder adapter with tests. Distinguish
   refusal from applied-but-uncommitted or sync-failed results so callers refresh
   visible data and never retry or restore over an applied move.
4. Add a cached, explicit-open candidate loader using `bob capture-targets -f json`.
   Reuse data services where available. Filter to the same root-level area/project/
   inbox classes used by `src/native/parent_notes.rs`; exclude terminal projects,
   notebooks, records, root hubs, and nested/non-residence routes. The CLI dry run
   remains the authority for blocked destinations and other operational refusals. Pin
   the current parent as a disabled `current` row (even if no longer eligible), rank its
   direct project children first using each target's additive `parent`, then give
   remaining matches a stable order. Filtering the cached candidates does not spawn bob.
5. Centralize report-to-consequence/toast helpers. Describe reading-task moves,
   frontmatter-only updates, repairs, unchanged results, stayed follow-ups, and partial
   failures honestly using bob's report. Success wording is “now lives under X.” A
   reverse action, if displayed, is “move back,” never exact undo.

### Verification

Add focused unit tests wired into the normal test scripts for argv and environment,
mobile/old-binary behavior, capability invalidation, malformed/versioned output,
refusals, partial apply/sync failures, and candidate filtering/ranking/current rows.
Exercise the real spawn wrapper with stubbed execFile so a failure report cannot
disappear between decoder and API. Preserve existing task-merge/spawn tests. Document
the additive API in `docs/develop/plugin-apis.md` and build the generated entrypoints
before tests. This phase does not expose unfinished user gestures.

## Phase reparent-surfaces

### Implementation

1. Own one reference home-picker controller in ledger-tools and expose an opener to
   navigation (for example `api.openRefReparent(notePath, options)`). All reference
   entry points share the controller, candidates, preview, and commit handling. Reuse
   the Area/Project Lives-under presentation and hue helpers in
   `298aa-plugin-property-editor-parent-stage.js`; retain its existing ordinary
   `setting.set` behavior. Reference residence never issues `bob props` parent writes.
   Render the disabled current row, hue pips, selected candidate, and consequence line.
2. Debounce dry runs after candidate selection, with generation tokens scoped to the
   note, route, picker instance, and bob path. Ignore responses after change/close;
   allow at most one mutation per gesture. Enter commits only the current validated
   selection. Closing cancels pending UI work. Refresh reference/task/property data
   after any reported apply, including a later commit/sync failure; do not claim a
   transport timeout proves nothing changed.
3. Before a CLI preview/apply, use existing editor-save/conflict handling so unsaved
   open buffers cannot be silently overwritten by a disk-based command. Refuse or
   surface conflicting editor copies. Revalidate the source context after awaited work,
   and do not restore an obsolete whole-note snapshot after a CLI write.
4. In navigation `682-plugin-parent-change.js`, detect exact library ref notes
   (`type: [[ref]]`, under ref/) before opening the generic parent picker or reaching
   its local writer. Ctrl+Shift+- delegates to the shared picker for both task-owned and
   frontmatter-owned references. If capability is absent/unconfirmed, show the parent
   epic's Notice explaining the edit would be reverted and directing the user to
   Ctrl+Shift+M on the reading task; no direct ref-parent write occurs. Non-reference
   parent changes retain their current path.
5. Add managed-embed detection before the real-task refusal in
   `640-plugin-notes-and-task-move.js::openTaskMoveOrPomodoroBulletPicker`. Confirm the
   cursor is on the managed reading-task embed of this ref note, with a resolvable
   reading-task relationship; an arbitrary body embed is not sufficient. Open the same
   reference picker and retain the reference pane/cursor after applying. Real
   reading-task moves, counted moves, Pomodoro moves, and req refusals retain their
   existing dispatcher and JS mover behavior.
6. In `249v-plugin-ref-note-card-editor-routing.js` and the property row adapters, route
   the Ref Card's **Lives under** row to this picker when capability is confirmed. The
   landed props contract retains `route: reading_task` and adds `action: ref_reparent`
   for task-owned parent rows; preserve this action through adapters and distinguish
   parent from Reading. Support frontmatter-owned references by reference kind plus
   parent-row identity even when action is absent. Without capability keep the existing
   jump-to-reading-task path. Reading and File name routes stay as they are.
7. Every new layer delegates q/Ctrl+[ to Esc's current-layer handler and keeps q
   typeable in the search field. Restore the invoking focus on cancellation.

### Verification and documentation

Extend parent-change, task-move, property-capability, Ref Card editor, and parent-stage
tests. Cover all three entry points, a legacy reference, managed versus arbitrary
embeds, unknown/absent capabilities, unchanged selection, stale preview ordering, double
Enter, close during preview, dirty buffers, and partial apply outcomes. Assert ordinary
parent changes and actual-task counted move/parking still behave as before and do not
spawn the new CLI path. Exercise Esc/q/Ctrl+[ with input and non-input focus. Update
`docs/ref-card.md`, `docs/bob-navigation-hotkeys.md`, and API documentation to match the
delivered routes and availability rules.

## Phase yaml-reparent-offer

### Implementation

1. Hook the existing `kind: props` excursion in
   `298m-plugin-property-editor-entrypoints.js` and
   `242e-plugin-album-yaml-excursion.js`. The entrypoint already reads source and a
   props report; the excursion carries a derived snapshot and currently only warns “Bob
   will restore it” on return. For a positively task-owned ref, capture the exact
   original parent field span, its semantic route, and source identity when entering
   Source. Preserve this baseline across repeated entry into the same excursion.
2. On successful Done/return, compare the latest parent with that baseline before
   clearing the excursion. For a changed, resolvable parent, offer: “Move the reading
   task to **X**? ⏎ move · Esc put back”. Use the shared reparent service and report
   handling. Enter is explicit consent; no preview or return event commits
   automatically. Do not also show the generic derived-parent warning for a parent
   change this flow handles. Other derived fields keep existing warnings.
3. Esc, q, and Ctrl+[ restore **only the original parent span**, byte-for-byte,
   including quoting, comments, line endings, and a previously absent field. Preserve
   unrelated YAML/body edits. Use a preimage guard against the captured changed span; a
   later parent edit, malformed/duplicate key, save failure, or conflicting editor must
   not trigger a blind replacement. Keep the excursion recoverable and explain a
   conflict rather than reporting success. Invalid/unsupported destinations get clear
   feedback and a safe put-back path instead of an executable offer.
4. If no write applied, a CLI refusal keeps the offer available with its reason; if any
   write applied, refresh and report the actual result and never roll it back via the
   old YAML span. Missing capability cannot fall back to a local reparent: permit
   guarded put-back and show the same guidance to use the reading-task mover.
5. Preserve existing lifecycle semantics: saving and view restoration are verified,
   navigation parks an excursion until the same note returns, closed leaves and plugin
   unload dispose callbacks, and stale async work cannot reopen another note's card or
   mutate a replacement excursion. Do not implement a vault-wide watcher for arbitrary
   YAML edits outside these managed excursions.

### Verification and authorized memory update

Extend the property-editor entrypoint/excursion tests and
`scripts/test-ledger-tools-album-yaml-excursion.cjs`, plus focused offer tests. Cover
accepted move, each dismissal alias, unchanged parent, unrelated-field edits,
quoted/list/absent parent baselines, CRLF, malformed/duplicate keys, concurrent edits,
save/restore failures, repeated Done, navigate-away/return, closed leaf, unload,
unavailable capability, refusal, and applied-with-sync-failure.

Under the inherited `memory_glossary_fixes=yes`, use `/sase_memory_write` to correct
`glossary:ref-card` in bob-cli. Its current Keys sentence routes “reading state,
residence, and file name to the [[reference-task]] and `bob ref rename`.” State that
residence opens Change parent through `bob ref reparent` when supported, while Reading
still opens the task and File name routes to rename. Read the strand through
`sase memory read`, edit only that authorized strand, and run `sase memory init`. Finish
the Ref Card/hotkey docs with YAML offer and fallback behavior.

## Integration and landing

- Run `npm ci` after opening the linked checkout, per its AGENTS.md. Each phase runs
  `npm run build`, its focused tests, and applicable validation. Run the complete
  `npm test`, `npm run validate`, and `npm run docs:check` for the integrated plugin
  changes. Use `/sase_monitor` for long-running checks and wait for staging commands to
  exit before ending a turn.
- Plugin docs are the source of mounted bob-cli plugin reference pages; do not hand-edit
  the mounted copies. Refresh bob-cli's docs with `just docs-gen` and run
  `just docs-check` when propagating these docs. Run bob-cli's required `just check` for
  the final primary-repo/memory changes. Keep plugin manifests/generated bundles
  consistent with the repository's versioning/build convention.
- Add a scratch-vault real-Obsidian acceptance flow alongside the existing Ref Card
  acceptance runner: Ctrl+Shift+- moves a reference/task/embed/parent together;
  managed-embed Ctrl+Shift+M keeps focus in the ref; Lives under shows a current badge
  and a valid consequence; YAML Enter moves and each dismissal restores the exact old
  parent while an unrelated edit survives. Verify old-binary fallback and that an
  ordinary task Ctrl+Shift+M still uses JS. Record the executable command and result.
- Every phase that changes the plugin repo must deploy with
  `bob plugins sync --repo <opened-repo-path> --no-pull`, selecting the changed plugin
  IDs where appropriate, and follow `docs/develop/deployment.md` for protected deploys.
  Do not force another checkout's deploy. Final integration deploys the finished builds.
  Commits are submitted through `/sase_final`, not raw git commit.
- Record discoveries as `PROPOSED FOLLOW-UP:` notes on the assigned phase; never create
  task beads. A check failure reproduced identically on the clean base is documented
  with evidence and any existing tracking bead, rather than leaving the phase open. Do
  not hide or bypass new failures.
- Before closing any assigned phase, run `sase bead epic-symbols <phase>` and resolve or
  re-key leftovers to a still-open owner. The land agent runs
  `sase bead epic-symbols bob-cli-vg.6`, records integrated validation/deployment
  evidence, completes this child epic before closing its parent phase (to satisfy the
  descendant-close guard), and closes the phase with
  `sase bead close bob-cli-vg.6 --note "<verified result>"`. Leave the original parent
  epic bob-cli-vg to its own land agent.
