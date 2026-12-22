---
tier: epic
title: Save a new Snipstop snippet from the capture panel
goal: "In Bob Mac Capture, selecting a phrase and pressing Control-G, T, a trigger, and
  Return saves it as a Snipstop snippet that works on the next Tab. The chezmoi source
  is applied, committed, and pushed automatically, and nothing the card did not show is
  ever published.

  "
decisions:
  auto_push:
    ask:
      After a save commits, should it also push to the public dotfiles repo on its own?
    choices:
      guarded: Pushes by itself, but only when every waiting commit is snippets-only
      commit_only: Stops after the local commit; the receipt shows a Push button
    default: guarded
    why:
      Your other machines never get the snippet without a push, and SASE pushes to this
      repo too
    answer: guarded
  multiline_text:
    ask: Should the card accept snippet text with more than one line?
    default: true
    why:
      Global multiline snippets like cb and cbb already exist; the card says where Tab
      skips them
    answer: true
  empty_draft_after_save:
    ask: When the capture draft is empty, what should the panel do after a save?
    choices:
      stay_open: Shows the receipt over the idle agenda until you dismiss the panel
      hide: Closes the panel, so a held or failed publish is only visible in Settings
    default: stay_open
    why: A failed push is easy to miss if the panel is already gone
    answer: stay_open
  editor_command_n:
    ask: Should Command-N in the editor also open the card, beside Control-G, T?
    default: false
    why: The leader, the insert picker, and the Edit menu already cover it
    answer: false
  record_publish_policy:
    ask: Add a decision record saying what a snippet save is allowed to publish?
    memory:
      - decisions:snippet-saves-publish-only-the-catalog
    default: false
    answer: false
phases:
  - id: snipstop-edits
    title: Make snipstop add and edit safe for a GUI caller
    size: medium
    depends_on: []
    description:
      "snipstop-edits: in the snipstop repo, stop half-saves and hand-edit loss, make
      retries idempotent, keep an entry's other fields on edit, add literal text
      conversion, and return the facts the card shows as JSON."
  - id: snipstop-publish
    title: Add the guarded snipstop publish command
    size: medium
    depends_on:
      - snipstop-edits
    description:
      "snipstop-publish: in the snipstop repo, add an idempotent publish command that
      commits only the catalog file and pushes only when every waiting commit is
      snippets-only, reporting published, held, or nothing_to_do with a reason."
  - id: snipstop-rollout
    title: Install the new snipstop on athena, apollo, and the Mac
    size: small
    depends_on:
      - snipstop-publish
    expect_commit: false
    description:
      "snipstop-rollout: install the landed snipstop on each machine and verify it with
      read-only and dry-run commands. It only installs and checks, so it ends without a
      commit."
  - id: mac-authoring-core
    title: Capture-side snipstop client, card state, and verified refresh
    size: medium
    depends_on:
      - snipstop-publish
    description:
      "mac-authoring-core: in bob-mac-capture, add the snipstop write client, reply
      models, card state machine, scope and status rules, fixtures from the real binary,
      and a catalog refresh that proves a save is live. No visible UI."
  - id: mac-snippet-card
    title: The New snippet card, Control-G T, receipts, and publishing
    size: medium
    depends_on:
      - mac-authoring-core
    description:
      "mac-snippet-card: in bob-mac-capture, build the card and its keys, open it from
      Control-G T and the Edit menu, save, restore the editor exactly, publish in the
      background, and show the receipt."
  - id: mac-edit-and-picker
    title: Edit an existing snippet, create from the picker, docs, and acceptance
    size: medium
    depends_on:
      - mac-snippet-card
      - snipstop-rollout
    description:
      "mac-edit-and-picker: in bob-mac-capture, add Command-E editing, the picker's
      create row and Command-N, the Settings publish row, docs and images, and the Mac
      latency and acceptance checks."
proposed_by: bbugyi200.athena.research.bob-cli-13n.plan
proposed_with: claude/opus
decided_by: reviewer
decided_via: telegram
create_time: 2026-12-22 15:37:26
status: wip
---

