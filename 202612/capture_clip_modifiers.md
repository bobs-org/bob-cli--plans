---
tier: epic
title: "Capture clip modifiers: `%c!` files the clip, `%c*` expands it now"
goal: "In a capture draft, `%c!` saves clipboard text as a linked file. Typing `%c*`
  puts the clip in the draft at once, so copying again leaves earlier items intact.

  "
phases:
  - id: file-clips
    title: "`%c!` saves clipboard text as a file"
    depends_on: []
    size: medium
    description:
      "file-clips: share the clip parser and add the file modifier, menu row and snippet
      previews in bob-cli."
  - id: pin-store
    title: Save immutable clips outside the vault
    depends_on:
      - file-clips
    size: medium
    description:
      "pin-store: share clip classification and build the private store with attachment
      checks, retention and tests."
  - id: pinned-clips
    title: "`%c:<name>` reads a saved clip"
    depends_on:
      - pin-store
    size: medium
    description:
      "pinned-clips: resolve pins across capture writers, preview, mixed drafts and
      template refusals in bob-cli."
  - id: expand-now
    title: "`%c*` expands in the draft through capture-rewrite"
    depends_on:
      - pinned-clips
    size: medium
    description:
      "expand-now: add the opt-in rewrite, bullet checks, menu row, timing tests and
      docs in bob-cli."
  - id: mac-preview
    title: Show saved clips and snippet contents in Mac Capture
    depends_on:
      - expand-now
    size: medium
    description:
      "mac-preview: present Bob’s clip data, gate live clipboard reads and polling, and
      test restored drafts."
  - id: mac-clips
    title: Expand clips from the keyboard and menu
    depends_on:
      - mac-preview
    size: medium
    description:
      "mac-clips: handle star typing and menu picks, undo, queued keys and submit."
  - id: record
    title: Record the clip modifier decision
    depends_on:
      - mac-clips
    size: small
    description:
      "record: apply the approved decision edits after both repositories land and
      regenerate the docs."
decisions:
  file_body:
    ask: How should command output look when you open a `%c!` file?
    choices:
      fenced: Inside a code block so columns line up and Markdown stays literal
      verbatim: As ordinary Markdown using the existing long-clip format
    default: fenced
    why: A code block keeps short terminal output readable in Obsidian
    answer: fenced
  record_decision:
    ask: Record why the modifiers change when and how clips are filed?
    default: false
    memory:
      - decisions:capture-clip-modifiers-say-file-and-now
    answer: true
  mark_superseded:
    ask:
      If the new record is accepted, mark the old shared-read rule superseded for pins?
    default: true
    memory:
      - decisions:capture-clip-is-line-owned
    corrects: all sites share one live read and one history read.
    answer: true
proposed_by: bbugyi200.athena.bob-cli-13m--review
proposed_with: codex/gpt-6.3-astra
parent_bead: bob-cli-13m
decided_by: reviewer
decided_via: tui
create_time: 2026-12-22 14:48:38
status: wip
---

- **PROMPT:**
  [prompts/202612/capture_clip_modifiers.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/capture_clip_modifiers.md)

# Plan: Capture clip modifiers `%c!` and `%c*`

Sponsoring bead `bob-cli-13m` (Bob task `bob.md#^c-bam-and-c-star`).

## What Bryan gets

| You type              | It means                                                      |
| --------------------- | ------------------------------------------------------------- |
| `%c`                  | File the clipboard here **when I capture**                    |
| `%c!`                 | Save the text **as a linked file** when I capture             |
| `%c*`                 | Put this clip in my draft **now**                             |
| `%c3`, `%c3!`, `%c3*` | The same three actions for the last three clips, newest first |
| `%c!*`, `%c3!*`       | Keep the text now and save it as files when I capture         |

The order is count, file, now. The count includes the current clip.

### `%c!`

```text
Look into slow build @dev %c!
```

```markdown
- [ ] #task Look into slow build
  - [[file/clip-20261222-141845-total-4]]
```

Even a path is text. With `/usr/bin/env` on the clipboard, `%c` copies the binary. `%c!`
writes `/usr/bin/env` as text. A missing path works too.

### `%c*`

Typing the star turns short, safe text into editable bullets.

