---
tier: epic
title: Unique-prefix task-type expansion in the capture panel
goal: "In the capture panel, typing the shortest unique prefix of a configured task type
  after `#`, `=`, or `x=` expands it in place (`#f` → `#fix `, `=f` → `=fix`, `x=f` →
  `x=fix`). One Backspace undoes the expansion and reopens the menu. When a `types:`
  vocabulary is configured, Pomodoro names can only be minted from that vocabulary, in
  bob-cli and in the Obsidian pickers alike.

  "
decisions:
  quoted_names:
    ask:
      Should a quoted literal (`=#"SNACK"`) refuse to mint a non-type Pomodoro name too?
    choices:
      close:
        Quoted literals refuse like `=snack`; adding the type under `types:` is the one
        way in
      keep:
        Quoted literals stay the explicit, never-offered escape hatch for minting any
        name
    default: close
    why: Matches "ready to migrate"; reopening a name costs one config line
    answer: close
  exact_commit:
    ask:
      Should named Pomodoro selection become whole-slug only, retiring the prefix
      fallback?
    default: false
    why: Prefix selection only picks existing sessions, which closure keeps type-named
    answer: false
  return_grace:
    ask:
      Should a Return within ~350 ms of an expansion act like Tab instead of submitting?
    default: true
    why:
      Keeps the old accept-then-submit reflex from submitting early or leaking a Return
    answer: true
  memory_closure_record:
    ask:
      Add a decision record stating Pomodoro names are minted only from configured
      types?
    memory:
      - decisions:pomodoro-names-are-configured-types
    default: false
    answer: true
  memory_expansion_record:
    ask:
      Add a decision record for unique-prefix type expansion (bob computes, Mac
      applies)?
    memory:
      - decisions:capture-expands-unique-type-prefixes
    default: false
    answer: true
phases:
  - id: name-closure
    title: Close Pomodoro-name minting to the configured vocabulary
    depends_on: []
    size: medium
    description:
      "name-closure: in bob-cli, add one shared gate so that, when `types:` is valid,
      user-authored writes refuse to mint or rename to a Pomodoro name whose components
      are not all configured types. It drops non-type create and Recent rows from
      completion, updates the shared vectors, docs, and CLI help, and ships as
      `feat(capture)!`."
  - id: wire-auto-apply
    title: Additive auto_apply and accelerator on capture-complete
    depends_on:
      - name-closure
    size: medium
    description:
      "wire-auto-apply: in bob-cli, emit an additive `auto_apply` object (index, peel,
      overtype) on task_type, pomodoro_start_name, and pomodoro_past_name responses when
      the query is a unique prefix of one configured type, guarded by blockers and a
      re-parse check. It adds a per-row `accelerator`, docs, and the worked-example
      tests."
  - id: plugin-closure
    title: Obsidian Pomodoro pickers stop offering non-type names
    depends_on:
      - name-closure
    size: medium
    description:
      "plugin-closure: in bob-plugins, add a Ledger Tools vocabulary-name predicate. Use
      it to remove non-type new, split, rename, Recent, and ⇧↵ create paths from the
      block-id-prompt and bob-navigation-hotkeys pickers when a vocabulary is
      configured. Then sync the shared vectors, run tests, and deploy with `bob plugins
      sync`."
  - id: mac-apply-peel
    title: Mac applies auto_apply, peels on Backspace, and guards Return
    depends_on:
      - wire-auto-apply
    size: medium
    description:
      "mac-apply-peel: in bob-mac-capture, decode `auto_apply` and `accelerator`. Apply
      the expansion only after a single typed character, when draft, caret, and
      generation match, as its own undo group. Arm a one-shot Backspace peel that
      reopens completion, keep ⌘Z literal, hold Return until the in-flight expansion
      resolves, and gate on exact-SHA macOS CI."
  - id: mac-arm-keys
    title: Mac armed-expansion keys and accelerator underlines
    depends_on:
      - mac-apply-peel
    size: medium
    description:
      "mac-arm-keys: in bob-mac-capture, add keys to the armed expansion. Tab inserts
      the type lead or is consumed. A Return grace window applies. Remaining name
      letters are absorbed on `=`/`x=` only, and one redundant Space on `#`. Underline
      each menu row's accelerator, update the docs, and gate on exact-SHA macOS CI."
