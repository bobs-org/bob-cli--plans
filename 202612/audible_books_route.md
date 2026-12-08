---
tier: epic
title: Audible books become first-class book references
goal: "An Audible book link given to `bob ref create`, capture, or Keep files one
  deduplicated `books` reference. Its PDF is a quiet Book Dossier (cover, byline,
  narrator, runtime, a chapter table, and the publisher overview), and it gets one
  reading task. No browser, login, or DRM is involved. Every other Audible link, and
  every Amazon product page, is refused or kept as an ordinary item, with a hint that
  says what to do instead. Four Thousand Weeks is filed this week and upgraded to the
  dossier once the route lands. The Ref Card, Reading Board, Bob Refs, and refs.base
  present books properly.

  "
decisions:
  file_now:
    ask: File Four Thousand Weeks from authored Markdown now, before the route ships?
    default: true
    why:
      The first listen should not wait on the release train; rollout upgrades the note.
    answer: true
  edition:
    ask: Which Audible edition did Bryan buy with the credit?
    choices:
      us: US Macmillan Audio edition, ASIN 1250834384, 6 h 13 min on audible.com
      uk: UK Vintage edition, ASIN 1473564956, 5 h 54 min on audible.co.uk
    default: us
    why: The lead's live probe found full US catalog metadata for this ASIN.
    answer: us
  parent:
    ask: Which note should own the book's reading task?
    choices:
      gtd: gtd.md, beside the ^find-new-productivity-book task that led to the purchase
      bob: bob.md, beside ^audible-ref, which mixes the reading with Bob tooling work
    default: gtd
    why: The reference lives where its reading task lives; this is a productivity book.
    answer: gtd
  access_chip:
    ask: Where should the dossier's access pill and the Ref Card's Listen chip open?
    choices:
      pd_page:
        The canonical /pd/<ASIN> page; the Audible app on phones, the store page on Mac
      cloud_player:
        The /webplayer?asin=<ASIN> Cloud Player; plays on Mac, a web player on phones
    default: pd_page
    why: It works everywhere, and no public link can seek to a position.
    answer: pd_page
  search:
    ask: Ship `bob audible search <WORDS>` (phase audible_search) in this epic?
    default: true
    why: Finds canonical Audible links without guessing from Amazon URLs; cut it first.
    answer: true
phases:
  - id: file_the_book
    title: File Four Thousand Weeks today from authored Markdown
    depends_on: []
    size: small
    description:
      "file_the_book: file the purchased edition as a `books` reference from a small
      authored catalog-card Markdown under the chosen parent, stamp its Audible
      frontmatter, and retitle the misheard req under ^audible-ref."
  - id: audible_identity
    title: Audible link identity, canonical dedupe, and routing guards
    depends_on: []
    size: medium
    description:
      "audible_identity: add the pure audible.rs marketplace and ASIN grammar. It gives
      canonical /pd/<ASIN> identity and dedupe, audible: find keys, and
      RouteHint::Audiobook with capture/Keep admission. Non-book Audible paths, Amazon
      product pages, -L, -H, and collections are refused with teaching hints."
  - id: audible_metadata
    title: Browserless catalog ladder, chapters, and cover
    depends_on:
      - audible_identity
    size: medium
    description:
      "audible_metadata: fetch book metadata from the public catalog API, with
      product-page JSON-LD as the fallback (fail closed). Refuse series and podcasts.
      Attach first-party chapters fail-open behind highlights.audible.chapters, and
      download the cover. Everything is fixture-tested through fake curl."
  - id: dossier_render
    title: The audiobook Book Dossier layout in the offline renderer
    depends_on: []
    size: medium
    description:
      "dossier_render: teach web_clip_render.py the `audiobook` payload kind, meaning
      contract validation plus the book plate, chapter table, overview, provenance
      footer, CSS, and source view, all covered by adapter self-test fixtures."
  - id: audiobook_route
    title: The audiobook route in bob ref create
    depends_on:
      - audible_metadata
      - dossier_render
    size: medium
    description:
      "audiobook_route: build and render the dossier, plan books/<title_stem>, and stamp
      narrator and duration_minutes. Also covers dry-run parity, reread and in-place
      overwrite (including the Markdown-born upgrade), the write-once source store,
      help, and docs."
  - id: audiobook_ingest
    title: Capture jobs and Keep file Audible books through the same route
    depends_on:
      - audiobook_route
    size: medium
    description:
      "audiobook_ingest: route admitted Audible book URLs from capture jobs and Keep
      through the dossier builder, with typed permanent refusals, quiet source store
      persistence, and the %l ignored hint."
  - id: audible_search
    title: bob audible search for canonical book links
    depends_on:
      - audible_metadata
    size: medium
    description:
      "audible_search: add a read-only `bob audible search WORDS` command over the
      public catalog. It prints ranked books with a ready-to-run create line, or the
      stem when the book is already filed, and has --json, --limit, and --marketplace."
  - id: plugin_surfaces
    title: Ref Card byline, generalized Listen chip, and Reading Board books
    depends_on: []
    size: medium
    description:
      "plugin_surfaces: in bob-plugins, extend the Ref Card byline with narrator and
      runtime and make Listen open an audio-primary source_url. Give the Reading Board a
      books kind, update the mounted ref-card docs, build, and run bob plugins sync."
  - id: mac_surfaces
    title: Bob Refs shows books with cover, tint, and search words
    depends_on: []
    size: small
    description:
      "mac_surfaces: in bob-mac-capture, show the dossier cover thumbnail for .book
      rows, give books an orange tint, add book/audiobook/audible kind words, and
      confirm the audiobook route chip. macOS CI must be green on the exact SHA."
  - id: rollout
    title: refs.base books branch, upgrade the filed book, and live smoke
    depends_on:
      - file_the_book
      - audiobook_ingest
    size: small
    description:
      "rollout: add the refs.base books branch and upgrade the Phase-0 note in place to
      the real Audible dossier with a freshly built bob, and run the one live smoke."
proposed_by: bbugyi200.apollo.research.8k.plan
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-08 11:49:48
status: wip
---

- **PROMPT:**
  [prompts/202612/audible_books_route.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/audible_books_route.md)

