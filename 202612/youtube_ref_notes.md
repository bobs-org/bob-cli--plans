---
tier: epic
title: YouTube Video References (ref_type videos)
goal: "Support YouTube single-video links as first-class, PDF-backed ref_type: videos
  dossiers across bob-cli, Google Keep sync, Obsidian Ref Card / Reading Board, Bob Mac
  Capture / Bob Refs, and migrate the two 2026-12-18 Keep video shares.

  "
decisions:
  youtube_metadata_tier:
    ask: Should YouTube capture work zero-config without a YouTube Data API v3 key?
    choices:
      zero_config:
        Use oEmbed, ytInitialData, and /shorts/<ID> out of the box; auto-use Data API v3
        key when set
      require_api_key:
        Require highlights.youtube.api_key or BOB_YOUTUBE_API_KEY before clipping
        YouTube URLs
    default: zero_config
    why:
      Zero-config probes worked 4/4 on Linux; optional API key upgrades long-form
      duration later
    answer: zero_config
  keep_repeat_timestamp:
    ask:
      How should bob gkeep pull handle a repeat share of a filed video with a new ?t=?
    choices:
      file_task:
        Create an ordinary task linking [[ref/videos/<stem>]] and the timestamped URL
      archive_duplicate:
        Collapse the repeat share as AlreadyInLibrary and archive the Keep note without
        a task
    default: file_task
    why:
      Preserves newly shared timestamps without mutating authored ref notes in the
      background
    answer: file_task
  music_youtube_routing:
    ask: Should music.youtube.com links stay ordinary tasks instead of videos ref notes?
    choices:
      exclude_music:
        Keep music.youtube.com/* as tasks; route only youtube.com, youtu.be,
        youtube-nocookie
      admit_music:
        Route music.youtube.com/watch?v=<ID> links into ref/videos/ as video references
    default: exclude_music
    why: Matches Spotify's exclusion of music tracks so songs never enter reading queues
    answer: exclude_music
  unfiltered_library_visibility:
    ask: Should videos appear in unfiltered Reading Boards and Bob Refs All?
    choices:
      show_in_all:
        Show videos in unfiltered Reading Boards (Video/Short badge) and Bob Refs All
      opt_in_only:
        Hide videos from unfiltered Reading Boards and Bob Refs All unless explicitly
        filtered
    default: show_in_all
    why: "Matches books and podcasts while keeping Reading Boards filterable via type:"
    answer: show_in_all
  two_share_migration:
    ask: How should the two 2026-12-18 Keep video shares be migrated to ref/videos/?
    choices:
      bob_and_read:
        File Goku in bob.md (open) and Grim Reaper in kelly.md as read linked from
        ^grim-reaper-video
      inbox_and_read:
        File Goku in gkeep_inbox.md (open) and Grim Reaper in kelly.md as read linked
        from ^grim-reaper
      bob_and_open:
        File Goku in bob.md (open) and Grim Reaper in kelly.md with an open ready task
        plus wikilink
    default: bob_and_read
    why:
      Keeps Goku in bob.md (movable with Ctrl+Shift+M) and avoids duplicating Kelly's
      errand
    answer: bob_and_read
phases:
  - id: youtube-url-identity-routing
    title: YouTube URL grammar, policy, identity, and capture lane
    depends_on: []
    size: medium
    description:
      "youtube-url-identity-routing: implement synchronous YouTubeLink parsing,
      exclusion policy, youtube:<ID> lookup, config, derived frontmatter/marker fields,
      and capture %l lane with latency bench."
  - id: youtube-metadata-dossier-render
    title: Bot-gate-resilient metadata ladder, PDF dossiers, and video.json store
    depends_on:
      - youtube-url-identity-routing
    size: medium
    description:
      "youtube-metadata-dossier-render: build 4-tier metadata/chapter/poster extraction,
      Short Poster and Long-Form Dossier PDF templates, and write-once video.json
      source-store persistence."
  - id: youtube-create-ingest-gkeep
    title: Ref create, background ingest, Google Keep verification, and docs
    depends_on:
      - youtube-metadata-dossier-render
    size: medium
    description:
      "youtube-create-ingest-gkeep: wire bob ref create, ingest_url, Keep titled-video
      oEmbed verification and repeat timestamps, CLI help, and reference documentation."
  - id: obsidian-video-ref-card
    title: Obsidian videos Ref Card, Reading Board, and Copy Moment modal
    depends_on:
      - youtube-create-ingest-gkeep
    size: medium
    description:
      "obsidian-video-ref-card: add videos vocabulary, sub-minute durations, Watch
      chips, Copy Moment modal, and Reading Board support in bob-plugins and deploy via
      bob plugins sync."
  - id: mac-refs-video-support
    title: Bob Mac Capture preview fix and Bob Refs video support
    depends_on:
      - youtube-create-ingest-gkeep
    size: medium
    description:
      "mac-refs-video-support: fix CaptureRefPresentation %l ordering, add
      RefKind.video, red tint, thumbnail, channel captions, search synonyms,
      Shift-Return watch, and Copy Moment in bob-mac-capture."
  - id: vault-refs-base-and-migration
    title: Update refs.base and migrate the two 2026-12-18 Keep video shares
    depends_on:
      - obsidian-video-ref-card
      - mac-refs-video-support
    size: small
    expect_commit: false
    description:
      "vault-refs-base-and-migration: add videos to ~/bob/refs.base and migrate
      CikQoscoTsQ and zASe_52Wtfw in the live vault without changing bob-cli source, so
      no bob-cli commit is expected."
proposed_by: bbugyi200.apollo.research.9t.plan
proposed_with: agy/gemini-4-neon-xhigh
decided_by: reviewer
decided_via: tui
create_time: 2026-12-19 06:52:13
status: wip
---

- **PROMPT:**
  [prompts/202612/youtube_ref_notes.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/youtube_ref_notes.md)

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                                           | Why                                                                                                                                                           |
| ------------ | ------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| derives-from | [research:202612/youtube_ref_notes/youtube_ref_notes__final.md][1] | Consolidated architecture, empirical YouTube endpoint verification, requirement adjustments (R1-R6), and open-question defaults for YouTube video references. |

[1]:
  https://github.com/bobs-org/bob-cli--research/blob/HEAD/202612/youtube_ref_notes/youtube_ref_notes__final.md

<!-- sase:links:end -->

# Plan: YouTube Video References (`ref_type: videos`)

Implements `bob.md#^youtube-ref-notes` based on the consolidated research report
`research:202612/youtube_ref_notes/youtube_ref_notes__final.md` (verdict: **BUILD**).

## Goal & Architecture Summary

Add first-class, PDF-backed YouTube single-video references under **`ref_type: videos`**
(`lib/videos/<stem>.pdf`, `ref/videos/<stem>.md`, `RouteHint::Video => "video"`),
modeled on the shipped Spotify (`podcast_route.rs`) and Audible (`audiobook_route.rs`)
dossier routes across `bob-cli`, `bob-plugins`, `bob-mac-capture`, and the two-share
vault migration in `~/bob`.

### Baseline Requirements Adopted from Research (R1–R6)

- **R1 (Trigger precision):** Route only bare single-video YouTube URLs in `bob capture`
  (`<url> [@route]`, honoring `url_capture_ref_parent_requirement`) and single-video
  Google Keep shares in `bob gkeep pull`. Prose+URL tasks and non-video YouTube URLs
  (channels, bare playlists, `/results`, `/feed/*`, `/paid_memberships`, `/clip/*`, and
  `music.youtube.com` under the default decision) remain ordinary tasks.
- **R2 (Medium-named species):** Use `ref_type: videos` (`lib/videos/`, `ref/videos/`)
  with `RouteHint::Video` (`"video"`), matching `podcasts` and `books`.
- **R3 (Seamless Android YouTube → Google Keep sync):** Classify untitled/WebLink shares
  offline as `CreateRef`, and classify plain-text unshared Keep notes carrying a single
  admitted YouTube URL body with a single-line non-URL title and `links: []` as offline
  **titled video candidates** (zero network calls in `bob gkeep list` and
  `bob gkeep pull -d`). During `bob gkeep pull`'s clip pre-pass, verify
  `fold_title(note.title)` against YouTube `oEmbed` (reused for dossier construction) —
  filing a reference on match and falling back to an ordinary Keep task on mismatch,
  even if the video ID is already in `ref/`.
- **R4 (Bot-gate-resilient metadata ladder):** Do not depend on `yt-dlp` or
  `ytInitialPlayerResponse`. Use `oEmbed` floor → zero-config non-redirecting
  `GET /shorts/<ID>` (`200` proves Short + `lengthSeconds`; `303` proves standard
  video) + watch-page `ytInitialData` (`publishDate`, channel handle, full
  `attributedDescription`, `DESCRIPTION_CHAPTERS` and `AUTO_CHAPTERS`) → optional
  YouTube Data API v3 (`highlights.youtube.api_key` / `BOB_YOUTUBE_API_KEY`) → fail-open
  poster cascade (`oar2.jpg` first for Shorts; `maxresdefault.jpg` first for standard
  videos).
- **R5 (Title hygiene & minimal derived frontmatter):** After Keep title matching, trim
  whitespace and strip trailing `#hashtag` spam from display titles and stems while
  keeping `original_title` in write-once `video.json`. Add three optional
  `owned_derived` frontmatter keys: `duration_seconds`, `video_format`, and
  `shared_at_seconds`.
- **R6 (Guarded two-share vault migration):** Migrate only the two 2026-12-18 Keep
  shares (`CikQoscoTsQ` in `bob.md` and `zASe_52Wtfw` in `kelly.md`) after the CLI and
  UI surfaces land; perform no vault-wide sweep and never unarchive/re-pull Google Keep.

### Governing Decisions Honored

- `decisions:references-are-ingested-at-birth` — Video Dossier PDFs ingest inline under
  `bob_sync.lock → scan.lock` with `xlib/` queue fallback.
- `decisions:reference-sources-are-preserved-write-once` — Write-once
  `.bob/ref-sources/videos/<birth-stem>--<hash12>/{source.md,code.json,video.json}`.
- `decisions:code-copy-reads-render-time-catalog` — Rendered chapter and description
  `?t=` links populate `code.json`'s `links` catalog via `web_source.rs` +
  `pdf_links.rs`.
- `decisions:reference-parent-is-projected-eagerly` — Standard `^ref-<slug>` reading
  tasks keep Rust + JS residence parity unchanged.
- `decisions:reference-ids-follow-file-stems` &
  `decisions:reference-renames-keep-identity` — De-hashtagged stems with full PDF-backed
  `bob ref rename` support.
- `decisions:books-are-read-chapter-by-chapter` &
  `decisions:cabinets-absorb-catalogs-at-render-time` — Never write `[!chapters]`
  callouts or `#chapter` tasks on `videos` notes; video chapters live on the Dossier PDF
  and `code.json`.
- `decisions:card-editors-cover-authored-type-fields` — Register `duration_seconds`,
  `video_format`, and `shared_at_seconds` as `owned_derived("reference importer", ...)`
  in `src/native/props/roles.rs` (preserving `editor_coverage` parity) and as managed
  read-only keys in `REF_NOTE_CARD_MANAGED_KEYS`.
- `decisions:mac-capture-is-a-thin-client` &
  `decisions:capture-keystrokes-have-latency-budgets` — Keep YouTube URL classification
  pure and synchronous; verify capture keystroke latency before and after with
  `scripts/dev/bench_capture` (150 ms settled-preview Mac p95 budget; no >20%
  regression).
- `decisions:capture-sigils-say-where-what-how` — No new capture sigils; bare-URL
  routing only.
- `decisions:open-pdf-writes-are-coordinated` — Coordinated PDF writes stay unchanged.
- `decisions:q-and-ctrl-bracket-mirror-esc` — Any Obsidian or Mac Capture Copy-Moment
  modal supports `Esc`, `q` (outside text controls), and `Ctrl+[` through Esc's own
  dispatch.
- `decisions:bob-cli-releases-ride-a-daily-train` — Never edit `Cargo.toml` version or
  `CHANGELOG.md`; mark the `bob-cli` CLI/marker contract commit with `!`.

### Code-Verified Adjustments vs. Research Report

Direct verification against `bob-cli`, `bob-plugins`, and `bob-mac-capture` uncovered
five codebase constraints that this plan follows explicitly:

1. **Bob Refs open-source shortcut (`bob-mac-capture`):** The report suggested binding
   `W` in Bob Refs to open `source_url`. In live
   `Sources/BobMacCapture/Refs/RefsKeyRouter.swift`, unmodified printable keys always
   fall through to the search field, and in `Sources/RefsCore/RefsCopy.swift`, `W` is
   already bound to `.wikiLink`. Bind **`⇧Return` (`Shift-Return`)** in
   `RefsKeyRouter.swift` (completely unbound alongside `Return` / `⌘Return` / `⌃Return`
   / `⌥Return`, and consistent with the Copy card Link picker's existing `Shift-Return`
   browser-open chord) and reflect `⇧↩` on `.openSourceURL` in `RefsActionsMenu.swift`.
2. **Capture `%l` preview ordering (`bob-mac-capture`):**
   `Sources/CaptureCore/CaptureRefPresentation.swift::detailText` currently checks
   `if isQueued` before `if let hint = ref.listenHint`, inverting
   `src/native/capture/output.rs` (`if let Some(hint)` first). Reorder those two
   branches so queued `%l` previews for videos (and podcasts/audiobooks) display
   `YouTube videos play on YouTube · %l ignored` instead of `companion audio requested`.
3. **Saved-source route registry (`bob-cli`):** `src/native/ref_library/attach.rs`
   (`record_source_catalog` and store destination validation) hardcodes the saved-source
   route set (`"web_article" | "web_collection" | "audiobook"`). Register
   `"youtube_video"` in `attach.rs`, `source_store.rs`, `web_source.rs`, and
   `overwrite/execute.rs` so `video.json` persists and validates cleanly alongside
   `audible.json`.
4. **PDF marker standard-field list (`bob-cli`):**
   `src/native/highlights_ref/stamp.rs::MARKER_EXTRA_ORDER` only orders keys, while
   `frontmatter.rs::unknown_synced_fields` checks `COMMON_USER_FIELDS`
   (`src/native/highlights_ref/mod.rs`). Add `duration_seconds`, `video_format`, and
   `shared_at_seconds` to both `COMMON_USER_FIELDS` and `MARKER_EXTRA_ORDER` so video
   notes sync cleanly without noisy `highlights_marker_fields:` bookkeeping.
5. **Bob Refs row captions (`bob-mac-capture`):** `Sources/RefsCore/RefsCaption.swift`
   whitelists kinds that display `item.author` in the row caption and deduplicate author
   secondary search hits. Include `.video` alongside
   `.paper, .article, .doc, .podcast, .meeting` so YouTube channel names appear cleanly
   in Bob Refs rows.

### Deferred Follow-Up (Out of Scope for This Epic)

- **Opt-in transcript attachment (`highlights.youtube.transcript: auto|off`):** Deferred
  to a future follow-up once daily long-form video filing proves demand (skipped for
  Shorts, explicit `Creator captions` vs `Auto-generated captions` provenance).

---

## Phases

### Phase 1: `youtube-url-identity-routing`

- **Size:** `medium`
- **Repository:** `bob-cli`
- **Depends on:** none

Build the pure, synchronous YouTube URL grammar, routing policy, identity index, config,
marker/props registration, and capture lane integration — with zero network I/O on
capture or dry-run paths.

#### Deliverables

1. **YouTube URL parser & hygiene (`src/native/highlights_ref/youtube/mod.rs` +
   `link.rs`):**
   - Implement `YouTubeLink::parse` and `YouTubeVideo` modeled on `spotify.rs` and
     `audible.rs`:
     - Admit single-video URLs carrying one unambiguous 11-char `[A-Za-z0-9_-]{11}` ID
       (case-preserved; reject conflicting repeated `v=`, userinfo, and non-default
       ports):
       - `youtube.com/watch?v=<ID>` (`www.`, `m.`, bare)
       - `youtu.be/<ID>`
       - `youtube.com/shorts/<ID>` (recording `InputForm::Short`)
       - `youtube.com/live/<ID>`, `/embed/<ID>`, `/v/<ID>`
       - `youtube-nocookie.com/embed/<ID>` (claiming `youtube-nocookie.com` so embed
         links never fall through to `RouteHint::Article`)
     - Strip playlist/tracking parameters (`list`, `index`, `si`, `is`, `feature`, `pp`,
       `ab_channel`, `utm_*`).
     - Parse optional start offset (`?t=`, `&t=`, `#t=`, `&start=` supporting `83`,
       `83s`, `1m23s`, `1h2m3s`) with checked integer arithmetic into
       `shared_at_seconds: Option<u32>` (`0` → `None`; malformed offset emits a warning
       and drops only the offset).
     - Classify non-video YouTube URLs (`/@handle`, `/channel/*`, `/c/*`, `/user/*`,
       bare `/playlist?list=*`, `/results`, `/feed/*`, `/paid_memberships`, `/clip/*`)
       as `Unsupported` with specific actionable refusal messages (e.g.,
       `"copy the video link, not the clip"` for `/clip/`).
     - Implement `clean_video_title`, `video_stem`, `strip_youtube_title_suffix`,
       `fold_title`, `format_duration_seconds` (`45 sec`, `15 min`, `2 h 27 min`),
       `format_timestamp` (`1:23`, `1:02:03`), and `listen_ignored_hint()`
       (`"YouTube videos play on YouTube · %l ignored"`).
     - Title & stem hygiene: collapse repeated whitespace, trim edge spaces (e.g.
       `"Alan’s TV "` → `"Alan’s TV"`), strip trailing `#hashtag` runs from display
       title and stem; if a title consists solely of hashtags, drop
       `#shorts`/`#shortvideo`/`#ytshorts` and strip `#` sigils from remaining words so
       the title is never empty.

   > [!decision] music_youtube_routing = exclude_music Classify `music.youtube.com/*` as
   > `YouTubeLink::Unsupported` (not routable), so music links stay ordinary tasks in
   > `bob capture` and `bob gkeep pull` and refuse clearly in `bob ref create`.

   > [!decision] music_youtube_routing = admit_music Admit
   > `music.youtube.com/watch?v=<ID>` as a routable standard `YouTubeVideo`
   > canonicalizing to `https://www.youtube.com/watch?v=<ID>`, while leaving non-video
   > `music.youtube.com` paths (`/browse/*`, `/channel/*`, `/playlist?list=*`) as
   > `Unsupported`.

2. **Canonical URL cleaning & dedupe (`src/native/highlights_ref/clip_url.rs`):**
   - Canonicalize routable YouTube URLs in `validate_and_clean` and `dedupe_key_for` to
     `https://www.youtube.com/watch?v=<ID>` with host `"youtube.com"`.
3. **URL routing & exclusion policy (`src/native/url_routing/intent.rs`, `policy.rs`):**
   - Add `RouteHint::Video` (`as_str() => "video"`) in `intent.rs::classify_token`.
   - Remove `"youtube.com"` and `"youtu.be"` from `DEFAULT_EXCLUDE_HOSTS` in
     `policy.rs`.
   - Gate `UrlRoutingPolicy::admits` on `YouTubeLink::parse(&intent.original)`
     (rejecting non-routable YouTube URLs) and check `self.is_excluded` against **both**
     the normalized original input host from `intent.original` (e.g. `youtu.be`,
     `music.youtube.com`, `youtube-nocookie.com`) and canonical `intent.host`
     (`youtube.com`), so explicit user `exclude_hosts` overrides always hold.
4. **Library identity index
   (`src/native/ref_library/{identity.rs,find.rs,resolve.rs,tests.rs}`):**
   - Add `QueryKind::Youtube` (`"youtube"`) and `youtube:<ID>` indexing in
     `stored_identity`, `url_query_keys`, `classify_query`, `find.rs`, and `resolve.rs`
     (case-preserving 11-char ID with case-insensitive `youtube:` prefix).
5. **Configuration (`src/native/config/mod.rs`):**
   - Parse `highlights.youtube.enrich` (`auto | off`, default `auto`, mirroring
     `highlights.podcasts.enrich`) and optional `highlights.youtube.api_key` (non-empty
     string, with `BOB_YOUTUBE_API_KEY` env override).

   > [!decision] youtube_metadata_tier = zero_config Treat `highlights.youtube.api_key`
   > / `BOB_YOUTUBE_API_KEY` as optional: when absent, capture uses `oEmbed` +
   > `/shorts/<ID>` + `ytInitialData`; when set and `enrich == auto`, Data API v3 runs
   > automatically as Tier 3.

   > [!decision] youtube_metadata_tier = require_api_key Require a non-empty
   > `highlights.youtube.api_key` or `BOB_YOUTUBE_API_KEY` before clipping YouTube URLs
   > (config parsing still allows omitting it when YouTube capture is unused; the fetch
   > path fails fast with setup guidance when absent).

6. **Frontmatter, marker, & props ownership
   (`src/native/highlights_ref/{mod.rs,stamp.rs}`, `src/native/props/roles.rs`):**
   - Add `duration_seconds`, `video_format`, and `shared_at_seconds` to
     `COMMON_USER_FIELDS` (`mod.rs`), `MARKER_EXTRA_ORDER` (`stamp.rs`), and
     `owned_derived("reference importer", ...)` in `props/roles.rs`. Verify
     `props::editor_coverage` parity test passes without adding spurious `=` editor
     fields (`decisions:card-editors-cover-authored-type-fields`).
7. **Capture planning & output (`src/native/capture/{plan.rs,output.rs}`):**
   - Treat `RouteHint::Video` alongside `Podcast` and `Audiobook` in `capture/plan.rs`:
     `%l` plans no TTS audio job (`listen: false` on the queued job) and emits
     `listen_hint: Some("YouTube videos play on YouTube · %l ignored")`.
   - When an already-in-library YouTube URL carries a positive `shared_at_seconds`
     offset, append a ready-to-copy moment link
     `[M:SS](https://www.youtube.com/watch?v=<ID>&t=<secs>s)` to the human detail line
     in `capture/output.rs`.

#### Verification

- `cargo test` covering URL parsing matrix, hashtag hygiene, `policy.rs` host-override
  tests (including explicit `exclude_hosts: ["youtu.be"]`), `youtube:<ID>` lookup,
  config parsing, `props::roles` + `props::editor_coverage`, and `capture --dry-run`
  (prose+URL untouched, bare video queued with `route_hint: "video"`, `%l` hint).
- Run `scripts/dev/bench_capture` before and after on capture lanes (`capture-parse`,
  `capture-complete`, `capture --dry-run`) to confirm zero regression per
  `decisions:capture-keystrokes-have-latency-budgets`.
- `just check` passes cleanly.

---

### Phase 2: `youtube-metadata-dossier-render`

- **Size:** `medium`
- **Repository:** `bob-cli`
- **Depends on:** `youtube-url-identity-routing`

Implement the bot-gate-resilient metadata/chapter/thumbnail ladder, offline Video
Dossier PDF rendering (`youtube_video` Short Poster and Long-Form Dossier layouts), and
write-once `video.json` source-store persistence.

#### Deliverables

1. **Metadata, chapters, & thumbnail ladder
   (`src/native/highlights_ref/youtube/{metadata.rs,chapters.rs,dossier.rs}`):**
   - Route every HTTP request through `src/native/highlights_ref/fetch.rs`
     (SSRF-guarded, no cross-host redirects on metadata endpoints, bounded
     timeouts/sizes, `BOB_HIGHLIGHTS_CURL` / `BOB_HIGHLIGHTS_RESOLVE` test seams).
     Explicit CLI overrides (`-T`, `-A`, `-p`) always win.
   - **Tier 1 (`oEmbed` floor):**
     `GET https://www.youtube.com/oembed?format=json&url=https://www.youtube.com/watch?v=<ID>`
     (3 s timeout, 64 KiB cap; always pass canonical `watch?v=`, never `/embed/`).
     Extract raw `title` (also exposed via a standalone helper for `gkeep/pull.rs`
     reuse), `author_name`, `author_url`, and fallback `thumbnail_url`. Fail closed
     (`UnsupportedContent`) on missing title or `401`/`403`/`404`; classify
     timeout/`408`/`429`/`5xx` as retryable.
   - **Tier 2 (zero-config Short & watch-page probe, when `enrich == auto`):**
     - Non-redirecting `GET https://www.youtube.com/shorts/<ID>` (5 s): `HTTP 200`
       proves `video_format = short` (even when input was `youtu.be/<ID>` or
       `/watch?v=<ID>`) and extracts exact `lengthSeconds`; `HTTP 303` proves standard
       video immediately.
     - `GET https://www.youtube.com/watch?v=<ID>` (`User-Agent: bob-cli/1.0`, 8 s):
       extract `ytInitialData` JSON (safely without `ytInitialPlayerResponse`) for
       `publishDate` (`YYYY-MM-DD`), channel handle, full `attributedDescription`,
       `DESCRIPTION_CHAPTERS` (creator chapters), and `AUTO_CHAPTERS` (auto-chapters),
       with description timestamp-line fallback when structured markers are absent.
     - Fail open with one warning line on any Tier 2 error (`oEmbed` floor suffices).
   - **Tier 3 (YouTube Data API v3):**
     - `GET https://www.googleapis.com/youtube/v3/videos?part=snippet,contentDetails&id=<ID>&key=<KEY>`
       (5 s). Parse ISO-8601 duration (`PT#H#M#S` → `duration_seconds`), `publishedAt`,
       channel title, and full description (with timestamp-line chapter fallback).
     - Honor `youtube_metadata_tier`: silent when unconfigured & fail-open with warning
       when configured under `zero_config`; fail closed with setup hint when
       unconfigured/errored under `require_api_key`.
   - **Tier 4 (Poster frame cascade):**
     - Fetch `i.ytimg.com/vi/<ID>/...` (5 s):
       - Shorts: `oar2.jpg` → `sddefault.jpg` → `hqdefault.jpg` → oEmbed thumb.
       - Standard: `maxresdefault.jpg` → `sddefault.jpg` → `hqdefault.jpg` → oEmbed
         thumb.
     - Save offline to `assets/thumb.jpg`; fail open to a clean typographic play plate +
       warning.
   - **Description segmentation & `video.json`:**
     - Reuse `podcast/notes.rs` boilerplate quieting for promo/social tails, and convert
       inline `MM:SS` / `H:MM:SS` timestamps into clickable
       `https://www.youtube.com/watch?v=<ID>&t=<secs>s` links.
     - Serialize deterministic `video.json` (`video_id`, `original_title`,
       `channel_url`, `channel_handle`, `video_format`, `duration_seconds`,
       `shared_at_seconds`, `chapters`, `chapters_source`, `metadata_tier`).
2. **Offline Video Dossier PDF renderer
   (`scripts/web_clip/{web_clip_render.py,web_clip_adapter.py,template/reader.css}`,
   `scripts/web_clip/fixtures/{youtube_short.json,youtube_longform.json}`):**
   - Add `YOUTUBE_VIDEO_KIND = "youtube_video"`, `is_youtube_video`,
     `validate_youtube_video`, `prepare_youtube_video`, `assemble_youtube_video`, and
     `assemble_youtube_video_source` (registering in
     `web_clip_adapter.py::_render_request` and `web_clip_render.py::render`).
   - **Short Poster layout (`video_format == "short"`):** Bounded strictly to **1
     page**: portrait `oar2.jpg` frame (or typographic play plate),
     `YOUTUBE SHORT · <CHANNEL>` kicker, clean de-hashtagged title, quiet facts
     (`45 sec · Dec 17, 2026`), clickable `▶ Watch on YouTube` pill (plus
     `⏱ Shared at M:SS` when `shared_at_seconds > 0`), canonical URL, and generous
     whitespace for Highlights sticky notes.
   - **Long-Form Video Dossier layout (standard videos):**
     - Page-1 16:9 widescreen hero (`object-fit: cover` cropping 4:3 letterbox bars on
       `sddefault`/`hqdefault` fallbacks) with subtle corner duration badge,
       `YOUTUBE · <CHANNEL>` kicker (linked to `channel_url`), editorial title, facts
       line (`2 h 27 min · Jul 1, 2026 · 24 chapters`), and `▶ Watch on YouTube` +
       optional `⏱ Shared at M:SS` pills.
     - Clickable **Chapters** table when chapters exist: tabular monospace start
       timestamps deep-linking to `watch?v=<ID>&t=<secs>s`, selectable chapter titles,
       segment durations when total duration is known, and honest section label
       (`Chapters` vs `Auto-chapters`).
     - Segmented description with clickable inline `?t=` deep links and quieted promo
       tails; zero scraped comments.
   - **`assemble_youtube_video_source`:** Emit clean GFM-convertible HTML containing the
     watch link, every chapter `?t=` link, and description `?t=` links so
     `web_source.rs` + `pdf_links.rs` index every timestamp link into `code.json`
     (`decisions:code-copy-reads-render-time-catalog`).
3. **Write-once `video.json` source store
   (`src/native/highlights_ref/{source_store.rs,web_source.rs,overwrite/execute.rs}`,
   `src/native/ref_library/attach.rs`):**
   - Add `"youtube_video"` route support alongside `"audiobook"`: persist `video.json`
     write-once inside `.bob/ref-sources/videos/<birth-stem>--<hash12>/` via
     `persist_video_store` / `persist_video_store_quiet`, register `"youtube_video"` in
     `attach.rs` (`record_source_catalog` and store validation) and
     `overwrite/execute.rs`, and add `bob ref doctor` verification for missing
     `video.json` on `"youtube_video"` stores.

#### Verification

- Rust unit tests with `BOB_HIGHLIGHTS_CURL` / `BOB_HIGHLIGHTS_RESOLVE` fakes exercising
  all 4 tiers (including `ytInitialPlayerResponse: LOGIN_REQUIRED` while `ytInitialData`
  succeeds, `/shorts/` `200` vs `303`, Data API v3 ISO-8601 durations, fail-open
  thumbnail fallback, and `require_api_key` vs `zero_config`).
- Python adapter/render fixture tests (`youtube_short.json` and
  `youtube_longform.json`) + `mutool` / `lopdf` PDF assertions verifying: Short Poster
  is 1 page, Long-Form Dossier embeds clickable `?t=` URI annotations, `code.json`
  indexes chapter/timestamp links with page numbers, and `video.json` is written
  write-once.
- `just check` passes cleanly.

---

### Phase 3: `youtube-create-ingest-gkeep`

- **Size:** `medium`
- **Repository:** `bob-cli`
- **Depends on:** `youtube-metadata-dossier-render`

Wire end-to-end `bob ref create`, background `ingest_url` (capture worker + Keep),
Google Keep titled-video verification and repeat-timestamp handling, and `bob-cli` CLI
help & docs.

#### Deliverables

1. **Interactive `bob ref create` route
   (`src/native/highlights_ref/create/youtube_route.rs`, `create.rs`):**
   - Add `DEFAULT_VIDEO_REF_TYPE = "videos"` and `"video" => DEFAULT_VIDEO_REF_TYPE` in
     `default_ref_type_for_kind`.
   - Dispatch routable `YouTubeLink` in `create.rs` before `fetch_and_route`; refuse
     non-routable YouTube URLs (`Unsupported`) with specific guidance before network
     work; refuse `-L` early before network work (matching Spotify/Audible).
   - Implement `create_youtube_route`, dry-run preview (including duration, format,
     chapter count, cover status, and marker preview), `overwrite_youtube`, marker
     composition (`source_url`, `author`, `published`, `duration_seconds`,
     `video_format`, `shared_at_seconds`, `captured`), `persist_video_store`, and inline
     birth ingest via `finish_create_intake`
     (`decisions:references-are-ingested-at-birth`,
     `decisions:open-pdf-writes-are-coordinated`).
   - Keep Obsidian `.md` birth body strictly on `reading_plan::v2_birth_body` (no
     `<iframe>`, no `[!chapters]` callout per
     `decisions:books-are-read-chapter-by-chapter`).
   - On duplicate/already-in-library capture carrying a positive `?t=` offset, print a
     ready-to-copy `[M:SS](https://www.youtube.com/watch?v=<ID>&t=<secs>s)` moment link
     in the human refusal/status output.
2. **Background ingest (`src/native/highlights_ref/ingest.rs`):**
   - Add `INGEST_VIDEO_REF_TYPE = "videos"`, `IngestRoute::Video => "video"`, and
     `ingest_video_route` (reusing an already-fetched `oEmbed` payload when passed by
     Keep pull so `oEmbed` is never double-fetched, ignoring `%l`, persisting
     `video.json` via `persist_video_store_quiet`, and forwarding fail-open warnings
     through `progress`).
3. **Google Keep titled-video verification & repeat timestamps
   (`src/native/gkeep/{plan.rs,pull.rs,list.rs,status_cache.rs}`):**
   - Update `plan.rs::link_title_matches` to strip an optional trailing ` - YouTube`
     suffix from `link.title` while matching canonical dedupe keys.
   - Add offline **titled video candidate** detection in `plan.rs`
     (`titled_video_candidate: bool` on `PlannedNote` with `PlanAction::CreateRef`):
     when a plain-text, unshared Keep note has no attachments, no checklist items, a
     single admitted YouTube video body (`URL`, `URL %l`, `URL @route`, or
     `URL %l @route`), and a single-line non-URL title with no matching `WebLink`,
     classify it offline with zero network calls.
   - Render offline titled candidates in `bob gkeep list` and `bob gkeep pull -d` as
     `Check video title → <parent> · otherwise task`.
   - In `pull.rs` clip pre-pass (under `pull.lock`, outside the vault lock):
     - For `titled_video_candidate` notes, run one bounded `oEmbed` fetch **even when
       the video ID is already in `ref/`** and compare `fold_title(note.title)` against
       `fold_title(raw_oembed_title)` (and without a trailing ` - YouTube`).
     - **Match:** pass the fetched `oEmbed` floor into `ingest_video_route` (or handle
       library dedupe below).
     - **Mismatch:** record `ClipOutcome::TitleMismatch`, write the normal Keep task via
       `render_note` (preserving user title, URL, and Keep `💡` backlink — never a
       `⚠️ Clip failed` fallback bullet), and archive once verified in the vault.
     - **Transient `oEmbed` error** (timeout, `408`, `429`, `5xx`): record
       `FailedRetryable` so the note remains unarchived in Keep.
     - **Definitive `oEmbed` error** (`401`, `403`, `404`): record `FailedPermanent`
       with the standard `bob ref create` retry fallback note.
     - Honor `-R` (disables URL routing and captures immediately as a task) and suppress
       `listen` on `RouteHint::Video` with the
       `YouTube videos play on YouTube · %l ignored` hint in both human and JSON output.

   > [!decision] keep_repeat_timestamp = file_task When `bob gkeep pull` encounters a
   > repeat Keep share of an already-filed video (after any titled-video `oEmbed` check
   > passes) whose URL carries a positive `?t=` / `&start=` offset not already recorded
   > on that exact Keep fingerprint, do not silently collapse it as `AlreadyInLibrary`:
   > write an ordinary Keep task linking `[[ref/videos/<stem>]]` and the timestamped URL
   > (preserving the Keep `💡` backlink), leaving the filed reference note untouched.

   > [!decision] keep_repeat_timestamp = archive_duplicate Treat repeat Keep shares of
   > an already-filed video — even with a new `?t=` offset — as `AlreadyInLibrary`,
   > recording `ref_created` and archiving the Keep note without writing a new task.

4. **CLI help & documentation (`src/native/ref_library/cli.rs`, `docs/`):**
   - Update `bob ref list -t` help text to include `videos`.
   - Update `docs/gkeep.md`, `docs/ref.md`, `docs/highlights-create.md`,
     `docs/highlights-clip.md`, `docs/reference/configuration.md`, and
     `docs/getting-started.md` (covering `videos` ref type, `highlights.youtube.*`,
     `youtube:<ID>`, titled Keep shares, and updated default `exclude_hosts`).
   - Run `just docs-gen` and `just docs-check`.
   - Mark the `bob-cli` commit subject with `!` (`feat!: ...`) per
     `decisions:bob-cli-releases-ride-a-daily-train`, without touching `Cargo.toml`
     version or `CHANGELOG.md`.

#### Verification

- End-to-end offline CLI tests (using `BOB_HIGHLIGHTS_CURL` + fake Keep adapter):
  - Replay vectors for both real Android Keep share shapes (`CikQoscoTsQ` with hashtag
    title + `links: []` matching `oEmbed` → filed in
    `ref/videos/credits_to_gasisa_ai.md` with clean title; custom errand title
    `"Show grim reaper video to Kelly!"` + same URL → stays ordinary task even when
    video is already in `ref/`).
  - Keep transient `503` retry hold, definitive `404` fallback, `-R` override, and
    repeat `?t=` behavior matching the chosen `keep_repeat_timestamp` decision.
  - `bob ref create` → `bob ref find youtube:<ID>` → `bob ref rename` → `bob ref doctor`
    round-trip on both a Short and a chaptered long-form video.
- `just docs-check` and `just check` pass cleanly.

---

### Phase 4: `obsidian-video-ref-card`

- **Size:** `medium`
- **Repository:** `bob-plugins` (open via `sase repo open bob-plugins`)
- **Depends on:** `youtube-create-ingest-gkeep`

Add `videos` Ref Card presentation, Reading Board support, sub-minute durations, primary
`▶ Watch` access chips, and the lightweight "Copy moment" modal to `bob-ledger-tools`,
then deploy via `bob plugins sync`.

#### Deliverables

1. **Shared vocabulary & Reading Board
   (`plugins/bob-ledger-tools/src/240v-plugin-ref-card-vocabulary.js`,
   `242-plugin-reading-board-models.js`):**
   - Add `videos: Object.freeze({ word: "Video", emoji: "🎬", icon: "video" })` (verify
     Lucide icon availability in Obsidian's bundled set; fallback `play`) to
     `REF_CARD_KIND_VOCABULARY`.
   - Add `videos` to `READING_BOARD_KIND_MAP`.

   > [!decision] unfiltered_library_visibility = show_in_all Include `videos` rows in
   > unfiltered Reading Boards wearing the `🎬 Video` (and `Short` when applicable)
   > badge, while still filterable via `type: videos` or `type:` exclusion.

   > [!decision] unfiltered_library_visibility = opt_in_only Exclude `videos` rows from
   > Reading Boards whose fence omits an explicit `type:` option, displaying them only
   > when `type:` explicitly includes `videos`.

2. **Ref Card model
   (`plugins/bob-ledger-tools/src/249q-plugin-ref-note-card-model.js`):**
   - Add `duration_seconds`, `video_format`, and `shared_at_seconds` to
     `REF_NOTE_CARD_MANAGED_KEYS` so they remain managed read-only properties.
   - Add `refNoteCardDurationSeconds` and update duration formatting to prefer positive
     integer `duration_seconds` (`45 sec` for `< 60`, otherwise `M min` / `H h M min`),
     falling back to `duration_minutes`.
   - Detect validated YouTube single-video URLs (`youtube.com`, `youtu.be`,
     `youtube-nocookie.com`) on `videos` notes (never accepting unsafe schemes or faking
     `narrator` / `♫ Listen`). Expose `videoId`, `isShort` (`video_format === "short"`),
     `sharedAtSeconds`, `watchHref` (canonical `watch?v=<ID>` with `&t=<secs>s` when
     `sharedAtSeconds > 0`), `watchStartHref` (canonical start URL when
     `sharedAtSeconds > 0`), and `hasAccess`.
3. **Ref Card DOM, Watch chips, & Copy Moment modal
   (`plugins/bob-ledger-tools/src/249r-plugin-ref-note-card-dom.js`,
   `249s-plugin-ref-note-card-host.js`, new helper fragment in `src/fragments.json` if
   needed to keep fragments ≤ 1000 lines, `styles.css`):**
   - Render a quiet `Short` pill in the kicker/byline when `model.isShort === true`.
   - Render **`▶ Watch`** (or **`▶ Watch · M:SS`** + quiet **`From start ↗`** when
     `sharedAtSeconds > 0`) as the primary access chip ahead of
     `▤ Open source PDF in Highlights`. Clicking Watch opens the validated external URL
     only — never mutating task status or starting a Pomodoro.
   - Add a lightweight **`Copy moment`** button on `videos` Ref Cards opening a compact
     modal that:
     - Pre-fills with `sharedAtSeconds` formatted as `M:SS` / `H:MM:SS` when present.
     - Accepts `1:23`, `1:02:03`, plain positive seconds (`83`), or a pasted YouTube URL
       matching the same `videoId` (extracting its `t=`/`start=` offset), with clear
       inline validation on invalid input or mismatched video ID.
     - Copies `[M:SS](https://www.youtube.com/watch?v=<ID>&t=<secs>s)` to the clipboard
       via Bob's copy helper and shows a brief confirmation notice.
     - Honors `decisions:q-and-ctrl-bracket-mirror-esc`: `Esc`, `Ctrl+[`, and `q` (only
       outside text controls) dismiss the modal cleanly through Esc's dispatch.
4. **Build, docs, & deploy:**
   - Update plugin docs if new Ref Card controls/actions are documented, run
     `npm run build`, `npm run build:check`, `npm test`, `npm run docs:check`, and
     deploy to `~/bob` with `bob plugins sync` (following `bob-plugins/AGENTS.md` if
     sync ever reports another checkout's deploy).

#### Verification

- Unit tests in `bob-plugins` covering `REF_CARD_KIND_VOCABULARY.videos`,
  `READING_BOARD_KIND_MAP.videos` (and `unfiltered_library_visibility` filtering),
  `duration_seconds` formatting (`45 sec`, `1 min`, `15 min`, `2 h 27 min`), `Short`
  pill, `▶ Watch` + `▶ Watch · M:SS` + `From start ↗` URL validation, `Copy moment`
  parser & modal close keys (`Esc` / `Ctrl+[` / `q` outside input), and
  `REF_NOTE_CARD_MANAGED_KEYS`.
- `npm run build:check`, `npm test`, `npm run docs:check`, and `bob plugins sync` all
  pass.

---

### Phase 5: `mac-refs-video-support`

- **Size:** `medium`
- **Repository:** `bob-mac-capture` (open via `sase repo open bob-mac-capture`)
- **Depends on:** `youtube-create-ingest-gkeep`

Add `videos` support to Capture Panel previews and Bob Refs (kind badge, red tint,
Page-1 thumbnail, channel caption, search synonyms, `⇧↩` Watch/open-source shortcut,
and Copy Moment support), verified green on macOS CI.

#### Deliverables

1. **Capture Panel preview fix (`Sources/CaptureCore/CaptureRefPresentation.swift`,
   `Tests/CaptureCoreTests/CaptureRefPresentationTests.swift`):**
   - Reorder `detailText` so a non-empty `ref.listenHint` is appended before checking
     `if isQueued` (`" · companion audio requested"`), matching
     `src/native/capture/output.rs` byte-for-byte for `%l` on queued `video`, `podcast`,
     and `audiobook` items.
   - Add tests verifying `routeHint: "video"` renders chip `"Video"` and queued `%l`
     renders `YouTube videos play on YouTube · %l ignored`.
2. **Bob Refs core model, captions, & ranking
   (`Sources/RefsCore/{RefsModel.swift,RefsCaption.swift,RefsRanking.swift}`):**
   - Add `RefKind.video` (`refType == "videos"`, `label: "Video"`,
     `symbolName: "play.rectangle.fill"`, `scope: nil`).
   - Add `.video` to `RefsCaption` author display and `repeatsShownAuthor` so YouTube
     channel names appear cleanly in row captions without duplicating secondary search
     hits.
   - Add search synonyms `["video", "videos", "youtube", "yt", "short", "shorts"]` in
     `RefsRanking.kindWords(.video)`.

   > [!decision] unfiltered_library_visibility = show_in_all Keep
   > `RefScope.all.contains(.video) == true` (default behavior when `scope == nil`), so
   > videos appear in Bob Refs `All` alongside `books` and `podcasts`.

   > [!decision] unfiltered_library_visibility = opt_in_only Exclude `.video` from
   > browse-mode `RefScope.all` listings unless the search query matches a video term or
   > title/author/kind hit.

3. **Bob Refs UI, Inspector thumbnail, `⇧↩` shortcut, & Copy Moment
   (`Sources/BobMacCapture/Refs/{RefsVisualTokens.swift,RefsInspectorView.swift,RefsKeyRouter.swift,RefsActionsMenu.swift,RefsPanelModel.swift}`,
   `Sources/RefsCore/RefsCopy.swift`):**
   - Set `RefsVisualTokens.tint(for: .video) = .red` (unused by existing
     kinds/highlights).
   - Add `|| item == .video` to `RefsInspectorView.showsThumbnailSlot(for:)` so Page-1
     Short Poster and Long-Form Dossier thumbnails render in the Inspector.
   - **Code-verified open-source shortcut (replaces bare `W`):** Bind **`⇧Return`
     (`Shift-Return`)** in `RefsKeyRouter.swift` (leaving printable `w` typing into
     search and keeping Copy card `W` on `.wikiLink`) to open `item.urls.first` in the
     default browser (showing `⇧↩` on `.openSourceURL` in `RefsActionsMenu.swift`,
     keeping `Return` bound to Highlights).
   - Verify Copy card `L` / `⌘L` lists rendered chapter & description `?t=` links from
     `code.json`, and add a lightweight **`V` ("Video moment…")** action on `.video`
     rows in the Copy card (`RefsCopyKey.videoMoment`, free key `V`) that accepts
     `1:23`, `1:02:03`, seconds, or a matching YouTube URL and copies
     `[1:23](https://www.youtube.com/watch?v=<ID>&t=83s)` while respecting
     `decisions:q-and-ctrl-bracket-mirror-esc` (`Esc` / `Ctrl+[` / `q` outside the text
     field).
4. **Docs & CI verification (`docs/keyboard.md`, `docs/refs.md`):**
   - Document `⇧Return` ("Open source URL / Watch on YouTube"), `RefKind.video`, and
     Copy card `V` ("Video moment") in `docs/keyboard.md` and `docs/refs.md`.
   - Run `just portable-check`, `just docs-check`, scratch Mac compile/typecheck if the
     Mac is reachable, and `Scripts/macos-ci-check`; after pushing, watch the exact-SHA
     macOS GitHub Actions run to green with `/sase_monitor` per
     `bob-mac-capture/AGENTS.md`. Never close this phase while macOS Build/Test is
     unverified.

#### Verification

- Unit tests in `CaptureCoreTests`, `RefsCoreTests`, and `BobMacCaptureTests` covering
  `RefKind.video`, `.red` tint, `showsThumbnailSlot(.video)`, `RefsCaption` channel
  display, `RefsRanking` video/youtube/short synonyms, `RefsKeyRouter` `⇧Return` +
  printable `w` pass-through, Copy card `V` video moment parser/copy, and
  `CaptureRefPresentation` `%l` hint.
- `just portable-check`, `just docs-check`, and exact-SHA macOS CI run green.

---

### Phase 6: `vault-refs-base-and-migration`

- **Size:** `small`
- **Repository:** `bob-cli` (executes CLI & edits live vault `~/bob`;
  `expect_commit: false`)
- **Depends on:** `obsidian-video-ref-card`, `mac-refs-video-support`

Update `~/bob/refs.base` and perform the guarded two-video migration for the two
2026-12-18 Google Keep shares (`CikQoscoTsQ` and `zASe_52Wtfw`), leaving all legacy
vault notes untouched.

#### Deliverables

1. **Update `~/bob/refs.base`:**
   - Add `if(file.folder.contains("/videos"), "🎬 Video", ...)` to the `category`
     formula alongside `podcasts` and `books`.
2. **Migrate `CikQoscoTsQ` (`bob.md#^goku-vs-satima`) and `zASe_52Wtfw`
   (`kelly.md#^grim-reaper-video` / `^video-hit-me`):**

   > [!decision] two_share_migration = bob_and_read
   >
   > - Run `bob ref create 'https://youtube.com/shorts/CikQoscoTsQ' -P bob` to create
   >   `ref/videos/credits_to_gasisa_ai.md` (`title: Credits to Gasisa AI`,
   >   `duration_seconds: 45`, `video_format: short`, zero hashtag spam),
   >   `lib/videos/credits_to_gasisa_ai.pdf`, and open reading task
   >   `^ref-credits-to-gasisa-ai` in `bob.md`; cancel `bob.md#^goku-vs-satima` (`[-]`)
   >   with `🪢 **LINKS:** superseded by [[bob#^ref-credits-to-gasisa-ai]]`, preserving
   >   its Keep `💡` link and timestamps in `Done & Canceled`.
   > - Run `bob ref create 'https://youtube.com/shorts/zASe_52Wtfw' -P kelly -s read` to
   >   create `ref/videos/this_video_hit_me_so_hard.md` (`status: read`,
   >   `duration_seconds: 42`, `video_format: short`) and
   >   `lib/videos/this_video_hit_me_so_hard.pdf` with a completed `[x]` reading task;
   >   update the requirement bullet under `kelly.md#^grim-reaper-video` to link
   >   `[[ref/videos/this_video_hit_me_so_hard|This video hit me so hard 🥲]]` while
   >   preserving its Keep `💡` backlink, leaving cancelled `^video-hit-me` untouched
   >   and keeping `Show grim reaper video to Kelly!` as the sole open task in
   >   `kelly.md`.

   > [!decision] two_share_migration = inbox_and_read
   >
   > - Run `bob ref create 'https://youtube.com/shorts/CikQoscoTsQ' -P gkeep_inbox` to
   >   create `ref/videos/credits_to_gasisa_ai.md` (`title: Credits to Gasisa AI`,
   >   `duration_seconds: 45`, `video_format: short`) and `^ref-credits-to-gasisa-ai` in
   >   `gkeep_inbox.md`; cancel `bob.md#^goku-vs-satima` (`[-]`) with
   >   `🪢 **LINKS:** superseded by [[gkeep_inbox#^ref-credits-to-gasisa-ai]]`,
   >   preserving its Keep `💡` link and timestamps in `Done & Canceled`.
   > - Migrate `zASe_52Wtfw` identically to `bob_and_read`: `-P kelly -s read`, wikilink
   >   inside `kelly.md#^grim-reaper-video`, and leave cancelled `^video-hit-me`
   >   untouched.

   > [!decision] two_share_migration = bob_and_open
   >
   > - Migrate `CikQoscoTsQ` identically to `bob_and_read` (`-P bob`, cancel
   >   `^goku-vs-satima` with `superseded by [[bob#^ref-credits-to-gasisa-ai]]`).
   > - Run `bob ref create 'https://youtube.com/shorts/zASe_52Wtfw' -P kelly` to create
   >   an open `ready` reading task in `kelly.md` alongside `^grim-reaper-video`, update
   >   the requirement bullet under `^grim-reaper-video` to link
   >   `[[ref/videos/this_video_hit_me_so_hard|This video hit me so hard 🥲]]` while
   >   preserving its Keep `💡` backlink, and leave cancelled `^video-hit-me` untouched.

#### Verification

- `bob ref list -t videos` lists both migrated videos cleanly with expected statuses and
  parents.
- `bob ref find youtube:CikQoscoTsQ` and `bob ref find youtube:zASe_52Wtfw` resolve to
  the two new notes.
- `bob ref doctor` reports zero errors or missing `video.json` / `source_markdown`
  issues.
- `bob.md` has no active `#shorts #shortvideo #goku #saitama` tags and `kelly.md`
  matches the chosen `two_share_migration` state.
