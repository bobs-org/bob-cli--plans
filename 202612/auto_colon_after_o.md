---
tier: tale
title: Insert the colon when you type %o in Bob Mac Capture
goal:
  Typing the o in a bare %o directive inserts one colon and opens TAGS at the caret
  while preserving literal input and existing shortcuts.
size: medium
proposed_by: bbugyi200.athena.1nj
proposed_with: codex/gpt-6.3-astra
create_time: 2026-12-17 07:47:07
status: wip
---

# Insert the colon when you type `%o` in Bob Mac Capture

The task in `~/bob/bob.md` at `^auto-colon-after-o` asks for the colon as soon as the
lowercase `o` is typed. In the capture panel, typing `Review %o` should leave
`Review %o:▌` with TAGS open, no selection, and no space. Type `h` next with the default
catalog to get `Review %o:hide▌`. No extra key, tag choice, or submission should happen
on the `o` itself.

## What already works

On grammar 50, `bob capture-complete --cursor 9 --format json -- 'Review %o'` already
returns `task_tag`, replacement bytes `[7,9)`, and initial selection `none`. The
equivalent `capture-rewrite` returns `changed: false`. The Tag row of the `%` menu
already inserts `%o:`, and typing `;` after bare `%o` already rewrites that key to a
colon. The Mac currently sends neither a marker rewrite nor an alias request for a typed
`o`. A single implementer can extend the existing rewrite path in both repositories and
test it with one real fixture.

Keep eligibility in Bob per `decisions:mac-capture-is-a-thin-client`. Keep the edge and
ownership rules in `decisions:capture-sigils-say-where-what-how`,
`decisions:capture-task-directives-are-line-owned`, and
`decisions:capture-percent-o-tags-tasks`. Inserting punctuation leaves the tag name
empty. Only a subsequent name query may trigger the catalog proof, peel and overtype in
`decisions:task-tags-expand-unique-matches`.

## Bob owns the edit

1. In `src/native/capture_language/rewrite.rs`, add a cursor-only
   `RewriteRule::InsertTaskTagColon` (`insert_task_tag_colon`) in `rewrite_draft_with`
   after the template guard, alongside marker expansions. Check the bytes immediately
   before the cursor for `directive::BARE_TASK_TAG_TOKEN` before doing any extra work.
   Use `completion::completion_field_at` to require a `CompletionContext::TaskTag` whose
   entire replacement is exactly that bare token ending at the cursor. A caret inside
   `%o:hide` also gives an empty query, so checking the query alone would insert a
   duplicate. Reuse the check from `expand_semicolon_colon_alias` that the resulting
   `directive::TASK_TAG_PREFIX` owns the field ending at the new caret. Preserve
   protected text, including open code spans, wikilinks, exact-name literals and opaque
   record field values. Reuse the guards in `collapse_global_destination`,
   `wikilink_claims` and `record::in_record_field_value` as appropriate. The menu still
   explains refusals with disabled rows on child lines. Do not gate punctuation on any
   enabled row or change which lines can write tags.
2. Return one zero-width `TextEdit` inserting `:` at the original UTF-8 cursor, a cursor
   one byte later, resulting text and summary. For the example, the edit is `[9,9)` and
   the new cursor is 10. Leave all other bytes intact. Use schema 1 without an alias
   stamp or tip. Keep the `task_tag_colon` semicolon alias and manual colon tip for
   literal bare drafts. Preserve grammar 50, the unmodified bare-token completion,
   `capture-parse`'s `task_tag` need and optional `%o:off` fix, and strict capture's
   incomplete-tag refusal. No change to piped `bob capture` input, shell completion, tag
   resolution, vault writes, or release files
   (`decisions:bob-cli-releases-ride-a-daily-train`).
3. Update `src/native/capture_rewrite.rs` help and `docs/capture.md` (Tags, shortcut
   table, rewrite rules, JSON and caret behavior). Show `Review \oh` where the existing
   backslash alias gives `%`. Keep literal CLI examples fully spelled. Run
   `just docs-gen` and check the generated CLI reference.

## Mac applies the edit

Open `bob-mac-capture` through `/sase_repo`, read its `AGENTS.md`, and work only in the
linked checkout. Update its `docs/task-tags.md` with the gesture, compatibility and undo
behavior.

1. In `Sources/BobMacCapture/CapturePanelModel.swift`, use the existing physical
   character intent consumed by `editorTextDidChange`. A matched single lowercase `o`
   immediately after `%` is a cheap request filter. Let Bob decide the context. Do not
   require a previous menu response or trigger on ordinary letters, paste, IME, repeats,
   selection replacement, cursor movement, restoration, undo or programmatic completion.
