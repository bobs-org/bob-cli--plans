---
tier: epic
title: Agent-signed record notes
goal: "When an agent adds a first-level note to a dated album record through bob, the
  note's italic lead names the agent right after the write minute (`*2026-12-11 11:22 ·
  🤖 research.91.grk* — body`). Bob takes the name from environment variables listed in
  host config and ships with the list empty, so bob has no SASE coupling. Human notes
  keep today's exact bytes. Every reader (bob-cli, Bob Ledger Tools, Bob Mac Capture)
  understands the signed lead before Bryan's config turns the feature on.

  "
decisions:
  lead_glyph:
    ask: How should the agent name appear inside the italic lead?
    choices:
      robot: "`*STAMP · 🤖 NAME*`, so one glance tells agent lines from Bryan's"
      name_only:
        "`*STAMP · NAME*`; quieter, but a bare ` · word` interior becomes the signer"
    default: robot
    why:
      🤖 makes the line self-explaining and gives all three parsers an unambiguous
      sentinel
    answer: robot
  ai_agent_fallback:
    ask:
      Should Bryan's config list AI_AGENT after SASE_AGENT_NAME, so agents run outside
      SASE also sign?
    default: true
    why:
      Its value (claude-code_…_agent) passes the name grammar, and Bryan's own shells
      never set it
    answer: true
  sign_canonical:
    ask:
      Should agent runs also sign input that already has an unsigned `*STAMP* — body`
      lead?
    default: false
    why:
      Signing pasted history would invent provenance and break idempotent
      copy-between-records
    answer: false
  memory_feature_record:
    ask:
      After rollout, add a decisions record and a glossary term for agent-signed record
      notes?
    memory:
      - decisions
      - glossary
    default: false
    answer: false
  memory_record_writes:
    ask:
      Add vault guidance saying agents write record notes only through bob, never by
      editing files?
    memory:
      - obsidian.md
    default: false
    answer: true
phases:
  - id: plugins-reader
    title: Ledger Tools reads signed record-note leads
    depends_on: []
    size: small
    description: "plugins-reader: in bob-plugins, make the record-links stamp regex
      accept the optional signer interior, so Links-cabinet neighbour dates and snippets
      keep working on signed notes. Add fixture tests, rebuild, and deploy with `bob
      plugins sync`.

      "
  - id: mac-reader
    title: Mac Capture previews render signed leads
    depends_on: []
    size: small
    description: 'mac-reader: in bob-mac-capture, have RecordNoteStampLead return an
      optional actor, show it as a quieter run inside the muted lead, give VoiceOver
      "stamp, agent NAME, body", and test both forms. Gated by exact-SHA macOS CI.

      '
  - id: cli-engine
    title: bob-cli signer config, resolver, lead grammar, and records CLI
    depends_on: []
    size: medium
    description: "cli-engine: add the `agent.name_env` config block, a generic resolver,
      the tolerant signed-lead reader, and the signing writer. Thread the signer through
      the records planners into `bob records new` and `bob records update -n`, keep tidy
      from ever signing, add the additive JSON field and warnings, and update
      records/config/JSON/vault-format docs. Capture call sites pass no signer yet.

      "
  - id: cli-capture
    title: bob-cli capture surfaces sign record notes
    depends_on:
      - cli-engine
    size: medium
    description: "cli-capture: resolve the signer once per capture invocation, and only
      when record intents exist. Thread it through the capture commit, dry-run, parse,
      and complete record planners so preview bytes equal commit bytes. Add the additive
      capture JSON field, update capture docs, and bench the record-touching keystroke
      lanes before and after.

      "
  - id: rollout
    title: Turn the feature on in Bryan's config
    depends_on:
      - plugins-reader
      - mac-reader
      - cli-capture
    size: small
    description:
      "rollout: add the `agent.name_env` block to the chezmoi-managed bob config,
      smoke-test signed and unsigned output with a freshly built bob against a scratch
      vault, apply per the chezmoi repo's rules, and do any accepted memory work."
proposed_by: bbugyi200.apollo.research.91.plan
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-11 11:58:21
status: wip
---

- **PROMPT:**
  [prompts/202612/agent_signed_record_notes.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/agent_signed_record_notes.md)

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                                                  | Why                                                                                                                                                                                                                             |
| ------------ | ------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| derives-from | research:202612/record_note_agent_leads/record_note_agent_leads__final.md | The lead researcher's consolidated report (verdict BUILD). It supplies the stored grammar, the config-gated detection, the writer conformance vectors, the reader changes in three repos, and the ship order this epic follows. |

<!-- sase:links:end -->

# Plan: Agent-signed record notes

## Context

This epic completes the vault task `^agent-names-in-record-notes` in `bob.md`: "Make it
so sase agent names get added (after the datetime somewhere) to record notes when agents
add note bullets!" Bryan had two constraints: bob must stay decoupled from SASE, and
detection should use environment variables named in Bob's config.

It builds the recommended solution from the research report
`research:202612/record_note_agent_leads/record_note_agent_leads__final.md` (verdict
**BUILD**). It adopts the report's requirement adjustments as the baseline:

1. **The variable's value is the name.** A configured variable counts only for its
   value. `SASE_AGENT=1` cannot say _which_ agent ran, so Bryan configures
   `SASE_AGENT_NAME`, never `SASE_AGENT`.
2. **Off by default.** Bob ships an empty list: no `SASE_*`, `AI_AGENT`, or `BOB_*`
   agent variable appears anywhere in Rust. Without config, output is byte-identical to
   today.
3. **The name goes inside the italic lead**, after the minute, separated by `·`, before
   the closing `*`.
4. **v1 scope:** first-level ordinary notes in `dated_notes: true` albums, written by
   `bob records new`, `bob records update -n`, and capture `@album/…` create and update.
   Nested children, `- #Section` group children, undated albums, task Work Logs, and
   notebooks keep today's bytes.
