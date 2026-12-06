---
tier: tale
size: medium
title:
  "Finish described album fields: Mac decode and acceptance, real-Obsidian proof, then
  close bob-cli-ur"
goal:
  Close the remaining gaps in epic bob-cli-ur's Mac phase, run the real-Obsidian
  acceptance that apollo could not run, and close the epic.
proposed_by: bbugyi200.apollo.bob-cli-ur.land
proposed_with: claude/opus
bead: bob-cli-ur
create_time: 2026-12-06 09:16:19
status: done
---

- **PARENT:**
  [202612/described_album_fields.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/described_album_fields.md)
- **BEAD:**
  [bob-cli-ur](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-ur/README.md)

# Finish described album fields: Mac gaps, real-Obsidian proof, close `bob-cli-ur`

## Context

Epic `bob-cli-ur` (plan `plan:202612/described_album_fields.md`) makes every album field
carry a one-sentence description and shows it on every surface. Its land agent verified
the following:

- **bob-cli is done.** `4a9bdfd9`, `4734540a`, `b978bd0d` (the `!` flip), and `ed67c2c4`
  (the backfill: 44/44 vault fields described). `just check` on `ed67c2c4` fails only
  the known pandoc set already tracked as `bob-cli-ul` (17 lib + 5 CLI). Every albums,
  records, and capture test passes. The lander also fixed the stale docs in
  `docs/records.md` and `docs/capture.md`.
- **bob-plugins is done and deployed.** `189250b9` (display) and `e71130c0` (Schema
  Card). The vault runs `bob-ledger-tools` 1.187.7, which contains both. The display
  test (10/10), the schema-descriptions test (15/15), and the track-card test (51/51)
  pass. The schema-writer e2e self-test passes against a bob built from master, so
  `bob-cli-un` is closed.
