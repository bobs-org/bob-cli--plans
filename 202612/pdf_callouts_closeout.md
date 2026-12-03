---
tier: tale
title: Finish callout semantics and land bob-cli-tt
goal:
  Callouts preserve quote semantics and document structure, render and attachment
  catalogs agree, and bob-cli-tt is verified and closed.
size: medium
proposed_by: bbugyi200.athena.bob-cli-tt.land
proposed_with: codex/gpt-6-astra
bead: bob-cli-tt
status: done
---

- **PARENT:**
  [202612/pdf_callouts.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/pdf_callouts.md)
- **BEAD:**
  [bob-cli-tt](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-tt/README.md)
- **AGENTS:**
  - [bbugyi200.athena.bob-cli-tt.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-tt.land.md)
- **COMMITS:**
  - [768d741](https://github.com/bobs-org/bob-cli/commit/768d7412962c2e29a2cdf04c804d5d480a79a357)
    — feat(ref): normalize callout headings, separate plain quotes, align catalogs

# Finish callout semantics and land bob-cli-tt

Fix the three bounded gaps found while landing the callout epic, verify its integration
with current snapshot rendering, and finish the epic's closeout yourself. This is one
coding agent's work; there is no later land agent for this tale.

## Authority and completed audit

Read `bob-cli-tt` and its notes and `plan:202612/pdf_callouts.md` through the audited
SASE commands. The epic's final decisions remain `alert_semantics = github` (`important`
Purple, `caution` Red) and `decision_record = no`. No memory edits are authorized.
Governing decisions are `decisions:reference-sources-are-preserved-write-once`,
`decisions:code-copy-reads-render-time-catalog`, and
`decisions:bob-cli-releases-ride-a-daily-train`.

The lander audited master `617149f8`, all notes on `bob-cli-tt`, both closed children
`bob-cli-tt.1` and `bob-cli-tt.2`, and their commits `4f48b769` and `617149f8`. The
palette, formatted titles, fold handling, source preservation, catalog header
projection, TeX package declarations, and shared snapshot renderer are implemented. The
phases report real PDF gallery and Mac checks; the lander independently read the source
and reproduced the gaps below with local Pandoc. Do not redo the whole epic.

Integration history reviewed: since the first epic commit, `8ac1c663` adds album
typography to the same snapshot Lua/TeX/profile files, and `9cf8851d` changes unrelated
capture documentation. Since epic creation, `f8f88e6e` hardened snapshot frames,
escaping, and clipping detection; `d467a4c4` added the album model. Preserve the album
handlers, breakable embeds, and clipping tripwire. Master and origin/master matched at
the audit. Recheck subsequent drift before final verification.

Follow-up triage is already complete and recorded on `bob-cli-tt`:

- `bob-cli-tt.1` note 1 and `bob-cli-tt.2` note 2 describe the same pre-existing three
  Clippy `collapsible_if` errors in `capture/pomodoro_close.rs` and
  `capture_language/clip_placement.rs`. The lander added one corroboration to
  `bob-cli-tf`, identifying both proposing beads and the unchanged originating commit
  `07aef50cf`. Do not file a duplicate.
- `bob-cli-tt.2` note 1's stale `contract.projected.md` display-title/footer golden is
  caused by active album epic `bob-cli-ts.1` commit `f8f88e6e`, which introduced
  unescaped punctuation in two metadata expectations while `escape_text` escapes all
  ASCII punctuation. A `DISCOVERED ISSUE` is on `bob-cli-ts`; no separate task is
  warranted. Preserve this tale's callout fixture changes when reconciling its repair.
- No other proposed follow-ups exist. Do not wait for these unrelated issues to be fixed
  to complete callout work; distinguish them honestly from newly caused failures.

## 1. Normalize headings throughout callout bodies

`callouts.lua::render_callout` replaces only immediate child `Header` blocks. A header
nested inside an ordinary quote, list, or Div remains a real section, violating the
approved rule that headings inside callouts are unnumbered subheads outside the
Contents/bookmarks and must not perturb the document's numbering.

Reproduction on `617149f8`, using the production generic reader and callout filter:

```markdown
> [!note] Title
>
> > # Inner heading
```

`pandoc -f markdown+autolink_bare_uris -t latex --lua-filter src/native/highlights_ref/callouts.lua`
currently emits `\section{Inner heading}` inside `BobCallout`. Normalize headers
recursively inside each callout, preserve their identifiers and inline formatting, and
leave headings outside callouts alone. Avoid double-wrapping already-rendered nested
callouts. Exercise nested quotes, lists, Divs, nested callouts, and a link to a
normalized subhead. Verify the real numbering/return-link chain, not just the isolated
callout filter.

## 2. Keep ordinary snapshot quotes distinct from typed callouts

`note_snapshot/obsidian.rs::parse_callout` initializes every quoted block to kind
`note`, even when `parse_callout_header` rejects its first line. After this epic, the
shared renderer therefore adds the default title `Note` to plain quoted prose. Also,
`parse_callout_header` accepts `[!note](https://example.test)` as kind `note` with the
URL syntax as its title. The approved definition explicitly excludes linked,
inline-code, and emphasized markers and says plain quotes are unchanged.

