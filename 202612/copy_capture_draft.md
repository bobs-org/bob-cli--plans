---
tier: tale
title: Copy a task as a capture draft
goal:
  Cmd+Y then D copies the task's words, sub-bullets and drawers for pasting into Capture
  without the original task's metadata or capture commands.
size: medium
decisions:
  note_stamps:
    ask: Should the copy leave out Bob's note timestamps and any signer in the stamp?
    choices:
      drop: Notes read as if you had just typed them. The original keeps its stamps.
      keep: The new task keeps each note's original date and any signer.
    default: drop
    why: Bob adds no automatic stamp to plain notes captured with a new task.
    answer: drop
proposed_by: bbugyi200.athena.bob-cli-1ap--review
proposed_with: codex/gpt-6.3-astra
bead: bob-cli-1ap
decided_by: reviewer
decided_via: tui
create_time: 2026-12-29 18:11:25
status: wip
---

- **BEAD:**
  [bob-cli-1ap](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-1ap/README.md)

# Copy a task as a capture draft

Task `bob-cli-1ap`

Press `Cmd+Y` then `D` with the cursor in a task. Paste into the capture panel to start
a new task with the same words, notes, requirements and drawers. Bryan can add a route,
type, tags or schedule. If Bob cannot preserve the words under the rules below, the row
explains why and leaves the clipboard alone.

## What Bryan sees

```text
TASK  Fix the parser
 I   Block ID        fix-parser
 K   Task link       [[bob#^fix-parser]]
 T   Task ref        the ^fix-parser task in the ~/bob/bob.md file
 D   Capture draft   Fix the parser
                     - [ ] Handle CRLF
                     - **Test ideas**
                       - Try an empty file
                     +3 lines · leaves out 1 subtask
```

- Put **Capture draft** last in `TASK` or `LINKED TASK`, after copy formats. Keep Path
  as the default when available. Mac Capture already uses “Copy task text” for
  `capture.copy_template`.
- Show up to four actual clipboard lines, each with its own ellipsis on overflow. Mute
  child lines, preserve indentation and put the full text in the tooltip. Show a caption
  only for extra lines, omissions or moved bullets.
- Keep the current task lookup, including closed tasks and Task Links. Without a block
  ID, `I` stays dimmed and `D` works. An unresolved link keeps its reason on `I` and has
  no `D` row.
- Once the task resolves, open immediately. Fill in the draft when Bob answers. An early
  `D` copies once when ready. Closing cancels it.
- On success show `Copied capture draft · 7 lines`, adding ` · left out 1 subtask` or
  the relevant counts. Captions and notices stay off the clipboard.

## What is copied

| Part of the task                                                                                   | In the draft                                                                                                         |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| Words, links, images, inline code and tags outside Bob's catalog and reserved names                | Kept                                                                                                                 |
| Task checkbox, `#task`, inline fields, type, catalog and Bob-owned tags, agent links, trailing IDs | Left out                                                                                                             |
| Notes and nested notes                                                                             | Kept without IDs. Apply `note_stamps` only to Bob's canonical leads such as `*2026-12-29 17:48* —`. Keep prose dates |
| Drawers, including **Notes**                                                                       | Keep each `- **Title**` in its original case with its entries in order                                               |
| Requirements marked `[ ]`, `[x]` or `[X]`, even on closed tasks                                    | Copy as `- [ ] text` with children, without ID or birth field                                                        |
| Checklist in a note or drawer                                                                      | Keep as a plain bullet                                                                                               |
| Wrapped line                                                                                       | Join to its bullet                                                                                                   |
| Managed links, Gmail wire, answer, warnings, logs including Agent Log, `sase` block                | Omit silently with their children                                                                                    |
| Nested task, dropped or carried requirement, other code block, empty drawer                        | Omit the whole subtree and count each omitted root in the caption and notice                                         |
| Bullet deeper than Capture allows                                                                  | Move up to the deepest allowed level in source order and report it, e.g. `1 bullet moved up`                         |
| `[[#^id]]` and `[[#Heading]]`                                                                      | Name the source note, preserving aliases and embeds. Leave code alone                                                |

First-level bullets start at column zero. Indent two spaces per level. Ordinary bullets
have two levels. Keep chains of up to 16 requirements and two note levels beneath a
requirement (`capture_language/req_bullets.rs`). Capture files loose task notes into
**Notes** when requirements are present.

Follow `decisions:task-block-anatomy`, `decisions:task-owned-sase-blocks` and
`decisions:agent-log-keeps-earlier-runs` for ownership. Preserve the structure in
`decisions:capture-bullets-mirror-the-task-block`, `decisions:drawers-keep-their-names`
and `decisions:task-reqs-are-met-with-their-task`. IDs and birth fields belong to the
original (`decisions:nested-ids-are-obsidian-block-ids`,
`decisions:requirements-carry-their-birth-minute`,
`decisions:task-lines-carry-birth-and-close-minutes`).