# Plan: Audible books become first-class book references

## Context

Bryan used an Audible credit on Oliver Burkeman's _Four Thousand Weeks: Time Management
for Mortals_. It is the top pick of his own productivity-book research
(`gtd.md#^find-new-productivity-book`). The vault task `bob.md#^audible-ref` ("Add
excellent support for Audible ref notes!") has one req under it, which mishears the
title as "Four Thousand Miles". No Audible book has that title.

The design follows the consolidated research report. Its canonical label,
`research:202612/audible_books_route/audible_books_route__final.md`, did not resolve
from this project when this plan was written, so use its file snapshot. Read it before
starting any phase:

```bash
sase artifact read "file:explicit:5d0c02db6d6f87680e2f575f" "Requirements for the Audible books route epic"
```

The report's verdict is **build**: a browserless route for "a book whose source is
Audible", inside the existing reference library, modeled on the shipped Spotify episode
route. It is not an Audible platform integration. If Bryan does nothing, pasting the
Audible URL today files the storefront page as a **Blog**. That Blog gets a publication
date of 2027-01-03, scraped from a trial banner. It has no author or narrator, drops the
cover, and fills about 1,000 words with store reviews and upsell chrome after a
13-second headless Chromium launch. Dedupe breaks across URL spellings, and `-L` would
TTS-narrate the sales page.

### Requirement adjustments adopted from the report (called out)

1. **The book is _Four Thousand Weeks_,** not "Four Thousand Miles". Never file the
   misheard stem.
2. **`^audible-ref` is reframed** as two things: (a) file this book, and (b) an Audible
   product-URL route plus a dossier and surface polish. The lasting concept is a book
   edition; Audible is only where this edition is accessed.
3. **The first listen does not wait for the release train.** Phase `file_the_book` files
   the book with today's tools.
4. **`ref_type: books`**, never `audiobooks` or `audible`. Narrator, runtime, and the
   Audible `source_url` are provenance, not a separate shelf.
5. **Each marketplace is a separate product.** Marketplace is part of identity, so the
   US and UK SKUs are different recordings.

### Facts re-verified at HEAD `dd6c0f4a`, and where this plan departs from the report

- **PDF-less refs are second-class, so a dossier PDF is required.**
  - `url_routing/verdict.rs` (around line 173) classifies a ref note without
    `source_pdf` as `Legacy`.
  - `rename/plan.rs` skips rows whose `source_pdf` is `None`.
- **The Spotify route is the template.** Its parts:
  - `highlights_ref/spotify.rs` holds the identity: `SpotifyLink::parse`,
    `canonical_entity_url`, and `prepare_create_target`, which runs refusals before the
    recapture preflight.
  - `podcast/{metadata,cover,dossier}.rs` holds the dossier builder.
  - `create/podcast_route.rs` is the route.
  - `ingest.rs::ingest_podcast_route` handles ingest.
  - The `podcast_episode` kind in `scripts/web_clip/web_clip_render.py` (with
    `validate_episode`) renders the PDF, printed through the adapter's offline `render`
    op.
  - Canonicalization hooks into `clip_url::validate_and_clean` and
    `clip_url::dedupe_key_for`.
  - Find keys live in `ref_library/identity.rs`.
  - `RouteHint` and admission live in `url_routing/{intent,policy}.rs`.
  - Capture/Keep `%l` hints come from `capture/plan.rs` and `gkeep/pull.rs`.
  - Tests use a fake curl (`tests/cli/highlights/spotify_fake.rs`). No test touches the
    network.
- **The marker already supports the new fields.** Its fields are a generic list.
  `MarkerValue::Number` exists for `duration_minutes`, and `meet_route.rs` stamps
  route-specific extras the same way. `props/roles.rs` registers bob-maintained
  reference keys as `owned_derived`.
- **Config follows `highlights.podcasts.enrich`.** It lives in `config/mod.rs` and is
  documented in `docs/reference/configuration.md`.
- **The source store holds only `source.md` and `code.json`.** That is
  `source_store.rs`, as named by `decisions:reference-sources-are-preserved-write-once`.
  The report's raw-JSON snapshot extends that layout; see "Settled defaults".
- **Module names (departs from the report).** The report proposed an `audible/`
  directory and `audible_route.rs`. This plan mirrors `spotify.rs` + `podcast/` instead:
  `audible.rs` (vendor identity), `audiobook/` (ladder and dossier), and
  `create/audiobook_route.rs`.
- **The misheard subtask is a req** (a non-`#task` checkbox), not a task. Retitle its
  text only, and never check it (`decisions:task-reqs-are-met-with-their-task`).
- **Unverified report claim.** The report says the upgrade of a Markdown-born note
  "follows the existing `-f overwrite` family semantics". Help documents in-place
  overwrite for filed Markdown and for single-URL web captures, but not for a
  Markdown-born reading recaptured from a URL. `audiobook_route` tests it, and `rollout`
  has a fallback.
- **One duration style (departs from the report).** The report wrote both "6 h 13 min"
  and "6 h 13 m". Every surface uses **"6 h 13 min"**.
- **The Amazon hint is broader (departs from the report).** The report's hint covers
  only audiobooks ("share the title from the Audible app"). This plan's hint also tells
  people filing a print book what to do.

### What the finished epic does

```text
Audible/Amazon link ── audible.rs parse (pure, no network) ──┬─ not Audible/Amazon ─────► today's routes
  www./m. + 11 marketplace hosts (exact match),             ├─ author/series/search/… ─► refuse exit 2 + hint
  /pd/<slug>/<ASIN>, /pd/<ASIN>, /ac/…/<ASIN>,              │                            (capture/Keep: ordinary item)
  /webplayer?asin=<ASIN>                                    ├─ Amazon product page ────► refuse exit 2 + hint
                                                            └─ book ── uppercase ASIN ─► https://www.<host>/pd/<ASIN>
                                                                                          dedupe + audible:<mkt>:<ASIN>
  catalog API → product-page JSON-LD ────── fail closed without a real single-book title
  content/<ASIN>/metadata chapter_info ──── fail open, exactly one warning
                                ▼
  Bob-built `audiobook` article.json ─► adapter `render` op (offline) ─► Book Dossier PDF
                                ▼
  stamp marker ─► install ─► write-once source store ─► intake files ref/books/<title_stem>.md + one reading task
```

### Never in this epic (named non-goals; document them in `docs/highlights-create.md`)

- DRM download, decryption, or "jailbreak". Bob never binds an `.aax` or `.aaxc` file as
  companion audio.
- Audible or Amazon credentials, account endpoints, or device registration.
- Clip, bookmark, or progress sync. Audible keeps clips server-side, so deferring loses
  nothing.
- Transcription.
- Closing tasks automatically from Audible's "finished" flag.
- Ledger entries for listening time. Commute listening stays off the ledger
  (`decisions:off-clock-follows-tag-then-note-default`).
- Guessing books from Amazon URLs, a new LISTEN task type, chapter checkboxes, or
  progress bars.
- An `audio:` key holding a URL.
- The third-party Audnexus service.
- `-L`/`--listen` on an Audible link.

### Settled defaults (report open questions not embedded as decisions)

Plans carry at most five reviewer decisions. These lower-stakes report questions take
the report's recommended defaults:

- **The chapter config key ships:** `highlights.audible.chapters` takes `auto` or `off`,
  with `auto` as the default. It is the fail-open switch if the unauthenticated chapter
  endpoint goes bad.
- **No Listening/Listened lane words.** Listening is reading: a deliberate session is an
  ordinary READ Pomodoro through `bob ref today`, and the card and board keep one
  vocabulary.
- **The raw snapshot is kept** (report §2.2 step 4). The raw catalog and chapter JSON
  are the dossier's true render input. Preserving them write-once beside `source.md`
  follows the intent of `decisions:reference-sources-are-preserved-write-once`, even
  though that record names only `source.md` and `code.json`.
- **No memory change.** The report proposes none and Bryan did not ask for one. A policy
  record for Audible references can come later through `/sase_memory_write` if Bryan
  wants it.

### Deferred follow-ups (not phases; each has a reopen trigger)

- **Clip and note import** (the cld blueprint in the report). Reopen only if, after the
  first book, moving clip notes by hand proved painful.
- **Unwrapping Keep share text and resolving `a.co` short links.** First test one real
  share from the Pixel.
- **Library reconciliation (`bob audible library`).** Only if the "Cancel Audible?"
  check wants real numbers.
- **Kindle/Whispersync highlights.** A Kindle import, only if Bryan buys the ebook.
- **`narrator` and `duration_minutes` in the `bob ref list/show --json` rows,** if Bob
  Refs later wants a richer byline.

### Rules for every phase

- **Read the memory notes before changing help or docs:**
  `sase memory read cli_rules.md docs.md -r "<why>"`. Behavior changes go into the
  contract pages each phase names. Then run `just docs-gen` (if help changed) and
  `just docs-check`. Mounted plugin and Mac docs are owned by their own repos.
- **Run the gates.** Every bob-cli phase runs `just check`. Phases that touch
  `scripts/web_clip/` also run `just check-web-clip-adapter`.
- **Commits and releases.** Use Conventional Commits, and mark CLI or JSON contract
  breaks with `!`. In this epic, `audible_identity` changes how Audible and Amazon links
  behave and adds the `audiobook` route hint, and `audiobook_route` changes what an
  Audible URL files. Never edit the `Cargo.toml` version or `CHANGELOG.md`
  (`decisions:bob-cli-releases-ride-a-daily-train`).
- **No live Audible in tests.** Tests use a fake curl, modeled on
  `tests/cli/highlights/spotify_fake.rs`. A phase that captures live public responses as
  fixtures trims them to the fields the parser reads, and stores them under
  `tests/fixtures/audible/`. Live network is allowed only in `rollout`'s smoke.
- **All fetches go through `fetch.rs`**, which is SSRF-guarded with bounded timeouts.
  They make no login, scrape nothing at scale, and run nothing in a keystroke lane.
- **Honor these accepted decisions:**
  - `decisions:references-are-ingested-at-birth`
  - `decisions:reference-parent-is-projected-eagerly`
  - `decisions:reference-ids-follow-file-stems` (the stem is the title, never the ASIN)
  - `decisions:reference-sources-are-preserved-write-once`
  - `decisions:reference-renames-keep-identity`
  - `decisions:code-copy-reads-render-time-catalog`
  - `decisions:open-pdf-writes-are-coordinated`
  - `decisions:mac-capture-is-a-thin-client`
  - `decisions:capture-keystrokes-have-latency-budgets`
  - `decisions:task-reqs-are-met-with-their-task`
- **Shared module layout, to avoid collisions between phases:**
  - `src/native/highlights_ref/audible.rs`: identity (`audible_identity`), plus the
    search client if it ships (`audible_search`)
  - `src/native/highlights_ref/audiobook/mod.rs` with `metadata.rs` and `chapters.rs`:
    the ladder (`audible_metadata`); reuse `podcast::cover::fetch_cover`
  - `audiobook/dossier.rs`: the shared builder (`audiobook_route`)
  - `src/native/highlights_ref/create/audiobook_route.rs` (`audiobook_route`)
  - `scripts/web_clip/fixtures/audiobook.json` (`dossier_render`)

## Shared contracts

### The `audiobook` payload (written by Rust, validated and printed by Python)

`dossier_render` and `audiobook_route` both build against this payload, so it is fixed
here. Absent facts are `null` or empty and never invented.

```json
{
  "kind": "audiobook",
  "title": "Four Thousand Weeks",
  "source_url": "https://www.audible.com/pd/1250834384",
  "captured": "2026-12-08",
  "published": "2021-08-10",
  "language": "en",
  "audiobook": {
    "subtitle": "Time Management for Mortals",
    "authors": ["Oliver Burkeman"],
    "narrators": ["Oliver Burkeman"],
    "publisher": "Macmillan Audio",
    "format": "Unabridged",
    "duration_minutes": 373,
    "series": null,
    "genres": ["Time Management", "Personal Success"],
    "rating": { "average": 4.7, "count": 6589 },
    "cover": "assets/cover.jpg",
    "access_url": "https://www.audible.com/pd/1250834384",
    "overview_html": "<p>…</p>",
    "chapters": [
      {
        "start_ms": 0,
        "length_ms": 21000,
        "title": "Opening Credits",
        "role": "front"
      },
      { "start_ms": 21000, "length_ms": 4000, "title": "Part One", "role": "part" },
      {
        "start_ms": 25000,
        "length_ms": 1094000,
        "title": "Introduction: In the Long Run, We're All Dead",
        "role": "chapter"
      }
    ],
    "asin": "1250834384",
    "marketplace": "us",
    "provenance": [
      { "label": "Metadata", "source": "Audible catalog API" },
      { "label": "Chapters", "source": "Audible content metadata" }
    ]
  }
}
```

The field rules:

- `series` is `null` or `{"name": str, "sequence": str|null}`.
- `genres` holds at most 3 leaf genres.
- `rating` is `null` or `{"average": number, "count": int}`.
- `cover` is `null` or an `assets/<file>` path.
- `role` is one of `front`, `part`, `chapter`, or `back`.
- `chapters` may be empty.

> [!decision] access_chip = cloud_player `access_url` is
> `https://www.<host>/webplayer?asin=<ASIN>` instead of the canonical `/pd/` URL, and
> the access pill reads "Play in Cloud Player".

### Reference frontmatter after a route birth

```yaml
title: Four Thousand Weeks
source_url: https://www.audible.com/pd/1250834384
author: Oliver Burkeman
narrator: Oliver Burkeman # new; formatted like author ("A and B", "A, B, and C")
duration_minutes: 373 # new; integer, shown as "6 h 13 min"
published: 2021-08-10
summary: Time Management for Mortals # the subtitle, when one exists
captured: …
```

The marker also stamps the usual status, parent, and id, and intake derives the rest.
There is no `asin` field, because the ASIN comes from `source_url`, the way arXiv ids
do. There is no `audio:` key. Bob does not seed a `## Notes` heading at birth, because
`region.rs` would then count `own_notes` as non-empty.

## file_the_book — File Four Thousand Weeks today from authored Markdown

Bryan starts listening this week, so this phase needs no code. It writes to the vault
through `bob` and makes no bob-cli commit.

1. **Settle the values.** Run one unauthenticated GET of
   `https://api.audible.com/1.0/catalog/products/1250834384?response_groups=contributors,product_attrs,product_desc,media`
   and use the live values wherever they differ from these:
   - title "Four Thousand Weeks";
   - subtitle "Time Management for Mortals";
   - author and narrator Oliver Burkeman;
   - Macmillan Audio, unabridged;
   - released 2021-08-10;
   - 373 min ("6 h 13 min");
   - canonical `https://www.audible.com/pd/1250834384`.
2. **Author the catalog card** as `four_thousand_weeks.md` in a scratch directory
   outside the vault. It holds:
   - an H1 title, the subtitle in italics, and the byline "By Oliver Burkeman · Read by
     the author";
   - a facts line, "Unabridged · 6 h 13 min · Aug 10, 2021 · Macmillan Audio";
   - a "Listen on Audible" link to the canonical URL;
   - an overview of 120 words or fewer, in Bob's own words, with no storefront copy, no
     reviews, and no "bestseller" shouting.

   It is a quiet card, not the work.

3. **File it.** Do a dry run first, then the real run:

   ```bash
   bob ref create <scratch>/four_thousand_weeks.md -t books -T "Four Thousand Weeks" \
     -A "Oliver Burkeman" -p 2021-08-10 -N four_thousand_weeks -P gtd -d
   ```

   `-t books` is mandatory, because Markdown defaults to `chat`.

4. **Stamp the Audible frontmatter.** The filed note `ref/books/four_thousand_weeks.md`
   must carry `source_url: https://www.audible.com/pd/1250834384`,
   `narrator: Oliver Burkeman`, `duration_minutes: 373`, and
   `summary: Time Management for Mortals`. If create did not carry these over from the
   Markdown frontmatter, add them to the note's YAML afterwards. They are note-local
   fields until the route stamps them.
5. **Verify.**
   - `bob ref show four_thousand_weeks` reports `books`, the parent, a PDF, and one
     reading task.
   - `bob ref find https://www.audible.com/pd/1250834384` finds it.
6. **Retitle the req.** Under `bob.md#^audible-ref`, change "Four Thousand Miles" to
   "Four Thousand Weeks" in the req text only. Never check the req. Do not run
   `bob ref today`; linking the reading task to today is Bryan's gesture. Vault sync
   commits the vault.

> [!decision] file_now = no Skip this phase entirely and mark its bead done with a note.
> `rollout` files the book fresh through the route instead.

> [!decision] edition = uk Use the UK Vintage edition. Fetch
> `https://api.audible.co.uk/1.0/catalog/products/1473564956?…`, and take the title,
> narrator, publisher, release date, and runtime (about 354 min, "5 h 54 min") from the
> live response. The canonical URL is `https://www.audible.co.uk/pd/1473564956`.

> [!decision] parent = bob Pass `-P bob` instead of `-P gtd`.

## audible_identity — Audible link identity, canonical dedupe, and routing guards

Create the new `src/native/highlights_ref/audible.rs`, modeled on `spotify.rs` and
re-exported for `url_routing` the same way. It is pure: no network and no per-call regex
compilation. Its parse runs in the `capture-parse` keystroke lane.

1. **Grammar.**
   - **Marketplaces.** An `AudibleMarketplace` table maps each code to its host: `us`
     audible.com, `uk` audible.co.uk, `ca` audible.ca, `au` audible.com.au, `de`
     audible.de, `fr` audible.fr, `jp` audible.co.jp, `it` audible.it, `es` audible.es,
     `in` audible.in, `br` audible.com.br. Each API host is `api.<host>`.
   - **Hosts.** The host must match exactly after an optional `www.` or `m.`. Never use
     a wildcard: `help.audible.com` stays an ordinary article.
   - **Book paths.** `/pd/<slug>/<ASIN>`, `/pd/<ASIN>`, `/ac/<…>/<ASIN>`, and
     `/webplayer?asin=<ASIN>` name a book.
   - **ASINs.** An ASIN is 10 ASCII alphanumerics with at least one digit, covering both
     the `B0…` and ISBN-10 shapes. Normalize it to uppercase: a lowercase ASIN gets an
     HTTP 200 _empty stub_ from Audible.
   - **Other Audible paths.** `/author/…`, `/series/…`, `/search…`, `/library…`,
     `/wl`/wishlist, `/podcast…`, and every other path on a marketplace host parse as
     non-book kinds.
   - **Amazon.** Product pages (`/dp/<ASIN>`, `/<slug>/dp/<ASIN>`, `/gp/product/<ASIN>`)
     on the matching amazon hosts (`amazon.com`, `amazon.co.uk`, …, exact match after
     `www.`/`smile.`) parse as `AmazonProduct`.
2. **Identity.**
   - **Canonical URL.** `canonical_url()` is `https://www.<host>/pd/<UPPER_ASIN>`. Every
     query parameter (`source_code`, `share_location`, `qid`, `pf_rd_*`, …) and every
     fragment is dropped, and `m.` becomes `www.`.
   - **Cleaning hooks.** Hook it into `clip_url::validate_and_clean` and
     `clip_url::dedupe_key_for` next to `spotify::canonical_entity_url`, so that every
     spelling records and dedupes as the canonical URL. `WebUrl.host` is the marketplace
     host without `www.`.
   - **Find keys.** `ref_library/identity.rs` adds the stored key
     `audible:<code>:<ASIN>`. Queries `audible:<code>:<ASIN>` and `audible:<ASIN>`
     (expanded across marketplaces) resolve in `bob ref find`, the way `arxiv:` does.
     Every URL spelling also matches through the canonical key.
3. **Routing.** `url_routing/intent.rs` gains `RouteHint::Audiobook` (`"audiobook"`) for
   book links. In `url_routing/policy.rs`, `admits` refuses non-book Audible kinds and
   Amazon product pages, which stay ordinary capture/Keep items exactly like Spotify
   shows.
4. **Create guards.** `audible::prepare_create_target(raw, listen, html)` runs in
   `create.rs` next to the Spotify call, before the recapture preflight. It refuses with
   exit 2, using `message\nhint: hint`:

   | Case                                      | Message                                                                                 | Hint                                                                                                                               |
   | ----------------------------------------- | --------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
   | `-L`                                      | `--listen does not apply to Audible books: the book is already audio`                   | `drop -L; listen in the Audible app`                                                                                               |
   | `-H`                                      | `--html does not apply to Audible links: bob reads books from Audible's public catalog` | `drop -H`                                                                                                                          |
   | author page                               | `Audible author pages are not references: <url>`                                        | `share one book's link from the Audible app (⋯ → Share)`                                                                           |
   | series page                               | `Audible series are not references: <url>`                                              | `capture each book by its own link`                                                                                                |
   | search, library, wishlist, podcast, other | `not an Audible book link: <url>`                                                       | `share the book's link (audible.com/pd/…)`                                                                                         |
   | Amazon product page                       | `Amazon product pages are not references: <url>`                                        | `for an audiobook, share its link from the Audible app (audible.com/pd/…); for a print book, file your own Markdown with -t books` |

   A book link becomes its canonical URL. `collection.rs` refuses an Audible link among
   several TARGETs: `Audible books are captured one at a time: <url>`, with the hint
   `run bob ref create once per book`.

5. **Lane cost** (`decisions:capture-keystrokes-have-latency-budgets`).
   - **Lane.** The `capture-parse` / `capture --dry-run` URL-intent classification.
   - **Bench.** Run `scripts/dev/bench_capture` before and after on the same host, with
     a draft holding an Audible URL and a plain article URL (see
     `docs/develop/capture-performance.md`). Record both in the phase bead. A regression
     over 20% blocks landing.
6. **Tests.**
   - **Unit table in `audible.rs`.** Every marketplace; `www.`/`m.`/bare hosts; each
     book path; slug and no-slug forms; lowercase to uppercase; tracking parameters
     stripped; `help.audible.com` gets `None`; each non-book kind; Amazon shapes; ASIN
     edge cases (no digit, 9 or 11 characters).
   - **Routing and identity.** `url_routing` intent and policy tests; identity and find
     tests.
   - **CLI.** `tests/cli/highlights/audible.rs` covers every refusal row and its exit
     code.
7. **Docs.**
   - `docs/highlights-create.md`: a new `## Audible` section after `## Spotify`
     (grammar, canonical identity, the refusal table above).
   - `docs/ref.md`: capture/Keep admission (book links carry route hint `audiobook`;
     other Audible paths and Amazon product pages stay ordinary items) and the
     `audible:` find queries.
   - `docs/reference/json-outputs.md`, if it lists route hints.
   - Commit as `feat(ref)!:`.

Until `audiobook_route` lands, book links canonicalize and still reach the article
engine. That is no worse than today.

## audible_metadata — Browserless catalog ladder, chapters, and cover

Create the new `src/native/highlights_ref/audiobook/{mod,metadata,chapters}.rs`. Nothing
in it prints. Each degradation becomes exactly one warning string, the way
`podcast/dossier.rs` does it.

1. **Tier 1: the catalog API.**
   `GET https://api.<host>/1.0/catalog/products/<ASIN>?response_groups=contributors,media,product_attrs,product_desc,product_extended_attrs,rating,series,category_ladders&image_sizes=500,1024`
   goes through `fetch.rs::fetch_url_capped`. Parse it into `AudiobookMetadata`:
   - title, subtitle, authors, and narrators;
   - publisher, `release_date`, `runtime_length_min`, `format_type`, and language;
   - the publisher summary HTML;
   - the cover (prefer 1024 px, then 500 px);
   - series name and sequence, leaf genres (at most 3), and rating average and count;
   - `content_delivery_type`.

   An HTTP 200 without a title, or with empty `asset_details` and no product fields, is
   a **stub**, and the ladder goes to Tier 2.

2. **Refuse non-books after the fetch, writing nothing.** These are typed errors
   carrying a message and a hint:
   - `content_delivery_type` `BookSeries`: `Audible series are not references`.
   - `PodcastParent` or `PodcastEpisode`: `Audible podcasts are not references`, with
     the hint `bob files Audible books only`.
3. **Tier 2: the product page.** Fetch `https://www.<host>/pd/<ASIN>` and read its
   Schema.org `Audiobook` JSON-LD: `name`, `author`, `readBy`, `datePublished`,
   `duration` (ISO-8601 to minutes), `publisher`, `image`, `description`, `inLanguage`,
   and `aggregateRating`. Use it only when Tier 1 fails or stubs. If neither tier yields
   a real title, **fail closed**: write nothing, and never fall through to the article
   engine.
4. **Tier 3: first-party chapters, fail-open.**
   `GET https://api.<host>/1.0/content/<ASIN>/metadata?response_groups=chapter_info` (no
   authentication) returns `content_metadata.chapter_info.chapters`.
   - Flatten nested parts: a part entry gets role `part`, and its children get role
     `chapter`.
   - Trim trailing tabs and whitespace from titles.
   - `Opening Credits` and front excerpts get role `front`. `End Credits` and publisher
     excerpts or previews get role `back`. Chapter counts exclude front/back/part rows.
   - Any failure or timeout produces exactly one warning and the dossier has no
     chapters.
   - With `highlights.audible.chapters: off`, make no request. Parse that key in
     `config/mod.rs` the way `highlights.podcasts.enrich` is parsed (`auto | off`,
     default `auto`).
5. **Cover.** Reuse `podcast::cover::fetch_cover`. A missing cover is one warning.
6. **Settling fields.**
   - `-T`, `-A`, and `-p` overrides always win, and each field records its origin
     (catalog, JSON-LD, or override) for dry-run reports.
   - `author` and `narrator` are formatted "A", "A and B", or "A, B, and C".
   - `summary` is the subtitle.
   - The stem comes from `title_stem(title)`, using the title alone, never the subtitle
     or the ASIN.
   - The overview drops a leading paragraph whose letters are all uppercase (for example
     "INSTANT NEW YORK TIMES BESTSELLER") and any review or upsell blocks.
7. **Fixtures** (`tests/fixtures/audible/`). Capture each live once, trimmed to the
   parsed fields:
   - the US `1250834384` catalog response, its chapter list (22 entries), and its
     product-page JSON-LD;
   - the empty stub (`B08XZY5ZF7`);
   - a `BookSeries` and a `PodcastParent` product;
   - one multi-part book with part dividers.

   Add the fake-curl helper `tests/cli/highlights/audible_fake.rs`.

8. **Tests.**
   - Every tier and fallback.
   - The stub goes to JSON-LD; JSON-LD failing too means fail closed.
   - Series and podcast refusals.
   - Chapter roles and counts, the trailing-tab cleanup, and the endpoint failing
     (exactly one warning).
   - `off` makes no request.
   - Overrides win.
   - Shouting is dropped from the overview.
9. **Docs.** Add the `highlights.audible.chapters` row to
   `docs/reference/configuration.md`, and the metadata ladder to the `## Audible`
   section of `docs/highlights-create.md`.

## dossier_render — The audiobook Book Dossier layout in the offline renderer

In `scripts/web_clip/web_clip_render.py`, add `AUDIOBOOK_KIND = "audiobook"`,
`is_audiobook`, and `validate_audiobook`, which enforces the payload contract above and
raises `PayloadError`. Then add a dossier branch beside `podcast_episode` and generalize
the adapter's dossier dispatch (`web_clip_adapter.py`, near `is_podcast_episode`) so
both kinds print through the offline `render` op. The design should feel like the back
cover of an album, never a storefront: 2–4 pages, reusing the episode dossier's type
scale, hairlines, and pill icons.

1. **Page 1, the book plate.**
   - A square cover with a hairline border.
   - The kicker `AUDIOBOOK · MACMILLAN AUDIO`, or `<SERIES> · BOOK <n>` when the book is
     in a series.
   - The title, then the subtitle in italics.
   - The byline `By Oliver Burkeman · Read by the author`. It collapses to "the author"
     when the narrators equal the authors; otherwise it reads `Read by <narrators>`.
   - A quiet facts row, `Unabridged · 6 h 13 min · Aug 10, 2021 · ★ 4.7 (6,589)`. Each
     absent fact is omitted along with its separator.
   - A "Listen on Audible" pill (play icon) linking `access_url`.
   - The canonical URL in quiet monospace.
   - At most 3 genre chips.
2. **The chapter table**, the working centerpiece.
   - Columns: start time (`H:MM:SS`, tabular monospace), the chapter title as real,
     selectable text, and a right-aligned length ("18 min", or "45 s" under a minute).
   - `part` rows print as small-caps rules. `front` and `back` rows are muted.
   - Use a single column for 24 or fewer `chapter` rows, and two columns above that.
   - With no chapters, omit the table and print no placeholder.
3. **Overview.** Print the publisher overview sanitized with the adapter's `sanitize`.
4. **Provenance footer.** It lists the metadata source, the chapter source, the ASIN
   with its marketplace, and the capture date.
5. **Source view.** `source_html` holds the same content as Markdown-able HTML, so the
   source store and `bob ref links` work
   (`decisions:code-copy-reads-render-time-catalog`).
6. **Fixture** `scripts/web_clip/fixtures/audiobook.json`, built from the contract
   example. Add self-test cases for:
   - contract violations;
   - narrator equals author collapsing to "the author";
   - absent rating, series, and cover leaving no dangling separators;
   - 24 versus 25 chapters switching to two columns;
   - parts rendering as rules and credits as muted;
   - the access pill linking `access_url`.

   Browser-backed checks skip cleanly without a browser.

7. **Gates.** `just check-web-clip-adapter` and `just check`. Attach a PNG of page 1
   rendered from the fixture to the phase bead as an artifact, so Bryan can judge the
   design.

> [!decision] access_chip = cloud_player The pill reads "Play in Cloud Player"; the
> layout is unchanged.

## audiobook_route — The audiobook route in bob ref create

1. **Builder** (`audiobook/dossier.rs`, mirroring `podcast/dossier.rs`).
   `prepare(book, overrides, captured, scratch, progress)` climbs the ladder, fetches
   the cover and chapters, and settles the fields. `Dossier::article_json()` writes the
   payload, `Dossier::render()` prints it through `ClipAdapterClient` with a `render`
   request, and `capture_summary()` and `stem()` support reports. Create and ingest
   share it.
2. **Route** (`create/audiobook_route.rs`, mirroring `create/podcast_route.rs`).
   - **Dispatch.** `create.rs` dispatches Audible book links there before
     `fetch_and_route`.
   - **Ref type.** The default ref type comes from
     `default_ref_type_for_kind("audiobook")`, which returns a new
     `DEFAULT_AUDIOBOOK_REF_TYPE = "books"`; `-t` still wins.
   - **Target.** The target is `books/<title_stem>`; `-N` wins.
   - **Dedupe.** Check the canonical URL plus any legacy key, with the same post-fetch
     identity guard the podcast route uses.
   - **Marker fields.** `source_url` (canonical), `author`, `narrator`,
     `duration_minutes` (`MarkerValue::Number`), `published`, `summary`, and `captured`.
   - **Field roles.** Register `narrator` and `duration_minutes` in `props/roles.rs` as
     `owned_derived("reference importer", …)`.
3. **Dry run** (parity with the podcast route). Print:
   - `source: <url> (Audible book)`;
   - title, subtitle, author, narrator, and published, each with its origin;
   - `duration: 6 h 13 min`;
   - `chapters: 22 (2 muted)`, or `chapters: none` plus the single warning;
   - cover status, target, and marker;
   - `writes: none`.
4. **Recapture.**
   - Bare `-f` rereads as `<stem>__vN`. `-f overwrite` replaces the filed reading in
     place, keeping its note, stem, id, task, and status, by mirroring
     `overwrite_podcast`.
   - **Add a CLI test for the Phase-0 upgrade.** Take a Markdown-born `books` reference
     whose frontmatter `source_url` is the canonical Audible URL.
     `bob ref create <that url> -f overwrite` must replace it in place and keep the
     note, id, reading task, and parent.
   - If the existing overwrite family refuses that shape by design, do not widen
     overwrite semantics in this phase. Leave the test as a documented refusal (with its
     message), and record a `PROPOSED FOLLOW-UP:` on the phase bead. `rollout` takes its
     fallback.
5. **Source store.** After install, call `web_source::persist_article_store` with the
   rendered source view, keyed to the canonical URL. A queued (`-k`) birth adopts the
   store by PDF digest.

   **Raw snapshot** (settled; see "Settled defaults"). Extend the store write
   (`source_store.rs`) so the audiobook route also writes `audible.json` into the same
   `<stem>--<hash12>/` directory, write-once with the store. The file holds the trimmed
   catalog and chapter responses plus `fetched_at`. When the directory already exists,
   the first snapshot is kept. Teach `inspect_source_stores` and `bob ref doctor` that
   the file is expected, and add one sentence to the source-store docs
   (`docs/vault-git-sync.md#reference-sources` or wherever the store layout is
   documented). The vault's existing `!/.bob/ref-sources/**/*.json` allowlist already
   syncs the file.

6. **Guards.** `-a`/`--audio` with an `.aax` or `.aaxc` file refuses (exit 2,
   `Audible AAX/AAXC files are DRM-locked; bob never binds them as companion audio`).
   Every other `--audio` behaves as on any route, but no hint ever suggests it.
7. **Help** (read `cli_rules.md` first).
   - The Targets list gains
     `Audible book (audible.com/pd/…, any marketplace) -> book dossier from Audible's public catalog (default ref type books); other Audible links and Amazon product pages refuse`.
   - The `-t` default list gains "books for Audible books".
   - `-H` reads "refused for Spotify and Audible links".
   - `-L` mentions the Audible refusal.
   - Add the example `bob ref create https://www.audible.com/pd/1250834384 -d -P gtd`.
   - Run `just docs-gen`.
8. **Docs.**
   - `docs/highlights-create.md`: a route-table row and requirements row, and the
     dossier description and named non-goals in `## Audible`.
   - `docs/ref.md`: the route mention.
   - `docs/concepts/reference-library.md`: a short "works have editions" paragraph (a
     book is one work, and Audible, a print copy, or an ebook is an edition).
   - Run `just docs-check`.
9. **Tests** (`tests/cli/highlights/audiobook_create.rs`, with fake curl and the fake
   adapter):
   - a real create files `ref/books/four_thousand_weeks.md` with every frontmatter field
     above and one reading task;
   - dry-run lines;
   - dedupe across URL spellings (slug, `m.`, lowercase ASIN, `webplayer`, tracking
     parameters);
   - the chapter-less fail-open;
   - a fail-closed stub writes nothing;
   - the series refusal after fetch;
   - reread and overwrite;
   - the Phase-0 upgrade test;
   - `.aax` refused;
   - the source store pointer.

   Commit as `feat(ref)!:`.

## audiobook_ingest — Capture jobs and Keep file Audible books through the same route

1. **Ingest branch.** In `ingest.rs`, an admitted Audible book URL goes through a new
   `ingest_audiobook_route`, beside `ingest_podcast_route`, that uses the shared
   builder.
   - **Errors.** Series, podcast, and no-title results become typed, permanent
     `unsupported_content` errors that carry the create message and hint.
   - **Transient failures** keep their classified (retryable) kinds, so a failed fetch
     falls back to the existing inbox task marked ⚠, never a storefront PDF.
   - **Source store.** Persist it with `persist_article_store_quiet`, and thread its
     pointer into intake.
2. **`%l`.** On an Audible book, `%l` is ignored on both queued and unchanged items. The
   item's `listen_hint` reads
   `Audible books are already audio · %l ignored · listen in the Audible app`. Wire it
   in `capture/plan.rs` and `gkeep/pull.rs` beside the Spotify hint.
3. **Tests.**
   - `tests/cli/highlights/jobs.rs`: a seeded Audible job files a `books` dossier with
     `source_markdown`, and a series job fails permanently with the hint.
   - `tests/gkeep_pull.rs`: a Keep Audible link files, and `--json` stdout is unchanged.
   - Capture dry-run: an Audible draft shows route hint `audiobook`, and `%l` yields the
     hint.
4. **Docs.** `docs/ref.md` (capture/Keep behavior and `%l`) and the Ingest boundary in
   `docs/highlights-create.md`.

## audible_search — bob audible search for canonical book links

> [!decision] search = no Skip this phase and mark its bead done with a note. Nothing
> else changes.

1. **Command.** `bob audible search <WORDS>...` is a new top-level group in the
   **Integrations** section (`src/runner.rs`). A bare `bob audible` prints help (read
   `cli_rules.md`; the group's membership rule is "read-only lookups against Audible's
   public catalog").
2. **Flags** (sorted, each with a short alias):
   - `-j, --json`
   - `-l, --limit <N>` (default 5, maximum 20)
   - `-m, --marketplace <CODE>` (default `us`; the codes come from `audible.rs`)
3. **Request.**
   `GET https://api.<host>/1.0/catalog/products?keywords=<words>&num_results=<n>&products_sort_by=Relevance&response_groups=contributors,product_attrs,media`
   through `fetch.rs`. No login. Results that are series or podcasts are dropped.
4. **Output.** Numbered rows in color. Each row shows:
   - a bold title and a dim subtitle;
   - `by <author> · read by <narrator> · 6 h 13 min · 2021`;
   - then either the indented create line `bob ref create https://www.<host>/pd/<ASIN>`,
     or `filed: <stem>` when the canonical key is already recorded in the library.

   No results exits 1 with `hint: try fewer words or another --marketplace`.

5. **JSON.** `--json` prints the rows as objects:
   `asin, marketplace, title, subtitle, authors, narrators, duration_minutes, released, canonical_url, filed_stem`.
   Document it in `docs/reference/json-outputs.md`.
6. **Hints.** Append `, or find it with bob audible search <title>` to the Amazon and
   `not an Audible book link` refusal hints from `audible_identity`.
7. **Tests and docs.** Fake-curl CLI tests: rows, the filed marker, `--json`, no
   results, a marketplace host. Then `docs/command-catalog.md`, `just docs-gen`, and
   `just docs-check`.

## plugin_surfaces — Ref Card byline, generalized Listen chip, and Reading Board books

Open `bob-plugins` with `/sase_repo` and read its `AGENTS.md`. Never edit plugins under
`~/bob/` directly.

1. **Ref Card byline.** When `narrator` is present, the author slot reads
   `Oliver Burkeman (read by the author)` if the narrator equals the author, and
   otherwise `Oliver Burkeman (read by Jane Doe)`. A positive integer `duration_minutes`
   adds `· 6 h 13 min`. Both are omitted when absent, and nothing is zeroed.
2. **Listen chip, one meaning.**
   - A declared local `audio:` file opens as it does today.
   - Otherwise, an audio-primary note opens its `source_url` as a passive anchor, with
     no shell command. A note is audio-primary when it has a `narrator:` field (an
     audiobook) or its `source_url` is a Spotify episode (`open.spotify.com/episode/…`).
   - Otherwise the chip is hidden.

   This also gives Spotify episodes a Listen chip. Keying on bob-stamped `narrator`
   avoids a second Audible URL grammar in the plugin.

3. **Reading Board.** Add a `books` entry to `READING_BOARD_KIND_MAP` with the icon and
   label from `REF_CARD_KIND_VOCABULARY` (📕 Book; verify the entry first). Add its test
   and fixture kind.
4. **Docs.** Update the mounted `ref-card.md` source in bob-plugins: the byline and the
   Listen rule.
5. **Build and deploy.** Run the plugin tests, `npm run build`, `npm run build:check`,
   then `bob plugins sync`.

Lane words stay Reading and Read for audiobooks (settled; see "Settled defaults").

> [!decision] access_chip = cloud_player For Audible notes, the Listen chip opens
> `https://www.<host>/webplayer?asin=<ASIN>`, derived from `source_url`.

## mac_surfaces — Bob Refs shows books with cover, tint, and search words

Open `bob-mac-capture` with `/sase_repo` and read its `AGENTS.md`. Bob Refs paints only
what `bob ref list/show` report (`decisions:mac-capture-is-a-thin-client`). Verify each
claim below before editing.

1. **Thumbnail.** `RefsInspectorView.swift` `showsThumbnailSlot` includes `.book`,
   because page 1 is the dossier's cover plate.
2. **Tint.** `.book` gets `.orange` in `RefsVisualTokens.swift`, unless another kind or
   status already uses orange.
3. **Search words.** `RefsRanking.swift` `kindWords(.book)` gains `book`, `books`,
   `audiobook`, and `audible`.
4. **Route chip.** Confirm that the capture route chip renders the new `audiobook` hint.
   If the Swift side maps known hint strings, add the case with a fitting SF Symbol (for
   example `headphones`).
5. **Tests and gate.** Add `RefsModelTests` cases. Watch the exact-SHA macOS CI run to
   green with `/sase_monitor`, or gate first with `scripts/dev/macos-ci-check`.

## rollout — refs.base books branch, upgrade the filed book, and live smoke

1. **Vault.** In `~/bob/refs.base`, insert a `/books` → `"📕 Book"` branch into the
   `category` formula before the `"🔖 Ref"` fallback, and let vault sync commit it.
2. **Build.** Build bob from this epic's HEAD (`cargo build --release`) and use that
   binary for the steps below.
3. **Live smoke.** This is the only live Audible traffic in the epic. Dry-run the
   canonical URL. Then dry-run a share-style spelling
   (`https://www.audible.com/pd/Four-Thousand-Weeks-Audiobook/1250834384?source_code=…`)
   and confirm it resolves to the same identity. Confirm that an author page refuses. If
   search shipped, run `bob audible search four thousand weeks`.
4. **Upgrade the filed book.** Dry-run
   `ref create https://www.audible.com/pd/1250834384 -f overwrite -d`, then the real
   run. Verify that:
   - the note, id `four_thousand_weeks`, reading task, and parent are unchanged;
   - the PDF is the Book Dossier;
   - `narrator` and `duration_minutes` are stamped.

   If the overwrite refuses (see `audiobook_route` step 4), leave the Phase-0 note
   untouched and record the refusal as a `PROPOSED FOLLOW-UP:`.

   > [!decision] file_now = no The book was never filed. Run
   > `ref create <canonical url> -P <parent>` with the freshly built bob instead, and
   > retitle the req as described in `file_the_book` step 6.
