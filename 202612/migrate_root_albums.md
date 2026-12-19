---
tier: tale
title: Migrate question, podcasts, and choice-field rules on the live Bob vault
goal:
  Convert question and podcasts to root albums with valid records and optional
  sase_blog_zettel rules.
size: medium
expect_commit: false
decisions:
  question_topic_policy:
    ask:
      "Keep topic required with walk_by: topic on question.md, or make topic optional
      with area walk?"
    choices:
      required_topic_walk:
        Require a topic and walk by topic. Only Paperclip is available until another
        topic is defined
      optional_area_walk:
        Allow questions without topics. Prompt for area when needed and walk by area
    default: required_topic_walk
    why:
      Keeps the current topic walk and fills area from every required topic without an
      extra prompt
    answer: required_topic_walk
  ted_radio_hour_area:
    ask: "Which life area should podcasts/ted_radio_hour.md (category: ideas) map to?"
    choices:
      fun:
        "Assign [[fun]] alongside the_pete_and_sebastian_show (dev: 11, gtd: 2, fun: 2)"
      dev: "Assign [[dev]] (dev: 12, gtd: 2, fun: 1)"
      love: "Assign [[love]] (dev: 11, gtd: 2, love: 1, fun: 1)"
    default: fun
    why:
      Groups general-interest ideas listening under leisure (Love › Fun) alongside
      comedy
    answer: fun
  include_sase_blog_zettel:
    ask:
      Also add the three choice-field require rules to sase_blog_zettel.md and close
      bob-cli-111?
    default: true
    why:
      Finishes all of bob-cli-111 in one pass with 0 invalid across all 76 live zettels
    answer: true
proposed_by: bbugyi200.apollo.k2--review
proposed_with: codex/gpt-6.3-astra
decided_by: reviewer
decided_via: tui
create_time: 2026-12-19 12:36:21
status: wip
---

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                                                                             | Why                                                                                |
| ------------ | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| derives-from | [research:202612/choice_field_rules_and_root_albums/choice_field_rules_and_root_albums__final.md][1] | Uses the report's root-album migration mappings and open-question defaults         |
| related      | [bead:bob-cli-111][2]                                                                                | Executes the post-rollout live vault migrations deferred from bob-cli-10v          |
| related      | [plan:202612/choice_field_rules_and_root_albums.md][3]                                               | Follows the post-rollout live vault migration steps from the bob-cli-10v epic plan |

[1]:
  https://github.com/bobs-org/bob-cli--research/blob/HEAD/202612/choice_field_rules_and_root_albums/choice_field_rules_and_root_albums__final.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-111/README.md
[3]:
  https://github.com/bobs-org/bob-cli--plans/blob/main/202612/choice_field_rules_and_root_albums.md

<!-- sase:links:end -->

# Migrate `question`, `podcasts`, and Choice-Field Rules on the Live Bob Vault

## Context & Why This Was Deferred

`plan:202612/choice_field_rules_and_root_albums.md` (implementing `bead:bob-cli-10v`,
derived from
`research:202612/choice_field_rules_and_root_albums/choice_field_rules_and_root_albums__final.md`)
explicitly deferred live vault edits until rollout. The land agent filed
`bead:bob-cli-111` for that work. Older `bob` binaries installed on `apollo`, `athena`,
and `mac` rejected `rules`, `always_sets`, and `values: area` as `album_schema_invalid`,
and `bob-cli` rolls out through the daily release train
(`decisions:bob-cli-releases-ride-a-daily-train`, `decisions:release-bumps-merge-back`).

All three hosts (`athena`, `apollo`, `mac`) now pass
`scripts/dev/bob-host-currency --probe choice-field-rules --probe root-albums --plugin bob-ledger-tools=bob-choice-rules-root-albums-v1`
(verified on `0.10.0+80.gae07da5` with `bob-choice-rules-root-albums-v1`), unblocking
the live vault migrations.

### Why `expect_commit: false`

