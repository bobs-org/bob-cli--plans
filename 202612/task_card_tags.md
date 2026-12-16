---
tier: epic
title: Task Card Tags stage for the %o tag catalog
goal: "From any Task Card, Bryan can add and remove one or more tags from the same
  closed catalog `%o:` uses. He stages the toggles and commits them with one Enter,
  which makes one write, one undo, and one notice. Group swaps behave like radio
  buttons, and tags owned by other writers refuse. The stage shows a byte-exact preview
  of the line, and shared vectors pin its bytes to capture's.

  "
decisions:
  card_key:
    ask: Which key should open the Tags stage from the Task Card?
    choices:
      g: Mnemonic "ta-g", the key Bryan proposed; card letters stay card-local
      o: The %o capture family letter; the card borrows a capture sigil letter
    default: g
    why:
      Per-tag accelerators carry capture muscle memory with either key; switching later
      is one constant
    answer: g
  batch_scope:
    ask: Should the Tags stage support counted and Task Link batches in v1?
    choices:
      batches:
        Every eligible target is edited in one gesture, with tri-state rows and skip
        lists
      single:
        Single-task only; on batches the Tags row is disabled with "one task at a time"
    default: batches
    why:
      The card contract says stages support counted targets; a single-task stage breaks
      that
    answer: batches
  hide_on_next:
    ask: "Allow adding #hide to a Next or WIP task, with a warning clause?"
    default: true
    why:
      A refusal would lecture; the consequence strip already says it skips its daily
      lane review
    answer: true
  mixed_cycle:
    ask: How should a mixed batch row cycle when toggled (applies only with batches)?
    choices:
      tristate: some, then all, then none, then leave as is (WAI-ARIA tri-state)
      unify:
        The first toggle makes every target match; the row can never return to
        leave-as-is
    default: tristate
    why: Only the tri-state cycle can return a row to "leave as is"
    answer: tristate
  decision_record:
    ask:
      Add a decisions-web record "Task Card tags toggle the %o catalog on existing
      tasks"?
    memory:
      - decisions
    default: false
    answer: true
phases:
  - id: tags-catalog-cli
    title: bob tags catalog report and capture placement doc fix
    depends_on: []
    size: medium
    description: "tags-catalog-cli: Add a read-only top-level `bob tags` command (bare
      runs `list`). It renders text and schema_version 1 JSON from capture's own catalog
      loader and shares capture-complete's accelerator function. Also fix the
      docs/capture.md sentence on tag placement.

      "
  - id: line-contract
    title: task_line_tags Rust line contract and shared vectors
    depends_on: []
    size: medium
    description: "line-contract: Add a pure Rust contract for catalog tags on one task
      line: read, apply, and refuse, plus a hide-ownership reader. It comes with
      tests/fixtures/task_line_tags/vectors.json, including a capture-parity class
      generated from the real capture writer.

      "
  - id: ledger-tags-api
    title: Ledger Tools api.taskTags catalog cache and clock resolver
    depends_on:
      - tags-catalog-cli
    size: small
    description: "ledger-tags-api: Add the additive `api.taskTags` v1 in
      bob-ledger-tools. It fetches `bob tags -f json` stale-while-revalidate, persists
      the last good report, falls back to the reserved five, and exposes the
      effective-clock resolver for nav.

      "
  - id: nav-twin
    title: JS twin of the line contract in navigation hotkeys
    depends_on:
      - line-contract
    size: medium
    description: "nav-twin: Port task_line_tags into a pure JS twin fragment in
      bob-navigation-hotkeys. Copy the vectors byte-for-byte, and add a parity test that
      checks them against the bob-cli canonical file and runs every vector group in JS.

      "
  - id: tags-stage-model
    title: Pure Tags stage model
    depends_on:
      - tags-catalog-cli
      - nav-twin
    size: medium
    description: "tags-stage-model: Build the DOM-free model. It covers rows, draft
      toggles, radio-like group swaps, tri-state batch rows, writer-owned refusals,
      accelerator and overtype handling, consequence clauses, diff chips, the line
      preview, and the per-target edit plan with the walk-resolving flag.

      "
  - id: tags-commit
    title: Guarded tag commit and walk settlement
    depends_on:
      - tags-stage-model
    size: medium
    description: "tags-commit: Commit a staged draft as one guarded write per note, with
      a commit-generation lock, preimage checks, editor transactions or Vault.process,
      the inbox route gate, and notices. Settle the ]s walk through a new explicit
      `tags` outcome kind.

      "
  - id: tags-stage-ui
    title: Tags row, key, stage UI, and plugin docs
    depends_on:
      - ledger-tags-api
      - tags-commit
    size: medium
    description: "tags-stage-ui: Add the Tags card row and header line, the card key,
      and the stage UI on the Type stage frame. The UI includes state wells, ghost clock
      state, diff chips, the consequence strip, the line preview, listbox ARIA, and the
      mobile fallback. Also update task-card docs, then build and sync.

      "
  - id: teach-copy
    title: Point capture's existing-task tag refusals at the card
    depends_on:
      - tags-stage-ui
    size: small
    description:
      "teach-copy: Once the card ships, change capture's existing-task `%o:` refusal
      copy to point at the Task Card key. Update the `capture.tags` configuration row
      and the cross-references in the capture docs."
