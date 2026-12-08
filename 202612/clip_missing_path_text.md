---
tier: tale
title: Stop %c refusing clipboard text that contains a path-looking line
goal:
  A %c clipboard holding a compiler traceback, diagnostic line, or slash command
  captures as text instead of failing with 'clipboard attachment does not exist', while
  genuine missing-path clips still refuse.
size: small
decisions:
  spaced_missing_path:
    ask: Should an unquoted missing path that contains whitespace also read as text?
    choices:
      text:
        Lone diagnostic or slash-command clips capture; a stale spaced path pastes as
        text
      refuse: Only mixed multi-line text is fixed; a lone diagnostic line still refuses
    default: text
    why:
      Existing spaced paths still attach, and the preview shows the text before submit
    answer: text
proposed_by: bbugyi200.athena.1le
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-08 14:23:57
status: wip
---

# Stop `%c` from refusing text that merely contains a path-looking line

Task: `^fix-capture-error` in `~/bob/bob.md` ("Fix capture error with swift
traceback!").

## Problem

In Bob Mac Capture, Bryan drafted `@bob+fix-capture-app-build` with a `- %c` child while
the clipboard held a failed `just install` log (a Swift compiler traceback). The preview
failed and the capture could not be submitted:

```
capture item 1 starting on line 1: clipboard attachment does not exist:
/Users/bbugyi/projects/github/bobs-org/bob-mac-capture/Sources/BobMacCapture/CapturePanelController.swift:2878:39: error: missing argument for parameter 'openAfterCapture' in call
```

The clipboard was multi-line text like:

```
error: recipe `install` failed on line 42 with exit code 1
  ✕ build failed after 2:26 · exit 1
    /Users/bbugyi/projects/github/bobs-org/bob-mac-capture/Sources/BobMacCapture/CapturePanelController.swift:2878:39: error: missing argument for parameter 'openAfterCapture' in call
    2876 |            return true
    …
```

The expected result is ordinary text classification: this value is long, indented, and
structured, so it should be saved as a `file/clip-…md` snippet and linked under the
task.

## Root cause (confirmed)

`plan_entry` in `src/native/capture_clip/plan.rs` classifies **every** clipboard line
with `classify_path_candidate` (`src/native/capture_clip/files.rs`). That helper trims
the line, and any trimmed line starting with `/` or `~/` is an absolute path; if
`fs::metadata` says NotFound it returns `PathState::Missing`. `plan_entry` then refuses
the whole capture on the first `Missing` line, even though the value as a whole is
plainly text and would never have become attachments (attachment mode requires _every_
line to be an existing file).

Reproduced with the installed `bob 0.8.0` against a scratch vault via
`BOB_CLIPBOARD_CMD` and `bob capture -b <vault> --dry-run 'task %c'`; all three of these
refuse with `clipboard attachment does not exist`:

1. The multi-line Swift traceback above.
2. A single line `/Users/x/Foo.swift:12:3: error: missing argument`.
3. A single line `/sase_plan fix the thing` (a copied slash command).

This is a bob-cli-only bug. Bob Mac Capture just relays bob's dry-run error
(`decisions:mac-capture-is-a-thin-client`), so no Swift change is needed; the fix flows
to the Mac preview and commit automatically. It is unrelated to the
`^fix-capture-app-build` compile error that happened to be on the clipboard.

## Governing decisions

- `decisions:mac-capture-is-a-thin-client`: the fix lives only in bob-cli; the Mac
  renders whatever bob's dry run and commit return.
- `decisions:capture-clip-is-line-owned`: `%c` placement and the shared live/history
  reads are unchanged; this only changes how one clipboard value is classified, and it
  applies equally to `%c` and every `%c<N>` history entry (both go through
  `plan_entry`).
- `decisions:capture-keystrokes-have-latency-budgets`: lane cost is stated below.
- `decisions:bob-cli-releases-ride-a-daily-train`: never edit the `Cargo.toml` version
  or `CHANGELOG.md`. This is a `fix(capture): …`, not a contract break (values that used
  to refuse now capture as text), so no `!`.

## The rule

A missing path refuses the capture only when the clipboard value **would have become
attachments had every missing path existed**. Concretely, in `plan_entry`, a value is a
_path list_ when every line is non-blank and each line is either:

- `PathState::File(_)` (an existing file; unchanged, any spelling), or
- `PathState::Missing(_)` **and** the line is a single path token (see below).

Then:

- Path list with at least one missing line: refuse exactly as today with
  `clipboard attachment does not exist: <first missing path>` (same message, same
  precedence over the ten-attachment limit check).
- Path list with no missing lines: today's attachment branch, unchanged (including the
  `MAX_ATTACHMENT_COUNT` refusal).
- Anything else: fall through to today's text rules (flat list, inline, lines, snippet).
  `Missing` lines are treated exactly like `NotPath` text.

**Single path token** (decision `spaced_missing_path`, default `text`): a helper next to
`classify_path_candidate` in `files.rs` (it can reuse the private
`strip_matching_wrapper`), e.g. `pub(super) fn is_path_token(line: &str) -> bool`:

- `true` when the trimmed line is wrapped in matching `'…'`, `"…"`, or `<…>`, or starts
  with `file://` (those spellings may carry spaces on purpose);
