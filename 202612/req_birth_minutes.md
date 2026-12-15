---
tier: epic
title: Requirements carry their birth minute only when it is news
goal: "A requirement added to a task after the task's own creation session stores one
  trailing `[created_at:: YYYY-MM-DDTHH:MM]` and renders in Obsidian as a quiet `◇
  foobar + 12:24` date mark, a sibling of the task's own `+ 12:12`. Requirements born
  with their task stay plain. Every writer, reader, row key, and JSON surface stays
  consistent, so the field never leaks into titles, keys, or Mac text.

  "
phases:
  - id: req-row-identity
    title: One semantic key text for req rows
    depends_on: []
    size: small
    description: "req-row-identity: fix the pre-existing close-card vs carry row-key
      mismatch with one semantic req text in Rust and the JS twins, plus RQ round-trip
      vectors.

      "
  - id: req-birth-contract
    title: Req-mode resolver, gate, vectors, and docs
    depends_on:
      - req-row-identity
    size: medium
    description: "req-birth-contract: add the req birth-minute resolver, placer, gate,
      and effective-reference helper in Rust, shared vectors, ReqNode.created_at, and
      the contract docs; no writer emits yet.

      "
  - id: req-birth-readers
    title: Clean every Rust reader and add additive JSON
    depends_on:
      - req-birth-contract
    size: medium
    description: "req-birth-readers: optional created_at on req JSON surfaces, semantic
      text on every title/digest/agenda/snapshot, human-card labels, and bob task tidy
      req repair.

      "
  - id: req-birth-marks
    title: The Obsidian renderer
    depends_on:
      - req-birth-contract
    size: medium
    description: "req-birth-marks: twin the resolver and vectors in bob-plugins and
      render the req plus date mark in Live Preview and Reading view with tooltip,
      state-aware ink, and repair-flag exemption; sync plugins.

      "
  - id: req-birth-capture
    title: Rust writers for capture and merge
    depends_on:
      - req-birth-readers
      - req-birth-marks
    size: medium
    description: "req-birth-capture: gate inserted req roots in capture (both insert and
      same-line preview paths) and the merge's new req head, invert the plain-req test,
      bench the lane, and update capture docs.

      "
  - id: req-birth-obsidian-writers
    title: o/O scaffold and dash-bracket assist
    depends_on:
      - req-birth-readers
      - req-birth-marks
    size: medium
    description: "req-birth-obsidian-writers: gate o/O req scaffolds on flush with the
      O-chain creation session and idle cap, upgrade the dash-bracket typing assist, and
      pin the video and rollover scenarios.

      "
  - id: req-birth-toggle-promote
    title: Ctrl+] translation and promotion strip
    depends_on:
      - req-birth-obsidian-writers
    size: small
    description: "req-birth-toggle-promote: translate note stamps to and from the req
      field in toggle_note_req and its JS twins without minting time, and strip the
      field from promoted project-seed titles.

      "