```text
Fix flaky test @dev %c*
```

becomes

```text
Fix flaky test @dev
- assertion failed: left == right
- at tests/cli/capture/clip.rs:88
```

For `- %c*`, the bullets replace that slot at the same depth. When bullets would change
the result, Bob puts a **pinned clip** on the same line. This also keeps long output,
file paths and mixed histories compact.

```text
Button overlaps the footer @dev %c:image-7f3a9c124028b51e
```

The card shows the image or text and where it will land. Copy again and the first item
stays put. Command-Z restores the token and caret in one step.

## Design rules

1. **Same note.** Compare with `%c` (or `%c!`) using the frozen values at the same
   capture time. Only capture writes the vault. Editing expanded bullets afterward works
   like editing any other text.
2. **Bob decides, the Mac applies.** Bob owns grammar, clipboard reads, storage and the
   edit. Follow `%sa` → `%sase:` and `decisions:mac-capture-is-a-thin-client`. The
   Obsidian plugins need no change. Their capture calls use neither the editor rewrite
   nor the clip card.
3. **One placement rule.** Use the same resolver and refusal in the menu, parse, preview
   and commit. One clip per physical line, at either edge. `N` stays a count
   (`decisions:capture-clip-is-line-owned`,
   `decisions:capture-task-directives-are-line-owned`,
   `decisions:capture-sigils-say-where-what-how`).
4. **A star never becomes a live read at submit.** A pasted, undone or failed star stays
   visible. On a valid site, parse, dry run and commit report `clip_not_expanded` before
   any provider runs. “Retype the star to expand now, or remove it to read at capture.”
   This also protects shell calls and older panels.

Keep schema 1 and additive fields. The new forms currently report `unknown_directive`.
Bump `GRAMMAR_REVISION` once per phase accepting new forms (currently 54) and update the
grammar history in `docs/capture.md`. Use `feat(capture):` for additive work. Mark any
actual CLI or JSON break with `!`. Leave versions and `CHANGELOG.md` to the train
(`decisions:bob-cli-releases-ride-a-daily-train`).

## Phase `file-clips` (bob-cli)

**Grammar.** Give `ClipRequest` a source and an `as_file` flag. Keep count accessors for
live and history requests. Parse each whole token in `capture_language/directive.rs`.
Replace digit-only checks in `clip_placement`, `notebook`, `capture_parse` and
completion. Use the same result for duplicate checks, stripping, span counts, templates
and Work Log fixes. Moving a clip must preserve its whole token. Keep `%clip` unknown.

Accept `%c!` and `%c<N>!`. `%c1!` equals `%c!`. Offer `%c!3` → `%c3!`, teach the valid
order on `%c!!`, and keep count errors for zero, padding and overflow.

**Planner.** In `capture_clip/plan.rs`, `!` sends each normalized value straight to
`plan_snippet`, bypassing paths and lists. Derive the slug and preview from unfenced
text. Compare final bytes for file reuse. Keep `mode: "snippet"`, history entry order,
fan-out and rollback.

> [!decision] file_body = fenced Use a plain fence of at least three backticks, longer
> than any run inside. Start the closing fence on a fresh line. Keep ordinary `%c`
> overflow unchanged.

> [!decision] file_body = verbatim Keep the existing snippet body and final newline.

**Preview.** Add optional `snippet_preview: {lines, total_lines}` to snippet outputs,
including history entries and reused files. Show up to four lines of the original text,
each limited to 120 characters with visible truncation. Update the custom `ClipOutput`
serializer. Keep the link in `lines` and all existing arrays. Use `clips[]` for per-site
facts in mixed items.

**Menu.** Bare `%` keeps one Clip row. On `%c`, show `%c` then `%c!` (“As a file”).
Share the existing placement probe, destination and disabled reason. A missing
attachment should suggest `%c!` to save the path as text.

**Tests.** Extend the digit-only helper in `tests/cli/capture/clip_surfaces/` and
exercise the new spellings throughout that matrix. Cover paths, lists, columns, embedded
fences, counted clips, mixed live modes sharing one read, identical file reuse,
rollback, preview limits, menu rows, escapes, `--clip`, `--no-clip` and templates. Keep
successful `%c` writes byte-identical.

