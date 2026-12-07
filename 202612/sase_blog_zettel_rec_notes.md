---
tier: tale
size: medium
title: Agent recommendation notes on every SASE blog zettel
goal:
  "Every sase_blog_zettel record carries one dated, #hide-tagged agent recommendation
  note Bryan can triage from."
decisions:
  advisory_only:
    ask:
      Should the pass write advisory notes only and leave every record's status,
      section, and claim untouched?
    choices:
      advisory:
        Notes only, worded as dispositions; Bryan sets status and section in his sweeps
      apply:
        Also set status and section in the same call, so each note justifies a status
        already set
    default: advisory
    why: Bryan asked to make the status calls himself; anchor-or-fold is his judgment
    answer: advisory
  hide_tag:
    ask:
      "Should each note's first-level line end with a trailing #hide tag at write time?"
    choices:
      tag: Tag now; inert and check-clean today, and no retagging pass is needed later
      no_tag:
        No tag; hiding later needs hand edits, since no bob writer edits existing
        bullets
    default: tag
    why: Notes are append-only, so the tag is only cheap to add at write time
    answer: tag
  future_work:
    ask:
      Should all ten Future Work records get a Fold recommendation, per Bryan's
      ^mark-future-records task?
    choices:
      fold_all:
        All ten Fold to the report's hosts; the contested five add an Alt line naming
        the conflict
      triage_baseline:
        Keep cld's Cut or Later on the contested five, offering Fold in an Alt line
    default: fold_all
    why:
      Bryan's decision is newer than the triage; the Alt line keeps the dispute visible
    answer: fold_all
  writer:
    ask: Should the notes be written with one bob records update -n call per record?
    choices:
      records_update:
        73 marker-guarded calls; the only writer that handles nested children and the
        hide tag
      capture_batch:
        One atomic bob capture batch; nested children but no hide tag, which capture
        refuses
    default: records_update
    why: The hide tag needs this writer, and a marker-guarded loop reruns safely
    answer: records_update
  auto_directive:
    ask:
      Should the_auto_directive be recommended as Fold into plan_mode_is_a_gate (moving
      macros to gate)?
    choices:
      fold_gate:
        Fold after the part on who answers a checkpoint; Alt Later; labeled agent call
      later: Later, with Fold into plan_mode_is_a_gate as the Alt line
    default: fold_gate
    why:
      Two of five researchers chose the gate story, and it had the best verified
      grounding
    answer: fold_gate
proposed_by: bbugyi200.apollo.research.8f.plan
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-07 12:47:16
status: wip
---

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                                                                | Why                                                                                                                 |
| ------------ | --------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| derives-from | research:202612/sase_blog_zettel_rec_note_pass/sase_blog_zettel_rec_note_pass__final.md | Consolidated research verdict, note contract, per-record deltas, and execution runbook this content pass implements |

<!-- sase:links:end -->

# Agent recommendation notes on every SASE blog zettel

## Goal

Add one short, dated, marked recommendation bullet to the `## Notes` section of every
`sase_blog_zettel` record (73 today). Each bullet gives the recommended disposition, the
reason, an evidence link, and where the record fits in the blog post. Bryan can then
decide each record from the record itself instead of switching between an 18-page PDF
and 73 notes.

This plan implements the consolidated research report
`research:202612/sase_blog_zettel_rec_note_pass/sase_blog_zettel_rec_note_pass__final.md`.
The report's verdict is to build this as **one bounded content pass, run by one agent,
with no bob-cli code changes**. Everything below is its recommended solution plus its
explicitly called-out requirement changes; they are the baseline and are not reopened
here.

This is vault content work. The bob-cli checkout stays unchanged: keep scratch files
(manifest, apply script, dry-run output) in a `mktemp -d` directory outside the repo.

## Requirement adjustments (from the report, adopted)

1. **One agent, one run.** No research swarm. This changes the wording of Bryan's vault
   task `sase_blog#^agent-zettel-notes` ("Have Research Swarm…"). Do not edit or close
   that task. Bryan owns it.
2. **Recommend a disposition, never an instruction.** Write "📎 Fold → [[host]] —
   why/where", never "change status to fold". An accepted fold note then serves as the
   album's required host note and stays true after Bryan acts. "Agent call" and
   conditional recommendations are allowed.