## Bob owns the text

Only Bob builds and escapes capture text (`decisions:mac-capture-is-a-thin-client`). Add
a read-only command alongside `capture-drawers`.

```text
bob capture-draft -l LINE [-b DIR] [-f human|json] [-n NOTE] < note.md
```

- Read the whole editor buffer on stdin. `-l/--line` is the one-based task line.
  `-n/--note` is the vault-relative source path for same-note links. Without it leave
  those links unchanged. No block ID, clipboard access or vault writes.
- Human output is the draft alone, with omissions and moved rows on stderr. JSON uses
  schema 1 and the current grammar revision.

```json
{
  "ok": true,
  "schema_version": 1,
  "grammar": 65,
  "line": 12,
  "text": "Fix the parser\n- [ ] Handle CRLF\n- **Test ideas**\n  - Try an empty file\n  - Try Unicode\n- **Reading**\n  - [[parser]]",
  "left_out": [{ "kind": "subtask", "count": 1 }],
  "raised": 0
}
```

`left_out[].kind` is `subtask`, `dropped_req`, `carried_req`, `code_block` or
`empty_drawer`. Refusals return `ok: false`, `code` and `message`. Use `not_a_task` when
the line is not a `#task` in live Markdown, `task_has_no_text` for an empty cleaned
title and `draft_not_exact` with the offending row and reason for an unsafe copy.

## Check what will paste

1. Start with plain words. Parse the whole draft with the editor and strict parsers from
   `capture/clip_expand.rs` and `EditorPolicies::load(bob_dir, draft)`.
2. Require one complete, plain new task. No errors, unmet needs, list, global or local
   destination, IDs (including child IDs), type, tag directive, schedule, snooze,
   priority, freshness, clip on any line, relationship, merge or SASE edit. Allow only
   the intended requirement and bold drawer marks and wikilink spans.
3. Reject live agent tags using `capture::tags_agent` and the family tag reader
   (`decisions:agent-tasks-land-in-today`). Capture reads `Fix \#agent` as `Fix #agent`
   without an editor span. Guard Gmail URLs as in `clip_expand`, since Capture can
   rewrite them after parsing.
4. Compare title, child text, roles and nesting against the cleaned source in Capture's
   normal task order. Check the final layout, including **Notes** placement. Refuse if
   Capture would combine distinct headers with the same `drawer_key`.
5. For syntax like `Call Bob @work`, `Pay $`, `Ship it s:3` or `fix the #parser`, try
   one `\` before the first unescaped ASCII punctuation in the earliest offending span,
   error range or differing text. Reparse after each change. Protect code, links, bullet
   markers, checkboxes and drawer delimiters. Refuse after 64 tries or when no safe edit
   remains.

Compare whitespace within each body as Capture does. Ignore only escapes added by this
loop that survive as Markdown escapes (e.g. `\@work`). All original backslashes must
survive. Refuse other actions like a lone `x` (close a Pomodoro) or a bare URL that
Capture treats as a reference. Never escape a URL to make it stop being a link.

## Work

### bob-cli

1. Add `src/native/capture_draft/` with `cli`, `source`, `proof` and tests.
   - Use `note_tasks::scan`, `task_reqs::forest_for_note` and
     `task_anatomy::anatomy_for_note`. Follow `agents/requests/rows.rs` through physical
     lines, descending only into retained parents. Use raw requirement marks and
     `semantic_text()`. Count drawers left empty after filtering.
   - Expose the title from `task_demote::row::task_words`. Strip metadata with
     `task_line_tags::read` and agent tag and link helpers, respecting code and links
     (`decisions:capture-percent-o-tags-tasks`). Reuse `strip_note_stamp` for `drop`,
     `drawer_body_title` and merge's `vault_relative_link_target`.
   - Expose a narrow helper in `capture` around the private
     `clip_sites::child_row_texts`. Use `format_task_line` and
     `task_block_layout::canonicalize_new_task_block` for the final comparison. Exact
     bold headers need no vault-wide catalog scan.
2. Read `cli_rules.md`. Follow `capture-drawers` in `native.rs`, `runner.rs`,
   `completion/{tree,kinds}.rs`, root help fixtures and `tests/cli/help*.rs`.
   Alphabetize options and give each a short alias.
3. Read `docs.md`, cover the command in `docs/capture.md` and
   `docs/reference/json-capture.md`, then run `just docs-gen`.

Keep `GRAMMAR_REVISION` unchanged (currently 65). This command runs only on card open,
outside the live lanes in `decisions:capture-keystrokes-have-latency-budgets`.

### bob-plugins

4. In **Bob Ledger Tools**, model `api.captureDraft` v1 on
   `173-plugin-attachments-api.js`. Register its mixin in `310-install-methods.js` and
   expose it in `170-plugin-lifecycle.js`. `render({ text, line, path })` takes a
   zero-based editor line. Use `bobSpawnJson` with
   `capture-draft -f json -l <line + 1> -n <path>`, the current vault, the full buffer
   on stdin and a 3-second timeout. Accept only a successful v1 response for that line
   with nonempty text and valid counts. Preserve Bob's refusal message.
5. In **Bob Navigation Hotkeys**, put the row states, preview, caption and notice in
   `101f-copy-card-draft.js`. Register both plugins' new fragments in their
   `src/fragments.json` files.
   - Reserve `d` in `COPY_CARD_BUILTIN_ROWS` even when hidden. Handle it separately in
     `101d` so it skips the file rows. Insert it after task formats in `101`. A
     colliding format shows `key d is Capture draft's` and remains usable by arrows, `↵`
     or click.
   - In `641`, start rendering after `openCopyCardSnapshot` opens the card. Pass the
     exact text, line and path used to resolve the task. Carry a linked note's buffer
     through lookup without rereading it. Require a resolved task, desktop app and v1
     API for both the row and the request.
   - In `101a`, `101c` and `103`, make a pending row selectable. Queue one activation by
     `D`, click, `↵` or a second `Cmd+Y`. Set `aria-busy` on the row and leave modal
     `busy` for clipboard writes. Cancel the queued copy on moving away, another action
     or any close (`decisions:q-and-ctrl-bracket-mirror-esc`).
   - Ignore replies after `onClose` or a newer open token. Replace just the draft row in
     a new frozen model, keeping selection and scroll. On activation copy Bob's full
     `text` once. On render failure dim the row with a short reason, e.g.
     `update bob to copy a capture draft` for an old binary. For a queued press,
     highlight, nudge and announce the refusal.
   - Use theme tokens, align the key and label to the first line, and label the ready
     row with title and line count.
