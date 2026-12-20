---
tier: tale
size: medium
title:
  Fix YouTube Ref Tier-2 Metadata, Chapters, Glued Hashtags, Short Poster PDF Layout,
  and Reading Board Short Badges
goal:
  "Fix epic-caused defects uncovered during bob-cli-113 landing verification:
  non-redirecting Shorts probe and live-sized HTML caps, real ytInitialData
  chapter/date/channel extraction, glued trailing hashtag stripping, Short Poster and
  Long-Form Video Dossier CSS + chapter segment durations, video_format in bob ref list
  JSON, re-render the two migrated live Shorts on 1 page, and close out epic
  bob-cli-113."
proposed_by: bbugyi200.apollo.bob-cli-113.land
proposed_with: agy/gemini-4-neon-xhigh
bead: bob-cli-113
status: done
---

- **PARENT:**
  [202612/youtube_ref_notes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/youtube_ref_notes.md)
- **BEAD:**
  [bob-cli-113](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-113/README.md)
- **AGENTS:**
  - [bbugyi200.apollo.bob-cli-113.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-113.land.md)
- **COMMITS:**
  - [fd2daf4](https://github.com/bobs-org/bob-cli/commit/fd2daf4fed8e66a8d64b20ea02dadd527b932957)
    — fix(youtube): landing repairs for Shorts probe, chapters, hashtags, poster CSS,
    video_format

# Plan: YouTube Video References (`bob-cli-113`) Landing Fixes & Closeout

Landing audit of epic `bob-cli-113` (`plan:202612/youtube_ref_notes.md`) verified all
six child phases (`bob-cli-113.1` through `bob-cli-113.6`), their commits across
`bob-cli`, `bob-plugins`, and `bob-mac-capture`, and the live vault migration in
`~/bob`. Direct source inspection and live YouTube probes uncovered six epic-caused
defects in `bob-cli` (including the two `PROPOSED FOLLOW-UP` reports from
`bob-cli-113.6`) that break real-world YouTube capture, Short Poster pagination,
long-form chapter extraction/durations, and Reading Board Short badges.

This tale fixes only those remaining epic defects in `bob-cli`, refreshes the two
migrated live Shorts in `~/bob`, verifies all gates, and closes out epic `bob-cli-113`.

## Governing Decisions Honored

- `decisions:references-are-ingested-at-birth` — Live `--overwrite` re-captures run
  through coordinated inline birth/overwrite ingest.
- `decisions:reference-sources-are-preserved-write-once` — Overwrite replaces the PDF
  and records a fresh content-addressed `.bob/ref-sources/videos/...` store carrying
  `source.md`, `code.json`, and `video.json`.
- `decisions:code-copy-reads-render-time-catalog` — Rendered chapter and canonical links
  stay indexed in `code.json` via `web_source.rs` + `pdf_links.rs`.
- `decisions:open-pdf-writes-are-coordinated` — Coordinated PDF writes stay intact.
- `decisions:card-editors-cover-authored-type-fields` — `video_format` remains a derived
  read-only property; exposing it in `bob ref list -f json` does not make it
  user-authored.
- `decisions:bob-cli-releases-ride-a-daily-train` — Never edit `Cargo.toml` version or
  `CHANGELOG.md`.

## Remaining Epic Work

### 1. Non-Redirecting Shorts Probe, Same-Host Metadata Guard, Live HTML Caps, and `InputForm::Short` Fallback

**Files:**

- `src/native/highlights_ref/fetch.rs`
- `src/native/highlights_ref/youtube/metadata.rs`
- `src/native/highlights_ref/youtube/dossier.rs`
- `src/native/highlights_ref/youtube/mod.rs`
- `src/native/highlights_ref/create/youtube_route.rs`
- `src/native/highlights_ref/ingest.rs`

**Defects found:**

1. `probe_shorts` calls `fetch_url_capped`, which follows `HTTP 3xx` redirects. On real
   YouTube, `GET https://www.youtube.com/shorts/<ID>` for any standard (non-Short) video
   returns `HTTP 303` with `Location: https://www.youtube.com/watch?v=<ID>`. Following
   that redirect lands on `HTTP 200` and misclassifies standard long-form videos as
   `VideoFormat::Short`. Existing unit tests missed this because `FakeYoutube`'s fake
   curl always emits an empty redirect line.
2. Live YouTube `/shorts/<ID>` HTML is ~1.17–2.29 MiB and `/watch?v=<ID>` HTML is
   ~1.25–1.60+ MiB, so `SHORTS_BODY_MAX_BYTES = 256 * 1024` and
   `PAGE_MAX_BYTES = 1024 * 1024` fail open on real YouTube pages (`bob-cli-113.6` note
   #1), causing `Credits to Gasisa AI` (`CikQoscoTsQ`) to miss `ytInitialData`,
   `published`, and `channel_handle`.
3. Phase 2 requires no cross-host redirects on YouTube metadata endpoints, which
   `fetch_url_capped` does not enforce.
4. `YouTubeVideo::input_form` is marked `#[allow(dead_code)]` and ignored: when
   `probe_shorts` fails open (or `enrich_auto` is `false`), an explicit
   `https://youtube.com/shorts/<ID>` URL loses its known Short format.

**Changes:**

- In `src/native/highlights_ref/fetch.rs`:
  - Add `pub(super) fn fetch_url_no_redirect_capped(...)`: performs one SSRF-pinned
    `curl_one_hop` without following `3xx` redirects, enforces `bytes <= max_bytes` when
    not redirecting, and returns the raw status (`303`, `200`, etc.).
  - Add `pub(super) fn fetch_url_same_host_capped(...)`: follows redirects only when the
    target URL's ASCII-lowercased host matches the initial request host (refusing
    cross-host redirects as `FetchError`).
- In `src/native/highlights_ref/youtube/metadata.rs`:
  - Raise `SHORTS_BODY_MAX_BYTES` and `PAGE_MAX_BYTES` to `5 * 1024 * 1024` (5 MiB).
  - Switch `probe_shorts` to `fetch_url_no_redirect_capped` so `HTTP 303` returns
    `Some((VideoFormat::Standard, None))` immediately without following to `/watch`.
  - Switch `fetch_oembed`, `fetch_watch_page`, and `fetch_data_api` to
    `fetch_url_same_host_capped`.
  - Pass `input_form: InputForm` through `dossier::prepare*` →
    `metadata::fetch_youtube_with_oembed` (removing `#[allow(dead_code)]` on
    `YouTubeVideo::input_form`). Initialize `metadata.video_format` from `input_form`
    (`InputForm::Short => VideoFormat::Short`,
    `InputForm::Watch => VideoFormat::Standard`), let a successful `probe_shorts` result
    override it, and adjust the fail-open warning wording when an explicit `/shorts/`
    URL keeps `VideoFormat::Short`.
- Extend `FakeYoutube` in `src/native/highlights_ref/youtube/mod.rs` to support optional
  `<surface>.redirect` files in `write_fake_curl`, and add unit tests proving:
  - `/shorts/<ID>` returning `303` with `Location: https://www.youtube.com/watch?v=<ID>`
    classifies as `VideoFormat::Standard` without requesting `/watch`.
  - Cross-host redirects on `oEmbed` / `watch` / `Data API` are rejected.
  - `/shorts/<ID>` and `/watch?v=<ID>` HTML payloads >1.3 MiB parse cleanly.
  - Explicit `InputForm::Short` stays `VideoFormat::Short` if `probe_shorts` fails open
    or `enrich_auto == false`.

### 2. Real `ytInitialData` Chapter, Publish Date, Channel Handle, and Description Parsing

**Files:**

- `src/native/highlights_ref/youtube/chapters.rs`
- `src/native/highlights_ref/youtube/metadata.rs`

**Defects found:**

1. `chapters_at_path` slices `&text[pos..(pos + 64 * 1024).min(text.len())]` directly on
   byte offsets, which can panic if `pos + 64 * 1024` lands inside a multi-byte UTF-8
   character.
2. More importantly, `chapters_at_path` only looks for `"simpleText":"M:SS"` regexes,
   which do not exist in real YouTube `DESCRIPTION_CHAPTERS` / `AUTO_CHAPTERS` payloads!
   On real chaptered videos (e.g. `zjkBMFhNj_g`), `ytInitialData` encodes chapters in
   `markersMap`:
   ```json
   {
     "key": "DESCRIPTION_CHAPTERS",
     "value": {
       "chapters": [
         {
           "chapterRenderer": {
             "title": { "simpleText": "..." },
             "timeRangeStartMillis": 20000
           }
         }
       ]
     }
   }
   ```
   (and engagement panels may carry `macroMarkersListItemRenderer` with
   `timeDescription.simpleText`).
3. `find_publish_date`, `find_channel`, and `find_description` repeatedly serialize the
   entire multi-megabyte `ytInitialData` JSON via `value.to_string()`, scan unscoped
   substrings (risking picking a related video's `/@handle` or date), and `find_channel`
   leaves trailing path segments like `/@dagr8vireactz/shorts` on the handle.
4. `parse_watch_page` only checks `ytInitialData` for `lengthSeconds`, missing
   `lengthSeconds` when it is present elsewhere in the watch HTML on non-gated standard
   videos.

**Changes:**

- In `src/native/highlights_ref/youtube/chapters.rs`:
  - Replace the string-slice regex scanner with structured recursive traversal over
    `serde_json::Value` (zero `value.to_string()`, zero UTF-8 slicing panic risk):
    - Search for `"markersMap"` arrays containing objects whose `"key"` is
      `"DESCRIPTION_CHAPTERS"` (preferred, source `"description"`) or `"AUTO_CHAPTERS"`
      (fallback, source `"auto"`).
    - Read each chapter's `chapterRenderer` (or `macroMarkersListItemRenderer`): extract
      title from `title.simpleText` or joined `title.runs[].text`; extract `start_secs`
      from `timeRangeStartMillis` (u64 or numeric string, integer divided by 1000) or
      `startTimeText.simpleText` / `timeDescription.simpleText` via `parse_timestamp`.
      Keep strictly increasing `start_secs` and non-empty trimmed titles.
    - Keep backward compatibility with any existing unit test fixture shapes.
- In `src/native/highlights_ref/youtube/metadata.rs`:
  - `find_publish_date`: walk `serde_json::Value` for `"dateText"` (`simpleText` or
    joined `runs[].text`, stripping optional leading `"Premiered "`,
    `"Streamed live on "`, or `"Published on "` before `normalize_date`), falling back
    to general date-shaped `simpleText`/`text` only if no `dateText` matches.
  - `find_description`: walk `serde_json::Value` for `"attributedDescription"` →
    `"content"` via `Value::as_str()`.
  - `find_channel`: prefer `"videoSecondaryInfoRenderer"` / `"videoOwnerRenderer"`
    `canonicalBaseUrl` starting with `"/@"` before falling back to any `"/@"`
    `canonicalBaseUrl`, and strip any trailing path segments (e.g.
    `/@dagr8vireactz/shorts` → `@dagr8vireactz`).
  - In `parse_watch_page`: if `ytInitialData` yields no `duration_seconds`, fall back to
    `find_length_seconds(&text)` on the full watch HTML (still ignoring
    `playabilityStatus: LOGIN_REQUIRED` cleanly).
- Add unit tests covering real `markersMap` (`DESCRIPTION_CHAPTERS` and `AUTO_CHAPTERS`
  with `timeRangeStartMillis` and multi-byte UTF-8 / emoji titles),
  `"Premiered Jul 1, 2026"`, `/@handle/shorts` normalization, and watch HTML
  `lengthSeconds` fallback alongside `LOGIN_REQUIRED`.

### 3. Glued Trailing Hashtag Stripping & `parse_shared_offset` Cleanup

**File:** `src/native/highlights_ref/youtube/mod.rs`

**Defects found:**

1. `bob-cli-113.6` note #2: live oEmbed title
   `"Goku vs one punch#shorts #shortvideo  #goku  #saitama"` cleans to
   `"Goku vs one punch#shorts"` because `punch#shorts` has no space before `#`.
2. `parse_shared_offset` has a redundant unreachable
   `else if fragment.starts_with("t=")` branch left over from a Clippy workaround.

**Changes:**

- Update `clean_video_title` so after popping whitespace-separated trailing `#hashtag`
  words, it also strips any trailing glued `#hashtag` suffix(es) from the last remaining
  word (for example `punch#shorts` → `punch`, `fight#shorts#anime` → `fight`), trimming
  any empty/separator leftovers while preserving non-hashtag `#` tokens like `C#` (`#`
  with empty body) and mid-title hashtags. If stripping glued suffixes empties the
  remaining words, fall back to the hashtag-only de-sigil behavior so the title is never
  empty.
- Simplify `parse_shared_offset` fragment handling to:
  ```rust
  if let Some(fragment) = url.fragment()
      && let Some(value) = fragment.strip_prefix("t=")
  {
      raw_offsets.push(value.to_string());
  }
  ```
- Add unit tests for `"Goku vs one punch#shorts #shortvideo  #goku  #saitama"` →
  `"Goku vs one punch"`, `"Clip#shorts#fyp"` → `"Clip"`, `"C# tutorial #shorts"` →
  `"C# tutorial"`, and `video_stem("Goku vs one punch#shorts #goku")` →
  `"goku_vs_one_punch"`.

### 4. Video Dossier CSS, Strictly 1-Page Short Poster, and Real Chapter Segment Durations

**Files:**

- `scripts/web_clip/template/reader.css`
- `scripts/web_clip/web_clip_render.py`
- `scripts/web_clip/web_clip_adapter.py`

**Defects found:**

1. `scripts/web_clip/template/reader.css` has zero `.youtube-*` rules. Real tall
   portrait `oar2.jpg` Short thumbnails (e.g. `720×1280` on `Credits to Gasisa AI`)
   render unstyled at full page height on Page 1 and push all Short Poster text onto
   Page 2, violating the plan's strict 1-page Short Poster requirement. Additionally,
   Short Posters print the canonical URL twice (`masthead-provenance` and
   `youtube-canonical-wrap`).
2. `_youtube_chapter_list` in `scripts/web_clip/web_clip_render.py` passes `None` to
   `format_chapter_duration(None)` for every chapter when `duration_seconds` is set,
   printing a broken dangling `" · "` with no segment duration.
3. `_youtube_browser_failures` in `scripts/web_clip/web_clip_adapter.py` only tested
   `youtube_short.json` with a tiny square test cover, never a realistic portrait Short
   poster.

**Changes:**

- In `scripts/web_clip/web_clip_render.py`:
  - Fix `_youtube_chapter_list` to compute each chapter's segment duration: for chapter
    `i`, `next_start = int(chapters[i + 1]["start_secs"])` if `i + 1 < len(chapters)`
    else `duration_seconds`; when `next_start is not None` and `next_start > start`,
    render
    `<span class="youtube-chapter-duration">{html.escape(format_chapter_duration(next_start - start))}</span>`
    (never emitting a dangling `" · "` when unknown).
  - On Short Posters (`assemble_youtube_video`), render the canonical URL once (remove
    the redundant duplicate `<section class="youtube-canonical-wrap">` or remove the
    duplicate URL from `masthead-provenance` so the page shows one clean canonical URL +
    `Captured <date>`, while `assemble_youtube_video_source` continues emitting the
    canonical link for `code.json`).
  - Add `.youtube-chapters-hours` class when any chapter timestamp is `>= 3600` so
    tabular monospace timestamps align cleanly.
- In `scripts/web_clip/template/reader.css`:
  - Add dedicated YouTube Video Dossier CSS (mirroring `.episode-*` and `.book-*`
    palette and editorial typography):
    - `.youtube-short-card` (compact 2-column grid with `.youtube-poster-short` pinned
      to a bounded portrait frame such as `width: 2.0in; height: 3.55in` with
      `object-fit: cover` and hairline `0.5pt solid #d0d7de` border, plus
      `.youtube-play-plate` styled cleanly when no poster exists) so any tall portrait
      `oar2.jpg` (`720×1280` / `1080×1920`) fits comfortably on **1 page** with generous
      whitespace for Highlights sticky notes.
    - `.youtube-hero`
      (`position: relative; width: 100%; aspect-ratio: 16 / 9; overflow: hidden; border: 0.5pt solid #d0d7de; margin: 0 0 0.85em;`),
      `.youtube-duration-badge` (subtle bottom-right corner pill), `.youtube-kicker`,
      `.youtube-title`, `.youtube-meta`, `.youtube-section-label`, `ol.youtube-chapters`
      / `.youtube-chapter` (3-column grid: right-aligned tabular monospace
      `.youtube-chapter-time`, selectable `.youtube-chapter-title`, right-aligned
      `.youtube-chapter-duration`), `.youtube-description`, and `.youtube-footer`.
- In `scripts/web_clip/web_clip_adapter.py`:
  - Update `_youtube_render_failures` to assert chapter segment durations render real
    lengths (`1 min`, `7 min`, `12 min`, `126 min`) with no dangling `·`.
  - Update `_youtube_browser_failures` to generate a realistic **720×1280 portrait**
    JPEG/PNG cover for `youtube_short.json` and assert `short_pages == 1` via `mutool`.

### 5. Expose `video_format` in `bob ref list -f json` for Reading Board Short Badges

**Files:**

- `src/native/ref_library/row.rs`
- `src/native/ref_library/mod.rs`
- `src/native/ref_library/{blocked_by.rs,coverage.rs,output.rs,resolve_tests.rs,show.rs,tests.rs}`
- `docs/ref.md`

**Defect found:**

- `bob-plugins` Reading Board (`241-plugin-reading-board-data.js` and
  `242-plugin-reading-board-models.js`, shipped in `bob-cli-113.4`) reads
  `value.video_format` from `bob ref list -f json` to paint `🎬 Video · Short` on
  Shorts. Because `bob-cli` canonicalizes `source_url` to `/watch?v=<ID>` and `RefRow`
  does not serialize `video_format`, Shorts never receive the `Short` badge on Obsidian
  Reading Boards.

**Changes:**

- Add additive nullable `pub video_format: Option<String>` to `RefRow` in
  `src/native/ref_library/row.rs` (populated from `front_string(front, "video_format")`
  in `src/native/ref_library/mod.rs`, carried in `RefRow::without_book_rows`, and
  initialized to `None` in test `RefRow` builders).
- Update the JSON row field list in `docs/ref.md` to include `video_format` among the
  additive `schema_version: 1` fields.
- Add a unit/CLI test confirming `bob ref list -t videos -f json` emits
  `"video_format": "short"` for a Short ref note and `null` for non-video notes.

### 6. Refresh the Two Migrated Live Shorts in `~/bob`

After building the fixed `bob` binary (`cargo build`), re-render the two live migrated
Shorts in `~/bob` in place using the newly built workspace binary so both live PDFs and
`video.json` stores reflect the fixed Tier-2 ladder and 1-page Short Poster CSS:

1. Overwrite `credits_to_gasisa_ai` while preserving its migrated title
   (`-T "Credits to Gasisa AI"`), `status: ready`, `parent: "[[bob]]"`, and
   `bob.md#^ref-credits-to-gasisa-ai`:
   ```bash
   cargo run -- ref create 'https://youtube.com/shorts/CikQoscoTsQ' -f overwrite -N credits_to_gasisa_ai -T "Credits to Gasisa AI"
   ```
   Verify:
   - `mutool info ~/bob/lib/videos/credits_to_gasisa_ai.pdf` reports `Pages: 1`
   - `~/bob/ref/videos/credits_to_gasisa_ai.md` has `status: ready`,
     `parent: "[[bob]]"`, `title: "Credits to Gasisa AI"`, `published: 2026-12-17`,
     `duration_seconds: 45`, `video_format: short`
   - Its active `.bob/ref-sources/videos/.../video.json` records
     `"metadata_tier": "yt_initial_data"` and `"channel_handle": "@dagr8vireactz"`
2. Overwrite `this_video_hit_me_so_hard` while preserving `status: read`,
   `parent: "[[kelly]]"`, and `kelly.md#^ref-this-video-hit-me-so-hard`:
   ```bash
   cargo run -- ref create 'https://youtube.com/shorts/zASe_52Wtfw' -f overwrite -N this_video_hit_me_so_hard
   ```
   Verify:
   - `mutool info ~/bob/lib/videos/this_video_hit_me_so_hard.pdf` reports `Pages: 1`
   - `~/bob/ref/videos/this_video_hit_me_so_hard.md` preserves `status: read`,
     `parent: "[[kelly]]"`, `published: 2026-12-17`, `duration_seconds: 42`,
     `video_format: short`
3. Verify live vault health:
   - `cargo run -- ref list -t videos -f json` shows both videos with
     `"video_format": "short"` and expected statuses (`ready` in `bob.md`, `read` in
     `kelly.md`).
   - `cargo run -- ref find youtube:CikQoscoTsQ` and
     `cargo run -- ref find youtube:zASe_52Wtfw` both resolve cleanly.
   - `cargo run -- ref doctor` reports `result: ok` with zero errors on `videos`
     notes/stores.

### 7. Verification and Epic `bob-cli-113` Closeout

1. Run verification gates in `bob-cli`:
   - `just check`
   - `just check-web-clip-adapter`
   - `just docs-check` (Do not run `just check-full` unless explicitly asked.)
2. Audit epic symbols for `bob-cli-113`:
   ```bash
   sase bead epic-symbols bob-cli-113
   ```
   Resolve or re-key every listed `--epic-symbol` entry (none are expected to exist;
   confirm the output is empty).
3. Close epic `bob-cli-113` cleanly without `--force` (never use `--force` merely to
   make close succeed, and never use `--force` to advance a successful nested landing):
   ```bash
   sase bead close bob-cli-113 --note "<concrete verification summary covering all 6 fixes, live 1-page Short re-renders, just check / web-clip-adapter / docs-check / symvision results, and follow-up triage recorded on bob-cli-113>"
   ```
4. Run `just symvision` to confirm the whitelist is clean after closing.
5. Set `status: done` in the YAML frontmatter of the epic's plan file — resolve the
   exact `PLAN` path via:
   ```bash
   sase bead read bob-cli-113 -r "Need the epic plan file path to mark status: done"
   ```
   and update `status: wip` → `status: done` in `plan:202612/youtube_ref_notes.md`.
6. Parent bead check: `bob-cli-113` has no `parent_bead`, so no parent bead close is
   needed.
7. Commit all changes through `/sase_final` in the same turn (remembering not to touch
   `Cargo.toml` version or `CHANGELOG.md` per
   `decisions:bob-cli-releases-ride-a-daily-train`).
