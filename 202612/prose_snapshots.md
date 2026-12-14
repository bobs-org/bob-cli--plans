---
tier: epic
title: "Prose Snapshots: keep the text first, then print a reading copy"
goal:
  One gesture on a prose note keeps its exact text as a version that can never change,
  then prints a Highlights PDF from that text and files a reading task. Keeping only the
  text is an equally visible second choice. Every version, including the three Bryan
  already made by hand, is listed, readable and comparable from a Snapshots cabinet on
  the Prose Card, and bob never writes a byte into the note.
decisions:
  opt_out:
    ask: What should the non-default choice, with no new reading task, leave behind?
    choices:
      markdown_only:
        "The saved text alone: no PDF, no reference note, no task. Instant."
      born_done: A PDF and reference note too, with the reading task already checked off
    default: markdown_only
    why: A checkpoint should be instant and leave nothing to clean up.
    answer: markdown_only
  ref_create_archives:
    ask: Should a plain `bob ref create` on a prose note keep its exact text too?
    choices:
      yes_archive: One history, whichever command made the reading copy
      no_archive:
        "`bob ref create` stays as it is; its copies are listed as text not kept"
    default: yes_archive
    why: Otherwise an old habit leaves holes in the history.
    answer: yes_archive
  recover_history:
    ask: Recover the text behind the three PDFs printed on Dec 12 and 13 from vault git?
    choices:
      recover: All three become readable and comparable; their hashes match git commits
      leave:
        They are still listed and still open their PDFs, but can't be read or compared
    default: recover
    why: The exact bytes are in git, and the check is a hash match.
    answer: recover
  card_glossary_fixes:
    ask:
      Update the Prose Card and Cabinet glossary entries for the editor and Snapshots?
    memory:
      - glossary:prose-card
      - glossary:cabinet
    default: false
    answer: true
  snapshot_memory:
    ask: Add a Prose Snapshot glossary entry and one decision record to memory?
    memory:
      - glossary:prose-snapshot
      - decisions:prose-snapshots-are-archive-first
    default: false
    answer: true
phases:
  - id: print_profile
    title: Print prose notes as prose, footnotes included
    depends_on: []
    size: medium
    description:
      "print_profile: Give prose notes their own PDF treatment in the note snapshot
      renderer (PROSE kicker, summary as the dek, no synthetic Content heading) and
      print Markdown footnotes as real footnotes, closing note 17 on bob-cli-87."
  - id: snapshot_store
    title: The write-once store, one history, and the card's data
    depends_on: []
    size: medium
    description:
      "snapshot_store: Build the .bob/prose-snapshots store (publish, verify, read), the
      history that joins it with existing reading copies, the read-only `bob prose
      snapshots` command, the additive `snapshots` data on the prose plan, and doctor
      rows."
  - id: prose_props
    title: Typed settings for prose notes
    depends_on: []
    size: medium
    description:
      "prose_props: Add the props_prose_contract_v1 settings contract (title, summary,
      parent, section_numbers) with prose-aware parent rules, and move those four rows
      of the editor coverage table from deferred to covered."
  - id: snapshot_write
    title: "`bob prose snapshot`, keeping the text"
    depends_on:
      - snapshot_store
    size: medium
    description:
      "snapshot_write: Add `bob prose snapshot NOTE` with preview, `-w`, label, the
      Markdown-only mode, the unchanged and stale guards, versioned JSON and a scoped
      local commit. Add the two vault git lines the store needs."
  - id: reading_copy
    title: Reading copies printed from the kept text
    depends_on:
      - snapshot_write
    size: medium
    description:
      "reading_copy: Make the default mode print the PDF from the archived bytes and
      file the reference and reading task through existing intake, with a sticky parent,
      automatic same-day rereads, retry, honest partial failure, and archiving from `bob
      ref create`."
  - id: version_tools
    title: Compare versions, and recover old ones from git
    depends_on:
      - snapshot_write
    size: medium
    description:
      "version_tools: Add `bob prose diff`, a word-level comparison grouped by section,
      and `bob prose snapshot --recover`, which archives the git bytes whose hash
      matches a reading copy that has no saved text."
  - id: prose_editor
    title: The `=` editor on prose notes
    depends_on:
      - prose_props
    size: medium
    description:
      "prose_editor: Make `=` on a prose note open a real Prose editor (Title, Summary,
      Lives under, Section numbers) behind props_prose_contract_v1, and fix the trap
      that types into a missing title."
  - id: snapshots_cabinet
    title: The Snapshots cabinet and the version sheet
    depends_on:
      - snapshot_store
    size: medium
    description:
      "snapshots_cabinet: Add the derived Snapshots cabinet above Outline and a
      read-only version sheet with Full text and Copy Markdown, painted from cached
      data. Wire the cabinet registry after bob-cli-xs.7."
  - id: snapshot_sheet
    title: The Snapshot sheet and every door to it
    depends_on:
      - reading_copy
      - prose_editor
      - snapshots_cabinet
    size: medium
    description:
      "snapshot_sheet: Build the sheet with its two labelled outcomes, the toasts and
      retry, and its doors: the `=` editor row, `gs`, the cabinet button, the palette,
      and a reroute of the old snapshot command. Map `gs` after bob-cli-xs.10."
  - id: version_changes
    title: What changed, inside the version sheet
    depends_on:
      - version_tools
      - snapshots_cabinet
    size: medium
    description:
      "version_changes: Add the Changes since and Changes in views to the version sheet,
      rendering `bob prose diff` by section."
  - id: finish
    title: Accept it on the real post, then settle memory
    depends_on:
      - print_profile
      - snapshot_sheet
      - version_changes
    size: medium
    description:
      "finish: Confirm every host is current, recover the old versions, run the
      end-to-end script, the live acceptance on the real post and a scratch run on the
      Mac, and apply only the accepted memory decisions after bob-cli-xs.13."
