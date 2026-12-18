---
tier: tale
title: Create the [[question]] album in the Bob vault
goal:
  Create ~/bob/question.md, its tailored ~/bob/question.base, owner catalog entry, and
  Bob-generated topic track pages, walked by topic with ask (required), answer
  (optional), and described topic choices.
size: small
expect_commit: false
decisions:
  parent:
    ask: Which area or project should own the [[question]] album?
    choices:
      dev: Hang under [[dev]], matching [[podcasts]] and the parent area of [[bob]]
      gtd:
        Hang under [[gtd]], keeping cross-area questions under the personal systems area
      job: Hang under [[job]], scoping the album to job-search and interview prep
      bob: Hang directly under the [[bob]] project where this task lives
    default: dev
    why:
      dev is a permanent top-level area, owns bob, and already hosts cross-topic
      podcasts
    answer: dev
  starter_topics:
    ask: Which starter topic choices should seed the topic field?
    choices:
      vault_areas:
        Seven choices mirroring root.md areas plus ideas (dev, job, gtd, cash, body,
        love, ideas)
      minimal: Three starter choices (dev, job, ideas) with fewer empty tracks upfront
      interview:
        Five interview-prep topics (story, technical, behavioral, company, closing)
    default: vault_areas
    why:
      Matches your existing vault taxonomy and lets you nest subtracks under any area
      later
    answer: vault_areas
  topic_required:
    ask: Require topic on every question record?
    default: true
    why:
      Every existing walk_by album requires its walk field so each record lands in a
      named group
    answer: true
proposed_by: bbugyi200.apollo.jr--review
proposed_with: codex/gpt-6.3-astra
decided_by: reviewer
decided_via: tui
create_time: 2026-12-18 12:30:56
status: wip
---

# Create the `[[question]]` Album

## Goal

Create a native Bob vault album at `~/bob/question.md` (with companion
`~/bob/question.base`, owner `## Albums` catalog entry, and Bob-generated `topic` track
pages) fulfilling `~/bob/bob.md#^create-questions-album`:

- Album route and noun: `question` (`~/bob/question.md`, `@question/`, future record
  folder `~/bob/question/`).
- Walked by its single-value `topic` choices field (`walk_by: topic`).
- Record fields: `topic` (choices), `ask` (required text: the question), and `answer`
  (optional text), with no redundant `status` field.

## Repository Scope

This is a **Bob vault-only change** (`~/bob/`). The tale uses `expect_commit: false`
because `bob albums create`, `bob albums update`, `bob albums sync`, and
`bob vault-sync` commit all changes in the vault. Leave `bob-cli`, `bob-plugins`, and
`bob-mac-capture` unchanged.

- The local `bob albums list -f json` advertises `record_values_v1`, `record_walk_v1`,
  `record_walk_groups_v1`, `album_tracks_v1`, `album_subtracks_v1`,
  `album_choice_descriptions_v1`, and `album_field_descriptions_v1`. Existing vault
  albums already use these schema features.
- `bob-cli` already handles `stem == noun == "question"` (`build_claims` in
  `src/native/albums/registry.rs` deduplicates per album index), albums with no `status`
  field (`group_field` automatically selects the first `Choices` field, `topic`), and
  `walk_by: topic`.
- Keeping this vault-only avoids any multi-host release-train skew
  (`decisions:bob-cli-releases-ride-a-daily-train`).

## Governing Decisions

- `decisions:vault-root-is-path-canonical` and
  `decisions:areas-hang-from-the-vault-root`: `root.md` is never an album parent
  (`bob albums create` refuses non-area/non-project parents with
  `album_parent_unsupported`), so `question.md` must hang under an existing area or
  project.
- `decisions:album-fields-carry-descriptions`: every new album field (`topic`, `ask`,
  `answer`) must carry a one-sentence plain-text `description` (aim <= 100 chars, max
  140 chars).
- `decisions:album-choices-carry-descriptions`: every new `topic` choice must carry a
  one-sentence plain-text `description` stating what qualifies and its boundary without
  restating the label or emoji.
- `decisions:album-tracks-are-stored-projections`: `bob albums sync` is the sole writer
  of `~/bob/question/tracks/topic/<key>.md`; never hand-write track files.
