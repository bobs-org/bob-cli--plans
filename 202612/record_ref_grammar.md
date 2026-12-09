---
tier: tale
title: Record references in capture grammar 44
goal:
  Complete bob-cli-w9.3 with exact same-album record refs, atomic refusals, shared JSON
  metadata, and verified grammar 44 behavior.
size: medium
proposed_by: bbugyi200.athena.bob-cli-w9.3
proposed_with: codex/gpt-6-astra
bead: bob-cli-w9.3
create_time: 2026-12-09 10:47:38
status: wip
---

- **PARENT:**
  [202612/record_links.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/record_links.md)
- **BEAD:** bob-cli-w9.3

# Record-reference grammar for bob-cli-w9.3

Implement the `record-ref-grammar` phase of `plan:202612/record_links.md`, tracked by
`bob-cli-w9.3`. A record capture note such as `- complements #plan_mode_is_a_gate` must
write a titled same-album wikilink, report its source span and target to clients, and
refuse unknown, self, and create-title references before any batch writes.

## Scope, decisions, and current state

This is one medium tale because it is one grammar feature with an existing album
catalog, record planner, and capture transaction to extend. It does not need independent
implementation phases. The bead was in progress with no prior implementation or
remaining-work notes when inspected. At inspected HEAD `e2cfb1cb`, grammar is 43, there
is no `record_ref` implementation, and `sase bead epic-symbols bob-cli-w9.3` reports no
entries. Recheck these facts before implementing; retain any intervening work.

The parent epic's reviewer decisions are final and inherited:

- `unknown_hash_word = refuse`: unmatched tag-shaped tokens refuse with bounded
  suggestions and an escaped Keep as text rewrite.
- `clock_tag_spellings = uniform`: all five clock spellings obey record-ref resolution
  in record note text.
- `accept_insert_form = stem`: the later completion phase inserts `#stem`. This phase
  supplies its reusable lexer and resolver, without implementing the completion menu.
- `hidden_links = exclude_reveal`: owned by the plugin phases; this phase preserves
  exact note-bullet `#hide` behavior.
- `memory_record_links = yes`: this phase owns the new decision record and partial
  supersession described below. Do not re-ask the accepted decision.

Governing decisions:

- `decisions:mac-capture-is-a-thin-client`: Rust owns all semantics and metadata.
  Completion and Swift presentation are `bob-cli-w9.4` and `bob-cli-w9.5`, respectively.
- `decisions:capture-keystrokes-have-latency-budgets`: name and measure the parse and
  dry-run lanes; no new task-draft album I/O, no vault scans or per-token body scans,
  and no whole-cache deletion.
- `decisions:capture-sigils-say-where-what-how`: the approved record-note exception
  requires a successor decision, preserving ordinary task typing.
- `decisions:capture-reserves-clock-tags`: task edges retain their clock semantics; the
  approved exception is record note text only.
- `decisions:capture-expands-unique-type-prefixes` and
  `decisions:capture-type-expansion-types-the-lead`: no automatic record-ref acceptance
  or closest-match resolution.
- `decisions:bob-cli-releases-ride-a-daily-train`: one `feat(capture)!: ...`
  implementation commit for grammar 44; leave package versions and `CHANGELOG.md` to the
  release train.

Out of scope: cross-album shorthand, quoted titles or `|alias` shorthand, draft-created
ref targets, creation from an unmatched ref, cabinet work, completion ranking, and Swift
changes. Existing full wikilinks stay literal. The `bob records new|update` command
envelopes and interpretation stay intact.

## Implementation seams

- `capture_language/record.rs` claims records before task syntax, builds
  `RecordNoteIntent`, and currently refuses `#TYPE` through `refuse_record_markers`. It
  must remain free of filesystem I/O.
- `capture_record.rs::resolve_record_intents_with_catalog` supplies parse metadata.
  `CaptureRecordContext` supplies execution's lazy `RecordCatalog`. Both adapters must
  consume the same ref-resolution result.
- `capture/record_note.rs` adapts create/update requests and stages writes;
  `capture_record.rs::record_note_inputs_with_clip_rows` builds note groups.
