---
tier: epic
title: "Universal note snapshots: one archive-first engine for every note Bob prints"
goal: "`gs` (or `bob snapshots keep`) on any eligible note (prose, album, track, record,
  project, area, notebook, or ordinary note) keeps the exact bytes of everything its
  print reads before printing a reading copy from those bytes. Every eligible card shows
  that history in one Snapshots cabinet, and an album keeps one history for its album,
  track, and record prints.

  "
decisions:
  eligible_kinds:
    ask: Which note kinds should get snapshots in this epic?
    choices:
      all_eight:
        Prose, album family, project, area, notebook, ordinary notes; meta and dated
        kinds refused
      printed_kinds:
        Only kinds with dedicated editions; notebooks and ordinary notes refuse for now
    default: all_eight
    why:
      One engine makes notebooks and ordinary notes nearly free; the narrow cut saves
      little work
    answer: all_eight
  ref_create_keeps:
    ask:
      Should every eligible `bob ref create` keep a version before it prints, as prose
      does today?
    default: true
    why:
      16 of 19 real prints were non-prose terminal prints; explicit-only gives them no
      history
    answer: true
  cabinet_rank:
    ask: Where should the Snapshots cabinet sit in each card's stack?
    choices:
      top:
        First in every stack; no existing -N key moves; the Prose card's order changes
        once
      prose_slot:
        At today's rank 58; cabinets above it renumber when a note's history appears
    default: top
    why:
      Cabinets number bottom-up, so only the top slot never moves a key Bryan already
      uses
    answer: top
  memory_glossary_cabinet:
    ask:
      Update the Cabinet glossary term for a Snapshots cabinet on every eligible card?
    memory:
      - glossary:cabinet
    corrects: The Snapshots cabinet lists the note's [[prose-snapshot]]s newest first
    default: true
    answer: true
  memory_snapshot_decisions:
    ask:
      Add decision records for note snapshots (an album is one subject) and the
      cabinet's placement?
    memory:
      - decisions
    default: false
    answer: true
phases:
  - id: git_root_guard
    title: Vault Git writes never escape to an enclosing repository
    depends_on: []
    size: medium
    description: "git_root_guard: implement and close bead bob-cli-yx. Require the
      canonical vault root to equal the Git top level before any vault commit, sync, or
      inline-intake Git operation, and treat a nested non-root vault as local-only.

      "
  - id: snapshot_store
    title: Shared write-once version store with a legacy prose union reader
    depends_on: []
    size: medium
    description: "snapshot_store: extract publish, lock, verify, damage, doctor, and
      Git-rule code from prose/snapshots.rs into one store module. Add the
      `.bob/snapshots/<route>.snap/` layout and manifest v2, and read legacy prose
      versions through one union reader. Prose output stays byte-identical.

      "
  - id: queued_names
    title: A second same-day print never silently replaces a queued PDF
    depends_on:
      - git_root_guard
    size: medium
    description: "queued_names: implement and close bead bob-cli-y5 using the report's
      choice. Snapshot prints reserve the next __vN name under the intake allocator
      lock, and an explicit `ref create -f` replacement says so in its output.

      "
  - id: source_sets
    title: Source-set capture and kept-source rendering for single-note subjects
    depends_on: []
    size: medium
    description: "source_sets: tag SourceStore reads as content or lookup. Capture a
      note's source set (the note plus its one-level embeds, with attachments recorded
      by digest) with a two-read stability rule. Seed a store from kept files only, and
      add the post-render digest check.

      "
  - id: album_bundle
    title: Kept-universe album loader and album-family subjects
    depends_on:
      - source_sets
    size: medium
    description: "album_bundle: split load_album_edition into live discovery and pure
      assembly from an AlbumBundle, keep the album note plus every member under the
      existing composite digest, and resolve track and record gestures to the album
      subject plus a print target with a per-target content set.

      "
  - id: snapshot_history
    title: Eligibility, derived history, and the read-only bob snapshots commands
    depends_on:
      - snapshot_store
      - album_bundle
    size: medium
    description: "snapshot_history: add eligibility with teaching refusals and derived
      per-subject history (versions, reading copies joined by digest and target,
      text-not-kept rows, kind measures, per-target change). Add `bob snapshots`,
      `list`, `show`, and `check` with the snapshots_v1 JSON, plus docs/snapshots.md.

      "
  - id: reading_copy
    title: Reading copies printed from any kept version, deduplicated per target
    depends_on:
      - snapshot_history
    size: medium
    description: "reading_copy: generalize create_prose_reading_copy to print any
      (version, target, options) from the kept universe through existing intake with the
      post-render check. Record print options in the source catalog and deduplicate on
      (version, target, options).

      "
  - id: keep_command
    title: bob snapshots keep
    depends_on:
      - git_root_guard
      - queued_names
      - reading_copy
    size: medium
    description: "keep_command: add `bob snapshots keep NOTE` with preview, -w, and the
      prose-snapshot option set plus -C and -U. It freezes, publishes, emits
      version_kept, commits through the guarded VaultGit, prints, returns the
      snapshot_write_v1 JSON with 0/1/2 exits, and ships the release-gating reliability
      tests.

      "
  - id: ref_create_keeps
    title: bob ref create keeps a version first for every eligible kind
    depends_on:
      - keep_command
    size: small
    description: "ref_create_keeps: add the two vault Git rules for the new store. Per
      the ref_create_keeps decision, extend the prose keep-first hook in create.rs to
      every eligible kind, keeping exactly the source set the projection read; -o, -M,
      and -q are exempt.

      "
  - id: snapshot_diff
    title: Kind-aware bob snapshots diff
    depends_on:
      - snapshot_history
    size: medium
    description: "snapshot_diff: add `bob snapshots diff NOTE [FROM] [TO]`, using the
      prose engine for prose, a word diff for single-file notes, a labelled text diff
      for projects/areas, and a record-level diff for the album family. Track or record
      NOTE filters to its target. snapshot_diff_v1 JSON.

      "
  - id: snapshot_recover
    title: Exact-match vault-Git backfill with bob snapshots recover
    depends_on:
      - git_root_guard
      - snapshot_history
    size: medium
    description: "snapshot_recover: add `bob snapshots recover NOTE [-w]`, which keeps
      the text of text-not-kept reading copies only from exact per-file vault-Git
      matches. Albums use the per-member SHA list each reading's ref-sources source.md
      records, and a miss is never guessed.

      "
  - id: snapshot_service
    title: Shared SnapshotService in bob-ledger-tools
    depends_on:
      - keep_command
    size: medium
    description: "snapshot_service: move the write service out of bob-articles into a
      shared SnapshotService fed by one cached background `bob snapshots list -f json`,
      with capability gating, refresh triggers, album pre-flush, and zero spawns from
      paint.

      "
  - id: snapshot_sheet
    title: Universal gs and the species-aware Snapshot sheet
    depends_on:
      - snapshot_service
    size: medium
    description: "snapshot_sheet: gs and the open-prose-snapshot command work on every
      eligible note. The sheet gets Keeps/Version/Prints/Task/Label/Options rows and
      refused kinds get a teaching notice. bob-project-tasks' two commands route into
      the sheet, and Command Mode is retitled.

      "
  - id: snapshots_cabinet
    title: Snapshots cabinet on every eligible card
    depends_on:
      - snapshot_service
    size: medium
    description: "snapshots_cabinet: mount the derived cabinet on Prose, Album, Track,
      Record, Project, Area, and Notebook cards at the decided rank. Kind-native census
      and rows, per-target reading chips, the abandoned chip fix, and track/record cards
      showing the album history filtered to their target.

      "
  - id: version_sheet
    title: Contents-first version sheet and the Ref Card Printed-from strip
    depends_on:
      - snapshots_cabinet
      - snapshot_diff
    size: medium
    description: 'version_sheet: generalize the prose version sheet (Contents-first for
      the album family, a frozen outline plus labelled diff for projects/areas, inert
      rendering of kept bytes) and add the Ref Card "Printed from" strip.

      '
  - id: finish
    title: Docs, live recovery, live acceptance, and memory
    depends_on:
      - ref_create_keeps
      - snapshot_recover
      - snapshot_sheet
      - version_sheet
    size: medium
    description:
      "finish: complete docs and the vocabulary pass, run `bob snapshots recover` on the
      live blog album, tracks, and project, run the live acceptance loop and a
      second-host sync check, record budgets, and apply the memory decisions as
      answered."
