---
tier: epic
title: Capture panel Command-Shift-Return copies new tasks' text
goal: 'Command-Shift-Return in the capture panel captures the draft like Return, refuses
  drafts that create no task, and then copies each new task''s text, rendered by bob
  from Bryan''s configured capture.copy_template, to the clipboard.

  '
phases:
- id: bob-copy-text
  title: bob capture -y/--copy-text contract and Bryan's config key
  depends_on: []
  size: medium
  description: 'bob-copy-text: add capture.copy_template (Copy card grammar), the
    -y/--copy-text flag that refuses task-less drafts before writing and returns per-task
    rendered text in copy_text, docs, tests, bench evidence, and Bryan''s chezmoi
    config key.'
- id: mac-copy-key
  title: Bob Mac Capture binds Command-Shift-Return to submit and copy
  depends_on:
  - bob-copy-text
  size: medium
  description: 'mac-copy-key: route Command-Shift-Return to a capability-gated submit
    with copy intent that survives choice cards, then write bob''s copy_text strings
    to the pasteboard, with docs, tests, and macOS CI.'
decisions:
  multi_copy:
    ask: When one Command-Shift-Return captures several tasks, should each task's
      text get its own clipboard entry?
    choices:
      history: One clipboard entry per task, spaced so Alfred history keeps each one
      joined: One clipboard entry holding every task's text, separated by blank lines
    default: history
    why: Bryan reads counted history via Alfred; one entry per task starts one agent
      prompt each
    answer: history
  missing_block_id:
    ask: When the template uses {block_id} and a new task has no block ID, should
      bob refuse the capture?
    choices:
      refuse: Refuse before writing, naming the task and a free suggested ID to type
        (`@route^id`)
      mint: Write the first free suggested ID onto the new task and copy it, without
        asking
    default: refuse
    why: Bryan's task ^fix-id-auto-ctrl-shift-b asks to be prompted, not given auto-added
      IDs
    answer: refuse
proposed_by: bbugyi200.apollo.i5
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-08 11:02:11
status: done
bead_id: bob-cli-vy
---

- **PROMPT:** [prompts/202612/capture_copy_task_text.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/capture_copy_task_text.md)
- **BEAD:** [bob-cli-vy](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-vy/README.md)

# Capture panel: Command-Shift-Return captures, then copies each new task's text

## Goal

Vault task `^cmd-shift-enter-copy-cap-key` in `~/bob/bob.md` asks for a capture-panel
key, `Command-Shift-Return`, that:

1. submits the draft exactly like Return does;
2. is valid only when the draft creates at least one task;
3. after the capture succeeds, puts a configurable text for each new task on the
   clipboard.

Bryan's configuration sets the text. For example,
`the ^{block_id} task in the {path} file` copies
`the ^cmd-shift-enter-copy-cap-key task in the ~/bob/bob.md file`. Bryan uses that text
to start agent prompts.

## Governing decisions

- `decisions:mac-capture-is-a-thin-client`. bob decides which items create tasks, where
  each one lands, and what its rendered text is. The Mac app never parses the draft,
  task lines, or the template. It sends one flag, then copies the strings bob returns.
  The feature ships in bob-cli first, and the Mac decodes the new fields with
  `decodeIfPresent`.
- `decisions:capture-keystrokes-have-latency-budgets`. No keystroke lane changes. On the
  `capture --dry-run` preview lane, the only change is one constant additive JSON field
  (`copy_text.supported`), with no config read. The config read and the template render
  run only on `bob capture -y` (the submit lane). Phase 1 records the bench before and
  after.
- `decisions:capture-type-expansion-types-the-lead`. Command-Shift-Return is a modified
  Command-Return, so it stays consumed (`typeExpansionTab`) while an untouched type lead
  is armed, just as Command-Return is.
- `decisions:bob-cli-releases-ride-a-daily-train`. Do not edit the `Cargo.toml` version
  or `CHANGELOG.md`. The JSON and CLI additions are additive, so the commits are
  `feat(...)` without `!`.