proposed_by: bbugyi200.athena.research.6m.plan
proposed_with: claude/opus
decided_by: reviewer
decided_via: telegram
create_time: 2026-12-13 20:24:08
status: wip
---

- **PROMPT:**
  [prompts/202612/prose_snapshots.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/prose_snapshots.md)

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                                                  | Why                                                                                                            |
| ------------ | ------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| derives-from | research:202612/prose_snapshot_editions/prose_snapshot_editions__final.md | Final swarm report. Its BUILD verdict, archive-first design and recommended defaults are this plan's baseline. |

<!-- sase:links:end -->

# Prose Snapshots: keep the text first, then print a reading copy

## Goal

Bryan's task `bob#^prose-note-snapshots` asks for a way to snapshot prose notes from the
Prose Card. Bryan already does this by hand. `sase_blog_contents` was printed for
proofreading three times in two days, and those copies collected 16, 9 and 2 comments.
What's missing is the text each of those comments was written against.

After this epic, `gs` on the post (or `=`, then Snapshot) opens this:

```text
📸 Snapshot · Why I built SASE
────────────────────────────────────────────────────────────────────────
Label   Optional. What is this version?
v4      1,435 words · 1 fewer than v3, 5h ago
Task    goes to  sase_blog_v1_draft                                change
────────────────────────────────────────────────────────────────────────
[ Snapshot + reading task   ⏎ ]   Keeps this text, prints a PDF,
                                  and adds a task to read it.
[ Markdown only            ⇧⏎ ]   Keeps this text. No PDF, no task.
```

Enter shows `v4 kept` almost at once, then `v4 ready to read` a few seconds later. The
Prose Card then carries the history:

```text
▾ 📸 Snapshots                                              v4 · just now
   v4   Dec 13 · 20:12   before the rewrite   1,435 words    −1   ○ to read
   v3   Dec 13 · 14:55                        1,436 words   +39   ✓ 2 notes
   v2   Dec 13 · 08:37                        1,397 words   −16   ✓ 9 notes
   v1   Dec 12 · 08:30                        1,413 words         ✓ 16 notes
   ＋ Snapshot
```

(v1 to v3 use the real times, word counts and comment counts. v4 is illustrative.)

**The idea is good, with its order reversed.** The task says to run `bob ref create` and
store a copy. This plan stores the text first and prints from the stored text. A failed
render then can't lose a version, and typing during the render can't make the PDF and
the saved text disagree.

This plan implements
`research:202612/prose_snapshot_editions/prose_snapshot_editions__final.md`, whose
verdict is **build**. The report was written after this work was launched, so Bryan has
not reviewed it.

## What changes from the task as written