proposed_by: bbugyi200.athena.1io
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-01 14:58:12
status: wip
---

- **PROMPT:**
  [prompts/202612/capture_type_unique_prefix_expansion.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/capture_type_unique_prefix_expansion.md)

# Plan: Unique-prefix task-type expansion in the capture panel

## Context

The vault task `~/bob/bob.md ^type-cmpl-in-one-key` asks for three things. Typing `#f`
expands to `#fix ` immediately. One Backspace then restores `#` and re-triggers
task-type completion. The request extends this to `=` and `x=`, which complete Pomodoro
names, with no space after the name. It also retires custom Pomodoro names.

This plan implements the consolidated research report
`research:202612/capture_type_auto_apply/capture_type_auto_apply.md` and every
requirement it recommends (R1–R7, phases A–D). Bryan approved those requirements; memory
changes are gated behind this plan's memory decisions. The companion reports in the same
directory hold the detailed test vectors and edge cases. Phase workers should read them
with `sase artifact read research:202612/capture_type_auto_apply/<file> "<why>"`:

- `__grk` has the wire shape and worked examples.
- `__cld` has the test vectors, the census, and the refusal copy.
- `__cdx` has the undo, IME, and pending-submit races.
- `__gem` has the latency figures, the `#`-versus-`=` overtype asymmetry, and the Tab
  focus trap.

Note that `__gem`'s rewrite-lane design was rejected, so do not build it.

Today's vocabulary is `BUILD, CHORE, FIX, MEET, PLAN, READ, WRITE`. Each has a distinct
first letter, so every type expands after one key. The rule must stay general, though:
expand after the _minimal unique prefix_, never after a hardcoded single character.

### Governing decisions

- `decisions:mac-capture-is-a-thin-client`: bob decides eligibility and authors every
  byte. The Mac only applies bob's replacement and peel. JSON grows additively; the Mac
  uses `decodeIfPresent`, and `schema_version` stays 1.
- `decisions:capture-sigils-say-where-what-how`: commit matching stays exact. Expansion
  writes the full name into the draft _before_ commit, so the prefix assistance never
  decides what exists.
- `decisions:capture-reserves-clock-tags`: `#off`, `#on`, `#offclock`, `#off-clock`, and
  `#untracked` are never types. In `#` context they _block_ expansion.
- `decisions:theme-hide-is-recent-only`: a hidden type blocks uniqueness but is never an
  expansion target. Typing the full name still works.
- `decisions:pomodoro-theme-is-one-component`: name identity is per `+` component, keyed
  by `normalize_component`. Split with `split_components`.
- `decisions:open-pomodoro-names-follow-task-links` and
  `decisions:named-clock-pins-record-their-placeholder`: selecting existing entries
  (including legacy names and named placeholders) is unchanged by closure.
- `decisions:bob-cli-releases-ride-a-daily-train`: never edit the `Cargo.toml` version
  or `CHANGELOG.md`. `name-closure` is a CLI behavior break, committed as
  `feat(capture)!: …`. `wire-auto-apply` is additive (`feat(capture): …`).

### Phase graph

`name-closure` ships first. Then `wire-auto-apply` and `plugin-closure` can run in
parallel. `mac-apply-peel` needs the wire field, and `mac-arm-keys` builds on its arm.
Older and newer app/bob pairs stay compatible in both directions: an older app ignores
the field, and a newer app with an older bob simply sees no field.

## Shared expansion rule (bob is the authority)

bob offers `auto_apply` on a `capture-complete` response only when **all** of these
hold:

1. **Context.** The context is `task_type`, `pomodoro_start_name`, or
   `pomodoro_past_name`. The `@route:id#` `pomodoro_name`, drawer, section, `=/`, and
   `=*` contexts never qualify, and neither does shell completion (`build_for_shell`).
2. **Vocabulary.** A valid `types:` vocabulary is configured. With no vocabulary, or an
   invalid one, the feature is off.
3. **Query shape.** The decoded query is non-empty, unquoted (not `#"…`, `=#"…`, or
   `x=#"…`), not escaped, and a single component (no `+`).
4. **Domain.** The domain is the configured type names, compared on the same
   slug/normalized keys that `match_rank` uses. Prefix matches only: substring matches
   (rank 2) never trigger expansion and never block it. The query must be a prefix of
   exactly one configured name. Exact equality counts as a prefix, so with `FIX` and
   `FIXES` both configured, `#fix` stays a menu and `#fixe` expands. Under the
   `name-closure` decision, inventory labels and history-only names are outside the
   domain.
5. **Hidden types.** A hidden configured type that prefix-matches blocks expansion and
   is never the target.
6. **Blockers.**
   - In `#` context, a reserved clock-tag spelling that the query prefixes blocks
     expansion (a future `OPS` type must not swallow `#o`).
   - In `=`/`x=` context, any Today selectable row that prefix-matches the query and
     whose normalized name is not exactly the target type blocks expansion. That covers
     a legacy open `BOB` for `=b`, and an open `BUILD + READ` composite with no plain
     `BUILD` row.
   - Create rows, `requires_name` utilities, and the running-session utility row never
     count.
7. **Target row.** The target row is a candidate in the response whose name normalizes
   to the target key. A Today row is preferred to a Recent row, matching menu order. It
   is not refused and not hidden. If no such row exists (for example, because of
   truncation), there is no `auto_apply`.
8. **Re-parse check.** Apply the row's `replacement` to the draft and re-parse it. The
   same item must keep its mode, carry a field naming the target type (a `task_type`
   span covering the accepted marker, or a start/past name token whose selector resolves
   to the target key), and gain no new diagnostics. This catches grammar-reserved shapes
   by construction; reuse the `probe_lead` pattern in
   `src/native/capture_complete/task_types.rs`.
9. **No-op.** Applying the row must change the draft. For example, an exact `=fix` with
   a replacement equal to the typed text gets no `auto_apply`.

**Wire shape.** This is additive and omitted when absent, and `grammar` is unchanged:

```json
"auto_apply": {
  "index": 0,
  "peel": { "text": "#", "cursor_after": 1 },
  "overtype": null
}
```

- `index` names the row whose existing `replacement`, `cursor_after`, and `lead` apply.
  Reuse that replacement verbatim:
  - a leading `#` gains its trailing space only when the next byte is not whitespace;
  - a trailing `#` gets no space;
  - `=`/`x=` never get a space and keep count, timing, hash, and quote spelling.
  - So `=3f` becomes `=3fix`, `=f3` becomes `=fix3`, and `x=2f` becomes `x=2fix`.
- `peel.text` replaces the applied span
  `[replacement.start, replacement.start + row.replacement.len())` of the _expanded_
  draft. It equals the pre-expansion text of the replacement range with the last
  character before the cursor removed (UTF-8 safe): `#`, `=`, `=3`, `=#`, `x=`, `x=2`,
  or `#bu` in a `BUILD`+`BUG` vocabulary.
- `peel.cursor_after` is an absolute UTF-8 byte offset into the peeled draft.
- `overtype` is the rest of the target's slug after the typed query (`"ix"` for `=f`).
  It is used on `=`/`x=` only and is `null` for `task_type`.

Every row that could be an expansion target in the current context also gains an
additive `accelerator`: the shortest slug prefix that would yield `auto_apply` for that
row under the same rule and blockers (for example, `"f"` for FIX). Compute it from the
same eligibility function. Omit it on rows that can never be targets, and on shell
completion.

**Worked examples.** These become `wire-auto-apply` tests. The vocabulary is the seven
types above, the caret is at the end, and no Today entries exist unless stated.

