---
tier: epic
title: Date marks show today's minute
goal: Fold each valid created_at / closed_at companion into its date's mark so today
  reads `+ 19:15` / `✓ 19:42` / `⊘ 08:03` in Live Preview, reading view, and Tasks
  results, with exact-minute tooltips, rollover, repair pills, and accessible names,
  while legacy lines render byte-identically; then deploy with `bob plugins sync`.
parent_bead: bob-cli-y6.8
phases:
- id: minute-live-preview
  title: Minute model, api option, and Live Preview folding
  size: medium
  depends_on: []
  description: 'minute-live-preview: add the minute-aware date-mark model (label,
    tooltip, lead line, data-time), the api.dateMarks time option, the companion locator,
    and Live Preview folding with adjacent and pair-linked reveal plus the companion
    repair flag; tests DT1-DT7, DN10-DN15, RA2; build, test, deploy.'
- id: minute-rendered-views
  title: Reading view, Tasks results, rollover, and accessibility
  size: medium
  depends_on:
  - minute-live-preview
  description: 'minute-rendered-views: fold valid companions in reading view (exact
    source line) and Tasks query results (carrier plus row line), relabel minute marks
    at midnight, make minute marks inspectable from keyboard and touch, finish the
    bob-cli and bob-plugins docs, and deploy.'
proposed_by: bbugyi200.athena.bob-cli-y6.8
proposed_with: claude/opus
create_time: 2026-12-14 23:03:55
status: done
bead_id: bob-cli-y6.8.1
---

- **PROMPT:** [prompts/202612/date_mark_minutes.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/date_mark_minutes.md)
- **PARENT:** [202612/task_birth_close_minutes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_birth_close_minutes.md)
- **BEAD:** [bob-cli-y6.8.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-y6/bob-cli-y6.8.1.md)

# Date marks show today's minute

This child epic implements phase `date-mark-display` (bead `bob-cli-y6.8`) of the epic
"Task birth and close minutes" (bead `bob-cli-y6`,
`plan:202612/task_birth_close_minutes.md`). Read the parent plan's §3 (storage) and §5
(display) with `sase artifact read plan:202612/task_birth_close_minutes.md "<why>"`
before you start. The parent epic's DECISIONS are final: `value_shape = datetime`,
`close_keys = one_key`, and `note_gate_grace = strict`. This epic edits no memory note.

The display contract is already written. The `instant-contract` phase (`bob-cli-y6.5`)
wrote bob-cli `docs/date-marks.md` §Minutes, §Tasks query results, §Rollover and toggle,
§`api.dateMarks` v1, the vectors DT1–DT7, DN10–DN15, RO3, T10–T12, and RA2, and six
"Live verification" items. It also wrote `docs/task-instants.md`. The
`js-instant-readers` phase (`bob-cli-y6.7`) added the JavaScript resolver. This epic
makes the marks follow that contract. No writer emits a companion yet. The writer phases
(`bob-cli-y6.9`, `bob-cli-y6.11`) wait on this epic, so keep the scope to display.

## Governing decisions

- `decisions:task-log-entries-are-stamped-at-write`: field dates stay dates. A note
  stamp's `00:00` means "no time given", but a companion's `T00:00` is real midnight
  (`docs/task-instants.md` §Storage). Never harmonize the two rules.
- `decisions:bob-cli-releases-ride-a-daily-train`: bob-cli changes here are docs only.
  Never edit `Cargo.toml` versions or `CHANGELOG.md`. No commit needs `!` because no CLI
  or JSON contract changes.
- `decisions:decision-rules-are-read-at-planning-time`: cite these records in commits
  where relevant.
- `decisions:mac-capture-is-a-thin-client` and
  `decisions:capture-keystrokes-have-latency-budgets` are not touched: this is
  Obsidian-only display.

## Baseline (verified at bob-plugins `35af5858`, bob-cli `d68a131d`)