- **Bob Mac Capture is only partly done.** `74868d4f` and `ed8fccc1` (macOS CI green on
  `ed8fccc1`) shipped the two-line field list, the active non-choice rule line, the
  height policy in both places, the `.recordField` fallback `detailText`, and the
  empty-insert capsule fix. Compared with the epic plan's `mac` phase, these are
  missing:
  1. **Tolerant decode.** `Sources/CaptureCore/CaptureModels.swift` (the completion
     candidate's `init(from:)`, near line 12335) decodes `description` with
     `try container.decodeIfPresent(String.self, forKey: .description)`. A wrong-typed
     `description` therefore fails the whole candidate decode, and with it the whole
     completion response, for every context, not just records. The plan required "a
     wrong-typed value becomes `nil` and never fails the candidate's decode".
  2. **Fixtures.** `Scripts/generate-record-fixtures.sh` has no number field. There are
     no value fixtures for a url field, a number field, a non-suggest text field, or a
     suggest text field whose query matches nothing.
  3. **Tests.** There is no decode-tolerance test and no hosted keyboard test across
     two-line field rows (↑↓, ⇥, ↩). There are no 620 pt render fixtures for the
     described field list or the rule line. No test asserts the VoiceOver strings
     ("label, description" on field rows; "Field rule. <rule>" on the rule line).
- **Real-Obsidian acceptance never ran.** apollo cannot launch Obsidian (`bob-cli-ur.2`
  note #2, `bob-cli-ur.5` note #1). athena can: `bob-cli-uj.land` ran
  `scripts/obsidian-track-ui-e2e.cjs` there (see `bob-cli-uv`).

The lander has already triaged every child `PROPOSED FOLLOW-UP:` (epic note "LAND
TRIAGE"). Do not re-triage them.

## Governing decisions

- `decisions:album-fields-carry-descriptions`: field descriptions are render-time and
  menu metadata and never change behaviour. The Mac only paints what bob sends.
- `decisions:mac-capture-is-a-thin-client`: the Mac decodes and paints bob's
  `description` and `field_description`, and never reads album schemas.
- `decisions:capture-keystrokes-have-latency-budgets`: nothing here touches a keystroke
  lane. Decoding stays O(1) per candidate.
- `decisions:bob-cli-releases-ride-a-daily-train`: this tale changes no bob-cli code, no
  `Cargo.toml` version, and no `CHANGELOG.md`.

## Work

### 1. Bob Mac Capture (open it with `/sase_repo`; read its `AGENTS.md` first)

1. **Tolerant `description` decode.** In the completion candidate's `init(from:)`,
   decode `description` as
   `(try? container.decodeIfPresent(String.self, forKey: .description)) ?? nil`, the
   pattern the same initializer already uses for `token`, `summary`, `detail`, and
   `owner`. Leave other keys alone. Add a `CaptureCoreTests` test. A `record_field`
   response whose one candidate has `"description": 42`, and another whose candidate has
   `"description": {"x": 1}`, must each decode the full response, give that candidate a
   `nil` description, and decode its other fields unchanged.
2. **Fixtures** (`Scripts/generate-record-fixtures.sh`). Add a described `number` field
   to the scratch `restaurant` album, for example
   `rating: {values: number, min: 1, max: 5, description: ...}`. Update the script's
   header comment and keep exactly one deliberately undescribed field (today
   `visibility`'s field). Generate new value fixtures with `-F`:
   `record-complete-value-url.json`, `record-complete-value-number.json`,
   `record-complete-value-text-plain.json` (a non-suggest text field; add one if the
   album has none), and `record-complete-value-suggest-nomatch.json` (`location::` with
   a query matching nothing, so zero candidates while `record.field_description` is
   still present). Regenerate with a bob built from bob-cli master (`BOB_BIN=...`, never
   PATH bob). Regenerating existing fixtures is fine, but keep the older-bob fixtures
   (`*-old-bob.json`) byte-identical: those must still render compact rows and no rule
   line. Update existing test expectations only where a new field changes counts, such
   as the 8-candidate assertion in `testRecordCardHeightPolicyUsesFieldCandidateCount`.
3. **Tests** (`Tests/BobMacCaptureTests`). Follow existing patterns in
   `CaptureRecordPanelTests.swift` and `CaptureRecordCardDesignTests.swift`.
   - **Hosted keyboard test on the described field list**
     (`record-complete-field.json`). ↓ and ↑ move the selection across two-line rows,
     and `RecordCardHeightPolicy.listViewportHeight` stays constant while arrowing. ⇥
     and ↩ accept the selected field exactly as they do on compact rows (same
     replacement and continuation). Async waits must be timed, never an untimed
     continuation.
   - **Rule line for each new value fixture.** url, number, and plain text each show
     `recordFieldRuleDescription`, and the empty-insert row paints no capsule. The
     no-match suggest fixture keeps its rule with zero candidates.
   - **VoiceOver strings.** Assert the field row's accessibility label reads
     `"<label>, <description>"` and the rule line's reads `"Field rule. <rule>"`. If the
     strings live only inside SwiftUI view bodies, extract a small `static func` or
     computed property (in `RecordCardView.swift`) that the view and the test both use,
     without changing the rendered strings.
   - **Render fixtures.** Add `RenderFixtureWriter.write` calls at `width: 620` (light
     and dark) for the described field list and for the field-rule card, beside the
     existing 760 pt ones. Use an increased-contrast variant only if
     `RenderFixtureWriter` already supports one. Do not build new contrast
     infrastructure; say in the epic close note which variants were produced.
4. **Docs.** If `docs/protocol.md` or `docs/capture-previews.md` names fixture files or
   field kinds that changed, update them within their word budgets and run
   `just docs-check`.
5. **Verify and land.** Run `just portable-check` (on athena if apollo lacks `swift`).
   Make the best-effort scratch typecheck on the mac (rsync without `.build`/`.git`,
   `bundle.sh`, `just typecheck-tests`, then delete the copy; never use Bryan's checkout
   or `just install`). Run `Scripts/macos-ci-check` before landing. After the push,
   watch the exact-SHA macOS run to green with `/sase_monitor`. The known flake
   `MeetingNotesSessionTests.testLateListCannotReplaceNewerChooserGeneration` is tracked
   as `bob-cli-qk`; a failure limited to that test may be re-run and is not this tale's
   defect. Never close the epic while the macOS Build is unverified.

### 2. Real-Obsidian acceptance on athena (read-only; open bob-plugins with `/sase_repo`)

Read the `tailnet.md` reference memory with `/sase_memory_read`, and read bob-plugins
`docs/develop/deployment.md` (the real-Obsidian / Xvfb section). On athena, run the
track UI e2e against current bob-plugins master and a bob built from bob-cli master:
`node --experimental-websocket scripts/obsidian-track-ui-e2e.cjs --theme light` and
again with `--theme dark`.

- Required checks: `track-crumb-carries-field-rule` passes, the run reports zero vault
  mutation, and `album-schema-cabinet-light.png` and `album-schema-cabinet-dark.png` are
  produced. Read both screenshots and confirm the described `eat` status field shows its
  muted second line. Attach both with `/sase_artifact` to bead `bob-cli-ur`.
- Failures in checks this epic did not add, such as the floor suite's
  `floor-tracks-current-and-empty-chips` (`bob-cli-uv`) or the chapter scroll
  (`bob-cli-uw`), are pre-existing. Do not fix them; corroborate the matching task with
  `/sase_new_task` only if your run adds new evidence.
- If a required check fails because of this epic's code, fix it in bob-plugins (edit
  `src/` fragments, never `main.js`; keep fragments at or under 1000 lines; bump the
  manifest patch version). Run `npm run build`, `npm test`, `npm run docs:check` (with
  `BOB_CLI_DIR` set), and `bob plugins sync` (never `-F`; follow
  `docs/develop/deployment.md` on a refusal).
- If athena cannot launch Obsidian either, do not block the close. File the acceptance
  run as a task with `/sase_new_task`, citing `bob-cli-ur.2` note #2, and say so in the
  close note.

### 3. Close the epic (final step; do not defer it)

1. Run `sase bead epic-symbols bob-cli-ur`. For every listed `--epic-symbol` entry,
   either resolve the symbol (wire it up, privatize it, add a non-test pragma, or delete
   it per the Symvision epic-whitelist policy) or, only when a still-open later bead
   needs the exemption, re-key its Justfile line to that bead. It reported no entries
   when this tale was written.
2. Close with
   `sase bead close bob-cli-ur --note "<verification: the Mac commit SHA and green macOS run ID, which tests and fixtures were added, the athena acceptance result and screenshot artifact refs (or the filed task), and the lander's earlier bob-cli/plugins verification summarized above>"`.
   Never use `--force` to make the close succeed. If the close is refused for leftover
   epic-symbol entries, finish that cleanup and close again.
3. Run `just symvision` in bob-cli if that recipe exists. It did not exist when this
   tale was written; if it still does not, say so in your final report.
4. Set `status: done` in the frontmatter of the epic's plan file, the PLAN path shown by
   `sase bead read bob-cli-ur -r "Need the plan path to mark it done"`
   (`plan:202612/described_album_fields.md`).
5. `bob-cli-ur` has no `parent_bead`, so no ancestor needs closing.

## Acceptance

- A wrong-typed candidate `description` decodes to `nil` without failing the response.
  There is a test for it.
- The new number, url, plain-text, and no-match fixtures are generated by a bob built
  from master. Rule-line, keyboard, VoiceOver, and 620 pt render tests exist, and the
  exact-SHA macOS CI run is green apart from the known `bob-cli-qk` flake.
- athena's real-Obsidian run passes `track-crumb-carries-field-rule` with zero vault
  mutation, and the light and dark Schema cabinet screenshots are attached. Otherwise, a
  task is filed explaining why the run could not happen.
- `bob-cli-ur` is closed with a verification note, and its plan file says
  `status: done`.