- **PROMPT:**
  [prompts/202612/capture_new_snippet_card.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/capture_new_snippet_card.md)

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                                                                       | Why                                                                                                           |
| ------------ | ---------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| derives-from | [research:202612/capture_panel_snippet_authoring/capture_panel_snippet_authoring__final.md][1] | The report's recommended card, snipstop publish command, and requirement adjustments are this plan's baseline |

[1]:
  https://github.com/bobs-org/bob-cli--research/blob/HEAD/202612/capture_panel_snippet_authoring/capture_panel_snippet_authoring__final.md

<!-- sase:links:end -->

# Plan: Save a new Snipstop snippet from the capture panel

Sponsoring task bead: `bob-cli-13n`. Baseline report:
`research:202612/capture_panel_snippet_authoring/capture_panel_snippet_authoring__final.md`
(read from its registered snapshot `file:explicit:3f9230a62e92bc163602badf`). Bryan has
not reviewed that report; it was written during this swarm.

## The feature in one minute

Select "the capture panel" in a draft. Press `⌃G`, `T`, type `cpan`, press `↩`.

The card closes, the draft and selection are exactly as they were, and `cpan` expands on
the next Tab. A receipt then says the change was committed and pushed. If Git cannot
finish, the snippet still works and the receipt says what is waiting and why.

Work lands in two repositories, **snipstop** and **bob-mac-capture**. There is no
bob-cli code change. Phase agents open both through `/sase_repo` (`snipstop` is another
registered SASE project; `bob-mac-capture` is a linked repo) and read each repo's
`AGENTS.md` first.

Governing decisions:

- `decisions:mac-capture-is-a-thin-client`: Swift never parses or writes `snippets.yml`
  and never decides snippet syntax. snipstop does; Swift renders its answers.
- `decisions:capture-keystrokes-have-latency-budgets`: the card adds no work to any
  existing lane, and its own lanes are budgeted below.
- `decisions:obsidian-snippets-use-warm-snipstop-snapshots`: a failed refresh keeps the
  last good catalog.
- `decisions:q-and-ctrl-bracket-mirror-esc`: `⌃[` and `q` follow Esc, one layer at a
  time.
- `decisions:capture-sigils-say-where-what-how`: no `%snip` sigil. This is not a
  capture.

## Requirement changes from the original task

Adopted from the report:

1. **Commit and push**, not only commit. Other machines never see the snippet otherwise.
2. **Apply one file only.** Never `chezmoi update -a --force` from a key press.
3. **Add and edit.** A quarter of recent catalog changes were updates. Delete and rename
   stay out.
4. **No file picker.** There is one catalog. Snippets are global unless the text needs
   SASE.
5. **Save first, publish second.** The snippet is live before Git starts.
6. **The card says where the text goes**, because the dotfiles repo is public.
7. **snipstop is fixed first.** Its current failure modes would hit the card on day one.

## Where the code changed the report's design

I checked the report's claims against the repositories, throwaway homes, and the Mac,
which was online this time.

| Finding                                                                                                                                                                                                             | What this plan does                                                                                           |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| `add --force` replaces the whole entry: `q: { body: "%q:", direct_tab: true, description: "d" }` became `q: "new"`.                                                                                                 | Card edits use a new `edit --body`, which keeps every other field. The report's `add --force` is not used.    |
| A hand-edited deployed `snippets.yml` makes `chezmoi apply` prompt. With no terminal it fails after the source is already written: another half-save. The report's fix, `--force`, silently destroys the hand edit. | Check for hand edits **before writing** and refuse with a reason. Use `--force` only after that check passes. |
| A file that a pre-commit hook runs `git add` on **does** enter a `git commit --only` commit (tested). The report says it does not.                                                                                  | After committing, verify the commit touches only the catalog. If it does not, hold the push.                  |
| `#[name]` and `#{name}` have no escape, so some selected text cannot be stored literally. `$` can be escaped.                                                                                                       | Convert `$`, prove the result by expanding it, and otherwise block Return with a plain reason.                |
| `⌘E` already opens the event-note panel, in a branch that runs before the snippet picker's.                                                                                                                         | The card's key handling runs before those app-wide keys and owns every key while it is up.                    |
| `snipstop list --json` omits `scopes.sase` by default. The `--scope sase` export the app already knows how to load covers every trigger and alias in both scopes (261, including all 223 in the capture export).    | Collision checks use that warm snapshot. No new `list` call.                                                  |
| The export's `revision` is the SHA-256 of the deployed file, the same digest `add` returns.                                                                                                                         | "Is it live?" is an exact digest match, not a guess.                                                          |