proposed_by: bbugyi200.athena.research.6v.plan
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-15 10:32:44
status: wip
---

- **PROMPT:**
  [prompts/202612/universal_note_snapshots.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/universal_note_snapshots.md)

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                                                    | Why                                                                                                                          |
| ------------ | --------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| derives-from | research:202612/universal_note_snapshots/universal_note_snapshots__final.md | The consolidated swarm report whose BUILD verdict, requirement adjustments, design, and open questions this epic implements. |

<!-- sase:links:end -->

# Universal note snapshots: one archive-first engine for every note Bob prints

## Goal

Bryan's task `~/bob/bob.md#^all-notes-support-snapshots` asks to "add support for
snapshots to ALL bob note types", building on the prose snapshots that shipped Dec 13–14
(epic `bob-cli-xt`). The demand is real and is not mostly prose. Of the 19 real reading
copies of vault notes in `~/bob/ref/notes/`, **16 are not prose**: 7 album tracks, 4
albums, 4 projects and 1 ref note. Their ~138 Highlights comments were written against
text that was never kept. The 73-comment `sase_blog_zettel_261208` album edition makes
the case most strongly.

After this epic, `gs` on the **Close** track page of `sase_blog_zettel` opens this
(illustrative):

```text
╭───────────────────────────────────────────────────────────────╮
│ ◧ SNAPSHOT · TRACK                                            │
│ Close  ·  sase_blog_zettel › Section                          │
│                                                               │
│ Keeps    the whole album · 76 records                         │
│ Version  v7 · 2 new · 5 edited since v6, 3h ago               │
│ Prints   Close · 9 records (unchanged since v6)               │
│ Task     goes to  sase_blog_v1_draft                [change]  │
│ Label    [ …                                               ]  │
│ Options  ☐ Show 31 hidden notes                               │
│                                                               │
│  ↵   Keep v7 · Close is already printed from v6               │
│  ⇧↵  Markdown only · keeps the album, no PDF, no task         │
│                                                               │
│  ◔ v6's Close copy is still unread.                           │
╰───────────────────────────────────────────────────────────────╯
```

The album card then carries one history for the whole album family, and the Close card
shows the same history filtered to its own prints:

```text
Album card
▾ ◧ Snapshots                                       v7 · just now · 2 new · 5 edited
   v7   Dec 15 · 09:40   before the Close rewrite   76 records  +2 ✎5    md only
   v6   Dec 14 · 21:02                              74 records  ✎3       Close ✓ 31 notes
   v5   Dec 08 · 18:20   text not kept                                   Album ✓ 73 notes
   ＋ Snapshot

Close track card
▾ ◧ Snapshots · album history                        Close unchanged since v6
   v6   Dec 14 · 21:02   9 records   ✓ 31 notes
```

The terminal path reads the same way:

```text
$ bob snapshots keep sase_blog_zettel/tracks/section/close -w
kept     v7   sase_blog_zettel · 76 records · 2 new · 5 edited since v6
prints   Close · 9 records · unchanged since v6
reading  exists  ref/notes/sase_blog_zettel_section_close_261214.md   (-a prints another)
sync     committed
```

This plan implements
`research:202612/universal_note_snapshots/universal_note_snapshots__final.md`, whose
verdict is **build**. The swarm wrote that report after this request was made, so Bryan
has not reviewed it.

## Is this a good idea?

**Yes, with one reframe.** All five researchers said build. All five also rejected the
literal "ALL note types" reading, which would mean one implementation per type. The plan
instead builds **one rule**: _every reading copy of a vault note is printed from a kept
version, and a version keeps the exact bytes of everything that print reads._ A note's
kind then decides only presentation details: the unit a version is measured in, and how
two versions are compared. Prose snapshots already proved the core: keep the bytes
first, print from them, and derive the history. This epic generalizes that mechanism. It
does not clone it per type.

## What changes from the task as written

| The task asked for                          | This epic builds                                                                                                                                                                                                                                                               | Why                                                                                                                                                                                               |
| ------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| "ALL bob note types"                        | **Eligible**: prose, album, track, record, project (including terminal), area, notebook, ordinary untyped note. **Refused with a teaching notice**: reference notes, daily/period notes, `bank.md` and bank months, `root.md`, mail notes. Excluded directories are not notes. | One engine makes notebooks and ordinary notes nearly free. The single ref-note print was a footgun (a 1 KB PDF of its own reading task, abandoned at once). Dailies are already dated records.    |
| One snapshot per note file (implied)        | **An album is one subject.** `gs` on the album, a track page, or a record keeps the album note plus every member record under the existing `bob-album-edition-v1` digest. Album, track, and record reading copies are print targets of that one version.                       | bob already hashes the whole album for all three print routes (`album_projection.rs:896`). The track page is bob's output, not Bryan's writing (`decisions:album-tracks-are-stored-projections`). |
| Keep the note file (implied)                | **Keep the source set**: the note plus the notes it embeds, or the whole album bundle. Images and attachments are recorded by digest, not copied.                                                                                                                              | A print must be provably made from what was kept, and a retry must reprint the kept edition.                                                                                                      |
| "Runs `bob ref create` … and stores a copy" | **Archive first**: freeze, publish write-once, then print from the frozen bytes. Every eligible `ref create` also keeps a version first (see `ref_create_keeps`). `-o` exports skip the archive.                                                                               | All 16 non-prose prints came from the terminal.                                                                                                                                                   |
| Nothing said about the CLI                  | A new top-level group, **`bob snapshots`**. `bob prose snapshot`, `bob prose snapshots`, and `bob prose diff` stay with byte-identical contracts.                                                                                                                              | `cli_rules.md` wants a plural noun with a stated membership rule: "a note's kept versions and their reading copies".                                                                              |
| `=s` (the cancelled `^equals-key-group`)    | **Not revived. `gs` becomes universal.** The schema editors get no Snapshot row; the Prose `=` row stays.                                                                                                                                                                      | `=` is the species editor (`decisions:card-editors-cover-authored-type-fields`).                                                                                                                  |
| Nothing said about the default              | **Enter = Snapshot + reading task everywhere. Shift+Enter = Markdown only.** Unchanged text keeps nothing, and the sheet names the existing version.                                                                                                                           | One gesture everywhere. The duplicate guard would have caught both observed double-prints.                                                                                                        |
| _(added)_                                   | **Vocabulary**: a _snapshot_ or _version_ is the kept bytes. A _reading copy_ is the PDF, reference note, and task printed from one.                                                                                                                                           | `docs/highlights-create.md` uses "snapshot" for the PDF today.                                                                                                                                    |
| _(added)_                                   | **The Snapshots cabinet** mounts only when history exists, at the decided rank (`cabinet_rank`). Existing `ref/notes/` editions join on day one as `text not kept`.                                                                                                            | Cabinets number bottom-up (verified below).                                                                                                                                                       |
| _(added)_                                   | **`bob snapshots recover`**: vault-Git backfill from exact per-file matches only.                                                                                                                                                                                              | Two independent experiments recovered 15 of 16 historical states exactly.                                                                                                                         |
| _(left out)_                                | Restore in place, autosnapshots, pruning, references without a task, mobile writes, daily/period snapshots.                                                                                                                                                                    | Same reasons as `decisions:prose-snapshots-are-archive-first`. Git stays the autosave.                                                                                                            |

## Where the code corrects or sharpens the report

I checked the report's load-bearing claims against bob-cli and bob-plugins. Where the
code disagrees, the plan follows the code.

1. **PROJECT and AREA kickers already exist.** The report's polish item "PROJECT/AREA
   PDF kickers replace the lying `NOTE` kicker" is already done:
   `note_snapshot/transclusion.rs:1309-1316` sets `AREA`/`PROJECT` (with the parent
   crumb) on those editions. Only the generic fallback in `note_snapshot/plan.rs:464`
   says `NOTE`. The phase is dropped, and `finish` confirms it with a real print.
