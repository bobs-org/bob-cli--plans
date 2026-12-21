---
tier: tale
title: Quotes becomes a root album, and mind becomes an area
goal:
  quote.md's quotes live as validated records in a quotes root album, filed under areas
  that include a new top-level mind area, with every check at zero findings.
size: medium
decisions:
  album_stem:
    ask:
      Should the album be a new plural `quotes` note, with `quote.md` retired to a
      pointer stub?
    choices:
      quotes_stub:
        New quotes.md album with route @quotes/; quote.md becomes a stub so its 134
        marker links resolve
      quote_in_place:
        Convert quote.md in place with route @quote/; its backlinks absorb the 134 zorg
        marker links
    default: quotes_stub
    why: Clean scaffold, meaningful backlinks, and the exact word_of_day stub precedent.
    answer: quotes_stub
  home_area:
    ask: Should a `home` area also be added in this change?
    choices:
      follow_up:
        Skip home now; capture one CLEAN follow-up task in bob.md carrying the evidence
        list
      now:
        Also promote home.md to an area and move ~8 misfiled household tasks; roughly
        doubles the change
    default: follow_up
    why:
      Researchers split 2-2, and the sub-task says to add an area only when confident.
    answer: follow_up
  flagged_filings:
    ask:
      Should the coder confirm the 11 flagged (⚑) theme/area filings with Bryan before
      the bulk capture?
    choices:
      table:
        File every row as the table says; Bryan refiles any cell later with one bob
        records update
      confirm_first:
        Ask Bryan about the 11 flagged rows via /sase_questions before the bulk capture
    default: table
    why: A refile is one cheap command, and no answer changes the schema.
    answer: table
  spelling_fixes:
    ask:
      Should the two transcription typos ("titantic", "Excercise") be corrected during
      migration?
    choices:
      both: Write "Titanic" and "Exercise"
      titanic_only:
        Fix only titantic, Bryan's typo of a spoken line; keep Excercise as the comment
        wrote it
      none: Keep both spellings verbatim
    default: both
    why: Neither line is valued for its spelling; every other word stays verbatim.
    answer: both
  migrated_note_leads:
    ask: Should migrated commentary notes be written without an agent signature?
    choices:
      unsigned:
        Pre-form unsigned date-minute leads so bob keeps them and the notes read as
        Bryan's own
      signed:
        Let bob sign each migrated note with the agent's name, as if the agent wrote the
        commentary
    default: unsigned
    why:
      The commentary is Bryan's words being moved, and bob keeps pre-formed leads
      verbatim.
    answer: unsigned
proposed_by: bbugyi200.apollo.research.9x.plan
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-21 09:11:52
status: wip
---

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                                                             | Why                                                                                                                             |
| ------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------- |
| derives-from | [research:202612/quotes_album_and_mind_area/quotes_album_and_mind_area__final.md][1] | The lead consolidation's BUILD verdict, album schema, mind-area promotion, and 37-row migration table are this plan's baseline. |

[1]:
  https://github.com/bobs-org/bob-cli--research/blob/HEAD/202612/quotes_album_and_mind_area/quotes_album_and_mind_area__final.md

<!-- sase:links:end -->

# Quotes becomes a root album, and `mind` becomes an area

## Goal