Introduce the smallest explicit representation needed to distinguish untyped quoted
content from real typed callouts through parsing, Bob/transclusion traversal,
serialization, and rendering. Preserve the previous snapshot treatment of untyped quotes
(its untitled rule/container, without a synthesized title or icon); keep the generic
route's ordinary `quote` behavior unchanged. Do not solve this by hiding default titles
for genuine `[!note]` callouts. Retain every quoted word and link and support a true
callout nested in an ordinary quote.

Reject linked markers before interpreting the callout header. Add parser-to-render
coverage for ordinary prose quotes, `[!note](https://example.test)`, markers inside
inline code or emphasis, and genuine title-less `[!note]`, alongside the existing
formatted/folded/metadata/custom-kind cases. Keep the documented escaped-marker
limitation; do not expand scope into a general Markdown parser rewrite.

## 3. Give all catalog passes the same callout structure

The generic PDF pipeline in `create.rs` applies `callouts.lua` before
`code_catalog.lua`. `ref_library/attach.rs::record_source_catalog` applies the
header-line projection but runs the catalog and section filter without equivalent
callout normalization, using `-t native`. Simply adding the current filter cannot work
because it returns early for non-LaTeX output. The snapshot profile also runs its
catalog before the callout filter; audit and align that path's semantics.

The lander compared actual Pandoc catalog JSON for these production filter orders:

````markdown
# Document

## Outside

> [!note] Title
>
> ### Inside
>
> ```rust
> fn f() {}
> ```
````

Rendering reports the code under section `1 Outside`; attachment reports section
`1.1 Inside`. The code bytes are identical. Make callout structural normalization
consistent before cataloging in render and attachment paths, including the native
writer, while keeping output-specific TeX emission separate as needed. The catalog must
describe the structure that actually rendered. Preserve code bytes, block ordering,
anchors, page resolution, and original `source.md` bytes.

Add an integration regression comparing render-time and attachment catalog block records
for this fixture and a nested case, plus snapshot coverage. Ensure callout headings
cannot renumber subsequent document headings or produce inconsistent section metadata.
Preserve snapshot chips, task rows, and album record typography. Update the stale
comments in `callouts.tex`/`callouts.rs` that still describe the renderer as
generic-only, and `note.tex`'s claim that embeds and callouts share its old ruled frame.
Read the docs memory before any documentation/help edits.

## 4. Verify the bounded changes and current integration

Run the affected parser, serializer, callout filter, catalog/attach, and snapshot
profile tests. Run the existing production generic gallery and tall snapshot render with
Pandoc/XeLaTeX, augmenting fixtures as needed to cover these gaps. Confirm clean text
extraction, complete multi-page content, footnotes, catalog code bytes/page anchors,
links to subheads, and no unintended Contents/bookmarks. Inspect representative PDF
pages for quote treatment and nested subheads. Exercise the album contract/profile tests
because the concurrent album work owns the same Lua/TeX integration points.

Run `just check` for file-change verification. Do not run `just check-full`. Record each
result accurately: known unrelated Clippy errors may prevent the gate from reaching
tests, so execute the relevant tests separately. Do not claim a full pass when blocked
by `bob-cli-tf` or the golden defect owned by `bob-cli-ts`. New failures caused by these
changes must be fixed before closing. If a long command needs a continuation, use
`/sase_monitor`. No version, changelog, release, or memory changes.

Review commits since `617149f8` and any base-branch drift, integrating anything that now
needs the callout representation or filter changes. Check all descendant statuses and
linked-plan readiness before closeout. Record verification and drift findings on
`bob-cli-tt`. No step depends on this work's own commit SHA, push, or CI run.

## 5. Finish the epic's closeout in this coding turn

This final step is mandatory; there is no waiting land agent to resume this tale. Close
the epic in the same turn as the final code, before host finalization commits it.

1. Run `sase bead epic-symbols bob-cli-tt`. Resolve every listed exemption according to
   the Symvision policy, or re-key its Justfile line only to a still-open later bead
   that still needs it. The audit found no entries, but recheck now.
2. Re-read `bob-cli-tt`, its children and new notes. Ensure all callout work above is
   complete and descendants are ready for normal closure. If this tale is represented by
   an open child bead, close that completed child normally first, without forcing
   descendants or waiting for its commit. Preserve the prior follow-up triage.
3. Run
   `sase bead close bob-cli-tt --note "<specific source/commit review, all three remaining fixes, drift integration, tests and render verification, and any known unrelated gate failures>"`.
   Use a concrete verification note, not this placeholder. Never use `--force`.
4. Run `just symvision` if available; the audited justfile had no such recipe, so
   explicitly record its absence if still unavailable. Otherwise require a clean run.
5. Use `/sase_repo` to open the plans repository and audited artifact access for
   `plan:202612/pdf_callouts.md`; set its frontmatter `status: done` at the path printed
   by the repository tool. Do not mark it done before successful closure.
6. Read `sase bead read bob-cli-tt -r "Need the parent link"`. At audit it had no
   parent. If still none, finish normally. If there is now a parent phase, verify and
   close only that phase normally. For a parent plan, recheck its prior landing note,
   all descendants/notes, linked plan, and post-child drift; retire its epic symbols,
   close normally, run Symvision if available, and mark its plan done only if fully
   complete. Repeat through directly parented complete plans. Stop at the first
   incomplete or ambiguous ancestor and record/report the blocker.
7. Finish through `/sase_final`, declaring all changed repositories for commit and
   choosing bead closure from completed scope, not from visibility of the host commit.