These were open unknowns in the report and are now answered:

| Unknown                             | On the Mac                                                                                                              |
| ----------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| chezmoi location                    | `/opt/homebrew/bin/chezmoi`, v2.52.1. athena has v2.13.1, so both must work.                                            |
| Git hooks in the chezmoi clone      | `core.hooksPath` is unset, so the repo's hook does not run there.                                                       |
| Can the app authenticate to GitHub? | Yes. `git ls-remote` works with no SSH agent, no prompts, and no shared connection. A real push was not tried.          |
| App environment                     | The running app has a full `PATH` and `SSH_AUTH_SOCK`. A login launch may not, so the safe environment is still needed. |
| Installed snipstop                  | 0.1.0, from `cargo install --git … --rev be532a5`.                                                                      |

Two report questions are settled here because a plan can carry only five decisions.
Commit messages stay plain (`chore: Add snippet cpan`), matching history. An agent
installs the new snipstop on all three machines, the Mac included, over SSH.

## The card

### Layout

It sits in the snippet picker's slot with the same chrome: 520 pt wide,
`.regularMaterial`, 8 pt corners, the shared hairline and shadow. The draft stays
visible above it. **The height never changes**: the Text well is always three lines and
scrolls, and the status line is always reserved.

```text
Ready to save
╭────────────────────────────────────────────────────────────────╮
│ ⇥  New snippet                                         Global  │
│                                                                │
│ Trigger  [ cpan▏                  ]  also Cpan                 │
│ Text     [ the capture panel                                 ] │
│          [                                                   ] │
│          [                                                   ] │
│ ✓ cpan ⇥ the capture panel                                     │
│ ↩ save · ⌃S scope · esc cancel      publishes to bbugyi200/dotfiles
╰────────────────────────────────────────────────────────────────╯

Trigger already taken
│ ● cout already expands to "the command output below"           │
│ ⌘E edit cout · ⌃S scope · esc cancel                           │
```

- **Trigger** is monospaced. The quiet `also Cpan` chip teaches the capital alias.
- **Text** uses the editor font.
- **The status line** previews what snipstop will really insert. Fields are drawn as
  small amber capsules: `see ‹1› for context · 1 field`.
- **The footer lists only keys that do something now.** `⌘E edit cout` appears only on a
  collision, and `↩ save` disappears while Return is blocked.
- **The destination** (`publishes to bbugyi200/dotfiles`) comes from snipstop, not a
  hard-coded name. With `auto_push = commit_only` it reads `commits to …`. If the
  catalog already has other uncommitted edits, it turns amber and reads
  `will save, not publish`.

### Text is always template text

The Text field has one meaning. A `$1` in it is a field, whether typed or pasted.

A **selection** is literal, so it is converted once when the card opens: `pay $10`
appears as `pay \$10`, and the status line shows `pay $10`. Trailing newlines are
dropped. Only selections containing `$`, `\`, `#[`, or `#{` need the conversion call.
Focus starts in Trigger, so it finishes before anyone reaches Text. If Return beats it,
the save waits for it. If Text was already edited, the late reply is dropped and Return
stays blocked until the reason is shown.

### Status line

One sentence at a time, first match wins, always symbol plus words, never color alone.