proposed_by: bbugyi200.athena.research.6z.plan
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-16 12:30:21
status: wip
---

- **PROMPT:**
  [prompts/202612/task_card_tags.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/task_card_tags.md)

# Plan: Task Card Tags stage for the `%o` tag catalog

## Why

This epic works the vault task `^tag-task-card-opt`: "Add new (`g` or `T`?) option to
the Obsidian task card that allows you to add/remove one or more configured tags", using
the same tags the `%o` capture directive supports. This plan derives from the research
report `research:202612/task_card_tags/task_card_tags__final.md` (read through its
`file:explicit:d4c915bd8df072f52b59a78f` snapshot), which returned **BUILD**. Two
accepted decisions anticipated this surface in their reopen clauses.
`decisions:capture-percent-o-tags-tasks` reopens when "a second consumer of the tag
vocabulary appears", and `decisions:task-tags-expand-unique-matches` reopens when Bryan
wants "tags on existing tasks". The closed catalog guarantees correct spelling,
placement, and group exclusivity only once, at capture time. After that, every tag is a
hand edit, and the vault already shows the drift.

## Architecture (adopted from the report; do not relitigate)

- **bob-cli owns the meaning.** The vocabulary comes from a new read-only `bob tags`
  command. The line-edit contract is a new `task_line_tags` module plus shared vectors.
- **bob-ledger-tools** caches the catalog as `api.taskTags`, persists it, and exposes
  the effective-clock resolver.
- **bob-navigation-hotkeys** drafts the toggles and commits one guarded editor write.
  The write goes through a JS twin whose bytes the vectors pin to capture's.

A tag toggle is a single-line edit on the card's own target line. The card already makes
that class of write in JS through vector-pinned twins with guarded identity (Type,
snooze, priority). Cross-note writes are the ones that delegate to bob, as
`bob task relate` does. A bob-side writer would add spawn latency, break editor undo,
and fight open buffers. No `bob task tag` writer ships in v1; the Mac/CLI follow-up can
build one on the same Rust module.

## Governing decisions

- `decisions:capture-percent-o-tags-tasks`: one closed, ordered catalog. The reserved
  five (`agent`, `agent_plan`, `agent_research`, `off`, `on`) always parse, and the
  default adds `hide`. Bob-owned and deprecated spellings are never catalog names. Each
  group allows at most one tag per task. Capture stays new-task-only; this epic does not
  change capture grammar.
- `decisions:task-tags-expand-unique-matches`: accelerators are catalog facts (a claimed
  letter, else the shortest proving query). The card shows the accelerators Bob computes
  and never derives its own.
- `decisions:answering-advances-the-walk`: a resolving Task Card commit from the `]s`
  landing advances once. Everything else stays.
- `decisions:recurring-occurrences-walk-when-due`: a `^prj` walks in PROJECTS only when
  it lacks `#hide`, which is part of why `#hide` on `^prj` belongs to sync.
- `decisions:off-clock-follows-tag-then-note-default`: `#on` beats off spellings.
  Deprecated `#offclock` / `#off-clock` / `#untracked` count as Off, and writers emit
  only `#off`. The ghost state shows the inherited clock without writing it.
- `decisions:q-and-ctrl-bracket-mirror-esc`: in the stage, `q` and `Ctrl+[` follow Esc's
  layering. `q` types in the filter field and is never a badge.
- `decisions:theme-hue-is-config-pin-exempt-area-hash`: clients render the hue Bob
  reports, and tag pills do the same.
- `decisions:mac-capture-is-a-thin-client`: the Mac renders bob's refusal copy verbatim,
  so the copy change in `teach-copy` needs no Mac work.
- `decisions:bob-cli-releases-ride-a-daily-train`: never edit `Cargo.toml` versions or
  `CHANGELOG.md`. Every change here is additive, so no `!`.

## Requirements (the report's adjustments, adopted)