All file edits in this tale land in Bryan's live Bob vault (`~/bob/`, committed via
`bob` transactions and scoped vault commits pushed through `bob vault-sync`) plus SASE
bead closeout on `bob-cli-111`. No files in the `bob-cli` repository are modified, so
ending without a `bob-cli` commit is the intended outcome.

## Governing Decisions

- `decisions:root-albums-hang-from-vault-root` — `parent: "[[root]]"` is a strict
  biconditional with required scalar `area: { values: area }` (`list: false`, no
  `default:`), resolving strictly to `root.md`, excluding inbox notes, with no stored
  Albums catalog on `root.md`, render-time Area Card `🌳 ROOT` slices, and automatic
  `area` walk when `walk_by` is omitted.
- `decisions:album-choice-field-rules` — single-value `Choices` entries carry
  `rules: { set, require }` and fields carry `always_sets`, materializing `set` values
  into record YAML.
- `decisions:album-fields-carry-descriptions` — every field carries a one-sentence
  description.
- `decisions:album-choices-carry-descriptions` — every choice carries a plain-text
  description.
- `decisions:prose-albums-bind-one-authored-note` and
  `decisions:placement-facts-live-on-the-record` — the optional rules leave the bound
  prose note and all existing beat fields intact.
- `decisions:album-tracks-are-stored-projections` — `bob albums sync` is the sole writer
  for album indexes, owner `[!albums]` catalogs, record walk lines, and stored track
  pages (never hand-edit or hand-delete generated tracks or `dev.md`'s `[!albums]`
  callout).
- `decisions:vault-root-is-path-canonical` and
  `decisions:areas-hang-from-the-vault-root` — `root.md` is untyped, parentless, and
  hosts no `## Albums` catalog.
- `decisions:bob-cli-releases-ride-a-daily-train` and
  `decisions:release-bumps-merge-back` — re-run `bob-host-currency` as a mandatory
  preflight gate before mutating `~/bob/`.

## Live Vault State Verified at Planning Time

1. **`~/bob/question.md` now has 1 live record**. The epic was planned with 0 records.
   - `~/bob/question/legends.md` (`created: 2026-12-18T19:54:10-0500`) has `topic: dev`
     and
     `ask: "how would Paperclip implement something like sase's recently implemented Legends?"`.
     It is a Paperclip question and must be migrated to `topic: paperclip` and
     `area: "[[dev]]"` atomically with the schema change so the old `dev` topic choice
     can be retired cleanly.
   - `~/bob/question/tracks/topic/{body,cash,dev,gtd,ideas,job,love}.md` exist with zero
     external inbound links. `bob albums sync` will prune all 7 and mint
     `~/bob/question/tracks/topic/paperclip.md`.
   - `~/bob/question.base` hardcodes the old 7 area choices in `formulas.topic_label`
     and omits `area`.
2. **`~/bob/podcasts.md` has 15 live records** in `~/bob/podcasts/*.md`. None currently
   have `area:`.
   - The 11 shows tagged `ai`, `python`, `programming` or `tech` map to `dev`. Step 5
     lists each filename.
   - Both `productivity` shows map to `gtd`.
   - The `comedy` show maps to `fun`.
   - The `ideas` show follows `ted_radio_hour_area`.
   - `~/bob/podcasts/tracks/status/{subscribed,to_try,unsubscribed}.md` keep the same
     paths and membership. Bob can reorder the records within these generated pages when
     the walk changes.
   - `~/bob/podcasts.base` omits `area`.
   - `lit/podcasts.md` and `podcast_ref.md` carry a pre-existing
     `album_child_reparent/info` finding (`parent: [[podcasts]]`). Leave both untouched.
3. **`~/bob/dev.md`** currently owns only `podcasts` and `question` in its `## Albums`
   `[!albums]` callout. Once both move to `parent: "[[root]]"`, `bob albums sync` will
   cleanly remove `dev.md`'s empty stored `## Albums` catalog, and `dev.md`'s Area Card
   will paint both as `🌳 ROOT` slices at render time.