| Situation                       | Sentence                                                                                            | Return                       |
| ------------------------------- | --------------------------------------------------------------------------------------------------- | ---------------------------- |
| snipstop too old or missing     | `Update snipstop to save snippets`                                                                  | Blocked                      |
| Saving                          | `Saving…`                                                                                           | Consumed                     |
| Save failed                     | snipstop's reason in plain words, for example `snippets.yml was edited by hand. Nothing was saved.` | Retries                      |
| Trigger empty                   | `Type a trigger`                                                                                    | Blocked                      |
| Bad characters                  | `Use letters, digits, and _`                                                                        | Blocked                      |
| Taken in this scope             | `cout already expands to "…"`                                                                       | Blocked; `⌘E` edits          |
| Capital alias clash             | `Fu is the capital form of fu`                                                                      | Blocked; `⌘E` edits `fu`     |
| Text empty                      | `Type or paste the text`                                                                            | Moves to Text                |
| Selection has `#[…]` or `#{…}`  | `#[fu] would insert another snippet. Edit the text to continue.`                                    | Blocked until Text is edited |
| Typed `#{…}` in Global          | `#{project} works only in SASE recipes · ⌃S`                                                        | Blocked                      |
| Text over 32 KB                 | `Too long for a snippet`                                                                            | Blocked                      |
| Same trigger in the other scope | `✓ bd also exists for SASE recipes, which keep their own`                                           | Saves                        |
| `#[name]` has no target         | `● There is no snippet called name`                                                                 | Saves                        |
| One-letter trigger              | `✓ Saves, but Tab skips one-letter triggers here`                                                   | Saves                        |
| More than one line              | `✓ Saves, but Tab works only in recipes and Obsidian`                                               | Saves                        |
| Text over 2 KB                  | `✓ Saves, but this is long for a snippet`                                                           | Saves                        |
| Ready                           | `✓ cpan ⇥ the capture panel`                                                                        | Saves                        |

> [!decision] multiline_text = no Shift-Return does nothing, a multi-line selection
> opens the card with `Snippets here must be one line`, and Return is blocked until Text
> is one line. The "more than one line" row above is dropped.

### Scope

The scope label reads `Global` or `SASE`. It starts as SASE only when the text contains
`#{…}`, `{{`, or `{%`, or when the card was opened inside a confirmed SASE recipe.
Everything else is Global, including multi-line text and prose holding `#research` or
`%m`. `⌃S` flips it, and an explicit flip is never overridden. Flipping to Global while
a `#{…}` remains is refused with the sentence above.

### Keys

| Key            | In Trigger                                | In Text     |
| -------------- | ----------------------------------------- | ----------- |
| Return         | Go to Text if it is empty, otherwise save | Save        |
| Shift-Return   | Consumed                                  | New line    |
| Tab, Shift-Tab | Other field                               | Other field |
| `⌃S`           | Flip scope                                | Flip scope  |
| `⌘E`           | Edit the snippet that is in the way       | Same        |
| Esc, `⌃[`      | Leave edit mode, then close               | Same        |
| `q`            | Types                                     | Types       |