## Prior art to reuse

The Obsidian Copy card (`docs/reference/plugins/copy-card.md`, which comes from
bob-plugins `docs/copy-card.md`) already defines `copy.templates` in
`~/.config/bob/config.yml`. Bryan's `Task ref` entry there is exactly this text. This
epic reuses that card's **template grammar and variable vocabulary** without changing
it:

- `{name}` substitutes one `[a-z_]+` variable.
- `{{` and `}}` are literal braces.
- Values are inserted in one pass and never re-scanned.
- Unknown variables get a `did you mean …?` hint.
- An unbalanced brace reports `unmatched { at column N`.
- The variables are `{path}` (`~/…` at a real home boundary, otherwise absolute),
  `{absolute_path}`, `{file_name}`, `{note_name}`, and `{block_id}` (bare, so the
  template writes `^{block_id}`).

The capture key gets its own config key, `capture.copy_template`, so it can differ from
the Copy card's rows. The `copy.templates` row in `docs/reference/configuration.md`
still says "the CLI ignores it", and that stays true.

## Phases

### Phase `bob-copy-text`: bob-cli contract for `bob capture -y/--copy-text`, plus Bryan's config key

- **Repos:** bob-cli (this project) and the linked `chezmoi` repo (open it with
  `/sase_repo`).

**Config.** Add `capture.copy_template` to `src/native/config/capture.rs`. It is a
string in the Copy card grammar. Load it independently of `max_saved_templates`,
`clipboard_history`, and `type_leads`, so a bad value in one key never changes how the
others load. A missing or null value means unset. Report an invalid value only when `-y`
asks for it (see the refusals below). Document it in `docs/reference/configuration.md`
beside the other `capture.*` rows.

**Template engine.** Add a small Rust renderer with that exact grammar and the same
error wording. Unit-test escapes, the one-pass insertion, unknown-variable hints,
unmatched braces, and an empty template. `{path}` reuses the existing `~` helper
(`src/native/completion/report.rs` `tilde`), but only at a real home-directory boundary.

**Flag.** Add `-y, --copy-text` to `bob capture` in `src/native/capture/cli.rs`:

- Keep the args alphabetical.
- Add it to `capture_flag_guard::capture_spec`: `copy-text` goes in `longs`, and `y`
  goes in `short_flags`.
- Write help that states the contract in one paragraph. Follow `cli_rules.md`.
- Run `just docs-gen`.

With `-y`, after planning and every existing refusal but **before any write**, run these
steps in order. Dry runs run them too, and their JSON stays identical to a real run's
except for `dry_run`.

1. **Unset template.** Refuse with code `copy_template_unset`. The message names
   `capture.copy_template` and the config path.
2. **Invalid template.** Refuse with code `copy_template_invalid` and the grammar error.
3. **Collect new tasks.** Collect one entry per capture item that creates a new task
   line, in draft order. This covers at least kind `task`, kind `pomodoro_task`, the
   `^prj` task of a new `project_note`, and a `<` merge-in's newly created target.
   Confirm the full set against the planner rather than a kind allow-list where you can.
   Authored child bullets never get their own entry. Items that only touch existing
   tasks or Pomodoros contribute nothing, so a mixed draft copies only its new tasks.
4. **No new tasks.** If no item created a task, refuse with code `copy_needs_task`. The
   message names the reason: copying task text needs a draft that creates a task.
5. **Locate each task.** Use the task's **final** location after the whole batch. That
   means the destination after inbox-route answers and `routed_landings`, and the new
   note for a project note. Resolve it the way `src/native/capture/open_notes.rs` does,
   and never use per-item line numbers.
6. **Render** the template once per entry.
7. **Missing block ID.** If the template uses `{block_id}` and an entry has no block ID:

> [!decision] missing_block_id = refuse Refuse with code `copy_needs_block_id`. Name the
> task. Suggest a free ID in its destination note, reusing the existing
> `block_id_suggestions` helper, as a rewrite such as `@mac_inbox^call-the-bank`.
> Nothing is written.