| #   | Requirement                                                                                                                                                                                                                                                                      |
| --- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| R1  | The card key is `g` by default (`card_key`); `T` is rejected. The row is labelled `Tags` and sits directly after Type.                                                                                                                                                           |
| R2  | "Add/remove one or more" means a staged draft committed with one Enter: one write per note, one undo, one notice.                                                                                                                                                                |
| R3  | The catalog comes from the read-only `bob tags`, cached as `api.taskTags`. The plugin never parses `capture.tags`.                                                                                                                                                               |
| R4  | Writer-owned refusals: `#hide` cannot be toggled on an open `^prj`. On ordinary tasks in a dated project, adding `#hide` is refused and removing it is allowed. Closed tasks are skipped like Snooze skips them.                                                                 |
| R5  | Groups behave like radio buttons. A swap replaces the old member and never writes both. Deprecated clock spellings count as Off members; adding Off writes `#off`; reading never rewrites them.                                                                                  |
| R6  | The card's vocabulary is closed too. Only catalog tags are editable, and bob-owned tags are never rows. Foreign tags appear in a read-only strip. A catalog tag already on the line always gets a removable row, even when unlisted. No tag creation and no typed-name backdoor. |
| R7  | The line contract lives in bob-cli (`task_line_tags` plus vectors, including a capture-parity class). The JS twin copies the vectors byte-for-byte.                                                                                                                              |
| R8  | The walk follows the resolving-commit rule only. Never stamp freshness; no lane, status, log, or ID changes.                                                                                                                                                                     |
| R9  | Batches follow the card's counted idiom (`batch_scope`).                                                                                                                                                                                                                         |
| R10 | `capture.tags` keeps its key name; its config row names both consumers. The existing-task refusal copy points at the card.                                                                                                                                                       |
| R11 | The decision record is out of scope by default (`decision_record`, memory carve-out).                                                                                                                                                                                            |

## Where the code contradicts the report (follow the code)

1. **Row order.** `plugins/bob-navigation-hotkeys/src/310-task-card-previews.js` builds
   rows in this order:
   `schedule, snooze, depends-on, blocks, links-to, linked-from, review-every, cancel, lane, theme`.
   Type is the last row, so "directly after Type" makes Tags the new last row. The
   report's "lane, theme, tags, cancel" order does not exist.
2. **ARIA pattern.** The Type stage (`352-picker-task-card-theme-stage.js`) sets no ARIA
   roles. The modal family's pattern is the listbox (`200-filtered-picker-modals.js`,
   `103-copy-card-modal.js`: `role=listbox`, options with `aria-selected`). The stage
   adopts that pattern (see `tags-stage-ui`).