3. **Bryan's newer annotations beat the Dec 6 verdict sheet.** If an override conflicts
   with a verified fact, the note shows both sides in one `Alt:` line.
4. **Every fold names its final host as a wikilink that resolves**, flattening chains
   (`evals` → `agent_control_flow`; `beads_and_birds` → `plan_mode_is_a_gate`). Add a
   **Move** section X → Y wherever the host's live `section:` differs from the record's.
   Compute these from live frontmatter; the research counted 18–22. Never link a record
   that does not exist.
5. **Add a `Fix:` line** where the triage's verified claim-rewrite list applies (~15
   records). Flag the fix but do not make it. Never write article prose beyond
   mechanical swaps such as `accept` → `approve`.
6. **Length limits:** one dated first-level bullet, at most 4 children, about 90 words
   at most for Anchor or Fold and about 40 for Later or Cut. Never invent an evidence
   link for a purely editorial cut.
7. **Write `#hide` at write time**, trailing on the first-level line (see decision
   `hide_tag`).
8. **Rerun safety and a manifest.** Skip any record that already carries the `🤖 **Rec:`
   marker. Save the generation manifest as a SASE artifact.
9. **Create no new records.** This includes the `how_i_use_sase` worked example from
   `^tracks-subtracks`; mention it in plain text only.
10. **No schema, CLI, envelope, or UI changes.** No `host` or `recommended_status`
    field, no `note.append` envelope op, no `#hide` implementation.

## Settled defaults

The plan format allows at most five reviewer decisions. The report's other open
questions are settled at the report's own defaults:

- **Note shape (Q4):** one dated first-level bullet plus at most 4 unstamped children
  (Why, Where, Fix, Alt, Evidence). Gem's one-line shape is only a fallback.
- **Host field (Q5):** no schema field (rejected 4-1). Instead, Bryan hides a fold's
  note only after the record is `placed`, so the host stays visible on the tracks he
  dictates from.
- **Provenance token (Q8):** the header carries the compact vote split and a triage page
  link, e.g. `· 5F · [[…pdf#page=11|triage p.11]]`. Full provenance lives in the
  manifest.
- **Worked-example record (Q9):** not created in this pass.
- **Who and when (Q10):** one agent, one run, with no review round. A live record
  missing from the manifest gets an agent-call note grounded only in its claim and the
  triage's section rules, the same treatment as `the_auto_directive`. It is never
  skipped silently.

## Verified against the repo and vault (planning time, 2026-12-07)

- `~/bob/sase_blog_zettel/` holds 73 records, all `status: seed`, with no `🤖` marker
  anywhere. `bob records check sase_blog_zettel` reports
  `✓ 73 zettels — 0 errors, 0 warnings`.
- **The writer behaves as the report says.** Ran
  `bob records update sase_blog_zettel finalizers -n $'🤖 **Rec: … #hide\n  - **Why:** …\n  - **Where:** …' -d -f json`
  as a dry run with bob 0.7.0. Result: one stamped first-level bullet, unstamped
  two-space-indented children, a trailing `#hide` kept verbatim, `warnings: []`,
  `changed: []`, `walk_files: []`. This is pass-through behavior, not a documented
  contract, so step 3 dry-runs every row.
- `bob albums sync -d -f json` already reports **4 unrelated `info` findings**
  (`album_child_reparent` on `drink.md`, `groceries.md`, `lit/podcasts.md`,
  `podcast_ref.md`) and 0 track changes. Leave them alone and do not fix them in this
  pass.
- **The triage PDF and ref note changed after the research ran.**
  `lib/chat/sase_blog_zettel_anchor_fold_triage.pdf` and
  `ref/chat/sase_blog_zettel_anchor_fold_triage.md` were last synced Dec 7 13:57, after
  the ref was reparented to `sase_blog`. Re-check every `#page=N` against the current
  PDF, and re-read annotations live. Do not trust page numbers or annotation lists
  copied from the research.
- `img/20261206_095016.png` exists. The other three triage screenshots
  (`20260616_115015`, `20260619_214831`, `20260624_074728`) are not in `img/`: name them
  in backticks, never as links.