4. **`~/bob/sase_blog_zettel.md`** has 76 live records, all passing the three proposed
   choice rules (`newly_invalid: 0` verified via
   `bob albums update sase_blog_zettel -d -f json`). The existing
   `album_prose_placement_missing` info finding for 14 beats does not count as an error
   or warning.
5. **Root conversion requires a scoped vault commit.** `bob albums update` has no
   `parent.set` op and refuses `field.add` with `kind: "area"` on a non-root album
   (`album_area_needs_root`). `bob props show` classifies an album’s `parent` as
   identity. A root parent alone would violate `album_root_needs_area`. Therefore,
   root-album conversion must update `parent: "[[root]]"`, `record.fields.area`, and the
   album's existing records together under `bob_sync.lock`, verify read-only with `bob`,
   commit those exact files, and then run `bob albums sync`.

## Implementation Plan

### Step 1 — Gate and baseline

1. Run the gate before touching the vault. Stop on any failure.

   ```bash
   scripts/dev/bob-host-currency \
     --probe choice-field-rules \
     --probe root-albums \
     --plugin bob-ledger-tools=bob-choice-rules-root-albums-v1
   ```

2. Set `export BOB_DIR="$HOME/bob"` for live work. Confirm this is the intended Git root
   on `master`, with its normal origin and sync settings. Before **any** sync or Bob
   writer, check `git -C "$BOB_DIR" status --porcelain=v1 -uall` for a clean worktree
   and index. Wait for outstanding edits to settle. Sync can stage and commit unrelated
   work via `git add -A` (`src/native/vault_sync.rs`).
3. Run `bob vault-sync` and verify convergence as described below. Save the baseline SHA
   and the contents and membership of the affected paths. Check `bob albums check`,
   `bob areas check`, the targeted `bob records check` calls and
   `bob albums sync -d -f json`. Require zero errors and warnings and no pending
   generated changes. Informational findings are fine. Sync operates vault-wide.
4. Compare the live schemas, both Base definitions, the direct record files and the
   generated tracks with the inventory above. Verify the old topic tracks are Bob-owned
   and have no external links that would break. Inspect any new records, preserve their
   subject and map them only if unambiguous. Update the exact path list, counts, slice
   totals and verification expectations together and rehearse that inventory. If a
   question needs a new topic choice or a mapping is unclear, stop and report the
   decision needed. Never classify it as Paperclip by default.

**Convergence throughout the run.** After each standalone sync, check
`bob vault-sync status --json` immediately. Require a successful cycle with no conflicts
or last error, nonempty `local_sha == remote_sha` matching the current vault HEAD, and a
clean worktree. Verify freshness or retry after lock contention, which can return exit 0
without doing work. For every changed `bob albums update` or `bob albums sync` use
`-f json`, inspect `ok`, `commit.sha`, `sync.pre`, `sync.post` and warnings, and check
convergence. These commands take the lock and pre-sync themselves. A failed post-sync
can leave a successful local commit (`src/native/host_catalog/txn.rs`). Retain the SHA,
resolve any sync issue via `docs/vault-git-sync.md`, then recheck the actual files
before continuing. Never replay or roll back a committed change blindly.

### Step 2 — Isolated rehearsal

Before any migration edits, rehearse Steps 3–5 and Step 6 checks 1–5 in an isolated Bash
subshell. Use the selected decisions and the same procedure for both runs. Insert the
rehearsal operations inside the subshell. The setup alone does not perform them. All
paths below those headings are relative to the active `$BOB_DIR`. Every Bob command
inherits it, every explicit `-b` must match it, and every Git command targets it. Never
run bead actions during rehearsal.