## Phase `pin-store` (bob-cli)

Separate classification from destination planning in `capture_clip/plan.rs`. Path
detection uses the filesystem. Keep it shared with `%c` and bypass it for `!`. A missing
attachment or invalid history entry fails the whole request.

**Snapshot.** Keep the ordered strings, file flag, classification per value, history
provenance, schema version and creation time. For attachments, keep the resolved source
paths, sizes and SHA-256 values. Check all size limits before streaming hashes with
`files::hash_file`. Never copy files into the vault while typing. Compare the planner’s
attachment hashes and shape on preview and commit. Keep the existing source checks at
save. A moved, overwritten or reclassified source needs a fresh clip.

**Storage.** Use `bob_cli_state_dir()/capture/clips/<name>.json` with directory 0700 and
files 0600. Follow the template shelf’s lock and atomic write pattern. Use a kind
(`text`, `image`, `video`, `file` or `clips`), a dash and 16 lowercase hex digits of the
snapshot digest. Keep clipboard prose out of pin names and logs. Verify the full digest
and name on read. Reuse an identical snapshot. Refuse a name collision with different
bytes.

**Lifetime.** Keep pins for at least 30 days. On pin creation prune older pins, skipping
names in the current draft. Never evict recent pins by count. Capture, preview and
restore never delete pins. A stashed draft holds the token and can outlive the pin.
Document that limit, the storage location and how to clear it. A full disk leaves the
draft intact.

Test with private temporary state and a fixed clock. Cover permissions, concurrent
writes, conflicts, interrupted writes, bad data, a future schema, 201 recent pins,
aging, a retained draft, oversized files and same-size replacement of a screenshot.

## Phase `pinned-clips` (bob-cli)

**Token.** Accept only `%c:<name>` and `%c:<name>!` with the shape above. A bare `%c:`
points to `%c*`. Reject `*` on a pin. Parse and completion never open the store. Keep
`directive: "clip"`, existing counts and anchors. Add `clip: {source, file, count?}` on
spans. Use `live` or `pinned` for the source. Omit the pin’s count during parse. Check
its `!` flag at preview and commit.

**Planning.** In `ClipSnapshot` and `plan_one_clip`, load each pin once per batch. Only
live sites set the maximum history count. Feed the saved values through the same
planners and include them in `clip_sha256` in site order. Add `pinned: {name, at}` to
that site’s clip JSON. Preserve required arrays, history details, attachment origins and
shared reservations. A pin counts as an explicit site for `--clip`.

Under `--no-clip`, pins still work. Live sites report `not_read` in dry runs and refuse
commit. Check the separate skips in `capture/plan.rs` for existing tasks and
`pomodoro_close.rs` for Work Logs. Use each site’s read status so a live neighbor cannot
hide a pin.

**Refusals.** Missing, corrupt, changed or unsupported pins block the whole capture with
`clip_pin_unavailable`. Name the token and reason. Offer “Copy again and replace the pin
with `%c*`” (`%c!*` for forced files). Never fall back to a live read. Keep
`template_clipboard` for template execution, including injected rows. Reject pins in
manual `capture-templates save` via `template::definition_issue`. Check only the
definition. Keep escaped text and row handling intact.

**Tests.** Compare preview and saved notes against equivalent live clips on every
surface. Cover pins alone with a provider that fails if called, mixed pins and live
history, repeated sites, both flags, stale digests, missing sources, template saves and
rollback.

## Phase `expand-now` (bob-cli)

**Trigger.** Add `-C, --expand-clip` to `capture-rewrite` and its flag guard. Require
`--cursor` in this mode. Ordinary rewrites, tips and probes stay read-only. Only the
explicit mode can return `rule: "expand_clip"`. It performs no unrelated rewrite. A
whole `%c[N][!]*` must end at the UTF-8 cursor. Skip escaped tokens, code, links, recipe
text, field values and templates.

Strip just the star for the placement check with `EditorPolicies`, as in
`sase_expand.rs`. Keep the count and file flag. Refused sites read nothing and keep
their usual diagnostic. Report `clip.source: "pending"` on unresolved stars. Refuse them
in saved definitions too. Preserve dependency `*` and drawer shortcuts
(`decisions:capture-star-blocks-existing-tasks`).