- `q` closes the card only when focus is outside both fields.
- Every other capture shortcut is consumed while the card is up: `⌘↩`, `⌘M`, `⌘⇧E`,
  `⌘1`–`⌘5`, `⌘\`, `⌃C`, `⌃T`. Return in the card can never submit the draft, and
  neither can a held or repeated Return.
- Native text editing (`⌘Z`, `⌘V`, `⌘A`, arrows) works in both fields. While an input
  method has marked text, its keys pass through untouched.
- Closing restores the exact origin: editor caret or selection, or the picker with its
  query and row.
- Hiding the panel keeps the card and what was typed. This differs from the picker,
  which resets, because the card holds work.

### Ways in

1. **`⌃G T`**, and `⌃G ⌃T` for a Control key held a moment too long. The leader hint
   becomes `⌃G · U toggle line case · S insert snippet · T new snippet · esc cancel`.
2. **From `⌃G S`** (last phase): when nothing matches and the query is a legal trigger,
   the empty state becomes a row, `＋ New snippet "cpan"`. Return opens the card with
   the trigger filled and focus in Text. `⌘N` does the same at any time. The row never
   appears beside a real match, and it never saves directly.
3. **Edit → New Snippet…**, beside Insert Snippet….

> [!decision] editor_command_n = yes `⌘N` in the main editor opens the card exactly as
> `⌃G T` does, and the Edit menu item shows `⌘N`.

### Receipts

A receipt is its own footer line, below leader hints and refusals in priority. Success
fades after about four seconds or on the next keystroke. A held or failed publish stays
until it is dismissed, retried, or replaced, and Settings › Snippets keeps the last
result.

```text
⇥ cpan saved and ready to use
⇥ cpan saved, committed, and pushed
⇥ cpan saved. Not committed: snippets.yml has other edits (cout)   [Commit all edits]
⇥ cpan saved and committed. Not pushed: 3 other dotfiles commits are waiting   [Push all 4]
⇥ cpan saved and committed. Could not reach GitHub   [Retry]
```

Buttons that publish more than the card showed name what they include. That is the only
way anything else is ever pushed.

> [!decision] auto_push = commit_only Publishing runs `snipstop publish --no-push`. The
> receipt reads `⇥ cpan saved and committed` with a `[Push]` button, which runs the
> guarded push.

> [!decision] empty_draft_after_save = hide With an empty draft, the panel hides once
> the snippet is live. Publishing continues, and a held or failed result appears in
> Settings and on the next show.

## Phase: snipstop-edits

Repo: `snipstop`. Key files:
`crates/snipstop-core/src/{config,yaml_edit,catalog,export}.rs`,
`crates/snipstop/src/{app,cli,commands}.rs`, `crates/snipstop/tests/cli.rs`, `docs/`.

Keep the public `snipstop-core` API additive, since SASE links it. Add no key to
`snippets.yml`: every older consumer rejects unknown keys.

1. **Nothing is written until the apply can succeed.** In `MutationPlan::apply`, before
   the atomic write:
   - Resolve `chezmoi` from `PATH`, then `/opt/homebrew/bin`, `/usr/local/bin`,
     `~/.local/bin`, `~/.nix-profile/bin`. If none exists, fail with `chezmoi_missing`.
   - Compare the deployed file with the source. If they match, continue. If they differ,
     run `chezmoi status <target>`. A non-blank first column means a hand edit: fail
     with `target_edited` and name both files. A blank first column means the source is
     merely ahead, which is safe.
   - Then apply with `--force`, only that target, stdin closed, and a 10-second limit
     that kills the child. Finally confirm the deployed bytes equal the source.
2. **Retries finish the job.** If the source already holds the same trigger, scope, and
   entry, write nothing, apply if the deployed file differs, and return success with
   `"unchanged": true`.
3. **Edits keep other fields.** Add `snipstop edit <trigger> --body <TEXT|->` with
   `--scope`, `--dry-run`, and `--expected-digest`. It goes through the existing
   `spec.with_body` path and never opens an editor.
4. **Safer adds.**
   - `--scope global` means global for every verb. Today it writes a `scopes.global`
     section that nothing reads.
   - Refuse blank text (`empty_body`).
   - Refuse a trigger that takes over a generated capital alias, or whose own alias
     would collide with an existing trigger (`alias_conflict`), unless `--force`.
   - Warn, but save, when a `#[name]` has no target.
5. **Literal text.** One core function turns plain text into a template that expands to
   exactly that text. It escapes `$` and any backslashes directly before it, expands the
   result, and compares. It refuses `#[…]` and `#{…}` with `literal_call` and
   `literal_variable`, and any other mismatch with `literal_unrepresentable`. Expose it
   as `add --literal` and as a read-only `snipstop escape [TEXT|-]`, which the card
   needs before a trigger exists.
6. **Facts in JSON.** Replies to `add` and `edit`, dry or real, success or refusal,
   carry:

   ```json
   {
     "check": {
       "body": "pay \\$10",
       "text": "pay $10",
       "stops_utf16": [],
       "exit_utf16": 7,
       "field_count": 0,
       "capture": { "eligible": true, "reason": null, "direct_tab": true },
       "existing": [
         {
           "trigger": "cout",
           "canonical": "cout",
           "scope": "global",
           "via": "trigger",
           "body": "…",
           "text": "…"
         }
       ],
       "warnings": [{ "code": "missing_target", "detail": "name" }]
     },
     "state": {
       "source_saved": true,
       "chezmoi_applied": true,
       "apply_target": "…",
       "apply_error": null
     }
   }
   ```

   Give each refusal its own `error.kind` (`already_exists`, `alias_conflict`,
   `needs_variable`, `invalid_trigger`, `empty_body`, `target_edited`,
   `chezmoi_missing`, `apply_failed`, `conflict`). Keep today's exit codes.