| Draft                                      | Result                                                                           |
| ------------------------------------------ | -------------------------------------------------------------------------------- |
| `#f`                                       | `#fix `; peel `#`                                                                |
| `Email triage #r`                          | `Email triage #read` (trailing marker, no space); peel `#`                       |
| `#o`, `#x`                                 | none: CHORE and FIX only substring-match                                         |
| `#`, `#"f`, `\#f`                          | none: empty, quoted, or escaped                                                  |
| `#fix`                                     | `#fix ` (a completing prefix gains the space)                                    |
| `=f`, `=3f`, `x=f`, `x=2f`                 | `=fix` (overtype `ix`), `=3fix`, `x=fix`, `x=2fix`; peels `=`, `=3`, `x=`, `x=2` |
| `=fix`                                     | none: no-op                                                                      |
| `=f` with an open `FIX` today              | `=fix`, targeting the Today row                                                  |
| `=b` with an open legacy `BOB`             | none: Today blocker                                                              |
| `=b` with only an open `BUILD + READ`      | none: composite blocker                                                          |
| `FIX`+`FIXES` configured: `#fix` / `#fixe` | none / `#fixes `                                                                 |
| `OPS` configured: `#o`                     | none: clock-tag blocker                                                          |
| FIX hidden: `#f`                           | none (an exact `#fix` still commits)                                             |
| no `types:`, or an invalid `types:`        | never                                                                            |

## Phase name-closure (bob-cli)

**Rule.** This applies when `types:` is configured and valid. A **user-authored** write
that adds a new named Pomodoro entry, or names or renames an entry, refuses unless every
`+` component of the canonical name (via `split_components` and `normalize_component`)
is a configured type key.

- Inventory labels (`MISC`, `LATER`, `NEW FEATURES`) do **not** pass. Note that
  `Catalog::configured` reports them as `Some(true)`, so do not reuse it; add a
  dedicated predicate in `src/native/pomodoro_themes/` (for example
  `Catalog::mintable_name`) and share it everywhere.
- Composites of configured types pass.
- Refuse with a usage error that has a new stable code, `pomodoro_name_not_configured`,
  and teaching copy modeled on `type_not_configured_error` in
  `src/native/capture/task_theme.rs`: name the would-be name, suggest up to two similar
  configured types written in the user's own form (`=chore`), and say "add it under
  `types:` in <config path>".

**Surfaces that refuse.** Inventory them with
`rg -n 'insert_named_placeholder|canonicalize_pomodoro_name|NamedSelection::Missing|CompletedOnly' src/native`.

- `=name`, `=<X>name`, `=name<X>`, and `=#…` creation, including the completed-only
  "again" path that mints a new entry (`src/native/capture/pomodoro_start.rs`).
- `x=name` creation (`src/native/capture/pomodoro_past.rs`).
- Link-suffix creation: `@route:id#name`, `^route:id#name`, and the `+id` toggle and
  relocation paths (`capture/pomodoro_link.rs`,
  `capture_task_toggle/{relocation,links,ledger}.rs`).
- `bob ref today -p NAME`.
- `bob capture-pomodoro-name` (`src/native/capture_pomodoro_name.rs`).
- `bob types rename` and `bob types split` _targets_
  (`pomodoro_themes/{rename,split}.rs`, which today only warn `theme_not_configured`).
  Sources stay unrestricted, so legacy names can still be migrated _into_ types.

> [!decision] quoted_names = close Quoted literals (`=#"SNACK"`, `@r:id#"SNACK"`) refuse
> exactly like bare names. Literals still select existing entries and can mint a
> configured multi-word type such as `=#"DEEP WORK"`.

> [!decision] quoted_names = keep A quoted literal is the one explicit path that may
> still mint a non-type name, and completion never offers it as a row. Document it as
> the escape hatch.

**Unchanged.**

- Unnamed entries, and selecting any existing open entry by name (legacy names
  included).