```bash
(
  set -euo pipefail
  tmp=$(mktemp -d)
  trap 'rm -rf -- "$tmp"' EXIT
  export GIT_ALLOW_PROTOCOL=file
  unset GIT_DIR GIT_WORK_TREE GIT_INDEX_FILE GIT_COMMON_DIR
  git clone --bare --local --no-hardlinks --branch master "$BOB_DIR" "$tmp/origin.git"
  git clone --local --branch master "$tmp/origin.git" "$tmp/vault"
  export BOB_DIR="$tmp/vault" BOB_VAULT_SYNC_LOCK_FILE="$tmp/sync.lock"
  export BOB_VAULT_SYNC_STATE_FILE="$tmp/vault-sync.json" BOB_VAULT_SYNC_NOTIFY=0
  export XDG_STATE_HOME="$tmp/state" XDG_CACHE_HOME="$tmp/cache"
  export BOB_REF_JOBS_KICK=off BOB_GMAIL_KICK=off
  test "$(git -C "$BOB_DIR" rev-parse --show-toplevel)" = "$BOB_DIR"
  test "$(git -C "$BOB_DIR" remote get-url --all origin)" = "$tmp/origin.git"
  test "$(git -C "$BOB_DIR" remote get-url --push --all origin)" = "$tmp/origin.git"
  start=$(git -C "$BOB_DIR" rev-parse HEAD)
  # Run the rehearsal and assertions HERE, before the subshell exits.
  git -C "$BOB_DIR" diff --stat "$start" HEAD
  git -C "$BOB_DIR" diff "$start" HEAD
)
```

Confirm the starting SHA matches Step 1, and both Base files and all inputs are present.
Inspect the full committed diff against the starting SHA, including generated files, and
verify that the private remote converges. A bare `git diff` after the commits would miss
them. Proceed live only after the full rehearsal succeeds. Reconfirm the live vault path
and normal sync settings outside the subshell. Recheck inputs after each pre-sync and
under each lock. If relevant contents or membership drift from the rehearsed state,
rebaseline and rehearse the remaining work before editing.

### Shared procedure for Steps 4 and 5

Use one guarded operation per album, following these rules in both environments.

1. Sync and verify convergence. Take `flock -x` on the nonempty
   `BOB_VAULT_SYNC_LOCK_FILE` override, otherwise `bob_sync.lock` under the existing
   `XDG_RUNTIME_DIR` directory or `/tmp` (`src/native/ob.rs`). Keep the same lock
   through validation, commit or rollback. Run only read-only Bob commands inside it,
   including `bob albums sync -d`. Real sync and update commands would contend for the
   lock.
2. Check cleanliness again. Save HEAD, exact original bytes and intended replacement
   bytes for each tracked regular file in the reviewed path list. Keep backups outside
   the vault. Prepare all replacements first, compare originals immediately before
   replacing, and use atomic per-file writes. Preserve unrelated bytes. Parse the edited
   Markdown frontmatter and the edited Base YAML, verifying formulas, view grouping and
   column order. Bob’s Markdown checks do not validate Bases.
3. Before committing, run `bob albums check -f json`,
   `bob records check <album> -f json` and `bob albums sync -d -f json`. Require success
   and zero errors. **Only before projection sync**, allow the following warnings for
   the paths and changes confirmed by the dry run. Reject damage, hand edits, held
   projections, other warnings and unrelated diffs.

   | Conversion | Allowed stale projections                                                          |
   | ---------- | ---------------------------------------------------------------------------------- |
   | Both       | `album_catalog_stale` on `dev.md` and `album_tracks_stale` on the converting album |
   | Question   | `album_index_stale` on `question.md`                                               |
   | Podcasts   | `album_walk_stale` and `record_walk_stale` for podcasts                            |

4. Confirm HEAD and the intended bytes still match, with no extra changes. Set `subject`
   to the step’s commit subject and commit the exact vault-relative paths using
   `git -C "$BOB_DIR" commit --only -m "$subject" -- "${paths[@]}"`. Verify the
   resulting commit paths and diff, and record its SHA. Never rely on a shell glob after
   `git -C`, since the shell expands it in the caller’s directory.
