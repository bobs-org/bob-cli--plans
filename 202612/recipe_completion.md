---
tier: epic
title:
  Make SASE completion appear, hold still and accept correctly in Obsidian and Capture
goal:
  Typing a letter after `#`, or typing `%`, inside a SASE recipe reliably shows the
  right sase lsp rows in both Obsidian and the Bob Mac Capture panel, including after
  `%m:<model>` on the same line and for input typed during startup. The menu stays
  steady while narrowing, skips prose fallbacks, applies only current edits, and leaves
  Return available on finished text.
phases:
  - id: server-context
    title: Fix sase-core completion after a directive value and quiet recipe prose
    size: small
    depends_on: []
    description:
      "server-context: In gh:sase-org/sase-core, stop a colon directive from claiming
      the caret after its value ends, apply the existing directive left-boundary rule to
      completion, and return no file-history or snippet rows for automatic requests in
      bob_block recipe documents. Cover both client URI forms."
  - id: obsidian-engine
    title: Implement the shared completion contract in the Bob SASE plugin
    size: medium
    depends_on: []
    description:
      "obsidian-engine: In bob-plugins, separate the completion session from requests
      and key ownership. Implement the shared fixture, stable popup, safe acceptance,
      startup and rebind handling, and opt-in server checks."
  - id: obsidian-menu
    title: Redesign and verify the Obsidian recipe menu
    size: medium
    depends_on:
      - obsidian-engine
    description:
      "obsidian-menu: In bob-plugins, style and bound the list, pin help and hints, and
      verify real editor typing, key routing and light and dark rendering. Diagnose the
      existing real Obsidian startup timeout first."
  - id: obsidian-blocks
    title: Open new task recipes ready to type
    size: small
    depends_on:
      - obsidian-menu
    description:
      "obsidian-blocks: In bob-plugins, handle Enter on a verified new task recipe
      opener. Test native pairing, Vim, indentation, undo and the first typed completion
      in the editor harness from obsidian-menu."
  - id: mac-core
    title: Make CaptureCore completion decisions and edits reliable
    size: medium
    depends_on: []
    description:
      "mac-core: In bob-mac-capture, add the shared fixture and pure decisions, edit
      validation, ranking, row presentation data and request context. Extend the
      portable opt-in session tests and capture the Mac baseline."
  - id: mac-completion
    title: Connect Capture panel typing, key routing and menu to CaptureCore
    size: medium
    depends_on:
      - mac-core
    description:
      "mac-completion: In bob-mac-capture, track recipe keystrokes, sync and accept
      against current snapshots, implement startup and the pinned menu, verify real
      panel routing in hosted tests and measure the menu on Mac."
  - id: acceptance
    title: Prove both surfaces against the fixed server and reconcile docs
    size: small
    depends_on:
      - server-context
      - obsidian-blocks
      - mac-completion
    description:
      "acceptance: Run both opt-in suites against landed sase-core, compare fixtures
      byte for byte, report latency before and after, reconcile bob-cli docs, apply the
      optional decision record and list the remaining installation steps."
decisions:
  warm_start:
    ask: When should each app start the SASE server?
    choices:
      idle:
        Start after launch settles to reduce the first wait (about 17 MB per server on
        athena)
      first_recipe:
        Start on the first recipe as today, with a cold wait of about 2 to 4 seconds
    default: idle
    why: Starting early avoids most first-use delays for the cost of an idle server
    answer: idle
  record_contract:
    ask: Add a decisions record for the completion contract both clients follow?
    default: false
    memory:
      - decisions
    answer: true
proposed_by: bbugyi200.athena.bob-cli-133--review
proposed_with: codex/gpt-6.3-astra
parent_bead: bob-cli-133
decided_by: reviewer
decided_via: tui
create_time: 2026-12-22 12:06:45
status: wip
---

- **PROMPT:**
  [prompts/202612/recipe_completion.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/recipe_completion.md)

# Make SASE completion appear, hold still and accept correctly

## What needs repair

LSP completion for recipes already shipped in both places around 2026-12-20 through the
`bob-sase` Obsidian plugin and `SaseLspStore` in Bob Mac Capture, both backed by the
resident `sase lsp` server. The request (`bob-cli-133`) asks for something that should
already work. Planning probed the installed server on athena and simulated the Mac
filter on those replies. The other client findings below come from code inspection.
Planning did not verify these interactions in either running app.

