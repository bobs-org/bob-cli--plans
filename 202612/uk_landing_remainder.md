---
tier: tale
size: medium
title:
  "Finish landing bob-cli-uk: scrub invalid descriptions, name description edits, repair
  two description-broken tests, close the epic"
goal:
  "Fix the four bob-cli-uk-caused defects the land agent found: invalid-description
  sentinels leak into capture-complete JSON and zsh, the choice.set summary hides
  description edits, a uk.7 Track Card unit test has failed since its own commit, and
  the real-Obsidian head-schema-at-field check is broken by the new warnings. Then close
  the epic."
proposed_by: bbugyi200.apollo.bob-cli-uk.land
proposed_with: claude/opus
bead: bob-cli-uk
status: done
---

- **PARENT:**
  [202612/album_choice_descriptions.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/album_choice_descriptions.md)
- **BEAD:**
  [bob-cli-uk](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-uk/README.md)
- **AGENTS:**
  - [bbugyi200.apollo.bob-cli-uk.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-uk.land.md)
- **COMMITS:**
  - [e6eafe5](https://github.com/bobs-org/bob-cli/commit/e6eafe59b6f28d28587a6e43d3a2ccc7b46a9da7)
    — fix(albums): scrub invalid description sentinels from completion and name
    choice.set edits

# Finish landing bob-cli-uk

## Context

`bob-cli-uk` (plan `202612/album_choice_descriptions.md`) gave every album choice a
one-sentence description. All ten phases are closed. The land agent verified the
contract, the update ops, stored pages and editions, the Track Card, the `=` picker, the
Schema Card, the Mac choice well (exact-SHA CI), and the live backfill (82 choices, zero
`album_choice_description_*` warnings). It also measured the capture budget that uk.3
could not run: `capture-complete` at `sase_blog_zettel` `section::` went from a median
of 18.9 ms to 18.5 ms, and the payload grew 1,523 bytes (budget 2 KB). It triaged every
non-epic follow-up and recorded the outcomes on `bob-cli-uk`.

Four defects caused by this epic remain. Fix them, then close the epic. Governing
decisions: `decisions:album-choices-carry-descriptions` (invalid descriptions are
warnings and never reach readers as text), `decisions:mac-capture-is-a-thin-client` (the
Mac paints what bob emits, so bob must emit clean values),
`decisions:capture-keystrokes-have-latency-budgets` (no new per-keystroke reads), and
`decisions:bob-cli-releases-ride-a-daily-train` (no `Cargo.toml` or `CHANGELOG.md`
edits; these are additive fixes, so no `!`).

**Concurrency.** `bob-cli-ur` (field descriptions) is in flight. `bob-cli-ur.3` is
reworking `albumSchemaOpenChoiceDescription` and the Schema Card in bob-plugins, so the
Track Card `＋ Add description` ghost that only queues a request is ur.3's to fix. Do
not touch it here. Pull and rebase both repos before editing. If ur.3 has already
changed a file this plan touches, adapt to its version; never revert its work.

## 1. bob-cli: invalid-description sentinels must not leak (uk.1 + uk.3)

The parser stores a non-string or multiline `description` as a NUL sentinel
(`INVALID_DESCRIPTION_SENTINEL`, e.g. `"\0:number"`). `effective_description()` in
`src/native/records/schema.rs` filters it for JSON, fingerprints, and track pages, but
the completion paths clone the raw value. Reproduced on master: an album whose `status`
field has `description: 7` and choice `to_try` has `description: 42`.
`bob capture-complete -f json` at `- status:: ` then returns
`"field_description": "\u0000:number"` and `"description": "\u0000:number"`.

Route every completion read through `effective_description(...)`:

- `src/native/capture_complete/records.rs`:
  - the field-key candidate's `description: field.description.clone()` (~line 561);
  - `RecordCompletionMeta.field_description` (~line 749);
  - `choice_suggestions`, on both the plain path (~line 821) and the outline path (~line
    854).
- `src/native/completion/providers.rs` `record_sets`: the field detail suffix
  (~line 242) and the choice `label — description` column (~line 258).

Grep `src/native` for any other `choice.description` or `field.description` reader that
renders text. Albums report JSON, track pages, and editions already filter.

Tests:

- One capture-complete test, in `src/native/capture_complete/tests/records.rs` or the
  CLI suite: an invalid field description plus invalid choice descriptions (a number and
  a multiline literal) omit `description` and `field_description` entirely, while a
  valid sibling keeps its own.
- One zsh-provider test next to
  `record_value_completion_shows_choice_description_in_zsh_column`: an invalid
  description falls back to the bare label, with no `—` and no NUL.

## 2. bob-cli: name what a `choice.set` changed (uk.10 follow-up #5)

`apply_choice_set` in `src/native/albums/update/ops.rs` (~line 1957) always summarizes
as `set choice "<value>" on "<field>" to "<combined label>"`. A description-only edit
therefore reports the unchanged label (for example
`set choice "to_use" on "status" to "🔖 To use"`). This summary feeds `per_op[].summary`
and the `consequence` line.

Build the summary from the keys actually present in `set`:

- `label` or `emoji` → `label to "<combined>"`;
- `parent` → `parent to "<key>"`, or `no parent` for `null`;
- `description` → `description set`, or `description cleared` for `null`.

For example: `set choice "to_use" on "status": description set` and
`set choice "macros" on "section": label to "📜 Macros", parent to "what"`. No test or
plugin parses this text; only the `choice.add` consequence is asserted in bob-plugins.

Add unit tests in `ops.rs` for a description-only set, a description clear, and a mixed
label and parent set. Leave inverse semantics unchanged: the inverse deliberately
restores the label, the emoji, and every touched component.

## 3. bob-plugins: stale ghost-gate expectation (uk.7, failing since 942881f5)

`npm run test:unit` fails one test on master: `scripts/test-ledger-tools-track-card.cjs`
"choice descriptions prefer local schema, then page summary, then a current report", at
line 247: `assert.equal(H.trackCardCanAddDescription(ghostModel), false)` returns
`true`.

It has failed since uk.7's own commit 942881f5 (bisected; ur.2 also noted it). uk.9's
`241yi` fragment defines a bundle-global `albumSchemaOpenChoiceDescription`, and
`trackCardCanAddDescription` (`249ze-track-card-model.js`) correctly reports that the
Schema Card exposes the opener. The expectation is stale; the gate is right.

- Update the assertion to the shipped contract: with the capability and the bundle
  opener present, the ghost renders. Keep the capability-off and already-described
  `false` cases.
- If ur.3 has already rewritten this test or the gate, keep its version and just confirm
  the suite is green.
- Run `npm run build:check`, `npm run test:unit` (0 failures), and `npm run docs:check`
  (with `BOB_CLI_DIR` set to the bob-cli checkout).

## 4. bob-plugins: real-Obsidian `head-schema-at-field` (bob-cli-uk note #2)

The uj land agent's athena run of `scripts/obsidian-track-ui-e2e.cjs --theme light`
failed `head-schema-at-field` (and its fatal duplicate). The probe in
`scripts/obsidian-track-ui-e2e-ownership.cjs` (~lines 590–598) tests
`/Status/.test(modal.textContent.slice(0, 600))`. The new
`album_choice_description_missing` warnings (and now `bob-cli-ur`'s
`album_field_description_missing`) fill the Schema Card's first 600 characters for the
partially described `eat` fixture.

1. Read the `tailnet.md` reference memory with `/sase_memory_read`, then run the
   ownership suite on athena (Obsidian and `xvfb-run` live there; apollo has neither).
   Use a bob built from current bob-cli master with this plan's commits, and a
   bob-plugins checkout at this plan's commit. Follow `docs/track-card.md` §
   Real-Obsidian acceptance:

   ```sh
   BOB_BIN=<that bob> xvfb-run -a node --experimental-websocket \
     scripts/obsidian-track-ui-e2e.cjs --suite ownership \
     -e /snap/obsidian/current/app/obsidian -r /tmp/uk-ownership.json -o /tmp/uk-ownership-shots
   ```

2. If `head-schema-at-field` fails, make the probe assert what the check means: the
   Schema Card opened at the track's field. Locate the Status field's row or stage
   inside `.bob-album-schema-modal` by its DOM, not by a text prefix. Never weaken it to
   "modal opened". Rerun until the ownership suite passes. If the failure is a real
   Schema Card defect rather than probe brittleness, fix it, unless the defect is in
   ur.3's in-flight Schema Card work; then record it as a `DISCOVERED ISSUE:` note on
   `bob-cli-ur`.
3. Then run the default (all-suite) command once. Record the result of
   `floor-tracks-current-and-empty-chips` as a `sase bead note` on task `bob-cli-uv`.
   That failure is not uk's, so do not fix it here. Any other failure that predates this
   plan goes through `/sase_new_task`.
4. After the bob-plugins commits, run `bob plugins sync`, following the repo `AGENTS.md`
   rule if it refuses an overwrite.

## 5. Verify

- bob-cli: `just check`. fmt and clippy must pass. The only accepted failures are the
  pandoc 3.1.3 `commonmark_x+alerts` tests tracked by `bob-cli-ul` (22 on master
  53da7f25). Do not run `just check-full`.
- Rerun the section-1 repro against the built bob: no `\u0000` anywhere in the output.
- `bob albums sync -d` on the live vault (`~/bob`) reports zero changes; this plan
  changes no stored bytes.
- bob-plugins: the commands in sections 3 and 4.

## 6. Close out bob-cli-uk (final step)

1. `sase bead epic-symbols bob-cli-uk`. The land agent saw no entries; resolve or re-key
   any that appear.
2. `sase bead close bob-cli-uk --note "<verification>"`. The note summarizes the land
   agent's verification: all ten phases were confirmed against source and commits, with
   integration with the later up/ur commits checked; the budget numbers above; the
   follow-up triage already recorded on the epic (bob-cli-ul/um/un +1, new
   bob-cli-ut/uu/uv, declines, and the ghost owned by bob-cli-ur.3); plus sections 1–5
   with their commits and test results. Never use `--force`.
3. Run `just symvision` and confirm the whitelist is clean.
4. Set `status: done` in the frontmatter of the epic's plan file: the PLAN path that
   `sase bead read bob-cli-uk -r "<why>"` prints (`202612/album_choice_descriptions.md`
   in the plans repo).
5. `bob-cli-uk` has no `parent_bead`, so nothing further cascades.
