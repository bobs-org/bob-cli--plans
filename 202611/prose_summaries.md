---
tier: epic
title: Required prose summaries
goal: "Every prose note carries a one-line `summary:` that bob checks, cards and
  cabinets show, and conversions preserve. Prose sections can hold an optional one-line
  summary that renders as a dek under the heading. Extract lifts a section summary into
  frontmatter, or prompts for one when the section has none. Inline lowers the note's
  summary back into its section. The vault's existing prose notes all have summaries.

  "
decisions:
  adopt_requires_summary:
    ask:
      Should converting a note to prose (bob prose adopt -w and Convert note to prose…)
      also require a summary?
    choices:
      require:
        adopt -w refuses without one, and the Convert modal gains the same Summary field
        as extract
      nudge:
        adopt takes -S but still converts without one; the finding and the card's ＋ Add
        summary nudge
    default: require
    why:
      every prose note bob creates then starts with a summary, so the rule has no back
      door
    answer: require
  memory_glossary:
    ask:
      Update the Prose Card, Prose Note, and Cabinet glossary strands for required
      summaries?
    memory:
      - glossary:Prose Card
      - glossary:Prose Note
      - glossary:Cabinet
    corrects: A missing dek shows nothing.
    default: true
    answer: true
  memory_decision_record:
    ask:
      Record the summary design (frontmatter plus one-line [!summary] section callouts)
      as a decision?
    memory:
      - decisions
    default: false
    answer: false
phases:
  - id: cli-model
    title: bob summary model, findings, and outline fields
    depends_on: []
    size: medium
    description:
      "cli-model: add one summary helper for the frontmatter rules and the
      section-summary grammar. Emit summary findings, add outline JSON fields and the
      stub rule, show summaries in `bob prose list` and `bob prose outline`, and
      document the contract in docs/prose.md."
  - id: cli-convert
    title: Summaries through extract, inline, and adopt
    depends_on:
      - cli-model
    size: medium
    description:
      "cli-convert: lift section summaries into frontmatter on extract and lower them
      back on inline. Add `-S, --summary` to extract and adopt with the summary-required
      refusal, report the summary in ProseConversion, extend the round-trip tests, and
      update docs."
  - id: prose-plugin
    title: Bob Prose modals and section deks
    depends_on:
      - cli-convert
    size: medium
    description:
      "prose-plugin: in bob-articles, add the required Summary field to the extract
      modal (plus adopt per decision). Keep inputs focused across re-previews, draw
      one-line summary callouts as section deks, handle older bob, and ship docs, tests,
      version, and sync."
  - id: card-plugin
    title: Prose Card, Prose cabinet, and Outline cabinet summaries
    depends_on:
      - cli-model
    size: medium
    description:
      "card-plugin: in bob-ledger-tools, add the Prose Card's ＋ Add summary ghost. Give
      Prose cabinet rows muted summaries, add-summary ghosts, a missing-summary chip,
      and summary-aware repaint. Show section summaries in the Outline cabinet. Ship
      docs, tests, version, and sync."
  - id: vault
    title: Summaries for the vault's prose notes
    depends_on:
      - cli-model
    size: xsmall
    description:
      'vault: write summaries for every prose note in the vault. Add `summary: ""` to
      the prose template, a Summary column to prose.base, and the rule to the vault''s
      AGENTS.md. Verify with `bob prose list`.'
  - id: memory
    title: Glossary and decision memory
    depends_on:
      - cli-convert
      - prose-plugin
      - card-plugin
      - vault
    size: small
    description:
      "memory: apply the accepted memory decisions (the glossary strand updates led by
      the Prose Card correction, plus the decision record when accepted) through
      /sase_memory_write. Then regenerate AGENTS.md and the docs glossary."
proposed_by: bbugyi200.apollo.ge
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-11-29 11:52:58
status: wip
---

- **PROMPT:**
  [prompts/202611/prose_summaries.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202611/prose_summaries.md)

# Plan: Required prose summaries

## Why and what

A prose note's one-line `summary:` is currently optional. The Prose Card shows it as an
italic dek when present and shows nothing when it is missing. The Prose cabinet appends
it after the child's link. bob never checks it. `bob prose inline` even refuses a note
that has one, because `summary` is not in its absorbed-key list. Prose sections have no
summary at all, so a summary cannot survive the extract → inline → extract round trip.