All paths are under `plugins/bob-ledger-tools/` in bob-plugins unless noted. Open
bob-plugins with `/sase_repo` and read its `AGENTS.md`. Edit `src/` fragments, run
`npm run build`, and never hand-edit `main.js`. Each hand-edited fragment stays at or
below 1000 lines. The manifest order in `src/fragments.json` is the concatenation order.

- `src/136-date-marks.js` (650 lines) holds `DATE_MARK_FIELDS`,
  `dateMarkCanonicalFields`, `dateMarkContentStart`, `dateMarkFoldLength`,
  `dateMarkSelectionFold`, `dateMarkSources`, `dateMarkSourcesInText`, `dateMarkLabel`,
  and `dateMarkModel(field, dateText, todayText)`. The model returns
  `{field, date, delta, when, label, tooltip, key}`. The file also holds
  `buildDateMarkElement` and `DateMarkWidget`, whose `eq` compares `model.key` and
  `foldLength`.
- `src/136-recurrence-marks.js`: `dateFamilyMarkSources`, `dateFamilyMarkSourcesInText`,
  and `dateFamilyMarkModel` wrap the date sources and add the repeat source.
- `src/266-plugin-date-marks.js` (961 lines, near the cap) holds
  `buildDateMarkDecorations`, `renderDateMarksIn` (post-processor order 50),
  `refreshDateMarksForRollover`, `relabelRenderedDateMarks`, and `dateMarksApi`. Put new
  code in new fragments, for example `266b-…` and `267a-…`, and call it from here.
- `src/267-plugin-date-marks-tasks.js` (565 lines): `scheduleTasksResultDateMarks`,
  `runTasksResultDateMarkFrame`, and the idempotent
  `decorateTasksResultDates(li, today)`. The last flags each host span
  `data-bob-date-mark="true"`.
- `src/081-task-instants.js` exposes `taskInstants(line)`, which returns
  `{created: {date, minute} | null, closed: {status, date, minute} | null, issues}`.
  Minutes are `YYYY-MM-DDTHH:MM`. The same file has `taskInstantsParseMinute`,
  `taskInstantsMaskInlineCode`, and `taskInstantsCanonicalField`. That last function
  returns `{start, value}` with no end offset. Add a span helper beside it rather than
  re-deriving the grammar.
- `styles.css`: `.bob-date-mark` already uses `tabular-nums`. The Live Preview repair
  flag (about line 2198) lists five `data-dv-norm-key` values. The Tasks-host clip
  pattern sits at about line 2215. Stamp marks keep exact copy text in a font-size-0
  `.bob-date-mark-source` child (about line 2355). Dataview 0.5.68 normalizes
  `created_at` to `data-dv-norm-key="created_at"`.
- `src/264-plugin-task-reqs.js` `taskReqReadingSectionLine` and `renderTaskReqsIn` show
  the reading-view source-line pattern: `ctx.getSectionInfo(li)`, then the li's
  `data-line`, then a checkbox-status check, with the section split cached per section.
- Tasks 8.6.0 sets `data-task` (the trimmed status symbol) on the result li at the end
  of rendering. The li's `data-line` is the result index, not a file line. Each date
  component span has a relative attribute (`data-task-created`, `data-task-done`,
  `data-task-cancelled`) whose value is `today`, `past-Nd` or `future-Nd` (N ≤ 7), or
  `past-far` / `future-far`. In short mode a component's inner span holds only the
  emoji.
- Dataview re-scans reading-view `innerHTML` for inline fields. So no attribute or
  tooltip may contain `::`, and any node reference may be replaced after order 100:
  re-query the DOM, and never hold element references across passes.
- Tests: `scripts/test-ledger-tools-date-marks.cjs` has a stub `Decoration` with only
  `none` and `replace`. `scripts/test-ledger-tools-date-marks-tasks.cjs` has local test
  titles "T10 real-DOM …", "T11 toggling off …", "T12 a pending-row …", and "T13
  unloading …" that collide with contract vectors T10–T12. Rename those four to
  `TQ1`–`TQ4` so that test names match contract IDs. `test:unit` in `package.json` lists
  every test file explicitly, so register each new file there.