- **The research sidecar is not cloned in every workspace.** In this workspace,
  `research:` labels resolve as `missing`. Open the sidecar with `/sase_repo`
  (`sase repo open research`) before reading. If a label still does not resolve, the
  final report's snapshot is `file:explicit:fd99d03173b85dd4591a6eba`.
- The report cites `decisions:agents-sync-publish-only` as evidence for the
  `agent_archive` and `the_fork_macro` conflicts. That record is not in bob-cli's
  decisions roster. Do not cite it in notes; `decisions:` refs are dead text in Obsidian
  anyway.

## Governing decisions

- `decisions:album-tracks-are-stored-projections`: `bob albums sync` is the only writer
  of track pages. Never edit `sase_blog_zettel/tracks/**`; refresh tracks with one sync
  at the end.
- `decisions:album-fields-carry-descriptions`: this pass adds no `host` field (see
  Settled defaults). Any field added later would need a description.
- `decisions:album-subtracks-nest-by-choice-parent`: the section outline drives track,
  record, and PDF order. **Move** lines must name live `section:` choice keys from the
  album schema, nested `what/*` sections included.

## Note contract

```markdown
- _YYYY-MM-DD HH:MM_ — 🤖 **Rec: <⚓ Anchor|📎 Fold →
  [[sase_blog_zettel/<host>|Host Title]]|⏭️ Later|✂️ Cut>** · <votes or "agent call"> ·
  [[lib/chat/sase_blog_zettel_anchor_fold_triage.pdf#page=N|triage p.N]] #hide
  - **Why:** <the verdict's reason, ≤25 words>
  - **Where:** <anchors: the beat's job and position, plus the folds it carries; folds:
    what its 1–3 sentences do in the host, plus any **Move** section X → Y>
  - **Fix:** <what is factually wrong in the claim, and the correct fact> (only where
    the punch list applies)
  - **Alt:** <the other defensible status, when torn, conditional, or in conflict with
    Bryan's annotations> (optional)
  - **Evidence:** <one primary source stronger than the triage page: highlight block ID,
    vault episode, commit, doc line, or dated census figure> (optional)
```

- `bob records update` writes the date stamp (`dated_notes: true`); never type it
  yourself. Pass the `-n` text **without** the stamp. Children are unstamped and
  indented two spaces.
- `🤖 **Rec:` is the rerun marker and the grep handle.
- **Every link must resolve in the vault.** Allowed: `[[lib/chat/….pdf#page=N|…]]`;
  `[[ref/chat/…#^h-…]]` highlight block IDs (cld's Appendix B maps about 20 of them to
  records); `[[img/20261206_095016.png]]`; host records. Not allowed: `research:` refs,
  heading links into `ref/chat/*` stubs, and `![[…]]` embeds (they would put images on
  every track).
- Keep primary evidence (in the `Evidence:` child) separate from where the
  recommendation came from (the page link in the header). Label any unverified count
  "verify before publishing". Never start new research to fill a bullet.
- Model the notes on cld's worked examples, following gem's link rules.
- If a dry run renders the nested children wrongly, fall back to gem's one-line
  ≤280-character shape, keeping the marker, the disposition, and `#hide`. Report that
  you fell back.

## Per-record defaults

Baseline: **cld's Appendix A**, the complete 73-row table with votes, PDF pages, hosts,
moves, and fixes, in
`research:202612/sase_blog_zettel_rec_note_pass/sase_blog_zettel_rec_note_pass__cld.md`.
Apply these deltas from the final report, and record each one as a `deviation` in the
manifest:

- **`agent_control_flow` → ⚓ Anchor.** The triage calls it a Fold but also makes it the
  macros host for four folds. This gives 15 anchors.