After this epic:

- A summary is **required** on prose notes. bob reports a missing or ill-shaped summary
  as a finding. Every bob gesture that creates a prose note asks for one.
- A prose **section** may carry a summary as a one-line `[!summary]` callout directly
  under its heading. It renders as the section's dek, matching the Prose Card dek under
  the note title.
- Extract moves a section's summary into the new note's frontmatter. Inline moves it
  back. A section without a summary gets prompted for one at extract time.
- Summaries show everywhere a prose note is listed: Prose Card, Prose cabinet rows,
  Outline cabinet rows (section summaries), `bob prose list` and `outline`, and the
  vault's `prose.base`.

Governing decisions:

- `decisions:prose-notes-are-owned-prose`: a section summary is authored content that
  bob derives at read time, never a stored section type. The formatter never adds,
  moves, or rewrites one. Only extract and inline move a summary, together with the
  words it describes.
- `decisions:cabinets-absorb-catalogs-at-render-time`: the Prose cabinet stays derived
  and writes nothing.
- `decisions:q-and-ctrl-bracket-mirror-esc`: `q` types inside the new Summary inputs.
- `decisions:bob-cli-releases-ride-a-daily-train`: the commits that make `extract -w`
  and `adopt -w` refuse without a summary are CLI contract breaks. Mark them `!`, and
  never edit `Cargo.toml` versions or `CHANGELOG.md`.

## Shared contract (all phases implement against this)

### Note summary

A prose note's summary is its frontmatter `summary:` value, decoded as a YAML string and
trimmed. Plain and quoted forms are both accepted; reuse or share `decode_summary` from
`src/native/notebooks/scan.rs`. A summary is valid when it is nonblank, a single line,
and at most 140 characters (characters, not bytes). These are the same rules notebooks
and areas already apply (`src/native/notebooks/rules.rs` `summary_findings`,
`src/native/areas/graph.rs` `add_summary_findings`). Inline Markdown is allowed; cards
already clean links for display.

### Section summary grammar

A **section summary** belongs to any heading the prose section model counts (rule N1) in
an area, project, or prose note. A line is that heading's summary when all of these
hold:

1. It is the first non-blank line after the heading line, or after the underline for a
   Setext heading, inside that section's body.
2. It is a top-level quote line of the form `> [!summary] TEXT`:
   - the space after `>` is optional;
   - the callout type `summary` matches ASCII case-insensitively;
   - there is no `|metadata` and no `+`/`-` fold marker;
   - `TEXT` is nonblank after trimming.
3. The next line is blank or a heading, or there is no next line. A summary callout has
   no body and no lazy continuation.