> [!decision] missing_block_id = mint Append the first free suggested ID to that new
> task line as `^id`. The task line, `preview_rows`, `open_notes`, and `task_blocks` all
> show it. Then render normally. A task that already has an ID never changes.

**JSON.** Add a batch-level additive `copy_text` object to `bob capture -f json`:

- Every success, including runs without `-y`, carries
  `"copy_text": {"supported": true}`. This is the Mac's positive capability proof and is
  cheap: it is a constant and reads no config.
- With `-y`, the object also carries:
  - `template`: the configured string;
  - `texts`: an ordered array of `{item, text, relative_path, block_id?}`, where `item`
    is the index into `captures[]`.

Document this in `docs/capture.md`, in the field list under "Input, stdin, and JSON
output" and in a new subsection "Copying new tasks' text with `--copy-text`". Update
`docs/reference/json-outputs.md` if capture fields are listed there.

**Human output.** With `-y`, print one line per text after the summary, for example
`⧉ the ^foo task in the ~/bob/bob.md file`. bob itself never writes the system
clipboard; clients do.

**Tests** (CLI tests under `tests/cli/capture/`, following that directory's patterns):

- a single routed task with `^id`, checking both the JSON text and the human line;
- a bulk draft that mixes a task with a Pomodoro operator, where only the task is
  copied;
- a draft with no task, which gets `copy_needs_task` and writes nothing on disk;
- an unset template and an invalid template, each refusing and writing nothing;
- a missing block ID, following the chosen branch;
- an inbox-routed task, whose text names the routed destination;
- a project note, which uses `^prj` and the new note's path;
- a `%t` template bulk, which produces one text per row in order;
- dry-run JSON matching real-run JSON;
- `copy_text.supported` present on a run without `-y`;
- the flag guard accepting `-y` and `--copy-text` and still rejecting unknown flags.

**Latency evidence.** Run `scripts/dev/bench_capture` for the dry-run preview lane
before and after the change, following `docs/develop/capture-performance.md`, and put
the numbers in the commit message. Expect no measurable change. A regression above 20%
blocks landing.

**Bryan's config.** In the linked chezmoi repo, add this under the existing `capture:`
block of `home/dot_config/bob/config.yml`:

```yaml
copy_template: "the ^{block_id} task in the {path} file"
```

Give it a short comment in the file's style: the Command-Shift-Return capture key copies
this per new task, it uses the same grammar as `copy.templates`, and older bob builds
ignore it.

**Gates.** Run `just docs-check` and the repo's usual Rust gates (format, clippy,
tests).

### Phase `mac-copy-key`: Bob Mac Capture binds Command-Shift-Return to submit and copy

- **Repo:** the linked `bob-mac-capture` repo (open it with `/sase_repo`). Read its
  `AGENTS.md` first.

**Key routing.** Update `Sources/BobMacCapture/CaptureKeyCommandRouter.swift`. The rule
applies to exact Command-Shift-Return after `strippedReturnModifiers`, on both Return
and keypad Enter. Today that chord falls into the `keys.contains(.command)` branch and
acts as Command-Return (submit and open). It becomes:

- **Editor.** Follow the type-expansion lead/grace rule exactly as Command-Return does
  (`typeExpansionTab`). Otherwise, if a completion row is selected, accept it and then
  submit with copy. Otherwise, submit with copy.
- **Pickers.** With a selected row, accept the row, then submit with copy. With no row,
  submit with copy. Note Go To (`//`) consumes the key, because it never captures.
- **Record card, task-ID prompt, and Pomodoro-name prompt.** Consume the key, matching
  Command-Return's consume rows. Records never create tasks.
- Command-Return, Control-Return, Shift-Return, and Option-Return behave exactly as
  before.

**Copy intent.** Carry a copy intent beside `openAfterCapture` through every path a
submit can take:

- `submit`, `submitAfterTypeAheadReplay`, and the held, deferred-rewrite, and
  current-analysis waits;