7. **Capability marker.** `export --format json` gains a top-level `"authoring": 1`. It
   stays `schema_version: 1`; the Swift decoder and the Obsidian plugin both ignore
   unknown keys (checked). The app reads it from the export it already runs, so
   detecting an old snipstop costs nothing.
8. **Docs.** Regenerate `docs/cli-reference.md`; update the quickstart, syntax, scopes,
   and wire-contract pages.

**Done when** throwaway-home tests prove each of these: missing chezmoi writes nothing;
a hand-edited target loses nothing and writes nothing; a half-save from the old version
is completed by a retry; `edit --body` keeps `direct_tab`, `match`, `capitalize`, and
`description`; alias conflicts are caught in both directions; a table of literal strings
round-trips, including `$10`, `\$`, `C:\$HOME`, emoji, and `{{ x }}`. Also try the real
`chezmoi` in a throwaway home. `just check` and both CI platforms pass.

## Phase: snipstop-publish

Repo: `snipstop`. Same files plus a new `crates/snipstop-core/src/publish.rs`.

```text
snipstop publish [--expect TRIGGER]... [--all] [--no-push] [--dry-run] [--json]
```

**Commit step**

1. Find the repo that holds the catalog's write path. Take a lock in its Git directory
   so two saves never race.
2. Hold on a detached HEAD, or during a merge, rebase, or cherry-pick (`repo_busy`).
3. Work out what changed since `HEAD` by **replay**: apply the changed entries to
   `HEAD`'s text with snipstop's own editor. Only when the result equals the working
   file byte for byte are those entries the whole change.
   - With `--expect`, the changed entries must also be exactly the expected ones.
   - Without it, every changed entry counts, so `snipstop add x … && snipstop publish`
     works in a terminal.
   - Otherwise hold with `other_edits` and list the other triggers. `--all` commits the
     file as it is.
4. `git commit --only -- <catalog>` with `chore: Add snippet cpan` or
   `chore: Update snippet cpan`, chosen by whether `HEAD` has the entry. Never skip
   hooks, and leave other staged files staged.
5. Check that the new commit touches only the catalog. If a hook added files, hold with
   `hook_added_files`.

**Push step**

1. List the commits ahead of the upstream. If any touches another path, fetch once and
   recount, then hold with `other_commits` and the count. `--all` overrides this.
2. Push the current branch to its upstream. Never force.
3. If the remote is ahead and no tracked file is modified, rebase onto it and push once
   more. Any conflict runs `git rebase --abort` and holds. If tracked files are
   modified, hold with `remote_ahead`. Never autostash.
4. If the rebase changed the catalog, run the scoped apply again so those snippets work
   here too.

**Never hang, never prompt.** Set `GIT_TERMINAL_PROMPT=0`. Append `BatchMode=yes`, a
connect timeout, and `ControlMaster=no` to whatever SSH command is configured. The last
one matters on the Mac, whose SSH config shares connections: this command must not start
a background SSH process that outlives it. Limit each Git call and kill its process
group on timeout.

**Reply.** `status` is `published`, `held`, or `nothing_to_do`, with `reason`, a plain
`detail`, `destination` (`bbugyi200/dotfiles`), `commit`, `pushed`, `other_triggers`,
and `other_commit_count`. Exit 0 for published and nothing to do, 1 for held, 2 for
errors. `--dry-run` stays local and fast, because the card calls it on open. `--no-push`
stops after the commit and still reports `published`, with `pushed: false`. Running the
command again is always safe.

**Done when** throwaway-repo tests with a local bare remote cover: other files staged;
other catalog edits, including a comment-only change; unrelated commits waiting; remote
ahead with a clean and a modified tree; a rebase conflict that leaves the repo as it
was; a failing hook; a hook that adds a file; an unreachable remote; two runs at once;
and a backlog of snippet commits that clears by itself. `just check` and CI pass, and
the CLI reference and integrations page are updated.