Anything else is ordinary authored prose. That covers multi-line summary callouts (for
example a meeting recap's `> [!summary] TL;DR` with body lines), `[!summary|section]`
annotation cards, a summary callout further down a section, and callouts in the
preamble.

bob writes exactly `> [!summary] TEXT`: lowercase type, one space before the text.
Section summaries are optional. bob writes one only when inline moves a note's own
summary into its section. The formatter leaves summary lines exactly as authored. F5 and
F6 already give the heading/summary/body spacing.

Put both rules in one helper module, e.g. `src/native/prose/summary.rs`, with:

- note-summary decode and validation;
- `section_summary(lines, heading, body_range) -> Option<{ line, text }>`;
- the canonical writer for the callout line.

Outline, findings, the section model, extract, and inline all call it. Nothing else
re-implements the grammar.

### Findings (ArticlePlan, prose notes)

All three are warnings. bob owns the final wording; the strings below are the intended
voice.

| Code                | Line                                              | Message / hint                                                               |
| ------------------- | ------------------------------------------------- | ---------------------------------------------------------------------------- |
| `summary-missing`   | the `summary:` line when the key is blank, else 1 | "prose note has no summary" / "Add a one-line `summary:` to the frontmatter" |
| `summary-multiline` | the `summary:` line                               | "summary spans more than one line" / "Keep `summary:` to one line"           |
| `summary-long`      | the `summary:` line, or a section summary's line  | "summary is over 140 characters" / "Tighten it to 140 characters or fewer"   |

Formatting never refuses over a summary. Legacy notes keep formatting and carry the
finding until they get one. Nightly's `format -a -c` exit status is unchanged.

### Outline JSON (ArticlePlan v1; additive, `schema_version` stays 1)

- `outline.summary`: the decoded summary's first line, trimmed, or `null` when it is
  missing or blank. `empty_outline` sets `null`.
- `outline.sections[].summary`: `{ "line": N, "text": "…" }`, where `N` is the 1-based
  input line, or `null`.
- Stub rule: when deciding `stub`, ignore the section summary line. A section that holds
  only its summary, optionally with TODO/TBD markers, is still "to write". This makes
  outlining with headings plus summaries a first-class drafting style. Word counts still
  include the summary, the same way they include heading text.

### Conversion

**Extract.**

- The effective summary is chosen in this order: a nonblank `--summary`, then the
  section summary, then none.
- **Frontmatter (X2).** The new note's frontmatter gains `summary:`
  (`yaml_string_scalar`) right after `title:`.
- **Body (X3).** When the section has a summary, its line and the one seam blank after
  it leave the moved body, because the summary now lives in frontmatter. Summaries on
  moved sub-sections stay verbatim and become the new note's section summaries.
- **Invariants (X6).** The token comparison drops the host's section summary line. The
  verify hook also checks that the written note's `summary:` equals the effective
  summary. When `--summary` replaces a different section summary, the plan carries a
  `summary-replaced` info finding that quotes the old text, so the loss is visible under
  L3.
- **Preview with no summary.** It still succeeds, with `summary: null` and the new
  note's own `summary-missing` finding from its format pass. The human preview says so.
- **Write with no summary.** `extract -w` refuses with `summary-required` before lock or
  sync. Message: "A prose note needs a one-line summary". Hint: `Pass -S "…" or add
  > [!summary] … under the heading`.
- **Bad or long `--summary`.** A value containing a newline refuses with
  `summary-multiline`. A value over 140 characters adds a `summary-long` finding and
  does not refuse.
- **Fingerprint (W2).** The fingerprint excludes the summary text, the same way it
  already excludes `created:`. The summary decides file content, not which files change,
  so the modal can write freshly typed text without a `plan-changed` bounce.
- **ProseConversion.** It gains `summary`:
  `{ "text": "…", "source": "section" | "option" | "note", "line": N | null }`, or
  `null`. Extract reports `section`, with the host callout's line, or `option`. Inline
  reports `note`.
- **Human preview.** It prints one line right after the notice:
  - `summary  “…”  from the section` (dim source);
  - `from -S`;
  - or yellow `summary  missing · pass -S "…" to write`.

**Inline.**

- **Absorbed keys (I4).** `summary` joins `ABSORBED_FRONTMATTER`.
- **Body (I7).** When the note's summary is nonblank, the spliced body starts with
  `> [!summary] TEXT`, then one blank line, then the demoted body. An empty body leaves
  just the callout.
- **Bad summary.** A multi-line `summary` refuses with `summary-multiline`, with the
  hint "Make `summary:` one line, then inline". A missing or blank summary inlines
  without a callout.
- **Round trip (L1).**
  - `inline(extract(S))` restores S byte for byte, including a canonical section
    summary. A non-canonical spelling such as `>[!SUMMARY] x` comes back canonical.
  - `extract(inline(N))` restores N's `summary:`.

**Adopt.**

> [!decision] adopt_requires_summary = require

- `-S, --summary` inserts `summary: "…"` right after the inserted type line. It replaces
  an existing blank `summary:` key in place. A nonblank existing summary is replaced and
  the diff shows it.
- `adopt -w` refuses with `summary-required` (status `skipped`, exit 2) when the result
  has no nonblank summary.
- The preview and `--stdin` never refuse for this. They carry the `summary-missing`
  finding, and the Bob Prose modal enforces the field.
- An already-prose note stays a successful no-op. Adopt never edits its summary; the
  Property Editor does.

> [!decision] adopt_requires_summary = nudge

- `-S` behaves the same, but `adopt -w` converts without a summary. The
  `summary-missing` finding and the Prose Card's ＋ Add summary do the nudging.

**CLI.**

- Add `-S, --summary SUMMARY` to `bob prose extract` and `bob prose adopt`, sorted with
  the other options. Uppercase `S` because `-s` is already `--section` and `--stdin`
  there. Help text: "One-line summary for the prose note's `summary:` (extract: replaces
  a section summary)".
- Add FreeText completion entries in `src/native/completion/kinds.rs`.
- Run `just docs-gen`.