2. Call `startCaptureRewrite` with the matched post-insertion caret and
   `holdInputUntilRewrite: true`. Reuse the bounded type-ahead queue in
   `CapturePanelController.swift` so a fast tag letter or Return cannot race the edit.
   If `o` arrives while a matching backslash alias is pending, hold it for that
   generation and replay it on Bob's result. Preserve the existing double-backslash
   escape and item-start hash behavior. Keep timeout, cancellation and failure handling
   bounded, preserving edits in order and dropping unsafe queued submits.
3. Route the new rule through `applyCaptureRewrite` and the native single-edit path.
   Require the same request, client, draft, focused editor and collapsed caret. Validate
   the one insertion and returned cursor with `coveringEdit` and the existing UTF-8 to
   UTF-16 helpers. Use `expectedSelection` and a distinct undo step. Reject stale or
   malformed replies. An older Bob that returns unchanged keeps the ordinary bare menu
   and manual input.
4. Request immediate analysis **with completion** for the corrected draft in
   `applyNativeRewrite`. Gate the original analysis before parse for this gesture if
   necessary, since `completionGate` alone only delays completion. Avoid flashing the
   bare-token fix or launching two parses. Analyze the literal draft on a current no-op
   or failure. The inserted colon never arms tag expansion or a typing tip. Keep the
   next typed letter eligible.
5. Following the existing marker overtype helpers, absorb exactly one immediately
   following `:` or `;` at the untouched auto-inserted colon, including a replayed key.
   Clear on any other key, edit, selection change, client change or dismissal. Never
   swallow punctuation after a pasted or menu-inserted prefix. Backspace or one
   Command-Z restores `%o` without reinserting the colon. Backspace after an expanded
   tag still peels to `%o:`.

## Verification and landing

- In `src/native/capture_language/tests/rewrite.rs` and `tests/cli/capture/rewrite.rs`,
  pin the edit, JSON, help, idempotence and byte offsets. Exercise `%o` alone, before a
  title, after Unicode, beside other markers, in a later item and on a disabled child
  line. Check missing or misplaced cursor, `%O`, `50%o`, `\%o`, `Buy %o milk`, `%off`,
  existing suffixes, protected text and templates. Rerun semicolon, tag, parse,
  completion and strict refusal tests, then `just check` and `just docs-check`.
- Extend `Scripts/generate-task-tag-fixtures.sh` using `BOB_BIN` pointing to the changed
  Bob. Serve its new reply through `Tests/Fixtures/fake-bob`. Pin decode and range
  handling in `CaptureTaskTagTests.swift`. In `CaptureTaskTagHostedTests.swift`,
  exercise real key routing, editor and model text, caret, native undo, TAGS with no
  selection, Tab, disabled rows and no implicit capture. Test rapid `Review %oh` and
  `Review \oh` through to `Review %o:hide`, manual `%o:` and `%o;`, ambiguous `%o:o`,
  and the exclusions and failures above. Verify that Return on the empty name never
  chooses the first row or writes a task, even during a delayed reply. Use bounded waits
  and the delayed-reply and replay helpers from `CaptureCloseAliasTests.swift`. Assert
  subprocess counts in the fake log.
- Follow `decisions:capture-keystrokes-have-latency-budgets` and
  `docs/develop/capture-performance.md`. Cost is one rewrite on a candidate gesture,
  bounded draft checks, the rewrite adapter's existing config lookup for drafts
  containing `%`, no new vault reads, and normal analysis of the resulting text. Keep
  one process per lane per keystroke, latest request wins. Planning samples on athena
  with installed Bob `0.10.0+35.gcfd8810` (30 warm subprocesses) gave p95 7.08 ms for
  rewriting `Review %o` and 11.96 ms for completing `Review %o:`. Repeat on matched
  before/after release builds, reporting p50/p95 and bytes for both inputs plus
  `scripts/dev/bench_capture --only rewrite-alias` as a control. Check Mac signposts
  with `Scripts/capture-perf-report` for menu paint (50 ms) and settled preview (150
  ms). Report unavailable Mac measurements explicitly. Only Mac measurements establish
  acceptance. A budget miss or over 20% regression blocks landing absent an approved
  tradeoff.
- Run the linked repo's `just docs-check` and `just portable-check` on a Swift host
  without Xcode. For macOS targets, try a disposable Mac copy excluding `.git` and
  `.build`, run `Scripts/bundle.sh` and `just typecheck-tests`, then remove the copy.
  Leave the user's checkout and installed app alone. Report an offline Mac. Require
  linked `Scripts/macos-ci-check` green before landing Swift and watch each push's exact
  SHA to green using `/sase_monitor`. Use that skill for long commands.