- `bob gcal sync` MEET filing (`insert_named_placeholder_after_last_open`).
- Automatic placement by a task's effective type: snooze wake, type relocation, and
  successor placement.
- `agree_entry`, `settle_closed`, and `=*` / `=/`.
- Unconfigured or invalid-config vaults.
- Every read path: history, Stats, `types list -a`, hues, plan lints.

**Completion.** With a configured vocabulary,
`src/native/capture_complete/theme_menu.rs` (`compose`, `compose_task_aware`) and the
`pomodoro_name` context drop:

- every `creates_pomodoro` row,
- every Recent (`origin: history`) row whose name is not mintable,
- any task-suggestion create row whose name is not mintable.

The typed-query create row appears only for mintable names. Today rows stay.

**Selection prefix.**

> [!decision] exact_commit On yes, `capture_pomodoros::select_named` drops the prefix
> fallback for plain selectors. Whole-slug only applies to `=`, `x=`, `@route:id#name`,
> and `bob ref today -p`. Update `-p`'s help ("whole-slug, then prefix, else create")
> and `docs/capture.md`. On no (the default), leave `select_named` untouched.

**Tests and fixtures.**

- Update `tests/fixtures/pomodoro_themes/vectors.json`. Case
  `configured-unconfigured-create-row` must expect no SNACK create row. Add cases for an
  inventory label and a configured composite. The bob-plugins copies sync in
  `plugin-closure`.
- Add CLI tests under `tests/cli/capture/` showing that each refusing surface:
  - refuses with the code under a configured vocabulary,
  - still works with no `types:`,
  - accepts composites of types,
  - still selects legacy open entries,
  - leaves gcal MEET unaffected.

**Docs.**