### Look and feel (plugins)

**Section deks (Bob Prose CSS).** A one-line `[!summary]` callout (no metadata, no fold,
no body) reads as the section's dek, in the same voice as the Prose Card dek under the
note title:

- no box, background, border, or icon;
- normal weight, italic, `--text-muted`;
- body font (serif under `.bob-article-serif`), balanced wrap;
- pulled close to the heading above it, with the normal paragraph gap below.

It must not match `[!summary|section]` annotation cards or summary callouts with a body.
It applies in Reading view and Live Preview, in any note, so area and project sections
get it too. Live Preview reveals the raw line under the cursor as usual. Verify the
callout DOM in real Obsidian before settling the selector, and use the repo's
real-Obsidian acceptance harness where it applies.

**Prose Card.**

- A missing summary shows a quiet `＋ Add summary` ghost where the dek would sit. It
  uses the Notebook Card ghost's look; share the class rather than copying the CSS.
- Clicking the ghost opens the Property Editor on `summary`.
- `=` still focuses `title`.
- The lint chip counts the new findings with no extra work.

**Outline cabinet.** A row whose section has `summary` gets a second line under its
title: muted italic, one line with an ellipsis, and the full text in a tooltip. Rows
without one keep today's shape. A section holding only its summary still shows
`to write`.

**Prose cabinet.**

- **Row shape.** Rows keep the inline `link — summary` shape of the sibling Areas and
  Notebooks cabinet rows. Style the summary span like `bob-areas-summary`; today
  `bob-cabinet-prose-*` has no CSS.
- **Missing summary.** A row without a summary ends in an inline `＋ Add summary` ghost
  like `bob-areas-add-summary`. It opens the child note and focuses `summary`, following
  the `apiNotebookOpenSummary` precedent.
- **Header chip.** When any child lacks a summary, the header carries the attention chip
  `{ icon: "⚠", word: "no summary", count: N }`. Its tooltip reads "N prose notes need
  a one-line summary", and it adds the `problems` signature `summary-missing:N`.
  Problems never open a cabinet.
- **Repaint.** The paint key and digest include each child's summary, so editing a
  child's summary repaints the parent's cabinet. Today only membership changes repaint.

**Extract modal (Bob Prose).**

- **Order:** heading, status/notice, counts, **Summary**, **New prose note name**,
  findings, diffs, buttons.
- **The field.**
  - Label: "Summary". Placeholder: "One line on what this piece says".
  - When bob reports `source: "section"`, prefill it from `plan.summary.text` and add a
    quiet caption: "From the section's summary".
  - When it is empty, focus it on open.
- **Blank summary.** Extract stays disabled while the summary is blank. Enter with a
  blank summary writes nothing and shows the quiet status "Add a one-line summary to
  extract".
- **Live preview.**
  - Typing re-previews with the stem field's 350 ms debounce and generation guard,
    passing `--summary=<text>`. The `=` form keeps a leading `-` safe.
  - bob's findings, such as `summary-long`, show in the findings list. The plugin
    computes no limits itself.
- **Focus.** A re-preview must keep both inputs mounted, with focus and caret intact.
  Today `render()` rebuilds everything and drops focus. Re-render only the dynamic
  blocks; this fixes the stem field too.
- **Keys.** `q` types in both inputs: extend the existing `stemInput` exclusion.
- **Confirm.** It passes `--summary=<current text>` and `-e <fingerprint>`. The
  fingerprint excludes the summary, so pressing Enter right after typing writes exactly
  what was typed.
- **Prose field.** The input is a vault-writing prose surface. Declare
  `// bob-text: prose S17 …` and attach the navigation plugin's `api.proseField` with
  `sourcePath` when it is available (the S12 `NotebookCreateModal` precedent). Add S17
  to `scripts/fixtures/prose-fields.json` and the test's exact set, and update the
  S-range in docs/develop/architecture.md.

> [!decision] adopt_requires_summary = require

**Convert note to prose modal.**

- It shows the same Summary field (S18) when `notes[0].outline.summary` is `null`.
- Typing re-runs `adopt --stdin --summary=…` on the same debounce so the diff stays
  current.
- Convert stays disabled while the summary is blank.

**Older bob.** If an extract preview lacks the `summary` key, or an adopt plan's outline
lacks `summary`, render today's modal with no field. Show "Update bob to add prose
summaries" once per session. Follow the existing "Update bob to extract prose sections"
pattern.