- **Future Work (decision `future_work`).** With `fold_all`, all ten are 📎 Fold:
  `agent_archive` and `agents_launch_agents` → `agents_are_single_turn`;
  `bob_task_events` and `goals` → `research_swarms`; `delete_stuff` →
  `sase_is_too_complex`; `evals` → `agent_control_flow`; `files_not_tracked_by_a_vcs` →
  `host_owned_completion`; `interfaces` → `sase_is_a_meta_harness`;
  `memory_and_docs_are_the_same` → `glossary_and_decisions_memory_webs`;
  `remote_machines` → `the_machine_is_the_bottleneck`. On the contested five
  (`agents_launch_agents`, `agent_archive`, `goals`, `files_not_tracked_by_a_vcs`,
  `bob_task_events`), add an `Alt:` line stating the conflict (e.g. "Alt: ✂️ Cut —
  'should one day' contradicts the published July post"). Each Future fold contributes
  one explicit sentence in its host's passage, not a roadmap paragraph. With
  `triage_baseline`, keep cld's verdicts on those five and put Fold in the `Alt:` line
  instead.
- **`the_auto_directive` (decision `auto_directive`).** Default: 📎 Fold →
  `plan_mode_is_a_gate`, placed after the part on who answers a checkpoint; Move
  `macros` → `gate`; `Alt:` ⏭️ Later; header token "agent call (record postdates the
  triage)". Grounding: `%auto` sets who answers gates; questions still wait; the shell
  is never restricted; human use of `%auto` fell from 76% to 0–4%. Label that figure
  "verify before publishing" unless you confirm it. With `later`: ⏭️ Later, with `Alt:`
  📎 Fold → `plan_mode_is_a_gate` (Move `macros` → `gate`), keeping the same grounding
  and agent-call token.
- **The intro folds** (`inspired_by_the_sase_paper`, `swes_build_the_software_factory`):
  the destination is "the intro frame of `[[sase_blog_contents]]`" in plain words; do
  not invent an `intro` anchor. `Alt:` host them in `sase_is_a_meta_harness`'s opening
  bridge. Confirm `[[sase_blog_contents]]` resolves before linking it.
- **`host_owned_completion`:** ⚓ Anchor, conditional on rewriting the claim from "hack"
  to "asset", with the condition stated in the note. Its dependent folds (`finalizers`,
  `commit_tags`) carry the same condition, with `agents_are_single_turn` as the fallback
  host.
- **Expected tally:** 15 ⚓ / 47 📎 / 5 ⏭️ / 6 ✂️ with `fold_all`, or 15 / 42 / 10 / 6
  with `triage_baseline`. The manifest is the authority. Membership is read live at
  execution time.

## Implementation steps

1. **Preflight (read-only).**
   - `bob vault-sync`, then confirm `bob vault-sync status --json` is clean.
   - `bob records check sase_blog_zettel` must report 0 errors and 0 warnings.
   - List live stems from `~/bob/sase_blog_zettel/*.md` (not `tracks/`). Assert every
     record is `status: seed` and none contains `🤖 **Rec:`.
   - Snapshot each record's `## Notes` text and its `section:`, `status:`, and `claim:`.
   - Record the baseline `bob albums sync -d -f json` findings (expect the 4 above).
   - Any record that is no longer `seed` gets a note matching its current state, or is
     reported, not overwritten.
2. **Read sources** with `sase artifact read` (open the research sidecar first with
   `/sase_repo`):
   - the final report (label above, or `file:explicit:fd99d03173b85dd4591a6eba`);
   - cld's report (Appendix A baseline, Appendix B highlight IDs, worked examples);
   - the triage report
     `research:202612/sase_blog_zettel_anchor_fold_triage/sase_blog_zettel_anchor_fold_triage.md`
     (verdict sheet, punch list, evidence shelf);
   - Bryan's live annotations:
     `bob ref show ref/chat/sase_blog_zettel_anchor_fold_triage -c`;
   - the `sase_blog.md` tasks `^mark-future-records`, `^tracks-subtracks`,
     `^add-support-new`.

   Turn these into notes; do not re-research them. Read gem's or cdx's reports only to
   look up a fact the final report credits to them.

3. **Build the manifest**: one JSON row per live stem, with stem, rec, host, move,
   votes, page, fix, alt, evidence, deviation, and the exact `note_text` passed to `-n`.
   Diff the stem set against Appendix A; extra stems get agent-call notes (see Settled
   defaults). **Check every row** with a small script and fix failures before any write:
   - word limits;
   - every `[[…]]` target exists in the vault, and every `#page=N` is no greater than
     the PDF's page count (`pdfinfo` or `python -I` with pypdf);
   - every fold's host is an Anchor in the manifest, or the named intro frame;
   - every **Move** source matches the record's live `section:` and every target matches
     the host's live `section:`;
   - conditional hosts pass their condition on to dependent folds;
   - no imperative "change status" wording and no draft article prose;
   - exactly one `🤖 **Rec:` marker per note, and `#hide` per decision `hide_tag`.