5. Arrange cleanup before the first write. On a write, validation or commit failure or a
   caught interruption, check HEAD before restoring. If no commit landed, restore only
   files this run changed whose current bytes still match its replacements, then verify
   restoration while locked. Preserve concurrent edits and backups on any mismatch. If
   HEAD moved, inspect the commit even if Git reported failure. Stop on any ambiguity.
   Never check out a whole directory or reset the vault.
6. After a successful commit release the lock, run `bob vault-sync`, verify convergence
   and the committed content, then preview `bob albums sync -d -f json` again. Compare
   against the expected changes below. If another writer already synced some
   projections, verify those bytes. Apply only the remaining expected work via
   `bob albums sync -f json`. Verify the actual changes and sync result, then require
   clean album and targeted record checks and an empty second preview. After a partial
   run, resume from verified commits and complete any outstanding projection sync before
   moving on.

### Step 3 — Migration A for `sase_blog_zettel.md` choice rules

> [!decision] include_sase_blog_zettel Read the current `schema_fingerprint` of
> `sase_blog_zettel` from `bob albums list -f json`. Substitute it for `expect` and pass
> the same envelope on stdin to `bob albums update sase_blog_zettel -d -f json -i -` and
> then `bob albums update sase_blog_zettel -f json -i -`. Apply only after the preview
> shows `ok: true`, zero `newly_invalid` in all three `per_op` entries and only the
> intended rules diff in `sase_blog_zettel.md`.
>
> ```json
> {
>   "schema_version": 1,
>   "expect": "<live schema_fingerprint>",
>   "ops": [
>     {
>       "op": "choice.set",
>       "field": "status",
>       "value": "to_write",
>       "set": { "rules": { "require": ["role"] } }
>     },
>     {
>       "op": "choice.set",
>       "field": "status",
>       "value": "placed",
>       "set": { "rules": { "require": ["role", "placement"] } }
>     },
>     {
>       "op": "choice.set",
>       "field": "role",
>       "value": "fold",
>       "set": { "rules": { "require": ["placement"] } }
>     }
>   ]
> }
> ```
>
> Record the returned vault commit SHA and verify `bob records check sase_blog_zettel`
> reports 0 errors and 0 warnings across all 76 live zettels.

> [!decision] include_sase_blog_zettel = no Skip `sase_blog_zettel.md` completely and
> proceed directly to Step 4.

### Step 4 — Migration B for `question`

Use the shared procedure with `paths=(question.md question/legends.md question.base)`
and subject `albums: migrate question to root album`.

- Edit `question.md` frontmatter and preserve the body and unrelated keys verbatim.
  - Change `parent: "[[dev]]"` to `parent: "[[root]]"`.
  - Replace `record.fields.topic` with the following fields.
    - `label: Topic`
    - `description: The specific subject, interview, or project this question is about, which determines its area.`
    - `always_sets: [area]`
    - `values:` containing only `paperclip`.
      ```yaml
      paperclip:
        label: 📎 Paperclip
        description:
          Questions for or about Paperclip (interview prep, architecture, and comparison
          with SASE).
        rules:
          set:
            area: "[[dev]]"
      ```
  - Add the required scalar `area` field right after `topic`.
    ```yaml
    area:
      label: Area
      description: The life area this question belongs to.
      values: area
      required: true
    ```
  - Keep `ask`, `answer`, and `index_facets: [ask, answer]` unchanged.

  > [!decision] question_topic_policy = required_topic_walk Keep `required: true` on
  > `record.fields.topic` and keep top-level `walk_by: topic`.

  > [!decision] question_topic_policy = optional_area_walk Omit `required: true` on
  > `record.fields.topic` (making `topic` optional while retaining
  > `always_sets: [area]`) and remove top-level `walk_by: topic` so the root album's
  > automatic `area` walk activates (`walk_by_origin: "root_default"`).

- Edit `question/legends.md` frontmatter and preserve title, ask, created, and body
  verbatim.
  - Change `topic: dev` to `topic: paperclip` and add `area: "[[dev]]"` right after
    `topic: paperclip`.