- `records/catalog.rs::FolderIndex` already reads only immediate Markdown frontmatter,
  exposes `notes`, `lookup_stem`, `nearest_stems`, and file-open counters. Its current
  lookup returns ambiguity for multiple folded matches even if one has the exact case.
  Implement the ref tie-break locally rather than changing unrelated update-target
  behavior.
- `albums/index.rs::alias_text` is the existing Records-index alias sanitizer. Expose or
  extract this helper and reuse it, preserving its existing bytes.
- `capture_parse.rs` projects `ParseRecord`, `CaptureParseSpan`, diagnostics, and
  template source maps. `capture/output.rs` projects `RecordNoteSummary`,
  `NoteFileJson`, human output, and capture error extras.

All source paths above are under `src/native/`.

## 1. Lex references with original source coordinates

Add `capture_language/record_ref.rs`, called from `record.rs`, with a pure scanner and
resolution functions taking caller-supplied catalog data. Export the lexical
eligibility/token result for the following completion phase.

The scanner recognizes a `#` at text start, whitespace, `(`, `[`, or `{`, followed by
the maximal Unicode letter/number or `_`, `/`, `-` run. Preserve punctuation and
apostrophes after the token: `(see #first_watch).` and `#first_watch's` must retain
their surrounding bytes. Glued hashes (`C#`, `##`) remain prose. A bare hash can remain
an unfinished editing token and must not be treated as an unknown word.

Only note bullets, nested note bullets, notes inside bold groups, and an update's
parent-line note admit refs. Identify tokens in create titles for the dedicated refusal.
First-level `key:: value` values remain opaque. Keep group structure, route tokens,
field keys, and unrelated marker validation under their existing owners.

Reuse the shared Markdown protection machinery, computing protection once per item
rather than invoking a full scanner per token. Check coverage:
`dependencies::protected_ranges` alone handles only simple code/wikilinks and is
insufficient for the entire approved contract. Protect code spans and fenced code,
escaped hashes, `%%...%%`/HTML comments, wikilink interiors, Markdown link destinations,
autolinks, and URLs. Preserve visible link-label text according to that contract. Do not
broaden task parsing incidentally.

Preserve exact lowercase `#hide` with the existing Tasks-style boundary test on note
bullets; a record named `hide` is reachable through a full wikilink. Parent-line `#hide`
keeps its current refusal. In eligible record prose, replace the old type-marker refusal
with ref processing, including configured type names and `#on`, `#off`, `#offclock`,
`#off-clock`, `#untracked`. Other unsupported task markers still refuse with
`record_marker_unsupported`.

Record source-global UTF-8 byte ranges before text transformations. In particular, `%c`
removal currently shortens `RecordNoteLine.text`; do not recover hash positions by
adding offsets into that shortened text. Carry edits/source mapping through note
construction, and expand only authored eligible tokens. Imported clipboard text keeps
its existing inert escaping.

## 2. Resolve once and feed both adapters

Resolve against the item's own album using one disk-backed `FolderIndex` snapshot per
album per invocation. The existing staged record overlay still supports normal batch
creates/updates, but it must not become a ref-target catalog: neither earlier nor later
newly created draft records are targets. Target titles also come from the stable catalog
snapshot.

Use addressable immediate sibling stems, checking `record::is_addressable_update_stem`;
suggestions additionally must round-trip through the hash token alphabet. Exact case
wins, otherwise accept one case-folded match. Multiple folded matches refuse and
identify candidates; do not change existing record destination collision behavior. Use
the same title rule as the album index, including its fallback for missing titles.

Resolve self identity from the planner's actual create stem (including an explicit stem)
or resolved update target, not merely the user's title or case spelling. Apply these
outcomes consistently to parse, preview, and commit:

| Condition                                  | Result                                                                                |
| ------------------------------------------ | ------------------------------------------------------------------------------------- | ------------------ |
| Eligible sibling                           | `resolved`; expand to `[[album_dir/stem                                               | sanitized title]]` |
| Current record                             | `self`; `record_ref_self`, Keep as text rewrite                                       |
| Tag-shaped token in create title           | `in_title`; `record_ref_in_title`, teach moving it to a bullet and offer Keep as text |
| Unknown or ambiguous sibling               | `unknown`; `record_ref_unknown`, bounded explicit suggestions and Keep as text        |
| Token contains `/`                         | Refuse as unsupported nested shorthand; Keep as text only                             |
| All-digit token with a matching sibling    | Resolve normally, including self protection                                           |
| All-digit token without a matching sibling | Literal text, with no unknown-ref refusal                                             |