5. **The label records who filed the note; it does not authenticate them.** Direct file
   edits bypass it.
6. **No backfill, ever.**
7. **No new CLI flags and no privileged env var in v1.** List order is the override.
   `env -u SASE_AGENT_NAME bob …` turns signing off for one command.

The report's open questions Q2, Q5, and Q6 are settled here at its recommended defaults.
The plan-decision cap is five, so those slots went to the higher-impact questions above:

- **Q2:** the config key is `agent.name_env`.
- **Q5:** the JSON gains the additive `agent` field in v1.
- **Q6:** no CLI flag and no `BOB_AGENT` override.

Governing decisions: `decisions:task-log-entries-are-stamped-at-write` (the template:
stamp at write, one stamp per gesture, strict writers and tolerant readers, never
backfill), `decisions:mac-capture-is-a-thin-client` (bob owns validity and bytes, the
Mac only renders, JSON grows additively),
`decisions:capture-keystrokes-have-latency-budgets` (capture changes name their lanes
and bench before and after), `decisions:task-block-anatomy` (display never changes
bytes), `decisions:record-section-bullets-select-record-h2s` and
`decisions:record-plus-names-a-sibling` (section and `+stem` semantics stay unchanged),
and `decisions:bob-cli-releases-ride-a-daily-train` (no `Cargo.toml`/`CHANGELOG.md`
edits; this is an additive `feat`, not `!`).

### Verified against the code (and where it adds to the report)

- The writer has one choke point. `stamp_note_text` (`src/native/records/note_stamp.rs`)
  is called only from `render_note_bullet` (`src/native/records/render.rs`). That
  function receives `note_stamp: record_type.dated_notes.then_some(stamp)` from the
  create planner (`plan.rs`, `RecordCreateRequest`) and the update planner (`plan.rs`,
  `PlanUpdateRequest`). Construction sites:
  - `records/cli.rs`: new, `update -n`, and the `-i` envelope path, which passes no
    notes
  - `records/show.rs`: passes no notes
  - `capture_record.rs`: parse/preview
  - `capture/record_note.rs`: commit
  - `capture_complete/records.rs`, through `resolve_record_intents_with_catalog`