- In `docs/capture.md`, update the `=name` row ("otherwise a new named session is
  created"), the `=#"DEEP WORK"` row, the `@route:block-id#pomodoro` row, and "Starting
  a named Pomodoro".
- In `docs/task-types.md`, update PT7, PT12, "Named captures merge or retype", and "The
  shared menu contract".
- Update the clap long help for `capture-pomodoro-name`, `ref today -p`, and
  `types rename`/`split`.
- Read `docs.md` memory first. Then run `just docs-gen` and `just docs-check`, plus
  `just check`.

> [!decision] memory_closure_record On yes, use `/sase_memory_write` to add
> `decisions:pomodoro-names-are-configured-types`.
>
> - **Claim:** the closure rule and its exemptions.
> - **Why:** zero non-type components across about 670–738 named sessions since
>   2026-10-20. Inventory labels were last used 2026-09-29.
> - **Evidence:** the research report above and
>   `research:202611/pomodoro_names_follow_task_types`, plus this phase's commit.
> - **Rejected:** keeping the soft `theme_not_configured` warning.
> - **Reopens when:** Bryan wants ad-hoc session names again.
>
> Link it to `[[decisions:capture-sigils-say-where-what-how]]` and
> `[[decisions:pomodoro-theme-is-one-component]]` without superseding them, then run
> `sase memory init`. On no, write nothing.

## Phase wire-auto-apply (bob-cli)

Implement the shared rule above as one eligibility function, used both for `auto_apply`
and for each row's `accelerator`.

- Hook it into `task_types::build_inner` (the non-shell path only) and into the
  `PomodoroStartName` and `PomodoroPastName` branches of `capture_complete/engine.rs`
  (`pomodoro_candidates` and `pomodoros::pomodoro_past_candidates`).
- Add the field to `CaptureCompleteResult` and `accelerator` to `TaskTypeCandidate` and
  `PomodoroNameCandidate` in `capture_complete/model.rs`, both with
  `skip_serializing_if`, so responses without them stay byte-identical.
- Load configured types and hidden keys from the `Catalog` already loaded there. Today
  blockers come from the `PomodoroScan` already read.

**Tests.** Unit and CLI tests cover:

- every row of the worked-example table;
- the trailing-marker spacing case;
- the hashed `=#f` peel `=#`;
- the `FIX`/`FIXUP` nested pair (as the Mac fixture vault configures it);
- a hidden competitor;
- the clock-tag blocker with an `OPS` fixture;
- the Today-name and composite blockers;
- no `types:` and invalid `types:`;
- shell completion omitting both fields;
- `accelerator` on empty-query `#` and `=` menus.

Use `tests/cli/capture/complete_task_types.rs` and
`src/native/capture_complete/tests/pomodoros.rs` as homes.

**Docs.**

- Document `auto_apply` and `accelerator` in the `capture-complete` clap long help
  (`capture_complete/cli.rs`), then run `just docs-gen`.
- Update "Typing tasks with `#<type>`" and "Starting a named Pomodoro" in
  `docs/capture.md`, and "The shared menu contract" in `docs/task-types.md`.
- Run `just docs-check` and `just check`.

## Phase plugin-closure (bob-plugins)

Follow bob-plugins' `AGENTS.md`: edit `src/` fragments, never `main.js`. Run
`npm run build`, `npm test`, `npm run validate`, and `npm run docs:check`, then
`bob plugins sync` (never with `-F`).

**Predicate.** Add `api.themes.isVocabularyName(name)` to Ledger Tools, additive within
`api.themes` v1 (`plugins/bob-ledger-tools/src/279-plugin-task-theme-api.js`). It
returns true when no vocabulary is configured, or when every `typeComponentsOf(name)`
component `isType`. Inventory labels do not pass; note that `isConfigured` wrongly
passes them.

**Gates.** With a configured vocabulary, non-mintable names disappear (rather than
showing the "Not in your types" pill) from these places:

- **block-id-prompt:**
  - the typed `kind:"new"` row (`075-pomodoro-link-targets.js`);
  - the ⇧↵ create intent (`resolvePomodoroLinkCreateIntent` and `commitCreateIntent`),
    which refuses with a Notice;
  - the suggested-create row and Recent→new (`076-pomodoro-theme-picker.js`,
    `085-pomodoro-link-picker-modal.js`);
  - `api.pomodoroLinkPicker` `{kind:"new"}` inputs (`126-…`), which refuse with a
    Notice. This also covers the successor picker's Ctrl+Shift+Enter retarget.
- **bob-navigation-hotkeys:**
  - the bullet-move `new` and `=NAME` `split` rows;
  - entry-move `rename` rows;
  - typed `new` rows;
  - Recent→new/rename (`160-pomodoro-reorder.js`, `165-pomodoro-theme-picker.js`,
    `200-filtered-picker-modals.js`).

Ctrl+S split-by-type is already gated. Automatic paths are unchanged, matching
`name-closure`: successor placement create, task-card type relocation, and snooze wake.

**Twins and limits.** Change the twin modules `076` and `165` together. Respect the
1000-line fragment cap: `075`, `085`, `160`, and `279-…-api` are near it, so extract
helpers into new fragments as needed.

**Vectors.** Copy the updated `tests/fixtures/pomodoro_themes/vectors.json` from bob-cli
master (after `name-closure`) byte-identically into both plugin copies. Extend the
picker tests: `test-block-id-prompt-pomodoro-*.cjs`,
`test-navigation-hotkeys-pomodoro-*.cjs`, and `test-navigation-successor-picker.cjs`.
Add any new test file to the `test:unit` list in `package.json`.

## Phase mac-apply-peel (bob-mac-capture)

Read the Mac repo's `AGENTS.md`. In it, "Model" means
`Sources/BobMacCapture/CapturePanelModel.swift` and "Controller" means
`CapturePanelController.swift`.

**Decode.** Decode `auto_apply` (`index`, `peel{text,cursor_after}`, `overtype?`) on
`CaptureCompletionResponse` and `accelerator` on `CaptureCompletionCandidate` in
`Sources/CaptureCore/CaptureModels.swift`. Use the `(try? decodeIfPresent) ?? nil`
pattern that `lead` and `initial_selection` use. Add decode tests next to
`Tests/CaptureCoreTests/CaptureTaskTypeTests.swift`.

**Trigger.**

- In `editorTextDidChange`, record with the analysis generation whether the current
  draft came from exactly one character typed live at a collapsed caret.
- Paste, deletion, IME marked text, undo/redo, template, snippet, and stash or restore
  edits, and every programmatic rewrite, do **not** count.
- When that holds _and_ the latest applied bob response's context was `task_type`,
  `pomodoro_start_name`, or `pomodoro_past_name`, schedule the analysis with zero
  debounce. Gating on bob's own context means the client decides no syntax.
- Otherwise keep the 50 ms debounce. A debounced response still honors `auto_apply` when
  the trigger holds.

**Apply.**

- Hook in at the completion-response path (`applyNonActiveTaskCompletion`).
- Apply the expansion only if all of these hold: `auto_apply` is present; the trigger
  holds for this generation; the draft equals the request draft and
  `completionDraftSnapshot`; the caret equals `response.cursor`; no one-shot suppression
  is pending; and the indexed row exists.
- Then splice the row's `replacement` over `response.replacement` as one native edit in
  its own undo group. Follow the marker half of `applyTaskTypeLeadReplacement`, using
  `CaptureNativeRewriteEdit` with `closeUndoGroupAfter`.
- Place the caret at `cursor_after`, dismiss the menu, and refresh parse and preview
  without requesting completion.
- Arm a `TypeExpansionArm`. Store it like `TypeLeadPeel`, in UTF-16, and include: the
  post-expansion draft and caret, the peel span, text, and caret, the row's `lead`,
  `overtype`, the context, and the apply time.
- Expansion never starts, records, or submits anything.

**Peel.**

- In the Controller `.deleteBackward` chain, ahead of the existing handlers: when the
  arm matches the draft and caret, replace the expansion span with `peel.text` as one
  undoable edit, set the caret, and disarm.
- Then schedule analysis _with_ completion so the menu reopens (on bare `=`/`=<X>` no
  menu appears, by design).
- Set a one-shot suppression keyed to the restored draft so it can never re-expand.
- Disarm on any other edit or caret move, and on hide, submit, stash, restore, or
  `setPlainDraft`. Follow `disarmTypeLeadPeelIfStale`.
- ⌘Z undoes the expansion's own group back to the literal typed text and sets the same
  one-shot suppression.

**Submit guard.**

- A Return (or any submit key) pressed while an analysis whose trigger qualifies is in
  flight waits for that analysis. Use the `submitAfterCurrentAnalysis` /
  `PendingExplicitSubmitIntent` precedent, with its generation, draft, and client
  checks.
- It is then handled against the resulting state:
  - if an expansion applied, as a Return on the armed state (in this phase that submits
    the expanded draft; `mac-arm-keys` adds the grace);
  - if a menu opened, as today's Return-with-menu.
- A response that offered `auto_apply` must never let the unexpanded draft submit.

**Tests.** Write hosted tests modeled on `CaptureTaskTypeLeadHostedTests.swift`, driven
by `Tests/Fixtures/fake-bob` (`FAKE_BOB_CAPTURE_COMPLETE_FIXTURE`, and
`FAKE_BOB_CAPTURE_COMPLETE_DELAY_SECONDS` for in-flight Return). Cover:

- `#f`, `=f`, and `x=f` expansion;
- Backspace peel reopening the menu;
- the peel never re-expanding;
- ⌘Z;
- paste, IME, and caret-move non-triggers;
- stale and reordered replies, and hide mid-flight;
- Return in flight.

Regenerate fixtures with `Scripts/generate-task-type-fixtures.sh` and
`Scripts/generate-pomodoro-past-fixtures.sh`, with `BOB_BIN` pointing at a bob built
from bob-cli master after `wire-auto-apply`. Never use PATH bob. Add `auto_apply`
fixtures, including the script vault's `FIX`/`FIXUP` pair.

**Docs.** Update `docs/capture-panel.md` with a new expansion section beside the
type-lead section, the Backspace row in `docs/keyboard.md`, and `docs/protocol.md`.

**Gate.** Run the Mac repo's `Scripts/macos-ci-check` before landing (bob-cli's
`scripts/dev/macos-ci-check` is a byte-identical copy). After pushing, watch the
exact-SHA macOS run to green with `/sase_monitor`.