## Shared rules (both phases)

- **One resolver.** Every validity decision runs `taskInstants` on one line: the exact
  source line in Live Preview and reading view, or a synthesized row line in Tasks
  results. Never re-implement the validity rules. A companion folds only when the
  resolver reports its key valid. Anything else stays raw text or a Dataview pill, and
  its partner shows the plain day. Never invent a minute.
- **Legacy is byte-identical.** With no companion on a line, the decorations, DOM,
  attributes, labels, and tooltips are unchanged. Every existing DM/DN/RO/T/RT/RM/RN/
  ST/SL/SN/SC/SR test passes untouched apart from the four title renames above.
- **Cost.** A line or text with no `/_at\s*::/i` match never calls `taskInstants`. The
  `npm run test:perf` editor-update CPU suite must stay green.
- **Never throws.** Match the surrounding style: every helper is synchronous and returns
  null or empty on bad input.
- **Docs move with code.** If the implementation needs a detail the bob-cli contract
  does not state, edit `docs/date-marks.md` in the same change. Such details include an
  attribute, a class, or a fallback. Add vectors under new IDs and never renumber the
  old ones. Run `just docs-check` in bob-cli and `npm run docs:check` in bob-plugins.
- **Gates per phase.** In bob-plugins run `npm run build`, `npm test` (build check, docs
  inventory, unit, and perf), and `npm run docs:check`. In bob-cli run `just docs-check`
  when docs change. Then run `bob plugins sync`, following the bob-plugins `AGENTS.md`
  rules if it refuses. Phase workers never create beads. Record any
  `PROPOSED FOLLOW-UP:` notes on your own phase bead.

### Minute model, api option, and Live Preview folding

Phase `minute-live-preview`. Repos: bob-plugins (code and tests), bob-cli (docs only if
the contract needs a detail).

1. **Minute model.** Add a pure fragment, for example `src/136a-date-mark-minutes.js`,
   placed after `136-date-marks.js` in `fragments.json`.
   - `dateMarkLeadText(createdMinute, closedMinute)` returns `Nm` below 60 minutes, `Nh`
     or `Nh Mm` below 24 hours, and `Nd` or `Nd Hh` from 24 hours on. It returns null
     when either minute is missing or the close is before the creation. The difference
     is naive wall clock: parse both strings as UTC, so DST never shifts it. DT3 gives
     `27m` and DT7 gives `2d 2h`.
   - Extend `dateMarkModel(field, dateText, todayText, options)`.
     - `options.time` is a strict `HH:MM`. It applies only to `created`, `completion`,
       and `cancelled`, and a non-canonical value is ignored.
     - `options.lead` (a `dateMarkLeadText` string) applies only to `completion` and
       `cancelled` that carry a time.
     - With a time: the label is `HH:MM` on Δ 0 and follows the label grammar otherwise.
       Tooltip line 1 is `{Verb} {short date} at HH:MM · {relative}`. A lead adds the
       line `{lead} after it was created`.
     - The model gains `time` and `lead` (null when absent), and both feed `key`.
     - Without options the output is byte-identical, `key` included.
   - `buildDateMarkElement` adds `data-time="HH:MM"` when the model has a time, and
     `data-lead` when it has a lead (no `::`). Rollover in the next phase rebuilds the
     model from these attributes. The accessible name stays the whole tooltip
     (`aria-label`).
   - The companion locator `dateMarkInstantSources(lineText)` returns `[]` unless
     `/_at\s*::/i` matches. Otherwise it runs `taskInstants(lineText)`. For each key
     with a valid minute it returns
     `{key, partner, minute, time, fieldStart, fieldEnd}`, where `partner` is `created`
     for `created_at` and `completion` or `cancelled` for `closed_at` (by
     `closed.status`). The span is the canonical bracket or paren field located on the
     masked line, from the opener through the matching closer. Add an `end` to the 081
     field helper (or a sibling helper) rather than a second grammar.