- `decisions:album-subtracks-nest-by-choice-parent`: keeping `topic` a single-value
  `Choices` field lets Bryan later nest subtracks (`parent:`) under any topic via the
  Schema Card (`=`) without touching existing records.
- `decisions:bob-cli-releases-ride-a-daily-train`: no `bob-cli` source changes are
  needed or made.

## Design Choices & Rationale

1. **Identity & display**:
   - Stem `question`, noun `question` (`label: Question`, derived singular `question`,
     plural `questions`), `title: Questions`, `emoji: ❓`. Neither `question.md`,
     `question.base`, nor `question/` exists today, and `question` is not in
     `ALBUM_RESERVED_RECORD_IDS`.
   - None of the 8 existing albums declare `ask`, `answer`, or `topic`, so there are
     zero cross-album property storage conflicts.
2. **No `status` field**:
   - The task lists exactly `ask`, `answer`, and `topic`. Whether a question is answered
     is already represented by whether `answer` is present, and `question.base` surfaces
     `🔍 Unanswered` and `✅ Answered` views directly from `answer`.
   - Because `topic` is the sole `Choices` field, `bob` automatically picks `topic` as
     `group_field` for tallies, owner chips, and `[!records]` index headings — so
     omitting redundant `index_group_by` matches `adventures.md` and keeps frontmatter
     minimal.
3. **Field order (`topic`, `ask`, `answer`)**:
   - Placing `topic` first matches all 8 existing vault albums (grouping `Choices` field
     first), keeps both required fields contiguous when `topic_required` is enabled (so
     capture prompts for the fast `topic` choice picker before free-text `ask`), and
     keeps `ask` directly above `answer`.
   - Topic tracks omit `topic` from the meta line. Once any value in a text field
     reaches 80 characters, Bob treats that field as featured across the album. If both
     fields qualify, Bob quotes only `ask` and omits `answer` from the track. The source
     record, index facets and Base retain both values.
4. **`dated_notes: true` and `index_facets: [ask, answer]`**:
   - `dated_notes: true` matches every modern vault album (`adventures`, `eat`,
     `movies`, `tv`, `word_of_the_day`, `sase_blog_zettel`) so research notes and
     evolving thoughts under `## Notes` are automatically stamped.
   - Explicit `index_facets: [ask, answer]` is required because Bob's default facets
     only include non-heading `Choices` and `suggest` fields — which would be empty for
     `{topic, ask, answer}`. Bob automatically hides empty facet values, so unanswered
     rows show `[[question/<stem>|Title]] — <ask>` and answered rows show
     `[[question/<stem>|Title]] — <ask> · <answer>`.
5. **Tracks enabled (default)**:
   - Omitting `tracks:` keeps `tracks` enabled for `topic`, so `bob albums sync`
     maintains one read-only chapter page per topic at
     `~/bob/question/tracks/topic/<key>.md`.
6. **Out of scope**:
   - Do **not** migrate legacy notes (`~/bob/12qs.md`, `~/bob/job_2026.md`) — the task
     does not request seeding records.
   - Leave `~/bob/bob.md#^create-questions-album` open and its task block untouched. If
     `parent = bob`, the only change to `bob.md` should be its managed `## Albums`
     catalog.

## Implementation Steps

### Step 1: Preflight & Create Album (`bob albums create`)

Confirm `~/bob/question.md`, `~/bob/question.base`, and `~/bob/question/` do not exist.
Record the baseline with `bob albums check` and `bob albums sync -d`. Sync covers the
entire vault, so identify unrelated work before applying changes.

Choose `<parent>` and `<summary>` from the `parent` decision (use the job-focused
summary only when `parent = job` or `starter_topics = interview`):

- Default summary (`parent` in `dev | gtd | bob` and `starter_topics != interview`):
  `Questions worth asking and the best answers so far, organized by topic.` (71 chars)
- Interview summary (`parent = job` or `starter_topics = interview`):
  `Interview and job-search questions worth preparing, organized by topic.` (71 chars)

Preview first with `-d`, inspect the diff, then run the real command:

```bash
# Set parent and summary to the approved values. Defaults shown here.
parent=dev
summary='Questions worth asking and the best answers so far, organized by topic.'
bob albums create -d "$parent" question -n question -s "$summary" -t Questions -e "❓"
bob albums create "$parent" question -n question -s "$summary" -t Questions -e "❓"
```

