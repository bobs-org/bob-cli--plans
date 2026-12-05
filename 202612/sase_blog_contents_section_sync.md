---
tier: tale
title: Realign the SASE blog manuscript with the zettel album's section choices
goal:
  Every sase_blog_contents.md heading maps to exactly one sase_blog_zettel section
  choice and links exactly its zettels.
size: small
decisions:
  slop_heading:
    ask:
      How should the manuscript's 3.1 "AI Slop" heading map onto the album's section
      choices?
    choices:
      add_choice:
        Add a 🗑️ slop section choice after not_ready; move ai_slop + fighting_slop into
        it
      fold:
        Delete the 3.1 heading and file its two zettel links under section 3; the album
        is unchanged
      keep:
        Leave 3.1 as a sub-heading that shares the not_ready choice; nothing changes for
        it
    default: add_choice
    why:
      every other contents heading maps to exactly one choice, and this keeps the
      manuscript's heading
    answer: add_choice
proposed_by: bbugyi200.apollo.hn
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-05 06:20:13
status: wip
---

# Realign `sase_blog_contents.md` with the `sase_blog_zettel` section choices

## Problem

`~/bob/sase_blog_contents.md` (the SASE blog manuscript, a prose note) should have one
heading for each `section` choice in the `~/bob/sase_blog_zettel.md` album. The
`→ [[sase_blog_zettel/...]]` links under each heading should list the zettels that carry
that choice. On Dec 4 the manuscript was rewritten to match the album. Later that day,
the album dropped its `plugins` choice and renamed `automation` from `⚙️ Services` to
`⚙️ Config + Services + Plugins`. The manuscript was not updated to match. Current
state:

| Manuscript heading                  | Album choice (key: label)                    | Status                   |
| ----------------------------------- | -------------------------------------------- | ------------------------ |
| (lede before `## 1.`)               | `intro: 🪝 Intro`                            | match                    |
| `1. What is SASE?`                  | `what: 🧱 What is SASE?`                     | match                    |
| `1.1 Prompt language (macros)`      | `macros: 📜 Prompt language (macros)`        | match, 2 links missing   |
| `1.2 Agent CLIs`                    | `the_agent_cli: 🤖 Agent CLIs`               | match                    |
| `1.3 Memory`                        | `memory: 🧠 Memory`                          | match                    |
| `1.4 Turn < Session < Clan < Tribe` | `turn: 🔁 Turn < Session < Clan < Tribe`     | match, 1 link missing    |
| `1.5 Gates`                         | `gate: 🚦 Gates`                             | match                    |
| `1.6 Artifacts`                     | `plan: 🎨 Artifacts`                         | match                    |
| `1.7 VCS`                           | `project: 💾 VCS`                            | match                    |
| `1.8 Tools + Compute`               | `tools: 🛠️ Tools + Compute`                  | match                    |
| `1.9 Services` + `1.10 Plugins`     | `automation: ⚙️ Config + Services + Plugins` | **mismatch** (2 vs 1)    |
| `2. How I use SASE`                 | `how_i_use_sase: 🔍 How I use SASE`          | match                    |
| `3. Why SASE is still NOT ready?`   | `not_ready: 🛑 Why SASE is still NOT ready?` | match                    |
| `3.1 My Definition of "AI Slop"`    | (none; its zettels use `not_ready`)          | **mismatch** (no choice) |
| `4. Future Work`                    | `future: 🔮 Future Work`                     | match                    |
| `5. Conclusion`                     | `close: 🏁 Conclusion`                       | match                    |

The manuscript also has no link for five zettels the album indexes. They were added
after the rewrite:

- `macros`: `alternations` (Alternations), `the_wait_directive` (The Wait Directive)
- `turn`: `agent_hijack` (Agent Hijack)
- `automation`: `five_layers_of_yaml` (Five Layers of YAML), `mentors` (Mentors)

## Direction

The album's services and plugins merge is the newer, deliberate edit. It took three
`bob albums update` ops on Dec 4, about two hours after the manuscript was last edited.
So the **manuscript follows the album** for that mismatch. The manuscript is still the
only authority for order and transitions (see
`lib/chat/sase_blog_drafting_in_records.md` in the vault), so this plan only changes
headings and link lists. It never rewrites prose or reorders the article. The
`slop_heading` decision resolves the 3.1 heading.

Governing decisions:

- `decisions:prose-notes-are-owned-prose`: the manuscript is author-owned prose. Change
  only the stub headings, `TODO` placeholders, and `→` link lines named below, and never
  touch the lede, footnotes, or other text. `bob prose format` owns the section numbers.
- `decisions:album-tracks-are-stored-projections`: `tracks/section/*.md` under the album
  are read-only and written only by `bob albums sync`. Never edit or create track pages
  by hand.