- `classify_canonical` reads byte offsets (16 stamp bytes, then `*` and `—`). So today's
  bob would stamp a signed lead a second time. The reader change must land in the same
  bob-cli change as the writer.
- `records tidy` (`restamp_dated_notes` in `notes_section.rs`) rewrites only date-colon
  leads, into `*date time* — body`. It never signs, and once the classifier accepts
  signed leads, tidy leaves them untouched.
- `RawConfig` (`src/native/config/mod.rs`) has no `deny_unknown_fields`, so an older bob
  ignores a new top-level `agent:` block. The release order between bob-cli and chezmoi
  is therefore forgiving. `records:` must not be used as the key, because a leftover
  `records:` key is ignored (`docs/records.md`).
- **One more bob-cli reader, not in the report:** album PDF editions
  (`apply_dated_note_leads` in `highlights_ref/note_snapshot/album_projection.rs`). It
  restyles only legacy `YYYY-MM-DD: rest` leads. A canonical lead, signed or not,
  renders as plain emphasis, so it needs no change. This confirms that the signature
  survives without plugins.
- External readers, confirmed on `origin/master`:
  - bob-plugins: `RECORD_LINK_INDEX_ITALIC_STAMP` in
    `plugins/bob-ledger-tools/src/242ib-plugin-record-links-model.js` (neighbour dates
    and snippet strip).
  - bob-mac-capture: `Sources/CaptureCore/RecordNoteStampLead.swift`, a positional split
    used by `RecordNotePreviewView.swift`.
  - The italic-lead regexes in `123-lane-walker-footer.js`, `542-lane-walk-model.js`,
    and `135-freshness-rotten-log.js` parse **task logs**, which v1 never signs. They
    are out of scope.
- The chezmoi source for Bryan's bob config is the plain file
  `home/dot_config/bob/config.yml` in the chezmoi linked repo. It has no `agent:` key
  today.
- `src/native/plugins/deploy.rs` `current_agent()` reads `SASE_AGENT_ID`, which SASE
  never sets. That bug is already filed as `bob-cli-x1` and stays a follow-up.

## Shared contract (all phases)

### Stored grammar

```text
- *YYYY-MM-DD HH:MM* — body                      (human, unchanged)
- *YYYY-MM-DD HH:MM · 🤖 NAME* — body            (agent)
```

- `·` is U+00B7 with one space on each side, the same as the Schedule Log interior.
- 🤖 is exactly U+1F916 with no U+FE0F. It is fixed, not configurable, and is the parser
  sentinel.
- The em dash hinge `—` is unchanged.
- Reader grammar, identical in all three repos:
  `canonical := "*" STAMP [ " · 🤖 " NAME ] "*" " — " BODY`. BODY is nonblank. Any other
  ` · …` interior stays non-canonical, so the grammar does not loosen.

> [!decision] lead_glyph = name_only The interior becomes ` · NAME` with no glyph. Every
> reader and writer drops the `🤖 ` sentinel. The bob-cli reader must still reject an
> interior that fails the name grammar, so free text stays non-canonical. Expect a
> quieter line and a weaker sentinel.

**NAME grammar:** trim the value, then require a full match of
`[A-Za-z0-9][A-Za-z0-9._@+-]{0,63}` with at least one ASCII letter. This accepts
`research.91.grk` and `claude-code_2-1-341_agent`. It rejects `1` (a boolean var listed
by mistake degrades safely), whitespace, `*`, `·`, `—`, backticks, newlines, control
characters, and bidi or other non-ASCII tricks. Readers check the same alphabet as a
pattern only. The Mac does no other validation.

### Writer conformance vectors

Write minute `2026-12-11 08:13`, signer `research.91.grk`:

| Input text                                        | Human run                         | Agent run                                              |
| ------------------------------------------------- | --------------------------------- | ------------------------------------------------------ |
| `Spicy tuna`                                      | `*2026-12-11 08:13* — Spicy tuna` | `*2026-12-11 08:13 · 🤖 research.91.grk* — Spicy tuna` |
| `2025-07-03: Lunch`                               | `*2025-07-03 00:00* — Lunch`      | `*2025-07-03 00:00 · 🤖 research.91.grk* — Lunch`      |
| `2025-07-03 18:30: Dinner`                        | `*2025-07-03 18:30* — Dinner`     | `*2025-07-03 18:30 · 🤖 research.91.grk* — Dinner`     |
| `*2025-07-03 18:30* — Dinner`                     | verbatim                          | **verbatim**                                           |
| `*2025-07-03 18:30 · 🤖 x.y.z* — Dinner`          | verbatim                          | verbatim (never sign twice)                            |
| `*2025-02-30 18:30* — Typo` (invalid lead)        | fresh stamp, text kept            | fresh stamp **+ signer**, text kept                    |
| Nested child / `- #Section` child / undated album | unchanged                         | unchanged                                              |
| `records tidy` date-colon restamp                 | `*2025-07-03 00:00* — X`          | identical: **tidy never signs**                        |

> [!decision] sign_canonical When yes, an agent run rewrites an _unsigned_ canonical
> input `*2025-07-03 18:30* — Dinner` to `*2025-07-03 18:30 · 🤖 NAME* — Dinner`. The
> stamp is kept, and a signed canonical input stays verbatim. Only the fourth vector row
> changes.

### Resolution

1. Walk `agent.name_env` in order. The **first variable that is set and non-blank after
   trim** is the selected source. There is no fall-through past it.
2. If its value passes the NAME grammar, it is the signer.
3. If it fails, emit warning `agent_name_invalid` that names the **variable only**,
   never the value, and write unattributed.
4. If no listed variable is set, or the list is absent or empty, write as a human:
   exactly today's bytes.
5. A malformed `agent` block (not a mapping, `name_env` not a list of
   `[A-Za-z_][A-Za-z0-9_]*` strings) emits warning `agent_config_invalid` and resolves
   to human. It never blocks a write.

Env reads go through `bob_env::var`, so `TestEnvGuard` overrides work. Resolution
happens once per invocation, beside the clock read: one gesture, one minute, one signer.

## Phase plugins-reader: Ledger Tools reads signed record-note leads

Work in the bob-plugins linked repo (open it with `sase repo open bob-plugins`). Read
its `AGENTS.md` first: edit `src/` fragments, run `npm run build`, never hand-edit
`main.js`, keep fragments ≤1000 lines, run `npm ci` if needed.

- In `plugins/bob-ledger-tools/src/242ib-plugin-record-links-model.js`, extend
  `RECORD_LINK_INDEX_ITALIC_STAMP` with an optional
  `(?: · 🤖 [A-Za-z0-9][A-Za-z0-9._@+-]{0,63})?` before the closing `\*`. Keep today's
  tolerated `T`/seconds forms.
  - `recordLinkIndexStampDate` keeps returning the date for signed leads.
  - `recordLinkIndexStripStampLead` removes the whole lead, actor included, so snippets
    start at the observation.
  - A malformed interior is not treated as a lead (left in place, as today).
- Grep every plugin's `src/` for other readers of **record-note** italic leads (record
  card, cabinets, Links cabinet) and extend them the same way. Leave the task-log
  parsers (lane walker footer, rotten log, lane walk model) alone.
- Tests: add fixture vectors to the existing record-links/record-walk test script, or a
  new one wired into `test:unit`. Cover unsigned, signed, signed with a `T`/seconds
  stamp, and malformed interiors (missing glyph, `*` in the name, empty name). Run
  `npm run build:check` and `npm test`.
- Docs: where `docs/record-card.md` / `docs/cabinets.md` describe the stamp lead, add
  the signed form. Run `npm run docs:check`.
- Deploy with `bob plugins sync`, following the repo's overwrite-refusal procedure if
  sync refuses.

Rendering of today's notes must not change. No chip or styling of the actor: that is a
follow-up.

## Phase mac-reader: Mac Capture previews render signed leads