- Update `question.base` and retain unrelated filters and sorting.
  - Replace the stale 7-area `formulas.topic_label` with
    `if(topic == "paperclip", "📎 Paperclip", if(topic, topic, "—"))`.
  - Add `note.area:` (`displayName: Area`) under `properties:` and include `area` in
    every view's `order:` list.
  - Under `question_topic_policy = required_topic_walk`, keep
    `groupBy: { property: formula.topic_label, direction: ASC }`.
  - Under `question_topic_policy = optional_area_walk`, switch `groupBy:` to
    `{ property: area, direction: ASC }` and add `formula.topic_label` to each view's
    `order:` list so both area and topic remain visible.

Expect Bob to update the `question.md` records index to 📎 Paperclip, drop the question
row from `dev.md`, delete exactly the seven obsolete Bob-written topic tracks listed
above and create `question/tracks/topic/paperclip.md`.

### Step 5 — Migration C for `podcasts`

Use the shared procedure with subject
`albums: migrate podcasts to root album and backfill areas`. Build the Bash `paths`
array from `podcasts.md`, `podcasts.base` and the 15 explicit `podcasts/<filename>`
paths below. Exclude the tracks directory from this manual commit.

- Edit `podcasts.md` frontmatter. Preserve `status`, `category`, `url`, `legacy`, body
  prose, and `## Notes` verbatim. Leave `walk_by` absent to activate the automatic area
  walk.
  - Change `parent: "[[dev]]"` to `parent: "[[root]]"`.
  - Add the required scalar `area` field immediately after `status`.
    ```yaml
    area:
      label: Area
      description: The life area this podcast belongs to.
      values: area
      required: true
    ```
- Backfill `area:` immediately after `status:` in the YAML frontmatter of all 15
  `podcasts/*.md` records. Preserve every other frontmatter line, `zorg_id`, `source_*`,
  walk line, and body byte-for-byte during this step.
  - `"[[dev]]"` (11): `ai_daily_brief.md`, `corepy.md`, `java_pub_house.md`,
    `practical_ai.md`, `programming_throwdown.md`, `python_bytes.md`, `talk_python.md`,
    `techmeme.md`, `the_changelog.md`, `the_stackoverflow_podcast.md`, `twit.md`
  - `"[[gtd]]"` (2): `gtd_podcast.md`, `productivity_cast.md`
  - `"[[fun]]"` (1): `the_pete_and_sebastian_show.md`
  - `ted_radio_hour.md`:
    - `ted_radio_hour_area = fun`: `area: "[[fun]]"`
    - `ted_radio_hour_area = dev`: `area: "[[dev]]"`
    - `ted_radio_hour_area = love`: `area: "[[love]]"`
- Update `podcasts.base` to display each show’s area.
  - Add `note.area:` (`displayName: Area`) under `properties:`.
  - Add `area` to `order:` in all four views (`🎧 Subscribed`, `🎙️ All Podcasts`,
    `🚫 Unsubscribed`, `🕐 Recently Added`) while keeping existing `filters`, `groupBy`,
    `sort`, and `summaries` intact.

Expect Bob to remove the empty stored `## Albums` catalog from `dev.md` and update only
changed walk lines. Check the entire 15-record order against the area outline (Dev → GTD
→ Love if selected → Fun, with titles ordered within areas). A sample using the current
record titles yielded 13 walk changes for Fun or Love and 10 for Dev. Allow Bob to
reorder the subscribed and unsubscribed status pages, preserving membership and the
empty to-try page. No new area tracks or edits to `root.md` are expected.

### Step 6 — Verification and closeout

1. **Require exit 0, zero errors and zero warnings after sync.**
   - `bob albums sync -d` reports `album indexes, catalogs, and tracks are current` (0
     changes).
   - `bob albums check` reports 0 errors and 0 warnings across all 9 albums.
   - `bob records check question`, `bob records check podcasts`, and (if
     `include_sase_blog_zettel = yes`) `bob records check sase_blog_zettel` each report
     0 errors and 0 warnings.
   - `bob areas check` reports `areas match the contract`.
