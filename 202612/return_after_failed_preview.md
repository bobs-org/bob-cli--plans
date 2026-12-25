---
tier: tale
title: Never file an unseen answer when the Mac preview fails
goal: "In Bob Mac Capture, Return never finishes a task that Bob has not previewed, so
  an agent's answer is always on screen before it is filed. Then epic bob-cli-15o.1 and
  its task bob-cli-15o are closed.

  "
size: medium
proposed_by: bbugyi200.athena.bob-cli-15o.1.land
proposed_with: claude/opus
bead: bob-cli-15o.1
create_time: 2026-12-25 08:37:22
status: wip
---

- **PARENT:**
  [202612/question_root_field.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/question_root_field.md)
- **BEAD:**
  [bob-cli-15o.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-15o/bob-cli-15o.1.md)

# Plan: Never file an unseen answer when the Mac preview fails

This is the last open work of epic `bob-cli-15o.1`
(`plan:202612/question_root_field.md`). It changes one repository, `bob-mac-capture`,
and then closes the epic.

## The problem

Since this epic, `!note:id` alone files an answered question and finishes it. The phase
`mac-capture` promised that the app never files an answer the draft did not write until
its preview has been on screen.

That holds only when the preview works. `submit()` in
`Sources/BobMacCapture/CapturePanelModel.swift` reads the preview with
`currentPullInPreview(for:processClient:)`. When the dry run failed (a process error, a
timeout, or a refusal), that is nil. The read-first guard is then skipped, and Return
runs the real capture. If that one works, it files an answer nobody has seen.
`docs/question-answers.md` even says so: "The preview failed: Captures, as for any
draft".

I found this by reading the code at `2e5fd291`. Nobody has seen it happen.

## The rule

**A draft that finishes a task with `!note:id` is captured only after Bob has previewed
that exact draft.**

| When Return is pressed and this draft has no preview           | What happens                                                                  |
| -------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| The draft has no `!note:id` item                               | Captures, as today                                                            |
| It has one                                                     | The app asks Bob for the preview once more, and captures nothing yet          |
| The second preview works, and the answer is not from the draft | The record appears with "Read the answer, then press Return"                  |
| The second preview works, and nothing needs reading            | Captures. An ordinary task or a typed answer still takes one Return           |
| The second preview shows something missing                     | The bullets are added, as today                                               |
| The second preview fails too                                   | Captures nothing, keeps the draft, and shows why. The next Return tries again |

The rule covers every `!note:id`, not only questions. Without a preview the app cannot
tell which tasks are questions, and only Bob may decide that
(`decisions:mac-capture-is-a-thin-client`).

**What this costs:** while Bob cannot preview a draft at all, the panel cannot finish an
ordinary task either. The real capture runs the same command with the same time limit,
so it would nearly always fail too.

## Changes in `bob-mac-capture`

Open the repository with `/sase_repo`, and follow its `AGENTS.md`.

1. **Know which drafts are covered.** Add a property to `CaptureParseResponse` in
   `CaptureCore`: true when `mode` is `task_complete`, or when any of `items` has that
   mode. Read only Bob's parse, never the draft's text. Test it in `CaptureCoreTests`
   with one item, with a batch, and with a draft that finishes nothing.
2. **Ask again in `submit()`.** Do this right after `preview` is read and before the
   `questionClose` and read-first checks. When `preview` is nil and `latestParse` is for
   this draft and covered:
   - Remember the draft, call the existing `preview()`, and continue through
     `submitAfterLivePreview`. It calls `submit` again with `returnWaited: true`, so the
     existing guard stops an unread answer. Keep `openAfterCapture` and `copyTaskText`.
   - If `submit` comes back with `returnWaited` for the same remembered draft and there
     is still no preview, forget the draft and stop. Keep Bob's own message when Bob
     refused. Otherwise say "Bob couldn't show this draft, so nothing was captured".
   - Forget the remembered draft once a preview for it arrives.
3. **Held Return.** `heldReturnStops` must also be true while a covered draft has no
   preview, so key repeats cannot keep asking.
4. **Docs.** In `docs/question-answers.md`, replace the row "The preview failed", add
   the failed preview to "An answer you did not type", and extend the `question_filed`
   row of the protocol table. Run `just docs-check`.