Suggestions are at most three distinct, safe sibling replacements, from `nearest_stems`
plus title/alias matching, followed by Keep as text. No self, reserved `hide`, or
unaddressable suggestions. Escaping replaces only the authored token with `\#word`; it
never loses punctuation or surrounding text.

Keep one typed result containing occurrences, resolved targets, replacements, and
refusals. Both `resolve_record_intents_with_catalog` and `plan_record_note_item` use it.
Apply successful edits to note inputs before calling the records renderer, rather than
postprocessing arbitrary rendered Markdown. No expansion in fields, pre-existing notes,
or generated walk lines. Any refusal fails the whole capture transaction, including
earlier ordinary task items and staged album/walk edits. Use existing guarded write
behavior.

## 3. Publish spans, diagnostics, and link metadata

Add `record_ref` to the semantic span vocabulary. Its wire span has the existing
`start`/`end`/`kind` fields plus `state` equal to `resolved`, `unknown`, `self`, or
`in_title`; resolved spans also carry `path` and `title`. Add these optional fields at
the appropriate wire projection, omitting them on unrelated span kinds. Report spans
even on refused drafts. Keep the JSON schema version unchanged.

Add `links: [{stem, path, title, span: {start, end}}]` to parse `record` objects
(top-level and per item), execution's existing `record_note` summary, and
`note_files[]`. Preserve existing container names; the epic's shorthand `record.links`
does not authorize renaming `record_note`. Paths use canonical vault-relative Markdown
paths, while rendered wikilink destinations omit `.md`. Keep one entry per resolved
occurrence in source order so each span is meaningful; the success summary lists
distinct target titles in first-use order. Empty record link arrays are valid; ordinary
task payloads stay intact.

Append `· +N links → <Title>[, <Title>…]` to human record success copy for distinct
referenced targets. Repeated occurrences must not misleadingly claim multiple different
target records.

Reuse `DiagnosticRewrite` and the existing diagnostic/refusal mechanism. The present
`Diagnostic` has one optional `rewrite`, not a menu array: emit bounded diagnostic
choices with that established shape so each suggested replacement and Keep as text
remains independently actionable. Carry the same structured choices into JSON capture
failures through existing error extras, with stable error codes and useful human
wording. Do not substitute automatic rewriting for an explicit choice.

Map new ref ranges and rewrite ranges through
`map_template_record_entry`/`map_instance_rewrite` just like existing fields and
diagnostics. A non-contiguous template mapping must not emit an unsafe splice. Test
non-ASCII prefixes, CRLF, multiple bulk items, and `%c` before and after a token so
every client sees original draft byte coordinates.

Set `GRAMMAR_REVISION` to 44 with an explanatory revision paragraph, update the grammar
mention in `capture_complete/cli.rs`, and update active grammar assertions, including
`capture_language/tests/notebook.rs`. Historical revision descriptions stay historical.
Leave record-ref menu behavior to the dependent completion phase.

## 4. Regression and performance verification

Extend focused unit coverage in `capture_language/tests/record.rs` (or a dedicated
record-ref test module), catalog/adapter coverage in `capture_record.rs`, and real CLI
coverage in `tests/cli/capture/record.rs`. Cover:

- Create/update, parent-line update notes, first-level/nested/grouped notes, multiple
  refs, repeated refs, Unicode stems, exact-case ties, ambiguity, safe title aliases,
  and punctuation preservation.
- Every refusal/rewrite above, create self with implicit and explicit stems, all-digit
  hit/miss, slash tokens, reserved `#hide` and its parent-line refusal, all five clock
  spellings, and configured task-type names.
- Every protected-region class and opaque field values; `C#`, `##`, escaped tokens, and
  existing full wikilinks remain inert.
- Two albums in one bulk draft, task `#type` unchanged, no draft-local targets, and a
  later refusal leaving all vault files unchanged.
- Actual JSON spans and link arrays, including refused parse output, usable rewrites,
  template mappings, and stable human success text.
- Fixed-clock dry-run Markdown equal to committed bytes, including generated album
  index/walk effects; direct `bob records new|update` stays literal.