**Latency.** Agent hosts cannot measure on-Mac keystroke-to-expansion latency. If the
app has a debug timing log, log request-to-apply time. If expansions visibly miss
between real keystrokes, record a `PROPOSED FOLLOW-UP:` naming `__gem`'s rewrite-lane
design as plan B. Do not build it here.

## Phase mac-arm-keys (bob-mac-capture)

All of the following act only while the `TypeExpansionArm` from `mac-apply-peel` is live
and untouched.

**Tab.**

- If the row carried `lead`, insert `lead.insertion` at `lead.insert_at` as its own
  undoable edit and set the caret to `lead.cursor_after`. bob's offsets are relative to
  the post-replacement draft, which the arm guarantees. Then arm the existing
  `TypeLeadPeel`, so Backspace and ⌘Z peel the lead exactly as today.
- Otherwise consume the Tab once as a no-op.
- Intercept before `.tabEditorAssist` / `applyTabEditorAssist`
  (`CaptureKeyCommandRouter.swift`, Controller), or Tab escapes editor focus.
- The old `#f⇥` reflex then yields byte-identical `#fix Fix ▌`.

> [!decision] return_grace On yes, a Return within 350 ms of the expansion (including a
> Return held by the submit guard) acts as the armed Tab and does not submit. Keep the
> window a single named constant. On no, Return on the armed state submits.