This creates `~/bob/question.md`, starter `~/bob/question.base`, and the `<parent>.md`
`## Albums` catalog row in one guarded vault commit and post-syncs.

### Step 2: Apply Schema & `walk_by: topic` (`bob albums update`)

Read the live `schema_fingerprint` of `question` from `bob albums list -f json`:

```bash
EXPECT=$(bob albums list -f json | python3 -c 'import sys, json; print(next(a["schema_fingerprint"] for a in json.load(sys.stdin)["albums"] if a["stem"] == "question"))')
```

Build a single JSON object with `schema_version` set to `1`, `expect` set to the
fingerprint string from `$EXPECT`, and an `ops` array in the order below. Encode the
emoji as literal UTF-8 (in Python use `json.dumps(envelope, ensure_ascii=False)`). Bob's
envelope parser rejects escaped surrogate pairs with `envelope_malformed`.

1. `{"op": "album.set", "set": {"dated_notes": true}}`
2. `{"op": "field.add", "label": "Topic", "kind": "choices", "description": "Pick the main domain this question serves; if two fit, pick where the answer will be used.", "choices": <CHOICES>}`
3. Conditional `topic` requirement:

   > [!decision] topic_required Include
   > `{"op": "field.set", "field": "topic", "set": {"required": true}}` right after
   > adding `topic`.

   > [!decision] topic_required = no Omit `field.set` for `topic`. Records without a
   > topic walk last under `⚠️ Needs topic`. The auto-grouped index calls this bucket
   > `⚠️ Needs a status`, and these records appear on no topic track.

4. `{"op": "field.add", "label": "Ask", "kind": "text", "description": "The exact question to answer or revisit, phrased as a clear standalone question."}`
5. `{"op": "field.set", "field": "ask", "set": {"required": true}}`
6. `{"op": "field.add", "label": "Answer", "kind": "text", "description": "The current best answer in brief; leave empty until the question is resolved."}`
7. `{"op": "walk_by.set", "field": "topic"}`

Select `<CHOICES>` according to `starter_topics`:

> [!decision] starter_topics = vault_areas
>
> ```json
> [
>   {
>     "label": "Dev",
>     "emoji": "💻",
>     "description": "Use for building or debugging software, agents, tools like Bob and SASE, machines or networks."
>   },
>   {
>     "label": "Job",
>     "emoji": "💼",
>     "description": "Use for career decisions, interviews and offers, including coding questions for an interview."
>   },
>   {
>     "label": "GTD",
>     "emoji": "🧭",
>     "description": "Choose this when deciding how to plan, review or manage time, even if Bob supports the habit."
>   },
>   {
>     "label": "Cash",
>     "emoji": "💰",
>     "description": "Use when the decision is financial, including taxes, benefits, purchases and subscriptions."
>   },
>   {
>     "label": "Body",
>     "emoji": "🩺",
>     "description": "Use when the focus is health, medical care, exercise, sleep or what and where to eat."
>   },
>   {
>     "label": "Love",
>     "emoji": "❤️",
>     "description": "Choose this when family, pets, home life, travel or shared leisure is the main concern."
>   },
>   {
>     "label": "Ideas",
>     "emoji": "💡",
>     "description": "Use for curiosity, science, history or reading when no single life area fits."
>   }
> ]
> ```

> [!decision] starter_topics = minimal
>
> ```json
> [
>   {
>     "label": "Dev",
>     "emoji": "💻",
>     "description": "Use for building or debugging software, agents, tools like Bob and SASE, machines or networks."
>   },
>   {
>     "label": "Job",
>     "emoji": "💼",
>     "description": "Use for career decisions, interviews and offers, including coding questions for an interview."
>   },
>   {
>     "label": "Ideas",
>     "emoji": "💡",
>     "description": "Use for general curiosity, personal systems, life or reading outside engineering and career plans."
>   }
> ]
> ```

> [!decision] starter_topics = interview
>
> ```json
> [
>   {
>     "label": "Story",
>     "emoji": "🧭",
>     "description": "Use for the arc of your career, why you made a move and what you want next."
>   },
>   {
>     "label": "Technical",
>     "emoji": "💻",
>     "description": "Choose this when the interviewer wants a solution or an explanation of how a system works."
>   },
>   {
>     "label": "Behavioral",
>     "emoji": "🤝",
>     "description": "Use when the answer needs a specific example of how you acted, collaborated or led."
>   },
>   {
>     "label": "Company",
>     "emoji": "🏢",
>     "description": "Use for research you do before the interview on this employer, team, product or role."
>   },
>   {
>     "label": "Closing",
>     "emoji": "🎯",
>     "description": "Questions you plan to ask interviewers at the end of a screen or loop."
>   }
> ]
> ```