Lane cost is record-item `capture-parse` and `capture --dry-run`/commit. Keep a release
baseline binary before source edits and compare it with the implementation on the same
fixture/vault and machine. The current `scripts/dev/bench_capture` has plain
parse/dry-run lanes but no record parse/dry-run lane. Extend its existing harness with
narrowly scoped record lanes or explicit record-draft input, plus its harness
self-tests, then run both binaries through that harness. Include an unchanged ordinary
record draft for comparable successful baseline timing and a ref draft for the new path;
do not equate a fast baseline refusal with successful new work.

Measure plain task parse/dry-run and record parse/dry-run before and after, recording
p50/p95, machine, release SHAs, fixture size, sample counts, payload bytes, and peak
RSS. Use at least the harness defaults of one warmup and five measured runs. Add
deterministic guards using existing catalog counters: plain tasks open zero album files;
repeated refs/items in one album do not reopen its frontmatter; N versus 4N albums scale
approximately linearly without sibling body reads for ref lookup. Refactor repeated
lookup/protection work if these guards expose multiplication by token count.

The frozen Mac budgets and >20% regression gate in
`decisions:capture-keystrokes-have-latency-budgets` apply. Host timings are floors, not
Mac acceptance. Attempt the equivalent Mac release comparison using the existing runbook
and audited repository access; explicitly record unavailable Mac measurements for the
epic land agent. Do not claim a Mac budget pass from Linux timings or waive a measured
regression.

Run targeted record suites during development, then `cargo fmt --all`, `just check`,
`just docs-check`, and `python3 -B scripts/dev/test_bench_capture.py` if the harness
changed. Use `/sase_monitor` for long commands as required by the single-turn workflow.
If a check fails identically on the clean base, record the evidence as a
`PROPOSED FOLLOW-UP:` note on this phase (and cite an existing tracking bead when
known); that pre-existing failure does not keep this phase open.

## 5. Documentation, authorized memory, and completion

Read the docs reference memory before edits. Update the record-note workflow and
grammar/spans/JSON sections in `docs/capture.md`, the marker and Hidden notes discussion
in `docs/records.md`, and the owning record sections of
`docs/reference/capture-syntax.md` and `docs/reference/json-outputs.md` as needed for
consistent exact syntax and examples. Document escaping, refusals, clock-spelling
compatibility, snapshot scope, and the new metadata. Do not rewrite the sibling plugin
phase's Record Link indexing rules. Update relevant user-visible help. Regenerate CLI
documentation if required by the existing docs workflow.

Use `/sase_memory_write` before memory edits. The inherited accepted
`memory_record_links = yes` authorizes these phase-specific changes:

1. Add `decisions:record-hash-names-a-sibling`, titled "In A Record Note, `#` Names A
   Sibling Record", under `sase/memory/decisions/`. State scope, exact/refuse semantics,
   protected placements, reserved hide, uniform clock spellings, no auto-apply, stored
   titled wikilinks, tradeoffs, and reopening conditions. Cite
   `plan:202612/record_links.md`, this plan, and the implemented docs as evidence.
   Derive rationale from the approved epic, not invented historical explanations.
2. In `decisions:capture-sigils-say-where-what-how`, retain the accepted body and
   existing supersession links. Add the successor to `superseded_by`, retain
   `metadata.status: superseded-in-part`, and add a short back-link naming the
   record-note exception. Other memory changes belong to the other epic phases, not this
   grammar implementation.
3. Run `sase memory init`; do not hand-edit generated instruction files.

Record completed behavior, test results, performance numbers, and the published
wire/helper contract on `bob-cli-w9.3` so its dependent completion and Mac phases can
consume the evidence. Discovered out-of-scope work goes only into
`sase bead note bob-cli-w9.3 'PROPOSED FOLLOW-UP: ...'`, never a new task bead from this
phase worker.

Before completion, run `sase bead epic-symbols bob-cli-w9.3` again and resolve every
remaining entry or re-key it to a still-open appropriate phase/epic. Close only
`bob-cli-w9.3` with a note describing what was verified. Do not close `bob-cli-w9` or
any ancestor plan bead and do not manually reset this phase's status. Finish through
`/sase_final` with one `feat(capture)!: ...` implementation commit whose body names the
unknown hash/clock-spelling compatibility changes, grammar 44, and bench results.