Work in the bob-mac-capture linked repo (open it with `sase repo open bob-mac-capture`).
Read its `AGENTS.md`. Agent hosts have no Swift toolchain. GitHub Actions is the only
gate: gate first with `scripts/dev/macos-ci-check` (in bob-cli) or the repo's
equivalent. After the push, use `/sase_monitor` to watch the exact-SHA macOS run until
it is green.

- `Sources/CaptureCore/RecordNoteStampLead.swift`:
  - `split` returns `(stamp: String, actor: String?, body: String)`.
  - Replace the positional constants with a scan: `*`, 16-char stamp (pattern-checked as
    today), then either `*` or `· 🤖` + NAME-alphabet run (1–64 chars) + `*`, then
    exactly `—`, then a nonblank body.
  - Anything else returns nil, and the caller renders the line verbatim.
- `accessibleLineText`: signed lines read `"\(stamp), agent \(actor) — \(body)"`, with
  no asterisks and no emoji. Unsigned lines read exactly as today.
- `Sources/BobMacCapture/RecordNotePreviewView.swift` (`RecordChangeLineText`,
  `RecordNoteBodyLine`, and every other `split` caller): after the italic secondary
  stamp, render ` · 🤖 NAME` as a second, slightly quieter run inside the muted lead
  (italic, tertiary foreground, no monospaced digits), then `—`, then the body. Unsigned
  lines must look byte-for-byte as they do today.
- Tests (`Tests/CaptureCoreTests/RecordNoteStampLeadTests.swift`): both forms, indented
  and bulleted, a multibyte body next to the dash, and rejected interiors (` · foo`
  without the glyph, `*` inside the name, empty name, a 65-char name). Include
  accessibility text for both forms.
- Docs: amend `docs/capture-previews.md` with the signed lead's appearance and
  accessibility text.

The Mac does not decode the new bob `agent` JSON field. Preview lines carry everything
it needs.

## Phase cli-engine: bob-cli signer config, resolver, lead grammar, and records CLI

Before editing docs, read the docs memory with `sase memory read docs.md -r "<why>"`.

1. **Config.** Add `src/native/config/agent.rs` with
   `load_agent_config(path) -> (AgentConfig { name_env: Vec<String> }, Vec<issue>)`.
   - Follow the `day_timezone` loader's tolerance: a document that does not parse yields
     an empty config, because other loaders report that.
   - Validate `name_env` entries as identifiers. A malformed block yields
     `agent_config_invalid` and an empty list.
   - Ignore unknown sub-keys, so the mapping can grow additively.
   - Add the field to `RawConfig` only if needed. A dedicated minimal raw struct, as
     `day_timezone` uses, is preferred.
2. **Resolver.** Add a generic `src/native/agent_signature.rs` (not under `records/`;
   `bob-cli-x1` will reuse it for deploy provenance).
   - Expose `AgentSignature { name, source }` and a pure `resolve(name_env, lookup)`
     returning `(Option<AgentSignature>, Vec<warning>)`.
   - Add a thin wrapper that loads `config::config_path()` and reads env through
     `bob_env::var`.
   - No process-global cache: thread-local test overrides must win.
3. **Grammar and writer** (`records/note_stamp.rs`):
   - `classify_canonical` switches from byte offsets to string splits and accepts the
     optional ` · 🤖 NAME` interior. 🤖 is 4 bytes and names vary in length, so add
     tests with multibyte text right next to the dash.
   - `NoteLead::Canonical` carries `signer: Option<String>`.
   - `stamp_note_text(text, stamp, signer: Option<&str>)` implements the vector table.
     Replace `note_stamp: Option<&str>` on `RecordRenderRequest` and
     `RecordUpdateRequest` with one paired value, e.g.
     `Option<NoteStamp { minute, signer }>`, so a gesture's minute and signer always
     travel together.
   - `restamp_dated_notes` and tidy never pass a signer.