3. **Walk plumbing.** Type commits deliberately clear `reviewOrigin` ("Type edits never
   advance the review walk"). Tags must keep it and call
   `settleReviewOrigin(kind, extraOutcome)` (350) with a new `tags` kind recognized by
   `reviewOutcomeResolves` (`538-review-walk-identity.js`).
4. **Agent-signature guard (R4 clause).** This guard applies only to signed agent
   callers of capture. The Obsidian card is a human surface with no agent signature, so
   the clause is dropped.
5. **Effective-clock resolver.** `taskEffectiveOffClock` exists only in bob-ledger-tools
   (`036-pomodoro-clock.js`), and nav cannot reach it today. `ledger-tags-api` must
   expose it.
6. **Fragment caps.** `350-picker-task-card.js` (945 lines),
   `352-picker-task-card-theme-stage.js` (974), and `536-plugin-review-advance.js` (994)
   are within about 60 lines of the 1000-line cap. New code goes in new fragments; those
   files get one-line hooks at most.
7. **`#hide` ownership, precisely** (`src/native/projects/{model,sync}.rs`,
   `docs/projects.md`):
   - On an open `^prj` in a non-terminal project, sync owns `#hide` in every case. A
     future date forces exactly one; otherwise the surfacing rule adds or removes it.
   - On ordinary tasks, sync strips whole-token `#hide` only when
     `project_schedule_for_sync` yields a schedule (an open `^prj` with frontmatter
     `scheduled` or an inline `[scheduled::]`, in a non-terminal status) and the task
     has fewer than two scheduled fields.
8. **Tag placement bytes.** Verified live:
   `bob capture --dry-run -f json 'Probe tag placement %f %o:off'` writes
   `… Probe tag placement [fresh:: D] [created_at:: …] #off [created::D]`.
   `docs/capture.md` ("Tags go after the task text and before `[created::]`, priority,
   `[scheduled::]`, the fresh stamp, and the block ID") is wrong about the fresh stamp.
9. **Mac copy.** bob-mac-capture contains no copy of the existing-task refusal string;
   only bob-cli tests pin it.
10. **`bob themes`** is a hidden alias of `bob types`. Ledger Tools' `api.themes` spawns
    `bob themes list -a -f json` through `bobSpawnJson`, which is the model for
    `api.taskTags`.

## Open questions settled here (not reviewer decisions)

- **Agent consequence copy:** tense-safe only ("shows in bob agents requests"). The card
  never probes `agents.writer`.
- **Reset control:** none in v1. Esc discards the draft, and reopening is cheap. The
  model still tracks the original state, so a row toggled back to its original state
  writes nothing.
- **ARIA:** the listbox pattern, per correction 2.

## Cross-repo working rules

- **bob-cli** phases (`tags-catalog-cli`, `line-contract`, `teach-copy`) work in this
  repository. Run `cargo test` for the touched modules, `just docs-gen` when help
  changes, and `just docs-check`. Never touch `Cargo.toml` versions or `CHANGELOG.md`.
  Follow `cli_rules.md`: alphabetical options, a short alias for every long option, and
  a bare group may default only to its flag-only, read-only member.
- **bob-plugins** phases open the linked repo with `/sase_repo`
  (`sase repo open bob-plugins`) and read its `AGENTS.md` first. Edit `src/` fragments
  only, keep each at or below 1000 lines, register new fragments in `src/fragments.json`
  in dependency order, run `npm run build`, `npm test` (or the relevant targeted scripts
  plus `npm run build:check`), and `npm run docs:check` when docs change. Follow the
  repo's version convention. Finish with `bob plugins sync`, following AGENTS.md exactly
  if sync refuses.
- Plugins deploy on sync, but bob-cli ships on the daily train. `bob tags` may therefore
  be missing from the installed `bob` for a day. Treat the plugin's "unrecognized
  subcommand" result as _unavailable_: quietly keep the persisted or fallback catalog,
  and show no error notices.

---

## Phase `tags-catalog-cli`: `bob tags` catalog report (bob-cli)

**Command.** Add a top-level `bob tags` group in the _Tasks and projects_ help section,
in alphabetical order between `relations` and `task`. Its only member is `list`, which
is read-only and flag-only; bare `bob tags` runs `list`. Model the help shape on
`bob relations` and `bob types` in `src/runner.rs` `SUBCOMMANDS`:

- The about line is "List the task tags `%o:` and the Task Card can write".
- The long about states "Bare `bob tags` runs the read-only list."
- Include examples, and finish with "See docs/capture.md#tags".

The only option is `-f, --format <text|json>` (default `text`). Add a command-catalog
row in `src/native/catalog/table.rs`
(`reads("tags-list", &["tags", "list"], "Task tags", …, Presentation::Report, …)`).

**One source of truth.** Build the catalog through the same entry point capture uses
(`config::capture::load_task_tags_config` / the loader that threads
`TaskTagCatalog::configured` into parsing). Never re-implement its rules. An empty
`tags: []` yields zero listed rows plus the five reserved built-ins unlisted. The
loader's warnings pass through unchanged.

**Accelerators.** `shortest_tag_query` is private in
`src/native/capture_complete/auto_apply.rs`. Lift it into a `pub(crate)` catalog fact,
for example `TaskTagCatalog::accelerator(&entry)` in `src/native/task_tags.rs`, and have
both `decorate_task_tag` and `bob tags` call it. Listed rows carry it; unlisted rows
carry `null`.

**JSON (schema_version 1)**, with the hue spelling capture-complete's JSON already uses:

```json
{
  "schema_version": 1,
  "source": "builtin",
  "tags": [
    {
      "name": "agent",
      "tag": "#agent",
      "description": "…",
      "accelerator": "a",
      "origin": "builtin",
      "group": "agent",
      "hue": "violet",
      "listed": true,
      "reserved": true
    }
  ],
  "deprecated": [
    { "name": "offclock", "tag": "#offclock", "group": "clock", "rewrite": "off" }
  ],
  "bob_owned": [
    { "name": "task", "tag": "#task", "owner": "capture writes `#task` on every task" }
  ],
  "warnings": [{ "message": "…" }]
}
```

- `source` is `config` when the key is present.
- `deprecated` comes from the `BOB_OWNED_TAGS` entries with a `rewrite`.
- `bob_owned` holds the rest.

**Text output.** A colored table with the accelerator badge, `#tag` in its hue, the
group, and the description. Unlisted reserved tags appear dimmed under an "Also parses"
line, and warnings appear last. Use `src/native/style.rs` and honor the existing
no-color conventions.

**Doc fix.** Correct the `docs/capture.md` "Writing" sentence to the verified bytes:
tags go after the task text and any leading `[fresh::]` / `[created_at::]` stamps, and
before `[created::]`, priority, `[scheduled::]`, and the block ID. Re-probe with a
temp-vault `bob capture --dry-run -f json` before writing it. In "Configuring the
catalog", mention `bob tags` for inspecting the effective catalog. Add the JSON shape to
`docs/reference/json-outputs.md` and add any generated CLI reference page through
`just docs-gen`.

**Tests**

- JSON snapshot for the built-in catalog.
- A disposable `BOB_CONFIG_FILE` matrix: key missing, `tags: null`, `tags: []`,
  malformed entries, case-duplicate names, slashed names, a type-name collision, and a
  list that omits `hide`.
- Accelerator parity: for the seed catalog and a personal-tag catalog, every listed
  row's `bob tags` accelerator equals the capture-complete TAGS-menu accelerator on an
  empty `%o:` query in a new-task draft.
- Help snapshot fixtures.

Commit: `feat(tags): add bob tags catalog report`.