**Expansion.**

1. Use the existing live or history reader once for this site. Keep its agreement
   checks. Never run the whole capture planner on a keystroke.
2. Try bullets for inline text, ordinary lines or flat lists totaling at most 2,000
   characters without `!`. Start with ordinary new tasks and body-bearing note bullets
   using the shared child-row writer. Insert after the anchor’s subtree or replace its
   slot. Use the draft’s indentation and line endings.
3. Reparse with policies covering both drafts. Ignore shifted offsets. Require identical
   items, routes, markers, diagnostics and other clip owners, plus exactly the expected
   plain notes. Reuse the pure row assembly in `capture/clip_sites.rs` with a common
   indent to compare order, depth and exact bytes. Pin if spacing, escaping or grouping
   changes. Test `@foo`, `[ ] item`, `**Title**` and repeated spaces.
4. Pin all values together for `!`, files, large or mixed content and any unproven edit.
   Keep `!` on the generated token. Only successful reads can produce pins. Reparse the
   pinned form to confirm the same owner. Any read, placement or storage failure leaves
   the typed draft intact.

Use pins for records, notebooks, Work Logs, project rows, lists, existing links,
bodyless forms and tasks with requirements or drawers unless the same writer check
covers them. Parsing alone misses changes. For example, `capture_record.rs` expands
`+stem` only in authored text and puts parent clips before note groups. Task writers
merge drawers and move notes under **Notes** (`decisions:record-plus-names-a-sibling`,
`decisions:task-block-anatomy`, `decisions:notebook-routes-write-notes`,
`decisions:existing-task-links-carry-notes`,
`decisions:task-log-entries-are-stamped-at-write`).

**Reply.** Return one covering edit, preserving intervening bytes and line endings. Put
the caret after the last inserted bullet or the pin. Use the existing `summary` and
`notices` fields. On failure return `changed: false` with a `notice_code` and a remedy,
e.g. “Clipboard empty. Copy text and retype the star.” Keep history error codes and
messages.

**Menu.** On `%c` add `%c*` (“Expand now”) after `%c!`. Give the enabled row
`continuation.rewrite: true` and a cursor immediately after the star, before any
separator. Teach `%c*!` → `%c!*` and `%c*3` → `%c3*` on malformed input. Explain the
opt-in, retries and the bulk workflow in help and docs.

**Tests.** Use twin scratch vaults and a fixed clock. For each surface compare the
planned rows, committed Markdown and file bytes for the expanded draft against the
equivalent live form. Ignore JSON provenance and source offsets. Require editable
bullets for the example and a simple slot, and pins for record references, unsafe text
and attachments. Generate varied clip strings. Cover repeated anchors, nested children,
CRLF, Unicode, multiple items, empty and slow providers, one live read per expansion and
idempotence. Prove refused sites and ordinary rewrites read no clipboard and save no
pins. Submit an unresolved star after a later copy and verify zero writes.

## Both Mac phases (bob-mac-capture)

Open with `/sase_repo` and read `AGENTS.md` first. Generate fixtures from the matching
Bob with a dedicated script (`bob-cli-t5` affects `generate-directive-fixtures.sh`).
Decode new fields with `decodeIfPresent`. Run `just portable-check` and
`just docs-check`. When the Mac is reachable, build and typecheck tests in a scratch
copy. Run `Scripts/macos-ci-check` before landing Swift and
`Scripts/macos-ci-check --landed` after every push, both through `/sase_monitor`. Verify
the build before closing each phase.

### Phase `mac-preview`

- In `CaptureClipPresentation`, keep the existing tint, thumbnails and destination rows.
  Show “Pinned 2:02 PM · 1 image → under ‘Fix issue’” with a pin glyph. For mixed items
  label each destination as pinned or live.
- Show snippet text in monospace, preserving columns. Use `total_lines` in the header
  and show the remaining line count when truncated. Handle counted entries, grouped
  sites, VoiceOver and older responses without previews.
- Authorize clipboard reads and polling only for live clip spans. Fall back to the
  current check when older Bob omits `clip`. A pin-only draft previews with `--no-clip`
  and ignores later copies. Keep digest checks on submit and test mixed drafts with a
  changed clipboard.