4. **Planners.** Add `agent: Option<&AgentSignature>` to `RecordCreateRequest` and
   `PlanUpdateRequest`.
   - `bob records new` and `bob records update -n` resolve once, beside
     `bob_env::current_datetime()`, and pass it in.
   - `records show`, the `-i` envelope path, and every capture site pass `None` in this
     phase.
5. **Output.**
   - `records new -f json` and the `records update` note-path JSON gain an additive
     top-level `agent: {"name", "source"} | null`. It is non-null only when at least one
     bullet was signed.
   - The two warning codes join the existing `warnings` arrays. No `schema_version`
     bump.
   - Human output: when something was signed, print one dim stderr line,
     `🤖 signed as NAME (VAR)`. Warnings also go to stderr. `--dry-run` stdout stays the
     exact Markdown.
6. **Docs.**
   - `docs/records.md`: a new "Agent-signed notes" section. Amend the dated-notes
     grammar, the kept-verbatim rule, and the tidy text, and give the `env -u` recipe.
   - `docs/reference/configuration.md`: a `### agent` section. State that the listed
     variables' **values are written into the vault**.
   - `docs/reference/json-outputs.md`: the additive field and the warnings.
   - `docs/reference/vault-format.md` `### Record notes`: the lead grammar.
7. **Tests.**
   - The full vector table plus reader cases in `note_stamp.rs`.
   - Config parse units.
   - Resolver units under `TestEnvGuard`: order, first-set wins, blank values skipped,
     an invalid value warns and stays unattributed, the warning never contains the
     value, no fall-through past an invalid selected source, absent or empty config
     gives human output.
   - CLI integration under `tests/cli/`:
     - signed `records new --dry-run` bytes equal the written bytes with `BOB_NOW` fixed
     - a run without config is byte-identical to today
     - `records update -n` signs
     - `records tidy -a` over signed notes is a no-op
     - the JSON `agent` field is null and non-null in the right cases
   - Test configs list a test-only variable (e.g. `BOB_TEST_AGENT_NAME`) and set or
     remove every listed variable explicitly. The runner is often an agent with
     `SASE_AGENT_NAME` set, so results must not depend on ambient env.

Commit as `feat(records): …`. No `!`, no version or CHANGELOG edits. With no config the
build is silent, so this phase can land before the readers.

## Phase cli-capture: bob-cli capture surfaces sign record notes

- **Commit path** (`capture/record_note.rs`): resolve the signer lazily, at most once
  per `bob capture` run. Memoize it on the batch-scoped `CaptureRecordContext` so a
  batch that touches two records shares one signer. Pass it to every
  `RecordCreateRequest` / `PlanUpdateRequest`. Drafts with no record items never read
  the agent config.
- **Parse, preview, and complete paths:**
  - `capture_record.rs` `resolve_record_intents_with_catalog`: resolve once, beside its
    existing `now` / `day_timezone()` reads. That function is reached only when record
    intents exist.
  - Wire the same value through `capture_complete/records.rs`.
  - `bob capture --dry-run` and the commit must produce identical bytes for the same
    env.
- **Output:**
  - The capture JSON (dry-run and commit) gains the same additive top-level `agent`
    field. It is null unless a record-note bullet was signed.
  - `agent_*` warnings join the capture warnings.
  - The human run prints the single `🤖 signed as …` stderr line.
  - No capture grammar or `schema_version` bump. Per
    `decisions:mac-capture-is-a-thin-client`, older Mac builds ignore the field.
- **Latency** (`decisions:capture-keystrokes-have-latency-budgets`). Name the lanes:
  `parse-*` and `dry-run-*` on record drafts, `complete-record-ref`,
  `complete-record-wikilink-note`, and `rewrite-record-comma`.
  - The added cost is one small config read per invocation, only on record drafts,
    beside the existing timezone read. Nothing scales with the vault.
  - Run `scripts/dev/bench_capture` before and after on those lanes and record the
    numbers in the phase bead notes.
  - A >20% regression or a budget miss blocks landing.
  - Add a counter-style guard, in the spirit of `capture/tests/preview_context.rs`,
    proving a non-record draft never loads the agent config.