decisions:
  storage_key:
    ask: Which inline key should store a requirement's birth minute?
    choices:
      created_at:
        One vocabulary vault-wide; the task-instants resolver gains a narrow req mode
      req_added:
        Separate req-only key; task-instants resolver untouched, second key for one fact
    default: created_at
    why:
      Same fact, grammar, and glyph as the task mark; Dataview/CSS already key on
      created_at
    answer: created_at
  session_idle_cap:
    ask:
      How long may an Obsidian O → ⌃[ → o creation session idle before new reqs stamp?
    choices:
      two_minutes:
        Session ends after ~2 min idle, or on blur, leaf/file switch, or leaving the
        block
      five_minutes:
        Longer grace for slow scoping; later additions in that window stay unstamped
      no_idle_cap: Only blur, leaf/file switch, or leaving the block ends the session
    default: two_minutes
    why: Covers the observed 09:26 → 09:28 rollover without hiding genuinely later scope
    answer: two_minutes
  echo_suppression:
    ask:
      Should a req mark be hidden on later days when its label matches its reference's
      label?
    default: false
    why:
      Presence is the signal; labels that vanish at midnight surprise. Revisit as a
      toggle
    answer: false
  carry_stub_keeps_field:
    ask: Should a carried `[>]` stub keep its requirement's `created_at` field?
    default: true
    why: The owner's scope timeline survives the carry; the stub is still a req row
    answer: true
  memory_req_birth_minutes:
    ask:
      Record the req birth-minute rule in memory (new decision record, Task Requirement
      glossary)?
    memory:
      - decisions
      - glossary:task-requirement
    default: false
    answer: true
proposed_by: bbugyi200.apollo.research.9f.plan
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-15 13:16:21
status: wip
---

- **PROMPT:**
  [prompts/202612/req_birth_minutes.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/req_birth_minutes.md)

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                                      | Why                                                                                                                                             |
| ------------ | ------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| derives-from | research:202612/req_birth_minutes/req_birth_minutes__final.md | The consolidated swarm report whose recommended storage, gate, display, writer matrix, and readers-before-writers rollout this epic implements. |

<!-- sase:links:end -->

# Plan: Requirements carry their birth minute only when it is news

## Why this epic exists

Bob task `~/bob/bob.md#^task-req-create-times` asks Bob to "start adding creation
timestamp to task reqs when it differs from the parent task's creation time", rendered
as `+<create_datetime>` next to the req, "similar to … note bullets". The research
report `research:202612/req_birth_minutes/req_birth_minutes__final.md` (verdict:
**build**) found that about 30% of requirement additions land on tasks that already
exist, and that about 98% of them are written in Obsidian, not through capture. Today a
task born Dec 1 whose scope grew on Dec 15 looks the same as one fully scoped at birth.
Notes and logs say when they arrived; requirements are the one authored child that
cannot.

This epic adopts the report's recommended solution and its called-out requirement
adjustments as the baseline:

- **R1 storage:** one trailing `[created_at:: YYYY-MM-DDTHH:MM]` on the req line,
  directly before any trailing `^anchor`. It never has a `[created::]` partner and is
  governed by a new contract section.
- **R2 reference:** the req's structural parent's _effective_ birth minute, compared
  strictly by minute. That is the parent req's valid field, else the owner task's valid
  `created_at`, else unknown, and unknown stamps.
- **R3 witness:** only writes Bob witnesses get a field. The creation session is exempt,
  nothing is backfilled, and raw edits stay unstamped.
- **R4 display:** the task date-mark label grammar (`+ 12:24` → `+ yesterday` →
  `+ Dec 12`), not a full datetime. The tooltip carries the exact instant and the lead
  time.
- **R5:** mirror the note gate's mechanics, not its leading-stamp storage or display.
- **R6:** `Ctrl+]` translates note stamps but never mints a minute. Carry stubs keep the
  field (decision `carry_stub_keeps_field`). Promotion strips it from new titles,
  recurring owners stay unstamped, and the tooltip verb is _Added_.
- **R7:** fix the pre-existing req row-identity mismatch before any writer ships.

### Verified against the code (bob-cli `5b33adc4`, bob-plugins `f898107a`)

- **Row-identity mismatch (confirmed).** `src/native/task_complete/req_close.rs`
  (`row_keys_by_line`, `collect_owner`) hashes `node.text` through
  `task_reqs::req_row_key`, but `src/native/task_split/carry.rs`
  (`ReqCandidate::from_node`) hashes `strip_note_stamp(&node.text)`. A req that carries
  a note-stamp lead (reachable today through `Ctrl+]` on a stamped note) therefore gets
  two different keys. The JS twin `taskReqRowKey` in
  `plugins/block-id-prompt/src/166-task-reqs-twin.js` hashes `row.text`.
- **The resolver refuses `created_at` off `#task` lines today.**
  `src/native/task_instants.rs` `LineView::judge` requires `is_task`, a Tasks suffix
  (`is_placed`), and a same-day `created` partner (`Mismatch` otherwise). A req mode is
  therefore new code, not a configuration of the task resolver. `docs/task-instants.md`
  "Never on" forbids companions on requirements, and `docs/capture.md` says
  "Requirements and their authored children are never stamped". This epic rewrites both.
- **The note-gate machinery to mirror exists.** In Rust: `note_stamp::in_birth_minute`
  and `task_birth_minute`. In Obsidian: `planOpenLineNoteStamp` with scaffold
  `surroundings`, and the `creationNote` flag set when `O` opens a task
  (`plugins/task-status-cycler/src/141-plugin-open-line.js`, `199b-open-line-plan.js`).
  The open-line classifier already returns `{ kind: "req" }` scaffolds.
- **Writer entry points.** `capture/sub_bullet.rs::plan_insert_reqs_capture` →
  `task_block_layout::insert_reqs`; the same-line form
  `capture/plan.rs::render_same_line_req_block`; task merge `task_merge/payload.rs` →
  `insert_reqs` (S's description becomes a new depth-1 req head on T). `Ctrl+]` is
  `task_block_layout::toggle_note_req` (Rust authority, vectors in
  `tests/fixtures/task_reqs/writes.json`) twinned by `taskReqToggle` in the
  cycler/navigation-hotkeys RW twins.
- **The promotion gap (confirmed).**
  `plugins/bob-navigation-hotkeys/src/111-project-seed-reqs.js`
  `buildProjectSeedReqTaskLine` calls `stripNoteStamp` and then
  `projectSeedBornTaskLine` (`taskInstantPlace`), but never strips a pre-existing req
  `created_at` before the new task's birth minute is placed. Rust's split
  `clean_split_title` already drops every bracketed inline field, so carry titles are
  clean.
- **Display hooks exist.** `span.bob-date-mark[data-field]` lives in
  `plugins/bob-ledger-tools/src/136-date-marks.js`, `dateMarkLeadText` in
  `136a-date-mark-minutes.js`, and the Live Preview repair-flag CSS in
  `plugins/bob-ledger-tools/styles.css` already lists `created_at`.

No claim in the report was contradicted by the code. The one refinement: `Ctrl+]`
translation lives in the Rust `toggle_note_req` authority and its shared vectors as well
as the JS twins, so it is planned as a two-repo phase.

### Governing decisions

- `decisions:task-reqs-are-met-with-their-task`: a req is met or moot with its owner and
  never written as completed. Its reopen trigger is "reqs need their own fields", and
  this feature is that trigger. A req still never gets `[created::]`, `closed_at`, a
  lane, or a close minute.
- `decisions:task-lines-carry-birth-and-close-minutes`: the witness rule, the
  strict-minute gate with no grace, no backfill, and the minute grammar. This epic
  extends the companion to one more role and keeps every rejected alternative rejected.
- `decisions:task-block-anatomy`: the req diamond keeps the marker slot. A new
  display-bearing field needs shared vectors in Rust and every plugin twin before any
  writer emits it.
- `decisions:capture-bullets-mirror-the-task-block` and
  `decisions:existing-task-links-carry-notes`: capture's req and note grammar is
  unchanged, and only the written bytes gain the gate.
- `decisions:task-log-entries-are-stamped-at-write`: one gesture uses one clock, so a
  merge's new req head is gated at the merge minute.
- `decisions:mac-capture-is-a-thin-client`: the Mac parses nothing. It receives additive
  JSON, and every text surface is cleaned in Rust.
- `decisions:capture-keystrokes-have-latency-budgets`: the capture writer phase states
  its lane cost and benches before and after.
- `decisions:bob-cli-releases-ride-a-daily-train`: no `Cargo.toml` or `CHANGELOG.md`
  edits. JSON changes are additive and no `!` is expected. A phase that finds a real
  contract break marks it `!`.

## The contract (shared by every phase)

> [!decision] storage_key = req_added Everywhere below, read the key `req_added` instead
> of `created_at` on req lines. The req resolver is a separate small module that shares
> only `parse_strict_local_minute`, `mask_inline_code`-style masking, and
> `in_birth_minute`. The task-instants resolver and its vectors stay untouched, and the
> Obsidian repair-flag CSS gains the new key.

```markdown
- [ ] #task Owner task [created_at:: 2026-12-15T12:12] [created::2026-12-15] ^owner
  - [ ] Born with the task
  - [ ] Added later [created_at:: 2026-12-15T12:24]
  - [ ] Added later, anchored [created_at:: 2026-12-15T12:24] ^anchored
    - [ ] Written with its parent: no field
```

**Validity.** A req's `created_at` is valid iff all of these hold:

1. The line is a req by the anatomy classifier (outside frontmatter, fences, and
   quotes).
2. After code masking, the key matches exactly once.
3. The field is canonical: lowercase key touching `::`, bracket form, and a strict
   16-byte local minute through `parse_strict_local_minute` (`T00:00` is real midnight).
4. It sits in the trailing slot, with nothing after it but whitespace and at most one
   trailing `^anchor`.
5. The line has no `created::` partner.
6. The line has no `closed_at`.

Anything invalid is shown raw with the repair flag, never silently repaired or doubled.
Only `bob task tidy` repairs it, and only on open owners: it moves a misplaced valid
field and drops duplicate, malformed, and `closed_at` fields. The field means _the
minute Bob witnessed this line become a requirement of this task_. Moves, re-indents,
owner edits, closes, reopens, and syncs never touch it. A missing field claims nothing.

**Write gate (one rule for every writer).** For each newly created req _head_, with
gesture minute M:

- A write that cannot witness creation (paste, raw edit, sync, template) adds no field.
- A line that already carries any candidate keeps its bytes.
- A head written in its owner's creation session (the same capture draft that created
  the task, or the unbroken Obsidian `O → ⌃[ → o` chain) adds no field.
- A head under a `[repeat::]` owner adds no field in v1 (settled default; see Settled
  defaults).
- Otherwise resolve R, the structural parent's effective birth minute. If R is known and
  M == R exactly, add no field; else append `[created_at:: M]` once.
- Children written in the same gesture inherit the head and stay plain.

**Semantic req text.** One function per language, used for row hashes, matching, labels,
receipts, landing comparisons, and every JSON or human `text`. It peels the trailing
`^anchor`, then a valid req `created_at`, then a canonical note lead. The owner key
keeps the exact owner-block preimage, so stale cards still refuse (`req_close_stale`).

**Display.** The mark is an exact sibling of the task `+` mark: the same
`span.bob-date-mark` with plus glyph, interface text, `tabular-nums`, muted resting ink,
and hover capsule, tagged `data-field="created"` and `data-subject="req"`. Its label
uses the task grammar and relabels at midnight with the existing machinery.

- Tooltip line 1 is `Added Tue, Dec 15 at 12:24 · today`.
- Tooltip line 2, when the owner has a valid earlier minute, uses `dateMarkLeadText`:
  `12m after the task`.
- Resting ink follows `[data-bob-req-state]`, so the mark quiets with met, moot,
  excluded, and dropped rows and is never struck.
- Caret reveal shows the raw field, and copy is byte-exact. The existing date-marks
  toggle governs the mark. Source mode and plugins-off show a plain Dataview field.

> [!decision] echo_suppression When on, the renderer hides a req mark whose rendered
> label equals its reference's rendered label (owner's `+` mark, or parent req's mark),
> recomputed at render and at midnight rollover; the tooltip still exists on caret
> reveal. Off (default): always show.

## Phases

### Phase `req-row-identity`: one semantic key text for req rows (small, both repos)

This is a pre-existing bug that ships before any new field. Add
`task_reqs::req_key_text` (name at the worker's discretion), which peels the trailing
`^anchor` and then a canonical note lead (`strip_note_stamp`). Use it everywhere a req
row key or row match is computed: `req_close.rs` (`row_keys_by_line`, `collect_owner`'s
fallback), `task_split/carry.rs`, and any other `req_row_key` caller found by grep. Keep
the owner preimage key unchanged.

Twin it in bob-plugins: open the linked repo with `/sase_repo`. Update `taskReqRowKey`
in `block-id-prompt/src/166-task-reqs-twin.js` and every other JS twin that hashes req
row text (grep `taskReqRowKey`, `digest8`). Run `npm run build`, `npm test`, and
`bob plugins sync`.

Add RQ vectors for a stamped req (converted from a stamped note), a plain req, and
duplicate-titled reqs. Each must round-trip close card → carry with one key and no
`split_stale_ref`. A one-minute owner edit must still raise `req_close_stale`. Copy the
vectors byte-for-byte into the plugin fixtures.

### Phase `req-birth-contract`: req-mode resolver, gate, vectors, and docs (medium, bob-cli)

- **Resolver module.** Add a req-mode resolver beside `task_instants.rs` (for example
  `src/native/req_instants.rs`). It provides:
  - `req_birth(line) -> Result<Option<NaiveDateTime>, issue>` implementing validity
    rules 1–6.
  - `place_req_birth(line, minute)`, which writes through the resolver: insert before
    the trailing `^anchor`, refuse rather than write an invalid field, and preserve one
    trailing `\n`/`\r\n`.
  - `remove_req_birth(line)`.
  - The gate helper
    `req_birth_stamp(head_line, minute, reference: Option<NaiveDateTime>, owner_recurring: bool, in_creation_session: bool)`,
    built on `note_stamp::in_birth_minute`.
- **Effective birth minute.** Add a reference-resolution helper over the req forest: the
  parent req's valid field, else the owner's `task_birth_minute`.
- **Forest data.** Give `ReqNode` an optional `created_at` and switch the semantic text
  function from `req-row-identity` so it also peels a valid req field. Pinned ordering:
  anchor, then field, then note lead.
- **Shared vectors.** Add `tests/fixtures/req_instants/vectors.json` plus a README in
  the style of `task_instants`. Cover:
  - validity: canonical, malformed, duplicate, misplaced, a `created::` conflict, and a
    `closed_at`;
  - masking: inline code, fences, and quotes;
  - anchor placement;
  - structural-parent inheritance: depth 1, a nested later child under a stamped req,
    and a subtree root only;
  - the gate rows: unknown owner stamps, the exact minute stays plain, a different day
    at the same clock stamps, the creation session, and a recurring owner;
  - CRLF, emoji, and the depth 16/17 boundary;
  - idempotence on a second pass.

  Extend, never replace, the NS and SP families.

- **Docs.** Read `sase memory read docs.md` first.
  - `docs/task-instants.md`: shrink "Never on" by exactly one role and add a
    "Requirements" section with the validity rules and gate. Leave the writer-table rows
    to the writer phases that ship them.
  - `docs/task-requirements.md` §1: add the field to the req's "may have" list.
  - `docs/date-marks.md`: add the req mark grammar, tooltip, and resting ink.

No writer emits a field in this phase.

### Phase `req-birth-readers`: clean every Rust reader and add additive JSON (medium, bob-cli)

- **Optional `created_at` in JSON.** Add `created_at` (`skip_serializing_if = none`,
  value `YYYY-MM-DDTHH:MM`) to `ReqLineJson` (`task_reqs.rs`), the agenda req
  annotations (`capture_pomodoros_agenda.rs`), the close-card and successor req rows
  (`ReqCloseNode` and friends), and `SnapshotReq` (`agents/requests.rs`).
- **Clean text.** Every `text`, title, digest, and receipt uses the semantic req text.
  That covers the close-card digest, `AgendaLine.text`, agent snapshots, split and
  promotion candidate titles, and successor rows. Today several pass raw text, so audit
  every `node.text` consumer by grep.
- **Human CLI cards** print `◇ Handles CRLF + Dec 18` with the same label grammar,
  computed from the current day. Capture dry-run diffs keep the raw bytes.
- **`bob task tidy`** gains req repair on open owners only. Closed tasks and `done/`
  stay untouched, and the repair reuses the resolver's issue codes.
- **Tests:** snapshots and agendas leak no raw field bytes, and the JSON golden files
  show the optional key only when it is valid.

This phase adds no new subcommand or flag (`cli_rules`). If the field changes any
existing JSON `text` value for current vault bytes, that is only the removal of field
bytes that cannot exist yet, so no `!` is expected.

### Phase `req-birth-marks`: the Obsidian renderer (medium, bob-plugins)

This phase lands before any writer emits a field. Without it, a new field renders as an
orange repair pill.

- **Twin the resolver.** Add a pure fragment in `bob-ledger-tools` next to the
  task-instants twin (`267a-plugin-date-marks-tasks-instants.js`), plus the semantic
  text twin extension in every req twin. Copy `tests/fixtures/req_instants/vectors.json`
  byte-for-byte and run it in the plugin test suite.
- **Live Preview and Reading view.** Render the req `+` mark through the row's own
  source line (section info), using the same carrier and fold pattern as task
  companions. Apply the label grammar, midnight rollover, tooltip and aria text, and
  keyboard and touch inspection from the existing date-mark handlers.
- **CSS.** Rest the mark on `[data-bob-req-state]`. Exempt valid req fields from the
  repair flag and keep flagging invalid ones.
- **Ship.** Run `npm run build`, `npm test`, `npm run docs:check`, and
  `bob plugins sync`. Following the bob-plugins AGENTS.md, never pass `-F`.
- **Checks:**
  - no text-column jump;
  - the mark never strikes on dropped rows;
  - caret reveal shows the raw field;
  - date-marks toggle off shows plain Dataview.

### Phase `req-birth-capture`: Rust writers for capture and merge (medium, bob-cli)

- **Capture onto an existing task.** This covers note-less `@route+id` req groups, the
  same-line `@route+id [ ] …` form, and link-plus-bullets. Gate each inserted req _root_
  with the draft's single clock before `task_block_layout::insert_reqs`. Keep
  `insert_reqs` byte-pure and stamp the root text in the capture layer.
  - Same-batch task creation (`planner.task_was_created`) exempts, as does the
    `^prj`-born case where the note gate already exempts.
  - Feed preview and commit from the same stamped rows: `render_same_line_req_block`
    assembles preview bytes separately, so fix both paths.
  - JSON `sub_bullets` stay as authored, while `task_line` and `task_blocks` carry the
    stamp.
- **Task merge.** S's description becomes a new depth-1 req head on T and is gated at
  the merge's one clock against T's birth minute. S's copied reqs move byte-for-byte and
  are never restamped.
- **Tests.** Invert
  `capture_keeps_requirement_blocks_plain_and_stamps_the_following_note` into separate
  initial-tree (plain) and existing-owner (stamped root, plain children) assertions. Add
  cases for the exact birth minute (plain), an unknown owner minute (stamped), a nested
  subtree (root only), and merge.
- **Latency.** Per `decisions:capture-keystrokes-have-latency-budgets`, state the
  preview lane cost: O(1) per inserted req root, using the owner line already read.
  Bench before and after.
- **Docs.** `docs/capture.md`: replace "Requirements and their authored children are
  never stamped" and extend the stamps table. Update the `docs/task-instants.md` writer
  rows.

### Phase `req-birth-obsidian-writers`: o/O scaffold and `- [` assist (medium, bob-plugins)

- **Scaffold flush.** Arm scaffold `surroundings` for `kind: "req"` scaffolds as notes
  already do. On insert-leave, blur, or leaf change, prune empty rows first, then gate
  each surviving new req _root_ top-down with one sampled flush minute. A newly stamped
  parent propagates to children written in the same session. Write the stamp as an
  isolated history step, so one `u` undoes only the stamp.
- **Creation session.** After `O` settles a new task, consecutive req scaffolds on that
  task are creation reqs and stay unstamped, mirroring `creationNote`. The session ends
  on blur, leaf or file switch, leaving the task block, any non-creation command, or the
  idle cap. The idle cap is one named constant, two minutes by default or five under
  `five_minutes`.

  > [!decision] session_idle_cap = no_idle_cap There is no idle timer at all. Only blur,
  > a leaf or file switch, leaving the task block, or a non-creation command ends the
  > session.

- **`- [` typing assist.** Including the depth-1 rehoming, it arms or upgrades a req
  scaffold so the most common vault gesture stamps too.
- **Fallback.** Without bob-ledger-tools (no resolver), stamp nothing. This differs from
  notes: a req field must never be written by a client that cannot render or validate
  it.
- **Tests:** use the fixture harness to reproduce the video. Two original reqs stay
  plain, a third added at 12:24 gets `+ 12:24`, and the sibling note keeps
  `12:24 — foobar`. An `O` at 12:12:50, then `⌃[`, then two `o` reqs finishing at 12:13
  stay plain, and a third req at 12:20 stamps. Then run `bob plugins sync`.

### Phase `req-birth-toggle-promote`: Ctrl+] translation and promotion strip (small, both repos)

- **`Ctrl+]` translation, note → req.** A plain, unsigned `*YYYY-MM-DD HH:MM* —` lead
  whose time is not `00:00` becomes the trailing field and then passes the gate (in the
  birth minute → plain).
- **`Ctrl+]` translation, req → note.** The reverse: a valid field becomes the canonical
  lead.
- **What never translates.** Signed, backdated (`00:00` or date-colon), or absent leads
  keep their bytes verbatim. Never mint a minute.
- **Where it lives.** Implement this in the Rust authority `toggle_note_req` with new
  rows in `tests/fixtures/task_reqs/writes.json`, then in the `taskReqToggle` RW twins
  (task-status-cycler and navigation-hotkeys), using the copied vectors.
- **Promotion.** `buildProjectSeedReqTaskLine` must remove a req `created_at` explicitly
  before the new task's birth minute is placed, even when bob-ledger-tools is absent.
  Nested reqs keep their fields. Add a test.
- **Carry stubs.** Pin with a test that the `[>]` stub carry writes keeps the req's
  field (Rust `task_split` and the JS split twin in navigation-hotkeys). The new task's
  title is already clean through `clean_split_title`.

  > [!decision] carry_stub_keeps_field = no Carry instead removes a valid req
  > `created_at` from the `[>]` stub it writes, in Rust `task_split` and its JS twin
  > with shared split vectors. The docs then say that stubs are clean.

- **Ship and document.** Run `npm run build`, `npm test`, and `bob plugins sync`. Update
  `docs/task-requirements.md` for the toggle, promotion, and carry-stub behavior.

## Settled defaults (report open questions beyond the five-decision cap)

The plan format allows five reviewer decisions, so the planner settles the report's
remaining open questions with the report's own defaults:

- **OQ4, recurring owners.** Never stamp reqs under `[repeat::]` owners in v1. This
  mirrors the companions' never-on-recurring rule.
- **OQ6, child notes under a stamped req.** Child notes still read the owner task's
  `created_at`, unchanged. The nearest-ancestor note gate is a follow-up because it
  changes the shipped note gate.
- **OQ7, Mac badge.** Not in this epic. The Mac is clean on day one because
  `req-birth-readers` strips the field from every JSON text surface.
- **OQ8, tooltip verb.** _Added_ (`Added Tue, Dec 15 at 12:24 · today`), distinct from
  the task's _Created_.

## Follow-ups (record as `PROPOSED FOLLOW-UP:` on the relevant phase bead)

- The Mac agenda badge, which decodes the additive JSON and needs an exact-SHA macOS CI
  watch.
- An echo-suppression toggle, if `echo_suppression` stays off.
- The nearest-ancestor gate for child notes under stamped reqs.
- An insert-session witness for raw-typed notes and reqs.
- Revisit stamping under recurring owners once Tasks recurrence's treatment of req
  children is verified.

## Memory

> [!decision] memory_req_birth_minutes When on, the last phase to land authors a new
> decision record (for example `decisions/requirements-carry-their-birth-minute`) that
> cites `decisions:task-lines-carry-birth-and-close-minutes` and reopens
> `decisions:task-reqs-are-met-with-their-task` through its named trigger. It marks the
> older records `superseded-in-part` without editing them in place. It also adds
> `[created_at::]` to the Task Requirement glossary's "may have" list. When off
> (default), each phase records the proposed memory change as a `PROPOSED FOLLOW-UP:`.

## Verification (every phase)

- **bob-cli:** `cargo fmt --check`, `cargo clippy` at the repo's lint level, and
  `cargo test`. Run the shared vector tests for `task_reqs`, `req_instants`,
  `note_stamp`, and `task_instants`.
- **bob-plugins:** `npm run build:check`, `npm test`, and `npm run docs:check`, then
  `bob plugins sync` after any plugin change.
- **End to end, before the last phase closes:**
  - Carry and close-card round trips on plain, stamped, converted, nested, and
    duplicate-titled reqs use one key path.
  - Malformed and duplicate fields are idempotent on a second pass.
  - Promotions, carries, agendas, and agent snapshots leak no raw field bytes.
