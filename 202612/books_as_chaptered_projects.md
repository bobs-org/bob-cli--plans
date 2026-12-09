---
tier: epic
title: Books as chaptered projects
goal: "Every new `books` reference is born with a book project whose `^prj` is the
  book's single reading task and whose residents are one chained chapter task per
  readable unit; the reference note shows a live chapter catalog (read / up next /
  blocked); Four Thousand Weeks is promoted in place and a PDF book is filed the same
  way.

  "
phases:
  - id: outline
    title: "Phase outline: book outline model and chapter sources"
    depends_on: []
    size: medium
    description:
      "outline: shared BookOutline model and classifier with Audible, PDF /Outlines, and
      authored sources, chapters.json schema, and a Chapter outline section in the
      create dry run."
  - id: birth
    title: "Phase birth: book project birth at the shared layer"
    depends_on:
      - outline
    size: large
    description:
      "birth: every books reference is born with a settled book_<id> project, chained
      #chapter tasks, the ref note Chapters catalog, chapters.json, and -c / -W flags."
  - id: state
    title: "Phase state: reading state, JSON, and `bob ref today`"
    depends_on:
      - birth
    size: medium
    description:
      "state: chapter-derived book reading state, additive book JSON on list/show/find,
      and bob ref today targeting the current chapter as the one ! break."
  - id: catalog
    title: "Phase catalog: Chapters projection upkeep, scan backstop, doctor"
    depends_on:
      - birth
    size: medium
    description:
      "catalog: highlights sync keeps the Chapters catalog current, bob ref scan heals
      it, and doctor warns on chapter-chain damage."
  - id: promotion
    title: "Phase promotion: overwrite promotion and chapter reconciliation"
    depends_on:
      - birth
    size: large
    description:
      "promotion: -f overwrite promotes a classic ^ref reading task into the book ^prj
      with link repair, and reconciles chapters without losing progress."
  - id: moves
    title: "Phase moves: reparent and rename book branches"
    depends_on:
      - birth
    size: medium
    description:
      "moves: reparent moves the book project, rename renames the ref/project pair, and
      residence vectors plus JS twins learn ^prj reading tasks."
  - id: plugins
    title: "Phase plugins: Chapters cabinet and queue kickers (bob-plugins)"
    depends_on:
      - state
      - catalog
    size: large
    description:
      "plugins: Ref Card Chapters cabinet with a proportional book spine, chapters
      callout CSS, #chapter mark, page jump, and one-row-per-book kickers."
  - id: docs
    title: "Phase docs: contract docs and glossary"
    depends_on:
      - state
      - catalog
      - promotion
      - moves
      - plugins
    size: medium
    description:
      "docs: docs/books.md contract, corrected reference docs, and the Book Project and
      Chapter Task glossary strands per the memory decisions."
  - id: verify
    title: "Phase verify: live verification in the vault"
    depends_on:
      - docs
    size: small
    description:
      "verify: promote Four Thousand Weeks, live-create Algorithms to Live By for Bryan
      to cancel, and dry-run the classifier on four hard PDFs."
decisions:
  finishing:
    ask: How should a book project finish once its last chapter closes?
    choices:
      explicit:
        "#hide lifts and the ^prj is offered as a project-finished pull-in; Bryan closes
        it"
      auto:
        Closing the last chapter also closes ^prj and marks the book read; new close
        writers
    default: explicit
    why:
      No Bob project auto-closes, and skipped chapters make "the last chapter" ambiguous
    answer: explicit
  project_stem:
    ask: What should a book project's note be named?
    choices:
      book_prefix:
        Name it book_<ref-id>.md at the vault root; the book shows in every chapter link
      parent_prefix:
        Name it <parent>_<ref-id>.md like capture sub-projects; stale after a reparent
    default: book_prefix
    why:
      The book, not its movable parent, is the stable identity; refuse on a name
      collision
    answer: book_prefix
  unnumbered_units:
    ask:
      Should substantive unnumbered units (introduction, afterword, appendix) get
      chapter tasks?
    default: true
    why:
      They are authored reading; one cancel skips any of them (Four Thousand Weeks -> 17
      tasks)
    answer: true
  glossary_terms:
    ask:
      Should the epic add Book Project and Chapter Task terms and align Reference Task
      and Note with them?
    memory:
      - glossary
    default: true
    requested:
      As a part of this change, we should add excellent new glossary terms for "chapter
      task" and "book project".
    answer: true
  decision_record:
    ask:
      Should the epic also record the report's new decision, books are read chapter by
      chapter?
    memory:
      - decisions
    default: false
    answer: true