Nothing new runs on a keystroke, so the budgets in
`decisions:capture-keystrokes-have-latency-budgets` are not affected. The extra dry run
happens only on Return after a failed preview. This keeps
`decisions:question-answers-file-under-their-root` and
`decisions:questions-file-before-done` as they are, and no memory note changes.

## Tests

Add these to `CaptureQuestionPanelTests`. `FakeBob` already reads its dry-run reply from
a file, so let a test replace that file between calls to make the first preview fail.

- The first preview fails and the second shows an agent's answer: the first Return
  writes nothing and shows the record, and the next Return files it once.
- Every preview fails: two Returns write nothing, the draft stays, the reason is on
  screen, and each Return asks Bob again.
- Bob refuses the preview with a code: nothing is written, and Bob's message stays.
- The first preview fails for a typed answer, and for an ordinary task: one Return
  captures once.
- A batch where only one item is `!note:id` follows the rule.
- A held Return with failing previews never writes.
- A plain new task whose preview failed still captures with one Return.

About ten other test files submit drafts with `!note:id`, among them
`CaptureTaskCompletePanelTests`, `CaptureTookSubmissionTests` and
`CapturePullInChoiceModelTests`. Look for tests that submit without a preview, and
update them on purpose.

## Checks before landing

1. Rebase on `origin/master`; other work may touch the same panel.
2. Run `just portable-check`. If the Mac is reachable, type-check a scratch copy there,
   as `AGENTS.md` says. If it is not, say so in the report.
3. Run `Scripts/macos-ci-check` through `/sase_monitor`. It must be green on the final
   files before anything lands. Linux cannot run the panel tests, so this is their only
   run.

## Left out on purpose

- **A minimum time on screen.** The epic's plan says that a Return pressed while the
  preview is on screen files at once.
- **An answer replaced between the preview and Return.** That needs a new capture option
  in `bob`, and the gap is very short.
- **Installing the app.** Bryan does that. Say in the final report that the fix needs a
  new Bob Mac Capture build.

## Close the epic

Do this in the same turn that commits the code, once `Scripts/macos-ci-check` is green.
It does not wait for the commit, its push, or its CI run. Never use `--force`.

The land agent has already verified the rest of the epic and triaged every follow-up;
its notes on `bob-cli-15o.1` list the results. Do not repeat that work. If those notes
or the bead changed since, read them first.

1. Run `sase bead epic-symbols bob-cli-15o.1`. It listed nothing at landing. Resolve or
   re-key anything it lists now.
2. Record the return on the sponsoring task. Its close needs one:

   ```sh
   sase bead return bob-cli-15o -o done \
     -s "Answers file under their task's root; topic and area are gone from the question album" \
     -v 'Close sase_bob#^critique-sase-recipes: nothing asks for a topic, its record says root: "[[sase_bob]]", and the dev Area Card counts one more question' \
     -e plan:202612/question_root_field.md \
     -e research:202612/question_album_root_field/question_album_root_field__final.md
   ```

3. Close the epic, adding what the Mac tests and CI run showed:

   ```sh
   sase bead close bob-cli-15o.1 --note "<Mac fix and its CI run>. The land agent verified the rest: see its landing and triage notes on this bead (scratch flow, live checks, all three hosts, docs, follow-ups bob-cli-16n to 16r, +1 on bob-cli-14e)."
   ```

4. Run `just symvision` if the recipe exists. bob-cli had none at landing.
5. Set `status: done` in the frontmatter of the epic's plan file,
   `202612/question_root_field.md` in the plans sidecar. Its path is the one that
   `sase bead read bob-cli-15o.1` shows under EPIC PLAN.
6. Read `bob-cli-15o`. Closing the epic should have closed it, because it has
   `close_on_delegated_child`. If it is still open, run
   `sase bead close bob-cli-15o --note "<what you verified>"`. It has no parent, so stop
   there.

Afterwards, run `Scripts/macos-ci-check --landed` through `/sase_monitor`, as the Mac
repository asks after every push. Its follow-up only reports the result, or fixes what
broke; the epic stays closed.
