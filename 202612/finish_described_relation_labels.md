---
tier: tale
title: Stop a scratch-folder race from failing the relation-label Mac tests
goal: "The relation-label question tests in Bob Mac Capture no longer fail because their
  scratch folder could not be deleted, and epic bob-cli-15m.1 and its task bob-cli-15m
  are closed.

  "
size: small
proposed_by: bbugyi200.athena.bob-cli-15m.1.land
proposed_with: claude/opus
bead: bob-cli-15m.1
create_time: 2026-12-25 13:17:10
status: wip
---

- **PARENT:**
  [202612/described_relation_labels.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/described_relation_labels.md)
- **BEAD:**
  [bob-cli-15m.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-15m/bob-cli-15m.1.md)

# Plan: Finish landing described relation labels

## Why there is work left

Epic `bob-cli-15m.1` (`plan:202612/described_relation_labels.md`) is built, live, and
verified. Its land agent found one leftover that the epic itself caused.

`CaptureRelationDescribeHostedTests`, added to bob-mac-capture by the epic in
`f2189e95`, deletes its scratch folder in `tearDownWithError` with a plain `try`. On Mac
master run 51813417816 (`a9de7354`), `testASentenceOverTheLimitCannotBeSaved` passed
every assertion and then failed there:

```text
CaptureRelationDescribeHostedTests.swift:0: error: … failed: caught error:
"Error Domain=NSCocoaErrorDomain Code=513 "“relation-describe-…” couldn’t be removed …"
```

The likely cause is a race: `HostedCaptureEditor.close()` does not wait for `fake-bob`
processes that are still running, and one of them can write its record file into the
folder while the folder is being deleted. The test passed in the other seven runs that
were checked. The suite's usual cleanup is `try?`, in about 160 places, including the
sibling `CapturePreviewLeadHostedTests`.

## Governing decisions

- `decisions:relation-labels-carry-descriptions`: the rule this epic recorded. Nothing
  here changes it.
- `decisions:mac-capture-is-a-thin-client`: unaffected. This edits one test file.

## Step 1: the fix (bob-mac-capture)

1. Open `bob-mac-capture` with `/sase_repo` and read its `AGENTS.md`.
2. In `Tests/BobMacCaptureTests/CaptureRelationDescribeHostedTests.swift`, change the
   `tearDownWithError` line to `try? FileManager.default.removeItem(at: directory)`.
   Change nothing else. `AgentWalkMarkTests` and `GmailMarkPanelTests` use the same
   plain `try`, but they are not this epic's and have no known failure, so leave them.
3. Check it as `AGENTS.md` says for a `Tests/BobMacCapture*` change:
   `just portable-check`, a best-effort typecheck of a scratch copy on the Mac, then
   `Scripts/macos-ci-check` through `/sase_monitor`. If the Mac is offline, say so.

Read every red step of that check. `CaptureRelationDescribeHostedTests` must pass in
full. Three known flakes may turn a run red without being this change's fault:
`bob-cli-171`, `bob-cli-172`, and `bob-cli-16x`. If one of them is the only failure, add
a note with the run ID to its bead and run `Scripts/macos-ci-check -f` again. Any other
failure needs an explanation before you go on.

## Step 2: close out the epic

Do this in the same turn as the final code, once `Scripts/macos-ci-check` is green. Do
not hold it for this work's own commit, push, or `--landed` result; master CI covers the
landed commit.

1. Run `sase bead epic-symbols bob-cli-15m.1`. It listed nothing when this plan was
   written. Resolve any entry that has appeared since, or re-key it to an open bead that
   still needs it.
2. Record the sponsoring task's return:

   ```bash
   sase bead return bob-cli-15m -o done \
     -s "New relation labels need a one-sentence description, shown wherever a label is picked or read." \
     -v "Run bob relations: each label shows its sentence. Then type a new label in the capture panel or an Obsidian task: it asks what the label means before linking." \
     -e plan:202612/described_relation_labels.md \
     -e research:202612/described_relation_labels/described_relation_labels__final.md
   ```

3. Close the epic. The land agent's note on the bead holds the full verification and the
   follow-up triage, so the close note can be short:

   ```bash
   sase bead close bob-cli-15m.1 --note "<the Step 1 fix and its green macos-ci-check run ID; everything else was verified in the land agent's note on this bead>"
   ```

   Never use `--force`. If the close is refused, fix what it names.

4. Run `just symvision` in bob-cli if that recipe exists. It did not when this plan was
   written.
5. Set `status: done` in the frontmatter of the epic's plan file, the PLAN path that
   `sase bead read bob-cli-15m.1` prints. It says `wip` now.
6. Read `bob-cli-15m`. If closing the epic did not close it too, run
   `sase bead close bob-cli-15m --note "<what you verified>"`. It has no parent, so stop
   there.

## What to tell Bryan

- All 11 sentences are live, and `bob relations` reports 0 undescribed labels.
- `obsoleted by` now shows its cancel badge on athena, so the gap the epic plan warned
  about is gone. Older `superseded by` links that really mean "made unnecessary" were
  left alone.
- The refusal is on master but in no release yet. bob-cli's `package` CI job has failed
  since `080a0cad1`, which belongs to epic `bob-cli-16k.1` and is noted there. Check
  whether that is still true before repeating it.