## Changes

All edits are to Bob vault notes under `~/bob/`. They are not bob-cli source changes.
Vault git sync commits and pushes them, so do not commit them by hand.

### 1. Merge `1.9 Services` and `1.10 Plugins` into one section

In `~/bob/sase_blog_contents.md`, replace the `### 1.9 Services` and `### 1.10 Plugins`
blocks with a single block:

```markdown
### 1.9 Config + Services + Plugins

TODO

→ [[sase_blog_zettel/everything_is_a_plugin|Everything is a Plugin]] →
[[sase_blog_zettel/five_layers_of_yaml|Five Layers of YAML]] →
[[sase_blog_zettel/jobs_are_deterministic|Jobs are Deterministic]] →
[[sase_blog_zettel/mentors|Mentors]]
```

Link order follows the album index's order within each group (alphabetical by display
title). The heading text is the choice label without its emoji, which is how every other
heading is written.

### 2. Add the five missing zettel links

In each section, insert the new `→` lines in album-index order:

- `1.1 Prompt language (macros)`: `→ [[sase_blog_zettel/alternations|Alternations]]`
  after Agent Control Flow, and
  `→ [[sase_blog_zettel/the_wait_directive|The Wait Directive]]` after The Prompt
  Composer.
- `1.4 Turn < Session < Clan < Tribe`:
  `→ [[sase_blog_zettel/agent_hijack|Agent Hijack]]` as the first link, before Agents
  Are Single-Turn.
- The links for `five_layers_of_yaml` and `mentors` come from step 1.

Read the display titles from each record's index row in `sase_blog_zettel.md`. Do not
guess them.

### 3. Resolve `3.1 My Definition of "AI Slop"` (decision `slop_heading`)

> [!decision] slop_heading = add_choice
>
> 1. Add the choice with one `bob albums update sase_blog_zettel -i <envelope>` call.
>    Read the current `expect` fingerprint from `bob albums list -f json`. Preview with
>    `-d` first. The op is
>    `{"op": "choice.add", "field": "section", "label": "My Definition of \"AI Slop\"", "emoji": "🗑️", "position": <index of not_ready + 1>}`.
>    Check that the derived key is `slop`. If `choice.add` takes an explicit key, pass
>    `slop`. If it derives some other key, stop and report it instead of renaming by
>    hand.
> 2. Move the two slop zettels:
>    `bob records update sase_blog_zettel ai_slop -s section=slop` and
>    `bob records update sase_blog_zettel fighting_slop -s section=slop`, each previewed
>    with `-d` first. `sase_is_too_complex` stays `not_ready`.
> 3. Run `bob albums sync` so the records index, record walk lines, and section tracks
>    (a new `tracks/section/slop.md`, a refreshed `tracks/section/not_ready.md`) are
>    regenerated by their only writer.
> 4. The manuscript's `3.1` heading and its two links stay as they are.

> [!decision] slop_heading = fold Remove the `### 3.1 My Definition of "AI Slop"`
> heading and its `TODO` line from the manuscript. Move its two `→` links into section 3
> so that section 3 lists, in album-index order: AI Slop, Fighting Slop, SASE is Too
> Complex. Do not change the album or the records.

> [!decision] slop_heading = keep Make no change for 3.1. The heading stays a
> sub-heading of the `not_ready` choice.

### 4. Format and verify

1. Run `bob prose format sase_blog_contents -d` and check that the diff only renumbers
   or re-spaces headings. Then run it without `-d`. Section 1 now ends at `1.9`.
2. Run `bob prose outline sase_blog_contents` and `bob prose list` and check that
   neither reports a new finding (for example `broken-heading-link`).
3. Run `bob albums check` and confirm `sase_blog_zettel` has no findings.
4. Cross-check with a short script that compares the manuscript against the album:
   - The manuscript's ordered heading titles, without section numbers, plus the lede
     standing in for `intro`, equal the album's ordered `section` choice labels with
     their emoji removed. The one exception is the `keep` branch of `slop_heading`,
     where `3.1` is allowed as a sub-heading under `not_ready`.
   - The set of `sase_blog_zettel/<stem>` links under each heading equals the set of
     records whose `section` is that heading's choice.
   - Every one of the album's records (66 now) is linked exactly once in the manuscript.
   - Run the script from a scratch location outside the vault and do not commit it.
     Report its output.

## Out of scope

- Writing any section prose, changing the lede or footnotes, or reordering sections.
- Renaming choice keys whose labels changed over time (`plan` → Artifacts, `project` →
  VCS, `automation` → Config + Services + Plugins). Keys are stable identifiers, and
  renaming them would churn every record and track path.
- Any bob-cli code change. A `bob` check that keeps a prose outline in sync with an
  album's choices could be a future feature, but nothing here needs it.