### Non-goals

- No stored section type, no formatter edits to summaries, and no requirement that
  sections have summaries.
- Stub link bullets do not carry the child's summary; the Prose cabinet shows it.
- No summary generation by bob, and no Mac Capture changes.

## Phase cli-model — bob summary model, findings, and outline fields

bob-cli, `src/native/prose/`.

1. Add the summary helper module from the shared contract. Wire `marker::parse_options`
   (or a sibling) to read the note summary, keeping the existing YAML helpers
   (`frontmatter_value`, `trim_yaml_scalar`).
2. Emit `summary-missing`, `summary-multiline`, and `summary-long` from `format` (in
   `mod.rs`, next to `title_heading`). Emit `summary-long` for each long section summary
   too.
3. Add `outline.summary` and `sections[].summary` (`outline.rs`), and teach `is_stub` to
   skip the section summary line.
4. Expose `section_summary` through the section model (`section_model.rs`) so
   cli-convert can use it for host sections.
5. Human output (`render.rs`):
   - **`list_human`:** under each row, an indented dim summary line, cut with `…` to the
     table width, or a yellow `no summary`. When N > 0 the footer adds
     `· N missing a summary`.
   - **`outline_human`:** the note summary as a dim line under the header, and each
     section summary as a dim line under its row, aligned to the title column.
6. Tests in `src/native/prose/tests/`:
   - **Grammar positives:** ATX and Setext headings, CRLF, BOM, an uppercase type, a
     missing space after `>`.
   - **Grammar negatives:** a body line, a lazy continuation, `|section` metadata, a
     fold marker, a later callout, the preamble, an empty text.
   - **Findings:** each code and its line.
   - **Outline:** the JSON fields, a stub holding only its summary, and the human list
     and outline output.
7. Docs:
   - `docs/prose.md`: the marker example's `summary` comment, a new "Summaries" section
     carrying the shared contract's note and section rules, the Findings table, and the
     ArticlePlan JSON fields.
   - `docs/reference/vault-format.md` ("Prose notes"): summary required.
   - `docs/reference/json-outputs.md`: the outline row's field list.
   - Run `just docs-check`.
8. Gates: `cargo test` (prose and notebooks), `cargo clippy --all-targets`, and
   `just docs-check`.

## Phase cli-convert — Summaries through extract, inline, and adopt

bob-cli. The rules are the shared contract's Conversion and CLI subsections.

1. **Extract (`convert/extract.rs`).**
   - Thread `summary: Option<&str>` into `plan_extract`.
   - Lift the section summary, write the `summary:` key, and drop the lifted line in
     `promote_body`.
   - Extend X6 verification and `verify_written`.
   - Add the `summary-replaced`, `summary-required`, and `summary-multiline` paths.
   - Add `ConversionReport.summary` and the human preview line.
   - Keep `fingerprint_for` summary-free.
2. **Inline (`convert/inline.rs`).** Absorb `summary`, prepend the canonical callout in
   `demoted_body`/`splice_parent`, add the multi-line refusal, and report `summary` with
   source `note`.
3. **Adopt (`mod.rs` `adopt`, `marker.rs`, `cli.rs` `run_adopt`).** Add `-S` insertion.
   Per `adopt_requires_summary`, either add the `-w` refusal (`require`) or keep only
   the finding (`nudge`).
4. **CLI (`cli.rs` and `completion/kinds.rs`).** Add `-S, --summary` to extract and
   adopt, update the examples in `after_help`, and run `just docs-gen`.
5. **Tests.**
   - Extract and inline unit tests for every new refusal and finding.
   - The `ConversionReport.summary` shape for each source.
   - `extract -w` without a summary refuses, and with `-S` writes the key in the X2
     order.
   - Extend the `extract_then_inline_preserves_eligible_sections` proptest with
     summary-bearing sections (none, canonical, non-canonical) and assert L1 both ways.
   - Adopt with and without `-S`.
6. **Docs (`docs/prose.md`).**
   - X2, X3, X6, X7 (the focus is the first body line after the lifted summary), I4, I7,
     L1, and W2 (the summary is excluded).
   - The CLI option lists and Examples, the refusal codes, the ProseConversion JSON
     example and field text, and "Toggle dispatch" (the modal asks for a summary).
   - `docs/reference/json-outputs.md` if the row text changes.