Feed the envelope to `bob albums update question -d -f json -i -`. Check `ok` and
`changed` are true, `group_after` is `topic`, and the non-null `derived_keys` are
`topic`, `ask`, `answer` in order. Check the nested choice keys in the `question.md`
diff. Feed the identical envelope to `bob albums update question -f json -i -` to apply.
If a write committed locally but post-sync failed, retry `bob vault-sync` without
replaying the write.

### Step 3: Add `index_facets` & Intro Copy to `~/bob/question.md`

`bob albums update` has no op for `index_facets`, so edit `~/bob/question.md` directly:

1. Add `index_facets` in frontmatter beside `walk_by: topic`:
   ```yaml
   index_facets:
     - ask
     - answer
   ```
2. Keep the body intro concise and consistent with `eat.md` / `word_of_the_day.md`
   (above `## Records`, without touching the managed `[!records]` callout):

   ```markdown
   Track questions with `Name @question/`; browse every record in [[question.base]].

   Schema: `bob records show question`
   ```

### Step 4: Customize `~/bob/question.base`

Replace the starter `~/bob/question.base` (which `bob albums create` generates with a
`status` groupBy) with an Obsidian Base tailored to `topic`, `ask`, and `answer`. Use
the `topic_label` formula matching the selected `starter_topics` branch (falling back to
raw `topic` / `"—"` so choices added later via Schema Card render cleanly without
warning markers):

> [!decision] starter_topics = vault_areas
>
> ```yaml
> topic_label:
>   if(topic == "dev", "💻 Dev", if(topic == "job", "💼 Job", if(topic == "gtd", "🧭
>   GTD", if(topic == "cash", "💰 Cash", if(topic == "body", "🩺 Body", if(topic ==
>   "love", "❤️ Love", if(topic == "ideas", "💡 Ideas", if(topic, topic, "—"))))))))
> ```

> [!decision] starter_topics = minimal
>
> ```yaml
> topic_label:
>   if(topic == "dev", "💻 Dev", if(topic == "job", "💼 Job", if(topic == "ideas", "💡
>   Ideas", if(topic, topic, "—"))))
> ```

> [!decision] starter_topics = interview
>
> ```yaml
> topic_label:
>   if(topic == "story", "🧭 Story", if(topic == "technical", "💻 Technical", if(topic
>   == "behavioral", "🤝 Behavioral", if(topic == "company", "🏢 Company", if(topic ==
>   "closing", "🎯 Closing", if(topic, topic, "—"))))))
> ```