**Overtype on `=`/`x=` only.** Typed characters that match the next `overtype` character
case-insensitively are absorbed: the caret stays and the overtype advances. Any other
key ends absorption and types normally. Reuse the key-down hook and `canAbsorb` guards
of `absorbRequirementMarkerOvertypeIfNeeded` in Controller.

**`#` absorbs no letters**, because prose follows the marker. It absorbs exactly one
immediate Space, and only when the expansion appended the trailing space.

**Accelerators.** Underline the leading characters of the displayed name that match
`accelerator` case-insensitively. Task-type rows use
`CaptureTaskTypeMenuView.emphasizedName` via `CaptureTaskTypeMenuPresentation`;
Pomodoro-name rows use `CompletionRow` via `CompletionRowContent`. Keep the existing
query-match bold, and show no underline when the field is absent.

**Tests, docs, and gate.** Add hosted tests for each key path, the grace boundary, and
mixed-case overtype. Update `docs/capture-panel.md` and `docs/keyboard.md`. Use the same
CI gate as `mac-apply-peel`.

> [!decision] memory_expansion_record On yes, use `/sase_memory_write` to add
> `decisions:capture-expands-unique-type-prefixes`.
>
> - **Claim:** bob computes minimal-unique-prefix eligibility over configured types and
>   the Mac applies it after one typed character. Expansion is marker-only; Backspace
>   peels and ⌘Z restores the literal.
> - **Why, with rejected alternatives:** client-side row counting, the rewrite lane,
>   expand-with-lead, and letter absorption on `#`.
> - **Cost:** vocabulary drift changes prefixes.
> - **Evidence:** the research report and this epic's commits.
>
> Link `[[decisions:mac-capture-is-a-thin-client]]` and
> `[[decisions:theme-hide-is-recent-only]]`, then run `sase memory init`. On no, write
> nothing.

## Out of scope

- Opening the start-name menu on a bare `=`, which is the research's optional A7.
  Peeling `=fix` therefore lands on bare `=` and its start-next preview.
- Per-type configured accelerator keys.
- The rewrite-lane fallback.
- Any change to commit-time matching beyond the `exact_commit` decision.
- Automatic name minting by effective type.