- Test stash, restart and restore with a valid and an expired pin. Restore the text even
  on failure and show Bob’s remedy. Update `docs/capture-previews.md`,
  `docs/permissions.md`, `docs/saved-templates.md` and `docs/protocol.md`.

### Phase `mac-clips`

- Follow `noteSaseDirectiveExpansionIntent` for a typed star after `%c`, optional digits
  and optional `!`. Menu acceptance with `continuation.rewrite` takes the same path.
  Dismiss completion and send `--expand-clip` once through `BobProcessClient`. Leave
  alias tips and capability probes alone. Paste, IME, undo, redo and restore never
  request expansion.
- Hold type-ahead for this request only, up to 2 seconds. Keep the last good preview
  visible and show “Reading clipboard…” after 150 ms. Suppress parallel reads for the
  pending draft. Check the pasteboard change counter from trigger through reply. If it
  moved, keep the token and ask for a retry.
- Apply only a matching `expand_clip` reply for the same client, generation, draft and
  original caret. Use the native covering edit and `restoresCaretOnUndo`. The edit can
  end well past the trigger. Announce Bob’s summary or notice to VoiceOver. Test a caret
  before existing children.
- Replay queued edits in order. Honor queued Return only after a successful edit. On any
  failure, cancellation, overflow, focus loss or timeout, drop submit keys and
  invalidate late replies even with an empty queue. An older Bob rejecting the flag
  leaves the draft intact and gets an update hint.
- Test these races, rapid typing, menu acceptance, undo and redo, and stale replies
  after dismissal. Keep other holds at 200 ms. Update `docs/capture-panel.md`,
  `docs/keyboard.md` and `docs/protocol.md`.

## Phase `record` (bob-cli)

> [!decision] record_decision Use `/sase_memory_write` to add
> `capture-clip-modifiers-say-file-and-now`. Include the claim, costs, reopening
> conditions and evidence commits. Always pinning loses editable text. Always expanding
> risks new markers. Early vault copies leave orphans. A history picker changes the
> count rule.

> [!decision] mark_superseded Only with the new record, mark
> `capture-clip-is-line-owned` superseded in part via `metadata.status`, `superseded_by`
> and a back-link. Only live sites share provider reads. Keep the accepted text intact.

After memory edits run `sase memory init` and regenerate docs. If no edits are
authorized, give a typed no-commit reason. Follow the skill’s rules for unreviewed
defaults.

## Verification and landing

Each bob-cli phase updates affected help, `docs/capture.md`,
`docs/reference/capture-syntax.md` and `docs/reference/json-outputs.md`. Run
`just docs-gen` for generated changes, `just check` and `just docs-check`. Start long
runs through `/sase_monitor`.

**Latency.** `file-clips` takes the baseline before editing. Compare `rewrite-alias`,
`parse-plain`, `complete-hash`, directive completion and settled preview before and
after. In `expand-now`, add `rewrite-clip-now` to `scripts/dev/bench_capture` with a
stub clipboard. Measure Mac p95 and check signposts with `Scripts/capture-perf-report`.
Target 50 ms for short text and 150 ms for settled preview. Report attachment hashing
and counted waits separately (history can wait 1.5 seconds). A budget miss or regression
over 20% blocks landing under `decisions:capture-keystrokes-have-latency-budgets` unless
a new decision accepts it.

**Land test.** Use a scratch vault, isolated state and a scripted clipboard. Expand item
1 from text, expand item 2 from a screenshot path, then copy command output for item 3
with `%c!`. Verify one aggregate capture keeps all three values. Repeat with a replaced
screenshot and verify no writes. Never edit Bryan’s vault.

Before closing the epic, the land agent records the sponsoring bead's return, then
closes that bead:

```bash
sase bead return bob-cli-13m -o done \
  -s 'Capture: %c! saves the clip as a file and %c* expands it as you type' \
  -v 'Copy text, type "Test @dev %c*"; copy something else; the draft keeps the first clip. Then try %c! and open the linked file' \
  -e <landed commit SHA>
sase bead close bob-cli-13m --note "<what was verified>"
```

Discovered work outside this plan goes through `PROPOSED FOLLOW-UP:` notes on the phase
bead.