2. **api.dateMarks.** `model(field, dateText, options)` and
   `render(host, field, dateText, options)` pass `options.time` through. `fields` and
   `version` are unchanged. This covers RA2.
3. **Live Preview.** In `buildDateMarkDecorations`, move the per-line date-source loop
   into a helper in a new fragment (for example `src/266b-plugin-date-mark-instants.js`)
   so that 266 stays under the cap. Then, per line:
   - Locate the companions (cheap pre-check first). Each date source that is a valid
     companion's partner gets `time` (and `lead` for a close when the created minute is
     also valid) passed to `dateFamilyMarkModel` / `dateMarkModel`.
   - **Adjacent** (only U+0020 between `companion.fieldEnd` and `partner.fieldStart`; a
     placed companion always precedes its partner): emit one `Decoration.replace` over
     `[companion.fieldStart - fold, partner.fieldEnd)` carrying the partner's widget.
     `fold` comes from
     `dateMarkSelectionFold(companion.fieldStart, partner.fieldEnd, dateMarkFoldLength(line, companion.fieldStart, contentStart), selection)`.
     If that returns null (any selection touches the span, including the spaces between
     the two fields), emit nothing for the pair. The widget's mousedown already lands
     the caret at the companion start, which reveals both fields.
   - **Separated** (DT3's `closed_at`, DT6's stale-host order): the partner keeps its
     own decoration with the minute. The companion gets a widget-less
     `Decoration.replace({})` over `[companion.fieldStart - fold, companion.fieldEnd)`,
     folding its own space run, with the same caret-in-run rule. The two are
     pair-linked: if either piece's selection fold is null, emit neither.
   - When the partner has no mark source on the line (the date-mark gate counts
     occurrences inside code while the resolver masks code, or the partner sits in
     code), leave the companion undecorated.
   - Collect each line's ranges, sort them by `from`, and add them in order. Push each
     one through `additions` for the incremental path
     (`265b-task-marks-incremental.js`).
   - **Repair flag.** When a line has at least one valid companion, add a
     `Decoration.line({attributes: {"data-bob-date-instants": "<valid keys, space-separated>"}})`
     at `line.from`. It must come before that line's stamp and date ranges in the
     builder. Check that `mapAndReplaceEditorDecorations` replaces it on dirty lines,
     and add `Decoration.line` to the test stub. In `styles.css`, add `created_at` and
     `closed_at` to the Live Preview repair selector, excluding a key inside
     `.cm-line[data-bob-date-instants~="<key>"]`. The reason: a pair-revealed valid
     companion shows as Dataview's ordinary pill while the caret sits in its partner, so
     it must not be flagged, while every invalid companion (DN10–DN15) keeps the dashed
     orange flag. If Dataview's revealed rendering makes DT6's wording "reveals both raw
     fields" untrue in practice, correct the wording in `docs/date-marks.md` (for
     example, "both fields stop folding; the field under the caret shows its raw text").
4. **Tests.** Put them in a new `scripts/test-ledger-tools-date-marks-minutes.cjs`,
   registered in `test:unit`.
   - Model: the label, tooltip, `data-time`, and `data-lead` for DT1–DT7, with lead edge
     cases (0m, 59m, 1h, 1h 1m, 23h 59m, 1d, close before create gives no lead).
   - Live Preview: each DT vector's exact ranges, folds, and pair reveal, plus cases
     with the caret in the companion, in the partner, in the gap between adjacent
     fields, and in the companion's leading run.
   - DN10–DN15: no companion decoration, the partner shows the plain day, and the line
     attribute omits the invalid key.
   - RA2, and a CSS contract check for the new repair selector.
   - A guard that a line without `_at::` never calls `taskInstants`.