Work the Bob vault task `bob.md#^quotes-album` ("Migrate the ~/bob/quote.md file to a
new root album!"), plus its sub-task about adding a missing area or two. Three changes:

1. Promote `mind.md` to a top-level area.
2. Create a `quotes` root album with a real schema.
3. Migrate the quotes from `quote.md` (and `funny.md`) into it as records.

This plan adopts the recommendation in
`research:202612/quotes_album_and_mind_area/quotes_album_and_mind_area__final.md`
(verdict: BUILD) as its baseline.

Nearly all of the work happens in the Bob vault (`~/bob`). **No bob-cli, bob-plugins, or
bob-mac-capture code changes are needed.** Every construct used here already works in
the live `question` and `podcasts` root albums. The one bob-cli repo change is a
one-sentence fix in `docs/areas.md`, because "six top-level areas" stops being true.

Governing decisions: `decisions:root-albums-hang-from-vault-root` (a root parent
requires a required scalar `values: area` field with no default; an omitted `walk_by`
walks by area; `tracks:` must be a Choices field),
`decisions:areas-hang-from-the-vault-root`, `decisions:vault-root-is-path-canonical`,
`decisions:album-choice-field-rules` (`always_sets` is deliberately not used),
`decisions:album-tracks-are-stored-projections` (only `bob albums sync` writes tracks),
`decisions:album-fields-carry-descriptions`,
`decisions:album-choices-carry-descriptions`, and
`decisions:notebook-routes-write-notes` (`legacy_mind` holds only note bullets).

## Requirement adjustments (adopted from the research, called out)

1. **Added:** promote `mind` to a top-level area first. The root album is dishonest
   without it: 21 of the 37 quotes have no true home among body/cash/dev/gtd/job/love.
   This is the sub-task's answer.
2. **Deferred:** the `home` area becomes a follow-up task (decision `home_area`).
3. **Changed:** a new `quotes.md` plus a `quote.md` pointer stub, not a literal in-place
   conversion (decision `album_stem`).
4. **Added:** a required `quote` Text field and a `theme` Choices field. Neither is in
   the task, but without them there is no reading surface (tracks) and no capture
   validation.
5. **Dropped:** the `![[quote#^id]]` embed contract (zero embeds exist anywhere), and no
   frozen appendix of the old callouts (git history keeps them).
6. **Narrowed:** the placeholder entry `^books-are-useful` becomes a task, not a record.
7. **Expanded slightly:** `me.md` is reparented, `funny.md` is folded in, and the zorg
   `quote_links` snapshot is reparented, so nothing is orphaned.

## Verified state, and where the live vault differs from the report

Re-checked on 2026-12-21:

- `quote.md` has 37 `> [!quote]` callouts, each followed by a `^<id>` block line, and
  `parent: "[[mind]]"`. Nothing outside `quote.md` embeds or block-links into it.
- `mind.md` is a zorg-converted note with `parent: [[h2_role]]` and
  `generated_from_zorg`/`zorg_*` frontmatter. Its body has a "Related notes" list and
  three zorg bullets (`^z-240824-0v`, `^z-250216-0n`, `^z-250802-0j`). The only inbound
  block links are the two `[[mind#^z-250802-0j|pareto_principle]]` links, in
  `work_ref.md:368` and `ref/zorg/work_ref/decision_frameworks.md:53`.
- Notes with `parent` `[[mind]]` are `break`, `quote`, `phd`, `now_mind`, `lit_notes`,
  and `12qs`. `me.md` and `_generated/queries/zoq/links/quote_links.md` both have
  `parent: [[quote]]`. `funny.md` (`parent: "[[fun]]"`) holds exactly one quote.
- `word_of_day.md` is the exact pointer-stub precedent. There are 13 `legacy_<area>.md`
  notebooks (for example `legacy_body.md`: H1, a one-line intro, `## Legacy Notes`, then
  the zorg bullets verbatim).
- `bob albums create`, `bob records new -S`, `bob records update -n`,
  `bob areas sync|check`, and capture's `@dir/^stem` explicit-stem route all exist as
  the report describes. Bead `bob-cli-11w` (long title-derived stems fail with
  `os error 36`) is open. Explicit stems avoid it.
- **Differs from the report:** every live top-level area has `done_tasks:`, but
  `docs/props.md` says `bob task archive` writes that key. Do **not** author it on
  `mind.md`. Drop the `generated_from_zorg*`/`zorg_*` keys when retyping, since no
  promoted area keeps them.
- **Differs from the report:** the report's sync gate says Obsidian Excluded files
  already holds `/^[^/]+\/tracks\//`. It does not. The live `.obsidian/app.json`
  `userIgnoreFilters` is
  `['old_lib/', '_generated/', '_meta/migration/', 'done/', 'ref_history/', '_conflicts/']`,
  even though seven albums already have `tracks/`. This plan adds it (step 5), following
  the report's gate and `docs/records.md`.

## Defaults decided in this plan (Bryan can veto any of them in review)

These were open questions in the report. Each is cheap to reverse later, so the plan
decides them instead of asking:

- **Fold in `funny.md`: yes.** Its one quote becomes `moister-than-an-oyster` (wit/fun),
  and `funny.md` becomes a stub: 37 records in all. A funny-quotes note beside a quotes
  album with a Wit theme is pure duplication.
- **`me.md` stays a personal note**, reparented to `[[mind]]`. Its three entries are
  Bryan's own observations, not quotations.
- **`%joshuai` becomes "Josh"** in `by`. That field asks for the short form Bryan would
  say out loud.
- **No backdating.** Migrated notes carry the migration minute. The zorg capture dates
  stay recoverable from `git show 1d354ed4d^:quote.md`, and any record can be backdated
  later.
- **Add the tracks exclusion pattern** to Obsidian's Excluded files (step 5). The
  report's own gate requires it, `docs/records.md` recommends it, and it is missing
  today. Without it, the four new theme tracks duplicate every quote in search.

## Ground rules for the coder

- Read `sase memory read obsidian.md` before touching the vault. Write record notes
  **only** through `bob capture`, `bob records new`, or `bob records update`. Never edit
  files under `quotes/` or any `tracks/` directory by hand. Non-record notes (`mind.md`,
  `legacy_mind.md` body, stubs, `me.md`, the two link retargets) are ordinary direct
  edits.
- Dry-run every bob write first (`-d`). Bulk capture is all-or-nothing, so a failure
  writes nothing.
- Preserve every quote's words, attribution, and doubts verbatim. The only wording edits
  are the ones decision `spelling_fixes` allows. Never invent dates, sources, or text. A
  literal "UNKNOWN" becomes an empty field.
- Fields hold plain text. A wikilink inside a Text field renders escaped on track pages,
  so live links go in note bullets.
- bob commands make their own scoped vault commits. Push direct edits to the vault with
  `bob vault-sync`. If a bob write refuses because of uncommitted direct edits, run
  `bob vault-sync` first and retry. Do not hand-commit in `~/bob`.
- Do not close `^quotes-album`. Bryan closes it after reviewing in Obsidian.

## Steps

### 1. Promote `mind` to a top-level area

1. Replace `mind.md`'s frontmatter with:

   ```yaml
   ---
   parent: "[[root]]"
   type: "[[area]]"
   color: violet
   summary:
     "Reading, learning, and ideas: books beyond work, lit notes, quotes, and questions
     worth thinking about."
   ---
   ```

   Leave `task_type` unset. `violet` is unused by any top-level area. Boundary: software
   → `dev`; the GTD practice and productivity books → `gtd`; the job search → `job`;
   everything else about reading, learning, ideas, and reflection → `mind`. That
   includes zorg's near-empty `#soul`.

2. Create the notebook:
   `bob capture '@mind^legacy_mind@ %n Zorg-era mind notes, moved here from mind.md on <today>.'`
   (dry-run first).
3. Fill `legacy_mind.md`'s body on the `legacy_body.md` model: `# Legacy mind notes`, a
   line "Legacy [[mind]] notes were moved here on <today>.", `## Legacy Notes`, then the
   three zorg bullets moved **verbatim** from `mind.md`, with their nested lines and
   `^z-…` ids. Remove them from `mind.md`.
4. Retarget both `[[mind#^z-250802-0j|pareto_principle]]` links to
   `[[legacy_mind#^z-250802-0j|pareto_principle]]`.
5. Rewrite `mind.md`'s body: a one-line intro in the style of the other areas (for
   example "Notes about reading, learning, and ideas should link to this note as their
   `parent`."), then the "Related notes" list with `[[quote]]` replaced by `[[quotes]]`
   (under `quote_in_place`, keep `[[quote]]`). bob-owned catalogs (`## Notebooks`,
   `## Albums`) get filled in by the syncs. Do not convert `now_mind.md`'s zorg lines
   into tasks.
6. Run `bob notebooks sync` and `bob areas sync`. `root.md`'s `## Areas` catalog gains
   one `[[mind]]` row. Then `bob areas check` and `bob notebooks check` must report zero
   errors and zero warnings.

### 2. Create the album

Run
`bob albums create root quotes -n quote -t Quotes -e '💬' -s 'Memorable quotes, sayings, and lines worth keeping, from any area of life.' -d`,
then the same command without `-d`. Replace the scaffolded record schema so `quotes.md`
reads:

```yaml
---
parent: "[[root]]"
type: "[[album]]"
title: Quotes
summary: Memorable quotes, sayings, and lines worth keeping, from any area of life.
emoji: 💬
index_group_by: theme
index_facets:
  - quote
  - by
record:
  noun: quote
  label: Quote
  dated_notes: true
  fields:
    theme:
      label: Theme
      description:
        The main lens of the quote; pick Wit when the laugh is why it was saved.
      required: true
      values:
        wisdom:
          label: 🦉 Wisdom
          description:
            How to live, endure, and think — character, perspective, and life lessons;
            the fallback when nothing else fits.
        craft:
          label: 🛠️ Craft
          description:
            Doing work well — writing, habits, decisions, focus, and skilled execution.
        power:
          label: ⚖️ Power
          description:
            Politics, justice, incentives, secrecy, and how groups of people behave.
        wit:
          label: 😄 Wit
          description:
            Jokes, puns, and one-liners kept mainly because they made me laugh.
    area:
      label: Area
      description:
        The life area where I would want to find or use this line again; mind for
        general wisdom and ideas.
      values: area
      required: true
    quote:
      label: Quote
      description:
        The exact words, verbatim, without surrounding quotation marks or the
        attribution.
      required: true
    by:
      label: By
      description:
        Who said or wrote it — a person or character, in the short form I would say out
        loud; leave empty when unknown.
      suggest: true
    source:
      label: Source
      description:
        The work or place it comes from (book, show, podcast, whiteboard), as plain text
        without wikilinks.
      suggest: true
    url:
      label: URL
      description: A link to the original passage or the page where I found it.
      values: url
---
Keep quotes with `Short handle @quotes/`; browse every record in [[quotes.base]].
## Records
```

Keep any frontmatter keys the scaffold writes that this block omits, such as `created`.
Omit `walk_by` (root default: walk by area) and `tracks:` (the default gives four theme
chapters). Do not add `always_sets`: themes cut across areas. Adapt the scaffolded
`quotes.base` on the `question.base` model: filter `file.folder == "quotes"` and
`note.type == link("record")`, a linked-title formula, and views grouped by theme, by
area, and by `by`. Gate: `bob albums check` and `bob records check quotes` report zero
findings on the empty album.

> [!decision] album_stem = quote_in_place Skip `bob albums create`. Temporarily move the
> old `quote.md` body aside (the stub step no longer applies), hand-author the
> frontmatter above into `quote.md` with stem `quote`, create `quote.base` and the
> `quote/` folder by copying the `question` album's pattern, and use `@quote/^<id>` in
> step 3. Reparent `me.md` and `quote_links.md` exactly as in step 4, and replace the
> old callout body with the album intro and `## Records`. `bob albums check` must pass
> before capture.

### 3. Pilot, then one bulk capture

- **Titles:** each record gets a short human title (at most about 6 words) derived from
  its stem, for example `drown-in-river` → "Drown in the river". The old block id
  becomes the explicit stem: `Title @quotes/^<id>`. Never let stems come from titles
  (`bob-cli-11w`).
- **Item shape:** blank line between items; first-level `theme::`, `area::`, `quote::`,
  and optional `by::`, `source::`, and `url::` bullets; plain first-level bullets become
  notes. Under `migrated_note_leads = unsigned`, pre-form each note's lead as
  `*<migration date and minute>* — body`. Do not backdate (see Defaults).
- **Pilot:** first dry-run a pilot draft with the hard cases: `trump-lost-2020` (the
  long clipping plus a `url`), `two-hard-problems` (the `~21:00` note),
  `deck-chairs-on-titanic` (a gloss plus a second URL), and `honesty-blunt-instrument`
  (476 characters). Capture's grammar rejected some literal note strings in rehearsals
  (episode timestamps, a trailing `^id`-like token). Leave those notes out of the draft
  and add them after creation with `bob records update quote <stem> -n '…'`.
- **Run:** build the full draft from the migration table, preview it with
  `bob capture -d`, check the record count and each `quote` value against `quote.md`,
  then run it once. Then add the follow-up `records update` notes.
- **Choice point:** under `flagged_filings = confirm_first`, ask Bryan about the ⚑ rows
  with `/sase_questions` before the real run.

### 4. Tidy the strays

- `quote.md` becomes a pointer stub on the `word_of_day.md` model: frontmatter
  `parent: "[[mind]]"` and
  `summary: "Moved: the collection now lives in the quotes root album."`; body "Quotes
  now live in [[quotes]]."
- `me.md`: set `parent: "[[mind]]"` and leave the body as is. The `[[quote]]` in its
  first line can stay, because it resolves to the stub.
- `funny.md`: its quote is in the bulk draft. Stub the note with `parent: "[[fun]]"`,
  keep `created`, set a `summary:` saying funny quotes moved to the quotes album, and
  write the body "Funny quotes now live in [[quotes]] (theme Wit)."
- `_generated/queries/zoq/links/quote_links.md`: set `parent: [[legacy_mind]]`.
- Capture the `mind` area's first task:
  `@mind Find Bob Nystrom's books quote (Flutter Podcast, episode 41) and add it to the quotes album`.
  Avoid sigils such as `@quotes/` in task text, and check the dry-run.
- Under `home_area = follow_up`, capture one CLEAN task beside `^quotes-album` in
  `bob.md` that says whether to add a `home` area. Its notes carry the evidence:
  - About 8 household or belongings tasks misfiled in `cash.md` and `body.md` ("Clean
    out book bag", "Replace watch batteries", "#home BUY new dryer!", "Put all clothes
    away!", a blown-tire task in the gkeep dump).
  - The stranded zorg `own` subtree (`home.md`, `car`, `grand_sanitation`,
    `home_ticks`).
  - Candidate color `orange` and `task_type: CHORE`.
  - The boundary: "the thing goes where it lives; cash keeps money flows".

> [!decision] home_area = now After step 1, also promote `home.md` the same way:
> `parent: "[[root]]"`, `type: "[[area]]"`, `color: orange`, `task_type: CHORE`, and a
> one-line summary. Move its zorg body into `legacy_home`. Grep `cash.md`, `body.md`,
> and the gkeep dump for household or belongings tasks, list every candidate with its
> file and line in the run log, move each one with `bob capture '@<src>+<id> > @home'`
> (dry-run first), and reparent `car`, `grand_sanitation`, and `home_ticks` to
> `[[home]]`. Re-run `bob areas sync` and `bob areas check`, and skip the follow-up
> task.

### 5. Sync, gate, and the Obsidian setting

- Run `bob albums sync`. It builds the index, walk lines, and four theme tracks.
- Required at zero errors and zero warnings: `bob areas check`, `bob notebooks check`,
  `bob albums check`, and `bob records check quotes`.
- `bob albums list -f json` must show `slices[]` for mind 21, gtd 6, fun 6, dev 2, love
  1, and family 1 (adjust for decisions that change rows).
- Append `/^[^/]+\/tracks\//` to `userIgnoreFilters` in `~/bob/.obsidian/app.json`. Keep
  the existing entries and the file's JSON formatting. Run `bob vault-sync`, then
  confirm the entry survived the sync, since a running Obsidian can rewrite `app.json`.

### 6. Fix the stale docs sentence (the bob-cli commit)

In `docs/areas.md`, the sentence "Today's vault uses untyped `root.md` with the six
top-level areas parented to `[[root]]`." becomes false. Reword it without a count, for
example: "Today's vault uses untyped `root.md`, and every top-level area is parented to
`[[root]]`." Run `just docs-check`. This is the only bob-cli file changed. Leave
`docs/develop/decisions.md` alone, since accepted decision records are immutable.

### 7. Verify and publish

- `bob vault-sync`, then `bob vault-sync status --json` shows a clean push.
- Spot-check the rendered files: one theme track shows each quote **once** as a
  `> [!quote]` callout (the featured field; never copy field text into the body); the
  longest record and `quotes.base` look right; `quotes.md`'s index lists the full quote
  texts grouped by theme.
- Run a fresh `bob capture -d 'Test handle @quotes/'` and check that the preview shows
  the required-field refusal draft.
- Record in the final report which decision branches ran, plus anything deferred. If you
  had to roll back, keep any new records first, then revert only the scoped migration.

## Migration table (default filings)

Area means "where I would use or want to find this again", not "where I heard it". ⚑
marks real researcher disagreement; the alternative is in Notes. Default slice counts:
mind 21, gtd 6, fun 6, dev 2, love 1, family 1. Theme counts: wisdom 14, power 8, craft
7, wit 8.

| Stem                                         | Theme  | Area   | by / source                                 | Notes and hygiene                                                                                              |
| -------------------------------------------- | ------ | ------ | ------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| `drown-in-river`                             | wisdom | mind   | — / Extraction (2020)                       |                                                                                                                |
| `living-is-hard`                             | wisdom | mind   | — / Loudermilk, S01E10                      |                                                                                                                |
| `injustice-anywhere`                         | power  | mind   | Martin Luther King Jr. / —                  | expand "MLK"                                                                                                   |
| `politicians-and-diapers` ⚑                  | wit    | fun    | Mark Twain / —                              | alternative: power/mind                                                                                        |
| `genius-enthusiasm`                          | wisdom | mind   | — / a fortune cookie                        | the dead `[[eat#hop]]` becomes a note linking `[[eat/hop_hing\|Hop Hing]]`                                     |
| `books-are-useful`                           | —      | —      | —                                           | **not migrated**; becomes the `mind` task in step 4                                                            |
| `rage-and-serenity`                          | wisdom | mind   | Charles Xavier / X-Men: First Class         |                                                                                                                |
| `hatred-ended-by-love`                       | wisdom | mind   | Buddha / —                                  |                                                                                                                |
| `honesty-blunt-instrument`                   | power  | mind   | Robert Greene / The 48 Laws of Power        | 476-character passage, kept as one field value                                                                 |
| `trump-lost-2020`                            | power  | mind   | Associated Press / —                        | Readwise `url`; the context sentence becomes a note                                                            |
| `two-hard-problems` ⚑                        | wit    | dev    | — / Talk Python                             | note: "Episode 404 at ~21:00", linking `[[podcasts/talk_python]]`                                              |
| `love-is-like-a-fart` ⚑                      | wit    | fun    | — / —                                       | keep the doubt as a note ("I think I heard this in a twit episode?"); do not assert a source                   |
| `skate-to-the-puck` ⚑                        | craft  | gtd    | Wayne Gretzky / —                           | alternative: mind                                                                                              |
| `thinking-without-writing` ⚑                 | craft  | dev    | Leslie Lamport / —                          | alternative: mind                                                                                              |
| `make-the-iron-hot`                          | craft  | gtd    | W. B. Yeats / —                             | expand `%yeats`                                                                                                |
| `quantity-is-quality`                        | power  | mind   | — / —                                       | Business Insider `url`                                                                                         |
| `questions-without-answers`                  | wisdom | mind   | Richard Feynman / —                         | expand `%feynman`                                                                                              |
| `pobodys-perfect`                            | wit    | fun    | Eleanor / The Good Place                    |                                                                                                                |
| `deck-chairs-on-titanic` ⚑                   | craft  | gtd    | — / TWiT                                    | "titantic" → "Titanic" per `spelling_fixes`; the gloss paragraph and Quora `url` become notes                  |
| `diplomacy-barrel-of-gun`                    | power  | mind   | — / TWiT                                    |                                                                                                                |
| `satisficing`                                | craft  | gtd    | — / The Organized Mind                      | 295-character passage                                                                                          |
| `follow-the-masses` ⚑                        | wit    | fun    | Josh / his whiteboard                       | `by` is "Josh" (see Defaults); alternative: mind                                                               |
| `clever-vs-wise`                             | wisdom | mind   | Albert Einstein / —                         | note: seen via `fortune.nvim`, linking `[[nvim_plugins#^z-250418-0v]]`                                         |
| `dekoi`                                      | wit    | fun    | Josh / his whiteboard                       | `by` is "Josh" (see Defaults)                                                                                  |
| `powerful-habits`                            | craft  | gtd    | — / The One Thing                           | note links `[[old_ref#^one_thing]]`                                                                            |
| `indecision-vs-wrong-decision`               | craft  | gtd    | Tony Soprano / The Sopranos                 | note: "Inspired by: `[[work_ref#^z-250721-0v]]`"                                                               |
| `founders-vs-followers`                      | power  | mind   | — / —                                       | drop the literal "UNKNOWN" (empty `by`); note: "Inspired by: `[[bobdoto_ref#^z-250319-0f]]`"                   |
| `starving-man-eats-from-floor`               | wisdom | mind   | — / TWiT                                    |                                                                                                                |
| `risks-in-barbed-wire` ⚑                     | wisdom | mind   | — / Black-ish                               | alternative: gtd                                                                                               |
| `exercise-discipline-affection` ⚑            | wisdom | love   | — / a YouTube comment                       | "Excercise" per `spelling_fixes`; dog care, and the dogs live under `love`; note links `[[goog#^z-241024-0l]]` |
| `small-minds-great-minds`                    | wisdom | mind   | Blaise Pascal / —                           |                                                                                                                |
| `secret-between-three`                       | power  | mind   | Benjamin Franklin / Poor Richard's Almanack | note: "Via `[[podcasts/ai_daily_brief]]`"                                                                      |
| `wabi-sabi`                                  | wisdom | mind   | — / TWiT                                    | a definition; kept so nothing is lost                                                                          |
| `bitter-batter` ⚑                            | wisdom | mind   | — / TWiT                                    | alternative: fun                                                                                               |
| `woo-hoo-mountain-dew`                       | wit    | family | Nona / —                                    |                                                                                                                |
| `tyranny-dressed-as-safety`                  | power  | mind   | Erik Voorhees / The AI Daily Brief          | x.com `url`; the Beehiiv link and both dates become notes                                                      |
| `dirt-flowers-garden` ⚑                      | wisdom | mind   | Barbara Howard / Abbott Elementary          | note: "played by Sheryl Lee Ralph"; alternative: fun                                                           |
| _(from `funny.md`)_ `moister-than-an-oyster` | wit    | fun    | — / The Studio                              | folded in (see Defaults); note links `[[tv/the_studio]]`                                                       |

Before writing, re-read each entry's exact words from `quote.md`. The table holds
filings, not the text. Do not migrate the 134 `[[quote]]` literature-note markers,
`lit_notes`, or `12qs`.

## Out of scope and follow-ups

- The `home` area (a follow-up task under the default).
- Fixing `bob-cli-11w` (already filed; explicit stems avoid it here).
- A possible `via` field, moving `wabi-sabi` to a future `define` album, and turning
  `mind`'s other children into notebooks.
- No memory or agent-instruction changes: the report proposed none, and nothing in
  memory becomes false. The glossary's Root Album examples (`podcasts`, `question`) stay
  true.