## Phase `line-contract`: `task_line_tags` contract and vectors (bob-cli)

Add a pure, I/O-free module, `src/native/task_line_tags.rs` or a directory with a
`vectors.rs`, following `src/native/snooze/vectors.rs`.

**`read(line, catalog)`** reports:

- the present catalog tags, with byte spans;
- group members, using or sharing the boundary rules of `clock_tags::line_clock_tag` and
  `agent_tags::line_tag_spans` (deprecated clock spellings count as Off members);
- foreign tags, for the read-only strip;
- bob-owned tags, which are never editable;
- protected occurrences, which are neither "present" nor removable.

A tag is present when its token matches the catalog name ignoring ASCII case and is a
whole token. `#hide/sub` and `#hidden` are different tags. Protected ranges are code
spans, wikilinks and embeds, Markdown links, and inline fields (`[k:: …]`, `(k:: …)`).

**`apply(line, catalog, edits)`**, where edits are ordered adds and removes and a swap
is remove-then-add within a group:

- **Insert slot.** Insert after the task text, any leading Bob stamp run (`[fresh::]`,
  `[created_at::]`), and any catalog tags already clustered there. Insert before
  `[created::]`, other Tasks/Dataview or emoji fields, and the `^id`. Adds go in edit
  order. Tags hand-typed at the lead (`- [ ] #task #off Walk`) are read and removable;
  new adds still go to the tail slot.
- **Event Task rows.** Take the layout from `src/native/event_task.rs` and the gcal
  writer. Use the suffix slot and never write inside the bold Google-owned span.
- **Swap in place** when the old member is a standalone token, so marking order is kept.
- **Removal** deletes the token plus at most one adjacent space. Every byte outside that
  range stays identical, including double-spaced field runs and punctuation.
- **Groups.** Removing Off removes every member, deprecated spellings included. Adding a
  group member removes all other members, including conflict lines that carry both `#on`
  and `#off`.
- **No-op edits** return the input bytes exactly. The function works on the line without
  its terminator and preserves a trailing `\r`. Callers splice; nothing splits and
  rejoins a note.
- **Equivalence proof.** Reparse the result and assert that the checkbox status,
  `#task`, every field key and value, the block ID, and every non-target span are
  unchanged. Otherwise refuse with `unfamiliar_layout` ("edit the line by hand").
- **Protected-only removal.** Removing a tag whose only occurrences are protected
  refuses with "inside a link or field · edit the source".

**`hide_owner(note_text, line_index) -> Option<Prj | DatedProject>`** encodes correction
7 by reusing the projects model (`TaskSchedulePolicy`, `project_schedule_for_sync`, the
`^prj` detection), never a copy of it. If no single-note parse entry point exists, add a
minimal one. Inputs are the whole note text, frontmatter included, so the JS twin can
evaluate the same function.

**Vectors** live in `tests/fixtures/task_line_tags/vectors.json` with groups `read`,
`apply`, `refuse`, `hide_owner`, and `capture_parity`. The Rust vectors test rejects
unknown groups.

- `capture_parity` entries hold a capture input and capture's real `task_line`. Generate
  them through the in-process capture writer with a pinned clock. The test strips the
  tags with `apply(remove…)` and asserts that `apply(base, adds in typed order)`
  reproduces capture's line byte-for-byte.
- Generate expected values from real outputs, never from docs prose.
- Coverage: placement after stamp runs; clustering; removal spacing; block IDs and
  ID-less lines; `^prj` lines; lead tags; Event Task rows; lookalikes in code, links,
  and fields (`#office`, `#hide/sub`, `#Hide`); deprecated spellings; `#on`+`#off`
  conflict lines; CRLF and mixed endings; no-op byte equality.

Out of scope: refactoring capture's writer or Bob's ad-hoc splices (follow-up).

Commit: `feat(tasks): add the task-line tag contract and shared vectors`.

## Phase `ledger-tags-api`: `api.taskTags` v1 (bob-plugins / bob-ledger-tools)

Add a new fragment next to `279-plugin-task-theme-api.js`, plus a `fragments.json`
entry. It provides an additive `api.taskTags` v1 on the Ledger Tools API and is
documented in `docs/develop/plugin-apis.md`:

- **`fetch()`**: stale-while-revalidate, modeled on `apiThemesFetch`. It allows one
  spawn in flight with shared callers and never rejects. It spawns `bob tags -f json`
  through `bobSpawnJson` with the themes path, vault, timeout, and buffer resolution,
  and spawns only on desktop (`Platform.isDesktopApp`).
- **`snapshot()`**: synchronous and never null. It returns
  `{ report, source: "live" | "persisted" | "fallback", fetchedAt }`.
- **`onChange(cb)`**: returns an unsubscribe function and fires when a fetch changes the
  report.
- **`available()`**.
- **Persistence.** Save the last good report into plugin data with the existing
  `saveData` pattern. Ignore it on an unknown `schema_version`.