- **Tests:**
  - A two-record capture batch is signed once, with the same name on both.
  - Dry-run bytes equal commit bytes.
  - A capture-parse record preview shows the signed bytes when the env var is set and
    today's bytes when it is not (this is the Mac GUI case).
  - `- #Section` children and nested children stay unsigned.
  - `+stem` expansion is unchanged inside signed notes.
- **Docs:** `docs/capture.md`'s record-note section and, if it describes preview bytes,
  `docs/reference/mac-capture/capture-previews.md`.

## Phase rollout: Turn the feature on in Bryan's config

- Open the chezmoi linked repo with `sase repo open chezmoi`, read its `AGENTS.md`, and
  add this to `home/dot_config/bob/config.yml`:

  ```yaml
  # Agent-signed record notes: the first listed variable that is set names
  # the agent in a dated record note's lead. Its value is written into the
  # vault. Bob ships this list empty.
  agent:
    name_env:
      - SASE_AGENT_NAME # per-run name, e.g. research.91.grk
      - AI_AGENT # tool name for agents run outside SASE
  ```

  > [!decision] ai_agent_fallback = no List only `SASE_AGENT_NAME`. Agent runs outside
  > SASE then write unattributed notes.

- Smoke-test before committing:
  - Build bob from current bob-cli master. Point `BOB_CONFIG_FILE` at the edited source
    file and `-b`/`BOB_DIR` at a **scratch vault** with one `dated_notes: true` album.
  - Confirm `bob records new … --note … --dry-run` prints a signed lead with
    `SASE_AGENT_NAME` set.
  - Confirm `env -u SASE_AGENT_NAME -u AI_AGENT` prints today's unsigned bytes.
  - Confirm a capture `--dry-run` matches.
  - Never write to the real vault in the smoke test.
- Commit in the chezmoi repo and apply as its `AGENTS.md` requires. Other hosts pick up
  the change on their next chezmoi update. The installed `bob` starts signing once the
  release train ships the bob-cli phases. An older `bob` ignores the block.
- Memory work, if accepted:

  > [!decision] memory_feature_record Use `/sase_memory_write` to add one decisions-web
  > record, roughly "Agent record notes are signed in the italic lead at write". It
  > covers config-ordered env names, value-is-name, default off, canonical verbatim,
  > tidy never signs, and no backfill. It cites this epic's commits and the report, and
  > links `decisions:task-log-entries-are-stamped-at-write`. Also add a glossary term
  > (e.g. "Agent Signature") with a one-sentence mention on `glossary:record-note`. Then
  > run `sase memory init`.

  > [!decision] memory_record_writes Use `/sase_memory_write` to add a short rule to
  > `sase/memory/obsidian.md`: agents add record notes only through
  > `bob records update -n`, `records new`, or capture, never by editing files directly,
  > so the signature cannot be bypassed.

## Follow-ups (not in this epic)

1. `bob-cli-x1`: repoint `plugins/deploy.rs` `current_agent()` at the new resolver
   (already filed).
2. Other surfaces reuse the resolver later, each with its own format decision: task Work
   Logs, notebook bullets, undated albums, and `- #Section` children.
3. An optional Ledger Tools chip for the lead's actor (display-only, bytes unchanged).
4. Retire the ad-hoc `🤖 **Rec:**` body marker on zettel notes once signed leads exist.

## Acceptance

- Without an `agent` block, every bob-cli test fixture, vault write, and preview is
  byte-identical to today.
- With the rollout config and `SASE_AGENT_NAME=research.91.grk`, a
  `bob records update <album> <stem> -n "x"` on a dated album writes
  `- *YYYY-MM-DD HH:MM · 🤖 research.91.grk* — x`. Running it again on that text, or
  `records tidy -a`, never stamps or signs it a second time.
- Ledger Tools Links-cabinet dates and snippets, and Mac preview styling and VoiceOver,
  handle both lead forms. Unsigned lines look exactly as they do today.
- Capture bench numbers for the named lanes are recorded with no >20% regression.