| The task asked for                                      | This epic builds                                                                                       | Why                                                                                                             |
| ------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------- |
| Run `bob ref create`, then store a copy of the Markdown | Store the text first, then print **from the stored text**                                              | A copy made afterwards can differ from what was printed, and a failed render would lose it.                     |
| `-f reread` if necessary                                | Automatic. Nobody types or sees it.                                                                    | It is a filing detail, not a choice.                                                                            |
| "A snapshot directory"                                  | `.bob/prose-snapshots/`, hidden, write-once, synced by vault git                                       | Obsidian has "always update links" on, so renaming any linked note would edit copies in a visible folder.       |
| An option to skip the ref task                          | **Markdown only**, a second button with its own key                                                    | An open reference with no task is a permanent `bob ref` defect. So the choice skips the whole reading copy.     |
| A new ability in the prose card editor (`=`)            | That editor first (it doesn't exist yet), with Snapshot as a row in it, plus `gs` and a cabinet button | Today `=` opens the generic property editor. On a note without a `title:`, it even starts typing into that key. |
| A "Snapshots" cabinet                                   | Kept, and derived. Nothing is stored in the note. It lists the three existing PDFs on day one.         | `decisions:prose-notes-are-owned-prose`.                                                                        |
| Parallel with `bob-cli-x5`                              | Parallel with **`bob-cli-xs`**                                                                         | `x5` is a Bob Refs picker task. `xs` is the Prose Albums epic that came from `^zettel-albums`.                  |
| _(added)_                                               | Labels, word deltas, a read-only view, and "what changed"                                              | A list of dates doesn't help anyone pick a version.                                                             |
| _(added)_                                               | Prose PDFs with a proper masthead and working footnotes                                                | Today the post's footnotes print as literal `[1]: TODO…` text.                                                  |
| _(left out)_                                            | Restore in place, automatic snapshots, deleting or pruning versions                                    | Git is already the autosave. A version is something Bryan chose to keep.                                        |

## The report's open questions

A plan takes at most five decisions, and two go to memory. The three with the most
visible results are decisions above. The rest use the report's default, and feedback can
change any of them.

| Report question                                | Outcome                                                                       |
| ---------------------------------------------- | ----------------------------------------------------------------------------- |
| 1. What the opt-out leaves behind              | Decision `opt_out`                                                            |
| 9. `bob ref create` keeps the text too         | Decision `ref_create_archives`                                                |
| 8. Recover v1 to v3 from git                   | Decision `recover_history`                                                    |
| 2. Hidden or visible storage                   | Hidden. The version sheet pays back the lost convenience.                     |
| 3. The cabinet's name                          | Snapshots                                                                     |
| 4. Show `v1…vN`                                | Yes. Computed for display, never stored, never in a filename.                 |
| 5. How much of the `=` editor to build         | All four settings                                                             |
| 6. The direct key                              | `gs`. It isn't mapped in the vimrc today.                                     |
| 7. Preview by default, `-w` to write           | Yes, like `extract` and `inline`                                              |
| 10. Offer to cancel an unread, superseded task | Not in this epic. The sheet only mentions that the last copy is still unread. |

> [!decision] opt_out = born_done The second button reads **Snapshot, no task** and the
> CLI option is `-n/--no-reading-task` instead of `-m/--markdown-only`. It prints and
> files exactly like the default mode, but with `status: read`, so the task arrives
> checked off. It takes as long as a render. `reading_copy` confirms that intake files a
> settled task for `-s read`, and fixes that if not. `snapshot_write` still builds the
> text-only writer, as the internal first half of both modes. The row chip reads
> `✓ 0 notes`, and the manifest's `mode` is `reading` or `reading_done`. The `xs.13`
> suggestion below is dropped.

## Where the code corrects the report

1. **Shared names would break rereads.** The report gives each archive a `ref create`
   name such as `sase_blog_contents_261213`. If a Markdown-only version takes that name,
   the day's first PDF becomes `…_261213__v2`. With no earlier reading to link to, the
   reread engine treats that as a new family root, and the next one becomes `__v2__v2`.
   So archives get their own ids, and reference names stay exactly as they are today.
2. **There is no rename hook to reuse.** I found none, though I didn't search
   exhaustively. So archive folders never move, and the link to a renamed note is worked
   out when reading.
3. **Git could change the saved bytes.** The vault's `.gitattributes` starts with
   `* text=auto eol=lf`, which would rewrite a CRLF original and break its hash on other
   hosts. The store needs a `-text` line there as well as the `.gitignore` line.
4. **The card's data comes from `bob prose format --stdin`**, not `bob prose outline`.
   The new data has to ride on that plan, and Bob Prose has to pass it on. Today it
   drops keys it doesn't know.
5. **`bob prose snapshots diff` can't exist.** `bob prose snapshots [NOTE]` takes a note
   there, so a note named `diff` would be ambiguous, and `cli_rules.md` forbids the
   shape. It becomes `bob prose diff`.
6. **Two cabinet numbers shift.** Above Outline, the new cabinet leaves Outline first
   for `--`. But on a note that has snapshots, the Prose and Beats cabinets move up by
   one. The report said every number keeps its meaning.
7. **`bob ref create` can't report a write as JSON.** `-j` is dry-run only, so the new
   command returns its own typed result.

I confirmed that the recorded hashes of all three existing copies match vault commits
(`cbbbee6f0`, `b755e3169`, `8ae2aebb9`). I built and tested nothing.

## Governing decisions

- `decisions:prose-notes-are-owned-prose`: bob writes nothing into the note. History is
  derived.
- `decisions:reference-sources-are-preserved-write-once`: the same promise, extended to
  the authored text. The existing `source.md` is processed print input, not the note.
- `decisions:cabinets-absorb-catalogs-at-render-time`: the cabinet is derived, hides
  nothing and has no inner scroller.
- `decisions:card-editors-cover-authored-type-fields`: `=` must cover the prose keys.
  This closes the prose half of `prose-notebook-contracts`.
- `decisions:reference-parent-is-projected-eagerly` and
  `decisions:references-are-ingested-at-birth`: a reading copy goes through existing
  intake, with a task and a parent, or isn't made at all.
- `decisions:reference-ids-follow-file-stems` and
  `decisions:reference-renames-keep-identity`: reference names and rename rules are
  untouched.
- `decisions:open-pdf-writes-are-coordinated`: PDFs are written only by existing intake.
- `decisions:code-copy-reads-render-time-catalog`: never reconstruct the source from a
  rendered copy.
- `decisions:tree-notes-walk-sibling-rings`: saved copies stay out of every walk.
- `decisions:q-and-ctrl-bracket-mirror-esc`: both sheets close with Esc, `q` and
  Ctrl+`[`. In the label field, `q` types a letter.
- `decisions:mac-capture-is-a-thin-client`: Bob Mac Capture needs no change.
- `decisions:bob-cli-releases-ride-a-daily-train`: every change is additive, so no `!`.
  Never edit the `Cargo.toml` version or `CHANGELOG.md`.

## Design principles

1. **Intuitive: the button says what you get.**
   - Two outcomes are two buttons, each with a plain sentence. There is no checkbox
     whose state has to be remembered.
   - The sheet shows the real next version, the real difference and the real destination
     before anything is written.
   - The everyday path is `gs`, Enter.
2. **Reliable: "kept" is only said once it's true.**
   - The text is written, read back and checked before anything else happens.
   - Everything after that works from the saved copy and can be retried.
   - No step needs the network, and none asks Bryan to repair anything.
3. **Beautiful: a quiet shelf of versions, not a dashboard.**
   - One line per version. Alignment does the work, not boxes.
   - One hue, the note's own. No badges for normal states.
   - No cabinet until there is a version to show.

## The contract

Two words carry the whole feature. A **version** is the kept text. A **reading copy** is
the PDF, reference note and task printed from it. A version can exist without a reading
copy.

### The store

```text
.bob/prose-snapshots/sase_blog_contents/2026-12-13_2012--7b3b486abb87/
    original.md      the note's exact bytes
    snapshot.json    the manifest
```

- **Folder name.** The note's stem, then local capture time to the minute, then the
  first 12 digits of the text's SHA-256. Two hosts can't collide unless they kept the
  same text in the same minute, and then the content is the same.
- **Manifest.** `schema_version`, `id`, `note` (vault path), `note_created` (the note's
  `created:`, if any), `captured` (with offset), `label`, `words`, `sha256`, `host`,
  `mode` (`reading` or `markdown_only`), and `recovered` (a git commit) when it applies.
- **Write-once.** No code path edits or deletes a published version. A label can't be
  changed later.
- **Publishing.** Write into a sibling folder ending in `.tmp` (the vault already
  ignores those), sync, read back, compare hashes, then rename into place. A short local
  lock covers "check the latest, then publish", never the render. If the folder already
  exists with the same content, that is success.
- **Git.** After publishing, try the vault sync lock without waiting. If it's free, make
  one local commit of just those two files. If not, the next vault sync picks them up.
  Either way the version is already kept.
- **Not archived:** images and embedded notes. They are read when the version is
  displayed or printed. The docs say so.

### The history

One module computes it, and every surface reads it. The plugins never recompute it.

- **A version is its text.** Reading copies attach to the version with the same hash, as
  recorded in the reference store's `source_note_sha256`. If several versions share a
  hash, use the latest one kept at or before that reading. Failing that, use the next
  one after it, but only if nothing else was kept or printed in between. One version can
  have several reading copies.
- **A reading copy whose text wasn't kept** is still a row, marked `text not kept`. It
  opens its reference and can't be compared.
- **Order and numbers.** Rows sort by time, then id. `v1…vN` is that position. Commands
  accept `v3`, `latest` or an id. Programs use ids, because numbers shift when an older
  version syncs in from another host.
- **Renames.** A version belongs to the note at its recorded path. If no note is there
  now, it belongs to the one prose note with the same `created:` stamp. No match, or
  more than one, leaves it unattached, and `bob ref doctor` lists it. (`word_of_day` has
  no `created:`, so this case is real.)
- **Damage.** A missing manifest still shows the date and hash from the folder name.
  Text that fails its hash shows `damaged` and is never displayed, printed, compared or
  repaired from the live note.

### What one request does

| Text since the latest version                | Snapshot + reading task                                  | Markdown only                         |
| -------------------------------------------- | -------------------------------------------------------- | ------------------------------------- |
| Changed, or no version yet                   | Keeps a new version, then prints it                      | Keeps a new version                   |
| Unchanged, and it has no reading copy        | Prints the existing version. Nothing new is kept.        | Writes nothing and names that version |
| Unchanged, and it already has a reading copy | Writes nothing and names that copy. `-a` prints another. | Writes nothing and names that version |

A reading copy counts as existing while it is being printed, while it is queued, and
when another host made it but its reference hasn't synced here yet. The reference
store's entry and the manifest's `host` tell these apart. Otherwise Retry on a second
machine would file the same reading twice.

### Commands

```text
bob prose snapshot NOTE          preview; -w writes
  -a, --again              print another reading copy of unchanged text
  -b, --bob-dir PATH
  -e, --expect SHA256      refuse if the file on disk isn't this text
  -f, --format human|json
  -l, --label TEXT         one line
  -m, --markdown-only      keep the text; no PDF, reference or task
  -P, --parent NOTE        where the reading task goes
  -r, --recover            keep the text of older reading copies, from vault git
  -s, --snapshot VERSION   print a reading copy of a version already kept
  -w, --write

bob prose snapshots [NOTE]       read-only history
  -p, --print VERSION      write that version's exact text to stdout

bob prose diff NOTE [FROM] [TO]  read-only; default is latest → the live note
  -s, --stdin              compare against this buffer instead of the saved note
```

- **Conflicts.** `-m` can't be combined with `-a`, `-P`, `-r` or `-s`. `-r` takes only
  `-b`, `-f` and `-w`.
- **Parent.** The default is where the newest reading copy's task lives, which is
  `sase_blog_v1_draft` today. Plain `ref create` would use `sase_blog` on a new day. If
  that project has closed, fall back to the existing resolver and say so.
- **Exit codes.** 0 when everything asked for is done or was already true. 1 when the
  version was kept but the reading copy wasn't. 2 when nothing was written.
- **Export** is `bob prose snapshots NOTE -p v2 > draft.md`.

### JSON

`bob prose snapshot -f json` returns, for previews and writes:

```json
{
  "schema_version": 1,
  "command": "prose.snapshot",
  "written": true,
  "note": "sase_blog_contents.md",
  "version": {
    "id": "2026-12-13_2012--7b3b486abb87",
    "ordinal": 4,
    "created": true,
    "sha256": "7b3b486abb87…",
    "words": 1435,
    "words_delta": -1,
    "label": null
  },
  "reading": {
    "state": "filed",
    "ref": "ref/notes/sase_blog_contents_261213__v3.md",
    "task": { "note": "sase_blog_v1_draft.md", "block_id": "…" },
    "error": null
  },
  "sync": "committed",
  "warnings": []
}
```

- `reading.state` is one of `would_file`, `filed`, `queued`, `exists`, `elsewhere`,
  `failed`, `busy` or `skipped`. `failed` carries a code and bob's own sentence.
- While writing, one JSON line goes to **stderr** as soon as the text is verified:
  `{"event":"version_kept","id":"…","ordinal":4}`. This is what lets the first toast
  appear early. A reader that misses it loses only that toast.

`bob prose format` and `bob prose outline` plans gain an optional `snapshots` object,
only when the note has history. It holds `versions[]` (id, ordinal, captured, label,
words, words_delta, mode, `text` state, `readings[]` with each reference's path) and
`live` (`changed`, `words_delta`), computed from the buffer bob was given. Plan
`schema_version` stays 1. New commands get catalog entries. Three capabilities let the
plugins follow along: `prose_snapshots_v1` for the cabinet, `prose_snapshot_write_v1`
for the sheet and `prose_diff_v1` for the changes views.

## The Obsidian experience

Desktop only. Cards paint from the plan Bob Prose already caches on open and save, so no
paint starts a process. Without the capability, nothing new appears and the old command
works as it does today.

### The Snapshot sheet

- **Doors.** `gs` in Vim normal mode, the Snapshot row in the `=` editor, the cabinet's
  `＋ Snapshot`, and **Snapshot this prose note** in the palette and Command Mode. The
  existing "Snapshot note to Highlights" command, and its closed-tasks variant, open
  this sheet when the active note is prose. On every other note they are unchanged.
- **On open** it saves the buffer, runs the preview, and focuses the label. The layout
  appears at once and the numbers fill in, so nothing jumps.
- **Task** shows where the reading task will go. **change** opens the existing area and
  project picker, and the choice applies to this snapshot only.
- **Saving.** On submit it saves again and passes that text's hash with `-e`. If the
  save fails or the file differs, nothing is written, the label stays, and the sheet
  says why.
- **Closing.** The sheet closes when the text is kept, not when the PDF is done. Focus
  goes back to the same caret.
- **Unchanged text.** The sheet says `Unchanged since v3, 5h ago.` Its first button
  becomes **Create reading task for v3**, or **Print v3 again** if v3 already has a
  copy. Markdown only is disabled, with `Nothing new to keep` under it.
- **An unread earlier copy** gets one quiet line: `v3's reading copy is still unread.`

| Moment                  | Toast                                           |
| ----------------------- | ----------------------------------------------- |
| Text verified           | `v4 kept`                                       |
| PDF and task filed      | `v4 ready to read` with **Open**                |
| Intake busy or waiting  | `v4 kept · waiting to file`                     |
| Render or filing failed | `v4 kept · reading copy failed` with **Retry**  |
| Text not kept           | No toast. The sheet stays open with the reason. |

**Retry** runs `bob prose snapshot NOTE -s <id> -w`. It prints the saved text, even if
the note has changed since.

### The Snapshots cabinet

- **Where.** Kind `snapshots`, rank 58, just above Outline. Closed by default. Absent
  until the note has a version.
- **Closed header.** Latest version, its age, and the drift since:
  `v3 · 5h ago · −1 word`. Same word count but different text reads `edited`. No
  difference shows nothing.
- **Rows.** Newest first, five of them, then **Show older (n)**. Each has the number,
  date, label, words, change from the version before it, and a chip.
- **The chip** opens the reference, where the comments are. It reads the reference
  note's live status and comment count, so finishing a reading updates it without
  running bob.

| Chip                     | Meaning                                                                  |
| ------------------------ | ------------------------------------------------------------------------ |
| `○ to read`, `◐ reading` | The reading task is open                                                 |
| `✓ 9 notes`              | Read, with that many comments                                            |
| `md only`                | Kept without a reading copy, on purpose. Offers **Create reading task**. |
| `no reading copy`        | One was asked for and didn't happen. Offers **Retry**.                   |
| `printing…`              | The reading copy is being made now                                       |
| `waiting to file`        | The PDF is queued on this host                                           |
| `not here yet`           | Another host made it, and its reference hasn't synced. No Retry.         |

- **Selecting a row** opens the version sheet. A `text not kept` row opens its reference
  instead, and its tooltip says why.

### The version sheet

```text
v2 · Dec 13 · 08:37 · 1,397 words                          ✓ 9 notes  ↗
[ Full text ]  Changes since  Changes in                  Copy Markdown
────────────────────────────────────────────────────────────────────────
## 3.2 Memory                                                 +18  −4
… SASE agents share a ~~folder~~ **glossary** they can query …
────────────────────────────────────────────────────────────────────────
Unchanged: Introduction · 1 · 2 · 3 · 3.1 · 4 · 5 · 6
```

(The text in this mock-up is made up.)

- **Full text** renders the saved Markdown in the note's reading style. It's read-only
  but selectable. **Copy Markdown** copies the exact source.
- **Changes since** compares this version with the note now. **Changes in** compares it
  with the version before it.
- **Diff rules.** Group by section. Name sections as they read now. Fold unchanged
  sections into one line. Never show bob's own section renumbering as a change. Show a
  moved section as moved, not as deleted and added. Mark additions and deletions by more
  than color.
- **Keys.** Tab changes view, `[` and `]` step through versions, `y` copies, and Esc /
  `q` / Ctrl+`[` close. Each has a visible control.

### The `=` editor on a prose note

Title, Summary, Lives under, Section numbers, then a Snapshot row that opens the sheet.

- It always opens on the list. A missing `title:` shows as an empty Title row, never as
  a focused input.
- **Lives under** accepts an area, an open project or another prose note. It refuses
  cycles.
- **Section numbers** writes the key and then has Bob Prose format the note, so the
  headings follow in the same gesture.

## Reliability

Each row becomes at least one test, in the phase named.

| Situation                                         | What must happen                                                                              | Phase                               |
| ------------------------------------------------- | --------------------------------------------------------------------------------------------- | ----------------------------------- |
| The buffer can't be saved                         | Nothing is written. Old disk text is never kept as if it were new.                            | `snapshot_write`, `snapshot_sheet`  |
| The note is edited during the render              | The saved text and the PDF both match the moment of the gesture                               | `reading_copy`                      |
| The render or filing fails                        | The version stays. Exit 1, a typed reason, and Retry works.                                   | `reading_copy`, `snapshot_sheet`    |
| Double Enter, or two processes at once            | One version, and at most one reading task. The second caller gets `busy` or `exists`.         | `reading_copy`, `snapshot_sheet`    |
| Bob is killed at any point while publishing       | Either a complete version or none. Leftover `.tmp` folders are harmless and listed by doctor. | `snapshot_store`                    |
| The read-back doesn't match                       | No version, no success message, no reading task                                               | `snapshot_store`                    |
| Intake has to queue                               | `waiting to file`, with no invented reference or task                                         | `reading_copy`, `snapshots_cabinet` |
| Another host printed it and hasn't synced         | `not here yet`. Nothing is printed twice unless `-a` asks for it.                             | `reading_copy`, `snapshots_cabinet` |
| Nothing changed                                   | No new version                                                                                | `snapshot_write`                    |
| The result is lost (Obsidian reloads mid-render)  | The next paint shows the true state from bob's history                                        | `snapshot_sheet`                    |
| The note is renamed or moved                      | Its history follows                                                                           | `snapshot_store`                    |
| A saved text is damaged                           | Shown as damaged. Never repaired from the live note.                                          | `snapshot_store`                    |
| A reference is renamed or deleted                 | The version is unaffected. The chip follows, or goes away.                                    | `snapshot_store`                    |
| Vault git is missing the manifest or `-text` line | The snapshot still works locally and warns, naming the exact line                             | `snapshot_write`                    |
| The sync lock is held, or the host is offline     | The version is kept at once and syncs later                                                   | `snapshot_write`                    |

## Budgets

Record real numbers in each phase's closing note.

| Surface                                    | Budget                                                            |
| ------------------------------------------ | ----------------------------------------------------------------- |
| `bob prose snapshot -m -w` on the post     | Text verified within 100 ms. The whole command within 250 ms p95. |
| The added `snapshots` data on a prose plan | At most 25 ms p95 on the live vault (1,540 reference notes)       |
| Any card on a note that isn't prose        | No added work                                                     |
| A default snapshot                         | At most 200 ms slower than today's `bob ref create` of that note  |
| Opening the sheet                          | Layout in the next frame, numbers within 300 ms                   |

## Working beside `bob-cli-xs`

Prose Albums is live, with phases xs.3 to xs.13 running. Only three steps here wait for
it. Everything else starts now and rebases over it.

| This step                                     | Waits for | Why                                                      |
| --------------------------------------------- | --------- | -------------------------------------------------------- |
| Registering the cabinet (`snapshots_cabinet`) | `xs.7`    | Beats edits the same registry, defaults and card host    |
| Mapping `gs` in the vimrc (`snapshot_sheet`)  | `xs.10`   | It adds `gb` beside it                                   |
| Memory and live acceptance (`finish`)         | `xs.13`   | It edits the same two glossary entries and the real post |

- Check with `sase bead read`. Build everything else first, and only then wait with
  `/sase_monitor`.
- Expect small conflicts with `xs.4` in `props/editor_coverage.rs`, and with `xs.6` in
  the prose CLI. Whoever lands second rebases.
- **A good first use.** `xs.13` deletes 71 arrow lines from the post. When
  `snapshot_write` lands, if `xs.13` is still open, add a note to that bead suggesting
  `bob prose snapshot sase_blog_contents -m -l "Before retiring the arrow lines" -w`
  just before its edit. Neither epic waits for the other over this, because git has the
  text anyway.

## Phases

Each phase agent reads this whole plan first. Shared rules:

- **bob-cli phases** read `cli_rules.md` and `docs.md` with `/sase_memory_read` before
  touching commands or docs. They finish with `just check`, update the docs they make
  wrong, and run `just docs-gen` and `just docs-check`.
- **bob-plugins phases** open the repo with `/sase_repo` and read its `AGENTS.md`. They
  edit `src/` fragments (at most 1000 lines, registered in `fragments.json`), never a
  generated `main.js`. `bob-project-tasks` is the exception: its `main.js` is written by
  hand. They finish with `npm run build`, `npm test`, the docs scripts, a manifest bump,
  then `bob plugins sync`. If that refuses to overwrite, stop and report. Never pass
  `-F`.
- **Tests use scratch vaults.** No phase writes a snapshot to the live vault before
  `finish`.

| Starts                                               | Phases                                           |
| ---------------------------------------------------- | ------------------------------------------------ |
| At once                                              | `print_profile`, `snapshot_store`, `prose_props` |
| After `snapshot_store`                               | `snapshot_write`, `snapshots_cabinet`            |
| After `prose_props`                                  | `prose_editor`                                   |
| After `snapshot_write`                               | `reading_copy`, `version_tools`                  |
| After `reading_copy`, `prose_editor` and the cabinet | `snapshot_sheet`                                 |
| After `version_tools` and the cabinet                | `version_changes`                                |
| After everything                                     | `finish`                                         |

The cabinet ships before the sheet on purpose. It is useful alone, because it shows the
three existing copies.

### Phase `print_profile` (bob-cli)

- **Kind.** Add `NoteKind::Prose` in `note_snapshot/classify.rs` for `[[prose]]` and
  legacy `[[article]]` notes. The masthead in `plan.rs` shows a `PROSE` kicker and the
  note's `summary:` as the dek.
- **Heading.** Drop the generated `Content` heading for prose. The opening runs straight
  from the masthead.
- **Footnotes.** References and definitions currently print as literal text, partly
  because `match_caret_residue_label` in `obsidian.rs` takes them for block ids. Model
  both in `view.rs` and print real footnotes. Cover named labels, repeated references, a
  reference with no definition, inline `^[…]`, and labels in code.
- **Other note kinds** keep byte-identical projected Markdown, apart from footnotes that
  now print correctly. Prove it with goldens taken first.
- **Proof.** Render the real post to a path outside the vault, review the pages as
  images, and attach the first page and a footnote page. Then record the fix on
  `bob-cli-87`, note 17.
- **Docs.** `docs/highlights-create.md`.

### Phase `snapshot_store` (bob-cli)

- **Store.** A new module under `src/native/prose/`. Build on the write-once helpers
  behind `highlights_ref/source_store.rs` instead of a second set. `BOB_NOW` controls
  time in tests.
- **History.** As specified above, in one module with no printing. Keep the reference
  scan within its budget. If reading 1,540 note headers is too slow, narrow it by
  evidence and say how.
- **Surfaces.** `bob prose snapshots`, with and without a note, human and JSON, and
  `-p`, which exits 2 rather than print damaged text. The optional `snapshots` object on
  format and outline plans. Catalog entries, completion for notes and versions, and
  `prose_snapshots_v1`.
- **Doctor.** Add rows to `bob ref doctor` for damaged text, unattached or ambiguous
  versions, leftover staging folders, and missing vault git lines.
- **Tests.** Property tests for history: stable order, every version and reading copy
  listed once, the same result whatever order hosts sync in. Same text kept twice with
  another version between. A kill at each publishing step. Notes with and without
  `created:`.
- **Proof.** On the live vault, read-only: `bob prose snapshots sase_blog_contents`
  lists the three existing copies as `text not kept`, with the right dates and comment
  counts.
- **Docs.** `docs/prose.md`, a store section in `docs/vault-git-sync.md`, and
  `docs/reference/json-outputs.md`.

### Phase `prose_props` (bob-cli)

- **Contract.** Add Prose to the props roles and the four settings under
  `props/contract/`, the way the reference contract was wired in. Publish
  `props_prose_contract_v1`.
- **Parents.** `contract/parent.rs` treats every parent that isn't a project as an area.
  Add the prose rule: an area, an open project or another prose note, with no cycles.
  Reuse what `bob prose adopt` and the prose tree already check.
- **Coverage.** Move the four `props.prose.*` rows in `editor_coverage.rs` from
  `Deferred` to `setting.set`. The notebook rows stay deferred.
- **Tests.** Each setting set, cleared and undone to the original bytes; each refused
  parent; a title with quotes and emoji; a note with no frontmatter keys but `type`.
- **Docs.** `docs/props.md`.

### Phase `snapshot_write` (bob-cli)

- **Command.** `bob prose snapshot` with `-w`, `-l`, `-m`, `-e`, `-f` and `-b`, as
  specified. Until `reading_copy` lands, running it without `-m` exits 2 and says
  reading copies aren't available yet. `prose_snapshot_write_v1` is published only by
  `reading_copy`, so no plugin sees half a feature.
- **Refusals.** A note that isn't prose (naming `bob prose adopt`), a mismatched `-e`
  hash, a label with a line break, and a `_conflicts/` copy.
- **Freeze.** Read the file once. The hash, word count and archive all come from that
  one read. The word count matches the Prose Card's.
- **Vault lines.** As the last step, add these to the live vault, each with a short
  comment in the style of its neighbours. This is the phase's only live edit.
  - `.gitignore`: `!/.bob/prose-snapshots/**/*.json`, beside the other `.bob` lines.
  - `.gitattributes`: `.bob/prose-snapshots/**/original.md -text`.
- **Tests.** The "what one request does" table, the warning when either line is missing,
  a held sync lock, a CRLF note that survives a clone with its hash intact, and a
  published version that no later command changes.
- **Docs.** `docs/prose.md` § Snapshots, and the JSON reference.

### Phase `reading_copy` (bob-cli)

- **The seam.** Let the vault-note route in `highlights_ref/create.rs` take frozen bytes
  plus note identity instead of reading the live note. `SourceStore` in `classify.rs`
  already caches bytes by path, so seed it there. Everything downstream, including the
  recorded `source_note_sha256`, then sees the saved text.
- **Filing.** Call existing intake and map its typed outcome to `reading.state`. Never
  parse printed text. The route always uses reread mode internally, so same-day naming
  stays exactly what `bob ref create -f` does.
- **Parent.** The newest reading copy's task home, then the existing resolver.
- **Once only.** A lock per version, held during the render and kept in host-local
  state, makes a second request return `busy`.
- **Retry.** `-s` and `-a` as specified. Then publish `prose_snapshot_write_v1`.
- **Tests.** The note edited, renamed or deleted mid-render; a failed XeLaTeX run
  followed by Retry; a queued intake; a new day with a sticky parent; a closed sticky
  parent; and three snapshots in one day, where a Markdown-only one comes first and the
  reference names stay `_261213`, `__v2`.
- **Docs.** `docs/prose.md`, `docs/highlights-create.md` and `docs/ref.md`.

> [!decision] ref_create_archives = yes_archive `bob ref create` on a prose note, plain,
> `-f` or `-f overwrite`, first keeps the text if it's new, and prints one extra line
> naming the version. Its dry run says what it would keep. Other note types are
> unaffected, and so is `-o` to a path outside the library. If the archive can't be
> written, the command warns and still makes the PDF, because it must not get less
> reliable than it is today.

> [!decision] ref_create_archives = no_archive Leave `bob ref create` alone. Its copies
> still appear in the history, as `text not kept` unless their text was already kept.

### Phase `version_tools` (bob-cli)

- **Diff.** `bob prose diff` compares saved text, or saved text and the live note or
  buffer. It uses the prose section model and the `similar` crate, already a dependency.
  It follows the version sheet's diff rules. JSON gives each section's state, word
  counts, and insert, delete and equal runs. Publish `prose_diff_v1`. Human output is
  colored, and readable without color.
- **Recover.** `bob prose snapshot NOTE -r` finds reading copies marked `text not kept`,
  walks the note's git history (following renames), and matches SHA-256 exactly. It
  archives each match at the reading copy's own time, with the commit recorded. Preview
  by default, safe to run twice, and never a nearest guess. An unmatched copy is
  reported and left alone.
- **Tests.** Renumbered, renamed, moved, split and deleted sections; edits only inside a
  code block or footnote; emoji and combining characters; and recovery with two matches,
  no match, and a shallow clone.
- **Docs.** `docs/prose.md`.

### Phase `prose_editor` (bob-plugins)

- **Routing.** `=` on a prose note opens the new editor when bob publishes
  `props_prose_contract_v1`, and today's editor otherwise. Follow the reference note
  editor's routing (`249v`) and the capability table (`298v`).
- **Size limit.** `298v` and `298f` are within 25 lines of the 1000-line cap, so new
  code goes in new fragments.
- **Title trap.** `249n` opens the editor with `key: "title"`, and `298z` then starts
  typing when that key is missing. The new route opens on the list.
- **Section numbers.** After the write, ask Bob Prose to format the buffer. If that
  fails, the key stays and the sheet says the headings will follow on the next format.
- **Snapshot row.** Leave it to `snapshot_sheet`.
- **Tests and docs.** Each setting, an older bob, a note without a title, undo; the
  Prose Card and property editor pages.

### Phase `snapshots_cabinet` (bob-plugins)

- **Data.** Let Bob Prose pass `snapshots` through `api.prose` (`035-plugin-look.js`
  keeps only the outline today). A plan without it, or with a shape the decoder doesn't
  accept, means no cabinet and no error.
- **Cabinet.** The kind in `240wa`, its defaults in `240wn`, and a derived provider
  modelled on `241tc`. Chips read live reference frontmatter from the metadata cache.
- **Version sheet.** The shell, Full text, Copy Markdown, and stepping between versions.
  Text comes from `bob prose snapshots -p` when the sheet opens.
- **Left for `snapshot_sheet`:** the `＋ Snapshot` button, Retry, and Create reading
  task.
- **Wait for `xs.7`** before the registry and host edits only.
- **Tests.** One version, five, six and fifty; each chip; a damaged row; a long label; a
  narrow pane; numbering with and without Prose and Beats; `--` still opens Outline;
  other notes unchanged.
- **Docs.** Prose Card and cabinets pages.

### Phase `snapshot_sheet` (bob-plugins)

- **Service.** In Bob Prose, which already owns buffer saves and streams bob's stderr.
  One request at a time per note. It outlives the sheet, refreshes the cached plan when
  done, and after a lost result rereads the history instead of guessing.
- **Sheet and toasts.** As specified, in Bob Ledger Tools beside the card. Shift+Enter
  works from the label field. Both buttons are ordinary focusable buttons.
- **Doors.** The `=` row (follow `propertyEditorProjectEntries`), the cabinet button and
  its chips' actions, the command, its Command Mode row, and the reroute in
  `bob-project-tasks`. Its other note types keep their behavior.
- **`gs`.** Map it in the vault's `obsidian_vimrc.md` next to `gy`, after `xs.10`.
  Confirm first that CodeMirror's Vim mode has no `gs` of its own.
- **End-to-end.** A new `scripts/obsidian-prose-snapshots-e2e.cjs` on a temporary vault,
  with bob built from master. Cover both outcomes, unchanged text, a failed render then
  Retry, typing during the render, and a reload mid-render. Assert that the **note's
  bytes never change**. Take light and dark screenshots, then fix what reads as noisy.
- **Docs.** A Snapshots section on the Prose Card page, plus the Bob Prose and Bob
  Project Tasks pages.

### Phase `version_changes` (bob-plugins)

- **Views.** Changes since and Changes in, from `bob prose diff -f json`. Changes since
  sends the live buffer with `--stdin`, so unsaved words count.
- **States.** `No changes since this version.` Also the first version, a neighbour whose
  text wasn't kept, and a damaged neighbour. Each is one plain sentence.
- **Tests and docs.** Extend the end-to-end script. Review both themes, and check that
  changes read correctly in grayscale.

### Phase `finish` (live vault, all repos)

1. **Deployed.** Read `tailnet.md`. `scripts/dev/bob-host-currency` passes on athena,
   apollo and the Mac, with the landed bob-cli commits and a `--plugin` marker for each
   changed plugin that only this epic ships. Wait with `/sase_monitor` if a host lags.
2. **History.** See the decision below.
3. **The real post.** After `xs.13`, open `sase_blog_contents` in Obsidian. Check that
   the history is right, `--` opens Outline, and Changes since reads well. The note's
   bytes must be the same before and after.
4. **The Mac.** Only 1 of the 16 existing note PDFs was made there, so it is the least
   proven path. Run both outcomes there on a scratch vault holding a copy of the post.
   Then check that a version made on athena arrives on the Mac with its hash intact: the
   ones recovered in step 2, or one from a scratch clone if nothing was recovered.
5. **A forced failure**, on a scratch vault: break `BOB_XELATEX_COMMAND`, see the
   version kept, restore it and Retry.
6. **Memory.** Apply only the accepted memory decisions, through `/sase_memory_write`.
7. **Hand off.** Give Bryan the measured budgets, the screenshots and the follow-ups.
   The first new version of the post is left for Bryan to make.

> [!decision] recover_history = recover Run `bob prose snapshot sase_blog_contents -r`,
> check that it proposes exactly `cbbbee6f0`, `b755e3169` and `8ae2aebb9` for the
> `261212`, `261213` and `261213__v2` copies (or other commits holding the same bytes),
> then add `-w`. Those rows can then be read and compared.

> [!decision] recover_history = leave Don't run it. The three rows stay `text not kept`.
> The command still exists for later.

## Memory

All memory edits happen in `finish`, after `xs.13`, and only as these decisions allow.
Both are off by default, because the request didn't ask for memory changes. When one is
off, record a `PROPOSED FOLLOW-UP:` note as `/sase_memory_write` directs.

> [!decision] card_glossary_fixes Leaving this off leaves two entries out of date:
>
> - **`glossary:prose-card`** describes `=` as opening the editor focused on `title`.
>   This epic replaces that with the Prose editor. Also add the Snapshots cabinet.
> - **`glossary:cabinet`** lists each card's cabinets. Add Snapshots to the prose
>   card's.
>
> Start from the text `xs.13` leaves behind.

> [!decision] snapshot_memory Both are additions.
>
> - **`glossary:prose-snapshot`** (aka prose version, reading copy): a chosen,
>   write-once copy of a [[prose-note]]'s exact text, optionally with a reading copy
>   printed from it. Its `vN` is a computed position, never stored. Not a git commit,
>   not a [[ref-note]], and not the `source.md` beside one.
> - **`decisions:prose-snapshots-are-archive-first`**: the exact text is kept write-once
>   under `.bob/` before anything is printed. Reading copies are optional and printed
>   from the kept text. Bob writes nothing into the note. Rejected: copying after
>   `ref create`, a visible folder, archives named like references, a stored catalog,
>   and references without tasks. Reopens if reading old versions in a split pane or on
>   mobile turns out to matter.

## Follow-ups, not in this epic

- **Offer to cancel a superseded, unread reading task** when a newer copy is printed.
  Off by default.
- **Restore a version**, with a preview and a safety snapshot first.
- **Open a version beside the note** in a split pane, if the sheet proves too small.
- **JSON results for real `bob ref create` runs**: already open as `bob-cli-5h`.
- **The notebook half of `prose-notebook-contracts`** stays deferred.
- **Snapshots for other note types.** The store doesn't rule it out, but nothing needs
  it yet.

## Not doing

- No text, key or section written into a prose note.
- No automatic snapshots, no pruning, no delete command.
- No references without tasks, and no `--no-task` on `bob ref create`.
- No visible snapshot folder, git tags or branches.
- No filter for the post's arrow lines in PDFs. `xs.13` removes the lines.