## Phase: snipstop-rollout

Install the landed commit on athena, apollo, and the Mac with
`cargo install --locked --git https://github.com/bbugyi200/snipstop --rev <sha> snipstop`.
Read the `tailnet.md` memory note first. On the Mac, limit the build to two jobs.

On each machine check that `snipstop export --format json` reports `authoring`, that
`snipstop check --strict` gives the same result as before the install, and that
`snipstop publish --dry-run --json` names the right repo. On the Mac, repeat the dry run
under `env -i` with only `HOME` and a bare system `PATH`, to stand in for a login
launch.

**Do not save, commit, or push a test snippet in the real dotfiles repo.** It is public,
and commits there are permanent. If the Mac is offline, install on the others, record
the exact Mac command as a note on this phase's bead, and say so in the report.

## Phase: mac-authoring-core

Repo: `bob-mac-capture`. Mostly `Sources/CaptureCore`, so most tests run on Linux.

1. **Client.** Extend `SnipstopProcessClient` with `escape`, `check` (a dry run), `add`,
   `edit`, and `publish`. Send text on **stdin**, so it never appears in the process
   list and a leading `-` is not read as a flag. Decode JSON on non-zero exits too,
   since that is where refusals arrive. Limits: 5 s for checks, 15 s for saves, 90 s for
   publishing. Reuse one runner for exports and writes.
2. **Environment.** Build it from `BobEnvironmentBuilder`'s path list, plus
   `SSH_AUTH_SOCK`, `SNIPSTOP_CONFIG`, and `XDG_CONFIG_HOME` when set. Use it for
   exports too, so reads and writes always see the same catalog. Do not change what
   `bob` receives.
3. **Card state.** A pure value type in `CaptureCore` that owns fields, scope and its
   default, mode (create or edit), origin, status sentence, footer keys, and what Return
   does. The tables above are its test cases.
4. **Local checks per keystroke** use only warm snapshots: trigger characters, and
   collisions against the SASE-scope snapshot. The settled `check` adds everything else.
5. **Proof that a save is live.** `SnipstopCatalogStore` gains an awaitable refresh that
   succeeds when the loaded `revision` equals the save's digest and the entry is
   present. Today `refresh` returns nothing and drops calls made while one is running,
   so the awaitable form must queue behind it. On failure keep the last good catalog;
   the receipt then reads `saved, but this list has not refreshed`.
6. **Fixtures.** Add `Scripts/generate-snippet-authoring-fixtures.sh`, following the
   existing generators, to record replies from the real snipstop in a throwaway home.

**Done when** `just portable-check` passes, the macOS targets type-check on the Mac if
it is online, and `Scripts/macos-ci-check` then `--landed` pass through `/sase_monitor`.

## Phase: mac-snippet-card

Repo: `bob-mac-capture`. Follow `CaptureGapNoteCard` and its presentation-state object,
so the card's updates do not redraw the whole panel. Put new code in new files; the
panel model is already 32,000 lines.

1. **View.** The card as specified, with a fixed-height policy like
   `CaptureSnippetPickerHeightPolicy`. Trigger uses the shared single-line field. Text
   is a small `NSTextView` wrapper with smart quotes, dashes, and substitutions off.
2. **Routing.** Add the card to the router context and handle it **before** the app-wide
   `⌘E`, `⌘⇧E`, and `⌘M` branches. Bind `t` in `editorLeaderBindings`, and accept
   Control-held `t` there; today any Control-modified second key is rejected. Add the
   card to every place that treats `isSnippetPickerPresented` as a modal gate (about 34
   references).
3. **Opening** uses the same guards as `openSnippetPicker()`. It captures the selection,
   requests the SASE-scope snapshot, and starts the publish dry run for the destination
   label. Keys typed right after `T` must reach Trigger and never the draft.
4. **Saving.** Return locks the fields, runs `add`, waits for the live check, closes the
   card, restores the origin, then publishes. The save relies on snipstop's answer,
   never on the preview: if the trigger was taken meanwhile, the card stays open and
   shows the collision. Any failure keeps every typed character.