proposed_by: bbugyi200.athena.research.6c.plan
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-09 11:13:02
status: wip
---

- **PROMPT:**
  [prompts/202612/books_as_chaptered_projects.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/books_as_chaptered_projects.md)

# Plan: Books as chaptered projects

## Source and verdict

Derived from the lead research report
`research:202612/books_as_chaptered_projects/books_as_chaptered_projects__final.md`
(read through its `file:explicit:9c1f401101fcbeca4755e475` snapshot because the label
does not resolve from this project). Verdict: **build it.** This plan adopts the
report's recommended design and its called-out requirement adjustments as the baseline;
it does not relitigate them. Where the code contradicts the report, the plan follows the
code (see "Where the code differs from the report").

## Outcome

- Filing any `ref_type: books` reference (Audible URL, `-t books` PDF, scan intake,
  capture jobs, Keep, Mac capture) creates **one book project** note. Its `^prj` line is
  also the book's only reading task (`#task #prj #ref`). Its residents are **chapter
  tasks**, one per readable unit, each depending on the previous one.
- Only one chapter per book is ever open and unblocked. The rest are Blocked, so they
  stay out of the morning walk, freshness, and the per-note Ready cap.
- The reference note gets a bob-owned `## Chapters` catalog that links every chapter
  task in reading order. Read / up next / blocked state is **painted live** (task-link
  rings and a Ref Card Chapters cabinet), never stored as glyphs.
- `-f overwrite` on an existing classic book **promotes** its old `^ref-<slug>` reading
  task into the new `^prj`, keeping `[created::]`, `[fresh::]`, relations, and inbound
  links.

## Requirement adjustments adopted from the research

These are deliberate departures from the original request, called out by the report and
kept here:

1. **Chapters in the ref note are a linked catalog, not checkboxes.** A Reference Note
   holds no open tasks. Structure is stored; state is painted.
2. **One reading task per book survives: the book project's `^prj`.** Chapter tasks
   never carry `#ref`, because the reference index allows one open owner per reference
   and raises `multiple_open_ref_tasks` otherwise.
3. **The chain is chapter-to-chapter only.** `^prj` never depends on its own chapters: a
   `^prj` dependency blocks every resident (`decisions:projects-block-from-prj-line`),
   so that edge would deadlock the book. Reading out of order needs no new mechanism:
   delete a Depends-On line, capture-link a later chapter
   (`decisions:capture-link-drops-blocking-deps`), or file with `-W/--whole-book`.
4. **Only readable units get tasks.** Parts, credits, copyright, contents, index, notes,
   bibliography, and publisher excerpts never do. Substantive unnumbered units
   (introduction, prologue, preface, foreword, conclusion, epilogue, afterword,
   appendix) do. Four Thousand Weeks yields 17 chapter tasks.
5. **"All book ref notes" means `ref_type: books`.** Local PDFs stay `papers` unless
   `-t books` is passed. Papers, blogs, podcasts, and chats keep one reading task. The
   11 legacy zorg book references stay legacy. No scan ever turns them, or any finished
   book, into open work.
6. **Fail open.** With no confident chapter source, Bob creates a book project with zero
   chapters and prints one warning naming the `-c FILE -f overwrite` recovery. The
   `^prj` then stays visible in the PROJECTS walk tier. More than 40 outline chapters
   counts as no confident source. Printed TOC pages are never OCR'd.
7. **Finishing is explicit; nothing is auto-linked.** Closing a chapter offers the next
   one as a successor (`decisions:unblocked-tasks-are-offered`). A skipped (canceled)
   chapter counts as skipped, never as read.
8. **Progress rolls up.** Every queue surface keeps one row per book, with a
   `4/17 · next <title>` kicker, never N rows per book. This is MVP scope.
9. **Re-creating Four Thousand Weeks is a promotion** run inside the existing overwrite
   transaction. It happens only after the code lands (the `verify` phase).
10. **Reading time groups under each book in Stats.** The book project becomes the
    Pomodoro root parent for its chapters. This is accepted as a feature.

## Where the code differs from the report

Checked against bob-cli `c3340e04` and bob-plugins `origin/master`:

1. **PDF outlines: do not use `lopdf::Document::get_toc()`.** It exists in the pinned
   `lopdf` 0.40.0, but `setup_outline_page_ids` keys entries by **title bytes**, so
   duplicate titles (several "Notes" or "Introduction" entries) collapse. It also aborts
   the whole walk on any destination that is not a direct page reference
   (`destination.page()?.as_reference()?`). Walk `/Outlines` with lopdf's object API
   instead (`First`/`Next`/`Title`, `/Dest` arrays or names, `/A` GoTo `/D`), and
   resolve named destinations with the existing
   `highlights_ref/pdf_dests.rs::named_dest_pages`. Still no new crate.