7. **Commits.** `feat(prose)!:` for the refusal behavior, per
   `decisions:bob-cli-releases-ride-a-daily-train`.
8. **Local bob.** After landing, check that the installed `bob prose extract --help`
   shows `--summary`. If it does not, run `just install` from an up-to-date bob-cli
   checkout so the plugin phases can check against the real app.

## Phase prose-plugin — Bob Prose modals and section deks

bob-plugins linked repo (open with `/sase_repo`; read its AGENTS.md), plugin
`bob-articles`. Edit the `src/` fragments and never `main.js`. Implement the shared
contract's "Section deks", "Extract modal", conditional Convert modal, and "Older bob"
parts.

1. **Argv (`src/027-prose-conversion.js`).** Add `summary` to the argv builder as
   `--summary=<text>`, for both preview and write. The decoder accepts the optional
   `summary` object.
2. **Extract modal (`src/045-prose-conversion-modal.js`).**
   - Add the Summary field with prefill and caption.
   - Restructure `render()` so the inputs persist and only the status, counts, findings,
     and diffs re-render.
   - Add the summary debounce next to `queueStemPreview`, extend the `q` exclusion, and
     gate confirm on a nonblank summary.
3. **Confirm (`src/030-plugin.js`).** Thread the summary through
   `articleToggleProseSection` and the confirm path (`articlePresentProseConversion`,
   about lines 664–702), and add the older-bob detection and its once-per-session
   notice.
4. **Convert modal** (`src/040-modal-settings.js` `BobArticleAdoptModal` and
   `articleAdoptActive`), per decision `require`: add the Summary field and its
   debounced `adopt --stdin --summary=…` refresh.
5. **Section deks (`styles.css`).** Add the dek rules. Check the title-only callout DOM
   in Reading view and Live Preview in real Obsidian, and record what the selector
   relies on in a CSS comment.
6. **Tests (`scripts/test-bob-articles.cjs`).**
   - Extend the `proseConversion()` fixture with `summary`.
   - Argv carries `--summary=`.
   - The prefill and caption, the blank gating and its status, debounced re-preview
     keeping focus and value, confirm passing the typed summary, older-bob fallback, and
     the adopt field.
   - The prose-field fixture: S17 (and S18).
7. **Docs (`docs/bob-articles.md`).** Update "Formatting prose notes": the modal's
   Summary field, the section deks, and `q` typing. Update
   docs/develop/architecture.md's S-range.
8. **Release.** Bump the `bob-articles` minor version, then run `npm run build`,
   `npm test`, `npm run docs:gen`, and `npm run docs:check`.
9. **Sync.** Run `bob plugins sync`, following AGENTS.md if sync refuses. If card-plugin
   lands first, a generated-inventory conflict resolves by rebasing and rerunning
   `npm run docs:gen`.

## Phase card-plugin — Prose Card, Prose cabinet, and Outline cabinet summaries

bob-plugins linked repo, plugin `bob-ledger-tools` (edit the `src/` fragments).
Implement the shared contract's "Prose Card", "Outline cabinet", and "Prose cabinet"
parts.

1. **Prose Card** (`src/249l-…-model.js` `summaryMissing`, `src/249m-…-dom.js`, host
   `src/249n-…-host.js`).
   - Add the ghost and route it to `openPropertyEditor({ filePath, key: "summary" })`.
   - Share the ghost class with the Notebook Card (`src/249h-…`, CSS around `styles.css`
     13645–13686).
2. **Outline cabinet (`src/249p-…-outline.js` about 217–245, CSS about 13831–13881).**
   Add the second line for `section.summary.text` and feature-detect the key.
3. **Prose cabinet (`src/241tc-plugin-cabinet-prose.js`).**
   - Add the muted summary styling and the inline add-summary ghost (reuse the areas and
     notebooks catalog code paths, `241ai`/`241c`/`241d:827`).
   - Return `attention` and `problems` from `cabinetProseAppliesFor`.
   - Make `cabinetProseDigestOf` or the paint key summary-aware.
   - Make sure a child's frontmatter change re-evaluates the parent's cabinet, and add a
     listener if the nav tree index does not already fire for summary edits.