4. **Dry-run all rows** with
   `bob records update sase_blog_zettel <stem> -n "<note_text>" -d -f json` (the note as
   one argv element with embedded newlines, e.g. via Python `subprocess` with a list
   argv). Every row must return `warnings: []`, `changed: []`, and `walk_files: []`, and
   the planned body must contain the note verbatim below any existing notes. Read four
   results closely: one anchor, one cross-section fold, one Later, and
   `research_swarms`, which has existing human notes.
5. **Apply** with the same command without `-d`, sequentially. Before each write,
   re-read the record:
   - marker already present with the same text: skip;
   - marker present with different text, or `## Notes` changed since the snapshot: stop
     and report;
   - otherwise write.

   Stop on the first non-zero exit or non-empty `warnings`. Never append a second
   version and never touch a human bullet or any field. Record applied, skipped, and
   conflict counts.

6. **Verify and sync.**
   - `grep -l '🤖 \*\*Rec:'` over the record files must match exactly the manifest's
     applied set (73 if all applied).
   - `bob records check sase_blog_zettel` must report 0/0.
   - Every record's `status`, `section`, and `claim` must equal the snapshot.
   - Run `bob albums sync -d -f json`: findings must equal the preflight baseline, and
     only `sase_blog_zettel` tracks may change. Then run one real `bob albums sync`.
   - Read `sase_blog_zettel/tracks/section/what/` (the macros subtrack) and
     `tracks/status/seed.md` to confirm the notes appear inline.
   - Finish with `bob vault-sync`.
7. **Save the manifest** (with final applied/skipped state per row) as a SASE artifact
   via `/sase_artifact` (`sase artifact create`). It is the audit and recovery record,
   and the input to a possible later "apply the rest as recommended" pass. Write nothing
   into the research sidecar.

> [!decision] advisory_only = apply Each `bob records update` call also passes
> `-s status=<anchor|fold|later|cut>` and, where a Move applies, `-s section=<target>`.
> Check those choice keys against the album schema in step 3. Notes keep the same
> disposition wording, and the dry run must show the expected `changed` fields. The
> step-6 check becomes "status and section match the manifest; claim unchanged".
> Conditional recommendations (`host_owned_completion` and its folds) and
> `Alt:`-contested rows keep `seed` and get an advisory note only.

> [!decision] writer = capture_batch Build one `bob capture` draft that updates all
> records, each with its nested note children, and no `#hide` anywhere (capture rejects
> it on note bullets). Dry-run the whole draft, then apply it once. In the final report,
> flag that hiding the notes later has no sanctioned writer. Rerun safety still comes
> from the marker; any rerun must drop stems that already have it.

## Out of scope

- Implementing `#hide` filtering (`sase_blog#^add-support-new`). For whoever builds it:
  ship it **after** the sweeps, or the notes disappear from the tracks the sweeps read.
  Also strip empty `## Notes` headings _after_ hide filtering, or about 45 records will
  show an empty heading.
- Any bob-cli, bob-plugins, album-schema, or memory change. The report proposes no
  memory changes, so this plan has no memory decision.
- Changing any record's status, section, or claim (unless `advisory_only = apply`),
  creating records, and editing or closing vault tasks.

## Done when

- Every live `sase_blog_zettel` record has exactly one `🤖 **Rec:` note that follows the
  contract, or the manifest names it as skipped or in conflict, with a reason.
- `bob records check` reports 0/0, tracks are re-synced by `bob albums sync`, the vault
  is pushed, and no field or human bullet changed.
- The manifest artifact is saved, and the final response gives the tally (⚓/📎/⏭️/✂️),
  the deviations from Appendix A, the list of rows with `Alt:` lines, and the `Fix:`
  rows Bryan should handle when he sets each status.

## Cost

- Until `#hide` ships, the notes add about 3–5k words to `tracks/status/seed.md` (and
  later to `anchor.md` and reading editions). This is deliberate: the sweeps read those
  pages.
- About 70% of `## Notes` bullets become machine-written. The `🤖` marker, the
  no-article-prose rule, and `#hide` keep them clearly separate and easy to remove.
- This is a fifth planning loop around the blog. Keep the pass short: no new research,
  no review round, then start the sweeps.