2. **The residence rule only recognizes `^ref-…` reading tasks.**
   `src/native/ref_residence.rs` (and its JS twin
   `bob-navigation-hotkeys/src/251-task-move-residence.js`) needs `#ref`, a trailing
   `^ref-…` id, and a `ref/` first wikilink. Discovery (`ref_tasks/facts.rs`) does not
   need the id; it matches `#ref` plus the first wikilink. So a `^prj` reading task is
   discovered correctly but is invisible to the residence rule. That is acceptable,
   because `bob task move` already refuses `^prj` selections. A book's reparent must
   therefore re-parent the **project note**, not move a task. Theme suggestion also keys
   on `^ref`/`^ref-` (`pomodoro_themes/suggest.rs`,
   `bob-ledger-tools/src/279-plugin-task-theme-suggest.js`). Chapters must get READ from
   the project's `task_type:`, not from that rule.
3. **Promotion machinery lives in `task_move`, not "nav promotion".** The reusable Rust
   pieces are `task_move::plan`'s vault-wide link repair (`repair_links_in_note_with`,
   `rewrite_owned_moved_links`) and the pure project-note renderer
   `capture_project_note::render_project_note`. Capture's
   `stage_parent_projects_catalog` is private to `CaptureBatchPlanner`. Book birth
   should lift the `projects::plan_catalogs` staging into a shared helper rather than
   reach into capture.
4. **`chapters.json` cannot simply sit "beside `source.md`".** The write-once store
   (`source_store.rs`) is keyed by the SHA-256 of `source.md`. PDF and authored-outline
   books have no Markdown bundle at all. Store every book's outline as its own
   content-addressed bundle,
   `.bob/ref-sources/books/<stem>--<sha12(chapters.json)>/chapters.json`. Point to it
   with a derived, read-only `source_chapters:` frontmatter key, the sibling of
   `source_markdown:`. Derived keys add no card-editor obligation
   (`decisions:card-editors-cover-authored-type-fields`). Allowlist the file in the
   vault `.gitignore` the same way `code.json` is, so it syncs to the Mac.
5. **`book_` is not an empty namespace.** The vault root already has the zorg-era
   `book_ideas.md`. The `book_` prefix still reads well. Collision refusal covers a book
   whose id is `ideas`. Do not promise "`book_` + Tab lists only books".

## Governing decisions

- `decisions:reference-parent-is-projected-eagerly`: the reference lives where its
  reading task (`^prj`) lives, so its `parent:` is the book project.
- `decisions:references-are-ingested-at-birth`: book birth is one ingest batch under the
  existing locks.
- `decisions:reference-sources-are-preserved-write-once`: `chapters.json` is write-once
  and content-addressed.
- `decisions:reference-ids-follow-file-stems` and
  `decisions:reference-renames-keep-identity`: `book_<id>` follows the ref stem, and a
  rename renames both notes.
- `decisions:task-deps-are-depends-on-links`: the chain is ordinary Depends-On lines.
- `decisions:projects-block-from-prj-line` and
  `decisions:subprojects-inherit-project-blocking`: book-level holds work through
  `^prj`, and there are no `^prj`→chapter edges.
- `decisions:project-cancel-takes-its-work`: abandoning a book cancels its open
  chapters, and reopening it restores them.
- `decisions:unblocked-tasks-are-offered` and
  `decisions:unblocked-tasks-resurface-as-ticklers`: the next chapter is offered, never
  auto-linked.
- `decisions:capture-link-drops-blocking-deps`: capture-linking a later chapter is the
  skip-ahead.
- `decisions:task-lanes-are-sticky`: "up next" never mutates lanes.
- `decisions:note-ready-cap-counts-the-lane`: the chain keeps one counted Ready row.
- `decisions:recurring-occurrences-walk-when-due`: an unhidden `^prj` walks in PROJECTS.
- `decisions:cabinets-absorb-catalogs-at-render-time` and
  `decisions:album-tracks-are-stored-projections`: the catalog is a stored, bob-owned
  projection, and its state is painted.
- `decisions:card-editors-cover-authored-type-fields`: no new authored keys.
- `decisions:mac-capture-is-a-thin-client`: additive JSON only.
- `decisions:bob-cli-releases-ride-a-daily-train`: never edit `Cargo.toml` versions or
  `CHANGELOG.md`; the `bob ref today` break is marked `!`.