4. **Tests.**
   - `scripts/test-ledger-tools-prose-note-card-stub.cjs`: the ghost present when
     missing and absent when set, the click target, and `=` still on title.
   - `scripts/test-ledger-tools-cabinets-prose.cjs`: the muted summary, the ghost, chip
     count and tooltip, and repaint on a summary-only edit.
   - Outline row tests with and without a section summary, plus fixtures under
     `scripts/fixtures/note-cards/prose-*.md`.
   - `npm run test:e2e:cabinets` when the real-Obsidian harness is available.
5. **Docs.**
   - `docs/prose-card.md`: replace "Absence of a dek is normal: no ghost, no nag." and
     describe the ghost and the Outline rows' section summaries.
   - `docs/cabinets.md`: the Prose row and the missing-summary chip.
   - `docs/area-and-project-cards.md`: the Prose cabinet.
6. **Release.** Bump the `bob-ledger-tools` minor version, then run `npm run build`,
   `npm test`, `npm run docs:gen`, `npm run docs:check`, and `bob plugins sync`.

## Phase vault — Summaries for the vault's prose notes

The Bob vault at `~/bob`. Follow its AGENTS.md: inspect `git status` first, change only
these files, and commit only them with
`git -C ~/bob add <files> && git -C ~/bob commit`. Never use `/sase_git_commit` there.

1. **Find the notes.** Enumerate prose notes with the new bob
   (`cargo run -q -- prose list -f json` from bob-cli, or the installed bob once it has
   cli-model). Planning found exactly one: `sase_blog_contents.md`. Add after its
   `type:` line:

   ```yaml
   summary:
     "Why I built SASE, my open-source meta-harness for coding agents, what it can do,
     and why it still isn't ready."
   ```

   Any prose note that appeared since planning gets a summary of the same kind: one line
   in Bryan's first-person voice, at most 140 characters, saying what the piece argues
   or covers, written from its own text. Do not invent claims.

2. **Template (`_templates/new_prose.md`).** Add `summary: ""` after the `type:` line,
   matching `_templates/new_notebook.md`. The new note's Prose Card then shows ＋ Add
   summary, and bob reports `summary-missing` until it is filled.
3. **Base (`prose.base`).** Add `note.summary` with `displayName: Summary`, placed in
   the view's `order` right after `formula.title`, as in `notebooks.base`.
4. **AGENTS.md.** Extend line 15 to say prose notes need a one-line `summary:`, and that
   a section's optional summary is a one-line `> [!summary]` callout under its heading.
5. **Verify.** `bob prose list` (new bob) reports no `summary-missing`, and
   `bob prose format -a -c` still passes.

## Phase memory — Glossary and decision memory

bob-cli `sase/memory/`. Use `/sase_memory_write` and apply only the accepted memory
decisions.

> [!decision] memory_glossary

The Prose Card strand's claim "A missing dek shows nothing." becomes false, so correct
it. The other two strands keep the generated docs glossary describing what ships.

- **Prose Card.** Rewrite the identity bullet: the `summary:` dek is required, and a
  missing one shows a quiet `＋ Add summary` ghost that opens the Property Editor on
  `summary`. In the fold bullet, Outline rows show section summaries.
- **Prose Note.** Add the required one-line `summary:` (at most 140 characters, checked
  by bob findings). Add one sentence on section summaries: a one-line `> [!summary]`
  callout directly under a heading, which extract lifts into frontmatter and inline
  lowers back.
- **Cabinet.** Add to the Prose sentence: rows show each child's summary, and a missing
  one gets a ＋ Add summary ghost plus a header chip.

> [!decision] memory_decision_record

Add a decision record "Prose Summaries Live In Frontmatter And Section Callouts". It
cites this plan and the phase commits, and follows the descriptor's record shape.

- **Claim.** It is the shared contract's note rule and section rule.
- **Rejected alternatives:**
  - Dataview `summary::` inline fields. They become page-level fields that collide with
    frontmatter `summary`.
  - HTML comments. They are invisible in reading.
  - An italic first line. It is ambiguous with authored prose.
  - A custom callout type. It renders as a generic note without plugins.
  - Summaries carried in stub bullets. They duplicate the text and drift.
- **Cost.** One-line callouts anywhere render as deks.
- **Reopens when.** Sections need multi-line summaries, or summaries move out of the
  Markdown.

Then run `sase memory init` and, in bob-cli, `just docs-gen` (which regenerates
`docs/reference/glossary.md`) and `just docs-check`.