| #   | Defect                                                                                                                                                         | Where     | Evidence (2026-12-22, `sase-macro-lsp` 0.46.14)                                                                               |
| --- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------- | ----------------------------------------------------------------------------------------------------------------------------- |
| 1   | After `%m:<model> ` on a line, `#`, `#p` and `/` return **0 rows**. Without it, `#p` returns 10 and `#` returns 117.                                           | sase-core | Probed live. This affects the common one-line form `[+project] %m:<model> #macro`.                                            |
| 2   | The filter hides all 95 rows for `%m:`, all 7 for `%effort:` and all 24 for `#gh:`.                                                                            | Mac       | `SaseCompletion.matches` compares the whole token (`%m:o`) with the label `opus`. Emulated on live replies.                   |
| 3   | A pending first request or a nonempty reply filtered to zero rows can swallow Return.                                                                          | Mac       | `sessionOpen` makes the menu visible with index 0 even when `acceptSelected` fails. A truly empty reply already dismisses it. |
| 4   | Completion misses typing before readiness. Cold startup took 2.3 s on athena. An earlier plan reports about 3.5 s on Mac.                                      | Obsidian  | `update()` returns when `!client.ready`, and nothing asks again on ready.                                                     |
| 5   | If the `#` job has already ended without rows, typing `p` does not ask again.                                                                                  | Obsidian  | Only a trigger character or an open job starts a request.                                                                     |
| 6   | The popup disappears on each edit. Tab in the gap can reach other handlers.                                                                                    | Obsidian  | `popup.update` clears on edits or selection changes, and `start()` also dismisses.                                            |
| 7   | Accepting while a newer request is pending can splice an older range.                                                                                          | Mac       | `acceptSelected` checks neither the pending sequence nor the draft the payload came from.                                     |
| 8   | For `note:`, `a,`, `fix (`, `x=` and `wow!` the server returns 205 file-history rows. For `50%` it returns 56 directives. A visible selection can take Return. | Server    | Probed live.                                                                                                                  |
| 9   | A space typed while a menu is open asks again.                                                                                                                 | Mac       | `shouldRequest` accepts every open session. A live probe of a macro followed by a space returned 205 files.                   |
| 10  | A caret move or re-analysis next to a trigger token can open the menu.                                                                                         | Mac       | `applyParse` calls `considerSaseCompletion` for a current recipe parse without checking what caused it.                       |
| 11  | A new block has no completion until its closing fence is typed.                                                                                                | Obsidian  | `taskSaseFences` skips spans with `closeIndex === null`.                                                                      |

In a scratch copy, a guard for defect 1 restored the missing server results. All 667
selected `sase_core` tests and 207 `sase_macro_lsp` tests passed in that trial. The full
check and both editor integrations remain to be verified.

Keep one resident local server per app with full-text sync. The warm server took about 2
ms per completion on athena. Measure editor latency separately.

## Governing decisions

Read the governing records with `sase memory read decisions:<keyword> -r "<why>"` before
changing code. Use `-p sase` for the global install record.

- Under `decisions:mac-capture-is-a-thin-client` Swift uses Bob's payload spans and the
  server's capabilities and edits. The quiet bare `#` is a display rule.
- `decisions:capture-keystrokes-have-latency-budgets` requires Mac menu p95 ≤ 50 ms, one
  request in flight per lane, holding valid rows through refresh and measurements before
  and after.
- Under `decisions:task-owned-sase-blocks` Obsidian assists one direct, closed,
  task-owned recipe. The payload stays opaque to Bob.
- `decisions:capture-edits-sase-blocks` and `decisions:machine-owns-agent-request`
  govern the `%sase:` tail, child fence and `@machine` opener. Keep their meanings.