## Target shape

Illustrative bytes for Four Thousand Weeks. The exact field order is whatever the
canonical writers (`bob task reconcile`, `bob projects sync`) converge to. The
acceptance test is that both dry runs are no-ops right after birth.

`book_four_thousand_weeks.md` (rendered through the shared project-note renderer):

```markdown
---
parent: "[[gtd]]"
template: "[[new_project]]"
type: "[[project]]"
status: wip
created: 2026-12-10T09:00:00-0500
task_type: READ
archive_keep: off
---

- [ ] #task #prj #ref Read [[ref/books/four_thousand_weeks|Four Thousand Weeks]]! #hide
      [created::2026-12-08] ^prj

## Tasks

- [ ] #task #chapter Introduction: In the Long Run, We're All Dead · 18 min [fresh::
      2026-12-10] [created::2026-12-10] [id:: book_four_thousand_weeks__ch-intro]
      ^ch-intro
  - 🧱 **BLOCKS:** [[#^ch-01]]
- [?] #task #chapter 1. The Limit-Embracing Life · 30 min [created::2026-12-10]
  [dependsOn:: book_four_thousand_weeks__ch-intro] [id:: …] ^ch-01
  - ⛓️ **DEPENDS ON:** [[#^ch-intro]]
  - 🧱 **BLOCKS:** [[#^ch-02]]
- … (17 chapter tasks in reading order)
```

- `task_type:` is `plan.reading_type` (default READ). Chapters inherit it through the
  nearest-project rule instead of the area's type.
- `archive_keep: off` keeps closed chapters in place as the book's reading journal, so
  catalog links never move.
- Block ids: `^ch-NN` (zero-padded) for numbered chapters, and `^ch-<slug>` for
  unnumbered units (`^ch-intro`, `^ch-preface`, `^ch-afterword`, `^ch-appendix`,
  `^ch-conclusion`), with `-2` on a collision.
- Chapter text is the title verbatim plus ` · <length>`: whole minutes for audio, `N pp`
  for PDFs, and no length for authored outlines without locators.
- Part rows exist only in the catalog and `chapters.json`. `## Tasks` is a flat chain.
- `#hide` sits on `^prj` only while open unhidden residents exist. A zero-chapter book
  is born without it.

`ref/books/four_thousand_weeks.md` keeps its frontmatter, with
`parent: "[[book_four_thousand_weeks]]"`, a new `source_chapters:` pointer, and a bumped
`pipeline_version`. Body:

```markdown
# Four Thousand Weeks

![[book_four_thousand_weeks#^prj]]

## Chapters

> [!chapters] 17 chapters · 6 h 13 min
>
> - [[book_four_thousand_weeks#^ch-intro|Introduction: In the Long Run, We're All Dead]]
>   · 18 min
> - **Part I: Choosing to Choose**
>   - [[book_four_thousand_weeks#^ch-01|1. The Limit-Embracing Life]] · 30 min
>   - …

## Highlights

…unchanged…
```

`chapters.json` (version 1) holds `source` (`audible | pdf_outline | authored`) and an
ordered `entries[]` list. Each entry has `block_id` (null for non-task rows), `title`,
`display_title`, `role` (`front | part | chapter | back`), `level`, `part`,
`locator {kind: audio_ms | pdf_page | authored, value}`, and
`length {kind: minutes | pages, value}`.

## Invariants every phase keeps

- A chapter task never carries `#ref`. The book's open reading-task owner is always
  exactly the `^prj`.
- `^prj` never depends on its own chapters. Book-level holds (`[scheduled::]`,
  Depends-On) live on `^prj` and block every chapter through `#prj_is_blocked`.
- The reference note never holds an open checkbox. No writer stores chapter state glyphs
  or progress counts in any note.
- Nothing writes at render time. Plugins-off still shows a plain linked catalog.
- A book is recognized by a `^prj` carrying `#ref` whose first wikilink resolves to a
  `books` reference, plus `#chapter` residents. It is never recognized by a frontmatter
  flag or the filename.
- No writer auto-closes `^prj` or auto-links the next chapter.
- Legacy zorg books and finished books are never adopted by a scan.
- Tests use generated tiny PDFs and sanitized chapter fixtures. Never commit Bryan's
  book PDFs.
- CLI additions follow `cli_rules.md`: a short alias for every long option, alphabetical
  options, and excellent help. Every new flag goes through `just docs-gen`.
- No `Cargo.toml` version or `CHANGELOG.md` edits. Only the `bob ref today` change is
  marked `feat(ref)!:`.