- **Fallback** is the five reserved built-ins. Keep it as a checked-in JSON fixture
  generated from `bob tags -f json` with a config listing exactly those five, plus a
  parity test against bob-cli that is skipped when no checkout exists (the
  `bob-cli-checkout.cjs` / `BOB_CLI_SKIP` pattern).
- **Old bob.** An unrecognized-subcommand result means _unavailable_: no notices.
- **`effectiveClock(path, line)`**, or the closest-fitting existing namespace. It wraps
  `taskEffectiveOffClock` (`036-pomodoro-clock.js`) and returns
  `{ clock: "on" | "off", source: "tag" | "note" | "default", sourceName }` so nav can
  show `◌ inherited · love`. Read the resolver first and adapt the shape to what it
  really knows.

Tests: harness tests with `scripts/fake-bob.cjs` covering live, stale, persisted
restore, fallback, unknown command, and desktop-only behavior. Then build, test, and run
`bob plugins sync`.

## Phase `nav-twin`: JS twin of the line contract (bob-plugins / bob-navigation-hotkeys)

- Add a new twin fragment in the `01x` twin block (for example
  `018-task-line-tags-twin.js`; use a free prefix). It is a pure JS port of `read`,
  `apply`, the refusals, and `hide_owner`, uses no Obsidian APIs, and is exported for
  tests through the plugin's exports fragment.
- Copy `tests/fixtures/task_line_tags/vectors.json` byte-for-byte to
  `plugins/bob-navigation-hotkeys/scripts/fixtures/task_line_tags/vectors.json`.
- Add `scripts/test-task-line-tags-twin.cjs`, modeled on
  `scripts/test-snooze-model-twin-copies.cjs`. It checks that:
  1. the copy equals the canonical bob-cli file (skipped under `BOB_CLI_SKIP`);
  2. every group passes in JS, including `capture_parity`;
  3. the fragment precedes its consumers and appears verbatim in the built `main.js`.
- Wire it into `npm test`, build, and sync.

## Phase `tags-stage-model`: pure stage model (bob-navigation-hotkeys)

Add a new DOM-free fragment in the 31x card-model block (for example
`317-task-card-tags-stage.js`; split it if it nears the cap).

**Inputs**

- the `bob tags` report shape;
- the session targets: path, line, raw line, note text, closed flag, and landed flag;
- an injected `effectiveClock` function;
- the review context: whether a `]s` landing exists, and its tier.

**Outputs**

- **Rows** in stable catalog order, never sorted by state. Each row holds `name`, `tag`,
  `accelerator` (from the report), `description`, `hue`, `group`, a `state`
  (`none | present | mixed | disabled`), `presentCount`, `ghost`, `disabledReason`, and
  `annotation` (`+ add`, `− remove`, `↔ replaces #agent`, `+ on 3 of 5`). A catalog tag
  present on a target but unlisted still gets a removable row. Foreign tags go in a
  read-only strip, and bob-owned tags are never shown.
- **Draft semantics.**
  - A group toggle stages the removal of the other present members.
  - Re-toggling a swapped-in row clears the group; it does not bring back the old
    member, and the diff chips must make that visible.
  - Deprecated spellings count as Off members.
  - `Ctrl+D` stages removal of every present editable tag.
  - A row whose net change is zero writes nothing.
- **Disabled reasons** (R4):
  - On `hide_owner = Prj`, `#hide` reads "bob projects sync owns #hide on ^prj".
  - On `DatedProject`, adding `#hide` reads "bob projects sync strips #hide in dated
    projects"; removing it is allowed.
  - Closed targets are skipped and listed. A single closed target makes the stage
    unavailable, with a reason.

> [!decision] hide_on_next = no Adding `#hide` to a Next or WIP target is also disabled,
> with "Next/WIP tasks stay visible · release first", and the "stays Next · skips its
> daily lane review" consequence clause is not built.

- **Batches.**

  > [!decision] batch_scope = batches For counted and Task Link sessions, every eligible
  > target is edited. Ineligible targets are skipped per tag with listed reasons. Mixed
  > rows cycle per `mixed_cycle`. Adding an agent tag to two or more targets sets
  > `confirmArmed`, so a second `↵` is required.

  > [!decision] batch_scope = single The model reports the stage as unavailable for more
  > than one target, with "one task at a time". The tri-state, skip-list, and
  > `confirmArmed` logic is not built.

