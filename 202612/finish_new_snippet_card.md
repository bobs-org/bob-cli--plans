---
tier: tale
title: Finish and land the New snippet card
goal: "Control-F moves the caret in the New snippet card, nothing can edit the draft
  behind it, the card warns when a save will stop Obsidian from updating, and epic
  bob-cli-13o is closed.

  "
size: small
proposed_by: bbugyi200.athena.bob-cli-13o.land
proposed_with: claude/opus
bead: bob-cli-13o
create_time: 2026-12-23 15:36:12
status: wip
---

- **PARENT:**
  [202612/capture_new_snippet_card.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_new_snippet_card.md)
- **BEAD:**
  [bob-cli-13o](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-13o/README.md)

# Plan: Finish and land the New snippet card

Epic `bob-cli-13o` is built and works. Its landing review found three small gaps and one
blurry docs image. This tale fixes them and closes the epic.

All code changes are in the linked repo `bob-mac-capture`. Open it with `/sase_repo` and
read its `AGENTS.md` first. No snipstop, bob-plugins, or bob-cli code changes.

Governing decisions:

- `decisions:obsidian-snippets-use-warm-snipstop-snapshots`: Obsidian loads only a
  catalog that passes `snipstop check --strict`. This plan keeps that rule and makes the
  card tell the truth about it.
- `decisions:mac-capture-is-a-thin-client`: the card only words what snipstop reports.
- `decisions:capture-keystrokes-have-latency-budgets`: no lane gains work. The changes
  are one set member, one guard, and one string.

## 1. Control-F in the card

`14f946e8` gave Control-F back to the caret over a draft. The card was written while
Control-F still opened Go To, so it still swallows the key. Control-B works there and
Control-F does nothing.

- In `Sources/BobMacCapture/CaptureSnippetCardKeyMapper.swift`, add `f` (key code 3) to
  `KeyCode` and to `controlEditing`. Fix the comment above that set: Control-F has
  another meaning only over an empty draft and in the Go To card.
- In `Tests/BobMacCaptureTests/CaptureSnippetCardKeyTests.swift`, move Control-F from
  `testEveryOtherCaptureShortcutIsConsumed` to `testNativeEditingWorksInBothFields`. Add
  Control-Shift-F, which opens Go To over a draft, to the consumed list.

## 2. Nothing edits the draft behind the card

The footer's one-key fix for a bare album (`bareAlbumRewrite`) stays clickable while the
card or the snippet picker is up. It changes the draft underneath, so the selection that
is restored on close is wrong. Go To already has a guard against this.

- In `CapturePanelModel.applyDiagnosticRewrite`, also require `!snippetModalVisible`,
  beside `gotoSession == nil`.
- Test it with the card open and with the picker open: the call returns `false` and the
  draft does not change. After closing, it works again.
- Add the test that phase 5 said was missing: opening the card over a SASE recipe closes
  the recipe menu, a late reply does not bring it back, and Escape gives the recipe
  back. Model it on `testGoToClosesTheMenuAndEscapeGivesTheRecipeBack` in
  `SaseCompletionHostedTests.swift`.

## 3. Say what a missing snippet does to Obsidian

A snippet whose `#[name]` has no target saves, as the epic planned. But the strict check
then fails, so Obsidian keeps its old snippets, on every machine that gets the commit,
until the target exists. The card does not say so. Checked in a throwaway catalog: a
Global snippet stops both Obsidian catalogs, and a SASE one stops only the recipe
catalog.

Return still saves. Only the words change, in the `note` part of
`Sources/CaptureCore/CaptureSnippetCardState.swift`:

| Scope  | Sentence                                                                         |
| ------ | -------------------------------------------------------------------------------- |
| Global | `There is no snippet called nope. Obsidian stops updating until there is`        |
| SASE   | `There is no snippet called nope. Obsidian recipes stop updating until there is` |

- Cover both scopes in `testNotesAboutSnippetsThatSave`.
- Add this state to `testRenderEveryStateOfTheCard` as `missing`, using the
  `check-missing-target` fixture. The status line is one line, so check in the CI image
  that the sentence is not cut off. If it is, shorten the words and keep the meaning.
- Update the row in the table of `docs/new-snippets.md`: Return still saves, but
  Obsidian keeps its old snippets until that snippet exists.

## 4. The sharp docs image

`docs/images/new-snippet-card*.png` are 560×238, because they came from a CI run before
renders were drawn at 2x. `just docs-media` imports from the newest green master run.

- Look at `gh run list -b master -w ci.yml -s success -L 1`. If that run is `bf20e51b`
  or newer, run `just docs-media` and check that the card images are now 1120 pixels
  wide.
- If it is older, leave the images alone. File the re-import as an `xsmall` task with
  `/sase_new_task`, and name it in the close note.

Do this before the macOS check, so that the check covers the final files.

## 5. Check

1. On Linux: `just portable-check`, `just check-scripts`, and `just docs-check`.
2. Type-check the macOS targets on the Mac from a scratch copy, as that repo's
   `AGENTS.md` says. If the Mac is offline, say so in the report.
3. Run `Scripts/macos-ci-check` on the final working files through `/sase_monitor`. It
   must pass before anything is committed.
4. Open the new card image from that run's artifact and look at it in light, dark, and
   increased contrast.

If master moved, rebase and let the gate judge it, as `docs/develop/ci.md` describes.

## 6. Close the epic

Do this in the same turn as the final code, once step 5 has passed. Do not wait for this
work's own commit, push, or master CI run. The check in step 5 already covers these
files.

1. Run `sase bead epic-symbols bob-cli-13o`. It listed nothing at review time. If an
   entry appears, remove the need for it, or re-key it only to a later bead that is
   still open and needs it.
2. Close the epic normally, never with `--force`:
   `sase bead close bob-cli-13o --note "<verification>"`. The note must say:
   - what this tale changed, and the macOS run that passed;
   - that the follow-up triage is in the epic's landing review note (`bob-cli-15b`
     filed, `bob-cli-qk` corroborated, `bob-cli-14p` noted as fixed);
   - what happened to the docs image;
   - what is still owed: the timings from Bryan's running app, which had no snippet card
     yet, with the command from note 1 of `bob-cli-13o.6`; and the first real push to
     GitHub, which is Bryan's own first save by design.
3. Neither repository has a `just symvision` recipe, so there is no whitelist to run. If
   one exists by then, run it and confirm that it is clean.
4. Set `status: done` in the frontmatter of the epic's plan file, at the PLAN path that
   `sase bead read bob-cli-13o` shows (`plan:202612/capture_new_snippet_card.md`).

The epic has no parent bead, so nothing else needs closing. Its sponsoring task
`bob-cli-13n` is closed already.

After the push, that repo's rules still ask for `Scripts/macos-ci-check --landed`. Run
it if the turn goes on after the commit. The close does not depend on it.

## Out of scope

Relaxing Obsidian's strict check, combining snippets added on two machines
(`bob-cli-15b`), and any new key or button in the card.
