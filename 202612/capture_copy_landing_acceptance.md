---
tier: tale
title: Complete copy-task-text acceptance and land bob-cli-vy
goal:
  Verify copy intent across choices, resolve preview benchmark overages, and close
  bob-cli-vy.
size: medium
proposed_by: bbugyi200.apollo.bob-cli-vy.land
proposed_with: codex/gpt-6-astra
bead: bob-cli-vy
status: done
---

- **PARENT:**
  [202612/capture_copy_task_text.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_copy_task_text.md)
- **BEAD:**
  [bob-cli-vy](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-vy/README.md)
- **AGENTS:**
  - [bbugyi200.apollo.bob-cli-vy.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-vy.land.md)
- **COMMITS:**
  - [feaf453](https://github.com/bobs-org/bob-mac-capture/commit/feaf45307abed4053bc257bf8cb8251bbcca585d)
    — test(capture): cover copy intent choice paths

# Complete copy-task-text acceptance and land bob-cli-vy

Finish the remaining acceptance work for epic **bob-cli-vy**, then close the epic in
this tale's implementation turn. This tale has no land agent. Do not wait for a future
lander or for this work's commit, push, SHA, or post-push CI to close the epic.

The approved feature is in `plan:202612/capture_copy_task_text.md`. Read it with
`sase artifact read`, and read `bob-cli-vy` and both closed phases (`bob-cli-vy.1`,
`bob-cli-vy.2`) using `sase bead read`. The epic has **no parent bead**, as verified by
this landing audit. Its existing linked plan is `202612/capture_copy_task_text.md` in
the plans repository; resolve its current PLAN path through the bead instead of assuming
a checkout location.

## Verified implementation and integration

The CLI feature is commit `36daa4eb`, with the Mac docs link in `982ae298`.
`src/native/capture/copy_text.rs` renders only newly created tasks, before commit;
`src/native/copy_template.rs` owns the grammar. The default preview adds only the
constant capability field and does not load the copy template. The existing 12 CLI tests
in `tests/cli/capture/copy_text.rs` cover the basic contract.

Open linked repositories using `/sase_repo` and follow their `AGENTS.md`:

- `bob-mac-capture`: feature `06f4d017`, repairs `6dcdd972`, `bbe281f6`, and `0052e88a`.
  The copy sequence is in `Sources/CaptureCore/CaptureCopyTextSequence.swift`; intent
  and choice contexts are in `Sources/BobMacCapture/CapturePanelModel.swift`.
- `chezmoi`: `b588d617` already adds
  `capture.copy_template: "the ^{block_id} task in the {path} file"` to
  `home/dot_config/bob/config.yml`. No further config change is needed.

The lander reviewed intervening mainline changes through bob-cli `8101ac93` and Mac
`4a407736`. Audible/ref work, record-note `#hide`, clipboard diagnostics, and the Keep
indicator do not introduce another synchronous new-task kind or conflict with copy
ownership. Mac `d40eb224` already integrates copy follow-ups into the task-ID prompt
switches. `4fbce7eb` adds a pull-in choice test for an unsupported copy capability, but
does not test a successful retained copy intent.

Mac CI run `48170080395` passed Build, Test, Bundle, launch, and install on snapshot
`e1a02f16a1bec37458a9335e501208d55f988f6d`. Its only tree difference from Mac `4a407736`
is the unrelated KeepStatusStore fix. The current-head run `48176314134` was still in
Test at the audit; this is historical evidence, not a gate for the new test changes.

Both phase notes were reviewed. Neither has a `PROPOSED FOLLOW-UP:` entry; triage is
recorded on bob-cli-vy. No distinct unrelated defect was established. The remaining
items below belong to this epic.

## Constraints and governing decisions

- `decisions:mac-capture-is-a-thin-client`: Bob owns task eligibility, locations, and
  template rendering. Swift only retains intent and copies returned strings.
- `decisions:capture-keystrokes-have-latency-budgets`: name lane costs, retain the
  constant no-config-read default preview path, and resolve the benchmark overages
  below. Do not waive a real greater-than-20% regression using a p50-only claim.
- `decisions:capture-type-expansion-types-the-lead`: Command-Shift-Return remains
  consumed while an untouched type lead or its existing grace guard is armed.
- `decisions:bob-cli-releases-ride-a-daily-train`: no version or CHANGELOG edits.
- The epic's final choices are **multi_copy=history** and **missing_block_id=refuse**.
  Preserve reverse draft-order plain-string writes at the named one-second interval,
  cancellation on external clipboard changes or a newer sequence, and pre-write
  missing-ID refusal. Do not mint IDs or join texts.
- Do not run `just check-full`. `just check` is the CLI file-change gate. An unrelated
  test-infrastructure defect is not remaining feature work.

## 1. Cover the required model transitions

Extend the existing Mac model suites, reusing their fake-bob fixtures and bounded async
helpers. Do not add real clipboard access or real one-second sleeps.

1. In `Tests/BobMacCaptureTests/CaptureInboxRouteChoiceModelTests.swift` and
   `CaptureMoveChoiceModelTests.swift`, arrange a compatible preview that advertises
   `copy_text.supported`, start submit with copy, and confirm the intervening choice
   using ordinary Return. Assert that the final mutation argv contains `--copy-text`
   before `--`, the returned text reaches the injected pasteboard writer, and no
   Obsidian open occurs. Exercise the existing inbox/move selection semantics rather
   than bypassing them with a direct success.
2. Cover at least one choice refusal/retry transition with copy intent preserved, and
   Escape or draft-edit cancellation followed by ordinary submit with no residual copy
   intent. Use the relevant existing choice suite and keep fixtures limited to the
   transition under test.
3. In `CapturePanelModelTests.swift`, prove that Bob's copy refusals and a failed
   process leave the draft and clipboard untouched, and ordinary submit-and-open still
   opens without requesting or writing copy text. These are assertions about observable
   dispatch/results, not tests of the Boolean's implementation.

The existing router, process-client, and sequence tests already cover direct copy,
capability refusal, reverse ordering, interval, and cancellation. Reuse those; avoid
duplicating them. Repair only epic-caused defects exposed by the new tests. Preserve
copy intent through the held analysis, deferred rewrite, move, pull-in, inbox-route, and
mail-close paths already wired in the model.

## 2. Settle the preview benchmark evidence

The `bob-cli-vy.1` section of `docs/develop/capture-performance.md` reports:

| Dry-run lane | Before p95 | After p95 | Change |
| ------------ | ---------: | --------: | -----: |
| plain        |    23.5 ms |   30.1 ms |   +28% |
| typed        |    54.4 ms |   88.4 ms |   +62% |
| routed       |   589.6 ms |  723.5 ms |   +23% |

Its five-sample p50 conclusion and eleven-run follow-up of only the start lane do not
resolve those overages. These measurements alone do **not** prove a code regression;
resolve the uncertainty rather than label noise as a defect.

Read the runbook and use `scripts/dev/bench_capture` for a controlled, repeated
release-build A/B. Isolate the copy change with `36daa4eb^` versus `36daa4eb`, and
verify the current integrated code still has the same cheap preview path. Use the same
host, draft inputs, vault snapshot, cache preparation, and sufficient warm samples (at
least 30 measured runs per affected lane) in interleaved or repeated balanced runs to
distinguish load/order noise. Keep scratch checkouts within the current workspace; do
not modify live vault data. Use `/sase_monitor` for long builds or benchmark commands.
Consult tailnet memory before remote execution.

Record host, SHAs, method, sample count, p50/p95, byte deltas, and an explicit
conclusion for **all three** lanes in the existing runbook section. Apollo or Athena
results are comparative floors, not Mac budget acceptance. If a repeatable regression is
caused by this feature, fix it and rerun the affected comparison; do not broaden into
pre-existing capture latency work or invent a decision waiver. If the evidence is
genuinely blocked, leave the epic open and record the precise blocker. Read `docs.md`
memory and run `just docs-check` for the evidence update.

## 3. Verify the integrated result

Run `just check` in bob-cli after the file changes. For Mac test/source changes, follow
its AGENTS requirements: format changed lines, run `just portable-check` on a host with
Swift, compile a scratch copy on the Mac with `Scripts/bundle.sh` and
`just typecheck-tests` when reachable, and run `Scripts/macos-ci-check` before landing.
This precommit snapshot gate must compile and execute the newly added macOS tests
successfully. Do not install into Bryan's checkout. An offline Mac does not waive the CI
gate. Use `/sase_monitor` for long gates and resume this same tale's work from the
result. If a push happens, honor the exact-SHA CI watch, but do not order epic closeout
after this tale's own future commit/push.

Review commits added after the audit SHAs and integrate any new overlap. Re-read the
epic, descendants, all notes, and linked plan readiness before closing. Triage any
genuinely new unrelated discovery through `/sase_new_task`; record its outcome on the
epic. The original phases have no proposed follow-ups to process.

## 4. Finish the epic's closeout in this tale

Once the remaining acceptance work and required gates pass:

1. Run `sase bead epic-symbols bob-cli-vy`. The audit found no entries; recheck. For
   every new entry, wire it up, privatize it, add an appropriate non-test pragma, or
   delete it per policy. Re-key an entry only when a still-open later bead actually
   needs it. Do not leave any stale epic or phase key.
2. If host bookkeeping created a child bead for this tale, complete that bead normally
   once its implementation and checks are complete, before closing the parent. Verify
   every descendant is closed; never force a successful landing.
3. Run `sase bead close bob-cli-vy --note "<verification>"`. The note must summarize
   both phase reviews, final history/refuse choices, inspected commits and later
   integrations, new choice/refusal tests, benchmark conclusion and evidence,
   `just check` and macOS gates, symbol cleanup, and the recorded zero-proposal
   follow-up triage plus any new outcomes. Resolve any rejected close normally; never
   use `--force` merely to make it succeed. Only deliberately canceled or superseded
   work may use `--force --reason ... --resolution canceled|superseded`.
4. Run `just symvision` if the recipe is available. Neither audited repo currently has
   that recipe; record unavailability instead of introducing it or claiming a pass. Use
   the epic-symbol check regardless.
5. Open the plans repository with `/sase_repo`, use the PLAN path shown by
   `sase bead read`, and set `status: done` in the frontmatter of
   `202612/capture_copy_task_text.md`. Include that sidecar edit in `/sase_final`.
6. Re-read bob-cli-vy for its parent link. The audit found none, so no ancestor close is
   expected. If a new parent link exists, follow the original landing instructions:
   close only a fully satisfied parent phase, or re-audit a parent plan's descendants,
   notes, plan, drift, and symbols before normally closing it and marking its plan done.
   Stop with a blocker note at any ambiguous parent.

Finish through `/sase_final`, declaring every modified repository. Closing the epic with
the final source and test edits still uncommitted is the expected flow; the host commits
the declared work afterward.