- Under `decisions:q-and-ctrl-bracket-mirror-esc`, Ctrl+[ mirrors Escape and `q` remains
  text while editing.
- `decisions:obsidian-snippets-use-warm-snipstop-snapshots` governs Tab precedence.
  Preserve active snippet fields, ledger bindings and Bob Snippets when completion
  yields.
- Under sase `decisions:global-install-is-human-only` agents leave global installs to
  the user.

## The shared completion contract

Both clients implement these ten rules inside a focused, editable recipe payload with
one collapsed caret. The token is the non-whitespace run before the caret on that
payload line. A trigger is a character in the negotiated `triggerCharacters`. Keep
request state, visible selectable rows and permission to edit separate.

1. **Typing opens it.** A typed non-whitespace edit requests completion when the
   resulting token contains a trigger, even after a missing or empty earlier reply. A
   deletion may refresh an active session under the same condition. Paste, undo, redo,
   composition, caret motion, restore, preload, programmatic edits and unrelated
   analysis never initiate completion. Distinguish selection echoes of typing from a
   real move. Only the latest eligible edit survives coalescing.
2. **A bare `#` waits, `%` opens immediately.** Prefetch for a token equal to `#`,
   silently. Cache its reply only for that token. On `#p` always request fresh rows.
   Show matching cached rows if available while the new request runs. Backspace to `#`
   hides the menu. Other triggers show eligible rows as soon as available.
3. **Ctrl+Space asks explicitly**, even at a bare `#` or on an empty payload line.
   Respect host priorities such as the Capture machine picker and marked text.
4. **Requests say why.** Send `triggerKind: 2` and the last trigger in the token for
   automatic requests, including continued typing and deletion. Use `triggerKind: 1`
   without `triggerCharacter` for Ctrl+Space. A request is no guarantee of rows.
5. **Keep the list steady.** Reuse rows only across contiguous edits in the same token
   and document binding. Narrow for display from each row's mapped edit start to the
   live caret, using a case-insensitive prefix of `filterText` or label after ignoring a
   leading sigil on either side. Never reuse old edits. Hide when no rows match. After
   basic edit safety checks, fresh rows are authoritative. Keep server ranking by
   `sortText`, else label, with ties in reply order. Preserve an explicit selection if
   it survives. Otherwise prefer an exact match, then the surviving selection, server
   preselection, then the first row.
6. **Accept only the chosen row.** Tab, an accepting Return or a click with visible rows
   must target that row, never its list index. Accept only from a current reply for the
   same session, server, document binding, version, text and caret. If waiting for
   parse, sync or reply, consume the key once and wait at most 250 ms total. Ignore
   superseded replies. On the current reply match uniquely by label, kind, detail and
   insertion template, excluding moving offsets. If missing, ambiguous, failed or timed
   out, leave text untouched. Never substitute another row or submit. A new edit, user
   selection change, dismissal, blur, hide, rebind or restart cancels the wait. Recheck
   before applying, including after any resolve. Execute an attached command only after
   a successful edit.
7. **Decide Return at keydown.** No visible rows means completion yields Return, Tab and
   navigation immediately, including before the first reply. Retire pending requests on
   submit so late results cannot appear over a submitted draft. With rows, compare the
   selected insertion with the **live text it would replace**, case-sensitively, using
   the existing snippet expansion and ignoring one optional terminal space. Empty stops
   add no text. A required colon, parentheses, nonempty default, changed suffix or
   additional edit still needs acceptance. For held rows project the range through the
   same-token edit for this comparison only. When equal, dismiss and let the original
   Return through synchronously, even during refresh. Obsidian handles Enter normally
   and Capture takes its regular submit path. Tab still accepts. Otherwise Return
   accepts under rule 6. Never replay a consumed key as a newline or a plain submit when
   a reply arrives. Only an explicit Mac accept-and-submit chord may submit after
   successful acceptance.
8. **Escape means it.** Escape and Ctrl+[ dismiss visible rows and silence that mapped
   token until the caret leaves it, it is removed, or Ctrl+Space overrides. A hidden
   request also cancels on Escape, without stealing the host's Escape (including Vim
   mode changes and panel close). A late reply cannot reopen it.
9. **Whitespace closes it.** Typing whitespace ends the session and sends no completion
   request. A new token starts fresh. Keep document sync and existing on-type formatting
   independent.
10. **A cold server catches up.** Remember the latest eligible input and its exact
    editor snapshot even before capabilities or a document exist. On readiness, after
    sync, rerun the decision with the negotiated triggers only if still current.
    Preserve explicit intent. After 150 ms a quiet “Starting SASE…” may appear while
    starting for Ctrl+Space, `%` or `#` followed by a letter. Keep other input quiet
    until capabilities arrive. The message owns no keys. Clear it on cancellation,
    failure or readiness. Never block typing on startup.

### Shared fixture

Both `obsidian-engine` and `mac-core` commit this exact JSON with one trailing newline
in `scripts/fixtures/sase-completion-contract.json` (bob-plugins) and
`Tests/Fixtures/sase-completion-contract.json` (bob-mac-capture). Run every case through
production decision functions. `acceptance` compares the files byte for byte.

`before` is the payload line up to the caret. `active` includes a pending or hidden
prefetch in this token. `silenced` defaults to false. `request` is the last automatic
trigger, `explicit` or null. `shows` permits rows if the reply contains usable items.
`other` includes paste, undo, preload and selection changes. For `keys`, `span` is the
live replacement text, `insert` is the snippet template and `pending` means a request is
outstanding. A null span means no visible rows. `host` yields the original event, `wait`
queues one guarded accept. For `replies` the selected row is `#paint`. `matches` counts
fresh rows with that identity.

```json
{
  "triggers": ["#", "!", "/", "%", ".", "@", ":", "(", ",", "+", "<", "=", "{", "|"],
  "cases": [
    {
      "before": "#",
      "cause": "typed",
      "active": false,
      "request": "#",
      "shows": false
    },
    {
      "before": "#p",
      "cause": "typed",
      "active": false,
      "request": "#",
      "shows": true
    },
    {
      "before": "+demo %m:@xlarge #",
      "cause": "typed",
      "active": false,
      "request": "#",
      "shows": false
    },
    {
      "before": "+demo %m:@xlarge #p",
      "cause": "typed",
      "active": true,
      "request": "#",
      "shows": true
    },
    { "before": "%", "cause": "typed", "active": false, "request": "%", "shows": true },
    {
      "before": "%m:",
      "cause": "typed",
      "active": true,
      "request": ":",
      "shows": true
    },
    {
      "before": "%m:o",
      "cause": "typed",
      "active": false,
      "request": ":",
      "shows": true
    },
    {
      "before": "%m:@x",
      "cause": "typed",
      "active": true,
      "request": "@",
      "shows": true
    },
    {
      "before": "#repo:d",
      "cause": "typed",
      "active": true,
      "request": ":",
      "shows": true
    },
    { "before": "+", "cause": "typed", "active": false, "request": "+", "shows": true },
    {
      "before": "note:",
      "cause": "typed",
      "active": false,
      "request": ":",
      "shows": true
    },
    {
      "before": "50%",
      "cause": "typed",
      "active": false,
      "request": "%",
      "shows": true
    },
    {
      "before": "paint",
      "cause": "typed",
      "active": false,
      "request": null,
      "shows": false
    },
    {
      "before": "#paint ",
      "cause": "typed",
      "active": true,
      "request": null,
      "shows": false
    },
    {
      "before": "#p",
      "cause": "deleted",
      "active": true,
      "request": "#",
      "shows": true
    },
    {
      "before": "#",
      "cause": "deleted",
      "active": true,
      "request": "#",
      "shows": false
    },
    {
      "before": "",
      "cause": "deleted",
      "active": true,
      "request": null,
      "shows": false
    },
    {
      "before": "#p",
      "cause": "deleted",
      "active": false,
      "request": null,
      "shows": false
    },
    {
      "before": "#paint",
      "cause": "other",
      "active": false,
      "request": null,
      "shows": false
    },
    {
      "before": "#paint",
      "cause": "other",
      "active": true,
      "request": null,
      "shows": false
    },
    {
      "before": "#pa",
      "cause": "typed",
      "active": false,
      "silenced": true,
      "request": null,
      "shows": false
    },
    {
      "before": "#pa",
      "cause": "explicit",
      "active": false,
      "silenced": true,
      "request": "explicit",
      "shows": true
    },
    {
      "before": "#",
      "cause": "explicit",
      "active": false,
      "request": "explicit",
      "shows": true
    },
    {
      "before": "",
      "cause": "explicit",
      "active": false,
      "request": "explicit",
      "shows": true
    }
  ],
  "keys": [
    { "span": null, "insert": null, "pending": true, "return": "host", "tab": "host" },
    { "span": null, "insert": null, "pending": false, "return": "host", "tab": "host" },
    {
      "span": "#pa",
      "insert": "#paint ",
      "pending": false,
      "return": "accept",
      "tab": "accept"
    },
    {
      "span": "#pa",
      "insert": "#paint ",
      "pending": true,
      "return": "wait",
      "tab": "wait"
    },
    {
      "span": "#paint",
      "insert": "#paint $0",
      "pending": true,
      "return": "host",
      "tab": "wait"
    },
    {
      "span": "opal",
      "insert": "opal",
      "pending": false,
      "return": "host",
      "tab": "accept"
    },
    {
      "span": "#paint",
      "insert": "#paint($0)",
      "pending": false,
      "return": "accept",
      "tab": "accept"
    },
    {
      "span": "%m",
      "insert": "%m:",
      "pending": false,
      "return": "accept",
      "tab": "accept"
    }
  ],
  "replies": [
    { "current": true, "matches": 1, "elapsedMs": 80, "apply": true },
    { "current": true, "matches": 0, "elapsedMs": 80, "apply": false },
    { "current": true, "matches": 2, "elapsedMs": 80, "apply": false },
    { "current": false, "matches": 1, "elapsedMs": 80, "apply": false },
    { "current": true, "matches": 1, "elapsedMs": 251, "apply": false }
  ]
}
```

The server decides whether `note:` and `50%` yield rows. The automatic responses must be
empty after `server-context`. In each client also test mapping `🙂 %m:opal` to just
`opal` (UTF-16 columns 6–10), a mid-token suffix, a user-selected alternative, and a
second edit followed by undo while an accept waits.

### Shared look

Each client uses its own native materials, but a row reads the same way in both.

```text
╭──────────────────────────────────────────────────╮
│▌#paint                                  snippet  │  accent edge and fill
│ #patch            (target: word)        snippet  │  typed letters emphasized
│ #print            (name: word)          snippet  │
├──────────────────────────────────────────────────┤
│ Pick a palette for this sketch.                  │  selected row's documentation
├──────────────────────────────────────────────────┤
│ Tab accept   ⌃N ⌃P move   Esc close       1 / 10 │
╰──────────────────────────────────────────────────╯
```

- The label is monospace, in the same ink the recipe itself gets from the highlighter.
- The signature (`detail`) is muted and truncates first. The kind tag comes from
  `labelDetails.description`, else from the LSP `kind`. Macro skeletons currently arrive
  as snippets. Keep the sigil visible and omit unknown tags.
- At most eight rows show before scrolling. Documentation shows at most six lines.
- Color never carries meaning alone, and motion respects the system setting.

## Rules every phase follows

1. Open the named repository with `/sase_repo`, read its `AGENTS.md`, and edit only that
   checkout. `acceptance` is the only phase that edits bob-cli.
2. Never edit vault notes. Never run a global install (`just install`, `sase update`,
   `uv tool`), and never use Bryan's own checkouts on the Mac.
3. Use synthetic data such as `+demo`, `#paint`, `%m:opal` and `@work+preview` in
   examples, tests and screenshots. Keep real project, macro and note names out of new
   fixtures, logs and commits.
4. Default tests use the deterministic fake servers with bounded waits. A test against a
   real `sase` is opt-in and skips with a reason when `sase` is absent.
5. Use `/sase_monitor` for commands that take more than a few minutes.
6. Record out-of-scope findings as `PROPOSED FOLLOW-UP:` notes on the phase bead.
7. Before docs changes read `sase memory read docs.md -r "Check recipe docs ownership"`.
   Before Mac remote work read `tailnet.md` via `/sase_memory_read`. Keep probes
   isolated and bounded. Use scratch data, never a live capture submission.

## Phase server-context

Work in `gh:sase-org/sase-core`. The first two changes affect the shared editor
classifier. Keep the prose fallback specific to Bob's virtual documents.

1. **End a directive at its value** (defect 1). In
   `crates/sase_core/src/editor/directive/context.rs`, `colon_arg_context` computes
   `body_end` but lets a simple value claim later text via `body_end.max(cursor)`.
   Return `None` when `cursor > body_end`, before the
   `mixes_positional_and_keyword_clauses` branch. `comma_clause_context` already does
   this. A caret exactly at `body_end`, a quoted value with spaces, a `[[…]]` text
   block, and a space after a comma must still complete the value.
2. **Require a directive boundary** (part of defect 8). `directive_name_token` and
   `directive_arg_context` accept any `%`, so `50%` and `x%m:` complete. Reuse
   `directive_left_boundary` from `directive/contract.rs` with sibling visibility.
   `%{…}` branches such as `%{a | %` must still offer directives.
3. **Stay quiet in recipe prose** (defects 8 and 9). In
   `crates/sase_macro_lsp/src/server/completion.rs`, when `sase_block` is true and the
   trigger kind is present and not `INVOKED`, return no rows for `FileHistory` and
   `SnippetTrigger` contexts. Guard immediately after classification, before
   `completion_list_for_context` reads file history or the snippet catalog loads.
   Preserve these fallbacks for explicit requests, missing context and non-recipe
   documents. Leave actual paths, argument completions, Jinja and `@` references on
   their existing paths.

Exercise the classifier after `%m:opal `, `%model:opal `, `%effort:high `,
`+demo %m:opal ` and `%m:"a b" ` with nothing, `#`, `#p`, `/` and `%` following. Assert
the winning context and replacement range, including after an astral character. Check
the boundary cases above and positions inside each value.

Use the virtual-document test bridge with a registered synthetic project and macro.
Exercise both `sase-block://capture/1?bob_block=1` and
`sase-block://note#2?bob_block=1`. Verify `#p` after `%m:opal `, `note:`, `a,`, `fix (`,
`fix (a` and `50%`. Compare automatic, invoked and missing contexts and a plain
document. Seed a matching snippet so suppression cannot pass vacuously. Keep unknown
leading projects isolated.

Run `just fmt`, targeted `just test` runs and `sase tool run check`. Never invoke bare
Cargo. Commit as `fix(editor): …`. Leave versions, changelogs and the sase repository's
core revision pin alone.

## Phase obsidian-engine

In `bob-plugins` edit `plugins/bob-sase/src/*` and register new fragments in
`fragments.json`. Generate `main.js` with `npm run build`. Each hand-edited fragment
stays at or below 1,000 lines.

- Put the ten rules' pure decisions beside `067-edits.js`. Feed CM6 user events and
  payload coordinates to them. Keep paired-character input, snippet navigation, `(`
  formatting and quick fixes working. Quick fixes still accept on Enter, and on-type
  formatting runs only for an actual typed opener.
- **Held popup** (defects 5 and 6). Separate the session from the RPC job.
  `popup.update` currently clears on edits or selection, `update()` cancels the job and
  `start()` dismisses. Map the anchor through same-token edits, keep a stable tooltip
  `create` function and update rows in place. Cancel superseded requests. Keep
  synchronous mapping in the state field. Defer any new dispatch until the current CM6
  update finishes and recheck the owning view. Push the Ctrl+N/P `Scope` once while rows
  are visible and pop it on hide or destroy. Keep `api.isCompletionOpen` false during
  hidden prefetch, startup or empty results so Bob Snippets can handle Tab. Keep the
  existing vault tag guard active.
- **Accept and dismiss.** Route `saseCompletionKey` and `key()` by rules 6–8. Keep only
  one pending action per view, including clicks. Apply validated changes through
  `saseCompletionEdits` in one undo step. The current Rust resolve echoes its input.
  Apply complete server edits directly. Preserve resolve for deferred edits and docs,
  with separate cancellation keys. Keep existing resolve-only snippet tests. Fall back
  after a failed resolve only with a complete, current edit within the deadline. Never
  let a documentation reply perform an edit.
- **Cold start** (defect 4). Capture eligible input even before `scan` creates
  `plugin.documents`. The first scan is debounced by 80 ms and `saseDocument` returns
  null before readiness. On ready after didOpen, flush any newer text, then request
  once. Handle first recipe creation, restart and delayed project binding without
  restoring a dismissed menu or replaying an accept.
- **Slow lists.** Allow 10 s for completion alone. The first agent-name list (`%w:`)
  took 4.3 s in planning. Keep supersession and the independent 250 ms accept deadline.
- **Rejected project.** On a current `invalid_virtual_project` diagnostic for a URI
  project, close and reopen without that parameter. Remember the rejection in
  `SaseDocuments` for this server lifetime so preview refresh cannot loop. Retry the
  current request once after sync. Never remove a typed leading project.

> [!decision] warm_start = idle On desktop with the server enabled, start it once, five
> seconds after layout is ready, even with no recipe open. Let `SaseClient.start` run
> without documents for this one call. Share the runtime creation path with `scan` so an
> earlier recipe starts immediately and the timer cannot spawn a second peer. Cancel on
> disable, reconfiguration or unload. Update the setting description. Missing
> executables stay silent. Mobile never starts the server.

> [!decision] warm_start = first_recipe Keep the current rule that the first eligible
> open recipe starts the server.

Extend `scripts/test-bob-sase.cjs`, its harness and `scripts/fake-sase.cjs` with delayed
initialization, delayed completion, the real trigger list and realistic UTF-16 edit
ranges. Use separate immediate and resolve-only fixtures. Cover every shared case, bare
`#` with and without a prefetch reply, stable DOM and scope, Tab during refresh, late
replies, changed selection, Enter on a completed value, Escape then a letter, moving
during startup and a rejected URI project. Extend the `BOB_SASE_INTEGRATION=1` test to
run the acceptance matrix through the actual request and row decisions. Keep
fixed-server assertions opt-in during parallel work.

Record the existing CPU baseline before editing. Keep the 12.5 ms per edit gate in
`scripts/test-bob-sase-performance.cjs` and add a 1,700-row held list run. Exercise the
actual narrowing and menu update path. Report DOM checks separately where the harness
supplies only an editor state.

For every Obsidian phase run `npm ci` before tests, `npm run build`, `npm test`,
`npm run validate`, `npm run docs:check`, then `bob plugins sync` as `AGENTS.md`
requires. Follow its rules if sync refuses, and never pass `-F`.

## Phase obsidian-menu

In `bob-plugins`, start by diagnosing `scripts/obsidian-sase-e2e.cjs` in its isolated
scratch profile. During planning it timed out at “community plugin trust or startup”
(`Runtime.evaluate timed out`). Bound startup, waits and cleanup, log the failed stage
and verify the spawned process group exits on failure.

- **Rows.** Build the shared look in `saseMenu` and `styles.css` with Obsidian theme
  variables and the existing `.bob-sase-*` ink classes. Color the label through
  `saseLexicalTokens`, so a row matches the recipe text below it. Emphasize typed
  letters with weight. Give the selected row the accent edge and fill.
- **Documentation pane.** Render the selected row's Markdown with the same renderer as
  the hover card, below the list in the same surface. Items already carry
  `documentation`, so draw it at once and only fall back to resolve. Clamp to six lines.
  Reserve space so selection changes cannot move or resize the list. Discard stale
  renders and release renderer components when selection changes or closes.
- **Footer.** Show key hints and `n / total`. Use the "Starting SASE…" line from rule 10
  in the same surface.
- **Size.** Mount a window of at most 100 rows around the selection. Arrow keys traverse
  the full list, wrapping only at its ends. Keep the selected row in view even when its
  rank is above 100. Test the count and navigation across that boundary.
- **Placement.** The menu sits under the token's first character, flips above near the
  bottom edge, and never covers the line being typed. `role="listbox"`, `aria-selected`
  and `aria-activedescendant` stay correct.
- Update `docs/bob-sase.md` for triggers, keys, server startup and the limits of older
  servers.

In real Obsidian check Source and Live Preview, cold typing, `+demo %m:x #p`, a delayed
reply followed by Tab, Return on a finished macro and a required-argument snippet. Check
light and dark screenshots, long docs and a near-edge caret. Keep the existing
quick-fix, Vim, snippet, undo and tag checks. Type `#` then `p` as separate events and
check that bare `#` opens neither menu. For tests needing both of the existing fake
macros, invoke Ctrl+Space at `#`. The fake currently narrows to one row on `#p`. Count
options rather than all menu children.

Run the Obsidian gates and the script. For this and the next phase, if the host cannot
run the real app, report the exact failure, cover the cases in the CM6 harness and pass
outstanding manual checks to `acceptance`. Mark real-app checks as unverified.

## Phase obsidian-blocks

In `bob-plugins` address defect 11 with a narrow Enter handler in `bob-sase`. Keep the
shared fence twin unchanged. Use `taskMarkdownIndex` and the existing opener parser to
inspect the candidate, since `taskSaseFences` requires a closer.

- Handle only plain Enter in an editable focused view with one collapsed caret, outside
  composition, menus and snippet fields. With Vim enabled require confirmed insert mode.
  With Vim off allow ordinary editing. Leave normal, visual and replace mode keys alone.
  Check the current line cheaply before indexing the note.
- Require a new, direct, unambiguous, valid `sase` opener, optionally with `@machine`,
  at line end. Respect an existing matching closer. If the host has already made a
  usable skeleton, let it stand. Only consume trailing backticks proven to be an
  untouched auto-pair for this opener by the creating transaction and subsequent mapped
  edits. Leave an unproven suffix or existing unfinished body untouched. Never delete
  text based on a matching suffix alone.
- In one isolated undoable transaction put an empty payload line and matching closer
  immediately under the opener. Match the run character and length and the existing
  projection's content indentation, including whitespace continuation of bullet openers.
  Keep following notes byte-for-byte. Check the proposed document with the shared index
  before dispatch. Require one valid closed recipe for that owner with the caret at
  payload column zero. An unclosed candidate can mask another block below it. Decline if
  the result reveals a duplicate.
- Extend the real editor script using individual key events that exercise native
  backtick pairing, with pairing on and off, Vim insert and Vim disabled. Verify exactly
  one closer, caret, single undo and immediate `%` or `#p` before scan. Cover bare and
  bullet openers, longer runs, tildes, machine suffixes, notes below, invalid and nested
  cases, existing closers, duplicates, ambiguous indent, user-authored trailing text,
  modified Enter and Vim normal mode in regressions. Update `docs/bob-sase.md`. Run the
  Obsidian gates and script again.

## Phase mac-core

Work in `bob-mac-capture` under `Sources/CaptureCore` and its portable tests. Keep this
phase buildable against the current panel. Add compatible entry points for the next
phase and retire obsolete ones when the panel switches over.

- Implement pure request, visibility, selection, key and pending-accept decisions. Drive
  them with the shared JSON in `CaptureCoreTests`. Include the UTF-16 range mapping
  cases on both a tail and an indented fence. Distinguish automatic and explicit context
  on the wire in `SaseLspSession.completion`. Test supersession of slow requests so a
  stale result cannot delay typing until its timeout.
- **Rows** (defect 2). Retire the whole-token filter for fresh results. Keep single-line
  tail safety. Separate local narrowing from fresh ordering, derive emphasis from the
  replacement span and decode `labelDetails.description`. Test labels without prefixes
  for model, effort and macro argument values, stable ties and exact matches beyond the
  first page.
- **Edit integrity.** The Rust project rows can carry `additionalTextEdits` where the
  primary edit only deletes the trigger. Swift currently reads only `textEdit`. Validate
  all edits against the same payload and apply them atomically through the existing
  draft splice, shifting stops for earlier edits. Reject the whole row on unsupported,
  overlapping or out-of-bounds edits or multiline tail output. Test a relocated project
  tag, an invalid second edit and emoji before the range.
- Extend `Tests/Fixtures/fake-sase-lsp` for delayed responses, realistic value rows and
  recorded contexts. Extend `testRealSaseWhenEnabled` for the acceptance matrix
  including the client decisions. Keep fixed-server assertions opt-in.

### Gates for both Mac phases

Before the first change record the Mac baseline. Repeat after each phase with the same
release settings, server, inputs and sample count. Use a bounded scratch panel run with
synthetic drafts to measure warm keystroke to corresponding menu rows, including
analysis and presentation. Record first open and refresh separately. Use metadata-only
timestamps at input and row presentation if needed. `capture-sase-lsp-bench` measures
sync, tokens and completion RPCs for a fixed input. Record it separately. Neither it nor
the generic first-parse paint event measures the panel menu. A Mac menu p95 above 50 ms
or regression over 20% blocks landing under
`decisions:capture-keystrokes-have-latency-budgets`.

Run `just portable-check` and `just docs-check`. For app or hosted test changes, follow
`AGENTS.md` for best-effort Mac scratch `bundle.sh` and `just typecheck-tests`. Run
`Scripts/macos-ci-check` before landing and `Scripts/macos-ci-check --landed` after
every push, both through `/sase_monitor`. Only a verified match of the same files ends
the wait early. Neither phase closes with an unverified macOS build.

## Phase mac-completion

Connect the portable decisions to the panel in `bob-mac-capture`.

- **Input** (defects 9 and 10). `CapturePanelController.routeKeyDown` skips
  `noteTypedCharacterIntentFromEvent` inside `isSasePayloadInputContextOfCurrentEditor`.
  Simply reusing the type-expansion intent would miss the exact keys we need. Record
  recipe input independently at the draft editor, including deletion, without arming
  type expansion. Match the actual edit and expected caret, carry the cause through
  `editorTextDidChange` and analysis, and require Bob's current payload spans before
  requesting. Allow fast `#p` to coalesce. A selection echo may supersede analysis
  without losing that keystroke. A real move cancels it.
- **Session.** Replace `shouldRequest` at the store boundary. Invalidate edit authority
  immediately on input, before the next parse. Narrow held rows against the live edit
  and drop them on whitespace or a switch to another payload. Keep one in-flight
  completion plus the newest pending input. Check the sequence even when clearing a task
  slot so a cancelled worker cannot release its successor. Preserve explicit intent
  across sync, cold start and project rebind. Clear stale resolve state on binding
  changes. A failed or timed-out current request releases held rows and keys. Show
  “Starting SASE…” in the recipe footer under rule 10.
- **Keys** (defect 3). Make SASE visibility and selection in `CapturePanelModel`, the
  view and the controller depend on selectable rows. Leave Bob menus, including the
  unselected machine menu, unchanged. Give `CaptureKeyCommandRouter` a separate
  finished-row decision for Return. Leave rows selected for Tab, navigation and clicks.
  Send finished Return and its open/copy chords down their normal submit paths, cancel
  any pending menu work and preserve existing Bob analysis guards. Keep
  Shift/Option-Return newlines and the full Tab order.
- **Acceptance** (defect 7). Check the live editor, analysis generation, exact draft
  bytes, payload item, current document and caret before splicing. Route keyboard and
  mouse through the same pending action. The synchronous Boolean from
  `acceptSelectedCompletion` cannot signal a future success. Carry open/copy as a
  continuation and call `submitAfterCurrentAnalysis` exactly once only after the
  requested edit lands, with existing copy and presentation guards. A failed accept
  never becomes a submit. Move command execution out of `acceptSelected` until the edit
  succeeds and its resulting payload has synced.
- **Look.** Use `CompletionRow` with the new symbols, kind labels and emphasis. Pin
  documentation, key hints and count outside `saseScroll`, keeping the selection visible
  on long lists. Check light, dark and increased contrast.

> [!decision] warm_start = idle After launch settles, call a new `SaseLspStore.warmUp()`
> once from the app delegate at utility priority. It does nothing when recipe assist is
> off or `sase` is missing. Share the guarded start path with a first recipe that
> arrives sooner. Test that a plain draft by itself spawns nothing and an idle timer
> racing a recipe starts one peer. A later disable or shutdown cancels the timer.

> [!decision] warm_start = first_recipe Keep starting the server on the first recipe
> payload.

In hosted tests use real controller routing and a fake capture sink. Migrate
`SaseLspStoreTests` cases that currently load a bare `#` and wait for a menu.
Distinguish an actual typed edit from simply loading a parse. Verify both payload forms,
fast typing ahead of parse, explicit completion before readiness, delayed Tab, click,
Escape, preload, restore, caret changes, project rebinding and hide. Verify Return
accepts a partial row and submits once on a finished value, including during refresh.
Cover no rows on first request, empty reply and tail-only filtering. Check both submit
chords on success, row disappearance, timeout and cancellation. Preserve active snippet
fields and project substitution on explicit completion.

Reconcile `docs/sase-recipes.md`, `docs/keyboard.md`, `docs/capture-panel.md`,
`docs/settings.md` and `docs/develop/architecture.md` with the chosen startup policy and
gestures. Run both Mac phase gates described above.

## Phase acceptance

Only bob-cli documentation and the optional record may change in this phase.

1. Use the landed checkouts to run both extended opt-in tests on a host with Swift and
   Node. In sase-core set a scratch target directory and run
   `just test -p sase_macro_lsp --no-run`. Its integration test uses
   `CARGO_BIN_EXE_sase-macro-lsp`. Select that binary for `sase lsp` with
   `SASE_MACRO_LSP_CMD` and verify the override actually ran, for example with a scratch
   wrapper that records launch and execs the binary. Enable `BOB_SASE_INTEGRATION=1` and
   `CAPTURE_TEST_SASE_LSP=1` in their respective suites. Record the tested revisions and
   distinguish skips from passes. These tests exercise client logic and the real wire
   protocol. The UI proof comes from the Obsidian script and the Mac hosted tests.

   | Input in a recipe                   | Expected result                                     |
   | ----------------------------------- | --------------------------------------------------- |
   | `%m:@xlarge #`                      | Silent prefetch even if rows arrive                 |
   | …then `p`                           | Same macro candidates as `#p` alone in that catalog |
   | `%`                                 | Directive rows                                      |
   | `%m:` then `o`                      | Model rows, with fresh matches retained             |
   | A visible macro prefix then a space | Menu closes, no completion request                  |
   | `note:`, `a,`, `fix (a`, `50%`      | No automatic rows                                   |
   | Ctrl+Space on an empty payload line | Invoked request, history rows if available          |

   Require a nonempty macro baseline. Use a populated synthetic catalog for
   deterministic comparisons. A real host with no applicable entries cannot verify that
   case. Run the leading `+demo` variant with a fixture that actually registers `demo`.
   The server deliberately disables macro catalogs for an unknown leading project, even
   when a URI project is valid.

2. Compare the two contract fixtures byte for byte. Check both against the advertised
   trigger list. The fixture drives tests only.
3. Collect before and after measurements from the phase notes for the Mac menu p95, the
   Obsidian per-edit CPU gate and warm server completion. Identify any real-app checks
   still outstanding and how to perform them.
4. Reconcile bob-cli's own recipe pages under the docs rules. Mounted pages belong to
   their source repositories. Run `just docs-check` for changes.
5. Confirm the final Obsidian phase synced the landed plugin on this host.
6. Report remaining rollout steps. Verify the available SASE build includes the server
   fix before recommending a human update on each machine. Then sync plugins on the Mac,
   install the new Capture build, reload Obsidian and restart Capture's server if
   needed. Until that server ships and restarts, missing rows after a directive and
   noisy prose fallbacks may persist with updated clients.

> [!decision] record_contract Use `/sase_memory_write` to add one decisions record that
> states the ten rules, why `#` waits and `%` does not, and the two fixture paths,
> linked to `mac-capture-is-a-thin-client` and
> `capture-keystrokes-have-latency-budgets`. Then run `sase memory init`.

If this phase changes no bob-cli file, finish with a typed `NO_COMMIT_REASON`.

## Landing

Before closing this epic, the land agent records the sponsoring bead's return, with the
landed bob-plugins, bob-mac-capture and sase-core commits as evidence:

```bash
sase bead return bob-cli-133 -o done -s '<one line>' -v '<how Bryan checks it>' -e <sha>
```

For a manual check, type `%m:@xlarge #` in a recipe on each surface. The menu should
stay quiet until `p`, then show macro rows. Also try `%` by itself.

## Out of scope

- Ranking macros by how often they are used.
- Completion in ordinary `sase` fences, nested fences or prose.
- Changing the capture grammar, the recipe envelope or dispatch.
- Making `sase lsp` itself start faster.
