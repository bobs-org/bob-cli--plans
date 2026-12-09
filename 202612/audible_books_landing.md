---
tier: tale
size: medium
title: Finish and land the Audible books epic (bob-cli-w0)
goal: "The Audible books route matches its own plan before epic bob-cli-w0 closes. A
  temporary Audible outage during a capture or Keep job stays retryable. `-A` wins on
  the dossier byline. The renderer reads the shared `audiobook` payload directly,
  without a normalizer. The docs list the `audiobook` route hint and every named
  non-goal. Then the epic closes.

  "
proposed_by: bbugyi200.apollo.bob-cli-w0.land
proposed_with: claude/opus
bead: bob-cli-w0
status: done
---

- **PARENT:**
  [202612/audible_books_route.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/audible_books_route.md)
- **BEAD:**
  [bob-cli-w0](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-w0/README.md)
- **AGENTS:**
  - [bbugyi200.apollo.bob-cli-w0.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-w0.land.md)
- **COMMITS:**
  - [4a1f724](https://github.com/bobs-org/bob-cli/commit/4a1f72488d2199367bf65e5407aeaa796676a8d8)
    — fix(ref): keep Audible outages retryable and read the audiobook contract natively

# Plan: Finish and land the Audible books epic (bob-cli-w0)

## Context

Epic `bob-cli-w0` (plan `plan:202612/audible_books_route.md`) shipped all ten phases.
Its commits are c511f18f, cfc1218d, 191b8c49, e114e1b4, 8101ac93, 7e1de9f5, and f13b8a9a
in bob-cli. It also has b034a109 in bob-plugins and f2e33148 in bob-mac-capture.

The land agent verified the source code, the bob-plugins and Mac commits, and the vault:

- `ref/books/four_thousand_weeks.md` is under `gtd` with `narrator` and
  `duration_minutes: 373`.
- `refs.base` has its `/books` branch.
- The `^audible-ref` req is retitled to "Four Thousand Weeks" and still unchecked.
- The Audible lib and CLI tests pass.
- `just docs-check` passes on master `2e4c932e`.
- `sase bead epic-symbols bob-cli-w0` lists nothing.

Commits from other epics after this epic started need no changes here. They are the
`#hide` work, `capture -y`, and `keep.indicator`. The new `-U/--show-hidden` flag
already refuses an Audible TARGET through the non-vault-note guard.

The land agent found four gaps that this epic caused. This tale fixes them and then
closes the epic. Read the epic plan's "Shared contracts" section first
(`sase bead read bob-cli-w0 -r "<why>"` prints the plan path). It defines the
`audiobook` payload this tale makes the renderer accept natively.

Governing decisions:

- `decisions:references-are-ingested-at-birth`: a capture or Keep job that cannot clip
  falls back. This tale only corrects which failures count as retryable.
- `decisions:reference-sources-are-preserved-write-once`: existing source stores stay
  untouched. Do **not** re-render the filed Four Thousand Weeks book, because an
  in-place overwrite would discard any highlights Bryan has already made in its PDF.
- `decisions:code-copy-reads-render-time-catalog`: the dossier's `source_html` view
  keeps working, built from the same helpers.
- `decisions:bob-cli-releases-ride-a-daily-train`: never edit the `Cargo.toml` version
  or `CHANGELOG.md`. Nothing here breaks a CLI or JSON contract, so commit as
  `fix(ref): …` with no `!`.

## 1. Transient Audible failures stay retryable

**Root cause.** `fetch_audiobook` in `src/native/highlights_ref/audiobook/metadata.rs`
folds every Tier-1 (catalog API) and Tier-2 (product page) failure into a warning
string. When neither tier produces a title, it returns `AudiobookError::NoMetadata`.

`audiobook_ingest_error` in `src/native/highlights_ref/ingest.rs` maps `NoMetadata` to a
permanent `unsupported_content`. So a timeout, a network error, or an HTTP 408/429/5xx
on both tiers makes a capture/Keep job fall back as permanently unsupported, with the
"Audible changed its page" hint. The `HttpStatus` and `Fetch` arms of
`audiobook_ingest_error` are unreachable. The epic plan says transient failures keep
their classified, retryable kinds.

**Fix.**

- **Record the transient failure.** In `fetch_audiobook`, track the first transient
  failure of each tier:
  - a transport error (`AudiobookError::Fetch` from `fetch_surface`);
  - an HTTP status that is retryable by the same rule as `http_status_retryable` in
    `ingest.rs` (408, 429, or 5xx).

  Extract that rule into one shared helper rather than duplicating it.

- **Choose the error when no tier yields a title.** Return the recorded transient
  failure as `AudiobookError::Fetch` or `AudiobookError::HttpStatus { status }`. Prefer
  the product-page tier's failure, then the catalog's. Return `NoMetadata` only when no
  tier failed transiently: stubs, unparseable bodies, a page without JSON-LD, or
  statuses like 403/404.
- **Leave the rest alone.** The series and podcast refusals stay as they are. A Tier-2
  success after a Tier-1 failure still produces the one product-page warning.
- **Add a hint.** Give `AudiobookError::HttpStatus` the hint `retry later`, so create
  and ingest print something actionable. Keep `Fetch` using the fetch error's hint.

**Tests.**

- **Unit tests** in `metadata.rs`, using its existing `FakeAudible` unit harness
  (`serve_url`), as `double_failure_fails_closed` does. That test, stub plus 404, must
  keep passing unchanged. Simulate a transport failure however the harness allows, for
  example an unserved URL or a fake-curl exit code; extend the harness if it cannot
  express one.
  - catalog 503 and page 503 → `HttpStatus { status: 503 }`;
  - catalog transport failure and page 404 → `Fetch`;
  - catalog stub and page 404 → `NoMetadata`, which is unchanged;
  - catalog 404 and page 403 → `NoMetadata`.
- **CLI test** in `tests/cli/highlights/jobs.rs`, beside
  `ref_jobs_run_fails_an_audible_series_permanently` and reusing `FakeAudible`. Serve
  503 for both the catalog and the product page, and run the seeded Audible job. Assert
  that the job's recorded error kind is `http_status` with `retryable: true`, not
  `unsupported_content`, and that nothing is filed under `xlib/books` or `lib/books`.
  Mirror whatever an existing non-Audible retryable job test asserts about the worker's
  retry or fallback state.

## 2. `-A` wins on the dossier byline, and the plan-required overrides test

**Root cause.** `Dossier::article_json()` in
`src/native/highlights_ref/audiobook/dossier.rs` always writes
`"authors": self.metadata.authors`. With `-A "Jane Doe"`, the marker and the PDF author
take the override, but the printed byline still names the catalog authors. The epic plan
says `-T`, `-A`, and `-p` overrides always win.

**Fix.**

- When `overrides.author` is set, emit `"authors": [<override>]`.
- `title` and `published` already use the overrides. Keep them that way.
- `narrators` stays from the catalog, because there is no narrator override.

**Format casing.** The catalog returns `format_type: "unabridged"`, and the facts row
prints it lowercase. Title-case the format when settling fields in `metadata.rs`, so
"unabridged" becomes "Unabridged" and "abridged" becomes "Abridged". Update the
assertion near `metadata.rs:1003`. The payload then matches the contract example
(`"format": "Unabridged"`).

**Tests.**

- **Unit test** in `dossier.rs`: `article_json()` with title and author overrides writes
  the override title and `authors == ["Jane Doe"]`.
- **CLI test** in `tests/cli/highlights/audiobook_create.rs`, the "overrides win" case
  the epic plan required but never got. Run
  `bob ref create <canonical url> -T "Custom Title" -A "Jane Doe" -p 2020-01-02 -d`. The
  dry run must report the title, author, and published lines with origin `override`. A
  real create must stamp those values in the reference frontmatter, under the stem
  `custom_title`.

## 3. The renderer reads the shared `audiobook` contract natively

**Root cause.** The w0.4 renderer validated and laid out its own fixture shape:

- scalar `narrator`, `rating` + `rating_count`, `series` + `series_sequence`;
- chapter `type`/`start_secs`/`duration_secs`;
- `metadata_source`/`chapter_source`, and a top-level `author`.

Rust writes the contract shape. w0.10 papered over the mismatch with
`_normalize_audiobook_payload`, which `validate_audiobook` calls, so validation now
mutates its input. That is the w0.10 PROPOSED FOLLOW-UP this tale resolves.

**Fix** in `scripts/web_clip/web_clip_render.py`:

- **Make `validate_audiobook` a pure check of the contract.** It never mutates and
  raises `PayloadError` on any violation:
  - top level: `kind`, `title` (non-empty), `source_url` (http(s)), `captured`,
    `published`, `language`;
  - `audiobook.subtitle`, `publisher`, `format`, `overview_html`, `marketplace`: string
    or null;
  - `authors`, `narrators`, `genres`: arrays of strings;
  - `duration_minutes`: non-negative int or null;
  - `series`: null or `{name: str, sequence: str|null}`;
  - `rating`: null or `{average: number 0–5, count: non-negative int}`;
  - `cover`: null or `assets/<file>`;
  - `access_url`: http(s) or null;
  - `chapters[]`: `{start_ms, length_ms` (non-negative ints)`, title`
    (non-empty)`, role ∈ front|part|chapter|back}`;
  - `asin`: 10-character ASIN;
  - `provenance[]`: `{label: str, source: str}`.
- **Read the contract fields in the layout helpers.** Update `_audiobook_meta`,
  `_audiobook_byline`, `_audiobook_chapter_list`, `_audiobook_provenance`,
  `assemble_audiobook`, `assemble_audiobook_source`, and `prepare_audiobook`.
  - **Byline.** `By <authors joined>` uses the existing `_join_people`. It reads
    `Read by the author` when the narrators equal the authors under a case- and
    whitespace-insensitive comparison. Otherwise it reads `Read by <narrators joined>`.
  - **Facts row.** It uses `rating.average` and `rating.count`.
  - **Chapter rows.** Times are `start_ms // 1000` and lengths are `length_ms // 1000`.
    `part` rows print as rules, and `front`/`back` rows are muted. Keep the existing CSS
    classes. The hours class triggers at `start_ms >= 3_600_000`. Chapter tables still
    go to two columns above 24 `chapter` rows.
  - **Footer.** It reads the `provenance` list, then the ASIN with its marketplace, then
    the capture date.
  - **Series kicker.** It reads `<SERIES> · BOOK <n>` per the epic plan, or `<SERIES>`
    when `sequence` is null. Otherwise the kicker is `AUDIOBOOK · <publisher>`.
  - **Access pill.** It reads **"Listen on Audible"** with the existing `_PLAY_ICON`, as
    the epic plan's dossier_render step 1 specifies. It links `access_url`, falling back
    to `source_url`.
- **Delete the legacy code.** Remove `_normalize_audiobook_payload`,
  `_CHAPTER_ROLE_TO_TYPE`, `_ms_to_secs` (if it is now unused), and every legacy-key
  read.
- **Rewrite the fixture.** Rewrite `scripts/web_clip/fixtures/audiobook.json` to the
  contract shape, starting from the epic plan's example. Include a `front` row, a `part`
  row, `chapter` rows, and a `back` row. Keep the sanitization bait in `overview_html`:
  the relative link, the `<h1>`, the `<script>`, and the `<img>`.
- **Port the self-tests.** In `scripts/web_clip/web_clip_adapter.py`, port
  `_audiobook_render_failures` to the contract keys. Examples:
  - `narrators=["Michael Kramer"]`;
  - `series={"name": …, "sequence": "12"}`;
  - `rating=None`;
  - 24 versus 25 `role: "chapter"` rows;
  - rejects for `authors` that are not a list, `rating={"average": 5.1, …}`, a
    `role: "credit"` chapter, and a bad ASIN.

  Fold the plan-shaped check that f13b8a9a added into the main fixture path. Add one
  check that `validate_audiobook` leaves a deep copy of its input unchanged. Update the
  pill assertion near `web_clip_adapter.py:3551` to "Listen on Audible".

The Rust payload must not change shape in this step. Check that the fake adapter used by
`tests/cli/highlights/audiobook_create.rs` and `jobs.rs` does not depend on the old
renderer keys.

## 4. Docs

- **`docs/capture.md`.** In the capture `--json` `ref.route_hint` list (search for
  `"podcast"` for a Spotify episode), add `"audiobook"` for an Audible book link.
- **`docs/ref-jobs.md`.** In the `route_hint` list near line 101, add `audiobook`.
- **`docs/highlights-create.md`.**
  - In `## Audible`, complete the non-goals paragraph so it names every non-goal from
    the epic plan. Add Audible or Amazon account endpoints and device registration,
    progress bars, an `audio:` key holding a URL, the third-party Audnexus service, and
    `-L/--listen` on an Audible link (refused).
  - Wherever the dossier's access pill or Ingest-boundary behavior is described, say
    "Listen on Audible". State that transient catalog or product-page failures keep
    retryable kinds, while series, podcast, and no-metadata results are permanent.
- Read `sase memory read docs.md cli_rules.md -r "<why>"` before editing. Help text does
  not change, so `just docs-gen` should produce no diff. Run it anyway.

## 5. Gates

Run `just fmt` (or `cargo fmt`), then `just check`, `just check-web-clip-adapter`, and
`just docs-check`. All must pass. Do not run `just check-full`. Commit through the
normal SASE finalizer as
`fix(ref): keep Audible outages retryable and read the audiobook contract natively`, or
a similar Conventional Commit, with no `!`.

## 6. Close the epic (final step)

1. Run `sase bead epic-symbols bob-cli-w0`. For each listed `--epic-symbol` entry,
   resolve the symbol: wire it up, privatize it, add a non-test pragma, or delete the
   whitelist line per the Symvision epic-whitelist policy. No open bead remains that
   could take a re-key. At planning time the list was empty.
2. Close the epic. Never pass `--force`, and never force merely to make the close
   succeed. If the close is rejected for leftover epic symbols, finish that cleanup and
   close again.

   ```bash
   sase bead close bob-cli-w0 --note "Landed. Verified all 10 phases against plan:202612/audible_books_route.md and its decisions (file_now=yes, edition=us, parent=gtd, access_chip=pd_page, search=yes). bob-cli commits c511f18f, cfc1218d, 191b8c49, e114e1b4, 8101ac93, 7e1de9f5, f13b8a9a; bob-plugins b034a109 (Ref Card narrator/runtime byline, audio-primary Listen, Reading Board books); bob-mac-capture f2e33148 (book thumbnail, orange tint, book/audiobook/audible words, Audiobook chip; exact-SHA macOS CI green). Vault: ref/books/four_thousand_weeks under gtd with narrator and duration_minutes 373 and a 2-page Book Dossier; refs.base /books branch; ^audible-ref req retitled, unchecked. Integration: post-start #hide, capture -y, and keep.indicator commits need no change; -U already refuses Audible targets. Landing fixes: transient Audible catalog/page failures stay retryable (http_status/network/timeout) instead of permanent unsupported_content; -A wins on the dossier byline; format title-cased; overrides-win CLI test added; renderer validates and lays out the shared audiobook contract natively (normalizer removed, Listen on Audible pill, BOOK n series kicker); docs list the audiobook route hint and every non-goal. Follow-ups: glossary drift and record #hide test failures declined (not epic-caused, fixed by bob-cli-w1 landing 2e4c932e); renderer-contract unification done here; plan Deferred follow-ups wait on their reopen triggers. Gates: just check, just check-web-clip-adapter, just docs-check passed. epic-symbols: none."
   ```

   Adjust the note's landing-fix list to what you actually changed, and record any gate
   you could not run.

3. Run `just symvision` and confirm the whitelist is clean.
4. In the epic's plan file (the PLAN path that `sase bead read bob-cli-w0 -r "<why>"`
   prints, `plan:202612/audible_books_route.md`), change frontmatter `status: wip` to
   `status: done`. If that path lives in a repository you have not opened, open it with
   `/sase_repo` first.
5. Epic `bob-cli-w0` has no `parent_bead`, so there is no parent to close.