5. **Publishing** runs one at a time. Saves made during a publish join the next one, and
   triggers still unpublished in this session are passed again as `--expect`. Quitting
   the app mid-publish is safe, because the command is repeatable.
6. **Receipts and menu item**, as specified. VoiceOver reads title, trigger, scope,
   text, and status, and announces receipts.
7. **Signposts:** `snippet-card-open`, `snippet-card-check`, `snippet-card-save`,
   `snippet-publish`. None may carry trigger names or text.

**Latency**, per `decisions:capture-keystrokes-have-latency-budgets`:

| Lane                        | Budget (Mac p95)                                |
| --------------------------- | ----------------------------------------------- |
| Card open                   | 100 ms, aiming for 16 ms from warm data         |
| Typing in the card          | 16 ms, with no process started                  |
| Settled check               | One at a time, latest wins; never blocks typing |
| Save                        | Off the keystroke lanes                         |
| Every existing capture lane | No added work                                   |

**Done when** hosted tests cover every key in the table, focus and exact selection
restore, IME, held Return, failed saves, hide and re-show, and late replies. A
design-test suite renders light, dark, and increased-contrast images of: empty, ready,
field preview, collision, saving, failure, and each receipt. **Open those images from
the CI artifact and judge them** against the picker: aligned baselines, no clipping, and
identical height in every state. CI passes as in the previous phase.

## Phase: mac-edit-and-picker

Repo: `bob-mac-capture`.

1. **Editing.** On a collision, `⌘E` loads the existing template into Text, titles the
   card `Edit snippet`, and locks Trigger. For an alias it edits the canonical entry.
   Return runs `edit --body - --expected-digest <digest from the check>`. If the file
   changed meanwhile, nothing is written and the card says so. Esc returns to the
   new-snippet form with the original trigger and text intact; a second Esc closes.
2. **Picker.** Add the `＋ New snippet "…"` row and `⌘N`. After a save from the picker,
   it returns with the query kept and the new row selected, so Return inserts it.
3. **Settings › Snippets.** Add one row with the last publish result, and the same
   button its receipt offers.
4. **Docs.** Update `docs/capture-panel.md`, `keyboard.md`, `settings.md`,
   `diagnostics.md`, and `protocol.md`, with light and dark card images from CI. Run
   `just docs-check`.
5. **Mac checks.** Run `Scripts/capture-perf-report` for the new signposts and for
   `snippet-picker-open`, `snippet-catalog-refresh`, and `keystroke-to-paint`, before
   and after. A missed budget or a regression over 20% blocks landing. If no Mac app
   session is available, say the numbers are owed rather than substituting Linux ones.

> [!decision] record_publish_policy Only when this is on: follow `/sase_memory_write` in
> bob-cli to add `sase/memory/decisions/snippet-saves-publish-only-the-catalog.md`,
> stating the rule (a save pushes only when every waiting commit is snippets-only;
> anything more needs a click that names it), its cost, and what would reopen it. Link
> the thin-client record, run `sase memory init`, and regenerate the decisions docs
> page.

**Done when** CI and docs checks pass and the acceptance steps below have been run in a
throwaway home and repo.

## Acceptance

Bryan updates the app with his usual install, then:

1. Select a phrase, `⌃G T`, type an unused trigger, Return. The draft and selection are
   unchanged, the trigger expands on Tab, and GitHub has one new commit touching only
   `snippets.yml`.
2. Turn Wi-Fi off and save another. It works at once, and the receipt offers Retry. The
   next save with Wi-Fi on pushes both.
3. Type a trigger that exists. Return does nothing, the card shows what it expands to,
   and `⌘E` edits it without losing its other settings.
4. Type a missing trigger in `⌃G S`, press Return, add text, Return, Return. The new
   snippet is inserted.

The first real publish is Bryan's own first save. No agent pushes a test snippet.

## Out of scope

Delete and rename, descriptions and other per-snippet options, trigger suggestions, an
undo window before publishing, a capture-only scope, an Obsidian or terminal authoring
screen, a global hotkey, and moving SASE's own snippet commit flow onto
`snipstop publish`.