Use the chosen expression as the value of `topic_label` below. Match Bob's immediate
record folder membership with `file.folder`. Since every row has a file link, the
[documented Filled summary](https://obsidian.md/help/bases/syntax) counts all records.

```yaml
filters:
  and:
    - file.folder == "question"
    - note.type == link("record")
formulas:
  name: if(title, file.asLink(title), file.asLink())
  topic_label: <BRANCH_TOPIC_LABEL_FORMULA>
  answered: if(answer, "✅ Answered", "🔍 Open")
properties:
  formula.name:
    displayName: Question
  formula.topic_label:
    displayName: Topic
  formula.answered:
    displayName: State
  note.ask:
    displayName: Ask
  note.answer:
    displayName: Answer
views:
  - type: table
    name: ❓ All Questions
    groupBy:
      property: formula.topic_label
      direction: ASC
    order:
      - formula.name
      - ask
      - answer
    sort:
      - property: formula.name
        direction: ASC
    summaries:
      formula.name: Filled
  - type: table
    name: 🔍 Unanswered
    filters:
      and:
        - formula.answered == "🔍 Open"
    groupBy:
      property: formula.topic_label
      direction: ASC
    order:
      - formula.name
      - ask
    sort:
      - property: formula.name
        direction: ASC
    summaries:
      formula.name: Filled
  - type: table
    name: ✅ Answered
    filters:
      and:
        - formula.answered == "✅ Answered"
    groupBy:
      property: formula.topic_label
      direction: ASC
    order:
      - formula.name
      - ask
      - answer
    sort:
      - property: formula.name
        direction: ASC
    summaries:
      formula.name: Filled
```

### Step 5: Sync Track Projections & Vault

1. Parse `question.base` as YAML before sync. Check the three view names, both answer
   filters, grouping by `formula.topic_label`, and the selected keys and labels against
   the schema. Confirm the fallback for a new or missing topic and that no placeholders
   or starter `status` references remain. Bob's album checks do not validate Base views.
2. Preview `bob albums sync -d` and confirm only expected
   `question/tracks/topic/<key>.md` creates remain. Account for any pages already
   current from automatic sync. Investigate unrelated changes or damage before running
   the vault-wide writer.
3. Run `bob albums sync` to generate and commit any outstanding topic pages. Its
   pre-sync can already publish the manual album and Base edits. Run `bob vault-sync` to
   finish, then check `bob vault-sync status --json` for matching local and remote SHAs,
   no conflicts and no error.

## Verification

Run every check below (all read-only / dry-run — leave zero sample records in
`~/bob/question/`):

1. `bob albums check` should match the healthy baseline of 0 errors and 0 warnings.
   Require no findings on the new album or catalog and no regressions elsewhere. Report
   any unrelated baseline issues separately.
2. `bob records check question` — exits 0 with 0 errors and 0 warnings.
3. `bob records show question -f json` — confirms exactly `topic` (single choices,
   required iff `topic_required` is enabled), `ask` (required text), `answer` (optional
   text), and `dated_notes: true`. Check all field descriptions and each choice's key
   (`value`), label, description and order.
4. `bob albums list -f json` — inspect the `question` entry and confirm:
   - `parent` matches the chosen parent. The corresponding top-level `catalogs[]` entry
     is current and the owner's `## Albums` contains exactly one
     `[[question|Questions]]` row with the approved summary.
   - `noun == "question"`, `walk_by == "topic"`, `group_field == "topic"`,
     `index_facets == ["ask", "answer"]`
   - `records == 0`, `walk.state == "empty"`, `index.state == "current"` and
     `tracks.state == "current"` with one current `question/tracks/topic/<key>.md` item
     per declared choice. A repeat `bob albums sync -d -f json` should show no further
     changes for this album or catalog.
5. Dry-run record creation and a grouped walk. Set `first_topic` and `second_topic` to
   the first two declared keys (`dev` and `job` for both area-based sets, `story` and
   `technical` for interview).
   ```bash
   bob records new -d question 'Sample Question' -s ask='What makes a good album?' -s topic="$first_topic"
   bob records new -d question 'Sample Question' -s ask='What makes a good album?' -s answer='A focused schema.' -s topic="$first_topic"
   bob capture --dry-run -- "$(printf '%s\n' \
     'Zulu @question/' '- ask:: Third?' "- topic:: $second_topic" '' \
     'Alpha @question/' '- ask:: Second?' "- topic:: $second_topic" '' \
     'Bravo @question/' '- ask:: First?' "- topic:: $first_topic")"
   ```
   Check `type: "[[record]]"`, `parent: "[[question]]"`, and `[[question|↑ Questions]]`
   in all previews. The two single-record index diffs must show the question alone and
   then the question followed by ` · A focused schema.`. In the batch, follow the next
   links to verify **Bravo → Alpha → Zulu → Bravo**, with reverse previous links. The
   index must group Bravo under the first topic and Alpha then Zulu under the second.
   This distinguishes a topic walk from flat title order.
6. Dry-run field validation.
   - `bob records new -d question 'Missing Ask' -s topic="$first_topic"` exits 2
     refusing missing required `ask`.
   - `bob records new -d question 'Bad Topic' -s ask='What?' -s topic=unknown` exits 2
     for an undeclared choice even when the field is optional.
     > [!decision] topic_required
     > `bob records new -d question 'Missing Topic' -s ask='What?'` exits 2 refusing
     > missing required `topic`.

   > [!decision] topic_required = no
   > `bob records new -d question 'Untopicked' -s ask='What?'` succeeds cleanly with
   > `topic` omitted.

7. Confirm `git -C ~/bob status --short` is clean, `~/bob/question/` contains only
   `tracks/topic/*.md` (no stray test records), and
   `~/bob/bob.md#^create-questions-album` was not closed.