2. **Check the following fields in `bob albums list -f json`.** Compare only the named
   slice fields. Require `walk.state: "current"` and `sum(slice.count) == records` for
   both albums.
   - `question`: `root_album: true`, `parent: "root"`, `parent_kind: "root"`,
     `needs_area: 0`, `records: 1`,
     `slices: [{ area_stem: "dev", count: 1, first_record_path: "question/legends.md" }]`,
     and `walk_by_effective` / `walk_by_origin` matching `question_topic_policy`
     (`"topic"` / `"authored"` vs `"area"` / `"root_default"`).
   - `podcasts`: `root_album: true`, `parent: "root"`, `parent_kind: "root"`,
     `walk_by: null`, `walk_by_effective: "area"`, `walk_by_origin: "root_default"`,
     `needs_area: 0`, `records: 15`, and `slices` totals matching `ted_radio_hour_area`
     (`dev: 11, gtd: 2, fun: 2` for `fun`, `dev: 12, gtd: 2, fun: 1` for `dev`, or
     `dev: 11, gtd: 2, love: 1, fun: 1` for `love`).
3. **Verify the generated files and catalogs.**
   - `question/tracks/topic/paperclip.md` exists and lists `Legends`. Verify removal of
     all seven old topic tracks listed in the inventory.
   - The status tracks at `podcasts/tracks/status/{subscribed,to_try,unsubscribed}.md`
     have the same membership and report current. `podcasts/tracks/area/` does not
     exist.
   - `dev.md` has no stored `## Albums` catalog. Verify `root.md` is unchanged.
4. **Test capture without creating records.** Pass actual line breaks and give
   `capture-complete` the required cursor byte offset. The examples are ASCII, so Bash
   string length equals byte length.

   ```bash
   bob capture-parse -f json -- $'Test q @question/\n- topic:: paperclip\n- ask:: Test question?'
   draft='Test q @question/'
   bob capture-complete -n -c "${#draft}" -f json -- "$draft"
   draft=$'Test show @podcasts/\n- status:: subscribed'
   bob capture-complete -n -c "${#draft}" -f json -- "$draft"
   ```

   - Require `ok: true`, `record.missing: []` and an `area` entry in `record.fields`
     with `source: "rule"`, `rule_by.choice: "paperclip"` and `value: "[[dev]]"`.
   - For required topics, check that the first completion offers `paperclip` with a
     `rule_effects` entry setting `area` to `[[dev]]`. For optional topics, it should
     offer live non-inbox areas. Podcast completion must offer live non-inbox areas in
     either case.
   - If the zettel rules are included,
     `bob capture-parse -f json -- $'Test beat @sase_blog_zettel/\n- status:: to_write\n- claim:: Test claim.\n- section:: intro'`
     must report `record.missing: ["role"]`.

5. **Verify final convergence.** Run `bob vault-sync` with the Step 1 safeguards. Verify
   the migration commits are in the synced history, the target files match the reviewed
   result and the worktree is clean. Repeat checks 1–4 if sync changed any relevant
   inputs.
6. **Update the SASE task only after live verification.** Read
   `sase bead read bob-cli-111 -r "Verify migration scope before closeout"`. Leave
   Bryan’s vault tasks alone. Record only live SHAs. If anything failed or remains
   uncertain, leave the task open and note the outstanding work.

   > [!decision] include_sase_blog_zettel Once all three migrations pass, run
   > `sase bead close bob-cli-111 --note "<host checks, vault SHAs for all migrations and generated changes, verification summary>"`.

   > [!decision] include_sase_blog_zettel = no Run
   > `sase bead note bob-cli-111 "<question and podcasts migration and sync SHAs, verification summary, sase_blog_zettel rules still pending>"`
   > and leave the task open.