- **Typed query.** Filtering uses capture's ranking (claimed accelerator → exact →
  prefix → `_`/`-`/`/` segment → substring, catalog order within a rank).
  - A query equal (ignoring case) to an enabled row's report accelerator toggles that
    row, clears the query, and flashes the row.
  - Continuation keys of the toggled name are absorbed, as with capture's overtype.
  - A filter match never auto-toggles.
  - A disabled row's accelerator flashes the row and its reason and never reaches
    another tag.
  - Acceptance:
    - typing any listed name in full toggles exactly that tag, once (`hide`, `off`, and
      `agent_plan`, the last of which passes through `agent`'s accelerator `a`);
    - `g h ↵`, `g r ↵`, `g o f ↵`, and `g r h ↵` do what the report states on the seed
      catalog.
- **Consequences**: at most three clauses, using the report's copy table verbatim where
  it applies.
  - `+#hide` reads "leaves walks, plan counts, and pull-in offers". On a resolving
    landing it adds "· walk moves on"; on Next/WIP it adds "stays Next · skips its daily
    lane review".
  - The agent clauses are tense-safe.
  - Clock clauses name the inherited source.
  - Event Tasks read "your clock tag now wins over Google's".
  - Recurring tasks read "carries to each next occurrence".
  - A configured description may add to a safety clause but never replace it.
- **Diff chips** show the full pending change, including rows outside the filter. Hints
  read `↵ apply N changes` or `nothing to apply`.
- **Edit plan.** For each target the plan holds
  `{ path, line, before, after, skipped?, refusal? }`, built with the twin's `apply`. It
  also holds a line preview with inserted and removed ranges: the full line for one
  target, and the first target plus `+N more` for batches. `resolvesWalk` is true only
  when the landed target gains a newly effective `#hide` and the tier is not PRE/POST.

Tests: unit tests for every item above, including the report's stage-model list
(accelerator toggles, overtype, group swaps and re-toggle, tri-state cycle, the
unlisted-present row, writer-owned disables, closed skips, the agent double-`↵`, and
disabled-accelerator flashes).

## Phase `tags-commit`: guarded commit and walk settlement (bob-navigation-hotkeys)

Add a new fragment (for example `353-picker-task-card-tags-commit.js`) with at most
one-line hooks in 350/352/536.

- **`applyTaskCardTagsDraft(plan)`.** Take a commit-generation lock before any `await`,
  using the pattern of `applyTaskCardThemeChoice`. Held keys, repeats, and duplicate
  dispatch never write twice, and replies that arrive after Back are dropped
  (`isCurrent`).
- **Per target.**
  - Check the preimage against the exact current line. Identical twin lines are
    disambiguated through the whole snapshot, as other card writes do.
  - A stale line refuses with the card's usual notice, and nothing is written to that
    note.
  - An open note gets one editor transaction, so single-note edits take one `Ctrl+Z`.
  - A closed note goes through `app.vault.process`, with a synchronous preimage check
    inside the callback and the exact line endings.
  - Only the target line's bytes are spliced.
- **Sessions.** Counted sessions write every eligible target in one gesture. Task Link
  sessions reuse the Type stage's link-session target resolution, without its ledger
  relocation.
- **Inbox targets** go through `runInboxRoutedCommit`, as in `390-picker-roll-write.js`.
  If the route fails after the edit is saved, the notice says so. A cancelled route gate
  restores the draft.
- **Never** stamp freshness, change lane or status, write logs, or mint IDs.
- **Notice:** `🏷 #agent_research added · #hide removed`. Batches name their skips.
- **Walk.** Unlike Type, keep `reviewOrigin` and settle through
  `settleReviewOrigin("tags", { hideAdded })`. Add a `tags` kind to
  `reviewOutcomeResolves` (`538-review-walk-identity.js`). It resolves only when
  `hideAdded === true`, the tier is not PRE/POST, and the landed row is among the
  written targets. Check per tier (including RECURRING and PROJECTS) that `#hide` really
  removes the row from the walk queue, and return `false` wherever it does not.
- **Card-row Ctrl+D** (clear every editable tag) reuses this path with a model-built
  plan.

Tests (nav harness):

- one transaction and one undo;
- stale preimage refusal;
- `]s` + `+#hide` advances exactly once, while `+#agent`, `−#hide`, clock edits, and
  no-ops stay;
- no freshness stamp;
- the `Vault.process` path with CRLF;
- route-gate cancel;
- the double-submit lock;
- a late reply after Back.

## Phase `tags-stage-ui`: row, key, stage, docs (bob-navigation-hotkeys)

- **Card row** (310): `id: "tags"`, `kind: "property"`, label `Tags`, placed last,
  directly after Type.
  - The detail shows hue pills of the present catalog tags, or `none · g to add`, or
    `mixed · N tasks`.
  - The row is deletable when an editable catalog tag is present.
  - Availability reasons come from the model.
- **Header** (320): a Tags line under the Type line, with
  `.bob-task-card-theme-pill`-style pills. Pills always show `#` text, so color is never
  the only signal.
- **Key** (314): add the decided key to the unmodified action-key class and dispatch.
  Enter on the row also opens the stage. Verify the key collides with nothing on the
  card.
  > [!decision] card_key = o Use `o` instead of `g` in the key model, the badges, the
  > empty-state detail (`none · o to add`), the docs, and the `teach-copy` wording.
- **Stage UI** (a new fragment, for example `354-picker-task-card-tags-stage.js`), built
  on the Type stage frame without its ledger relocation. It covers the model's rows and
  nothing more:
  - **Row anatomy:** badge · state well (`☐`/`☑` ungrouped, `○`/`◉` grouped, `◐` mixed,
    `⊘` disabled with its reason; `#hide` uses the existing eye-off glyph) · hue pill ·
    muted description · annotation.
  - **Ghost clock state:** `◌ inherited · love`.
  - **Footer:** diff chips, then the consequence strip, then the line preview (inserted
    tokens underlined, removed tokens struck), then adaptive hints.
  - Nothing is highlighted on open.
- **Keys**, per the report's table:
  - `Space` or a click toggles the highlighted row.
  - `↑`/`↓` and `Ctrl+P`/`Ctrl+N` move the highlight.
  - `↵` applies the draft. With nothing staged and a highlighted row, it toggles that
    row and applies. With nothing staged and no highlight, it shows "nothing to apply".
  - `Ctrl+D` stages removal of every present editable tag.
  - Backspace on an empty query, or Back, returns to the card and discards the draft.
  - Esc, `q`, and `Ctrl+[` clear a non-empty query first, then back out one layer.
- **Accessibility.**
  - Rows use `role=listbox` with `aria-multiselectable=true`; each row is `role=option`
    with `aria-selected`.
  - Mixed rows say "mixed, 3 of 5" in their accessible name.
  - A polite live region announces the net change.
  - Focus is visible in both themes, reduced motion is respected, and tooltips contain
    no `::`.
- **Mobile and no bob:** render from `api.taskTags.snapshot()`. With
  `source: "fallback"`, the footer reads `bob unavailable · showing built-in tags`.
  Writes still work because the twin is pure JS.
- **Styles** go in the plugin's stylesheet, using existing tokens.
- **Docs** (bob-plugins):
  - `docs/task-card.md` gets the gestures row, a Tags section (rows, keys, groups,
    batches, refusals, the walk sentence, the mobile fallback), and Tags in the
    property-hub list.
  - Update `docs/bob-navigation-hotkeys.md` if it lists card keys.
  - Run `npm run docs:check`.
- **Validation.** Add an e2e if the repo's `scripts/obsidian-*-e2e.cjs` harness covers
  the Task Card. Otherwise run a manual pass in a disposable vault: light and dark
  themes, a narrow viewport, keyboard only, and, before saving, predicting which tags
  will remain. Build, test, and run `bob plugins sync`.

## Phase `teach-copy`: point capture refusals at the card (bob-cli)

- In `src/native/task_tag_policy.rs`, change `existing_task_error` and the "files under
  an existing task" variant from "edit the task line to add #x" to wording that names
  the card key, for example "… — press `g` on its Task Card (or edit the line) to add
  #x".
- Update the pinned strings in `task_tag_policy.rs` tests,
  `src/native/capture_complete/tests/directives.rs`, and any CLI test. Search for the
  exact phrase; `tests/cli/capture/capture_type_marker.rs` asserts a different clock
  message and should stay. No Mac change is needed (correction 9).
- In `docs/reference/configuration.md`, make the `capture.tags` row name both consumers:
  `%o:` and the Task Card Tags stage.
- In `docs/capture.md`, have the "New tasks only" paragraph send existing-task tagging
  to the Task Card. Update `docs/reference/mac-capture/task-tags.md` if it says to edit
  the line.

Commit: `fix(capture): point existing-task tag refusals at the Task Card`.

## Memory

> [!decision] decision_record = no No memory is written. The report's ready-made
> decision draft (cld §6.4) stays in the research sidecar. Phase workers record a
> `PROPOSED FOLLOW-UP:` on their phase bead instead of editing memory.

> [!decision] decision_record When the epic lands, use `/sase_memory_write` to add one
> accepted `decisions` strand, "Task Card Tags Toggle The %o Catalog On Existing Tasks".
> Its claim covers the closed vocabulary, the staged single commit, radio groups,
> writer-owned refusals, the twin-with-vectors architecture, and the walk rule. Do not
> edit the two existing records, which are immutable; their reopen clauses already point
> here.

## Out of scope and follow-ups

- Capture tagging of existing tasks (`@route:id %o:`, the Mac counterpart). It needs its
  own decision record and would bring a `bob task tag` writer built on `task_line_tags`.
- Moving Bob's ad-hoc tag splices onto `task_line_tags`: `gcal::add_unacked_tag`,
  `projects::remove_all_task_tags`, and others.
- A `#hide` reader-drift check (whole-token vs substring across the `docs/plan.md`
  readers).
- `slot: lead` checklist tags, per-tag colors or an `#agent` editor mark, clicking live
  tag glyphs to toggle them, and a dedicated Obsidian command.