5. **Docs.** bob-plugins `docs/develop/plugin-apis.md` gets the `dateMarks` `time`
   option. bob-cli `docs/date-marks.md` gets any detail this phase fixed: `data-lead`,
   the line attribute and repair exclusion, and the reveal wording. Add vectors such as
   DT8 (caret in the companion's leading run) under new IDs. Then build, test, run the
   docs checks, and run `bob plugins sync`.

### Reading view, Tasks results, rollover, and accessibility

Phase `minute-rendered-views`. Repos: bob-plugins (code and tests) and bob-cli (docs).
Depends on `minute-live-preview`; reuse its model, locator, and lead helper.

1. **Carrier.** `span.bob-date-instant` carries `data-key` and `data-minute` (never `::`
   in attributes). It contains the companion's exact raw text plus its leading U+0020
   run, so a hidden companion leaves one visual gap. Confirmation sets
   `data-valid="true"` and `aria-hidden="true"`; the partner mark's `aria-label` already
   names the minute. CSS under `body.bob-date-marks` hides confirmed carriers while
   keeping `textContent` and copy exact. Follow the stamp `.bob-date-mark-source`
   precedent or the Tasks-host clip pattern, whichever tests show keeps both. With marks
   toggled off, every carrier shows its raw text. Confirmation is idempotent. Find
   carriers by querying the DOM at use time, never through stored references.
2. **Reading view (`renderDateMarksIn`).** For text in a `li.task-list-item[data-task]`
   whose own text matches the companion gate, resolve that li's exact source line lazily
   and at most once per li per pass. Use the task-reqs mapping:
   `ctx.getSectionInfo(li)`, then `data-line`, then the checkbox-status check, with the
   section split cached per section. Then:
   - Wrap a companion field whose key is valid on that line, and whose minute equals the
     resolved minute, in a confirmed carrier.
   - Give the partner's mark in that li its time (and lead).
   - With no section info, a status mismatch, or text outside a task li, write no
     minute. Leave the companion text alone (Dataview pills it as today) and show the
     partner's plain day. Document that Dataview `TASK` views and embeds without section
     info degrade this way.
3. **Tasks results.**
   - At order 50 (`renderDateMarksIn` on a description), wrap each companion field that
     matches the grammar in an unconfirmed (visible) carrier.
   - In the frame pass (new fragment, for example
     `src/267a-plugin-date-marks-tasks-instants.js`, called from
     `decorateTasksResultDates`), synthesize the row line as
     `- [S] #task <description source> <suffix>`:
     - `S` is `data-task`, with a space when it is empty.
     - The description source walks `.task-description`. Text nodes are copied verbatim.
       A carrier gives `[key:: minute]`. A `.bob-date-mark[data-date]` gives
       `[field:: date]`, and a repeat mark gives `[repeat:: rule]`. A Bob mark that
       stands for a run field, such as a fresh mark, gives a run-key placeholder. Check
       what `freshnessTrailingRun` needs to count it in the run. A Dataview inline-field
       pill gives `[key:: value]`, and any other element gives its text.
     - The suffix comes from the components. A full-mode inner ISO date gives
       `[created:: D]`, `[scheduled:: D]`, `[completion:: D]`, or `[cancelled:: D]`.
       `.task-recurring` gives `[repeat:: every day]`; only its presence matters.
   - Run `taskInstants` on that line. For each valid companion, confirm its carrier and
     give the matching host mark the minute: `.task-created` for `created_at`, and
     `.task-done` or `.task-cancelled` for `closed_at`. That means the label,
     `aria-label`, `data-time`, and `data-lead`, applied in the same idempotent pass
     that creates the mark.
   - **Short mode.** The partner date comes from the component's relative attribute. A
     companion is accepted iff the bucket computed from its date against today equals
     that attribute (`*-far` accepts any date beyond 7 days on that side). Its carrier
     hides, and the glyph never shows a minute (T11).
   - A missing partner component (for example a query that hides it) leaves the carrier
     visible. Record this as a known limit in the docs.
4. **Rollover.** `relabelRenderedDateMarks` passes `data-time` and `data-lead` back into
   `dateMarkModel`. `+ 19:15` becomes `+ yesterday` in place, keeping `data-time` (RO3),
   and a Tasks-host minute mark relabels the same way.
5. **Accessibility.** Rendered marks with `data-time` get `tabindex="0"`. One delegated
   listener, registered once through `registerDomEvent` on the document (and popout
   documents if the plugin already syncs them), shows the mark's `aria-label`. It fires
   on `focusin` and on a touch tap (`pointerType === "touch"`). It uses Obsidian's
   `displayTooltip` or `setTooltip`, feature-detected the way `293-keep-inbox-render.js`
   does. It never prevents default, so Tasks' click still opens its date editor. If
   Obsidian exports neither function, focusability plus `aria-label` remain. In Live
   Preview, keyboard and touch inspection is the caret or tap reveal from the first
   phase.
6. **Tests.** Put them in a new
   `scripts/test-ledger-tools-date-marks-minutes-rendered.cjs`, registered in
   `test:unit`.
   - Reading view: DT1, DT3, and DT6 with a fake `ctx.getSectionInfo`, plus the
     no-section-info and status-mismatch fallbacks. Check that carrier `textContent`
     equals the raw bytes.
   - Tasks results: T10, T11 (and a short-mode bucket mismatch), T12, a stale-host row,
     and a recurring row (`created_at` stays visible).
   - Toggle off (no upgrade, carriers visible), and a second pass that adds nothing.
   - RO3 and a Tasks-host minute rollover.
   - The focus and touch handler with a stub tooltip function.
7. **Docs.**
   - bob-cli `docs/date-marks.md`: reconcile §Tasks query results, §Surfaces, and
     §Rollover with the carrier class, the reading-view section-info rule and its
     fallback, the short-mode bucket rule, the hidden-component limit, and the focus/tap
     tooltip. Add vectors only under new IDs (for example T13 short-mode bucket
     mismatch, RO4 lead survives rollover). Keep the six minute "Live verification"
     items accurate.
   - bob-cli `docs/task-instants.md` §Rollout: list the date-mark display readers (Live
     Preview, reading view, Tasks results).
   - bob-plugins `docs/bob-ledger-tools.md`: mention minutes in the date-mark bullet.
   - Then build, test, run the docs checks, and run `bob plugins sync`.

## Land agent

The child land agent does four things:

1. It verifies both phases at their tips. That means bob-plugins `npm test` and
   `npm run docs:check`, bob-cli `just docs-check`, fragments within the cap, and no
   `Cargo.toml` or `CHANGELOG.md` edits.
2. It records on `bob-cli-y6.8` which hosts still need `bob plugins sync` before their
   own writers matter (expected: apollo and the Mac; athena was synced by the phases).
3. It runs `sase bead epic-symbols bob-cli-y6.8` and resolves any leftovers.
4. It closes `bob-cli-y6.8` with
   `sase bead close bob-cli-y6.8 --note "<what you verified>"`.

No phase closes `bob-cli-y6.8`, and no agent in this epic closes `bob-cli-y6` or marks
the parent plan done.

## Acceptance

- Live Preview on the day of creation shows `+ 19:15` and `✓ 19:42` (DT1, DT3), and
  `+ 00:00` at midnight (DT5). Older days show the plain label, and the tooltip carries
  `at HH:MM` plus the lead line on closes (DT2, DT7). The caret or a click on either
  piece of a pair reveals both. Copying is exact.
- An invalid companion is a dashed repair pill, and its partner shows the plain day
  (DN10–DN15). A valid companion revealed by its pair is never flagged.
- Reading view and `dash.md` / `blocked.md` Tasks results hide a valid companion and
  show the minute on the created or done mark (T10). Short mode stays glyph-only (T11).
  A mismatch stays visible (T12).
- At midnight `+ 19:15` becomes `+ yesterday` without a reload (RO3).
- Minute marks are named by their full tooltip and inspectable from keyboard and touch.
- Lines without companions render byte-identically. With plugins off, raw fields stay
  readable. `api.dateMarks` v1 stays frozen apart from the additive `time` option.
- `npm test`, both docs checks, and `bob plugins sync` pass. The bead note names the
  hosts still to sync.