2. **A bare `bob snapshots` cannot take NOTE.** `cli_rules.md` lets a bare group default
   only to a flag-only, read-only member. A positional NOTE would also make a note named
   `keep` ambiguous, the same trap `bob prose diff` was moved out to avoid. So bare
   `bob snapshots` lists every subject, and one note's history is
   `bob snapshots list NOTE`.
3. **A per-reading `projected.md` already exists.** Open question 13 asked to persist
   the projected Markdown of each reading. The reference source store already keeps it
   write-once for every filed reading: `persist_snapshot_store` in `create.rs` writes
   `.bob/ref-sources/.../source.md`
   (`decisions:reference-sources-are-preserved-write-once`). Writing another copy into a
   version folder would break the version's immutability, because the folder is
   published before printing. Retries reproject from kept bytes, and the post-render
   check proves the inputs match.
4. **The album loader walks the live vault, so the kept-universe loader is required.**
   `load_album_edition` (`note_snapshot/album.rs:302`) starts with
   `AlbumRegistry::discover_read_only(bob_dir)`. A record added between keep and print,
   or a retry days later, would therefore change the print. A prose album's story order
   may also read its bound prose note (`decisions:prose-albums-bind-one-authored-note`),
   which may not be in `AlbumEdition.sources`. `album_bundle` checks this and keeps any
   such file.
5. **Embeds are one level deep, and their bytes are kept.** `transclusion.rs` follows
   only one level and leaves nested requests as links. The report says embeds are
   "recorded by digest". This plan keeps their bytes too (role `embed`), so a retry
   reprints them exactly. The version digest stays the note's own SHA-256, as
   `source_note_sha256` records it today, so every existing reading copy still joins.
   "Unchanged" compares the whole file list, not just the digest.
6. **Cabinet numbering confirmed, with one nuance.** `propertyCardCabinetNumbering`
   sorts cabinets by ascending rank and gives `numbered.length - index` over the last
   nine cabinets above Properties. Adding a cabinet therefore renumbers every cabinet
   ranked above it. A top-ranked cabinet moves nothing. On a card with nine or more
   numbered cabinets it gets no number, but no card has that many today.
7. **The Git-root incident is in this repo's own history.** Commits `a032cfc58`,
   `8413d9dfa` and `4cbe063ff` are fixture-vault writes that escaped into bob-cli, and
   `d4a81cb47` reverted them (`bob-cli-yx`). This epic adds vault commits for every
   eligible kind, so the guard lands before any phase that commits.
8. **The save-gap helper exists.** `src/native/saved_note.rs` waits out Obsidian's
   transient empty file (`bob-cli-y4`). Every source-set read goes through it.
9. **`-C` and `-U` spellings.** `bob ref create` spells them `--closed` and
   `--show-hidden`, and `keep` mirrors them.

## Governing decisions

- `decisions:prose-snapshots-are-archive-first`: extended, not edited. Archive first,
  write-once, history derived on read, no stored catalog, nothing written into the note.
- `decisions:prose-notes-are-owned-prose`: a snapshot never adopts a note as prose.
- `decisions:reference-sources-are-preserved-write-once`: the per-reading projected
  Markdown store stays the print input record. It is not the archive.
- `decisions:references-are-ingested-at-birth` and
  `decisions:reference-parent-is-projected-eagerly`: a reading copy is filed through
  existing intake with a task and a parent, or it is not made at all.
- `decisions:reference-ids-follow-file-stems`,
  `decisions:reference-renames-keep-identity` and `decisions:ref-rename-keeps-identity`:
  reference names and rename rules are untouched.
- `decisions:album-tracks-are-stored-projections`: `bob albums sync` stays the only
  track writer. Track pages are never part of a source set.
- `decisions:album-subtracks-nest-by-choice-parent`: track scope comes from the
  edition's own track model.
- `decisions:prose-albums-bind-one-authored-note`: see correction 4.
- `decisions:cabinets-absorb-catalogs-at-render-time`: the cabinet is derived, hides
  nothing, and never spawns bob from paint.
- `decisions:card-editors-cover-authored-type-fields`: no snapshot rows in the schema
  editors.
- `decisions:q-and-ctrl-bracket-mirror-esc`: every sheet closes with Esc, `q`, and
  Ctrl+`[`. In the label field, `q` types a letter.
- `decisions:open-pdf-writes-are-coordinated`: PDFs are written only by existing intake.
- `decisions:code-copy-reads-render-time-catalog`: never reconstruct a source from a
  rendered copy.
- `decisions:tree-notes-walk-sibling-rings`: kept copies stay out of every walk, because
  `.bob/` is a dot-directory.
- `decisions:vault-root-is-path-canonical` and
  `decisions:bank-hub-is-path-canonical-never-area`: `root.md` and `bank.md` are refused
  by path, never by guessing.
- `decisions:mac-capture-is-a-thin-client`: Bob Mac Capture needs no change.
- `decisions:bob-cli-releases-ride-a-daily-train` and
  `decisions:release-bumps-merge-back`: every change is additive, so no `!`. Never edit
  the `Cargo.toml` version or `CHANGELOG.md`.
- `decisions:decision-rules-are-read-at-planning-time`: this list is the result.

## The contract

### Subject, version, reading copy

- **Subject**: the note that owns a history. For the album family it is the album,
  whichever page the gesture starts on. For every other kind it is the note itself.
- **Version**: the exact bytes of the subject's source set under one digest. The digest
  is the plain SHA-256 of the note for single-note subjects, which keeps every existing
  prose version and reading-copy join valid. The album family uses the existing
  `bob-album-edition-v1` composite. A version is published write-once, verified by
  reading it back, and never repaired from live files.
- **Reading copy**: an ordinary Highlights reference printed from one version. It joins
  that version by the `(source_note_sha256, source_note)` its reference catalog already
  records, where `source_note` names the **print target** (the album, a track page, or a
  record). The duplicate key is **(version, target, print options)**. Printing Close
  after the album at the same version is not a duplicate. Printing Close again at the
  same version needs `-a`.
- **The display rule the album model needs**: a track or record surface computes
  "changed since" from the **per-file digests of its target's content set**: the album
  note plus the members in the target's scope. It never uses the album-wide digest
  alone. Editing an unrelated sibling creates a new album version (true and cheap), but
  the Close card still says "Close unchanged since v6", and an unchanged target mints no
  new reading copy. This is a release-gating test.

### Eligibility