## Settled open questions (report defaults, not embedded as decisions)

The most consequential choices are embedded as decisions (`finishing`, `project_stem`,
`unnumbered_units`). The report's other open questions take its recommended defaults:

| Question                          | Settled default                                                                                                           |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| Opt-out                           | Ship `-W, --whole-book` for the classic single reading task. Only `ref_type: books` ever gets chapters in v1.             |
| `archive_keep` on book projects   | `off`                                                                                                                     |
| Capture-link on a Blocked chapter | Keep both house behaviors (capture drops the chain; an Obsidian link raises the prerequisite) and document the difference |
| Chapter 1 freshness               | Stamp `[fresh::]` at birth (matches today's reading-task birth); chapters 2…N unstamped                                   |
| Outline chapter cap               | 40                                                                                                                        |
| Second verification book          | Algorithms to Live By (live, Bryan cancels); Think Stats, DDIA, GTD, Mythical Man-Month as dry runs                       |
| Chapter marker                    | `#chapter` tag on every chapter task                                                                                      |

## Phase outline: book outline model and chapter sources

Add a new `src/native/books/` module:

- `outline.rs`: `BookOutline`, `OutlineEntry` (title, display title, role, level, part,
  typed locator, length), and the shared classifier. Promote `ChapterRole` out of
  `highlights_ref/audiobook/chapters.rs` into this module. Re-export or adapt it so the
  Audible dossier reads the shared model, and keep dossier output byte-identical. This
  is the module's first real consumer.
- Classifier:
  - Skip-list for front and back matter: title page, copyright, dedication, contents,
    praise, credits, notes, bibliography, index, acknowledgments, "also by", about the
    author, newsletter, excerpt/preview/sample.
  - Parts group chapters but never become tasks.
  - Substantive unnumbered units are kept (introduction, prologue, preface, foreword,
    conclusion, epilogue, afterword, appendix).
  - A display override fixes Audible's live `Apendix` spelling while the source text is
    preserved.
  - Number parsing: `Chapter N`, `N.`, leading arabic numbers, and number words.
  - Block-id allocation (`^ch-NN`, `^ch-<slug>`, `-2`) lives here so every source
    agrees.
- `sources/audible.rs`: adapts the already-fetched `chapter_info` and persisted
  `audible.json`. It must work offline from the saved source.
- `sources/pdf_toc.rs`: walks `/Outlines` as described in "Where the code differs"
  item 1. Take the non-skipped top-level entries plus the children of part entries.
  Never descend into a chapter's children. Decode HTML entities, fold NBSP, and collapse
  duplicated title halves. Length is the next start page minus this start page; the last
  chapter runs to the first back-matter start or the document end. Confidence requires
  at least 3 numbered entries at the chosen level and no more than 40 candidates.
- `sources/authored.rs`: the `-c FILE` grammar, where `-` reads stdin. One chapter per
  line; `# Title` starts a part; an optional ` | p. 27` or ` | 18:48` locator. Malformed
  lines refuse with the line number.

> [!decision] unnumbered_units = no Only numbered chapters become tasks. Unnumbered
> units are classified as `front` or `back` and listed muted in the catalog without a
> task. Four Thousand Weeks yields 14 chapter tasks, and the first numbered chapter
> becomes `^ch-01` with `[fresh::]`.

- `chapters.json` serde schema (version 1) plus round-trip tests.
- Fixtures: generated tiny PDFs (flat; parts; nested chapter children like Think Stats;
  duplicate titles; named destinations; no outline; junk outline like GTD; HTML-entity
  titles) and sanitized Audible chapter JSON. Use Four Thousand Weeks' 22 rows to assert
  the 17-unit selection.
- Surface: extend the existing `bob ref create … -d` dry run for `books` routes (and
  `-t books` PDFs) with a **Chapter outline** section. It lists every entry's role,
  level, planned block id, and length, followed by `writes: none`. The JSON dry run
  gains an additive `outline` object. No chapter tasks are written yet. Size: medium.

## Phase birth: book project birth at the shared layer

Hook at `highlights_ref/reading_plan.rs::plan_birth_task` and its executor
(`reading_execute.rs`, `birth.rs`), so create, scan intake, capture jobs, Keep, and Mac
capture all produce the same shape in one ingest batch.

- For `ref_type: books`, unless `-W/--whole-book` is given, the birth action renders
  `book_<id>.md` (see `project_stem` below) through the shared project-note renderer. It
  writes the `^prj` reading task, the chapter chain with `[created::]`, the derived
  `[id::]`/`[dependsOn::]` fields, Depends-On and BLOCKS lines (reuse
  `task_dependencies::format_dependency_line` and `dependency_id`), settled status
  groups, and a `[fresh::]` stamp on the first chapter.
- Stage the parent's `## Projects` catalog through a shared helper lifted from capture
  (see "Where the code differs" item 3).
- Write the reference note's `parent:`, the `![[book_<id>#^prj]]` embed, the
  `## Chapters` catalog, the `source_chapters:` pointer, and the `chapters.json` bundle.
  Exclude the catalog region from `own_notes`, annotation counts, and overwrite
  archives.
- New flags on `bob ref create`: `-c, --chapters FILE` (authored outline; always wins)
  and `-W, --whole-book`. Both refuse, with a teaching message, on non-books routes.
- Refuse before any write when:
  - `book_<id>.md` exists and is not this book's project;
  - the parent is terminal;
  - the parent is not an area or project note.
- Fail open: with no confident source, create a zero-chapter project with no `#hide` and
  print exactly one warning naming `bob ref create … -c FILE -f overwrite`.
- `-f reread` births `book_<id>__v2` with a fresh chapter family and never inherits
  marks.
- Bump `pipeline_version`.
- Dry run prints the whole planned shape (project, chapters, catalog, parent catalog
  row) and writes nothing.
- Tests:
  - Born-settled: `bob task reconcile --dry-run` and `bob projects sync --dry-run` are
    no-ops on the born vault, and `#hide` matches what projects sync would write.
  - Reference discovery finds `^prj` as the owner, and `multiple_open_ref_tasks` never
    fires.
  - Chain integrity, and exactly one open unblocked chapter.
  - Ready cap and walk behavior for the book (only chapter 1 walks).
  - `-W` reproduces today's single-task shape byte-for-byte.
  - Collision and terminal-parent refusals, and fail-open.
  - Theme suggestion offers READ for a chapter.

> [!decision] project_stem = parent_prefix Name the project `<parent-route>_<ref-id>.md`
> with capture's sub-project convention. The `moves` phase must then decide whether a
> reparent renames the project (it should not; record the stale-name cost in
> `docs/books.md`).

Size: large (plan first).

## Phase state: reading state, JSON, and `bob ref today`

- Book facts helper (shared by Rust readers): detect the book project, then list its
  chapters in chain order (follow Depends-On, with `chapters.json` order as the
  fallback). It reports read, skipped (canceled), current, and blocked.
- `ref_library/status.rs` derives the book reading state, parallel to the legacy
  `legacy_chapter_statuses` branch:
  - `^prj` done ⇒ `read`; `^prj` canceled ⇒ `abandoned`;
  - else any chapter done or In Progress ⇒ `wip`;
  - else the current chapter is Next ⇒ `next`;
  - else `ready`.
  - The source string is `book_chapters:<read>/<total>`.
- Highlights sync writes the reference frontmatter `status:` from the derived state. It
  never flips the `^prj` checkbox from chapter progress and never writes chapter marks.
- `bob ref list/show/find` gain an additive
  `book: {project, chapters: {total, read, skipped, current, rows[]}}` object. The
  `rows[]` list (with locators) appears only on detail reads, never on keystroke paths.
  Reading Board and Bob Refs rows stay one per book and carry the kicker fields.
- `bob ref today <book>` targets the current chapter: In Progress or Next first, else
  the first open unblocked chapter in chain order. An empty book falls back to `^prj`. A
  fully blocked book refuses and names the blocker. `task.block_id` becomes `ch-NN`.
  This is the JSON contract break: land it as `feat(ref)!:`.
- Before landing the break, audit `bob ref today` JSON consumers in bob-plugins and
  bob-mac-capture (open both with `/sase_repo`). Mac Capture must need no protocol
  change.

> [!decision] finishing = auto Add a close-time writer: when the last open chapter
> closes or cancels, close `^prj` (Rust capture close path and the `task-status-cycler`
> JS twin), which marks the reference `read`. Replace the "explicit close" rows in docs
> and tests.

Size: medium.

## Phase catalog: Chapters projection upkeep, scan backstop, doctor

- Highlights sync is the single writer of the `## Chapters` projection. It re-renders
  the catalog when chapter task titles change, when chapters are added or removed, or
  when rows go missing. Row order is chain order; titles mirror the task text; parts and
  lengths come from `chapters.json`.
- `bob ref scan` heals catalog structure as a loud backstop and never adopts legacy or
  finished books.
- `bob ref doctor` gains a chapter-chain health row that warns but never fails. It
  checks for:
  - a broken chain;
  - a chapter carrying `#ref`;
  - `^prj` depending on its own chapter;
  - a catalog that does not match the chapter tasks;
  - a missing `chapters.json`;
  - more than one open unblocked chapter while the chain is intact.

Size: medium.

## Phase promotion: overwrite promotion and chapter reconciliation

Extend `-f overwrite` (`highlights_ref/overwrite.rs`) with three book paths inside the
existing transaction. Keep the preimage checks and the `-P`-must-match refusal.

1. **Classic book** (a `^ref-<slug>` reading task in a parent note): promote.
   - Create `book_<id>.md` under the task's **current** parent.
   - Turn the reading-task line into the `^prj` line. It keeps `[created::]`,
     `[fresh::]`, and its LINKS / LINKED FROM / log subtree; its text becomes
     `Read [[…]]!`; it gains `#prj` and, when chapters exist, `#hide`.
   - Remove the line from the parent note.
   - Rewrite every inbound link and dependency id one-to-one to `book_<id>#^prj` with
     `task_move`'s link repair. This covers same-note `[[#^ref-…]]` relation links,
     other notes' `[[gtd#^ref-…]]` mentions, daily-note Task Links, and derived
     `[id::]`/`[dependsOn::]`, and keeps relation mirrors consistent.
   - Mint the chapters, re-project the reference note and the parent's `## Projects`
     catalog, and make one scoped commit.
2. **Book project with untouched chapters** (none closed or started, and no children
   added): replace the chapter set from the fresh outline and re-chain it.
3. **Book project with progress**: keep every chapter task. Write a new `chapters.json`
   version only, and warn with an outline-vs-tasks diff. Never delete a started or
   closed chapter.

Re-runs adopt the existing project: crash recovery is adoption, never a second project.
The dry run prints every planned link rewrite. Tests use a sanitized fixture that
mirrors Four Thousand Weeks: a gtd-like parent, a relation from another task, a
log-entry mention in another note, and a Task Link in a daily note. They also cover
re-run adoption and a progress-preserving overwrite. Size: large (plan first).

## Phase moves: reparent and rename book branches

- `bob ref reparent` on a book reference re-parents the **book project note**: its
  frontmatter `parent:` plus both parents' `## Projects` catalogs. The reference note's
  `parent:` stays `[[book_<id>]]`. `bob task move` keeps refusing `^prj`.
- `bob ref rename` renames the pair, `ref/books/<old>.md` and `book_<old>.md`. It reuses
  the existing inbound-link and `[id::]` rewrites, including chapter dependency ids
  (`book_old__ch-03` → `book_new__ch-03`) and catalog links.
- Add residence-vector rows (`tests/fixtures/ref_residence/vectors.json`) stating that a
  `^prj` reading task is book-owned and that the residence rule is a no-op for it. In
  bob-plugins (`/sase_repo`; read its `AGENTS.md`), make the JS twins pass the new
  vectors (`251-task-move-residence.js`). Route a book reparent from
  `641b-plugin-ref-reparent-dispatch.js` to the project reparent. Deploy with
  `bob plugins sync`.

Size: medium.

## Phase plugins: Chapters cabinet and queue kickers (bob-plugins)

Open bob-plugins with `/sase_repo` and follow its `AGENTS.md`. Every value comes from
bob JSON (`state` phase). Nothing writes at render time.

- **Ref Card Chapters cabinet.** This is the Ref Card's first numbered cabinet. It
  absorbs the stored `[!chapters]` callout per
  `decisions:cabinets-absorb-catalogs-at-render-time`, and nothing hides without a
  working cabinet.
  - Header: `Chapters · 4 of 17 read · up next 5. <title> · 17 min · 3 h 41 min left`.
  - A slim proportional **book spine**: segment width is the chapter length; filled
    means read, outlined teal means current, dim hatch means blocked, ⊘ means skipped.
  - Ringed rows beneath the spine, with part rows in small caps.
  - Every state has a glyph and text, with color only supplementary. Show honest counts
    and no percentage.
- `[!chapters]` callout CSS for the non-cabinet render. Confirm that task-link rings
  paint the catalog rows (done disc, Next dot, red ⊖, ⊘).
- A `#chapter` task-tag mark.
- Cmd+Enter on a chapter task opens the source at the chapter's physical PDF page, or at
  the Listen target for audio, using locators from `bob ref show` JSON.
- Reading Board and Bob Refs keep one row per book, with a `4/17 · next <title>` kicker.
- Run the repo's tests, then deploy with `bob plugins sync`.

Size: large (plan first; this is where "beautiful" is earned).

## Phase docs: contract docs and glossary

- Write a `docs/books.md` contract (URL=path root contract per `docs.md` memory). It
  covers the object model; chapter sources and the classifier; `-c`, `-W`, and `-d`;
  fail-open; the gesture table (start, finish chapter, skip, read out of order, defer,
  read-A-before-B, abandon, finish book, reread); the capture-link vs Obsidian link
  difference; legacy books; and plugins-off rendering.
- Update `docs/highlights-create.md`, `docs/ref.md`, `docs/highlights-ref-sync.md`, and
  `docs/projects.md` only where they became incorrect. Run `just docs-gen` and
  `just docs-check`.
- Memory, through `/sase_memory_write`, then `sase memory init`:

> [!decision] glossary_terms Add glossary strands **Book Project** (aka book prj) and
> **Chapter Task** (aka chapter), starting from the report's §7 drafts but matching
> shipped behavior exactly (stem, finishing rule, `#chapter`, `source_chapters:`,
> unnumbered units). Cross-link `[[project-note]]`, `[[project-task]]`,
> `[[reference-task]]`, `[[reference-note]]`, `[[task-dependency-link]]`, and
> `[[successor-offer]]`. In the same change, correct the two strands this epic makes
> false. Reference Task says a modern reading task is "identified by the trailing block
> ID `^ref-<slug>`"; a book's reading task is its book project's `^prj`. Reference Note
> says the reading task lives in "the parent area, project, or inbox note's `## Tasks`";
> a book's `^prj` sits above `## Tasks`, and a books reference carries a bob-owned
> `## Chapters` catalog. Link both to `[[book-project]]`. Leave Project Task unchanged:
> it stays true.

> [!decision] decision_record = no Do not add a decision record. The phase worker
> records a `PROPOSED FOLLOW-UP:` note on its phase bead instead.

Size: medium.

## Phase verify: live verification in the vault

Run after everything is landed and plugins are deployed. Every vault write goes through
bob's scoped commits.

1. **Four Thousand Weeks promotion.** Run
   `bob ref create 'https://www.audible.com/pd/1250834384' -f overwrite -d`, review it,
   then run it without `-d`. Expect:
   - `book_four_thousand_weeks.md` with `parent: [[gtd]]`, `task_type: READ`, and
     `archive_keep: off`;
   - a `^prj` that keeps the old `[created::]` and `[fresh::]`;
   - 17 chapters: `^ch-intro` Ready and fresh, then 16 × `[?]`;
   - `gtd.md` loses the reading row and lists the project;
   - `^find-new-productivity-book`'s relation and the `bob.md` mention resolve to
     `book_four_thousand_weeks#^prj`;
   - the reference note's parent, embed, and catalog as in "Target shape";
   - reconcile and projects-sync dry runs are no-ops;
   - `bob ref today four_thousand_weeks -d` targets `^ch-intro`.

   Re-run the dry run: there must be no duplicate project and no progress reset. Leave
   the chapters unread.

2. **Algorithms to Live By, a live PDF create.** Run
   `bob ref create "$HOME/Sync/var/books/Intelligence/Cognitive Science/Algorithms to Live By: The Computer Science of Human Decisions - (Christian & Griffiths) .pdf" -t books -T "Algorithms to Live By" -A "Brian Christian & Tom Griffiths" -N algorithms_to_live_by -P gtd -d`,
   then run it without `-d`. Expect 13 chapters (`^ch-intro`, `^ch-01`…`^ch-11`,
   `^ch-conclusion`) with page lengths, and front and back matter filtered out. The
   filename's `:`, `&`, and trailing space exercise path handling. **Do not cancel it.**
   Bryan cancels this project after reviewing it.
3. **Classifier dry runs (nothing written):**
   - DDIA: part descent ⇒ Preface plus chapters 1–12.
   - Think Stats: nested subsections ⇒ exactly 14 chapters.
   - GTD: junk outline ⇒ the zero-chapter warning.
   - Mythical Man-Month with an authored `-c FILE`.

   Find the files under `~/Sync/var/books/`.

4. Inspect both reference notes and book projects in Obsidian, with plugins on. Record
   the results (commands, counts, any deviations) on the phase bead. Fix small defects
   in place; file the rest with `/sase_new_task`.

Size: small.

## Out of scope / follow-ups

- EPUB nav as a fourth outline source (when `bob ref create` accepts EPUB).
- Deliberate, previewed adoption of the 11 legacy zorg book references into book
  projects.
- An optional `4/17` subtitle in Bob Mac Capture, from the existing row fields.
- OCR of printed TOC pages.