6. Update `docs/copy-card.md` (keys, reservation, order and usage),
   `docs/develop/plugin-apis.md` and both manifest versions. Run `npm run docs:gen`.

## Verification

- Require successful Rust round trips through `bob capture --dry-run --no-clip -f json`
  in a scratch vault. Compare final `preview_rows` to expected task blocks, allowing new
  birth fields. Cover mixed-case drawers, **Notes** with requirements and loose notes, a
  three-deep requirement chain, images, CRLF, tabs, spaces, closed and archived tasks.
  Exercise every table row, omission count and `raised`.
- Test title and last-bullet hazards including `@work`, `@@work`, `@work:foo`, `#fix`,
  `#unknown`, `%c`, `%t`, `$`, `s:3`, `z:1530`, `&`, `*`, `~`, `<`, `^id`, `!work:x`,
  `+2`, `-5`, `=3`. Require safe escapes for `Pay $` and `Call Bob @work`. Refuse lone
  `x`, bare `https://example.com`, stored `Fix \#agent` and duplicate drawer keys. Keep
  inline code literal. For random blocks require a refusal or one verified task with no
  blank line or agent request.
- Node tests cover adjacent tasks starting at line zero, unsaved and linked buffers,
  missing ID or API, schema errors, each dimmed reason, key collision, preview and
  notice. Test early `D`, click, `↵`, second `Cmd+Y`, `D` then `P`, all close keys and
  late replies after reopen. No copy without activation.
- Extend `scripts/obsidian-copy-card-e2e.cjs` to load Ledger Tools and the new `bob` in
  its isolated vault. Press `D` and verify the full clipboard including a drawer. Check
  that refusal leaves it unchanged. Inspect light and dark screenshots of short, long
  and dimmed drafts.

Run `sase tool run check` and `just docs-check` in bob-cli. In bob-plugins run `npm ci`,
`npm run build`, `npm test`, `npm run validate` and `npm run docs:check`. Hand slow
commands to `/sase_monitor`.

## Finish

1. Read drafts from a dozen real tasks with drawers or requirements without editing
   vault notes. Time the largest note, targeting under 50 ms warm on athena.
2. Land bob-cli first, then bob-plugins and run `bob plugins sync`. Leave the CLI
   version and changelog to `decisions:bob-cli-releases-ride-a-daily-train`.
3. Record the return with evidence before closing the bead. Tell Bryan to update Mac
   `bob` with `just install` (`decisions:mac-bob-comes-from-ci-builds`), press `Cmd+Y`
   then `D` on a task with a drawer and check the pasted preview.

Keep this to copying one task. No direct send, vault duplication, metadata variant or
grammar change.