| Kind (from `NoteKind` plus predicates) | Subject → target   | Measure                               | `bob snapshots diff`                | Cabinet on                |
| -------------------------------------- | ------------------ | ------------------------------------- | ----------------------------------- | ------------------------- |
| Prose                                  | note → note        | words (the Prose Card's count)        | prose section diff (existing)       | Prose Card                |
| Album                                  | album → album      | records                               | record-level                        | Album Card                |
| Track                                  | album → track page | records in the track                  | record-level, filtered to the track | Track Card (filtered)     |
| Record                                 | album → record     | words                                 | the record's word diff              | Record Card (filtered)    |
| Project, terminal project              | note → note        | open tasks (the Project Card's count) | labelled text diff                  | Project Card              |
| Area                                   | note → note        | open tasks                            | labelled text diff                  | Area Card                 |
| Notebook                               | note → note        | words                                 | word diff                           | Notebook Card             |
| Ordinary untyped note                  | note → note        | words                                 | word diff                           | none (sheet and CLI only) |

Refused kinds exit 2 with `not-eligible`, name the kind, and teach the right action:

| Kind                                          | Message                                                                            |
| --------------------------------------------- | ---------------------------------------------------------------------------------- |
| Reference note (`type: [[ref]]` under `ref/`) | Reference notes are already reading copies; snapshot the note it was printed from. |
| Daily or period note                          | Daily and period notes are already dated records; vault Git keeps their history.   |
| `bank.md`, bank month notes                   | Bank notes are ledgers; vault Git keeps their history.                             |
| `root.md`                                     | The vault root is a hub, not a document; snapshot an area or project instead.      |
| Mail note                                     | Mail notes mirror Gmail; snapshot the note you are writing from it.                |

Use the existing predicates (`is_bank_hub_route`, `is_vault_root_route`,
`is_mail_note_frontmatter`, the periods module, and the Ref Card's own ref-note test)
and never guess. On ineligible kinds, `bob ref create` behaves exactly as today: no keep
and no refusal.

### The store

```text
.bob/snapshots/<vault-relative route>.snap/<YYYY-MM-DD_HHMM--sha12>/
    snapshot.json                    manifest (schema_version 2)
    files/<vault-relative path>      exact bytes, one file per source-set entry
.bob/prose-snapshots/<stem>/<id>/    legacy layout: prose keeps writing here (see below)
```

- **Folder name.** The route-mirrored `.snap` leaf can't collide even though
  `sase_blog_zettel` is both a note and a folder, and the vault has 402 repeated stems.
  The version id is the capture minute plus the first 12 hex digits of the version
  digest.
- **Manifest.** `schema_version`, `id`, `subject` (vault path), `subject_kind`,
  `subject_created` (the `created:` stamp), `captured` (with offset), `label`, `mode`
  (`reading` | `markdown_only`), `host`, `digest`, `digest_scheme` (`sha256` |
  `bob-album-edition-v1`), `measure` (`unit`, `value`), `files[]` (`path`, `sha256`,
  `bytes`, `role` = `subject` | `embed` | `member` | `story`), `attachments[]` (`path`,
  `sha256`; not copied), and `recovered` (a commit, when it applies).
- **Publishing** reuses the prose path: stage in a sibling `.tmp`, fsync, read every
  file back, check each file's digest and recompute the version digest with the scheme's
  own function, then rename atomically. A short per-subject lock covers "compare with
  the latest version, then publish". It never covers the render. An existing folder with
  identical content counts as success.
- **Prose stays in its legacy store** behind one union reader. `bob snapshots keep` on a
  prose note delegates to the existing prose writer, so hosts on an older bob still see
  the version. The one-shot `bob snapshots migrate` is a follow-up, run only after every
  host has the union reader.
- **Vault Git** needs `!/.bob/snapshots/**/*.json` in `.gitignore` and
  `.bob/snapshots/**/*.md -text` in `.gitattributes`, beside the prose lines. When
  either is missing, the version is still kept, bob names the missing line, and nothing
  is committed (today's prose behavior). `.bob/` stays outside Obsidian indexing and
  `alwaysUpdateLinks`, which matters 76 times more for an album than for prose.
- **Size.** The largest album (76 records, 218 KiB) costs about 0.4 s and 218 KiB per
  version. Version folders are self-contained so `cat` works. Reopen at about 50 MB per
  host with a blob layer; the per-file digests already in the manifest make that move
  mechanical.

### The engine

1. **Source-set capture.** Every projection read already goes through one `SourceStore`.
   Reads are tagged as **content** (the subject, a one-level embed, an album member, a
   bound story note) or **lookup** (link labels, catalog child titles, parent crumbs).
   Capture runs the projection plan once with a recording store and keeps the content
   set. Lookups stay live by design.
2. **Two-read stability.** A source set with more than one file is read twice through
   `saved_note`. If any digest disagrees, it retries up to three times, then refuses
   with `text-moving` and keeps nothing. A single file keeps the prose rule: one read,
   guarded by `-e`.
3. **Kept-universe rendering.** Printing from a version seeds every kept file by
   vault-root-joined path, so the live file need not exist. Album membership comes from
   the manifest (`load_album_edition_from_bundle`) and never from walking `<album>/`. A
   content read outside the kept set is a typed error.
4. **Post-render digest check.** After projection, recompute the digest from the content
   the renderer actually read. File the reading copy only if it equals the version
   digest and the file list matches. Otherwise `reading.state = failed` with
   `source-mismatch`. This turns "printed from the kept text" from a promise into an
   invariant.
5. **Events.** `{"event":"version_kept",…}` goes to stderr as soon as the version is
   verified, before Git or XeLaTeX starts, so the UI can say `v7 kept` at once.

### What one request does

| Source set since the latest version                                                 | Snapshot + reading task                                                       | Markdown only                         |
| ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ------------------------------------- |
| Changed, or no version yet                                                          | Keeps a new version, then prints the target                                   | Keeps a new version                   |
| Unchanged, target never printed with these options                                  | Prints the existing version. Nothing new is kept.                             | Writes nothing and names that version |
| Unchanged, target already printed                                                   | Writes nothing and names that copy. `-a` prints another.                      | Writes nothing and names that version |
| Changed, but this target's content set is unchanged since a version that printed it | Keeps the new version and names the earlier copy. No new reading unless `-a`. | Keeps a new version                   |

A reading copy counts as existing while it is printing, while it is queued, and when
another host made it but its reference hasn't synced here (`busy`, `queued`,
`elsewhere`), exactly as for prose.

### Commands

```text
bob snapshots                           every subject with history (bare = list, flags only)
bob snapshots list [NOTE]               one note's versions, reading copies, live drift
bob snapshots show NOTE VERSION         verified kept bytes to stdout (-F/--file one member)
bob snapshots keep NOTE                 preview; -w keeps and prints
bob snapshots diff NOTE [FROM] [TO]     read-only; default latest → live
bob snapshots recover NOTE              preview; -w keeps exact Git matches
bob snapshots check                     damaged, orphaned, half-published, missing rules
```

- **`keep` options** (alphabetical): `-a/--again`, `-b/--bob-dir`, `-C/--closed`,
  `-e/--expect SHA256`, `-f/--format human|json`, `-l/--label TEXT`,
  `-m/--markdown-only`, `-P/--parent NOTE`, `-s/--snapshot VERSION`, `-U/--show-hidden`,
  `-w/--write`. `-m` conflicts with `-a`, `-C`, `-P`, `-s` and `-U`. `-C` and `-U` are
  accepted wherever `bob ref create` accepts them. NOTE may be a track or record path:
  the subject becomes the album and the target becomes that page. VERSION accepts `vN`,
  `latest`, or the stable id.
- **Exit codes.** 0 when everything asked for is done or was already true. 1 when the
  version was kept but the reading copy wasn't. 2 when nothing was written.
- **Refusals** (exit 2): the prose set (`label-multiline`, `note-not-found`,
  `conflict-copy`, `unreadable`, `stale-text`, `store-busy`, `history-unreadable`,
  `not-kept`), plus `not-eligible`, `text-moving` and `album-invalid` (the album's own
  error and hint).
- **First keep of a subject.** The preview and the sheet add one line: "Keeps the exact
  text, including #hide notes and closed tasks the PDF omits; kept text syncs with the
  vault." This is derived from "no history yet", so nothing is stored.
- **`bob-cli-w2` honesty.** While `#hide` isn't honored on ordinary, notebook, area, and
  project prints, the preview, JSON, and sheet name how many hidden notes will print.
- Every command gets a catalog row, completion kinds, `bob --help` placement under
  Vault, and excellent `-h` (`cli_rules.md`).

### JSON

- `bob snapshots [list] -f json`: `schema_version: 1`, `command: "snapshots.list"`,
  `capabilities` (`snapshots_v1`, `snapshot_write_v1`, `snapshot_diff_v1`), and
  `subjects[]`. Each subject has `subject`, `kind`, `created`, `versions[]` and `live`.
  A version row has `id`, `ordinal`, `captured`, `label`, `mode`, `text`
  (`kept`|`damaged`|`not_kept`), `store` (`prose`|`notes`), `measure` (`unit`, `value`,
  `delta`), `members` (`added`, `edited`, `removed`, `moved`, for the album family),
  `readings[]` (`path`, `target`, `options`) and `pending` (`queued`|`elsewhere`).
  `live` has `changed`, `measure_delta`, `members`, and
  `targets{route: {changed, unchanged_since}}`.
- `bob snapshots keep -f json` follows the `bob prose snapshot` shape with
  `command: "snapshots.keep"`, plus `subject`, `target`, `version.digest_scheme`,
  `version.measure`, and `reading.target`. `reading.state` is one of `would_file`,
  `filed`, `queued`, `exists`, `elsewhere`, `failed`, `busy` or `skipped`.
- `bob snapshots diff -f json`: `snapshot_diff_v1`.
- All of this is additive. Prose wire contracts stay byte-identical.

### The Obsidian experience

Desktop writes only, like prose. Cards paint from one cached list, so no paint starts a
process. Without the new capabilities, nothing new appears and prose behaves as today.

- **Doors.** `gs` on any eligible note keeps the command id `open-prose-snapshot`, so no
  vimrc edit is needed; its display name becomes **Snapshot this note**. Also the
  palette, Command Mode, every cabinet's `＋ Snapshot`, and the Prose `=` row.
  `bob-project-tasks`' "Snapshot note to Highlights" commands open the sheet; the
  closed-tasks variant presets `-C`. On a refused kind, `gs` shows bob's one-line
  teaching notice, never a broken modal.
- **The sheet** (mock-up above) has a fixed layout with the label focused. The species
  badge uses the card's accent hue. **Keeps** says what is frozen, **Version** gives the
  drift since the latest version, **Prints** names the target and its own drift, and
  **Task** names where the reading task goes (`change` opens the picker). **Options**
  appears only where a flag means something (`-U` on the album family, `-C` on
  project/area). Buttons follow the table above: `↵ Create reading task for v7 · Close`
  when unprinted, and `↵ Print v7 · Close again` when already made. Toasts: `v7 kept`,
  then `ready to read`, or `v7 kept · reading copy failed [Retry]`.
- **Saving first.** Before a single-file keep, the sheet saves the buffer and passes
  `-e`. Before an album-family keep, it saves every dirty open editor on `<album>.md` or
  under `<album>/`, so an unsaved record edit is never silently missed.
- **The cabinet** is derived and mounts only when history exists, including
  `text not kept` joins. The closed header gives a census in the kind's own units:
  `v7 · 3h ago · 76 records · 2 new · 5 edited` (album), `+12 words`
  (prose/record/notebook), `12 open · 4 fewer` (project/area). Rows carry reading chips
  per target. `status: abandoned` reads `⊗ abandoned`; today it is mislabeled
  `○ to read`. Track and record cards show the album history filtered to versions that
  printed that target, so "have I printed Close?" is answered on the Close page.
- **The version sheet** is read-only. The album family opens **Contents-first**: grouped
  record titles with bodies expanded lazily, never a 107-record wall. Its
  `Changes since` view is record-level
  (`＋ added · ✎ edited · ⇄ moved · − removed · = unchanged`), and each edited record
  expands into the word diff. Projects and areas open on the frozen outline with a
  clearly **labelled text diff** ("archived tasks appear as removed"). Kept bytes render
  inert: no Dataview, no task toggles, no live embeds, no link rewrites.
- **The Ref Card "Printed from" strip** goes on any reading copy whose subject has
  history: `PRINTED FROM v6 · Dec 13 · 2 newer versions · Changes since`. While working
  Highlights comments, one key then answers "has this passage changed since I annotated
  it?"

## Reliability

Each row becomes at least one test in the phase named.

| Situation                                                                   | Required outcome                                                                                                       | Phase                                               |
| --------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------- |
| Buffer save fails, or Obsidian's transient empty save window (`bob-cli-y4`) | Nothing written; stale or empty bytes are never kept                                                                   | `source_sets`, `snapshot_sheet`                     |
| A member changes during the read                                            | Two reads disagree → retry → `text-moving`; nothing kept                                                               | `source_sets`, `keep_command`                       |
| `bob albums sync` rewrites track pages mid-keep                             | No effect: track pages are not sources, and two-read covers the rest                                                   | `album_bundle`                                      |
| Record added after keep, before print                                       | The kept-universe loader prints exactly the kept members; the post-render check proves it                              | `album_bundle`, `reading_copy`                      |
| **Print fails, a record is edited, then Retry**                             | **The retried reading contains the old record** (release-gating)                                                       | `keep_command`                                      |
| Same (version, target, options) already printed                             | `exists` / `queued` / `elsewhere`; a new copy only with `-a`                                                           | `reading_copy`                                      |
| Same version, different target                                              | Not a duplicate: prints and joins the same version                                                                     | `reading_copy`                                      |
| Unchanged source set                                                        | No new version; names the existing one                                                                                 | `keep_command`                                      |
| Unrelated sibling edited                                                    | New album version; the target shows unchanged; no new reading for it                                                   | `album_bundle`, `keep_command`, `snapshots_cabinet` |
| Rename of a note or album folder                                            | History follows the `created:` stamp, then path; manifests are never rewritten; a copy never takes an existing history | `snapshot_history`                                  |
| Kept file missing or damaged on this host                                   | `damaged`; never repaired from live files, printed, or compared                                                        | `snapshot_store`                                    |
| Explicit keep, archive fails                                                | Fail closed: `keep -w` never claims success without a verified freeze                                                  | `keep_command`                                      |
| `ref create` keep fails                                                     | Warn and continue, as prose does today                                                                                 | `ref_create_keeps`                                  |
| Double Enter, or a lost response                                            | One version, at most one reading task                                                                                  | `keep_command`, `snapshot_sheet`                    |
| Bob killed mid-publish                                                      | A complete version or none; `.tmp` leftovers are listed by `check`                                                     | `snapshot_store`                                    |
| Same-day reprint while intake is queued (`bob-cli-y5`)                      | No queued PDF silently replaced; the next name is reserved under the allocator lock                                    | `queued_names`                                      |
| Fixture vault nested in another repo (`bob-cli-yx`)                         | No commit, index change, or push in the enclosing repo                                                                 | `git_root_guard`                                    |
| Vault Git rule missing                                                      | Kept locally, the missing line named, nothing committed                                                                | `snapshot_store`, `keep_command`                    |

## Budgets

Record real numbers in each phase's closing note.

| Surface                                                          | Budget                                              |
| ---------------------------------------------------------------- | --------------------------------------------------- |
| `bob snapshots keep NOTE -m -w`, single note                     | ≤ 250 ms p95                                        |
| `bob snapshots keep sase_blog_zettel -m -w` (76 records)         | ≤ 800 ms p95                                        |
| Vault-wide `bob snapshots list -f json` on the live vault        | ≤ 150 ms p95                                        |
| `bob snapshots list NOTE -f json` with live drift, largest album | ≤ 200 ms p95                                        |
| Default `ref create` with keep-first vs today                    | ≤ +200 ms single note, ≤ +500 ms largest album      |
| Card paint                                                       | Zero spawns; no added work on cards without history |
| Opening the sheet                                                | Layout in the next frame, numbers within 300 ms     |

## The report's open questions

A plan takes at most five decisions, and two of them go to memory. The three non-memory
decisions are the answers with the most visible results. Every other question takes the
report's default, and review feedback can change any of them.

| #   | Report question                                   | Outcome                                                                               |
| --- | ------------------------------------------------- | ------------------------------------------------------------------------------------- |
| 8   | Cabinet placement                                 | Decision `cabinet_rank` (default: top of every stack)                                 |
| 6   | Keep-first on every eligible `ref create`         | Decision `ref_create_keeps` (default: yes, `-o` exempt)                               |
| 1   | Eligibility                                       | Decision `eligible_kinds` (default: 8 kinds in, 5 meta/dated kinds refused)           |
| 2   | Album as the one subject                          | Yes. Forced by how bob already hashes editions.                                       |
| 3   | Scoped digests vs display-level per-target change | Display-level; the existing digest is kept. Reopen only if chips confuse in practice. |
| 4   | Store layout                                      | `<route>.snap/` version folders; blob layer reopens at ~50 MB                         |
| 5   | CLI spelling                                      | `bob snapshots` with writer verb `keep`; bare lists (correction 2)                    |
| 7   | Enter on non-prose                                | Snapshot + reading task, everywhere                                                   |
| 9   | Notebooks now                                     | Follows `eligible_kinds`: yes by default, through the generic projection              |
| 10  | Daily/period notes                                | Refused with a teaching notice                                                        |
| 11  | Prose store migration                             | Follow-up, after every host has the union reader                                      |
| 12  | Git backfill                                      | Day-one `text not kept` joins plus explicit `bob snapshots recover`                   |
| 13  | Persist `projected.md` per reading                | Already done by the reference source store (correction 3)                             |
| 14  | Task-aware project/area diff                      | Not in this epic; labelled text diff first                                            |
| 15  | Ref Card "Printed from" strip                     | Yes, in `version_sheet`                                                               |

> [!decision] eligible_kinds = printed_kinds Notebooks and ordinary untyped notes are
> refused with `not-eligible` ("Notebooks and plain notes don't keep snapshots yet;
> vault Git keeps their history"). The Notebook Card gets no cabinet, and `ref create`
> keeps nothing for them. Everything else is unchanged.

> [!decision] cabinet_rank = top The cabinet takes rank 5, above Areas (10), on every
> card. No existing `-N` key moves when a note gains history. The Prose card's order
> changes once: Snapshots moves from between Beats/Tracks and Outline to the top.

> [!decision] cabinet_rank = prose_slot The cabinet stays at rank 58 on every card.
> Whenever a note gains history, every cabinet ranked above 58 on that card moves up one
> number. `snapshots_cabinet` documents that in the cabinet reference.

> [!decision] ref_create_keeps = no The prose hook stays prose-only. Album, project, and
> other prints from `bob ref create` keep nothing; only `gs` and `bob snapshots keep`
> make versions. Their old copies still join as `text not kept`.

## Working beside active epics

- **`bob-cli-qq` (Property Card Cabinets)** is in progress and edits the cabinet model.
  `snapshots_cabinet` reads its status first and rebases over it. It never reverts a
  cabinet rank or kind that epic added.
- **`bob-cli-87` (Beautiful note snapshots in `bob ref create`)** and **`bob-cli-ms`
  (Record Card)** touch the print profile and the record card. `source_sets`,
  `album_bundle` and `snapshots_cabinet` expect small conflicts. Whoever lands second
  rebases.
- **`bob-cli-yx`** and **`bob-cli-y5`** are existing READY beads that this epic
  implements (`git_root_guard`, `queued_names`). If one is already closed when its phase
  starts, verify the fix in code and finish as a no-op. If another agent has it in
  progress, wait with `/sase_monitor` instead of duplicating it.
- **`bob-cli-w2`** (`#hide` on ordinary and task-bearing notes) stays separate. This
  epic only reports hidden notes honestly until it lands.

## Phases

Each phase agent reads this whole plan first. Shared rules:

- **bob-cli phases** read `cli_rules.md` and `docs.md` with `/sase_memory_read` before
  touching commands or docs. They finish with `just check`, update the docs they make
  wrong, and run `just docs-gen` and `just docs-check`.
- **bob-plugins phases** open the repo with `/sase_repo` and follow its `AGENTS.md`:
  edit `src/` fragments and never a generated `main.js` (`bob-project-tasks` is
  hand-edited), keep each fragment at or under 1000 lines, and run `npm run build` and
  `npm test`. They also run the docs check, bump the manifest, then run
  `bob plugins sync`, following its overwrite-refusal procedure and never passing `-F`.
- **Byte-identical prose.** Before refactoring any prose path, capture goldens of
  `bob prose snapshot`, `bob prose snapshots`, `bob prose diff` (human and JSON), the
  prose doctor rows, and the plugin prose cabinet and sheet tests. They must still pass
  unchanged.
- **Tests use scratch vaults that are their own Git roots** with local-only remotes. No
  phase writes to the live vault except `ref_create_keeps` (the two Git rule lines) and
  `finish`. Read-only timing against `~/bob` is fine.
- **Fixed clocks.** Use `BOB_NOW` for every time-dependent test.
- Record budgets and any `PROPOSED FOLLOW-UP:` notes on your own phase bead.

| Starts                                                    | Phases                                              |
| --------------------------------------------------------- | --------------------------------------------------- |
| At once                                                   | `git_root_guard`, `snapshot_store`, `source_sets`   |
| After `git_root_guard`                                    | `queued_names`                                      |
| After `source_sets`                                       | `album_bundle`                                      |
| After `snapshot_store` and `album_bundle`                 | `snapshot_history`                                  |
| After `snapshot_history`                                  | `reading_copy`, `snapshot_diff`, `snapshot_recover` |
| After `reading_copy`, `queued_names` and `git_root_guard` | `keep_command`                                      |
| After `keep_command`                                      | `ref_create_keeps`, `snapshot_service`              |
| After `snapshot_service`                                  | `snapshot_sheet`, `snapshots_cabinet`               |
| After `snapshots_cabinet` and `snapshot_diff`             | `version_sheet`                                     |
| After everything                                          | `finish`                                            |

### Phase `git_root_guard` (bob-cli)

- Read `bob-cli-yx` with `sase bead read` and implement it as written. Before every
  vault commit, sync, or inline-intake Git operation, require the canonical vault root
  to equal the canonicalized `git rev-parse --show-toplevel`. Symlinked roots and linked
  worktrees still pass. The call sites: `src/native/ob.rs` (`verify_bob_worktree`,
  `detect_git_worktree`), `src/native/prose/snapshot_write.rs` `VaultGit`, and
  `src/native/highlights_ref/guard.rs` (`git_status` and inline intake).
- A nested vault with no `.git` of its own is non-Git and local-only, with one clear
  line: `vault is not its own Git repository; kept locally, nothing committed`.
- **Tests.** A disposable parent repo with a local bare remote and a nested vault. Run
  `bob prose snapshot draft -m -w`, then `-s v1 -w`. Assert the parent's HEAD, index,
  and bare remote are unchanged, and also cover the true-root success path.
- Close `bob-cli-yx` citing this phase's commit. Docs: `docs/vault-git-sync.md`.

### Phase `snapshot_store` (bob-cli)

- Create one store module, for example `src/native/kept_versions/`, a name that can't be
  confused with `highlights_ref/note_snapshot`, the print projection. Move into it, from
  `src/native/prose/snapshots.rs`: `version_id`, manifest validation, `publish` and
  `publish_with`, `lock_note` and `lock_reading`, `safe_relative`, `write_synced`,
  `sync_directory`, damaged-row inference, `inspect`, `append_doctor_rows`, and
  `missing_git_rules`. Make them generic over a layout: `ProseLayout` (legacy, unchanged
  bytes) and `NotesLayout` (`.bob/snapshots/<route>.snap/<id>/`).
- Add manifest v2 as specified. Publish verifies every file and recomputes the digest by
  scheme. Export the album composite through `note_snapshot/album.rs` `edition_digest`;
  don't duplicate it.
- The union reader yields legacy prose versions (as single-file versions whose `subject`
  file is `original.md`) and new-store versions as one type.
- Make `bob ref doctor` cover the new store: damaged files, digest or manifest mismatch,
  interrupted `.tmp` folders, missing rules. Prove that every note walker excludes
  `.bob/snapshots/`.
- No new CLI yet. Prose goldens pass unchanged.

### Phase `queued_names` (bob-cli)

- Read `bob-cli-y5` and implement the report's choice: **reserve the next `__vN` name**.
  A same-day second print of the same stem while the first PDF is still queued never
  replaces a queued PDF that came from a different source digest. It takes the next
  `__vN` under the intake allocator lock. This covers `bob prose snapshot`, its `-s`
  retry, and (once it exists) `bob snapshots keep`.
- Teach the reread allocator (`recapture.rs` `preflight_for_stem`) to see queued `xlib/`
  PDFs, not only filed references, and keep the birth lineage for queued rereads in
  `birth.rs`.
- An explicit `bob ref create -f` keeps its documented replace-queued behavior, but now
  prints `replaced queued <path>`.
- Reproduce y5's scratch-vault steps first. Close `bob-cli-y5`, and update
  `docs/highlights-create.md` and `docs/prose.md`.

### Phase `source_sets` (bob-cli)

- In `note_snapshot/classify.rs`, tag each `SourceStore` read as content or lookup (see
  The engine). Expose `content_sources()` as `{path, sha256, role}`.
- `capture_source_set(bob_dir, note)` runs the projection plan once (no pandoc) with a
  recording store and returns the content set and attachment digests. Every read goes
  through `saved_note`, and multi-file sets follow the two-read rule.
- `SourceStore::from_kept(vault_root, files)` seeds kept bytes by vault-root-joined path
  (no canonicalization of possibly deleted files). A content read outside the kept set
  is a typed `outside-kept-set` error, while lookups still read live.
- `verify_rendered_from(kept, store)` is the post-render check.
- **Tests.** An embed edited between keep and print prints the kept embed. An embed
  deleted after keep still prints. A deliberately unseeded content read trips the check.
  An empty-then-restored file never captures empty bytes. Non-snapshot `ref create`
  output stays byte-identical (goldens).

### Phase `album_bundle` (bob-cli)

- Split `load_album_edition` (`note_snapshot/album.rs:302`) into live discovery (today's
  registry walk, then a bundle) and pure `assemble_album_edition(bundle, …)`. The live
  path must produce byte-identical editions: take goldens of album, track, nested-track,
  and record projected Markdown and digests first.
- The album-family source set is `AlbumEdition.sources`, plus any content file the
  assembly reads that `sources` omits, such as a prose album's bound story note. Keep
  such a file with role `story`, leave the composite digest unchanged so joins stay
  valid, and note the gap in docs.
- `load_album_edition_from_bundle` builds only from manifest files. It never walks
  `<album>/` or the registry.
- `resolve_subject(note)`: Track → (album, track page), Record → (album, record), Album
  → (album, album), anything else → (note, note).
- `target_sources(edition, target)`: the album note plus the members in the target's
  scope, taken from the edition's track model. The record target is the album note plus
  that record.
- **Tests.** For every fixture kind, the live edition equals the bundle edition (digest
  and projected Markdown). A record added after keep doesn't print. A rewritten track
  page doesn't change the kept set. A sibling edit leaves the Close target's content set
  equal.

### Phase `snapshot_history` (bob-cli)

- **Eligibility.** A subject kind built from `NoteKind` plus the predicates in the
  Eligibility table, refusing with `not-eligible` and the exact teaching messages.
  Notebook detection only changes the measure and label.
- **History.** Generalize `histories`, `combine_history` and `scan_reading_copies` from
  `prose/snapshots.rs` to subjects:
  - Versions come from the union reader. Reading copies come from reference catalogs,
    joined by (digest, target in the subject's family).
  - Renames resolve through the `created:` stamp. A reading with no kept version is a
    `text not kept` row, which is how the existing 19 editions show up on day one.
  - Pending readings are `queued` or `elsewhere`. Reading status is read live from the
    reference note, including `abandoned`.
- **Measures.** Use the Prose Card's word counter, the edition's record count, and the
  Project Card's open-task count; find the shared counters and don't fork them. The
  album member summary between consecutive versions comes from path+sha: added, edited,
  removed, and moved (same bytes, new path).
- **Live drift** captures the live source set (`source_sets`/`album_bundle`) and
  compares it with the latest version, overall and per target.
- **Commands.** `bob snapshots` (bare lists every subject), `bob snapshots list [NOTE]`,
  `bob snapshots show NOTE VERSION [-F PATH]` (verified bytes only; exit 2 for missing
  or damaged), and `bob snapshots check`. Use the `snapshots_v1` JSON, and add catalog
  rows in `src/native/catalog/table.rs`, completion kinds, `bob --help` placement, and
  register the top-level command where `NativeCommand::Prose` is registered
  (`src/runner.rs`, `src/native.rs`).
- `bob snapshots list <prose note>` shows exactly the versions `bob prose snapshots`
  shows.
- Create `docs/snapshots.md` (the reference contract) with these commands, and grow it
  in later phases. Measure the budgets read-only on `~/bob`.

### Phase `reading_copy` (bob-cli)

- Generalize `create_prose_reading_copy` (`highlights_ref/create.rs:349`) into
  `create_snapshot_reading_copy(config, version, target, options, parent)`:
  1. Build the kept-universe store.
  2. Project the target with `-C`/`-U` applied.
  3. Run the post-render check.
  4. File the copy through existing intake. Prose calls it and stays byte-identical.
- Record print options as an additive `source_note_options` field (sorted, for example
  `["closed", "show_hidden"]`) in the reference source catalog. An absent field means
  the defaults.
- **Duplicate checks** on (version, target, options):
  - Report `exists`, `queued` or `elsewhere` when a copy already exists in that state.
  - Hold a per-(version, target, options) render lock, which reports `busy`, and
    re-check once it is held.
  - When the target's content set is unchanged since an earlier version that already has
    a copy with the same options, report `exists` and name that earlier copy unless `-a`
    is passed.
- **The parent** defaults to the newest reading's task home for this subject and target,
  then to `ref create`'s default parent rules (a track walks its album's parent chain).
- While `bob-cli-w2` is open, count `#hide` notes that will print on ordinary, notebook,
  area, and project targets, and return a warning with the count.

### Phase `keep_command` (bob-cli)

- `bob snapshots keep NOTE` with the options, conflicts, refusals, exit codes, and JSON
  above. The flow:
  1. Resolve the subject and target, refusing ineligible kinds.
  2. Capture the source set and apply the `-e` check to NOTE's own file.
  3. Under the per-subject lock, compare with the latest version's `files[]`, then
     either name the unchanged version or publish a new one.
  4. Emit `version_kept`, then commit through the guarded `VaultGit`.
  5. Unless `-m` was passed, call `reading_copy`. On a prose subject, delegate to the
     prose writer and translate its result into `snapshot_write_v1`.
- The first keep of a subject prints the disclosure line (see Commands).
- **The release-gating test:** keep and print an album with a forced XeLaTeX failure,
  edit a record, run `-s v1 -w`, and assert that the filed reading contains the old
  record. Also cover every `keep_command` row of the Reliability table.
- Docs: `docs/snapshots.md` "Keeping a version".

### Phase `ref_create_keeps` (bob-cli)

- **Vault Git rules first, under either answer.** Read `obsidian.md` with
  `/sase_memory_read` for vault Git conventions. Add `!/.bob/snapshots/**/*.json` beside
  `!/.bob/prose-snapshots/**/*.json` in `~/bob/.gitignore`, and
  `.bob/snapshots/**/*.md -text` beside the prose line in `~/bob/.gitattributes`. Verify
  with `git check-ignore -v` and `git check-attr text`, then commit them by those
  conventions.
- > [!decision] ref_create_keeps At `highlights_ref/create.rs:3842`, widen the
  > prose-only hook to every eligible kind. Before printing, keep the content set the
  > projection's recording store already read; the album family keeps its bundle. The
  > version and the print then agree by construction. `-o`, `-q` and `-M` stay exempt.
  > Warn and continue on archive failure. Print `snapshot: kept v3 (<shown dir>)`, and
  > keep prose output byte-identical.
- > [!decision] ref_create_keeps = no The hook stays prose-only. This phase only adds
  > the vault rules and states in `docs/highlights-create.md` that `bob ref create`
  > keeps no version for other kinds.
- Docs: `docs/highlights-create.md`.

### Phase `snapshot_diff` (bob-cli)

- `bob snapshots diff NOTE [FROM] [TO]` is read-only. FROM defaults to the latest
  version and TO to the live note. `-s/--stdin` works for single-file subjects only, and
  `-f human|json`. A track or record NOTE filters to its target.
- **Engines:**
  - Prose uses the existing `bob prose diff` engine, with identical output.
  - Single-file ordinary, notebook, and record notes use a word-level diff grouped by
    heading, reusing that engine's section model where headings exist.
  - Project and area notes get a labelled text diff headed "Text diff · archived tasks
    appear as removed".
  - The album family gets a record-level summary in edition order with record titles,
    and each edited record expands into its word diff.
- It exits 2 for a missing, damaged or not-kept version, and never reconstructs from a
  PDF. JSON is `snapshot_diff_v1`. Docs: `docs/snapshots.md` "Comparing versions".

### Phase `snapshot_recover` (bob-cli)

- `bob snapshots recover NOTE [-w]` previews by default. For each `text not kept`
  reading of the subject:
  - **Single-file:** find the vault-Git blob at the note's path (following renames)
    whose SHA-256 equals the reading's `source_note_sha256`.
  - **Album family:** take the per-member route and SHA list from the reading's
    `.bob/ref-sources/.../source.md` `bob-edition.sources[]`. Find each exact blob,
    recompute the composite, and require it to equal `source_note_sha256`. Any miss
    skips that reading (`not recoverable: 2 members not found`) and never guesses.
- Publish each recovered version with `recovered: <commit>`, `captured` = the reading's
  capture time, and one guarded commit.
- Generalize `prose/recover.rs` (`bob prose snapshot -r`). The prose path stays
  byte-identical.
- Tests in fixture Git repos only. The live run belongs to `finish`.

### Phase `snapshot_service` (bob-plugins)

- Move the write service from `bob-articles/src/036-prose-snapshot-service.js` into a
  shared `SnapshotService` in bob-ledger-tools, modelled on `AlbumReportService`. Bob
  Articles consumes it, so the prose sheet keeps working.
- **Reads.** Keep one cached background `bob snapshots list -f json`. Refresh it after
  any keep or recover, on window focus, on reference create or modify under `ref/`, and
  (debounced) on modify of any file belonging to a subject with history. Serve stale
  data while refreshing. Never spawn bob from paint.
- **Writes.** `keep(note, options)` runs `bob snapshots keep NOTE -w -f json`, surfaces
  the stderr `version_kept` event at once, and returns the typed result. `retry(id)`
  passes `-s`. Single-file keeps save first and pass `-e`. Album-family keeps save every
  dirty editor on `<album>.md` or under `<album>/` first.
- **Gating.** `snapshots_v1` and `snapshot_write_v1` gate everything. An older bob falls
  back to today's prose-only behavior unchanged.

### Phase `snapshot_sheet` (bob-plugins)

- Keep the command id `open-prose-snapshot`
  (`241tt-plugin-snapshot-sheet-entrypoints.js`) and rename it **Snapshot this note**.
  Its eligibility comes from bob's subject kind via the service, not from
  `species === "prose"`. Retitle the Command Mode row in `bob-command-mode`
  `160-sheet-rank.js`.
- On refused kinds, show bob's teaching sentence as a Notice and never open the modal.
- Build the species-aware sheet as described (badge, rows, buttons, unread line,
  first-keep disclosure, toasts, Retry). It closes when the version is kept, not when
  the PDF is done, and focus returns to the same caret.
- `bob-project-tasks` `main.js`: the two "Snapshot note to Highlights" commands open the
  sheet when the capability is present and the note is eligible (the closed-tasks
  variant presets `-C`). Otherwise they behave as today.
- **E2E.** The real command id, a cardless ordinary note, one generated track page,
  keyboard-only use, light/dark/forced-colors, and 320 px. The prose sheet keeps parity.

### Phase `snapshots_cabinet` (bob-plugins)

- > [!decision] cabinet_rank Set `snapshots` in `240wa-plugin-cabinet-model.js` to the
  > decided rank, and test `propertyCardCabinetNumbering` on every card type before and
  > after history appears.
- Mount the cabinet when history exists on the Prose, Album, Track, Record, Project
  (including terminal), Area, and Notebook cards. Generalize
  `241to-plugin-cabinet-snapshots-model.js` and
  `241tp-plugin-cabinet-snapshots-cabinet.js` to decode the `snapshots_v1` subject
  shape.
- Show the kind-native header census and rows, and per-target reading chips on the album
  card (`Close ✓ 31 notes`). Fix the `⊗ abandoned` chip wherever reading chips are
  mapped. Keep `Show older (n)` and Retry, and offer `Create reading task` on `md only`
  rows.
- Track and record cards show the album history filtered to versions that printed this
  target, with a header of `Close unchanged since v6` or `Close · 1 edited since v6`.
- Selecting a row opens the existing prose version sheet for prose. Until
  `version_sheet` lands, a non-prose row opens its reading copy.
- Read `bob-cli-qq`'s status first and rebase over it.

### Phase `version_sheet` (bob-plugins)

- Generalize the prose version sheet (`241tq`, `241tr` fragments); prose stays
  unchanged.
  - **Album and track:** Contents-first (grouped titles with lazy bodies; a track
    filters to its scope), with `Changes since` and `Changes in` fed by
    `bob snapshots diff -f json`.
  - **Record, ordinary, and notebook:** full text plus the word diff.
  - **Project and area:** the frozen outline plus the labelled text diff.
- **Inert rendering.** No Dataview execution, task toggles, live embeds, or link
  rewrites from kept bytes. Prove it with a fixture containing each.
- **Ref Card strip.** On a reading copy with `source_note` whose subject has history,
  render one line from the service cache:
  `PRINTED FROM v6 · Dec 13 · 2 newer versions · Changes since`. Clicking it opens this
  sheet on `Changes since`. It is hidden when there is no history, and painting it
  spawns nothing.
- Keys as in the prose sheet: Tab, `[` and `]`, `y`, and Esc/`q`/Ctrl+`[`.

### Phase `finish` (bob-cli, bob-plugins, vault)

- **Docs.** Finish `docs/snapshots.md`.
  - Vocabulary pass over `docs/highlights-create.md`: _snapshot_ = kept bytes, _reading
    copy_ = PDF, reference and task.
  - Cross-link `docs/prose.md`, update `docs/vault-git-sync.md`, the plugin cabinet
    reference, and the mkdocs nav.
  - Run `just docs-check` and the bob-plugins docs check.
- **Live recovery.** Run `bob snapshots recover` (preview, then `-w`) on
  `sase_blog_zettel`, its two printed tracks, and `sase_blog`, and record how many
  states were recovered.
- **Live acceptance.** This is the real blog loop:
  1. `gs` on the Close track page keeps one album version and prints Close.
  2. The album card shows it with a Close chip.
  3. Edit one beat: the card and sheet say `1 edited since v7`.
  4. `gs` on Close again hits the duplicate guard.
  5. A forced XeLaTeX failure leaves the bundle kept with Retry.
  6. One terminal `bob ref create sase_blog` appears in the project's cabinet.
  7. A real project print still shows its `PROJECT` kicker (correction 1).
- **Second host.** On a second tailnet host (`tailnet.md`), after vault sync,
  `bob snapshots check` is clean and digests match.
- **Memory**, applied with `/sase_memory_write` exactly as the decisions were answered.
  - `memory_glossary_cabinet`: rewrite the Snapshots sentences in `glossary:cabinet` to
    say the cabinet lists a note's kept versions and reading copies on every eligible
    card, at the decided position. Fix the Prose card's order in the list of cabinets.
  - `memory_snapshot_decisions` (if yes): add two records. One says "note snapshots are
    archive-first freezes of the print source set; an album is one subject" and extends
    `prose-snapshots-are-archive-first` without editing it. The other records the
    cabinet placement.
  - The report also proposed widening `glossary:prose-snapshot` into a Note Snapshot
    family term with Reading Copy. The glossary resolves to one memory note, so it can't
    carry a second decision beside the Cabinet correction. Leave it unchanged and record
    the proposal as a `PROPOSED FOLLOW-UP:` note on this phase's bead.
  - Run `sase memory init`.
- Record every phase's budgets in one table on this phase's bead. Leave Bryan's task in
  `~/bob/bob.md` for him to close.

## Follow-ups (not in this epic)

- `bob snapshots migrate`: a one-shot, idempotent move of the prose store into
  `.bob/snapshots/`, run after every host has the union reader.
- A blob layer for `files/` once `.bob/snapshots/` passes about 50 MB on any host.
- A task-aware project/area diff that folds `[fresh::]` churn.
- `-S` section selection in `keep`, and scoped per-target digests (only if the
  display-level rule confuses in practice).
- Daily/period snapshots, only with a retention story.