- `dispatchCapture` and `CaptureInboxRouteSubmitContext`;
- the move-choice, pull-in-choice, inbox-route, and mail-close contexts and their
  confirms.

This way the intent survives every choice card and re-submit. Use defaulted parameters
or a small value type so existing call sites and tests stay unchanged. One press means
either open or copy, never both. Escape, discard, a draft edit, or a failure clears the
intent.

**Process client.** `BobProcessClient.capture` gains a copy flag that appends
`--copy-text` before `--`. Guard it with a **positive capability gate**: send the flag
only after this executable proved `copy_text.supported`, through a preview or the
remembered per-identity capability, following the existing gates in that file. Without
that proof, do not submit. Show an inline, actionable error such as
`Update bob to copy task text with ⌘⇧↩` and keep the draft. Decode `copy_text` with
`decodeIfPresent` in `Sources/CaptureCore/CaptureModels.swift`.

**Refusals.** `copy_needs_task`, `copy_needs_block_id`, `copy_template_unset`, and
`copy_template_invalid` are ordinary capture failures. They show bob's message with the
draft retained. Swift never pre-decides whether a draft creates tasks.

**After success.** `completeSubmit` keeps today's behavior: status, notification,
dismiss, and no Obsidian open. It then copies `copy_text.texts`, writing only bob's
strings.

> [!decision] multi_copy = history Write one plain-string pasteboard entry per text, in
> **reverse** draft order. The live clipboard then holds the first task, and
> newest-first history (Alfred, and bob's `%c<N>`) lists the tasks top-down in draft
> order. Space the writes by one named interval constant of about 1 s, so the history
> manager's poll sees each entry. A single text is written immediately. Never mark
> entries transient or concealed.
>
> Cancel the remaining writes in two cases. First, when the pasteboard `changeCount`
> differs from the value after the app's last write, meaning the user copied something
> meanwhile. Second, when a newer copy capture starts its own sequence.

> [!decision] multi_copy = joined Write one pasteboard entry: the texts in draft order,
> joined by a blank line. A single text is written as-is.

Inject the pasteboard writer and the scheduler so tests run without the real pasteboard
or sleeps. The status line and the success notification say what was copied:
`Copied <text>` for one task, `Copied N task texts` for several. If a success carries no
texts, which a current bob should never return, post `Captured, but nothing was copied`.

**Docs.**

- `docs/keyboard.md`: add a Command-Shift-Return row to the editor, picker, and prompt
  table.
- `docs/capture-panel.md`: add a short paragraph.
- `docs/protocol.md`: add the `--copy-text` capability gate and the `copy_text` fields.

Run `just docs-check`. These pages mount into bob-cli's site, so keep their links
working.

**Tests.**

- _Router:_ the editor, a selected completion, a picker with and without a row, Note Go
  To, the record card, both prompts, type-expansion lead and grace, keypad Enter, and an
  unchanged Command-Return.
- _Model:_ the intent survives the inbox-route and move-choice cards; the capability
  gate refuses without submitting; pasteboard writes follow the decision, including
  order, spacing, and both cancellation cases; failure and refusal never copy;
  Control-Return still opens and never copies.
- _Process client:_ the argument test confirms `--copy-text` comes before `--` only when
  gated.

**Verification (from `AGENTS.md`).**

1. Format only the lines you change, per `.swift-format`.
2. Run `just portable-check` on a host with Swift.
3. Compile a scratch rsync copy on the mac (best effort) with `bundle.sh` and
   `just typecheck-tests`, then delete the copy. Never use Bryan's checkout or
   `just install`.
4. Run `Scripts/macos-ci-check` before landing.
5. After the push, watch the exact-SHA macOS run to green with `/sase_monitor`.

If the mac is offline, say so in the report. Never close this phase with an unverified
macOS build.

## Out of scope

- A footer chip for the new key.
- A Mac Settings control. The text lives in bob's config.
- Copying from the Refs panel.
- Closing the vault task. Bryan closes `^cmd-shift-enter-copy-cap-key` after he tries
  the installed app with the released bob.
