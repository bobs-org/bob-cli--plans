---
tier: tale
title: Add the missing carry links to sase_blog_zettel anchors
goal:
  Every sase_blog_zettel anchor links each fold it carries, and every fold links the
  record that carries it.
size: small
decisions:
  intro_folds:
    ask:
      Should the two intro-frame folds be re-hosted onto a record so that some anchor
      carries them?
    choices:
      keep:
        Leave both on the intro frame of sase_blog_contents as the recorded exception,
        with no record edits
      rehost:
        Re-host both onto SASE Is a Meta-Harness (their Alt); Intro is left with no
        records
    default: keep
    why: Both verdicts keep intro on purpose; rehosting changes triage, not just links.
    answer: keep
  empty_anchors:
    ask:
      'Should the three anchors that carry no folds also get an explicit "Carries:
      none." note, like Out of Tokens?'
    choices:
      skip:
        Leave them unchanged; the carry rule is already met because they carry nothing
      add:
        'Append a "Carries: none." note to each so every anchor states its carry list'
    default: skip
    why:
      Nothing is missing from them, and each extra visible note shows up in the album's
      tracks.
    answer: add
proposed_by: bbugyi200.athena.1lk
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-09 11:51:00
status: wip
---

# Add the missing carry links to sase_blog_zettel anchors

## Goal

In the `sase_blog_zettel` album of the Bob vault (`~/bob/sase_blog_zettel/`), every ⚓
Anchor record note needs a visible note bullet that links to every 📎 Fold record it
carries. Every 📎 Fold record note needs a visible note bullet that links to the record
note that carries it.

## Audit findings (2026-12-09)

The album has 74 records: 20 anchors, 51 folds, and 3 cuts. A fold's host comes from its
single visible `📎 Fold → …` verdict bullet. An anchor's carry list comes from its
visible `— Carries: …` bullet. "Visible" means the bullet's first line does not carry
`#hide`. The 🤖 Rec bullets are `#hide` and name carries only as plain slugs, so they do
not count.

- **Folds → anchor: OK.** All 49 folds hosted by a record link to that host in their
  visible verdict bullet. No anchor claims a fold that names a different host.
- **Anchors → folds: OK for 12 anchors.** Their carry lists already match the folds'
  hosts exactly: ai_slop, artifact_links, bob_task_events, everything_is_a_plugin,
  host_owned_completion, mayor_vs_cockpit, out_of_tokens (`Carries: none.`),
  research_swarms, sase_is_a_meta_harness, swes_only_build_factories_now,
  the_machine_is_the_bottleneck, and why_a_tui.
- **Anchors → folds: MISSING for 5 anchors, 23 links in total.** The 2026-12-08 20:22
  reconciliation pass (vault commit `b4f4b7a0d`) wrote a `Carries:` note only on anchors
  whose carry list _differed_ from the 2026-12-07 Rec. These five matched their Rec, so
  their carry list exists only as plain slugs in the hidden Rec bullet:
  - `agent_control_flow`: alternations, the_wait_directive, layers_of_prompt_management,
    evals
  - `agents_are_single_turn`: turn_session_clan_tribe, the_fork_macro,
    subagents_are_not_enough, agent_hijack, agent_archive, agents_launch_agents
  - `glossary_and_decisions_memory_webs`: memory, skills_should_be_procedural_memories,
    audited_artifact_reads, memory_and_docs_are_the_same
  - `plan_mode_is_a_gate`: a_gate_is_an_or_of_ands, a_gate_never_blocks_an_agent,
    gate_answers_carry_inputs, plan_gates_have_five_outcomes, plans_that_scale,
    beads_and_birds, the_auto_directive
  - `sase_is_too_complex`: breadth_and_depth, delete_stuff
- **Exception: 2 folds that no record carries.** `inspired_by_the_sase_paper` and
  `swes_build_the_software_factory` fold into "intro frame of [[sase_blog_contents]]".
  That is the article, not a record, so no anchor can link to them. Both verdicts keep
  their Alt: the opening bridge of [[sase_blog_zettel/sase_is_a_meta_harness]]. See
  decision `intro_folds`.
- **Anchors with no folds:** example_bob_project_cancellation_fix, the_prompt_composer,
  and tree_shaker_not_a_jelly_maker. No fold names them as host, so the rule is already
  met. See decision `empty_anchors`.

## Governing decisions

- `decisions:album-tracks-are-stored-projections`: tracks under
  `sase_blog_zettel/tracks/` are stored projections, and `bob albums sync` is their only
  writer. Never hand-edit a track. Edit the source records, then run `bob albums sync`.

## Changes

### 1. Append a visible Carries note to each of the five anchors

Use `bob records update zettel <stem> -n '<text>'`. It appends one dated note bullet
(`- *YYYY-MM-DD HH:MM* — <text>`) at the end of `## Notes`. Do not hand-edit the files.
Do not add `#hide`: the existing Carries notes are visible, and these must match them.
Do not change any field or any other bullet. Use the link aliases exactly as written
below; they are the folds' `title:` values. Run each command with `-d` first and check
that the diff adds only the new bullet.

The texts below follow the house style of the 2026-12-08 20:22 Carries notes:

```text
agent_control_flow:
Carries: [[sase_blog_zettel/alternations|Alternations]], [[sase_blog_zettel/the_wait_directive|The Wait Directive]], [[sase_blog_zettel/layers_of_prompt_management|Layers of Prompt Management]], [[sase_blog_zettel/evals|Evals]]. Reconciled 2026-12-09 from the folds' own 📎 Fold verdict notes. Matches the 2026-12-07 Rec, so the 2026-12-08 integration pass left this anchor without a linked carry list.

agents_are_single_turn:
Carries: [[sase_blog_zettel/turn_session_clan_tribe|Turn, Session, Clan, Tribe]], [[sase_blog_zettel/the_fork_macro|The Fork Macro]], [[sase_blog_zettel/subagents_are_not_enough|Subagents Are Not Enough]], [[sase_blog_zettel/agent_hijack|Agent Hijack]], [[sase_blog_zettel/agent_archive|Agent Archive]], [[sase_blog_zettel/agents_launch_agents|Agents Launch Agents]]. Reconciled 2026-12-09 from the folds' own 📎 Fold verdict notes. Matches the 2026-12-07 Rec, so the 2026-12-08 integration pass left this anchor without a linked carry list.

glossary_and_decisions_memory_webs:
Carries: [[sase_blog_zettel/memory|AGENTS.md Files are Not Enough]], [[sase_blog_zettel/skills_should_be_procedural_memories|Skills should be Procedural Memories]], [[sase_blog_zettel/audited_artifact_reads|Audited Artifact Reads]], [[sase_blog_zettel/memory_and_docs_are_the_same|Memory and Docs are the Same]]. Reconciled 2026-12-09 from the folds' own 📎 Fold verdict notes. Matches the 2026-12-07 Rec, so the 2026-12-08 integration pass left this anchor without a linked carry list.

plan_mode_is_a_gate:
Carries: [[sase_blog_zettel/a_gate_is_an_or_of_ands|A Gate Is an OR of ANDs]], [[sase_blog_zettel/a_gate_never_blocks_an_agent|A Gate Never Blocks an Agent]], [[sase_blog_zettel/gate_answers_carry_inputs|Gate Answers Carry Inputs]], [[sase_blog_zettel/plan_gates_have_five_outcomes|Plan Gates Have Five Outcomes]], [[sase_blog_zettel/plans_that_scale|Plans That Scale]], [[sase_blog_zettel/beads_and_birds|Beads and Birds]], [[sase_blog_zettel/the_auto_directive|The `%auto` Directive]]. Reconciled 2026-12-09 from the folds' own 📎 Fold verdict notes. Matches the 2026-12-07 Rec, so the 2026-12-08 integration pass left this anchor without a linked carry list.

sase_is_too_complex:
Carries: [[sase_blog_zettel/breadth_and_depth|Breadth and Depth]], [[sase_blog_zettel/delete_stuff|Delete Stuff]]. Reconciled 2026-12-09 from the folds' own 📎 Fold verdict notes. Matches the 2026-12-07 Rec, so the 2026-12-08 integration pass left this anchor without a linked carry list.
```

Before writing, re-read each listed fold's visible `📎 Fold →` bullet. If a fold no
longer names that anchor, or a new fold names it, rebuild that anchor's list from the
folds' verdict bullets as they are now. Never build it from Rec text. Report any
difference.

> [!decision] intro_folds = rehost Also append a visible dated note to
> `inspired_by_the_sase_paper` and to `swes_build_the_software_factory` (via
> `bob records update zettel <stem> -n …`). Each note reads "Host update: 📎 Fold →
> [[sase_blog_zettel/sase_is_a_meta_harness|SASE Is a Meta-Harness]] — the kept Alt, its
> opening bridge; supersedes the intro-frame host per Bryan's 2026-12-09 plan decision."
> Set `section=what` on both with `-s`, because a fold shares its host's section. Then
> append one more visible note to `sase_is_a_meta_harness`: a Carry update that links
> both folds as its opening bridge. Its five existing carries are unchanged. Report that
> the 🪝 Intro section now holds no records.

With `intro_folds = keep` (the default), make no edits for these two folds. Name them in
the final report as the recorded exception.

> [!decision] empty_anchors = add Append
> `Carries: none. No fold names this anchor as its host (checked 2026-12-09 against every 📎 Fold verdict note).`
> to example_bob_project_cancellation_fix, the_prompt_composer, and
> tree_shaker_not_a_jelly_maker with `bob records update zettel <stem> -n …`.

### 2. Refresh projections

Run `bob albums sync`. It refreshes the stored `sase_blog_zettel/tracks/` pages, the
album index, and the walk lines, and it makes its own scoped vault commit. If it reports
damaged regions or exits 1, report the output; do not hand-edit tracks. Vault git sync
is automatic (`bob vault-sync`). Do not run any other git commit in `~/bob`.

### 3. Verify

Write a small throwaway script outside the vault, for example in `/tmp`. Run it with
`python3 -I`. It must re-check both directions over every `~/bob/sase_blog_zettel/*.md`
record:

- Parse the frontmatter `status`. Collect the top-level `## Notes` bullets with their
  indented subtrees. Drop bullets whose first line contains `#hide`.
- For each `fold`, take the host from the first wikilink after `Fold →` in its visible
  verdict bullet. Bare stems and `sase_blog_zettel/<stem>` both resolve to a record.
- For each record-hosted fold, assert that its host is an `anchor` and that the anchor's
  visible bullets link the fold.
- For each anchor, assert that the folds linked in its latest visible `Carries:` bullet
  are exactly the folds whose host is that anchor. Count only the text before
  "Reconciled", because the provenance sentence may link other records.
- Expect only the intro-frame exception (under `keep`) and no other failures.

Also run `bob records check` and confirm that the album reports no new findings.

## Out of scope

- No rewording of claims, verdicts, sections, or Rec bullets, except the `rehost` branch
  above.
- No changes to bob-cli or bob-plugins code, docs, or SASE memory.