- otherwise `true` only when the trimmed line contains no whitespace.

> [!decision] spaced_missing_path = refuse Skip the whitespace test: the token check is
> only "every non-blank line is File or Missing". The multi-line traceback and mixed
> text still capture, but a single-line diagnostic or `/slash-command args` clip keeps
> refusing. Drop the single-line diagnostic and slash-command test cases (assert they
> still refuse instead) and word the docs accordingly.

Do **not** change `classify_path_candidate` itself or `plan_explicit_paths`:
`bob attachments import <path>` arguments are deliberate paths and must keep reporting
`missing` for absent files, including ones with spaces (`docs/attachments.md`
"classified exactly as a `%c` clipboard line is" stays true because the classifier is
unchanged; only `%c`'s refusal policy narrows).

Resulting behavior for the reproduced cases: (1) snippet (indented lines), (2) inline
child bullet, (3) inline child bullet. Existing behavior that must not change: a lone
missing path (`/definitely/missing/bob-clip-file`) still refuses; a history entry that
is a lone missing path still refuses with
`clipboard history entry N: clipboard attachment does not exist`; existing files
(including unquoted paths with spaces, quoted paths, `file://` URIs, and `~/…`) still
attach; directories still fall through to text.

## Implementation

1. `src/native/capture_clip/files.rs`: add the `is_path_token` helper with a short doc
   comment stating why (a missing line only counts as an intended attachment when it is
   one path token).
2. `src/native/capture_clip/plan.rs` `plan_entry`: replace the unconditional "first
   `Missing` refuses" loop and the `all_nonempty_attachments` check with one path-list
   check implementing the rule above. Keep the error text and the attachment branch
   byte-for-byte. Add a brief comment naming the principle ("refuse only when the value
   would have been attachments had the missing files existed").
3. Unit tests in `src/native/capture_clip/tests.rs` (extend
   `classifies_paths_structured_text_and_attachment_limits` or add a focused sibling
   test, using the existing `plan(&vault, header, text, test_now())` helper):
   - The multi-line traceback (a trimmed version of the Problem sample, with indented
     lines and a missing absolute `…/CapturePanelController.swift:2878:39: error: …`
     line) plans as `ClipMode::Snippet`, no error.
   - `"/Users/x/Foo.swift:12:3: error: missing argument"` (path made absent under the
     test root) plans as `ClipMode::Inline`.
   - `"/sase_plan fix the thing"` plans as `ClipMode::Inline`.
   - Two flat lines `"Build log at\n<missing bare path>"` plan as two lines (the lines
     mode), no error.
   - Still refusing with `does not exist`: a lone bare missing path (already covered), a
     quoted missing path containing a space (`"\"<root>/missing dir/shot.png\""`), a
     `file://` URI to a missing file, and a two-line path list of one existing file plus
     one bare missing path.
   - An existing unquoted path with a space still attaches (already covered by
     `hello world.png`; keep it passing).
4. CLI regression test in `tests/cli/capture/clip.rs` (pattern:
   `capture_clip_failures_leave_vault_untouched` and its `write_executable` clipboard
   stub + `BOB_CLIPBOARD_CMD` + `BOB_NOW`): a clipboard script that prints the
   multi-line Swift traceback; `bob capture -b <vault> 'task %c'` succeeds, the inbox
   gains the task with a `[[file/clip-…]]` snippet link, and the snippet file under
   `file/` holds the traceback verbatim. Keep the existing `missing` failure case and
   the `later-plan-failure` history case green unchanged.
5. Docs, `docs/capture.md` clipboard shape list (the "Clipboard content is rendered
   according to its shape" bullets, around the "Absolute file paths … become
   attachments" bullet): state that a value becomes attachments only when every line is
   a path to an existing file; that a value whose lines are all single paths but names a
   missing file refuses with `clipboard attachment does not exist`; and that a
   path-looking line inside other text (a compiler diagnostic such as
   `/src/App.swift:12:3: error: …`, a traceback, or a copied slash command) is text and
   follows the text rules. Behavior change only; no guide pages, no CLI flag, so no
   `just docs-gen`.

## Lane cost

Lane: `capture --dry-run` (live preview) and `capture` commit, only for drafts
containing `%c` / `%c<N>`. The change adds no filesystem calls, processes, or vault
reads: `classify_path_candidate` already stats every line today, and the new check is an
in-memory scan of the already-read clipboard lines (bounded by the existing 16 MiB
clipboard cap). It can only short-circuit the refusal. `scripts/dev/bench_capture` has
no `%c` scenario (it runs `--no-clip`), so a before/after bench would not exercise this
code; none is required.

## Verification

- `cargo test --lib capture_clip`
- `cargo test --test cli capture::clip`
- Manual repro (scratch vault, `BOB_CLIPBOARD_CMD` stub printing each of the three
  reproduced clipboards, `bob capture -b <vault> --dry-run 'task %c'` using the
  workspace build): all three now preview successfully; a lone
  `/definitely/missing/x.png` still refuses.
- `just docs-check`
- `just check` (fmt, clippy gate, full workspace tests) before committing.

## Out of scope

- Any Bob Mac Capture change (the panel already renders bob's success).
- `bob attachments import` path semantics.
- The unrelated `^fix-capture-app-build` Swift compile error.
